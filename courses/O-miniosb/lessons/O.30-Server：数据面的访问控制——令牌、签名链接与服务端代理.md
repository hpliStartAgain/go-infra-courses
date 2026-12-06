# O.30 Server：数据面的访问控制——令牌、签名链接与服务端代理

> 必修 ｜ 建议 240 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 240 分钟｜前置：O.23、O.29｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

让**数据面也有身份**，服务端怎么生成令牌、怎么只交给属主：三种访问方式——**令牌头**（SDK/服务端）、**签名链接**（浏览器/iframe，限时，链接里没有长期秘密）、**服务端代理**（只带 API 密钥，令牌由服务端代出示）。威胁：拿到沙箱 ID 的人、同机的另一个租户、沙箱里的程序（API 密钥不能转进去）、拿到链接的人（签名绑定沙箱+端口，MAC 只有 32 位所以过期时间要短）。刻意决定：令牌由服务端生成；操作员可强制 `RequireSecureAccess`；没有签名密钥就明确 501，绝不悄悄返回未签名地址。

## 为什么要有这一课（和你的工作的联系）

“把一个长期凭据安全地交给属主，同时给第三方限时、限范围的临时凭据”是 OAuth/预签名 URL 的共同形状。S3 预签名 URL、Cloud Storage 签名 URL 的设计取舍你会在这里看到缩小版。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `30-o30`。
O.29 把**控制面**（生命周期 API）管住了：谁在调用、能碰哪些沙箱、能用多少。但沙箱里跑的服务——你让它监听 8080 的那个 HTTP 服务——走的是另一条路：**数据面**。ingress 收到“沙箱 ID + 端口”就转发，它不认识租户，也不认识 API 密钥。沙箱 ID 是 128 位随机数，不可猜，但它会出现在日志、URL、浏览器历史里；一旦泄漏，任何人都能直接访问别人沙箱里的服务。

这一课让数据面也有身份。三种访问方式，从最直接到最间接：

| 方式 | 调用方怎么做 | 凭据在哪里 | 适合谁 |
| --- | --- | --- | --- |
| 令牌头 | 先问 API 要访问地址，拿到地址 + `OpenSandbox-Secure-Access: <令牌>` 头，直接访问 ingress | 令牌（长期）在调用方手里 | 能设置请求头的 SDK、服务端程序 |
| 签名链接 | 问 API 要一个**带过期时间**的地址，路径里含 HMAC 签名，点开就能用 | 链接本身（限时），里面**没有**长期秘密 | 浏览器、`<iframe>`、发给别人的预览链接 |
| 服务端代理 | 不碰 ingress，请求发给 API 服务器自己 `/sandboxes/{id}/proxy/{port}/...` | 只有 API 密钥；令牌由服务端代出示 | 调用方不方便（或不应该）知道 ingress 地址和令牌 |

## 先说威胁

1. **拿到沙箱 ID 的人**（日志、截图、分享的链接）——所以：开了访问控制的沙箱，没有令牌或有效签名就是 401。ingress 这一侧在 O.23 已经做完；这一课是**服务端怎么生成令牌、怎么把它只交给属主**。
2. **同一台服务器上的另一个租户**——他不可能知道你沙箱的令牌，但他可以*问 API 要*。所以：端点接口先过租户检查，别人的沙箱是 404，响应里没有令牌。
3. **沙箱里的程序**（可能是用户写的、可能是别人写的）——ingress 转发之前把令牌头删掉了（O.23）。服务端代理这条路径上，**API 密钥**同样不能转进去：它是租户的全部权限。
4. **拿到链接的人**——签名链接有过期时间，而且签名**绑定了沙箱和端口**，换一个端口就失效。MAC 只有 32 位（链接要短），所以过期时间要短：服务端设了上限。

几个刻意的决定，先说在前面：

- **令牌是服务端生成的，不是调用方给的。** `osat_` + 32 字节随机数的 base64url。调用方只能说“要不要”（`secureAccess`），不能说“是什么”。
- **操作员可以强制。** 多租户部署应该对每个沙箱都要求访问控制：`Limits.RequireSecureAccess` 打开后，省略 `secureAccess` 等于 `true`，显式写 `false` 是 400。
- **没有签名密钥，就明确说“不支持”（501）。** 绝不悄悄返回一个没签名的地址——调用方要的是受保护的地址，拿到不受保护的会以为自己安全。
- **令牌只出现在三个地方：** 沙箱对象里（ingress 从那里读）、端点响应的头里（只有属主问得到）、服务端代理注入的请求头里。JSON 响应、访问日志、审计、错误信息里都没有——测试把每条路径都扫一遍。

## 第 1 步：`secureAccess` 开关，和令牌的生成与保存

先是数据模型：

- `CreateRequest.SecureAccess *bool`——指针，因为“没写”和“写了 false”是两件事（操作员强制模式下前者变 true，后者被拒绝）。
- `Sandbox.SecureAccessToken`，`json:"-"`：**类型上就不能被序列化**，和 O.29 的 `Tenant` 同一个手法。API 返回的是 `Sandbox.SecureAccess`（布尔，生效的设置）；它只由 `wire()` 填，内部不存。
- `Limits.RequireSecureAccess`，在 `ValidateCreate` 里处理。

`token.go` 定义令牌的格式和这一课用到的两个头名。头名必须写成 `http.CanonicalHeaderKey` 之后的形式（`Header.Set` 会规范化，不一致会让 `Header.Del` 删不掉东西），也必须和 ingress 的、auth 包的常量一致——**两边各写一份字符串迟早漂移**，所以后面有测试把它们对照起来。

保存令牌的地方有两处，必须是同一个：Memory 实现放在记录里；Kubernetes 实现放在 BatchSandbox 的注解 `opensandbox.io/secure-access-token`——**这正是 ingress 的 `BatchSandboxProvider` 读的那个注解**。漂移的后果是静默的：ingress 读不到令牌，就当这个沙箱不要求访问控制，对所有人敞开。

**新建 `server/token.go`**

```go
package server

import (
	"crypto/rand"
	"encoding/base64"
	"time"
)

// 数据面（访问沙箱里的服务）的凭据。控制面用 API 密钥（O.29）；数据面有三种方式，从最直接到最间接：
//
//  1. 令牌头：直接访问 ingress，带 OpenSandbox-Secure-Access: <令牌>。给能设置请求头的 SDK 和服务端用。
//  2. 签名路由：服务端把"沙箱 + 端口 + 过期时间"签进 URL，浏览器点一下就能用，里面没有长期秘密。
//  3. 服务端代理：根本不碰 ingress，请求发给 API 服务器，由它认证、检查租户、再转进去。
const (
	// HeaderSecureAccess 是令牌头。必须和 ingress.HeaderSecureAccess 是同一个字符串（测试里对照）。
	HeaderSecureAccess = "Opensandbox-Secure-Access"
	// HeaderAPIKey 是 API 密钥头（O.29 的 auth 包用它认证；服务端代理转发之前要把它删掉）。
	HeaderAPIKey = "Open-Sandbox-Api-Key"
)

// RouteSigner 签发签名路由。*ingress.Verifier 实现了它——server 包不 import ingress，
// 数据面的签名格式是 ingress 的事，服务端只需要"给我一个签好名的主机标签 / 路径"。
type RouteSigner interface {
	SignedHost(keyID, id string, port int, expires time.Time) (string, error)
	SignedPath(keyID, id string, port int, expires time.Time) (string, error)
}

// NewAccessToken 生成一个沙箱的访问令牌：osat_ + 32 字节随机数的 base64url（43 个字符）。
// 它是沙箱的长期凭据，只出现在三个地方：沙箱对象里（ingress 从那里读）、endpoint 响应的头里（只有属主问得到）、
// 服务端代理注入的请求头里。JSON 响应、访问日志、审计、错误信息里都没有。
func NewAccessToken() string {
	var b [32]byte
	if _, err := rand.Read(b[:]); err != nil {
		panic("server: crypto/rand failed: " + err.Error()) // 没有随机数就没有安全可言：宁可崩，不要发一个可预测的令牌
	}
	return "osat_" + base64.RawURLEncoding.EncodeToString(b[:])
}
```

**修改 `server/types.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	Extensions     map[string]string `json:"extensions,omitempty"`
}
```

新：

```go
	Extensions     map[string]string `json:"extensions,omitempty"`
	// SecureAccess 要求访问这个沙箱必须带凭据（令牌头或签名路由）。省略 = 不要求，除非操作员用
	// Limits.RequireSecureAccess 强制所有沙箱都要求。令牌由服务端生成，调用方不能指定。
	SecureAccess *bool `json:"secureAccess,omitempty"`
}
```

旧：

```go
	Tenant string `json:"-"`
}
```

新：

```go
	Tenant string `json:"-"`
	// SecureAccessToken 是沙箱的访问令牌（空 = 沙箱不要求访问控制）。json:"-"：它不在任何 JSON 里。
	SecureAccessToken string `json:"-"`
	// SecureAccess 是给客户端看的开关，只由 wire() 根据令牌填。Service 实现只管令牌，不管它——
	// 同一件事记两份，迟早不一致。
	SecureAccess bool `json:"secureAccess,omitempty"`
}
```

旧：

```go
	Entrypoint []string          `json:"entrypoint"`
}
```

新：

```go
	Entrypoint []string          `json:"entrypoint"`
	// SecureAccess 是**生效的**设置：调用方没写、但操作员强制开启时，这里是 true。
	SecureAccess bool `json:"secureAccess,omitempty"`
}
```

**修改 `server/validate.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	MaxTimeoutSeconds int
}
```

新：

```go
	MaxTimeoutSeconds int
	// RequireSecureAccess 为 true 时，每个沙箱都要求访问控制：省略 secureAccess 等于 true，显式写 false 是 400。
	// 多租户部署应该打开它——数据面（ingress）不认识租户，唯一的隔离就是“不知道令牌 / 签名就进不去”。
	RequireSecureAccess bool
}
```

旧：

```go
	if err := validateTimeout(req.Timeout, lim); err != nil {
		return err
	}
	if err := validateEnv(req.Env); err != nil {
```

新：

```go
	if err := validateTimeout(req.Timeout, lim); err != nil {
		return err
	}
	if lim.RequireSecureAccess {
		if req.SecureAccess != nil && !*req.SecureAccess {
			return BadRequest(CodeInvalidParameter, "secureAccess cannot be false: this server requires access control on every sandbox")
		}
		on := true
		req.SecureAccess = &on
	}
	if err := validateEnv(req.Env); err != nil {
```

**修改 `server/memory.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
type Memory struct {
	mu    sync.Mutex
	now   func() time.Time
	newID func() string
	items map[string]*record
	seq   uint64
}
```

新：

```go
type Memory struct {
	mu       sync.Mutex
	now      func() time.Time
	newID    func() string
	newToken func() string
	items    map[string]*record
	seq      uint64
}
```

旧：

```go
type MemoryOptions struct {
	Now   func() time.Time // 默认 time.Now
	NewID func() string    // 默认随机 UUID v4
}
```

新：

```go
type MemoryOptions struct {
	Now      func() time.Time // 默认 time.Now
	NewID    func() string    // 默认随机 UUID v4
	NewToken func() string    // 默认 NewAccessToken
}
```

旧：

```go
func NewMemory(opt MemoryOptions) *Memory {
	m := &Memory{now: opt.Now, newID: opt.NewID, items: map[string]*record{}}
	if m.now == nil {
```

新：

```go
func NewMemory(opt MemoryOptions) *Memory {
	m := &Memory{now: opt.Now, newID: opt.NewID, newToken: opt.NewToken, items: map[string]*record{}}
	if m.now == nil {
```

旧：

```go
		m.newID = newUUID
	}
```

新：

```go
		m.newID = newUUID
	}
	if m.newToken == nil {
		m.newToken = NewAccessToken
	}
```

旧：

```go
		sb.Entrypoint = append([]string(nil), DefaultEntrypoint...)
	}
```

新：

```go
		sb.Entrypoint = append([]string(nil), DefaultEntrypoint...)
	}
	if req.SecureAccess != nil && *req.SecureAccess {
		sb.SecureAccessToken = m.newToken()
	}
```

**修改 `server/handler.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	out := *sb
	if sb.Image != nil {
```

新：

```go
	out := *sb
	out.SecureAccess = sb.SecureAccessToken != ""
	if sb.Image != nil {
```

旧：

```go
		Platform: sb.Platform, ExpiresAt: sb.ExpiresAt, CreatedAt: sb.CreatedAt, Entrypoint: sb.Entrypoint,
	})
```

新：

```go
		Platform: sb.Platform, ExpiresAt: sb.ExpiresAt, CreatedAt: sb.CreatedAt, Entrypoint: sb.Entrypoint,
		SecureAccess: sb.SecureAccessToken != "",
	})
```

**修改 `server/k8s/mapping.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	AnnExtensions = "opensandbox.io/extensions" // JSON：对象
	// AnnRenewExtend 是 O.26 里 ingress 读的那个注解。这里的字符串必须和 ingress.AnnotationRenewExtend 完全一致——测试里对照。
```

新：

```go
	AnnExtensions = "opensandbox.io/extensions" // JSON：对象
	// AnnSecureToken 是沙箱的访问令牌，ingress 从这里读（和 ingress.AnnotationAccessToken 是同一个字符串——测试里对照）。
	// 它是明文：见 O.30 的缺口——任何能读 BatchSandbox 的人都读得到它。
	AnnSecureToken = "opensandbox.io/secure-access-token"
	// AnnRenewExtend 是 O.26 里 ingress 读的那个注解。这里的字符串必须和 ingress.AnnotationRenewExtend 完全一致——测试里对照。
```

旧：

```go
	ann := o.Metadata.Annotations
	var img server.ImageSpec
```

新：

```go
	ann := o.Metadata.Annotations
	sb.SecureAccessToken = ann[AnnSecureToken]
	var img server.ImageSpec
```

**修改 `server/k8s/service.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	NewID     func() string    // 默认随机 UUID v4
	// RequestTimeout 是一次 API 调用（包括重试）的总时限，默认 10 秒。
```

新：

```go
	NewID     func() string    // 默认随机 UUID v4
	NewToken  func() string    // 访问令牌的生成器，默认 server.NewAccessToken
	// RequestTimeout 是一次 API 调用（包括重试）的总时限，默认 10 秒。
```

旧：

```go
		opt.NewID = server.NewUUID
	}
```

新：

```go
		opt.NewID = server.NewUUID
	}
	if opt.NewToken == nil {
		opt.NewToken = server.NewAccessToken
	}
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
	if req.SecureAccess != nil && *req.SecureAccess {
		obj.Metadata.Annotations[AnnSecureToken] = s.opt.NewToken()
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

和 O.28/O.29 一样，行为用一份**跨实现的契约**固定下来：`servertest.RunSecureAccessContract`。它检查：只有 `secureAccess=true` 的沙箱有令牌；每个沙箱的令牌互不相同；令牌在 Get、List、Settle、PatchMetadata、Renew 之后**始终不变**（续期把令牌换掉，会让持有旧令牌的客户端莫名其妙失效）；令牌跟着属主走（租户 B 看不到租户 A 的沙箱，更看不到它的令牌）。Memory 和 Kubernetes 两个实现各接一行测试。

**新建 `server/servertest/secure_contract.go`**

```go
package servertest

import (
	"context"
	"regexp"
	"testing"
	"time"

	"example.com/miniosb/server"
)

var tokenRE = regexp.MustCompile(`^osat_[A-Za-z0-9_-]{43}$`)

// RunSecureAccessContract 是访问令牌的契约：任何 Service 实现都要做到——
//   - 要求访问控制（secureAccess=true）的沙箱有令牌，不要求的没有；
//   - 令牌是 256 位随机数，每个沙箱不同；
//   - 令牌在沙箱的一生里不变：Get、List、改 metadata、续期、状态迁移之后读到的都是创建时那一个；
//   - 令牌属于沙箱的属主：别的租户读不到沙箱，自然读不到它的令牌。
func RunSecureAccessContract(t *testing.T, mk func(t *testing.T, clk *FakeClock) (server.Service, Driver)) {
	t.Helper()
	run := func(name string, f func(t *testing.T, e *env)) {
		t.Run(name, func(t *testing.T) {
			clk := NewClock()
			svc, drv := mk(t, clk)
			f(t, &env{svc: svc, drv: drv, clock: clk, ctx: context.Background()})
		})
	}
	secure := func(on bool) func(*server.CreateRequest) {
		return func(r *server.CreateRequest) { r.SecureAccess = &on }
	}

	run("只有要求访问控制的沙箱有令牌", func(t *testing.T, e *env) {
		plain := e.create(t)
		off := e.create(t, secure(false))
		on := e.create(t, secure(true))
		if plain.SecureAccessToken != "" || off.SecureAccessToken != "" {
			t.Fatalf("没要求访问控制的沙箱不该有令牌: %q %q", plain.SecureAccessToken, off.SecureAccessToken)
		}
		if !tokenRE.MatchString(on.SecureAccessToken) {
			t.Fatalf("令牌格式: %q", on.SecureAccessToken)
		}
	})

	run("令牌每个沙箱不同", func(t *testing.T, e *env) {
		seen := map[string]bool{}
		for i := 0; i < 50; i++ {
			tok := e.create(t, secure(true)).SecureAccessToken
			if seen[tok] {
				t.Fatalf("重复的令牌 %s", tok)
			}
			seen[tok] = true
		}
	})

	run("令牌一生不变", func(t *testing.T, e *env) {
		sb := e.create(t, secure(true))
		want := sb.SecureAccessToken
		check := func(when string) {
			t.Helper()
			if got := e.get(t, sb.ID).SecureAccessToken; got != want {
				t.Fatalf("%s之后令牌变了: %q → %q", when, want, got)
			}
			items, _, err := e.svc.List(e.ctx, server.ListQuery{Page: 1, PageSize: 10})
			if err != nil || len(items) != 1 || items[0].SecureAccessToken != want {
				t.Fatalf("%s之后列表里的令牌不对: %v %+v", when, err, items)
			}
		}
		check("创建")
		if err := e.drv.Settle(sb.ID); err != nil {
			t.Fatal(err)
		}
		check("就绪")
		v := "x"
		if _, err := e.svc.PatchMetadata(e.ctx, sb.ID, map[string]*string{"k": &v}); err != nil {
			t.Fatal(err)
		}
		check("改 metadata")
		if _, err := e.svc.Renew(e.ctx, sb.ID, e.clock.Now().Add(2*time.Hour)); err != nil {
			t.Fatal(err)
		}
		check("续期")
	})

	run("令牌跟着属主走", func(t *testing.T, e *env) {
		a := server.WithTenant(context.Background(), "alpha")
		b := server.WithTenant(context.Background(), "beta")
		r := ValidRequest()
		on := true
		r.SecureAccess = &on
		sb, err := e.svc.Create(a, r)
		if err != nil || sb.SecureAccessToken == "" {
			t.Fatal(sb, err)
		}
		if _, err := e.svc.Get(b, sb.ID); err == nil {
			t.Fatal("别的租户读到了沙箱，也就读到了令牌")
		}
		items, _, _ := e.svc.List(b, server.ListQuery{Page: 1, PageSize: 10})
		if len(items) != 0 {
			t.Fatal("别的租户的列表里有沙箱")
		}
	})
}
```

**修改 `server/memory_contract_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	servertest.RunTenantContract(t, func(t *testing.T, clk *servertest.FakeClock) (server.Service, servertest.Driver) {
		m := server.NewMemory(server.MemoryOptions{Now: clk.Now})
		return m, memDriver{m}
	})
}
```

新：

```go
	servertest.RunTenantContract(t, func(t *testing.T, clk *servertest.FakeClock) (server.Service, servertest.Driver) {
		m := server.NewMemory(server.MemoryOptions{Now: clk.Now})
		return m, memDriver{m}
	})
}

func TestMemoryHonoursTheSecureAccessContract(t *testing.T) {
	servertest.RunSecureAccessContract(t, func(t *testing.T, clk *servertest.FakeClock) (server.Service, servertest.Driver) {
		m := server.NewMemory(server.MemoryOptions{Now: clk.Now})
		return m, memDriver{m}
	})
}
```

**修改 `server/k8s/contract_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	servertest.RunTenantContract(t, func(t *testing.T, clk *servertest.FakeClock) (server.Service, servertest.Driver) {
		w := newWorld(t, clk)
		return w.svc, w
	})
}
```

新：

```go
	servertest.RunTenantContract(t, func(t *testing.T, clk *servertest.FakeClock) (server.Service, servertest.Driver) {
		w := newWorld(t, clk)
		return w.svc, w
	})
}

