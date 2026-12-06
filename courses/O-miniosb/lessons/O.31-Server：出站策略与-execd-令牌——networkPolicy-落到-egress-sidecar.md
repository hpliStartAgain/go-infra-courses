# O.31 Server：出站策略与 execd 令牌——networkPolicy 落到 egress sidecar

> 必修 ｜ 建议 240 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 240 分钟｜前置：O.10、O.30｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

回答**接线问题**：创建请求里的 `networkPolicy`，怎么变成“一个真的在执行这份策略的 egress sidecar”，以及怎么让 execd 只有属主叫得动。两条线：出站策略（调用方写、服务端规范化；注解记录 + egress 容器环境变量执行）；execd 令牌（服务端生成，注入 `EXECD_ACCESS_TOKEN`）。原则：**写了就一定被执行，做不到就明确拒绝**（没配 sidecar 是 501 不是 202；池里的沙箱没地方插 sidecar 是 400）；“合法”只由 `egress.Compile` 定义；sidecar 的令牌只在 sidecar 自己的环境里，沙箱容器环境里没有任何 `EGRESS_*`；execd 令牌与访问令牌是两层；用户环境变量不能碰服务端注入的前缀（`OPENSANDBOX_`、`EXECD_`、`EGRESS_`）。

## 为什么要有这一课（和你的工作的联系）

“策略被悄悄忽略”是安全产品最危险的失败。这一课教你把“能力是否具备”变成显式的状态码，把“谁来定义合法”收敛到唯一实现，避免两套校验漂移。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `31-o31`。
O.30 把数据面管住了：谁能碰沙箱里的服务。这一课管**反方向**：沙箱里的程序能连出去哪儿。以及守住沙箱里最危险的那个服务——execd，它能执行任何命令。

前面已经做完的零件（别在这里重做）：O.6–O.10 的 egress（策略引擎、DNS 代理、nftables 规则、sidecar）；O.1–O.5 的 execd 和它的 `X-EXECD-ACCESS-TOKEN`；O.17 的就绪探针。这一课要回答的是**接线问题**：创建请求里的 `networkPolicy`，怎么变成“一个真的在执行这份策略的 sidecar，和一个只有属主能叫得动的 execd”？

## 两条线

|  | 谁决定 | 怎么到达沙箱 | 谁来执行 |
| --- | --- | --- | --- |
| 出站策略 | 调用方写 `networkPolicy`，服务端规范化 | BatchSandbox 注解（**记录**）+ egress 容器的环境变量（**执行**） | egress sidecar（DNS 代理 + nftables） |
| execd 令牌 | 服务端生成，调用方不能指定 | 沙箱容器的环境变量 `EXECD_ACCESS_TOKEN` | execd 自己，每个请求都验 |

## 先说威胁

1. **调用方想限制自己的沙箱，却以为限制住了。** 这是最危险的一种失败：策略被悄悄忽略。所以原则是——**写了就一定被执行，做不到就明确拒绝**。服务器没配 sidecar 是 501，不是 202；池里的沙箱没有地方插 sidecar 是 400。
2. **server 认为合法、sidecar 却拒绝的策略。** 创建返回 202，然后 sidecar 启动失败，沙箱永远 Pending。所以“合法”只有一个定义：`egress.Compile` 说了算，server 不另写一套。
3. **沙箱里的程序改自己的策略。** sidecar 的管理 API 在同一台机器上，用户代码连得上。所以它有令牌，令牌只在 sidecar 自己的环境里，**沙箱容器的环境里没有任何 `EGRESS_*`**。
4. **别人叫 execd 执行命令。** 数据面可以是开放的（一个公开的网页服务），execd 不能因此敞开。execd 令牌和 O.30 的访问令牌是**两层**，不是一把：访问令牌挡在数据面，execd 令牌挡在守护进程自己。没开 `secureAccess` 的沙箱，execd 照样要令牌。
5. **用户自己指定 execd 令牌，或者覆盖 sidecar 的配置。** 用户的环境变量不能碰服务端注入的那些。原先只保留了 `OPENSANDBOX_` 前缀，但 execd 读的是 `EXECD_ACCESS_TOKEN`、egress 读的是 `EGRESS_*`——名字是它们自己定的，只保留一个前缀等于没保留。

## 几个刻意的决定

- **`networkPolicy` 省略 = 不限制；写 `{}` = 一律拒绝**（`defaultAction` 省略时是 `deny`，和 egress 的约定一致）。两者差别巨大，所以响应里**回显生效的策略**，不省略也不改写成别的样子。
- **策略在两个地方，由同一个值生成。** 注解是给 GET 读的“记录”，容器环境变量是给 sidecar 读的“执行”。两处都来自 `egress.Compile` 的输出。
- **Running 意味着策略已经生效。** sidecar 容器有就绪探针（`/healthz`，sidecar 装好规则之前不就绪），Pod 就绪要所有容器就绪，沙箱才是 Running。这是对调用方的承诺，只能靠探针兑现——测试里用真的 sidecar 和一个永远不回应的假 sidecar 各验证一次。
- **execd 令牌出现在三个地方**：沙箱容器的环境（execd 读）、注解（服务端以后读）、endpoint 响应里 **execd 端口（44772）的头**（属主问得到）以及服务端代理注入的请求头。别的端口不给：8080 上跑的是用户的应用，调用方没有理由顺手拿到一把能在沙箱里执行任何命令的钥匙。

## 第 1 步：请求模型与校验

数据模型：

- `CreateRequest.NetworkPolicy *egress.Policy`——直接用 egress 包的类型，字段名和语义不重复定义一遍。
- `Sandbox.NetworkPolicy`（读回）、`CreateResponse.NetworkPolicy`（生效的、规范化之后的）。
- `Sandbox.ExecdToken`，`json:"-"`：和 `SecureAccessToken`、`Tenant` 一样，**类型上就不能被序列化**。

校验 `validateNetworkPolicy` 只做三件事：和池模式的矛盾（400）、交给 `egress.Compile`（域名小写、CIDR 取网络地址、`defaultAction` 补全、规则条数、目标语法）、规范化之后的大小。最后一条是这一课找出来的一个洞，值得说：**策略要作为环境变量交给 sidecar，而 Linux 的单个环境变量不能超过 128 KiB**（`MAX_ARG_STRLEN`）。1000 条规则（egress 自己的条数上限）、每条一个 250 字节的长域名就是 250 KB——`execve` 返回 `E2BIG`，sidecar 起不来，沙箱永远 Pending，而这一切发生在 `POST /sandboxes` 已经返回 202 **之后**。所以规范化之后序列化的大小上限是 64 KiB，在创建时就拒绝。

另外几处小改动：

- 错误信息里带着用户写的目标。一个 20 万字符的“域名”会让 400 响应变成 20 万字符，所以截断到 300 字节。
- 保留的环境变量前缀从一个变成三个：`OPENSANDBOX_`、`EXECD_`、`EGRESS_`。（`EXECDX`、`MY_EGRESS_X` 不受影响——是前缀，不是子串。）
- `ExecdPort = 44772` 和 `HeaderExecdToken` 是控制面和 execd **各写一份**的东西。execd 加了一个 `DefaultPort` 常量，cmd/execd 的旗标默认值用它，测试把三处对照起来：漂移的后果是静默的——令牌放进没人读的头里，execd 对所有人 401。

**修改 `server/types.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go

import "time"

```

新：

```go

import (
	"time"

	"example.com/miniosb/egress"
)

```

旧：

```go
	SecureAccess *bool `json:"secureAccess,omitempty"`
}
```

新：

```go
	SecureAccess *bool `json:"secureAccess,omitempty"`
	// NetworkPolicy 是沙箱的出站策略（格式和语义由 egress 包定义，O.6–O.10）。省略 = 不限制出站。
	// 写了就一定被执行：服务端不会收下一个它没法落实的策略（不支持时是 501，而不是悄悄忽略）。
	// 写 {} 是“一律拒绝”：defaultAction 省略时是 deny。
	NetworkPolicy *egress.Policy `json:"networkPolicy,omitempty"`
}
```

旧：

```go
	// 同一件事记两份，迟早不一致。
	SecureAccess bool `json:"secureAccess,omitempty"`
}

```

新：

```go
	// 同一件事记两份，迟早不一致。
	SecureAccess bool `json:"secureAccess,omitempty"`
	// NetworkPolicy 是**生效的**（规范化之后的）出站策略：域名小写、CIDR 取网络地址、defaultAction 补全。
	NetworkPolicy *egress.Policy `json:"networkPolicy,omitempty"`
	// ExecdToken 是沙箱里 execd 的访问令牌（空 = 这个沙箱的 execd 不由服务端管理，比如池里的沙箱）。
	// json:"-"：和 SecureAccessToken 一样，它只出现在 endpoint 响应的头里和服务端代理注入的请求头里。
	ExecdToken string `json:"-"`
}

```

旧：

```go
	// SecureAccess 是**生效的**设置：调用方没写、但操作员强制开启时，这里是 true。
	SecureAccess bool `json:"secureAccess,omitempty"`
}

```

新：

```go
	// SecureAccess 是**生效的**设置：调用方没写、但操作员强制开启时，这里是 true。
	SecureAccess bool `json:"secureAccess,omitempty"`
	// NetworkPolicy 是生效的出站策略（和 GET 里的一样）：调用方不用再 GET 一次才知道自己写的东西被规范成了什么。
	NetworkPolicy *egress.Policy `json:"networkPolicy,omitempty"`
}

```

**修改 `server/validate.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
import (
	"math"
```

新：

```go
import (
	"encoding/json"
	"math"
```

旧：

```go
	"unicode/utf8"
)
```

新：

```go
	"unicode/utf8"

	"example.com/miniosb/egress"
)
```

旧：

```go
	MaxArgBytes       = 4096
	MaxImageURIBytes  = 1024
	DefaultPageSize   = 20
	MaxPageSize       = 200
	maxPage           = 999_999_999 // 9 位十进制数；乘以 MaxPageSize 仍在 int64 内
)
```

新：

```go
	MaxArgBytes       = 4096
	// MaxPolicyBytes：规范化之后的出站策略 JSON 的上限。策略会作为环境变量交给 sidecar，
	// 而 Linux 的单个环境变量不能超过 128 KiB（execve 会返回 E2BIG）——1000 条长域名规则轻易越过它。
	MaxPolicyBytes   = 64 << 10
	MaxImageURIBytes = 1024
	DefaultPageSize  = 20
	MaxPageSize      = 200
	maxPage          = 999_999_999 // 9 位十进制数；乘以 MaxPageSize 仍在 int64 内
)
```

旧：

```go
const ReservedEnvPrefix = "OPENSANDBOX_"

```

新：

```go
const ReservedEnvPrefix = "OPENSANDBOX_"

// ReservedEnvPrefixes 是用户不能设的全部环境变量前缀。execd 和 egress 读的变量名是它们自己定的
// （EXECD_ACCESS_TOKEN、EGRESS_AUTH_TOKEN……），不是 OPENSANDBOX_ 开头——只保留一个前缀，用户照样能覆盖它们。
var ReservedEnvPrefixes = []string{ReservedEnvPrefix, "EXECD_", "EGRESS_"}

```

旧：

```go
	if err := validateEnv(req.Env); err != nil {
		return err
```

新：

```go
	if err := validateEnv(req.Env); err != nil {
		return err
	}
	if err := validateNetworkPolicy(req); err != nil {
		return err
```

旧：

```go
		}
		if strings.HasPrefix(k, ReservedEnvPrefix) {
			return BadRequest(CodeInvalidParameter, "env name %q uses the reserved prefix %q (set by the server)", k, ReservedEnvPrefix)
		}
```

新：

```go
		}
		for _, p := range ReservedEnvPrefixes {
			if strings.HasPrefix(k, p) {
				return BadRequest(CodeInvalidParameter, "env name %q uses the reserved prefix %q (set by the server)", k, p)
			}
		}
```

旧：

```go
		return BadRequest(CodeInvalidParameter, "env is larger than %d bytes in total", MaxEnvBytes)
	}
	return nil
}
```

新：

```go
		return BadRequest(CodeInvalidParameter, "env is larger than %d bytes in total", MaxEnvBytes)
	}
	return nil
}

// validateNetworkPolicy 用 egress 包自己的编译器检查策略，并把请求里的策略换成规范化之后的那份。
//
// 不自己再写一套规则：server 认为合法、sidecar 却拒绝的策略，会让沙箱永远起不来（sidecar 启动失败）；
// 反过来 server 拒绝而 sidecar 接受的，是莫名其妙的 400。所以“合法”只有一个定义，就是 egress.Compile 说了算。
func validateNetworkPolicy(req *CreateRequest) error {
	if req.NetworkPolicy == nil {
		return nil
	}
	if PoolRef(req) != "" {
		// 池里的 Pod 早就在跑了，没有地方插一个 sidecar。收下就是骗人：调用方以为出站被限制了。
		return BadRequest(CodeInvalidParameter, "networkPolicy must not be set together with extensions.%s: pooled pods are already running and cannot get an egress sidecar", ExtPoolRef)
	}
	c, err := egress.Compile(*req.NetworkPolicy, egress.Options{})
	if err != nil {
		return BadRequest(CodeInvalidParameter, "networkPolicy: %s", truncate(err.Error(), 300)) // 错误里有用户写的目标，别原样回显一整本书
	}
	p := c.Policy()
	if b, _ := json.Marshal(p); len(b) > MaxPolicyBytes {
		return BadRequest(CodeInvalidParameter, "networkPolicy is larger than %d bytes after normalization", MaxPolicyBytes)
	}
	req.NetworkPolicy = &p
	return nil
}
```

**修改 `server/token.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	HeaderAPIKey = "Open-Sandbox-Api-Key"
)
```

新：

```go
	HeaderAPIKey = "Open-Sandbox-Api-Key"

	// ExecdPort 是沙箱里 execd 的端口，HeaderExecdToken 是 execd 要求的令牌头。
	// 两个都必须和 execd 一致（cmd/execd 的默认端口、execd.TokenHeader——测试里对照）。
	ExecdPort        = 44772
	HeaderExecdToken = "X-EXECD-ACCESS-TOKEN"
)
```

**修改 `execd/server.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	"example.com/miniosb/internal/httpx"
)

// TokenHeader 是访问令牌所在的请求头（与 OpenSandbox 的 execd 一致）。
```

新：

```go
	"example.com/miniosb/internal/httpx"
)

// DefaultPort 是 execd 默认监听的端口。控制面（server.ExecdPort）要知道“哪个端口是 execd”，
// 它和这里必须是同一个数——两边各写一份，测试里对照。
const DefaultPort = 44772

// TokenHeader 是访问令牌所在的请求头（与 OpenSandbox 的 execd 一致）。
```

**修改 `cmd/execd/main.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	"flag"
	"log"
```

新：

```go
	"flag"
	"fmt"
	"log"
```

旧：

```go
func main() {
	addr := flag.String("addr", ":44772", "监听地址")
	waitBind := flag.Bool("wait-bind", false, "启动后等待 POST /bind 才开始提供服务（用于预热池里的沙箱）")
```

新：

```go
func main() {
	addr := flag.String("addr", fmt.Sprintf(":%d", execd.DefaultPort), "监听地址")
	waitBind := flag.Bool("wait-bind", false, "启动后等待 POST /bind 才开始提供服务（用于预热池里的沙箱）")
```

**新建 `server/policy_test.go`**

