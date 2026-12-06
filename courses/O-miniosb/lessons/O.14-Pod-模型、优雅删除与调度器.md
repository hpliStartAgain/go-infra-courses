# O.14 Pod 模型、优雅删除与调度器

> 必修 ｜ 建议 150 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 150 分钟｜前置：O.11、O.12、O.13｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

给控制平面装上真正的工作负载：**Pod 与 Node 的数据模型**，API 的两个新机制（**优雅删除**——`deletionTimestamp`+宽限期；**校验与不可变**——spec 创建后基本不可变，调度器只能把 `nodeName` 从空设为某节点一次），以及**调度器**（过滤、打分、绑定、assume 缓存）。四条铁律：spec 基本不可变；status 有多个写者必须互不覆盖；删除不是瞬间的；调度是“提交”动作而不是修改。

## 为什么要有这一课（和你的工作的联系）

沙箱最终就是一个 Pod。理解 Pod 的生命周期和“为什么 spec 不能改”，才能理解 OpenSandbox 的 Pool 为什么用标签/注解标记“已分配”，以及沙箱的“创建中/运行中/终止中/失败”这些状态从哪里来。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `14-o14`。
前三课造了"控制平面"。现在要给它**装上真正的工作负载**：Pod 和 Node。OpenSandbox 的每个沙箱最终就是一个 Pod——里面跑着用户的工作负载、`execd`（第一部分写的那个）、可能还有 egress 边车。理解 Pod 的生命周期，才能理解沙箱的"创建中 / 运行中 / 终止中 / 失败"这些状态是从哪里来的。

本课和下一课分工如下：

| 课 | 内容 |
| --- | --- |
| **O.14（本课）** | Pod/Node 数据模型 → API 的两个新机制（**优雅删除**、**校验与不可变**）→ **调度器**（过滤、打分、绑定、assume 缓存） |
| O.15 | **kubelet**：把调度到本节点的 Pod 变成真实的进程——init 容器、端口、重启与退避、探针、优雅终止、节点心跳 |

## 先把 Pod 的四条铁律记牢

1. **spec 创建后（基本）不可变。** 想"改一个 Pod"，答案是删了重建。唯一的例外是调度器写 `spec.nodeName`（从空变成某个节点，且只能设置一次）。这条规则的后果非常深远——所以 OpenSandbox 的 Pool 用**标签和注解**来标记"这个预热 Pod 已经分配给了哪个沙箱"，而不是改 spec。
2. **status 有多个写者，必须能互不覆盖。** 调度器写 `PodScheduled`，kubelet 写 `Ready`、容器状态、IP。真实 Kubernetes 的 `conditions` 是数组，用 *strategic merge patch* 按 `type` 合并；我们改成 **map**（key 是 type），这样普通的 JSON merge patch 就能逐 key 合并。
3. **删除不是瞬间的。** `DELETE` 一个已调度的 Pod，只是给它打上 `deletionTimestamp`（=现在+宽限期），Pod 进入 **Terminating**；由 kubelet 负责停掉进程，然后**强制删除**（宽限期 0）才让对象真正消失。从未被调度的 Pod 没有进程要停，直接删除。
4. **调度是一个"提交"动作，不是修改。** 调度器不是随便改 `spec.nodeName`，它在做**绑定**——并且它的决策依赖"每个节点上已经有多少资源被占用"，而这份数据来自**滞后**的缓存（和上一课的 expectations 是同一类问题，解法叫 *assume cache*）。

**第 1 步：给 API 补三样东西**，它们都是为 Pod 准备的，但实现是通用的：

1. `ObjectMeta.DeletionGracePeriodSeconds`：宽限期秒数。
2. `Resource.GracePeriod`：资源类型提供一个函数，告诉 Store"删除这个对象时默认的宽限期是多少"；`DELETE ?gracePeriodSeconds=N` 可显式覆盖，`0` 表示强制删除。
3. `Resource.Validate(new, old)`：资源类型的校验钩子。创建时 `old` 为 nil；更新 spec 时传入旧对象，这样才能实现"不可变"检查。

删除逻辑变成：

```
宽限期 g（默认值，或 ?gracePeriodSeconds 覆盖）
g > 0 且尚未在终止中 → 设 deletionTimestamp = 现在+g，记录 g，发 Modified（对象还在）
g > 0 且已在终止中    → 幂等，什么都不做
g = 0                  → 走原来的路径：有 finalizer 则打标记等待，否则真正删除
```

一个**必须修的隐患**：上一课 `updateLocked` 里有一句"`deletionTimestamp` 已设置且 finalizer 清空 → 真正删除"。对优雅终止中的 Pod，kubelet 在终止过程中还要不停地更新它的 status——如果这时 finalizer 本来就是空的，**第一次 status 更新就会把对象删掉**。所以"最终删除"的条件要加上"宽限期已是 0"。

**修改 `kube/api/types.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	DeletionTimestamp *time.Time        `json:"deletionTimestamp,omitempty"`
}
```

新：

```go
	DeletionTimestamp *time.Time        `json:"deletionTimestamp,omitempty"`

	// DeletionGracePeriodSeconds 在优雅终止期间 >0；强制删除时为 0。
	DeletionGracePeriodSeconds *int64 `json:"deletionGracePeriodSeconds,omitempty"`
}
```

旧：

```go
	if m.DeletionTimestamp != nil {
		t := *m.DeletionTimestamp
		c.DeletionTimestamp = &t
	}
	return c
```

新：

```go
	if m.DeletionTimestamp != nil {
		t := *m.DeletionTimestamp
		c.DeletionTimestamp = &t
	}
	if m.DeletionGracePeriodSeconds != nil {
		g := *m.DeletionGracePeriodSeconds
		c.DeletionGracePeriodSeconds = &g
	}
	return c
```

**修改 `kube/apiserver/store.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	APIVersion string // 如 "v1"
```

新：

```go
	APIVersion string // 如 "v1"

	// GracePeriod 返回删除该对象时默认的宽限期（秒）；nil 或返回 0 表示立即删除。
	GracePeriod func(o *api.Object) int64
	// Validate 校验创建（old 为 nil）和 spec 更新。返回的错误会变成 422 Invalid。
	Validate func(next, old *api.Object) error
```

旧：

```go
	if o.Spec, err = normalize(o.Spec); err != nil {
		return nil, api.Invalid("spec is not valid JSON: %v", err)
	}
```

新：

```go
	if o.Spec, err = normalize(o.Spec); err != nil {
		return nil, api.Invalid("spec is not valid JSON: %v", err)
	}
	if rs.reg.Validate != nil {
		if err := rs.reg.Validate(o, nil); err != nil {
			return nil, api.Invalid("%v", err)
		}
	}
```

旧：

```go
		next.Spec = spec
		// 只有这几个元数据字段允许修改
```

新：

```go
		next.Spec = spec
		if rs.reg.Validate != nil && !bytes.Equal(spec, cur.Spec) {
			if err := rs.reg.Validate(next, cur); err != nil {
				return nil, api.Invalid("%v", err)
			}
		}
		// 只有这几个元数据字段允许修改
```

旧：

```go
	if next.Metadata.DeletionTimestamp != nil && len(next.Metadata.Finalizers) == 0 {
```

新：

```go
	if g := next.Metadata.DeletionGracePeriodSeconds; next.Metadata.DeletionTimestamp != nil && len(next.Metadata.Finalizers) == 0 && (g == nil || *g == 0) {
```

旧：

```go
func (s *Store) DeleteIf(res, ns, name, uid string) (*api.Object, error) {
	s.mu.Lock()
```

新：

```go
func (s *Store) DeleteIf(res, ns, name, uid string) (*api.Object, error) {
	return s.DeleteWith(res, ns, name, DeleteOptions{UID: uid})
}

// DeleteOptions 是删除的可选参数。
type DeleteOptions struct {
	UID                string // 非空：前置条件，对象 UID 必须一致
	GracePeriodSeconds *int64 // 非 nil：覆盖默认宽限期；0 表示强制删除
}

// DeleteWith 删除对象，支持前置条件和优雅终止。
func (s *Store) DeleteWith(res, ns, name string, opt DeleteOptions) (*api.Object, error) {
	uid := opt.UID
	s.mu.Lock()
```

旧：

```go
	if len(cur.Metadata.Finalizers) > 0 {
		if cur.Metadata.DeletionTimestamp != nil {
			return cur.DeepCopy(), nil // 已经在删除中
		}
		next := cur.DeepCopy()
		now := s.now().UTC()
		next.Metadata.DeletionTimestamp = &now
		s.emitLocked(rs, Modified, next)
		rs.objs[k] = next
		return next.DeepCopy(), nil
	}
```

新：

