# O.23 Ingress：访问令牌与签名路由

> 必修 ｜ 建议 150 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 150 分钟｜前置：O.22｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

给 Ingress 加上**访问控制**：服务端创建沙箱时生成的**访问令牌**（令牌头，SDK/服务端用）与**签名路由**（签进 URL、带过期时间，浏览器点链接/嵌 iframe 用）。重点不是怎么算签名，而是**两种凭据之间的边界**：带了令牌头就只看令牌头不回退签名；令牌头转发前必须删掉；路由里的签名段与应用自己的路径有歧义，两种读法都留着，查到沙箱后再选；没配验签密钥却收到签名请求是 503 不是 401；失败响应体固定文案；换令牌后旧令牌下一个请求就失效。

## 为什么要有这一课（和你的工作的联系）

“多种凭据并存”是所有平台权限系统的常态，而每一条边界都是一个真实的绕过路径。学会把这些边界写成测试和变异，你审查任何认证中间件时都知道该问什么。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `23-o23`。
上一课的 ingress 是**敞开的**：只要知道 `<沙箱 ID>-<端口>`，谁都能访问任何沙箱。沙箱里跑着用户的代码、文件、可能还有凭据——这显然不行。

上游 OpenSandbox 的做法是：创建沙箱时服务端生成一个**访问令牌**，写进 BatchSandbox 的注解里（我们的 Provider 在 O.22 已经把它读出来放进 `Endpoint.SecureAccessToken` 了，只是代理还没看它）。ingress 对每个请求回答一个问题：**这个请求有没有资格访问这个沙箱？** 有两种凭据：

|  | 令牌头 | 签名路由 |
| --- | --- | --- |
| 形式 | `OpenSandbox-Secure-Access: <token>` | 签进 URL：`<id>-<port>-<过期>-<签名>.域名` 或 `/<id>/<port>/<过期>/<签名>/路径` |
| 有效期 | 和沙箱一样长 | 到链接里写的时间为止 |
| 谁用 | SDK、服务端——能设置请求头 | 浏览器——点链接、嵌 iframe，设置不了头 |
| 泄漏的代价 | 整个沙箱的长期凭据 | 一个（沙箱, 端口）、一段时间 |

这一课的重点不是"怎么算签名"（几十行），而是**两种凭据之间的边界**——每一条边界都是一个真实的绕过路径：

1. 请求带了令牌头，对错都**只看令牌头**，不回退去看签名——否则"错误的令牌 + 一条偷来的旧链接"能让两种校验互相兜底；
2. 令牌头是沙箱的长期凭据，**转发前必须删掉**，应用拿到它就能写进日志、回显给用户；
3. 路由里的签名段和应用自己的路径**有歧义**：`/box/80/1/00000000a/x` 可能是"签名路由 + 路径 `/x`"，也可能是"普通路由 + 路径 `/1/00000000a/x`"。解析阶段不知道这个沙箱要不要访问控制，所以两种读法都留着，查到沙箱之后再选；
4. ingress 没配验签密钥，却收到带签名的请求：这是**我们**的问题（503），不是客户端的错（401）；
5. 失败的响应体是固定的几句话——不说"令牌差了几位"、"密钥 id 不存在"；
6. 沙箱换了令牌，旧令牌**下一个请求**就失效。

顺序：签名与判断（`secure.go`，纯函数，先单测）→ 路由里的签名形式 → 代理里的接线 → 代理层测试 → 端到端 → 命令入口 → 变异验证。

## 第 1 步：签名与判断

**签名**是 `sha256( len(secret) ‖ secret ‖ len(canonical) ‖ canonical )` 的前 4 字节（8 位十六进制），后面再接 1 位**密钥 id**，一共 9 个字符。`canonical` 是 `v1\nshort\n<id>\n<port>\n<过期>\n`。

几个设计点：

- **为什么两个长度前缀。** 没有它们，`(secret="ab", msg="c…")` 和 `(secret="a", msg="bc…")` 的哈希输入是同一串字节。长度前缀把边界变成哈希输入的一部分。
- **为什么只有 32 位。** 它不是用来抵抗离线暴力破解的——攻击者每猜一次都要打一次 ingress，而链接有效期很短，每次请求都在线校验。想要更强就加长签名；这里跟上游保持一致，让 URL 够短能放进 DNS 标签。
- **密钥 id 是 1 个字符。** 它放在签名最后一位，让校验方知道用哪把密钥——**轮换**时新签的链接用新密钥，旧密钥签出去还没过期的链接继续有效；从配置里删掉旧密钥，它签的所有链接立刻失效。
- **过期时间是 Unix 秒的 36 进制**，小写、无前导零。这一段是被签名的，写法不唯一就多出一类"换个写法绕过缓存和日志"的空间。13 位 36 进制可能超过 2⁶⁴，`ParseUint` 会报错。
- **过期检查在验签之前。** 过期的链接不值得花一次哈希。边界是"到 `expires` 为止"——`expires` 那一秒本身仍有效。
- **比较用常量时间。** 先各自过一遍 sha256 再比：长度不同时也不会因为"提前返回"泄漏长度。（诚实地说：常量时间这一点**测试抓不住**——没有可靠的办法在单测里断言一个时间特性。我们靠 `subtle.ConstantTimeCompare` 这个调用本身，和代码评审。）

**判断**（`Access.Check`）只有四个分支，顺序就是语义：沙箱没有令牌 → 放行；带了令牌头 → 只比令牌；路由里有签名 → 验签；都没有 → 401。

`Verifier.Now` 是可注入的时钟——测试里不睡觉，直接把时钟拨到过期的那一秒前后。

**新建 `ingress/secure.go`**

```go
package ingress

import (
	"crypto/sha256"
	"crypto/subtle"
	"encoding/base64"
	"encoding/binary"
	"errors"
	"fmt"
	"net/http"
	"strconv"
	"strings"
	"time"
)

// 访问控制只有两种凭据，互斥，不会"这个不行就试试那个"：
//
//  1. 令牌头：OpenSandbox-Secure-Access: <token>。令牌就是沙箱注解里存的那串，长期有效。
//     给 SDK 和服务端用——它们能设置请求头。
//  2. 签名路由：把"沙箱 + 端口 + 过期时间"签进 URL 里。短期有效，不带任何长期秘密。
//     给浏览器用——点一个链接、嵌一个 iframe，没法设置请求头。
//
// 只要请求带了令牌头，就只看令牌头：对错都不会回退去看签名。
// 否则攻击者可以带着错误令牌 + 偷来的旧签名链接，让两种校验互相给对方兜底。

// HeaderSecureAccess 是令牌头。它是写给 ingress 的凭据，转发前一律删掉。
var HeaderSecureAccess = http.CanonicalHeaderKey("OpenSandbox-Secure-Access")

var (
	ErrUnauthorized      = errors.New("unauthorized")                    // 401：签名、令牌对不上
	ErrAccessExpired     = errors.New("access expired")                  // 401：签名过期
	ErrSignatureRequired = errors.New("credentials required")            // 401：沙箱要求访问控制，请求什么都没带
	ErrVerifierMissing   = errors.New("signature verification disabled") // 503：路由带了签名，但 ingress 没配密钥
)

// StatusFor 把访问控制的错误映射成 HTTP 状态码。
func StatusFor(err error) int {
	switch {
	case err == nil:
		return http.StatusOK
	case errors.Is(err, ErrVerifierMissing):
		return http.StatusServiceUnavailable
	case errors.Is(err, ErrUnauthorized), errors.Is(err, ErrAccessExpired), errors.Is(err, ErrSignatureRequired):
		return http.StatusUnauthorized
	default:
		return http.StatusBadRequest
	}
}

// Verifier 持有签名密钥：一个字符的 key id → 密钥。多把密钥是为了轮换——
// 新签的路由用新密钥，旧密钥签出去的、还没过期的链接在轮换期间继续有效。
type Verifier struct {
	Keys map[string][]byte
	Now  func() time.Time // 测试注入；nil 用 time.Now
}

func (v *Verifier) Enabled() bool { return v != nil && len(v.Keys) > 0 }

func (v *Verifier) now() time.Time {
	if v.Now != nil {
		return v.Now()
	}
	return time.Now()
}

// ParseKeys 解析 "a=BASE64,b=BASE64"。key id 恰好一个字符 [0-9a-z]——它要放进签名的最后一位。
func ParseKeys(s string) (map[string][]byte, error) {
	if strings.TrimSpace(s) == "" {
		return nil, errors.New("empty keys string")
	}
	out := map[string][]byte{}
	for _, seg := range strings.Split(s, ",") {
		seg = strings.TrimSpace(seg)
		if seg == "" {
			continue
		}
		id, val, ok := strings.Cut(seg, "=")
		id, val = strings.TrimSpace(id), strings.TrimSpace(val)
		if !ok || id == "" || val == "" {
			return nil, fmt.Errorf("invalid keys segment %q (want key_id=base64)", seg)
		}
		if len(id) != 1 || !isB36(id[0]) {
			return nil, fmt.Errorf("key_id must be exactly one character of [0-9a-z], got %q", id)
		}
		raw, err := base64.StdEncoding.DecodeString(val)
		if err != nil {
			return nil, fmt.Errorf("decode secret for key %q: %w", id, err)
		}
		if _, dup := out[id]; dup {
			return nil, fmt.Errorf("duplicate key_id %q", id)
		}
		out[id] = raw
	}
	if len(out) == 0 {
		return nil, errors.New("no keys parsed")
	}
	return out, nil
}

func isB36(c byte) bool { return (c >= '0' && c <= '9') || (c >= 'a' && c <= 'z') }

// ParseExpires 解析过期时间段：Unix 秒的 36 进制，小写、无前导零（"0" 例外）。
// 同一个时间只有一种写法——这一段是被签名的，写法不唯一就多出一类"换个写法绕过缓存/日志"的空间。
func ParseExpires(s string) (uint64, error) {
	if s == "" || len(s) > 13 {
		return 0, errors.New("expires must be 1–13 characters")
	}
	for i := range len(s) {
		if !isB36(s[i]) {
			return 0, errors.New("expires must be lowercase [0-9a-z]")
		}
	}
	if len(s) > 1 && s[0] == '0' {
		return 0, errors.New("expires must not have leading zeros")
	}
	return strconv.ParseUint(s, 36, 64) // 13 位 36 进制可能超过 2⁶⁴，这里会报错
}

// ValidSignature：9 个字符 = 8 位小写十六进制 + 1 位 key id。
func ValidSignature(sig string) bool {
	if len(sig) != 9 {
		return false
	}
	for i := range 8 {
		c := sig[i]
		if !((c >= '0' && c <= '9') || (c >= 'a' && c <= 'f')) {
			return false
		}
	}
	return isB36(sig[8])
}

// canonical 是被签名的字节串。固定前缀 "v1\nshort\n" 把这种签名和以后可能出现的别的格式隔开。
func canonical(id string, port int, expires string) []byte {
	return fmt.Appendf(nil, "v1\nshort\n%s\n%d\n%s\n", id, port, expires)
}

// mac：sha256( len(secret) ‖ secret ‖ len(canonical) ‖ canonical ) 的前 4 字节（8 位十六进制）。
// 为什么不是 HMAC：这里要的只是"知道密钥的人才能算出来"，而长度前缀已经堵死了
// "把 secret 和消息的边界挪一挪得到同一个哈希输入"的歧义。8 位十六进制只有 32 bit——
// 它不是用来抵抗离线暴力破解的，而是配合过期时间（短）和每次请求都要在线校验来用的。
func mac(secret, canon []byte) string {
	in := binary.BigEndian.AppendUint32(nil, uint32(len(secret)))
	in = append(in, secret...)
	in = binary.BigEndian.AppendUint32(in, uint32(len(canon)))
	in = append(in, canon...)
	sum := sha256.Sum256(in)
	const hex = "0123456789abcdef"
	var out [8]byte
	for i := range 4 {
		out[i*2], out[i*2+1] = hex[sum[i]>>4], hex[sum[i]&0xf]
	}
	return string(out[:])
}

// Sign 给 (沙箱, 端口) 签一个到 expires 为止有效的路由，返回 (过期段, 签名段)。
func (v *Verifier) Sign(keyID, id string, port int, expires time.Time) (string, string, error) {
	secret, ok := v.Keys[keyID]
	if !ok {
		return "", "", fmt.Errorf("unknown key id %q", keyID)
	}
	if expires.Unix() < 0 {
		return "", "", errors.New("expires before 1970")
	}
	exp := strconv.FormatUint(uint64(expires.Unix()), 36)
	return exp, mac(secret, canonical(id, port, exp)) + keyID, nil
}

// SignedHost 返回 header 模式下的主机标签：<id>-<port>-<expires>-<sig>。
func (v *Verifier) SignedHost(keyID, id string, port int, expires time.Time) (string, error) {
	exp, sig, err := v.Sign(keyID, id, port, expires)
	if err != nil {
		return "", err
	}
	return fmt.Sprintf("%s-%d-%s-%s", id, port, exp, sig), nil
}

// SignedPath 返回 uri 模式下的路径前缀：/<id>/<port>/<expires>/<sig>。
func (v *Verifier) SignedPath(keyID, id string, port int, expires time.Time) (string, error) {
	exp, sig, err := v.Sign(keyID, id, port, expires)
	if err != nil {
		return "", err
	}
	return fmt.Sprintf("/%s/%d/%s/%s", id, port, exp, sig), nil
}

// Verify 校验一条签名路由。顺序是：格式 → 过期 → 密钥 → 签名。
// 过期放在算签名之前：过期的链接不值得花一次哈希，也不该告诉攻击者"签名其实是对的"。
func (v *Verifier) Verify(id string, port int, expires, sig string) error {
	if !v.Enabled() {
		return ErrVerifierMissing
	}
	if !ValidSignature(sig) {
		return fmt.Errorf("%w: malformed signature", ErrUnauthorized)
	}
	exp, err := ParseExpires(expires)
	if err != nil {
		return fmt.Errorf("%w: %v", ErrUnauthorized, err)
	}
	if now := v.now().Unix(); now < 0 || uint64(now) > exp {
		return ErrAccessExpired
	}
	secret, ok := v.Keys[sig[8:]]
	if !ok {
		return fmt.Errorf("%w: unknown key id", ErrUnauthorized)
	}
	if !sameString(sig[:8], mac(secret, canonical(id, port, expires))) {
		return fmt.Errorf("%w: signature mismatch", ErrUnauthorized)
	}
	return nil
}

// sameString 常量时间比较。先各自过一遍 sha256 再比：长度不同也不会因为"提前返回"泄漏长度。
func sameString(a, b string) bool {
	ha, hb := sha256.Sum256([]byte(a)), sha256.Sum256([]byte(b))
	return subtle.ConstantTimeCompare(ha[:], hb[:]) == 1
}

// Access 是一次访问控制判断的全部输入。
type Access struct {
	Token      string // 沙箱要求的令牌；空 = 这个沙箱不要求访问控制
	HeaderSeen bool   // 请求带没带令牌头（带了但值为空也算带了）
	Header     string // 令牌头的值
	Route      Route
	Verifier   *Verifier
}

// Check 回答"这个请求有没有资格访问这个沙箱"。
func (a Access) Check() error {
	if a.Token == "" {
		return nil
	}
	if a.HeaderSeen {
		if sameString(a.Header, a.Token) {
			return nil
		}
		return fmt.Errorf("%w: bad token", ErrUnauthorized) // 不回退去看签名
	}
	if a.Route.Signed() {
		return a.Verifier.Verify(a.Route.SandboxID, a.Route.Port, a.Route.Expires, a.Route.Signature)
	}
	return ErrSignatureRequired
}

// secureHeader 取出令牌头：存在与否（空值也算存在）和去掉空白后的第一个值。
func secureHeader(h http.Header) (bool, string) {
	vs := h.Values(HeaderSecureAccess)
	if len(vs) == 0 {
		return false, ""
	}
	return true, strings.TrimSpace(vs[0])
}
```

