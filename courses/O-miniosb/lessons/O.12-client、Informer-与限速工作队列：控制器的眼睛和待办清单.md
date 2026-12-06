# O.12 client、Informer 与限速工作队列：控制器的"眼睛"和"待办清单"

> 必修 ｜ 建议 150 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 150 分钟｜前置：O.11｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

控制器的“眼睛”和“待办清单”：带类型化错误的 REST+watch **Client**；**Informer**（Reflector + 本地缓存 + 事件分发，读 99% 走缓存，断线自动重连、必要时 relist）；**限速工作队列**（去重、同一 key 不并发处理、失败指数退避）。核心观念：控制器是**水平触发**的——事件只负责把 key 入队，reconcile 读缓存里的最新状态与期望对比。

## 为什么要有这一课（和你的工作的联系）

理解 Informer + WorkQueue，就理解了所有 Kubernetes 控制器（包括 Operator）的工作方式，也能解释“为什么不要在 reconcile 里依赖事件内容”“为什么要幂等”。你做平台开发时写的第一个 Operator 就建立在这一课之上。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `12-o12`。
上一课造好了服务端。控制器是服务端的**客户端**，但它不是"每隔几秒 `GET` 一遍"的轮询脚本。一个生产级控制器靠三样东西工作，这三样东西合起来就是 `client-go` 的核心：

| 组件 | 解决的问题 | 本课对应 |
| --- | --- | --- |
| **Client** | 带类型化错误的 REST + watch 客户端 | `kube/client` |
| **Informer** = Reflector + 本地缓存 + 事件分发 | 控制器读对象 **99% 走本地缓存**，不打 apiserver；断线自动重连，必要时 relist | `kube/informer` |
| **WorkQueue** | 把"事件"变成"需要调谐的 key"：去重、同一个 key 不会被并发处理、失败指数退避 | `kube/workqueue` |

先把整个数据流记在脑子里，后面三课都在它上面搭：

```
apiserver ──list+watch──▶ Reflector ──▶ 本地缓存(Indexer) ──▶ Lister.Get/List（控制器读这里）
                                    └──▶ 事件 OnAdd/OnUpdate/OnDelete ──▶ handler 只做一件事：queue.Add(key)
                                                                                        │
                                       worker: key = queue.Get() ◀──────────────────────┘
                                               reconcile(key)：从缓存读最新状态，对比期望，做出动作
                                               成功 → Forget；失败 → AddRateLimited（退避重试）；最后 Done
```

**最重要的设计观念：控制器是"水平触发"（level-triggered）的，不是"边缘触发"。** 队列里存的是**对象的 key**，而不是事件。你收到 10 个"对象 X 变了"的事件，队列里只有 1 个 `X`；worker 处理时不看事件内容，而是去缓存里读 X 的**当前**状态，计算"现在应该做什么"。事件丢了、重复了、乱序了都没关系，只要最终会再调谐一次。这就是 Kubernetes 控制器能稳定的根本原因，也是为什么 `reconcile` 必须是**幂等**的。

**第 1 步：补两处小东西。**

(a) `Object` 的 spec/status 是原始 JSON，控制器需要在类型化的 Go 结构体和它们之间互转。`SetSpec` / `DecodeSpec` / `SetStatus` / `DecodeStatus` 四个方法搞定。`DecodeSpec` 遇到空 spec 时**不报错**，保持 `v` 的零值——新建的对象可能还没有 spec。

(b) informer 要监听**所有命名空间**，所以服务端要加一条 `GET /api/{res}` 路由（上一课只有带命名空间的路径）。Go 1.22 的 `ServeMux` 会判断模式的"特异性"来决定谁匹配，`/api/{res}` 与 `/api/namespaces/{ns}/{res}` 段数不同，不冲突。

**新建 `kube/api/codec.go`**

```go
package api

import (
	"encoding/json"
	"fmt"
)

// SetSpec 把 Go 值编码成 spec。
func (o *Object) SetSpec(v any) error {
	b, err := json.Marshal(v)
	if err != nil {
		return fmt.Errorf("encode spec: %w", err)
	}
	o.Spec = b
	return nil
}

// DecodeSpec 把 spec 解码进 v。spec 为空时什么都不做（v 保持零值）。
func (o *Object) DecodeSpec(v any) error {
	if len(o.Spec) == 0 {
		return nil
	}
	if err := json.Unmarshal(o.Spec, v); err != nil {
		return fmt.Errorf("decode spec of %s/%s: %w", o.Metadata.Namespace, o.Metadata.Name, err)
	}
	return nil
}

// SetStatus 把 Go 值编码成 status。
func (o *Object) SetStatus(v any) error {
	b, err := json.Marshal(v)
	if err != nil {
		return fmt.Errorf("encode status: %w", err)
	}
	o.Status = b
	return nil
}

// DecodeStatus 把 status 解码进 v。status 为空时什么都不做。
func (o *Object) DecodeStatus(v any) error {
	if len(o.Status) == 0 {
		return nil
	}
	if err := json.Unmarshal(o.Status, v); err != nil {
		return fmt.Errorf("decode status of %s/%s: %w", o.Metadata.Namespace, o.Metadata.Name, err)
	}
	return nil
}
```

**修改 `kube/apiserver/server.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	mux.HandleFunc("POST "+base, srv.create)
	mux.HandleFunc("GET "+base, srv.list)
```

新：

```go
	mux.HandleFunc("POST "+base, srv.create)
	mux.HandleFunc("GET "+base, srv.list)
	mux.HandleFunc("GET /api/{res}", srv.list) // 跨命名空间的 list/watch：PathValue("ns") 为空
```

**第 2 步：客户端。** 三个要点：

1. **错误还原成 `*api.StatusError`。** 服务端把错误序列化成 JSON，客户端要还原成同一个类型，这样调用方可以写 `api.IsConflict(err)`，**不用解析字符串**。拿不到合法 JSON（比如中间的代理返回了纯文本 502）时，按状态码合成一个。
2. **watch 返回一个流对象**，`Next()` 读一行解码一个事件，`io.EOF` 表示服务端正常结束。取消 `ctx` 会关闭连接，`Next()` 立刻返回错误。
3. **不要给 watch 用的 `http.Client` 设 `Timeout`**——`Client.Timeout` 包含读取响应体的时间，会把长连接在超时时掐断。需要超时的地方用 `ctx`。

`Patch` 接受原始字节，调用方自己决定补丁内容（合并补丁就是 JSON 文档）。

**新建 `kube/client/client.go`**

```go
// Package client 是迷你 apiserver 的 Go 客户端。
package client

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"net/url"
	"strings"

	"example.com/miniosb/kube/api"
)

// Client 连接一个 apiserver。
type Client struct {
	base string
	hc   *http.Client
}

// New 创建客户端。hc 为 nil 时使用没有整体超时的默认客户端（watch 是长连接，不能有 Client.Timeout）。
func New(base string, hc *http.Client) *Client {
	if hc == nil {
		hc = &http.Client{}
	}
	return &Client{base: strings.TrimRight(base, "/"), hc: hc}
}

// Resource 返回某种资源（复数名，如 "pods"）的客户端。
func (c *Client) Resource(plural string) *Resource { return &Resource{c: c, plural: plural} }

// Resource 是对一种资源的操作集合。
type Resource struct {
	c      *Client
	plural string
}

func (r *Resource) path(ns, name, sub string) string {
	var b strings.Builder
	if ns == "" {
		b.WriteString("/api/" + r.plural)
	} else {
		b.WriteString("/api/namespaces/" + url.PathEscape(ns) + "/" + r.plural)
	}
	if name != "" {
		b.WriteString("/" + url.PathEscape(name))
	}
	if sub != "" {
		b.WriteString("/" + sub)
	}
	return b.String()
}

func (r *Resource) newRequest(ctx context.Context, method, path string, q url.Values, body []byte) (*http.Request, error) {
	u := r.c.base + path
	if len(q) > 0 {
		u += "?" + q.Encode()
	}
	var rd io.Reader
	if body != nil {
		rd = bytes.NewReader(body)
	}
	req, err := http.NewRequestWithContext(ctx, method, u, rd)
	if err != nil {
		return nil, err
	}
	if body != nil {
		req.Header.Set("Content-Type", "application/json")
	}
	return req, nil
}

// decodeError 把非 2xx 响应还原成 *api.StatusError。
func decodeError(resp *http.Response) error {
	b, _ := io.ReadAll(io.LimitReader(resp.Body, 1<<20))
	var se api.StatusError
	if json.Unmarshal(b, &se) == nil && se.Reason != "" {
		return &se
	}
	reason := map[int]string{400: api.ReasonBadRequest, 404: api.ReasonNotFound, 409: api.ReasonConflict, 410: api.ReasonGone, 422: api.ReasonInvalid}[resp.StatusCode]
	if reason == "" {
		reason = "Unknown"
	}
	msg := strings.TrimSpace(string(b))
	if len(msg) > 200 {
		msg = msg[:200] + "…"
	}
	return &api.StatusError{Kind: "Status", Status: "Failure", Code: resp.StatusCode, Reason: reason, Message: msg}
}

func (r *Resource) do(ctx context.Context, method, path string, q url.Values, body []byte, out any) error {
	req, err := r.newRequest(ctx, method, path, q, body)
	if err != nil {
		return err
	}
	resp, err := r.c.hc.Do(req)
	if err != nil {
		return err
	}
	defer resp.Body.Close()
	if resp.StatusCode >= 300 {
		return decodeError(resp)
	}
	if out == nil {
		io.Copy(io.Discard, resp.Body)
		return nil
	}
	return json.NewDecoder(resp.Body).Decode(out)
}

func marshal(o *api.Object) ([]byte, error) { return json.Marshal(o) }

// Create 创建对象（命名空间取自 o）。
func (r *Resource) Create(ctx context.Context, o *api.Object) (*api.Object, error) {
	b, err := marshal(o)
	if err != nil {
		return nil, err
	}
	var out api.Object
	if err := r.do(ctx, http.MethodPost, r.path(o.Metadata.Namespace, "", ""), nil, b, &out); err != nil {
		return nil, err
	}
	return &out, nil
}

// Get 读取对象。
func (r *Resource) Get(ctx context.Context, ns, name string) (*api.Object, error) {
	var out api.Object
	if err := r.do(ctx, http.MethodGet, r.path(ns, name, ""), nil, nil, &out); err != nil {
		return nil, err
	}
	return &out, nil
}

// List 列出对象。ns 为空表示所有命名空间；selector 是标签选择器字符串。
func (r *Resource) List(ctx context.Context, ns, selector string) (*api.List, error) {
	q := url.Values{}
	if selector != "" {
		q.Set("labelSelector", selector)
	}
	var out api.List
	if err := r.do(ctx, http.MethodGet, r.path(ns, "", ""), q, nil, &out); err != nil {
		return nil, err
	}
	return &out, nil
}

// Update 更新 spec 与元数据（必须带 resourceVersion）。
func (r *Resource) Update(ctx context.Context, o *api.Object) (*api.Object, error) {
	return r.put(ctx, o, "")
}

// UpdateStatus 只更新 status。
func (r *Resource) UpdateStatus(ctx context.Context, o *api.Object) (*api.Object, error) {
	return r.put(ctx, o, "status")
}

func (r *Resource) put(ctx context.Context, o *api.Object, sub string) (*api.Object, error) {
	b, err := marshal(o)
	if err != nil {
		return nil, err
	}
	var out api.Object
	if err := r.do(ctx, http.MethodPut, r.path(o.Metadata.Namespace, o.Metadata.Name, sub), nil, b, &out); err != nil {
		return nil, err
	}
	return &out, nil
}

// Patch 发送 JSON merge patch。sub 为 "" 或 "status"。
func (r *Resource) Patch(ctx context.Context, ns, name, sub string, patch []byte) (*api.Object, error) {
	var out api.Object
	if err := r.do(ctx, http.MethodPatch, r.path(ns, name, sub), nil, patch, &out); err != nil {
		return nil, err
	}
	return &out, nil
}

// Delete 删除对象。
func (r *Resource) Delete(ctx context.Context, ns, name string) error {
	return r.do(ctx, http.MethodDelete, r.path(ns, name, ""), nil, nil, nil)
}

// EventType 与服务端的取值一致（线上格式）。
type EventType string

const (
	Added    EventType = "ADDED"
	Modified EventType = "MODIFIED"
	Deleted  EventType = "DELETED"
)

// Event 是一条 watch 事件。
type Event struct {
	Type   EventType   `json:"type"`
	Object *api.Object `json:"object"`
}

// WatchStream 是一个进行中的 watch。
type WatchStream struct {
	body io.ReadCloser
	dec  *json.Decoder
}

// Next 阻塞直到下一条事件。服务端正常结束时返回 io.EOF。
func (w *WatchStream) Next() (Event, error) {
	var ev Event
	if err := w.dec.Decode(&ev); err != nil {
		return Event{}, err
	}
	if ev.Object == nil {
		return Event{}, fmt.Errorf("watch event %q without object", ev.Type)
	}
	return ev, nil
}

// Close 关闭连接。
func (w *WatchStream) Close() error { return w.body.Close() }

// Watch 从 resourceVersion 之后开始订阅。rv 太旧时返回 Gone 错误（api.IsGone）。
func (r *Resource) Watch(ctx context.Context, ns, selector, rv string) (*WatchStream, error) {
	q := url.Values{"watch": {"true"}}
	if selector != "" {
		q.Set("labelSelector", selector)
	}
	if rv != "" {
		q.Set("resourceVersion", rv)
	}
	req, err := r.newRequest(ctx, http.MethodGet, r.path(ns, "", ""), q, nil)
	if err != nil {
		return nil, err
	}
	resp, err := r.c.hc.Do(req)
	if err != nil {
		return nil, err
	}
	if resp.StatusCode != http.StatusOK {
		defer resp.Body.Close()
		return nil, decodeError(resp)
	}
	return &WatchStream{body: resp.Body, dec: json.NewDecoder(resp.Body)}, nil
}
```

