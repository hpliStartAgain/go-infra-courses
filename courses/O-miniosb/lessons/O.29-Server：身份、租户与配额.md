# O.29 Server：身份、租户与配额

> 必修 ｜ 建议 240 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 240 分钟｜前置：O.28｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

补上“谁在调用、能碰什么、能用多少、做过什么”：**认证**（API 密钥，服务端只存 SHA-256，所有失败同一个响应，认证排在路由之前）、**租户隔离**（别人的沙箱是和不存在完全相同的 404，不是 403）、**配额**（每租户活跃沙箱数上限，429，预检在创建之前）、**审计**（身份+路由+沙箱 ID+结果，不含任何请求内容与密钥）。先说威胁再写代码：没有密钥的人、想看别人东西的租户、想把集群吃光的租户、拿到密钥文件或日志的人。几个刻意决定：空租户也是租户（失败关闭）、租户不是 API 的一部分、租户是命名空间内的逻辑隔离。

## 为什么要有这一课（和你的工作的联系）

这是多租户平台最核心的一课。404 vs 403、认证排在路由前、字节相同的失败响应——这些都是“不给攻击者任何探测信号”的具体做法，你以后审查任何 API 网关都能直接套用。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `29-o29`。
O.28 之后，API 背后是真的 Kubernetes 运行时了——但**任何能连上 8080 端口的人**都能创建、查看、删除所有人的沙箱，而且想建多少建多少。这一课补上“谁在调用、能碰什么、能用多少、做过什么”：

| 问题 | 机制 | 失败时 |
| --- | --- | --- |
| 你是谁 | API 密钥（请求头），服务端只存 SHA-256 | 401，所有原因同一个响应 |
| 你能碰什么 | 租户：一把密钥属于一个租户，租户只看得见自己的沙箱 | 别人的沙箱 = 不存在（404，不是 403） |
| 你能用多少 | 每租户活跃沙箱数上限 | 429，且不去创建 |
| 你做过什么 | 审计：身份 + 路由 + 沙箱 ID + 结果，不含任何请求内容 | sink 出问题不影响请求 |

## 先说威胁，再写代码

写之前先问：**攻击者是谁、想要什么**。这一课防的是四类人：

1. **没有密钥的人**——想知道有什么接口、有没有某个沙箱。所以：认证排在路由**之前**（对一个不存在的路径，也是 401，不是 404——否则 401/404 的差别就是接口探测器）；唯一例外是精确的 `GET /health`（探活没有密钥）；所有失败是**字节相同**的同一个响应（“没带”“不存在”“已吊销”“已过期”不能让人分辨出一把密钥曾经存在过）。
2. **有密钥、想看别人东西的租户**——所以：别人的沙箱是 404，而且和一个根本不存在的 ID **完全一样**的 404。403 会告诉他“这个 ID 存在，只是不给你看”，等于给了他一个枚举 ID 的工具。
3. **有密钥、想把集群吃光的租户**——所以：配额。而且预检要在**创建之前**拦住：一个超限的租户每秒狂发 `create`，不该让集群每秒建一堆 Pod 再删掉。
4. **拿到了密钥文件或日志的人**——所以：文件里只有哈希；日志和审计里只有密钥的**名字**（ID），从来没有密钥本身、请求体、查询串。

几个刻意的决定，先说在前面，免得读代码时疑惑：

- **空租户也是一个租户。** 没开认证时，所有请求的租户是空串。如果“空 = 不过滤”，那么任何一条忘了把租户放进 context 的代码路径，就会看到**所有人**的沙箱。所以空串只拥有“没有主人”的沙箱，看不到任何有主的——**失败时是关闭的**。
- **租户不是 API 的一部分。** `Sandbox.Tenant` 是 `json:"-"`：它不出现在任何响应里，也不能由客户端指定（它来自密钥）。
- **租户是命名空间内的逻辑隔离。** 靠标签和服务端的检查，不靠 RBAC。能 `kubectl` 的人可以绕过它（见最后的缺口）。

## 第 1 步：身份的类型，和 handler 里的认证入口

`tenant.go` 定义这一课所有包共用的几样东西：

- `WithTenant` / `TenantFrom`：租户放在 context 里，**每个 `Service` 实现都按它划分可见范围**。接口签名一个字没改——O.27 的 `Service` 方法本来就带 `ctx`，现在才有人读它。
- `Authenticator`：`Authenticate(r) (Principal, error)`。失败返回 `*server.Error`（401），handler **不改写它**——所以“所有失败长得一样”是实现者的责任（下面的 `auth` 包做到了），不是 handler 替它们兜底。
- `AuditEvent` 和它的字段。注意它**没有**的东西：请求体、查询串、任何请求头。镜像仓库密码、环境变量里的令牌、API 密钥本身，都走在这些地方。审计记录**在类型上就装不下**它们，比“记的时候小心点”可靠。
- `auditInfo`：一个放在 context 里的小结构，让 handler 下游（`create`、`writeErr`）把“创建出来的沙箱 ID”“错误码”写回给最外层的审计。

`chain()` 的改动是整个认证的核心，值得逐段看：

1. 最外层先装上 `auditInfo`，defer 里（不管是正常返回、认证失败还是 panic）发审计；
2. **认证排在 cleanPath 和 mux 之前**；
3. `Authenticate` 本身 panic 了怎么办？它在 defer 的保护范围内：请求以 500 结束，**没有被放行**，panic 的细节只进日志；
4. `writeErr` 对 401 加上 `WWW-Authenticate: Bearer realm="opensandbox"`（RFC 9110 要求 401 带挑战头），并把错误码记进 `auditInfo`。

**新建 `server/tenant.go`**

```go
package server

import (
	"context"
	"net/http"
	"time"
)

// ---- 租户 ----

type tenantKey struct{}

// WithTenant 返回携带租户的 context。Service 的每个实现都按它划分可见范围：
// 一个租户只能看到、操作自己创建的沙箱；别人的沙箱对它来说**不存在**（404，不是 403——403 会泄漏"这个 ID 存在"）。
func WithTenant(ctx context.Context, tenant string) context.Context {
	return context.WithValue(ctx, tenantKey{}, tenant)
}

// TenantFrom 取出 context 里的租户；没有则空串。
//
// 空串**也是一个租户**：它只拥有"没有租户"的沙箱（没开认证时创建的），看不到任何有主的沙箱。
// 这样即使某条代码路径忘了把租户放进 context，它看到的也只是空集，而不是所有人的沙箱——失败时是关闭的。
func TenantFrom(ctx context.Context) string {
	t, _ := ctx.Value(tenantKey{}).(string)
	return t
}

// ValidTenant：租户名要能放进 Kubernetes 标签的值（≤63 个字符的 [A-Za-z0-9-_.]，首尾是字母数字），并且不能为空。
func ValidTenant(t string) bool { return t != "" && ValidMetadataValue(t) }

// ---- 身份与审计 ----

// Principal 是经过认证的调用方：用哪把密钥，属于哪个租户。
type Principal struct {
	KeyID  string // 密钥的名字（不是密钥本身）
	Tenant string
}

// Authenticator 认证一个请求。失败时返回 *Error（401）；handler 不会改写它——
// 所以"缺失""不存在""已禁用""已过期"必须由实现自己统一成同一个响应，否则调用方可以拿它当探测工具。
type Authenticator interface {
	Authenticate(r *http.Request) (Principal, error)
}

// AuditEvent 是一条审计记录：谁（密钥 + 租户）、对什么（路由 + 沙箱 ID）、结果如何。
//
// 它**不含**：请求体、查询串、请求头（里面有密钥、镜像仓库密码、环境变量里的令牌）、
// 客户端自报的任何东西（X-Forwarded-For 之类——不可信）。
type AuditEvent struct {
	Time          time.Time
	RequestID     string
	Authenticated bool
	KeyID, Tenant string
	Method, Route string // Route 是匹配到的路由模式（"POST /sandboxes/{id}/renew-expiration"），不是原始路径
	SandboxID     string
	Status        int
	ErrorCode     string // 失败时的错误码
	Duration      time.Duration
	Remote        string // 连接的对端地址（只有主机部分）
}

type auditKey struct{}

// auditInfo 是一次请求里随着处理逐步填上的审计信息（一个请求只在一个 goroutine 里处理，不需要锁）。
type auditInfo struct {
	principal Principal
	authed    bool
	sandbox   string
	code      string
}

func auditOf(r *http.Request) *auditInfo {
	i, _ := r.Context().Value(auditKey{}).(*auditInfo)
	return i
}
```

**修改 `server/errors.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	CodeInternal         = "SANDBOX::INTERNAL_ERROR"
	CodeUnavailable      = "SANDBOX::SERVICE_UNAVAILABLE" // 依赖的后端（Kubernetes apiserver）暂时不可用；带 Retry-After，客户端可以重试
```

新：

```go
	CodeInternal         = "SANDBOX::INTERNAL_ERROR"
	CodeUnauthorized     = "SANDBOX::UNAUTHORIZED"        // 401：没有密钥或密钥无效（四种原因同一个响应）
	CodeQuotaExceeded    = "SANDBOX::QUOTA_EXCEEDED"      // 429：租户的活跃沙箱数已达上限
	CodeUnavailable      = "SANDBOX::SERVICE_UNAVAILABLE" // 依赖的后端（Kubernetes apiserver）暂时不可用；带 Retry-After，客户端可以重试
```

**修改 `server/handler.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	"mime"
	"net/http"
```

新：

```go
	"mime"
	"net"
	"net/http"
```

旧：

```go
	Logger       *slog.Logger
}
```

新：

```go
	Logger       *slog.Logger
	// Auth 认证每个请求（GET /health 除外）。nil = 不认证：所有请求都是匿名的（租户为空）——只适合本地开发。
	Auth Authenticator
	// Audit 接收审计记录。nil = 不审计。它在请求处理的路径上同步调用：必须快，不能阻塞。
	Audit func(AuditEvent)
}
```

旧：

```go
		w.Header().Set("X-Request-ID", id)
		r = r.WithContext(contextWithID(r, id))
		rec := &recorder{ResponseWriter: w, status: http.StatusOK}
```

新：

```go
		w.Header().Set("X-Request-ID", id)
		info := &auditInfo{}
		r = r.WithContext(context.WithValue(contextWithID(r, id), auditKey{}, info))
		rec := &recorder{ResponseWriter: w, status: http.StatusOK}
```

旧：

```go
			h.opt.Logger.Info("server: request", "request_id", id, "method", r.Method, "route", r.Pattern, "status", rec.status, "duration", time.Since(start))
		}()
		// 路径里有 //、/./、/../ 的请求：ServeMux 会回一个 301 重定向到"清理过的"路径。
```

新：

```go
			h.opt.Logger.Info("server: request", "request_id", id, "method", r.Method, "route", r.Pattern, "status", rec.status, "duration", time.Since(start))
			h.emitAudit(r, id, rec.status, time.Since(start), info)
		}()
		// 认证排在最前面（健康检查除外）：没有身份的请求，连"路径规不规范""有没有这个接口"都不该知道——
		// 否则它能靠 404 和 401 的区别探测出哪些接口存在。
		if h.opt.Auth != nil && !isHealth(r) {
			p, err := h.opt.Auth.Authenticate(r)
			if err != nil {
				h.writeErr(rec, r, err)
				return
			}
			info.principal, info.authed = p, true
			r = r.WithContext(WithTenant(r.Context(), p.Tenant))
		}
		// 路径里有 //、/./、/../ 的请求：ServeMux 会回一个 301 重定向到"清理过的"路径。
```

旧：

```go
		h.mux.ServeHTTP(rec, r)
	})
}

```

新：

```go
		h.mux.ServeHTTP(rec, r)
	})
}

func isHealth(r *http.Request) bool { return r.Method == http.MethodGet && r.URL.Path == "/health" }

// emitAudit 发一条审计记录。审计的失败（sink 崩了）不能变成请求的失败。
func (h *Handler) emitAudit(r *http.Request, id string, status int, d time.Duration, info *auditInfo) {
	if h.opt.Audit == nil || isHealth(r) {
		return
	}
	sandbox := info.sandbox
	if sandbox == "" {
		sandbox = truncate(r.PathValue("id"), 64) // 路径里的 ID 是客户端写的：截断，免得一个超长的路径撑爆日志
	}
	host, _, err := net.SplitHostPort(r.RemoteAddr)
	if err != nil {
		host = r.RemoteAddr
	}
	ev := AuditEvent{
		Time: h.opt.Now(), RequestID: id, Authenticated: info.authed, KeyID: info.principal.KeyID, Tenant: info.principal.Tenant,
		Method: r.Method, Route: r.Pattern, SandboxID: sandbox, Status: status, ErrorCode: info.code, Duration: d, Remote: host,
	}
	defer func() {
		if p := recover(); p != nil {
			h.opt.Logger.Error("server: audit sink panicked", "request_id", id, "panic", fmt.Sprint(p))
		}
	}()
	h.opt.Audit(ev)
}

```

旧：

```go
		w.Header().Set("Allow", e.Allow)
	}
```

新：

```go
		w.Header().Set("Allow", e.Allow)
	}
	if e.Status == http.StatusUnauthorized {
		w.Header().Set("WWW-Authenticate", `Bearer realm="opensandbox"`) // 401 必须带挑战头（RFC 9110）
	}
	if info := auditOf(r); info != nil {
		info.code = e.Code
	}
```

旧：

```go
		h.writeErr(w, r, err)
		return
	}
	w.Header().Set("Location", "/sandboxes/"+sb.ID)
```

新：

```go
		h.writeErr(w, r, err)
		return
	}
	if info := auditOf(r); info != nil {
		info.sandbox = sb.ID // 创建的沙箱 ID 在响应里，不在请求里
	}
	w.Header().Set("Location", "/sandboxes/"+sb.ID)
```

**修改 `server/types.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	CreatedAt  time.Time         `json:"createdAt"`
}
```

新：

```go
	CreatedAt  time.Time         `json:"createdAt"`
	// Tenant 是沙箱的所有者（O.29）。它不出现在 API 里：调用方只能看到自己的沙箱，告诉他"属于你"没有信息量。
	Tenant string `json:"-"`
}
```

运行：

```bash
gofmt -l server/; go vet ./server/ && go test -count=1 ./server/ 2>&1 | tail -5
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/server	0.084s
```

原来的测试照常通过——没配 `Auth` 就是不认证，行为和 O.28 一模一样。

## 第 2 步：Memory 实现的租户范围，和跨实现的“租户契约”

`Memory` 的改动很小：创建时从 ctx 记下租户；`owned(ctx, id)` 是**唯一**的“取出一条属于调用方的记录”的入口，`Get`/`Delete`/`PatchMetadata`/`Renew` 都经过它；`List` 按租户过滤。别的租户的沙箱和不存在的沙箱走**同一条返回路径**——不是“两条路径恰好返回相同的东西”，而是同一条。

契约放在 `servertest`（O.28 建的、所有实现共享的包）里：`RunTenantContract`。它检查的是**行为**，而且每条都是攻击者视角：

1. **别人的沙箱读、删、改 metadata、续期，全是 404，消息逐字和“不存在”一致**（只有调用方自己写的 ID 不同）。越权尝试之后，沙箱**原封不动**。
2. **列表、总数、分页**都只算自己的。`total` 泄漏别人有多少，也是泄漏。
3. **改 metadata 改不了归属**：用户 metadata 里写 `tenant=beta`、甚至往保留前缀下写 `opensandbox.io/tenant`，都不会让 beta 拿到它。
4. **空租户是一个租户**。
5. 生命周期（Settle → Running → 删除 → 消失）在租户下照常工作。

**新建 `server/servertest/tenant_contract.go`**

```go
package servertest

import (
	"context"
	"reflect"
	"testing"
	"time"

	"example.com/miniosb/server"
)

// RunTenantContract 是租户隔离的契约：任何 Service 实现，只要按 ctx 里的租户划分可见范围，就该通过它。
//
// 核心要求有两条：
//  1. 别人的沙箱 = 不存在。不是 403——403 会告诉调用方"这个 ID 存在"，等于给了一个探测工具。
//     所以"别人的"和"根本没有的"必须返回**完全相同**的错误（状态码、错误码、消息）。
//  2. 空租户（没开认证、或哪条路径忘了设置租户）也只是一个租户：只拥有无主的沙箱，看不到任何有主的。失败是关闭的。
func RunTenantContract(t *testing.T, mk func(t *testing.T, clk *FakeClock) (server.Service, Driver)) {
	t.Helper()
	type world struct {
		svc        server.Service
		drv        Driver
		clk        *FakeClock
		a, b, anon context.Context
	}
	run := func(name string, f func(t *testing.T, w *world)) {
		t.Run(name, func(t *testing.T) {
			clk := NewClock()
			svc, drv := mk(t, clk)
			f(t, &world{svc: svc, drv: drv, clk: clk,
				a:    server.WithTenant(context.Background(), "alpha"),
				b:    server.WithTenant(context.Background(), "beta"),
				anon: context.Background()})
		})
	}
	create := func(t *testing.T, w *world, ctx context.Context, meta ...string) *server.Sandbox {
		t.Helper()
		r := ValidRequest()
		withMeta(meta...)(&r)
		sb, err := w.svc.Create(ctx, r)
		if err != nil {
			t.Fatal(err)
		}
		w.clk.Advance(time.Millisecond) // 创建时间互不相同，列表的顺序才有定义
		return sb
	}

	run("别的租户读写删都是 404，并且和不存在的 ID 完全一样", func(t *testing.T, w *world) {
		sb := create(t, w, w.a)
		_, errMissing := w.svc.Get(w.b, "no-such-sandbox")
		wantErr(t, errMissing, 404, server.CodeNotFound)
		missingMsg := errMissing.(*server.Error).Message

		same := func(op string, err error) {
			t.Helper()
			e, ok := err.(*server.Error)
			if !ok || e.Status != 404 || e.Code != server.CodeNotFound {
				t.Fatalf("%s: 别人的沙箱应该是 404，得到 %v", op, err)
			}
			// 消息里只能有调用方自己给的 ID，不能多出任何"它存在"的痕迹。
			want := missingMsg
			if e.Message != replaceID(want, "no-such-sandbox", sb.ID) {
				t.Fatalf("%s: 消息 %q 和不存在时的 %q 不一样", op, e.Message, want)
			}
		}
		_, err := w.svc.Get(w.b, sb.ID)
		same("get", err)
		same("delete", w.svc.Delete(w.b, sb.ID))
		v := "x"
		_, err = w.svc.PatchMetadata(w.b, sb.ID, map[string]*string{"k": &v})
		same("patch", err)
		_, err = w.svc.Renew(w.b, sb.ID, w.clk.Now().Add(2*time.Hour))
		same("renew", err)

		// 越权尝试之后，沙箱原封不动。
		got, err := w.svc.Get(w.a, sb.ID)
		if err != nil {
			t.Fatal(err)
		}
		if !reflect.DeepEqual(got, sb) {
			t.Fatalf("被别人动过:\n%+v\n%+v", got, sb)
		}
	})

	run("列表只含自己的，总数和分页也只算自己的", func(t *testing.T, w *world) {
		var as, bs []string
		for i := 0; i < 5; i++ {
			as = append(as, create(t, w, w.a, "n", "a").ID)
			if i < 3 {
				bs = append(bs, create(t, w, w.b, "n", "b").ID)
			}
		}
		anon := create(t, w, w.anon)

		list := func(ctx context.Context, q server.ListQuery) ([]server.Sandbox, int) {
			t.Helper()
			if q.Page == 0 {
				q.Page = 1
			}
			if q.PageSize == 0 {
				q.PageSize = 100
			}
			items, total, err := w.svc.List(ctx, q)
			if err != nil {
				t.Fatal(err)
			}
			return items, total
		}
		items, total := list(w.a, server.ListQuery{})
		if total != 5 || !reflect.DeepEqual(ids(items), as) {
			t.Fatalf("alpha: total %d %v want %v", total, ids(items), as)
		}
		items, total = list(w.b, server.ListQuery{})
		if total != 3 || !reflect.DeepEqual(ids(items), bs) {
			t.Fatalf("beta: total %d %v want %v", total, ids(items), bs)
		}
		items, total = list(w.anon, server.ListQuery{})
		if total != 1 || items[0].ID != anon.ID {
			t.Fatalf("匿名只该看到无主的沙箱: total %d %v", total, ids(items))
		}
		// 分页的总数不能泄漏别人有多少。
		items, total = list(w.a, server.ListQuery{Page: 2, PageSize: 2})
		if total != 5 || !reflect.DeepEqual(ids(items), as[2:4]) {
			t.Fatalf("分页: total %d %v", total, ids(items))
		}
		// 过滤条件撞上别人的 metadata，也只能看到自己的。
		items, total = list(w.a, server.ListQuery{Metadata: map[string]string{"n": "b"}})
		if total != 0 || len(items) != 0 {
			t.Fatalf("alpha 不该通过 metadata 过滤看到 beta 的: %v", ids(items))
		}
	})

	run("租户不出现在响应的 JSON 里，也改不了归属", func(t *testing.T, w *world) {
		sb := create(t, w, w.a)
		if sb.Tenant != "alpha" {
			t.Fatalf("Sandbox.Tenant = %q", sb.Tenant)
		}
		// 把沙箱的 metadata 改成"租户"字样，不能改变归属。
		v := "beta"
		if _, err := w.svc.PatchMetadata(w.a, sb.ID, map[string]*string{"tenant": &v}); err != nil {
			t.Fatal(err)
		}
		if _, err := w.svc.Get(w.b, sb.ID); err == nil {
			t.Fatal("metadata 里写 tenant=beta 不该让 beta 拿到它")
		}
		// 保留前缀下的键不能用来伪造归属。接受还是拒绝由各实现自己决定（HTTP 层在更前面就拒绝了），
		// 但不管哪种，归属都不能变。
		fake := "beta"
		_, _ = w.svc.PatchMetadata(w.a, sb.ID, map[string]*string{"opensandbox.io/tenant": &fake})
		if _, err := w.svc.Get(w.b, sb.ID); err == nil {
			t.Fatal("伪造归属成功了")
		}
	})

	run("空租户是一个租户：看不到有主的，也不会被有主的看到", func(t *testing.T, w *world) {
		owned := create(t, w, w.a)
		free := create(t, w, w.anon)
		if _, err := w.svc.Get(w.anon, owned.ID); err == nil {
			t.Fatal("匿名读到了有主的沙箱")
		}
		if _, err := w.svc.Get(w.a, free.ID); err == nil {
			t.Fatal("有主的租户读到了无主的沙箱")
		}
		if err := w.svc.Delete(w.anon, owned.ID); err == nil {
			t.Fatal("匿名删掉了有主的沙箱")
		}
		if _, err := w.svc.Get(w.a, owned.ID); err != nil {
			t.Fatal(err)
		}
	})

	run("沙箱的生命周期不受租户影响：过期、结束照常工作", func(t *testing.T, w *world) {
		sb := create(t, w, w.a)
		if err := w.drv.Settle(sb.ID); err != nil {
			t.Fatal(err)
		}
		got, err := w.svc.Get(w.a, sb.ID)
		if err != nil || got.Status.State != server.StateRunning {
			t.Fatalf("%v %+v", err, got)
		}
		if err := w.svc.Delete(w.a, sb.ID); err != nil {
			t.Fatal(err)
		}
		if err := w.drv.Finish(sb.ID); err != nil {
			t.Fatal(err)
		}
		if _, err := w.svc.Get(w.a, sb.ID); err == nil {
			t.Fatal("已经结束的沙箱还在")
		}
	})
}

// replaceID 把消息里的 ID 换成另一个，用来比较"消息里只有调用方自己给的 ID"。
func replaceID(msg, from, to string) string {
	out := []byte{}
	for i := 0; i < len(msg); {
		if i+len(from) <= len(msg) && msg[i:i+len(from)] == from {
			out = append(out, to...)
			i += len(from)
			continue
		}
		out = append(out, msg[i])
		i++
	}
	return string(out)
}
```