```go
package server

import (
	"encoding/json"
	"fmt"
	"net/http"
	"reflect"
	"strings"
	"testing"

	"example.com/miniosb/egress"
	"example.com/miniosb/execd"
)

func reqWithPolicy(p *egress.Policy) CreateRequest {
	t := 3600
	return CreateRequest{
		Image: &ImageSpec{URI: "python:3.11"}, Entrypoint: []string{"python"},
		ResourceLimits: map[string]string{"cpu": "500m", "memory": "512Mi"}, Timeout: &t, NetworkPolicy: p,
	}
}

func TestValidateNetworkPolicyNormalizesWhatItAccepts(t *testing.T) {
	for _, c := range []struct {
		name string
		in   egress.Policy
		want egress.Policy
	}{
		{"空策略 = 一律拒绝", egress.Policy{}, egress.Policy{DefaultAction: "deny", Egress: []egress.Rule{}}},
		{"域名小写、CIDR 取网络地址", egress.Policy{DefaultAction: "allow", Egress: []egress.Rule{
			{Action: "deny", Target: "  Example.COM "}, {Action: "deny", Target: "10.1.2.3/8"}, {Action: "allow", Target: "*.GitHub.com"}, {Action: "deny", Target: "::ffff:1.2.3.4"},
		}}, egress.Policy{DefaultAction: "allow", Egress: []egress.Rule{
			{Action: "deny", Target: "example.com"}, {Action: "deny", Target: "10.0.0.0/8"}, {Action: "allow", Target: "*.github.com"}, {Action: "deny", Target: "1.2.3.4"},
		}}},
	} {
		t.Run(c.name, func(t *testing.T) {
			p := c.in
			r := reqWithPolicy(&p)
			if err := ValidateCreate(&r, Limits{}); err != nil {
				t.Fatal(err)
			}
			if !reflect.DeepEqual(*r.NetworkPolicy, c.want) {
				t.Fatalf("得到 %+v\n想要 %+v", *r.NetworkPolicy, c.want)
			}
		})
	}
	r := reqWithPolicy(nil)
	if err := ValidateCreate(&r, Limits{}); err != nil || r.NetworkPolicy != nil {
		t.Fatalf("没写策略就没有策略（不是“拒绝一切”）: %v %+v", err, r.NetworkPolicy)
	}
}

func TestValidateNetworkPolicyRejectsWhatTheSidecarWouldRefuse(t *testing.T) {
	long := strings.Repeat("a", 63) + "." + strings.Repeat("b", 63) + "." + strings.Repeat("c", 63) + "." + strings.Repeat("d", 60) // 252 个字符的合法域名
	many := func(n int) []egress.Rule {
		rs := make([]egress.Rule, n)
		for i := range rs {
			rs[i] = egress.Rule{Action: "allow", Target: fmt.Sprintf("h%d.example.com", i)}
		}
		return rs
	}
	big := make([]egress.Rule, 400) // 400 条，每条 250+ 字节：规则条数没超，但序列化之后超过 64 KiB
	for i := range big {
		big[i] = egress.Rule{Action: "allow", Target: fmt.Sprintf("%03d", i) + long[3:]}
	}
	for _, c := range []struct {
		name string
		p    egress.Policy
	}{
		{"defaultAction 不认识", egress.Policy{DefaultAction: "permit"}},
		{"规则动作不认识", egress.Policy{Egress: []egress.Rule{{Action: "log", Target: "a.com"}}}},
		{"目标为空", egress.Policy{Egress: []egress.Rule{{Action: "allow", Target: " "}}}},
		{"域名不合法", egress.Policy{Egress: []egress.Rule{{Action: "allow", Target: "a..com"}}}},
		{"CIDR 不合法", egress.Policy{Egress: []egress.Rule{{Action: "allow", Target: "10.0.0.0/33"}}}},
		{"通配符不合法", egress.Policy{Egress: []egress.Rule{{Action: "allow", Target: "*.*.com"}}}},
		{"规则条数超限", egress.Policy{Egress: many(1001)}},
		{"序列化之后超限", egress.Policy{Egress: big}},
	} {
		t.Run(c.name, func(t *testing.T) {
			p := c.p
			r := reqWithPolicy(&p)
			err := ValidateCreate(&r, Limits{})
			e, ok := err.(*Error)
			if !ok || e.Status != http.StatusBadRequest || e.Code != CodeInvalidParameter || !strings.HasPrefix(e.Message, "networkPolicy") {
				t.Fatalf("%v", err)
			}
		})
	}
	// 刚好 1000 条短规则是合法的，且在字节上限之内。
	p := egress.Policy{Egress: many(1000)}
	r := reqWithPolicy(&p)
	if err := ValidateCreate(&r, Limits{}); err != nil {
		t.Fatal(err)
	}
	if b, _ := json.Marshal(r.NetworkPolicy); len(b) > MaxPolicyBytes {
		t.Fatalf("%d", len(b))
	}
}

func TestValidateNetworkPolicyErrorsDoNotEchoABook(t *testing.T) {
	p := egress.Policy{Egress: []egress.Rule{{Action: "allow", Target: strings.Repeat("x", 200000) + "!"}}}
	r := reqWithPolicy(&p)
	e := ValidateCreate(&r, Limits{}).(*Error)
	if len(e.Message) > 400 {
		t.Fatalf("错误信息有 %d 字节", len(e.Message))
	}
}

func TestNetworkPolicyAndAPoolAreContradictory(t *testing.T) {
	r := CreateRequest{Extensions: map[string]string{ExtPoolRef: "warm"}, NetworkPolicy: &egress.Policy{}}
	e, ok := ValidateCreate(&r, Limits{}).(*Error)
	if !ok || e.Status != 400 || !strings.Contains(e.Message, "networkPolicy") || !strings.Contains(e.Message, ExtPoolRef) {
		t.Fatalf("%v", e)
	}
}

func TestReservedEnvNames(t *testing.T) {
	for name, want := range map[string]bool{
		"OPENSANDBOX_X": false, "EXECD_ACCESS_TOKEN": false, "EGRESS_AUTH_TOKEN": false, "EGRESS_INITIAL_POLICY": false, "EXECD_": false,
		"EXECDX": true, "MY_EGRESS_X": true, "EGRESS": true, "OPENSANDBOX": true, "PATH": true,
	} {
		r := reqWithPolicy(nil)
		r.Env = map[string]string{name: "v"}
		err := ValidateCreate(&r, Limits{})
		if (err == nil) != want {
			t.Errorf("%s: 想要通过=%v，得到 %v", name, want, err)
		}
	}
}

func TestExecdConstantsAgreeWithExecd(t *testing.T) {
	// 控制面和 execd 各写一份的东西：端口、令牌头。漂移的后果是静默的——令牌放到了没人读的头里，execd 一律 401。
	if ExecdPort != execd.DefaultPort {
		t.Fatalf("%d != %d", ExecdPort, execd.DefaultPort)
	}
	if HeaderExecdToken != execd.TokenHeader {
		t.Fatalf("%q != %q", HeaderExecdToken, execd.TokenHeader)
	}
}
```

运行：

```bash
gofmt -l server/ execd/ cmd/; go vet ./server/... ./execd/ ./cmd/... && go test -race -count=1 -run 'NetworkPolicy|ReservedEnv|ExecdConstants' -v ./server/ 2>&1 | grep -E '^(---|ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestValidateNetworkPolicyNormalizesWhatItAccepts (0.00s)
--- PASS: TestValidateNetworkPolicyRejectsWhatTheSidecarWouldRefuse (0.02s)
--- PASS: TestValidateNetworkPolicyErrorsDoNotEchoABook (0.01s)
--- PASS: TestNetworkPolicyAndAPoolAreContradictory (0.00s)
--- PASS: TestReservedEnvNames (0.00s)
--- PASS: TestExecdConstantsAgreeWithExecd (0.00s)
PASS
ok  	example.com/miniosb/server	1.056s
```

`TestValidateNetworkPolicyRejectsWhatTheSidecarWouldRefuse` 的最后一个用例值得单独看：400 条各 250 多字节的合法规则——条数远没到 1000，每条都合法，**只有字节上限能拦住它**。没有这一条，字节上限被拆掉时没有任何测试变红。

## 第 2 步：Memory 实现与契约

Memory 要做三件事：保存策略（深拷贝——调用方事后改自己的请求，沙箱里的策略不该跟着变）、读出来的也是副本（`clone()` 要复制策略，否则 `Get` 的调用方改动返回值就改动了沙箱）、给每个**非池**沙箱生成 execd 令牌。池里的 Pod 早就在跑了，环境变量定死了，服务端没有机会把令牌放进去——所以池里的沙箱**没有**服务端管理的 execd 令牌，而不是假装有一个。

拷贝时有一个细节：`Egress` 切片总是非 nil。空策略回显成 `"egress":[]`，而不是 `null`。

行为用一份跨实现的契约固定：`servertest.RunNetworkPolicyContract`。它检查：策略原样读回、没给就没有；空 egress 读回来是 `[]`；读到的是副本、请求里的策略也不被沙箱引用；策略一生不变；execd 令牌每个沙箱不同、与访问令牌不同、一生不变，**没开访问控制的沙箱也有**；池里的沙箱没有。Memory 先接一行，k8s 在第 4 步接。

**修改 `server/memory.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	"time"
)
```

新：

```go
	"time"

	"example.com/miniosb/egress"
)
```

旧：

```go
		sb.SecureAccessToken = m.newToken()
	}
```

新：

```go
		sb.SecureAccessToken = m.newToken()
	}
	sb.NetworkPolicy = clonePolicy(req.NetworkPolicy)
	if PoolRef(&req) == "" {
		// 池里的 Pod 早就在跑了，环境变量已经定死，没有机会把令牌放进去——池里的沙箱没有服务端管理的 execd 令牌。
		sb.ExecdToken = m.newToken()
	}
```

旧：

```go

func cloneTime(in *time.Time) *time.Time {
```

新：

```go

func clonePolicy(in *egress.Policy) *egress.Policy {
	if in == nil {
		return nil
	}
	c := *in
	c.Egress = append([]egress.Rule{}, in.Egress...) // 非 nil：回显成 [] 而不是 null
	return &c
}

func cloneTime(in *time.Time) *time.Time {
```

旧：

```go
	c.Platform = clonePlatform(sb.Platform)
	c.Metadata = cloneMap(sb.Metadata)
```

新：

```go
	c.Platform = clonePlatform(sb.Platform)
	c.NetworkPolicy = clonePolicy(sb.NetworkPolicy)
	c.Metadata = cloneMap(sb.Metadata)
```

**新建 `server/servertest/policy_contract.go`**

```go
package servertest

import (
	"context"
	"reflect"
	"testing"
	"time"

	"example.com/miniosb/egress"
	"example.com/miniosb/server"
)

// RunNetworkPolicyContract 是出站策略和 execd 令牌的契约。任何 Service 实现都要做到：
//   - 创建时给的策略，Get / List 读到的是同一份（调用方拿到的是规范化之后的写法，创建时就已经是了）；没给就没有；
//   - 读到的是副本：调用方改它，不影响沙箱；
//   - 策略一生不变（改 metadata、续期、状态迁移都不碰它）；
//   - 池里的沙箱不能带策略（Service 层面不强制，handler 校验——这里不测）；
//   - 每个（非池）沙箱有自己的 execd 令牌：格式同访问令牌、互不相同、与访问令牌也不同、一生不变；池里的沙箱没有。
//
// 调用方负责把 mk 造出来的 Service 配成“支持出站策略”的（k8s 实现要配 sidecar 命令）。
func RunNetworkPolicyContract(t *testing.T, mk func(t *testing.T, clk *FakeClock) (server.Service, Driver)) {
	t.Helper()
	run := func(name string, f func(t *testing.T, e *env)) {
		t.Run(name, func(t *testing.T) {
			clk := NewClock()
			svc, drv := mk(t, clk)
			f(t, &env{svc: svc, drv: drv, clock: clk, ctx: context.Background()})
		})
	}
	pol := egress.Policy{DefaultAction: "allow", Egress: []egress.Rule{
		{Action: "deny", Target: "10.0.0.0/8"}, {Action: "allow", Target: "*.example.com"},
	}}
	withPolicy := func(r *server.CreateRequest) { p := pol; r.NetworkPolicy = &p }

	run("策略原样读回，没给就没有", func(t *testing.T, e *env) {
		with := e.create(t, withPolicy)
		without := e.create(t)
		if without.NetworkPolicy != nil {
			t.Fatalf("没给策略却有策略: %+v", without.NetworkPolicy)
		}
		if with.NetworkPolicy == nil || !reflect.DeepEqual(*with.NetworkPolicy, pol) {
			t.Fatalf("创建返回: %+v", with.NetworkPolicy)
		}
		if got := e.get(t, with.ID).NetworkPolicy; got == nil || !reflect.DeepEqual(*got, pol) {
			t.Fatalf("Get: %+v", got)
		}
		items, _, err := e.svc.List(e.ctx, server.ListQuery{Page: 1, PageSize: 10})
		if err != nil || len(items) != 2 {
			t.Fatal(err, len(items))
		}
		for _, it := range items {
			if it.ID == with.ID && (it.NetworkPolicy == nil || !reflect.DeepEqual(*it.NetworkPolicy, pol)) {
				t.Fatalf("List: %+v", it.NetworkPolicy)
			}
			if it.ID == without.ID && it.NetworkPolicy != nil {
				t.Fatalf("List 里没给策略的沙箱有策略: %+v", it.NetworkPolicy)
			}
		}
	})

	run("空策略的 egress 读回来是 []，不是 null", func(t *testing.T, e *env) {
		sb := e.create(t, func(r *server.CreateRequest) {
			r.NetworkPolicy = &egress.Policy{DefaultAction: "deny", Egress: []egress.Rule{}}
		})
		got := e.get(t, sb.ID).NetworkPolicy
		if got == nil || got.Egress == nil || len(got.Egress) != 0 || got.DefaultAction != "deny" {
			t.Fatalf("%+v", got)
		}
	})

	run("读到的是副本，请求里的策略也不被沙箱引用", func(t *testing.T, e *env) {
		mine := egress.Policy{DefaultAction: pol.DefaultAction, Egress: append([]egress.Rule(nil), pol.Egress...)}
		sb := e.create(t, func(r *server.CreateRequest) { r.NetworkPolicy = &mine })
		mine.Egress[1].Target = "later.example" // 调用方事后改自己的请求
		mine.DefaultAction = "deny"
		if got := e.get(t, sb.ID).NetworkPolicy; !reflect.DeepEqual(*got, pol) {
			t.Fatalf("沙箱的策略跟着调用方的请求变了: %+v", got)
		}
		sb.NetworkPolicy.Egress[0].Target = "evil.example"
		sb.NetworkPolicy.DefaultAction = "allow"
		g := e.get(t, sb.ID)
		g.NetworkPolicy.Egress[1].Target = "evil.example"
		if got := e.get(t, sb.ID).NetworkPolicy; !reflect.DeepEqual(*got, pol) {
			t.Fatalf("调用方改动了沙箱里的策略: %+v", got)
		}
	})

	run("策略一生不变", func(t *testing.T, e *env) {
		sb := e.create(t, withPolicy)
		check := func(when string) {
			t.Helper()
			if got := e.get(t, sb.ID).NetworkPolicy; got == nil || !reflect.DeepEqual(*got, pol) {
				t.Fatalf("%s之后策略变了: %+v", when, got)
			}
		}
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

	run("execd 令牌：每个沙箱一把、互不相同、与访问令牌不同、一生不变", func(t *testing.T, e *env) {
		seen := map[string]bool{}
		for i := 0; i < 30; i++ {
			on := true
			sb := e.create(t, func(r *server.CreateRequest) { r.SecureAccess = &on })
			if !tokenRE.MatchString(sb.ExecdToken) {
				t.Fatalf("execd 令牌格式: %q", sb.ExecdToken)
			}
			if sb.ExecdToken == sb.SecureAccessToken {
				t.Fatal("execd 令牌和访问令牌是同一把：泄漏任何一个都等于泄漏两个")
			}
			if seen[sb.ExecdToken] {
				t.Fatalf("重复的 execd 令牌 %s", sb.ExecdToken)
			}
			seen[sb.ExecdToken] = true
		}
		sb := e.create(t)
		want := sb.ExecdToken
		if want == "" {
			t.Fatal("没开访问控制的沙箱也要有 execd 令牌：execd 不能因为数据面是开放的就敞开")
		}
		if err := e.drv.Settle(sb.ID); err != nil {
			t.Fatal(err)
		}
		v := "x"
		if _, err := e.svc.PatchMetadata(e.ctx, sb.ID, map[string]*string{"k": &v}); err != nil {
			t.Fatal(err)
		}
		if got := e.get(t, sb.ID).ExecdToken; got != want {
			t.Fatalf("令牌变了: %q → %q", want, got)
		}
		items, _, _ := e.svc.List(e.ctx, server.ListQuery{Page: 1, PageSize: 100})
		for _, it := range items {
			if it.ID == sb.ID && it.ExecdToken != want {
				t.Fatalf("列表里的 execd 令牌不对: %q", it.ExecdToken)
			}
		}
	})

	run("池里的沙箱没有 execd 令牌", func(t *testing.T, e *env) {
		e.drv.EnsurePool("p")
		sb, err := e.svc.Create(e.ctx, server.CreateRequest{Extensions: map[string]string{server.ExtPoolRef: "p"}})
		if err != nil {
			t.Fatal(err)
		}
		if sb.ExecdToken != "" || e.get(t, sb.ID).ExecdToken != "" {
			t.Fatalf("池里的 Pod 环境变量已经定死，服务端放不进令牌；却声称有: %q", sb.ExecdToken)
		}
	})
}
```

**修改 `server/memory_contract_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go

func TestMemoryHonoursTheSecureAccessContract(t *testing.T) {
```

新：

```go

func TestMemoryHonoursTheNetworkPolicyContract(t *testing.T) {
	servertest.RunNetworkPolicyContract(t, func(t *testing.T, clk *servertest.FakeClock) (server.Service, servertest.Driver) {
		m := server.NewMemory(server.MemoryOptions{Now: clk.Now})
		return m, memDriver{m}
	})
}

func TestMemoryHonoursTheSecureAccessContract(t *testing.T) {
```

运行：

```bash
gofmt -l server/; go vet ./server/... && go test -race -count=1 -run 'NetworkPolicyContract' -v ./server/ 2>&1 | grep -E '^(---|ok|FAIL|PASS|    ---)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestMemoryHonoursTheNetworkPolicyContract (0.01s)
    --- PASS: TestMemoryHonoursTheNetworkPolicyContract/策略原样读回，没给就没有 (0.00s)
    --- PASS: TestMemoryHonoursTheNetworkPolicyContract/空策略的_egress_读回来是_[]，不是_null (0.00s)
    --- PASS: TestMemoryHonoursTheNetworkPolicyContract/读到的是副本，请求里的策略也不被沙箱引用 (0.00s)
    --- PASS: TestMemoryHonoursTheNetworkPolicyContract/策略一生不变 (0.00s)
    --- PASS: TestMemoryHonoursTheNetworkPolicyContract/execd_令牌：每个沙箱一把、互不相同、与访问令牌不同、一生不变 (0.00s)
    --- PASS: TestMemoryHonoursTheNetworkPolicyContract/池里的沙箱没有_execd_令牌 (0.00s)
PASS
ok  	example.com/miniosb/server	1.020s
```

