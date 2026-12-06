# O.18 节点的生与死：租约心跳、失联检测与驱逐

> 必修 ｜ 建议 180 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 180 分钟｜前置：O.14、O.15｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

节点的生与死：**租约（Lease）**——kubelet 怎样便宜地宣告“我还活着”；**失联检测**——控制器怎样判断“它不再说话了”且不被时钟偏差欺骗；**污点与驱逐**——判定失联后先“不再往里放新 Pod”，等一阵子，最后才把已有 Pod 赶走；以及一个**诚实的缺口**：强制删除会制造脑裂（O.19 补）。改动按依赖顺序：`core` 数据模型 → `scheduler` 认污点 → `kubelet` 注册 + 续约 + 修正状态 → 新包 `nodelifecycle` 控制器。

## 为什么要有这一课（和你的工作的联系）

“没有消息”本身不是事件——没有东西会告诉你节点死了，只能靠时间推断，而推断一定会误判。理解租约、宽限期、驱逐速率这些旋钮，你就能解释为什么节点抖动时集群有时大面积重建有时无动于衷。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `18-o18`。
前面的课里，节点是一个"天生存在"的东西：测试代码替 kubelet 把 Node 对象建好，调度器看到 `lastHeartbeat` 比较新就当它活着。现实里这一整条链路是缺失的，而且缺的恰恰是**最难的那一部分**：

> 一个节点**不再说话**了。它是挂了？网络断了？kubelet 在 GC？还是机器正在重启？
> 

分布式系统里"没有消息"本身不是任何事件——没有东西会通知你"它死了"。你只能靠**时间**去推断，而时间推断一定会有误判。这一课就是把这个推断做对、做得代价可控：

1. **租约（Lease）**：kubelet 怎样便宜地宣告"我还活着"。
2. **失联检测**：控制器怎样判断"它不再说话了"，且不被时钟偏差欺骗。
3. **污点与驱逐**：判定失联之后，先"不再往里放新 Pod"，再等一阵子，最后才把已有的 Pod 赶走。
4. **一个诚实的缺口**：强制删除会制造脑裂，这是 O.19 要补的。

这一课的改动一共四处，按依赖顺序：`core`（租约和污点的数据模型）→ `scheduler`（认污点）→ `kubelet`（注册 + 续约 + 修正状态）→ 新包 `nodelifecycle`（控制器）。

## 第 1 步：数据模型——租约和污点

**为什么心跳不直接写在 `Node.status` 里？** O.14 里我们就是这么做的：每次心跳整体更新一次 `Node.status`。小规模没问题；一千个节点、每 10 秒一次，就是每秒 100 次大对象写入，而且每次写入都会唤醒**所有**监视 Node 的观察者（调度器、控制器……）。租约（`Lease`）把"我还活着"这一件事从"我的完整状态"里拆了出来：一个只有几十字节、只有一个会变的字段（`renewTime`）的小对象。心跳写得再勤，Node 对象本身纹丝不动，观察者也不会被无意义地唤醒。

**污点（Taint）和 `Unschedulable` 的区别：** `Unschedulable` 是运维手动 cordon 的开关，没有"为什么"、没有"从什么时候"。污点带有 key（标识是谁打的）、效果（`NoSchedule` 只拦新 Pod；`NoExecute` 还要驱逐已有的）、和 `timeAdded`——驱逐要看"污点存在了多久"，所以起始时间必须记在污点上。key 还有另一个作用：控制器只摘**自己打的**那个污点，不会误伤运维手动加的别的污点。

校验同样放在 apiserver 里：污点必须有 key、效果必须是已知的、同一个 key 只能出现一次；租约必须有持有者和正的有效期。

**新建 `kube/core/lease.go`**

```go
package core

import (
	"encoding/json"
	"fmt"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/apiserver"
)

// LeaseNamespace 是节点租约所在的命名空间；租约的名字就是节点名。
const LeaseNamespace = "node-lease"

// LeaseSpec 是一份租约：持有者定期续约，其他人观察它有没有在动。
//
// 为什么心跳不直接写在 Node.status 里？Node.status 很大（容量、条件、镜像列表……），
// 每 10 秒整体写一次，1000 个节点就是每秒 100 次大对象写入，而且每次写都会触发所有 Node 的观察者。
// 租约只有几十字节、只有一个会变的字段，把"我还活着"这件事从"我的状态"里拆了出来。
type LeaseSpec struct {
	HolderIdentity  string     `json:"holderIdentity"`
	DurationSeconds int        `json:"durationSeconds"`
	RenewTime       *time.Time `json:"renewTime,omitempty"`
}

// ValidateLease 校验租约。
func ValidateLease(next, _ *api.Object) error {
	var s LeaseSpec
	if err := json.Unmarshal(next.Spec, &s); err != nil {
		return fmt.Errorf("spec: %v", err)
	}
	if s.HolderIdentity == "" {
		return fmt.Errorf("spec.holderIdentity is required")
	}
	if s.DurationSeconds <= 0 {
		return fmt.Errorf("spec.durationSeconds must be positive")
	}
	return nil
}

// LeaseResource 是 Lease 的注册信息。
var LeaseResource = apiserver.Resource{Plural: "leases", Kind: "Lease", APIVersion: "v1", Validate: ValidateLease}
```

**修改 `kube/core/node.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
import (
	"time"

```

新：

```go
import (
	"encoding/json"
	"fmt"
	"time"

```

旧：

```go
// NodeSpec 是节点的期望状态。
type NodeSpec struct {
	Unschedulable bool `json:"unschedulable,omitempty"` // cordon：不再调度新 Pod
}
```

新：

```go
// NodeNamespace 是 Node 对象所在的命名空间（本系统里所有对象都是命名空间级的）。
const NodeNamespace = "default"

// 污点效果与内置污点。
const (
	TaintEffectNoSchedule = "NoSchedule" // 不再往这个节点调度新 Pod
	TaintEffectNoExecute  = "NoExecute"  // 不调度新 Pod，并且已经在上面的 Pod 要被驱逐

	// TaintUnreachable 由节点生命周期控制器在节点失联时添加。
	TaintUnreachable = "node.kubernetes.io/unreachable"
)

// Taint 给节点打上"排斥"标记。和 Unschedulable（人工 cordon）不同，污点可以由控制器自动添加和移除，
// 并且有明确的效果和起始时间——驱逐要等污点存在够久。
type Taint struct {
	Key       string     `json:"key"`
	Effect    string     `json:"effect"`
	TimeAdded *time.Time `json:"timeAdded,omitempty"`
}

// NodeSpec 是节点的期望状态。
type NodeSpec struct {
	Unschedulable bool    `json:"unschedulable,omitempty"` // cordon：不再调度新 Pod
	Taints        []Taint `json:"taints,omitempty"`
}

// FindTaint 按 key 找污点，没有则返回 nil。
func (s NodeSpec) FindTaint(key string) *Taint {
	for i := range s.Taints {
		if s.Taints[i].Key == key {
			return &s.Taints[i]
		}
	}
	return nil
}

// HasEffect 报告节点是否带有任一给定效果的污点。
func (s NodeSpec) HasEffect(effects ...string) bool {
	for _, t := range s.Taints {
		for _, e := range effects {
			if t.Effect == e {
				return true
			}
		}
	}
	return false
}
```

旧：

```go
// NodeResource 是 Node 的注册信息。
var NodeResource = apiserver.Resource{Plural: "nodes", Kind: "Node", APIVersion: "v1"}
```

新：

```go
// ValidateNode 校验节点：污点必须有 key、效果合法、同一个 key 只能有一个。
func ValidateNode(next, _ *api.Object) error {
	var s NodeSpec
	if err := json.Unmarshal(next.Spec, &s); err != nil {
		return fmt.Errorf("spec: %v", err)
	}
	seen := map[string]bool{}
	for i, t := range s.Taints {
		if t.Key == "" {
			return fmt.Errorf("spec.taints[%d]: key is required", i)
		}
		if t.Effect != TaintEffectNoSchedule && t.Effect != TaintEffectNoExecute {
			return fmt.Errorf("spec.taints[%d]: unsupported effect %q", i, t.Effect)
		}
		if seen[t.Key] {
			return fmt.Errorf("spec.taints[%d]: duplicate key %q", i, t.Key)
		}
		seen[t.Key] = true
	}
	return nil
}

// NodeResource 是 Node 的注册信息。
var NodeResource = apiserver.Resource{Plural: "nodes", Kind: "Node", APIVersion: "v1", Validate: ValidateNode}
```

**新建 `kube/core/node_validate_test.go`**

```go
package core

import (
	"testing"
	"time"

	"example.com/miniosb/internal/kubetest"
	"example.com/miniosb/kube/api"
)

func nodeObj(name string, spec NodeSpec) *api.Object {
	o := &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: NodeNamespace}}
	o.SetSpec(spec)
	return o
}

func TestNodeTaintValidation(t *testing.T) {
	e := kubetest.New(t, 0, NodeResource)
	bad := map[string]NodeSpec{
		"污点没有 key":      {Taints: []Taint{{Effect: TaintEffectNoSchedule}}},
		"污点效果非法":        {Taints: []Taint{{Key: "k", Effect: "Whatever"}}},
		"同一个 key 的污点重复": {Taints: []Taint{{Key: "k", Effect: TaintEffectNoSchedule}, {Key: "k", Effect: TaintEffectNoExecute}}},
	}
	for name, spec := range bad {
		if _, err := e.Store.Create("nodes", nodeObj("bad", spec)); !api.IsInvalid(err) {
			t.Errorf("%s: 应被拒绝: %v", name, err)
		}
	}
	good := NodeSpec{Taints: []Taint{{Key: TaintUnreachable, Effect: TaintEffectNoExecute}, {Key: "dedicated", Effect: TaintEffectNoSchedule}}}
	if _, err := e.Store.Create("nodes", nodeObj("good", good)); err != nil {
		t.Fatal(err)
	}
}

func TestNodeSpecTaintHelpers(t *testing.T) {
	added := time.Now()
	s := NodeSpec{Taints: []Taint{{Key: "a", Effect: TaintEffectNoSchedule}, {Key: TaintUnreachable, Effect: TaintEffectNoExecute, TimeAdded: &added}}}
	if tt := s.FindTaint(TaintUnreachable); tt == nil || tt.TimeAdded == nil {
		t.Fatalf("FindTaint = %+v", tt)
	}
	if s.FindTaint("nope") != nil {
		t.Fatal("不存在的污点应返回 nil")
	}
	if !s.HasEffect(TaintEffectNoExecute) || !s.HasEffect(TaintEffectNoSchedule, TaintEffectNoExecute) {
		t.Fatal("HasEffect 应能匹配")
	}
	if (NodeSpec{}).HasEffect(TaintEffectNoSchedule) {
		t.Fatal("没有污点时不该匹配")
	}
}

func TestLeaseValidation(t *testing.T) {
	e := kubetest.New(t, 0, LeaseResource)
	mk := func(s LeaseSpec) *api.Object {
		o := &api.Object{Metadata: api.ObjectMeta{Name: "n1", Namespace: LeaseNamespace}}
		o.SetSpec(s)
		return o
	}
	for name, s := range map[string]LeaseSpec{
		"没有持有者": {DurationSeconds: 40},
		"时长为零":  {HolderIdentity: "n1"},
		"时长为负":  {HolderIdentity: "n1", DurationSeconds: -1},
	} {
		if _, err := e.Store.Create("leases", mk(s)); !api.IsInvalid(err) {
			t.Errorf("%s: 应被拒绝: %v", name, err)
		}
	}
	if _, err := e.Store.Create("leases", mk(LeaseSpec{HolderIdentity: "n1", DurationSeconds: 40})); err != nil {
		t.Fatal(err)
	}
}
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/core/ && go test -race -count=1 ./kube/core/
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/kube/core	1.026s
```

## 第 2 步：调度器认污点

O.13 里调度器用 `now - lastHeartbeat > NodeTimeout` 判断节点死活——**调度器自己在做失联检测**。这是个设计错误，有两个原因：

1. **职责错位**：谁来判断"节点失联"应该只有一个答案（节点生命周期控制器）。如果调度器、控制器、将来的别的组件各算各的，它们对"这个节点还能不能用"会给出不同的结论。
2. **时钟**：`now - lastHeartbeat` 拿的是节点上报的时间戳和调度器本机的时钟相减。节点时钟偏差一小时，健康的节点就被判死（或者死节点永远"新鲜"）。下一步我们会专门处理这件事。

改法：调度器只看**结论**——节点有没有 `NoSchedule`/`NoExecute` 污点。`Options.NodeTimeout` 整个删除。判断逻辑集中在一个地方，其他组件都只是它的消费者。

**修改 `kube/scheduler/scheduler.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	NodeTimeout   time.Duration    // 心跳超过多久视为失联，默认 40s

```

新：

旧：

```go
	if opt.NodeTimeout == 0 {
		opt.NodeTimeout = 40 * time.Second
	}

```

新：

旧：

```go
	nodes := s.nodes.List("", nil)
	now := s.opt.Now()

```

新：

```go
	nodes := s.nodes.List("", nil)

```

旧：

```go
		case n.Status.LastHeartbeat == nil || now.Sub(*n.Status.LastHeartbeat) > s.opt.NodeTimeout:
			reasons["node(s) had a stale heartbeat"]++
			continue
```

新：

```go
		case n.Spec.HasEffect(core.TaintEffectNoSchedule, core.TaintEffectNoExecute):
			reasons["node(s) had untolerated taints"]++
			continue
```

**修改 `kube/scheduler/scheduler_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	f.addNode("stale", 4000, 0, 0, map[string]string{"disk": "ssd"}, func(st *core.NodeStatus, _ *core.NodeSpec) {
		old := time.Now().Add(-time.Hour).UTC()
		st.LastHeartbeat = &old
	})
```

新：

```go
	f.addNode("tainted", 4000, 0, 0, map[string]string{"disk": "ssd"}, func(_ *core.NodeStatus, sp *core.NodeSpec) {
		sp.Taints = []core.Taint{{Key: core.TaintUnreachable, Effect: core.TaintEffectNoExecute}}
	})
```

旧：

```go
[]string{"unschedulable", "not ready", "stale heartbeat"}
```

新：

```go
[]string{"unschedulable", "not ready", "untolerated taints"}
```

**新建 `kube/scheduler/scheduler_taint_test.go`**

