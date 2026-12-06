# O.20 BatchSandbox 控制器：一次声明 N 个沙箱

> 必修 ｜ 建议 180 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 180 分钟｜前置：O.13、O.14、O.15｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

OpenSandbox 自己的第一块：CRD **BatchSandbox**（`replicas`、`template`/`poolRef` 二选一、`expireTime`）。控制器语义：按模板补齐缺的 Pod、多的从最大编号删起；把 Pod 状态汇总成 `status`，把每个 Pod 的 IP 汇总成 `endpoints` 注解；到 `expireTime` 自己删自己；带 **finalizer**，等 Pod 真的没了才消失；**某个 Pod 失败整批标 Failed 并停止替换**（沙箱有状态，悄悄换新比报错更危险）。难点是缓存滞后：Expectations 第一次真正被压测。

## 为什么要有这一课（和你的工作的联系）

这是你读 OpenSandbox 控制器源码时最先要看懂的一块。“带编号的一组 Pod + 过期时间 + 不自动替换失败者”这几条语义，决定了沙箱服务的可靠性边界。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `20-o20`。
前面十课搭好了一个够用的迷你 Kubernetes。从这一课开始，我们在它上面写 **OpenSandbox 自己的东西**。第一块是 CRD `BatchSandbox`（`sandbox.opensandbox.io/v1alpha1`）：

```yaml
kind: BatchSandbox
metadata: {name: web}
spec:
  replicas: 3          # 要几个沙箱，默认 1
  template: {...}      # Pod 模板（和 poolRef 二选一）
  poolRef: pool-a      # 从预热池里分配（O.21）
  expireTime: ...      # 到点自动删除
```

它的语义很朴素：**带编号的一组 Pod**。`web-0 … web-2`，编号就是身份——和 StatefulSet 像，但有三点不同：没有顺序约束（并行创建）、没有稳定存储、多了**过期时间**和**池化分配**。控制器要做的事：

1. 按模板把缺的 Pod 补齐，多的（编号 ≥ replicas）删掉，**从最大编号删起**；
2. 把 Pod 的实际状态汇总成 `status`，把每个 Pod 的 IP 汇总成一个 annotation `sandbox.opensandbox.io/endpoints`（server 和 ingress 靠它找到沙箱）；
3. 到了 `expireTime` 自己把自己删掉；
4. 有 **finalizer**：BatchSandbox 被删除时，必须等 Pod 真的都没了才允许消失；
5. 某个 Pod 失败了，整个批次标 `Failed` 并**停止替换**——沙箱是有状态的（里面可能有用户写了一半的东西），悄悄换一个新的比报错更危险。

这个控制器的难点不在"创建 Pod"，而在**缓存是滞后的**：你刚创建的 Pod，下一次 Reconcile 时缓存里可能还没有。不处理这个，就会重复创建（`AlreadyExists` 满天飞）、或者把刚替换好的 Pod 当成"多余的"删掉。O.14 的 `Expectations` 就是为此准备的，这一课是它第一次在真实场景里被压测。

顺序：类型与校验 → 控制器 → 几十个测试（大半是在构造缓存滞后、API 报错、时钟推进） → 端到端（真 kubelet 拉起真进程） → 变异验证。

## 第 1 步：类型、状态机与校验

放在 `kube/core`，和 Pod、Node 同级。几个值得说的设计：

- **`Replicas *int`**：指针，区分"没写"（默认 1）和"写了 0"。`Desired()` 封装这个默认值，控制器里不再出现裸的 `*Replicas`。
- **名字长度上限 55**：Pod 名是 `<name>-<index>`，Pod 名最长 63（DNS label），`-` 加 3 位编号占 4，再留一些余量给 `MaxBatchReplicas=1000` 之内的所有编号。校验在**创建时**拒绝过长的名字，而不是等到创建 Pod 时才失败。
- **`template` 与 `poolRef` 二选一**，且**更新时不可变**。换模板意味着"已经跑起来的沙箱和声明对不上"，而控制器没有滚动更新语义；与其含糊，不如拒绝。`replicas` 和 `expireTime` 可变。
- **`SetCondition` 只在 status 真的变了才更新 `LastTransitionTime`**——不然每次 Reconcile 都会改写时间戳，触发一次无意义的写，再触发下一次 Reconcile，死循环。这个细节后面有一个测试专门守着。
- 模板里的 Pod spec 直接复用 O.15 的 `ValidatePod`，不另写一套。

**新建 `kube/core/batchsandbox.go`**

```go
package core

import (
	"bytes"
	"encoding/json"
	"fmt"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/apiserver"
)

// BatchSandbox 是 OpenSandbox 自己的 CRD：用一份 Pod 模板一次声明 N 个沙箱，控制器负责把它们建出来、管起来。
// 名字沿用原项目，字段是它的一个子集（任务调度、暂停/恢复留到以后）。
const (
	BatchSandboxKind       = "BatchSandbox"
	BatchSandboxAPIVersion = "sandbox.opensandbox.io/v1alpha1"

	// LabelBatchSandboxName / LabelBatchSandboxIndex 打在控制器创建的每个 Pod 上：
	// 前者用来在"缓存可能是旧的"时直接向 API 查询，后者是 Pod 在批次里的序号。
	LabelBatchSandboxName  = "batch-sandbox.sandbox.opensandbox.io/name"
	LabelBatchSandboxIndex = "batch-sandbox.sandbox.opensandbox.io/pod-index"

	// AnnotationEndpoints 是 BatchSandbox 上的注解：JSON 数组，第 i 项是第 i 个 Pod 的地址。
	// 服务端和 ingress 靠它找到沙箱，而不必自己去列 Pod。
	AnnotationEndpoints = "sandbox.opensandbox.io/endpoints"

	// FinalizerPodCleanup 保证"BatchSandbox 消失的时候，它的 Pod 已经真的没了"。
	FinalizerPodCleanup = "batch-sandbox.sandbox.opensandbox.io/pod-cleanup"

	// MaxBatchReplicas 是单个批次的副本数上限；名字长度上限留出 "-<序号>" 的位置。
	MaxBatchReplicas = 1000
	maxBatchNameLen  = 55
)

// PodTemplate 是 Pod 的模板：除了 spec，还有要打到每个 Pod 上的标签和注解。
type PodTemplate struct {
	Labels      map[string]string `json:"labels,omitempty"`
	Annotations map[string]string `json:"annotations,omitempty"`
	Spec        PodSpec           `json:"spec"`
}

// BatchSandboxSpec 是期望状态。
type BatchSandboxSpec struct {
	// Replicas 是期望的 Pod 数；缺省为 1。
	Replicas *int `json:"replicas,omitempty"`
	// PoolRef 引用一个资源池，从池里分配现成的 Pod（预热）。与 Template 互斥。
	PoolRef string `json:"poolRef,omitempty"`
	// Template 描述要直接创建的 Pod。与 PoolRef 互斥。
	Template *PodTemplate `json:"template,omitempty"`
	// ExpireTime 是绝对的过期时间：到点后整个 BatchSandbox 被删除。过去的时间意味着"马上删除"。
	ExpireTime *time.Time `json:"expireTime,omitempty"`
}

// Desired 返回期望副本数（缺省 1）。
func (s BatchSandboxSpec) Desired() int {
	if s.Replicas == nil {
		return 1
	}
	return *s.Replicas
}

// BatchSandbox 的阶段。注意 "Succeed" 是原项目的说法：它的意思是"沙箱已经可用"，不是"跑完了"。
const (
	BatchPhasePending = "Pending"
	BatchPhaseSucceed = "Succeed"
	BatchPhaseFailed  = "Failed"
)

// 条件类型。
const (
	BatchCondReady     = "Ready"
	BatchCondPodFailed = "PodFailed"
)

// BatchSandboxCondition 是一个状态条件。
type BatchSandboxCondition struct {
	Type               string     `json:"type"`
	Status             string     `json:"status"` // "True" / "False"
	Reason             string     `json:"reason,omitempty"`
	Message            string     `json:"message,omitempty"`
	LastTransitionTime *time.Time `json:"lastTransitionTime,omitempty"`
}

// BatchSandboxStatus 是观察状态，只由控制器写。
type BatchSandboxStatus struct {
	ObservedGeneration int64                   `json:"observedGeneration"`
	Replicas           int                     `json:"replicas"`  // 实际存在的 Pod 数（包括正在终止的）
	Allocated          int                     `json:"allocated"` // 已经被调度到节点上的
	Ready              int                     `json:"ready"`     // 就绪的
	Phase              string                  `json:"phase,omitempty"`
	Conditions         []BatchSandboxCondition `json:"conditions"`
}

// Condition 按类型查找条件。
func (s BatchSandboxStatus) Condition(t string) *BatchSandboxCondition {
	for i := range s.Conditions {
		if s.Conditions[i].Type == t {
			return &s.Conditions[i]
		}
	}
	return nil
}

// SetCondition 设置条件。只有 status 真的变了才更新 lastTransitionTime——否则每次调谐都会改它，
// 状态就永远"有变化"，白白产生写请求和事件。
func (s *BatchSandboxStatus) SetCondition(t, status, reason, message string, now time.Time) {
	for i := range s.Conditions {
		c := &s.Conditions[i]
		if c.Type != t {
			continue
		}
		if c.Status != status {
			ts := now
			c.LastTransitionTime = &ts
		}
		c.Status, c.Reason, c.Message = status, reason, message
		return
	}
	ts := now
	s.Conditions = append(s.Conditions, BatchSandboxCondition{Type: t, Status: status, Reason: reason, Message: message, LastTransitionTime: &ts})
}

// BatchSandbox 是类型化的视图。
type BatchSandbox struct {
	Meta   api.ObjectMeta
	Spec   BatchSandboxSpec
	Status BatchSandboxStatus
}

// BatchSandboxFromObject 把通用对象解码成 BatchSandbox。
func BatchSandboxFromObject(o *api.Object) (*BatchSandbox, error) {
	b := &BatchSandbox{Meta: o.Metadata}
	if err := o.DecodeSpec(&b.Spec); err != nil {
		return nil, err
	}
	if err := o.DecodeStatus(&b.Status); err != nil {
		return nil, err
	}
	return b, nil
}

// ValidateBatchSandbox 校验创建与更新。
//
// 创建：副本数在范围内；名字够短（Pod 名字是 "<名字>-<序号>"）；Template 与 PoolRef 恰好有一个；
// 模板里的 Pod 规格本身合法——否则控制器会永远在创建一个注定被拒绝的 Pod。
// 更新：只允许改副本数和过期时间。模板和池引用不可变——控制器只会补建缺失的 Pod，不做滚动更新；
// 允许改模板，就会得到"同一个批次里新旧两种 Pod 混着"的状态，而且没有任何东西会去收敛它。
func ValidateBatchSandbox(next, old *api.Object) error {
	var s BatchSandboxSpec
	if err := json.Unmarshal(next.Spec, &s); err != nil {
		return fmt.Errorf("spec: %v", err)
	}
	if r := s.Desired(); r < 0 || r > MaxBatchReplicas {
		return fmt.Errorf("spec.replicas must be between 0 and %d, got %d", MaxBatchReplicas, r)
	}
	if len(next.Metadata.Name) > maxBatchNameLen {
		return fmt.Errorf("metadata.name must be at most %d characters (pod names are <name>-<index>)", maxBatchNameLen)
	}
	switch {
	case s.Template != nil && s.PoolRef != "":
		return fmt.Errorf("spec.template and spec.poolRef are mutually exclusive")
	case s.Template == nil && s.PoolRef == "":
		return fmt.Errorf("one of spec.template or spec.poolRef is required")
	}
	if s.Template != nil {
		raw, _ := json.Marshal(s.Template.Spec)
		if err := ValidatePod(&api.Object{Spec: raw}, nil); err != nil {
			return fmt.Errorf("spec.template: %v", err)
		}
	}
	if old == nil {
		return nil
	}
	var os BatchSandboxSpec
	if err := json.Unmarshal(old.Spec, &os); err != nil {
		return err
	}
	if os.PoolRef != s.PoolRef {
		return fmt.Errorf("spec.poolRef: field is immutable")
	}
	a, _ := json.Marshal(os.Template)
	b, _ := json.Marshal(s.Template)
	if !bytes.Equal(a, b) {
		return fmt.Errorf("spec.template: field is immutable (delete and recreate the BatchSandbox to change it)")
	}
	return nil
}

// BatchSandboxResource 是 BatchSandbox 的注册信息。
var BatchSandboxResource = apiserver.Resource{
	Plural: "batchsandboxes", Kind: BatchSandboxKind, APIVersion: BatchSandboxAPIVersion, Validate: ValidateBatchSandbox,
}
```

**新建 `kube/core/batchsandbox_validate_test.go`**

```go
package core

import (
	"strings"
	"testing"
	"time"

	"example.com/miniosb/kube/api"
)

func bsObj(name string, spec BatchSandboxSpec) *api.Object {
	o := &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: "default"}}
	if err := o.SetSpec(spec); err != nil {
		panic(err)
	}
	return o
}

func okTemplate() *PodTemplate {
	return &PodTemplate{Spec: PodSpec{Containers: []Container{{Name: "main", Command: []string{"sleep", "600"}}}}}
}

func ptrT any *T { return &v }

func TestValidateBatchSandboxCreate(t *testing.T) {
	cases := []struct {
		name string
		obj  *api.Object
		want string // 空表示应当通过；否则是错误信息里应当出现的片段
	}{
		{"最小合法", bsObj("a", BatchSandboxSpec{Template: okTemplate()}), ""},
		{"零副本合法（暂时不要任何沙箱）", bsObj("a", BatchSandboxSpec{Replicas: ptr(0), Template: okTemplate()}), ""},
		{"池引用也合法", bsObj("a", BatchSandboxSpec{PoolRef: "p"}), ""},
		{"过去的过期时间合法（意思是马上删）", bsObj("a", BatchSandboxSpec{Template: okTemplate(), ExpireTime: ptr(time.Unix(1, 0))}), ""},
		{"负副本数", bsObj("a", BatchSandboxSpec{Replicas: ptr(-1), Template: okTemplate()}), "replicas"},
		{"副本数超上限", bsObj("a", BatchSandboxSpec{Replicas: ptr(MaxBatchReplicas + 1), Template: okTemplate()}), "replicas"},
		{"上限本身合法", bsObj("a", BatchSandboxSpec{Replicas: ptr(MaxBatchReplicas), Template: okTemplate()}), ""},
		{"模板和池互斥", bsObj("a", BatchSandboxSpec{Template: okTemplate(), PoolRef: "p"}), "mutually exclusive"},
		{"两个都没有", bsObj("a", BatchSandboxSpec{}), "required"},
		{"名字太长", bsObj(strings.Repeat("x", maxBatchNameLen+1), BatchSandboxSpec{Template: okTemplate()}), "metadata.name"},
		{"名字刚好够长", bsObj(strings.Repeat("x", maxBatchNameLen), BatchSandboxSpec{Template: okTemplate()}), ""},
		{"模板里没有容器", bsObj("a", BatchSandboxSpec{Template: &PodTemplate{}}), "spec.template"},
		{"模板里的探针引用了不存在的端口", bsObj("a", BatchSandboxSpec{Template: &PodTemplate{Spec: PodSpec{Containers: []Container{
			{Name: "m", Command: []string{"x"}, ReadinessProbe: &Probe{TCPPort: "nope"}}}}}}), "undeclared port"},
	}
	for _, c := range cases {
		err := ValidateBatchSandbox(c.obj, nil)
		switch {
		case c.want == "" && err != nil:
			t.Errorf("%s: 不该被拒绝: %v", c.name, err)
		case c.want != "" && (err == nil || !strings.Contains(err.Error(), c.want)):
			t.Errorf("%s: 应该被拒绝并提到 %q，实际: %v", c.name, c.want, err)
		}
	}
}

func TestValidateBatchSandboxUpdate(t *testing.T) {
	old := bsObj("a", BatchSandboxSpec{Replicas: ptr(2), Template: okTemplate()})
	// 副本数和过期时间可以改。
	if err := ValidateBatchSandbox(bsObj("a", BatchSandboxSpec{Replicas: ptr(5), Template: okTemplate(), ExpireTime: ptr(time.Now())}), old); err != nil {
		t.Errorf("改副本数/过期时间应该允许: %v", err)
	}
	// 模板不可变。
	changed := okTemplate()
	changed.Spec.Containers[0].Command = []string{"sleep", "1"}
	if err := ValidateBatchSandbox(bsObj("a", BatchSandboxSpec{Replicas: ptr(2), Template: changed}), old); err == nil || !strings.Contains(err.Error(), "immutable") {
		t.Errorf("改模板应该被拒绝: %v", err)
	}
	// 标签也是模板的一部分。
	labeled := okTemplate()
	labeled.Labels = map[string]string{"k": "v"}
	if err := ValidateBatchSandbox(bsObj("a", BatchSandboxSpec{Replicas: ptr(2), Template: labeled}), old); err == nil {
		t.Error("改模板标签也应该被拒绝")
	}
	// 池引用不可变。
	pooled := bsObj("p", BatchSandboxSpec{PoolRef: "p1"})
	if err := ValidateBatchSandbox(bsObj("p", BatchSandboxSpec{PoolRef: "p2"}), pooled); err == nil || !strings.Contains(err.Error(), "poolRef") {
		t.Errorf("改 poolRef 应该被拒绝: %v", err)
	}
}

func TestBatchSandboxConditions(t *testing.T) {
	t0 := time.Unix(1000, 0)
	var s BatchSandboxStatus
	s.SetCondition(BatchCondReady, "False", "Creating", "x", t0)
	c := s.Condition(BatchCondReady)
	if c == nil || !c.LastTransitionTime.Equal(t0) {
		t.Fatalf("新条件应该记下时间: %+v", c)
	}
	// 同一个 status、不同的原因：时间不能动。
	s.SetCondition(BatchCondReady, "False", "StillCreating", "y", t0.Add(time.Minute))
	if c := s.Condition(BatchCondReady); !c.LastTransitionTime.Equal(t0) || c.Reason != "StillCreating" {
		t.Fatalf("status 没变，lastTransitionTime 不该变: %+v", c)
	}
	// status 变了：时间更新。
	s.SetCondition(BatchCondReady, "True", "PodsReady", "", t0.Add(2*time.Minute))
	if c := s.Condition(BatchCondReady); !c.LastTransitionTime.Equal(t0.Add(2 * time.Minute)) {
		t.Fatalf("status 变了，应该更新 lastTransitionTime: %+v", c)
	}
	if len(s.Conditions) != 1 {
		t.Fatalf("同类型条件只能有一个: %+v", s.Conditions)
	}
	if s.Condition("Nope") != nil {
		t.Fatal("不存在的条件应返回 nil")
	}
}
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/core/ && go test -race -count=1 -v -run 'BatchSandbox' ./kube/core/
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestValidateBatchSandboxCreate
--- PASS: TestValidateBatchSandboxCreate (0.00s)
=== RUN   TestValidateBatchSandboxUpdate
--- PASS: TestValidateBatchSandboxUpdate (0.00s)
=== RUN   TestBatchSandboxConditions
--- PASS: TestBatchSandboxConditions (0.00s)
PASS
ok  	example.com/miniosb/kube/core	1.034s
```

