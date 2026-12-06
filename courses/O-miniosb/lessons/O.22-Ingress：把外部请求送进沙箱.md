# O.22 Ingress：把外部请求送进沙箱

> 必修 ｜ 建议 150 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 150 分钟｜前置：O.20、O.21｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

数据面入口 **Ingress** 的骨架：认出请求要去哪个沙箱的哪个端口、查出它当前的 Pod 地址、原样转进去原样带回来。两种路由模式（头 / Host，URI 路径）、按 BatchSandbox 缓存查地址、请求头清理与转发头、错误映射、流式响应与升级连接透传。每个细节都对应一个线上事故：路由头不能漏给应用、`%2F` 不能悄悄变 `/`、上游挂了不能把集群内部 IP 写进错误页、SSE 不能被缓冲、响应头发出后上游断了不能再写错误文字、机器上的 `HTTP_PROXY` 不能让沙箱流量绕行。

## 为什么要有这一课（和你的工作的联系）

几乎所有平台都需要“按身份路由到后端 Pod”的数据面代理。`httputil.ReverseProxy` 一把梭只能做到 80%，剩下 20% 的边角决定它是不是生产级。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `22-o22`。
前面的课都在**控制面**：声明一个沙箱、调度、预热、分配。可是用户拿到沙箱之后，真正要做的事是**访问它**——在里面跑命令、读写文件、打开它起的 Web 服务。这些流量走的是**数据面**，入口就是 ingress。

```
浏览器 / SDK ──► ingress ──► 沙箱 Pod 里的服务
                  │
                  └─ 只做三件事：1. 认出请求要去哪个沙箱的哪个端口
                                 2. 查出那个沙箱现在的 Pod 地址
                                 3. 原样转进去，原样带回来
```

上游的 `components/ingress` 做的事情比这多得多（签名路由、访问令牌、WebSocket 消息限流、Redis 里的活跃度和续期意图、暂停沙箱的唤醒、Fast Sandbox 路由……）。这一课先把**骨架**做对，后面一课加安全和 WebSocket：

| 这一课 | 留给下一课 (O.23) |
| --- | --- |
| 两种路由模式（头 / Host，URI 路径） | 访问令牌与签名路由 |
| 按 BatchSandbox 的缓存查地址 | WebSocket 消息级代理、消息大小限制 |
| 请求头清理、转发头、错误映射 | 活跃度记录、自动续期意图 |
| 流式响应、中途断开、升级连接透传 |  |

数据面代理看起来简单——`httputil.ReverseProxy` 一把梭——但每个细节都是一个线上事故的名字：

- 路由头不能漏给沙箱里的应用；
- `%2F` 不能在路上悄悄变成 `/`；
- 上游挂掉要回 502，但**不能把集群内部 IP 写进错误页**；
- SSE 事件流不能被缓冲；响应头已经发出之后上游断了，**不能再往数据流里写错误文字**；
- 客户端自己走了，不能记成沙箱的错；
- 机器上设了 `HTTP_PROXY`，不能让沙箱流量绕过去。

顺序：路由解析 → 沙箱查询（Provider） → 代理 → 十几个行为测试 → 端到端（真进程，经 ingress 访问模板沙箱和池化沙箱） → 命令入口 → 变异验证。

## 第 1 步：路由解析

两种模式，回答的是同一个问题——"这个请求要去 `<沙箱 ID>` 的 `<端口>`"：

- **header 模式**：优先读 `OpenSandbox-Ingress-To` 头，其次旧名字 `OPEN-SANDBOX-INGRESS`，最后才是 `Host`。值的形状是 `<id>-<port>.<任意域名>`（沙箱 ID 里可以有连字符，所以**最后一个** `-` 之后才是端口）。路径原样转发。适合有泛域名 + L7 网关的环境。
- **uri 模式**：`/<id>/<port>/<真正的路径>`，前两段是路由，其余原样转发。适合没有泛域名的环境。

几个值得停一下的点：

1. **端口只能有一种写法。** 不用 `strconv.Atoi`——它认 `+80`、`080`，路由名会被签名、缓存、检索，同一个端口出现几种写法就是几个不同的字符串。我们自己逐位解析：纯数字、无前导零、1–65535，并且先限长度——`18446744073709551617`（2⁶⁴+1）逐位累加会**回绕成 1**，变成一个"合法"端口。
2. **沙箱 ID 就是 BatchSandbox 的名字**，所以校验成 DNS-1123 label 的子集。垃圾输入在解析阶段回 400，不进查询。
3. **uri 模式按 `EscapedPath()` 切段。** 如果先解码再切，`/sbx/80/a%2Fb` 会变成 `/sbx/80/a/b`，沙箱里的应用看到的是另一个路径。我们保留 `RawPath`，但只在它和标准转义**不同**的时候才设置（`%20` 是标准转义，不需要）。
4. **uri 模式只看路径。** 加一个 `OpenSandbox-Ingress-To` 头不能改写目标——否则一个有权访问 `/mine/80/` 的客户端靠加个头就能访问别人的沙箱。

**新建 `ingress/route.go`**

```go
// Package ingress 是 OpenSandbox 的数据面入口：外部请求带着"沙箱 ID + 端口"进来，
// ingress 查出沙箱当前的 Pod 地址，把请求原样转进去，再把响应原样带回来。
package ingress

import (
	"errors"
	"fmt"
	"net/http"
	"net/url"
	"strings"
)

// Mode 决定从请求的哪里读出"目标沙箱"。
type Mode string

const (
	// ModeHeader：从 OpenSandbox-Ingress-To 头读，没有就读 Host。路径原样转发。
	// 用在有泛域名（*.sandbox.example.com）和 L7 网关的环境：<id>-<port>.sandbox.example.com。
	ModeHeader Mode = "header"
	// ModeURI：从路径的前两段读：/<id>/<port>/<真正的路径>。没有泛域名时用。
	ModeURI Mode = "uri"
)

// 路由与控制头。它们是写给 ingress 的，不是写给沙箱里的应用的——转发前一律删掉。
var (
	HeaderIngressTo           = http.CanonicalHeaderKey("OpenSandbox-Ingress-To")
	HeaderIngressToDeprecated = http.CanonicalHeaderKey("OPEN-SANDBOX-INGRESS")
	HeaderAccessRenew         = http.CanonicalHeaderKey("OpenSandbox-Access-Renew")
	HeaderSkipActivity        = http.CanonicalHeaderKey("OpenSandbox-Skip-Activity")
	// HeaderPoweredBy 加在每个被代理的响应上，排查时一眼就能看出这个响应是经过 ingress 的。
	HeaderPoweredBy = http.CanonicalHeaderKey("Reverse-Proxy-Server-PowerBy")
)

// Route 是从请求里解析出来的结果。
type Route struct {
	SandboxID string
	Port      int
	// Path / RawPath 是转发给沙箱的路径。RawPath 只在"和 Path 的标准转义不同"时才非空——
	// 比如 /a%2Fb：Path 是 /a/b，但转发时必须还是 /a%2Fb，否则沙箱里的应用看到的是另一个路径。
	Path    string
	RawPath string
}

// 解析错误。都映射成 400：请求本身就不合格，重试也没用。
var ErrBadRoute = errors.New("invalid ingress route")

func badRoute(format string, args ...any) error {
	return fmt.Errorf("%w: %s", ErrBadRoute, fmt.Sprintf(format, args...))
}

// ParsePort 解析端口段：纯数字、不带前导零、1–65535。
// 不用 strconv.Atoi 直接解——它认 "+80"，也认 "080"，同一个端口会有好几种写法，
// 而路由名是要被签名、被缓存、被日志检索的，同一个东西只该有一种写法。
func ParsePort(s string) (int, error) {
	if s == "" || (len(s) > 1 && s[0] == '0') || len(s) > 5 {
		return 0, badRoute("invalid port %q", s)
	}
	n := 0
	for _, c := range s {
		if c < '0' || c > '9' {
			return 0, badRoute("invalid port %q", s)
		}
		n = n*10 + int(c-'0')
	}
	if n < 1 || n > 65535 {
		return 0, badRoute("invalid port %q", s)
	}
	return n, nil
}

// validID：沙箱 ID 就是 BatchSandbox 的名字，DNS-1123 label 的子集（小写字母、数字、连字符，首尾是字母数字）。
func validID(id string) bool {
	if id == "" || len(id) > 63 {
		return false
	}
	for i, c := range id {
		alnum := (c >= 'a' && c <= 'z') || (c >= '0' && c <= '9')
		if !alnum && (c != '-' || i == 0 || i == len(id)-1) {
			return false
		}
	}
	return true
}

// ParseHostRoute 解析 "<id>-<port>.<域名...>"。允许带 scheme 和 :端口 后缀。
// 沙箱 ID 里可以有连字符，所以取"最后一个 - 之后"作为端口，前面全是 ID。
func ParseHostRoute(host string) (Route, error) {
	h := strings.TrimPrefix(strings.TrimPrefix(host, "https://"), "http://")
	label, _, _ := strings.Cut(h, ".")
	label, _, _ = strings.Cut(label, ":") // 没有点的主机名（localhost:8080 这类）带着端口
	i := strings.LastIndexByte(label, '-')
	if i <= 0 {
		return Route{}, badRoute("host %q is not <sandbox-id>-<port>", host)
	}
	port, err := ParsePort(label[i+1:])
	if err != nil {
		return Route{}, err
	}
	id := label[:i]
	if !validID(id) {
		return Route{}, badRoute("invalid sandbox id %q", id)
	}
	return Route{SandboxID: id, Port: port}, nil
}

// ParseURIRoute 解析 /<id>/<port>/<rest...>。escaped 是 URL 的 EscapedPath()：
// 我们按它切段、保留 rest 的原始转义，因为 %2F 这类不能在代理的路上被悄悄还原。
func ParseURIRoute(escaped string) (Route, error) {
	if escaped == "" {
		return Route{}, badRoute("missing URI path")
	}
	trimmed := strings.TrimPrefix(escaped, "/")
	idSeg, rest, _ := strings.Cut(trimmed, "/")
	portSeg, rest, _ := strings.Cut(rest, "/")
	if idSeg == "" || portSeg == "" {
		return Route{}, badRoute("path %q is not /<sandbox-id>/<port>/...", escaped)
	}
	id, err := url.PathUnescape(idSeg)
	if err != nil || !validID(id) {
		return Route{}, badRoute("invalid sandbox id %q", idSeg)
	}
	port, err := ParsePort(portSeg)
	if err != nil {
		return Route{}, err
	}
	rawPath := "/" + rest
	path, err := url.PathUnescape(rawPath)
	if err != nil {
		return Route{}, badRoute("invalid escape in path %q", rawPath)
	}
	return Route{SandboxID: id, Port: port, Path: path, RawPath: nonCanonical(path, rawPath)}, nil
}

// nonCanonical：转义形式和标准形式一致就不需要 RawPath。
func nonCanonical(path, escaped string) string {
	if escaped == "" || escaped == (&url.URL{Path: path}).EscapedPath() {
		return ""
	}
	return escaped
}

// RouteOf 按模式从请求里取出路由。
func RouteOf(mode Mode, r *http.Request) (Route, error) {
	switch mode {
	case ModeHeader:
		target := r.Header.Get(HeaderIngressTo)
		if target == "" {
			target = r.Header.Get(HeaderIngressToDeprecated)
		}
		if target == "" {
			target = r.Host
		}
		if target == "" {
			return Route{}, badRoute("missing header %q or Host", HeaderIngressTo)
		}
		rt, err := ParseHostRoute(target)
		if err != nil {
			return Route{}, err
		}
		rt.Path, rt.RawPath = r.URL.Path, nonCanonical(r.URL.Path, r.URL.EscapedPath())
		return rt, nil
	case ModeURI:
		return ParseURIRoute(r.URL.EscapedPath())
	default:
		return Route{}, badRoute("unknown ingress mode %q", mode)
	}
}
```

**新建 `ingress/route_test.go`**

