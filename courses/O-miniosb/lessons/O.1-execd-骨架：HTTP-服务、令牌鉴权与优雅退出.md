# O.1 execd 骨架：HTTP 服务、令牌鉴权与优雅退出

> 必修 ｜ 建议 60 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 60 分钟｜前置：无（需要会 Go 基础语法、`go test`、`net/http` 的基本用法）｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

OpenSandbox 的每个沙箱里都跑着一个小守护进程 `execd`：外部要在沙箱里执行命令、读写文件，都是向它发 HTTP 请求，而不是 `ssh` 进去。这一课搭起整个 miniosb 共用的**项目骨架**（同一个 Go 模块、只用标准库），写出所有组件共用的 `internal/httpx`（统一 JSON 错误格式、中间件链、令牌鉴权），以及 execd 的骨架：`/ping`、`/ready` 两个**不要令牌**的探针，其余接口一律要在 `X-EXECD-ACCESS-TOKEN` 头里带令牌。

## 为什么要有这一课（和你的工作的联系）

execd 是整个平台的“沙箱内入口”：能连上它就能在沙箱里执行任意命令。你做 SRE/平台时会反复遇到同一个问题——**一个内部管理端口怎么既好用又不被滥用**。这一课的三个决定（探针免令牌、令牌用常量时间比较、统一错误格式）会原样出现在你以后写的每个内部服务里。

## 跟敲

> ⌨️
>
> **怎么用这门课**：在任意空目录（比如 `~/miniosb`）里按顺序操作。「新建」＝创建这个文件并粘贴/敲入全部内容；「整体替换」＝用新内容覆盖整个文件；「修改」＝找到「旧」那段（必须与文件里**一字不差**，并且只出现一次），换成「新」那段。每课最后的「运行」命令必须得到所示结果才进入下一课。需要 Go 1.24 或更高；整个项目只用标准库，不需要联网下载依赖。卡住时可以对照配套参考仓库里对应课的快照目录 `01-o1`。

**这一课做什么。** OpenSandbox 的每个沙箱里都跑着一个小守护进程 `execd`（execution daemon）：外部想在沙箱里执行命令、读写文件，都不是 `ssh` 进去，而是向 execd 发 HTTP 请求。所以 execd 是整个平台的"沙箱内入口"，它既要好用（流式输出、后台任务），也要**安全**（谁都能连上去执行命令可不行）。

接下来 5 课我们从零写出 miniexecd 的主要功能。这一课先搭三样东西：

1. **项目骨架**：整个 miniosb（后面还有 egress、ingress、controller、server）是**同一个 Go 模块**，只用标准库，不需要联网下载依赖；
2. **`internal/httpx`**：几个所有组件共用的小工具——统一的 JSON 错误格式 `{"code":..., "message":...}`、中间件链、令牌鉴权中间件；
3. **execd 的骨架**：`GET /ping`（存活）、`GET /ready`（就绪）两个**不需要令牌**的探针接口，其余接口一律要在请求头 `X-EXECD-ACCESS-TOKEN` 里带令牌。

**新建 `go.mod`**

```go
module example.com/miniosb

go 1.24
```

**第 1 步：共用工具 `httpx`。** 放在 `internal/` 目录下，Go 会保证只有本模块能 import 它。

令牌比较必须用 `crypto/subtle.ConstantTimeCompare`，而不是 `==`：普通字符串比较在第一个不同的字节就返回，攻击者可以通过响应时间的细微差别一个字节一个字节地猜出令牌（计时攻击）。`ConstantTimeCompare` 对等长输入耗时与内容无关；长度不同时直接返回 0，只会泄露"长度不对"，这是可接受的。

中间件 `RequireToken` 有两个设计点：

- **令牌为空表示不开启鉴权**，直接返回 `next`，零开销（本地调试用）；
- 开放路径（`/ping`、`/ready`）是**精确匹配**，不是前缀匹配。

**新建 `internal/httpx/httpx.go`**