```go
package scheduler

import (
	"strings"
	"testing"
	"time"

	"example.com/miniosb/kube/core"
)

func TestTaintedNodeIsSkippedUntilTheTaintIsRemoved(t *testing.T) {
	f := newFixture(t, Options{})
	f.addNode("a", 4000, 0, 0, nil, func(_ *core.NodeStatus, sp *core.NodeSpec) {
		sp.Taints = []core.Taint{{Key: "dedicated", Effect: core.TaintEffectNoSchedule}}
	})
	f.addPod("p", 100, nil)
	eventually(t, 3*time.Second, "唯一的节点带污点，Pod 不可调度", func() bool {
		c := f.pod("p").Status.Conditions[core.CondPodScheduled]
		return c.Status == "False" && strings.Contains(c.Message, "untolerated taints")
	})

	// 污点被摘掉（比如节点恢复了）：之前不可调度的 Pod 要被重新考虑，而不是等兜底重试。
	cur, _ := f.e.Store.Get("nodes", "default", "a")
	n, _ := core.NodeFromObject(cur)
	n.Spec.Taints = nil
	cur.SetSpec(n.Spec)
	if _, err := f.e.Store.Update("nodes", cur, ""); err != nil {
		t.Fatal(err)
	}
	eventually(t, 3*time.Second, "污点摘掉后被调度", func() bool { return f.pod("p").Spec.NodeName == "a" })
}

func TestNoExecuteTaintAlsoBlocksScheduling(t *testing.T) {
	f := newFixture(t, Options{})
	f.addNode("dead", 4000, 0, 0, nil, func(_ *core.NodeStatus, sp *core.NodeSpec) {
		sp.Taints = []core.Taint{{Key: core.TaintUnreachable, Effect: core.TaintEffectNoExecute}}
	})
	f.addNode("alive", 100, 0, 0, nil, nil) // 容量更小，但是它是唯一能去的
	f.addPod("p", 100, nil)
	eventually(t, 3*time.Second, "只能去 alive", func() bool { return f.pod("p").Spec.NodeName == "alive" })
}
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/scheduler/ && go test -race -count=1 ./kube/scheduler/
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/kube/scheduler	3.124s
```

## 第 3 步：kubelet——注册、续约、修正状态

kubelet 新增一个 `nodeLoop`，做三件事：

**① 注册（`register`）。** 节点对象不存在就创建；已经存在（kubelet 重启了，或者运维预先建好了）就只**合并自己负责的标签**。`spec` 里的污点和 `unschedulable` 是运维和控制器写的——kubelet 重启时把它们冲掉，等于悄悄撤销了运维的 cordon，也撤销了控制器的"这个节点不可靠"的判断。读-改-写遇到冲突就重读重试。

**② 续约（`renewLease`）。** 每 10 秒把租约的 `renewTime` 更新为现在。租约有效期声明为 40 秒——**续约间隔 10 秒、判定宽限 40 秒**，中间留了四次机会：丢三个包也不会被误判。续约失败只记一行日志，不重试，因为下一个周期马上就到。

**③ 修正节点状态（`syncNodeStatus`）。** 让 `Node.status` 反映 kubelet 眼中的事实（容量、`Ready=True`）。**只有内容变了，或者距离上次上报已经超过 5 分钟才写**。这里有一个重要的反向流程：节点生命周期控制器在节点失联时会把 `Ready` 改成 `Unknown`；kubelet 恢复后，下一次检查发现 `Ready != True`，就把它改回去——**纠正的责任在 kubelet，不在控制器**，因为只有 kubelet 才知道自己是不是真的好了。

### 周期任务：`every`

两个周期循环（续约、状态检查）共用一个小工具 `every(d, f)`，它的写法有两个刻意的细节：

- **先同步地为下一拍登记定时器，再把 `f` 丢到后台执行。** 这样 `f` 慢（一次卡住的网络请求）不会拖慢节拍；而且用假时钟的测试里，一次 `Advance(50s)` 会**确定地**走过 5 个周期，而不是取决于 `f` 碰巧什么时候执行完。
- **上一次没结束就跳过这一拍。** API 慢的时候，如果每一拍都起一个新的续约请求，慢请求会堆积成风暴，把本来就慢的 API 彻底压垮。续约慢了就慢了，绝不并发。

`loopGroup` 是配套的：关闭之后拒绝启动新任务，并等已经启动的全部结束。为什么不直接用 `sync.WaitGroup`？计数为零时并发的 `Add` 和 `Wait` 是被禁止的，而"关闭的瞬间恰好有一个定时器触发"正是这种情形。

**修改 `kube/kubelet/kubelet.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	Clock          workqueue.Clock
	Logf           func(format string, args ...any)
}
```

新：

```go
	Clock          workqueue.Clock
	Logf           func(format string, args ...any)

	// 节点注册与心跳。
	Capacity                 core.ResourceList // 上报的容量；零值表示"不限制"（调度器不检查为 0 的维度）
	Labels                   map[string]string // 注册时合并进 Node 的标签
	LeaseDuration            time.Duration     // 租约声明的有效期，默认 40s
	LeaseRenewInterval       time.Duration     // 续约间隔，默认 10s
	NodeStatusInterval       time.Duration     // 检查并修正 Node.status 的间隔，默认 10s
	NodeStatusReportInterval time.Duration     // 即使没变化也刷新 lastHeartbeat 的间隔，默认 5min
}
```

旧：

```go
	opt.Backoff = opt.Backoff.withDefaults()

```

新：

```go
	opt.Backoff = opt.Backoff.withDefaults()
	if opt.LeaseDuration == 0 {
		opt.LeaseDuration = 40 * time.Second
	}
	if opt.LeaseRenewInterval == 0 {
		opt.LeaseRenewInterval = 10 * time.Second
	}
	if opt.NodeStatusInterval == 0 {
		opt.NodeStatusInterval = 10 * time.Second
	}
	if opt.NodeStatusReportInterval == 0 {
		opt.NodeStatusReportInterval = 5 * time.Minute
	}

```

旧：

```go
	inf := informer.New(k.opt.Client.Resource("pods"), informer.Options{RetryDelay: 100 * time.Millisecond})
```

新：

```go
	k.wg.Add(1)
	go func() { defer k.wg.Done(); k.nodeLoop(ctx) }()
	inf := informer.New(k.opt.Client.Resource("pods"), informer.Options{RetryDelay: 100 * time.Millisecond})
```

旧：

```go
type Stats struct{ Starts, StatusReads, StatusWrites int64 }
```

新：

```go
type Stats struct{ Starts, StatusReads, StatusWrites, NodeStatusWrites int64 }
```

旧：

```go
	starts, reads, writes atomic.Int64
```

新：

```go
	starts, reads, writes, nodeWrites atomic.Int64
```

旧：

```go
StatusWrites: k.writes.Load()}
```

新：

```go
StatusWrites: k.writes.Load(), NodeStatusWrites: k.nodeWrites.Load()}
```

**修改 `kube/kubelet/kubelet_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
e := kubetest.New(t, 0, core.NodeResource, core.PodResource)
```

新：

```go
e := kubetest.New(t, 0, core.NodeResource, core.PodResource, core.LeaseResource)
```

**修改 `kube/kubelet/probes_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
func TestInitialDelayIsHonored(t *testing.T) {
	l := newProbeLab(t, BackoffPolicy{})

```

新：

```go
func TestInitialDelayIsHonored(t *testing.T) {
	l := newProbeLab(t, BackoffPolicy{})
	// kubelet 自己的两个周期循环（续约、节点状态）也挂在这个假时钟上，先等它们登记好，记下基线。
	eventually(t, "节点循环的定时器已登记", func() bool { return l.clk.Pending() >= 2 })
	base := l.clk.Pending()

```

旧：

```go
func() bool { return l.clk.Pending() >= 1 })
```

新：

```go
func() bool { return l.clk.Pending() > base })
```

**新建 `kube/kubelet/node.go`**

```go
package kubelet

import (
	"context"
	"sync"
	"sync/atomic"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/core"
)

// loopGroup 管理一组"随时可能被定时器启动"的短任务，保证关闭之后不会再启动新的，且能等已启动的全部结束。
// （sync.WaitGroup 单独用不行：计数为零时并发的 Add 和 Wait 是被禁止的，关闭时恰好有定时器触发就会踩到。）
type loopGroup struct {
	mu     sync.Mutex
	closed bool
	wg     sync.WaitGroup
}

func (g *loopGroup) spawn(f func()) bool {
	g.mu.Lock()
	defer g.mu.Unlock()
	if g.closed {
		return false
	}
	g.wg.Add(1)
	go func() { defer g.wg.Done(); f() }()
	return true
}

func (g *loopGroup) close() {
	g.mu.Lock()
	g.closed = true
	g.mu.Unlock()
	g.wg.Wait()
}

// every 立刻执行一次 f，之后每隔 d 执行一次。
//
// 定时器在回调里**同步地**为下一个周期重新登记，然后才把 f 丢到后台执行。这样做有两个好处：
// 一是 f 很慢（一次网络请求）也不会拖慢节拍；二是用假时钟的测试里，一次 Advance(50s) 会确定地触发 5 个周期，
// 而不是取决于 f 恰好什么时候执行完。如果上一次 f 还没结束，这一次直接跳过——续约慢了就慢了，
// 绝不能因此堆积出一堆并发的续约请求。
func (k *Kubelet) every(ctx context.Context, g *loopGroup, d time.Duration, f func(context.Context)) {
	var running atomic.Bool
	run := func() {
		if running.CompareAndSwap(false, true) {
			if !g.spawn(func() { defer running.Store(false); f(ctx) }) {
				running.Store(false)
			}
		}
	}
	var tick func()
	tick = func() {
		if ctx.Err() != nil {
			return
		}
		k.clock.AfterFunc(d, tick)
		run()
	}
	k.clock.AfterFunc(d, tick)
	run()
}

// nodeLoop 注册节点，然后持续续约租约、修正节点状态，直到 ctx 结束。
func (k *Kubelet) nodeLoop(ctx context.Context) {
	for {
		err := k.register(ctx)
		if err == nil {
			break
		}
		k.opt.Logf("kubelet: register node %s: %v", k.opt.NodeName, err)
		if !k.sleep(ctx, time.Second) {
			return
		}
	}
	var g loopGroup
	k.every(ctx, &g, k.opt.LeaseRenewInterval, func(c context.Context) { k.renewLease(c) })
	k.every(ctx, &g, k.opt.NodeStatusInterval, func(c context.Context) { k.syncNodeStatus(c, false) })
	<-ctx.Done()
	g.close()
}

// register 保证 Node 对象存在：不存在就创建；已经存在（kubelet 重启，或者别人预先创建了）就只合并我们负责的
// 部分——标签。spec 里的污点、unschedulable 是运维和控制器写的，kubelet 重启不能把它们冲掉。
func (k *Kubelet) register(ctx context.Context) error {
	res := k.opt.Client.Resource("nodes")
	var err error
	for attempt := 0; attempt < 5; attempt++ {
		var cur *api.Object
		cur, err = res.Get(ctx, core.NodeNamespace, k.opt.NodeName)
		if api.IsNotFound(err) {
			n := &api.Object{Metadata: api.ObjectMeta{Name: k.opt.NodeName, Namespace: core.NodeNamespace, Labels: k.opt.Labels}}
			if err = n.SetSpec(core.NodeSpec{}); err != nil {
				return err
			}
			if _, err = res.Create(ctx, n); api.IsAlreadyExists(err) {
				continue
			}
			break
		}
		if err != nil {
			return err
		}
		next := cur.DeepCopy()
		if next.Metadata.Labels == nil && len(k.opt.Labels) > 0 {
			next.Metadata.Labels = map[string]string{}
		}
		changed := false
		for lk, lv := range k.opt.Labels {
			if next.Metadata.Labels[lk] != lv {
				next.Metadata.Labels[lk], changed = lv, true
			}
		}
		if !changed {
			break
		}
		if _, err = res.Update(ctx, next); api.IsConflict(err) {
			continue
		}
		break
	}
	if err != nil {
		return err
	}
	return k.syncNodeStatus(ctx, true)
}

// syncNodeStatus 让 Node.status 反映 kubelet 眼中的事实：容量、Ready。
// 只有"有变化"或者"离上次上报已经很久（NodeStatusReportInterval）"才真的写——
// 节点生命周期控制器在节点失联时会把 Ready 改成 Unknown，kubelet 恢复后靠这里把它改回 True。
func (k *Kubelet) syncNodeStatus(ctx context.Context, force bool) error {
	res := k.opt.Client.Resource("nodes")
	var err error
	for attempt := 0; attempt < 5; attempt++ {
		var cur *api.Object
		if cur, err = res.Get(ctx, core.NodeNamespace, k.opt.NodeName); err != nil {
			return err
		}
		var before, after core.NodeStatus
		if err = cur.DecodeStatus(&before); err != nil {
			return err
		}
		after = before
		now := k.clock.Now().UTC()
		after.Capacity = k.opt.Capacity
		after.Conditions = cloneConditions(before.Conditions)
		if c, ok := after.Conditions[core.CondReady]; !ok || c.Status != "True" {
			after.Conditions[core.CondReady] = core.Condition{Status: "True", Reason: "KubeletReady", LastTransition: &now}
		}
		if force || before.LastHeartbeat == nil || now.Sub(*before.LastHeartbeat) >= k.opt.NodeStatusReportInterval {
			after.LastHeartbeat = &now
		}
		if sameJSON(before, after) {
			return nil
		}
		next := cur.DeepCopy()
		if err = next.SetStatus(after); err != nil {
			return err
		}
		k.nodeWrites.Add(1)
		if _, err = res.UpdateStatus(ctx, next); api.IsConflict(err) {
			continue
		}
		return err
	}
	return err
}

func cloneConditions(m map[string]core.Condition) map[string]core.Condition {
	out := make(map[string]core.Condition, len(m)+1)
	for k, v := range m {
		out[k] = v
	}
	return out
}

// renewLease 续约：租约不存在就创建，存在就把 renewTime 改成现在。
func (k *Kubelet) renewLease(ctx context.Context) error {
	res := k.opt.Client.Resource("leases")
	now := k.clock.Now().UTC()
	spec := core.LeaseSpec{HolderIdentity: k.opt.NodeName, DurationSeconds: int(k.opt.LeaseDuration / time.Second), RenewTime: &now}
	cur, err := res.Get(ctx, core.LeaseNamespace, k.opt.NodeName)
	if api.IsNotFound(err) {
		o := &api.Object{Metadata: api.ObjectMeta{Name: k.opt.NodeName, Namespace: core.LeaseNamespace}}
		if err := o.SetSpec(spec); err != nil {
			return err
		}
		_, err = res.Create(ctx, o)
		return err
	}
	if err != nil {
		return err
	}
	next := cur.DeepCopy()
	if err := next.SetSpec(spec); err != nil {
		return err
	}
	// 冲突就放弃这一次：续约每隔几秒就会再来一次，没必要在这里重试。
	_, err = res.Update(ctx, next)
	return err
}
```

**新建 `kube/kubelet/node_test.go`**