## 第 2 步：路由里的签名形式

`Route` 多了 `Expires` / `Signature`，以及 uri 模式下的"另一种读法"。三处改动：

- **host 标签**：`<id>-<port>-<过期>-<签名>`。从右边切三段，剩下的全是 ID（ID 里可以有连字符）。和普通形式不会混淆：普通形式的最后一段是端口（至多 5 位数字），签名段恰好 9 位，不可能同时是两者。
- **uri 路径**：`/<id>/<port>/<过期>/<签名>/<路径>`。只有第三、四段**长得像**（过期, 签名）才算签名形式。
- **`AsPlain()`**：把 uri 签名形式还原成普通路径。之所以要保留两种读法，是因为 `/sbx/80/1/00000000a/x` 完全可能是应用自己的路径。

**修改 `ingress/route.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	Path    string
	RawPath string
}

```

新：

```go
	Path    string
	RawPath string

	// 签名路由多出来的两段（O.23）。Signature 非空 = 这条路由自称是签名路由，还没有被校验。
	Expires   string
	Signature string

	// uri 模式的签名形式和普通形式有歧义：/sbx/80/<过期>/<签名>/x 也可以是普通路径 "/<过期>/<签名>/x"。
	// 解析阶段不知道沙箱要不要访问控制，所以两种读法都留着，等查到沙箱之后再选。
	uriSigned bool
	plainPath string
	plainRaw  string
}

// Signed：路由里带着签名。
func (r Route) Signed() bool { return r.Signature != "" }

// AsPlain 把"看起来像签名"的 uri 路由还原成普通路由：过期段和签名段回到路径里。
// 对不是 uri 签名形式的路由什么都不做。
func (r Route) AsPlain() Route {
	if !r.uriSigned {
		return r
	}
	r.Path, r.RawPath = r.plainPath, r.plainRaw
	r.Expires, r.Signature, r.uriSigned = "", "", false
	return r
}

```

旧：

```go
	i := strings.LastIndexByte(label, '-')
	if i <= 0 {
```

新：

```go
	if rt, ok := parseSignedLabel(label); ok {
		return rt, nil
	}
	i := strings.LastIndexByte(label, '-')
	if i <= 0 {
```

旧：

```go
// ParseURIRoute 解析 /<id>/<port>/<rest...>。
```

新：

```go
// parseSignedLabel 认 <id>-<port>-<过期>-<签名>：从右边切三段，剩下的全是 ID（ID 里可以有连字符）。
// 和普通形式不会混淆：普通形式最后一段是端口（至多 5 位数字），签名段恰好 9 位，不可能同时是两者。
func parseSignedLabel(label string) (Route, bool) {
	parts := strings.Split(label, "-")
	n := len(parts)
	if n < 4 || !ValidSignature(parts[n-1]) {
		return Route{}, false
	}
	if _, err := ParseExpires(parts[n-2]); err != nil {
		return Route{}, false
	}
	port, err := ParsePort(parts[n-3])
	if err != nil {
		return Route{}, false
	}
	id := strings.Join(parts[:n-3], "-")
	if !validID(id) {
		return Route{}, false
	}
	return Route{SandboxID: id, Port: port, Expires: parts[n-2], Signature: parts[n-1]}, true
}

// withSignature：rest 的前两段如果是（过期, 签名）的形状，就把这条 uri 路由标成签名路由。
func withSignature(rt Route, rest string) Route {
	expSeg, after, ok := strings.Cut(rest, "/")
	if !ok {
		return rt
	}
	sigSeg, tail, _ := strings.Cut(after, "/")
	if _, err := ParseExpires(expSeg); err != nil || !ValidSignature(sigSeg) {
		return rt
	}
	tailRaw := "/" + tail
	tailPath, err := url.PathUnescape(tailRaw)
	if err != nil {
		return rt
	}
	signed := rt
	signed.Expires, signed.Signature, signed.uriSigned = expSeg, sigSeg, true
	signed.Path, signed.RawPath = tailPath, nonCanonical(tailPath, tailRaw)
	signed.plainPath, signed.plainRaw = rt.Path, rt.RawPath
	return signed
}

// ParseURIRoute 解析 /<id>/<port>/<rest...>。
```

旧：

```go
	return Route{SandboxID: id, Port: port, Path: path, RawPath: nonCanonical(path, rawPath)}, nil
}
```

新：

```go
	return withSignature(Route{SandboxID: id, Port: port, Path: path, RawPath: nonCanonical(path, rawPath)}, rest), nil
}
```

运行：

```bash
gofmt -l ingress/ ; go vet ./ingress/ 2>&1 | head -5; echo '(Proxy 还没接线)'
```

你应该看到（节选，时间/数字会略有出入）：

```
(Proxy 还没接线)
```

### 签名与路由的测试

- `TestSignatureKnownAnswers`：两个**已知答案**。它们是用一份独立的 Python 实现（`hashlib.sha256` + `struct.pack(">I")`）算出来的，不是把 Go 的输出抄回来——钉死的是"格式"：规范串的每个字节、长度前缀的字节序、取哪几位。
- `TestVerifyRejectsAnythingThatWasNotSigned`：换沙箱 / 换端口 / 延长过期时间 / 改签名的任意一位 / 换密钥 id / 不存在的密钥 id，都是 `ErrUnauthorized`。
- `TestVerifyChecksTheClockInclusively`：过期时刻前一秒、当秒、后一秒。
- `TestAnExpiredLinkWithAGoodSignatureIsStillExpired`、`TestKeyRotation…`（两把密钥同时有效；撤掉一把，它签的链接立刻失效）。
- `TestSecretAndMessageBoundaryIsPartOfTheHash`：长度前缀存在的理由，直接测。
- `TestParseKeys` / `TestParseExpires` / `TestValidSignature`：每个"不接受"的输入各一行。
- `TestSignedHostLabels` / `TestPlainHostLabels…` / `TestHalfSigned…`：含连字符的 ID、普通标签不会被当成签名标签、各种"差一点"的畸形标签。
- `TestSignedURIRoutes` / `TestSignedURIRoutesCanBeReadBackAsPlainPaths` / `TestURIPathsThatOnlyLookLikeSignaturesStayPlain`：签名后面的 `%2F` 仍然原样保留；`AsPlain` 能无损还原。
- `TestAccessDecisionTable`：十六种输入的判断表，包括"令牌错 + 签名对 → 401（不回退）"、"令牌对 + 签名是假的 → 放行（令牌说了算）"、"没配密钥且没带凭据 → 401 而不是 503"。
- `TestVerifyNeverPanicsOnMalformedInput`：`Verify` 是导出的，别的调用方（比如以后的 server）可能直接调它。

**新建 `ingress/secure_test.go`**