## 第 2 步：控制器

`Reconcile` 的结构是一条**自上而下的闸门链**，每一道闸门只处理一种情形，处理完就 `return`：

1. 对象不存在 → 忘掉它的期望值；
2. 正在被删除（`DeletionTimestamp`）→ `reconcileDeletion`；
3. 已过期 → 直接删；没过期 → 把"距离到期还有多久"放进 `RequeueAfter`，到点自己醒来，不依赖任何对象变化；
4. 有 `poolRef` → 不是这一课的事，原样放过（O.21）；
5. 确保 finalizer 已装上——**先装 finalizer，再创建第一个 Pod**，否则在两步之间被删除会漏掉清理；
6. **resourceVersion 闸门**：上一次写 status 之后，缓存必须已经看到这次写入，才继续（否则下面的计算基于旧快照，会把旧值写回去）；
7. 列出自己的 Pod（用 `IndexControllerUID` 索引，不是全表扫描），按编号**数值**排序（`web-10` 排在 `web-2` 之后，字符串排序会错）；
8. 判断失败：一旦出现失败的 Pod，`PodFailed` 条件写进 status 并且**粘住**（sticky）——之后即使那个 Pod 被人删了，也不再补位；
9. 没失败、且期望值已满足 → `scale`；
10. 计算并写入 `status`，写入 `endpoints`。

`scale` 里有四个要点，每个都有测试守着：

- **先登记期望值，再动手**：`exp.Expect(key, 要创建几个, 要删除几个)`，然后逐个操作。每观察到一次创建/删除就递减。期望值没清零之前，下一次 Reconcile 不会再 `scale`，所以缓存再滞后也不会重复创建。
- **删除用 UID 前提**（`DeleteWithUID`）：只删"我看到的那一个"。如果它在这期间被替换成了同名新 Pod，删除失败而不是误伤。
- **出错时释放没执行的那部分期望值**。创建第 3 个失败了，第 4、5 个根本没发请求，它们的期望值永远不会被"观察到"——不释放，这个 BatchSandbox 就永远卡在"等待期望值"。
- **`AlreadyExists` 当作"已经有了"处理**：记一次冲突、`CreationObserved`、继续后面的。但名字被一个**外来对象**占了（不属于我们）要报告出来，而不是默默当成自己的。

还有一个容易漏的点：**优雅删除**。Pod 被删除后有宽限期，`deletionTimestamp` 已经有了但对象还在。"创建/删除期望值"是靠观察 Add/Delete 事件递减的，而优雅删除期间 Delete 事件要很久以后才来，期望值就一直挂着，整个批次被冻住。所以 `Setup` 里额外挂了一个 Pod 的 Update 处理器：看到 `deletionTimestamp` 第一次出现，就算"删除已被观察到"。它必须在 `Complete()` **之前**注册。

**新建 `kube/batchsandbox/controller.go`**

