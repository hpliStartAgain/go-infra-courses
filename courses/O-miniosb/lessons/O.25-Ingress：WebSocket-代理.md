# O.25 Ingress：WebSocket 代理

> 必修 ｜ 建议 180 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 180 分钟｜前置：O.22、O.23、O.24｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

把上一课手写的 `ws` 包接进 Ingress：**ingress 当两次端点**——对客户端是服务端（`ws.Accept`），对沙箱是客户端（`ws.Dial`），中间按**消息**转发。得到：单条消息大小限制、对每条消息的可见性（为下一课的活跃度续期服务）、畸形帧不再流进沙箱应用，以及关闭服务时的优雅处理（先通知所有会话 1001 Going Away，而不是让它们看到 1006 异常断开）。握手顺序也有讲究：校验客户端握手 → 拨后端 → **后端接受后才接受客户端**。

## 为什么要有这一课（和你的工作的联系）

透明隧道看不见里面是什么，也就既不能限流、也不能计活动、更不能在服务重启时礼貌地告诉客户端。消息级代理是所有“网关对 WebSocket 做治理”的基础，Jupyter、终端、协作编辑都靠它。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `25-o25`。
O.22 的代理对 WebSocket 的处理是"看到 `Upgrade` 就当隧道"：`ReverseProxy` 劫持两端的连接，把字节互相拷贝。能用，但是**不知道里面是什么**——

- 不能限制单条消息的大小（一个客户端可以让沙箱里的应用收到 4 GiB 的单条消息）；
- 看不见"有一条消息经过"（下一课的活跃度续期要靠它——一个只收发 WebSocket 的终端或 Jupyter 内核，没有任何普通 HTTP 请求，会被当成空闲而过期）；
- 一个畸形的帧会原样流进沙箱里的应用；
- 关闭服务时（O.22 留下的缺口）：`http.Server.Shutdown` 管不了已经被劫持的连接，进程一退出所有客户端同时看到异常断开（1006），分不清是网络问题还是服务重启。

上一课写好了 `ws` 包。这一课把它接上去：**ingress 当两次端点**——对客户端它是服务端（`ws.Accept`），对沙箱它是客户端（`ws.Dial`），中间按**消息**转发。上游 OpenSandbox 也是这样做的（用 `coder/websocket`，64 MiB 的消息上限）。

```
 浏览器 / SDK                         ingress                              沙箱里的应用
     │  GET /box/8080/chat                │                                      │
     │  Upgrade: websocket ──────────────►│ 1 路由、访问控制（O.22 / O.23）         │
     │                                    │ 2 校验客户端握手（不合格 → 不打扰后端）   │
     │                                    │ 3 拨后端 ───── GET /chat ────────────►│
     │                                    │◄──────────────── 101 / 401 / 失败 ────│
     │◄───── 101（子协议、Set-Cookie）─────│ 4 后端接受后才接受客户端                 │
     │                                    │                                      │
     │ ── 消息 ─────────────────────────► │ pump ────────── 消息 ────────────────►│
     │◄───────────────────── 消息 ─────── │ ◄─────────────────────── 消息 ───────│
     │                                    │  关闭码 / 超限 1009 / 协议错误 1002 逐一传递
```

这里要做的决定比"拷贝消息"多得多，每一个都有对应的测试和变异：

1. **先验客户端、再拨后端。** 畸形的握手（版本不对、key 不对）不该白白消耗后端的一次握手。
2. **后端接受了，才接受客户端。** 后端拒绝（401 要登录、403、404）时，它的响应要**原样**交给客户端，否则调用者只看到笼统的"握手失败"，分不清是没权限还是服务挂了。后端连不上则是 502，**不带地址**。
3. **握手头怎么构造。** 逐跳头、`Connection` 里点名的头、`Sec-WebSocket-*`（尤其是**扩展**——我们不支持，通告了对方就会启用，之后的帧我们读不懂）、写给 ingress 的控制头（路由、令牌）、客户端自报的 `Forwarded` / `X-Forwarded-*`，都不能转；`Origin`、`Cookie`、`Authorization` 要转。
4. **关闭码要传递。** 客户端发 `4001`，后端就该看到 `4001`，而不是一个笼统的 `1000`；对方没带状态码（1005）就转一个空关闭帧；连接**直接断了**则**不编造**状态码。
5. **"断了"和"关了"要区别对待。** 关闭帧到了，要给另一个方向一点时间完成握手（宽限期，防止对端卡死让会话永远挂着）；连接直接断了，没有握手可等，必须**立刻**让另一端也断开。
6. **`Shutdown`。** 给每个会话发 `1001 Going Away`，等它们结束，`ctx` 到期就强制关。

顺序：`ws` 包里拆出 `CheckUpgrade` → `Proxy` 的配置和分流 → `wsproxy.go` → 代理层测试 → 端到端（真进程）→ 命令入口 → 变异验证。

## 第 1 步：把"校验握手"从 `Accept` 里拆出来

`Accept` 现在是"校验 + 劫持 + 发 101"一口气做完。代理需要在**拨后端之前**就知道客户端的握手合不合格，但这时还不能劫持连接（后端可能拒绝，那就要用普通 HTTP 响应回复）。所以把校验拆成 `CheckUpgrade(r)`：只看请求，不碰连接，返回 key 或者一个 `*HandshakeError`。

`HandshakeError` 顺便多两样东西：`Header`（错误响应要带的头——405 的 `Allow`、426 的 `Sec-WebSocket-Version`）和 `Write(w)`（把自己写成 HTTP 响应）。这样 `Accept` 和代理走的是**同一份**校验和**同一种**错误响应，不会出现两处各写一遍然后慢慢不一致。

**修改 `ingress/ws/handshake.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
type HandshakeError struct {
	Status   int
	Msg      string
	Response *http.Response
}

```

新：

```go
type HandshakeError struct {
	Status   int
	Msg      string
	Header   http.Header // 服务端一侧：错误响应要带的头（405 的 Allow、426 的 Sec-WebSocket-Version）
	Response *http.Response
}

// Write 把握手错误作为 HTTP 响应写给客户端。
func (e *HandshakeError) Write(w http.ResponseWriter) {
	for k, vs := range e.Header {
		w.Header()[k] = vs
	}
	http.Error(w, e.Msg, e.Status)
}

```

旧：

```go
func reject(w http.ResponseWriter, status int, msg string, hdr ...string) error {
	for i := 0; i+1 < len(hdr); i += 2 {
		w.Header().Set(hdr[i], hdr[i+1])
	}
	http.Error(w, msg, status)
	return &HandshakeError{Status: status, Msg: msg}
}

```

新：

```go
func reject(w http.ResponseWriter, status int, msg string) error {
	e := &HandshakeError{Status: status, Msg: msg}
	e.Write(w)
	return e
}

// CheckUpgrade 只校验升级请求，不碰连接。返回客户端的 Sec-WebSocket-Key。
//
// 代理要在拨后端**之前**确认客户端的握手是合格的：否则一个畸形请求（版本不对、key 不对）
// 会白白消耗一次后端握手，而且后端会看到一个根本不会有后续的连接。
func CheckUpgrade(r *http.Request) (string, *HandshakeError) {
	fail := func(status int, msg string, hdr ...string) (string, *HandshakeError) {
		e := &HandshakeError{Status: status, Msg: msg, Header: http.Header{}}
		for i := 0; i+1 < len(hdr); i += 2 {
			e.Header.Set(hdr[i], hdr[i+1])
		}
		return "", e
	}
	switch {
	case r.Method != http.MethodGet:
		return fail(http.StatusMethodNotAllowed, "WebSocket handshake needs GET", "Allow", "GET")
	case !r.ProtoAtLeast(1, 1):
		return fail(http.StatusBadRequest, "WebSocket needs HTTP/1.1")
	case !hasToken(r.Header, "Connection", "upgrade"):
		return fail(http.StatusBadRequest, "missing 'Connection: Upgrade'")
	case !hasToken(r.Header, "Upgrade", "websocket"):
		return fail(http.StatusBadRequest, "missing 'Upgrade: websocket'")
	case r.Header.Get("Sec-WebSocket-Version") != "13":
		// RFC 6455 §4.4：版本不对时告诉客户端我们支持哪个。
		return fail(http.StatusUpgradeRequired, "unsupported WebSocket version", "Sec-WebSocket-Version", "13")
	}
	key := r.Header.Get("Sec-WebSocket-Key")
	if raw, err := base64.StdEncoding.DecodeString(key); err != nil || len(raw) != 16 {
		return fail(http.StatusBadRequest, "Sec-WebSocket-Key must be 16 random bytes, base64-encoded")
	}
	return key, nil
}

```

旧：

```go
	switch {
	case r.Method != http.MethodGet:
		return nil, reject(w, http.StatusMethodNotAllowed, "WebSocket handshake needs GET", "Allow", "GET")
	case !r.ProtoAtLeast(1, 1):
		return nil, reject(w, http.StatusBadRequest, "WebSocket needs HTTP/1.1")
	case !hasToken(r.Header, "Connection", "upgrade"):
		return nil, reject(w, http.StatusBadRequest, "missing 'Connection: Upgrade'")
	case !hasToken(r.Header, "Upgrade", "websocket"):
		return nil, reject(w, http.StatusBadRequest, "missing 'Upgrade: websocket'")
	case r.Header.Get("Sec-WebSocket-Version") != "13":
		// RFC 6455 §4.4：版本不对时告诉客户端我们支持哪个。
		return nil, reject(w, http.StatusUpgradeRequired, "unsupported WebSocket version", "Sec-WebSocket-Version", "13")
	}
	key := r.Header.Get("Sec-WebSocket-Key")
	if raw, err := base64.StdEncoding.DecodeString(key); err != nil || len(raw) != 16 {
		return nil, reject(w, http.StatusBadRequest, "Sec-WebSocket-Key must be 16 random bytes, base64-encoded")
	}

```

新：

```go
	key, herr := CheckUpgrade(r)
	if herr != nil {
		herr.Write(w)
		return nil, herr
	}

```

运行：

```bash
gofmt -l ingress/ ; go vet ./ingress/ws/ && go test -race -count=1 ./ingress/ws/ 2>&1 | tail -3
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/ingress/ws	1.712s
```

## 第 2 步：配置、计数器、分流

`Options` 增加三个旋钮：消息上限（默认 64 MiB，两个方向都适用）、握手总超时（默认 45 秒）、关闭宽限期（默认 2 秒）。`Stats` 增加六个**发送方计数器**，测试和观测都读它：

| 计数器 | 含义 |
| --- | --- |
| `WSOpened` / `WSActive` | 完成了两端握手的会话数 / 正在转发的会话数（瞬时值） |
| `WSRefused` | 后端拒绝了升级，它的响应被原样转给了客户端 |
| `WSBadHandshake` | 客户端的握手本身不合格（没有去打扰后端） |
| `WSMessages` | 转发的消息总数（两个方向） |
| `WSTooBig` | 因为超过消息大小上限而终止的会话 |

分流只有一处：`ws.IsUpgrade(r)`（GET + `Connection: upgrade` + `Upgrade: websocket`）。**其它协议的 `Upgrade`**（O.22 的测试里有一个 `Upgrade: echo`）仍然走 `ReverseProxy` 的透明隧道——我们只对认识的协议做消息级转发。

**修改 `ingress/proxy.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	"sync/atomic"
	"time"
)
```

新：

```go
	"sync/atomic"
	"time"

	"example.com/miniosb/ingress/ws"
)
```

旧：

```go
	Verifier *Verifier
	Logger   *slog.Logger
}
```

新：

```go
	Verifier *Verifier

	// WebSocketMessageLimit：一条 WebSocket 消息（所有分片之和）的上限，两个方向都适用。0 = 64 MiB。
	WebSocketMessageLimit int64
	// WebSocketHandshakeTimeout：拨后端并完成握手的总时限。0 = 45 秒。
	WebSocketHandshakeTimeout time.Duration
	// WebSocketCloseGrace：一个方向结束之后，给另一个方向完成关闭握手的时间。0 = 2 秒。
	WebSocketCloseGrace time.Duration

	Logger *slog.Logger
}
```

旧：

```go
	Denied         int64 // 401：没带凭据、凭据不对、签名过期
```

新：

```go
	WSOpened       int64 // 完成了两端握手的 WebSocket 会话
	WSActive       int64 // 正在转发的 WebSocket 会话（瞬时值）
	WSRefused      int64 // 后端拒绝了升级，它的响应被原样转给了客户端
	WSBadHandshake int64 // 客户端的握手本身不合格（没有去打扰后端）
	WSMessages     int64 // 转发的消息总数（两个方向）
	WSTooBig       int64 // 因为超过消息大小上限而终止的会话
	Denied         int64 // 401：没带凭据、凭据不对、签名过期
```

旧：

```go
	denied, misconfigured                                                                                atomic.Int64
```

新：

```go
	denied, misconfigured                                                                                atomic.Int64
	wsOpened, wsActive, wsRefused, wsBadHandshake, wsMessages, wsTooBig                                  atomic.Int64
```

旧：

```go
	tr  http.RoundTripper
	n   counters
}
```

新：

```go
	tr  http.RoundTripper
	n   counters
	ws  wsRegistry
}
```

旧：

