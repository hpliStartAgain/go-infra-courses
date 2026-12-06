# O.10 组装 egress sidecar：策略 API、启动顺序与"撤销要真的撤销"

> 必修 ｜ 建议 120 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 120 分钟｜前置：O.6、O.7、O.8、O.9｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

把前四课的零件装成能运行的 **egress sidecar** 进程，补上策略 API（`PUT` 整体替换、`PATCH` 追加）。回答组装层面决定安全组件是否可靠的几个问题：**启动顺序**、**失败时的姿态**（崩了/重启/被删，沙箱是放开还是锁死）、**热更新如何原子地同时影响 DNS 层与网络层**，以及**撤销要真的撤销**（策略删除后，之前解析到的 IP 不能等租约到期才失效）。最后在独立网络命名空间里用非特权用户把完整链路走一遍。

## 为什么要有这一课（和你的工作的联系）

安全组件的“组装”比算法更容易出错：顺序反了，就有一段时间沙箱是裸奔的；撤销只改了未来、不管已发的放行，就是“删了白名单还能访问”。这些问题在你做任何网关、准入控制、权限系统时都会遇到。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `10-o10`。
**这一课做什么：把前四课的零件装成一个能运行的 sidecar 进程，并补上让它能被运维的最后一块——策略 API。**

之前做好的零件：策略引擎（O.6）、DNS 代理（O.7）、nftables 规则（O.8）、租约（O.9）。现在要回答几个"组装"层面的问题，它们决定了这个安全组件是否**可靠**：

1. **启动顺序**。先起 DNS 代理还是先装防火墙？防火墙装失败了怎么办？
2. **失败时的姿态**。sidecar 崩了、重启了、被删了，沙箱是被放开还是被锁死？
3. **运行中改策略**：`PUT`（整体替换）和 `PATCH`（追加规则）的语义，以及它们如何**原子地**同时影响 DNS 层和网络层。
4. **撤销要真的撤销**。把 `pypi.org` 从白名单里删掉之后，程序之前解析到的 `pypi.org` 的 IP 还在放行集合里，要等租约过期（最长一小时）才失效——这对安全组件来说是不可接受的。必须在策略更新时主动撤销。

本课还会修改前面的两个文件（`Engine` 加一个原子的 `Update`，`Leases` 记录"每个 IP 是因为哪个域名被放行的"），并扩展测试工具，最后用**完整的链路测试**收尾：在独立网络命名空间里启动真正的 sidecar，以非特权用户的身份——被重定向的 DNS 查询、被放行的连接、被拒绝的连接、热更新策略后的撤销——全部走一遍。

**设计决定一览：**

| 问题 | 决定 | 理由 |
| --- | --- | --- |
| 启动顺序 | ① 先绑定 DNS 与 API 端口 ② 再加载 nftables ③ 最后才把 `/healthz` 置为就绪 | DNS 端口必须先确定（nftables 要把 53 重定向过去）；就绪探针为真意味着**两道防线都已就位** |
| nft 加载失败 | 进程**启动失败退出** | 沙箱绝不能在"以为有防护其实没有"的状态下运行；容器崩溃会让 Pod 保持 NotReady，沙箱不可用——这是正确的失败方式 |
| sidecar 退出时 | **不**删除 nftables 规则 | 规则留在内核里，sidecar 挂掉后沙箱流量依然受限（DNS 重定向到无人监听的端口，等于所有解析失败）——**失败即关闭**。重启后新进程会原子地替换整张表 |
| `PUT /policy` | 整体替换 | 简单、可预测 |
| `PATCH /policy` | 把新规则放到**最前面**（相同的规则先去重） | 规则是"先匹配先生效"，后到的指令应该能覆盖先前的：先 `allow pypi.org`，之后 `PATCH deny pypi.org` 必须生效 |
| API 鉴权 | 请求头 `OPENSANDBOX-EGRESS-AUTH`；`/healthz` 免鉴权 | 与 OpenSandbox 一致；探针不带令牌 |
| 未知 JSON 字段 | **拒绝**（400） | Go 的 `encoding/json` 默认悄悄忽略未知字段，而且字段名大小写不敏感。用户把 `defaultAction` 拼成 `default_action`，策略就悄悄变成"默认拒绝"。安全配置里，"静默忽略"比"报错"危险得多 |

**第 1 步：`Engine.Update`——原子的读-改-写。** `PATCH` 需要"读当前策略 → 修改 → 写回"。如果在 `Engine` 外面做（先 `Current()` 再 `Set()`），两个并发的 `PATCH` 会互相覆盖（丢失更新）。所以把整个读改写放进 `Engine` 的互斥锁里：`Update(fn)`。

顺便把 `Set` 里"逐个 Applier 应用、失败回滚"的逻辑抽成 `applyLocked`，`Set` 和 `Update` 共用。

**修改 `egress/engine.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
// Set 事务性地替换策略：全部 Applier 成功才生效，否则保持旧策略并回滚已成功的 Applier。
func (e *Engine) Set(p Policy) error {
	next, err := Compile(p, e.opt)
	if err != nil {
		return err
	}
	e.mu.Lock()
	defer e.mu.Unlock()
	old := e.cur.Load()
	for i, a := range e.apps {
```

新：

```go
// Set 事务性地替换策略：全部 Applier 成功才生效，否则保持旧策略并回滚已成功的 Applier。
func (e *Engine) Set(p Policy) error {
	next, err := Compile(p, e.opt)
	if err != nil {
		return err
	}
	e.mu.Lock()
	defer e.mu.Unlock()
	return e.applyLocked(next)
}

// Update 在锁内完成"读当前策略 → 修改 → 编译 → 应用"，避免并发的读改写互相覆盖。
func (e *Engine) Update(fn func(cur Policy) Policy) error {
	e.mu.Lock()
	defer e.mu.Unlock()
	next, err := Compile(fn(e.cur.Load().Policy()), e.opt)
	if err != nil {
		return err
	}
	return e.applyLocked(next)
}

// applyLocked 依次应用到所有 Applier，全部成功才切换；调用方必须持有 e.mu。
func (e *Engine) applyLocked(next *Compiled) error {
	old := e.cur.Load()
	for i, a := range e.apps {
```

**第 2 步：策略 API。** 放在 `egress` 包里，只依赖 `Engine`，不关心 DNS 和 nftables 的细节——这是分层的好处：API 层可以用纯内存的 `Engine` 测试。

`decodePolicy` 是最关键的一个函数：限制请求体大小（1 MiB）、`DisallowUnknownFields`、并且只允许**一个** JSON 值（不允许后面拖着垃圾内容——`json.Decoder` 解完第一个值就停了，不会发现后面还有数据，所以要再 `Decode` 一次期望得到 `io.EOF`）。

`PATCH` 的合并逻辑 `mergeRules` 用 `parseTarget(...).String()` 得到**规范化**的目标文本来比较重复：`Pypi.org.` 和 `pypi.org` 是同一个目标。

**新建 `egress/api.go`**