```go
package ingress

import (
	"errors"
	"net/http"
	"net/http/httptest"
	"testing"
)

func TestParsePort(t *testing.T) {
	ok := map[string]int{"1": 1, "80": 80, "8080": 8080, "65535": 65535}
	for in, want := range ok {
		if got, err := ParsePort(in); err != nil || got != want {
			t.Errorf("ParsePort(%q) = %d, %v; want %d", in, got, err, want)
		}
	}
	// 同一个端口只能有一种写法：前导零、正号、空白、十六进制、越界，一律拒绝。
	// 最后一个是 2^64+1：逐位累加会回绕成 1，一个"合法"的端口——长度检查就是为这个存在的。
	for _, in := range []string{"", "0", "00", "080", "+80", " 80", "80 ", "0x50", "8a", "-1", "65536", "99999", "123456", "１２", "18446744073709551617"} {
		if got, err := ParsePort(in); err == nil || !errors.Is(err, ErrBadRoute) {
			t.Errorf("ParsePort(%q) = %d, %v; want ErrBadRoute", in, got, err)
		}
	}
}

func TestParseHostRoute(t *testing.T) {
	good := []struct {
		in, id string
		port   int
	}{
		{"sbx-8080.sandbox.example.com", "sbx", 8080},
		{"my-sandbox-name-80.example.com", "my-sandbox-name", 80}, // ID 里有连字符：最后一个 - 之后才是端口
		{"a1-9.x", "a1", 9},
		{"https://sbx-8080.example.com", "sbx", 8080},
		{"http://sbx-8080.example.com", "sbx", 8080},
		{"sbx-8080.example.com:9000", "sbx", 8080}, // Host 头里带的是 ingress 自己的监听端口，不是目标端口
		{"sbx-8080:9000", "sbx", 8080},             // 没有点的主机名
		{"sbx-8080", "sbx", 8080},
	}
	for _, c := range good {
		rt, err := ParseHostRoute(c.in)
		if err != nil || rt.SandboxID != c.id || rt.Port != c.port {
			t.Errorf("ParseHostRoute(%q) = %+v, %v; want %s:%d", c.in, rt, err, c.id, c.port)
		}
	}
	for _, in := range []string{
		"", "localhost", "nodash.example.com", "-80.example.com", "sbx-.example.com", "sbx-0.example.com", "sbx-080.example.com",
		"sbx-65536.example.com", "sbx-http.example.com", "SBX-80.example.com", "-sbx-80.example.com", "sbx--80.example.com",
		"10.0.0.5:8080", "s_x-80.example.com",
	} {
		if rt, err := ParseHostRoute(in); err == nil || !errors.Is(err, ErrBadRoute) {
			t.Errorf("ParseHostRoute(%q) = %+v, %v; want ErrBadRoute", in, rt, err)
		}
	}
}

func TestParseURIRoute(t *testing.T) {
	good := []struct {
		in, id        string
		port          int
		path, rawPath string
	}{
		{"/sbx/8080/v1/ping", "sbx", 8080, "/v1/ping", ""},
		{"/sbx/8080", "sbx", 8080, "/", ""},
		{"/sbx/8080/", "sbx", 8080, "/", ""},
		{"/my-sbx/80/a/b/c", "my-sbx", 80, "/a/b/c", ""},
		{"/sbx/80/a%20b", "sbx", 80, "/a b", ""},       // %20 是标准转义，不需要 RawPath
		{"/sbx/80/a%2Fb", "sbx", 80, "/a/b", "/a%2Fb"}, // %2F 不是：必须原样带到沙箱里
		{"/sbx/80/a%2fb/c%3Fd", "sbx", 80, "/a/b/c?d", "/a%2fb/c%3Fd"},
		{"/sbx/80//double//slash", "sbx", 80, "//double//slash", ""},
	}
	for _, c := range good {
		rt, err := ParseURIRoute(c.in)
		if err != nil || rt.SandboxID != c.id || rt.Port != c.port || rt.Path != c.path || rt.RawPath != c.rawPath {
			t.Errorf("ParseURIRoute(%q) = %+v, %v\n  want %s:%d path=%q raw=%q", c.in, rt, err, c.id, c.port, c.path, c.rawPath)
		}
	}
	for _, in := range []string{
		"", "/", "/sbx", "/sbx/", "/sbx/abc/x", "/sbx/0/x", "/sbx/080/x", "//80/x", "/Sbx/80/x",
		"/sbx%2Fevil/80/x", "/sbx/80/%zz", "/-sbx/80/x",
	} {
		if rt, err := ParseURIRoute(in); err == nil || !errors.Is(err, ErrBadRoute) {
			t.Errorf("ParseURIRoute(%q) = %+v, %v; want ErrBadRoute", in, rt, err)
		}
	}
}

func req(t *testing.T, target string, hdr map[string]string) *http.Request {
	t.Helper()
	r := httptest.NewRequest("GET", target, nil)
	for k, v := range hdr {
		r.Header.Set(k, v)
	}
	return r
}

func TestHeaderModeRouteSources(t *testing.T) {
	// 优先级：OpenSandbox-Ingress-To > 旧名字 OPEN-SANDBOX-INGRESS > Host。
	r := req(t, "http://host-1.example.com/api/x?q=1", map[string]string{
		"OpenSandbox-Ingress-To": "new-2.example.com", "OPEN-SANDBOX-INGRESS": "old-3.example.com",
	})
	rt, err := RouteOf(ModeHeader, r)
	if err != nil || rt.SandboxID != "new" || rt.Port != 2 {
		t.Fatalf("新头应该优先: %+v %v", rt, err)
	}
	r.Header.Del("OpenSandbox-Ingress-To")
	if rt, err = RouteOf(ModeHeader, r); err != nil || rt.SandboxID != "old" || rt.Port != 3 {
		t.Fatalf("旧头其次: %+v %v", rt, err)
	}
	r.Header.Del("OPEN-SANDBOX-INGRESS")
	if rt, err = RouteOf(ModeHeader, r); err != nil || rt.SandboxID != "host" || rt.Port != 1 {
		t.Fatalf("最后看 Host: %+v %v", rt, err)
	}
	// header 模式下路径原样转发，不剥任何段。
	if rt.Path != "/api/x" {
		t.Fatalf("path=%q", rt.Path)
	}
}

func TestHeaderModeKeepsEscapedPaths(t *testing.T) {
	r := req(t, "http://sbx-80.example.com/a%2Fb/c", nil)
	rt, err := RouteOf(ModeHeader, r)
	if err != nil || rt.Path != "/a/b/c" || rt.RawPath != "/a%2Fb/c" {
		t.Fatalf("%+v %v", rt, err)
	}
}

func TestURIModeIgnoresHeadersAndHost(t *testing.T) {
	// URI 模式下路由只来自路径；请求头里的 OpenSandbox-Ingress-To 不能改写目标，
	// 否则一个有权访问 /a/80/ 的客户端可以靠加一个头去访问别人的沙箱。
	r := req(t, "http://other-9.example.com/mine/80/x", map[string]string{"OpenSandbox-Ingress-To": "victim-81.example.com"})
	rt, err := RouteOf(ModeURI, r)
	if err != nil || rt.SandboxID != "mine" || rt.Port != 80 || rt.Path != "/x" {
		t.Fatalf("%+v %v", rt, err)
	}
}

func TestUnknownModeIsRejected(t *testing.T) {
	if _, err := RouteOf(Mode("bogus"), req(t, "http://a-1.x/", nil)); !errors.Is(err, ErrBadRoute) {
		t.Fatalf("err=%v", err)
	}
}
```

运行：

```bash
gofmt -l ingress/ ; go vet ./ingress/ 2>&1 | head -5; echo '(Provider / Proxy 还没写，vet 报未定义是预期的)'
```

你应该看到（节选，时间/数字会略有出入）：

```
(Provider / Proxy 还没写，vet 报未定义是预期的)
```

## 第 2 步：Provider——沙箱现在在哪儿

`Provider` 只有一个方法 `Resolve(ctx, Target) (*Endpoint, error)`。代理不关心沙箱是怎么跑起来的，只关心这个问答。我们的实现 `BatchSandboxProvider` 读 O.20/O.21 的产物：BatchSandbox 的 `status.ready` 和 `endpoints` 注解。

设计要点：

- **只读 informer 缓存，从不碰 API server。** 数据面每个请求都要查一次；如果每次都打到控制面，API server 会先于沙箱垮掉。测试里直接把 API server `Partition()` 掉，查询照常工作。
- **按名字建索引**，不是全表扫描。名字在命名空间之间可能重复：`Target.Namespace` 为空（header / uri 模式下客户端不会带它）而恰好有两个同名的，返回 `ErrAmbiguous`，宁可报错也不猜。
- **错误是哨兵，状态码由代理映射**：`ErrNotFound`→404、`ErrNotReady`→503（带 `Retry-After`）、`ErrUnsupported`→501、其它→502。映射靠 `errors.Is`，不靠错误文字。
- **正在删除的沙箱算"不存在"**：它的 Pod 还在优雅终止、IP 还在注解里，但不该再接新流量；回 503 会让客户端傻等一个永远不会就绪的东西。（这一点比上游严格。）
- **就绪判断用 `status.ready ≥ 1`，地址取 endpoints 里第一个非空项。** 注解里第 i 项是第 i 个 Pod 的 IP，还没拿到 IP 的位置是空串——第 0 个 Pod 没 IP 不代表第 1 个也没有。
- **Pod 有 IP 但没过就绪探针**是最容易写错的状态：地址是有的，但不能把流量送过去。有专门的测试守着。

**新建 `ingress/provider.go`**

```go
package ingress

import (
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"strings"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/kube/informer"
)

// Provider 回答一个问题："这个沙箱现在在哪儿？"
// ingress 不关心沙箱是怎么跑起来的（BatchSandbox、别的 CRD、甚至外部系统），只关心这个问答。
type Provider interface {
	Resolve(ctx context.Context, t Target) (*Endpoint, error)
}

// ProviderFunc 让一个函数就能当 Provider（测试里很方便）。
type ProviderFunc func(ctx context.Context, t Target) (*Endpoint, error)

func (f ProviderFunc) Resolve(ctx context.Context, t Target) (*Endpoint, error) { return f(ctx, t) }

// Target 是一次查询的条件。Namespace 为空表示"不限命名空间"（header / uri 模式下客户端不会带它）。
type Target struct {
	Namespace string
	SandboxID string
	Port      int
}

// Endpoint 是查询结果。
type Endpoint struct {
	Host string // Pod IP（或域名）；端口由请求里的 Port 决定
	// SecureAccessToken 非空表示这个沙箱要求访问令牌（O.23 起 ingress 会校验）。
	SecureAccessToken string
}

// 哨兵错误。代理按它们决定 HTTP 状态码，而不是按错误文字。
var (
	ErrNotFound    = errors.New("sandbox not found")            // 404：没有这个沙箱
	ErrNotReady    = errors.New("sandbox not ready")            // 503 + Retry-After：有，但现在还接不了流量
	ErrUnsupported = errors.New("sandbox target not supported") // 501
	ErrAmbiguous   = errors.New("ambiguous sandbox id")         // 同一个 ID 出现在多个命名空间
)

// AnnotationAccessToken 标记"这个沙箱要求访问令牌"。
const AnnotationAccessToken = "opensandbox.io/secure-access-token"

const nameIndex = "ingress-sandbox-name"

// BatchSandboxProvider 从 BatchSandbox 的 informer 缓存里回答查询——不碰 API server：
// 数据面的每个请求都要查一次，如果每次都打到控制面，API server 会先于沙箱垮掉。
type BatchSandboxProvider struct {
	inf *informer.Informer
}

// NewBatchSandboxProvider 在 informer 上建一个"按名字"的索引。informer 由调用方启动。
func NewBatchSandboxProvider(inf *informer.Informer) (*BatchSandboxProvider, error) {
	err := inf.AddIndexer(nameIndex, func(o *api.Object) []string { return []string{o.Metadata.Name} })
	if err != nil {
		return nil, err
	}
	return &BatchSandboxProvider{inf: inf}, nil
}

// Resolve 的判断顺序就是错误的严重程度：不存在 → 不明确 → 正在删除 → 没就绪 → 没地址。
func (p *BatchSandboxProvider) Resolve(_ context.Context, t Target) (*Endpoint, error) {
	cands, err := p.inf.ByIndex(nameIndex, t.SandboxID)
	if err != nil {
		return nil, err
	}
	if t.Namespace != "" {
		kept := cands[:0:0]
		for _, o := range cands {
			if o.Metadata.Namespace == t.Namespace {
				kept = append(kept, o)
			}
		}
		cands = kept
	}
	switch len(cands) {
	case 0:
		return nil, fmt.Errorf("%w: %s", ErrNotFound, t.SandboxID)
	case 1:
	default:
		var where []string
		for _, o := range cands {
			where = append(where, o.Metadata.Namespace+"/"+o.Metadata.Name)
		}
		return nil, fmt.Errorf("%w %q found in multiple namespaces: %v", ErrAmbiguous, t.SandboxID, where)
	}
	o := cands[0]
	id := o.Metadata.Namespace + "/" + o.Metadata.Name
	// 正在被删除的沙箱：它的 Pod 还在优雅终止，但不该再接新流量。
	// 对调用方来说它已经"不存在"了——返回 503 会让客户端傻等一个永远不会就绪的东西。
	if o.Metadata.DeletionTimestamp != nil {
		return nil, fmt.Errorf("%w: %s is being deleted", ErrNotFound, id)
	}
	b, err := core.BatchSandboxFromObject(o)
	if err != nil {
		return nil, fmt.Errorf("%w: %s: %v", ErrNotReady, id, err)
	}
	if b.Status.Ready < 1 {
		return nil, fmt.Errorf("%w: %s (ready: %d/%d)", ErrNotReady, id, b.Status.Ready, b.Status.Replicas)
	}
	host, err := firstEndpoint(o)
	if err != nil {
		return nil, fmt.Errorf("%w: %s: %v", ErrNotReady, id, err)
	}
	return &Endpoint{Host: host, SecureAccessToken: strings.TrimSpace(o.Metadata.Annotations[AnnotationAccessToken])}, nil
}

// firstEndpoint 取 endpoints 注解里第一个非空的地址。
// 注解是 JSON 数组，第 i 项是第 i 个 Pod 的 IP，还没拿到 IP 的位置是空串；
// 只要 Ready ≥ 1，就必然有某个位置是非空的——但不一定是第 0 个。
func firstEndpoint(o *api.Object) (string, error) {
	raw := o.Metadata.Annotations[core.AnnotationEndpoints]
	if raw == "" {
		return "", errors.New("no endpoints annotation yet")
	}
	var eps []string
	if err := json.Unmarshal([]byte(raw), &eps); err != nil {
		return "", fmt.Errorf("bad endpoints annotation: %v", err)
	}
	for _, e := range eps {
		if e != "" {
			return e, nil
		}
	}
	return "", errors.New("endpoints annotation has no address")
}
```

**新建 `ingress/provider_test.go`**