```go
	grace := int64(0)
	if rs.reg.GracePeriod != nil {
		grace = rs.reg.GracePeriod(cur)
	}
	if opt.GracePeriodSeconds != nil {
		grace = *opt.GracePeriodSeconds
	}
	if grace > 0 { // 优雅终止：对象保留，由负责停掉工作负载的一方（kubelet）强制删除
		if cur.Metadata.DeletionTimestamp != nil {
			return cur.DeepCopy(), nil // 已经在终止中：幂等
		}
		next := cur.DeepCopy()
		deadline := s.now().UTC().Add(time.Duration(grace) * time.Second)
		next.Metadata.DeletionTimestamp = &deadline
		next.Metadata.DeletionGracePeriodSeconds = &grace
		s.emitLocked(rs, Modified, next)
		rs.objs[k] = next
		return next.DeepCopy(), nil
	}
	if len(cur.Metadata.Finalizers) > 0 {
		next := cur.DeepCopy()
		changed := false
		if next.Metadata.DeletionTimestamp == nil {
			now := s.now().UTC()
			next.Metadata.DeletionTimestamp = &now
			changed = true
		}
		if g := next.Metadata.DeletionGracePeriodSeconds; g != nil && *g != 0 {
			zero := int64(0) // 强制删除一个优雅终止中的对象：宽限期归零，等 finalizer 清完即消失
			next.Metadata.DeletionGracePeriodSeconds = &zero
			changed = true
		}
		if !changed {
			return cur.DeepCopy(), nil // 已经在删除中
		}
		s.emitLocked(rs, Modified, next)
		rs.objs[k] = next
		return next.DeepCopy(), nil
	}
```

**修改 `kube/apiserver/server.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	o, err := srv.Store.DeleteIf(r.PathValue("res"), r.PathValue("ns"), r.PathValue("name"), r.URL.Query().Get("uid"))
```

新：

```go
	opt := DeleteOptions{UID: r.URL.Query().Get("uid")}
	if v := r.URL.Query().Get("gracePeriodSeconds"); v != "" {
		n, err := strconv.ParseInt(v, 10, 64)
		if err != nil || n < 0 {
			writeErr(w, api.BadRequest("bad gracePeriodSeconds %q", v))
			return
		}
		opt.GracePeriodSeconds = &n
	}
	o, err := srv.Store.DeleteWith(r.PathValue("res"), r.PathValue("ns"), r.PathValue("name"), opt)
```

**修改 `kube/client/client.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
// EventType 与服务端的取值一致（线上格式）。
```

新：

```go
// DeleteOptions 是删除的可选参数。
type DeleteOptions struct {
	UID                string // 非空：UID 前置条件
	GracePeriodSeconds *int64 // 非 nil：覆盖默认宽限期；指向 0 表示强制删除
}

// DeleteWithOptions 带前置条件/宽限期的删除。
func (r *Resource) DeleteWithOptions(ctx context.Context, ns, name string, opt DeleteOptions) error {
	q := url.Values{}
	if opt.UID != "" {
		q.Set("uid", opt.UID)
	}
	if opt.GracePeriodSeconds != nil {
		q.Set("gracePeriodSeconds", fmt.Sprint(*opt.GracePeriodSeconds))
	}
	return r.do(ctx, http.MethodDelete, r.path(ns, name, ""), q, nil, nil)
}

// ForceDelete 强制删除（宽限期 0），可选 UID 前置条件。kubelet 在停掉进程之后用它让 Pod 对象真正消失。
func (r *Resource) ForceDelete(ctx context.Context, ns, name, uid string) error {
	zero := int64(0)
	return r.DeleteWithOptions(ctx, ns, name, DeleteOptions{UID: uid, GracePeriodSeconds: &zero})
}

// EventType 与服务端的取值一致（线上格式）。
```

**第 1 步的测试**：用一个"总是 30 秒宽限期、spec 里 `locked: true` 之后不可改"的假资源，验证优雅删除的完整状态机，并且**专门验证上面那个隐患**（终止期间更新 status 不能让对象消失）。

**新建 `kube/apiserver/graceful_test.go`**

```go
package apiserver

import (
	"fmt"
	"testing"
	"time"

	"encoding/json"

	"example.com/miniosb/kube/api"
)

func gracefulStore(t *testing.T) *Store {
	s := NewStore(Options{})
	s.Register(Resource{
		Plural: "gthings", Kind: "GThing", APIVersion: "v1",
		GracePeriod: func(o *api.Object) int64 {
			var spec struct{ Bound bool }
			json.Unmarshal(o.Spec, &spec)
			if !spec.Bound {
				return 0 // 没绑定的直接删
			}
			return 30
		},
		Validate: func(next, old *api.Object) error {
			if old != nil {
				var a, b struct{ Locked bool }
				json.Unmarshal(old.Spec, &a)
				json.Unmarshal(next.Spec, &b)
				if a.Locked && !b.Locked {
					return fmt.Errorf("locked cannot be unset")
				}
			}
			return nil
		},
	})
	return s
}

func TestGracefulDeletionStateMachine(t *testing.T) {
	s := gracefulStore(t)
	w, _ := s.Watch("gthings", "default", Selector{}, 0, false)
	defer w.Stop()
	if _, err := s.Create("gthings", thing("bound", `{"Bound":true}`)); err != nil {
		t.Fatal(err)
	}
	<-w.Events()

	d, err := s.Delete("gthings", "default", "bound")
	if err != nil || d.Metadata.DeletionTimestamp == nil || d.Metadata.DeletionGracePeriodSeconds == nil || *d.Metadata.DeletionGracePeriodSeconds != 30 {
		t.Fatalf("应进入终止中: %v %+v", err, d.Metadata)
	}
	if left := time.Until(*d.Metadata.DeletionTimestamp); left < 25*time.Second || left > 31*time.Second {
		t.Fatalf("deletionTimestamp 应约为 现在+30s: %v", left)
	}
	if ev := <-w.Events(); ev.Type != Modified {
		t.Fatalf("%s", ev.Type)
	}
	// 幂等：再删一次不产生事件、不改时间。
	d2, _ := s.Delete("gthings", "default", "bound")
	if !d2.Metadata.DeletionTimestamp.Equal(*d.Metadata.DeletionTimestamp) {
		t.Fatal("重复删除不应改变截止时间")
	}

	// 隐患回归：终止期间 kubelet 更新 status，对象不能因此消失（即使没有 finalizer）。
	cur, _ := s.Get("gthings", "default", "bound")
	cur.Status = json.RawMessage(`{"phase":"Terminating"}`)
	if _, err := s.Update("gthings", cur, "status"); err != nil {
		t.Fatal(err)
	}
	if _, err := s.Get("gthings", "default", "bound"); err != nil {
		t.Fatalf("终止期间更新 status 不能让对象消失: %v", err)
	}
	<-w.Events() // 那次 status 更新的 Modified

	// 强制删除：真正消失。
	zero := int64(0)
	if _, err := s.DeleteWith("gthings", "default", "bound", DeleteOptions{GracePeriodSeconds: &zero}); err != nil {
		t.Fatal(err)
	}
	if ev := <-w.Events(); ev.Type != Deleted {
		t.Fatalf("强制删除应发 Deleted: %s", ev.Type)
	}
	if _, err := s.Get("gthings", "default", "bound"); !api.IsNotFound(err) {
		t.Fatal("应已消失")
	}
}

func TestGracefulDeleteVariants(t *testing.T) {
	s := gracefulStore(t)
	// 未绑定：默认宽限期 0，直接删除。
	s.Create("gthings", thing("unbound", `{"Bound":false}`))
	if _, err := s.Delete("gthings", "default", "unbound"); err != nil {
		t.Fatal(err)
	}
	if _, err := s.Get("gthings", "default", "unbound"); !api.IsNotFound(err) {
		t.Fatal("未绑定的对象应立即删除")
	}
	// 显式宽限期覆盖默认值。
	s.Create("gthings", thing("b2", `{"Bound":true}`))
	five := int64(5)
	d, _ := s.DeleteWith("gthings", "default", "b2", DeleteOptions{GracePeriodSeconds: &five})
	if *d.Metadata.DeletionGracePeriodSeconds != 5 {
		t.Fatalf("%v", *d.Metadata.DeletionGracePeriodSeconds)
	}
	// 带 finalizer 的对象在优雅终止期间被强制删除：宽限期归零，finalizer 清完才消失。
	o := thing("fin", `{"Bound":true}`)
	o.Metadata.Finalizers = []string{"example.com/f"}
	s.Create("gthings", o)
	s.Delete("gthings", "default", "fin")
	zero := int64(0)
	d, _ = s.DeleteWith("gthings", "default", "fin", DeleteOptions{GracePeriodSeconds: &zero})
	if *d.Metadata.DeletionGracePeriodSeconds != 0 {
		t.Fatal("强制删除应把宽限期归零")
	}
	if _, err := s.Get("gthings", "default", "fin"); err != nil {
		t.Fatal("finalizer 还在，对象应保留")
	}
	cur, _ := s.Get("gthings", "default", "fin")
	cur.Metadata.Finalizers = nil
	s.Update("gthings", cur, "")
	if _, err := s.Get("gthings", "default", "fin"); !api.IsNotFound(err) {
		t.Fatal("finalizer 清空且宽限期为 0，对象应消失")
	}
}

func TestValidateHook(t *testing.T) {
	s := gracefulStore(t)
	if _, err := s.Create("gthings", thing("v", `{"Locked":true}`)); err != nil {
		t.Fatal(err)
	}
	cur, _ := s.Get("gthings", "default", "v")
	cur.Spec = json.RawMessage(`{"Locked":false}`)
	if _, err := s.Update("gthings", cur, ""); !api.IsInvalid(err) {
		t.Fatalf("校验钩子应拒绝: %v", err)
	}
	// 标签更新（spec 没变）不触发校验。
	cur, _ = s.Get("gthings", "default", "v")
	cur.Metadata.Labels = map[string]string{"a": "b"}
	if _, err := s.Update("gthings", cur, ""); err != nil {
		t.Fatal(err)
	}
}
```

**第 2 步：Pod 与 Node 的数据模型**（`kube/core`）。

