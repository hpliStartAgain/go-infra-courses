# O.13 控制器运行时：Manager、Builder、期望值（expectations）与垃圾回收

> 必修 ｜ 建议 150 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 150 分钟｜前置：O.12｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

把 informer 与工作队列装配成**控制器运行时**（controller-runtime 的教学版）：共享 informer、缓存同步完成才启动 worker、`For`/`Owns` 的事件→key 映射、Reconcile 结果语义（出错退避、`RequeueAfter`、成功 Forget）、panic 隔离与优雅停机。再补两个生产级控制器必须理解的东西：**Expectations**（缓存滞后导致重复创建）与 **ownerReference 垃圾回收**。

## 为什么要有这一课（和你的工作的联系）

Expectations 是 Kubernetes 控制器最经典的 bug 来源（ReplicaSet 用它解决），OpenSandbox 的 Pool 批量创建预热 Pod 同样面临。理解它，你写任何“批量创建子资源”的控制器都不会重复创建。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `13-o13`。
上一课造好了控制器的"眼睛"（informer）和"待办清单"（workqueue）。这一课把它们装配成一个能用的**控制器运行时**，对应 Go 生态里的 `controller-runtime`——也就是 OpenSandbox 控制器源码里满屏出现的那些东西：

```go
ctrl.NewControllerManagedBy(mgr).
    For(&sandboxv1alpha1.BatchSandbox{}).
    Owns(&corev1.Pod{}).
    Complete(r)
```

这短短几行背后，运行时替你做了五件事。本课逐个造出来：

| # | 运行时做的事 | 不做会怎样 |
| --- | --- | --- |
| 1 | **共享 informer**：同一种资源，所有控制器共用一个 list+watch | 每个控制器各开一条连接，apiserver 被打爆 |
| 2 | **缓存同步完成才启动 worker** | 第一次 reconcile 读到空缓存，以为"一个 Pod 都没有"，于是**重复创建** |
| 3 | **事件 → key 的映射**：`For` 直接入队，`Owns` 通过 ownerReference 找到主人再入队 | 子对象（Pod）变了，父对象（BatchSandbox）不知道 |
| 4 | **Reconcile 的结果语义**：出错 → 退避重试；`RequeueAfter` → 定时再来；成功 → `Forget` | 失败的对象要么被遗忘，要么把 apiserver 打爆 |
| 5 | **panic 隔离、优雅停机** | 一个坏对象让整个控制器崩溃 |

然后补上两个**生产级控制器必须理解**的东西：

- **Expectations（期望值）**：缓存是**滞后**的。你刚创建了 3 个 Pod，马上又被触发了一次 reconcile，这时缓存里还看不到那 3 个 Pod，于是你又创建了 3 个——**重复创建**。这是 Kubernetes 控制器最经典的 bug（ReplicaSet 控制器用 expectations 解决它）。OpenSandbox 的 Pool 控制器批量创建预热 Pod 时同样面临它。
- **垃圾回收（GC）**：`ownerReferences` 本身只是一条记录，真正让"删除 BatchSandbox 时它的 Pod 自动消失"的是 GC 控制器。我们自己写一个，并处理好三个陷阱：缓存是陈旧的（删除前必须**实时**确认主人真的不在了）、"删了又重建同名对象"（靠 UID 区分）、多个主人（全部消失才删）。

**第 1 步：先补一个安全机制——带 UID 前置条件的删除。**

GC 的逻辑是"读缓存 → 判断主人没了 → 删除依赖对象"。这中间有一个时间窗口：如果这期间有人把同名的依赖对象删了又重建（新对象的主人是有效的），我们按**名字**删除就会误杀新对象。这是经典的 TOCTOU（检查时间 ≠ 使用时间）问题。

解决办法是 Kubernetes 的 **precondition**：删除请求带上我们检查过的那个对象的 UID，服务端发现当前对象的 UID 不一致就拒绝（409 Conflict）。我们给 Store/Server/Client 各加一点：

**修改 `kube/apiserver/store.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
func (s *Store) Delete(res, ns, name string) (*api.Object, error) {
	s.mu.Lock()
```

新：

```go
func (s *Store) Delete(res, ns, name string) (*api.Object, error) {
	return s.DeleteIf(res, ns, name, "")
}

// DeleteIf 与 Delete 相同，但 uid 非空时要求当前对象的 UID 与之一致（前置条件），否则返回 Conflict。
func (s *Store) DeleteIf(res, ns, name, uid string) (*api.Object, error) {
	s.mu.Lock()
```

旧：

```go
	if len(cur.Metadata.Finalizers) > 0 {
		if cur.Metadata.DeletionTimestamp != nil {
			return cur.DeepCopy(), nil // 已经在删除中
```

新：

```go
	if uid != "" && cur.Metadata.UID != uid {
		return nil, api.Conflict("precondition failed: UID in precondition is %s, but the object has UID %s", uid, cur.Metadata.UID)
	}
	if len(cur.Metadata.Finalizers) > 0 {
		if cur.Metadata.DeletionTimestamp != nil {
			return cur.DeepCopy(), nil // 已经在删除中
```

**修改 `kube/apiserver/server.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	o, err := srv.Store.Delete(r.PathValue("res"), r.PathValue("ns"), r.PathValue("name"))
```

新：

```go
	o, err := srv.Store.DeleteIf(r.PathValue("res"), r.PathValue("ns"), r.PathValue("name"), r.URL.Query().Get("uid"))
```

**修改 `kube/client/client.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
// EventType 与服务端的取值一致（线上格式）。
```

新：

```go
// DeleteWithUID 只在对象的 UID 与 uid 一致时才删除（前置条件）；不一致返回 Conflict。
func (r *Resource) DeleteWithUID(ctx context.Context, ns, name, uid string) error {
	return r.do(ctx, http.MethodDelete, r.path(ns, name, ""), url.Values{"uid": {uid}}, nil, nil)
}

// EventType 与服务端的取值一致（线上格式）。
```

**新建 `kube/apiserver/precondition_test.go`**

```go
package apiserver

import (
	"testing"

	"example.com/miniosb/kube/api"
)

func TestDeleteUIDPrecondition(t *testing.T) {
	s := newStore(t)
	old := mustCreate(t, s, thing("a", ""))
	if _, err := s.DeleteIf("things", "default", "a", "not-the-uid"); !api.IsConflict(err) {
		t.Fatalf("UID 不一致应 Conflict: %v", err)
	}
	if _, err := s.Get("things", "default", "a"); err != nil {
		t.Fatal("前置条件失败时对象必须还在")
	}
	// 经典竞态：检查之后，对象被删除并以同名重建（新 UID）。按旧 UID 删除不能误杀新对象。
	s.Delete("things", "default", "a")
	fresh := mustCreate(t, s, thing("a", ""))
	if _, err := s.DeleteIf("things", "default", "a", old.Metadata.UID); !api.IsConflict(err) {
		t.Fatalf("应拒绝删除同名的新对象: %v", err)
	}
	if _, err := s.DeleteIf("things", "default", "a", fresh.Metadata.UID); err != nil {
		t.Fatalf("UID 一致应成功: %v", err)
	}
}
```

**第 2 步：期望值（Expectations）。** 先理解问题，再看它多简单。

控制器的 reconcile 是"读缓存 → 算差额 → 动手"。缓存是 informer 异步更新的，写入 apiserver 之后要过一小会儿才会反映到缓存里。时间线：

```
t0 reconcile#1：缓存里 0 个 Pod，想要 3 个 → 创建 3 个（已写入 apiserver）
t1 reconcile#2（被别的事件触发）：缓存里仍然 0 个 Pod（informer 还没收到事件） → 又创建 3 个 ❌ 共 6 个
t2 informer 终于收到 6 个 Pod 的事件……
```

解决办法是在**动手之前**先记一笔账："我刚发起了 3 次创建，在缓存里看到 3 个 Add 事件之前，不要再对这个对象做决策"。

- `Expect(key, adds, dels)`：记下期望。
- `CreationObserved(key)` / `DeletionObserved(key)`：informer 的事件处理器每看到一次相应的事件就减一。
- `Satisfied(key)`：计数都 ≤ 0（或者根本没有记录）才算满足，reconcile 开头先检查，不满足就**直接返回**——等事件到来会重新触发你，不需要自己重试。
- **TTL 兜底**：万一事件永远不来（比如创建请求成功了但对象马上被别人删了、事件被合并），期望值不能让这个对象永久卡死。超过 TTL（默认 5 分钟）视为满足。
- **创建失败时要自己 `CreationObserved`**：那次创建不会产生事件，不抵消就会一直等到 TTL。

还有一个**极其重要的顺序问题**：计数的减少必须和"把 key 放进工作队列"发生在**同一个 handler 里、且减少在前**。如果是两个独立的 handler（各自一个 goroutine），可能队列里的 key 先被 worker 取走执行，此时期望值还没被抵消，`Satisfied` 为 false，reconcile 直接返回；之后期望值才被抵消，但再没有新事件触发它——**卡死**。所以下面的 Builder 提供 `Expect(exp)` 选项，在 `Owns` 的 handler 内部先抵消再入队。

**新建 `kube/controller/expectations.go`**