```go
		Denied: p.n.denied.Load(), Misconfigured: p.n.misconfigured.Load(),
```

新：

```go
		Denied: p.n.denied.Load(), Misconfigured: p.n.misconfigured.Load(),
		WSOpened: p.n.wsOpened.Load(), WSActive: p.n.wsActive.Load(), WSRefused: p.n.wsRefused.Load(),
		WSBadHandshake: p.n.wsBadHandshake.Load(), WSMessages: p.n.wsMessages.Load(), WSTooBig: p.n.wsTooBig.Load(),
```

旧：

```go
	rp := &httputil.ReverseProxy{
		Transport: p.tr,
```

新：

```go
	// WebSocket 由我们自己当两次端点、按消息转发；其它的 Upgrade（任意协议）仍然走下面的透明隧道。
	if ws.IsUpgrade(r) {
		p.serveWebSocket(w, r, route, upstream)
		return
	}

	rp := &httputil.ReverseProxy{
		Transport: p.tr,
```

## 第 3 步：`wsproxy.go`

按调用顺序读：

**`serveWebSocket`**

1. `CheckUpgrade` —— 客户端的握手不合格就直接回 4xx，计 `WSBadHandshake`，后端一个字节都收不到。
2. `ws.Dial` 后端：路径、转义（`%2F` 不能被解开）、查询串原样；`Host` 是上游地址（和 O.22 对普通请求的处理一致）；把客户端通告的子协议原样通告给后端；两个方向都用同一个消息上限；有总超时。
3. 后端失败 → `wsDialFailed`；成功 → `ws.Accept` 客户端，**回显后端选定的子协议**（不是客户端通告的第一个），并把后端握手响应里的 `Set-Cookie` 转给客户端——有的应用（code-server 之类）在握手时刷新会话 cookie，丢掉它会悄悄弄坏粘性会话。
4. 登记到 `wsRegistry`（`Shutdown` 要用）。**已经在关闭**的话新会话直接收到 `1001`——否则 `Shutdown` 等的东西还在不断变多。

**`wsDialFailed`**：后端回了非 101（`*ws.HandshakeError` 带着完整响应）→ 原样转给客户端（去掉逐跳头，`Content-Length` 重算）；客户端自己已经走了 → 记 `ClientAborts` 而不是 `UpstreamErrors`，**不是沙箱的错**；其它 → 502 + 固定正文，细节（含 Pod IP）只进日志。

**`relay` / `pump` / `wsEnded`**：两个 goroutine 各管一个方向。一个方向结束时，`wsEnded` 把"为什么结束"告诉另一端：

| 读到的错误 | 对另一端做什么 | 然后 |
| --- | --- | --- |
| 对方的关闭帧（`*CloseError`） | 转发同样的状态码和原因 | **等**另一个方向（宽限期内） |
| 消息超限（`ErrMessageTooBig`） | 发 `1009` | 同上 |
| 协议错误（`ProtocolError`） | 发 `1002` | 同上 |
| EOF、连接重置、写失败 | **什么也不发**，不编造状态码 | **立刻**关两头 |

最后一行是这一课里最容易写错的地方。最初的草稿对所有情况都等满宽限期：客户端直接断线（关了标签页、手机进了隧道）时，沙箱里的应用要多等 2 秒才知道，一千个这样的连接就是一千个多占 2 秒的会话。测试里加了计时的断言（后端必须在 1 秒内看到断线）才暴露出来。

**`Shutdown`**：给每个会话的两头都发 `1001`，等它们结束，`ctx` 到期就强制关掉剩下的并返回 `ctx.Err()`。注册表里的 `closing` 标志保证关闭开始之后不会再有新会话加入。

**新建 `ingress/wsproxy.go`**

```go
package ingress

import (
	"context"
	"errors"
	"io"
	"net"
	"net/http"
	"net/url"
	"strconv"
	"strings"
	"sync"
	"time"

	"example.com/miniosb/ingress/ws"
)

// WebSocket 不走 httputil.ReverseProxy 的透明隧道，而是由 ingress 自己当两次端点：
// 对客户端它是服务端（ws.Accept），对后端它是客户端（ws.Dial），中间按**消息**转发。
// 换来的是三样东西：单条消息的大小上限、每条消息可见（活跃度）、协议违规不会流进沙箱里的应用。
// 代价是 ingress 要自己管握手、掩码、关闭——这正是上一课写 ws 包的原因。

const (
	defaultWSHandshakeTimeout = 45 * time.Second
	defaultWSCloseGrace       = 2 * time.Second
)

// wsSession 是一对正在转发的连接：客户端那一头，和后端那一头。
type wsSession struct{ client, back *ws.Conn }

// wsRegistry 登记所有活动的会话，让 Shutdown 能找到它们。零值可用。
type wsRegistry struct {
	mu       sync.Mutex
	sessions map[*wsSession]struct{}
	closing  bool
	wg       sync.WaitGroup
}

// add：已经在关闭时拒绝新会话——否则 Shutdown 等的东西还在不断变多。
func (g *wsRegistry) add(s *wsSession) bool {
	g.mu.Lock()
	defer g.mu.Unlock()
	if g.closing {
		return false
	}
	if g.sessions == nil {
		g.sessions = map[*wsSession]struct{}{}
	}
	g.sessions[s] = struct{}{}
	g.wg.Add(1)
	return true
}

func (g *wsRegistry) remove(s *wsSession) {
	g.mu.Lock()
	delete(g.sessions, s)
	g.mu.Unlock()
	g.wg.Done()
}

// Shutdown 通知所有 WebSocket 会话"服务要走了"（1001 Going Away，客户端据此知道该重连），
// 然后等它们结束；ctx 到期还没结束的会话被强制关掉。
//
// 为什么需要它：http.Server.Shutdown 对已经 Hijack 的连接无能为力——WebSocket 连接要一直开到进程退出，
// 然后所有客户端同时看到一个异常断开（1006），分不清是网络问题还是服务重启。
// 这是 O.22 留下的缺口。
func (p *Proxy) Shutdown(ctx context.Context) error {
	g := &p.ws
	g.mu.Lock()
	g.closing = true
	live := make([]*wsSession, 0, len(g.sessions))
	for s := range g.sessions {
		live = append(live, s)
	}
	g.mu.Unlock()

	for _, s := range live {
		_ = s.client.WriteClose(ws.CloseGoingAway, "ingress is shutting down")
		_ = s.back.WriteClose(ws.CloseGoingAway, "ingress is shutting down")
	}
	done := make(chan struct{})
	go func() { g.wg.Wait(); close(done) }()
	select {
	case <-done:
		return nil
	case <-ctx.Done():
		for _, s := range live {
			s.client.Close()
			s.back.Close()
		}
		<-done
		return ctx.Err()
	}
}

// 逐跳头：只对一跳有意义，不能转给下一跳（RFC 7230 §6.1）。
var hopByHop = []string{
	"Connection", "Keep-Alive", "Proxy-Authenticate", "Proxy-Authorization", "Proxy-Connection", "Te", "Trailer", "Transfer-Encoding", "Upgrade",
}

// wsBackendHeader 构造发给后端的握手请求头：客户端的头，去掉逐跳头、Connection 里点名的头、
// 握手专用的 Sec-WebSocket-*（ws.Dial 自己生成，客户端的 key 和后端无关；
// **扩展**更是不能转——我们不支持，通告了对方就会启用，之后的帧我们就读不懂了）、
// 写给 ingress 的控制头，以及客户端自报的转发头。
func (p *Proxy) wsBackendHeader(r *http.Request) http.Header {
	drop := map[string]bool{}
	for _, v := range r.Header.Values("Connection") {
		for _, tok := range strings.Split(v, ",") {
			if tok = strings.TrimSpace(tok); tok != "" {
				drop[http.CanonicalHeaderKey(tok)] = true
			}
		}
	}
	for _, h := range hopByHop {
		drop[h] = true
	}
	for _, h := range []string{
		"Sec-WebSocket-Key", "Sec-WebSocket-Version", "Sec-WebSocket-Extensions", "Sec-WebSocket-Protocol",
		HeaderIngressTo, HeaderIngressToDeprecated, HeaderAccessRenew, HeaderSkipActivity, HeaderSecureAccess,
		"Forwarded", "X-Forwarded-For", "X-Forwarded-Host", "X-Forwarded-Proto",
	} {
		drop[http.CanonicalHeaderKey(h)] = true
	}
	out := http.Header{}
	for k, vs := range r.Header {
		if !drop[k] {
			out[k] = append([]string(nil), vs...)
		}
	}
	// 转发头是我们亲眼看到的，不是客户端自报的（除非前面确实有可信的网关）。
	host, _, _ := net.SplitHostPort(r.RemoteAddr)
	xff := host
	if p.opt.TrustForwardedFor {
		if prior := r.Header.Values("X-Forwarded-For"); len(prior) > 0 {
			xff = strings.Join(prior, ", ") + ", " + host
		}
	}
	out.Set("X-Forwarded-For", xff)
	out.Set("X-Forwarded-Host", r.Host)
	out.Set("X-Forwarded-Proto", "http")
	return out
}

func (p *Proxy) wsLimit() int64 {
	if p.opt.WebSocketMessageLimit > 0 {
		return p.opt.WebSocketMessageLimit
	}
	return ws.DefaultReadLimit
}

// serveWebSocket 处理一个通过了路由和访问控制的 WebSocket 升级请求。
func (p *Proxy) serveWebSocket(w *statusWriter, r *http.Request, route Route, upstream *url.URL) {
	// 1. 先确认客户端的握手合格，再去打扰后端：一个畸形请求不该白白消耗一次后端握手。
	if _, herr := ws.CheckUpgrade(r); herr != nil {
		p.n.wsBadHandshake.Add(1)
		herr.Write(w)
		return
	}

	// 2. 拨后端。路径、转义、查询串原样；Host 是上游地址。
	timeout := p.opt.WebSocketHandshakeTimeout
	if timeout <= 0 {
		timeout = defaultWSHandshakeTimeout
	}
	target := &url.URL{Scheme: "http", Host: upstream.Host, Path: route.Path, RawPath: route.RawPath, RawQuery: r.URL.RawQuery}
	back, resp, err := ws.Dial(r.Context(), target, ws.DialOptions{
		Header: p.wsBackendHeader(r), Host: upstream.Host, Subprotocols: ws.Subprotocols(r.Header),
		ReadLimit: p.wsLimit(), Timeout: timeout, Dialer: &net.Dialer{Timeout: 5 * time.Second},
	})
	if err != nil {
		p.wsDialFailed(w, r, route, err)
		return
	}
	defer back.Close()

	// 3. 接受客户端。回显后端选定的子协议；后端握手响应里的 Set-Cookie 要转给客户端
	// （有的后端——比如 code-server——在握手时刷新会话 cookie，丢掉它会悄悄弄坏粘性会话）。
	hdr := http.Header{HeaderPoweredBy: {"OpenSandbox-ingress"}}
	for _, c := range resp.Header.Values("Set-Cookie") {
		hdr.Add("Set-Cookie", c)
	}
	client, err := ws.Accept(w, r, ws.AcceptOptions{Subprotocol: back.Subprotocol(), Header: hdr, ReadLimit: p.wsLimit()})
	if err != nil {
		return // Accept 已经写了错误响应
	}
	defer client.Close()

	s := &wsSession{client: client, back: back}
	if !p.ws.add(s) {
		_ = client.WriteClose(ws.CloseGoingAway, "ingress is shutting down")
		return
	}
	defer p.ws.remove(s)
	p.n.wsOpened.Add(1)
	p.n.wsActive.Add(1)
	defer p.n.wsActive.Add(-1)

	p.relay(s)
}

// wsDialFailed：后端握手没成功。
func (p *Proxy) wsDialFailed(w *statusWriter, r *http.Request, route Route, err error) {
	var he *ws.HandshakeError
	if errors.As(err, &he) && he.Response != nil {
		// 后端明确拒绝了升级（401 要登录、403、404……）。这是应用的答复，原样交给客户端——
		// 否则调用者只会看到一个笼统的"握手失败"，分不清是没权限还是服务挂了。
		p.n.wsRefused.Add(1)
		resp := he.Response
		body, _ := io.ReadAll(resp.Body)
		skip := map[string]bool{"Content-Length": true}
		for _, h := range hopByHop {
			skip[h] = true
		}
		for k, vs := range resp.Header {
			if !skip[k] {
				w.Header()[k] = vs
			}
		}
		w.Header().Set(HeaderPoweredBy, "OpenSandbox-ingress")
		w.Header().Set("Content-Length", strconv.Itoa(len(body)))
		w.WriteHeader(resp.StatusCode)
		_, _ = w.Write(body)
		return
	}
	if r.Context().Err() != nil {
		p.n.clientAborts.Add(1)
		w.status = 499
		return
	}
	p.n.upstreamErrors.Add(1)
	p.log.Error("ingress: websocket backend handshake failed", "sandbox", route.SandboxID, "port", route.Port, "error", err)
	http.Error(w, "OpenSandbox Ingress: sandbox upstream unavailable", http.StatusBadGateway)
}

// relay 按消息在两条连接之间转发，直到会话结束。
func (p *Proxy) relay(s *wsSession) {
	grace := p.opt.WebSocketCloseGrace
	if grace <= 0 {
		grace = defaultWSCloseGrace
	}
	done := make(chan bool, 2)
	go func() { done <- p.pump(s.client, s.back) }()
	go func() { done <- p.pump(s.back, s.client) }()

	if !<-done {
		// 第一个方向是"断了"（EOF、重置、写失败），不是"关了"：没有关闭握手可等，
		// 对面也没有谁会回应。立刻关掉两头，让另一端的应用马上看到断开，而不是干等宽限期。
		s.client.Close()
		s.back.Close()
		<-done
		return
	}
	// 第一个方向是"关了"（对方发了关闭帧，或者违规被我们终止）：关闭帧已经转给了另一端，
	// 另一端的回应要从另一个方向回来。给它一点时间；它不回应（后端卡死了）就强制关掉，不能让会话永远挂着。
	t := time.NewTimer(grace)
	defer t.Stop()
	select {
	case <-done:
	case <-t.C:
		s.client.Close()
		s.back.Close()
		<-done
	}
}

// pump 从 src 读消息写给 dst。结束时把"结束的原因"告诉 dst。
// 返回 true 表示这是一次有关闭帧参与的结束（要等关闭握手跑完），false 表示连接直接断了。
func (p *Proxy) pump(src, dst *ws.Conn) (closing bool) {
	for {
		op, msg, err := src.ReadMessage()
		if err != nil {
			return p.wsEnded(dst, err)
		}
		if err := dst.WriteMessage(op, msg); err != nil {
			return false
		}
		p.n.wsMessages.Add(1)
	}
}

func (p *Proxy) wsEnded(dst *ws.Conn, err error) (closing bool) {
	var ce *ws.CloseError
	switch {
	case errors.As(err, &ce):
		// 对方发起的关闭：src 那一头的 Conn 已经回显过了；把同样的状态码和原因转给另一端，
		// 让应用看到的是对方真正的意图（比如 4001、1008），而不是一个笼统的 1000。
		_ = dst.WriteClose(ce.Code, ce.Reason)
		return true
	case errors.Is(err, ws.ErrMessageTooBig):
		// src 那一头已经收到了 1009。另一端并没有做错什么，但会话被我们终止了，要让它知道原因。
		p.n.wsTooBig.Add(1)
		_ = dst.WriteClose(ws.CloseMessageTooBig, "message exceeds the ingress limit")
		return true
	case errors.As(err, new(ws.ProtocolError)):
		_ = dst.WriteClose(ws.CloseProtocolError, "protocol error on the other side")
		return true
	}
	// 读失败、EOF、连接重置：不编造状态码。
	return false
}
```