**新建 `kube/client/client_test.go`**

```go
package client_test

import (
	"context"
	"encoding/json"
	"errors"
	"io"
	"net/http"
	"net/http/httptest"
	"testing"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/apiserver"
	"example.com/miniosb/kube/client"
)

func setup(t *testing.T) (*client.Resource, *apiserver.Store) {
	t.Helper()
	s := apiserver.NewStore(apiserver.Options{})
	s.Register(apiserver.Resource{Plural: "things", Kind: "Thing", APIVersion: "v1"})
	ts := httptest.NewServer(apiserver.NewServer(s).Handler())
	t.Cleanup(ts.Close)
	return client.New(ts.URL, nil).Resource("things"), s
}

func obj(ns, name string) *api.Object {
	return &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: ns}}
}

func TestCRUDAndTypedErrors(t *testing.T) {
	r, _ := setup(t)
	ctx := context.Background()

	o := obj("default", "a")
	type spec struct{ N int }
	if err := o.SetSpec(spec{N: 1}); err != nil {
		t.Fatal(err)
	}
	created, err := r.Create(ctx, o)
	if err != nil || created.Metadata.UID == "" {
		t.Fatal(err)
	}
	if _, err := r.Create(ctx, o); !api.IsAlreadyExists(err) {
		t.Fatalf("重复创建: %v", err)
	}
	if _, err := r.Get(ctx, "default", "nope"); !api.IsNotFound(err) {
		t.Fatalf("%v", err)
	}
	got, _ := r.Get(ctx, "default", "a")
	var sp spec
	if err := got.DecodeSpec(&sp); err != nil || sp.N != 1 {
		t.Fatalf("%v %+v", err, sp)
	}
	var empty spec
	if err := obj("d", "x").DecodeSpec(&empty); err != nil {
		t.Fatalf("空 spec 不应报错: %v", err)
	}

	// 乐观并发：两个副本，后更新的得到 Conflict，并且错误是类型化的。
	c1, c2 := got.DeepCopy(), got.DeepCopy()
	c1.SetSpec(spec{N: 2})
	c2.SetSpec(spec{N: 3})
	if _, err := r.Update(ctx, c1); err != nil {
		t.Fatal(err)
	}
	_, err = r.Update(ctx, c2)
	var se *api.StatusError
	if !api.IsConflict(err) || !errors.As(err, &se) || se.Code != 409 {
		t.Fatalf("应是 409 Conflict: %v", err)
	}

	cur, _ := r.Get(ctx, "default", "a")
	cur.SetStatus(map[string]string{"phase": "Ready"})
	if out, err := r.UpdateStatus(ctx, cur); err != nil || string(out.Status) != `{"phase":"Ready"}` {
		t.Fatalf("%v", err)
	}
	if out, err := r.Patch(ctx, "default", "a", "", []byte(`{"metadata":{"labels":{"k":"v"}}}`)); err != nil || out.Metadata.Labels["k"] != "v" {
		t.Fatalf("%v", err)
	}
	if err := r.Delete(ctx, "default", "a"); err != nil {
		t.Fatal(err)
	}
	if err := r.Delete(ctx, "default", "a"); !api.IsNotFound(err) {
		t.Fatalf("%v", err)
	}
}

func TestListAcrossNamespaces(t *testing.T) {
	r, _ := setup(t)
	ctx := context.Background()
	for _, ns := range []string{"a", "b"} {
		o := obj(ns, "x")
		o.Metadata.Labels = map[string]string{"app": ns}
		if _, err := r.Create(ctx, o); err != nil {
			t.Fatal(err)
		}
	}
	all, err := r.List(ctx, "", "")
	if err != nil || len(all.Items) != 2 {
		t.Fatalf("%v %d", err, len(all.Items))
	}
	one, _ := r.List(ctx, "", "app=b")
	if len(one.Items) != 1 || one.Items[0].Metadata.Namespace != "b" {
		t.Fatal("标签选择器应生效")
	}
}

func TestWatchStream(t *testing.T) {
	r, _ := setup(t)
	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()
	l, _ := r.List(ctx, "", "")
	ws, err := r.Watch(ctx, "", "", l.Metadata.ResourceVersion)
	if err != nil {
		t.Fatal(err)
	}
	defer ws.Close()
	r.Create(ctx, obj("default", "w1"))
	ev, err := ws.Next()
	if err != nil || ev.Type != client.Added || ev.Object.Metadata.Name != "w1" {
		t.Fatalf("%+v %v", ev, err)
	}
	cancel() // 取消 ctx 应让阻塞中的 Next 返回
	done := make(chan error, 1)
	go func() { _, err := ws.Next(); done <- err }()
	select {
	case err := <-done:
		if err == nil {
			t.Fatal("取消后 Next 应返回错误")
		}
	case <-time.After(2 * time.Second):
		t.Fatal("Next 没有因取消而返回")
	}
}

func TestWatchGoneIsTyped(t *testing.T) {
	s := apiserver.NewStore(apiserver.Options{HistorySize: 2})
	s.Register(apiserver.Resource{Plural: "things", Kind: "Thing", APIVersion: "v1"})
	ts := httptest.NewServer(apiserver.NewServer(s).Handler())
	defer ts.Close()
	r := client.New(ts.URL, nil).Resource("things")
	for _, n := range []string{"a", "b", "c", "d", "e"} {
		r.Create(context.Background(), obj("default", n))
	}
	if _, err := r.Watch(context.Background(), "", "", "1"); !api.IsGone(err) {
		t.Fatalf("应是 Gone: %v", err)
	}
}

// 中间件返回非 JSON 的错误（比如反向代理的 502）时，客户端也要给出合理的 StatusError。
func TestNonJSONErrorBody(t *testing.T) {
	ts := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.WriteHeader(502)
		io.WriteString(w, "<html>Bad Gateway</html>")
	}))
	defer ts.Close()
	_, err := client.New(ts.URL, nil).Resource("things").Get(context.Background(), "d", "x")
	var se *api.StatusError
	if !errors.As(err, &se) || se.Code != 502 || se.Message == "" {
		t.Fatalf("%v", err)
	}
	_ = json.Marshal
}
```

**第 3 步：工作队列。** 先写队列，因为它的语义最精细、最容易写错。

队列里的元素是 **key**（泛型 `T comparable`，实际用 `"namespace/name"` 字符串）。它维护三个集合，保证三条性质：

- `queue`：等待被取走的 key，FIFO 顺序。
- `dirty`：**需要被处理**的 key 集合（包括排队中的和处理中又被 Add 了的）。
- `processing`：**正在被某个 worker 处理**的 key。

| 性质 | 怎么保证 |
| --- | --- |
| **去重**：同一个 key 被 Add 10 次，只处理一次 | `Add` 发现已在 `dirty` 就直接返回 |
| **同一个 key 绝不会被两个 worker 并发处理** | `Add` 发现 key 在 `processing` 中，只标记 `dirty`，**不入队**；`Done` 时如果它是脏的，才重新入队 |
| **不丢更新**：处理期间又变化了，处理完必须再来一次 | 同上，`Done` 里的重新入队 |

这三条合在一起，让 `reconcile(key)` 可以写成"单线程"的样子：不用给同一个对象加锁，也不用担心错过变化。

**延迟与限速**：`AddAfter(key, d)` 在 d 之后入队；多次 `AddAfter` 同一个 key 保留**最早**的那个。`AddRateLimited` 用限速器算出延迟——默认限速器是两个的最大值：