```go
package ingress

import (
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"testing"
	"time"

	"example.com/miniosb/internal/kubetest"
	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/kube/informer"
)

// eventually 按内容等：条件成立才返回，不靠固定的 sleep。
func eventually(t testing.TB, what string, cond func() bool) {
	t.Helper()
	deadline := time.Now().Add(10 * time.Second)
	for time.Now().Before(deadline) {
		if cond() {
			return
		}
		time.Sleep(5 * time.Millisecond)
	}
	t.Fatalf("等待超时: %s", what)
}

// never 在整个窗口内断言条件一直不成立。
func never(t testing.TB, window time.Duration, what string, cond func() bool) {
	t.Helper()
	deadline := time.Now().Add(window)
	for time.Now().Before(deadline) {
		if cond() {
			t.Fatalf("不该发生: %s", what)
		}
		time.Sleep(5 * time.Millisecond)
	}
}

// cluster 是只有 apiserver + informer 的最小环境：沙箱对象由测试直接写，不跑任何控制器。
// 这样可以精确控制"缓存里是什么"，而不用等一整条链路。
type cluster struct {
	t    *testing.T
	e    *kubetest.Env
	inf  *informer.Informer
	prov *BatchSandboxProvider
}

func newCluster(t *testing.T) *cluster {
	t.Helper()
	e := kubetest.New(t, 0, core.BatchSandboxResource)
	inf := informer.New(e.Client.Resource("batchsandboxes"), informer.Options{RetryDelay: 10 * time.Millisecond})
	prov, err := NewBatchSandboxProvider(inf)
	if err != nil {
		t.Fatal(err)
	}
	ctx, cancel := context.WithCancel(context.Background())
	done := make(chan struct{})
	go func() { inf.Run(ctx); close(done) }()
	t.Cleanup(func() { cancel(); <-done })
	if !inf.WaitForSync(ctx) {
		t.Fatal("informer 没有同步")
	}
	return &cluster{t: t, e: e, inf: inf, prov: prov}
}

// sandbox 创建一个池化形态的 BatchSandbox（不需要 Pod 模板），并写上状态和 endpoints 注解。
func (c *cluster) sandbox(ns, name string, ready int, endpoints []string, annotations ...string) {
	c.t.Helper()
	o := &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: ns, Finalizers: []string{"test/hold"}}}
	if err := o.SetSpec(core.BatchSandboxSpec{PoolRef: "p"}); err != nil {
		c.t.Fatal(err)
	}
	if _, err := c.e.Store.Create("batchsandboxes", o); err != nil {
		c.t.Fatal(err)
	}
	c.set(ns, name, ready, endpoints, annotations...)
}

func (c *cluster) set(ns, name string, ready int, endpoints []string, annotations ...string) {
	c.t.Helper()
	ann := map[string]string{}
	if endpoints != nil {
		ann[core.AnnotationEndpoints] = jsonOf(endpoints)
	}
	for i := 0; i+1 < len(annotations); i += 2 {
		ann[annotations[i]] = annotations[i+1]
	}
	if len(ann) > 0 {
		if _, err := c.e.Store.Patch("batchsandboxes", ns, name, "", []byte(`{"metadata":{"annotations":`+jsonOf(ann)+`}}`)); err != nil {
			c.t.Fatal(err)
		}
	}
	st := fmt.Sprintf(`{"status":{"replicas":%d,"ready":%d}}`, max(len(endpoints), 1), ready)
	if _, err := c.e.Store.Patch("batchsandboxes", ns, name, "status", []byte(st)); err != nil {
		c.t.Fatal(err)
	}
}

// resolves 等缓存追上并给出期望的结果。wantErr 为 nil 表示期望成功（且 check 通过）。
func (c *cluster) resolves(tg Target, wantErr error, check func(*Endpoint) bool) {
	c.t.Helper()
	eventually(c.t, fmt.Sprintf("Resolve(%+v) 得到 %v", tg, wantErr), func() bool {
		ep, err := c.prov.Resolve(context.Background(), tg)
		if wantErr != nil {
			return errors.Is(err, wantErr)
		}
		return err == nil && (check == nil || check(ep))
	})
}

func TestResolveAReadySandbox(t *testing.T) {
	c := newCluster(t)
	c.sandbox("default", "web", 1, []string{"10.0.0.7"})
	c.resolves(Target{SandboxID: "web", Port: 8080}, nil, func(ep *Endpoint) bool { return ep.Host == "10.0.0.7" })
}

func TestUnknownSandboxIsNotFound(t *testing.T) {
	c := newCluster(t)
	c.sandbox("default", "web", 1, []string{"10.0.0.7"})
	c.resolves(Target{SandboxID: "nope", Port: 80}, ErrNotFound, nil)
	// 名字是精确匹配，不是前缀：web 存在，web-1 和 we 都不存在。
	c.resolves(Target{SandboxID: "web-1", Port: 80}, ErrNotFound, nil)
	c.resolves(Target{SandboxID: "we", Port: 80}, ErrNotFound, nil)
}

func TestASandboxThatIsNotReadyYetIsNotReady(t *testing.T) {
	c := newCluster(t)
	// Pod 已经有 IP 了，但还没通过就绪探针：地址是有的，不能把流量送过去。
	c.sandbox("default", "booting", 0, []string{"10.0.0.9"})
	c.resolves(Target{SandboxID: "booting", Port: 80}, ErrNotReady, nil)
	// 就绪之后立刻可达——同一个对象，不需要重建。
	c.set("default", "booting", 1, []string{"10.0.0.9"})
	c.resolves(Target{SandboxID: "booting", Port: 80}, nil, func(ep *Endpoint) bool { return ep.Host == "10.0.0.9" })
}

func TestReadyButWithoutAnyAddressIsNotReady(t *testing.T) {
	c := newCluster(t)
	c.sandbox("default", "noann", 1, nil)                                  // 没有 endpoints 注解
	c.sandbox("default", "badjson", 1, nil, core.AnnotationEndpoints, "[") // 注解读不懂
	c.sandbox("default", "allempty", 1, []string{"", ""})                  // 注解里全是空串
	for _, id := range []string{"noann", "badjson", "allempty"} {
		c.resolves(Target{SandboxID: id, Port: 80}, ErrNotReady, nil)
	}
}

func TestTheFirstNonEmptyEndpointIsUsed(t *testing.T) {
	c := newCluster(t)
	// 第 0 个 Pod 还没拿到 IP，第 1 个已经就绪了：不能因为第 0 个是空串就判定不可达。
	c.sandbox("default", "multi", 1, []string{"", "10.0.0.2", "10.0.0.3"})
	c.resolves(Target{SandboxID: "multi", Port: 80}, nil, func(ep *Endpoint) bool { return ep.Host == "10.0.0.2" })
}

func TestASandboxBeingDeletedIsGone(t *testing.T) {
	c := newCluster(t)
	c.sandbox("default", "going", 1, []string{"10.0.0.4"})
	c.resolves(Target{SandboxID: "going", Port: 80}, nil, nil)
	if _, err := c.e.Store.Delete("batchsandboxes", "default", "going"); err != nil { // 有 finalizer：只打删除标记
		t.Fatal(err)
	}
	// 它的 Pod 还在优雅终止、IP 也还在注解里——但新流量不该再进去了。
	c.resolves(Target{SandboxID: "going", Port: 80}, ErrNotFound, nil)
}

func TestSameNameInTwoNamespacesIsAmbiguousUnlessScoped(t *testing.T) {
	c := newCluster(t)
	c.sandbox("team-a", "shared", 1, []string{"10.1.0.1"})
	c.sandbox("team-b", "shared", 1, []string{"10.2.0.1"})
	c.resolves(Target{SandboxID: "shared", Port: 80}, ErrAmbiguous, nil)
	c.resolves(Target{Namespace: "team-b", SandboxID: "shared", Port: 80}, nil, func(ep *Endpoint) bool { return ep.Host == "10.2.0.1" })
	c.resolves(Target{Namespace: "team-a", SandboxID: "shared", Port: 80}, nil, func(ep *Endpoint) bool { return ep.Host == "10.1.0.1" })
	c.resolves(Target{Namespace: "team-c", SandboxID: "shared", Port: 80}, ErrNotFound, nil)
}

func TestTheAccessTokenIsReportedTrimmed(t *testing.T) {
	c := newCluster(t)
	c.sandbox("default", "locked", 1, []string{"10.0.0.5"}, AnnotationAccessToken, "  s3cret \n")
	c.sandbox("default", "open", 1, []string{"10.0.0.6"})
	c.resolves(Target{SandboxID: "locked", Port: 80}, nil, func(ep *Endpoint) bool { return ep.SecureAccessToken == "s3cret" })
	c.resolves(Target{SandboxID: "open", Port: 80}, nil, func(ep *Endpoint) bool { return ep.SecureAccessToken == "" })
}

func TestChangesInTheClusterShowUpWithoutRestartingAnything(t *testing.T) {
	c := newCluster(t)
	c.sandbox("default", "moving", 1, []string{"10.0.0.1"})
	c.resolves(Target{SandboxID: "moving", Port: 80}, nil, func(ep *Endpoint) bool { return ep.Host == "10.0.0.1" })
	// 沙箱被重建、换了 IP：下一次查询就是新地址，代理不缓存任何东西。
	c.set("default", "moving", 1, []string{"10.0.0.2"})
	c.resolves(Target{SandboxID: "moving", Port: 80}, nil, func(ep *Endpoint) bool { return ep.Host == "10.0.0.2" })
}

func TestTheProviderAnswersFromTheCacheEvenWhenTheControlPlaneIsDown(t *testing.T) {
	c := newCluster(t)
	c.sandbox("default", "web", 1, []string{"10.0.0.7"})
	c.resolves(Target{SandboxID: "web", Port: 80}, nil, nil)
	// 数据面的每个请求都要查一次。API server 挂了，已经在跑的沙箱不能跟着不可达。
	c.e.Chaos.Partition()
	defer c.e.Chaos.Heal()
	for i := 0; i < 50; i++ {
		ep, err := c.prov.Resolve(context.Background(), Target{SandboxID: "web", Port: 80})
		if err != nil || ep.Host != "10.0.0.7" {
			t.Fatalf("第 %d 次: %+v %v", i, ep, err)
		}
	}
}

func jsonOf(v any) string {
	b, err := json.Marshal(v)
	if err != nil {
		panic(err)
	}
	return string(b)
}
```

运行：

```bash
gofmt -l ingress/ ; go vet ./ingress/ 2>&1 | head -5; echo '(Proxy 还没写，vet 报未定义是预期的)'
```

你应该看到（节选，时间/数字会略有出入）：

```
(Proxy 还没写，vet 报未定义是预期的)
```

## 第 3 步：代理

`Proxy` 是个 `http.Handler`，核心是 `httputil.ReverseProxy`。它替我们做了大部分脏活（去掉逐跳头、处理 `Upgrade`、流式拷贝、取消传播），我们要做的是**围绕它的决策**：

**用 `Rewrite` 而不是 `Director`。** `Director` 是旧接口，客户端发来的 `X-Forwarded-*`、`Forwarded` 会被原样带给上游，`Director` 再追加一项——于是客户端能伪造自己的来源。`Rewrite` 里这些头在进入前已经被清掉，我们调 `SetXForwarded()` 写入**自己亲眼看到的**对端地址。如果前面确实有可信的 L7 网关，`TrustForwardedFor` 才保留客户端的链并在后面追加。

**出站请求的改写**（全在 `Rewrite` 里）：scheme/host 换成沙箱地址；`Path`/`RawPath` 换成路由解析出来的（uri 模式下已经剥掉了前两段）；`Host` 头改成上游地址；删掉四个写给 ingress 的头（路由头、旧路由头、`Access-Renew`、`Skip-Activity`）——沙箱里的应用不该知道"我们是怎么找到你的"。

**错误处理的三条线：**

1. 路由解析失败 → 400；查询失败 → 按哨兵映射（见上）。503 带 `Retry-After: 1`：客户端刚创建完沙箱就来访问是最常见的场景，几百毫秒后就绪了。
2. 转发失败（拨号失败、上游中途断开）→ 502，错误体是固定的一句话。细节——包括 `dial tcp 10.1.2.3:8080: connection refused`——只进日志：客户端看到集群内部地址就等于拿到一份拓扑。
3. **客户端自己走了**（请求 context 被取消）→ 不写响应、不算上游错误，单独记 `ClientAborts`。把它记成 502 会让告警被用户的网络抖动淹没。

**`http.ErrAbortHandler` 必须重新抛出。** 响应体拷贝到一半上游断开时，`ReverseProxy` 会 `panic(http.ErrAbortHandler)`，意思是"请把连接直接关掉"。我们的 `recover` 看到别的 panic 回 502，但看到它必须原样 panic 出去——因为响应头早已发出，往里写一个 502 错误页，只会把错误文字混进客户端已经收到的数据流（比如一个 SSE 事件流的中间）。

**传输层策略**（`NewTransport`）每一项都有理由，也都有测试在断言：

- `Proxy: nil`——绝不走环境变量里的 `HTTP_PROXY`。Go 对 loopback 地址会自动绕过代理，所以光靠"请求能成功"测不出这个配置，只能直接断言它；
- `DisableCompression`——透明代理不该擅自给上游加 `Accept-Encoding: gzip` 再替客户端解压；
- 拨号 5 秒超时——沙箱 Pod 没了但 IP 还留在缓存里时，要快速失败成 502，而不是把客户端挂住；
- **不设** `ResponseHeaderTimeout`——执行长命令的接口在命令结束前可能不吐响应头；
- 每个 IP 只留少量空闲连接、早点放掉——目标是成千上万个不同的 Pod IP，不是少数几个固定后端。

**`/healthz` 是"不是路由的那个请求"。** kubelet 探针的 `Host` 是 Pod IP，不是 `<id>-<port>.xxx`，路由解析失败时再看是不是 `GET /healthz`。如果反过来先拦 `/healthz`，沙箱里恰好有个 `/healthz` 的应用就永远收不到请求了。

**新建 `ingress/proxy.go`**

```go
package ingress

import (
	"bufio"
	"errors"
	"fmt"
	"io"
	"log/slog"
	"net"
	"net/http"
	"net/http/httputil"
	"net/url"
	"strconv"
	"sync/atomic"
	"time"
)

// Options 是 Proxy 的配置。
type Options struct {
	Mode     Mode
	Provider Provider
	// Transport 是连沙箱用的传输层。nil 用 NewTransport()。
	Transport http.RoundTripper
	// TrustForwardedFor 为 true 时保留客户端带来的 X-Forwarded-For 并在后面追加；
	// 为 false（默认）时丢掉它，只写我们亲眼看到的对端地址。
	// 只有 ingress 前面确实有可信的 L7 网关时才该打开——否则任何客户端都能伪造自己的来源地址。
	TrustForwardedFor bool
	Logger            *slog.Logger
}

// Stats 是发送方计数器，测试和观测都读它。
type Stats struct {
	Requests       int64 // 进来的请求总数（不含 /healthz）
	BadRoute       int64 // 400：路由解析不了
	NotFound       int64 // 404
	NotReady       int64 // 503
	ResolveErrors  int64 // 其它查询错误（501 / 502）
	Proxied        int64 // 已经交给沙箱的请求（不管沙箱怎么答）
	UpstreamErrors int64 // 沙箱连不上、中途断开
	ClientAborts   int64 // 客户端自己走了
	Panics         int64
}

type counters struct {
	requests, badRoute, notFound, notReady, resolveErrors, proxied, upstreamErrors, clientAborts, panics atomic.Int64
}

// Proxy 是 ingress 的核心：一个 http.Handler。
type Proxy struct {
	opt Options
	log *slog.Logger
	tr  http.RoundTripper
	n   counters
}

// NewTransport 返回连沙箱用的默认传输层。几个选择都是代理场景特有的：
//   - 拨号 5 秒超时：沙箱 Pod 没了但 IP 还在缓存里时，要快速失败成 502，而不是把客户端挂住；
//   - 不设 ResponseHeaderTimeout：执行一条长命令的接口在命令结束前可能不吐响应头；
//   - DisableCompression：透明代理不该擅自给上游加 Accept-Encoding: gzip 再替客户端解压；
//   - 每个 IP 的空闲连接少、过期快：目标是成千上万个不同的 Pod IP，不是少数几个固定后端。
func NewTransport() *http.Transport {
	return &http.Transport{
		Proxy:                 nil, // 绝不走环境变量里的 HTTP_PROXY：沙箱地址是集群内部地址
		DialContext:           (&net.Dialer{Timeout: 5 * time.Second, KeepAlive: 30 * time.Second}).DialContext,
		MaxIdleConns:          1000,
		MaxIdleConnsPerHost:   8,
		IdleConnTimeout:       30 * time.Second,
		DisableCompression:    true,
		ForceAttemptHTTP2:     false,
		ExpectContinueTimeout: time.Second,
	}
}

func New(opt Options) *Proxy {
	if opt.Logger == nil {
		opt.Logger = slog.New(slog.NewTextHandler(io.Discard, nil))
	}
	tr := opt.Transport
	if tr == nil {
		tr = NewTransport()
	}
	return &Proxy{opt: opt, log: opt.Logger, tr: tr}
}

func (p *Proxy) Stats() Stats {
	return Stats{
		Requests: p.n.requests.Load(), BadRoute: p.n.badRoute.Load(), NotFound: p.n.notFound.Load(),
		NotReady: p.n.notReady.Load(), ResolveErrors: p.n.resolveErrors.Load(), Proxied: p.n.proxied.Load(),
		UpstreamErrors: p.n.upstreamErrors.Load(), ClientAborts: p.n.clientAborts.Load(), Panics: p.n.panics.Load(),
	}
}

// statusWriter 记下响应状态，并让 Flush / Hijack 穿透到真正的连接（SSE 要 Flush，升级要 Hijack）。
type statusWriter struct {
	http.ResponseWriter
	status  int
	written bool
}

func (w *statusWriter) WriteHeader(code int) {
	if !w.written {
		w.status, w.written = code, true
	}
	w.ResponseWriter.WriteHeader(code)
}

func (w *statusWriter) Write(b []byte) (int, error) {
	w.written = true
	return w.ResponseWriter.Write(b)
}

func (w *statusWriter) Hijack() (net.Conn, *bufio.ReadWriter, error) {
	conn, rw, err := http.NewResponseController(w.ResponseWriter).Hijack()
	if err == nil && !w.written {
		w.status, w.written = http.StatusSwitchingProtocols, true
	}
	return conn, rw, err
}

// Unwrap 让 http.NewResponseController 能一路找到底层的 Flusher / Hijacker / 读写超时。
func (w *statusWriter) Unwrap() http.ResponseWriter { return w.ResponseWriter }

func (p *Proxy) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	sw := &statusWriter{ResponseWriter: w, status: http.StatusOK}
	defer func() {
		rcv := recover()
		if rcv == nil {
			return
		}
		// ReverseProxy 在响应体拷贝到一半、上游断开时会 panic(http.ErrAbortHandler)，
		// 含义是"请直接把连接关掉"。不能在这里吞掉再写一个 502：响应头早就发出去了，
		// 写进去的错误文字会混进客户端已经收到的数据流里（比如一个 SSE 事件流中间）。
		if err, ok := rcv.(error); ok && errors.Is(err, http.ErrAbortHandler) {
			panic(http.ErrAbortHandler)
		}
		p.n.panics.Add(1)
		p.log.Error("ingress: handler panic", "panic", fmt.Sprint(rcv), "method", r.Method, "host", r.Host, "uri", r.RequestURI)
		if !sw.written {
			http.Error(sw, "OpenSandbox Ingress: internal error", http.StatusBadGateway)
		}
	}()
	p.handle(sw, r)
}

func (p *Proxy) handle(w *statusWriter, r *http.Request) {
	route, err := RouteOf(p.opt.Mode, r)
	if err != nil {
		// 不是路由的请求里有一类是 ingress 自己的探活：GET /healthz，且 Host 不是 <id>-<port>.xxx。
		if r.URL.Path == "/healthz" && (r.Method == http.MethodGet || r.Method == http.MethodHead) {
			w.WriteHeader(http.StatusOK)
			_, _ = io.WriteString(w, "OK")
			return
		}
		p.n.requests.Add(1)
		p.n.badRoute.Add(1)
		http.Error(w, "OpenSandbox Ingress: "+err.Error(), http.StatusBadRequest)
		return
	}
	p.n.requests.Add(1)

	ep, err := p.opt.Provider.Resolve(r.Context(), Target{SandboxID: route.SandboxID, Port: route.Port})
	if err != nil {
		p.resolveFailed(w, route, err)
		return
	}
	p.n.proxied.Add(1)

	upstream := &url.URL{Scheme: "http", Host: net.JoinHostPort(ep.Host, strconv.Itoa(route.Port))}
	rp := &httputil.ReverseProxy{
		Transport: p.tr,
		Rewrite: func(pr *httputil.ProxyRequest) {
			pr.Out.URL.Scheme = upstream.Scheme
			pr.Out.URL.Host = upstream.Host
			pr.Out.URL.Path = route.Path
			pr.Out.URL.RawPath = route.RawPath
			pr.Out.Host = upstream.Host
			// 这些头是写给 ingress 的。沙箱里的应用不该看到它们——尤其是路由头，
			// 否则应用拿它去做自己的路由或日志，会把"我们是怎么找到你的"这件事漏给用户代码。
			for _, h := range []string{HeaderIngressTo, HeaderIngressToDeprecated, HeaderAccessRenew, HeaderSkipActivity} {
				pr.Out.Header.Del(h)
			}
			if p.opt.TrustForwardedFor {
				pr.Out.Header["X-Forwarded-For"] = pr.In.Header["X-Forwarded-For"]
			}
			pr.SetXForwarded()
		},
		ModifyResponse: func(resp *http.Response) error {
			resp.Header.Set(HeaderPoweredBy, "OpenSandbox-ingress")
			return nil
		},
		ErrorHandler: func(rw http.ResponseWriter, req *http.Request, err error) {
			if req.Context().Err() != nil { // 客户端自己走了，不是沙箱的错
				p.n.clientAborts.Add(1)
				if sw, ok := rw.(*statusWriter); ok && !sw.written {
					sw.status = 499
				}
				return
			}
			p.n.upstreamErrors.Add(1)
			// 细节（含 Pod IP）只进日志，不给客户端：它们看到 "dial tcp 10.1.2.3:8080: connection refused"
			// 就知道了集群内部的地址。
			p.log.Error("ingress: upstream error", "sandbox", route.SandboxID, "port", route.Port, "error", err)
			http.Error(rw, "OpenSandbox Ingress: sandbox upstream unavailable", http.StatusBadGateway)
		},
		ErrorLog: slog.NewLogLogger(p.log.Handler(), slog.LevelWarn),
	}
	rp.ServeHTTP(w, r)
}

func (p *Proxy) resolveFailed(w *statusWriter, route Route, err error) {
	status := http.StatusBadGateway
	switch {
	case errors.Is(err, ErrNotFound):
		status = http.StatusNotFound
		p.n.notFound.Add(1)
	case errors.Is(err, ErrNotReady):
		status = http.StatusServiceUnavailable
		p.n.notReady.Add(1)
	case errors.Is(err, ErrUnsupported):
		status = http.StatusNotImplemented
		p.n.resolveErrors.Add(1)
	default:
		p.n.resolveErrors.Add(1)
		p.log.Error("ingress: resolve failed", "sandbox", route.SandboxID, "error", err)
	}
	if status == http.StatusServiceUnavailable {
		// 客户端刚创建完沙箱就来访问是最常见的场景：几百毫秒之后它就绪了。告诉客户端等一下再来。
		w.Header().Set("Retry-After", "1")
	}
	http.Error(w, "OpenSandbox Ingress: "+err.Error(), status)
}
```