运行：

```bash
gofmt -l ingress/ cmd/ ; go vet ./ingress/ && echo vet ok
```

你应该看到（节选，时间/数字会略有出入）：

```
vet ok
```

## 第 4 步：测试

夹具有两个：`wsBackend`——一个真的 WebSocket 后端，记录每次握手请求和收到的每条消息（**在接收方数**，不信代理自己的计数器）；`rig`——O.22 起用的代理夹具。客户端用上一课写的 `ws.Dial`。需要制造 `ws.Conn` 不会发出的东西（分片中间插 ping、不加掩码、非法 UTF-8）时，用原始 TCP 连接手写帧。

**转发**

- `TestWebSocketMessagesFlowBothWaysAndKeepTheirKind`：文本、二进制、空消息、1 MiB，两个方向；消息种类不能变；然后一次正常关闭（`done` 到达后端）。
- `TestFragmentedMessagesArriveWholeAndPingsAreAnsweredByTheIngress`：`hel` + ping + `l` + `o` → 后端收到**一条**`hello`，没有 ping；客户端先收到 ingress 自己回的 pong。
- `TestPingsAreAnsweredEvenIfTheBackendIsStuck`：后端握手之后不读——pong 照样立刻回来（ping 是和 ingress 之间的事，不是和后端之间的）。
- `TestManyWebSocketSessionsDoNotCrossTalk`：16 个会话 × 40 条各自唯一的消息，不串线。

**关闭**

- `TestCloseCodesAndReasonsReachTheOtherSideInBothDirections`：客户端关 `4001` → 后端看到 `4001`；后端关 `1008` → 客户端看到 `1008`；后端发无状态码的关闭（1005）→ 客户端看到 1005，而不是一个编造的 1000。
- `TestAStuckPeerCannotKeepASessionAliveForever`：后端不回应关闭帧——宽限期（100 毫秒）一到强制关；并且是在**选项指定的**宽限期，不是默认的 2 秒。
- `TestAClientThatVanishes…`、`TestABackendThatDrops…`：直接断线 → 另一端**没有**收到编造的状态码，并且在 1 秒内看到断开。

**限制与违规**

- `TestAnOversizedMessageEndsTheSessionAndNeverReachesTheOtherSide`：上限 1024；刚好 1024 通过，1025 → 发送者收到 `1009`，另一端也被告知 `1009`，**超限的消息没有到达**；两个方向各一次。
- `TestProtocolViolationsAreStoppedAtTheIngress`：非法 UTF-8 → 客户端 `1007`、后端 `1002`、后端没有收到消息；没加掩码的帧同理。

**握手**

- `TestTheBackendSeesTheRightHandshake`：一个故意塞满东西的请求——`Connection: Upgrade, X-Secret`、伪造的 `Forwarded` / `X-Forwarded-For` / `X-Forwarded-Host`、四个 ingress 控制头、`Proxy-Authorization`、`Keep-Alive`、`permessage-deflate` 扩展——后端**一个都不该看到**；`Origin` / `Cookie` / `Authorization` / 自定义头要到；`X-Forwarded-*` 是我们亲眼看到的；`Host` 是上游地址；路径 `a%2Fb/c` 和查询串 `y=%20z` 原样；101 里没有扩展。
- `TestForwardedForCanBeTrusted…`、`TestSubprotocolsAreNegotiatedWithTheBackend`、`TestSetCookieFromTheBackendHandshakeReachesTheClient`。
- `TestABadClientHandshakeNeverTouchesTheBackend`：版本不对（426 + 支持的版本）、没有 key、key 太短、key 不是 base64——后端是一个**数连接数的 TCP 监听器**，连接数必须是 0。

**握手失败**

- `TestABackendRefusalIsPassedToTheClientAsIs`：401 + `WWW-Authenticate` + 正文原样到达；后端设的逐跳头 `Keep-Alive` 不会到达。
- `TestADeadBackendIsA502ThatDoesNotLeakTheAddress`：正文里没有 IP 也没有端口。
- `TestABackendThatNeverAnswersTheHandshakeIsA502NotAHang`：一个接受 TCP 之后什么也不说的后端；握手超时选项生效。
- `TestAClientThatGivesUpDuringTheHandshakeIsNotTheBackendsFault`：同样的后端，客户端中途走了——记 `ClientAborts`，`UpstreamErrors` 保持 0。

**访问控制**

- `TestAccessControlRunsBeforeTheBackendIsDialed`：没带凭据 / 令牌错 / 签名过期 → 401，后端**一次握手都没收到**；令牌头通过，而令牌**不会**交给沙箱；签名链接通过（浏览器的 `WebSocket` 构造函数设置不了自定义头，签名链接是它唯一能用的凭据），签名的两段不会到达沙箱。
- `TestWithATokenHeaderTheSignedLookingSegmentsAreJustThePath`：O.23 的歧义规则在 WebSocket 路径上同样成立。

**`Shutdown`**

- `TestShutdownTellsEverySessionThatTheServiceIsGoingAway`：三个会话两头都收到 `1001`；`Shutdown` 返回时会话已经全部结束；关闭之后到达的新连接握手完成后立刻收到 `1001`。
- `TestShutdownGivesUpOnAClientThatDoesNotAnswer`：客户端不读就不回应关闭帧——`Shutdown` 按 `ctx` 的期限返回 `DeadlineExceeded`，会话已被强制关掉。

**新建 `ingress/ws_proxy_test.go`**