## 第 3 步：HTTP 层——响应里的策略，endpoint 里的令牌，代理注入

三处改动：

1. **创建响应**带回生效的 `networkPolicy`。
2. **endpoint** 经 `addExecdToken`：端口是 execd 的端口，就把 execd 令牌放进 `Headers`——普通地址和签名链接都放（签名链接替代的是 O.30 的访问令牌，替代不了 execd 令牌）。别的端口不放，`use_server_proxy` 的地址里什么令牌都没有。
3. **服务端代理**：先 `Del` 调用方带来的 execd 令牌头（不管哪个端口），只有往 execd 端口转发时才 `Set` 服务端知道的那个。这样调用方猜的令牌被顶掉，而 8080 上的应用拿不到 execd 令牌，也看不到调用方伪造的。

`policy_handler_test.go` 里最值得读的是最后一个：对同一个沙箱把读、列表、execd 端点、经代理访问 execd、改 metadata、删除，再加上带策略的创建，全部发一遍，在每个响应体、**访问日志**和**每一条审计记录序列化之后**搜索两把令牌（访问令牌、execd 令牌）——一次都不该出现。

**修改 `server/handler.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
		Platform: sb.Platform, ExpiresAt: sb.ExpiresAt, CreatedAt: sb.CreatedAt, Entrypoint: sb.Entrypoint,
		SecureAccess: sb.SecureAccessToken != "",
	})
```

新：

```go
		Platform: sb.Platform, ExpiresAt: sb.ExpiresAt, CreatedAt: sb.CreatedAt, Entrypoint: sb.Entrypoint,
		SecureAccess: sb.SecureAccessToken != "", NetworkPolicy: sb.NetworkPolicy,
	})
```

旧：

```go
			return
		}
		h.writeJSON(w, r, http.StatusOK, ep)
	default:
```

新：

```go
			return
		}
		addExecdToken(&ep, sb, port)
		h.writeJSON(w, r, http.StatusOK, ep)
	default:
```

旧：

```go
		}
		h.writeJSON(w, r, http.StatusOK, ep)
	}
}
```

新：

```go
		}
		addExecdToken(&ep, sb, port)
		h.writeJSON(w, r, http.StatusOK, ep)
	}
}

// addExecdToken：问的是 execd 的端口，就把 execd 的令牌一起给调用方。
//
// 只给 execd 的端口，别的端口不给：沙箱里 8080 上跑的是用户的应用，调用方（或者经过它的代理、日志）
// 没有理由顺手拿到一把能在沙箱里执行任何命令的钥匙。execd 令牌和访问令牌是两层：访问令牌挡在数据面（沙箱可以没有，
// 比如一个公开的网页服务），execd 令牌挡在守护进程自己——没开 secureAccess 的沙箱，execd 也不会敞开。
func addExecdToken(ep *Endpoint, sb *Sandbox, port int) {
	if port != ExecdPort || sb.ExecdToken == "" {
		return
	}
	if ep.Headers == nil {
		ep.Headers = map[string]string{}
	}
	ep.Headers[HeaderExecdToken] = sb.ExecdToken
}
```

**修改 `server/proxy.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	}
	h.opt.DataPlane.ServeHTTP(w, out)
```

新：

```go
	}
	// execd 令牌同理：调用方带来的一律不算（execd 的端口上它想猜令牌，别的端口上它想让应用以为自己是 execd），
	// 只有往 execd 端口转发时才放服务端知道的那个。
	out.Header.Del(HeaderExecdToken)
	if port == ExecdPort && sb.ExecdToken != "" {
		out.Header.Set(HeaderExecdToken, sb.ExecdToken)
	}
	h.opt.DataPlane.ServeHTTP(w, out)
```

**新建 `server/policy_handler_test.go`**

```go
package server

import (
	"encoding/json"
	"fmt"
	"strings"
	"testing"
)

const policyBody = `{"image":{"uri":"python:3.11"},"entrypoint":["python"],"resourceLimits":{"cpu":"500m","memory":"512Mi"},"timeout":3600,` +
	`"networkPolicy":{"egress":[{"action":"allow","target":" PyPI.org "},{"action":"deny","target":"10.9.8.7/8"}]}}`

const normalizedPolicy = `{"defaultAction":"deny","egress":[{"action":"allow","target":"pypi.org"},{"action":"deny","target":"10.0.0.0/8"}]}`

func policyJSON(t *testing.T, b []byte) string {
	t.Helper()
	var m struct {
		NetworkPolicy json.RawMessage `json:"networkPolicy"`
	}
	if err := json.Unmarshal(b, &m); err != nil {
		t.Fatal(err)
	}
	return string(m.NetworkPolicy)
}

func TestCreateEchoesTheNormalizedPolicyAndReadsItBack(t *testing.T) {
	g := newRig(t)
	st, _, b := g.do("POST", "/sandboxes", policyBody)
	if st != 202 || policyJSON(t, b) != normalizedPolicy {
		t.Fatalf("创建响应里要有生效的（规范化之后的）策略: %d %s", st, b)
	}
	var cr CreateResponse
	_ = json.Unmarshal(b, &cr)
	st, _, b = g.do("GET", "/sandboxes/"+cr.ID, "")
	if st != 200 || policyJSON(t, b) != normalizedPolicy {
		t.Fatalf("GET: %d %s", st, b)
	}
	st, _, b = g.do("GET", "/sandboxes", "")
	var lr struct{ Items []json.RawMessage }
	_ = json.Unmarshal(b, &lr)
	if st != 200 || len(lr.Items) != 1 || policyJSON(t, lr.Items[0]) != normalizedPolicy {
		t.Fatalf("列表: %d %s", st, b)
	}
	// 没写策略 = 响应里根本没有这个字段（不是 null，更不是“拒绝一切”）。
	cr2 := g.createOK(okBody)
	_, _, b = g.do("GET", "/sandboxes/"+cr2.ID, "")
	if strings.Contains(string(b), "networkPolicy") {
		t.Fatalf("%s", b)
	}
	// 显式的 null 等于没写。
	st, _, b = g.do("POST", "/sandboxes", strings.Replace(okBody, `"timeout":3600`, `"timeout":3600,"networkPolicy":null`, 1))
	if st != 202 || strings.Contains(string(b), "networkPolicy") {
		t.Fatalf("%d %s", st, b)
	}
}

func TestInvalidPoliciesAreRejectedBeforeAnythingIsCreated(t *testing.T) {
	g := newRig(t)
	for _, c := range []struct{ name, policy, code string }{
		{"动作不认识", `{"egress":[{"action":"log","target":"a.com"}]}`, CodeInvalidParameter},
		{"目标不合法", `{"egress":[{"action":"allow","target":"a..b"}]}`, CodeInvalidParameter},
		{"CIDR 越界", `{"egress":[{"action":"allow","target":"10.0.0.0/40"}]}`, CodeInvalidParameter},
		{"未知字段（拼错的 egress）", `{"egres":[]}`, CodeInvalidRequest},
		{"规则里的未知字段", `{"egress":[{"action":"allow","target":"a.com","port":443}]}`, CodeInvalidRequest},
		{"策略是数组", `[]`, CodeInvalidRequest},
	} {
		body := strings.Replace(okBody, `"timeout":3600`, `"timeout":3600,"networkPolicy":`+c.policy, 1)
		st, _, b := g.do("POST", "/sandboxes", body)
		if st != 400 || parseErr(t, b).Code != c.code {
			t.Errorf("%s: %d %s", c.name, st, b)
		}
	}
	if n := g.mem.Len(); n != 0 {
		t.Fatalf("被拒绝的请求创建了 %d 个沙箱", n)
	}
}

func TestEnvThatCollidesWithTheInjectedOnesIsRejected(t *testing.T) {
	g := newRig(t)
	for _, name := range []string{"EXECD_ACCESS_TOKEN", "EGRESS_AUTH_TOKEN", "OPENSANDBOX_X"} {
		body := strings.Replace(okBody, `"timeout":3600`, fmt.Sprintf(`"timeout":3600,"env":{%q:"mine"}`, name), 1)
		if st, _, b := g.do("POST", "/sandboxes", body); st != 400 || strings.Contains(string(b), "mine") {
			t.Errorf("%s: %d %s", name, st, b)
		}
	}
}

// execdToken 读出沙箱的 execd 令牌（它不在任何 JSON 里，只能从实现里取）。
func (g *rig) execdToken(id string) string {
	g.mem.mu.Lock()
	defer g.mem.mu.Unlock()
	return g.mem.items[id].sb.ExecdToken
}

func TestEndpointGivesTheExecdTokenOnlyForTheExecdPortAndOnlyToTheOwner(t *testing.T) {
	for _, mode := range []RouteMode{RouteHeader, RouteWildcard, RouteURI} {
		t.Run(string(mode), func(t *testing.T) {
			g, _ := secured(t, func(o *Options) { o.RouteMode, o.DataPlane = mode, &capture{} })
			sec, secTok := g.mkSandbox("key-a", true)
			plain, _ := g.mkSandbox("key-a", false)
			for _, id := range []string{sec, plain} {
				want := g.execdToken(id)
				if want == "" {
					t.Fatal("沙箱没有 execd 令牌")
				}
				st, ep, b := g.endpoint("key-a", id, ExecdPort, "")
				if st != 200 || ep.Headers[HeaderExecdToken] != want {
					t.Fatalf("execd 端口要带 execd 令牌（没开访问控制的沙箱也一样）: %d %s", st, b)
				}
				st, ep, b = g.endpoint("key-a", id, 8080, "")
				if _, has := ep.Headers[HeaderExecdToken]; st != 200 || has || strings.Contains(string(b), want) {
					t.Fatalf("别的端口不给 execd 令牌: %d %s", st, b)
				}
				// 别的租户：404，响应里没有令牌。
				if st, _, b = g.endpoint("key-b", id, ExecdPort, ""); st != 404 || strings.Contains(string(b), want) {
					t.Fatalf("%d %s", st, b)
				}
			}
			// 两层令牌互不替代：execd 端口上，要求访问控制的沙箱两个头都有；而且是两把不同的令牌。
			_, ep, _ := g.endpoint("key-a", sec, ExecdPort, "")
			if ep.Headers[HeaderSecureAccess] != secTok || ep.Headers[HeaderExecdToken] == secTok {
				t.Fatalf("%v", ep.Headers)
			}
			// 签名链接：链接本身替代访问令牌，但替代不了 execd 令牌。
			st, signed, b := g.endpoint("key-a", sec, ExecdPort, fmt.Sprintf("?expires=%d", g.clk.Now().Unix()+60))
			if st != 200 || signed.Headers[HeaderExecdToken] != g.execdToken(sec) || strings.Contains(string(b), secTok) {
				t.Fatalf("签名链接也要带 execd 令牌: %d %s", st, b)
			}
			if _, has := signed.Headers[HeaderSecureAccess]; has {
				t.Fatalf("签名链接里不该有访问令牌: %v", signed.Headers)
			}
			st, signed, b = g.endpoint("key-a", sec, 8080, fmt.Sprintf("?expires=%d", g.clk.Now().Unix()+60))
			if _, has := signed.Headers[HeaderExecdToken]; st != 200 || has {
				t.Fatalf("%d %s", st, b)
			}
			// 服务端代理的地址里什么令牌都没有：令牌由服务端在转发时放。
			st, _, b = g.endpoint("key-a", sec, ExecdPort, "?use_server_proxy=true")
			if st != 200 || strings.Contains(string(b), g.execdToken(sec)) || strings.Contains(string(b), HeaderExecdToken) {
				t.Fatalf("%d %s", st, b)
			}
		})
	}
}

func TestPooledSandboxesHaveNoExecdToken(t *testing.T) {
	g, _ := secured(t)
	st, _, b := g.do("POST", "/sandboxes", `{"extensions":{"poolRef":"warm"}}`, keyHdr("key-a")...)
	var cr CreateResponse
	_ = json.Unmarshal(b, &cr)
	if st != 202 {
		t.Fatalf("%d %s", st, b)
	}
	_ = g.mem.Settle(cr.ID)
	st, ep, b := g.endpoint("key-a", cr.ID, ExecdPort, "")
	if _, has := ep.Headers[HeaderExecdToken]; st != 200 || has {
		t.Fatalf("池里的 Pod 的 execd 令牌不归服务端管，不能假装有: %d %s", st, b)
	}
}

func TestServerProxyPutsTheExecdTokenOnTheExecdPortOnly(t *testing.T) {
	g, cap, _ := proxied(t)
	id, _ := g.mkSandbox("key-a", true)
	tok := g.execdToken(id)

	// execd 端口：调用方不带，服务端放；调用方带了（猜的），被顶掉。
	g.do("GET", fmt.Sprintf("/sandboxes/%s/proxy/%d/command", id, ExecdPort), "", keyHdr("key-a")...)
	if v := cap.last().Header.Values(HeaderExecdToken); len(v) != 1 || v[0] != tok {
		t.Fatalf("没带时服务端要放令牌: %v", v)
	}
	g.do("GET", fmt.Sprintf("/sandboxes/%s/proxy/%d/command", id, ExecdPort), "", append(keyHdr("key-a"), HeaderExecdToken, "guess", "X-Execd-Access-Token", "guess2")...)
	if v := cap.last().Header.Values(HeaderExecdToken); len(v) != 1 || v[0] != tok {
		t.Fatalf("调用方带来的要被顶掉: %v", v)
	}
	// 别的端口：令牌头一律删掉，沙箱里的应用拿不到 execd 令牌，也看不到调用方伪造的。
	g.do("GET", "/sandboxes/"+id+"/proxy/8080/x", "", append(keyHdr("key-a"), HeaderExecdToken, tok)...)
	if v := cap.last().Header.Values(HeaderExecdToken); len(v) != 0 {
		t.Fatalf("别的端口不该有 execd 令牌头: %v", v)
	}
	// 访问令牌的处理没被影响。
	if cap.last().Header.Get(HeaderSecureAccess) != g.mem.items[id].sb.SecureAccessToken {
		t.Fatal("访问令牌没放")
	}
}

func TestNoSecretTokenOfEitherKindIsInAnyJSONLogOrAuditRecord(t *testing.T) {
	g, _, al := proxied(t)
	id, acc := g.mkSandbox("key-a", true)
	exe := g.execdToken(id)
	var all []string
	for _, c := range []struct{ method, path, body string }{
		{"GET", "/sandboxes/" + id, ""},
		{"GET", "/sandboxes", ""},
		{"GET", fmt.Sprintf("/sandboxes/%s/endpoints/%d?use_server_proxy=true", id, ExecdPort), ""},
		{"GET", fmt.Sprintf("/sandboxes/%s/proxy/%d/x", id, ExecdPort), ""},
		{"PATCH", "/sandboxes/" + id + "/metadata", `{"k":"v"}`},
		{"DELETE", "/sandboxes/" + id, ""},
	} {
		st, h, b := g.do(c.method, c.path, c.body, keyHdr("key-a")...)
		all = append(all, fmt.Sprintf("%d %v %s", st, h, b))
	}
	st, _, b := g.do("POST", "/sandboxes", policyBody, keyHdr("key-a")...)
	all = append(all, fmt.Sprintf("%d %s", st, b))
	if st != 202 {
		t.Fatalf("%d %s", st, b)
	}
	for _, out := range all {
		if strings.Contains(out, exe) || strings.Contains(out, acc) {
			t.Fatalf("令牌出现在响应里: %s", out)
		}
	}
	if strings.Contains(g.log.String(), exe) || strings.Contains(g.log.String(), acc) {
		t.Fatalf("令牌出现在访问日志里:\n%s", g.log.String())
	}
	for _, e := range al.all() {
		if b, _ := json.Marshal(e); strings.Contains(string(b), exe) || strings.Contains(string(b), acc) {
			t.Fatalf("令牌出现在审计里: %s", b)
		}
	}
}
```

运行：

```bash
gofmt -l server/; go vet ./server/ && go test -race -count=1 -v ./server/ 2>&1 | grep -E '^(--- (PASS|FAIL).*(Echoes|InvalidPolicies|EnvThatCollides|EndpointGivesTheExecd|Pooled|ServerProxyPutsTheExecd|NoSecretToken)|ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestCreateEchoesTheNormalizedPolicyAndReadsItBack (0.01s)
--- PASS: TestInvalidPoliciesAreRejectedBeforeAnythingIsCreated (0.01s)
--- PASS: TestEnvThatCollidesWithTheInjectedOnesIsRejected (0.00s)
--- PASS: TestEndpointGivesTheExecdTokenOnlyForTheExecdPortAndOnlyToTheOwner (0.02s)
--- PASS: TestPooledSandboxesHaveNoExecdToken (0.00s)
--- PASS: TestServerProxyPutsTheExecdTokenOnTheExecdPortOnly (0.00s)
--- PASS: TestNoSecretTokenOfEitherKindIsInAnyJSONLogOrAuditRecord (0.01s)
PASS
ok  	example.com/miniosb/server	1.570s
```

## 第 4 步：Kubernetes 实现——sidecar 容器