```go
package ingress

import (
	"encoding/base64"
	"errors"
	"fmt"
	"net/http"
	"strings"
	"testing"
	"time"
)

var (
	t0      = time.Unix(1_800_000_000, 0)
	secretA = []byte("secret-one")
	secretB = []byte("another secret, a bit longer")
)

func verifier(now time.Time) *Verifier {
	return &Verifier{Keys: map[string][]byte{"a": secretA, "b": secretB}, Now: func() time.Time { return now }}
}

// ---- 签名本身 ----

// 下面两个签名是用一份独立的 Python 实现算出来的（hashlib.sha256，struct.pack(">I")），
// 不是把 Go 的输出抄回来。它们钉死的是"格式"：规范串的每个字节、长度前缀的字节序、取哪几位。
func TestSignatureKnownAnswers(t *testing.T) {
	v := &Verifier{Keys: map[string][]byte{"a": secretA, "q": {0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15}}}
	for _, c := range []struct {
		key, id string
		port    int
		exp     string
		want    string
	}{
		{"a", "sbx-a", 8080, "q0w1e2r", "115a85e1a"},
		{"q", "web", 80, "1", "e8a3894aq"},
	} {
		exp, err := ParseExpires(c.exp)
		if err != nil {
			t.Fatal(err)
		}
		gotExp, sig, err := v.Sign(c.key, c.id, c.port, time.Unix(int64(exp), 0))
		if err != nil {
			t.Fatal(err)
		}
		if gotExp != c.exp || sig != c.want {
			t.Errorf("%s/%d: got (%s, %s), want (%s, %s)", c.id, c.port, gotExp, sig, c.exp, c.want)
		}
		if err := (&Verifier{Keys: v.Keys, Now: func() time.Time { return time.Unix(0, 0) }}).Verify(c.id, c.port, c.exp, c.want); err != nil {
			t.Errorf("已知签名应该能通过校验: %v", err)
		}
	}
}

func TestVerifyAcceptsWhatSignProduces(t *testing.T) {
	v := verifier(t0)
	for _, key := range []string{"a", "b"} {
		exp, sig, err := v.Sign(key, "my-box-1", 3000, t0.Add(time.Minute))
		if err != nil {
			t.Fatal(err)
		}
		if err := v.Verify("my-box-1", 3000, exp, sig); err != nil {
			t.Errorf("key %s: %v", key, err)
		}
		if sig[8:] != key {
			t.Errorf("签名最后一位应该是 key id %q，得到 %q", key, sig)
		}
	}
}

func TestVerifyRejectsAnythingThatWasNotSigned(t *testing.T) {
	v := verifier(t0)
	exp, sig, _ := v.Sign("a", "box", 80, t0.Add(time.Hour))
	otherExp, _, _ := v.Sign("a", "box", 80, t0.Add(2*time.Hour))
	flip := func(s string, i int) string { // 把第 i 位换成另一个合法十六进制字符
		b := []byte(s)
		if b[i] == '0' {
			b[i] = '1'
		} else {
			b[i] = '0'
		}
		return string(b)
	}
	for _, c := range []struct {
		name string
		id   string
		port int
		exp  string
		sig  string
	}{
		{"换沙箱", "box2", 80, exp, sig},
		{"换端口", "box", 81, exp, sig},
		{"延长过期时间", "box", 80, otherExp, sig},
		{"改签名第一位", "box", 80, exp, flip(sig, 0)},
		{"改签名第八位", "box", 80, exp, flip(sig, 7)},
		{"换 key id（密钥不同）", "box", 80, exp, sig[:8] + "b"},
		{"不存在的 key id", "box", 80, exp, sig[:8] + "z"},
	} {
		err := v.Verify(c.id, c.port, c.exp, c.sig)
		if !errors.Is(err, ErrUnauthorized) {
			t.Errorf("%s: 应该是 ErrUnauthorized，得到 %v", c.name, err)
		}
	}
}

func TestVerifyChecksTheClockInclusively(t *testing.T) {
	exp, sig, _ := verifier(t0).Sign("a", "box", 80, t0)
	for _, c := range []struct {
		now  time.Time
		want error
	}{
		{t0.Add(-time.Hour), nil},
		{t0.Add(-time.Second), nil},
		{t0, nil}, // 过期时刻本身还有效：约定是"到 expires 为止"
		{t0.Add(time.Second), ErrAccessExpired},
		{t0.Add(24 * time.Hour), ErrAccessExpired},
	} {
		err := verifier(c.now).Verify("box", 80, exp, sig)
		if !errors.Is(err, c.want) || (c.want == nil && err != nil) {
			t.Errorf("now=%v: got %v want %v", c.now.Sub(t0), err, c.want)
		}
	}
}

// 过期的链接不该告诉调用者"签名其实是对的"：过期检查在验签之前，坏签名 + 过期 = 过期，不是 mismatch 也无所谓；
// 反过来，**好签名 + 过期**必须是 ErrAccessExpired 而不是通过。
func TestAnExpiredLinkWithAGoodSignatureIsStillExpired(t *testing.T) {
	v := verifier(t0.Add(time.Hour))
	exp, sig, _ := v.Sign("a", "box", 80, t0)
	if err := v.Verify("box", 80, exp, sig); !errors.Is(err, ErrAccessExpired) {
		t.Fatalf("got %v", err)
	}
}

func TestVerifyWithoutKeysIsAConfigurationErrorNotAnAuthorizationOne(t *testing.T) {
	for _, v := range []*Verifier{nil, {}, {Keys: map[string][]byte{}}} {
		if err := v.Verify("box", 80, "1", "00000000a"); !errors.Is(err, ErrVerifierMissing) {
			t.Errorf("%#v: got %v", v, err)
		}
		if v.Enabled() {
			t.Errorf("%#v 不该是 Enabled", v)
		}
	}
}

func TestKeyRotationBothKeysWorkAndRemovingOneRevokesItsLinks(t *testing.T) {
	both := verifier(t0)
	expA, sigA, _ := both.Sign("a", "box", 80, t0.Add(time.Hour))
	expB, sigB, _ := both.Sign("b", "box", 80, t0.Add(time.Hour))
	if both.Verify("box", 80, expA, sigA) != nil || both.Verify("box", 80, expB, sigB) != nil {
		t.Fatal("轮换期间两把密钥都该有效")
	}
	onlyB := &Verifier{Keys: map[string][]byte{"b": secretB}, Now: both.Now}
	if err := onlyB.Verify("box", 80, expA, sigA); !errors.Is(err, ErrUnauthorized) {
		t.Fatalf("撤掉 a 之后，a 签的链接必须失效: %v", err)
	}
	if err := onlyB.Verify("box", 80, expB, sigB); err != nil {
		t.Fatal(err)
	}
}

func TestSigningNeedsAKnownKey(t *testing.T) {
	v := verifier(t0)
	if _, _, err := v.Sign("z", "box", 80, t0); err == nil {
		t.Fatal("未知 key id 不能签名")
	}
	if _, _, err := v.Sign("a", "box", 80, time.Unix(-5, 0)); err == nil {
		t.Fatal("1970 年之前的过期时间不能签名")
	}
}

// 长度前缀的意义：没有它，(secret="ab", msg="c...") 和 (secret="a", msg="bc...") 的哈希输入是同一串字节。
func TestSecretAndMessageBoundaryIsPartOfTheHash(t *testing.T) {
	c := canonical("box", 80, "1")
	a := mac([]byte("ab"), c)
	if a == mac([]byte("a"), append([]byte("b"), c...)) {
		t.Fatal("密钥和消息的边界必须参与哈希")
	}
}

// ---- 格式 ----

func TestParseExpires(t *testing.T) {
	good := map[string]uint64{"0": 0, "1": 1, "z": 35, "10": 36, "q0w1e2r": 56650153347}
	for s, want := range good {
		if got, err := ParseExpires(s); err != nil || got != want {
			t.Errorf("%q: got (%d, %v), want %d", s, got, err, want)
		}
	}
	for _, s := range []string{"", "01", "00", "A", "Z1", "a b", "a-b", "+1", "1_0", "-1", strings.Repeat("z", 14), strings.Repeat("z", 13), "é"} {
		if _, err := ParseExpires(s); err == nil {
			t.Errorf("%q 不该被接受", s)
		}
	}
}

func TestValidSignature(t *testing.T) {
	for _, s := range []string{"0123456789"[:9], "abcdef012", "00000000z", "ffffffff0"} {
		if !ValidSignature(s) {
			t.Errorf("%q 应该合法", s)
		}
	}
	for _, s := range []string{"", "abcdef01", "abcdef0123", "ABCDEF012", "abcdefg12", "abcdef01A", "abcdef01-", "abcdef01é"} {
		if ValidSignature(s) {
			t.Errorf("%q 不该合法", s)
		}
	}
}

func TestParseKeys(t *testing.T) {
	b64 := func(s string) string { return base64.StdEncoding.EncodeToString([]byte(s)) }
	ok, err := ParseKeys(" a=" + b64("one") + " , 7=" + b64("two") + ",")
	if err != nil || len(ok) != 2 || string(ok["a"]) != "one" || string(ok["7"]) != "two" {
		t.Fatalf("got %v, %v", ok, err)
	}
	for name, in := range map[string]string{
		"空":            "",
		"全是空白":         "  ",
		"只有逗号":         ",,",
		"没有等号":         "a" + b64("x"),
		"key id 太长":    "ab=" + b64("x"),
		"key id 为空":    "=" + b64("x"),
		"key id 大写":    "A=" + b64("x"),
		"key id 非字母数字": "-=" + b64("x"),
		"值为空":          "a=",
		"不是 base64":    "a=!!!",
		"重复的 key id":   "a=" + b64("x") + ",a=" + b64("y"),
	} {
		if _, err := ParseKeys(in); err == nil {
			t.Errorf("%s: %q 不该被接受", name, in)
		}
	}
}

// ---- 路由里的签名形式 ----

func TestSignedHostLabels(t *testing.T) {
	v := verifier(t0)
	for _, id := range []string{"box", "my-box", "a-b-c-1", "x1"} {
		label, err := v.SignedHost("a", id, 8080, t0.Add(time.Hour))
		if err != nil {
			t.Fatal(err)
		}
		rt, err := ParseHostRoute(label + ".sandbox.example.com:8443")
		if err != nil {
			t.Fatalf("%s: %v", label, err)
		}
		exp, sig, _ := v.Sign("a", id, 8080, t0.Add(time.Hour))
		if rt.SandboxID != id || rt.Port != 8080 || rt.Expires != exp || rt.Signature != sig || !rt.Signed() {
			t.Errorf("%s: %+v", label, rt)
		}
		if err := v.Verify(rt.SandboxID, rt.Port, rt.Expires, rt.Signature); err != nil {
			t.Errorf("解析出来的东西应该能通过校验: %v", err)
		}
	}
}

func TestPlainHostLabelsAreNotMistakenForSignedOnes(t *testing.T) {
	for _, c := range []struct {
		host string
		id   string
		port int
	}{
		{"box-80.x.com", "box", 80},
		{"a-b-c-d-80.x.com", "a-b-c-d", 80},
		{"x-1-2-3-4.x.com", "x-1-2-3", 4}, // 四段，但最后一段不是 9 位签名
		{"abcdef012-80.x.com", "abcdef012", 80},
	} {
		rt, err := ParseHostRoute(c.host)
		if err != nil || rt.SandboxID != c.id || rt.Port != c.port || rt.Signed() {
			t.Errorf("%s: %+v, %v", c.host, rt, err)
		}
	}
}

func TestHalfSignedHostLabelsAreRejected(t *testing.T) {
	for _, h := range []string{
		"box-80-q0w1e2r-115a85e1.x.com",   // 签名只有 8 位，没有 key id
		"box-80-q0w1e2R-115a85e1a.x.com",  // 过期段有大写
		"box-80-0q-115a85e1a.x.com",       // 过期段有前导零
		"box-080-q0w1e2r-115a85e1a.x.com", // 端口有前导零
		"box-0-q0w1e2r-115a85e1a.x.com",   // 端口为 0
		"-80-q0w1e2r-115a85e1a.x.com",     // ID 为空
		"Box-80-q0w1e2r-115a85e1a.x.com",  // ID 有大写
		"box-80-q0w1e2r-115A85E1a.x.com",  // 签名有大写
	} {
		if _, err := ParseHostRoute(h); err == nil {
			t.Errorf("%s 不该被接受", h)
		}
	}
}

func TestSignedURIRoutes(t *testing.T) {
	v := verifier(t0)
	pre, err := v.SignedPath("b", "my-box", 3000, t0.Add(time.Hour))
	if err != nil {
		t.Fatal(err)
	}
	exp, sig, _ := v.Sign("b", "my-box", 3000, t0.Add(time.Hour))
	for _, c := range []struct{ rest, path, raw string }{
		{"", "/", ""},
		{"/", "/", ""},
		{"/api/v1", "/api/v1", ""},
		{"/a%2Fb/c", "/a/b/c", "/a%2Fb/c"}, // 转义在签名之后的部分也要原样保留
		{"/a%20b", "/a b", ""},
	} {
		rt, err := ParseURIRoute(pre + c.rest)
		if err != nil {
			t.Fatalf("%s: %v", c.rest, err)
		}
		if rt.SandboxID != "my-box" || rt.Port != 3000 || rt.Expires != exp || rt.Signature != sig || rt.Path != c.path || rt.RawPath != c.raw {
			t.Errorf("rest=%q: %+v", c.rest, rt)
		}
	}
}

// 同一条 uri 有两种读法：签名路由，或者"路径恰好长得像签名"的普通路由。AsPlain 必须能无损地回到后者。
func TestSignedURIRoutesCanBeReadBackAsPlainPaths(t *testing.T) {
	v := verifier(t0)
	pre, _ := v.SignedPath("a", "box", 80, t0.Add(time.Hour))
	for _, rest := range []string{"", "/x", "/x/y%2Fz"} {
		full := pre + rest
		rt, err := ParseURIRoute(full)
		if err != nil || !rt.Signed() {
			t.Fatalf("%s: %+v %v", full, rt, err)
		}
		plain := rt.AsPlain()
		wantPath := strings.TrimPrefix(full, "/box/80")
		if plain.Signed() || plain.SandboxID != "box" || plain.Port != 80 {
			t.Errorf("%s: %+v", full, plain)
		}
		got := plain.Path
		if plain.RawPath != "" {
			got = plain.RawPath
		}
		if got != wantPath {
			t.Errorf("AsPlain 的路径应该是完整的原始路径 %q，得到 %q", wantPath, got)
		}
	}
	// 不是签名形式的路由，AsPlain 什么都不做。
	rt, _ := ParseURIRoute("/box/80/x/y")
	if rt.AsPlain() != rt {
		t.Errorf("普通路由 AsPlain 之后不该变")
	}
	hrt, _ := ParseHostRoute(mustLabel(t, v, "box", 80))
	if got := hrt.AsPlain(); got != hrt || !got.Signed() {
		t.Errorf("host 模式的签名没有第二种读法，AsPlain 不该动它: %+v", got)
	}
}

func mustLabel(t *testing.T, v *Verifier, id string, port int) string {
	t.Helper()
	l, err := v.SignedHost("a", id, port, t0.Add(time.Hour))
	if err != nil {
		t.Fatal(err)
	}
	return l
}

func TestURIPathsThatOnlyLookLikeSignaturesStayPlain(t *testing.T) {
	for _, p := range []string{
		"/box/80/q0w1e2r/115a85e1",   // 签名段只有 8 位
		"/box/80/q0w1e2r",            // 只有一段
		"/box/80/Q0W1E2R/115a85e1a/", // 过期段有大写
		"/box/80/q0/x",               // 第二段不是签名
		"/box/80/a/b/c/d",
	} {
		rt, err := ParseURIRoute(p)
		if err != nil || rt.Signed() {
			t.Errorf("%s: %+v %v", p, rt, err)
		}
	}
}

// ---- 判断：该不该放行 ----

func TestAccessDecisionTable(t *testing.T) {
	v := verifier(t0)
	exp, sig, _ := v.Sign("a", "box", 80, t0.Add(time.Hour))
	stale, staleSig, _ := v.Sign("a", "box", 80, t0.Add(-time.Hour))
	good := Route{SandboxID: "box", Port: 80, Expires: exp, Signature: sig}
	expired := Route{SandboxID: "box", Port: 80, Expires: stale, Signature: staleSig}
	forged := Route{SandboxID: "box", Port: 80, Expires: exp, Signature: "00000000a"}

	for _, c := range []struct {
		name string
		a    Access
		want error
	}{
		{"沙箱不要求访问控制：什么都不用带", Access{}, nil},
		{"沙箱不要求访问控制：带了错误的头也放行", Access{HeaderSeen: true, Header: "whatever"}, nil},
		{"令牌头正确", Access{Token: "tok", HeaderSeen: true, Header: "tok"}, nil},
		{"令牌头错误", Access{Token: "tok", HeaderSeen: true, Header: "nope"}, ErrUnauthorized},
		{"令牌头为空", Access{Token: "tok", HeaderSeen: true, Header: ""}, ErrUnauthorized},
		{"令牌头是正确令牌的前缀", Access{Token: "tok", HeaderSeen: true, Header: "to"}, ErrUnauthorized},
		{"令牌头比正确令牌多一截", Access{Token: "tok", HeaderSeen: true, Header: "tokk"}, ErrUnauthorized},
		{"令牌头错误，签名正确：不回退", Access{Token: "tok", HeaderSeen: true, Header: "nope", Route: good, Verifier: v}, ErrUnauthorized},
		{"令牌头正确，签名是伪造的：令牌说了算", Access{Token: "tok", HeaderSeen: true, Header: "tok", Route: forged, Verifier: v}, nil},
		{"没头，签名正确", Access{Token: "tok", Route: good, Verifier: v}, nil},
		{"没头，签名伪造", Access{Token: "tok", Route: forged, Verifier: v}, ErrUnauthorized},
		{"没头，签名过期", Access{Token: "tok", Route: expired, Verifier: v}, ErrAccessExpired},
		{"没头，没签名", Access{Token: "tok", Route: Route{SandboxID: "box", Port: 80}, Verifier: v}, ErrSignatureRequired},
		{"没头，签名正确，但没配密钥", Access{Token: "tok", Route: good}, ErrVerifierMissing},
		{"没头，没签名，也没配密钥：是 401 不是 503", Access{Token: "tok"}, ErrSignatureRequired},
		{"签名是给另一个沙箱的", Access{Token: "tok", Route: Route{SandboxID: "other", Port: 80, Expires: exp, Signature: sig}, Verifier: v}, ErrUnauthorized},
	} {
		err := c.a.Check()
		if c.want == nil && err != nil || c.want != nil && !errors.Is(err, c.want) {
			t.Errorf("%s: got %v want %v", c.name, err, c.want)
		}
	}
}

func TestStatusMapping(t *testing.T) {
	for err, want := range map[error]int{
		nil:                                  200,
		ErrUnauthorized:                      401,
		ErrAccessExpired:                     401,
		ErrSignatureRequired:                 401,
		ErrVerifierMissing:                   503,
		fmt.Errorf("%w: x", ErrUnauthorized): 401,
		errors.New("something else"):         400,
	} {
		if got := StatusFor(err); got != want {
			t.Errorf("%v: got %d want %d", err, got, want)
		}
	}
}

func TestReadingTheTokenHeader(t *testing.T) {
	h := http.Header{}
	if seen, _ := secureHeader(h); seen {
		t.Fatal("没有这个头就是没带")
	}
	h.Set("OpenSandbox-Secure-Access", "")
	if seen, v := secureHeader(h); !seen || v != "" {
		t.Fatalf("带了但值为空也算带了: %v %q", seen, v)
	}
	h["Opensandbox-Secure-Access"] = []string{"  tok \t", "second"}
	if seen, v := secureHeader(h); !seen || v != "tok" {
		t.Fatalf("取第一个值并去掉两端空白: %v %q", seen, v)
	}
}

// 校验函数自己也得扛得住畸形输入：路由解析会先过滤，但 Verify 是导出的，别的调用方（比如 server）可能直接调。
func TestVerifyNeverPanicsOnMalformedInput(t *testing.T) {
	v := verifier(t0)
	for _, sig := range []string{"", "a", "short", "abcdef01", "abcdef0123", "ABCDEF01a", "abcdefg1a", "abcdef01-", "abcdef01é", "00000000a"} {
		// zzzzzzzzzzz 是一个很远的将来：过期检查放过它，才会走到后面对签名的切片。
		for _, exp := range []string{"", "0", "zzzzzzzzzzzzz", "A", "01", "1", "zzzzzzzzzzz"} {
			if err := v.Verify("box", 80, exp, sig); !errors.Is(err, ErrUnauthorized) && !errors.Is(err, ErrAccessExpired) {
				t.Errorf("sig=%q exp=%q: %v", sig, exp, err)
			}
		}
	}
}
```

