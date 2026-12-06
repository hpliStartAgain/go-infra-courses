# O.28 Server：接入 Kubernetes

> 必修 ｜ 建议 240 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 240 分钟｜前置：O.20、O.21、O.27｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

把 Service 背后的内存表换成真运行时：**一个沙箱 = 一个 BatchSandbox（副本数 1）**，状态由 O.13–O.20 写好的控制器/调度器/kubelet 推进，API 一行不改，且必须通过同一套契约测试。逐字段映射（ID→name+标签、metadata→labels、image/entrypoint/资源/env/platform、`timeout`→`expireTime`、`poolRef`、续期声明注解）；**状态推导而非存储**（deletionTimestamp→Stopping；失败→Failed；就绪→Running；否则 Pending，Stopping 排在 Failed 前）；**所有权**（没有 `opensandbox.io/id` 标签或与名字不一致的对象对 API 不存在）。

## 为什么要有这一课（和你的工作的联系）

“换实现”是检验接口设计的最佳时机。把 API 对象映射到 Kubernetes 资源时的所有权、状态推导、最终一致性处理，是你写任何 Operator 的 API 前端都会遇到的问题。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `28-o28`。
上一课的 `Service` 接口背后是一张内存表。这一课把它换成真正的运行时：**一个沙箱 = 一个 `BatchSandbox`**（副本数 1），状态由 O.13–O.20 里写好的控制器、调度器、kubelet 推进，API 一行不改。

这听起来只是"换个实现"，但换实现是检验接口设计的最好时机：内存实现里天然成立的东西——原子性、读到的就是写进去的、状态永远一致——在 Kubernetes 里一个都不成立。下面是这一课要处理的几类问题。

## 映射：API 的每个字段落在哪里

| API | BatchSandbox |
| --- | --- |
| 沙箱 ID | `metadata.name`  • 标签 `opensandbox.io/id`（两者必须一致） |
| `metadata`（用户标签） | `metadata.labels`——所以可以用标签选择器过滤 |
| `image` | 注解 `opensandbox.io/image`（JSON，**不含 auth**） |
| `entrypoint` | 容器的 `command`  • 注解（池模式没有容器，注解是唯一的记录） |
| `resourceLimits` | 容器的 `requests`：`cpu` → 毫核，`memory` → MiB，向上取整 |
| `env` | 容器的 `env` |
| `platform` | `nodeSelector`：`kubernetes.io/os`、`kubernetes.io/arch` |
| `timeout` | `spec.expireTime = 服务端的 now + timeout`，到点由**控制器**删除对象 |
| `extensions.poolRef` | `spec.poolRef`（先检查池存在） |
| 访问即续期的声明 | 注解 `opensandbox.io/access-renew-extend-seconds`——O.26 里 ingress 读的就是它 |
| 状态 | **不存。** 每次从对象现状算出来 |

## 这一课要防住的问题

1. **状态是推导出来的，不是存下来的。** 存一份"状态"就多了一个会和现实不一致的副本。优先级：有 `deletionTimestamp` → Stopping；控制器报告失败 → Failed；有 Pod 就绪 → Running；否则 Pending。Stopping 排在 Failed 前面是故意的：失败的沙箱被删除之后，用户应该看到"正在删除"，否则 `DELETE` 之后状态毫无变化，客户端会以为没生效而不停重试。
2. **所有权。** 命名空间里可能还有别人创建的 `BatchSandbox`。没有 `opensandbox.io/id` 标签、或标签与名字不一致的对象，对 API 来说**不存在**：读不到、改不了、删不掉、列表里没有。反过来，用户的 `metadata` 不能碰这个标签——否则 `PATCH metadata {"opensandbox.io/id": null}` 就能让一个沙箱从自己的 API 里消失，改写它则能把别的对象"认领"进来。
3. **秘密不进集群。** `BatchSandbox` 谁都能读（`kubectl get -o yaml`、控制器日志、备份）。镜像仓库的密码一旦写进去就等于贴在公告栏上。我们不存它（真实系统应该放进 Secret 再引用；miniosb 没有容器运行时、不拉镜像，所以根本用不上）。
4. **选择器注入。** 列表的 metadata 过滤要下推成标签选择器——选择器是一门小语言：`team!` = `ml` 拼出来是 `team!=ml`（取反），值里的逗号变成第二个条件。过滤条件来自查询串，是不可信输入：拼接之前键和值必须先通过标签语法校验；校验不过的条件不可能匹配任何沙箱，直接返回空，**根本不去问 apiserver**。下推只是优化，结果还要在内存里按沙箱自己的 metadata 复检一遍。
5. **读-改-写不是原子的。** 改 metadata 和续期都是"读 → 判断活着 → 写"。读和写之间沙箱可能已经开始 Stopping，或者别的写者改了它。写必须带 `resourceVersion` 前提条件，冲突就重读重算，次数有界；用尽了返回 503 + `Retry-After`，而不是无限重试或者静默覆盖。
6. **错误分类。** apiserver 拒绝了我们构造的对象（Invalid）→ 400，而且**不透传集群的原话**（它含内部字段名）；连不上、超时、5xx → 503 + `Retry-After`（对方的问题，稍后重试）；其它 4xx（401/403）→ 500，是我们自己的配置问题，重试没有用。
7. **Stopping 要看得见。** 控制器处理一个新对象时才会挂 finalizer；在那之前被删除的沙箱会立刻消失，没有 Stopping 阶段。所以服务端在创建时就把 finalizer 挂上。
8. **读取方要对脏数据宽容。** 注解被人手改坏了，沙箱仍然要可见、可删——否则一个坏注解就能让整个列表接口 500，而那个沙箱再也删不掉。
9. **时钟。** `expireTime` 是服务端用自己的时钟算的绝对时间；创建时间是 apiserver 盖的章。两台机器时钟不一致时 `expiresAt - createdAt` 不等于 `timeout`。这是缺口（见最后），这一课的测试里两个时钟是同一个假时钟。

## 第 1 步：把契约搬到一个所有实现都能 import 的地方

O.27 的契约测试（`RunServiceContract`）是 `server` 包的内部测试文件。Kubernetes 实现在 `server/k8s` 包里——它 import `server`，而 `server` 的测试不能 import 一个 import 了 `server` 的包（循环）。所以契约要搬出来，变成一个**普通的、非测试的包** `server/servertest`（和标准库的 `net/http/httptest`、`testing/fstest` 是同一个套路），任何实现提供两样东西就能跑：

- 一个工厂：`func(t, clock) (server.Service, Driver)`；
- 一个 `Driver`：**外部世界**。真实运行时里"创建完成""清理完成"是控制器和 kubelet 的事，契约通过 `Driver` 推动：`Settle`（→ Running）、`Fail`、`Finish`（清理完成）、`Expire`（到期的送去停止）、`EnsurePool`（新增：池模式需要一个存在的池）。

搬的时候顺手改了契约的三处——都是因为 Kubernetes 把内存实现里"碰巧成立"的东西暴露成了需要明说的要求：

1. **列表顺序。** 内存实现按创建序号排；Kubernetes 里创建时间由 apiserver 盖章，同一时刻创建的两个沙箱时间戳相同，顺序没有保证。契约改为：创建时间不同时按时间排，每个用例里创建之间拨动假时钟 1ms。"时间相同时按创建顺序"是内存实现自己多给的保证，挪成它自己的测试。
2. **敌意的 metadata 过滤。** 加上 `team!`、`ml,project=apollo`、`project in (apollo)` 这类条件：按字面值比较，一个都不该匹配。这是对**所有**实现的要求——内存实现天然满足，选择器实现要靠校验。
3. **池存在。** 池模式的创建前先 `EnsurePool("p")`。

内存实现的适配器放在外部测试包里（`package server_test`），`EnsurePool` 什么也不做。

运行：

```bash
rm server/contract_test.go
```

没有任何输出，就表示通过。

**整体替换为 `server/memory_test.go`**

```go
package server

import (
	"context"
	"sync"
	"testing"
	"time"
)

// fakeClock 是手动拨动的时钟。契约用的那份在 servertest 包里（server 的内部测试不能 import 它——它 import 了 server）。
type fakeClock struct {
	mu sync.Mutex
	t  time.Time
}

func newClock() *fakeClock { return &fakeClock{t: time.Date(2030, 1, 1, 12, 0, 0, 0, time.UTC)} }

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

func TestMemoryListsInCreationOrderEvenWhenTimestampsTie(t *testing.T) {
	// 契约只要求"创建时间戳不同时按时间排"。时间戳相同时按创建顺序，是内存实现自己多给的保证（靠序号）。
	m := NewMemory(MemoryOptions{Now: newClock().Now}) // 时钟不动：所有时间戳相同
	var want []string
	for i := 0; i < 7; i++ {
		sb, err := m.Create(context.Background(), valid())
		if err != nil {
			t.Fatal(err)
		}
		want = append(want, sb.ID)
	}
	items, _, err := m.List(context.Background(), ListQuery{Page: 1, PageSize: 100})
	if err != nil {
		t.Fatal(err)
	}
	if len(items) != len(want) {
		t.Fatalf("得到 %d 个，想要 %d 个", len(items), len(want))
	}
	for i, sb := range items {
		if sb.ID != want[i] {
			t.Fatalf("第 %d 个应该是 %s，得到 %s", i, want[i], sb.ID)
		}
	}
}

func TestMemoryKeepsTheCreationRequestVerbatimIncludingRegistryAuth(t *testing.T) {
	// Service 的约定是"可能带着 Image.Auth，由 handler 去掉"。内存实现原样保留——
	// handler 的测试要靠这一点来证明它确实把凭据去掉了（否则那个测试什么也没证明）。
	m := NewMemory(MemoryOptions{})
	r := valid()
	r.Image = &ImageSpec{URI: "reg.example.com/app:1", Auth: &ImageAuth{Username: "u", Password: "s3cret"}}
	sb, err := m.Create(context.Background(), r)
	if err != nil {
		t.Fatal(err)
	}
	if sb.Image.Auth == nil || sb.Image.Auth.Password != "s3cret" {
		t.Fatalf("%+v", sb.Image)
	}
	// 调用方改请求或返回值里的凭据，不影响存的
	r.Image.Auth.Password = "changed"
	sb.Image.Auth.Password = "changed"
	got, _ := m.Get(context.Background(), sb.ID)
	if got.Image.Auth.Password != "s3cret" {
		t.Fatal("凭据的指针被共享了")
	}
}

func TestMemoryCopiesEveryRequestFieldOnCreate(t *testing.T) {
	m := NewMemory(MemoryOptions{})
	r := valid()
	r.Platform = &PlatformSpec{OS: "linux", Arch: "amd64"}
	r.Extensions = map[string]string{ExtRenewExtend: "600"}
	sb, _ := m.Create(context.Background(), r)
	r.Metadata["project"] = "changed"
	r.Entrypoint[0] = "changed"
	r.Platform.OS = "windows"
	r.Extensions[ExtRenewExtend] = "1"
	got, _ := m.Get(context.Background(), sb.ID)
	if got.Metadata["project"] != "apollo" || got.Entrypoint[0] != "python" || got.Platform.OS != "linux" || got.Extensions[ExtRenewExtend] != "600" {
		t.Fatalf("创建请求里的 map / 切片 / 指针被存储共享了: %+v", got)
	}
}

func TestMemoryRefusesToOverwriteOnIDCollision(t *testing.T) {
	m := NewMemory(MemoryOptions{NewID: func() string { return "fixed" }})
	first, err := m.Create(context.Background(), valid())
	if err != nil {
		t.Fatal(err)
	}
	_, err = m.Create(context.Background(), valid())
	if e, ok := err.(*Error); !ok || e.Status != 500 || e.Code != CodeInternal {
		t.Fatalf("想要 500 %s，得到 %v", CodeInternal, err)
	}
	if got, _ := m.Get(context.Background(), first.ID); got == nil || m.Len() != 1 {
		t.Fatal("已有的沙箱不能被覆盖")
	}
}

func TestMemoryTickDrivesTheWholeLifecycle(t *testing.T) {
	clk := newClock()
	m := NewMemory(MemoryOptions{Now: clk.Now})
	ctx := context.Background()
	r := valid()
	r.Timeout = ptr(120)
	sb, _ := m.Create(ctx, r)
	if n := m.Tick(); n != 1 { // Pending → Running
		t.Fatal(n)
	}
	if got, _ := m.Get(ctx, sb.ID); got.Status.State != StateRunning {
		t.Fatal(got.Status)
	}
	if n := m.Tick(); n != 0 {
		t.Fatal("没事发生", n)
	}
	clk.Advance(2 * time.Minute)
	if n := m.Tick(); n != 1 { // 到期 → Stopping
		t.Fatal(n)
	}
	if got, _ := m.Get(ctx, sb.ID); got.Status.State != StateStopping || got.Status.Reason != "ttl_expiry" {
		t.Fatal(got.Status)
	}
	if n := m.Tick(); n != 1 { // Stopping → 没了
		t.Fatal(n)
	}
	if _, err := m.Get(ctx, sb.ID); err == nil || m.Len() != 0 {
		t.Fatal("应该被清理掉了")
	}
	// 用户删除的也一样
	sb2, _ := m.Create(ctx, valid())
	m.Tick()
	m.Delete(ctx, sb2.ID)
	if n := m.Tick(); n != 1 || m.Len() != 0 {
		t.Fatal(n, m.Len())
	}
}

func TestNewUUIDIsAVersion4UUIDAndAValidID(t *testing.T) {
	seen := map[string]bool{}
	for i := 0; i < 1000; i++ {
		id := newUUID()
		if len(id) != 36 || id[8] != '-' || id[13] != '-' || id[18] != '-' || id[23] != '-' || id[14] != '4' || !ValidID(id) {
			t.Fatalf("%q", id)
		}
		if c := id[19]; c != '8' && c != '9' && c != 'a' && c != 'b' {
			t.Fatalf("variant 位不对: %q", id)
		}
		if seen[id] {
			t.Fatal("duplicate", id)
		}
		seen[id] = true
	}
}
```

**新建 `server/servertest/servertest.go`**