运行：

```bash
gofmt -l ingress/ ; go vet ./ingress/ && echo vet ok
```

你应该看到（节选，时间/数字会略有出入）：

```
vet ok
```

## 第 4 步：代理测试

夹具：`fakeCluster`（"沙箱 ID → 回答"的表）+ 真的 `httptest` 上游（监听 127.0.0.1）+ 真的代理服务器。**没有任何 mock 的 HTTP 层**——请求真的走了 TCP。

**转发的忠实度**

- `TestProxiesRequestsAndResponsesFaithfully`：方法、查询串、请求体、自定义头、状态码、多值响应头（两个 `Set-Cookie` 必须还是两个）、PowerBy 头。
- `TestURIModeStripsTheRoutePrefixAndKeepsEscapes`：`/a%2Fb/c` 到上游仍是 `/a%2Fb/c`；空路径、`/`、查询串。
- `TestHeaderModeRoutesByHostAndKeepsThePath`：按 Host 路由，显式的头优先。
- `TestRoutingHeadersNeverReachTheSandbox`、`TestTheUpstreamSeesItsOwnAddressAsHost`。
- `TestForwardedHeadersAreOursNotTheClients`、`TestForwardedForCanBeTrustedBehindAGateway`：来源地址的默认不信任与显式信任。

**错误**

- `TestEveryFailureHasItsOwnStatusAndNothingElseDoes`：八种输入 → 八个状态码 + `Retry-After` + 错误体前缀 + 计数器。
- `TestADeadUpstreamIsA502ThatDoesNotLeakTheAddress`：错误体里没有 IP、端口、"refused"。
- `TestAProviderPanicIsAContainedBadGateway`：Provider 里的 bug 不会带崩服务，也不会把 panic 内容给客户端。

**流式与中断**

- `TestStreamingResponsesAreDeliveredAsTheyAreProduced`：上游发完第一个事件就停住等测试放行——如果代理缓冲响应，测试会死锁在这里。
- `TestLargeBodiesStreamBothWays`：8 MiB 回显，哈希一致。
- `TestTheProxyDoesNotAddCompressionOnItsOwn`。
- `TestAnAbortedUpstreamResponseNeverLooksLikeASuccess`：上游声明 100 字节只发 10 字节就断——客户端必须察觉。
- `TestAnEventStreamCutOffMidwayIsNotPaddedWithAnErrorPage`：事件流被截断，已提交的 200 不能变成 502，数据流里不能有错误文字。
- `TestAClientThatLeavesIsNotTheSandboxsFault`：客户端取消 → 上游请求的 context 也被取消，`ClientAborts==1`、`UpstreamErrors==0`。

**路由与并发**

- `TestTheRouteIsLookedUpOnEveryRequest`：换了地址立刻生效；沙箱消失立刻 404。
- `TestManyClientsManySandboxesNoCrossTalk`：16 个客户端 × 25 个请求 × 8 个沙箱，没有一个送错。
- `TestUpgradedConnectionsAreTunnelled`：`Upgrade` 请求被透传成双向隧道（WebSocket 的底层）。下一课在它上面加消息级的东西。

**其它**：`/healthz` 的边界、环境代理被忽略、传输层策略、拨号失败的行为。

**新建 `ingress/proxy_test.go`**