```go
// Package httpx 放各个组件共用的小工具：JSON 响应、统一错误格式、中间件链、令牌鉴权。
package httpx

import (
	"crypto/subtle"
	"encoding/json"
	"net/http"
)

// ErrorBody 是所有组件统一的错误响应体（与 OpenSandbox 的 API 规范一致：code + message）。
type ErrorBody struct {
	Code    string `json:"code"`
	Message string `json:"message"`
}

// WriteJSON 以 JSON 写出响应。
func WriteJSON(w http.ResponseWriter, status int, v any) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(status)
	_ = json.NewEncoder(w).Encode(v)
}

// WriteError 写出统一格式的错误响应。
func WriteError(w http.ResponseWriter, status int, code, msg string) {
	WriteJSON(w, status, ErrorBody{Code: code, Message: msg})
}

// Middleware 包装一个 Handler，返回新的 Handler。
type Middleware func(http.Handler) http.Handler

// Chain 把中间件按"先写的在外层"的顺序套在 h 外面：Chain(h, a, b) 的请求先经过 a，再经过 b，最后到 h。
func Chain(h http.Handler, mws ...Middleware) http.Handler {
	for i := len(mws) - 1; i >= 0; i-- {
		h = mwsi
	}
	return h
}

// RequireToken 要求请求头 header 里带着 token。open 列出不需要令牌的路径（精确匹配）。
// token 为空表示不开启鉴权。
func RequireToken(header, token string, open ...string) Middleware {
	openSet := make(map[string]bool, len(open))
	for _, p := range open {
		openSet[p] = true
	}
	return func(next http.Handler) http.Handler {
		if token == "" {
			return next
		}
		want := []byte(token)
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			if openSet[r.URL.Path] {
				next.ServeHTTP(w, r)
				return
			}
			got := []byte(r.Header.Get(header))
			if subtle.ConstantTimeCompare(got, want) != 1 {
				WriteError(w, http.StatusUnauthorized, "UNAUTHORIZED", "missing or invalid "+header)
				return
			}
			next.ServeHTTP(w, r)
		})
	}
}
```

**新建 `internal/httpx/httpx_test.go`**

```go
package httpx

import (
	"encoding/json"
	"net/http"
	"net/http/httptest"
	"testing"
)

func ok() http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) { w.WriteHeader(200) })
}

func TestRequireToken(t *testing.T) {
	h := RequireToken("X-T", "s3cret", "/ping")(ok())
	cases := []struct {
		name, path, tok string
		want            int
	}{
		{"没带令牌", "/x", "", 401},
		{"令牌错误", "/x", "wrong", 401},
		{"令牌正确", "/x", "s3cret", 200},
		{"开放路径不需要令牌", "/ping", "", 200},
		{"开放路径是精确匹配", "/ping/extra", "", 401},
	}
	for _, c := range cases {
		t.Run(c.name, func(t *testing.T) {
			r := httptest.NewRequest("GET", c.path, nil)
			if c.tok != "" {
				r.Header.Set("X-T", c.tok)
			}
			w := httptest.NewRecorder()
			h.ServeHTTP(w, r)
			if w.Code != c.want {
				t.Fatalf("状态码 = %d，期望 %d", w.Code, c.want)
			}
		})
	}
}

func TestRequireTokenEmptyDisablesAuth(t *testing.T) {
	h := RequireToken("X-T", "")(ok())
	w := httptest.NewRecorder()
	h.ServeHTTP(w, httptest.NewRequest("GET", "/x", nil))
	if w.Code != 200 {
		t.Fatalf("令牌为空应当不鉴权，得到 %d", w.Code)
	}
}

func TestUnauthorizedBodyIsJSON(t *testing.T) {
	h := RequireToken("X-T", "a")(ok())
	w := httptest.NewRecorder()
	h.ServeHTTP(w, httptest.NewRequest("GET", "/x", nil))
	var b ErrorBody
	if err := json.Unmarshal(w.Body.Bytes(), &b); err != nil || b.Code != "UNAUTHORIZED" {
		t.Fatalf("错误体 = %q (%v)", w.Body.String(), err)
	}
	if ct := w.Header().Get("Content-Type"); ct != "application/json" {
		t.Fatalf("Content-Type = %q", ct)
	}
}

func TestChainOrder(t *testing.T) {
	var order []string
	mk := func(name string) Middleware {
		return func(next http.Handler) http.Handler {
			return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
				order = append(order, name)
				next.ServeHTTP(w, r)
			})
		}
	}
	h := Chain(ok(), mk("a"), mk("b"))
	h.ServeHTTP(httptest.NewRecorder(), httptest.NewRequest("GET", "/", nil))
	if len(order) != 2 || order[0] != "a" || order[1] != "b" {
		t.Fatalf("执行顺序 = %v，期望 [a b]", order)
	}
}
```