对照 OpenSandbox 的真实 Pod 模板，我们保留的字段和理由：

| 字段 | 用途 |
| --- | --- |
| `initContainers` | 沙箱的 `execd` 是由 **init 容器**把二进制拷贝进共享卷、主容器再启动它——init 容器按顺序运行到结束 |
| `containers[].ports`（带名字） | 每个容器端口由 kubelet 映射到一个宿主机端口（我们都在一台机器上）；`status.ports["execd"]` 就是 ingress/server 访问沙箱 execd 的地址 |
| `volumes`（emptyDir） | init 容器与主容器共享的目录，命令里用 `$(VOLUME_<NAME>)` 引用 |
| `readinessProbe` / `livenessProbe` | execd 的 `/ping` 通了才算 Ready |
| `restartPolicy`、`terminationGracePeriodSeconds` | 重启语义、优雅终止 |
| `resources.requests` | 调度依据 |
| `nodeSelector` | 把沙箱放到特定节点池 |

`Validate` 做两件事：**结构校验**（至少一个容器、名字唯一、命令非空、端口名唯一……），以及**不可变性**——除了 `nodeName` 从空变成某个节点，spec 的其余部分不得变化（比较时把双方的 `nodeName` 置空后用 `reflect.DeepEqual`）。

`conditions` 和 `containerStatuses` 用 **map**（而不是数组），原因见开头第 2 条铁律。

**新建 `kube/core/pod.go`**

```go
// Package core 定义 Pod、Node 等核心类型。
package core

import (
	"encoding/json"
	"fmt"
	"reflect"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/apiserver"
)

// ResourceList 是资源数量。
type ResourceList struct {
	CPUMillis int64 `json:"cpuMillis,omitempty"`
	MemoryMB  int64 `json:"memoryMB,omitempty"`
	Pods      int64 `json:"pods,omitempty"` // 仅用于节点容量：最多容纳多少个 Pod
}

// Probe 描述一次健康检查：TCP 连接或 HTTP GET 成功即为通过。
type Probe struct {
	TCPPort            string         `json:"tcpPort,omitempty"` // 容器端口名
	HTTPGet            *HTTPGetAction `json:"httpGet,omitempty"`
	InitialDelayMillis int            `json:"initialDelayMillis,omitempty"`
	PeriodMillis       int            `json:"periodMillis,omitempty"`     // 默认 1000
	TimeoutMillis      int            `json:"timeoutMillis,omitempty"`    // 默认 1000
	FailureThreshold   int            `json:"failureThreshold,omitempty"` // 默认 3
	SuccessThreshold   int            `json:"successThreshold,omitempty"` // 默认 1
}

// HTTPGetAction 是 HTTP 探针。
type HTTPGetAction struct {
	Port string `json:"port"` // 容器端口名
	Path string `json:"path,omitempty"`
}

// ContainerPort 声明一个带名字的容器端口。
type ContainerPort struct {
	Name          string `json:"name"`
	ContainerPort int    `json:"containerPort"`
}

// Container 是一个要运行的进程。
type Container struct {
	Name           string            `json:"name"`
	Command        []string          `json:"command"` // argv；每个元素里的 $(VAR) 会被展开
	Env            map[string]string `json:"env,omitempty"`
	WorkingDir     string            `json:"workingDir,omitempty"`
	Ports          []ContainerPort   `json:"ports,omitempty"`
	Requests       ResourceList      `json:"requests,omitempty"`
	ReadinessProbe *Probe            `json:"readinessProbe,omitempty"`
	LivenessProbe  *Probe            `json:"livenessProbe,omitempty"`
}

// 重启策略。
const (
	RestartAlways    = "Always"
	RestartOnFailure = "OnFailure"
	RestartNever     = "Never"
)

// DefaultGracePeriodSeconds 是默认的优雅终止时间。
const DefaultGracePeriodSeconds = 30

// PodSpec 是 Pod 的期望状态。除 NodeName 外，创建之后不可变。
type PodSpec struct {
	NodeName                      string            `json:"nodeName,omitempty"`
	NodeSelector                  map[string]string `json:"nodeSelector,omitempty"`
	InitContainers                []Container       `json:"initContainers,omitempty"`
	Containers                    []Container       `json:"containers"`
	Volumes                       []string          `json:"volumes,omitempty"` // emptyDir 卷名
	RestartPolicy                 string            `json:"restartPolicy,omitempty"`
	TerminationGracePeriodSeconds *int64            `json:"terminationGracePeriodSeconds,omitempty"`
}

// Requests 返回整个 Pod 的资源请求（所有容器之和，加上占 1 个 Pod 名额）。
func (s PodSpec) Requests() ResourceList {
	r := ResourceList{Pods: 1}
	for _, c := range s.Containers {
		r.CPUMillis += c.Requests.CPUMillis
		r.MemoryMB += c.Requests.MemoryMB
	}
	return r
}

// Pod 阶段。
const (
	PhasePending   = "Pending"
	PhaseRunning   = "Running"
	PhaseSucceeded = "Succeeded"
	PhaseFailed    = "Failed"
)

// IsTerminalPhase 报告 Pod 是否已经结束（不会再运行、不再占用资源）。
func IsTerminalPhase(p string) bool { return p == PhaseSucceeded || p == PhaseFailed }

// Condition 是一个状态条件。
type Condition struct {
	Status         string     `json:"status"` // "True" | "False" | "Unknown"
	Reason         string     `json:"reason,omitempty"`
	Message        string     `json:"message,omitempty"`
	LastTransition *time.Time `json:"lastTransition,omitempty"`
}

// 条件类型。
const (
	CondPodScheduled = "PodScheduled"
	CondReady        = "Ready"
)

// ContainerState 是容器的当前状态。
type ContainerState struct {
	State      string     `json:"state"` // "waiting" | "running" | "terminated"
	Reason     string     `json:"reason,omitempty"`
	ExitCode   *int       `json:"exitCode,omitempty"`
	StartedAt  *time.Time `json:"startedAt,omitempty"`
	FinishedAt *time.Time `json:"finishedAt,omitempty"`
}

// ContainerStatus 是一个容器的状态。
type ContainerStatus struct {
	ContainerState
	Ready        bool `json:"ready"`
	RestartCount int  `json:"restartCount"`
}

// PodStatus 是 Pod 的观察状态。
type PodStatus struct {
	Phase             string                     `json:"phase,omitempty"`
	Reason            string                     `json:"reason,omitempty"`
	Message           string                     `json:"message,omitempty"`
	PodIP             string                     `json:"podIP,omitempty"`
	Ports             map[string]int             `json:"ports,omitempty"` // 端口名 -> 宿主机端口
	StartTime         *time.Time                 `json:"startTime,omitempty"`
	Conditions        map[string]Condition       `json:"conditions,omitempty"`
	ContainerStatuses map[string]ContainerStatus `json:"containerStatuses,omitempty"`
}

// Ready 报告 Ready 条件是否为 True。
func (s PodStatus) Ready() bool { return s.Conditions[CondReady].Status == "True" }

// Pod 是类型化的视图。
type Pod struct {
	Meta   api.ObjectMeta
	Spec   PodSpec
	Status PodStatus
}

// PodFromObject 把通用对象解码成 Pod。
func PodFromObject(o *api.Object) (*Pod, error) {
	p := &Pod{Meta: o.Metadata}
	if err := o.DecodeSpec(&p.Spec); err != nil {
		return nil, err
	}
	if err := o.DecodeStatus(&p.Status); err != nil {
		return nil, err
	}
	return p, nil
}

// Object 把 Pod 编码成通用对象（用于创建；status 不会被服务端接受）。
func (p *Pod) Object() (*api.Object, error) {
	o := &api.Object{Kind: "Pod", APIVersion: "v1", Metadata: p.Meta}
	if err := o.SetSpec(p.Spec); err != nil {
		return nil, err
	}
	return o, nil
}

// PodGracePeriod 是 Pod 资源的默认宽限期：没有被调度的 Pod 没有进程要停，宽限期为 0。
func PodGracePeriod(o *api.Object) int64 {
	var spec PodSpec
	if json.Unmarshal(o.Spec, &spec) != nil || spec.NodeName == "" {
		return 0
	}
	if spec.TerminationGracePeriodSeconds != nil {
		return *spec.TerminationGracePeriodSeconds
	}
	return DefaultGracePeriodSeconds
}

func validateContainers(kind string, cs []Container, names, ports map[string]bool) error {
	for i, c := range cs {
		if c.Name == "" {
			return fmt.Errorf("%s[%d]: name is required", kind, i)
		}
		if names[c.Name] {
			return fmt.Errorf("%s[%d]: duplicate container name %q", kind, i, c.Name)
		}
		names[c.Name] = true
		if len(c.Command) == 0 || c.Command[0] == "" {
			return fmt.Errorf("%s %q: command is required", kind, c.Name)
		}
		for _, p := range c.Ports {
			if p.Name == "" || p.ContainerPort <= 0 || p.ContainerPort > 65535 {
				return fmt.Errorf("%s %q: invalid port %+v", kind, c.Name, p)
			}
			if ports[p.Name] {
				return fmt.Errorf("%s %q: duplicate port name %q in pod", kind, c.Name, p.Name)
			}
			ports[p.Name] = true
		}
	}
	return nil
}

// ValidatePod 校验 Pod：结构合法，且创建之后除 nodeName 从空到有值之外不可变。
func ValidatePod(next, old *api.Object) error {
	var spec PodSpec
	if err := json.Unmarshal(next.Spec, &spec); err != nil {
		return fmt.Errorf("spec: %v", err)
	}
	if len(spec.Containers) == 0 {
		return fmt.Errorf("spec.containers: at least one container is required")
	}
	names, ports := map[string]bool{}, map[string]bool{}
	if err := validateContainers("initContainers", spec.InitContainers, names, ports); err != nil {
		return err
	}
	if err := validateContainers("containers", spec.Containers, names, ports); err != nil {
		return err
	}
	switch spec.RestartPolicy {
	case "", RestartAlways, RestartOnFailure, RestartNever:
	default:
		return fmt.Errorf("spec.restartPolicy: unsupported value %q", spec.RestartPolicy)
	}
	if g := spec.TerminationGracePeriodSeconds; g != nil && *g < 0 {
		return fmt.Errorf("spec.terminationGracePeriodSeconds must not be negative")
	}
	if old == nil {
		return nil
	}
	var oldSpec PodSpec
	if err := json.Unmarshal(old.Spec, &oldSpec); err != nil {
		return err
	}
	if oldSpec.NodeName != "" && oldSpec.NodeName != spec.NodeName {
		return fmt.Errorf("spec.nodeName: field is immutable once set")
	}
	a, b := oldSpec, spec
	a.NodeName, b.NodeName = "", ""
	if !reflect.DeepEqual(a, b) {
		return fmt.Errorf("pod updates may not change fields other than spec.nodeName (delete and recreate the pod instead)")
	}
	return nil
}

// PodResource 是 Pod 的注册信息。
var PodResource = apiserver.Resource{
	Plural: "pods", Kind: "Pod", APIVersion: "v1",
	GracePeriod: PodGracePeriod,
	Validate:    ValidatePod,
}
```