**修改 `server/memory.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go

func (m *Memory) Create(_ context.Context, req CreateRequest) (*Sandbox, error) {
	m.mu.Lock()
```

新：

```go

func (m *Memory) Create(ctx context.Context, req CreateRequest) (*Sandbox, error) {
	m.mu.Lock()
```

旧：

```go
		CreatedAt:  now,
	}
```

新：

```go
		CreatedAt:  now,
		Tenant:     TenantFrom(ctx),
	}
```

旧：

```go

func (m *Memory) Get(_ context.Context, id string) (*Sandbox, error) {
	m.mu.Lock()
	defer m.mu.Unlock()
	r, ok := m.items[id]
	if !ok {
```

新：

```go

func (m *Memory) Get(ctx context.Context, id string) (*Sandbox, error) {
	m.mu.Lock()
	defer m.mu.Unlock()
	r, ok := m.owned(ctx, id)
	if !ok {
```

旧：

```go

func (m *Memory) List(_ context.Context, q ListQuery) ([]Sandbox, int, error) {
	m.mu.Lock()
	defer m.mu.Unlock()
	var match []*record
	for _, r := range m.items {
		if matches(&r.sb, q) {
			match = append(match, r)
```

新：

```go

func (m *Memory) List(ctx context.Context, q ListQuery) ([]Sandbox, int, error) {
	m.mu.Lock()
	defer m.mu.Unlock()
	tenant := TenantFrom(ctx)
	var match []*record
	for _, r := range m.items {
		if r.sb.Tenant == tenant && matches(&r.sb, q) {
			match = append(match, r)
```

旧：

```go
	return out, total, nil
}
```

新：

```go
	return out, total, nil
}

// owned 取出 id 对应、并且属于 ctx 里租户的记录。别的租户的沙箱和根本不存在的沙箱，对调用方来说无法区分。
func (m *Memory) owned(ctx context.Context, id string) (*record, bool) {
	r, ok := m.items[id]
	if !ok || r.sb.Tenant != TenantFrom(ctx) {
		return nil, false
	}
	return r, true
}
```

旧：

```go

func (m *Memory) Delete(_ context.Context, id string) error {
	m.mu.Lock()
	defer m.mu.Unlock()
	r, ok := m.items[id]
	if !ok {
```

新：

```go

func (m *Memory) Delete(ctx context.Context, id string) error {
	m.mu.Lock()
	defer m.mu.Unlock()
	r, ok := m.owned(ctx, id)
	if !ok {
```

旧：

```go

func (m *Memory) PatchMetadata(_ context.Context, id string, patch map[string]*string) (*Sandbox, error) {
	m.mu.Lock()
	defer m.mu.Unlock()
	r, ok := m.items[id]
	if !ok {
```

新：

```go

func (m *Memory) PatchMetadata(ctx context.Context, id string, patch map[string]*string) (*Sandbox, error) {
	m.mu.Lock()
	defer m.mu.Unlock()
	r, ok := m.owned(ctx, id)
	if !ok {
```

旧：

```go

func (m *Memory) Renew(_ context.Context, id string, t time.Time) (time.Time, error) {
	m.mu.Lock()
	defer m.mu.Unlock()
	r, ok := m.items[id]
	if !ok {
```

新：

```go

func (m *Memory) Renew(ctx context.Context, id string, t time.Time) (time.Time, error) {
	m.mu.Lock()
	defer m.mu.Unlock()
	r, ok := m.owned(ctx, id)
	if !ok {
```

**修改 `server/memory_contract_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	})
}
```

新：

```go
	})
}

func TestMemoryHonoursTheTenantContract(t *testing.T) {
	servertest.RunTenantContract(t, func(t *testing.T, clk *servertest.FakeClock) (server.Service, servertest.Driver) {
		m := server.NewMemory(server.MemoryOptions{Now: clk.Now})
		return m, memDriver{m}
	})
}
```

运行：

```bash
gofmt -l server/; go vet ./server/... && go test -race -count=1 -run 'Memory' -v ./server/ 2>&1 | grep -E '^(---|ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestMemoryListsInCreationOrderEvenWhenTimestampsTie (0.00s)
--- PASS: TestMemoryKeepsTheCreationRequestVerbatimIncludingRegistryAuth (0.00s)
--- PASS: TestMemoryCopiesEveryRequestFieldOnCreate (0.00s)
--- PASS: TestMemoryRefusesToOverwriteOnIDCollision (0.00s)
--- PASS: TestMemoryTickDrivesTheWholeLifecycle (0.00s)
--- PASS: TestMemoryHonoursTheServiceContract (0.02s)
--- PASS: TestMemoryHonoursTheTenantContract (0.00s)
PASS
ok  	example.com/miniosb/server	1.036s
```

## 第 3 步：Kubernetes 实现——租户是一个标签

归属记在对象上：标签 `opensandbox.io/tenant=<租户>`。**没有租户的沙箱没有这个标签**——“没有标签”和“租户为空”是同一件事，所以 O.28 里创建的、没有租户的沙箱不会因为加了这个功能就突然对所有人可见。

三处改动，每处都有一个值得说的细节：

- **`get()` 要求 `sb.Tenant == TenantFrom(ctx)`，否则 404。** 所有路径（读、删、改、续期）都经过 `get`，所以“别人的对象碰不到”只需要在一个地方成立——和 O.28 里“不是我们创建的对象碰不到”是同一个关口。
- **`List` 把租户下推成标签选择器**（别人的对象根本不从 apiserver 取回来），**内存里再核对一遍**。下推只是优化，正确性不能依赖它——这是 O.28 对 metadata 过滤定下的原则。匿名（空租户）没有标签可选（选择器写不出“没有这个标签”，我们的 `ParseSelector` 也不支持 `!key`），所以匿名是取回来再在内存里筛——**已知的代价**，测试里钉死了这一点。
- **租户名要拼进选择器和标签值，所以拼之前先 `ValidTenant`。** 租户名正常来自密钥文件（加载时已经校验过）。但 `Service` 不该信任调用方：一个有 bug 的 `Authenticator`，不能靠租户名 `alpha,opensandbox.io/id` 在选择器里注入第二个条件。校验不过的，`List` 返回空且**不问 apiserver**，`Create` 返回 500。

**修改 `server/k8s/contract_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	})
}
```

新：

```go
	})
}

func TestKubernetesServiceHonoursTheTenantContract(t *testing.T) {
	servertest.RunTenantContract(t, func(t *testing.T, clk *servertest.FakeClock) (server.Service, servertest.Driver) {
		w := newWorld(t, clk)
		return w.svc, w
	})
}
```

**修改 `server/k8s/mapping.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	LabelID = "opensandbox.io/id"

```

新：

```go
	LabelID = "opensandbox.io/id"
	// LabelTenant 是沙箱的属主租户。空租户（匿名）的沙箱**没有**这个标签——"没有标签"和"租户为空"是同一件事，
	// 所以 O.28 之前创建的沙箱仍然只属于匿名调用方，不会因为加了租户功能就突然对所有人可见。
	LabelTenant = "opensandbox.io/tenant"

```

旧：

```go
	}
	sb := &server.Sandbox{ID: id, Status: StatusOf(o), Entrypoint: append([]string(nil), server.DefaultEntrypoint...)}
	if o.Metadata.CreationTimestamp != nil {
```

新：

```go
	}
	sb := &server.Sandbox{ID: id, Tenant: o.Metadata.Labels[LabelTenant], Status: StatusOf(o), Entrypoint: append([]string(nil), server.DefaultEntrypoint...)}
	if o.Metadata.CreationTimestamp != nil {
```

**修改 `server/k8s/service.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	sb, ok := ToSandbox(o)
	if !ok {
		return nil, nil, server.NotFound(id)
```

新：

```go
	sb, ok := ToSandbox(o)
	// 别人租户的沙箱和不存在的沙箱走同一条返回路径，错误也是同一个：调用方无从分辨"没有"和"不是你的"。
	if !ok || sb.Tenant != server.TenantFrom(ctx) {
		return nil, nil, server.NotFound(id)
```

旧：

```go
		return nil, err
	}
```

新：

```go
		return nil, err
	}
	if tenant := server.TenantFrom(ctx); tenant != "" {
		if !server.ValidTenant(tenant) { // 租户来自认证层，不该出错；但它要变成标签值，写入之前再确认一遍
			s.log.Error("k8s: invalid tenant in context")
			return nil, &server.Error{Status: http.StatusInternalServerError, Code: server.CodeInternal, Message: "internal error"}
		}
		obj.Metadata.Labels[LabelTenant] = tenant
	}
```

旧：

```go
	}
	l, err := s.boxes.List(ctx, s.opt.Namespace, sel)
```

新：

```go
	}
	tenant := server.TenantFrom(ctx)
	if tenant != "" {
		if !server.ValidTenant(tenant) {
			return []server.Sandbox{}, 0, nil
		}
		sel += "," + LabelTenant + "=" + tenant // 下推：别的租户的对象根本不从 apiserver 取回来
	}
	l, err := s.boxes.List(ctx, s.opt.Namespace, sel)
```

旧：

```go
		sb, ok := ToSandbox(o)
		if !ok || !matches(sb, q) {
			continue
```

新：

```go
		sb, ok := ToSandbox(o)
		if !ok || sb.Tenant != tenant || !matches(sb, q) { // 选择器只是优化：归属在内存里再认一遍
			continue
```

**新建 `server/k8s/tenant_test.go`**

```go
package k8s

import (
	"context"
	"strings"
	"testing"

	"example.com/miniosb/server"
	"example.com/miniosb/server/servertest"
)

func asTenant(name string) context.Context { return server.WithTenant(context.Background(), name) }

func TestTenantFilterIsPushedDownToTheAPIServer(t *testing.T) {
	w, rec := newRecordedWorld(t, servertest.NewClock())
	for _, tn := range []string{"alpha", "beta", "alpha"} {
		if _, err := w.svc.Create(asTenant(tn), servertest.ValidRequest()); err != nil {
			t.Fatal(err)
		}
	}
	rec.reset()
	_, total, err := w.svc.List(asTenant("alpha"), server.ListQuery{Page: 1, PageSize: 10})
	if err != nil || total != 2 {
		t.Fatal(total, err)
	}
	reqs := rec.requests()
	if len(reqs) != 1 || !strings.Contains(reqs[0], "opensandbox.io%2Ftenant%3Dalpha") {
		t.Fatalf("租户应该作为标签选择器发给 apiserver，别人的对象根本不该被取回来: %v", reqs)
	}
	// 匿名没有标签可选（"没有这个标签"没法写成选择器），所以取回来再在内存里筛——这是已知的代价。
	rec.reset()
	if _, total, err := w.svc.List(context.Background(), server.ListQuery{Page: 1, PageSize: 10}); err != nil || total != 0 {
		t.Fatal(total, err)
	}
	if reqs := rec.requests(); len(reqs) != 1 || strings.Contains(reqs[0], "tenant") {
		t.Fatalf("%v", reqs)
	}
}

func TestHostileTenantNamesAreNeverSplicedIntoSelectors(t *testing.T) {
	w, rec := newRecordedWorld(t, servertest.NewClock())
	if _, err := w.svc.Create(asTenant("alpha"), servertest.ValidRequest()); err != nil {
		t.Fatal(err)
	}
	rec.reset()
	// 租户名正常来自认证层，是密钥文件里写的；但它会被拼进选择器，这里不信任任何调用方——
	// 一个坏的 Authenticator 实现，不能借租户名在选择器里注入第二个条件。
	for _, tn := range []string{"alpha,opensandbox.io/id", "alpha,x", "x!=y", "a b", "a=b", strings.Repeat("a", 64), "-bad"} {
		items, total, err := w.svc.List(asTenant(tn), server.ListQuery{Page: 1, PageSize: 10})
		if err != nil || total != 0 || items == nil || len(items) != 0 {
			t.Errorf("%q: %v %d %v", tn, items, total, err)
		}
		if _, err := w.svc.Create(asTenant(tn), servertest.ValidRequest()); err == nil {
			t.Errorf("%q: 不合法的租户名不该能创建沙箱", tn)
		} else if e, ok := err.(*server.Error); !ok || e.Status != 500 {
			t.Errorf("%q: %v", tn, err)
		}
	}
	if reqs := rec.requests(); len(reqs) != 0 {
		t.Fatalf("不合法的租户名不该去问（或写）apiserver: %v", reqs)
	}
}

func TestTheTenantLabelIsNotUserMetadata(t *testing.T) {
	w := newWorld(t, servertest.NewClock())
	sb, err := w.svc.Create(asTenant("alpha"), servertest.ValidRequest())
	if err != nil {
		t.Fatal(err)
	}
	for k := range sb.Metadata {
		if strings.HasPrefix(k, server.ReservedPrefix) {
			t.Fatalf("保留前缀的标签泄漏进了 metadata: %s", k)
		}
	}
	if sb.Tenant != "alpha" {
		t.Fatal(sb.Tenant)
	}
}
```

运行：

```bash
gofmt -l server/; go vet ./server/... && go test -race -count=1 -run 'Tenant' -v ./server/k8s/ 2>&1 | grep -E '^(---|ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestKubernetesServiceHonoursTheTenantContract (0.07s)
--- PASS: TestTenantFilterIsPushedDownToTheAPIServer (0.01s)
--- PASS: TestHostileTenantNamesAreNeverSplicedIntoSelectors (0.01s)
--- PASS: TestTheTenantLabelIsNotUserMetadata (0.00s)
PASS
ok  	example.com/miniosb/server/k8s	1.118s
```

同一套租户契约，Kubernetes 实现一次过。`tenant_test.go` 里另外三个只有 Kubernetes 才需要的测试：租户**真的被下推**到了 apiserver 的请求里（用 O.28 的 recorder 看请求——否则内存复检会让结果碰巧正确，下推坏了也看不出来）；敌意的租户名**零个请求**；租户标签不会漏进用户可见的 metadata。

## 第 4 步：handler 层的认证与审计测试

这些测试用一个假的 `Authenticator`（一个 map），专门测 handler 自己的责任，不测密钥怎么存。几个值得看的：

- **`HealthIsTheOnlyUnauthenticatedEndpoint`**：没带密钥时，所有接口——包括不存在的路径、不规范的路径（`//sandboxes`）、不允许的方法（`PUT /sandboxes`）——都是 401。只有精确的 `GET /health` 是 200；`POST /health`、`/health/` 都不是。
- **`TenantFromTheKeyReachesTheService`**：用真的 Memory + 真的 HTTP：alpha 创建，beta 读/删/改/续期/要访问地址，全是 404，**响应体把 ID 换成另一个 ID 之后与“不存在”逐字节相同**。
- **`AuthenticatorFailuresFailClosed`**：认证器 panic、认证器返回一个普通 `error`：都是 500，请求没被放行，内部细节不外泄，`/health` 仍然通。
- **审计**：创建那条记录里的沙箱 ID 是从**响应**里来的；`Route` 记的是匹配到的**模式**（`GET /sandboxes/{id}`），不是原始路径；`Remote` 只取连接对端的主机、**不信 `X-Forwarded-For`**；认证失败也有记录，但没有身份；超长的路径 ID 截断；审计 sink 崩了不影响请求，崩的原因进日志；panic 的请求也有审计记录。
- **`AuditNeverCarriesSecrets`**：发一个带镜像仓库密码、环境变量令牌、查询串里 `api_key=` 的请求，把每条审计记录序列化后搜索这些字符串。

**新建 `server/auth_handler_test.go`**