**第 2 步：execd 服务骨架。** 用 Go 1.22 起的新版 `http.ServeMux`：路由模式可以直接写方法，`"GET /ping"`。

三个细节：

- **鉴权在路由之外**（`Handler()` 里把整个 mux 包在 `RequireToken` 里面）。后果是：没有令牌的请求连"这个路径存不存在"都问不出来——任何不存在的路径也先得到 401，而不是 404。如果鉴权放在每个 handler 里，攻击者就能通过 401/404 的区别探测接口。
- **兜底路由 `/`** 让 404 也是 JSON 格式（`ServeMux` 默认的 404 是纯文本）。
- **但兜底路由会吞掉 405**：`ServeMux` 本来对"路径存在、方法不对"的请求会自动回 405，可一旦注册了匹配所有方法的 `/`，`POST /ping` 就会落进兜底而变成 404。所以兜底函数 `fallback` 要自己再判断一次：换几种方法去问 mux "有没有别的模式匹配这个路径"，有就回 405 并在 `Allow` 头里列出允许的方法。

**新建 `execd/server.go`**

```go
// Package execd 是沙箱内的执行守护进程：对外提供命令执行、文件操作等 HTTP API。
package execd

import (
	"net/http"
	"strings"

	"example.com/miniosb/internal/httpx"
)

// TokenHeader 是访问令牌所在的请求头（与 OpenSandbox 的 execd 一致）。
const TokenHeader = "X-EXECD-ACCESS-TOKEN"

// Config 是 execd 的配置。
type Config struct {
	// Token 非空时，除 /ping 和 /ready 外的所有接口都必须带 X-EXECD-ACCESS-TOKEN。
	Token string
}

// Server 是 execd 的 HTTP 服务。
type Server struct {
	cfg Config
	mux *http.ServeMux
}

// New 创建 Server 并注册路由。
func New(cfg Config) *Server {
	s := &Server{cfg: cfg, mux: http.NewServeMux()}
	s.routes()
	return s
}

func (s *Server) routes() {
	s.mux.HandleFunc("GET /ping", s.ping)
	s.mux.HandleFunc("GET /ready", s.ready)
	s.mux.HandleFunc("/", s.fallback)
}

// fallback 处理没有匹配上的请求：路径存在但方法不对回 405（并带 Allow 头），否则回 404。
func (s *Server) fallback(w http.ResponseWriter, r *http.Request) {
	var allow []string
	for _, m := range []string{"GET", "POST", "PUT", "PATCH", "DELETE"} {
		probe := r.Clone(r.Context())
		probe.Method = m
		if _, pattern := s.mux.Handler(probe); pattern != "" && pattern != "/" {
			allow = append(allow, m)
		}
	}
	if len(allow) > 0 {
		w.Header().Set("Allow", strings.Join(allow, ", "))
		httpx.WriteError(w, http.StatusMethodNotAllowed, "METHOD_NOT_ALLOWED", r.Method+" not allowed on "+r.URL.Path)
		return
	}
	httpx.WriteError(w, http.StatusNotFound, "NOT_FOUND", "no such route: "+r.URL.Path)
}

// Handler 返回带鉴权的完整 Handler。
func (s *Server) Handler() http.Handler {
	return httpx.Chain(s.mux, httpx.RequireToken(TokenHeader, s.cfg.Token, "/ping", "/ready"))
}

// 存活探针：进程在、能处理请求就返回 200。
func (s *Server) ping(w http.ResponseWriter, r *http.Request) {
	httpx.WriteJSON(w, http.StatusOK, map[string]string{"status": "ok"})
}

// 就绪探针：目前启动即就绪；O.5 会加上"等待分配绑定"的状态。
func (s *Server) ready(w http.ResponseWriter, r *http.Request) {
	httpx.WriteJSON(w, http.StatusOK, map[string]string{"status": "ready"})
}
```

**新建 `execd/server_test.go`**

