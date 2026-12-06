# O.26 Ingress：活跃度与访问即续期

> 必修 ｜ 建议 180 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 180 分钟｜前置：O.20、O.22、O.23、O.25｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

沙箱有过期时间，交互式负载（IDE、Notebook）“用户正在用”就不该过期。ingress 是唯一能看见所有访问的地方，所以产出两个信号：**活跃度**（最近一次被访问的时间，进程内 `ActivityTable`）与**访问即续期**（“它刚被访问了，请考虑续期”，`Renewer` 直接对 BatchSandbox 打 patch，由 Renewer 看着沙箱当前的样子决定）。设计围绕“热路径”与“安全”：访问控制通过后才算访问；三方同意（服务端开、ingress 开、沙箱注解声明）才续；不能有续期风暴（在途去重 → 冷却 → 有界队列，都只查内存）；只延长不缩短；只对活着的沙箱，已过期的绝不复活；不拖慢请求，队列满了就丢；可用 skip 头跳过。

## 为什么要有这一课（和你的工作的联系）

“自动续期”看似小功能，却同时踩中安全（垃圾请求不能让沙箱永不过期）、性能（热路径不能产生写风暴）、并发（读写间别人设得更晚不能被覆盖）三个领域，是练习系统设计取舍的好案例。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `26-o26`。
沙箱有过期时间（`BatchSandbox.spec.expireTime`），到点控制器就把它删掉。对 IDE、Notebook、Web 应用这类交互式负载，"用户正在用"本身就说明它不该过期；让客户端定时调"续期"接口既麻烦又容易忘，结果就是用户正在敲代码，沙箱在眼前消失。

**ingress 是唯一能看见所有访问的地方**——沙箱里的进程不知道有没有人在用它，控制面更不知道。所以上游 OpenSandbox 让 ingress 产出两个信号：

|  | 活跃度（OSEP-0024） | 访问即续期（OSEP-0009） |
| --- | --- | --- |
| 内容 | 这个沙箱最近一次被访问的时间 | "它刚被访问了，请考虑续期" |
| 上游怎么传 | 写进 Redis，服务端的空闲清扫器读它决定要不要暂停沙箱 | 推进 Redis 队列，服务端消费并调用续期接口 |
| 我们怎么做 | 进程内的 `ActivityTable` | 进程内的 `Renewer`，直接对 BatchSandbox 打 patch |
| 谁决定"算不算" | ingress | **Renewer 看着沙箱当前的样子决定** |

两个信号都发生在每个请求的**热路径**上，这一课的设计就是围绕"热路径"和"安全"两个词：

1. **访问控制通过之后才算访问。** 否则任何人用垃圾请求（没带凭据、签名过期）就能让一个沙箱永远显得有人在用、永远不过期——O.23 白做了。同理，查不到沙箱（404）、没就绪（503）的请求也不算。
2. **三方同意才启用续期。** 服务端开、ingress 开、沙箱自己声明（注解里写每次延长多少秒，300–86400）。任何一方没同意就不续。
3. **不能有续期风暴。** 一个每秒一万请求的沙箱不能产生每秒一万次 API 写。靠三道只查内存的关：在途去重 → 冷却 → 有界队列；通过这三道关之后才去读 API server。
4. **只延长，不缩短。** 目标时间不晚于当前过期时间就什么也不做——连写都不写。读和写之间别人（用户手动续期）把过期时间设得更晚，我们的写必须失败，而不是把它覆盖回去。
5. **只对活着的沙箱。** 正在删除、已经过期、还没就绪的，不续。**已经过期的尤其不能复活**：控制器马上要删它了，续期只会制造竞态。
6. **不拖慢请求。** 发布意图不阻塞，队列满了就丢——丢一次续期只会让它晚一点，不会让它过期得更早，下一个请求还会再试。
7. **跳过头。** 请求可以带 `OpenSandbox-Skip-Activity: skip`（监控探针用：探针不该重置它要测量的时钟）或 `OpenSandbox-Access-Renew: skip`（健康检查用：不该让一个没人用的沙箱永远活着）。两个互相独立——**跳过续期不等于跳过活跃度**，活动确实发生了。值必须恰好是 `skip`，其它一律忽略，给以后定义新取值留余地。

顺序：活跃度表 → 续期器（策略是一个纯函数，先用一张表测遍所有分支）→ 接进 Provider / 代理 / WebSocket → 端到端 → 变异验证。

## 第 1 步：活跃度

`Recorder` 接口只有一个方法，约定只有一条：**不阻塞、不失败**。`ActivityTable` 是进程内的实现，几个细节：

- **键是（命名空间, 沙箱 ID）。** 不同命名空间里可以有同名的沙箱——这就是 O.22 的 `Target` 有个 `Namespace` 字段的原因，现在 `Endpoint` 也要带上它。
- **只往前推。** 时钟被 NTP 拨回去不能让一个刚被访问过的沙箱看起来更久没人用；`Idle` 也不返回负数。
- **"没有记录"和"空闲了 0 秒"是两回事。** `Idle` 返回 `(时长, 有没有)`。
- **要能忘掉。** 键只来自"路由到了一个真实存在的沙箱"的请求，所以表的大小以沙箱总数为界；但沙箱会被删除，不清扫的话长期运行的 ingress 会把所有曾经存在过的沙箱都记着。`Sweep` 的边界：空闲时间**等于**上限的留下，超过的才忘。

`observer` 是接进代理的那一小块：为一个已经通过访问控制的请求准备"登记这次访问"的动作，两个跳过头在请求到来时就读好——WebSocket 会话的每条消息都要调用它，但头只在握手时有。

**新建 `ingress/activity.go`**

```go
package ingress

import (
	"net/http"
	"sync"
	"time"
)

// 活跃度：谁在用这个沙箱？
//
// ingress 是唯一能"看见所有访问"的地方——沙箱里的进程自己不知道有没有人在用它，控制面更不知道。
// 两件事要靠这个信号：
//   - 活跃度（本文件）：记下每个沙箱最近一次被访问的时间。上游把它写进 Redis，让服务端的空闲清扫器
//     决定要不要暂停沙箱；我们这里是进程内的一张表；
//   - 续期（renew.go）：被访问的沙箱不该在用户眼前过期。
//
// 这两条路径都发生在请求的**热路径**上。所以接口的约定只有一条：不阻塞、不失败。

// Recorder 记录"这个沙箱刚刚被访问过"。实现必须立刻返回，而且不能把自己的故障传给请求。
type Recorder interface {
	Record(namespace, sandboxID string)
}

type sandboxKey struct{ namespace, id string }

// ActivityTable 是进程内的 Recorder：每个沙箱最近一次被访问的时间。零值可用。
type ActivityTable struct {
	// Now 返回当前时间；nil 用 time.Now。
	Now func() time.Time

	mu   sync.Mutex
	last map[sandboxKey]time.Time
}

func (t *ActivityTable) now() time.Time {
	if t.Now != nil {
		return t.Now()
	}
	return time.Now()
}

// Record 只会把时间往前推：时钟被拨回去（NTP 校正）不能让一个刚被访问过的沙箱看起来更久没人用。
func (t *ActivityTable) Record(namespace, sandboxID string) {
	now := t.now()
	k := sandboxKey{namespace, sandboxID}
	t.mu.Lock()
	defer t.mu.Unlock()
	if t.last == nil {
		t.last = map[sandboxKey]time.Time{}
	}
	if prev, ok := t.last[k]; ok && !now.After(prev) {
		return
	}
	t.last[k] = now
}

// Last 返回最近一次被访问的时间；从没被访问过（或者已经被忘掉）返回 false。
func (t *ActivityTable) Last(namespace, sandboxID string) (time.Time, bool) {
	t.mu.Lock()
	defer t.mu.Unlock()
	at, ok := t.last[sandboxKey{namespace, sandboxID}]
	return at, ok
}

// Idle 返回沙箱已经多久没人访问了。从没被访问过返回 false——"没有记录"和"空闲了 0 秒"是两回事。
func (t *ActivityTable) Idle(namespace, sandboxID string) (time.Duration, bool) {
	at, ok := t.Last(namespace, sandboxID)
	if !ok {
		return 0, false
	}
	return max(t.now().Sub(at), 0), true
}

// Forget 忘掉一个沙箱（它被删除了）。
func (t *ActivityTable) Forget(namespace, sandboxID string) {
	t.mu.Lock()
	defer t.mu.Unlock()
	delete(t.last, sandboxKey{namespace, sandboxID})
}

// Sweep 忘掉空闲超过 maxIdle 的沙箱，返回忘掉了多少个。
// 键只来自"路由到了一个真实存在的沙箱"的请求，所以表的大小以沙箱总数为界；但沙箱会被删除，
// 不清扫的话，一个长期运行的 ingress 会把所有曾经存在过的沙箱都记着。
func (t *ActivityTable) Sweep(maxIdle time.Duration) int {
	cutoff := t.now().Add(-maxIdle)
	t.mu.Lock()
	defer t.mu.Unlock()
	n := 0
	for k, at := range t.last {
		if at.Before(cutoff) {
			delete(t.last, k)
			n++
		}
	}
	return n
}

// Len 是表里的沙箱数。
func (t *ActivityTable) Len() int {
	t.mu.Lock()
	defer t.mu.Unlock()
	return len(t.last)
}

// 两个"这一次请求别算数"的头。值必须恰好是 "skip"：别的值一律忽略——
// 以后可能定义新的取值，现在的实现不该把它们误解成"跳过"。
const skipValue = "skip"

func skipsActivity(h http.Header) bool { return h.Get(HeaderSkipActivity) == skipValue }
func skipsRenew(h http.Header) bool    { return h.Get(HeaderAccessRenew) == skipValue }

// observer 为一个已经通过了路由和访问控制的请求准备"登记这次访问"的动作。
// 两个跳过头在请求到来时就读好——WebSocket 会话的每条消息都要调用它，但头只在握手时有。
//
// 两件事互不影响：跳过续期不等于跳过活跃度（活动确实发生了），反过来也一样。
func (p *Proxy) observer(h http.Header, ep *Endpoint, route Route) func() {
	recordIt := p.opt.Activity != nil && !skipsActivity(h)
	renewIt := p.opt.Renew != nil && ep.RenewExtend > 0 && !skipsRenew(h)
	if !recordIt && !renewIt {
		return func() {}
	}
	return func() {
		if recordIt {
			p.opt.Activity.Record(ep.Namespace, route.SandboxID)
		}
		if renewIt {
			p.opt.Renew.Publish(Intent{Namespace: ep.Namespace, SandboxID: route.SandboxID, Port: route.Port, ObservedAt: time.Now()})
		}
	}
}
```

## 第 2 步：续期器

**策略是一个纯函数 `Decide`。** 给定沙箱当前的样子、现在的时间、最小增益，返回结论和新的过期时间。把"怎么决定"和"怎么读、怎么写"分开，是为了能用一张表把每个分支都测到，边界精确到纳秒。判断顺序是**越不可挽回越靠前**：删除中 > 没有过期时间 > 没选择 > 没就绪 > 已过期 > 不值得。

"不值得"是这样判断的：新的过期时间（现在 + 延长量）必须比当前的晚**至少 `minGain`**。"晚"保证只延长不缩短；"至少 minGain"保证每次写都有意义——否则一个刚续过期的沙箱，下一个请求又能把过期时间往后推几毫秒。`minGain` 取 `MinInterval`（默认 60 秒），所以一个热的沙箱每分钟最多一次写。

**入口 `Publish`** 在每个请求上被调用，前三道关都是内存里的几次查表：

```
在途去重（同一个沙箱已经有一个意图在队列里或在处理）→ 冷却（不久前刚处理过）→ 入队（满了就丢）
```

每次 `Publish` 恰好落进 `Deduped` / `Throttled` / `Overflow` / `Published` 四格之一——测试里有一条恒等式断言了这一点。

**出口 `renew`：读 → 决定 → 写。** 写用 JSON merge patch，并带上读到的 `resourceVersion` 作为前提条件。这是整个设计里最关键的一行：没有它，"读到旧值 → 算出比旧值晚 → 覆盖掉别人刚设的更晚的值"就把过期时间**缩短**了。有了它，读和写之间别人改过对象，写会被拒绝（冲突），我们重新读、重新决定——这时 `Decide` 会发现已经足够晚，什么也不做。重试次数有界（5 次）。控制器也在不停地写这个对象的状态，所以冲突是常态，不是异常。

**每个结论都进入冷却**——包括"不续"和"出错"。否则一个永不过期的沙箱会让每个请求都去读一次 API server；一个出错的 API server 会被每个请求再打一次。只有"沙箱不存在"例外：没什么要冷却的，记录也要一并清掉。

**`ParseRenewExtend` 里有一个值得记下的坑。** 最自然的写法是 `d := time.Duration(n) * time.Second` 然后比 `d` 的范围。但 `n` 是用户写在注解里的整数，足够大时乘成纳秒会**溢出回绕**：`18446744473` 秒乘 10⁹ 回绕之后恰好是 399 秒——落在合法范围内！正确的做法是先在"秒"上比范围，再乘。测试里有这个具体的数。

**新建 `ingress/renew.go`**