- **按 key 的指数退避**：第 n 次失败等 `base·2ⁿ`（5ms、10ms、20ms……上限 1000s）。一个坏对象不会把 apiserver 打爆。
- **全局令牌桶**：整个队列每秒最多放行 10 次重试（突发 100）。一万个对象同时出错时，不会同时重试。

成功处理后必须调 `Forget(key)` 清零退避，否则这个 key 下次失败还是从很长的延迟开始。

为了测试延迟逻辑不依赖真实时间，队列依赖一个很小的 `Clock` 接口，我们再写一个 `FakeClock`：时间只在测试调用 `Advance` 时前进。

**新建 `kube/workqueue/clock.go`**

```go
// Package workqueue 提供控制器使用的去重、限速工作队列。
package workqueue

import (
	"sort"
	"sync"
	"time"
)

// Clock 是队列依赖的时间源。
type Clock interface {
	Now() time.Time
	// AfterFunc 在 d 之后调用 f；返回的 stop 在 f 还没被触发时取消它并返回 true。
	AfterFunc(d time.Duration, f func()) (stop func() bool)
}

type realClock struct{}

func (realClock) Now() time.Time { return time.Now() }
func (realClock) AfterFunc(d time.Duration, f func()) func() bool {
	t := time.AfterFunc(d, f)
	return t.Stop
}

// RealClock 返回使用系统时间的 Clock。
func RealClock() Clock { return realClock{} }

type fakeTimer struct {
	at      time.Time
	f       func()
	stopped bool
	fired   bool
}

// FakeClock 是测试用的时钟：时间只会在 Advance 时前进。
type FakeClock struct {
	mu     sync.Mutex
	now    time.Time
	timers []*fakeTimer
}

// NewFakeClock 创建从 start 开始的假时钟。
func NewFakeClock(start time.Time) *FakeClock { return &FakeClock{now: start} }

func (c *FakeClock) Now() time.Time {
	c.mu.Lock()
	defer c.mu.Unlock()
	return c.now
}

func (c *FakeClock) AfterFunc(d time.Duration, f func()) func() bool {
	c.mu.Lock()
	defer c.mu.Unlock()
	t := &fakeTimer{at: c.now.Add(d), f: f}
	c.timers = append(c.timers, t)
	return func() bool {
		c.mu.Lock()
		defer c.mu.Unlock()
		if t.fired || t.stopped {
			return false
		}
		t.stopped = true
		return true
	}
}

// Advance 把时间推进 d，按到期先后顺序触发所有到期的定时器（回调在锁外同步执行）。
func (c *FakeClock) Advance(d time.Duration) {
	c.mu.Lock()
	target := c.now.Add(d)
	c.mu.Unlock()
	for {
		c.mu.Lock()
		sort.SliceStable(c.timers, func(i, j int) bool { return c.timers[i].at.Before(c.timers[j].at) })
		var next *fakeTimer
		for len(c.timers) > 0 {
			t := c.timers[0]
			if t.stopped {
				c.timers = c.timers[1:]
				continue
			}
			if !t.at.After(target) {
				next = t
				c.timers = c.timers[1:]
			}
			break
		}
		if next == nil {
			c.now = target
			c.mu.Unlock()
			return
		}
		next.fired = true
		if next.at.After(c.now) {
			c.now = next.at
		}
		c.mu.Unlock()
		next.f()
	}
}

// Pending 返回尚未触发也未取消的定时器数量。
func (c *FakeClock) Pending() int {
	c.mu.Lock()
	defer c.mu.Unlock()
	n := 0
	for _, t := range c.timers {
		if !t.stopped && !t.fired {
			n++
		}
	}
	return n
}
```

**新建 `kube/workqueue/ratelimit.go`**

```go
package workqueue

import (
	"math"
	"sync"
	"time"
)

// RateLimiter 决定一个 key 失败后应该等多久再重试。
type RateLimiter[T comparable] interface {
	When(item T) time.Duration // 返回延迟，并记录一次失败
	Forget(item T)             // 成功后清零
	NumRequeues(item T) int
}

// ExponentialLimiter 按 key 做指数退避：第 n 次（从 0 起）失败等 Base·2ⁿ，不超过 Max。
type ExponentialLimiter[T comparable] struct {
	Base, Max time.Duration
	mu        sync.Mutex
	failures  map[T]int
}

func (l *ExponentialLimiter[T]) When(item T) time.Duration {
	l.mu.Lock()
	defer l.mu.Unlock()
	if l.failures == nil {
		l.failures = map[T]int{}
	}
	n := l.failures[item]
	l.failures[item] = n + 1
	d := float64(l.Base) * math.Pow(2, float64(n)) // 用浮点数算，避免整数移位溢出
	if d > float64(l.Max) {
		return l.Max
	}
	return time.Duration(d)
}

func (l *ExponentialLimiter[T]) Forget(item T) {
	l.mu.Lock()
	defer l.mu.Unlock()
	delete(l.failures, item)
}

func (l *ExponentialLimiter[T]) NumRequeues(item T) int {
	l.mu.Lock()
	defer l.mu.Unlock()
	return l.failures[item]
}

// BucketLimiter 是整个队列共享的令牌桶：每秒补充 Rate 个令牌，最多存 Burst 个。
// 令牌不够时"预约"未来的令牌（令牌数可以为负），返回需要等的时间。
type BucketLimiter[T comparable] struct {
	Rate  float64
	Burst int
	Clock Clock

	mu     sync.Mutex
	tokens float64
	last   time.Time
	init   bool
}

func (l *BucketLimiter[T]) When(T) time.Duration {
	l.mu.Lock()
	defer l.mu.Unlock()
	clk := l.Clock
	if clk == nil {
		clk = RealClock()
	}
	now := clk.Now()
	if !l.init {
		l.init, l.tokens, l.last = true, float64(l.Burst), now
	}
	l.tokens = math.Min(float64(l.Burst), l.tokens+now.Sub(l.last).Seconds()*l.Rate)
	l.last = now
	l.tokens--
	if l.tokens >= 0 {
		return 0
	}
	return time.Duration(-l.tokens / l.Rate * float64(time.Second))
}

func (l *BucketLimiter[T]) Forget(T)          {}
func (l *BucketLimiter[T]) NumRequeues(T) int { return 0 }

type maxOf[T comparable] []RateLimiter[T]

// MaxOf 组合多个限速器，取最长的延迟。
func MaxOfT comparable RateLimiter[T] { return maxOfT }

func (m maxOf[T]) When(item T) time.Duration {
	var d time.Duration
	for _, l := range m {
		if x := l.When(item); x > d {
			d = x
		}
	}
	return d
}

func (m maxOf[T]) Forget(item T) {
	for _, l := range m {
		l.Forget(item)
	}
}

func (m maxOf[T]) NumRequeues(item T) int {
	n := 0
	for _, l := range m {
		if x := l.NumRequeues(item); x > n {
			n = x
		}
	}
	return n
}

// DefaultLimiter 与 client-go 的默认值一致：5ms 起步、上限 1000s 的指数退避，再叠加 10qps/突发 100 的全局令牌桶。
func DefaultLimiterT comparable RateLimiter[T] {
	return MaxOfT
}
```

**新建 `kube/workqueue/queue.go`**

```go
package workqueue

import (
	"sync"
	"time"
)

// Options 是队列的可选参数。
type Options[T comparable] struct {
	Clock   Clock          // 默认真实时钟
	Limiter RateLimiter[T] // 默认 DefaultLimiter
}

type waiter struct {
	at   time.Time
	stop func() bool
}

// Queue 是去重、限速的工作队列。零值不可用，请用 New。
type Queue[T comparable] struct {
	mu         sync.Mutex
	cond       *sync.Cond
	queue      []T
	dirty      map[T]struct{} // 需要处理的 key（含排队中的，以及处理中又被 Add 的）
	processing map[T]struct{} // 正在被 worker 处理的 key
	waiting    map[T]*waiter  // AddAfter 排的延迟
	down       bool
	clock      Clock
	limiter    RateLimiter[T]
}

// New 创建队列。
func NewT comparable *Queue[T] {
	if opt.Clock == nil {
		opt.Clock = RealClock()
	}
	if opt.Limiter == nil {
		opt.Limiter = DefaultLimiterT
	}
	q := &Queue[T]{
		dirty:      map[T]struct{}{},
		processing: map[T]struct{}{},
		waiting:    map[T]*waiter{},
		clock:      opt.Clock,
		limiter:    opt.Limiter,
	}
	q.cond = sync.NewCond(&q.mu)
	return q
}

// Add 把 item 标记为需要处理。已经在等待中的会被去重；正在处理中的会在处理完后再来一次。
func (q *Queue[T]) Add(item T) {
	q.mu.Lock()
	defer q.mu.Unlock()
	q.addLocked(item)
}

func (q *Queue[T]) addLocked(item T) {
	if q.down {
		return
	}
	if _, ok := q.dirty[item]; ok {
		return
	}
	q.dirty[item] = struct{}{}
	if _, busy := q.processing[item]; busy { // 正在处理：只标脏，等 Done 时再入队
		return
	}
	q.queue = append(q.queue, item)
	q.cond.Signal()
}

// Get 阻塞直到有 item 可处理；队列已关闭且排空时 shutdown 为 true。处理完必须调用 Done。
func (q *Queue[T]) Get() (item T, shutdown bool) {
	q.mu.Lock()
	defer q.mu.Unlock()
	for len(q.queue) == 0 && !q.down {
		q.cond.Wait()
	}
	if len(q.queue) == 0 {
		return item, true
	}
	item = q.queue[0]
	var zero T
	q.queue[0] = zero // 不要让底层数组继续引用已取走的元素
	q.queue = q.queue[1:]
	q.processing[item] = struct{}{}
	delete(q.dirty, item)
	return item, false
}

// Done 表示 item 处理完毕。如果处理期间它又被 Add 过，现在重新入队。
func (q *Queue[T]) Done(item T) {
	q.mu.Lock()
	defer q.mu.Unlock()
	delete(q.processing, item)
	if _, ok := q.dirty[item]; ok {
		q.queue = append(q.queue, item) // requeue-on-done
		q.cond.Signal()
	}
}

// Len 返回排队中的 key 数量（不含处理中的）。
func (q *Queue[T]) Len() int {
	q.mu.Lock()
	defer q.mu.Unlock()
	return len(q.queue)
}

// ShutDown 关闭队列：之后的 Add 被忽略，已排队的继续被 Get 取走，取完后 Get 返回 shutdown=true。
func (q *Queue[T]) ShutDown() {
	q.mu.Lock()
	defer q.mu.Unlock()
	q.down = true
	for _, w := range q.waiting {
		w.stop()
	}
	q.waiting = map[T]*waiter{}
	q.cond.Broadcast()
}

// AddAfter 在 d 之后 Add。对同一个 item 多次调用，保留最早的那个。
func (q *Queue[T]) AddAfter(item T, d time.Duration) {
	if d <= 0 {
		q.Add(item)
		return
	}
	q.mu.Lock()
	defer q.mu.Unlock()
	if q.down {
		return
	}
	at := q.clock.Now().Add(d)
	if w, ok := q.waiting[item]; ok {
		if !at.Before(w.at) {
			return // 已经有更早（或同时）的计划
		}
		w.stop()
	}
	w := &waiter{at: at}
	w.stop = q.clock.AfterFunc(d, func() {
		q.mu.Lock()
		defer q.mu.Unlock()
		if q.waiting[item] != w { // 已被更早的计划取代，或队列已关闭
			return
		}
		delete(q.waiting, item)
		q.addLocked(item)
	})
	q.waiting[item] = w
}

// AddRateLimited 按限速器给出的延迟重新入队。
func (q *Queue[T]) AddRateLimited(item T) { q.AddAfter(item, q.limiter.When(item)) }

// Forget 清零 item 的失败计数（成功处理后调用）。
func (q *Queue[T]) Forget(item T) { q.limiter.Forget(item) }

// NumRequeues 返回 item 已经被限速重试了几次。
func (q *Queue[T]) NumRequeues(item T) int { return q.limiter.NumRequeues(item) }

// Waiting 返回还在等待延迟到期的 key 数量。
func (q *Queue[T]) Waiting() int {
	q.mu.Lock()
	defer q.mu.Unlock()
	return len(q.waiting)
}
```