```go
// Package batchsandbox 实现 BatchSandbox 控制器：把"我要 N 个沙箱"变成 N 个 Pod，并把它们的状态汇总回来。
package batchsandbox

import (
	"context"
	"encoding/json"
	"fmt"
	"slices"
	"sort"
	"strconv"
	"strings"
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
	// IndexControllerUID 是 Pod 上按"控制器 UID"建的索引名。
	IndexControllerUID = "controllerUID"

	deletionRetry = 3 * time.Second // 等 Pod 真正消失期间的兜底轮询；正常情况下 Pod 的删除事件会更早唤醒我们
	staleRetry    = time.Second     // 缓存比我们刚写的内容旧时，等多久再看
	staleTimeout  = 10 * time.Second
)

// Options 配置控制器。
type Options struct {
	Clock        workqueue.Clock
	Workers      int                      // 并发调谐数，默认 2
	Expectations *controller.Expectations // 默认用 Clock 新建一个
}

// Stats 是发送方计数器。测试靠它们证明"没有多余的请求"——只看结果的话，多余的请求常常因为幂等而无声无息。
type Stats struct {
	Creates         int64 // 发出的 Pod 创建请求
	CreateConflicts int64 // 其中因为名字已存在而被拒绝的
	Deletes         int64 // 发出的 Pod 删除请求
	StatusWrites    int64
	EndpointWrites  int64
	Expired         int64 // 因为到期而发起删除的 BatchSandbox 数
}

// Reconciler 是 BatchSandbox 控制器。
type Reconciler struct {
	c     *client.Client
	bs    *informer.Informer
	pods  *informer.Informer
	exp   *controller.Expectations
	rvExp *rvExpectations
	clock workqueue.Clock

	creates, conflicts, deletes, statusWrites, endpointWrites, expired atomic.Int64
}

// Setup 创建控制器并注册到 Manager。
func Setup(m *controller.Manager, opt Options) (*Reconciler, *controller.Controller, error) {
	if opt.Clock == nil {
		opt.Clock = workqueue.RealClock()
	}
	if opt.Workers == 0 {
		opt.Workers = 2
	}
	if opt.Expectations == nil {
		opt.Expectations = controller.NewExpectations(opt.Clock)
	}
	r := &Reconciler{
		c: m.Client(), bs: m.Informer("batchsandboxes"), pods: m.Informer("pods"),
		exp: opt.Expectations, rvExp: newRVExpectations(opt.Clock), clock: opt.Clock,
	}
	r.pods.AddIndexer(IndexControllerUID, informer.ControllerUIDIndex) // 重复注册返回错误，忽略即可
	// 优雅删除不会产生"删除"事件：Pod 只是多了 deletionTimestamp，要等 kubelet 停掉进程之后才真正消失，可能是几十秒之后。
	// 如果只在对象真正消失时才抵消"我发起了一次删除"，这几十秒里期望值一直不满足，控制器对这个批次什么决定都做不了。
	// 看到 deletionTimestamp 就算观察到了删除。（Builder 的 Delete 事件之后还会再抵消一次，期望值只会变得更负，无害。）
	// 必须在 Complete 之前注册：同一个 informer 的处理器按注册顺序依次调用，先抵消，Builder 的处理器才入队。
	r.pods.AddHandler(informer.HandlerFuncs{
		Update: func(old, cur *api.Object) {
			if old.Metadata.DeletionTimestamp != nil || cur.Metadata.DeletionTimestamp == nil {
				return
			}
			if ref := cur.Metadata.ControllerOf(); ref != nil && ref.Kind == core.BatchSandboxKind {
				r.exp.DeletionObserved(controller.Request{Namespace: cur.Metadata.Namespace, Name: ref.Name}.String())
			}
		},
	})
	ctl, err := controller.NewBuilder(m, "batchsandbox").
		For("batchsandboxes", core.BatchSandboxKind).Owns("pods").
		Workers(opt.Workers).Clock(opt.Clock).Expect(opt.Expectations).Complete(r)
	if err != nil {
		return nil, nil, err
	}
	return r, ctl, nil
}

// Stats 返回计数器快照。
func (r *Reconciler) Stats() Stats {
	return Stats{
		Creates: r.creates.Load(), CreateConflicts: r.conflicts.Load(), Deletes: r.deletes.Load(),
		StatusWrites: r.statusWrites.Load(), EndpointWrites: r.endpointWrites.Load(), Expired: r.expired.Load(),
	}
}

// Reconcile 把一个 BatchSandbox 向期望状态推进一步。
func (r *Reconciler) Reconcile(ctx context.Context, req controller.Request) (controller.Result, error) {
	key := req.String()
	o, ok := r.bs.Get(req.Namespace, req.Name)
	if !ok {
		r.exp.Forget(key)
		r.rvExp.forget(key)
		return controller.Result{}, nil
	}
	b, err := core.BatchSandboxFromObject(o)
	if err != nil {
		return controller.Result{}, err
	}
	if o.Metadata.DeletionTimestamp != nil {
		return r.reconcileDeletion(ctx, o)
	}

	// ---- 到期 ----
	now := r.clock.Now()
	var untilExpire time.Duration
	if e := b.Spec.ExpireTime; e != nil {
		if !e.After(now) {
			r.expired.Add(1)
			err := r.c.Resource("batchsandboxes").DeleteWithUID(ctx, o.Metadata.Namespace, o.Metadata.Name, o.Metadata.UID)
			return controller.Result{}, ignoreGone(err)
		}
		untilExpire = e.Sub(now) // 到点自己醒来，不依赖任何事件
	}
	result := controller.Result{RequeueAfter: untilExpire}

	if b.Spec.PoolRef != "" {
		return result, nil // 池化的沙箱由 Pool 分配 Pod（O.21），这里不创建
	}

	// ---- finalizer：先挂上，再创建 Pod ----
	// 顺序很重要：如果先建 Pod 再挂 finalizer，两步之间用户删除了 BatchSandbox，它就会立刻消失，Pod 成了孤儿。
	if !slices.Contains(o.Metadata.Finalizers, core.FinalizerPodCleanup) {
		upd := o.DeepCopy()
		upd.Metadata.Finalizers = append(upd.Metadata.Finalizers, core.FinalizerPodCleanup)
		_, err := r.c.Resource("batchsandboxes").Update(ctx, upd)
		return result, err // 冲突就让队列退避重试；成功之后 Update 事件会再次触发调谐
	}

	// ---- 缓存比我们自己的写入还旧？----
	// 后面的每一个决定（要不要写 status、批次是不是已经失败了）都建立在缓存里的 BatchSandbox 之上。
	// 如果缓存还没有追上我们上一次的写入，它描述的是一个已经过去的世界：基于它算出来的"变化"是假的，
	// 更糟的是，"批次已经失败"这个粘性结论还没有出现在缓存里，我们会把失败的批次当成缺 Pod 而去补建。
	if satisfied, waited := r.rvExp.satisfied(key, o); !satisfied && waited < staleTimeout {
		result.RequeueAfter = minPositive(result.RequeueAfter, staleRetry)
		return result, nil
	}

	owned, err := r.pods.ByIndex(IndexControllerUID, o.Metadata.UID)
	if err != nil {
		return result, err
	}
	pods := make([]*api.Object, 0, len(owned))
	for _, p := range owned {
		if p.Metadata.Namespace == o.Metadata.Namespace {
			pods = append(pods, p)
		}
	}
	sort.Slice(pods, func(i, j int) bool { return podSortKey(pods[i]) < podSortKey(pods[j]) })

	// ---- 失败检测：一旦有 Pod 失败，批次进入 Failed，而且是粘性的 ----
	failed := b.Status.Condition(core.BatchCondPodFailed)
	sticky := failed != nil && failed.Status == "True"
	reason, msg, hasFailure := podFailure(pods)

	// ---- 扩缩容 ----
	var scaleErr error
	if !sticky && !hasFailure {
		if !r.exp.Satisfied(key) {
			// 之前发起的创建/删除，缓存里还没看全。这时候再决策，就是拿旧世界做判断——会重复创建。
			// 不需要定时重试：Pod 的事件到来时会抵消期望值，并且触发新的调谐。
		} else {
			scaleErr = r.scale(ctx, o, b, pods)
		}
	}

	// ---- 状态与 endpoints ----
	st := r.computeStatus(o, b, pods, sticky, hasFailure, reason, msg, now)
	if err := r.writeStatus(ctx, o, b, st); err != nil && scaleErr == nil {
		scaleErr = err
	}
	if err := r.writeEndpoints(ctx, o, pods); err != nil && scaleErr == nil {
		scaleErr = err
	}
	return result, scaleErr
}

// ---- 扩缩容 ----

func (r *Reconciler) scale(ctx context.Context, o *api.Object, b *core.BatchSandbox, pods []*api.Object) error {
	key := controller.RequestFor(o).String()
	desired := b.Spec.Desired()
	byIdx := map[int]*api.Object{}
	for _, p := range pods {
		if idx, ok := podIndex(p); ok {
			byIdx[idx] = p
		}
	}
	var missing []int
	for i := 0; i < desired; i++ {
		// 正在终止的 Pod 也算"在"：名字被它占着，这时候创建只会得到 AlreadyExists。
		// 等它真正消失，Pod 的删除事件会唤醒我们，那时再补。
		if _, ok := byIdx[i]; !ok {
			missing = append(missing, i)
		}
	}
	var extra []*api.Object
	for idx, p := range byIdx {
		if idx >= desired && p.Metadata.DeletionTimestamp == nil {
			extra = append(extra, p)
		}
	}
	sort.Slice(extra, func(i, j int) bool { return podSortKey(extra[i]) > podSortKey(extra[j]) }) // 序号大的先走
	if len(missing) == 0 && len(extra) == 0 {
		return nil
	}

	// 先记账，再动手：记账晚于动手，事件可能先于记账到达，期望值就永远抵消不掉。
	r.exp.Expect(key, len(missing), len(extra))
	res := r.c.Resource("pods")
	var taken error
	for n, idx := range missing {
		pod, err := newPod(o, b, idx)
		if err == nil {
			r.creates.Add(1)
			_, err = res.Create(ctx, pod)
		}
		switch {
		case err == nil:
		case api.IsAlreadyExists(err):
			// 名字被占了：要么缓存落后了（那个 Pod 是我们的，Add 事件迟早会来），要么是个不属于我们的对象（永远不会有事件）。
			// 无法区分，所以按"没有事件"处理——最坏是期望值多减一次，提前满足，下一轮再撞一次 AlreadyExists，无害。
			r.conflicts.Add(1)
			r.exp.CreationObserved(key)
			taken = err
		default:
			// 创建没有成功，就不会有"Pod 出现了"的事件来抵消它；没来得及尝试的也一样。
			// 不替它们抵消，期望值会一直不满足，直到 5 分钟的兜底超时。
			r.exp.CreationObserved(key)
			for range missing[n+1:] {
				r.exp.CreationObserved(key)
			}
			for range extra {
				r.exp.DeletionObserved(key)
			}
			return err
		}
	}
	for n, p := range extra {
		r.deletes.Add(1)
		err := res.DeleteWithUID(ctx, p.Metadata.Namespace, p.Metadata.Name, p.Metadata.UID)
		if err == nil {
			continue
		}
		r.exp.DeletionObserved(key) // 没有删成，就不会有删除事件
		if !gone(err) {
			for range extra[n+1:] {
				r.exp.DeletionObserved(key)
			}
			return err
		}
	}
	return taken // 让队列带着退避重试：要么缓存追上了，要么这个冲突需要人来看
}

// newPod 用模板生成第 idx 个 Pod。名字是确定的 "<名字>-<序号>"：重复创建会得到 AlreadyExists 而不是多出一个 Pod。
func newPod(o *api.Object, b *core.BatchSandbox, idx int) (*api.Object, error) {
	t := b.Spec.Template
	labels := map[string]string{}
	for k, v := range t.Labels {
		labels[k] = v
	}
	labels[core.LabelBatchSandboxName] = o.Metadata.Name // 系统标签最后写，模板覆盖不了
	labels[core.LabelBatchSandboxIndex] = strconv.Itoa(idx)
	ann := map[string]string{}
	for k, v := range t.Annotations {
		ann[k] = v
	}
	pod := &api.Object{Kind: "Pod", APIVersion: "v1", Metadata: api.ObjectMeta{
		Name: fmt.Sprintf("%s-%d", o.Metadata.Name, idx), Namespace: o.Metadata.Namespace,
		Labels: labels, Annotations: ann,
		OwnerReferences: []api.OwnerReference{{
			APIVersion: core.BatchSandboxAPIVersion, Kind: core.BatchSandboxKind,
			Name: o.Metadata.Name, UID: o.Metadata.UID, Controller: true,
		}},
	}}
	if err := pod.SetSpec(t.Spec); err != nil {
		return nil, err
	}
	return pod, nil
}

// podIndex 取 Pod 的序号：优先看标签，其次看名字的后缀。两者都解析不了的 Pod 我们不认识，也就不碰它。
func podIndex(p *api.Object) (int, bool) {
	if v := p.Metadata.Labels[core.LabelBatchSandboxIndex]; v != "" {
		n, err := strconv.Atoi(v)
		return n, err == nil && n >= 0
	}
	i := strings.LastIndexByte(p.Metadata.Name, '-')
	if i < 0 {
		return 0, false
	}
	n, err := strconv.Atoi(p.Metadata.Name[i+1:])
	return n, err == nil && n >= 0
}

// podSortKey 让 Pod 按序号的数值（不是字典序）排序："x-10" 应该在 "x-9" 后面。
func podSortKey(p *api.Object) string {
	idx, ok := podIndex(p)
	if !ok {
		return "~" + p.Metadata.Name
	}
	return fmt.Sprintf("%08d", idx)
}

// ---- 状态 ----

func podSpecNode(p *api.Object) string {
	var s core.PodSpec
	if p.DecodeSpec(&s) != nil {
		return ""
	}
	return s.NodeName
}

func podStatus(p *api.Object) core.PodStatus {
	var s core.PodStatus
	p.DecodeStatus(&s)
	return s
}

// podFailure 报告是否有 Pod 终结于失败：Phase=Failed，并且不是正在被删除的（删除过程中被信号杀掉的容器会留下非零退出码，那不算故障）。
func podFailure(pods []*api.Object) (reason, msg string, failed bool) {
	for _, p := range pods {
		if p.Metadata.DeletionTimestamp != nil {
			continue
		}
		if st := podStatus(p); st.Phase == core.PhaseFailed {
			msg = fmt.Sprintf("pod %s entered Failed phase", p.Metadata.Name)
			if st.Reason != "" {
				msg += " (" + st.Reason + ")"
			}
			return "PodFailed", msg, true
		}
	}
	return "", "", false
}

func (r *Reconciler) computeStatus(o *api.Object, b *core.BatchSandbox, pods []*api.Object, sticky, hasFailure bool, reason, msg string, now time.Time) core.BatchSandboxStatus {
	st := b.Status
	st.Conditions = append([]core.BatchSandboxCondition{}, b.Status.Conditions...)
	st.ObservedGeneration = o.Metadata.Generation
	st.Replicas, st.Allocated, st.Ready = len(pods), 0, 0
	for _, p := range pods {
		if podSpecNode(p) != "" {
			st.Allocated++
		}
		if ps := podStatus(p); p.Metadata.DeletionTimestamp == nil && ps.Phase == core.PhaseRunning && ps.Ready() {
			st.Ready++
		}
	}
	switch {
	case sticky || hasFailure:
		if hasFailure && !sticky {
			st.SetCondition(core.BatchCondPodFailed, "True", reason, msg, now)
		}
		st.Phase = core.BatchPhaseFailed
		st.SetCondition(core.BatchCondReady, "False", "Failed", "Sandbox is unavailable", now)
	case st.Ready > 0:
		// 原项目的语义：只要有一个 Pod 就绪，批次就算"可用"——服务端按 Pod 取 endpoint，不必等全部。
		st.Phase = core.BatchPhaseSucceed
		st.SetCondition(core.BatchCondReady, "True", "PodsReady", "Sandbox is running", now)
	default:
		st.Phase = core.BatchPhasePending
		st.SetCondition(core.BatchCondReady, "False", "Creating", "Sandbox is being created", now)
	}
	return st
}

func (r *Reconciler) writeStatus(ctx context.Context, o *api.Object, b *core.BatchSandbox, st core.BatchSandboxStatus) error {
	cur, _ := json.Marshal(b.Status)
	want, _ := json.Marshal(st)
	if string(cur) == string(want) {
		return nil // 内容没变就不写：写一次 status 会唤醒所有观察者
	}
	patch, _ := json.Marshal(map[string]any{"status": st})
	r.statusWrites.Add(1)
	// 用 merge patch 而不是带版本号的 Update：status 只有我们写，不需要乐观并发；
	// 缓存里的 resourceVersion 常常是旧的，用 Update 会一直冲突。
	out, err := r.c.Resource("batchsandboxes").Patch(ctx, o.Metadata.Namespace, o.Metadata.Name, "status", patch)
	if err != nil {
		return controller.IgnoreNotFound(err)
	}
	r.rvExp.expect(controller.RequestFor(o).String(), out)
	return nil
}

// writeEndpoints 把每个 Pod 的地址写进注解，按序号排列；还没分配到节点的 Pod 位置上是空串。
func (r *Reconciler) writeEndpoints(ctx context.Context, o *api.Object, pods []*api.Object) error {
	ips := make([]string, 0, len(pods))
	for _, p := range pods {
		ip := ""
		if podSpecNode(p) != "" {
			ip = podStatus(p).PodIP
		}
		ips = append(ips, ip)
	}
	raw, _ := json.Marshal(ips)
	cur, exists := o.Metadata.Annotations[core.AnnotationEndpoints]
	if cur == string(raw) || (!exists && string(raw) == "[]") {
		return nil // 刚创建、还什么都没有的时候不写空数组；但曾经写过的，要允许清空
	}
	allEmpty := true
	for _, ip := range ips {
		allEmpty = allEmpty && ip == ""
	}
	if !exists && allEmpty {
		return nil
	}
	patch, _ := json.Marshal(map[string]any{"metadata": map[string]any{"annotations": map[string]string{core.AnnotationEndpoints: string(raw)}}})
	r.endpointWrites.Add(1)
	out, err := r.c.Resource("batchsandboxes").Patch(ctx, o.Metadata.Namespace, o.Metadata.Name, "", patch)
	if err != nil {
		return controller.IgnoreNotFound(err)
	}
	r.rvExp.expect(controller.RequestFor(o).String(), out)
	return nil
}

// ---- 删除 ----

// reconcileDeletion 处理"正在被删除"的 BatchSandbox：删掉它的 Pod，等它们真的消失，再放行。
//
// 这里读 Pod 用的是实时的 API 查询，不是缓存。缓存可能还没看到我们刚创建的 Pod；
// 如果据此以为"没有 Pod 了"而移除 finalizer，BatchSandbox 消失了，Pod 却还在跑——这正是 finalizer 要防止的事。
func (r *Reconciler) reconcileDeletion(ctx context.Context, o *api.Object) (controller.Result, error) {
	key := controller.RequestFor(o).String()
	if !slices.Contains(o.Metadata.Finalizers, core.FinalizerPodCleanup) {
		r.exp.Forget(key)
		return controller.Result{}, nil
	}
	res := r.c.Resource("pods")
	l, err := res.List(ctx, o.Metadata.Namespace, core.LabelBatchSandboxName+"="+o.Metadata.Name)
	if err != nil {
		return controller.Result{}, err
	}
	remaining := 0
	for _, p := range l.Items {
		if ref := p.Metadata.ControllerOf(); ref == nil || ref.UID != o.Metadata.UID {
			continue // 同名但不是我们这一代的 BatchSandbox 的 Pod
		}
		remaining++
		if p.Metadata.DeletionTimestamp != nil {
			continue
		}
		r.deletes.Add(1)
		if err := res.DeleteWithUID(ctx, p.Metadata.Namespace, p.Metadata.Name, p.Metadata.UID); ignoreGone(err) != nil {
			return controller.Result{}, err
		}
	}
	if remaining > 0 {
		return controller.Result{RequeueAfter: deletionRetry}, nil
	}
	// Pod 都没了：放行。读最新版本再改——缓存里的版本号多半已经旧了。
	bsRes := r.c.Resource("batchsandboxes")
	live, err := bsRes.Get(ctx, o.Metadata.Namespace, o.Metadata.Name)
	if err != nil {
		return controller.Result{}, controller.IgnoreNotFound(err)
	}
	live.Metadata.Finalizers = slices.DeleteFunc(slices.Clone(live.Metadata.Finalizers), func(f string) bool { return f == core.FinalizerPodCleanup })
	_, err = bsRes.Update(ctx, live)
	return controller.Result{}, controller.IgnoreNotFound(err)
}

// ---- 小工具 ----

// gone 判断一次带 UID 前置条件的删除"已经没有意义"：对象没了，或者同名的已经是另一个对象。
func gone(err error) bool { return api.IsNotFound(err) || api.IsConflict(err) }

func ignoreGone(err error) error {
	if err != nil && gone(err) {
		return nil
	}
	return err
}

func minPositive(a, b time.Duration) time.Duration {
	if a <= 0 || b < a {
		return b
	}
	return a
}

// rvExpectations 记录"我最近一次写入这个对象后，服务端给的 resourceVersion"。
// 缓存里的版本号还没追上，说明缓存里的内容比我们已知的世界旧。
type rvExpectations struct {
	mu    sync.Mutex
	m     map[string]rvExp
	clock workqueue.Clock
}

type rvExp struct {
	rv uint64
	at time.Time
}

func newRVExpectations(clk workqueue.Clock) *rvExpectations {
	return &rvExpectations{m: map[string]rvExp{}, clock: clk}
}

func (e *rvExpectations) expect(key string, written *api.Object) {
	rv, err := strconv.ParseUint(written.Metadata.ResourceVersion, 10, 64)
	if err != nil {
		return
	}
	e.mu.Lock()
	defer e.mu.Unlock()
	if cur, ok := e.m[key]; !ok || rv > cur.rv {
		e.m[key] = rvExp{rv: rv, at: e.clock.Now()}
	}
}

// satisfied 报告缓存里的对象是否已经不比我们上次写入的旧；不满足时返回已经等了多久。
func (e *rvExpectations) satisfied(key string, cached *api.Object) (bool, time.Duration) {
	e.mu.Lock()
	defer e.mu.Unlock()
	x, ok := e.m[key]
	if !ok {
		return true, 0
	}
	rv, err := strconv.ParseUint(cached.Metadata.ResourceVersion, 10, 64)
	if err != nil || rv >= x.rv {
		delete(e.m, key)
		return true, 0
	}
	return false, e.clock.Now().Sub(x.at)
}

func (e *rvExpectations) forget(key string) {
	e.mu.Lock()
	delete(e.m, key)
	e.mu.Unlock()
}
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/batchsandbox/ && echo vet ok
```

你应该看到（节选，时间/数字会略有出入）：

```
vet ok
```

## 第 3 步：测试夹具——先造一个能"制造坏天气"的环境

控制器的 bug 几乎都在非常规时序里，所以测试夹具要能**主动制造**它们：

- `faultTransport`：包在 HTTP 客户端外面，让指定的 Pod 创建/删除请求失败（`failPod`/`failDel`）。
- `fx.live()` / `fx.manual(...)`：`live` 是全部 informer 都在跑的正常环境；`manual` 则让指定资源**不启动 informer**，由测试手动 `reconcile`，可以精确控制"缓存里有什么"。
- `fx.freeze("pods")`：停掉 Pod 的 informer（取消它的 ctx），其它资源继续更新——模拟"Pod 缓存落后"，但 BatchSandbox 的缓存是新的。
- `Chaos.Hold()`：冻结**所有**watch。
- `bind`/`bindAll`/`makeReady`/`terminating`：Pod 没有调度（没有 `nodeName`）时宽限期是 0，一删就没了；要观察"终止中"得先绑定。这是我在写第一批测试时撞上的——测试以为 Pod 会"终止中"，实际一删就不见了。
- 计数在**发送方**做（`Stats()`：`Creates`/`CreateConflicts`/`Deletes`/`StatusWrites`/`EndpointWrites`）。"没有重复创建"要用"发了多少请求"来证明，不能用"最终有几个 Pod"——`AlreadyExists` 会把重复创建遮住。
- 等待用内容，不用时间：`eventually` 等一个条件成立；`never` 在一个窗口内断言条件**一直不成立**。

下面的测试按主题分组。

**新建 `kube/batchsandbox/controller_test.go`**

