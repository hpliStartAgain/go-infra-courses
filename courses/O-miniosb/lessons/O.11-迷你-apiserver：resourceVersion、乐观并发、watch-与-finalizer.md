# O.11 迷你 apiserver：resourceVersion、乐观并发、watch 与 finalizer

> 必修 ｜ 建议 150 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 150 分钟｜前置：O.1｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

从这一课开始是 Kubernetes 控制器部分（O.11–O.21）。我们从零造一个**迷你控制平面**，本课是 apiserver：对象存储 + REST API + watch。核心是几条语义——**`resourceVersion`**（全局单调计数器，既是乐观锁版本又是 watch 的续传点）、**乐观并发**（带着旧版本更新就冲突）、**watch**（从某个版本之后的事件流，历史窗口外要求重新 list）、**finalizer**（删除变成两阶段）。

## 为什么要有这一课（和你的工作的联系）

几乎所有“为什么我的控制器出现 Conflict”“为什么事件丢了”“为什么对象删不掉”的问题，答案都在这几条语义里。学完你读 OpenSandbox 的 `kubernetes/` 目录，每一个 `r.Get`、`r.Status().Update` 背后发生了什么都清清楚楚。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `11-o11`。
**从这一课开始是 Kubernetes 控制器部分，共 6 课（O.11–O.16）。** OpenSandbox 的"编排核心"是一个 Kubernetes 控制器：用户创建一个 `BatchSandbox` 对象，控制器负责把它变成一批 Pod，并维护状态；`Pool` 对象则负责预热一批空闲 Pod。真正的控制器依赖 `client-go` / `controller-runtime`，但我们的环境（和你读源码时的心智模型）更需要的是**理解这些库背后的机制**，而不是会调用它们。

所以我们从零造一个**迷你 Kubernetes 控制平面**，只实现控制器真正依赖的那部分语义：

| 课 | 内容 | 对应真实组件 |
| --- | --- | --- |
| **O.11（本课）** | 对象存储 + REST API + watch | kube-apiserver + etcd |
| O.12 | 客户端、Reflector、Informer、本地缓存、限速工作队列 | client-go |
| O.13 | 控制器运行时、OwnerReference 垃圾回收 | controller-runtime |
| O.14 | 调度器 + kubelet（把 Pod 变成真正的进程） | kube-scheduler + kubelet |
| O.15 | BatchSandbox 控制器 | OpenSandbox controller |
| O.16 | Pool 控制器与分配 | OpenSandbox controller |

**学完这六课，你读 OpenSandbox 的 `kubernetes/` 目录，每一个 `r.Get`、`r.Status().Update`、`ctrl.SetControllerReference`、`Owns(&corev1.Pod{})` 背后发生了什么，都会清清楚楚。**

本课造 apiserver。它的核心贡献是这几条**语义**，也是几乎所有"为什么我的控制器出现 Conflict / 为什么事件丢了"问题的答案：

1. **`resourceVersion`（RV）**：每次写入，整个集群共享的计数器加一，写入的对象带上这个版本号。它既是**乐观锁的版本**（更新时必须带着你读到的版本，对不上就 409 Conflict），也是 **watch 的游标**（"给我 RV 大于 N 的所有变化"）。
2. **`generation` 与 status 子资源**：`spec` 是用户**想要**的，`status` 是系统**观察到**的。改 spec 会让 `generation` 加一，改 status 不会；两者通过不同的入口（`PUT` 与 `PUT .../status`）更新，互不覆盖。控制器用 `status.observedGeneration` 告诉用户"我已经处理到哪一版 spec 了"。
3. **list + watch**：先 list 拿到快照和当时的 RV，再从这个 RV 开始 watch，**不丢不重**。服务端只保留有限的历史，客户端落后太多就返回 **410 Gone**，客户端必须重新 list——这是 informer 的 relist 机制的由来。
4. **空更新不产生事件**：如果一次更新没有改变任何内容，既不增加 RV，也不发事件。否则"控制器写回→触发事件→控制器再次调谐→再写回……"会形成死循环。
5. **finalizer 与优雅删除**：对象带有 finalizer 时，`DELETE` 只是打上 `deletionTimestamp`，真正的删除要等所有 finalizer 被移除。这是控制器在对象消失前做清理（比如回收沙箱资源）的唯一可靠手段。

**第 1 步：API 对象模型。** 真实的 Kubernetes 每种资源有自己的 Go 结构体。我们的存储层不关心 `spec` 和 `status` 的内容，只管 `metadata`，所以通用对象 `Object` 把它们存成 `json.RawMessage`（原始 JSON 字节）。类型化的 `Pod`、`BatchSandbox` 在后面的课里定义，它们序列化出来的 JSON 形状与 `Object` 一致，所以客户端能在两者之间无损转换。

`ObjectMeta` 里每个字段都有它的故事：`UID` 区分"同名但不是同一个"的对象（删了重建 UID 变）；`OwnerReferences` 表达"我是谁的从属"，用于级联删除（O.13）；`Finalizers` 和 `DeletionTimestamp` 见上；`GenerateName` 让服务端帮你生成不重复的名字（控制器批量创建 Pod 时用）。

`StatusError` 是 API 的错误类型：带 HTTP 状态码和机器可读的 `reason`。客户端用 `errors.As` + `IsNotFound`/`IsConflict` 判断类别，而不是匹配错误消息字符串——这是 Go 里处理"类型化错误"的惯用法。

**新建 `kube/api/types.go`**

```go
// Package api 定义 mini-k8s 的通用 API 对象和错误。
package api

import (
	"encoding/json"
	"errors"
	"fmt"
	"net/http"
	"time"
)

// OwnerReference 表示"这个对象从属于另一个对象"。
type OwnerReference struct {
	APIVersion string `json:"apiVersion"`
	Kind       string `json:"kind"`
	Name       string `json:"name"`
	UID        string `json:"uid"`
	Controller bool   `json:"controller,omitempty"` // 是否是管理它的控制器（一个对象最多一个）
}

// ObjectMeta 是所有对象共有的元数据。
type ObjectMeta struct {
	Name              string            `json:"name,omitempty"`
	GenerateName      string            `json:"generateName,omitempty"`
	Namespace         string            `json:"namespace,omitempty"`
	UID               string            `json:"uid,omitempty"`
	ResourceVersion   string            `json:"resourceVersion,omitempty"`
	Generation        int64             `json:"generation,omitempty"`
	Labels            map[string]string `json:"labels,omitempty"`
	Annotations       map[string]string `json:"annotations,omitempty"`
	OwnerReferences   []OwnerReference  `json:"ownerReferences,omitempty"`
	Finalizers        []string          `json:"finalizers,omitempty"`
	CreationTimestamp *time.Time        `json:"creationTimestamp,omitempty"`
	DeletionTimestamp *time.Time        `json:"deletionTimestamp,omitempty"`
}

// DeepCopy 返回元数据的深拷贝。
func (m ObjectMeta) DeepCopy() ObjectMeta {
	c := m
	c.Labels = copyMap(m.Labels)
	c.Annotations = copyMap(m.Annotations)
	c.OwnerReferences = append([]OwnerReference(nil), m.OwnerReferences...)
	c.Finalizers = append([]string(nil), m.Finalizers...)
	if m.CreationTimestamp != nil {
		t := *m.CreationTimestamp
		c.CreationTimestamp = &t
	}
	if m.DeletionTimestamp != nil {
		t := *m.DeletionTimestamp
		c.DeletionTimestamp = &t
	}
	return c
}

func copyMap(m map[string]string) map[string]string {
	if m == nil {
		return nil
	}
	c := make(map[string]string, len(m))
	for k, v := range m {
		c[k] = v
	}
	return c
}

// ControllerOf 返回管理这个对象的控制器引用，没有则返回 nil。
func (m ObjectMeta) ControllerOf() *OwnerReference {
	for i := range m.OwnerReferences {
		if m.OwnerReferences[i].Controller {
			return &m.OwnerReferences[i]
		}
	}
	return nil
}

// Object 是存储层使用的通用对象：只理解 metadata，spec 和 status 是不透明的 JSON。
type Object struct {
	Kind       string          `json:"kind"`
	APIVersion string          `json:"apiVersion"`
	Metadata   ObjectMeta      `json:"metadata"`
	Spec       json.RawMessage `json:"spec,omitempty"`
	Status     json.RawMessage `json:"status,omitempty"`
}

// DeepCopy 返回对象的深拷贝。
func (o *Object) DeepCopy() *Object {
	c := *o
	c.Metadata = o.Metadata.DeepCopy()
	c.Spec = append(json.RawMessage(nil), o.Spec...)
	c.Status = append(json.RawMessage(nil), o.Status...)
	if len(c.Spec) == 0 {
		c.Spec = nil
	}
	if len(c.Status) == 0 {
		c.Status = nil
	}
	return &c
}

// ListMeta 是列表的元数据；ResourceVersion 是生成这份列表时的集群版本，之后从它开始 watch。
type ListMeta struct {
	ResourceVersion string `json:"resourceVersion"`
}

// List 是列表响应。
type List struct {
	Kind     string    `json:"kind"`
	Metadata ListMeta  `json:"metadata"`
	Items    []*Object `json:"items"`
}

// 错误原因（reason）。
const (
	ReasonNotFound      = "NotFound"
	ReasonAlreadyExists = "AlreadyExists"
	ReasonConflict      = "Conflict"
	ReasonInvalid       = "Invalid"
	ReasonGone          = "Gone"
	ReasonBadRequest    = "BadRequest"
)

// StatusError 是 API 返回的错误，带 HTTP 状态码和机器可读的 reason。
type StatusError struct {
	Kind    string `json:"kind"`
	Status  string `json:"status"`
	Code    int    `json:"code"`
	Reason  string `json:"reason"`
	Message string `json:"message"`
}

func (e *StatusError) Error() string { return fmt.Sprintf("%s: %s", e.Reason, e.Message) }

func newStatus(code int, reason, format string, args ...any) *StatusError {
	return &StatusError{Kind: "Status", Status: "Failure", Code: code, Reason: reason, Message: fmt.Sprintf(format, args...)}
}

func NotFound(resource, name string) *StatusError {
	return newStatus(http.StatusNotFound, ReasonNotFound, "%s %q not found", resource, name)
}
func AlreadyExists(resource, name string) *StatusError {
	return newStatus(http.StatusConflict, ReasonAlreadyExists, "%s %q already exists", resource, name)
}
func Conflict(format string, args ...any) *StatusError {
	return newStatus(http.StatusConflict, ReasonConflict, format, args...)
}
func Invalid(format string, args ...any) *StatusError {
	return newStatus(http.StatusUnprocessableEntity, ReasonInvalid, format, args...)
}
func BadRequest(format string, args ...any) *StatusError {
	return newStatus(http.StatusBadRequest, ReasonBadRequest, format, args...)
}
func Gone(format string, args ...any) *StatusError {
	return newStatus(http.StatusGone, ReasonGone, format, args...)
}

func hasReason(err error, reason string) bool {
	var se *StatusError
	return errors.As(err, &se) && se.Reason == reason
}

func IsNotFound(err error) bool      { return hasReason(err, ReasonNotFound) }
func IsAlreadyExists(err error) bool { return hasReason(err, ReasonAlreadyExists) }
func IsConflict(err error) bool      { return hasReason(err, ReasonConflict) }
func IsInvalid(err error) bool       { return hasReason(err, ReasonInvalid) }
func IsGone(err error) bool          { return hasReason(err, ReasonGone) }
```