```go
package ingress

import (
	"bufio"
	"bytes"
	"context"
	"crypto/sha256"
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
)

// ---- 夹具 ----

// fakeCluster 是一张"沙箱 ID → 回答"的表，让代理测试不依赖 Kubernetes。
type fakeCluster struct {
	mu   sync.Mutex
	rows map[string]func() (*Endpoint, error)
}

func (f *fakeCluster) Resolve(_ context.Context, t Target) (*Endpoint, error) {
	f.mu.Lock()
	row := f.rows[t.SandboxID]
	f.mu.Unlock()
	if row == nil {
		return nil, fmt.Errorf("%w: %s", ErrNotFound, t.SandboxID)
	}
	return row()
}

func (f *fakeCluster) set(id string, row func() (*Endpoint, error)) {
	f.mu.Lock()
	defer f.mu.Unlock()
	if f.rows == nil {
		f.rows = map[string]func() (*Endpoint, error){}
	}
	f.rows[id] = row
}

func (f *fakeCluster) at(id, host string) {
	f.set(id, func() (*Endpoint, error) { return &Endpoint{Host: host}, nil })
}

// upstream 起一个真的 HTTP 服务（监听 127.0.0.1），返回端口。
func upstream(t *testing.T, h http.Handler) int {
	t.Helper()
	ts := httptest.NewServer(h)
	t.Cleanup(ts.Close)
	_, p, _ := net.SplitHostPort(ts.Listener.Addr().String())
	n, _ := strconv.Atoi(p)
	return n
}

type rig struct {
	t   *testing.T
	fc  *fakeCluster
	p   *Proxy
	srv *httptest.Server
}

func newRig(t *testing.T, mode Mode, mut ...func(*Options)) *rig {
	t.Helper()
	fc := &fakeCluster{}
	opt := Options{Mode: mode, Provider: fc}
	for _, m := range mut {
		m(&opt)
	}
	p := New(opt)
	srv := httptest.NewServer(p)
	t.Cleanup(srv.Close)
	return &rig{t: t, fc: fc, p: p, srv: srv}
}

// uri 返回 URI 模式下访问 sbx 的 URL。
func (r *rig) uri(id string, port int, rest string) string {
	return fmt.Sprintf("%s/%s/%d%s", r.srv.URL, id, port, rest)
}

// do 发请求，Host / 头可自定。禁用自动压缩与重定向，保证我们看到的就是代理给的。
func (r *rig) do(method, target string, body io.Reader, hdr map[string]string) (*http.Response, []byte) {
	r.t.Helper()
	req, err := http.NewRequest(method, target, body)
	if err != nil {
		r.t.Fatal(err)
	}
	for k, v := range hdr {
		if strings.EqualFold(k, "Host") {
			req.Host = v
			continue
		}
		req.Header.Set(k, v)
	}
	c := &http.Client{Transport: &http.Transport{DisableCompression: true}, CheckRedirect: func(*http.Request, []*http.Request) error { return http.ErrUseLastResponse }}
	resp, err := c.Do(req)
	if err != nil {
		r.t.Fatal(err)
	}
	defer resp.Body.Close()
	b, _ := io.ReadAll(resp.Body)
	return resp, b
}

// ---- 基本转发 ----

func TestProxiesRequestsAndResponsesFaithfully(t *testing.T) {
	var got struct {
		method, uri, body, ctype, custom string
	}
	port := upstream(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		b, _ := io.ReadAll(r.Body)
		got.method, got.uri, got.body = r.Method, r.RequestURI, string(b)
		got.ctype, got.custom = r.Header.Get("Content-Type"), r.Header.Get("X-Custom")
		w.Header().Set("X-Reply", "yes")
		w.Header().Add("Set-Cookie", "a=1")
		w.Header().Add("Set-Cookie", "b=2")
		w.WriteHeader(http.StatusCreated)
		io.WriteString(w, "created:"+string(b))
	}))
	r := newRig(t, ModeURI)
	r.fc.at("web", "127.0.0.1")

	resp, body := r.do("POST", r.uri("web", port, "/v1/things?x=1&y=a%20b"), strings.NewReader(`{"k":"v"}`),
		map[string]string{"Content-Type": "application/json", "X-Custom": "hello"})

	if resp.StatusCode != 201 || string(body) != `created:{"k":"v"}` {
		t.Fatalf("响应不对: %d %q", resp.StatusCode, body)
	}
	if got.method != "POST" || got.uri != "/v1/things?x=1&y=a%20b" || got.body != `{"k":"v"}` || got.ctype != "application/json" || got.custom != "hello" {
		t.Fatalf("上游看到的请求不对: %+v", got)
	}
	if resp.Header.Get("X-Reply") != "yes" {
		t.Fatal("响应头丢了")
	}
	if cs := resp.Header.Values("Set-Cookie"); len(cs) != 2 {
		t.Fatalf("多值响应头必须保持多值: %v", cs)
	}
	if resp.Header.Get("Reverse-Proxy-Server-PowerBy") != "OpenSandbox-ingress" {
		t.Fatal("被代理的响应应该带 PowerBy 头")
	}
}

func TestURIModeStripsTheRoutePrefixAndKeepsEscapes(t *testing.T) {
	seen := make(chan string, 4)
	port := upstream(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) { seen <- r.RequestURI }))
	r := newRig(t, ModeURI)
	r.fc.at("web", "127.0.0.1")
	for _, c := range []struct{ rest, want string }{
		{"/v1/ping", "/v1/ping"},
		{"", "/"},
		{"/", "/"},
		{"/a%2Fb/c", "/a%2Fb/c"}, // %2F 不能被还原成 /
		{"/a%20b", "/a%20b"},
		{"/x?q=1&q=2", "/x?q=1&q=2"},
	} {
		r.do("GET", r.uri("web", port, c.rest), nil, nil)
		if got := <-seen; got != c.want {
			t.Errorf("rest=%q: 上游看到 %q，想要 %q", c.rest, got, c.want)
		}
	}
}

func TestHeaderModeRoutesByHostAndKeepsThePath(t *testing.T) {
	seen := make(chan string, 4)
	port := upstream(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) { seen <- r.RequestURI }))
	r := newRig(t, ModeHeader)
	r.fc.at("web", "127.0.0.1")
	host := fmt.Sprintf("web-%d.sandbox.example.com", port)

	resp, _ := r.do("GET", r.srv.URL+"/a/b?c=d", nil, map[string]string{"Host": host})
	if resp.StatusCode != 200 || <-seen != "/a/b?c=d" {
		t.Fatalf("按 Host 路由失败: %d", resp.StatusCode)
	}
	// 显式的路由头优先于 Host。
	r.fc.at("other", "127.0.0.1")
	resp, _ = r.do("GET", r.srv.URL+"/z", nil, map[string]string{"Host": "ignored-1.example.com", "OpenSandbox-Ingress-To": fmt.Sprintf("other-%d.x", port)})
	if resp.StatusCode != 200 || <-seen != "/z" {
		t.Fatalf("按路由头路由失败: %d", resp.StatusCode)
	}
}

func TestRoutingHeadersNeverReachTheSandbox(t *testing.T) {
	hdr := make(chan http.Header, 1)
	port := upstream(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) { hdr <- r.Header.Clone() }))
	r := newRig(t, ModeHeader)
	r.fc.at("web", "127.0.0.1")
	r.do("GET", r.srv.URL+"/", nil, map[string]string{
		"OpenSandbox-Ingress-To":    fmt.Sprintf("web-%d.x", port),
		"OPEN-SANDBOX-INGRESS":      "old-1.x",
		"OpenSandbox-Access-Renew":  "skip",
		"OpenSandbox-Skip-Activity": "skip",
		"X-Keep":                    "me",
	})
	h := <-hdr
	for _, name := range []string{HeaderIngressTo, HeaderIngressToDeprecated, HeaderAccessRenew, HeaderSkipActivity} {
		if v := h.Values(name); len(v) > 0 {
			t.Errorf("%s 泄漏给了沙箱: %v", name, v)
		}
	}
	if h.Get("X-Keep") != "me" {
		t.Fatal("普通请求头必须保留")
	}
}

func TestTheUpstreamSeesItsOwnAddressAsHost(t *testing.T) {
	host := make(chan string, 1)
	port := upstream(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) { host <- r.Host }))
	r := newRig(t, ModeURI)
	r.fc.at("web", "127.0.0.1")
	r.do("GET", r.uri("web", port, "/"), nil, nil)
	if got, want := <-host, fmt.Sprintf("127.0.0.1:%d", port); got != want {
		t.Fatalf("Host=%q, want %q", got, want)
	}
}

// ---- 转发头 ----

func TestForwardedHeadersAreOursNotTheClients(t *testing.T) {
	h := make(chan http.Header, 2)
	port := upstream(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) { h <- r.Header.Clone() }))
	r := newRig(t, ModeURI)
	r.fc.at("web", "127.0.0.1")
	r.do("GET", r.uri("web", port, "/"), nil, map[string]string{"X-Forwarded-For": "6.6.6.6", "X-Forwarded-Host": "evil", "X-Forwarded-Proto": "https", "Forwarded": "for=6.6.6.6"})
	got := <-h
	if got.Get("X-Forwarded-For") != "127.0.0.1" {
		t.Errorf("默认不信任客户端自称的来源: %q", got.Get("X-Forwarded-For"))
	}
	if got.Get("X-Forwarded-Proto") != "http" || got.Get("X-Forwarded-Host") == "evil" {
		t.Errorf("X-Forwarded-Proto/Host 应该由我们重写: %v", got)
	}
	if got.Get("Forwarded") != "" {
		t.Errorf("Forwarded 头应该被丢弃: %q", got.Get("Forwarded"))
	}
}

func TestForwardedForCanBeTrustedBehindAGateway(t *testing.T) {
	h := make(chan http.Header, 1)
	port := upstream(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) { h <- r.Header.Clone() }))
	r := newRig(t, ModeURI, func(o *Options) { o.TrustForwardedFor = true })
	r.fc.at("web", "127.0.0.1")
	r.do("GET", r.uri("web", port, "/"), nil, map[string]string{"X-Forwarded-For": "203.0.113.9"})
	if got := (<-h).Get("X-Forwarded-For"); got != "203.0.113.9, 127.0.0.1" {
		t.Fatalf("应该在客户端给的链后面追加我们看到的对端: %q", got)
	}
}

// ---- 错误映射 ----

func TestEveryFailureHasItsOwnStatusAndNothingElseDoes(t *testing.T) {
	r := newRig(t, ModeURI)
	r.fc.set("notready", func() (*Endpoint, error) { return nil, fmt.Errorf("%w: default/notready (ready: 0/1)", ErrNotReady) })
	r.fc.set("unsupported", func() (*Endpoint, error) { return nil, ErrUnsupported })
	r.fc.set("broken", func() (*Endpoint, error) { return nil, errors.New("informer exploded") })
	r.fc.set("ambiguous", func() (*Endpoint, error) {
		return nil, fmt.Errorf("%w %q found in multiple namespaces", ErrAmbiguous, "ambiguous")
	})

	cases := []struct {
		target     string
		status     int
		retryAfter string
	}{
		{r.uri("missing", 80, "/"), 404, ""},
		{r.uri("notready", 80, "/"), 503, "1"},
		{r.uri("unsupported", 80, "/"), 501, ""},
		{r.uri("broken", 80, "/"), 502, ""},
		{r.uri("ambiguous", 80, "/"), 502, ""},
		{r.srv.URL + "/", 400, ""},
		{r.srv.URL + "/web/notaport/x", 400, ""},
		{r.srv.URL + "/UPPER/80/x", 400, ""},
	}
	for _, c := range cases {
		resp, body := r.do("GET", c.target, nil, nil)
		if resp.StatusCode != c.status {
			t.Errorf("%s: 状态 %d, 想要 %d (%s)", c.target, resp.StatusCode, c.status, body)
		}
		if resp.Header.Get("Retry-After") != c.retryAfter {
			t.Errorf("%s: Retry-After=%q, 想要 %q", c.target, resp.Header.Get("Retry-After"), c.retryAfter)
		}
		if !strings.HasPrefix(string(body), "OpenSandbox Ingress:") {
			t.Errorf("%s: 错误体应该说明是 ingress 回的: %q", c.target, body)
		}
	}
	st := r.p.Stats()
	if st.Requests != 8 || st.BadRoute != 3 || st.NotFound != 1 || st.NotReady != 1 || st.ResolveErrors != 3 || st.Proxied != 0 {
		t.Fatalf("计数不对: %+v", st)
	}
}

func TestADeadUpstreamIsA502ThatDoesNotLeakTheAddress(t *testing.T) {
	// 占一个端口再关掉：拿到一个确定没人监听的端口。
	l, _ := net.Listen("tcp", "127.0.0.1:0")
	port := l.Addr().(*net.TCPAddr).Port
	l.Close()
	r := newRig(t, ModeURI)
	r.fc.at("gone", "127.0.0.1")
	resp, body := r.do("GET", r.uri("gone", port, "/"), nil, nil)
	if resp.StatusCode != 502 {
		t.Fatalf("status=%d", resp.StatusCode)
	}
	if strings.Contains(string(body), "127.0.0.1") || strings.Contains(string(body), strconv.Itoa(port)) || strings.Contains(string(body), "refused") {
		t.Fatalf("错误体泄漏了集群内部地址: %q", body)
	}
	if st := r.p.Stats(); st.UpstreamErrors != 1 || st.Proxied != 1 {
		t.Fatalf("%+v", st)
	}
}

func TestAProviderPanicIsAContainedBadGateway(t *testing.T) {
	r := newRig(t, ModeURI)
	r.fc.set("boom", func() (*Endpoint, error) { panic("provider bug") })
	resp, body := r.do("GET", r.uri("boom", 80, "/"), nil, nil)
	if resp.StatusCode != 502 || !strings.HasPrefix(string(body), "OpenSandbox Ingress:") {
		t.Fatalf("%d %q", resp.StatusCode, body)
	}
	if strings.Contains(string(body), "provider bug") {
		t.Fatal("panic 的内容不该给客户端")
	}
	// 服务还活着。
	r.fc.at("ok", "127.0.0.1")
	port := upstream(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) { io.WriteString(w, "still up") }))
	if _, b := r.do("GET", r.uri("ok", port, "/"), nil, nil); string(b) != "still up" {
		t.Fatalf("panic 之后服务应该继续工作: %q", b)
	}
	if r.p.Stats().Panics != 1 {
		t.Fatalf("%+v", r.p.Stats())
	}
}

// ---- 流式 ----

func TestStreamingResponsesAreDeliveredAsTheyAreProduced(t *testing.T) {
	release := make(chan struct{})
	port := upstream(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Content-Type", "text/event-stream")
		io.WriteString(w, "data: one\n\n")
		w.(http.Flusher).Flush()
		<-release // 第二个事件要等测试放行；如果代理缓冲整个响应，测试会在这里死锁
		io.WriteString(w, "data: two\n\n")
	}))
	r := newRig(t, ModeURI)
	r.fc.at("sse", "127.0.0.1")
	resp, err := http.Get(r.uri("sse", port, "/events"))
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	br := bufio.NewReader(resp.Body)
	line, err := br.ReadString('\n')
	if err != nil || line != "data: one\n" {
		t.Fatalf("第一个事件应该在上游结束之前就到达: %q %v", line, err)
	}
	close(release)
	rest, _ := io.ReadAll(br)
	if !strings.Contains(string(rest), "data: two") {
		t.Fatalf("第二个事件丢了: %q", rest)
	}
}

func TestLargeBodiesStreamBothWays(t *testing.T) {
	port := upstream(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) { io.Copy(w, r.Body) })) // 回显
	r := newRig(t, ModeURI)
	r.fc.at("echo", "127.0.0.1")
	payload := bytes.Repeat([]byte("0123456789abcdef"), 1<<19) // 8 MiB
	resp, body := r.do("POST", r.uri("echo", port, "/"), bytes.NewReader(payload), nil)
	if resp.StatusCode != 200 || sha256.Sum256(body) != sha256.Sum256(payload) {
		t.Fatalf("8 MiB 回显不一致: %d, %d bytes", resp.StatusCode, len(body))
	}
}

func TestTheProxyDoesNotAddCompressionOnItsOwn(t *testing.T) {
	enc := make(chan string, 2)
	port := upstream(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		enc <- r.Header.Get("Accept-Encoding")
		w.Header().Set("Content-Encoding", "gzip")
		io.WriteString(w, "not really gzip")
	}))
	r := newRig(t, ModeURI)
	r.fc.at("web", "127.0.0.1")
	resp, body := r.do("GET", r.uri("web", port, "/"), nil, nil)
	if got := <-enc; got != "" {
		t.Fatalf("客户端没要求压缩，上游不该收到 Accept-Encoding: %q", got)
	}
	// 上游声明了什么，客户端就看到什么——代理不替任何一方解压。
	if resp.Header.Get("Content-Encoding") != "gzip" || string(body) != "not really gzip" {
		t.Fatalf("%v %q", resp.Header, body)
	}
	r.do("GET", r.uri("web", port, "/"), nil, map[string]string{"Accept-Encoding": "br"})
	if got := <-enc; got != "br" {
		t.Fatalf("客户端要求的编码要原样传给上游: %q", got)
	}
}

// ---- 客户端和上游中途断开 ----

// rawUpstream 起一个只会回固定字节然后断开的"上游"。
func rawUpstream(t *testing.T, reply string) int {
	t.Helper()
	l, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() { l.Close() })
	go func() {
		for {
			c, err := l.Accept()
			if err != nil {
				return
			}
			go func() {
				http.ReadRequest(bufio.NewReader(c))
				io.WriteString(c, reply)
				c.Close()
			}()
		}
	}()
	return l.Addr().(*net.TCPAddr).Port
}

func TestAnAbortedUpstreamResponseNeverLooksLikeASuccess(t *testing.T) {
	r := newRig(t, ModeURI)
	r.fc.at("cut", "127.0.0.1")
	// 上游声明 100 字节，只发 10 字节就断开。
	port := rawUpstream(t, "HTTP/1.1 200 OK\r\nContent-Length: 100\r\n\r\n0123456789")
	resp, err := http.Get(r.uri("cut", port, "/"))
	if err != nil {
		return // 连接被直接关掉：客户端也知道出事了
	}
	defer resp.Body.Close()
	b, err := io.ReadAll(resp.Body)
	if err == nil {
		t.Fatalf("客户端必须察觉响应不完整，而不是读到一个看起来正常结束的短响应: %q", b)
	}
	if strings.Contains(string(b), "OpenSandbox Ingress") {
		t.Fatalf("不能把错误文字混进数据流: %q", b)
	}
}

func TestAnEventStreamCutOffMidwayIsNotPaddedWithAnErrorPage(t *testing.T) {
	r := newRig(t, ModeURI)
	r.fc.at("sse", "127.0.0.1")
	// 事件流（会立刻 Flush 响应头），发了半个事件，分块编码还没结束就断开。
	port := rawUpstream(t, "HTTP/1.1 200 OK\r\nContent-Type: text/event-stream\r\nTransfer-Encoding: chunked\r\n\r\n6\r\ndata: \r\n")
	resp, err := http.Get(r.uri("sse", port, "/"))
	if err != nil {
		t.Fatalf("响应头已经发出，客户端应该拿到 200: %v", err)
	}
	defer resp.Body.Close()
	if resp.StatusCode != 200 {
		t.Fatalf("status=%d", resp.StatusCode)
	}
	b, err := io.ReadAll(resp.Body)
	if err == nil {
		t.Fatalf("流被截断，客户端必须读到错误: %q", b)
	}
	// 已经提交的 200 不能再变成 502，更不能在数据流中间冒出一段错误文字。
	if strings.Contains(string(b), "OpenSandbox") || strings.Contains(string(b), "Bad Gateway") {
		t.Fatalf("数据流被污染: %q", b)
	}
}

func TestAClientThatLeavesIsNotTheSandboxsFault(t *testing.T) {
	started := make(chan struct{})
	upCtxDone := make(chan struct{})
	port := upstream(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		close(started)
		<-r.Context().Done() // 客户端走了，取消要传到上游
		close(upCtxDone)
	}))
	r := newRig(t, ModeURI)
	r.fc.at("slow", "127.0.0.1")
	ctx, cancel := context.WithCancel(context.Background())
	req, _ := http.NewRequestWithContext(ctx, "GET", r.uri("slow", port, "/"), nil)
	errc := make(chan error, 1)
	go func() { _, err := http.DefaultClient.Do(req); errc <- err }()
	<-started
	cancel()
	<-errc
	select {
	case <-upCtxDone:
	case <-time.After(5 * time.Second):
		t.Fatal("客户端取消之后，上游的请求没有被取消")
	}
	eventually(t, "记为客户端中断", func() bool { return r.p.Stats().ClientAborts == 1 })
	if r.p.Stats().UpstreamErrors != 0 {
		t.Fatalf("客户端自己走了不能记成上游错误: %+v", r.p.Stats())
	}
}

// ---- 路由是每次请求现查的 ----

func TestTheRouteIsLookedUpOnEveryRequest(t *testing.T) {
	var a, b atomic.Int64
	pa := upstream(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) { a.Add(1) }))
	pb := upstream(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) { b.Add(1) }))
	r := newRig(t, ModeHeader)
	r.fc.at("web", "127.0.0.1")
	for i := 0; i < 3; i++ {
		r.do("GET", r.srv.URL+"/", nil, map[string]string{"Host": fmt.Sprintf("web-%d.x", pa)})
	}
	// 沙箱被换掉：同一个 ID，另一个端口（这里用端口代表"换了一个 Pod"）。
	for i := 0; i < 2; i++ {
		r.do("GET", r.srv.URL+"/", nil, map[string]string{"Host": fmt.Sprintf("web-%d.x", pb)})
	}
	if a.Load() != 3 || b.Load() != 2 {
		t.Fatalf("a=%d b=%d", a.Load(), b.Load())
	}
	// 沙箱消失：立刻 404，而不是继续打旧地址。
	r.fc.set("web", func() (*Endpoint, error) { return nil, ErrNotFound })
	resp, _ := r.do("GET", r.srv.URL+"/", nil, map[string]string{"Host": fmt.Sprintf("web-%d.x", pa)})
	if resp.StatusCode != 404 || a.Load() != 3 {
		t.Fatalf("status=%d a=%d", resp.StatusCode, a.Load())
	}
}

func TestManyClientsManySandboxesNoCrossTalk(t *testing.T) {
	r := newRig(t, ModeURI)
	const n = 8
	ports := make([]int, n)
	for i := 0; i < n; i++ {
		id := fmt.Sprintf("sbx%d", i)
		ports[i] = upstream(t, http.HandlerFunc(func(w http.ResponseWriter, req *http.Request) {
			io.WriteString(w, id+" "+req.URL.Path)
		}))
		r.fc.at(id, "127.0.0.1")
	}
	var wg sync.WaitGroup
	var bad atomic.Int64
	for g := 0; g < 16; g++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for j := 0; j < 25; j++ {
				i := (g + j) % n
				resp, err := http.Get(r.uri(fmt.Sprintf("sbx%d", i), ports[i], "/p"+strconv.Itoa(j)))
				if err != nil {
					bad.Add(1)
					continue
				}
				b, _ := io.ReadAll(resp.Body)
				resp.Body.Close()
				if string(b) != fmt.Sprintf("sbx%d /p%d", i, j) {
					bad.Add(1)
				}
			}
		}()
	}
	wg.Wait()
	if bad.Load() != 0 {
		t.Fatalf("%d 个请求被送错或失败", bad.Load())
	}
}

// ---- 升级（WebSocket 的底层）----

func TestUpgradedConnectionsAreTunnelled(t *testing.T) {
	// 上游：收到 Upgrade 请求后回 101，然后把收到的每一行回显成大写。
	l, _ := net.Listen("tcp", "127.0.0.1:0")
	t.Cleanup(func() { l.Close() })
	go func() {
		for {
			c, err := l.Accept()
			if err != nil {
				return
			}
			go func() {
				defer c.Close()
				br := bufio.NewReader(c)
				if _, err := http.ReadRequest(br); err != nil {
					return
				}
				io.WriteString(c, "HTTP/1.1 101 Switching Protocols\r\nConnection: Upgrade\r\nUpgrade: echo\r\n\r\n")
				for {
					line, err := br.ReadString('\n')
					if err != nil {
						return
					}
					io.WriteString(c, strings.ToUpper(line))
				}
			}()
		}
	}()
	r := newRig(t, ModeURI)
	r.fc.at("ws", "127.0.0.1")
	u, _ := url.Parse(r.srv.URL)
	c, err := net.Dial("tcp", u.Host)
	if err != nil {
		t.Fatal(err)
	}
	defer c.Close()
	fmt.Fprintf(c, "GET /ws/%d/chat HTTP/1.1\r\nHost: x\r\nConnection: Upgrade\r\nUpgrade: echo\r\n\r\n", l.Addr().(*net.TCPAddr).Port)
	br := bufio.NewReader(c)
	resp, err := http.ReadResponse(br, nil)
	if err != nil || resp.StatusCode != 101 || resp.Header.Get("Upgrade") != "echo" {
		t.Fatalf("握手失败: %v %v", resp, err)
	}
	for _, msg := range []string{"hello\n", "again\n"} {
		io.WriteString(c, msg)
		got, err := br.ReadString('\n')
		if err != nil || got != strings.ToUpper(msg) {
			t.Fatalf("隧道里的回显不对: %q %v", got, err)
		}
	}
}

// ---- 其它 ----

func TestHealthzIsServedOnlyWhenItIsNotARoute(t *testing.T) {
	seen := make(chan string, 1)
	port := upstream(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) { seen <- r.URL.Path; io.WriteString(w, "app") }))
	r := newRig(t, ModeHeader)
	r.fc.at("web", "127.0.0.1")
	// kubelet 的探针：Host 是 Pod IP，不是一个路由。
	resp, body := r.do("GET", r.srv.URL+"/healthz", nil, map[string]string{"Host": "10.0.0.5:8080"})
	if resp.StatusCode != 200 || string(body) != "OK" {
		t.Fatalf("探活: %d %q", resp.StatusCode, body)
	}
	if r.p.Stats().Requests != 0 {
		t.Fatal("探活不该算作被代理的请求")
	}
	// 沙箱里的应用恰好也有 /healthz：那是应用的，必须转进去。
	resp, body = r.do("GET", r.srv.URL+"/healthz", nil, map[string]string{"Host": fmt.Sprintf("web-%d.x", port)})
	if string(body) != "app" || <-seen != "/healthz" {
		t.Fatalf("沙箱自己的 /healthz 被 ingress 截走了: %q", body)
	}
	// POST /healthz 不是探活。
	resp, _ = r.do("POST", r.srv.URL+"/healthz", nil, map[string]string{"Host": "10.0.0.5:8080"})
	if resp.StatusCode != 400 {
		t.Fatalf("status=%d", resp.StatusCode)
	}
}

func TestEnvironmentProxySettingsAreIgnored(t *testing.T) {
	// 沙箱地址是集群内部地址。机器上设了 HTTP_PROXY，不能让流量绕去代理那边。
	t.Setenv("HTTP_PROXY", "http://127.0.0.1:1")
	t.Setenv("http_proxy", "http://127.0.0.1:1")
	t.Setenv("NO_PROXY", "")
	port := upstream(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) { io.WriteString(w, "direct") }))
	r := newRig(t, ModeURI)
	r.fc.at("web", "127.0.0.1")
	if resp, b := r.do("GET", r.uri("web", port, "/"), nil, nil); resp.StatusCode != 200 || string(b) != "direct" {
		t.Fatalf("%d %q", resp.StatusCode, b)
	}
}

func TestADeadHostFailsFastInsteadOfHangingTheClient(t *testing.T) {
	if testing.Short() {
		t.Skip()
	}
	// 192.0.2.0/24 是文档保留网段，路由不通：拨号只会超时，不会被拒绝。
	r := newRig(t, ModeURI)
	r.fc.at("ghost", "192.0.2.1")
	start := time.Now()
	resp, _ := r.do("GET", r.uri("ghost", 80, "/"), nil, nil)
	took := time.Since(start)
	if resp.StatusCode != 502 {
		t.Fatalf("status=%d", resp.StatusCode)
	}
	if took > 8*time.Second {
		t.Fatalf("拨号超时应该是 5 秒左右，实际 %v", took)
	}
}

func TestTheTransportPolicyIsWhatTheComplaintsAboutProxiesTaughtUs(t *testing.T) {
	tr := NewTransport()
	if tr.Proxy != nil {
		t.Error("沙箱地址是集群内部地址，不能走环境变量里的代理（loopback 之外的地址会被 Go 悄悄送去 HTTP_PROXY）")
	}
	if !tr.DisableCompression {
		t.Error("透明代理不该改写 Accept-Encoding")
	}
	if tr.DialContext == nil {
		t.Error("必须自己控制拨号（带超时）")
	}
	if tr.MaxIdleConnsPerHost > 16 || tr.IdleConnTimeout > time.Minute {
		t.Errorf("目标是成千上万个不同的 Pod IP：每个 IP 少留空闲连接、早点放掉 (%d, %v)", tr.MaxIdleConnsPerHost, tr.IdleConnTimeout)
	}
	if tr.ResponseHeaderTimeout != 0 {
		t.Error("不能限制响应头的等待时间：长命令在结束之前可能不吐响应头")
	}
}
```