`Build` 保留原来的签名，变成 `BuildWith(…, BuildOptions)` 的薄包装：令牌和 sidecar 配置不来自请求，是服务端生成/运维配置的，不该塞进 `CreateRequest`。

`BuildWith` 的行为：

- 有 `networkPolicy` 却没有 sidecar 配置 → **501**，不是悄悄忽略。
- **第二道防线**：handler 已经校验、规范化过，但 `Build` 的调用方不一定经过 handler，所以进 Pod 的永远是 `egress.Compile` 的输出。
- 注解 `opensandbox.io/network-policy` 记规范化的 JSON；Pod 多一个 `egress` 容器。
- 沙箱容器的环境里加 `EXECD_ACCESS_TOKEN`，注解 `opensandbox.io/execd-token` 记同一个值。写在用户的变量**之后**——同名则服务端赢（校验本来就不让同名，这里是第二道）。池模式没有模板，也就没有地方放，注解也**不写**——不记一个根本没放进去的令牌。

`egressContainer` 的三个决定：

- **策略和令牌走环境变量，不走命令行参数**：参数会出现在进程列表里（`ps`、`/proc/*/cmdline`）。
- **管理 API 监听命名端口**：没有网络命名空间，所有 Pod 共享宿主机端口，端口号由 kubelet 分配并通过 `$(PORT_EGRESS_API)` 告诉进程。（这也是为什么策略 JSON 里不能有 `$(`——环境变量值会被 kubelet 展开；校验过的目标里不可能出现这个字符，测试里仍然断言了。）
- **就绪探针指向 `/healthz`**。
- 服务端的三个变量（策略、令牌、监听地址）**最后写**，运维配置（`Options.EgressEnv`）盖不掉它们；`New` 在启动时就拒绝在 `EgressEnv` 里设这三个变量——配置错误应该在启动时发现，而不是在第一个带策略的请求上。

`Service.Create` 生成两把令牌（execd、egress 管理令牌），以及原有的访问令牌。`TestCreateKeepsEachTokenWhereItBelongs` 数它们在存进 apiserver 的对象里出现的次数：execd 令牌 2 次（注解 + 沙箱容器环境）、访问令牌 1 次（注解，ingress 读）、egress 管理令牌 **1 次**（只在 sidecar 的环境里）。多一次就是泄漏到了不该去的地方。

**修改 `server/k8s/mapping.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go

	"example.com/miniosb/kube/api"
```

新：

```go

	"example.com/miniosb/egress"
	"example.com/miniosb/kube/api"
```

旧：

```go
	AnnSecureToken = "opensandbox.io/secure-access-token"
	// AnnRenewExtend 是 O.26 里 ingress 读的那个注解。这里的字符串必须和 ingress.AnnotationRenewExtend 完全一致——测试里对照。
```

新：

```go
	AnnSecureToken = "opensandbox.io/secure-access-token"
	// AnnNetworkPolicy 是规范化之后的出站策略（JSON）。真正执行它的是 egress 容器——策略同时在两个地方：
	// 这里是“记录”（GET 读它），容器的环境变量是“执行”（sidecar 读它）。两处在 Build 里由同一个值生成。
	AnnNetworkPolicy = "opensandbox.io/network-policy"
	// AnnExecdToken 是沙箱里 execd 的访问令牌，明文——和 AnnSecureToken 同一个缺口。
	AnnExecdToken = "opensandbox.io/execd-token"
	// AnnRenewExtend 是 O.26 里 ingress 读的那个注解。这里的字符串必须和 ingress.AnnotationRenewExtend 完全一致——测试里对照。
```

旧：

```go
	ContainerName = "sandbox"

```

新：

```go
	ContainerName = "sandbox"
	// EgressContainerName 是出站控制 sidecar 容器的名字，EgressPortName 是它的管理 API 的命名端口。
	EgressContainerName = "egress"
	EgressPortName      = "egress-api"
	egressAPIPort       = 18080

	// 服务端写进 sidecar 环境的变量。这三个由服务端定，运维配置（Options.EgressEnv）不能覆盖。
	EnvEgressPolicy = "EGRESS_INITIAL_POLICY"
	EnvEgressToken  = "EGRESS_AUTH_TOKEN"
	EnvEgressAPI    = "EGRESS_API_ADDR"
	// EnvExecdToken 是 execd 读令牌的环境变量（cmd/execd）。
	EnvExecdToken = "EXECD_ACCESS_TOKEN"

```

旧：

```go
func Build(req server.CreateRequest, id, namespace string, now time.Time) (*api.Object, error) {
	ann := map[string]string{}
	if req.Image != nil {
```

新：

```go
func Build(req server.CreateRequest, id, namespace string, now time.Time) (*api.Object, error) {
	return BuildWith(req, id, namespace, now, BuildOptions{})
}

// EgressSidecar 描述要加进 Pod 的出站控制容器。
type EgressSidecar struct {
	Command []string          // sidecar 的 argv（运维配置）
	Env     map[string]string // 运维配置的环境变量（上游 DNS、模式、永久拒绝的目标……）
	Token   string            // 管理 API 的令牌，只放在这个容器的环境里
}

// BuildOptions 是 Build 需要、但不来自请求的东西：服务端生成的令牌、运维配置的 sidecar。
type BuildOptions struct {
	ExecdToken string         // 非空：注入沙箱容器的环境，并记在注解里
	Egress     *EgressSidecar // 请求里有 networkPolicy 时必须给
}

// BuildWith 是 Build 的完整形式。
func BuildWith(req server.CreateRequest, id, namespace string, now time.Time, bo BuildOptions) (*api.Object, error) {
	ann := map[string]string{}
	var policy *egress.Policy
	if req.NetworkPolicy != nil {
		if bo.Egress == nil {
			// 收下一个没人执行的出站策略，比拒绝它危险得多：调用方会以为沙箱是被限制住的。
			return nil, &server.Error{Status: 501, Code: server.CodeNotSupported, Message: "networkPolicy is not supported: this server has no egress sidecar configured"}
		}
		if server.PoolRef(&req) != "" {
			return nil, server.BadRequest(server.CodeInvalidParameter, "networkPolicy must not be set together with extensions.%s", server.ExtPoolRef)
		}
		// 第二道防线：handler 已经校验、规范化过了，但 Build 的调用方不一定经过 handler。进 Pod 的永远是 Compile 的输出。
		c, err := egress.Compile(*req.NetworkPolicy, egress.Options{})
		if err != nil {
			return nil, server.BadRequest(server.CodeInvalidParameter, "networkPolicy: %v", err)
		}
		p := c.Policy()
		policy = &p
		s, err := annotation(p)
		if err != nil {
			return nil, err
		}
		ann[AnnNetworkPolicy] = s
	}
	if req.Image != nil {
```

旧：

```go
		}
		ps := core.PodSpec{Containers: []core.Container{c}, RestartPolicy: core.RestartNever}
		if p := req.Platform; p != nil {
```

新：

```go
		}
		if bo.ExecdToken != "" {
			if c.Env == nil {
				c.Env = map[string]string{}
			}
			c.Env[EnvExecdToken] = bo.ExecdToken // 在用户的变量之后写：同名的话服务端的赢（校验本来就不让同名）
			ann[AnnExecdToken] = bo.ExecdToken
		}
		ps := core.PodSpec{Containers: []core.Container{c}, RestartPolicy: core.RestartNever}
		if policy != nil {
			sc, err := egressContainer(*policy, bo.Egress)
			if err != nil {
				return nil, err
			}
			ps.Containers = append(ps.Containers, sc)
		}
		if p := req.Platform; p != nil {
```

旧：

```go
		Spec: raw,
	}, nil
```

新：

```go
		Spec: raw,
	}, nil
}

// egressContainer 生成 sidecar 容器。三件事决定了它的样子：
//
//   - 策略和令牌走环境变量，不走命令行参数：参数会出现在进程列表里（ps、/proc/*/cmdline），环境变量只有同用户和 root 读得到。
//   - 管理 API 监听一个**命名端口**：没有网络命名空间，所有 Pod 共享宿主机端口，端口号由 kubelet 分配，
//     通过 $(PORT_EGRESS_API) 告诉进程。
//   - 就绪探针指向 /healthz：sidecar 把规则装好之前它不就绪，Pod 就不就绪，沙箱就不会是 Running。
//     （“Running 的沙箱，策略一定已经生效”——这是我们对调用方的承诺，只能靠就绪探针兑现。）
func egressContainer(p egress.Policy, sc *EgressSidecar) (core.Container, error) {
	if len(sc.Command) == 0 || sc.Command[0] == "" {
		return core.Container{}, &server.Error{Status: 501, Code: server.CodeNotSupported, Message: "networkPolicy is not supported: this server has no egress sidecar configured"}
	}
	pj, err := json.Marshal(p)
	if err != nil {
		return core.Container{}, err
	}
	if len(pj) > server.MaxPolicyBytes {
		return core.Container{}, server.BadRequest(server.CodeInvalidParameter, "networkPolicy is larger than %d bytes after normalization", server.MaxPolicyBytes)
	}
	env := map[string]string{}
	for k, v := range sc.Env {
		env[k] = v
	}
	env[EnvEgressPolicy] = string(pj) // 服务端的三个变量最后写，运维配置盖不掉它们
	env[EnvEgressToken] = sc.Token
	env[EnvEgressAPI] = ":$(PORT_EGRESS_API)"
	return core.Container{
		Name:           EgressContainerName,
		Command:        append([]string(nil), sc.Command...),
		Env:            env,
		Ports:          []core.ContainerPort{{Name: EgressPortName, ContainerPort: egressAPIPort}},
		ReadinessProbe: &core.Probe{HTTPGet: &core.HTTPGetAction{Port: EgressPortName, Path: "/healthz"}},
	}, nil
```

旧：

```go
	sb.SecureAccessToken = ann[AnnSecureToken]
	var img server.ImageSpec
```

新：

```go
	sb.SecureAccessToken = ann[AnnSecureToken]
	sb.ExecdToken = ann[AnnExecdToken]
	var np egress.Policy
	if json.Unmarshal([]byte(ann[AnnNetworkPolicy]), &np) == nil && np.DefaultAction != "" {
		np.Egress = append([]egress.Rule{}, np.Egress...)
		sb.NetworkPolicy = &np
	}
	var img server.ImageSpec
```

**修改 `server/k8s/service.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	NewID     func() string    // 默认随机 UUID v4
	NewToken  func() string    // 访问令牌的生成器，默认 server.NewAccessToken
	// RequestTimeout 是一次 API 调用（包括重试）的总时限，默认 10 秒。
```

新：

```go
	NewID     func() string    // 默认随机 UUID v4
	NewToken  func() string    // 令牌（访问令牌、execd 令牌、egress 管理令牌）的生成器，默认 server.NewAccessToken
	// EgressCommand 是出站控制 sidecar 的 argv。空 = 这个服务器不支持 networkPolicy：带策略的创建请求会得到 501。
	EgressCommand []string
	// EgressEnv 是运维给 sidecar 的环境变量（模式、上游 DNS、永久拒绝的目标……）。
	// 策略、管理令牌、管理端口三个变量由服务端定，写在这里是配置错误。
	EgressEnv map[string]string
	// RequestTimeout 是一次 API 调用（包括重试）的总时限，默认 10 秒。
```

旧：

```go
		opt.RequestTimeout = 10 * time.Second
	}
```

新：

```go
		opt.RequestTimeout = 10 * time.Second
	}
	if len(opt.EgressCommand) > 0 && opt.EgressCommand[0] == "" {
		return nil, errors.New("k8s: EgressCommand[0] is empty")
	}
	for _, k := range []string{EnvEgressPolicy, EnvEgressToken, EnvEgressAPI} {
		if _, ok := opt.EgressEnv[k]; ok {
			return nil, fmt.Errorf("k8s: EgressEnv must not set %s: the server sets it", k)
		}
	}
```

旧：

```go
	id := s.opt.NewID()
	obj, err := Build(req, id, s.opt.Namespace, s.opt.Now())
	if err != nil {
```

新：

```go
	id := s.opt.NewID()
	var bo BuildOptions
	if server.PoolRef(&req) == "" {
		bo.ExecdToken = s.opt.NewToken() // 池里的 Pod 早已启动，环境变量定死了，放不进去
	}
	if req.NetworkPolicy != nil && len(s.opt.EgressCommand) > 0 {
		bo.Egress = &EgressSidecar{Command: s.opt.EgressCommand, Env: s.opt.EgressEnv, Token: s.opt.NewToken()}
	}
	obj, err := BuildWith(req, id, s.opt.Namespace, s.opt.Now(), bo) // 有策略却没有 sidecar 配置：这里返回 501
	if err != nil {
```

**新建 `server/k8s/policy_test.go`**