```go
package kubelet

import (
	"context"
	"sync/atomic"
	"testing"
	"time"

	"example.com/miniosb/internal/kubetest"
	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/kube/workqueue"
)

func nodeEnv(t *testing.T) *kubetest.Env {
	return kubetest.New(t, 0, core.NodeResource, core.PodResource, core.LeaseResource)
}

// startKubelet 在给定的 apiserver 上起一个 kubelet；返回的 stop 可以提前停掉它（模拟 kubelet 退出）。
func startKubelet(t *testing.T, e *kubetest.Env, opt Options) (*Kubelet, func()) {
	t.Helper()
	opt.Client, opt.RootDir, opt.Logf = e.Client, t.TempDir(), t.Logf
	if opt.NodeName == "" {
		opt.NodeName = "n1"
	}
	opt.PortLo, opt.PortHi = 43000, 43500
	k, err := New(opt)
	if err != nil {
		t.Fatal(err)
	}
	ctx, cancel := context.WithCancel(context.Background())
	done := make(chan struct{})
	go func() { k.Run(ctx); close(done) }()
	var once bool
	stop := func() {
		if !once {
			once = true
			cancel()
			<-done
		}
	}
	t.Cleanup(stop)
	return k, stop
}

// advanceUntil 每轮把假时钟推进 step 再检查条件，直到条件成立。
//
// 不能只 Advance 一次然后干等：kubelet 的周期任务有"上一次还没结束就跳过"的保护，
// 恰好撞上的那一拍会被合法地跳过；也可能定时器还没挂上。反复推进，既不会丢，也不依赖任何 sleep。
func advanceUntil(t *testing.T, clk *workqueue.FakeClock, step time.Duration, what string, cond func() bool) {
	t.Helper()
	eventually(t, what, func() bool {
		clk.Advance(step)
		return cond()
	})
}

func getNode(t *testing.T, e *kubetest.Env, name string) *core.Node {
	t.Helper()
	o, err := e.Store.Get("nodes", core.NodeNamespace, name)
	if err != nil {
		return nil
	}
	n, err := core.NodeFromObject(o)
	if err != nil {
		t.Fatal(err)
	}
	return n
}

func getLease(e *kubetest.Env, name string) *core.LeaseSpec {
	o, err := e.Store.Get("leases", core.LeaseNamespace, name)
	if err != nil {
		return nil
	}
	var s core.LeaseSpec
	if o.DecodeSpec(&s) != nil {
		return nil
	}
	return &s
}

func renewedAt(e *kubetest.Env, name string, want time.Time) bool {
	l := getLease(e, name)
	return l != nil && l.RenewTime != nil && l.RenewTime.Equal(want)
}

func TestRegistersNodeAndKeepsItsLeaseFresh(t *testing.T) {
	e := nodeEnv(t)
	clk := workqueue.NewFakeClock(time.Date(2026, 1, 1, 0, 0, 0, 0, time.UTC))
	kl, _ := startKubelet(t, e, Options{
		Clock: clk, Capacity: core.ResourceList{CPUMillis: 4000, MemoryMB: 8192, Pods: 50},
		Labels: map[string]string{"disk": "ssd"},
	})
	t0 := clk.Now()
	eventually(t, "节点已注册并 Ready", func() bool {
		n := getNode(t, e, "n1")
		return n != nil && n.Status.Conditions[core.CondReady].Status == "True"
	})
	n := getNode(t, e, "n1")
	if n.Status.Capacity.CPUMillis != 4000 || n.Status.Capacity.Pods != 50 || n.Meta.Labels["disk"] != "ssd" {
		t.Fatalf("node = %+v", n)
	}
	if n.Status.LastHeartbeat == nil || !n.Status.LastHeartbeat.Equal(t0) {
		t.Fatalf("注册时应记录心跳: %+v", n.Status.LastHeartbeat)
	}
	eventually(t, "租约已创建", func() bool { return renewedAt(e, "n1", t0) })
	if l := getLease(e, "n1"); l.HolderIdentity != "n1" || l.DurationSeconds != 40 {
		t.Fatalf("lease = %+v", l)
	}

	k := kl
	writes0 := k.Stats().NodeStatusWrites
	rv := func() string {
		o, _ := e.Store.Get("nodes", core.NodeNamespace, "n1")
		return o.Metadata.ResourceVersion
	}
	before := rv()
	for i := 1; i <= 5; i++ {
		base := getLease(e, "n1").RenewTime
		advanceUntil(t, clk, 10*time.Second, "租约被续约", func() bool {
			l := getLease(e, "n1")
			return l.RenewTime.After(*base)
		})
	}
	// 续约 5 次、节点状态检查 5 次，但 Node 对象本身一次都没有被写：这就是租约存在的意义。
	if after := rv(); after != before {
		t.Fatalf("续约期间不该写 Node.status: resourceVersion %s -> %s", before, after)
	}
	// apiserver 会把"什么都没变"的写入当成空操作，所以光看 resourceVersion 不够——kubelet 自己就不该发出这些请求。
	if w := k.Stats().NodeStatusWrites - writes0; w != 0 {
		t.Fatalf("状态没变化，kubelet 却发了 %d 次 status 写请求", w)
	}
	// 5 分钟没变化也要刷新一次 lastHeartbeat，让人（和旧版本的工具）能看到"最近一次上报"。
	advanceUntil(t, clk, 5*time.Minute, "lastHeartbeat 被刷新", func() bool {
		n := getNode(t, e, "n1")
		return n.Status.LastHeartbeat.After(t0)
	})
}

func TestReRegistrationKeepsTaintsAndCordon(t *testing.T) {
	e := nodeEnv(t)
	_, stop := startKubelet(t, e, Options{Labels: map[string]string{"x": "old"}})
	eventually(t, "节点已注册", func() bool { return getNode(t, e, "n1") != nil })

	// 运维 cordon 了它，控制器给它打了污点。
	o, _ := e.Store.Get("nodes", core.NodeNamespace, "n1")
	o.Metadata.Labels["zone"] = "a"
	o.SetSpec(core.NodeSpec{Unschedulable: true, Taints: []core.Taint{{Key: core.TaintUnreachable, Effect: core.TaintEffectNoExecute}}})
	if _, err := e.Store.Update("nodes", o, ""); err != nil {
		t.Fatal(err)
	}
	stop()

	// kubelet 重启：合并自己的标签，别的一律不动。
	startKubelet(t, e, Options{Labels: map[string]string{"x": "new", "disk": "ssd"}})
	eventually(t, "标签被合并", func() bool {
		n := getNode(t, e, "n1")
		return n.Meta.Labels["disk"] == "ssd" && n.Meta.Labels["x"] == "new"
	})
	n := getNode(t, e, "n1")
	if n.Meta.Labels["zone"] != "a" {
		t.Fatalf("别人加的标签不能丢: %v", n.Meta.Labels)
	}
	if !n.Spec.Unschedulable || n.Spec.FindTaint(core.TaintUnreachable) == nil {
		t.Fatalf("重启不能冲掉 cordon 和污点: %+v", n.Spec)
	}
}

func TestKubeletRepairsReadyThatTheControllerMarkedUnknown(t *testing.T) {
	e := nodeEnv(t)
	clk := workqueue.NewFakeClock(time.Date(2026, 1, 1, 0, 0, 0, 0, time.UTC))
	startKubelet(t, e, Options{Clock: clk})
	eventually(t, "Ready", func() bool {
		n := getNode(t, e, "n1")
		return n != nil && n.Status.Conditions[core.CondReady].Status == "True"
	})
	// 控制器认为节点失联，把 Ready 改成 Unknown。
	o, _ := e.Store.Get("nodes", core.NodeNamespace, "n1")
	n, _ := core.NodeFromObject(o)
	n.Status.Conditions[core.CondReady] = core.Condition{Status: "Unknown", Reason: "NodeStatusUnknown"}
	o.SetStatus(n.Status)
	if _, err := e.Store.Update("nodes", o, "status"); err != nil {
		t.Fatal(err)
	}
	// kubelet 其实一直活着：下一次状态检查就把它纠正回来。
	advanceUntil(t, clk, 10*time.Second, "Ready 被改回 True", func() bool {
		return getNode(t, e, "n1").Status.Conditions[core.CondReady].Status == "True"
	})
}

func TestLeaseRenewalSurvivesAnAPIOutage(t *testing.T) {
	e := nodeEnv(t)
	clk := workqueue.NewFakeClock(time.Date(2026, 1, 1, 0, 0, 0, 0, time.UTC))
	startKubelet(t, e, Options{Clock: clk})
	eventually(t, "租约已创建", func() bool { return getLease(e, "n1") != nil })

	e.Chaos.Partition()
	for i := 0; i < 3; i++ {
		clk.Advance(10 * time.Second) // 续约失败，只是记日志
		time.Sleep(30 * time.Millisecond)
	}
	e.Chaos.Heal()
	before := *getLease(e, "n1").RenewTime
	advanceUntil(t, clk, 10*time.Second, "恢复之后下一个周期续约成功", func() bool {
		return getLease(e, "n1").RenewTime.After(before)
	})
}

func TestStoppedKubeletStopsHeartbeating(t *testing.T) {
	e := nodeEnv(t)
	clk := workqueue.NewFakeClock(time.Date(2026, 1, 1, 0, 0, 0, 0, time.UTC))
	_, stop := startKubelet(t, e, Options{Clock: clk})
	t0 := clk.Now()
	eventually(t, "租约已创建", func() bool { return renewedAt(e, "n1", t0) })
	stop()
	for i := 0; i < 6; i++ {
		clk.Advance(10 * time.Second)
		time.Sleep(20 * time.Millisecond)
	}
	if !renewedAt(e, "n1", t0) {
		t.Fatalf("kubelet 已经停了，租约不该再被续约: %+v", getLease(e, "n1"))
	}
	if n := getNode(t, e, "n1"); n == nil || api.IsNotFound(nil) {
		t.Fatal("节点对象应该还在")
	}
}

// every 的两个性质：上一次还没结束就跳过这一拍（慢请求不能堆积成风暴）；一次 Advance 确定地走过多个周期。
func TestEverySkipsABeatWhileThePreviousRunIsStillGoing(t *testing.T) {
	clk := workqueue.NewFakeClock(time.Date(2026, 1, 1, 0, 0, 0, 0, time.UTC))
	k := &Kubelet{clock: clk}
	var started atomic.Int32
	release := make(chan struct{})
	ctx, cancel := context.WithCancel(context.Background())
	var g loopGroup
	k.every(ctx, &g, 10*time.Second, func(context.Context) {
		started.Add(1)
		<-release
	})
	eventually(t, "立即执行了第一次", func() bool { return started.Load() == 1 })
	clk.Advance(50 * time.Second) // 5 个周期，但第一次还卡着
	never(t, 100*time.Millisecond, "慢请求没结束，后面的拍子不该再起新的", func() bool { return started.Load() > 1 })
	if clk.Pending() != 1 {
		t.Fatalf("定时器应该一直在，Pending=%d", clk.Pending())
	}
	close(release)
	eventually(t, "上一次结束之后，下一拍正常执行", func() bool {
		clk.Advance(10 * time.Second)
		return started.Load() >= 2
	})
	cancel()
	g.close()
}

func TestLoopGroupRefusesNewWorkAfterClose(t *testing.T) {
	var g loopGroup
	var ran atomic.Int32
	if !g.spawn(func() { ran.Add(1) }) {
		t.Fatal("关闭之前应该能启动")
	}
	g.close()
	if ran.Load() != 1 {
		t.Fatal("close 要等已经启动的跑完")
	}
	if g.spawn(func() { ran.Add(1) }) {
		t.Fatal("关闭之后不该再启动新的")
	}
	time.Sleep(20 * time.Millisecond)
	if ran.Load() != 1 {
		t.Fatal("关闭之后任务还是跑了")
	}
}
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/kubelet/ && go test -race -count=1 -v -run 'Registers|ReRegistration|RepairsReady|AnAPIOutage|StoppedKubelet|Every|LoopGroup' ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestRegistersNodeAndKeepsItsLeaseFresh
--- PASS: TestRegistersNodeAndKeepsItsLeaseFresh (0.21s)
=== RUN   TestReRegistrationKeepsTaintsAndCordon
--- PASS: TestReRegistrationKeepsTaintsAndCordon (0.04s)
=== RUN   TestKubeletRepairsReadyThatTheControllerMarkedUnknown
--- PASS: TestKubeletRepairsReadyThatTheControllerMarkedUnknown (0.05s)
=== RUN   TestLeaseRenewalSurvivesAnAPIOutage
--- PASS: TestLeaseRenewalSurvivesAnAPIOutage (0.11s)
=== RUN   TestStoppedKubeletStopsHeartbeating
--- PASS: TestStoppedKubeletStopsHeartbeating (0.13s)
=== RUN   TestEverySkipsABeatWhileThePreviousRunIsStillGoing
--- PASS: TestEverySkipsABeatWhileThePreviousRunIsStillGoing (0.11s)
=== RUN   TestLoopGroupRefusesNewWorkAfterClose
--- PASS: TestLoopGroupRefusesNewWorkAfterClose (0.02s)
PASS
ok  	example.com/miniosb/kube/kubelet	1.743s
```

### 这一课弄坏了 O.17 的一个测试

补丁里有一处不起眼的改动在 `probes_test.go`。O.17 的 `TestInitialDelayIsHonored` 用 `Pending() >= 1` 来判断"探针 goroutine 已经把初始延迟的定时器登记好了"。这个假设在 O.17 里成立——假时钟上只有探针的定时器。但这一课给 kubelet 的假时钟**加了两个永久的周期定时器**（续约、节点状态），于是 `Pending() >= 1` 在探针定时器登记之前就满足了，`Advance` 落空，测试偶发超时（`-count=3` 的整库测试里才暴露，单跑一次看不出来）。修法是记下基线，等"比基线多一个"。

这是共享测试基础设施的典型代价：**一个测试对"整个世界里只有我一个定时器"的隐含假设，会被后来者打破**。比数量更稳的办法是比"差值"，或者给每个来源各自的假时钟。

这组测试里有两个值得记住的技巧：

**用假时钟推进时，必须反复推进。** 我第一版测试在"节点注册完成"之后 `Advance(10s)` 一次就断言——结果偶发失败。原因有两个，都是合法行为：定时器可能还没登记上（注册刚完成）；或者恰好撞上了"上一次还没结束就跳过"。所以 `advanceUntil` 的写法是：每轮推进一格，检查条件，直到成立。它不依赖任何 `sleep`，也不丢 tick。

**"没有写"不能只看 `resourceVersion`。** `TestRegistersNode...` 里要证明"续约 5 次、状态检查 5 次，Node 对象一次都没被写"。但我们的 apiserver 本来就会把"内容没变"的写入当作空操作（不增加 resourceVersion）——所以即使 kubelet 每次都发写请求，`resourceVersion` 也不会变，测试会空转通过。这个变异（"每次检查都写"）第一版**存活**了。修法是让 kubelet 自己数：`Stats().NodeStatusWrites` 记录实际发出的 `UpdateStatus` 请求数，测试断言它没增加。判断"少发了请求"，要在发请求的那一端数，不能在收请求的那一端看。

## 第 4 步：节点生命周期控制器

这是本课的核心。它是一个普通的控制器：`For("nodes")`，另外 `Watches("leases")`——租约的名字就是节点名，所以租约一动，立刻重新看一眼对应的节点。

### 怎么判断"失联"：看变化，不看数值

最容易写、也最容易错的版本是：

```go
if now.Sub(lease.RenewTime) > grace { /* 失联 */ }
```

这里 `now` 是控制器的时钟，`RenewTime` 是**节点的时钟**盖的章。两台机器的时钟本来就不同步——差几秒是常态，差几分钟（NTP 故障、虚拟机暂停恢复）也不稀奇。节点时钟慢一小时，健康节点会被立刻判死；节点时钟快一小时，一个已经死了的节点在未来一小时里都"很新鲜"。