```go
package egress

import (
	"encoding/json"
	"errors"
	"io"
	"net/http"

	"example.com/miniosb/internal/httpx"
)

// AuthHeader 是策略 API 的访问令牌请求头（与 OpenSandbox 一致）。
const AuthHeader = "OPENSANDBOX-EGRESS-AUTH"

// API 是 sidecar 的 HTTP 管理接口。
type API struct {
	Engine *Engine
	Token  string // 为空表示不鉴权
	Ready  func() bool
	Status func() map[string]any // 附加的状态字段（模式、租约数等）
}

// Handler 返回带鉴权的路由。
func (a *API) Handler() http.Handler {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /healthz", func(w http.ResponseWriter, r *http.Request) {
		if a.Ready != nil && !a.Ready() {
			httpx.WriteJSON(w, http.StatusServiceUnavailable, map[string]string{"status": "starting"})
			return
		}
		httpx.WriteJSON(w, http.StatusOK, map[string]string{"status": "ok"})
	})
	mux.HandleFunc("GET /status", func(w http.ResponseWriter, r *http.Request) {
		st := map[string]any{"rules": len(a.Engine.Current().Policy().Egress)}
		if a.Status != nil {
			for k, v := range a.Status() {
				st[k] = v
			}
		}
		httpx.WriteJSON(w, http.StatusOK, st)
	})
	mux.HandleFunc("GET /policy", func(w http.ResponseWriter, r *http.Request) {
		httpx.WriteJSON(w, http.StatusOK, a.Engine.Current().Policy())
	})
	mux.HandleFunc("PUT /policy", a.put)
	mux.HandleFunc("PATCH /policy", a.patch)
	return httpx.Chain(mux, httpx.RequireToken(AuthHeader, a.Token, "/healthz"))
}

// decodePolicy 严格解析请求体：大小受限、不许未知字段、只许一个 JSON 值。
func decodePolicy(w http.ResponseWriter, r *http.Request) (Policy, error) {
	var p Policy
	dec := json.NewDecoder(http.MaxBytesReader(w, r.Body, 1<<20))
	dec.DisallowUnknownFields()
	if err := dec.Decode(&p); err != nil {
		return p, err
	}
	if err := dec.Decode(&struct{}{}); !errors.Is(err, io.EOF) {
		return p, errors.New("unexpected data after JSON value")
	}
	return p, nil
}

func (a *API) put(w http.ResponseWriter, r *http.Request) {
	p, err := decodePolicy(w, r)
	if err != nil {
		httpx.WriteError(w, http.StatusBadRequest, "INVALID_POLICY", err.Error())
		return
	}
	a.commit(w, func() error { return a.Engine.Set(p) })
}

func (a *API) patch(w http.ResponseWriter, r *http.Request) {
	add, err := decodePolicy(w, r)
	if err != nil {
		httpx.WriteError(w, http.StatusBadRequest, "INVALID_POLICY", err.Error())
		return
	}
	if add.DefaultAction != "" {
		httpx.WriteError(w, http.StatusBadRequest, "INVALID_POLICY", "PATCH only adds rules; use PUT to change defaultAction")
		return
	}
	a.commit(w, func() error {
		return a.Engine.Update(func(cur Policy) Policy { cur.Egress = mergeRules(cur.Egress, add.Egress); return cur })
	})
}

// commit 执行变更；语法错误是 400，应用到内核失败是 500，成功则回显生效后的策略。
func (a *API) commit(w http.ResponseWriter, apply func() error) {
	if err := apply(); err != nil {
		status, code := http.StatusInternalServerError, "APPLY_FAILED"
		if errors.Is(err, errInvalid) {
			status, code = http.StatusBadRequest, "INVALID_POLICY"
		}
		httpx.WriteError(w, status, code, err.Error())
		return
	}
	httpx.WriteJSON(w, http.StatusOK, a.Engine.Current().Policy())
}

// mergeRules 把 add 放到 cur 前面；cur 里与 add 重复（动作和规范化目标都相同）的规则被去掉。
func mergeRules(cur, add []Rule) []Rule {
	key := func(r Rule) string {
		t, err := parseTarget(r.Target)
		if err != nil {
			return string(r.Action) + "|" + r.Target // 非法目标稍后会被 Compile 拒绝，这里只要不崩
		}
		return string(r.Action) + "|" + t.String()
	}
	dup := map[string]bool{}
	for _, r := range add {
		dup[key(r)] = true
	}
	out := append([]Rule(nil), add...)
	for _, r := range cur {
		if !dup[key(r)] {
			out = append(out, r)
		}
	}
	return out
}
```

`commit` 里用到了 `errInvalid`：要区分"请求有问题（400）"和"内核加载失败（500）"。`Compile` 返回的错误是语法类错误，`Applier` 返回的是执行类错误。让 `Compile` 的错误都包装上 `errInvalid`，`errors.Is` 就能判断。这是 Go 里区分错误类别的惯用法——**哨兵错误 + `%w` 包装**。

**修改 `egress/policy.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
import (
	"fmt"
	"net/netip"
)
```

新：

```go
import (
	"errors"
	"fmt"
	"net/netip"
)

// errInvalid 标记"策略本身不合法"的错误，与"策略合法但应用失败"区分开。
var errInvalid = errors.New("invalid policy")
```

旧：

```go
func Compile(p Policy, opt Options) (*Compiled, error) {
	if len(p.Egress) > maxRules {
```

新：

```go
func Compile(p Policy, opt Options) (*Compiled, error) {
	c, err := compile(p, opt)
	if err != nil {
		return nil, fmt.Errorf("%w: %w", errInvalid, err)
	}
	return c, nil
}

func compile(p Policy, opt Options) (*Compiled, error) {
	if len(p.Egress) > maxRules {
```

**第 3 步：让撤销真的撤销——`Leases` 记住"来源域名"。**

现在的租约只记 IP 和到期时间，不记"这个 IP 是因为哪个域名被放行的"。于是 `PUT` 一份不再包含 `pypi.org` 的策略后，`pypi.org` 的 IP 仍在放行集合里。修复：

- 每个 IP 记一个**来源名字的集合**（`owners`）。同一个 IP 可能被多个域名指向（共享 CDN），只要**任一**来源仍被新策略允许，就应该保留；
- `Add(answers)` 保持原样（来源记为空串 `""`，表示"无条件"，永远不被策略更新撤销——给 O.9 的测试和不关心来源的调用方用）；新增 `AddFor(name, answers)`；
- `Applier` 在应用新策略时，用 `next.Domain(owner)` 判断每个租约是否仍然合法，**只把仍然合法的写进新表**；成功后再把不合法的从账本里删除。"先加载成功再改账本"和 O.9 的原则一致——加载失败时账本不变，`Engine` 的回滚才能把世界还原。

一个已知的小窗口：策略更新的瞬间，一个按旧策略已经放行的 DNS 查询如果恰好在撤销之后才执行 `Add`，会把租约又加回去。这个窗口只有毫秒级，而且这个租约最多存活到 TTL；严格消除它需要让 DNS 判定和 `Add` 处在同一个临界区。我们接受这个权衡并在这里记下。

**修改 `egress/nft/leases.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	mu  sync.Mutex
	exp map[netip.Addr]time.Time
}
```

新：

```go
	mu     sync.Mutex
	exp    map[netip.Addr]time.Time
	owners map[netip.Addr]map[string]struct{} // 每个 IP 是因为哪些域名被放行的；"" 表示无条件
}
```

旧：

```go
now: time.Now, exp: map[netip.Addr]time.Time{}}, nil
```

新：

```go
now: time.Now, exp: map[netip.Addr]time.Time{}, owners: map[netip.Addr]map[string]struct{}{}}, nil
```

旧：

```go
		if !e.After(now) {
			delete(l.exp, a)
		}
```

新：

```go
		if !e.After(now) {
			delete(l.exp, a)
			delete(l.owners, a)
		}
```

旧：

```go
// Add 为一批 DNS 答案建立（或刷新）租约。任何一步失败都返回错误，且不改变账本——调用方应当据此让 DNS 查询失败。
func (l *Leases) Add(answers []dnsmsg.Answer) error {
	l.mu.Lock()
```

新：

```go
// Add 为一批 DNS 答案建立（或刷新）无条件租约（来源为空，不会被策略更新撤销）。
func (l *Leases) Add(answers []dnsmsg.Answer) error { return l.AddFor("", answers) }

// registerLocked 把 name 记为这些 IP 的来源之一。
func (l *Leases) registerLocked(name string, answers []dnsmsg.Answer) {
	for _, a := range answers {
		addr := a.Addr.Unmap()
		if l.owners[addr] == nil {
			l.owners[addr] = map[string]struct{}{}
		}
		l.owners[addr][name] = struct{}{}
	}
}

// AddFor 为 name 解析出的一批答案建立（或刷新）租约。任何一步失败都返回错误，且不改变账本——调用方应当据此让 DNS 查询失败。
func (l *Leases) AddFor(name string, answers []dnsmsg.Answer) error {
	l.mu.Lock()
```

旧：

```go
	if len(todo) == 0 {
		return nil
	}
```

新：

```go
	if len(todo) == 0 {
		l.registerLocked(name, answers)
		return nil
	}
```

旧：

```go
	for _, it := range todo {
		l.exp[it.addr] = it.exp
	}
	return nil
}
```