```go
package k8s

import (
	"encoding/json"
	"fmt"
	"net/http"
	"reflect"
	"strings"
	"sync/atomic"
	"testing"
	"time"

	"example.com/miniosb/egress"
	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/server"
	"example.com/miniosb/server/servertest"
)

var (
	rawPolicy  = egress.Policy{Egress: []egress.Rule{{Action: "allow", Target: " PyPI.org "}, {Action: "deny", Target: "10.9.8.7/8"}}}
	normalized = `{"defaultAction":"deny","egress":[{"action":"allow","target":"pypi.org"},{"action":"deny","target":"10.0.0.0/8"}]}`
	sidecar    = &EgressSidecar{Command: []string{"/bin/egress", "-x"}, Env: map[string]string{"EGRESS_MODE": "dns", "EGRESS_UPSTREAM": "10.0.0.2:53"}, Token: "egress-tok"}
)

func podSpecOf(t *testing.T, o *api.Object) core.PodSpec {
	t.Helper()
	s := spec(t, o)
	if s.Template == nil {
		t.Fatal("没有 Pod 模板")
	}
	return s.Template.Spec
}

func TestBuildAddsTheEgressSidecarWithTheNormalizedPolicy(t *testing.T) {
	req := servertest.ValidRequest()
	p := rawPolicy
	req.NetworkPolicy = &p // 没经过 handler：Build 自己规范化
	o, err := BuildWith(req, "x1", "default", time.Now(), BuildOptions{ExecdToken: "exe-tok", Egress: sidecar})
	if err != nil {
		t.Fatal(err)
	}
	if o.Metadata.Annotations[AnnNetworkPolicy] != normalized {
		t.Fatalf("注解: %s", o.Metadata.Annotations[AnnNetworkPolicy])
	}
	ps := podSpecOf(t, o)
	if len(ps.Containers) != 2 || ps.Containers[0].Name != ContainerName || ps.Containers[1].Name != EgressContainerName {
		t.Fatalf("容器: %+v", ps.Containers)
	}
	main, sc := ps.Containers[0], ps.Containers[1]
	if !reflect.DeepEqual(sc.Command, []string{"/bin/egress", "-x"}) {
		t.Fatalf("%v", sc.Command)
	}
	// 记录和执行是同一个值。
	if sc.Env[EnvEgressPolicy] != o.Metadata.Annotations[AnnNetworkPolicy] || sc.Env[EnvEgressToken] != "egress-tok" || sc.Env[EnvEgressAPI] != ":$(PORT_EGRESS_API)" {
		t.Fatalf("%v", sc.Env)
	}
	if sc.Env["EGRESS_MODE"] != "dns" || sc.Env["EGRESS_UPSTREAM"] != "10.0.0.2:53" {
		t.Fatalf("运维配置丢了: %v", sc.Env)
	}
	// 策略交给 kubelet 的环境变量展开：里面不能有 $(…)，否则会被改写。
	if strings.Contains(sc.Env[EnvEgressPolicy], "$(") {
		t.Fatal("策略里有 $(")
	}
	if len(sc.Ports) != 1 || sc.Ports[0].Name != EgressPortName {
		t.Fatalf("%+v", sc.Ports)
	}
	// 就绪探针：sidecar 起来之前，沙箱不是 Running。
	if sc.ReadinessProbe == nil || sc.ReadinessProbe.HTTPGet == nil || sc.ReadinessProbe.HTTPGet.Port != EgressPortName || sc.ReadinessProbe.HTTPGet.Path != "/healthz" {
		t.Fatalf("%+v", sc.ReadinessProbe)
	}
	// 沙箱容器：有 execd 令牌，没有任何 EGRESS_*（管理令牌只在 sidecar 里）。
	if main.Env[EnvExecdToken] != "exe-tok" || o.Metadata.Annotations[AnnExecdToken] != "exe-tok" {
		t.Fatalf("%v", main.Env)
	}
	for k, v := range main.Env {
		if strings.HasPrefix(k, "EGRESS_") || strings.Contains(v, "egress-tok") {
			t.Fatalf("沙箱容器看得到 egress 的配置: %s=%s", k, v)
		}
	}
	if main.ReadinessProbe != nil {
		t.Fatal("沙箱容器的就绪探针归用户的应用，不归我们")
	}
}

func TestServerControlledVariablesWinOverEverythingElse(t *testing.T) {
	req := servertest.ValidRequest()
	req.Env = map[string]string{EnvExecdToken: "user-wins?", "KEEP": "me"} // 绕过 handler 的校验直接调 Build
	p := rawPolicy
	req.NetworkPolicy = &p
	sc := &EgressSidecar{Command: []string{"e"}, Token: "real", Env: map[string]string{EnvEgressPolicy: "operator-wins?", EnvEgressToken: "operator-token", EnvEgressAPI: ":1"}}
	o, err := BuildWith(req, "x1", "default", time.Now(), BuildOptions{ExecdToken: "real-exe", Egress: sc})
	if err != nil {
		t.Fatal(err)
	}
	ps := podSpecOf(t, o)
	if ps.Containers[0].Env[EnvExecdToken] != "real-exe" || ps.Containers[0].Env["KEEP"] != "me" {
		t.Fatalf("%v", ps.Containers[0].Env)
	}
	e := ps.Containers[1].Env
	if e[EnvEgressPolicy] != normalized || e[EnvEgressToken] != "real" || e[EnvEgressAPI] != ":$(PORT_EGRESS_API)" {
		t.Fatalf("%v", e)
	}
	if !reflect.DeepEqual(sc.Env, map[string]string{EnvEgressPolicy: "operator-wins?", EnvEgressToken: "operator-token", EnvEgressAPI: ":1"}) {
		t.Fatalf("Build 改动了调用方传进来的 map: %v", sc.Env)
	}
}

func TestBuildRefusesWhatItCannotEnforce(t *testing.T) {
	mk := func(mod func(*server.CreateRequest)) server.CreateRequest {
		r := servertest.ValidRequest()
		p := rawPolicy
		r.NetworkPolicy = &p
		if mod != nil {
			mod(&r)
		}
		return r
	}
	long := strings.Repeat("a", 63) + "." + strings.Repeat("b", 63) + "." + strings.Repeat("c", 63) + "." + strings.Repeat("d", 60)
	big := make([]egress.Rule, 400)
	for i := range big {
		big[i] = egress.Rule{Action: "allow", Target: fmt.Sprintf("%03d", i) + long[3:]}
	}
	for _, c := range []struct {
		name   string
		req    server.CreateRequest
		sc     *EgressSidecar
		status int
		code   string
	}{
		{"没有 sidecar 配置：501，不是悄悄忽略", mk(nil), nil, 501, server.CodeNotSupported},
		{"sidecar 命令为空", mk(nil), &EgressSidecar{Token: "t"}, 501, server.CodeNotSupported},
		{"策略不合法", mk(func(r *server.CreateRequest) { r.NetworkPolicy = &egress.Policy{DefaultAction: "permit"} }), sidecar, 400, server.CodeInvalidParameter},
		{"策略太大（环境变量装不下）", mk(func(r *server.CreateRequest) { r.NetworkPolicy = &egress.Policy{Egress: big} }), sidecar, 400, server.CodeInvalidParameter},
		{"池模式", mk(func(r *server.CreateRequest) {
			r.Image, r.Entrypoint, r.ResourceLimits = nil, nil, nil
			r.Extensions = map[string]string{server.ExtPoolRef: "p"}
		}), sidecar, 400, server.CodeInvalidParameter},
	} {
		t.Run(c.name, func(t *testing.T) {
			_, err := BuildWith(c.req, "x1", "default", time.Now(), BuildOptions{Egress: c.sc})
			wantErr(t, err, c.status, c.code)
		})
	}
}

func TestBuildWithoutAPolicyHasOneContainerAndNoPolicyAnnotation(t *testing.T) {
	o, err := BuildWith(servertest.ValidRequest(), "x1", "default", time.Now(), BuildOptions{ExecdToken: "exe", Egress: sidecar})
	if err != nil {
		t.Fatal(err)
	}
	ps := podSpecOf(t, o)
	if len(ps.Containers) != 1 {
		t.Fatalf("没写策略不该有 sidecar: %+v", ps.Containers)
	}
	if _, has := o.Metadata.Annotations[AnnNetworkPolicy]; has {
		t.Fatal("注解不该存在")
	}
	// 老的签名 Build 和不带令牌的 BuildWith 一样：没有令牌，没有注解。
	o2, _ := Build(servertest.ValidRequest(), "x1", "default", time.Now())
	if _, has := o2.Metadata.Annotations[AnnExecdToken]; has {
		t.Fatal("不该有 execd 令牌")
	}
	if _, has := podSpecOf(t, o2).Containers[0].Env[EnvExecdToken]; has {
		t.Fatal("不该有 execd 令牌环境变量")
	}
}

func TestPooledSandboxesGetNoExecdToken(t *testing.T) {
	r := server.CreateRequest{Extensions: map[string]string{server.ExtPoolRef: "p"}}
	o, err := BuildWith(r, "x1", "default", time.Now(), BuildOptions{ExecdToken: "exe"})
	if err != nil {
		t.Fatal(err)
	}
	if _, has := o.Metadata.Annotations[AnnExecdToken]; has {
		t.Fatal("池里的 Pod 环境变量定死了，注解里却记着一个根本没放进去的令牌")
	}
}

func TestToSandboxReadsThePolicyAndTokenBackAndToleratesGarbage(t *testing.T) {
	req := servertest.ValidRequest()
	p := rawPolicy
	req.NetworkPolicy = &p
	o, _ := BuildWith(req, "x1", "default", time.Now(), BuildOptions{ExecdToken: "exe", Egress: sidecar})
	sb, ok := ToSandbox(o)
	if !ok || sb.ExecdToken != "exe" || sb.NetworkPolicy == nil {
		t.Fatalf("%+v", sb)
	}
	if b, _ := json.Marshal(sb.NetworkPolicy); string(b) != normalized {
		t.Fatalf("%s", b)
	}
	if b, _ := json.Marshal(sb); strings.Contains(string(b), "exe") {
		t.Fatalf("execd 令牌进了 JSON: %s", b)
	}
	for _, bad := range []string{"{oops", "[]", `"x"`, "null", `{"egress":[]}`, ""} {
		o.Metadata.Annotations[AnnNetworkPolicy] = bad
		sb, ok := ToSandbox(o)
		if !ok || sb.NetworkPolicy != nil {
			t.Fatalf("%q: 坏注解 = 没有这个字段，沙箱仍然可见: %+v", bad, sb)
		}
	}
}

func TestNewChecksTheSidecarConfiguration(t *testing.T) {
	w := newWorld(t, servertest.NewClock())
	for name, o := range map[string]Options{
		"命令的第一个元素为空": {EgressCommand: []string{""}},
		"运维配置覆盖策略":   {EgressCommand: []string{"e"}, EgressEnv: map[string]string{EnvEgressPolicy: "x"}},
		"运维配置覆盖令牌":   {EgressCommand: []string{"e"}, EgressEnv: map[string]string{EnvEgressToken: "x"}},
		"运维配置覆盖端口":   {EgressCommand: []string{"e"}, EgressEnv: map[string]string{EnvEgressAPI: "x"}},
	} {
		o.Client = w.env.Client
		if _, err := New(o); err == nil {
			t.Errorf("%s: 配置错误要在启动时发现", name)
		}
	}
}

func TestCreateWithAPolicyButNoSidecarIs501AndCreatesNothing(t *testing.T) {
	w := newWorld(t, servertest.NewClock())
	p := rawPolicy
	_, err := w.svc.Create(bg, func() server.CreateRequest { r := servertest.ValidRequest(); r.NetworkPolicy = &p; return r }())
	wantErr(t, err, http.StatusNotImplemented, server.CodeNotSupported)
	l, err := w.boxes.List(bg, "default", "")
	if err != nil || len(l.Items) != 0 {
		t.Fatalf("收不下的请求不该留下对象: %v %d", err, len(l.Items))
	}
	// 没写策略的照常创建。
	w.create()
}

func TestCreateKeepsEachTokenWhereItBelongs(t *testing.T) {
	var n atomic.Int32
	w := newWorld(t, servertest.NewClock(), func(o *Options) {
		o.EgressCommand = []string{"/bin/egress"}
		o.NewToken = func() string { return fmt.Sprintf("tok-%d", n.Add(1)) }
	})
	sb := w.create(func(r *server.CreateRequest) {
		p := rawPolicy
		r.NetworkPolicy = &p
		on := true
		r.SecureAccess = &on
	})
	o, raw := w.stored(sb.ID)
	ps := podSpecOf(t, o)
	exe, acc := o.Metadata.Annotations[AnnExecdToken], o.Metadata.Annotations[AnnSecureToken]
	egressTok := ps.Containers[1].Env[EnvEgressToken]
	if exe == "" || acc == "" || egressTok == "" || exe == acc || exe == egressTok || acc == egressTok {
		t.Fatalf("三把令牌要各不相同: %q %q %q", exe, acc, egressTok)
	}
	if ps.Containers[0].Env[EnvExecdToken] != exe {
		t.Fatalf("%v", ps.Containers[0].Env)
	}
	// 每把令牌在对象里出现的次数就是它该出现的次数：execd 令牌 2 次（注解 + 沙箱容器环境）、
	// 访问令牌 1 次（注解，ingress 读）、egress 管理令牌 1 次（只在 sidecar 环境里）。
	for tok, want := range map[string]int{exe: 2, acc: 1, egressTok: 1} {
		if got := strings.Count(raw, `"`+tok+`"`); got != want {
			t.Errorf("%s 出现 %d 次，想要 %d:\n%s", tok, got, want, raw)
		}
	}
	got, _ := w.svc.Get(bg, sb.ID)
	if got.ExecdToken != exe || got.SecureAccessToken != acc || got.NetworkPolicy == nil {
		t.Fatalf("%+v", got)
	}
}
```

**修改 `server/k8s/contract_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go

func TestKubernetesServiceHonoursTheSecureAccessContract(t *testing.T) {
```

新：

```go

func TestKubernetesServiceHonoursTheNetworkPolicyContract(t *testing.T) {
	servertest.RunNetworkPolicyContract(t, func(t *testing.T, clk *servertest.FakeClock) (server.Service, servertest.Driver) {
		w := newWorld(t, clk, func(o *Options) { o.EgressCommand = []string{"/usr/local/bin/egress"} })
		return w.svc, w
	})
}

func TestKubernetesServiceHonoursTheSecureAccessContract(t *testing.T) {
```

运行：

```bash
gofmt -l server/; go vet ./server/... && go test -race -count=1 -run 'AddsTheEgress|ServerControlled|BuildRefuses|WithoutAPolicy|PooledSandboxesGetNo|ToSandboxReads|NewChecks|ButNoSidecar|KeepsEach|NetworkPolicyContract' -v ./server/k8s/ 2>&1 | grep -E '^(--- |ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestKubernetesServiceHonoursTheNetworkPolicyContract (0.13s)
--- PASS: TestBuildRefusesLabelsThatWouldForgeIdentity (0.00s)
--- PASS: TestBuildAddsTheEgressSidecarWithTheNormalizedPolicy (0.00s)
--- PASS: TestServerControlledVariablesWinOverEverythingElse (0.00s)
--- PASS: TestBuildRefusesWhatItCannotEnforce (0.01s)
--- PASS: TestBuildWithoutAPolicyHasOneContainerAndNoPolicyAnnotation (0.00s)
--- PASS: TestPooledSandboxesGetNoExecdToken (0.00s)
--- PASS: TestToSandboxReadsThePolicyAndTokenBackAndToleratesGarbage (0.00s)
--- PASS: TestNewChecksTheSidecarConfiguration (0.00s)
--- PASS: TestCreateWithAPolicyButNoSidecarIs501AndCreatesNothing (0.00s)
--- PASS: TestCreateKeepsEachTokenWhereItBelongs (0.00s)
PASS
ok  	example.com/miniosb/server/k8s	1.189s
```

## 第 5 步：真进程端到端

单元测试能证明 Pod 模板“长得对”，但三个问题只有真进程能回答：execd 到底拿到令牌了吗？策略真的送到 sidecar 里了吗？sidecar 没起来的时候，沙箱到底是什么状态？

所以端到端测试里跑的是**真的 `cmd/execd` 和 `cmd/egress`**（`go build` 一次，整个测试进程复用；`TestMain` 退出时清理）。`stackCfg` 多了一个旋钮 `service`，用来给 `k8s.Service` 配 sidecar 命令。

**execd**（`TestEndToEndExecdToken…`）：沙箱的入口命令就是 execd 二进制，监听 44772。

- 想自己指定 `EXECD_ACCESS_TOKEN` → 400。
- 开了访问控制的沙箱：没有 execd 令牌 → 401；差一个字符 → 401；两把都对 → 200；**只有 execd 令牌没有访问令牌 → 在 ingress 就 401**；拿访问令牌当 execd 令牌 → 401。注意第一条：只有 execd 真的从环境里拿到了令牌，没令牌的请求才会是 401——没有令牌的 execd 对所有人敞开。这一条断言本身就是“令牌被注入”的证明。
- 服务端代理：只带 API 密钥就是 200（两把令牌都由服务端放），调用方猜的 execd 令牌头被顶掉。
- 换一个**没开访问控制**的沙箱：数据面敞开（不带任何头 `/ping` 就通），但 `/metrics` 仍然是 401，旧沙箱的令牌在新沙箱上无效。

**egress**（`TestEndToEndTheNetworkPolicy…`）：策略写得乱七八糟（`" PyPI.org "`、`10.9.8.7/8`）。沙箱 Running 之后——这本身就意味着 sidecar 的 `/healthz` 过了——从 Pod 的状态里取出 kubelet 分配的 `egress-api` 端口、从 sidecar 容器的环境里取出令牌，直接问 sidecar：不带令牌 401；带令牌，读到的策略和 API 返回的**一模一样**。沙箱容器的环境里没有任何 `EGRESS_*`。删除之后 sidecar 和应用一起退出。

**就绪**（`…NotRunningUntilTheSidecarServes`）：sidecar 是个永远不回应的 `sleep`。沙箱里的应用已经在监听了，但 3 秒内状态始终是 Pending。

**sidecar 挂了**（`…SidecarThatDiesLeavesTheSandboxPending…`）：这个测试我最初写的是“沙箱会变成 Failed”，等了 20 秒超时。真相在 Pod 的状态里：sidecar 以退出码 1 结束，但沙箱容器还活着，而 `restartPolicy: Never` 的 Pod 只有在**所有**容器都结束之后才进入 `Failed`。所以沙箱停在 Pending，**应用却在没有任何出站控制的情况下继续运行**。测试改成断言真实的行为，这个缺口写在课文最后。

**没有 sidecar 配置**：501，没有 Pod、没有 BatchSandbox、应用没起来。

**修改 `server/k8s/e2e_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	}
	os.Exit(m.Run())
}
```

新：

```go
	}
	code := m.Run()
	if binDir != "" {
		os.RemoveAll(binDir) // 端到端测试编译出来的 execd / egress 二进制
	}
	os.Exit(code)
}
```

旧：

```go
	server   func(*server.Options, *ingress.Proxy)
}
```

新：

```go
	server   func(*server.Options, *ingress.Proxy)
	service  func(*Options) // 被测的 k8s.Service 的选项（sidecar 命令……）
}
```

旧：

```go

	svc, err := New(Options{Client: e.Client})
	if err != nil {
```

新：

```go

	sv := Options{Client: e.Client}
	if cfg.service != nil {
		cfg.service(&sv)
	}
	svc, err := New(sv)
	if err != nil {
```

**新建 `server/k8s/policy_e2e_test.go`**