运行：

```bash
gofmt -l ingress/ ; go vet ./ingress/ && go test -race -count=1 -v -skip EndToEnd ./ingress/ 2>&1 | grep -E '^(--- |ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestResolveAReadySandbox (0.01s)
--- PASS: TestUnknownSandboxIsNotFound (0.00s)
--- PASS: TestASandboxThatIsNotReadyYetIsNotReady (0.02s)
--- PASS: TestReadyButWithoutAnyAddressIsNotReady (0.01s)
--- PASS: TestTheFirstNonEmptyEndpointIsUsed (0.01s)
--- PASS: TestASandboxBeingDeletedIsGone (0.01s)
--- PASS: TestSameNameInTwoNamespacesIsAmbiguousUnlessScoped (0.01s)
--- PASS: TestTheAccessTokenIsReportedTrimmed (0.01s)
--- PASS: TestChangesInTheClusterShowUpWithoutRestartingAnything (0.01s)
--- PASS: TestTheProviderAnswersFromTheCacheEvenWhenTheControlPlaneIsDown (0.01s)
--- PASS: TestProxiesRequestsAndResponsesFaithfully (0.00s)
--- PASS: TestURIModeStripsTheRoutePrefixAndKeepsEscapes (0.01s)
--- PASS: TestHeaderModeRoutesByHostAndKeepsThePath (0.00s)
--- PASS: TestRoutingHeadersNeverReachTheSandbox (0.00s)
--- PASS: TestTheUpstreamSeesItsOwnAddressAsHost (0.00s)
--- PASS: TestForwardedHeadersAreOursNotTheClients (0.00s)
--- PASS: TestForwardedForCanBeTrustedBehindAGateway (0.00s)
--- PASS: TestEveryFailureHasItsOwnStatusAndNothingElseDoes (0.01s)
--- PASS: TestADeadUpstreamIsA502ThatDoesNotLeakTheAddress (0.00s)
--- PASS: TestAProviderPanicIsAContainedBadGateway (0.00s)
--- PASS: TestStreamingResponsesAreDeliveredAsTheyAreProduced (0.00s)
--- PASS: TestLargeBodiesStreamBothWays (0.73s)
--- PASS: TestTheProxyDoesNotAddCompressionOnItsOwn (0.00s)
--- PASS: TestAnAbortedUpstreamResponseNeverLooksLikeASuccess (0.00s)
--- PASS: TestAnEventStreamCutOffMidwayIsNotPaddedWithAnErrorPage (0.00s)
--- PASS: TestAClientThatLeavesIsNotTheSandboxsFault (0.00s)
--- PASS: TestTheRouteIsLookedUpOnEveryRequest (0.01s)
--- PASS: TestManyClientsManySandboxesNoCrossTalk (0.28s)
--- PASS: TestUpgradedConnectionsAreTunnelled (0.00s)
--- PASS: TestHealthzIsServedOnlyWhenItIsNotARoute (0.01s)
--- PASS: TestEnvironmentProxySettingsAreIgnored (0.00s)
--- PASS: TestADeadHostFailsFastInsteadOfHangingTheClient (0.00s)
--- PASS: TestTheTransportPolicyIsWhatTheComplaintsAboutProxiesTaughtUs (0.00s)
--- PASS: TestParsePort (0.00s)
--- PASS: TestParseHostRoute (0.00s)
--- PASS: TestParseURIRoute (0.00s)
--- PASS: TestHeaderModeRouteSources (0.00s)
--- PASS: TestHeaderModeKeepsEscapedPaths (0.00s)
--- PASS: TestURIModeIgnoresHeadersAndHost (0.00s)
--- PASS: TestUnknownModeIsRejected (0.00s)
PASS
ok  	example.com/miniosb/ingress	2.217s
```

## 第 5 步：端到端——真调度器、真 kubelet、真进程，经 ingress 访问

前面的测试里，沙箱是"一张表"。最后要证明整条链真的通：BatchSandbox 控制器创建 Pod，kubelet 拉起一个真正在监听的进程，Pod 就绪后控制器写出 `endpoints`，**ingress 自己的 informer** 看到它，请求才通。

沙箱进程是**测试二进制自己**：`TestMain` 看到 `-ingress.serve=ADDR` 就变成一个小 HTTP 服务。不依赖任何外部程序。

一个迷你集群的限制要说在前面：**我们没有网络命名空间**，所有 Pod 共享宿主机网络，所以 kubelet 把"容器端口 8080"换成一个独一无二的宿主机端口。真实集群里路由里写的是容器端口；这里写的是 Pod 状态里 `ports.http` 的那个端口。

两个场景：

1. **模板沙箱**：创建后到就绪前，客户端只能看到 404（ingress 缓存里还没有）和 503（有了但没就绪，带 `Retry-After`），**绝不能是 502**——那意味着 ingress 把流量送给了一个还没在监听的地址。就绪后拿到进程的真实响应（包括 `%2F` 原样到达）；删除沙箱后，ingress 一看到删除标记就 404，**从此不再变**，整个过程没有一次上游错误。
2. **池化沙箱**：从 Pool 领到一个现成的 Pod，经 ingress 访问同样可达。对 ingress 来说两者没有区别——都只是 `endpoints` 注解。

**新建 `ingress/e2e_test.go`**