新：

```go
	for _, it := range todo {
		l.exp[it.addr] = it.exp
	}
	l.registerLocked(name, answers)
	return nil
}
```

旧：

```go
	return func(_ string, answers []dnsmsg.Answer) error { return l.Add(answers) }
```

新：

```go
	return func(name string, answers []dnsmsg.Answer) error { return l.AddFor(name, answers) }
```

旧：

```go
func (l *Leases) Applier() egress.Applier {
	return func(_, next *egress.Compiled) error {
		l.mu.Lock()
		defer l.mu.Unlock()
		script, err := Ruleset(next, l.cfg, l.snapshotLocked(l.now()))
		if err != nil {
			return err
		}
		ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
		defer cancel()
		return l.r.Run(ctx, script, false)
	}
}
```

新：

```go
func (l *Leases) Applier() egress.Applier {
	return func(_, next *egress.Compiled) error {
		l.mu.Lock()
		defer l.mu.Unlock()
		now := l.now()
		keep := map[netip.Addr]bool{}
		for a := range l.exp {
			if l.allowedUnder(next, a) {
				keep[a] = true
			}
		}
		var live []Lease
		for _, ls := range l.snapshotLocked(now) {
			if keep[ls.Addr] {
				live = append(live, ls)
			}
		}
		script, err := Ruleset(next, l.cfg, live)
		if err != nil {
			return err
		}
		ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
		defer cancel()
		if err := l.r.Run(ctx, script, false); err != nil {
			return err // 加载失败：账本原样保留，Engine 回滚时才能恢复
		}
		for a := range l.exp { // 加载成功后才撤销不再合法的租约
			if !keep[a] {
				delete(l.exp, a)
				delete(l.owners, a)
			}
		}
		return nil
	}
}

// allowedUnder 判断 a 的租约在策略 c 下是否仍然合法：来源为空（无条件），或任一来源域名仍被允许。
func (l *Leases) allowedUnder(c *egress.Compiled, a netip.Addr) bool {
	owners := l.owners[a]
	if len(owners) == 0 {
		return true
	}
	for name := range owners {
		if name == "" || c.Domain(name).Allow {
			return true
		}
	}
	return false
}
```

**第 4 步：装配 `sidecar` 包。** 这里就是上面设计表的实现。几处值得注意的细节：

- **端口先于规则**：nftables 要把 53 重定向到 DNS 代理的端口。配置里写端口 `0`（让系统选）时，必须先绑定得到真实端口，再把它填进 `nft.Config.DNSPort`、再创建 `Leases`。所以 `Start` 的顺序是：绑定 DNS → 创建 `Leases` 并挂到代理 → 绑定 API → 开始服务 → **加载 nftables** → 置就绪；
- DNS 代理在 nftables 加载**之前**就开始服务了。这段窗口里 `OnAnswer` 往不存在的表里加元素会失败 → 查询得到 SERVFAIL（失败即关闭），不会有"拿到了 IP 却没被登记"的情况；
- **加载失败 → `Start` 返回错误 → 进程退出**，见设计表；
- `Close` 默认**不**删除 nftables 规则（`TeardownOnClose` 仅供测试和一次性场景使用）。

**新建 `egress/sidecar/sidecar.go`**

```go
// Package sidecar 把策略引擎、DNS 代理、nftables 与管理 API 组装成一个 egress sidecar。
package sidecar

import (
	"context"
	"errors"
	"fmt"
	"net"
	"net/http"
	"sync/atomic"
	"time"

	"example.com/miniosb/egress"
	"example.com/miniosb/egress/nft"
	"example.com/miniosb/internal/netutil"
)

// 两种工作模式。
const (
	ModeDNS    = "dns"     // 只做 DNS 层过滤
	ModeDNSNFT = "dns+nft" // DNS 层 + nftables 网络层（默认）
)

// Config 是 sidecar 的配置。
type Config struct {
	Mode     string
	APIAddr  string // 默认 ":18080"
	DNSAddr  string // 默认 "127.0.0.1:15353"，端口 0 表示自动选择
	Upstream string // 上游 DNS "host:port"

	Token   string        // 管理 API 令牌，为空则不鉴权
	Policy  egress.Policy // 初始策略
	Options egress.Options
	NFT     nft.Config
	Lease   nft.LeaseOptions
	Runner  nft.Runner // 默认 nft.ExecRunner{}

	// TeardownOnClose 为 true 时，Close 会删除 nftables 表。默认 false：sidecar 退出后规则保留，沙箱保持受限。
	TeardownOnClose bool
	Logf            func(format string, args ...any)
}

// Sidecar 是一个运行中的（或待运行的）egress sidecar。
type Sidecar struct {
	cfg    Config
	Engine *egress.Engine
	Leases *nft.Leases // 仅 dns+nft 模式

	proxy   *egress.DNSProxy
	ready   atomic.Bool
	api     *http.Server
	stopDNS func()
	apiAddr string
	dnsAddr string
}

// New 校验配置并创建 Sidecar（还没有监听任何端口）。
func New(cfg Config) (*Sidecar, error) {
	switch cfg.Mode {
	case "":
		cfg.Mode = ModeDNSNFT
	case ModeDNS, ModeDNSNFT:
	default:
		return nil, fmt.Errorf("unknown mode %q (want %q or %q)", cfg.Mode, ModeDNS, ModeDNSNFT)
	}
	if cfg.APIAddr == "" {
		cfg.APIAddr = ":18080"
	}
	if cfg.DNSAddr == "" {
		cfg.DNSAddr = "127.0.0.1:15353"
	}
	if cfg.Runner == nil {
		cfg.Runner = nft.ExecRunner{}
	}
	if cfg.Logf == nil {
		cfg.Logf = func(string, ...any) {}
	}
	if cfg.Upstream == "" {
		return nil, errors.New("upstream DNS is required")
	}
	eng, err := egress.NewEngine(cfg.Policy, cfg.Options)
	if err != nil {
		return nil, err
	}
	s := &Sidecar{cfg: cfg, Engine: eng}
	s.proxy = &egress.DNSProxy{Policy: eng, Upstream: cfg.Upstream, Logf: cfg.Logf}
	return s, nil
}

// Addrs 返回 API 和 DNS 实际监听的地址（Start 之后有效）。
func (s *Sidecar) Addrs() (api, dns string) { return s.apiAddr, s.dnsAddr }

// Ready 表示两道防线都已就位。
func (s *Sidecar) Ready() bool { return s.ready.Load() }

// Start 绑定端口、加载规则、开始服务。nftables 加载失败时返回错误（调用方应当退出进程）。
func (s *Sidecar) Start() error {
	// ① 先绑定 DNS，得到真实端口。
	pc, l, err := netutil.ListenPair(s.cfg.DNSAddr)
	if err != nil {
		return fmt.Errorf("dns listen: %w", err)
	}
	s.dnsAddr = pc.LocalAddr().String()
	s.stopDNS = func() { pc.Close(); l.Close() }

	if s.cfg.Mode == ModeDNSNFT {
		s.cfg.NFT.DNSPort = pc.LocalAddr().(*net.UDPAddr).Port
		leases, err := nft.NewLeases(s.cfg.Runner, s.cfg.NFT, s.cfg.Lease)
		if err != nil {
			s.stopDNS()
			return err
		}
		s.Leases = leases
		s.proxy.OnAnswer = leases.OnAnswer() // fail-closed：登记失败就让查询 SERVFAIL
	}

	// ② 再绑定 API。
	apiLn, err := net.Listen("tcp", s.cfg.APIAddr)
	if err != nil {
		s.stopDNS()
		return fmt.Errorf("api listen: %w", err)
	}
	s.apiAddr = apiLn.Addr().String()
	api := &egress.API{Engine: s.Engine, Token: s.cfg.Token, Ready: s.Ready, Status: s.status}
	s.api = &http.Server{Handler: api.Handler(), ReadHeaderTimeout: 10 * time.Second}

	go s.proxy.ServeUDP(pc)
	go s.proxy.ServeTCP(l)
	go s.api.Serve(apiLn)

	// ③ 加载 nftables（立刻用当前策略加载一次）。失败 → 整个启动失败。
	if s.Leases != nil {
		if err := s.Engine.AddApplier(s.Leases.Applier()); err != nil {
			s.Close()
			return fmt.Errorf("loading nftables (refusing to run unprotected): %w", err)
		}
	}
	s.ready.Store(true)
	return nil
}

func (s *Sidecar) status() map[string]any {
	st := map[string]any{"mode": s.cfg.Mode, "ready": s.Ready()}
	if s.Leases != nil {
		st["leases"] = s.Leases.Len()
	}
	return st
}

// Close 停止服务。默认不删除 nftables 规则。
func (s *Sidecar) Close() {
	s.ready.Store(false)
	if s.api != nil {
		ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
		s.api.Shutdown(ctx)
		cancel()
	}
	if s.stopDNS != nil {
		s.stopDNS()
	}
	if s.cfg.TeardownOnClose && s.Leases != nil {
		nft.Teardown(context.Background(), s.cfg.Runner, s.cfg.NFT)
	}
}

// Run 启动并一直运行到 ctx 结束。
func (s *Sidecar) Run(ctx context.Context) error {
	if err := s.Start(); err != nil {
		return err
	}
	if s.Leases != nil {
		go s.Leases.RunPruner(ctx, time.Minute)
	}
	<-ctx.Done()
	s.Close()
	return nil
}
```