```go
package k8s

import (
	"encoding/json"
	"fmt"
	"net/http"
	"os"
	"os/exec"
	"path/filepath"
	"strings"
	"sync"
	"testing"
	"time"

	"example.com/miniosb/egress"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/server"
	"example.com/miniosb/server/auth"
)

var (
	binDir  string
	binOnce sync.Mutex
	binDone = map[string]string{}
)

// buildBin 把命令（cmd/execd、cmd/egress）编译成真正的可执行文件。端到端测试里跑的是**真的** execd 和 egress，
// 不是替身：令牌有没有注入、策略有没有送达，只有真进程才能回答。编译结果在整个测试进程里只做一次。
func buildBin(t *testing.T, name string) string {
	t.Helper()
	binOnce.Lock()
	defer binOnce.Unlock()
	if p, ok := binDone[name]; ok {
		return p
	}
	if binDir == "" {
		d, err := os.MkdirTemp("", "k8s-e2e-bin")
		if err != nil {
			t.Fatal(err)
		}
		binDir = d
	}
	out := filepath.Join(binDir, name)
	cmd := exec.Command("go", "build", "-o", out, "example.com/miniosb/cmd/"+name)
	if b, err := cmd.CombinedOutput(); err != nil {
		t.Fatalf("编译 %s: %v\n%s", name, err, b)
	}
	binDone[name] = out
	return out
}

// execdStack：真实的 execd 在沙箱里监听 44772；ingress 和服务端代理都能到它。
func execdStack(t *testing.T) (*stack, map[string]string) {
	t.Helper()
	if listening(server.ExecdPort) {
		t.Skipf("端口 %d 已被占用", server.ExecdPort)
	}
	return secureStack(t)
}

func TestEndToEndExecdTokenIsInjectedIntoTheSandboxAndEnforced(t *testing.T) {
	execd := buildBin(t, "execd")
	s, sec := execdStack(t)
	a := sec["alpha"]
	entry := []string{execd, "-addr", fmt.Sprintf("127.0.0.1:%d", server.ExecdPort)}

	// 用户想自己指定 execd 令牌：400，沙箱根本不会创建。
	code, _, b := s.as(a, "POST", "/sandboxes", s.createBody(entry, `,"env":{"EXECD_ACCESS_TOKEN":"mine"}`))
	if code != 400 || strings.Contains(string(b), "mine") {
		t.Fatalf("%d %s", code, b)
	}

	// ---- 要求访问控制的沙箱：两层令牌 ----
	cr := s.createAs(a, entry, `,"secureAccess":true`)
	s.runningAs(a, cr.ID)
	code, ep, body := s.endpointAs(a, cr.ID, server.ExecdPort, "")
	exe, acc := ep.Headers[server.HeaderExecdToken], ep.Headers[server.HeaderSecureAccess]
	if code != 200 || !strings.HasPrefix(exe, "osat_") || !strings.HasPrefix(acc, "osat_") || exe == acc {
		t.Fatalf("%d %s", code, body)
	}
	url := "http://" + ep.Endpoint
	eventually(t, "execd 起来了", func() bool { c, _ := fetch(t, url+"/ping", server.HeaderSecureAccess, acc); return c == 200 })

	// 只有 execd 真的拿到了 EXECD_ACCESS_TOKEN，下面这一行才会是 401（没有令牌的 execd 对所有人敞开）。
	if c, b := fetch(t, url+"/metrics", server.HeaderSecureAccess, acc); c != 401 {
		t.Fatalf("没有 execd 令牌: %d %s", c, b)
	}
	if c, _ := fetch(t, url+"/metrics", server.HeaderSecureAccess, acc, server.HeaderExecdToken, exe[:len(exe)-1]+"x"); c != 401 {
		t.Fatalf("差一个字符的 execd 令牌: %d", c)
	}
	if c, b := fetch(t, url+"/metrics", server.HeaderSecureAccess, acc, server.HeaderExecdToken, exe); c != 200 {
		t.Fatalf("两把令牌都对: %d %s", c, b)
	}
	// 数据面那一层：只有 execd 令牌没有访问令牌，在 ingress 就被挡下，到不了 execd。
	if c, _ := fetch(t, url+"/metrics", server.HeaderExecdToken, exe); c != 401 {
		t.Fatalf("缺访问令牌: %d", c)
	}
	// 访问令牌当 execd 令牌用也不行（两把是不同的钥匙）。
	if c, _ := fetch(t, url+"/metrics", server.HeaderSecureAccess, acc, server.HeaderExecdToken, acc); c != 401 {
		t.Fatalf("%d", c)
	}

	// ---- 服务端代理：调用方只有 API 密钥，两把令牌都由服务端放 ----
	proxy := fmt.Sprintf("%s/sandboxes/%s/proxy/%d", s.api.URL, cr.ID, server.ExecdPort)
	if c, b := fetch(t, proxy+"/metrics", auth.HeaderAPIKey, a); c != 200 {
		t.Fatalf("经代理访问 execd: %d %s", c, b)
	}
	if c, _ := fetch(t, proxy+"/metrics", auth.HeaderAPIKey, a, server.HeaderExecdToken, "guess"); c != 200 {
		t.Fatalf("调用方猜的令牌要被服务端的顶掉: %d", c)
	}
	if c, _ := fetch(t, proxy+"/metrics"); c != 401 {
		t.Fatalf("没有 API 密钥: %d", c)
	}

	// ---- 删掉，换一个没开访问控制的沙箱：数据面敞开，execd 仍然要令牌 ----
	if code, _, b := s.as(a, "DELETE", "/sandboxes/"+cr.ID, ""); code != 204 {
		t.Fatalf("%d %s", code, b)
	}
	eventually(t, "旧 execd 退出", func() bool { return !listening(server.ExecdPort) })
	cr2 := s.createAs(a, entry, "")
	s.runningAs(a, cr2.ID)
	_, ep2, _ := s.endpointAs(a, cr2.ID, server.ExecdPort, "")
	if _, has := ep2.Headers[server.HeaderSecureAccess]; has || ep2.Headers[server.HeaderExecdToken] == "" || ep2.Headers[server.HeaderExecdToken] == exe {
		t.Fatalf("%v", ep2.Headers)
	}
	url2 := "http://" + ep2.Endpoint
	eventually(t, "新 execd 起来了", func() bool { c, _ := fetch(t, url2+"/ping"); return c == 200 })
	if c, _ := fetch(t, url2+"/metrics"); c != 401 {
		t.Fatalf("数据面是开放的，execd 不能因此敞开: %d", c)
	}
	if c, _ := fetch(t, url2+"/metrics", server.HeaderExecdToken, exe); c != 401 {
		t.Fatalf("旧沙箱的 execd 令牌在新沙箱上不该有效: %d", c)
	}
	if c, _ := fetch(t, url2+"/metrics", server.HeaderExecdToken, ep2.Headers[server.HeaderExecdToken]); c != 200 {
		t.Fatalf("%d", c)
	}
}

// egressStack：k8s.Service 配上真的 egress 二进制作为 sidecar。
// 没有网络命名空间，所以 DNS 代理监听随机端口（:0），且只做 DNS 层（不需要 root 和 nftables）。
func egressStack(t *testing.T, command ...string) *stack {
	t.Helper()
	return newStack(t, func(c *stackCfg) {
		c.service = func(o *Options) {
			o.EgressCommand = command
			o.EgressEnv = map[string]string{"EGRESS_MODE": "dns", "EGRESS_DNS_ADDR": "127.0.0.1:0", "EGRESS_UPSTREAM": "127.0.0.1:9"}
		}
	})
}

func (s *stack) createWithPolicy(port int, policy string) (int, []byte) {
	entry := []string{os.Args[0], fmt.Sprintf("-k8s.serve=127.0.0.1:%d", port)}
	return s.do("POST", "/sandboxes", s.createBody(entry, `,"networkPolicy":`+policy))
}

// podOf 取沙箱的（唯一一个）Pod：规格和观察到的状态。
func (s *stack) podOf() (core.PodSpec, core.PodStatus) {
	s.t.Helper()
	pods, _, err := s.env.Store.List("pods", "default", selAll)
	if err != nil || len(pods) != 1 {
		s.t.Fatalf("Pod: %v %d", err, len(pods))
	}
	var ps core.PodSpec
	var st core.PodStatus
	_ = pods[0].DecodeSpec(&ps)
	_ = pods[0].DecodeStatus(&st)
	return ps, st
}

func TestEndToEndTheNetworkPolicyReachesARealEgressSidecar(t *testing.T) {
	s := egressStack(t, buildBin(t, "egress"))
	port := freePort(t)
	code, b := s.createWithPolicy(port, `{"egress":[{"action":"allow","target":" PyPI.org "},{"action":"deny","target":"10.9.8.7/8"}]}`)
	if code != 202 {
		t.Fatalf("%d %s", code, b)
	}
	id := strings.Split(strings.SplitN(string(b), `"id":"`, 2)[1], `"`)[0]

	// Running 的前提是 sidecar 的 /healthz 通过：到这一步，策略已经在 sidecar 里生效了。
	eventually(t, "沙箱 Running", func() bool { _, sb := s.sandbox(id); return sb.Status.State == server.StateRunning })
	_, sb := s.sandbox(id)
	want := egress.Policy{DefaultAction: "deny", Egress: []egress.Rule{{Action: "allow", Target: "pypi.org"}, {Action: "deny", Target: "10.0.0.0/8"}}}
	if sb.NetworkPolicy == nil || fmt.Sprint(*sb.NetworkPolicy) != fmt.Sprint(want) {
		t.Fatalf("API 返回的策略: %+v", sb.NetworkPolicy)
	}

	ps, st := s.podOf()
	if len(ps.Containers) != 2 || ps.Containers[1].Name != EgressContainerName {
		t.Fatalf("%+v", ps.Containers)
	}
	tok := ps.Containers[1].Env[EnvEgressToken]
	apiPort := st.Ports[EgressPortName]
	if tok == "" || apiPort == 0 {
		t.Fatalf("token=%q ports=%v", tok, st.Ports)
	}
	for k := range ps.Containers[0].Env {
		if strings.HasPrefix(k, "EGRESS_") {
			t.Fatalf("沙箱容器看得到 %s", k)
		}
	}

	// 直接问 sidecar：没有令牌 401；有令牌，读到的策略和 API 里的一模一样。
	url := fmt.Sprintf("http://127.0.0.1:%d/policy", apiPort)
	if c, _ := get(t, url); c != 401 {
		t.Fatalf("管理 API 没有令牌也能访问: %d", c)
	}
	req, _ := http.NewRequest("GET", url, nil)
	req.Header.Set(egress.AuthHeader, tok)
	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	var got egress.Policy
	if err := json.NewDecoder(resp.Body).Decode(&got); err != nil || resp.StatusCode != 200 || fmt.Sprint(got) != fmt.Sprint(want) {
		t.Fatalf("sidecar 里的策略: %d %+v %v", resp.StatusCode, got, err)
	}

	// 删除：沙箱进程和 sidecar 一起退出。
	s.do("DELETE", "/sandboxes/"+id, "")
	eventually(t, "沙箱消失", func() bool { c, _ := s.sandbox(id); return c == 404 })
	eventually(t, "sidecar 退出", func() bool { return !listening(apiPort) })
	eventually(t, "沙箱进程退出", func() bool { return !listening(port) })
}

func TestEndToEndAPolicySandboxIsNotRunningUntilTheSidecarServes(t *testing.T) {
	s := egressStack(t, "sleep", "300") // sidecar 起来了，但永远不会回应 /healthz
	port := freePort(t)
	code, b := s.createWithPolicy(port, `{}`)
	if code != 202 {
		t.Fatalf("%d %s", code, b)
	}
	id := strings.Split(strings.SplitN(string(b), `"id":"`, 2)[1], `"`)[0]
	eventually(t, "沙箱里的应用已经在监听", func() bool { return listening(port) })
	deadline := time.Now().Add(3 * time.Second)
	for time.Now().Before(deadline) {
		if _, sb := s.sandbox(id); sb.Status.State != server.StatePending {
			t.Fatalf("sidecar 没就绪，沙箱却是 %s：调用方会以为策略已经生效", sb.Status.State)
		}
		time.Sleep(100 * time.Millisecond)
	}
	// 上面的“应用已经在监听”正是 README 里写的缺口：Running 之前，应用已经能联网了。
}

func TestEndToEndASidecarThatDiesLeavesTheSandboxPendingNeverRunning(t *testing.T) {
	s := egressStack(t, "/bin/sh", "-c", "exit 1")
	port := freePort(t)
	code, b := s.createWithPolicy(port, `{}`)
	if code != 202 {
		t.Fatalf("%d %s", code, b)
	}
	id := strings.Split(strings.SplitN(string(b), `"id":"`, 2)[1], `"`)[0]
	eventually(t, "sidecar 已经退出", func() bool {
		pods, _, _ := s.env.Store.List("pods", "default", selAll)
		if len(pods) != 1 {
			return false
		}
		var st core.PodStatus
		_ = pods[0].DecodeStatus(&st)
		c, ok := st.ContainerStatuses[EgressContainerName]
		return ok && c.State == "terminated" && c.ExitCode != nil && *c.ExitCode == 1
	})
	// 沙箱从来没有是 Running：就绪探针不会通过。这是“Running 的沙箱，策略一定生效”这条承诺的另一半。
	deadline := time.Now().Add(3 * time.Second)
	for time.Now().Before(deadline) {
		if _, sb := s.sandbox(id); sb.Status.State != server.StatePending {
			t.Fatalf("sidecar 已经挂了，沙箱却是 %s", sb.Status.State)
		}
		time.Sleep(100 * time.Millisecond)
	}
	// 但这不是“挂了就一起死”：Pod 的重启策略是 Never，只要沙箱容器还活着，Pod 就不会进入 Failed——
	// 应用在没有任何出站控制的情况下继续跑着，沙箱停在 Pending 里。这是缺口，不是特性（见课文）。
	if !listening(port) {
		t.Fatal("沙箱里的应用应该还活着")
	}
}

func TestEndToEndWithoutASidecarConfigurationAPolicyIs501AndNothingRuns(t *testing.T) {
	s := newStack(t)
	port := freePort(t)
	code, b := s.createWithPolicy(port, `{"defaultAction":"deny"}`)
	if code != 501 || !strings.Contains(string(b), "NOT_SUPPORTED") {
		t.Fatalf("%d %s", code, b)
	}
	time.Sleep(300 * time.Millisecond)
	if pods, _, _ := s.env.Store.List("pods", "default", selAll); len(pods) != 0 || listening(port) {
		t.Fatalf("被拒绝的请求留下了东西: %d pods", len(pods))
	}
	if boxes, _, _ := s.env.Store.List("batchsandboxes", "default", selAll); len(boxes) != 0 {
		t.Fatalf("%d 个 BatchSandbox", len(boxes))
	}
}
```

运行：

```bash
gofmt -l server/; go vet ./server/... && go test -race -count=1 -run 'EndToEndExecd|EndToEndTheNetworkPolicy|EndToEndAPolicy|EndToEndASidecar|EndToEndWithoutASidecar' -v ./server/k8s/ 2>&1 | grep -E '^(--- |ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestEndToEndExecdTokenIsInjectedIntoTheSandboxAndEnforced (1.40s)
--- PASS: TestEndToEndTheNetworkPolicyReachesARealEgressSidecar (0.56s)
--- PASS: TestEndToEndAPolicySandboxIsNotRunningUntilTheSidecarServes (3.10s)
--- PASS: TestEndToEndASidecarThatDiesLeavesTheSandboxPendingNeverRunning (3.16s)
--- PASS: TestEndToEndWithoutASidecarConfigurationAPolicyIs501AndNothingRuns (0.31s)
PASS
ok  	example.com/miniosb/server/k8s	9.563s
```

## 第 6 步：老的变异脚本也要带上新依赖

一个容易漏掉的连锁反应：`server` 现在 import 了 `egress`（类型）；它的测试 import 了 `execd`（常量）。四个老的变异脚本（auth、k8s、server、secure-access）把源码**挑着拷**到临时目录里再改再测，拷的目录里没有这两个包——它们会全部变成“编译失败”，而编译失败不算抓住（脚本会把它标成 ✗）。不改的话，下一次有人跑它们，会看到一屏红色，却和被测的保护毫无关系。

四处改动一样：拷贝列表加上 `egress` 和 `execd`。

**修改 `demo/mutate-auth.sh`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```bash
cp -r "$src/go.mod" "$src/kube" "$src/internal" "$src/ingress" "$src/server" "$tmp/m/"
```

新：

```bash
cp -r "$src/go.mod" "$src/kube" "$src/internal" "$src/ingress" "$src/egress" "$src/execd" "$src/server" "$tmp/m/"
```

**修改 `demo/mutate-k8s.sh`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```bash
cp -r "$src/go.mod" "$src/kube" "$src/internal" "$src/ingress" "$src/server" "$tmp/m/"
```

新：

```bash
cp -r "$src/go.mod" "$src/kube" "$src/internal" "$src/ingress" "$src/egress" "$src/execd" "$src/server" "$tmp/m/"
```

**修改 `demo/mutate-server.sh`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```bash
cp -r "$src/go.mod" "$src/kube" "$src/internal" "$src/ingress" "$src/server" "$tmp/m/"
```

新：

```bash
cp -r "$src/go.mod" "$src/kube" "$src/internal" "$src/ingress" "$src/egress" "$src/execd" "$src/server" "$tmp/m/"
```

**修改 `demo/mutate-secure-access.sh`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```bash
cp -r "$src/go.mod" "$src/kube" "$src/internal" "$src/ingress" "$src/server" "$src/cmd" "$tmp/m/"
```

新：

```bash
cp -r "$src/go.mod" "$src/kube" "$src/internal" "$src/ingress" "$src/egress" "$src/execd" "$src/server" "$src/cmd" "$tmp/m/"
```

运行：

```bash
T=$(mktemp -d) && cp -r go.mod kube internal ingress egress execd server cmd $T/ && (cd $T && go vet ./server/... ./cmd/... && echo 临时目录里能编译) && rm -rf $T; grep -c 'egress' demo/mutate-auth.sh demo/mutate-k8s.sh demo/mutate-server.sh demo/mutate-secure-access.sh
```

你应该看到（节选，时间/数字会略有出入）：

```
临时目录里能编译
demo/mutate-auth.sh:1
demo/mutate-k8s.sh:1
demo/mutate-server.sh:1
demo/mutate-secure-access.sh:1
```

## 第 7 步：跑起来看

用真正的 server 二进制（内存运行时）：乱七八糟的策略回来的是规范化的；`{}` 是“一律拒绝”；五种不合法的策略都是 400 且不创建沙箱；池模式 + 策略是矛盾；三个保留变量名被拒绝；execd 令牌只在 44772 上给（脚本把令牌打码），8080 上只有路由头；GET 的响应里一个 `osat_` 都没有。

**新建 `demo/policy-demo.sh`**