**第 2 步：标签选择器和 JSON Merge Patch。** 两个独立的小工具，各自很短。

**标签选择器**（`app=web,tier!=db,canary`）：控制器用它找"属于我的 Pod"。支持三种条件：`k=v`、`k!=v`、`k`（只要存在）。注意：多个条件之间是 **AND**。

**JSON Merge Patch**（RFC 7386）：`PATCH` 的请求体是对象的"局部"，规则只有三条——对象递归合并；值为 `null` 表示**删除**该键；数组和标量整体替换。OpenSandbox 的控制器分配沙箱时就是用 patch 给 Pod 打注解，因为 patch 只改它关心的字段，不会因为别人同时改了别的字段而冲突。

**新建 `kube/apiserver/selector.go`**

```go
package apiserver

import (
	"fmt"
	"strings"

	"example.com/miniosb/kube/api"
)

type reqOp int

const (
	opEq reqOp = iota
	opNeq
	opExists
)

type requirement struct {
	key, val string
	op       reqOp
}

// Selector 是一组用 AND 连接的标签条件。零值匹配一切。
type Selector struct{ reqs []requirement }

// ParseSelector 解析 "a=b,c!=d,e" 这样的选择器。
func ParseSelector(s string) (Selector, error) {
	var sel Selector
	for _, part := range strings.Split(s, ",") {
		part = strings.TrimSpace(part)
		if part == "" {
			continue
		}
		switch {
		case strings.Contains(part, "!="):
			k, v, _ := strings.Cut(part, "!=")
			sel.reqs = append(sel.reqs, requirement{strings.TrimSpace(k), strings.TrimSpace(v), opNeq})
		case strings.Contains(part, "="):
			k, v, _ := strings.Cut(strings.Replace(part, "==", "=", 1), "=")
			sel.reqs = append(sel.reqs, requirement{strings.TrimSpace(k), strings.TrimSpace(v), opEq})
		default:
			if strings.ContainsAny(part, " !<>") {
				return Selector{}, api.BadRequest("bad label selector %q", part)
			}
			sel.reqs = append(sel.reqs, requirement{key: part, op: opExists})
		}
		if sel.reqs[len(sel.reqs)-1].key == "" {
			return Selector{}, api.BadRequest("empty label key in selector %q", s)
		}
	}
	return sel, nil
}

// MustSelector 是测试用的便捷函数。
func MustSelector(s string) Selector {
	sel, err := ParseSelector(s)
	if err != nil {
		panic(fmt.Sprint(err))
	}
	return sel
}

// Matches 判断一组标签是否满足全部条件。
func (s Selector) Matches(labels map[string]string) bool {
	for _, r := range s.reqs {
		v, ok := labels[r.key]
		switch r.op {
		case opEq:
			if !ok || v != r.val {
				return false
			}
		case opNeq:
			if ok && v == r.val {
				return false
			}
		case opExists:
			if !ok {
				return false
			}
		}
	}
	return true
}
```

**新建 `kube/apiserver/merge.go`**

```go
package apiserver

import (
	"bytes"
	"encoding/json"
)

// mergePatch 实现 JSON Merge Patch（RFC 7386）：对象递归合并，null 删除键，其他值整体替换。
func mergePatch(dst, patch any) any {
	pm, ok := patch.(map[string]any)
	if !ok {
		return patch
	}
	dm, ok := dst.(map[string]any)
	if !ok {
		dm = map[string]any{}
	}
	for k, v := range pm {
		if v == nil {
			delete(dm, k)
		} else {
			dm[k] = mergePatch(dm[k], v)
		}
	}
	return dm
}

// decodeJSON 解码任意 JSON；数字保留为 json.Number，避免大整数丢失精度。
func decodeJSON(b []byte) (any, error) {
	dec := json.NewDecoder(bytes.NewReader(b))
	dec.UseNumber()
	var v any
	err := dec.Decode(&v)
	return v, err
}

// normalize 把 JSON 规范化（键排序、去空白），使语义相同的 JSON 字节也相同。空值和 null 规范化为 nil。
func normalize(raw json.RawMessage) (json.RawMessage, error) {
	if len(bytes.TrimSpace(raw)) == 0 {
		return nil, nil
	}
	v, err := decodeJSON(raw)
	if err != nil {
		return nil, err
	}
	if v == nil {
		return nil, nil
	}
	return json.Marshal(v) // map 的键会按字典序输出
}
```

**第 3 步：Store——整个 apiserver 的心脏。** 先通读设计，再看代码。

**一把大锁。** `Store` 用一个 `sync.Mutex` 保护所有状态。真实的 apiserver 靠 etcd 的事务和 MVCC 获得并发，我们是单进程内存实现，一把锁最简单也最不容易出错：所有的读-检查-写都在锁内完成，天然是原子的（这正是乐观并发里 "比较 RV 然后写" 所需要的原子性）。

**事件历史与 watch。** 每种资源保留最近 N 个事件（`HistorySize`，默认 1024）。`Watch(sinceRV)` 做三件事，且**全程持锁**：

1. 如果 `sinceRV` 比"已被挤出历史的最大 RV"还小，说明中间有事件我们已经丢掉，返回 **Gone**；
2. 把历史里 RV 大于 `sinceRV` 的事件放进新 watcher 的缓冲通道（回放）；
3. 把 watcher 注册进去，之后的新事件会直接投递给它。

**为什么这三步必须在同一个临界区里？** 如果回放和注册之间放开了锁，这个空隙里发生的事件既不在回放里、也没投递给还没注册的 watcher——**丢了**。持锁完成就保证了"回放的历史"与"之后的实时事件"首尾相接，不丢不重。

**慢消费者。** 向 watcher 的通道发送事件是**非阻塞**的。通道满了（消费者太慢）就关闭这个 watcher，让它重新 list。否则一个卡住的客户端会拖住整个 apiserver 的写入路径——持锁时绝不能做可能阻塞的操作。