```go
package batchsandbox

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"slices"
	"sort"
	"strings"
	"sync/atomic"
	"testing"
	"time"

	"example.com/miniosb/internal/kubetest"
	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/apiserver"
	"example.com/miniosb/kube/client"
	"example.com/miniosb/kube/controller"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/kube/workqueue"
)

// ---- 夹具 ----

// faultTransport 夹在 Manager 的客户端和 apiserver 之间：可以让指定名字的 Pod 创建请求失败。
type faultTransport struct {
	rt       http.RoundTripper
	failPod  atomic.Value // string：创建这个名字的 Pod 时返回 500
	failDel  atomic.Value // string：删除这个名字的 Pod 时返回 500
	failures atomic.Int64
}

func injected(r *http.Request) *http.Response {
	return &http.Response{
		StatusCode: 500, Header: http.Header{"Content-Type": {"application/json"}}, Request: r,
		Body: io.NopCloser(strings.NewReader(`{"kind":"Status","code":500,"reason":"InternalError","message":"injected"}`)),
	}
}

func (f *faultTransport) RoundTrip(r *http.Request) (*http.Response, error) {
	if name, _ := f.failDel.Load().(string); name != "" && r.Method == http.MethodDelete && strings.HasSuffix(r.URL.Path, "/pods/"+name) {
		f.failures.Add(1)
		return injected(r), nil
	}
	if name, _ := f.failPod.Load().(string); name != "" && r.Method == http.MethodPost && strings.HasSuffix(r.URL.Path, "/pods") && r.Body != nil {
		body, _ := io.ReadAll(r.Body)
		r.Body = io.NopCloser(bytes.NewReader(body))
		var o api.Object
		if json.Unmarshal(body, &o) == nil && o.Metadata.Name == name {
			f.failures.Add(1)
			return injected(r), nil
		}
	}
	return f.rt.RoundTrip(r)
}

type fx struct {
	t     *testing.T
	e     *kubetest.Env
	m     *controller.Manager
	r     *Reconciler
	ctl   *controller.Controller
	exp   *controller.Expectations
	clk   *workqueue.FakeClock // 只有 fake=true 时非 nil
	fault *faultTransport
	ctx   context.Context
	stops map[string]context.CancelFunc
}

type fxOpts struct {
	fake bool // 用假时钟（测试到期）
}

func newFx(t *testing.T, o fxOpts) *fx {
	t.Helper()
	e := kubetest.New(t, 0, core.PodResource, core.BatchSandboxResource)
	f := &fx{t: t, e: e, fault: &faultTransport{rt: http.DefaultTransport}, stops: map[string]context.CancelFunc{}}
	hc := &http.Client{Transport: f.fault}
	m := controller.NewManager(client.New(e.URL, hc), controller.ManagerOptions{RetryDelay: 10 * time.Millisecond})
	opt := Options{Workers: 4}
	if o.fake {
		f.clk = workqueue.NewFakeClock(time.Now())
		opt.Clock = f.clk
	}
	r, ctl, err := Setup(m, opt)
	if err != nil {
		t.Fatal(err)
	}
	f.m, f.r, f.ctl, f.exp = m, r, ctl, r.exp
	ctx, cancel := context.WithCancel(context.Background())
	f.ctx = ctx
	t.Cleanup(cancel)
	return f
}

// live 启动完整的控制器（informer + 工作队列）。
func (f *fx) live() *fx {
	f.t.Helper()
	done := make(chan struct{})
	ctx, cancel := context.WithCancel(f.ctx)
	go func() { f.m.Start(ctx); close(done) }()
	f.t.Cleanup(func() { cancel(); <-done })
	return f
}

// manual 只启动指定资源的 informer，不启动工作队列：测试亲手调用 Reconcile，控制每一步的时序。
func (f *fx) manual(plurals ...string) *fx {
	f.t.Helper()
	for _, p := range plurals {
		inf := f.m.Informer(p)
		done := make(chan struct{})
		ctx, cancel := context.WithCancel(f.ctx)
		go func() { inf.Run(ctx); close(done) }()
		f.t.Cleanup(func() { cancel(); <-done })
		f.stops[p] = cancel
		if !inf.WaitForSync(ctx) {
			f.t.Fatal("同步失败: " + p)
		}
	}
	return f
}

// freeze 停掉某个资源的 informer：它的缓存停在此刻，不再更新，也不再产生事件（模拟"这一路的缓存落后了"）。
// 比 Chaos.Hold 更精确：Hold 冻结所有资源，而我们常常需要 Pod 的缓存是旧的、BatchSandbox 的缓存是新的。
func (f *fx) freeze(plural string) {
	f.t.Helper()
	f.stops[plural]()
	time.Sleep(50 * time.Millisecond)
}

func (f *fx) reconcile(name string) controller.Result {
	f.t.Helper()
	res, err := f.r.Reconcile(context.Background(), controller.Request{Namespace: "default", Name: name})
	if err != nil {
		f.t.Logf("reconcile %s: %v", name, err)
	}
	return res
}

func (f *fx) reconcileErr(name string) error {
	f.t.Helper()
	_, err := f.r.Reconcile(context.Background(), controller.Request{Namespace: "default", Name: name})
	return err
}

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

// never 断言条件在 d 时间内始终不成立。
func never(t *testing.T, d time.Duration, what string, cond func() bool) {
	t.Helper()
	deadline := time.Now().Add(d)
	for time.Now().Before(deadline) {
		if cond() {
			t.Fatalf("不该发生却发生了: %s", what)
		}
		time.Sleep(2 * time.Millisecond)
	}
}

func ptrT any *T { return &v }

func template() *core.PodTemplate {
	return &core.PodTemplate{
		Labels:      map[string]string{"app": "sbx"},
		Annotations: map[string]string{"owner": "tests"},
		Spec: core.PodSpec{
			RestartPolicy: core.RestartNever,
			Containers:    []core.Container{{Name: "main", Command: []string{"sleep", "600"}}},
		},
	}
}

func (f *fx) createBS(name string, replicas int, mut ...func(*core.BatchSandboxSpec)) *api.Object {
	f.t.Helper()
	spec := core.BatchSandboxSpec{Replicas: ptr(replicas), Template: template()}
	for _, m := range mut {
		m(&spec)
	}
	o := &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: "default"}}
	if err := o.SetSpec(spec); err != nil {
		f.t.Fatal(err)
	}
	out, err := f.e.Store.Create("batchsandboxes", o)
	if err != nil {
		f.t.Fatal(err)
	}
	return out
}

func (f *fx) setReplicas(name string, n int) {
	f.t.Helper()
	if _, err := f.e.Store.Patch("batchsandboxes", "default", name, "", []byte(fmt.Sprintf(`{"spec":{"replicas":%d}}`, n))); err != nil {
		f.t.Fatal(err)
	}
}

func (f *fx) bs(name string) (*api.Object, *core.BatchSandbox) {
	f.t.Helper()
	o, err := f.e.Store.Get("batchsandboxes", "default", name)
	if err != nil {
		return nil, nil
	}
	b, err := core.BatchSandboxFromObject(o)
	if err != nil {
		f.t.Fatal(err)
	}
	return o, b
}

func (f *fx) status(name string) core.BatchSandboxStatus {
	_, b := f.bs(name)
	if b == nil {
		return core.BatchSandboxStatus{}
	}
	return b.Status
}

// podNames 返回某个批次拥有的 Pod 的名字（按序号排序）。
func (f *fx) podNames(bsName string) []string {
	items, _, _ := f.e.Store.List("pods", "default", apiserver.Selector{})
	var out []string
	for _, p := range items {
		if ref := p.Metadata.ControllerOf(); ref != nil && ref.Name == bsName {
			out = append(out, p.Metadata.Name)
		}
	}
	sort.Slice(out, func(i, j int) bool { return podOrder(out[i]) < podOrder(out[j]) })
	return out
}

func podOrder(name string) string {
	i := strings.LastIndexByte(name, '-')
	return fmt.Sprintf("%s-%08s", name[:i], name[i+1:])
}

func (f *fx) pod(name string) *api.Object {
	o, err := f.e.Store.Get("pods", "default", name)
	if err != nil {
		return nil
	}
	return o
}

// kubelet 扮演调度器 + kubelet：把 Pod 绑到节点上，并让它 Running/Ready。
func (f *fx) bind(pod, node, ip string) {
	f.t.Helper()
	if _, err := f.e.Store.Patch("pods", "default", pod, "", []byte(fmt.Sprintf(`{"spec":{"nodeName":%q}}`, node))); err != nil {
		f.t.Fatal(err)
	}
	f.setPodStatus(pod, fmt.Sprintf(`{"phase":"Pending","podIP":%q}`, ip))
}

// bindAll 把一个批次的所有 Pod 绑到节点上。没有被调度的 Pod 没有进程要停，删除时宽限期为 0，会立刻消失；
// 想观察"终止中"这个状态，Pod 必须先有节点。
func (f *fx) bindAll(bsName string) {
	f.t.Helper()
	for i, n := range f.podNames(bsName) {
		f.bind(n, "n1", fmt.Sprintf("10.1.0.%d", i+1))
	}
}

func (f *fx) makeReady(pod string) {
	f.t.Helper()
	f.setPodStatus(pod, `{"phase":"Running","conditions":{"Ready":{"status":"True"}}}`)
}

func (f *fx) setPodStatus(pod, statusJSON string) {
	f.t.Helper()
	if _, err := f.e.Store.Patch("pods", "default", pod, "status", []byte(`{"status":`+statusJSON+`}`)); err != nil {
		f.t.Fatal(err)
	}
}

// forgetPod 扮演 kubelet 在停掉进程之后做的事：强制删除，让 Pod 对象真正消失。
func (f *fx) forgetPod(name string) {
	f.t.Helper()
	zero := int64(0)
	if _, err := f.e.Store.DeleteWith("pods", "default", name, apiserver.DeleteOptions{GracePeriodSeconds: &zero}); err != nil && !api.IsNotFound(err) {
		f.t.Fatal(err)
	}
}

func terminating(p *api.Object) bool { return p != nil && p.Metadata.DeletionTimestamp != nil }

// ---- 创建 ----

func TestCreatesPodsFromTheTemplate(t *testing.T) {
	f := newFx(t, fxOpts{}).live()
	f.createBS("web", 3, func(s *core.BatchSandboxSpec) {
		s.Template.Labels[core.LabelBatchSandboxName] = "forged" // 模板想伪造系统标签
	})
	eventually(t, "3 个 Pod", func() bool { return len(f.podNames("web")) == 3 })
	if got := f.podNames("web"); !slices.Equal(got, []string{"web-0", "web-1", "web-2"}) {
		t.Fatalf("Pod 名字应该是确定的 <名字>-<序号>: %v", got)
	}
	bsObj, _ := f.bs("web")
	for i := 0; i < 3; i++ {
		p := f.pod(fmt.Sprintf("web-%d", i))
		ref := p.Metadata.ControllerOf()
		if ref == nil || ref.Kind != core.BatchSandboxKind || ref.UID != bsObj.Metadata.UID || ref.Name != "web" {
			t.Fatalf("Pod 应该由 BatchSandbox 控制: %+v", p.Metadata.OwnerReferences)
		}
		if p.Metadata.Labels["app"] != "sbx" || p.Metadata.Annotations["owner"] != "tests" {
			t.Fatalf("模板的标签和注解应该带过来: %+v %+v", p.Metadata.Labels, p.Metadata.Annotations)
		}
		if p.Metadata.Labels[core.LabelBatchSandboxName] != "web" || p.Metadata.Labels[core.LabelBatchSandboxIndex] != fmt.Sprint(i) {
			t.Fatalf("系统标签必须压过模板里的同名标签: %+v", p.Metadata.Labels)
		}
		var spec core.PodSpec
		p.DecodeSpec(&spec)
		if spec.Containers[0].Command[1] != "600" || spec.RestartPolicy != core.RestartNever {
			t.Fatalf("Pod 规格应该来自模板: %+v", spec)
		}
	}
	eventually(t, "status 汇总", func() bool {
		st := f.status("web")
		return st.Replicas == 3 && st.Phase == core.BatchPhasePending && st.ObservedGeneration == 1
	})
	st := f.status("web")
	if c := st.Condition(core.BatchCondReady); c == nil || c.Status != "False" || c.Reason != "Creating" {
		t.Fatalf("还没有就绪的 Pod: %+v", c)
	}
	if !slices.Contains(bsObj.Metadata.Finalizers, core.FinalizerPodCleanup) {
		o, _ := f.bs("web")
		if !slices.Contains(o.Metadata.Finalizers, core.FinalizerPodCleanup) {
			t.Fatalf("应该有 finalizer: %v", o.Metadata.Finalizers)
		}
	}
}

func TestFinalizerIsInstalledBeforeAnyPodIsCreated(t *testing.T) {
	f := newFx(t, fxOpts{}).manual("batchsandboxes", "pods")
	f.createBS("web", 2)
	eventually(t, "缓存看到 BatchSandbox", func() bool { _, ok := f.m.Informer("batchsandboxes").Get("default", "web"); return ok })

	f.reconcile("web") // 第一次调谐：只挂 finalizer
	o, _ := f.bs("web")
	if !slices.Contains(o.Metadata.Finalizers, core.FinalizerPodCleanup) {
		t.Fatalf("第一次调谐应该先挂上 finalizer: %v", o.Metadata.Finalizers)
	}
	if n := len(f.podNames("web")); n != 0 || f.r.Stats().Creates != 0 {
		t.Fatalf("finalizer 之前不能有 Pod（否则两步之间用户删掉 BatchSandbox，Pod 就成了孤儿）: pods=%d creates=%d", n, f.r.Stats().Creates)
	}
	eventually(t, "缓存看到 finalizer", func() bool {
		c, _ := f.m.Informer("batchsandboxes").Get("default", "web")
		return slices.Contains(c.Metadata.Finalizers, core.FinalizerPodCleanup)
	})
	f.reconcile("web")
	if n := len(f.podNames("web")); n != 2 {
		t.Fatalf("第二次调谐应该创建 Pod: %d", n)
	}
}

func TestPoolBackedSandboxesAreLeftAlone(t *testing.T) {
	f := newFx(t, fxOpts{}).live()
	f.createBS("pooled", 2, func(s *core.BatchSandboxSpec) { s.Template, s.PoolRef = nil, "p1" })
	f.createBS("direct", 1)
	eventually(t, "direct 创建了 Pod", func() bool { return len(f.podNames("direct")) == 1 })
	never(t, 150*time.Millisecond, "池化的沙箱被直接创建了 Pod 或 finalizer", func() bool {
		o, _ := f.bs("pooled")
		return len(f.podNames("pooled")) > 0 || len(o.Metadata.Finalizers) > 0
	})
}

// ---- 状态 ----

func TestStatusAndEndpointsFollowThePods(t *testing.T) {
	f := newFx(t, fxOpts{}).live()
	f.createBS("web", 3)
	eventually(t, "3 个 Pod", func() bool { return len(f.podNames("web")) == 3 })
	// 还没有任何 Pod 被分配：不要写一个全是空串的 endpoints。
	never(t, 100*time.Millisecond, "写了空的 endpoints", func() bool {
		o, _ := f.bs("web")
		_, has := o.Metadata.Annotations[core.AnnotationEndpoints]
		return has
	})

	f.bind("web-0", "n1", "10.0.0.1")
	f.bind("web-2", "n1", "10.0.0.3") // web-1 还没被调度
	eventually(t, "allocated=2", func() bool { return f.status("web").Allocated == 2 })
	eventually(t, "endpoints 按序号排列，未分配的是空串", func() bool {
		o, _ := f.bs("web")
		return o.Metadata.Annotations[core.AnnotationEndpoints] == `["10.0.0.1","","10.0.0.3"]`
	})
	if st := f.status("web"); st.Ready != 0 || st.Phase != core.BatchPhasePending {
		t.Fatalf("没有就绪的 Pod: %+v", st)
	}

	f.makeReady("web-0")
	eventually(t, "一个就绪就算可用", func() bool {
		st := f.status("web")
		return st.Ready == 1 && st.Phase == core.BatchPhaseSucceed
	})
	if c := f.status("web").Condition(core.BatchCondReady); c == nil || c.Status != "True" || c.Reason != "PodsReady" {
		t.Fatalf("Ready 条件: %+v", c)
	}

	// 正在终止的 Pod 不算就绪，哪怕它的 Ready 条件还是 True。
	f.makeReady("web-2")
	eventually(t, "两个就绪", func() bool { return f.status("web").Ready == 2 })
	f.setReplicas("web", 1) // web-1（没有节点，立刻消失）和 web-2（有节点，停在"终止中"）被删除
	eventually(t, "web-2 终止中", func() bool { return terminating(f.pod("web-2")) })
	eventually(t, "终止中的不算就绪，但还算存在", func() bool { st := f.status("web"); return st.Replicas == 2 && st.Ready == 1 })
}

func TestStatusIsNotRewrittenWhenNothingChanged(t *testing.T) {
	f := newFx(t, fxOpts{}).live()
	f.createBS("web", 2)
	eventually(t, "稳定", func() bool { return f.status("web").Replicas == 2 })
	f.bindAll("web") // 有了地址，endpoints 注解才会存在
	eventually(t, "endpoints 写好", func() bool {
		o, _ := f.bs("web")
		return o.Metadata.Annotations[core.AnnotationEndpoints] == `["10.1.0.1","10.1.0.2"]`
	})
	time.Sleep(100 * time.Millisecond)
	before := f.r.Stats()
	for i := 0; i < 20; i++ {
		f.ctl.Enqueue(controller.Request{Namespace: "default", Name: "web"})
		time.Sleep(2 * time.Millisecond)
	}
	time.Sleep(100 * time.Millisecond)
	after := f.r.Stats()
	if after.StatusWrites != before.StatusWrites || after.EndpointWrites != before.EndpointWrites || after.Creates != before.Creates {
		t.Fatalf("什么都没变，不该有写请求: %+v -> %+v", before, after)
	}
}

// ---- 扩缩容 ----

func TestScaleDownRemovesTheHighestIndexesFirst(t *testing.T) {
	f := newFx(t, fxOpts{}).live()
	f.createBS("web", 12) // 12 个：序号 10、11 在字典序里排在 2 前面，数值排序才对
	eventually(t, "12 个 Pod", func() bool { return len(f.podNames("web")) == 12 })
	f.bindAll("web")
	// endpoints 按序号的数值排列：10、11 在 2..9 的后面，而不是字典序里的前面。
	var want []string
	for i := 1; i <= 12; i++ {
		want = append(want, fmt.Sprintf("10.1.0.%d", i))
	}
	wantJSON, _ := json.Marshal(want)
	eventually(t, "endpoints 按序号数值排列", func() bool {
		o, _ := f.bs("web")
		return o.Metadata.Annotations[core.AnnotationEndpoints] == string(wantJSON)
	})
	f.setReplicas("web", 9)
	eventually(t, "9..11 被标记删除", func() bool {
		return terminating(f.pod("web-9")) && terminating(f.pod("web-10")) && terminating(f.pod("web-11"))
	})
	time.Sleep(100 * time.Millisecond)
	if d := f.r.Stats().Deletes; d != 3 {
		t.Fatalf("每个多余的 Pod 只该发一次删除请求（已经在终止的不要再删）: %d", d)
	}
	for i := 0; i < 9; i++ {
		if p := f.pod(fmt.Sprintf("web-%d", i)); terminating(p) {
			t.Fatalf("web-%d 不该被删除", i)
		}
	}
	// 终止中的 Pod 还占着名字。此时再把副本数调回去，不能去创建（只会得到 AlreadyExists）；等它消失之后再补。
	f.setReplicas("web", 12)
	time.Sleep(100 * time.Millisecond)
	if c := f.r.Stats().CreateConflicts; c != 0 {
		t.Fatalf("终止中的 Pod 占着名字，不应该尝试创建: conflicts=%d", c)
	}
	for _, n := range []string{"web-9", "web-10", "web-11"} {
		f.forgetPod(n) // kubelet 停掉了进程
	}
	eventually(t, "补回 12 个，而且是新的 Pod", func() bool {
		p := f.pod("web-11")
		return len(f.podNames("web")) == 12 && p != nil && !terminating(p)
	})
	if c := f.r.Stats().CreateConflicts; c != 0 {
		t.Fatalf("conflicts=%d", c)
	}
}

func TestMissingPodIsReplacedAtTheSameIndex(t *testing.T) {
	f := newFx(t, fxOpts{}).live()
	f.createBS("web", 3)
	eventually(t, "3 个 Pod", func() bool { return len(f.podNames("web")) == 3 })
	old := f.pod("web-1")
	f.forgetPod("web-1") // 有人（驱逐、误操作……）把它删了
	eventually(t, "web-1 被补回", func() bool {
		p := f.pod("web-1")
		return p != nil && p.Metadata.UID != old.Metadata.UID
	})
	if got := f.podNames("web"); len(got) != 3 {
		t.Fatalf("不能超发: %v", got)
	}
}

func TestAGracefulDeletionDoesNotBlockOtherRepairsWhileItLasts(t *testing.T) {
	f := newFx(t, fxOpts{}).live()
	f.createBS("web", 3)
	eventually(t, "3 个 Pod", func() bool { return len(f.podNames("web")) == 3 })
	f.bindAll("web")
	f.setReplicas("web", 2)
	eventually(t, "web-2 进入终止（kubelet 还没来停进程，它会一直停在这里）", func() bool { return terminating(f.pod("web-2")) })
	// 优雅删除不产生 Delete 事件。如果期望值要等到 web-2 真的消失才抵消，下面这次扩容就会被一直挡住。
	// （用扩容而不是"删掉别的 Pod"来验证：后者自己的 Delete 事件会顺带把期望值抵消掉，掩盖问题。）
	f.setReplicas("web", 4)
	eventually(t, "web-3 被创建，尽管 web-2 还在终止中", func() bool {
		return f.pod("web-3") != nil && terminating(f.pod("web-2"))
	})
}

func TestOtherObjectsAreNeverTouched(t *testing.T) {
	f := newFx(t, fxOpts{}).live()
	// 一个没有 owner 的 Pod，名字恰好像是 web 的第 7 个。
	stray := &api.Object{Metadata: api.ObjectMeta{Name: "web-7", Namespace: "default"}}
	stray.SetSpec(template().Spec)
	if _, err := f.e.Store.Create("pods", stray); err != nil {
		t.Fatal(err)
	}
	f.createBS("web", 2)
	f.createBS("other", 2)
	eventually(t, "两个批次各 2 个", func() bool { return len(f.podNames("web")) == 2 && len(f.podNames("other")) == 2 })
	f.bindAll("web")
	f.bindAll("other")
	f.bind("web-7", "n1", "10.9.9.9")
	f.setReplicas("web", 1)
	f.setReplicas("other", 0)
	eventually(t, "缩容", func() bool { return terminating(f.pod("web-1")) && terminating(f.pod("other-0")) })
	if terminating(f.pod("web-7")) || f.pod("web-7") == nil {
		t.Fatal("不属于任何批次的 Pod 不能碰")
	}
	if terminating(f.pod("web-0")) {
		t.Fatal("web-0 不该被删除")
	}
	eventually(t, "other 缩到 0，两个都在终止", func() bool { return terminating(f.pod("other-1")) })
}

func TestManyBatchSandboxesConvergeWithoutDuplicateRequests(t *testing.T) {
	f := newFx(t, fxOpts{}).live()
	const batches, per = 20, 5
	for i := 0; i < batches; i++ {
		f.createBS(fmt.Sprintf("b%d", i), per)
	}
	eventually(t, "全部创建", func() bool {
		n := 0
		for i := 0; i < batches; i++ {
			n += len(f.podNames(fmt.Sprintf("b%d", i)))
		}
		return n == batches*per
	})
	time.Sleep(200 * time.Millisecond)
	st := f.r.Stats()
	if st.Creates != batches*per || st.CreateConflicts != 0 {
		t.Fatalf("4 个并发 worker 之下，恰好应该发出 %d 次创建请求，没有任何冲突: %+v", batches*per, st)
	}
}

// ---- 缓存滞后 ----

func TestExpectationsPreventDuplicateCreatesUnderCacheLag(t *testing.T) {
	// Pod 的 informer 先不启动：Pod 的缓存永远是空的（落后到极致），而 BatchSandbox 的缓存是新鲜的。
	f := newFx(t, fxOpts{}).manual("batchsandboxes")
	f.createBS("web", 3)
	cache := func(cond func(*api.Object) bool) {
		eventually(t, "BatchSandbox 缓存", func() bool { c, ok := f.m.Informer("batchsandboxes").Get("default", "web"); return ok && cond(c) })
	}
	cache(func(*api.Object) bool { return true })
	f.reconcile("web") // 挂 finalizer
	cache(func(c *api.Object) bool { return len(c.Metadata.Finalizers) > 0 })
	f.reconcile("web") // 创建 3 个 Pod，写 status
	cache(func(c *api.Object) bool { return len(c.Status) > 0 })
	for i := 0; i < 4; i++ { // Pod 缓存一直是空的，期间又被触发了 4 次
		f.reconcile("web")
	}
	if st := f.r.Stats(); st.Creates != 3 || st.CreateConflicts != 0 {
		t.Fatalf("缓存滞后期间，只应该发出 3 次创建请求: %+v", st)
	}
	if f.exp.Satisfied("default/web") {
		t.Fatal("缓存还没看到这些 Pod，期望值不该满足")
	}
	f.manual("pods") // Pod 缓存追上：Add 事件抵消期望值
	eventually(t, "事件抵消了期望值", func() bool { return f.exp.Satisfied("default/web") })
	f.reconcile("web")
	if got := f.podNames("web"); len(got) != 3 {
		t.Fatalf("%v", got)
	}
	if st := f.r.Stats(); st.Creates != 3 {
		t.Fatalf("追上之后不该再创建: %+v", st)
	}
}

func TestScaleDownUnderCacheLagDeletesEachPodOnce(t *testing.T) {
	f := newFx(t, fxOpts{}).manual("batchsandboxes", "pods")
	f.createBS("web", 4)
	waitBS := func(cond func(*api.Object) bool) {
		eventually(t, "BatchSandbox 缓存", func() bool { c, ok := f.m.Informer("batchsandboxes").Get("default", "web"); return ok && cond(c) })
	}
	waitBS(func(*api.Object) bool { return true })
	f.reconcile("web")
	waitBS(func(c *api.Object) bool { return len(c.Metadata.Finalizers) > 0 })
	f.reconcile("web")
	eventually(t, "Pod 缓存", func() bool { return len(f.m.Informer("pods").List("default", nil)) == 4 })
	eventually(t, "期望值满足", func() bool { return f.exp.Satisfied("default/web") })

	f.freeze("pods") // Pod 缓存停在"4 个都健在"
	f.setReplicas("web", 2)
	waitBS(func(c *api.Object) bool { return c.Metadata.Generation == 2 })
	for i := 0; i < 3; i++ {
		f.reconcile("web")
	}
	if st := f.r.Stats(); st.Deletes != 2 {
		t.Fatalf("缓存里的 Pod 还没有 deletionTimestamp，但不该重复发删除请求: %+v", st)
	}
}

func TestStaleSnapshotNeverDeletesAReplacementPod(t *testing.T) {
	f := newFx(t, fxOpts{}).manual("batchsandboxes", "pods")
	f.createBS("web", 3)
	waitBS := func(cond func(*api.Object) bool) {
		eventually(t, "BatchSandbox 缓存", func() bool { c, ok := f.m.Informer("batchsandboxes").Get("default", "web"); return ok && cond(c) })
	}
	waitBS(func(*api.Object) bool { return true })
	f.reconcile("web")
	waitBS(func(c *api.Object) bool { return len(c.Metadata.Finalizers) > 0 })
	f.reconcile("web")
	eventually(t, "Pod 缓存", func() bool { return len(f.m.Informer("pods").List("default", nil)) == 3 })
	eventually(t, "期望值满足", func() bool { return f.exp.Satisfied("default/web") })
	f.setReplicas("web", 2)
	waitBS(func(c *api.Object) bool { return c.Metadata.Generation == 2 })

	f.e.Chaos.Hold() // 缓存冻结在"web-2 是旧 UID"的世界
	time.Sleep(300 * time.Millisecond)
	oldUID := f.pod("web-2").Metadata.UID
	f.forgetPod("web-2")
	bsObj, _ := f.bs("web")
	repl := &api.Object{Metadata: api.ObjectMeta{Name: "web-2", Namespace: "default",
		Labels:          map[string]string{core.LabelBatchSandboxName: "web", core.LabelBatchSandboxIndex: "2"},
		OwnerReferences: []api.OwnerReference{{APIVersion: core.BatchSandboxAPIVersion, Kind: core.BatchSandboxKind, Name: "web", UID: bsObj.Metadata.UID, Controller: true}}}}
	repl.SetSpec(template().Spec)
	if _, err := f.e.Store.Create("pods", repl); err != nil {
		t.Fatal(err)
	}
	f.reconcile("web") // 它拿着旧快照，决定删除 web-2（旧 UID）
	p := f.pod("web-2")
	if p == nil || p.Metadata.UID == oldUID || terminating(p) {
		t.Fatalf("同名的新 Pod 不能被旧快照误杀: %+v", p)
	}
	f.e.Chaos.Release()
}

func TestFailedCreateReleasesTheExpectationsOfTheRest(t *testing.T) {
	f := newFx(t, fxOpts{}).manual("batchsandboxes", "pods")
	f.createBS("web", 3)
	eventually(t, "缓存", func() bool { _, ok := f.m.Informer("batchsandboxes").Get("default", "web"); return ok })
	f.reconcile("web")
	eventually(t, "缓存看到 finalizer", func() bool {
		c, _ := f.m.Informer("batchsandboxes").Get("default", "web")
		return len(c.Metadata.Finalizers) > 0
	})
	f.fault.failPod.Store("web-1")
	if err := f.reconcileErr("web"); err == nil {
		t.Fatal("web-1 的创建失败了，应该返回错误")
	}
	if got := f.podNames("web"); !slices.Equal(got, []string{"web-0"}) {
		t.Fatalf("web-0 成功，web-1 失败，web-2 没来得及尝试: %v", got)
	}
	// web-0 的 Add 事件到来之后，失败的和没来得及尝试的都已经被抵消：期望值满足，下一轮可以重试。
	// 如果没有替它们抵消，这里要一直等到 5 分钟的兜底超时。
	eventually(t, "期望值满足", func() bool { return f.exp.Satisfied("default/web") })
	f.fault.failPod.Store("")
	// 失败的那一轮也写了 status；缓存追上它之前，控制器会（正确地）先等一等。真实的队列会按 RequeueAfter 重试，这里手动重试。
	eventually(t, "重试之后补齐", func() bool {
		f.reconcile("web")
		return len(f.podNames("web")) == 3
	})
}

func TestStatusIsNotRewrittenWhileTheCacheIsStale(t *testing.T) {
	f := newFx(t, fxOpts{}).manual("batchsandboxes", "pods")
	f.createBS("web", 2)
	cache := func(cond func(*api.Object) bool) {
		eventually(t, "BatchSandbox 缓存", func() bool { c, ok := f.m.Informer("batchsandboxes").Get("default", "web"); return ok && cond(c) })
	}
	cache(func(*api.Object) bool { return true })
	f.reconcile("web") // 挂 finalizer
	cache(func(c *api.Object) bool { return len(c.Metadata.Finalizers) > 0 })
	f.e.Chaos.Hold() // 冻结：缓存里的 BatchSandbox 永远不会看到我们接下来写的 status
	time.Sleep(300 * time.Millisecond)
	f.reconcile("web") // 创建 Pod，写第一版 status
	if f.r.Stats().StatusWrites != 1 {
		t.Fatalf("第一次应该写 status: %+v", f.r.Stats())
	}
	for i := 0; i < 5; i++ {
		res := f.reconcile("web")
		if res.RequeueAfter <= 0 || res.RequeueAfter > staleRetry {
			t.Fatalf("缓存比我们写的旧，应该稍后再来: %+v", res)
		}
	}
	if w := f.r.Stats().StatusWrites; w != 1 {
		t.Fatalf("缓存是旧的，基于它算出的\"变化\"是假的，不该再写: %d 次", w)
	}
	f.e.Chaos.Release()
	cache(func(c *api.Object) bool { return len(c.Status) > 0 })
	eventually(t, "期望值满足", func() bool { return f.exp.Satisfied("default/web") })
	f.reconcile("web")
	if w := f.r.Stats().StatusWrites; w > 2 {
		t.Fatalf("缓存追上之后最多再写一次（Pod 的信息变了）: %d", w)
	}
	if st := f.status("web"); st.Replicas != 2 {
		t.Fatalf("追上之后 status 应该反映 2 个 Pod: %+v", st)
	}
}

func TestAPartialScaleDownNeverLeavesAHoleInTheMiddle(t *testing.T) {
	f := newFx(t, fxOpts{}).manual("batchsandboxes", "pods")
	f.createBS("web", 4)
	waitBS := func(cond func(*api.Object) bool) {
		eventually(t, "BatchSandbox 缓存", func() bool { c, ok := f.m.Informer("batchsandboxes").Get("default", "web"); return ok && cond(c) })
	}
	waitBS(func(*api.Object) bool { return true })
	f.reconcile("web")
	waitBS(func(c *api.Object) bool { return len(c.Metadata.Finalizers) > 0 })
	f.reconcile("web")
	eventually(t, "Pod 缓存", func() bool { return len(f.m.Informer("pods").List("default", nil)) == 4 })
	eventually(t, "期望值满足", func() bool { return f.exp.Satisfied("default/web") })
	f.bindAll("web")
	f.setReplicas("web", 1)
	waitBS(func(c *api.Object) bool { return c.Metadata.Generation == 2 })

	f.fault.failDel.Store("web-3") // 最大序号的那个删不掉
	if err := f.reconcileErr("web"); err == nil {
		t.Fatal("删除失败应该返回错误")
	}
	// 从大到小删：第一个就失败了，后面的一个都不该动。反过来的话 web-1、web-2 已经没了，web-3 还在——批次中间出现了一个洞。
	for _, n := range []string{"web-1", "web-2", "web-3"} {
		if terminating(f.pod(n)) {
			t.Fatalf("%s 不该在 web-3 删除失败之后被删除", n)
		}
	}
}

func TestANameTakenByAForeignObjectIsReportedAndDoesNotWedgeTheExpectations(t *testing.T) {
	f := newFx(t, fxOpts{}).manual("batchsandboxes", "pods")
	foreign := &api.Object{Metadata: api.ObjectMeta{Name: "web-1", Namespace: "default"}}
	foreign.SetSpec(template().Spec)
	if _, err := f.e.Store.Create("pods", foreign); err != nil {
		t.Fatal(err)
	}
	f.createBS("web", 3)
	eventually(t, "缓存", func() bool { _, ok := f.m.Informer("batchsandboxes").Get("default", "web"); return ok })
	f.reconcile("web")
	eventually(t, "缓存看到 finalizer", func() bool {
		c, _ := f.m.Informer("batchsandboxes").Get("default", "web")
		return len(c.Metadata.Finalizers) > 0
	})
	err := f.reconcileErr("web")
	if err == nil || !api.IsAlreadyExists(err) {
		t.Fatalf("名字被不属于我们的对象占了，应该报告（让队列带着退避重试）: %v", err)
	}
	if got := f.podNames("web"); !slices.Equal(got, []string{"web-0", "web-2"}) {
		t.Fatalf("其余的照常创建: %v", got)
	}
	if st := f.r.Stats(); st.CreateConflicts != 1 {
		t.Fatalf("%+v", st)
	}
	// 不会有任何事件来抵消 web-1 的那一次：必须自己抵消，否则要卡到 5 分钟的兜底超时。
	eventually(t, "期望值满足", func() bool { return f.exp.Satisfied("default/web") })
	if foreignStill := f.pod("web-1"); foreignStill == nil || foreignStill.Metadata.ControllerOf() != nil {
		t.Fatal("外来的对象不该被碰")
	}
}

// ---- 到期 ----

func advanceUntil(t *testing.T, clk *workqueue.FakeClock, step time.Duration, what string, cond func() bool) {
	t.Helper()
	eventually(t, what, func() bool { clk.Advance(step); return cond() })
}

func TestExpiredBatchSandboxIsDeletedImmediately(t *testing.T) {
	f := newFx(t, fxOpts{}).live()
	past := time.Now().Add(-time.Hour)
	f.createBS("old", 2, func(s *core.BatchSandboxSpec) { s.ExpireTime = &past })
	eventually(t, "过期的 BatchSandbox 消失", func() bool { o, _ := f.bs("old"); return o == nil })
	if n := len(f.podNames("old")); n != 0 {
		// 先于 finalizer 就被删除了，一个 Pod 都不该建出来；就算建了，也要在这里清干净。
		eventually(t, "Pod 被回收", func() bool { return len(f.podNames("old")) == 0 })
	}
	if f.r.Stats().Expired < 1 {
		t.Fatal("应该记一次到期")
	}
}

func TestBatchSandboxExpiresAtTheDeadline(t *testing.T) {
	f := newFx(t, fxOpts{fake: true}).live()
	exp := f.clk.Now().Add(10 * time.Minute)
	f.createBS("tmp", 2, func(s *core.BatchSandboxSpec) { s.ExpireTime = &exp })
	eventually(t, "Pod 创建出来", func() bool { return len(f.podNames("tmp")) == 2 })
	f.bindAll("tmp")
	eventually(t, "稳定", func() bool { return f.status("tmp").Allocated == 2 })
	// 先把队列里因为冲突之类留下的零散重试定时器冲掉（它们在假时钟上，Advance 才会触发）。
	// 之后唯一还会让控制器醒来的，就只有它自己登记的"到期"定时器。
	for i := 0; i < 5; i++ {
		f.clk.Advance(time.Second)
		time.Sleep(20 * time.Millisecond)
	}

	f.clk.Advance(9 * time.Minute)
	// 到点：不需要任何对象变化，控制器靠 RequeueAfter 自己醒来。
	advanceUntil(t, f.clk, 2*time.Second, "到期后开始删除", func() bool {
		o, _ := f.bs("tmp")
		return o == nil || o.Metadata.DeletionTimestamp != nil
	})
	// finalizer 拦着：Pod 们都有宽限期，还在终止中，BatchSandbox 不能消失。
	eventually(t, "Pod 开始终止", func() bool { return terminating(f.pod("tmp-0")) && terminating(f.pod("tmp-1")) })
	if o, _ := f.bs("tmp"); o == nil {
		t.Fatal("Pod 还没真正消失，BatchSandbox 不能先消失")
	}
	f.forgetPod("tmp-0")
	f.forgetPod("tmp-1")
	advanceUntil(t, f.clk, time.Second, "Pod 都没了，BatchSandbox 才消失", func() bool { o, _ := f.bs("tmp"); return o == nil })
}

func TestExpireTimeCanBeExtended(t *testing.T) {
	f := newFx(t, fxOpts{fake: true}).live()
	exp := f.clk.Now().Add(time.Minute)
	f.createBS("tmp", 1, func(s *core.BatchSandboxSpec) { s.ExpireTime = &exp })
	eventually(t, "Pod 创建出来", func() bool { return len(f.podNames("tmp")) == 1 })
	later := exp.Add(10 * time.Minute)
	if _, err := f.e.Store.Patch("batchsandboxes", "default", "tmp", "", []byte(fmt.Sprintf(`{"spec":{"expireTime":%q}}`, later.Format(time.RFC3339Nano)))); err != nil {
		t.Fatal(err)
	}
	time.Sleep(100 * time.Millisecond)
	f.clk.Advance(2 * time.Minute) // 原来的期限过了
	never(t, 150*time.Millisecond, "续期之后原来的期限不该生效", func() bool { o, _ := f.bs("tmp"); return o == nil || terminating(o) })
}

// ---- 删除 ----

func TestDeletionWaitsForPodsToReallyDisappear(t *testing.T) {
	f := newFx(t, fxOpts{}).live()
	f.createBS("web", 3)
	eventually(t, "3 个 Pod", func() bool { return len(f.podNames("web")) == 3 })
	eventually(t, "finalizer 已挂", func() bool {
		o, _ := f.bs("web")
		return slices.Contains(o.Metadata.Finalizers, core.FinalizerPodCleanup)
	})
	f.bindAll("web")
	if _, err := f.e.Store.Delete("batchsandboxes", "default", "web"); err != nil {
		t.Fatal(err)
	}
	eventually(t, "Pod 被标记终止", func() bool {
		return terminating(f.pod("web-0")) && terminating(f.pod("web-1")) && terminating(f.pod("web-2"))
	})
	// Pod 还在（kubelet 还没停掉进程）：BatchSandbox 必须还在，处于"正在删除"。
	never(t, 150*time.Millisecond, "Pod 还没消失，BatchSandbox 就消失了", func() bool { o, _ := f.bs("web"); return o == nil })
	f.forgetPod("web-0")
	f.forgetPod("web-1")
	never(t, 100*time.Millisecond, "还剩一个 Pod，BatchSandbox 就消失了", func() bool { o, _ := f.bs("web"); return o == nil })
	f.forgetPod("web-2")
	eventually(t, "最后一个 Pod 消失之后放行", func() bool { o, _ := f.bs("web"); return o == nil })
	// 删除期间不能再补建 Pod。
	if got := f.podNames("web"); len(got) != 0 {
		t.Fatalf("删除中不该有新 Pod: %v", got)
	}
}

func TestDeletionDoesNotTrustTheCache(t *testing.T) {
	f := newFx(t, fxOpts{}).manual("batchsandboxes") // 注意：Pod 的 informer 不启动——缓存里永远没有 Pod
	f.createBS("web", 2)
	eventually(t, "缓存", func() bool { _, ok := f.m.Informer("batchsandboxes").Get("default", "web"); return ok })
	f.reconcile("web")
	eventually(t, "finalizer", func() bool {
		c, _ := f.m.Informer("batchsandboxes").Get("default", "web")
		return len(c.Metadata.Finalizers) > 0
	})
	f.reconcile("web") // 创建 Pod（缓存里看不到它们）
	if n := len(f.podNames("web")); n != 2 {
		t.Fatalf("应该已经创建了 2 个 Pod: %d", n)
	}
	f.bindAll("web")
	f.e.Store.Delete("batchsandboxes", "default", "web")
	eventually(t, "缓存看到删除标记", func() bool {
		c, _ := f.m.Informer("batchsandboxes").Get("default", "web")
		return c.Metadata.DeletionTimestamp != nil
	})

	res := f.reconcile("web")
	if o, _ := f.bs("web"); o == nil {
		t.Fatal("缓存说\"没有 Pod\"，但实际有：不能据此放行")
	}
	if res.RequeueAfter <= 0 {
		t.Fatalf("Pod 还没消失，应该稍后再来: %+v", res)
	}
	if !terminating(f.pod("web-0")) || !terminating(f.pod("web-1")) {
		t.Fatal("应该已经发出了删除")
	}
	f.forgetPod("web-0")
	f.forgetPod("web-1")
	f.reconcile("web")
	if o, _ := f.bs("web"); o != nil {
		t.Fatal("Pod 都没了，应该放行")
	}
}

func TestDeletionOnlyTouchesPodsOfThisGeneration(t *testing.T) {
	f := newFx(t, fxOpts{}).manual("batchsandboxes")
	f.createBS("web", 1)
	eventually(t, "缓存", func() bool { _, ok := f.m.Informer("batchsandboxes").Get("default", "web"); return ok })
	f.reconcile("web")
	eventually(t, "finalizer", func() bool {
		c, _ := f.m.Informer("batchsandboxes").Get("default", "web")
		return len(c.Metadata.Finalizers) > 0
	})
	// 一个标签一模一样，但属于上一代同名 BatchSandbox（UID 不同）的 Pod。
	ghost := &api.Object{Metadata: api.ObjectMeta{Name: "web-9", Namespace: "default",
		Labels:          map[string]string{core.LabelBatchSandboxName: "web"},
		OwnerReferences: []api.OwnerReference{{APIVersion: core.BatchSandboxAPIVersion, Kind: core.BatchSandboxKind, Name: "web", UID: "previous-generation", Controller: true}}}}
	ghost.SetSpec(template().Spec)
	if _, err := f.e.Store.Create("pods", ghost); err != nil {
		t.Fatal(err)
	}
	f.e.Store.Delete("batchsandboxes", "default", "web")
	eventually(t, "缓存看到删除标记", func() bool {
		c, _ := f.m.Informer("batchsandboxes").Get("default", "web")
		return c.Metadata.DeletionTimestamp != nil
	})
	f.reconcile("web")
	if terminating(f.pod("web-9")) || f.pod("web-9") == nil {
		t.Fatal("上一代的 Pod 不归这一代管")
	}
	if o, _ := f.bs("web"); o != nil {
		t.Fatal("这一代没有 Pod 了，该放行（上一代的 Pod 不该拦住它）")
	}
}

// ---- 失败 ----

func TestFailedPodMakesTheBatchFailedAndStopsReplacement(t *testing.T) {
	f := newFx(t, fxOpts{}).live()
	f.createBS("web", 3)
	eventually(t, "3 个 Pod", func() bool { return len(f.podNames("web")) == 3 })
	f.bind("web-0", "n1", "10.0.0.1")
	f.makeReady("web-0")
	eventually(t, "可用", func() bool { return f.status("web").Phase == core.BatchPhaseSucceed })

	f.setPodStatus("web-1", `{"phase":"Failed","reason":"Error"}`)
	eventually(t, "批次失败", func() bool { return f.status("web").Phase == core.BatchPhaseFailed })
	st := f.status("web")
	if c := st.Condition(core.BatchCondPodFailed); c == nil || c.Status != "True" || !strings.Contains(c.Message, "web-1") {
		t.Fatalf("PodFailed 条件: %+v", c)
	}
	if c := st.Condition(core.BatchCondReady); c == nil || c.Status != "False" || c.Reason != "Failed" {
		t.Fatalf("Ready 条件: %+v", c)
	}

	// 粘性：失败的批次不再补建 Pod——沙箱已经坏了，悄悄补一个新的会掩盖问题；也不会因为坏 Pod 消失而"复活"。
	f.forgetPod("web-1")
	f.forgetPod("web-2")
	never(t, 200*time.Millisecond, "失败的批次又创建了 Pod", func() bool { return f.pod("web-1") != nil || f.pod("web-2") != nil })
	if f.status("web").Phase != core.BatchPhaseFailed {
		t.Fatal("失败应该是粘性的")
	}
}

func TestAPodThatFailsWhileBeingDeletedIsNotAFailure(t *testing.T) {
	f := newFx(t, fxOpts{}).live()
	f.createBS("web", 2)
	eventually(t, "2 个 Pod", func() bool { return len(f.podNames("web")) == 2 })
	f.bindAll("web")
	f.setReplicas("web", 1)
	eventually(t, "web-1 终止中", func() bool { return terminating(f.pod("web-1")) })
	// 删除过程中容器被信号杀掉，留下失败的状态——这不是故障。
	f.setPodStatus("web-1", `{"phase":"Failed","reason":"Killed"}`)
	time.Sleep(150 * time.Millisecond)
	if st := f.status("web"); st.Phase == core.BatchPhaseFailed {
		t.Fatalf("缩容过程中被杀的 Pod 不能让批次失败: %+v", st)
	}
}
```