运行：

```bash
gofmt -l ingress/ ; go test -race -count=1 -v -run 'Signature|Verify|Key|Secret|ParseExpires|ValidSignature|ParseKeys|SignedHost|PlainHost|HalfSigned|SignedURI|URIPaths|Access|Status|Expired|Reading' ./ingress/ 2>&1 | grep -E '^(--- |ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestTheAccessTokenIsReportedTrimmed (0.01s)
--- PASS: TestEveryFailureHasItsOwnStatusAndNothingElseDoes (0.01s)
--- PASS: TestSignatureKnownAnswers (0.00s)
--- PASS: TestVerifyAcceptsWhatSignProduces (0.00s)
--- PASS: TestVerifyRejectsAnythingThatWasNotSigned (0.00s)
--- PASS: TestVerifyChecksTheClockInclusively (0.00s)
--- PASS: TestAnExpiredLinkWithAGoodSignatureIsStillExpired (0.00s)
--- PASS: TestVerifyWithoutKeysIsAConfigurationErrorNotAnAuthorizationOne (0.00s)
--- PASS: TestKeyRotationBothKeysWorkAndRemovingOneRevokesItsLinks (0.00s)
--- PASS: TestSigningNeedsAKnownKey (0.00s)
--- PASS: TestSecretAndMessageBoundaryIsPartOfTheHash (0.00s)
--- PASS: TestParseExpires (0.00s)
--- PASS: TestValidSignature (0.00s)
--- PASS: TestParseKeys (0.00s)
--- PASS: TestSignedHostLabels (0.00s)
--- PASS: TestPlainHostLabelsAreNotMistakenForSignedOnes (0.00s)
--- PASS: TestHalfSignedHostLabelsAreRejected (0.00s)
--- PASS: TestSignedURIRoutes (0.00s)
--- PASS: TestSignedURIRoutesCanBeReadBackAsPlainPaths (0.00s)
--- PASS: TestURIPathsThatOnlyLookLikeSignaturesStayPlain (0.00s)
--- PASS: TestAccessDecisionTable (0.00s)
--- PASS: TestStatusMapping (0.00s)
--- PASS: TestReadingTheTokenHeader (0.00s)
--- PASS: TestVerifyNeverPanicsOnMalformedInput (0.00s)
PASS
ok  	example.com/miniosb/ingress	1.104s
```

## 第 3 步：代理里的接线

`Proxy.handle` 在"查到沙箱"之后、"转发"之前多了一道：

```go
seen, tok := secureHeader(r.Header)
acc := Access{Token: ep.SecureAccessToken, HeaderSeen: seen, Header: tok, Route: route, Verifier: p.opt.Verifier}
if err := acc.Check(); err != nil { p.accessDenied(w, route, err); return }
if !(ep.SecureAccessToken != "" && !seen) { route = route.AsPlain() }
```

放在**查沙箱之后**，因为"要不要校验、拿什么校验"取决于这个沙箱有没有令牌。代价是：未认证的调用者能区分"沙箱不存在"（404）和"存在但没权限"（401）。这和上游一致；要掩盖这一点，只能让两者都回 404，那是产品决定而不是代理的细节——测试 `TestUnknownSandboxesAre404EvenWithoutCredentials` 把这个行为写成了文档。

**`AsPlain` 的条件**值得停一下：只有"这个沙箱要求访问控制，**并且**请求是靠签名认证的"，uri 里的两段才是签名；其它所有情况——沙箱不要求访问控制，或者请求用的是令牌头——它们就是应用路径的一部分，必须原样转发。

其它改动：`Options.Verifier`；两个新计数器（`Denied` = 401，`Misconfigured` = 503）；转发前删掉令牌头（和路由头放一起）；`accessDenied` 的响应体是固定的几句话，细节进日志。

**修改 `ingress/proxy.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	TrustForwardedFor bool
	Logger            *slog.Logger
}
```

新：

```go
	TrustForwardedFor bool
	// Verifier 校验签名路由。nil 或没有密钥时，带签名的请求访问要求访问控制的沙箱会得到 503，
	// 而不是 401——配置缺失是运维的事，不是客户端的错，也不该让客户端以为"换个签名试试"有用。
	Verifier *Verifier
	Logger   *slog.Logger
}
```

旧：

```go
	UpstreamErrors int64 // 沙箱连不上、中途断开
```

新：

```go
	Denied         int64 // 401：没带凭据、凭据不对、签名过期
	Misconfigured  int64 // 503：路由带了签名，但没配验签密钥
	UpstreamErrors int64 // 沙箱连不上、中途断开
```

旧：

```go
	requests, badRoute, notFound, notReady, resolveErrors, proxied, upstreamErrors, clientAborts, panics atomic.Int64
```

新：

```go
	requests, badRoute, notFound, notReady, resolveErrors, proxied, upstreamErrors, clientAborts, panics atomic.Int64
	denied, misconfigured                                                                                atomic.Int64
```

旧：

```go
		UpstreamErrors: p.n.upstreamErrors.Load(), ClientAborts: p.n.clientAborts.Load(), Panics: p.n.panics.Load(),
```

新：

```go
		UpstreamErrors: p.n.upstreamErrors.Load(), ClientAborts: p.n.clientAborts.Load(), Panics: p.n.panics.Load(),
		Denied: p.n.denied.Load(), Misconfigured: p.n.misconfigured.Load(),
```

旧：

```go
	p.n.proxied.Add(1)

	upstream :=
```

新：

```go

	// 访问控制。放在"查到沙箱"之后：要不要校验、拿什么校验，取决于这个沙箱有没有令牌。
	seen, tok := secureHeader(r.Header)
	acc := Access{Token: ep.SecureAccessToken, HeaderSeen: seen, Header: tok, Route: route, Verifier: p.opt.Verifier}
	if err := acc.Check(); err != nil {
		p.accessDenied(w, route, err)
		return
	}
	// 只有"签名就是这次的凭据"时，uri 里的两段才算签名；其它情况（沙箱不要求访问控制，或者请求用的是令牌头），
	// 它们就是路径的一部分，必须原样转发给沙箱里的应用。
	if !(ep.SecureAccessToken != "" && !seen) {
		route = route.AsPlain()
	}
	p.n.proxied.Add(1)

	upstream :=
```

旧：

```go
			for _, h := range []string{HeaderIngressTo, HeaderIngressToDeprecated, HeaderAccessRenew, HeaderSkipActivity} {
```

新：

```go
			// 令牌头尤其要删：它是沙箱的长期凭据，应用拿到它就能把它写进日志、回显给用户。
			for _, h := range []string{HeaderIngressTo, HeaderIngressToDeprecated, HeaderAccessRenew, HeaderSkipActivity, HeaderSecureAccess} {
```

旧：

```go
func (p *Proxy) resolveFailed(
```

新：

```go
// accessDenied 的响应体是固定的几句话：不说"令牌差了几个字符"、"密钥 id 不存在"这类能帮攻击者逼近的信息，
// 细节只进日志。过期是例外——它对持有合法链接的人有用（该去换一个新的），也不泄漏任何秘密。
func (p *Proxy) accessDenied(w *statusWriter, route Route, err error) {
	status := StatusFor(err)
	msg := "unauthorized"
	switch {
	case errors.Is(err, ErrVerifierMissing):
		p.n.misconfigured.Add(1)
		msg = "signature verification disabled"
		p.log.Error("ingress: signed route but no verifier keys configured", "sandbox", route.SandboxID)
	case errors.Is(err, ErrAccessExpired):
		p.n.denied.Add(1)
		msg = "access expired"
	case errors.Is(err, ErrSignatureRequired):
		p.n.denied.Add(1)
		msg = "credentials required"
	default:
		p.n.denied.Add(1)
		p.log.Warn("ingress: access denied", "sandbox", route.SandboxID, "port", route.Port, "reason", err)
	}
	http.Error(w, "OpenSandbox Ingress: "+msg, status)
}

func (p *Proxy) resolveFailed(
```

运行：

```bash
gofmt -l ingress/ ; go vet ./ingress/ && echo vet ok
```

你应该看到（节选，时间/数字会略有出入）：

```
vet ok
```

## 第 4 步：代理层测试

夹具 `secureRig`：一个要求访问控制的沙箱 `box`（令牌 `tok-123`）和一个不要求的 `open`，上游记下每个到达它的请求。**所有"不该到达沙箱"的断言都在接收方数**（`hits == 0`），不是读代理的计数器。

**令牌头**

- `TestTheTokenHeaderGrantsAccessAndIsNotPassedOn`：放行，且上游收到的请求里没有令牌头。
- `TestNothingWithoutCredentialsEverReachesTheSandbox`：六种坏输入（没带 / 错 / 空 / 前缀 / 多一截 / 大小写不同）→ 全是 401，响应体不含正确令牌，沙箱收到 0 个请求。
- `TestAWrongTokenIsNotRescuedByAValidSignature`：令牌错 + 签名对 → 401；令牌对 + 签名假 → 放行。
- `TestARotatedTokenTakesEffectOnTheNextRequest`：沙箱换令牌，旧令牌下一个请求就失效。

**签名路由**

- `TestASignedURIGrantsAccess…`：放行；沙箱看到的是剥掉签名后的路径，`%2F` 原样。
- `TestASignedHostGrantsAccess`：header 模式，标签放在 Host 或路由头里都行。
- `TestExpiredAndBadSignaturesNeverReachTheSandbox`：过期 / 别的沙箱的签名 / 别的端口的签名 / 伪造 / 不存在的密钥 / 延长过期时间 → 401。
- `TestExpiryIsJudgedByTheClockAtRequestTime`：同一条链接，时钟拨到过期前、当秒、后一秒。
- `TestASignedRouteWithoutConfiguredKeysIsOurProblem…`：503，`Misconfigured` 记一次、`Denied` 不记；什么凭据都没带则仍是 401。
- `TestDeniedResponsesDoNotHelpAnAttackerNarrowDown`：密钥不存在 / 密钥存在但签名不对 / 令牌错——响应体**逐字节相同**。

**不要求访问控制的沙箱**

- `TestSandboxesWithoutATokenIgnoreAccessControlEntirely`：连密钥都没配也能访问；长得像签名的路径整个转发；令牌头被删掉但不被检查。
- `TestWithATokenHeaderSignatureShapedPathsAreStillThePathOfTheApp`：要求访问控制的沙箱 + 令牌头认证 + 路径长得像签名 → 路径原样。