正确的做法是：**我们不关心 `renewTime` 的值是多少，只关心它有没有变。** 控制器给每个节点维护一份观察记录 `{签名, seen}`：签名是"租约的 renewTime + 节点的 lastHeartbeat"拼起来的字符串；每次调谐如果发现签名和上次不同，就用**控制器自己的时钟**记下"我是什么时候看到它变的"。失联 = 自己的时钟走了超过宽限期，而签名一直没变。节点的时钟快慢、跳变，对判断都没有任何影响。

这也带来一个自然的副作用，是有意为之的：**控制器刚启动时**，对所有节点都是"第一次见到"，计时从启动那一刻开始。哪怕某个租约是六小时前写的，我们也没有资格说"它已经死了六个小时"——我们不知道它是什么时候变的。宁可晚判几十秒，也不能因为控制器自己重启，就把整个集群在第一拍里全部判死。

### 监控循环：没有事件的事件

一个节点失联时，**什么事情都没有发生**：没有对象变化，没有 watch 事件。所以单靠事件驱动，失联永远不会被发现。控制器因此带一个 `monitor`（作为 `Runnable` 交给 Manager）：每 5 秒把所有节点重新入队一次。判定的精度因此是"宽限期 + 最多一个监控周期"。

### 失联之后：三个阶段

1. **宽限期（40 秒）**：租约没动。→ 把 `Ready` 改成 `Unknown`（reason `NodeStatusUnknown`），并打上 `unreachable:NoExecute` 污点，记下 `timeAdded`。注意是 **`Unknown` 而不是 `False`**：`False` 是"我检查过了，我不好"，`Unknown` 是"我不知道"——失联的节点说不出任何话，只能是后者。调度器看到污点，不再往这个节点放新 Pod。
2. **驱逐延迟（5 分钟）**：污点存在满 5 分钟，节点还是没回来 → 开始驱逐上面的 Pod。为什么要等？因为判断是会错的：kubelet 重启要一分钟，网络抖动、机房割接都可能让节点短暂"失联"，驱逐的代价（Pod 里的进程被杀，状态丢失）远大于多等几分钟。**对沙箱来说，用户的代码可能正跑在里面。**
3. **强制删除**：驱逐先是**优雅删除**（打上 `deletionTimestamp`，等 kubelet 来停进程并确认）。但 kubelet 联系不上，没人来确认——宽限期到了之后，控制器只能**强制删除**，把 Pod 对象从 API 里抹掉。

### 恢复：谁摘污点？什么时候摘？

租约重新动起来，说明 kubelet 回来了。但这时 `Ready` 还是 `Unknown`，kubelet 要等到下一次状态检查（最多 10 秒）才会把它改回 `True`。控制器**等 `Ready=True` 之后才摘污点**：租约在动只说明进程还活着，不说明它已经把节点的状态对齐了。摘的时候只摘自己的那个 key，运维手动加的别的污点原样保留。

还有一条容易漏的规则：驱逐只在节点**当前判定为失联**时才进行。恢复过程中有一个中间状态——租约已经在动（节点活了），污点还在（还没来得及摘），而污点的"年龄"可能早就超过了 5 分钟。如果只看污点年龄，这个中间状态会把刚刚恢复的节点上的 Pod 全部赶走。

### 两个细节

- **删除要带 UID 前置条件。** 驱逐用的 Pod 列表来自 informer 缓存，可能是旧的。如果同名的 Pod 已经被删掉并重建了，旧快照里的 UID 不是现在这个 Pod 的——不带前置条件的删除会误杀新 Pod。带上 UID，最坏的结果是一个 `Conflict`，下一轮重来。
- **读-改-写总是读最新版本。** 决策依据来自缓存（便宜），真正写入前再 `GET` 一次最新的对象，在最新版本上复查条件（比如 Ready 是不是真的是 True），冲突就重试。缓存是用来决定"要不要尝试"的，不是用来决定"写什么"的。

**新建 `kube/nodelifecycle/nodelifecycle.go`**

```go
// Package nodelifecycle 是节点生命周期控制器：盯着每个节点的租约，失联了就把节点标成 Unknown、打上污点，
// 过一阵子还没回来就把上面的 Pod 驱逐掉。对应 kube-controller-manager 里的 node-lifecycle-controller。
package nodelifecycle

import (
	"context"
	"sync"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/client"
	"example.com/miniosb/kube/controller"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/kube/informer"
	"example.com/miniosb/kube/workqueue"
)

// Options 是控制器参数。
type Options struct {
	GracePeriod   time.Duration   // 租约多久没动就判定失联，默认 40s（要明显大于 kubelet 的续约间隔 10s，容忍几次丢包）
	MonitorPeriod time.Duration   // 多久把所有节点重新过一遍，默认 5s——失联是"什么都没发生"，没有事件可以触发它
	EvictionDelay time.Duration   // 污点打上之后多久开始驱逐，默认 5min；给 kubelet 重启、网络抖动留出恢复时间
	Clock         workqueue.Clock // 可替换的时钟
	Logf          func(format string, args ...any)
}

// indexNode 是 Pod 按所在节点建的索引名。
const indexNode = "spec.nodeName"

// observation 是我们对一个节点"最后一次看到它在动"的记录。
//
// 关键：seen 是**控制器自己的时钟**读数，而不是租约里的 renewTime。节点的时钟可能快、可能慢、可能被 NTP 拨动，
// 拿它跟控制器的时钟相减，时钟不同步就会把健康的节点判死、把死掉的判活。我们只关心 renewTime 有没有"变"，
// 变了就用自己的时钟记下"我是什么时候看到它变的"。
type observation struct {
	sig  string
	seen time.Time
}

// Controller 是节点生命周期控制器。
type Controller struct {
	opt    Options
	clk    workqueue.Clock
	client *client.Client
	nodes  *informer.Informer
	leases *informer.Informer
	pods   *informer.Informer
	ctrl   *controller.Controller

	mu     sync.Mutex
	obs    map[string]observation
	synced map[string]time.Time // 每个节点最近一次调谐完成时看到的"现在"，给测试和监控用
}

// New 创建控制器并注册到 Manager。
func New(m *controller.Manager, opt Options) (*Controller, error) {
	if opt.GracePeriod == 0 {
		opt.GracePeriod = 40 * time.Second
	}
	if opt.MonitorPeriod == 0 {
		opt.MonitorPeriod = 5 * time.Second
	}
	if opt.EvictionDelay == 0 {
		opt.EvictionDelay = 5 * time.Minute
	}
	if opt.Clock == nil {
		opt.Clock = realClock{}
	}
	c := &Controller{
		opt: opt, clk: opt.Clock, client: m.Client(),
		nodes: m.Informer("nodes"), leases: m.Informer("leases"), pods: m.Informer("pods"),
		obs: map[string]observation{}, synced: map[string]time.Time{},
	}
	err := c.pods.AddIndexer(indexNode, func(o *api.Object) []string {
		if p, err := core.PodFromObject(o); err == nil && p.Spec.NodeName != "" {
			return []string{p.Spec.NodeName}
		}
		return nil
	})
	if err != nil {
		return nil, err
	}
	// 租约的名字就是节点名：租约一动，立刻重新看一眼对应的节点。
	toNode := func(o *api.Object) []controller.Request {
		return []controller.Request{{Namespace: core.NodeNamespace, Name: o.Metadata.Name}}
	}
	ctrl, err := controller.NewBuilder(m, "node-lifecycle").
		For("nodes", "Node").Watches("leases", toNode).Workers(1).Clock(c.clk).Complete(c)
	if err != nil {
		return nil, err
	}
	c.ctrl = ctrl
	m.Add(monitor{c})
	return c, nil
}

type realClock struct{}

func (realClock) Now() time.Time { return time.Now() }
func (realClock) AfterFunc(d time.Duration, f func()) func() bool {
	t := time.AfterFunc(d, f)
	return t.Stop
}

func (c *Controller) logf(format string, args ...any) {
	if c.opt.Logf != nil {
		c.opt.Logf(format, args...)
	}
}

// SyncedAt 返回节点最近一次调谐完成时控制器时钟的读数；从没调谐过返回零值。
func (c *Controller) SyncedAt(node string) time.Time {
	c.mu.Lock()
	defer c.mu.Unlock()
	return c.synced[node]
}

// Enqueue 手动让某个节点重新调谐一次。
func (c *Controller) Enqueue(node string) {
	c.ctrl.Enqueue(controller.Request{Namespace: core.NodeNamespace, Name: node})
}

// Stats 返回底层控制器的计数器。
func (c *Controller) Stats() controller.ControllerStats { return c.ctrl.Stats() }

// monitor 周期性地把所有节点重新入队。
type monitor struct{ c *Controller }

func (mo monitor) Start(ctx context.Context) error {
	c := mo.c
	var tick func()
	tick = func() {
		if ctx.Err() != nil {
			return
		}
		c.clk.AfterFunc(c.opt.MonitorPeriod, tick) // 先同步地登记下一拍，再干活（理由同 kubelet 的 every）
		for _, o := range c.nodes.List("", nil) {
			c.ctrl.Enqueue(controller.RequestFor(o))
		}
	}
	stop := c.clk.AfterFunc(c.opt.MonitorPeriod, tick)
	<-ctx.Done()
	stop()
	return nil
}

// signature 把"节点还活着的证据"压成一个字符串：租约的 renewTime，加上 Node.status 里的 lastHeartbeat。
// 只要其中任何一个变了，就说明节点（或至少它的 kubelet）刚刚动过。
func signature(n *core.Node, lease *api.Object) string {
	sig := ""
	if lease != nil {
		var ls core.LeaseSpec
		if lease.DecodeSpec(&ls) == nil && ls.RenewTime != nil {
			sig += ls.RenewTime.UTC().Format(time.RFC3339Nano)
		}
	}
	if n.Status.LastHeartbeat != nil {
		sig += "|" + n.Status.LastHeartbeat.UTC().Format(time.RFC3339Nano)
	}
	return sig
}

// Reconcile 看一个节点：它是活着还是失联？
func (c *Controller) Reconcile(ctx context.Context, req controller.Request) (controller.Result, error) {
	now := c.clk.Now()
	defer func() {
		c.mu.Lock()
		c.synced[req.Name] = now
		c.mu.Unlock()
	}()
	o, ok := c.nodes.Get(req.Namespace, req.Name)
	if !ok {
		c.mu.Lock()
		delete(c.obs, req.Name)
		c.mu.Unlock()
		return controller.Result{}, nil
	}
	node, err := core.NodeFromObject(o)
	if err != nil {
		return controller.Result{}, err
	}
	lease, _ := c.leases.Get(core.LeaseNamespace, req.Name)

	// 第一次见到这个节点（或者控制器刚重启）：从现在开始计时。宁可晚判几十秒，也不能因为自己刚启动就把全场判死。
	sig := signature(node, lease)
	c.mu.Lock()
	ob, known := c.obs[req.Name]
	if !known || ob.sig != sig {
		ob = observation{sig: sig, seen: now}
		c.obs[req.Name] = ob
	}
	c.mu.Unlock()

	if now.Sub(ob.seen) > c.opt.GracePeriod {
		return controller.Result{}, c.handleUnreachable(ctx, node, now)
	}
	return controller.Result{}, c.handleAlive(ctx, node)
}

// handleUnreachable：标成 Unknown、打污点，等污点够久了就驱逐。
func (c *Controller) handleUnreachable(ctx context.Context, node *core.Node, now time.Time) error {
	name := node.Meta.Name
	if err := c.updateNode(ctx, name, "status", func(n *core.Node) bool {
		if n.Status.Conditions[core.CondReady].Status == "Unknown" {
			return false
		}
		if n.Status.Conditions == nil {
			n.Status.Conditions = map[string]core.Condition{}
		}
		n.Status.Conditions[core.CondReady] = core.Condition{
			Status: "Unknown", Reason: "NodeStatusUnknown",
			Message: "kubelet stopped renewing its lease", LastTransition: &now,
		}
		return true
	}); err != nil {
		return err
	}
	var taint *core.Taint
	if err := c.updateNode(ctx, name, "", func(n *core.Node) bool {
		if t := n.Spec.FindTaint(core.TaintUnreachable); t != nil {
			cp := *t
			taint = &cp
			return false
		}
		n.Spec.Taints = append(n.Spec.Taints, core.Taint{Key: core.TaintUnreachable, Effect: core.TaintEffectNoExecute, TimeAdded: &now})
		taint = &n.Spec.Taints[len(n.Spec.Taints)-1]
		return true
	}); err != nil {
		return err
	}
	if taint == nil || taint.TimeAdded == nil || now.Sub(*taint.TimeAdded) < c.opt.EvictionDelay {
		return nil
	}
	return c.evict(ctx, name, now)
}

// handleAlive：节点在动。只有等 kubelet 自己把 Ready 改回 True 之后才摘污点——
// 租约在动只说明 kubelet 进程还活着，不说明它已经把 Pod 的状态对齐了。
func (c *Controller) handleAlive(ctx context.Context, node *core.Node) error {
	if node.Spec.FindTaint(core.TaintUnreachable) == nil || node.Status.Conditions[core.CondReady].Status != "True" {
		return nil
	}
	return c.updateNode(ctx, node.Meta.Name, "", func(n *core.Node) bool {
		if n.Status.Conditions[core.CondReady].Status != "True" {
			return false
		}
		kept := n.Spec.Taints[:0:0]
		for _, t := range n.Spec.Taints {
			if t.Key != core.TaintUnreachable {
				kept = append(kept, t)
			}
		}
		if len(kept) == len(n.Spec.Taints) {
			return false
		}
		n.Spec.Taints = kept
		return true
	})
}

// evict 驱逐节点上的 Pod：先发起优雅删除；如果宽限期已经过了，而节点还是联系不上，就强制删除。
//
// 强制删除是危险的：它只是把 API 里的对象抹掉，并不能保证节点上的进程真的停了——
// 节点只是"联系不上"，不是"死了"。这就是脑裂：新的副本已经在别处起来，旧的进程还在原节点上跑。
// 这里能做的只是尽量缩小窗口；O.19 里 kubelet 重启后会清理 API 里已经不存在的 Pod 对应的孤儿进程。
func (c *Controller) evict(ctx context.Context, node string, now time.Time) error {
	pods, err := c.pods.ByIndex(indexNode, node)
	if err != nil {
		return err
	}
	return c.evictPods(ctx, node, pods, now)
}

// evictPods 处理一份 Pod 快照。快照来自缓存，可能是旧的：删除一律带上 UID 前置条件，
// 这样即使同名 Pod 已经被重建成了新的，也只会得到一个 Conflict，而不会误杀新 Pod。
func (c *Controller) evictPods(ctx context.Context, node string, pods []*api.Object, now time.Time) error {
	res := c.client.Resource("pods")
	var firstErr error
	for _, o := range pods {
		p, err := core.PodFromObject(o)
		if err != nil || core.IsTerminalPhase(p.Status.Phase) {
			continue
		}
		var derr error
		switch {
		case p.Meta.DeletionTimestamp == nil:
			derr = res.DeleteWithUID(ctx, o.Metadata.Namespace, o.Metadata.Name, string(o.Metadata.UID))
			c.logf("nodelifecycle: evicting pod %s/%s from unreachable node %s", o.Metadata.Namespace, o.Metadata.Name, node)
		case !now.Before(*p.Meta.DeletionTimestamp):
			derr = res.ForceDelete(ctx, o.Metadata.Namespace, o.Metadata.Name, string(o.Metadata.UID))
			c.logf("nodelifecycle: force deleting pod %s/%s: kubelet on %s cannot confirm termination", o.Metadata.Namespace, o.Metadata.Name, node)
		}
		if derr != nil && !api.IsNotFound(derr) && !api.IsConflict(derr) && firstErr == nil {
			firstErr = derr
		}
	}
	return firstErr
}

// updateNode 读-改-写一个 Node（spec 或 status 子资源），冲突就重读重试。mutate 返回 false 表示无需写。
func (c *Controller) updateNode(ctx context.Context, name, sub string, mutate func(*core.Node) bool) error {
	res := c.client.Resource("nodes")
	var err error
	for attempt := 0; attempt < 5; attempt++ {
		cur, gerr := res.Get(ctx, core.NodeNamespace, name)
		if gerr != nil {
			return controller.IgnoreNotFound(gerr)
		}
		n, derr := core.NodeFromObject(cur)
		if derr != nil {
			return derr
		}
		if !mutate(n) {
			return nil
		}
		next := cur.DeepCopy()
		if sub == "status" {
			if err = next.SetStatus(n.Status); err == nil {
				_, err = res.UpdateStatus(ctx, next)
			}
		} else if err = next.SetSpec(n.Spec); err == nil {
			_, err = res.Update(ctx, next)
		}
		if api.IsConflict(err) {
			continue
		}
		return err
	}
	return err
}
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/nodelifecycle/ && echo vet-ok
```