### 每个测试在守什么

**基本收敛**

- `TestCreatesPodsFromTheTemplate`：Pod 名、标签（系统标签覆盖模板同名标签）、ownerRef（`Controller=true`）、模板内容原样带过去。
- `TestFinalizerIsInstalledBeforeAnyPodIsCreated`：第一次 Reconcile 之后有 finalizer、**没有** Pod。
- `TestPoolBackedSandboxesAreLeftAlone`：有 `poolRef` 的对象，控制器不创建 Pod。
- `TestStatusAndEndpointsFollowThePods`：`Replicas`/`Allocated`/`Ready` 的含义——先让 web-2 就绪再缩容到 2，应该是 `Replicas=2, Ready=1`（被终止的 Pod 不算）。`endpoints` 是按编号排好的 IP 数组，未分配的位置是空串。
- `TestStatusIsNotRewrittenWhenNothingChanged`：稳定后继续 Reconcile，`StatusWrites` 和 `EndpointWrites` 不再增长。没有它，每次写 status 触发一次事件、事件触发一次 Reconcile、Reconcile 又写 status，CPU 烧光。

**缩放与修复**

- `TestScaleDownRemovesTheHighestIndexesFirst`：12 个缩到 9，删的是 9、10、11（数值序，不是字符串序），`Deletes==3`。
- `TestMissingPodIsReplacedAtTheSameIndex`：中间某个 Pod 没了，补回来的名字相同。
- `TestAGracefulDeletionDoesNotBlockOtherRepairsWhileItLasts`：web-2 正在终止，扩容到 4——web-3 照常创建，不能被卡住。
- `TestAPartialScaleDownNeverLeavesAHoleInTheMiddle`：缩容中途失败，剩下的一定是低编号的连续段。
- `TestOtherObjectsAreNeverTouched`：别人的 Pod、别的 BatchSandbox 的 Pod，一个字节都不动。
- `TestManyBatchSandboxesConvergeWithoutDuplicateRequests`：20 个批次×5，`Creates==100`、`CreateConflicts==0`。