**所有 `*Locked` 后缀的方法都要求调用方已持锁**——Go 里常见的命名约定。

**新建 `kube/apiserver/store.go`**

```go
// Package apiserver 是迷你 kube-apiserver：内存对象存储 + REST/watch 接口。
package apiserver

import (
	"bytes"
	"crypto/rand"
	"encoding/hex"
	"encoding/json"
	"fmt"
	"regexp"
	"sort"
	"strconv"
	"sync"
	"time"

	"example.com/miniosb/kube/api"
)

// Resource 描述一种可存储的资源。
type Resource struct {
	Plural     string // URL 里的复数名，如 "pods"
	Kind       string // 如 "Pod"
	APIVersion string // 如 "v1"
}

// EventType 是 watch 事件的类型。
type EventType string

const (
	Added    EventType = "ADDED"
	Modified EventType = "MODIFIED"
	Deleted  EventType = "DELETED"
)

// Event 是一条 watch 事件。Object 一经发出就不可修改（多个 watcher 共享同一个指针）。
type Event struct {
	Type   EventType   `json:"type"`
	Object *api.Object `json:"object"`
}

type histEntry struct {
	rv uint64
	ev Event
}

type resStore struct {
	reg       Resource
	objs      map[string]*api.Object // key: namespace/name
	hist      []histEntry
	compacted uint64 // 已被挤出历史的最大 RV
	watchers  map[*Watcher]struct{}
}

// Options 是 Store 的参数。
type Options struct {
	HistorySize int              // 每种资源保留多少条事件，默认 1024
	Now         func() time.Time // 可替换的时钟
}

// Store 是内存对象存储。
type Store struct {
	mu       sync.Mutex
	rv       uint64 // 全局递增的 resourceVersion
	res      map[string]*resStore
	histSize int
	now      func() time.Time
}

// NewStore 创建空的存储。
func NewStore(opt Options) *Store {
	if opt.HistorySize == 0 {
		opt.HistorySize = 1024
	}
	if opt.Now == nil {
		opt.Now = time.Now
	}
	return &Store{res: map[string]*resStore{}, histSize: opt.HistorySize, now: opt.Now}
}

// Register 注册一种资源。
func (s *Store) Register(r Resource) {
	s.mu.Lock()
	defer s.mu.Unlock()
	s.res[r.Plural] = &resStore{reg: r, objs: map[string]*api.Object{}, watchers: map[*Watcher]struct{}{}}
}

func (s *Store) resLocked(plural string) (*resStore, error) {
	rs, ok := s.res[plural]
	if !ok {
		return nil, api.NotFound("resource", plural)
	}
	return rs, nil
}

var nameRE = regexp.MustCompile(`^a-z0-9?$`)

func validName(kind, n string) error {
	if n == "" || len(n) > 253 || !nameRE.MatchString(n) {
		return api.Invalid("invalid %s %q: must be lowercase alphanumerics, '-' or '.', start and end with an alphanumeric, at most 253 characters", kind, n)
	}
	return nil
}

func newUID() string {
	b := make([]byte, 16)
	rand.Read(b)
	h := hex.EncodeToString(b)
	return h[:8] + "-" + h[8:12] + "-" + h[12:16] + "-" + h[16:20] + "-" + h[20:]
}

const suffixAlphabet = "bcdfghjklmnpqrstvwxz2456789"

func randSuffix(n int) string {
	b := make([]byte, n)
	rand.Read(b)
	for i := range b {
		b[i] = suffixAlphabet[int(b[i])%len(suffixAlphabet)]
	}
	return string(b)
}

func key(ns, name string) string { return ns + "/" + name }

// emitLocked 给 o 分配新的 resourceVersion，记入历史并投递给 watcher。调用方持锁。
func (s *Store) emitLocked(rs *resStore, t EventType, o *api.Object) {
	s.rv++
	o.Metadata.ResourceVersion = strconv.FormatUint(s.rv, 10)
	ev := Event{Type: t, Object: o.DeepCopy()}
	rs.hist = append(rs.hist, histEntry{rv: s.rv, ev: ev})
	if len(rs.hist) > s.histSize {
		rs.compacted = rs.hist[0].rv
		rs.hist = rs.hist[1:]
	}
	for w := range rs.watchers {
		if w.matches(ev.Object) {
			select {
			case w.ch <- ev:
			default: // 通道满了：消费者太慢，丢弃这个 watcher，让它重新 list
				w.closeLocked(rs)
			}
		}
	}
}

// Create 创建对象。
func (s *Store) Create(res string, in *api.Object) (*api.Object, error) {
	s.mu.Lock()
	defer s.mu.Unlock()
	rs, err := s.resLocked(res)
	if err != nil {
		return nil, err
	}
	o := in.DeepCopy()
	o.Kind, o.APIVersion = rs.reg.Kind, rs.reg.APIVersion
	if err := validName("namespace", o.Metadata.Namespace); err != nil {
		return nil, err
	}
	if o.Metadata.Name == "" {
		if o.Metadata.GenerateName == "" {
			return nil, api.Invalid("name or generateName is required")
		}
		for i := 0; i < 10 && o.Metadata.Name == ""; i++ {
			if cand := o.Metadata.GenerateName + randSuffix(5); rs.objs[key(o.Metadata.Namespace, cand)] == nil {
				o.Metadata.Name = cand
			}
		}
		if o.Metadata.Name == "" {
			return nil, api.Conflict("could not generate a unique name from %q", o.Metadata.GenerateName)
		}
	}
	if err := validName("name", o.Metadata.Name); err != nil {
		return nil, err
	}
	if _, exists := rs.objs[key(o.Metadata.Namespace, o.Metadata.Name)]; exists {
		return nil, api.AlreadyExists(rs.reg.Kind, o.Metadata.Name)
	}
	if o.Spec, err = normalize(o.Spec); err != nil {
		return nil, api.Invalid("spec is not valid JSON: %v", err)
	}
	o.Status = nil // 创建时不接受 status；status 只能通过 /status 子资源写入
	now := s.now().UTC()
	o.Metadata.UID = newUID()
	o.Metadata.CreationTimestamp = &now
	o.Metadata.DeletionTimestamp = nil
	o.Metadata.Generation = 1
	s.emitLocked(rs, Added, o)
	rs.objs[key(o.Metadata.Namespace, o.Metadata.Name)] = o
	return o.DeepCopy(), nil
}

// Get 读取一个对象。
func (s *Store) Get(res, ns, name string) (*api.Object, error) {
	s.mu.Lock()
	defer s.mu.Unlock()
	rs, err := s.resLocked(res)
	if err != nil {
		return nil, err
	}
	o, ok := rs.objs[key(ns, name)]
	if !ok {
		return nil, api.NotFound(rs.reg.Kind, name)
	}
	return o.DeepCopy(), nil
}

// List 列出对象（ns 为空表示所有命名空间），并返回此刻的集群 resourceVersion。
func (s *Store) List(res, ns string, sel Selector) ([]*api.Object, uint64, error) {
	s.mu.Lock()
	defer s.mu.Unlock()
	rs, err := s.resLocked(res)
	if err != nil {
		return nil, 0, err
	}
	var out []*api.Object
	for _, o := range rs.objs {
		if (ns == "" || o.Metadata.Namespace == ns) && sel.Matches(o.Metadata.Labels) {
			out = append(out, o.DeepCopy())
		}
	}
	sort.Slice(out, func(i, j int) bool {
		return key(out[i].Metadata.Namespace, out[i].Metadata.Name) < key(out[j].Metadata.Namespace, out[j].Metadata.Name)
	})
	return out, s.rv, nil
}

// Update 更新对象。sub 为 "" 时更新 spec 与可变的元数据（忽略 status）；为 "status" 时只更新 status。
// 调用方必须带着自己读到的 resourceVersion，与当前版本不一致就返回 Conflict——这就是乐观并发。
func (s *Store) Update(res string, in *api.Object, sub string) (*api.Object, error) {
	s.mu.Lock()
	defer s.mu.Unlock()
	rs, err := s.resLocked(res)
	if err != nil {
		return nil, err
	}
	return s.updateLocked(rs, in, sub)
}

func (s *Store) updateLocked(rs *resStore, in *api.Object, sub string) (*api.Object, error) {
	k := key(in.Metadata.Namespace, in.Metadata.Name)
	cur, ok := rs.objs[k]
	if !ok {
		return nil, api.NotFound(rs.reg.Kind, in.Metadata.Name)
	}
	if in.Metadata.ResourceVersion == "" {
		return nil, api.Invalid("metadata.resourceVersion must be set on update")
	}
	if in.Metadata.ResourceVersion != cur.Metadata.ResourceVersion {
		return nil, api.Conflict("the object has been modified (have resourceVersion %s, request has %s); please apply your changes to the latest version and try again",
			cur.Metadata.ResourceVersion, in.Metadata.ResourceVersion)
	}
	next := cur.DeepCopy()
	switch sub {
	case "":
		spec, err := normalize(in.Spec)
		if err != nil {
			return nil, api.Invalid("spec is not valid JSON: %v", err)
		}
		if !bytes.Equal(spec, cur.Spec) {
			next.Metadata.Generation++ // spec 变了才增加 generation
		}
		next.Spec = spec
		// 只有这几个元数据字段允许修改；name、uid、creationTimestamp、deletionTimestamp 等保持不变。
		next.Metadata.Labels = in.Metadata.DeepCopy().Labels
		next.Metadata.Annotations = in.Metadata.DeepCopy().Annotations
		next.Metadata.OwnerReferences = in.Metadata.DeepCopy().OwnerReferences
		next.Metadata.Finalizers = in.Metadata.DeepCopy().Finalizers
		if cur.Metadata.DeletionTimestamp != nil { // 正在删除的对象只能减少 finalizer，不能增加
			have := map[string]bool{}
			for _, f := range cur.Metadata.Finalizers {
				have[f] = true
			}
			for _, f := range next.Metadata.Finalizers {
				if !have[f] {
					return nil, api.Invalid("cannot add finalizer %q to an object that is being deleted", f)
				}
			}
		}
	case "status":
		status, err := normalize(in.Status)
		if err != nil {
			return nil, api.Invalid("status is not valid JSON: %v", err)
		}
		next.Status = status
	default:
		return nil, api.NotFound("subresource", sub)
	}
	// 空更新：什么都没变。不增加 RV，不发事件——否则控制器"写回→事件→再调谐→再写回"会死循环。
	a, _ := json.Marshal(cur)
	b, _ := json.Marshal(next)
	if bytes.Equal(a, b) {
		return cur.DeepCopy(), nil
	}
	if next.Metadata.DeletionTimestamp != nil && len(next.Metadata.Finalizers) == 0 {
		delete(rs.objs, k) // 正在删除，且最后一个 finalizer 刚被移除：真正删除
		s.emitLocked(rs, Deleted, next)
		return next.DeepCopy(), nil
	}
	s.emitLocked(rs, Modified, next)
	rs.objs[k] = next
	return next.DeepCopy(), nil
}

// Patch 应用 JSON Merge Patch。如果补丁里没有写 metadata.resourceVersion，则无条件应用到最新版本。
func (s *Store) Patch(res, ns, name, sub string, patch []byte) (*api.Object, error) {
	s.mu.Lock()
	defer s.mu.Unlock()
	rs, err := s.resLocked(res)
	if err != nil {
		return nil, err
	}
	cur, ok := rs.objs[key(ns, name)]
	if !ok {
		return nil, api.NotFound(rs.reg.Kind, name)
	}
	pv, err := decodeJSON(patch)
	if err != nil {
		return nil, api.BadRequest("patch is not valid JSON: %v", err)
	}
	if _, isObj := pv.(map[string]any); !isObj {
		return nil, api.BadRequest("patch must be a JSON object")
	}
	curJSON, _ := json.Marshal(cur)
	cv, _ := decodeJSON(curJSON)
	merged, _ := json.Marshal(mergePatch(cv, pv))
	var in api.Object
	if err := json.Unmarshal(merged, &in); err != nil {
		return nil, api.Invalid("patched object is invalid: %v", err)
	}
	in.Metadata.Name, in.Metadata.Namespace = name, ns // 补丁不能改名字
	return s.updateLocked(rs, &in, sub)
}

// Delete 删除对象。带 finalizer 的对象只是被标记为"正在删除"（设置 deletionTimestamp），等 finalizer 全部移除后才真正消失。
func (s *Store) Delete(res, ns, name string) (*api.Object, error) {
	s.mu.Lock()
	defer s.mu.Unlock()
	rs, err := s.resLocked(res)
	if err != nil {
		return nil, err
	}
	k := key(ns, name)
	cur, ok := rs.objs[k]
	if !ok {
		return nil, api.NotFound(rs.reg.Kind, name)
	}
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
	delete(rs.objs, k)
	last := cur.DeepCopy()
	s.emitLocked(rs, Deleted, last)
	return last.DeepCopy(), nil
}

// Watcher 是一个 watch 订阅。
type Watcher struct {
	s   *Store
	rs  *resStore
	ns  string
	sel Selector
	ch  chan Event
	// closed 由 Store 的锁保护
	closed bool
}

// Events 返回事件通道。通道被关闭意味着 watch 结束（被 Stop，或者因为消费太慢被丢弃），调用方应当重新 list。
func (w *Watcher) Events() <-chan Event { return w.ch }

func (w *Watcher) matches(o *api.Object) bool {
	return (w.ns == "" || o.Metadata.Namespace == w.ns) && w.sel.Matches(o.Metadata.Labels)
}

func (w *Watcher) closeLocked(rs *resStore) {
	if !w.closed {
		w.closed = true
		delete(rs.watchers, w)
		close(w.ch)
	}
}

// Stop 结束订阅。可以重复调用。
func (w *Watcher) Stop() {
	w.s.mu.Lock()
	defer w.s.mu.Unlock()
	w.closeLocked(w.rs)
}

const watchSlack = 256 // 回放之外，给实时事件留的缓冲

// Watch 订阅 resourceVersion 大于 since 的所有事件：先回放历史，再无缝衔接实时事件。
// hasSince 为 false 时不回放，只接收从现在开始的事件。
// 如果 since 太老（所需事件已被挤出历史），返回 Gone，调用方必须重新 list。
func (s *Store) Watch(res, ns string, sel Selector, since uint64, hasSince bool) (*Watcher, error) {
	s.mu.Lock()
	defer s.mu.Unlock()
	rs, err := s.resLocked(res)
	if err != nil {
		return nil, err
	}
	var backlog []Event
	if hasSince {
		if since < rs.compacted {
			return nil, api.Gone("too old resource version: %d (oldest available is after %d)", since, rs.compacted)
		}
		for _, h := range rs.hist {
			if h.rv > since {
				backlog = append(backlog, h.ev)
			}
		}
	}
	w := &Watcher{s: s, rs: rs, ns: ns, sel: sel, ch: make(chan Event, len(backlog)+watchSlack)}
	for _, ev := range backlog {
		if w.matches(ev.Object) {
			w.ch <- ev
		}
	}
	rs.watchers[w] = struct{}{} // 回放与注册在同一个临界区：不丢不重
	return w, nil
}

// ResourceVersion 返回当前的集群版本。
func (s *Store) ResourceVersion() uint64 {
	s.mu.Lock()
	defer s.mu.Unlock()
	return s.rv
}

var _ = fmt.Sprintf
```