```go
// Package servertest 是 server.Service 的契约测试：任何实现（内存的、Kubernetes 的……）提供一个工厂和一个"驱动"，
// 就能跑同一套行为检查。API 的行为由这些测试定义，而不是由某个运行时碰巧的行为定义。
package servertest

import (
	"context"
	"fmt"
	"net/http"
	"reflect"
	"sync"
	"testing"
	"time"

	"example.com/miniosb/server"
)

func ptrT any *T { return &v }

// ValidRequest 返回一个合法的创建请求，各个用例在它上面改一处。
func ValidRequest() server.CreateRequest {
	return server.CreateRequest{
		Image:          &server.ImageSpec{URI: "python:3.11"},
		Entrypoint:     []string{"python", "/app/main.py"},
		ResourceLimits: map[string]string{"cpu": "500m", "memory": "512Mi"},
		Timeout:        ptr(3600),
		Metadata:       map[string]string{"project": "apollo"},
	}
}

func wantErr(t *testing.T, err error, status int, code string) {
	t.Helper()
	e, ok := err.(*server.Error)
	if !ok {
		t.Fatalf("want *Error %d %s, got %v", status, code, err)
	}
	if e.Status != status || e.Code != code {
		t.Fatalf("got %d %s (%s), want %d %s", e.Status, e.Code, e.Message, status, code)
	}
}

type FakeClock struct {
	mu sync.Mutex
	t  time.Time
}

func NewClock() *FakeClock { return &FakeClock{t: time.Date(2030, 1, 1, 12, 0, 0, 0, time.UTC)} }

func (c *FakeClock) Now() time.Time {
	c.mu.Lock()
	defer c.mu.Unlock()
	return c.t
}

func (c *FakeClock) Advance(d time.Duration) {
	c.mu.Lock()
	c.t = c.t.Add(d)
	c.mu.Unlock()
}

// Driver 是"外部世界"：在真实的运行时里这些是控制器和 kubelet 干的事。
// 契约测试通过它推动沙箱的状态，任何 server.Service 实现只要提供一个 Driver 就能跑同一套测试。
//
// 驱动必须遵守状态机：对不在合适状态的沙箱，返回 409（server.CodeInvalidState）；沙箱不存在返回 404。
type Driver interface {
	Settle(id string) error                // 创建完成：Pending → Running
	Fail(id, reason, message string) error // 出错
	Finish(id string) error                // 清理完成：Stopping → 消失
	Expire() int                           // 把所有到了过期时间的活着的沙箱送去停止，返回数量
	EnsurePool(name string)                // 保证存在一个叫 name 的预热池（池模式的沙箱要引用它）
}

type env struct {
	svc   server.Service
	drv   Driver
	clock *FakeClock
	ctx   context.Context
}

func (e *env) create(t *testing.T, mod ...func(*server.CreateRequest)) *server.Sandbox {
	t.Helper()
	r := ValidRequest()
	for _, m := range mod {
		m(&r)
	}
	sb, err := e.svc.Create(e.ctx, r)
	if err != nil {
		t.Fatal(err)
	}
	return sb
}

func (e *env) get(t *testing.T, id string) *server.Sandbox {
	t.Helper()
	sb, err := e.svc.Get(e.ctx, id)
	if err != nil {
		t.Fatal(err)
	}
	return sb
}

func (e *env) state(t *testing.T, id string) server.State {
	t.Helper()
	return e.get(t, id).Status.State
}

func (e *env) running(t *testing.T, mod ...func(*server.CreateRequest)) *server.Sandbox {
	t.Helper()
	sb := e.create(t, mod...)
	if err := e.drv.Settle(sb.ID); err != nil {
		t.Fatal(err)
	}
	return e.get(t, sb.ID)
}

func withMeta(kv ...string) func(*server.CreateRequest) {
	return func(r *server.CreateRequest) {
		r.Metadata = map[string]string{}
		for i := 0; i < len(kv); i += 2 {
			r.Metadata[kv[i]] = kv[i+1]
		}
	}
}

func ids(items []server.Sandbox) []string {
	out := make([]string, len(items))
	for i := range items {
		out[i] = items[i].ID
	}
	return out
}

func isErr(t *testing.T, err error, status int, code string) {
	t.Helper()
	wantErr(t, err, status, code)
}

// RunServiceContract 是 server.Service 接口的契约：行为只由这些测试定义，而不是由某个实现定义。
func RunServiceContract(t *testing.T, mk func(t *testing.T, clk *FakeClock) (server.Service, Driver)) {
	t.Helper()
	run := func(name string, f func(t *testing.T, e *env)) {
		t.Run(name, func(t *testing.T) {
			clk := NewClock()
			svc, drv := mk(t, clk)
			f(t, &env{svc: svc, drv: drv, clock: clk, ctx: context.Background()})
		})
	}

	run("创建：Pending、时间戳、过期时间", func(t *testing.T, e *env) {
		sb := e.create(t, func(r *server.CreateRequest) { r.Timeout = ptr(3600) })
		now := e.clock.Now()
		if sb.Status.State != server.StatePending || sb.Status.Reason == "" || sb.Status.LastTransitionAt == nil || !sb.Status.LastTransitionAt.Equal(now) {
			t.Fatalf("%+v", sb.Status)
		}
		if !sb.CreatedAt.Equal(now) || sb.ExpiresAt == nil || !sb.ExpiresAt.Equal(now.Add(time.Hour)) {
			t.Fatalf("createdAt %v expiresAt %v", sb.CreatedAt, sb.ExpiresAt)
		}
		if !server.ValidID(sb.ID) {
			t.Fatal(sb.ID)
		}
		if !reflect.DeepEqual(sb.Entrypoint, []string{"python", "/app/main.py"}) || sb.Metadata["project"] != "apollo" || sb.Image == nil || sb.Image.URI != "python:3.11" {
			t.Fatalf("%+v", sb)
		}
		if got := e.get(t, sb.ID); !reflect.DeepEqual(got, sb) {
			t.Fatalf("创建返回的和随后读到的不一样:\n%+v\n%+v", sb, got)
		}
	})

	run("创建：没有 timeout 就不过期；池模式的默认入口", func(t *testing.T, e *env) {
		sb := e.create(t, func(r *server.CreateRequest) { r.Timeout = nil })
		if sb.ExpiresAt != nil {
			t.Fatal(sb.ExpiresAt)
		}
		e.clock.Advance(1000 * time.Hour)
		if e.drv.Expire() != 0 || e.state(t, sb.ID) != server.StatePending {
			t.Fatal("不过期的沙箱不该被过期")
		}
		e.drv.EnsurePool("p")
		p := e.create(t, func(r *server.CreateRequest) {
			r.Image, r.ResourceLimits, r.Entrypoint, r.Extensions = nil, nil, nil, map[string]string{server.ExtPoolRef: "p"}
		})
		if !reflect.DeepEqual(p.Entrypoint, server.DefaultEntrypoint) || p.Image != nil {
			t.Fatalf("%+v", p)
		}
		p.Entrypoint[0] = "changed"
		if server.DefaultEntrypoint[0] != "tail" {
			t.Fatal("默认入口被调用方改掉了：返回的必须是副本")
		}
	})

	run("创建：ID 互不相同", func(t *testing.T, e *env) {
		seen := map[string]bool{}
		for i := 0; i < 300; i++ {
			id := e.create(t).ID
			if seen[id] {
				t.Fatalf("重复的 ID %s", id)
			}
			seen[id] = true
		}
	})

	run("读取：不存在是 404；返回的是副本", func(t *testing.T, e *env) {
		_, err := e.svc.Get(e.ctx, "nope")
		isErr(t, err, http.StatusNotFound, server.CodeNotFound)
		sb := e.create(t, withMeta("a", "1"))
		got := e.get(t, sb.ID)
		got.Metadata["a"] = "changed"
		got.Entrypoint[0] = "changed"
		got.Status.State = server.StateFailed
		got.ExpiresAt = nil
		again := e.get(t, sb.ID)
		if again.Metadata["a"] != "1" || again.Entrypoint[0] != "python" || again.Status.State != server.StatePending || again.ExpiresAt == nil {
			t.Fatalf("调用方的修改漏进了 server.Service: %+v", again)
		}
		sb.Metadata["a"] = "changed"
		if e.get(t, sb.ID).Metadata["a"] != "1" {
			t.Fatal("Create 返回的也必须是副本")
		}
	})

	run("列表：按创建先后，分页，总数", func(t *testing.T, e *env) {
		var want []string
		for i := 0; i < 7; i++ {
			want = append(want, e.create(t).ID)
			e.clock.Advance(time.Millisecond) // 创建时间戳互不相同。同一时刻创建的沙箱之间的顺序，契约不作要求
		}
		page := func(p, size int) ([]string, int) {
			items, total, err := e.svc.List(e.ctx, server.ListQuery{Page: p, PageSize: size})
			if err != nil {
				t.Fatal(err)
			}
			if items == nil {
				t.Fatal("没有结果也要是空切片而不是 nil——JSON 里是 [] 而不是 null")
			}
			return ids(items), total
		}
		if got, total := page(1, 3); !reflect.DeepEqual(got, want[0:3]) || total != 7 {
			t.Fatal(got, total)
		}
		if got, _ := page(2, 3); !reflect.DeepEqual(got, want[3:6]) {
			t.Fatal(got)
		}
		if got, _ := page(3, 3); !reflect.DeepEqual(got, want[6:7]) {
			t.Fatal(got)
		}
		if got, total := page(4, 3); len(got) != 0 || total != 7 {
			t.Fatal(got, total)
		}
		if got, _ := page(1, 200); !reflect.DeepEqual(got, want) {
			t.Fatal(got)
		}
		if got, total := page(999_999_999, 200); len(got) != 0 || total != 7 {
			t.Fatal("很大的页码不能溢出", got, total)
		}
		// 新创建的追加在最后：已经翻过的页不会因此变化
		extra := e.create(t).ID
		e.clock.Advance(time.Millisecond)
		if got, _ := page(1, 3); !reflect.DeepEqual(got, want[0:3]) {
			t.Fatal(got)
		}
		if got, _ := page(3, 3); !reflect.DeepEqual(got, []string{want[6], extra}) {
			t.Fatal(got)
		}
		items, _, _ := e.svc.List(e.ctx, server.ListQuery{Page: 1, PageSize: 1})
		items[0].Metadata = map[string]string{"x": "y"}
		if again, _, _ := e.svc.List(e.ctx, server.ListQuery{Page: 1, PageSize: 1}); again[0].Metadata["x"] != "" {
			t.Fatal("列表返回的也必须是副本")
		}
	})

	run("列表：空表", func(t *testing.T, e *env) {
		items, total, err := e.svc.List(e.ctx, server.ListQuery{Page: 1, PageSize: 20})
		if err != nil || items == nil || len(items) != 0 || total != 0 {
			t.Fatal(items, total, err)
		}
	})

	run("列表：按状态过滤（多个是或，不分大小写）", func(t *testing.T, e *env) {
		a := e.create(t)
		e.clock.Advance(time.Millisecond) // 列表按创建时间排序；下面比较的是有序的结果，所以创建时间要互不相同
		b := e.running(t)
		e.clock.Advance(time.Millisecond)
		c := e.running(t)
		if err := e.svc.Delete(e.ctx, c.ID); err != nil {
			t.Fatal(err)
		}
		list := func(states ...string) []string {
			items, _, err := e.svc.List(e.ctx, server.ListQuery{States: states, Page: 1, PageSize: 50})
			if err != nil {
				t.Fatal(err)
			}
			return ids(items)
		}
		if got := list("Pending"); !reflect.DeepEqual(got, []string{a.ID}) {
			t.Fatal(got)
		}
		if got := list("running"); !reflect.DeepEqual(got, []string{b.ID}) {
			t.Fatal("状态名不分大小写", got)
		}
		if got := list("PENDING", "Stopping"); !reflect.DeepEqual(got, []string{a.ID, c.ID}) {
			t.Fatal(got)
		}
		if got := list("Hibernating"); len(got) != 0 {
			t.Fatal("不认识的状态：没有匹配，不是错误", got)
		}
		if got := list(); len(got) != 3 {
			t.Fatal(got)
		}
		if _, total, _ := e.svc.List(e.ctx, server.ListQuery{States: []string{"Running"}, Page: 1, PageSize: 1}); total != 1 {
			t.Fatal("total 是过滤之后的总数", total)
		}
	})

	run("列表：按 metadata 过滤（全部相等才算）", func(t *testing.T, e *env) {
		a := e.create(t, withMeta("project", "apollo", "team", "ml"))
		b := e.create(t, withMeta("project", "apollo", "team", "infra"))
		c := e.create(t, withMeta("project", "gemini"))
		e.create(t) // 默认只有 project=apollo（ValidRequest() 里的）——下面要排除它
		d := e.create(t, func(r *server.CreateRequest) { r.Metadata = nil })
		list := func(kv map[string]string) []string {
			items, _, _ := e.svc.List(e.ctx, server.ListQuery{Metadata: kv, Page: 1, PageSize: 50})
			return ids(items)
		}
		if got := list(map[string]string{"team": "ml"}); !reflect.DeepEqual(got, []string{a.ID}) {
			t.Fatal(got)
		}
		if got := list(map[string]string{"project": "apollo", "team": "infra"}); !reflect.DeepEqual(got, []string{b.ID}) {
			t.Fatal(got)
		}
		if got := list(map[string]string{"project": "apollo", "team": "none"}); len(got) != 0 {
			t.Fatal(got)
		}
		if got := list(map[string]string{"project": "gemini"}); !reflect.DeepEqual(got, []string{c.ID}) {
			t.Fatal(got)
		}
		if got := list(map[string]string{"team": ""}); len(got) != 0 {
			t.Fatal("键不存在不等于值为空", got)
		}
		if got := list(nil); len(got) != 5 {
			t.Fatal(got)
		}
		// 过滤条件来自查询串，是不可信的输入。下面这些如果被当成选择器语法，会变成"取反"、"多个条件"或"只要有这个键"。
		for _, hostile := range []map[string]string{
			{"team!": "ml"},                   // 拼成 team!=ml：取反
			{"team": "ml,project=apollo"},     // 拼成两个条件
			{"team": "ml,project"},            // "只要有这个键"
			{"team=ml,project": "apollo"},     // 键里藏等号
			{"project": "apollo,team!=other"}, // 值里藏取反
			{"project in (apollo)": ""},       // 集合语法
		} {
			if got := list(hostile); len(got) != 0 {
				t.Errorf("%v 不该匹配任何沙箱（按字面值比较），得到 %v", hostile, got)
			}
		}
		_ = d
		// 状态 + metadata 是"与"
		e.drv.Settle(a.ID)
		items, _, _ := e.svc.List(e.ctx, server.ListQuery{States: []string{"Running"}, Metadata: map[string]string{"project": "apollo"}, Page: 1, PageSize: 50})
		if got := ids(items); !reflect.DeepEqual(got, []string{a.ID}) {
			t.Fatal(got)
		}
	})

	run("删除：先 Stopping，清理完才 404；幂等", func(t *testing.T, e *env) {
		sb := e.running(t)
		if err := e.svc.Delete(e.ctx, sb.ID); err != nil {
			t.Fatal(err)
		}
		got := e.get(t, sb.ID)
		if got.Status.State != server.StateStopping || got.Status.Reason != "user_delete" || got.Status.LastTransitionAt == nil {
			t.Fatalf("%+v", got.Status)
		}
		e.clock.Advance(time.Minute)
		if err := e.svc.Delete(e.ctx, sb.ID); err != nil { // 再删一次：幂等
			t.Fatal(err)
		}
		if again := e.get(t, sb.ID); !again.Status.LastTransitionAt.Equal(*got.Status.LastTransitionAt) {
			t.Fatal("重复删除不该重置状态的迁移时间")
		}
		if items, _, _ := e.svc.List(e.ctx, server.ListQuery{Page: 1, PageSize: 10}); len(items) != 1 {
			t.Fatal("Stopping 的沙箱在列表里仍然可见")
		}
		if err := e.drv.Finish(sb.ID); err != nil {
			t.Fatal(err)
		}
		_, err := e.svc.Get(e.ctx, sb.ID)
		isErr(t, err, 404, server.CodeNotFound)
		isErr(t, e.svc.Delete(e.ctx, sb.ID), 404, server.CodeNotFound)
		if items, total, _ := e.svc.List(e.ctx, server.ListQuery{Page: 1, PageSize: 10}); len(items) != 0 || total != 0 {
			t.Fatal(items)
		}
		isErr(t, e.svc.Delete(e.ctx, "never-existed"), 404, server.CodeNotFound)
	})

	run("删除：Pending 和 Failed 的沙箱也能删", func(t *testing.T, e *env) {
		p := e.create(t)
		if err := e.svc.Delete(e.ctx, p.ID); err != nil {
			t.Fatal(err)
		}
		f := e.create(t)
		if err := e.drv.Fail(f.ID, "provision_timeout", "no capacity"); err != nil {
			t.Fatal(err)
		}
		if got := e.get(t, f.ID); got.Status.State != server.StateFailed || got.Status.Reason != "provision_timeout" || got.Status.Message != "no capacity" {
			t.Fatalf("%+v", got.Status)
		}
		if err := e.svc.Delete(e.ctx, f.ID); err != nil {
			t.Fatal(err)
		}
		if e.state(t, p.ID) != server.StateStopping || e.state(t, f.ID) != server.StateStopping {
			t.Fatal("两个都该在 Stopping")
		}
	})

	run("外部事件遵守状态机", func(t *testing.T, e *env) {
		sb := e.create(t)
		isErr(t, e.drv.Finish(sb.ID), 409, server.CodeInvalidState) // 不能跳过 Stopping
		if err := e.drv.Settle(sb.ID); err != nil {
			t.Fatal(err)
		}
		isErr(t, e.drv.Settle(sb.ID), 409, server.CodeInvalidState) // 已经是 Running
		e.svc.Delete(e.ctx, sb.ID)
		isErr(t, e.drv.Settle(sb.ID), 409, server.CodeInvalidState) // 已经在删了，不能"复活"
		isErr(t, e.drv.Fail(sb.ID, "x", "y"), 409, server.CodeInvalidState)
		if e.state(t, sb.ID) != server.StateStopping {
			t.Fatal("非法迁移不能改变状态")
		}
		e.drv.Finish(sb.ID)
		isErr(t, e.drv.Settle(sb.ID), 404, server.CodeNotFound)
		isErr(t, e.drv.Finish(sb.ID), 404, server.CodeNotFound)
		isErr(t, e.drv.Fail(sb.ID, "x", "y"), 404, server.CodeNotFound)
	})

	run("metadata：merge patch 的每条规则", func(t *testing.T, e *env) {
		sb := e.running(t, withMeta("keep", "1", "change", "old", "drop", "x"))
		got, err := e.svc.PatchMetadata(e.ctx, sb.ID, map[string]*string{"change": ptr("new"), "drop": nil, "add": ptr("v"), "ghost": nil})
		if err != nil {
			t.Fatal(err)
		}
		want := map[string]string{"keep": "1", "change": "new", "add": "v"}
		if !reflect.DeepEqual(got.Metadata, want) {
			t.Fatalf("%v", got.Metadata)
		}
		if !reflect.DeepEqual(e.get(t, sb.ID).Metadata, want) {
			t.Fatal("没有持久化")
		}
		// 空补丁：不变
		got, err = e.svc.PatchMetadata(e.ctx, sb.ID, map[string]*string{})
		if err != nil || !reflect.DeepEqual(got.Metadata, want) {
			t.Fatal(got, err)
		}
		// 值为空串是值，不是删除
		got, _ = e.svc.PatchMetadata(e.ctx, sb.ID, map[string]*string{"keep": ptr("")})
		if v, ok := got.Metadata["keep"]; !ok || v != "" {
			t.Fatalf("%v", got.Metadata)
		}
		// 全删光
		got, _ = e.svc.PatchMetadata(e.ctx, sb.ID, map[string]*string{"keep": nil, "change": nil, "add": nil})
		if len(got.Metadata) != 0 {
			t.Fatalf("%v", got.Metadata)
		}
		// 补丁的 map 之后被调用方改动，不影响已存的
		p := map[string]*string{"k": ptr("v1")}
		e.svc.PatchMetadata(e.ctx, sb.ID, p)
		*p["k"] = "v2"
		if e.get(t, sb.ID).Metadata["k"] != "v1" {
			t.Fatal("补丁里的指针漏进了存储")
		}
		// 合并之后超过 64 个键
		big := map[string]*string{}
		for i := 0; i < 64; i++ {
			big[fmt.Sprintf("k%d", i)] = ptr("v")
		}
		_, err = e.svc.PatchMetadata(e.ctx, sb.ID, big) // 已有 k，64 个新的 = 65
		isErr(t, err, 400, server.CodeInvalidMetadata)
		if _, ok := e.get(t, sb.ID).Metadata["k0"]; ok {
			t.Fatal("失败的补丁不能留下一半")
		}
	})

	run("metadata：只对活着的沙箱；不存在是 404", func(t *testing.T, e *env) {
		_, err := e.svc.PatchMetadata(e.ctx, "nope", map[string]*string{"a": ptr("1")})
		isErr(t, err, 404, server.CodeNotFound)
		stopping := e.running(t)
		e.svc.Delete(e.ctx, stopping.ID)
		_, err = e.svc.PatchMetadata(e.ctx, stopping.ID, map[string]*string{"a": ptr("1")})
		isErr(t, err, 409, server.CodeInvalidState)
		failed := e.create(t)
		e.drv.Fail(failed.ID, "x", "y")
		_, err = e.svc.PatchMetadata(e.ctx, failed.ID, map[string]*string{"a": ptr("1")})
		isErr(t, err, 409, server.CodeInvalidState)
		pending := e.create(t)
		if _, err := e.svc.PatchMetadata(e.ctx, pending.ID, map[string]*string{"a": ptr("1")}); err != nil {
			t.Fatal("Pending 的沙箱是活着的:", err)
		}
	})

	run("续期：绝对时间，可延长也可缩短", func(t *testing.T, e *env) {
		sb := e.running(t, func(r *server.CreateRequest) { r.Timeout = ptr(3600) })
		now := e.clock.Now()
		longer := now.Add(5 * time.Hour)
		got, err := e.svc.Renew(e.ctx, sb.ID, longer)
		if err != nil || !got.Equal(longer) || !e.get(t, sb.ID).ExpiresAt.Equal(longer) {
			t.Fatal(got, err)
		}
		shorter := now.Add(2 * time.Minute)
		got, err = e.svc.Renew(e.ctx, sb.ID, shorter)
		if err != nil || !got.Equal(shorter) || !e.get(t, sb.ID).ExpiresAt.Equal(shorter) {
			t.Fatal("续期可以缩短:", got, err)
		}
		got, _ = e.svc.Renew(e.ctx, sb.ID, shorter) // 相同的值：幂等
		if !got.Equal(shorter) {
			t.Fatal(got)
		}
		cst := time.FixedZone("CST", 8*3600)
		got, _ = e.svc.Renew(e.ctx, sb.ID, longer.In(cst))
		if got.Location() != time.UTC || !e.get(t, sb.ID).ExpiresAt.Equal(longer) || e.get(t, sb.ID).ExpiresAt.Location() != time.UTC {
			t.Fatal("过期时间统一用 UTC", got.Location())
		}
		// 不过期的沙箱也能设置过期时间
		forever := e.running(t, func(r *server.CreateRequest) { r.Timeout = nil })
		if _, err := e.svc.Renew(e.ctx, forever.ID, now.Add(time.Hour)); err != nil || e.get(t, forever.ID).ExpiresAt == nil {
			t.Fatal(err)
		}
	})

	run("续期：只对活着的沙箱；不存在是 404", func(t *testing.T, e *env) {
		future := e.clock.Now().Add(time.Hour)
		_, err := e.svc.Renew(e.ctx, "nope", future)
		isErr(t, err, 404, server.CodeNotFound)
		s := e.running(t)
		e.svc.Delete(e.ctx, s.ID)
		before := e.get(t, s.ID).ExpiresAt
		_, err = e.svc.Renew(e.ctx, s.ID, future.Add(time.Hour))
		isErr(t, err, 409, server.CodeInvalidState)
		if !e.get(t, s.ID).ExpiresAt.Equal(*before) {
			t.Fatal("被拒绝的续期不能改变过期时间")
		}
		f := e.create(t)
		e.drv.Fail(f.ID, "x", "y")
		_, err = e.svc.Renew(e.ctx, f.ID, future)
		isErr(t, err, 409, server.CodeInvalidState)
	})

	run("过期：到点（含）才算", func(t *testing.T, e *env) {
		sb := e.running(t, func(r *server.CreateRequest) { r.Timeout = ptr(100) })
		e.clock.Advance(100*time.Second - time.Nanosecond)
		if n := e.drv.Expire(); n != 0 || e.state(t, sb.ID) != server.StateRunning {
			t.Fatal("还差 1ns")
		}
		e.clock.Advance(time.Nanosecond) // 正好到点
		if n := e.drv.Expire(); n != 1 {
			t.Fatal(n)
		}
		got := e.get(t, sb.ID)
		if got.Status.State != server.StateStopping || got.Status.Reason != "ttl_expiry" {
			t.Fatalf("%+v", got.Status)
		}
		if n := e.drv.Expire(); n != 0 {
			t.Fatal("已经在 Stopping 的不再算", n)
		}
	})

	run("过期：续期把它救回来；失败的、已在停止的不动", func(t *testing.T, e *env) {
		saved := e.running(t, func(r *server.CreateRequest) { r.Timeout = ptr(100) })
		doomed := e.running(t, func(r *server.CreateRequest) { r.Timeout = ptr(100) })
		failed := e.create(t, func(r *server.CreateRequest) { r.Timeout = ptr(100) })
		e.drv.Fail(failed.ID, "x", "y")
		e.clock.Advance(50 * time.Second)
		if _, err := e.svc.Renew(e.ctx, saved.ID, e.clock.Now().Add(time.Hour)); err != nil {
			t.Fatal(err)
		}
		e.clock.Advance(60 * time.Second)
		if n := e.drv.Expire(); n != 1 {
			t.Fatalf("只有 doomed 到期: %d", n)
		}
		if e.state(t, saved.ID) != server.StateRunning || e.state(t, doomed.ID) != server.StateStopping || e.state(t, failed.ID) != server.StateFailed {
			t.Fatal(e.state(t, saved.ID), e.state(t, doomed.ID), e.state(t, failed.ID))
		}
	})

	run("并发：创建、删除、列表、改 metadata、续期同时进行", func(t *testing.T, e *env) {
		const N = 40
		var wg sync.WaitGroup
		created := make(chan string, N)
		for i := 0; i < N; i++ {
			wg.Add(1)
			go func(i int) {
				defer wg.Done()
				sb, err := e.svc.Create(e.ctx, func() server.CreateRequest {
					r := ValidRequest()
					r.Metadata = map[string]string{"n": fmt.Sprint(i)}
					return r
				}())
				if err != nil {
					t.Error(err)
					return
				}
				created <- sb.ID
				e.drv.Settle(sb.ID)
				e.svc.PatchMetadata(e.ctx, sb.ID, map[string]*string{"x": ptr("y")})
				e.svc.Renew(e.ctx, sb.ID, e.clock.Now().Add(time.Hour))
				e.svc.List(e.ctx, server.ListQuery{Page: 1, PageSize: 10})
				if i%2 == 0 {
					e.svc.Delete(e.ctx, sb.ID)
					e.drv.Finish(sb.ID)
				}
			}(i)
		}
		wg.Wait()
		close(created)
		seen := map[string]bool{}
		for id := range created {
			if seen[id] {
				t.Fatalf("并发创建出了重复的 ID %s", id)
			}
			seen[id] = true
		}
		_, total, _ := e.svc.List(e.ctx, server.ListQuery{Page: 1, PageSize: 200})
		if total != N/2 {
			t.Fatalf("剩下 %d，应该是 %d", total, N/2)
		}
	})
}
```

**新建 `server/memory_contract_test.go`**

```go
package server_test

import (
	"testing"

	"example.com/miniosb/server"
	"example.com/miniosb/server/servertest"
)

// memDriver 把 *server.Memory 的"外部世界"接口适配成契约要的 Driver。
// 内存实现没有"预热池是否存在"这回事（池模式只是记下引用），所以 EnsurePool 什么也不做。
type memDriver struct{ *server.Memory }

func (memDriver) EnsurePool(string) {}

func TestMemoryHonoursTheServiceContract(t *testing.T) {
	servertest.RunServiceContract(t, func(t *testing.T, clk *servertest.FakeClock) (server.Service, servertest.Driver) {
		m := server.NewMemory(server.MemoryOptions{Now: clk.Now})
		return m, memDriver{m}
	})
}
```

**修改 `server/errors.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	CodeInternal         = "SANDBOX::INTERNAL_ERROR"
```

新：

```go
	CodeInternal         = "SANDBOX::INTERNAL_ERROR"
	CodeUnavailable      = "SANDBOX::SERVICE_UNAVAILABLE" // 依赖的后端（Kubernetes apiserver）暂时不可用；带 Retry-After，客户端可以重试
```

**修改 `server/memory.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
// newUUID 生成 UUID v4（小写，带连字符，36 字符）。它同时是合法的 DNS label，可以直接放进主机名。
func newUUID() string {
```

新：

```go
// NewUUID 是 newUUID 的导出版本：别的 Service 实现（server/k8s）用同样的 ID 格式。
func NewUUID() string { return newUUID() }

// newUUID 生成 UUID v4（小写，带连字符，36 字符）。它同时是合法的 DNS label，可以直接放进主机名。
func newUUID() string {
```

运行：

```bash
gofmt -l server/; go vet ./server/... && go test -race -count=3 ./server/... 2>&1 | tail -6
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/server	1.905s
?   	example.com/miniosb/server/servertest	[no test files]
```

内存实现通过了搬迁后的契约（含新增的敌意过滤）。两处对 `server` 包的小改动：新增错误码 `SANDBOX::SERVICE_UNAVAILABLE`（后端暂时不可用，带 `Retry-After`），以及导出 `NewUUID`（别的实现用同样的 ID 格式）。

## 第 2 步：映射——纯函数，不碰网络

`mapping.go` 只有三个函数：`Build`（请求 → 对象）、`StatusOf`/`ToSandbox`（对象 → 沙箱）、`selector`（过滤 → 选择器）。把它们和"怎么调 apiserver"分开，是为了能不启动任何东西就把映射的每一条规则测到。

几个细节值得停下来看：

**数量换算用 `big.Rat`。** `"500m"`、`"1.5Gi"`、`"0.0004"`……浮点数会把 `0.1Gi` 算偏，而且 `float64` 转 `int64` 在越界时行为没有定义。有理数是精确的，取整方向由我们决定：**向上**——资源请求宁可多要不能少要，`500.5m` 个核按 `501m` 算。`m` 是"千分之一"，不是"兆"（`M` 才是）；`100m` 内存是 0.1 字节，向上取整到 1 MiB。上限（1000 核、16 TiB）、长度（40 字符）、零值都在换算之前/之后挡住——`9999999999999E` 这种写法能让一个朴素实现在乘法里溢出。

**只认 cpu 和 memory。** `nvidia.com/gpu: 1` 如果被悄悄丢掉，用户会得到一个没有 GPU 的沙箱，而他以为有。miniosb 的调度器只看这两项，所以其它的明确 400 `API_NOT_SUPPORTED`。

**`validLabel` 是唯一的规则。** 创建、改 metadata、过滤三条路径面对的是同一种风险（保留前缀 + 标签语法），所以只有一个函数，不是三份各写各的。

**`StatusOf` 对脏数据宽容：** status 解不开就当没有（显示 Pending），而不是让整个请求失败。`ToSandbox` 在 spec 解不开时返回"不是我们的"——它比一个 500 更安全：不可见，但不会拖垮列表。

**新建 `server/k8s/mapping.go`**