**第 4 步：队列的测试。** 重点是最后一个并发测试，它同时检查两条最重要的性质：

1. **同一个 key 绝不并发处理**：每个 key 有一个 `active` 计数器，worker 进入时 +1，如果不是 1 就记一次违规；
2. **不丢更新**：生产者每次 `Add(k)` 之前先把 `addSeq[k]` 加一；worker 取到 `k` 后把当时的 `addSeq[k]` 记进 `doneSeq[k]`。最终每个 key 必须 `doneSeq == addSeq`——也就是"最后一次 Add 之后，至少有一次处理开始"。

这个测试的价值取决于**它能不能抓到 bug**。所以本课最后会有一个脚本，故意把队列的两处关键逻辑拆掉，确认测试真的变红。

**新建 `kube/workqueue/queue_test.go`**

```go
package workqueue

import (
	"math/rand"
	"sync"
	"sync/atomic"
	"testing"
	"time"
)

func TestDedupAndFIFO(t *testing.T) {
	q := Newstring
	for _, k := range []string{"a", "b", "a", "c", "b", "a"} {
		q.Add(k)
	}
	if q.Len() != 3 {
		t.Fatalf("去重后应有 3 个: %d", q.Len())
	}
	for _, want := range []string{"a", "b", "c"} {
		got, _ := q.Get()
		if got != want {
			t.Fatalf("应 FIFO: 得到 %s 期望 %s", got, want)
		}
		q.Done(got)
	}
}

func TestAddWhileProcessingRequeuesAfterDone(t *testing.T) {
	q := Newstring
	q.Add("a")
	a, _ := q.Get() // 处理中
	q.Add("a")
	q.Add("a")
	if q.Len() != 0 {
		t.Fatal("处理中的 key 被 Add 时不应入队（否则会被并发处理）")
	}
	q.Done(a)
	if q.Len() != 1 {
		t.Fatalf("Done 之后应因为处理期间有变化而重新入队: %d", q.Len())
	}
	b, _ := q.Get()
	q.Done(b)
	if q.Len() != 0 {
		t.Fatal("多次 Add 只应重试一次")
	}
}

func TestDoneWithoutAddDoesNotRequeue(t *testing.T) {
	q := Newstring
	q.Add("a")
	a, _ := q.Get()
	q.Done(a)
	if q.Len() != 0 {
		t.Fatal("没有新变化就不应重新入队")
	}
}

func TestShutdownDrainsThenStops(t *testing.T) {
	q := Newint
	q.Add(1)
	q.Add(2)
	q.ShutDown()
	q.Add(3) // 关闭后被忽略
	for _, want := range []int{1, 2} {
		got, down := q.Get()
		if down || got != want {
			t.Fatalf("关闭后应继续取走已排队的: %d %v", got, down)
		}
		q.Done(got)
	}
	if _, down := q.Get(); !down {
		t.Fatal("排空后 Get 应返回 shutdown")
	}
	// 阻塞中的 Get 会被 ShutDown 唤醒。
	q2 := Newint
	res := make(chan bool, 1)
	go func() { _, down := q2.Get(); res <- down }()
	time.Sleep(20 * time.Millisecond)
	q2.ShutDown()
	select {
	case down := <-res:
		if !down {
			t.Fatal("应返回 shutdown")
		}
	case <-time.After(2 * time.Second):
		t.Fatal("ShutDown 没有唤醒 Get")
	}
}

func TestAddAfterKeepsEarliest(t *testing.T) {
	clk := NewFakeClock(time.Unix(1000, 0))
	q := Newstring
	q.AddAfter("a", 10*time.Second)
	q.AddAfter("a", 30*time.Second) // 更晚：忽略
	q.AddAfter("b", 20*time.Second)
	q.AddAfter("b", 5*time.Second) // 更早：取代
	if q.Waiting() != 2 {
		t.Fatalf("%d", q.Waiting())
	}
	clk.Advance(4 * time.Second)
	if q.Len() != 0 {
		t.Fatal("还没到期")
	}
	clk.Advance(2 * time.Second) // t=6s：b 到期
	if q.Len() != 1 {
		t.Fatalf("b 应到期: %d", q.Len())
	}
	b, _ := q.Get()
	q.Done(b)
	if b != "b" {
		t.Fatal(b)
	}
	clk.Advance(5 * time.Second) // t=11s：a 到期
	a, _ := q.Get()
	q.Done(a)
	if a != "a" {
		t.Fatal(a)
	}
	clk.Advance(time.Hour)
	if q.Len() != 0 || q.Waiting() != 0 {
		t.Fatalf("被取代的旧定时器不应再触发: len=%d waiting=%d", q.Len(), q.Waiting())
	}
}

func TestExponentialBackoffAndForget(t *testing.T) {
	l := &ExponentialLimiter[string]{Base: 5 * time.Millisecond, Max: time.Second}
	var got []time.Duration
	for i := 0; i < 10; i++ {
		got = append(got, l.When("x"))
	}
	want := []time.Duration{5, 10, 20, 40, 80, 160, 320, 640, 1000, 1000}
	for i := range want {
		if want[i] != 1000 {
			want[i] *= time.Millisecond
		} else {
			want[i] = time.Second
		}
		if got[i] != want[i] {
			t.Fatalf("第 %d 次: 得到 %v 期望 %v", i, got[i], want[i])
		}
	}
	if l.NumRequeues("x") != 10 || l.NumRequeues("y") != 0 {
		t.Fatal("计数应按 key 分开")
	}
	for i := 0; i < 5000; i++ { // 不能溢出
		if d := l.When("x"); d != time.Second {
			t.Fatalf("上限之后应恒为 Max: %v", d)
		}
	}
	l.Forget("x")
	if d := l.When("x"); d != 5*time.Millisecond {
		t.Fatalf("Forget 后应从头开始: %v", d)
	}
}

func TestBucketLimiter(t *testing.T) {
	clk := NewFakeClock(time.Unix(0, 0))
	b := &BucketLimiter[string]{Rate: 10, Burst: 3, Clock: clk}
	for i := 0; i < 3; i++ {
		if d := b.When("k"); d != 0 {
			t.Fatalf("突发额度内不应等待: %v", d)
		}
	}
	if d := b.When("k"); d != 100*time.Millisecond {
		t.Fatalf("第 4 个应等 1/10 秒: %v", d)
	}
	if d := b.When("k"); d != 200*time.Millisecond {
		t.Fatalf("第 5 个应排在后面: %v", d)
	}
	clk.Advance(time.Second) // 补满（上限 Burst）
	for i := 0; i < 3; i++ {
		if d := b.When("k"); d != 0 {
			t.Fatalf("补充之后应恢复突发额度: %v", d)
		}
	}
}

func TestRateLimitedRequeueEndToEnd(t *testing.T) {
	clk := NewFakeClock(time.Unix(0, 0))
	q := Newstring
	q.AddRateLimited("a") // 1s
	clk.Advance(time.Second)
	a, _ := q.Get()
	q.AddRateLimited(a) // 失败了，再试：2s
	q.Done(a)
	if q.NumRequeues("a") != 2 {
		t.Fatal(q.NumRequeues("a"))
	}
	clk.Advance(1500 * time.Millisecond)
	if q.Len() != 0 {
		t.Fatal("第二次应等 2 秒")
	}
	clk.Advance(500 * time.Millisecond)
	a, _ = q.Get()
	q.Forget(a) // 成功
	q.Done(a)
	if q.NumRequeues("a") != 0 {
		t.Fatal("Forget 应清零")
	}
}

// 并发正确性：同一个 key 绝不并发处理；每次 Add 之后都至少有一次处理在它之后开始。
func TestNoConcurrentProcessingAndNoLostUpdates(t *testing.T) {
	const keys, workers, producers, addsPerProducer = 20, 8, 4, 5000
	var addSeq, doneSeq [keys]atomic.Int64
	var active [keys]atomic.Int32
	var violations atomic.Int64

	q := Newint
	var wg sync.WaitGroup
	for w := 0; w < workers; w++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for {
				k, down := q.Get()
				if down {
					return
				}
				if active[k].Add(1) != 1 {
					violations.Add(1)
				}
				doneSeq[k].Store(addSeq[k].Load())
				time.Sleep(20 * time.Microsecond) // 模拟一点工作，拉大并发窗口
				active[k].Add(-1)
				q.Done(k)
			}
		}()
	}
	var pw sync.WaitGroup
	for p := 0; p < producers; p++ {
		pw.Add(1)
		go func(seed int64) {
			defer pw.Done()
			rng := rand.New(rand.NewSource(seed))
			for i := 0; i < addsPerProducer; i++ {
				k := rng.Intn(keys)
				addSeq[k].Add(1) // 先记账，再 Add
				q.Add(k)
				if i%4 == 0 {
					time.Sleep(10 * time.Microsecond) // 让 Add 与处理交错，而不是全部挤在最前面
				}
			}
		}(int64(p))
	}
	pw.Wait()
	q.ShutDown() // 排空剩余的，然后 worker 退出
	wg.Wait()

	if v := violations.Load(); v != 0 {
		t.Fatalf("同一个 key 被并发处理了 %d 次", v)
	}
	for k := 0; k < keys; k++ {
		if doneSeq[k].Load() != addSeq[k].Load() {
			t.Fatalf("key %d 丢了更新: 最后一次处理看到 %d，实际 Add 了 %d 次", k, doneSeq[k].Load(), addSeq[k].Load())
		}
	}
}
```