```go
package ingress

import (
	"context"
	"fmt"
	"io"
	"log/slog"
	"strconv"
	"strings"
	"sync"
	"sync/atomic"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/client"
	"example.com/miniosb/kube/core"
)

// 访问即续期（OSEP-0009）。
//
// 沙箱有过期时间（BatchSandbox.spec.expireTime），到点控制器就把它删了。对 IDE、Notebook、Web 应用这类
// 交互式负载，"用户正在用"本身就说明不该过期；让客户端定时调"续期"接口既麻烦又容易忘。
// 所以：被访问的沙箱自动续期。但要满足上游写在设计文档里的几条约束——
//
//  1. **三方同意才启用**：服务端打开、ingress 打开、沙箱创建时明确声明（注解里写每次延长多少秒，300–86400）；
//  2. **绝不能续期风暴**：一个每秒一万请求的沙箱，不能产生每秒一万次 API 写；
//  3. **只延长，不缩短**：续期的目标时间不晚于当前过期时间，就什么也不做；
//  4. **只对活着的沙箱**：正在删除、已经过期、还没就绪的，不续；
//  5. **不拖慢请求**：发布意图不阻塞，队列满了就丢——丢掉一次续期只会让它晚一点，不会让它过期得更早
//     （下一个请求还会再试）。

const (
	// AnnotationRenewExtend 是沙箱上的注解：每次自动续期把过期时间延长到"现在 + 这么多秒"。
	// 有合法的值就等于这个沙箱选择了自动续期；没有就不续。
	AnnotationRenewExtend = "opensandbox.io/access-renew-extend-seconds"

	MinRenewExtend = 300 * time.Second   // 5 分钟
	MaxRenewExtend = 86400 * time.Second // 24 小时
)

// ParseRenewExtend 解析注解的值。空串、不是整数、超出 [300, 86400] 秒都当作"没有选择自动续期"。
// 创建沙箱时服务端会拒绝非法的值（后面的课）；这里是读取方，对脏数据的态度是保守：不续。
func ParseRenewExtend(s string) (time.Duration, bool) {
	n, err := strconv.ParseInt(strings.TrimSpace(s), 10, 64)
	// 先在"秒"上比范围，再乘成 Duration：先乘的话，一个很大的整数会在纳秒上溢出、回绕成一个落在范围内的小数。
	if err != nil || n < int64(MinRenewExtend/time.Second) || n > int64(MaxRenewExtend/time.Second) {
		return 0, false
	}
	return time.Duration(n) * time.Second, true
}

// Intent 是"这个沙箱刚被访问了，请考虑续期"。它只是一个提示：是否真的续、续多少，由 Renewer 看着沙箱当前的样子决定。
// 不带请求的 URI——签名路由的 URL 里有凭据，不能流进队列和日志。
type Intent struct {
	Namespace  string
	SandboxID  string
	Port       int
	ObservedAt time.Time
}

// IntentPublisher 接收续期意图。和 Recorder 一样在热路径上：必须不阻塞。
type IntentPublisher interface {
	Publish(Intent)
}

// Decision 是 Renewer 看了沙箱当前的样子之后的结论。
type Decision int

const (
	DecideRenew    Decision = iota // 续
	SkipDeleting                   // 正在被删除
	SkipNoExpiry                   // 没有过期时间：永不过期，没什么可续的
	SkipNotOptedIn                 // 注解没有（或者非法）：这个沙箱没有选择自动续期
	SkipNotRunning                 // 还没就绪
	SkipExpired                    // 已经过期：控制器马上要删它了，不能把它"复活"
	SkipFarEnough                  // 延长得不够多（或者根本没有延长）：不值得一次写
)

func (d Decision) String() string {
	return [...]string{"renew", "deleting", "no-expiry", "not-opted-in", "not-running", "expired", "far-enough"}[d]
}

// Decide 是续期的全部策略，一个纯函数：给定沙箱当前的样子、现在的时间、两次续期之间的最小间隔，
// 返回结论和新的过期时间。把它和"怎么读、怎么写"分开，是为了能用一张表把每个分支都测到。
//
// 判断顺序是"越不可挽回越靠前"：删除中 > 没有过期时间 > 没有选择 > 没就绪 > 已过期 > 不值得。
func Decide(o *api.Object, now time.Time, minGain time.Duration) (Decision, time.Time) {
	if o.Metadata.DeletionTimestamp != nil {
		return SkipDeleting, time.Time{}
	}
	b, err := core.BatchSandboxFromObject(o)
	if err != nil || b.Spec.ExpireTime == nil {
		return SkipNoExpiry, time.Time{}
	}
	extend, ok := ParseRenewExtend(o.Metadata.Annotations[AnnotationRenewExtend])
	if !ok {
		return SkipNotOptedIn, time.Time{}
	}
	if b.Status.Ready < 1 {
		return SkipNotRunning, time.Time{}
	}
	cur := *b.Spec.ExpireTime
	if !cur.After(now) {
		return SkipExpired, time.Time{}
	}
	next := now.Add(extend)
	// 新的过期时间必须比现在的晚至少 minGain。"晚"保证只延长不缩短；"至少 minGain"保证每次写都有意义——
	// 否则一个刚续过期的沙箱，下一个请求又能把过期时间往后推几毫秒。
	if next.Sub(cur) < minGain || !next.After(cur) {
		return SkipFarEnough, time.Time{}
	}
	return DecideRenew, next
}

// RenewerOptions 配置 Renewer。
type RenewerOptions struct {
	Client *client.Client
	// MinInterval：同一个沙箱两次"决定"之间的最小间隔，也是一次续期至少要延长的量。默认 60 秒。
	MinInterval time.Duration
	Workers     int // 并发的续期 worker 数，默认 2
	QueueSize   int // 等待处理的意图数上限，默认 1024
	// Now 返回当前时间；nil 用 time.Now。
	Now    func() time.Time
	Logger *slog.Logger
}

// RenewStats 是 Renewer 的计数器。入口：Published = 进了队列的；Deduped / Throttled / Overflow = 在入口就被丢掉的。
// 出口：每个进了队列的意图恰好落在 Renewed / Skipped / Conflicts 之外的某一格上（Conflicts 是重试次数，不是结局）。
type RenewStats struct {
	Published int64
	Deduped   int64 // 同一个沙箱已经有一个意图在队列里或者在处理
	Throttled int64 // 同一个沙箱不久前刚处理过
	Overflow  int64 // 队列满了
	Renewed   int64 // 写成功
	Skipped   int64 // 看了沙箱，决定不续（原因见 Decision）
	Gone      int64 // 沙箱已经不存在
	Errors    int64 // 读写失败，或者冲突重试用完
	Conflicts int64 // 写的时候遇到冲突（每次重试一次）
}

type renewCounters struct {
	published, deduped, throttled, overflow, renewed, skipped, gone, errors, conflicts atomic.Int64
}

// Renewer 把意图变成对 API server 的写。它是上游"服务端消费 Redis 队列"的进程内版本。
type Renewer struct {
	opt   RenewerOptions
	log   *slog.Logger
	queue chan Intent
	n     renewCounters

	mu       sync.Mutex
	inflight map[sandboxKey]bool
	cooldown map[sandboxKey]time.Time
}

const maxRenewAttempts = 5

func NewRenewer(opt RenewerOptions) *Renewer {
	if opt.MinInterval <= 0 {
		opt.MinInterval = 60 * time.Second
	}
	if opt.Workers <= 0 {
		opt.Workers = 2
	}
	if opt.QueueSize <= 0 {
		opt.QueueSize = 1024
	}
	if opt.Now == nil {
		opt.Now = time.Now
	}
	log := opt.Logger
	if log == nil {
		log = slog.New(slog.NewTextHandler(io.Discard, nil))
	}
	return &Renewer{opt: opt, log: log, queue: make(chan Intent, opt.QueueSize),
		inflight: map[sandboxKey]bool{}, cooldown: map[sandboxKey]time.Time{}}
}

func (r *Renewer) Stats() RenewStats {
	return RenewStats{
		Published: r.n.published.Load(), Deduped: r.n.deduped.Load(), Throttled: r.n.throttled.Load(),
		Overflow: r.n.overflow.Load(), Renewed: r.n.renewed.Load(), Skipped: r.n.skipped.Load(),
		Gone: r.n.gone.Load(), Errors: r.n.errors.Load(), Conflicts: r.n.conflicts.Load(),
	}
}

// Publish 在热路径上被每个请求（和每条 WebSocket 消息）调用，所以前三道关都是内存里的几次查表：
//
//	在途去重 → 冷却 → 入队（满了就丢）
//
// 每道关都在**不碰 API server** 的前提下挡掉绝大多数调用：一个每秒一万请求的沙箱，每分钟最多只有一个意图能走到 Get。
func (r *Renewer) Publish(in Intent) {
	k := sandboxKey{in.Namespace, in.SandboxID}
	now := r.opt.Now()
	r.mu.Lock()
	defer r.mu.Unlock()
	if r.inflight[k] {
		r.n.deduped.Add(1)
		return
	}
	if at, ok := r.cooldown[k]; ok && now.Sub(at) < r.opt.MinInterval {
		r.n.throttled.Add(1)
		return
	}
	select {
	case r.queue <- in:
		r.inflight[k] = true
		r.n.published.Add(1)
	default:
		r.n.overflow.Add(1)
	}
}

// Run 启动 worker，直到 ctx 结束。队列里没处理完的意图被丢弃——它们只是提示。
func (r *Renewer) Run(ctx context.Context) {
	var wg sync.WaitGroup
	for i := 0; i < r.opt.Workers; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for {
				select {
				case in := <-r.queue:
					r.process(ctx, in)
				case <-ctx.Done():
					return
				}
			}
		}()
	}
	tick := time.NewTicker(r.opt.MinInterval * 2)
	defer tick.Stop()
	for {
		select {
		case <-tick.C:
			r.Sweep()
		case <-ctx.Done():
			wg.Wait()
			return
		}
	}
}

// Sweep 忘掉早已过了冷却期的记录，返回忘掉了多少条。否则每个曾经被访问过的沙箱都会在这里留一条。
func (r *Renewer) Sweep() int {
	cutoff := r.opt.Now().Add(-2 * r.opt.MinInterval)
	r.mu.Lock()
	defer r.mu.Unlock()
	n := 0
	for k, at := range r.cooldown {
		if at.Before(cutoff) {
			delete(r.cooldown, k)
			n++
		}
	}
	return n
}

func (r *Renewer) process(ctx context.Context, in Intent) {
	k := sandboxKey{in.Namespace, in.SandboxID}
	gone := r.renew(ctx, in)
	r.mu.Lock()
	defer r.mu.Unlock()
	delete(r.inflight, k)
	if gone {
		delete(r.cooldown, k) // 沙箱没了，没什么要冷却的；同名的新沙箱不该继承它的冷却
		return
	}
	// 每个结论都进入冷却——包括"不续"和"出错"。否则一个不续的沙箱（比如永不过期的）会让每个请求都去读一次 API server，
	// 一个出错的 API server 会被每个请求再打一次。
	r.cooldown[k] = r.opt.Now()
}

// renew 读沙箱、决定、写。返回沙箱是否已经不存在。
//
// 写用 JSON merge patch，并且带上读到的 resourceVersion 作为前提条件：如果读和写之间别人改过它
// （控制器写状态，或者用户手动续期到了更晚的时间），写会被拒绝，我们重新读、重新决定。
// 没有这个前提条件的话，"读到旧值 → 算出比旧值晚 → 覆盖掉别人刚设的更晚的值"，就把过期时间缩短了。
func (r *Renewer) renew(ctx context.Context, in Intent) (gone bool) {
	res := r.opt.Client.Resource("batchsandboxes")
	for attempt := 0; attempt < maxRenewAttempts; attempt++ {
		o, err := res.Get(ctx, in.Namespace, in.SandboxID)
		switch {
		case api.IsNotFound(err):
			r.n.gone.Add(1)
			return true
		case err != nil:
			r.fail("get", in, err)
			return false
		}
		d, next := Decide(o, r.opt.Now(), r.opt.MinInterval)
		if d != DecideRenew {
			r.n.skipped.Add(1)
			r.log.Debug("ingress: renew skipped", "sandbox", in.SandboxID, "reason", d.String())
			return false
		}
		patch := fmt.Sprintf(`{"metadata":{"resourceVersion":%q},"spec":{"expireTime":%q}}`,
			o.Metadata.ResourceVersion, next.UTC().Format(time.RFC3339Nano))
		_, err = res.Patch(ctx, in.Namespace, in.SandboxID, "", []byte(patch))
		switch {
		case err == nil:
			r.n.renewed.Add(1)
			return false
		case api.IsConflict(err):
			r.n.conflicts.Add(1)
		case api.IsNotFound(err):
			r.n.gone.Add(1)
			return true
		default:
			r.fail("patch", in, err)
			return false
		}
	}
	r.fail("patch", in, fmt.Errorf("still conflicting after %d attempts", maxRenewAttempts))
	return false
}

func (r *Renewer) fail(op string, in Intent, err error) {
	r.n.errors.Add(1)
	r.log.Warn("ingress: renew failed", "op", op, "sandbox", in.Namespace+"/"+in.SandboxID, "error", err)
}
```