```go
// Package k8s 是 server.Service 的 Kubernetes 实现：一个沙箱 = 一个 BatchSandbox（副本数 1）。
//
// 这个包只做三件事，而且都是纯映射：
//
//	Build      CreateRequest → BatchSandbox（创建时）
//	StatusOf   BatchSandbox  → 沙箱状态（读取时）
//	selector   ListQuery     → 标签选择器（过滤下推到 apiserver）
//
// 状态**不存**：它每一次都从 BatchSandbox 的现状算出来。存一份"状态"就多了一个会和现实不一致的副本。
package k8s

import (
	"encoding/json"
	"fmt"
	"math"
	"math/big"
	"regexp"
	"sort"
	"strings"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/server"
)

// 打在 BatchSandbox 上的标签和注解。都在保留前缀 opensandbox.io/ 下：用户的 metadata 不能使用这个前缀（O.27 已经拒绝），
// 所以用户的数据永远不会和这些撞上。
const (
	// LabelID 标记"这是 OpenSandbox 的沙箱"，值是沙箱 ID（= BatchSandbox 的名字）。
	// 没有它的 BatchSandbox 是别人的东西：不可见，也不可碰。
	LabelID = "opensandbox.io/id"

	AnnImage      = "opensandbox.io/image"      // JSON：ImageSpec，**不含 auth**
	AnnPlatform   = "opensandbox.io/platform"   // JSON：PlatformSpec
	AnnEntrypoint = "opensandbox.io/entrypoint" // JSON：字符串数组
	AnnExtensions = "opensandbox.io/extensions" // JSON：对象
	// AnnRenewExtend 是 O.26 里 ingress 读的那个注解。这里的字符串必须和 ingress.AnnotationRenewExtend 完全一致——测试里对照。
	AnnRenewExtend = "opensandbox.io/access-renew-extend-seconds"

	// ContainerName 是沙箱容器在 Pod 模板里的名字。
	ContainerName = "sandbox"

	LabelOS   = "kubernetes.io/os"
	LabelArch = "kubernetes.io/arch"
)

// 资源上限：数量表达式可以写得极大（"9999999999999E"），换算成整数之前先挡住。
const (
	maxCPUMillis  = 1_000_000 // 1000 核
	maxMemoryMB   = 16 << 20  // 16 TiB
	maxQuantity   = 40        // 数量表达式的最大长度
	annotationMax = 256 << 10 // 单个注解的上限（apiserver 没有限制，我们自己有）
)

var quantityRE = regexp.MustCompile(`^([0-9]+(\.[0-9]+)?|\.[0-9]+)(m|k|M|G|T|P|E|Ki|Mi|Gi|Ti|Pi|Ei)?$`)

// unit 是 Kubernetes 数量后缀的倍数。注意 "m" 是"千分之一"，不是"兆"（"M" 才是）。
var unit = map[string]*big.Rat{
	"":   big.NewRat(1, 1),
	"m":  big.NewRat(1, 1000),
	"k":  big.NewRat(1000, 1),
	"M":  big.NewRat(1_000_000, 1),
	"G":  big.NewRat(1_000_000_000, 1),
	"T":  big.NewRat(1_000_000_000_000, 1),
	"P":  big.NewRat(1_000_000_000_000_000, 1),
	"E":  new(big.Rat).SetInt(new(big.Int).Exp(big.NewInt(10), big.NewInt(18), nil)),
	"Ki": big.NewRat(1<<10, 1),
	"Mi": big.NewRat(1<<20, 1),
	"Gi": big.NewRat(1<<30, 1),
	"Ti": big.NewRat(1<<40, 1),
	"Pi": big.NewRat(1<<50, 1),
	"Ei": new(big.Rat).SetInt(new(big.Int).Lsh(big.NewInt(1), 60)),
}

// parseQuantity 把 "500m"、"1.5"、"512Mi" 解析成精确的有理数。用 big.Rat：浮点数会把 "0.1Gi" 这类值算偏，
// 而且 float64 到 int64 的转换在越界时的行为没有定义。
func parseQuantity(q string) (*big.Rat, error) {
	if len(q) > maxQuantity || !quantityRE.MatchString(q) {
		return nil, fmt.Errorf("%q is not a valid quantity", q)
	}
	i := strings.IndexFunc(q, func(r rune) bool { return (r < '0' || r > '9') && r != '.' })
	num, suffix := q, ""
	if i >= 0 {
		num, suffix = q[:i], q[i:]
	}
	r, ok := new(big.Rat).SetString(num)
	if !ok {
		return nil, fmt.Errorf("%q is not a valid quantity", q)
	}
	return r.Mul(r, unit[suffix]), nil
}

// ceilInt 向上取整。资源请求宁可多要不能少要：500.5m 个核按 501m 算，调度器据此保证有这么多。
func ceilInt(r *big.Rat) *big.Int {
	q, m := new(big.Int).DivMod(r.Num(), r.Denom(), new(big.Int))
	if m.Sign() > 0 {
		q.Add(q, big.NewInt(1))
	}
	return q
}

// CPUMillis：单位换算成毫核，向上取整，范围 [1, maxCPUMillis]。
func CPUMillis(q string) (int64, error) {
	r, err := parseQuantity(q)
	if err != nil {
		return 0, err
	}
	n := ceilInt(new(big.Rat).Mul(r, big.NewRat(1000, 1)))
	if n.Sign() <= 0 || !n.IsInt64() || n.Int64() > maxCPUMillis {
		return 0, fmt.Errorf("cpu %q must be between 1m and %d cores", q, maxCPUMillis/1000)
	}
	return n.Int64(), nil
}

// MemoryMB：字节换算成 MiB，向上取整，范围 [1, maxMemoryMB]。miniosb 的 ResourceList 以 MB（2^20 字节）为单位。
func MemoryMB(q string) (int64, error) {
	r, err := parseQuantity(q)
	if err != nil {
		return 0, err
	}
	n := ceilInt(new(big.Rat).Quo(r, big.NewRat(1<<20, 1)))
	if n.Sign() <= 0 || !n.IsInt64() || n.Int64() > maxMemoryMB {
		return 0, fmt.Errorf("memory %q must be between 1Mi and %dMi", q, maxMemoryMB)
	}
	return n.Int64(), nil
}

// requests 把 resourceLimits 翻译成 Pod 的资源请求。只认 cpu 和 memory：其它的（gpu……）miniosb 的调度器不认识，
// 悄悄丢掉等于"你要的 GPU 没给你"，所以明确拒绝。
func requests(limits map[string]string) (core.ResourceList, error) {
	var rl core.ResourceList
	for k, v := range limits {
		switch k {
		case "cpu":
			n, err := CPUMillis(v)
			if err != nil {
				return rl, server.BadRequest(server.CodeInvalidParameter, "resourceLimits: %v", err)
			}
			rl.CPUMillis = n
		case "memory":
			n, err := MemoryMB(v)
			if err != nil {
				return rl, server.BadRequest(server.CodeInvalidParameter, "resourceLimits: %v", err)
			}
			rl.MemoryMB = n
		default:
			return rl, server.BadRequest(server.CodeNotSupported, "resourceLimits[%q] is not supported: miniosb schedules cpu and memory only", k)
		}
	}
	return rl, nil
}

func annotation(v any) (string, error) {
	b, err := json.Marshal(v)
	if err != nil {
		return "", err
	}
	if len(b) > annotationMax {
		return "", server.BadRequest(server.CodeInvalidParameter, "request is too large to store")
	}
	return string(b), nil
}

// Build 把创建请求翻译成 BatchSandbox。id 同时是名字和 LabelID 的值。
//
// 镜像仓库的凭据（Image.Auth）**不写进对象**：BatchSandbox 谁都能读（kubectl get -o yaml、控制器的日志、备份），
// 凭据放进去就是把密码贴在了公告栏上。真正的实现应该把它放进一个 Secret 并引用；miniosb 没有容器运行时、不拉镜像，
// 所以根本用不上它——只是不存。
func Build(req server.CreateRequest, id, namespace string, now time.Time) (*api.Object, error) {
	ann := map[string]string{}
	if req.Image != nil {
		img := server.ImageSpec{URI: req.Image.URI} // 只拷 URI
		s, err := annotation(img)
		if err != nil {
			return nil, err
		}
		ann[AnnImage] = s
	}
	if req.Platform != nil {
		s, _ := annotation(req.Platform)
		ann[AnnPlatform] = s
	}
	if len(req.Extensions) > 0 {
		s, err := annotation(req.Extensions)
		if err != nil {
			return nil, err
		}
		ann[AnnExtensions] = s
	}
	if n := server.RenewExtend(&req); n > 0 {
		ann[AnnRenewExtend] = fmt.Sprint(n)
	}

	labels := map[string]string{LabelID: id}
	for k, v := range req.Metadata {
		// 校验已经在 handler 里做过；这里是第二道：保留前缀或非法的键绝不能写成标签，
		// 否则用户可以伪造 opensandbox.io/id，让别人的 BatchSandbox 变成"沙箱"。
		if !validLabel(k, &v) {
			return nil, server.BadRequest(server.CodeInvalidMetadata, "metadata %q is not a valid label", k)
		}
		labels[k] = v
	}

	one := 1
	spec := core.BatchSandboxSpec{Replicas: &one}
	if req.Timeout != nil {
		n := *req.Timeout
		if n < 0 || int64(n) > math.MaxInt64/int64(time.Second) {
			return nil, server.BadRequest(server.CodeInvalidParameter, "timeout %d is out of range", n)
		}
		t := now.UTC().Add(time.Duration(n) * time.Second)
		spec.ExpireTime = &t
	}

	entry := req.Entrypoint
	if pool := server.PoolRef(&req); pool != "" {
		if len(entry) > 0 {
			// 池里的 Pod 已经在跑了，要在里面执行入口命令得有"任务执行器"。miniosb 没有，明确说不支持，而不是收下却不执行。
			return nil, server.BadRequest(server.CodeNotSupported, "entrypoint is not supported together with extensions.%s: pooled pods are already running", server.ExtPoolRef)
		}
		spec.PoolRef = pool
		entry = server.DefaultEntrypoint
	} else {
		rl, err := requests(req.ResourceLimits)
		if err != nil {
			return nil, err
		}
		c := core.Container{Name: ContainerName, Command: append([]string(nil), entry...), Requests: rl}
		if len(req.Env) > 0 {
			c.Env = map[string]string{}
			for k, v := range req.Env {
				c.Env[k] = v
			}
		}
		ps := core.PodSpec{Containers: []core.Container{c}, RestartPolicy: core.RestartNever}
		if p := req.Platform; p != nil {
			ps.NodeSelector = map[string]string{LabelOS: p.OS, LabelArch: p.Arch}
		}
		spec.Template = &core.PodTemplate{Labels: map[string]string{LabelID: id}, Spec: ps}
	}
	es, err := annotation(entry)
	if err != nil {
		return nil, err
	}
	ann[AnnEntrypoint] = es

	raw, err := json.Marshal(spec)
	if err != nil {
		return nil, err
	}
	return &api.Object{
		Kind: core.BatchSandboxKind, APIVersion: core.BatchSandboxAPIVersion,
		Metadata: api.ObjectMeta{
			Name: id, Namespace: namespace, Labels: labels, Annotations: ann,
			// finalizer 由服务端在创建时就挂上：删除请求之后，对象会一直留到控制器确认 Pod 清理完，
			// 这段时间里状态是 Stopping，客户端看得见。不挂的话，一个还没被控制器处理过的沙箱（Pending）
			// 被删除时会立刻消失，没有 Stopping 阶段。
			Finalizers: []string{core.FinalizerPodCleanup},
		},
		Spec: raw,
	}, nil
}

// StatusOf 从 BatchSandbox 的现状算出沙箱状态。优先级从高到低：
//
//  1. 有 deletionTimestamp → Stopping。删除请求一旦被接受，别的一切都不重要了。
//  2. 控制器报告了失败（phase=Failed 或 PodFailed 条件为真）→ Failed。失败是粘性的。
//  3. 至少一个 Pod 就绪 → Running。
//  4. 否则 → Pending。
//
// 为什么 Stopping 排在 Failed 前面：一个失败的沙箱被删除之后，用户看到的应该是"正在删除"，而不是仍然显示"失败"
// ——否则 DELETE 之后状态没有任何变化，客户端会以为删除没生效而一直重试。
func StatusOf(o *api.Object) server.Status {
	var spec core.BatchSandboxSpec
	_ = o.DecodeSpec(&spec)
	var st core.BatchSandboxStatus
	_ = o.DecodeStatus(&st) // 解不开就当没有：显示 Pending 比整个请求失败好

	created := time.Time{}
	if o.Metadata.CreationTimestamp != nil {
		created = o.Metadata.CreationTimestamp.UTC()
	}
	at := func(t *time.Time, fallback time.Time) *time.Time {
		if t != nil {
			u := t.UTC()
			return &u
		}
		return &fallback
	}

	if d := o.Metadata.DeletionTimestamp; d != nil {
		reason, msg := "user_delete", "sandbox deletion requested"
		if e := spec.ExpireTime; e != nil && !e.After(*d) {
			reason, msg = "ttl_expiry", "sandbox expired"
		}
		return server.Status{State: server.StateStopping, Reason: reason, Message: msg, LastTransitionAt: at(d, created)}
	}
	if c := st.Condition(core.BatchCondPodFailed); (c != nil && c.Status == "True") || st.Phase == core.BatchPhaseFailed {
		reason, msg, when := "sandbox_failed", "sandbox failed", (*time.Time)(nil)
		if c != nil && c.Status == "True" {
			if c.Reason != "" {
				reason = c.Reason
			}
			if c.Message != "" {
				msg = c.Message
			}
			when = c.LastTransitionTime
		}
		return server.Status{State: server.StateFailed, Reason: reason, Message: msg, LastTransitionAt: at(when, created)}
	}
	if st.Ready >= 1 {
		var when *time.Time
		if c := st.Condition(core.BatchCondReady); c != nil && c.Status == "True" {
			when = c.LastTransitionTime
		}
		return server.Status{State: server.StateRunning, Reason: "sandbox_ready", Message: "sandbox is running", LastTransitionAt: at(when, created)}
	}
	return server.Status{State: server.StatePending, Reason: "sandbox_accepted", Message: "sandbox creation accepted", LastTransitionAt: at(nil, created)}
}

// ToSandbox 把 BatchSandbox 翻译成 API 里的沙箱。不是 OpenSandbox 创建的（没有 LabelID，或标签与名字不一致）返回 false。
//
// 注解损坏（被人手改坏了）不是错误：对应字段缺省，沙箱仍然可见、可删。读取方对脏数据要宽容——
// 否则一个坏注解就能让整个列表接口 500。
func ToSandbox(o *api.Object) (*server.Sandbox, bool) {
	id, ok := o.Metadata.Labels[LabelID]
	if !ok || id != o.Metadata.Name || !server.ValidID(id) {
		return nil, false
	}
	var spec core.BatchSandboxSpec
	if err := o.DecodeSpec(&spec); err != nil {
		return nil, false
	}
	sb := &server.Sandbox{ID: id, Status: StatusOf(o), Entrypoint: append([]string(nil), server.DefaultEntrypoint...)}
	if o.Metadata.CreationTimestamp != nil {
		sb.CreatedAt = o.Metadata.CreationTimestamp.UTC()
	}
	if e := spec.ExpireTime; e != nil {
		t := e.UTC()
		sb.ExpiresAt = &t
	}
	for k, v := range o.Metadata.Labels {
		if strings.HasPrefix(k, server.ReservedPrefix) {
			continue
		}
		if sb.Metadata == nil {
			sb.Metadata = map[string]string{}
		}
		sb.Metadata[k] = v
	}
	ann := o.Metadata.Annotations
	var img server.ImageSpec
	if json.Unmarshal([]byte(ann[AnnImage]), &img) == nil && img.URI != "" {
		img.Auth = nil // 就算有人手工写进了注解，也不往外给
		sb.Image = &img
	}
	var pf server.PlatformSpec
	if json.Unmarshal([]byte(ann[AnnPlatform]), &pf) == nil && pf.OS != "" {
		sb.Platform = &pf
	}
	var ext map[string]string
	if json.Unmarshal([]byte(ann[AnnExtensions]), &ext) == nil && len(ext) > 0 {
		sb.Extensions = ext
	}
	var ep []string
	if json.Unmarshal([]byte(ann[AnnEntrypoint]), &ep) == nil && len(ep) > 0 {
		sb.Entrypoint = ep
	}
	return sb, true
}

// validLabel 判断用户给的 metadata 键值能不能安全地当作标签写进 / 拼进选择器：
// 不在保留前缀下（否则可以伪造 opensandbox.io/id），键和值都符合标签语法。v 为 nil 表示只检查键（删除）。
// 创建、改 metadata、过滤三条路径都用它——它们面对的是同一种风险，规则不该各写一份。
func validLabel(k string, v *string) bool {
	if strings.HasPrefix(k, server.ReservedPrefix) || !server.ValidMetadataKey(k) {
		return false
	}
	return v == nil || server.ValidMetadataValue(*v)
}

// selector 把 ListQuery 的 metadata 过滤翻译成标签选择器。
//
// 过滤条件来自查询串，是不可信的输入。选择器是一种小语言（`a=b,c!=d,e`）：把用户给的键和值直接拼进去，
// `team!` = `ml` 会变成 `team!=ml`（取反），值里的逗号会变成第二个条件。所以拼接之前，键和值都必须先通过
// 标签语法的校验——合法的标签键值里不可能出现 `=`、`!`、`,`、空白。校验不过的条件不可能匹配任何沙箱
// （没有沙箱的标签长这样），直接返回 ok=false，调用方返回空列表，不去问 apiserver。
func selector(meta map[string]string) (sel string, ok bool) {
	parts := []string{LabelID}
	keys := make([]string, 0, len(meta))
	for k := range meta {
		keys = append(keys, k)
	}
	sort.Strings(keys)
	for _, k := range keys {
		v := meta[k]
		if !validLabel(k, &v) {
			return "", false
		}
		parts = append(parts, k+"="+v)
	}
	return strings.Join(parts, ","), true
}
```

## 第 3 步：Service——和 apiserver 对话

`Service` **没有任何自己的状态**，所有状态都在 apiserver 里，所以可以起任意多个实例、随时重启。每个方法都在 `RequestTimeout` 的总时限内执行（调用方传来一个没有截止时间的 context 时，卡住的 apiserver 不会拖死请求）。

**`get` 是所有路径的入口**：先过 `ValidID`（不可能存在的 ID 不去问 apiserver，也避免把 `../x` 之类塞进 URL），再取对象，再 `ToSandbox`——不是我们的对象在这里就变成 404。后面的 Delete / PatchMetadata / Renew 全都经过它，所以"别人的对象碰不到"只需要在一个地方成立。

**写操作的形状：**

- `Delete`：先读。已经在 Stopping 就直接返回，**不发请求**（所以不会动 `deletionTimestamp`，"重复删除不重置迁移时间"）。否则带 UID 前置条件删除；冲突（对象在读和删之间被换成了同名的新对象）就重读。
- `PatchMetadata` / `Renew`：读 → 检查 `Live()` → 算出补丁 → 带 `resourceVersion` 的 merge patch。冲突重读重算，最多 5 次，之后 503。metadata 的补丁**只包含真正变化的键**，没有变化就不写——这样两个并发写者改不同的键不会互相覆盖，也不会产生无意义的版本号。
- `Create`：先查池（不存在 404 `POOL_NOT_FOUND`，不留下半个沙箱）；`AlreadyExists`（128 位随机数撞了，或者生成器坏了）是 500，**绝不覆盖**。

**`translate` 是错误分类的唯一出口。** 它也是"错误文本不原样发给客户端"的执行点：集群的错误里有内部字段名、地址，客户端只会看到固定的措辞，细节进日志。

**新建 `server/k8s/service.go`**