**第 5 步：Informer。** 它是整个控制器的"眼睛"，代码最长，但每一块都对应一个具体问题。

**① Reflector 循环（`Run`）：list → watch → 出错就重来。**

```
loop:
  list（全量）→ replace 缓存 → 记下 list 的 resourceVersion
  loop:
    watch(从 rv 之后)
      Gone(410) → 回到外层，重新 list
      其它错误  → 等一会儿，回到外层，重新 list
      流正常结束(EOF) → 从最后一个收到的 rv 重新 watch（不必 list）
```

**② `replace`：重新 list 之后用"差分"补发事件。** 断线期间错过的变化不能丢：新 list 里有、缓存里没有的 → `OnAdd`；两边都有且 resourceVersion 变了 → `OnUpdate(old, new)`；缓存里有、新 list 里没有的 → `OnDelete`（合成的删除事件）；**同名但 UID 不同**（断线期间被删了又重建）→ 先 `OnDelete(旧)` 再 `OnAdd(新)`，因为它们是两个不同的对象。这样 handler 看到的事件序列**始终是自洽的**：任何时候把事件按顺序应用到一个副本上，副本都等于缓存。

**③ 过期事件保护。** 对同一个对象，只接受 resourceVersion **更大**的版本。重复投递或乱序的旧事件被丢弃。

**④ 每个 handler 一个 goroutine + 无界队列。** `OnAdd/OnUpdate/OnDelete` 由 informer 在持锁时"投递"到 handler 自己的队列（O(1)，不阻塞），由 handler 自己的 goroutine 慢慢消费。这样**一个慢 handler 既不会拖慢缓存更新，也不会拖慢其它 handler**。代价是队列无界，handler 太慢时内存会涨——真实的 client-go 也是这样取舍的。

**⑤ 本地缓存与索引。** `Get/List` 读缓存，返回**深拷贝**——控制器典型的流程是"读出来、改一改、`Update` 回去"，如果返回共享指针，一次手滑就会改坏缓存（client-go 返回共享指针，要求调用方自己 `DeepCopy`，是它著名的坑）。传给 handler 的对象是**共享的、只读的**，handler 应该只取 key。`AddIndexer` 建二级索引，例如"按控制器 UID 找它的 Pod"，是 O(1) 查找而不是遍历全表。

**⑥ 周期性 resync（可选）。** 每隔一段时间把缓存里每个对象当作一次 `OnUpdate(obj, obj)` 重新投递，让控制器再调谐一遍——兜底那些"事件处理成功了但实际状态后来漂移了"的情况。

**新建 `kube/informer/informer.go`**

```go
// Package informer 实现 list+watch 驱动的本地缓存和事件分发。
package informer

import (
	"context"
	"errors"
	"fmt"
	"io"
	"sort"
	"strconv"
	"sync"
	"sync/atomic"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/client"
)

// Handler 接收对象变化。传入的对象是缓存里的共享指针，只读！需要修改请先 DeepCopy。
type Handler interface {
	OnAdd(obj *api.Object)
	OnUpdate(old, cur *api.Object)
	OnDelete(obj *api.Object)
}

// HandlerFuncs 让你只实现关心的回调。
type HandlerFuncs struct {
	Add    func(obj *api.Object)
	Update func(old, cur *api.Object)
	Delete func(obj *api.Object)
}

func (h HandlerFuncs) OnAdd(o *api.Object) {
	if h.Add != nil {
		h.Add(o)
	}
}
func (h HandlerFuncs) OnUpdate(old, cur *api.Object) {
	if h.Update != nil {
		h.Update(old, cur)
	}
}
func (h HandlerFuncs) OnDelete(o *api.Object) {
	if h.Delete != nil {
		h.Delete(o)
	}
}

// IndexFunc 把对象映射成它在某个索引里的值（可以有多个）。
type IndexFunc func(*api.Object) []string

// ControllerUIDIndex 按"管理它的控制器的 UID"建索引。
func ControllerUIDIndex(o *api.Object) []string {
	if ref := o.Metadata.ControllerOf(); ref != nil {
		return []string{ref.UID}
	}
	return nil
}

// KeyOf 返回 "namespace/name"。
func KeyOf(o *api.Object) string { return o.Metadata.Namespace + "/" + o.Metadata.Name }

// Options 是 Informer 的参数。
type Options struct {
	Namespace  string        // 空表示所有命名空间
	Selector   string        // 标签选择器
	Resync     time.Duration // 周期性重新投递；0 表示关闭
	RetryDelay time.Duration // 出错后重试前的等待，默认 1s
}

// Stats 是用于测试和观测的计数器。
type Stats struct{ Lists, Watches, Gones int64 }

type notification struct {
	kind     byte // 'a' 'u' 'd'
	old, obj *api.Object
}

type listener struct {
	h      Handler
	mu     sync.Mutex
	cond   *sync.Cond
	buf    []notification
	closed bool
}

func newListener(h Handler) *listener {
	l := &listener{h: h}
	l.cond = sync.NewCond(&l.mu)
	return l
}

func (l *listener) push(n notification) {
	l.mu.Lock()
	l.buf = append(l.buf, n)
	l.mu.Unlock()
	l.cond.Signal()
}

func (l *listener) close() {
	l.mu.Lock()
	l.closed = true
	l.mu.Unlock()
	l.cond.Broadcast()
}

func (l *listener) run() {
	for {
		l.mu.Lock()
		for len(l.buf) == 0 && !l.closed {
			l.cond.Wait()
		}
		if len(l.buf) == 0 {
			l.mu.Unlock()
			return
		}
		n := l.buf[0]
		l.buf[0] = notification{}
		l.buf = l.buf[1:]
		l.mu.Unlock()
		switch n.kind {
		case 'a':
			l.h.OnAdd(n.obj)
		case 'u':
			l.h.OnUpdate(n.old, n.obj)
		case 'd':
			l.h.OnDelete(n.obj)
		}
	}
}

// Informer 维护一份与 apiserver 同步的本地缓存。
type Informer struct {
	res *client.Resource
	opt Options

	mu        sync.RWMutex
	cache     map[string]*api.Object
	indexers  map[string]IndexFunc
	indices   map[string]map[string]map[string]struct{} // 索引名 -> 值 -> key 集合
	listeners []*listener
	lwg       sync.WaitGroup

	syncedCh chan struct{}
	syncOnce sync.Once

	lists, watches, gones atomic.Int64
}

// New 创建 Informer。调用 Run 才开始工作。
func New(res *client.Resource, opt Options) *Informer {
	if opt.RetryDelay == 0 {
		opt.RetryDelay = time.Second
	}
	return &Informer{
		res: res, opt: opt,
		cache:    map[string]*api.Object{},
		indexers: map[string]IndexFunc{},
		indices:  map[string]map[string]map[string]struct{}{},
		syncedCh: make(chan struct{}),
	}
}

func rvNum(o *api.Object) uint64 {
	n, _ := strconv.ParseUint(o.Metadata.ResourceVersion, 10, 64)
	return n
}

// ---- 缓存读取（返回深拷贝）----

// Get 从缓存读取对象。
func (i *Informer) Get(ns, name string) (*api.Object, bool) {
	i.mu.RLock()
	defer i.mu.RUnlock()
	o, ok := i.cache[ns+"/"+name]
	if !ok {
		return nil, false
	}
	return o.DeepCopy(), true
}

// List 列出缓存里满足条件的对象（keep 为 nil 表示全部；ns 为空表示所有命名空间），按 key 排序。
func (i *Informer) List(ns string, keep func(*api.Object) bool) []*api.Object {
	i.mu.RLock()
	defer i.mu.RUnlock()
	var keys []string
	for k, o := range i.cache {
		if (ns == "" || o.Metadata.Namespace == ns) && (keep == nil || keep(o)) {
			keys = append(keys, k)
		}
	}
	sort.Strings(keys)
	out := make([]*api.Object, len(keys))
	for n, k := range keys {
		out[n] = i.cache[k].DeepCopy()
	}
	return out
}

// ByIndex 返回索引 name 中值为 value 的所有对象。
func (i *Informer) ByIndex(name, value string) ([]*api.Object, error) {
	i.mu.RLock()
	defer i.mu.RUnlock()
	idx, ok := i.indices[name]
	if !ok {
		return nil, fmt.Errorf("informer: no index %q", name)
	}
	var keys []string
	for k := range idx[value] {
		keys = append(keys, k)
	}
	sort.Strings(keys)
	out := make([]*api.Object, len(keys))
	for n, k := range keys {
		out[n] = i.cache[k].DeepCopy()
	}
	return out, nil
}

// AddIndexer 注册二级索引，并为已有对象建立索引。
func (i *Informer) AddIndexer(name string, fn IndexFunc) error {
	i.mu.Lock()
	defer i.mu.Unlock()
	if _, dup := i.indexers[name]; dup {
		return fmt.Errorf("informer: index %q already exists", name)
	}
	i.indexers[name] = fn
	i.indices[name] = map[string]map[string]struct{}{}
	for k, o := range i.cache {
		i.indexOneLocked(name, fn, k, o)
	}
	return nil
}

func (i *Informer) indexOneLocked(name string, fn IndexFunc, k string, o *api.Object) {
	for _, v := range fn(o) {
		set := i.indices[name][v]
		if set == nil {
			set = map[string]struct{}{}
			i.indices[name][v] = set
		}
		set[k] = struct{}{}
	}
}

func (i *Informer) unindexOneLocked(name string, fn IndexFunc, k string, o *api.Object) {
	for _, v := range fn(o) {
		if set := i.indices[name][v]; set != nil {
			delete(set, k)
			if len(set) == 0 {
				delete(i.indices[name], v)
			}
		}
	}
}

// ---- 事件分发 ----

func (i *Informer) notifyLocked(n notification) {
	for _, l := range i.listeners {
		l.push(n)
	}
}

// AddHandler 注册事件处理器。已经在缓存里的对象会先以 OnAdd 的形式补发。
func (i *Informer) AddHandler(h Handler) {
	l := newListener(h)
	i.mu.Lock()
	keys := make([]string, 0, len(i.cache))
	for k := range i.cache {
		keys = append(keys, k)
	}
	sort.Strings(keys)
	for _, k := range keys {
		l.push(notification{kind: 'a', obj: i.cache[k]})
	}
	i.listeners = append(i.listeners, l)
	i.mu.Unlock()
	i.lwg.Add(1)
	go func() { defer i.lwg.Done(); l.run() }()
}

// ---- 缓存写入（调用方持写锁）----

func (i *Informer) storeLocked(k string, o *api.Object) {
	i.cache[k] = o
	for name, fn := range i.indexers {
		i.indexOneLocked(name, fn, k, o)
	}
}

func (i *Informer) evictLocked(k string) {
	if old, ok := i.cache[k]; ok {
		for name, fn := range i.indexers {
			i.unindexOneLocked(name, fn, k, old)
		}
		delete(i.cache, k)
	}
}

func (i *Informer) upsertLocked(o *api.Object) {
	k := KeyOf(o)
	old, had := i.cache[k]
	if had && old.Metadata.UID != o.Metadata.UID {
		// 同名但 UID 不同：旧对象被删除、新对象被创建，是两个不同的对象。
		i.deleteLocked(k, nil)
		had = false
	}
	if had && rvNum(o) <= rvNum(old) {
		return // 过期或重复的版本
	}
	if had {
		i.evictLocked(k)
	}
	i.storeLocked(k, o)
	if had {
		i.notifyLocked(notification{kind: 'u', old: old, obj: o})
	} else {
		i.notifyLocked(notification{kind: 'a', obj: o})
	}
}

// deleteLocked 删除缓存项。last 是服务端给出的最终状态（可为 nil，此时使用缓存里最后已知的状态）。
func (i *Informer) deleteLocked(k string, last *api.Object) {
	old, had := i.cache[k]
	if !had {
		return
	}
	if last != nil && last.Metadata.UID != old.Metadata.UID {
		return // 这是更早那个同名对象的删除事件，当前缓存的是新的
	}
	i.evictLocked(k)
	if last == nil {
		last = old
	}
	i.notifyLocked(notification{kind: 'd', obj: last})
}

// replace 用一份完整的 list 结果替换缓存，并为差异补发事件。
func (i *Informer) replace(items []*api.Object) {
	i.mu.Lock()
	defer i.mu.Unlock()
	seen := make(map[string]struct{}, len(items))
	for _, o := range items {
		seen[KeyOf(o)] = struct{}{}
		i.upsertLocked(o)
	}
	var gone []string
	for k := range i.cache {
		if _, ok := seen[k]; !ok {
			gone = append(gone, k)
		}
	}
	sort.Strings(gone)
	for _, k := range gone {
		i.deleteLocked(k, nil)
	}
	i.syncOnce.Do(func() { close(i.syncedCh) })
}

func (i *Informer) applyEvent(ev client.Event) {
	i.mu.Lock()
	defer i.mu.Unlock()
	switch ev.Type {
	case client.Added, client.Modified:
		i.upsertLocked(ev.Object)
	case client.Deleted:
		i.deleteLocked(KeyOf(ev.Object), ev.Object)
	}
}

// ---- Reflector 循环 ----

// HasSynced 报告初次 list 是否已写入缓存。（handler 可能还在消费初始的 OnAdd，这对由工作队列驱动的控制器没有影响。）
func (i *Informer) HasSynced() bool {
	select {
	case <-i.syncedCh:
		return true
	default:
		return false
	}
}

// WaitForSync 阻塞到初次同步完成；ctx 先结束则返回 false。
func (i *Informer) WaitForSync(ctx context.Context) bool {
	select {
	case <-i.syncedCh:
		return true
	case <-ctx.Done():
		return false
	}
}

// Stats 返回计数器快照。
func (i *Informer) Stats() Stats {
	return Stats{Lists: i.lists.Load(), Watches: i.watches.Load(), Gones: i.gones.Load()}
}

func sleep(ctx context.Context, d time.Duration) {
	t := time.NewTimer(d)
	defer t.Stop()
	select {
	case <-ctx.Done():
	case <-t.C:
	}
}

// Run 阻塞运行直到 ctx 结束。结束时关闭所有 handler 并等它们消费完已投递的事件。
func (i *Informer) Run(ctx context.Context) {
	defer func() {
		i.mu.Lock()
		for _, l := range i.listeners {
			l.close()
		}
		i.mu.Unlock()
		i.lwg.Wait()
	}()
	if i.opt.Resync > 0 {
		go i.resyncLoop(ctx)
	}
	for ctx.Err() == nil {
		if err := i.listAndWatch(ctx); err != nil && ctx.Err() == nil {
			sleep(ctx, i.opt.RetryDelay)
		}
	}
}

func (i *Informer) resyncLoop(ctx context.Context) {
	t := time.NewTicker(i.opt.Resync)
	defer t.Stop()
	for {
		select {
		case <-ctx.Done():
			return
		case <-t.C:
			i.mu.RLock()
			keys := make([]string, 0, len(i.cache))
			for k := range i.cache {
				keys = append(keys, k)
			}
			sort.Strings(keys)
			for _, k := range keys {
				o := i.cache[k]
				i.notifyLocked(notification{kind: 'u', old: o, obj: o})
			}
			i.mu.RUnlock()
		}
	}
}

// listAndWatch 做一轮完整的 list，然后一直 watch。返回 nil 表示应立刻重新 list；返回 error 表示出错，调用方稍后重试。
func (i *Informer) listAndWatch(ctx context.Context) error {
	l, err := i.res.List(ctx, i.opt.Namespace, i.opt.Selector)
	if err != nil {
		return err
	}
	i.lists.Add(1)
	i.replace(l.Items)
	rv := l.Metadata.ResourceVersion
	for ctx.Err() == nil {
		ws, err := i.res.Watch(ctx, i.opt.Namespace, i.opt.Selector, rv)
		if err != nil {
			if api.IsGone(err) {
				i.gones.Add(1)
				return nil // 历史已被压缩：必须重新 list
			}
			return err
		}
		i.watches.Add(1)
		got, err := i.consume(ws, &rv)
		ws.Close()
		if err != nil && !errors.Is(err, io.EOF) && !errors.Is(err, io.ErrUnexpectedEOF) && ctx.Err() == nil {
			return err
		}
		if !got { // 一个事件都没收到就结束了：避免对着一个立刻断开的服务端空转
			sleep(ctx, i.opt.RetryDelay)
		}
	}
	return nil
}

// consume 读取事件直到流结束，更新 *rv。返回是否收到过事件。
func (i *Informer) consume(ws *client.WatchStream, rv *string) (bool, error) {
	got := false
	for {
		ev, err := ws.Next()
		if err != nil {
			return got, err
		}
		got = true
		i.applyEvent(ev)
		*rv = ev.Object.Metadata.ResourceVersion
	}
}
```