你应该看到（节选，时间/数字会略有出入）：

```
vet-ok
```

## 第 5 步：测试——时间是主角

这个控制器的全部行为都由时间驱动，所以测试夹具 `fx` 的设计围绕着一个问题：**怎样让"推进时间"和"控制器看到结果"之间没有竞态？**

- **假时钟从真实的现在开始。** apiserver 用真实时间盖 `deletionTimestamp`，如果假时钟从 2026-01-01 开始，Pod 的删除时间就永远在"未来"，强制删除永远触发不了。两边必须在同一条时间线上。
- **测试亲手扮演 kubelet。** 单元测试里没有真的 kubelet，节点和租约由测试直接写（`renewAt` 甚至可以故意写一个比控制器快一小时的时间）。
- **`settle()`：只在"调谐真的在我的写入之后跑过"时返回。** 控制器记录每个节点最近一次调谐**开始**时读到的时钟（`SyncedAt`）。`settle` 先让时钟走 1 毫秒，再入队，再等 `SyncedAt >= 现在`。1 毫秒这一步很关键：我第一版没有它，`settle` 偶发地"空转通过"——同一时刻之前已经跑完的旧调谐满足了条件，而它其实没看到我刚刚写入的变化。只有时钟比"我写完那一刻"更晚，满足条件的才一定是在我写入**之后**才开始的调谐。
- **写完要等缓存追上。** 测试写了对象，informer 缓存是异步更新的；不等缓存，`settle` 看到的可能是旧世界。等的时候要**比内容，不比版本号**：控制器自己也会写 Node，缓存里的 `resourceVersion` 可能已经被它的后续写入推过了测试期望的那个值。

| 测试 | 证明什么 |
| --- | --- |
| `TestHealthyNodeStaysReady` | 持续续约 10 分钟，节点没有任何变化 |
| `TestLeaseExpiryMarksUnknownAndTaints` | 39 秒：不动；41 秒：`Ready=Unknown`  • `NoExecute` 污点 + `timeAdded` |
| `TestNodeWithoutLease...` | 从来没有租约的节点也有宽限期，最终被判失联 |
| `TestClockSkew...` | 节点时钟快/慢一小时：健康时不误判，死掉后照样 40 秒内发现 |
| `TestRecoveryRemoves...` | 租约恢复但 `Ready` 还是 Unknown → 污点保留；`Ready=True` 后才摘；运维的别的污点保留 |
| `TestRecoveryRechecks...` | 拿着过时的"Ready=True"快照，也不能摘一个实际上仍是 Unknown 的节点的污点 |
| `TestEvictionWaits...` | 污点 4m50s：不动；5m10s：开始优雅删除；已结束的 Pod、其他节点的 Pod、未调度的 Pod 都不碰 |
| `TestForceDeleteWaits...` | 宽限期 10 分钟：未到期不强删，到期才强删 |
| `TestStaleSnapshot...` | 旧快照的优雅删除、强制删除都碰不到同名重建的新 Pod |
| `TestRecoveredNodeIsNotEvicted` | 恢复后无论过多久，Pod 都在 |
| `TestAliveNodeIsNotEvictedEvenIfItsTaintIsOld` | 租约在动、污点已经很老：不驱逐 |
| `TestControllerRestart...` | 控制器重启遇到六小时前的旧租约：从启动开始计时，不立刻判死 |
| `TestMonitorFinds...` | **一次 `settle` 都不调**，只推进时钟，监控循环自己发现失联 |
| `TestDeletedNodeIsForgotten` | 节点删除后观察记录清除；同名新节点从头计时 |

**新建 `kube/nodelifecycle/nodelifecycle_test.go`**