**新建 `kube/core/node.go`**

```go
package core

import (
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/apiserver"
)

// NodeSpec 是节点的期望状态。
type NodeSpec struct {
	Unschedulable bool `json:"unschedulable,omitempty"` // cordon：不再调度新 Pod
}

// NodeStatus 是节点的观察状态，由 kubelet 上报。
type NodeStatus struct {
	Capacity      ResourceList         `json:"capacity"`
	Conditions    map[string]Condition `json:"conditions,omitempty"`
	LastHeartbeat *time.Time           `json:"lastHeartbeat,omitempty"`
}

// Node 是类型化的视图。
type Node struct {
	Meta   api.ObjectMeta
	Spec   NodeSpec
	Status NodeStatus
}

// NodeFromObject 把通用对象解码成 Node。
func NodeFromObject(o *api.Object) (*Node, error) {
	n := &Node{Meta: o.Metadata}
	if err := o.DecodeSpec(&n.Spec); err != nil {
		return nil, err
	}
	if err := o.DecodeStatus(&n.Status); err != nil {
		return nil, err
	}
	return n, nil
}

// NodeResource 是 Node 的注册信息。
var NodeResource = apiserver.Resource{Plural: "nodes", Kind: "Node", APIVersion: "v1"}
```

**新建 `kube/core/pod_test.go`**

```go
package core

import (
	"encoding/json"
	"testing"

	"example.com/miniosb/internal/kubetest"
	"example.com/miniosb/kube/api"
)

func podObj(name string, mutate func(*PodSpec)) *api.Object {
	spec := PodSpec{Containers: []Container{{Name: "main", Command: []string{"sleep", "1"}}}}
	if mutate != nil {
		mutate(&spec)
	}
	o := &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: "default"}}
	o.SetSpec(spec)
	return o
}

func TestPodValidation(t *testing.T) {
	e := kubetest.New(t, 0, PodResource)
	bad := map[string]func(*PodSpec){
		"没有容器":        func(s *PodSpec) { s.Containers = nil },
		"容器重名":        func(s *PodSpec) { s.Containers = append(s.Containers, s.Containers[0]) },
		"init 与主容器重名": func(s *PodSpec) { s.InitContainers = []Container{{Name: "main", Command: []string{"true"}}} },
		"命令为空":        func(s *PodSpec) { s.Containers[0].Command = nil },
		"重启策略非法":      func(s *PodSpec) { s.RestartPolicy = "Sometimes" },
		"端口名重复": func(s *PodSpec) {
			s.Containers[0].Ports = []ContainerPort{{"a", 1}, {"a", 2}}
		},
		"端口越界": func(s *PodSpec) { s.Containers[0].Ports = []ContainerPort{{"a", 70000}} },
		"宽限期为负": func(s *PodSpec) {
			g := int64(-1)
			s.TerminationGracePeriodSeconds = &g
		},
	}
	for name, m := range bad {
		if _, err := e.Store.Create("pods", podObj("p", m)); !api.IsInvalid(err) {
			t.Errorf("%s: 应被拒绝: %v", name, err)
		}
	}
	if _, err := e.Store.Create("pods", podObj("ok", nil)); err != nil {
		t.Fatal(err)
	}
}

func TestPodSpecImmutableExceptNodeName(t *testing.T) {
	e := kubetest.New(t, 0, PodResource)
	e.Store.Create("pods", podObj("p", nil))
	cur, _ := e.Store.Get("pods", "default", "p")

	var spec PodSpec
	cur.DecodeSpec(&spec)
	spec.Containers[0].Command = []string{"sleep", "999"}
	cur.SetSpec(spec)
	if _, err := e.Store.Update("pods", cur, ""); !api.IsInvalid(err) {
		t.Fatalf("修改命令应被拒绝: %v", err)
	}

	cur, _ = e.Store.Get("pods", "default", "p")
	cur.DecodeSpec(&spec)
	spec.NodeName = "node-1" // 调度器绑定
	cur.SetSpec(spec)
	if _, err := e.Store.Update("pods", cur, ""); err != nil {
		t.Fatalf("设置 nodeName 应允许: %v", err)
	}

	cur, _ = e.Store.Get("pods", "default", "p")
	cur.DecodeSpec(&spec)
	spec.NodeName = "node-2" // 改绑
	cur.SetSpec(spec)
	if _, err := e.Store.Update("pods", cur, ""); !api.IsInvalid(err) {
		t.Fatalf("nodeName 不可更改: %v", err)
	}

	// 标签/注解（spec 不变）不受限制——这正是 Pool 用注解给预热 Pod 做分配标记的原因。
	cur, _ = e.Store.Get("pods", "default", "p")
	cur.Metadata.Annotations = map[string]string{"allocated-to": "sandbox-1"}
	if _, err := e.Store.Update("pods", cur, ""); err != nil {
		t.Fatalf("改注解应允许: %v", err)
	}
}

func TestPodGracePeriodAndRoundTrip(t *testing.T) {
	e := kubetest.New(t, 0, PodResource)
	// 未调度：立即删除。
	e.Store.Create("pods", podObj("unscheduled", nil))
	e.Store.Delete("pods", "default", "unscheduled")
	if _, err := e.Store.Get("pods", "default", "unscheduled"); !api.IsNotFound(err) {
		t.Fatal("未调度的 Pod 应立即消失")
	}
	// 已调度：进入 Terminating，默认 30 秒；自定义宽限期生效。
	for name, want := range map[string]int64{"default-grace": 30, "custom": 3} {
		o := podObj(name, func(s *PodSpec) {
			s.NodeName = "n1"
			if want == 3 {
				g := int64(3)
				s.TerminationGracePeriodSeconds = &g
			}
		})
		if _, err := e.Store.Create("pods", o); err != nil {
			t.Fatal(err)
		}
		d, _ := e.Store.Delete("pods", "default", name)
		if d.Metadata.DeletionGracePeriodSeconds == nil || *d.Metadata.DeletionGracePeriodSeconds != want {
			t.Fatalf("%s: %v", name, d.Metadata.DeletionGracePeriodSeconds)
		}
	}
	// 类型化往返。
	p := &Pod{Meta: api.ObjectMeta{Name: "rt", Namespace: "default"}, Spec: PodSpec{Containers: []Container{{Name: "c", Command: []string{"x"}, Env: map[string]string{"A": "1"}}}}}
	o, _ := p.Object()
	out, err := e.Store.Create("pods", o)
	if err != nil {
		t.Fatal(err)
	}
	back, _ := PodFromObject(out)
	if back.Spec.Containers[0].Env["A"] != "1" || back.Meta.Name != "rt" {
		t.Fatal("往返丢了数据")
	}
	b, _ := json.Marshal(PodStatus{Conditions: map[string]Condition{CondReady: {Status: "True"}}})
	var st PodStatus
	json.Unmarshal(b, &st)
	if !st.Ready() {
		t.Fatal("Ready 解码错误")
	}
}
```

**第 3 步：调度器。** 调度的本质是一个两阶段决策，再加一次提交：

1. **过滤（Filter）**：把不可能的节点剔除，并记下原因（后面报给用户："0/3 个节点可用：1 个资源不足，1 个被隔离……"）。我们的过滤条件：节点是否 Ready 且**心跳新鲜**；是否被 cordon；`nodeSelector` 是否匹配节点标签；CPU / 内存 / Pod 数量是否放得下。
2. **打分（Score）**：在剩下的节点里选最优。我们用 *LeastAllocated*：放上去之后空闲比例越高越好（CPU 与内存的平均），让负载均匀分布；平局取名字小的，保证确定性。
3. **绑定（Bind）**：把 `spec.nodeName` 写进去。用的是带 `resourceVersion` 的 `Update`，如果这期间 Pod 被别人改过（比如已经被删除重建），得到 Conflict，调度器放弃这次决策、稍后重试——**绝不能凭陈旧的缓存强行绑定**。