**第 6 步：Informer 的测试。** 测试里最有意思的是一个**故障注入中间件**（`kubetest.Chaos`，放在 `internal/kubetest` 里，后面几课的控制平面测试都会复用），它夹在客户端和真 apiserver 之间，能制造三种故障：

- `Partition()`：所有请求返回 503，并掐断已有的 watch 连接（模拟 apiserver 不可用）；
- `Hold()`：掐断现有 watch，且**新的 watch 请求挂起不转发**，直到 `Release()`（模拟"网络分区"——连接建立了但没有响应）。这是触发 **410 Gone** 的关键：informer 断线后重新 watch 会卡住，卡住期间我们往 store 里直接写一大堆数据，让历史窗口滑过 informer 的 resourceVersion；放行后服务端回 410，informer 必须 relist。

验证方式不是"检查几个事件"，而是一个**副本模型**（`replica`）：测试 handler 把收到的每个事件应用到一个独立的 map 上，同时检查**事件序列的自洽性**（`OnUpdate` 的 `old` 必须等于副本里当前的版本；`OnAdd` 不应出现在已有的对象上；`OnDelete` 的对象必须存在）。最终，副本必须与 store 的真实内容完全一致。这个模型能抓住"丢事件""重复事件""顺序错乱"所有的毛病，而不用我们逐个去想。

**新建 `internal/kubetest/kubetest.go`**

```go
// Package kubetest 是控制平面测试共用的基础设施：一个带故障注入的 apiserver。
package kubetest

import (
	"context"
	"io"
	"net/http"
	"net/http/httptest"
	"sync"
	"testing"

	"example.com/miniosb/kube/apiserver"
	"example.com/miniosb/kube/client"
)

// Chaos 是夹在客户端与 apiserver 之间的故障注入中间件。
type Chaos struct {
	next    http.Handler
	mu      sync.Mutex
	down    bool
	gate    chan struct{} // 非 nil 时，watch 请求要等它被关闭才转发
	cancels map[int]context.CancelFunc
	seq     int
}

func (c *Chaos) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	c.mu.Lock()
	down, gate := c.down, c.gate
	c.mu.Unlock()
	if down {
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(503)
		io.WriteString(w, `{"kind":"Status","code":503,"reason":"Unavailable","message":"partitioned"}`)
		return
	}
	if r.URL.Query().Get("watch") == "true" {
		if gate != nil {
			select {
			case <-gate:
			case <-r.Context().Done():
				return
			}
		}
		ctx, cancel := context.WithCancel(r.Context())
		c.mu.Lock()
		c.seq++
		id := c.seq
		c.cancels[id] = cancel
		c.mu.Unlock()
		defer func() {
			cancel()
			c.mu.Lock()
			delete(c.cancels, id)
			c.mu.Unlock()
		}()
		r = r.WithContext(ctx)
	}
	c.next.ServeHTTP(w, r)
}

func (c *Chaos) KillWatches() {
	c.mu.Lock()
	defer c.mu.Unlock()
	for _, cancel := range c.cancels {
		cancel()
	}
}

func (c *Chaos) Hold() {
	c.mu.Lock()
	c.gate = make(chan struct{})
	c.mu.Unlock()
	c.KillWatches()
}

func (c *Chaos) Release() {
	c.mu.Lock()
	defer c.mu.Unlock()
	if c.gate != nil {
		close(c.gate)
		c.gate = nil
	}
}

func (c *Chaos) Partition() {
	c.mu.Lock()
	c.down = true
	c.mu.Unlock()
	c.KillWatches()
}

func (c *Chaos) Heal() {
	c.mu.Lock()
	c.down = false
	c.mu.Unlock()
}

// Env 是一个运行中的测试用 apiserver。
type Env struct {
	Store  *apiserver.Store
	Chaos  *Chaos
	Client *client.Client
	URL    string
}

// New 启动一个注册了给定资源的 apiserver（history 为事件历史大小，0 表示默认值）。
func New(t testing.TB, history int, resources ...apiserver.Resource) *Env {
	t.Helper()
	s := apiserver.NewStore(apiserver.Options{HistorySize: history})
	for _, r := range resources {
		s.Register(r)
	}
	ch := &Chaos{next: apiserver.NewServer(s).Handler(), cancels: map[int]context.CancelFunc{}}
	ts := httptest.NewServer(ch)
	t.Cleanup(ts.Close)
	t.Cleanup(ch.Release) // 先放行挂起的请求，ts.Close 才不会被卡住
	return &Env{Store: s, Chaos: ch, Client: client.New(ts.URL, nil), URL: ts.URL}
}
```

**新建 `kube/informer/informer_test.go`**