```go
package nodelifecycle

import (
	"context"
	"testing"
	"time"

	"example.com/miniosb/internal/kubetest"
	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/apiserver"
	"example.com/miniosb/kube/controller"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/kube/informer"
	"example.com/miniosb/kube/workqueue"
)

func eventually(t *testing.T, what string, cond func() bool) {
	t.Helper()
	deadline := time.Now().Add(5 * time.Second)
	for time.Now().Before(deadline) {
		if cond() {
			return
		}
		time.Sleep(2 * time.Millisecond)
	}
	t.Fatalf("超时未满足: %s", what)
}

// fx 是一个带假时钟的控制平面：节点和租约都由测试亲手写，扮演"kubelet"。
type fx struct {
	t     *testing.T
	e     *kubetest.Env
	clk   *workqueue.FakeClock
	m     *controller.Manager
	c     *Controller
	nodes []string
	stop  func()
	up    bool // 控制器启动了吗？没启动时 informer 还没跑，不用（也不能）等缓存
}

// newFx 只建 apiserver 和控制器，不启动——需要预先放对象的测试自己调 start。
func newFx(t *testing.T, opt Options) *fx {
	t.Helper()
	e := kubetest.New(t, 0, core.NodeResource, core.PodResource, core.LeaseResource)
	// 假时钟必须从真实的现在开始：apiserver 用真实时间盖 deletionTimestamp，两边要在同一条时间线上。
	clk := workqueue.NewFakeClock(time.Now())
	opt.Clock, opt.Logf = clk, t.Logf
	m := controller.NewManager(e.Client, controller.ManagerOptions{RetryDelay: 20 * time.Millisecond, Logf: t.Logf})
	c, err := New(m, opt)
	if err != nil {
		t.Fatal(err)
	}
	return &fx{t: t, e: e, clk: clk, m: m, c: c}
}

func (f *fx) start() {
	ctx, cancel := context.WithCancel(context.Background())
	done := make(chan struct{})
	go func() { f.m.Start(ctx); close(done) }()
	f.stop = func() { cancel(); <-done }
	f.t.Cleanup(f.stop)
	f.up = true
	eventually(f.t, "监控定时器已挂上", func() bool { return f.clk.Pending() >= 1 })
}

func (f *fx) addNode(name string) {
	f.t.Helper()
	o := &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: core.NodeNamespace}}
	o.SetSpec(core.NodeSpec{})
	created, err := f.e.Store.Create("nodes", o)
	if err != nil {
		f.t.Fatal(err)
	}
	created.SetStatus(core.NodeStatus{Conditions: map[string]core.Condition{core.CondReady: {Status: "True", Reason: "KubeletReady"}}})
	if _, err := f.e.Store.Update("nodes", created, "status"); err != nil {
		f.t.Fatal(err)
	}
	f.nodes = append(f.nodes, name)
	f.waitCache(f.c.nodes, core.NodeNamespace, name, func(*api.Object) bool { return true })
}

// renew 写租约，renewTime 由调用者决定（可以故意写一个和控制器时钟对不上的值）。
func (f *fx) renewAt(name string, at time.Time) {
	f.t.Helper()
	at = at.UTC()
	spec := core.LeaseSpec{HolderIdentity: name, DurationSeconds: 40, RenewTime: &at}
	cur, err := f.e.Store.Get("leases", core.LeaseNamespace, name)
	if err != nil {
		o := &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: core.LeaseNamespace}}
		o.SetSpec(spec)
		if _, err := f.e.Store.Create("leases", o); err != nil {
			f.t.Fatal(err)
		}
	} else {
		cur.SetSpec(spec)
		if _, err := f.e.Store.Update("leases", cur, ""); err != nil {
			f.t.Fatal(err)
		}
	}
	f.waitCache(f.c.leases, core.LeaseNamespace, name, func(o *api.Object) bool {
		var s core.LeaseSpec
		return o.DecodeSpec(&s) == nil && s.RenewTime != nil && s.RenewTime.Equal(at)
	})
}

func (f *fx) renew(name string) { f.t.Helper(); f.renewAt(name, f.clk.Now()) }

// waitCache 等 informer 缓存追上我们刚写的对象——否则 settle 看到的可能是旧世界。
func (f *fx) waitCache(inf *informer.Informer, ns, name string, ok func(*api.Object) bool) {
	f.t.Helper()
	if !f.up {
		return
	}
	eventually(f.t, "informer 缓存追上", func() bool {
		o, found := inf.Get(ns, name)
		return found && ok(o)
	})
}

func (f *fx) setReady(name, status string) {
	f.t.Helper()
	o, err := f.e.Store.Get("nodes", core.NodeNamespace, name)
	if err != nil {
		f.t.Fatal(err)
	}
	n, _ := core.NodeFromObject(o)
	n.Status.Conditions[core.CondReady] = core.Condition{Status: status}
	o.SetStatus(n.Status)
	if _, err := f.e.Store.Update("nodes", o, "status"); err != nil {
		f.t.Fatal(err)
	}
	// 缓存里的 resourceVersion 可能已经被控制器的后续写入推过去了，所以认内容，不认版本号。
	f.waitCache(f.c.nodes, core.NodeNamespace, name, func(c *api.Object) bool {
		cn, err := core.NodeFromObject(c)
		return err == nil && cn.Status.Conditions[core.CondReady].Status == status
	})
}

func (f *fx) node(name string) *core.Node {
	f.t.Helper()
	o, err := f.e.Store.Get("nodes", core.NodeNamespace, name)
	if err != nil {
		f.t.Fatal(err)
	}
	n, err := core.NodeFromObject(o)
	if err != nil {
		f.t.Fatal(err)
	}
	return n
}

func (f *fx) ready(name string) string { return f.node(name).Status.Conditions[core.CondReady].Status }
func (f *fx) tainted(name string) bool {
	return f.node(name).Spec.FindTaint(core.TaintUnreachable) != nil
}

// settle 保证：每个节点都至少有一次"在当前时钟读数下"完整跑完的调谐。
// 靠的是 SyncedAt 记录的时钟读数，而不是 sleep——Advance 之后立刻断言"什么都没发生"才是可信的。
func (f *fx) settle() {
	f.t.Helper()
	// 先让时钟走 1ms：SyncedAt 记的是调谐*开始*时读到的时钟，只有时钟比"我们刚写完的那一刻"更晚，
	// 满足条件的才一定是在我们的写入之后才开始的调谐——否则同一时刻之前跑完的旧调谐会让 settle 空转通过。
	f.clk.Advance(time.Millisecond)
	for _, n := range f.nodes {
		f.c.Enqueue(n)
	}
	for _, n := range f.nodes {
		eventually(f.t, "节点 "+n+" 在当前时刻调谐完成", func() bool { return !f.c.SyncedAt(n).Before(f.clk.Now()) })
	}
}

// step 把时间往前推 d，每 10 秒一格（和 kubelet 的续约节奏一样），alive 里的节点每格续约一次。
func (f *fx) step(d time.Duration, alive ...string) {
	f.t.Helper()
	for d > 0 {
		s := min(d, 10*time.Second)
		f.clk.Advance(s)
		d -= s
		for _, n := range alive {
			f.renew(n)
		}
		f.settle()
	}
}

func (f *fx) addPod(name, node, phase string, grace int64) *api.Object {
	f.t.Helper()
	o := &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: "default"}}
	o.SetSpec(core.PodSpec{NodeName: node, Containers: []core.Container{{Name: "c", Command: []string{"true"}}}, TerminationGracePeriodSeconds: &grace})
	created, err := f.e.Store.Create("pods", o)
	if err != nil {
		f.t.Fatal(err)
	}
	created.SetStatus(core.PodStatus{Phase: phase})
	upd, err := f.e.Store.Update("pods", created, "status")
	if err != nil {
		f.t.Fatal(err)
	}
	f.waitCache(f.c.pods, "default", name, func(c *api.Object) bool { return c.Metadata.ResourceVersion == upd.Metadata.ResourceVersion })
	return upd
}

// podState: "gone" | "terminating" | "alive"
func (f *fx) podState(name string) string {
	o, err := f.e.Store.Get("pods", "default", name)
	switch {
	case err != nil:
		return "gone"
	case o.Metadata.DeletionTimestamp != nil:
		return "terminating"
	}
	return "alive"
}

func apiserverForce() apiserver.DeleteOptions {
	zero := int64(0)
	return apiserver.DeleteOptions{GracePeriodSeconds: &zero}
}

func TestHealthyNodeStaysReady(t *testing.T) {
	f := newFx(t, Options{})
	f.addNode("n1")
	f.renew("n1")
	f.start()
	f.settle()
	f.step(10*time.Minute, "n1") // 一直在续约：别说 40 秒，十分钟也不该有任何变化
	if f.ready("n1") != "True" || f.tainted("n1") {
		t.Fatalf("健康节点被误伤: ready=%s tainted=%v", f.ready("n1"), f.tainted("n1"))
	}
}

func TestLeaseExpiryMarksUnknownAndTaints(t *testing.T) {
	f := newFx(t, Options{})
	f.addNode("n1")
	f.renew("n1")
	f.start()
	f.settle()

	f.step(39 * time.Second) // 39 秒没动：在宽限期（40s）之内，什么都不该发生
	if f.ready("n1") != "True" || f.tainted("n1") {
		t.Fatalf("39s 就动手了: ready=%s tainted=%v", f.ready("n1"), f.tainted("n1"))
	}
	f.step(2 * time.Second) // 41 秒
	n := f.node("n1")
	c := n.Status.Conditions[core.CondReady]
	if c.Status != "Unknown" || c.Reason != "NodeStatusUnknown" {
		t.Fatalf("Ready = %+v，想要 Unknown/NodeStatusUnknown", c)
	}
	tt := n.Spec.FindTaint(core.TaintUnreachable)
	if tt == nil || tt.Effect != core.TaintEffectNoExecute || tt.TimeAdded == nil || tt.TimeAdded.Before(f.clk.Now().Add(-5*time.Second)) {
		t.Fatalf("taint = %+v", tt)
	}
}

func TestNodeWithoutLeaseGetsAGracePeriodThenExpires(t *testing.T) {
	f := newFx(t, Options{})
	f.addNode("n1") // 注册了但从来没有租约
	f.start()
	f.settle()
	f.step(39 * time.Second)
	if f.tainted("n1") {
		t.Fatal("没有租约的新节点也该有宽限期")
	}
	f.step(2 * time.Second)
	if !f.tainted("n1") {
		t.Fatal("一直没有租约的节点最终要被判失联")
	}
}

// 节点的时钟和控制器的时钟对不上，是分布式系统里最常见的现象。判断"失联"只能看"租约有没有变"，不能拿 renewTime 去和自己的时钟相减。
func TestClockSkewBetweenNodeAndControllerIsIrrelevant(t *testing.T) {
	for _, tc := range []struct {
		name string
		skew time.Duration
	}{{"节点时钟快一小时", time.Hour}, {"节点时钟慢一小时", -time.Hour}} {
		t.Run(tc.name, func(t *testing.T) {
			f := newFx(t, Options{})
			f.addNode("n1")
			f.renewAt("n1", f.clk.Now().Add(tc.skew))
			f.start()
			f.settle()
			for i := 0; i < 12; i++ { // 两分钟，每 10 秒续约，renewTime 一直带着偏差
				f.step(10 * time.Second)
				f.renewAt("n1", f.clk.Now().Add(tc.skew))
			}
			f.settle()
			if f.ready("n1") != "True" || f.tainted("n1") {
				t.Fatalf("时钟偏差让健康节点被判死: ready=%s", f.ready("n1"))
			}
			// 节点停了：renewTime 停在"未来"或"过去"，控制器照样 40 秒内发现。
			f.step(41 * time.Second)
			if f.ready("n1") != "Unknown" || !f.tainted("n1") {
				t.Fatalf("时钟偏差让死节点逃过检测: ready=%s tainted=%v", f.ready("n1"), f.tainted("n1"))
			}
		})
	}
}

func TestRecoveryRemovesTheTaintOnlyAfterKubeletReportsReady(t *testing.T) {
	f := newFx(t, Options{})
	f.addNode("n1")
	// 运维自己加的污点和我们的不相干，摘我们的污点时不能连带摘掉它。
	o, _ := f.e.Store.Get("nodes", core.NodeNamespace, "n1")
	o.SetSpec(core.NodeSpec{Taints: []core.Taint{{Key: "dedicated", Effect: core.TaintEffectNoSchedule}}})
	if _, err := f.e.Store.Update("nodes", o, ""); err != nil {
		t.Fatal(err)
	}
	f.renew("n1")
	f.start()
	f.settle()
	f.step(41 * time.Second)
	if !f.tainted("n1") || f.ready("n1") != "Unknown" {
		t.Fatalf("前置条件：节点应该已经失联 ready=%s", f.ready("n1"))
	}

	f.renew("n1") // kubelet 回来了，续约了，但还没来得及修正 Ready
	f.settle()
	if !f.tainted("n1") {
		t.Fatal("Ready 还是 Unknown，不能摘污点")
	}

	f.setReady("n1", "True") // kubelet 的节点状态检查把 Ready 改回 True
	f.settle()
	n := f.node("n1")
	if n.Spec.FindTaint(core.TaintUnreachable) != nil {
		t.Fatalf("恢复之后污点应该被摘掉: %+v", n.Spec.Taints)
	}
	if n.Spec.FindTaint("dedicated") == nil {
		t.Fatalf("别人的污点被误摘: %+v", n.Spec.Taints)
	}
}

// handleAlive 拿到的节点是缓存里的快照，可能已经过时：快照说 Ready=True，实际上控制器刚刚又把它改成了 Unknown。
// 摘污点之前必须在最新版本上再确认一次。
func TestRecoveryRechecksTheLiveNodeBeforeRemovingTheTaint(t *testing.T) {
	f := newFx(t, Options{})
	f.addNode("n1")
	f.renew("n1")
	f.start()
	f.settle()
	f.step(41 * time.Second)
	if !f.tainted("n1") || f.ready("n1") != "Unknown" {
		t.Fatal("前置条件")
	}
	stale := f.node("n1")
	stale.Status.Conditions[core.CondReady] = core.Condition{Status: "True"} // 过时的快照
	if err := f.c.handleAlive(context.Background(), stale); err != nil {
		t.Fatal(err)
	}
	if !f.tainted("n1") {
		t.Fatal("实际 Ready 还是 Unknown，不能凭过时的快照摘污点")
	}
}

func TestEvictionWaitsForTheDelayAndOnlyTouchesLivePodsOnThatNode(t *testing.T) {
	f := newFx(t, Options{})
	f.addNode("n1")
	f.addNode("n2")
	f.renew("n1")
	f.renew("n2")
	f.addPod("on-n1", "n1", core.PhaseRunning, 1000)
	f.addPod("done-on-n1", "n1", core.PhaseSucceeded, 1000)
	f.addPod("on-n2", "n2", core.PhaseRunning, 1000)
	f.addPod("unscheduled", "", core.PhasePending, 1000)
	f.start()
	f.settle()

	f.step(41*time.Second, "n2") // n1 失联，污点打上
	if !f.tainted("n1") {
		t.Fatal("前置条件：n1 应该已经被打污点")
	}
	f.step(4*time.Minute+50*time.Second, "n2") // 污点打了 4m50s，还没到 5 分钟
	if got := f.podState("on-n1"); got != "alive" {
		t.Fatalf("驱逐延迟没到就动手了: %s", got)
	}
	f.step(20*time.Second, "n2") // 过线
	if got := f.podState("on-n1"); got != "terminating" {
		t.Fatalf("延迟到了该开始驱逐: %s", got)
	}
	for name, want := range map[string]string{"done-on-n1": "alive", "on-n2": "alive", "unscheduled": "alive"} {
		if got := f.podState(name); got != want {
			t.Errorf("%s = %s，不该被碰", name, got)
		}
	}
}

func TestForceDeleteWaitsForTheGracePeriodToExpire(t *testing.T) {
	f := newFx(t, Options{})
	f.addNode("n1")
	f.renew("n1")
	f.addPod("p", "n1", core.PhaseRunning, 600) // 10 分钟宽限期
	f.start()
	f.settle()
	f.step(41*time.Second + 5*time.Minute + 10*time.Second)
	if got := f.podState("p"); got != "terminating" {
		t.Fatalf("第一步应该是优雅删除: %s", got)
	}
	f.step(4 * time.Minute) // 距离优雅删除过去 ~4 分钟，宽限期（10 分钟）还没完
	if got := f.podState("p"); got != "terminating" {
		t.Fatalf("宽限期没过就强制删除了: %s", got)
	}
	f.step(7 * time.Minute) // 过线
	if got := f.podState("p"); got != "gone" {
		t.Fatalf("宽限期过了，kubelet 又联系不上：应该强制删除，现在是 %s", got)
	}
}

// 缓存里的 Pod 快照可能是旧的。同名 Pod 被删了又重建，旧快照里的 UID 就不是现在这个 Pod 的 UID，删除必须带着它。
func TestStaleSnapshotCannotDeleteARecreatedPod(t *testing.T) {
	f := newFx(t, Options{})
	f.addNode("n1")
	f.renew("n1")
	stale := f.addPod("p", "n1", core.PhaseRunning, 1000)
	// 旧快照已经带着删除标记，而且宽限期已过——控制器会对它发强制删除。
	past := f.clk.Now().Add(-time.Minute)
	staleTerminating := stale.DeepCopy()
	staleTerminating.Metadata.DeletionTimestamp = &past
	staleLive := stale.DeepCopy() // 另一种旧快照：当时还没开始删除

	if _, err := f.e.Store.DeleteWith("pods", "default", "p", apiserverForce()); err != nil {
		t.Fatal(err)
	}
	fresh := f.addPod("p", "n1", core.PhaseRunning, 1000) // 同名重建，UID 不同
	if fresh.Metadata.UID == stale.Metadata.UID {
		t.Fatal("前置条件：新旧 Pod UID 应该不同")
	}
	_ = f.c.evictPods(context.Background(), "n1", []*api.Object{staleTerminating}, f.clk.Now())
	if got := f.podState("p"); got != "alive" {
		t.Fatalf("旧快照的强制删除误杀了重建的 Pod: %s", got)
	}
	_ = f.c.evictPods(context.Background(), "n1", []*api.Object{staleLive}, f.clk.Now())
	if got := f.podState("p"); got != "alive" {
		t.Fatalf("旧快照的优雅删除误杀了重建的 Pod: %s", got)
	}
}

// 失联是"什么都没发生"，没有事件可以触发调谐——只有监控循环的定时器会把节点重新过一遍。
// 这里一次 settle 都不调：只推进时钟，靠监控自己发现。
func TestMonitorFindsAnExpiredLeaseWithoutAnyEvent(t *testing.T) {
	f := newFx(t, Options{})
	f.addNode("n1")
	f.renew("n1")
	f.start()
	f.settle() // 只有这一次，让控制器记下"最后一次看到它在动"
	f.clk.Advance(46 * time.Second)
	eventually(t, "监控循环发现节点失联并打上污点", func() bool { return f.tainted("n1") })
}

func TestRecoveredNodeIsNotEvicted(t *testing.T) {
	f := newFx(t, Options{})
	f.addNode("n1")
	f.renew("n1")
	f.addPod("p", "n1", core.PhaseRunning, 1000)
	f.start()
	f.settle()
	f.step(41 * time.Second)
	f.step(3 * time.Minute)
	if !f.tainted("n1") {
		t.Fatal("前置条件")
	}
	f.renew("n1") // kubelet 回来
	f.setReady("n1", "True")
	f.settle()
	if f.tainted("n1") {
		t.Fatal("恢复后污点应该被摘")
	}
	f.step(20*time.Minute, "n1") // 之后无论过多久都不该驱逐
	if got := f.podState("p"); got != "alive" {
		t.Fatalf("已经恢复的节点上的 Pod 被驱逐了: %s", got)
	}
}

// 租约在动，但 Ready 还是 Unknown、污点也还在：这是恢复过程中的中间状态。此时污点的"年龄"可能已经超过驱逐延迟了，
// 绝不能因为污点老了就动手——节点现在是活的。
func TestAliveNodeIsNotEvictedEvenIfItsTaintIsOld(t *testing.T) {
	f := newFx(t, Options{})
	f.addNode("n1")
	f.renew("n1")
	f.addPod("p", "n1", core.PhaseRunning, 1000)
	f.start()
	f.settle()
	f.step(41*time.Second + 4*time.Minute + 50*time.Second) // 污点快满 5 分钟
	f.renew("n1")                                           // 此刻 kubelet 回来，续约，但是 Ready 还没改
	f.step(30*time.Second, "n1")                            // 污点早已超过 5 分钟
	if !f.tainted("n1") || f.ready("n1") != "Unknown" {
		t.Fatalf("前置条件: tainted=%v ready=%s", f.tainted("n1"), f.ready("n1"))
	}
	if got := f.podState("p"); got != "alive" {
		t.Fatalf("节点明明在续约，Pod 却被驱逐了: %s", got)
	}
}

func TestControllerRestartDoesNotCondemnTheWholeClusterAtOnce(t *testing.T) {
	f := newFx(t, Options{})
	f.addNode("n1")
	f.renewAt("n1", f.clk.Now().Add(-6*time.Hour)) // 一份很老的租约——但我们没资格因此说"它已经死了六个小时"
	f.start()
	f.settle()
	f.step(39 * time.Second)
	if f.tainted("n1") {
		t.Fatal("控制器刚启动，不知道租约'什么时候'变过，必须从启动时刻开始计时")
	}
	f.step(2 * time.Second)
	if !f.tainted("n1") {
		t.Fatal("但宽限期过了之后还是要判")
	}
}

func TestDeletedNodeIsForgotten(t *testing.T) {
	f := newFx(t, Options{})
	f.addNode("n1")
	f.renew("n1")
	f.start()
	f.settle()
	f.step(30 * time.Second)
	if _, err := f.e.Store.Delete("nodes", core.NodeNamespace, "n1"); err != nil && !api.IsNotFound(err) {
		t.Fatal(err)
	}
	eventually(t, "节点被遗忘", func() bool {
		f.c.Enqueue("n1")
		f.c.mu.Lock()
		defer f.c.mu.Unlock()
		_, ok := f.c.obs["n1"]
		return !ok
	})
	// 同名节点重新注册：从头计时，不继承旧的观察记录。
	f.nodes = nil
	f.addNode("n1")
	f.settle()
	f.step(39 * time.Second)
	if f.tainted("n1") {
		t.Fatal("新节点继承了旧节点的计时")
	}
}
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/nodelifecycle/ && go test -race -count=1 -v -skip EndToEnd ./kube/nodelifecycle/
```

你应该看到（节选，时间/数字会略有出入）：