### 核心难点：assume 缓存

调度器的决策依赖"每个节点上已经占用了多少"。这份数据来自 informer 缓存，**是滞后的**。调度器连续处理 pod-1、pod-2：

```
处理 pod-1：node-a 空闲，绑定 pod-1 → 写入 apiserver 成功
处理 pod-2：缓存里还看不到 pod-1 已绑定到 node-a（事件还在路上）→ 认为 node-a 仍然空闲 → 又绑定过去
……结果：node-a 被超额分配
```

这就是上一课的"缓存滞后"问题，在调度器里的版本。解法叫 **assume**：绑定一成功，调度器**立刻**在自己的内存里记一笔"pod-1 已经假定在 node-a 上，占用 X"；计算用量时，把"缓存里的已绑定 Pod"和"假定的 Pod"**合并**；等缓存里**真的看到** pod-1 带着 nodeName 出现时，再把假定记录删掉（避免重复计数）。Pod 被删除时同样要清理假定记录，否则资源会永远"泄漏"。

调度器还只用 **1 个 worker**：决策是串行的，才谈得上"后一个决策看得到前一个的结果"。（真实的 kube-scheduler 同样是单线程调度循环；绑定是异步的，所以它才需要 assume。）

### 什么时候重新尝试不可调度的 Pod

- 某个节点**与调度相关的信息变了**（新增、Ready 变化、cordon、容量、标签）→ 重新排队所有待调度 Pod。注意**要忽略心跳**：心跳每隔几秒更新一次 `lastHeartbeat`，如果每次心跳都全量重排，Pod 一多就是风暴。
- 有 Pod **被删除或结束**（资源释放了）→ 重新排队所有待调度 Pod。
- 兜底：不可调度的 Pod 过一段时间自己再试一次（`RequeueAfter`）。

不可调度时，调度器把原因写进 `PodScheduled=False` 条件（只在内容变化时才写，避免事件风暴）。

**新建 `kube/scheduler/scheduler.go`**

```go
// Package scheduler 是迷你 kube-scheduler：过滤、打分、绑定，外加 assume 缓存。
package scheduler

import (
	"context"
	"encoding/json"
	"fmt"
	"sort"
	"strings"
	"sync"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/controller"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/kube/informer"
)

// Options 是调度器参数。
type Options struct {
	NodeTimeout   time.Duration    // 心跳超过多久视为失联，默认 40s
	RetryAfter    time.Duration    // 不可调度的 Pod 兜底重试间隔，默认 5s
	Now           func() time.Time // 可替换的时钟
	DisableAssume bool             // 仅用于演示"没有 assume 缓存会怎样"
}

type assumption struct {
	node string
	req  core.ResourceList
}

// Scheduler 把待调度的 Pod 绑定到节点。
type Scheduler struct {
	opt         Options
	m           *controller.Manager
	pods, nodes *informer.Informer
	ctrl        *controller.Controller

	mu      sync.Mutex
	assumed map[string]assumption // Pod UID -> 假定的落点与占用
}

// New 创建调度器并注册到 Manager。
func New(m *controller.Manager, opt Options) (*Scheduler, error) {
	if opt.NodeTimeout == 0 {
		opt.NodeTimeout = 40 * time.Second
	}
	if opt.RetryAfter == 0 {
		opt.RetryAfter = 5 * time.Second
	}
	if opt.Now == nil {
		opt.Now = time.Now
	}
	s := &Scheduler{opt: opt, m: m, pods: m.Informer("pods"), nodes: m.Informer("nodes"), assumed: map[string]assumption{}}
	c, err := controller.NewBuilder(m, "scheduler").For("pods", "Pod").Workers(1).Complete(s)
	if err != nil {
		return nil, err
	}
	s.ctrl = c

	// 资源释放：Pod 被删除或结束 → 重新尝试所有待调度的 Pod。
	s.pods.AddHandler(informer.HandlerFuncs{
		Update: func(old, cur *api.Object) {
			s.confirm(cur) // 缓存里终于看到了绑定结果：假定记录完成使命
			if phase(cur) != phase(old) && core.IsTerminalPhase(phase(cur)) {
				s.flushPending()
			}
		},
		Delete: func(o *api.Object) {
			s.mu.Lock()
			delete(s.assumed, string(o.Metadata.UID))
			s.mu.Unlock()
			s.flushPending()
		},
	})
	// 节点变化：只有与调度相关的字段变了才重排（忽略心跳）。
	s.nodes.AddHandler(informer.HandlerFuncs{
		Add: func(*api.Object) { s.flushPending() },
		Update: func(old, cur *api.Object) {
			if schedulingView(old) != schedulingView(cur) {
				s.flushPending()
			}
		},
		Delete: func(*api.Object) { s.flushPending() },
	})
	return s, nil
}

// confirm 在缓存里看到 Pod 已绑定时，丢弃它的假定记录（否则同一个 Pod 会被算两次）。
func (s *Scheduler) confirm(o *api.Object) {
	if p, err := core.PodFromObject(o); err == nil && p.Spec.NodeName != "" {
		s.mu.Lock()
		delete(s.assumed, string(o.Metadata.UID))
		s.mu.Unlock()
	}
}

func phase(o *api.Object) string {
	var st struct {
		Phase string `json:"phase"`
	}
	json.Unmarshal(o.Status, &st)
	return st.Phase
}

// schedulingView 返回节点上与调度有关的内容（不含心跳时间），用于判断是否需要重排。
func schedulingView(o *api.Object) string {
	n, err := core.NodeFromObject(o)
	if err != nil {
		return "invalid"
	}
	b, _ := json.Marshal(struct {
		Labels   map[string]string
		Spec     core.NodeSpec
		Capacity core.ResourceList
		Ready    string
	}{n.Meta.Labels, n.Spec, n.Status.Capacity, n.Status.Conditions[core.CondReady].Status})
	return string(b)
}

func (s *Scheduler) flushPending() {
	for _, o := range s.pods.List("", nil) {
		if o.Metadata.DeletionTimestamp != nil {
			continue
		}
		if p, err := core.PodFromObject(o); err == nil && p.Spec.NodeName == "" {
			s.ctrl.Enqueue(controller.RequestFor(o))
		}
	}
}

// Controller 返回底层控制器（用于观察统计）。
func (s *Scheduler) Controller() *controller.Controller { return s.ctrl }

// Assumed 返回当前假定记录的数量（测试用）。
func (s *Scheduler) Assumed() int {
	s.mu.Lock()
	defer s.mu.Unlock()
	return len(s.assumed)
}

// usage 计算每个节点当前被占用的资源：缓存里已绑定的 Pod + 尚未在缓存里看到绑定结果的假定记录。
//
// 顺序至关重要：必须【先复制假定记录，再读缓存】。informer 的事件处理器（confirm）会在缓存更新之后、
// 在另一个 goroutine 里删除假定记录。如果反过来——先读缓存快照、再读假定记录——就可能出现：
// 快照是旧的（Pod 还没绑定），随后 confirm 把假定记录删了，这个 Pod 就同时从两边消失，节点被超额分配。
// 先复制假定记录则安全：记录在复制之前被删，说明缓存在那之前就已更新，随后读到的缓存一定包含它。
func (s *Scheduler) usage() map[string]core.ResourceList {
	s.mu.Lock()
	snap := make(map[string]assumption, len(s.assumed))
	for uid, a := range s.assumed {
		snap[uid] = a
	}
	s.mu.Unlock()

	use := map[string]core.ResourceList{}
	bound := map[string]bool{}
	for _, o := range s.pods.List("", nil) {
		p, err := core.PodFromObject(o)
		if err != nil || p.Spec.NodeName == "" {
			continue
		}
		bound[string(o.Metadata.UID)] = true
		if core.IsTerminalPhase(p.Status.Phase) {
			continue // 已结束的 Pod 不再占用资源
		}
		u := use[p.Spec.NodeName]
		r := p.Spec.Requests()
		u.CPUMillis += r.CPUMillis
		u.MemoryMB += r.MemoryMB
		u.Pods++
		use[p.Spec.NodeName] = u
	}
	for uid, a := range snap {
		if bound[uid] { // 缓存已经追上：丢弃假定，避免重复计数
			s.mu.Lock()
			delete(s.assumed, uid)
			s.mu.Unlock()
			continue
		}
		u := use[a.node]
		u.CPUMillis += a.req.CPUMillis
		u.MemoryMB += a.req.MemoryMB
		u.Pods++
		use[a.node] = u
	}
	return use
}

type candidate struct {
	name  string
	score float64
}

// pick 为 pod 选择节点。选不出来时返回空串和原因。
func (s *Scheduler) pick(pod *core.Pod) (string, string) {
	use := s.usage()
	req := pod.Spec.Requests()
	reasons := map[string]int{}
	var cands []candidate
	nodes := s.nodes.List("", nil)
	now := s.opt.Now()
	for _, o := range nodes {
		n, err := core.NodeFromObject(o)
		if err != nil {
			continue
		}
		name := n.Meta.Name
		switch {
		case n.Spec.Unschedulable:
			reasons["node(s) were unschedulable"]++
			continue
		case n.Status.Conditions[core.CondReady].Status != "True":
			reasons["node(s) were not ready"]++
			continue
		case n.Status.LastHeartbeat == nil || now.Sub(*n.Status.LastHeartbeat) > s.opt.NodeTimeout:
			reasons["node(s) had a stale heartbeat"]++
			continue
		}
		match := true
		for k, v := range pod.Spec.NodeSelector {
			if n.Meta.Labels[k] != v {
				match = false
			}
		}
		if !match {
			reasons["node(s) didn't match the nodeSelector"]++
			continue
		}
		cap, u := n.Status.Capacity, use[name]
		switch {
		case cap.CPUMillis > 0 && u.CPUMillis+req.CPUMillis > cap.CPUMillis:
			reasons["Insufficient cpu"]++
			continue
		case cap.MemoryMB > 0 && u.MemoryMB+req.MemoryMB > cap.MemoryMB:
			reasons["Insufficient memory"]++
			continue
		case cap.Pods > 0 && u.Pods+req.Pods > cap.Pods:
			reasons["Too many pods"]++
			continue
		}
		// LeastAllocated：放上去之后空闲比例的平均值，越大越好。
		var sum float64
		var dims int
		if cap.CPUMillis > 0 {
			sum += float64(cap.CPUMillis-u.CPUMillis-req.CPUMillis) / float64(cap.CPUMillis)
			dims++
		}
		if cap.MemoryMB > 0 {
			sum += float64(cap.MemoryMB-u.MemoryMB-req.MemoryMB) / float64(cap.MemoryMB)
			dims++
		}
		if cap.Pods > 0 {
			sum += float64(cap.Pods-u.Pods-req.Pods) / float64(cap.Pods)
			dims++
		}
		score := 1.0
		if dims > 0 {
			score = sum / float64(dims)
		}
		cands = append(cands, candidate{name, score})
	}
	if len(cands) == 0 {
		var parts []string
		for r, n := range reasons {
			parts = append(parts, fmt.Sprintf("%d %s", n, r))
		}
		sort.Strings(parts)
		return "", fmt.Sprintf("0/%d nodes are available: %s", len(nodes), strings.Join(parts, ", "))
	}
	sort.Slice(cands, func(i, j int) bool {
		if cands[i].score != cands[j].score {
			return cands[i].score > cands[j].score
		}
		return cands[i].name < cands[j].name
	})
	return cands[0].name, ""
}

// Reconcile 调度一个 Pod。
func (s *Scheduler) Reconcile(ctx context.Context, req controller.Request) (controller.Result, error) {
	obj, ok := s.pods.Get(req.Namespace, req.Name)
	if !ok || obj.Metadata.DeletionTimestamp != nil {
		return controller.Result{}, nil
	}
	pod, err := core.PodFromObject(obj)
	if err != nil {
		return controller.Result{}, err
	}
	if pod.Spec.NodeName != "" {
		return controller.Result{}, nil // 已经绑定
	}
	node, why := s.pick(pod)
	podsClient := s.m.Client().Resource("pods")
	if node == "" {
		if err := s.setScheduled(ctx, obj, "False", "Unschedulable", why); err != nil {
			return controller.Result{}, err
		}
		return controller.Result{RequeueAfter: s.opt.RetryAfter}, nil
	}
	// 绑定：带 resourceVersion 的 Update。Pod 在这期间被改动过就得到 Conflict，放弃本次决策。
	pod.Spec.NodeName = node
	bound := obj.DeepCopy()
	if err := bound.SetSpec(pod.Spec); err != nil {
		return controller.Result{}, err
	}
	updated, err := podsClient.Update(ctx, bound)
	if err != nil {
		return controller.Result{}, err
	}
	if !s.opt.DisableAssume {
		s.mu.Lock()
		s.assumed[string(updated.Metadata.UID)] = assumption{node: node, req: pod.Spec.Requests()}
		s.mu.Unlock()
	}
	return controller.Result{}, s.setScheduled(ctx, updated, "True", "", "assigned to "+node)
}

// setScheduled 用 merge patch 写 PodScheduled 条件——只动自己的这一个 key，不会覆盖 kubelet 写的其它条件。内容没变就不写。
func (s *Scheduler) setScheduled(ctx context.Context, obj *api.Object, status, reason, msg string) error {
	var cur core.PodStatus
	obj.DecodeStatus(&cur)
	if c, ok := cur.Conditions[core.CondPodScheduled]; ok && c.Status == status && c.Reason == reason && c.Message == msg {
		return nil
	}
	now := s.opt.Now().UTC()
	patch, _ := json.Marshal(map[string]any{"status": map[string]any{"conditions": map[string]any{
		core.CondPodScheduled: core.Condition{Status: status, Reason: reason, Message: msg, LastTransition: &now},
	}}})
	_, err := s.m.Client().Resource("pods").Patch(ctx, obj.Metadata.Namespace, obj.Metadata.Name, "status", patch)
	return controller.IgnoreNotFound(err)
}
```