```go
package ingress

import (
	"bufio"
	"bytes"
	"context"
	"errors"
	"fmt"
	"io"
	"net"
	"net/http"
	"net/http/httptest"
	"net/url"
	"strconv"
	"strings"
	"sync"
	"sync/atomic"
	"testing"
	"time"

	"example.com/miniosb/ingress/ws"
)

// ---- 夹具 ----

// wsBackend 是一个真的 WebSocket 后端（沙箱里的应用）。它记录每次握手请求和收到的每条消息——
// "后端有没有被打扰"一律在接收方数，不信代理自己的计数器。
type wsBackend struct {
	srv        *httptest.Server
	port       int
	handshakes atomic.Int64

	mu   sync.Mutex
	seen []*http.Request
	msgs []string
	ends []error // 每个会话结束时 ReadMessage 返回的错误
}

func newWSBackend(t *testing.T, accept func(r *http.Request) ws.AcceptOptions, handle func(b *wsBackend, c *ws.Conn, r *http.Request)) *wsBackend {
	t.Helper()
	b := &wsBackend{}
	if handle == nil {
		handle = (*wsBackend).echo
	}
	b.srv = httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		b.handshakes.Add(1)
		b.mu.Lock()
		b.seen = append(b.seen, r.Clone(context.Background()))
		b.mu.Unlock()
		o := ws.AcceptOptions{}
		if accept != nil {
			o = accept(r)
		}
		c, err := ws.Accept(w, r, o)
		if err != nil {
			return
		}
		defer c.Close()
		handle(b, c, r)
	}))
	t.Cleanup(b.srv.Close)
	_, p, _ := net.SplitHostPort(b.srv.Listener.Addr().String())
	b.port, _ = strconv.Atoi(p)
	return b
}

// echo：把每条消息原样发回去，并记下来。
func (b *wsBackend) echo(c *ws.Conn, _ *http.Request) {
	for {
		op, m, err := c.ReadMessage()
		if err != nil {
			b.mu.Lock()
			b.ends = append(b.ends, err)
			b.mu.Unlock()
			return
		}
		b.mu.Lock()
		if len(m) <= 64 {
			b.msgs = append(b.msgs, string(m))
		} else {
			b.msgs = append(b.msgs, fmt.Sprintf("(%d bytes)", len(m)))
		}
		b.mu.Unlock()
		if c.WriteMessage(op, m) != nil {
			return
		}
	}
}

func (b *wsBackend) request(i int) *http.Request {
	b.mu.Lock()
	defer b.mu.Unlock()
	if i >= len(b.seen) {
		return nil
	}
	return b.seen[i]
}

func (b *wsBackend) messages() []string {
	b.mu.Lock()
	defer b.mu.Unlock()
	return append([]string(nil), b.msgs...)
}

func (b *wsBackend) ended() []error {
	b.mu.Lock()
	defer b.mu.Unlock()
	return append([]error(nil), b.ends...)
}

func (b *wsBackend) lastEnd(t *testing.T) error {
	t.Helper()
	eventually(t, "后端的会话结束", func() bool { return len(b.ended()) > 0 })
	e := b.ended()
	return e[len(e)-1]
}

// 开一个 wsRig：URI 模式、沙箱 "sbx" 指向 127.0.0.1。
func newWSRig(t *testing.T, mut ...func(*Options)) *rig {
	t.Helper()
	r := newRig(t, ModeURI, mut...)
	r.fc.at("sbx", "127.0.0.1")
	return r
}

func (r *rig) wsURL(id string, port int, rest string) *url.URL {
	u, err := url.Parse(r.uri(id, port, rest))
	if err != nil {
		r.t.Fatal(err)
	}
	return u
}

func (r *rig) wsDial(u *url.URL, hdr http.Header, subs ...string) (*ws.Conn, *http.Response, error) {
	return ws.Dial(context.Background(), u, ws.DialOptions{Header: hdr, Subprotocols: subs, Timeout: 5 * time.Second})
}

func (r *rig) mustDial(port int, rest string) *ws.Conn {
	r.t.Helper()
	c, _, err := r.wsDial(r.wsURL("sbx", port, rest), nil)
	if err != nil {
		r.t.Fatal(err)
	}
	r.t.Cleanup(func() { c.Close() })
	return c
}

// readWS 读一条消息，最多等 5 秒。
func readWS(c *ws.Conn) (ws.Opcode, string, error) {
	_ = c.NetConn().SetReadDeadline(time.Now().Add(5 * time.Second))
	op, m, err := c.ReadMessage()
	return op, string(m), err
}

func wantClose(t *testing.T, err error, code ws.CloseCode, reason string) {
	t.Helper()
	var ce *ws.CloseError
	if !errors.As(err, &ce) {
		t.Fatalf("想要关闭帧 %d %q，实际错误 %v", code, reason, err)
	}
	if ce.Code != code || (reason != "" && ce.Reason != reason) {
		t.Fatalf("关闭帧 %d %q，想要 %d %q", ce.Code, ce.Reason, code, reason)
	}
}

func notClose(t *testing.T, err error) {
	t.Helper()
	var ce *ws.CloseError
	if err == nil || errors.As(err, &ce) {
		t.Fatalf("想要一次没有关闭帧的断开，实际 %v", err)
	}
}

// refusal 取出 Dial 失败时对方的响应和正文。
func refusal(t *testing.T, err error) (*http.Response, string) {
	t.Helper()
	var he *ws.HandshakeError
	if !errors.As(err, &he) || he.Response == nil {
		t.Fatalf("想要一个带响应的握手错误，实际 %v", err)
	}
	b, _ := io.ReadAll(he.Response.Body)
	return he.Response, string(b)
}

// ---- 原始帧：用来制造 ws.Conn 不会发出的东西（分片中间插 ping、不加掩码、非法 UTF-8）----

var wsTestMask = [4]byte{0x11, 0x22, 0x33, 0x44}

func wsFrame(fin bool, op ws.Opcode, masked bool, payload string) []byte {
	h := ws.Header{Fin: fin, Op: op, Masked: masked, Mask: wsTestMask, Length: uint64(len(payload))}
	b := ws.AppendHeader(nil, h)
	start := len(b)
	b = append(b, payload...)
	if masked {
		ws.MaskBytes(wsTestMask, 0, b[start:])
	}
	return b
}

func readFrame(t *testing.T, nc net.Conn, br *bufio.Reader) (ws.Header, string) {
	t.Helper()
	_ = nc.SetReadDeadline(time.Now().Add(5 * time.Second))
	h, err := ws.ReadHeader(br)
	if err != nil {
		t.Fatal(err)
	}
	p := make([]byte, h.Length)
	if _, err := io.ReadFull(br, p); err != nil {
		t.Fatal(err)
	}
	return h, string(p)
}

func wsHeaders() []string {
	return []string{"Connection: Upgrade", "Upgrade: websocket", "Sec-WebSocket-Version: 13", "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ=="}
}

// rawHandshake 手写一个握手请求（Host 固定为 x），返回连接和响应。
func (r *rig) rawHandshake(path string, headers []string) (net.Conn, *bufio.Reader, *http.Response) {
	r.t.Helper()
	u, _ := url.Parse(r.srv.URL)
	nc, err := net.Dial("tcp", u.Host)
	if err != nil {
		r.t.Fatal(err)
	}
	r.t.Cleanup(func() { nc.Close() })
	fmt.Fprintf(nc, "GET %s HTTP/1.1\r\nHost: x\r\n%s\r\n\r\n", path, strings.Join(headers, "\r\n"))
	br := bufio.NewReader(nc)
	_ = nc.SetReadDeadline(time.Now().Add(5 * time.Second))
	resp, err := http.ReadResponse(br, nil)
	if err != nil {
		r.t.Fatal(err)
	}
	return nc, br, resp
}

func (r *rig) wsIdle(t *testing.T) {
	t.Helper()
	eventually(t, "没有活动的 WebSocket 会话", func() bool { return r.p.Stats().WSActive == 0 })
}

// ---- 转发 ----

func TestWebSocketMessagesFlowBothWaysAndKeepTheirKind(t *testing.T) {
	b := newWSBackend(t, nil, nil)
	r := newWSRig(t)
	c := r.mustDial(b.port, "/chat")

	big := bytes.Repeat([]byte("0123456789abcdef"), 64<<10) // 1 MiB
	cases := []struct {
		op   ws.Opcode
		data []byte
	}{
		{ws.OpText, []byte("hello")},
		{ws.OpBinary, []byte{0, 1, 2, 0xff, 0xfe}},
		{ws.OpText, nil}, // 空消息也是消息
		{ws.OpBinary, big},
	}
	for i, tc := range cases {
		if err := c.WriteMessage(tc.op, tc.data); err != nil {
			t.Fatal(err)
		}
		op, got, err := readWS(c)
		if err != nil || op != tc.op || got != string(tc.data) {
			t.Fatalf("#%d: op=%v len=%d err=%v", i, op, len(got), err)
		}
	}
	// 每条消息两个方向各转发一次。计数在写成功之后才加，客户端可能先于它读到回显，所以要等。
	eventually(t, "计数", func() bool { return r.p.Stats().WSMessages == 8 })
	st := r.p.Stats()
	if st.WSOpened != 1 || st.WSActive != 1 || st.Proxied != 1 || st.UpstreamErrors != 0 {
		t.Fatalf("%+v", st)
	}
	if got := b.messages(); len(got) != 4 || got[0] != "hello" || got[2] != "" || got[3] != "(1048576 bytes)" {
		t.Fatalf("后端收到 %q", got)
	}

	// 客户端正常关闭：状态码到达后端，会话结束，计数归零。
	if err := c.WriteClose(ws.CloseNormal, "done"); err != nil {
		t.Fatal(err)
	}
	_, _, err := readWS(c)
	wantClose(t, err, ws.CloseNormal, "done")
	wantClose(t, b.lastEnd(t), ws.CloseNormal, "done")
	r.wsIdle(t)
}

func TestFragmentedMessagesArriveWholeAndPingsAreAnsweredByTheIngress(t *testing.T) {
	b := newWSBackend(t, nil, nil)
	r := newWSRig(t)
	nc, br, resp := r.rawHandshake(fmt.Sprintf("/sbx/%d/chat", b.port), wsHeaders())
	if resp.StatusCode != 101 {
		t.Fatalf("%d", resp.StatusCode)
	}
	// 一条消息分三片，中间夹一个 ping。
	nc.Write(wsFrame(false, ws.OpText, true, "hel"))
	nc.Write(wsFrame(true, ws.OpPing, true, "p"))
	nc.Write(wsFrame(false, ws.OpContinuation, true, "l"))
	nc.Write(wsFrame(true, ws.OpContinuation, true, "o"))

	h, p := readFrame(t, nc, br)
	if h.Op != ws.OpPong || p != "p" || h.Masked {
		t.Fatalf("先到的应该是 ingress 自己回的 pong: %+v %q", h, p)
	}
	h, p = readFrame(t, nc, br)
	if h.Op != ws.OpText || !h.Fin || p != "hello" {
		t.Fatalf("回显应该是一条完整的消息: %+v %q", h, p)
	}
	// 后端看到的是一条重组之后的消息，而不是三片，更没有 ping。
	if got := b.messages(); len(got) != 1 || got[0] != "hello" {
		t.Fatalf("后端收到 %q", got)
	}
}

func TestPingsAreAnsweredEvenIfTheBackendIsStuck(t *testing.T) {
	release := make(chan struct{})
	b := newWSBackend(t, nil, func(_ *wsBackend, _ *ws.Conn, _ *http.Request) { <-release }) // 握手之后什么也不读
	t.Cleanup(func() { close(release) })
	r := newWSRig(t)
	nc, br, resp := r.rawHandshake(fmt.Sprintf("/sbx/%d/", b.port), wsHeaders())
	if resp.StatusCode != 101 {
		t.Fatalf("%d", resp.StatusCode)
	}
	nc.Write(wsFrame(true, ws.OpPing, true, "alive?"))
	if h, p := readFrame(t, nc, br); h.Op != ws.OpPong || p != "alive?" {
		t.Fatalf("%+v %q", h, p)
	}
}

func TestManyWebSocketSessionsDoNotCrossTalk(t *testing.T) {
	b := newWSBackend(t, nil, nil)
	r := newWSRig(t)
	const clients, msgs = 16, 40
	var wg sync.WaitGroup
	errs := make(chan error, clients)
	for i := 0; i < clients; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			c, _, err := r.wsDial(r.wsURL("sbx", b.port, "/c"), nil)
			if err != nil {
				errs <- err
				return
			}
			defer c.Close()
			for j := 0; j < msgs; j++ {
				want := fmt.Sprintf("client-%d-msg-%d", i, j)
				if err := c.WriteMessage(ws.OpText, []byte(want)); err != nil {
					errs <- err
					return
				}
				if _, got, err := readWS(c); err != nil || got != want {
					errs <- fmt.Errorf("client %d: 想要 %q，得到 %q %v", i, want, got, err)
					return
				}
			}
		}()
	}
	wg.Wait()
	close(errs)
	for err := range errs {
		t.Error(err)
	}
	r.wsIdle(t)
	if st := r.p.Stats(); st.WSOpened != clients || st.WSMessages != 2*clients*msgs {
		t.Fatalf("%+v", st)
	}
}

// ---- 关闭 ----

func TestCloseCodesAndReasonsReachTheOtherSideInBothDirections(t *testing.T) {
	// 客户端先关：4001 是应用自己的状态码，必须原样到达后端，而不是被改成 1000。
	b := newWSBackend(t, nil, nil)
	r := newWSRig(t)
	c := r.mustDial(b.port, "/")
	if err := c.WriteClose(4001, "client says bye"); err != nil {
		t.Fatal(err)
	}
	_, _, err := readWS(c)
	wantClose(t, err, 4001, "client says bye")
	wantClose(t, b.lastEnd(t), 4001, "client says bye")
	r.wsIdle(t)

	// 后端先关：1008 到达客户端。
	b2 := newWSBackend(t, nil, func(_ *wsBackend, c *ws.Conn, _ *http.Request) {
		_ = c.WriteClose(ws.ClosePolicyViolation, "no way")
		for {
			if _, _, err := c.ReadMessage(); err != nil {
				return
			}
		}
	})
	c2 := r.mustDial(b2.port, "/")
	_, _, err = readWS(c2)
	wantClose(t, err, ws.ClosePolicyViolation, "no way")
	r.wsIdle(t)

	// 没带状态码的关闭帧（1005）也原样转，不编造一个 1000。
	b3 := newWSBackend(t, nil, func(_ *wsBackend, c *ws.Conn, _ *http.Request) {
		_ = c.WriteClose(ws.CloseNoStatus, "")
		for {
			if _, _, err := c.ReadMessage(); err != nil {
				return
			}
		}
	})
	c3 := r.mustDial(b3.port, "/")
	_, _, err = readWS(c3)
	wantClose(t, err, ws.CloseNoStatus, "")
	r.wsIdle(t)
}

func TestAStuckPeerCannotKeepASessionAliveForever(t *testing.T) {
	release := make(chan struct{})
	b := newWSBackend(t, nil, func(_ *wsBackend, _ *ws.Conn, _ *http.Request) { <-release }) // 永远不回应关闭帧
	t.Cleanup(func() { close(release) })
	r := newWSRig(t, func(o *Options) { o.WebSocketCloseGrace = 100 * time.Millisecond })
	c := r.mustDial(b.port, "/")
	if err := c.WriteClose(ws.CloseNormal, ""); err != nil {
		t.Fatal(err)
	}
	_, _, err := readWS(c)
	wantClose(t, err, ws.CloseNormal, "") // 客户端那一头的回应来自 ingress 自己，不用等后端
	// 后端不回应：宽限期（100ms，不是默认的 2 秒）一到，ingress 强制关掉。
	start := time.Now()
	r.wsIdle(t)
	if d := time.Since(start); d > time.Second {
		t.Fatalf("会话过了 %v 才结束，宽限期选项没有生效", d)
	}
}

func TestAClientThatVanishesEndsTheBackendSessionWithoutAnInventedCloseCode(t *testing.T) {
	b := newWSBackend(t, nil, nil)
	r := newWSRig(t)
	c := r.mustDial(b.port, "/")
	if err := c.WriteMessage(ws.OpText, []byte("x")); err != nil {
		t.Fatal(err)
	}
	if _, _, err := readWS(c); err != nil {
		t.Fatal(err)
	}
	start := time.Now()
	c.NetConn().Close() // 直接断线，没有关闭帧
	notClose(t, b.lastEnd(t))
	// 断线没有关闭握手可等：后端应该马上看到，而不是等满宽限期（默认 2 秒）。
	if d := time.Since(start); d > time.Second {
		t.Fatalf("后端过了 %v 才看到客户端断线", d)
	}
	r.wsIdle(t)
}

func TestABackendThatDropsTheConnectionEndsTheClientSession(t *testing.T) {
	b := newWSBackend(t, nil, func(_ *wsBackend, c *ws.Conn, _ *http.Request) {
		c.ReadMessage()
		c.NetConn().Close() // 沙箱进程崩了：连接直接断
	})
	r := newWSRig(t)
	c := r.mustDial(b.port, "/")
	if err := c.WriteMessage(ws.OpText, []byte("x")); err != nil {
		t.Fatal(err)
	}
	_, _, err := readWS(c)
	notClose(t, err) // 客户端看到的是异常断开，而不是一个编造出来的"正常关闭"
	var ne net.Error
	if errors.As(err, &ne) && ne.Timeout() {
		t.Fatal("ingress 没有把后端的断开传给客户端")
	}
	r.wsIdle(t)
}

// ---- 大小限制与协议违规 ----

func TestAnOversizedMessageEndsTheSessionAndNeverReachesTheOtherSide(t *testing.T) {
	const limit = 1024
	b := newWSBackend(t, nil, nil)
	r := newWSRig(t, func(o *Options) { o.WebSocketMessageLimit = limit })

	// 客户端 → 后端。刚好等于上限的消息正常通过。
	c := r.mustDial(b.port, "/")
	if err := c.WriteMessage(ws.OpBinary, make([]byte, limit)); err != nil {
		t.Fatal(err)
	}
	if _, got, err := readWS(c); err != nil || len(got) != limit {
		t.Fatalf("上限之内的消息应该通过: %d %v", len(got), err)
	}
	if err := c.WriteMessage(ws.OpBinary, make([]byte, limit+1)); err != nil {
		t.Fatal(err)
	}
	_, _, err := readWS(c)
	wantClose(t, err, ws.CloseMessageTooBig, "")
	wantClose(t, b.lastEnd(t), ws.CloseMessageTooBig, "") // 后端也被告知了原因
	if got := b.messages(); len(got) != 1 {
		t.Fatalf("超限的消息不该到达后端: %q", got)
	}
	r.wsIdle(t)

	// 后端 → 客户端：同样的限制，同样的结果。
	b2 := newWSBackend(t, nil, func(b *wsBackend, c *ws.Conn, _ *http.Request) {
		_ = c.WriteMessage(ws.OpBinary, make([]byte, limit+1))
		b.echo(c, nil)
	})
	c2 := r.mustDial(b2.port, "/")
	_, _, err = readWS(c2)
	wantClose(t, err, ws.CloseMessageTooBig, "")
	wantClose(t, b2.lastEnd(t), ws.CloseMessageTooBig, "")
	r.wsIdle(t)
	if st := r.p.Stats(); st.WSTooBig != 2 || st.WSMessages != 2 {
		t.Fatalf("%+v", st)
	}
}

func TestProtocolViolationsAreStoppedAtTheIngress(t *testing.T) {
	b := newWSBackend(t, nil, nil)
	r := newWSRig(t)

	// 非法的 UTF-8：客户端得到 1007，后端得到 1002（它没做错事，但会话被我们终止了），且没有消息到达后端。
	nc, br, _ := r.rawHandshake(fmt.Sprintf("/sbx/%d/", b.port), wsHeaders())
	nc.Write(wsFrame(true, ws.OpText, true, "\xff\xfe"))
	h, p := readFrame(t, nc, br)
	if h.Op != ws.OpClose || len(p) < 2 || ws.CloseCode(uint16(p[0])<<8|uint16(p[1])) != ws.CloseInvalidPayload {
		t.Fatalf("%+v %q", h, p)
	}
	wantClose(t, b.lastEnd(t), ws.CloseProtocolError, "")
	r.wsIdle(t)

	// 客户端的帧没加掩码。
	nc2, br2, _ := r.rawHandshake(fmt.Sprintf("/sbx/%d/", b.port), wsHeaders())
	nc2.Write(wsFrame(true, ws.OpText, false, "naked"))
	h, p = readFrame(t, nc2, br2)
	if h.Op != ws.OpClose || len(p) < 2 || ws.CloseCode(uint16(p[0])<<8|uint16(p[1])) != ws.CloseProtocolError {
		t.Fatalf("%+v %q", h, p)
	}
	eventually(t, "第二个会话也结束", func() bool { return len(b.ended()) == 2 })
	wantClose(t, b.ended()[1], ws.CloseProtocolError, "")
	r.wsIdle(t)
	if got := b.messages(); len(got) != 0 {
		t.Fatalf("违规的消息不该到达后端: %q", got)
	}
}

// ---- 握手 ----

func TestTheBackendSeesTheRightHandshake(t *testing.T) {
	b := newWSBackend(t, func(r *http.Request) ws.AcceptOptions { return ws.AcceptOptions{Subprotocol: "chat"} }, nil)
	r := newWSRig(t)
	hdr := append(wsHeaders()[1:], // 去掉默认的 Connection，换成点名了 X-Secret 的
		"Connection: Upgrade, X-Secret", "X-Secret: leak",
		"Origin: https://app.example", "Cookie: sid=1", "Authorization: Bearer t", "X-Custom: c",
		"X-Forwarded-For: 6.6.6.6", "X-Forwarded-Host: evil.example", "Forwarded: for=6.6.6.6",
		"OpenSandbox-Ingress-To: other-9", "OPEN-SANDBOX-INGRESS: other-9", "OpenSandbox-Access-Renew: skip", "OpenSandbox-Skip-Activity: true",
		"Proxy-Authorization: x", "Keep-Alive: timeout=5",
		"Sec-WebSocket-Extensions: permessage-deflate", "Sec-WebSocket-Protocol: chat, superchat")
	_, _, resp := r.rawHandshake(fmt.Sprintf("/sbx/%d/a%%2Fb/c?x=1&y=%%20z", b.port), hdr)
	if resp.StatusCode != 101 {
		t.Fatalf("%d", resp.StatusCode)
	}
	if resp.Header.Get("Sec-WebSocket-Extensions") != "" {
		t.Fatalf("ingress 不支持任何扩展，不能在 101 里启用: %v", resp.Header)
	}
	if resp.Header.Get("Sec-WebSocket-Protocol") != "chat" || resp.Header.Get(HeaderPoweredBy) == "" {
		t.Fatalf("%v", resp.Header)
	}

	req := b.request(0)
	if req == nil {
		t.Fatal("后端没有收到握手")
	}
	if req.URL.EscapedPath() != "/a%2Fb/c" || req.URL.RawQuery != "x=1&y=%20z" {
		t.Fatalf("路径和查询串必须原样到达: %q ? %q", req.URL.EscapedPath(), req.URL.RawQuery)
	}
	if req.Host != fmt.Sprintf("127.0.0.1:%d", b.port) {
		t.Fatalf("Host=%q", req.Host)
	}
	for k, want := range map[string]string{
		"Origin": "https://app.example", "Cookie": "sid=1", "Authorization": "Bearer t", "X-Custom": "c",
		"X-Forwarded-For": "127.0.0.1", "X-Forwarded-Host": "x", "X-Forwarded-Proto": "http",
		"Sec-WebSocket-Protocol": "chat, superchat", "Upgrade": "websocket",
	} {
		if got := req.Header.Get(k); got != want {
			t.Errorf("%s=%q，想要 %q", k, got, want)
		}
	}
	for _, k := range []string{"X-Secret", "Forwarded", "OpenSandbox-Ingress-To", "Open-Sandbox-Ingress", "OpenSandbox-Access-Renew", "OpenSandbox-Skip-Activity", "Proxy-Authorization", "Keep-Alive", "Sec-WebSocket-Extensions"} {
		if v := req.Header.Values(k); len(v) != 0 {
			t.Errorf("后端不该看到 %s: %q", k, v)
		}
	}
	if v := req.Header.Values("X-Forwarded-For"); len(v) != 1 {
		t.Errorf("X-Forwarded-For 只能有我们写的那一条: %q", v)
	}
}

func TestForwardedForCanBeTrustedBehindAGatewayForWebSocketsToo(t *testing.T) {
	b := newWSBackend(t, nil, nil)
	r := newWSRig(t, func(o *Options) { o.TrustForwardedFor = true })
	_, _, resp := r.rawHandshake(fmt.Sprintf("/sbx/%d/", b.port), append(wsHeaders(), "X-Forwarded-For: 6.6.6.6, 7.7.7.7"))
	if resp.StatusCode != 101 {
		t.Fatalf("%d", resp.StatusCode)
	}
	if got := b.request(0).Header.Get("X-Forwarded-For"); got != "6.6.6.6, 7.7.7.7, 127.0.0.1" {
		t.Fatalf("X-Forwarded-For=%q", got)
	}
}

func TestSubprotocolsAreNegotiatedWithTheBackend(t *testing.T) {
	r := newWSRig(t)
	// 后端选了客户端通告的第二个。
	b := newWSBackend(t, func(*http.Request) ws.AcceptOptions { return ws.AcceptOptions{Subprotocol: "v2"} }, nil)
	c, _, err := r.wsDial(r.wsURL("sbx", b.port, "/"), nil, "v1", "v2")
	if err != nil {
		t.Fatal(err)
	}
	defer c.Close()
	if c.Subprotocol() != "v2" {
		t.Fatalf("客户端应该看到后端选的 v2，实际 %q", c.Subprotocol())
	}
	if got := b.request(0).Header.Get("Sec-WebSocket-Protocol"); got != "v1, v2" {
		t.Fatalf("后端应该看到客户端通告的全部: %q", got)
	}
	// 后端一个都不选：客户端也不该看到子协议。
	b2 := newWSBackend(t, nil, nil)
	c2, _, err := r.wsDial(r.wsURL("sbx", b2.port, "/"), nil, "v1", "v2")
	if err != nil {
		t.Fatal(err)
	}
	defer c2.Close()
	if c2.Subprotocol() != "" {
		t.Fatalf("%q", c2.Subprotocol())
	}
}

func TestSetCookieFromTheBackendHandshakeReachesTheClient(t *testing.T) {
	b := newWSBackend(t, func(*http.Request) ws.AcceptOptions {
		return ws.AcceptOptions{Header: http.Header{"Set-Cookie": {"a=1; Path=/; HttpOnly", "b=2"}}}
	}, nil)
	r := newWSRig(t)
	c, resp, err := r.wsDial(r.wsURL("sbx", b.port, "/"), nil)
	if err != nil {
		t.Fatal(err)
	}
	defer c.Close()
	if got := resp.Header.Values("Set-Cookie"); len(got) != 2 || got[0] != "a=1; Path=/; HttpOnly" || got[1] != "b=2" {
		t.Fatalf("Set-Cookie=%q", got)
	}
}

func TestABadClientHandshakeNeverTouchesTheBackend(t *testing.T) {
	l, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() { l.Close() })
	var conns atomic.Int64
	go func() {
		for {
			c, err := l.Accept()
			if err != nil {
				return
			}
			conns.Add(1)
			c.Close()
		}
	}()
	port := l.Addr().(*net.TCPAddr).Port
	r := newWSRig(t)

	replace := func(prefix, with string) []string {
		var out []string
		for _, h := range wsHeaders() {
			if strings.HasPrefix(h, prefix) {
				if with == "" {
					continue
				}
				h = with
			}
			out = append(out, h)
		}
		return out
	}
	for _, tc := range []struct {
		name string
		hdr  []string
		code int
		ver  string
	}{
		{"版本不对", replace("Sec-WebSocket-Version", "Sec-WebSocket-Version: 8"), 426, "13"},
		{"没有 key", replace("Sec-WebSocket-Key", ""), 400, ""},
		{"key 太短", replace("Sec-WebSocket-Key", "Sec-WebSocket-Key: c2hvcnQ="), 400, ""},
		{"key 不是 base64", replace("Sec-WebSocket-Key", "Sec-WebSocket-Key: !!!!!!!!!!!!!!!!!!!!!!=="), 400, ""},
	} {
		_, _, resp := r.rawHandshake(fmt.Sprintf("/sbx/%d/", port), tc.hdr)
		if resp.StatusCode != tc.code || resp.Header.Get("Sec-WebSocket-Version") != tc.ver {
			t.Errorf("%s: %d %v", tc.name, resp.StatusCode, resp.Header)
		}
	}
	never(t, 150*time.Millisecond, "后端被连接了", func() bool { return conns.Load() != 0 })
	if st := r.p.Stats(); st.WSBadHandshake != 4 || st.WSOpened != 0 || st.UpstreamErrors != 0 {
		t.Fatalf("%+v", st)
	}
}

func TestABackendRefusalIsPassedToTheClientAsIs(t *testing.T) {
	port := upstream(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("WWW-Authenticate", `Basic realm="vault"`)
		w.Header().Set("X-App", "yes")
		w.Header().Set("Keep-Alive", "timeout=9") // 逐跳头：只对 ingress 和后端之间那一跳有意义
		w.WriteHeader(http.StatusUnauthorized)
		io.WriteString(w, "login required")
	}))
	r := newWSRig(t)
	_, _, err := r.wsDial(r.wsURL("sbx", port, "/"), nil)
	resp, body := refusal(t, err)
	if resp.StatusCode != 401 || body != "login required" || resp.Header.Get("WWW-Authenticate") != `Basic realm="vault"` ||
		resp.Header.Get("X-App") != "yes" || resp.Header.Get(HeaderPoweredBy) == "" || resp.Header.Get("Keep-Alive") != "" {
		t.Fatalf("%d %q %v", resp.StatusCode, body, resp.Header)
	}
	if st := r.p.Stats(); st.WSRefused != 1 || st.WSOpened != 0 || st.UpstreamErrors != 0 {
		t.Fatalf("%+v", st)
	}
}

func TestADeadBackendIsA502ThatDoesNotLeakTheAddress(t *testing.T) {
	l, _ := net.Listen("tcp", "127.0.0.1:0")
	port := l.Addr().(*net.TCPAddr).Port
	l.Close()
	r := newWSRig(t)
	_, _, err := r.wsDial(r.wsURL("sbx", port, "/"), nil)
	resp, body := refusal(t, err)
	if resp.StatusCode != 502 || !strings.Contains(body, "sandbox upstream unavailable") ||
		strings.Contains(body, "127.0.0.1") || strings.Contains(body, strconv.Itoa(port)) {
		t.Fatalf("%d %q", resp.StatusCode, body)
	}
	if st := r.p.Stats(); st.UpstreamErrors != 1 || st.WSRefused != 0 {
		t.Fatalf("%+v", st)
	}
}

// ---- 访问控制 ----

func TestAccessControlRunsBeforeTheBackendIsDialed(t *testing.T) {
	b := newWSBackend(t, nil, nil)
	keys := map[string][]byte{"k": []byte("ws-signing-secret")}
	v := &Verifier{Keys: keys}
	r := newRig(t, ModeURI, func(o *Options) { o.Verifier = v })
	r.fc.set("vault", func() (*Endpoint, error) {
		return &Endpoint{Host: "127.0.0.1", SecureAccessToken: "s3cret"}, nil
	})

	// 没带凭据、令牌不对：401，而且后端一次握手都没有收到。
	for name, hdr := range map[string]http.Header{"没带": nil, "错的": {HeaderSecureAccess: {"s3cre"}}} {
		_, _, err := r.wsDial(r.wsURL("vault", b.port, "/chat"), hdr)
		if resp, body := refusal(t, err); resp.StatusCode != 401 {
			t.Errorf("%s: %d %q", name, resp.StatusCode, body)
		}
	}
	// 过期的签名链接。
	old, _ := v.SignedPath("k", "vault", b.port, time.Now().Add(-time.Second))
	u, _ := url.Parse(r.srv.URL + old + "/chat")
	_, _, err := r.wsDial(u, nil)
	if resp, body := refusal(t, err); resp.StatusCode != 401 || !strings.Contains(body, "access expired") {
		t.Fatalf("%d %q", resp.StatusCode, body)
	}
	never(t, 100*time.Millisecond, "被拒绝的请求到了后端", func() bool { return b.handshakes.Load() != 0 })

	// 令牌头：通过，而且令牌不会交给沙箱里的应用。
	c, _, err := r.wsDial(r.wsURL("vault", b.port, "/chat"), http.Header{HeaderSecureAccess: {"s3cret"}})
	if err != nil {
		t.Fatal(err)
	}
	c.WriteMessage(ws.OpText, []byte("hi"))
	if _, got, err := readWS(c); err != nil || got != "hi" {
		t.Fatalf("%q %v", got, err)
	}
	c.Close()
	if got := b.request(0).Header.Values(HeaderSecureAccess); len(got) != 0 {
		t.Fatalf("令牌被转发给了沙箱: %q", got)
	}

	// 签名链接：浏览器的 WebSocket 构造函数不能带自定义头，这是它唯一能用的凭据。
	pre, _ := v.SignedPath("k", "vault", b.port, time.Now().Add(time.Minute))
	u, _ = url.Parse(r.srv.URL + pre + "/chat?q=1")
	c2, _, err := r.wsDial(u, nil)
	if err != nil {
		t.Fatal(err)
	}
	defer c2.Close()
	req := b.request(1)
	if req == nil || req.URL.Path != "/chat" || req.URL.RawQuery != "q=1" {
		t.Fatalf("签名的两段不该到达沙箱: %+v", req)
	}
	if st := r.p.Stats(); st.Denied != 3 || st.WSOpened != 2 {
		t.Fatalf("%+v", st)
	}
}

// 令牌头在场时，路径里那两段不是签名，是应用自己的路径——WebSocket 路径上同样如此。
func TestWithATokenHeaderTheSignedLookingSegmentsAreJustThePath(t *testing.T) {
	b := newWSBackend(t, nil, nil)
	r := newRig(t, ModeURI, func(o *Options) { o.Verifier = &Verifier{Keys: map[string][]byte{"k": []byte("x")}} })
	r.fc.set("vault", func() (*Endpoint, error) {
		return &Endpoint{Host: "127.0.0.1", SecureAccessToken: "s3cret"}, nil
	})
	c, _, err := r.wsDial(r.wsURL("vault", b.port, "/1234/abcdef/rest"), http.Header{HeaderSecureAccess: {"s3cret"}})
	if err != nil {
		t.Fatal(err)
	}
	defer c.Close()
	if got := b.request(0).URL.Path; got != "/1234/abcdef/rest" {
		t.Fatalf("path=%q", got)
	}
}

// ---- 关闭服务 ----

func TestShutdownTellsEverySessionThatTheServiceIsGoingAway(t *testing.T) {
	b := newWSBackend(t, nil, nil)
	r := newWSRig(t)
	const n = 3
	type result struct{ err error }
	res := make(chan result, n)
	for i := 0; i < n; i++ {
		c := r.mustDial(b.port, "/")
		go func() {
			_, _, err := readWS(c)
			res <- result{err}
		}()
	}
	eventually(t, "三个会话都建好了", func() bool { return r.p.Stats().WSActive == n })

	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	if err := r.p.Shutdown(ctx); err != nil {
		t.Fatal(err)
	}
	// Shutdown 返回的时候会话必须已经全部结束——这就是"等它们"的意思。
	if st := r.p.Stats(); st.WSActive != 0 {
		t.Fatalf("Shutdown 返回时还有活动的会话: %+v", st)
	}
	for i := 0; i < n; i++ {
		wantClose(t, (<-res).err, ws.CloseGoingAway, "ingress is shutting down")
	}
	eventually(t, "后端都收到了 1001", func() bool { return len(b.ended()) == n })
	for _, e := range b.ended() {
		wantClose(t, e, ws.CloseGoingAway, "")
	}
	if st := r.p.Stats(); st.WSActive != 0 {
		t.Fatalf("%+v", st)
	}

	// 关闭之后到达的新连接：握手完成，立刻被告知 1001——而不是悄悄加入一个没人等的会话。
	c := r.mustDial(b.port, "/")
	_, _, err := readWS(c)
	wantClose(t, err, ws.CloseGoingAway, "")
}

func TestShutdownGivesUpOnAClientThatDoesNotAnswer(t *testing.T) {
	b := newWSBackend(t, nil, nil)
	// 宽限期设成一小时：会话不能靠 relay 自己的宽限期结束，只能靠 Shutdown 强制关。
	r := newWSRig(t, func(o *Options) { o.WebSocketCloseGrace = time.Hour })
	c := r.mustDial(b.port, "/") // 这个客户端不读，就不会回应关闭帧
	_ = c
	eventually(t, "会话建好", func() bool { return r.p.Stats().WSActive == 1 })

	ctx, cancel := context.WithTimeout(context.Background(), 200*time.Millisecond)
	defer cancel()
	res := make(chan error, 1)
	go func() { res <- r.p.Shutdown(ctx) }()
	select {
	case err := <-res:
		if !errors.Is(err, context.DeadlineExceeded) {
			t.Fatalf("err=%v", err)
		}
	case <-time.After(3 * time.Second):
		t.Fatal("Shutdown 没有按 ctx 的期限返回")
	}
	if st := r.p.Stats(); st.WSActive != 0 {
		t.Fatalf("超时之后会话应该已经被强制关掉: %+v", st)
	}
}

// ---- 握手期间的失败 ----

// hungBackend 接受 TCP 连接，然后什么也不说——一个启动到一半卡住的沙箱。
func hungBackend(t *testing.T) int {
	t.Helper()
	l, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		t.Fatal(err)
	}
	var mu sync.Mutex
	var held []net.Conn
	t.Cleanup(func() {
		l.Close()
		mu.Lock()
		for _, c := range held {
			c.Close()
		}
		mu.Unlock()
	})
	go func() {
		for {
			c, err := l.Accept()
			if err != nil {
				return
			}
			mu.Lock()
			held = append(held, c)
			mu.Unlock()
		}
	}()
	return l.Addr().(*net.TCPAddr).Port
}

func TestABackendThatNeverAnswersTheHandshakeIsA502NotAHang(t *testing.T) {
	port := hungBackend(t)
	r := newWSRig(t, func(o *Options) { o.WebSocketHandshakeTimeout = 150 * time.Millisecond })
	start := time.Now()
	_, _, err := r.wsDial(r.wsURL("sbx", port, "/"), nil)
	resp, _ := refusal(t, err)
	if resp.StatusCode != 502 {
		t.Fatalf("%d", resp.StatusCode)
	}
	if d := time.Since(start); d > 2*time.Second {
		t.Fatalf("握手超时选项没有生效：等了 %v", d)
	}
	if st := r.p.Stats(); st.UpstreamErrors != 1 || st.ClientAborts != 0 {
		t.Fatalf("%+v", st)
	}
}

func TestAClientThatGivesUpDuringTheHandshakeIsNotTheBackendsFault(t *testing.T) {
	port := hungBackend(t)
	r := newWSRig(t)
	u, _ := url.Parse(r.srv.URL)
	nc, err := net.Dial("tcp", u.Host)
	if err != nil {
		t.Fatal(err)
	}
	defer nc.Close()
	fmt.Fprintf(nc, "GET /sbx/%d/ HTTP/1.1\r\nHost: x\r\n%s\r\n\r\n", port, strings.Join(wsHeaders(), "\r\n"))
	eventually(t, "ingress 已经在等后端", func() bool { return r.p.Stats().Proxied == 1 })
	nc.Close() // 客户端不等了
	eventually(t, "记为客户端离开", func() bool { return r.p.Stats().ClientAborts == 1 })
	if st := r.p.Stats(); st.UpstreamErrors != 0 {
		t.Fatalf("客户端自己走了，不是沙箱的错: %+v", st)
	}
}
```