**第 5 步：`cmd/egress`——命令行入口。** 把 O.7 里那个只会起 DNS 代理的临时版本整个换掉。配置来自命令行参数，几个敏感/部署相关的也能从环境变量取（令牌放在命令行参数里会被同机的其他进程用 `ps` 看到）。

**`-bypass-uid` 默认取当前进程自己的 UID。** 这样 sidecar 自己发出的上游 DNS 查询不会被自己的 `redirect` 规则重定向回来形成死循环。部署时 sidecar 必须使用一个**和沙箱应用不同的专用 UID**，否则沙箱里的应用进程（同一个 UID）也被豁免了，整个过滤就形同虚设——这是这类 sidecar 部署里最容易犯的配置错误，所以启动时会打印当前使用的 UID，提醒运维核对。

**整体替换为 `cmd/egress/main.go`**

```go
// 命令 egress 是出站控制 sidecar：DNS 代理 + nftables + 策略管理 API。
package main

import (
	"context"
	"encoding/json"
	"flag"
	"log"
	"os"
	"os/signal"
	"strings"
	"syscall"
	"time"

	"example.com/miniosb/egress"
	"example.com/miniosb/egress/nft"
	"example.com/miniosb/egress/sidecar"
)

func env(key, def string) string {
	if v := os.Getenv(key); v != "" {
		return v
	}
	return def
}

func split(s string) []string {
	var out []string
	for _, p := range strings.Split(s, ",") {
		if p = strings.TrimSpace(p); p != "" {
			out = append(out, p)
		}
	}
	return out
}

func main() {
	mode := flag.String("mode", env("EGRESS_MODE", sidecar.ModeDNSNFT), "dns 或 dns+nft")
	apiAddr := flag.String("api-listen", env("EGRESS_API_ADDR", ":18080"), "策略 API 监听地址")
	dnsAddr := flag.String("dns-listen", env("EGRESS_DNS_ADDR", "127.0.0.1:15353"), "DNS 代理监听地址")
	upstream := flag.String("upstream", env("EGRESS_UPSTREAM", ""), "上游 DNS（host:port）；为空则读 /etc/resolv.conf")
	policyJSON := flag.String("policy", env("EGRESS_INITIAL_POLICY", `{"defaultAction":"deny"}`), "初始策略（JSON）")
	bypassUID := flag.Int("bypass-uid", os.Geteuid(), "不受过滤的 sidecar UID，必须不同于沙箱应用的 UID；-1 表示不豁免")
	alwaysDeny := flag.String("always-deny", env("EGRESS_ALWAYS_DENY", "169.254.169.254"), "用户策略无法覆盖的拒绝目标（逗号分隔）")
	alwaysAllow := flag.String("always-allow", env("EGRESS_ALWAYS_ALLOW", ""), "用户策略无法覆盖的放行目标（逗号分隔）")
	minTTL := flag.Duration("min-ttl", 30*time.Second, "DNS 租约的最短有效期")
	maxTTL := flag.Duration("max-ttl", time.Hour, "DNS 租约的最长有效期")
	flag.Parse()
	token := os.Getenv("EGRESS_AUTH_TOKEN") // 令牌只从环境变量取，避免出现在进程列表里

	var pol egress.Policy
	if err := json.Unmarshal([]byte(*policyJSON), &pol); err != nil {
		log.Fatalf("初始策略 JSON 无效: %v", err)
	}
	up := *upstream
	if up == "" {
		data, _ := os.ReadFile("/etc/resolv.conf")
		var err error
		if up, err = egress.UpstreamFromResolvConf(string(data)); err != nil {
			log.Fatal(err)
		}
	}
	s, err := sidecar.New(sidecar.Config{
		Mode: *mode, APIAddr: *apiAddr, DNSAddr: *dnsAddr, Upstream: up, Token: token,
		Policy:  pol,
		Options: egress.Options{AlwaysDeny: split(*alwaysDeny), AlwaysAllow: split(*alwaysAllow)},
		NFT:     nft.Config{BypassUID: *bypassUID},
		Lease:   nft.LeaseOptions{MinTTL: *minTTL, MaxTTL: *maxTTL},
		Logf:    log.Printf,
	})
	if err != nil {
		log.Fatal(err)
	}
	ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
	defer stop()
	log.Printf("egress 启动：模式=%s 上游=%s 豁免 UID=%d（必须与沙箱应用的 UID 不同）", *mode, up, *bypassUID)
	if err := s.Run(ctx); err != nil {
		log.Fatalf("启动失败: %v", err)
	}
	log.Print("egress 已退出（nftables 规则保留，沙箱仍受限）")
}
```

**第 6 步：测试工具补一个函数。** 完整链路测试里，"沙箱里的应用"要以 `nobody` 身份向一个**任意**的 DNS 服务器地址发 DNS 查询（期望被重定向到我们的代理）。DNS 报文是二进制的，包含 `\0` 字节，不能通过命令行参数传递——所以用十六进制字符串传进去、再用十六进制取回来。

**修改 `internal/nstest/nstest.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
// TCPRoundTripAs 以 uid
```

新：

```go
// UDPQueryAs 以 uid 的身份向 addr 发一个二进制 UDP 包并等待回包（用十六进制在进程间传递），失败返回 nil。
func UDPQueryAs(uid int, addr string, req []byte) []byte {
	host, port, _ := net.SplitHostPort(addr)
	script := fmt.Sprintf(`import socket,sys
s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM); s.settimeout(1.5)
s.sendto(bytes.fromhex(sys.argv[1]),(%q,%s)); sys.stdout.write(s.recvfrom(4096)[0].hex())`, host, port)
	cmd := exec.Command("python3", "-c", script, hex.EncodeToString(req))
	asUser(cmd, uid)
	out, err := cmd.Output()
	if err != nil {
		return nil
	}
	b, _ := hex.DecodeString(string(out))
	return b
}

// TCPRoundTripAs 以 uid
```

旧：

```go
import (
	"fmt"
```

新：

```go
import (
	"encoding/hex"
	"fmt"
```

**第 7 步：测试。** 三个层次：

1. **API 单测**（`egress` 包，只用内存 `Engine`）：鉴权、`GET/PUT/PATCH` 的语义、严格解码（未知字段、尾随垃圾、过大的体）、错误码分类（400 vs 500）、并发 `PATCH` 不丢更新；
2. **租约撤销**（`nft` 包，假 Runner）：来源域名被撤销时租约被撤销；共享 IP 的两个来源只撤销一个时保留；加载失败时账本不变；
3. **完整链路**（`sidecar` 包，**真 sidecar + 真 nftables + 独立网络命名空间**）：除了启动失败的路径，下面这个故事要完整跑通——