**第 4 步：调度器的测试。**

| 测试 | 验证什么 |
| --- | --- |
| 均匀分布 | 两个同样的节点，4 个 Pod 依次调度，各得 2 个（LeastAllocated 在起作用） |
| 资源不足 | 4000m 的节点放 10 个 1000m 的 Pod：恰好绑定 4 个，其余 6 个 `PodScheduled=False`，原因里有 `Insufficient cpu`；**加一个新节点**后立刻被调度（节点事件触发重排）；**强制删除**一个已绑定的 Pod 腾出空间后再调度一个（删除事件触发重排） |
| 已结束的 Pod 释放资源 | 把一个已绑定的 Pod 的 phase 改成 `Succeeded`，它占的资源被释放 |
| 过滤规则 | nodeSelector、cordon、心跳过期 |
| 心跳不触发重排 | 只更新 `lastHeartbeat` 不会让待调度的 Pod 被重新处理 |
| **assume 缓存（压力版）** | 一口气创建 60 个 Pod，节点最多容纳 20 个：最终恰好 20 个，**从头到尾不超过 20** |
| **assume 缓存（确定性版）** | 用 `Hold()` 冻结 informer，手动驱动两次调度：节点只能容纳 1 个 Pod 时，第二个 Pod 必须看到第一个的假定占用。压力版依赖时序、不一定能撞上滞后窗口，所以变异验证用这个确定性版本 |
| 条件不被覆盖 | 调度器写 `PodScheduled` 之后，另一个写者写 `Ready`，两个条件共存 |

最后一个测试之后，用一个脚本做**变异验证**：打开 `DisableAssume`，同样的测试应该变红——否则说明这个测试没有真正在检验 assume 缓存。

**新建 `kube/scheduler/scheduler_test.go`**