### 端到端

和前几课一样：真调度、真进程、真 ingress。沙箱进程（测试二进制自己）多了一个 `/ws` 回显处理器，回显时带上 Pod 的名字。测试创建一个带令牌的沙箱，用令牌头建立 WebSocket、用签名链接再建一个，两个都能收到 `vault-0: …`；没有凭据得到 401；然后**删除沙箱**——kubelet 杀掉进程，两个客户端都必须看到连接结束（而不是永远挂着）。

**修改 `ingress/e2e_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	"example.com/miniosb/internal/kubetest"
```

新：

```go
	"example.com/miniosb/ingress/ws"
	"example.com/miniosb/internal/kubetest"
```

旧：

```go
	mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
```

新：

```go
	mux.HandleFunc("/ws", func(w http.ResponseWriter, r *http.Request) { // 沙箱里的 WebSocket 回显服务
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
			if c.WriteMessage(op, append([]byte(name+": "), m...)) != nil {
				return
			}
		}
	})
	mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
```

**新建 `ingress/ws_e2e_test.go`**

```go
package ingress

import (
	"context"
	"errors"
	"fmt"
	"net"
	"net/http"
	"net/url"
	"testing"
	"time"

	"example.com/miniosb/ingress/ws"
	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/core"
)

// 真调度、真进程、真 ingress：客户端的 WebSocket 经过 ingress 到达一个由 kubelet 启动的沙箱进程，
// 三种访问方式都走一遍，最后杀掉沙箱，客户端必须看到连接断开。
func TestEndToEndWebSocketReachesARealSandboxProcessAndNoticesItsDeath(t *testing.T) {
	s := newStack(t)
	s.create("batchsandboxes", &api.Object{Metadata: api.ObjectMeta{
		Name: "vault", Namespace: "default", Annotations: map[string]string{AnnotationAccessToken: "s3cret"},
	}}, core.BatchSandboxSpec{Replicas: one(), Template: s.template()})

	dial := func(path string, hdr http.Header) (*ws.Conn, *http.Response, error) {
		u, err := url.Parse(s.ingress.URL + path)
		if err != nil {
			t.Fatal(err)
		}
		return ws.Dial(context.Background(), u, ws.DialOptions{Header: hdr, Timeout: 5 * time.Second})
	}
	echo := func(c *ws.Conn, msg string) string {
		t.Helper()
		if err := c.WriteMessage(ws.OpText, []byte(msg)); err != nil {
			t.Fatal(err)
		}
		_ = c.NetConn().SetReadDeadline(time.Now().Add(5 * time.Second))
		_, m, err := c.ReadMessage()
		if err != nil {
			t.Fatal(err)
		}
		return string(m)
	}

	// 就绪之前：404 / 503；就绪之后：握手成功，消息经过真进程回来，带着 Pod 的名字。
	var c *ws.Conn
	eventually(t, "WebSocket 握手成功", func() bool {
		p := s.hostPort("vault-0")
		if p == 0 {
			return false
		}
		cc, _, err := dial(fmt.Sprintf("/vault/%d/ws", p), http.Header{HeaderSecureAccess: {"s3cret"}})
		if err != nil {
			return false
		}
		c = cc
		return true
	})
	defer c.Close()
	port := s.hostPort("vault-0")
	if got := echo(c, "hi"); got != "vault-0: hi" {
		t.Fatalf("%q", got)
	}

	// 没有凭据：401，进程里的 /ws 一次也没被问到。
	_, _, err := dial(fmt.Sprintf("/vault/%d/ws", port), nil)
	if resp, _ := refusal(t, err); resp.StatusCode != 401 {
		t.Fatalf("%d", resp.StatusCode)
	}
	// 签名链接。
	pre, err := (&Verifier{Keys: e2eKeys}).SignedPath("k", "vault", port, time.Now().Add(time.Minute))
	if err != nil {
		t.Fatal(err)
	}
	c2, _, err := dial(pre+"/ws", nil)
	if err != nil {
		t.Fatal(err)
	}
	defer c2.Close()
	if got := echo(c2, "signed"); got != "vault-0: signed" {
		t.Fatalf("%q", got)
	}
	if st := s.proxy.Stats(); st.WSOpened != 2 || st.WSActive != 2 || st.Denied != 1 {
		t.Fatalf("%+v", st)
	}

	// 删除沙箱 → kubelet 杀掉进程 → 后端连接断开 → 两个客户端都应该看到连接结束，而不是永远挂着。
	if err := s.e.Client.Resource("batchsandboxes").Delete(context.Background(), "default", "vault"); err != nil {
		t.Fatal(err)
	}
	for i, cc := range []*ws.Conn{c, c2} {
		_ = cc.NetConn().SetReadDeadline(time.Now().Add(15 * time.Second))
		_, _, err := cc.ReadMessage()
		var ne net.Error
		if err == nil || (errors.As(err, &ne) && ne.Timeout()) {
			t.Fatalf("客户端 %d 没有看到连接结束: %v", i, err)
		}
	}
	eventually(t, "会话计数归零", func() bool { return s.proxy.Stats().WSActive == 0 })
}
```