**其它**：升级请求（WebSocket）同样受约束；16 个并发客户端混合四种请求，沙箱收到的恰好是放行的那 200 个。

**新建 `ingress/secure_proxy_test.go`**

```go
package ingress

import (
	"fmt"
	"io"
	"net/http"
	"strings"
	"sync"
	"sync/atomic"
	"testing"
	"time"
)

// secureRig：一个要求访问控制的沙箱 "box"（令牌 "tok-123"），上游记下每一个到达它的请求。
type secureRig struct {
	*rig
	v    *Verifier
	port int
	mu   sync.Mutex
	got  []http.Header
	uris []string
	hits atomic.Int64
}

func newSecureRig(t *testing.T, mode Mode, withKeys bool) *secureRig {
	t.Helper()
	sr := &secureRig{v: &Verifier{Keys: map[string][]byte{"a": secretA, "b": secretB}, Now: func() time.Time { return t0 }}}
	sr.port = upstream(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		sr.hits.Add(1)
		sr.mu.Lock()
		sr.got, sr.uris = append(sr.got, r.Header.Clone()), append(sr.uris, r.RequestURI)
		sr.mu.Unlock()
		io.WriteString(w, "secret stuff")
	}))
	sr.rig = newRig(t, mode, func(o *Options) {
		if withKeys {
			o.Verifier = sr.v
		}
	})
	sr.fc.set("box", func() (*Endpoint, error) { return &Endpoint{Host: "127.0.0.1", SecureAccessToken: "tok-123"}, nil })
	sr.fc.at("open", "127.0.0.1")
	return sr
}

func (s *secureRig) last() (http.Header, string) {
	s.mu.Lock()
	defer s.mu.Unlock()
	return s.got[len(s.got)-1], s.uris[len(s.uris)-1]
}

func (s *secureRig) signedURI(id, rest string, exp time.Time) string {
	s.t.Helper()
	pre, err := s.v.SignedPath("a", id, s.port, exp)
	if err != nil {
		s.t.Fatal(err)
	}
	return s.srv.URL + pre + rest
}

func (s *secureRig) expect(resp *http.Response, body []byte, status int, text string) {
	s.t.Helper()
	if resp.StatusCode != status || !strings.Contains(string(body), text) {
		s.t.Fatalf("想要 %d / %q，得到 %d %q", status, text, resp.StatusCode, body)
	}
}

// ---- 令牌头 ----

func TestTheTokenHeaderGrantsAccessAndIsNotPassedOn(t *testing.T) {
	s := newSecureRig(t, ModeURI, false) // 没配验签密钥也行：令牌头不需要
	for _, tok := range []string{"tok-123", "  tok-123  "} {
		resp, body := s.do("GET", s.uri("box", s.port, "/x"), nil, map[string]string{"OpenSandbox-Secure-Access": tok})
		s.expect(resp, body, 200, "secret stuff")
		h, _ := s.last()
		if len(h.Values("OpenSandbox-Secure-Access")) != 0 {
			t.Fatalf("令牌是沙箱的长期凭据，不能转给沙箱里的应用: %v", h)
		}
	}
}

func TestNothingWithoutCredentialsEverReachesTheSandbox(t *testing.T) {
	s := newSecureRig(t, ModeURI, true)
	for _, c := range []struct {
		name string
		hdr  map[string]string
		want string
	}{
		{"什么都没带", nil, "credentials required"},
		{"令牌错误", map[string]string{"OpenSandbox-Secure-Access": "tok-124"}, "unauthorized"},
		{"令牌为空", map[string]string{"OpenSandbox-Secure-Access": ""}, "unauthorized"},
		{"令牌是前缀", map[string]string{"OpenSandbox-Secure-Access": "tok-12"}, "unauthorized"},
		{"令牌多一截", map[string]string{"OpenSandbox-Secure-Access": "tok-1234"}, "unauthorized"},
		{"令牌大小写不同", map[string]string{"OpenSandbox-Secure-Access": "TOK-123"}, "unauthorized"},
	} {
		resp, body := s.do("GET", s.uri("box", s.port, "/x"), nil, c.hdr)
		s.expect(resp, body, 401, c.want)
		if strings.Contains(string(body), "tok-123") {
			t.Errorf("%s: 响应不能带出正确的令牌", c.name)
		}
	}
	if s.hits.Load() != 0 {
		t.Fatalf("沙箱收到了 %d 个本该被拦掉的请求", s.hits.Load())
	}
	if st := s.p.Stats(); st.Denied != 6 || st.Proxied != 0 {
		t.Fatalf("%+v", st)
	}
}

// 带了令牌头就只看令牌头。否则"错误的令牌 + 一条偷来的旧链接"可以让两种校验互相兜底。
func TestAWrongTokenIsNotRescuedByAValidSignature(t *testing.T) {
	s := newSecureRig(t, ModeURI, true)
	resp, body := s.do("GET", s.signedURI("box", "/x", t0.Add(time.Hour)), nil, map[string]string{"OpenSandbox-Secure-Access": "wrong"})
	s.expect(resp, body, 401, "unauthorized")
	if s.hits.Load() != 0 {
		t.Fatal("请求不该到达沙箱")
	}
	// 反过来：令牌对，签名是假的 —— 令牌说了算，放行。
	resp, body = s.do("GET", s.srv.URL+"/box/"+fmt.Sprint(s.port)+"/1/00000000a/x", nil, map[string]string{"OpenSandbox-Secure-Access": "tok-123"})
	s.expect(resp, body, 200, "secret stuff")
}

// 令牌是每次请求从当前缓存里取的：沙箱换了令牌，旧令牌立刻失效。
func TestARotatedTokenTakesEffectOnTheNextRequest(t *testing.T) {
	s := newSecureRig(t, ModeURI, false)
	var cur atomic.Value
	cur.Store("one")
	s.fc.set("box", func() (*Endpoint, error) {
		return &Endpoint{Host: "127.0.0.1", SecureAccessToken: cur.Load().(string)}, nil
	})
	call := func(tok string) int {
		resp, _ := s.do("GET", s.uri("box", s.port, "/"), nil, map[string]string{"OpenSandbox-Secure-Access": tok})
		return resp.StatusCode
	}
	if call("one") != 200 || call("two") != 401 {
		t.Fatal("轮换前")
	}
	cur.Store("two")
	if call("one") != 401 || call("two") != 200 {
		t.Fatal("轮换之后旧令牌必须立刻失效")
	}
}

// ---- 签名路由 ----

func TestASignedURIGrantsAccessAndTheSandboxNeverSeesTheSignature(t *testing.T) {
	s := newSecureRig(t, ModeURI, true)
	for _, c := range []struct{ rest, want string }{
		{"", "/"},
		{"/", "/"},
		{"/api/v1/things?x=1&y=a%20b", "/api/v1/things?x=1&y=a%20b"},
		{"/a%2Fb/c", "/a%2Fb/c"},
	} {
		resp, body := s.do("GET", s.signedURI("box", c.rest, t0.Add(time.Hour)), nil, nil)
		s.expect(resp, body, 200, "secret stuff")
		if _, uri := s.last(); uri != c.want {
			t.Errorf("rest=%q: 沙箱看到 %q，想要 %q", c.rest, uri, c.want)
		}
	}
}

func TestASignedHostGrantsAccess(t *testing.T) {
	s := newSecureRig(t, ModeHeader, true)
	label, err := s.v.SignedHost("b", "box", s.port, t0.Add(time.Hour))
	if err != nil {
		t.Fatal(err)
	}
	resp, body := s.do("GET", s.srv.URL+"/a/b?c=d", nil, map[string]string{"Host": label + ".sandbox.example.com"})
	s.expect(resp, body, 200, "secret stuff")
	if _, uri := s.last(); uri != "/a/b?c=d" {
		t.Fatalf("header 模式下路径原样转发: %q", uri)
	}
	// 同一个标签放在路由头里也行。
	resp, body = s.do("GET", s.srv.URL+"/z", nil, map[string]string{"Host": "ignored-1.x", "OpenSandbox-Ingress-To": label + ".x"})
	s.expect(resp, body, 200, "secret stuff")
}

func TestExpiredAndBadSignaturesNeverReachTheSandbox(t *testing.T) {
	s := newSecureRig(t, ModeURI, true)
	good := s.signedURI("box", "/x", t0.Add(time.Hour))
	exp, sig, _ := s.v.Sign("a", "box", s.port, t0.Add(time.Hour))
	otherPort := s.srv.URL + "/box/" + fmt.Sprint(s.port+1) + "/" + exp + "/" + sig + "/x"
	for _, c := range []struct {
		name, url, want string
	}{
		{"过期", s.signedURI("box", "/x", t0.Add(-time.Second)), "access expired"},
		{"别的沙箱的签名", strings.Replace(s.signedURI("open", "/x", t0.Add(time.Hour)), "/open/", "/box/", 1), "unauthorized"},
		{"别的端口的签名", otherPort, "unauthorized"},
		{"伪造的签名", s.srv.URL + "/box/" + fmt.Sprint(s.port) + "/" + exp + "/00000000a/x", "unauthorized"},
		{"不存在的密钥", s.srv.URL + "/box/" + fmt.Sprint(s.port) + "/" + exp + "/" + sig[:8] + "z/x", "unauthorized"},
		{"延长过期时间", strings.Replace(good, "/"+exp+"/", "/zzzzzzz/", 1), "unauthorized"},
	} {
		resp, body := s.do("GET", c.url, nil, nil)
		if resp.StatusCode != 401 || !strings.Contains(string(body), c.want) {
			t.Errorf("%s: %d %q", c.name, resp.StatusCode, body)
		}
	}
	if s.hits.Load() != 0 {
		t.Fatalf("沙箱收到了 %d 个本该被拦掉的请求", s.hits.Load())
	}
}

func TestExpiryIsJudgedByTheClockAtRequestTime(t *testing.T) {
	s := newSecureRig(t, ModeURI, true)
	now := t0
	s.v.Now = func() time.Time { return now }
	link := s.signedURI("box", "/x", t0.Add(time.Minute))
	status := func() int { resp, _ := s.do("GET", link, nil, nil); return resp.StatusCode }
	if status() != 200 {
		t.Fatal("有效期内")
	}
	now = t0.Add(time.Minute)
	if status() != 200 {
		t.Fatal("过期时刻本身仍然有效")
	}
	now = t0.Add(time.Minute + time.Second)
	if status() != 401 {
		t.Fatal("过期之后必须被拒绝")
	}
}

// 路由带着签名但 ingress 没配密钥：这是运维问题（503），不是客户端的错（401）——
// 回 401 会让客户端以为"重新签一个"有用，会让故障看起来像一波攻击。
func TestASignedRouteWithoutConfiguredKeysIsOurProblemNotTheClients(t *testing.T) {
	s := newSecureRig(t, ModeURI, false)
	link := (&Verifier{Keys: s.v.Keys, Now: s.v.Now}) // 签发方有密钥，ingress 没有
	pre, _ := link.SignedPath("a", "box", s.port, t0.Add(time.Hour))
	resp, body := s.do("GET", s.srv.URL+pre+"/x", nil, nil)
	s.expect(resp, body, 503, "signature verification disabled")
	if st := s.p.Stats(); st.Misconfigured != 1 || st.Denied != 0 {
		t.Fatalf("%+v", st)
	}
	// 什么凭据都没带：和有没有配密钥无关，就是 401。
	resp, body = s.do("GET", s.uri("box", s.port, "/x"), nil, nil)
	s.expect(resp, body, 401, "credentials required")
	if s.hits.Load() != 0 {
		t.Fatal("请求不该到达沙箱")
	}
}

// 失败的响应体只有固定的几句话：不区分"密钥不存在"和"签名不对"，不带令牌，不带沙箱信息。
func TestDeniedResponsesDoNotHelpAnAttackerNarrowDown(t *testing.T) {
	s := newSecureRig(t, ModeURI, true)
	exp, sig, _ := s.v.Sign("a", "box", s.port, t0.Add(time.Hour))
	bodies := map[string]bool{}
	for _, u := range []string{
		s.srv.URL + "/box/" + fmt.Sprint(s.port) + "/" + exp + "/" + sig[:8] + "z/x", // 密钥不存在
		s.srv.URL + "/box/" + fmt.Sprint(s.port) + "/" + exp + "/" + sig[:8] + "b/x", // 密钥存在，签名不对
		s.srv.URL + "/box/" + fmt.Sprint(s.port) + "/" + exp + "/00000000a/x",        // 签名不对
	} {
		resp, body := s.do("GET", u, nil, nil)
		if resp.StatusCode != 401 {
			t.Fatalf("%s: %d", u, resp.StatusCode)
		}
		bodies[string(body)] = true
	}
	resp, body := s.do("GET", s.uri("box", s.port, "/"), nil, map[string]string{"OpenSandbox-Secure-Access": "nope"})
	if resp.StatusCode != 401 {
		t.Fatal(resp.StatusCode)
	}
	bodies[string(body)] = true
	if len(bodies) != 1 || !bodies["OpenSandbox Ingress: unauthorized\n"] {
		t.Fatalf("响应体应该完全一样: %v", bodies)
	}
}

// ---- 不要求访问控制的沙箱 ----

func TestSandboxesWithoutATokenIgnoreAccessControlEntirely(t *testing.T) {
	s := newSecureRig(t, ModeURI, false) // 连密钥都没配
	// 路径恰好长得像签名：必须作为普通路径整个转发——/1/00000000a/x 是应用自己的路径。
	for _, rest := range []string{"/1/00000000a/x", "/1/00000000a", "/x"} {
		resp, body := s.do("GET", s.uri("open", s.port, rest), nil, nil)
		s.expect(resp, body, 200, "secret stuff")
		if _, uri := s.last(); uri != rest {
			t.Errorf("沙箱看到 %q，想要原样的 %q", uri, rest)
		}
	}
	// 带了令牌头（不管对错）也只是被剥掉。
	resp, body := s.do("GET", s.uri("open", s.port, "/"), nil, map[string]string{"OpenSandbox-Secure-Access": "whatever"})
	s.expect(resp, body, 200, "secret stuff")
	if h, _ := s.last(); len(h.Values("OpenSandbox-Secure-Access")) != 0 {
		t.Fatal("令牌头要删掉，不管这个沙箱要不要访问控制")
	}
}

// 沙箱要求访问控制 + 请求用令牌头认证 + 路径恰好长得像签名：签名不是这次的凭据，那两段就是应用的路径。
func TestWithATokenHeaderSignatureShapedPathsAreStillThePathOfTheApp(t *testing.T) {
	s := newSecureRig(t, ModeURI, true)
	resp, body := s.do("GET", s.uri("box", s.port, "/1/00000000a/x"), nil, map[string]string{"OpenSandbox-Secure-Access": "tok-123"})
	s.expect(resp, body, 200, "secret stuff")
	if _, uri := s.last(); uri != "/1/00000000a/x" {
		t.Fatalf("沙箱看到 %q", uri)
	}
}

func TestSignedHostLabelsToAnOpenSandboxJustRoute(t *testing.T) {
	s := newSecureRig(t, ModeHeader, false)
	label, _ := s.v.SignedHost("a", "open", s.port, t0.Add(-time.Hour)) // 过期了也无所谓：这个沙箱不看签名
	resp, body := s.do("GET", s.srv.URL+"/p", nil, map[string]string{"Host": label + ".x"})
	s.expect(resp, body, 200, "secret stuff")
}

// ---- 顺序与并发 ----

// 判断的顺序是：路由 → 查沙箱 → 访问控制。沙箱不存在是 404，不管请求带没带凭据——
// 因为"要不要校验"取决于沙箱，而沙箱不存在时没有什么可校验的。代价是：未认证的调用者能区分"不存在"和"存在但没权限"。
// 这和上游一致；要掩盖这一点，只能让两者都回 404，那是产品决定而不是代理的细节。
func TestUnknownSandboxesAre404EvenWithoutCredentials(t *testing.T) {
	s := newSecureRig(t, ModeURI, true)
	resp, body := s.do("GET", s.uri("nobody", s.port, "/"), nil, nil)
	s.expect(resp, body, 404, "not found")
}

func TestUpgradeRequestsAreHeldToTheSameRules(t *testing.T) {
	s := newSecureRig(t, ModeURI, true)
	hdr := map[string]string{"Connection": "Upgrade", "Upgrade": "websocket", "Sec-WebSocket-Version": "13", "Sec-WebSocket-Key": "dGhlIHNhbXBsZSBub25jZQ=="}
	resp, body := s.do("GET", s.uri("box", s.port, "/ws"), nil, hdr)
	s.expect(resp, body, 401, "credentials required")
	if s.hits.Load() != 0 {
		t.Fatal("升级请求不该绕过访问控制")
	}
}

func TestConcurrentMixedTrafficIsDecidedRequestByRequest(t *testing.T) {
	s := newSecureRig(t, ModeURI, true)
	good := s.signedURI("box", "/x", t0.Add(time.Hour))
	var wg sync.WaitGroup
	var ok, denied atomic.Int64
	for i := range 16 {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for j := range 25 {
				var resp *http.Response
				switch (i + j) % 4 {
				case 0:
					resp, _ = s.do("GET", good, nil, nil)
				case 1:
					resp, _ = s.do("GET", s.uri("box", s.port, "/"), nil, map[string]string{"OpenSandbox-Secure-Access": "tok-123"})
				case 2:
					resp, _ = s.do("GET", s.uri("box", s.port, "/"), nil, map[string]string{"OpenSandbox-Secure-Access": "bad"})
				default:
					resp, _ = s.do("GET", s.uri("box", s.port, "/"), nil, nil)
				}
				if resp.StatusCode == 200 {
					ok.Add(1)
				} else if resp.StatusCode == 401 {
					denied.Add(1)
				}
			}
		}()
	}
	wg.Wait()
	if ok.Load() != 200 || denied.Load() != 200 {
		t.Fatalf("ok=%d denied=%d", ok.Load(), denied.Load())
	}
	// 沙箱收到的恰好是放行的那些——在接收方数，不是读代理的计数器。
	if s.hits.Load() != 200 {
		t.Fatalf("沙箱收到 %d 个请求，应该恰好是 200 个放行的", s.hits.Load())
	}
}
```