```go
package k8s

import (
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"log/slog"
	"net/http"
	"sort"
	"strings"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/client"
	"example.com/miniosb/server"
)

// maxAttempts：读-改-写遇到冲突时最多重试几次。
const maxAttempts = 5

// Options 配置 Service。
type Options struct {
	Client    *client.Client
	Namespace string           // 沙箱所在的命名空间，默认 "default"
	Now       func() time.Time // 默认 time.Now。只用来算过期时间；创建时间由 apiserver 盖章
	NewID     func() string    // 默认随机 UUID v4
	// RequestTimeout 是一次 API 调用（包括重试）的总时限，默认 10 秒。
	// 请求的 context 已经有取消和截止时间；这是再加一道保险——调用方传来一个没有截止时间的 context 时，apiserver 卡住不会拖死这个请求。
	RequestTimeout time.Duration
	Logger         *slog.Logger
}

// Service 是 server.Service 的 Kubernetes 实现。它没有任何自己的状态——所有状态都在 apiserver 里，
// 所以可以起任意多个实例，随时重启。
type Service struct {
	opt   Options
	boxes *client.Resource
	pools *client.Resource
	log   *slog.Logger
}

var _ server.Service = (*Service)(nil)

// New 创建 Service。
func New(opt Options) (*Service, error) {
	if opt.Client == nil {
		return nil, errors.New("k8s: Client is required")
	}
	if opt.Namespace == "" {
		opt.Namespace = "default"
	}
	if !server.ValidID(opt.Namespace) {
		return nil, fmt.Errorf("k8s: invalid namespace %q", opt.Namespace)
	}
	if opt.Now == nil {
		opt.Now = time.Now
	}
	if opt.NewID == nil {
		opt.NewID = server.NewUUID
	}
	if opt.RequestTimeout <= 0 {
		opt.RequestTimeout = 10 * time.Second
	}
	log := opt.Logger
	if log == nil {
		log = slog.New(slog.NewTextHandler(discard{}, nil))
	}
	return &Service{opt: opt, boxes: opt.Client.Resource("batchsandboxes"), pools: opt.Client.Resource("pools"), log: log}, nil
}

type discard struct{}

func (discard) Write(p []byte) (int, error) { return len(p), nil }

func (s *Service) ctx(parent context.Context) (context.Context, context.CancelFunc) {
	return context.WithTimeout(parent, s.opt.RequestTimeout)
}

// CodePoolNotFound：引用的预热池不存在。
const CodePoolNotFound = "SANDBOX::POOL_NOT_FOUND"

// translate 把 apiserver 的错误翻译成 API 的错误。
//
//	apiserver 拒绝了我们构造的对象（Invalid）→ 400。我们的校验和 apiserver 的校验是两套规则，对不上就是这里。
//	连不上、超时、5xx                         → 503 + Retry-After：对方的问题，稍后重试。
//	其它（401/403/意料之外的 4xx）            → 500：是我们的配置有问题，重试没用，细节进日志不发给客户端。
//
// 错误文本永远不原样发给客户端：它可能带着内部地址和对象内容。
func (s *Service) translate(op, id string, err error) error {
	var se *api.StatusError
	switch {
	case errors.As(err, &se) && se.Reason == api.ReasonNotFound:
		return server.NotFound(id)
	case errors.As(err, &se) && se.Reason == api.ReasonInvalid:
		s.log.Warn("k8s: apiserver rejected the object", "op", op, "sandbox", id, "error", err)
		return server.BadRequest(server.CodeInvalidParameter, "the cluster rejected this sandbox specification")
	case errors.As(err, &se) && se.Code >= 400 && se.Code < 500:
		s.log.Error("k8s: unexpected client error from apiserver", "op", op, "sandbox", id, "error", err)
		return &server.Error{Status: http.StatusInternalServerError, Code: server.CodeInternal, Message: "internal error"}
	default:
		s.log.Warn("k8s: apiserver unavailable", "op", op, "sandbox", id, "error", err)
		return &server.Error{Status: http.StatusServiceUnavailable, Code: server.CodeUnavailable, Message: "the cluster is temporarily unavailable, retry shortly", RetryAfter: 1}
	}
}

// get 读一个沙箱对象。不是我们的（没有标签）当作不存在——不能让用户通过这个接口读到、改到、删到别的对象。
func (s *Service) get(ctx context.Context, op, id string) (*api.Object, *server.Sandbox, error) {
	if !server.ValidID(id) {
		return nil, nil, server.NotFound(id)
	}
	o, err := s.boxes.Get(ctx, s.opt.Namespace, id)
	if err != nil {
		return nil, nil, s.translate(op, id, err)
	}
	sb, ok := ToSandbox(o)
	if !ok {
		return nil, nil, server.NotFound(id)
	}
	return o, sb, nil
}

func (s *Service) Create(ctx context.Context, req server.CreateRequest) (*server.Sandbox, error) {
	ctx, cancel := s.ctx(ctx)
	defer cancel()
	if pool := server.PoolRef(&req); pool != "" {
		if _, err := s.pools.Get(ctx, s.opt.Namespace, pool); err != nil {
			if api.IsNotFound(err) {
				return nil, &server.Error{Status: http.StatusNotFound, Code: CodePoolNotFound, Message: fmt.Sprintf("pool %q not found", pool)}
			}
			return nil, s.translate("create", pool, err)
		}
	}
	id := s.opt.NewID()
	obj, err := Build(req, id, s.opt.Namespace, s.opt.Now())
	if err != nil {
		return nil, err
	}
	out, err := s.boxes.Create(ctx, obj)
	if err != nil {
		if api.IsAlreadyExists(err) {
			// 128 位随机数撞了，或者生成器坏了。不能覆盖已有的沙箱。
			s.log.Error("k8s: sandbox id collision", "sandbox", id)
			return nil, &server.Error{Status: http.StatusInternalServerError, Code: server.CodeInternal, Message: "internal error"}
		}
		return nil, s.translate("create", id, err)
	}
	sb, ok := ToSandbox(out)
	if !ok {
		return nil, &server.Error{Status: http.StatusInternalServerError, Code: server.CodeInternal, Message: "internal error"}
	}
	return sb, nil
}

func (s *Service) Get(ctx context.Context, id string) (*server.Sandbox, error) {
	ctx, cancel := s.ctx(ctx)
	defer cancel()
	_, sb, err := s.get(ctx, "get", id)
	return sb, err
}

func (s *Service) List(ctx context.Context, q server.ListQuery) ([]server.Sandbox, int, error) {
	ctx, cancel := s.ctx(ctx)
	defer cancel()
	sel, ok := selector(q.Metadata)
	if !ok {
		return []server.Sandbox{}, 0, nil // 不可能匹配任何沙箱的过滤条件：不必去问 apiserver
	}
	l, err := s.boxes.List(ctx, s.opt.Namespace, sel)
	if err != nil {
		return nil, 0, s.translate("list", "", err)
	}
	var match []server.Sandbox
	for _, o := range l.Items {
		sb, ok := ToSandbox(o)
		if !ok || !matches(sb, q) {
			continue
		}
		match = append(match, *sb)
	}
	// 顺序：创建时间，其次 ID。apiserver 返回的顺序没有保证，分页要求稳定。
	sort.Slice(match, func(i, j int) bool {
		if !match[i].CreatedAt.Equal(match[j].CreatedAt) {
			return match[i].CreatedAt.Before(match[j].CreatedAt)
		}
		return match[i].ID < match[j].ID
	})
	total := len(match)
	start := int64(q.Page-1) * int64(q.PageSize)
	if start >= int64(total) {
		return []server.Sandbox{}, total, nil
	}
	end := start + int64(q.PageSize)
	if end > int64(total) {
		end = int64(total)
	}
	return match[start:end], total, nil
}

// matches 在内存里再检查一遍。选择器只是一个"下推的优化"，不是正确性的依据：
// 状态没法下推（它是算出来的），而 metadata 的比较在这里按沙箱的 Metadata（已经去掉保留键）重做，
// 所以即使选择器多放进来一个对象，也不会漏到结果里。
func matches(sb *server.Sandbox, q server.ListQuery) bool {
	if len(q.States) > 0 {
		ok := false
		for _, s := range q.States {
			if strings.EqualFold(s, string(sb.Status.State)) {
				ok = true
				break
			}
		}
		if !ok {
			return false
		}
	}
	for k, v := range q.Metadata {
		if got, has := sb.Metadata[k]; !has || got != v {
			return false
		}
	}
	return true
}

func (s *Service) Delete(ctx context.Context, id string) error {
	ctx, cancel := s.ctx(ctx)
	defer cancel()
	for attempt := 0; attempt < maxAttempts; attempt++ {
		o, sb, err := s.get(ctx, "delete", id)
		if err != nil {
			return err
		}
		if sb.Status.State == server.StateStopping {
			return nil // 幂等：已经在删了。不再发请求，也就不会改动 deletionTimestamp
		}
		// 带 UID 前置条件：我们看到的那个对象才删。同名的新对象（极端情况）不会被误删。
		err = s.boxes.DeleteWithUID(ctx, o.Metadata.Namespace, o.Metadata.Name, o.Metadata.UID)
		switch {
		case err == nil:
			return nil
		case api.IsConflict(err):
			continue
		default:
			return s.translate("delete", id, err)
		}
	}
	return s.busy("delete", id)
}

func (s *Service) busy(op, id string) error {
	s.log.Warn("k8s: gave up after repeated write conflicts", "op", op, "sandbox", id)
	return &server.Error{Status: http.StatusServiceUnavailable, Code: server.CodeUnavailable, Message: "the sandbox is being modified concurrently, retry shortly", RetryAfter: 1}
}

// patch 发一个带 resourceVersion 前置条件的 merge patch。ok=false 表示冲突，调用方重读重算。
func (s *Service) patch(ctx context.Context, op string, o *api.Object, body map[string]any) (out *api.Object, ok bool, err error) {
	meta := map[string]any{"resourceVersion": o.Metadata.ResourceVersion}
	if l, has := body["labels"]; has {
		meta["labels"] = l
		delete(body, "labels")
	}
	body["metadata"] = meta
	raw, err := json.Marshal(body)
	if err != nil {
		return nil, false, err
	}
	out, err = s.boxes.Patch(ctx, o.Metadata.Namespace, o.Metadata.Name, "", raw)
	switch {
	case err == nil:
		return out, true, nil
	case api.IsConflict(err):
		return nil, false, nil
	default:
		return nil, false, s.translate(op, o.Metadata.Name, err)
	}
}

func (s *Service) PatchMetadata(ctx context.Context, id string, patch map[string]*string) (*server.Sandbox, error) {
	ctx, cancel := s.ctx(ctx)
	defer cancel()
	for k, v := range patch {
		// 第二道校验。尤其是保留前缀：伪造 opensandbox.io/id 会把别的对象变成"沙箱"，或者让沙箱丢掉自己的身份。
		if !validLabel(k, v) {
			return nil, server.BadRequest(server.CodeInvalidMetadata, "metadata %q is not a valid label", k)
		}
	}
	for attempt := 0; attempt < maxAttempts; attempt++ {
		o, sb, err := s.get(ctx, "patch-metadata", id)
		if err != nil {
			return nil, err
		}
		if !sb.Status.State.Live() {
			return nil, server.Conflict("sandbox is %s: metadata can only be changed while it is alive", sb.Status.State)
		}
		merged := map[string]string{}
		for k, v := range sb.Metadata {
			merged[k] = v
		}
		labels := map[string]any{}
		for k, v := range patch {
			if v == nil {
				if _, had := merged[k]; had {
					delete(merged, k)
					labels[k] = nil // merge patch 里的 null = 删除
				}
				continue
			}
			if had, ok := merged[k]; !ok || had != *v {
				labels[k] = *v
			}
			merged[k] = *v
		}
		if len(merged) > server.MaxMetadataKeys {
			return nil, server.BadRequest(server.CodeInvalidMetadata, "metadata would have more than %d keys", server.MaxMetadataKeys)
		}
		if len(labels) == 0 {
			return sb, nil // 没有实际变化：不写
		}
		out, ok, err := s.patch(ctx, "patch-metadata", o, map[string]any{"labels": labels})
		if err != nil {
			return nil, err
		}
		if !ok {
			continue
		}
		res, ok := ToSandbox(out)
		if !ok {
			return nil, &server.Error{Status: http.StatusInternalServerError, Code: server.CodeInternal, Message: "internal error"}
		}
		return res, nil
	}
	return nil, s.busy("patch-metadata", id)
}

func (s *Service) Renew(ctx context.Context, id string, t time.Time) (time.Time, error) {
	ctx, cancel := s.ctx(ctx)
	defer cancel()
	t = t.UTC()
	for attempt := 0; attempt < maxAttempts; attempt++ {
		o, sb, err := s.get(ctx, "renew", id)
		if err != nil {
			return time.Time{}, err
		}
		if !sb.Status.State.Live() {
			return time.Time{}, server.Conflict("sandbox is %s: its expiration can only be changed while it is alive", sb.Status.State)
		}
		_, ok, err := s.patch(ctx, "renew", o, map[string]any{"spec": map[string]any{"expireTime": t.Format(time.RFC3339Nano)}})
		if err != nil {
			return time.Time{}, err
		}
		if ok {
			return t, nil
		}
	}
	return time.Time{}, s.busy("renew", id)
}
```

运行：

```bash
gofmt -l server/; go build ./server/... && echo BUILD_OK
```

你应该看到（节选，时间/数字会略有出入）：

```
BUILD_OK
```

## 第 4 步：测试的基础设施——一个带假时钟的 apiserver，和一个驱动它的"外部世界"

控制器和 kubelet 在 e2e 里会真的跑。但契约测试和大部分专项测试要的是**可控**：想让沙箱什么时候变 Running、什么时候失败，就什么时候。所以测试里有一个 `world`：真正的 apiserver（带 `kubetest.Chaos` 故障注入），加上由测试扮演控制器的 `Driver`——`Settle` 往 status 子资源写 `Succeed`/`Ready=True`，`Fail` 写 `PodFailed` 条件，`Finish` 摘掉 finalizer（对象真正消失），`Expire` 扮演控制器删除到期的对象。

两个基础设施：

- `kubetest.NewWithClock`：让 apiserver 盖时间戳（创建、删除）用假时钟。要断言"创建时间 == 现在"，就得让盖章的和断言的是同一个钟。
- `recorder`：夹在 Service 和 apiserver 之间的 `RoundTripper`，记下每个请求，并允许测试在**请求发出之前**插一手——"读完之后、写之前，沙箱被删了"这类竞态就靠它确定性地重现，而不是靠运气。

**修改 `internal/kubetest/kubetest.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	"sync"
	"testing"

	"example.com/miniosb/kube/apiserver"
```

新：

```go
	"sync"
	"testing"
	"time"

	"example.com/miniosb/kube/apiserver"
```

旧：

```go
func New(t testing.TB, history int, resources ...apiserver.Resource) *Env {
	t.Helper()
	s := apiserver.NewStore(apiserver.Options{HistorySize: history})
```

新：

```go
func New(t testing.TB, history int, resources ...apiserver.Resource) *Env {
	t.Helper()
	return NewWithClock(t, history, nil, resources...)
}

// NewWithClock 与 New 相同，但 apiserver 盖时间戳（创建时间、删除时间）用 now。测试要对时间做精确断言时用它。
func NewWithClock(t testing.TB, history int, now func() time.Time, resources ...apiserver.Resource) *Env {
	t.Helper()
	s := apiserver.NewStore(apiserver.Options{HistorySize: history, Now: now})
```

**新建 `server/k8s/harness_test.go`**

```go
package k8s

import (
	"context"
	"encoding/json"
	"io"
	"net/http"
	"net/http/httptest"
	"sync"
	"testing"

	"example.com/miniosb/internal/kubetest"
	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/client"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/server"
	"example.com/miniosb/server/servertest"
)

// world 是一个带手动时钟的 apiserver + 被测的 Service。没有控制器、没有 kubelet：
// "外部世界"（控制器把沙箱推进到 Running、kubelet 清理完 Pod）由 world 作为 servertest.Driver 显式驱动，
// 和内存实现用的是同一套契约。真实的控制器和 kubelet 在 e2e_test.go 里。
type world struct {
	t     *testing.T
	clk   *servertest.FakeClock
	env   *kubetest.Env
	svc   *Service
	boxes *client.Resource
	pools *client.Resource
}

func newWorld(t *testing.T, clk *servertest.FakeClock, mod ...func(*Options)) *world {
	t.Helper()
	env := kubetest.NewWithClock(t, 0, clk.Now, core.BatchSandboxResource, core.PoolResource, core.PodResource, core.NodeResource, core.LeaseResource)
	return newWorldOn(t, clk, env, env.Client, mod...)
}

func newWorldOn(t *testing.T, clk *servertest.FakeClock, env *kubetest.Env, c *client.Client, mod ...func(*Options)) *world {
	t.Helper()
	opt := Options{Client: c, Now: clk.Now}
	for _, m := range mod {
		m(&opt)
	}
	svc, err := New(opt)
	if err != nil {
		t.Fatal(err)
	}
	return &world{t: t, clk: clk, env: env, svc: svc, boxes: env.Client.Resource("batchsandboxes"), pools: env.Client.Resource("pools")}
}

// ---- servertest.Driver ----

var _ servertest.Driver = (*world)(nil)

func (w *world) load(id string) (*api.Object, server.State, error) {
	o, err := w.boxes.Get(context.Background(), "default", id)
	if err != nil {
		if api.IsNotFound(err) {
			return nil, "", server.NotFound(id)
		}
		return nil, "", err
	}
	return o, StatusOf(o).State, nil
}

func (w *world) writeStatus(id string, st core.BatchSandboxStatus) error {
	patch, _ := json.Marshal(map[string]any{"status": st})
	_, err := w.boxes.Patch(context.Background(), "default", id, "status", patch)
	return err
}

// Settle：控制器看到 Pod 就绪，把状态写成 Succeed / Ready=True。
func (w *world) Settle(id string) error {
	_, from, err := w.load(id)
	if err != nil {
		return err
	}
	if !server.CanTransition(from, server.StateRunning) {
		return server.Conflict("sandbox is %s: cannot move to Running", from)
	}
	st := core.BatchSandboxStatus{Replicas: 1, Allocated: 1, Ready: 1, Phase: core.BatchPhaseSucceed}
	st.SetCondition(core.BatchCondReady, "True", "PodsReady", "Sandbox is running", w.clk.Now())
	return w.writeStatus(id, st)
}

// Fail：控制器发现 Pod 终结于失败。
func (w *world) Fail(id, reason, message string) error {
	_, from, err := w.load(id)
	if err != nil {
		return err
	}
	if !server.CanTransition(from, server.StateFailed) {
		return server.Conflict("sandbox is %s: cannot move to Failed", from)
	}
	st := core.BatchSandboxStatus{Replicas: 1, Phase: core.BatchPhaseFailed}
	st.SetCondition(core.BatchCondPodFailed, "True", reason, message, w.clk.Now())
	st.SetCondition(core.BatchCondReady, "False", "Failed", "Sandbox is unavailable", w.clk.Now())
	return w.writeStatus(id, st)
}

// Finish：Pod 都清理完了，控制器摘掉 finalizer，对象真正消失。
func (w *world) Finish(id string) error {
	_, from, err := w.load(id)
	if err != nil {
		return err
	}
	if !server.CanTransition(from, server.StateTerminated) {
		return server.Conflict("sandbox is %s: cannot move to Terminated", from)
	}
	_, err = w.boxes.Patch(context.Background(), "default", id, "", []byte(`{"metadata":{"finalizers":null}}`))
	return err
}

// Expire：控制器发现 expireTime 到了，删除对象。
func (w *world) Expire() int {
	l, err := w.boxes.List(context.Background(), "default", LabelID)
	if err != nil {
		w.t.Fatal(err)
	}
	n := 0
	for _, o := range l.Items {
		sb, ok := ToSandbox(o)
		if !ok || !sb.Status.State.Live() || sb.ExpiresAt == nil || sb.ExpiresAt.After(w.clk.Now()) {
			continue
		}
		if err := w.boxes.DeleteWithUID(context.Background(), "default", sb.ID, o.Metadata.UID); err == nil {
			n++
		}
	}
	return n
}

// EnsurePool 创建一个最小的合法预热池。
func (w *world) EnsurePool(name string) {
	w.t.Helper()
	spec := core.PoolSpec{
		Template: &core.PodTemplate{Spec: core.PodSpec{Containers: []core.Container{{Name: "c", Command: []string{"sleep", "1"}}}}},
		Capacity: core.PoolCapacity{PoolMax: 1},
	}
	o := &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: "default"}}
	if err := o.SetSpec(spec); err != nil {
		w.t.Fatal(err)
	}
	if _, err := w.pools.Create(context.Background(), o); err != nil && !api.IsAlreadyExists(err) {
		w.t.Fatal(err)
	}
}

// ---- 小工具 ----

func (w *world) create(mod ...func(*server.CreateRequest)) *server.Sandbox {
	w.t.Helper()
	r := servertest.ValidRequest()
	for _, m := range mod {
		m(&r)
	}
	sb, err := w.svc.Create(context.Background(), r)
	if err != nil {
		w.t.Fatal(err)
	}
	return sb
}

func (w *world) state(id string) server.State {
	w.t.Helper()
	sb, err := w.svc.Get(context.Background(), id)
	if err != nil {
		w.t.Fatal(err)
	}
	return sb.Status.State
}

// stored 返回存在 apiserver 里的原始对象（JSON）。
func (w *world) stored(id string) (*api.Object, string) {
	w.t.Helper()
	o, err := w.env.Store.Get("batchsandboxes", "default", id)
	if err != nil {
		w.t.Fatal(err)
	}
	b, _ := json.Marshal(o)
	return o, string(b)
}

func wantErr(t *testing.T, err error, status int, code string) *server.Error {
	t.Helper()
	e, ok := err.(*server.Error)
	if !ok {
		t.Fatalf("想要 *server.Error %d %s，得到 %T %v", status, code, err, err)
	}
	if e.Status != status || e.Code != code {
		t.Fatalf("得到 %d %s (%s)，想要 %d %s", e.Status, e.Code, e.Message, status, code)
	}
	return e
}

func ptrT any *T { return &v }

// recorder 是夹在 Service 与 apiserver 之间的 RoundTripper：记下每个请求，并允许测试在请求发出之前插一手。
type recorder struct {
	next http.RoundTripper
	mu   sync.Mutex
	reqs []string // "METHOD path?query"
	// before 在请求转发之前调用（可为空）。返回 error 则请求以该错误失败。
	before func(r *http.Request) error
}

func (r *recorder) RoundTrip(req *http.Request) (*http.Response, error) {
	r.mu.Lock()
	r.reqs = append(r.reqs, req.Method+" "+req.URL.RequestURI())
	hook := r.before
	r.mu.Unlock()
	if hook != nil {
		if err := hook(req); err != nil {
			return nil, err
		}
	}
	return r.next.RoundTrip(req)
}

func (r *recorder) requests() []string {
	r.mu.Lock()
	defer r.mu.Unlock()
	return append([]string(nil), r.reqs...)
}

func (r *recorder) setBefore(f func(*http.Request) error) {
	r.mu.Lock()
	r.before = f
	r.mu.Unlock()
}

func (r *recorder) reset() {
	r.mu.Lock()
	r.reqs = nil
	r.mu.Unlock()
}

// newRecordedWorld：Service 通过 recorder 访问 apiserver；world 自己（Driver）绕过它直接访问。
func newRecordedWorld(t *testing.T, clk *servertest.FakeClock, mod ...func(*Options)) (*world, *recorder) {
	t.Helper()
	env := kubetest.NewWithClock(t, 0, clk.Now, core.BatchSandboxResource, core.PoolResource, core.PodResource, core.NodeResource, core.LeaseResource)
	rec := &recorder{next: http.DefaultTransport}
	c := client.New(env.URL, &http.Client{Transport: rec})
	return newWorldOn(t, clk, env, c, mod...), rec
}

// newStatusServer 是一个对所有请求都返回同一个状态码的假 apiserver。
func newStatusServer(code int) *httptest.Server {
	return httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(code)
		_, _ = io.WriteString(w, `{"kind":"Status","code":403,"reason":"Forbidden","message":"nope"}`)
	}))
}
```

**新建 `server/k8s/contract_test.go`**

```go
package k8s

import (
	"testing"

	"example.com/miniosb/server"
	"example.com/miniosb/server/servertest"
)

// 和内存实现跑的是同一套契约。契约没有为 Kubernetes 开任何后门：
// 唯一的区别是 Driver——内存里 Settle 直接改表，这里是往 apiserver 写 status。
func TestKubernetesServiceHonoursTheServiceContract(t *testing.T) {
	servertest.RunServiceContract(t, func(t *testing.T, clk *servertest.FakeClock) (server.Service, servertest.Driver) {
		w := newWorld(t, clk)
		return w.svc, w
	})
}
```

运行：

```bash
gofmt -l internal/ server/; go vet ./server/... ./internal/... && go test -race -count=1 -run HonoursTheServiceContract -v ./server/k8s/ 2>&1 | grep -E '^(---|    ---|ok|FAIL|PASS)' | head -40
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestKubernetesServiceHonoursTheServiceContract (1.40s)
    --- PASS: TestKubernetesServiceHonoursTheServiceContract/创建：Pending、时间戳、过期时间 (0.01s)
    --- PASS: TestKubernetesServiceHonoursTheServiceContract/创建：没有_timeout_就不过期；池模式的默认入口 (0.01s)
    --- PASS: TestKubernetesServiceHonoursTheServiceContract/创建：ID_互不相同 (0.49s)
    --- PASS: TestKubernetesServiceHonoursTheServiceContract/读取：不存在是_404；返回的是副本 (0.01s)
    --- PASS: TestKubernetesServiceHonoursTheServiceContract/列表：按创建先后，分页，总数 (0.04s)
    --- PASS: TestKubernetesServiceHonoursTheServiceContract/列表：空表 (0.00s)
    --- PASS: TestKubernetesServiceHonoursTheServiceContract/列表：按状态过滤（多个是或，不分大小写） (0.03s)
    --- PASS: TestKubernetesServiceHonoursTheServiceContract/列表：按_metadata_过滤（全部相等才算） (0.02s)
    --- PASS: TestKubernetesServiceHonoursTheServiceContract/删除：先_Stopping，清理完才_404；幂等 (0.02s)
    --- PASS: TestKubernetesServiceHonoursTheServiceContract/删除：Pending_和_Failed_的沙箱也能删 (0.01s)
    --- PASS: TestKubernetesServiceHonoursTheServiceContract/外部事件遵守状态机 (0.02s)
    --- PASS: TestKubernetesServiceHonoursTheServiceContract/metadata：merge_patch_的每条规则 (0.03s)
    --- PASS: TestKubernetesServiceHonoursTheServiceContract/metadata：只对活着的沙箱；不存在是_404 (0.02s)
    --- PASS: TestKubernetesServiceHonoursTheServiceContract/续期：绝对时间，可延长也可缩短 (0.03s)
    --- PASS: TestKubernetesServiceHonoursTheServiceContract/续期：只对活着的沙箱；不存在是_404 (0.01s)
    --- PASS: TestKubernetesServiceHonoursTheServiceContract/过期：到点（含）才算 (0.01s)
    --- PASS: TestKubernetesServiceHonoursTheServiceContract/过期：续期把它救回来；失败的、已在停止的不动 (0.02s)
    --- PASS: TestKubernetesServiceHonoursTheServiceContract/并发：创建、删除、列表、改_metadata、续期同时进行 (0.63s)
PASS
ok  	example.com/miniosb/server/k8s	2.418s
```

同一套契约，Kubernetes 实现一次过——这就是第 1 步把契约搬出来的回报：`Driver` 之外，契约没有为 Kubernetes 开任何后门。

## 第 5 步：映射的单元测试

这些测试直接对 `Build`/`StatusOf`/`ToSandbox`/`selector` 下手，不需要 apiserver。重点：

- **`TestQuantities`**：边界值一个个钉死——`"500.5m"` → 501（向上取整）、`"1G"` → 954 MiB（10⁹ 字节是 953.67 MiB）、`"100m"` 内存 → 1、上限恰好通过差一拒绝、科学计数法拒绝、38 位的巨大数、**40 字符以上但数值合法**的写法（长度上限是独立的一道关，不能被后面的范围检查"顺便"挡住——否则它是死代码）。
- **`TestStatusOf`**：15 个场景覆盖优先级——删除压过失败、过期时间"正好等于/早于/晚于"删除时间决定 `ttl_expiry` 还是 `user_delete`、`PodFailed` 条件为假不算失败、失败压过就绪、迁移时间的来源（Ready 条件 / 删除时间 / 创建时间）、status 是乱码。
- **`TestRenewAnnotationAgreesWithIngress`**：服务端写进注解的数，ingress 的 `ParseRenewExtend` 读出来必须是同一个数；注解名也是同一个字符串。这是跨包钉死——文档约定迟早会漂移。
- **`TestBuildStoresNoRegistryCredentials`**：序列化整个对象，查找密码、用户名、`auth` 字样。**读取方向也防**：就算有人手工把凭据写进了注解，`ToSandbox` 也不往外给。
- **`TestSelector`**：13 种敌意输入；合法输入的选择器文本是**确定的**（map 遍历顺序是随机的，循环 30 次——只跑一次，3 个键有六分之一的概率碰巧有序）。