### 命令入口

`cmd/ingress` 在收到信号时先 `px.Shutdown`（让 WebSocket 会话收到 `1001`），再 `srv.Shutdown`（停止监听、等普通请求结束）。两个调用共用同一个带期限的 `sctx`。`http.Server.Shutdown` 不跟踪已经劫持的连接，所以光调它是不够的；先通知 WebSocket 客户端，它们可以在普通请求还在排空的时候就开始重连。

**修改 `cmd/ingress/main.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
		_ = srv.Shutdown(sctx) // 注意：已升级（WebSocket）的连接不归 Shutdown 管，进程退出时它们才会断
```

新：

```go
		// 先让 WebSocket 会话收到 1001（客户端据此知道该重连），再等普通请求结束。
		// http.Server.Shutdown 管不了已经 Hijack 的连接。
		_ = px.Shutdown(sctx)
		_ = srv.Shutdown(sctx)
```

运行：

```bash
gofmt -l ingress/ cmd/ ; go vet ./ingress/... ./cmd/... && go test -race -count=1 -v -run 'WebSocket|Fragmented|Pings|CloseCodes|StuckPeer|Vanishes|Drops|Oversized|ProtocolViolations|BackendSees|Trusted|Subprotocols|SetCookie|BadClient|Refusal|DeadBackend|NeverAnswers|GivesUp|AccessControl|SignedLooking|Shutdown' ./ingress/ 2>&1 | grep -E '^(--- |ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestForwardedForCanBeTrustedBehindAGateway (0.00s)
--- PASS: TestSandboxesWithoutATokenIgnoreAccessControlEntirely (0.01s)
--- PASS: TestEndToEndWebSocketReachesARealSandboxProcessAndNoticesItsDeath (0.14s)
--- PASS: TestWebSocketMessagesFlowBothWaysAndKeepTheirKind (0.29s)
--- PASS: TestFragmentedMessagesArriveWholeAndPingsAreAnsweredByTheIngress (0.00s)
--- PASS: TestPingsAreAnsweredEvenIfTheBackendIsStuck (0.00s)
--- PASS: TestManyWebSocketSessionsDoNotCrossTalk (0.06s)
--- PASS: TestCloseCodesAndReasonsReachTheOtherSideInBothDirections (0.03s)
--- PASS: TestAStuckPeerCannotKeepASessionAliveForever (0.11s)
--- PASS: TestAClientThatVanishesEndsTheBackendSessionWithoutAnInventedCloseCode (0.01s)
--- PASS: TestABackendThatDropsTheConnectionEndsTheClientSession (0.01s)
--- PASS: TestAnOversizedMessageEndsTheSessionAndNeverReachesTheOtherSide (0.01s)
--- PASS: TestProtocolViolationsAreStoppedAtTheIngress (0.02s)
--- PASS: TestTheBackendSeesTheRightHandshake (0.00s)
--- PASS: TestForwardedForCanBeTrustedBehindAGatewayForWebSocketsToo (0.00s)
--- PASS: TestSubprotocolsAreNegotiatedWithTheBackend (0.00s)
--- PASS: TestSetCookieFromTheBackendHandshakeReachesTheClient (0.00s)
--- PASS: TestABadClientHandshakeNeverTouchesTheBackend (0.15s)
--- PASS: TestABackendRefusalIsPassedToTheClientAsIs (0.01s)
--- PASS: TestADeadBackendIsA502ThatDoesNotLeakTheAddress (0.00s)
--- PASS: TestAccessControlRunsBeforeTheBackendIsDialed (0.11s)
--- PASS: TestWithATokenHeaderTheSignedLookingSegmentsAreJustThePath (0.00s)
--- PASS: TestShutdownTellsEverySessionThatTheServiceIsGoingAway (0.01s)
--- PASS: TestShutdownGivesUpOnAClientThatDoesNotAnswer (0.20s)
--- PASS: TestABackendThatNeverAnswersTheHandshakeIsA502NotAHang (0.15s)
--- PASS: TestAClientThatGivesUpDuringTheHandshakeIsNotTheBackendsFault (0.01s)
PASS
ok  	example.com/miniosb/ingress	2.477s
```