```go
package controller

import (
	"sync"
	"time"

	"example.com/miniosb/kube/workqueue"
)

// DefaultExpectationTTL 是期望值的兜底过期时间。
const DefaultExpectationTTL = 5 * time.Minute

type expectation struct {
	adds, dels int
	at         time.Time
}

// Expectations 记录"我已经发起了 N 次创建/删除，还没在缓存里看到"。
type Expectations struct {
	mu    sync.Mutex
	items map[string]*expectation
	ttl   time.Duration
	clock workqueue.Clock
}

// NewExpectations 创建期望值表。clk 为 nil 时使用真实时钟。
func NewExpectations(clk workqueue.Clock) *Expectations {
	if clk == nil {
		clk = workqueue.RealClock()
	}
	return &Expectations{items: map[string]*expectation{}, ttl: DefaultExpectationTTL, clock: clk}
}

// Expect 在发起 adds 次创建、dels 次删除之前调用（会覆盖该 key 之前的记录）。
func (e *Expectations) Expect(key string, adds, dels int) {
	e.mu.Lock()
	defer e.mu.Unlock()
	e.items[key] = &expectation{adds: adds, dels: dels, at: e.clock.Now()}
}

// CreationObserved 表示看到了一次创建（informer 的 Add 事件，或一次创建请求失败）。没有记录的 key 忽略。
func (e *Expectations) CreationObserved(key string) {
	e.mu.Lock()
	defer e.mu.Unlock()
	if x, ok := e.items[key]; ok {
		x.adds--
	}
}

// DeletionObserved 表示看到了一次删除。
func (e *Expectations) DeletionObserved(key string) {
	e.mu.Lock()
	defer e.mu.Unlock()
	if x, ok := e.items[key]; ok {
		x.dels--
	}
}

// Satisfied 报告现在是否可以对这个 key 做决策：没有记录、全部抵消、或者已经超过 TTL。
func (e *Expectations) Satisfied(key string) bool {
	e.mu.Lock()
	defer e.mu.Unlock()
	x, ok := e.items[key]
	if !ok || (x.adds <= 0 && x.dels <= 0) {
		return true
	}
	return e.clock.Now().Sub(x.at) > e.ttl
}

// Forget 删除记录（对象被删除时调用）。
func (e *Expectations) Forget(key string) {
	e.mu.Lock()
	defer e.mu.Unlock()
	delete(e.items, key)
}
```

**第 3 步：Manager 与 Controller。**

**Manager** 只管三件事：

1. `Informer(plural)` —— 按资源种类**懒创建并缓存**共享 informer。
2. 注册控制器和"可运行体"（`Runnable`，比如后面的 GC）。
3. `Start(ctx)` —— 先启动所有 informer、**等它们全部同步完成**，再启动 worker 和其它 runnable；`ctx` 取消后依次关闭队列、等所有 goroutine 退出，才返回。

**Controller** 的核心是 worker 循环 `processNext`：

```go
req := queue.Get(); defer queue.Done(req)
res, err := safeReconcile(ctx, req)   // recover 住 panic，转成 error
switch {
case err != nil:           queue.AddRateLimited(req)           // 指数退避重试
case res.RequeueAfter > 0: queue.Forget(req); queue.AddAfter(req, res.RequeueAfter)   // 定时再来（不是失败）
case res.Requeue:          queue.AddRateLimited(req)           // 立刻再来一次，但仍受限速
default:                   queue.Forget(req)                   // 成功：清零退避
}
```

`Forget` 的位置很重要：只有**成功**才清零。`RequeueAfter` 也算成功（"我没出错，只是想过一会儿再看"）。

**Builder** 复刻 controller-runtime 的链式写法：`For` 指定主资源（事件直接转成该对象的 key）；`Owns` 指定子资源（事件转成**它的控制者**的 key——靠 `ownerReferences` 里 `controller: true` 且 `kind` 匹配的那一条）；`Watches` 用自定义函数映射；`Expect` 绑定期望值表。

`Owns` 的 handler 在对象**更新**时，除了新版本的主人，也会入队旧版本的主人——对象被"过继"给别人时，原主人也需要知道自己少了一个孩子。

**新建 `kube/controller/manager.go`**

```go
// Package controller 是迷你的控制器运行时（对应 controller-runtime）。
package controller

import (
	"context"
	"errors"
	"sync"
	"time"

	"example.com/miniosb/kube/client"
	"example.com/miniosb/kube/informer"
)

// Runnable 是由 Manager 管理生命周期的组件：Start 阻塞直到 ctx 结束。
type Runnable interface {
	Start(ctx context.Context) error
}

// ManagerOptions 是 Manager 的参数。
type ManagerOptions struct {
	Resync     time.Duration // informer 的周期性 resync；0 表示关闭
	RetryDelay time.Duration // informer 出错后的重试间隔
	Logf       func(format string, args ...any)
}

// Manager 持有共享 informer，并管理控制器的生命周期。
type Manager struct {
	client *client.Client
	opt    ManagerOptions

	mu          sync.Mutex
	informers   map[string]*informer.Informer
	controllers []*Controller
	runnables   []Runnable
	started     bool
}

// NewManager 创建 Manager。
func NewManager(c *client.Client, opt ManagerOptions) *Manager {
	return &Manager{client: c, opt: opt, informers: map[string]*informer.Informer{}}
}

// Client 返回用于写操作的客户端。
func (m *Manager) Client() *client.Client { return m.client }

func (m *Manager) logf(format string, args ...any) {
	if m.opt.Logf != nil {
		m.opt.Logf(format, args...)
	}
}

// Informer 返回某种资源（跨所有命名空间）的共享 informer，不存在则创建。必须在 Start 之前调用。
func (m *Manager) Informer(plural string) *informer.Informer {
	m.mu.Lock()
	defer m.mu.Unlock()
	if inf, ok := m.informers[plural]; ok {
		return inf
	}
	if m.started {
		panic("controller: Informer(" + plural + ") requested after the manager started")
	}
	inf := informer.New(m.client.Resource(plural), informer.Options{Resync: m.opt.Resync, RetryDelay: m.opt.RetryDelay})
	m.informers[plural] = inf
	return inf
}

// Add 注册一个 Runnable。
func (m *Manager) Add(r Runnable) {
	m.mu.Lock()
	defer m.mu.Unlock()
	m.runnables = append(m.runnables, r)
}

func (m *Manager) addController(c *Controller) {
	m.mu.Lock()
	defer m.mu.Unlock()
	m.controllers = append(m.controllers, c)
}

// Start 启动全部 informer，等待它们同步，再启动控制器和 Runnable；阻塞到 ctx 结束并且所有 goroutine 退出。
func (m *Manager) Start(ctx context.Context) error {
	m.mu.Lock()
	if m.started {
		m.mu.Unlock()
		return errors.New("controller: manager already started")
	}
	m.started = true
	infs := make([]*informer.Informer, 0, len(m.informers))
	for _, inf := range m.informers {
		infs = append(infs, inf)
	}
	ctrls := append([]*Controller(nil), m.controllers...)
	runs := append([]Runnable(nil), m.runnables...)
	m.mu.Unlock()

	var wg sync.WaitGroup
	for _, inf := range infs {
		wg.Add(1)
		go func() { defer wg.Done(); inf.Run(ctx) }()
	}
	// 关键：缓存没同步完就开始 reconcile，会把"还没看到"当成"不存在"，从而重复创建。
	for _, inf := range infs {
		if !inf.WaitForSync(ctx) {
			wg.Wait()
			return ctx.Err()
		}
	}
	for _, c := range ctrls {
		c.start(ctx, &wg)
	}
	for _, r := range runs {
		wg.Add(1)
		go func() {
			defer wg.Done()
			if err := r.Start(ctx); err != nil {
				m.logf("runnable stopped: %v", err)
			}
		}()
	}
	<-ctx.Done()
	for _, c := range ctrls {
		c.q.ShutDown()
	}
	wg.Wait()
	return nil
}
```

**新建 `kube/controller/controller.go`**