```go
package ingress

import (
	"context"
	"fmt"
	"io"
	"net/http"
	"net/http/httptest"
	"os"
	"strings"
	"sync"
	"syscall"
	"testing"
	"time"

	"example.com/miniosb/internal/kubetest"
	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/batchsandbox"
	"example.com/miniosb/kube/controller"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/kube/informer"
	"example.com/miniosb/kube/kubelet"
	"example.com/miniosb/kube/scheduler"
)

// 端到端里的"沙箱"是测试二进制自己：kubelet 用 os/exec 把它再启动一遍，参数 -ingress.serve=ADDR 让它变成一个 HTTP 服务。
// 这样不依赖任何外部程序，进程是真的、端口是真的、被杀的时候也是真的死。
func TestMain(m *testing.M) {
	for _, a := range os.Args[1:] {
		if addr, ok := strings.CutPrefix(a, "-ingress.serve="); ok {
			serveAsSandbox(addr)
			return
		}
	}
	os.Exit(m.Run())
}

func serveAsSandbox(addr string) {
	name := os.Getenv("POD_NAME")
	mux := http.NewServeMux()
	mux.HandleFunc("/healthz", func(w http.ResponseWriter, r *http.Request) { io.WriteString(w, "ok") })
	mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "hello from %s %s?%s", name, r.URL.EscapedPath(), r.URL.RawQuery)
	})
	if err := http.ListenAndServe(addr, mux); err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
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

// stack：apiserver + 调度器 + kubelet（真进程）+ BatchSandbox / Pool 控制器 + GC + ingress。
type stack struct {
	t       *testing.T
	e       *kubetest.Env
	ingress *httptest.Server
	proxy   *Proxy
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
	if _, _, err := batchsandbox.SetupPool(m, batchsandbox.PoolOptions{Workers: 2}); err != nil {
		t.Fatal(err)
	}
	controller.NewGC(m, []controller.ResourceType{
		{Plural: "pools", Kind: core.PoolKind}, {Plural: "batchsandboxes", Kind: core.BatchSandboxKind}, {Plural: "pods", Kind: "Pod"},
	})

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
		NodeName: "n1", Client: e.Client, RootDir: t.TempDir(), Logf: t.Logf, PortLo: 45500, PortHi: 45700,
		Runtime: trackRT{inner: kubelet.ExecRuntime{}, mu: &mu, procs: &procs},
	})
	if err != nil {
		t.Fatal(err)
	}

	// ingress 有自己的 informer，只看 BatchSandbox。
	inf := informer.New(e.Client.Resource("batchsandboxes"), informer.Options{RetryDelay: 20 * time.Millisecond})
	prov, err := NewBatchSandboxProvider(inf)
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
		t.Fatal("ingress 的 informer 没有同步")
	}

	px := New(Options{Mode: ModeURI, Provider: prov})
	srv := httptest.NewServer(px)
	t.Cleanup(srv.Close)
	return &stack{t: t, e: e, ingress: srv, proxy: px}
}

func (s *stack) container() core.Container {
	return core.Container{
		Name:           "main",
		Command:        []string{os.Args[0], "-ingress.serve=127.0.0.1:$(PORT_HTTP)"},
		Ports:          []core.ContainerPort{{Name: "http", ContainerPort: 8080}},
		ReadinessProbe: &core.Probe{HTTPGet: &core.HTTPGetAction{Port: "http", Path: "/healthz"}, PeriodMillis: 50},
	}
}

func (s *stack) template() *core.PodTemplate {
	return &core.PodTemplate{Spec: core.PodSpec{RestartPolicy: core.RestartNever, Containers: []core.Container{s.container()}}}
}

func (s *stack) create(plural string, o *api.Object, spec any) {
	s.t.Helper()
	if err := o.SetSpec(spec); err != nil {
		s.t.Fatal(err)
	}
	if _, err := s.e.Client.Resource(plural).Create(context.Background(), o); err != nil {
		s.t.Fatal(err)
	}
}

func one() *int { n := 1; return &n }

// hostPort 是 Pod 真正监听的端口。我们没有网络命名空间，所有 Pod 共享宿主机，
// 所以"容器端口 8080"被 kubelet 换成了一个独一无二的宿主机端口——路由里的端口必须是这个。
// （真实集群里 Pod 有自己的 IP，路由里写的就是容器端口。）
func (s *stack) hostPort(pod string) int {
	o, err := s.e.Store.Get("pods", "default", pod)
	if err != nil {
		return 0
	}
	var st core.PodStatus
	_ = o.DecodeStatus(&st)
	return st.Ports["http"]
}

func (s *stack) get(id string, port int, rest string) (int, string, http.Header) {
	resp, err := http.Get(fmt.Sprintf("%s/%s/%d%s", s.ingress.URL, id, port, rest))
	if err != nil {
		s.t.Fatal(err)
	}
	defer resp.Body.Close()
	b, _ := io.ReadAll(resp.Body)
	return resp.StatusCode, string(b), resp.Header
}

func TestEndToEndASandboxIsReachableThroughIngressOnceReadyAndNotAfterDeletion(t *testing.T) {
	s := newStack(t)
	s.create("batchsandboxes", &api.Object{Metadata: api.ObjectMeta{Name: "sbx", Namespace: "default"}},
		core.BatchSandboxSpec{Replicas: one(), Template: s.template()})

	// 创建之后到就绪之前，客户端可能看到的只有 404（ingress 的缓存还没有它）和 503（有了但没就绪）——
	// 绝不该是 502：那意味着 ingress 把流量送给了一个还没在监听的地址。
	seen := map[int]int{}
	var body string
	var hdr http.Header
	eventually(t, "通过 ingress 拿到沙箱里的响应", func() bool {
		port := s.hostPort("sbx-0")
		if port == 0 {
			port = 1 // Pod 还没拿到端口：随便一个合法端口，反正此时沙箱不会就绪
		}
		code, b, h := s.get("sbx", port, "/hello%2Fworld?x=1")
		seen[code]++
		if code == 200 {
			body, hdr = b, h
			return true
		}
		if code == 503 && h.Get("Retry-After") != "1" {
			t.Fatalf("503 必须带 Retry-After")
		}
		return false
	})
	if seen[502] != 0 || seen[400] != 0 {
		t.Fatalf("就绪之前只应该看到 404/503: %v", seen)
	}
	if body != "hello from sbx-0 /hello%2Fworld?x=1" {
		t.Fatalf("body=%q", body)
	}
	if hdr.Get("Reverse-Proxy-Server-PowerBy") == "" {
		t.Fatal("缺少 PowerBy 头")
	}
	port := s.hostPort("sbx-0")

	// 删除沙箱：从 ingress 的缓存看到"正在删除"那一刻起，立刻是 404，从此不再有别的状态。
	if err := s.e.Client.Resource("batchsandboxes").Delete(context.Background(), "default", "sbx"); err != nil {
		t.Fatal(err)
	}
	eventually(t, "删除之后得到 404", func() bool {
		code, _, _ := s.get("sbx", port, "/")
		if code != 200 && code != 404 {
			t.Fatalf("删除过程中只允许 200（缓存还没更新）和 404，实际 %d", code)
		}
		return code == 404
	})
	never(t, 500*time.Millisecond, "404 之后又变了", func() bool {
		code, _, _ := s.get("sbx", port, "/")
		return code != 404
	})
	if st := s.proxy.Stats(); st.UpstreamErrors != 0 {
		t.Fatalf("整个过程不应该有上游错误: %+v", st)
	}
}

func TestEndToEndAPooledSandboxIsReachableThroughIngress(t *testing.T) {
	s := newStack(t)
	s.create("pools", &api.Object{Metadata: api.ObjectMeta{Name: "warm", Namespace: "default"}}, core.PoolSpec{
		Template: s.template(), Capacity: core.PoolCapacity{BufferMin: 1, BufferMax: 2, PoolMin: 1, PoolMax: 4},
	})
	s.create("batchsandboxes", &api.Object{Metadata: api.ObjectMeta{Name: "fast", Namespace: "default"}},
		core.BatchSandboxSpec{Replicas: one(), PoolRef: "warm"})

	var pod string
	eventually(t, "领到池里的 Pod", func() bool {
		o, err := s.e.Store.Get("batchsandboxes", "default", "fast")
		if err != nil {
			return false
		}
		a, _ := core.ParseAllocStatus(o)
		if len(a.Pods) == 1 {
			pod = a.Pods[0]
		}
		return pod != ""
	})
	var body string
	eventually(t, "通过 ingress 访问池里的 Pod", func() bool {
		port := s.hostPort(pod)
		if port == 0 {
			return false
		}
		code, b, _ := s.get("fast", port, "/pooled")
		body = b
		return code == 200
	})
	if body != "hello from "+pod+" /pooled?" {
		t.Fatalf("body=%q", body)
	}
	// 池化沙箱和模板沙箱对 ingress 来说没有区别：都只是 endpoints 注解。
}
```

运行：

```bash
go test -race -count=3 -v -run EndToEnd ./ingress/ 2>&1 | grep -E '^(--- |ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestEndToEndASandboxIsReachableThroughIngressOnceReadyAndNotAfterDeletion (0.64s)
--- PASS: TestEndToEndAPooledSandboxIsReachableThroughIngress (0.12s)
--- PASS: TestEndToEndASandboxIsReachableThroughIngressOnceReadyAndNotAfterDeletion (0.56s)
--- PASS: TestEndToEndAPooledSandboxIsReachableThroughIngress (0.13s)
--- PASS: TestEndToEndASandboxIsReachableThroughIngressOnceReadyAndNotAfterDeletion (0.60s)
--- PASS: TestEndToEndAPooledSandboxIsReachableThroughIngress (0.12s)
PASS
ok  	example.com/miniosb/ingress	2.202s
```

## 第 6 步：命令入口

`cmd/ingress` 把它们接起来：建 informer → 等**缓存同步完** → 才开始监听。顺序很重要：缓存没同步完就接流量，所有请求都会是 404。

`ReadHeaderTimeout` 防慢速请求头攻击；**不设**读写总超时——流式响应和升级连接可以非常长。`Shutdown` 会等在途请求结束，但管不了已经 `Hijack` 的升级连接，它们要到进程退出才断——这是后面要处理的问题。

**新建 `cmd/ingress/main.go`**

```go
// 命令 ingress 启动 OpenSandbox 的数据面入口。
package main

import (
	"context"
	"errors"
	"flag"
	"log"
	"log/slog"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"

	"example.com/miniosb/ingress"
	"example.com/miniosb/kube/client"
	"example.com/miniosb/kube/informer"
)

func main() {
	addr := flag.String("addr", ":28888", "监听地址")
	mode := flag.String("mode", "header", "路由模式：header（头 / Host）或 uri（路径前两段）")
	apiserver := flag.String("apiserver", "http://127.0.0.1:8001", "控制面 API server 地址")
	trustXFF := flag.Bool("trust-forwarded-for", false, "保留客户端带来的 X-Forwarded-For（只有前面有可信的 L7 网关时才打开）")
	flag.Parse()

	m := ingress.Mode(*mode)
	if m != ingress.ModeHeader && m != ingress.ModeURI {
		log.Fatalf("未知的 -mode %q", *mode)
	}

	ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
	defer stop()

	inf := informer.New(client.New(*apiserver, nil).Resource("batchsandboxes"), informer.Options{})
	prov, err := ingress.NewBatchSandboxProvider(inf)
	if err != nil {
		log.Fatal(err)
	}
	go inf.Run(ctx)
	// 缓存没同步完就开始接流量，所有请求都会是 404。宁可晚一点监听。
	if !inf.WaitForSync(ctx) {
		log.Fatal("没等到 informer 同步就被终止了")
	}

	px := ingress.New(ingress.Options{
		Mode: m, Provider: prov, TrustForwardedFor: *trustXFF,
		Logger: slog.New(slog.NewTextHandler(os.Stderr, nil)),
	})
	srv := &http.Server{
		Addr:              *addr,
		Handler:           px,
		ReadHeaderTimeout: 10 * time.Second, // 慢速请求头攻击；不设读写总超时——流式响应和升级连接会很长
	}
	go func() {
		<-ctx.Done()
		sctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
		defer cancel()
		_ = srv.Shutdown(sctx) // 注意：已升级（WebSocket）的连接不归 Shutdown 管，进程退出时它们才会断
	}()

	log.Printf("ingress 监听 %s（模式 %s，控制面 %s）", *addr, m, *apiserver)
	if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
		log.Fatal(err)
	}
}
```

运行：

```bash
go build -o /tmp/ingress-bin ./cmd/ingress && /tmp/ingress-bin -h 2>&1 | head -20; /tmp/ingress-bin -mode=bogus 2>&1 | head -3
```

你应该看到（节选，时间/数字会略有出入）：

```
Usage of /tmp/ingress-bin:
  -addr string
    	监听地址 (default ":28888")
  -apiserver string
    	控制面 API server 地址 (default "http://127.0.0.1:8001")
  -mode string
    	路由模式：header（头 / Host）或 uri（路径前两段） (default "header")
  -trust-forwarded-for
    	保留客户端带来的 X-Forwarded-For（只有前面有可信的 L7 网关时才打开）
2026/10/24 02:18:54 未知的 -mode "bogus"
```

## 第 7 步：变异验证

53 个变异，每个都拿掉一条保护，要求测试变红（必须是真正的 `--- FAIL`，编译失败不算）：

- **路由解析**：端口允许前导零 / 没有上界 / 允许非数字 / **不限长度（回绕）**；ID 允许大写 / 首尾连字符；取第一个而不是最后一个连字符；Host 里的 `:端口` 不剥；URI 路由丢 `RawPath` / 标准转义也记 `RawPath`；不认旧头 / 不回落 Host；header 模式不保留路径或 `RawPath`；**uri 模式也看路由头**；未知模式；
- **查询**：不看就绪数 / 删除中仍可访问 / 不限命名空间 / 同名取第一个 / 令牌不去空白 / 空地址当成功；
- **代理**：四个控制头各自泄漏 / `Host` 不改写 / 丢 `RawPath` / 不剥前缀 / 不写 `X-Forwarded-*` / 总是（或从不）信任客户端的链 / 不带 PowerBy / **错误体泄漏地址** / 客户端中断记成上游错误 / 缺 `Retry-After` / 四种状态码映射错 / **吞掉 `ErrAbortHandler`** / panic 不回 502 或不计数 / 探活放行任意方法 / **探活抢在路由之前** / 探活也算请求 / 计数器 / 传输层四项策略。

写这一课的变异时有一处值得记下：我原先想用"请求成功"来测 `Proxy: nil`——设了 `HTTP_PROXY` 却仍然成功就说明忽略了。但 Go 对 loopback 地址**自动绕过**代理，所以这个测试根本测不出变异（`Proxy: http.ProxyFromEnvironment` 照样通过）。改成直接断言传输层的配置。**当行为在测试环境里被另一个机制遮住的时候，要断言配置本身。**

**新建 `demo/mutate-ingress.sh`**