**新建 `server/k8s/mapping_test.go`**

```go
package k8s

import (
	"encoding/json"
	"reflect"
	"strings"
	"testing"
	"time"

	"example.com/miniosb/ingress"
	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/server"
	"example.com/miniosb/server/servertest"
)

func TestQuantities(t *testing.T) {
	cpu := []struct {
		in   string
		want int64
		bad  bool
	}{
		{in: "500m", want: 500}, {in: "1", want: 1000}, {in: "0.5", want: 500}, {in: "2.5", want: 2500},
		{in: "1500m", want: 1500}, {in: ".25", want: 250},
		{in: "0.0004", want: 1},       // 0.4 毫核：向上取整，宁多勿少
		{in: "500.5m", want: 501},     // 同上
		{in: "1000", want: 1_000_000}, // 恰好是上限
		{in: "1k", want: 1_000_000},   // k = 千：一千核，同上限
		{in: "1001", bad: true},       // 超过上限
		{in: "1M", bad: true},         // 一百万核
		{in: "0", bad: true},          // 零
		{in: "0m", bad: true},
		{in: "1e3", bad: true}, // 科学计数法不是 Kubernetes 的数量写法
		{in: "-1", bad: true},
		{in: "1.5.2", bad: true},
		{in: "5x", bad: true},
		{in: "", bad: true},
		{in: strings.Repeat("9", 38), bad: true},              // 巨大的数
		{in: strings.Repeat("1", 41), bad: true},              // 超长
		{in: "0." + strings.Repeat("0", 38) + "1", bad: true}, // 超长但数值本身合法（向上取整后是 1m）：长度上限是独立的一道关
	}
	for _, c := range cpu {
		got, err := CPUMillis(c.in)
		if c.bad {
			if err == nil {
				t.Errorf("cpu %q 应该被拒绝，得到 %d", c.in, got)
			}
			continue
		}
		if err != nil || got != c.want {
			t.Errorf("cpu %q = %d, %v，想要 %d", c.in, got, err, c.want)
		}
	}
	mem := []struct {
		in   string
		want int64
		bad  bool
	}{
		{in: "512Mi", want: 512}, {in: "1Gi", want: 1024}, {in: "1.5Gi", want: 1536}, {in: ".5Gi", want: 512},
		{in: "1G", want: 954},        // 10^9 字节 = 953.67 MiB，向上取整
		{in: "1M", want: 1},          // 10^6 字节 = 0.95 MiB → 1
		{in: "1Ki", want: 1},         // 不足 1 MiB 也要 1
		{in: "1048576", want: 1},     // 恰好 1 MiB
		{in: "1048577", want: 2},     // 多 1 字节：2
		{in: "100m", want: 1},        // "m" 是千分之一字节，不是兆
		{in: "16Ti", want: 16 << 20}, // 恰好是上限
		{in: "17Ti", bad: true},
		{in: "1E", bad: true},
		{in: "0", bad: true},
		{in: "512MB", bad: true}, // 不是合法后缀
		{in: "-1Mi", bad: true},
		{in: "", bad: true},
		{in: strings.Repeat("9", 38), bad: true},
	}
	for _, c := range mem {
		got, err := MemoryMB(c.in)
		if c.bad {
			if err == nil {
				t.Errorf("memory %q 应该被拒绝，得到 %d", c.in, got)
			}
			continue
		}
		if err != nil || got != c.want {
			t.Errorf("memory %q = %d, %v，想要 %d", c.in, got, err, c.want)
		}
	}
}

func TestRequestsRejectsResourcesTheSchedulerCannotHonour(t *testing.T) {
	_, err := requests(map[string]string{"cpu": "1", "nvidia.com/gpu": "1"})
	wantErr(t, err, 400, server.CodeNotSupported)
	_, err = requests(map[string]string{"cpu": "0"})
	wantErr(t, err, 400, server.CodeInvalidParameter)
	rl, err := requests(map[string]string{"cpu": "250m", "memory": "64Mi"})
	if err != nil || rl.CPUMillis != 250 || rl.MemoryMB != 64 {
		t.Fatal(rl, err)
	}
}

func spec(t *testing.T, o *api.Object) core.BatchSandboxSpec {
	t.Helper()
	var s core.BatchSandboxSpec
	if err := o.DecodeSpec(&s); err != nil {
		t.Fatal(err)
	}
	return s
}

func TestBuildMapsEveryField(t *testing.T) {
	now := time.Date(2030, 1, 1, 12, 0, 0, 0, time.UTC)
	req := servertest.ValidRequest()
	req.Env = map[string]string{"MODE": "test"}
	req.Platform = &server.PlatformSpec{OS: "linux", Arch: "arm64"}
	req.Lifecycle = &server.Lifecycle{RenewalPolicy: &server.RenewalPolicy{ExtendSeconds: 900}}
	req.Extensions = map[string]string{server.ExtRenewExtend: "900"}
	req.Metadata = map[string]string{"project": "apollo", "example.com/team": "ml"}
	o, err := Build(req, "abc-123", "ns1", now)
	if err != nil {
		t.Fatal(err)
	}
	m := o.Metadata
	if m.Name != "abc-123" || m.Namespace != "ns1" {
		t.Fatalf("%+v", m)
	}
	wantLabels := map[string]string{LabelID: "abc-123", "project": "apollo", "example.com/team": "ml"}
	if !reflect.DeepEqual(m.Labels, wantLabels) {
		t.Fatalf("labels %v", m.Labels)
	}
	if !reflect.DeepEqual(m.Finalizers, []string{core.FinalizerPodCleanup}) {
		t.Fatalf("finalizers %v", m.Finalizers)
	}
	s := spec(t, o)
	if s.Replicas == nil || *s.Replicas != 1 || s.PoolRef != "" || s.Template == nil {
		t.Fatalf("%+v", s)
	}
	if s.ExpireTime == nil || !s.ExpireTime.Equal(now.Add(time.Hour)) {
		t.Fatalf("expireTime %v", s.ExpireTime)
	}
	ps := s.Template.Spec
	if len(ps.Containers) != 1 || ps.RestartPolicy != core.RestartNever {
		t.Fatalf("%+v", ps)
	}
	c := ps.Containers[0]
	if c.Name != ContainerName || !reflect.DeepEqual(c.Command, []string{"python", "/app/main.py"}) || c.Env["MODE"] != "test" ||
		c.Requests.CPUMillis != 500 || c.Requests.MemoryMB != 512 {
		t.Fatalf("%+v", c)
	}
	if !reflect.DeepEqual(ps.NodeSelector, map[string]string{"kubernetes.io/os": "linux", "kubernetes.io/arch": "arm64"}) {
		t.Fatalf("%v", ps.NodeSelector)
	}
	if s.Template.Labels[LabelID] != "abc-123" {
		t.Fatalf("Pod 模板上也要有沙箱 ID: %v", s.Template.Labels)
	}
	// 注解
	if m.Annotations[AnnRenewExtend] != "900" {
		t.Fatalf("%v", m.Annotations)
	}
	var img server.ImageSpec
	if json.Unmarshal([]byte(m.Annotations[AnnImage]), &img) != nil || img.URI != "python:3.11" {
		t.Fatal(m.Annotations[AnnImage])
	}
	// 读回来的沙箱要和请求一致（经过完整的 apiserver 往返之前，先在纯函数层面验证）
	o.Metadata.CreationTimestamp = &now
	sb, ok := ToSandbox(o)
	if !ok || sb.ID != "abc-123" || !reflect.DeepEqual(sb.Entrypoint, req.Entrypoint) ||
		!reflect.DeepEqual(sb.Metadata, req.Metadata) || sb.Platform == nil || *sb.Platform != *req.Platform ||
		!reflect.DeepEqual(sb.Extensions, req.Extensions) || sb.Image.URI != "python:3.11" {
		t.Fatalf("%+v", sb)
	}
}

func TestBuildStoresNoRegistryCredentials(t *testing.T) {
	req := servertest.ValidRequest()
	req.Image = &server.ImageSpec{URI: "reg.example.com/app:1", Auth: &server.ImageAuth{Username: "robot", Password: "s3cret-pw"}}
	o, err := Build(req, "x1", "default", time.Now())
	if err != nil {
		t.Fatal(err)
	}
	raw, _ := json.Marshal(o)
	for _, leak := range []string{"s3cret-pw", "robot", "password", "auth"} {
		if strings.Contains(strings.ToLower(string(raw)), strings.ToLower(leak)) {
			t.Fatalf("对象里不该出现 %q:\n%s", leak, raw)
		}
	}
	if !strings.Contains(string(raw), "reg.example.com/app:1") {
		t.Fatal("镜像 URI 要保留")
	}
	// 就算有人手工把凭据写进了注解，也不会被读出来
	o.Metadata.Annotations[AnnImage] = `{"uri":"reg.example.com/app:1","auth":{"username":"u","password":"p"}}`
	sb, _ := ToSandbox(o)
	if sb.Image == nil || sb.Image.Auth != nil {
		t.Fatalf("%+v", sb.Image)
	}
}

func TestBuildPoolMode(t *testing.T) {
	req := server.CreateRequest{Extensions: map[string]string{server.ExtPoolRef: "warm"}, Timeout: ptr(120)}
	o, err := Build(req, "p1", "default", time.Now())
	if err != nil {
		t.Fatal(err)
	}
	s := spec(t, o)
	if s.PoolRef != "warm" || s.Template != nil {
		t.Fatalf("%+v", s)
	}
	sb, _ := ToSandbox(o)
	if !reflect.DeepEqual(sb.Entrypoint, server.DefaultEntrypoint) || sb.Image != nil {
		t.Fatalf("%+v", sb)
	}
	// 池里的 Pod 已经在跑：没有任务执行器，入口命令没有地方执行。明确拒绝，而不是收下却不执行。
	req.Entrypoint = []string{"echo", "hi"}
	_, err = Build(req, "p2", "default", time.Now())
	wantErr(t, err, 400, server.CodeNotSupported)
}

func TestBuildRefusesLabelsThatWouldForgeIdentity(t *testing.T) {
	for _, k := range []string{LabelID, "opensandbox.io/anything", "bad key", "a!", "", "x/y/z"} {
		req := servertest.ValidRequest()
		req.Metadata = map[string]string{k: "v"}
		_, err := Build(req, "x1", "default", time.Now())
		wantErr(t, err, 400, server.CodeInvalidMetadata)
	}
	req := servertest.ValidRequest()
	req.Metadata = map[string]string{"k": "has space"}
	_, err := Build(req, "x1", "default", time.Now())
	wantErr(t, err, 400, server.CodeInvalidMetadata)
}

func TestBuildTimeoutArithmeticCannotWrap(t *testing.T) {
	for _, n := range []int{-1, 1 << 62, int(^uint(0) >> 1)} {
		req := servertest.ValidRequest()
		req.Timeout = ptr(n)
		_, err := Build(req, "x1", "default", time.Now())
		wantErr(t, err, 400, server.CodeInvalidParameter)
	}
}

// 服务端写进注解的数，ingress 读出来必须是同一个数：两边的常量、范围、写法都要一致。
func TestRenewAnnotationAgreesWithIngress(t *testing.T) {
	if AnnRenewExtend != ingress.AnnotationRenewExtend {
		t.Fatalf("注解名不一致: %q vs %q", AnnRenewExtend, ingress.AnnotationRenewExtend)
	}
	for _, n := range []int{server.MinRenewExtend, 301, 900, 3600, 86399, server.MaxRenewExtend} {
		req := servertest.ValidRequest()
		req.Lifecycle = &server.Lifecycle{RenewalPolicy: &server.RenewalPolicy{ExtendSeconds: n}}
		o, err := Build(req, "x1", "default", time.Now())
		if err != nil {
			t.Fatal(err)
		}
		d, ok := ingress.ParseRenewExtend(o.Metadata.Annotations[AnnRenewExtend])
		if !ok || d != time.Duration(n)*time.Second {
			t.Errorf("%d → 注解 %q → ingress 读到 %v %v", n, o.Metadata.Annotations[AnnRenewExtend], d, ok)
		}
	}
	// 没有声明：不写注解（写了 0 或空串，ingress 会当成"没有选择"，但没必要）
	o, _ := Build(servertest.ValidRequest(), "x1", "default", time.Now())
	if _, has := o.Metadata.Annotations[AnnRenewExtend]; has {
		t.Fatal("没声明就不该有注解")
	}
}

func TestBuiltObjectsPassTheClusterValidation(t *testing.T) {
	// 创建请求里的各种组合，翻译出来的 BatchSandbox 都要能被 apiserver 接受。
	mods := map[string]func(*server.CreateRequest){
		"最小": func(r *server.CreateRequest) {},
		"全部": func(r *server.CreateRequest) {
			r.Env = map[string]string{"A": "1"}
			r.Platform = &server.PlatformSpec{OS: "linux", Arch: "amd64"}
			r.Lifecycle = &server.Lifecycle{RenewalPolicy: &server.RenewalPolicy{ExtendSeconds: 600}}
		},
		"没有 timeout":  func(r *server.CreateRequest) { r.Timeout = nil },
		"没有 metadata": func(r *server.CreateRequest) { r.Metadata = nil },
	}
	for name, m := range mods {
		req := servertest.ValidRequest()
		m(&req)
		o, err := Build(req, "v1", "default", time.Now())
		if err != nil {
			t.Fatalf("%s: %v", name, err)
		}
		raw, _ := json.Marshal(o.Metadata)
		_ = raw
		if err := core.ValidateBatchSandbox(o, nil); err != nil {
			t.Errorf("%s: 集群会拒绝: %v", name, err)
		}
	}
}

func obj(spec core.BatchSandboxSpec, st *core.BatchSandboxStatus, mod func(*api.ObjectMeta)) *api.Object {
	o := &api.Object{Metadata: api.ObjectMeta{Name: "s1", Namespace: "default"}}
	created := time.Date(2030, 1, 1, 12, 0, 0, 0, time.UTC)
	o.Metadata.CreationTimestamp = &created
	_ = o.SetSpec(spec)
	if st != nil {
		b, _ := json.Marshal(st)
		o.Status = b
	}
	if mod != nil {
		mod(&o.Metadata)
	}
	return o
}

func at(sec int) *time.Time {
	t := time.Date(2030, 1, 1, 12, 0, sec, 0, time.UTC)
	return &t
}

func TestStatusOf(t *testing.T) {
	ready := &core.BatchSandboxStatus{Ready: 1, Phase: core.BatchPhaseSucceed, Conditions: []core.BatchSandboxCondition{{Type: core.BatchCondReady, Status: "True", LastTransitionTime: at(30)}}}
	failed := &core.BatchSandboxStatus{Phase: core.BatchPhaseFailed, Conditions: []core.BatchSandboxCondition{{Type: core.BatchCondPodFailed, Status: "True", Reason: "PodFailed", Message: "pod s1-0 entered Failed phase", LastTransitionTime: at(40)}}}
	del := func(sec int) func(*api.ObjectMeta) { return func(m *api.ObjectMeta) { m.DeletionTimestamp = at(sec) } }
	exp := func(sec int) core.BatchSandboxSpec { return core.BatchSandboxSpec{ExpireTime: at(sec)} }

	cases := []struct {
		name   string
		o      *api.Object
		state  server.State
		reason string
		msg    string
		when   *time.Time
	}{
		{"刚创建，还没有 status", obj(core.BatchSandboxSpec{}, nil, nil), server.StatePending, "sandbox_accepted", "", at(0)},
		{"控制器写了 Pending", obj(core.BatchSandboxSpec{}, &core.BatchSandboxStatus{Phase: core.BatchPhasePending, Conditions: []core.BatchSandboxCondition{{Type: core.BatchCondReady, Status: "False", LastTransitionTime: at(5)}}}, nil), server.StatePending, "", "", at(0)},
		{"就绪", obj(core.BatchSandboxSpec{}, ready, nil), server.StateRunning, "sandbox_ready", "", at(30)},
		{"就绪但条件缺失：用创建时间", obj(core.BatchSandboxSpec{}, &core.BatchSandboxStatus{Ready: 2}, nil), server.StateRunning, "", "", at(0)},
		{"失败：原因和消息来自条件", obj(core.BatchSandboxSpec{}, failed, nil), server.StateFailed, "PodFailed", "pod s1-0 entered Failed phase", at(40)},
		{"只有 phase=Failed，没有条件", obj(core.BatchSandboxSpec{}, &core.BatchSandboxStatus{Phase: core.BatchPhaseFailed}, nil), server.StateFailed, "sandbox_failed", "", at(0)},
		{"PodFailed 条件为假，不算失败", obj(core.BatchSandboxSpec{}, &core.BatchSandboxStatus{Ready: 1, Conditions: []core.BatchSandboxCondition{{Type: core.BatchCondPodFailed, Status: "False"}}}, nil), server.StateRunning, "", "", at(0)},
		{"失败压过就绪（失败是粘性的）", obj(core.BatchSandboxSpec{}, &core.BatchSandboxStatus{Ready: 1, Phase: core.BatchPhaseFailed}, nil), server.StateFailed, "", "", at(0)},
		{"删除：用户", obj(exp(3600), ready, del(50)), server.StateStopping, "user_delete", "", at(50)},
		{"删除：正好到期", obj(exp(50), ready, del(50)), server.StateStopping, "ttl_expiry", "", at(50)},
		{"删除：过期时间在删除之前", obj(exp(10), ready, del(50)), server.StateStopping, "ttl_expiry", "", at(50)},
		{"删除：过期时间在删除之后（用户抢在前面）", obj(exp(51), ready, del(50)), server.StateStopping, "user_delete", "", at(50)},
		{"删除压过失败", obj(core.BatchSandboxSpec{}, failed, del(60)), server.StateStopping, "user_delete", "", at(60)},
		{"删除压过 Pending", obj(core.BatchSandboxSpec{}, nil, del(60)), server.StateStopping, "user_delete", "", at(60)},
		{"status 是乱码：当作没有", func() *api.Object {
			o := obj(core.BatchSandboxSpec{}, nil, nil)
			o.Status = []byte(`{"ready":"many"}`)
			return o
		}(), server.StatePending, "sandbox_accepted", "", at(0)},
	}
	for _, c := range cases {
		got := StatusOf(c.o)
		if got.State != c.state || (c.reason != "" && got.Reason != c.reason) || (c.msg != "" && got.Message != c.msg) {
			t.Errorf("%s: %+v，想要 %s %q %q", c.name, got, c.state, c.reason, c.msg)
		}
		if got.Reason == "" || got.Message == "" {
			t.Errorf("%s: 原因和消息不能为空: %+v", c.name, got)
		}
		if got.LastTransitionAt == nil || !got.LastTransitionAt.Equal(*c.when) {
			t.Errorf("%s: 迁移时间 %v，想要 %v", c.name, got.LastTransitionAt, c.when)
		}
		if !server.CanTransition(server.StatePending, got.State) && got.State != server.StatePending && got.State != server.StateRunning && got.State != server.StateFailed && got.State != server.StateStopping {
			t.Errorf("%s: 状态 %s 不在状态机里", c.name, got.State)
		}
	}
}

func TestToSandboxOnlyAcceptsOurOwnObjects(t *testing.T) {
	good := func() *api.Object {
		return obj(core.BatchSandboxSpec{}, nil, func(m *api.ObjectMeta) { m.Name = "ok-1"; m.Labels = map[string]string{LabelID: "ok-1", "team": "ml"} })
	}
	if _, ok := ToSandbox(good()); !ok {
		t.Fatal("正常对象应该可见")
	}
	for name, mod := range map[string]func(*api.ObjectMeta){
		"没有标签":       func(m *api.ObjectMeta) { m.Labels = nil },
		"标签与名字不一致":   func(m *api.ObjectMeta) { m.Labels[LabelID] = "other" },
		"名字不是合法的 ID": func(m *api.ObjectMeta) { m.Name = "Bad_Name"; m.Labels[LabelID] = "Bad_Name" },
		"标签值为空":      func(m *api.ObjectMeta) { m.Labels[LabelID] = "" },
	} {
		o := good()
		mod(&o.Metadata)
		if _, ok := ToSandbox(o); ok {
			t.Errorf("%s: 不该可见", name)
		}
	}
	// spec 解不开：不可见（而不是 panic 或 500）
	o := good()
	o.Spec = []byte(`{"replicas":"many"}`)
	if _, ok := ToSandbox(o); ok {
		t.Error("spec 损坏的对象不该可见")
	}
}

func TestToSandboxToleratesCorruptAnnotations(t *testing.T) {
	o := obj(core.BatchSandboxSpec{}, nil, func(m *api.ObjectMeta) {
		m.Labels = map[string]string{LabelID: "s1"}
		m.Annotations = map[string]string{AnnImage: "{not json", AnnPlatform: "[]", AnnEntrypoint: `"string"`, AnnExtensions: `{"a":1}`}
	})
	sb, ok := ToSandbox(o)
	if !ok {
		t.Fatal("注解损坏的沙箱仍然应该可见——否则一个坏注解就让它无法删除")
	}
	if sb.Image != nil || sb.Platform != nil || sb.Extensions != nil || !reflect.DeepEqual(sb.Entrypoint, server.DefaultEntrypoint) {
		t.Fatalf("%+v", sb)
	}
	// 也不能共享默认值的底层数组
	sb.Entrypoint[0] = "changed"
	if server.DefaultEntrypoint[0] != "tail" {
		t.Fatal("默认入口被改了")
	}
}

func TestSelector(t *testing.T) {
	sel, ok := selector(nil)
	if !ok || sel != LabelID {
		t.Fatal(sel, ok)
	}
	for i := 0; i < 30; i++ { // map 的遍历顺序是随机的：选择器的文本必须是确定的（日志、缓存键、测试都靠它）
		sel, ok = selector(map[string]string{"team": "ml", "example.com/project": "apollo", "empty": ""})
		if !ok || sel != LabelID+",empty=,example.com/project=apollo,team=ml" {
			t.Fatalf("%q %v", sel, ok)
		}
	}
	// 敌意输入：每一个如果被拼进选择器，都会改变语义。必须在拼接之前被拒绝。
	for _, bad := range []map[string]string{
		{"team!": "ml"}, {"team": "ml,project=apollo"}, {"team": "ml,project"}, {"team=ml,project": "apollo"},
		{"a": "b!=c"}, {"a b": "c"}, {"a": "b c"}, {"a in (b)": ""}, {"": "v"}, {"a": "x\n"},
		{LabelID: "anything"}, {"opensandbox.io/other": "v"}, {"k": strings.Repeat("a", 64)},
	} {
		if s, ok := selector(bad); ok {
			t.Errorf("%v 应该被拒绝，得到 %q", bad, s)
		}
	}
}

func TestNewValidatesOptions(t *testing.T) {
	if _, err := New(Options{}); err == nil {
		t.Error("没有 Client")
	}
	w := newWorld(t, servertest.NewClock())
	for _, ns := range []string{"Bad_NS", "-x", strings.Repeat("a", 64), "a/b"} {
		if _, err := New(Options{Client: w.env.Client, Namespace: ns}); err == nil {
			t.Errorf("命名空间 %q 应该被拒绝", ns)
		}
	}
}
```