```go
package controller

import (
	"context"
	"errors"
	"fmt"
	"runtime/debug"
	"sync"
	"sync/atomic"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/informer"
	"example.com/miniosb/kube/workqueue"
)

// Request 标识一个要调谐的对象。注意：只有 key，没有事件内容。
type Request struct{ Namespace, Name string }

func (r Request) String() string { return r.Namespace + "/" + r.Name }

// RequestFor 返回对象自己的 Request。
func RequestFor(o *api.Object) Request {
	return Request{Namespace: o.Metadata.Namespace, Name: o.Metadata.Name}
}

// Result 是 Reconcile 的结果。
type Result struct {
	Requeue      bool          // 立刻再来一次（受限速器约束）
	RequeueAfter time.Duration // 过这么久再来一次；优先于 Requeue
}

// Reconciler 把一个对象的当前状态向期望状态推进一步。它必须是幂等的。
type Reconciler interface {
	Reconcile(ctx context.Context, req Request) (Result, error)
}

// ReconcilerFunc 让函数充当 Reconciler。
type ReconcilerFunc func(ctx context.Context, req Request) (Result, error)

func (f ReconcilerFunc) Reconcile(ctx context.Context, req Request) (Result, error) {
	return f(ctx, req)
}

// IgnoreNotFound 把 NotFound 错误视为成功（对象已经不在了，没什么可做的）。
func IgnoreNotFound(err error) error {
	if api.IsNotFound(err) {
		return nil
	}
	return err
}

// ControllerStats 是计数器快照。
type ControllerStats struct{ Reconciles, Errors, Panics, Requeues int64 }

// Controller 是一个工作队列加一组 worker。
type Controller struct {
	name    string
	r       Reconciler
	q       *workqueue.Queue[Request]
	workers int
	m       *Manager

	reconciles, errs, panics, requeues atomic.Int64
}

// Stats 返回计数器快照。
func (c *Controller) Stats() ControllerStats {
	return ControllerStats{c.reconciles.Load(), c.errs.Load(), c.panics.Load(), c.requeues.Load()}
}

// NumRequeues 返回某个 key 当前连续失败（被限速重试）的次数。
func (c *Controller) NumRequeues(req Request) int { return c.q.NumRequeues(req) }

// Enqueue 手动入队一个 key（给 Runnable 或测试使用）。
func (c *Controller) Enqueue(req Request) { c.q.Add(req) }

func (c *Controller) start(ctx context.Context, wg *sync.WaitGroup) {
	for i := 0; i < c.workers; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for c.processNext(ctx) {
			}
		}()
	}
}

func (c *Controller) safeReconcile(ctx context.Context, req Request) (res Result, err error) {
	defer func() {
		if p := recover(); p != nil {
			c.panics.Add(1)
			err = fmt.Errorf("panic in reconciler %s for %s: %v\n%s", c.name, req, p, debug.Stack())
		}
	}()
	return c.r.Reconcile(ctx, req)
}

func (c *Controller) processNext(ctx context.Context) bool {
	req, down := c.q.Get()
	if down {
		return false
	}
	defer c.q.Done(req)
	if ctx.Err() != nil {
		return false
	}
	c.reconciles.Add(1)
	res, err := c.safeReconcile(ctx, req)
	switch {
	case err != nil:
		c.errs.Add(1)
		c.m.logf("controller %s: reconcile %s failed: %v", c.name, req, err)
		c.q.AddRateLimited(req)
	case res.RequeueAfter > 0:
		c.requeues.Add(1)
		c.q.Forget(req) // 没出错，只是想过一会儿再看：不累积退避
		c.q.AddAfter(req, res.RequeueAfter)
	case res.Requeue:
		c.requeues.Add(1)
		c.q.AddRateLimited(req)
	default:
		c.q.Forget(req)
	}
	return true
}

// ---- Builder ----

type watchSpec struct {
	plural string
	mapFn  func(*api.Object) []Request
}

// Builder 用链式调用配置一个控制器。
type Builder struct {
	m         *Manager
	name      string
	forPlural string
	forKind   string
	owns      []string
	watches   []watchSpec
	workers   int
	clock     workqueue.Clock
	limiter   workqueue.RateLimiter[Request]
	exp       *Expectations
}

// NewBuilder 开始配置一个控制器。
func NewBuilder(m *Manager, name string) *Builder { return &Builder{m: m, name: name, workers: 1} }

// For 指定主资源：它的事件直接转换成该对象的 Request。
func (b *Builder) For(plural, kind string) *Builder { b.forPlural, b.forKind = plural, kind; return b }

// Owns 指定子资源：它的事件转换成"控制者"的 Request（ownerReference 里 controller=true 且 kind 与 For 的 kind 一致）。
func (b *Builder) Owns(plural string) *Builder { b.owns = append(b.owns, plural); return b }

// Watches 指定任意资源及自定义映射。
func (b *Builder) Watches(plural string, mapFn func(*api.Object) []Request) *Builder {
	b.watches = append(b.watches, watchSpec{plural, mapFn})
	return b
}

// Workers 设置并发 worker 数（同一个 key 永远不会被并发处理）。
func (b *Builder) Workers(n int) *Builder { b.workers = n; return b }

// Clock 替换队列使用的时钟（测试用）。
func (b *Builder) Clock(c workqueue.Clock) *Builder { b.clock = c; return b }

// Limiter 替换队列的限速器。
func (b *Builder) Limiter(l workqueue.RateLimiter[Request]) *Builder { b.limiter = l; return b }

// Expect 绑定期望值表：Owns 的 handler 会在入队之前先抵消期望值。
func (b *Builder) Expect(e *Expectations) *Builder { b.exp = e; return b }

// Complete 创建控制器并注册到 Manager。
func (b *Builder) Complete(r Reconciler) (*Controller, error) {
	if b.forPlural == "" {
		return nil, errors.New("controller: For() is required")
	}
	if b.workers < 1 {
		return nil, errors.New("controller: Workers must be at least 1")
	}
	c := &Controller{
		name: b.name, r: r, workers: b.workers, m: b.m,
		q: workqueue.New(workqueue.Options[Request]{Clock: b.clock, Limiter: b.limiter}),
	}

	enqueue := func(o *api.Object) { c.q.Add(RequestFor(o)) }
	b.m.Informer(b.forPlural).AddHandler(informer.HandlerFuncs{
		Add:    enqueue,
		Update: func(_, cur *api.Object) { enqueue(cur) },
		Delete: func(o *api.Object) {
			if b.exp != nil {
				b.exp.Forget(RequestFor(o).String())
			}
			enqueue(o)
		},
	})

	ownerReq := func(o *api.Object) (Request, bool) {
		if ref := o.Metadata.ControllerOf(); ref != nil && ref.Kind == b.forKind {
			return Request{Namespace: o.Metadata.Namespace, Name: ref.Name}, true
		}
		return Request{}, false
	}
	for _, plural := range b.owns {
		b.m.Informer(plural).AddHandler(informer.HandlerFuncs{
			Add: func(o *api.Object) {
				if req, ok := ownerReq(o); ok {
					if b.exp != nil {
						b.exp.CreationObserved(req.String()) // 必须先抵消，再入队，见上文
					}
					c.q.Add(req)
				}
			},
			Update: func(old, cur *api.Object) {
				if req, ok := ownerReq(cur); ok {
					c.q.Add(req)
				}
				if req, ok := ownerReq(old); ok && req != RequestFor(cur) {
					c.q.Add(req) // 被过继了：原主人也要知道
				}
			},
			Delete: func(o *api.Object) {
				if req, ok := ownerReq(o); ok {
					if b.exp != nil {
						b.exp.DeletionObserved(req.String())
					}
					c.q.Add(req)
				}
			},
		})
	}
	for _, w := range b.watches {
		mapFn := w.mapFn
		add := func(o *api.Object) {
			for _, req := range mapFn(o) {
				c.q.Add(req)
			}
		}
		b.m.Informer(w.plural).AddHandler(informer.HandlerFuncs{
			Add:    add,
			Update: func(_, cur *api.Object) { add(cur) },
			Delete: add,
		})
	}
	b.m.addController(c)
	return c, nil
}
```

**第 4 步：垃圾回收器（GC）。**

设计思路：

- **监听所有类型**。每个对象，只要有 `ownerReferences`，就入 GC 队列（这同时完成了**启动扫描**：GC 启动时每个已有的依赖对象都会收到一个 Add 事件，那些在 GC 停机期间被孤立的对象会被清理）。
- **主人被删除时**，通过按 `ownerUID` 建的索引找到它的所有依赖对象，批量入队——不然要等到依赖对象自己有事件才会被发现。
- **处理一个依赖对象**：只有当它的**所有**主人都不存在时才删除（多主人对象，任何一个主人还活着就保留）。"主人存在"的判断：
    1. 缓存里有，且 UID 相同 → 活着（快速路径）；
    2. 缓存里没有或 UID 不同 → **实时 GET 一次确认**。缓存是滞后的：依赖对象刚创建，它的主人事件可能还没到缓存。只信缓存会把刚创建的健康对象误删！实时确认之后，404 或 UID 不同才算"主人没了"；
    3. 带 `deletionTimestamp` 但还没消失的主人（还有 finalizer 在做清理）→ 仍算活着。后台级联删除的语义是"主人**彻底消失**之后"才删依赖对象。
- **删除时带 UID 前置条件**，防止第 1 步讲的 TOCTOU 误删。
- 无法识别的 `kind`（我们不管理的类型）→ 保守地当作主人还活着。

**新建 `kube/controller/gc.go`**