## 第 3 步：接线

- **Provider**：`Endpoint` 多带两样——`Namespace` 和 `RenewExtend`（注解解析的结果，非法的值 = 没有选择）。
- **代理**：`Options` 多两个字段 `Activity` / `Renew`，都是 nil 就什么也不做。登记放在**访问控制之后**、转发之前。
- **WebSocket**：握手算一次，之后**每转发一条消息**（两个方向）再算一次——长连接上只有消息，没有普通请求。一个只收发 WebSocket 消息的终端或 Jupyter 内核，没有这个就会被当成空闲而过期。这一步正是 O.25 把 WebSocket 从透明隧道改成消息级转发的回报。

**修改 `ingress/provider.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	"strings"

	"example.com/miniosb/kube/api"
```

新：

```go
	"strings"
	"time"

	"example.com/miniosb/kube/api"
```

旧：

```go
type Endpoint struct {
	Host string // Pod IP（或域名）；端口由请求里的 Port 决定

```

新：

```go
type Endpoint struct {
	Host string // Pod IP（或域名）；端口由请求里的 Port 决定
	// Namespace 是沙箱所在的命名空间：活跃度和续期的键是（命名空间, 沙箱 ID），不同命名空间里可以有同名的沙箱。
	Namespace string
	// RenewExtend 大于 0 表示这个沙箱选择了"访问即续期"：每次续期把过期时间延长到现在 + RenewExtend。
	RenewExtend time.Duration

```

旧：

```go
	return &Endpoint{Host: host, SecureAccessToken: strings.TrimSpace(o.Metadata.Annotations[AnnotationAccessToken])}, nil
```

新：

```go
	extend, _ := ParseRenewExtend(o.Metadata.Annotations[AnnotationRenewExtend]) // 非法的值 = 没有选择
	return &Endpoint{
		Host: host, Namespace: o.Metadata.Namespace, RenewExtend: extend,
		SecureAccessToken: strings.TrimSpace(o.Metadata.Annotations[AnnotationAccessToken]),
	}, nil
```

**修改 `ingress/proxy.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	WebSocketCloseGrace time.Duration

```

新：

```go
	WebSocketCloseGrace time.Duration

	// Activity 记录每个通过了访问控制的请求（以及 WebSocket 会话里的每条消息）。nil = 不记。
	Activity Recorder
	// Renew 接收"访问即续期"的意图——只有选择了续期的沙箱才会发。nil = 不续。
	Renew IntentPublisher

```

旧：

```go
	p.n.proxied.Add(1)

	upstream :=
```

新：

```go
	// 登记这次访问——必须在访问控制**之后**：否则任何人用垃圾请求（没带凭据、签名过期）就能让一个沙箱
	// 永远显得"有人在用"、永远不过期。同理，查不到沙箱（404）、没就绪（503）的请求也不算。
	touch := p.observer(r.Header, ep, route)
	touch()
	p.n.proxied.Add(1)

	upstream :=
```

旧：

```go
		p.serveWebSocket(w, r, route, upstream)
		return
```

新：

```go
		p.serveWebSocket(w, r, route, upstream, touch)
		return
```

**修改 `ingress/wsproxy.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
type wsSession struct{ client, back *ws.Conn }
```

新：

```go
type wsSession struct {
	client, back *ws.Conn
	touch        func() // 每转发一条消息调用一次：长连接上只有 WebSocket 消息，没有普通请求
}
```

旧：

```go
func (p *Proxy) serveWebSocket(w *statusWriter, r *http.Request, route Route, upstream *url.URL) {
```

新：

```go
func (p *Proxy) serveWebSocket(w *statusWriter, r *http.Request, route Route, upstream *url.URL, touch func()) {
```

旧：

```go
	s := &wsSession{client: client, back: back}
```

新：

```go
	s := &wsSession{client: client, back: back, touch: touch}
```

旧：

```go
	go func() { done <- p.pump(s.client, s.back) }()
	go func() { done <- p.pump(s.back, s.client) }()
```

新：

```go
	go func() { done <- p.pump(s.client, s.back, s.touch) }()
	go func() { done <- p.pump(s.back, s.client, s.touch) }()
```

旧：

```go
func (p *Proxy) pump(src, dst *ws.Conn) (closing bool) {
```

新：

```go
func (p *Proxy) pump(src, dst *ws.Conn, touch func()) (closing bool) {
```

旧：

```go
		p.n.wsMessages.Add(1)
	}
```

新：

```go
		p.n.wsMessages.Add(1)
		touch()
	}
```

运行：

```bash
gofmt -l ingress/ cmd/ ; go vet ./ingress/... && echo vet ok
```

你应该看到（节选，时间/数字会略有出入）：

```
vet ok
```

## 第 4 步：测试

**策略（`renew_test.go`）**

- `TestDecideEveryBranch`：**二十四行的表**。每个分支、每个边界（正好延长 `minGain` 续、差 1 纳秒不续；当前过期时间正好等于新的、比新的还晚都不续；正好到点算已过期、还剩 1 纳秒算没过期；注解 299/300/86400/86401）和每对分支之间的优先顺序。
- `TestParseRenewExtend`：包含上面那个溢出的值。

**续期器**（apiserver 是真的，时钟是假的，所以每个时间点都精确）

- `TestRenewExtendsToNowPlusTheConfiguredAmountAndTouchesNothingElse`：新的过期时间恰好是 `现在 + 1800s`；merge patch 没碰别的字段（`poolRef`、注解、状态）；**恰好写了一次**（`resourceVersion` 只加一）。
- `TestARenewalNeverShortensAndDoesNotEvenWriteForIt`：过期时间已经在两小时后——不改，**连写都没有**。
- `TestASandboxThatIsNotEligibleIsLeftAlone`：没选择、没就绪、已过期、正在删除，四个都看过、都没动。
- `TestAHotSandboxCostsOneWritePerIntervalAndEveryIntentIsAccountedFor`：8 个 goroutine 发 2000 个意图，**只写一次**；每个意图落进四格之一的恒等式；冷却期差 1 纳秒仍被挡，正好到点放行，并且过期时间恰好推后一个 `MinInterval`。
- `TestIntentsForTheSameSandboxWhileOneIsInFlightAreDeduplicated`：把第一个意图卡在读上，再发 49 个——全是 `Deduped`，不是 `Throttled`；放行之后才是冷却。
- `TestAFullQueueDropsIntentsInsteadOfBlockingTheRequest`：队列 2、worker 1、全部卡住，发 20 个——`Publish` 总共不到一秒，`Published ≤ 3`。
- `TestAConflictMakesTheRenewerLookAgain`：在读和写之间插进一个竞争写。**无关的改动**（改了个注解）：冲突一次，重试成功。**别人刚把过期时间设到两小时后**：重试时重新判断，不续，最终过期时间仍然是别人设的那个——没被缩短。
- `TestConflictsThatNeverEndAreGivenUpOn`：每次写之前都有人先改——恰好重试 5 次后放弃，记一次错误。
- `TestAMissingSandboxIsForgottenNotCooledDown`、`TestAFailingAPIServerIsNotHammeredByEveryRequest`（apiserver 返回 503：出错也要进冷却，之后 20 个意图全被挡；恢复后正常）、`TestSweepForgets…`（正好两倍保留，多 1 纳秒才忘）、`TestRunStopsWhenItsContextEnds`、`TestConcurrentPublishersAndSweepersDoNotRace`（`-race`，加上"每个进了队列的意图恰好有一个结局"的恒等式）。

**活跃度与代理（`activity_test.go`）**

- `ActivityTable` 的五个测试（命名空间隔离、不倒退、Sweep 边界、并发）。
- `TestRequestsThatAreNotServedAreNotActivity`：**这一课最重要的一条**。404、503、400、没带凭据的 401、错误令牌的 401——五种请求，记录者和发布者**一个都没收到**；对照：带正确令牌的那个请求收到了。
- `TestTheTwoSkipHeadersAreIndependentAndExact`：七行表——两个头各自独立；`SKIP`、`true`、`yes`、空值都不算跳过。沙箱里的上游处理器会在收到任何控制头时回 500，所以同时验证了"头不会泄漏给沙箱"。
- `TestOnlySandboxesThatOptedInPublishIntents`、`TestNothingBreaksWithoutARecorderOrAPublisher`。
- `TestEveryWebSocketMessageIsActivityToo`：握手 1 次 + 5 条上行 + 5 条下行 = 11；握手时带 `Skip-Activity` 则整个会话都不记（但续期照常），带 `Access-Renew: skip` 则反过来。

**新建 `ingress/renew_test.go`**