**缓存滞后（这一课的核心）**

- `TestExpectationsPreventDuplicateCreatesUnderCacheLag`：Pod 的 informer **晚一点**才启动，期间多次 Reconcile，不能重复创建。
- `TestScaleDownUnderCacheLagDeletesEachPodOnce`：冻结 Pod 缓存后缩容，每个 Pod 只收到一次删除。
- `TestStaleSnapshotNeverDeletesAReplacementPod`：`Chaos.Hold()` 后，旧快照里的 web-2 其实已被换成新 UID 的 web-2，控制器用旧 UID 去删——必须被 UID 前提拒绝。
- `TestFailedCreateReleasesTheExpectationsOfTheRest`：创建中途失败，没发出的那几个期望值被释放，之后能自我恢复。
- `TestStatusIsNotRewrittenWhileTheCacheIsStale`：写完 status 后缓存还没追上，不能基于旧快照再写一次。
- `TestANameTakenByAForeignObject...`：被外来对象占名，报告冲突，且不卡死期望值。

**过期与删除**

- `TestExpiredBatchSandboxIsDeletedImmediately` / `TestBatchSandboxExpiresAtTheDeadline` / `TestExpireTimeCanBeExtended`：已过期立刻删；未过期**靠 RequeueAfter 自己醒来**（假时钟推进，过程中不触发任何别的事件）；延长 `expireTime` 后原来的闹钟作废。
- `TestDeletionWaitsForPodsToReallyDisappear`：Pod 还在终止中，BatchSandbox 不能消失；
- `TestDeletionDoesNotTrustTheCache`：删除阶段用**实时 List** 而不是缓存——缓存可能漏掉 Pod，漏掉一个就泄漏一个；
- `TestDeletionOnlyTouchesPodsOfThisGeneration`：同名但 UID 不同（上一代）的 Pod 不属于我们。

**失败**

- `TestFailedPodMakesTheBatchFailedAndStopsReplacement`：失败条件粘住，即使失败的 Pod 被删掉也不补位。
- `TestAPodThatFailsWhileBeingDeletedIsNotAFailure`：正在被我们自己删的 Pod 进入 Failed 不算失败（缩容时进程被杀，退出码非 0，是正常的）。

先跑一遍。

运行：