```go
package controller

import (
	"context"
	"sync"
	"sync/atomic"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/informer"
	"example.com/miniosb/kube/workqueue"
)

// IndexOwnerUID 是 GC 在每个 informer 上建的索引名：按"任意主人的 UID"索引。
const IndexOwnerUID = "gc.ownerUID"

// OwnerUIDsIndex 返回对象所有 ownerReference 的 UID。
func OwnerUIDsIndex(o *api.Object) []string {
	out := make([]string, 0, len(o.Metadata.OwnerReferences))
	for _, r := range o.Metadata.OwnerReferences {
		out = append(out, r.UID)
	}
	return out
}

// ResourceType 描述 GC 管理的一种资源。
type ResourceType struct{ Plural, Kind string }

type gcItem struct {
	plural string
	req    Request
}

// GC 删除"所有主人都已不存在"的对象。
type GC struct {
	m        *Manager
	types    []ResourceType
	byKind   map[string]string // kind -> plural
	q        *workqueue.Queue[gcItem]
	workers  int
	deleted  atomic.Int64
	liveGets atomic.Int64

	beforeDelete func(*api.Object) // 仅供测试：在"判断完毕"和"发出删除"之间制造竞态
}

// NewGC 创建 GC 并注册到 Manager。
func NewGC(m *Manager, types []ResourceType) *GC {
	g := &GC{m: m, types: types, byKind: map[string]string{}, workers: 2,
		q: workqueue.New(workqueue.Options[gcItem]{})}
	for _, t := range types {
		g.byKind[t.Kind] = t.Plural
	}
	for _, t := range types {
		plural := t.Plural
		inf := m.Informer(plural)
		inf.AddIndexer(IndexOwnerUID, OwnerUIDsIndex) // 重复注册时返回错误，忽略即可
		enqueue := func(o *api.Object) {
			if len(o.Metadata.OwnerReferences) > 0 {
				g.q.Add(gcItem{plural, RequestFor(o)})
			}
		}
		inf.AddHandler(informer.HandlerFuncs{
			Add:    enqueue,
			Update: func(_, cur *api.Object) { enqueue(cur) },
			Delete: func(o *api.Object) { g.enqueueDependents(o) },
		})
	}
	m.Add(g)
	return g
}

// Deleted 返回 GC 已经删除的对象数；LiveGets 返回为了确认主人而发起的实时读取次数。
func (g *GC) Deleted() int64  { return g.deleted.Load() }
func (g *GC) LiveGets() int64 { return g.liveGets.Load() }

func (g *GC) enqueueDependents(owner *api.Object) {
	for _, t := range g.types {
		deps, err := g.m.Informer(t.Plural).ByIndex(IndexOwnerUID, owner.Metadata.UID)
		if err != nil {
			continue
		}
		for _, d := range deps {
			g.q.Add(gcItem{t.Plural, RequestFor(d)})
		}
	}
}

// Start 实现 Runnable。
func (g *GC) Start(ctx context.Context) error {
	var wg sync.WaitGroup
	for i := 0; i < g.workers; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for g.processNext(ctx) {
			}
		}()
	}
	<-ctx.Done()
	g.q.ShutDown()
	wg.Wait()
	return nil
}

func (g *GC) processNext(ctx context.Context) bool {
	item, down := g.q.Get()
	if down {
		return false
	}
	defer g.q.Done(item)
	if ctx.Err() != nil {
		return false
	}
	obj, ok := g.m.Informer(item.plural).Get(item.req.Namespace, item.req.Name)
	if !ok || len(obj.Metadata.OwnerReferences) == 0 || obj.Metadata.DeletionTimestamp != nil {
		g.q.Forget(item)
		return true
	}
	gone, err := g.ownersGone(ctx, obj)
	if err != nil {
		g.q.AddRateLimited(item)
		return true
	}
	if gone {
		if g.beforeDelete != nil {
			g.beforeDelete(obj)
		}
		// 带 UID 前置条件：如果这期间同名对象被删了又重建，不会误杀新的。
		err := g.m.Client().Resource(item.plural).DeleteWithUID(ctx, obj.Metadata.Namespace, obj.Metadata.Name, obj.Metadata.UID)
		if err != nil && !api.IsNotFound(err) && !api.IsConflict(err) {
			g.q.AddRateLimited(item)
			return true
		}
		if err == nil {
			g.deleted.Add(1)
		}
	}
	g.q.Forget(item)
	return true
}

// ownersGone 报告 obj 的所有主人是否都已不存在。只要有一个还活着（或无法确认）就返回 false。
func (g *GC) ownersGone(ctx context.Context, obj *api.Object) (bool, error) {
	for _, ref := range obj.Metadata.OwnerReferences {
		plural, known := g.byKind[ref.Kind]
		if !known {
			return false, nil // 不认识的类型：保守地认为主人还活着
		}
		// 快速路径：缓存里有且 UID 相同。
		if o, ok := g.m.Informer(plural).Get(obj.Metadata.Namespace, ref.Name); ok && o.Metadata.UID == ref.UID {
			return false, nil
		}
		// 缓存是滞后的：没找到或 UID 不同时，必须实时确认，不能直接下结论。
		g.liveGets.Add(1)
		o, err := g.m.Client().Resource(plural).Get(ctx, obj.Metadata.Namespace, ref.Name)
		switch {
		case err == nil && o.Metadata.UID == ref.UID:
			return false, nil // 主人还在（可能带 deletionTimestamp：还没彻底消失，算活着）
		case err == nil || api.IsNotFound(err):
			continue // 这位主人确实没了（不存在，或同名但 UID 不同）
		default:
			return false, err
		}
	}
	return true, nil
}
```

**第 5 步：测试——先写公共辅助。**

测试里用三种资源模拟"层层从属"：`widgets`（相当于 BatchSandbox）→ `parts`（相当于 Pod）→ `cells`（再下一层）。`ownerRef` 帮我们构造引用，`start` 在后台跑 Manager，测试结束时取消并**等它完全退出**（防止 goroutine 泄漏污染下一个测试）。

**新建 `kube/controller/helpers_test.go`**

```go
package controller

import (
	"context"
	"fmt"
	"sync"
	"testing"
	"time"

	"example.com/miniosb/internal/kubetest"
	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/apiserver"
)

var (
	widgetRes = apiserver.Resource{Plural: "widgets", Kind: "Widget", APIVersion: "v1"}
	partRes   = apiserver.Resource{Plural: "parts", Kind: "Part", APIVersion: "v1"}
	cellRes   = apiserver.Resource{Plural: "cells", Kind: "Cell", APIVersion: "v1"}
)

func newEnv(t *testing.T) *kubetest.Env { return kubetest.New(t, 0, widgetRes, partRes, cellRes) }

func newMgr(e *kubetest.Env) *Manager {
	return NewManager(e.Client, ManagerOptions{RetryDelay: 10 * time.Millisecond})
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

// never 断言条件在 d 时间内始终不成立。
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

func start(t *testing.T, m *Manager) {
	t.Helper()
	ctx, cancel := context.WithCancel(context.Background())
	done := make(chan struct{})
	go func() { m.Start(ctx); close(done) }()
	t.Cleanup(func() { cancel(); <-done })
}

func mk(name string, labels map[string]string, owners ...api.OwnerReference) *api.Object {
	return &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: "default", Labels: labels, OwnerReferences: owners}}
}

func ownerRef(o *api.Object, controller bool) api.OwnerReference {
	return api.OwnerReference{APIVersion: "v1", Kind: o.Kind, Name: o.Metadata.Name, UID: o.Metadata.UID, Controller: controller}
}

func create(t *testing.T, e *kubetest.Env, plural string, o *api.Object) *api.Object {
	t.Helper()
	out, err := e.Store.Create(plural, o)
	if err != nil {
		t.Fatal(err)
	}
	return out
}

func names(e *kubetest.Env, plural string) []string {
	items, _, _ := e.Store.List(plural, "", apiserver.Selector{})
	out := make([]string, 0, len(items))
	for _, o := range items {
		out = append(out, o.Metadata.Name)
	}
	return out
}

func count(e *kubetest.Env, plural string) int { return len(names(e, plural)) }

type recorder struct {
	mu    sync.Mutex
	calls []Request
}

func (r *recorder) add(req Request) {
	r.mu.Lock()
	r.calls = append(r.calls, req)
	r.mu.Unlock()
}

func (r *recorder) count(req Request) int {
	r.mu.Lock()
	defer r.mu.Unlock()
	n := 0
	for _, c := range r.calls {
		if c == req {
			n++
		}
	}
	return n
}

func (r *recorder) String() string { r.mu.Lock(); defer r.mu.Unlock(); return fmt.Sprint(r.calls) }
```

**第 6 步：运行时的测试。** 每个测试对应前面表格里的一条承诺：

- **水平触发与合并**：第一次 reconcile 被卡住时，连续改 10 次对象；放行后总共只多跑 **1** 次，并且这次读到的是**最新**状态。这就是"队列里存 key 不存事件"的威力。
- **Owns 只认控制者**：`controller: true` 且 `kind` 匹配才会触发；`controller: false` 的引用、别的 kind 的引用都不会。
- **失败退避与 Forget**；**panic 隔离**（一个坏 key panic 不影响别的 key，且它自己还会被重试）；**`RequeueAfter` 用假时钟验证**，不用真等一小时。
- **同一个 key 绝不并发**（通过完整的 Controller 路径再验证一遍）。
- **缓存先同步再 reconcile**；**优雅停机**：ctx 取消后 reconcile 能感知，`Start` 随后返回。

**新建 `kube/controller/controller_test.go`**