**第 4 步：HTTP 层。** 很薄：把 URL 映射到 `Store` 的方法，把 `StatusError` 映射成 HTTP 状态码。

路由结构：

```
POST   /api/namespaces/{ns}/{res}                  创建
GET    /api/namespaces/{ns}/{res}                  列表；?watch=true&resourceVersion=N 变成 watch
GET    /api/namespaces/{ns}/{res}/{name}           读取
PUT    /api/namespaces/{ns}/{res}/{name}           更新（spec + 元数据）
PUT    /api/namespaces/{ns}/{res}/{name}/status    更新 status
PATCH  /api/namespaces/{ns}/{res}/{name}[/status]  JSON merge patch
DELETE /api/namespaces/{ns}/{res}/{name}           删除
```

**watch 的响应格式**：HTTP 长连接，每个事件是一行 JSON（`{"type":"ADDED","object":{...}}\n`），写一个就 `Flush` 一次。这就是真实 Kubernetes watch 的线上格式（不是 SSE，是"换行分隔的 JSON"）。连接结束的三种情况：客户端断开（`r.Context().Done()`）、通道被关（watcher 被丢弃）、服务器关闭。

错误响应体就是 `StatusError` 的 JSON，客户端用状态码和 `reason` 做判断。

**新建 `kube/apiserver/server.go`**