```bash
gofmt -l kube/ ; go vet ./kube/batchsandbox/ && go test -race -count=1 -v ./kube/batchsandbox/ 2>&1 | grep -E '^(--- |ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestCreatesPodsFromTheTemplate (0.03s)
--- PASS: TestFinalizerIsInstalledBeforeAnyPodIsCreated (0.02s)
--- PASS: TestPoolBackedSandboxesAreLeftAlone (0.17s)
--- PASS: TestStatusAndEndpointsFollowThePods (0.16s)
--- PASS: TestStatusIsNotRewrittenWhenNothingChanged (0.29s)
--- PASS: TestScaleDownRemovesTheHighestIndexesFirst (0.31s)
--- PASS: TestMissingPodIsReplacedAtTheSameIndex (0.02s)
--- PASS: TestAGracefulDeletionDoesNotBlockOtherRepairsWhileItLasts (0.04s)
--- PASS: TestOtherObjectsAreNeverTouched (0.05s)
--- PASS: TestManyBatchSandboxesConvergeWithoutDuplicateRequests (0.47s)
--- PASS: TestExpectationsPreventDuplicateCreatesUnderCacheLag (0.02s)
--- PASS: TestScaleDownUnderCacheLagDeletesEachPodOnce (0.08s)
--- PASS: TestStaleSnapshotNeverDeletesAReplacementPod (0.33s)
--- PASS: TestFailedCreateReleasesTheExpectationsOfTheRest (0.02s)
--- PASS: TestStatusIsNotRewrittenWhileTheCacheIsStale (0.32s)
--- PASS: TestAPartialScaleDownNeverLeavesAHoleInTheMiddle (0.04s)
--- PASS: TestANameTakenByAForeignObjectIsReportedAndDoesNotWedgeTheExpectations (0.02s)
--- PASS: TestExpiredBatchSandboxIsDeletedImmediately (0.01s)
--- PASS: TestBatchSandboxExpiresAtTheDeadline (0.22s)
--- PASS: TestExpireTimeCanBeExtended (0.26s)
--- PASS: TestDeletionWaitsForPodsToReallyDisappear (0.28s)
--- PASS: TestDeletionDoesNotTrustTheCache (0.03s)
--- PASS: TestDeletionOnlyTouchesPodsOfThisGeneration (0.02s)
--- PASS: TestFailedPodMakesTheBatchFailedAndStopsReplacement (0.23s)
--- PASS: TestAPodThatFailsWhileBeingDeletedIsNotAFailure (0.17s)
PASS
ok  	example.com/miniosb/kube/batchsandbox	4.652s
```

## 第 4 步：端到端——真调度器、真 kubelet、真进程

前面的测试都是"手动摆好缓存"。最后要证明整条链真的能转起来：调度器把 Pod 绑到 n1，kubelet 拉起进程（`procRuntime` 按 `POD_NAME` 区分），探针 `true` 通过，BatchSandbox 汇总出 `endpoints`；缩容时进程真的被杀；删除 BatchSandbox 时，要等所有进程真的死了才消失。

第二个端到端：其中一个沙箱的进程崩溃，整个批次变成 `Failed`，**其它沙箱不受打扰**、也没有替换。

**新建 `kube/batchsandbox/e2e_test.go`**

```go
package batchsandbox

import (
	"context"
	"os"
	"strconv"
	"strings"
	"sync"
	"syscall"
	"testing"
	"time"

	"example.com/miniosb/internal/kubetest"
	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/controller"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/kube/kubelet"
	"example.com/miniosb/kube/scheduler"
)

// procRuntime 包住真正的运行时，按 Pod 记下每个容器进程，测试结束时一个不剩地杀掉。
type procRuntime struct {
	inner kubelet.Runtime
	mu    *sync.Mutex
	procs map[string]kubelet.Proc // 按 POD_NAME 索引
}

func (r procRuntime) Start(spec kubelet.ProcSpec) (kubelet.Proc, error) {
	p, err := r.inner.Start(spec)
	if err == nil {
		name := spec.Env["POD_NAME"]
		r.mu.Lock()
		r.procs[name] = p
		r.mu.Unlock()
	}
	return p, err
}

func (r procRuntime) get(pod string) kubelet.Proc {
	r.mu.Lock()
	defer r.mu.Unlock()
	return r.procs[pod]
}

func alive(pid int) bool {
	if syscall.Kill(pid, 0) != nil {
		return false
	}
	b, err := os.ReadFile("/proc/" + strconv.Itoa(pid) + "/stat")
	if err != nil {
		return false
	}
	for i := len(b) - 1; i >= 0; i-- {
		if b[i] == ')' && i+2 < len(b) {
			return b[i+2] != 'Z' // 僵尸已经死了
		}
	}
	return true
}

// stack 是真实的整条链路：apiserver + 调度器 + kubelet（真进程） + BatchSandbox 控制器 + GC。
type stack struct {
	t   *testing.T
	e   *kubetest.Env
	rt  procRuntime
	rec *Reconciler
}

func newStack(t *testing.T) *stack {
	t.Helper()
	e := kubetest.New(t, 0, core.NodeResource, core.PodResource, core.LeaseResource, core.BatchSandboxResource)
	m := controller.NewManager(e.Client, controller.ManagerOptions{RetryDelay: 20 * time.Millisecond, Logf: t.Logf})
	if _, err := scheduler.New(m, scheduler.Options{RetryAfter: 100 * time.Millisecond}); err != nil {
		t.Fatal(err)
	}
	rec, _, err := Setup(m, Options{Workers: 2})
	if err != nil {
		t.Fatal(err)
	}
	controller.NewGC(m, []controller.ResourceType{{Plural: "batchsandboxes", Kind: core.BatchSandboxKind}, {Plural: "pods", Kind: "Pod"}})

	s := &stack{t: t, e: e, rec: rec, rt: procRuntime{inner: kubelet.ExecRuntime{}, mu: &sync.Mutex{}, procs: map[string]kubelet.Proc{}}}
	t.Cleanup(func() {
		s.rt.mu.Lock()
		defer s.rt.mu.Unlock()
		for _, p := range s.rt.procs {
			p.Signal(syscall.SIGKILL)
		}
	})
	k, err := kubelet.New(kubelet.Options{
		NodeName: "n1", Client: e.Client, RootDir: t.TempDir(), Runtime: s.rt, Logf: t.Logf, PortLo: 45000, PortHi: 45100,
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

func (s *stack) createSandbox(name string, replicas int) {
	s.t.Helper()
	tpl := template()
	tpl.Spec.Containers[0].Env = nil
	tpl.Spec.Containers[0].ReadinessProbe = &core.Probe{Exec: []string{"true"}, PeriodMillis: 50}
	spec := core.BatchSandboxSpec{Replicas: &replicas, Template: tpl}
	o := &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: "default"}}
	o.SetSpec(spec)
	if _, err := s.e.Client.Resource("batchsandboxes").Create(context.Background(), o); err != nil {
		s.t.Fatal(err)
	}
}

func (s *stack) status(name string) (core.BatchSandboxStatus, *api.Object) {
	o, err := s.e.Store.Get("batchsandboxes", "default", name)
	if err != nil {
		return core.BatchSandboxStatus{}, nil
	}
	b, _ := core.BatchSandboxFromObject(o)
	return b.Status, o
}

func TestEndToEndASandboxBatchComesUpScalesAndGoesAway(t *testing.T) {
	s := newStack(t)
	s.createSandbox("sbx", 3)
	eventually(t, "3 个沙箱全部就绪", func() bool {
		st, _ := s.status("sbx")
		return st.Ready == 3 && st.Allocated == 3 && st.Phase == core.BatchPhaseSucceed
	})
	eventually(t, "endpoints 写好", func() bool {
		_, o := s.status("sbx")
		return o.Metadata.Annotations[core.AnnotationEndpoints] == `["127.0.0.1","127.0.0.1","127.0.0.1"]`
	})
	pids := map[string]int{}
	for _, n := range []string{"sbx-0", "sbx-1", "sbx-2"} {
		p := s.rt.get(n)
		if p == nil || !alive(p.PID()) {
			t.Fatalf("%s 的进程应该在运行", n)
		}
		pids[n] = p.PID()
	}

	// 缩容：序号最大的那个沙箱被优雅终止，进程真的停了，Pod 对象才消失。
	patch := []byte(`{"spec":{"replicas":2}}`)
	if _, err := s.e.Client.Resource("batchsandboxes").Patch(context.Background(), "default", "sbx", "", patch); err != nil {
		t.Fatal(err)
	}
	eventually(t, "sbx-2 的进程停了，Pod 消失", func() bool {
		_, err := s.e.Store.Get("pods", "default", "sbx-2")
		return api.IsNotFound(err) && !alive(pids["sbx-2"])
	})
	eventually(t, "status 追上", func() bool {
		st, _ := s.status("sbx")
		return st.Replicas == 2 && st.Ready == 2 && st.ObservedGeneration == 2
	})
	if !alive(pids["sbx-0"]) || !alive(pids["sbx-1"]) {
		t.Fatal("缩容不该影响其他沙箱")
	}
	eventually(t, "endpoints 跟着缩短", func() bool {
		_, o := s.status("sbx")
		return o.Metadata.Annotations[core.AnnotationEndpoints] == `["127.0.0.1","127.0.0.1"]`
	})

	// 删除：BatchSandbox 消失的那一刻，所有进程都已经停了。
	if err := s.e.Client.Resource("batchsandboxes").Delete(context.Background(), "default", "sbx"); err != nil {
		t.Fatal(err)
	}
	eventually(t, "BatchSandbox 消失", func() bool { _, o := s.status("sbx"); return o == nil })
	for n, pid := range pids {
		if alive(pid) {
			t.Fatalf("BatchSandbox 已经消失了，%s 的进程(%d)还活着——finalizer 没有起作用", n, pid)
		}
	}
	if items, _ := s.e.Client.Resource("pods").List(context.Background(), "default", ""); len(items.Items) != 0 {
		t.Fatalf("不该剩下 Pod: %d", len(items.Items))
	}
}

func TestEndToEndACrashedSandboxFailsTheBatchWithoutDisturbingTheOthers(t *testing.T) {
	s := newStack(t)
	s.createSandbox("sbx", 3)
	eventually(t, "3 个沙箱全部就绪", func() bool { st, _ := s.status("sbx"); return st.Ready == 3 })
	victim := s.rt.get("sbx-1")
	syscall.Kill(-victim.PID(), syscall.SIGKILL) // 沙箱里的进程崩了（RestartNever：kubelet 不会重启它）

	eventually(t, "批次失败", func() bool { st, _ := s.status("sbx"); return st.Phase == core.BatchPhaseFailed })
	st, _ := s.status("sbx")
	if c := st.Condition(core.BatchCondPodFailed); c == nil || c.Status != "True" || !strings.Contains(c.Message, "sbx-1") {
		t.Fatalf("PodFailed 条件应该指出是哪个 Pod: %+v", c)
	}
	for _, n := range []string{"sbx-0", "sbx-2"} {
		if p := s.rt.get(n); !alive(p.PID()) {
			t.Fatalf("%s 不该受影响", n)
		}
	}
	// 失败是粘性的：失败的 Pod 被人删掉，也不会被悄悄补一个新的。
	if err := s.e.Client.Resource("pods").ForceDelete(context.Background(), "default", "sbx-1", ""); err != nil {
		t.Fatal(err)
	}
	time.Sleep(300 * time.Millisecond)
	if _, err := s.e.Store.Get("pods", "default", "sbx-1"); !api.IsNotFound(err) {
		t.Fatalf("失败的批次不该补建 Pod: %v", err)
	}
	if st, _ := s.status("sbx"); st.Phase != core.BatchPhaseFailed {
		t.Fatalf("应该保持失败: %+v", st)
	}
}
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/batchsandbox/ && go test -race -count=3 -v -run EndToEnd ./kube/batchsandbox/ 2>&1 | grep -E '^(--- |ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestEndToEndASandboxBatchComesUpScalesAndGoesAway (0.18s)
--- PASS: TestEndToEndACrashedSandboxFailsTheBatchWithoutDisturbingTheOthers (0.42s)
--- PASS: TestEndToEndASandboxBatchComesUpScalesAndGoesAway (0.18s)
--- PASS: TestEndToEndACrashedSandboxFailsTheBatchWithoutDisturbingTheOthers (0.42s)
--- PASS: TestEndToEndASandboxBatchComesUpScalesAndGoesAway (0.13s)
--- PASS: TestEndToEndACrashedSandboxFailsTheBatchWithoutDisturbingTheOthers (0.43s)
PASS
ok  	example.com/miniosb/kube/batchsandbox	2.788s
```

运行：

```bash
go test -race -count=1 ./kube/...
```

你应该看到（节选，时间/数字会略有出入）：

```
?   	example.com/miniosb/kube/api	[no test files]
ok  	example.com/miniosb/kube/apiserver	1.304s
ok  	example.com/miniosb/kube/batchsandbox	5.448s
ok  	example.com/miniosb/kube/client	1.069s
ok  	example.com/miniosb/kube/controller	4.837s
ok  	example.com/miniosb/kube/core	1.037s
ok  	example.com/miniosb/kube/informer	2.132s
ok  	example.com/miniosb/kube/kubelet	19.804s
ok  	example.com/miniosb/kube/nodelifecycle	4.820s
ok  	example.com/miniosb/kube/scheduler	3.281s
ok  	example.com/miniosb/kube/workqueue	1.151s
```

## 第 5 步：变异验证

36 个变异，覆盖这一课的每一条保护：

- **校验**：模板可被修改 / poolRef 可被修改 / 模板与 poolRef 不互斥 / 副本数无上限 / 名字长度不限 / 模板里的 Pod 规格不校验 / 条件的 `lastTransitionTime` 每次都刷新；
- **finalizer 与删除**：不挂 finalizer / 删除时不处理 / 删除时读缓存而不是实时查询 / 不看 Pod 属于哪一代 / Pod 还没消失就放行；
- **到期**：到期不删除 / **到期不自己醒来**；
- **池化**：池化的沙箱也被直接创建 Pod；
- **创建与期望值**：不看期望值 / 不记账 / 创建失败时不替没来得及尝试的抵消 / 优雅删除不抵消期望值 / 名字被占时不抵消 / 名字被占时不报错 / 终止中的 Pod 不算占着名字 / 已经在终止的 Pod 被重复删除；
- **缩放与归属**：缩容从小序号开始删 / 序号按字典序排 / 缩容删除不带 UID 前置条件 / 把同命名空间的所有 Pod 当成自己的 / 模板标签可以覆盖系统标签；
- **状态**：失败不是粘性的 / 删除中的 Pod 也算失败 / 终止中的 Pod 也算就绪 / status 没变化也写 / endpoints 没变化也写 / 还没分配任何 Pod 就写全是空串的 endpoints / 不等缓存追上自己的写入 / 写完不记录版本号。

"到期不自己醒来"这个变异**第一次存活了**：原来的测试用 `advanceUntil` 不断推进假时钟，而假时钟推进会顺带触发队列里各种零散的重试定时器——它们让控制器"碰巧"醒了，掩盖了 `RequeueAfter` 被拿掉的事实。修法：先把这些零散定时器冲掉，之后让控制器醒来的就只剩它自己登记的那一个。**测试要证明的信号必须是唯一的触发源**，否则任何一个不相关的事件都可能替被测代码把活干了。（同样的现象在缓存滞后测试里也出现过：另一个 Pod 的 Delete 事件恰好满足了期望值，把"期望值没清零"的 bug 遮住了——所以最终这些测试改成让 Pod 的 informer 晚启动，或直接冻结。）

**新建 `demo/mutate-batchsandbox.sh`**