```go
package controller

import (
	"context"
	"errors"
	"sync"
	"sync/atomic"
	"testing"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/workqueue"
)

// 水平触发：处理期间的多次变化被合并成一次，并且这一次读到的是最新状态。
func TestLevelTriggeredCoalescing(t *testing.T) {
	e := newEnv(t)
	m := newMgr(e)
	inf := m.Informer("widgets")
	first, release := make(chan struct{}), make(chan struct{})
	var calls atomic.Int32
	var seen atomic.Value
	NewBuilder(m, "w").For("widgets", "Widget").Complete(ReconcilerFunc(func(ctx context.Context, req Request) (Result, error) {
		if calls.Add(1) == 1 {
			close(first)
			<-release
		}
		if o, ok := inf.Get(req.Namespace, req.Name); ok {
			seen.Store(o.Metadata.Labels["v"])
		}
		return Result{}, nil
	}))
	start(t, m)

	create(t, e, "widgets", mk("a", map[string]string{"v": "0"}))
	select {
	case <-first:
	case <-time.After(3 * time.Second):
		t.Fatal("没有触发 reconcile")
	}
	for _, v := range []string{"1", "2", "3", "4", "5", "6", "7", "8", "9", "10"} {
		if _, err := e.Store.Patch("widgets", "default", "a", "", []byte(`{"metadata":{"labels":{"v":"`+v+`"}}}`)); err != nil {
			t.Fatal(err)
		}
	}
	eventually(t, 3*time.Second, "缓存追上最新版本", func() bool {
		o, ok := inf.Get("default", "a")
		return ok && o.Metadata.Labels["v"] == "10"
	})
	close(release)
	eventually(t, 3*time.Second, "第二次 reconcile 看到最新状态", func() bool { v, _ := seen.Load().(string); return calls.Load() >= 2 && v == "10" })
	never(t, 100*time.Millisecond, "出现第三次 reconcile", func() bool { return calls.Load() > 2 })
}

func TestOwnsMapsToController(t *testing.T) {
	e := newEnv(t)
	m := newMgr(e)
	rec := &recorder{}
	NewBuilder(m, "w").For("widgets", "Widget").Owns("parts").Complete(ReconcilerFunc(func(ctx context.Context, req Request) (Result, error) {
		rec.add(req)
		return Result{}, nil
	}))
	start(t, m)

	w1 := create(t, e, "widgets", mk("w1", nil))
	w1.Kind = "Widget"
	eventually(t, 3*time.Second, "w1 被调谐", func() bool { return rec.count(Request{"default", "w1"}) >= 1 })
	time.Sleep(100 * time.Millisecond)
	base := rec.count(Request{"default", "w1"})

	// 不是控制者的引用、别的 kind 的引用：不应触发。
	create(t, e, "parts", mk("p-nonctl", nil, ownerRef(w1, false)))
	other := ownerRef(w1, true)
	other.Kind = "Other"
	create(t, e, "parts", mk("p-otherkind", nil, other))
	never(t, 150*time.Millisecond, "非控制者的子对象触发了 w1", func() bool { return rec.count(Request{"default", "w1"}) > base })

	// 控制者引用：创建、更新、删除都应触发。
	p := create(t, e, "parts", mk("p1", nil, ownerRef(w1, true)))
	eventually(t, 3*time.Second, "创建触发", func() bool { return rec.count(Request{"default", "w1"}) > base })
	n := rec.count(Request{"default", "w1"})
	time.Sleep(100 * time.Millisecond)
	n = rec.count(Request{"default", "w1"})
	e.Store.Patch("parts", "default", "p1", "", []byte(`{"metadata":{"labels":{"x":"1"}}}`))
	eventually(t, 3*time.Second, "更新触发", func() bool { return rec.count(Request{"default", "w1"}) > n })
	time.Sleep(100 * time.Millisecond)
	n = rec.count(Request{"default", "w1"})
	e.Store.Delete("parts", "default", p.Metadata.Name)
	eventually(t, 3*time.Second, "删除触发", func() bool { return rec.count(Request{"default", "w1"}) > n })
}

func TestWatchesWithMapFunc(t *testing.T) {
	e := newEnv(t)
	m := newMgr(e)
	rec := &recorder{}
	NewBuilder(m, "w").For("widgets", "Widget").
		Watches("cells", func(o *api.Object) []Request {
			return []Request{{Namespace: o.Metadata.Namespace, Name: o.Metadata.Labels["widget"]}}
		}).
		Complete(ReconcilerFunc(func(ctx context.Context, req Request) (Result, error) { rec.add(req); return Result{}, nil }))
	start(t, m)
	create(t, e, "widgets", mk("w1", nil))
	eventually(t, 3*time.Second, "w1 被调谐", func() bool { return rec.count(Request{"default", "w1"}) >= 1 })
	time.Sleep(100 * time.Millisecond)
	base := rec.count(Request{"default", "w1"})
	create(t, e, "cells", mk("c1", map[string]string{"widget": "w1"}))
	eventually(t, 3*time.Second, "自定义映射触发", func() bool { return rec.count(Request{"default", "w1"}) > base })
}

func TestErrorsBackOffThenForget(t *testing.T) {
	e := newEnv(t)
	m := newMgr(e)
	var n atomic.Int32
	c, err := NewBuilder(m, "w").For("widgets", "Widget").
		Limiter(&workqueue.ExponentialLimiter[Request]{Base: time.Millisecond, Max: 10 * time.Millisecond}).
		Complete(ReconcilerFunc(func(ctx context.Context, req Request) (Result, error) {
			if n.Add(1) <= 3 {
				return Result{}, errors.New("boom")
			}
			return Result{}, nil
		}))
	if err != nil {
		t.Fatal(err)
	}
	start(t, m)
	create(t, e, "widgets", mk("a", nil))
	eventually(t, 3*time.Second, "失败 3 次后第 4 次成功", func() bool { return n.Load() == 4 && c.NumRequeues(Request{"default", "a"}) == 0 })
	if st := c.Stats(); st.Errors != 3 {
		t.Fatalf("%+v", st)
	}
}

func TestPanicIsolated(t *testing.T) {
	e := newEnv(t)
	m := newMgr(e)
	var badCalls, goodCalls atomic.Int32
	c, _ := NewBuilder(m, "w").For("widgets", "Widget").
		Limiter(&workqueue.ExponentialLimiter[Request]{Base: time.Millisecond, Max: 10 * time.Millisecond}).
		Complete(ReconcilerFunc(func(ctx context.Context, req Request) (Result, error) {
			if req.Name == "bad" {
				if badCalls.Add(1) == 1 {
					panic("kaboom")
				}
				return Result{}, nil
			}
			goodCalls.Add(1)
			return Result{}, nil
		}))
	start(t, m)
	create(t, e, "widgets", mk("bad", nil))
	create(t, e, "widgets", mk("good", nil))
	eventually(t, 3*time.Second, "bad 重试成功、good 不受影响", func() bool { return badCalls.Load() >= 2 && goodCalls.Load() >= 1 })
	if st := c.Stats(); st.Panics != 1 {
		t.Fatalf("%+v", st)
	}
}

func TestRequeueAfterUsesQueueClock(t *testing.T) {
	e := newEnv(t)
	m := newMgr(e)
	clk := workqueue.NewFakeClock(time.Unix(1000, 0))
	var n atomic.Int32
	c, _ := NewBuilder(m, "w").For("widgets", "Widget").Clock(clk).
		Complete(ReconcilerFunc(func(ctx context.Context, req Request) (Result, error) {
			if n.Add(1) == 1 {
				return Result{RequeueAfter: time.Hour}, nil
			}
			return Result{}, nil
		}))
	start(t, m)
	create(t, e, "widgets", mk("a", nil))
	eventually(t, 3*time.Second, "第一次 reconcile 并登记了定时", func() bool { return n.Load() == 1 && c.Stats().Requeues == 1 })
	never(t, 100*time.Millisecond, "时间没动却被再次调谐", func() bool { return n.Load() > 1 })
	clk.Advance(59 * time.Minute)
	never(t, 50*time.Millisecond, "还差 1 分钟", func() bool { return n.Load() > 1 })
	clk.Advance(2 * time.Minute)
	eventually(t, 3*time.Second, "到点后再次调谐", func() bool { return n.Load() == 2 })
	if c.NumRequeues(Request{"default", "a"}) != 0 {
		t.Fatal("RequeueAfter 不应累积退避")
	}
}

func TestSameKeyNeverConcurrent(t *testing.T) {
	e := newEnv(t)
	m := newMgr(e)
	var active sync.Map
	var violations, total atomic.Int32
	NewBuilder(m, "w").For("widgets", "Widget").Workers(4).
		Complete(ReconcilerFunc(func(ctx context.Context, req Request) (Result, error) {
			if _, busy := active.LoadOrStore(req, true); busy {
				violations.Add(1)
			}
			time.Sleep(time.Millisecond)
			active.Delete(req)
			total.Add(1)
			return Result{}, nil
		}))
	start(t, m)
	for _, n := range []string{"a", "b", "c"} {
		create(t, e, "widgets", mk(n, nil))
	}
	for i := 0; i < 20; i++ {
		for _, n := range []string{"a", "b", "c"} {
			e.Store.Patch("widgets", "default", n, "", []byte(`{"metadata":{"annotations":{"i":"`+string(rune('a'+i))+`"}}}`))
		}
		time.Sleep(time.Millisecond)
	}
	time.Sleep(200 * time.Millisecond)
	if violations.Load() != 0 || total.Load() < 3 {
		t.Fatalf("violations=%d total=%d", violations.Load(), total.Load())
	}
}

// 第一次 reconcile 发生时，所有 informer（包括只被 Owns 用到的）都必须已经同步完。
func TestCachesSyncedBeforeFirstReconcile(t *testing.T) {
	e := newEnv(t)
	for i := 0; i < 20; i++ {
		w := create(t, e, "widgets", mk("w"+string(rune('a'+i)), nil))
		w.Kind = "Widget"
		create(t, e, "parts", mk("p"+string(rune('a'+i)), nil, ownerRef(w, true)))
	}
	m := newMgr(e)
	winf, pinf := m.Informer("widgets"), m.Informer("parts")
	var once sync.Once
	var bad atomic.Value
	var calls atomic.Int32
	NewBuilder(m, "w").For("widgets", "Widget").Owns("parts").
		Complete(ReconcilerFunc(func(ctx context.Context, req Request) (Result, error) {
			once.Do(func() {
				if !winf.HasSynced() || !pinf.HasSynced() || len(pinf.List("", nil)) != 20 || len(winf.List("", nil)) != 20 {
					bad.Store("第一次 reconcile 时缓存还没同步完")
				}
			})
			calls.Add(1)
			return Result{}, nil
		}))
	start(t, m)
	eventually(t, 3*time.Second, "所有 widget 被调谐", func() bool { return calls.Load() >= 20 })
	if v := bad.Load(); v != nil {
		t.Fatal(v)
	}
}

func TestGracefulShutdown(t *testing.T) {
	e := newEnv(t)
	m := newMgr(e)
	started, sawCancel := make(chan struct{}), make(chan struct{})
	NewBuilder(m, "w").For("widgets", "Widget").Complete(ReconcilerFunc(func(ctx context.Context, req Request) (Result, error) {
		close(started)
		<-ctx.Done()
		close(sawCancel)
		return Result{}, ctx.Err()
	}))
	ctx, cancel := context.WithCancel(context.Background())
	done := make(chan error, 1)
	go func() { done <- m.Start(ctx) }()
	create(t, e, "widgets", mk("a", nil))
	select {
	case <-started:
	case <-time.After(3 * time.Second):
		t.Fatal("reconcile 没有开始")
	}
	cancel()
	select {
	case <-sawCancel:
	case <-time.After(2 * time.Second):
		t.Fatal("reconcile 没有感知到取消")
	}
	select {
	case err := <-done:
		if err != nil {
			t.Fatal(err)
		}
	case <-time.After(2 * time.Second):
		t.Fatal("Start 没有返回")
	}
	if err := m.Start(context.Background()); err == nil {
		t.Fatal("重复 Start 应报错")
	}
}

func TestBuilderValidation(t *testing.T) {
	m := newMgr(newEnv(t))
	if _, err := NewBuilder(m, "x").Complete(ReconcilerFunc(nil)); err == nil {
		t.Fatal("缺少 For 应报错")
	}
	if _, err := NewBuilder(m, "x").For("widgets", "Widget").Workers(0).Complete(ReconcilerFunc(nil)); err == nil {
		t.Fatal("Workers=0 应报错")
	}
}
```