```go
package ingress

import (
	"context"
	"fmt"
	"net/http"
	"strconv"
	"sync"
	"testing"
	"time"

	"example.com/miniosb/internal/kubetest"
	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/client"
	"example.com/miniosb/kube/core"
)

// ---- 夹具 ----

// fakeClock 是可以手动拨动的时钟。续期的所有判断都基于它，所以每个边界都能精确到纳秒。
type fakeClock struct {
	mu sync.Mutex
	t  time.Time
}

func newClock() *fakeClock { return &fakeClock{t: time.Date(2030, 1, 1, 0, 0, 0, 0, time.UTC)} }

func (c *fakeClock) Now() time.Time {
	c.mu.Lock()
	defer c.mu.Unlock()
	return c.t
}

func (c *fakeClock) Advance(d time.Duration) {
	c.mu.Lock()
	c.t = c.t.Add(d)
	c.mu.Unlock()
}

func (c *fakeClock) Set(t time.Time) {
	c.mu.Lock()
	c.t = t
	c.mu.Unlock()
}

// hookTransport 在请求发出之前插一段代码（让测试在"读"和"写"之间制造一次冲突，或者把请求卡住）。
type hookTransport struct {
	inner http.RoundTripper
	mu    sync.Mutex
	hook  func(*http.Request)
}

func (h *hookTransport) RoundTrip(r *http.Request) (*http.Response, error) {
	h.mu.Lock()
	hook := h.hook
	h.mu.Unlock()
	if hook != nil {
		hook(r)
	}
	return h.inner.RoundTrip(r)
}

func (h *hookTransport) set(f func(*http.Request)) {
	h.mu.Lock()
	h.hook = f
	h.mu.Unlock()
}

type renewRig struct {
	t     *testing.T
	e     *kubetest.Env
	clock *fakeClock
	rn    *Renewer
	hooks *hookTransport
}

const (
	testMin     = 60 * time.Second
	testExtend  = 1800
	testExtendD = testExtend * time.Second
)

func newRenewRig(t *testing.T, mut ...func(*RenewerOptions)) *renewRig {
	t.Helper()
	e := kubetest.New(t, 0, core.BatchSandboxResource)
	hooks := &hookTransport{inner: http.DefaultTransport}
	clock := newClock()
	opt := RenewerOptions{
		Client: client.New(e.URL, &http.Client{Transport: hooks}), MinInterval: testMin, Now: clock.Now,
	}
	for _, m := range mut {
		m(&opt)
	}
	rn := NewRenewer(opt)
	ctx, cancel := context.WithCancel(context.Background())
	done := make(chan struct{})
	go func() { rn.Run(ctx); close(done) }()
	t.Cleanup(func() { cancel(); <-done })
	return &renewRig{t: t, e: e, clock: clock, rn: rn, hooks: hooks}
}

// sandbox 创建一个 Ready 的、选择了续期的沙箱，在 base+expireIn 过期。
func (r *renewRig) sandbox(name string, expireIn time.Duration, ann map[string]string) {
	r.t.Helper()
	if ann == nil {
		ann = map[string]string{AnnotationRenewExtend: strconv.Itoa(testExtend)}
	}
	exp := r.clock.Now().Add(expireIn)
	o := &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: "default", Annotations: ann}}
	if err := o.SetSpec(core.BatchSandboxSpec{PoolRef: "p", ExpireTime: &exp}); err != nil {
		r.t.Fatal(err)
	}
	if _, err := r.e.Store.Create("batchsandboxes", o); err != nil {
		r.t.Fatal(err)
	}
	r.status(name, 1)
}

func (r *renewRig) status(name string, ready int) {
	r.t.Helper()
	st := fmt.Sprintf(`{"status":{"replicas":1,"ready":%d}}`, ready)
	if _, err := r.e.Store.Patch("batchsandboxes", "default", name, "status", []byte(st)); err != nil {
		r.t.Fatal(err)
	}
}

func (r *renewRig) get(name string) *core.BatchSandbox {
	r.t.Helper()
	o, err := r.e.Store.Get("batchsandboxes", "default", name)
	if err != nil {
		r.t.Fatal(err)
	}
	b, err := core.BatchSandboxFromObject(o)
	if err != nil {
		r.t.Fatal(err)
	}
	return b
}

func (r *renewRig) expire(name string) time.Time { return *r.get(name).Spec.ExpireTime }

// writes 是这个对象到目前为止被写过多少次（resourceVersion 每次写加一）。
func (r *renewRig) writes(name string) int {
	r.t.Helper()
	n, err := strconv.Atoi(r.get(name).Meta.ResourceVersion)
	if err != nil {
		r.t.Fatal(err)
	}
	return n
}

func intent(name string) Intent {
	return Intent{Namespace: "default", SandboxID: name, Port: 8080, ObservedAt: time.Now()}
}

func (r *renewRig) waitStats(what string, ok func(RenewStats) bool) {
	r.t.Helper()
	// 计数器在处理的中途就加了，而冷却记录和"在途"标记在处理结束时才更新。
	// 只等计数器的话，紧接着的 Publish 可能落在"还在途"（Deduped）而不是预期的"冷却中"（Throttled）。
	// 所以也要等这个沙箱的处理真正结束。
	eventually(r.t, what, func() bool {
		if !ok(r.rn.Stats()) {
			return false
		}
		r.rn.mu.Lock()
		defer r.rn.mu.Unlock()
		return len(r.rn.inflight) == 0
	})
}

// ---- 策略：一张表走遍每个分支 ----

func decideObject(expire *time.Time, ann map[string]string, ready int, deleting bool) *api.Object {
	o := &api.Object{Metadata: api.ObjectMeta{Name: "x", Namespace: "default", Annotations: ann}}
	_ = o.SetSpec(core.BatchSandboxSpec{PoolRef: "p", ExpireTime: expire})
	_ = o.SetStatus(core.BatchSandboxStatus{Ready: ready, Replicas: 1})
	if deleting {
		now := time.Now()
		o.Metadata.DeletionTimestamp = &now
	}
	return o
}

func TestDecideEveryBranch(t *testing.T) {
	now := newClock().Now()
	opted := map[string]string{AnnotationRenewExtend: "1800"}
	ext := 1800 * time.Second
	minGain := 60 * time.Second
	at := func(d time.Duration) *time.Time { x := now.Add(d); return &x }

	cases := []struct {
		name     string
		o        *api.Object
		minGain  time.Duration
		want     Decision
		wantNext time.Duration // 仅 DecideRenew
	}{
		{"普通续期：新的过期时间 = 现在 + 延长量", decideObject(at(100*time.Second), opted, 1, false), minGain, DecideRenew, ext},
		{"刚好延长 minGain：续", decideObject(at(ext-minGain), opted, 1, false), minGain, DecideRenew, ext},
		{"只差 1 纳秒不到 minGain：不续", decideObject(at(ext-minGain+1), opted, 1, false), minGain, SkipFarEnough, 0},
		{"当前过期时间正好等于新的：不续", decideObject(at(ext), opted, 1, false), minGain, SkipFarEnough, 0},
		{"当前过期时间比新的还晚：绝不缩短", decideObject(at(ext+time.Hour), opted, 1, false), minGain, SkipFarEnough, 0},
		{"minGain 为 0 时，等于也不算延长", decideObject(at(ext), opted, 1, false), 0, SkipFarEnough, 0},
		{"minGain 为 0，晚 1 纳秒就续", decideObject(at(ext-1), opted, 1, false), 0, DecideRenew, ext},
		{"还剩 1 纳秒：没过期，续", decideObject(at(1), opted, 1, false), minGain, DecideRenew, ext},
		{"正好到点：已过期，不复活", decideObject(at(0), opted, 1, false), minGain, SkipExpired, 0},
		{"早就过期", decideObject(at(-time.Hour), opted, 1, false), minGain, SkipExpired, 0},
		{"没有过期时间", decideObject(nil, opted, 1, false), minGain, SkipNoExpiry, 0},
		{"没有注解", decideObject(at(100*time.Second), nil, 1, false), minGain, SkipNotOptedIn, 0},
		{"注解不是数字", decideObject(at(100*time.Second), map[string]string{AnnotationRenewExtend: "abc"}, 1, false), minGain, SkipNotOptedIn, 0},
		{"注解低于下限 299", decideObject(at(100*time.Second), map[string]string{AnnotationRenewExtend: "299"}, 1, false), minGain, SkipNotOptedIn, 0},
		{"注解高于上限 86401", decideObject(at(100*time.Second), map[string]string{AnnotationRenewExtend: "86401"}, 1, false), minGain, SkipNotOptedIn, 0},
		{"下限 300 可以", decideObject(at(10*time.Second), map[string]string{AnnotationRenewExtend: "300"}, 1, false), minGain, DecideRenew, 300 * time.Second},
		{"上限 86400 可以", decideObject(at(10*time.Second), map[string]string{AnnotationRenewExtend: "86400"}, 1, false), minGain, DecideRenew, 86400 * time.Second},
		{"没就绪", decideObject(at(100*time.Second), opted, 0, false), minGain, SkipNotRunning, 0},
		{"正在删除", decideObject(at(100*time.Second), opted, 1, true), minGain, SkipDeleting, 0},
		// 顺序：越不可挽回越靠前。
		{"删除中压过一切", decideObject(at(-time.Hour), nil, 0, true), minGain, SkipDeleting, 0},
		{"没有过期时间压过没选择", decideObject(nil, nil, 1, false), minGain, SkipNoExpiry, 0},
		{"没选择压过没就绪", decideObject(at(100*time.Second), nil, 0, false), minGain, SkipNotOptedIn, 0},
		{"没就绪压过已过期", decideObject(at(-time.Hour), opted, 0, false), minGain, SkipNotRunning, 0},
	}
	for _, c := range cases {
		got, next := Decide(c.o, now, c.minGain)
		if got != c.want {
			t.Errorf("%s: 结论 %v，想要 %v", c.name, got, c.want)
			continue
		}
		if got == DecideRenew && !next.Equal(now.Add(c.wantNext)) {
			t.Errorf("%s: 新的过期时间 now+%v，想要 now+%v", c.name, next.Sub(now), c.wantNext)
		}
		if got != DecideRenew && !next.IsZero() {
			t.Errorf("%s: 不续的时候不该给出时间: %v", c.name, next)
		}
	}
	if DecideRenew.String() != "renew" || SkipFarEnough.String() != "far-enough" {
		t.Fatal("Decision 的名字会进日志")
	}
}

func TestParseRenewExtend(t *testing.T) {
	for _, c := range []struct {
		in   string
		want time.Duration
		ok   bool
	}{
		{"300", 300 * time.Second, true}, {"1800", 1800 * time.Second, true}, {"86400", 86400 * time.Second, true},
		{" 1800 ", 1800 * time.Second, true},
		{"299", 0, false}, {"86401", 0, false}, {"0", 0, false}, {"-1800", 0, false},
		{"", 0, false}, {"abc", 0, false}, {"1800s", 0, false}, {"18.5", 0, false}, {"1e3", 0, false},
		// 乘成纳秒会溢出、回绕成 399.29 秒：必须在"秒"上比范围，不能先乘。
		{"18446744473", 0, false}, {"9223372036854775807", 0, false}, {"9223372036854775808", 0, false},
	} {
		got, ok := ParseRenewExtend(c.in)
		if got != c.want || ok != c.ok {
			t.Errorf("ParseRenewExtend(%q) = %v, %v；想要 %v, %v", c.in, got, ok, c.want, c.ok)
		}
	}
}

// ---- Renewer ----

func TestRenewExtendsToNowPlusTheConfiguredAmountAndTouchesNothingElse(t *testing.T) {
	r := newRenewRig(t)
	r.sandbox("web", 100*time.Second, map[string]string{AnnotationRenewExtend: "1800", "keep": "me"})
	before := r.writes("web")

	r.rn.Publish(intent("web"))
	r.waitStats("续期完成", func(s RenewStats) bool { return s.Renewed == 1 })

	b := r.get("web")
	if want := r.clock.Now().Add(testExtendD); !b.Spec.ExpireTime.Equal(want) {
		t.Fatalf("过期时间 %v，想要 %v", b.Spec.ExpireTime, want)
	}
	if b.Spec.PoolRef != "p" || b.Meta.Annotations["keep"] != "me" || b.Status.Ready != 1 {
		t.Fatalf("merge patch 只该改 expireTime，别的字段都要原样: %+v", b)
	}
	if got := r.writes("web") - before; got != 1 {
		t.Fatalf("应该恰好写一次，实际 %d", got)
	}
}

func TestARenewalNeverShortensAndDoesNotEvenWriteForIt(t *testing.T) {
	r := newRenewRig(t)
	r.sandbox("web", 2*time.Hour, nil) // 已经比 now+30分钟晚
	before, exp := r.writes("web"), r.expire("web")

	r.rn.Publish(intent("web"))
	r.waitStats("决定不续", func(s RenewStats) bool { return s.Skipped == 1 })

	if r.writes("web") != before || !r.expire("web").Equal(exp) {
		t.Fatal("已经足够晚的过期时间不该被碰")
	}
	if st := r.rn.Stats(); st.Renewed != 0 {
		t.Fatalf("%+v", st)
	}
}

func TestASandboxThatIsNotEligibleIsLeftAlone(t *testing.T) {
	r := newRenewRig(t)
	r.sandbox("notopted", 100*time.Second, map[string]string{})
	r.sandbox("booting", 100*time.Second, nil)
	r.status("booting", 0)
	r.sandbox("expired", 100*time.Second, nil)
	r.clock.Advance(0)
	expiredAt := r.expire("expired")
	r.sandbox("deleting", 100*time.Second, nil)
	if _, err := r.e.Store.Patch("batchsandboxes", "default", "deleting", "", []byte(`{"metadata":{"finalizers":["test/hold"]}}`)); err != nil {
		t.Fatal(err)
	}
	if _, err := r.e.Store.Delete("batchsandboxes", "default", "deleting"); err != nil {
		t.Fatal(err)
	}
	r.clock.Set(expiredAt.Add(time.Second)) // 现在 "expired" 已经过期了；别的沙箱也一样，但各自有各自该被跳过的原因

	want := map[string]time.Time{}
	for _, n := range []string{"notopted", "booting", "expired", "deleting"} {
		want[n] = r.expire(n)
		r.rn.Publish(intent(n))
	}
	r.waitStats("四个都看过了", func(s RenewStats) bool { return s.Skipped == 4 })
	for n, exp := range want {
		if !r.expire(n).Equal(exp) {
			t.Errorf("%s 的过期时间被改了", n)
		}
	}
	if st := r.rn.Stats(); st.Renewed != 0 || st.Errors != 0 {
		t.Fatalf("%+v", st)
	}
}

// 续期风暴：一个很热的沙箱，几千个意图，只能换来一次写。
func TestAHotSandboxCostsOneWritePerIntervalAndEveryIntentIsAccountedFor(t *testing.T) {
	r := newRenewRig(t)
	r.sandbox("hot", 100*time.Second, nil)
	before := r.writes("hot")

	const calls = 2000
	var wg sync.WaitGroup
	for g := 0; g < 8; g++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for i := 0; i < calls/8; i++ {
				r.rn.Publish(intent("hot"))
			}
		}()
	}
	wg.Wait()
	r.waitStats("续期完成", func(s RenewStats) bool { return s.Renewed == 1 })

	st := r.rn.Stats()
	if got := st.Published + st.Deduped + st.Throttled + st.Overflow; got != calls {
		t.Fatalf("每次 Publish 恰好落进四格之一: %+v 合计 %d，想要 %d", st, got, calls)
	}
	if r.writes("hot")-before != 1 {
		t.Fatalf("应该只写一次: %+v", st)
	}
	first := r.expire("hot")

	// 冷却期差 1 纳秒结束：仍然被挡掉，什么也不会发生。
	r.clock.Advance(testMin - 1)
	r.rn.Publish(intent("hot"))
	if st2 := r.rn.Stats(); st2.Throttled != st.Throttled+1 || st2.Published != st.Published {
		t.Fatalf("冷却期内的意图应该被挡掉: %+v", st2)
	}
	// 正好到点：放行，并且过期时间往后推了整整一个 MinInterval。
	r.clock.Advance(1)
	r.rn.Publish(intent("hot"))
	r.waitStats("第二次续期", func(s RenewStats) bool { return s.Renewed == 2 })
	if got := r.expire("hot").Sub(first); got != testMin {
		t.Fatalf("第二次续期应该把过期时间推后一个 MinInterval，实际 %v", got)
	}
}

func TestIntentsForTheSameSandboxWhileOneIsInFlightAreDeduplicated(t *testing.T) {
	r := newRenewRig(t)
	r.sandbox("web", 100*time.Second, nil)
	gate := make(chan struct{})
	r.hooks.set(func(*http.Request) { <-gate }) // 第一个意图卡在读上
	r.rn.Publish(intent("web"))
	for i := 0; i < 49; i++ {
		r.rn.Publish(intent("web"))
	}
	if st := r.rn.Stats(); st.Published != 1 || st.Deduped != 49 || st.Throttled != 0 {
		t.Fatalf("%+v", st)
	}
	close(gate)
	r.waitStats("续期完成", func(s RenewStats) bool { return s.Renewed == 1 })
	// 做完之后，同样的意图不再是"重复"，而是"冷却中"。
	r.rn.Publish(intent("web"))
	if st := r.rn.Stats(); st.Throttled != 1 || st.Deduped != 49 {
		t.Fatalf("%+v", st)
	}
}

func TestAFullQueueDropsIntentsInsteadOfBlockingTheRequest(t *testing.T) {
	r := newRenewRig(t, func(o *RenewerOptions) { o.QueueSize = 2; o.Workers = 1 })
	gate := make(chan struct{})
	r.hooks.set(func(*http.Request) { <-gate })
	t.Cleanup(func() { close(gate) })

	start := time.Now()
	for i := 0; i < 20; i++ {
		r.rn.Publish(intent(fmt.Sprintf("sbx-%d", i)))
	}
	if d := time.Since(start); d > time.Second {
		t.Fatalf("Publish 阻塞了 %v：它在每个请求的热路径上", d)
	}
	st := r.rn.Stats()
	if st.Published+st.Overflow != 20 || st.Published > 3 || st.Overflow < 17 {
		t.Fatalf("队列 2 + 一个正在处理的：%+v", st)
	}
}

func TestAConflictMakesTheRenewerLookAgain(t *testing.T) {
	// 读和写之间，别的写者改了这个对象。
	race := func(t *testing.T, competing string) *renewRig {
		r := newRenewRig(t)
		r.sandbox("web", 100*time.Second, nil)
		var once sync.Once
		r.hooks.set(func(req *http.Request) {
			if req.Method != http.MethodPatch {
				return
			}
			once.Do(func() {
				if _, err := r.e.Store.Patch("batchsandboxes", "default", "web", "", []byte(competing)); err != nil {
					t.Error(err)
				}
			})
		})
		r.rn.Publish(intent("web"))
		return r
	}

	t.Run("无关的改动：冲突之后重试成功", func(t *testing.T) {
		r := race(t, `{"metadata":{"annotations":{"touched":"yes"}}}`)
		r.waitStats("续期完成", func(s RenewStats) bool { return s.Renewed == 1 })
		st := r.rn.Stats()
		if st.Conflicts != 1 || st.Errors != 0 {
			t.Fatalf("%+v", st)
		}
		b := r.get("web")
		if !b.Spec.ExpireTime.Equal(r.clock.Now().Add(testExtendD)) || b.Meta.Annotations["touched"] != "yes" {
			t.Fatalf("%+v", b)
		}
	})

	t.Run("别人刚把过期时间设得更晚：重新判断，不缩短它", func(t *testing.T) {
		later := newClock().Now().Add(2 * time.Hour)
		r := race(t, fmt.Sprintf(`{"spec":{"expireTime":%q}}`, later.Format(time.RFC3339Nano)))
		r.waitStats("决定不续", func(s RenewStats) bool { return s.Skipped == 1 })
		st := r.rn.Stats()
		if st.Conflicts != 1 || st.Renewed != 0 {
			t.Fatalf("%+v", st)
		}
		if got := r.expire("web"); !got.Equal(later) {
			t.Fatalf("别人设的 %v 被我们覆盖成了 %v", later, got)
		}
	})
}

func TestConflictsThatNeverEndAreGivenUpOn(t *testing.T) {
	r := newRenewRig(t)
	r.sandbox("web", 100*time.Second, nil)
	var n int
	r.hooks.set(func(req *http.Request) { // 每次写之前都有人先改一下
		if req.Method == http.MethodPatch {
			n++
			_, _ = r.e.Store.Patch("batchsandboxes", "default", "web", "", []byte(fmt.Sprintf(`{"metadata":{"annotations":{"n":"%d"}}}`, n)))
		}
	})
	r.rn.Publish(intent("web"))
	r.waitStats("放弃", func(s RenewStats) bool { return s.Errors == 1 })
	if st := r.rn.Stats(); st.Conflicts != maxRenewAttempts || st.Renewed != 0 {
		t.Fatalf("重试次数是有界的: %+v", st)
	}
}

func TestAMissingSandboxIsForgottenNotCooledDown(t *testing.T) {
	r := newRenewRig(t)
	r.rn.Publish(intent("ghost"))
	r.waitStats("发现不存在", func(s RenewStats) bool { return s.Gone == 1 })
	// 没有这个沙箱：不进冷却，马上又能发布。
	r.rn.Publish(intent("ghost"))
	r.waitStats("第二次也进了队列", func(s RenewStats) bool { return s.Published == 2 && s.Gone == 2 })
	if st := r.rn.Stats(); st.Throttled != 0 || st.Errors != 0 {
		t.Fatalf("%+v", st)
	}

	// 一个续过期的沙箱后来被删了：发现它没了的时候，它在冷却表里的记录要一并清掉（否则表会只增不减）。
	r.sandbox("web", 100*time.Second, nil)
	r.rn.Publish(intent("web"))
	r.waitStats("续期完成", func(s RenewStats) bool { return s.Renewed == 1 })
	size := func() int { r.rn.mu.Lock(); defer r.rn.mu.Unlock(); return len(r.rn.cooldown) }
	if size() != 1 {
		t.Fatal(size())
	}
	if _, err := r.e.Store.Delete("batchsandboxes", "default", "web"); err != nil {
		t.Fatal(err)
	}
	r.clock.Advance(testMin) // 冷却过了，下一个意图会去读，发现沙箱没了
	r.rn.Publish(intent("web"))
	r.waitStats("发现没了", func(s RenewStats) bool { return s.Gone == 3 })
	eventually(t, "冷却记录被清掉", func() bool { return size() == 0 })
}

func TestAFailingAPIServerIsNotHammeredByEveryRequest(t *testing.T) {
	r := newRenewRig(t)
	r.sandbox("web", 100*time.Second, nil)
	r.e.Chaos.Partition()
	r.rn.Publish(intent("web"))
	r.waitStats("出错", func(s RenewStats) bool { return s.Errors == 1 })
	for i := 0; i < 20; i++ { // 请求照常到来，每个都会发布意图
		r.rn.Publish(intent("web"))
	}
	if st := r.rn.Stats(); st.Throttled != 20 || st.Published != 1 {
		t.Fatalf("出错也要进冷却，否则 API server 出问题时每个请求都再打它一次: %+v", st)
	}
	r.e.Chaos.Heal()
	r.clock.Advance(testMin)
	r.rn.Publish(intent("web"))
	r.waitStats("恢复后续期", func(s RenewStats) bool { return s.Renewed == 1 })
}

func TestSweepForgetsCooldownsOnlyOnceTheyCannotMatterAnymore(t *testing.T) {
	r := newRenewRig(t)
	r.sandbox("web", 100*time.Second, nil)
	r.rn.Publish(intent("web"))
	r.waitStats("续期完成", func(s RenewStats) bool { return s.Renewed == 1 })
	size := func() int { r.rn.mu.Lock(); defer r.rn.mu.Unlock(); return len(r.rn.cooldown) }
	if size() != 1 {
		t.Fatal(size())
	}
	r.clock.Advance(2 * testMin) // 正好两倍：还留着
	if n := r.rn.Sweep(); n != 0 || size() != 1 {
		t.Fatalf("swept %d, size %d", n, size())
	}
	r.clock.Advance(1)
	if n := r.rn.Sweep(); n != 1 || size() != 0 {
		t.Fatalf("swept %d, size %d", n, size())
	}
}

func TestRunStopsWhenItsContextEnds(t *testing.T) {
	rn := NewRenewer(RenewerOptions{Client: client.New("http://127.0.0.1:1", nil), MinInterval: time.Hour})
	ctx, cancel := context.WithCancel(context.Background())
	done := make(chan struct{})
	go func() { rn.Run(ctx); close(done) }()
	cancel()
	select {
	case <-done:
	case <-time.After(5 * time.Second):
		t.Fatal("Run 没有在 ctx 结束后返回")
	}
}

func TestConcurrentPublishersAndSweepersDoNotRace(t *testing.T) {
	r := newRenewRig(t, func(o *RenewerOptions) { o.QueueSize = 8 })
	for i := 0; i < 10; i++ {
		r.sandbox(fmt.Sprintf("s%d", i), 100*time.Second, nil)
	}
	const per = 300
	var wg sync.WaitGroup
	for g := 0; g < 6; g++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for i := 0; i < per; i++ {
				r.rn.Publish(intent(fmt.Sprintf("s%d", (g+i)%10)))
				if i%50 == 0 {
					r.clock.Advance(testMin)
					r.rn.Sweep()
				}
			}
		}()
	}
	wg.Wait()
	eventually(t, "队列清空", func() bool {
		r.rn.mu.Lock()
		defer r.rn.mu.Unlock()
		return len(r.rn.inflight) == 0
	})
	st := r.rn.Stats()
	if got := st.Published + st.Deduped + st.Throttled + st.Overflow; got != 6*per {
		t.Fatalf("%+v 合计 %d", st, got)
	}
	if got := st.Renewed + st.Skipped + st.Gone + st.Errors; got != st.Published {
		t.Fatalf("每个进了队列的意图恰好有一个结局: %+v", st)
	}
}
```