```bash
#!/usr/bin/env bash
# 变异测试（O.20）：逐个拆掉 BatchSandbox 控制器和校验里的保护，确认对应的测试会变红。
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

C=batchsandbox
REC='/^func (r \*Reconciler) Reconcile(/,/^}/'
DEL='/^func (r \*Reconciler) reconcileDeletion(/,/^}/'
SCALE='/^func (r \*Reconciler) scale(/,/^}/'

# ---- 校验（core）----
V='TestValidateBatchSandbox|TestBatchSandboxConditions'
try "模板可以被修改" core batchsandbox.go 's|if !bytes.Equal(a, b) {|if false \&\& !bytes.Equal(a, b) {|' "$V"
try "poolRef 可以被修改" core batchsandbox.go 's|if os.PoolRef != s.PoolRef {|if false {|' "$V"
try "模板和 poolRef 不互斥" core batchsandbox.go 's|case s.Template != nil \&\& s.PoolRef != "":|case false:|' "$V"
try "副本数不设上限" core batchsandbox.go 's/r < 0 || r > MaxBatchReplicas/r < 0/' "$V"
try "名字长度不限" core batchsandbox.go 's|len(next.Metadata.Name) > maxBatchNameLen|false|' "$V"
try "模板里的 Pod 规格不校验" core batchsandbox.go 's|if err := ValidatePod(\&api.Object{Spec: raw}, nil); err != nil {|if err := ValidatePod(\&api.Object{Spec: raw}, nil); false \&\& err != nil {|' "$V"
try "条件的 lastTransitionTime 每次都更新" core batchsandbox.go 's|if c.Status != status {|if true {|' "$V"

# ---- finalizer 与删除 ----
try "不挂 finalizer" $C controller.go "$REC s|if !slices.Contains(o.Metadata.Finalizers, core.FinalizerPodCleanup) {|if false {|" 'TestFinalizerIsInstalled|TestDeletion|EndToEnd'
try "删除时不处理（以为没有 finalizer）" $C controller.go "$DEL s|if !slices.Contains(o.Metadata.Finalizers, core.FinalizerPodCleanup) {|if true {|" 'TestDeletionWaits|EndToEnd'
try "删除时读缓存而不是实时查询" $C controller.go 's|l, err := res.List(ctx, o.Metadata.Namespace, core.LabelBatchSandboxName+"="+o.Metadata.Name)|l, err := \&api.List{}, error(nil)|' 'TestDeletionDoesNotTrustTheCache|EndToEnd'
try "删除时不看 Pod 属于哪一代" $C controller.go 's/ref == nil || ref.UID != o.Metadata.UID {/ref == nil || ref.UID != o.Metadata.UID \&\& false {/' 'TestDeletionOnlyTouchesPodsOfThisGeneration'
try "Pod 还没消失就放行" $C controller.go "$DEL s|if remaining > 0 {|if false {|" 'TestDeletion|EndToEnd'

# ---- 到期 ----
try "到期不删除" $C controller.go "$REC s|if !e.After(now) {|if false {|" 'TestExpired|TestBatchSandboxExpires'
try "到期不自己醒来" $C controller.go 's|result := controller.Result{RequeueAfter: untilExpire}|result := controller.Result{}; _ = untilExpire|' 'TestBatchSandboxExpiresAtTheDeadline'

# ---- 创建与期望值 ----
try "池化的沙箱也被直接创建 Pod" $C controller.go "$REC s|if b.Spec.PoolRef != \"\" {|if false {|" 'TestPoolBacked'
try "不看期望值" $C controller.go "$REC s|if !r.exp.Satisfied(key) {|if false {|" 'TestExpectationsPrevent|TestScaleDownUnderCacheLag|TestFailedCreate|TestMany'
try "不记账" $C controller.go "$SCALE s|r.exp.Expect(key, len(missing), len(extra))|r.exp.Expect(key, 0, 0)|" 'TestExpectationsPrevent|TestScaleDownUnderCacheLag|TestMany'
try "创建失败时不替没来得及尝试的抵消" $C controller.go "$SCALE { /for range missing\[n+1:\] {/,/^\t\t\t}/ s|r.exp.CreationObserved(key)|_ = key| }" 'TestFailedCreate'
try "优雅删除不抵消期望值（要等到 Pod 真的消失）" $C controller.go 's|r.exp.DeletionObserved(controller.Request{Namespace: cur.Metadata.Namespace, Name: ref.Name}.String())|_ = ref|' 'TestAGracefulDeletion'
try "名字被占时不抵消" $C controller.go "$SCALE { /case api.IsAlreadyExists(err):/,/taken = err/ s|r.exp.CreationObserved(key)|_ = key| }" 'TestANameTaken'
try "名字被占时不报错" $C controller.go "$SCALE s|taken = err|_ = err|" 'TestANameTaken'
try "终止中的 Pod 不算占着名字" $C controller.go "$SCALE s|byIdx\[idx\] = p\$|if p.Metadata.DeletionTimestamp == nil { byIdx[idx] = p }|" 'TestScaleDownRemoves'
try "已经在终止的 Pod 被重复删除" $C controller.go "$SCALE s/idx >= desired \&\& p.Metadata.DeletionTimestamp == nil/idx >= desired/" 'TestScaleDownRemoves|TestEndToEndASandbox'
try "缩容从小序号开始删" $C controller.go "$SCALE s|podSortKey(extra\[i\]) > podSortKey(extra\[j\])|podSortKey(extra[i]) < podSortKey(extra[j])|" 'TestAPartialScaleDown'
try "序号按字典序排" $C controller.go 's|return fmt.Sprintf("%08d", idx)|return strconv.Itoa(idx)|' 'TestScaleDownRemoves|TestAPartialScaleDown'
try "缩容删除不带 UID 前置条件" $C controller.go "$SCALE s|err := res.DeleteWithUID(ctx, p.Metadata.Namespace, p.Metadata.Name, p.Metadata.UID)\$|err := res.Delete(ctx, p.Metadata.Namespace, p.Metadata.Name)|" 'TestStaleSnapshotNeverDeletes'
try "把同命名空间的所有 Pod 当成自己的" $C controller.go 's|owned, err := r.pods.ByIndex(IndexControllerUID, o.Metadata.UID)|owned, err := r.pods.List(o.Metadata.Namespace, nil), error(nil)|' 'TestOtherObjects'
try "模板标签可以覆盖系统标签" $C controller.go 's|^\tlabels\[core.LabelBatchSandboxName\] = o.Metadata.Name.*$|\t_ = o|' 'TestCreatesPodsFromTheTemplate'

# ---- 状态 ----
try "失败不是粘性的" $C controller.go 's|sticky := failed != nil \&\& failed.Status == "True"|sticky := failed != nil \&\& false|' 'TestFailedPodMakesTheBatchFailed'
try "删除中的 Pod 也算失败" $C controller.go '/^func podFailure(/,/^}/ s|if p.Metadata.DeletionTimestamp != nil {|if false {|' 'TestAPodThatFailsWhileBeingDeleted'
try "终止中的 Pod 也算就绪" $C controller.go 's|p.Metadata.DeletionTimestamp == nil \&\& ps.Phase == core.PhaseRunning|ps.Phase == core.PhaseRunning|' 'TestStatusAndEndpointsFollow'
try "status 没变化也写" $C controller.go 's|if string(cur) == string(want) {|if false \&\& string(cur) == string(want) {|' 'TestStatusIsNotRewrittenWhenNothingChanged'
try "endpoints 没变化也写" $C controller.go 's/if cur == string(raw) || (!exists \&\& string(raw) == "\[\]") {/if cur == "\\x00never" || (!exists \&\& string(raw) == "[]") {/' 'TestStatusIsNotRewrittenWhenNothingChanged'
try "还没分配任何 Pod 就写全是空串的 endpoints" $C controller.go 's|if !exists \&\& allEmpty {|if false \&\& allEmpty {|' 'TestStatusAndEndpointsFollow'
try "不等缓存追上自己的写入" $C controller.go "$REC s|if satisfied, waited := r.rvExp.satisfied(key, o); !satisfied \&\& waited < staleTimeout {|if satisfied, waited := r.rvExp.satisfied(key, o); false \&\& !satisfied \&\& waited < staleTimeout {|" 'TestStatusIsNotRewrittenWhileTheCacheIsStale|TestFailedPodMakesTheBatchFailed'
try "写完不记录版本号" $C controller.go 's|r.rvExp.expect(controller.RequestFor(o).String(), out)|_ = out|' 'TestStatusIsNotRewrittenWhileTheCacheIsStale|TestFailedPodMakesTheBatchFailed'

exit $rc
```

运行：

```bash
bash demo/mutate-batchsandbox.sh
```

你应该看到（节选，时间/数字会略有出入）：

```
✓ 变异被抓住: 模板可以被修改
    --- FAIL: TestValidateBatchSandboxUpdate (0.00s)
✓ 变异被抓住: poolRef 可以被修改
    --- FAIL: TestValidateBatchSandboxUpdate (0.00s)
✓ 变异被抓住: 模板和 poolRef 不互斥
    --- FAIL: TestValidateBatchSandboxCreate (0.00s)
✓ 变异被抓住: 副本数不设上限
    --- FAIL: TestValidateBatchSandboxCreate (0.00s)
✓ 变异被抓住: 名字长度不限
    --- FAIL: TestValidateBatchSandboxCreate (0.00s)
✓ 变异被抓住: 模板里的 Pod 规格不校验
    --- FAIL: TestValidateBatchSandboxCreate (0.00s)
✓ 变异被抓住: 条件的 lastTransitionTime 每次都更新
    --- FAIL: TestBatchSandboxConditions (0.00s)
✓ 变异被抓住: 不挂 finalizer
    --- FAIL: TestFinalizerIsInstalledBeforeAnyPodIsCreated (0.01s)
✓ 变异被抓住: 删除时不处理（以为没有 finalizer）
    --- FAIL: TestDeletionWaitsForPodsToReallyDisappear (5.01s)
✓ 变异被抓住: 删除时读缓存而不是实时查询
    --- FAIL: TestDeletionDoesNotTrustTheCache (0.01s)
✓ 变异被抓住: 删除时不看 Pod 属于哪一代
    --- FAIL: TestDeletionOnlyTouchesPodsOfThisGeneration (0.01s)
✓ 变异被抓住: Pod 还没消失就放行
    --- FAIL: TestDeletionWaitsForPodsToReallyDisappear (0.01s)
✓ 变异被抓住: 到期不删除
    --- FAIL: TestExpiredBatchSandboxIsDeletedImmediately (5.01s)
✓ 变异被抓住: 到期不自己醒来
    --- FAIL: TestBatchSandboxExpiresAtTheDeadline (5.12s)
✓ 变异被抓住: 池化的沙箱也被直接创建 Pod
    --- FAIL: TestPoolBackedSandboxesAreLeftAlone (0.01s)
✓ 变异被抓住: 不看期望值
    --- FAIL: TestExpectationsPreventDuplicateCreatesUnderCacheLag (0.01s)
✓ 变异被抓住: 不记账
    --- FAIL: TestExpectationsPreventDuplicateCreatesUnderCacheLag (0.01s)
✓ 变异被抓住: 创建失败时不替没来得及尝试的抵消
    --- FAIL: TestFailedCreateReleasesTheExpectationsOfTheRest (5.01s)
✓ 变异被抓住: 优雅删除不抵消期望值（要等到 Pod 真的消失）
    --- FAIL: TestAGracefulDeletionDoesNotBlockOtherRepairsWhileItLasts (5.01s)
✓ 变异被抓住: 名字被占时不抵消
    --- FAIL: TestANameTakenByAForeignObjectIsReportedAndDoesNotWedgeTheExpectations (5.01s)
✓ 变异被抓住: 名字被占时不报错
    --- FAIL: TestANameTakenByAForeignObjectIsReportedAndDoesNotWedgeTheExpectations (0.01s)
✓ 变异被抓住: 终止中的 Pod 不算占着名字
    --- FAIL: TestScaleDownRemovesTheHighestIndexesFirst (0.22s)
✓ 变异被抓住: 已经在终止的 Pod 被重复删除
    --- FAIL: TestScaleDownRemovesTheHighestIndexesFirst (0.12s)
✓ 变异被抓住: 缩容从小序号开始删
    --- FAIL: TestAPartialScaleDownNeverLeavesAHoleInTheMiddle (0.02s)
✓ 变异被抓住: 序号按字典序排
    --- FAIL: TestScaleDownRemovesTheHighestIndexesFirst (5.01s)
✓ 变异被抓住: 缩容删除不带 UID 前置条件
    --- FAIL: TestStaleSnapshotNeverDeletesAReplacementPod (0.31s)
✓ 变异被抓住: 把同命名空间的所有 Pod 当成自己的
    --- FAIL: TestOtherObjectsAreNeverTouched (5.00s)
✓ 变异被抓住: 模板标签可以覆盖系统标签
    --- FAIL: TestCreatesPodsFromTheTemplate (0.01s)
✓ 变异被抓住: 失败不是粘性的
    --- FAIL: TestFailedPodMakesTheBatchFailedAndStopsReplacement (0.01s)
✓ 变异被抓住: 删除中的 Pod 也算失败
    --- FAIL: TestAPodThatFailsWhileBeingDeletedIsNotAFailure (0.16s)
✓ 变异被抓住: 终止中的 Pod 也算就绪
    --- FAIL: TestStatusAndEndpointsFollowThePods (5.12s)
✓ 变异被抓住: status 没变化也写
    --- FAIL: TestStatusIsNotRewrittenWhenNothingChanged (0.26s)
✓ 变异被抓住: endpoints 没变化也写
    --- FAIL: TestStatusIsNotRewrittenWhenNothingChanged (0.27s)
✓ 变异被抓住: 还没分配任何 Pod 就写全是空串的 endpoints
    --- FAIL: TestStatusAndEndpointsFollowThePods (0.01s)
✓ 变异被抓住: 不等缓存追上自己的写入
    --- FAIL: TestStatusIsNotRewrittenWhileTheCacheIsStale (0.31s)
✓ 变异被抓住: 写完不记录版本号
    --- FAIL: TestStatusIsNotRewrittenWhileTheCacheIsStale (0.31s)
```

## 这一课留下的缺口

1. **池化（`poolRef`）原样放过。** 这是下一课：Pool 控制器负责预热一批 Pod，BatchSandbox 从池里**领取**而不是创建。核心难点是多个 BatchSandbox 同时抢同一批 Pod 时的原子分配。
2. **没有滚动更新。** 模板不可变，这是用校验换来的简单；真要改，只能删了重建。
3. **失败后不自愈。** `Failed` 是终态，除非用户删除重建。真实场景可能需要重试策略。
4. **缩容只按编号选。** 不考虑哪个沙箱里有用户数据、哪个空闲。上游的 `scale` 也只补缺失的编号，不缩容——这里的缩容是我们加的。
5. **`expireTime` 精度依赖 RequeueAfter。** 控制器重启后靠 informer 重新列出对象再算一遍，不会漏；但没有任何"到期前通知"。
6. **endpoints 是 annotation。** 大批量时 annotation 有大小上限（总计 256KB）。1000 个 IP 约 20KB，在范围内，但再大就要换载体。
7. **没有 Event 记录。** 创建失败、冲突、过期都只更新 status 和日志。

下一课（O.21）：Pool 控制器——预热池，与"领取"的原子分配。

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 缓存滞后时再次创建 Pod | `AlreadyExists` 满天飞，或把刚创建的当成多余删掉；用 expectations 等到看见自己创建的对象 |
| 缩容时随便删 Pod | 可能删掉用户在用的低编号沙箱；固定从最大编号删起 |
| Pod 失败后自动替换 | 沙箱里可能有用户写了一半的数据；标 Failed 并停止替换，交给用户决策 |
| 没有 finalizer，BatchSandbox 删除后 Pod 仍在 | 子资源成为孤儿；finalizer 等 Pod 真正消失后才放行 |
| 过期判断用本机 `time.Now()` 且不可注入 | 测试无法推进时间；时钟可注入，测试里用假时钟 |

## 思考题

1. （原理）为什么 BatchSandbox 失败后不替换，而 Deployment 会替换？
2. （变形）`poolRef` 与 `template` 同时给会怎样？
3. （场景）BatchSandbox 删不掉，一直 Terminating，怎么查？

## 艾宾浩斯复习区

**次日**：不看代码，说出 BatchSandbox 控制器的五条职责。
**第 4 天**：手写“扩缩容”决策函数：输入现有编号集合和 replicas，输出要创建和要删除的编号。

- 答案要点（先自己做，再看答案）
    1. Deployment 的 Pod 无状态，替换无害；沙箱是有状态的，里面可能有用户的文件和进程。悄悄替换会让用户丢数据而不自知，报错让用户决定更安全。
    2. 校验拒绝（二选一）：前者从预热池领 Pod，后者现场造 Pod，两种语义不能混。
    3. 看 finalizer 是否还在，以及 Pod 是否真的都消失了；Pod 卡在 Terminating 通常是 kubelet 的优雅终止没完成。

> ⚠️
>
> **需核对**：CRD 字段按 OpenSandbox 的 `BatchSandbox` 主要字段复刻，细节以官方为准。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.19 kubelet 重启：认领还在跑的进程，清理没人要的孤儿](O.19-kubelet-%E9%87%8D%E5%90%AF%EF%BC%9A%E8%AE%A4%E9%A2%86%E8%BF%98%E5%9C%A8%E8%B7%91%E7%9A%84%E8%BF%9B%E7%A8%8B%EF%BC%8C%E6%B8%85%E7%90%86%E6%B2%A1%E4%BA%BA%E8%A6%81%E7%9A%84%E5%AD%A4%E5%84%BF.md)　｜　下一篇：[O.21 Pool 控制器：预热池与原子分配](O.21-Pool-%E6%8E%A7%E5%88%B6%E5%99%A8%EF%BC%9A%E9%A2%84%E7%83%AD%E6%B1%A0%E4%B8%8E%E5%8E%9F%E5%AD%90%E5%88%86%E9%85%8D.md)