**第 7 步：把所有东西串起来——一个迷你 ReplicaSet。** 这是整个 Kubernetes 控制器模式的最小完整示例，也是后面 BatchSandbox 控制器的蓝本。

`widget.spec.replicas = N` → 控制器保证有 N 个 `parts` 属于它。每次 reconcile：

1. **读缓存**拿到 widget 和它拥有的 parts（走 `controllerUID` 索引）；
2. **对比**期望与现状，补缺、删多余——创建时用**确定性的名字** `web-0 … web-N-1`，同一个 reconcile 被执行两次也不会重复创建（第二次得到 `AlreadyExists`，忽略即可）。这是对付"缓存滞后"最简单的办法：**让创建操作本身幂等**；
3. **写 status**（`ready`、`observedGeneration`），只在内容有变化时才写，避免无谓的事件。

然后验证四个行为：**扩容、缩容、自愈（手动删掉一个 part 会被重建）、级联删除（删 widget，GC 回收 parts）**。

`generateName` 的场景（名字由服务端随机生成，无法幂等）才需要 Expectations——紧接着用 `Hold()` 精确地制造"缓存滞后"，**证明朴素写法会重复创建、加了 Expectations 就不会**。

**新建 `kube/controller/replicaset_test.go`**

```go
package controller

import (
	"context"
	"fmt"
	"sort"
	"strconv"
	"strings"
	"testing"
	"time"

	"example.com/miniosb/internal/kubetest"
	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/client"
	"example.com/miniosb/kube/informer"
	"example.com/miniosb/kube/workqueue"
)

type widgetSpec struct {
	Replicas int `json:"replicas"`
}

type widgetStatus struct {
	Ready              int   `json:"ready"`
	ObservedGeneration int64 `json:"observedGeneration"`
}

func widgetObj(name string, replicas int) *api.Object {
	o := mk(name, nil)
	o.SetSpec(widgetSpec{Replicas: replicas})
	return o
}

// partSetReconciler：确定性名字版本的迷你 ReplicaSet。
type partSetReconciler struct {
	widgets, parts *informer.Informer
	c              *client.Client
}

func newPartSet(m *Manager) *partSetReconciler {
	r := &partSetReconciler{widgets: m.Informer("widgets"), parts: m.Informer("parts"), c: m.Client()}
	r.parts.AddIndexer("controllerUID", informer.ControllerUIDIndex)
	return r
}

func (r *partSetReconciler) Reconcile(ctx context.Context, req Request) (Result, error) {
	w, ok := r.widgets.Get(req.Namespace, req.Name)
	if !ok || w.Metadata.DeletionTimestamp != nil {
		return Result{}, nil // 已删除：子对象交给 GC
	}
	var spec widgetSpec
	if err := w.DecodeSpec(&spec); err != nil {
		return Result{}, err
	}
	owned, err := r.parts.ByIndex("controllerUID", w.Metadata.UID)
	if err != nil {
		return Result{}, err
	}
	have := map[string]*api.Object{}
	for _, p := range owned {
		have[p.Metadata.Name] = p
	}
	parts := r.c.Resource("parts")
	ready := 0
	for i := 0; i < spec.Replicas; i++ {
		name := fmt.Sprintf("%s-%d", w.Metadata.Name, i)
		if _, ok := have[name]; ok {
			ready++
			continue
		}
		p := mk(name, nil, api.OwnerReference{APIVersion: "v1", Kind: "Widget", Name: w.Metadata.Name, UID: w.Metadata.UID, Controller: true})
		p.Metadata.Namespace = w.Metadata.Namespace
		if _, err := parts.Create(ctx, p); err != nil && !api.IsAlreadyExists(err) { // 幂等创建
			return Result{}, err
		}
	}
	for name, p := range have {
		idx, err := strconv.Atoi(name[strings.LastIndex(name, "-")+1:])
		if err != nil || idx >= spec.Replicas {
			if err := parts.DeleteWithUID(ctx, p.Metadata.Namespace, name, p.Metadata.UID); err != nil && !api.IsNotFound(err) {
				return Result{}, err
			}
		}
	}
	// 只在内容变化时才写 status。
	var cur widgetStatus
	w.DecodeStatus(&cur)
	want := widgetStatus{Ready: ready, ObservedGeneration: w.Metadata.Generation}
	if cur != want {
		w.SetStatus(want)
		if _, err := r.c.Resource("widgets").UpdateStatus(ctx, w); err != nil {
			return Result{}, err // 包括 Conflict：缓存版本旧了，退避后重试
		}
	}
	return Result{}, nil
}

func TestMiniReplicaSetConverges(t *testing.T) {
	e := newEnv(t)
	m := newMgr(e)
	gc := NewGC(m, []ResourceType{{"widgets", "Widget"}, {"parts", "Part"}})
	if _, err := NewBuilder(m, "widget").For("widgets", "Widget").Owns("parts").Workers(2).Complete(newPartSet(m)); err != nil {
		t.Fatal(err)
	}
	start(t, m)

	status := func() widgetStatus {
		o, err := e.Store.Get("widgets", "default", "web")
		var st widgetStatus
		if err == nil {
			o.DecodeStatus(&st)
		}
		return st
	}
	partNames := func() string { n := names(e, "parts"); sort.Strings(n); return strings.Join(n, ",") }

	create(t, e, "widgets", widgetObj("web", 3))
	eventually(t, 5*time.Second, "扩容到 3", func() bool {
		return partNames() == "web-0,web-1,web-2" && status() == widgetStatus{Ready: 3, ObservedGeneration: 1}
	})

	// 缩容：改 spec 之后 generation 变 2，status 追上。
	if _, err := e.Store.Patch("widgets", "default", "web", "", []byte(`{"spec":{"replicas":1}}`)); err != nil {
		t.Fatal(err)
	}
	eventually(t, 5*time.Second, "缩容到 1", func() bool {
		return partNames() == "web-0" && status() == widgetStatus{Ready: 1, ObservedGeneration: 2}
	})

	// 自愈：有人手动删掉了孩子，控制器把它补回来（新 UID）。
	old, _ := e.Store.Get("parts", "default", "web-0")
	e.Store.Delete("parts", "default", "web-0")
	eventually(t, 5*time.Second, "自愈", func() bool {
		p, err := e.Store.Get("parts", "default", "web-0")
		return err == nil && p.Metadata.UID != old.Metadata.UID
	})

	// 级联删除：删 widget，GC 回收全部孩子。
	e.Store.Delete("widgets", "default", "web")
	eventually(t, 5*time.Second, "GC 回收孩子", func() bool { return count(e, "parts") == 0 })
	if gc.Deleted() < 1 {
		t.Fatal("应由 GC 删除")
	}
}

// genReconciler：用 generateName 创建（名字由服务端随机生成，创建无法幂等）。exp 为 nil 就是朴素写法。
type genReconciler struct {
	c              *client.Client
	widgets, parts *informer.Informer
	exp            *Expectations
}

func newGen(m *Manager, exp *Expectations) *genReconciler {
	r := &genReconciler{c: m.Client(), widgets: m.Informer("widgets"), parts: m.Informer("parts"), exp: exp}
	r.parts.AddIndexer("controllerUID", informer.ControllerUIDIndex)
	return r
}

func (r *genReconciler) Reconcile(ctx context.Context, req Request) (Result, error) {
	key := req.String()
	if r.exp != nil && !r.exp.Satisfied(key) {
		return Result{}, nil // 之前发起的创建还没在缓存里看全：等事件来再说
	}
	w, ok := r.widgets.Get(req.Namespace, req.Name)
	if !ok {
		return Result{}, nil
	}
	var spec widgetSpec
	w.DecodeSpec(&spec)
	owned, _ := r.parts.ByIndex("controllerUID", w.Metadata.UID)
	diff := spec.Replicas - len(owned)
	if diff <= 0 {
		return Result{}, nil
	}
	if r.exp != nil {
		r.exp.Expect(key, diff, 0) // 先记账，再动手
	}
	for i := 0; i < diff; i++ {
		p := &api.Object{Metadata: api.ObjectMeta{
			GenerateName: w.Metadata.Name + "-", Namespace: w.Metadata.Namespace,
			OwnerReferences: []api.OwnerReference{{APIVersion: "v1", Kind: "Widget", Name: w.Metadata.Name, UID: w.Metadata.UID, Controller: true}},
		}}
		if _, err := r.c.Resource("parts").Create(ctx, p); err != nil {
			if r.exp != nil {
				r.exp.CreationObserved(key) // 这次创建失败，不会有事件来抵消，自己抵消
			}
			return Result{}, err
		}
	}
	return Result{}, nil
}

// manualMgr 启动 widgets/parts 两个 informer 并等同步，不经过 Manager（这样我们能手动调用 Reconcile）。
func manualMgr(t *testing.T, replicas int, exp *Expectations) (*kubetest.Env, *genReconciler, Request) {
	e := newEnv(t)
	create(t, e, "widgets", widgetObj("web", replicas))
	m := newMgr(e)
	r := newGen(m, exp)
	if exp != nil { // 与 Builder.Expect 等价的观察者
		r.parts.AddHandler(informer.HandlerFuncs{
			Add:    func(o *api.Object) { exp.CreationObserved("default/web") },
			Delete: func(o *api.Object) { exp.DeletionObserved("default/web") },
		})
	}
	ctx, cancel := context.WithCancel(context.Background())
	done := make(chan struct{})
	for _, inf := range []*informer.Informer{r.widgets, r.parts} {
		go func(inf *informer.Informer) { inf.Run(ctx); done <- struct{}{} }(inf)
	}
	for _, inf := range []*informer.Informer{r.widgets, r.parts} {
		if !inf.WaitForSync(ctx) {
			t.Fatal("同步失败")
		}
	}
	t.Cleanup(func() { cancel(); <-done; <-done })
	return e, r, Request{"default", "web"}
}

func TestNaiveGenerateNameOverCreatesUnderCacheLag(t *testing.T) {
	e, r, req := manualMgr(t, 3, nil)
	e.Chaos.Hold() // 冻结缓存：模拟 informer 滞后
	time.Sleep(300 * time.Millisecond)
	if _, err := r.Reconcile(context.Background(), req); err != nil {
		t.Fatal(err)
	}
	if _, err := r.Reconcile(context.Background(), req); err != nil { // 缓存里仍然是 0 个
		t.Fatal(err)
	}
	if got := count(e, "parts"); got != 6 {
		t.Fatalf("朴素写法在缓存滞后时应该重复创建（期望复现 6 个，实际 %d）", got)
	}
}

func TestExpectationsPreventOverCreation(t *testing.T) {
	exp := NewExpectations(nil)
	e, r, req := manualMgr(t, 3, exp)
	e.Chaos.Hold()
	time.Sleep(300 * time.Millisecond)
	for i := 0; i < 3; i++ { // 缓存一直滞后，期间被触发 3 次
		if _, err := r.Reconcile(context.Background(), req); err != nil {
			t.Fatal(err)
		}
	}
	if got := count(e, "parts"); got != 3 {
		t.Fatalf("有期望值时只应创建 3 个，实际 %d", got)
	}
	if exp.Satisfied(req.String()) {
		t.Fatal("缓存还没看到创建，期望值不应满足")
	}
	e.Chaos.Release() // 缓存追上
	eventually(t, 5*time.Second, "期望值被事件抵消", func() bool { return exp.Satisfied(req.String()) })
	if _, err := r.Reconcile(context.Background(), req); err != nil {
		t.Fatal(err)
	}
	if got := count(e, "parts"); got != 3 {
		t.Fatalf("满足之后看到 3 个，不应再创建: %d", got)
	}
}

// 通过 Builder.Expect 走完整路径：快速连续触发许多次 reconcile，最终恰好 5 个。
func TestBuilderExpectEndToEnd(t *testing.T) {
	e := newEnv(t)
	m := newMgr(e)
	exp := NewExpectations(nil)
	if _, err := NewBuilder(m, "w").For("widgets", "Widget").Owns("parts").Expect(exp).Workers(3).Complete(newGen(m, exp)); err != nil {
		t.Fatal(err)
	}
	start(t, m)
	create(t, e, "widgets", widgetObj("web", 5))
	for i := 0; i < 30; i++ { // 不停地给 widget 打标签，制造大量 reconcile 触发
		e.Store.Patch("widgets", "default", "web", "", []byte(`{"metadata":{"labels":{"i":"`+strconv.Itoa(i)+`"}}}`))
		time.Sleep(time.Millisecond)
	}
	eventually(t, 5*time.Second, "5 个", func() bool { return count(e, "parts") == 5 })
	never(t, 300*time.Millisecond, "超过 5 个", func() bool { return count(e, "parts") != 5 })
}

func TestExpectationsTTLAndLifecycle(t *testing.T) {
	clk := workqueue.NewFakeClock(time.Unix(0, 0))
	x := NewExpectations(clk)
	if !x.Satisfied("k") {
		t.Fatal("没有记录应视为满足")
	}
	x.Expect("k", 2, 1)
	x.CreationObserved("k")
	x.CreationObserved("k")
	if x.Satisfied("k") {
		t.Fatal("还差一次删除")
	}
	x.DeletionObserved("k")
	if !x.Satisfied("k") {
		t.Fatal("全部抵消后应满足")
	}
	x.CreationObserved("never-expected") // 没有记录的 key：忽略，不能 panic 或产生负数记录
	x.Expect("k", 1, 0)
	if x.Satisfied("k") {
		t.Fatal()
	}
	clk.Advance(DefaultExpectationTTL + time.Second)
	if !x.Satisfied("k") {
		t.Fatal("超过 TTL 应视为满足，避免对象永久卡死")
	}
	x.Expect("k", 1, 0)
	x.Forget("k")
	if !x.Satisfied("k") {
		t.Fatal("Forget 之后应满足")
	}
}
```