```bash
#!/usr/bin/env bash
# 变异测试（O.22）：逐个拆掉 ingress 里的保护，确认对应的测试会变红。
set -u
src=$(cd "$(dirname "$0")/.." && pwd)
rc=0

try() { # try <描述> <文件> <sed 表达式> <要运行的测试正则>
  local desc=$1 file=$2 expr=$3 pat=$4 tmp
  tmp=$(mktemp -d)
  mkdir -p "$tmp/m" && cp -r "$src/go.mod" "$src/kube" "$src/internal" "$src/ingress" "$tmp/m/"
  sed -i "$expr" "$tmp/m/ingress/$file"
  if diff -q "$src/ingress/$file" "$tmp/m/ingress/$file" >/dev/null; then
    echo "✗ 变异没有生效（sed 没匹配到）: $desc"; rc=1; rm -rf "$tmp"; return
  fi
  if (cd "$tmp/m" && go test -count=1 -run "$pat" ./ingress/ >"$tmp/out" 2>&1); then
    echo "✗ 变异存活（测试没有发现）: $desc"; rc=1
  elif grep -q "\[build failed\]" "$tmp/out"; then
    echo "✗ 变异根本没编译过，这不算被抓住: $desc"; rc=1; head -3 "$tmp/out" | sed 's/^/    /'
  else
    echo "✓ 变异被抓住: $desc"
    grep -m1 -E -- "--- FAIL|panic" "$tmp/out" | sed 's/^/    /'
  fi
  rm -rf "$tmp"
}

# ---- 路由解析 ----
PP='TestParsePort|TestParseHostRoute|TestParseURIRoute'
try "端口允许前导零" route.go "s/ || (len(s) > 1 \&\& s\[0\] == '0')//" "$PP"
try "端口没有上界" route.go 's/if n < 1 || n > 65535 {/if n < 1 {/' "$PP"
try "端口允许非数字" route.go "s/if c < '0' || c > '9' {/if false {/" "$PP"
try "端口不限长度（会回绕成合法端口）" route.go 's/ || len(s) > 5 {/ {/' "$PP"
try "沙箱 ID 允许大写" route.go "s/alnum := (c >= 'a' \&\& c <= 'z') || (c >= '0' \&\& c <= '9')/alnum := (c >= 'a' \&\& c <= 'z') || (c >= '0' \&\& c <= '9') || (c >= 'A' \&\& c <= 'Z')/" "$PP"
try "沙箱 ID 允许以连字符开头" route.go "s/c != '-' || i == 0 || i == len(id)-1/c != '-' || i == len(id)-1/" "$PP"
try "沙箱 ID 允许以连字符结尾" route.go "s/c != '-' || i == 0 || i == len(id)-1/c != '-' || i == 0/" "$PP"
try "Host 里取第一个连字符之前当 ID" route.go "s/strings.LastIndexByte(label, '-')/strings.IndexByte(label, '-')/" "$PP"
try "Host 里的 :端口 不剥掉" route.go '/Cut(label, ":")/d' "$PP"
try "URI 路由丢掉 RawPath" route.go 's/RawPath: nonCanonical(path, rawPath)}, nil/RawPath: ""}, nil/' "$PP"
try "标准转义也记 RawPath" route.go 's/if escaped == "" || escaped == (\&url.URL{Path: path}).EscapedPath() {/if escaped == "" {/' "$PP"
try "不认旧的路由头" route.go 's/target = r.Header.Get(HeaderIngressToDeprecated)/target = ""/' 'TestHeaderModeRouteSources'
try "不回落到 Host" route.go 's/^\t\t\ttarget = r.Host$/\t\t\ttarget = ""/' 'TestHeaderModeRouteSources'
try "header 模式不保留路径" route.go 's|rt.Path, rt.RawPath = r.URL.Path, nonCanonical(r.URL.Path, r.URL.EscapedPath())|rt.Path, rt.RawPath = "/", ""|' 'TestHeaderMode'
try "header 模式丢掉 RawPath" route.go 's|rt.Path, rt.RawPath = r.URL.Path, nonCanonical(r.URL.Path, r.URL.EscapedPath())|rt.Path, rt.RawPath = r.URL.Path, ""|' 'TestHeaderModeKeepsEscapedPaths'
try "URI 模式也看路由头" route.go 's|return ParseURIRoute(r.URL.EscapedPath())|if t := r.Header.Get(HeaderIngressTo); t != "" { return ParseHostRoute(t) }; return ParseURIRoute(r.URL.EscapedPath())|' 'TestURIModeIgnoresHeadersAndHost'
try "未知模式当 header 模式" route.go 's/case ModeHeader:/case ModeHeader, Mode("bogus"):/' 'TestUnknownModeIsRejected'

# ---- 沙箱查询 ----
PV='TestResolve|TestUnknownSandbox|TestASandboxThatIsNotReady|TestReadyButWithout|TestTheFirstNonEmpty|TestASandboxBeingDeleted|TestSameName|TestTheAccessToken|TestChangesInTheCluster|TestTheProviderAnswers'
try "查询不看就绪数" provider.go 's/if b.Status.Ready < 1 {/if false {/' "$PV"
try "正在删除的沙箱仍可访问" provider.go 's/if o.Metadata.DeletionTimestamp != nil {/if false {/' "$PV"
try "查询不限命名空间" provider.go 's/if t.Namespace != "" {/if false {/' "$PV"
try "同名沙箱取第一个" provider.go 's/switch len(cands) {/switch min(len(cands), 1) {/' "$PV"
try "令牌不去空白" provider.go 's/strings.TrimSpace(o.Metadata.Annotations\[AnnotationAccessToken\])/strings.ToLower(o.Metadata.Annotations[AnnotationAccessToken])/' "$PV"
try "第一个地址是空串就放弃" provider.go 's/^\t\tif e != "" {$/\t\tif true {/' "$PV"

# ---- 代理 ----
PX='TestProxiesRequests|TestURIModeStrips|TestHeaderModeRoutes|TestRoutingHeaders|TestTheUpstreamSees|TestForwarded'
try "路由头 OpenSandbox-Ingress-To 泄漏给沙箱" proxy.go 's/\[\]string{HeaderIngressTo, HeaderIngressToDeprecated, HeaderAccessRenew, HeaderSkipActivity}/[]string{HeaderIngressToDeprecated, HeaderAccessRenew, HeaderSkipActivity}/' 'TestRoutingHeaders'
try "旧路由头泄漏给沙箱" proxy.go 's/\[\]string{HeaderIngressTo, HeaderIngressToDeprecated, HeaderAccessRenew, HeaderSkipActivity}/[]string{HeaderIngressTo, HeaderAccessRenew, HeaderSkipActivity}/' 'TestRoutingHeaders'
try "Access-Renew 泄漏给沙箱" proxy.go 's/\[\]string{HeaderIngressTo, HeaderIngressToDeprecated, HeaderAccessRenew, HeaderSkipActivity}/[]string{HeaderIngressTo, HeaderIngressToDeprecated, HeaderSkipActivity}/' 'TestRoutingHeaders'
try "Skip-Activity 泄漏给沙箱" proxy.go 's/\[\]string{HeaderIngressTo, HeaderIngressToDeprecated, HeaderAccessRenew, HeaderSkipActivity}/[]string{HeaderIngressTo, HeaderIngressToDeprecated, HeaderAccessRenew}/' 'TestRoutingHeaders'
try "Host 头不改写成上游地址" proxy.go 's/pr.Out.Host = upstream.Host/pr.Out.Host = pr.In.Host/' "$PX"
try "转发时丢掉 RawPath" proxy.go 's/pr.Out.URL.RawPath = route.RawPath/pr.Out.URL.RawPath = ""/' "$PX"
try "转发时不剥路由前缀" proxy.go 's/pr.Out.URL.Path = route.Path/pr.Out.URL.Path = pr.In.URL.Path/' "$PX"
try "不写 X-Forwarded-*" proxy.go 's/^\t\t\tpr.SetXForwarded()$/\t\t\t_ = pr/' "$PX"
try "总是信任客户端的 X-Forwarded-For" proxy.go 's/if p.opt.TrustForwardedFor {/if true {/' "$PX"
try "开了信任也不保留 X-Forwarded-For" proxy.go 's/if p.opt.TrustForwardedFor {/if false {/' "$PX"
try "响应不带 PowerBy 头" proxy.go 's/resp.Header.Set(HeaderPoweredBy, "OpenSandbox-ingress")/_ = resp/' 'TestProxiesRequests'
try "上游错误体泄漏内部地址" proxy.go 's/"OpenSandbox Ingress: sandbox upstream unavailable"/"OpenSandbox Ingress: "+err.Error()/' 'TestADeadUpstream'
try "客户端中断记成上游错误" proxy.go 's/if req.Context().Err() != nil { \/\//if false { \/\//' 'TestAClientThatLeaves'
try "503 不带 Retry-After" proxy.go 's/w.Header().Set("Retry-After", "1")/_ = w/' 'TestEveryFailure'
try "不存在的沙箱回 502" proxy.go 's/status = http.StatusNotFound/status = http.StatusBadGateway/' 'TestEveryFailure'
try "没就绪的沙箱回 502" proxy.go 's/status = http.StatusServiceUnavailable$/status = http.StatusBadGateway/' 'TestEveryFailure'
try "不支持的目标回 502" proxy.go 's/status = http.StatusNotImplemented/status = http.StatusBadGateway/' 'TestEveryFailure'
try "路由错误回 500" proxy.go 's/"OpenSandbox Ingress: "+err.Error(), http.StatusBadRequest)/"OpenSandbox Ingress: "+err.Error(), http.StatusInternalServerError)/' 'TestEveryFailure'
try "吞掉 ErrAbortHandler（响应被截断却像正常结束）" proxy.go 's/^\t\t\tpanic(http.ErrAbortHandler)$/\t\t\treturn/' 'TestAnEventStreamCutOff|TestAnAbortedUpstream'
try "其它 panic 不回 502" proxy.go 's/http.Error(sw, "OpenSandbox Ingress: internal error", http.StatusBadGateway)/_ = sw/' 'TestAProviderPanic'
try "panic 不计数" proxy.go 's/p.n.panics.Add(1)/_ = p/' 'TestAProviderPanic'
try "探活放行任何方法" proxy.go 's/(r.Method == http.MethodGet || r.Method == http.MethodHead)/true/' 'TestHealthz'
try "探活抢在路由之前（截走沙箱自己的 /healthz）" proxy.go '/route, err := RouteOf/{n;s/if err != nil {/if err != nil || r.URL.Path == "\/healthz" {/}' 'TestHealthz'
try "探活也算请求" proxy.go 's|^\t\tif r.URL.Path == "/healthz" |\t\tp.n.requests.Add(1)\n&|' 'TestHealthz'
try "不计上游错误" proxy.go 's/p.n.upstreamErrors.Add(1)/_ = p/' 'TestADeadUpstream'
try "不计已转发" proxy.go 's/p.n.proxied.Add(1)/_ = p/' 'TestADeadUpstream'
try "Transport 走环境变量代理" proxy.go 's/Proxy:                 nil,/Proxy:                 http.ProxyFromEnvironment,/' 'TestTheTransportPolicy'
try "Transport 擅自压缩" proxy.go 's/DisableCompression:    true,/DisableCompression:    false,/' 'TestTheProxyDoesNotAddCompression|TestTheTransportPolicy'
try "Transport 限制响应头等待时间" proxy.go 's/ExpectContinueTimeout: time.Second,/ExpectContinueTimeout: time.Second, ResponseHeaderTimeout: time.Second,/' 'TestTheTransportPolicy'
try "每个 IP 留大量空闲连接" proxy.go 's/MaxIdleConnsPerHost:   8,/MaxIdleConnsPerHost:   100,/' 'TestTheTransportPolicy'

exit $rc
```

运行：

```bash
bash demo/mutate-ingress.sh 2>&1 | grep -v '^    '
```

你应该看到（节选，时间/数字会略有出入）：

```
✓ 变异被抓住: 端口允许前导零
✓ 变异被抓住: 端口没有上界
✓ 变异被抓住: 端口允许非数字
✓ 变异被抓住: 端口不限长度（会回绕成合法端口）
✓ 变异被抓住: 沙箱 ID 允许大写
✓ 变异被抓住: 沙箱 ID 允许以连字符开头
✓ 变异被抓住: 沙箱 ID 允许以连字符结尾
✓ 变异被抓住: Host 里取第一个连字符之前当 ID
✓ 变异被抓住: Host 里的 :端口 不剥掉
✓ 变异被抓住: URI 路由丢掉 RawPath
✓ 变异被抓住: 标准转义也记 RawPath
✓ 变异被抓住: 不认旧的路由头
✓ 变异被抓住: 不回落到 Host
✓ 变异被抓住: header 模式不保留路径
✓ 变异被抓住: header 模式丢掉 RawPath
✓ 变异被抓住: URI 模式也看路由头
✓ 变异被抓住: 未知模式当 header 模式
✓ 变异被抓住: 查询不看就绪数
✓ 变异被抓住: 正在删除的沙箱仍可访问
✓ 变异被抓住: 查询不限命名空间
✓ 变异被抓住: 同名沙箱取第一个
✓ 变异被抓住: 令牌不去空白
✓ 变异被抓住: 第一个地址是空串就放弃
✓ 变异被抓住: 路由头 OpenSandbox-Ingress-To 泄漏给沙箱
✓ 变异被抓住: 旧路由头泄漏给沙箱
✓ 变异被抓住: Access-Renew 泄漏给沙箱
✓ 变异被抓住: Skip-Activity 泄漏给沙箱
✓ 变异被抓住: Host 头不改写成上游地址
✓ 变异被抓住: 转发时丢掉 RawPath
✓ 变异被抓住: 转发时不剥路由前缀
✓ 变异被抓住: 不写 X-Forwarded-*
✓ 变异被抓住: 总是信任客户端的 X-Forwarded-For
✓ 变异被抓住: 开了信任也不保留 X-Forwarded-For
✓ 变异被抓住: 响应不带 PowerBy 头
✓ 变异被抓住: 上游错误体泄漏内部地址
✓ 变异被抓住: 客户端中断记成上游错误
✓ 变异被抓住: 503 不带 Retry-After
✓ 变异被抓住: 不存在的沙箱回 502
✓ 变异被抓住: 没就绪的沙箱回 502
✓ 变异被抓住: 不支持的目标回 502
✓ 变异被抓住: 路由错误回 500
✓ 变异被抓住: 吞掉 ErrAbortHandler（响应被截断却像正常结束）
✓ 变异被抓住: 其它 panic 不回 502
✓ 变异被抓住: panic 不计数
✓ 变异被抓住: 探活放行任何方法
✓ 变异被抓住: 探活抢在路由之前（截走沙箱自己的 /healthz）
✓ 变异被抓住: 探活也算请求
✓ 变异被抓住: 不计上游错误
✓ 变异被抓住: 不计已转发
✓ 变异被抓住: Transport 走环境变量代理
✓ 变异被抓住: Transport 擅自压缩
✓ 变异被抓住: Transport 限制响应头等待时间
✓ 变异被抓住: 每个 IP 留大量空闲连接
```

运行：

```bash
go test -race -count=1 ./ingress/ ./kube/...
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/ingress	3.225s
?   	example.com/miniosb/kube/api	[no test files]
ok  	example.com/miniosb/kube/apiserver	1.299s
ok  	example.com/miniosb/kube/batchsandbox	16.090s
ok  	example.com/miniosb/kube/client	1.056s
ok  	example.com/miniosb/kube/controller	4.860s
ok  	example.com/miniosb/kube/core	1.049s
ok  	example.com/miniosb/kube/informer	2.157s
ok  	example.com/miniosb/kube/kubelet	20.078s
ok  	example.com/miniosb/kube/nodelifecycle	3.695s
ok  	example.com/miniosb/kube/scheduler	3.265s
ok  	example.com/miniosb/kube/workqueue	1.178s
```

## 这一课留下的缺口

1. **没有访问控制。** `Endpoint.SecureAccessToken` 已经查出来了，但代理还不检查它——任何知道 `<id>-<port>` 的人都能访问任何沙箱。这是下一课的第一件事：令牌头、签名路由（HMAC 签名 + 过期时间）、常量时间比较。
2. **WebSocket 只是透明隧道。** 上游是消息级代理：能限制单条消息大小、能观察每条消息（活跃度）。字节级的隧道看不到消息边界。
3. **没有活跃度和续期。** 上游每个被路由的请求都会记录"这个沙箱刚被访问过"，并发布"续期意图"（访问即续期，OSEP-0009）。这是沙箱 `expireTime` 与实际使用挂钩的唯一办法。
4. **永远打第一个 endpoint。** `replicas > 1` 的批次里所有流量都到同一个 Pod。上游同样如此（它的模型是"一个 BatchSandbox 一个沙箱"，`replicas` 用于池化预热）。
5. **没有重试。** 拨号失败直接 502。幂等请求（GET）可以在地址刷新后重试一次，但不重放有请求体的请求。
6. **没有指标。** 只有进程内的计数器。上游导出 Prometheus 指标（路由耗时、状态码分布、连通性）。
7. **没有 TLS、HTTP/2、限流、请求大小限制。** 一般由前面的 L7 网关负责；ingress 本身假设自己在可信网络里。
8. **拨号超时没有单元测试。** 测试环境里对不可路由地址是立刻失败而不是超时，没有办法在不引入网络命名空间的情况下造一个"黑洞"。`TestADeadHostFailsFastInsteadOfHangingTheClient` 只证明这类情况回 502 而不是挂住——不证明那个 5 秒。
9. **升级连接不跟着 `Shutdown` 走。** 优雅退出时 WebSocket 连接要等进程结束才断，没有"通知客户端重连"的步骤。
10. **迷你集群的端口映射。** 路由里的端口是宿主机端口，真实集群里是容器端口——和真实行为不同，但代码路径相同。

下一课（O.23）：访问令牌与签名路由，WebSocket 的消息级代理，活跃度与续期意图。

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 路由头原样转发给沙箱里的应用 | 应用能看到并伪造路由信息；转发前剥掉所有内部头 |
| 路径规范化把 `%2F` 解码成 `/` | 改变了应用看到的路径语义；保留原始转义（RawPath） |
| 上游错误把 Pod IP 写进错误页 | 泄漏集群内部拓扑；统一返回 502 和固定文案 |
| 缓冲 SSE 响应 | 事件流被攒到结束才发出，实时性全无；流式响应要立即 Flush |
| 响应头已发出后还往数据流写错误 | 污染正文；已写出响应头后只能中止连接 |
| 让环境里的 `HTTP_PROXY` 影响上游连接 | 沙箱流量绕过去；Transport 显式不用代理 |

## 思考题

1. （原理）URI 模式和 Host/头模式各适合什么场景？
2. （变形）客户端自己断开了，要不要记成沙箱的错误？
3. （场景）用户说长连接 SSE 收不到实时事件，你怎么查？

## 艾宾浩斯复习区

**次日**：不看代码，说出数据面代理必须处理的六个“线上事故”。
**第 4 天**：手写 URI 路由解析：从 `/<id>/<port>/<rest>` 得到 (id, port, path, rawPath)。

- 答案要点（先自己做，再看答案）
    1. URI 模式不需要通配符 DNS，适合本机/简易部署；Host 模式需要泛域名，但路径不被占用，浏览器同源策略下更接近原生访问。
    2. 不要。客户端取消是调用方行为，不是沙箱故障；否则错误率指标被污染，告警误报。
    3. 先看是否有中间层缓冲（nginx/代理的 buffering）、ingress 是否 Flush、上游是否带了 `Content-Length` 或压缩导致缓冲。

> ⚠️
>
> **需核对**：上游 `components/ingress` 的功能远多于本课（Redis 活跃度、暂停唤醒等），本课只复刻骨架。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.21 Pool 控制器：预热池与原子分配](O.21-Pool-%E6%8E%A7%E5%88%B6%E5%99%A8%EF%BC%9A%E9%A2%84%E7%83%AD%E6%B1%A0%E4%B8%8E%E5%8E%9F%E5%AD%90%E5%88%86%E9%85%8D.md)　｜　下一篇：[O.23 Ingress：访问令牌与签名路由](O.23-Ingress%EF%BC%9A%E8%AE%BF%E9%97%AE%E4%BB%A4%E7%89%8C%E4%B8%8E%E7%AD%BE%E5%90%8D%E8%B7%AF%E7%94%B1.md)