```bash
#!/usr/bin/env bash
# 演示（O.31）：真正的 server 二进制接受 networkPolicy（规范化后回显）、拒绝不合法的策略，
# 并且只在 execd 的端口上交出 execd 令牌。用 curl 逐条验证。
set -euo pipefail
cd "$(dirname "$0")/.."
W=$(mktemp -d)
go build -o $W/server ./cmd/server
PORT=$((20000 + RANDOM % 20000))
$W/server -addr 127.0.0.1:$PORT -tick 100ms 2>/dev/null &
PID=$!
trap 'kill $PID 2>/dev/null || true; rm -rf $W' EXIT
for _ in $(seq 1 50); do curl -sf "127.0.0.1:$PORT/health" >/dev/null && break || sleep 0.1; done
H=127.0.0.1:$PORT
base='"image":{"uri":"python:3.11"},"entrypoint":["python","-m","http.server"],"resourceLimits":{"cpu":"500m","memory":"512Mi"},"timeout":3600'
call() { local m=$1 p=$2; shift 2; curl -s -o $W/body -w '%{http_code}' -X "$m" -H 'Content-Type: application/json' "$@" "$H$p"; }
mask() { sed -E 's/osat_[A-Za-z0-9_-]+/osat_<令牌>/g'; }

echo "== 写得乱七八糟的策略，回来的是规范化之后的"
echo -n "  创建: "; call POST /sandboxes -d "{$base,\"networkPolicy\":{\"egress\":[{\"action\":\"allow\",\"target\":\" PyPI.org \"},{\"action\":\"deny\",\"target\":\"10.9.8.7/8\"},{\"action\":\"allow\",\"target\":\"*.GitHub.com\"}]}}"; echo
jq -c .networkPolicy $W/body | sed 's/^/    /'
ID=$(jq -r .id $W/body)
echo "== 空策略 {} = 一律拒绝（不是“没有策略”）"
echo -n "  "; call POST /sandboxes -d "{$base,\"networkPolicy\":{}}"; echo; jq -c .networkPolicy $W/body | sed 's/^/    /'
echo "== 不合法的策略：400，沙箱不会被创建"
for p in '{"egress":[{"action":"log","target":"a.com"}]}' '{"egress":[{"action":"allow","target":"a..b"}]}' '{"egress":[{"action":"allow","target":"10.0.0.0/40"}]}' '{"egres":[]}' '{"defaultAction":"permit"}'; do
  echo -n "  $p → "; call POST /sandboxes -d "{$base,\"networkPolicy\":$p}"; echo -n " "; jq -r .message $W/body | cut -c1-90
done
echo "== 池模式 + 策略：矛盾，400"
echo -n "  "; call POST /sandboxes -d '{"extensions":{"poolRef":"warm"},"networkPolicy":{}}'; echo; jq -r .message $W/body | sed 's/^/    /'
echo "== 用户不能自己设 execd / egress 的环境变量"
for n in EXECD_ACCESS_TOKEN EGRESS_AUTH_TOKEN OPENSANDBOX_X; do
  echo -n "  $n → "; call POST /sandboxes -d "{$base,\"env\":{\"$n\":\"mine\"}}"; echo
done
sleep 0.5
echo "== execd 令牌：只在 execd 的端口(44772)上给；别的端口只有路由头"
echo -n "  44772: "; call GET /sandboxes/$ID/endpoints/44772; echo; mask < $W/body | jq -c . | sed 's/^/    /'
echo -n "  8080:  "; call GET /sandboxes/$ID/endpoints/8080; echo; mask < $W/body | jq -c . | sed 's/^/    /'
echo "== 两个令牌不会出现在沙箱的 JSON 里"
call GET /sandboxes/$ID >/dev/null; echo -n "  GET 响应里有 osat_ 吗: "; grep -c osat_ $W/body || true
```

运行：

```bash
bash demo/policy-demo.sh 2>&1 | grep -v '^$'
```

你应该看到（节选，时间/数字会略有出入）：

```
== 写得乱七八糟的策略，回来的是规范化之后的
  创建: 202
    {"defaultAction":"deny","egress":[{"action":"allow","target":"pypi.org"},{"action":"deny","target":"10.0.0.0/8"},{"action":"allow","target":"*.github.com"}]}
== 空策略 {} = 一律拒绝（不是“没有策略”）
  202
    {"defaultAction":"deny","egress":[]}
== 不合法的策略：400，沙箱不会被创建
  {"egress":[{"action":"log","target":"a.com"}]} → 400 networkPolicy: invalid policy: egress[0]: action must be "allow" or "deny", got "log"
  {"egress":[{"action":"allow","target":"a..b"}]} → 400 networkPolicy: invalid policy: egress[0]: rule #1: bad domain "a..b": bad label ""
  {"egress":[{"action":"allow","target":"10.0.0.0/40"}]} → 400 networkPolicy: invalid policy: egress[0]: rule #1: bad CIDR "10.0.0.0/40": netip.ParsePref
  {"egres":[]} → 400 unknown field "egres"
  {"defaultAction":"permit"} → 400 networkPolicy: invalid policy: defaultAction: action must be "allow" or "deny", got "permi
== 池模式 + 策略：矛盾，400
  400
    networkPolicy must not be set together with extensions.poolRef: pooled pods are already running and cannot get an egress sidecar
== 用户不能自己设 execd / egress 的环境变量
  EXECD_ACCESS_TOKEN → 400
  EGRESS_AUTH_TOKEN → 400
  OPENSANDBOX_X → 400
== execd 令牌：只在 execd 的端口(44772)上给；别的端口只有路由头
  44772: 200
    {"endpoint":"localhost:28888","headers":{"OpenSandbox-Ingress-To":"9ef0139b-ee17-4ba9-aeeb-de99e04bb4e8-44772","X-EXECD-ACCESS-TOKEN":"osat_<令牌>"}}
  8080:  200
    {"endpoint":"localhost:28888","headers":{"OpenSandbox-Ingress-To":"9ef0139b-ee17-4ba9-aeeb-de99e04bb4e8-8080"}}
== 两个令牌不会出现在沙箱的 JSON 里
  GET 响应里有 osat_ 吗: 0
```

## 第 8 步：重复运行与竞态

真进程、真端口、真时钟——最怕十次里出一次。

运行：

```bash
go test -race -count=3 ./server/... 2>&1 | tail -8
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/server	2.603s
ok  	example.com/miniosb/server/audit	1.014s
ok  	example.com/miniosb/server/auth	1.352s
ok  	example.com/miniosb/server/k8s	50.687s
ok  	example.com/miniosb/server/quota	1.067s
?   	example.com/miniosb/server/servertest	[no test files]
```

## 第 9 步：变异验证

61 个变异，每个拆掉一条保护，要求测试变红（必须是真正的 `--- FAIL` 或 panic，编译失败不算）。按保护的内容分：

- **校验**：不编译就往下走、池矛盾、错误回显不截断、不检查大小、上限放宽、没有换成规范化的那份、校验函数根本没被调用、三个保留前缀逐个拆掉、保留规则改成整词比较；
- **Memory**：不保存、直接引用请求里的策略、读出来共享内部策略、拷贝共享切片、空规则拷贝成 nil、池里发令牌、不发令牌、两把令牌是同一把；
- **JSON 形状**：execd 令牌进了 JSON、没有策略时出现 `null`、创建响应不带策略；
- **endpoint 与代理**：每个端口都给令牌、没有令牌也塞空头、execd 端口也不给、签名链接和普通地址各自漏掉、代理不放令牌、往每个端口放令牌、不删调用方带来的令牌头、端口号和头名写错；
- **Build**：注解不记、不自己规范化、没有 sidecar 配置也收下、池模式悄悄通过、不检查命令、不检查大小、策略/令牌不进环境、监听固定端口、不声明命名端口、没有就绪探针、探针路径不对、写进调用方的 map、沙箱容器没有令牌、注解不记令牌、池里记了没放进去的令牌、读回时不看注解、坏注解也当成策略；
- **Service**：启动时不检查配置、不生成令牌、egress 令牌复用 execd 令牌；
- **端到端**：这三个只有真进程才抓得住——execd 没拿到令牌（对所有人敞开）、sidecar 的 API 不要令牌、sidecar 没有就绪探针（沙箱在策略生效之前就是 Running）。

### 三个“预期存活”的变异，和为什么不该写测试去抓它们

- **大小上限差一（`>` 写成 `>=`）。** 只有序列化之后恰好 65536 字节的策略才会受影响。要为它写测试，得凑出一份**恰好**这么长的合法策略——测试比被测的代码还要脆，换来的是一个没人会遇到的边界。上限本身（放宽到 1 MiB）是被抓住的。
- **池里的沙箱也生成 execd 令牌。** `Build` 的池分支本来就不会把令牌写进注解，所以生成多余的一个令牌没有任何可观察的后果。两道防线挡同一件事，拆掉外面那道，里面那道仍然成立。
- **没配 sidecar 命令也传一个空的 sidecar。** `egressContainer` 对空命令有自己的检查，结果仍是 501。同样是两道防线。

### 这一轮里，设计上的洞是怎么被找出来的

- **策略放在环境变量里，环境变量有上限。** Linux 单个环境变量不能超过 128 KiB（`MAX_ARG_STRLEN`），超过了 `execve` 返回 `E2BIG`——sidecar 起不来，沙箱永远 Pending，而这一切发生在 `POST /sandboxes` 已经返回 202 **之后**。1000 条规则、每条一个长域名，轻易越过它。所以校验里有 `MaxPolicyBytes`（64 KiB），测试里用 400 条 250 字节的域名去撞它（规则条数没超，只有字节上限能拦住）。
- **Memory 直接引用调用方请求里的策略切片。** 调用方事后改自己的请求，沙箱里的策略跟着变。契约里先造一个自己的策略、创建之后再改它，才会暴露。
- **“sidecar 挂了，沙箱就会失败”是我想当然的。** 第一版 e2e 的断言是沙箱变成 `Failed`，等了 20 秒超时。真相在 Pod 的状态里：sidecar 以退出码 1 结束了，但沙箱容器还活着，而 `restartPolicy: Never` 的 Pod 只有在**所有**容器都结束之后才进入 `Failed`。沙箱因此停在 `Pending`（就绪探针永远不过），**应用却在没有任何出站控制的情况下继续运行**。测试改成了断言真实的行为——“从不是 Running”和“应用还活着”——而这个缺口写进了课文最后。

**新建 `demo/mutate-network-policy.sh`**

```bash
#!/usr/bin/env bash
# 变异测试（O.31）：逐个拆掉 networkPolicy / execd 令牌里的一条保护，确认测试套件会变红。
set -u
src=$(cd "$(dirname "$0")/.." && pwd)
rc=0

run() { # run <文件> <测试包> <sed 表达式> <描述> <期望:catch|survive> [-run 的模式]
  local file=$1 pkg=$2 expr=$3 desc=$4 want=$5 pat=${6:-.} tmp
  tmp=$(mktemp -d)
  mkdir -p "$tmp/m" && cp -r "$src/go.mod" "$src/kube" "$src/internal" "$src/ingress" "$src/egress" "$src/execd" "$src/server" "$src/cmd" "$tmp/m/"
  sed -i "$expr" "$tmp/m/server/$file"
  if diff -q "$src/server/$file" "$tmp/m/server/$file" >/dev/null; then
    echo "✗ 变异没有生效（sed 没匹配到）: $desc"; rc=1; rm -rf "$tmp"; return
  fi
  if (cd "$tmp/m" && go test -count=1 -timeout 240s -run "$pat" "$pkg" >"$tmp/out" 2>&1); then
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
try() { run "$2" "$3" "$4" "$1" catch "${5:-.}"; }
survives() { run "$2" "$3" "$4" "$1" survive "${5:-.}"; }

S=./server/
K=./server/k8s/
UNIT='Build|ServerControlled|Pooled|ToSandbox|NewChecks|CreateWith|CreateKeeps|Contract'

# ---- 校验（server/validate.go）----
try "没写策略也往下编译（空指针）" validate.go $S '/^func validateNetworkPolicy/,/^}/ s/if req.NetworkPolicy == nil {/if false {/'
try "池模式 + 策略不报矛盾" validate.go $S 's/^\tif PoolRef(req) != "" {$/\tif false \&\& PoolRef(req) != "" {/'
try "编译错误原样回显（不截断）" validate.go $S 's/truncate(err.Error(), 300)/err.Error()/'
try "不检查序列化之后的大小" validate.go $S 's/len(b) > MaxPolicyBytes {/false \&\& len(b) > MaxPolicyBytes {/'
try "大小上限放宽到 1 MiB" validate.go $S 's/MaxPolicyBytes *= 64 << 10/MaxPolicyBytes = 1 << 20/'
survives "大小上限差一（恰好等于上限就拒绝）——没人会把策略写到正好 65536 字节" validate.go $S 's/len(b) > MaxPolicyBytes {/len(b) >= MaxPolicyBytes {/'
try "请求里的策略没有换成规范化之后的" validate.go $S 's/^\treq.NetworkPolicy = &p$/\t_ = \&p/'
try "校验函数根本没被调用" validate.go $S 's/if err := validateNetworkPolicy(req); err != nil {/if err := error(nil); err != nil {/'
try "不再保留 EXECD_ 前缀" validate.go $S 's/\[\]string{ReservedEnvPrefix, "EXECD_", "EGRESS_"}/[]string{ReservedEnvPrefix, "EGRESS_"}/'
try "不再保留 EGRESS_ 前缀" validate.go $S 's/\[\]string{ReservedEnvPrefix, "EXECD_", "EGRESS_"}/[]string{ReservedEnvPrefix, "EXECD_"}/'
try "不再保留 OPENSANDBOX_ 前缀" validate.go $S 's/\[\]string{ReservedEnvPrefix, "EXECD_", "EGRESS_"}/[]string{"EXECD_", "EGRESS_"}/'
try "保留前缀改成整词比较" validate.go $S 's/if strings.HasPrefix(k, p) {/if k == p {/'

# ---- Memory ----
try "Memory 不保存策略" memory.go $S 's/sb.NetworkPolicy = clonePolicy(req.NetworkPolicy)/_ = clonePolicy(req.NetworkPolicy)/'
try "Memory 直接引用调用方请求里的策略" memory.go $S 's/sb.NetworkPolicy = clonePolicy(req.NetworkPolicy)/sb.NetworkPolicy = req.NetworkPolicy/'
try "读出来的 Sandbox 共享内部的策略" memory.go $S 's/c.NetworkPolicy = clonePolicy(sb.NetworkPolicy)/c.NetworkPolicy = sb.NetworkPolicy/'
try "拷贝策略时共享 egress 切片" memory.go $S 's/c.Egress = append(\[\]egress.Rule{}, in.Egress...)/c.Egress = in.Egress/'
try "空规则拷贝成 nil（JSON 里变成 null）" memory.go $S 's/c.Egress = append(\[\]egress.Rule{}, in.Egress...)/c.Egress = append([]egress.Rule(nil), in.Egress...)/'
try "池里的沙箱也发 execd 令牌" memory.go $S 's/if PoolRef(&req) == "" {/if true {/'
try "不发 execd 令牌" memory.go $S 's/sb.ExecdToken = m.newToken()/sb.ExecdToken = ""/'
try "execd 令牌和访问令牌是同一把" memory.go $S 's/sb.ExecdToken = m.newToken()/sb.ExecdToken = sb.SecureAccessToken/'

# ---- JSON 形状 ----
try "execd 令牌进了 JSON" types.go $S 's/ExecdToken string `json:"-"`/ExecdToken string `json:"execdToken"`/'
try "没有策略时响应里出现 networkPolicy: null" types.go $S '0,/NetworkPolicy \*egress.Policy `json:"networkPolicy,omitempty"`/! s/NetworkPolicy \*egress.Policy `json:"networkPolicy,omitempty"`/NetworkPolicy *egress.Policy `json:"networkPolicy"`/'
try "创建响应不带生效的策略" handler.go $S 's/SecureAccess: sb.SecureAccessToken != "", NetworkPolicy: sb.NetworkPolicy,/SecureAccess: sb.SecureAccessToken != "",/'

# ---- endpoint 与代理 ----
try "每个端口都给 execd 令牌" handler.go $S 's/if port != ExecdPort || sb.ExecdToken == "" {/if sb.ExecdToken == "" {/'
try "没有令牌也塞一个空头" handler.go $S 's/if port != ExecdPort || sb.ExecdToken == "" {/if port != ExecdPort {/'
try "execd 的端口也不给" handler.go $S 's/if port != ExecdPort || sb.ExecdToken == "" {/if true {/'
try "签名链接不带 execd 令牌" handler.go $S '/case hasExpires:/,/h.writeJSON/ s/addExecdToken(&ep, sb, port)/_ = ep/'
try "普通地址不带 execd 令牌" handler.go $S '/ep := h.buildEndpoint(id, port)/,/^}/ s/addExecdToken(&ep, sb, port)/_ = ep/'
try "代理不放 execd 令牌" proxy.go $S 's/out.Header.Set(HeaderExecdToken, sb.ExecdToken)/out.Header.Set(HeaderExecdToken, "")/'
try "代理往每个端口放 execd 令牌" proxy.go $S 's/if port == ExecdPort \&\& sb.ExecdToken != "" {/if sb.ExecdToken != "" {/'
try "代理不删调用方带来的 execd 令牌头" proxy.go $S 's/out.Header.Del(HeaderExecdToken)/_ = out/'
try "execd 端口号写错" token.go $S 's/ExecdPort        = 44772/ExecdPort        = 44773/' 'ExecdConstants|Endpoint|Proxy'
try "execd 令牌头写错" token.go $S 's/HeaderExecdToken = "X-EXECD-ACCESS-TOKEN"/HeaderExecdToken = "X-EXECD-ACCESS-TOKE"/' 'ExecdConstants|Endpoint|Proxy'

# ---- k8s：Build ----
try "注解里不记策略" k8s/mapping.go $K 's/ann\[AnnNetworkPolicy\] = s/_ = s/' "$UNIT"
try "Build 不再自己规范化（直接用请求里的策略）" k8s/mapping.go $K 's/p := c.Policy()$/_ = c; p := *req.NetworkPolicy/' "$UNIT"
try "没有 sidecar 配置也收下策略" k8s/mapping.go $K 's/if bo.Egress == nil {/if false \&\& bo.Egress == nil {/' "$UNIT"
try "池模式 + 策略悄悄通过" k8s/mapping.go $K 's/if server.PoolRef(&req) != "" {$/if false {/' "$UNIT"
try "不检查 sidecar 命令" k8s/mapping.go $K 's/if len(sc.Command) == 0 || sc.Command\[0\] == "" {/if false {/' "$UNIT"
try "策略不检查大小" k8s/mapping.go $K 's/if len(pj) > server.MaxPolicyBytes {/if false {/' "$UNIT"
try "策略不进 sidecar 的环境" k8s/mapping.go $K 's/env\[EnvEgressPolicy\] = string(pj)/env[EnvEgressPolicy] = ""/' "$UNIT"
try "管理令牌不进 sidecar 的环境" k8s/mapping.go $K 's/env\[EnvEgressToken\] = sc.Token/env[EnvEgressToken] = ""/' "$UNIT"
try "管理 API 监听固定端口（不用 kubelet 分配的）" k8s/mapping.go $K 's/env\[EnvEgressAPI\] = ":$(PORT_EGRESS_API)"/env[EnvEgressAPI] = ":18080"/' "$UNIT"
try "sidecar 不声明命名端口" k8s/mapping.go $K 's/Ports:          \[\]core.ContainerPort{{Name: EgressPortName, ContainerPort: egressAPIPort}},//' "$UNIT"
try "sidecar 没有就绪探针" k8s/mapping.go $K 's/ReadinessProbe: &core.Probe{HTTPGet: &core.HTTPGetAction{Port: EgressPortName, Path: "\/healthz"}},//' "$UNIT"
try "就绪探针指向了别的路径" k8s/mapping.go $K 's/Path: "\/healthz"}/Path: "\/status"}/' "$UNIT"
try "sidecar 的环境直接写进调用方的 map" k8s/mapping.go $K '/^func egressContainer/,/^}/ s/env := map\[string\]string{}/env := sc.Env/' "$UNIT"
try "沙箱容器拿不到 execd 令牌" k8s/mapping.go $K 's/c.Env\[EnvExecdToken\] = bo.ExecdToken/c.Env[EnvExecdToken] = ""/' "$UNIT"
try "注解里不记 execd 令牌" k8s/mapping.go $K 's/ann\[AnnExecdToken\] = bo.ExecdToken/_ = ann/' "$UNIT"
try "池里的沙箱记了一个没放进去的 execd 令牌" k8s/mapping.go $K 's/^\t\tentry = server.DefaultEntrypoint$/\t\tentry = server.DefaultEntrypoint; ann[AnnExecdToken] = bo.ExecdToken/' "$UNIT"
try "读回时不看 execd 令牌注解" k8s/mapping.go $K 's/sb.ExecdToken = ann\[AnnExecdToken\]/sb.ExecdToken = ""/' "$UNIT"
try "读回时不看策略注解" k8s/mapping.go $K 's/sb.NetworkPolicy = \&np/_ = np/' "$UNIT"
try "读回时坏注解也当成策略" k8s/mapping.go $K 's/ \&\& np.DefaultAction != "" {/ {/' "$UNIT"

# ---- k8s：Service ----
try "启动时不检查运维配置覆盖服务端变量" k8s/service.go $K 's/if _, ok := opt.EgressEnv\[k\]; ok {/if false {/' "$UNIT"
try "启动时不检查 sidecar 命令" k8s/service.go $K 's/if len(opt.EgressCommand) > 0 \&\& opt.EgressCommand\[0\] == "" {/if false {/' "$UNIT"
try "不生成 execd 令牌" k8s/service.go $K 's/bo.ExecdToken = s.opt.NewToken()/bo.ExecdToken = ""/' "$UNIT"
try "egress 管理令牌复用 execd 令牌" k8s/service.go $K 's/Token: s.opt.NewToken()}/Token: bo.ExecdToken}/' "$UNIT"
survives "池里的沙箱也生成 execd 令牌（Build 的池分支本来就不写它）" k8s/service.go $K 's/if server.PoolRef(&req) == "" {/if true {/' "$UNIT"
survives "没配命令也传一个空的 sidecar（egressContainer 的空命令检查兜底）" k8s/service.go $K 's/if req.NetworkPolicy != nil \&\& len(s.opt.EgressCommand) > 0 {/if req.NetworkPolicy != nil {/' "$UNIT"

# ---- 端到端：真进程才能回答的问题 ----
try "沙箱容器没有 execd 令牌，execd 对所有人敞开" k8s/mapping.go $K 's/c.Env\[EnvExecdToken\] = bo.ExecdToken/c.Env["X_UNUSED"] = bo.ExecdToken/' 'EndToEndExecd'
try "sidecar 的管理 API 不要令牌" k8s/mapping.go $K 's/env\[EnvEgressToken\] = sc.Token/delete(env, EnvEgressToken)/' 'EndToEndTheNetworkPolicy'
try "sidecar 就绪探针被拿掉：沙箱在 sidecar 就绪之前就是 Running" k8s/mapping.go $K 's/ReadinessProbe: &core.Probe{HTTPGet: &core.HTTPGetAction{Port: EgressPortName, Path: "\/healthz"}},//' 'EndToEndAPolicy|EndToEndASidecar'

exit $rc
```