```go
package scheduler

import (
	"context"
	"encoding/json"
	"fmt"
	"strings"
	"sync"
	"sync/atomic"
	"testing"
	"time"

	"example.com/miniosb/internal/kubetest"
	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/apiserver"
	"example.com/miniosb/kube/controller"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/kube/informer"
)

// 变异脚本把它改成 true，用来验证测试确实依赖 assume 缓存。
const disableAssumeForMutation = false

type fixture struct {
	t *testing.T
	e *kubetest.Env
	m *controller.Manager
	s *Scheduler
}

func newFixture(t *testing.T, opt Options) *fixture {
	t.Helper()
	e := kubetest.New(t, 0, core.NodeResource, core.PodResource)
	m := controller.NewManager(e.Client, controller.ManagerOptions{RetryDelay: 10 * time.Millisecond})
	if opt.RetryAfter == 0 {
		opt.RetryAfter = time.Hour // 测试里靠事件驱动，不靠兜底重试
	}
	s, err := New(m, opt)
	if err != nil {
		t.Fatal(err)
	}
	ctx, cancel := context.WithCancel(context.Background())
	done := make(chan struct{})
	go func() { m.Start(ctx); close(done) }()
	t.Cleanup(func() { cancel(); <-done })
	return &fixture{t: t, e: e, m: m, s: s}
}

func (f *fixture) addNode(name string, cpu, mem, pods int64, labels map[string]string, mutate func(*core.NodeStatus, *core.NodeSpec)) {
	f.t.Helper()
	spec := core.NodeSpec{}
	now := time.Now().UTC()
	st := core.NodeStatus{
		Capacity:      core.ResourceList{CPUMillis: cpu, MemoryMB: mem, Pods: pods},
		Conditions:    map[string]core.Condition{core.CondReady: {Status: "True"}},
		LastHeartbeat: &now,
	}
	if mutate != nil {
		mutate(&st, &spec)
	}
	o := &api.Object{Metadata: api.ObjectMeta{Name: name, Labels: labels}}
	o.Metadata.Namespace = "default"
	o.SetSpec(spec)
	if _, err := f.e.Store.Create("nodes", o); err != nil {
		f.t.Fatal(err)
	}
	f.setNodeStatus(name, st)
}

func (f *fixture) setNodeStatus(name string, st core.NodeStatus) {
	f.t.Helper()
	cur, err := f.e.Store.Get("nodes", "default", name)
	if err != nil {
		f.t.Fatal(err)
	}
	cur.SetStatus(st)
	if _, err := f.e.Store.Update("nodes", cur, "status"); err != nil {
		f.t.Fatal(err)
	}
}

func (f *fixture) addPod(name string, cpu int64, mutate func(*core.PodSpec)) {
	f.t.Helper()
	spec := core.PodSpec{Containers: []core.Container{{Name: "c", Command: []string{"sleep", "100"}, Requests: core.ResourceList{CPUMillis: cpu}}}}
	if mutate != nil {
		mutate(&spec)
	}
	o := &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: "default"}}
	o.SetSpec(spec)
	if _, err := f.e.Store.Create("pods", o); err != nil {
		f.t.Fatal(err)
	}
}

func (f *fixture) pod(name string) *core.Pod {
	o, err := f.e.Store.Get("pods", "default", name)
	if err != nil {
		return nil
	}
	p, _ := core.PodFromObject(o)
	return p
}

func (f *fixture) placement() map[string]string {
	items, _, _ := f.e.Store.List("pods", "", apiserver.Selector{})
	out := map[string]string{}
	for _, o := range items {
		p, _ := core.PodFromObject(o)
		out[o.Metadata.Name] = p.Spec.NodeName
	}
	return out
}

func (f *fixture) boundCount() int {
	n := 0
	for _, node := range f.placement() {
		if node != "" {
			n++
		}
	}
	return n
}

func eventually(t *testing.T, d time.Duration, what string, cond func() bool) {
	t.Helper()
	deadline := time.Now().Add(d)
	for time.Now().Before(deadline) {
		if cond() {
			return
		}
		time.Sleep(5 * time.Millisecond)
	}
	t.Fatalf("超时未满足: %s", what)
}

func never(t *testing.T, d time.Duration, what string, cond func() bool) {
	t.Helper()
	deadline := time.Now().Add(d)
	for time.Now().Before(deadline) {
		if cond() {
			t.Fatalf("不该发生却发生了: %s", what)
		}
		time.Sleep(5 * time.Millisecond)
	}
}

func TestSpreadsAcrossNodes(t *testing.T) {
	f := newFixture(t, Options{})
	f.addNode("a", 4000, 0, 0, nil, nil)
	f.addNode("b", 4000, 0, 0, nil, nil)
	for i := 0; i < 4; i++ {
		name := fmt.Sprintf("p%d", i)
		f.addPod(name, 1000, nil)
		eventually(t, 3*time.Second, name+" 被绑定", func() bool { return f.pod(name).Spec.NodeName != "" })
		// 等调度器的 assume 记录被缓存追上，下一次打分才有可比性。
		time.Sleep(30 * time.Millisecond)
	}
	per := map[string]int{}
	for _, n := range f.placement() {
		per[n]++
	}
	if per["a"] != 2 || per["b"] != 2 {
		t.Fatalf("应该均匀分布: %v", per)
	}
	if p := f.pod("p0"); p.Status.Conditions[core.CondPodScheduled].Status != "True" {
		t.Fatalf("应有 PodScheduled=True: %+v", p.Status.Conditions)
	}
}

func TestInsufficientResourcesAndRetriggers(t *testing.T) {
	f := newFixture(t, Options{})
	f.addNode("a", 4000, 0, 0, nil, nil)
	for i := 0; i < 10; i++ {
		f.addPod(fmt.Sprintf("p%02d", i), 1000, nil)
	}
	eventually(t, 3*time.Second, "恰好绑定 4 个", func() bool { return f.boundCount() == 4 })
	never(t, 200*time.Millisecond, "绑定超过 4 个", func() bool { return f.boundCount() > 4 })
	eventually(t, 3*time.Second, "其余的写上了不可调度原因", func() bool {
		n := 0
		for name, node := range f.placement() {
			if node == "" {
				c := f.pod(name).Status.Conditions[core.CondPodScheduled]
				if c.Status == "False" && c.Reason == "Unschedulable" && strings.Contains(c.Message, "Insufficient cpu") {
					n++
				}
			}
		}
		return n == 6
	})

	// 加一个新节点：节点事件触发重排，2 个 Pod 马上被调度（2000m）。
	f.addNode("b", 2000, 0, 0, nil, nil)
	eventually(t, 3*time.Second, "新节点上放了 2 个", func() bool { return f.boundCount() == 6 })

	// 强制删除一个已绑定的 Pod：资源释放，删除事件触发重排。
	var victim string
	for name, node := range f.placement() {
		if node == "a" {
			victim = name
			break
		}
	}
	zero := int64(0)
	if _, err := f.e.Store.DeleteWith("pods", "default", victim, apiserver.DeleteOptions{GracePeriodSeconds: &zero}); err != nil {
		t.Fatal(err)
	}
	eventually(t, 3*time.Second, "腾出的名额被补上", func() bool { return f.boundCount() == 6 && f.pod(victim) == nil })
	never(t, 200*time.Millisecond, "超额", func() bool { return f.boundCount() > 6 })
}

func TestFinishedPodsReleaseResources(t *testing.T) {
	f := newFixture(t, Options{})
	f.addNode("a", 1000, 0, 0, nil, nil)
	f.addPod("first", 1000, nil)
	eventually(t, 3*time.Second, "first 绑定", func() bool { return f.pod("first").Spec.NodeName == "a" })
	f.addPod("second", 1000, nil)
	never(t, 200*time.Millisecond, "second 不该放得下", func() bool { return f.pod("second").Spec.NodeName != "" })

	cur, _ := f.e.Store.Get("pods", "default", "first")
	cur.SetStatus(core.PodStatus{Phase: core.PhaseSucceeded})
	if _, err := f.e.Store.Update("pods", cur, "status"); err != nil {
		t.Fatal(err)
	}
	eventually(t, 3*time.Second, "first 结束后 second 被调度", func() bool { return f.pod("second").Spec.NodeName == "a" })
}

func TestFilters(t *testing.T) {
	f := newFixture(t, Options{})
	f.addNode("plain", 4000, 0, 0, nil, nil)
	f.addNode("ssd", 4000, 0, 0, map[string]string{"disk": "ssd"}, nil)
	f.addNode("cordoned", 4000, 0, 0, map[string]string{"disk": "ssd"}, func(_ *core.NodeStatus, sp *core.NodeSpec) { sp.Unschedulable = true })
	f.addNode("stale", 4000, 0, 0, map[string]string{"disk": "ssd"}, func(st *core.NodeStatus, _ *core.NodeSpec) {
		old := time.Now().Add(-time.Hour).UTC()
		st.LastHeartbeat = &old
	})
	f.addNode("notready", 4000, 0, 0, map[string]string{"disk": "ssd"}, func(st *core.NodeStatus, _ *core.NodeSpec) {
		st.Conditions = map[string]core.Condition{core.CondReady: {Status: "False"}}
	})

	f.addPod("wants-ssd", 100, func(s *core.PodSpec) { s.NodeSelector = map[string]string{"disk": "ssd"} })
	eventually(t, 3*time.Second, "只能去 ssd", func() bool { return f.pod("wants-ssd").Spec.NodeName == "ssd" })

	f.addPod("wants-nvme", 100, func(s *core.PodSpec) { s.NodeSelector = map[string]string{"disk": "nvme"} })
	eventually(t, 3*time.Second, "无节点匹配", func() bool {
		c := f.pod("wants-nvme").Status.Conditions[core.CondPodScheduled]
		return c.Status == "False" && strings.Contains(c.Message, "0/5 nodes are available") && strings.Contains(c.Message, "nodeSelector")
	})
	c := f.pod("wants-nvme").Status.Conditions[core.CondPodScheduled]
	for _, want := range []string{"unschedulable", "not ready", "stale heartbeat"} {
		if !strings.Contains(c.Message, want) {
			t.Errorf("原因里应包含 %q: %s", want, c.Message)
		}
	}
}

func TestHeartbeatsDoNotRetriggerScheduling(t *testing.T) {
	f := newFixture(t, Options{})
	f.addNode("a", 100, 0, 0, nil, nil)
	f.addPod("big", 5000, nil) // 永远放不下
	eventually(t, 3*time.Second, "被处理过", func() bool { return f.s.Controller().Stats().Reconciles >= 1 })
	time.Sleep(100 * time.Millisecond)
	before := f.s.Controller().Stats().Reconciles

	for i := 0; i < 20; i++ { // 20 次心跳
		cur, _ := f.e.Store.Get("nodes", "default", "a")
		n, _ := core.NodeFromObject(cur)
		now := time.Now().UTC()
		n.Status.LastHeartbeat = &now
		cur.SetStatus(n.Status)
		if _, err := f.e.Store.Update("nodes", cur, "status"); err != nil {
			t.Fatal(err)
		}
	}
	never(t, 300*time.Millisecond, "心跳导致重排", func() bool { return f.s.Controller().Stats().Reconciles > before })

	// 真实的变化（容量变大）则会重排并最终放下。
	cur, _ := f.e.Store.Get("nodes", "default", "a")
	n, _ := core.NodeFromObject(cur)
	n.Status.Capacity.CPUMillis = 8000
	cur.SetStatus(n.Status)
	f.e.Store.Update("nodes", cur, "status")
	eventually(t, 3*time.Second, "容量变化触发重排", func() bool { return f.pod("big").Spec.NodeName == "a" })
}

// assume 缓存：调度器处理得比 informer 更新缓存还快时，不能超额分配。
func TestAssumeCachePreventsOvercommit(t *testing.T) {
	f := newFixture(t, Options{})
	f.addNode("a", 0, 0, 20, nil, nil) // 最多 20 个 Pod
	for i := 0; i < 60; i++ {
		f.addPod(fmt.Sprintf("p%02d", i), 0, nil)
	}
	var maxSeen atomic.Int32
	eventually(t, 5*time.Second, "恰好 20 个", func() bool {
		n := int32(f.boundCount())
		if n > maxSeen.Load() {
			maxSeen.Store(n)
		}
		return n == 20
	})
	never(t, 400*time.Millisecond, "超额", func() bool { return f.boundCount() > 20 })
	if maxSeen.Load() > 20 {
		t.Fatalf("曾经超额: %d", maxSeen.Load())
	}
	// 缓存追上之后，假定记录应被清理，不能泄漏。
	eventually(t, 3*time.Second, "假定记录被清理", func() bool { return f.s.Assumed() == 0 })
}

// 确定性地制造"缓存滞后"：冻结 informer 的 watch，手动驱动两次调度。
// 有 assume 缓存时第二个 Pod 看得到第一个的占用；没有的话会被放进同一个只能容纳 1 个 Pod 的节点。
func TestAssumeCacheCoversStaleInformer(t *testing.T) {
	e := kubetest.New(t, 0, core.NodeResource, core.PodResource)
	m := controller.NewManager(e.Client, controller.ManagerOptions{RetryDelay: 10 * time.Millisecond})
	s, err := New(m, Options{RetryAfter: time.Hour, DisableAssume: disableAssumeForMutation})
	if err != nil {
		t.Fatal(err)
	}
	f := &fixture{t: t, e: e, m: m, s: s}
	f.addNode("a", 0, 0, 1, nil, nil) // 只能容纳 1 个 Pod
	f.addPod("p1", 0, nil)
	f.addPod("p2", 0, nil)

	// 只运行 informer，不运行控制器的 worker：由测试手动调用 Reconcile。
	ctx, cancel := context.WithCancel(context.Background())
	var wg sync.WaitGroup
	for _, inf := range []*informer.Informer{s.pods, s.nodes} {
		wg.Add(1)
		go func(inf *informer.Informer) { defer wg.Done(); inf.Run(ctx) }(inf)
	}
	t.Cleanup(func() { cancel(); wg.Wait() })
	for _, inf := range []*informer.Informer{s.pods, s.nodes} {
		inf.WaitForSync(ctx)
	}
	eventually(t, 3*time.Second, "两个 Pod 都在缓存里", func() bool { return len(s.pods.List("", nil)) == 2 })

	e.Chaos.Hold() // 冻结：之后发生的绑定，缓存看不到
	time.Sleep(300 * time.Millisecond)
	r1, _ := s.Reconcile(ctx, controller.Request{Namespace: "default", Name: "p1"})
	_ = r1
	if f.pod("p1").Spec.NodeName != "a" {
		t.Fatal("p1 应被绑定")
	}
	if _, err := s.Reconcile(ctx, controller.Request{Namespace: "default", Name: "p2"}); err != nil {
		t.Fatal(err)
	}
	if got := f.pod("p2").Spec.NodeName; got != "" {
		t.Fatalf("节点只能容纳 1 个 Pod，p2 不该被绑定（缓存滞后时超额分配了）: nodeName=%q", got)
	}
	e.Chaos.Release()
	eventually(t, 3*time.Second, "缓存追上后假定记录被清理", func() bool { return s.Assumed() == 0 })
}

func TestConditionsFromDifferentWritersCoexist(t *testing.T) {
	f := newFixture(t, Options{})
	f.addNode("a", 1000, 0, 0, nil, nil)
	f.addPod("p", 100, nil)
	eventually(t, 3*time.Second, "已调度", func() bool { return f.pod("p").Status.Conditions[core.CondPodScheduled].Status == "True" })
	// kubelet 之类的另一个写者，用 merge patch 只写自己的 key。
	patch, _ := json.Marshal(map[string]any{"status": map[string]any{"conditions": map[string]any{core.CondReady: core.Condition{Status: "True"}}}})
	if _, err := f.e.Store.Patch("pods", "default", "p", "status", patch); err != nil {
		t.Fatal(err)
	}
	st := f.pod("p").Status
	if st.Conditions[core.CondPodScheduled].Status != "True" || !st.Ready() {
		t.Fatalf("两个条件应共存: %+v", st.Conditions)
	}
}
```