运行：

```bash
gofmt -l ingress/ ; go test -race -count=1 -v -run 'TheTokenHeader|NothingWithout|WrongToken|RotatedToken|ASignedURI|ASignedHost|ExpiredAnd|ExpiryIsJudged|ASignedRoute|DeniedResponses|WithoutATokenIgnore|WithATokenHeader|SignedHostLabelsTo|UnknownSandboxes|UpgradeRequests|ConcurrentMixed' ./ingress/ 2>&1 | grep -E '^(--- |ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestTheTokenHeaderGrantsAccessAndIsNotPassedOn (0.01s)
--- PASS: TestNothingWithoutCredentialsEverReachesTheSandbox (0.01s)
--- PASS: TestAWrongTokenIsNotRescuedByAValidSignature (0.00s)
--- PASS: TestARotatedTokenTakesEffectOnTheNextRequest (0.01s)
--- PASS: TestASignedURIGrantsAccessAndTheSandboxNeverSeesTheSignature (0.01s)
--- PASS: TestASignedHostGrantsAccess (0.00s)
--- PASS: TestExpiredAndBadSignaturesNeverReachTheSandbox (0.01s)
--- PASS: TestExpiryIsJudgedByTheClockAtRequestTime (0.01s)
--- PASS: TestASignedRouteWithoutConfiguredKeysIsOurProblemNotTheClients (0.00s)
--- PASS: TestDeniedResponsesDoNotHelpAnAttackerNarrowDown (0.00s)
--- PASS: TestSandboxesWithoutATokenIgnoreAccessControlEntirely (0.01s)
--- PASS: TestWithATokenHeaderSignatureShapedPathsAreStillThePathOfTheApp (0.00s)
--- PASS: TestSignedHostLabelsToAnOpenSandboxJustRoute (0.00s)
--- PASS: TestUnknownSandboxesAre404EvenWithoutCredentials (0.00s)
--- PASS: TestUpgradeRequestsAreHeldToTheSameRules (0.00s)
--- PASS: TestConcurrentMixedTrafficIsDecidedRequestByRequest (0.47s)
--- PASS: TestReadingTheTokenHeader (0.00s)
PASS
ok  	example.com/miniosb/ingress	1.629s
```

## 第 5 步：端到端

真调度器、真 kubelet、真进程。BatchSandbox 带着 `opensandbox.io/secure-access-token` 注解；ingress 配了验签密钥。三种凭据各走一遍：令牌头访问成功；没有凭据 / 令牌差一个字符 → 401（进程只会回 200，所以 401 一定是 ingress 拦的）；签名链接访问成功，路径和查询原样到达进程里；过期链接 → 401 `access expired`。同一个 ingress 上，不要求访问控制的沙箱照常工作。

夹具那边要改一行：`newStack` 里的 `Proxy` 配上 `Verifier`。

**修改 `ingress/e2e_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	px := New(Options{Mode: ModeURI, Provider: prov})
```

新：

```go
	px := New(Options{Mode: ModeURI, Provider: prov, Verifier: &Verifier{Keys: e2eKeys}})
```

**新建 `ingress/secure_e2e_test.go`**

```go
package ingress

import (
	"fmt"
	"net/http"
	"testing"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/core"
)

var e2eKeys = map[string][]byte{"k": []byte("e2e-signing-secret")}

// 带令牌的沙箱：真调度、真进程、真 ingress，三种凭据各走一遍。
func TestEndToEndASecureSandboxAcceptsOnlyItsTokenOrASignedLink(t *testing.T) {
	s := newStack(t)
	s.create("batchsandboxes", &api.Object{Metadata: api.ObjectMeta{
		Name: "vault", Namespace: "default", Annotations: map[string]string{AnnotationAccessToken: "s3cret"},
	}}, core.BatchSandboxSpec{Replicas: one(), Template: s.template()})
	s.create("batchsandboxes", &api.Object{Metadata: api.ObjectMeta{Name: "plain", Namespace: "default"}},
		core.BatchSandboxSpec{Replicas: one(), Template: s.template()})

	get := func(url string, hdr map[string]string) (int, string) {
		req, _ := http.NewRequest("GET", url, nil)
		for k, v := range hdr {
			req.Header.Set(k, v)
		}
		resp, err := http.DefaultClient.Do(req)
		if err != nil {
			t.Fatal(err)
		}
		defer resp.Body.Close()
		b := make([]byte, 512)
		n, _ := resp.Body.Read(b)
		return resp.StatusCode, string(b[:n])
	}
	vault := func() int { return s.hostPort("vault-0") }

	// 就绪之前，未认证的调用者看到的只能是 404 / 503 —— 查沙箱在访问控制之前。
	// 就绪之后，用令牌访问成功。
	eventually(t, "用令牌访问到 vault", func() bool {
		p := vault()
		if p == 0 {
			return false
		}
		code, _ := get(fmt.Sprintf("%s/vault/%d/x", s.ingress.URL, p), map[string]string{"OpenSandbox-Secure-Access": "s3cret"})
		return code == 200
	})
	p := vault()
	base := fmt.Sprintf("%s/vault/%d", s.ingress.URL, p)

	// 没有凭据 / 令牌错误：401，并且是 ingress 拦的，不是沙箱里的进程回的（进程只会回 200）。
	for name, hdr := range map[string]map[string]string{"没带": nil, "错的": {"OpenSandbox-Secure-Access": "s3cre"}} {
		if code, body := get(base+"/x", hdr); code != 401 {
			t.Errorf("%s: %d %q", name, code, body)
		}
	}

	// 签名链接：不带任何头，浏览器点一下就行。路径和查询原样到达沙箱里的进程。
	v := &Verifier{Keys: e2eKeys}
	pre, err := v.SignedPath("k", "vault", p, time.Now().Add(time.Minute))
	if err != nil {
		t.Fatal(err)
	}
	code, body := get(s.ingress.URL+pre+"/files%2Fa.txt?dl=1", nil)
	if code != 200 || body != "hello from vault-0 /files%2Fa.txt?dl=1" {
		t.Fatalf("签名链接: %d %q", code, body)
	}
	// 过期的链接。
	old, _ := v.SignedPath("k", "vault", p, time.Now().Add(-5*time.Second))
	if code, body := get(s.ingress.URL+old+"/x", nil); code != 401 || body != "OpenSandbox Ingress: access expired\n" {
		t.Fatalf("过期: %d %q", code, body)
	}

	// 不要求访问控制的沙箱，在同一个 ingress 上照常工作。
	eventually(t, "plain 可达", func() bool {
		pp := s.hostPort("plain-0")
		if pp == 0 {
			return false
		}
		code, _ := get(fmt.Sprintf("%s/plain/%d/x", s.ingress.URL, pp), nil)
		return code == 200
	})
	if st := s.proxy.Stats(); st.UpstreamErrors != 0 || st.Misconfigured != 0 {
		t.Fatalf("%+v", st)
	}
}
```

运行：

```bash
go test -race -count=3 -v -run EndToEnd ./ingress/ 2>&1 | grep -E '^(--- |ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestEndToEndASandboxIsReachableThroughIngressOnceReadyAndNotAfterDeletion (0.64s)
--- PASS: TestEndToEndAPooledSandboxIsReachableThroughIngress (0.14s)
--- PASS: TestEndToEndASecureSandboxAcceptsOnlyItsTokenOrASignedLink (0.15s)
--- PASS: TestEndToEndASandboxIsReachableThroughIngressOnceReadyAndNotAfterDeletion (0.63s)
--- PASS: TestEndToEndAPooledSandboxIsReachableThroughIngress (0.12s)
--- PASS: TestEndToEndASecureSandboxAcceptsOnlyItsTokenOrASignedLink (0.12s)
--- PASS: TestEndToEndASandboxIsReachableThroughIngressOnceReadyAndNotAfterDeletion (0.63s)
--- PASS: TestEndToEndAPooledSandboxIsReachableThroughIngress (0.10s)
--- PASS: TestEndToEndASecureSandboxAcceptsOnlyItsTokenOrASignedLink (0.13s)
PASS
ok  	example.com/miniosb/ingress	3.697s
```

## 第 6 步：压测抓到的 O.22 缺陷——代理必须是全双工的

写完这一课，照例对整个包跑 `go test -race -count=10`。O.22 的 `TestLargeBodiesStreamBothWays` 偶尔红了：8 MiB 的请求体回显，客户端只收到 32768 字节。

最容易的"修复"是调大超时、放宽断言，或者把这个测试标成 flaky。但**一个偶尔只回显一部分数据的测试，说明的是代码有问题，不是测试有问题**。根因：Go 的 HTTP/1 服务器在处理函数**第一次写响应**时就把请求体关掉——除非显式调用 `ResponseController.EnableFullDuplex()`。对普通请求没有影响（先读完请求再写响应），对"客户端边上传边收结果"的流式接口就是截断。`httputil.ReverseProxy` 自己不会打开这个开关。8 MiB 回显是否被截断，取决于第一次写响应的时候请求体读到了哪儿——所以是"偶尔"。