运行：

```bash
bash demo/mutate-network-policy.sh 2>&1 | grep -v '^    '
```

你应该看到（节选，时间/数字会略有出入）：

```
✓ 变异被抓住: 没写策略也往下编译（空指针）
✓ 变异被抓住: 池模式 + 策略不报矛盾
✓ 变异被抓住: 编译错误原样回显（不截断）
✓ 变异被抓住: 不检查序列化之后的大小
✓ 变异被抓住: 大小上限放宽到 1 MiB
○ 变异存活（预期的，见课文）: 大小上限差一（恰好等于上限就拒绝）——没人会把策略写到正好 65536 字节
✓ 变异被抓住: 请求里的策略没有换成规范化之后的
✓ 变异被抓住: 校验函数根本没被调用
✓ 变异被抓住: 不再保留 EXECD_ 前缀
✓ 变异被抓住: 不再保留 EGRESS_ 前缀
✓ 变异被抓住: 不再保留 OPENSANDBOX_ 前缀
✓ 变异被抓住: 保留前缀改成整词比较
✓ 变异被抓住: Memory 不保存策略
✓ 变异被抓住: Memory 直接引用调用方请求里的策略
✓ 变异被抓住: 读出来的 Sandbox 共享内部的策略
✓ 变异被抓住: 拷贝策略时共享 egress 切片
✓ 变异被抓住: 空规则拷贝成 nil（JSON 里变成 null）
✓ 变异被抓住: 池里的沙箱也发 execd 令牌
✓ 变异被抓住: 不发 execd 令牌
✓ 变异被抓住: execd 令牌和访问令牌是同一把
✓ 变异被抓住: execd 令牌进了 JSON
✓ 变异被抓住: 没有策略时响应里出现 networkPolicy: null
✓ 变异被抓住: 创建响应不带生效的策略
✓ 变异被抓住: 每个端口都给 execd 令牌
✓ 变异被抓住: 没有令牌也塞一个空头
✓ 变异被抓住: execd 的端口也不给
✓ 变异被抓住: 签名链接不带 execd 令牌
✓ 变异被抓住: 普通地址不带 execd 令牌
✓ 变异被抓住: 代理不放 execd 令牌
✓ 变异被抓住: 代理往每个端口放 execd 令牌
✓ 变异被抓住: 代理不删调用方带来的 execd 令牌头
✓ 变异被抓住: execd 端口号写错
✓ 变异被抓住: execd 令牌头写错
✓ 变异被抓住: 注解里不记策略
✓ 变异被抓住: Build 不再自己规范化（直接用请求里的策略）
✓ 变异被抓住: 没有 sidecar 配置也收下策略
✓ 变异被抓住: 池模式 + 策略悄悄通过
✓ 变异被抓住: 不检查 sidecar 命令
✓ 变异被抓住: 策略不检查大小
✓ 变异被抓住: 策略不进 sidecar 的环境
✓ 变异被抓住: 管理令牌不进 sidecar 的环境
✓ 变异被抓住: 管理 API 监听固定端口（不用 kubelet 分配的）
✓ 变异被抓住: sidecar 不声明命名端口
✓ 变异被抓住: sidecar 没有就绪探针
✓ 变异被抓住: 就绪探针指向了别的路径
✓ 变异被抓住: sidecar 的环境直接写进调用方的 map
✓ 变异被抓住: 沙箱容器拿不到 execd 令牌
✓ 变异被抓住: 注解里不记 execd 令牌
✓ 变异被抓住: 池里的沙箱记了一个没放进去的 execd 令牌
✓ 变异被抓住: 读回时不看 execd 令牌注解
✓ 变异被抓住: 读回时不看策略注解
✓ 变异被抓住: 读回时坏注解也当成策略
✓ 变异被抓住: 启动时不检查运维配置覆盖服务端变量
✓ 变异被抓住: 启动时不检查 sidecar 命令
✓ 变异被抓住: 不生成 execd 令牌
✓ 变异被抓住: egress 管理令牌复用 execd 令牌
○ 变异存活（预期的，见课文）: 池里的沙箱也生成 execd 令牌（Build 的池分支本来就不写它）
○ 变异存活（预期的，见课文）: 没配命令也传一个空的 sidecar（egressContainer 的空命令检查兜底）
✓ 变异被抓住: 沙箱容器没有 execd 令牌，execd 对所有人敞开
✓ 变异被抓住: sidecar 的管理 API 不要令牌
✓ 变异被抓住: sidecar 就绪探针被拿掉：沙箱在 sidecar 就绪之前就是 Running
```

运行：

```bash
go build ./... && go vet ./... && go test -race -count=1 ./server/... ./ingress/... ./execd/... ./egress/... ./cmd/... ./kube/batchsandbox/... 2>&1 | tail -16
```

你应该看到（节选，时间/数字会略有出入）：

```
?   	example.com/miniosb/server/servertest	[no test files]
ok  	example.com/miniosb/ingress	7.468s
ok  	example.com/miniosb/ingress/ws	1.586s
ok  	example.com/miniosb/execd	6.527s
ok  	example.com/miniosb/egress	2.330s
ok  	example.com/miniosb/egress/nft	11.064s
ok  	example.com/miniosb/egress/sidecar	2.369s
?   	example.com/miniosb/cmd/apikey	[no test files]
?   	example.com/miniosb/cmd/dnsq	[no test files]
?   	example.com/miniosb/cmd/egress	[no test files]
?   	example.com/miniosb/cmd/execd	[no test files]
?   	example.com/miniosb/cmd/fakedns	[no test files]
?   	example.com/miniosb/cmd/ingress	[no test files]
?   	example.com/miniosb/cmd/nftgen	[no test files]
ok  	example.com/miniosb/cmd/server	1.024s
ok  	example.com/miniosb/kube/batchsandbox	14.351s
```

## 这一课留下的缺口

1. **sidecar 挂了，应用照跑。** 上面的第 5 步已经演示：Pod 的重启策略是 `Never`，只有所有容器都结束 Pod 才 `Failed`，所以 sidecar 退出后沙箱停在 Pending，应用却在没有出站控制的情况下继续运行。修法要么是“共命运”（sidecar 失败就杀掉整个 Pod，真实的 Kubernetes 需要把 sidecar 做成 `restartPolicy: Always` 的 init 容器并配合 terminationPolicy），要么是 kubelet 在 Pending 超时之后清理。这里选了不改 kubelet，并且说清楚了边界。
2. **启动窗口。** 沙箱容器和 sidecar 是同时起的，Running 的承诺是“策略已经生效”，但在 Running 之前，应用已经在运行并且可以联网（`…NotRunningUntilTheSidecarServes` 里的“应用已经在监听”就是证据）。真正的做法是让 sidecar 先于应用就绪（init 容器 / 启动顺序），或者应用的网络命名空间一开始就是封闭的，由 sidecar 开放。
3. **令牌是明文。** execd 令牌、访问令牌都以明文存在 BatchSandbox 的注解里，能 `kubectl get` 的人就能读到；egress 管理令牌在 Pod 的容器环境里，能读 Pod 的人就能读到。真实的做法是 Secret + 引用。
4. **策略不能在运行时改。** sidecar 有 `PUT/PATCH /policy`，管理令牌也生成了，但服务端没有把它存下来、也没有对应的 API。要做运行时更新，服务端需要能取回这个令牌（Secret），并且处理“策略更新时 Pod 已经不在了”之类的竞态。
5. **没有网络命名空间。** 所有 Pod 共享宿主机的端口和网络，所以 sidecar 的 DNS 只能监听随机端口、测试里只能跑 DNS 层模式。nftables 层需要 root 和 Linux，且“沙箱应用的 UID 必须和 sidecar 不同”这条约束只能靠运维配置（`EgressEnv`）保证。
6. **sidecar 的资源开销没有计入配额。** `resourceLimits` 描述的是沙箱容器；sidecar 的 CPU/内存没有请求量，租户配额（O.29）不会计到它。
7. **`cmd/server` 还是内存运行时。** 它接受并回显 `networkPolicy`，但没有 Pod、没有 sidecar。把 `k8s.Service`、apiserver、控制器、kubelet、ingress、egress 装进同一个可运行的系统，是 O.32。
8. **池模式没有出站策略，也没有 execd 令牌。** 池里的 Pod 在被分配之前就已经在跑了；O.5 的“绑定”流程（`WaitForBind`）里，execd 的引导令牌是池的、不是沙箱的。让池里的沙箱也有自己的令牌，需要在绑定时由 execd 轮换它。

下一课（O.32）：收官——把整个 miniosb 装成一个可运行的系统，对着它跑完整的验收。

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 没配 sidecar 也创建成功（202） | 调用方以为出站被限制了，实际没有；明确 501 |
| server 自己再写一套策略校验 | 与 sidecar 的校验漂移：server 放行、sidecar 拒绝，沙箱永远 Pending；只信 `egress.Compile` |
| sidecar 管理令牌放进沙箱容器环境 | 用户代码读环境就能改自己的策略；令牌只在 sidecar 环境里 |
| 只保留 `OPENSANDBOX_` 前缀 | execd 读 `EXECD_ACCESS_TOKEN`、egress 读 `EGRESS_*`，名字是它们自己定的；所有前缀都要保留 |
| 没开 `secureAccess` 的沙箱 execd 也不要令牌 | 数据面开放不等于守护进程敞开；execd 令牌与访问令牌是两层 |

## 思考题

1. （原理）为什么 `networkPolicy` 省略和 `{}` 含义不同？
2. （变形）sidecar 启动后死了，沙箱会怎样？
3. （场景）用户反馈创建返回 202 后一直 Pending，你怎么查？

## 艾宾浩斯复习区

**次日**：不看代码，说出两条线（出站策略、execd 令牌）各自的决定者、到达方式、执行者。
**第 4 天**：手写 `rejectReservedEnv(env)`：任何以 `OPENSANDBOX_`、`EXECD_`、`EGRESS_` 开头的用户变量都返回 400。

- 答案要点（先自己做，再看答案）
    1. 省略 = 不限制；`{}` = 一律拒绝（显式的空允许列表）。把两者混为一谈会让“忘了写”变成“全部拒绝”或相反。
    2. 内核规则独立于进程，沙箱继续受限；但沙箱可能停在 Pending 而应用已在无约束地运行（本课列在缺口里）。
    3. 看 sidecar 是否启动失败（策略编译、端口冲突、令牌注入），并确认 server 与 sidecar 用的是同一个 `Compile`。

> ⚠️
>
> **需核对**：策略运行时更新、sidecar 死亡后的告警/重建不在本课范围，见课末缺口列表。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.30 Server：数据面的访问控制——令牌、签名链接与服务端代理](O.30-Server%EF%BC%9A%E6%95%B0%E6%8D%AE%E9%9D%A2%E7%9A%84%E8%AE%BF%E9%97%AE%E6%8E%A7%E5%88%B6%E2%80%94%E2%80%94%E4%BB%A4%E7%89%8C%E3%80%81%E7%AD%BE%E5%90%8D%E9%93%BE%E6%8E%A5%E4%B8%8E%E6%9C%8D%E5%8A%A1%E7%AB%AF%E4%BB%A3%E7%90%86.md)　｜　下一篇：[O.32 收官：总装成一个能跑的系统——miniosb](O.32-%E6%94%B6%E5%AE%98%EF%BC%9A%E6%80%BB%E8%A3%85%E6%88%90%E4%B8%80%E4%B8%AA%E8%83%BD%E8%B7%91%E7%9A%84%E7%B3%BB%E7%BB%9F%E2%80%94%E2%80%94miniosb.md)