func TestKubernetesServiceHonoursTheSecureAccessContract(t *testing.T) {
	servertest.RunSecureAccessContract(t, func(t *testing.T, clk *servertest.FakeClock) (server.Service, servertest.Driver) {
		w := newWorld(t, clk)
		return w.svc, w
	})
}
```

运行：

```bash
gofmt -l server/; go vet ./server/... && go test -race -count=1 -run 'SecureAccess' -v ./server/ ./server/k8s/ 2>&1 | grep -E '^(---|ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestMemoryHonoursTheSecureAccessContract (0.00s)
PASS
ok  	example.com/miniosb/server	1.017s
--- PASS: TestKubernetesServiceHonoursTheSecureAccessContract (0.11s)
PASS
ok  	example.com/miniosb/server/k8s	1.125s
```

## 第 2 步：端点接口——令牌头，和签名链接

`GET /sandboxes/{id}/endpoints/{port}` 原来只返回一个地址。现在它按沙箱的设置决定返回什么：

- **普通**：地址（+ header 模式下的路由头）。沙箱要求访问控制时，**再加上令牌头**。属主才问得到——`svc.Get` 先过租户检查，别人是 404。
- **`?expires=<Unix 秒>`**：签名链接。`signedEndpoint` 做五件事：沙箱必须有令牌（没开访问控制的沙箱，ingress 根本不看签名，签出来的链接和裸地址一样“管用”，调用方却以为自己拿到了受保护的链接——所以是 400）；`expires` 必须是十进制整数；必须在未来；至多 `MaxSignedTTL`（默认 1 小时）之后；然后让 `Signer` 按路由模式签：header 模式是路由头里的主机标签，wildcard 是域名的第一段，uri 是路径前缀。
- **`?use_server_proxy=true`**：下一步的服务端代理地址。

`Signer` 是个两方法的接口（`SignedHost` / `SignedPath`），`*ingress.Verifier` 恰好满足它——**server 包不 import ingress**，签名格式是 ingress 的事。测试里用的是真的 `ingress.Verifier`：签出来的地址由 `ingress.ParseHostRoute` / `ParseURIRoute` 解析、再由同一个验签器验证，而且换一个端口签名就对不上。

几个细节值得停一下：

- **边界用整数比较，不转 `time.Time`。** `expires=9223372036854775807`（int64 最大值）是个合法的十进制整数；`time.Unix(exp, 0)` 之类的转换在这种值上会回绕成过去的时间。`exp-now > TTL秒` 是纯整数运算，不会。测试里钉死了 `now`（400）、`now+1`（200）、`now+TTL`（200）、`now+TTL+1`（400）、int64 最大值（400）、比 int64 还大（400）。
- **`expires` 的写法只有一种。** 重复的参数（`expires=1&expires=2`——中间层各看各的）、前导零、`+` 号（`strconv.ParseInt` 认 `+123`，同一个时刻有了两种写法）都是 400。
- **没有 Signer 就是 501，不是未签名。**
- **Signer 的错误是通用的 500。** 它可能带着密钥文件路径或密钥 ID，只进日志。
- **`Principal` 多了一个字段 `Credential`**——承载 API 密钥的请求头的名字，由认证器填写（`auth.Store` 在第 3 步接上）。服务端代理要删的就是它；这里先加上，因为测试里的假认证器要用。
- **启动时检查选项**：`SignKeyID` 必须恰好一个字符 `[0-9a-z]`（它要放进签名的最后一位，第 4 步会看到不这样做的后果）；`MaxSignedTTL` 不能为负；有 `DataPlane` 就必须有合法的 `ProxyAddress`。

**新建 `server/signed.go`**

```go
package server

import (
	"strconv"
	"time"
)

// signedEndpoint 为一个要求访问控制的沙箱签发限时的路由。
func (h *Handler) signedEndpoint(sb *Sandbox, port int, rawExpires string) (Endpoint, error) {
	if sb.SecureAccessToken == "" {
		// 没开访问控制的沙箱，ingress 不看签名：签出来的地址和裸地址一样“管用”，但调用方会以为自己拿到了受保护的链接。
		return Endpoint{}, BadRequest(CodeInvalidParameter, "this sandbox was created without secureAccess: a signed route would protect nothing")
	}
	exp, err := strconv.ParseInt(rawExpires, 10, 64)
	if err != nil {
		return Endpoint{}, BadRequest(CodeInvalidParameter, "expires must be a decimal number of Unix seconds")
	}
	now := h.opt.Now().Unix()
	if exp <= now {
		return Endpoint{}, BadRequest(CodeInvalidParameter, "expires is in the past")
	}
	// 整数比较，不转成 time.Time：exp 可以是 2⁶³−1，time.Unix 在这种值上会回绕。
	if exp-now > int64(h.opt.MaxSignedTTL/time.Second) {
		return Endpoint{}, BadRequest(CodeInvalidParameter, "expires is too far ahead: a signed route may live at most %s", h.opt.MaxSignedTTL)
	}
	at := time.Unix(exp, 0)
	switch h.opt.RouteMode {
	case RouteWildcard:
		label, err := h.opt.Signer.SignedHost(h.opt.SignKeyID, sb.ID, port, at)
		if err != nil {
			return Endpoint{}, err
		}
		return Endpoint{Endpoint: label + "." + h.opt.Address}, nil
	case RouteURI:
		path, err := h.opt.Signer.SignedPath(h.opt.SignKeyID, sb.ID, port, at)
		if err != nil {
			return Endpoint{}, err
		}
		return Endpoint{Endpoint: h.opt.Address + path}, nil
	default:
		label, err := h.opt.Signer.SignedHost(h.opt.SignKeyID, sb.ID, port, at)
		if err != nil {
			return Endpoint{}, err
		}
		return Endpoint{Endpoint: h.opt.Address, Headers: map[string]string{HeaderIngressTo: label}}, nil
	}
}
```

**修改 `server/handler.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	Audit func(AuditEvent)
}
```

新：

```go
	Audit func(AuditEvent)

	// Signer 签发签名路由（endpoint 接口的 expires 参数）。nil = 不支持，回 501。
	Signer RouteSigner
	// SignKeyID 是签发时用的密钥 ID（ingress 的验签密钥表里要有它）。有 Signer 就必须给。
	SignKeyID string
	// MaxSignedTTL 是签名路由最长能活多久。默认 1 小时。签名只有 32 位，靠“很快过期”来抵消被在线猜中的风险。
	MaxSignedTTL time.Duration

	// DataPlane 是服务端代理背后的数据面：一个按 ingress uri 模式（/<id>/<port>/<路径>）解析请求的 http.Handler。
	// nil = 不支持服务端代理（use_server_proxy 回 501）。
	DataPlane http.Handler
	// ProxyAddress 是**这个服务器**对外的地址（host[:port]，不带 scheme），endpoint 接口据此生成代理地址。有 DataPlane 就必须给。
	ProxyAddress string
}
```

旧：

```go
		return nil, fmt.Errorf("server: invalid endpoint address %q (want host[:port], no scheme or path)", opt.Address)
	}
```

新：

```go
		return nil, fmt.Errorf("server: invalid endpoint address %q (want host[:port], no scheme or path)", opt.Address)
	}
	if opt.Signer != nil {
		if opt.SignKeyID == "" {
			return nil, errors.New("server: Signer needs SignKeyID")
		}
		// 密钥 ID 要放进签名的最后一位：必须正好一个字符 [0-9a-z]。启动时就查，
		// 不然服务会照常签出每一条都验不过的链接，要到第一个用户点开才发现。
		if c := opt.SignKeyID; len(c) != 1 || !((c[0] >= '0' && c[0] <= '9') || (c[0] >= 'a' && c[0] <= 'z')) {
			return nil, fmt.Errorf("server: SignKeyID %q must be exactly one character of [0-9a-z]", c)
		}
		if opt.MaxSignedTTL < 0 {
			return nil, errors.New("server: negative MaxSignedTTL")
		}
		if opt.MaxSignedTTL == 0 {
			opt.MaxSignedTTL = time.Hour
		}
	}
	if opt.DataPlane != nil && (opt.ProxyAddress == "" || strings.ContainsAny(opt.ProxyAddress, " \t\r\n/?#")) {
		return nil, fmt.Errorf("server: invalid ProxyAddress %q (want host[:port], no scheme or path)", opt.ProxyAddress)
	}
```

旧：

```go
		}
		// 签名路由由 O.30 实现。现在明确说"不支持"，而不是悄悄返回一个没签名的地址——
		// 调用方要的是受保护的地址，拿到不受保护的会以为自己安全。
		h.writeErr(w, r, errf(http.StatusNotImplemented, CodeNotSupported, "signed endpoints are not supported yet"))
		return
	}
	if proxy {
		h.writeErr(w, r, errf(http.StatusNotImplemented, CodeNotSupported, "server-proxied endpoints are not supported yet"))
		return
```

新：

```go
		}
		// 没有签名密钥就明确说“不支持”，而不是悄悄返回一个没签名的地址——
		// 调用方要的是受保护的地址，拿到不受保护的会以为自己安全。
		if h.opt.Signer == nil {
			h.writeErr(w, r, errf(http.StatusNotImplemented, CodeNotSupported, "signed endpoints are not supported: this server has no signing key"))
			return
		}
	}
	if proxy && h.opt.DataPlane == nil {
		h.writeErr(w, r, errf(http.StatusNotImplemented, CodeNotSupported, "server-proxied endpoints are not supported: this server has no data plane"))
		return
```

旧：

```go
	}
	h.writeJSON(w, r, http.StatusOK, h.buildEndpoint(id, port))
}
```

新：

```go
	}
	switch {
	case proxy:
		// 代理地址里没有令牌：令牌由服务端在转发时注入，调用方不需要、也不该拿到它。
		h.writeJSON(w, r, http.StatusOK, Endpoint{Endpoint: h.opt.ProxyAddress + "/sandboxes/" + id + "/proxy/" + strconv.Itoa(port)})
	case hasExpires:
		ep, err := h.signedEndpoint(sb, port, expires[0])
		if err != nil {
			h.writeErr(w, r, err)
			return
		}
		h.writeJSON(w, r, http.StatusOK, ep)
	default:
		ep := h.buildEndpoint(id, port)
		if sb.SecureAccessToken != "" {
			// 令牌只在这里出现，而且只给通过了认证、并且是属主的调用方（上面的 Get 已经查过租户）。
			if ep.Headers == nil {
				ep.Headers = map[string]string{}
			}
			ep.Headers[HeaderSecureAccess] = sb.SecureAccessToken
		}
		h.writeJSON(w, r, http.StatusOK, ep)
	}
}
```

**修改 `server/tenant.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	Tenant string
}
```

新：

```go
	Tenant string
	// Credential 是承载密钥的请求头的名字（"" = 认证没有用请求头）。服务端代理转发之前要把这个头删掉：
	// API 密钥是租户的全部权限，不能被转给沙箱里的程序。
	Credential string
}
```

**新建 `server/secure_handler_test.go`**

```go
package server

import (
	"encoding/json"
	"errors"
	"fmt"
	"net/http"
	"strings"
	"testing"
	"time"

	"example.com/miniosb/ingress"
)

// apiKeyAuth 认证 OPEN-SANDBOX-API-KEY 头或 Authorization: Bearer，并像真的认证器那样记下载体头。
type apiKeyAuth map[string]Principal

func (a apiKeyAuth) Authenticate(r *http.Request) (Principal, error) {
	hdr, tok := "", ""
	if v := r.Header.Get(HeaderAPIKey); v != "" {
		hdr, tok = HeaderAPIKey, v
	} else if v := r.Header.Get("Authorization"); strings.HasPrefix(v, "Bearer ") {
		hdr, tok = "Authorization", strings.TrimPrefix(v, "Bearer ")
	}
	p, ok := a[tok]
	if !ok || tok == "" {
		return Principal{}, errf(http.StatusUnauthorized, CodeUnauthorized, "missing or invalid API key")
	}
	p.Credential = hdr
	return p, nil
}

var proxyKeys = apiKeyAuth{
	"key-a": {KeyID: "a", Tenant: "alpha"},
	"key-b": {KeyID: "b", Tenant: "beta"},
}

func keyHdr(k string) []string { return []string{HeaderAPIKey, k} }

var signKeys = map[string][]byte{"k": []byte("0123456789abcdef0123456789abcdef")}

// secured 是带签名密钥、认证、审计的 rig。
func secured(t *testing.T, mod ...func(*Options)) (*rig, *auditLog) {
	t.Helper()
	al := &auditLog{}
	var g *rig
	g = newRig(t, append([]func(*Options){func(o *Options) {
		o.Auth, o.Audit = proxyKeys, al.add
		o.Signer, o.SignKeyID = &ingress.Verifier{Keys: signKeys}, "k"
		o.ProxyAddress = "api.example.com:8080"
	}}, mod...)...)
	return g, al
}

const secureBody = `{"image":{"uri":"python:3.11"},"entrypoint":["python"],"resourceLimits":{"cpu":"500m","memory":"512Mi"},"timeout":3600,"secureAccess":true}`

// mkSandbox 通过 HTTP 创建一个沙箱（secure 决定要不要访问控制），并让它 Running；返回 ID 和它的令牌。
func (g *rig) mkSandbox(key string, secure bool) (id, token string) {
	g.t.Helper()
	body := okBody
	if secure {
		body = secureBody
	}
	st, _, b := g.do("POST", "/sandboxes", body, keyHdr(key)...)
	if st != 202 {
		g.t.Fatalf("create: %d %s", st, b)
	}
	var cr CreateResponse
	if err := json.Unmarshal(b, &cr); err != nil {
		g.t.Fatal(err)
	}
	if err := g.mem.Settle(cr.ID); err != nil {
		g.t.Fatal(err)
	}
	g.mem.mu.Lock()
	token = g.mem.items[cr.ID].sb.SecureAccessToken
	g.mem.mu.Unlock()
	return cr.ID, token
}

func (g *rig) endpoint(key, id string, port int, query string) (int, Endpoint, []byte) {
	g.t.Helper()
	st, _, b := g.do("GET", fmt.Sprintf("/sandboxes/%s/endpoints/%d%s", id, port, query), "", keyHdr(key)...)
	var ep Endpoint
	if st == 200 {
		if err := json.Unmarshal(b, &ep); err != nil {
			g.t.Fatal(err)
		}
	}
	return st, ep, b
}

func TestSecureAccessSwitchAndTheOperatorOverride(t *testing.T) {
	g, _ := secured(t)
	id, tok := g.mkSandbox("key-a", true)
	if tok == "" {
		t.Fatal("secureAccess=true 的沙箱应该有令牌")
	}
	plain, ptok := g.mkSandbox("key-a", false)
	if ptok != "" {
		t.Fatal("没要求访问控制的沙箱不该有令牌")
	}
	// 创建响应、读取、列表都如实告诉调用方这个开关（但从来不给令牌本身）。
	_, _, b := g.do("GET", "/sandboxes/"+id, "", keyHdr("key-a")...)
	var sb Sandbox
	_ = json.Unmarshal(b, &sb)
	if !sb.SecureAccess || strings.Contains(string(b), tok) {
		t.Fatalf("%s", b)
	}
	_, _, b = g.do("GET", "/sandboxes/"+plain, "", keyHdr("key-a")...)
	if strings.Contains(string(b), "secureAccess") {
		t.Fatalf("没开的不写这个字段: %s", b)
	}
	_, _, b = g.do("GET", "/sandboxes", "", keyHdr("key-a")...)
	var lr ListResponse
	_ = json.Unmarshal(b, &lr)
	n := 0
	for _, it := range lr.Items {
		if it.SecureAccess {
			n++
		}
	}
	if n != 1 || strings.Contains(string(b), tok) {
		t.Fatalf("列表里的开关: %d\n%s", n, b)
	}

	// 操作员强制：省略 = 开；显式关 = 400；显式开没问题。
	g2, _ := secured(t, func(o *Options) { o.Limits.RequireSecureAccess = true })
	st, _, b := g2.do("POST", "/sandboxes", okBody, keyHdr("key-a")...)
	var cr CreateResponse
	_ = json.Unmarshal(b, &cr)
	if st != 202 || !cr.SecureAccess {
		t.Fatalf("省略 secureAccess 时，被强制的服务器上创建响应要说它是开着的: %d %s", st, b)
	}
	g2.mem.mu.Lock()
	got := g2.mem.items[cr.ID].sb.SecureAccessToken
	g2.mem.mu.Unlock()
	if got == "" {
		t.Fatal("被强制开启的沙箱必须真的有令牌")
	}
	off := strings.Replace(okBody, `"timeout":3600`, `"timeout":3600,"secureAccess":false`, 1)
	st, _, b = g2.do("POST", "/sandboxes", off, keyHdr("key-a")...)
	if st != 400 || parseErr(t, b).Code != CodeInvalidParameter || !strings.Contains(string(b), "requires access control") {
		t.Fatalf("%d %s", st, b)
	}
	if st, _, _ := g2.do("POST", "/sandboxes", secureBody, keyHdr("key-a")...); st != 202 {
		t.Fatal(st)
	}
	// 没强制的服务器上，显式关是合法的。
	if st, _, _ := g.do("POST", "/sandboxes", off, keyHdr("key-a")...); st != 202 {
		t.Fatal(st)
	}
	// 类型不对：严格解码拒绝，而不是悄悄当成 false。
	bad := strings.Replace(okBody, `"timeout":3600`, `"timeout":3600,"secureAccess":"yes"`, 1)
	if st, _, _ := g.do("POST", "/sandboxes", bad, keyHdr("key-a")...); st != 400 {
		t.Fatal(st)
	}
}

func TestTheTokenIsNeverInAnyJSONLogOrAuditRecord(t *testing.T) {
	g, al := secured(t)
	id, tok := g.mkSandbox("key-a", true)
	var all []string
	collect := func(st int, b []byte) { all = append(all, fmt.Sprintf("%d %s", st, b)) }
	for _, c := range []struct{ method, path, body string }{
		{"GET", "/sandboxes/" + id, ""},
		{"GET", "/sandboxes", ""},
		{"PATCH", "/sandboxes/" + id + "/metadata", `{"k":"v"}`},
		{"POST", "/sandboxes/" + id + "/renew-expiration", `{"expiresAt":"2031-01-01T00:00:00Z"}`},
		{"GET", "/sandboxes/" + id + "/endpoints/80?use_server_proxy=true", ""},
		{"GET", "/sandboxes/" + id + "/endpoints/80?expires=" + fmt.Sprint(g.clk.Now().Unix()+60), ""},
		{"GET", "/sandboxes/" + id + "/endpoints/99999", ""},
		{"DELETE", "/sandboxes/" + id, ""},
	} {
		st, _, b := g.do(c.method, c.path, c.body, keyHdr("key-a")...)
		collect(st, b)
	}
	// 别人的请求、没认证的请求：错误里也不能有。
	st, _, b := g.do("GET", "/sandboxes/"+id, "", keyHdr("key-b")...)
	collect(st, b)
	st, _, b = g.do("GET", "/sandboxes/"+id, "")
	collect(st, b)
	for _, out := range all {
		if strings.Contains(out, tok) {
			t.Fatalf("令牌出现在响应里: %s", out)
		}
	}
	if strings.Contains(g.log.String(), tok) {
		t.Fatalf("令牌出现在访问日志里:\n%s", g.log.String())
	}
	for _, e := range al.all() {
		if b, _ := json.Marshal(e); strings.Contains(string(b), tok) {
			t.Fatalf("令牌出现在审计里: %s", b)
		}
	}
}

func TestEndpointCarriesTheTokenHeaderOnlyForSecureSandboxesAndOnlyForTheOwner(t *testing.T) {
	for _, mode := range []RouteMode{RouteHeader, RouteWildcard, RouteURI} {
		t.Run(string(mode), func(t *testing.T) {
			g, _ := secured(t, func(o *Options) { o.RouteMode = mode })
			sec, tok := g.mkSandbox("key-a", true)
			plain, _ := g.mkSandbox("key-a", false)

			st, ep, b := g.endpoint("key-a", sec, 8080, "")
			if st != 200 || ep.Headers[HeaderSecureAccess] != tok {
				t.Fatalf("属主应该拿到令牌头: %d %s", st, b)
			}
			if mode == RouteHeader && ep.Headers[HeaderIngressTo] != sec+"-8080" {
				t.Fatalf("header 模式的路由头不能丢: %v", ep.Headers)
			}
			st, ep, b = g.endpoint("key-a", plain, 8080, "")
			if _, has := ep.Headers[HeaderSecureAccess]; st != 200 || has { // 连一个空值的头也不该有
				t.Fatalf("没要求访问控制的沙箱不给令牌头: %d %s", st, b)
			}
			// 别的租户：404，响应里没有令牌。
			st, _, b = g.endpoint("key-b", sec, 8080, "")
			if st != 404 || strings.Contains(string(b), tok) {
				t.Fatalf("%d %s", st, b)
			}
		})
	}
}