```go
package server

import (
	"encoding/json"
	"net/http"
	"strings"
	"sync"
	"testing"
)

// tokenAuth 是测试用的认证器：Authorization: Bearer <token> → 固定的身份。
type tokenAuth map[string]Principal

func (a tokenAuth) Authenticate(r *http.Request) (Principal, error) {
	tok := strings.TrimPrefix(r.Header.Get("Authorization"), "Bearer ")
	p, ok := a[tok]
	if !ok || tok == "" {
		return Principal{}, errf(http.StatusUnauthorized, CodeUnauthorized, "missing or invalid API key")
	}
	return p, nil
}

var testKeys = tokenAuth{
	"tok-a": {KeyID: "key-a", Tenant: "alpha"},
	"tok-b": {KeyID: "key-b", Tenant: "beta"},
}

type auditLog struct {
	mu sync.Mutex
	ev []AuditEvent
}

func (l *auditLog) add(e AuditEvent) { l.mu.Lock(); l.ev = append(l.ev, e); l.mu.Unlock() }
func (l *auditLog) all() []AuditEvent {
	l.mu.Lock()
	defer l.mu.Unlock()
	return append([]AuditEvent(nil), l.ev...)
}
func (l *auditLog) last(t *testing.T) AuditEvent {
	t.Helper()
	ev := l.all()
	if len(ev) == 0 {
		t.Fatal("没有审计记录")
	}
	return ev[len(ev)-1]
}

func authRig(t *testing.T) (*rig, *auditLog) {
	al := &auditLog{}
	g := newRig(t, func(o *Options) { o.Auth = testKeys; o.Audit = al.add })
	return g, al
}

func bearer(tok string) []string { return []string{"Authorization", "Bearer " + tok} }

func TestHealthIsTheOnlyUnauthenticatedEndpoint(t *testing.T) {
	g, al := authRig(t)
	if st, _, _ := g.do("GET", "/health", ""); st != 200 {
		t.Fatalf("健康检查要免认证（探活没有密钥）: %d", st)
	}
	// 其余的一切——包括不存在的路径、不规范的路径、不允许的方法——在没有身份时都是同一个 401。
	// 否则 404 和 401 的差别就成了"哪些接口存在"的探测器。
	for _, c := range []struct{ method, path string }{
		{"GET", "/sandboxes"}, {"POST", "/sandboxes"}, {"GET", "/sandboxes/abc"}, {"DELETE", "/sandboxes/abc"},
		{"PATCH", "/sandboxes/abc/metadata"}, {"POST", "/sandboxes/abc/renew-expiration"}, {"GET", "/sandboxes/abc/endpoints/80"},
		{"GET", "/nope"}, {"GET", "//sandboxes"}, {"PUT", "/sandboxes"}, {"POST", "/health"}, {"GET", "/health/"}, {"GET", "/health?x=1/.."},
	} {
		st, h, b := g.do(c.method, c.path, "")
		if c.path == "/health?x=1/.." {
			if st != 200 {
				t.Fatalf("%s %s: %d", c.method, c.path, st)
			}
			continue
		}
		if st != 401 {
			t.Fatalf("%s %s: 没带密钥应该是 401，得到 %d %s", c.method, c.path, st, b)
		}
		e := parseErr(t, b)
		if e.Code != CodeUnauthorized || h.Get("WWW-Authenticate") != `Bearer realm="opensandbox"` {
			t.Fatalf("%s %s: %+v %v", c.method, c.path, e, h)
		}
	}
	if st, _, _ := g.do("GET", "/sandboxes", "", bearer("nope")...); st != 401 {
		t.Fatal("错误的密钥")
	}
	if st, _, _ := g.do("GET", "/sandboxes", "", bearer("tok-a")...); st != 200 {
		t.Fatal("正确的密钥被拒绝了")
	}
	for _, e := range al.all() {
		if e.Route == "GET /health" || e.Route == "" && e.Status == 200 {
			t.Fatalf("健康检查不该产生审计记录（探活每秒好几次，会淹没真正有用的记录）: %+v", e)
		}
	}
}

func TestAuthIsOffByDefault(t *testing.T) {
	g := newRig(t)
	if st, _, _ := g.do("GET", "/sandboxes", ""); st != 200 {
		t.Fatalf("没配认证器 = 不认证: %d", st)
	}
}

func TestTenantFromTheKeyReachesTheService(t *testing.T) {
	g, _ := authRig(t)
	a := bearer("tok-a")
	b := bearer("tok-b")
	st, _, body := g.do("POST", "/sandboxes", okBody, a...)
	if st != 202 {
		t.Fatalf("%d %s", st, body)
	}
	var cr CreateResponse
	if err := json.Unmarshal(body, &cr); err != nil {
		t.Fatal(err)
	}
	if strings.Contains(string(body), "alpha") {
		t.Fatalf("租户不该出现在响应里: %s", body)
	}

	// 别的租户：读写删都是 404，而且和一个不存在的 ID 的响应字节级相同（除了 ID 本身）。
	_, _, miss := g.do("GET", "/sandboxes/no-such-id", "", b...)
	for _, c := range []struct{ method, path, body string }{
		{"GET", "/sandboxes/" + cr.ID, ""},
		{"DELETE", "/sandboxes/" + cr.ID, ""},
		{"PATCH", "/sandboxes/" + cr.ID + "/metadata", `{"k":"v"}`},
		{"POST", "/sandboxes/" + cr.ID + "/renew-expiration", `{"expiresAt":"2031-01-01T00:00:00Z"}`},
		{"GET", "/sandboxes/" + cr.ID + "/endpoints/80", ""},
	} {
		st, _, got := g.do(c.method, c.path, c.body, b...)
		if st != 404 {
			t.Fatalf("%s %s: 别人的沙箱应该是 404，得到 %d %s", c.method, c.path, st, got)
		}
		if strings.ReplaceAll(string(got), cr.ID, "no-such-id") != string(miss) {
			t.Fatalf("%s %s: 响应和不存在时不一样:\n%s\n%s", c.method, c.path, got, miss)
		}
	}
	// 它自己的照常工作；列表互不可见。
	if st, _, _ := g.do("GET", "/sandboxes/"+cr.ID, "", a...); st != 200 {
		t.Fatal(st)
	}
	_, _, lb := g.do("GET", "/sandboxes", "", b...)
	if strings.Contains(string(lb), cr.ID) {
		t.Fatalf("beta 的列表里出现了 alpha 的沙箱: %s", lb)
	}
	_, _, la := g.do("GET", "/sandboxes", "", a...)
	if !strings.Contains(string(la), cr.ID) {
		t.Fatalf("alpha 的列表里没有自己的沙箱: %s", la)
	}
}

func TestAuthenticatorFailuresFailClosed(t *testing.T) {
	// 认证器 panic：请求被拒绝（500），不是被放行；panic 的细节不外泄。
	g := newRig(t, func(o *Options) {
		o.Auth = authFunc(func(*http.Request) (Principal, error) { panic("keystore at /etc/keys.json is corrupt") })
	})
	st, _, b := g.do("GET", "/sandboxes", "")
	if st != 500 || strings.Contains(string(b), "keys.json") {
		t.Fatalf("%d %s", st, b)
	}
	// 认证器返回了一个普通 error（不是 *Error）：同样是 500，同样不放行，细节不外泄。
	g = newRig(t, func(o *Options) {
		o.Auth = authFunc(func(*http.Request) (Principal, error) { return Principal{}, http.ErrNotSupported })
	})
	st, _, b = g.do("GET", "/sandboxes", "")
	if st != 500 || strings.Contains(string(b), "not supported") {
		t.Fatalf("%d %s", st, b)
	}
	if st, _, _ := g.do("GET", "/health", ""); st != 200 {
		t.Fatal("认证器坏了，探活仍然要通")
	}
}

type authFunc func(*http.Request) (Principal, error)

func (f authFunc) Authenticate(r *http.Request) (Principal, error) { return f(r) }

func TestAuditRecordsWhoDidWhatToWhatWithWhatResult(t *testing.T) {
	g, al := authRig(t)
	st, _, body := g.do("POST", "/sandboxes", okBody, append(bearer("tok-a"), "X-Request-ID", "req-create", "X-Forwarded-For", "6.6.6.6")...)
	if st != 202 {
		t.Fatal(st)
	}
	var cr CreateResponse
	_ = json.Unmarshal(body, &cr)
	e := al.last(t)
	if !e.Authenticated || e.KeyID != "key-a" || e.Tenant != "alpha" || e.Method != "POST" || e.Route != "POST /sandboxes" ||
		e.SandboxID != cr.ID || e.Status != 202 || e.ErrorCode != "" || e.RequestID != "req-create" || !e.Time.Equal(g.clk.Now()) {
		t.Fatalf("创建: %+v (sandbox %s)", e, cr.ID)
	}
	if e.Remote != "127.0.0.1" {
		t.Fatalf("Remote 只取连接的对端主机，不信 X-Forwarded-For，也不带端口: %q", e.Remote)
	}

	// 路由记的是匹配到的模式，不是原始路径：ID 在 SandboxID 里，不会让日志的基数炸掉。
	g.do("GET", "/sandboxes/"+cr.ID+"?secret=1", "", bearer("tok-a")...)
	e = al.last(t)
	if e.Route != "GET /sandboxes/{id}" || e.SandboxID != cr.ID || e.Status != 200 {
		t.Fatalf("读取: %+v", e)
	}
	// 别人的 404：记录里有谁在碰谁的沙箱——这正是审计要回答的问题。
	g.do("DELETE", "/sandboxes/"+cr.ID, "", bearer("tok-b")...)
	e = al.last(t)
	if e.KeyID != "key-b" || e.Tenant != "beta" || e.SandboxID != cr.ID || e.Status != 404 || e.ErrorCode != CodeNotFound || e.Route != "DELETE /sandboxes/{id}" {
		t.Fatalf("越权尝试: %+v", e)
	}
	// 认证失败：有记录，但没有身份。请求还没进路由（认证排在路由前面），所以也没有路由和沙箱 ID——
	// 一个没有身份的客户端写的路径，不配进我们的审计字段；方法、对端地址和请求 ID 足够把它和访问日志对上。
	g.do("GET", "/sandboxes/"+cr.ID, "", bearer("wrong")...)
	e = al.last(t)
	if e.Authenticated || e.KeyID != "" || e.Tenant != "" || e.Status != 401 || e.ErrorCode != CodeUnauthorized || e.SandboxID != "" || e.Route != "" || e.Method != "GET" {
		t.Fatalf("认证失败: %+v", e)
	}
	// 路径里的 ID 是客户端写的：超长的要截断。
	g.do("GET", "/sandboxes/"+strings.Repeat("x", 5000), "", bearer("tok-a")...)
	if got := al.last(t).SandboxID; len(got) > 64+len("…") {
		t.Fatalf("审计里的 ID 没有截断: %d", len(got))
	}
}

func TestAuditNeverCarriesSecrets(t *testing.T) {
	g, al := authRig(t)
	body := `{"image":{"uri":"registry.example.com/app:1","auth":{"username":"u","password":"hunter2-registry"}},"entrypoint":["sh"],"env":{"TOKEN":"env-secret-777"},"resourceLimits":{"cpu":"500m","memory":"512Mi"},"timeout":3600}`
	g.do("POST", "/sandboxes?api_key=query-secret-123", body, bearer("tok-a")...)
	g.do("GET", "/sandboxes?metadata=password%3Dquery-secret-456", "", bearer("tok-a")...)
	for _, e := range al.all() {
		b, _ := json.Marshal(e)
		for _, secret := range []string{"tok-a", "hunter2-registry", "env-secret-777", "query-secret-123", "query-secret-456", "Bearer"} {
			if strings.Contains(string(b), secret) {
				t.Fatalf("审计记录里出现了 %q: %s", secret, b)
			}
		}
	}
	if len(al.all()) != 2 {
		t.Fatalf("%d 条记录", len(al.all()))
	}
}

func TestAuditSinkProblemsNeverBecomeRequestProblems(t *testing.T) {
	g := newRig(t, func(o *Options) {
		o.Auth = testKeys
		o.Audit = func(AuditEvent) { panic("audit disk full") }
	})
	st, _, b := g.do("GET", "/sandboxes", "", bearer("tok-a")...)
	if st != 200 {
		t.Fatalf("审计 sink 崩了不能把请求带崩: %d %s", st, b)
	}
	if !strings.Contains(g.log.String(), "audit sink panicked") || !strings.Contains(g.log.String(), "audit disk full") {
		t.Fatalf("sink 的 panic 要进日志:\n%s", g.log.String())
	}
	if st, _, _ := g.do("GET", "/sandboxes", "", bearer("tok-a")...); st != 200 {
		t.Fatal("下一个请求也要正常")
	}
}

func TestAuditCoversRequestsThatPanic(t *testing.T) {
	al := &auditLog{}
	g := newRigWith(t, func(s Service) Service {
		return &hookService{Service: s, get: func(string) (*Sandbox, error) { panic("boom") }}
	}, func(o *Options) { o.Auth = testKeys; o.Audit = al.add })
	g.do("GET", "/sandboxes/abc", "", bearer("tok-a")...)
	e := al.last(t)
	if e.Status != 500 || e.KeyID != "key-a" || e.ErrorCode != CodeInternal || e.SandboxID != "abc" {
		t.Fatalf("panic 的请求也要有审计记录: %+v", e)
	}
}
```

运行：

```bash
gofmt -l server/; go vet ./server/ && go test -race -count=1 -run 'Health|AuthIs|TenantFrom|FailClosed|Audit' -v ./server/ 2>&1 | grep -E '^(---|ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestHealthIsTheOnlyUnauthenticatedEndpoint (0.01s)
--- PASS: TestAuthIsOffByDefault (0.00s)
--- PASS: TestTenantFromTheKeyReachesTheService (0.01s)
--- PASS: TestAuthenticatorFailuresFailClosed (0.00s)
--- PASS: TestAuditRecordsWhoDidWhatToWhatWithWhatResult (0.00s)
--- PASS: TestAuditNeverCarriesSecrets (0.00s)
--- PASS: TestAuditSinkProblemsNeverBecomeRequestProblems (0.00s)
--- PASS: TestAuditCoversRequestsThatPanic (0.00s)
--- PASS: TestHealth (0.00s)
PASS
ok  	example.com/miniosb/server	1.062s
```

## 第 5 步：`auth` 包——密钥怎么存、怎么认

**密钥长什么样。** `osk_` + 32 字节随机数的 base64url（43 个字符，共 47）。256 位随机数，不是用户选的口令，所以磁盘上存**一次** SHA-256 就够了：慢哈希（bcrypt、argon2）防的是“从哈希猜出一个人选的弱口令”，对 256 位随机数没有意义。密钥文件泄漏 ≠ 密钥泄漏——攻击者得到的是一堆无法反推的哈希。

**密钥文件是严格的。** `DisallowUnknownFields`，JSON 之后不能有多余内容，ID 与租户名有格式，哈希必须是 64 个小写十六进制字符，ID 和哈希都不能重复（同一把密钥属于两个租户，认证就有歧义），至多 1000 把、1 MiB，**不能是空的**（一个空文件会让所有人被锁在外面，而且是静默的）。认证配置里的拼写错误如果被悄悄忽略，后果就是一把该吊销的密钥继续有效——`"disable": true` 写成了什么也不是。

**认证只看请求头**：`OPEN-SANDBOX-API-KEY`，或者 `Authorization: Bearer`。不读查询串——URL 会进代理日志、浏览器历史、`Referer`。两个头同时出现时，前者说了算，不在两个值里“挑一个能用的”；同一个头出现两次，直接拒绝（不同的中间层看到不同的那一个，就是请求走私的味道）；超过 256 字节的不去哈希。

**所有失败是同一个响应。** 没带、空的、格式不对、不存在、已吊销、已过期——对外都是同样的 `401 SANDBOX::UNAUTHORIZED`、同样的消息。原因只写进服务端日志（带上密钥的 ID，**永远不带提交上来的密钥**）。

**比较。** 哈希之后和**每一把**密钥做 `subtle.ConstantTimeCompare`，不在找到时提前退出，之后才看吊销和过期。老实说：对哈希做比较，攻击者无法控制比较的内容，时序侧信道本来就很难利用——这是纵深防御。也因此它**无法被测试保护**（见变异那一节）：这类代码的保护是注释和审查。

**成功不写日志。** 每个请求一条会淹没真正的信号；成功的记录在审计里。

**新建 `server/auth/keys.go`**

```go
// Package auth 实现 server.Authenticator：用 API 密钥认证，每把密钥属于一个租户。
//
// 设计上最重要的三件事：
//  1. 磁盘上只有密钥的 SHA-256，没有密钥本身。密钥文件泄漏 ≠ 密钥泄漏。
//     （密钥是 256 位随机数，不是用户选的口令，所以不需要 bcrypt/argon2 那种慢哈希——慢哈希防的是猜口令。）
//  2. 所有的失败是同一个响应："缺失""格式不对""不存在""已禁用""已过期"，调用方看到的字节完全相同。
//     原因只写进服务端日志（里面有密钥的 ID，没有提交上来的密钥）。
//  3. 密钥只从请求头里读，从不从查询串读：URL 会进代理日志、浏览器历史、Referer。
package auth

import (
	"bytes"
	"crypto/rand"
	"crypto/sha256"
	"crypto/subtle"
	"encoding/base64"
	"encoding/hex"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"log/slog"
	"net/http"
	"os"
	"regexp"
	"strings"
	"time"

	"example.com/miniosb/server"
)

const (
	// HeaderAPIKey 是 OpenSandbox 的原生头。Authorization: Bearer 作为兼容写法（很多 HTTP 客户端和网关只认它）。
	HeaderAPIKey = "OPEN-SANDBOX-API-KEY"

	KeyPrefix    = "osk_"
	maxKeyLen    = 256     // 超过这个长度的"密钥"直接拒绝，不拿去哈希
	MaxKeys      = 1000    // 密钥文件的上限
	MaxFileBytes = 1 << 20 // 1 MiB
)

// Entry 是密钥文件里的一项。
type Entry struct {
	ID       string     `json:"id"`                 // 密钥的名字，写进审计和日志；不是密钥
	Tenant   string     `json:"tenant"`             // 这把密钥属于哪个租户
	SHA256   string     `json:"sha256"`             // 密钥的 SHA-256，小写十六进制
	NotAfter *time.Time `json:"notAfter,omitempty"` // 到这个时刻（含）起失效；空 = 永不过期
	Disabled bool       `json:"disabled,omitempty"` // 吊销：保留条目（审计里的 ID 仍然有意义），但不再接受
}

type file struct {
	Keys []Entry `json:"keys"`
}

var idRE = regexp.MustCompile(`^[a-z0-9][a-z0-9-]{0,62}$`)

// ValidID：密钥 ID 的写法。命令行工具和密钥文件的校验用同一条规则。
func ValidID(id string) bool { return idRE.MatchString(id) }

type stored struct {
	Entry
	hash []byte
}

// Options 配置 Store。
type Options struct {
	Now    func() time.Time // 默认 time.Now
	Logger *slog.Logger     // 失败的原因写在这里；默认丢弃
}

// Store 是内存里的密钥表。创建之后只读，可以并发使用；换密钥 = 重新 Load、换一个新的 Store。
type Store struct {
	keys []stored
	now  func() time.Time
	log  *slog.Logger
}

// Hash 返回密钥的 SHA-256（小写十六进制）。
func Hash(secret string) string {
	sum := sha256.Sum256([]byte(secret))
	return hex.EncodeToString(sum[:])
}

// Generate 生成一把新密钥：osk_ + 32 字节随机数的 base64url（43 个字符）。返回密钥本身和它的哈希。
// 密钥只在这里出现一次——之后只有哈希被保存。
func Generate(r io.Reader) (secret, hash string, err error) {
	if r == nil {
		r = rand.Reader
	}
	var b [32]byte
	if _, err := io.ReadFull(r, b[:]); err != nil {
		return "", "", fmt.Errorf("auth: generate key: %w", err)
	}
	secret = KeyPrefix + base64.RawURLEncoding.EncodeToString(b[:])
	return secret, Hash(secret), nil
}

// Load 读取并校验密钥文件。校验是严格的：未知字段、重复的 ID 或哈希、不合法的租户名……任何一处不对都整体拒绝。
// 认证配置里的拼写错误（把 "disabled" 写成 "disable"）如果被静默忽略，后果是一把本该吊销的密钥继续有效。
func Load(r io.Reader, opt Options) (*Store, error) {
	data, err := io.ReadAll(io.LimitReader(r, MaxFileBytes+1))
	if err != nil {
		return nil, fmt.Errorf("auth: read key file: %w", err)
	}
	if len(data) > MaxFileBytes {
		return nil, fmt.Errorf("auth: key file is larger than %d bytes", MaxFileBytes)
	}
	dec := json.NewDecoder(bytes.NewReader(data))
	dec.DisallowUnknownFields()
	var f file
	if err := dec.Decode(&f); err != nil {
		return nil, fmt.Errorf("auth: parse key file: %w", err)
	}
	if _, err := dec.Token(); !errors.Is(err, io.EOF) {
		return nil, errors.New("auth: parse key file: unexpected data after the JSON document")
	}
	if len(f.Keys) == 0 {
		return nil, errors.New("auth: key file has no keys (an empty file would lock everybody out)")
	}
	if len(f.Keys) > MaxKeys {
		return nil, fmt.Errorf("auth: key file has %d keys, the limit is %d", len(f.Keys), MaxKeys)
	}
	s := &Store{now: opt.Now, log: opt.Logger}
	if s.now == nil {
		s.now = time.Now
	}
	if s.log == nil {
		s.log = slog.New(slog.NewTextHandler(io.Discard, nil))
	}
	ids, hashes := map[string]bool{}, map[string]bool{}
	for i, e := range f.Keys {
		where := fmt.Sprintf("auth: keys[%d]", i)
		if !ValidID(e.ID) {
			return nil, fmt.Errorf("%s: id %q must match %s", where, e.ID, idRE)
		}
		if !server.ValidTenant(e.Tenant) {
			return nil, fmt.Errorf("%s (%s): invalid tenant %q", where, e.ID, e.Tenant)
		}
		h, err := hex.DecodeString(e.SHA256)
		if err != nil || len(h) != sha256.Size || e.SHA256 != strings.ToLower(e.SHA256) {
			return nil, fmt.Errorf("%s (%s): sha256 must be 64 lowercase hex characters", where, e.ID)
		}
		if ids[e.ID] {
			return nil, fmt.Errorf("%s: duplicate id %q", where, e.ID)
		}
		if hashes[e.SHA256] {
			return nil, fmt.Errorf("%s (%s): the same key is listed twice (it would belong to two tenants)", where, e.ID)
		}
		ids[e.ID], hashes[e.SHA256] = true, true
		s.keys = append(s.keys, stored{Entry: e, hash: h})
	}
	return s, nil
}

// LoadFile 从文件加载。
func LoadFile(path string, opt Options) (*Store, error) {
	f, err := os.Open(path)
	if err != nil {
		return nil, fmt.Errorf("auth: %w", err)
	}
	defer f.Close()
	return Load(f, opt)
}

// Len 返回密钥个数。
func (s *Store) Len() int { return len(s.keys) }

func unauthorized() *server.Error {
	// 所有失败共用这一个响应。
	return &server.Error{Status: http.StatusUnauthorized, Code: server.CodeUnauthorized, Message: "missing or invalid API key"}
}

// credential 从请求头里取出提交的密钥。ok=false 表示没有可用的凭据（缺失、重复、过长、格式不对）。
// 两种头同时出现时，OPEN-SANDBOX-API-KEY 说了算：不在两个值之间"挑一个能用的"，
// 否则一个头里放真的、另一个头里放别的，会让不同的中间层看到不同的身份。
func credential(r *http.Request) (secret, reason string) {
	if vs := r.Header.Values(HeaderAPIKey); len(vs) > 0 {
		if len(vs) != 1 {
			return "", "multiple " + HeaderAPIKey + " headers"
		}
		return check(strings.TrimSpace(vs[0]))
	}
	vs := r.Header.Values("Authorization")
	switch {
	case len(vs) == 0:
		return "", "no credentials"
	case len(vs) != 1:
		return "", "multiple Authorization headers"
	}
	scheme, tok, found := strings.Cut(vs[0], " ")
	if !found || !strings.EqualFold(scheme, "Bearer") {
		return "", "Authorization is not a Bearer credential"
	}
	return check(strings.TrimSpace(tok))
}

func check(s string) (string, string) {
	if s == "" {
		return "", "empty key"
	}
	if len(s) > maxKeyLen {
		return "", "key too long"
	}
	return s, ""
}

// Authenticate 实现 server.Authenticator。
func (s *Store) Authenticate(r *http.Request) (server.Principal, error) {
	rid := server.RequestID(r)
	secret, why := credential(r)
	if why != "" {
		s.log.Warn("auth: rejected", "request_id", rid, "reason", why)
		return server.Principal{}, unauthorized()
	}
	sum := sha256.Sum256([]byte(secret))
	// 和**每一把**密钥比较，不在找到时提前退出：耗时不随"命中了第几把"变化。
	// （对哈希做比较，攻击者无法控制比较的内容，时序侧信道本来就很难利用；这里是纵深防御，也是一个好习惯。）
	match := -1
	for i := range s.keys {
		if subtle.ConstantTimeCompare(sum[:], s.keys[i].hash) == 1 {
			match = i
		}
	}
	if match < 0 {
		s.log.Warn("auth: rejected", "request_id", rid, "reason", "unknown key")
		return server.Principal{}, unauthorized()
	}
	k := &s.keys[match]
	if k.Disabled {
		s.log.Warn("auth: rejected", "request_id", rid, "reason", "key disabled", "key_id", k.ID)
		return server.Principal{}, unauthorized()
	}
	if k.NotAfter != nil && !s.now().Before(*k.NotAfter) {
		s.log.Warn("auth: rejected", "request_id", rid, "reason", "key expired", "key_id", k.ID)
		return server.Principal{}, unauthorized()
	}
	return server.Principal{KeyID: k.ID, Tenant: k.Tenant}, nil
}
```