**新建 `ingress/activity_test.go`**

```go
package ingress

import (
	"fmt"
	"net/http"
	"sync"
	"testing"
	"time"

	"example.com/miniosb/ingress/ws"
)

// ---- ActivityTable ----

func TestActivityTableRemembersTheLastAccessPerNamespaceAndSandbox(t *testing.T) {
	clock := newClock()
	tb := &ActivityTable{Now: clock.Now}
	if _, ok := tb.Idle("a", "web"); ok {
		t.Fatal("从没被访问过的沙箱不该有空闲时间：'没有记录'和'空闲了 0 秒'是两回事")
	}
	tb.Record("a", "web")
	clock.Advance(10 * time.Second)
	tb.Record("b", "web") // 不同命名空间里的同名沙箱是两个沙箱
	clock.Advance(5 * time.Second)

	if d, ok := tb.Idle("a", "web"); !ok || d != 15*time.Second {
		t.Fatalf("a/web: %v %v", d, ok)
	}
	if d, ok := tb.Idle("b", "web"); !ok || d != 5*time.Second {
		t.Fatalf("b/web: %v %v", d, ok)
	}
	tb.Record("a", "web")
	if d, _ := tb.Idle("a", "web"); d != 0 {
		t.Fatalf("再访问一次之后应该是 0: %v", d)
	}
	if tb.Len() != 2 {
		t.Fatal(tb.Len())
	}
}

func TestActivityTableNeverMovesBackwards(t *testing.T) {
	clock := newClock()
	tb := &ActivityTable{Now: clock.Now}
	tb.Record("a", "web")
	first, _ := tb.Last("a", "web")
	clock.Advance(-time.Hour) // NTP 把时钟拨回去了
	tb.Record("a", "web")
	if at, _ := tb.Last("a", "web"); !at.Equal(first) {
		t.Fatalf("最近访问时间被拨回了: %v", at)
	}
	if d, _ := tb.Idle("a", "web"); d != 0 {
		t.Fatalf("空闲时间不能是负数: %v", d)
	}
}

func TestActivityTableForgetAndSweep(t *testing.T) {
	clock := newClock()
	tb := &ActivityTable{Now: clock.Now}
	tb.Record("a", "old")
	clock.Advance(time.Hour)
	tb.Record("a", "edge")
	clock.Advance(time.Minute)
	tb.Record("a", "fresh")

	// edge 空闲 1 分钟，old 空闲 61 分钟。maxIdle = 1 分钟：空闲时间**等于**上限的留下，超过的才忘。
	if n := tb.Sweep(time.Minute); n != 1 {
		t.Fatalf("swept %d", n)
	}
	if _, ok := tb.Last("a", "old"); ok {
		t.Fatal("old 应该被忘掉")
	}
	if _, ok := tb.Last("a", "edge"); !ok {
		t.Fatal("空闲时间正好等于上限的不该被忘")
	}
	tb.Forget("a", "fresh")
	if _, ok := tb.Last("a", "fresh"); ok || tb.Len() != 1 {
		t.Fatal("Forget 之后应该没有记录")
	}
	tb.Forget("a", "never-existed") // 不存在也不该出错
}

func TestActivityTableIsSafeForConcurrentUse(t *testing.T) {
	tb := &ActivityTable{}
	var wg sync.WaitGroup
	for g := 0; g < 8; g++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for i := 0; i < 500; i++ {
				id := fmt.Sprintf("s%d", i%7)
				tb.Record("ns", id)
				tb.Idle("ns", id)
				if i%100 == 0 {
					tb.Sweep(time.Hour)
					tb.Forget("ns", id)
				}
			}
		}()
	}
	wg.Wait()
	if tb.Len() > 7 {
		t.Fatal(tb.Len())
	}
}

// ---- Provider：Endpoint 带着命名空间和续期选择 ----

func TestTheProviderReportsTheNamespaceAndTheRenewChoice(t *testing.T) {
	c := newCluster(t)
	c.sandbox("team-a", "web", 1, []string{"10.0.0.1"}, AnnotationRenewExtend, "1800")
	c.sandbox("team-b", "web", 1, []string{"10.0.0.2"}) // 同名，没有选择
	c.sandbox("team-a", "bad", 1, []string{"10.0.0.3"}, AnnotationRenewExtend, "10")
	c.resolves(Target{Namespace: "team-a", SandboxID: "web", Port: 80}, nil, func(ep *Endpoint) bool {
		return ep.Namespace == "team-a" && ep.RenewExtend == 1800*time.Second
	})
	c.resolves(Target{Namespace: "team-b", SandboxID: "web", Port: 80}, nil, func(ep *Endpoint) bool {
		return ep.Namespace == "team-b" && ep.RenewExtend == 0
	})
	c.resolves(Target{SandboxID: "bad", Port: 80}, nil, func(ep *Endpoint) bool { return ep.RenewExtend == 0 })
}

// ---- 代理：什么算一次访问 ----

type sink struct {
	mu      sync.Mutex
	records []string
	intents []Intent
}

func (s *sink) Record(ns, id string) {
	s.mu.Lock()
	s.records = append(s.records, ns+"/"+id)
	s.mu.Unlock()
}

func (s *sink) Publish(in Intent) {
	s.mu.Lock()
	s.intents = append(s.intents, in)
	s.mu.Unlock()
}

func (s *sink) counts() (int, int) {
	s.mu.Lock()
	defer s.mu.Unlock()
	return len(s.records), len(s.intents)
}

func (s *sink) reset() {
	s.mu.Lock()
	s.records, s.intents = nil, nil
	s.mu.Unlock()
}

// observedRig：一个选择了续期的沙箱 sbx（命名空间 team-a），记录者和发布者都是 sink。
func observedRig(t *testing.T, extend time.Duration) (*rig, *sink, int) {
	t.Helper()
	sk := &sink{}
	r := newRig(t, ModeURI, func(o *Options) { o.Activity, o.Renew = sk, sk })
	r.fc.set("sbx", func() (*Endpoint, error) {
		return &Endpoint{Host: "127.0.0.1", Namespace: "team-a", RenewExtend: extend}, nil
	})
	port := upstream(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		for _, h := range []string{HeaderSkipActivity, HeaderAccessRenew} {
			if r.Header.Get(h) != "" {
				http.Error(w, "控制头泄漏给了沙箱: "+h, 500)
				return
			}
		}
		w.Write([]byte("ok"))
	}))
	return r, sk, port
}

func TestAnAllowedRequestIsOneActivityAndOneIntentWithTheRightIdentity(t *testing.T) {
	r, sk, port := observedRig(t, 1800*time.Second)
	if resp, _ := r.do("GET", r.uri("sbx", port, "/x"), nil, nil); resp.StatusCode != 200 {
		t.Fatal(resp.StatusCode)
	}
	if len(sk.records) != 1 || sk.records[0] != "team-a/sbx" || len(sk.intents) != 1 {
		t.Fatalf("%+v", sk)
	}
	in := sk.intents[0]
	if in.Namespace != "team-a" || in.SandboxID != "sbx" || in.Port != port || time.Since(in.ObservedAt) > 5*time.Second || in.ObservedAt.IsZero() {
		t.Fatalf("%+v", in)
	}
}

// 这是这一课最重要的一条：垃圾请求不能让沙箱续命。
func TestRequestsThatAreNotServedAreNotActivity(t *testing.T) {
	r, sk, port := observedRig(t, 1800*time.Second)
	r.fc.set("vault", func() (*Endpoint, error) {
		return &Endpoint{Host: "127.0.0.1", Namespace: "team-a", RenewExtend: 1800 * time.Second, SecureAccessToken: "s3cret"}, nil
	})
	r.fc.set("booting", func() (*Endpoint, error) { return nil, fmt.Errorf("%w: booting", ErrNotReady) })

	for name, c := range map[string]struct {
		target string
		hdr    map[string]string
		code   int
	}{
		"沙箱不存在":  {r.uri("ghost", port, "/"), nil, 404},
		"沙箱没就绪":  {r.uri("booting", port, "/"), nil, 503},
		"路由解析不了": {r.srv.URL + "/only-one-segment", nil, 400},
		"没带凭据":   {r.uri("vault", port, "/"), nil, 401},
		"令牌是错的":  {r.uri("vault", port, "/"), map[string]string{HeaderSecureAccess: "nope"}, 401},
	} {
		if resp, _ := r.do("GET", c.target, nil, c.hdr); resp.StatusCode != c.code {
			t.Errorf("%s: %d，想要 %d", name, resp.StatusCode, c.code)
		}
	}
	if rec, in := sk.counts(); rec != 0 || in != 0 {
		t.Fatalf("没有被服务的请求不该算访问: records=%v intents=%v", sk.records, sk.intents)
	}
	// 对照：带了正确的令牌就算。
	if resp, _ := r.do("GET", r.uri("vault", port, "/"), nil, map[string]string{HeaderSecureAccess: "s3cret"}); resp.StatusCode != 200 {
		t.Fatal(resp.StatusCode)
	}
	if rec, in := sk.counts(); rec != 1 || in != 1 {
		t.Fatalf("records=%v intents=%v", sk.records, sk.intents)
	}
}

func TestTheTwoSkipHeadersAreIndependentAndExact(t *testing.T) {
	r, sk, port := observedRig(t, 1800*time.Second)
	for _, c := range []struct {
		name                string
		hdr                 map[string]string
		wantRec, wantIntent int
	}{
		{"没有头", nil, 1, 1},
		{"跳过活跃度，续期照常", map[string]string{HeaderSkipActivity: "skip"}, 0, 1},
		{"跳过续期，活跃度照常", map[string]string{HeaderAccessRenew: "skip"}, 1, 0},
		{"两个都跳过", map[string]string{HeaderSkipActivity: "skip", HeaderAccessRenew: "skip"}, 0, 0},
		{"值必须恰好是 skip（大写不算）", map[string]string{HeaderSkipActivity: "SKIP", HeaderAccessRenew: "Skip"}, 1, 1},
		{"值必须恰好是 skip（true 不算）", map[string]string{HeaderSkipActivity: "true", HeaderAccessRenew: "yes"}, 1, 1},
		{"空值不算", map[string]string{HeaderSkipActivity: "", HeaderAccessRenew: ""}, 1, 1},
	} {
		sk.reset()
		resp, body := r.do("GET", r.uri("sbx", port, "/"), nil, c.hdr)
		if resp.StatusCode != 200 {
			t.Fatalf("%s: %d %s", c.name, resp.StatusCode, body) // 500 = 控制头泄漏给了沙箱
		}
		if rec, in := sk.counts(); rec != c.wantRec || in != c.wantIntent {
			t.Errorf("%s: records=%d intents=%d，想要 %d / %d", c.name, rec, in, c.wantRec, c.wantIntent)
		}
	}
}

func TestOnlySandboxesThatOptedInPublishIntents(t *testing.T) {
	r, sk, port := observedRig(t, 0)
	if resp, _ := r.do("GET", r.uri("sbx", port, "/"), nil, nil); resp.StatusCode != 200 {
		t.Fatal(resp.StatusCode)
	}
	if rec, in := sk.counts(); rec != 1 || in != 0 {
		t.Fatalf("没有选择续期的沙箱：活跃度照记，意图不发。records=%d intents=%d", rec, in)
	}
}

func TestNothingBreaksWithoutARecorderOrAPublisher(t *testing.T) {
	r := newRig(t, ModeURI)
	r.fc.set("sbx", func() (*Endpoint, error) { return &Endpoint{Host: "127.0.0.1", RenewExtend: time.Hour}, nil })
	port := upstream(t, http.HandlerFunc(func(w http.ResponseWriter, _ *http.Request) { w.Write([]byte("ok")) }))
	if resp, _ := r.do("GET", r.uri("sbx", port, "/"), nil, nil); resp.StatusCode != 200 {
		t.Fatal(resp.StatusCode)
	}
}

// ---- WebSocket：长连接上只有消息，没有普通请求 ----

func TestEveryWebSocketMessageIsActivityToo(t *testing.T) {
	b := newWSBackend(t, nil, nil)
	for _, c := range []struct {
		name                string
		hdr                 http.Header
		wantRec, wantIntent int
	}{
		{"没有头：握手 1 次 + 5 条上行 + 5 条下行", nil, 11, 11},
		{"握手时跳过活跃度：整个会话都不记，续期照常", http.Header{HeaderSkipActivity: {"skip"}}, 0, 11},
		{"握手时跳过续期：活跃度照记", http.Header{HeaderAccessRenew: {"skip"}}, 11, 0},
	} {
		sk := &sink{}
		r := newRig(t, ModeURI, func(o *Options) { o.Activity, o.Renew = sk, sk })
		r.fc.set("sbx", func() (*Endpoint, error) {
			return &Endpoint{Host: "127.0.0.1", Namespace: "team-a", RenewExtend: 1800 * time.Second}, nil
		})
		conn, _, err := r.wsDial(r.wsURL("sbx", b.port, "/chat"), c.hdr)
		if err != nil {
			t.Fatal(err)
		}
		for i := 0; i < 5; i++ {
			if err := conn.WriteMessage(ws.OpText, []byte("m")); err != nil {
				t.Fatal(err)
			}
			if _, _, err := readWS(conn); err != nil {
				t.Fatal(err)
			}
		}
		// 计数在写成功之后：最后一条回显到达客户端时，ingress 可能还没来得及登记它。
		eventually(t, c.name, func() bool {
			rec, in := sk.counts()
			return rec == c.wantRec && in == c.wantIntent
		})
		conn.Close()
	}
}
```