```go
package apiserver

import (
	"encoding/json"
	"errors"
	"io"
	"net/http"
	"strconv"

	"example.com/miniosb/kube/api"
)

// Server 把 Store 暴露为 HTTP API。
type Server struct{ Store *Store }

// NewServer 创建 Server。
func NewServer(s *Store) *Server { return &Server{Store: s} }

func writeJSON(w http.ResponseWriter, code int, v any) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(code)
	json.NewEncoder(w).Encode(v)
}

func writeErr(w http.ResponseWriter, err error) {
	var se *api.StatusError
	if !errors.As(err, &se) {
		se = &api.StatusError{Kind: "Status", Status: "Failure", Code: http.StatusInternalServerError, Reason: "InternalError", Message: err.Error()}
	}
	writeJSON(w, se.Code, se)
}

func readObject(w http.ResponseWriter, r *http.Request) (*api.Object, error) {
	var o api.Object
	if err := json.NewDecoder(http.MaxBytesReader(w, r.Body, 4<<20)).Decode(&o); err != nil {
		return nil, api.BadRequest("invalid object: %v", err)
	}
	return &o, nil
}

// Handler 返回完整的路由。
func (srv *Server) Handler() http.Handler {
	mux := http.NewServeMux()
	const base = "/api/namespaces/{ns}/{res}"
	mux.HandleFunc("POST "+base, srv.create)
	mux.HandleFunc("GET "+base, srv.list)
	mux.HandleFunc("GET "+base+"/{name}", srv.get)
	mux.HandleFunc("PUT "+base+"/{name}", func(w http.ResponseWriter, r *http.Request) { srv.update(w, r, "") })
	mux.HandleFunc("PUT "+base+"/{name}/status", func(w http.ResponseWriter, r *http.Request) { srv.update(w, r, "status") })
	mux.HandleFunc("PATCH "+base+"/{name}", func(w http.ResponseWriter, r *http.Request) { srv.patch(w, r, "") })
	mux.HandleFunc("PATCH "+base+"/{name}/status", func(w http.ResponseWriter, r *http.Request) { srv.patch(w, r, "status") })
	mux.HandleFunc("DELETE "+base+"/{name}", srv.delete)
	return mux
}

func (srv *Server) create(w http.ResponseWriter, r *http.Request) {
	o, err := readObject(w, r)
	if err != nil {
		writeErr(w, err)
		return
	}
	ns := r.PathValue("ns")
	if o.Metadata.Namespace != "" && o.Metadata.Namespace != ns {
		writeErr(w, api.BadRequest("namespace in body (%q) does not match URL (%q)", o.Metadata.Namespace, ns))
		return
	}
	o.Metadata.Namespace = ns
	out, err := srv.Store.Create(r.PathValue("res"), o)
	if err != nil {
		writeErr(w, err)
		return
	}
	writeJSON(w, http.StatusCreated, out)
}

func (srv *Server) get(w http.ResponseWriter, r *http.Request) {
	o, err := srv.Store.Get(r.PathValue("res"), r.PathValue("ns"), r.PathValue("name"))
	if err != nil {
		writeErr(w, err)
		return
	}
	writeJSON(w, http.StatusOK, o)
}

func (srv *Server) list(w http.ResponseWriter, r *http.Request) {
	q := r.URL.Query()
	sel, err := ParseSelector(q.Get("labelSelector"))
	if err != nil {
		writeErr(w, err)
		return
	}
	res, ns := r.PathValue("res"), r.PathValue("ns")
	if q.Get("watch") == "true" {
		srv.watch(w, r, res, ns, sel)
		return
	}
	items, rv, err := srv.Store.List(res, ns, sel)
	if err != nil {
		writeErr(w, err)
		return
	}
	if items == nil {
		items = []*api.Object{}
	}
	writeJSON(w, http.StatusOK, api.List{Kind: "List", Metadata: api.ListMeta{ResourceVersion: strconv.FormatUint(rv, 10)}, Items: items})
}

func (srv *Server) watch(w http.ResponseWriter, r *http.Request, res, ns string, sel Selector) {
	var since uint64
	var hasSince bool
	if v := r.URL.Query().Get("resourceVersion"); v != "" {
		n, err := strconv.ParseUint(v, 10, 64)
		if err != nil {
			writeErr(w, api.BadRequest("bad resourceVersion %q", v))
			return
		}
		since, hasSince = n, true
	}
	wt, err := srv.Store.Watch(res, ns, sel, since, hasSince)
	if err != nil {
		writeErr(w, err)
		return
	}
	defer wt.Stop()
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusOK)
	rc := http.NewResponseController(w)
	rc.Flush() // 让客户端立刻知道 watch 已经建立
	enc := json.NewEncoder(w)
	for {
		select {
		case <-r.Context().Done():
			return
		case ev, ok := <-wt.Events():
			if !ok {
				return // 被丢弃（消费太慢）或被停止
			}
			if enc.Encode(ev) != nil || rc.Flush() != nil {
				return
			}
		}
	}
}

func (srv *Server) update(w http.ResponseWriter, r *http.Request, sub string) {
	o, err := readObject(w, r)
	if err != nil {
		writeErr(w, err)
		return
	}
	if o.Metadata.Name != r.PathValue("name") || (o.Metadata.Namespace != "" && o.Metadata.Namespace != r.PathValue("ns")) {
		writeErr(w, api.BadRequest("name/namespace in body do not match URL"))
		return
	}
	o.Metadata.Namespace = r.PathValue("ns")
	out, err := srv.Store.Update(r.PathValue("res"), o, sub)
	if err != nil {
		writeErr(w, err)
		return
	}
	writeJSON(w, http.StatusOK, out)
}

func (srv *Server) patch(w http.ResponseWriter, r *http.Request, sub string) {
	body, err := io.ReadAll(http.MaxBytesReader(w, r.Body, 4<<20))
	if err != nil {
		writeErr(w, api.BadRequest("reading body: %v", err))
		return
	}
	out, err := srv.Store.Patch(r.PathValue("res"), r.PathValue("ns"), r.PathValue("name"), sub, body)
	if err != nil {
		writeErr(w, err)
		return
	}
	writeJSON(w, http.StatusOK, out)
}

func (srv *Server) delete(w http.ResponseWriter, r *http.Request) {
	o, err := srv.Store.Delete(r.PathValue("res"), r.PathValue("ns"), r.PathValue("name"))
	if err != nil {
		writeErr(w, err)
		return
	}
	writeJSON(w, http.StatusOK, o)
}
```

**第 5 步：测试。** 这一课的测试几乎就是上面五条语义的逐条验证：

- **乐观并发**：两个"客户端"读到同一个版本，先更新的成功、后更新的得到 Conflict，用最新版本重试后成功；
- **generation**：改标签不增加，改 spec 增加；**语义相同但格式不同的 spec**（键顺序、空白）不算变化；
- **status 子资源**：普通 `PUT` 改不了 status，`PUT /status` 改不了 spec；
- **空更新不产生事件**：连续两次相同的更新，第二次 RV 不变且 watcher 收不到事件；
- **finalizer**：带 finalizer 的删除变成 Modified（有 `deletionTimestamp`），移除 finalizer 才发 Deleted；正在删除的对象不能新增 finalizer；
- **merge patch**：加、改、`null` 删除注解；
- **watch**：回放 + 实时衔接、`Gone`、慢消费者被丢弃；
- **最重要的一个——list-then-watch 不丢不重**：一边有 4 个 goroutine 疯狂创建对象，一边做 "List → 用 List 的 RV 开始 Watch"，最后"list 到的 ∪ watch 到的"必须恰好等于全部对象，每个出现一次。这条性质是后面 informer 正确性的地基。

**新建 `kube/apiserver/store_test.go`**