> 初始策略是"只放行 `ok.test`"。`nobody` 向一个任意的 DNS 服务器地址（`127.0.0.9:53`）发 `ok.test` 的查询——被重定向到 sidecar，得到 `127.0.0.3`，随后连接成功。`evil.test` 查询得到 NXDOMAIN；硬编码去连 `127.0.0.4` 被拒。然后运维 `PUT` 一份去掉 `ok.test` 的策略：**同一个 IP 立刻连不上了**（租约被撤销）；再 `PATCH` 回 `ok.test`：重新解析后又通了。
> 

**新建 `egress/api_test.go`**

```go
package egress

import (
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"net/http/httptest"
	"strings"
	"sync"
	"testing"
)

func apiServer(t *testing.T, token string, appliers ...Applier) (*httptest.Server, *Engine) {
	t.Helper()
	eng, err := NewEngine(Policy{Egress: []Rule{{Allow, "pypi.org"}}}, Options{})
	if err != nil {
		t.Fatal(err)
	}
	for _, a := range appliers {
		if err := eng.AddApplier(a); err != nil {
			t.Fatal(err)
		}
	}
	api := &API{Engine: eng, Token: token}
	ts := httptest.NewServer(api.Handler())
	t.Cleanup(ts.Close)
	return ts, eng
}

func req(t *testing.T, ts *httptest.Server, method, path, body, token string) (int, string) {
	t.Helper()
	r, _ := http.NewRequest(method, ts.URL+path, strings.NewReader(body))
	if token != "" {
		r.Header.Set(AuthHeader, token)
	}
	resp, err := http.DefaultClient.Do(r)
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	b, _ := io.ReadAll(resp.Body)
	return resp.StatusCode, string(b)
}

func TestAPIAuth(t *testing.T) {
	ts, _ := apiServer(t, "s3cret")
	if c, _ := req(t, ts, "GET", "/policy", "", ""); c != 401 {
		t.Errorf("无令牌 = %d", c)
	}
	if c, _ := req(t, ts, "GET", "/policy", "", "wrong"); c != 401 {
		t.Errorf("错误令牌 = %d", c)
	}
	if c, _ := req(t, ts, "GET", "/policy", "", "s3cret"); c != 200 {
		t.Errorf("正确令牌 = %d", c)
	}
	if c, _ := req(t, ts, "GET", "/healthz", "", ""); c != 200 {
		t.Errorf("/healthz 不需要令牌，得到 %d", c)
	}
}

func TestPutReplacesAndEchoesNormalized(t *testing.T) {
	ts, eng := apiServer(t, "")
	c, body := req(t, ts, "PUT", "/policy", `{"defaultAction":"allow","egress":[{"action":"deny","target":" Evil.COM. "}]}`, "")
	if c != 200 {
		t.Fatalf("%d %s", c, body)
	}
	var got Policy
	json.Unmarshal([]byte(body), &got)
	if got.DefaultAction != Allow || len(got.Egress) != 1 || got.Egress[0].Target != "evil.com" {
		t.Fatalf("应回显规范化后的策略: %+v", got)
	}
	if eng.Domain("evil.com").Allow || !eng.Domain("pypi.org").Allow {
		t.Fatal("策略应已整体替换")
	}
}

func TestPatchPrependsAndDedups(t *testing.T) {
	ts, eng := apiServer(t, "")
	req(t, ts, "PUT", "/policy", `{"egress":[{"action":"allow","target":"a.com"},{"action":"allow","target":"b.com"}]}`, "")
	c, body := req(t, ts, "PATCH", "/policy", `{"egress":[{"action":"deny","target":"B.com"},{"action":"allow","target":"a.com."}]}`, "")
	if c != 200 {
		t.Fatalf("%d %s", c, body)
	}
	pol := eng.Current().Policy()
	want := []Rule{{Deny, "b.com"}, {Allow, "a.com"}, {Allow, "b.com"}}
	if fmt.Sprint(pol.Egress) != fmt.Sprint(want) {
		t.Fatalf("得到 %v，期望 %v（新规则在最前，重复的 allow a.com 被去掉）", pol.Egress, want)
	}
	if eng.Domain("b.com").Allow {
		t.Fatal("后到的 deny b.com 必须压过先前的 allow b.com")
	}
	if c, _ := req(t, ts, "PATCH", "/policy", `{"defaultAction":"allow"}`, ""); c != 400 {
		t.Errorf("PATCH 不允许改 defaultAction，得到 %d", c)
	}
}

func TestStrictDecoding(t *testing.T) {
	ts, eng := apiServer(t, "")
	before := eng.Current().Policy()
	bad := map[string]string{
		"未知字段（拼写错误）": `{"default_action":"allow"}`,
		"尾随垃圾":       `{"defaultAction":"allow"} {"x":1}`,
		"不是 JSON":    `defaultAction=allow`,
		"坏的动作":       `{"egress":[{"action":"permit","target":"a.com"}]}`,
		"坏的目标":       `{"egress":[{"action":"allow","target":"http://a.com"}]}`,
		"规则里的未知字段":   `{"egress":[{"action":"allow","target":"a.com","port":443}]}`,
		"过大的请求体":     `{"egress":[{"action":"allow","target":"` + strings.Repeat("a", 2<<20) + `"}]}`,
	}
	for name, body := range bad {
		for _, method := range []string{"PUT", "PATCH"} {
			if c, out := req(t, ts, method, "/policy", body, ""); c != 400 {
				t.Errorf("%s %s: 状态码 = %d，期望 400 (%s)", method, name, c, out[:min(len(out), 80)])
			}
		}
	}
	if fmt.Sprint(eng.Current().Policy()) != fmt.Sprint(before) {
		t.Fatal("被拒绝的请求不应改变策略")
	}
}

func TestApplyFailureIs500AndKeepsPolicy(t *testing.T) {
	failing := false
	ts, eng := apiServer(t, "", func(_, _ *Compiled) error {
		if failing {
			return fmt.Errorf("nft exploded")
		}
		return nil
	})
	failing = true
	c, body := req(t, ts, "PUT", "/policy", `{"egress":[{"action":"allow","target":"x.com"}]}`, "")
	if c != 500 || !strings.Contains(body, "APPLY_FAILED") {
		t.Fatalf("应用失败应是 500 APPLY_FAILED: %d %s", c, body)
	}
	if eng.Domain("x.com").Allow {
		t.Fatal("应用失败时策略必须保持不变")
	}
}

func TestStatusAndReady(t *testing.T) {
	eng, _ := NewEngine(Policy{}, Options{})
	ready := false
	ts := httptest.NewServer((&API{Engine: eng, Ready: func() bool { return ready }, Status: func() map[string]any { return map[string]any{"mode": "dns"} }}).Handler())
	defer ts.Close()
	if c, _ := req(t, ts, "GET", "/healthz", "", ""); c != 503 {
		t.Errorf("未就绪时 /healthz = %d，期望 503", c)
	}
	ready = true
	if c, _ := req(t, ts, "GET", "/healthz", "", ""); c != 200 {
		t.Errorf("就绪后 /healthz = %d", c)
	}
	_, body := req(t, ts, "GET", "/status", "", "")
	if !strings.Contains(body, `"mode":"dns"`) || !strings.Contains(body, `"rules":0`) {
		t.Errorf("status = %s", body)
	}
}

func TestConcurrentPatchesLoseNothing(t *testing.T) {
	ts, eng := apiServer(t, "")
	var wg sync.WaitGroup
	for i := 0; i < 30; i++ {
		wg.Add(1)
		go func(i int) {
			defer wg.Done()
			body := fmt.Sprintf(`{"egress":[{"action":"allow","target":"h%d.example.com"}]}`, i)
			if c, out := req(t, ts, "PATCH", "/policy", body, ""); c != 200 {
				t.Errorf("%d %s", c, out)
			}
		}(i)
	}
	wg.Wait()
	if n := len(eng.Current().Policy().Egress); n != 31 { // 初始的 pypi.org + 30 条
		t.Fatalf("并发 PATCH 丢失了更新：%d 条规则，期望 31", n)
	}
}
```

**新建 `egress/nft/revoke_test.go`**