运行：

```bash
gofmt -l server/; go vet ./server/k8s/ && go test -race -count=1 -run 'Quantit|Requests|Build|Renew|Status|ToSandbox|Selector|NewValid' -v ./server/k8s/ 2>&1 | grep -E '^(---|ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestQuantities (0.00s)
--- PASS: TestRequestsRejectsResourcesTheSchedulerCannotHonour (0.00s)
--- PASS: TestBuildMapsEveryField (0.00s)
--- PASS: TestBuildStoresNoRegistryCredentials (0.00s)
--- PASS: TestBuildPoolMode (0.00s)
--- PASS: TestBuildRefusesLabelsThatWouldForgeIdentity (0.00s)
--- PASS: TestBuildTimeoutArithmeticCannotWrap (0.00s)
--- PASS: TestRenewAnnotationAgreesWithIngress (0.00s)
--- PASS: TestStatusOf (0.00s)
--- PASS: TestToSandboxOnlyAcceptsOurOwnObjects (0.00s)
--- PASS: TestToSandboxToleratesCorruptAnnotations (0.00s)
--- PASS: TestSelector (0.00s)
--- PASS: TestNewValidatesOptions (0.00s)
PASS
ok  	example.com/miniosb/server/k8s	1.037s
```

## 第 6 步：Service 的专项测试——所有权、故障、并发

契约证明了"行为正确"，下面这些证明"在 Kubernetes 特有的坏事发生时仍然正确"：

| 测试 | 它证明什么 |
| --- | --- |
| `ForeignObjectsAreInvisibleAndUntouchable` | 手工创建的 `BatchSandbox`、标签与名字不一致的对象：Get/Delete/Patch/Renew 全是 404，列表里没有，靠 metadata 过滤也露不出来，**对象毫发无损** |
| `MetadataCannotForgeOrEraseIdentity` | 改写/删除 `opensandbox.io/id`、任何保留键、非法键值：全是 400，身份标签没被动 |
| `ListPushesMetadataFilterDownToTheAPIServer` | 用 recorder 看请求：`labelSelector` 里真的有 `team=t1`（否则内存复检会让结果碰巧正确，下推失效就看不出来） |
| `HostileFiltersNeverReachTheAPIServer` | 敌意过滤返回空列表，**零个请求** |
| `RenewDoesNotResurrectASandboxThatStartedStoppingMeanwhile` | 读到 Running → 用户删除 → 我们的续期写。有前提条件：写被拒，重读发现 Stopping → 409。没有：写成功，一个正在停止的沙箱被"续期" |
| `MetadataPatchRetriesAfterAConflict…` | 别的写者在我们读完之后加了标签：冲突重试，两边的改动都在 |
| `PersistentConflictsGiveUpWith503` | 每次写之前都有人改对象：恰好尝试 5 次，然后 503 + `Retry-After` |
| `DeleteRefusesToDeleteAReplacementObject` | DELETE 发出前对象被换成同名新对象：UID 前置条件拒绝第一次，重读后才删（DELETE 恰好发了两次） |
| `ConcurrentMetadataPatches…AllLand` | 12 个并发写者改不同的键，一个更新都不丢 |
| `APIServerOutageIs503…` | 六个操作在 apiserver 被隔离时都是 503 + `Retry-After`，信息里没有 URL；恢复后沙箱没被改动，故障期间的创建没留下东西 |
| `UnexpectedClientErrorsAreInternalNotRetryable` | apiserver 回 403：500，不建议重试 |
| `RequestTimeoutBoundsASlowAPIServer` | apiserver 卡住：按时限放弃（测试自己也有超时，不会跟着挂住） |
| `InvalidIDsNeverReachTheAPIServer` | `../x`、`a/b`、超长……零个请求 |
| `ListOrderIsTotalEvenWhenTimestampsTie` | 时间戳相同时按 ID 排：翻三页不重不漏 |
| `NoOpMetadataPatchDoesNotWrite` / `RenewKeepsSubSecondPrecision` | 无变化不写；续期不丢纳秒 |

**新建 `server/k8s/service_test.go`**

```go
package k8s

import (
	"context"
	"fmt"
	"net/http"
	"reflect"
	"sort"
	"strings"
	"sync"
	"sync/atomic"
	"testing"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/client"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/server"
	"example.com/miniosb/server/servertest"
)

var bg = context.Background()

func TestCreateStoresTheSandboxAsABatchSandbox(t *testing.T) {
	w := newWorld(t, servertest.NewClock())
	sb := w.create()
	o, raw := w.stored(sb.ID)
	if o.Metadata.Name != sb.ID || o.Metadata.Labels[LabelID] != sb.ID || o.Kind != core.BatchSandboxKind {
		t.Fatalf("%s", raw)
	}
	// 创建时就带着 finalizer：删除请求之后对象会留到 Pod 清理完，期间状态是 Stopping
	if len(o.Metadata.Finalizers) != 1 || o.Metadata.Finalizers[0] != core.FinalizerPodCleanup {
		t.Fatalf("finalizers %v", o.Metadata.Finalizers)
	}
	if o.Metadata.CreationTimestamp == nil || !sb.CreatedAt.Equal(*o.Metadata.CreationTimestamp) {
		t.Fatal("创建时间应该是 apiserver 盖的章")
	}
}

func TestRegistryCredentialsNeverReachTheCluster(t *testing.T) {
	w := newWorld(t, servertest.NewClock())
	sb := w.create(func(r *server.CreateRequest) {
		r.Image = &server.ImageSpec{URI: "reg.example.com/app:1", Auth: &server.ImageAuth{Username: "robot", Password: "s3cret-pw"}}
	})
	_, raw := w.stored(sb.ID)
	if strings.Contains(raw, "s3cret-pw") || strings.Contains(raw, "robot") {
		t.Fatalf("凭据写进了对象:\n%s", raw)
	}
	got, _ := w.svc.Get(bg, sb.ID)
	if got.Image == nil || got.Image.URI != "reg.example.com/app:1" || got.Image.Auth != nil {
		t.Fatalf("%+v", got.Image)
	}
	// 创建的返回值也不带
	if sb.Image == nil || sb.Image.Auth != nil {
		t.Fatalf("%+v", sb.Image)
	}
}

func TestForeignObjectsAreInvisibleAndUntouchable(t *testing.T) {
	w := newWorld(t, servertest.NewClock())
	mine := w.create()

	// 别人（比如运维手工 kubectl apply）创建的 BatchSandbox：没有我们的标签。
	one := 1
	foreign := &api.Object{Metadata: api.ObjectMeta{Name: "foreign", Namespace: "default", Labels: map[string]string{"team": "ml"}, Finalizers: []string{core.FinalizerPodCleanup}}}
	_ = foreign.SetSpec(core.BatchSandboxSpec{Replicas: &one, Template: &core.PodTemplate{Spec: core.PodSpec{Containers: []core.Container{{Name: "c", Command: []string{"sleep", "1"}}}}}})
	if _, err := w.boxes.Create(bg, foreign); err != nil {
		t.Fatal(err)
	}
	// 标签与名字不一致的也算别人的
	spoof := foreign.DeepCopy()
	spoof.Metadata.Name = "spoof"
	spoof.Metadata.Labels = map[string]string{LabelID: "someone-else"}
	spoof.Metadata.ResourceVersion = ""
	if _, err := w.boxes.Create(bg, spoof); err != nil {
		t.Fatal(err)
	}

	_, err := w.svc.Get(bg, "foreign")
	wantErr(t, err, 404, server.CodeNotFound)
	wantErr(t, w.svc.Delete(bg, "foreign"), 404, server.CodeNotFound)
	_, err = w.svc.PatchMetadata(bg, "foreign", map[string]*string{"a": ptr("1")})
	wantErr(t, err, 404, server.CodeNotFound)
	_, err = w.svc.Renew(bg, "foreign", w.clk.Now().Add(time.Hour))
	wantErr(t, err, 404, server.CodeNotFound)
	_, err = w.svc.Get(bg, "spoof")
	wantErr(t, err, 404, server.CodeNotFound)

	for _, q := range []server.ListQuery{{Page: 1, PageSize: 50}, {Page: 1, PageSize: 50, Metadata: map[string]string{"team": "ml"}}} {
		items, total, err := w.svc.List(bg, q)
		if err != nil {
			t.Fatal(err)
		}
		if q.Metadata == nil && (total != 1 || items[0].ID != mine.ID) {
			t.Fatalf("列表里只该有我们自己的: %v", ids(items))
		}
		if q.Metadata != nil && total != 0 {
			t.Fatalf("别人的对象不能靠 metadata 过滤露出来: %v", ids(items))
		}
	}
	// 别人的对象毫发无损
	o, err := w.env.Store.Get("batchsandboxes", "default", "foreign")
	if err != nil || o.Metadata.DeletionTimestamp != nil || len(o.Metadata.Labels) != 1 {
		t.Fatalf("%+v %v", o, err)
	}
}

func ids(items []server.Sandbox) []string {
	out := make([]string, len(items))
	for i := range items {
		out[i] = items[i].ID
	}
	return out
}

func TestMetadataCannotForgeOrEraseIdentity(t *testing.T) {
	w := newWorld(t, servertest.NewClock())
	sb := w.create()
	for _, patch := range []map[string]*string{
		{LabelID: ptr("other")},        // 改写身份
		{LabelID: nil},                 // 删除身份——沙箱立刻从自己的 API 里消失
		{"opensandbox.io/x": ptr("1")}, // 任何保留键
		{"bad key": ptr("1")},
		{"ok": ptr("has space")},
	} {
		_, err := w.svc.PatchMetadata(bg, sb.ID, patch)
		wantErr(t, err, 400, server.CodeInvalidMetadata)
	}
	o, _ := w.stored(sb.ID)
	if o.Metadata.Labels[LabelID] != sb.ID {
		t.Fatalf("身份标签被改了: %v", o.Metadata.Labels)
	}
	if _, err := w.svc.Get(bg, sb.ID); err != nil {
		t.Fatal(err)
	}
}

func TestListPushesMetadataFilterDownToTheAPIServer(t *testing.T) {
	w, rec := newRecordedWorld(t, servertest.NewClock())
	for i := 0; i < 3; i++ {
		w.create(func(r *server.CreateRequest) { r.Metadata = map[string]string{"team": fmt.Sprint("t", i)} })
	}
	rec.reset()
	items, total, err := w.svc.List(bg, server.ListQuery{Page: 1, PageSize: 10, Metadata: map[string]string{"team": "t1"}})
	if err != nil || total != 1 || len(items) != 1 {
		t.Fatal(items, total, err)
	}
	reqs := rec.requests()
	if len(reqs) != 1 || !strings.Contains(reqs[0], "labelSelector=") || !strings.Contains(reqs[0], "team%3Dt1") || !strings.Contains(reqs[0], "opensandbox.io%2Fid") {
		t.Fatalf("过滤条件应该作为标签选择器发给 apiserver，而不是取回全部再筛: %v", reqs)
	}
}

func TestHostileFiltersNeverReachTheAPIServer(t *testing.T) {
	w, rec := newRecordedWorld(t, servertest.NewClock())
	w.create(func(r *server.CreateRequest) { r.Metadata = map[string]string{"team": "ml", "project": "apollo"} })
	rec.reset()
	for _, f := range []map[string]string{
		{"team!": "ml"}, {"team": "ml,project=apollo"}, {"team": "ml,project"}, {LabelID: "x"}, {"a b": "c"},
	} {
		items, total, err := w.svc.List(bg, server.ListQuery{Page: 1, PageSize: 10, Metadata: f})
		if err != nil || total != 0 || items == nil || len(items) != 0 {
			t.Errorf("%v: %v %d %v", f, items, total, err)
		}
	}
	if reqs := rec.requests(); len(reqs) != 0 {
		t.Fatalf("不可能匹配的过滤条件不该去问 apiserver: %v", reqs)
	}
	// 同一个沙箱，用合法的条件查得到
	if _, total, _ := w.svc.List(bg, server.ListQuery{Page: 1, PageSize: 10, Metadata: map[string]string{"team": "ml", "project": "apollo"}}); total != 1 {
		t.Fatal(total)
	}
}

func TestPoolMode(t *testing.T) {
	w := newWorld(t, servertest.NewClock())
	poolReq := func(r *server.CreateRequest) {
		r.Image, r.ResourceLimits, r.Entrypoint, r.Extensions = nil, nil, nil, map[string]string{server.ExtPoolRef: "warm"}
	}
	_, err := w.svc.Create(bg, func() server.CreateRequest { r := servertest.ValidRequest(); poolReq(&r); return r }())
	e := wantErr(t, err, 404, CodePoolNotFound)
	if !strings.Contains(e.Message, "warm") {
		t.Fatal(e.Message)
	}
	if _, total, _ := w.svc.List(bg, server.ListQuery{Page: 1, PageSize: 10}); total != 0 {
		t.Fatal("池不存在时不能留下半个沙箱")
	}
	w.EnsurePool("warm")
	sb := w.create(poolReq)
	o, _ := w.stored(sb.ID)
	var s core.BatchSandboxSpec
	_ = o.DecodeSpec(&s)
	if s.PoolRef != "warm" || s.Template != nil {
		t.Fatalf("%+v", s)
	}
	_, err = w.svc.Create(bg, func() server.CreateRequest {
		r := servertest.ValidRequest()
		poolReq(&r)
		r.Entrypoint = []string{"echo"}
		return r
	}())
	wantErr(t, err, 400, server.CodeNotSupported)
}

func TestTheClusterRejectingTheObjectIsABadRequestWithoutDetails(t *testing.T) {
	clk := servertest.NewClock()
	w := newWorld(t, clk, func(o *Options) { o.NewID = func() string { return strings.Repeat("a", 60) } }) // BatchSandbox 名字最长 55
	_, err := w.svc.Create(bg, servertest.ValidRequest())
	e := wantErr(t, err, 400, server.CodeInvalidParameter)
	if strings.Contains(e.Message, "metadata.name") || strings.Contains(e.Message, "55") {
		t.Fatalf("集群的原话不该透给客户端: %q", e.Message)
	}
}

func TestIDCollisionNeverOverwrites(t *testing.T) {
	w := newWorld(t, servertest.NewClock(), func(o *Options) { o.NewID = func() string { return "fixed-id" } })
	first := w.create()
	_, err := w.svc.Create(bg, servertest.ValidRequest())
	wantErr(t, err, 500, server.CodeInternal)
	got, err := w.svc.Get(bg, first.ID)
	if err != nil || !got.CreatedAt.Equal(first.CreatedAt) {
		t.Fatal(got, err)
	}
}

func TestCorruptAnnotationsDoNotBreakTheAPI(t *testing.T) {
	w := newWorld(t, servertest.NewClock())
	a := w.create()
	b := w.create()
	patch := fmt.Sprintf(`{"metadata":{"annotations":{%q:"{oops",%q:"[1]",%q:"null"}}}`, AnnImage, AnnEntrypoint, AnnExtensions)
	if _, err := w.boxes.Patch(bg, "default", a.ID, "", []byte(patch)); err != nil {
		t.Fatal(err)
	}
	items, total, err := w.svc.List(bg, server.ListQuery{Page: 1, PageSize: 10})
	if err != nil || total != 2 || len(items) != 2 {
		t.Fatal(items, total, err)
	}
	got, err := w.svc.Get(bg, a.ID)
	if err != nil || got.Image != nil || len(got.Entrypoint) == 0 {
		t.Fatalf("%+v %v", got, err)
	}
	if err := w.svc.Delete(bg, a.ID); err != nil { // 坏了的沙箱仍然可以删
		t.Fatal(err)
	}
	_ = b
}

func TestAPIServerOutageIs503WithRetryAfterAndNoInternals(t *testing.T) {
	w := newWorld(t, servertest.NewClock())
	sb := w.create()
	w.env.Chaos.Partition()
	ops := map[string]func() error{
		"create": func() error { _, err := w.svc.Create(bg, servertest.ValidRequest()); return err },
		"get":    func() error { _, err := w.svc.Get(bg, sb.ID); return err },
		"list":   func() error { _, _, err := w.svc.List(bg, server.ListQuery{Page: 1, PageSize: 10}); return err },
		"delete": func() error { return w.svc.Delete(bg, sb.ID) },
		"patch": func() error {
			_, err := w.svc.PatchMetadata(bg, sb.ID, map[string]*string{"a": ptr("1")})
			return err
		},
		"renew": func() error { _, err := w.svc.Renew(bg, sb.ID, w.clk.Now().Add(time.Hour)); return err },
	}
	for name, op := range ops {
		e := wantErr(t, op(), 503, server.CodeUnavailable)
		if e.RetryAfter < 1 {
			t.Errorf("%s: 503 要带 Retry-After", name)
		}
		if strings.Contains(e.Message, w.env.URL) || strings.Contains(e.Message, "partitioned") || strings.Contains(e.Message, "127.0.0.1") {
			t.Errorf("%s: 错误信息泄漏了内部细节: %q", name, e.Message)
		}
	}
	w.env.Chaos.Heal()
	if w.state(sb.ID) != server.StatePending {
		t.Fatal("故障期间沙箱不能被改动")
	}
	if _, total, _ := w.svc.List(bg, server.ListQuery{Page: 1, PageSize: 10}); total != 1 {
		t.Fatal("故障期间的创建不能留下沙箱", total)
	}
}

func TestAnUnreachableAPIServerIsAlso503(t *testing.T) {
	w := newWorld(t, servertest.NewClock())
	bad := newWorldOn(t, w.clk, w.env, client.New("http://127.0.0.1:1", nil))
	_, err := bad.svc.Get(bg, "anything")
	wantErr(t, err, 503, server.CodeUnavailable)
}

func TestUnexpectedClientErrorsAreInternalNotRetryable(t *testing.T) {
	w, rec := newRecordedWorld(t, servertest.NewClock())
	sb := w.create()
	rec.setBefore(func(r *http.Request) error { return nil })
	// 一个只会返回 403 的"apiserver"：配置错了（凭据、RBAC），重试没有意义
	srv := newStatusServer(403)
	defer srv.Close()
	bad := newWorldOn(t, w.clk, w.env, client.New(srv.URL, nil))
	_, err := bad.svc.Get(bg, sb.ID)
	e := wantErr(t, err, 500, server.CodeInternal)
	if e.RetryAfter != 0 {
		t.Fatal("不该建议重试")
	}
}

func TestRequestTimeoutBoundsASlowAPIServer(t *testing.T) {
	w, rec := newRecordedWorld(t, servertest.NewClock(), func(o *Options) { o.RequestTimeout = 100 * time.Millisecond })
	release := make(chan struct{})
	t.Cleanup(func() { close(release) })
	rec.setBefore(func(r *http.Request) error {
		select { // apiserver 卡住，直到调用方放弃（或者测试结束）
		case <-r.Context().Done():
			return r.Context().Err()
		case <-release:
			return nil
		}
	})
	done := make(chan error, 1)
	go func() { _, err := w.svc.Get(bg, "some-id"); done <- err }()
	select {
	case err := <-done:
		wantErr(t, err, 503, server.CodeUnavailable)
	case <-time.After(3 * time.Second):
		t.Fatal("没有按 RequestTimeout 放弃")
	}
	// 调用方自己的取消也要生效
	ctx, cancel := context.WithCancel(bg)
	cancel()
	rec.setBefore(nil)
	if _, err := w.svc.Get(ctx, "some-id"); err == nil {
		t.Fatal("已取消的 context 不该成功")
	}
}

func TestInvalidIDsNeverReachTheAPIServer(t *testing.T) {
	w, rec := newRecordedWorld(t, servertest.NewClock())
	rec.reset()
	for _, id := range []string{"", "a/b", "../x", "..%2Fx", "A", "has space", strings.Repeat("a", 64), "-a", "a-"} {
		_, err := w.svc.Get(bg, id)
		wantErr(t, err, 404, server.CodeNotFound)
		wantErr(t, w.svc.Delete(bg, id), 404, server.CodeNotFound)
		_, err = w.svc.PatchMetadata(bg, id, map[string]*string{"a": ptr("1")})
		wantErr(t, err, 404, server.CodeNotFound)
		_, err = w.svc.Renew(bg, id, w.clk.Now().Add(time.Hour))
		wantErr(t, err, 404, server.CodeNotFound)
	}
	if reqs := rec.requests(); len(reqs) != 0 {
		t.Fatalf("不可能存在的 ID 不该去问 apiserver: %v", reqs)
	}
}

func TestListOrderIsTotalEvenWhenTimestampsTie(t *testing.T) {
	// 创建时间戳有分辨率：同一时刻创建的沙箱时间相同。分页要求顺序是全序，否则翻页会重复或漏掉。
	w := newWorld(t, servertest.NewClock())
	var want []string
	for i := 0; i < 6; i++ {
		want = append(want, w.create().ID) // 时钟不动
	}
	sort.Strings(want)
	var got []string
	for p := 1; p <= 3; p++ {
		items, total, err := w.svc.List(bg, server.ListQuery{Page: p, PageSize: 2})
		if err != nil || total != 6 {
			t.Fatal(total, err)
		}
		got = append(got, ids(items)...)
	}
	if !reflect.DeepEqual(got, want) {
		t.Fatalf("翻三页应该不重不漏、按 ID 排序:\n%v\n%v", got, want)
	}
}

func TestNoOpMetadataPatchDoesNotWrite(t *testing.T) {
	w, rec := newRecordedWorld(t, servertest.NewClock())
	sb := w.create(func(r *server.CreateRequest) { r.Metadata = map[string]string{"a": "1"} })
	o1, _ := w.stored(sb.ID)
	rec.reset()
	got, err := w.svc.PatchMetadata(bg, sb.ID, map[string]*string{"a": ptr("1"), "ghost": nil})
	if err != nil || got.Metadata["a"] != "1" || len(got.Metadata) != 1 {
		t.Fatal(got, err)
	}
	for _, r := range rec.requests() {
		if strings.HasPrefix(r, "PATCH ") || strings.HasPrefix(r, "PUT ") {
			t.Fatalf("没有变化就不该写: %v", rec.requests())
		}
	}
	if o2, _ := w.stored(sb.ID); o2.Metadata.ResourceVersion != o1.Metadata.ResourceVersion {
		t.Fatal("版本号变了")
	}
}

func TestRenewKeepsSubSecondPrecision(t *testing.T) {
	w := newWorld(t, servertest.NewClock())
	sb := w.create()
	want := w.clk.Now().Add(time.Hour + 123456789*time.Nanosecond)
	got, err := w.svc.Renew(bg, sb.ID, want)
	if err != nil || !got.Equal(want) {
		t.Fatal(got, err)
	}
	if again, _ := w.svc.Get(bg, sb.ID); !again.ExpiresAt.Equal(want) {
		t.Fatalf("存下来的 %v，想要 %v", again.ExpiresAt, want)
	}
}

// ---- 读-改-写的并发 ----

func TestWritesCarryAResourceVersionPrecondition(t *testing.T) {
	w, rec := newRecordedWorld(t, servertest.NewClock())
	sb := w.create()
	w.Settle(sb.ID)
	rec.reset()
	if _, err := w.svc.Renew(bg, sb.ID, w.clk.Now().Add(2*time.Hour)); err != nil {
		t.Fatal(err)
	}
	if _, err := w.svc.PatchMetadata(bg, sb.ID, map[string]*string{"k": ptr("v")}); err != nil {
		t.Fatal(err)
	}
	var patches int
	for _, r := range rec.requests() {
		if strings.HasPrefix(r, "PATCH ") {
			patches++
		}
	}
	if patches != 2 {
		t.Fatalf("%v", rec.requests())
	}
	// 前提条件是否真的在 body 里，下面的两个测试通过"在读和写之间插一手"来证明
}

// betweenReadAndWrite 在 Service 的第 n 次 PATCH 发出之前执行 act。
func betweenReadAndWrite(rec *recorder, n int32, act func()) {
	var seen int32
	rec.setBefore(func(r *http.Request) error {
		if r.Method == http.MethodPatch && atomic.AddInt32(&seen, 1) == n {
			act()
		}
		return nil
	})
}

func TestRenewDoesNotResurrectASandboxThatStartedStoppingMeanwhile(t *testing.T) {
	w, rec := newRecordedWorld(t, servertest.NewClock())
	sb := w.create()
	w.Settle(sb.ID)
	before := sb.ExpiresAt
	// Service 读到 Running，准备续期；就在这时用户删除了沙箱。
	betweenReadAndWrite(rec, 1, func() {
		if err := w.boxes.DeleteWithUID(bg, "default", sb.ID, ""); err != nil {
			t.Error(err)
		}
	})
	_, err := w.svc.Renew(bg, sb.ID, w.clk.Now().Add(10*time.Hour))
	// 有前提条件：写被拒绝，重读发现已经在 Stopping → 409。没有前提条件：写成功，一个正在停止的沙箱被"续期"。
	wantErr(t, err, 409, server.CodeInvalidState)
	got, _ := w.svc.Get(bg, sb.ID)
	if got.Status.State != server.StateStopping || !got.ExpiresAt.Equal(*before) {
		t.Fatalf("%+v", got)
	}
}

func TestMetadataPatchRetriesAfterAConflictAndKeepsTheOtherWritersChange(t *testing.T) {
	w, rec := newRecordedWorld(t, servertest.NewClock())
	sb := w.create(func(r *server.CreateRequest) { r.Metadata = map[string]string{"keep": "1"} })
	betweenReadAndWrite(rec, 1, func() { // 别的写者在我们读完之后加了一个标签
		if _, err := w.boxes.Patch(bg, "default", sb.ID, "", []byte(`{"metadata":{"labels":{"other":"writer"}}}`)); err != nil {
			t.Error(err)
		}
	})
	got, err := w.svc.PatchMetadata(bg, sb.ID, map[string]*string{"mine": ptr("2")})
	if err != nil {
		t.Fatal(err)
	}
	want := map[string]string{"keep": "1", "other": "writer", "mine": "2"}
	for k, v := range want {
		if got.Metadata[k] != v {
			t.Fatalf("%v", got.Metadata)
		}
	}
	if len(got.Metadata) != 3 {
		t.Fatalf("%v", got.Metadata)
	}
}

func TestPersistentConflictsGiveUpWith503(t *testing.T) {
	w, rec := newRecordedWorld(t, servertest.NewClock())
	sb := w.create()
	var writes int32
	rec.setBefore(func(r *http.Request) error {
		if r.Method == http.MethodPatch {
			n := atomic.AddInt32(&writes, 1)
			_, _ = w.boxes.Patch(bg, "default", sb.ID, "", []byte(fmt.Sprintf(`{"metadata":{"annotations":{"noise":"%d"}}}`, n)))
		}
		return nil
	})
	_, err := w.svc.Renew(bg, sb.ID, w.clk.Now().Add(time.Hour))
	e := wantErr(t, err, 503, server.CodeUnavailable)
	if e.RetryAfter < 1 || atomic.LoadInt32(&writes) != maxAttempts {
		t.Fatalf("尝试了 %d 次，想要 %d", writes, maxAttempts)
	}
	atomic.StoreInt32(&writes, 0)
	_, err = w.svc.PatchMetadata(bg, sb.ID, map[string]*string{"k": ptr("v")})
	wantErr(t, err, 503, server.CodeUnavailable)
	if atomic.LoadInt32(&writes) != maxAttempts {
		t.Fatalf("尝试了 %d 次，想要 %d", writes, maxAttempts)
	}
}

func TestDeleteIsIdempotentWithoutTouchingTheObject(t *testing.T) {
	w, rec := newRecordedWorld(t, servertest.NewClock())
	sb := w.create()
	if err := w.svc.Delete(bg, sb.ID); err != nil {
		t.Fatal(err)
	}
	o1, _ := w.stored(sb.ID)
	w.clk.Advance(time.Minute)
	rec.reset()
	if err := w.svc.Delete(bg, sb.ID); err != nil {
		t.Fatal(err)
	}
	for _, r := range rec.requests() {
		if strings.HasPrefix(r, "DELETE ") {
			t.Fatalf("已经在删除中，不该再发 DELETE: %v", rec.requests())
		}
	}
	o2, _ := w.stored(sb.ID)
	if !o2.Metadata.DeletionTimestamp.Equal(*o1.Metadata.DeletionTimestamp) {
		t.Fatal("删除时间被重置了")
	}
}

func TestDeleteRefusesToDeleteAReplacementObject(t *testing.T) {
	w, rec := newRecordedWorld(t, servertest.NewClock())
	sb := w.create()
	// 读到我们的对象之后、DELETE 发出之前，它被删掉并被同名的新对象替换（极端，但 UID 前置条件就是为它准备的）。
	var swapped int32
	rec.setBefore(func(r *http.Request) error {
		if r.Method == http.MethodDelete && atomic.AddInt32(&swapped, 1) == 1 {
			_, _ = w.boxes.Patch(bg, "default", sb.ID, "", []byte(`{"metadata":{"finalizers":null}}`))
			_ = w.boxes.Delete(bg, "default", sb.ID)
			repl := &api.Object{Metadata: api.ObjectMeta{Name: sb.ID, Namespace: "default", Labels: map[string]string{LabelID: sb.ID}, Finalizers: []string{core.FinalizerPodCleanup}}}
			one := 1
			_ = repl.SetSpec(core.BatchSandboxSpec{Replicas: &one, PoolRef: "p"})
			if _, err := w.boxes.Create(bg, repl); err != nil {
				t.Error(err)
			}
		}
		return nil
	})
	err := w.svc.Delete(bg, sb.ID)
	// 第一次 DELETE 因 UID 不符被拒绝（409）；重读看到的是新对象，于是删除它自己看到的这个——
	// 关键是：任何一次 DELETE 都没有在 UID 不符时生效。
	if err != nil {
		t.Fatal(err)
	}
	if n := atomic.LoadInt32(&swapped); n != 2 {
		t.Fatalf("应该先被前置条件拒绝一次再重试: DELETE 发了 %d 次", n)
	}
}

func TestConcurrentMetadataPatchesFromManyClientsAllLand(t *testing.T) {
	w := newWorld(t, servertest.NewClock())
	sb := w.create()
	var wg sync.WaitGroup
	const N = 12
	for i := 0; i < N; i++ {
		wg.Add(1)
		go func(i int) {
			defer wg.Done()
			// 两个 Service 实例（两个 server 进程）同时写同一个沙箱
			for {
				_, err := w.svc.PatchMetadata(bg, sb.ID, map[string]*string{fmt.Sprintf("k%d", i): ptr("v")})
				if e, ok := err.(*server.Error); ok && e.Status == 503 {
					continue // 冲突次数用尽，调用方按 Retry-After 重试
				}
				if err != nil {
					t.Error(err)
				}
				return
			}
		}(i)
	}
	wg.Wait()
	got, _ := w.svc.Get(bg, sb.ID)
	if len(got.Metadata) != N+1 { // 默认的 project 加上 N 个
		t.Fatalf("丢了更新: %d 个键 %v", len(got.Metadata), got.Metadata)
	}
}

func TestDriverCannotCauseNegativeSurprises(t *testing.T) {
	// Fail 之后 Delete：Failed → Stopping，原因是用户删除；Finish 之后 404
	w := newWorld(t, servertest.NewClock())
	sb := w.create()
	if err := w.Fail(sb.ID, "oom", "container killed"); err != nil {
		t.Fatal(err)
	}
	got, _ := w.svc.Get(bg, sb.ID)
	if got.Status.State != server.StateFailed || got.Status.Reason != "oom" {
		t.Fatalf("%+v", got.Status)
	}
	w.clk.Advance(time.Second)
	_ = w.svc.Delete(bg, sb.ID)
	got, _ = w.svc.Get(bg, sb.ID)
	if got.Status.State != server.StateStopping || got.Status.Reason != "user_delete" {
		t.Fatalf("%+v", got.Status)
	}
}
```

