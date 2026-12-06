# O.21 Pool 控制器：预热池与原子分配

> 必修 ｜ 建议 240 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 240 分钟｜前置：O.20｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

**Pool 预热池**：提前把一批 Pod 跑起来，沙箱来了就“领”一个，创建从“造 Pod”变成“一次注解写入”。两半：Pool 控制器让池保持有 Pod 可领（`bufferMin/bufferMax/poolMin/poolMax/maxUnavailable`，扩缩容、滚动更新、回收）；**分配**——每个 Pod 至多属于一个沙箱，这是整个系统最硬的约束。设计纪律：内存分配表是权威、注解只是副本；两步提交（先占内存再写注解，结果不明时宁可多占）；回收 = 删 Pod 绝不复用；删除发出后要等缓存看到 Pod 消失才释放记录。

## 为什么要有这一课（和你的工作的联系）

缓存滞后在 O.20 只会造成重复创建（浪费），在这里会造成**重复分配（越权）**——两个用户可能进入同一个容器互相看到文件。这是多租户系统里“并发 + 缓存 + 持久化副本”最典型的正确性课题。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `21-o21`。
上一课的 BatchSandbox 是"现场造 Pod"：创建一个沙箱要等调度、拉镜像、起进程、过就绪探针，少则几秒，多则几十秒。OpenSandbox 的答案是 **Pool**：提前把一批 Pod 跑起来放着，沙箱来了就**领**一个。创建一个沙箱从"造 Pod"变成"一次注解写入"。

```yaml
kind: Pool
metadata: {name: py}
spec:
  template: {...}            # 池里 Pod 的模板
  capacitySpec:
    bufferMin: 2             # 空闲且就绪的 Pod 不少于 2 个
    bufferMax: 5             #                  不多于 5 个
    poolMin: 3               # 池里 Pod 总数（含已领走的）不少于 3
    poolMax: 20              #                                  不多于 20——成本保险丝
  maxUnavailable: 2          # 同时"没就绪"的池 Pod 数上限，默认目标总数的 25%
---
kind: BatchSandbox
spec: {replicas: 3, poolRef: py}   # 不写 template，从池 py 领 3 个 Pod
```

这一课要写的东西有两半：

1. **Pool 控制器**：让池保持"有 Pod 可领"（扩缩容、滚动更新、回收被用过的 Pod）；
2. **分配**：把空闲 Pod 交给 `poolRef` 指向这个池的 BatchSandbox。**每个 Pod 至多属于一个沙箱**——这是整个系统最硬的一条约束。把同一个 Pod 分给两个沙箱，意味着两个用户在同一个容器里互相看得见彼此的文件。

难点全部在第二半，而且是 O.20 那个"缓存是滞后的"的升级版：O.20 里滞后只会造成重复创建（浪费），现在滞后会造成**重复分配（越权）**。所以设计上有几条纪律，先列出来，后面每条都有测试、有变异守着：

- **内存里的分配表是权威**，BatchSandbox 上的 `alloc-status` 注解只是它的持久化副本。读缓存里的注解来判断"谁拿了什么"是错的——缓存永远比我们刚写的旧。
- **两步提交**：先 `store.Add`（内存里先占住），再挂 finalizer，最后写注解——注解写成功，才算"交接完成"。任何一步失败，不回滚内存，而是标脏、用 API 里**实时**的注解重新对齐。结果不明（超时、断连）的时候，宁可让 Pod 多占一会儿，也不要冒险分给别人。
- **回收 = 删 Pod，绝不复用**。用过的沙箱里可能有任意东西。删除发出去以后，分配表里的记录要等**缓存看到 Pod 真的在终止或已消失**才释放。
- **期望值按名字记**，不是按计数：缩容、滚动更新、回收三种删除并发进行，计数式期望值会串（缩容的删除被回收的"已观察到"抵消掉）。

顺序：Pool 类型与校验 → 分配表与打包调度 → 控制器 → 沙箱一侧的状态汇总（三处补丁） → 夹具与测试 → 端到端 → 变异验证。

## 第 1 步：Pool 的类型、校验与 revision

放在 `kube/core/pool.go`。几个设计点：

- **容量四元组**。`bufferMin/Max` 管**空闲且就绪**的 Pod 数，`poolMin/Max` 管**总数**。校验拒绝 `bufferMin > bufferMax`、`poolMin > poolMax`，还有一条不那么显然的：`bufferMin > poolMax`——想要的缓冲比整个池的硬上限还大，控制器会永远想补、永远补不了。
- **`maxUnavailable ≥ 1`**。写 0 等于"不许创建任何没就绪的 Pod"，池永远起不来；与其允许这种配置，不如在创建时拒绝。不写则取 `ceil(目标总数 / 4)`，至少 1。
- **模板可变**。改模板就是滚动更新；和 BatchSandbox 的"模板不可变"不同，池里都是空闲 Pod，换掉没有代价（已领走的不动，见后）。
- **`PoolRevision` 只哈希模板**，不看容量参数。调大 `bufferMax` 不应该让整池 Pod 被换掉。`json.Marshal` 对 map 键排序，同样的内容总是同一个哈希。
- **`ParseAllocStatus`**：没有注解 = 还没分到；**有注解但读不懂 = 错误**。如果把坏记录当成空记录，已经领走的 Pod 会被再分给别人。

**新建 `kube/core/pool.go`**

```go
package core

import (
	"crypto/sha256"
	"encoding/hex"
	"encoding/json"
	"fmt"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/apiserver"
)

// Pool 是 OpenSandbox 的预热池：提前把一批 Pod 跑起来放着，BatchSandbox 来领取的时候不用再等镜像、启动、就绪探针。
// 创建一个沙箱从"几十秒"变成"一次注解写入"，这就是池存在的全部理由。
const (
	PoolKind       = "Pool"
	PoolAPIVersion = "sandbox.opensandbox.io/v1alpha1"

	// LabelPoolName / LabelPoolRevision 打在池创建的每个 Pod 上。
	// revision 是模板的哈希：模板变了，旧 revision 的空闲 Pod 就要被换掉。
	LabelPoolName     = "pool.opensandbox.io/name"
	LabelPoolRevision = "pool.opensandbox.io/revision"

	// AnnotationAllocStatus 是 BatchSandbox 上的注解，记录"池把哪些 Pod 分给了我"：{"pods":[...],"poolRef":"…","generation":N}。
	// 它是分配关系的**持久化副本**——池控制器内存里的分配表丢了（重启），就靠扫描所有 BatchSandbox 的这个注解重建。
	AnnotationAllocStatus = "sandbox.opensandbox.io/alloc-status"

	// FinalizerPoolAllocation 保证"池里领出去的 Pod 被回收之前，BatchSandbox 不会消失"。
	FinalizerPoolAllocation = "batch-sandbox.sandbox.opensandbox.io/pool-allocation"

	maxPoolNameLen = 50 // Pod 名字是 "<池名>-<5 位随机后缀>"
)

// PoolCapacity 描述池的容量边界。
//
//	BufferMin/BufferMax：空闲且就绪的 Pod 数量应当保持在这个区间里。比 BufferMin 少就补，比 BufferMax 多就缩。
//	PoolMin/PoolMax：池里 Pod 总数（包括已分配的）的下限和上限。PoolMax 是硬上限，是成本的保险丝。
type PoolCapacity struct {
	BufferMax int `json:"bufferMax"`
	BufferMin int `json:"bufferMin"`
	PoolMax   int `json:"poolMax"`
	PoolMin   int `json:"poolMin"`
}

// PoolSpec 是池的期望状态。
type PoolSpec struct {
	Template *PodTemplate `json:"template"`
	Capacity PoolCapacity `json:"capacitySpec"`
	// MaxUnavailable 限制同时处于"没就绪"状态的池 Pod 数（扩容、滚动更新都受它约束）。
	// 不填则取目标总数的 25%（向上取整，至少 1）。
	MaxUnavailable *int `json:"maxUnavailable,omitempty"`
}

// PoolStatus 是池的观察状态。
type PoolStatus struct {
	ObservedGeneration int64  `json:"observedGeneration"`
	Revision           string `json:"revision"`
	Total              int    `json:"total"`     // 池拥有的 Pod 数（包括正在终止的）
	Allocated          int    `json:"allocated"` // 已经分给沙箱的
	Available          int    `json:"available"` // 空闲且就绪的：随时可以领走
	Updated            int    `json:"updated"`   // 已经是最新 revision 的
}

// Pool 是类型化的视图。
type Pool struct {
	Meta   api.ObjectMeta
	Spec   PoolSpec
	Status PoolStatus
}

// PoolFromObject 把通用对象解码成 Pool。
func PoolFromObject(o *api.Object) (*Pool, error) {
	p := &Pool{Meta: o.Metadata}
	if err := o.DecodeSpec(&p.Spec); err != nil {
		return nil, err
	}
	if err := o.DecodeStatus(&p.Status); err != nil {
		return nil, err
	}
	return p, nil
}

// PoolRevision 是模板的内容哈希。只看会影响 Pod 的东西（标签、注解、spec），不看池的容量参数：
// 调整缓冲大小不应该导致整池 Pod 被换掉。
func PoolRevision(t *PodTemplate) string {
	raw, _ := json.Marshal(t) // map 的键会被排序，所以同样的内容总是同一个哈希
	sum := sha256.Sum256(raw)
	return hex.EncodeToString(sum[:])[:10]
}

// ScaleMaxUnavailable 返回"同时允许多少个池 Pod 没就绪"。desired 是目标 Pod 总数。
func (s PoolSpec) ScaleMaxUnavailable(desired int) int {
	if s.MaxUnavailable != nil {
		return *s.MaxUnavailable
	}
	n := (desired + 3) / 4 // 25%，向上取整
	if n < 1 {
		n = 1
	}
	return n
}

// ValidatePool 校验创建与更新。模板是可以改的——改模板就是"滚动更新"，由控制器负责把空闲 Pod 一批批换掉。
func ValidatePool(next, old *api.Object) error {
	var s PoolSpec
	if err := json.Unmarshal(next.Spec, &s); err != nil {
		return fmt.Errorf("spec: %v", err)
	}
	if len(next.Metadata.Name) > maxPoolNameLen {
		return fmt.Errorf("metadata.name must be at most %d characters (pod names are <name>-<suffix>)", maxPoolNameLen)
	}
	if s.Template == nil {
		return fmt.Errorf("spec.template is required")
	}
	raw, _ := json.Marshal(s.Template.Spec)
	if err := ValidatePod(&api.Object{Spec: raw}, nil); err != nil {
		return fmt.Errorf("spec.template: %v", err)
	}
	c := s.Capacity
	for name, v := range map[string]int{"bufferMax": c.BufferMax, "bufferMin": c.BufferMin, "poolMax": c.PoolMax, "poolMin": c.PoolMin} {
		if v < 0 {
			return fmt.Errorf("spec.capacitySpec.%s must not be negative", name)
		}
	}
	if c.BufferMin > c.BufferMax {
		return fmt.Errorf("spec.capacitySpec.bufferMin (%d) must not exceed bufferMax (%d)", c.BufferMin, c.BufferMax)
	}
	if c.PoolMin > c.PoolMax {
		return fmt.Errorf("spec.capacitySpec.poolMin (%d) must not exceed poolMax (%d)", c.PoolMin, c.PoolMax)
	}
	if c.BufferMin > c.PoolMax {
		// 缓冲区的下限比整个池的上限还大：控制器想补 Pod，PoolMax 又不让，永远在原地打转。
		return fmt.Errorf("spec.capacitySpec.bufferMin (%d) must not exceed poolMax (%d)", c.BufferMin, c.PoolMax)
	}
	if s.MaxUnavailable != nil && *s.MaxUnavailable < 1 {
		return fmt.Errorf("spec.maxUnavailable must be at least 1 (0 would forbid creating any pod)")
	}
	return nil
}

// PoolResource 是 Pool 的注册信息。
var PoolResource = apiserver.Resource{
	Plural: "pools", Kind: PoolKind, APIVersion: PoolAPIVersion, Validate: ValidatePool,
}

// AllocStatus 是 alloc-status 注解的内容。
type AllocStatus struct {
	Pods       []string `json:"pods"`
	PoolRef    string   `json:"poolRef,omitempty"`
	Generation int64    `json:"generation,omitempty"`
}

// ParseAllocStatus 读取 BatchSandbox 上的分配记录。没有注解就是"还没分到任何 Pod"；
// 有注解但读不懂就是错误——宁可让调谐失败、被人注意到，也不要把一个坏掉的记录当成"空"，那样已经领走的 Pod 会被再分给别人。
func ParseAllocStatus(o *api.Object) (AllocStatus, error) {
	raw := o.Metadata.Annotations[AnnotationAllocStatus]
	if raw == "" {
		return AllocStatus{}, nil
	}
	var a AllocStatus
	if err := json.Unmarshal([]byte(raw), &a); err != nil {
		return AllocStatus{}, fmt.Errorf("%s/%s: bad %s annotation: %v", o.Metadata.Namespace, o.Metadata.Name, AnnotationAllocStatus, err)
	}
	return a, nil
}
```

**新建 `kube/core/pool_validate_test.go`**