**新建 `server/auth/keys_test.go`**

```go
package auth_test

import (
	"bytes"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"log/slog"
	"net/http"
	"net/http/httptest"
	"reflect"
	"strings"
	"sync"
	"testing"
	"time"

	"example.com/miniosb/server"
	"example.com/miniosb/server/auth"
)

type syncBuf struct {
	mu sync.Mutex
	b  bytes.Buffer
}

func (s *syncBuf) Write(p []byte) (int, error) { s.mu.Lock(); defer s.mu.Unlock(); return s.b.Write(p) }
func (s *syncBuf) String() string              { s.mu.Lock(); defer s.mu.Unlock(); return s.b.String() }

var t0 = time.Date(2030, 1, 1, 12, 0, 0, 0, time.UTC)

type fixture struct {
	store  *auth.Store
	log    *syncBuf
	now    time.Time
	secret map[string]string // 密钥 ID → 密钥本身
}

// newFixture 生成一组真的密钥，写成密钥文件的 JSON，再加载。
func newFixture(t *testing.T, mod func(es []auth.Entry)) *fixture {
	t.Helper()
	f := &fixture{log: &syncBuf{}, now: t0, secret: map[string]string{}}
	var es []auth.Entry
	for _, k := range []struct{ id, tenant string }{{"alpha-ci", "alpha"}, {"alpha-dev", "alpha"}, {"beta-prod", "beta"}, {"gamma-old", "gamma"}, {"delta-exp", "delta"}} {
		sec, h, err := auth.Generate(nil)
		if err != nil {
			t.Fatal(err)
		}
		f.secret[k.id] = sec
		es = append(es, auth.Entry{ID: k.id, Tenant: k.tenant, SHA256: h})
	}
	es[3].Disabled = true
	exp := t0.Add(time.Hour)
	es[4].NotAfter = &exp
	if mod != nil {
		mod(es)
	}
	b, err := json.Marshal(map[string]any{"keys": es})
	if err != nil {
		t.Fatal(err)
	}
	s, err := auth.Load(bytes.NewReader(b), auth.Options{Now: func() time.Time { return f.now }, Logger: slog.New(slog.NewTextHandler(f.log, nil))})
	if err != nil {
		t.Fatal(err)
	}
	f.store = s
	return f
}

func req(hdr ...string) *http.Request {
	r := httptest.NewRequest("GET", "/sandboxes", nil)
	for i := 0; i+1 < len(hdr); i += 2 {
		r.Header.Add(hdr[i], hdr[i+1])
	}
	return r
}

func TestGenerateMakesLongRandomKeysAndTheirHashes(t *testing.T) {
	seen := map[string]bool{}
	for i := 0; i < 200; i++ {
		sec, h, err := auth.Generate(nil)
		if err != nil {
			t.Fatal(err)
		}
		if strings.Trim(sec[4:], "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789-_") != "" {
			t.Fatalf("密钥里有 URL 和请求头里不安全的字符: %q", sec)
		}
		if !strings.HasPrefix(sec, "osk_") || len(sec) != 4+43 || h != auth.Hash(sec) || len(h) != 64 || seen[sec] {
			t.Fatalf("%q %q", sec, h)
		}
		seen[sec] = true
	}
	// 确定的输入 → 确定的输出：钉死格式（以及 SHA-256 是对整个密钥串算的，前缀也在内）。
	sec, h, err := auth.Generate(bytes.NewReader(make([]byte, 32)))
	if err != nil || sec != "osk_AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA" || h != auth.Hash(sec) {
		t.Fatalf("%q %q %v", sec, h, err)
	}
	if auth.Hash("abc") != "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad" {
		t.Fatal("Hash 不是 SHA-256 的小写十六进制")
	}
	// 随机源出错或不够：必须报错，不能生成一把"半随机"的密钥。
	if _, _, err := auth.Generate(strings.NewReader("short")); err == nil {
		t.Fatal("随机数不够却成功了")
	}
	if _, _, err := auth.Generate(errReader{}); err == nil {
		t.Fatal("随机源出错却成功了")
	}
}

type errReader struct{}

func (errReader) Read([]byte) (int, error) { return 0, errors.New("entropy exhausted") }

func TestAKeyAuthenticatesToItsOwnTenantAndKeyID(t *testing.T) {
	f := newFixture(t, nil)
	for id, tenant := range map[string]string{"alpha-ci": "alpha", "alpha-dev": "alpha", "beta-prod": "beta", "delta-exp": "delta"} {
		for _, r := range []*http.Request{
			req(auth.HeaderAPIKey, f.secret[id]),
			req("Authorization", "Bearer "+f.secret[id]),
			req("Authorization", "bearer  "+f.secret[id]+" "), // scheme 大小写不敏感；两边的空白无所谓
		} {
			p, err := f.store.Authenticate(r)
			if err != nil || p != (server.Principal{KeyID: id, Tenant: tenant}) {
				t.Fatalf("%s: %+v %v", id, p, err)
			}
		}
	}
	if f.store.Len() != 5 {
		t.Fatal(f.store.Len())
	}
}

// 所有失败的原因，对调用方来说必须是同一个响应。
func TestEveryFailureLooksTheSameFromOutside(t *testing.T) {
	f := newFixture(t, nil)
	f.now = t0.Add(time.Hour) // delta-exp 恰好到期
	good := f.secret["alpha-ci"]
	cases := map[string]*http.Request{
		"没有凭据":                         req(),
		"空密钥":                          req(auth.HeaderAPIKey, ""),
		"不存在的密钥":                       req(auth.HeaderAPIKey, "osk_"+strings.Repeat("A", 43)),
		"密钥多一个字符":                      req(auth.HeaderAPIKey, good+"A"),
		"密钥少一个字符":                      req(auth.HeaderAPIKey, good[:len(good)-1]),
		"已吊销":                          req(auth.HeaderAPIKey, f.secret["gamma-old"]),
		"已过期":                          req(auth.HeaderAPIKey, f.secret["delta-exp"]),
		"Authorization 不是 Bearer":      req("Authorization", "Basic "+good),
		"Authorization 只有 Bearer":      req("Authorization", "Bearer"),
		"重复的 API-Key 头":                req(auth.HeaderAPIKey, good, auth.HeaderAPIKey, good),
		"重复的 Authorization":            req("Authorization", "Bearer "+good, "Authorization", "Bearer "+good),
		"过长":                           req(auth.HeaderAPIKey, strings.Repeat("x", 257)),
		"API-Key 头无效，Authorization 有效": req(auth.HeaderAPIKey, "wrong", "Authorization", "Bearer "+good),
		"查询串里的密钥不算":                    httptest.NewRequest("GET", "/sandboxes?api_key="+good, nil),
	}
	var want *server.Error
	for name, r := range cases {
		p, err := f.store.Authenticate(r)
		e, ok := err.(*server.Error)
		if !ok || p != (server.Principal{}) {
			t.Fatalf("%s: 应该被拒绝: %+v %v", name, p, err)
		}
		if e.Status != 401 || e.Code != server.CodeUnauthorized {
			t.Fatalf("%s: %+v", name, e)
		}
		if want == nil {
			want = e
		} else if !reflect.DeepEqual(e, want) {
			t.Fatalf("%s: 响应和别的失败不一样: %+v vs %+v", name, e, want)
		}
	}
	if len(cases) != 14 {
		t.Fatal("用例数")
	}
}

func TestTheReasonGoesToTheServerLogAndTheKeyNeverDoes(t *testing.T) {
	f := newFixture(t, nil)
	f.now = t0.Add(time.Hour + time.Second)
	bad := "osk_" + strings.Repeat("Z", 43)
	for _, r := range []*http.Request{
		req(), req(auth.HeaderAPIKey, ""), req(auth.HeaderAPIKey, bad), req(auth.HeaderAPIKey, f.secret["gamma-old"]), req(auth.HeaderAPIKey, f.secret["delta-exp"]),
		req(auth.HeaderAPIKey, "a", auth.HeaderAPIKey, "b"), req(auth.HeaderAPIKey, strings.Repeat("x", 300)),
		req("Authorization", "Basic abc"), req("Authorization", "Bearer "+f.secret["alpha-ci"], "Authorization", "x"),
	} {
		_, _ = f.store.Authenticate(r)
	}
	out := f.log.String()
	for _, want := range []string{"no credentials", "empty key", "unknown key", "key disabled", "key_id=gamma-old", "key expired", "key_id=delta-exp",
		"multiple OPEN-SANDBOX-API-KEY", "key too long", "not a Bearer", "multiple Authorization"} {
		if !strings.Contains(out, want) {
			t.Fatalf("日志里缺 %q:\n%s", want, out)
		}
	}
	for _, secret := range append([]string{bad, strings.Repeat("x", 300)}, valuesOf(f.secret)...) {
		if strings.Contains(out, secret) {
			t.Fatalf("日志里出现了密钥 %q", secret)
		}
	}
	// 成功不写日志（每个请求一条会淹没真正的信号；成功的记录在审计里）。
	f.log.mu.Lock()
	f.log.b.Reset()
	f.log.mu.Unlock()
	if _, err := f.store.Authenticate(req(auth.HeaderAPIKey, f.secret["alpha-ci"])); err != nil || f.log.String() != "" {
		t.Fatalf("%v %q", err, f.log.String())
	}
}

func valuesOf(m map[string]string) []string {
	var out []string
	for _, v := range m {
		out = append(out, v)
	}
	return out
}

func TestExpiryIsInclusiveAndTheClockIsInjected(t *testing.T) {
	f := newFixture(t, nil)
	r := func() error {
		_, err := f.store.Authenticate(req(auth.HeaderAPIKey, f.secret["delta-exp"]))
		return err
	}
	f.now = t0.Add(time.Hour - time.Nanosecond)
	if err := r(); err != nil {
		t.Fatalf("到期前一纳秒还该有效: %v", err)
	}
	f.now = t0.Add(time.Hour)
	if err := r(); err == nil {
		t.Fatal("notAfter 那一刻起就该失效（NotAfter 是第一个无效的时刻）")
	}
	f.now = t0.Add(48 * time.Hour)
	if err := r(); err == nil {
		t.Fatal("过期之后一直无效")
	}
	// 没有 notAfter 的永不过期。
	f.now = t0.Add(100 * 365 * 24 * time.Hour)
	if _, err := f.store.Authenticate(req(auth.HeaderAPIKey, f.secret["alpha-ci"])); err != nil {
		t.Fatal(err)
	}
}

func TestAnyPositionInTheKeyTableWorks(t *testing.T) {
	// 逐把比较、不提前退出，不能因此丢掉"最后一把"或"第一把"。
	var ids []string
	f := newFixture(t, nil)
	for i := 0; i < 40; i++ {
		ids = append(ids, fmt.Sprintf("k-%02d", i))
	}
	secrets := map[string]string{}
	var es []auth.Entry
	for _, id := range ids {
		sec, h, _ := auth.Generate(nil)
		secrets[id] = sec
		es = append(es, auth.Entry{ID: id, Tenant: "t-" + id, SHA256: h})
	}
	b, _ := json.Marshal(map[string]any{"keys": es})
	s, err := auth.Load(bytes.NewReader(b), auth.Options{})
	if err != nil {
		t.Fatal(err)
	}
	for _, id := range ids {
		p, err := s.Authenticate(req(auth.HeaderAPIKey, secrets[id]))
		if err != nil || p.KeyID != id || p.Tenant != "t-"+id {
			t.Fatalf("%s: %+v %v", id, p, err)
		}
	}
	_ = f
}

func TestKeyFileValidation(t *testing.T) {
	_, h1, _ := auth.Generate(nil)
	_, h2, _ := auth.Generate(nil)
	entry := func(id, tenant, hash string, extra string) string {
		return fmt.Sprintf(`{"id":%q,"tenant":%q,"sha256":%q%s}`, id, tenant, hash, extra)
	}
	file := func(es ...string) string { return `{"keys":[` + strings.Join(es, ",") + `]}` }
	many := func(n int) string {
		var es []string
		for i := 0; i < n; i++ {
			_, h, _ := auth.Generate(nil)
			es = append(es, entry(fmt.Sprintf("k%d", i), "t", h, ""))
		}
		return file(es...)
	}
	good := entry("ok", "alpha", h1, "")
	bad := map[string]string{
		"不是 JSON":           `keys: []`,
		"空文件":               ``,
		"没有密钥":              `{"keys":[]}`,
		"缺 keys":            `{}`,
		"未知字段（拼错 disabled）": file(entry("ok", "alpha", h1, `,"disable":true`)),
		"顶层未知字段":            `{"keys":[` + good + `],"extra":1}`,
		"JSON 之后还有东西":       file(good) + `{"keys":[]}`,
		"ID 为空":             file(entry("", "alpha", h1, "")),
		"ID 大写":             file(entry("Alpha", "alpha", h1, "")),
		"ID 有空格":            file(entry("a b", "alpha", h1, "")),
		"ID 以连字符开头":         file(entry("-a", "alpha", h1, "")),
		"ID 64 个字符":         file(entry(strings.Repeat("a", 64), "alpha", h1, "")),
		"租户为空":              file(entry("ok", "", h1, "")),
		"租户不能当标签值":          file(entry("ok", "a b", h1, "")),
		"哈希太短":              file(entry("ok", "alpha", h1[:62], "")),
		"哈希长度是奇数":           file(entry("ok", "alpha", h1[:63], "")),
		"哈希不是十六进制":          file(entry("ok", "alpha", strings.Repeat("g", 64), "")),
		"哈希大写":              file(entry("ok", "alpha", strings.ToUpper(h1), "")),
		"重复的 ID":            file(entry("ok", "alpha", h1, ""), entry("ok", "beta", h2, "")),
		"重复的密钥（两个租户）":       file(entry("a", "alpha", h1, ""), entry("b", "beta", h1, "")),
		"notAfter 不是时间":     file(entry("ok", "alpha", h1, `,"notAfter":"tomorrow"`)),
		"密钥太多":              many(auth.MaxKeys + 1),
		"文件太大（全是空白，别的检查都过得去）": file(good) + strings.Repeat(" ", auth.MaxFileBytes),
	}
	for name, content := range bad {
		if _, err := auth.Load(strings.NewReader(content), auth.Options{}); err == nil {
			t.Errorf("%s: 应该被拒绝", name)
		}
	}
	if _, err := auth.Load(strings.NewReader(many(auth.MaxKeys)), auth.Options{}); err != nil {
		t.Fatalf("恰好 %d 把应该可以: %v", auth.MaxKeys, err)
	}
	if _, err := auth.Load(strings.NewReader(file(good, entry("b", "beta", h2, `,"disabled":true,"notAfter":"2031-01-01T00:00:00Z"`))), auth.Options{}); err != nil {
		t.Fatal(err)
	}
	if _, err := auth.Load(errReaderAt{}, auth.Options{}); err == nil {
		t.Fatal("读取出错应该报错")
	}
	if _, err := auth.LoadFile("/nonexistent/keys.json", auth.Options{}); err == nil {
		t.Fatal("文件不存在应该报错")
	}
}

type errReaderAt struct{}

func (errReaderAt) Read([]byte) (int, error) { return 0, io.ErrUnexpectedEOF }

func TestKeyLengthBoundary(t *testing.T) {
	f := newFixture(t, nil)
	_, _ = f.store.Authenticate(req(auth.HeaderAPIKey, strings.Repeat("y", 256)))
	if out := f.log.String(); !strings.Contains(out, "unknown key") || strings.Contains(out, "too long") {
		t.Fatalf("256 个字符还在允许的范围内（只是不存在）:\n%s", out)
	}
	_, _ = f.store.Authenticate(req(auth.HeaderAPIKey, strings.Repeat("y", 257)))
	if !strings.Contains(f.log.String(), "key too long") {
		t.Fatalf("257 个字符超限:\n%s", f.log.String())
	}
}
```

运行：

```bash
gofmt -l server/; go vet ./server/auth/ && go test -race -count=1 -v ./server/auth/ 2>&1 | grep -E '^(---|ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestGenerateMakesLongRandomKeysAndTheirHashes (0.00s)
--- PASS: TestAKeyAuthenticatesToItsOwnTenantAndKeyID (0.00s)
--- PASS: TestEveryFailureLooksTheSameFromOutside (0.00s)
--- PASS: TestTheReasonGoesToTheServerLogAndTheKeyNeverDoes (0.00s)
--- PASS: TestExpiryIsInclusiveAndTheClockIsInjected (0.00s)
--- PASS: TestAnyPositionInTheKeyTableWorks (0.01s)
--- PASS: TestKeyFileValidation (0.12s)
--- PASS: TestKeyLengthBoundary (0.00s)
PASS
ok  	example.com/miniosb/server/auth	1.153s
```

测试里有三条值得说：

- **`EveryFailureLooksTheSameFromOutside`**：14 种失败（没有凭据、空、不存在、多一个字符、少一个字符、已吊销、已过期、`Basic` 不是 `Bearer`、重复的头、过长、`API-Key` 头无效而 `Authorization` 有效、查询串里的密钥）——逐一认证，**把返回的 `*Error` 全部 `DeepEqual` 到同一个**。不是“每个都是 401”，是“每个都是同一个 401”。
- **`TheReasonGoesToTheServerLogAndTheKeyNeverDoes`**：原因在日志里，吊销和过期的密钥有 `key_id`；然后把所有提交过的、所有生成过的密钥逐个搜索日志——一个都不该出现。
- **`ExpiryIsInclusiveAndTheClockIsInjected`**：`notAfter` 是**第一个无效的时刻**。到期前 1 纳秒有效，正好到期就无效。时钟是注入的，测试里没有 `time.Sleep`。

## 第 6 步：`quota` 包——并发下的配额

最朴素的实现是“数一数，没超就创建”。N 个请求同时到达时，N 个都数到 N−1 个，全部通过，租户拿到 2N−1 个沙箱。要在**没有全局锁**的前提下做对（server 可以起多个副本，状态在 apiserver 里，进程内的锁没用），用“先创建、再核对”：

1. **预检**：数一数活跃的，已经 ≥ 上限就直接 429，什么都不创建。这一步**不是为了正确性，是为了不被滥用**——超限的租户每秒狂发 `create`，不该让集群每秒创建又删除一堆 Pod。
2. **创建**。
3. **核对**：把租户的活跃沙箱按列表顺序（创建时间，其次 ID——一个全序）排好，看自己排第几。排在上限之后的，删掉自己，返回 429。

为什么对：所有并发的请求看到的是**同一个全序**，所以不管多少请求、多少副本同时核对，排在前 N 个的活下来、其余的删掉自己——一个被淘汰的沙箱不会让排在它前面的人被误杀（名次只和排在前面的有关）。代价：竞争的那一瞬间，会有短暂存在、随即被删除的沙箱。

几个细节：

- **占名额的状态**：Pending、Running、Pausing、Paused、Resuming、**Failed**。Stopping 和 Terminated 不占（正在释放）。Failed 占——它还留在集群里，直到有人删，租户得知道并处理。
- **数不出来就不创建**：预检的 List 失败，原样返回错误，不创建（配额检查失败时是关闭的）。核对失败或者看不到自己刚创建的沙箱：**删掉它**，返回可重试的 503——它可能就是超限的那个。
- **清理用脱离请求的 context。** 客户端在沙箱创建成功的那一刻断开（`ctx` 取消），正是最需要清理的时候——如果删除也用同一个 `ctx`，它会立刻失败，留下一个没核对过的沙箱。`context.WithoutCancel` + 10 秒的独立时限。删不掉的，**必须留下可以追查的日志**（超限的沙箱会一直存在，直到 TTL 或人工处理）。
- **上限的语义**：0 = 不限；负数 = 一个都不许（配置错误时宁可关闭，而不是悄悄变成“不限”）。

**新建 `server/servertest/racing.go`**