**第 8 步：GC 的测试。** 每个陷阱一个测试：

1. 主人删除 → 依赖对象被回收；**多主人**必须全部消失才回收；
2. **删了又重建同名主人**（UID 变了）→ 引用旧 UID 的依赖对象被回收，引用新 UID 的保留；
3. **主人带 finalizer 正在删除**（还没消失）→ 依赖对象保留，finalizer 清掉之后才回收；
4. **层层级联**：A 拥有 B，B 拥有 C，删 A → B 被回收 → C 随之被回收；
5. **启动扫描**：GC 没运行时被孤立的对象，GC 一启动就被清理；
6. **不误杀**：没有 ownerRef 的对象、主人健在的对象都不动；
7. **TOCTOU 误杀**：GC 判断完毕、发出删除之前，测试钩子把依赖对象删了重建（新对象有健在主人）——UID 前置条件必须挡住；
8. **`ownersGone` 的实时确认**：缓存里什么都没有（informer 还没运行），但主人在服务端存在 → 必须返回"没消失"。

**新建 `kube/controller/gc_test.go`**

```go
package controller

import (
	"context"
	"sync"
	"testing"
	"time"

	"example.com/miniosb/internal/kubetest"
	"example.com/miniosb/kube/api"
)

var allTypes = []ResourceType{{"widgets", "Widget"}, {"parts", "Part"}, {"cells", "Cell"}}

func newGCEnv(t *testing.T, startNow bool) (*kubetest.Env, *Manager, *GC, func(plural string, o *api.Object) *api.Object, func(plural string) int) {
	t.Helper()
	e := newEnv(t)
	m := newMgr(e)
	gc := NewGC(m, allTypes)
	if startNow {
		start(t, m)
	}
	add := func(plural string, o *api.Object) *api.Object { return create(t, e, plural, o) }
	cnt := func(plural string) int { return count(e, plural) }
	return e, m, gc, add, cnt
}

func TestGCDeletesDependentsWhenOwnerGone(t *testing.T) {
	e, _, gc, add, cnt := newGCEnv(t, true)
	w := add("widgets", mk("w", nil))
	add("parts", mk("p1", nil, ownerRef(w, true)))
	add("parts", mk("p2", nil, ownerRef(w, false)))
	add("parts", mk("unowned", nil))
	never(t, 200*time.Millisecond, "主人健在时依赖对象被删", func() bool { return cnt("parts") != 3 })

	e.Store.Delete("widgets", "default", "w")
	eventually(t, 5*time.Second, "依赖对象被回收", func() bool { return cnt("parts") == 1 })
	if _, err := e.Store.Get("parts", "default", "unowned"); err != nil {
		t.Fatal("没有 ownerRef 的对象不能被动")
	}
	if gc.Deleted() != 2 {
		t.Fatalf("deleted=%d", gc.Deleted())
	}
}

func TestGCWaitsForAllOwners(t *testing.T) {
	e, _, _, add, cnt := newGCEnv(t, true)
	w1, w2 := add("widgets", mk("w1", nil)), add("widgets", mk("w2", nil))
	add("parts", mk("shared", nil, ownerRef(w1, false), ownerRef(w2, false)))
	e.Store.Delete("widgets", "default", "w1")
	never(t, 300*time.Millisecond, "还有一个主人时被删", func() bool { return cnt("parts") == 0 })
	e.Store.Delete("widgets", "default", "w2")
	eventually(t, 5*time.Second, "主人全没了才回收", func() bool { return cnt("parts") == 0 })
}

func TestGCDistinguishesRecreatedOwnerByUID(t *testing.T) {
	e, _, _, add, _ := newGCEnv(t, true)
	old := add("widgets", mk("w", nil))
	add("parts", mk("child-of-old", nil, ownerRef(old, true)))
	e.Store.Delete("widgets", "default", "w")
	fresh := add("widgets", mk("w", nil)) // 同名重建，UID 不同
	add("parts", mk("child-of-new", nil, ownerRef(fresh, true)))

	eventually(t, 5*time.Second, "旧主人的孩子被回收", func() bool {
		_, err := e.Store.Get("parts", "default", "child-of-old")
		return api.IsNotFound(err)
	})
	never(t, 300*time.Millisecond, "新主人的孩子被误杀", func() bool {
		_, err := e.Store.Get("parts", "default", "child-of-new")
		return err != nil
	})
}

func TestGCTreatsTerminatingOwnerAsAlive(t *testing.T) {
	e, _, _, add, cnt := newGCEnv(t, true)
	o := mk("w", nil)
	o.Metadata.Finalizers = []string{"example.com/cleanup"}
	w := add("widgets", o)
	add("parts", mk("p", nil, ownerRef(w, true)))

	e.Store.Delete("widgets", "default", "w") // 只是打上 deletionTimestamp
	never(t, 300*time.Millisecond, "主人还没彻底消失就回收了孩子", func() bool { return cnt("parts") == 0 })

	cur, _ := e.Store.Get("widgets", "default", "w")
	cur.Metadata.Finalizers = nil
	if _, err := e.Store.Update("widgets", cur, ""); err != nil { // 控制器做完清理，移除 finalizer
		t.Fatal(err)
	}
	eventually(t, 5*time.Second, "主人彻底消失后回收", func() bool { return cnt("parts") == 0 })
}

func TestGCCascadesThroughChain(t *testing.T) {
	e, _, _, add, cnt := newGCEnv(t, true)
	w := add("widgets", mk("w", nil))
	p := add("parts", mk("p", nil, ownerRef(w, true)))
	add("cells", mk("c", nil, ownerRef(p, true)))
	eventually(t, 3*time.Second, "三层都在", func() bool { return cnt("cells") == 1 })
	e.Store.Delete("widgets", "default", "w")
	eventually(t, 5*time.Second, "逐层回收", func() bool { return cnt("parts") == 0 && cnt("cells") == 0 })
}

func TestGCStartupSweepsOrphans(t *testing.T) {
	e, m, _, add, cnt := newGCEnv(t, false) // 先不启动
	ghost := mk("ghost", nil)
	ghost.Kind, ghost.Metadata.UID = "Widget", "uid-of-a-widget-that-never-existed"
	live := add("widgets", mk("live", nil))
	live.Kind = "Widget"
	add("parts", mk("orphan", nil, ownerRef(ghost, true)))
	add("parts", mk("kept", nil, ownerRef(live, true)))
	start(t, m)
	eventually(t, 5*time.Second, "孤儿被清理", func() bool { return cnt("parts") == 1 })
	if _, err := e.Store.Get("parts", "default", "kept"); err != nil {
		t.Fatal("主人健在的不能删")
	}
}

// 判断"主人没了"之后、发出删除之前，同名依赖对象被删了又重建（新对象有健在的主人）：UID 前置条件必须挡住误删。
func TestGCDoesNotKillRecreatedDependent(t *testing.T) {
	e, _, gc, add, _ := newGCEnv(t, false)
	var once sync.Once
	gc.beforeDelete = func(old *api.Object) {
		once.Do(func() {
			e.Store.Delete("parts", "default", old.Metadata.Name)
			live := e.Store // 新对象的主人 w2 健在
			w2, _ := live.Get("widgets", "default", "w2")
			create(t, e, "parts", mk(old.Metadata.Name, map[string]string{"gen": "new"}, ownerRef(w2, true)))
		})
	}
	w1 := add("widgets", mk("w1", nil))
	add("widgets", mk("w2", nil))
	add("parts", mk("p", nil, ownerRef(w1, true)))
	e.Store.Delete("widgets", "default", "w1")
	// 现在才启动：启动扫描会发现 p 的主人 w1 已不存在 → 触发 beforeDelete。
	m := gc.m
	start(t, m)
	eventually(t, 5*time.Second, "hook 被触发（对象已被替换）", func() bool {
		p, err := e.Store.Get("parts", "default", "p")
		return err == nil && p.Metadata.Labels["gen"] == "new"
	})
	never(t, 400*time.Millisecond, "新对象被误杀", func() bool {
		_, err := e.Store.Get("parts", "default", "p")
		return err != nil
	})
}

// 缓存里什么都没有（informer 根本没运行），主人在服务端却存在：必须实时确认，不能直接下结论。
func TestGCOwnersGoneVerifiesLive(t *testing.T) {
	e, _, gc, add, _ := newGCEnv(t, false)
	ctx := context.Background()
	w := add("widgets", mk("w", nil))
	w.Kind = "Widget"
	dep := mk("dep", nil, ownerRef(w, true))

	gone, err := gc.ownersGone(ctx, dep)
	if err != nil || gone {
		t.Fatalf("缓存为空但主人在服务端存在: gone=%v err=%v", gone, err)
	}
	if gc.LiveGets() != 1 {
		t.Fatalf("应当发起一次实时确认: %d", gc.LiveGets())
	}
	wrongUID := ownerRef(w, true)
	wrongUID.UID = "different"
	if gone, _ := gc.ownersGone(ctx, mk("d2", nil, wrongUID)); !gone {
		t.Fatal("同名但 UID 不同应视为主人已不存在")
	}
	unknown := ownerRef(w, true)
	unknown.Kind = "Mystery"
	if gone, _ := gc.ownersGone(ctx, mk("d3", nil, unknown)); gone {
		t.Fatal("不认识的类型应保守地视为存活")
	}
	e.Store.Delete("widgets", "default", "w")
	if gone, err := gc.ownersGone(ctx, dep); err != nil || !gone {
		t.Fatalf("主人删除后应为 gone: %v %v", gone, err)
	}
}
```