```go
package informer_test

import (
	"context"
	"fmt"
	"sync"
	"testing"
	"time"

	"example.com/miniosb/internal/kubetest"
	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/apiserver"
	"example.com/miniosb/kube/client"
	"example.com/miniosb/kube/informer"
)

type env struct {
	store *apiserver.Store
	chaos *kubetest.Chaos
	res   *client.Resource
}

func newEnv(t *testing.T, history int) *env {
	t.Helper()
	k := kubetest.New(t, history, apiserver.Resource{Plural: "things", Kind: "Thing", APIVersion: "v1"})
	return &env{store: k.Store, chaos: k.Chaos, res: k.Client.Resource("things")}
}

func (e *env) create(t *testing.T, name string, labels map[string]string, owner string) *api.Object {
	t.Helper()
	o := &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: "default", Labels: labels}}
	if owner != "" {
		o.Metadata.OwnerReferences = []api.OwnerReference{{Kind: "Owner", Name: owner, UID: owner, Controller: true}}
	}
	out, err := e.store.Create("things", o)
	if err != nil {
		t.Fatal(err)
	}
	return out
}

func (e *env) start(t *testing.T, opt informer.Options) (*informer.Informer, context.CancelFunc) {
	t.Helper()
	if opt.RetryDelay == 0 {
		opt.RetryDelay = 10 * time.Millisecond
	}
	inf := informer.New(e.res, opt)
	ctx, cancel := context.WithCancel(context.Background())
	done := make(chan struct{})
	go func() { inf.Run(ctx); close(done) }()
	t.Cleanup(func() { cancel(); <-done })
	return inf, cancel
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

// replica 把收到的事件应用到一个独立的 map 上，并检查事件序列是否自洽。
type replica struct {
	mu                     sync.Mutex
	objs                   map[string]*api.Object
	bad                    []string
	adds, updates, deletes int
}

func newReplica() *replica { return &replica{objs: map[string]*api.Object{}} }

func (r *replica) violate(format string, args ...any) {
	r.bad = append(r.bad, fmt.Sprintf(format, args...))
}

func (r *replica) OnAdd(o *api.Object) {
	r.mu.Lock()
	defer r.mu.Unlock()
	k := informer.KeyOf(o)
	if _, ok := r.objs[k]; ok {
		r.violate("OnAdd 出现在已存在的对象上: %s", k)
	}
	r.objs[k] = o.DeepCopy()
	r.adds++
}

func (r *replica) OnUpdate(old, cur *api.Object) {
	r.mu.Lock()
	defer r.mu.Unlock()
	k := informer.KeyOf(cur)
	have, ok := r.objs[k]
	switch {
	case !ok:
		r.violate("OnUpdate 出现在不存在的对象上: %s", k)
	case have.Metadata.ResourceVersion != old.Metadata.ResourceVersion:
		r.violate("OnUpdate 的 old(rv=%s) 与副本(rv=%s) 不一致: %s", old.Metadata.ResourceVersion, have.Metadata.ResourceVersion, k)
	case have.Metadata.UID != cur.Metadata.UID:
		r.violate("OnUpdate 跨越了不同的对象（UID 变了）: %s", k)
	}
	r.objs[k] = cur.DeepCopy()
	r.updates++
}

func (r *replica) OnDelete(o *api.Object) {
	r.mu.Lock()
	defer r.mu.Unlock()
	k := informer.KeyOf(o)
	if _, ok := r.objs[k]; !ok {
		r.violate("OnDelete 出现在不存在的对象上: %s", k)
	}
	delete(r.objs, k)
	r.deletes++
}

// matches 副本是否与 store 的真实内容完全一致（名字、UID、resourceVersion）。
func (r *replica) matches(s *apiserver.Store) bool {
	items, _, _ := s.List("things", "", apiserver.Selector{})
	r.mu.Lock()
	defer r.mu.Unlock()
	if len(items) != len(r.objs) {
		return false
	}
	for _, o := range items {
		have, ok := r.objs[informer.KeyOf(o)]
		if !ok || have.Metadata.UID != o.Metadata.UID || have.Metadata.ResourceVersion != o.Metadata.ResourceVersion {
			return false
		}
	}
	return true
}

func (r *replica) violations() []string {
	r.mu.Lock()
	defer r.mu.Unlock()
	return append([]string(nil), r.bad...)
}

func TestInitialSyncAndLiveEvents(t *testing.T) {
	e := newEnv(t, 0)
	e.create(t, "a", nil, "")
	e.create(t, "b", nil, "")
	inf := informer.New(e.res, informer.Options{RetryDelay: 10 * time.Millisecond})
	rep := newReplica()
	inf.AddHandler(rep)
	ctx, cancel := context.WithCancel(context.Background())
	done := make(chan struct{})
	go func() { inf.Run(ctx); close(done) }()
	defer func() { cancel(); <-done }()

	if !inf.WaitForSync(ctx) || !inf.HasSynced() {
		t.Fatal("应能同步")
	}
	if got := inf.List("", nil); len(got) != 2 {
		t.Fatalf("缓存应有 2 个: %d", len(got))
	}
	o, _ := e.store.Get("things", "default", "a")
	o.Metadata.Labels = map[string]string{"x": "1"}
	e.store.Update("things", o, "")
	e.store.Delete("things", "default", "b")
	e.create(t, "c", nil, "")
	eventually(t, 3*time.Second, "副本与 store 一致", func() bool { return rep.matches(e.store) })
	if v := rep.violations(); len(v) > 0 {
		t.Fatal(v)
	}
	rep.mu.Lock()
	defer rep.mu.Unlock()
	if rep.adds != 3 || rep.updates != 1 || rep.deletes != 1 {
		t.Fatalf("adds=%d updates=%d deletes=%d", rep.adds, rep.updates, rep.deletes)
	}
}

// 断线期间历史窗口被冲掉：重新 watch 得到 410 Gone，必须 relist 并用差分补发错过的事件。
func TestRelistAfterGone(t *testing.T) {
	e := newEnv(t, 5)
	for _, n := range []string{"a", "b", "c", "d"} {
		e.create(t, n, nil, "")
	}
	inf, _ := e.start(t, informer.Options{})
	rep := newReplica()
	inf.AddHandler(rep)
	eventually(t, 3*time.Second, "初始同步", func() bool { return rep.matches(e.store) })

	e.chaos.Hold() // 断开 watch，新的 watch 请求挂起
	time.Sleep(300 * time.Millisecond)

	// 断线期间发生的变化：改 a、删 b、删了又重建 c（UID 变了）、再创建 20 个把历史窗口冲掉。
	a, _ := e.store.Get("things", "default", "a")
	a.Metadata.Labels = map[string]string{"changed": "yes"}
	e.store.Update("things", a, "")
	e.store.Delete("things", "default", "b")
	e.store.Delete("things", "default", "c")
	e.create(t, "c", map[string]string{"reborn": "yes"}, "")
	for i := 0; i < 20; i++ {
		e.create(t, fmt.Sprintf("n%02d", i), nil, "")
	}
	before := inf.Stats()
	e.chaos.Release()

	eventually(t, 5*time.Second, "relist 之后副本与 store 一致", func() bool { return rep.matches(e.store) })
	if v := rep.violations(); len(v) > 0 {
		t.Fatalf("事件序列不自洽: %v", v)
	}
	st := inf.Stats()
	if st.Gones < 1 || st.Lists <= before.Lists {
		t.Fatalf("应当走了 410 → relist 的路径: %+v (之前 %+v)", st, before)
	}
	if _, ok := inf.Get("default", "b"); ok {
		t.Fatal("被删除的对象应已从缓存移除")
	}
	if c, ok := inf.Get("default", "c"); !ok || c.Metadata.Labels["reborn"] != "yes" {
		t.Fatal("缓存里应是重建后的 c")
	}
}

// apiserver 整个不可用（503）：informer 持续重试，恢复之后重新同步。
func TestRecoversFromOutage(t *testing.T) {
	e := newEnv(t, 0)
	e.create(t, "a", nil, "")
	inf, _ := e.start(t, informer.Options{})
	rep := newReplica()
	inf.AddHandler(rep)
	eventually(t, 3*time.Second, "初始同步", func() bool { return rep.matches(e.store) })

	e.chaos.Partition()
	e.create(t, "b", nil, "")
	e.store.Delete("things", "default", "a")
	time.Sleep(100 * time.Millisecond) // 让它至少失败几次
	if rep.matches(e.store) {
		t.Fatal("断线期间不应看到变化")
	}
	e.chaos.Heal()
	eventually(t, 5*time.Second, "恢复后副本与 store 一致", func() bool { return rep.matches(e.store) })
	if v := rep.violations(); len(v) > 0 {
		t.Fatal(v)
	}
}

// 在 watch 连接上不停地被掐断、写入不停进行：最终仍然收敛，且事件序列始终自洽。
func TestConvergesUnderFlappingConnections(t *testing.T) {
	e := newEnv(t, 50)
	inf, _ := e.start(t, informer.Options{RetryDelay: time.Millisecond})
	rep := newReplica()
	inf.AddHandler(rep)

	stop := make(chan struct{})
	var wg sync.WaitGroup
	wg.Add(2)
	go func() { // 不停掐断 watch
		defer wg.Done()
		for {
			select {
			case <-stop:
				return
			case <-time.After(3 * time.Millisecond):
				e.chaos.KillWatches()
			}
		}
	}()
	go func() { // 不停写入：创建、修改、删除
		defer wg.Done()
		for i := 0; i < 300; i++ {
			name := fmt.Sprintf("o%d", i%40)
			if o, err := e.store.Get("things", "default", name); err == nil {
				if i%3 == 0 {
					e.store.Delete("things", "default", name)
				} else {
					o.Metadata.Labels = map[string]string{"i": fmt.Sprint(i)}
					e.store.Update("things", o, "")
				}
			} else {
				e.store.Create("things", &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: "default"}})
			}
			time.Sleep(time.Millisecond)
		}
		close(stop)
	}()
	wg.Wait()
	eventually(t, 5*time.Second, "最终收敛", func() bool { return rep.matches(e.store) })
	if v := rep.violations(); len(v) > 0 {
		t.Fatalf("事件序列不自洽: %v", v[:min(5, len(v))])
	}
}

// 一个慢 handler 不应拖慢缓存，也不应拖慢别的 handler；事件依然按序、不丢地送达。
func TestSlowHandlerDoesNotBlockOthers(t *testing.T) {
	e := newEnv(t, 0)
	inf, _ := e.start(t, informer.Options{})
	release := make(chan struct{})
	var slowMu sync.Mutex
	var slowGot []string
	inf.AddHandler(informer.HandlerFuncs{Add: func(o *api.Object) {
		<-release
		slowMu.Lock()
		slowGot = append(slowGot, o.Metadata.Name)
		slowMu.Unlock()
	}})
	fast := newReplica()
	inf.AddHandler(fast)

	for i := 0; i < 50; i++ {
		e.create(t, fmt.Sprintf("o%02d", i), nil, "")
	}
	eventually(t, 3*time.Second, "快 handler 不受慢 handler 影响", func() bool { return fast.matches(e.store) })
	if got := inf.List("", nil); len(got) != 50 {
		t.Fatalf("缓存应已更新: %d", len(got))
	}
	close(release)
	eventually(t, 3*time.Second, "慢 handler 最终收齐", func() bool {
		slowMu.Lock()
		defer slowMu.Unlock()
		return len(slowGot) == 50
	})
	slowMu.Lock()
	defer slowMu.Unlock()
	for i, n := range slowGot {
		if n != fmt.Sprintf("o%02d", i) {
			t.Fatalf("慢 handler 收到的顺序不对: 第 %d 个是 %s", i, n)
		}
	}
}

func TestLateHandlerGetsReplay(t *testing.T) {
	e := newEnv(t, 0)
	e.create(t, "a", nil, "")
	e.create(t, "b", nil, "")
	inf, _ := e.start(t, informer.Options{})
	eventually(t, 3*time.Second, "同步", inf.HasSynced)
	late := newReplica()
	inf.AddHandler(late) // 同步完成之后才注册
	eventually(t, 3*time.Second, "补发 OnAdd", func() bool { return late.matches(e.store) })
	e.create(t, "c", nil, "")
	eventually(t, 3*time.Second, "之后的实时事件", func() bool { return late.matches(e.store) })
}

func TestIndexerAndCopies(t *testing.T) {
	e := newEnv(t, 0)
	e.create(t, "p1", map[string]string{"app": "x"}, "owner-1")
	e.create(t, "p2", nil, "owner-1")
	e.create(t, "p3", nil, "owner-2")
	e.create(t, "p4", nil, "")
	inf, _ := e.start(t, informer.Options{})
	if err := inf.AddIndexer("owner", informer.ControllerUIDIndex); err != nil {
		t.Fatal(err)
	}
	if inf.AddIndexer("owner", informer.ControllerUIDIndex) == nil {
		t.Fatal("重复注册应报错")
	}
	eventually(t, 3*time.Second, "同步", inf.HasSynced)

	names := func(uid string) string {
		objs, err := inf.ByIndex("owner", uid)
		if err != nil {
			t.Fatal(err)
		}
		s := ""
		for _, o := range objs {
			s += o.Metadata.Name + " "
		}
		return s
	}
	if got := names("owner-1"); got != "p1 p2 " {
		t.Fatalf("%q", got)
	}
	if _, err := inf.ByIndex("nope", "x"); err == nil {
		t.Fatal("未知索引应报错")
	}
	// 删除、改主人之后索引随之更新。
	e.store.Delete("things", "default", "p1")
	p2, _ := e.store.Get("things", "default", "p2")
	p2.Metadata.OwnerReferences = []api.OwnerReference{{Kind: "Owner", Name: "o2", UID: "owner-2", Controller: true}}
	e.store.Update("things", p2, "")
	eventually(t, 3*time.Second, "索引更新", func() bool { return names("owner-1") == "" && names("owner-2") == "p2 p3 " })

	// 读出来的是副本：改它不会影响缓存。
	got, _ := inf.Get("default", "p3")
	got.Metadata.Labels = map[string]string{"hacked": "yes"}
	again, _ := inf.Get("default", "p3")
	if len(again.Metadata.Labels) != 0 {
		t.Fatal("缓存被调用方改坏了")
	}
}

func TestSelectorAndNamespaceScoping(t *testing.T) {
	e := newEnv(t, 0)
	e.create(t, "a", map[string]string{"app": "web"}, "")
	e.create(t, "b", map[string]string{"app": "db"}, "")
	inf, _ := e.start(t, informer.Options{Selector: "app=web"})
	eventually(t, 3*time.Second, "同步", inf.HasSynced)
	e.create(t, "c", map[string]string{"app": "web"}, "")
	e.create(t, "d", map[string]string{"app": "db"}, "")
	eventually(t, 3*time.Second, "只缓存匹配的", func() bool { return len(inf.List("", nil)) == 2 })
	for _, o := range inf.List("", nil) {
		if o.Metadata.Labels["app"] != "web" {
			t.Fatalf("混进了不该有的对象: %s", o.Metadata.Name)
		}
	}
}

func TestResync(t *testing.T) {
	e := newEnv(t, 0)
	e.create(t, "a", nil, "")
	inf, _ := e.start(t, informer.Options{Resync: 20 * time.Millisecond})
	var mu sync.Mutex
	same := 0
	inf.AddHandler(informer.HandlerFuncs{Update: func(old, cur *api.Object) {
		if old.Metadata.ResourceVersion == cur.Metadata.ResourceVersion {
			mu.Lock()
			same++
			mu.Unlock()
		}
	}})
	eventually(t, 3*time.Second, "周期性 resync 至少 3 次", func() bool {
		mu.Lock()
		defer mu.Unlock()
		return same >= 3
	})
}
```