```go
package apiserver

import (
	"encoding/json"
	"fmt"
	"strconv"
	"sync"
	"testing"
	"time"

	"example.com/miniosb/kube/api"
)

var podRes = Resource{Plural: "things", Kind: "Thing", APIVersion: "v1"}

func newStore(t *testing.T) *Store {
	t.Helper()
	s := NewStore(Options{})
	s.Register(podRes)
	return s
}

func thing(name, spec string) *api.Object {
	o := &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: "default"}}
	if spec != "" {
		o.Spec = json.RawMessage(spec)
	}
	return o
}

func mustCreate(t *testing.T, s *Store, o *api.Object) *api.Object {
	t.Helper()
	out, err := s.Create("things", o)
	if err != nil {
		t.Fatal(err)
	}
	return out
}

func rvOf(o *api.Object) uint64 {
	n, _ := strconv.ParseUint(o.Metadata.ResourceVersion, 10, 64)
	return n
}

func TestCreateGetList(t *testing.T) {
	s := newStore(t)
	a := mustCreate(t, s, thing("a", `{"n":1}`))
	if a.Metadata.UID == "" || a.Metadata.Generation != 1 || a.Metadata.CreationTimestamp == nil || a.Kind != "Thing" || rvOf(a) != 1 {
		t.Fatalf("%+v", a.Metadata)
	}
	b := mustCreate(t, s, thing("b", ""))
	if rvOf(b) != 2 {
		t.Fatalf("RV 应全局递增: %d", rvOf(b))
	}
	got, err := s.Get("things", "default", "a")
	if err != nil || string(got.Spec) != `{"n":1}` {
		t.Fatalf("%v %v", got, err)
	}
	items, rv, _ := s.List("things", "default", Selector{})
	if len(items) != 2 || items[0].Metadata.Name != "a" || rv != 2 {
		t.Fatalf("%d %d", len(items), rv)
	}
	if _, err := s.Create("things", thing("a", "")); !api.IsAlreadyExists(err) {
		t.Fatalf("重复创建应是 AlreadyExists: %v", err)
	}
	if _, err := s.Get("things", "default", "nope"); !api.IsNotFound(err) {
		t.Fatalf("%v", err)
	}
	if _, err := s.Get("widgets", "default", "a"); !api.IsNotFound(err) {
		t.Fatalf("未注册的资源: %v", err)
	}
	// 返回的是副本：改它不影响存储。
	got.Metadata.Labels = map[string]string{"x": "y"}
	again, _ := s.Get("things", "default", "a")
	if len(again.Metadata.Labels) != 0 {
		t.Fatal("存储里的对象被外部修改了")
	}
}

func TestValidationAndGenerateName(t *testing.T) {
	s := newStore(t)
	for _, bad := range []string{"Upper", "-x", "x_y", "a b", ""} {
		o := thing(bad, "")
		if bad == "" {
			o.Metadata.GenerateName = ""
		}
		if _, err := s.Create("things", o); !api.IsInvalid(err) {
			t.Errorf("名字 %q 应是 Invalid: %v", bad, err)
		}
	}
	if _, err := s.Create("things", thing("ok", `{not json`)); !api.IsInvalid(err) {
		t.Errorf("坏的 spec JSON: %v", err)
	}
	seen := map[string]bool{}
	for i := 0; i < 50; i++ {
		o := &api.Object{Metadata: api.ObjectMeta{GenerateName: "job-", Namespace: "default"}}
		out := mustCreate(t, s, o)
		if len(out.Metadata.Name) != len("job-")+5 || seen[out.Metadata.Name] {
			t.Fatalf("生成的名字不对或重复: %q", out.Metadata.Name)
		}
		seen[out.Metadata.Name] = true
	}
}

func TestOptimisticConcurrency(t *testing.T) {
	s := newStore(t)
	mustCreate(t, s, thing("a", `{"n":1}`))
	c1, _ := s.Get("things", "default", "a")
	c2, _ := s.Get("things", "default", "a")
	c1.Spec = json.RawMessage(`{"n":2}`)
	c2.Spec = json.RawMessage(`{"n":3}`)
	if _, err := s.Update("things", c1, ""); err != nil {
		t.Fatal(err)
	}
	if _, err := s.Update("things", c2, ""); !api.IsConflict(err) {
		t.Fatalf("基于旧版本的更新应 Conflict: %v", err)
	}
	fresh, _ := s.Get("things", "default", "a")
	fresh.Spec = json.RawMessage(`{"n":3}`)
	if out, err := s.Update("things", fresh, ""); err != nil || string(out.Spec) != `{"n":3}` {
		t.Fatalf("用最新版本重试应成功: %v", err)
	}
	fresh.Metadata.ResourceVersion = ""
	if _, err := s.Update("things", fresh, ""); !api.IsInvalid(err) {
		t.Fatalf("缺少 resourceVersion: %v", err)
	}
}

func TestGenerationTracksOnlySpec(t *testing.T) {
	s := newStore(t)
	mustCreate(t, s, thing("a", `{"x":1,"y":2}`))
	o, _ := s.Get("things", "default", "a")

	o.Metadata.Labels = map[string]string{"k": "v"}
	o, _ = s.Update("things", o, "")
	if o.Metadata.Generation != 1 {
		t.Fatalf("改标签不应增加 generation: %d", o.Metadata.Generation)
	}
	rv := rvOf(o)

	o.Spec = json.RawMessage(`{ "y": 2,   "x": 1 }`) // 语义相同，只是键顺序和空白不同
	o2, _ := s.Update("things", o, "")
	if o2.Metadata.Generation != 1 || rvOf(o2) != rv {
		t.Fatalf("语义相同的 spec 不应算变化: gen=%d rv %d->%d", o2.Metadata.Generation, rv, rvOf(o2))
	}
	o2.Spec = json.RawMessage(`{"x":1,"y":3}`)
	o3, _ := s.Update("things", o2, "")
	if o3.Metadata.Generation != 2 {
		t.Fatalf("改 spec 应增加 generation: %d", o3.Metadata.Generation)
	}
}

func TestStatusSubresourceIsSeparate(t *testing.T) {
	s := newStore(t)
	mustCreate(t, s, thing("a", `{"n":1}`))
	o, _ := s.Get("things", "default", "a")

	o.Status = json.RawMessage(`{"phase":"Running"}`)
	o.Spec = json.RawMessage(`{"n":2}`)
	o, _ = s.Update("things", o, "") // 普通更新：spec 生效，status 被忽略
	if o.Status != nil || string(o.Spec) != `{"n":2}` {
		t.Fatalf("普通更新不应改 status: %s", o.Status)
	}
	o.Status = json.RawMessage(`{"phase":"Running"}`)
	o.Spec = json.RawMessage(`{"n":999}`)
	o, _ = s.Update("things", o, "status") // status 更新：status 生效，spec 被忽略
	if string(o.Status) != `{"phase":"Running"}` || string(o.Spec) != `{"n":2}` || o.Metadata.Generation != 2 {
		t.Fatalf("status 更新不应改 spec/generation: %s %s gen=%d", o.Spec, o.Status, o.Metadata.Generation)
	}
	// 创建时的 status 被丢弃。
	n := thing("b", "")
	n.Status = json.RawMessage(`{"phase":"Hacked"}`)
	if out := mustCreate(t, s, n); out.Status != nil {
		t.Fatal("创建时不应接受 status")
	}
}

func TestNoopUpdateEmitsNothing(t *testing.T) {
	s := newStore(t)
	o := mustCreate(t, s, thing("a", `{"n":1}`))
	w, _ := s.Watch("things", "default", Selector{}, 0, false)
	defer w.Stop()
	out, err := s.Update("things", o, "")
	if err != nil || rvOf(out) != rvOf(o) {
		t.Fatalf("空更新 RV 应不变: %v", err)
	}
	select {
	case ev := <-w.Events():
		t.Fatalf("空更新不应产生事件: %+v", ev)
	case <-time.After(50 * time.Millisecond):
	}
}

func TestMergePatch(t *testing.T) {
	s := newStore(t)
	mustCreate(t, s, thing("a", `{"n":1,"keep":true}`))
	patch := `{"metadata":{"annotations":{"a":"1","b":"2"}},"spec":{"n":2}}`
	o, err := s.Patch("things", "default", "a", "", []byte(patch))
	if err != nil || o.Metadata.Annotations["b"] != "2" || string(o.Spec) != `{"keep":true,"n":2}` || o.Metadata.Generation != 2 {
		t.Fatalf("%v %+v %s", err, o.Metadata, o.Spec)
	}
	o, _ = s.Patch("things", "default", "a", "", []byte(`{"metadata":{"annotations":{"a":null}}}`))
	if _, has := o.Metadata.Annotations["a"]; has || o.Metadata.Annotations["b"] != "2" {
		t.Fatalf("null 应删除键: %v", o.Metadata.Annotations)
	}
	// 补丁里带 resourceVersion 就变成有条件的。
	stale := fmt.Sprintf(`{"metadata":{"resourceVersion":"1","annotations":{"c":"3"}}}`)
	if _, err := s.Patch("things", "default", "a", "", []byte(stale)); !api.IsConflict(err) {
		t.Fatalf("带旧 RV 的补丁应 Conflict: %v", err)
	}
	// 补丁不能改名字，也改不了 status（除非走 /status）。
	o, _ = s.Patch("things", "default", "a", "", []byte(`{"metadata":{"name":"zzz"},"status":{"x":1}}`))
	if o.Metadata.Name != "a" || o.Status != nil {
		t.Fatalf("%s %s", o.Metadata.Name, o.Status)
	}
	o, _ = s.Patch("things", "default", "a", "status", []byte(`{"status":{"phase":"Ready"}}`))
	if string(o.Status) != `{"phase":"Ready"}` {
		t.Fatalf("%s", o.Status)
	}
	if _, err := s.Patch("things", "default", "a", "", []byte(`[1,2]`)); err == nil {
		t.Fatal("补丁必须是对象")
	}
}

func TestFinalizersAndGracefulDelete(t *testing.T) {
	s := newStore(t)
	o := thing("a", "")
	o.Metadata.Finalizers = []string{"example.com/cleanup"}
	mustCreate(t, s, o)
	w, _ := s.Watch("things", "default", Selector{}, 0, false)
	defer w.Stop()

	d, err := s.Delete("things", "default", "a")
	if err != nil || d.Metadata.DeletionTimestamp == nil {
		t.Fatalf("带 finalizer 的删除应只打 deletionTimestamp: %v", err)
	}
	if _, err := s.Get("things", "default", "a"); err != nil {
		t.Fatal("对象应仍然存在")
	}
	if ev := <-w.Events(); ev.Type != Modified {
		t.Fatalf("应发 Modified: %s", ev.Type)
	}
	// 重复删除是幂等的，不产生新事件。
	s.Delete("things", "default", "a")
	// 正在删除时不能加 finalizer。
	cur, _ := s.Get("things", "default", "a")
	cur.Metadata.Finalizers = append(cur.Metadata.Finalizers, "other")
	if _, err := s.Update("things", cur, ""); !api.IsInvalid(err) {
		t.Fatalf("%v", err)
	}
	// 控制器清理完成，移除 finalizer，对象才真正消失。
	cur, _ = s.Get("things", "default", "a")
	cur.Metadata.Finalizers = nil
	if _, err := s.Update("things", cur, ""); err != nil {
		t.Fatal(err)
	}
	if ev := <-w.Events(); ev.Type != Deleted {
		t.Fatalf("应发 Deleted: %s", ev.Type)
	}
	if _, err := s.Get("things", "default", "a"); !api.IsNotFound(err) {
		t.Fatal("finalizer 全部移除后应真正删除")
	}
}

func TestLabelSelector(t *testing.T) {
	s := newStore(t)
	for name, labels := range map[string]map[string]string{
		"a": {"app": "web", "tier": "fe"},
		"b": {"app": "web", "tier": "db"},
		"c": {"app": "api"},
		"d": nil,
	} {
		o := thing(name, "")
		o.Metadata.Labels = labels
		mustCreate(t, s, o)
	}
	cases := map[string][]string{
		"app=web":              {"a", "b"},
		"app=web,tier!=db":     {"a"},
		"tier":                 {"a", "b"},
		"app!=web":             {"c", "d"},
		"app==api":             {"c"},
		"":                     {"a", "b", "c", "d"},
		"app=web,app=api":      nil,
		"nonexistent=whatever": nil,
	}
	for sel, want := range cases {
		items, _, _ := s.List("things", "default", MustSelector(sel))
		var got []string
		for _, o := range items {
			got = append(got, o.Metadata.Name)
		}
		if fmt.Sprint(got) != fmt.Sprint(want) {
			t.Errorf("%q: 得到 %v，期望 %v", sel, got, want)
		}
	}
	if _, err := ParseSelector("a b"); err == nil {
		t.Error("坏选择器应报错")
	}
}

func recv(t *testing.T, w *Watcher) Event {
	t.Helper()
	select {
	case ev, ok := <-w.Events():
		if !ok {
			t.Fatal("watch 通道被关闭")
		}
		return ev
	case <-time.After(2 * time.Second):
		t.Fatal("等待事件超时")
	}
	return Event{}
}

func TestWatchReplaysThenGoesLive(t *testing.T) {
	s := newStore(t)
	a := mustCreate(t, s, thing("a", ""))                             // RV 1
	b := mustCreate(t, s, thing("b", ""))                             // RV 2
	s.Delete("things", "default", "a")                                // RV 3
	w, err := s.Watch("things", "default", Selector{}, rvOf(a), true) // 回放 RV>1：b 的 Added、a 的 Deleted
	if err != nil {
		t.Fatal(err)
	}
	defer w.Stop()
	if ev := recv(t, w); ev.Type != Added || ev.Object.Metadata.Name != "b" || rvOf(ev.Object) != rvOf(b) {
		t.Fatalf("%+v", ev)
	}
	if ev := recv(t, w); ev.Type != Deleted || ev.Object.Metadata.Name != "a" {
		t.Fatalf("%+v", ev)
	}
	mustCreate(t, s, thing("c", ""))
	if ev := recv(t, w); ev.Type != Added || ev.Object.Metadata.Name != "c" {
		t.Fatalf("实时事件应紧接着回放: %+v", ev)
	}
	// 命名空间和选择器过滤。
	w2, _ := s.Watch("things", "other-ns", Selector{}, 0, false)
	defer w2.Stop()
	mustCreate(t, s, thing("d", ""))
	select {
	case ev := <-w2.Events():
		t.Fatalf("其他命名空间的事件不应到达: %+v", ev)
	case <-time.After(50 * time.Millisecond):
	}
}

func TestWatchTooOldIsGone(t *testing.T) {
	s := NewStore(Options{HistorySize: 5})
	s.Register(podRes)
	for i := 0; i < 20; i++ {
		mustCreate(t, s, thing(fmt.Sprintf("o%d", i), ""))
	}
	if _, err := s.Watch("things", "default", Selector{}, 3, true); !api.IsGone(err) {
		t.Fatalf("太老的 RV 应是 Gone: %v", err)
	}
	if _, err := s.Watch("things", "default", Selector{}, 18, true); err != nil {
		t.Fatalf("最近的 RV 应能 watch: %v", err)
	}
	if w, err := s.Watch("things", "default", Selector{}, 15, true); err != nil { // 恰好在窗口边缘
		t.Fatalf("%v", err)
	} else {
		w.Stop()
	}
}

func TestSlowWatcherIsDropped(t *testing.T) {
	s := newStore(t)
	w, _ := s.Watch("things", "default", Selector{}, 0, false)
	for i := 0; i < watchSlack+50; i++ {
		mustCreate(t, s, thing(fmt.Sprintf("o%d", i), "")) // 一个都不读
	}
	n := 0
	timeout := time.After(2 * time.Second)
	for {
		select {
		case _, ok := <-w.Events():
			if !ok {
				if n != watchSlack {
					t.Fatalf("被丢弃前应已缓冲 %d 个事件，实际 %d", watchSlack, n)
				}
				w.Stop() // 再次 Stop 是安全的
				return
			}
			n++
		case <-timeout:
			t.Fatal("慢消费者应被关闭")
		}
	}
}

// 这条性质是 informer 正确性的地基：List 之后用其 RV 开始 Watch，
// 与此同时有人在不停写入，最终 list 到的和 watch 到的合起来恰好是全部对象，每个一次。
func TestListThenWatchNeverMissesOrDuplicates(t *testing.T) {
	s := newStore(t)
	const writers, perWriter = 4, 100
	var wg sync.WaitGroup
	start := make(chan struct{})
	for w := 0; w < writers; w++ {
		wg.Add(1)
		go func(w int) {
			defer wg.Done()
			<-start
			for i := 0; i < perWriter; i++ {
				mustCreate(t, s, thing(fmt.Sprintf("w%d-%d", w, i), ""))
			}
		}(w)
	}
	close(start)
	time.Sleep(time.Millisecond) // 让写入进行到一半
	items, rv, _ := s.List("things", "default", Selector{})
	watcher, err := s.Watch("things", "default", Selector{}, rv, true)
	if err != nil {
		t.Fatal(err)
	}
	defer watcher.Stop()
	seen := map[string]int{}
	for _, o := range items {
		seen[o.Metadata.Name]++
	}
	// 必须边写边读：不读的话 watcher 会因为消费太慢被丢弃（这是上一个测试验证的行为）。
	for len(seen) < writers*perWriter {
		ev := recv(t, watcher)
		if rvOf(ev.Object) <= rv {
			t.Fatalf("watch 不应重放 list 之前的事件: %d <= %d", rvOf(ev.Object), rv)
		}
		seen[ev.Object.Metadata.Name]++
	}
	wg.Wait()
	select { // 全部到齐之后不应再有多余（重复）的事件
	case ev := <-watcher.Events():
		t.Fatalf("多余的事件: %+v", ev)
	case <-time.After(50 * time.Millisecond):
	}
	if len(seen) != writers*perWriter {
		t.Fatalf("丢了对象: %d/%d", len(seen), writers*perWriter)
	}
	for name, n := range seen {
		if n != 1 {
			t.Fatalf("%s 出现了 %d 次", name, n)
		}
	}
}
```

**新建 `kube/apiserver/server_test.go`**

```go
package apiserver

import (
	"bufio"
	"encoding/json"
	"io"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"
	"time"

	"example.com/miniosb/kube/api"
)

func newHTTP(t *testing.T) (*httptest.Server, *Store) {
	t.Helper()
	s := newStore(t)
	ts := httptest.NewServer(NewServer(s).Handler())
	t.Cleanup(ts.Close)
	return ts, s
}

func do(t *testing.T, method, url, body string) (int, []byte) {
	t.Helper()
	req, _ := http.NewRequest(method, url, strings.NewReader(body))
	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	b, _ := io.ReadAll(resp.Body)
	return resp.StatusCode, b
}

func TestHTTPStatusCodes(t *testing.T) {
	ts, _ := newHTTP(t)
	base := ts.URL + "/api/namespaces/default/things"
	if c, _ := do(t, "POST", base, `{"metadata":{"name":"a"},"spec":{"n":1}}`); c != 201 {
		t.Fatalf("创建 = %d", c)
	}
	if c, b := do(t, "POST", base, `{"metadata":{"name":"a"}}`); c != 409 || !strings.Contains(string(b), "AlreadyExists") {
		t.Fatalf("重复创建 = %d %s", c, b)
	}
	if c, _ := do(t, "GET", base+"/nope", ""); c != 404 {
		t.Fatalf("%d", c)
	}
	if c, _ := do(t, "POST", base, `{"metadata":{"name":"BAD"}}`); c != 422 {
		t.Fatalf("%d", c)
	}
	if c, _ := do(t, "POST", base, `not json`); c != 400 {
		t.Fatalf("%d", c)
	}
	if c, _ := do(t, "POST", base, `{"metadata":{"name":"x","namespace":"other"}}`); c != 400 {
		t.Fatalf("命名空间不一致 = %d", c)
	}
	code, body := do(t, "GET", base+"/a", "")
	var o api.Object
	json.Unmarshal(body, &o)
	if code != 200 || o.Metadata.ResourceVersion == "" {
		t.Fatal(code)
	}
	if c, _ := do(t, "PUT", base+"/a", `{"metadata":{"name":"a","resourceVersion":"999"},"spec":{"n":2}}`); c != 409 {
		t.Fatalf("旧版本更新 = %d", c)
	}
	if c, _ := do(t, "PATCH", base+"/a", `{"metadata":{"labels":{"k":"v"}}}`); c != 200 {
		t.Fatalf("patch = %d", c)
	}
	code, body = do(t, "GET", base+"?labelSelector=k%3Dv", "")
	var l api.List
	json.Unmarshal(body, &l)
	if code != 200 || len(l.Items) != 1 || l.Metadata.ResourceVersion == "" {
		t.Fatalf("%d %s", code, body)
	}
	code, body = do(t, "GET", base+"?labelSelector=k%3Dother", "")
	if !strings.Contains(string(body), `"items":[]`) {
		t.Fatalf("空列表应序列化为 []: %s", body)
	}
	if c, _ := do(t, "DELETE", base+"/a", ""); c != 200 {
		t.Fatalf("%d", c)
	}
	if c, _ := do(t, "DELETE", base+"/a", ""); c != 404 {
		t.Fatalf("%d", c)
	}
}

func TestHTTPWatchStreamsLines(t *testing.T) {
	ts, s := newHTTP(t)
	base := ts.URL + "/api/namespaces/default/things"
	mustCreate(t, s, thing("a", ""))
	_, rv, _ := s.List("things", "default", Selector{})

	resp, err := http.Get(base + "?watch=true&resourceVersion=" + itoa(rv))
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	if resp.StatusCode != 200 {
		t.Fatal(resp.StatusCode)
	}
	lines := make(chan Event, 4)
	go func() {
		sc := bufio.NewScanner(resp.Body)
		for sc.Scan() {
			var ev Event
			if json.Unmarshal(sc.Bytes(), &ev) == nil {
				lines <- ev
			}
		}
		close(lines)
	}()
	mustCreate(t, s, thing("b", ""))
	s.Delete("things", "default", "b")
	for _, want := range []EventType{Added, Deleted} {
		select {
		case ev := <-lines:
			if ev.Type != want || ev.Object.Metadata.Name != "b" {
				t.Fatalf("%+v", ev)
			}
		case <-time.After(2 * time.Second):
			t.Fatal("没有收到事件")
		}
	}
}

func itoa(n uint64) string { b, _ := json.Marshal(n); return string(b) }

func TestHTTPWatchGone(t *testing.T) {
	s := NewStore(Options{HistorySize: 3})
	s.Register(podRes)
	ts := httptest.NewServer(NewServer(s).Handler())
	defer ts.Close()
	for i := 0; i < 10; i++ {
		mustCreate(t, s, thing("o"+itoa(uint64(i)), ""))
	}
	code, body := do(t, "GET", ts.URL+"/api/namespaces/default/things?watch=true&resourceVersion=1", "")
	if code != 410 || !strings.Contains(string(body), "Gone") {
		t.Fatalf("太老的 RV 应 410: %d %s", code, body)
	}
	if code, _ := do(t, "GET", ts.URL+"/api/namespaces/default/things?watch=true&resourceVersion=abc", ""); code != 400 {
		t.Fatalf("%d", code)
	}
}
```

**第 6 步：运行。** 下面是 `-race` 下的全部测试。这一课的并发测试（list-then-watch、慢消费者）在 `-race` 下特别有意义：`Store` 的所有共享状态都在同一把锁后面，`-race` 能证明我们没有哪条路径漏锁（尤其是 `Watcher.closed` 和 `rs.watchers` 的读写）。

运行：

```bash
gofmt -l . ; go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test -race -count=1 ./kube/...
```

你应该看到（节选，时间/数字会略有出入）：

```
?   	example.com/miniosb/kube/api	[no test files]
ok  	example.com/miniosb/kube/apiserver	1.239s
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 更新时不带 `resourceVersion` | 后写覆盖先写，丢更新；要求带版本，对不上返回 409 Conflict |
| watch 从“现在”开始而不是从 list 的版本开始 | list 和 watch 之间发生的变更丢了；必须从 list 返回的版本接着 watch |
| 历史窗口无限增长 | 内存泄漏；窗口有限，过期的版本返回 410 Gone，客户端要重新 list |
| 带 finalizer 的对象被直接删除 | 清理逻辑没机会运行；删除只设置 `deletionTimestamp`，finalizer 清空后才真正消失 |
| 事件通道满了就阻塞写入 | 慢消费者拖住整个存储；对慢 watcher 要断开而不是阻塞 |

## 思考题

1. （原理）为什么 `resourceVersion` 是全局一个计数器，而不是每个对象各一个？
2. （变形）客户端拿到 410 Gone 该怎么办？
3. （场景）控制器日志里大量 Conflict，怎么办？

## 艾宾浩斯复习区

**次日**：不看代码，说出 `resourceVersion` 的三种用途，以及 410 Gone 的含义。
**第 4 天**：手写一个带版本的内存存储：`Create/Update(rv)/Delete`，Update 对不上返回冲突。

- 答案要点（先自己做，再看答案）
    1. watch 要按“全集群的时间线”续传：客户端记住最后看到的版本，断线后从它之后继续。全局单调才能给所有事件定序；乐观锁只是顺带用法。
    2. 说明它落后太多，历史已被丢弃；只能重新 list 拿到最新状态和新版本，再从新版本 watch。这是 Reflector 的 relist 逻辑。
    3. Conflict 本身是正常的乐观并发信号：重新读最新对象、重新应用修改、再写。若持续大量出现，查是不是多个写者在争同一个对象或在用过期缓存直接写。

> ⚠️
>
> **需核对**：这是为理解控制器机制而写的教学版 apiserver，不是 Kubernetes 的兼容实现（没有鉴权、准入、etcd 一致性等）。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.10 组装 egress sidecar：策略 API、启动顺序与"撤销要真的撤销"](O.10-%E7%BB%84%E8%A3%85-egress-sidecar%EF%BC%9A%E7%AD%96%E7%95%A5-API%E3%80%81%E5%90%AF%E5%8A%A8%E9%A1%BA%E5%BA%8F%E4%B8%8E%E6%92%A4%E9%94%80%E8%A6%81%E7%9C%9F%E7%9A%84%E6%92%A4%E9%94%80.md)　｜　下一篇：[O.12 client、Informer 与限速工作队列：控制器的"眼睛"和"待办清单"](O.12-client%E3%80%81Informer-%E4%B8%8E%E9%99%90%E9%80%9F%E5%B7%A5%E4%BD%9C%E9%98%9F%E5%88%97%EF%BC%9A%E6%8E%A7%E5%88%B6%E5%99%A8%E7%9A%84%E7%9C%BC%E7%9D%9B%E5%92%8C%E5%BE%85%E5%8A%9E%E6%B8%85%E5%8D%95.md)