```
…（前面省略 7 行）
=== RUN   TestClockSkewBetweenNodeAndControllerIsIrrelevant/节点时钟快一小时
=== RUN   TestClockSkewBetweenNodeAndControllerIsIrrelevant/节点时钟慢一小时
--- PASS: TestClockSkewBetweenNodeAndControllerIsIrrelevant (0.18s)
    --- PASS: TestClockSkewBetweenNodeAndControllerIsIrrelevant/节点时钟快一小时 (0.09s)
    --- PASS: TestClockSkewBetweenNodeAndControllerIsIrrelevant/节点时钟慢一小时 (0.09s)
=== RUN   TestRecoveryRemovesTheTaintOnlyAfterKubeletReportsReady
--- PASS: TestRecoveryRemovesTheTaintOnlyAfterKubeletReportsReady (0.04s)
=== RUN   TestRecoveryRechecksTheLiveNodeBeforeRemovingTheTaint
--- PASS: TestRecoveryRechecksTheLiveNodeBeforeRemovingTheTaint (0.03s)
=== RUN   TestEvictionWaitsForTheDelayAndOnlyTouchesLivePodsOnThatNode
    nodelifecycle.go:107: nodelifecycle: evicting pod default/on-n1 from unreachable node n1
--- PASS: TestEvictionWaitsForTheDelayAndOnlyTouchesLivePodsOnThatNode (0.22s)
=== RUN   TestForceDeleteWaitsForTheGracePeriodToExpire
    nodelifecycle.go:107: nodelifecycle: evicting pod default/p from unreachable node n1
    nodelifecycle.go:107: nodelifecycle: evicting pod default/p from unreachable node n1
    nodelifecycle.go:107: nodelifecycle: evicting pod default/p from unreachable node n1
    nodelifecycle.go:107: nodelifecycle: force deleting pod default/p: kubelet on n1 cannot confirm termination
--- PASS: TestForceDeleteWaitsForTheGracePeriodToExpire (0.30s)
=== RUN   TestStaleSnapshotCannotDeleteARecreatedPod
    nodelifecycle.go:107: nodelifecycle: force deleting pod default/p: kubelet on n1 cannot confirm termination
    nodelifecycle.go:107: nodelifecycle: evicting pod default/p from unreachable node n1
--- PASS: TestStaleSnapshotCannotDeleteARecreatedPod (0.00s)
=== RUN   TestMonitorFindsAnExpiredLeaseWithoutAnyEvent
    manager.go:48: controller node-lifecycle: reconcile default/n1 failed: Get "http://127.0.0.1:34891/api/namespaces/default/nodes/n1": context canceled
--- PASS: TestMonitorFindsAnExpiredLeaseWithoutAnyEvent (0.01s)
=== RUN   TestRecoveredNodeIsNotEvicted
--- PASS: TestRecoveredNodeIsNotEvicted (0.72s)
=== RUN   TestAliveNodeIsNotEvictedEvenIfItsTaintIsOld
--- PASS: TestAliveNodeIsNotEvictedEvenIfItsTaintIsOld (0.12s)
=== RUN   TestControllerRestartDoesNotCondemnTheWholeClusterAtOnce
    manager.go:48: controller node-lifecycle: reconcile default/n1 failed: Get "http://127.0.0.1:43245/api/namespaces/default/nodes/n1": context canceled
--- PASS: TestControllerRestartDoesNotCondemnTheWholeClusterAtOnce (0.02s)
=== RUN   TestDeletedNodeIsForgotten
--- PASS: TestDeletedNodeIsForgotten (0.03s)
PASS
ok  	example.com/miniosb/kube/nodelifecycle	3.079s
```

## 第 6 步：端到端——以及一个被故意暴露出来的缺口

最后一个测试把所有组件接在一起：**真的 kubelet**（真进程、真的假时钟共享）注册节点、续约、跑一个 `sleep 600` 的 Pod；然后 kubelet 消失（等价于崩溃、被 `kill -9`、机器断网）；时间一格一格往前走：

1. 3 分钟健康：节点 `Ready=True`，没有污点；
2. 41 秒后：`Ready=Unknown` + 污点；
3. 5 分钟 + 之后：Pod 被优雅删除，宽限期到后被强制删除，`pod/web` 从 API 里消失。

测试的**最后一个断言是反的**：它断言进程**还活着**。

这就是脑裂。Pod 对象从 API 里没了，调度器、ReplicaSet 控制器都会认为"那个副本已经不存在了"——于是在别的节点上拉起一个新的。而旧节点上，进程还在跑：它可能还在写同一份数据，还在占着同一个外部资源。API 里的世界和真实的世界**对不上了**。

Kubernetes 自己对这个问题的态度是：**强制删除是危险的，是人（或控制器）明确选择的"我知道可能有风险"**。对一般的无状态应用，这没问题；对 StatefulSet，这个风险大到让它们干脆**不自动强制删除**。我们的实现在这里选择了"能删就删"，是为了让整条链路闭环；它能缩小这个窗口，但关不上。

真正关上它的地方是 **kubelet 回来的那一刻**：它发现本机有一批进程，对应的 Pod 在 API 里已经不存在了——这些就是孤儿，应该被清理。但 kubelet 现在重启之后"不认得"之前的进程（它只知道自己这一次运行里启动的）。这就是 O.19 要做的：**把进程的身份持久化，重启后认领，清理孤儿。**

（测试在最后用 `t.Cleanup` 把这个进程杀掉，不留垃圾。）

**新建 `kube/nodelifecycle/e2e_test.go`**

```go
package nodelifecycle

import (
	"context"
	"os"
	"strconv"
	"syscall"
	"testing"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/kube/kubelet"
)

// pidRuntime 包住真正的运行时，记下进程，测试结束时一个不剩地杀掉。
type pidRuntime struct {
	inner kubelet.Runtime
	procs chan kubelet.Proc
}

func (r pidRuntime) Start(spec kubelet.ProcSpec) (kubelet.Proc, error) {
	p, err := r.inner.Start(spec)
	if err == nil {
		r.procs <- p
	}
	return p, err
}

func alive(pid int) bool {
	// kill(pid, 0) 不发信号，只检查进程是否存在——僵尸进程也算"存在"，所以再看一眼 /proc 里的状态。
	if syscall.Kill(pid, 0) != nil {
		return false
	}
	b, err := os.ReadFile("/proc/" + strconv.Itoa(pid) + "/stat")
	if err != nil {
		return false
	}
	for i := len(b) - 1; i >= 0; i-- {
		if b[i] == ')' && i+2 < len(b) {
			return b[i+2] != 'Z'
		}
	}
	return true
}

// 整条链路：真 kubelet 注册节点、续约、跑 Pod；然后 kubelet 消失；控制器发现、打污点、驱逐、强制删除。
// 最后一步暴露了这个设计的代价——API 里的 Pod 没了，节点上的进程还在（脑裂）。O.19 会补上这一环。
func TestEndToEndKubeletDisappearsAndPodIsEvicted(t *testing.T) {
	f := newFx(t, Options{})
	f.start()

	rt := pidRuntime{inner: kubelet.ExecRuntime{}, procs: make(chan kubelet.Proc, 8)}
	k, err := kubelet.New(kubelet.Options{
		NodeName: "n1", Client: f.e.Client, RootDir: t.TempDir(), Runtime: rt, Clock: f.clk, Logf: t.Logf,
		PortLo: 44000, PortHi: 44100,
	})
	if err != nil {
		t.Fatal(err)
	}
	ctx, stopKubelet := context.WithCancel(context.Background())
	kdone := make(chan struct{})
	go func() { k.Run(ctx); close(kdone) }()
	t.Cleanup(func() { stopKubelet(); <-kdone })

	eventually(t, "节点注册并 Ready", func() bool {
		o, err := f.e.Store.Get("nodes", core.NodeNamespace, "n1")
		if err != nil {
			return false
		}
		n, _ := core.NodeFromObject(o)
		return n.Status.Conditions[core.CondReady].Status == "True"
	})
	f.nodes = []string{"n1"}
	f.up = true

	grace := int64(5)
	po := &api.Object{Metadata: api.ObjectMeta{Name: "web", Namespace: "default"}}
	po.SetSpec(core.PodSpec{NodeName: "n1", RestartPolicy: core.RestartNever, TerminationGracePeriodSeconds: &grace,
		Containers: []core.Container{{Name: "c", Command: []string{"sleep", "600"}}}})
	if _, err := f.e.Client.Resource("pods").Create(context.Background(), po); err != nil {
		t.Fatal(err)
	}
	var proc kubelet.Proc
	select {
	case proc = <-rt.procs:
	case <-time.After(5 * time.Second):
		t.Fatal("kubelet 没有启动容器")
	}
	t.Cleanup(func() { proc.Signal(syscall.SIGKILL) })
	eventually(t, "Pod Running", func() bool {
		o, err := f.e.Store.Get("pods", "default", "web")
		if err != nil {
			return false
		}
		p, _ := core.PodFromObject(o)
		return p.Status.Phase == core.PhaseRunning
	})

	// 健康的时候，几分钟过去，什么都不会发生。
	f.step(3 * time.Minute)
	if f.ready("n1") != "True" || f.tainted("n1") {
		t.Fatalf("kubelet 在续约，节点不该有事: ready=%s", f.ready("n1"))
	}

	// kubelet 进程消失（崩溃、机器断网、被 kill -9 ……）。它的进程组里的 Pod 进程没人管了。
	stopKubelet()
	<-kdone
	// 让控制器先把 kubelet 临终前的最后一次续约看进去，再开始计时——否则"最后一次看到它在动"可能落在后面。
	last, _ := f.e.Store.Get("leases", core.LeaseNamespace, "n1")
	f.waitCache(f.c.leases, core.LeaseNamespace, "n1", func(o *api.Object) bool { return o.Metadata.ResourceVersion == last.Metadata.ResourceVersion })
	f.settle()
	f.step(41 * time.Second)
	if f.ready("n1") != "Unknown" || !f.tainted("n1") {
		t.Fatalf("40 秒后应该失联: ready=%s tainted=%v", f.ready("n1"), f.tainted("n1"))
	}
	f.step(5*time.Minute + 10*time.Second)
	// 优雅删除之后，没有 kubelet 来确认——等宽限期过了，控制器强制删除。
	f.step(30 * time.Second)
	if got := f.podState("web"); got != "gone" {
		t.Fatalf("Pod 应该已经被强制删除: %s", got)
	}
	// 脑裂：API 里的 Pod 已经没了，可节点上的进程还活着。
	if !alive(proc.PID()) {
		t.Fatal("kubelet 退出时没有留下进程？那 O.19 就不需要了")
	}
	t.Logf("脑裂窗口：pod/web 已从 API 消失，进程 %d 仍在运行（O.19 的孤儿清理会处理它）", proc.PID())
}
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/nodelifecycle/ && go test -race -count=1 -v -run EndToEnd ./kube/nodelifecycle/
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestEndToEndKubeletDisappearsAndPodIsEvicted
    nodelifecycle.go:107: nodelifecycle: evicting pod default/web from unreachable node n1
    nodelifecycle.go:107: nodelifecycle: force deleting pod default/web: kubelet on n1 cannot confirm termination
    e2e_test.go:127: 脑裂窗口：pod/web 已从 API 消失，进程 14653 仍在运行（O.19 的孤儿清理会处理它）
--- PASS: TestEndToEndKubeletDisappearsAndPodIsEvicted (0.21s)
PASS
ok  	example.com/miniosb/kube/nodelifecycle	1.229s
```

运行：

```bash
go test -race -count=3 ./kube/...
```

你应该看到（节选，时间/数字会略有出入）：

```
?   	example.com/miniosb/kube/api	[no test files]
ok  	example.com/miniosb/kube/apiserver	1.669s
ok  	example.com/miniosb/kube/client	1.100s
ok  	example.com/miniosb/kube/controller	12.296s
ok  	example.com/miniosb/kube/core	1.054s
ok  	example.com/miniosb/kube/informer	4.267s
ok  	example.com/miniosb/kube/kubelet	50.512s
ok  	example.com/miniosb/kube/nodelifecycle	7.648s
ok  	example.com/miniosb/kube/scheduler	7.363s
ok  	example.com/miniosb/kube/workqueue	1.300s
```

## 第 7 步：变异验证

30 个变异，覆盖这一课加的每一条保护：

- **失联检测**：宽限期被放大 / 用节点的 renewTime 和控制器时钟相减 / 第一次见到节点不从现在计时 / 没有监控循环；
- **恢复**：不复查 Ready / 不等 Ready 变回 True / 把别人的污点一起摘 / 只要有污点就一直当作失联；
- **驱逐**：不看驱逐延迟 / 驱逐已结束的 Pod / 不按节点过滤 / 宽限期没到就强删 / 强删无 UID 前置条件 / 优雅删无 UID 前置条件 / 节点删除后不清理记录；
- **kubelet**：续约不更新时间 / 状态每次都写 / lastHeartbeat 不刷新 / 不修复 Unknown / 重新注册冲掉污点和 cordon / 冲掉别人的标签 / 周期任务堆叠 / loopGroup 关闭后仍启动任务；
- **调度器与校验**：忽略 NoExecute / 忽略污点 / 污点和租约的 5 种校验。

有一个值得说的**等价变异**：`handleAlive` 里有两层 Ready 检查——外层用缓存快照（便宜，大多数情况直接返回），内层在最新版本上复查（权威）。单独去掉外层，行为**不会变**——内层兜底，外层只是省一次 `GET`。这种变异测试是抓不住的，也不该去抓：强行"抓住"它需要测试去断言一次 `GET` 请求有没有发生，那是在测实现，不是在测行为。所以脚本里只变异内层，以及两层一起去掉。等价变异的识别本身就是变异测试的一部分功夫：看到存活，先问"是测试漏了，还是这段代码本来就是冗余的"。

另外两个变异第一次是"被抓住"的假象：它们让代码**编译不过**（变异之后有变量没用到），`go test` 因此失败。脚本现在会显示失败的具体来源，我一眼看到 `[build failed]` 就知道这不算数，把变异改成语义上的改动才算。

**新建 `demo/mutate-node.sh`**