**第 9 步：运行。** `-race` 下全部通过；再重复多遍，确认这些有时序成分的测试不是碰巧通过。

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
ok  	example.com/miniosb/kube/apiserver	1.247s
ok  	example.com/miniosb/kube/client	1.036s
ok  	example.com/miniosb/kube/controller	4.783s
ok  	example.com/miniosb/kube/informer	2.120s
ok  	example.com/miniosb/kube/workqueue	1.133s
ok  	example.com/miniosb/internal/dnsmsg	1.016s
?   	example.com/miniosb/internal/fakedns	[no test files]
ok  	example.com/miniosb/internal/httpx	1.017s
?   	example.com/miniosb/internal/kubetest	[no test files]
?   	example.com/miniosb/internal/netutil	[no test files]
?   	example.com/miniosb/internal/nstest	[no test files]
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 缓存没同步就启动 worker | 第一次 reconcile 读到空缓存，以为一个 Pod 都没有，于是重复创建；必须等 `HasSynced` |
| 创建子资源后立刻再 reconcile，缓存还看不到它们 | 再创建一批；用 expectations 记录“我期望看到 N 个创建事件”，达到前不再创建 |
| 每个控制器各开一条 watch | apiserver 被打爆；同一种资源共享一个 informer |
| 子对象没有 ownerReference | 父对象删除后子对象成为孤儿；设置 owner 后由 GC 级联删除 |
| 一个坏对象 panic 搞崩整个控制器 | reconcile 要 recover，把 panic 当作错误退避重试 |

## 思考题

1. （原理）Expectations 解决的到底是什么问题？
2. （变形）`Owns(&Pod{})` 做了什么？
3. （场景）控制器重启后会不会把已有 Pod 全部重建？

## 艾宾浩斯复习区

**次日**：不看代码，说出运行时替你做的五件事，以及 expectations 的触发场景。
**第 4 天**：手写一个 expectations：`ExpectCreations(key, n)`、`CreationObserved(key)`、`Satisfied(key)`。

- 答案要点（先自己做，再看答案）
    1. informer 缓存相对 apiserver 是滞后的。刚创建的对象在缓存里还不可见时，下一次 reconcile 会误判“还差 N 个”并重复创建。Expectations 让控制器等到“看见自己创建的对象”之后再做下一次决策。
    2. 监听 Pod 事件，通过 ownerReference 找到主人（如 BatchSandbox），把主人的 key 入队，使“子对象变化”触发“父对象调谐”。
    3. 不会：重启后先 list 同步缓存，reconcile 读到的是已有 Pod，对比期望后无需动作——这正是水平触发 + 幂等的好处。

> ⚠️
>
> **需核对**：教学版运行时，没有 leader election、metrics、webhook 等；与 controller-runtime 的 API 形状相近但不兼容。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.12 client、Informer 与限速工作队列：控制器的"眼睛"和"待办清单"](O.12-client%E3%80%81Informer-%E4%B8%8E%E9%99%90%E9%80%9F%E5%B7%A5%E4%BD%9C%E9%98%9F%E5%88%97%EF%BC%9A%E6%8E%A7%E5%88%B6%E5%99%A8%E7%9A%84%E7%9C%BC%E7%9D%9B%E5%92%8C%E5%BE%85%E5%8A%9E%E6%B8%85%E5%8D%95.md)　｜　下一篇：[O.14 Pod 模型、优雅删除与调度器](O.14-Pod-%E6%A8%A1%E5%9E%8B%E3%80%81%E4%BC%98%E9%9B%85%E5%88%A0%E9%99%A4%E4%B8%8E%E8%B0%83%E5%BA%A6%E5%99%A8.md)