```go
package servertest

import (
	"context"
	"sync"
	"testing"
	"time"

	"example.com/miniosb/server"
)

// gate 让 want 个 goroutine 都到达之后一起放行。
type gate struct {
	mu   sync.Mutex
	n    int
	want int
	open chan struct{}
}

func newGate(want int) *gate { return &gate{want: want, open: make(chan struct{})} }

func (g *gate) arrive(t *testing.T) {
	g.mu.Lock()
	g.n++
	if g.n == g.want {
		close(g.open)
	}
	g.mu.Unlock()
	select {
	case <-g.open:
	case <-time.After(20 * time.Second):
		t.Error("栅栏超时：有请求没到达")
	}
}

// Racing 在 Service 外面架起两道栅栏，把"n 个请求同时数、同时创建、同时核对"这个最坏的交错变成确定的，
// 而不是靠调度器碰运气：
//   - 预检（PageSize 为 1 的 List）：n 个请求都数完——都看到同样的"还有空位"——之后才一起放行；
//   - 核对（PageSize 大于 1 的 List）：n 个请求都创建完之后才开始数。
//
// 这依赖配额装饰器的调用模式（先用 PageSize 1 预检，再用大页核对），它是测试配额的脚手架，不是通用工具。
type Racing struct {
	server.Service
	t       *testing.T
	pre     *gate
	created *gate
}

// NewRacing 包装 inner，等 n 个请求。
func NewRacing(t *testing.T, inner server.Service, n int) *Racing {
	return &Racing{Service: inner, t: t, pre: newGate(n), created: newGate(n)}
}

func (r *Racing) List(ctx context.Context, q server.ListQuery) ([]server.Sandbox, int, error) {
	if q.PageSize == 1 {
		items, total, err := r.Service.List(ctx, q)
		r.pre.arrive(r.t)
		return items, total, err
	}
	r.created.arrive(r.t)
	return r.Service.List(ctx, q)
}
```

**新建 `server/quota/quota.go`**

```go
// Package quota 给 server.Service 加一道"每个租户最多同时有 N 个活跃沙箱"的限制。
//
// 它是一个装饰器：包住任何 Service（内存的、Kubernetes 的），Create 以外的方法原样透传。
//
// 难点是并发。朴素的做法——"数一数，没超就创建"——在 N 个请求同时到达时全部数到 N-1，全部通过，
// 租户拿到 2N-1 个沙箱。要在没有全局锁的前提下（多个 server 副本，状态在 apiserver 里）做对，用"先创建、再核对"：
//
//  1. 预检：数一数活跃的；已经 ≥ 上限就直接 429，什么都不创建。
//     这一步不是为了正确性，而是为了不被滥用：一个超限的租户每秒狂发 create，不该让集群每秒创建又删除一堆 Pod。
//  2. 创建。
//  3. 核对：把租户的活跃沙箱按（创建时间, ID）排好序，看自己排第几。排在上限之后的，删掉自己，返回 429。
//
// 排序是全序，所有并发的请求看到的是同一个序，所以不管多少请求、多少副本同时进来，恰好排在前 N 个的活下来。
// 代价：在竞争的瞬间，会有短暂存在、随即被删除的沙箱（排在上限之后的那些）。
package quota

import (
	"context"
	"errors"
	"fmt"
	"log/slog"
	"net/http"
	"time"

	"example.com/miniosb/server"
)

// activeStates：占用配额的状态。Stopping / Terminated 正在释放资源，不占；Failed 占——
// 它还留在集群里，直到有人删掉它，租户得知道并且处理。
var activeStates = []string{
	string(server.StatePending), string(server.StateRunning), string(server.StatePausing),
	string(server.StatePaused), string(server.StateResuming), string(server.StateFailed),
}

const (
	pageSize     = server.MaxPageSize
	cleanupLimit = 10 * time.Second
)

// Service 是带配额的 server.Service。
type Service struct {
	server.Service
	limit func(tenant string) int
	log   *slog.Logger
}

// New 包装 inner。limit 返回租户的上限：0 = 不限；负数 = 一个都不许（配置错误时宁可关闭）。
func New(inner server.Service, limit func(tenant string) int, log *slog.Logger) *Service {
	if log == nil {
		log = slog.New(slog.NewTextHandler(discard{}, nil))
	}
	return &Service{Service: inner, limit: limit, log: log}
}

type discard struct{}

func (discard) Write(p []byte) (int, error) { return len(p), nil }

func exceeded(max int) *server.Error {
	return &server.Error{Status: http.StatusTooManyRequests, Code: server.CodeQuotaExceeded,
		Message: fmt.Sprintf("sandbox quota exceeded: at most %d active sandboxes are allowed", max)}
}

// Create 实现 server.Service。
func (s *Service) Create(ctx context.Context, req server.CreateRequest) (*server.Sandbox, error) {
	tenant := server.TenantFrom(ctx)
	max := s.limit(tenant)
	if max == 0 {
		return s.Service.Create(ctx, req)
	}
	if max < 0 {
		return nil, exceeded(0)
	}

	// 1. 预检。
	_, total, err := s.Service.List(ctx, server.ListQuery{States: activeStates, Page: 1, PageSize: 1})
	if err != nil {
		return nil, err // 数不出来就不创建：配额检查失败时是关闭的
	}
	if total >= max {
		return nil, exceeded(max)
	}

	// 2. 创建。
	sb, err := s.Service.Create(ctx, req)
	if err != nil {
		return nil, err
	}

	// 3. 核对。
	rank, err := s.rank(ctx, sb.ID, max)
	if err != nil {
		s.undo(ctx, tenant, sb.ID, "verify failed: "+err.Error())
		var se *server.Error
		if errors.As(err, &se) {
			return nil, se
		}
		return nil, &server.Error{Status: http.StatusServiceUnavailable, Code: server.CodeUnavailable, Message: "could not verify the quota, try again", RetryAfter: 1}
	}
	if rank > max {
		s.undo(ctx, tenant, sb.ID, "lost the race for the last slot")
		return nil, exceeded(max)
	}
	return sb, nil
}

var errNotVisible = errors.New("the sandbox just created is not in the tenant's list")

// rank 返回 id 在租户的活跃沙箱里的名次（从 1 开始）。名次超过 max 就不再往后翻：只需要知道"在不在前 max 个里"。
func (s *Service) rank(ctx context.Context, id string, max int) (int, error) {
	seen := 0
	for page := 1; ; page++ {
		items, total, err := s.Service.List(ctx, server.ListQuery{States: activeStates, Page: page, PageSize: pageSize})
		if err != nil {
			return 0, err
		}
		for i := range items {
			seen++
			if items[i].ID == id {
				return seen, nil
			}
			if seen >= max {
				return seen + 1, nil // 前面（含这一个）已经有 max 个别人了，我至少排 max+1
			}
		}
		if len(items) == 0 || seen >= total {
			return 0, errNotVisible
		}
	}
}

// undo 删掉刚创建的沙箱。用脱离请求生命周期的 context：客户端已经断开（ctx 取消）正是最需要清理的时候。
func (s *Service) undo(ctx context.Context, tenant, id, why string) {
	cctx, cancel := context.WithTimeout(context.WithoutCancel(ctx), cleanupLimit)
	defer cancel()
	if err := s.Service.Delete(cctx, id); err != nil {
		// 删不掉：沙箱会超出配额存在，直到被 TTL 回收或人工处理。必须留下记录。
		s.log.Error("quota: could not remove a sandbox that exceeds the quota", "tenant", tenant, "sandbox", id, "why", why, "err", err.Error())
		return
	}
	s.log.Info("quota: removed a sandbox that exceeds the quota", "tenant", tenant, "sandbox", id, "why", why)
}
```

运行：

```bash
gofmt -l server/; go vet ./server/... && echo VET_OK
```

你应该看到（节选，时间/数字会略有出入）：

```
VET_OK
```

### 怎么测一个“最坏的交错”

“10 个 goroutine 同时创建，看看有几个成功”是个**靠运气的测试**：调度器碰巧让它们错开，就测不出问题。我们要的是确定性地制造最坏的交错——`servertest.Racing` 在 Service 外面架两道栅栏：

- 预检的 `List`（`PageSize == 1`）：n 个请求都数完——**都看到“还有空位”**——之后才一起放行；
- 核对的 `List`（大页）：n 个请求都**创建完**之后，才开始数。

这样 n 个请求必然走完“全部预检通过 → 全部创建 → 全部核对”的最坏路径。上限 3、10 个请求：恰好 3 个成功、7 个 429，**活下来的恰好是名次最靠前的 3 个**，最后租户的活跃沙箱数恰好是 3。同样的测试在 2 个、5 个独立的 `quota.Service` 实例上跑——它们之间没有任何共享内存，只共用后面的存储，就是多个 server 副本的样子。还有一个**对照实验**：只有预检、没有核对的朴素实现，在同样的栅栏下放进了 10 个——它证明测试里“预检全部通过”这个前提是真的发生了，核对才是正确性的来源。

**新建 `server/quota/quota_test.go`**

```go
package quota_test

import (
	"bytes"
	"context"
	"errors"
	"fmt"
	"log/slog"
	"sort"
	"strings"
	"sync"
	"sync/atomic"
	"testing"
	"time"

	"example.com/miniosb/server"
	"example.com/miniosb/server/quota"
	"example.com/miniosb/server/servertest"
)

type syncBuf struct {
	mu sync.Mutex
	b  bytes.Buffer
}

func (s *syncBuf) Write(p []byte) (int, error) { s.mu.Lock(); defer s.mu.Unlock(); return s.b.Write(p) }
func (s *syncBuf) String() string              { s.mu.Lock(); defer s.mu.Unlock(); return s.b.String() }

func ten(name string) context.Context { return server.WithTenant(context.Background(), name) }

func limits(m map[string]int) func(string) int { return func(t string) int { return m[t] } }

// spy 包住真实的 Service，记录调用、按需注入失败。
type spy struct {
	server.Service
	creates atomic.Int64
	deletes atomic.Int64

	failList   func(q server.ListQuery) error // 返回非 nil = 这次 List 失败
	afterCreat func(ctx context.Context)      // Create 成功之后（比如取消 ctx）
	failDelete error
	hideNew    atomic.Bool // 核对用的 List 不返回刚创建的沙箱
}

func (s *spy) Create(ctx context.Context, r server.CreateRequest) (*server.Sandbox, error) {
	sb, err := s.Service.Create(ctx, r)
	if err == nil {
		s.creates.Add(1)
		if s.afterCreat != nil {
			s.afterCreat(ctx)
		}
	}
	return sb, err
}

func (s *spy) Delete(ctx context.Context, id string) error {
	s.deletes.Add(1)
	if s.failDelete != nil {
		return s.failDelete
	}
	if ctx.Err() != nil {
		return ctx.Err()
	}
	return s.Service.Delete(ctx, id)
}

func (s *spy) List(ctx context.Context, q server.ListQuery) ([]server.Sandbox, int, error) {
	if s.failList != nil {
		if err := s.failList(q); err != nil {
			return nil, 0, err
		}
	}
	if ctx.Err() != nil {
		return nil, 0, ctx.Err()
	}
	items, total, err := s.Service.List(ctx, q)
	if err == nil && s.hideNew.Load() && q.PageSize > 1 {
		items, total = nil, 0
	}
	return items, total, err
}

type rig struct {
	mem *server.Memory
	clk *servertest.FakeClock
	spy *spy
	q   *quota.Service
	log *syncBuf
}

func newRig(t *testing.T, lim map[string]int) *rig {
	t.Helper()
	clk := servertest.NewClock()
	mem := server.NewMemory(server.MemoryOptions{Now: clk.Now})
	sp := &spy{Service: mem}
	lg := &syncBuf{}
	return &rig{mem: mem, clk: clk, spy: sp, log: lg, q: quota.New(sp, limits(lim), slog.New(slog.NewTextHandler(lg, nil)))}
}

func (g *rig) create(ctx context.Context) (*server.Sandbox, error) {
	g.clk.Advance(time.Millisecond)
	return g.q.Create(ctx, servertest.ValidRequest())
}

func (g *rig) mustCreate(t *testing.T, ctx context.Context) *server.Sandbox {
	t.Helper()
	sb, err := g.create(ctx)
	if err != nil {
		t.Fatal(err)
	}
	return sb
}

func (g *rig) active(t *testing.T, ctx context.Context) int {
	t.Helper()
	_, total, err := g.mem.List(ctx, server.ListQuery{States: []string{"Pending", "Running", "Pausing", "Paused", "Resuming", "Failed"}, Page: 1, PageSize: 1})
	if err != nil {
		t.Fatal(err)
	}
	return total
}

func wantQuota(t *testing.T, err error) {
	t.Helper()
	e, ok := err.(*server.Error)
	if !ok || e.Status != 429 || e.Code != server.CodeQuotaExceeded || !strings.Contains(e.Message, "quota") {
		t.Fatalf("want 429 QUOTA_EXCEEDED, got %v", err)
	}
}

func TestTheLimitIsPerTenantAndZeroMeansUnlimited(t *testing.T) {
	g := newRig(t, map[string]int{"alpha": 2, "beta": 5})
	a, b, free := ten("alpha"), ten("beta"), ten("nolimit")
	g.mustCreate(t, a)
	g.mustCreate(t, a)
	_, err := g.create(a)
	wantQuota(t, err)
	if g.spy.creates.Load() != 2 {
		t.Fatalf("超限的请求不该走到 Create（否则集群在为被拒绝的请求建了又删）: %d 次创建", g.spy.creates.Load())
	}
	// alpha 满了不影响 beta；beta 有自己的上限；没配上限（0）的不受限。
	for i := 0; i < 5; i++ {
		g.mustCreate(t, b)
	}
	_, err = g.create(b)
	wantQuota(t, err)
	for i := 0; i < 30; i++ {
		g.mustCreate(t, free)
	}
	// 匿名（空租户）也是一个租户，上限 0 = 不限。
	g.mustCreate(t, context.Background())
	if g.active(t, a) != 2 || g.active(t, b) != 5 || g.active(t, free) != 30 {
		t.Fatal("数量")
	}
}

func TestOnlyActiveSandboxesCount(t *testing.T) {
	g := newRig(t, map[string]int{"alpha": 3})
	a := ten("alpha")
	s1, s2, s3 := g.mustCreate(t, a), g.mustCreate(t, a), g.mustCreate(t, a)
	_, err := g.create(a)
	wantQuota(t, err)

	// Pending、Running、Failed 都占名额。
	if err := g.mem.Settle(s1.ID); err != nil { // 注意：Memory 的"外部世界"接口不看租户
		t.Fatal(err)
	}
	if err := g.mem.Fail(s2.ID, "OOM", "out of memory"); err != nil {
		t.Fatal(err)
	}
	_, err = g.create(a)
	wantQuota(t, err)

	// 删除（Stopping）立刻释放名额；彻底消失之后也不占。
	if err := g.q.Delete(a, s3.ID); err != nil {
		t.Fatal(err)
	}
	g.mustCreate(t, a)
	_, err = g.create(a)
	wantQuota(t, err)
	if err := g.mem.Finish(s3.ID); err != nil {
		t.Fatal(err)
	}
	_, err = g.create(a)
	wantQuota(t, err)
	// 删掉 Failed 的，名额回来了。
	if err := g.q.Delete(a, s2.ID); err != nil {
		t.Fatal(err)
	}
	g.mustCreate(t, a)
}

func TestNegativeLimitDeniesEverythingAndTouchesNothing(t *testing.T) {
	g := newRig(t, map[string]int{"broken": -1})
	_, err := g.create(ten("broken"))
	wantQuota(t, err)
	if !strings.Contains(err.Error(), "at most 0 ") {
		t.Fatalf("消息应该说“一个都不许”，而不是把负数念出来: %v", err)
	}
	if g.spy.creates.Load() != 0 {
		t.Fatal("负的上限是配置错误：宁可一个都不给")
	}
}

func TestOtherMethodsPassThrough(t *testing.T) {
	g := newRig(t, map[string]int{"alpha": 1})
	a := ten("alpha")
	sb := g.mustCreate(t, a)
	if got, err := g.q.Get(a, sb.ID); err != nil || got.ID != sb.ID {
		t.Fatal(got, err)
	}
	v := "x"
	if _, err := g.q.PatchMetadata(a, sb.ID, map[string]*string{"k": &v}); err != nil {
		t.Fatal(err)
	}
	if _, err := g.q.Renew(a, sb.ID, g.clk.Now().Add(2*time.Hour)); err != nil {
		t.Fatal(err)
	}
	if items, total, err := g.q.List(a, server.ListQuery{Page: 1, PageSize: 10}); err != nil || total != 1 || len(items) != 1 {
		t.Fatal(total, err)
	}
	// 其他租户的沙箱，配额装饰器一样看不到（它没有绕过租户隔离）。
	if _, err := g.q.Get(ten("beta"), sb.ID); err == nil {
		t.Fatal("装饰器不能把别的租户的沙箱暴露出来")
	}
}

func TestIfTheCountFailsNothingIsCreated(t *testing.T) {
	g := newRig(t, map[string]int{"alpha": 5})
	boom := &server.Error{Status: 503, Code: server.CodeUnavailable, Message: "apiserver down", RetryAfter: 1}
	g.spy.failList = func(server.ListQuery) error { return boom }
	_, err := g.create(ten("alpha"))
	if err != boom {
		t.Fatalf("预检数不出来：错误要原样传出: %v", err)
	}
	if g.spy.creates.Load() != 0 {
		t.Fatal("数不出来就不能创建（配额检查失败时是关闭的）")
	}
}

func TestIfVerificationFailsTheSandboxIsRemoved(t *testing.T) {
	g := newRig(t, map[string]int{"alpha": 5})
	// 预检通过（PageSize 1），核对（PageSize > 1）失败。
	g.spy.failList = func(q server.ListQuery) error {
		if q.PageSize > 1 {
			return &server.Error{Status: 503, Code: server.CodeUnavailable, Message: "apiserver down", RetryAfter: 1}
		}
		return nil
	}
	_, err := g.create(ten("alpha"))
	if e, ok := err.(*server.Error); !ok || e.Status != 503 {
		t.Fatalf("%v", err)
	}
	if g.active(t, ten("alpha")) != 0 || g.spy.deletes.Load() != 1 {
		t.Fatal("核对不了就不能留下这个沙箱：它可能是超限的那个")
	}

	// 核对时找不到刚创建的沙箱（列表滞后、被别人删了……）：同样不留下，并且是可重试的 503，不是 500。
	g.spy.failList = nil
	g.spy.hideNew.Store(true)
	_, err = g.create(ten("alpha"))
	if e, ok := err.(*server.Error); !ok || e.Status != 503 || e.Code != server.CodeUnavailable || e.RetryAfter != 1 {
		t.Fatalf("%v", err)
	}
	if g.active(t, ten("alpha")) != 0 {
		t.Fatal("看不到自己的沙箱，就当它超限处理")
	}
}

func TestCleanupSurvivesAClientThatHungUp(t *testing.T) {
	g := newRig(t, map[string]int{"alpha": 5})
	ctx, cancel := context.WithCancel(ten("alpha"))
	defer cancel()
	// 客户端在沙箱创建成功的那一刻断开；核对 List 因此失败。清理删除必须不受已取消的 ctx 影响。
	g.spy.afterCreat = func(context.Context) { cancel() }
	_, err := g.q.Create(ctx, servertest.ValidRequest())
	if err == nil {
		t.Fatal("ctx 已取消，不该成功")
	}
	if g.active(t, ten("alpha")) != 0 {
		t.Fatal("客户端断开之后留下了一个没核对过的沙箱")
	}
}

func TestACleanupThatFailsIsLoggedAndTheAnswerIsStill429(t *testing.T) {
	g := newRig(t, map[string]int{"alpha": 1})
	// 让核对 List 看到 2 个（自己排第 2）：用另一个 Service 实例先塞一个排在前面的进去，再绕过预检。
	first := g.mustCreate(t, ten("alpha"))
	g.spy.failDelete = errors.New("apiserver: connection refused")
	pre := &preCheckBlind{spy: g.spy}
	q := quota.New(pre, limits(map[string]int{"alpha": 1}), slog.New(slog.NewTextHandler(g.log, nil)))
	g.clk.Advance(time.Millisecond)
	_, err := q.Create(ten("alpha"), servertest.ValidRequest())
	wantQuota(t, err)
	out := g.log.String()
	if !strings.Contains(out, "could not remove") || !strings.Contains(out, "connection refused") || !strings.Contains(out, `tenant=alpha`) {
		t.Fatalf("删不掉超限的沙箱必须留下可以追查的记录:\n%s", out)
	}
	_ = first
}

// preCheckBlind 让预检（PageSize 1 的 List）总是看到 0 个——模拟另一个副本刚好在并发地创建。
type preCheckBlind struct{ *spy }

func (p *preCheckBlind) List(ctx context.Context, q server.ListQuery) ([]server.Sandbox, int, error) {
	if q.PageSize == 1 {
		return nil, 0, nil
	}
	return p.spy.List(ctx, q)
}

func TestRankingWorksAcrossPages(t *testing.T) {
	g := newRig(t, map[string]int{"alpha": 300})
	a := ten("alpha")
	for i := 0; i < 205; i++ { // 绕过配额直接塞进去：新沙箱会排在第 2 页
		g.clk.Advance(time.Millisecond)
		if _, err := g.mem.Create(a, servertest.ValidRequest()); err != nil {
			t.Fatal(err)
		}
	}
	sb := g.mustCreate(t, a)
	if sb == nil || g.active(t, a) != 206 {
		t.Fatal("第 206 个应该成功")
	}
}

// runRace 让 n 个请求在 instances 个 quota.Service 上同时抢 limit 个名额。
func runRace(t *testing.T, instances, n, limit int) {
	t.Helper()
	clk := servertest.NewClock() // 时钟不动：所有沙箱的创建时间相同，名次只由 ID 决定
	mem := server.NewMemory(server.MemoryOptions{Now: clk.Now})
	r := servertest.NewRacing(t, mem, n)
	var qs []*quota.Service
	for i := 0; i < instances; i++ {
		qs = append(qs, quota.New(r, limits(map[string]int{"alpha": limit}), nil))
	}
	var wg sync.WaitGroup
	var mu sync.Mutex
	var won, lost []string
	var other []error
	for i := 0; i < n; i++ {
		wg.Add(1)
		go func(q *quota.Service) {
			defer wg.Done()
			sb, err := q.Create(ten("alpha"), servertest.ValidRequest())
			mu.Lock()
			defer mu.Unlock()
			switch e, _ := err.(*server.Error); {
			case err == nil:
				won = append(won, sb.ID)
			case e != nil && e.Code == server.CodeQuotaExceeded:
				lost = append(lost, "x")
			default:
				other = append(other, err)
			}
		}(qs[i%instances])
	}
	wg.Wait()
	if len(other) != 0 {
		t.Fatal(other)
	}
	if len(won) != limit || len(lost) != n-limit {
		t.Fatalf("%d 个请求抢 %d 个名额：成功 %d，被拒 %d", n, limit, len(won), len(lost))
	}
	// 活下来的恰好是名次最靠前的那几个：名次由 Service 的列表顺序定义（全序），所有请求看到的是同一个序。
	all, _, err := mem.List(ten("alpha"), server.ListQuery{Page: 1, PageSize: 200})
	if err != nil || len(all) != n {
		t.Fatalf("%d 个沙箱（应该是 %d 个，输家只是 Stopping）%v", len(all), n, err)
	}
	var first []string
	for _, sb := range all[:limit] {
		first = append(first, sb.ID)
	}
	sort.Strings(first)
	sort.Strings(won)
	if fmt.Sprint(won) != fmt.Sprint(first) {
		t.Fatalf("活下来的不是排在最前面的 %d 个:\n%v\n%v", limit, won, first)
	}
	_, total, err := mem.List(ten("alpha"), server.ListQuery{States: []string{"Pending", "Running"}, Page: 1, PageSize: 1})
	if err != nil || total != limit {
		t.Fatalf("最终活跃的沙箱数 %d（应该恰好是上限 %d）%v", total, limit, err)
	}
}

func TestConcurrentCreatesNeverExceedTheLimit(t *testing.T) {
	runRace(t, 1, 10, 3)
}

func TestTheLimitHoldsAcrossServerReplicas(t *testing.T) {
	// 两个（或五个）独立的 quota.Service，互相之间没有任何共享的内存，只共用后面的存储——就是多个 server 副本的样子。
	runRace(t, 2, 10, 3)
	runRace(t, 5, 20, 7)
}

func TestTheRaceIsDeterministicallyBadWithoutVerification(t *testing.T) {
	// 对照实验：只有预检、没有核对的朴素实现，在同样的交错下会放进 n 个。
	// 它证明上面的测试里"预检全部通过"这个前提是真的发生了——核对才是正确性的来源。
	clk := servertest.NewClock()
	mem := server.NewMemory(server.MemoryOptions{Now: clk.Now})
	var gate sync.WaitGroup
	gate.Add(10)
	var wg sync.WaitGroup
	var ok atomic.Int64
	for i := 0; i < 10; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			_, total, _ := mem.List(ten("alpha"), server.ListQuery{Page: 1, PageSize: 1})
			gate.Done()
			gate.Wait()
			if total < 3 {
				if _, err := mem.Create(ten("alpha"), servertest.ValidRequest()); err == nil {
					ok.Add(1)
				}
			}
		}()
	}
	wg.Wait()
	if ok.Load() != 10 {
		t.Fatalf("对照实验应该放进 10 个，实际 %d", ok.Load())
	}
}
```