## 第 5 步：重复运行与竞态

并发代码的 bug 经常十次里出现一次。`-race -count=15` 把整组 WebSocket 测试跑十五遍。

运行：

```bash
go test -race -count=15 -run 'WebSocket|Fragmented|Pings|CloseCodes|StuckPeer|Vanishes|Drops|Oversized|ProtocolViolations|BackendSees|Subprotocols|SetCookie|BadClient|Refusal|DeadBackend|NeverAnswers|GivesUp|AccessControl|SignedLooking|Shutdown' ./ingress/ 2>&1 | tail -5
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/ingress	22.520s
```

## 第 6 步：变异验证

55 个变异，每个拆掉一条保护，要求测试变红（必须是真正的 `--- FAIL` 或 panic；编译失败不算）。按保护的内容分：

- **分流与握手**：WebSocket 不单独处理 / 不先校验客户端就拨后端 / 畸形握手不计数 / 给后端的 `Host` 错 / 转义被解开 / 查询串丢 / 子协议两个方向各一个 / `Set-Cookie` 丢 / `PowerBy` 头；
- **头**：逐跳头 / `Connection` 点名的头 / 扩展 / 路由头 / 访问令牌 / `Forwarded` / `Origin` 被误丢 / `X-Forwarded-*` 各自 / 信任与不信任网关；
- **大小与超时**：两个方向的上限各自 / 选项被忽略 / 握手超时 / `ctx`；
- **握手失败**：后端拒绝不透传 / 不计数 / 逐跳头泄漏 / 502 正文带内部地址 / 不计数 / 客户端离开被算成上游错误；
- **会话与关闭**：计数 / 关闭码被换成 1000 / 原因被丢 / 超限与协议错误不通知另一端 / 状态码错 / **断线也等满宽限期** / 宽限期永远不到 / 选项被忽略 / 断线只关一头；
- **Shutdown**：之后仍接受新会话 / 不标记关闭中 / 不发 1001 / 新连接不通知 / 超时不强制关 / 不返回 ctx 的错误 / 不等会话结束；
- **`ws` 包**：握手错误的头丢失 / key 长度不检查。

**新建 `demo/mutate-ws-proxy.sh`**

```bash
#!/usr/bin/env bash
# 变异测试（O.25）：逐个拆掉 WebSocket 代理里的保护，确认对应的测试会变红。
set -u
src=$(cd "$(dirname "$0")/.." && pwd)
rc=0

try() { # try <描述> <相对 ingress/ 的文件> <sed 表达式> <要运行的测试正则>
  local desc=$1 file=$2 expr=$3 pat=$4 tmp
  tmp=$(mktemp -d)
  mkdir -p "$tmp/m" && cp -r "$src/go.mod" "$src/kube" "$src/internal" "$src/ingress" "$tmp/m/"
  sed -i "$expr" "$tmp/m/ingress/$file"
  if diff -q "$src/ingress/$file" "$tmp/m/ingress/$file" >/dev/null; then
    echo "✗ 变异没有生效（sed 没匹配到）: $desc"; rc=1; rm -rf "$tmp"; return
  fi
  if (cd "$tmp/m" && go test -count=1 -timeout 90s -run "$pat" ./ingress/ ./ingress/ws/ >"$tmp/out" 2>&1); then
    echo "✗ 变异存活（测试没有发现）: $desc"; rc=1
  elif grep -q "\[build failed\]" "$tmp/out"; then
    echo "✗ 变异根本没编译过，这不算被抓住: $desc"; rc=1; head -3 "$tmp/out" | sed 's/^/    /'
  else
    echo "✓ 变异被抓住: $desc"
    grep -m1 -E -- "--- FAIL|panic" "$tmp/out" | sed 's/^/    /'
  fi
  rm -rf "$tmp"
}

W=wsproxy.go
FLOW='TestWebSocketMessagesFlow|TestFragmented|TestManyWebSocket'
CLOSE='TestCloseCodes|TestAStuckPeer|TestAClientThatVanishes|TestABackendThatDrops'
LIM='TestAnOversized'
HS='TestTheBackendSeesTheRightHandshake|TestForwardedForCanBeTrusted|TestSubprotocols|TestSetCookie'
BAD='TestABadClientHandshake'
FAIL='TestABackendRefusal|TestADeadBackend|TestABackendThatNeverAnswers|TestAClientThatGivesUp'
SD='TestShutdown'

# ---- 分流与握手 ----
try "WebSocket 不单独处理，仍交给透明隧道" proxy.go 's/^\tif ws.IsUpgrade(r) {$/\tif false \&\& ws.IsUpgrade(r) {/' "$FLOW|$HS"
try "不先校验客户端的握手就去拨后端" $W 's/if _, herr := ws.CheckUpgrade(r); herr != nil {/if _, herr := ws.CheckUpgrade(r); herr != nil \&\& false {/' "$BAD"
try "畸形握手不计数" $W 's/p.n.wsBadHandshake.Add(1)/_ = p/' "$BAD"
try "给后端的 Host 是客户端的 Host" $W 's/Host: upstream.Host, Subprotocols/Host: r.Host, Subprotocols/' "$HS"
try "路径里的转义被解开" $W 's/, RawPath: route.RawPath//' "$HS"
try "查询串丢失" $W 's/, RawQuery: r.URL.RawQuery}/}/' "$HS"
try "不把客户端的子协议通告给后端" $W 's/Subprotocols: ws.Subprotocols(r.Header),/Subprotocols: nil,/' "$HS"
try "不把后端选定的子协议告诉客户端" $W 's/Subprotocol: back.Subprotocol(),/Subprotocol: "",/' "$HS"
try "后端握手时的 Set-Cookie 被丢掉" $W 's/range resp.Header.Values("Set-Cookie")/range resp.Header.Values("Set-Cookie-x")/' "$HS"
try "101 响应没有 PowerBy 头" $W 's/hdr := http.Header{HeaderPoweredBy: {"OpenSandbox-ingress"}}/hdr := http.Header{}/' "$HS"

# ---- 头 ----
try "逐跳头原样转给后端" $W '0,/range hopByHop {/s//range hopByHop[:0] {/' "$HS"
try "Connection 里点名的头原样转给后端" $W 's/drop\[http.CanonicalHeaderKey(tok)\] = true/_ = tok/' "$HS"
try "客户端协商的扩展转给后端" $W 's/"Sec-WebSocket-Key", "Sec-WebSocket-Version", "Sec-WebSocket-Extensions", /"Sec-WebSocket-Key", "Sec-WebSocket-Version", /' "$HS"
try "写给 ingress 的路由头转给后端" $W 's/HeaderIngressTo, HeaderIngressToDeprecated, HeaderAccessRenew, HeaderSkipActivity, HeaderSecureAccess,/HeaderSecureAccess,/' "$HS"
try "访问令牌转给后端" $W 's/HeaderAccessRenew, HeaderSkipActivity, HeaderSecureAccess,/HeaderAccessRenew, HeaderSkipActivity,/' "TestAccessControlRunsBefore"
try "客户端自报的 Forwarded 转给后端" $W 's/"Forwarded", "X-Forwarded-For"/"X-Forwarded-For"/' "$HS"
try "Origin 被当作逐跳头丢掉" $W 's/"Forwarded", "X-Forwarded-For"/"Origin", "Forwarded", "X-Forwarded-For"/' "$HS"
try "不写 X-Forwarded-For" $W 's/out.Set("X-Forwarded-For", xff)/_ = xff/' "$HS"
try "不写 X-Forwarded-Host" $W 's/out.Set("X-Forwarded-Host", r.Host)/_ = r/' "$HS"
try "不写 X-Forwarded-Proto" $W 's/out.Set("X-Forwarded-Proto", "http")/_ = out/' "$HS"
try "无条件相信客户端的 X-Forwarded-For" $W 's/if p.opt.TrustForwardedFor {/if true {/' "$HS"
try "不相信网关的 X-Forwarded-For" $W 's/if p.opt.TrustForwardedFor {/if false {/' "$HS"

# ---- 大小限制与超时 ----
try "后端那一头不设消息上限" $W 's/ReadLimit: p.wsLimit(), Timeout: timeout,/Timeout: timeout,/' "$LIM"
try "客户端那一头不设消息上限" $W 's/Header: hdr, ReadLimit: p.wsLimit()})/Header: hdr})/' "$LIM"
try "消息上限选项被忽略" $W 's/if p.opt.WebSocketMessageLimit > 0 {/if false {/' "$LIM"
try "握手超时选项被忽略" $W 's/Timeout: timeout, Dialer/Timeout: 0, Dialer/' "TestABackendThatNeverAnswers"
try "拨号不带客户端的 ctx" $W 's/ws.Dial(r.Context(), target/ws.Dial(context.Background(), target/' "TestAClientThatGivesUp"

# ---- 握手失败 ----
try "后端的拒绝变成笼统的 502" $W 's/if errors.As(err, \&he) \&\& he.Response != nil {/if false \&\& errors.As(err, \&he) \&\& he.Response != nil {/' "$FAIL"
try "后端拒绝不计数" $W 's/p.n.wsRefused.Add(1)/_ = p/' "$FAIL"
try "拒绝响应里的逐跳头原样转给客户端" $W '/skip := map\[string\]bool/,/^\t\t}$/s/range hopByHop {/range hopByHop[:0] {/' "TestABackendRefusal"
try "502 的正文带着内部地址" $W 's/http.Error(w, "OpenSandbox Ingress: sandbox upstream unavailable", http.StatusBadGateway)/http.Error(w, "OpenSandbox Ingress: "+err.Error(), http.StatusBadGateway)/' "$FAIL"
try "后端连不上不计数" $W 's/p.n.upstreamErrors.Add(1)/_ = p/' "$FAIL"
try "客户端中途离开被算成上游错误" $W 's/if r.Context().Err() != nil {/if false {/' "$FAIL"

# ---- 会话与关闭 ----
try "会话不计入 WSOpened" $W 's/p.n.wsOpened.Add(1)/_ = p/' "$FLOW"
try "会话不计入 WSActive" $W 's/^\tp.n.wsActive.Add(1)$/\t_ = p/' "$FLOW|$SD"
try "转发的消息不计数" $W 's/p.n.wsMessages.Add(1)/_ = p/' "$FLOW"
try "对方的关闭码被换成 1000" $W 's/_ = dst.WriteClose(ce.Code, ce.Reason)/_ = dst.WriteClose(ws.CloseNormal, ce.Reason)/' "TestCloseCodes"
try "对方的关闭原因被丢掉" $W 's/_ = dst.WriteClose(ce.Code, ce.Reason)/_ = dst.WriteClose(ce.Code, "")/' "TestCloseCodes"
try "消息过大不通知另一端" $W 's/^\t\t_ = dst.WriteClose(ws.CloseMessageTooBig, .*$/\t\t_ = dst/' "$LIM"
try "消息过大不计数" $W 's/p.n.wsTooBig.Add(1)/_ = p/' "$LIM"
try "协议违规不通知另一端" $W 's/case errors.As(err, new(ws.ProtocolError)):/case false:/' "TestProtocolViolations"
try "协议违规通知的状态码不是 1002" $W 's/_ = dst.WriteClose(ws.CloseProtocolError, "protocol error on the other side")/_ = dst.WriteClose(ws.CloseNormal, "protocol error on the other side")/' "TestProtocolViolations"
try "断线也等满宽限期" $W 's/^\tif !<-done {$/\tif !<-done \&\& false {/' "TestAClientThatVanishes|TestABackendThatDrops"
try "宽限期永远不到" $W 's/t := time.NewTimer(grace)/t := time.NewTimer(time.Hour)/' "TestAStuckPeer"
try "宽限期选项被忽略" $W 's/^\tif grace <= 0 {$/\tif true {/' "TestAStuckPeer"
try "断线时只关一头" $W '0,/^\t\ts.back.Close()$/s//\t\t_ = s/' "TestAClientThatVanishes"

# ---- Shutdown ----
try "Shutdown 之后仍接受新会话" $W 's/^\tif g.closing {$/\tif false {/' "$SD"
try "Shutdown 不标记关闭中" $W 's/^\tg.closing = true$/\t_ = g/' "$SD"
try "Shutdown 不发 1001" $W 's/_ = s.client.WriteClose(ws.CloseGoingAway, "ingress is shutting down")$/_ = s/;s/_ = s.back.WriteClose(ws.CloseGoingAway, "ingress is shutting down")$/_ = s/' "TestShutdownTells"
try "关闭中的新连接不通知 1001" $W 's/^\t\t_ = client.WriteClose(ws.CloseGoingAway, "ingress is shutting down")$/\t\t_ = client/' "TestShutdownTells"
try "Shutdown 超时之后不强制关" $W 's/^\t\t\ts.client.Close()$/\t\t\t_ = s/;s/^\t\t\ts.back.Close()$/\t\t\t_ = s/' "TestShutdownGivesUp"
try "Shutdown 超时不返回 ctx 的错误" $W 's/^\t\treturn ctx.Err()$/\t\treturn nil/' "TestShutdownGivesUp"
try "Shutdown 不等会话结束" $W 's/go func() { g.wg.Wait(); close(done) }()/go func() { close(done) }()/' "TestShutdownTells"

# ---- ws 包：把校验拆出来之后的两处 ----
try "握手错误的头（Allow / Sec-WebSocket-Version）丢失" ws/handshake.go 's/w.Header()\[k\] = vs/_, _ = k, vs/' "TestAcceptRefuses|TestABadClientHandshake"
try "Key 长度不检查" ws/handshake.go 's/len(raw) != 16 {/len(raw) < 0 {/' "TestAcceptRefuses|TestABadClientHandshake"

exit $rc
```