两处修正，各自独立：

1. **代理**在转发前打开全双工——这是真正的缺陷；
2. **测试里的上游**（也是 HTTP/1 服务器，受同一条规则约束）回显前也得打开。

然后补一个**确定性**的回归测试：客户端发一块、等回显、再发下一块。只要代理不是全双工，第二块一定丢——不再依赖时序。（从这个例子里能带走的做法：压测发现偶发失败时，先问"能不能写出一个每次都失败的版本"，写得出来说明找到了根因。）

**修改 `ingress/proxy.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	rp.ServeHTTP(w, r)
}
```

新：

```go
	// 透明代理必须允许"边读请求体、边写响应"。HTTP/1 的 Go 服务器默认在第一次写响应时就关掉请求体——
	// 对普通请求没有影响，对"客户端边上传边收结果"的流式接口就是截断。ReverseProxy 自己不会打开这个开关。
	_ = http.NewResponseController(w).EnableFullDuplex()
	rp.ServeHTTP(w, r)
}
```

**修改 `ingress/proxy_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	port := upstream(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) { io.Copy(w, r.Body) })) // 回显
```

新：

```go
	port := upstream(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		// 上游自己也是 HTTP/1 服务器，也受同一条规则约束：回显（边读边写）必须显式打开全双工。
		_ = http.NewResponseController(w).EnableFullDuplex()
		io.Copy(w, r.Body)
	})) // 回显
```

**新建 `ingress/duplex_test.go`**

```go
package ingress

import (
	"io"
	"net/http"
	"testing"
	"time"
)

// 这个测试是 `go test -race -count=10` 压出来的：O.22 的 TestLargeBodiesStreamBothWays 偶尔只收到 32768 字节。
// 根因不是那个测试写得随意，而是代理本身：Go 的 HTTP/1 服务器在处理函数第一次写响应时就关掉请求体，
// 除非显式 EnableFullDuplex。8 MiB 回显是否截断，取决于请求体读到哪儿的时候第一次写响应——所以是"偶尔"。
// 下面是确定性的版本：客户端发一块、等回显、再发下一块——只要代理不是全双工，第二块一定丢。
func TestRequestAndResponseBodiesStreamAtTheSameTime(t *testing.T) {
	port := upstream(t, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		rc := http.NewResponseController(w)
		_ = rc.EnableFullDuplex()
		buf := make([]byte, 5)
		for {
			n, err := io.ReadFull(r.Body, buf)
			if n > 0 {
				w.Write(buf[:n])
				rc.Flush()
			}
			if err != nil {
				return
			}
		}
	}))
	r := newRig(t, ModeURI)
	r.fc.at("duplex", "127.0.0.1")

	pr, pw := io.Pipe()
	defer pw.Close() // 测试失败时也要让上游的处理函数读到 EOF，否则 httptest.Server.Close 会一直等它
	req, err := http.NewRequest("POST", r.uri("duplex", port, "/"), pr)
	if err != nil {
		t.Fatal(err)
	}
	go pw.Write([]byte("ping1")) // 响应头要等第一块回显之后才会发出，所以 Do 返回之前就得有人写

	type result struct {
		resp *http.Response
		err  error
	}
	done := make(chan result, 1)
	go func() { resp, err := http.DefaultClient.Do(req); done <- result{resp, err} }()
	var resp *http.Response
	select {
	case res := <-done:
		if res.err != nil {
			t.Fatal(res.err)
		}
		resp = res.resp
	case <-time.After(5 * time.Second):
		t.Fatal("5 秒内没拿到响应头")
	}
	defer resp.Body.Close()

	readN := func(want string) {
		t.Helper()
		got := make(chan string, 1)
		go func() {
			b := make([]byte, len(want))
			n, _ := io.ReadFull(resp.Body, b)
			got <- string(b[:n])
		}()
		select {
		case s := <-got:
			if s != want {
				t.Fatalf("想要 %q，得到 %q——请求体在响应开始之后被代理关掉了", want, s)
			}
		case <-time.After(5 * time.Second):
			t.Fatalf("5 秒内没收到 %q", want)
		}
	}
	readN("ping1")
	go pw.Write([]byte("ping2"))
	readN("ping2")
	pw.Close()
	if rest, _ := io.ReadAll(resp.Body); len(rest) != 0 {
		t.Fatalf("多出来的数据: %q", rest)
	}
}
```

运行：

```bash
gofmt -l ingress/ ; go vet ./ingress/ && go test -race -count=20 -run 'LargeBodies|RequestAndResponse' ./ingress/ 2>&1 | tail -3
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/ingress	9.607s
```

## 第 7 步：命令入口

`-secure-access-keys` 或环境变量 `OPENSANDBOX_SECURE_ACCESS_KEYS`，形如 `a=BASE64,b=BASE64`。**配错了直接退出**：悄悄退化成"不验签"比起不来更危险——带签名的请求会得到 503，但没人会注意到整个签名功能一直是坏的。

**修改 `cmd/ingress/main.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	flag.Parse()

```

新：

```go
	keys := flag.String("secure-access-keys", os.Getenv("OPENSANDBOX_SECURE_ACCESS_KEYS"), "验签密钥，形如 a=BASE64,b=BASE64（key id 是一个 [0-9a-z] 字符）；不配就不接受签名路由")
	flag.Parse()

```

旧：

```go
	ctx, stop := signal
```

新：

```go
	var ver *ingress.Verifier
	if *keys != "" {
		ks, err := ingress.ParseKeys(*keys)
		if err != nil {
			log.Fatalf("-secure-access-keys: %v", err) // 配错了就别起来：悄悄退化成"不验签"比起不来更危险
		}
		ver = &ingress.Verifier{Keys: ks}
	}

	ctx, stop := signal
```

旧：

```go
Mode: m, Provider: prov, TrustForwardedFor: *trustXFF,
```

新：

```go
Mode: m, Provider: prov, TrustForwardedFor: *trustXFF, Verifier: ver,
```

运行：

```bash
go build -o /tmp/ingress-bin ./cmd/ingress && /tmp/ingress-bin -secure-access-keys='A=eA==' 2>&1 | head -3; /tmp/ingress-bin -secure-access-keys='a=!!' 2>&1 | head -3; /tmp/ingress-bin -secure-access-keys='a=eA==,a=eQ==' 2>&1 | head -3
```

你应该看到（节选，时间/数字会略有出入）：

```
2026/10/24 02:49:53 -secure-access-keys: key_id must be exactly one character of [0-9a-z], got "A"
2026/10/24 02:49:53 -secure-access-keys: decode secret for key "a": illegal base64 data at input byte 0
2026/10/24 02:49:53 -secure-access-keys: duplicate key_id "a"
```

## 第 8 步：变异验证

54 个变异，每个都拿掉一条保护，要求测试变红（必须是真正的 `--- FAIL`，编译失败不算）：

- **令牌头**：只比较前缀 / 令牌错了回退去看签名 / 空头当作没带 / 取最后一个值 / 不去空白 / 不要求访问控制的沙箱也校验 / 没带凭据也放行；
- **签名与过期**：只比前 4 位 / 不绑定端口、沙箱、过期时间 / 不管用哪把密钥 / 缺任何一个长度前缀 / 规范串少版本前缀 / 不检查过期 / 过期边界错一秒 / 宽限一分钟 / 忽略注入的时钟 / 不检查签名格式 / 没配密钥回 401 / 状态码映射错；
- **格式**：过期段前导零 / 大写 / 签名位数 / 十六进制范围 / 密钥 id 长度、字符集、重复、空密钥；
- **路由**：ID 只取第一段 / 标签不要求签名格式或合法过期段 / 签名路由不剥签名段（泄漏给沙箱）/ 丢掉后面路径的转义 / `AsPlain` 不还原；
- **代理**：访问控制不生效 / 令牌或验签器没传下去 / **令牌头转发给沙箱** / 总是（或从不）把路径当作签名形式 / 响应体带出详细原因 / 计数器 / 被拒绝的请求也算已转发；**代理不是全双工**（上一步的缺陷）。

有一个**没有变异**：`sameString` 换成 `==`。这是一个真实的缺陷（时序侧信道），但没有可靠的办法在单测里让它变红——时间特性的断言要么太慢要么不稳定。我宁愿在课里把它说清楚，也不写一个会偶尔红的测试假装守住了它。

**新建 `demo/mutate-secure.sh`**