**新建 `server/k8s/quota_test.go`**

```go
package k8s

import (
	"context"
	"sync"
	"testing"

	"example.com/miniosb/server"
	"example.com/miniosb/server/quota"
	"example.com/miniosb/server/servertest"
)

// 配额装饰器跑在 Kubernetes 实现上：并发创建 + 多个 server 副本，也只有上限那么多个活下来，
// 并且被淘汰的那些在 apiserver 里真的进入了删除流程。
func TestQuotaHoldsOverTheKubernetesServiceAcrossReplicas(t *testing.T) {
	const n, limit = 12, 4
	clk := servertest.NewClock()
	w := newWorld(t, clk)
	race := servertest.NewRacing(t, w.svc, n)
	lim := func(string) int { return limit }
	replicas := []*quota.Service{quota.New(race, lim, nil), quota.New(race, lim, nil), quota.New(race, lim, nil)}
	ctx := server.WithTenant(context.Background(), "alpha")

	var wg sync.WaitGroup
	var mu sync.Mutex
	won, quotaErrs := 0, 0
	for i := 0; i < n; i++ {
		wg.Add(1)
		go func(q *quota.Service) {
			defer wg.Done()
			_, err := q.Create(ctx, servertest.ValidRequest())
			mu.Lock()
			defer mu.Unlock()
			if err == nil {
				won++
			} else if e, ok := err.(*server.Error); ok && e.Code == server.CodeQuotaExceeded {
				quotaErrs++
			} else {
				t.Errorf("意外的错误: %v", err)
			}
		}(replicas[i%len(replicas)])
	}
	wg.Wait()
	if won != limit || quotaErrs != n-limit {
		t.Fatalf("成功 %d 被拒 %d", won, quotaErrs)
	}
	active, total, err := w.svc.List(ctx, server.ListQuery{States: []string{"Pending", "Running"}, Page: 1, PageSize: 100})
	if err != nil || total != limit || len(active) != limit {
		t.Fatalf("活跃 %d: %v", total, err)
	}
	// 另一个租户完全不受影响。
	other := server.WithTenant(context.Background(), "beta")
	if _, total, _ := w.svc.List(other, server.ListQuery{Page: 1, PageSize: 10}); total != 0 {
		t.Fatal(total)
	}
}
```

运行：

```bash
gofmt -l server/; go vet ./server/... && go test -race -count=3 ./server/quota/ 2>&1 | tail -5; go test -race -count=3 -run Quota -v ./server/k8s/ 2>&1 | grep -E '^(---|ok|FAIL)'
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/server/quota	1.050s
--- PASS: TestQuotaHoldsOverTheKubernetesServiceAcrossReplicas (0.10s)
--- PASS: TestQuotaHoldsOverTheKubernetesServiceAcrossReplicas (0.08s)
--- PASS: TestQuotaHoldsOverTheKubernetesServiceAcrossReplicas (0.07s)
ok  	example.com/miniosb/server/k8s	1.268s
```

同样的竞争在 Kubernetes 实现上也成立（3 个副本、12 个请求、上限 4）：4 个活下来，另外 8 个**在 apiserver 里真的进入了删除流程**，另一个租户完全不受影响。

## 第 7 步：审计 sink，和整条链路

审计 sink 把 `AuditEvent` 写成一行 JSON（`log/slog`）。它**逐字段列出**，而不是把整个结构体丢给 slog：以后 `AuditEvent` 多了字段，要经过这里的审查才会进日志。认证失败（401）用 Warn 级别，方便按级别筛出来。访问日志和审计日志分开：访问日志回答“服务器收到了什么”，可以采样、可以丢；审计回答“谁对什么做了什么”，不行；访问日志里没有身份，审计日志里没有请求内容。

**新建 `server/audit/audit.go`**

```go
// Package audit 把 server.AuditEvent 写成结构化日志（一行一个 JSON 对象，用 log/slog）。
//
// 访问日志回答"服务器收到了什么请求"，审计日志回答"谁对什么做了什么"。两者分开：访问日志可以采样、可以丢，
// 审计日志不行；访问日志里没有身份，审计日志里没有请求内容。
package audit

import (
	"context"
	"log/slog"
	"net/http"

	"example.com/miniosb/server"
)

// Sink 返回可以放进 server.Options.Audit 的函数。认证失败（401）用 Warn 级别，方便按级别筛出来；其余是 Info。
func Sink(l *slog.Logger) func(server.AuditEvent) {
	return func(e server.AuditEvent) {
		level := slog.LevelInfo
		if e.Status == http.StatusUnauthorized {
			level = slog.LevelWarn
		}
		// 逐字段列出，而不是把整个结构体丢给 slog：以后 AuditEvent 多了字段，要经过这里的审查才会进日志。
		l.LogAttrs(context.Background(), level, "audit",
			slog.Time("event_time", e.Time),
			slog.String("request_id", e.RequestID),
			slog.Bool("authenticated", e.Authenticated),
			slog.String("key_id", e.KeyID),
			slog.String("tenant", e.Tenant),
			slog.String("method", e.Method),
			slog.String("route", e.Route),
			slog.String("sandbox", e.SandboxID),
			slog.Int("status", e.Status),
			slog.String("error_code", e.ErrorCode),
			slog.Duration("duration", e.Duration),
			slog.String("remote", e.Remote),
		)
	}
}
```

**新建 `server/audit/audit_test.go`**

```go
package audit_test

import (
	"bytes"
	"encoding/json"
	"log/slog"
	"strings"
	"testing"
	"time"

	"example.com/miniosb/server"
	"example.com/miniosb/server/audit"
)

func TestSinkWritesOneJSONLinePerEventWithExactlyTheAuditFields(t *testing.T) {
	var buf bytes.Buffer
	sink := audit.Sink(slog.New(slog.NewJSONHandler(&buf, nil)))
	at := time.Date(2030, 1, 2, 3, 4, 5, 0, time.UTC)
	sink(server.AuditEvent{Time: at, RequestID: "r1", Authenticated: true, KeyID: "key-a", Tenant: "alpha", Method: "DELETE",
		Route: "DELETE /sandboxes/{id}", SandboxID: "sbx-1", Status: 404, ErrorCode: "SANDBOX::NOT_FOUND", Duration: 1500 * time.Microsecond, Remote: "10.0.0.7"})
	sink(server.AuditEvent{Time: at, RequestID: "r2", Method: "GET", Status: 401, ErrorCode: "SANDBOX::UNAUTHORIZED", Remote: "10.0.0.8"})

	lines := strings.Split(strings.TrimSpace(buf.String()), "\n")
	if len(lines) != 2 {
		t.Fatalf("%d 行:\n%s", len(lines), buf.String())
	}
	var a, b map[string]any
	if err := json.Unmarshal([]byte(lines[0]), &a); err != nil {
		t.Fatal(err)
	}
	if err := json.Unmarshal([]byte(lines[1]), &b); err != nil {
		t.Fatal(err)
	}
	want := map[string]any{"msg": "audit", "level": "INFO", "event_time": "2030-01-02T03:04:05Z", "request_id": "r1", "authenticated": true,
		"key_id": "key-a", "tenant": "alpha", "method": "DELETE", "route": "DELETE /sandboxes/{id}", "sandbox": "sbx-1",
		"status": float64(404), "error_code": "SANDBOX::NOT_FOUND", "duration": float64(1500000), "remote": "10.0.0.7"}
	delete(a, "time") // slog 自己加的"写入时刻"，和 event_time（请求发生的时刻）不是一回事
	if len(a) != len(want) {
		t.Fatalf("字段集合不对（多了或少了）: %v", a)
	}
	for k, v := range want {
		if a[k] != v {
			t.Errorf("%s = %v (%T), want %v", k, a[k], a[k], v)
		}
	}
	// 认证失败：Warn 级别，没有身份。
	if b["level"] != "WARN" || b["authenticated"] != false || b["key_id"] != "" || b["tenant"] != "" || b["status"] != float64(401) {
		t.Fatalf("%v", b)
	}
}
```

最后是把所有层接在一起的测试：真的 HTTP 服务器，里面是**真的密钥文件加载 → 认证 → 租户 → 配额 → Memory → 审计**。每一层单独都有测试，这里看它们接起来之后的行为：没带密钥和带了错的密钥响应**逐字节相同**；每个租户 2 个名额，第 3 个 429；beta 读 alpha 的沙箱得到的 404 与不存在的 ID 相同；删一个之后名额回来；审计里有 `key_id`、`tenant`、`QUOTA_EXCEEDED`、`UNAUTHORIZED`、`DELETE /sandboxes/{id}`、对端 `127.0.0.1`（请求里带的 `X-Forwarded-For: 6.6.6.6` 没有被采信），**没有任何一把密钥、没有镜像仓库密码**；健康检查没有审计。

**新建 `server/auth/integration_test.go`**

```go
package auth_test

import (
	"bytes"
	"encoding/json"
	"io"
	"log/slog"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"

	"example.com/miniosb/server"
	"example.com/miniosb/server/audit"
	"example.com/miniosb/server/auth"
	"example.com/miniosb/server/quota"
	"example.com/miniosb/server/servertest"
)

// 整条链路：HTTP → 认证 → 租户 → 配额 → 存储，加上审计。每一层单独都有测试，这里看它们接在一起之后的行为。
func TestTheWholeStackOverRealHTTP(t *testing.T) {
	f := newFixture(t, nil)
	clk := servertest.NewClock()
	mem := server.NewMemory(server.MemoryOptions{Now: clk.Now})
	auditBuf := &syncBuf{}
	h, err := server.NewHandler(quota.New(mem, func(string) int { return 2 }, nil), server.Options{
		Address: "ingress.example.com:8080", RouteMode: server.RouteHeader, Now: clk.Now,
		Auth: f.store, Audit: audit.Sink(slog.New(slog.NewJSONHandler(auditBuf, nil))),
	})
	if err != nil {
		t.Fatal(err)
	}
	srv := httptest.NewServer(h)
	defer srv.Close()

	do := func(method, path, body, key string, hdr ...string) (int, []byte) {
		t.Helper()
		r, _ := http.NewRequest(method, srv.URL+path, strings.NewReader(body))
		r.Header.Set("Content-Type", "application/json")
		if key != "" {
			r.Header.Set(auth.HeaderAPIKey, key)
		}
		for i := 0; i+1 < len(hdr); i += 2 {
			r.Header.Set(hdr[i], hdr[i+1])
		}
		resp, err := srv.Client().Do(r)
		if err != nil {
			t.Fatal(err)
		}
		defer resp.Body.Close()
		b, _ := io.ReadAll(resp.Body)
		return resp.StatusCode, b
	}
	alpha, beta := f.secret["alpha-ci"], f.secret["beta-prod"]
	body := `{"image":{"uri":"registry.example.com/app:1","auth":{"username":"u","password":"hunter2-registry"}},"entrypoint":["sh"],"resourceLimits":{"cpu":"500m","memory":"512Mi"},"timeout":3600}`

	// 认证。
	st1, b1 := do("GET", "/sandboxes", "", "")
	st2, b2 := do("GET", "/sandboxes", "", "osk_"+strings.Repeat("A", 43))
	if st1 != 401 || st2 != 401 || !bytes.Equal(b1, b2) {
		t.Fatalf("没带密钥和带了错的密钥，响应应该完全相同: %d %s / %d %s", st1, b1, st2, b2)
	}
	if st, _ := do("GET", "/health", "", ""); st != 200 {
		t.Fatal("health")
	}

	// 配额：每个租户 2 个。
	var ids []string
	for i := 0; i < 2; i++ {
		st, b := do("POST", "/sandboxes", body, alpha, "X-Forwarded-For", "6.6.6.6")
		var cr server.CreateResponse
		if st != 202 || json.Unmarshal(b, &cr) != nil {
			t.Fatalf("%d %s", st, b)
		}
		ids = append(ids, cr.ID)
	}
	st, b := do("POST", "/sandboxes", body, alpha)
	if st != 429 || !strings.Contains(string(b), server.CodeQuotaExceeded) {
		t.Fatalf("第 3 个: %d %s", st, b)
	}
	if st, _ := do("POST", "/sandboxes", body, beta); st != 202 {
		t.Fatal("beta 有自己的名额")
	}

	// 隔离。
	_, missing := do("GET", "/sandboxes/no-such-id", "", beta)
	st, got := do("GET", "/sandboxes/"+ids[0], "", beta)
	if st != 404 || strings.ReplaceAll(string(got), ids[0], "no-such-id") != string(missing) {
		t.Fatalf("%d %s", st, got)
	}
	var l server.ListResponse
	_, lb := do("GET", "/sandboxes", "", beta)
	if err := json.Unmarshal(lb, &l); err != nil || l.Pagination.TotalItems != 1 {
		t.Fatalf("%v %s", err, lb)
	}
	_, lb = do("GET", "/sandboxes", "", alpha)
	if err := json.Unmarshal(lb, &l); err != nil || l.Pagination.TotalItems != 2 {
		t.Fatalf("%v %s", err, lb)
	}

	// 删掉一个，名额回来。
	if st, _ := do("DELETE", "/sandboxes/"+ids[0], "", alpha); st != 204 {
		t.Fatal(st)
	}
	if st, _ := do("POST", "/sandboxes", body, alpha); st != 202 {
		t.Fatal("删除之后应该有名额了")
	}

	// 审计：谁、对什么、结果；没有任何密钥或镜像仓库密码；X-Forwarded-For 不被采信。
	out := auditBuf.String()
	for _, want := range []string{`"key_id":"alpha-ci"`, `"tenant":"alpha"`, `"key_id":"beta-prod"`, `"error_code":"SANDBOX::QUOTA_EXCEEDED"`,
		`"error_code":"SANDBOX::UNAUTHORIZED"`, `"route":"DELETE /sandboxes/{id}"`, `"sandbox":"` + ids[0] + `"`, `"remote":"127.0.0.1"`} {
		if !strings.Contains(out, want) {
			t.Fatalf("审计里缺 %s:\n%s", want, out)
		}
	}
	for _, secret := range append(valuesOf(f.secret), "hunter2-registry", "6.6.6.6") {
		if strings.Contains(out, secret) {
			t.Fatalf("审计里出现了 %q:\n%s", secret, out)
		}
	}
	if strings.Contains(out, "/health") {
		t.Fatal("健康检查不审计")
	}
}
```

运行：

```bash
gofmt -l server/; go vet ./server/... && go test -race -count=1 ./server/audit/ ./server/auth/ -v 2>&1 | grep -E '^(--- FAIL|ok|FAIL|PASS)|WholeStack'
```

你应该看到（节选，时间/数字会略有出入）：

```
PASS
ok  	example.com/miniosb/server/audit	1.017s
=== RUN   TestTheWholeStackOverRealHTTP
--- PASS: TestTheWholeStackOverRealHTTP (0.01s)
PASS
ok  	example.com/miniosb/server/auth	1.155s
```

## 第 8 步：装进 `cmd/server`，和一个发密钥的小工具

`cmd/server` 多三个旗标：

- `-api-keys 文件`：不给 = **不认证**，启动时打一条醒目的警告（所有请求都是匿名的，只适合本机开发）。给了但文件有问题 = **直接退出**：带着一份读不懂的认证配置运行，比不运行更糟。
- `-max-sandboxes N`：每租户活跃沙箱数上限，0 = 不限。
- `-audit-log 文件`：JSON 行，追加写，权限 `0600`；不给就写到标准错误。

`cmd/apikey` 生成一把密钥：标准输出第一行是密钥本身（**只显示这一次**），第二行是追加进密钥文件的条目（只含哈希）；说明文字写标准错误，所以重定向得到的就是这两行。

**新建 `cmd/apikey/main.go`**

```go
// 命令 apikey 生成一把新的 API 密钥，和它在密钥文件里的条目。
//
// 密钥只在这里出现一次：标准输出第一行是密钥本身（交给用户），第二行是要追加进密钥文件的条目（只含哈希）。
// 说明文字写在标准错误，所以 `apikey -id ci -tenant alpha > out.txt` 得到的就是这两行。
package main

import (
	"encoding/json"
	"flag"
	"fmt"
	"os"
	"time"

	"example.com/miniosb/server"
	"example.com/miniosb/server/auth"
)

func main() {
	id := flag.String("id", "", "密钥的名字（小写字母、数字、连字符），会出现在审计日志里")
	tenant := flag.String("tenant", "", "密钥属于哪个租户")
	valid := flag.Duration("valid-for", 0, "有效期；0 = 永不过期")
	flag.Parse()
	if !auth.ValidID(*id) || !server.ValidTenant(*tenant) {
		fmt.Fprintln(os.Stderr, "apikey: -id 必须是小写字母/数字/连字符（≤63），-tenant 必须是合法的租户名（≤63 个字符的字母、数字、-_.）")
		os.Exit(2)
	}
	secret, hash, err := auth.Generate(nil)
	if err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
	e := auth.Entry{ID: *id, Tenant: *tenant, SHA256: hash}
	if *valid > 0 {
		t := time.Now().UTC().Add(*valid).Truncate(time.Second)
		e.NotAfter = &t
	}
	entry, _ := json.Marshal(e)
	fmt.Fprintln(os.Stderr, "apikey: 第一行是密钥，只显示这一次，请立刻交给使用者；第二行是追加进密钥文件 keys[] 的条目（只含哈希）。")
	fmt.Println(secret)
	fmt.Println(string(entry))
}
```

**修改 `cmd/server/main.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	"example.com/miniosb/server"
)
```

新：

```go
	"example.com/miniosb/server"
	"example.com/miniosb/server/audit"
	"example.com/miniosb/server/auth"
	"example.com/miniosb/server/quota"
)
```

旧：

```go
	tick := flag.Duration("tick", 500*time.Millisecond, "内存运行时推进一步的间隔：Pending→Running、Stopping→消失、到期的开始停止")
	flag.Parse()
```

新：

```go
	tick := flag.Duration("tick", 500*time.Millisecond, "内存运行时推进一步的间隔：Pending→Running、Stopping→消失、到期的开始停止")
	keysFile := flag.String("api-keys", "", "密钥文件（JSON，只含哈希，用 cmd/apikey 生成条目）。不给 = 不认证，所有请求都是匿名的——只适合本机开发")
	maxSandboxes := flag.Int("max-sandboxes", 0, "每个租户同时活跃的沙箱数上限；0 = 不限")
	auditPath := flag.String("audit-log", "", "审计日志文件（JSON 行，追加写，权限 0600）；不给 = 写到标准错误")
	flag.Parse()
```