运行：

```bash
bash demo/mutate-ws-proxy.sh 2>&1 | grep -v '^    '
```

你应该看到（节选，时间/数字会略有出入）：

```
✓ 变异被抓住: WebSocket 不单独处理，仍交给透明隧道
✓ 变异被抓住: 不先校验客户端的握手就去拨后端
✓ 变异被抓住: 畸形握手不计数
✓ 变异被抓住: 给后端的 Host 是客户端的 Host
✓ 变异被抓住: 路径里的转义被解开
✓ 变异被抓住: 查询串丢失
✓ 变异被抓住: 不把客户端的子协议通告给后端
✓ 变异被抓住: 不把后端选定的子协议告诉客户端
✓ 变异被抓住: 后端握手时的 Set-Cookie 被丢掉
✓ 变异被抓住: 101 响应没有 PowerBy 头
✓ 变异被抓住: 逐跳头原样转给后端
✓ 变异被抓住: Connection 里点名的头原样转给后端
✓ 变异被抓住: 客户端协商的扩展转给后端
✓ 变异被抓住: 写给 ingress 的路由头转给后端
✓ 变异被抓住: 访问令牌转给后端
✓ 变异被抓住: 客户端自报的 Forwarded 转给后端
✓ 变异被抓住: Origin 被当作逐跳头丢掉
✓ 变异被抓住: 不写 X-Forwarded-For
✓ 变异被抓住: 不写 X-Forwarded-Host
✓ 变异被抓住: 不写 X-Forwarded-Proto
✓ 变异被抓住: 无条件相信客户端的 X-Forwarded-For
✓ 变异被抓住: 不相信网关的 X-Forwarded-For
✓ 变异被抓住: 后端那一头不设消息上限
✓ 变异被抓住: 客户端那一头不设消息上限
✓ 变异被抓住: 消息上限选项被忽略
✓ 变异被抓住: 握手超时选项被忽略
✓ 变异被抓住: 拨号不带客户端的 ctx
✓ 变异被抓住: 后端的拒绝变成笼统的 502
✓ 变异被抓住: 后端拒绝不计数
✓ 变异被抓住: 拒绝响应里的逐跳头原样转给客户端
✓ 变异被抓住: 502 的正文带着内部地址
✓ 变异被抓住: 后端连不上不计数
✓ 变异被抓住: 客户端中途离开被算成上游错误
✓ 变异被抓住: 会话不计入 WSOpened
✓ 变异被抓住: 会话不计入 WSActive
✓ 变异被抓住: 转发的消息不计数
✓ 变异被抓住: 对方的关闭码被换成 1000
✓ 变异被抓住: 对方的关闭原因被丢掉
✓ 变异被抓住: 消息过大不通知另一端
✓ 变异被抓住: 消息过大不计数
✓ 变异被抓住: 协议违规不通知另一端
✓ 变异被抓住: 协议违规通知的状态码不是 1002
✓ 变异被抓住: 断线也等满宽限期
✓ 变异被抓住: 宽限期永远不到
✓ 变异被抓住: 宽限期选项被忽略
✓ 变异被抓住: 断线时只关一头
✓ 变异被抓住: Shutdown 之后仍接受新会话
✓ 变异被抓住: Shutdown 不标记关闭中
✓ 变异被抓住: Shutdown 不发 1001
✓ 变异被抓住: 关闭中的新连接不通知 1001
✓ 变异被抓住: Shutdown 超时之后不强制关
✓ 变异被抓住: Shutdown 超时不返回 ctx 的错误
✓ 变异被抓住: Shutdown 不等会话结束
✓ 变异被抓住: 握手错误的头（Allow / Sec-WebSocket-Version）丢失
✓ 变异被抓住: Key 长度不检查
```

运行：

```bash
go test -race -count=1 ./ingress/... ./kube/...
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/ingress	4.721s
ok  	example.com/miniosb/ingress/ws	1.695s
?   	example.com/miniosb/kube/api	[no test files]
ok  	example.com/miniosb/kube/apiserver	1.242s
ok  	example.com/miniosb/kube/batchsandbox	15.867s
ok  	example.com/miniosb/kube/client	1.050s
ok  	example.com/miniosb/kube/controller	4.787s
ok  	example.com/miniosb/kube/core	1.043s
ok  	example.com/miniosb/kube/informer	2.115s
ok  	example.com/miniosb/kube/kubelet	19.898s
ok  	example.com/miniosb/kube/nodelifecycle	4.224s
ok  	example.com/miniosb/kube/scheduler	3.189s
ok  	example.com/miniosb/kube/workqueue	1.129s
```

## 这一课留下的缺口

1. **还没有活跃度。** 每条消息都经过 `pump`，是计活跃度的理想位置，但这一课没有接——下一课（O.26）加 `Options.OnActivity`，普通请求和 WebSocket 消息都调它，并用它给沙箱续期。
2. **整条消息读进内存再转发。** 64 MiB 的上限意味着一个会话两个方向最多各占 64 MiB；一千个恶意会话就是 128 GiB 的"允许"。更好的做法是限制**全局**在途字节，或者改成流式转发（但那样 UTF-8 校验和大小上限都要重新设计）。
3. **没有写超时。** 一个不读数据的客户端会让 `pump` 一直阻塞在 `WriteMessage` 里，同时占着整个会话。
4. **ingress 不主动 ping。** 空闲的会话没有任何流量，中间的 NAT 和负载均衡器会把它回收。要不要由 ingress 保活是个策略问题。
5. **不协商 `permessage-deflate`。** 浏览器会退回到不压缩，带宽大一些，但能用。
6. **不检查 `Origin`。** 同源策略由上游强制；需要的话在调 `serveWebSocket` 之前检查。
7. **`cmd/ingress` 里的 `Shutdown` 顺序没有自动化测试。** 它只是 `main` 里的一行，要测就得起一个子进程再发信号。
8. **HTTP/2 上的 WebSocket（RFC 8441）不支持。**
9. **计数器没有区分方向。** `WSMessages` 是两个方向的总和。

下一课（O.26）：活跃度与访问即续期——沙箱会过期，被访问就该续期；但健康检查和监控不应该让一个没人用的沙箱永远活着。

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 先接受客户端、再去拨后端 | 后端拒绝（401/404）时客户端已经收到 101，无法再返回真实的错误；后端接受后才接受客户端 |
| `http.Server.Shutdown` 以为能关掉 WebSocket | 被劫持的连接不归它管，进程一退出所有客户端同时看到 1006；要自己追踪会话并发 1001 |
| 只限制单帧大小 | 分片的消息可以拼成巨型消息；按消息累计大小限制 |
| 子协议和握手响应里的 `Set-Cookie` 不转给客户端 | code-server 这类后端在握手时刷新会话 cookie，丢掉会悄悄弄坏粘性会话 |
| 双向 pump 一边结束另一边不关 | 半开连接泄漏；任一方向结束都要关闭另一端 |

## 思考题

1. （原理）为什么说 ingress 要“当两次端点”？
2. （变形）1001 和 1006 有什么区别？
3. （场景）大文件通过 WebSocket 上传总是被断开？

## 艾宾浩斯复习区

**次日**：不看代码，画出 ingress 的 WebSocket 握手时序（4 步）。
**第 4 天**：手写双向 pump：两个 goroutine 转发消息，任一方向出错/结束都关闭两端，保证不泄漏 goroutine。

- 答案要点（先自己做，再看答案）
    1. 要读懂和重新封装消息，ingress 必须在两侧各完成一次完整的 WebSocket 握手和帧处理，而不是搬运字节；这也是限制大小、计数、守住协议的前提。
    2. 1001 是正常关闭握手里的“端点离开”，客户端能据此判断是服务重启；1006 只是本地合成的“异常断开”，分不清是网络问题还是服务问题。
    3. 多半触发了消息大小上限（上游是 64 MiB）；要么调大上限，要么让客户端分多条消息。

> ⚠️
>
> **需核对**：上游使用 `coder/websocket` 并有更多限流/心跳策略；本课只复刻消息级转发与大小限制。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.24 手写 WebSocket（RFC 6455）](O.24-%E6%89%8B%E5%86%99-WebSocket%EF%BC%88RFC-6455%EF%BC%89.md)　｜　下一篇：[O.26 Ingress：活跃度与访问即续期](O.26-Ingress%EF%BC%9A%E6%B4%BB%E8%B7%83%E5%BA%A6%E4%B8%8E%E8%AE%BF%E9%97%AE%E5%8D%B3%E7%BB%AD%E6%9C%9F.md)