```go
package core

import (
	"strings"
	"testing"

	"example.com/miniosb/kube/api"
)

func poolObj(name string, spec PoolSpec) *api.Object {
	o := &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: "default"}}
	if err := o.SetSpec(spec); err != nil {
		panic(err)
	}
	return o
}

func okPool() PoolSpec {
	return PoolSpec{Template: okTemplate(), Capacity: PoolCapacity{BufferMin: 1, BufferMax: 3, PoolMin: 1, PoolMax: 10}}
}

func TestValidatePool(t *testing.T) {
	mut := func(f func(*PoolSpec)) PoolSpec { s := okPool(); f(&s); return s }
	cases := []struct {
		name string
		obj  *api.Object
		want string
	}{
		{"合法", poolObj("p", okPool()), ""},
		{"全零合法（一个空池）", poolObj("p", PoolSpec{Template: okTemplate()}), ""},
		{"没有模板", poolObj("p", mut(func(s *PoolSpec) { s.Template = nil })), "template is required"},
		{"模板里没有容器", poolObj("p", mut(func(s *PoolSpec) { s.Template = &PodTemplate{} })), "spec.template"},
		{"名字太长", poolObj(strings.Repeat("x", maxPoolNameLen+1), okPool()), "metadata.name"},
		{"负数", poolObj("p", mut(func(s *PoolSpec) { s.Capacity.PoolMax = -1 })), "negative"},
		{"bufferMin 大于 bufferMax", poolObj("p", mut(func(s *PoolSpec) { s.Capacity.BufferMin, s.Capacity.BufferMax = 4, 3 })), "bufferMin"},
		{"poolMin 大于 poolMax", poolObj("p", mut(func(s *PoolSpec) { s.Capacity.PoolMin, s.Capacity.PoolMax = 11, 10 })), "poolMin"},
		{"bufferMin 大于 poolMax", poolObj("p", mut(func(s *PoolSpec) { s.Capacity = PoolCapacity{BufferMin: 5, BufferMax: 5, PoolMax: 4} })), "poolMax"},
		{"maxUnavailable 为零", poolObj("p", mut(func(s *PoolSpec) { s.MaxUnavailable = ptr(0) })), "maxUnavailable"},
	}
	for _, c := range cases {
		err := ValidatePool(c.obj, nil)
		switch {
		case c.want == "" && err != nil:
			t.Errorf("%s: 不该被拒绝: %v", c.name, err)
		case c.want != "" && (err == nil || !strings.Contains(err.Error(), c.want)):
			t.Errorf("%s: 应该被拒绝并提到 %q，实际: %v", c.name, c.want, err)
		}
	}
	// 模板可以改：那就是滚动更新。
	next := mut(func(s *PoolSpec) { s.Template.Spec.Containers[0].Command = []string{"sleep", "1"} })
	if err := ValidatePool(poolObj("p", next), poolObj("p", okPool())); err != nil {
		t.Errorf("改模板应该允许: %v", err)
	}
}

func TestPoolRevisionOnlyDependsOnThePodTemplate(t *testing.T) {
	a := okPool()
	b := okPool()
	b.Capacity.BufferMax = 99
	b.MaxUnavailable = ptr(3)
	if PoolRevision(a.Template) != PoolRevision(b.Template) {
		t.Fatal("容量参数不该影响 revision：调缓冲大小不应该换掉整池 Pod")
	}
	c := okPool()
	c.Template.Labels = map[string]string{"x": "1"}
	if PoolRevision(a.Template) == PoolRevision(c.Template) {
		t.Fatal("模板的标签变了，revision 必须变")
	}
	d := okPool()
	d.Template.Spec.Containers[0].Command = []string{"sleep", "7"}
	if PoolRevision(a.Template) == PoolRevision(d.Template) {
		t.Fatal("模板的 spec 变了，revision 必须变")
	}
}

func TestScaleMaxUnavailable(t *testing.T) {
	var s PoolSpec
	for _, c := range []struct{ desired, want int }{{0, 1}, {1, 1}, {4, 1}, {5, 2}, {8, 2}, {9, 3}, {100, 25}} {
		if got := s.ScaleMaxUnavailable(c.desired); got != c.want {
			t.Errorf("desired=%d: 得到 %d，期望 %d", c.desired, got, c.want)
		}
	}
	s.MaxUnavailable = ptr(7)
	if s.ScaleMaxUnavailable(100) != 7 {
		t.Error("显式设置的值应该原样使用")
	}
}

func TestParseAllocStatus(t *testing.T) {
	o := &api.Object{Metadata: api.ObjectMeta{Name: "s", Namespace: "default"}}
	a, err := ParseAllocStatus(o)
	if err != nil || len(a.Pods) != 0 {
		t.Fatalf("没有注解应该是空记录: %v %v", a, err)
	}
	o.Metadata.Annotations = map[string]string{AnnotationAllocStatus: `{"pods":["a","b"],"poolRef":"p"}`}
	if a, err = ParseAllocStatus(o); err != nil || len(a.Pods) != 2 || a.PoolRef != "p" {
		t.Fatalf("解析错误: %v %v", a, err)
	}
	o.Metadata.Annotations[AnnotationAllocStatus] = `{"pods":`
	if _, err = ParseAllocStatus(o); err == nil {
		t.Fatal("坏掉的记录必须报错，不能当成空记录")
	}
}
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/core/ && go test -race -count=1 -v -run 'Pool|ScaleMax|AllocStatus' ./kube/core/
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestValidatePool
--- PASS: TestValidatePool (0.00s)
=== RUN   TestPoolRevisionOnlyDependsOnThePodTemplate
--- PASS: TestPoolRevisionOnlyDependsOnThePodTemplate (0.00s)
=== RUN   TestScaleMaxUnavailable
--- PASS: TestScaleMaxUnavailable (0.00s)
=== RUN   TestParseAllocStatus
--- PASS: TestParseAllocStatus (0.00s)
PASS
ok  	example.com/miniosb/kube/core	1.025s
```

## 第 2 步：分配表、打包调度与按名字的期望值

`alloc.go` 里有三样东西：

**`packedSchedule`**：纯函数。输入是"可领的 Pod 列表"和"每个沙箱还差几个"（按创建时间排好队），输出是"谁拿哪几个"和"还缺几个"。排在前面的先拿满再轮到下一个；一个沙箱可以**只拿到一部分**，缺口记进 `unmet`，由池去扩容。为什么允许部分满足：要求"全给或全不给"，池紧张时小请求总能插队拿走刚就绪的那个，大请求被饿死；部分满足下先来的一定会完成，只是慢。纯函数还有个好处：可以用性质测试——任何输入下，分出去的 Pod 不重复、不超过可用数、不超过请求数。

**`allocStore`**：每个池一张 `pod → 沙箱` 的表，带锁。`Snapshot` 返回**副本**（调用方拿着它做一轮决策，期间别的 goroutine 改表不能影响它）。

**`nameExpectations`**：按**名字**记的创建/删除期望值。O.14 的期望值是计数——"我发了 3 个删除，等 3 个 Delete 事件"。在这里不行：缩容、滚动更新、回收三种来源的删除同时在飞，计数会混：回收的 Pod 消失了，把缩容的 3 个期望值抵掉一个，缩容那边就误以为自己的删除都落地了。按名字记就没有串扰：每个删除只被"那个 Pod 在缓存里终止或消失"这一件事兑现。

两个兑现条件值得说：删除期望 = 缓存里**不再有**这个 Pod，**或** Pod 已有 `deletionTimestamp`（优雅删除期间对象还在，但已经算"看到了"）；创建期望 = 缓存里**出现**了这个名字。创建期望还有 TTL，超时就放弃——创建请求结果不明（超时）时，不知道 Pod 到底有没有建出来，等一会儿而不是永远等。结果不明的创建用一个"未知名字"占位，宽限 5 秒。

**新建 `kube/batchsandbox/alloc.go`**

```go
package batchsandbox

import (
	"slices"
	"sort"
	"sync"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/workqueue"
)

// ---- 打包调度：纯函数 ----

// sandboxRequest 是一个沙箱还差几个 Pod。
type sandboxRequest struct {
	Name       string
	Supplement int
}

// allocation 是"把这些 Pod 分给这个沙箱"的决定。
type allocation struct {
	Sandbox string
	Pods    []string
}

// packedSchedule 按请求的顺序依次满足：排在前面的沙箱先拿满，再轮到下一个。
//
// 这是原项目的默认算法（PackedSchedule）。顺序就是公平性——调用方按创建时间排好队，先来的先得。
// 一个沙箱可以只拿到一部分（池里暂时不够），剩下的缺口记入 unmet，由池去扩容；拿到的部分它先留着。
//
// 为什么允许"部分满足"而不是"要么全给要么不给"：后者在池很紧张的时候会饿死大请求
// （小请求总是能插队拿走刚就绪的那一个），前者先来的一定会完成，只是慢。
func packedSchedule(available []string, reqs []sandboxRequest) (out []allocation, unmet int) {
	for _, rq := range reqs {
		if rq.Supplement <= 0 {
			continue
		}
		take := min(rq.Supplement, len(available))
		if take > 0 {
			out = append(out, allocation{Sandbox: rq.Name, Pods: slices.Clone(available[:take])})
			available = available[take:]
		}
		unmet += rq.Supplement - take
	}
	return out, unmet
}

// ---- 分配表 ----

// allocStore 是池控制器内存里的分配表：每个池一张 pod → 沙箱。
//
// 它才是分配的**权威**，BatchSandbox 上的 alloc-status 注解只是它的持久化副本。
// 为什么不直接读注解？因为注解是通过 informer 缓存读到的，而缓存永远比我们刚写的内容旧：
// 刚把 p1 分给 A、注解写成功了，下一次调谐缓存里 A 还没有这条记录，如果以缓存为准，
// 我们会觉得 A 还缺 Pod，再分一遍——或者觉得 p1 还空着，把它分给 B。内存表是同步更新的，没有这个窗口。
//
// 代价是进程重启会丢——所以要有 recover：从所有 BatchSandbox 的注解重建它。
type allocStore struct {
	mu    sync.Mutex
	pools map[string]map[string]string // 池 key → pod 名 → 沙箱名
}

func newAllocStore() *allocStore { return &allocStore{pools: map[string]map[string]string{}} }

func (s *allocStore) pool(pk string) map[string]string {
	m := s.pools[pk]
	if m == nil {
		m = map[string]string{}
		s.pools[pk] = m
	}
	return m
}

// Snapshot 返回某个池的分配表副本。
func (s *allocStore) Snapshot(pk string) map[string]string {
	s.mu.Lock()
	defer s.mu.Unlock()
	out := make(map[string]string, len(s.pools[pk]))
	for p, sb := range s.pools[pk] {
		out[p] = sb
	}
	return out
}

// Add 把 pods 记到 sandbox 名下。
func (s *allocStore) Add(pk, sandbox string, pods []string) {
	s.mu.Lock()
	defer s.mu.Unlock()
	m := s.pool(pk)
	for _, p := range pods {
		m[p] = sandbox
	}
}

// Set 用 pods 替换 sandbox 名下的全部记录（从注解重新同步时用）。
func (s *allocStore) Set(pk, sandbox string, pods []string) {
	s.mu.Lock()
	defer s.mu.Unlock()
	m := s.pool(pk)
	for p, sb := range m {
		if sb == sandbox {
			delete(m, p)
		}
	}
	for _, p := range pods {
		m[p] = sandbox
	}
}

// Release 从表里去掉 pods。
func (s *allocStore) Release(pk string, pods ...string) {
	s.mu.Lock()
	defer s.mu.Unlock()
	for _, p := range pods {
		delete(s.pools[pk], p)
	}
}

// PodsOf 返回某个沙箱名下的 Pod（按名字排序）。
func (s *allocStore) PodsOf(pk, sandbox string) []string {
	s.mu.Lock()
	defer s.mu.Unlock()
	var out []string
	for p, sb := range s.pools[pk] {
		if sb == sandbox {
			out = append(out, p)
		}
	}
	sort.Strings(out)
	return out
}

// Clear 丢掉一个池的全部记录。
func (s *allocStore) Clear(pk string) {
	s.mu.Lock()
	defer s.mu.Unlock()
	delete(s.pools, pk)
}

// Replace 整体替换（recover 用）。
func (s *allocStore) Replace(all map[string]map[string]string) {
	s.mu.Lock()
	defer s.mu.Unlock()
	s.pools = all
}

// ---- 按名字记账的期望值 ----

// nameExpectations 是池控制器的期望值，按 **Pod 名字** 记账。
//
// O.14 的 Expectations 只记次数："我发起了 2 次创建，等 2 个 Add 事件"。BatchSandbox 控制器够用，
// 因为它的 Pod 只有一个来源。池不一样：同一条 Pod 事件流里，有三种原因会删除 Pod——缩容、滚动更新、
// 沙箱用完后回收——次数记账会让它们串味：回收的 Pod 进入终止，被误当成缩容的那一次删除，期望值提前清零，
// 控制器在缓存还没追上的时候又做了一次决定。按名字记，每一项只能被它自己抵消。
//
// 判断"是否已经看到"也不靠事件，而是直接查缓存：创建的 Pod 出现在缓存里了吗？删除的 Pod 消失或进入终止了吗？
// 事件丢了、顺序乱了都不影响。
type nameExpectations struct {
	mu    sync.Mutex
	items map[string]*nameExp
	ttl   time.Duration
	clock workqueue.Clock
}

type nameExp struct {
	creates map[string]time.Time
	deletes map[string]time.Time
}

// unknownCreatePrefix 标记"创建请求的结果不明"：连接断了，不知道服务端有没有建出 Pod，更不知道它叫什么
// （名字是服务端用 generateName 生成的）。没法等一个具体的名字，只能保守地等一小会儿再做决定。
const unknownCreatePrefix = "?"

// unknownCreateGrace 是不明创建的等待时间：足够让 watch 把那个 Pod 送到缓存里。
const unknownCreateGrace = 5 * time.Second

func newNameExpectations(clk workqueue.Clock, ttl time.Duration) *nameExpectations {
	return &nameExpectations{items: map[string]*nameExp{}, ttl: ttl, clock: clk}
}

func (e *nameExpectations) get(key string) *nameExp {
	x := e.items[key]
	if x == nil {
		x = &nameExp{creates: map[string]time.Time{}, deletes: map[string]time.Time{}}
		e.items[key] = x
	}
	return x
}

func (e *nameExpectations) ExpectCreate(key, name string) {
	e.mu.Lock()
	defer e.mu.Unlock()
	e.get(key).creates[name] = e.clock.Now()
}

func (e *nameExpectations) ExpectDelete(key, name string) {
	e.mu.Lock()
	defer e.mu.Unlock()
	e.get(key).deletes[name] = e.clock.Now()
}

// Satisfied 对照缓存里的 Pod（按名字索引）清理已经兑现的期望，报告是否全部兑现。
// 超过 ttl 的期望直接放弃：Pod 创建后立刻被别人删掉，我们永远等不到它。
func (e *nameExpectations) Satisfied(key string, pods map[string]*api.Object) bool {
	e.mu.Lock()
	defer e.mu.Unlock()
	x := e.items[key]
	if x == nil {
		return true
	}
	now := e.clock.Now()
	for name, at := range x.creates {
		ttl := e.ttl
		if len(name) > 0 && name[:1] == unknownCreatePrefix {
			ttl = unknownCreateGrace
		} else if _, seen := pods[name]; seen {
			delete(x.creates, name)
			continue
		}
		if now.Sub(at) > ttl {
			delete(x.creates, name)
		}
	}
	for name, at := range x.deletes {
		if p := pods[name]; p == nil || p.Metadata.DeletionTimestamp != nil || now.Sub(at) > e.ttl {
			delete(x.deletes, name)
		}
	}
	if len(x.creates) == 0 && len(x.deletes) == 0 {
		delete(e.items, key)
		return true
	}
	return false
}

// HasDelete 报告这个 Pod 的删除是不是已经发出、还在等缓存看到——避免每次调谐都重发一遍。
func (e *nameExpectations) HasDelete(key, name string) bool {
	e.mu.Lock()
	defer e.mu.Unlock()
	if x := e.items[key]; x != nil {
		_, ok := x.deletes[name]
		return ok
	}
	return false
}

func (e *nameExpectations) Forget(key string) {
	e.mu.Lock()
	delete(e.items, key)
	e.mu.Unlock()
}

// Pending 返回尚未兑现的项数（测试用）。
func (e *nameExpectations) Pending(key string) int {
	e.mu.Lock()
	defer e.mu.Unlock()
	if x := e.items[key]; x != nil {
		return len(x.creates) + len(x.deletes)
	}
	return 0
}
```

**新建 `kube/batchsandbox/alloc_test.go`**

```go
package batchsandbox

import (
	"fmt"
	"math/rand"
	"reflect"
	"testing"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/workqueue"
)

func TestPackedScheduleFillsInOrder(t *testing.T) {
	got, unmet := packedSchedule([]string{"p1", "p2", "p3", "p4"}, []sandboxRequest{{"a", 2}, {"b", 1}, {"c", 3}})
	want := []allocation{{"a", []string{"p1", "p2"}}, {"b", []string{"p3"}}, {"c", []string{"p4"}}}
	if !reflect.DeepEqual(got, want) {
		t.Fatalf("得到 %v，期望 %v", got, want)
	}
	if unmet != 2 {
		t.Fatalf("缺口应该是 2，得到 %d", unmet)
	}
}

func TestPackedScheduleFirstComeFirstServed(t *testing.T) {
	// 池里只有 1 个：排在前面的 a 拿走，b 一个都没有。不能因为 b 要得少就让它插队。
	got, unmet := packedSchedule([]string{"p1"}, []sandboxRequest{{"a", 3}, {"b", 1}})
	if !reflect.DeepEqual(got, []allocation{{"a", []string{"p1"}}}) || unmet != 3 {
		t.Fatalf("先来的先得: %v unmet=%d", got, unmet)
	}
}

func TestPackedScheduleIgnoresSatisfiedAndEmpty(t *testing.T) {
	got, unmet := packedSchedule(nil, []sandboxRequest{{"a", 0}, {"b", -1}})
	if len(got) != 0 || unmet != 0 {
		t.Fatalf("没有需求就没有分配: %v %d", got, unmet)
	}
	got, unmet = packedSchedule([]string{"p1"}, []sandboxRequest{{"a", 2}})
	if unmet != 1 || len(got) != 1 {
		t.Fatalf("部分满足: %v %d", got, unmet)
	}
}

// 性质：不管输入怎样，每个 Pod 最多分出去一次；分出去的加缺口恰好等于总需求；没有任何沙箱拿到超过它需要的。
func TestPackedScheduleProperties(t *testing.T) {
	rng := rand.New(rand.NewSource(7))
	for iter := 0; iter < 500; iter++ {
		var avail []string
		for i := rng.Intn(8); i > 0; i-- {
			avail = append(avail, fmt.Sprintf("p%d", len(avail)))
		}
		var reqs []sandboxRequest
		need := 0
		for i := rng.Intn(6); i > 0; i-- {
			n := rng.Intn(5)
			reqs = append(reqs, sandboxRequest{fmt.Sprintf("s%d", len(reqs)), n})
			need += n
		}
		got, unmet := packedSchedule(avail, reqs)
		seen := map[string]bool{}
		given := 0
		for _, a := range got {
			want := 0
			for _, r := range reqs {
				if r.Name == a.Sandbox {
					want = r.Supplement
				}
			}
			if len(a.Pods) > want {
				t.Fatalf("%v: %s 拿到 %d 个，只要 %d 个", reqs, a.Sandbox, len(a.Pods), want)
			}
			for _, p := range a.Pods {
				if seen[p] {
					t.Fatalf("%s 被分了两次", p)
				}
				seen[p] = true
				given++
			}
		}
		if given+unmet != need {
			t.Fatalf("账不平: 分出 %d + 缺口 %d != 需求 %d", given, unmet, need)
		}
		if given != min(need, len(avail)) {
			t.Fatalf("有空闲的 Pod 却没分出去: 分出 %d, 需求 %d, 空闲 %d", given, need, len(avail))
		}
	}
}

func TestAllocStore(t *testing.T) {
	s := newAllocStore()
	s.Add("ns/p", "a", []string{"p1", "p2"})
	s.Add("ns/p", "b", []string{"p3"})
	s.Add("ns/q", "a", []string{"p1"}) // 另一个池里同名的 Pod 互不相干
	if got := s.PodsOf("ns/p", "a"); !reflect.DeepEqual(got, []string{"p1", "p2"}) {
		t.Fatalf("PodsOf: %v", got)
	}
	snap := s.Snapshot("ns/p")
	snap["p9"] = "zzz" // 改副本不能影响原表
	if len(s.Snapshot("ns/p")) != 3 {
		t.Fatal("Snapshot 必须是副本")
	}
	s.Set("ns/p", "a", []string{"p2", "p4"})
	if got := s.PodsOf("ns/p", "a"); !reflect.DeepEqual(got, []string{"p2", "p4"}) {
		t.Fatalf("Set 应该替换而不是追加: %v", got)
	}
	if got := s.PodsOf("ns/p", "b"); !reflect.DeepEqual(got, []string{"p3"}) {
		t.Fatalf("Set 不能碰别的沙箱: %v", got)
	}
	s.Release("ns/p", "p2", "nope")
	if got := s.PodsOf("ns/p", "a"); !reflect.DeepEqual(got, []string{"p4"}) {
		t.Fatalf("Release: %v", got)
	}
	s.Clear("ns/p")
	if len(s.Snapshot("ns/p")) != 0 || len(s.Snapshot("ns/q")) != 1 {
		t.Fatal("Clear 只清一个池")
	}
}

func podsByName(names ...string) map[string]*api.Object {
	m := map[string]*api.Object{}
	for _, n := range names {
		m[n] = &api.Object{Metadata: api.ObjectMeta{Name: n}}
	}
	return m
}

func TestNameExpectations(t *testing.T) {
	clk := workqueue.NewFakeClock(time.Now())
	e := newNameExpectations(clk, time.Minute)
	e.ExpectCreate("k", "a")
	e.ExpectDelete("k", "b")
	if e.Satisfied("k", podsByName("b")) {
		t.Fatal("a 还没出现，b 还没走")
	}
	pods := podsByName("a", "b")
	if e.Satisfied("k", pods) {
		t.Fatal("a 出现了，但 b 还在")
	}
	pods["b"].Metadata.DeletionTimestamp = ptrTime(time.Now())
	if !e.Satisfied("k", pods) {
		t.Fatal("b 进入终止就算兑现（优雅删除要很久才真正消失）")
	}
	if e.Pending("k") != 0 {
		t.Fatal("兑现后应该清空")
	}
}

func ptrTime(t time.Time) *time.Time { return &t }

func TestNameExpectationsDoNotCrossTalk(t *testing.T) {
	// 次数记账的问题：别的 Pod 的删除，会冒充我在等的那一次。按名字就不会。
	e := newNameExpectations(workqueue.RealClock(), time.Minute)
	e.ExpectDelete("k", "mine")
	pods := podsByName("mine", "other")
	pods["other"].Metadata.DeletionTimestamp = ptrTime(time.Now())
	if e.Satisfied("k", pods) {
		t.Fatal("other 终止了，mine 还没有；不能算兑现")
	}
}

func TestNameExpectationsTTL(t *testing.T) {
	clk := workqueue.NewFakeClock(time.Now())
	e := newNameExpectations(clk, time.Minute)
	e.ExpectCreate("k", "ghost") // 建出来就被别人删了，永远不会出现
	if e.Satisfied("k", nil) {
		t.Fatal("刚记下就应该在等")
	}
	clk.Advance(61 * time.Second)
	if !e.Satisfied("k", nil) {
		t.Fatal("超过 ttl 必须放弃，否则池永远卡住")
	}
}

func TestUnknownCreateWaitsABriefGraceAndNoLonger(t *testing.T) {
	clk := workqueue.NewFakeClock(time.Now())
	e := newNameExpectations(clk, 5*time.Minute)
	e.ExpectCreate("k", unknownCreatePrefix+"1")
	if e.Satisfied("k", podsByName("whatever")) {
		t.Fatal("不明创建不能被任何 Pod 的出现抵消（我们不知道它叫什么）")
	}
	clk.Advance(unknownCreateGrace + time.Second)
	if !e.Satisfied("k", nil) {
		t.Fatal("宽限期一过就放行，不能等满 5 分钟")
	}
}

func TestNameExpectationsAreIndependentPerKey(t *testing.T) {
	e := newNameExpectations(workqueue.RealClock(), time.Minute)
	e.ExpectCreate("k1", "a")
	if !e.Satisfied("k2", nil) {
		t.Fatal("k2 没有期望")
	}
	e.Forget("k1")
	if !e.Satisfied("k1", nil) {
		t.Fatal("Forget 之后不再等")
	}
}
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/batchsandbox/ 2>&1 | head -5; echo '(控制器还没写，vet 报未定义是预期的)'
```

你应该看到（节选，时间/数字会略有出入）：

```
(控制器还没写，vet 报未定义是预期的)
```

## 第 3 步：Pool 控制器

`Reconcile` 同样是一条闸门链：

1. 池不存在/正在删除 → `poolGone`：放行所有因它而等待的沙箱（摘掉 finalizer）。**不信缓存说"没有"**，要用 API 实时查一次确认——缓存里暂时找不到池，不能让几百个沙箱的 finalizer 被一次性摘掉；
2. **`ensureRecovered`**（只做一次）：重启后分配表是空的，从所有 `poolRef` 指向这个池的 BatchSandbox 的 `alloc-status` 注解重建。任何一个注解读不懂，就**拒绝启动**并报错——带着残缺的分配表开始分配，等于把已经领走的 Pod 再分一遍；
3. **`resync`**：处理上一轮标脏的沙箱。上一轮提交结果不明，这次直接 GET 实时对象，以 API 里的注解为准重写内存表，然后清掉脏标记；
4. **`release` 回收**：遍历分配表，凡是"沙箱已删除/正在删除/根本不存在"的，删它的 Pod（带 UID 前提），记删除期望，等缓存看到 Pod 终止才释放表项，最后摘沙箱的 finalizer。缓存里找不到沙箱时同样**问 API 一次**再下结论；
5. **`allocate`**：算出每个沙箱的缺口，`packedSchedule` 分配，对每个分配 `commit`；
6. **`scale`**：扩缩容 + 滚动更新（见下）；
7. **`writeStatus`**：写池状态，同样有 resourceVersion 闸门，且无变化不写。

### commit：两步提交

```go
r.store.Add(pk, name, pods)        // ① 先在内存里占住
if err := r.persist(...); err != nil { // ② 挂 finalizer，写注解
    r.markDirty(pk, name)          //   失败：不回滚！标脏，下次用 API 里的真实情况对齐
    return err
}
```

为什么失败不回滚：Update/Patch 报错不等于没写成功。超时、连接断了，服务端可能已经落盘。如果这里回滚内存，Pod 重新变成"空闲"，被分给另一个沙箱，而第一个沙箱的注解其实已经写上了——同一个 Pod 两个主人。保守做法是：内存里**保持占住**，下一轮用实时 GET 的注解做裁决——注解里有就认，没有才释放。代价是 Pod 多占一个调谐周期，完全可以接受。

`persist` 里 finalizer 一定先于注解：注解写上了而 finalizer 没有，沙箱在此之间被删除，Pod 就没人回收了。finalizer 的 Update 遇到 409 冲突要重试（最多 5 次，每次重新 GET）——压测里发现的：并发的状态汇总也在改同一个沙箱，不重试会让大量分配白白失败。注解用 merge patch，值是"已有 ∪ 新增"。

### scale：期望总数怎么算

```
空闲就绪 readyIdle  →  缓冲目标 = clamp(readyIdle, bufferMin, bufferMax)
desired = max(已分配存活 + 缺口 unmet + 缓冲目标, poolMin)
可建上限 room = poolMax − 池拥有的全部 Pod（含正在终止的）
```

- **终止中的 Pod 也占 PoolMax**：它还在吃节点资源，不算进去就会在回收风暴里短暂超出上限；
- **maxUnavailable 同时限制创建和缩容/滚动更新**：同一时刻没就绪的池 Pod 不超过它；
- **缩容先删没就绪的**，其次才是就绪的，且一次不超过 maxUnavailable——别把刚好能领的 Pod 删了；
- **滚动更新**只换**空闲且旧 revision** 的 Pod，已领走的一个不碰（那是用户正在用的沙箱）；
- 所有创建/删除都先记名字期望值，创建结果不明（`StatusError` 之外的错误，如超时）记一个占位。

**新建 `kube/batchsandbox/pool.go`**

```go
package batchsandbox

import (
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"slices"
	"sort"
	"sync"
	"sync/atomic"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/client"
	"example.com/miniosb/kube/controller"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/kube/informer"
	"example.com/miniosb/kube/workqueue"
)

const (
	// IndexPoolRef 是 BatchSandbox 上按 "命名空间/池名" 建的索引：池控制器靠它找到所有向自己要 Pod 的沙箱。
	IndexPoolRef = "poolRef"
	// IndexAllocatedPod 是 BatchSandbox 上按 "命名空间/Pod 名" 建的索引（取自 alloc-status 注解）：
	// 池里的 Pod 状态变了，沙箱控制器靠它反查"这个 Pod 现在归谁"。
	IndexAllocatedPod = "allocatedPod"

	poolExpectTTL = 5 * time.Minute
)

// PoolOptions 配置池控制器。
type PoolOptions struct {
	Clock   workqueue.Clock
	Workers int // 并发调谐数（不同的池可以并行，同一个池永远串行），默认 2
}

// PoolStats 是发送方计数器。
type PoolStats struct {
	Creates        int64 // 池 Pod 创建请求
	Deletes        int64 // 池 Pod 删除请求（缩容、滚动更新）
	Recycled       int64 // 回收：沙箱用完后，对它名下 Pod 发出的删除请求
	Allocated      int64 // 分出去的 Pod 数
	Commits        int64 // 提交次数（每次包含：挂 finalizer、写注解）
	CommitFailures int64
	StatusWrites   int64
	Recoveries     int64
}

// PoolReconciler 是池控制器：保持池里有足够的、就绪的空闲 Pod，并把它们分给向池要 Pod 的 BatchSandbox。
type PoolReconciler struct {
	c     *client.Client
	pools *informer.Informer
	bs    *informer.Informer
	pods  *informer.Informer
	exp   *nameExpectations
	rvExp *rvExpectations
	clock workqueue.Clock
	store *allocStore

	recMu     sync.Mutex
	recovered bool

	dirtyMu sync.Mutex
	dirty   map[string]map[string]bool // 池 key → 沙箱名：内存里的分配和注解可能不一致，下次调谐先对齐

	creates, deletes, recycled, allocated, commits, commitFailures, statusWrites, recoveries atomic.Int64
	unknown                                                                                  atomic.Int64
}

// SetupPool 创建池控制器并注册到 Manager。
func SetupPool(m *controller.Manager, opt PoolOptions) (*PoolReconciler, *controller.Controller, error) {
	if opt.Clock == nil {
		opt.Clock = workqueue.RealClock()
	}
	if opt.Workers == 0 {
		opt.Workers = 2
	}
	r := &PoolReconciler{
		c: m.Client(), pools: m.Informer("pools"), bs: m.Informer("batchsandboxes"), pods: m.Informer("pods"),
		exp: newNameExpectations(opt.Clock, poolExpectTTL), rvExp: newRVExpectations(opt.Clock), clock: opt.Clock,
		store: newAllocStore(), dirty: map[string]map[string]bool{},
	}
	r.pods.AddIndexer(IndexControllerUID, informer.ControllerUIDIndex)
	if err := r.bs.AddIndexer(IndexPoolRef, poolRefIndex); err != nil {
		return nil, nil, err
	}
	ctl, err := controller.NewBuilder(m, "pool").
		For("pools", core.PoolKind).Owns("pods").
		Watches("batchsandboxes", func(o *api.Object) []controller.Request {
			if ref := poolRefOf(o); ref != "" {
				return []controller.Request{{Namespace: o.Metadata.Namespace, Name: ref}}
			}
			return nil
		}).
		Workers(opt.Workers).Clock(opt.Clock).Complete(r)
	if err != nil {
		return nil, nil, err
	}
	return r, ctl, nil
}

func poolRefOf(o *api.Object) string {
	var s struct {
		PoolRef string `json:"poolRef"`
	}
	if json.Unmarshal(o.Spec, &s) != nil {
		return ""
	}
	return s.PoolRef
}

func poolRefIndex(o *api.Object) []string {
	if ref := poolRefOf(o); ref != "" {
		return []string{o.Metadata.Namespace + "/" + ref}
	}
	return nil
}

// Stats 返回计数器快照。
func (r *PoolReconciler) Stats() PoolStats {
	return PoolStats{
		Creates: r.creates.Load(), Deletes: r.deletes.Load(), Recycled: r.recycled.Load(), Allocated: r.allocated.Load(),
		Commits: r.commits.Load(), CommitFailures: r.commitFailures.Load(), StatusWrites: r.statusWrites.Load(),
		Recoveries: r.recoveries.Load(),
	}
}

// podReady：没有在终止、正在运行、并且就绪探针通过。
func podReady(p *api.Object) bool {
	if p.Metadata.DeletionTimestamp != nil {
		return false
	}
	st := podStatus(p)
	return st.Phase == core.PhaseRunning && st.Ready()
}

// ---- 恢复 ----

// ensureRecovered 在第一次调谐之前，从所有 BatchSandbox 的 alloc-status 注解重建内存分配表。
//
// 为什么用实时 List 而不是缓存：缓存已经同步完成（控制器是在 informer 同步之后才开始调谐的），但"几乎一定对"不够——
// 少了一条记录，那个沙箱手上的 Pod 就会被当成空闲，再分给别人，两个沙箱共用一个 Pod。
// 失败就返回错误让队列重试，绝不用一张不完整的表开始分配。
func (r *PoolReconciler) ensureRecovered(ctx context.Context) error {
	r.recMu.Lock()
	defer r.recMu.Unlock()
	if r.recovered {
		return nil
	}
	l, err := r.c.Resource("batchsandboxes").List(ctx, "", "")
	if err != nil {
		return fmt.Errorf("recover allocations: %w", err)
	}
	all := map[string]map[string]string{}
	for _, o := range l.Items {
		ref := poolRefOf(o)
		if ref == "" {
			continue
		}
		a, err := core.ParseAllocStatus(o)
		if err != nil {
			return err
		}
		pk := o.Metadata.Namespace + "/" + ref
		if all[pk] == nil {
			all[pk] = map[string]string{}
		}
		for _, p := range a.Pods {
			all[pk][p] = o.Metadata.Name
		}
	}
	r.store.Replace(all)
	r.recovered = true
	r.recoveries.Add(1)
	return nil
}

func (r *PoolReconciler) markDirty(pk, sbx string) {
	r.dirtyMu.Lock()
	defer r.dirtyMu.Unlock()
	if r.dirty[pk] == nil {
		r.dirty[pk] = map[string]bool{}
	}
	r.dirty[pk][sbx] = true
}

func (r *PoolReconciler) dirtyOf(pk string) []string {
	r.dirtyMu.Lock()
	defer r.dirtyMu.Unlock()
	var out []string
	for s := range r.dirty[pk] {
		out = append(out, s)
	}
	sort.Strings(out)
	return out
}

func (r *PoolReconciler) clearDirty(pk, sbx string) {
	r.dirtyMu.Lock()
	defer r.dirtyMu.Unlock()
	delete(r.dirty[pk], sbx)
}

// ---- 调谐 ----

// Reconcile 把一个池向期望状态推进一步：对齐 → 回收 → 分配 → 扩缩容/滚动更新 → 状态。
func (r *PoolReconciler) Reconcile(ctx context.Context, req controller.Request) (controller.Result, error) {
	key := req.String()
	po, ok := r.pools.Get(req.Namespace, req.Name)
	if !ok || po.Metadata.DeletionTimestamp != nil {
		return r.poolGone(ctx, req)
	}
	pool, err := core.PoolFromObject(po)
	if err != nil {
		return controller.Result{}, err
	}
	if err := r.ensureRecovered(ctx); err != nil {
		return controller.Result{}, err
	}

	// 这个池拥有的 Pod（含正在终止的），和向它要 Pod 的沙箱。
	owned, err := r.pods.ByIndex(IndexControllerUID, po.Metadata.UID)
	if err != nil {
		return controller.Result{}, err
	}
	byName := map[string]*api.Object{}
	var live []*api.Object // 没在终止的
	for _, p := range owned {
		if p.Metadata.Namespace != po.Metadata.Namespace {
			continue
		}
		byName[p.Metadata.Name] = p
		if p.Metadata.DeletionTimestamp == nil {
			live = append(live, p)
		}
	}
	sbxList, err := r.bs.ByIndex(IndexPoolRef, key)
	if err != nil {
		return controller.Result{}, err
	}
	sandboxes := map[string]*api.Object{}
	for _, s := range sbxList {
		sandboxes[s.Metadata.Name] = s
	}

	var errs []error
	// 1. 对齐上次没弄清楚的沙箱
	if err := r.resync(ctx, key, po.Metadata.Namespace); err != nil {
		errs = append(errs, err)
	}
	// 2. 回收：用完的沙箱名下的 Pod 删掉，不复用
	if err := r.release(ctx, key, po.Metadata.Namespace, sandboxes, byName); err != nil {
		errs = append(errs, err)
	}
	// 3. 分配
	unmet, err := r.allocate(ctx, key, pool, po, sandboxes, live)
	if err != nil {
		errs = append(errs, err)
	}
	// 4. 扩缩容与滚动更新
	if r.exp.Satisfied(key, byName) {
		if err := r.scale(ctx, key, po, pool, owned, live, unmet); err != nil {
			errs = append(errs, err)
		}
	}
	// 5. 状态
	if err := r.writeStatus(ctx, key, po, pool, owned, live); err != nil {
		errs = append(errs, err)
	}
	return controller.Result{}, errors.Join(errs...)
}

// poolGone 处理池不存在（或正在被删除）：丢掉内存里的状态；已经在被删除的沙箱不用再等池了。
// 池的 Pod 由垃圾回收随池一起清理——它们都以池为 owner。
func (r *PoolReconciler) poolGone(ctx context.Context, req controller.Request) (controller.Result, error) {
	key := req.String()
	// 缓存里没有，不等于 API 里没有：池可能刚创建、缓存还没看到。清掉分配表会让所有沙箱的 Pod 看起来是空闲的。
	if live, err := r.c.Resource("pools").Get(ctx, req.Namespace, req.Name); err == nil && live.Metadata.DeletionTimestamp == nil {
		return controller.Result{RequeueAfter: staleRetry}, nil
	} else if err != nil && !api.IsNotFound(err) {
		return controller.Result{}, err
	}
	r.store.Clear(key)
	r.exp.Forget(key)
	r.rvExp.forget(key)
	var errs []error
	sbxs, _ := r.bs.ByIndex(IndexPoolRef, key)
	for _, s := range sbxs {
		if s.Metadata.DeletionTimestamp != nil && slices.Contains(s.Metadata.Finalizers, core.FinalizerPoolAllocation) {
			if err := r.dropFinalizer(ctx, s); err != nil {
				errs = append(errs, err)
			}
		}
	}
	return controller.Result{}, errors.Join(errs...)
}

// resync 对齐"不确定"的沙箱：以 API 里的注解为准，覆盖内存里的记录。
func (r *PoolReconciler) resync(ctx context.Context, pk, ns string) error {
	var errs []error
	for _, name := range r.dirtyOf(pk) {
		live, err := r.c.Resource("batchsandboxes").Get(ctx, ns, name)
		if api.IsNotFound(err) {
			r.clearDirty(pk, name) // 沙箱没了；内存里留着的记录会被当作孤儿回收
			continue
		}
		if err != nil {
			errs = append(errs, err)
			continue
		}
		a, err := core.ParseAllocStatus(live)
		if err != nil {
			errs = append(errs, err)
			continue
		}
		r.store.Set(pk, name, a.Pods)
		r.clearDirty(pk, name)
	}
	return errors.Join(errs...)
}

// release 回收已经结束的沙箱名下的 Pod，并在它们真正消失之后放行沙箱的删除。
//
// 池里领出去的 Pod 被沙箱用过了——里面可能有用户的数据、进程、改过的文件。**绝不复用**：直接删除，
// 池自己会补一个干净的新 Pod。这就是 recycleStrategy=Delete；原项目还有 Restart（重启容器后复用），这里没做。
//
// 两道门槛，意义不同：
//  1. 内存分配表只有在缓存里**看到** Pod 进入终止（或消失）之后才释放。过早释放的话，缓存里的旧快照还显示这个 Pod
//     空闲且就绪，下一次分配会把一个正在被删的 Pod 又分给别人。
//  2. 沙箱的 finalizer 要等 Pod **真的消失**才摘：沙箱消失意味着"这些资源已经还回去了"。
func (r *PoolReconciler) release(ctx context.Context, pk, ns string, sandboxes, byName map[string]*api.Object) error {
	var errs []error
	grouped := map[string][]string{}
	for pod, sbx := range r.store.Snapshot(pk) {
		grouped[sbx] = append(grouped[sbx], pod)
	}
	names := make([]string, 0, len(grouped))
	for n := range grouped {
		names = append(names, n)
	}
	sort.Strings(names)
	for _, sbx := range names {
		so := sandboxes[sbx]
		ending := false
		switch {
		case so == nil:
			// 缓存里没有这个沙箱。可能是真的被（强制）删除了，也可能是缓存不全——问一下 API。
			_, err := r.c.Resource("batchsandboxes").Get(ctx, ns, sbx)
			switch {
			case err == nil:
			case api.IsNotFound(err):
				ending = true
			default:
				errs = append(errs, err)
			}
		case so.Metadata.DeletionTimestamp != nil:
			ending = true
		}
		if !ending {
			continue
		}
		pods := grouped[sbx]
		sort.Strings(pods)
		for _, name := range pods {
			p := byName[name]
			if p == nil || p.Metadata.DeletionTimestamp != nil {
				r.store.Release(pk, name)
				continue
			}
			if r.exp.HasDelete(pk, name) {
				continue // 删除已经发出去了，在等缓存看到。每次调谐都重发一遍只会白白增加 API 的压力
			}
			r.recycled.Add(1)
			err := r.c.Resource("pods").DeleteWithUID(ctx, p.Metadata.Namespace, p.Metadata.Name, p.Metadata.UID)
			switch {
			case err == nil:
				r.exp.ExpectDelete(pk, name)
			case gone(err):
				// 下一次调谐会从缓存里看到它消失
			default:
				errs = append(errs, err)
			}
		}
	}
	// 放行：正在被删除，并且记录里的 Pod 都真的消失了（缓存里连终止中的都不剩）。
	for _, so := range sandboxes {
		if so.Metadata.DeletionTimestamp == nil || !slices.Contains(so.Metadata.Finalizers, core.FinalizerPoolAllocation) {
			continue
		}
		a, err := core.ParseAllocStatus(so)
		if err != nil {
			errs = append(errs, err)
			continue
		}
		if slices.ContainsFunc(a.Pods, func(p string) bool { return byName[p] != nil }) {
			continue // 还有 Pod 没消失；它的删除事件会唤醒我们
		}
		if err := r.dropFinalizer(ctx, so); err != nil {
			errs = append(errs, err)
		}
	}
	return errors.Join(errs...)
}

func (r *PoolReconciler) dropFinalizer(ctx context.Context, so *api.Object) error {
	res := r.c.Resource("batchsandboxes")
	live, err := res.Get(ctx, so.Metadata.Namespace, so.Metadata.Name) // 读最新版本再改：缓存里的版本号多半已经旧了
	if err != nil {
		return controller.IgnoreNotFound(err)
	}
	live.Metadata.Finalizers = slices.DeleteFunc(slices.Clone(live.Metadata.Finalizers), func(f string) bool { return f == core.FinalizerPoolAllocation })
	_, err = res.Update(ctx, live)
	return controller.IgnoreNotFound(err)
}

// allocate 把空闲且就绪的 Pod 分给还缺 Pod 的沙箱，返回还没满足的缺口。
func (r *PoolReconciler) allocate(ctx context.Context, pk string, pool *core.Pool, po *api.Object, sandboxes map[string]*api.Object, live []*api.Object) (int, error) {
	dirty := map[string]bool{}
	for _, n := range r.dirtyOf(pk) {
		dirty[n] = true
	}
	snap := r.store.Snapshot(pk)
	rev := core.PoolRevision(pool.Spec.Template)

	// 候选：没在终止、就绪、没被分走。新 revision 的优先——旧的反正要被换掉。
	var cands []*api.Object
	for _, p := range live {
		if _, taken := snap[p.Metadata.Name]; !taken && podReady(p) {
			cands = append(cands, p)
		}
	}
	sort.Slice(cands, func(i, j int) bool {
		ci, cj := cands[i].Metadata.Labels[core.LabelPoolRevision] == rev, cands[j].Metadata.Labels[core.LabelPoolRevision] == rev
		if ci != cj {
			return ci
		}
		return cands[i].Metadata.Name < cands[j].Metadata.Name
	})
	avail := make([]string, len(cands))
	for i, p := range cands {
		avail[i] = p.Metadata.Name
	}

	// 请求：先来的先得。
	var alive []*api.Object
	for _, so := range sandboxes {
		if so.Metadata.DeletionTimestamp == nil && !dirty[so.Metadata.Name] {
			alive = append(alive, so)
		}
	}
	sort.Slice(alive, func(i, j int) bool {
		ti, tj := created(alive[i]), created(alive[j])
		if !ti.Equal(tj) {
			return ti.Before(tj)
		}
		return alive[i].Metadata.Name < alive[j].Metadata.Name
	})
	have := map[string]int{}
	for _, sbx := range snap {
		have[sbx]++
	}
	var reqs []sandboxRequest
	for _, so := range alive {
		b, err := core.BatchSandboxFromObject(so)
		if err != nil {
			continue
		}
		want := b.Spec.Desired()
		if want > pool.Spec.Capacity.PoolMax {
			// 永远满足不了：就算池涨到 PoolMax，也凑不够。如果让它参与分配，它会把拿到的 Pod 攥在手里一直等，
			// 排在它后面的所有沙箱都被饿死。让它留在 Pending。
			continue
		}
		reqs = append(reqs, sandboxRequest{Name: so.Metadata.Name, Supplement: want - have[so.Metadata.Name]})
	}
	plan, unmet := packedSchedule(avail, reqs)

	var errs []error
	for _, a := range plan {
		if err := r.commit(ctx, pk, sandboxes[a.Sandbox], a.Pods); err != nil {
			errs = append(errs, err)
		}
	}
	return unmet, errors.Join(errs...)
}

func created(o *api.Object) time.Time {
	if o.Metadata.CreationTimestamp == nil {
		return time.Time{}
	}
	return *o.Metadata.CreationTimestamp
}

// commit 把 pods 分给 so，分三步，顺序不能换：
//
//  1. 内存分配表。同步、不会失败；之后任何一次调谐都不会把这些 Pod 再分给别人。
//  2. 给沙箱挂上 finalizer。先挂 finalizer、再写记录：反过来的话，两步之间沙箱被删除就直接消失了，
//     领走的 Pod 没有任何人负责回收。
//  3. 把完整的分配列表写进 alloc-status 注解——**这一步才是交接**：沙箱控制器靠它暴露 endpoints，服务端靠它连接。
//
// 任何一步出错，我们都不知道注解到底有没有写进去（请求可能已经生效，只是响应丢了）。
// 原项目的做法是"回滚内存"：假设没写成功。假设错了，内存说这些 Pod 空闲，注解说它们属于沙箱 A，
// 下一次就可能分给沙箱 B——两个沙箱共用一个 Pod。这里的做法是标记"不确定"，下一次调谐以 API 里的注解为准对齐。
func (r *PoolReconciler) commit(ctx context.Context, pk string, so *api.Object, pods []string) error {
	name := so.Metadata.Name
	r.store.Add(pk, name, pods)
	r.commits.Add(1)
	if err := r.persist(ctx, pk, so, pods); err != nil {
		r.commitFailures.Add(1)
		r.markDirty(pk, name) // 下一次调谐先对齐，再决定要不要分配
		return err
	}
	r.allocated.Add(int64(len(pods)))
	return nil
}

func (r *PoolReconciler) persist(ctx context.Context, pk string, so *api.Object, add []string) error {
	res := r.c.Resource("batchsandboxes")
	var live *api.Object
	var err error
	// 挂 finalizer 是带版本号的更新（finalizer 列表是一个整体，不能无条件覆盖别人加的）。
	// 沙箱控制器在同时写它的 status，版本号随时在变——冲突是常态，重读再试几次，不要把它当失败。
	for attempt := 0; ; attempt++ {
		if live, err = res.Get(ctx, so.Metadata.Namespace, so.Metadata.Name); err != nil {
			return err
		}
		if slices.Contains(live.Metadata.Finalizers, core.FinalizerPoolAllocation) {
			break
		}
		live.Metadata.Finalizers = append(slices.Clone(live.Metadata.Finalizers), core.FinalizerPoolAllocation)
		if live, err = res.Update(ctx, live); err == nil {
			break
		}
		if !api.IsConflict(err) || attempt >= 4 {
			return err
		}
	}
	cur, err := core.ParseAllocStatus(live)
	if err != nil {
		return err
	}
	pods := slices.Clone(cur.Pods)
	for _, p := range add {
		if !slices.Contains(pods, p) {
			pods = append(pods, p)
		}
	}
	raw, _ := json.Marshal(core.AllocStatus{Pods: pods, PoolRef: poolRefOf(live), Generation: live.Metadata.Generation})
	patch, _ := json.Marshal(map[string]any{"metadata": map[string]any{"annotations": map[string]string{core.AnnotationAllocStatus: string(raw)}}})
	_, err = res.Patch(ctx, so.Metadata.Namespace, so.Metadata.Name, "", patch)
	return err
}

// ---- 扩缩容与滚动更新 ----

// scale 决定要创建、删除多少池 Pod。
//
//	目标 = max(已分配 + 未满足的缺口 + 缓冲, PoolMin)
//
// 缓冲 = 空闲且就绪的 Pod 数，夹在 [BufferMin, BufferMax] 之间。夹的意思是：落在区间里就什么都不做，
// 不够才补，多了才缩——否则每分走一个 Pod 都要立刻补一个，池里的 Pod 数就会随着沙箱的进出上蹿下跳。
//
// 三道闸：PoolMax（硬上限，按总数算，包括正在终止的，它们还占着资源）；
// MaxUnavailable（同时没就绪的空闲 Pod 数，防止一次拉起几百个把节点压垮）；
// 期望值（上一轮的创建/删除缓存里还没看全，就不做新决定）。
func (r *PoolReconciler) scale(ctx context.Context, key string, po *api.Object, pool *core.Pool, owned, live []*api.Object, unmet int) error {
	snap := r.store.Snapshot(key)
	rev := core.PoolRevision(pool.Spec.Template)
	c := pool.Spec.Capacity

	var idle, stale []*api.Object
	allocatedLive, readyIdle, notReadyIdle := 0, 0, 0
	for _, p := range live {
		if _, ok := snap[p.Metadata.Name]; ok {
			allocatedLive++
			continue
		}
		idle = append(idle, p)
		if podReady(p) {
			readyIdle++
		} else {
			notReadyIdle++
		}
		if p.Metadata.Labels[core.LabelPoolRevision] != rev {
			stale = append(stale, p)
		}
	}
	desiredBuffer := min(max(readyIdle, c.BufferMin), c.BufferMax)
	desired := max(allocatedLive+unmet+desiredBuffer, c.PoolMin)
	maxUnavail := pool.Spec.ScaleMaxUnavailable(desired)

	// 滚动更新：空闲的旧 revision Pod 换掉。已分配的不碰——里面有人在用。
	// 先换没就绪的（它们本来就不能用），再换就绪的；每一轮最多让 maxUnavail 个 Pod 处于"没就绪"。
	sort.Slice(stale, func(i, j int) bool {
		ri, rj := podReady(stale[i]), podReady(stale[j])
		if ri != rj {
			return !ri
		}
		return stale[i].Metadata.Name < stale[j].Metadata.Name
	})
	var toDelete []*api.Object
	budget := max(maxUnavail-notReadyIdle, 0)
	for _, p := range stale {
		if !podReady(p) {
			toDelete = append(toDelete, p) // 没就绪的旧 Pod：删掉不算新增不可用，它本来就不可用
			continue
		}
		if budget > 0 {
			toDelete = append(toDelete, p)
			budget--
		}
	}
	have := len(live) - len(toDelete)

	// 缩容：目标比现有少，多出来的空闲 Pod 删掉。没就绪的先走，然后是最新的（刚建的，还没用过，也最没价值）。
	if scaleIn := have - desired; scaleIn > 0 {
		chosen := map[string]bool{}
		for _, p := range toDelete {
			chosen[p.Metadata.Name] = true
		}
		rest := slices.DeleteFunc(slices.Clone(idle), func(p *api.Object) bool { return chosen[p.Metadata.Name] })
		sort.Slice(rest, func(i, j int) bool {
			ri, rj := podReady(rest[i]), podReady(rest[j])
			if ri != rj {
				return !ri
			}
			if ti, tj := created(rest[i]), created(rest[j]); !ti.Equal(tj) {
				return ti.After(tj)
			}
			return rest[i].Metadata.Name > rest[j].Metadata.Name
		})
		rest = rest[:min(scaleIn, len(rest), maxUnavail)] // 一轮最多缩 maxUnavail 个
		toDelete = append(toDelete, rest...)
		have -= len(rest)
	}

	createCnt := 0
	if desired > have {
		// 总数上限按"拥有的全部 Pod"算：正在终止的还占着资源，不能因为它们不算数就多建。
		room := max(c.PoolMax-len(owned), 0)
		// 空闲却没就绪的 Pod（正在启动的）不能超过 maxUnavail。要被删掉的那些不算。
		starting := notReadyIdle
		for _, p := range toDelete {
			if !podReady(p) {
				starting--
			}
		}
		createCnt = max(0, min(desired-have, room, maxUnavail-starting))
	}

	var errs []error
	for i := 0; i < createCnt; i++ {
		pod, err := newPoolPod(po, pool, rev)
		if err == nil {
			r.creates.Add(1)
			var out *api.Object
			if out, err = r.c.Resource("pods").Create(ctx, pod); err == nil {
				r.exp.ExpectCreate(key, out.Metadata.Name)
				continue
			}
			var se *api.StatusError
			if !errors.As(err, &se) {
				// 连接断了：服务端可能已经建出来了。名字是它生成的，我们不知道，只能等一小会儿让 watch 把它送过来。
				r.exp.ExpectCreate(key, fmt.Sprintf("%s%d", unknownCreatePrefix, r.unknown.Add(1)))
			}
		}
		errs = append(errs, err)
		break
	}
	for _, p := range toDelete {
		r.deletes.Add(1)
		err := r.c.Resource("pods").DeleteWithUID(ctx, p.Metadata.Namespace, p.Metadata.Name, p.Metadata.UID)
		if err == nil {
			r.exp.ExpectDelete(key, p.Metadata.Name)
			continue
		}
		if !gone(err) {
			errs = append(errs, err)
			break
		}
	}
	return errors.Join(errs...)
}

// newPoolPod 用池的模板生成一个池 Pod。名字由服务端生成（generateName）：池的 Pod 之间没有身份，用不着序号。
func newPoolPod(po *api.Object, pool *core.Pool, rev string) (*api.Object, error) {
	t := pool.Spec.Template
	labels := map[string]string{}
	for k, v := range t.Labels {
		labels[k] = v
	}
	labels[core.LabelPoolName] = po.Metadata.Name
	labels[core.LabelPoolRevision] = rev
	ann := map[string]string{}
	for k, v := range t.Annotations {
		ann[k] = v
	}
	pod := &api.Object{Kind: "Pod", APIVersion: "v1", Metadata: api.ObjectMeta{
		GenerateName: po.Metadata.Name + "-", Namespace: po.Metadata.Namespace, Labels: labels, Annotations: ann,
		OwnerReferences: []api.OwnerReference{{
			APIVersion: core.PoolAPIVersion, Kind: core.PoolKind, Name: po.Metadata.Name, UID: po.Metadata.UID, Controller: true,
		}},
	}}
	if err := pod.SetSpec(t.Spec); err != nil {
		return nil, err
	}
	return pod, nil
}

// ---- 状态 ----

func (r *PoolReconciler) writeStatus(ctx context.Context, key string, po *api.Object, pool *core.Pool, owned, live []*api.Object) error {
	snap := r.store.Snapshot(key)
	rev := core.PoolRevision(pool.Spec.Template)
	st := core.PoolStatus{ObservedGeneration: po.Metadata.Generation, Revision: rev, Total: len(owned), Allocated: len(snap)}
	for _, p := range live {
		if p.Metadata.Labels[core.LabelPoolRevision] == rev {
			st.Updated++
		}
		if _, ok := snap[p.Metadata.Name]; !ok && podReady(p) {
			st.Available++
		}
	}
	cur, _ := json.Marshal(pool.Status)
	want, _ := json.Marshal(st)
	if string(cur) == string(want) {
		return nil
	}
	// 缓存还没追上我们上一次写的状态：拿它做"有没有变化"的比较没有意义，再写一次只是重复。
	if ok, waited := r.rvExp.satisfied(key, po); !ok && waited < staleTimeout {
		return nil
	}
	patch, _ := json.Marshal(map[string]any{"status": st})
	r.statusWrites.Add(1)
	out, err := r.c.Resource("pools").Patch(ctx, po.Metadata.Namespace, po.Metadata.Name, "status", patch)
	if err != nil {
		return controller.IgnoreNotFound(err)
	}
	r.rvExp.expect(key, out)
	return nil
}
```

## 第 4 步：沙箱这一侧——三处补丁

池化的沙箱没有自己的 Pod（Pod 的 owner 是池），所以 O.20 的控制器需要三处小改动，用 `@@ patch` 打上去。

1. **索引**：给 BatchSandbox informer 加一个 `IndexAllocatedPod`，按 `alloc-status` 里的 Pod 名反查。
2. **Pod 事件映射**：`Watches("pods", sandboxesOfPod)`——池里的 Pod 就绪了、拿到 IP 了、失败了，领走它的沙箱要重新汇总。O.20 里只有 `Owns("pods")`，对池化沙箱没有任何作用。
3. **`reconcilePooled`**：O.20 里 `poolRef != ""` 是"原样放过"，现在换成真的汇总：读注解里的 Pod，**从缓存找**，缓存里没有就**问 API 一次**；确实不在了 → `PodFailed`，**粘住**，**不补位**（理由同 O.20：沙箱是有状态的，悄悄换一个比报错更危险）。

**新建 `kube/batchsandbox/pooled.go`**

```go
package batchsandbox

import (
	"context"
	"fmt"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/controller"
	"example.com/miniosb/kube/core"
)

// allocatedPodIndex 把 BatchSandbox 按"alloc-status 里记着的 Pod"建索引。解析不了的记录不建索引——
// 报错是池控制器的事（它会让调谐失败，被人看到）；这里如果也 panic 或者刷屏，整个 informer 都会受影响。
func allocatedPodIndex(o *api.Object) []string {
	a, err := core.ParseAllocStatus(o)
	if err != nil {
		return nil
	}
	keys := make([]string, 0, len(a.Pods))
	for _, p := range a.Pods {
		keys = append(keys, o.Metadata.Namespace+"/"+p)
	}
	return keys
}

// sandboxesOfPod 是 Pod 事件到 BatchSandbox 的映射：池里的 Pod 变了（就绪了、IP 有了、失败了），
// 领走它的那个沙箱要重新汇总状态。
func (r *Reconciler) sandboxesOfPod(p *api.Object) []controller.Request {
	owners, err := r.bs.ByIndex(IndexAllocatedPod, p.Metadata.Namespace+"/"+p.Metadata.Name)
	if err != nil {
		return nil
	}
	reqs := make([]controller.Request, 0, len(owners))
	for _, o := range owners {
		reqs = append(reqs, controller.RequestFor(o))
	}
	return reqs
}

// reconcilePooled 汇总池化沙箱的状态。Pod 是池分配的，我们不创建也不删除，只读 alloc-status 注解里记着的那些。
//
// 和模板沙箱的区别在于"Pod 没了"的含义。模板沙箱里 Pod 没了就补一个（同序号，一模一样）；
// 池化沙箱不能：领走的 Pod 里有这个沙箱的状态，换一个新 Pod 等于悄悄把用户的沙箱换成了另一个。
// 所以 Pod 消失就是**失败**，而且是粘性的——和 Pod 自己失败一样。
func (r *Reconciler) reconcilePooled(ctx context.Context, o *api.Object, b *core.BatchSandbox, key string, result controller.Result) (controller.Result, error) {
	if satisfied, waited := r.rvExp.satisfied(key, o); !satisfied && waited < staleTimeout {
		result.RequeueAfter = minPositive(result.RequeueAfter, staleRetry)
		return result, nil
	}
	a, err := core.ParseAllocStatus(o)
	if err != nil {
		return result, err
	}
	failed := b.Status.Condition(core.BatchCondPodFailed)
	sticky := failed != nil && failed.Status == "True"

	pods := make([]*api.Object, 0, len(a.Pods))
	lost := ""
	for _, name := range a.Pods {
		p, ok := r.pods.Get(o.Metadata.Namespace, name)
		if !ok && !sticky {
			// 缓存里没有。池控制器和我们可能不在同一个进程，缓存可能还没追上——问一下 API，别把"还没看到"当成"没了"。
			live, err := r.c.Resource("pods").Get(ctx, o.Metadata.Namespace, name)
			switch {
			case err == nil:
				p, ok = live, true
			case !api.IsNotFound(err):
				return result, err
			}
		}
		if !ok {
			if lost == "" {
				lost = name
			}
			p = &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: o.Metadata.Namespace}} // 占位：endpoints 里这一格是空的
		}
		pods = append(pods, p)
	}

	reason, msg, hasFailure := podFailure(pods)
	if !hasFailure && lost != "" {
		reason, msg, hasFailure = "PodLost", fmt.Sprintf("allocated pod %s no longer exists", lost), true
	}
	st := r.computeStatus(o, b, pods, sticky, hasFailure, reason, msg, r.clock.Now())
	var errs error
	if err := r.writeStatus(ctx, o, b, st); err != nil {
		errs = err
	}
	if err := r.writeEndpoints(ctx, o, pods); err != nil && errs == nil {
		errs = err
	}
	return result, errs
}
```

**修改 `kube/batchsandbox/controller.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	r.pods.AddIndexer(IndexControllerUID, informer.ControllerUIDIndex) // 重复注册返回错误，忽略即可

```

新：

```go
	r.pods.AddIndexer(IndexControllerUID, informer.ControllerUIDIndex) // 重复注册返回错误，忽略即可
	// 池化的沙箱：Pod 不归它所有（owner 是池），靠 alloc-status 注解反查。
	if err := r.bs.AddIndexer(IndexAllocatedPod, allocatedPodIndex); err != nil {
		return nil, nil, err
	}

```

旧：

```go
		For("batchsandboxes", core.BatchSandboxKind).Owns("pods").
		Workers(opt.Workers)
```

新：

```go
		For("batchsandboxes", core.BatchSandboxKind).Owns("pods").
		Watches("pods", r.sandboxesOfPod).
		Workers(opt.Workers)
```

旧：

```go
	if b.Spec.PoolRef != "" {
		return result, nil // 池化的沙箱由 Pool 分配 Pod（O.21），这里不创建
	}
```

新：

```go
	if b.Spec.PoolRef != "" {
		return r.reconcilePooled(ctx, o, b, key, result) // Pod 由池分配，这里只汇总状态
	}
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/... && echo vet ok
```

你应该看到（节选，时间/数字会略有出入）：

```
vet ok
```

## 第 5 步：夹具——让测试能"制造坏天气"

`poolfx_test.go` 在 O.20 夹具的基础上加了池相关的：

- `fx.pool(name, bufMin, bufMax, poolMin, poolMax)`、`fx.sandbox(name, replicas, pool)`：快速造对象；
- `settle`：让所有 Pod 绑定并就绪（直接改状态，不起 kubelet），用于不关心进程的测试；
- 故障注入：`failSandboxUpdate`（finalizer 更新失败）、`failPatchAmbiguous`（**请求已落盘，但响应返回错误**——测"结果不明"的唯一办法就是让服务端真的写了，客户端却看见超时）、`failPodCreateAmbiguous`；
- `Chaos.Hold()` 冻结所有 watch；`fx.freeze("pods"|"batchsandboxes")` 只冻一种资源；
- 观察口：`Stats()` 里的 `Commits/CommitFailures/Allocated/Recycled/Creates/Deletes/StatusWrites`，在**发送方**计数；
- **断言"任何时刻一个 Pod 只属于一个沙箱"**：后台 goroutine 持续扫描所有沙箱的 alloc-status，发现同一个 Pod 出现在两处就记录——并发测试结束时断言记录为空。

**新建 `kube/batchsandbox/poolfx_test.go`**

```go
package batchsandbox

import (
	"bytes"
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"net/http"
	"sort"
	"strings"
	"sync"
	"sync/atomic"
	"testing"
	"time"

	"example.com/miniosb/internal/kubetest"
	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/apiserver"
	"example.com/miniosb/kube/client"
	"example.com/miniosb/kube/controller"
	"example.com/miniosb/kube/core"
)

// ---- 故障注入 ----

// rule 描述一条故障：匹配的请求要么不转发直接返回 500（drop=false），
// 要么转发出去、让服务端真的执行，然后丢掉响应、返回一个传输错误（drop=true）——后者是"含糊失败"：
// 客户端看到错误，服务端却已经生效了。
type rule struct {
	match    func(r *http.Request, body []byte) bool
	drop     bool // 请求真的发出去了（服务端已处理），但客户端看到的是连接错误
	conflict bool // 不发请求，直接回 409
	left     int  // 剩余次数；<0 表示一直生效
	hits     atomic.Int64
}

type chaosRT struct {
	rt    http.RoundTripper
	mu    sync.Mutex
	rules []*rule
}

func (c *chaosRT) add(r *rule) (remove func()) {
	c.mu.Lock()
	c.rules = append(c.rules, r)
	c.mu.Unlock()
	return func() {
		c.mu.Lock()
		defer c.mu.Unlock()
		for i, x := range c.rules {
			if x == r {
				c.rules = append(c.rules[:i], c.rules[i+1:]...)
				return
			}
		}
	}
}

func (c *chaosRT) RoundTrip(req *http.Request) (*http.Response, error) {
	var body []byte
	if req.Body != nil {
		body, _ = io.ReadAll(req.Body)
		req.Body = io.NopCloser(bytes.NewReader(body))
	}
	var hit *rule
	c.mu.Lock()
	for _, r := range c.rules {
		if r.left != 0 && r.match(req, body) {
			hit = r
			if r.left > 0 {
				r.left--
			}
			break
		}
	}
	c.mu.Unlock()
	if hit == nil {
		return c.rt.RoundTrip(req)
	}
	hit.hits.Add(1)
	if hit.conflict {
		return &http.Response{
			StatusCode: 409, Header: http.Header{"Content-Type": {"application/json"}}, Request: req,
			Body: io.NopCloser(strings.NewReader(`{"kind":"Status","code":409,"reason":"Conflict","message":"injected conflict"}`)),
		}, nil
	}
	if !hit.drop {
		return injected(req), nil
	}
	resp, err := c.rt.RoundTrip(req)
	if err == nil {
		resp.Body.Close()
	}
	return nil, errors.New("injected: connection reset by peer (after the request was sent)")
}

func pathHas(r *http.Request, res, name string) bool {
	return strings.HasSuffix(r.URL.Path, "/"+res+"/"+name)
}

// 提交分配时对沙箱做的写：PATCH 注解。
func patchAlloc(name string) func(*http.Request, []byte) bool {
	return func(r *http.Request, b []byte) bool {
		return r.Method == http.MethodPatch && pathHas(r, "batchsandboxes", name) && bytes.Contains(b, []byte(core.AnnotationAllocStatus))
	}
}

func getSandbox(name string) func(*http.Request, []byte) bool {
	return func(r *http.Request, _ []byte) bool {
		return r.Method == http.MethodGet && pathHas(r, "batchsandboxes", name)
	}
}

func putSandbox(name string) func(*http.Request, []byte) bool {
	return func(r *http.Request, _ []byte) bool {
		return r.Method == http.MethodPut && pathHas(r, "batchsandboxes", name)
	}
}

func createPods(r *http.Request, _ []byte) bool {
	return r.Method == http.MethodPost && strings.HasSuffix(r.URL.Path, "/pods")
}

// ---- 夹具 ----

// pfx 是池控制器的测试夹具：一个 apiserver，一个 Manager，上面同时挂着 BatchSandbox 控制器和池控制器。
type pfx struct {
	*fx
	pr     *PoolReconciler
	chaos  *chaosRT
	kube   *autoKubelet
	frozen map[string]bool

	runCancel context.CancelFunc
	runDone   chan struct{}
}

func newPfx(t *testing.T) *pfx {
	t.Helper()
	e := kubetest.New(t, 0, core.PodResource, core.BatchSandboxResource, core.PoolResource)
	return attachPfx(t, e, &chaosRT{rt: http.DefaultTransport})
}

// attachPfx 在已有的 apiserver 上建一套新的控制器（模拟控制器进程重启：服务端状态还在，内存全新）。
func attachPfx(t *testing.T, e *kubetest.Env, chaos *chaosRT) *pfx {
	t.Helper()
	m := controller.NewManager(client.New(e.URL, &http.Client{Transport: chaos}), controller.ManagerOptions{RetryDelay: 10 * time.Millisecond})
	r, ctl, err := Setup(m, Options{Workers: 4})
	if err != nil {
		t.Fatal(err)
	}
	pr, _, err := SetupPool(m, PoolOptions{Workers: 4})
	if err != nil {
		t.Fatal(err)
	}
	ctx, cancel := context.WithCancel(context.Background())
	t.Cleanup(cancel)
	f := &fx{t: t, e: e, m: m, r: r, ctl: ctl, exp: r.exp, ctx: ctx, stops: map[string]context.CancelFunc{}}
	return &pfx{fx: f, pr: pr, chaos: chaos, frozen: map[string]bool{}}
}

// run 启动完整的控制器（informer + 工作队列）。
func (p *pfx) run() *pfx {
	p.t.Helper()
	ctx, cancel := context.WithCancel(p.ctx)
	p.runCancel, p.runDone = cancel, make(chan struct{})
	go func() { p.m.Start(ctx); close(p.runDone) }()
	p.t.Cleanup(p.stop)
	return p
}

func (p *pfx) stop() {
	if p.runCancel != nil {
		p.runCancel()
		<-p.runDone
		p.runCancel = nil
	}
}

// restart 模拟控制器进程重启：停掉当前这一套，在同一个 apiserver 上起一套全新的（内存分配表是空的）。
func (p *pfx) restart() *pfx {
	p.t.Helper()
	p.stop()
	q := attachPfx(p.t, p.e, p.chaos)
	q.kube = p.kube
	return q.run()
}

// manualAll 只启动 informer，不启动工作队列：测试亲手调用 Reconcile，控制每一步的时序。
func (p *pfx) manualAll() *pfx {
	p.t.Helper()
	p.manual("pods", "pools", "batchsandboxes")
	return p
}

func (p *pfx) freeze(plural string) {
	p.fx.freeze(plural)
	p.frozen[plural] = true
}

// catchUp 等所有还在运行的 informer 缓存追上 apiserver 的内容——按内容等，不按时间等。
func (p *pfx) catchUp() {
	p.t.Helper()
	for _, plural := range []string{"pods", "pools", "batchsandboxes"} {
		if p.frozen[plural] {
			continue
		}
		inf := p.m.Informer(plural)
		eventually(p.t, "缓存追上 "+plural, func() bool {
			items, _, _ := p.e.Store.List(plural, "", apiserver.Selector{})
			cached := inf.List("", nil)
			if len(cached) != len(items) {
				return false
			}
			for _, it := range items {
				c, ok := inf.Get(it.Metadata.Namespace, it.Metadata.Name)
				if !ok || c.Metadata.ResourceVersion != it.Metadata.ResourceVersion {
					return false
				}
			}
			return true
		})
	}
}

// poolRec 手动调谐一次池（先等缓存追上）。
func (p *pfx) poolRec(name string) (controller.Result, error) {
	p.t.Helper()
	p.catchUp()
	return p.pr.Reconcile(context.Background(), controller.Request{Namespace: "default", Name: name})
}

func (p *pfx) mustPoolRec(name string) {
	p.t.Helper()
	if _, err := p.poolRec(name); err != nil {
		p.t.Fatalf("池调谐失败: %v", err)
	}
}

// ---- 对象构造与读取 ----

func (p *pfx) createPool(name string, c core.PoolCapacity, mut ...func(*core.PoolSpec)) *api.Object {
	p.t.Helper()
	spec := core.PoolSpec{Template: template(), Capacity: c}
	for _, m := range mut {
		m(&spec)
	}
	o := &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: "default"}}
	if err := o.SetSpec(spec); err != nil {
		p.t.Fatal(err)
	}
	out, err := p.e.Store.Create("pools", o)
	if err != nil {
		p.t.Fatal(err)
	}
	return out
}

func (p *pfx) patchPool(name, patch string) {
	p.t.Helper()
	if _, err := p.e.Store.Patch("pools", "default", name, "", []byte(patch)); err != nil {
		p.t.Fatal(err)
	}
}

func (p *pfx) poolStatus(name string) core.PoolStatus {
	o, err := p.e.Store.Get("pools", "default", name)
	if err != nil {
		return core.PoolStatus{}
	}
	pl, _ := core.PoolFromObject(o)
	return pl.Status
}

// createPooled 创建一个向池要 replicas 个 Pod 的沙箱。
func (p *pfx) createPooled(name, pool string, replicas int, mut ...func(*core.BatchSandboxSpec)) *api.Object {
	p.t.Helper()
	return p.createBS(name, replicas, append([]func(*core.BatchSandboxSpec){func(s *core.BatchSandboxSpec) {
		s.Template, s.PoolRef = nil, pool
	}}, mut...)...)
}

// poolPods 返回属于某个池的所有 Pod（包括正在终止的），按名字排序。
func (p *pfx) poolPods(pool string) []*api.Object {
	items, _, _ := p.e.Store.List("pods", "default", apiserver.Selector{})
	var out []*api.Object
	for _, o := range items {
		if o.Metadata.Labels[core.LabelPoolName] == pool {
			out = append(out, o)
		}
	}
	sort.Slice(out, func(i, j int) bool { return out[i].Metadata.Name < out[j].Metadata.Name })
	return out
}

// readyPoolPods 返回池里就绪的（没在终止的）Pod 名。
func (p *pfx) readyPoolPods(pool string) []string {
	var out []string
	for _, o := range p.poolPods(pool) {
		if podReady(o) {
			out = append(out, o.Metadata.Name)
		}
	}
	return out
}

// alloc 返回沙箱注解里**已提交**的分配（按记录顺序）。
func (p *pfx) alloc(sbx string) []string {
	o, err := p.e.Store.Get("batchsandboxes", "default", sbx)
	if err != nil {
		return nil
	}
	a, err := core.ParseAllocStatus(o)
	if err != nil {
		p.t.Fatal(err)
	}
	return a.Pods
}

// allAllocs 返回所有沙箱已提交的分配：沙箱名 -> Pod 名。
func (p *pfx) allAllocs() map[string][]string {
	items, _, _ := p.e.Store.List("batchsandboxes", "default", apiserver.Selector{})
	out := map[string][]string{}
	for _, o := range items {
		a, err := core.ParseAllocStatus(o)
		if err != nil {
			p.t.Fatal(err)
		}
		if len(a.Pods) > 0 {
			out[o.Metadata.Name] = a.Pods
		}
	}
	return out
}

// duplicates 返回同时出现在两个沙箱分配里的 Pod——这是池不能出现的最严重的错误。
func (p *pfx) duplicates() []string {
	owner := map[string]string{}
	var dup []string
	for sbx, pods := range p.allAllocs() {
		for _, pod := range pods {
			if prev, ok := owner[pod]; ok && prev != sbx {
				dup = append(dup, fmt.Sprintf("%s: %s 和 %s", pod, prev, sbx))
			}
			owner[pod] = sbx
		}
	}
	return dup
}

// guard 在后台持续检查一个不变量，返回的函数停止检查，并在发现过违规时让测试失败。
func (p *pfx) guard(what string, violated func() string) (stop func()) {
	done := make(chan struct{})
	var wg sync.WaitGroup
	var first atomic.Value
	wg.Add(1)
	go func() {
		defer wg.Done()
		for {
			select {
			case <-done:
				return
			default:
			}
			if msg := violated(); msg != "" {
				first.CompareAndSwap(nil, msg)
			}
			time.Sleep(time.Millisecond)
		}
	}()
	return func() {
		p.t.Helper()
		close(done)
		wg.Wait()
		if msg, _ := first.Load().(string); msg != "" {
			p.t.Fatalf("不变量被破坏（%s）: %s", what, msg)
		}
	}
}

// ---- 假 kubelet ----

// autoKubelet 在后台扮演调度器 + kubelet：给没有节点的 Pod 绑上节点，让它变成 Running/Ready；
// 看到被标记删除的 Pod，就扮演"进程停掉了"，让对象真正消失。每一项都可以关掉，用来制造"迟迟不就绪""迟迟不消失"。
type autoKubelet struct {
	p      *pfx
	mu     sync.Mutex
	noBind bool            // 不绑定
	noRun  bool            // 绑定了但不就绪
	noStop bool            // 删除之后不让它消失
	hold   map[string]bool // 指定的 Pod 永远不就绪
	ip     int
	stop   chan struct{}
	done   chan struct{}
}

func (p *pfx) startKubelet() *autoKubelet {
	k := &autoKubelet{p: p, hold: map[string]bool{}, stop: make(chan struct{}), done: make(chan struct{})}
	p.kube = k
	go k.loop()
	p.t.Cleanup(func() { close(k.stop); <-k.done })
	return k
}

func (k *autoKubelet) set(f func(*autoKubelet)) { k.mu.Lock(); f(k); k.mu.Unlock() }

func (k *autoKubelet) loop() {
	defer close(k.done)
	for {
		select {
		case <-k.stop:
			return
		case <-time.After(3 * time.Millisecond):
		}
		items, _, _ := k.p.e.Store.List("pods", "default", apiserver.Selector{})
		for _, o := range items {
			k.mu.Lock()
			noBind, noRun, noStop, held := k.noBind, k.noRun, k.noStop, k.hold[o.Metadata.Name]
			k.mu.Unlock()
			switch {
			case o.Metadata.DeletionTimestamp != nil:
				if !noStop {
					zero := int64(0)
					k.p.e.Store.DeleteWith("pods", "default", o.Metadata.Name, apiserver.DeleteOptions{GracePeriodSeconds: &zero})
				}
			case podSpecNode(o) == "":
				if !noBind {
					k.mu.Lock()
					k.ip++
					ip := fmt.Sprintf("10.3.%d.%d", k.ip/250, k.ip%250+1)
					k.mu.Unlock()
					k.p.e.Store.Patch("pods", "default", o.Metadata.Name, "", []byte(`{"spec":{"nodeName":"n1"}}`))
					k.p.e.Store.Patch("pods", "default", o.Metadata.Name, "status", []byte(fmt.Sprintf(`{"status":{"phase":"Pending","podIP":%q}}`, ip)))
				}
			case podStatus(o).Phase == core.PhasePending:
				if !noRun && !held {
					k.p.e.Store.Patch("pods", "default", o.Metadata.Name, "status", []byte(`{"status":{"phase":"Running","conditions":{"Ready":{"status":"True"}}}}`))
				}
			}
		}
	}
}

// bindAllPoolPods 手工把池里所有还没绑定的 Pod 绑上并变成就绪（手动调谐的测试用）。
func (p *pfx) readyUp(pool string) []string {
	p.t.Helper()
	var names []string
	for i, o := range p.poolPods(pool) {
		if o.Metadata.DeletionTimestamp != nil {
			continue
		}
		if podSpecNode(o) == "" {
			p.bind(o.Metadata.Name, "n1", fmt.Sprintf("10.4.0.%d", i+1))
		}
		if !podReady(o) {
			p.makeReady(o.Metadata.Name)
		}
		names = append(names, o.Metadata.Name)
	}
	return names
}

// setNotReady 把一个 Pod 变成"没就绪"（模拟探针失败）。
func (p *pfx) setNotReady(pod string) {
	p.t.Helper()
	p.setPodStatus(pod, `{"phase":"Running","conditions":{"Ready":{"status":"False"}}}`)
}

func mustJSON(v any) string { b, _ := json.Marshal(v); return string(b) }

func jsonUnmarshal(raw string, v any) error { return json.Unmarshal([]byte(raw), v) }

// c 返回 Manager 的客户端（测试里直接做 API 调用）。
func (p *pfx) c() *client.Client { return p.m.Client() }
```

**新建 `kube/batchsandbox/pool_test.go`**

```go
package batchsandbox

import (
	"context"
	"fmt"
	"slices"
	"sort"
	"strings"
	"testing"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/apiserver"
	"example.com/miniosb/kube/controller"
	"example.com/miniosb/kube/core"
)

func cap4(bmin, bmax, pmin, pmax int) core.PoolCapacity {
	return core.PoolCapacity{BufferMin: bmin, BufferMax: bmax, PoolMin: pmin, PoolMax: pmax}
}

// ---- 容量：缓冲、下限、上限 ----

func TestPoolKeepsTheBufferFilledAndReportsStatus(t *testing.T) {
	p := newPfx(t)
	p.startKubelet()
	p.createPool("warm", cap4(2, 4, 0, 10))
	p.run()
	eventually(t, "两个就绪的空闲 Pod", func() bool { return len(p.readyPoolPods("warm")) == 2 })
	eventually(t, "状态写出来", func() bool {
		st := p.poolStatus("warm")
		return st.Total == 2 && st.Available == 2 && st.Allocated == 0 && st.Updated == 2
	})
	if st := p.poolStatus("warm"); st.Revision == "" || st.ObservedGeneration != 1 {
		t.Fatalf("revision / observedGeneration: %+v", st)
	}
	// 池 Pod 的标签、owner、模板内容。
	for _, o := range p.poolPods("warm") {
		if o.Metadata.Labels[core.LabelPoolName] != "warm" || o.Metadata.Labels[core.LabelPoolRevision] != p.poolStatus("warm").Revision {
			t.Fatalf("标签不对: %v", o.Metadata.Labels)
		}
		if o.Metadata.Labels["app"] != "sbx" || o.Metadata.Annotations["owner"] != "tests" {
			t.Fatalf("模板的标签/注解没带过来: %v %v", o.Metadata.Labels, o.Metadata.Annotations)
		}
		if ref := o.Metadata.ControllerOf(); ref == nil || ref.Kind != core.PoolKind || ref.Name != "warm" {
			t.Fatalf("owner 不对: %+v", ref)
		}
	}
	// 落在 [BufferMin, BufferMax] 区间里就什么都不做：不增不减。
	never(t, 300*time.Millisecond, "缓冲在区间内却还在增减", func() bool {
		s := p.pr.Stats()
		return len(p.poolPods("warm")) != 2 || s.Deletes != 0 || s.Creates != 2
	})
}

func TestPoolMinIsAFloorEvenWithoutAnyDemand(t *testing.T) {
	p := newPfx(t)
	p.startKubelet()
	p.createPool("floor", cap4(0, 1, 3, 10))
	p.run()
	eventually(t, "至少 3 个 Pod", func() bool { return len(p.readyPoolPods("floor")) == 3 })
	never(t, 200*time.Millisecond, "超过下限", func() bool { return len(p.poolPods("floor")) != 3 })
}

func TestPoolNeverExceedsPoolMaxEvenUnderHeavyDemand(t *testing.T) {
	p := newPfx(t)
	p.startKubelet()
	p.createPool("cap", cap4(2, 4, 0, 6))
	p.run()
	stop := p.guard("池 Pod 总数（含终止中）不超过 PoolMax", func() string {
		if n := len(p.poolPods("cap")); n > 6 {
			return fmt.Sprintf("池里有 %d 个 Pod，上限 6", n)
		}
		return ""
	})
	for i := 0; i < 10; i++ {
		p.createPooled(fmt.Sprintf("s%d", i), "cap", 2) // 总共要 20 个，池最多 6 个
	}
	eventually(t, "池涨到上限", func() bool { return len(p.poolPods("cap")) == 6 })
	never(t, 300*time.Millisecond, "超过上限", func() bool { return len(p.poolPods("cap")) > 6 })
	stop()
	if d := p.duplicates(); len(d) > 0 {
		t.Fatal(d)
	}
}

func TestScaleUpIsThrottledByMaxUnavailable(t *testing.T) {
	p := newPfx(t)
	k := p.startKubelet()
	k.set(func(k *autoKubelet) { k.noRun = true }) // Pod 绑上了但迟迟不就绪
	p.createPool("slow", cap4(8, 8, 0, 20), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(3) })
	p.run()
	eventually(t, "先建出 3 个", func() bool { return len(p.poolPods("slow")) == 3 })
	never(t, 300*time.Millisecond, "没就绪的 Pod 超过 maxUnavailable", func() bool { return len(p.poolPods("slow")) > 3 })
	k.set(func(k *autoKubelet) { k.noRun = false })
	eventually(t, "放开后涨到 8 个", func() bool { return len(p.readyPoolPods("slow")) == 8 })
	never(t, 200*time.Millisecond, "超过 8 个", func() bool { return len(p.poolPods("slow")) > 8 })
}

func TestExcessIdlePodsAreTrimmedToBufferMax(t *testing.T) {
	p := newPfx(t)
	p.startKubelet()
	p.createPool("trim", cap4(5, 5, 0, 20))
	p.run()
	eventually(t, "5 个就绪", func() bool { return len(p.readyPoolPods("trim")) == 5 })
	p.patchPool("trim", `{"spec":{"capacitySpec":{"bufferMin":1,"bufferMax":2}}}`)
	eventually(t, "缩到 2 个", func() bool { return len(p.poolPods("trim")) == 2 })
	never(t, 300*time.Millisecond, "缩过头", func() bool { return len(p.poolPods("trim")) != 2 })
	if got := p.pr.Stats().Deletes; got != 3 {
		t.Fatalf("应该恰好删 3 个，实际发了 %d 个删除请求", got)
	}
}

func TestChangingCapacityDoesNotReplaceAnyPod(t *testing.T) {
	p := newPfx(t)
	p.startKubelet()
	p.createPool("same", cap4(3, 3, 0, 20))
	p.run()
	eventually(t, "3 个就绪", func() bool { return len(p.readyPoolPods("same")) == 3 })
	before := p.readyPoolPods("same")
	rev := p.poolStatus("same").Revision
	p.patchPool("same", `{"spec":{"capacitySpec":{"bufferMax":6},"maxUnavailable":2}}`)
	never(t, 300*time.Millisecond, "调容量却换了 Pod", func() bool { return !slices.Equal(p.readyPoolPods("same"), before) })
	if p.poolStatus("same").Revision != rev {
		t.Fatal("容量参数不属于模板，revision 不该变")
	}
}

// ---- 分配 ----

func TestSandboxGetsPodsFromThePoolAndThePoolRefills(t *testing.T) {
	p := newPfx(t)
	p.startKubelet()
	p.createPool("warm", cap4(3, 5, 0, 20))
	p.run()
	eventually(t, "3 个就绪", func() bool { return len(p.readyPoolPods("warm")) == 3 })

	p.createPooled("box", "warm", 2)
	eventually(t, "沙箱领到 2 个 Pod", func() bool { return len(p.alloc("box")) == 2 })
	eventually(t, "沙箱状态就绪", func() bool {
		st := p.status("box")
		return st.Phase == core.BatchPhaseSucceed && st.Replicas == 2 && st.Allocated == 2 && st.Ready == 2
	})
	// endpoints 按分配顺序列出每个 Pod 的地址。
	eventually(t, "endpoints", func() bool {
		o, _ := p.bs("box")
		var ips []string
		if raw := o.Metadata.Annotations[core.AnnotationEndpoints]; raw != "" {
			mustUnmarshal(t, raw, &ips)
		}
		if len(ips) != 2 {
			return false
		}
		for i, name := range p.alloc("box") {
			if ips[i] == "" || ips[i] != podStatus(p.pod(name)).PodIP {
				return false
			}
		}
		return true
	})
	// 领走之后，池补回缓冲：空闲就绪的 Pod 回到 3 个。
	eventually(t, "池补货", func() bool { return p.poolStatus("warm").Available == 3 && p.poolStatus("warm").Allocated == 2 })
	o, _ := p.bs("box")
	if !strings.Contains(strings.Join(o.Metadata.Finalizers, ","), core.FinalizerPoolAllocation) {
		t.Fatalf("领走 Pod 的沙箱必须带 finalizer: %v", o.Metadata.Finalizers)
	}
	// 池化的沙箱不创建任何属于自己的 Pod。
	if got := p.podNames("box"); len(got) != 0 {
		t.Fatalf("池化沙箱不该拥有 Pod: %v", got)
	}
}

func TestEachPodGoesToExactlyOneSandbox(t *testing.T) {
	p := newPfx(t)
	p.startKubelet()
	p.createPool("shared", cap4(4, 8, 0, 80), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(20) })
	p.run()
	stop := p.guard("一个 Pod 不能同时属于两个沙箱", func() string {
		if d := p.duplicates(); len(d) > 0 {
			return strings.Join(d, "; ")
		}
		return ""
	})
	const n = 25
	for i := 0; i < n; i++ {
		p.createPooled(fmt.Sprintf("s%02d", i), "shared", 1+i%3)
	}
	want := 0
	for i := 0; i < n; i++ {
		want += 1 + i%3
	}
	eventually(t, "所有沙箱都领满", func() bool {
		total := 0
		for _, pods := range p.allAllocs() {
			total += len(pods)
		}
		return total == want
	})
	stop()
	for i := 0; i < n; i++ {
		if got := len(p.alloc(fmt.Sprintf("s%02d", i))); got != 1+i%3 {
			t.Fatalf("s%02d 领到 %d 个，要 %d 个", i, got, 1+i%3)
		}
	}
	// 计数器在提交成功"返回之后"才加一，而注解在提交的中途就已经对外可见了：
	// 所以不能在看到注解的瞬间读计数器，要等它追上；然后在一个窗口内断言它不会超过。
	eventually(t, "计数追上", func() bool { return p.pr.Stats().Allocated >= int64(want) })
	never(t, 200*time.Millisecond, "分出去的 Pod 比需要的多——说明有 Pod 被分了两次又被覆盖", func() bool {
		return p.pr.Stats().Allocated != int64(want)
	})
}

func TestFirstComeFirstServed(t *testing.T) {
	p := newPfx(t).manualAll()
	p.createPool("q", cap4(0, 0, 0, 10))
	p.mustPoolRec("q")
	// 没有任何就绪的 Pod 时，先来的 zz（名字排在后面）要 2 个，后来的 aa 要 1 个。
	p.createPooled("zz", "q", 2)
	time.Sleep(5 * time.Millisecond)
	p.createPooled("aa", "q", 1)
	p.mustPoolRec("q")
	eventually(t, "池里建出 Pod", func() bool { return len(p.poolPods("q")) >= 1 })
	// 只让一个 Pod 就绪：它必须给先来的 zz，不能因为 aa 要得少、或者名字靠前就让它插队。
	pods := p.poolPods("q")
	p.bind(pods[0].Metadata.Name, "n1", "10.9.0.1")
	p.makeReady(pods[0].Metadata.Name)
	p.mustPoolRec("q")
	if got := p.alloc("zz"); len(got) != 1 || got[0] != pods[0].Metadata.Name {
		t.Fatalf("zz 应该拿到唯一就绪的 Pod，实际 %v", got)
	}
	if got := p.alloc("aa"); len(got) != 0 {
		t.Fatalf("aa 排在后面，不该拿到: %v", got)
	}
}

func TestPartialAllocationKeepsWhatItHasAndTakesTheRestLater(t *testing.T) {
	p := newPfx(t)
	k := p.startKubelet()
	k.set(func(k *autoKubelet) { k.noRun = true })
	p.createPool("tight", cap4(0, 0, 0, 10), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(5) })
	p.run()
	p.createPooled("big", "tight", 3)
	eventually(t, "池为缺口建了 3 个 Pod", func() bool { return len(p.poolPods("tight")) == 3 })
	eventually(t, "三个都已绑定到节点", func() bool {
		for _, o := range p.poolPods("tight") {
			if podSpecNode(o) == "" || podStatus(o).Phase != core.PhasePending {
				return false
			}
		}
		return true
	})
	// 逐个让它们就绪：每就绪一个，big 就多拿一个，已经拿到的不会被收回。
	pods := p.poolPods("tight")
	var seen []string
	for i, o := range pods {
		p.makeReady(o.Metadata.Name)
		eventually(t, fmt.Sprintf("big 拿到第 %d 个", i+1), func() bool { return len(p.alloc("big")) == i+1 })
		cur := p.alloc("big")
		if !slices.Equal(cur[:len(seen)], seen) {
			t.Fatalf("已经拿到的不能变：之前 %v 现在 %v", seen, cur)
		}
		seen = cur
	}
	eventually(t, "big 就绪", func() bool { return p.status("big").Ready == 3 })
}

func TestASandboxThatCanNeverBeSatisfiedDoesNotStarveTheOthers(t *testing.T) {
	p := newPfx(t)
	p.startKubelet()
	p.createPool("small", cap4(0, 0, 0, 3))
	p.run()
	p.createPooled("greedy", "small", 5) // 池最多 3 个，永远凑不够
	time.Sleep(10 * time.Millisecond)
	p.createPooled("modest", "small", 1)
	eventually(t, "modest 拿到 Pod", func() bool { return len(p.alloc("modest")) == 1 })
	if got := p.alloc("greedy"); len(got) != 0 {
		t.Fatalf("永远满足不了的沙箱不该攥着 Pod 等: %v", got)
	}
	if st := p.status("greedy"); st.Phase != core.BatchPhasePending {
		t.Fatalf("它应该一直 Pending: %+v", st)
	}
}

func TestReplicasCanGrowAfterwards(t *testing.T) {
	p := newPfx(t)
	p.startKubelet()
	p.createPool("grow", cap4(2, 4, 0, 20))
	p.run()
	p.createPooled("box", "grow", 1)
	eventually(t, "先领 1 个", func() bool { return len(p.alloc("box")) == 1 })
	first := p.alloc("box")[0]
	p.setReplicas("box", 3)
	eventually(t, "再领 2 个", func() bool { return len(p.alloc("box")) == 3 })
	if p.alloc("box")[0] != first {
		t.Fatal("扩容不能动已经领到的 Pod")
	}
}

func TestOnlyReadyPodsThatAreNotTerminatingAreHandedOut(t *testing.T) {
	p := newPfx(t).manualAll()
	p.createPool("pick", cap4(3, 3, 3, 10), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(5) })
	p.mustPoolRec("pick")
	eventually(t, "三个 Pod 建出来", func() bool { return len(p.poolPods("pick")) == 3 })
	names := p.readyUp("pick")
	// names[0] 探针失败；names[1] 正在被删除（有节点，所以会停留在终止中）；names[2] 健康。
	p.setNotReady(names[0])
	if err := p.c().Resource("pods").Delete(context.Background(), "default", names[1]); err != nil {
		t.Fatal(err)
	}
	p.createPooled("box", "pick", 1)
	p.mustPoolRec("pick")
	if got := p.alloc("box"); len(got) != 1 || got[0] != names[2] {
		t.Fatalf("只有 %s 是健康的，实际分到 %v", names[2], got)
	}
}

func TestPodsOfTheCurrentRevisionAreHandedOutFirst(t *testing.T) {
	p := newPfx(t).manualAll()
	p.createPool("rev", cap4(2, 2, 2, 10), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(5) })
	p.mustPoolRec("rev")
	eventually(t, "两个 Pod", func() bool { return len(p.poolPods("rev")) == 2 })
	names := p.readyUp("rev")
	// 把名字排在前面的那个标成旧 revision：按名字排序它本来会先被选中。
	if _, err := p.e.Store.Patch("pods", "default", names[0], "", []byte(`{"metadata":{"labels":{"`+core.LabelPoolRevision+`":"old"}}}`)); err != nil {
		t.Fatal(err)
	}
	p.createPooled("box", "rev", 1)
	p.catchUp()
	// 只调谐一次的分配阶段：直接调用，避免滚动更新把旧的那个删掉。
	if _, err := p.poolRec("rev"); err != nil {
		t.Fatal(err)
	}
	if got := p.alloc("box"); len(got) != 1 || got[0] != names[1] {
		t.Fatalf("新 revision 的 %s 应该先被选中，实际 %v", names[1], got)
	}
}

// ---- 缓存滞后与含糊失败：这一课的核心 ----

func TestAStaleSandboxCacheNeverCausesASecondAllocation(t *testing.T) {
	p := newPfx(t).manualAll()
	p.createPool("lag", cap4(5, 5, 5, 10), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(10) })
	p.mustPoolRec("lag")
	eventually(t, "五个 Pod", func() bool { return len(p.poolPods("lag")) == 5 })
	p.readyUp("lag")
	p.createPooled("box", "lag", 2)
	p.catchUp()
	p.freeze("batchsandboxes") // 此后缓存里的沙箱永远没有 alloc-status 注解
	p.mustPoolRec("lag")
	first := p.alloc("box")
	if len(first) != 2 {
		t.Fatalf("第一次应该分到 2 个: %v", first)
	}
	// 缓存里的沙箱仍然是"什么都没有"的样子。再调谐多少次，都不能再分。
	for i := 0; i < 5; i++ {
		p.mustPoolRec("lag")
	}
	if got := p.alloc("box"); !slices.Equal(got, first) {
		t.Fatalf("缓存是旧的，却分了第二次: 之前 %v 现在 %v", first, got)
	}
	if got := p.pr.Stats().Allocated; got != 2 {
		t.Fatalf("总共应该只分出 2 个，实际 %d", got)
	}
}

func TestAnAmbiguousCommitFailureNeverLetsAPodGoToTwoSandboxes(t *testing.T) {
	p := newPfx(t).manualAll()
	p.createPool("amb", cap4(3, 3, 3, 3), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(10) })
	p.mustPoolRec("amb")
	eventually(t, "三个 Pod", func() bool { return len(p.poolPods("amb")) == 3 })
	pods := p.readyUp("amb") // 已排序
	p.createPooled("a", "amb", 2)
	// 写注解的请求会真的生效，但客户端收到的是"连接被重置"。
	rm := p.chaos.add(&rule{match: patchAlloc("a"), drop: true, left: 1})
	_, err := p.poolRec("amb")
	rm()
	if err == nil {
		t.Fatal("含糊失败必须作为错误报告出来，让队列重试")
	}
	// 事实：注解其实写成功了。
	if got := p.alloc("a"); len(got) != 2 {
		t.Fatalf("注解应该已经生效: %v", got)
	}
	// 搅局：让 a 手上的第一个 Pod 探针失败。如果池错误地忘记了分配，它会为 a 重新挑选，挑到另外的 Pod。
	p.setNotReady(pods[0])
	p.createPooled("b", "amb", 1)
	p.mustPoolRec("amb")
	p.mustPoolRec("amb")
	if got := p.alloc("a"); !slices.Equal(sortedCopy(got), sortedCopy(pods[:2])) {
		t.Fatalf("a 的分配被改了: 期望 %v 实际 %v", pods[:2], got)
	}
	if got := p.alloc("b"); !slices.Equal(got, []string{pods[2]}) {
		t.Fatalf("b 只能拿到剩下的 %s，实际 %v", pods[2], got)
	}
	if d := p.duplicates(); len(d) > 0 {
		t.Fatal(d)
	}
}

func TestWhenTheOutcomeCannotBeLearnedThePodsStayReserved(t *testing.T) {
	p := newPfx(t).manualAll()
	p.createPool("dark", cap4(3, 3, 3, 3), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(10) })
	p.mustPoolRec("dark")
	eventually(t, "三个 Pod", func() bool { return len(p.poolPods("dark")) == 3 })
	pods := p.readyUp("dark")
	p.createPooled("a", "dark", 2)
	// 写注解含糊失败，并且之后读 a 也读不到（API 对 a 完全不可用）。
	rmW := p.chaos.add(&rule{match: patchAlloc("a"), drop: true, left: 1})
	rmR := p.chaos.add(&rule{match: getSandbox("a"), left: -1})
	if _, err := p.poolRec("dark"); err == nil {
		t.Fatal("应该报错")
	}
	rmW()
	// 池不知道 a 到底有没有拿到——在弄清楚之前，这两个 Pod 不能给别人，a 自己也不能再追加
	// （此时 a 的记录是"未确认"的，往上叠加只会让不确定性更大）。
	p.setReplicas("a", 3)
	p.createPooled("b", "dark", 1)
	_, _ = p.poolRec("dark")
	if got := p.alloc("b"); len(got) != 1 || got[0] != pods[2] {
		t.Fatalf("b 应该恰好拿到没有疑问的 %s: %v", pods[2], got)
	}
	// 能读了：以 API 里的注解为准，状态对齐。
	rmR()
	p.mustPoolRec("dark")
	if got := p.alloc("a"); len(got) != 2 {
		t.Fatalf("对齐之后 a 仍然是 2 个: %v", got)
	}
	if d := p.duplicates(); len(d) > 0 {
		t.Fatal(d)
	}
}

func TestAConflictOnTheFinalizerUpdateIsRetriedWithinTheSameReconcile(t *testing.T) {
	p := newPfx(t).manualAll()
	p.createPool("cf", cap4(2, 2, 2, 2), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(10) })
	p.mustPoolRec("cf")
	eventually(t, "两个 Pod", func() bool { return len(p.poolPods("cf")) == 2 })
	p.readyUp("cf")
	p.createPooled("a", "cf", 2)
	// 沙箱控制器同时在写同一个对象：挂 finalizer 的更新连续冲突两次。
	rm := p.chaos.add(&rule{match: putSandbox("a"), conflict: true, left: 2})
	if _, err := p.poolRec("cf"); err != nil {
		t.Fatalf("冲突是常态，重读再试就好，不该报错: %v", err)
	}
	rm()
	if got := p.alloc("a"); len(got) != 2 {
		t.Fatalf("同一轮调谐里就该分到: %v", got)
	}
	if st := p.pr.Stats(); st.CommitFailures != 0 {
		t.Fatalf("不该有提交失败: %+v", st)
	}
}

func TestAFailedCommitThatLeftNoRecordFreesThePodsAgain(t *testing.T) {
	p := newPfx(t).manualAll()
	p.createPool("rb", cap4(2, 2, 2, 2), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(10) })
	p.mustPoolRec("rb")
	eventually(t, "两个 Pod", func() bool { return len(p.poolPods("rb")) == 2 })
	pods := p.readyUp("rb")
	p.createPooled("a", "rb", 2)
	// 挂 finalizer 的写入明确失败（没有生效）：注解不会写。
	rm := p.chaos.add(&rule{match: putSandbox("a"), left: 1})
	if _, err := p.poolRec("rb"); err == nil {
		t.Fatal("应该报错")
	}
	rm()
	if got := p.alloc("a"); len(got) != 0 {
		t.Fatalf("什么都没写成: %v", got)
	}
	// 注解里没有，Pod 就没有被交出去：重试时它们还能被分配（没有泄漏）。
	p.mustPoolRec("rb")
	if got := p.alloc("a"); !slices.Equal(sortedCopy(got), sortedCopy(pods)) {
		t.Fatalf("重试应该成功: %v", got)
	}
}

// ---- 重启与恢复 ----

func TestARestartedControllerRebuildsTheAllocationTable(t *testing.T) {
	p := newPfx(t)
	k := p.startKubelet()
	p.createPool("rec", cap4(3, 3, 3, 10), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(10) })
	p.run()
	eventually(t, "三个就绪", func() bool { return len(p.readyPoolPods("rec")) == 3 })
	k.set(func(k *autoKubelet) { k.noRun = true }) // 之后补出来的 Pod 都不就绪：重启后唯一可分的就是那 1 个
	p.createPooled("a", "rec", 2)
	eventually(t, "a 领到 2 个", func() bool { return len(p.alloc("a")) == 2 })
	eventually(t, "池补货", func() bool { return len(p.poolPods("rec")) == 5 })
	a := p.alloc("a")

	p2 := p.restart() // 内存里的分配表没了
	p2.createPooled("b", "rec", 1)
	eventually(t, "b 领到 1 个", func() bool { return len(p2.alloc("b")) == 1 })
	if slices.Contains(a, p2.alloc("b")[0]) {
		t.Fatalf("重启后把 a 手上的 %v 又分给了 b: %v", a, p2.alloc("b"))
	}
	if !slices.Equal(p2.alloc("a"), a) {
		t.Fatalf("a 的分配被改了: %v -> %v", a, p2.alloc("a"))
	}
	if d := p2.duplicates(); len(d) > 0 {
		t.Fatal(d)
	}
	if p2.pr.Stats().Recoveries != 1 {
		t.Fatalf("恢复应该恰好做一次: %d", p2.pr.Stats().Recoveries)
	}
}

func TestRecoveryRefusesToStartFromACorruptRecord(t *testing.T) {
	p := newPfx(t).manualAll()
	p.createPool("bad", cap4(2, 2, 2, 10), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(10) })
	p.catchUp()
	p.createPooled("broken", "bad", 1)
	if _, err := p.e.Store.Patch("batchsandboxes", "default", "broken", "", []byte(`{"metadata":{"annotations":{"`+core.AnnotationAllocStatus+`":"{\"pods\":"}}}`)); err != nil {
		t.Fatal(err)
	}
	// 池里有就绪的 Pod，另有一个正常的沙箱在等。但恢复读不懂那条记录——不能假装它是空的往下走。
	p.createPooled("fine", "bad", 1)
	_, _ = p.poolRec("bad")
	p.readyUp("bad")
	for i := 0; i < 3; i++ {
		if _, err := p.poolRec("bad"); err == nil {
			t.Fatal("读不懂的记录必须让调谐失败")
		}
	}
	if got := p.pr.Stats().Allocated; got != 0 {
		t.Fatalf("恢复没成功，不该分配任何 Pod: %d", got)
	}
}

// ---- 回收 ----

func TestDeletedSandboxPodsAreRecycledNotReusedAndTheSandboxWaitsForThem(t *testing.T) {
	p := newPfx(t)
	k := p.startKubelet()
	p.createPool("rc", cap4(2, 2, 2, 10), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(10) })
	p.run()
	eventually(t, "两个就绪", func() bool { return len(p.readyPoolPods("rc")) == 2 })
	p.createPooled("a", "rc", 2)
	eventually(t, "a 领到 2 个", func() bool { return len(p.alloc("a")) == 2 })
	used := p.alloc("a")
	k.set(func(k *autoKubelet) { k.noStop = true }) // 进程"停得很慢"

	if err := p.c().Resource("batchsandboxes").Delete(context.Background(), "default", "a"); err != nil {
		t.Fatal(err)
	}
	eventually(t, "Pod 都进入终止", func() bool { return terminating(p.pod(used[0])) && terminating(p.pod(used[1])) })
	// 沙箱不能先消失：它的 Pod 还在跑。
	never(t, 200*time.Millisecond, "Pod 还没消失沙箱就没了", func() bool { o, _ := p.bs("a"); return o == nil })
	// 在这段时间里来的新沙箱，绝不能拿到用过的 Pod。
	p.createPooled("b", "rc", 1)
	never(t, 200*time.Millisecond, "用过的 Pod 被复用", func() bool {
		for _, n := range p.alloc("b") {
			if slices.Contains(used, n) {
				return true
			}
		}
		return false
	})
	k.set(func(k *autoKubelet) { k.noStop = false })
	eventually(t, "Pod 消失之后沙箱才消失", func() bool { o, _ := p.bs("a"); return o == nil })
	for _, n := range used {
		if p.pod(n) != nil {
			t.Fatalf("%s 应该已经消失", n)
		}
	}
	eventually(t, "b 拿到全新的 Pod", func() bool { return len(p.alloc("b")) == 1 })
	if got := p.pr.Stats().Recycled; got != 2 {
		t.Fatalf("应该回收 2 个，实际 %d", got)
	}
}

func TestPodsStayReservedUntilTheCacheHasSeenThemLeave(t *testing.T) {
	p := newPfx(t).manualAll()
	p.createPool("rs", cap4(2, 2, 2, 2), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(10) })
	p.mustPoolRec("rs")
	eventually(t, "两个 Pod", func() bool { return len(p.poolPods("rs")) == 2 })
	used := p.readyUp("rs")
	p.createPooled("a", "rs", 2)
	p.mustPoolRec("rs")
	if len(p.alloc("a")) != 2 {
		t.Fatalf("a 应该领到 2 个: %v", p.alloc("a"))
	}
	p.catchUp()
	p.freeze("pods") // 之后池的 Pod 缓存停在"两个 Pod 都健康、都没在终止"的样子

	if err := p.c().Resource("batchsandboxes").Delete(context.Background(), "default", "a"); err != nil {
		t.Fatal(err)
	}
	p.createPooled("b", "rs", 1)
	p.mustPoolRec("rs") // 发出回收删除；缓存里的 Pod 还是旧的
	for _, n := range used {
		if !terminating(p.pod(n)) {
			t.Fatalf("%s 应该已经被删除（进入终止）", n)
		}
	}
	p.mustPoolRec("rs")
	p.mustPoolRec("rs")
	if got := p.alloc("b"); len(got) != 0 {
		t.Fatalf("缓存里这两个 Pod 看起来空闲且就绪，但它们正在被删除，不能分给 b: %v", got)
	}
	// 缓存迟迟没有追上：不能每次调谐都把同样的删除再发一遍。
	if got := p.pr.Stats().Recycled; got != 2 {
		t.Fatalf("两个 Pod 各删一次就够了，实际发了 %d 个删除请求", got)
	}
}

func TestAForceDeletedSandboxStillHasItsPodsRecycled(t *testing.T) {
	p := newPfx(t)
	p.startKubelet()
	p.createPool("fd", cap4(2, 2, 2, 10), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(10) })
	p.run()
	eventually(t, "两个就绪", func() bool { return len(p.readyPoolPods("fd")) == 2 })
	p.createPooled("a", "fd", 2)
	eventually(t, "a 领到 2 个", func() bool { return len(p.alloc("a")) == 2 })
	used := p.alloc("a")
	// 有人摘掉 finalizer 再删除：沙箱瞬间消失，没有任何删除流程。
	if _, err := p.e.Store.Patch("batchsandboxes", "default", "a", "", []byte(`{"metadata":{"finalizers":null}}`)); err != nil {
		t.Fatal(err)
	}
	if _, err := p.e.Store.Delete("batchsandboxes", "default", "a"); err != nil {
		t.Fatal(err)
	}
	eventually(t, "用过的 Pod 被回收", func() bool { return p.pod(used[0]) == nil && p.pod(used[1]) == nil })
	eventually(t, "池重新补满干净的 Pod", func() bool { return len(p.readyPoolPods("fd")) == 2 })
}

func TestDeletingThePoolReleasesSandboxesThatAreWaitingOnIt(t *testing.T) {
	p := newPfx(t)
	p.startKubelet()
	p.createPool("gone", cap4(1, 1, 1, 5))
	p.run()
	p.createPooled("a", "gone", 1)
	eventually(t, "a 领到 Pod", func() bool { return len(p.alloc("a")) == 1 })
	if _, err := p.e.Store.Delete("pools", "default", "gone"); err != nil {
		t.Fatal(err)
	}
	// 池没了，没有人会来回收这个沙箱的 Pod 了（池的 Pod 由垃圾回收随池清理）。沙箱的删除不能被它的 finalizer 永远卡住。
	if err := p.c().Resource("batchsandboxes").Delete(context.Background(), "default", "a"); err != nil {
		t.Fatal(err)
	}
	eventually(t, "沙箱能被删除", func() bool { o, _ := p.bs("a"); return o == nil })
}

func TestAPoolMissingFromTheCacheButPresentInTheAPIIsNotTreatedAsDeleted(t *testing.T) {
	p := newPfx(t)
	p.manual("pods", "batchsandboxes") // 池的 informer 没有启动：缓存里永远没有这个池
	p.createPool("late", cap4(0, 0, 0, 5))
	p.pr.store.Add("default/late", "a", []string{"x"})
	res, err := p.pr.Reconcile(context.Background(), controller.Request{Namespace: "default", Name: "late"})
	if err != nil {
		t.Fatal(err)
	}
	if res.RequeueAfter == 0 {
		t.Fatal("API 里还有这个池，只是缓存没看到：应该稍后重试")
	}
	if got := p.pr.store.PodsOf("default/late", "a"); len(got) != 1 {
		t.Fatalf("不能因为缓存没看到池就清掉分配表: %v", got)
	}
}

// ---- 滚动更新 ----

func TestTemplateChangeReplacesIdlePodsGraduallyAndSparesAllocatedOnes(t *testing.T) {
	p := newPfx(t)
	p.startKubelet()
	p.createPool("roll", cap4(4, 4, 4, 20), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(1) })
	p.run()
	eventually(t, "四个就绪", func() bool { return len(p.readyPoolPods("roll")) == 4 })
	p.createPooled("a", "roll", 1)
	eventually(t, "a 领到 1 个，池补足", func() bool {
		st := p.poolStatus("roll")
		return len(p.alloc("a")) == 1 && st.Available == 4 && st.Allocated == 1
	})
	mine := p.alloc("a")[0]
	oldRev := p.poolStatus("roll").Revision

	idleReady := func() int {
		n := 0
		for _, name := range p.readyPoolPods("roll") {
			if name != mine {
				n++
			}
		}
		return n
	}
	stopA := p.guard("更新期间始终至少有 bufferMin-maxUnavailable 个空闲就绪 Pod", func() string {
		if n := idleReady(); n < 3 {
			return fmt.Sprintf("空闲就绪的只剩 %d 个", n)
		}
		return ""
	})
	stopB := p.guard("已经分出去的 Pod 不受滚动更新影响", func() string {
		if o := p.pod(mine); o == nil || terminating(o) {
			return "被分走的 Pod 被删了"
		}
		return ""
	})
	p.patchPool("roll", `{"spec":{"template":{"spec":{"containers":[{"name":"main","command":["sleep","601"]}]}}}}`)
	eventually(t, "所有空闲 Pod 都换成新 revision", func() bool {
		st := p.poolStatus("roll")
		if st.Revision == oldRev || st.Available != 4 {
			return false
		}
		for _, o := range p.poolPods("roll") {
			if o.Metadata.Name != mine && !terminating(o) && o.Metadata.Labels[core.LabelPoolRevision] != st.Revision {
				return false
			}
		}
		return true
	})
	stopA()
	stopB()
	if o := p.pod(mine); o.Metadata.Labels[core.LabelPoolRevision] != oldRev {
		t.Fatal("被分走的 Pod 保持原样（旧 revision），直到沙箱用完")
	}
	eventually(t, "状态：4 个新的 + 1 个被分走的旧的", func() bool {
		st := p.poolStatus("roll")
		return st.Updated == 4 && st.Total == 5 && st.Available == 4 && st.Allocated == 1
	})
}

// ---- 沙箱一侧 ----

func TestAPooledSandboxWhosePodVanishesFailsAndIsNeverQuietlyReplaced(t *testing.T) {
	p := newPfx(t)
	p.startKubelet()
	p.createPool("lost", cap4(2, 2, 2, 10), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(10) })
	p.run()
	eventually(t, "两个就绪", func() bool { return len(p.readyPoolPods("lost")) == 2 })
	p.createPooled("a", "lost", 1)
	eventually(t, "a 领到并就绪", func() bool { return len(p.alloc("a")) == 1 && p.status("a").Ready == 1 })
	mine := p.alloc("a")
	p.forgetPod(mine[0])
	eventually(t, "a 失败", func() bool {
		st := p.status("a")
		c := st.Condition(core.BatchCondPodFailed)
		return st.Phase == core.BatchPhaseFailed && c != nil && c.Status == "True" && c.Reason == "PodLost"
	})
	// 领走的 Pod 里有这个沙箱的状态；换一个新的等于悄悄换了用户的沙箱。
	never(t, 300*time.Millisecond, "沙箱的分配被悄悄改了", func() bool { return !slices.Equal(p.alloc("a"), mine) })
	if p.status("a").Phase != core.BatchPhaseFailed {
		t.Fatal("失败是粘性的")
	}
}

func TestAPooledSandboxFollowsItsPodsWithNoOtherTrigger(t *testing.T) {
	p := newPfx(t)
	p.createPool("follow", cap4(1, 1, 1, 3), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(10) })
	p.run()
	eventually(t, "池里有 Pod", func() bool { return len(p.poolPods("follow")) >= 1 })
	p.readyUp("follow")
	p.createPooled("a", "follow", 1)
	eventually(t, "a 领到并就绪", func() bool { return len(p.alloc("a")) == 1 && p.status("a").Ready == 1 })
	mine := p.alloc("a")[0]
	// 等所有写入和延迟重入队都过去：沙箱写完状态后，如果缓存还没追上，会在 staleRetry（1 秒）之后再看一次。
	// 要等过了这一次，之后让沙箱重新汇总的才只可能是 Pod 的事件。
	time.Sleep(staleRetry + 700*time.Millisecond)
	p.setNotReady(mine)
	eventually(t, "Pod 变成没就绪，沙箱的状态跟着变", func() bool { return p.status("a").Ready == 0 })
}

func TestAPodMissingFromTheCacheButPresentInTheAPIIsNotCountedAsLost(t *testing.T) {
	p := newPfx(t).manualAll()
	p.createPool("lagpod", cap4(0, 0, 0, 5))
	p.catchUp()
	p.freeze("pods") // 之后创建的 Pod，缓存里看不到
	p.createPooled("a", "lagpod", 1)
	pod := &api.Object{Kind: "Pod", APIVersion: "v1", Metadata: api.ObjectMeta{Name: "lagpod-x1", Namespace: "default",
		Labels: map[string]string{core.LabelPoolName: "lagpod"}}}
	if err := pod.SetSpec(core.PodSpec{RestartPolicy: core.RestartNever, Containers: []core.Container{{Name: "main", Command: []string{"sleep", "1"}}}}); err != nil {
		t.Fatal(err)
	}
	if _, err := p.e.Store.Create("pods", pod); err != nil {
		t.Fatal(err)
	}
	p.bind("lagpod-x1", "n1", "10.7.0.1")
	p.makeReady("lagpod-x1")
	if _, err := p.e.Store.Patch("batchsandboxes", "default", "a", "", []byte(`{"metadata":{"annotations":{"`+core.AnnotationAllocStatus+`":"{\"pods\":[\"lagpod-x1\"],\"poolRef\":\"lagpod\"}"}}}`)); err != nil {
		t.Fatal(err)
	}
	p.catchUp()
	p.reconcile("a")
	st := p.status("a")
	if st.Phase == core.BatchPhaseFailed || st.Ready != 1 {
		t.Fatalf("Pod 只是缓存没看到，不能当成丢了: %+v", st)
	}
	o, _ := p.bs("a")
	if o.Metadata.Annotations[core.AnnotationEndpoints] != `["10.7.0.1"]` {
		t.Fatalf("endpoints: %q", o.Metadata.Annotations[core.AnnotationEndpoints])
	}
}

// ---- 压力：大量沙箱来来去去 ----

func TestManySandboxesComeAndGoWithoutLeaksOrDuplicates(t *testing.T) {
	p := newPfx(t)
	p.startKubelet()
	p.createPool("churn", cap4(3, 6, 0, 30), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(10) })
	p.run()
	stopDup := p.guard("一个 Pod 不能属于两个沙箱", func() string {
		if d := p.duplicates(); len(d) > 0 {
			return strings.Join(d, "; ")
		}
		return ""
	})
	stopCap := p.guard("池 Pod 总数不超过 PoolMax", func() string {
		if n := len(p.poolPods("churn")); n > 30 {
			return fmt.Sprintf("%d 个", n)
		}
		return ""
	})
	total := 0
	for round := 0; round < 3; round++ {
		var names []string
		for i := 0; i < 8; i++ {
			n := fmt.Sprintf("r%d-%d", round, i)
			names = append(names, n)
			p.createPooled(n, "churn", 2)
			total += 2
		}
		eventually(t, "这一轮的沙箱都领满", func() bool {
			for _, n := range names {
				if len(p.alloc(n)) != 2 {
					return false
				}
			}
			return true
		})
		used := map[string]bool{}
		for _, n := range names {
			for _, pod := range p.alloc(n) {
				used[pod] = true
			}
		}
		for _, n := range names {
			if _, err := p.e.Store.Delete("batchsandboxes", "default", n); err != nil {
				t.Fatal(err)
			}
		}
		eventually(t, "沙箱都消失，用过的 Pod 都被回收", func() bool {
			if items, _, _ := p.e.Store.List("batchsandboxes", "default", apiserver.Selector{}); len(items) != 0 {
				return false
			}
			for pod := range used {
				if p.pod(pod) != nil {
					return false
				}
			}
			return true
		})
	}
	stopDup()
	stopCap()
	eventually(t, "池回到缓冲区间，没有人占着 Pod", func() bool {
		st := p.poolStatus("churn")
		return st.Allocated == 0 && st.Available >= 3 && st.Available <= 6 && st.Total == len(p.poolPods("churn"))
	})
	s := p.pr.Stats()
	if s.Allocated != int64(total) || s.Recycled != int64(total) {
		t.Fatalf("分出 %d、回收 %d，都应该是 %d——对不上就是泄漏或者重复", s.Allocated, s.Recycled, total)
	}
}

func TestASandboxMissingFromTheCacheButAliveInTheAPIKeepsItsPods(t *testing.T) {
	p := newPfx(t)
	p.manual("pods", "pools") // 沙箱的 informer 没有启动：缓存里永远没有任何沙箱
	p.frozen["batchsandboxes"] = true
	po := p.createPool("ghost", cap4(0, 0, 0, 5))
	pod := &api.Object{Kind: "Pod", APIVersion: "v1", Metadata: api.ObjectMeta{
		Name: "ghost-x1", Namespace: "default",
		Labels:          map[string]string{core.LabelPoolName: "ghost", core.LabelPoolRevision: core.PoolRevision(template())},
		OwnerReferences: []api.OwnerReference{{APIVersion: core.PoolAPIVersion, Kind: core.PoolKind, Name: "ghost", UID: po.Metadata.UID, Controller: true}}}}
	if err := pod.SetSpec(template().Spec); err != nil {
		t.Fatal(err)
	}
	if _, err := p.e.Store.Create("pods", pod); err != nil {
		t.Fatal(err)
	}
	p.bind("ghost-x1", "n1", "10.8.0.1")
	p.makeReady("ghost-x1")
	p.createPooled("a", "ghost", 1)
	if _, err := p.e.Store.Patch("batchsandboxes", "default", "a", "", []byte(`{"metadata":{"annotations":{"`+core.AnnotationAllocStatus+`":"{\"pods\":[\"ghost-x1\"],\"poolRef\":\"ghost\"}"}}}`)); err != nil {
		t.Fatal(err)
	}
	p.mustPoolRec("ghost")
	p.mustPoolRec("ghost")
	// 缓存里没有 a，但 API 里有：不能当成孤儿把它的 Pod 删掉。
	if o := p.pod("ghost-x1"); o == nil || terminating(o) {
		t.Fatal("沙箱还活着，只是缓存没看到；它的 Pod 不能被回收")
	}
	if got := p.pr.Stats().Recycled; got != 0 {
		t.Fatalf("不该回收任何 Pod: %d", got)
	}
}

func TestAnAmbiguousCreateDoesNotCauseAnExtraPod(t *testing.T) {
	p := newPfx(t).manualAll()
	p.createPool("ac", cap4(1, 1, 1, 5), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(5) })
	p.catchUp()
	p.freeze("pods") // 创建出来的 Pod，缓存里暂时看不到
	rm := p.chaos.add(&rule{match: createPods, drop: true, left: 1})
	if _, err := p.poolRec("ac"); err == nil {
		t.Fatal("含糊失败必须作为错误报告出来")
	}
	rm()
	if n := len(p.poolPods("ac")); n != 1 {
		t.Fatalf("服务端其实已经建出来了: %d", n)
	}
	// 我们不知道那个 Pod 叫什么（名字是服务端生成的），缓存里也还没有。一小段时间内不能再补建，否则会多出一个。
	for i := 0; i < 3; i++ {
		_, _ = p.poolRec("ac")
	}
	if n := len(p.poolPods("ac")); n != 1 {
		t.Fatalf("多建了 Pod: %d", n)
	}
}

func TestCreatesAreRememberedUntilTheCacheSeesThem(t *testing.T) {
	p := newPfx(t).manualAll()
	p.createPool("mem", cap4(2, 2, 2, 10), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(5) })
	p.catchUp()
	p.freeze("pods")
	for i := 0; i < 4; i++ {
		p.mustPoolRec("mem")
	}
	if n, c := len(p.poolPods("mem")), p.pr.Stats().Creates; n != 2 || c != 2 {
		t.Fatalf("缓存里还看不到刚建的 Pod，不能再建：API 里 %d 个，发出 %d 个创建请求", n, c)
	}
}

func TestTrimmingIsRememberedUntilTheCacheSeesIt(t *testing.T) {
	p := newPfx(t).manualAll()
	p.createPool("trim2", cap4(5, 5, 5, 10), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(5) })
	p.mustPoolRec("trim2")
	eventually(t, "五个 Pod", func() bool { return len(p.poolPods("trim2")) == 5 })
	p.readyUp("trim2")
	p.catchUp()
	p.freeze("pods")
	p.patchPool("trim2", `{"spec":{"capacitySpec":{"bufferMin":2,"bufferMax":2,"poolMin":0}}}`)
	for i := 0; i < 4; i++ {
		p.mustPoolRec("trim2")
	}
	if got := p.pr.Stats().Deletes; got != 3 {
		t.Fatalf("缩 3 个就删 3 个，缓存没追上期间不能重复发：%d", got)
	}
}

func TestPoolStatusIsNotRewrittenWhenNothingChanged(t *testing.T) {
	p := newPfx(t)
	p.startKubelet()
	p.createPool("calm", cap4(2, 2, 2, 5))
	p.run()
	eventually(t, "状态稳定", func() bool { st := p.poolStatus("calm"); return st.Available == 2 && st.Total == 2 })
	time.Sleep(100 * time.Millisecond)
	before := p.pr.Stats().StatusWrites
	for i := 0; i < 5; i++ {
		p.pr.Reconcile(context.Background(), controller.Request{Namespace: "default", Name: "calm"})
	}
	never(t, 200*time.Millisecond, "状态没变却又写了", func() bool { return p.pr.Stats().StatusWrites != before })
}

func TestPoolStatusIsNotRewrittenWhileTheCacheIsStale(t *testing.T) {
	p := newPfx(t).manualAll()
	p.createPool("stale", cap4(0, 0, 0, 5))
	p.catchUp()
	p.freeze("pools") // 缓存里的池永远看不到我们接下来写的状态（在第一次写之前冻住，不留竞态）
	p.mustPoolRec("stale")
	if p.pr.Stats().StatusWrites != 1 {
		t.Fatalf("第一次应该写一次状态: %d", p.pr.Stats().StatusWrites)
	}
	for i := 0; i < 3; i++ {
		p.mustPoolRec("stale")
	}
	if got := p.pr.Stats().StatusWrites; got != 1 {
		t.Fatalf("缓存还没追上我们的写入，拿它做比较没有意义，不能重复写: %d", got)
	}
}

func TestScaleInRemovesPodsThatAreNotReadyFirstAndNeverMoreThanMaxUnavailable(t *testing.T) {
	p := newPfx(t).manualAll()
	p.createPool("si", cap4(3, 3, 3, 10), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(5) })
	p.mustPoolRec("si")
	eventually(t, "三个 Pod", func() bool { return len(p.poolPods("si")) == 3 })
	names := p.readyUp("si")
	p.setNotReady(names[1])
	p.patchPool("si", `{"spec":{"capacitySpec":{"bufferMin":1,"bufferMax":1,"poolMin":0},"maxUnavailable":1}}`)
	p.mustPoolRec("si")
	var gone []string
	for _, n := range names {
		if terminating(p.pod(n)) {
			gone = append(gone, n)
		}
	}
	// 目标是留 1 个，要缩 2 个；maxUnavailable=1，一轮只能缩 1 个——并且先缩没就绪的那个。
	if len(gone) != 1 || gone[0] != names[1] {
		t.Fatalf("这一轮应该只删没就绪的 %s，实际删了 %v", names[1], gone)
	}
}

func TestTerminatingPodsStillCountAgainstPoolMax(t *testing.T) {
	p := newPfx(t)
	k := p.startKubelet()
	p.createPool("tp", cap4(3, 3, 0, 3), func(s *core.PoolSpec) { s.MaxUnavailable = ptr(10) })
	p.run()
	eventually(t, "三个就绪", func() bool { return len(p.readyPoolPods("tp")) == 3 })
	p.createPooled("a", "tp", 1)
	eventually(t, "a 领到 1 个", func() bool { return len(p.alloc("a")) == 1 })
	k.set(func(k *autoKubelet) { k.noStop = true }) // 被删的 Pod 停得很慢，一直处于终止中
	stop := p.guard("池 Pod 总数（含终止中）不超过 PoolMax", func() string {
		if n := len(p.poolPods("tp")); n > 3 {
			return fmt.Sprintf("%d 个", n)
		}
		return ""
	})
	if err := p.c().Resource("batchsandboxes").Delete(context.Background(), "default", "a"); err != nil {
		t.Fatal(err)
	}
	used := p.alloc("a")[0]
	eventually(t, "回收的 Pod 进入终止", func() bool { return terminating(p.pod(used)) })
	never(t, 300*time.Millisecond, "终止中的 Pod 还占着资源，不能为它补建", func() bool { return len(p.poolPods("tp")) > 3 })
	stop()
	k.set(func(k *autoKubelet) { k.noStop = false })
	eventually(t, "它真的消失之后才补上", func() bool { return p.poolStatus("tp").Available == 3 && p.pod(used) == nil })
}

func TestTheFinalizerIsInPlaceBeforeTheAllocationIsRecorded(t *testing.T) {
	p := newPfx(t).manualAll()
	p.createPool("fo", cap4(1, 1, 1, 1))
	p.mustPoolRec("fo")
	eventually(t, "一个 Pod", func() bool { return len(p.poolPods("fo")) == 1 })
	p.readyUp("fo")
	p.createPooled("a", "fo", 1)
	rm := p.chaos.add(&rule{match: patchAlloc("a"), left: 1}) // 写分配记录明确失败
	if _, err := p.poolRec("fo"); err == nil {
		t.Fatal("应该报错")
	}
	rm()
	o, _ := p.bs("a")
	if !slices.Contains(o.Metadata.Finalizers, core.FinalizerPoolAllocation) {
		t.Fatalf("finalizer 必须比分配记录先到位: %v", o.Metadata.Finalizers)
	}
	if len(p.alloc("a")) != 0 {
		t.Fatal("记录不该写成")
	}
}

func sortedCopy(s []string) []string { c := slices.Clone(s); sort.Strings(c); return c }
func mustUnmarshal(t *testing.T, raw string, v any) {
	t.Helper()
	if err := jsonUnmarshal(raw, v); err != nil {
		t.Fatal(err)
	}
}

var _ = api.IsNotFound
var _ = apiserver.Selector{}
var _ = controller.Request{}
```

### 每个测试在守什么

**容量与状态**

- `TestPoolKeepsTheBufferFilledAndReportsStatus`：空池起来后补到 `bufferMin`，status 的 `Total/Available/Updated/Revision` 对得上。
- `TestPoolMinIsAFloorEvenWithoutAnyDemand`：没有任何沙箱，池也不会低于 `poolMin`。
- `TestPoolNeverExceedsPoolMaxEvenUnderHeavyDemand`：需求远超 `poolMax`，Pod 总数不超（用 Stats 里的创建数证明，不是看最终数量）。
- `TestScaleUpIsThrottledByMaxUnavailable`：任何时刻"没就绪的池 Pod"不超过 `maxUnavailable`。
- `TestExcessIdlePodsAreTrimmedToBufferMax`、`TestChangingCapacityDoesNotReplaceAnyPod`：缓冲调小只缩多余的；改容量不换 Pod。

**分配（核心）**

- `TestSandboxGetsPodsFromThePoolAndThePoolRefills`：领走后池自动补满缓冲。
- `TestEachPodGoesToExactlyOneSandbox`：多个沙箱并发抢，没有一个 Pod 被两个沙箱拿到。
- `TestFirstComeFirstServed`、`TestPartialAllocationKeepsWhatItHasAndTakesTheRestLater`：按创建时间排队；拿到一部分的先留着。
- `TestASandboxThatCanNeverBeSatisfiedDoesNotStarveTheOthers`：要 100 个、`poolMax` 才 10 的沙箱，永远 Pending，但不挡别人。
- `TestReplicasCanGrowAfterwards`：`replicas` 调大后只补差额。
- `TestOnlyReadyPodsThatAreNotTerminatingAreHandedOut`、`TestPodsOfTheCurrentRevisionAreHandedOutFirst`：没就绪、正在终止的不分；新 revision 优先。

**提交与"结果不明"**

- `TestAStaleSandboxCacheNeverCausesASecondAllocation`：沙箱缓存冻住，仍旧是旧的（没有 alloc-status），池不会因此再分一遍。
- `TestAnAmbiguousCommitFailureNeverLetsAPodGoToTwoSandboxes`：Patch 已落盘但返回错误，Pod 不会被转手。
- `TestWhenTheOutcomeCannotBeLearnedThePodsStayReserved`：连实时 GET 都失败时，Pod 继续占着。
- `TestAFailedCommitThatLeftNoRecordFreesThePodsAgain`：确认没写成功才释放。
- `TestTheFinalizerIsInPlaceBeforeTheAllocationIsRecorded`：任何时刻，有注解就一定有 finalizer。

**重启与回收**

- `TestARestartedControllerRebuildsTheAllocationTable`、`TestRecoveryRefusesToStartFromACorruptRecord`：重建；读不懂就拒绝。
- `TestDeletedSandboxPodsAreRecycledNotReusedAndTheSandboxWaitsForThem`：沙箱删除 → Pod 被删（不是回到空闲），finalizer 等 Pod 真没了才摘。
- `TestPodsStayReservedUntilTheCacheHasSeenThemLeave`、`TestAForceDeletedSandboxStillHasItsPodsRecycled`、`TestASandboxMissingFromTheCacheButAliveInTheAPIKeepsItsPods`：缓存说谎的各种方式。
- `TestDeletingThePoolReleasesSandboxesThatAreWaitingOnIt`、`TestAPoolMissingFromTheCacheButPresentInTheAPIIsNotTreatedAsDeleted`。

**滚动更新与失败**

- `TestTemplateChangeReplacesIdlePodsGraduallyAndSparesAllocatedOnes`：分批换空闲的，已领走的不动。
- `TestAPooledSandboxWhosePodVanishesFailsAndIsNeverQuietlyReplaced`、`TestAPodMissingFromTheCacheButPresentInTheAPIIsNotCountedAsLost`。

**期望值、状态、扩缩顺序**

- `TestAnAmbiguousCreateDoesNotCauseAnExtraPod`、`TestCreatesAreRememberedUntilTheCacheSeesThem`、`TestTrimmingIsRememberedUntilTheCacheSeesIt`。
- `TestPoolStatusIsNotRewrittenWhenNothingChanged`、`TestPoolStatusIsNotRewrittenWhileTheCacheIsStale`。
- `TestScaleInRemovesPodsThatAreNotReadyFirstAndNeverMoreThanMaxUnavailable`、`TestTerminatingPodsStillCountAgainstPoolMax`。

**混沌**

- `TestManySandboxesComeAndGoWithoutLeaksOrDuplicates`：几十个沙箱反复创建/删除，后台持续检查"一个 Pod 一个主人"，最后断言 `Allocated == Recycled`、没有泄漏的 Pod。

运行：

```bash
gofmt -l kube/ ; go vet ./kube/batchsandbox/ && go test -race -count=1 -v ./kube/batchsandbox/ 2>&1 | grep -E '^(--- |ok|FAIL|PASS)' | grep -v Test.*Batch
```

你应该看到（节选，时间/数字会略有出入）：

```
…（前面省略 3 行）
--- PASS: TestPackedScheduleProperties (0.01s)
--- PASS: TestAllocStore (0.00s)
--- PASS: TestNameExpectations (0.00s)
--- PASS: TestNameExpectationsDoNotCrossTalk (0.00s)
--- PASS: TestNameExpectationsTTL (0.00s)
--- PASS: TestUnknownCreateWaitsABriefGraceAndNoLonger (0.00s)
--- PASS: TestNameExpectationsAreIndependentPerKey (0.00s)
--- PASS: TestCreatesPodsFromTheTemplate (0.03s)
--- PASS: TestFinalizerIsInstalledBeforeAnyPodIsCreated (0.02s)
--- PASS: TestPoolBackedSandboxesAreLeftAlone (0.17s)
--- PASS: TestStatusAndEndpointsFollowThePods (0.16s)
--- PASS: TestStatusIsNotRewrittenWhenNothingChanged (0.28s)
--- PASS: TestScaleDownRemovesTheHighestIndexesFirst (0.27s)
--- PASS: TestMissingPodIsReplacedAtTheSameIndex (0.01s)
--- PASS: TestAGracefulDeletionDoesNotBlockOtherRepairsWhileItLasts (0.03s)
--- PASS: TestOtherObjectsAreNeverTouched (0.04s)
--- PASS: TestExpectationsPreventDuplicateCreatesUnderCacheLag (0.02s)
--- PASS: TestScaleDownUnderCacheLagDeletesEachPodOnce (0.08s)
--- PASS: TestStaleSnapshotNeverDeletesAReplacementPod (0.32s)
--- PASS: TestFailedCreateReleasesTheExpectationsOfTheRest (0.02s)
--- PASS: TestStatusIsNotRewrittenWhileTheCacheIsStale (0.32s)
--- PASS: TestAPartialScaleDownNeverLeavesAHoleInTheMiddle (0.04s)
--- PASS: TestANameTakenByAForeignObjectIsReportedAndDoesNotWedgeTheExpectations (0.01s)
--- PASS: TestExpireTimeCanBeExtended (0.26s)
--- PASS: TestDeletionWaitsForPodsToReallyDisappear (0.30s)
--- PASS: TestDeletionDoesNotTrustTheCache (0.03s)
--- PASS: TestDeletionOnlyTouchesPodsOfThisGeneration (0.02s)
--- PASS: TestAPodThatFailsWhileBeingDeletedIsNotAFailure (0.18s)
--- PASS: TestPoolKeepsTheBufferFilledAndReportsStatus (0.33s)
--- PASS: TestPoolMinIsAFloorEvenWithoutAnyDemand (0.25s)
--- PASS: TestPoolNeverExceedsPoolMaxEvenUnderHeavyDemand (0.34s)
--- PASS: TestScaleUpIsThrottledByMaxUnavailable (0.57s)
--- PASS: TestExcessIdlePodsAreTrimmedToBufferMax (0.39s)
--- PASS: TestChangingCapacityDoesNotReplaceAnyPod (0.35s)
--- PASS: TestSandboxGetsPodsFromThePoolAndThePoolRefills (0.06s)
--- PASS: TestEachPodGoesToExactlyOneSandbox (0.87s)
--- PASS: TestFirstComeFirstServed (0.04s)
--- PASS: TestPartialAllocationKeepsWhatItHasAndTakesTheRestLater (0.06s)
--- PASS: TestASandboxThatCanNeverBeSatisfiedDoesNotStarveTheOthers (0.03s)
--- PASS: TestReplicasCanGrowAfterwards (0.05s)
--- PASS: TestOnlyReadyPodsThatAreNotTerminatingAreHandedOut (0.04s)
--- PASS: TestPodsOfTheCurrentRevisionAreHandedOutFirst (0.04s)
--- PASS: TestAStaleSandboxCacheNeverCausesASecondAllocation (0.12s)
--- PASS: TestAnAmbiguousCommitFailureNeverLetsAPodGoToTwoSandboxes (0.06s)
--- PASS: TestWhenTheOutcomeCannotBeLearnedThePodsStayReserved (0.05s)
--- PASS: TestAConflictOnTheFinalizerUpdateIsRetriedWithinTheSameReconcile (0.03s)
--- PASS: TestAFailedCommitThatLeftNoRecordFreesThePodsAgain (0.03s)
--- PASS: TestARestartedControllerRebuildsTheAllocationTable (0.06s)
--- PASS: TestRecoveryRefusesToStartFromACorruptRecord (0.02s)
--- PASS: TestDeletedSandboxPodsAreRecycledNotReusedAndTheSandboxWaitsForThem (0.46s)
--- PASS: TestPodsStayReservedUntilTheCacheHasSeenThemLeave (0.12s)
--- PASS: TestAForceDeletedSandboxStillHasItsPodsRecycled (0.05s)
--- PASS: TestDeletingThePoolReleasesSandboxesThatAreWaitingOnIt (0.04s)
--- PASS: TestAPoolMissingFromTheCacheButPresentInTheAPIIsNotTreatedAsDeleted (0.01s)
--- PASS: TestTemplateChangeReplacesIdlePodsGraduallyAndSparesAllocatedOnes (0.17s)
--- PASS: TestAPooledSandboxWhosePodVanishesFailsAndIsNeverQuietlyReplaced (0.34s)
--- PASS: TestAPooledSandboxFollowsItsPodsWithNoOtherTrigger (1.73s)
--- PASS: TestAPodMissingFromTheCacheButPresentInTheAPIIsNotCountedAsLost (0.07s)
--- PASS: TestManySandboxesComeAndGoWithoutLeaksOrDuplicates (0.75s)
--- PASS: TestASandboxMissingFromTheCacheButAliveInTheAPIKeepsItsPods (0.01s)
--- PASS: TestAnAmbiguousCreateDoesNotCauseAnExtraPod (0.06s)
--- PASS: TestCreatesAreRememberedUntilTheCacheSeesThem (0.07s)
--- PASS: TestTrimmingIsRememberedUntilTheCacheSeesIt (0.10s)
--- PASS: TestPoolStatusIsNotRewrittenWhenNothingChanged (0.34s)
--- PASS: TestPoolStatusIsNotRewrittenWhileTheCacheIsStale (0.06s)
--- PASS: TestScaleInRemovesPodsThatAreNotReadyFirstAndNeverMoreThanMaxUnavailable (0.04s)
--- PASS: TestTerminatingPodsStillCountAgainstPoolMax (0.36s)
--- PASS: TestTheFinalizerIsInPlaceBeforeTheAllocationIsRecorded (0.02s)
PASS
ok  	example.com/miniosb/kube/batchsandbox	13.669s
```

## 第 6 步：端到端——真调度器、真 kubelet、真进程

三个场景：

1. 池化沙箱领到的是**已经在跑的进程**，`endpoints` 里的 IP 立即可用；沙箱结束后这些进程**真的被杀**（Pod 被删，kubelet 杀进程），池重新补出新的；
2. 过期的池化沙箱自己被删，Pod 随之回收；
3. 改模板：空闲的进程被一批批杀掉换新，**正在被使用的那个进程原封不动**（pid 不变）。

**新建 `kube/batchsandbox/pool_e2e_test.go`**

```go
package batchsandbox

import (
	"context"
	"sort"
	"sync"
	"syscall"
	"testing"
	"time"

	"example.com/miniosb/internal/kubetest"
	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/apiserver"
	"example.com/miniosb/kube/controller"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/kube/kubelet"
	"example.com/miniosb/kube/scheduler"
)

// poolStack 是真实的整条链路：apiserver + 调度器 + kubelet（真进程） + 池控制器 + BatchSandbox 控制器 + GC。
type poolStack struct {
	t    *testing.T
	e    *kubetest.Env
	rt   procRuntime
	pool *PoolReconciler
	bs   *Reconciler
}

func newPoolStack(t *testing.T) *poolStack {
	t.Helper()
	e := kubetest.New(t, 0, core.NodeResource, core.PodResource, core.LeaseResource, core.BatchSandboxResource, core.PoolResource)
	m := controller.NewManager(e.Client, controller.ManagerOptions{RetryDelay: 20 * time.Millisecond, Logf: t.Logf})
	if _, err := scheduler.New(m, scheduler.Options{RetryAfter: 100 * time.Millisecond}); err != nil {
		t.Fatal(err)
	}
	bs, _, err := Setup(m, Options{Workers: 2})
	if err != nil {
		t.Fatal(err)
	}
	pool, _, err := SetupPool(m, PoolOptions{Workers: 2})
	if err != nil {
		t.Fatal(err)
	}
	controller.NewGC(m, []controller.ResourceType{
		{Plural: "pools", Kind: core.PoolKind}, {Plural: "batchsandboxes", Kind: core.BatchSandboxKind}, {Plural: "pods", Kind: "Pod"},
	})
	s := &poolStack{t: t, e: e, pool: pool, bs: bs, rt: procRuntime{inner: kubelet.ExecRuntime{}, mu: &sync.Mutex{}, procs: map[string]kubelet.Proc{}}}
	t.Cleanup(func() {
		s.rt.mu.Lock()
		defer s.rt.mu.Unlock()
		for _, p := range s.rt.procs {
			p.Signal(syscall.SIGKILL)
		}
	})
	k, err := kubelet.New(kubelet.Options{
		NodeName: "n1", Client: e.Client, RootDir: t.TempDir(), Runtime: s.rt, Logf: t.Logf, PortLo: 45200, PortHi: 45400,
	})
	if err != nil {
		t.Fatal(err)
	}
	ctx, cancel := context.WithCancel(context.Background())
	var wg sync.WaitGroup
	wg.Add(2)
	go func() { defer wg.Done(); m.Start(ctx) }()
	go func() { defer wg.Done(); k.Run(ctx) }()
	t.Cleanup(func() { cancel(); wg.Wait() })
	return s
}

func (s *poolStack) createPool(name string, c core.PoolCapacity, command ...string) {
	s.t.Helper()
	tpl := template()
	tpl.Spec.Containers[0].Command = command
	tpl.Spec.Containers[0].ReadinessProbe = &core.Probe{Exec: []string{"true"}, PeriodMillis: 50}
	spec := core.PoolSpec{Template: tpl, Capacity: c, MaxUnavailable: ptr(10)}
	o := &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: "default"}}
	o.SetSpec(spec)
	if _, err := s.e.Client.Resource("pools").Create(context.Background(), o); err != nil {
		s.t.Fatal(err)
	}
}

func (s *poolStack) createSandbox(name, pool string, replicas int, mut ...func(*core.BatchSandboxSpec)) {
	s.t.Helper()
	spec := core.BatchSandboxSpec{Replicas: &replicas, PoolRef: pool}
	for _, m := range mut {
		m(&spec)
	}
	o := &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: "default"}}
	o.SetSpec(spec)
	if _, err := s.e.Client.Resource("batchsandboxes").Create(context.Background(), o); err != nil {
		s.t.Fatal(err)
	}
}

func (s *poolStack) poolStatus(name string) core.PoolStatus {
	o, err := s.e.Store.Get("pools", "default", name)
	if err != nil {
		return core.PoolStatus{}
	}
	p, _ := core.PoolFromObject(o)
	return p.Status
}

func (s *poolStack) sandbox(name string) (core.BatchSandboxStatus, *api.Object) {
	o, err := s.e.Store.Get("batchsandboxes", "default", name)
	if err != nil {
		return core.BatchSandboxStatus{}, nil
	}
	b, _ := core.BatchSandboxFromObject(o)
	return b.Status, o
}

func (s *poolStack) alloc(name string) []string {
	_, o := s.sandbox(name)
	if o == nil {
		return nil
	}
	a, _ := core.ParseAllocStatus(o)
	return a.Pods
}

func (s *poolStack) pids(pods ...string) map[string]int {
	out := map[string]int{}
	for _, n := range pods {
		p := s.rt.get(n)
		if p == nil {
			s.t.Fatalf("%s 没有进程", n)
		}
		out[n] = p.PID()
	}
	return out
}

func (s *poolStack) poolPodNames(pool string) []string {
	items, _, _ := s.e.Store.List("pods", "default", apiserver.Selector{})
	var out []string
	for _, o := range items {
		if o.Metadata.Labels[core.LabelPoolName] == pool {
			out = append(out, o.Metadata.Name)
		}
	}
	sort.Strings(out)
	return out
}

func TestEndToEndAPooledSandboxIsHandedRunningProcessesAndTheyAreKilledWhenItEnds(t *testing.T) {
	s := newPoolStack(t)
	s.createPool("warm", cap4(2, 2, 2, 6), "sleep", "600")
	eventually(t, "池里有 2 个真的在运行、探针通过的 Pod", func() bool { return s.poolStatus("warm").Available == 2 })
	creates := s.pool.Stats().Creates

	s.createSandbox("box", "warm", 2)
	eventually(t, "沙箱领到 2 个 Pod 并就绪", func() bool {
		st, _ := s.sandbox("box")
		return len(s.alloc("box")) == 2 && st.Ready == 2 && st.Phase == core.BatchPhaseSucceed
	})
	// 领走的时候不需要等任何东西启动——这就是预热池存在的意义。池为沙箱补货是之后的事。
	used := s.alloc("box")
	pids := s.pids(used...)
	for n, pid := range pids {
		if !alive(pid) {
			t.Fatalf("%s 的进程应该在运行", n)
		}
	}
	eventually(t, "endpoints 写好", func() bool {
		_, o := s.sandbox("box")
		return o.Metadata.Annotations[core.AnnotationEndpoints] == `["127.0.0.1","127.0.0.1"]`
	})
	eventually(t, "池补回 2 个干净的 Pod", func() bool {
		st := s.poolStatus("warm")
		return st.Available == 2 && st.Allocated == 2 && st.Total == 4
	})
	if got := s.pool.Stats().Creates - creates; got != 2 {
		t.Fatalf("领走 2 个，池应该恰好补 2 个，实际创建了 %d 个", got)
	}

	// 删除：BatchSandbox 消失的那一刻，领走的进程已经都停了，而且池里不会再出现它们。
	if err := s.e.Client.Resource("batchsandboxes").Delete(context.Background(), "default", "box"); err != nil {
		t.Fatal(err)
	}
	eventually(t, "沙箱消失", func() bool { _, o := s.sandbox("box"); return o == nil })
	for n, pid := range pids {
		if alive(pid) {
			t.Fatalf("沙箱已经消失，%s 的进程(%d)还活着——finalizer 没起作用", n, pid)
		}
	}
	eventually(t, "池回到只有 2 个空闲 Pod", func() bool {
		st := s.poolStatus("warm")
		return st.Total == 2 && st.Available == 2 && st.Allocated == 0
	})
	for _, n := range s.poolPodNames("warm") {
		if n == used[0] || n == used[1] {
			t.Fatalf("用过的 Pod %s 回到了池里", n)
		}
	}
}

func TestEndToEndAnExpiredPooledSandboxGivesItsPodsBack(t *testing.T) {
	s := newPoolStack(t)
	s.createPool("warm", cap4(1, 1, 1, 4), "sleep", "600")
	eventually(t, "1 个就绪", func() bool { return s.poolStatus("warm").Available == 1 })
	expire := time.Now().Add(1500 * time.Millisecond)
	s.createSandbox("short", "warm", 1, func(sp *core.BatchSandboxSpec) { sp.ExpireTime = &expire })
	eventually(t, "领到 Pod", func() bool { return len(s.alloc("short")) == 1 })
	pids := s.pids(s.alloc("short")...)
	// 到期：沙箱控制器删除沙箱 → 池回收 Pod → 进程被杀 → 沙箱消失。
	eventually(t, "沙箱因到期消失", func() bool { _, o := s.sandbox("short"); return o == nil })
	for n, pid := range pids {
		if alive(pid) {
			t.Fatalf("到期之后 %s 的进程还活着", n)
		}
	}
	eventually(t, "池补回干净的空闲 Pod", func() bool {
		st := s.poolStatus("warm")
		return st.Total == 1 && st.Available == 1 && st.Allocated == 0
	})
}

func TestEndToEndRollingToANewTemplateReplacesIdleProcessesAndLeavesTheBusyOneAlone(t *testing.T) {
	s := newPoolStack(t)
	s.createPool("roll", cap4(2, 2, 2, 8), "sleep", "600")
	eventually(t, "2 个就绪", func() bool { return s.poolStatus("roll").Available == 2 })
	s.createSandbox("busy", "roll", 1)
	eventually(t, "领到 Pod，池补足", func() bool {
		st := s.poolStatus("roll")
		return len(s.alloc("busy")) == 1 && st.Available == 2 && st.Total == 3 && st.Allocated == 1
	})
	mine := s.alloc("busy")[0]
	var idle []string
	for _, n := range s.poolPodNames("roll") {
		if n != mine {
			idle = append(idle, n)
		}
	}
	idlePids := s.pids(idle...)
	minePid := s.pids(mine)[mine]

	patch := []byte(`{"spec":{"template":{"spec":{"containers":[{"name":"main","command":["sleep","601"],"readinessProbe":{"exec":["true"],"periodMillis":50}}]}}}}`)
	if _, err := s.e.Client.Resource("pools").Patch(context.Background(), "default", "roll", "", patch); err != nil {
		t.Fatal(err)
	}
	eventually(t, "空闲的旧进程都被换掉，新的就绪", func() bool {
		st := s.poolStatus("roll")
		if st.Available != 2 || st.Updated != 2 {
			return false
		}
		for _, pid := range idlePids {
			if alive(pid) {
				return false
			}
		}
		return true
	})
	if !alive(minePid) {
		t.Fatal("正在被沙箱使用的进程不能被滚动更新杀掉")
	}
	if got := s.alloc("busy"); len(got) != 1 || got[0] != mine {
		t.Fatalf("沙箱的分配不该变: %v", got)
	}
}
```

运行：

```bash
go test -race -count=3 -v -run EndToEnd ./kube/batchsandbox/ 2>&1 | grep -E '^(--- |ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestEndToEndASandboxBatchComesUpScalesAndGoesAway (0.18s)
--- PASS: TestEndToEndACrashedSandboxFailsTheBatchWithoutDisturbingTheOthers (0.42s)
--- PASS: TestEndToEndAPooledSandboxIsHandedRunningProcessesAndTheyAreKilledWhenItEnds (0.20s)
--- PASS: TestEndToEndAnExpiredPooledSandboxGivesItsPodsBack (1.57s)
--- PASS: TestEndToEndRollingToANewTemplateReplacesIdleProcessesAndLeavesTheBusyOneAlone (0.19s)
--- PASS: TestEndToEndASandboxBatchComesUpScalesAndGoesAway (0.15s)
--- PASS: TestEndToEndACrashedSandboxFailsTheBatchWithoutDisturbingTheOthers (0.42s)
--- PASS: TestEndToEndAPooledSandboxIsHandedRunningProcessesAndTheyAreKilledWhenItEnds (0.19s)
--- PASS: TestEndToEndAnExpiredPooledSandboxGivesItsPodsBack (1.58s)
--- PASS: TestEndToEndRollingToANewTemplateReplacesIdleProcessesAndLeavesTheBusyOneAlone (0.19s)
--- PASS: TestEndToEndASandboxBatchComesUpScalesAndGoesAway (0.15s)
--- PASS: TestEndToEndACrashedSandboxFailsTheBatchWithoutDisturbingTheOthers (0.43s)
--- PASS: TestEndToEndAPooledSandboxIsHandedRunningProcessesAndTheyAreKilledWhenItEnds (0.20s)
--- PASS: TestEndToEndAnExpiredPooledSandboxGivesItsPodsBack (1.64s)
--- PASS: TestEndToEndRollingToANewTemplateReplacesIdleProcessesAndLeavesTheBusyOneAlone (0.22s)
PASS
ok  	example.com/miniosb/kube/batchsandbox	8.767s
```

全量回归时撞出一个**更早的课留下的抖动**：O.12 的 `TestGCDeletesDependentsWhenOwnerGone` 在 `eventually` 看到"依赖对象只剩 1 个"之后立刻断言 `gc.Deleted() == 2`——但 GC 是先发出删除请求、**返回之后**才给计数器加一，测试恰好插在两步之间就会看到 1。这又是同一类错误：用一个信号（对象数）去断言另一个信号（计数器）。改成等计数器本身。

**修改 `kube/controller/gc_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	if gc.Deleted() != 2 {
		t.Fatalf("deleted=%d", gc.Deleted())
	}
```

新：

```go
	eventually(t, 5*time.Second, "删除计数追上（计数在删除请求返回之后才加）", func() bool { return gc.Deleted() == 2 })
```

运行：

```bash
go test -race -count=1 ./kube/...
```

你应该看到（节选，时间/数字会略有出入）：

```
?   	example.com/miniosb/kube/api	[no test files]
ok  	example.com/miniosb/kube/apiserver	1.279s
ok  	example.com/miniosb/kube/batchsandbox	16.376s
ok  	example.com/miniosb/kube/client	1.057s
ok  	example.com/miniosb/kube/controller	4.852s
ok  	example.com/miniosb/kube/core	1.045s
ok  	example.com/miniosb/kube/informer	2.121s
ok  	example.com/miniosb/kube/kubelet	19.900s
ok  	example.com/miniosb/kube/nodelifecycle	4.170s
ok  	example.com/miniosb/kube/scheduler	3.212s
ok  	example.com/miniosb/kube/workqueue	1.146s
```

## 第 7 步：变异验证

52 个变异，每个都把一条保护拿掉，然后要求测试变红（必须是真正的 `--- FAIL`，编译失败不算）：

- **校验与类型**：三种容量关系、`maxUnavailable=0`、25% 不向上取整、revision 把容量参数也哈希进去（或不看标签注解）、坏记录当成空；
- **分配表与期望值**：同一个 Pod 分给两个沙箱、缺口不计、Snapshot 返回原表而不是副本、Set 追加而不是替换、删除/创建期望提前兑现、期望永不过期；
- **提交与恢复**：不恢复、恢复时吞掉坏记录、已分配数读缓存而不是内存表、提交失败就回滚、对齐不以 API 为准、脏沙箱继续分配、不挂 finalizer、finalizer 冲突不重试；
- **分配规则**：不排队、没就绪也分、不优先新 revision、永远满足不了的也参与；
- **回收**：删除中的沙箱不回收、不存在的沙箱不回收、读缓存当真相、删除一发出就释放、每次调谐重发删除、Pod 没消失就摘 finalizer、池删除后不放行等待的沙箱、缓存没有池就当池被删；
- **扩缩与滚动更新**：缓冲不夹区间、PoolMin 不是下限、不限 PoolMax / 不算终止中的 / 不限 maxUnavailable（创建与缩容各一）、缩容先删就绪的、创建/删除不记账、创建结果不明不等、缺系统标签、滚动更新一次全换 / 换掉已领走的；
- **状态**：池状态无变化也写、不等缓存追上；缓存没有 Pod 就判丢失、Pod 丢了不算失败、沙箱不监听池 Pod 的变化。

**新建 `demo/mutate-pool.sh`**

```bash
#!/usr/bin/env bash
# 变异测试（O.21）：逐个拆掉池控制器里的保护，确认对应的测试会变红。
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
  elif grep -q "\[build failed\]" "$tmp/out"; then
    echo "✗ 变异根本没编译过，这不算被抓住: $desc"; rc=1; head -3 "$tmp/out" | sed 's/^/    /'
  else
    echo "✓ 变异被抓住: $desc"
    grep -m1 -E -- "--- FAIL|panic" "$tmp/out" | sed 's/^/    /'
  fi
  rm -rf "$tmp"
}

B=batchsandbox
RECOVER='/^func (r \*PoolReconciler) ensureRecovered(/,/^}/'
GONE='/^func (r \*PoolReconciler) poolGone(/,/^}/'
RESYNC='/^func (r \*PoolReconciler) resync(/,/^}/'
REL='/^func (r \*PoolReconciler) release(/,/^}/'
ALLOC='/^func (r \*PoolReconciler) allocate(/,/^}/'
COMMIT='/^func (r \*PoolReconciler) commit(/,/^}/'
PERSIST='/^func (r \*PoolReconciler) persist(/,/^}/'
SCALE='/^func (r \*PoolReconciler) scale(/,/^}/'
STATUS='/^func (r \*PoolReconciler) writeStatus(/,/^}/'

# ---- Pool 的类型与校验（core）----
V='TestValidatePool|TestScaleMaxUnavailable|TestPoolRevision|TestParseAllocStatus'
try "bufferMin 可以大于 bufferMax" core pool.go 's|if c.BufferMin > c.BufferMax {|if false {|' "$V"
try "poolMin 可以大于 poolMax" core pool.go 's|if c.PoolMin > c.PoolMax {|if false {|' "$V"
try "bufferMin 可以大于 poolMax" core pool.go 's|if c.BufferMin > c.PoolMax {|if false {|' "$V"
try "maxUnavailable 可以是 0" core pool.go 's|if s.MaxUnavailable != nil \&\& \*s.MaxUnavailable < 1 {|if false {|' "$V"
try "默认的 25% 不向上取整" core pool.go 's|n := (desired + 3) / 4|n := desired / 4|' "$V"
try "revision 不看模板的标签和注解" core pool.go 's|raw, _ := json.Marshal(t) //|raw, _ := json.Marshal(t.Spec) //|' "$V"
try "读不懂的分配记录当成空记录" core pool.go 's|if err := json.Unmarshal(\[\]byte(raw), \&a); err != nil {|if err := json.Unmarshal([]byte(raw), \&a); false \&\& err != nil {|' "$V|TestRecovery"

# ---- 分配表、打包调度、期望值（alloc.go）----
A='TestPacked|TestAllocStore|TestNameExp|TestUnknownCreate'
try "同一个 Pod 分给两个沙箱" $B alloc.go 's|available = available\[take:\]|_ = take|' "$A"
try "缺口不计入" $B alloc.go 's|unmet += rq.Supplement - take|unmet += 0|' "$A"
try "Snapshot 返回原表而不是副本" $B alloc.go 's|out := make(map\[string\]string, len(s.pools\[pk\]))|out := s.pool(pk)|' "$A"
try "Set 追加而不是替换" $B alloc.go '/^func (s \*allocStore) Set(/,/^}/ s|if sb == sandbox {|if sb == sandbox \&\& false {|' "$A"
try "删除期望：Pod 还在也算兑现" $B alloc.go 's/if p := pods\[name\]; p == nil || p.Metadata.DeletionTimestamp != nil || now.Sub(at) > e.ttl {/if p := pods[name]; true || p == nil || p.Metadata.DeletionTimestamp != nil || now.Sub(at) > e.ttl {/' "$A"
try "创建期望：不等 Pod 出现" $B alloc.go 's|} else if _, seen := pods\[name\]; seen {|} else if _, seen := pods[name]; true \|\| seen {|' "$A"
try "期望永不过期" $B alloc.go 's|if now.Sub(at) > ttl {|if false \&\& now.Sub(at) > ttl {|' "$A"

# ---- 恢复 ----
R='TestARestarted|TestRecovery'
try "重启后不恢复分配表" $B pool.go "$RECOVER s|if r.recovered {|if true {|" "$R"
try "恢复时读不懂的记录当成空" $B pool.go "$RECOVER { /a, err := core.ParseAllocStatus(o)/,/}/ s|if err != nil {|if false \&\& err != nil {| }" "$R"

# ---- 提交与含糊失败 ----
C='TestAStaleSandboxCache|TestAnAmbiguousCommit|TestWhenTheOutcomeCannot|TestAFailedCommit|TestTheFinalizerIsInPlace'
try "已分配数读缓存里的注解而不是内存表" $B pool.go "$ALLOC s|Supplement: want - have\[so.Metadata.Name\]|Supplement: want - func() int { a, _ := core.ParseAllocStatus(so); return len(a.Pods) }()|" "$C"
try "提交失败就回滚内存（假设没写成功）" $B pool.go "$COMMIT s|r.markDirty(pk, name) //.*|r.store.Release(pk, pods...)|" "$C"
try "对齐时不以 API 里的注解为准" $B pool.go "$RESYNC s|r.store.Set(pk, name, a.Pods)|_ = a|" "$C"
try "对齐不到的沙箱照样继续分配" $B pool.go "$ALLOC s|if so.Metadata.DeletionTimestamp == nil \&\& !dirty\[so.Metadata.Name\] {|if so.Metadata.DeletionTimestamp == nil {|" "$C"
try "不挂 finalizer" $B pool.go "$PERSIST s|if slices.Contains(live.Metadata.Finalizers, core.FinalizerPoolAllocation) {|if true {|" 'TestSandboxGetsPods|TestTheFinalizerIsInPlace|TestDeletedSandbox'
try "finalizer 更新遇到冲突不重试" $B pool.go "$PERSIST s|if !api.IsConflict(err) \|\| attempt >= 4 {|if true {|" 'TestAConflictOnTheFinalizer'

# ---- 分配 ----
G='TestFirstComeFirstServed|TestOnlyReady|TestPodsOfTheCurrentRevision|TestASandboxThatCanNever|TestPartialAllocation'
try "不按创建时间排队" $B pool.go "$ALLOC s|if !ti.Equal(tj) {|if false {|" "$G"
try "没就绪的 Pod 也分" $B pool.go "$ALLOC s|if _, taken := snap\[p.Metadata.Name\]; !taken \&\& podReady(p) {|if _, taken := snap[p.Metadata.Name]; !taken {|" "$G"
try "不优先分新 revision 的 Pod" $B pool.go "$ALLOC s|if ci != cj {|if ci != cj \&\& false {|" "$G"
try "永远满足不了的沙箱也参与分配" $B pool.go "$ALLOC s|if want > pool.Spec.Capacity.PoolMax {|if false {|" "$G"

# ---- 回收 ----
D='TestDeletedSandbox|TestPodsStayReserved|TestAForceDeleted|TestASandboxMissingFromTheCache|TestManySandboxes|TestEndToEnd'
try "沙箱被删除了也不回收它的 Pod" $B pool.go "$REL s|case so.Metadata.DeletionTimestamp != nil:|case false:|" "$D"
try "消失的沙箱不当孤儿回收" $B pool.go "$REL s|case api.IsNotFound(err):|case false:|" "$D"
try "缓存里没有就当孤儿（不问 API）" $B pool.go "$REL s|case err == nil:|case false:|" "$D"
try "删除一发出就释放分配表（不等缓存看到）" $B pool.go "$REL s|r.exp.ExpectDelete(pk, name)|r.exp.ExpectDelete(pk, name); r.store.Release(pk, name)|" "$D"
try "同一个回收删除每次调谐都重发" $B pool.go "$REL s|if r.exp.HasDelete(pk, name) {|if false {|" "$D"
try "Pod 还没消失就摘 finalizer" $B pool.go "$REL s|if slices.ContainsFunc(a.Pods, func(p string) bool { return byName\[p\] != nil }) {|if false \&\& slices.ContainsFunc(a.Pods, func(p string) bool { return byName[p] != nil }) {|" "$D"
try "池被删除后不放行等待中的沙箱" $B pool.go "$GONE s|if s.Metadata.DeletionTimestamp != nil \&\& slices.Contains(s.Metadata.Finalizers, core.FinalizerPoolAllocation) {|if false {|" 'TestDeletingThePool'
try "缓存里没有池就当池被删了" $B pool.go "$GONE s|err == nil \&\& live.Metadata.DeletionTimestamp == nil {|err == nil \&\& live.Metadata.DeletionTimestamp == nil \&\& false {|" 'TestAPoolMissing'

# ---- 扩缩容与滚动更新 ----
S='TestPoolKeeps|TestPoolMin|TestPoolNeverExceeds|TestScaleUp|TestExcess|TestChanging|TestCreatesAreRemembered|TestTrimmingIs|TestAnAmbiguousCreate|TestScaleIn|TestTerminatingPods'
try "缓冲不夹在区间里（总是缩到下限）" $B pool.go "$SCALE s|desiredBuffer := min(max(readyIdle, c.BufferMin), c.BufferMax)|desiredBuffer := c.BufferMin|" "$S"
try "PoolMin 不是下限" $B pool.go "$SCALE s|desired := max(allocatedLive+unmet+desiredBuffer, c.PoolMin)|desired := allocatedLive + unmet + desiredBuffer|" "$S"
try "不限 PoolMax" $B pool.go "$SCALE s|room := max(c.PoolMax-len(owned), 0)|room := 1 << 30|" "$S"
try "PoolMax 不算正在终止的 Pod" $B pool.go "$SCALE s|room := max(c.PoolMax-len(owned), 0)|room := max(c.PoolMax-len(live), 0)|" "$S"
try "不限 maxUnavailable（扩容）" $B pool.go "$SCALE s|createCnt = max(0, min(desired-have, room, maxUnavail-starting))|createCnt = max(0, min(desired-have, room))|" "$S"
try "不限 maxUnavailable（缩容）" $B pool.go "$SCALE s|rest = rest\[:min(scaleIn, len(rest), maxUnavail)\]|rest = rest[:min(scaleIn, len(rest))]|" "$S"
try "缩容先删就绪的" $B pool.go "$SCALE { /rest, func/,/})/ s|return !ri|return ri| }" "$S"
try "创建之后不记账" $B pool.go "$SCALE s|r.exp.ExpectCreate(key, out.Metadata.Name)|_ = out|" "$S"
try "删除之后不记账" $B pool.go "$SCALE s|r.exp.ExpectDelete(key, p.Metadata.Name)|_ = p|" "$S"
try "创建结果不明时不等一等" $B pool.go "$SCALE s|if !errors.As(err, \&se) {|if !errors.As(err, \&se) \&\& false {|" "$S"
try "池 Pod 缺少系统标签" $B pool.go 's|^\tlabels\[core.LabelPoolName\] = po.Metadata.Name|\t_ = po|' 'TestPoolKeeps|TestSandboxGets'
U='TestTemplateChange|TestEndToEndRolling'
try "滚动更新一次全换" $B pool.go "$SCALE s|if budget > 0 {|if true {|" "$U"
try "滚动更新也换掉已分配的 Pod" $B pool.go "$SCALE s|if _, ok := snap\[p.Metadata.Name\]; ok {|if _, ok := snap[p.Metadata.Name]; ok \&\& p.Metadata.Labels[core.LabelPoolRevision] == rev {|" "$U"

# ---- 池状态 ----
try "状态没变化也写" $B pool.go "$STATUS s|if string(cur) == string(want) {|if string(cur) == string(want) \&\& false {|" 'TestPoolStatusIsNotRewrittenWhenNothingChanged'
try "不等缓存追上自己的写入" $B pool.go "$STATUS s|if ok, waited := r.rvExp.satisfied(key, po); !ok \&\& waited < staleTimeout {|if ok, waited := r.rvExp.satisfied(key, po); false \&\& !ok \&\& waited < staleTimeout {|" 'TestPoolStatusIsNotRewrittenWhileTheCacheIsStale'

# ---- 池化沙箱的状态（pooled.go / controller.go）----
P='TestAPooledSandboxWhosePodVanishes|TestAPodMissingFromTheCache|TestSandboxGetsPods|TestAPooledSandboxFollowsItsPods'
try "缓存里没有 Pod 就当丢了（不问 API）" $B pooled.go 's|if !ok \&\& !sticky {|if false {|' "$P"
try "Pod 丢了不算失败" $B pooled.go 's|if !hasFailure \&\& lost != "" {|if false {|' "$P"
try "沙箱不关心池里 Pod 的变化" $B controller.go 's|^\t\tWatches("pods", r.sandboxesOfPod).$|\t\tOwns("pods").|' "$P"

exit $rc
```

运行：

```bash
bash demo/mutate-pool.sh 2>&1 | grep -v '^    '
```

你应该看到（节选，时间/数字会略有出入）：

```
✓ 变异被抓住: bufferMin 可以大于 bufferMax
✓ 变异被抓住: poolMin 可以大于 poolMax
✓ 变异被抓住: bufferMin 可以大于 poolMax
✓ 变异被抓住: maxUnavailable 可以是 0
✓ 变异被抓住: 默认的 25% 不向上取整
✓ 变异被抓住: revision 不看模板的标签和注解
✓ 变异被抓住: 读不懂的分配记录当成空记录
✓ 变异被抓住: 同一个 Pod 分给两个沙箱
✓ 变异被抓住: 缺口不计入
✓ 变异被抓住: Snapshot 返回原表而不是副本
✓ 变异被抓住: Set 追加而不是替换
✓ 变异被抓住: 删除期望：Pod 还在也算兑现
✓ 变异被抓住: 创建期望：不等 Pod 出现
✓ 变异被抓住: 期望永不过期
✓ 变异被抓住: 重启后不恢复分配表
✓ 变异被抓住: 恢复时读不懂的记录当成空
✓ 变异被抓住: 已分配数读缓存里的注解而不是内存表
✓ 变异被抓住: 提交失败就回滚内存（假设没写成功）
✓ 变异被抓住: 对齐时不以 API 里的注解为准
✓ 变异被抓住: 对齐不到的沙箱照样继续分配
✓ 变异被抓住: 不挂 finalizer
✓ 变异被抓住: finalizer 更新遇到冲突不重试
✓ 变异被抓住: 不按创建时间排队
✓ 变异被抓住: 没就绪的 Pod 也分
✓ 变异被抓住: 不优先分新 revision 的 Pod
✓ 变异被抓住: 永远满足不了的沙箱也参与分配
✓ 变异被抓住: 沙箱被删除了也不回收它的 Pod
✓ 变异被抓住: 消失的沙箱不当孤儿回收
✓ 变异被抓住: 缓存里没有就当孤儿（不问 API）
✓ 变异被抓住: 删除一发出就释放分配表（不等缓存看到）
✓ 变异被抓住: 同一个回收删除每次调谐都重发
✓ 变异被抓住: Pod 还没消失就摘 finalizer
✓ 变异被抓住: 池被删除后不放行等待中的沙箱
✓ 变异被抓住: 缓存里没有池就当池被删了
✓ 变异被抓住: 缓冲不夹在区间里（总是缩到下限）
✓ 变异被抓住: PoolMin 不是下限
✓ 变异被抓住: 不限 PoolMax
✓ 变异被抓住: PoolMax 不算正在终止的 Pod
✓ 变异被抓住: 不限 maxUnavailable（扩容）
✓ 变异被抓住: 不限 maxUnavailable（缩容）
✓ 变异被抓住: 缩容先删就绪的
✓ 变异被抓住: 创建之后不记账
✓ 变异被抓住: 删除之后不记账
✓ 变异被抓住: 创建结果不明时不等一等
✓ 变异被抓住: 池 Pod 缺少系统标签
✓ 变异被抓住: 滚动更新一次全换
✓ 变异被抓住: 滚动更新也换掉已分配的 Pod
✓ 变异被抓住: 状态没变化也写
✓ 变异被抓住: 不等缓存追上自己的写入
✓ 变异被抓住: 缓存里没有 Pod 就当丢了（不问 API）
✓ 变异被抓住: Pod 丢了不算失败
✓ 变异被抓住: 沙箱不关心池里 Pod 的变化
```

## 这一课留下的缺口

1. **Pod 上没有"已分配"标记。** 分配关系只存在于分配表和沙箱的注解里。如果沙箱被强制删除（去掉 finalizer）时控制器恰好不在，领走的 Pod 没有任何标记说明它被用过，重启后会被当作空闲 Pod——可能把脏 Pod 分出去。上游同样依赖 finalizer + 注解，没有解决这个窗口；更稳的做法是给 Pod 打 `allocated-to` 标签并在分配时检查。
2. **回收策略只有 Delete。** 上游还有 `Restart`（原地重启容器后放回池），省掉重新调度/拉镜像的时间；这里没做，因为"复用"和"绝不复用"的安全性差别需要单独一课来论证。
3. **没有显式的"归还"。** 池化沙箱想提前释放 Pod，只能删除整个 BatchSandbox，不能缩 `replicas`。
4. **`replicas > poolMax` 的沙箱永远 Pending。** 有测试守着"它不挡别人"，但没有 status 条件告诉用户"你要的比池能给的多"。
5. **单写者假设。** 内存分配表要求只有一个池控制器实例在写；没有 leader election，两个实例同时跑会互相覆盖。
6. **每次沙箱更新都会触发池调谐。** 没有 predicate 过滤，只有 `poolRef`/`alloc-status`/删除标记变化才相关。规模大了会浪费。
7. **不支持百分比的 `maxUnavailable`**（上游是 IntOrString）。
8. **部分满足会占着 Pod 等剩下的。** 想要 10 个、池里暂时只有 4 个：这 4 个先被占住，别的小请求拿不到。这是"不饿死大请求"的代价；是否值得取决于业务，上游同样如此。

下一课（O.22）：ingress 代理——把外部请求按沙箱 ID 转发到沙箱 Pod 里的服务。

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 读缓存里的注解判断“谁拿了哪个 Pod” | 缓存永远比刚写的旧，会把同一个 Pod 分给两个沙箱；内存分配表才是权威 |
| 分配失败就回滚内存 | 写注解结果不明（超时/断连）时可能已成功，回滚会让别人再领走；标脏并用 API 实时注解对齐，宁可多占 |
| 回收用过的 Pod 复用 | 里面可能残留任意内容；回收 = 删除，绝不复用 |
| 删除发出就释放分配记录 | 缓存里 Pod 还在，会被重新分配；等缓存看到 Pod 消失再释放 |
| 池大小只看总数 | 已领走的 Pod 不能算空闲；缓冲（空闲且就绪）与总量要分开约束 |

## 思考题

1. （原理）为什么“每个 Pod 至多属于一个沙箱”必须由内存分配表保证，而不是靠 apiserver 的乐观锁？
2. （变形）`poolMax` 是什么保险丝？
3. （场景）怀疑出现重复分配，怎么取证？

## 艾宾浩斯复习区

**次日**：不看代码，说出分配的三条设计纪律。
**第 4 天**：手写分配表 `Allocate(sandbox, n)`/`Release(pod)`，保证并发下一个 Pod 只出现在一个沙箱名下。

- 答案要点（先自己做，再看答案）
    1. 乐观锁只能保证单对象写不冲突，而分配涉及“Pod 与 BatchSandbox 两个对象”的一致关系，且读的是滞后缓存。需要一个进程内串行化的权威表来先占位。
    2. 成本保险丝：池里 Pod 总数（含已领走的）不超过 poolMax，防止配置或 bug 无限制扩容。
    3. 对照每个 Pod 上的 owner/分配注解与 BatchSandbox 的 `alloc-status`，找到被两个沙箱同时引用的 Pod；再看那一刻控制器日志里的分配与缓存同步顺序。

> ⚠️
>
> **需核对**：教学版分配策略较简化（无亲和、无分层池）；注解名与字段按 OpenSandbox 主要语义复刻。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.20 BatchSandbox 控制器：一次声明 N 个沙箱](O.20-BatchSandbox-%E6%8E%A7%E5%88%B6%E5%99%A8%EF%BC%9A%E4%B8%80%E6%AC%A1%E5%A3%B0%E6%98%8E-N-%E4%B8%AA%E6%B2%99%E7%AE%B1.md)　｜　下一篇：[O.22 Ingress：把外部请求送进沙箱](O.22-Ingress%EF%BC%9A%E6%8A%8A%E5%A4%96%E9%83%A8%E8%AF%B7%E6%B1%82%E9%80%81%E8%BF%9B%E6%B2%99%E7%AE%B1.md)