旧：

```go
	logger := slog.New(slog.NewTextHandler(os.Stderr, nil))
	svc := server.NewMemory(server.MemoryOptions{})
	h, err := server.NewHandler(svc, server.Options{
		Limits:    server.Limits{MaxTimeoutSeconds: int(maxTimeout.Seconds())},
```

新：

```go
	logger := slog.New(slog.NewTextHandler(os.Stderr, nil))
	var svc server.Service
	mem := server.NewMemory(server.MemoryOptions{})
	svc = mem
	if *maxSandboxes < 0 {
		log.Fatal("-max-sandboxes 不能是负数")
	}
	if *maxSandboxes > 0 {
		n := *maxSandboxes
		svc = quota.New(svc, func(string) int { return n }, logger)
	}
	opt := server.Options{
		Limits:    server.Limits{MaxTimeoutSeconds: int(maxTimeout.Seconds())},
```

旧：

```go
		Logger:    logger,
	})
	if err != nil {
```

新：

```go
		Logger:    logger,
	}
	if *keysFile != "" {
		store, err := auth.LoadFile(*keysFile, auth.Options{Logger: logger})
		if err != nil {
			log.Fatal(err) // 密钥文件有问题就别起来：带着一份读不懂的认证配置运行，比不运行更糟
		}
		opt.Auth = store
		logger.Info("server: authentication enabled", "keys", store.Len())
	} else {
		logger.Warn("server: authentication is DISABLED (no -api-keys): every request is anonymous; do not expose this port")
	}
	auditOut := os.Stderr
	if *auditPath != "" {
		f, err := os.OpenFile(*auditPath, os.O_APPEND|os.O_CREATE|os.O_WRONLY, 0o600)
		if err != nil {
			log.Fatal(err)
		}
		defer f.Close()
		auditOut = f
	}
	opt.Audit = audit.Sink(slog.New(slog.NewJSONHandler(auditOut, nil)))
	h, err := server.NewHandler(svc, opt)
	if err != nil {
```

旧：

```go
			case <-t.C:
				svc.Tick()
			}
```

新：

```go
			case <-t.C:
				mem.Tick()
			}
```

运行：

```bash
gofmt -l cmd/ server/; go build ./... && go vet ./cmd/... ./server/... && echo BUILD_OK
```

你应该看到（节选，时间/数字会略有出入）：

```
BUILD_OK
```

### 跑起来看

下面的脚本启动**真正的 server 二进制**（认证 + 每租户最多 2 个沙箱 + 审计文件），用 `cmd/apikey` 现发两把密钥，然后用 curl 逐条验证：没有密钥/错误的密钥都是 401，`/health` 免密钥；alpha 创建第 3 个得到 429；beta 读/删 alpha 的沙箱都是 404；两边的列表条数互不相干；删一个之后名额回来；最后看审计文件——谁、对什么、结果都在，密钥和镜像仓库密码**一次都没有出现**。

**新建 `demo/auth-demo.sh`**

```bash
#!/usr/bin/env bash
# 演示（O.29）：真正的 server 二进制开着认证、租户隔离、配额和审计，用 curl 逐条验证。
set -euo pipefail
cd "$(dirname "$0")/.."
W=$(mktemp -d)
go build -o $W/server ./cmd/server
go build -o $W/apikey ./cmd/apikey

# 发两把密钥：alpha 租户一把，beta 租户一把。密钥只显示一次，文件里只有哈希。
mk() { $W/apikey -id "$1" -tenant "$2" 2>/dev/null; }
A=$(mk alpha-ci alpha); B=$(mk beta-prod beta)
KA=$(echo "$A" | sed -n 1p); EA=$(echo "$A" | sed -n 2p)
KB=$(echo "$B" | sed -n 1p); EB=$(echo "$B" | sed -n 2p)
echo "{\"keys\":[$EA,$EB]}" > $W/keys.json
echo "== 密钥文件里有什么（只有哈希，没有密钥）"
jq -c '.keys[] | {id, tenant, sha256: (.sha256[0:16] + "…")}' $W/keys.json
echo -n "  密钥文件里出现密钥原文的次数: "; grep -c "$KA" $W/keys.json || true

PORT=$((20000 + RANDOM % 20000))
$W/server -addr 127.0.0.1:$PORT -ingress-address ingress.example.com:8080 -tick 300ms \
  -api-keys $W/keys.json -max-sandboxes 2 -audit-log $W/audit.jsonl 2>/dev/null &
PID=$!
trap 'kill $PID 2>/dev/null || true; rm -rf $W' EXIT
for _ in $(seq 1 50); do curl -sf "127.0.0.1:$PORT/health" >/dev/null && break || sleep 0.1; done
H=127.0.0.1:$PORT
code() { curl -s -o /dev/null -w '%{http_code}' "$@"; }
body='{"image":{"uri":"python:3.11","auth":{"username":"u","password":"hunter2-registry"}},"entrypoint":["python","-m","http.server"],"resourceLimits":{"cpu":"500m","memory":"512Mi"},"timeout":3600}'

echo "== 认证：没有密钥 / 错误的密钥 → 同一个 401；/health 不需要密钥"
code $H/sandboxes; echo -n "  "; code -H "OPEN-SANDBOX-API-KEY: osk_wrong" $H/sandboxes; echo -n "  "; code $H/health; echo
curl -si $H/sandboxes | grep -i -E '^(HTTP|WWW-Authenticate)' | tr -d '\r'
echo "== 配额：alpha 每个租户最多 2 个活跃沙箱"
for i in 1 2 3; do
  echo -n "  第 $i 个: "; curl -s -o /tmp/auth-demo-$$ -w '%{http_code} ' -H "OPEN-SANDBOX-API-KEY: $KA" -H 'Content-Type: application/json' -d "$body" $H/sandboxes
  jq -r '.id // .code' /tmp/auth-demo-$$ | sed 's/^\(........\).*/\1…/;'
  [ $i = 1 ] && ID=$(jq -r .id /tmp/auth-demo-$$)
done
rm -f /tmp/auth-demo-$$
echo "== 隔离：beta 看不到 alpha 的沙箱（404，和不存在的 ID 一模一样）"
echo -n "  alpha 自己: "; code -H "OPEN-SANDBOX-API-KEY: $KA" $H/sandboxes/$ID; echo
echo -n "  beta 读 alpha 的: "; code -H "OPEN-SANDBOX-API-KEY: $KB" $H/sandboxes/$ID; echo
echo -n "  beta 删 alpha 的: "; code -X DELETE -H "OPEN-SANDBOX-API-KEY: $KB" $H/sandboxes/$ID; echo
echo -n "  alpha 列表 / beta 列表 的条数: "
curl -s -H "OPEN-SANDBOX-API-KEY: $KA" $H/sandboxes | jq -c .pagination.totalItems | tr '\n' ' '
curl -s -H "OPEN-SANDBOX-API-KEY: $KB" $H/sandboxes | jq -c .pagination.totalItems
echo "== 删一个，名额回来"
code -X DELETE -H "OPEN-SANDBOX-API-KEY: $KA" $H/sandboxes/$ID; echo -n "  再建: "
code -H "OPEN-SANDBOX-API-KEY: $KA" -H 'Content-Type: application/json' -d "$body" $H/sandboxes; echo

echo "== 审计日志：谁、对什么、结果（没有密钥、没有镜像仓库密码）"
jq -c '{key_id, tenant, route, sandbox: (.sandbox[0:8]), status, error_code}' $W/audit.jsonl
echo -n "  日志里出现密钥的行数: "; grep -c -e "$KA" -e "$KB" -e hunter2-registry $W/audit.jsonl || true
```

运行：

```bash
bash demo/auth-demo.sh 2>&1 | grep -v '^$'
```

你应该看到（节选，时间/数字会略有出入）：

```
== 密钥文件里有什么（只有哈希，没有密钥）
{"id":"alpha-ci","tenant":"alpha","sha256":"36fd37d08139a83f…"}
{"id":"beta-prod","tenant":"beta","sha256":"4cdd1e6051240aec…"}
  密钥文件里出现密钥原文的次数: 0
== 认证：没有密钥 / 错误的密钥 → 同一个 401；/health 不需要密钥
401  401  200
HTTP/1.1 401 Unauthorized
Www-Authenticate: Bearer realm="opensandbox"
== 配额：alpha 每个租户最多 2 个活跃沙箱
  第 1 个: 202 c040d70b…
  第 2 个: 202 c37389a9…
  第 3 个: 429 SANDBOX:…
== 隔离：beta 看不到 alpha 的沙箱（404，和不存在的 ID 一模一样）
  alpha 自己: 200
  beta 读 alpha 的: 404
  beta 删 alpha 的: 404
  alpha 列表 / beta 列表 的条数: 2 0
== 删一个，名额回来
204  再建: 202
== 审计日志：谁、对什么、结果（没有密钥、没有镜像仓库密码）
{"key_id":"","tenant":"","route":"","sandbox":"","status":401,"error_code":"SANDBOX::UNAUTHORIZED"}
{"key_id":"","tenant":"","route":"","sandbox":"","status":401,"error_code":"SANDBOX::UNAUTHORIZED"}
{"key_id":"","tenant":"","route":"","sandbox":"","status":401,"error_code":"SANDBOX::UNAUTHORIZED"}
{"key_id":"alpha-ci","tenant":"alpha","route":"POST /sandboxes","sandbox":"c040d70b","status":202,"error_code":""}
{"key_id":"alpha-ci","tenant":"alpha","route":"POST /sandboxes","sandbox":"c37389a9","status":202,"error_code":""}
{"key_id":"alpha-ci","tenant":"alpha","route":"POST /sandboxes","sandbox":"","status":429,"error_code":"SANDBOX::QUOTA_EXCEEDED"}
{"key_id":"alpha-ci","tenant":"alpha","route":"GET /sandboxes/{id}","sandbox":"c040d70b","status":200,"error_code":""}
{"key_id":"beta-prod","tenant":"beta","route":"GET /sandboxes/{id}","sandbox":"c040d70b","status":404,"error_code":"SANDBOX::NOT_FOUND"}
{"key_id":"beta-prod","tenant":"beta","route":"DELETE /sandboxes/{id}","sandbox":"c040d70b","status":404,"error_code":"SANDBOX::NOT_FOUND"}
{"key_id":"alpha-ci","tenant":"alpha","route":"GET /sandboxes","sandbox":"","status":200,"error_code":""}
{"key_id":"beta-prod","tenant":"beta","route":"GET /sandboxes","sandbox":"","status":200,"error_code":""}
{"key_id":"alpha-ci","tenant":"alpha","route":"DELETE /sandboxes/{id}","sandbox":"c040d70b","status":204,"error_code":""}
{"key_id":"alpha-ci","tenant":"alpha","route":"POST /sandboxes","sandbox":"7580212c","status":202,"error_code":""}
  日志里出现密钥的行数: 0
```

## 第 9 步：重复运行与竞态

并发的配额、真的 HTTP、真的进程——最怕十次里出一次。

运行：

```bash
go test -race -count=8 ./server/... 2>&1 | tail -8
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/server	3.811s
ok  	example.com/miniosb/server/audit	1.019s
ok  	example.com/miniosb/server/auth	1.996s
ok  	example.com/miniosb/server/k8s	31.063s
ok  	example.com/miniosb/server/quota	1.091s
?   	example.com/miniosb/server/servertest	[no test files]
```

## 第 10 步：变异验证

92 个变异，每个拆掉一条保护，要求测试变红（必须是真正的 `--- FAIL` 或 panic，编译失败不算）。脚本里有两种写法：`try` 是“必须被抓住”，`survives` 是“已知抓不住，并且应该抓不住”。按保护的内容分：

- **认证入口**：认证被跳过、免认证的路径放宽（前缀、不看方法）、租户没放进 context、401 缺挑战头；
- **审计**：身份、错误码、沙箱 ID 的来源、健康检查不审计、不信 `X-Forwarded-For`、对端不带端口、路径 ID 截断、sink 的 panic 拦住、时间/状态/请求 ID/路由的来源；
- **Memory 与 Kubernetes 的租户范围**：每个方法各自一条（Get/Delete/PatchMetadata/Renew 各拆一次），List 的过滤，创建时记录租户，下推，内存复检，租户名校验；
- **密钥存储**：吊销、过期（边界差一、整个忽略）、严格解析的每一道关（未知字段、多余内容、空文件、个数与大小上限、ID/租户/哈希的格式、重复）、凭据来源的每个规则（重复头、优先级、scheme、大小写、空白、长度）、生成的密钥格式；
- **配额**：预检差一、没有预检、核对差一、没有核对、占名额的状态集、负的上限、核对翻页、名次提前返回、输了不删自己、清理的 context、503 与 `Retry-After`、删不掉时的日志；
- **审计 sink**：字段的增减、级别。

这一次同样是**先想后跑**：写变异之前，对每个变异问“哪个测试会抓住它”，答不上来的就是测试的洞。第一次运行之前补上了这些：

- **“文件太大”的用例被别的检查遮住了。** 最初的用例是在 JSON 里塞一个 1 MiB 的未知字段——但未知字段本来就会被拒绝，大小检查拆掉测试照样红，却不是因为它。改成合法内容后面补 1 MiB 空白（JSON 允许），这样只有大小检查能拒绝它；同时这也让 `LimitReader` 的“+1”（少读一个字节就分不出‘恰好等于上限’和‘超过上限’）有了测试。
- **“哈希太短”被解码错误遮住了。** 少一个字符是奇数长度，`hex.DecodeString` 自己就报错，长度检查没被碰到。加了少两个字符的用例（解出 31 字节）。
- **空密钥不单独处理，响应不变。** 对外是同一个 401，所以只有日志里的原因（`empty key`）能区分。原因本来就是日志的职责，于是测试去检查日志。
- **生成的密钥用标准 base64。** 长度一样、前缀一样，区别只是偶尔出现 `+` 和 `/`——请求头和 URL 里不安全的字符。加了字符集断言。
- **负的上限。** `max < 0` 这个分支拆掉后，负数会走预检路径：`total >= 负数` 恒真，结果也是 429，行为几乎一样，只有消息里的数字不同（“at most -1”）。于是断言消息，让这个分支有独自的理由存在。
- **租户下推被内存复检遮住了。** 下推只是优化，拆掉它结果依然正确——正是 O.28 说的“下推不是正确性的依据”。想抓住它只能看发给 apiserver 的请求，所以加了 recorder 测试。反过来，匿名租户没法下推，内存复检是它**唯一**的防线，租户契约里的“匿名只看到无主的”抓得住。
- **租户名拼进选择器。** 契约里的租户名都合法，`ValidTenant` 这道防线没人碰过。加了敌意租户名的测试：零个请求。
- **配额预检。** 拆掉预检，核对仍然能保证不超限，只是每个超限的请求都会白白创建再删除。结果正确，代价不同——所以测试数的是 `Create` 的调用次数（超限的请求不该走到 Create）。

跑起来之后：**92 个变异，90 个被抓住，2 个存活。** 两个脚本写错了（拆掉 `scheme` 的检查之后变量没人用，编译失败），修完重跑，被抓住。

两个存活的是**预期的**，而且值得讲清楚：

- **“找到就提前退出”和“只比较哈希的前 8 个字节”**。第一个是时序侧信道——比较耗时随命中的位置变化；第二个把 256 位的比较缩成 64 位。测试**观察不到**前者（耗时的差别是纳秒级，测试里量它只会得到一个时灵时不灵的测试），后者要找到前 64 位相同的两个 SHA-256 才能让测试失败——这在计算上不可行。这类保护**只能靠阅读和审查**，不能靠测试：代码里的注释说明了为什么逐把比较、不提前退出，这就是它能留下的全部。把它们列在脚本里（用 `survives` 而不是 `try`）是为了让“这里没有测试保护”这件事本身可见，并且在有人真的加了能抓住它们的测试时，脚本会提醒我们把课文改掉。

**新建 `demo/mutate-auth.sh`**