```go
package execd

import (
	"net/http"
	"net/http/httptest"
	"testing"
)

func do(h http.Handler, method, path, token string) *httptest.ResponseRecorder {
	r := httptest.NewRequest(method, path, nil)
	if token != "" {
		r.Header.Set(TokenHeader, token)
	}
	w := httptest.NewRecorder()
	h.ServeHTTP(w, r)
	return w
}

func TestProbesAreOpen(t *testing.T) {
	h := New(Config{Token: "tok"}).Handler()
	for _, p := range []string{"/ping", "/ready"} {
		if w := do(h, "GET", p, ""); w.Code != 200 {
			t.Errorf("GET %s 无令牌 = %d，期望 200", p, w.Code)
		}
	}
}

func TestAuthRunsBeforeRouting(t *testing.T) {
	h := New(Config{Token: "tok"}).Handler()
	// 不存在的路径：没令牌是 401（不泄露路径存不存在），有令牌才是 404。
	if w := do(h, "GET", "/nope", ""); w.Code != 401 {
		t.Errorf("无令牌访问不存在的路径 = %d，期望 401", w.Code)
	}
	if w := do(h, "GET", "/nope", "tok"); w.Code != 404 {
		t.Errorf("有令牌访问不存在的路径 = %d，期望 404", w.Code)
	}
}

func TestNoTokenConfiguredMeansOpen(t *testing.T) {
	h := New(Config{}).Handler()
	if w := do(h, "GET", "/nope", ""); w.Code != 404 {
		t.Errorf("未配置令牌时应直接路由，得到 %d", w.Code)
	}
}

func TestWrongMethodIs405(t *testing.T) {
	h := New(Config{}).Handler()
	w := do(h, "POST", "/ping", "")
	if w.Code != 405 {
		t.Fatalf("POST /ping = %d，期望 405", w.Code)
	}
	if got := w.Header().Get("Allow"); got != "GET" {
		t.Errorf("Allow = %q，期望 GET", got)
	}
	if w := do(h, "GET", "/nope", ""); w.Code != 404 {
		t.Errorf("GET /nope = %d，期望 404", w.Code)
	}
}
```

**第 3 步：可执行程序。** 三件事值得注意：

1. **令牌从环境变量 `EXECD_ACCESS_TOKEN` 读，不做成命令行参数**：命令行参数会出现在 `ps aux` 里，同一台机器上的任何人都能看到。环境变量虽然也能被同用户/root 读到（`/proc/<pid>/environ`），但至少不会泄露给 `ps` 的所有查看者。
2. **没有设 `WriteTimeout`**：之后我们要用 SSE 流式返回命令输出，一个请求可能持续几分钟甚至几小时，写超时会把它们一刀切断。只设 `ReadHeaderTimeout` 防止慢速攻击（客户端迟迟不发完请求头占着连接）。
3. **优雅退出**：收到 SIGTERM（Kubernetes 删 Pod 时发的就是它）后，调用 `srv.Shutdown`，它会停止接受新连接并等已有请求处理完（最多 5 秒）。

**新建 `cmd/execd/main.go`**

```go
// 命令 execd 启动沙箱内的执行守护进程。
package main

import (
	"context"
	"errors"
	"flag"
	"log"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"

	"example.com/miniosb/execd"
)

func main() {
	addr := flag.String("addr", ":44772", "监听地址")
	flag.Parse()

	token := os.Getenv("EXECD_ACCESS_TOKEN")
	srv := &http.Server{
		Addr:              *addr,
		Handler:           execd.New(execd.Config{Token: token}).Handler(),
		ReadHeaderTimeout: 10 * time.Second,
	}

	ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
	defer stop()
	go func() {
		<-ctx.Done()
		sctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()
		_ = srv.Shutdown(sctx)
	}()

	log.Printf("execd 监听 %s（令牌鉴权：%v）", *addr, token != "")
	if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
		log.Fatal(err)
	}
	log.Print("execd 已退出")
}
```