**第 7 步：运行，并用"变异测试"验证并发测试真的有用。**

前面的全部测试用 `-race` 跑一遍。然后是一个小脚本 `demo/mutate-queue.sh`：它把 `workqueue` 复制到临时目录，**故意植入两个 bug**，要求并发测试必须失败：

1. 删掉 `Done` 里的"重新入队"→ 处理期间的更新丢了（key 永远卡在 `dirty` 里，之后所有的 `Add` 都被去重吞掉）；
2. 让 `Add` 无视 `processing` 集合 → 同一个 key 被两个 worker 并发处理。

如果某个变异存活了（测试仍然通过），脚本以非零退出——这意味着测试本身有洞。

**新建 `demo/mutate-queue.sh`**

```bash
#!/usr/bin/env bash
# 变异测试：故意在队列里植入 bug，确认并发测试能抓住它们。
set -u
src=$(cd "$(dirname "$0")/.." && pwd)
rc=0

try() { # try <描述> <sed 表达式>
  local desc=$1 expr=$2 tmp
  tmp=$(mktemp -d)
  mkdir -p "$tmp/m" && cp -r "$src/go.mod" "$src/kube" "$tmp/m/"
  sed -i "$expr" "$tmp/m/kube/workqueue/queue.go"
  if diff -q "$src/kube/workqueue/queue.go" "$tmp/m/kube/workqueue/queue.go" >/dev/null; then
    echo "✗ 变异没有生效（sed 没匹配到）: $desc"; rc=1; rm -rf "$tmp"; return
  fi
  if (cd "$tmp/m" && go test -count=1 -run TestNoConcurrentProcessingAndNoLostUpdates ./kube/workqueue/ >"$tmp/out" 2>&1); then
    echo "✗ 变异存活（测试没有发现）: $desc"; rc=1
  else
    echo "✓ 变异被抓住: $desc"
    grep -m1 -E "并发处理|丢了更新" "$tmp/out" | sed 's/^/    /'
  fi
  rm -rf "$tmp"
}

try "Done 不再重新入队" 's|q.queue = append(q.queue, item) // requeue-on-done|_ = item|'
try "Add 无视 processing 集合" 's|if _, busy := q.processing\[item\]; busy {|if false {|'
exit $rc
```

全部运行：`go vet`、`-race` 下的全部 kube 测试，以及变异脚本。

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test -race -count=1 ./kube/...
```

你应该看到（节选，时间/数字会略有出入）：

```
?   	example.com/miniosb/kube/api	[no test files]
ok  	example.com/miniosb/kube/apiserver	1.235s
ok  	example.com/miniosb/kube/client	1.039s
ok  	example.com/miniosb/kube/informer	2.093s
ok  	example.com/miniosb/kube/workqueue	1.103s
```

运行：

```bash
bash demo/mutate-queue.sh
```

你应该看到（节选，时间/数字会略有出入）：

```
✓ 变异被抓住: Done 不再重新入队
        queue_test.go:255: key 0 丢了更新: 最后一次处理看到 1，实际 Add 了 971 次
✓ 变异被抓住: Add 无视 processing 集合
        queue_test.go:251: 同一个 key 被并发处理了 4168 次
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 在 reconcile 里依赖事件的内容 | 事件可能丢、可能合并；handler 只入队 key，reconcile 一律读缓存的最新状态 |
| reconcile 非幂等 | 重试和重复触发会重复创建/删除；必须对“当前状态 vs 期望状态”做差，而不是执行“上次的动作” |
| 队列不去重 | 同一个对象连发 100 次事件就 reconcile 100 次；工作队列按 key 去重 |
| 失败立刻重试 | 把 apiserver 打爆；失败用指数退避，成功要 `Forget` 清零 |
| 同一个 key 被多个 worker 并发处理 | 竞态；队列保证同一 key 处理中不会再被取出（处理完 `Done` 后才可能重新入队） |

## 思考题

1. （原理）什么是水平触发？对比边沿触发有何好处？
2. （变形）Informer 重连后为什么可能需要 relist？
3. （场景）有人在 reconcile 里直接 `Get` apiserver，会有什么问题？

## 艾宾浩斯复习区

**次日**：不看代码，画出 apiserver→Reflector→缓存→handler→队列→worker 的数据流。
**第 4 天**：手写一个按 key 去重、支持 `Done`/`Forget`/`AddRateLimited` 的最小工作队列。

- 答案要点（先自己做，再看答案）
    1. 水平触发关心“当前状态是什么”，边沿触发关心“发生了什么变化”。事件丢失或合并时，水平触发依然能收敛到期望；边沿触发会永久错过。
    2. 断线期间的事件可能已超出 apiserver 的历史窗口（410 Gone），只能重新 list 全量并替换本地缓存，再从新版本 watch。
    3. 绕过缓存，把读压力全部打到 apiserver；规模大了就是事故。除非必须读到最新（避免缓存滞后的关键判断），否则读缓存。

> ⚠️
>
> **需核对**：教学版 client-go 子集，不覆盖 SharedInformerFactory、Indexer 多索引、Delta FIFO 等细节。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.11 迷你 apiserver：resourceVersion、乐观并发、watch 与 finalizer](O.11-%E8%BF%B7%E4%BD%A0-apiserver%EF%BC%9AresourceVersion%E3%80%81%E4%B9%90%E8%A7%82%E5%B9%B6%E5%8F%91%E3%80%81watch-%E4%B8%8E-finalizer.md)　｜　下一篇：[O.13 控制器运行时：Manager、Builder、期望值（expectations）与垃圾回收](O.13-%E6%8E%A7%E5%88%B6%E5%99%A8%E8%BF%90%E8%A1%8C%E6%97%B6%EF%BC%9AManager%E3%80%81Builder%E3%80%81%E6%9C%9F%E6%9C%9B%E5%80%BC%EF%BC%88expectations%EF%BC%89%E4%B8%8E%E5%9E%83%E5%9C%BE%E5%9B%9E%E6%94%B6.md)