```go
package nft

import (
	"errors"
	"testing"

	"example.com/miniosb/egress"
	"example.com/miniosb/internal/dnsmsg"
)

func policyAllowing(names ...string) egress.Policy {
	p := egress.Policy{}
	for _, n := range names {
		p.Egress = append(p.Egress, egress.Rule{Action: egress.Allow, Target: n})
	}
	return p
}

func TestPolicyUpdateRevokesLeasesOfRemovedDomains(t *testing.T) {
	l, rr, _ := newFake(t, LeaseOptions{})
	eng, _ := egress.NewEngine(policyAllowing("a.test", "b.test", "shared-a.test", "shared-b.test"), egress.Options{})
	if err := eng.AddApplier(l.Applier()); err != nil {
		t.Fatal(err)
	}
	l.AddFor("a.test", []dnsmsg.Answer{ans("10.0.0.1", 600)})
	l.AddFor("b.test", []dnsmsg.Answer{ans("10.0.0.2", 600)})
	l.AddFor("shared-a.test", []dnsmsg.Answer{ans("10.0.0.3", 600)}) // 两个域名共享同一个 IP（比如同一个 CDN）
	l.AddFor("shared-b.test", []dnsmsg.Answer{ans("10.0.0.3", 600)})
	l.Add([]dnsmsg.Answer{ans("10.0.0.4", 600)}) // 无条件租约

	if l.Len() != 4 {
		t.Fatalf("Len = %d", l.Len())
	}
	// 去掉 a.test 和 shared-a.test，保留 b.test 和 shared-b.test。
	if err := eng.Set(policyAllowing("b.test", "shared-b.test")); err != nil {
		t.Fatal(err)
	}
	got := map[string]bool{}
	for _, ls := range l.Snapshot() {
		got[ls.Addr.String()] = true
	}
	if got["10.0.0.1"] || !got["10.0.0.2"] || !got["10.0.0.3"] || !got["10.0.0.4"] {
		t.Fatalf("a.test 的 IP 应被撤销；b.test、共享 IP（仍有一个来源）、无条件租约应保留: %v", got)
	}
	if s := rr.last(); !contains(s, "10.0.0.2") || contains(s, "10.0.0.1 ") {
		t.Errorf("重新加载的脚本里应只带保留的租约:\n%s", s)
	}
	// 再去掉 shared-b.test：共享 IP 最后一个来源也没了。
	eng.Set(policyAllowing("b.test"))
	for _, ls := range l.Snapshot() {
		if ls.Addr.String() == "10.0.0.3" {
			t.Fatal("最后一个来源被撤销后，共享 IP 也应被撤销")
		}
	}
}

func contains(s, sub string) bool {
	return len(s) >= len(sub) && (func() bool { return indexOf(s, sub) >= 0 })()
}

func indexOf(s, sub string) int {
	for i := 0; i+len(sub) <= len(s); i++ {
		if s[i:i+len(sub)] == sub {
			return i
		}
	}
	return -1
}

func TestFailedReloadKeepsLedger(t *testing.T) {
	l, rr, _ := newFake(t, LeaseOptions{})
	eng, _ := egress.NewEngine(policyAllowing("a.test"), egress.Options{})
	if err := eng.AddApplier(l.Applier()); err != nil {
		t.Fatal(err)
	}
	l.AddFor("a.test", []dnsmsg.Answer{ans("10.0.0.1", 600)})
	rr.fail = errors.New("nft exploded")
	if err := eng.Set(policyAllowing("other.test")); err == nil {
		t.Fatal("应失败")
	}
	rr.fail = nil
	if l.Len() != 1 {
		t.Fatal("加载失败时不应撤销任何租约（账本要和仍然生效的旧规则一致）")
	}
	if !eng.Domain("a.test").Allow {
		t.Fatal("策略应保持旧版本")
	}
}
```

**新建 `egress/sidecar/sidecar_test.go`**