运行：

```bash
gofmt -l server/; go vet ./server/k8s/ && go test -race -count=1 -v ./server/k8s/ 2>&1 | grep -E '^(--- FAIL|ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
PASS
ok  	example.com/miniosb/server/k8s	2.711s
```

## 第 7 步：整条真实的链路

上面所有的测试里，"控制器"都是测试扮演的。这一步让真的东西全部跑起来：

```
HTTP 客户端 → server（生命周期 API）→ k8s.Service → apiserver
                                                       ↑ watch / 写 status
                            控制器 + 调度器 + GC + kubelet（真的进程）
HTTP 客户端 → ingress（informer 提供路由）→ 沙箱进程
```

"沙箱"是测试二进制自己：kubelet 用 `os/exec` 把它再启动一遍，参数 `-k8s.serve=127.0.0.1:端口` 让它变成一个 HTTP 服务（`TestMain` 里识别这个参数）。四个场景：

1. **创建 → 就绪 → 访问 → 改 metadata → 过滤 → 删除。** 创建响应是 202 Pending；等到 Running（这是真正的调度器、控制器、kubelet 推进的）；问 API 要端口 `P` 的访问地址（uri 模式：`ingress地址/<id>/P`）；**通过 ingress 真的访问到沙箱进程**，响应里有 Pod 名；`PATCH` metadata、按它过滤；`DELETE` 之后对象消失、**端口不再被监听**（进程真的死了）、再访问不通。
2. **到期由控制器执行。** 通过 API 把过期时间设到 1.5 秒后——API 层没有任何定时器，到点是控制器删的对象。
3. **失败的沙箱。** 入口是 `sh -c 'exit 3'`：状态变成 Failed，有原因、消息、迁移时间；不能改 metadata（409）；能删。
4. **请求到达 Pod 时是忠实的。** Pod 的容器名、env、requests（`100m`→100、`64Mi`→64）、重启策略 `Never`、Pod 上的沙箱 ID 标签；创建响应里没有 `image`。

**新建 `server/k8s/e2e_test.go`**

```go
package k8s

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"io"
	"net"
	"net/http"
	"net/http/httptest"
	"os"
	"strings"
	"sync"
	"syscall"
	"testing"
	"time"

	"example.com/miniosb/ingress"
	"example.com/miniosb/internal/kubetest"
	"example.com/miniosb/kube/apiserver"
	"example.com/miniosb/kube/batchsandbox"
	"example.com/miniosb/kube/controller"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/kube/informer"
	"example.com/miniosb/kube/kubelet"
	"example.com/miniosb/kube/scheduler"
	"example.com/miniosb/server"
)

// 端到端里的"沙箱"是测试二进制自己：kubelet 用 os/exec 把它再启动一遍，参数 -k8s.serve=ADDR 让它变成一个 HTTP 服务。
func TestMain(m *testing.M) {
	for _, a := range os.Args[1:] {
		if addr, ok := strings.CutPrefix(a, "-k8s.serve="); ok {
			name := os.Getenv("POD_NAME")
			mux := http.NewServeMux()
			mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) { fmt.Fprintf(w, "hello from %s %s", name, r.URL.Path) })
			if err := http.ListenAndServe(addr, mux); err != nil {
				fmt.Fprintln(os.Stderr, err)
				os.Exit(1)
			}
			return
		}
	}
	os.Exit(m.Run())
}

type trackRT struct {
	inner kubelet.Runtime
	mu    *sync.Mutex
	procs *[]kubelet.Proc
}

func (r trackRT) Start(spec kubelet.ProcSpec) (kubelet.Proc, error) {
	p, err := r.inner.Start(spec)
	if err == nil {
		r.mu.Lock()
		*r.procs = append(*r.procs, p)
		r.mu.Unlock()
	}
	return p, err
}

// stack 是整条真实的链路：
//
//	HTTP 客户端 → server（API）→ k8s.Service → apiserver ← 控制器 / 调度器 / kubelet（真进程）
//	HTTP 客户端 → ingress → 沙箱进程
type stack struct {
	t       *testing.T
	env     *kubetest.Env
	api     *httptest.Server // 生命周期 API
	ingress *httptest.Server
}

func newStack(t *testing.T) *stack {
	t.Helper()
	e := kubetest.New(t, 0, core.NodeResource, core.PodResource, core.LeaseResource, core.BatchSandboxResource, core.PoolResource)
	m := controller.NewManager(e.Client, controller.ManagerOptions{RetryDelay: 20 * time.Millisecond, Logf: t.Logf})
	if _, err := scheduler.New(m, scheduler.Options{RetryAfter: 100 * time.Millisecond}); err != nil {
		t.Fatal(err)
	}
	if _, _, err := batchsandbox.Setup(m, batchsandbox.Options{Workers: 2}); err != nil {
		t.Fatal(err)
	}
	controller.NewGC(m, []controller.ResourceType{{Plural: "batchsandboxes", Kind: core.BatchSandboxKind}, {Plural: "pods", Kind: "Pod"}})

	var mu sync.Mutex
	var procs []kubelet.Proc
	t.Cleanup(func() {
		mu.Lock()
		defer mu.Unlock()
		for _, p := range procs {
			p.Signal(syscall.SIGKILL)
		}
	})
	k, err := kubelet.New(kubelet.Options{
		NodeName: "n1", Client: e.Client, RootDir: t.TempDir(), Logf: t.Logf, PortLo: 46000, PortHi: 46100,
		Runtime: trackRT{inner: kubelet.ExecRuntime{}, mu: &mu, procs: &procs},
	})
	if err != nil {
		t.Fatal(err)
	}
	inf := informer.New(e.Client.Resource("batchsandboxes"), informer.Options{RetryDelay: 20 * time.Millisecond})
	prov, err := ingress.NewBatchSandboxProvider(inf)
	if err != nil {
		t.Fatal(err)
	}
	ctx, cancel := context.WithCancel(context.Background())
	var wg sync.WaitGroup
	wg.Add(3)
	go func() { defer wg.Done(); m.Start(ctx) }()
	go func() { defer wg.Done(); k.Run(ctx) }()
	go func() { defer wg.Done(); inf.Run(ctx) }()
	t.Cleanup(func() { cancel(); wg.Wait() })
	if !inf.WaitForSync(ctx) {
		t.Fatal("informer 没有同步")
	}

	px := ingress.New(ingress.Options{Mode: ingress.ModeURI, Provider: prov})
	ing := httptest.NewServer(px)
	t.Cleanup(ing.Close)

	svc, err := New(Options{Client: e.Client})
	if err != nil {
		t.Fatal(err)
	}
	h, err := server.NewHandler(svc, server.Options{RouteMode: server.RouteURI, Address: strings.TrimPrefix(ing.URL, "http://")})
	if err != nil {
		t.Fatal(err)
	}
	api := httptest.NewServer(h)
	t.Cleanup(api.Close)
	return &stack{t: t, env: e, api: api, ingress: ing}
}

func (s *stack) do(method, path, body string) (int, []byte) {
	s.t.Helper()
	req, _ := http.NewRequest(method, s.api.URL+path, strings.NewReader(body))
	if body != "" {
		req.Header.Set("Content-Type", "application/json")
	}
	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		s.t.Fatal(err)
	}
	defer resp.Body.Close()
	b, _ := io.ReadAll(resp.Body)
	return resp.StatusCode, b
}

func (s *stack) sandbox(id string) (int, server.Sandbox) {
	s.t.Helper()
	code, b := s.do("GET", "/sandboxes/"+id, "")
	var sb server.Sandbox
	_ = json.Unmarshal(b, &sb)
	return code, sb
}

func eventually(t *testing.T, what string, cond func() bool) {
	t.Helper()
	deadline := time.Now().Add(20 * time.Second)
	for time.Now().Before(deadline) {
		if cond() {
			return
		}
		time.Sleep(25 * time.Millisecond)
	}
	t.Fatalf("超时没有等到: %s", what)
}

var selAll = apiserver.Selector{}

func freePort(t *testing.T) int {
	t.Helper()
	l, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		t.Fatal(err)
	}
	defer l.Close()
	return l.Addr().(*net.TCPAddr).Port
}

func (s *stack) createBody(entry []string, extra string) string {
	b, _ := json.Marshal(entry)
	return fmt.Sprintf(`{"image":{"uri":"python:3.11"},"entrypoint":%s,"resourceLimits":{"cpu":"100m","memory":"64Mi"},"timeout":3600,"metadata":{"project":"apollo"}%s}`, b, extra)
}

func (s *stack) create(entry []string) server.CreateResponse {
	s.t.Helper()
	code, b := s.do("POST", "/sandboxes", s.createBody(entry, ""))
	if code != 202 {
		s.t.Fatalf("创建: %d %s", code, b)
	}
	var cr server.CreateResponse
	_ = json.Unmarshal(b, &cr)
	return cr
}

func get(t *testing.T, url string) (int, string) {
	t.Helper()
	resp, err := http.Get(url)
	if err != nil {
		return 0, err.Error()
	}
	defer resp.Body.Close()
	b, _ := io.ReadAll(resp.Body)
	return resp.StatusCode, string(b)
}

func listening(port int) bool {
	c, err := net.DialTimeout("tcp", fmt.Sprintf("127.0.0.1:%d", port), 200*time.Millisecond)
	if err != nil {
		return false
	}
	c.Close()
	return true
}

func TestEndToEndCreateReachDeleteThroughTheRealStack(t *testing.T) {
	s := newStack(t)
	port := freePort(t)
	cr := s.create([]string{os.Args[0], fmt.Sprintf("-k8s.serve=127.0.0.1:%d", port)})
	if cr.Status.State != server.StatePending {
		t.Fatalf("%+v", cr.Status)
	}

	// Pending → Running 是真正的控制器、调度器、kubelet 推进的
	eventually(t, "沙箱 Running", func() bool { _, sb := s.sandbox(cr.ID); return sb.Status.State == server.StateRunning })
	_, sb := s.sandbox(cr.ID)
	if sb.Image == nil || sb.Image.URI != "python:3.11" || sb.Metadata["project"] != "apollo" || sb.ExpiresAt == nil {
		t.Fatalf("%+v", sb)
	}

	// 问 API 怎么访问端口，然后真的通过 ingress 访问到沙箱进程
	code, b := s.do("GET", fmt.Sprintf("/sandboxes/%s/endpoints/%d", cr.ID, port), "")
	var ep server.Endpoint
	_ = json.Unmarshal(b, &ep)
	if code != 200 || ep.Endpoint != fmt.Sprintf("%s/%s/%d", strings.TrimPrefix(s.ingress.URL, "http://"), cr.ID, port) {
		t.Fatalf("%d %s", code, b)
	}
	var body string
	eventually(t, "通过 ingress 访问到沙箱", func() bool {
		var c int
		c, body = get(t, "http://"+ep.Endpoint+"/hello")
		return c == 200
	})
	if !strings.HasPrefix(body, "hello from "+cr.ID+"-0 /hello") {
		t.Fatalf("%q", body)
	}

	// 改 metadata，按它过滤列表
	if code, b := s.do("PATCH", "/sandboxes/"+cr.ID+"/metadata", `{"team":"ml","project":null}`); code != 200 {
		t.Fatalf("%d %s", code, b)
	}
	code, b = s.do("GET", "/sandboxes?metadata=team%3Dml&state=Running", "")
	var lr server.ListResponse
	_ = json.Unmarshal(b, &lr)
	if code != 200 || len(lr.Items) != 1 || lr.Items[0].ID != cr.ID || lr.Items[0].Metadata["project"] != "" {
		t.Fatalf("%d %s", code, b)
	}

	// 删除：先看到 Stopping 或已经清理完，最终 404；进程真的死了
	if code, b := s.do("DELETE", "/sandboxes/"+cr.ID, ""); code != 204 {
		t.Fatalf("%d %s", code, b)
	}
	eventually(t, "沙箱消失", func() bool { c, _ := s.sandbox(cr.ID); return c == 404 })
	eventually(t, "沙箱进程退出", func() bool { return !listening(port) })
	if code, _ := get(t, "http://"+ep.Endpoint+"/hello"); code == 200 {
		t.Fatal("删除之后不该还能访问到")
	}
}

func TestEndToEndExpirationIsEnforcedByTheController(t *testing.T) {
	s := newStack(t)
	port := freePort(t)
	cr := s.create([]string{os.Args[0], fmt.Sprintf("-k8s.serve=127.0.0.1:%d", port)})
	eventually(t, "Running", func() bool { _, sb := s.sandbox(cr.ID); return sb.Status.State == server.StateRunning })

	// 通过 API 把过期时间设到 1.5 秒之后。到点由控制器删除对象——API 层没有任何定时器。
	exp := time.Now().Add(1500 * time.Millisecond).UTC().Format(time.RFC3339Nano)
	if code, b := s.do("POST", "/sandboxes/"+cr.ID+"/renew-expiration", fmt.Sprintf(`{"expiresAt":%q}`, exp)); code != 200 {
		t.Fatalf("%d %s", code, b)
	}
	sawStopping := false
	eventually(t, "到期后沙箱消失", func() bool {
		c, sb := s.sandbox(cr.ID)
		if c == 200 && sb.Status.State == server.StateStopping {
			sawStopping = true
			if sb.Status.Reason != "ttl_expiry" {
				t.Errorf("到期停止的原因: %+v", sb.Status)
			}
		}
		return c == 404
	})
	eventually(t, "进程退出", func() bool { return !listening(port) })
	_ = sawStopping // Stopping 可能短到看不见；原因的检查在看见时才做
}

func TestEndToEndAFailedSandboxIsReportedAndCanBeDeleted(t *testing.T) {
	s := newStack(t)
	cr := s.create([]string{"/bin/sh", "-c", "exit 3"})
	eventually(t, "Failed", func() bool { _, sb := s.sandbox(cr.ID); return sb.Status.State == server.StateFailed })
	_, sb := s.sandbox(cr.ID)
	if sb.Status.Reason == "" || sb.Status.Message == "" || sb.Status.LastTransitionAt == nil {
		t.Fatalf("%+v", sb.Status)
	}
	// 失败的沙箱不能续期、不能改 metadata，但能删
	if code, _ := s.do("PATCH", "/sandboxes/"+cr.ID+"/metadata", `{"a":"1"}`); code != 409 {
		t.Fatal(code)
	}
	if code, _ := s.do("DELETE", "/sandboxes/"+cr.ID, ""); code != 204 {
		t.Fatal(code)
	}
	eventually(t, "消失", func() bool { c, _ := s.sandbox(cr.ID); return c == 404 })
}

func TestEndToEndTheCreationRequestReachesThePodFaithfully(t *testing.T) {
	s := newStack(t)
	port := freePort(t)
	body := s.createBody([]string{os.Args[0], fmt.Sprintf("-k8s.serve=127.0.0.1:%d", port)}, `,"env":{"MODE":"e2e"}`)
	code, b := s.do("POST", "/sandboxes", body)
	if code != 202 {
		t.Fatalf("%d %s", code, b)
	}
	var cr server.CreateResponse
	_ = json.Unmarshal(b, &cr)
	eventually(t, "Pod 出现", func() bool {
		l, _, err := s.env.Store.List("pods", "default", selAll)
		return err == nil && len(l) == 1
	})
	pods, _, _ := s.env.Store.List("pods", "default", selAll)
	var ps core.PodSpec
	_ = pods[0].DecodeSpec(&ps)
	c := ps.Containers[0]
	if c.Name != ContainerName || c.Env["MODE"] != "e2e" || c.Requests.CPUMillis != 100 || c.Requests.MemoryMB != 64 || ps.RestartPolicy != core.RestartNever {
		t.Fatalf("%+v", ps)
	}
	if pods[0].Metadata.Labels[LabelID] != cr.ID {
		t.Fatalf("Pod 上要有沙箱 ID: %v", pods[0].Metadata.Labels)
	}
	if bytes.Contains(b, []byte("python")) {
		t.Fatal("创建响应不该带 image")
	}
	s.do("DELETE", "/sandboxes/"+cr.ID, "")
	eventually(t, "消失", func() bool { c, _ := s.sandbox(cr.ID); return c == 404 })
}
```