```bash
#!/usr/bin/env bash
# 变异测试（O.18）：逐个拆掉节点心跳、失联检测、驱逐的保护机制，确认对应的测试会变红。
set -u
src=$(cd "$(dirname "$0")/.." && pwd)
rc=0

try() { # try <描述> <包目录> <文件> <sed 表达式> <要运行的测试正则>
  local desc=$1 pkg=$2 file=$3 expr=$4 pat=$5 tmp
  tmp=$(mktemp -d)
  mkdir -p "$tmp/m" && cp -r "$src/go.mod" "$src/kube" "$src/internal" "$tmp/m/"
  sed -i "$expr" "$tmp/m/kube/$pkg/$file"
  if diff -q "$src/kube/$pkg/$file" "$tmp/m/kube/$pkg/$file" >/dev/null; then
    echo "✗ 变异没有生效（sed 没匹配到）: $desc"; rc=1; rm -rf "$tmp"; return
  fi
  if (cd "$tmp/m" && go test -count=1 -run "$pat" "./kube/$pkg/" >"$tmp/out" 2>&1); then
    echo "✗ 变异存活（测试没有发现）: $desc"; rc=1
  else
    echo "✓ 变异被抓住: $desc"
    grep -m1 -E -- "--- FAIL|panic|build failed" "$tmp/out" | sed 's/^/    /'
  fi
  rm -rf "$tmp"
}

N=nodelifecycle.go
try "失联判定的宽限期被放大 100 倍" nodelifecycle $N 's|now.Sub(ob.seen) > c.opt.GracePeriod|now.Sub(ob.seen) > 100*c.opt.GracePeriod|' 'TestLeaseExpiry'
try "拿节点的 renewTime 和控制器自己的时钟相减" nodelifecycle $N 's|ob = observation{sig: sig, seen: now}|ob = observation{sig: sig, seen: func() time.Time { var ls core.LeaseSpec; if lease != nil \&\& lease.DecodeSpec(\&ls) == nil \&\& ls.RenewTime != nil { return *ls.RenewTime }; return now }()}|' 'TestClockSkew|TestControllerRestart'
try "第一次见到节点时不从现在开始计时" nodelifecycle $N 's|if !known \|\| ob.sig != sig {|if (!known \&\& sig != "") \|\| ob.sig != sig {|' 'TestNodeWithoutLease|TestControllerRestart'
try "没有监控循环，只靠事件触发" nodelifecycle $N 's|^\tm.Add(monitor{c})$|\t_ = monitor{c}|' 'TestMonitorFinds'
# 注意：handleAlive 里"外层检查"（用缓存快照）和"内层复查"（用最新版本）单独去掉外层是等价变异——内层兜底，行为不变，
# 外层只是省一次 GET；所以这里只变异内层，以及两层一起去掉。
try "摘污点前不在最新版本上复查 Ready" nodelifecycle $N 's|^\t\tif n.Status.Conditions\[core.CondReady\].Status != "True" {$|\t\tif false {|' 'TestRecoveryRechecks'
try "恢复时完全不等 Ready 变回 True 就摘污点" nodelifecycle $N '/^func (c \*Controller) handleAlive/,/^}/ { s/ || node.Status.Conditions\[core.CondReady\].Status != "True"//; s|^\t\tif n.Status.Conditions\[core.CondReady\].Status != "True" {$|\t\tif false {| }' 'TestRecoveryRemoves'
try "摘污点把别人的污点一起摘" nodelifecycle $N 's|if t.Key != core.TaintUnreachable {|if false {|' 'TestRecoveryRemoves'
try "只要还带着污点就一直当作失联" nodelifecycle $N 's#if now.Sub(ob.seen) > c.opt.GracePeriod {#if now.Sub(ob.seen) > c.opt.GracePeriod || node.Spec.FindTaint(core.TaintUnreachable) != nil {#' 'TestRecoveredNodeIsNotEvicted|TestAliveNodeIsNotEvicted|TestRecoveryRemoves'
try "不看驱逐延迟" nodelifecycle $N 's|now.Sub(\*taint.TimeAdded) < c.opt.EvictionDelay|now.Sub(*taint.TimeAdded) < 0|' 'TestEvictionWaits'
try "已经结束的 Pod 也驱逐" nodelifecycle $N 's/ || core.IsTerminalPhase(p.Status.Phase)//' 'TestEvictionWaits'
try "不按节点过滤（驱逐所有节点上的 Pod）" nodelifecycle $N 's|pods, err := c.pods.ByIndex(indexNode, node)|pods, err := c.pods.ByIndex(indexNode, node); pods = c.pods.List("", nil)|' 'TestEvictionWaits'
try "宽限期没到就强制删除" nodelifecycle $N 's|case !now.Before(\*p.Meta.DeletionTimestamp):|case true:|' 'TestForceDeleteWaits'
try "强制删除没有 UID 前置条件" nodelifecycle $N 's|res.ForceDelete(ctx, o.Metadata.Namespace, o.Metadata.Name, string(o.Metadata.UID))|res.ForceDelete(ctx, o.Metadata.Namespace, o.Metadata.Name, "")|' 'TestStaleSnapshot'
try "优雅删除没有 UID 前置条件" nodelifecycle $N 's|res.DeleteWithUID(ctx, o.Metadata.Namespace, o.Metadata.Name, string(o.Metadata.UID))|res.Delete(ctx, o.Metadata.Namespace, o.Metadata.Name)|' 'TestStaleSnapshot'
try "节点被删除后不清理观察记录" nodelifecycle $N 's|^\t\tdelete(c.obs, req.Name)$|\t\t_ = 0|' 'TestDeletedNodeIsForgotten'

K=node.go
try "续约不更新 renewTime" kubelet $K 's|RenewTime: \&now}|RenewTime: nil}; _ = now|' 'TestRegistersNode|TestLeaseRenewal|TestStopped'
try "节点状态每次检查都写（不看有没有变化）" kubelet $K 's|if sameJSON(before, after) {|if false {|' 'TestRegistersNode'
try "lastHeartbeat 永远不刷新" kubelet $K 's|now.Sub(\*before.LastHeartbeat) >= k.opt.NodeStatusReportInterval|now.Sub(*before.LastHeartbeat) < 0|' 'TestRegistersNode'
try "不修复被控制器改成 Unknown 的 Ready" kubelet $K 's/if c, ok := after.Conditions\[core.CondReady\]; !ok || c.Status != "True" {/if _, ok := after.Conditions[core.CondReady]; !ok {/' 'TestKubeletRepairsReady'
try "重新注册冲掉污点和 cordon" kubelet $K '/^func (k \*Kubelet) register/,/^func (k \*Kubelet) syncNodeStatus/ s|next := cur.DeepCopy()$|next := cur.DeepCopy(); next.SetSpec(core.NodeSpec{})|' 'TestReRegistration'
try "重新注册冲掉别人加的标签" kubelet $K 's|if next.Metadata.Labels == nil \&\& len(k.opt.Labels) > 0 {|next.Metadata.Labels = map[string]string{}; if false {|' 'TestReRegistration'
try "周期任务慢了也照样叠加新的" kubelet $K 's|if running.CompareAndSwap(false, true) {|if true {|' 'TestEverySkips'
try "loopGroup 关闭后还能启动新任务" kubelet $K 's|^\tif g.closed {$|\tif false {|' 'TestLoopGroupRefuses'

try "调度器不跳过 NoExecute 污点的节点" scheduler scheduler.go 's|n.Spec.HasEffect(core.TaintEffectNoSchedule, core.TaintEffectNoExecute)|n.Spec.HasEffect(core.TaintEffectNoSchedule)|' 'TestNoExecuteTaint'
try "调度器不看污点" scheduler scheduler.go 's|case n.Spec.HasEffect(core.TaintEffectNoSchedule, core.TaintEffectNoExecute):|case false:|' 'TestTaintedNode|TestFilters'
try "校验：允许同一个 key 的污点出现两次" core node.go 's|if seen\[t.Key\] {|if false {|' 'TestNodeTaintValidation'
try "校验：允许未知的污点效果" core node.go 's|t.Effect != TaintEffectNoSchedule \&\& t.Effect != TaintEffectNoExecute|false|' 'TestNodeTaintValidation'
try "校验：允许空 key 的污点" core node.go 's|if t.Key == "" {|if false {|' 'TestNodeTaintValidation'
try "校验：租约不要求持有者" core lease.go 's|if s.HolderIdentity == "" {|if false {|' 'TestLeaseValidation'
try "校验：租约有效期可以是 0" core lease.go 's|s.DurationSeconds <= 0|s.DurationSeconds < 0|' 'TestLeaseValidation'
exit $rc
```

运行：

```bash
bash demo/mutate-node.sh
```

你应该看到（节选，时间/数字会略有出入）：

```
✓ 变异被抓住: 失联判定的宽限期被放大 100 倍
    --- FAIL: TestLeaseExpiryMarksUnknownAndTaints (0.02s)
✓ 变异被抓住: 拿节点的 renewTime 和控制器自己的时钟相减
    --- FAIL: TestClockSkewBetweenNodeAndControllerIsIrrelevant (0.16s)
✓ 变异被抓住: 第一次见到节点时不从现在开始计时
    --- FAIL: TestNodeWithoutLeaseGetsAGracePeriodThenExpires (0.02s)
✓ 变异被抓住: 没有监控循环，只靠事件触发
    --- FAIL: TestMonitorFindsAnExpiredLeaseWithoutAnyEvent (5.00s)
✓ 变异被抓住: 摘污点前不在最新版本上复查 Ready
    --- FAIL: TestRecoveryRechecksTheLiveNodeBeforeRemovingTheTaint (0.02s)
✓ 变异被抓住: 恢复时完全不等 Ready 变回 True 就摘污点
    --- FAIL: TestRecoveryRemovesTheTaintOnlyAfterKubeletReportsReady (0.02s)
✓ 变异被抓住: 摘污点把别人的污点一起摘
    --- FAIL: TestRecoveryRemovesTheTaintOnlyAfterKubeletReportsReady (0.03s)
✓ 变异被抓住: 只要还带着污点就一直当作失联
    --- FAIL: TestRecoveryRemovesTheTaintOnlyAfterKubeletReportsReady (5.02s)
✓ 变异被抓住: 不看驱逐延迟
    --- FAIL: TestEvictionWaitsForTheDelayAndOnlyTouchesLivePodsOnThatNode (0.19s)
✓ 变异被抓住: 已经结束的 Pod 也驱逐
    --- FAIL: TestEvictionWaitsForTheDelayAndOnlyTouchesLivePodsOnThatNode (0.20s)
✓ 变异被抓住: 不按节点过滤（驱逐所有节点上的 Pod）
    --- FAIL: TestEvictionWaitsForTheDelayAndOnlyTouchesLivePodsOnThatNode (0.20s)
✓ 变异被抓住: 宽限期没到就强制删除
    --- FAIL: TestForceDeleteWaitsForTheGracePeriodToExpire (0.10s)
✓ 变异被抓住: 强制删除没有 UID 前置条件
    --- FAIL: TestStaleSnapshotCannotDeleteARecreatedPod (0.00s)
✓ 变异被抓住: 优雅删除没有 UID 前置条件
    --- FAIL: TestStaleSnapshotCannotDeleteARecreatedPod (0.00s)
✓ 变异被抓住: 节点被删除后不清理观察记录
    --- FAIL: TestDeletedNodeIsForgotten (5.02s)
✓ 变异被抓住: 续约不更新 renewTime
    --- FAIL: TestRegistersNodeAndKeepsItsLeaseFresh (5.01s)
✓ 变异被抓住: 节点状态每次检查都写（不看有没有变化）
    --- FAIL: TestRegistersNodeAndKeepsItsLeaseFresh (0.04s)
✓ 变异被抓住: lastHeartbeat 永远不刷新
    --- FAIL: TestRegistersNodeAndKeepsItsLeaseFresh (5.04s)
✓ 变异被抓住: 不修复被控制器改成 Unknown 的 Ready
    --- FAIL: TestKubeletRepairsReadyThatTheControllerMarkedUnknown (5.01s)
✓ 变异被抓住: 重新注册冲掉污点和 cordon
    --- FAIL: TestReRegistrationKeepsTaintsAndCordon (0.01s)
✓ 变异被抓住: 重新注册冲掉别人加的标签
    --- FAIL: TestReRegistrationKeepsTaintsAndCordon (0.01s)
✓ 变异被抓住: 周期任务慢了也照样叠加新的
    --- FAIL: TestEverySkipsABeatWhileThePreviousRunIsStillGoing (0.01s)
✓ 变异被抓住: loopGroup 关闭后还能启动新任务
    --- FAIL: TestLoopGroupRefusesNewWorkAfterClose (0.00s)
✓ 变异被抓住: 调度器不跳过 NoExecute 污点的节点
    --- FAIL: TestNoExecuteTaintAlsoBlocksScheduling (3.00s)
✓ 变异被抓住: 调度器不看污点
    --- FAIL: TestTaintedNodeIsSkippedUntilTheTaintIsRemoved (3.01s)
✓ 变异被抓住: 校验：允许同一个 key 的污点出现两次
    --- FAIL: TestNodeTaintValidation (0.00s)
✓ 变异被抓住: 校验：允许未知的污点效果
    --- FAIL: TestNodeTaintValidation (0.00s)
✓ 变异被抓住: 校验：允许空 key 的污点
    --- FAIL: TestNodeTaintValidation (0.00s)
✓ 变异被抓住: 校验：租约不要求持有者
    --- FAIL: TestLeaseValidation (0.00s)
✓ 变异被抓住: 校验：租约有效期可以是 0
    --- FAIL: TestLeaseValidation (0.00s)
```

## 这一课留下的缺口

1. **孤儿进程。** 强制删除之后，节点上的进程还在。→ O.19（kubelet 重启接管：持久化进程身份，清理 API 里已经不存在的 Pod 对应的进程）
2. **没有容忍（toleration）。** Pod 不能声明"我能容忍这个污点多久"。真实的 Kubernetes 默认给每个 Pod 加 `tolerationSeconds: 300` 的容忍，驱逐延迟是**每个 Pod 的属性**；我们把它简化成了**节点级**的一个参数。
3. **没有驱逐限速，没有"全场失联"保护。** 如果网络分区让**所有**节点同时和 API 失联，我们的控制器会在 5 分钟后把所有 Pod 全部驱逐——这几乎肯定是控制器这一侧出了问题，而不是整个集群同时挂了。真实的 Kubernetes 在失联节点比例过高时会降低甚至停止驱逐（"区域不健康"模式）。
4. **已经结束的 Pod 留在失联节点上。** 我们刻意跳过了 `Succeeded/Failed` 的 Pod（它们不占资源），但它们也永远不会被清理。真实的 Kubernetes 有独立的 PodGC 处理。
5. **节点对象删除后，上面的 Pod 成了孤儿。** 同上，需要 PodGC。

下一课：kubelet 重启之后怎么认领已经在跑的进程——这也是关上本课脑裂窗口的地方。

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 用本机时钟比较对端写入的时间戳 | 时钟偏差会造成误判；控制器只比较“我多久没看到租约更新了”，用自己的单调时钟 |
| 节点失联立刻驱逐所有 Pod | 网络抖动就大面积重建；先加污点禁止新调度，宽限期后才驱逐 |
| 心跳写整个 Node 对象 | 写放大且与其他写者冲突；租约是一个小对象，只更新续约时间 |
| 驱逐没有速率限制 | 一个故障域整体失联会同时驱逐海量 Pod；需要限速 |
| 强制删除节点上的 Pod 就当它们没了 | 进程可能还在节点上跑（脑裂）；这是本课故意暴露的缺口 |

## 思考题

1. （原理）为什么要用租约而不是直接更新 Node 的 `lastHeartbeat`？
2. （变形）污点和驱逐为什么是两步？
3. （场景）节点其实没挂只是网络断了，驱逐之后会发生什么？

## 艾宾浩斯复习区

**次日**：不看代码，说出节点失联处理的三步（租约→污点→驱逐）及每步的目的。
**第 4 天**：手写“失联检测器”：只用单调时钟，输入租约更新事件与当前时间，输出节点是否失联。

- 答案要点（先自己做，再看答案）
    1. Node 对象大、被很多组件写；频繁心跳会造成写放大和 watch 事件风暴。租约是专用的小对象，续约便宜且互不干扰。
    2. 污点（NoSchedule）立刻停止往故障节点放新 Pod，代价小可回滚；驱逐代价大（重建负载），要等到确认失联足够久才做。
    3. 节点上的原进程还在跑，而 API 里 Pod 已被替换——脑裂。这就是为什么 O.19 要让 kubelet 重启/恢复后对账并清理孤儿。

> ⚠️
>
> **需核对**：教学版没有故障域速率分级（zone-aware eviction）等；宽限期与超时数值是为测试便利选取的。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.17 kubelet（下）：就绪探针与存活探针](O.17-kubelet%EF%BC%88%E4%B8%8B%EF%BC%89%EF%BC%9A%E5%B0%B1%E7%BB%AA%E6%8E%A2%E9%92%88%E4%B8%8E%E5%AD%98%E6%B4%BB%E6%8E%A2%E9%92%88.md)　｜　下一篇：[O.19 kubelet 重启：认领还在跑的进程，清理没人要的孤儿](O.19-kubelet-%E9%87%8D%E5%90%AF%EF%BC%9A%E8%AE%A4%E9%A2%86%E8%BF%98%E5%9C%A8%E8%B7%91%E7%9A%84%E8%BF%9B%E7%A8%8B%EF%BC%8C%E6%B8%85%E7%90%86%E6%B2%A1%E4%BA%BA%E8%A6%81%E7%9A%84%E5%AD%A4%E5%84%BF.md)