```go
package sidecar

import (
	"context"
	"encoding/json"
	"io"
	"net/http"
	"os"
	"strings"
	"testing"

	"example.com/miniosb/egress"
	"example.com/miniosb/internal/dnsmsg"
	"example.com/miniosb/internal/fakedns"
	"example.com/miniosb/internal/nstest"
)

func TestMain(m *testing.M) { os.Exit(nstest.Main(m)) }

func startUpstream(t *testing.T) string {
	t.Helper()
	up := fakedns.New(map[string][]string{
		"ok.test":   {"127.0.0.3"},
		"evil.test": {"127.0.0.4"},
	})
	addr, stop, err := up.Start("127.0.0.1:0")
	if err != nil {
		t.Fatal(err)
	}
	t.Cleanup(stop)
	return addr
}

func start(t *testing.T, cfg Config) *Sidecar {
	t.Helper()
	cfg.APIAddr, cfg.DNSAddr = "127.0.0.1:0", "127.0.0.1:0"
	cfg.Upstream = startUpstream(t)
	cfg.Token = "tok"
	cfg.NFT.BypassUID = 0
	cfg.TeardownOnClose = true
	s, err := New(cfg)
	if err != nil {
		t.Fatal(err)
	}
	if err := s.Start(); err != nil {
		t.Fatal(err)
	}
	t.Cleanup(s.Close)
	return s
}

func api(t *testing.T, s *Sidecar, method, path, body string) (int, string) {
	t.Helper()
	addr, _ := s.Addrs()
	r, _ := http.NewRequest(method, "http://"+addr+path, strings.NewReader(body))
	r.Header.Set(egress.AuthHeader, "tok")
	resp, err := http.DefaultClient.Do(r)
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	b, _ := io.ReadAll(resp.Body)
	return resp.StatusCode, string(b)
}

// dnsRcode 向 sidecar 的 DNS 代理直接发查询（以 root 身份，仅用于模式 dns 的测试）。
func queryDirect(t *testing.T, s *Sidecar, name string) []byte {
	t.Helper()
	_, dnsAddr := s.Addrs()
	return nstest.UDPQueryAs(0, dnsAddr, dnsmsg.BuildQuery(1, name, dnsmsg.TypeA))
}

func TestDNSOnlyMode(t *testing.T) {
	nstest.RequireTool(t, "python3")
	s := start(t, Config{Mode: ModeDNS, Policy: egress.Policy{Egress: []egress.Rule{{Action: egress.Allow, Target: "ok.test"}}}})
	if s.Leases != nil {
		t.Fatal("dns 模式不应创建租约表")
	}
	if c, body := api(t, s, "GET", "/status", ""); c != 200 || !strings.Contains(body, `"mode":"dns"`) || !strings.Contains(body, `"ready":true`) {
		t.Fatalf("%d %s", c, body)
	}
	if h, _ := dnsmsg.ParseHeader(queryDirect(t, s, "ok.test")); h.Rcode() != dnsmsg.RcodeOK {
		t.Error("ok.test 应放行")
	}
	if h, _ := dnsmsg.ParseHeader(queryDirect(t, s, "evil.test")); h.Rcode() != dnsmsg.RcodeNXDomain {
		t.Error("evil.test 应被拒绝")
	}
	if c, _ := api(t, s, "PUT", "/policy", `{"egress":[{"action":"allow","target":"evil.test"}]}`); c != 200 {
		t.Fatal(c)
	}
	if h, _ := dnsmsg.ParseHeader(queryDirect(t, s, "evil.test")); h.Rcode() != dnsmsg.RcodeOK {
		t.Error("PUT 之后应立即生效")
	}
}

func TestConfigErrors(t *testing.T) {
	if _, err := New(Config{Mode: "weird", Upstream: "1.1.1.1:53"}); err == nil {
		t.Error("未知模式应报错")
	}
	if _, err := New(Config{Mode: ModeDNS}); err == nil {
		t.Error("缺少上游应报错")
	}
	if _, err := New(Config{Mode: ModeDNS, Upstream: "1.1.1.1:53", Policy: egress.Policy{DefaultAction: "maybe"}}); err == nil {
		t.Error("坏的初始策略应报错")
	}
}

type failRunner struct{}

func (failRunner) Run(context.Context, string, bool) error { return io.ErrClosedPipe }

func TestRefusesToRunUnprotected(t *testing.T) {
	s, err := New(Config{Mode: ModeDNSNFT, Upstream: "127.0.0.1:1", APIAddr: "127.0.0.1:0", DNSAddr: "127.0.0.1:0", Runner: failRunner{}})
	if err != nil {
		t.Fatal(err)
	}
	err = s.Start()
	if err == nil || !strings.Contains(err.Error(), "refusing to run unprotected") {
		t.Fatalf("nftables 加载失败时 Start 必须失败: %v", err)
	}
	if s.Ready() {
		t.Fatal("失败的 sidecar 不应处于就绪状态")
	}
}

// 完整链路：真 sidecar + 真 nftables + 独立网络命名空间 + 非特权用户。
func TestFullStack(t *testing.T) {
	nstest.RequireTool(t, "nft", "python3", "bash", "timeout")
	s := start(t, Config{Policy: egress.Policy{Egress: []egress.Rule{{Action: egress.Allow, Target: "ok.test"}}}, Lease: leaseOpts()})
	if !s.Ready() {
		t.Fatal("Start 成功后应就绪")
	}

	ok := listenTCP(t, "127.0.0.3:0")
	evil := listenTCP(t, "127.0.0.4:0")
	const fakeResolver = "127.0.0.9:53" // 应用以为自己在用这个 DNS 服务器；实际会被重定向到 sidecar

	// 解析前不通。
	if canDial(ok) {
		t.Fatal("解析之前不应能连")
	}
	// 场景 1：应用查 ok.test，被重定向到 sidecar，得到放行的 IP，随后连接成功。
	resp := nstest.UDPQueryAs(nstest.NobodyUID, fakeResolver, dnsmsg.BuildQuery(7, "ok.test", dnsmsg.TypeA))
	answers, err := dnsmsg.ParseAnswers(resp)
	if err != nil || len(answers) != 1 || answers[0].Addr.String() != "127.0.0.3" {
		t.Fatalf("应通过重定向拿到 127.0.0.3: %v %v", answers, err)
	}
	if !canDial(ok) {
		t.Fatal("场景 1：解析后应能连接 ok.test 的 IP")
	}
	// 场景 2：被拒绝的名字。
	resp = nstest.UDPQueryAs(nstest.NobodyUID, fakeResolver, dnsmsg.BuildQuery(8, "evil.test", dnsmsg.TypeA))
	if h, _ := dnsmsg.ParseHeader(resp); h.Rcode() != dnsmsg.RcodeNXDomain {
		t.Fatalf("场景 2：evil.test 应 NXDOMAIN: %+v", h)
	}
	// 场景 3：硬编码 IP。
	if canDial(evil) {
		t.Fatal("场景 3：硬编码 IP 应被网络层拒绝")
	}
	if c, body := api(t, s, "GET", "/status", ""); c != 200 || !strings.Contains(body, `"leases":1`) {
		t.Fatalf("status 应显示 1 个租约: %s", body)
	}

	// 场景 4：运维 PUT 一份不含 ok.test 的策略 —— 同一个 IP 立刻连不上（撤销真的撤销）。
	if c, body := api(t, s, "PUT", "/policy", `{"egress":[{"action":"allow","target":"other.test"}]}`); c != 200 {
		t.Fatalf("%d %s", c, body)
	}
	if canDial(ok) {
		t.Fatal("场景 4：策略撤销 ok.test 后，其 IP 必须立刻失效")
	}
	resp = nstest.UDPQueryAs(nstest.NobodyUID, fakeResolver, dnsmsg.BuildQuery(9, "ok.test", dnsmsg.TypeA))
	if h, _ := dnsmsg.ParseHeader(resp); h.Rcode() != dnsmsg.RcodeNXDomain {
		t.Fatal("DNS 层也应已拒绝")
	}
	// 场景 5：PATCH 加回来，重新解析后恢复。
	if c, _ := api(t, s, "PATCH", "/policy", `{"egress":[{"action":"allow","target":"ok.test"}]}`); c != 200 {
		t.Fatal(c)
	}
	nstest.UDPQueryAs(nstest.NobodyUID, fakeResolver, dnsmsg.BuildQuery(10, "ok.test", dnsmsg.TypeA))
	if !canDial(ok) {
		t.Fatal("场景 5：加回策略并重新解析后应恢复")
	}
	// 场景 6：一次失败的更新（语法错误）不改变任何东西。
	if c, _ := api(t, s, "PUT", "/policy", `{"egress":[{"action":"allow","target":"bad target!"}]}`); c != 400 {
		t.Fatal(c)
	}
	if !canDial(ok) {
		t.Fatal("场景 6：被拒绝的更新不应影响现有连通性")
	}
	var pol egress.Policy
	_, body := api(t, s, "GET", "/policy", "")
	json.Unmarshal([]byte(body), &pol)
	if len(pol.Egress) != 2 || pol.Egress[0].Target != "ok.test" {
		t.Fatalf("策略 = %+v", pol)
	}
}

func TestRulesSurviveSidecarExit(t *testing.T) {
	nstest.RequireTool(t, "nft", "bash", "timeout")
	cfg := Config{Policy: egress.Policy{}, Upstream: startUpstream(t), APIAddr: "127.0.0.1:0", DNSAddr: "127.0.0.1:0", NFT: nftCfg("t_survive")}
	s, err := New(cfg) // TeardownOnClose 默认 false
	if err != nil {
		t.Fatal(err)
	}
	if err := s.Start(); err != nil {
		t.Fatal(err)
	}
	defer func() { cleanupTable("t_survive") }()
	evil := listenTCP(t, "127.0.0.4:0")
	s.Close() // sidecar 退出
	if canDial(evil) {
		t.Fatal("sidecar 退出后规则应保留，沙箱流量仍受限（失败即关闭）")
	}
}
```

测试里用到的几个小辅助函数（`listenTCP`、`canDial`、`leaseOpts`、`nftCfg`、`cleanupTable`）放在单独的文件里，不是本课的重点。

**新建 `egress/sidecar/helpers_test.go`**

```go
package sidecar

import (
	"context"
	"net"
	"testing"
	"time"

	"example.com/miniosb/egress/nft"
	"example.com/miniosb/internal/nstest"
)

func listenTCP(t *testing.T, addr string) string {
	t.Helper()
	l, err := net.Listen("tcp", addr)
	if err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() { l.Close() })
	go func() {
		for {
			c, err := l.Accept()
			if err != nil {
				return
			}
			c.Close()
		}
	}()
	return l.Addr().String()
}

// canDial 以 nobody（模拟沙箱里的应用）的身份尝试连接。
func canDial(addr string) bool {
	ok, _ := nstest.DialAs(nstest.NobodyUID, addr, 2*time.Second)
	return ok
}

func leaseOpts() nft.LeaseOptions { return nft.LeaseOptions{MinTTL: time.Minute} }

func nftCfg(table string) nft.Config { return nft.Config{Table: table, BypassUID: 0} }

func cleanupTable(table string) {
	nft.Teardown(context.Background(), nft.ExecRunner{}, nftCfg(table))
}
```

**第 8 步：运行。** 测试通过后，用真实的二进制做一次端到端演示：在一个新的网络命名空间里启动 `egress` sidecar 和假上游，用 `curl` 通过 API 改策略，用 `nobody` 的身份发起 DNS 查询和连接。

**新建 `demo/egress-demo.sh`**