### 端到端

`newStack` 现在带着一个真的 `Renewer`（冷却 20 毫秒）和一个 `ActivityTable`。对没选择续期的沙箱它们什么也不做，所以之前的端到端测试不受影响。

新的测试：四个沙箱——`live`（选择了续期，一直有人访问）、`idle`（选择了，没人访问）、`optout`（一直有人访问，但没选择）、`skipper`（选择了，一直有人访问，但每个请求都带"别续"）。等它们都就绪之后**同时**把过期时间设成 3 秒后，然后不停地访问。结果：只有 `live` 活下来，过期时间被推到 300 秒后；另外三个被控制器删除。同时验证：`skipper` 的访问仍然记入活跃度，`idle` 没有活跃度记录。

**修改 `ingress/e2e_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	ingress *httptest.Server
	proxy   *Proxy
}
```

新：

```go
	ingress *httptest.Server
	proxy   *Proxy
	renewer *Renewer
	seen    *ActivityTable
}
```

旧：

```go
	px := New(Options{Mode: ModeURI, Provider: prov, Verifier: &Verifier{Keys: e2eKeys}})
	srv := httptest.NewServer(px)
	t.Cleanup(srv.Close)
	return &stack{t: t, e: e, ingress: srv, proxy: px}
```

新：

```go
	// 续期器和活跃度表：对没有选择续期的沙箱它们什么也不做，所以之前的测试不受影响。
	rn := NewRenewer(RenewerOptions{Client: e.Client, MinInterval: 20 * time.Millisecond})
	seen := &ActivityTable{}
	wg.Add(1)
	go func() { defer wg.Done(); rn.Run(ctx) }()
	px := New(Options{Mode: ModeURI, Provider: prov, Verifier: &Verifier{Keys: e2eKeys}, Activity: seen, Renew: rn})
	srv := httptest.NewServer(px)
	t.Cleanup(srv.Close)
	return &stack{t: t, e: e, ingress: srv, proxy: px, renewer: rn, seen: seen}
```

**新建 `ingress/renew_e2e_test.go`**

```go
package ingress

import (
	"context"
	"fmt"
	"net/http"
	"testing"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/core"
)

// 真调度、真进程、真控制器、真 ingress：四个同时过期的沙箱，只有"选择了续期、并且一直有人访问"的那个活下来。
func TestEndToEndAccessKeepsAnExpiringSandboxAlive(t *testing.T) {
	s := newStack(t)
	opted := map[string]string{AnnotationRenewExtend: "300"}
	mk := func(name string, ann map[string]string) {
		s.create("batchsandboxes", &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: "default", Annotations: ann}},
			core.BatchSandboxSpec{Replicas: one(), Template: s.template()})
	}
	mk("live", opted)    // 选择了续期，一直有人访问
	mk("idle", opted)    // 选择了续期，没人访问
	mk("optout", nil)    // 一直有人访问，但没有选择
	mk("skipper", opted) // 选择了续期，一直有人访问，但每个请求都说"别续"
	names := []string{"live", "idle", "optout", "skipper"}

	get := func(name string, hdr map[string]string) int {
		p := s.hostPort(name + "-0")
		if p == 0 {
			return 0
		}
		req, _ := http.NewRequest("GET", fmt.Sprintf("%s/%s/%d/ping", s.ingress.URL, name, p), nil)
		for k, v := range hdr {
			req.Header.Set(k, v)
		}
		resp, err := http.DefaultClient.Do(req)
		if err != nil {
			return 0
		}
		resp.Body.Close()
		return resp.StatusCode
	}
	// 等它们都能访问，然后**同时**设上 3 秒后过期（刚创建时设会和启动时间赛跑）。
	for _, n := range names {
		n := n
		eventually(t, n+" 可达", func() bool {
			return get(n, map[string]string{HeaderAccessRenew: "skip", HeaderSkipActivity: "skip"}) == 200
		})
	}
	exp := time.Now().Add(3 * time.Second).UTC().Format(time.RFC3339Nano)
	for _, n := range names {
		if _, err := s.e.Client.Resource("batchsandboxes").Patch(context.Background(), "default", n, "",
			[]byte(fmt.Sprintf(`{"spec":{"expireTime":%q}}`, exp))); err != nil {
			t.Fatal(err)
		}
	}

	gone := func(n string) bool {
		o, err := s.e.Client.Resource("batchsandboxes").Get(context.Background(), "default", n)
		return api.IsNotFound(err) || (err == nil && o.Metadata.DeletionTimestamp != nil)
	}
	deadline := time.Now().Add(20 * time.Second)
	for !(gone("idle") && gone("optout") && gone("skipper")) && time.Now().Before(deadline) {
		get("live", nil)
		get("optout", nil)
		get("skipper", map[string]string{HeaderAccessRenew: "skip"})
		time.Sleep(50 * time.Millisecond)
	}
	for _, n := range []string{"idle", "optout", "skipper"} {
		if !gone(n) {
			t.Errorf("%s 应该已经过期", n)
		}
	}
	if gone("live") {
		t.Fatal("一直有人访问的 live 被删除了")
	}
	if code := get("live", nil); code != 200 {
		t.Fatalf("live 应该仍然可达: %d", code)
	}
	o, _ := s.e.Client.Resource("batchsandboxes").Get(context.Background(), "default", "live")
	b, _ := core.BatchSandboxFromObject(o)
	if until := time.Until(*b.Spec.ExpireTime); until < 200*time.Second || until > 301*time.Second {
		t.Fatalf("live 的过期时间应该在 300 秒后，实际 %v", until)
	}

	// 活跃度：skipper 的"别续"不影响活跃度；idle 一直没有被访问（可达性检查带了两个跳过头）。
	if _, ok := s.seen.Last("default", "skipper"); !ok {
		t.Error("skipper 的访问应该记入活跃度")
	}
	if _, ok := s.seen.Last("default", "idle"); ok {
		t.Error("idle 不该有活跃度记录")
	}
	if st := s.renewer.Stats(); st.Renewed < 1 || st.Errors != 0 {
		t.Fatalf("%+v", st)
	}
}
```