**新建 `demo/mutate-scheduler.sh`**

```bash
#!/usr/bin/env bash
# 变异测试：关掉 assume 缓存，确认 TestAssumeCacheCoversStaleInformer 会变红。
set -u
src=$(cd "$(dirname "$0")/.." && pwd)
tmp=$(mktemp -d)
mkdir -p "$tmp/m" && cp -r "$src/go.mod" "$src/kube" "$src/internal" "$tmp/m/"
sed -i 's|^const disableAssumeForMutation = false|const disableAssumeForMutation = true|' "$tmp/m/kube/scheduler/scheduler_test.go"
if diff -q "$src/kube/scheduler/scheduler_test.go" "$tmp/m/kube/scheduler/scheduler_test.go" >/dev/null; then
  echo "✗ 变异没有生效"; rm -rf "$tmp"; exit 1
fi
fails=0
for i in 1 2 3; do
  if ! (cd "$tmp/m" && go test -count=1 -run TestAssumeCacheCoversStaleInformer ./kube/scheduler/ >"$tmp/out" 2>&1); then
    fails=$((fails+1)); last=$(grep -m1 -E "超额分配" "$tmp/out")
  fi
done
rm -rf "$tmp"
if [ "$fails" -ge 1 ]; then
  echo "✓ 变异被抓住（3 次里 $fails 次变红）: $last"
else
  echo "✗ 变异存活：没有 assume 缓存测试也通过了"; exit 1
fi
```

**第 5 步：运行。** 先是全部测试（`-race`），然后变异脚本确认 assume 缓存的测试名副其实。

运行：

```bash
gofmt -l . ; go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test -race -count=1 ./kube/... ./internal/...
```

你应该看到（节选，时间/数字会略有出入）：

```
?   	example.com/miniosb/kube/api	[no test files]
ok  	example.com/miniosb/kube/apiserver	1.248s
ok  	example.com/miniosb/kube/client	1.040s
ok  	example.com/miniosb/kube/controller	4.747s
ok  	example.com/miniosb/kube/core	1.024s
ok  	example.com/miniosb/kube/informer	2.073s
ok  	example.com/miniosb/kube/scheduler	3.145s
ok  	example.com/miniosb/kube/workqueue	1.143s
ok  	example.com/miniosb/internal/dnsmsg	1.016s
?   	example.com/miniosb/internal/fakedns	[no test files]
ok  	example.com/miniosb/internal/httpx	1.025s
?   	example.com/miniosb/internal/kubetest	[no test files]
?   	example.com/miniosb/internal/netutil	[no test files]
?   	example.com/miniosb/internal/nstest	[no test files]
```

运行：

```bash
bash demo/mutate-scheduler.sh
```

你应该看到（节选，时间/数字会略有出入）：

```
✓ 变异被抓住（3 次里 3 次变红）:     scheduler_test.go:346: 节点只能容纳 1 个 Pod，p2 不该被绑定（缓存滞后时超额分配了）: nodeName="a"
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 想“改”一个已创建的 Pod 的 spec | 不允许；答案是删了重建。要标记状态用标签/注解 |
| 多个写者写同一个 status 字段 | 互相覆盖；用 map（key 是 condition type）让合并补丁逐 key 合并 |
| `DELETE` 一个已调度的 Pod 就让对象消失 | 进程还在跑；应先打 `deletionTimestamp` 进入 Terminating，由 kubelet 停进程后强制删除 |
| 调度器每次决策都读 apiserver | 慢且不一致；用 assume 缓存：绑定前先在本地假定占用，避免连续调度到同一资源 |
| 绑定失败后不撤销 assume | 资源被“幽灵占用”；失败要回滚假定 |

## 思考题

1. （原理）为什么 spec 创建后不可变？
2. （变形）从未被调度的 Pod 被删除会怎样？
3. （场景）Pod 一直 Pending，怎么排查？

## 艾宾浩斯复习区

**次日**：不看代码，说出 Pod 的四条铁律。
**第 4 天**：手写一个“过滤 + 打分 + 选最高分”的调度函数，并说明平局如何打破。

- 答案要点（先自己做，再看答案）
    1. 控制器和 kubelet 都以 spec 为期望并据此行动；允许任意修改会让“期望”在运行中漂移，难以保证一致性。需要变更就走“删除重建”，语义最清楚。
    2. 没有进程要停，直接删除，不经过 Terminating。
    3. 看 `PodScheduled` condition 的原因：资源不足、节点不满足过滤条件、或没有节点；再看调度器日志与 assume 缓存。

> ⚠️
>
> **需核对**：教学版调度器只含资源与简单亲和过滤，没有抢占、拓扑分布等；与真实 kube-scheduler 的插件框架不同。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.13 控制器运行时：Manager、Builder、期望值（expectations）与垃圾回收](O.13-%E6%8E%A7%E5%88%B6%E5%99%A8%E8%BF%90%E8%A1%8C%E6%97%B6%EF%BC%9AManager%E3%80%81Builder%E3%80%81%E6%9C%9F%E6%9C%9B%E5%80%BC%EF%BC%88expectations%EF%BC%89%E4%B8%8E%E5%9E%83%E5%9C%BE%E5%9B%9E%E6%94%B6.md)　｜　下一篇：[O.15 kubelet（上）：进程运行时、Pod worker 与状态上报](O.15-kubelet%EF%BC%88%E4%B8%8A%EF%BC%89%EF%BC%9A%E8%BF%9B%E7%A8%8B%E8%BF%90%E8%A1%8C%E6%97%B6%E3%80%81Pod-worker-%E4%B8%8E%E7%8A%B6%E6%80%81%E4%B8%8A%E6%8A%A5.md)