```bash
#!/bin/bash
# 演示：在独立网络命名空间里运行完整的 egress sidecar，通过 HTTP API 热更新策略。
BIN=${1:-/tmp/miniosb-bin}
exec unshare -n bash -c '
BIN='"$BIN"'
python3 - <<PY
import fcntl,socket,struct
s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM)
fcntl.ioctl(s,0x8914,struct.pack("16sh",b"lo",0x41))
PY
$BIN/fakedns -listen 127.0.0.1:15354 pypi.org=127.0.0.3 evil.com=127.0.0.4 2>/dev/null &
EGRESS_AUTH_TOKEN=demo $BIN/egress -api-listen 127.0.0.1:18080 -dns-listen 127.0.0.1:15353 -upstream 127.0.0.1:15354 \
  -policy "{\"egress\":[{\"action\":\"allow\",\"target\":\"pypi.org\"}]}" -min-ttl 60s 2>/tmp/miniosb-egress.log &
sleep 1
H="OPENSANDBOX-EGRESS-AUTH: demo"; API=http://127.0.0.1:18080
for p in 3 4; do python3 -m http.server 8099 --bind 127.0.0.$p >/dev/null 2>&1 & done
sleep 0.5
nobody() { setpriv --reuid=65534 --regid=65534 --clear-groups "$@"; }
dial() { nobody timeout 2 bash -c "exec 3<>/dev/tcp/$1/8099" 2>/dev/null && echo "  连接 $1 -> 成功" || echo "  连接 $1 -> 被拒绝"; }
resolve() { nobody python3 -c "
import socket,sys
q=bytes.fromhex(\"abcd01000001000000000000\")+b\"\".join(bytes([len(l)])+l.encode() for l in sys.argv[1].split(\".\"))+bytes.fromhex(\"0000010001\")
s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM); s.settimeout(2); s.sendto(q,(\"127.0.0.9\",53))
r=s.recvfrom(512)[0]; rc=r[3]&15; print(\"  查询 \"+sys.argv[1]+\" (发往 127.0.0.9:53) ->\", \"NOERROR 地址=%d.%d.%d.%d\"%tuple(r[-4:]) if rc==0 else \"NXDOMAIN\")" "$1"; }

echo "=== 状态"; curl -s -H "$H" $API/status; echo
echo "=== 初始策略: 只放行 pypi.org"
resolve pypi.org; dial 127.0.0.3
resolve evil.com; dial 127.0.0.4
echo "=== 运维 PATCH：放行 evil.com"
curl -s -X PATCH -H "$H" $API/policy -d "{\"egress\":[{\"action\":\"allow\",\"target\":\"evil.com\"}]}"; echo
resolve evil.com; dial 127.0.0.4
echo "=== 运维 PUT：整体换成只放行 evil.com（pypi.org 被撤销）"
curl -s -X PUT -H "$H" $API/policy -d "{\"egress\":[{\"action\":\"allow\",\"target\":\"evil.com\"}]}" >/dev/null
dial 127.0.0.3; resolve pypi.org
echo "=== 拼写错误的字段被拒绝"
curl -s -X PUT -H "$H" $API/policy -d "{\"default_action\":\"allow\"}"; echo
echo "=== 没有令牌"; curl -s -o /dev/null -w "  HTTP %{http_code}\n" $API/policy
kill $(jobs -p) 2>/dev/null; wait 2>/dev/null
echo "=== egress 日志（节选）"; sed "s/^[0-9\/: ]* //" /tmp/miniosb-egress.log | head -12
'
```

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test -race -count=1 ./...
```

你应该看到（节选，时间/数字会略有出入）：

```
?   	example.com/miniosb/cmd/dnsq	[no test files]
?   	example.com/miniosb/cmd/egress	[no test files]
?   	example.com/miniosb/cmd/execd	[no test files]
?   	example.com/miniosb/cmd/fakedns	[no test files]
?   	example.com/miniosb/cmd/nftgen	[no test files]
ok  	example.com/miniosb/egress	2.378s
ok  	example.com/miniosb/egress/nft	11.261s
ok  	example.com/miniosb/egress/sidecar	2.425s
ok  	example.com/miniosb/execd	6.576s
ok  	example.com/miniosb/internal/dnsmsg	1.016s
?   	example.com/miniosb/internal/fakedns	[no test files]
ok  	example.com/miniosb/internal/httpx	1.020s
?   	example.com/miniosb/internal/netutil	[no test files]
?   	example.com/miniosb/internal/nstest	[no test files]
```

运行：

```bash
go build -o /tmp/miniosb-bin ./cmd/... && bash demo/egress-demo.sh /tmp/miniosb-bin
```

你应该看到（节选，时间/数字会略有出入）：

```
=== 状态
{"leases":0,"mode":"dns+nft","ready":true,"rules":1}

=== 初始策略: 只放行 pypi.org
  查询 pypi.org (发往 127.0.0.9:53) -> NOERROR 地址=127.0.0.3
  连接 127.0.0.3 -> 成功
  查询 evil.com (发往 127.0.0.9:53) -> NXDOMAIN
  连接 127.0.0.4 -> 被拒绝
=== 运维 PATCH：放行 evil.com
{"defaultAction":"deny","egress":[{"action":"allow","target":"evil.com"},{"action":"allow","target":"pypi.org"}]}

  查询 evil.com (发往 127.0.0.9:53) -> NOERROR 地址=127.0.0.4
  连接 127.0.0.4 -> 成功
=== 运维 PUT：整体换成只放行 evil.com（pypi.org 被撤销）
  连接 127.0.0.3 -> 被拒绝
  查询 pypi.org (发往 127.0.0.9:53) -> NXDOMAIN
=== 拼写错误的字段被拒绝
{"code":"INVALID_POLICY","message":"json: unknown field \"default_action\""}

=== 没有令牌
  HTTP 401
=== egress 日志（节选）
egress 启动：模式=dns+nft 上游=127.0.0.1:15354 豁免 UID=0（必须与沙箱应用的 UID 不同）
DNS allow pypi.org (rule #1)
DNS deny  evil.com (default)
DNS allow evil.com (rule #1)
DNS deny  pypi.org (default)
egress 已退出（nftables 规则保留，沙箱仍受限）
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 先启动 DNS 代理、后装防火墙 | 中间有一段窗口沙箱出站不受限；先装防火墙再放开 DNS |
| 防火墙装失败也继续启动 | sidecar 以为自己在保护，实际在裸奔；装不上就整体启动失败 |
| 策略删除后不撤销已有租约 | 程序之前解析到的 IP 仍在放行集合里，最长一小时；必须按“每个 IP 因哪个域名放行”记录，更新时主动撤销 |
| `PATCH` 与 `PUT` 语义混淆 | PUT 是整体替换，PATCH 是追加规则；两者都要原子，失败时保持旧策略 |
| 热更新时 DNS 层与网络层分别生效 | 中间状态不一致；通过 `Engine.Update` 事务性应用，失败回滚 |

## 思考题

1. （原理）sidecar 崩溃时，沙箱应该被放开还是锁死？
2. （变形）`Leases` 为什么要记录“IP 因哪个域名放行”？
3. （场景）运维说“我把 pypi.org 从策略里删了，程序还能连”，怎么排查？

## 艾宾浩斯复习区

**次日**：不看代码，说出 sidecar 的启动顺序和失败姿态，并解释“撤销要真的撤销”。
**第 4 天**：手写“IP→来源域名集合”的租约簿：Add、Revoke(domain) 返回需要从内核删除的 IP 列表。

- 答案要点（先自己做，再看答案）
    1. 锁死（fail-closed）：内核规则独立于 sidecar 进程存在，进程死了规则还在，沙箱继续受限；代价是依赖该放行的服务也会被拒，要靠重启恢复。
    2. 撤销时要知道哪些 IP 是因被删掉的域名而放行的；一个 IP 可能被多个域名共用，只有最后一个来源消失才能删。
    3. 看策略更新的返回、看放行集合里是否还有旧 IP、看是否有别的规则（如另一个域名解析到同一个 IP）仍在放行。

> ⚠️
>
> **需核对**：sidecar 的 HTTP API 形状按 OpenSandbox egress 的主要语义复刻简化版，以官方为准。完整链路测试需要 Linux + root + nft。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.9 动态放行：DNS 答案变成带 TTL 的 nftables 租约（失败即关闭）](O.9-%E5%8A%A8%E6%80%81%E6%94%BE%E8%A1%8C%EF%BC%9ADNS-%E7%AD%94%E6%A1%88%E5%8F%98%E6%88%90%E5%B8%A6-TTL-%E7%9A%84-nftables-%E7%A7%9F%E7%BA%A6%EF%BC%88%E5%A4%B1%E8%B4%A5%E5%8D%B3%E5%85%B3%E9%97%AD%EF%BC%89.md)　｜　下一篇：[O.11 迷你 apiserver：resourceVersion、乐观并发、watch 与 finalizer](O.11-%E8%BF%B7%E4%BD%A0-apiserver%EF%BC%9AresourceVersion%E3%80%81%E4%B9%90%E8%A7%82%E5%B9%B6%E5%8F%91%E3%80%81watch-%E4%B8%8E-finalizer.md)