func TestTheHeaderNamesAndTheAnnotationAgreeWithIngress(t *testing.T) {
	// 两边各写一份字符串，迟早漂移：令牌头、API 密钥头的规范写法。
	if HeaderSecureAccess != ingress.HeaderSecureAccess || http.CanonicalHeaderKey(HeaderIngressTo) != ingress.HeaderIngressTo {
		t.Fatalf("%q %q", HeaderSecureAccess, ingress.HeaderSecureAccess)
	}
	if http.CanonicalHeaderKey(HeaderSecureAccess) != HeaderSecureAccess || http.CanonicalHeaderKey(HeaderAPIKey) != HeaderAPIKey {
		t.Fatal("头名要写成规范形式，Header.Set / Del 才对得上")
	}
}

// ---- 签名路由 ----

func verifierFor() *ingress.Verifier { return &ingress.Verifier{Keys: signKeys} }

func TestSignedEndpointsVerifyAgainstTheRealVerifierInEveryRouteMode(t *testing.T) {
	for _, mode := range []RouteMode{RouteHeader, RouteWildcard, RouteURI} {
		t.Run(string(mode), func(t *testing.T) {
			g, _ := secured(t, func(o *Options) { o.RouteMode = mode })
			id, tok := g.mkSandbox("key-a", true)
			exp := g.clk.Now().Unix() + 600
			st, ep, b := g.endpoint("key-a", id, 8080, fmt.Sprintf("?expires=%d", exp))
			if st != 200 || strings.Contains(string(b), tok) || ep.Headers[HeaderSecureAccess] != "" {
				t.Fatalf("签名地址里不能有令牌——签名就是为了不暴露它: %d %s", st, b)
			}
			var rt ingress.Route
			var err error
			switch mode {
			case RouteHeader:
				if ep.Endpoint != "ingress.example.com:8080" {
					t.Fatal(ep)
				}
				rt, err = ingress.ParseHostRoute(ep.Headers[HeaderIngressTo])
			case RouteWildcard:
				rt, err = ingress.ParseHostRoute(ep.Endpoint)
				if !strings.HasSuffix(ep.Endpoint, ".ingress.example.com:8080") {
					t.Fatal(ep.Endpoint)
				}
			case RouteURI:
				path, ok := strings.CutPrefix(ep.Endpoint, "ingress.example.com:8080")
				if !ok {
					t.Fatal(ep.Endpoint)
				}
				rt, err = ingress.ParseURIRoute(path + "/hello")
			}
			if err != nil || !rt.Signed() || rt.SandboxID != id || rt.Port != 8080 {
				t.Fatalf("%+v %v", rt, err)
			}
			if got, _ := ingress.ParseExpires(rt.Expires); int64(got) != exp {
				t.Fatalf("签进去的过期时间: %d want %d", got, exp)
			}
			v := verifierFor()
			v.Now = func() time.Time { return g.clk.Now() }
			if err := v.Verify(rt.SandboxID, rt.Port, rt.Expires, rt.Signature); err != nil {
				t.Fatalf("真正的验签器不认这个签名: %v", err)
			}
			// 换一个端口，签名对不上：签名绑定了端口。
			if err := v.Verify(rt.SandboxID, 9090, rt.Expires, rt.Signature); err == nil {
				t.Fatal("签名没有绑定端口")
			}
		})
	}
}

func TestSignedEndpointRules(t *testing.T) {
	g, _ := secured(t)
	id, _ := g.mkSandbox("key-a", true)
	plain, _ := g.mkSandbox("key-a", false)
	now := g.clk.Now().Unix()
	ttl := int64(time.Hour / time.Second)

	for _, c := range []struct {
		name  string
		query string
		id    string
		key   string
		want  int
	}{
		{"过期时间在过去", fmt.Sprintf("?expires=%d", now-1), id, "key-a", 400},
		{"过期时间恰好是现在", fmt.Sprintf("?expires=%d", now), id, "key-a", 400},
		{"1 秒之后", fmt.Sprintf("?expires=%d", now+1), id, "key-a", 200},
		{"恰好是上限", fmt.Sprintf("?expires=%d", now+ttl), id, "key-a", 200},
		{"比上限多 1 秒", fmt.Sprintf("?expires=%d", now+ttl+1), id, "key-a", 400},
		{"int64 的最大值（不能回绕成过去，也不能 panic）", "?expires=9223372036854775807", id, "key-a", 400},
		{"比 int64 还大", "?expires=9223372036854775808", id, "key-a", 400},
		{"没有要求访问控制的沙箱", fmt.Sprintf("?expires=%d", now+60), plain, "key-a", 400},
		{"别的租户", fmt.Sprintf("?expires=%d", now+60), id, "key-b", 404},
		{"不存在的沙箱", fmt.Sprintf("?expires=%d", now+60), "nope", "key-a", 404},
		{"expires 写了两次", fmt.Sprintf("?expires=%d&expires=%d", now+60, now+61), id, "key-a", 400},
		{"expires 有前导零", fmt.Sprintf("?expires=0%d", now+60), id, "key-a", 400},
		{"expires 带加号（ParseInt 认，我们不认）", fmt.Sprintf("?expires=%%2B%d", now+60), id, "key-a", 400},
		{"expires 不是数字", "?expires=tomorrow", id, "key-a", 400},
		{"expires 和服务端代理不能同时用", fmt.Sprintf("?expires=%d&use_server_proxy=true", now+60), id, "key-a", 400},
	} {
		st, _, b := g.endpoint(c.key, c.id, 8080, c.query)
		if st != c.want {
			t.Errorf("%s: %d %s", c.name, st, b)
		}
	}

	// 自定义上限。
	g2, _ := secured(t, func(o *Options) { o.MaxSignedTTL = 30 * time.Second })
	id2, _ := g2.mkSandbox("key-a", true)
	n2 := g2.clk.Now().Unix()
	if st, _, _ := g2.endpoint("key-a", id2, 80, fmt.Sprintf("?expires=%d", n2+30)); st != 200 {
		t.Fatal(st)
	}
	if st, _, _ := g2.endpoint("key-a", id2, 80, fmt.Sprintf("?expires=%d", n2+31)); st != 400 {
		t.Fatal(st)
	}

	// 沙箱还没 Running：409。
	st, _, b := g.do("POST", "/sandboxes", secureBody, keyHdr("key-a")...)
	var cr CreateResponse
	_ = json.Unmarshal(b, &cr)
	if st != 202 {
		t.Fatal(st)
	}
	if st, _, b := g.endpoint("key-a", cr.ID, 80, fmt.Sprintf("?expires=%d", now+60)); st != 409 {
		t.Fatalf("%d %s", st, b)
	}
}

func TestWithoutASignerSignedEndpointsAreNotSupportedRatherThanUnsigned(t *testing.T) {
	g, _ := secured(t, func(o *Options) { o.Signer, o.SignKeyID = nil, "" })
	id, _ := g.mkSandbox("key-a", true)
	st, _, b := g.endpoint("key-a", id, 80, fmt.Sprintf("?expires=%d", g.clk.Now().Unix()+60))
	if st != 501 || parseErr(t, b).Code != CodeNotSupported {
		t.Fatalf("%d %s", st, b)
	}
	// 不带 expires 的照常工作。
	if st, _, _ := g.endpoint("key-a", id, 80, ""); st != 200 {
		t.Fatal(st)
	}
}

type failingSigner struct{}

func (failingSigner) SignedHost(string, string, int, time.Time) (string, error) {
	return "", errors.New("unknown key id \"k\" in /etc/keys")
}
func (failingSigner) SignedPath(string, string, int, time.Time) (string, error) {
	return "", errors.New("unknown key id \"k\" in /etc/keys")
}

func TestASignerFailureIsAGeneric500(t *testing.T) {
	g, _ := secured(t, func(o *Options) { o.Signer = failingSigner{} })
	id, _ := g.mkSandbox("key-a", true)
	st, _, b := g.endpoint("key-a", id, 80, fmt.Sprintf("?expires=%d", g.clk.Now().Unix()+60))
	if st != 500 || strings.Contains(string(b), "/etc/keys") {
		t.Fatalf("%d %s", st, b)
	}
}

func TestOptionsForTheDataPlaneAreCheckedAtStartup(t *testing.T) {
	mem := NewMemory(MemoryOptions{})
	base := Options{Address: "ingress.example.com:8080"}
	cases := map[string]func(*Options){
		"SignKeyID 两个字符（签出来的链接验不过）": func(o *Options) { o.Signer, o.SignKeyID = verifierFor(), "k1" },
		"SignKeyID 大写":              func(o *Options) { o.Signer, o.SignKeyID = verifierFor(), "K" },
		"Signer 没有 SignKeyID":       func(o *Options) { o.Signer = verifierFor() },
		"MaxSignedTTL 是负数":          func(o *Options) { o.Signer, o.SignKeyID, o.MaxSignedTTL = verifierFor(), "k", -1 },
		"DataPlane 没有 ProxyAddress": func(o *Options) { o.DataPlane = http.NotFoundHandler() },
		"ProxyAddress 带 scheme":     func(o *Options) { o.DataPlane, o.ProxyAddress = http.NotFoundHandler(), "https://api.example.com" },
		"ProxyAddress 带路径":          func(o *Options) { o.DataPlane, o.ProxyAddress = http.NotFoundHandler(), "api.example.com/x" },
	}
	for name, mod := range cases {
		o := base
		mod(&o)
		if _, err := NewHandler(mem, o); err == nil {
			t.Errorf("%s: 应该拒绝", name)
		}
	}
	o := base
	o.Signer, o.SignKeyID = verifierFor(), "k"
	if _, err := NewHandler(mem, o); err != nil {
		t.Fatal(err)
	}
}
```

运行：

```bash
gofmt -l server/; go vet ./server/ && go test -race -count=1 -run 'SecureAccessSwitch|TokenIsNever|EndpointCarries|HeaderNamesAndTheAnnotation|SignedEndpoint|WithoutASigner|SignerFailure|OptionsForTheDataPlane|AccessTokenShape' -v ./server/ 2>&1 | grep -E '^(---|ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestSecureAccessSwitchAndTheOperatorOverride (0.01s)
--- PASS: TestTheTokenIsNeverInAnyJSONLogOrAuditRecord (0.01s)
--- PASS: TestEndpointCarriesTheTokenHeaderOnlyForSecureSandboxesAndOnlyForTheOwner (0.01s)
--- PASS: TestTheHeaderNamesAndTheAnnotationAgreeWithIngress (0.00s)
--- PASS: TestSignedEndpointsVerifyAgainstTheRealVerifierInEveryRouteMode (0.01s)
--- PASS: TestSignedEndpointRules (0.01s)
--- PASS: TestWithoutASignerSignedEndpointsAreNotSupportedRatherThanUnsigned (0.00s)
--- PASS: TestASignerFailureIsAGeneric500 (0.00s)
--- PASS: TestOptionsForTheDataPlaneAreCheckedAtStartup (0.00s)
PASS
ok  	example.com/miniosb/server	1.090s
```

`TheTokenIsNeverInAnyJSONLogOrAuditRecord` 值得单独说：它对同一个安全沙箱发出读、列表、改 metadata、续期、三种端点、非法端口、删除，再加上别人的请求和没有认证的请求，把**每一个响应体、访问日志、每一条审计记录序列化后**搜索令牌——一次都不该出现。“令牌只在三个地方”这句话，是靠这个测试才成立的。

## 第 3 步：服务端代理

`/sandboxes/{id}/proxy/{port}/{路径...}`，任何方法。请求已经过了链上的认证；`proxy` 再做四件事：

1. **检查**：沙箱是调用方（租户）的（别人的是 404）、在 Running（409）、端口合法（400）、服务端配置了数据面（否则 501）。**全部检查完才碰数据面**——被拒绝的请求一次都到不了 ingress。
2. **改写成 ingress 的 uri 形式** `/<id>/<port>/<路径>`。用**转义形式**切路径：客户端写的 `a%2Fb` 必须原样到达沙箱里的程序，不能被悄悄还原成 `a/b`。ID 或端口段里有百分号编码（`/sandboxes/%73bx/...`——mux 认得，我们不认）就 404，不猜。
3. **删凭据**。API 密钥头无论如何都不是写给沙箱的——哪怕认证器没有用它认证（用客户端证书认证的认证器没有“载体头”，客户端却可能同时带着密钥头）。`Authorization` 只有在它**就是** API 密钥的载体时才删——否则沙箱里应用自己的 `Authorization` 就被吞了。载体是哪个头，认证器最清楚，所以 `Principal.Credential`（上一步加的字段）由认证器填写：`auth.Store` 写 `OPEN-SANDBOX-API-KEY` 或 `Authorization`。
4. **替调用方出示令牌**。先删调用方自己带的令牌头（猜一个、或者让数据面走“已经带了令牌”的分支），再放服务端知道的那个。调用方从头到尾没见过令牌。

然后交给 `DataPlane`——一个 `http.Handler`，生产里就是 ingress 的 uri 模式代理。

两个要穿过我们这一层的东西：**流式响应和协议升级**。`recorder`（记录状态码的 ResponseWriter 包装）原来只有 `WriteHeader` / `Write`。事件流要 `Flush`，WebSocket 要 `Hijack`，`http.NewResponseController` 要靠 `Unwrap` 一路找到底层的 Flusher、Hijacker、全双工开关。少了任何一个，普通请求的测试看不出来，流式的会被缓冲、WebSocket 会握手失败。升级成功之后，审计里记的应该是 101，而不是误记的 200。

最后是**中止**。上游在响应中途断开时，`ReverseProxy` 会 `panic(http.ErrAbortHandler)`，含义是“请把连接直接关掉”——对分块响应（事件流）尤其重要：如果代理“正常返回”，net/http 会把分块响应体**干净地收尾**，客户端读到的是一个看起来完整、实际被截断的响应。`chain()` 的 defer 原来把所有 panic 都当程序错误处理；现在中止**先写访问日志和审计**（流式的代理请求常常以中止收场，它们同样要留下记录），再原样抛出去，且不记成 panic（带着堆栈的 panic 日志会把值班的人叫醒）。

**新建 `server/proxy.go`**

```go
package server

import (
	"net/http"
	"net/url"
	"strconv"
	"strings"
)

// proxy 是服务端代理：/sandboxes/{id}/proxy/{port}/{路径...}。
//
// 请求已经过了链上的认证。这里再做四件事：沙箱必须是调用方（租户）的、必须在运行；
// 把请求改写成 ingress 的 uri 模式（/<id>/<port>/<路径>）；
// 删掉调用方给**服务端**的凭据——API 密钥是租户的全部权限，转给沙箱里的程序就等于交给用户代码（也可能是别人写的代码）；
// 由服务端把沙箱的访问令牌放进去，调用方从头到尾没见过它。然后交给数据面。
func (h *Handler) proxy(w http.ResponseWriter, r *http.Request) {
	id, ok := h.sandboxID(w, r)
	if !ok {
		return
	}
	port, err := ValidatePort(r.PathValue("port"))
	if err != nil {
		h.writeErr(w, r, err)
		return
	}
	if h.opt.DataPlane == nil {
		h.writeErr(w, r, errf(http.StatusNotImplemented, CodeNotSupported, "server-proxied access is not enabled on this server"))
		return
	}
	sb, err := h.svc.Get(r.Context(), id) // 租户检查在这里：别人的沙箱是 404
	if err != nil {
		h.writeErr(w, r, err)
		return
	}
	if sb.Status.State != StateRunning {
		h.writeErr(w, r, Conflict("sandbox is %s: it has no reachable endpoint until it is Running", sb.Status.State))
		return
	}

	// 用转义形式切路径：%2F 之类不能在路上被悄悄还原成 /，沙箱里的程序看到的必须是客户端写的那个路径。
	prefix := "/sandboxes/" + id + "/proxy/" + strconv.Itoa(port)
	esc := r.URL.EscapedPath()
	if !strings.HasPrefix(esc, prefix) {
		// ID 或端口那一段里有百分号编码（/sandboxes/%73bx/...）：mux 认得，我们不认。不猜，当作没有这个接口。
		h.writeErr(w, r, errf(http.StatusNotFound, CodeRouteNotFound, "no such route"))
		return
	}
	tail := esc[len(prefix):]
	if tail == "" {
		tail = "/"
	}
	fwd := "/" + id + "/" + strconv.Itoa(port) + tail
	path, err := url.PathUnescape(fwd)
	if err != nil {
		h.writeErr(w, r, BadRequest(CodeInvalidParameter, "invalid escape in the path"))
		return
	}

	out := r.Clone(r.Context())
	u := *r.URL
	u.Path, u.RawPath = path, ""
	if (&url.URL{Path: path}).EscapedPath() != fwd {
		u.RawPath = fwd
	}
	out.URL = &u
	out.Header = r.Header.Clone()

	// 删凭据。API 密钥头无论如何都不是写给沙箱的；Authorization 只有在它就是 API 密钥的载体时才删——
	// 否则沙箱里的应用自己的 Authorization 就被吞了。载体是哪个头，认证器最清楚（Principal.Credential）。
	out.Header.Del(HeaderAPIKey)
	if info := auditOf(r); info != nil && info.principal.Credential != "" {
		out.Header.Del(info.principal.Credential)
	}
	// 令牌：先删客户端自己带来的（它可能想猜一个，或者想让数据面按“已经带了令牌”的分支走），再放服务端知道的那个。
	out.Header.Del(HeaderSecureAccess)
	if sb.SecureAccessToken != "" {
		out.Header.Set(HeaderSecureAccess, sb.SecureAccessToken)
	}
	h.opt.DataPlane.ServeHTTP(w, out)
}
```

**修改 `server/auth/keys.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go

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
```

新：

```go

// credential 从请求头里取出提交的密钥，和承载它的请求头的名字。reason 非空表示没有可用的凭据（缺失、重复、过长、格式不对）。
// 两种头同时出现时，OPEN-SANDBOX-API-KEY 说了算：不在两个值之间"挑一个能用的"，
// 否则一个头里放真的、另一个头里放别的，会让不同的中间层看到不同的身份。
func credential(r *http.Request) (secret, header, reason string) {
	if vs := r.Header.Values(HeaderAPIKey); len(vs) > 0 {
		if len(vs) != 1 {
			return "", "", "multiple " + HeaderAPIKey + " headers"
		}
		s, why := check(strings.TrimSpace(vs[0]))
		return s, HeaderAPIKey, why
	}
```

旧：

```go
	case len(vs) == 0:
		return "", "no credentials"
	case len(vs) != 1:
		return "", "multiple Authorization headers"
	}
```

新：

```go
	case len(vs) == 0:
		return "", "", "no credentials"
	case len(vs) != 1:
		return "", "", "multiple Authorization headers"
	}