```bash
#!/usr/bin/env bash
# 变异测试（O.29）：逐个拆掉认证 / 租户隔离 / 配额 / 审计里的一条保护，确认测试套件会变红。
set -u
src=$(cd "$(dirname "$0")/.." && pwd)
rc=0

run() { # run <文件> <测试包> <sed 表达式> <描述> <期望:catch|survive>
  local file=$1 pkg=$2 expr=$3 desc=$4 want=$5 tmp
  tmp=$(mktemp -d)
  mkdir -p "$tmp/m" && cp -r "$src/go.mod" "$src/kube" "$src/internal" "$src/ingress" "$src/server" "$tmp/m/"
  sed -i "$expr" "$tmp/m/server/$file"
  if diff -q "$src/server/$file" "$tmp/m/server/$file" >/dev/null; then
    echo "✗ 变异没有生效（sed 没匹配到）: $desc"; rc=1; rm -rf "$tmp"; return
  fi
  if (cd "$tmp/m" && go test -count=1 -timeout 120s "$pkg" >"$tmp/out" 2>&1); then
    if [ "$want" = survive ]; then
      echo "○ 变异存活（预期的，见课文）: $desc"
    else
      echo "✗ 变异存活（测试没有发现）: $desc"; rc=1
    fi
  elif grep -q "\[build failed\]" "$tmp/out"; then
    echo "✗ 变异根本没编译过，这不算被抓住: $desc"; rc=1; head -3 "$tmp/out" | sed 's/^/    /'
  elif [ "$want" = survive ]; then
    echo "✗ 本该存活的变异被抓住了（课文要改）: $desc"; rc=1
  else
    echo "✓ 变异被抓住: $desc"
    grep -m1 -E -- "--- FAIL|panic" "$tmp/out" | sed 's/^/    /'
  fi
  rm -rf "$tmp"
}
try() { run "$2" "$3" "$4" "$1" catch; }
survives() { run "$2" "$3" "$4" "$1" survive; }

S=./server/
# ---- handler：认证入口、审计 ----
try "认证被跳过" handler.go $S 's/if h.opt.Auth != nil \&\& !isHealth(r) {/if false \&\& h.opt.Auth != nil \&\& !isHealth(r) {/'
try "免认证的路径放宽成 /health 前缀" handler.go $S 's/return r.Method == http.MethodGet \&\& r.URL.Path == "\/health"/return r.Method == http.MethodGet \&\& strings.HasPrefix(r.URL.Path, "\/health")/'
try "免认证不看方法" handler.go $S 's/return r.Method == http.MethodGet \&\& r.URL.Path == "\/health"/return r.URL.Path == "\/health"/'
try "认证通过了但租户没放进 context" handler.go $S 's/r = r.WithContext(WithTenant(r.Context(), p.Tenant))/_ = p.Tenant/'
try "审计里 Authenticated 恒为 false" handler.go $S 's/info.principal, info.authed = p, true/info.principal, info.authed = p, false/'
try "审计里没有身份" handler.go $S 's/info.principal, info.authed = p, true/_, info.authed = p, true/'
try "401 没有 WWW-Authenticate" handler.go $S 's/if e.Status == http.StatusUnauthorized {/if false \&\& e.Status == http.StatusUnauthorized {/'
try "审计里没有错误码" handler.go $S 's/info.code = e.Code/_ = e.Code/'
try "创建的沙箱 ID 不进审计" handler.go $S 's/info.sandbox = sb.ID \/\/.*/_ = sb.ID/'
try "健康检查也审计" handler.go $S 's/if h.opt.Audit == nil || isHealth(r) {/if h.opt.Audit == nil {/'
try "审计采信 X-Forwarded-For" handler.go $S 's/host, _, err := net.SplitHostPort(r.RemoteAddr)/host, _, err := net.SplitHostPort(r.RemoteAddr); if x := r.Header.Get("X-Forwarded-For"); x != "" { r.RemoteAddr = x + ":1"; host, _, err = net.SplitHostPort(r.RemoteAddr) }/'
try "审计的对端地址带着端口" handler.go $S 's/host, _, err := net.SplitHostPort(r.RemoteAddr)/host, _, err := net.SplitHostPort(r.RemoteAddr); host = r.RemoteAddr/'
try "审计里的沙箱 ID 不截断" handler.go $S 's/truncate(r.PathValue("id"), 64)/r.PathValue("id")/'
try "审计 sink 的 panic 不拦" handler.go $S 's/^\t\tif p := recover(); p != nil {/\t\tif p := recover(); false \&\& p != nil {/'
try "审计时间用零值" handler.go $S 's/Time: h.opt.Now(),/Time: time.Time{},/'
try "审计状态码恒为 200" handler.go $S 's/SandboxID: sandbox, Status: status,/SandboxID: sandbox, Status: 200,/'
try "审计请求 ID 为空" handler.go $S 's/RequestID: id, Authenticated/RequestID: "", Authenticated/'
try "审计路由记原始路径" handler.go $S 's/Route: r.Pattern,/Route: r.URL.Path,/'

# ---- Memory：租户范围 ----
try "Memory.Get 不看租户" memory.go $S '/func (m \*Memory) Get(/,/^}/ s/m.owned(ctx, id)/m.items[id]/'
try "Memory.Delete 不看租户" memory.go $S '/func (m \*Memory) Delete(/,/^}/ s/m.owned(ctx, id)/m.items[id]/'
try "Memory.PatchMetadata 不看租户" memory.go $S '/func (m \*Memory) PatchMetadata(/,/^}/ s/m.owned(ctx, id)/m.items[id]/'
try "Memory.Renew 不看租户" memory.go $S '/func (m \*Memory) Renew(/,/^}/ s/m.owned(ctx, id)/m.items[id]/'
try "Memory.List 不按租户过滤" memory.go $S 's/r.sb.Tenant == tenant \&\& matches/(r.sb.Tenant == tenant || true) \&\& matches/'
try "Memory.Create 不记录租户" memory.go $S 's/Tenant: *TenantFrom(ctx),/Tenant: "",/'
try "owned 只检查存在" memory.go $S 's/if !ok || r.sb.Tenant != TenantFrom(ctx) {/if !ok {/'
try "owned 比较写反" memory.go $S 's/r.sb.Tenant != TenantFrom(ctx)/r.sb.Tenant == TenantFrom(ctx)/'

# ---- Kubernetes：租户范围 ----
K=./server/k8s/
try "k8s.get 不看租户" k8s/service.go $K 's/if !ok || sb.Tenant != server.TenantFrom(ctx) {/if !ok {/'
try "创建时不打租户标签" k8s/service.go $K 's/obj.Metadata.Labels\[LabelTenant\] = tenant/_ = tenant/'
try "读回来时不认租户标签" k8s/mapping.go $K 's/Tenant: o.Metadata.Labels\[LabelTenant\],/Tenant: "",/'
try "租户不下推到选择器" k8s/service.go $K 's/sel += "," + LabelTenant + "=" + tenant.*/_ = sel/'
try "列表在内存里不再核对租户" k8s/service.go $K 's/!ok || sb.Tenant != tenant || !matches(sb, q)/!ok || !matches(sb, q)/'
try "列表不校验租户名就拼选择器" k8s/service.go $K '/func (s \*Service) List(/,/^}/ s/if !server.ValidTenant(tenant) {/if false \&\& !server.ValidTenant(tenant) {/'
try "创建不校验租户名" k8s/service.go $K '/func (s \*Service) Create(/,/^}/ s/if !server.ValidTenant(tenant) {/if false \&\& !server.ValidTenant(tenant) {/'

# ---- auth：密钥存储与认证 ----
A=./server/auth/
try "已吊销的密钥照样通过" auth/keys.go $A 's/if k.Disabled {/if false \&\& k.Disabled {/'
try "过期的边界差一（NotAfter 那一刻仍有效）" auth/keys.go $A 's/!s.now().Before(\*k.NotAfter)/s.now().After(*k.NotAfter)/'
try "过期时间被忽略" auth/keys.go $A 's/if k.NotAfter != nil \&\& /if false \&\& k.NotAfter != nil \&\& /'
try "密钥文件里的未知字段被忽略" auth/keys.go $A 's/dec.DisallowUnknownFields()/_ = dec/'
try "JSON 之后的多余内容被忽略" auth/keys.go $A 's/if _, err := dec.Token(); !errors.Is(err, io.EOF) {/if _, err := dec.Token(); false \&\& !errors.Is(err, io.EOF) {/'
try "空密钥文件被接受" auth/keys.go $A 's/if len(f.Keys) == 0 {/if false \&\& len(f.Keys) == 0 {/'
try "密钥个数上限差一" auth/keys.go $A 's/len(f.Keys) > MaxKeys/len(f.Keys) >= MaxKeys/'
try "密钥个数不设上限" auth/keys.go $A 's/if len(f.Keys) > MaxKeys {/if false \&\& len(f.Keys) > MaxKeys {/'
try "文件大小不设上限" auth/keys.go $A 's/if len(data) > MaxFileBytes {/if false \&\& len(data) > MaxFileBytes {/'
try "读取上限少读一个字节（恰好超限的文件放过去）" auth/keys.go $A 's/MaxFileBytes+1/MaxFileBytes/'
try "ID 长度上限差一" auth/keys.go $A 's/{0,62}/{0,63}/'
try "ID 不校验" auth/keys.go $A 's/if !ValidID(e.ID) {/if false \&\& !ValidID(e.ID) {/'
try "租户名不校验" auth/keys.go $A 's/if !server.ValidTenant(e.Tenant) {/if false \&\& !server.ValidTenant(e.Tenant) {/'
try "哈希允许大写" auth/keys.go $A 's/ || e.SHA256 != strings.ToLower(e.SHA256)//'
try "哈希长度不校验" auth/keys.go $A 's/ || len(h) != sha256.Size//'
try "重复的 ID 被接受" auth/keys.go $A 's/if ids\[e.ID\] {/if false \&\& ids[e.ID] {/'
try "同一把密钥属于两个租户" auth/keys.go $A 's/if hashes\[e.SHA256\] {/if false \&\& hashes[e.SHA256] {/'
try "重复的 API-Key 头被接受" auth/keys.go $A 's/^\t\tif len(vs) != 1 {/\t\tif false \&\& len(vs) != 1 {/'
try "重复的 Authorization 头被接受" auth/keys.go $A 's/case len(vs) != 1:/case false \&\& len(vs) != 1:/'
try "API-Key 头无效时回落到 Authorization" auth/keys.go $A 's/len(vs) > 0 {/len(vs) > 0 \&\& strings.HasPrefix(vs[0], KeyPrefix) {/'
try "Authorization 不看 scheme" auth/keys.go $A 's/if !found || !strings.EqualFold(scheme, "Bearer") {/if !found || false \&\& !strings.EqualFold(scheme, "Bearer") {/'
try "Bearer 区分大小写" auth/keys.go $A 's/!strings.EqualFold(scheme, "Bearer")/scheme != "Bearer"/'
try "空密钥不单独处理（原因进不了日志）" auth/keys.go $A 's/if s == "" {/if false \&\& s == "" {/'
try "过长的密钥拿去哈希" auth/keys.go $A 's/len(s) > maxKeyLen/len(s) > 100000/'
try "长度上限差一" auth/keys.go $A 's/len(s) > maxKeyLen/len(s) >= maxKeyLen/'
try "Bearer 令牌两边的空白不去掉" auth/keys.go $A 's/return check(strings.TrimSpace(tok))/return check(tok)/'
try "身份里 KeyID 和租户对调" auth/keys.go $A 's/server.Principal{KeyID: k.ID, Tenant: k.Tenant}/server.Principal{KeyID: k.Tenant, Tenant: k.ID}/'
try "401 变成 403" auth/keys.go $A 's/Status: http.StatusUnauthorized/Status: http.StatusForbidden/'
try "生成的密钥用标准 base64（有 + / 字符）" auth/keys.go $A 's/base64.RawURLEncoding/base64.RawStdEncoding/'
try "生成的密钥带 = 填充" auth/keys.go $A 's/base64.RawURLEncoding/base64.URLEncoding/'
try "密钥前缀改了" auth/keys.go $A 's/KeyPrefix *= "osk_"/KeyPrefix = "sk_"/'
try "Generate 返回的哈希不是密钥的哈希" auth/keys.go $A 's/return secret, Hash(secret), nil/return secret, Hash(secret[4:]), nil/'
survives "找到就提前退出（时序侧信道）" auth/keys.go $A 's/match = i$/match = i; break/'
survives "只比较哈希的前 8 个字节" auth/keys.go $A 's/subtle.ConstantTimeCompare(sum\[:\], s.keys\[i\].hash)/subtle.ConstantTimeCompare(sum[:8], s.keys[i].hash[:8])/'

# ---- quota ----
Q=./server/quota/
try "预检差一（等于上限还放行）" quota/quota.go $Q 's/if total >= max {/if total > max {/'
try "没有预检" quota/quota.go $Q 's/if total >= max {/if false \&\& total >= max {/'
try "核对差一（最后一个名额拒绝）" quota/quota.go $Q 's/if rank > max {/if rank >= max {/'
try "没有核对" quota/quota.go $Q 's/if rank > max {/if false \&\& rank > max {/'
try "Failed 的不占名额" quota/quota.go $Q 's/, string(server.StateFailed),/,/'
try "Stopping 的也占名额" quota/quota.go $Q 's/string(server.StatePaused), /string(server.StatePaused), string(server.StateStopping), /'
try "Pending 的不占名额" quota/quota.go $Q 's/string(server.StatePending), //'
try "负的上限当作不限" quota/quota.go $Q 's/if max == 0 {/if max <= 0 {/'
try "负的上限走了预检的路径（消息变成负数）" quota/quota.go $Q 's/if max < 0 {/if max < -1 {/'
try "核对只看第一页" quota/quota.go $Q 's/for page := 1; ; page++ {/for page := 1; ; {/'
try "名次超过上限时返回 0" quota/quota.go $Q 's/return seen + 1, nil/return 0, nil/'
try "输掉竞争的不删自己" quota/quota.go $Q 's/s.undo(ctx, tenant, sb.ID, "lost the race for the last slot")/_ = sb/'
try "核对失败的不删自己" quota/quota.go $Q 's/s.undo(ctx, tenant, sb.ID, "verify failed: "+err.Error())/_ = sb/'
try "清理用请求的 context（客户端断开就清理不了）" quota/quota.go $Q 's/context.WithoutCancel(ctx)/ctx/'
try "核对失败是 500 不是 503" quota/quota.go $Q 's/Status: http.StatusServiceUnavailable/Status: http.StatusInternalServerError/'
try "删不掉超限沙箱时不留记录" quota/quota.go $Q 's/s.log.Error(/s.log.Debug(/'
try "核对失败的 503 没有 Retry-After" quota/quota.go $Q 's/Message: "could not verify the quota, try again", RetryAfter: 1/Message: "could not verify the quota, try again"/'
try "预检数不出来也照样创建" quota/quota.go $Q 's/return nil, err \/\/ 数不出来就不创建.*/_ = err/'
try "超限是 403 不是 429" quota/quota.go $Q 's/Status: http.StatusTooManyRequests/Status: http.StatusForbidden/'

# ---- audit sink ----
U=./server/audit/
try "审计里没有租户" audit/audit.go $U 's/slog.String("tenant", e.Tenant),//'
try "审计里没有密钥 ID" audit/audit.go $U 's/slog.String("key_id", e.KeyID),//'
try "审计多出一个字段" audit/audit.go $U 's/slog.String("route", e.Route),/slog.String("route", e.Route), slog.String("path", "x"),/'
try "认证失败不升到 Warn" audit/audit.go $U 's/level = slog.LevelWarn/level = slog.LevelInfo/'
try "Warn 的判据写成 403" audit/audit.go $U 's/e.Status == http.StatusUnauthorized/e.Status == http.StatusForbidden/'
try "审计里 authenticated 恒为 true" audit/audit.go $U 's/slog.Bool("authenticated", e.Authenticated)/slog.Bool("authenticated", true)/'

exit $rc
```

运行：

```bash
bash demo/mutate-auth.sh 2>&1 | grep -v '^    '
```

你应该看到（节选，时间/数字会略有出入）：

```
✓ 变异被抓住: 认证被跳过
✓ 变异被抓住: 免认证的路径放宽成 /health 前缀
✓ 变异被抓住: 免认证不看方法
✓ 变异被抓住: 认证通过了但租户没放进 context
✓ 变异被抓住: 审计里 Authenticated 恒为 false
✓ 变异被抓住: 审计里没有身份
✓ 变异被抓住: 401 没有 WWW-Authenticate
✓ 变异被抓住: 审计里没有错误码
✓ 变异被抓住: 创建的沙箱 ID 不进审计
✓ 变异被抓住: 健康检查也审计
✓ 变异被抓住: 审计采信 X-Forwarded-For
✓ 变异被抓住: 审计的对端地址带着端口
✓ 变异被抓住: 审计里的沙箱 ID 不截断
✓ 变异被抓住: 审计 sink 的 panic 不拦
✓ 变异被抓住: 审计时间用零值
✓ 变异被抓住: 审计状态码恒为 200
✓ 变异被抓住: 审计请求 ID 为空
✓ 变异被抓住: 审计路由记原始路径
✓ 变异被抓住: Memory.Get 不看租户
✓ 变异被抓住: Memory.Delete 不看租户
✓ 变异被抓住: Memory.PatchMetadata 不看租户
✓ 变异被抓住: Memory.Renew 不看租户
✓ 变异被抓住: Memory.List 不按租户过滤
✓ 变异被抓住: Memory.Create 不记录租户
✓ 变异被抓住: owned 只检查存在
✓ 变异被抓住: owned 比较写反
✓ 变异被抓住: k8s.get 不看租户
✓ 变异被抓住: 创建时不打租户标签
✓ 变异被抓住: 读回来时不认租户标签
✓ 变异被抓住: 租户不下推到选择器
✓ 变异被抓住: 列表在内存里不再核对租户
✓ 变异被抓住: 列表不校验租户名就拼选择器
✓ 变异被抓住: 创建不校验租户名
✓ 变异被抓住: 已吊销的密钥照样通过
✓ 变异被抓住: 过期的边界差一（NotAfter 那一刻仍有效）
✓ 变异被抓住: 过期时间被忽略
✓ 变异被抓住: 密钥文件里的未知字段被忽略
✓ 变异被抓住: JSON 之后的多余内容被忽略
✓ 变异被抓住: 空密钥文件被接受
✓ 变异被抓住: 密钥个数上限差一
✓ 变异被抓住: 密钥个数不设上限
✓ 变异被抓住: 文件大小不设上限
✓ 变异被抓住: 读取上限少读一个字节（恰好超限的文件放过去）
✓ 变异被抓住: ID 长度上限差一
✓ 变异被抓住: ID 不校验
✓ 变异被抓住: 租户名不校验
✓ 变异被抓住: 哈希允许大写
✓ 变异被抓住: 哈希长度不校验
✓ 变异被抓住: 重复的 ID 被接受
✓ 变异被抓住: 同一把密钥属于两个租户
✓ 变异被抓住: 重复的 API-Key 头被接受
✓ 变异被抓住: 重复的 Authorization 头被接受
✓ 变异被抓住: API-Key 头无效时回落到 Authorization
✓ 变异被抓住: Authorization 不看 scheme
✓ 变异被抓住: Bearer 区分大小写
✓ 变异被抓住: 空密钥不单独处理（原因进不了日志）
✓ 变异被抓住: 过长的密钥拿去哈希
✓ 变异被抓住: 长度上限差一
✓ 变异被抓住: Bearer 令牌两边的空白不去掉
✓ 变异被抓住: 身份里 KeyID 和租户对调
✓ 变异被抓住: 401 变成 403
✓ 变异被抓住: 生成的密钥用标准 base64（有 + / 字符）
✓ 变异被抓住: 生成的密钥带 = 填充
✓ 变异被抓住: 密钥前缀改了
✓ 变异被抓住: Generate 返回的哈希不是密钥的哈希
○ 变异存活（预期的，见课文）: 找到就提前退出（时序侧信道）
○ 变异存活（预期的，见课文）: 只比较哈希的前 8 个字节
✓ 变异被抓住: 预检差一（等于上限还放行）
✓ 变异被抓住: 没有预检
✓ 变异被抓住: 核对差一（最后一个名额拒绝）
✓ 变异被抓住: 没有核对
✓ 变异被抓住: Failed 的不占名额
✓ 变异被抓住: Stopping 的也占名额
✓ 变异被抓住: Pending 的不占名额
✓ 变异被抓住: 负的上限当作不限
✓ 变异被抓住: 负的上限走了预检的路径（消息变成负数）
✓ 变异被抓住: 核对只看第一页
✓ 变异被抓住: 名次超过上限时返回 0
✓ 变异被抓住: 输掉竞争的不删自己
✓ 变异被抓住: 核对失败的不删自己
✓ 变异被抓住: 清理用请求的 context（客户端断开就清理不了）
✓ 变异被抓住: 核对失败是 500 不是 503
✓ 变异被抓住: 删不掉超限沙箱时不留记录
✓ 变异被抓住: 核对失败的 503 没有 Retry-After
✓ 变异被抓住: 预检数不出来也照样创建
✓ 变异被抓住: 超限是 403 不是 429
✓ 变异被抓住: 审计里没有租户
✓ 变异被抓住: 审计里没有密钥 ID
✓ 变异被抓住: 审计多出一个字段
✓ 变异被抓住: 认证失败不升到 Warn
✓ 变异被抓住: Warn 的判据写成 403
✓ 变异被抓住: 审计里 authenticated 恒为 true
```

运行：

```bash
go build ./... && go vet ./server/... ./cmd/... ./internal/... && go test -race -count=1 ./server/... ./ingress/... ./kube/batchsandbox/... 2>&1 | tail -10
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/server	1.351s
ok  	example.com/miniosb/server/audit	1.014s
ok  	example.com/miniosb/server/auth	1.154s
ok  	example.com/miniosb/server/k8s	4.937s
ok  	example.com/miniosb/server/quota	1.029s
?   	example.com/miniosb/server/servertest	[no test files]
ok  	example.com/miniosb/ingress	7.524s
ok  	example.com/miniosb/ingress/ws	1.591s
ok  	example.com/miniosb/kube/batchsandbox	14.293s
```

## 这一课留下的缺口

1. **数据面没有租户检查。** 这一课保护的是**控制面**（生命周期 API）。ingress 收到“沙箱 ID + 端口”就转发——知道 ID 和端口的人不用密钥就能访问沙箱里的服务。ID 是 128 位随机数，不可猜，但它出现在日志、URL、浏览器历史里。把数据面也管起来是下一课（O.30）：由服务端签发**带签名、带过期的路由**，ingress 只放行验过签的请求。
2. **认证失败没有限速。** 攻击者可以不停地试密钥。256 位随机数撞不出来，但每次失败仍然消耗一次哈希和一行日志；限速要按来源 IP，而来源 IP 又取决于前面有没有可信的反向代理——这是部署的事，不是这一层能替你决定的。同理：**审计里的 `Remote` 只取连接对端**，在反向代理后面它是代理的地址，要拿到真实客户端需要一个可配置的“可信代理”列表。
3. **没有按租户的请求限速。** 配额限制的是“存量”，不是“速率”：一个租户可以在上限之内不停地创建、删除。
4. **租户是逻辑隔离。** 靠标签和服务端检查。有 `kubectl` 权限的人可以改标签、直接读 `BatchSandbox`（里面有 env 明文，见 O.28 的缺口）。真正的硬隔离靠命名空间 + RBAC + NetworkPolicy。
5. **配额的“短暂超限”窗口。** 竞争的那一瞬间，被淘汰的沙箱已经存在（也许已经有 Pod 被调度了）才被删除。如果创建本身很贵（拉大镜像），应该在 apiserver 侧用 `ResourceQuota` 做硬限制，这里的软配额是第一道、友好的一道。
6. **密钥只能重启生效。** `Load` 一次、不监视文件。轮换 = 发新密钥、加条目、重启（或者以后加一个 SIGHUP 重载：Store 创建后只读，换一个新的就行）。
7. **没有密钥的使用审计查询。** 审计只是日志行，“某把密钥最近做了什么”需要你自己去搜日志。

下一课（O.30）：代理——把请求转发给沙箱里的 execd 和 egress，并且**签发**带签名的访问路由，让数据面也有身份。

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 对不存在的路径返回 404、对有路径无密钥返回 401 | 401/404 的差别是接口探测器；认证排在路由之前，一律 401 |
| 别人的沙箱返回 403 | 告诉攻击者这个 ID 存在；返回与不存在字节相同的 404 |
| “空租户 = 不过滤” | 任何一条忘了设租户的代码路径就会看到所有人的沙箱；空串只拥有没有主人的沙箱（失败关闭） |
| 配额在创建之后才检查 | 超限租户狂发 create 会让集群每秒建一堆 Pod 再删；预检要在创建之前 |
| 审计记录请求内容或密钥 | 日志泄漏凭据；只记密钥的 ID、路由、沙箱 ID 和结果 |

## 思考题

1. （原理）为什么 API 密钥只存哈希？
2. （变形）租户隔离靠什么实现？为什么说是“逻辑隔离”？
3. （场景）怎么证明“别人的沙箱”和“不存在的沙箱”响应相同？

## 艾宾浩斯复习区

**次日**：不看代码，说出四类攻击者及对应的四个机制。
**第 4 天**：手写认证中间件：常量时间比较密钥哈希，失败统一响应，并让 `/health` 精确免认证。

- 答案要点（先自己做，再看答案）
    1. 密钥文件或日志泄漏时攻击者拿到的是哈希，无法直接使用；密钥本身是高熵随机串，SHA-256 足够，不需要慢哈希。
    2. 靠对象上的标签和服务端检查，而不是 RBAC；能直接 `kubectl` 的人可以绕过，所以它只防住通过 API 的调用方。
    3. 契约测试对两种情况比较完整响应（状态码、头、正文的字节），并包含耗时之外的所有可观测差异。

> ⚠️
>
> **需核对**：时序差异（密钥是否存在）只按常量时间比较做了基础处理，未做更强的侧信道分析；API 密钥轮换需重启。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.28 Server：接入 Kubernetes](O.28-Server%EF%BC%9A%E6%8E%A5%E5%85%A5-Kubernetes.md)　｜　下一篇：[O.30 Server：数据面的访问控制——令牌、签名链接与服务端代理](O.30-Server%EF%BC%9A%E6%95%B0%E6%8D%AE%E9%9D%A2%E7%9A%84%E8%AE%BF%E9%97%AE%E6%8E%A7%E5%88%B6%E2%80%94%E2%80%94%E4%BB%A4%E7%89%8C%E3%80%81%E7%AD%BE%E5%90%8D%E9%93%BE%E6%8E%A5%E4%B8%8E%E6%9C%8D%E5%8A%A1%E7%AB%AF%E4%BB%A3%E7%90%86.md)