### 命令入口

`-renew-on-access` 打开续期，`-renew-min-interval` 调间隔。只在打开时才给 `Options.Renew` 赋值——**接口里装着一个 nil 指针，和接口本身是 nil，是两回事**：前者 `!= nil` 为真，调用时在 nil 接收者上崩。

**修改 `cmd/ingress/main.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	flag.Parse()

```

新：

```go
	renew := flag.Bool("renew-on-access", false, "被访问的沙箱自动续期（只对声明了 opensandbox.io/access-renew-extend-seconds 的沙箱生效）")
	renewEvery := flag.Duration("renew-min-interval", time.Minute, "同一个沙箱两次续期决定之间的最小间隔")
	flag.Parse()

```

旧：

```go
	px := ingress.New(ingress.Options{
		Mode: m, Provider: prov, TrustForwardedFor: *trustXFF, Verifier: ver,
		Logger: slog.New(slog.NewTextHandler(os.Stderr, nil)),
	})
```

新：

```go
	logger := slog.New(slog.NewTextHandler(os.Stderr, nil))
	opts := ingress.Options{Mode: m, Provider: prov, TrustForwardedFor: *trustXFF, Verifier: ver, Logger: logger}
	if *renew {
		// 只有打开了才赋值：接口里装着一个 nil 指针，和接口本身是 nil，是两回事。
		rn := ingress.NewRenewer(ingress.RenewerOptions{
			Client: client.New(*apiserver, nil), MinInterval: *renewEvery, Logger: logger,
		})
		go rn.Run(ctx)
		opts.Renew = rn
	}
	px := ingress.New(opts)
```

运行：

```bash
gofmt -l ingress/ cmd/ ; go vet ./ingress/... ./cmd/... && go test -race -count=1 -v -run 'Decide|ParseRenew|RenewExtends|ARenewalNever|NotEligible|HotSandbox|InFlight|FullQueue|AConflict|ConflictsThatNever|AMissing|AFailing|Sweep|RunStops|ConcurrentPublishers|ActivityTable|TheProviderReports|AllowedRequest|NotServed|SkipHeaders|OnlySandboxes|NothingBreaks|EveryWebSocket|EndToEndAccess' ./ingress/ 2>&1 | grep -E '^(--- |ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestActivityTableRemembersTheLastAccessPerNamespaceAndSandbox (0.00s)
--- PASS: TestActivityTableNeverMovesBackwards (0.00s)
--- PASS: TestActivityTableForgetAndSweep (0.00s)
--- PASS: TestActivityTableIsSafeForConcurrentUse (0.02s)
--- PASS: TestTheProviderReportsTheNamespaceAndTheRenewChoice (0.01s)
--- PASS: TestAnAllowedRequestIsOneActivityAndOneIntentWithTheRightIdentity (0.00s)
--- PASS: TestRequestsThatAreNotServedAreNotActivity (0.00s)
--- PASS: TestTheTwoSkipHeadersAreIndependentAndExact (0.01s)
--- PASS: TestOnlySandboxesThatOptedInPublishIntents (0.00s)
--- PASS: TestNothingBreaksWithoutARecorderOrAPublisher (0.00s)
--- PASS: TestEveryWebSocketMessageIsActivityToo (0.01s)
--- PASS: TestEndToEndAccessKeepsAnExpiringSandboxAlive (3.25s)
--- PASS: TestDecideEveryBranch (0.00s)
--- PASS: TestParseRenewExtend (0.00s)
--- PASS: TestRenewExtendsToNowPlusTheConfiguredAmountAndTouchesNothingElse (0.01s)
--- PASS: TestARenewalNeverShortensAndDoesNotEvenWriteForIt (0.01s)
--- PASS: TestASandboxThatIsNotEligibleIsLeftAlone (0.01s)
--- PASS: TestAHotSandboxCostsOneWritePerIntervalAndEveryIntentIsAccountedFor (0.01s)
--- PASS: TestIntentsForTheSameSandboxWhileOneIsInFlightAreDeduplicated (0.01s)
--- PASS: TestAFullQueueDropsIntentsInsteadOfBlockingTheRequest (0.00s)
--- PASS: TestAConflictMakesTheRenewerLookAgain (0.01s)
--- PASS: TestConflictsThatNeverEndAreGivenUpOn (0.02s)
--- PASS: TestAMissingSandboxIsForgottenNotCooledDown (0.02s)
--- PASS: TestAFailingAPIServerIsNotHammeredByEveryRequest (0.01s)
--- PASS: TestSweepForgetsCooldownsOnlyOnceTheyCannotMatterAnymore (0.01s)
--- PASS: TestRunStopsWhenItsContextEnds (0.00s)
--- PASS: TestConcurrentPublishersAndSweepersDoNotRace (0.02s)
--- PASS: TestConcurrentMixedTrafficIsDecidedRequestByRequest (0.33s)
PASS
ok  	example.com/miniosb/ingress	4.895s
```

## 第 5 步：重复运行与竞态

时间相关的并发代码，最怕十次里出一次。

运行：

```bash
go test -race -count=15 -run 'Decide|ParseRenew|RenewExtends|ARenewalNever|NotEligible|HotSandbox|InFlight|FullQueue|AConflict|ConflictsThatNever|AMissing|AFailing|Sweep|RunStops|ConcurrentPublishers|ActivityTable|TheProviderReports|AllowedRequest|NotServed|SkipHeaders|OnlySandboxes|NothingBreaks|EveryWebSocket|EndToEndAccess' ./ingress/ 2>&1 | tail -5
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/ingress	56.596s
```

## 第 6 步：变异验证

48 个变异，每个拆掉一条保护，要求测试变红（必须是真正的 `--- FAIL` 或 panic，编译失败不算）。按保护的内容分：

- **注解解析**：先乘后比（溢出）/ 上下限差一 / 空白；
- **策略**：七种"不该续却续了"（删除中、没有过期时间、没选择、没就绪、已过期、边界）/ 延长量从当前时间算起 / 不检查增益 / 增益边界 / 不检查是否真的延长；
- **入口**：去重、冷却、冷却边界、队列满了阻塞、处理完不清在途、不进冷却、沙箱没了还留着记录；
- **读写**：**写不带 `resourceVersion`**（会覆盖别人设的更晚的时间）/ 冲突不重试 / 重试无界 / 404 不算没了 / 各计数器 / 清扫的边界和期限；
- **活跃度表**：倒退、负的空闲时间、清扫边界、`Forget`、不区分命名空间；
- **接线**：两个跳过头各自的值检查、读错了头、没选择也发意图、命名空间为空、端口丢失、**在访问控制之前登记**、WebSocket 消息不算访问、`Endpoint` 丢字段；
- **端到端**：续期器根本不写。

写变异脚本时有四个没一次通过，值得记下：三个是变异本身没编译过（拿掉条件之后变量没用到——要写成 `&& false` 保持变量被引用）；一个是**真的存活**——"沙箱没了还留着冷却记录"。原因是冷却记录本来就带着时间戳，等到发现沙箱没了的时候早就过了冷却期，留不留行为上没有区别；它只是内存。所以测试改成直接断言**记录被清掉了**。

**新建 `demo/mutate-renew.sh`**