**第 4 步：运行和验证。** 先跑静态检查和全部测试，再把 execd 真的跑起来，用 `curl` 看三种情况：探针不需要令牌；其他路径没令牌是 401；带对令牌才进到路由（这里是 404，因为我们还没写别的接口）。

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./... -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
?   	example.com/miniosb/cmd/execd	[no test files]
ok  	example.com/miniosb/execd	0.012s
ok  	example.com/miniosb/internal/httpx	0.006s
```

运行：

```bash
mkdir -p /tmp/miniosb-bin && go build -o /tmp/miniosb-bin/execd ./cmd/execd && (EXECD_ACCESS_TOKEN=secret /tmp/miniosb-bin/execd -addr 127.0.0.1:44772 2>&1 & PID=$!; sleep 0.6; echo "--- /ping 无令牌:"; curl -s -w ' [%{http_code}]\n' http://127.0.0.1:44772/ping; echo "--- /nope 无令牌:"; curl -s -w ' [%{http_code}]\n' http://127.0.0.1:44772/nope; echo "--- /nope 带令牌:"; curl -s -w ' [%{http_code}]\n' -H 'X-EXECD-ACCESS-TOKEN: secret' http://127.0.0.1:44772/nope; kill -TERM $PID; wait $PID 2>/dev/null; true)
```

你应该看到（节选，时间/数字会略有出入）：

```
2026/10/23 22:44:04 execd 监听 127.0.0.1:44772（令牌鉴权：true）
--- /ping 无令牌:
{"status":"ok"}
 [200]
--- /nope 无令牌:
{"code":"UNAUTHORIZED","message":"missing or invalid X-EXECD-ACCESS-TOKEN"}
 [401]
--- /nope 带令牌:
{"code":"NOT_FOUND","message":"no such route: /nope"}
 [404]
2026/10/23 22:44:05 execd 已退出
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./...` 通过，`execd` 起得来、`/ping` 免令牌、其余接口要令牌。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 令牌用 `==` 比较 | 第一个不同字节就返回，攻击者可以靠响应时间一个字节一个字节猜出令牌；要用 `crypto/subtle.ConstantTimeCompare` |
| 探针接口也要求令牌 | kubelet 的探针不会带令牌，沙箱永远 NotReady；`/ping`、`/ready` 必须免鉴权，其余全部鉴权 |
| 错误响应格式各写各的 | 调用方每个接口都要写一套错误解析；统一成 `{"code":…,"message":…}` 一处处理 |
| 令牌为空时静默放行 | 配置漏了就变成“无认证”；至少要让这种状态可见（后面几课会把“空令牌 = 不鉴权”变成显式、可测的决定） |

## 思考题

1. （原理）为什么探针接口不要令牌，而又不能把所有接口都免鉴权？
2. （变形）如果令牌比较失败，该返回 401 还是 403？
3. （场景）线上有人报告 execd 偶尔 401，但令牌没变。你先查什么？

## 艾宾浩斯复习区

**次日**：不看代码，说出 execd 骨架里哪两个接口免令牌，以及令牌比较为什么要常量时间。
**第 4 天**：手写一个“令牌鉴权中间件”：免鉴权路径可配置，失败时返回统一错误 JSON。

- 答案要点（先自己做，再看答案）
    1. 探针由 kubelet 发起，拿不到租户令牌，而它们只回答“活着/就绪”，不泄露任何能力；其余接口能执行命令和读写文件，必须鉴权。免鉴权的集合越小越好，并且要靠测试钉死。
    2. 没带或带错令牌是“你是谁”的问题，返回 401；403 留给“知道你是谁但没权限”。这个区别后面的租户隔离会用到。
    3. 先查请求是否真的带了头（代理/网关有没有剥掉自定义头），再查大小写和空白；比较逻辑本身是常量时间的，不会“偶尔”失败。

> ⚠️
>
> **需核对**：OpenSandbox 的接口细节会随版本变化；本课按其 execd 规范的主要接口复刻简化版，写进生产前请对照官方仓库。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[6.1a 读懂 go.mod、go.sum 与模块版本选择](../../../foundations/go-basics/6-tooling/6.1a-%E8%AF%BB%E6%87%82-go.mod%E3%80%81go.sum-%E4%B8%8E%E6%A8%A1%E5%9D%97%E7%89%88%E6%9C%AC%E9%80%89%E6%8B%A9.md)　｜　下一篇：[O.2 前台命令：POST /command 与 SSE 流式输出](O.2-%E5%89%8D%E5%8F%B0%E5%91%BD%E4%BB%A4%EF%BC%9APOST-command-%E4%B8%8E-SSE-%E6%B5%81%E5%BC%8F%E8%BE%93%E5%87%BA.md)