```

旧：

```go
	if !found || !strings.EqualFold(scheme, "Bearer") {
		return "", "Authorization is not a Bearer credential"
	}
	return check(strings.TrimSpace(tok))
}
```

新：

```go
	if !found || !strings.EqualFold(scheme, "Bearer") {
		return "", "", "Authorization is not a Bearer credential"
	}
	s, why := check(strings.TrimSpace(tok))
	return s, "Authorization", why
}
```

旧：

```go
	rid := server.RequestID(r)
	secret, why := credential(r)
	if why != "" {
```

新：

```go
	rid := server.RequestID(r)
	secret, header, why := credential(r)
	if why != "" {
```

旧：

```go
	}
	return server.Principal{KeyID: k.ID, Tenant: k.Tenant}, nil
}
```

新：

```go
	}
	return server.Principal{KeyID: k.ID, Tenant: k.Tenant, Credential: header}, nil
}
```

**修改 `server/handler.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
import (
	"bytes"
```

新：

```go
import (
	"bufio"
	"bytes"
```

旧：

```go
	m.HandleFunc("GET /sandboxes/{id}/endpoints/{port}", h.endpoint)

```

新：

```go
	m.HandleFunc("GET /sandboxes/{id}/endpoints/{port}", h.endpoint)
	// 服务端代理：任何方法、任何路径。两条模式都要注册——只写带 {path...} 的那条，
	// /proxy/80（没有末尾斜杠）会被 mux 重定向到 /proxy/80/，对 POST 来说客户端未必会照做。
	m.HandleFunc("/sandboxes/{id}/proxy/{port}", h.proxy)
	m.HandleFunc("/sandboxes/{id}/proxy/{port}/{path...}", h.proxy)

```

旧：

```go

func (h *Handler) chain() http.Handler {
```

新：

```go

// 下面三个让代理能穿过我们这一层：事件流要 Flush，WebSocket 要 Hijack，
// http.NewResponseController 要靠 Unwrap 一路找到底层的 Flusher / Hijacker / 读写超时。
// 少了任何一个，经过服务端代理的流式响应会被缓冲、WebSocket 会握手失败——而且普通请求的测试看不出来。
func (r *recorder) Unwrap() http.ResponseWriter { return r.ResponseWriter }

func (r *recorder) Flush() {
	if !r.wrote {
		r.status, r.wrote = http.StatusOK, true
	}
	_ = http.NewResponseController(r.ResponseWriter).Flush()
}

func (r *recorder) Hijack() (net.Conn, *bufio.ReadWriter, error) {
	conn, rw, err := http.NewResponseController(r.ResponseWriter).Hijack()
	if err == nil && !r.wrote {
		r.status, r.wrote = http.StatusSwitchingProtocols, true // 升级成功：之后的字节不归我们的 ResponseWriter 管了
	}
	return conn, rw, err
}

func (h *Handler) chain() http.Handler {
```

旧：

```go
		defer func() {
			if p := recover(); p != nil {
				if p == http.ErrAbortHandler {
					panic(p)
				}
				h.opt.Logger.Error("server: handler panic", "request_id", id, "panic", fmt.Sprint(p), "stack", string(debug.Stack()))
```

新：

```go
		defer func() {
			p := recover()
			abort := p == http.ErrAbortHandler // 代理在响应中途断开上游时会这样：含义是“把连接直接关掉”，不是错误
			if p != nil && !abort {
				h.opt.Logger.Error("server: handler panic", "request_id", id, "panic", fmt.Sprint(p), "stack", string(debug.Stack()))
```

旧：

```go
			}
			h.opt.Logger.Info("server: request", "request_id", id, "method", r.Method, "route", r.Pattern, "status", rec.status, "duration", time.Since(start))
			h.emitAudit(r, id, rec.status, time.Since(start), info)
		}()
```

新：

```go
			}
			// 日志和审计先写，再把“中止”原样抛出去：流式的代理请求常常以中止收场，它们同样要留下记录。
			h.opt.Logger.Info("server: request", "request_id", id, "method", r.Method, "route", r.Pattern, "status", rec.status, "duration", time.Since(start))
			h.emitAudit(r, id, rec.status, time.Since(start), info)
			if abort {
				panic(p)
			}
		}()
```

**修改 `server/auth/keys_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	for id, tenant := range map[string]string{"alpha-ci": "alpha", "alpha-dev": "alpha", "beta-prod": "beta", "delta-exp": "delta"} {
		for _, r := range []*http.Request{
			req(auth.HeaderAPIKey, f.secret[id]),
			req("Authorization", "Bearer "+f.secret[id]),
			req("Authorization", "bearer  "+f.secret[id]+" "), // scheme 大小写不敏感；两边的空白无所谓
		} {
			p, err := f.store.Authenticate(r)
			if err != nil || p != (server.Principal{KeyID: id, Tenant: tenant}) {
				t.Fatalf("%s: %+v %v", id, p, err)
```

新：

```go
	for id, tenant := range map[string]string{"alpha-ci": "alpha", "alpha-dev": "alpha", "beta-prod": "beta", "delta-exp": "delta"} {
		for _, c := range []struct {
			r      *http.Request
			header string // 身份里要记下：密钥是哪个头带来的（服务端代理转发之前要删掉它）
		}{
			{req(auth.HeaderAPIKey, f.secret[id]), auth.HeaderAPIKey},
			{req("Authorization", "Bearer "+f.secret[id]), "Authorization"},
			{req("Authorization", "bearer  "+f.secret[id]+" "), "Authorization"}, // scheme 大小写不敏感；两边的空白无所谓
		} {
			p, err := f.store.Authenticate(c.r)
			if err != nil || p != (server.Principal{KeyID: id, Tenant: tenant, Credential: c.header}) {
				t.Fatalf("%s: %+v %v", id, p, err)
```

旧：

```go
		t.Fatalf("257 个字符超限:\n%s", f.log.String())
	}
}
```

新：

```go
		t.Fatalf("257 个字符超限:\n%s", f.log.String())
	}
}

func TestTheHeaderNamesAgreeWithTheServerPackage(t *testing.T) {
	// 服务端代理删凭据时按 server.HeaderAPIKey（规范写法）删；认证器用的是 auth.HeaderAPIKey。两处必须是同一个头。
	if http.CanonicalHeaderKey(auth.HeaderAPIKey) != server.HeaderAPIKey {
		t.Fatalf("%q vs %q", http.CanonicalHeaderKey(auth.HeaderAPIKey), server.HeaderAPIKey)
	}
}
```

运行：

```bash
gofmt -l server/; go vet ./server/... && go test -count=1 ./server/auth/ 2>&1 | tail -3
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/server/auth	0.029s
```

先用一个**假的数据面**测代理自己的责任（它只会记录收到的请求，然后回一个固定的、不是 JSON 的响应）：

- 十二种请求形状的改写：方法、查询串、请求体原样；`/proxy/80` 与 `/proxy/80/` 都变成 `/<id>/80/`；`%2F`、`%C3%A9`、`%25` 保持转义；应用自己路径里再出现 `/proxy/8080/` 也没问题。数据面的响应（含非 JSON 的、状态码 418 的）原样回给调用方。
- **凭据**：用专用头认证时 API 密钥头被删、`Authorization: Bearer app-own-token` 原样留着；用 `Authorization` 认证时它被删；调用方带来的假令牌头被服务端的顶掉，对没开访问控制的沙箱则被删掉；开发模式（没有 Auth）下没有载体可删，应用的 `Authorization` 原样转发。
- **先检查后转发**：没有密钥、错的密钥、别的租户、不存在、没 Running、端口 0/前导零/65536、编码的 ID、`..`、`//`——全部拒绝，**数据面被调用 0 次**；别人的沙箱与不存在的沙箱的响应逐字相同；越权的代理请求有审计，路由记的是模式。

**新建 `server/secure_proxy_test.go`**

```go
package server

import (
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"strings"
	"sync"
	"testing"
)

// ---- 服务端代理 ----

// capture 是假的数据面：记下它收到的请求，然后回一个固定的、不是 JSON 的响应。
type capture struct {
	mu   sync.Mutex
	reqs []*capturedReq
}
type capturedReq struct {
	Method, EscapedPath, RawQuery, Body string
	Header                              http.Header
}

func (c *capture) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	b, _ := io.ReadAll(r.Body)
	c.mu.Lock()
	c.reqs = append(c.reqs, &capturedReq{r.Method, r.URL.EscapedPath(), r.URL.RawQuery, string(b), r.Header.Clone()})
	c.mu.Unlock()
	w.Header().Set("X-From-Data-Plane", "yes")
	w.WriteHeader(http.StatusTeapot)
	_, _ = io.WriteString(w, "plain text from the data plane")
}

func (c *capture) n() int { c.mu.Lock(); defer c.mu.Unlock(); return len(c.reqs) }
func (c *capture) last() *capturedReq {
	c.mu.Lock()
	defer c.mu.Unlock()
	return c.reqs[len(c.reqs)-1]
}

func proxied(t *testing.T) (*rig, *capture, *auditLog) {
	cap := &capture{}
	g, al := secured(t, func(o *Options) { o.DataPlane = cap })
	return g, cap, al
}

func TestServerProxyRewritesTheRequestIntoTheDataPlanesURIForm(t *testing.T) {
	g, cap, _ := proxied(t)
	id, _ := g.mkSandbox("key-a", false)
	base := "/sandboxes/" + id + "/proxy/8080"
	for _, c := range []struct {
		method, path, query, body string
		wantPath                  string
	}{
		{"GET", base + "/a/b", "x=1&y=%20z", "", "/" + id + "/8080/a/b"},
		{"GET", base, "", "", "/" + id + "/8080/"},
		{"GET", base + "/", "", "", "/" + id + "/8080/"},
		{"POST", base + "/upload", "", "payload-bytes", "/" + id + "/8080/upload"},
		{"PUT", base + "/x", "", "p", "/" + id + "/8080/x"},
		{"PATCH", base + "/x", "", "p", "/" + id + "/8080/x"},
		{"DELETE", base + "/x", "", "", "/" + id + "/8080/x"},
		{"OPTIONS", base + "/x", "", "", "/" + id + "/8080/x"},
		{"GET", base + "/a%2Fb", "", "", "/" + id + "/8080/a%2Fb"}, // %2F 不能被悄悄还原成 /
		{"GET", base + "/caf%C3%A9", "", "", "/" + id + "/8080/caf%C3%A9"},
		{"GET", base + "/100%25", "", "", "/" + id + "/8080/100%25"},
		{"GET", base + "/proxy/8080/nested", "", "", "/" + id + "/8080/proxy/8080/nested"}, // 应用自己的路径里再出现 proxy 也没关系
	} {
		path := c.path
		if c.query != "" {
			path += "?" + c.query
		}
		before := cap.n()
		st, h, b := g.do(c.method, path, c.body, keyHdr("key-a")...)
		if st != http.StatusTeapot || string(b) != "plain text from the data plane" || h.Get("X-From-Data-Plane") != "yes" {
			t.Fatalf("%s %s: 数据面的响应要原样回给调用方（含非 JSON 的）: %d %q %v", c.method, c.path, st, b, h)
		}
		if cap.n() != before+1 {
			t.Fatalf("%s %s: 没有到达数据面", c.method, c.path)
		}
		got := cap.last()
		if got.Method != c.method || got.EscapedPath != c.wantPath || got.RawQuery != c.query || got.Body != c.body {
			t.Errorf("%s %s:\n got %+v\nwant path %s query %q body %q", c.method, c.path, got, c.wantPath, c.query, c.body)
		}
	}
}

func TestServerProxyNeverForwardsTheCallersCredentialsToTheSandbox(t *testing.T) {
	g, cap, _ := proxied(t)
	id, tok := g.mkSandbox("key-a", true)
	path := "/sandboxes/" + id + "/proxy/80/x"

	// 1. 用专用头认证：API 密钥头被删；Authorization 是应用自己的，原样留着。
	g.do("GET", path, "", HeaderAPIKey, "key-a", "Authorization", "Bearer app-own-token", "X-App", "keep-me")
	got := cap.last()
	if got.Header.Get(HeaderAPIKey) != "" || strings.Contains(fmt.Sprint(got.Header), "key-a") {
		t.Fatalf("API 密钥被转给了沙箱: %v", got.Header)
	}
	if got.Header.Get("Authorization") != "Bearer app-own-token" || got.Header.Get("X-App") != "keep-me" {
		t.Fatalf("应用自己的头被吞了: %v", got.Header)
	}

	// 2. 用 Authorization 认证：这个头就是密钥的载体，必须删。
	g.do("GET", path, "", "Authorization", "Bearer key-a", "X-App", "keep-me")
	got = cap.last()
	if got.Header.Get("Authorization") != "" || strings.Contains(fmt.Sprint(got.Header), "key-a") || got.Header.Get("X-App") != "keep-me" {
		t.Fatalf("%v", got.Header)
	}

	// 3. 令牌：服务端放进去的那一个。调用方自己带来的，不管对错，都被它顶掉。
	g.do("GET", path, "", append(keyHdr("key-a"), HeaderSecureAccess, "guess-123")...)
	if v := cap.last().Header.Values(HeaderSecureAccess); len(v) != 1 || v[0] != tok {
		t.Fatalf("令牌头: %v", v)
	}
	// 没要求访问控制的沙箱：调用方带来的令牌头也要删掉（数据面看到“已经带了令牌”会走另一条分支）。
	plain, _ := g.mkSandbox("key-a", false)
	g.do("GET", "/sandboxes/"+plain+"/proxy/80/x", "", append(keyHdr("key-a"), HeaderSecureAccess, "guess-123")...)
	if v := cap.last().Header.Values(HeaderSecureAccess); len(v) != 0 {
		t.Fatalf("令牌头不该存在: %v", v)
	}
	// 调用方看不到令牌：响应里没有。
	_, h, b := g.do("GET", path, "", keyHdr("key-a")...)
	if strings.Contains(fmt.Sprint(h), tok) || strings.Contains(string(b), tok) {
		t.Fatal("令牌回给了调用方")
	}
	// 没有 Auth 的开发模式：没有载体可删，应用的 Authorization 原样转发。
	cap2 := &capture{}
	g2 := newRig(t, func(o *Options) { o.DataPlane, o.ProxyAddress = cap2, "api.example.com:8080" })
	st, _, b := g2.do("POST", "/sandboxes", okBody)
	var cr CreateResponse
	_ = json.Unmarshal(b, &cr)
	if st != 202 {
		t.Fatal(st)
	}
	_ = g2.mem.Settle(cr.ID)
	g2.do("GET", "/sandboxes/"+cr.ID+"/proxy/80/", "", "Authorization", "Bearer something")
	if cap2.last().Header.Get("Authorization") != "Bearer something" {
		t.Fatalf("%v", cap2.last().Header)
	}
}

func TestServerProxyChecksEverythingBeforeTouchingTheDataPlane(t *testing.T) {
	g, cap, al := proxied(t)
	id, _ := g.mkSandbox("key-a", true)
	st, _, b := g.do("POST", "/sandboxes", secureBody, keyHdr("key-a")...)
	var pending CreateResponse
	_ = json.Unmarshal(b, &pending)
	if st != 202 {
		t.Fatal(st)
	}
	_, _, missing := g.do("GET", "/sandboxes/no-such-id/proxy/80/x", "", keyHdr("key-b")...)

	for _, c := range []struct {
		name, path string
		hdr        []string
		want       int
	}{
		{"没有密钥", "/sandboxes/" + id + "/proxy/80/x", nil, 401},
		{"错误的密钥", "/sandboxes/" + id + "/proxy/80/x", keyHdr("nope"), 401},
		{"别的租户", "/sandboxes/" + id + "/proxy/80/x", keyHdr("key-b"), 404},
		{"不存在的沙箱", "/sandboxes/no-such-id/proxy/80/x", keyHdr("key-a"), 404},
		{"还没 Running", "/sandboxes/" + pending.ID + "/proxy/80/x", keyHdr("key-a"), 409},
		{"端口 0", "/sandboxes/" + id + "/proxy/0/x", keyHdr("key-a"), 400},
		{"端口有前导零", "/sandboxes/" + id + "/proxy/080/x", keyHdr("key-a"), 400},
		{"端口太大", "/sandboxes/" + id + "/proxy/65536/x", keyHdr("key-a"), 400},
		{"ID 里有百分号编码（mux 认得，我们不认）", "/sandboxes/%" + fmt.Sprintf("%02x", id[0]) + id[1:] + "/proxy/80/x", keyHdr("key-a"), 404},
		{"路径不规范（..）", "/sandboxes/" + id + "/proxy/80/../x", keyHdr("key-a"), 404},
		{"路径不规范（//）", "/sandboxes/" + id + "/proxy/80//x", keyHdr("key-a"), 404},
	} {
		st, _, b := g.do("GET", c.path, "", c.hdr...)
		if st != c.want {
			t.Errorf("%s: %d %s", c.name, st, b)
		}
	}
	if cap.n() != 0 {
		t.Fatalf("被拒绝的请求到达了数据面 %d 次", cap.n())
	}
	// 别人的沙箱和不存在的沙箱，响应逐字相同（代理没有开口子）。
	_, _, other := g.do("GET", "/sandboxes/"+id+"/proxy/80/x", "", keyHdr("key-b")...)
	if strings.ReplaceAll(string(other), id, "no-such-id") != string(missing) {
		t.Fatalf("\n%s\n%s", other, missing)
	}
	// 审计里有这些被拒绝的代理请求，路由是模式，不是原始路径。
	found := false
	for _, e := range al.all() {
		if e.Route == "/sandboxes/{id}/proxy/{port}/{path...}" && e.KeyID == "b" && e.Status == 404 && e.SandboxID == id {
			found = true
		}
	}
	if !found {
		t.Fatalf("越权的代理请求要留下审计: %+v", al.all())
	}
}

func TestServerProxyIsNotSupportedWithoutADataPlane(t *testing.T) {
	g, _ := secured(t)
	id, _ := g.mkSandbox("key-a", false)
	st, _, b := g.do("GET", "/sandboxes/"+id+"/proxy/80/x", "", keyHdr("key-a")...)
	if st != 501 || parseErr(t, b).Code != CodeNotSupported {
		t.Fatalf("%d %s", st, b)
	}
	if st, _, _ := g.endpoint("key-a", id, 80, "?use_server_proxy=true"); st != 501 {
		t.Fatal(st)
	}
}

func TestProxyEndpointPointsAtTheServerItself(t *testing.T) {
	g, _, _ := proxied(t)
	id, tok := g.mkSandbox("key-a", true)
	st, ep, b := g.endpoint("key-a", id, 8080, "?use_server_proxy=true")
	if st != 200 || ep.Endpoint != "api.example.com:8080/sandboxes/"+id+"/proxy/8080" || len(ep.Headers) != 0 || strings.Contains(string(b), tok) {
		t.Fatalf("代理地址里没有令牌、没有额外的头: %d %s", st, b)
	}
	if st, _, _ := g.endpoint("key-b", id, 8080, "?use_server_proxy=true"); st != 404 {
		t.Fatal(st)
	}
	if st, _, _ := g.endpoint("key-a", id, 8080, "?use_server_proxy=maybe"); st != 400 {
		t.Fatal(st)
	}
}

func TestAccessTokenShape(t *testing.T) {
	seen := map[string]bool{}
	for range 200 {
		tok := NewAccessToken()
		rest, ok := strings.CutPrefix(tok, "osat_")
		if !ok || len(rest) != 43 { // 32 字节的 base64url，不带填充
			t.Fatalf("%q", tok)
		}
		for _, c := range rest {
			if !(c >= 'a' && c <= 'z' || c >= 'A' && c <= 'Z' || c >= '0' && c <= '9' || c == '-' || c == '_') {
				t.Fatalf("令牌里有不能放进 HTTP 头 / URL 的字符: %q", tok)
			}
		}
		if seen[tok] {
			t.Fatal("令牌重复了")
		}
		seen[tok] = true
	}
}

// certAuth 是另一种认证方式：靠传输层的客户端证书（这里用一个头来模拟），没有任何“承载密钥的请求头”。
// Principal.Credential 是空的——服务端不知道该删哪个头，但 API 密钥头仍然绝不能转给沙箱：
// 客户端可能同时带着它（SDK 总是带），而且沙箱里的程序不该看到它。
type certAuth struct{}

func (certAuth) Authenticate(r *http.Request) (Principal, error) {
	if r.Header.Get("X-Client-Cert") != "alpha" {
		return Principal{}, errf(http.StatusUnauthorized, CodeUnauthorized, "missing or invalid credentials")
	}
	return Principal{KeyID: "cert", Tenant: "alpha"}, nil
}

func TestAPIKeyHeaderIsStrippedEvenWhenTheAuthenticatorDoesNotUseIt(t *testing.T) {
	cp := &capture{}
	g, _ := secured(t, func(o *Options) { o.Auth, o.DataPlane = certAuth{}, cp })
	st, _, b := g.do("POST", "/sandboxes", okBody, "X-Client-Cert", "alpha")
	var cr CreateResponse
	_ = json.Unmarshal(b, &cr)
	if st != 202 {
		t.Fatalf("%d %s", st, b)
	}
	_ = g.mem.Settle(cr.ID)
	g.do("GET", "/sandboxes/"+cr.ID+"/proxy/80/x", "", "X-Client-Cert", "alpha", HeaderAPIKey, "leaked-key", "Authorization", "Bearer app-own")
	got := cp.last()
	if got.Header.Get(HeaderAPIKey) != "" || strings.Contains(fmt.Sprint(got.Header), "leaked-key") {
		t.Fatalf("API 密钥头被转给了沙箱: %v", got.Header)
	}
	if got.Header.Get("Authorization") != "Bearer app-own" {
		t.Fatalf("没有载体头可删的时候，应用自己的 Authorization 要原样留着: %v", got.Header)
	}
}
```

运行：

```bash
gofmt -l server/; go vet ./server/ && go test -race -count=1 -run 'ServerProxy|ProxyEndpoint' -v ./server/ 2>&1 | grep -E '^(---|ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestServerProxyRewritesTheRequestIntoTheDataPlanesURIForm (0.01s)
--- PASS: TestServerProxyNeverForwardsTheCallersCredentialsToTheSandbox (0.01s)
--- PASS: TestServerProxyChecksEverythingBeforeTouchingTheDataPlane (0.01s)
--- PASS: TestServerProxyIsNotSupportedWithoutADataPlane (0.00s)
--- PASS: TestProxyEndpointPointsAtTheServerItself (0.00s)
PASS
ok  	example.com/miniosb/server	1.052s
```

再把**真的 ingress**（`ingress.New`，uri 模式，真的 Verifier）接成数据面，后端是一个真的 HTTP 服务。假数据面证明不了“流不被缓冲”“升级能穿过去”“全双工打得开”——这些只有对着真实的反向代理才成立：

- **令牌**：不带令牌直连 ingress 是 401；通过服务端代理是 200，因为服务端替调用方出示了令牌。沙箱里的应用收到的头里没有 API 密钥、没有令牌、没有调用方伪造的令牌，应用自己的 `Authorization` 和 `X-App` 还在。
- **事件流**：后端写一个事件、`Flush`、然后**等测试放行**才写第二个。第一个事件必须在后端还没结束时到达客户端——任何一层缓冲整个响应，这里都会超时。
- **WebSocket**：没有密钥在服务端就被 401 拒绝（ingress 的请求计数是 0）；有密钥则握手、回显、再回显；会话结束后审计里是 101。
- **上游中途死掉**：后端写出 `partial` 后直接关闭连接（**不写 Content-Length，响应是分块的**）。客户端必须读到错误而不是一个“完整”的响应；审计和访问日志里都有这条请求；日志里**没有** `handler panic`。
- **全双工**：客户端边上传边收结果——先发 5 字节，收到回显，再发 5 字节，再收到回显。HTTP/1 服务器默认在第一次写响应时关掉请求体，ingress 靠 `EnableFullDuplex` 打开它，这个调用要能穿过 `recorder.Unwrap`。

**新建 `server/secure_dataplane_test.go`**

```go
package server

import (
	"bufio"
	"context"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"net/http/httptest"
	"net/url"
	"strconv"
	"strings"
	"testing"
	"time"

	"example.com/miniosb/ingress"
	"example.com/miniosb/ingress/ws"
)

// 这一组测试把真的 ingress.Proxy（uri 模式）接成数据面：服务端代理的每一个承诺——凭据不外泄、
// 令牌由服务端注入、流式不被缓冲、升级能穿过去、中途断开仍留审计——都对着真实的反向代理验证，
// 而不是对着一个只会记录请求的假对象。

type dataPlane struct {
	g       *rig
	backend *httptest.Server
	port    int
	proxy   *ingress.Proxy
	al      *auditLog
}

// withRealIngress 起一个后端（所有沙箱的所有端口都指向它），再把 ingress 接成服务端的数据面。
// Provider 按 Memory 里的记录回答，所以访问令牌和 ingress 看到的一定是服务端生成的那一个。
func withRealIngress(t *testing.T, backend http.Handler) *dataPlane {
	t.Helper()
	be := httptest.NewServer(backend)
	t.Cleanup(be.Close)
	u, _ := url.Parse(be.URL)
	port, _ := strconv.Atoi(u.Port())

	dp := &dataPlane{backend: be, port: port}
	provider := ingress.ProviderFunc(func(_ context.Context, tg ingress.Target) (*ingress.Endpoint, error) {
		dp.g.mem.mu.Lock()
		defer dp.g.mem.mu.Unlock()
		it, ok := dp.g.mem.items[tg.SandboxID]
		if !ok {
			return nil, ingress.ErrNotFound
		}
		return &ingress.Endpoint{Host: "127.0.0.1", SecureAccessToken: it.sb.SecureAccessToken}, nil
	})
	dp.proxy = ingress.New(ingress.Options{Mode: ingress.ModeURI, Provider: provider, Verifier: &ingress.Verifier{Keys: signKeys}})
	dp.g, dp.al = secured(t, func(o *Options) { o.DataPlane = dp.proxy })
	return dp
}

func (d *dataPlane) url(id, path string) string {
	return fmt.Sprintf("%s/sandboxes/%s/proxy/%d%s", d.g.srv.URL, id, d.port, path)
}

func (d *dataPlane) get(key, id, path string, hdr ...string) (*http.Response, error) {
	req, _ := http.NewRequest("GET", d.url(id, path), nil)
	if key != "" {
		req.Header.Set(HeaderAPIKey, key)
	}
	for i := 0; i+1 < len(hdr); i += 2 {
		req.Header.Set(hdr[i], hdr[i+1])
	}
	return d.g.srv.Client().Do(req)
}

func TestRealIngressAcceptsTheServersTokenAndTheSandboxNeverSeesAnyCredential(t *testing.T) {
	d := withRealIngress(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		_ = json.NewEncoder(w).Encode(map[string]any{"path": r.URL.EscapedPath(), "headers": r.Header})
	}))
	secure, tok := d.g.mkSandbox("key-a", true)
	plain, _ := d.g.mkSandbox("key-a", false)

	// 直接访问 ingress、不带令牌：401——这是“要求访问控制”的含义。通过服务端：200，因为服务端替调用方出示了令牌。
	rr := httptest.NewRecorder()
	d.proxy.ServeHTTP(rr, httptest.NewRequest("GET", fmt.Sprintf("/%s/%d/x", secure, d.port), nil))
	if rr.Code != 401 {
		t.Fatalf("没令牌直连 ingress: %d", rr.Code)
	}
	for _, id := range []string{secure, plain} {
		resp, err := d.get("key-a", id, "/echo%2Fx?q=1", HeaderSecureAccess, "forged", "Authorization", "Bearer app-token", "X-App", "1")
		if err != nil {
			t.Fatal(err)
		}
		var got struct {
			Path    string
			Headers http.Header
		}
		_ = json.NewDecoder(resp.Body).Decode(&got)
		resp.Body.Close()
		if resp.StatusCode != 200 || got.Path != "/echo%2Fx" {
			t.Fatalf("%s: %d %+v", id, resp.StatusCode, got)
		}
		all := fmt.Sprint(got.Headers)
		if strings.Contains(all, "key-a") || strings.Contains(all, tok) || strings.Contains(all, "forged") || got.Headers.Get(HeaderSecureAccess) != "" {
			t.Fatalf("沙箱里的应用看到了凭据: %v", got.Headers)
		}
		if got.Headers.Get("Authorization") != "Bearer app-token" || got.Headers.Get("X-App") != "1" {
			t.Fatalf("应用自己的头丢了: %v", got.Headers)
		}
	}
}

func TestServerProxyStreamsServerSentEventsWithoutBuffering(t *testing.T) {
	release := make(chan struct{})
	d := withRealIngress(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Content-Type", "text/event-stream")
		fmt.Fprint(w, "data: one\n\n")
		w.(http.Flusher).Flush()
		select {
		case <-release:
		case <-r.Context().Done():
			return
		}
		fmt.Fprint(w, "data: two\n\n")
	}))
	id, _ := d.g.mkSandbox("key-a", true)
	resp, err := d.get("key-a", id, "/events")
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	br := bufio.NewReader(resp.Body)
	read := func() string {
		line, err := br.ReadString('\n')
		if err != nil {
			t.Fatal(err)
		}
		br.ReadString('\n')
		return strings.TrimSpace(line)
	}
	// 第一个事件在后端还没结束时就必须到达——任何一层缓冲整个响应，这里都会超时。
	done := make(chan string, 1)
	go func() { done <- read() }()
	select {
	case got := <-done:
		if got != "data: one" {
			t.Fatal(got)
		}
	case <-time.After(5 * time.Second):
		t.Fatal("第一个事件没有及时到达：流被缓冲了")
	}
	close(release)
	if got := read(); got != "data: two" {
		t.Fatal(got)
	}
}

func TestServerProxyCarriesAWebSocketThroughTheAuditedHandlerChain(t *testing.T) {
	d := withRealIngress(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		c, err := ws.Accept(w, r, ws.AcceptOptions{})
		if err != nil {
			return
		}
		defer c.Close()
		for {
			op, m, err := c.ReadMessage()
			if err != nil {
				return
			}
			_ = c.WriteMessage(op, append([]byte("echo: "), m...))
		}
	}))
	id, _ := d.g.mkSandbox("key-a", true)
	u, _ := url.Parse(d.url(id, "/ws"))

	// 没有 API 密钥：在服务端就被拒绝，握手根本到不了数据面。
	_, _, err := ws.Dial(context.Background(), u, ws.DialOptions{Timeout: 5 * time.Second})
	if he, ok := err.(*ws.HandshakeError); !ok || he.Response == nil || he.Response.StatusCode != 401 {
		t.Fatalf("%v", err)
	}
	if n := d.proxy.Stats().Requests; n != 0 {
		t.Fatalf("未认证的请求到达了 ingress %d 次", n)
	}

	c, _, err := ws.Dial(context.Background(), u, ws.DialOptions{Header: http.Header{HeaderAPIKey: {"key-a"}}, Timeout: 5 * time.Second})
	if err != nil {
		t.Fatal(err)
	}
	defer c.Close()
	for _, msg := range []string{"hello", "world"} {
		if err := c.WriteMessage(ws.OpText, []byte(msg)); err != nil {
			t.Fatal(err)
		}
		_ = c.NetConn().SetReadDeadline(time.Now().Add(5 * time.Second))
		_, m, err := c.ReadMessage()
		if err != nil || string(m) != "echo: "+msg {
			t.Fatalf("%q %v", m, err)
		}
	}
	// 审计在请求结束时写——对一个 WebSocket 会话就是会话结束时。升级成功以后记下的是 101，而不是误记的 200。
	c.Close()
	eventually(t, "审计里有 101", func() bool {
		for _, e := range d.al.all() {
			if e.Status == 101 && e.KeyID == "a" && e.SandboxID == id {
				return true
			}
		}
		return false
	})
}

func TestAnUpstreamThatDiesMidResponseStillLeavesAnAuditRecordAndTheClientSeesTheBreak(t *testing.T) {
	// 不写 Content-Length：响应是分块的。上游中途死掉，如果代理“正常返回”，net/http 会把分块响应体干净地收尾，
	// 客户端读到的是一个看起来完整的、实际被截断的响应——这就是 http.ErrAbortHandler 存在的理由。
	d := withRealIngress(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		_, _ = w.Write([]byte("partial"))
		w.(http.Flusher).Flush()
		conn, _, _ := http.NewResponseController(w).Hijack()
		conn.Close()
	}))
	id, _ := d.g.mkSandbox("key-a", false)
	resp, err := d.get("key-a", id, "/dies")
	if err == nil {
		_, err = io.ReadAll(resp.Body)
		resp.Body.Close()
	}
	if err == nil {
		t.Fatal("响应被截断，客户端必须能看出来，而不是把半截内容当成完整响应")
	}
	eventually(t, "中止的请求也有审计", func() bool {
		for _, e := range d.al.all() {
			if e.SandboxID == id && strings.Contains(e.Route, "proxy") {
				return true
			}
		}
		return false
	})
	// 访问日志里也有；而且中止不是 panic——不能被当成程序错误记下来（带着堆栈，值班的人会被叫醒）。
	eventually(t, "中止的请求也有访问日志", func() bool { return strings.Contains(d.g.log.String(), "server: request") })
	if strings.Contains(d.g.log.String(), "handler panic") {
		t.Fatalf("中止被当成了 panic:\n%s", d.g.log.String())
	}
}

func TestServerProxyKeepsRequestAndResponseBodiesFlowingAtTheSameTime(t *testing.T) {
	// 双向流：客户端边上传边收结果。HTTP/1 的服务器默认在第一次写响应时就关掉请求体，
	// ingress 靠 ResponseController.EnableFullDuplex 把它打开——这个调用要能穿过我们这一层的 ResponseWriter（Unwrap）。
	d := withRealIngress(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		rc := http.NewResponseController(w)
		_ = rc.EnableFullDuplex()
		buf := make([]byte, 5)
		for {
			if _, err := io.ReadFull(r.Body, buf); err != nil {
				return
			}
			_, _ = w.Write(append([]byte("got:"), buf...))
			_ = rc.Flush()
		}
	}))
	id, _ := d.g.mkSandbox("key-a", false)
	pr, pw := io.Pipe()
	req, _ := http.NewRequest("POST", d.url(id, "/duplex"), pr)
	req.Header.Set(HeaderAPIKey, "key-a")
	type result struct {
		resp *http.Response
		err  error
	}
	got := make(chan result, 1)
	go func() { r, e := d.g.srv.Client().Do(req); got <- result{r, e} }()
	// 写管道要在另一个 goroutine 里：如果请求根本没发出去（路由坏了），没有人读管道，写会永远阻塞。
	writes := make(chan string, 2)
	go func() {
		for s := range writes {
			if _, err := pw.Write([]byte(s)); err != nil {
				return
			}
		}
	}()
	defer close(writes)
	defer pw.Close()
	writes <- "aaaaa"
	var res result
	select {
	case res = <-got:
	case <-time.After(5 * time.Second):
		t.Fatal("上传还没结束就应该收到响应头")
	}
	if res.err != nil {
		t.Fatal(res.err)
	}
	defer res.resp.Body.Close()
	read := func() string {
		b := make([]byte, 9)
		timer := time.AfterFunc(5*time.Second, func() { res.resp.Body.Close() }) // 读不到就别等了
		defer timer.Stop()
		if _, err := io.ReadFull(res.resp.Body, b); err != nil {
			t.Fatalf("读响应: %v", err)
		}
		return string(b)
	}
	if v := read(); v != "got:aaaaa" {
		t.Fatal(v)
	}
	writes <- "bbbbb" // 第一块响应已经收到之后，请求体必须还能继续送进去
	if v := read(); v != "got:bbbbb" {
		t.Fatal(v)
	}
}

func eventually(t *testing.T, what string, cond func() bool) {
	t.Helper()
	deadline := time.Now().Add(5 * time.Second)
	for time.Now().Before(deadline) {
		if cond() {
			return
		}
		time.Sleep(10 * time.Millisecond)
	}
	t.Fatalf("等了 5 秒：%s", what)
}
```

运行：

```bash
gofmt -l server/; go vet ./server/ && go test -race -count=3 -run 'RealIngress|StreamsServerSent|WebSocketThrough|UpstreamThatDies|BodiesFlowing' -v ./server/ 2>&1 | grep -E '^(---|ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
…（前面省略 1 行）
--- PASS: TestServerProxyStreamsServerSentEventsWithoutBuffering (0.00s)
--- PASS: TestServerProxyCarriesAWebSocketThroughTheAuditedHandlerChain (0.01s)
--- PASS: TestAnUpstreamThatDiesMidResponseStillLeavesAnAuditRecordAndTheClientSeesTheBreak (0.00s)
--- PASS: TestServerProxyKeepsRequestAndResponseBodiesFlowingAtTheSameTime (0.00s)
--- PASS: TestRealIngressAcceptsTheServersTokenAndTheSandboxNeverSeesAnyCredential (0.00s)
--- PASS: TestServerProxyStreamsServerSentEventsWithoutBuffering (0.00s)
--- PASS: TestServerProxyCarriesAWebSocketThroughTheAuditedHandlerChain (0.01s)
--- PASS: TestAnUpstreamThatDiesMidResponseStillLeavesAnAuditRecordAndTheClientSeesTheBreak (0.01s)
--- PASS: TestServerProxyKeepsRequestAndResponseBodiesFlowingAtTheSameTime (0.00s)
--- PASS: TestRealIngressAcceptsTheServersTokenAndTheSandboxNeverSeesAnyCredential (0.01s)
--- PASS: TestServerProxyStreamsServerSentEventsWithoutBuffering (0.00s)
--- PASS: TestServerProxyCarriesAWebSocketThroughTheAuditedHandlerChain (0.01s)
--- PASS: TestAnUpstreamThatDiesMidResponseStillLeavesAnAuditRecordAndTheClientSeesTheBreak (0.00s)
--- PASS: TestServerProxyKeepsRequestAndResponseBodiesFlowingAtTheSameTime (0.00s)
PASS
ok  	example.com/miniosb/server	1.143s
```

## 第 4 步：整条真实的链路

到此为止每一层都有测试，但令牌要跨三个进程边界（server → apiserver 的注解 → informer → ingress）才算真的通。O.28 的 `stack` 是整条链：HTTP 客户端 → server → `k8s.Service` → apiserver ← 控制器/调度器/kubelet（真进程）；HTTP 客户端 → ingress → 沙箱进程。这一课给它加了两个旋钮（`stackCfg`：ingress 的验签密钥、server 的选项），沙箱进程多了一个 `/headers`，把**应用实际收到的请求头**原样回显——“凭据没有漏进沙箱”靠它证明。

这是我第一次写这个端到端测试时的经历，值得说：签名链接一直 401，ingress 的回答是 `credentials required`。原因是我把签名密钥 ID 写成了 `k1`。`ingress.Sign` 把 ID 直接拼在签名的最后一位，结果签出一个 10 个字符的签名，`ValidSignature` 要求 9 个——**签得出、验不了**，比签不出更难排查。`ParseKeys` 本来就要求 ID 恰好一个字符，但 `Verifier.Keys` 是个公开字段，绕过 `ParseKeys` 塞什么都行。修了两处：`Sign` 当场拒绝放不进签名的 ID（并加了测试，包括大写字母），server 在**启动时**检查 `SignKeyID`（上一步的选项测试里有）。

**修改 `ingress/secure.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	}
	if expires.Unix() < 0 {
```

新：

```go
	}
	// key id 要放进签名的最后一位。ParseKeys 保证从命令行进来的密钥表满足这一点，但 Verifier.Keys 是个公开字段，
	// 谁都可以直接塞一个 "k1"——签出来的链接 ValidSignature 不认，这种“签得出、验不了”的链接比签不出更难排查。
	if len(keyID) != 1 || !isB36(keyID[0]) {
		return "", "", fmt.Errorf("key id %q cannot be embedded in a signature (want one character of [0-9a-z])", keyID)
	}
	if expires.Unix() < 0 {
```

**修改 `ingress/secure_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
			}
		}
	}
}
```

新：

```go
			}
		}
	}
}

func TestSigningRefusesKeyIDsThatCouldNeverBeVerified(t *testing.T) {
	// Keys 是公开字段：绕过 ParseKeys 塞进来的两字符 id，签得出链接却永远验不过——Sign 必须当场拒绝。
	v := &Verifier{Keys: map[string][]byte{"k1": []byte("0123456789abcdef0123456789abcdef"), "K": []byte("0123456789abcdef0123456789abcdef"), "": []byte("x"), "k": []byte("0123456789abcdef0123456789abcdef")}}
	exp := time.Now().Add(time.Minute)
	for _, id := range []string{"k1", "K", ""} {
		if _, _, err := v.Sign(id, "sbx", 80, exp); err == nil {
			t.Errorf("key id %q 不该能签名", id)
		}
		if _, err := v.SignedPath(id, "sbx", 80, exp); err == nil {
			t.Errorf("SignedPath %q", id)
		}
		if _, err := v.SignedHost(id, "sbx", 80, exp); err == nil {
			t.Errorf("SignedHost %q", id)
		}
	}
	e, sig, err := v.Sign("k", "sbx", 80, exp)
	if err != nil || !ValidSignature(sig) || e == "" {
		t.Fatalf("%q %q %v", e, sig, err)
	}
}
```

**修改 `server/k8s/e2e_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
			mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) { fmt.Fprintf(w, "hello from %s %s", name, r.URL.Path) })
			if err := http.ListenAndServe(addr, mux); err != nil {
```

新：

```go
			mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) { fmt.Fprintf(w, "hello from %s %s", name, r.URL.Path) })
			// /headers 把沙箱里的应用实际收到的请求头原样回显：O.30 靠它证明凭据没有漏进沙箱。
			mux.HandleFunc("/headers", func(w http.ResponseWriter, r *http.Request) {
				_ = json.NewEncoder(w).Encode(map[string]any{"path": r.URL.EscapedPath(), "headers": r.Header})
			})
			if err := http.ListenAndServe(addr, mux); err != nil {
```

旧：

```go
	ingress *httptest.Server
}

func newStack(t *testing.T) *stack {
	t.Helper()
	e := kubetest.New(t, 0, core.NodeResource, core.PodResource, core.LeaseResource, core.BatchSandboxResource, core.PoolResource)
```

新：

```go
	ingress *httptest.Server
	proxy   *ingress.Proxy
}

// stackCfg 让个别测试改动链路的某一环：ingress 的验签密钥、server 的选项（认证、签名、数据面……）。
type stackCfg struct {
	verifier *ingress.Verifier
	server   func(*server.Options, *ingress.Proxy)
}

func newStack(t *testing.T, mods ...func(*stackCfg)) *stack {
	t.Helper()
	var cfg stackCfg
	for _, m := range mods {
		m(&cfg)
	}
	e := kubetest.New(t, 0, core.NodeResource, core.PodResource, core.LeaseResource, core.BatchSandboxResource, core.PoolResource)
```

旧：

```go

	px := ingress.New(ingress.Options{Mode: ingress.ModeURI, Provider: prov})
	ing := httptest.NewServer(px)
```

新：

```go

	px := ingress.New(ingress.Options{Mode: ingress.ModeURI, Provider: prov, Verifier: cfg.verifier})
	ing := httptest.NewServer(px)
```

旧：

```go
	}
	h, err := server.NewHandler(svc, server.Options{RouteMode: server.RouteURI, Address: strings.TrimPrefix(ing.URL, "http://")})
	if err != nil {
```

新：

```go
	}
	sopt := server.Options{RouteMode: server.RouteURI, Address: strings.TrimPrefix(ing.URL, "http://")}
	if cfg.server != nil {
		cfg.server(&sopt, px)
	}
	h, err := server.NewHandler(svc, sopt)
	if err != nil {
```

旧：

```go
	t.Cleanup(api.Close)
	return &stack{t: t, env: e, api: api, ingress: ing}
}
```

新：

```go
	t.Cleanup(api.Close)
	return &stack{t: t, env: e, api: api, ingress: ing, proxy: px}
}
```

**新建 `server/k8s/secure_e2e_test.go`**

```go
package k8s

import (
	"bytes"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"os"
	"strings"
	"testing"
	"time"

	"example.com/miniosb/ingress"
	"example.com/miniosb/server"
	"example.com/miniosb/server/auth"
)

var e2eSignKeys = map[string][]byte{"k": []byte("0123456789abcdef0123456789abcdef")}

// twoTenants 造一个密钥库：key-a 属于租户 alpha，key-b 属于租户 beta。
func twoTenants(t *testing.T) (*auth.Store, map[string]string) {
	t.Helper()
	secrets := map[string]string{}
	var es []auth.Entry
	for _, k := range []struct{ id, tenant string }{{"alpha-ci", "alpha"}, {"beta-ci", "beta"}} {
		sec, h, err := auth.Generate(nil)
		if err != nil {
			t.Fatal(err)
		}
		secrets[k.tenant] = sec
		es = append(es, auth.Entry{ID: k.id, Tenant: k.tenant, SHA256: h})
	}
	b, _ := json.Marshal(map[string]any{"keys": es})
	st, err := auth.Load(bytes.NewReader(b), auth.Options{})
	if err != nil {
		t.Fatal(err)
	}
	return st, secrets
}

// secureStack：ingress 能验签；server 要求认证、能签名、并且把同一个 ingress 当作服务端代理的数据面。
// ProxyAddress 在生产里是 API 对外的地址；测试里 API 的端口要等服务起来才知道，所以只检查路径部分，
// 请求直接打到 s.api.URL。
func secureStack(t *testing.T) (*stack, map[string]string) {
	t.Helper()
	store, secrets := twoTenants(t)
	s := newStack(t, func(c *stackCfg) {
		c.verifier = &ingress.Verifier{Keys: e2eSignKeys}
		c.server = func(o *server.Options, px *ingress.Proxy) {
			o.Auth = store
			o.Signer, o.SignKeyID = &ingress.Verifier{Keys: e2eSignKeys}, "k"
			o.DataPlane, o.ProxyAddress = px, "api.example.com:8080"
		}
	})
	return s, secrets
}

// as 以某个租户的密钥调用 API。
func (s *stack) as(key, method, path, body string, hdr ...string) (int, http.Header, []byte) {
	s.t.Helper()
	req, _ := http.NewRequest(method, s.api.URL+path, strings.NewReader(body))
	if body != "" {
		req.Header.Set("Content-Type", "application/json")
	}
	if key != "" {
		req.Header.Set(auth.HeaderAPIKey, key)
	}
	for i := 0; i+1 < len(hdr); i += 2 {
		req.Header.Set(hdr[i], hdr[i+1])
	}
	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		s.t.Fatal(err)
	}
	defer resp.Body.Close()
	b, _ := io.ReadAll(resp.Body)
	return resp.StatusCode, resp.Header, b
}

func (s *stack) createAs(key string, entry []string, extra string) server.CreateResponse {
	s.t.Helper()
	code, _, b := s.as(key, "POST", "/sandboxes", s.createBody(entry, extra))
	if code != 202 {
		s.t.Fatalf("创建: %d %s", code, b)
	}
	var cr server.CreateResponse
	_ = json.Unmarshal(b, &cr)
	return cr
}

func (s *stack) runningAs(key, id string) {
	s.t.Helper()
	eventually(s.t, "沙箱 Running", func() bool {
		code, _, b := s.as(key, "GET", "/sandboxes/"+id, "")
		var sb server.Sandbox
		_ = json.Unmarshal(b, &sb)
		return code == 200 && sb.Status.State == server.StateRunning
	})
}

func (s *stack) endpointAs(key, id string, port int, query string) (int, server.Endpoint, []byte) {
	s.t.Helper()
	code, _, b := s.as(key, "GET", fmt.Sprintf("/sandboxes/%s/endpoints/%d%s", id, port, query), "")
	var ep server.Endpoint
	if code == 200 {
		if err := json.Unmarshal(b, &ep); err != nil {
			s.t.Fatal(err)
		}
	}
	return code, ep, b
}

// fetch 发 GET；hdr 成对。返回状态码和响应体。
func fetch(t *testing.T, url string, hdr ...string) (int, string) {
	t.Helper()
	req, _ := http.NewRequest("GET", url, nil)
	for i := 0; i+1 < len(hdr); i += 2 {
		req.Header.Set(hdr[i], hdr[i+1])
	}
	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		return 0, err.Error()
	}
	defer resp.Body.Close()
	b, _ := io.ReadAll(resp.Body)
	return resp.StatusCode, string(b)
}

func TestEndToEndSecureAccessWithTokenSignedLinkAndServerProxy(t *testing.T) {
	s, sec := secureStack(t)
	a, b := sec["alpha"], sec["beta"]
	port := freePort(t)
	entry := []string{os.Args[0], fmt.Sprintf("-k8s.serve=127.0.0.1:%d", port)}

	cr := s.createAs(a, entry, `,"secureAccess":true`)
	if !cr.SecureAccess {
		t.Fatalf("%+v", cr)
	}
	s.runningAs(a, cr.ID)

	// ---- 1. 令牌：端点 API 把头交给属主；没有令牌的直连 ingress 一律 401 ----
	code, ep, body := s.endpointAs(a, cr.ID, port, "")
	tok := ep.Headers[server.HeaderSecureAccess]
	if code != 200 || tok == "" || !strings.HasPrefix(tok, "osat_") {
		t.Fatalf("%d %s", code, body)
	}
	url := "http://" + ep.Endpoint
	eventually(t, "带令牌能访问到沙箱", func() bool { c, _ := fetch(t, url+"/hello", server.HeaderSecureAccess, tok); return c == 200 })
	if c, _ := fetch(t, url+"/hello"); c != 401 {
		t.Fatalf("没有令牌: %d", c)
	}
	if c, _ := fetch(t, url+"/hello", server.HeaderSecureAccess, tok[:len(tok)-1]+"x"); c != 401 {
		t.Fatalf("差一个字符的令牌: %d", c)
	}
	// 另一个租户问同一个沙箱的端点：404，响应里没有令牌。
	if code, _, b2 := s.as(b, "GET", fmt.Sprintf("/sandboxes/%s/endpoints/%d", cr.ID, port), ""); code != 404 || strings.Contains(string(b2), tok) {
		t.Fatalf("%d %s", code, b2)
	}
	// 沙箱里的应用看不到令牌。
	c, echoed := fetch(t, url+"/headers", server.HeaderSecureAccess, tok)
	if c != 200 || strings.Contains(echoed, tok) || strings.Contains(strings.ToLower(echoed), "secure-access") {
		t.Fatalf("应用看到了令牌: %d %s", c, echoed)
	}

	// ---- 2. 签名链接：不带令牌，链接本身就是凭据 ----
	code, signed, body := s.endpointAs(a, cr.ID, port, fmt.Sprintf("?expires=%d", time.Now().Add(time.Minute).Unix()))
	if code != 200 || strings.Contains(string(body), tok) || len(signed.Headers) != 0 {
		t.Fatalf("%d %s", code, body)
	}
	if c, got := fetch(t, "http://"+signed.Endpoint+"/hello"); c != 200 || !strings.HasPrefix(got, "hello from "+cr.ID+"-0 /hello") {
		t.Fatalf("签名链接: %d %q", c, got)
	}
	// 路径里的签名被篡改一个字符 → 401；链接发给别的端口 → 401（签名绑定了端口）。
	pre := signed.Endpoint
	bad := pre[:len(pre)-1] + map[bool]string{true: "a", false: "b"}[pre[len(pre)-1] != 'a']
	if c, _ := fetch(t, "http://"+bad+"/hello"); c != 401 {
		t.Fatalf("篡改的签名: %d", c)
	}
	// 签名链接的路径后缀仍然原样转给应用（含转义）。
	if c, got := fetch(t, "http://"+signed.Endpoint+"/headers"); c != 200 || !strings.Contains(got, `"path":"/headers"`) {
		t.Fatalf("%d %s", c, got)
	}
	// 过期：2 秒后到期的链接，现在能用，过了之后 401。
	_, shortLived, _ := s.endpointAs(a, cr.ID, port, fmt.Sprintf("?expires=%d", time.Now().Unix()+2))
	if c, _ := fetch(t, "http://"+shortLived.Endpoint+"/hello"); c != 200 {
		t.Fatalf("刚签出来的链接: %d", c)
	}
	time.Sleep(3 * time.Second)
	if c, _ := fetch(t, "http://"+shortLived.Endpoint+"/hello"); c != 401 {
		t.Fatalf("过期的链接: %d", c)
	}

	// ---- 3. 服务端代理：调用方只需要 API 密钥 ----
	code, px, body := s.endpointAs(a, cr.ID, port, "?use_server_proxy=true")
	wantPath := fmt.Sprintf("/sandboxes/%s/proxy/%d", cr.ID, port)
	if code != 200 || px.Endpoint != "api.example.com:8080"+wantPath {
		t.Fatalf("%d %s", code, body)
	}
	if c, got := fetch(t, s.api.URL+wantPath+"/hello", auth.HeaderAPIKey, a); c != 200 || !strings.HasPrefix(got, "hello from "+cr.ID+"-0 /hello") {
		t.Fatalf("经服务端代理: %d %q", c, got)
	}
	c, echoed = fetch(t, s.api.URL+wantPath+"/headers", auth.HeaderAPIKey, a, "Authorization", "Bearer app-own")
	if c != 200 || strings.Contains(echoed, a) || strings.Contains(echoed, tok) || !strings.Contains(echoed, "Bearer app-own") {
		t.Fatalf("API 密钥或令牌漏进了沙箱 / 应用自己的头丢了: %d %s", c, echoed)
	}
	// 没有密钥 401；别的租户 404；不认识的路径下根本不会到数据面。
	if c, _ := fetch(t, s.api.URL+wantPath+"/hello"); c != 401 {
		t.Fatalf("%d", c)
	}
	if c, _ := fetch(t, s.api.URL+wantPath+"/hello", auth.HeaderAPIKey, b); c != 404 {
		t.Fatalf("%d", c)
	}
	// 带着令牌打服务端代理也没用（令牌不是 API 密钥）。
	if c, _ := fetch(t, s.api.URL+wantPath+"/hello", server.HeaderSecureAccess, tok); c != 401 {
		t.Fatalf("%d", c)
	}
}

func TestEndToEndSandboxesWithoutSecureAccessStayOpenAtTheIngress(t *testing.T) {
	s, sec := secureStack(t)
	a := sec["alpha"]
	port := freePort(t)
	cr := s.createAs(a, []string{os.Args[0], fmt.Sprintf("-k8s.serve=127.0.0.1:%d", port)}, "")
	if cr.SecureAccess {
		t.Fatalf("%+v", cr)
	}
	s.runningAs(a, cr.ID)
	code, ep, body := s.endpointAs(a, cr.ID, port, "")
	if code != 200 || len(ep.Headers) != 0 {
		t.Fatalf("没开访问控制的沙箱不该有令牌头: %d %s", code, body)
	}
	eventually(t, "无令牌可访问", func() bool { c, _ := fetch(t, "http://"+ep.Endpoint+"/hello"); return c == 200 })
	// 对这样的沙箱要签名链接是个错误，而不是悄悄给一个没有意义的签名。
	if code, _, b := s.as(a, "GET", fmt.Sprintf("/sandboxes/%s/endpoints/%d?expires=%d", cr.ID, port, time.Now().Unix()+60), ""); code != 400 {
		t.Fatalf("%d %s", code, b)
	}
	// 服务端代理对它同样可用，而且应用收到的头里没有令牌头。
	c, echoed := fetch(t, s.api.URL+fmt.Sprintf("/sandboxes/%s/proxy/%d/headers", cr.ID, port), auth.HeaderAPIKey, a)
	if c != 200 || strings.Contains(strings.ToLower(echoed), "secure-access") {
		t.Fatalf("%d %s", c, echoed)
	}
}

// 两边各写一份的字符串迟早漂移：k8s 实现把令牌写进哪个注解，必须正好是 ingress 读的那个。
// 漂移的后果是静默的——ingress 读不到令牌，就当这个沙箱不要求访问控制，对所有人敞开。
func TestTheTokenAnnotationIsTheOneIngressReads(t *testing.T) {
	if AnnSecureToken != ingress.AnnotationAccessToken {
		t.Fatalf("%q != %q", AnnSecureToken, ingress.AnnotationAccessToken)
	}
}
```

运行：

```bash
gofmt -l . ; go vet ./... && go test -race -count=1 ./ingress/ 2>&1 | tail -3 && go test -race -count=1 -run 'EndToEndSecure|EndToEndSandboxesWithout|TokenAnnotation' -v ./server/k8s/ 2>&1 | grep -E '^(---|ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/ingress	7.410s
--- PASS: TestEndToEndSecureAccessWithTokenSignedLinkAndServerProxy (3.08s)
--- PASS: TestEndToEndSandboxesWithoutSecureAccessStayOpenAtTheIngress (0.05s)
--- PASS: TestTheTokenAnnotationIsTheOneIngressReads (0.00s)
PASS
ok  	example.com/miniosb/server/k8s	4.149s
```

这个测试里的东西全是真的：两个租户的密钥（`auth.Generate` + `auth.Load`）、真的 ingress 验签、真的 kubelet 起的沙箱进程。依次验证：

1. **令牌**：端点接口给属主一个 `osat_` 开头的令牌头；不带令牌 401、差一个字符 401、带对 200；另一个租户问端点 404 且响应里没有令牌；`/headers` 的回显里没有令牌。
2. **签名链接**：链接里没有令牌、也没有额外的头；直接访问 200，路径后缀原样到达应用；篡改签名的最后一个字符 401；一个 2 秒后到期的链接，现在 200，3 秒后 401。
3. **服务端代理**：只带 API 密钥就能访问，回显里没有 API 密钥、没有令牌，应用自己的 `Authorization` 还在；不带密钥 401、别的租户 404、拿着令牌（不是 API 密钥）打代理也是 401。
4. **没开访问控制的沙箱**：ingress 不要凭据，端点没有令牌头，要签名链接是 400，服务端代理照常工作且应用收不到令牌头。

另有一条直接的对照：`k8s.AnnSecureToken == ingress.AnnotationAccessToken`。e2e 其实也会抓到它（注解名对不上，ingress 就当沙箱是开放的，“不带令牌 401”那一条会变成 200），但一个直接的失败信息比一个“401 变成了 200”好找得多。

> ProxyAddress 在生产里是 API 对外的地址。测试里 API 的端口要等服务起来才知道，所以只检查路径部分，请求直接打到测试服务器上。
> 

## 第 5 步：装进 `cmd/server`

四个新旗标：

- `-require-secure-access`：每个新沙箱都要求访问令牌。
- `-sign-keys-file`：签名密钥文件，内容和 ingress 的 `-keys` 同样的写法（`a=BASE64,b=BASE64`）。**密钥从文件读，不从命令行读**——命令行对同一台机器上的所有用户都可见（`ps`、`/proc/<pid>/cmdline`）。文件权限必须是只有属主能读（组或其他人可读就**拒绝启动**，而不是打一行警告）；错误信息里不含密钥内容。
- `-sign-key-id`：用哪把签。文件里只有一把时可省略；指定的不在文件里就退出。
- `-max-signed-ttl`：签名链接最长能活多久。

数据面（`DataPlane`）这一课不接进二进制：`cmd/server` 还是内存运行时，没有 ingress 可转发。整合在最后一课。

**新建 `cmd/server/signing.go`**

```go
package main

import (
	"fmt"
	"os"
	"sort"
	"strings"

	"example.com/miniosb/ingress"
)

// loadSigner 读签名密钥文件（内容是 ingress 的 -keys 同样的写法："a=BASE64,b=BASE64"），
// 返回签名器和签发用的密钥 ID。
//
// 密钥从文件读，不从命令行参数读：命令行对同一台机器上的所有用户都可见（ps、/proc/<pid>/cmdline）。
// 文件必须是 0600 之类的“只有属主能读”的权限——组或其他人可读就拒绝启动，而不是只打一行警告。
func loadSigner(path, keyID string) (*ingress.Verifier, string, error) {
	st, err := os.Stat(path)
	if err != nil {
		return nil, "", err
	}
	if st.Mode().Perm()&0o077 != 0 {
		return nil, "", fmt.Errorf("sign keys file %s is accessible by group/others (mode %o); chmod 600 it", path, st.Mode().Perm())
	}
	raw, err := os.ReadFile(path)
	if err != nil {
		return nil, "", err
	}
	keys, err := ingress.ParseKeys(strings.TrimSpace(string(raw)))
	if err != nil {
		return nil, "", fmt.Errorf("sign keys file %s: %w", path, err) // ParseKeys 的错误不含密钥内容
	}
	if keyID == "" {
		if len(keys) != 1 {
			return nil, "", fmt.Errorf("%d keys in %s: say which one signs with -sign-key-id", len(keys), path)
		}
		for id := range keys {
			keyID = id
		}
	}
	if _, ok := keys[keyID]; !ok {
		ids := make([]string, 0, len(keys))
		for id := range keys {
			ids = append(ids, id)
		}
		sort.Strings(ids)
		return nil, "", fmt.Errorf("-sign-key-id %q is not in %s (have: %s)", keyID, path, strings.Join(ids, ","))
	}
	return &ingress.Verifier{Keys: keys}, keyID, nil
}
```

**新建 `cmd/server/signing_test.go`**

```go
package main

import (
	"os"
	"path/filepath"
	"strings"
	"testing"
	"time"
)

func keyFile(t *testing.T, content string, mode os.FileMode) string {
	t.Helper()
	p := filepath.Join(t.TempDir(), "sign.keys")
	if err := os.WriteFile(p, []byte(content), mode); err != nil {
		t.Fatal(err)
	}
	if err := os.Chmod(p, mode); err != nil { // umask 可能改过
		t.Fatal(err)
	}
	return p
}

const secretB64 = "MDEyMzQ1Njc4OWFiY2RlZjAxMjM0NTY3ODlhYmNkZWY=" // 32 字节

func TestLoadSignerHappyPathAndTheSingleKeyDefault(t *testing.T) {
	v, id, err := loadSigner(keyFile(t, "a="+secretB64+"\n", 0o600), "")
	if err != nil || id != "a" {
		t.Fatalf("%v %q", err, id)
	}
	// 拿到的签名器真的能签、能验。
	exp, sig, err := v.Sign(id, "sbx", 80, time.Now().Add(time.Minute))
	if err != nil {
		t.Fatal(err)
	}
	if err := v.Verify("sbx", 80, exp, sig); err != nil {
		t.Fatal(err)
	}
	// 0400 也行（只读更严）。
	if _, _, err := loadSigner(keyFile(t, "a="+secretB64, 0o400), "a"); err != nil {
		t.Fatal(err)
	}
}

func TestLoadSignerRefusesBadConfigurationsWithoutLeakingTheSecret(t *testing.T) {
	two := "a=" + secretB64 + ",b=" + secretB64
	for name, c := range map[string]struct {
		path string
		id   string
		want string
	}{
		"组可读":       {keyFile(t, "a="+secretB64, 0o640), "a", "accessible by group/others"},
		"其他人可读":     {keyFile(t, "a="+secretB64, 0o604), "a", "accessible by group/others"},
		"不存在":       {filepath.Join(t.TempDir(), "nope"), "a", "no such file"},
		"两把钥匙不指定":   {keyFile(t, two, 0o600), "", "say which one signs"},
		"指定的不在里面":   {keyFile(t, two, 0o600), "z", "not in"},
		"两字符的 id":   {keyFile(t, "ab="+secretB64, 0o600), "ab", "exactly one character"},
		"base64 坏了": {keyFile(t, "a=!!!notbase64!!!", 0o600), "a", "decode secret"},
		"空文件":       {keyFile(t, " \n", 0o600), "a", "empty keys"},
	} {
		_, _, err := loadSigner(c.path, c.id)
		if err == nil || !strings.Contains(err.Error(), c.want) {
			t.Errorf("%s: %v", name, err)
			continue
		}
		if strings.Contains(err.Error(), secretB64) || strings.Contains(err.Error(), "notbase64") {
			t.Errorf("%s: 错误信息里有密钥内容: %v", name, err)
		}
	}
}
```

**修改 `cmd/server/main.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	auditPath := flag.String("audit-log", "", "审计日志文件（JSON 行，追加写，权限 0600）；不给 = 写到标准错误")
	flag.Parse()
```

新：

```go
	auditPath := flag.String("audit-log", "", "审计日志文件（JSON 行，追加写，权限 0600）；不给 = 写到标准错误")
	requireSecure := flag.Bool("require-secure-access", false, "所有新沙箱都要求访问令牌：创建请求省略 secureAccess 时按 true 处理，显式写 false 会被拒绝")
	signKeys := flag.String("sign-keys-file", "", "签名密钥文件（内容同 ingress 的 -keys：a=BASE64,b=BASE64；权限必须是 0600）。给了才支持 endpoint 接口的 ?expires= 签名链接")
	signKeyID := flag.String("sign-key-id", "", "签发时用哪个密钥（一个字符）。密钥文件里只有一把时可省略")
	maxSigned := flag.Duration("max-signed-ttl", time.Hour, "签名链接最长能活多久（从现在算起）。链接里的 MAC 只有 32 位，别开得太大")
	flag.Parse()
```

旧：

```go
		Logger:    logger,
	}
```

新：

```go
		Logger:    logger,
	}
	opt.Limits.RequireSecureAccess = *requireSecure
	if *signKeys != "" {
		v, id, err := loadSigner(*signKeys, *signKeyID)
		if err != nil {
			log.Fatal(err)
		}
		opt.Signer, opt.SignKeyID, opt.MaxSignedTTL = v, id, *maxSigned
		logger.Info("server: signed endpoints enabled", "key_id", id, "max_ttl", *maxSigned)
	}
```

运行：

```bash
gofmt -l cmd/ server/; go build ./... && go vet ./cmd/... && go test -race -count=1 ./cmd/server/ 2>&1 | tail -3
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/cmd/server	1.021s
```

### 跑起来看

脚本启动**真正的 server 二进制**（强制访问控制、签名密钥文件、10 分钟的签名上限），先展示权限不对的密钥文件会被拒绝；然后：省略 `secureAccess` 的创建响应里它是 `true`，显式写 `false` 是 400；属主拿到令牌头（脚本把令牌打码），别的租户 404；签名链接的路径里是 `过期时间/签名`；各种非法的 `expires` 都是 400；`use_server_proxy` 在没接数据面的进程里是 501。

**新建 `demo/secure-demo.sh`**

```bash
#!/usr/bin/env bash
# 演示（O.30）：真正的 server 二进制要求访问控制、签发签名链接；用 curl 逐条验证。
set -euo pipefail
cd "$(dirname "$0")/.."
W=$(mktemp -d)
go build -o $W/server ./cmd/server
go build -o $W/apikey ./cmd/apikey

A=$($W/apikey -id alpha-ci -tenant alpha 2>/dev/null); B=$($W/apikey -id beta-prod -tenant beta 2>/dev/null)
KA=$(echo "$A" | sed -n 1p); KB=$(echo "$B" | sed -n 1p)
echo "{\"keys\":[$(echo "$A" | sed -n 2p),$(echo "$B" | sed -n 2p)]}" > $W/keys.json

echo "== 签名密钥文件的权限：组可读就拒绝启动（密钥不进命令行，也不能被同机的别人读到）"
echo "k=$(head -c 32 /dev/urandom | base64)" > $W/sign.keys
chmod 640 $W/sign.keys
($W/server -addr 127.0.0.1:0 -api-keys $W/keys.json -sign-keys-file $W/sign.keys 2>&1 || true) | head -1 | sed 's/^[0-9\/: ]*//; s#'$W'#$W#'
chmod 600 $W/sign.keys

PORT=$((20000 + RANDOM % 20000))
$W/server -addr 127.0.0.1:$PORT -ingress-address ingress.example.com:8080 -route-mode uri -tick 200ms \
  -api-keys $W/keys.json -require-secure-access -sign-keys-file $W/sign.keys -max-signed-ttl 10m 2>/dev/null &
PID=$!
trap 'kill $PID 2>/dev/null || true; rm -rf $W' EXIT
for _ in $(seq 1 50); do curl -sf "127.0.0.1:$PORT/health" >/dev/null && break || sleep 0.1; done
H=127.0.0.1:$PORT
base='"image":{"uri":"python:3.11"},"entrypoint":["python","-m","http.server"],"resourceLimits":{"cpu":"500m","memory":"512Mi"},"timeout":3600'
# call <密钥> <方法> <路径> [curl 参数...]：打印 HTTP 状态码，响应体存在 $W/body
call() { local key=$1 m=$2 p=$3; shift 3; curl -s -o $W/body -w '%{http_code}' -X "$m" -H "OPEN-SANDBOX-API-KEY: $key" -H 'Content-Type: application/json' "$@" "$H$p"; }
mask() { sed -E 's/osat_[A-Za-z0-9_-]+/osat_<令牌>/g'; }

echo "== 这台服务器要求访问控制：省略 secureAccess = 开；显式关 = 400"
echo -n "  省略: "; call $KA POST /sandboxes -d "{$base}"; echo -n "  secureAccess="; jq -c .secureAccess $W/body
ID=$(jq -r .id $W/body)
echo -n "  显式 false: "; call $KA POST /sandboxes -d "{$base,\"secureAccess\":false}"; echo; jq -r .message $W/body | sed 's/^/    /'
sleep 1

ep() { call "$KEY" GET "/sandboxes/$ID/endpoints/8080$1"; }
echo "== 端点：属主拿到令牌头，别的租户 404（响应里没有令牌）"
KEY=$KA; echo -n "  属主: "; ep ""; echo; mask < $W/body | jq -c . | sed 's/^/    /'
KEY=$KB; echo -n "  别的租户: "; ep ""; echo; cat $W/body | sed 's/^/    /'
KEY=$KA
echo "== 签名链接：路径里是 过期时间/签名，没有令牌"
NOW=$(date +%s)
echo -n "  "; ep "?expires=$((NOW+300))"; echo; jq -r .endpoint $W/body | awk -F/ '{printf "    %s/<id>/<端口>/%s/%s\n", $1, $(NF-1), $NF}'; jq -c 'keys' $W/body | sed 's/^/    响应里的字段: /'
echo "== 签名链接的规则（都是 400，除了最后一行）"
echo -n "  过去: ";               ep "?expires=$((NOW-1))"; echo
echo -n "  超过上限(10m): ";       ep "?expires=$((NOW+3600))"; echo
echo -n "  int64 最大值: ";        ep "?expires=9223372036854775807"; echo
echo -n "  写了两次: ";            ep "?expires=$((NOW+60))&expires=$((NOW+61))"; echo
echo -n "  +号: ";                 ep "?expires=%2B$((NOW+60))"; echo
echo -n "  同时要服务端代理: ";     ep "?expires=$((NOW+60))&use_server_proxy=true"; echo
echo -n "  服务端代理（本进程没接数据面，501）: "; ep "?use_server_proxy=true"; echo
```

运行：

```bash
bash demo/secure-demo.sh 2>&1 | grep -v '^$'
```

你应该看到（节选，时间/数字会略有出入）：

```
== 签名密钥文件的权限：组可读就拒绝启动（密钥不进命令行，也不能被同机的别人读到）
sign keys file $W/sign.keys is accessible by group/others (mode 640); chmod 600 it
== 这台服务器要求访问控制：省略 secureAccess = 开；显式关 = 400
  省略: 202  secureAccess=true
  显式 false: 400
    secureAccess cannot be false: this server requires access control on every sandbox
== 端点：属主拿到令牌头，别的租户 404（响应里没有令牌）
  属主: 200
    {"endpoint":"ingress.example.com:8080/c917f6a4-b441-4f08-ac44-a89c18789ace/8080","headers":{"Opensandbox-Secure-Access":"osat_<令牌>"}}
  别的租户: 404
    {"code":"SANDBOX::NOT_FOUND","message":"sandbox \"c917f6a4-b441-4f08-ac44-a89c18789ace\" not found"}
== 签名链接：路径里是 过期时间/签名，没有令牌
  200
    ingress.example.com:8080/<id>/<端口>/tndzoc/1ecc2354k
    响应里的字段: ["endpoint"]
== 签名链接的规则（都是 400，除了最后一行）
  过去: 400
  超过上限(10m): 400
  int64 最大值: 400
  写了两次: 400
  +号: 400
  同时要服务端代理: 400
  服务端代理（本进程没接数据面，501）: 501
```

## 第 6 步：重复运行与竞态

流式、升级、全双工、真进程、真时钟（过期的链接要等 3 秒）——最怕十次里出一次。

运行：

```bash
go test -race -count=5 ./server/... 2>&1 | tail -8
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/server	3.393s
ok  	example.com/miniosb/server/audit	1.019s
ok  	example.com/miniosb/server/auth	1.678s
ok  	example.com/miniosb/server/k8s	35.780s
ok  	example.com/miniosb/server/quota	1.073s
?   	example.com/miniosb/server/servertest	[no test files]
```

## 第 7 步：变异验证

80 个变异，每个拆掉一条保护，要求测试变红（必须是真正的 `--- FAIL` 或 panic，编译失败不算）。`try` 是“必须被抓住”，`survives` 是“已知抓不住，并且应该抓不住”。按保护的内容分：

- **令牌**：前缀、熵、字符集、头名的规范写法、与 ingress/auth 常量的一致；
- **签名链接**：没开访问控制也给签名、过期边界差一（`<=` 与 `<`）、上限边界差一（两个方向）、不设上限、用 `time.Duration` 乘法代替整数比较（int64 最大值会回绕）、三种路由模式各自的形态、签名绑错端口/沙箱、地址里夹带令牌；
- **服务端代理**：没有数据面、端口校验、Running、转义的段、补斜杠、`%2F` 的保留、API 密钥头与认证载体头的转发、无条件吞掉应用自己的 `Authorization`、客户端令牌头的清除、令牌的注入；
- **端点接口**：`expires` 与代理同用、没有 Signer、重复参数、前导零、非数字、没有数据面、Running、代理地址里的令牌；
- **开关**：创建/读取是否报告、操作员强制的每个分支；
- **存储**：Memory 与 Kubernetes 是否生成令牌、是否所有沙箱同一个、注解的读写、注解名；
- **穿过代理的 ResponseWriter**：Hijack、101、Unwrap、中止的审计与不被当成 panic、中止被吞掉；
- **启动期校验**、**认证载体**、**`ingress.Sign` 的密钥 ID**、**密钥文件的权限与选择**。

### 四个“预期存活”的变异，和为什么不该写测试去抓它们

- **`ParseInt` 的错误被忽略。** `validExpires` 已经保证只有数字；溢出的值（`9223372036854775808`）经 `ParseInt` 出错后得到 0 或最大值，最大值会被上限检查拒绝。两道防线挡同一件事，拆掉后一道，结果仍是 400。
- **`recorder` 自己的 `Flush`。** `http.NewResponseController` 先找 `Flusher`，没有就沿 `Unwrap` 找底层的——删掉我们这一层的 `Flush`，流式响应照样刷新，只是少了一次“标记已写出”的记录，而默认状态码本来就是 200。（`Unwrap` 和 `Hijack` 则**不能**删：前者让全双工打不开，后者让升级的会话在审计里记成 200——这两个都被抓住了。）
- **`Signer` 没给 `SignKeyID` 的单独检查。** 后面“恰好一个字符”的检查同样会拒绝空串。保留单独的一条只是为了错误信息更明白（“需要 SignKeyID”比“必须是一个字符”好懂）。
- **签名密钥文件的内容不 `TrimSpace`。** `ingress.ParseKeys` 自己会去掉每一段的空白。

### 这一轮里，测试套件的洞是怎么被找出来的

先于运行，逐个问“哪个测试会抓住它”，答不上来的就是洞。这样补上的：

- **端点响应里有一个值为空的令牌头**（`Headers: {"Opensandbox-Secure-Access": ""}`）——原来的断言是“头的值不等于令牌”，空串满足它。改成断言头**不存在**。
- **`expires=+<未来的时间>`**：`strconv.ParseInt` 认加号，`validExpires` 的“全是数字”检查是唯一挡住它的地方，而“不是数字”的用例（`tomorrow`）被 `ParseInt` 自己挡住了，不会让这道检查变红。
- **上游中途断开，响应带 `Content-Length`**：net/http 对“写得比声明的少”的响应会关连接，客户端无论如何都看得到错误，所以“中止被吞掉”的变异抓不住。必须用**分块**响应才能区分“干净地收尾”和“被截断”。
- **全双工**：普通请求和 SSE 都不需要请求体在响应开始后继续可读，`Unwrap` 删掉没有任何测试变红——直到加了一个边上传边收结果的测试。
- **令牌注解名**：k8s 实现和 ingress 各写一份字符串，加了一条直接的对照。

### 变异测试本身抓到的一个真实的洞

**`API 密钥头照样转给沙箱`** 存活了。代理里有两处删除：无条件的 `Del(HeaderAPIKey)`，和按 `Principal.Credential` 删认证载体。用 API 密钥头认证时，两处删的是同一个头，拆掉第一处没有任何测试变红——它看起来是多余的。但认证方式不止一种：用客户端证书认证的认证器没有“载体头”（`Credential` 为空），客户端却可能同时带着 API 密钥头（SDK 总是带）。那时只有无条件的那一处在保护。补了一个用“证书认证”的测试，同时验证应用自己的 `Authorization` 没有被误删。

**新建 `demo/mutate-secure-access.sh`**

```bash
#!/usr/bin/env bash
# 变异测试（O.30）：逐个拆掉访问令牌 / 签名路由 / 服务端代理里的一条保护，确认测试套件会变红。
set -u
src=$(cd "$(dirname "$0")/.." && pwd)
rc=0

run() { # run <文件> <测试包> <sed 表达式> <描述> <期望:catch|survive>
  local file=$1 pkg=$2 expr=$3 desc=$4 want=$5 tmp
  tmp=$(mktemp -d)
  mkdir -p "$tmp/m" && cp -r "$src/go.mod" "$src/kube" "$src/internal" "$src/ingress" "$src/server" "$src/cmd" "$tmp/m/"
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
K=./server/k8s/
# ---- 令牌 ----
try "令牌前缀变了" token.go $S 's/return "osat_" + base64/return "tok_" + base64/'
try "令牌只有 16 字节熵" token.go $S '/^func NewAccessToken/,/^}/ s/\[32\]byte/[16]byte/'
try "令牌用标准 base64（带 + / =）" token.go $S 's/base64.RawURLEncoding.EncodeToString(b\[:\])/base64.StdEncoding.EncodeToString(b[:])/'
try "令牌头名字拼错" token.go $S 's/HeaderSecureAccess = "Opensandbox-Secure-Access"/HeaderSecureAccess = "Opensandbox-Secure-Acces"/'
try "API 密钥头名字拼错" token.go ./server/auth/ 's/HeaderAPIKey = "Open-Sandbox-Api-Key"/HeaderAPIKey = "Open-Sandbox-Api-Keys"/'
try "路由头名字拼错" handler.go $S 's/const HeaderIngressTo = "OpenSandbox-Ingress-To"/const HeaderIngressTo = "OpenSandbox-Ingress-Tx"/'

# ---- 签名路由 ----
try "没开访问控制的沙箱也给签名" signed.go $S 's/if sb.SecureAccessToken == "" {/if false \&\& sb.SecureAccessToken == "" {/'
try "过期时间等于现在也放过" signed.go $S 's/if exp <= now {/if exp < now {/'
try "过期时间在过去也放过" signed.go $S 's/if exp <= now {/if false \&\& exp <= now {/'
try "上限差一（恰好等于上限被拒）" signed.go $S 's/if exp-now > int64(h.opt.MaxSignedTTL\/time.Second) {/if exp-now >= int64(h.opt.MaxSignedTTL\/time.Second) {/'
try "上限差一（超出 1 秒也放过）" signed.go $S 's/if exp-now > int64(h.opt.MaxSignedTTL\/time.Second) {/if exp-now > int64(h.opt.MaxSignedTTL\/time.Second)+1 {/'
try "不设上限" signed.go $S 's/if exp-now > int64(h.opt.MaxSignedTTL\/time.Second) {/if false \&\& exp-now > int64(h.opt.MaxSignedTTL\/time.Second) {/'
try "上限比较改成 time.Duration 乘法（2⁶³−1 秒会回绕）" signed.go $S 's/if exp-now > int64(h.opt.MaxSignedTTL\/time.Second) {/if time.Duration(exp-now)*time.Second > h.opt.MaxSignedTTL {/'
try "wildcard 的标签后面忘了点" signed.go $S 's/Endpoint: label + "." + h.opt.Address/Endpoint: label + h.opt.Address/'
try "uri 模式的签名前缀丢了主机" signed.go $S 's/Endpoint: h.opt.Address + path}/Endpoint: path}/'
try "header 模式的签名主机标签换成了空的路由头" signed.go $S 's/Headers: map\[string\]string{HeaderIngressTo: label}}, nil/Headers: map[string]string{HeaderIngressTo: label[:0]}}, nil/'
try "签名地址里夹带了令牌头" signed.go $S 's/Headers: map\[string\]string{HeaderIngressTo: label}}, nil/Headers: map[string]string{HeaderIngressTo: label, HeaderSecureAccess: sb.SecureAccessToken}}, nil/'
try "签名绑错了端口" signed.go $S '/case RouteURI:/,/Endpoint{Endpoint: h.opt.Address + path}/ s/sb.ID, port, at/sb.ID, 80, at/'
try "签名绑错了沙箱" signed.go $S '/case RouteWildcard:/,/Endpoint{Endpoint: label/ s/sb.ID, port, at/"other", port, at/'
survives "ParseInt 的错误被忽略（validExpires 已经挡住了格式；溢出的值仍被上限拒绝）" signed.go $S 's/exp, err := strconv.ParseInt(rawExpires, 10, 64)/exp, _ := strconv.ParseInt(rawExpires, 10, 64); var err error/'

# ---- 服务端代理 ----
try "没有数据面也往下走" proxy.go $S 's/if h.opt.DataPlane == nil {/if false \&\& h.opt.DataPlane == nil {/'
try "端口不校验" proxy.go $S 's/port, err := ValidatePort(r.PathValue("port"))/port, err := strconv.Atoi(r.PathValue("port"))/'
try "不要求 Running" proxy.go $S '/^func (h \*Handler) proxy/,/^}/ s/if sb.Status.State != StateRunning {/if false \&\& sb.Status.State != StateRunning {/'
try "转义的 ID / 端口段不拒绝" proxy.go $S 's/if !strings.HasPrefix(esc, prefix) {/if false \&\& !strings.HasPrefix(esc, prefix) {/'
try "没有路径时不补斜杠" proxy.go $S 's/if tail == "" {/if false \&\& tail == "" {/'
try "转发路径丢了转义形式（%2F 被还原成 /）" proxy.go $S 's/u.RawPath = fwd$/u.RawPath = ""/'
try "转发路径多一级前缀" proxy.go $S 's/fwd := "\/" + id + "\/" + strconv.Itoa(port) + tail/fwd := "\/x\/" + id + "\/" + strconv.Itoa(port) + tail/'
try "API 密钥头照样转给沙箱（认证器没有用它认证时）" proxy.go $S 's/^\tout.Header.Del(HeaderAPIKey)$/\t_ = HeaderAPIKey/'
try "认证载体头（Authorization）照样转给沙箱" proxy.go $S 's/if info := auditOf(r); info != nil \&\& info.principal.Credential != "" {/if info := auditOf(r); false \&\& info != nil \&\& info.principal.Credential != "" {/'
try "无条件吞掉应用自己的 Authorization" proxy.go $S 's/^\tout.Header.Del(HeaderAPIKey)$/\tout.Header.Del(HeaderAPIKey); out.Header.Del("Authorization")/'
try "客户端自带的令牌头照样转发（对没开访问控制的沙箱）" proxy.go $S 's/^\tout.Header.Del(HeaderSecureAccess)$/\t_ = HeaderSecureAccess/'
try "服务端不替调用方注入令牌" proxy.go $S 's/^\tif sb.SecureAccessToken != "" {$/\tif false {/'
try "注入的令牌写错了名字" proxy.go $S 's/out.Header.Set(HeaderSecureAccess, sb.SecureAccessToken)/out.Header.Set("X-Token", sb.SecureAccessToken)/'

# ---- handler.go：endpoint 接口 ----
try "expires 和 use_server_proxy 可以同时用" handler.go $S 's/^\t\tif proxy {$/\t\tif false {/'
try "没有签名密钥时悄悄返回未签名的地址" handler.go $S 's/^\t\tif h.opt.Signer == nil {$/\t\tif false {/'
try "expires 允许重复" handler.go $S 's/if len(expires) != 1 || !validExpires(expires\[0\]) {/if len(expires) < 1 || !validExpires(expires[0]) {/'
try "expires 允许前导零" handler.go $S "s/ || (len(s) > 1 \&\& s\[0\] == '0')//"
try "expires 的长度上限（没有 Signer 的服务器上，过长的值也要 400，而不是 501）" handler.go $S 's/if s == "" || len(s) > 20 /if s == "" /'
try "expires 允许非数字" handler.go $S "s/if s\[i\] < '0' || s\[i\] > '9' {/if false {/"
try "没有数据面也返回代理地址" handler.go $S 's/if proxy \&\& h.opt.DataPlane == nil {/if false \&\& proxy \&\& h.opt.DataPlane == nil {/'
try "endpoint 不要求 Running" handler.go $S '/^func (h \*Handler) endpoint/,/^}/ s/if sb.Status.State != StateRunning {/if false \&\& sb.Status.State != StateRunning {/'
try "代理地址里带着令牌" handler.go $S 's|Endpoint{Endpoint: h.opt.ProxyAddress + "/sandboxes/" + id + "/proxy/" + strconv.Itoa(port)}|Endpoint{Endpoint: h.opt.ProxyAddress + "/sandboxes/" + id + "/proxy/" + strconv.Itoa(port) + "?t=" + sb.SecureAccessToken}|'
try "代理地址端口写死" handler.go $S 's|"/proxy/" + strconv.Itoa(port)}|"/proxy/80"}|'
try "没开访问控制的沙箱也带一个空的令牌头" handler.go $S '/^func (h \*Handler) endpoint/,/^}/ s/if sb.SecureAccessToken != "" {/if true {/'
try "令牌头没放进响应" handler.go $S 's/ep.Headers\[HeaderSecureAccess\] = sb.SecureAccessToken/_ = ep/'

# ---- handler.go / validate.go：secureAccess 开关 ----
try "创建响应不报告 secureAccess" handler.go $S 's/SecureAccess: sb.SecureAccessToken != "",/SecureAccess: false,/'
try "读取接口不报告 secureAccess" handler.go $S 's/out.SecureAccess = sb.SecureAccessToken != ""/out.SecureAccess = false/'
try "强制模式不生效" validate.go $S 's/if lim.RequireSecureAccess {/if false \&\& lim.RequireSecureAccess {/'
try "强制模式下显式 false 被放过" validate.go $S 's/if req.SecureAccess != nil \&\& !\*req.SecureAccess {/if false {/'
try "强制模式下显式 true 被拒绝" validate.go $S 's/if req.SecureAccess != nil \&\& !\*req.SecureAccess {/if req.SecureAccess != nil {/'
try "强制模式下省略时不开启" validate.go $S 's/on := true/on := false/'

# ---- memory.go / k8s：令牌的生成与保存 ----
try "Memory：显式 false 也生成令牌" memory.go $S 's/if req.SecureAccess != nil \&\& \*req.SecureAccess {/if req.SecureAccess != nil {/'
try "Memory：从不生成令牌" memory.go $S 's/if req.SecureAccess != nil \&\& \*req.SecureAccess {/if false {/'
try "Memory：所有沙箱同一个令牌" memory.go $S 's/m.newToken = NewAccessToken/m.newToken = func() string { return "osat_fixed" }/'
try "k8s：令牌没写进注解" k8s/service.go $K 's/obj.Metadata.Annotations\[AnnSecureToken\] = s.opt.NewToken()/_ = s.opt.NewToken()/'
try "k8s：所有沙箱都生成令牌" k8s/service.go $K 's/if req.SecureAccess != nil \&\& \*req.SecureAccess {/if true {/'
try "k8s：读回来时丢了令牌" k8s/mapping.go $K 's/sb.SecureAccessToken = ann\[AnnSecureToken\]/_ = ann/'
try "k8s：注解名和 ingress 读的不一样" k8s/mapping.go $K 's|AnnSecureToken *= "opensandbox.io/secure-access-token"|AnnSecureToken = "opensandbox.io/secure-token"|'

# ---- handler.go：能穿过代理的 ResponseWriter 与中止 ----
try "recorder 不再暴露 Hijack（升级的会话在审计里记成 200）" handler.go $S 's/^func (r \*recorder) Hijack() (net.Conn, \*bufio.ReadWriter, error) {/func (r *recorder) hijackDisabled() (net.Conn, *bufio.ReadWriter, error) {/'
try "升级成功后审计记成 200" handler.go $S 's/r.status, r.wrote = http.StatusSwitchingProtocols, true/r.status, r.wrote = http.StatusOK, true/'
try "recorder 没有 Unwrap（全双工打不开）" handler.go $S 's/^func (r \*recorder) Unwrap() http.ResponseWriter { return r.ResponseWriter }$/func (r *recorder) unwrapDisabled() http.ResponseWriter { return r.ResponseWriter }/'
survives "recorder 自己的 Flush（ResponseController 会沿 Unwrap 找到底层的 Flusher）" handler.go $S 's/^func (r \*recorder) Flush() {/func (r *recorder) flushDisabled() {/'
try "中止的请求不留审计" handler.go $S 's/^\t\t\th.emitAudit(r, id, rec.status, time.Since(start), info)$/\t\t\tif !abort { h.emitAudit(r, id, rec.status, time.Since(start), info) }/'
try "中止被当成 panic 记录" handler.go $S 's/abort := p == http.ErrAbortHandler/abort := false/'
try "中止被吞掉（分块响应被干净地收尾）" handler.go $S 's/^\t\t\tif abort {$/\t\t\tif false \&\& abort {/'

# ---- handler.go：启动期的选项校验 ----
survives "Signer 没给 SignKeyID（后面的格式检查同样会拒绝空串）" handler.go $S 's/if opt.SignKeyID == "" {/if false {/'
try "SignKeyID 允许多个字符" handler.go $S 's/len(c) != 1 || /false || /'
try "SignKeyID 允许大写" handler.go $S "s/(c\[0\] >= 'a' \&\& c\[0\] <= 'z')/(c[0] >= 'A' \&\& c[0] <= 'z')/"
try "MaxSignedTTL 允许负数" handler.go $S 's/if opt.MaxSignedTTL < 0 {/if false {/'
try "MaxSignedTTL 没有默认值" handler.go $S 's/if opt.MaxSignedTTL == 0 {/if false {/'
try "ProxyAddress 允许带路径" handler.go $S '/opt.DataPlane != nil/ s|\\t\\r\\n/?#|\\t\\r\\n?#|'
try "DataPlane 可以没有 ProxyAddress" handler.go $S 's/(opt.ProxyAddress == "" || strings.ContainsAny(opt.ProxyAddress/(false || strings.ContainsAny(opt.ProxyAddress/'

# ---- auth：认证载体 ----
try "Principal 里不记认证载体" auth/keys.go ./server/auth/ 's/Credential: header}, nil/Credential: header[:0]}, nil/'

# ---- ingress：签名的密钥 ID ----
try "Sign 接受放不进签名的密钥 ID" ../ingress/secure.go ./ingress/ 's/if len(keyID) != 1 || !isB36(keyID\[0\]) {/if false {/'
try "Sign 只看长度不看字符" ../ingress/secure.go ./ingress/ 's/if len(keyID) != 1 || !isB36(keyID\[0\]) {/if len(keyID) != 1 {/'

# ---- cmd/server：签名密钥文件 ----
C=./cmd/server/
try "密钥文件组可读也接受" ../cmd/server/signing.go $C 's/st.Mode().Perm()\&0o077 != 0/st.Mode().Perm()\&0o007 != 0/'
try "密钥文件任何人可读也接受" ../cmd/server/signing.go $C 's/if st.Mode().Perm()\&0o077 != 0 {/if false {/'
try "只有一把密钥时不再默认选它" ../cmd/server/signing.go $C 's/if len(keys) != 1 {/if true {/'
try "指定的密钥 ID 不在文件里也接受" ../cmd/server/signing.go $C 's/if _, ok := keys\[keyID\]; !ok {/if false {/'
survives "密钥文件的内容不 TrimSpace（ParseKeys 自己会去掉每一段的空白）" ../cmd/server/signing.go $C 's/ingress.ParseKeys(strings.TrimSpace(string(raw)))/ingress.ParseKeys(string(raw))/'

exit $rc
```

运行：

```bash
bash demo/mutate-secure-access.sh 2>&1 | grep -v '^    '
```

你应该看到（节选，时间/数字会略有出入）：

```
✓ 变异被抓住: 令牌前缀变了
✓ 变异被抓住: 令牌只有 16 字节熵
✓ 变异被抓住: 令牌用标准 base64（带 + / =）
✓ 变异被抓住: 令牌头名字拼错
✓ 变异被抓住: API 密钥头名字拼错
✓ 变异被抓住: 路由头名字拼错
✓ 变异被抓住: 没开访问控制的沙箱也给签名
✓ 变异被抓住: 过期时间等于现在也放过
✓ 变异被抓住: 过期时间在过去也放过
✓ 变异被抓住: 上限差一（恰好等于上限被拒）
✓ 变异被抓住: 上限差一（超出 1 秒也放过）
✓ 变异被抓住: 不设上限
✓ 变异被抓住: 上限比较改成 time.Duration 乘法（2⁶³−1 秒会回绕）
✓ 变异被抓住: wildcard 的标签后面忘了点
✓ 变异被抓住: uri 模式的签名前缀丢了主机
✓ 变异被抓住: header 模式的签名主机标签换成了空的路由头
✓ 变异被抓住: 签名地址里夹带了令牌头
✓ 变异被抓住: 签名绑错了端口
✓ 变异被抓住: 签名绑错了沙箱
○ 变异存活（预期的，见课文）: ParseInt 的错误被忽略（validExpires 已经挡住了格式；溢出的值仍被上限拒绝）
✓ 变异被抓住: 没有数据面也往下走
✓ 变异被抓住: 端口不校验
✓ 变异被抓住: 不要求 Running
✓ 变异被抓住: 转义的 ID / 端口段不拒绝
✓ 变异被抓住: 没有路径时不补斜杠
✓ 变异被抓住: 转发路径丢了转义形式（%2F 被还原成 /）
✓ 变异被抓住: 转发路径多一级前缀
✓ 变异被抓住: API 密钥头照样转给沙箱（认证器没有用它认证时）
✓ 变异被抓住: 认证载体头（Authorization）照样转给沙箱
✓ 变异被抓住: 无条件吞掉应用自己的 Authorization
✓ 变异被抓住: 客户端自带的令牌头照样转发（对没开访问控制的沙箱）
✓ 变异被抓住: 服务端不替调用方注入令牌
✓ 变异被抓住: 注入的令牌写错了名字
✓ 变异被抓住: expires 和 use_server_proxy 可以同时用
✓ 变异被抓住: 没有签名密钥时悄悄返回未签名的地址
✓ 变异被抓住: expires 允许重复
✓ 变异被抓住: expires 允许前导零
✓ 变异被抓住: expires 的长度上限（没有 Signer 的服务器上，过长的值也要 400，而不是 501）
✓ 变异被抓住: expires 允许非数字
✓ 变异被抓住: 没有数据面也返回代理地址
✓ 变异被抓住: endpoint 不要求 Running
✓ 变异被抓住: 代理地址里带着令牌
✓ 变异被抓住: 代理地址端口写死
✓ 变异被抓住: 没开访问控制的沙箱也带一个空的令牌头
✓ 变异被抓住: 令牌头没放进响应
✓ 变异被抓住: 创建响应不报告 secureAccess
✓ 变异被抓住: 读取接口不报告 secureAccess
✓ 变异被抓住: 强制模式不生效
✓ 变异被抓住: 强制模式下显式 false 被放过
✓ 变异被抓住: 强制模式下显式 true 被拒绝
✓ 变异被抓住: 强制模式下省略时不开启
✓ 变异被抓住: Memory：显式 false 也生成令牌
✓ 变异被抓住: Memory：从不生成令牌
✓ 变异被抓住: Memory：所有沙箱同一个令牌
✓ 变异被抓住: k8s：令牌没写进注解
✓ 变异被抓住: k8s：所有沙箱都生成令牌
✓ 变异被抓住: k8s：读回来时丢了令牌
✓ 变异被抓住: k8s：注解名和 ingress 读的不一样
✓ 变异被抓住: recorder 不再暴露 Hijack（升级的会话在审计里记成 200）
✓ 变异被抓住: 升级成功后审计记成 200
✓ 变异被抓住: recorder 没有 Unwrap（全双工打不开）
○ 变异存活（预期的，见课文）: recorder 自己的 Flush（ResponseController 会沿 Unwrap 找到底层的 Flusher）
✓ 变异被抓住: 中止的请求不留审计
✓ 变异被抓住: 中止被当成 panic 记录
✓ 变异被抓住: 中止被吞掉（分块响应被干净地收尾）
○ 变异存活（预期的，见课文）: Signer 没给 SignKeyID（后面的格式检查同样会拒绝空串）
✓ 变异被抓住: SignKeyID 允许多个字符
✓ 变异被抓住: SignKeyID 允许大写
✓ 变异被抓住: MaxSignedTTL 允许负数
✓ 变异被抓住: MaxSignedTTL 没有默认值
✓ 变异被抓住: ProxyAddress 允许带路径
✓ 变异被抓住: DataPlane 可以没有 ProxyAddress
✓ 变异被抓住: Principal 里不记认证载体
✓ 变异被抓住: Sign 接受放不进签名的密钥 ID
✓ 变异被抓住: Sign 只看长度不看字符
✓ 变异被抓住: 密钥文件组可读也接受
✓ 变异被抓住: 密钥文件任何人可读也接受
✓ 变异被抓住: 只有一把密钥时不再默认选它
✓ 变异被抓住: 指定的密钥 ID 不在文件里也接受
○ 变异存活（预期的，见课文）: 密钥文件的内容不 TrimSpace（ParseKeys 自己会去掉每一段的空白）
```

运行：

```bash
go build ./... && go vet ./... && go test -race -count=1 ./server/... ./ingress/... ./cmd/... ./kube/batchsandbox/... 2>&1 | tail -12
```

你应该看到（节选，时间/数字会略有出入）：

```
?   	example.com/miniosb/server/servertest	[no test files]
ok  	example.com/miniosb/ingress	7.554s
ok  	example.com/miniosb/ingress/ws	1.640s
?   	example.com/miniosb/cmd/apikey	[no test files]
?   	example.com/miniosb/cmd/dnsq	[no test files]
?   	example.com/miniosb/cmd/egress	[no test files]
?   	example.com/miniosb/cmd/execd	[no test files]
?   	example.com/miniosb/cmd/fakedns	[no test files]
?   	example.com/miniosb/cmd/ingress	[no test files]
?   	example.com/miniosb/cmd/nftgen	[no test files]
ok  	example.com/miniosb/cmd/server	1.026s
ok  	example.com/miniosb/kube/batchsandbox	14.429s
```

## 这一课留下的缺口

1. **令牌以明文存在 BatchSandbox 的注解里。** 能读 BatchSandbox 的人（`kubectl get`）就能拿到令牌——和 O.28 里 env 明文是同一类问题。更好的做法：只存令牌的哈希，让 ingress 对请求头里的令牌哈希后再比较（令牌是 256 位随机数，一次 SHA-256 就够，和 API 密钥同理）。代价是服务端代理也拿不到令牌了——它需要的是原文，所以服务端要另存一份（或者让代理走一个只有服务端知道的内部凭据）。这里选了简单的方案，并且说清楚了它的边界。
2. **签名只有 32 位。** 链接要短，所以 MAC 被截断到 8 个十六进制字符。在线猜测需要大约 2³¹ 次请求才有一半的成功率，而每次猜测都会被 ingress 记为一次 401——但没有限速。所以才限制了有效期（默认至多 1 小时）。需要更强就换成完整的 HMAC-SHA256（链接长到 100 多个字符）。
3. **服务端代理要求规范的路径。** `//`、`/./`、`/../` 在到达这里之前就被 `cleanPath` 拒绝了（404）。需要这些写法的应用（极少）只能走直连。
4. **数据面的错误是纯文本。** ingress 的 401/502 是 `text/plain`，经服务端代理原样回给调用方，格式和 API 自己的 JSON 错误不一致。调用方得按状态码来判断，而不是总能解析 body。
5. **浏览器不能给 WebSocket 设置请求头。** 所以浏览器里的 WebSocket 只能走签名链接，不能走服务端代理（它要 API 密钥头）。
6. **没有按租户的请求限速。** 令牌和签名防的是“没资格的人”，不是“有资格但太吵的人”。
7. **`cmd/server` 还没有数据面。** 服务端代理在二进制里是 501。把 `k8s.Service`、apiserver、控制器、kubelet 和 ingress 装进同一个可运行的进程，是 O.32。

下一课（O.31）：网络策略——一个沙箱只能访问被允许的出口，由 egress sidecar 执行，策略从创建请求里的 `networkPolicy` 来。

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 令牌由调用方指定 | 弱令牌或可预测；调用方只能说“要不要”，值由服务端生成（`osat_`  • 32 字节随机数） |
| 服务端代理把 API 密钥转给沙箱 | API 密钥是租户的全部权限；代理路径上必须删掉 |
| 签名不绑定端口 | 换一个端口链接依然有效；签名绑定沙箱 + 端口 + 过期时间 |
| 没配签名密钥却返回未签名地址 | 调用方以为拿到了限时链接，实际是裸地址；明确 501 |
| 端点接口不做租户检查 | 别人也能问到你沙箱的令牌；先过租户检查，别人的沙箱是 404 |

## 思考题

1. （原理）三种访问方式，各自泄漏的代价是什么？
2. （变形）为什么要限制签名链接的最大有效期？
3. （场景）用户把预览链接发给了别人，如何撤销？

## 艾宾浩斯复习区

**次日**：不看代码，说出三种访问方式的凭据位置与适用对象。
**第 4 天**：手写 `NewToken()`（crypto/rand + base64url，前缀 osat_）与一个断言它不重复、不可预测长度的测试。

- 答案要点（先自己做，再看答案）
    1. 令牌头泄漏 = 整个沙箱的长期凭据；签名链接泄漏 = 一个（沙箱, 端口）的一段时间；服务端代理泄漏 = 调用方的 API 密钥（租户全部权限）。越间接，爆炸半径越小或越靠近租户边界。
    2. MAC 只有 32 位，暴力猜测空间有限；有效期短就把在线猜测的时间窗口压到可接受。
    3. 链接到期自然失效；要立即撤销需要轮换签名密钥（会让所有链接失效）或轮换沙箱令牌——这是本课已知的限制。

> ⚠️
>
> **需核对**：32 位 MAC 是教学取舍（为了链接短），生产应使用更长的 MAC 并有吊销机制。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.29 Server：身份、租户与配额](O.29-Server%EF%BC%9A%E8%BA%AB%E4%BB%BD%E3%80%81%E7%A7%9F%E6%88%B7%E4%B8%8E%E9%85%8D%E9%A2%9D.md)　｜　下一篇：[O.31 Server：出站策略与 execd 令牌——networkPolicy 落到 egress sidecar](O.31-Server%EF%BC%9A%E5%87%BA%E7%AB%99%E7%AD%96%E7%95%A5%E4%B8%8E-execd-%E4%BB%A4%E7%89%8C%E2%80%94%E2%80%94networkPolicy-%E8%90%BD%E5%88%B0-egress-sidecar.md)