运行：

```bash
gofmt -l server/; go vet ./server/k8s/ && go test -race -count=1 -run EndToEnd -v ./server/k8s/ 2>&1 | grep -E '^(---|ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestEndToEndCreateReachDeleteThroughTheRealStack (0.11s)
--- PASS: TestEndToEndExpirationIsEnforcedByTheController (1.58s)
--- PASS: TestEndToEndAFailedSandboxIsReportedAndCanBeDeleted (0.12s)
--- PASS: TestEndToEndTheCreationRequestReachesThePodFaithfully (0.06s)
PASS
ok  	example.com/miniosb/server/k8s	2.885s
```

## 第 8 步：重复运行与竞态

并发的读-改-写、真进程、定时器——最怕十次里出一次。

运行：

```bash
go test -race -count=8 ./server/... 2>&1 | tail -5
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/server	3.897s
ok  	example.com/miniosb/server/k8s	29.891s
?   	example.com/miniosb/server/servertest	[no test files]
```

## 第 9 步：变异验证

57 个变异，每个拆掉一条保护，要求测试变红（必须是真正的 `--- FAIL` 或 panic，编译失败不算）。按保护的内容分：

- **数量换算**：`m` 后缀的含义、向上取整、零、上限（cpu 差一、memory 不检查）、长度上限、正则的结尾锚点、不认识的资源被悄悄丢掉；
- **创建的映射**：凭据写进注解、保留前缀 / 非法键 / 非法值的标签、timeout 回绕与单位、池模式的 entrypoint 与 `poolRef`、平台的 `nodeSelector`、重启策略、finalizer、Pod 模板上的 ID、续期注解；
- **状态推导**：删除与失败的优先级、过期与用户删除的边界、`phase` 与条件、`PodFailed` 为假、就绪阈值、迁移时间的来源；
- **所有权与读取**：标签与名字一致、ID 合法、保留标签漏进 metadata、默认入口的底层数组共享、凭据读出；
- **过滤、排序、分页**：选择器键顺序、下推、内存复检、状态大小写、排序方向与 tie-break、空页；
- **写路径**：重复删除、UID 前置条件、冲突重试、`resourceVersion` 前置条件、`Live` 检查、metadata 上限、无变化也写、删除标签的写法、UTC、亚秒精度；
- **错误与边界**：池存在性、集群原话透传、5xx 与 4xx 的分界、`Retry-After`、404 的翻译、不可能的 ID、别人的对象、请求总时限。

这一次是**先想后跑**：写变异之前，对每一个变异逐个问"哪个测试会抓住它"，答不上来的就是测试的洞。这样在第一次运行之前补上了七个：

- **长度上限被范围检查遮住。** `len(q) > 40` 这一关，对 38 位的巨大数是多余的——后面的 `IsInt64` 会拒绝它。拆掉它测试照样绿，说明这道关要么是死代码、要么测试没覆盖到它独有的作用。独有的作用是：**很长但数值合法**的写法（`0.000…01`，向上取整后是 1m）。加了这个用例。
- **排序的 tie-break。** 契约里创建时间都不同，`ID` 的比较从没被用到；拆掉（甚至反向）测试不会变红。加了"同一时刻创建 6 个，翻三页不重不漏、按 ID 排序"。
- **选择器键顺序。** map 的遍历顺序是随机的：只比较一次，3 个键有六分之一的概率碰巧有序，变异会"偶尔存活"。循环 30 次。
- **没有变化也写。** 多发一个只带 `resourceVersion` 的 PATCH，apiserver 认出是空更新、不涨版本号——**效果上看不出区别**，只有数请求才抓得住它。
- **亚秒精度。** 契约里的时间都是整秒，`RFC3339` 和 `RFC3339Nano` 无法区分。加了带纳秒的续期。
- **不可能的 ID 不去问 apiserver。** 契约用的 ID 都合法，这条防线没人碰过。
- **请求时限。** 最初的测试在时限失效时会**永远挂住**（apiserver 假装卡死），变异会让整个套件超时而不是红灯。测试自己加了保险：放弃的时限到了就判失败。

跑起来之后只有一个问题：**1 个没编译过**——`strings.EqualFold` 换成 `==` 之后 `strings` 包没人用了，改成 `strings.Contains(s, "") && s == …` 保持引用。其余全部被抓住，没有存活的。

**新建 `demo/mutate-k8s.sh`**

```bash
#!/usr/bin/env bash
# 变异测试（O.28）：逐个拆掉 Kubernetes 实现里的一条保护，确认测试套件会变红。
set -u
src=$(cd "$(dirname "$0")/.." && pwd)
rc=0

try() { # try <描述> <server/k8s/ 下的文件> <sed 表达式>
  local desc=$1 file=$2 expr=$3 tmp
  tmp=$(mktemp -d)
  mkdir -p "$tmp/m" && cp -r "$src/go.mod" "$src/kube" "$src/internal" "$src/ingress" "$src/server" "$tmp/m/"
  sed -i "$expr" "$tmp/m/server/k8s/$file"
  if diff -q "$src/server/k8s/$file" "$tmp/m/server/k8s/$file" >/dev/null; then
    echo "✗ 变异没有生效（sed 没匹配到）: $desc"; rc=1; rm -rf "$tmp"; return
  fi
  if (cd "$tmp/m" && go test -count=1 -timeout 120s ./server/k8s/ >"$tmp/out" 2>&1); then
    echo "✗ 变异存活（测试没有发现）: $desc"; rc=1
  elif grep -q "\[build failed\]" "$tmp/out"; then
    echo "✗ 变异根本没编译过，这不算被抓住: $desc"; rc=1; head -3 "$tmp/out" | sed 's/^/    /'
  else
    echo "✓ 变异被抓住: $desc"
    grep -m1 -E -- "--- FAIL|panic" "$tmp/out" | sed 's/^/    /'
  fi
  rm -rf "$tmp"
}

# ---- 数量换算 ----
try '"m" 后缀当成兆' mapping.go 's/"m":  big.NewRat(1, 1000),/"m":  big.NewRat(1000000, 1),/'
try "资源向下取整" mapping.go 's/if m.Sign() > 0 {/if false \&\& m.Sign() > 0 {/'
try "零数量被接受" mapping.go 's/n.Sign() <= 0 ||/n.Sign() < 0 ||/'
try "cpu 上限差一" mapping.go 's/n.Int64() > maxCPUMillis {/n.Int64() >= maxCPUMillis {/'
try "memory 上限不检查" mapping.go 's/n.Int64() > maxMemoryMB {/n.Int64() < 0 {/'
try "数量长度不限制" mapping.go 's/if len(q) > maxQuantity ||/if false \&\& len(q) > maxQuantity ||/'
try "数量后面可以跟任意东西" mapping.go 's/Ei)?\$`)/Ei)?`)/'
try "gpu 之类的资源被悄悄丢掉" mapping.go 's/return rl, server.BadRequest(server.CodeNotSupported, "resourceLimits\[%q\] is not supported: miniosb schedules cpu and memory only", k)/continue/'

# ---- 创建：请求 → BatchSandbox ----
try "镜像仓库凭据写进注解" mapping.go 's/img := server.ImageSpec{URI: req.Image.URI} \/\/ 只拷 URI/img := *req.Image/'
try "注解里的凭据被读出来" mapping.go 's/img.Auth = nil \/\/ .*/_ = img.Auth/'
try "保留前缀的 metadata 可以写成标签" mapping.go 's/if strings.HasPrefix(k, server.ReservedPrefix) || !server.ValidMetadataKey(k) {/if !server.ValidMetadataKey(k) {/'
try "metadata 键不校验" mapping.go 's/ || !server.ValidMetadataKey(k) {/ {/'
try "metadata 值不校验" mapping.go 's/return v == nil || server.ValidMetadataValue(\*v)/return true/'
try "timeout 乘成纳秒会回绕" mapping.go 's/if n < 0 || int64(n) > math.MaxInt64\/int64(time.Second) {/if n < 0 || false \&\& int64(n) > math.MaxInt64\/int64(time.Second) {/'
try "timeout 的单位错成毫秒" mapping.go 's/time.Duration(n) \* time.Second/time.Duration(n) * time.Millisecond/'
try "池模式收下 entrypoint 却不执行" mapping.go 's/if len(entry) > 0 {/if false \&\& len(entry) > 0 {/'
try "池模式忘了写 poolRef" mapping.go 's/spec.PoolRef = pool/_ = pool/'
try "平台约束没有变成 nodeSelector" mapping.go 's/ps.NodeSelector = map\[string\]string{LabelOS: p.OS, LabelArch: p.Arch}/_ = p/'
try "沙箱的 Pod 会被重启" mapping.go 's/RestartPolicy: core.RestartNever/RestartPolicy: core.RestartAlways/'
try "创建时不挂 finalizer（删除 Pending 的沙箱看不到 Stopping）" mapping.go 's/Finalizers: \[\]string{core.FinalizerPodCleanup},/Finalizers: nil,/'
try "Pod 模板上没有沙箱 ID" mapping.go 's/spec.Template = &core.PodTemplate{Labels: map\[string\]string{LabelID: id}, Spec: ps}/spec.Template = \&core.PodTemplate{Spec: ps}/'
try "访问即续期的声明没有写进注解" mapping.go 's/if n := server.RenewExtend(&req); n > 0 {/if n := server.RenewExtend(\&req); n < 0 {/'

# ---- 读取：BatchSandbox → 状态 ----
try "失败的沙箱被删除后仍显示 Failed" mapping.go 's/if d := o.Metadata.DeletionTimestamp; d != nil {/if d := o.Metadata.DeletionTimestamp; d != nil \&\& st.Phase != core.BatchPhaseFailed {/'
try "过期时间正好等于删除时间算成用户删除" mapping.go 's/!e.After(\*d)/e.Before(*d)/'
try "只有 phase=Failed 不算失败" mapping.go 's/ || st.Phase == core.BatchPhaseFailed {/ {/'
try "PodFailed 条件为假也算失败" mapping.go 's/(c != nil \&\& c.Status == "True") || st.Phase/c != nil || st.Phase/'
try "就绪数要大于 1 才算 Running" mapping.go 's/if st.Ready >= 1 {/if st.Ready > 1 {/'
try "Running 的迁移时间不取 Ready 条件" mapping.go 's/if c := st.Condition(core.BatchCondReady); c != nil \&\& c.Status == "True" {/if c := st.Condition(core.BatchCondReady); false \&\& c != nil \&\& c.Status == "True" {/'
try "标签与名字不一致也算我们的" mapping.go 's/ || id != o.Metadata.Name//'
try "不合法的名字也算我们的" mapping.go 's/ || !server.ValidID(id) {/ {/'
try "保留标签漏进 metadata" mapping.go 's/^\t\tif strings.HasPrefix(k, server.ReservedPrefix) {$/\t\tif false \&\& strings.HasPrefix(k, server.ReservedPrefix) {/'
try "默认入口和全局变量共享底层数组" mapping.go 's/append(\[\]string(nil), server.DefaultEntrypoint...)/server.DefaultEntrypoint/'

# ---- 过滤、排序、分页 ----
try "选择器的键顺序随机" mapping.go 's/sort.Strings(keys)/sort.Strings(nil)/'
try "metadata 过滤没有下推" mapping.go 's/parts = append(parts, k+"="+v)/parts = append(parts, k)/'
try "列表不在内存里复检" service.go 's/if !ok || !matches(sb, q) {/if !ok {/'
try "状态过滤区分大小写" service.go 's/strings.EqualFold(s, string(sb.Status.State))/strings.Contains(s, "") \&\& s == string(sb.Status.State)/'
try "列表按创建时间倒序" service.go 's/return match\[i\].CreatedAt.Before(match\[j\].CreatedAt)/return match[i].CreatedAt.After(match[j].CreatedAt)/'
try "时间相同时的顺序反了" service.go 's/return match\[i\].ID < match\[j\].ID/return match[i].ID > match[j].ID/'
try "空表返回 nil 切片" service.go 's/if start >= int64(total) {/if start > int64(total) {/'

# ---- 删除、改 metadata、续期 ----
try "重复删除仍然发 DELETE" service.go 's/if sb.Status.State == server.StateStopping {/if false \&\& sb.Status.State == server.StateStopping {/'
try "删除没有 UID 前置条件" service.go 's/err = s.boxes.DeleteWithUID(ctx, o.Metadata.Namespace, o.Metadata.Name, o.Metadata.UID)/err = s.boxes.Delete(ctx, o.Metadata.Namespace, o.Metadata.Name)/'
try "写冲突不重试" service.go 's/case api.IsConflict(err):/case false \&\& api.IsConflict(err):/'
try "写没有 resourceVersion 前置条件" service.go 's/meta := map\[string\]any{"resourceVersion": o.Metadata.ResourceVersion}/meta := map[string]any{}/'
try "不检查沙箱是否活着" service.go 's/if !sb.Status.State.Live() {/if false \&\& !sb.Status.State.Live() {/'
try "metadata 数量不设上限" service.go 's/if len(merged) > server.MaxMetadataKeys {/if false \&\& len(merged) > server.MaxMetadataKeys {/'
try "没有变化也写" service.go 's/if len(labels) == 0 {/if false \&\& len(labels) == 0 {/'
try "删除标签写成空串" service.go 's/labels\[k\] = nil \/\/ .*/labels[k] = ""/'
try "续期的时间不转成 UTC" service.go 's/^\tt = t.UTC()$/\t_ = t/'
try "续期丢掉亚秒精度" service.go 's/t.Format(time.RFC3339Nano)/t.Format(time.RFC3339)/'

# ---- 错误翻译与边界 ----
try "引用的池不存在也照样创建" service.go 's/if _, err := s.pools.Get(ctx, s.opt.Namespace, pool); err != nil {/if _, err := s.pools.Get(ctx, s.opt.Namespace, pool); false \&\& err != nil {/'
try "集群拒绝的原话透给客户端" service.go 's/"the cluster rejected this sandbox specification")/"%v", err)/'
try "apiserver 的 503 被当成 500" service.go 's/se.Code >= 400 \&\& se.Code < 500:/se.Code >= 400:/'
try "503 不带 Retry-After" service.go 's/, RetryAfter: 1}/}/'
try "不存在的 apiserver 对象不翻译成 404" service.go 's/errors.As(err, \&se) \&\& se.Reason == api.ReasonNotFound:/false:/'
try "不可能存在的 ID 也去问 apiserver" service.go 's/if !server.ValidID(id) {/if false \&\& !server.ValidID(id) {/'
try "别人的对象也能取到" service.go '/sb, ok := ToSandbox(o)$/{n;s/if !ok {/if false \&\& !ok {/}'
try "请求没有总时限" service.go 's/return context.WithTimeout(parent, s.opt.RequestTimeout)/return context.WithCancel(parent)/'

exit $rc
```

运行：

```bash
bash demo/mutate-k8s.sh 2>&1 | grep -v '^    '
```

你应该看到（节选，时间/数字会略有出入）：

```
✓ 变异被抓住: "m" 后缀当成兆
✓ 变异被抓住: 资源向下取整
✓ 变异被抓住: 零数量被接受
✓ 变异被抓住: cpu 上限差一
✓ 变异被抓住: memory 上限不检查
✓ 变异被抓住: 数量长度不限制
✓ 变异被抓住: 数量后面可以跟任意东西
✓ 变异被抓住: gpu 之类的资源被悄悄丢掉
✓ 变异被抓住: 镜像仓库凭据写进注解
✓ 变异被抓住: 注解里的凭据被读出来
✓ 变异被抓住: 保留前缀的 metadata 可以写成标签
✓ 变异被抓住: metadata 键不校验
✓ 变异被抓住: metadata 值不校验
✓ 变异被抓住: timeout 乘成纳秒会回绕
✓ 变异被抓住: timeout 的单位错成毫秒
✓ 变异被抓住: 池模式收下 entrypoint 却不执行
✓ 变异被抓住: 池模式忘了写 poolRef
✓ 变异被抓住: 平台约束没有变成 nodeSelector
✓ 变异被抓住: 沙箱的 Pod 会被重启
✓ 变异被抓住: 创建时不挂 finalizer（删除 Pending 的沙箱看不到 Stopping）
✓ 变异被抓住: Pod 模板上没有沙箱 ID
✓ 变异被抓住: 访问即续期的声明没有写进注解
✓ 变异被抓住: 失败的沙箱被删除后仍显示 Failed
✓ 变异被抓住: 过期时间正好等于删除时间算成用户删除
✓ 变异被抓住: 只有 phase=Failed 不算失败
✓ 变异被抓住: PodFailed 条件为假也算失败
✓ 变异被抓住: 就绪数要大于 1 才算 Running
✓ 变异被抓住: Running 的迁移时间不取 Ready 条件
✓ 变异被抓住: 标签与名字不一致也算我们的
✓ 变异被抓住: 不合法的名字也算我们的
✓ 变异被抓住: 保留标签漏进 metadata
✓ 变异被抓住: 默认入口和全局变量共享底层数组
✓ 变异被抓住: 选择器的键顺序随机
✓ 变异被抓住: metadata 过滤没有下推
✓ 变异被抓住: 列表不在内存里复检
✓ 变异被抓住: 状态过滤区分大小写
✓ 变异被抓住: 列表按创建时间倒序
✓ 变异被抓住: 时间相同时的顺序反了
✓ 变异被抓住: 空表返回 nil 切片
✓ 变异被抓住: 重复删除仍然发 DELETE
✓ 变异被抓住: 删除没有 UID 前置条件
✓ 变异被抓住: 写冲突不重试
✓ 变异被抓住: 写没有 resourceVersion 前置条件
✓ 变异被抓住: 不检查沙箱是否活着
✓ 变异被抓住: metadata 数量不设上限
✓ 变异被抓住: 没有变化也写
✓ 变异被抓住: 删除标签写成空串
✓ 变异被抓住: 续期的时间不转成 UTC
✓ 变异被抓住: 续期丢掉亚秒精度
✓ 变异被抓住: 引用的池不存在也照样创建
✓ 变异被抓住: 集群拒绝的原话透给客户端
✓ 变异被抓住: apiserver 的 503 被当成 500
✓ 变异被抓住: 503 不带 Retry-After
✓ 变异被抓住: 不存在的 apiserver 对象不翻译成 404
✓ 变异被抓住: 不可能存在的 ID 也去问 apiserver
✓ 变异被抓住: 别人的对象也能取到
✓ 变异被抓住: 请求没有总时限
```

运行：

```bash
go build ./... && go vet ./server/... ./cmd/server/ ./internal/... && go test -race -count=1 ./server/... ./ingress/... ./kube/batchsandbox/... 2>&1 | tail -8
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/server	1.414s
ok  	example.com/miniosb/server/k8s	5.190s
?   	example.com/miniosb/server/servertest	[no test files]
ok  	example.com/miniosb/ingress	7.865s
ok  	example.com/miniosb/ingress/ws	1.602s
ok  	example.com/miniosb/kube/batchsandbox	14.384s
```

## 这一课留下的缺口

1. **没有 informer 缓存。** 每个 `Get`、`List` 都是一次 apiserver 往返；`List` 取回命名空间里所有沙箱再在内存里排序分页，沙箱多了是 O(n)。生产实现应该像 ingress 那样用 informer 做本地缓存（读本地，写直连），代价是读到的可能是旧状态——而 O.27 的契约里 Create 之后立刻 Get 必须成功，所以缓存要做到"写后读自己"。
2. **没有创建超时。** 沙箱卡在 Pending（镜像拉不下来、没有节点放得下）会永远是 Pending。上游有 `provision_timeout`：到时间没就绪就标成 Failed。这需要一个"谁来判定超时"的决定——服务端定时扫，还是控制器。
3. **`env` 明文存在 Pod 模板里。** 令牌之类的环境变量应该放 Secret 再引用；和镜像凭据一样的问题，只是这里没有挡住。
4. **镜像只是元数据。** miniosb 没有容器运行时，kubelet 只是起进程——`image` 记下来、读出来，但没有任何东西去拉它。
5. **两个时钟。** `expireTime` 用服务端的时钟，创建时间由 apiserver 盖。多台机器时钟漂移时 `expiresAt - createdAt` 与 `timeout` 会差一个漂移量。更稳妥的做法是让 apiserver 或控制器按 `spec.timeoutSeconds` 自己算。
6. **没有认证、租户、配额。** 任何能连上 API 的人都能操作命名空间里的所有沙箱，数量没有限制——这是 O.29。
7. **没有可执行的二进制。** `cmd/server` 还是内存运行时：miniosb 的 apiserver、控制器、kubelet 目前只在测试里被组装起来。把它们装成一个可以 `go run` 的整体是 O.31（总装）的事。
8. **整个命名空间是一个信任域。** 标签约定能防住误操作，防不住有 `kubectl` 权限的恶意者（他可以伪造标签）。真正的隔离靠 RBAC 与命名空间。

下一课（O.29）：给 API 加上身份——API Key、租户隔离、配额、审计。

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 把状态存进对象 | 与真实状态不一致；每次读时从对象现状推导 |
| Failed 排在 Stopping 前面 | 失败的沙箱被 DELETE 后状态不变，客户端以为没生效而反复重试；删除中必须优先显示 Stopping |
| 列出命名空间里所有 BatchSandbox | 会列出别人创建的对象；没有 id 标签或标签与名字不一致的，对 API 不存在 |
| 用户 metadata 可以改 `opensandbox.io/id` | PATCH 一下就能改变对象身份或抢占别人的 ID；保留键禁止用户触碰 |
| 创建后立刻读缓存 | 缓存滞后读不到刚写的对象；写后读要有一致性处理 |

## 思考题

1. （原理）为什么状态必须推导而不是存储？
2. （变形）`timeout` 为什么变成绝对的 `expireTime`？
3. （场景）列表里偶尔看不到刚创建的沙箱？

## 艾宾浩斯复习区

**次日**：不看代码，说出 API 字段到 BatchSandbox 的主要映射，以及状态的推导优先级。
**第 4 天**：手写 `deriveState(obj) State`，并用表格测试覆盖删除中失败、失败、就绪、Pending 四类。

- 答案要点（先自己做，再看答案）
    1. 存一份状态就多了一个会和现实不一致的副本；所有状态都由对象现状（deletionTimestamp、控制器报告、Pod 就绪）决定，单一事实来源。
    2. 控制器按绝对时间删除，不依赖 API 进程存活；绝对时间也让续期、重启后的行为都无歧义。
    3. informer 缓存滞后；契约测试要求写后读一致，所以 Service 实现需要对刚写的对象做直读或等待缓存追上。

> ⚠️
>
> **需核对**：映射关系是本课的设计，OpenSandbox 的 Kubernetes provider 的注解名与字段可能不同，以官方为准。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.27 Server：生命周期 API 骨架](O.27-Server%EF%BC%9A%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F-API-%E9%AA%A8%E6%9E%B6.md)　｜　下一篇：[O.29 Server：身份、租户与配额](O.29-Server%EF%BC%9A%E8%BA%AB%E4%BB%BD%E3%80%81%E7%A7%9F%E6%88%B7%E4%B8%8E%E9%85%8D%E9%A2%9D.md)