```bash
#!/usr/bin/env bash
# 变异测试（O.26）：逐个拆掉活跃度与续期里的保护，确认对应的测试会变红。
set -u
src=$(cd "$(dirname "$0")/.." && pwd)
rc=0

try() { # try <描述> <相对 ingress/ 的文件> <sed 表达式> <要运行的测试正则>
  local desc=$1 file=$2 expr=$3 pat=$4 tmp
  tmp=$(mktemp -d)
  mkdir -p "$tmp/m" && cp -r "$src/go.mod" "$src/kube" "$src/internal" "$src/ingress" "$tmp/m/"
  sed -i "$expr" "$tmp/m/ingress/$file"
  if diff -q "$src/ingress/$file" "$tmp/m/ingress/$file" >/dev/null; then
    echo "✗ 变异没有生效（sed 没匹配到）: $desc"; rc=1; rm -rf "$tmp"; return
  fi
  if (cd "$tmp/m" && go test -count=1 -timeout 90s -run "$pat" ./ingress/ >"$tmp/out" 2>&1); then
    echo "✗ 变异存活（测试没有发现）: $desc"; rc=1
  elif grep -q "\[build failed\]" "$tmp/out"; then
    echo "✗ 变异根本没编译过，这不算被抓住: $desc"; rc=1; head -3 "$tmp/out" | sed 's/^/    /'
  else
    echo "✓ 变异被抓住: $desc"
    grep -m1 -E -- "--- FAIL|panic" "$tmp/out" | sed 's/^/    /'
  fi
  rm -rf "$tmp"
}

R=renew.go
PE='TestParseRenewExtend'
DC='TestDecideEveryBranch'
PB='TestAHotSandbox|TestIntentsForTheSame|TestAFullQueue|TestAMissingSandbox|TestAFailingAPIServer'
RN='TestRenewExtends|TestARenewalNever|TestAConflict|TestConflictsThatNever'
AT='TestActivityTable'
OB='TestAnAllowedRequest|TestRequestsThatAreNotServed|TestTheTwoSkipHeaders|TestOnlySandboxesThatOptedIn'

# ---- 注解解析 ----
try "先乘成纳秒再比范围（大整数回绕）" $R 's/if err != nil || n < int64(MinRenewExtend\/time.Second) || n > int64(MaxRenewExtend\/time.Second) {/if err != nil || time.Duration(n)*time.Second < MinRenewExtend || time.Duration(n)*time.Second > MaxRenewExtend {/' "$PE"
try "下限差一" $R 's/n < int64(MinRenewExtend\/time.Second)/n <= int64(MinRenewExtend\/time.Second)/' "$PE"
try "上限差一" $R 's/n > int64(MaxRenewExtend\/time.Second)/n >= int64(MaxRenewExtend\/time.Second)/' "$PE"
try "不去掉空白" $R 's/strings.TrimSpace(s)/strings.TrimPrefix(s, "")/' "$PE"

# ---- 策略 ----
try "删除中的沙箱也续" $R 's/if o.Metadata.DeletionTimestamp != nil {/if false {/' "$DC"
try "没有过期时间的沙箱也去续（解引用空指针）" $R 's/err != nil || b.Spec.ExpireTime == nil/err != nil/' "$DC"
try "没选择也续" $R 's/^\tif !ok {$/\tif false \&\& !ok {/' "$DC"
try "没就绪也续" $R 's/b.Status.Ready < 1/b.Status.Ready < 0/' "$DC"
try "已经过期的沙箱被复活" $R 's/if !cur.After(now) {/if false {/' "$DC"
try "正好到点算没过期" $R 's/if !cur.After(now) {/if cur.Before(now) {/' "$DC"
try "延长量从当前过期时间算起，而不是从现在" $R 's/next := now.Add(extend)/next := cur.Add(extend)/' "$DC"
try "延长不够 minGain 也写" $R 's/if next.Sub(cur) < minGain || !next.After(cur) {/if !next.After(cur) {/' "$DC"
try "正好延长 minGain 算不够" $R 's/next.Sub(cur) < minGain ||/next.Sub(cur) <= minGain ||/' "$DC"
try "不检查是否真的延长了" $R 's/ || !next.After(cur) {/ {/' "$DC"

# ---- 入口：去重、冷却、队列 ----
try "在途去重失效" $R 's/^\tif r.inflight\[k\] {$/\tif false {/' "$PB"
try "入队不标记在途" $R 's/^\t\tr.inflight\[k\] = true$/\t\t_ = k/' "$PB"
try "冷却失效" $R 's/now.Sub(at) < r.opt.MinInterval/now.Sub(at) < 0*r.opt.MinInterval/' "$PB|TestAHotSandbox"
try "冷却边界差一（正好到点还在冷却）" $R 's/now.Sub(at) < r.opt.MinInterval/now.Sub(at) <= r.opt.MinInterval/' "TestAHotSandbox"
try "队列满了就阻塞请求" $R 's/^\tdefault:$/\tcase <-time.After(2 * time.Second):/' "TestAFullQueue"
try "队列满了不计数" $R 's/r.n.overflow.Add(1)/_ = r/' "TestAFullQueue|TestAHotSandbox"
try "处理完不清在途" $R 's/^\tdelete(r.inflight, k)$/\t_ = k/' "TestAHotSandbox|TestAMissingSandbox|TestIntentsForTheSame"
try "处理完不进冷却（包括不续和出错的）" $R 's/^\tr.cooldown\[k\] = r.opt.Now()$/\t_ = k/' "$PB"
try "沙箱没了还留着冷却" $R 's/^\t\tdelete(r.cooldown, k).*$/\t\t_ = k/' "TestAMissingSandbox"

# ---- 读与写 ----
try "写不带 resourceVersion 前提（会覆盖别人设的更晚的时间）" $R 's/{"metadata":{"resourceVersion":%q},"spec"/{"metadata":{"annotations":{"rv":%q}},"spec"/' "$RN"
try "冲突不重试" $R 's/^\t\t\tr.n.conflicts.Add(1)$/\t\t\tr.n.conflicts.Add(1); return false/' "$RN"
try "冲突重试次数多一次" $R 's/attempt < maxRenewAttempts;/attempt < maxRenewAttempts+1;/' "TestConflictsThatNever"
try "读到 404 不算沙箱没了" $R '0,/^\t\t\treturn true$/s//\t\t\treturn false/' "TestAMissingSandbox"
try "不续的决定不计数" $R 's/r.n.skipped.Add(1)/_ = r/' "TestARenewalNever|TestASandboxThatIsNotEligible"
try "出错不计数" $R 's/^\tr.n.errors.Add(1)$/\t_ = r/' "TestAFailingAPIServer|TestConflictsThatNever"
try "清扫的边界差一" $R 's/if at.Before(cutoff) {/if !at.After(cutoff) {/' "TestSweepForgets"
try "清扫的期限是一倍而不是两倍" $R 's/cutoff := r.opt.Now().Add(-2 \* r.opt.MinInterval)/cutoff := r.opt.Now().Add(-1 * r.opt.MinInterval)/' "TestSweepForgets"

# ---- 活跃度表 ----
try "时钟回拨时最近访问时间倒退" activity.go 's/ok \&\& !now.After(prev) {/ok \&\& !now.After(prev) \&\& false {/' "$AT"
try "空闲时间可以是负数" activity.go 's/max(t.now().Sub(at), 0)/t.now().Sub(at)/' "$AT"
try "清扫的边界差一" activity.go 's/if at.Before(cutoff) {/if !at.After(cutoff) {/' "$AT"
try "Forget 什么也不做" activity.go 's/^\tdelete(t.last, sandboxKey{namespace, sandboxID})$/\t_ = namespace/' "$AT"
try "不区分命名空间" activity.go '0,/k := sandboxKey{namespace, sandboxID}/s//k := sandboxKey{"", sandboxID}/' "$AT"

# ---- 代理里的接线 ----
try "跳过头的值不必是 skip" activity.go 's/h.Get(HeaderSkipActivity) == skipValue/h.Get(HeaderSkipActivity) != ""/' "$OB"
try "跳过续期的头的值不必是 skip" activity.go 's/h.Get(HeaderAccessRenew) == skipValue/h.Get(HeaderAccessRenew) != ""/' "$OB"
try "跳过活跃度读错了头" activity.go 's/h.Get(HeaderSkipActivity) == skipValue/h.Get(HeaderAccessRenew) == skipValue/' "$OB"
try "没选择续期的沙箱也发意图" activity.go 's/ \&\& ep.RenewExtend > 0//' "$OB"
try "活跃度记的命名空间是空的" activity.go 's/p.opt.Activity.Record(ep.Namespace, route.SandboxID)/p.opt.Activity.Record("", route.SandboxID)/' "$OB"
try "意图里没有端口" activity.go 's/Port: route.Port, ObservedAt/Port: 0, ObservedAt/' "$OB"
try "请求通过之后不登记" proxy.go 's/^\ttouch()$/\t_ = touch/' "$OB|TestEveryWebSocket"
try "在访问控制之前登记（垃圾请求也算访问）" proxy.go 's/^\tif err := acc.Check(); err != nil {$/\tp.observer(r.Header, ep, route)()\n\tif err := acc.Check(); err != nil {/' "TestRequestsThatAreNotServed"
try "WebSocket 消息不算访问" wsproxy.go 's/^\t\ttouch()$/\t\t_ = touch/' "TestEveryWebSocket"
try "Endpoint 不带命名空间" provider.go 's/Host: host, Namespace: o.Metadata.Namespace, RenewExtend: extend,/Host: host, Namespace: "", RenewExtend: extend,/' "TestTheProviderReports"
try "Endpoint 不带续期选择" provider.go 's/RenewExtend: extend,/RenewExtend: extend * 0,/' "TestTheProviderReports"

# ---- 端到端 ----
try "续期器根本不写" $R 's/_, err = res.Patch(ctx, in.Namespace, in.SandboxID, "", \[\]byte(patch))/err = nil; _ = patch/' "TestEndToEndAccess"

exit $rc
```

运行：

```bash
bash demo/mutate-renew.sh 2>&1 | grep -v '^    '
```

你应该看到（节选，时间/数字会略有出入）：

```
✓ 变异被抓住: 先乘成纳秒再比范围（大整数回绕）
✓ 变异被抓住: 下限差一
✓ 变异被抓住: 上限差一
✓ 变异被抓住: 不去掉空白
✓ 变异被抓住: 删除中的沙箱也续
✓ 变异被抓住: 没有过期时间的沙箱也去续（解引用空指针）
✓ 变异被抓住: 没选择也续
✓ 变异被抓住: 没就绪也续
✓ 变异被抓住: 已经过期的沙箱被复活
✓ 变异被抓住: 正好到点算没过期
✓ 变异被抓住: 延长量从当前过期时间算起，而不是从现在
✓ 变异被抓住: 延长不够 minGain 也写
✓ 变异被抓住: 正好延长 minGain 算不够
✓ 变异被抓住: 不检查是否真的延长了
✓ 变异被抓住: 在途去重失效
✓ 变异被抓住: 入队不标记在途
✓ 变异被抓住: 冷却失效
✓ 变异被抓住: 冷却边界差一（正好到点还在冷却）
✓ 变异被抓住: 队列满了就阻塞请求
✓ 变异被抓住: 队列满了不计数
✓ 变异被抓住: 处理完不清在途
✓ 变异被抓住: 处理完不进冷却（包括不续和出错的）
✓ 变异被抓住: 沙箱没了还留着冷却
✓ 变异被抓住: 写不带 resourceVersion 前提（会覆盖别人设的更晚的时间）
✓ 变异被抓住: 冲突不重试
✓ 变异被抓住: 冲突重试次数多一次
✓ 变异被抓住: 读到 404 不算沙箱没了
✓ 变异被抓住: 不续的决定不计数
✓ 变异被抓住: 出错不计数
✓ 变异被抓住: 清扫的边界差一
✓ 变异被抓住: 清扫的期限是一倍而不是两倍
✓ 变异被抓住: 时钟回拨时最近访问时间倒退
✓ 变异被抓住: 空闲时间可以是负数
✓ 变异被抓住: 清扫的边界差一
✓ 变异被抓住: Forget 什么也不做
✓ 变异被抓住: 不区分命名空间
✓ 变异被抓住: 跳过头的值不必是 skip
✓ 变异被抓住: 跳过续期的头的值不必是 skip
✓ 变异被抓住: 跳过活跃度读错了头
✓ 变异被抓住: 没选择续期的沙箱也发意图
✓ 变异被抓住: 活跃度记的命名空间是空的
✓ 变异被抓住: 意图里没有端口
✓ 变异被抓住: 请求通过之后不登记
✓ 变异被抓住: 在访问控制之前登记（垃圾请求也算访问）
✓ 变异被抓住: WebSocket 消息不算访问
✓ 变异被抓住: Endpoint 不带命名空间
✓ 变异被抓住: Endpoint 不带续期选择
✓ 变异被抓住: 续期器根本不写
```

运行：

```bash
go test -race -count=1 ./ingress/... ./kube/...
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/ingress	7.836s
ok  	example.com/miniosb/ingress/ws	1.592s
?   	example.com/miniosb/kube/api	[no test files]
ok  	example.com/miniosb/kube/apiserver	1.242s
ok  	example.com/miniosb/kube/batchsandbox	14.915s
ok  	example.com/miniosb/kube/client	1.037s
ok  	example.com/miniosb/kube/controller	4.773s
ok  	example.com/miniosb/kube/core	1.037s
ok  	example.com/miniosb/kube/informer	2.099s
ok  	example.com/miniosb/kube/kubelet	19.381s
ok  	example.com/miniosb/kube/nodelifecycle	3.894s
ok  	example.com/miniosb/kube/scheduler	3.114s
ok  	example.com/miniosb/kube/workqueue	1.113s
```

## 这一课留下的缺口

1. **长请求只在开头算一次。** 一条跑两个小时的命令（一个 HTTP 请求），活跃度和续期都只在请求到来时登记一次；如果它比续期的延长量还长，沙箱会在命令执行中过期。解法是请求进行中定期再登记（定时器，或者包装 `ResponseWriter` 在每次写时触发），代价是要区分"在传数据"和"挂着"。
2. **没有消费者的活跃度表。** 上游用它驱动自动暂停；miniosb 没有暂停，所以这张表目前只被测试读。服务端的课程会让它出现在沙箱详情里。
3. **一把锁。** `ActivityTable` 是一个互斥锁保护一个 map，每个请求都要拿一次。几万 QPS 时会成为热点；分片（按沙箱 ID 哈希到 N 把锁）是常规做法。
4. **意图在内存里，进程重启就丢。** 只是"提示"，丢了下一个请求会再发；但如果有多个 ingress 副本，每个都有自己的冷却，同一个沙箱的续期频率是副本数倍——上游用 Redis 做分布式去重就是为了这个。
5. **`resourceVersion` 冲突在控制器忙的时候会很多。** 5 次重试够不够取决于控制器写状态有多频繁；更好的做法是对 `expireTime` 单独设一个 subresource。
6. **`cmd/ingress` 的接线没有自动化测试。** `-renew-on-access` 和 nil 接口陷阱都在 `main` 里。
7. **注解是唯一的选择渠道。** 服务端创建沙箱时应该校验范围并拒绝非法值（后面的课）；读取方现在只能保守地当作没选择。

下一课（O.27）：服务端——生命周期 API 的骨架。

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 未通过访问控制的请求也记活跃 | 任何人发垃圾请求就能让沙箱永不过期，O.23 白做；通过之后才算，404/503 也不算 |
| 每个请求都去写 API | 一个沙箱每秒一万请求就是每秒一万次写；三道内存关口 + 有界队列 |
| 续期可能缩短过期时间 | 读写之间用户手动续得更晚会被覆盖回去；目标不晚于当前就什么都不做，写用乐观并发保证失败而非覆盖 |
| 给已过期的沙箱续期 | 控制器马上要删它，续期只会制造竞态；已过期的不能复活 |
| 跳过续期头同时也跳过活跃度 | 两个信号互相独立，活动确实发生了；值必须恰好是 `skip`，其他一律忽略 |

## 思考题

1. （原理）为什么发布续期意图不能阻塞请求，队列满了还要丢？
2. （变形）为什么要“三方同意”？
3. （场景）怎么证明一个沙箱不会被垃圾请求续命？

## 艾宾浩斯复习区

**次日**：不看代码，说出续期决策的 7 条设计纪律。
**第 4 天**：手写续期决策的纯函数 `decide(now, expire, extend, state) → 新过期时间 or 不动`，并用表格测试覆盖已过期、正在删除、只延长。

- 答案要点（先自己做，再看答案）
    1. 续期是锦上添花，丢一次只会让它晚一点，不会让沙箱更早过期（下个请求还会再试）；阻塞请求则会直接拖慢用户体验。
    2. 服务端运维要能全局关掉，ingress 要能本地关掉，沙箱要能自己声明每次延长多少（防止被无限续命）；任何一方否决就不续。
    3. 构造未带凭据/签名过期/404 的请求，断言活跃度表与续期队列都没有任何变化。

> ⚠️
>
> **需核对**：上游用 Redis 队列传递意图（OSEP-0009/0024），本课用进程内结构复刻语义；多副本 ingress 的一致性不在本课范围。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.25 Ingress：WebSocket 代理](O.25-Ingress%EF%BC%9AWebSocket-%E4%BB%A3%E7%90%86.md)　｜　下一篇：[O.27 Server：生命周期 API 骨架](O.27-Server%EF%BC%9A%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F-API-%E9%AA%A8%E6%9E%B6.md)