```bash
#!/usr/bin/env bash
# 变异测试（O.23）：逐个拆掉访问控制里的保护，确认对应的测试会变红。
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

# ---- 令牌头 ----
AC='TestAccessDecisionTable|TestNothingWithoutCredentials|TestAWrongTokenIsNotRescued|TestTheTokenHeaderGrants|TestReadingTheTokenHeader'
try "令牌只比较前缀" secure.go 's/sameString(a.Header, a.Token)/strings.HasPrefix(a.Token, a.Header)/' "$AC"
try "令牌错了就回退去看签名" secure.go 's/^\t\treturn fmt.Errorf("%w: bad token", ErrUnauthorized).*$/\t\t_ = 0/' "$AC"
try "令牌头为空当作没带" secure.go 's/if len(vs) == 0 {/if len(vs) == 0 || strings.TrimSpace(vs[0]) == "" {/' "$AC"
try "令牌头取最后一个值" secure.go 's/strings.TrimSpace(vs\[0\])$/strings.TrimSpace(vs[len(vs)-1])/' "$AC"
try "令牌头值不去空白" secure.go 's/return true, strings.TrimSpace(vs\[0\])/return true, vs[0]/' 'TestReadingTheTokenHeader'
try "不要求访问控制的沙箱也校验" secure.go 's/^\tif a.Token == "" {$/\tif false {/' "$AC|TestSandboxesWithoutAToken"
try "没带任何凭据也放行" secure.go 's/return ErrSignatureRequired$/return nil/' "$AC"

# ---- 签名与过期 ----
SG='TestSignature|TestVerify|TestKeyRotation|TestAnExpired|TestAccessDecision|TestSecretAndMessage'
try "签名只比较前 4 位" secure.go 's/sameString(sig\[:8\], mac(secret, canonical(id, port, expires)))/sameString(sig[:4], mac(secret, canonical(id, port, expires))[:4])/' "$SG"
try "签名不绑定端口" secure.go 's/mac(secret, canonical(id, port, expires))/mac(secret, canonical(id, 0, expires))/' "$SG"
try "签名不绑定沙箱" secure.go 's/mac(secret, canonical(id, port, expires))/mac(secret, canonical("", port, expires))/' "$SG"
try "签名不绑定过期时间（可以自己延长）" secure.go 's/mac(secret, canonical(id, port, expires))/mac(secret, canonical(id, port, ""))/' "$SG"
try "不管签名里写的是哪把密钥，都用 a" secure.go 's/secret, ok := v.Keys\[sig\[8:\]\]/secret, ok := v.Keys["a"]/' "$SG"
try "哈希输入没有密钥长度前缀" secure.go 's/in := binary.BigEndian.AppendUint32(nil, uint32(len(secret)))/in := []byte(nil)/' "$SG"
try "哈希输入没有消息长度前缀" secure.go 's/in = binary.BigEndian.AppendUint32(in, uint32(len(canon)))/in = in/' 'TestSignatureKnownAnswers|TestSecretAndMessage'
try "规范串少了版本前缀" secure.go 's/"v1\\nshort\\n%s\\n%d\\n%s\\n"/"short\\n%s\\n%d\\n%s\\n"/' 'TestSignatureKnownAnswers'
try "不检查过期" secure.go 's/^\tif now := v.now().Unix(); now < 0 || uint64(now) > exp {$/\tif now := v.now().Unix(); false \&\& (now < 0 || uint64(now) > exp) {/' "$SG"
try "过期时刻本身已经算过期" secure.go 's/uint64(now) > exp {/uint64(now) >= exp {/' "$SG"
try "过期之后还有一分钟宽限" secure.go 's/uint64(now) > exp {/uint64(now) > exp+60 {/' "$SG"
try "忽略注入的时钟" secure.go 's/if v.Now != nil {/if false {/' "$SG"
try "不检查签名格式" secure.go 's/^\tif !ValidSignature(sig) {$/\tif false {/' 'TestVerifyNeverPanics'
try "过期段解析失败也放行" secure.go 's/^\t\treturn fmt.Errorf("%w: %v", ErrUnauthorized, err)$/\t\treturn nil/' 'TestVerifyNeverPanics'

try "没配密钥时回 401 而不是 503" secure.go 's/^\t\treturn ErrVerifierMissing$/\t\treturn ErrUnauthorized/' "$SG|TestASignedRouteWithoutConfiguredKeys"
try "状态码：没配密钥回 400" secure.go 's/case errors.Is(err, ErrVerifierMissing):$/case false:/' 'TestStatusMapping'
try "状态码：未授权回 403" secure.go 's/return http.StatusUnauthorized$/return http.StatusForbidden/' 'TestStatusMapping|TestNothingWithoutCredentials'

# ---- 格式 ----
FM='TestParseExpires|TestValidSignature|TestParseKeys|TestHalfSigned|TestPlainHostLabels'
try "过期段允许前导零" secure.go "s/if len(s) > 1 \&\& s\[0\] == '0' {/if false {/" "$FM"
try "过期段允许大写和标点" secure.go 's/if !isB36(s\[i\]) {/if !(s[i] >= 0x30 \&\& s[i] <= 0x7a) {/' "$FM"
try "签名允许 9 位以上" secure.go 's/if len(sig) != 9 {/if len(sig) < 9 {/' "$FM"
try "签名的哈希部分允许 g–z" secure.go "s/(c >= 'a' \&\& c <= 'f')/(c >= 'a' \&\& c <= 'z')/" "$FM"
try "签名的哈希部分允许大写" secure.go "s/(c >= 'a' \&\& c <= 'f')/(c >= 'a' \&\& c <= 'f') || (c >= 'A' \&\& c <= 'F')/" "$FM"
try "key id 可以不止一个字符" secure.go 's/if len(id) != 1 || !isB36(id\[0\]) {/if !isB36(id[0]) {/' "$FM"
try "key id 可以是大写和标点" secure.go 's/if len(id) != 1 || !isB36(id\[0\]) {/if len(id) != 1 {/' "$FM"
try "重复的 key id 后者覆盖前者" secure.go 's/if _, dup := out\[id\]; dup {/if false {/' "$FM"

# ---- 路由里的签名形式 ----
RT='TestSignedHostLabels|TestPlainHostLabels|TestHalfSigned|TestSignedURIRoutes|TestURIPathsThatOnlyLook|TestASignedURI|TestSandboxesWithoutAToken|TestWithATokenHeader'
try "host 标签里的 ID 只取第一段（丢掉连字符后面的）" route.go 's/id := strings.Join(parts\[:n-3\], "-")/id := parts[0]/' "$RT"
try "host 标签不要求签名格式" route.go 's/if n < 4 || !ValidSignature(parts\[n-1\]) {/if n < 4 {/' "$RT"
try "host 标签不要求过期段合法" route.go 's/if _, err := ParseExpires(parts\[n-2\]); err != nil {/if false {/' "$RT"
try "uri 签名形式不要求签名格式" route.go 's/ || !ValidSignature(sigSeg) {/ {/' "$RT"
try "uri 签名形式不要求过期段合法" route.go 's/if _, err := ParseExpires(expSeg); err != nil/if false/' "$RT"
try "签名路由转发时不剥掉签名段（泄漏给沙箱）" route.go 's/signed.Path, signed.RawPath = tailPath, nonCanonical(tailPath, tailRaw)/signed.Path, signed.RawPath = rt.Path, rt.RawPath; _, _ = tailPath, tailRaw/' "$RT"
try "签名路由丢掉后面路径的原始转义" route.go 's/signed.Path, signed.RawPath = tailPath, nonCanonical(tailPath, tailRaw)/signed.Path, signed.RawPath = tailPath, ""/' "$RT"
try "AsPlain 不还原路径" route.go 's/^\tif !r.uriSigned {$/\tif true {/' "$RT"
try "AsPlain 还原了路径却保留签名标记" route.go 's/r.Expires, r.Signature, r.uriSigned = "", "", false/r.uriSigned = false/' "$RT"

# ---- 代理 ----
PX='TestTheTokenHeaderGrants|TestNothingWithoutCredentials|TestASignedURI|TestASignedHost|TestExpired|TestExpiryIsJudged|TestASignedRouteWithout|TestDenied|TestSandboxesWithoutAToken|TestWithATokenHeader|TestUpgradeRequests|TestConcurrentMixed|TestARotatedToken|TestUnknownSandboxes'
try "访问控制不生效" proxy.go 's/if err := acc.Check(); err != nil {/if err := acc.Check(); false \&\& err != nil {/' "$PX"
try "令牌没传给判断（所有沙箱都当作不要求）" proxy.go 's/Access{Token: ep.SecureAccessToken,/Access{Token: "",/' "$PX"
try "验签器没传给判断" proxy.go 's/Verifier: p.opt.Verifier}/Verifier: nil}/' "$PX"
try "令牌头转发给沙箱" proxy.go 's/, HeaderSkipActivity, HeaderSecureAccess} {/, HeaderSkipActivity} {/' "$PX"
try "请求头里的令牌被忽略" proxy.go 's/seen, tok := secureHeader(r.Header)/seen, tok := false, ""/' "$PX"
try "任何时候都把路径当作签名形式" proxy.go 's/^\tif !(ep.SecureAccessToken != "" \&\& !seen) {$/\tif false {/' "$PX"
try "沙箱用令牌头认证时也按签名形式剥路径" proxy.go 's/^\tif !(ep.SecureAccessToken != "" \&\& !seen) {$/\tif ep.SecureAccessToken == "" {/' "$PX"
try "拒绝的响应体带出详细原因" proxy.go 's/http.Error(w, "OpenSandbox Ingress: "+msg, status)/http.Error(w, "OpenSandbox Ingress: "+err.Error()+msg[:0], status)/' "$PX"
try "没配密钥不计 Misconfigured" proxy.go 's/p.n.misconfigured.Add(1)/_ = p/' 'TestASignedRouteWithout'
try "拒绝不计 Denied" proxy.go 's/p.n.denied.Add(1)/_ = p/' 'TestNothingWithoutCredentials|TestASignedRouteWithout'
try "过期的响应不说是过期" proxy.go 's/msg = "access expired"/msg = "unauthorized"/' "$PX"
try "被拒绝的请求也算已转发" proxy.go 's/^\t\tp.accessDenied(w, route, err)$/\t\tp.n.proxied.Add(1); p.accessDenied(w, route, err)/' 'TestNothingWithoutCredentials'

# ---- 压测发现的缺陷 ----
try "代理不是全双工（响应一开始请求体就被关掉）" proxy.go 's/_ = http.NewResponseController(w).EnableFullDuplex()/_ = w/' 'TestRequestAndResponseBodiesStream'

exit $rc
```

运行：

```bash
bash demo/mutate-secure.sh 2>&1 | grep -v '^    '
```

你应该看到（节选，时间/数字会略有出入）：

```
✓ 变异被抓住: 令牌只比较前缀
✓ 变异被抓住: 令牌错了就回退去看签名
✓ 变异被抓住: 令牌头为空当作没带
✓ 变异被抓住: 令牌头取最后一个值
✓ 变异被抓住: 令牌头值不去空白
✓ 变异被抓住: 不要求访问控制的沙箱也校验
✓ 变异被抓住: 没带任何凭据也放行
✓ 变异被抓住: 签名只比较前 4 位
✓ 变异被抓住: 签名不绑定端口
✓ 变异被抓住: 签名不绑定沙箱
✓ 变异被抓住: 签名不绑定过期时间（可以自己延长）
✓ 变异被抓住: 不管签名里写的是哪把密钥，都用 a
✓ 变异被抓住: 哈希输入没有密钥长度前缀
✓ 变异被抓住: 哈希输入没有消息长度前缀
✓ 变异被抓住: 规范串少了版本前缀
✓ 变异被抓住: 不检查过期
✓ 变异被抓住: 过期时刻本身已经算过期
✓ 变异被抓住: 过期之后还有一分钟宽限
✓ 变异被抓住: 忽略注入的时钟
✓ 变异被抓住: 不检查签名格式
✓ 变异被抓住: 过期段解析失败也放行
✓ 变异被抓住: 没配密钥时回 401 而不是 503
✓ 变异被抓住: 状态码：没配密钥回 400
✓ 变异被抓住: 状态码：未授权回 403
✓ 变异被抓住: 过期段允许前导零
✓ 变异被抓住: 过期段允许大写和标点
✓ 变异被抓住: 签名允许 9 位以上
✓ 变异被抓住: 签名的哈希部分允许 g–z
✓ 变异被抓住: 签名的哈希部分允许大写
✓ 变异被抓住: key id 可以不止一个字符
✓ 变异被抓住: key id 可以是大写和标点
✓ 变异被抓住: 重复的 key id 后者覆盖前者
✓ 变异被抓住: host 标签里的 ID 只取第一段（丢掉连字符后面的）
✓ 变异被抓住: host 标签不要求签名格式
✓ 变异被抓住: host 标签不要求过期段合法
✓ 变异被抓住: uri 签名形式不要求签名格式
✓ 变异被抓住: uri 签名形式不要求过期段合法
✓ 变异被抓住: 签名路由转发时不剥掉签名段（泄漏给沙箱）
✓ 变异被抓住: 签名路由丢掉后面路径的原始转义
✓ 变异被抓住: AsPlain 不还原路径
✓ 变异被抓住: AsPlain 还原了路径却保留签名标记
✓ 变异被抓住: 访问控制不生效
✓ 变异被抓住: 令牌没传给判断（所有沙箱都当作不要求）
✓ 变异被抓住: 验签器没传给判断
✓ 变异被抓住: 令牌头转发给沙箱
✓ 变异被抓住: 请求头里的令牌被忽略
✓ 变异被抓住: 任何时候都把路径当作签名形式
✓ 变异被抓住: 沙箱用令牌头认证时也按签名形式剥路径
✓ 变异被抓住: 拒绝的响应体带出详细原因
✓ 变异被抓住: 没配密钥不计 Misconfigured
✓ 变异被抓住: 拒绝不计 Denied
✓ 变异被抓住: 过期的响应不说是过期
✓ 变异被抓住: 被拒绝的请求也算已转发
✓ 变异被抓住: 代理不是全双工（响应一开始请求体就被关掉）
```

运行：

```bash
go test -race -count=1 ./ingress/ ./kube/...
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/ingress	3.616s
?   	example.com/miniosb/kube/api	[no test files]
ok  	example.com/miniosb/kube/apiserver	1.279s
ok  	example.com/miniosb/kube/batchsandbox	16.404s
ok  	example.com/miniosb/kube/client	1.062s
ok  	example.com/miniosb/kube/controller	4.846s
ok  	example.com/miniosb/kube/core	1.049s
ok  	example.com/miniosb/kube/informer	2.113s
ok  	example.com/miniosb/kube/kubelet	20.111s
ok  	example.com/miniosb/kube/nodelifecycle	4.735s
ok  	example.com/miniosb/kube/scheduler	3.227s
ok  	example.com/miniosb/kube/workqueue	1.115s
```

## 这一课留下的缺口

1. **签发在哪儿。** `Verifier.Sign` 现在只有测试和这一课的代码在调用。真正的签发方是 server（`GET /sandboxes/{id}/endpoints/{port}?signed=true` 一类的接口）——后面的 server 课会用到它。
2. **32 位签名。** 对"短期 + 在线校验"够用，对长期有效的链接不够。想延长有效期就要加长签名。
3. **令牌只存在注解里。** 任何能 `get batchsandboxes` 的人都能读到。真实部署里应该放 Secret，或者只存哈希。
4. **404 和 401 的区别泄漏了"沙箱存在"。** 见第 3 步。
5. **没有限速。** 对同一个沙箱的错误凭据没有任何节流——32 位签名意味着在线暴力破解是**可行**的，只是慢。要么加速率限制，要么加长签名。
6. **WebSocket 只是透明隧道。** 下一课做消息级的代理：在 `101` 响应的 Body 上套一层，看得见每个 RFC 6455 帧，就能限制单条消息的大小、观察活跃度。
7. **没有活跃度和续期。** 再下一课。

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 令牌错误时回退去看签名 | “错误令牌 + 偷来的旧链接”能让两种校验互相兜底；有令牌头就只看令牌头 |
| 令牌头转发给沙箱里的应用 | 应用拿到长期凭据，可写日志或回显；转发前必须删掉 |
| 路径歧义时在解析阶段就决定 | 此时不知道沙箱是否需要访问控制；两种读法都保留，查到沙箱后选择 |
| 没配验签密钥返回 401 | 这是服务端配置问题而非客户端的错，应 503 |
| 失败信息写明“差了几位”“密钥 id 不存在” | 给攻击者探测信号；固定几句话 |
| 缓存旧令牌 | 沙箱换了令牌旧令牌仍有效；每个请求都查最新 |

## 思考题

1. （原理）为什么要有签名路由，令牌头不够吗？
2. （变形）签名里应该包含哪些字段？
3. （场景）有人说“我的链接偶尔 401”，你怎么排查？

## 艾宾浩斯复习区

**次日**：不看代码，说出令牌头与签名路由之间的 6 条边界。
**第 4 天**：手写 `Sign(key, id, port, expiry)` 与 `Verify`，并写出篡改任一字段都验证失败的测试。

- 答案要点（先自己做，再看答案）
    1. 浏览器的点链接、iframe、WebSocket 构造函数设置不了自定义头；签名路由把凭据编进 URL，并带过期时间，泄漏的代价是一个（沙箱, 端口）的一段时间，远小于长期令牌。
    2. 沙箱 ID、端口、过期时间（以及密钥 ID）；这样链接不能被改用于别的沙箱/端口，也不能延期。
    3. 先看是否过期（时钟偏差），再看是否被中间层改写了路径（编码、尾斜杠），最后看沙箱令牌是否刚被轮换。

> ⚠️
>
> **需核对**：本课签名 MAC 只取 32 位以便 URL 短（教学取舍），生产环境应使用更长 MAC；真实实现细节以官方为准。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.22 Ingress：把外部请求送进沙箱](O.22-Ingress%EF%BC%9A%E6%8A%8A%E5%A4%96%E9%83%A8%E8%AF%B7%E6%B1%82%E9%80%81%E8%BF%9B%E6%B2%99%E7%AE%B1.md)　｜　下一篇：[O.24 手写 WebSocket（RFC 6455）](O.24-%E6%89%8B%E5%86%99-WebSocket%EF%BC%88RFC-6455%EF%BC%89.md)
