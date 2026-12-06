# O.32 收官：总装成一个能跑的系统——miniosb

> 必修 ｜ 建议 300 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 300 分钟｜前置：O.1–O.31｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

收官：把三十一个零件**总装成一个能跑的系统**——`system` 包与 `miniosb` 命令。没有新算法，每一行都是一个决定：控制面只绑回环（不是回环就拒绝启动）；没有认证就不许对外（除非显式 `AllowAnonymous`）；启动顺序（先读文件 → 端口全成功或全撤销 → 控制面 → 控制器/kubelet/缓存 → 缓存同步后才开前门）；关机顺序反过来；一个组件挂了整个系统停；装配失败不留痕（撤销栈）；沙箱进程的归属（`ReapOnExit` / 孤儿清理）。用真进程测试整个系统（独立网络命名空间、真 execd + egress sidecar）、80 个变异、全部旧变异脚本的统一入口，并发现了一批“旧脚本悄悄失效”的问题。

## 为什么要有这一课（和你的工作的联系）

装配代码是最容易被忽略也最容易出事的一层：启动顺序、失败传播、关闭顺序、资源归还。把它做成可测的 `system.Start/Stop`，是你以后写任何多组件服务（网关、agent、控制器管理器）的模板。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `32-o32`。
三十一课，三十一个零件。每一个都有自己的测试，但**零件各自通过测试，不等于它们装在一起能用**。这一课没有新的算法，只回答一个问题：怎么把它们装成一个进程，让你 `./miniosb -data-dir …` 就得到一个能创建沙箱、能访问沙箱、能限制沙箱出站、能在到期时清理干净的服务？

## 手上有什么

| 课 | 零件 | 在系统里的位置 |
| --- | --- | --- |
| O.1–O.5 | `execd` | 沙箱里的守护进程：执行命令、读写文件，自己验令牌 |
| O.6–O.10 | `egress` | 出站控制 sidecar：策略引擎、DNS 代理、nftables |
| O.11–O.13 | `apiserver` / `informer` / `workqueue` / `controller` | 控制面：对象存储、watch、控制器框架 |
| O.14 | 调度器 | 把 Pod 绑到节点 |
| O.15–O.19 | `kubelet` | 在节点上把 Pod 变成真进程；探针、重启、重启后认领 |
| O.20–O.21 | BatchSandbox 控制器、预热池 | 把“要一个沙箱”变成 Pod |
| O.22–O.26 | `ingress` | 数据面：路由、WebSocket、令牌与签名、访问即续期 |
| O.27–O.31 | `server` | 生命周期 API：认证、租户、配额、审计、代理、网络策略 |

这些零件只在**测试里**被拼起来过：`e2e_test.go` 里有一个 `newStack`，几十行，每个包的端到端测试各抄一份。这一课把那几十行变成一个真正的包——`system`——和一个真正的命令——`cmd/miniosb`。

## 装配要做的决定

装配代码里没有一行是算法，每一行都是一个决定。先列出来，后面每一步都会回到它们：

1. **控制面只绑回环。** apiserver 没有认证——能连上它的人可以直接改任何对象，绕过 server 里所有的检查（租户、配额、令牌）。所以它不是“默认绑回环、可以改”，而是**不是回环地址就拒绝启动**。
2. **没有认证就不许对外。** API 没配密钥文件时所有请求都是匿名的。这在本机开发时是对的，在 `0.0.0.0` 上就是事故。所以：无认证 + 非回环地址 = 拒绝启动，除非显式写 `AllowAnonymous`。
3. **启动顺序有依赖。** 读完所有配置文件（密钥坏了就在绑定任何端口之前失败）→ 绑定端口（要么全成功要么全撤销）→ 控制面先开 → 控制器、kubelet、缓存跑起来 → **缓存同步之后**才开放前门。缓存没同步就开始接流量，所有请求都是 404。
4. **关机顺序反过来。** 先关前门（不再接新请求），再停后台，最后关控制面——后台组件停的时候还要用它。
5. **一个组件挂了，整个系统停下。** 半死不活地继续服务（API 活着、控制器没了）比崩溃更糟：调用方看到 202，沙箱永远 Pending。
6. **装配失败不留痕。** 装到一半发现配置错了，已经绑上的端口、已经起来的 goroutine 都要还回去。
7. **沙箱进程的归属。** 控制面的状态在内存里，系统一停，这些进程就再也没有人能管理了。要么关机时杀掉（`ReapOnExit`），要么留着，等下次用同一个数据目录启动时由 kubelet 当作孤儿清理（O.19 的能力）。
8. **一个不是决定的决定：** 没有配置文件格式。配置就是一个 Go 结构体，命令行旗标直接填它。配置文件格式是另一个要维护的接口，而这个系统还没有需要它的人。

## 第 1 步：先挪个家——签名密钥的加载

`cmd/server` 里有个 `loadSigner`：读签名密钥文件、检查权限（组或其他人可读就拒绝）、选签发用的密钥 ID。现在有两个命令要用它（`cmd/server` 和即将写的 `cmd/miniosb`），而它在 `package main` 里——别的包 import 不到。

放哪儿？它产出的是 `*ingress.Verifier`，读的是 ingress 的 `ParseKeys` 格式。所以放 `ingress`，叫 `LoadKeyFile`。**用 `mv` 搬，再改**：搬的是代码和测试，测试一起走，不是重写一遍。

运行：

```bash
mv cmd/server/signing.go ingress/keyfile.go && mv cmd/server/signing_test.go ingress/keyfile_test.go && ls cmd/server ingress | head -40
```

你应该看到（节选，时间/数字会略有出入）：

```
…（前面省略 19 行）
secure.go
secure_e2e_test.go
secure_proxy_test.go
secure_test.go
ws
ws_e2e_test.go
ws_proxy_test.go
wsproxy.go
```

**修改 `ingress/keyfile.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
package main

```

新：

```go
package ingress

```

旧：

```go
	"strings"

	"example.com/miniosb/ingress"
)

// loadSigner 读签名密钥文件（内容是 ingress 的 -keys 同样的写法："a=BASE64,b=BASE64"），
// 返回签名器和签发用的密钥 ID。
```

新：

```go
	"strings"
)

// LoadKeyFile 读签名密钥文件（内容是 ingress 的 -keys 同样的写法："a=BASE64,b=BASE64"），
// 返回签名器和签发用的密钥 ID。
```

旧：

```go
// 文件必须是 0600 之类的“只有属主能读”的权限——组或其他人可读就拒绝启动，而不是只打一行警告。
func loadSigner(path, keyID string) (*ingress.Verifier, string, error) {
	st, err := os.Stat(path)
```

新：

```go
// 文件必须是 0600 之类的“只有属主能读”的权限——组或其他人可读就拒绝启动，而不是只打一行警告。
func LoadKeyFile(path, keyID string) (*Verifier, string, error) {
	st, err := os.Stat(path)
```

旧：

```go
	}
	keys, err := ingress.ParseKeys(strings.TrimSpace(string(raw)))
	if err != nil {
```

新：

```go
	}
	keys, err := ParseKeys(strings.TrimSpace(string(raw)))
	if err != nil {
```

旧：

```go
		if len(keys) != 1 {
			return nil, "", fmt.Errorf("%d keys in %s: say which one signs with -sign-key-id", len(keys), path)
		}
```

新：

```go
		if len(keys) != 1 {
			return nil, "", fmt.Errorf("%d keys in %s: say which one signs with the key id", len(keys), path)
		}
```

旧：

```go
		sort.Strings(ids)
		return nil, "", fmt.Errorf("-sign-key-id %q is not in %s (have: %s)", keyID, path, strings.Join(ids, ","))
	}
	return &ingress.Verifier{Keys: keys}, keyID, nil
}
```

新：

```go
		sort.Strings(ids)
		return nil, "", fmt.Errorf("key id %q is not in %s (have: %s)", keyID, path, strings.Join(ids, ","))
	}
	return &Verifier{Keys: keys}, keyID, nil
}
```

**修改 `ingress/keyfile_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
package main

```

新：

```go
package ingress

```

旧：

```go

func TestLoadSignerHappyPathAndTheSingleKeyDefault(t *testing.T) {
	v, id, err := loadSigner(keyFile(t, "a="+secretB64+"\n", 0o600), "")
	if err != nil || id != "a" {
```

新：

```go

func TestLoadKeyFileHappyPathAndTheSingleKeyDefault(t *testing.T) {
	v, id, err := LoadKeyFile(keyFile(t, "a="+secretB64+"\n", 0o600), "")
	if err != nil || id != "a" {
```

旧：

```go
	// 0400 也行（只读更严）。
	if _, _, err := loadSigner(keyFile(t, "a="+secretB64, 0o400), "a"); err != nil {
		t.Fatal(err)
```

新：

```go
	// 0400 也行（只读更严）。
	if _, _, err := LoadKeyFile(keyFile(t, "a="+secretB64, 0o400), "a"); err != nil {
		t.Fatal(err)
```

旧：

```go

func TestLoadSignerRefusesBadConfigurationsWithoutLeakingTheSecret(t *testing.T) {
	two := "a=" + secretB64 + ",b=" + secretB64
```

新：

```go

func TestLoadKeyFileRefusesBadConfigurationsWithoutLeakingTheSecret(t *testing.T) {
	two := "a=" + secretB64 + ",b=" + secretB64
```

旧：

```go
	} {
		_, _, err := loadSigner(c.path, c.id)
		if err == nil || !strings.Contains(err.Error(), c.want) {
```

新：

```go
	} {
		_, _, err := LoadKeyFile(c.path, c.id)
		if err == nil || !strings.Contains(err.Error(), c.want) {
```

**修改 `cmd/server/main.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go

	"example.com/miniosb/server"
```

新：

```go

	"example.com/miniosb/ingress"
	"example.com/miniosb/server"
```

旧：

```go
	if *signKeys != "" {
		v, id, err := loadSigner(*signKeys, *signKeyID)
		if err != nil {
```

新：

```go
	if *signKeys != "" {
		v, id, err := ingress.LoadKeyFile(*signKeys, *signKeyID)
		if err != nil {
```

运行：

```bash
gofmt -l ingress cmd; go build ./... && go vet ./ingress ./cmd/... && go test -count=1 -run LoadKeyFile -v ./ingress 2>&1 | grep -E '^(---|ok|FAIL)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestLoadKeyFileHappyPathAndTheSingleKeyDefault (0.00s)
--- PASS: TestLoadKeyFileRefusesBadConfigurationsWithoutLeakingTheSecret (0.00s)
ok  	example.com/miniosb/ingress	0.010s
```

搬家的连锁反应：O.30 的变异脚本 `mutate-secure-access.sh` 里有五个针对 `cmd/server/signing.go` 的变异。文件没了，这五个会变成“sed 没匹配到”——脚本会报 ✗，但原因和被测的保护毫无关系。跟着改：目标文件换成 `ingress/keyfile.go`，包换成 `./ingress/`。

**修改 `demo/mutate-secure-access.sh`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```bash
  tmp=$(mktemp -d)
  mkdir -p "$tmp/m" && cp -r "$src/go.mod" "$src/kube" "$src/internal" "$src/ingress" "$src/egress" "$src/execd" "$src/server" "$src/cmd" "$tmp/m/"
  sed -i "$expr" "$tmp/m/server/$file"
```

新：

```bash
  tmp=$(mktemp -d)
  mkdir -p "$tmp/m" && cp -r "$src/go.mod" "$src/kube" "$src/internal" "$src/ingress" "$src/server" "$src/cmd" "$tmp/m/"
  sed -i "$expr" "$tmp/m/server/$file"
```

旧：

```bash

# ---- cmd/server：签名密钥文件 ----
C=./cmd/server/
try "密钥文件组可读也接受" ../cmd/server/signing.go $C 's/st.Mode().Perm()\&0o077 != 0/st.Mode().Perm()\&0o007 != 0/'
try "密钥文件任何人可读也接受" ../cmd/server/signing.go $C 's/if st.Mode().Perm()\&0o077 != 0 {/if false {/'
try "只有一把密钥时不再默认选它" ../cmd/server/signing.go $C 's/if len(keys) != 1 {/if true {/'
try "指定的密钥 ID 不在文件里也接受" ../cmd/server/signing.go $C 's/if _, ok := keys\[keyID\]; !ok {/if false {/'
survives "密钥文件的内容不 TrimSpace（ParseKeys 自己会去掉每一段的空白）" ../cmd/server/signing.go $C 's/ingress.ParseKeys(strings.TrimSpace(string(raw)))/ingress.ParseKeys(string(raw))/'

```

新：

```bash

# ---- ingress：签名密钥文件 ----
# （O.32：这段逻辑搬到了 ingress/keyfile.go）
try "密钥文件组可读也接受" ../ingress/keyfile.go ./ingress/ 's/st.Mode().Perm()\&0o077 != 0/st.Mode().Perm()\&0o007 != 0/'
try "密钥文件任何人可读也接受" ../ingress/keyfile.go ./ingress/ 's/if st.Mode().Perm()\&0o077 != 0 {/if false {/'
try "只有一把密钥时不再默认选它" ../ingress/keyfile.go ./ingress/ 's/if len(keys) != 1 {/if true {/'
try "指定的密钥 ID 不在文件里也接受" ../ingress/keyfile.go ./ingress/ 's/if _, ok := keys\[keyID\]; !ok {/if false {/'
survives "密钥文件的内容不 TrimSpace（ParseKeys 自己会去掉每一段的空白）" ../ingress/keyfile.go ./ingress/ 's/ParseKeys(strings.TrimSpace(string(raw)))/ParseKeys(string(raw))/'

```

## 第 2 步：配置

`Config` 是整个系统唯一的配置入口。字段按“监听 / 认证与访问控制 / 沙箱怎么跑 / 观测”分组。两个设计上值得说的地方：

- **零值能跑，但零值是“本机开发”。** 只给 `DataDir`，你得到：所有监听都在 `127.0.0.1`、没有认证、`uri` 路由、节点叫 `node-1`。每一个默认值都是更安全的那个。
- **`validate` 只检查“不碰网络、不碰文件系统就能判断的错”。** 密钥文件里的内容由各自的加载函数检查（`LoadKeyFile`、`auth.LoadFile`），端口能不能绑要绑了才知道。分层的好处是每一层的错误信息都说得清楚是哪一层的问题。

`hostIsLoopback` 的写法值得停一下：它判断 `"host:port"` 的 host 是不是回环 **IP 字面量**（外加字面的 `localhost`）。空 host（`":8080"`）是所有网卡，不算；其它主机名要解析之后才知道，也不算——**宁可拒绝，不要猜**。解析不出 `host:port` 的字符串同样拒绝。

**新建 `system/config.go`**

```go
// Package system 把前面三十一课做出来的零件装成一个能跑的系统：
//
//	客户端 → server（生命周期 API）→ k8s.Service → apiserver ← 调度器 / 控制器 / kubelet（真进程）
//	客户端 → ingress（数据面）→ 沙箱里的 execd / 应用
//
// 零件之间的接口早就定好了，这一课没有新的算法：要做对的是"装配"本身——
// 启动顺序、谁依赖谁、哪些端口只能绑回环、关机时谁先停、配错了怎么办。
package system

import (
	"errors"
	"fmt"
	"io"
	"log/slog"
	"net"
	"time"

	"example.com/miniosb/kube/core"
	"example.com/miniosb/kube/kubelet"
	"example.com/miniosb/server"
)

// Config 是整个系统的配置。零值能跑（只需要 DataDir），但零值是"本机开发"的配置：不认证、只监听回环。
type Config struct {
	// ---- 监听地址 ----
	// APIAddr 是生命周期 API 的监听地址，默认 127.0.0.1:8080。
	APIAddr string
	// IngressAddr 是数据面入口的监听地址，默认 127.0.0.1:28888。
	IngressAddr string
	// ControlAddr 是控制面（apiserver）的监听地址，默认 127.0.0.1:0（随机端口）。
	// apiserver 没有认证——谁连得上它，谁就能直接改任何对象，包括绕过 server 的所有检查。
	// 所以它只允许绑回环地址，不是回环就拒绝启动。
	ControlAddr string
	// PublicAddress 是 ingress 对外的地址（host[:port]，不带 scheme），endpoint 接口据此生成访问地址。
	// 默认用 ingress 实际监听的地址。前面有负载均衡或域名时必须显式给。
	PublicAddress string
	// ProxyAddress 是 API 对外的地址，服务端代理的 endpoint 据此生成。默认用 API 实际监听的地址。
	ProxyAddress string
	// RouteMode 是访问地址的形式：uri（/<id>/<port>）或 header。wildcard 需要泛域名 DNS，这个单进程系统不支持。默认 uri。
	RouteMode server.RouteMode

	// ---- 认证与访问控制 ----
	// APIKeysFile 是 API 密钥文件（只含哈希）。不给 = 不认证：这时 APIAddr 必须是回环地址，否则拒绝启动，
	// 除非显式设了 AllowAnonymous。
	APIKeysFile string
	// AllowAnonymous 明确同意"无认证的 API 监听在非回环地址上"。
	AllowAnonymous bool
	// SignKeysFile 是签名密钥文件（权限必须是 0600）；给了才支持 endpoint 的 ?expires= 签名链接，ingress 也用它验签。
	SignKeysFile string
	SignKeyID    string
	MaxSignedTTL time.Duration
	// RequireSecureAccess：所有新沙箱都要求访问令牌。
	RequireSecureAccess bool
	// MaxSandboxes 是每个租户同时活跃的沙箱数上限；0 = 不限。
	MaxSandboxes int
	// MaxTimeout 是创建时 timeout 的上限；0 = 不限。
	MaxTimeout time.Duration
	// AuditOut 是审计日志（JSON 行）的输出；nil = 丢弃。
	AuditOut io.Writer
	// RenewOnAccess：被访问的沙箱自动续期（只对创建时声明了续期的沙箱生效）。
	RenewOnAccess bool
	// RenewMinInterval：同一个沙箱两次续期决定之间的最小间隔（也是一次续期至少要延长的量），默认 1 分钟。
	RenewMinInterval time.Duration

	// ---- 沙箱怎么跑 ----
	// DataDir 是 kubelet 放 Pod 工作目录、日志和状态文件的地方，必填。重启时靠它认领或清理上一次留下的进程。
	DataDir string
	// NodeName 是本节点的名字，默认 "node-1"。
	NodeName string
	// PortLo/PortHi 是沙箱容器能用的宿主机端口范围 [lo,hi)，默认 20000–30000。
	PortLo, PortHi int
	// Capacity 是节点上报的容量；零值 = 不限制。
	Capacity core.ResourceList
	// Runtime 是容器运行时，默认 kubelet.ExecRuntime（宿主机上的普通进程）。
	Runtime kubelet.Runtime
	// ReapOnExit：系统关闭时杀掉它启动的所有沙箱进程。
	// 控制面的状态在内存里，系统一停，这些进程就再也没有人能管理了——除非下次用同一个 DataDir 启动，由 kubelet 当作孤儿清掉。
	ReapOnExit bool
	// EgressCommand / EgressEnv 配置出站控制 sidecar；空 = 带 networkPolicy 的创建请求回 501。
	EgressCommand []string
	EgressEnv     map[string]string

	// ---- 观测 ----
	Logger *slog.Logger
}

func (c *Config) defaults() {
	if c.APIAddr == "" {
		c.APIAddr = "127.0.0.1:8080"
	}
	if c.IngressAddr == "" {
		c.IngressAddr = "127.0.0.1:28888"
	}
	if c.ControlAddr == "" {
		c.ControlAddr = "127.0.0.1:0"
	}
	if c.RouteMode == "" {
		c.RouteMode = server.RouteURI
	}
	if c.NodeName == "" {
		c.NodeName = "node-1"
	}
	if c.Logger == nil {
		c.Logger = slog.New(slog.NewTextHandler(io.Discard, nil))
	}
}

// validate 只检查"不需要碰网络和文件系统就能判断的错"。文件里的内容（密钥……）由各自的加载函数检查。
func (c *Config) validate() error {
	if c.DataDir == "" {
		return errors.New("system: DataDir is required")
	}
	switch c.RouteMode {
	case server.RouteURI, server.RouteHeader:
	case server.RouteWildcard:
		return errors.New("system: route mode wildcard needs wildcard DNS and a TLS-terminating gateway in front; this single-process system supports uri and header")
	default:
		return fmt.Errorf("system: unknown route mode %q", c.RouteMode)
	}
	if c.MaxSandboxes < 0 {
		return errors.New("system: negative MaxSandboxes")
	}
	if c.MaxTimeout < 0 {
		return errors.New("system: negative MaxTimeout")
	}
	if c.RenewMinInterval < 0 {
		return errors.New("system: negative RenewMinInterval")
	}
	if (c.PortLo != 0 || c.PortHi != 0) && !(0 < c.PortLo && c.PortLo < c.PortHi && c.PortHi <= 65536) {
		return fmt.Errorf("system: bad port range [%d,%d)", c.PortLo, c.PortHi)
	}
	if c.SignKeyID != "" && c.SignKeysFile == "" {
		return errors.New("system: SignKeyID without SignKeysFile")
	}
	if c.APIKeysFile == "" && !c.AllowAnonymous {
		// 地址要等监听之后才知道最终的 IP（":8080" 是所有网卡），所以这里只能先看字面；监听之后 Start 还会再查一次。
		if !hostIsLoopback(c.APIAddr) {
			return fmt.Errorf("system: API %s would accept anonymous requests on a non-loopback address; give APIKeysFile, or AllowAnonymous if you really mean it", c.APIAddr)
		}
	}
	if !hostIsLoopback(c.ControlAddr) {
		return fmt.Errorf("system: ControlAddr %s: the control plane has no authentication, it may only listen on a loopback address", c.ControlAddr)
	}
	return nil
}

// hostIsLoopback 判断 "host:port" 的 host 部分是不是回环 IP。
// 空 host（":8080"）和 localhost 之外的主机名都不算：前者是所有网卡，后者要解析之后才知道——宁可拒绝。
func hostIsLoopback(addr string) bool {
	host, _, err := net.SplitHostPort(addr)
	if err != nil {
		return false
	}
	if host == "localhost" {
		return true
	}
	ip := net.ParseIP(host)
	return ip != nil && ip.IsLoopback()
}
```

运行：

```bash
gofmt -l system; go vet ./system && echo 编译通过
```

你应该看到（节选，时间/数字会略有出入）：

```
编译通过
```

## 第 3 步：`Start`

先看整个文件，再逐段讲。全部代码在一个函数里，因为**顺序就是逻辑**——拆成许多小函数，顺序反而藏起来了。

**新建 `system/system.go`**

```go
package system

import (
	"context"
	"errors"
	"fmt"
	"log/slog"
	"net"
	"net/http"
	"path/filepath"
	"sync"
	"syscall"
	"time"

	"example.com/miniosb/ingress"
	"example.com/miniosb/kube/apiserver"
	"example.com/miniosb/kube/batchsandbox"
	"example.com/miniosb/kube/client"
	"example.com/miniosb/kube/controller"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/kube/informer"
	"example.com/miniosb/kube/kubelet"
	"example.com/miniosb/kube/nodelifecycle"
	"example.com/miniosb/kube/scheduler"
	"example.com/miniosb/server"
	"example.com/miniosb/server/audit"
	"example.com/miniosb/server/auth"
	"example.com/miniosb/server/k8s"
	"example.com/miniosb/server/quota"
)

// System 是一个正在运行的完整系统。
type System struct {
	// 实际监听的地址（配置里写 :0 时这里是真正的端口），带 http:// 前缀。
	APIURL, IngressURL, ControlURL string

	Store   *apiserver.Store
	Client  *client.Client
	Kubelet *kubelet.Kubelet
	Proxy   *ingress.Proxy

	cfg    Config
	log    *slog.Logger
	cancel context.CancelFunc
	done   chan struct{}
	reap   *reaper

	mu  sync.Mutex
	err error
}

// Start 装配并启动整个系统。返回时：所有监听已经建立，ingress 的缓存已经同步，控制器和 kubelet 已经在跑。
// ctx 结束 = 关机；用 Wait 等关机完成。装配过程中任何一步出错，已经建立的东西都会被撤销，不留监听和 goroutine。
func Start(parent context.Context, cfg Config) (*System, error) {
	cfg.defaults()
	if err := cfg.validate(); err != nil {
		return nil, err
	}
	log := cfg.Logger

	// ---- 1. 先读完所有配置文件：密钥坏了就在绑定任何端口之前失败 ----
	var (
		verifier *ingress.Verifier
		signID   string
		store    *auth.Store
	)
	if cfg.SignKeysFile != "" {
		v, id, err := ingress.LoadKeyFile(cfg.SignKeysFile, cfg.SignKeyID)
		if err != nil {
			return nil, err
		}
		verifier, signID = v, id
	}
	if cfg.APIKeysFile != "" {
		st, err := auth.LoadFile(cfg.APIKeysFile, auth.Options{Logger: log})
		if err != nil {
			return nil, err // 带着一份读不懂的认证配置运行，比不运行更糟
		}
		store = st
	}

	// ---- 2. 绑定端口。顺序无所谓，但要么全成功要么全撤销 ----
	var lns []net.Listener
	closeAll := func() {
		for _, l := range lns {
			l.Close()
		}
	}
	listen := func(what, addr string) (net.Listener, error) {
		l, err := net.Listen("tcp", addr)
		if err != nil {
			closeAll()
			return nil, fmt.Errorf("system: listen %s %s: %w", what, addr, err)
		}
		lns = append(lns, l)
		return l, nil
	}
	ctlLn, err := listen("control", cfg.ControlAddr)
	if err != nil {
		return nil, err
	}
	ingLn, err := listen("ingress", cfg.IngressAddr)
	if err != nil {
		return nil, err
	}
	apiLn, err := listen("api", cfg.APIAddr)
	if err != nil {
		return nil, err
	}

	ctx, cancel := context.WithCancel(parent)
	s := &System{cfg: cfg, log: log, cancel: cancel, done: make(chan struct{})}
	s.ControlURL, s.IngressURL, s.APIURL = "http://"+ctlLn.Addr().String(), "http://"+ingLn.Addr().String(), "http://"+apiLn.Addr().String()
	// 装配到一半失败：已经建好的东西要一件件撤销，不留监听，也不留 goroutine。
	// 后者容易漏——informer 的处理器一注册就有一个 goroutine 在等事件，它只在 informer 跑过并停下时才退出。
	// 所以撤销的办法是：用一个已经取消的 ctx 把它们"跑一遍"。
	var undo []func()
	abort := func(err error) (*System, error) {
		for i := len(undo) - 1; i >= 0; i-- {
			undo[i]()
		}
		cancel()
		closeAll()
		return nil, err
	}
	dead, deadCancel := context.WithCancel(context.Background())
	deadCancel()

	// ---- 3. 控制面：存储 + HTTP ----
	st := apiserver.NewStore(apiserver.Options{})
	for _, r := range []apiserver.Resource{core.NodeResource, core.PodResource, core.LeaseResource, core.BatchSandboxResource, core.PoolResource} {
		st.Register(r)
	}
	s.Store = st
	s.Client = client.New(s.ControlURL, nil)
	// net/http 默认把“handler panic 了”之类的错误写到标准错误的文本里；换成结构化日志，和其它日志一起被收走。
	errLog := slog.NewLogLogger(log.Handler(), slog.LevelError)
	ctlSrv := &http.Server{Handler: apiserver.NewServer(st).Handler(), ReadHeaderTimeout: 10 * time.Second, ErrorLog: errLog}

	// ---- 4. 控制器：调度器、BatchSandbox、预热池、GC、节点生命周期 ----
	logf := func(f string, a ...any) { log.Debug(fmt.Sprintf(f, a...)) }
	m := controller.NewManager(s.Client, controller.ManagerOptions{RetryDelay: 100 * time.Millisecond, Logf: logf})
	undo = append(undo, func() { _ = m.Start(dead) })
	if _, err := scheduler.New(m, scheduler.Options{RetryAfter: time.Second}); err != nil {
		return abort(err)
	}
	if _, _, err := batchsandbox.Setup(m, batchsandbox.Options{}); err != nil {
		return abort(err)
	}
	if _, _, err := batchsandbox.SetupPool(m, batchsandbox.PoolOptions{}); err != nil {
		return abort(err)
	}
	controller.NewGC(m, []controller.ResourceType{
		{Plural: "batchsandboxes", Kind: core.BatchSandboxKind},
		{Plural: "pools", Kind: core.PoolKind},
		{Plural: "pods", Kind: "Pod"},
	})
	if _, err := nodelifecycle.New(m, nodelifecycle.Options{Logf: logf}); err != nil {
		return abort(err)
	}

	// ---- 5. 节点：kubelet ----
	s.reap = newReaper(cfg.Runtime, cfg.ReapOnExit)
	kl, err := kubelet.New(kubelet.Options{
		NodeName: cfg.NodeName, Client: s.Client, Runtime: s.reap, RootDir: filepath.Join(cfg.DataDir, "kubelet"),
		PortLo: cfg.PortLo, PortHi: cfg.PortHi, Capacity: cfg.Capacity, Logf: logf,
	})
	if err != nil {
		return abort(err)
	}
	s.Kubelet = kl

	// ---- 6. 数据面：ingress ----
	inf := informer.New(s.Client.Resource("batchsandboxes"), informer.Options{RetryDelay: 100 * time.Millisecond})
	undo = append(undo, func() { inf.Run(dead) })
	prov, err := ingress.NewBatchSandboxProvider(inf)
	if err != nil {
		return abort(err)
	}
	iopt := ingress.Options{Provider: prov, Verifier: verifier, Logger: log}
	switch cfg.RouteMode {
	case server.RouteURI:
		iopt.Mode = ingress.ModeURI
	default:
		iopt.Mode = ingress.ModeHeader
	}
	var rn *ingress.Renewer
	if cfg.RenewOnAccess {
		// 只有打开了才赋值：接口里装着一个 nil 指针，和接口本身是 nil，是两回事。
		rn = ingress.NewRenewer(ingress.RenewerOptions{Client: s.Client, MinInterval: cfg.RenewMinInterval, Logger: log})
		iopt.Renew = rn
	}
	px := ingress.New(iopt)
	s.Proxy = px
	ingSrv := &http.Server{Handler: px, ReadHeaderTimeout: 10 * time.Second, ErrorLog: errLog}

	// ---- 7. 生命周期 API ----
	kopt := k8s.Options{Client: s.Client, Logger: log, EgressCommand: cfg.EgressCommand, EgressEnv: cfg.EgressEnv}
	svc, err := k8s.New(kopt)
	if err != nil {
		return abort(err)
	}
	var front server.Service = svc
	if cfg.MaxSandboxes > 0 {
		n := cfg.MaxSandboxes
		front = quota.New(front, func(string) int { return n }, log)
	}
	public := cfg.PublicAddress
	if public == "" {
		public = ingLn.Addr().String()
	}
	proxyAddr := cfg.ProxyAddress
	if proxyAddr == "" {
		proxyAddr = apiLn.Addr().String()
	}
	sopt := server.Options{
		Limits:    server.Limits{MaxTimeoutSeconds: int(cfg.MaxTimeout.Seconds()), RequireSecureAccess: cfg.RequireSecureAccess},
		RouteMode: cfg.RouteMode, Address: public, Logger: log,
		DataPlane: px, ProxyAddress: proxyAddr,
	}
	if verifier != nil {
		sopt.Signer, sopt.SignKeyID, sopt.MaxSignedTTL = verifier, signID, cfg.MaxSignedTTL
	}
	if store != nil {
		sopt.Auth = store
	} else {
		log.Warn("system: authentication is DISABLED: every request is anonymous", "api", s.APIURL)
	}
	if cfg.AuditOut != nil {
		sopt.Audit = audit.Sink(slog.New(slog.NewJSONHandler(cfg.AuditOut, nil)))
	}
	h, err := server.NewHandler(front, sopt)
	if err != nil {
		return abort(err)
	}
	apiSrv := &http.Server{Handler: h, ReadHeaderTimeout: 10 * time.Second, ErrorLog: errLog}

	// ---- 8. 启动。顺序：控制面先开 → 控制器/kubelet/缓存跑起来 → 缓存同步 → 才开放前门 ----
	// back 是"后台"：关机时最后停；front 是"前门"：关机时最先停。
	backCtx, backCancel := context.WithCancel(context.Background())
	var ctl, back, front2 sync.WaitGroup
	spawn := func(wg *sync.WaitGroup, name string, f func() error) {
		wg.Add(1)
		go func() {
			defer wg.Done()
			if err := f(); err != nil && !errors.Is(err, http.ErrServerClosed) && !errors.Is(err, context.Canceled) {
				s.fail(fmt.Errorf("system: %s: %w", name, err))
			}
		}()
	}
	spawn(&ctl, "control", func() error { return ctlSrv.Serve(ctlLn) })
	spawn(&back, "controllers", func() error { return m.Start(backCtx) })
	spawn(&back, "kubelet", func() error { return kl.Run(backCtx) })
	spawn(&back, "ingress-informer", func() error { inf.Run(backCtx); return nil })
	if rn != nil {
		spawn(&back, "renewer", func() error { rn.Run(backCtx); return nil })
	}
	if !inf.WaitForSync(ctx) {
		// 没等到同步就被终止：按正常的关机流程收尾，不留 goroutine。
		backCancel()
		back.Wait()
		_ = ctlSrv.Close()
		ctl.Wait()
		closeAll()
		cancel()
		return nil, errors.New("system: terminated before the ingress cache synced")
	}
	spawn(&front2, "ingress", func() error { return ingSrv.Serve(ingLn) })
	spawn(&front2, "api", func() error { return apiSrv.Serve(apiLn) })

	go func() {
		<-ctx.Done()
		// 关机顺序：先关前门（不再接新请求），再停后台，最后关控制面——后台组件停的时候还要用它。
		sctx, scancel := context.WithTimeout(context.Background(), 10*time.Second)
		defer scancel()
		t0 := time.Now()
		phase := func(name string) { log.Debug("system: shutdown", "phase", name, "elapsed", time.Since(t0)) }
		_ = apiSrv.Shutdown(sctx)
		phase("api closed")
		_ = px.Shutdown(sctx) // 先让 WebSocket 会话收到 1001，再等普通请求结束（Shutdown 管不了已经 Hijack 的连接）
		_ = ingSrv.Shutdown(sctx)
		front2.Wait()
		phase("ingress closed")
		backCancel()
		back.Wait()
		phase("controllers and kubelet stopped")
		// 控制面直接 Close，不 Shutdown：它的客户端全是上面已经停掉的组件，没有“请求做到一半”需要等。
		// 而 Shutdown 会等"刚连上、还没发请求头"的连接——最多 5 秒，那是组件停下时正好在拨号留下的。
		_ = ctlSrv.Close()
		ctl.Wait()
		phase("control plane closed")
		s.reap.finish()
		phase("sandbox processes reaped")
		close(s.done)
	}()
	log.Info("system: up", "api", s.APIURL, "ingress", s.IngressURL, "control", s.ControlURL, "node", cfg.NodeName)
	return s, nil
}

func (s *System) fail(err error) {
	s.mu.Lock()
	if s.err == nil {
		s.err = err
		s.log.Error("system: component failed, shutting down", "err", err)
	}
	s.mu.Unlock()
	s.cancel()
}

// Wait 阻塞到系统完全停止，返回导致停止的第一个错误（正常关机返回 nil）。
func (s *System) Wait() error {
	<-s.done
	s.mu.Lock()
	defer s.mu.Unlock()
	return s.err
}

// Stop 触发关机并等它完成。
func (s *System) Stop() error { s.cancel(); return s.Wait() }

// WaitReady 等到本节点已经向控制面注册。注册之前创建的沙箱会一直 Pending，注册之后才会被调度——
// 不等也不会丢请求，只是演示和测试里想知道"现在可以开始了"。
func (s *System) WaitReady(ctx context.Context) error {
	t := time.NewTicker(20 * time.Millisecond)
	defer t.Stop()
	for {
		if _, err := s.Store.Get("nodes", core.NodeNamespace, s.cfg.NodeName); err == nil {
			return nil
		}
		select {
		case <-ctx.Done():
			return ctx.Err()
		case <-s.done:
			return errors.New("system: stopped before the node registered")
		case <-t.C:
		}
	}
}

// reaper 包一层 Runtime，记下所有启动过的进程；关机时按配置杀掉还活着的。
type reaper struct {
	inner kubelet.Runtime
	reap  bool
	mu    sync.Mutex
	procs map[kubelet.Proc]struct{}
}

func newReaper(inner kubelet.Runtime, reap bool) *reaper {
	if inner == nil {
		inner = kubelet.ExecRuntime{}
	}
	return &reaper{inner: inner, reap: reap, procs: map[kubelet.Proc]struct{}{}}
}

func (r *reaper) Start(spec kubelet.ProcSpec) (kubelet.Proc, error) {
	p, err := r.inner.Start(spec)
	if err != nil {
		return nil, err
	}
	r.mu.Lock()
	r.procs[p] = struct{}{}
	r.mu.Unlock()
	go func() { // 进程退出就忘掉它：长期运行的系统不能让这张表只增不减
		<-p.Done()
		r.mu.Lock()
		delete(r.procs, p)
		r.mu.Unlock()
	}()
	return p, nil
}

func (r *reaper) finish() {
	if !r.reap {
		return
	}
	r.mu.Lock()
	ps := make([]kubelet.Proc, 0, len(r.procs))
	for p := range r.procs {
		ps = append(ps, p)
	}
	r.mu.Unlock()
	for _, p := range ps {
		_ = p.Signal(syscall.SIGKILL)
	}
	for _, p := range ps {
		select {
		case <-p.Done():
		case <-time.After(5 * time.Second): // SIGKILL 杀不掉的进程（D 状态）不能拖住关机
		}
	}
}
```

运行：

```bash
gofmt -l system; go vet ./system && echo 编译通过
```

你应该看到（节选，时间/数字会略有出入）：

```
编译通过
```

### 逐段讲

**1. 先读文件。** 签名密钥、API 密钥在**绑定任何端口之前**读完。密钥文件权限不对、内容读不懂，进程在没有碰网络的时候就退出，什么都不用清理。

**2. 绑定端口，要么全成功要么全撤销。** 三个监听（控制面、ingress、API）用一个 `listen` 闭包，任何一个失败就关掉前面已经绑上的。端口先绑好，`:0` 的情况才知道真正的地址——endpoint 里要写 ingress 的地址，这个地址得先有。

**3. 撤销栈 `undo`。** 这是这一课找到的第一个洞，值得细说。装配到一半失败（比如后面 `k8s.New` 拒绝了配置），要把前面建好的东西还回去。监听好办，`closeAll`。但 **informer 的事件处理器**一注册就起一个 goroutine 等事件——它只在 informer 跑过并停下时才退出。`controller.NewManager` 后面的 `scheduler.New` / `batchsandbox.Setup` 注册了一堆处理器，装配失败就丢了它们，goroutine 就漏了。

测试 `TestAFailedStartLeavesNoListenerAndNoGoroutineBehind` 数 goroutine 才发现的：失败一次漏 15 个。修法是撤销函数里用一个**已经取消的 ctx 把 Manager 和 informer “跑一遍”**——它们立刻停下，顺带关掉处理器。

**4. 控制面。** 一个 `apiserver.Store`，注册五种资源，一个 HTTP server。所有组件通过 **HTTP 客户端**访问它，包括进程里的控制器——和拆开部署时完全一样的代码路径，没有“进程内直连”的捷径。捷径会让进程内和拆开部署的行为不一致，而测试只覆盖前者。

**5. 控制器。** 调度器、BatchSandbox 控制器、预热池控制器、GC（它认识 BatchSandbox、池、Pod 三种有主的对象）、节点生命周期。

**6. kubelet 的 Runtime 被 `reaper` 包了一层。** reaper 转发 `Start`，同时记下每个进程；进程一退出就从表里删掉（长期运行的系统不能让这张表只增不减）。关机时按 `ReapOnExit` 决定杀不杀。

**7. ingress。** 和 `cmd/ingress` 的装配一模一样，除了 informer 用进程内的客户端。有一处很容易写错：

```go
var rn *ingress.Renewer
if cfg.RenewOnAccess {
    rn = ingress.NewRenewer(...)
    iopt.Renew = rn      // 只有打开了才赋值
}
```

`iopt.Renew` 是接口类型。把一个值为 nil 的 `*Renewer` 赋给它，得到的是**非 nil 的接口**——ingress 里 `if opt.Renew != nil` 会通过，然后对 nil 指针调方法。必须是“没开就不赋值”。

**8. 生命周期 API。** `k8s.Service` 外面包 `quota`（有上限才包），`server.Options` 里 `DataPlane` 就是上面的 ingress——服务端代理（O.30）直接调它，不再绕一圈 HTTP。`ProxyAddress` 和 `Address` 默认取实际监听的地址，前面有负载均衡时由运维显式给。

**9. 启动。** 控制面、控制器、kubelet、ingress 的缓存先跑起来；`inf.WaitForSync(ctx)` 之后才 `Serve` ingress 和 API。如果这时 ctx 被取消（启动期间收到 SIGTERM），按正常的关机流程收尾，不留 goroutine。

**10. 失败。** 每个后台 goroutine 退出时，如果不是正常的 `ErrServerClosed` / `Canceled`，就调 `fail`：记下**第一个**错误，取消整个系统的 ctx。`Wait` 返回这个错误。

**11. 关机。** 一个 goroutine 等 ctx 结束，然后按**反过来的顺序**：API → ingress（先 `px.Shutdown`，让 WebSocket 会话收到 1001 再等普通请求）→ 控制器和 kubelet → 控制面 → 杀进程（如果配了）。

控制面用 `Close` 而不是 `Shutdown`，这是这一课找到的第二个洞：

> 第一版用的 `Shutdown`。测试里 `Stop` 经常要多等 **5 秒**。原因：`http.Server.Shutdown` 会等“刚连上、还没发请求头”的连接——它把这种连接算作活跃，最多等 5 秒才当它空闲。组件被叫停的时候，informer 或 kubelet 可能正好在拨号，留下这样一个连接。而控制面的客户端全是已经停掉的组件，没有“请求做到一半”需要等——`Close` 就对了。
> 

这个症状一直藏在“测试变慢了”里。最初是看到整套测试里每个用例都多出几秒才注意到的；`TestStopRightAfterStartIsPrompt` 现在把它钉住了。

## 第 4 步：用测试把整个系统拷问一遍

测试分四个文件：`rig_test.go`（基础设施）、`story_test.go`（正常路径）、`config_test.go`（配置与失败路径）、`shutdown_test.go`（关机、重启、故障）。

### 基础设施

- **沙箱里的“应用”是测试二进制自己**：kubelet 用 `os/exec` 再启动一遍，参数 `-sys.serve=ADDR`，它就变成一个回显路径的 HTTP 服务。
- **整个包跑在独立的网络命名空间里**（`nstest.Main`，O.9 的老朋友）。execd 固定监听 44772，别的测试包也要用——各用各的命名空间，就不会互相抢端口。这比给端口加文件锁便宜得多，而且不需要任何测试配合。
- **真的 `cmd/execd` 和 `cmd/egress`**：`go build` 一次，整个测试进程复用。
- `rig`：一个正在运行的完整系统，外加两个租户（alpha、beta）的 API 密钥文件和一个 0600 的签名密钥文件。

**新建 `system/rig_test.go`**

```go
package system

import (
	"bytes"
	"context"
	"encoding/base64"
	"encoding/json"
	"fmt"
	"io"
	"net"
	"net/http"
	"os"
	"os/exec"
	"path/filepath"
	"strings"
	"sync"
	"testing"
	"time"

	"example.com/miniosb/internal/nstest"
	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/apiserver"
	"example.com/miniosb/server"
	"example.com/miniosb/server/auth"
)

var (
	binDir  string
	binOnce sync.Mutex
	binDone = map[string]string{}
)

// TestMain：

//  1. 沙箱里的"应用"是测试二进制自己（kubelet 用 os/exec 再启动一遍，参数 -sys.serve=ADDR）；

//  2. 整个包在独立的网络命名空间里跑（nstest）：execd 固定监听 44772，别的测试包也要用它——各用各的命名空间，就不会互相抢端口。

func TestMain(m *testing.M) {
	for _, a := range os.Args[1:] {
		if addr, ok := strings.CutPrefix(a, "-sys.serve="); ok {
			name := os.Getenv("POD_NAME")
			mux := http.NewServeMux()
			mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) { fmt.Fprintf(w, "hello from %s %s", name, r.URL.Path) })
			mux.HandleFunc("/headers", func(w http.ResponseWriter, r *http.Request) {
				_ = json.NewEncoder(w).Encode(map[string]any{"path": r.URL.EscapedPath(), "headers": r.Header})
			})
			if err := http.ListenAndServe(addr, mux); err != nil {
				fmt.Fprintln(os.Stderr, err)
				os.Exit(1)
			}
			return
		}
	}
	code := nstest.Main(m)
	if binDir != "" {
		os.RemoveAll(binDir)
	}
	os.Exit(code)
}

// buildBin 把命令编译成真正的可执行文件；整个测试进程里每个只编译一次。

func buildBin(t *testing.T, name string) string {
	t.Helper()
	binOnce.Lock()
	defer binOnce.Unlock()
	if p, ok := binDone[name]; ok {
		return p
	}
	if binDir == "" {
		d, err := os.MkdirTemp("", "system-bin")
		if err != nil {
			t.Fatal(err)
		}
		binDir = d
	}
	out := filepath.Join(binDir, name)
	if b, err := exec.Command("go", "build", "-o", out, "example.com/miniosb/cmd/"+name).CombinedOutput(); err != nil {
		t.Fatalf("编译 %s: %v\n%s", name, err, b)
	}
	binDone[name] = out
	return out
}

func eventually(t *testing.T, what string, cond func() bool) {
	t.Helper()
	deadline := time.Now().Add(20 * time.Second)
	for time.Now().Before(deadline) {
		if cond() {
			return
		}
		time.Sleep(50 * time.Millisecond)
	}
	t.Fatalf("等待超时: %s", what)
}

func freePort(t *testing.T) int {
	t.Helper()
	l, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		t.Fatal(err)
	}
	defer l.Close()
	return l.Addr().(*net.TCPAddr).Port
}

func listening(addr string) bool {
	c, err := net.DialTimeout("tcp", addr, 200*time.Millisecond)
	if err != nil {
		return false
	}
	c.Close()
	return true
}

// syncBuf 是并发安全的 bytes.Buffer：审计日志从请求 goroutine 写进来，测试 goroutine 读。

type syncBuf struct {
	mu sync.Mutex
	b  bytes.Buffer
}

func (s *syncBuf) Write(p []byte) (int, error) { s.mu.Lock(); defer s.mu.Unlock(); return s.b.Write(p) }

func (s *syncBuf) String() string { s.mu.Lock(); defer s.mu.Unlock(); return s.b.String() }

const testSignSecret = "0123456789abcdef0123456789abcdef"

// rig 是一个正在运行的完整系统，外加两个租户的 API 密钥。

type rig struct {
	t       *testing.T
	sys     *System
	secrets map[string]string // 租户 → API 密钥明文
	audit   *syncBuf
	dir     string
	// wantStopErr：这个测试故意让系统带着错误停下，清理时 Stop 返回错误是预期的。
	wantStopErr bool
}

// writeKeyFiles 写出两个租户（alpha、beta）的 API 密钥文件和一个签名密钥文件（0600）。

func writeKeyFiles(t *testing.T, dir string) (apiKeys, signKeys string, secrets map[string]string) {
	t.Helper()
	secrets = map[string]string{}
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
	apiKeys = filepath.Join(dir, "api.keys")
	signKeys = filepath.Join(dir, "sign.keys")
	if err := os.WriteFile(apiKeys, b, 0o600); err != nil {
		t.Fatal(err)
	}
	if err := os.WriteFile(signKeys, []byte("k="+base64.StdEncoding.EncodeToString([]byte(testSignSecret))), 0o600); err != nil {
		t.Fatal(err)
	}
	return
}

func baseConfig(t *testing.T) Config {
	t.Helper()
	dir := t.TempDir()
	apiKeys, signKeys, _ := writeKeyFiles(t, dir)
	return Config{
		APIAddr: "127.0.0.1:0", IngressAddr: "127.0.0.1:0", DataDir: filepath.Join(dir, "data"),
		APIKeysFile: apiKeys, SignKeysFile: signKeys, PortLo: 47000, PortHi: 47200, ReapOnExit: true,
	}
}

func newRig(t *testing.T, mods ...func(*Config)) *rig {
	t.Helper()
	dir := t.TempDir()
	apiKeys, signKeys, secrets := writeKeyFiles(t, dir)
	r := &rig{t: t, secrets: secrets, audit: &syncBuf{}, dir: dir}
	cfg := Config{
		APIAddr: "127.0.0.1:0", IngressAddr: "127.0.0.1:0", DataDir: filepath.Join(dir, "data"),
		APIKeysFile: apiKeys, SignKeysFile: signKeys, PortLo: 47000, PortHi: 47200, ReapOnExit: true,
		AuditOut: r.audit,
	}
	for _, m := range mods {
		m(&cfg)
	}
	sys, err := Start(context.Background(), cfg)
	if err != nil {
		t.Fatal(err)
	}
	r.sys = sys
	t.Cleanup(func() {
		if err := sys.Stop(); err != nil && !r.wantStopErr {
			t.Errorf("关机: %v", err)
		}
	})
	ctx, cancel := context.WithTimeout(context.Background(), 20*time.Second)
	defer cancel()
	if err := sys.WaitReady(ctx); err != nil {
		t.Fatal(err)
	}
	return r
}

// as 以某个密钥调用生命周期 API（key 为空 = 不带密钥）。

func (r *rig) as(key, method, path, body string, hdr ...string) (int, []byte) {
	r.t.Helper()
	req, _ := http.NewRequest(method, r.sys.APIURL+path, strings.NewReader(body))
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
		r.t.Fatal(err)
	}
	defer resp.Body.Close()
	b, _ := io.ReadAll(resp.Body)
	return resp.StatusCode, b
}

func appEntry(port int) []string {
	return []string{os.Args[0], fmt.Sprintf("-sys.serve=127.0.0.1:%d", port)}
}

func createBody(entry []string, extra string) string {
	b, _ := json.Marshal(entry)
	return fmt.Sprintf(`{"image":{"uri":"python:3.11"},"entrypoint":%s,"resourceLimits":{"cpu":"100m","memory":"64Mi"},"timeout":3600%s}`, b, extra)
}

func (r *rig) create(key string, entry []string, extra string) server.CreateResponse {
	r.t.Helper()
	code, b := r.as(key, "POST", "/sandboxes", createBody(entry, extra))
	if code != 202 {
		r.t.Fatalf("创建: %d %s", code, b)
	}
	var cr server.CreateResponse
	if err := json.Unmarshal(b, &cr); err != nil {
		r.t.Fatal(err)
	}
	return cr
}

func (r *rig) get(key, id string) (int, server.Sandbox) {
	r.t.Helper()
	code, b := r.as(key, "GET", "/sandboxes/"+id, "")
	var sb server.Sandbox
	if code == 200 {
		_ = json.Unmarshal(b, &sb)
	}
	return code, sb
}

func (r *rig) running(key, id string) {
	r.t.Helper()
	eventually(r.t, "沙箱 Running", func() bool { c, sb := r.get(key, id); return c == 200 && sb.Status.State == server.StateRunning })
}

func (r *rig) endpoint(key, id string, port int, query string) (int, server.Endpoint, []byte) {
	r.t.Helper()
	code, b := r.as(key, "GET", fmt.Sprintf("/sandboxes/%s/endpoints/%d%s", id, port, query), "")
	var ep server.Endpoint
	if code == 200 {
		if err := json.Unmarshal(b, &ep); err != nil {
			r.t.Fatal(err)
		}
	}
	return code, ep, b
}

func fetch(t *testing.T, method, url, body string, hdr ...string) (int, string) {
	t.Helper()
	req, _ := http.NewRequest(method, url, strings.NewReader(body))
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

// objects 数一数控制面里某种对象有多少个。

func (r *rig) objects(res string) int {
	r.t.Helper()
	l, _, err := r.sys.Store.List(res, "default", apiserver.MustSelector(""))
	if err != nil {
		r.t.Fatal(err)
	}
	return len(l)
}

var _ = api.Object{}
```

### 正常路径

`TestTheWholeSystemFromCreateToExpiryAndGarbageCollection` 是整门课的验收：

1. alpha 创建一个要求访问令牌的沙箱 → Pending → **真的被调度、被 kubelet 启动、被控制器推进到 Running**，进程在监听。
2. beta 看不到它（404），拿不到端点（404）；没有密钥是 401。
3. 数据面三条路——令牌、签名链接、服务端代理——通到同一个进程。端点地址是**这个系统的 ingress**，服务端代理的地址是**这个系统的 API**。应用收到的头里没有 API 密钥、没有访问令牌。
4. 配额：每租户 2 个。第三个是 429，控制面里**只有 2 个** BatchSandbox（什么都没留下）；beta 不受 alpha 的影响。
5. **到期**：把过期时间设成 1.5 秒后。API 层没有任何定时器——是控制器删对象，GC 收尾，kubelet 杀进程。沙箱从 API 里消失、进程退出、Pod 被回收、数据面访问不到了；**另一个沙箱不受影响**。
6. 审计日志里有请求、有租户，**没有任何一把凭据**（API 密钥、访问令牌、签名密钥）。

其余几个：

- `RenewOnAccess…`：三个沙箱都改成 2 秒后到期——一个声明了续期而且一直有人访问、一个没声明但一直有人访问、一个声明了但没人访问。最后：第一个活着，过期时间被推到 200 秒以后，**而且持续访问下还在往后推**（证明续期间隔传到了续期器）；后两个到期了。`DoesNotExtend…`：系统没开 `RenewOnAccess`，沙箱声明了也没用。
- `OperatorLimits…`：操作员配的 `RequireSecureAccess` 和 `MaxTimeout` 真的落到了每个沙箱上。
- `RealExecdAndEgressSidecar…`：**真的 execd + 真的 egress sidecar + 一个假的上游 DNS**。创建一个只放行 `pypi.org` 的沙箱，跑一条命令，再从沙箱的 DNS 代理问两个名字。这一个值得展开，下面单独讲。
- `…WarmPool…`：预热池里的进程已经在跑，分配一个沙箱，经 ingress 访问到的是**池里的那个进程**；删掉池，GC 和池控制器把进程带走。
- `NodeNamePortRangeAndDataDir…`：节点名、端口范围、数据目录这三个“只是传给 kubelet 的配置”，各有一个断言证明它们真的传到了——节点叫 `edge-7`、sidecar 的管理端口在配置的范围里、Pod 的目录在 `DataDir/kubelet/pods/<UID>`。

**新建 `system/story_test.go`**

```go
package system

import (
	"context"
	"encoding/json"
	"fmt"
	"net"
	"os"
	"path/filepath"
	"strings"
	"testing"
	"time"

	"example.com/miniosb/internal/fakedns"
	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/apiserver"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/server"
	"example.com/miniosb/server/auth"
)

func TestTheWholeSystemFromCreateToExpiryAndGarbageCollection(t *testing.T) {
	r := newRig(t, func(c *Config) { c.MaxSandboxes = 2 })
	a, b := r.secrets["alpha"], r.secrets["beta"]
	port1, port2 := freePort(t), freePort(t)

	// ---- 1. 创建 → 真的被调度、被 kubelet 启动、被控制器推进到 Running ----
	cr := r.create(a, appEntry(port1), `,"secureAccess":true`)
	if !cr.SecureAccess || cr.Status.State != server.StatePending {
		t.Fatalf("%+v", cr)
	}
	r.running(a, cr.ID)
	eventually(t, "沙箱进程在监听", func() bool { return listening(fmt.Sprintf("127.0.0.1:%d", port1)) })

	// ---- 2. 租户隔离：别的租户看不到，也拿不到端点 ----
	if c, _ := r.get(b, cr.ID); c != 404 {
		t.Fatalf("beta 看到了 alpha 的沙箱: %d", c)
	}
	if c, _, _ := r.endpoint(b, cr.ID, port1, ""); c != 404 {
		t.Fatalf("%d", c)
	}
	if c, _ := r.as("", "GET", "/sandboxes/"+cr.ID, ""); c != 401 {
		t.Fatalf("没有密钥: %d", c)
	}

	// ---- 3. 数据面：令牌、签名链接、服务端代理三条路都通到同一个进程 ----
	code, ep, body := r.endpoint(a, cr.ID, port1, "")
	tok := ep.Headers[server.HeaderSecureAccess]
	if code != 200 || !strings.HasPrefix(tok, "osat_") {
		t.Fatalf("%d %s", code, body)
	}
	if want := strings.TrimPrefix(r.sys.IngressURL, "http://"); !strings.HasPrefix(ep.Endpoint, want+"/"+cr.ID+"/") {
		t.Fatalf("端点 %q 不是这个系统的 ingress（%s）", ep.Endpoint, want)
	}
	url := "http://" + ep.Endpoint
	eventually(t, "带令牌能访问", func() bool {
		c, _ := fetch(t, "GET", url+"/hello", "", server.HeaderSecureAccess, tok)
		return c == 200
	})
	if c, _ := fetch(t, "GET", url+"/hello", ""); c != 401 {
		t.Fatalf("没有令牌: %d", c)
	}
	code, signed, _ := r.endpoint(a, cr.ID, port1, fmt.Sprintf("?expires=%d", time.Now().Add(time.Minute).Unix()))
	if c, got := fetch(t, "GET", "http://"+signed.Endpoint+"/hello", ""); code != 200 || c != 200 || !strings.HasPrefix(got, "hello from "+cr.ID+"-0") {
		t.Fatalf("签名链接: %d %d %q", code, c, got)
	}
	code, px, _ := r.endpoint(a, cr.ID, port1, "?use_server_proxy=true")
	wantProxy := strings.TrimPrefix(r.sys.APIURL, "http://") + fmt.Sprintf("/sandboxes/%s/proxy/%d", cr.ID, port1)
	if code != 200 || px.Endpoint != wantProxy {
		t.Fatalf("代理端点 %q，想要 %q", px.Endpoint, wantProxy)
	}
	c, echoed := fetch(t, "GET", r.sys.APIURL+fmt.Sprintf("/sandboxes/%s/proxy/%d/headers", cr.ID, port1), "", auth.HeaderAPIKey, a)
	if c != 200 || strings.Contains(echoed, a) || strings.Contains(echoed, tok) {
		t.Fatalf("API 密钥或访问令牌漏进了沙箱: %d %s", c, echoed)
	}

	// ---- 4. 配额：每租户 2 个。第三个是 429，而且什么都没留下 ----
	cr2 := r.create(a, appEntry(port2), "")
	if c, body := r.as(a, "POST", "/sandboxes", createBody(appEntry(freePort(t)), "")); c != 429 {
		t.Fatalf("超配额: %d %s", c, body)
	}
	if n := r.objects("batchsandboxes"); n != 2 {
		t.Fatalf("控制面里有 %d 个 BatchSandbox，想要 2", n)
	}
	// 配额是按租户算的：beta 不受 alpha 影响。
	if c, _ := r.as(b, "POST", "/sandboxes", createBody(appEntry(freePort(t)), "")); c != 202 {
		t.Fatalf("beta 被 alpha 的配额挡住了: %d", c)
	}

	// ---- 5. 到期：API 层没有任何定时器，是控制器删对象，GC 收尾，kubelet 杀进程 ----
	exp := time.Now().Add(1500 * time.Millisecond).UTC().Format(time.RFC3339Nano)
	if c, body := r.as(a, "POST", "/sandboxes/"+cr.ID+"/renew-expiration", fmt.Sprintf(`{"expiresAt":%q}`, exp)); c != 200 {
		t.Fatalf("%d %s", c, body)
	}
	eventually(t, "到期后沙箱从 API 里消失", func() bool { c, _ := r.get(a, cr.ID); return c == 404 })
	eventually(t, "进程退出", func() bool { return !listening(fmt.Sprintf("127.0.0.1:%d", port1)) })
	eventually(t, "Pod 被回收", func() bool {
		pods, _, _ := r.sys.Store.List("pods", "default", apiserver.MustSelector(""))
		for _, p := range pods {
			if strings.HasPrefix(p.Metadata.Name, cr.ID) {
				return false
			}
		}
		return true
	})
	if c, _ := fetch(t, "GET", url+"/hello", "", server.HeaderSecureAccess, tok); c == 200 {
		t.Fatal("到期之后数据面不该还能访问")
	}
	// 另一个沙箱不受影响。
	if !listening(fmt.Sprintf("127.0.0.1:%d", port2)) {
		t.Fatal("没到期的沙箱被误杀")
	}
	if c, _ := r.as(a, "DELETE", "/sandboxes/"+cr2.ID, ""); c != 204 {
		t.Fatalf("%d", c)
	}
	eventually(t, "手动删除", func() bool { c, _ := r.get(a, cr2.ID); return c == 404 })
	eventually(t, "进程退出", func() bool { return !listening(fmt.Sprintf("127.0.0.1:%d", port2)) })

	// ---- 6. 审计日志里有请求，但没有任何凭据 ----
	au := r.audit.String()
	if !strings.Contains(au, "audit") || !strings.Contains(au, "alpha") {
		t.Fatalf("审计日志:\n%s", au)
	}
	for _, secret := range []string{a, b, tok, testSignSecret} {
		if strings.Contains(au, secret) {
			t.Fatalf("审计日志里有凭据 %q…", secret[:8])
		}
	}
}

func TestRenewOnAccessKeepsABusySandboxAliveAndOnlyThat(t *testing.T) {
	r := newRig(t, func(c *Config) { c.RenewOnAccess, c.RenewMinInterval = true, 200*time.Millisecond })
	a := r.secrets["alpha"]
	pBusy, pPlain, pIdle := freePort(t), freePort(t), freePort(t)
	renewing := `,"lifecycle":{"renewalPolicy":{"extendSeconds":300}}`
	busy := r.create(a, appEntry(pBusy), renewing) // 声明了访问即续期，而且一直有人访问
	plain := r.create(a, appEntry(pPlain), "")     // 没声明，同样一直有人访问
	idle := r.create(a, appEntry(pIdle), renewing) // 声明了，但没有人访问
	for _, id := range []string{busy.ID, plain.ID, idle.ID} {
		r.running(a, id)
	}
	// 三个都改成 2 秒后到期。
	exp := time.Now().Add(2 * time.Second).UTC().Format(time.RFC3339Nano)
	for _, id := range []string{busy.ID, plain.ID, idle.ID} {
		if c, b := r.as(a, "POST", "/sandboxes/"+id+"/renew-expiration", fmt.Sprintf(`{"expiresAt":%q}`, exp)); c != 200 {
			t.Fatalf("%d %s", c, b)
		}
	}
	addr := func(id string, port int) string {
		c, ep, b := r.endpoint(a, id, port, "")
		if c != 200 {
			t.Fatalf("%d %s", c, b)
		}
		return "http://" + ep.Endpoint + "/"
	}
	busyURL, plainURL := addr(busy.ID, pBusy), addr(plain.ID, pPlain)
	eventually(t, "能访问", func() bool { c, _ := fetch(t, "GET", busyURL, ""); return c == 200 })

	// 每 300ms 访问一次，持续到原定到期时间之后很久。
	end := time.Now().Add(4500 * time.Millisecond)
	for time.Now().Before(end) {
		fetch(t, "GET", busyURL, "")
		fetch(t, "GET", plainURL, "")
		time.Sleep(300 * time.Millisecond)
	}
	if c, body := fetch(t, "GET", busyURL, ""); c != 200 {
		t.Fatalf("一直有人访问、声明了续期的沙箱过期了: %d %s", c, body)
	}
	_, sb := r.get(a, busy.ID)
	if sb.ExpiresAt == nil || time.Until(*sb.ExpiresAt) < 200*time.Second {
		t.Fatalf("续期没有生效: %v", sb.ExpiresAt)
	}
	// 间隔配的是 200ms，所以持续访问会一次又一次地续：过期时间还在往后推。默认的 1 分钟间隔下，这一秒里不会有第二次决定。
	first := *sb.ExpiresAt
	for end := time.Now().Add(1200 * time.Millisecond); time.Now().Before(end); time.Sleep(200 * time.Millisecond) {
		fetch(t, "GET", busyURL, "")
	}
	if _, sb = r.get(a, busy.ID); sb.ExpiresAt == nil || !sb.ExpiresAt.After(first) {
		t.Fatalf("RenewMinInterval 没有传到续期器：持续访问下过期时间没有再往后推 (%v → %v)", first, sb.ExpiresAt)
	}
	if c, _ := r.get(a, plain.ID); c != 404 {
		t.Fatalf("没有声明续期的沙箱，被访问也该照常到期: %d", c)
	}
	if c, _ := r.get(a, idle.ID); c != 404 {
		t.Fatalf("没人访问的沙箱不该被续期: %d", c)
	}
	eventually(t, "到期的进程都退出", func() bool {
		return !listening(fmt.Sprintf("127.0.0.1:%d", pPlain)) && !listening(fmt.Sprintf("127.0.0.1:%d", pIdle))
	})
}

func TestRealExecdAndEgressSidecarBehindTheWholeSystem(t *testing.T) {
	execd, egressBin := buildBin(t, "execd"), buildBin(t, "egress")
	dns := fakedns.New(map[string][]string{"pypi.org": {"127.0.0.3"}, "evil.example": {"127.0.0.4"}})
	upstream, stop, err := dns.Start("127.0.0.1:0")
	if err != nil {
		t.Fatal(err)
	}
	defer stop()
	dnsAddr := fmt.Sprintf("127.0.0.1:%d", freePort(t))
	r := newRig(t, func(c *Config) {
		c.EgressCommand = []string{egressBin}
		// 没有网络命名空间可以把应用关起来，所以只做 DNS 层；DNS 代理监听一个已知端口，上游是假的 DNS。
		c.EgressEnv = map[string]string{"EGRESS_MODE": "dns", "EGRESS_DNS_ADDR": dnsAddr, "EGRESS_UPSTREAM": upstream}
	})
	a := r.secrets["alpha"]
	execdAddr := fmt.Sprintf("127.0.0.1:%d", server.ExecdPort)

	cr := r.create(a, []string{execd, "-addr", execdAddr}, `,"secureAccess":true,"networkPolicy":{"egress":[{"action":"allow","target":"pypi.org"}]}`)
	if cr.NetworkPolicy == nil || cr.NetworkPolicy.DefaultAction != "deny" {
		t.Fatalf("%+v", cr.NetworkPolicy)
	}
	// Running 的前提是 sidecar 的 /healthz 通过：到这一步，策略已经在 sidecar 里生效了。
	r.running(a, cr.ID)

	// ---- 1. 数据面：经 ingress，带两把令牌，在沙箱里真的跑一条命令 ----
	code, ep, body := r.endpoint(a, cr.ID, server.ExecdPort, "")
	acc, exe := ep.Headers[server.HeaderSecureAccess], ep.Headers[server.HeaderExecdToken]
	if code != 200 || acc == "" || exe == "" {
		t.Fatalf("%d %s", code, body)
	}
	cmd := `{"command":"echo hello-$((6*7))"}`
	var out string
	eventually(t, "execd 能跑命令", func() bool {
		c, o := fetch(t, "POST", "http://"+ep.Endpoint+"/command", cmd, server.HeaderSecureAccess, acc, server.HeaderExecdToken, exe, "Content-Type", "application/json")
		out = o
		return c == 200
	})
	if !strings.Contains(out, "hello-42") {
		t.Fatalf("命令的输出里没有 hello-42: %s", out)
	}
	// 缺任何一把令牌都跑不了：在 ingress 或 execd 被挡下。
	if c, _ := fetch(t, "POST", "http://"+ep.Endpoint+"/command", cmd, server.HeaderSecureAccess, acc); c != 401 {
		t.Fatalf("缺 execd 令牌: %d", c)
	}
	if c, _ := fetch(t, "POST", "http://"+ep.Endpoint+"/command", cmd, server.HeaderExecdToken, exe); c != 401 {
		t.Fatalf("缺访问令牌: %d", c)
	}
	// 服务端代理：调用方只有 API 密钥，两把令牌由服务端放。
	proxy := r.sys.APIURL + fmt.Sprintf("/sandboxes/%s/proxy/%d/command", cr.ID, server.ExecdPort)
	if c, o := fetch(t, "POST", proxy, cmd, auth.HeaderAPIKey, a, "Content-Type", "application/json"); c != 200 || !strings.Contains(o, "hello-42") {
		t.Fatalf("经服务端代理跑命令: %d %s", c, o)
	}

	// ---- 2. 出站：沙箱里的 DNS 查询经过 sidecar，只有策略放行的名字能到上游 ----
	res := &net.Resolver{PreferGo: true, Dial: func(ctx context.Context, network, _ string) (net.Conn, error) {
		var d net.Dialer
		return d.DialContext(ctx, network, dnsAddr)
	}}
	lookup := func(name string) ([]string, error) {
		ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()
		return res.LookupHost(ctx, name)
	}
	if ips, err := lookup("pypi.org"); err != nil || len(ips) != 1 || ips[0] != "127.0.0.3" {
		t.Fatalf("放行的名字: %v %v", ips, err)
	}
	if ips, err := lookup("evil.example"); err == nil {
		t.Fatalf("被策略拒绝的名字解析出了 %v", ips)
	}
	for _, q := range dns.Queries() {
		if strings.Contains(q, "evil.example") {
			t.Fatalf("被拒绝的名字也被问到了上游: %v", dns.Queries())
		}
	}

	// ---- 3. 删除：execd 和 sidecar 一起退出，端口释放 ----
	if c, _ := r.as(a, "DELETE", "/sandboxes/"+cr.ID, ""); c != 204 {
		t.Fatalf("%d", c)
	}
	eventually(t, "execd 退出", func() bool { return !listening(execdAddr) })
	eventually(t, "沙箱消失", func() bool { c, _ := r.get(a, cr.ID); return c == 404 })
	eventually(t, "Pod 清空", func() bool { return r.objects("pods") == 0 })
}

func TestASandboxAllocatedFromAWarmPoolIsReachableThroughTheIngress(t *testing.T) {
	r := newRig(t)
	a := r.secrets["alpha"]
	port := freePort(t)
	pool := &api.Object{Metadata: api.ObjectMeta{Name: "warm", Namespace: "default"}}
	if err := pool.SetSpec(core.PoolSpec{
		Template: &core.PodTemplate{Spec: core.PodSpec{Containers: []core.Container{{Name: "app", Command: appEntry(port)}}}},
		Capacity: core.PoolCapacity{BufferMin: 1, BufferMax: 1, PoolMin: 1, PoolMax: 2},
	}); err != nil {
		t.Fatal(err)
	}
	if _, err := r.sys.Client.Resource("pools").Create(context.Background(), pool); err != nil {
		t.Fatal(err)
	}
	eventually(t, "预热池里的进程已经在跑", func() bool { return listening(fmt.Sprintf("127.0.0.1:%d", port)) })

	code, b := r.as(a, "POST", "/sandboxes", `{"timeout":3600,"extensions":{"poolRef":"warm"}}`)
	if code != 202 {
		t.Fatalf("%d %s", code, b)
	}
	var cr server.CreateResponse
	_ = json.Unmarshal(b, &cr)
	r.running(a, cr.ID)
	_, ep, _ := r.endpoint(a, cr.ID, port, "")
	var body string
	eventually(t, "经 ingress 访问到池里的进程", func() bool {
		var c int
		c, body = fetch(t, "GET", "http://"+ep.Endpoint+"/hi", "")
		return c == 200
	})
	if !strings.HasPrefix(body, "hello from ") || !strings.HasSuffix(body, " /hi") {
		t.Fatalf("%q", body)
	}
	// 池化的沙箱没有自己的 Pod：它的 Pod 属于池。删除沙箱 → 沙箱从 API 消失。
	if c, _ := r.as(a, "DELETE", "/sandboxes/"+cr.ID, ""); c != 204 {
		t.Fatalf("%d", c)
	}
	eventually(t, "沙箱消失", func() bool { c, _ := r.get(a, cr.ID); return c == 404 })

	// 删掉池本身：池的 Pod 归池所有，GC 沿着 ownerReference 把它们带走，kubelet 杀掉进程。
	if err := r.sys.Client.Resource("pools").Delete(context.Background(), "default", "warm"); err != nil {
		t.Fatal(err)
	}
	eventually(t, "池删除之后池里的进程也退出", func() bool { return !listening(fmt.Sprintf("127.0.0.1:%d", port)) })
}

func TestAccessDoesNotExtendAnythingUnlessRenewOnAccessIsOn(t *testing.T) {
	r := newRig(t) // RenewOnAccess 默认关
	a := r.secrets["alpha"]
	port := freePort(t)
	cr := r.create(a, appEntry(port), `,"lifecycle":{"renewalPolicy":{"extendSeconds":300}}`) // 沙箱声明了，但系统没开
	r.running(a, cr.ID)
	exp := time.Now().Add(2 * time.Second).UTC().Format(time.RFC3339Nano)
	if c, b := r.as(a, "POST", "/sandboxes/"+cr.ID+"/renew-expiration", fmt.Sprintf(`{"expiresAt":%q}`, exp)); c != 200 {
		t.Fatalf("%d %s", c, b)
	}
	_, ep, _ := r.endpoint(a, cr.ID, port, "")
	for end := time.Now().Add(1500 * time.Millisecond); time.Now().Before(end); time.Sleep(200 * time.Millisecond) {
		fetch(t, "GET", "http://"+ep.Endpoint+"/", "")
	}
	eventually(t, "照常到期", func() bool { c, _ := r.get(a, cr.ID); return c == 404 })
}

func TestOperatorLimitsApplyToEverySandbox(t *testing.T) {
	r := newRig(t, func(c *Config) { c.RequireSecureAccess, c.MaxTimeout = true, 120*time.Second })
	a := r.secrets["alpha"]
	body := func(timeout int, extra string) string {
		b, _ := json.Marshal(appEntry(freePort(t)))
		return fmt.Sprintf(`{"image":{"uri":"x"},"entrypoint":%s,"resourceLimits":{"cpu":"100m","memory":"64Mi"},"timeout":%d%s}`, b, timeout, extra)
	}
	// 超过创建时 timeout 的上限：400，而且什么都没创建。
	if c, b := r.as(a, "POST", "/sandboxes", body(3600, "")); c != 400 || !strings.Contains(string(b), "maximum") {
		t.Fatalf("%d %s", c, b)
	}
	if n := r.objects("batchsandboxes"); n != 0 {
		t.Fatalf("被拒绝的请求留下了 %d 个对象", n)
	}
	// 省略 secureAccess 按 true 处理；显式写 false 被拒绝。
	c, b := r.as(a, "POST", "/sandboxes", body(90, ""))
	var cr server.CreateResponse
	_ = json.Unmarshal(b, &cr)
	if c != 202 || !cr.SecureAccess {
		t.Fatalf("操作员要求所有沙箱都有访问令牌，创建出来的却没有: %d %s", c, b)
	}
	if c, b := r.as(a, "POST", "/sandboxes", body(90, `,"secureAccess":false`)); c != 400 {
		t.Fatalf("显式关掉访问控制: %d %s", c, b)
	}
}

func TestNodeNamePortRangeAndDataDirReachTheKubelet(t *testing.T) {
	egressBin := buildBin(t, "egress")
	r := newRig(t, func(c *Config) {
		c.NodeName, c.PortLo, c.PortHi = "edge-7", 48000, 48010
		c.EgressCommand = []string{egressBin}
		c.EgressEnv = map[string]string{"EGRESS_MODE": "dns", "EGRESS_DNS_ADDR": "127.0.0.1:0", "EGRESS_UPSTREAM": "127.0.0.1:9"}
	})
	a := r.secrets["alpha"]
	cr := r.create(a, appEntry(freePort(t)), `,"networkPolicy":{}`)
	r.running(a, cr.ID)

	// 节点用的是配置里的名字，Pod 被调度到了它上面。
	nodes, _, _ := r.sys.Store.List("nodes", "default", apiserver.MustSelector(""))
	if len(nodes) != 1 || nodes[0].Metadata.Name != "edge-7" {
		t.Fatalf("%+v", nodes)
	}
	pods, _, _ := r.sys.Store.List("pods", "default", apiserver.MustSelector(""))
	if len(pods) != 1 {
		t.Fatalf("%d 个 Pod", len(pods))
	}
	var spec core.PodSpec
	var st core.PodStatus
	_ = pods[0].DecodeSpec(&spec)
	_ = pods[0].DecodeStatus(&st)
	if spec.NodeName != "edge-7" {
		t.Fatalf("Pod 在 %q 上", spec.NodeName)
	}
	// sidecar 的管理端口是 kubelet 从配置的范围里分的。
	if p := st.Ports["egress-api"]; p < 48000 || p >= 48010 {
		t.Fatalf("端口 %d 不在配置的范围 [48000,48010) 里: %v", p, st.Ports)
	}
	// 数据目录：Pod 的工作目录和日志在 DataDir/kubelet 下。
	ents, err := os.ReadDir(filepath.Join(r.dir, "data", "kubelet", "pods"))
	if err != nil || len(ents) != 1 || ents[0].Name() != string(pods[0].Metadata.UID) {
		t.Fatalf("%v %v", err, ents)
	}
}
```

### 一个验收，三层依赖

`RealExecdAndEgressSidecar…` 这个测试覆盖了整个系统里最长的一条链：

```
curl ─▶ API ─▶ k8s.Service ─▶ apiserver ─▶ 调度器 ─▶ kubelet ─▶ execd + egress（两个真进程）
                                                              ▲
curl ─▶ ingress ─(访问令牌)─▶ execd(execd 令牌) ─▶ sh -c "echo hello-$((6*7))"
沙箱 ─(DNS)─▶ egress 的 DNS 代理 ─▶ 上游 DNS（只有放行的名字问得到）
```

断言按这条链分三段：

- **命令真的跑了**：输出里有 `hello-42`（不是字面的 `$((6*7))`——说明是 shell 展开的）。缺 execd 令牌 401，缺访问令牌 401。服务端代理下调用方只带 API 密钥就能跑——两把令牌由服务端放。
- **Running 意味着策略已经生效**：创建返回的是规范化的策略；沙箱到 Running 的前提是 sidecar 的 `/healthz` 过了。
- **出站**：`pypi.org` 解析得到，`evil.example` 拿不到——而且假上游的查询日志里**根本没有 `evil.example`**。被策略拒绝的名字没有出现在上游，这比“解析失败”更强：失败可能是上游没有记录，没被问到才说明是代理挡的。

**新建 `system/config_test.go`**

```go
package system

import (
	"context"
	"encoding/base64"
	"fmt"
	"log/slog"
	"net"
	"os"
	"path/filepath"
	"runtime"
	"strings"
	"testing"
	"time"

	"example.com/miniosb/server"
)

func TestStartRefusesABadConfigurationAndSaysWhy(t *testing.T) {
	signDir := t.TempDir()
	loose := filepath.Join(signDir, "loose.keys")
	if err := os.WriteFile(loose, []byte("k="+base64.StdEncoding.EncodeToString([]byte(testSignSecret))), 0o644); err != nil {
		t.Fatal(err)
	}
	if err := os.Chmod(loose, 0o644); err != nil { // umask 可能改过
		t.Fatal(err)
	}
	garbage := filepath.Join(signDir, "api.json")
	if err := os.WriteFile(garbage, []byte(`{"keys": "not a list"`), 0o600); err != nil {
		t.Fatal(err)
	}
	for name, c := range map[string]struct {
		mod  func(*Config)
		want string
	}{
		"没有数据目录":         {func(c *Config) { c.DataDir = "" }, "DataDir is required"},
		"wildcard 路由":    {func(c *Config) { c.RouteMode = server.RouteWildcard }, "wildcard"},
		"不认识的路由模式":       {func(c *Config) { c.RouteMode = "bogus" }, "unknown route mode"},
		"控制面绑所有网卡":       {func(c *Config) { c.ControlAddr = "0.0.0.0:0" }, "loopback"},
		"控制面绑空主机":        {func(c *Config) { c.ControlAddr = ":0" }, "loopback"},
		"控制面绑主机名":        {func(c *Config) { c.ControlAddr = "example.com:80" }, "loopback"},
		"没有认证却监听所有网卡":    {func(c *Config) { c.APIKeysFile, c.APIAddr = "", "0.0.0.0:0" }, "anonymous"},
		"没有认证却监听空主机":     {func(c *Config) { c.APIKeysFile, c.APIAddr = "", ":0" }, "anonymous"},
		"签名密钥文件权限太松":     {func(c *Config) { c.SignKeysFile = loose }, "accessible by group/others"},
		"签名密钥 ID 没有文件":   {func(c *Config) { c.SignKeysFile, c.SignKeyID = "", "k" }, "SignKeyID without SignKeysFile"},
		"签名密钥 ID 不在文件里":  {func(c *Config) { c.SignKeyID = "z" }, "not in"},
		"API 密钥文件读不懂":    {func(c *Config) { c.APIKeysFile = garbage }, "auth:"},
		"API 密钥文件不存在":    {func(c *Config) { c.APIKeysFile = filepath.Join(signDir, "nope") }, "no such file"},
		"端口范围颠倒":         {func(c *Config) { c.PortLo, c.PortHi = 5000, 4000 }, "bad port range"},
		"端口范围起点是 0":      {func(c *Config) { c.PortLo, c.PortHi = 0, 4000 }, "bad port range"},
		"端口范围是空的":        {func(c *Config) { c.PortLo, c.PortHi = 5000, 5000 }, "bad port range"},
		"端口范围超过 65536":   {func(c *Config) { c.PortLo, c.PortHi = 4000, 65537 }, "bad port range"},
		"控制面地址没有端口":      {func(c *Config) { c.ControlAddr = "127.0.0.1" }, "loopback"},
		"控制面绑 IPv6 所有网卡": {func(c *Config) { c.ControlAddr = "[::]:0" }, "loopback"},
		"负的续期间隔":         {func(c *Config) { c.RenewMinInterval = -1 }, "negative RenewMinInterval"},
		"负的配额":           {func(c *Config) { c.MaxSandboxes = -1 }, "negative MaxSandboxes"},
		"负的最大超时":         {func(c *Config) { c.MaxTimeout = -1 }, "negative MaxTimeout"},
		"sidecar 命令是空串":  {func(c *Config) { c.EgressCommand = []string{""} }, "EgressCommand[0] is empty"},
		"运维覆盖服务端定的 sidecar 变量": {func(c *Config) {
			c.EgressCommand, c.EgressEnv = []string{"x"}, map[string]string{"EGRESS_AUTH_TOKEN": "mine"}
		}, "must not set"},
	} {
		cfg := baseConfig(t)
		c.mod(&cfg)
		sys, err := Start(context.Background(), cfg)
		if err == nil {
			sys.Stop()
			t.Errorf("%s: 配置有问题却启动了", name)
			continue
		}
		if !strings.Contains(err.Error(), c.want) {
			t.Errorf("%s: 错误信息 %q 里没有 %q", name, err, c.want)
		}
		if strings.Contains(err.Error(), testSignSecret) {
			t.Errorf("%s: 错误信息里有密钥内容", name)
		}
	}

	// 对照：无认证 + 回环地址是允许的（本机开发）；无认证 + 非回环必须显式同意。
	cfg := baseConfig(t)
	cfg.APIKeysFile = ""
	logs := &syncBuf{}
	cfg.Logger = slog.New(slog.NewTextHandler(logs, nil))
	sys, err := Start(context.Background(), cfg)
	if err != nil {
		t.Fatal(err)
	}
	if c, _ := fetch(t, "GET", sys.APIURL+"/sandboxes", ""); c != 200 {
		t.Errorf("无认证的本机开发配置: %d", c)
	}
	if err := sys.Stop(); err != nil {
		t.Fatal(err)
	}
	// 没给 AuditOut 就不审计——请求处理中不能因此 panic（net/http 会把 panic 吞掉、只在 ErrorLog 里留一行）。
	if l := logs.String(); strings.Contains(l, "panic") || !strings.Contains(l, "authentication is DISABLED") {
		t.Errorf("日志:\n%s", l)
	}
	for name, mod := range map[string]func(*Config){
		"显式同意无认证监听所有网卡":  func(c *Config) { c.APIKeysFile, c.APIAddr, c.AllowAnonymous = "", "0.0.0.0:0", true },
		"有认证就可以监听所有网卡":   func(c *Config) { c.APIAddr = "0.0.0.0:0" },
		"localhost 算回环":  func(c *Config) { c.APIKeysFile, c.APIAddr, c.ControlAddr = "", "localhost:0", "localhost:0" },
		"端口范围到 65536 为止": func(c *Config) { c.PortLo, c.PortHi = 60000, 65536 },
	} {
		cfg = baseConfig(t)
		mod(&cfg)
		sys, err = Start(context.Background(), cfg)
		if err != nil {
			t.Errorf("%s: 应该能启动: %v", name, err)
			continue
		}
		sys.Stop()
	}
}

func TestDefaultsAreForLocalDevelopmentOnly(t *testing.T) {
	cfg := Config{DataDir: "/x"}
	cfg.defaults()
	for name, addr := range map[string]string{"API": cfg.APIAddr, "ingress": cfg.IngressAddr, "控制面": cfg.ControlAddr} {
		if !hostIsLoopback(addr) {
			t.Errorf("%s 默认监听 %s：默认值必须是回环地址", name, addr)
		}
	}
	if cfg.RouteMode != server.RouteURI || cfg.NodeName != "node-1" || cfg.Logger == nil {
		t.Errorf("%+v", cfg)
	}
	if err := cfg.validate(); err != nil {
		t.Errorf("只给 DataDir 就应该是一份合法的（本机开发）配置: %v", err)
	}
}

func TestAFailedStartLeavesNoListenerAndNoGoroutineBehind(t *testing.T) {
	ctl, ing, apiP := freePort(t), freePort(t), freePort(t)
	addr := func(p int) string { return fmt.Sprintf("127.0.0.1:%d", p) }
	free := func(p int) bool {
		l, err := net.Listen("tcp", addr(p))
		if err != nil {
			return false
		}
		l.Close()
		return true
	}
	mk := func(mod func(*Config)) Config {
		cfg := baseConfig(t)
		cfg.ControlAddr, cfg.IngressAddr, cfg.APIAddr = addr(ctl), addr(ing), addr(apiP)
		mod(&cfg)
		return cfg
	}
	before := runtime.NumGoroutine()

	// 1. 最后一个端口被占：前两个已经绑上了，必须还回来。
	hog, err := net.Listen("tcp", addr(apiP))
	if err != nil {
		t.Fatal(err)
	}
	if _, err := Start(context.Background(), mk(func(*Config) {})); err == nil || !strings.Contains(err.Error(), "listen api") {
		t.Fatalf("%v", err)
	}
	hog.Close()
	if !free(ctl) || !free(ing) {
		t.Fatal("启动失败之后，控制面或 ingress 的端口没有释放")
	}

	// 2. 三个端口都绑上之后才发现配置错（sidecar 命令是空串）：同样要全部还回来。
	if _, err := Start(context.Background(), mk(func(c *Config) { c.EgressCommand = []string{""} })); err == nil {
		t.Fatal("应该失败")
	}
	if !free(ctl) || !free(ing) || !free(apiP) {
		t.Fatal("装配中途失败，端口没有释放")
	}
	time.Sleep(100 * time.Millisecond)
	if after := runtime.NumGoroutine(); after > before+2 {
		t.Fatalf("失败的启动漏了 goroutine: %d → %d", before, after)
	}

	// 3. 调用方在启动途中取消了 ctx（等缓存同步的时候被 SIGTERM）：同样不留东西。
	dead, cancel := context.WithCancel(context.Background())
	cancel()
	if _, err := Start(dead, mk(func(*Config) {})); err == nil || !strings.Contains(err.Error(), "terminated") {
		t.Fatalf("%v", err)
	}
	if !free(ctl) || !free(ing) || !free(apiP) {
		t.Fatal("启动被取消，端口没有释放")
	}
	time.Sleep(100 * time.Millisecond)
	if after := runtime.NumGoroutine(); after > before+2 {
		t.Fatalf("被取消的启动漏了 goroutine: %d → %d", before, after)
	}

	// 4. 同一组端口随后能正常启动。
	sys, err := Start(context.Background(), mk(func(*Config) {}))
	if err != nil {
		t.Fatal(err)
	}
	if err := sys.Stop(); err != nil {
		t.Fatal(err)
	}
}
```

**新建 `system/shutdown_test.go`**

```go
package system

import (
	"context"
	"errors"
	"fmt"
	"os/exec"
	"path/filepath"
	"strings"
	"sync"
	"syscall"
	"testing"
	"time"

	"example.com/miniosb/kube/kubelet"
	"example.com/miniosb/server/auth"
)

func TestShutdownClosesEverythingAndReapsSandboxProcesses(t *testing.T) {
	r := newRig(t)
	a := r.secrets["alpha"]
	port := freePort(t)
	cr := r.create(a, appEntry(port), "")
	r.running(a, cr.ID)
	appAddr := fmt.Sprintf("127.0.0.1:%d", port)
	eventually(t, "进程在监听", func() bool { return listening(appAddr) })
	hosts := []string{strings.TrimPrefix(r.sys.APIURL, "http://"), strings.TrimPrefix(r.sys.IngressURL, "http://"), strings.TrimPrefix(r.sys.ControlURL, "http://")}

	if err := r.sys.Stop(); err != nil {
		t.Fatal(err)
	}
	for _, h := range hosts {
		if listening(h) {
			t.Errorf("关机之后 %s 还在监听", h)
		}
	}
	if listening(appAddr) {
		t.Error("ReapOnExit 打开，关机之后沙箱进程还活着")
	}
	if err := r.sys.Stop(); err != nil { // 幂等
		t.Fatal(err)
	}
}

func TestWithoutReapingARestartOnTheSameDataDirCleansUpTheOrphans(t *testing.T) {
	shared := filepath.Join(t.TempDir(), "data")
	noReap := func(c *Config) { c.DataDir, c.ReapOnExit = shared, false }
	r1 := newRig(t, noReap)
	a := r1.secrets["alpha"]
	port := freePort(t)
	cr := r1.create(a, appEntry(port), "")
	r1.running(a, cr.ID)
	appAddr := fmt.Sprintf("127.0.0.1:%d", port)
	eventually(t, "进程在监听", func() bool { return listening(appAddr) })

	if err := r1.sys.Stop(); err != nil {
		t.Fatal(err)
	}
	// 控制面在内存里，随进程一起没了；沙箱进程却活着——没有任何对象指向它，没人能管它。
	if !listening(appAddr) {
		t.Fatal("ReapOnExit 关着，沙箱进程应该还活着")
	}
	t.Cleanup(func() { exec.Command("pkill", "-KILL", "-f", fmt.Sprintf("sys.serve=%s", appAddr)).Run() })

	// 新系统用同一个数据目录：kubelet 读到上一次留下的状态文件，API 里没有对应的 Pod，就是孤儿，杀掉。
	r2 := newRig(t, noReap)
	eventually(t, "孤儿被清理", func() bool { return !listening(appAddr) })
	eventually(t, "孤儿计数", func() bool { return r2.sys.Kubelet.Stats().Orphans == 1 }) // 计数在确认进程死透之后才加
	if c, _ := r2.get(r2.secrets["alpha"], cr.ID); c != 404 {
		t.Fatalf("新系统不认识旧的沙箱: %d", c)
	}
}

func TestTheControlPlaneIsNotReachableThroughTheFrontDoors(t *testing.T) {
	r := newRig(t)
	a := r.secrets["alpha"]
	for _, path := range []string{"/api/namespaces/default/pods", "/api/pods", "/api/namespaces/default/batchsandboxes"} {
		if c, b := fetch(t, "GET", r.sys.APIURL+path, "", auth.HeaderAPIKey, a); c == 200 {
			t.Errorf("生命周期 API 上能读到控制面 %s: %s", path, b)
		}
		if c, b := fetch(t, "GET", r.sys.IngressURL+path, ""); c == 200 {
			t.Errorf("ingress 上能读到控制面 %s: %s", path, b)
		}
	}
	// 控制面只在回环上。
	if !hostIsLoopback(strings.TrimPrefix(r.sys.ControlURL, "http://")) {
		t.Fatalf("控制面地址 %s", r.sys.ControlURL)
	}
}

func TestStopRightAfterStartIsPrompt(t *testing.T) {
	// 组件刚启动就被叫停：informer 和 kubelet 可能正好在拨号。关机不能因为“刚连上、还没发请求头”的连接而等上好几秒。
	for i := 0; i < 8; i++ {
		cfg := baseConfig(t)
		sys, err := Start(context.Background(), cfg)
		if err != nil {
			t.Fatal(err)
		}
		t0 := time.Now()
		if err := sys.Stop(); err != nil {
			t.Fatal(err)
		}
		if d := time.Since(t0); d > time.Second {
			t.Fatalf("第 %d 次：关机花了 %v", i, d)
		}
	}
}

func TestAComponentFailureShutsEverythingDownAndIsReported(t *testing.T) {
	r := newRig(t)
	hosts := []string{strings.TrimPrefix(r.sys.APIURL, "http://"), strings.TrimPrefix(r.sys.IngressURL, "http://"), strings.TrimPrefix(r.sys.ControlURL, "http://")}
	// 白盒：模拟一个组件报告了致命错误（比如监听的 socket 坏了）。
	r.wantStopErr = true
	r.sys.fail(errors.New("system: boom"))
	r.sys.fail(errors.New("system: second")) // 只记第一个
	done := make(chan error, 1)
	go func() { done <- r.sys.Wait() }()
	select {
	case err := <-done:
		if err == nil || !strings.Contains(err.Error(), "boom") || strings.Contains(err.Error(), "second") {
			t.Fatalf("%v", err)
		}
	case <-time.After(10 * time.Second):
		t.Fatal("组件失败之后系统没有关机：半死不活地继续服务，比崩溃更糟")
	}
	for _, h := range hosts {
		if listening(h) {
			t.Errorf("%s 还在监听", h)
		}
	}
}

func TestTheReaperForgetsProcessesThatExited(t *testing.T) {
	r := newRig(t)
	a := r.secrets["alpha"]
	cr := r.create(a, appEntry(freePort(t)), "")
	r.running(a, cr.ID)
	count := func() int { r.sys.reap.mu.Lock(); defer r.sys.reap.mu.Unlock(); return len(r.sys.reap.procs) }
	if count() != 1 {
		t.Fatalf("%d", count())
	}
	if c, _ := r.as(a, "DELETE", "/sandboxes/"+cr.ID, ""); c != 204 {
		t.Fatal(c)
	}
	eventually(t, "进程退出之后被忘掉（长期运行的系统不能让这张表只增不减）", func() bool { return count() == 0 })
}

func TestWaitReadyGivesUpWhenTheSystemHasStopped(t *testing.T) {
	cfg := baseConfig(t)
	sys, err := Start(context.Background(), cfg)
	if err != nil {
		t.Fatal(err)
	}
	if err := sys.Stop(); err != nil {
		t.Fatal(err)
	}
	// 节点可能在关机前注册过，也可能没有：把它删掉，模拟"没来得及注册"。
	_, _ = sys.Store.Delete("nodes", "default", "node-1")
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	if err := sys.WaitReady(ctx); err == nil || !strings.Contains(err.Error(), "stopped") {
		t.Fatalf("%v", err)
	}
}

// slowDier 是一个"收到 SIGKILL 之后过一会儿才真正退出"的假进程：用它能分清"发了信号"和"等到了进程退出"。
type slowDier struct {
	done chan struct{}
	mu   sync.Mutex
	sigs []syscall.Signal
}

func (p *slowDier) PID() int                 { return 1 }
func (p *slowDier) Done() <-chan struct{}    { return p.done }
func (p *slowDier) Exit() kubelet.ExitStatus { return kubelet.ExitStatus{} }
func (p *slowDier) Signal(sig syscall.Signal) error {
	p.mu.Lock()
	p.sigs = append(p.sigs, sig)
	p.mu.Unlock()
	if sig == syscall.SIGKILL {
		time.AfterFunc(300*time.Millisecond, func() { close(p.done) })
	}
	return nil
}

type slowRuntime struct{ procs []*slowDier }

func (r *slowRuntime) Start(kubelet.ProcSpec) (kubelet.Proc, error) {
	p := &slowDier{done: make(chan struct{})}
	r.procs = append(r.procs, p)
	return p, nil
}

func TestTheReaperKillsWithSIGKILLAndWaitsUntilTheProcessesAreReallyGone(t *testing.T) {
	rt := &slowRuntime{}
	r := newReaper(rt, true)
	for i := 0; i < 2; i++ {
		if _, err := r.Start(kubelet.ProcSpec{}); err != nil {
			t.Fatal(err)
		}
	}
	start := time.Now()
	r.finish()
	for i, p := range rt.procs {
		select {
		case <-p.done:
		default:
			t.Errorf("进程 %d：finish 返回时还没退出——关机之后它还在跑，和没杀一样", i)
		}
		p.mu.Lock()
		if len(p.sigs) != 1 || p.sigs[0] != syscall.SIGKILL {
			t.Errorf("进程 %d 收到的信号 %v，要的是一个 SIGKILL：关机时没有宽限期可以谈，也不能被忽略", i, p.sigs)
		}
		p.mu.Unlock()
	}
	if d := time.Since(start); d < 250*time.Millisecond {
		t.Errorf("finish 只用了 %v，说明没有等", d)
	}
}

func TestTheReaperLeavesProcessesAloneWhenNotToldToReap(t *testing.T) {
	rt := &slowRuntime{}
	r := newReaper(rt, false)
	if _, err := r.Start(kubelet.ProcSpec{}); err != nil {
		t.Fatal(err)
	}
	r.finish()
	rt.procs[0].mu.Lock()
	defer rt.procs[0].mu.Unlock()
	if len(rt.procs[0].sigs) != 0 {
		t.Fatalf("ReapOnExit=false 却发了信号：%v", rt.procs[0].sigs)
	}
}
```

运行：

```bash
gofmt -l system; go vet ./system && go test -count=1 -v ./system 2>&1 | grep -E '^(--- |ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestStartRefusesABadConfigurationAndSaysWhy (0.03s)
--- PASS: TestDefaultsAreForLocalDevelopmentOnly (0.00s)
--- PASS: TestAFailedStartLeavesNoListenerAndNoGoroutineBehind (0.21s)
--- PASS: TestShutdownClosesEverythingAndReapsSandboxProcesses (0.06s)
--- PASS: TestWithoutReapingARestartOnTheSameDataDirCleansUpTheOrphans (0.11s)
--- PASS: TestTheControlPlaneIsNotReachableThroughTheFrontDoors (0.02s)
--- PASS: TestStopRightAfterStartIsPrompt (0.02s)
--- PASS: TestAComponentFailureShutsEverythingDownAndIsReported (0.00s)
--- PASS: TestTheReaperForgetsProcessesThatExited (0.11s)
--- PASS: TestWaitReadyGivesUpWhenTheSystemHasStopped (0.00s)
--- PASS: TestTheReaperKillsWithSIGKILLAndWaitsUntilTheProcessesAreReallyGone (0.30s)
--- PASS: TestTheReaperLeavesProcessesAloneWhenNotToldToReap (0.00s)
--- PASS: TestTheWholeSystemFromCreateToExpiryAndGarbageCollection (1.69s)
--- PASS: TestRenewOnAccessKeepsABusySandboxAliveAndOnlyThat (5.86s)
--- PASS: TestRealExecdAndEgressSidecarBehindTheWholeSystem (2.04s)
--- PASS: TestASandboxAllocatedFromAWarmPoolIsReachableThroughTheIngress (0.18s)
--- PASS: TestAccessDoesNotExtendAnythingUnlessRenewOnAccessIsOn (2.08s)
--- PASS: TestOperatorLimitsApplyToEverySandbox (0.03s)
--- PASS: TestNodeNamePortRangeAndDataDirReachTheKubelet (0.09s)
PASS
ok  	example.com/miniosb/system	12.854s
```

### 配置、失败和关机

- `StartRefusesABadConfiguration…`：26 种坏配置，每一种都要**启动失败**，而且错误信息里要有说得清原因的那一段——没有数据目录、wildcard 路由、控制面绑 `0.0.0.0` / `:0` / 主机名 / `[::]` / 没有端口、无认证却监听所有网卡、签名密钥文件权限太松（也不能把密钥内容写进错误）、端口范围的五种坏法……还有对照组：无认证 + 回环可以，显式同意之后非回环可以，有认证的非回环可以，`localhost` 算回环，端口范围可以到 65536。
- `AFailedStartLeavesNoListener…`：四种失败（最后一个端口被占、装配到一半配置错、启动途中被取消）之后，端口全部可以重新绑，goroutine 数没有增加；然后同一组端口能正常启动。
- `Shutdown…`：`Stop` 之后三个监听都关了，沙箱进程被杀，`Stop` 幂等。
- `WithoutReapingARestart…`：**关掉 `ReapOnExit`**，系统停了，沙箱进程却活着——没有任何对象指向它，没人能管它。用同一个数据目录启动新系统：kubelet 读到上一次留下的状态文件，API 里没有对应的 Pod，就是孤儿，杀掉（`Orphans == 1`）。新系统不认识旧沙箱（404）。这是 O.19 的“重启后认领”和 O.32 的“控制面在内存里”拼起来的效果。
- `StopRightAfterStartIsPrompt`：连续 8 次“启动、立刻停”，每次关机不超过 1 秒。
- `ComponentFailure…`：模拟一个组件报告致命错误——系统关机，`Wait` 返回**第一个**错误，三个监听都关了。
- `TheReaperForgetsProcessesThatExited`、`WaitReadyGivesUpWhenTheSystemHasStopped`：reaper 的表会清；节点没来得及注册就关机了，`WaitReady` 不会等到天荒地老。
- `TheControlPlaneIsNotReachableThroughTheFrontDoors`：API 和 ingress 上都读不到控制面的任何资源。

## 第 5 步：命令 `miniosb`

`cmd/miniosb` 只做三件事：旗标填 `Config`、`Start`、等信号。其中三个细节：

- `-egress-env KEY=VALUE` 可以重复；`envList` 实现 `flag.Value`，没有等号就是用法错误（退出码 2，由 `flag` 包处理）。
- **就绪标记**：`WaitReady` 之后打印一行机器可读的 `miniosb ready api=… ingress=… control=…`。脚本和测试靠它知道可以开始了；`:0` 的端口也从这一行读到。
- `-reap-on-exit` 默认**开**。关掉它是有意的运维选择（见上面的重启测试），不是默认。

**新建 `cmd/miniosb/main.go`**

```go
// 命令 miniosb 把整个系统装进一个进程：生命周期 API、ingress、控制面、调度器、控制器、kubelet。
//
// 它和前面的 cmd/server、cmd/ingress 并不冲突：那两个是"拆开部署"时用的，这个是"一台机器跑起来"用的。
package main

import (
	"context"
	"flag"
	"fmt"
	"log/slog"
	"os"
	"os/signal"
	"strings"
	"syscall"
	"time"

	"example.com/miniosb/server"
	"example.com/miniosb/system"
)

// envList 实现 flag.Value：-egress-env K=V 可以重复。
type envList map[string]string

func (e envList) String() string { return fmt.Sprint(map[string]string(e)) }
func (e envList) Set(s string) error {
	k, v, ok := strings.Cut(s, "=")
	if !ok || k == "" {
		return fmt.Errorf("want KEY=VALUE, got %q", s)
	}
	e[k] = v
	return nil
}

func main() {
	var cfg system.Config
	flag.StringVar(&cfg.DataDir, "data-dir", "", "kubelet 的数据目录（Pod 工作目录、日志、状态文件）。必填")
	flag.StringVar(&cfg.APIAddr, "addr", "127.0.0.1:8080", "生命周期 API 的监听地址")
	flag.StringVar(&cfg.IngressAddr, "ingress-addr", "127.0.0.1:28888", "数据面入口的监听地址")
	flag.StringVar(&cfg.ControlAddr, "control-addr", "127.0.0.1:0", "控制面（apiserver）的监听地址；没有认证，只允许回环地址")
	flag.StringVar(&cfg.PublicAddress, "ingress-address", "", "ingress 对外的地址（host[:port]）；默认用 -ingress-addr 实际监听的地址")
	flag.StringVar(&cfg.ProxyAddress, "proxy-address", "", "API 对外的地址（host[:port]），服务端代理用；默认用 -addr 实际监听的地址")
	mode := flag.String("route-mode", "uri", "访问地址的形式：uri 或 header")
	flag.StringVar(&cfg.APIKeysFile, "api-keys", "", "API 密钥文件（只含哈希）。不给 = 不认证，这时 -addr 必须是回环地址")
	flag.BoolVar(&cfg.AllowAnonymous, "allow-anonymous", false, "明确同意无认证的 API 监听在非回环地址上")
	flag.StringVar(&cfg.SignKeysFile, "sign-keys-file", "", "签名密钥文件（权限 0600）；给了才支持签名链接，ingress 也用它验签")
	flag.StringVar(&cfg.SignKeyID, "sign-key-id", "", "签发时用哪个密钥")
	flag.DurationVar(&cfg.MaxSignedTTL, "max-signed-ttl", time.Hour, "签名链接最长能活多久")
	flag.BoolVar(&cfg.RequireSecureAccess, "require-secure-access", false, "所有新沙箱都要求访问令牌")
	flag.IntVar(&cfg.MaxSandboxes, "max-sandboxes", 0, "每个租户同时活跃的沙箱数上限；0 = 不限")
	flag.DurationVar(&cfg.MaxTimeout, "max-timeout", 24*time.Hour, "创建时 timeout 的上限；0 = 不限")
	auditPath := flag.String("audit-log", "", "审计日志文件（JSON 行，追加写，权限 0600）；不给 = 写到标准错误")
	flag.BoolVar(&cfg.RenewOnAccess, "renew-on-access", false, "被访问的沙箱自动续期")
	flag.StringVar(&cfg.NodeName, "node-name", "node-1", "本节点的名字")
	flag.IntVar(&cfg.PortLo, "port-lo", 0, "沙箱容器可用的宿主机端口范围起点（含）；默认 20000")
	flag.IntVar(&cfg.PortHi, "port-hi", 0, "范围终点（不含）；默认 30000")
	flag.BoolVar(&cfg.ReapOnExit, "reap-on-exit", true, "退出时杀掉所有沙箱进程。关掉的话它们会继续跑，下次用同一个 -data-dir 启动时被当作孤儿清理")
	egress := flag.String("egress-bin", "", "出站控制 sidecar 的可执行文件（cmd/egress 编译出来的）；不给 = 带 networkPolicy 的创建请求回 501")
	egressEnv := envList{}
	flag.Var(egressEnv, "egress-env", "给 sidecar 的环境变量 KEY=VALUE，可重复（EGRESS_MODE、EGRESS_DNS_UPSTREAM……）")
	verbose := flag.Bool("v", false, "输出调试日志（控制器和 kubelet 的细节）")
	flag.Parse()

	lvl := slog.LevelInfo
	if *verbose {
		lvl = slog.LevelDebug
	}
	cfg.Logger = slog.New(slog.NewTextHandler(os.Stderr, &slog.HandlerOptions{Level: lvl}))
	cfg.RouteMode = server.RouteMode(*mode)
	if *egress != "" {
		cfg.EgressCommand = []string{*egress}
		cfg.EgressEnv = egressEnv
	}
	cfg.AuditOut = os.Stderr
	if *auditPath != "" {
		f, err := os.OpenFile(*auditPath, os.O_APPEND|os.O_CREATE|os.O_WRONLY, 0o600)
		if err != nil {
			fmt.Fprintln(os.Stderr, err)
			os.Exit(1)
		}
		defer f.Close()
		cfg.AuditOut = f
	}

	ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
	defer stop()
	sys, err := system.Start(ctx, cfg)
	if err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
	rctx, cancel := context.WithTimeout(ctx, 30*time.Second)
	if err := sys.WaitReady(rctx); err != nil {
		cfg.Logger.Warn("node did not register in time; sandboxes stay Pending until it does", "err", err)
	}
	cancel()
	// 一行机器可读的就绪标记，脚本据此知道可以开始了。
	fmt.Printf("miniosb ready api=%s ingress=%s control=%s\n", sys.APIURL, sys.IngressURL, sys.ControlURL)
	if err := sys.Wait(); err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
}
```

**新建 `cmd/miniosb/main_test.go`**

```go
package main

import (
	"bufio"
	"context"
	"fmt"
	"io"
	"net/http"
	"os"
	"os/exec"
	"path/filepath"
	"regexp"
	"strings"
	"syscall"
	"testing"
	"time"
)

var readyLine = regexp.MustCompile(`^miniosb ready api=(\S+) ingress=(\S+) control=(\S+)$`)

// 真的把二进制编译出来跑：flag 是不是接对了、就绪标记有没有打印、SIGTERM 能不能干净退出，只有这样才能回答。
func TestTheBinaryStartsServesAndStopsOnSIGTERM(t *testing.T) {
	bin := filepath.Join(t.TempDir(), "miniosb")
	if b, err := exec.Command("go", "build", "-o", bin, "example.com/miniosb/cmd/miniosb").CombinedOutput(); err != nil {
		t.Fatalf("%v\n%s", err, b)
	}
	cmd := exec.Command(bin, "-data-dir", filepath.Join(t.TempDir(), "data"), "-addr", "127.0.0.1:0", "-ingress-addr", "127.0.0.1:0")
	out, _ := cmd.StdoutPipe()
	cmd.Stderr = io.Discard
	if err := cmd.Start(); err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() { cmd.Process.Kill() })

	lines := make(chan string, 1)
	go func() {
		sc := bufio.NewScanner(out)
		for sc.Scan() {
			lines <- sc.Text()
		}
	}()
	var m []string
	select {
	case l := <-lines:
		if m = readyLine.FindStringSubmatch(l); m == nil {
			t.Fatalf("就绪标记不对: %q", l)
		}
	case <-time.After(20 * time.Second):
		t.Fatal("没有等到就绪标记")
	}
	api := m[1]
	resp, err := http.Get(api + "/health")
	if err != nil {
		t.Fatal(err)
	}
	resp.Body.Close()
	if resp.StatusCode != 200 {
		t.Fatalf("%d", resp.StatusCode)
	}
	if !strings.HasPrefix(m[3], "http://127.0.0.1:") {
		t.Fatalf("控制面地址: %s", m[3])
	}

	cmd.Process.Signal(syscall.SIGTERM)
	done := make(chan error, 1)
	go func() { done <- cmd.Wait() }()
	select {
	case err := <-done:
		if err != nil {
			t.Fatalf("SIGTERM 之后应该以 0 退出: %v", err)
		}
	case <-time.After(15 * time.Second):
		t.Fatal("SIGTERM 之后没有退出")
	}
	if _, err := http.Get(api + "/health"); err == nil {
		t.Fatal("退出之后 API 还在服务")
	}
}

// sandboxProcessAlive 按独特的命令行找沙箱里的进程。
func sandboxProcessAlive(marker string) bool {
	return exec.Command("pgrep", "-f", marker).Run() == nil
}

// start 启动二进制，返回 API 地址和停止函数（发 SIGTERM 并等它退出）。
func start(t *testing.T, args ...string) (api string, stop func()) {
	t.Helper()
	bin := filepath.Join(t.TempDir(), "miniosb")
	if b, err := exec.Command("go", "build", "-o", bin, "example.com/miniosb/cmd/miniosb").CombinedOutput(); err != nil {
		t.Fatalf("%v\n%s", err, b)
	}
	args = append([]string{"-data-dir", filepath.Join(t.TempDir(), "data"), "-addr", "127.0.0.1:0", "-ingress-addr", "127.0.0.1:0"}, args...)
	cmd := exec.Command(bin, args...)
	out, _ := cmd.StdoutPipe()
	cmd.Stderr = io.Discard
	if err := cmd.Start(); err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() { cmd.Process.Kill() })
	line := make(chan string, 1)
	go func() {
		sc := bufio.NewScanner(out)
		for sc.Scan() {
			line <- sc.Text()
		}
	}()
	select {
	case l := <-line:
		m := readyLine.FindStringSubmatch(l)
		if m == nil {
			t.Fatalf("就绪标记不对: %q", l)
		}
		api = m[1]
	case <-time.After(20 * time.Second):
		t.Fatal("没有等到就绪标记")
	}
	return api, func() {
		cmd.Process.Signal(syscall.SIGTERM)
		done := make(chan error, 1)
		go func() { done <- cmd.Wait() }()
		select {
		case err := <-done:
			if err != nil {
				t.Fatalf("SIGTERM 之后应该以 0 退出: %v", err)
			}
		case <-time.After(15 * time.Second):
			t.Fatal("SIGTERM 之后没有退出")
		}
	}
}

func createSleeper(t *testing.T, api, marker string) {
	t.Helper()
	body := `{"image":{"uri":"x"},"entrypoint":["sleep","` + marker + `"],"resourceLimits":{"cpu":"100m","memory":"64Mi"},"timeout":3600}`
	resp, err := http.Post(api+"/sandboxes", "application/json", strings.NewReader(body))
	if err != nil {
		t.Fatal(err)
	}
	resp.Body.Close()
	if resp.StatusCode != 202 {
		t.Fatalf("创建: %d", resp.StatusCode)
	}
	for deadline := time.Now().Add(20 * time.Second); !sandboxProcessAlive(marker); {
		if time.Now().After(deadline) {
			t.Fatal("沙箱进程没有起来")
		}
		time.Sleep(50 * time.Millisecond)
	}
}

func TestTheBinaryKillsSandboxProcessesOnExitByDefaultAndNotWhenToldNotTo(t *testing.T) {
	// 用测试进程的 pid 拼一个独一无二的命令行参数，pgrep 只会找到我们自己启动的 sleep。
	m1, m2 := fmt.Sprintf("%d.5", os.Getpid()), fmt.Sprintf("%d.6", os.Getpid())
	api, stop := start(t)
	createSleeper(t, api, m1)
	stop()
	if sandboxProcessAlive(m1) {
		t.Fatal("默认 -reap-on-exit=true：退出之后沙箱进程不该还活着")
	}

	api, stop = start(t, "-reap-on-exit=false")
	createSleeper(t, api, m2)
	t.Cleanup(func() { exec.Command("pkill", "-KILL", "-f", "sleep "+m2).Run() })
	stop()
	if !sandboxProcessAlive(m2) {
		t.Fatal("-reap-on-exit=false：沙箱进程应该还活着")
	}
}

func TestTheBinaryRefusesBadFlagsAndSaysWhich(t *testing.T) {
	bin := filepath.Join(t.TempDir(), "miniosb")
	if b, err := exec.Command("go", "build", "-o", bin, "example.com/miniosb/cmd/miniosb").CombinedOutput(); err != nil {
		t.Fatalf("%v\n%s", err, b)
	}
	data := filepath.Join(t.TempDir(), "data")
	for name, c := range map[string]struct {
		args []string
		code int
		want string
	}{
		"没有 -data-dir":        {nil, 1, "DataDir is required"},
		"wildcard 路由":         {[]string{"-data-dir", data, "-route-mode", "wildcard"}, 1, "wildcard"},
		"密钥文件不存在":             {[]string{"-data-dir", data, "-api-keys", "/nonexistent/keys"}, 1, "no such file"},
		"签名密钥文件不存在":           {[]string{"-data-dir", data, "-sign-keys-file", "/nonexistent/sign"}, 1, "no such file"},
		"-egress-env 覆盖服务端变量": {[]string{"-data-dir", data, "-egress-bin", "/bin/true", "-egress-env", "EGRESS_AUTH_TOKEN=x"}, 1, "must not set"},
		"-egress-env 没有等号":    {[]string{"-data-dir", data, "-egress-env", "oops"}, 2, "want KEY=VALUE"},
		"无认证监听所有网卡":           {[]string{"-data-dir", data, "-addr", "0.0.0.0:0"}, 1, "anonymous"},
		"控制面绑所有网卡":            {[]string{"-data-dir", data, "-control-addr", "0.0.0.0:0"}, 1, "loopback"},
		"端口范围颠倒":              {[]string{"-data-dir", data, "-port-lo", "5000", "-port-hi", "4000"}, 1, "bad port range"},
		"负的配额":                {[]string{"-data-dir", data, "-max-sandboxes", "-1"}, 1, "negative MaxSandboxes"},
		"审计日志打不开":             {[]string{"-data-dir", data, "-audit-log", "/nonexistent/dir/audit.log"}, 1, "no such file"},
	} {
		ctx, cancel := context.WithTimeout(context.Background(), 20*time.Second) // 该拒绝的没拒绝、反而启动了，不能让测试挂在那里
		// 先给两个“随机端口”，同一个旗标后面出现的会覆盖它：测试之间、和本机上别的东西之间都不抢固定端口。
		args := append([]string{"-addr", "127.0.0.1:0", "-ingress-addr", "127.0.0.1:0"}, c.args...)
		b, err := exec.CommandContext(ctx, bin, args...).CombinedOutput()
		cancel()
		ee, ok := err.(*exec.ExitError)
		if !ok || ee.ExitCode() != c.code || !strings.Contains(string(b), c.want) {
			t.Errorf("%s: %v\n%s", name, err, b)
		}
	}
}

func TestTheBinaryWritesTheAuditLogWhereItIsToldWithOwnerOnlyPermissions(t *testing.T) {
	logPath := filepath.Join(t.TempDir(), "audit.log")
	api, stop := start(t, "-audit-log", logPath)
	resp, err := http.Get(api + "/sandboxes")
	if err != nil {
		t.Fatal(err)
	}
	resp.Body.Close()
	stop()
	b, err := os.ReadFile(logPath)
	if err != nil || !strings.Contains(string(b), `"route":"GET /sandboxes"`) {
		t.Fatalf("%v %s", err, b)
	}
	if st, _ := os.Stat(logPath); st.Mode().Perm() != 0o600 {
		t.Fatalf("审计日志权限 %o", st.Mode().Perm())
	}
}

func TestTheBinaryOnlyAcceptsANetworkPolicyWhenAnEgressBinaryIsConfigured(t *testing.T) {
	create := func(api string) int {
		body := `{"image":{"uri":"x"},"entrypoint":["sleep","1"],"resourceLimits":{"cpu":"100m","memory":"64Mi"},"timeout":3600,"networkPolicy":{}}`
		resp, err := http.Post(api+"/sandboxes", "application/json", strings.NewReader(body))
		if err != nil {
			t.Fatal(err)
		}
		resp.Body.Close()
		return resp.StatusCode
	}
	api, stop := start(t)
	if c := create(api); c != 501 {
		t.Errorf("没配 -egress-bin：想要 501（写了就一定执行，做不到就明确拒绝），得到 %d", c)
	}
	stop()
	api, stop = start(t, "-egress-bin", "/bin/true")
	if c := create(api); c != 202 {
		t.Errorf("配了 -egress-bin：想要 202，得到 %d", c)
	}
	stop()
}
```

运行：

```bash
gofmt -l cmd; go vet ./cmd/miniosb && go test -count=1 -v ./cmd/miniosb 2>&1 | grep -E '^(--- |ok|FAIL|PASS)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestTheBinaryStartsServesAndStopsOnSIGTERM (0.55s)
--- PASS: TestTheBinaryKillsSandboxProcessesOnExitByDefaultAndNotWhenToldNotTo (1.20s)
--- PASS: TestTheBinaryRefusesBadFlagsAndSaysWhich (0.59s)
--- PASS: TestTheBinaryWritesTheAuditLogWhereItIsToldWithOwnerOnlyPermissions (0.59s)
--- PASS: TestTheBinaryOnlyAcceptsANetworkPolicyWhenAnEgressBinaryIsConfigured (1.07s)
PASS
ok  	example.com/miniosb/cmd/miniosb	4.017s
```

命令层的测试是**真把二进制编译出来跑**的：

- 启动、打印就绪标记、`/health` 通、SIGTERM 之后以 0 退出、API 不再服务。
- 十种坏旗标，每种以非 0 退出并说清原因——包括 `-route-mode wildcard`、`-egress-env` 覆盖服务端变量、`-addr 0.0.0.0:0` 无认证、`-control-addr 0.0.0.0:0`。这些测试存在是因为**旗标到 `Config` 的接线**是最容易悄悄断掉的地方：旗标解析了、值丢了，二进制照常启动，只是行为不对。
- `-reap-on-exit` 默认开（退出后沙箱进程没了）、显式关掉则进程还在。用测试进程的 pid 拼一个独一无二的命令行参数去 `pgrep`——不会误杀别人的 `sleep`。
- 没配 `-egress-bin` 时带 `networkPolicy` 的创建是 501，配了是 202。
- `-audit-log` 写到指定文件，权限是 0600。

## 第 6 步：跑起来看

一个脚本，在独立的网络命名空间里：生成 API 密钥和签名密钥；启动假上游 DNS；启动 **一个** `miniosb`（带 egress sidecar 配置）；然后全程用 `curl`——

1. 不带密钥：401；
2. 创建：沙箱里跑**真的 execd**，出站只放行 `pypi.org`，要求访问令牌；
3. 经服务端代理在沙箱里跑一条命令（只带 API 密钥）；
4. 从沙箱的 DNS 代理问两个名字；
5. 删除，execd 和 sidecar 一起退出；
6. 审计日志里数一数 API 密钥出现的次数。

**新建 `demo/system-demo.sh`**

```bash
#!/usr/bin/env bash
# 演示（O.32）：一个 miniosb 进程 + 真的 execd 与 egress sidecar，用 curl 走完整个故事。
# 在独立的网络命名空间里跑：execd 固定监听 44772，不要和本机上别的东西抢端口。
set -euo pipefail
cd "$(dirname "$0")/.."
BIN=$(mktemp -d)
go build -o $BIN ./cmd/miniosb ./cmd/execd ./cmd/egress ./cmd/apikey ./cmd/fakedns ./cmd/dnsq
export BIN
exec unshare -n bash -c '
set -euo pipefail
python3 - <<PY
import fcntl,socket,struct
s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM)
fcntl.ioctl(s,0x8914,struct.pack("16sh",b"lo",0x41))
PY
W=$(mktemp -d); trap "kill \$(jobs -p) 2>/dev/null; rm -rf $W $BIN" EXIT
echo "== 生成 API 密钥（只显示这一次）与签名密钥"
$BIN/apikey -id demo -tenant acme 2>/dev/null >$W/key.out
KEY=$(sed -n 1p $W/key.out); echo "{\"keys\":[$(sed -n 2p $W/key.out)]}" >$W/api.keys; chmod 600 $W/api.keys
echo "k=$(head -c32 /dev/urandom | base64)" >$W/sign.keys; chmod 600 $W/sign.keys

$BIN/fakedns -listen 127.0.0.1:15354 pypi.org=127.0.0.3 evil.example=127.0.0.4 2>/dev/null &
echo "== 启动 miniosb（apiserver + 调度器 + 控制器 + kubelet + ingress + 生命周期 API，一个进程）"
$BIN/miniosb -data-dir $W/data -addr 127.0.0.1:8080 -ingress-addr 127.0.0.1:28888 -api-keys $W/api.keys -sign-keys-file $W/sign.keys \
  -egress-bin $BIN/egress -egress-env EGRESS_MODE=dns -egress-env EGRESS_DNS_ADDR=127.0.0.1:15353 -egress-env EGRESS_UPSTREAM=127.0.0.1:15354 \
  -audit-log $W/audit.log >$W/miniosb.out 2>$W/miniosb.err &
for _ in $(seq 1 100); do grep -q "miniosb ready" $W/miniosb.out 2>/dev/null && break || sleep 0.1; done
cat $W/miniosb.out
API=http://127.0.0.1:8080; H="Open-Sandbox-Api-Key: $KEY"
j() { curl -s -H "$H" -H "Content-Type: application/json" "$@"; }

echo "== 不带密钥：401"; curl -s -o /dev/null -w "  HTTP %{http_code}\n" $API/sandboxes
echo "== 创建：沙箱里跑真的 execd，出站只放行 pypi.org，要求访问令牌"
ID=$(j -X POST $API/sandboxes -d "{\"image\":{\"uri\":\"execd\"},\"entrypoint\":[\"$BIN/execd\",\"-addr\",\"127.0.0.1:44772\"],\"resourceLimits\":{\"cpu\":\"100m\",\"memory\":\"64Mi\"},\"timeout\":3600,\"secureAccess\":true,\"networkPolicy\":{\"egress\":[{\"action\":\"allow\",\"target\":\"pypi.org\"}]}}" | tee /dev/stderr | jq -r .id)
echo
for _ in $(seq 1 100); do [ "$(j $API/sandboxes/$ID | jq -r .status.state)" = Running ] && break || sleep 0.1; done
echo "== 状态"; j $API/sandboxes/$ID | jq -c "{id, state: .status.state, networkPolicy}"
echo "== 服务端代理：只有 API 密钥，两把令牌由服务端放"
j -X POST $API/sandboxes/$ID/proxy/44772/command -d "{\"command\":\"echo 我在沙箱里: \$(hostname) \$((6*7))\"}" | head -c 400; echo
echo "== 出站（DNS 层）：放行的名字解析得到，其它的没有"
$BIN/dnsq -server 127.0.0.1:15353 pypi.org evil.example
echo "== 删除；进程和 sidecar 一起退出"
curl -s -o /dev/null -w "  DELETE HTTP %{http_code}\n" -X DELETE -H "$H" $API/sandboxes/$ID
for _ in $(seq 1 100); do [ "$(curl -s -o /dev/null -w "%{http_code}" -H "$H" $API/sandboxes/$ID)" = 404 ] && break || sleep 0.1; done
echo "  GET -> $(curl -s -o /dev/null -w "%{http_code}" -H "$H" $API/sandboxes/$ID)"
(exec 3<>/dev/tcp/127.0.0.1/44772) 2>/dev/null && echo "  execd 还在监听" || echo "  execd 已经退出"
echo "== 审计日志（节选；没有任何密钥或令牌）"
cut -c1-170 $W/audit.log | head -4
grep -c "$KEY" $W/audit.log || true
kill -TERM $(jobs -p | head -1) 2>/dev/null || true
'
```

运行：

```bash
bash demo/system-demo.sh 2>&1 | grep -v '^$' | cut -c1-230
```

你应该看到（节选，时间/数字会略有出入）：

```
== 生成 API 密钥（只显示这一次）与签名密钥
== 启动 miniosb（apiserver + 调度器 + 控制器 + kubelet + ingress + 生命周期 API，一个进程）
miniosb ready api=http://127.0.0.1:8080 ingress=http://127.0.0.1:28888 control=http://127.0.0.1:34917
== 不带密钥：401
  HTTP 401
== 创建：沙箱里跑真的 execd，出站只放行 pypi.org，要求访问令牌
{"id":"5f1a0eff-0f5d-473e-927b-2a99cdcdd568","status":{"state":"Pending","reason":"sandbox_accepted","message":"sandbox creation accepted","lastTransitionAt":"2026-10-24T04:59:03.595559462Z"},"expiresAt":"2026-10-24T05:59:03.59344
== 状态
{"id":"5f1a0eff-0f5d-473e-927b-2a99cdcdd568","state":"Running","networkPolicy":{"defaultAction":"deny","egress":[{"action":"allow","target":"pypi.org"}]}}
== 服务端代理：只有 API 密钥，两把令牌由服务端放
data: {"type":"init","text":"cmd-fcb47b292ea048d1","timestamp":1792817944738}
data: {"type":"stdout","text":"我在沙箱里: vm 42\n","timestamp":1792817944742}
data: {"type":"execution_complete","exit_code":0,"execution_time":4,"timestamp":1792817944742}
== 出站（DNS 层）：放行的名字解析得到，其它的没有
pypi.org             -> 127.0.0.3
evil.example         -> NXDOMAIN
== 删除；进程和 sidecar 一起退出
  DELETE HTTP 204
  GET -> 404
  execd 已经退出
== 审计日志（节选；没有任何密钥或令牌）
{"time":"2026-10-24T12:59:03.585339747+08:00","level":"WARN","msg":"audit","event_time":"2026-10-24T12:59:03.585335715+08:00","request_id":"15fafb83582c81fc","authenticat
{"time":"2026-10-24T12:59:03.596096989+08:00","level":"INFO","msg":"audit","event_time":"2026-10-24T12:59:03.596093232+08:00","request_id":"b264c62263cec073","authenticat
{"time":"2026-10-24T12:59:03.612986561+08:00","level":"INFO","msg":"audit","event_time":"2026-10-24T12:59:03.612984207+08:00","request_id":"1255f7eb519600cc","authenticat
{"time":"2026-10-24T12:59:03.723754816+08:00","level":"INFO","msg":"audit","event_time":"2026-10-24T12:59:03.723751272+08:00","request_id":"4546ae868885c4dd","authenticat
0
```

## 第 7 步：重复运行与竞态

真进程、真端口、真时钟、十几个 goroutine 的装配与拆除——最怕十次里出一次。再加上 `ingress`（装配用到了它的 `Shutdown`），一起带 `-race` 跑三遍。

**第一次这样跑，就在 `ingress` 里抓到一个早在 O.25 就写下的测试竞态**：`TestAccessControlRunsBeforeTheBackendIsDialed` 偶发失败，`WSOpened` 是 1 而不是 2。

原因不在代码里，在测试里：`Proxy` 在 `ws.Accept` 写出 `101 Switching Protocols` **之后**才给 `WSOpened` 加一。客户端的 `Dial` 读到 101 就返回了，测试紧接着读计数——这时服务端那一行也许还没执行。普通构建下窗口小到看不见，`-race` 把一切拖慢，窗口就露出来了。

怎么修：**不要把计数提前**（那会把失败的 Accept 也算成"打开了"），而是让测试像同一个文件里别的断言那样用 `eventually` 等计数。同文件里另外几处读 `WSOpened` 的断言都是在一次消息回显**之后**读的——回显证明转发已经开始，计数一定先加过了，所以没有这个问题。

**修改 `ingress/ws_proxy_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	if st := r.p.Stats(); st.Denied != 3 || st.WSOpened != 2 {
		t.Fatalf("%+v", st)
	}
}
```

新：

```go
	// 计数在 Accept 写出 101 之后才加：客户端的 Dial 已经返回了，这一行可能还没执行（-race 下偶尔能看到）。
	eventually(t, "两个会话都计入", func() bool { return r.p.Stats().WSOpened == 2 })
	if st := r.p.Stats(); st.Denied != 3 || st.WSOpened != 2 {
		t.Fatalf("%+v", st)
	}
}
```

运行：

```bash
go test -race -count=3 ./system ./cmd/miniosb ./ingress 2>&1 | tail -8
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/system	38.841s
ok  	example.com/miniosb/cmd/miniosb	13.953s
ok  	example.com/miniosb/ingress	19.744s
```

## 第 8 步：变异验证

装配代码的变异和算法代码不同：大多数变异不是“改错一个比较”，而是**“忘了接线”**——旗标没传给配置、配置没传给组件、组件没注册到 Manager。这类错误编译器看不见，单个零件的测试也看不见（零件自己是对的），只有“从外面把整个系统用一遍”的测试才抓得住。

80 个变异（其中 8 个预期存活），每个都写明了该由哪个测试抓住（`-run` 的模式）。分组：

- **配置校验**：不要求数据目录、wildcard 也放行、五个“负数”各差一、端口范围的四种边界（起点 0、空范围、终点 65536 / 65537）、无认证监听的三种拆法、控制面不要求回环、`hostIsLoopback` 的四处、默认值被改成不安全的；
- **接线**：签名密钥读了不用、密钥 ID 不传、API 不接认证、配额不接、操作员限制不传、ingress 模式映射错、不验签、不接续期、续期间隔不传、endpoint 地址给错、没有 DataPlane、审计不接、sidecar 命令不传、节点名 / 端口范围 / 数据目录不传给 kubelet、kubelet 不经 reaper、不装调度器 / 预热池控制器；
- **失败与关机**：装配失败不撤销、不关监听、等同步时被取消不关监听、组件失败不关机、只记最后一个错误、正常关机也当失败、`Shutdown` 代替 `Close`、`WaitReady` 不看停没停、reaper 的四处；
- **命令层**：旗标默认值、旗标不传给配置、等号不检查、审计文件的权限、就绪标记、出错的退出码。

**新建 `demo/mutate-system.sh`**

```bash
#!/usr/bin/env bash
# 变异测试（O.32）：逐个拆掉总装代码（system 包、cmd/miniosb）里的一条保护，确认测试套件会变红。
# 每一条都写明"该由哪个测试抓住"（-run 的模式）：先想后跑，抓不住就是测试的缺口，不是变异的问题。
set -u
src=$(cd "$(dirname "$0")/.." && pwd)
rc=0

# 去掉了 reaper 的变异会让沙箱进程在测试结束后继续活着（这正是 reaper 存在的理由）。每个变异之后扫一遍，
# 免得跑完脚本在机器上留下一堆孤儿进程。注意：这会杀掉所有 system 测试的应用进程，变异跑的时候别同时跑 system 的测试。
sweep() { pkill -9 -f 'system[.]test -sys[.]serve=' 2>/dev/null; return 0; }

run() { # run <文件(相对仓库根)> <测试包> <sed 表达式> <描述> <期望:catch|survive> [-run 的模式]
  local file=$1 pkg=$2 expr=$3 desc=$4 want=$5 pat=${6:-.} tmp
  tmp=$(mktemp -d)
  mkdir -p "$tmp/m" && cp -r "$src/go.mod" "$src/kube" "$src/internal" "$src/ingress" "$src/egress" "$src/execd" "$src/server" "$src/cmd" "$src/system" "$tmp/m/"
  sed -i "$expr" "$tmp/m/$file"
  if diff -q "$src/$file" "$tmp/m/$file" >/dev/null; then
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
  sweep
  rm -rf "$tmp"
}
try() { run "$2" "$3" "$4" "$1" catch "${5:-.}"; }
survives() { run "$2" "$3" "$4" "$1" survive "${5:-.}"; }

C=system/config.go
Y=system/system.go
P=./system/
CFG='Refuses|Defaults'

# ---- 配置校验（config.go）----
try "不要求 DataDir" $C $P 's/if c.DataDir == "" {/if false {/' $CFG
try "wildcard 路由也放行" $C $P 's/case server.RouteURI, server.RouteHeader:/case server.RouteURI, server.RouteHeader, server.RouteWildcard:/; /^\tcase server.RouteWildcard:$/,+1d' $CFG
try "负的配额差一（-1 被接受）" $C $P 's/c.MaxSandboxes < 0/c.MaxSandboxes < -1/' $CFG
try "负的最大超时差一" $C $P 's/c.MaxTimeout < 0/c.MaxTimeout < -1/' $CFG
try "负的续期间隔差一" $C $P 's/c.RenewMinInterval < 0/c.RenewMinInterval < -1/' $CFG
try "端口范围起点可以是 0" $C $P 's/0 < c.PortLo \&\&/0 <= c.PortLo \&\&/' $CFG
try "空的端口范围被接受" $C $P 's/c.PortLo < c.PortHi \&\&/c.PortLo <= c.PortHi \&\&/' $CFG
try "端口范围的终点 65536 被拒绝" $C $P 's/c.PortHi <= 65536/c.PortHi < 65536/' $CFG
try "端口范围的终点 65537 被接受" $C $P 's/c.PortHi <= 65536/c.PortHi <= 65537/' $CFG
try "有签名密钥 ID 却没有文件不报错" $C $P 's/if c.SignKeyID != "" \&\& c.SignKeysFile == "" {/if false {/' $CFG
try "无认证监听非回环：不检查" $C $P 's/if c.APIKeysFile == "" \&\& !c.AllowAnonymous {/if false {/' $CFG
try "无认证监听非回环：显式同意也不放行" $C $P 's/if c.APIKeysFile == "" \&\& !c.AllowAnonymous {/if c.APIKeysFile == "" {/' $CFG
try "有认证也要求回环" $C $P 's/if c.APIKeysFile == "" \&\& !c.AllowAnonymous {/if !c.AllowAnonymous {/' $CFG
try "控制面不要求回环" $C $P 's/if !hostIsLoopback(c.ControlAddr) {/if false {/' $CFG
try "解析不出 host:port 时当作回环" $C $P '/^func hostIsLoopback/,/^}/ s/return false/return true/' $CFG
try "localhost 不再算回环" $C $P 's/host == "localhost"/host == "localhostx"/' $CFG
try "任何合法 IP 都算回环" $C $P 's/return ip != nil \&\& ip.IsLoopback()/return ip != nil/' $CFG
try "默认的 API 地址监听所有网卡" $C $P 's/c.APIAddr = "127.0.0.1:8080"/c.APIAddr = "0.0.0.0:8080"/' $CFG
try "默认的控制面地址监听所有网卡" $C $P 's/c.ControlAddr = "127.0.0.1:0"/c.ControlAddr = "0.0.0.0:0"/' $CFG
try "默认的路由模式改成 header" $C $P 's/c.RouteMode = server.RouteURI/c.RouteMode = server.RouteHeader/' 'Defaults|WholeSystem'
try "默认节点名改了" $C $P 's/c.NodeName = "node-1"/c.NodeName = "node-2"/' 'Defaults'

# ---- 装配（system.go）----
try "签名密钥文件读了不用" $Y $P 's/verifier, signID = v, id/verifier, signID = v, id; verifier, signID = nil, ""/' 'WholeSystem'
try "不把配置里的签名密钥 ID 传给加载函数" $Y $P 's/ingress.LoadKeyFile(cfg.SignKeysFile, cfg.SignKeyID)/ingress.LoadKeyFile(cfg.SignKeysFile, "")/' 'Refuses'
try "API 不接认证" $Y $P 's/sopt.Auth = store/_ = store/' 'WholeSystem|ControlPlane'
try "配额不接" $Y $P 's/if cfg.MaxSandboxes > 0 {/if false {/' 'WholeSystem'
survives "配额的判断写成 >= 0（quota 自己就把 0 当作不限，这里的 > 0 只是少包一层）" $Y $P 's/if cfg.MaxSandboxes > 0 {/if cfg.MaxSandboxes >= 0 {/' 'WholeSystem|RealExecd'
try "操作员的 RequireSecureAccess 不传给 handler" $Y $P 's/RequireSecureAccess: cfg.RequireSecureAccess/RequireSecureAccess: false/' 'OperatorLimits'
try "操作员的 MaxTimeout 不传给 handler" $Y $P 's/MaxTimeoutSeconds: int(cfg.MaxTimeout.Seconds())/MaxTimeoutSeconds: 0/' 'OperatorLimits'
try "ingress 的 URI/header 模式映射错了" $Y $P 's/iopt.Mode = ingress.ModeURI/iopt.Mode = ingress.ModeHeader/' 'WholeSystem'
try "ingress 不验签" $Y $P 's/iopt := ingress.Options{Provider: prov, Verifier: verifier, Logger: log}/iopt := ingress.Options{Provider: prov, Logger: log}/' 'WholeSystem'
try "不接访问即续期" $Y $P 's/iopt.Renew = rn/_ = rn/' 'RenewOnAccess'
try "访问即续期不看配置，总是开" $Y $P 's/if cfg.RenewOnAccess {/if true {/' 'DoesNotExtend'
try "续期间隔不传给续期器" $Y $P 's/MinInterval: cfg.RenewMinInterval, //' 'RenewOnAccess'
try "endpoint 给的是 API 的地址而不是 ingress 的" $Y $P 's/public = ingLn.Addr().String()/public = apiLn.Addr().String()/' 'WholeSystem'
try "服务端代理的地址给错" $Y $P 's/proxyAddr = apiLn.Addr().String()/proxyAddr = ingLn.Addr().String()/' 'WholeSystem'
try "没有 DataPlane：服务端代理 501" $Y $P 's/DataPlane: px, ProxyAddress: proxyAddr,/ProxyAddress: proxyAddr,/' 'WholeSystem|RealExecd'
try "审计日志总是创建，不管有没有输出" $Y $P 's/if cfg.AuditOut != nil {/if true {/' 'Refuses'
try "审计日志不接" $Y $P 's/sopt.Audit = audit.Sink/_ = audit.Sink/' 'WholeSystem'
try "sidecar 命令不传给 Service" $Y $P 's/EgressCommand: cfg.EgressCommand, EgressEnv: cfg.EgressEnv/EgressEnv: cfg.EgressEnv/' 'RealExecd|Refuses'
try "节点名不传给 kubelet" $Y $P 's/NodeName: cfg.NodeName, Client/NodeName: "other", Client/' 'NodeName|WaitReady|WholeSystem'
try "端口范围不传给 kubelet" $Y $P 's/PortLo: cfg.PortLo, PortHi: cfg.PortHi,/PortLo: 0, PortHi: 0,/' 'NodeName'
try "数据目录直接当 kubelet 根目录" $Y $P 's/RootDir: filepath.Join(cfg.DataDir, "kubelet")/RootDir: filepath.Join(cfg.DataDir)/' 'NodeName'
try "kubelet 不经过 reaper" $Y $P 's/Runtime: s.reap,/Runtime: cfg.Runtime,/' 'Shutdown|Reaper'
try "不装调度器" $Y $P 's/if _, err := scheduler.New(m, scheduler.Options{RetryAfter: time.Second}); err != nil {/if _, err := scheduler.New, error(nil); err != nil {/' 'WholeSystem'
try "不装预热池控制器" $Y $P 's/if _, _, err := batchsandbox.SetupPool(m, batchsandbox.PoolOptions{}); err != nil {/if err := error(nil); err != nil {/' 'WarmPool'
survives "GC 不管池（池控制器自己会在池消失时清理它的 Pod；GC 是第二道防线）" $Y $P '/{Plural: "pools", Kind: core.PoolKind},/d' 'WarmPool'
survives "不装节点生命周期控制器（单节点系统里没有别的节点可以接手 Pod，驱逐没有意义）" $Y $P 's/if _, err := nodelifecycle.New(m, nodelifecycle.Options{Logf: logf}); err != nil {/if _, err := nodelifecycle.New, error(nil); err != nil {/' 'WholeSystem|Orphans|WarmPool'
survives "控制面的 ReadHeaderTimeout 去掉（慢速请求头攻击没有测）" $Y $P '0,/ReadHeaderTimeout: 10 \* time.Second/ s/, ReadHeaderTimeout: 10 \* time.Second//' 'WholeSystem'

# ---- 失败路径与关机 ----
try "装配失败时不撤销 Manager（informer 的处理器 goroutine 留下）" $Y $P 's/undo = append(undo, func() { _ = m.Start(dead) })/_ = dead/' 'FailedStart'
try "装配失败时不关监听" $Y $P '0,/^\t\tcloseAll()$/ s/^\t\tcloseAll()$/\t\t_ = lns/' 'FailedStart'
try "监听失败时不还已经绑上的端口" $Y $P '0,/^\t\t\tcloseAll()$/ s/^\t\t\tcloseAll()$/\t\t\t_ = lns/' 'FailedStart'
try "等缓存同步时被取消：不关监听" $Y $P '/if !inf.WaitForSync(ctx) {/,/^\t}/ s/^\t\tcloseAll()$/\t\t_ = lns/' 'FailedStart'
try "运行中组件失败只记录、不关机" $Y $P 's/^\ts.cancel()$/\t_ = s.cancel/' 'ComponentFailure'
try "只记最后一个错误" $Y $P 's/if s.err == nil {/if true {/' 'ComponentFailure'
try "正常关机也把 ErrServerClosed 当成失败" $Y $P 's/!errors.Is(err, http.ErrServerClosed) \&\& //' 'Shutdown|WholeSystem'
survives "关机不 Wait 控制面（Close 之后 Serve 立刻返回，Wait 只是保证 goroutine 已经退出——从外面看不见）" $Y $P 's/^\t\tctl.Wait()$/\t\t_ = 0/' 'Shutdown|Stop'
try "控制面用 Shutdown 而不是 Close（等刚连上的连接最多 5 秒）" $Y $P '/而 Shutdown 会等/{n;s/_ = ctlSrv.Close()/_ = ctlSrv.Shutdown(sctx)/}' 'StopRight'
survives "HTTP 服务器的 ErrorLog 不接（要真的触发一次 handler panic 才看得见）" $Y $P '/apiSrv := /s/, ErrorLog: errLog}/}/' 'WholeSystem'
survives "关机时不先通知 WebSocket 会话（ingress 自己的测试覆盖 px.Shutdown）" $Y $P 's/^\t\t_ = px.Shutdown(sctx).*$/\t\t_ = 0/' 'Shutdown|WholeSystem'
try "WaitReady 不看系统是否已经停了" $Y $P '/case <-s.done:/,+1d' 'WaitReady'
try "ReapOnExit 关着也杀进程" $Y $P 's/if !r.reap {/if false {/' 'Without'
try "ReapOnExit 开着也不杀进程" $Y $P 's/if !r.reap {/if true {/' 'Shutdown'
try "进程不记进 reaper 的表" $Y $P 's/^\tr.procs\[p\] = struct{}{}$/\t_ = p/' 'Shutdown'
try "进程退出后不从表里删掉" $Y $P 's/^\t\tdelete(r.procs, p)$/\t\t_ = p/' 'Reaper'
try "reaper 只发信号不等进程退出" $Y $P '/^func (r \*reaper) finish/,/^}/ s/case <-p.Done():/case <-time.After(time.Duration(len(p.Done())) * time.Second):/' 'Reaper'
try "reaper 发 SIGTERM 而不是 SIGKILL（真沙箱进程收到 SIGTERM 同样会死，要靠假进程记录信号才看得出来）" $Y $P 's/p.Signal(syscall.SIGKILL)/p.Signal(syscall.SIGTERM)/' 'Reaper'
try "ReapOnExit=false 也杀" $Y $P '/^func (r \*reaper) finish/,/^}/ s/if !r.reap {/if false {/' 'Reaper'

# ---- cmd/miniosb ----
M=cmd/miniosb/main.go
B=./cmd/miniosb/
try "-reap-on-exit 默认关" $M $B 's/"reap-on-exit", true/"reap-on-exit", false/' 'Kills'
try "-reap-on-exit 不传给配置" $M $B 's/flag.BoolVar(&cfg.ReapOnExit, "reap-on-exit"/flag.BoolVar(new(bool), "reap-on-exit"/' 'Kills'
try "-route-mode 不传给配置" $M $B 's/cfg.RouteMode = server.RouteMode(\*mode)/cfg.RouteMode = server.RouteMode("uri"); _ = mode/' 'RefusesBadFlags'
try "-egress-bin 不传给配置" $M $B 's/cfg.EgressCommand = \[\]string{\*egress}/_ = egress/' 'EgressBinary'
try "-egress-env 不传给配置" $M $B 's/cfg.EgressEnv = egressEnv/_ = egressEnv/' 'RefusesBadFlags'
try "-egress-env 不检查等号" $M $B 's/if !ok || k == "" {/if false \&\& (ok || k == "") {/' 'RefusesBadFlags'
try "-api-keys 不传给配置" $M $B 's/flag.StringVar(&cfg.APIKeysFile, "api-keys"/flag.StringVar(new(string), "api-keys"/' 'RefusesBadFlags'
try "-audit-log 不打开文件" $M $B 's/if \*auditPath != "" {/if false {/' 'AuditLog'
try "审计日志文件权限放宽" $M $B 's/0o600/0o644/' 'AuditLog'
try "就绪标记不打印" $M $B 's/^\tfmt.Printf("miniosb ready/\t_ = fmt.Sprintf("miniosb ready/' 'StartsServes'
try "审计日志打不开也以 0 退出" $M $B '0,/os.Exit(1)/ s/os.Exit(1)/os.Exit(0)/' 'RefusesBadFlags'
try "启动失败也以 0 退出" $M $B '/system.Start(ctx, cfg)/,/os.Exit(1)/ s/os.Exit(1)/os.Exit(0)/' 'RefusesBadFlags'
survives "运行中失败也以 0 退出（要让二进制里的组件在运行中出错才测得到，命令层测试做不到）" $M $B '/sys.Wait()/,$ s/os.Exit(1)/os.Exit(0)/' 'RefusesBadFlags'
exit $rc
```

运行：

```bash
bash demo/mutate-system.sh 2>&1 | grep -v '^    '
```

你应该看到（节选，时间/数字会略有出入）：

```
✓ 变异被抓住: 不要求 DataDir
✓ 变异被抓住: wildcard 路由也放行
✓ 变异被抓住: 负的配额差一（-1 被接受）
✓ 变异被抓住: 负的最大超时差一
✓ 变异被抓住: 负的续期间隔差一
✓ 变异被抓住: 端口范围起点可以是 0
✓ 变异被抓住: 空的端口范围被接受
✓ 变异被抓住: 端口范围的终点 65536 被拒绝
✓ 变异被抓住: 端口范围的终点 65537 被接受
✓ 变异被抓住: 有签名密钥 ID 却没有文件不报错
✓ 变异被抓住: 无认证监听非回环：不检查
✓ 变异被抓住: 无认证监听非回环：显式同意也不放行
✓ 变异被抓住: 有认证也要求回环
✓ 变异被抓住: 控制面不要求回环
✓ 变异被抓住: 解析不出 host:port 时当作回环
✓ 变异被抓住: localhost 不再算回环
✓ 变异被抓住: 任何合法 IP 都算回环
✓ 变异被抓住: 默认的 API 地址监听所有网卡
✓ 变异被抓住: 默认的控制面地址监听所有网卡
✓ 变异被抓住: 默认的路由模式改成 header
✓ 变异被抓住: 默认节点名改了
✓ 变异被抓住: 签名密钥文件读了不用
✓ 变异被抓住: 不把配置里的签名密钥 ID 传给加载函数
✓ 变异被抓住: API 不接认证
✓ 变异被抓住: 配额不接
○ 变异存活（预期的，见课文）: 配额的判断写成 >= 0（quota 自己就把 0 当作不限，这里的 > 0 只是少包一层）
✓ 变异被抓住: 操作员的 RequireSecureAccess 不传给 handler
✓ 变异被抓住: 操作员的 MaxTimeout 不传给 handler
✓ 变异被抓住: ingress 的 URI/header 模式映射错了
✓ 变异被抓住: ingress 不验签
✓ 变异被抓住: 不接访问即续期
✓ 变异被抓住: 访问即续期不看配置，总是开
✓ 变异被抓住: 续期间隔不传给续期器
✓ 变异被抓住: endpoint 给的是 API 的地址而不是 ingress 的
✓ 变异被抓住: 服务端代理的地址给错
✓ 变异被抓住: 没有 DataPlane：服务端代理 501
✓ 变异被抓住: 审计日志总是创建，不管有没有输出
✓ 变异被抓住: 审计日志不接
✓ 变异被抓住: sidecar 命令不传给 Service
✓ 变异被抓住: 节点名不传给 kubelet
✓ 变异被抓住: 端口范围不传给 kubelet
✓ 变异被抓住: 数据目录直接当 kubelet 根目录
✓ 变异被抓住: kubelet 不经过 reaper
✓ 变异被抓住: 不装调度器
✓ 变异被抓住: 不装预热池控制器
○ 变异存活（预期的，见课文）: GC 不管池（池控制器自己会在池消失时清理它的 Pod；GC 是第二道防线）
○ 变异存活（预期的，见课文）: 不装节点生命周期控制器（单节点系统里没有别的节点可以接手 Pod，驱逐没有意义）
○ 变异存活（预期的，见课文）: 控制面的 ReadHeaderTimeout 去掉（慢速请求头攻击没有测）
✓ 变异被抓住: 装配失败时不撤销 Manager（informer 的处理器 goroutine 留下）
✓ 变异被抓住: 装配失败时不关监听
✓ 变异被抓住: 监听失败时不还已经绑上的端口
✓ 变异被抓住: 等缓存同步时被取消：不关监听
✓ 变异被抓住: 运行中组件失败只记录、不关机
✓ 变异被抓住: 只记最后一个错误
✓ 变异被抓住: 正常关机也把 ErrServerClosed 当成失败
○ 变异存活（预期的，见课文）: 关机不 Wait 控制面（Close 之后 Serve 立刻返回，Wait 只是保证 goroutine 已经退出——从外面看不见）
✓ 变异被抓住: 控制面用 Shutdown 而不是 Close（等刚连上的连接最多 5 秒）
○ 变异存活（预期的，见课文）: HTTP 服务器的 ErrorLog 不接（要真的触发一次 handler panic 才看得见）
○ 变异存活（预期的，见课文）: 关机时不先通知 WebSocket 会话（ingress 自己的测试覆盖 px.Shutdown）
✓ 变异被抓住: WaitReady 不看系统是否已经停了
✓ 变异被抓住: ReapOnExit 关着也杀进程
✓ 变异被抓住: ReapOnExit 开着也不杀进程
✓ 变异被抓住: 进程不记进 reaper 的表
✓ 变异被抓住: 进程退出后不从表里删掉
✓ 变异被抓住: reaper 只发信号不等进程退出
✓ 变异被抓住: reaper 发 SIGTERM 而不是 SIGKILL（真沙箱进程收到 SIGTERM 同样会死，要靠假进程记录信号才看得出来）
✓ 变异被抓住: ReapOnExit=false 也杀
✓ 变异被抓住: -reap-on-exit 默认关
✓ 变异被抓住: -reap-on-exit 不传给配置
✓ 变异被抓住: -route-mode 不传给配置
✓ 变异被抓住: -egress-bin 不传给配置
✓ 变异被抓住: -egress-env 不传给配置
✓ 变异被抓住: -egress-env 不检查等号
✓ 变异被抓住: -api-keys 不传给配置
✓ 变异被抓住: -audit-log 不打开文件
✓ 变异被抓住: 审计日志文件权限放宽
✓ 变异被抓住: 就绪标记不打印
✓ 变异被抓住: 审计日志打不开也以 0 退出
✓ 变异被抓住: 启动失败也以 0 退出
○ 变异存活（预期的，见课文）: 运行中失败也以 0 退出（要让二进制里的组件在运行中出错才测得到，命令层测试做不到）
```

上面是**补完洞之后**的结果。

### 第一次跑的结果

第一次完整跑下来，**不是全绿**，而且问题出在三个不同的地方：

1. **一个变异本身写错了**（`reaper 只发信号不等进程退出`）：sed 把 `case <-p.Done():` 换成了别的，`p` 就成了"声明了没用"，Go 编译不过。脚本把这种情况报成 ✗ 而不是 ✓——**编译失败不算"被测试抓住"**。改写成 `len(p.Done())` 之后用到了 `p`，能编译了。
2. **改写之后，它活了下来**——这才是真正的发现：没有一个测试会在"`finish` 发完信号就返回"的实现下变红。原因很具体：测试里的沙箱进程是真进程，SIGKILL 之后几毫秒就没了，等不等都看不出区别。
3. **另一个变异也活了**：`出错不以非 0 退出`。命令层的测试覆盖了"启动失败"，但**审计日志文件打不开**是另一条 `os.Exit(1)` 的路径，没有人走过它。

### 补洞

- 审计日志打不开：表驱动测试里加一行 `-audit-log /nonexistent/dir/audit.log`，要退出码 1，输出里要有 `no such file`。同时把变异拆成"审计日志打不开也以 0 退出"和"启动失败也以 0 退出"两个——各盯一条路径。
- reaper：写一个**会慢慢死**的假进程 `slowDier`：收到 SIGKILL 之后 300ms 才关闭 `Done`，并记下收到的所有信号。测试断言三件事：`finish` 返回时 `Done` 已经关了（等了）、只收到一个 SIGKILL（不是 SIGTERM，也不是两次）、总共用了至少 250ms（真的等了）。另一个测试：`ReapOnExit=false` 时一个信号都不发。

这个假进程顺手让**原本"预期存活"的一个变异**也能被抓住了：`reaper 发 SIGTERM 而不是 SIGKILL`。第一版脚本把它标成"预期存活"，理由是"测试里的沙箱进程收到 SIGTERM 同样会死"。这个理由对真进程成立，但**"这个测试抓不住"不等于"这个行为没法测"**——换一个会记录信号的进程，它就是可测的。写"预期存活"的时候，要问一句：我是真的测不了，还是只是现在的测试方式测不了？

### 剩下的存活变异，一个一个交代

- **`>= 0` 的配额判断**：`quota` 自己就把 0 当作"不限"，外面的 `> 0` 只是少包一层。等价变异。
- **GC 不管池 / 不装节点生命周期控制器**：前者有池控制器自己的清理兜底，后者在单节点系统里没有别的节点可以接手，驱逐没有意义。这两条是**冗余防线**，不是没人看守——有一条能让它们变得可测的路（多节点、模拟池控制器故障），而这个系统暂时没有。
- **控制面的 `ReadHeaderTimeout`**：慢速请求头攻击没有测。控制面只绑回环，威胁很小，但这是实话：**没测**。
- **关机不 `Wait` 控制面**：`Close` 之后 `Serve` 立刻返回，`Wait` 只保证 goroutine 已经退出，从外面看不出来。goroutine 泄漏测试（`AFailedStart…`）数的是失败路径，正常关机路径这一条没有单独的数。
- **`ErrorLog` 不接**：要真的让某个 handler panic 才看得见，而装配代码里没有故意 panic 的 handler。
- **关机时不先通知 WebSocket 会话**：`px.Shutdown` 的行为由 ingress 自己的测试保证，这里只是调用它。
- **运行中失败也以 0 退出**：要让二进制里的组件在运行中出错才测得到，而命令层的测试做不到——这个路径只有 `AComponentFailure…` 在包内测过。

### 一个副作用：变异会留下孤儿进程

去掉了 reaper 的那几个变异，让沙箱进程在测试结束后**继续活着**——这恰好是 reaper 存在的理由。第一次跑完脚本，机器上留下了十几个 `system.test -sys.serve=…` 的孤儿进程（用 `ps` 才看到的）。脚本现在在每个变异之后 `sweep` 一遍。代价是它会杀掉**所有** system 测试的应用进程——变异跑的时候别同时跑 system 的测试。

## 第 9 步：所有变异脚本，一个入口

到这里一共有二十个变异脚本，对应各个零件。它们有一个共同的隐患：**脚本是写给当时的代码的**。后来的重构挪动了文件、改了函数，旧脚本里的 `sed` 就悄悄匹配不到了——脚本会报 ✗，但没有人会去跑一个“上次通过了”的脚本，所以没人知道。

`demo/mutate-all.sh` 是一个入口：

- 不带参数：**快速检查**。把每个脚本的每个变异都“施加”一遍（拷贝源码、跑 `sed`、确认确实改了东西），但不跑测试——几分钟。只回答一个问题：*这些脚本还能用吗？*
- `FULL=1`：完整跑，每个变异都跑对应的测试。
- `ONLY=server,ws`：只跑名字里含这些词的脚本。

快速检查怎么做到“不改每个脚本”：它在脚本的**副本**里，在 `sed` 之后、跑测试之前插一个提前返回（`MUTATE_DRY`），副本放在同一个目录（脚本靠 `$0` 找仓库根），跑完删掉。

**新建 `demo/mutate-all.sh`**

```bash
#!/usr/bin/env bash
# 汇总所有变异测试脚本（O.32）。
#
#   demo/mutate-all.sh          快速检查（几分钟）：每个脚本的每个变异都"施加"一遍，但不跑测试——
#                               只确认目标文件还在、sed 还能匹配。重构挪动了代码，旧脚本悄悄失效，这里第一时间发现。
#   FULL=1 demo/mutate-all.sh   完整跑：每个变异都跑对应的测试（一小时以上）。
#   ONLY=server,ws demo/mutate-all.sh   只跑名字里含这些词的脚本。
#
# 退出码：有任何 ✗ 就非零。
set -u
src=$(cd "$(dirname "$0")/.." && pwd)
cd "$src/demo"
rc=0
total_ok=0 total_surv=0 total_bad=0 total_dry=0
for f in mutate-*.sh; do
  [ "$f" = mutate-all.sh ] && continue
  if [ -n "${ONLY:-}" ]; then
    hit=0; for w in ${ONLY//,/ }; do case "$f" in *"$w"*) hit=1;; esac; done
    [ $hit = 1 ] || continue
  fi
  out=$(mktemp)
  if [ -n "${FULL:-}" ]; then
    bash "$f" >"$out" 2>&1
  else
    # 在脚本的副本里，把"sed 之后、跑测试之前"的位置插一个提前返回。副本放在同一个目录，脚本里靠 $0 找仓库根。
    tmp=".dry-$f"
    awk '
      /diff -q/ { seen = 1 }
      { print }
      seen && /^[ \t]*fi$/ { print "  if [ -n \"${MUTATE_DRY:-}\" ]; then rm -rf \"$tmp\"; echo \"· \"; return; fi"; seen = 0 }
    ' "$f" >"$tmp"
    MUTATE_DRY=1 bash "$tmp" >"$out" 2>&1
    rm -f "$tmp"
  fi
  ok=$(grep -c '^✓' "$out"); surv=$(grep -c '^○' "$out"); bad=$(grep -c '^✗' "$out"); dry=$(grep -c '^· ' "$out")
  printf '%-28s ✓ %-3s ○ %-3s ✗ %-3s · %s\n' "$f" "$ok" "$surv" "$bad" "$dry"
  if [ "$bad" != 0 ]; then grep '^✗' "$out" | head -5 | sed 's/^/    /'; rc=1; fi
  total_ok=$((total_ok+ok)); total_surv=$((total_surv+surv)); total_bad=$((total_bad+bad)); total_dry=$((total_dry+dry))
  rm -f "$out"
done
echo "合计: 被抓住 $total_ok，预期存活 $total_surv，失败 $total_bad，只施加未运行 $total_dry"
exit $rc
```

运行：

```bash
bash demo/mutate-all.sh 2>&1 | tail -45
```

你应该看到（节选，时间/数字会略有出入）：

```
mutate-auth.sh               ✓ 0   ○ 0   ✗ 2   · 90
    ✗ 变异没有生效（sed 没匹配到）: Bearer 令牌两边的空白不去掉
    ✗ 变异没有生效（sed 没匹配到）: 身份里 KeyID 和租户对调
mutate-batchsandbox.sh       ✓ 0   ○ 0   ✗ 0   · 36
mutate-ingress.sh            ✓ 0   ○ 0   ✗ 5   · 48
    ✗ 变异没有生效（sed 没匹配到）: URI 路由丢掉 RawPath
    ✗ 变异没有生效（sed 没匹配到）: 路由头 OpenSandbox-Ingress-To 泄漏给沙箱
    ✗ 变异没有生效（sed 没匹配到）: 旧路由头泄漏给沙箱
    ✗ 变异没有生效（sed 没匹配到）: Access-Renew 泄漏给沙箱
    ✗ 变异没有生效（sed 没匹配到）: Skip-Activity 泄漏给沙箱
mutate-k8s.sh                ✓ 0   ○ 0   ✗ 2   · 55
    ✗ 变异没有生效（sed 没匹配到）: 列表不在内存里复检
    ✗ 变异没有生效（sed 没匹配到）: 别人的对象也能取到
mutate-kubelet.sh            ✓ 0   ○ 0   ✗ 0   · 14
mutate-kubelet2.sh           ✓ 0   ○ 0   ✗ 1   · 9
    ✗ 变异没有生效（sed 没匹配到）: 终止期间仍然报告就绪
mutate-network-policy.sh     ✓ 0   ○ 0   ✗ 0   · 61
mutate-node.sh               ✓ 0   ○ 0   ✗ 0   · 30
mutate-pool.sh               ✓ 0   ○ 0   ✗ 0   · 52
mutate-probes.sh             ✓ 0   ○ 0   ✗ 0   · 16
mutate-queue.sh              ✓ 0   ○ 0   ✗ 0   · 2
mutate-renew.sh              ✓ 0   ○ 0   ✗ 0   · 48
mutate-restart.sh            ✓ 0   ○ 0   ✗ 0   · 33
mutate-scheduler.sh          ✓ 1   ○ 0   ✗ 0   · 1
mutate-secure-access.sh      ✓ 0   ○ 0   ✗ 0   · 80
mutate-secure.sh             ✓ 0   ○ 0   ✗ 0   · 54
mutate-server.sh             ✓ 0   ○ 0   ✗ 2   · 80
    ✗ 变异没有生效（sed 没匹配到）: 环境变量的保留前缀可以设置
    ✗ 变异没有生效（sed 没匹配到）: ErrAbortHandler 被吃掉
mutate-system.sh             ✓ 0   ○ 0   ✗ 0   · 80
mutate-ws-proxy.sh           ✓ 0   ○ 0   ✗ 0   · 55
mutate-ws.sh                 ✓ 0   ○ 0   ✗ 0   · 79
合计: 被抓住 1，预期存活 0，失败 12，只施加未运行 923
```

**第一次跑就找到 12 个失效的变异**——分布在 `auth`、`ingress`、`k8s`、`server`、`kubelet2` 五个脚本里，全是 `变异没有生效（sed 没匹配到）`。后面的课重构了这些代码，脚本没人跑，就悄悄失效了：

| 脚本 | 失效的变异 | 为什么 |
| --- | --- | --- |
| `kubelet2` | 终止期间仍然报告就绪 | O.15 写的是 `ready = … && allRunning && !w.terminating`；O.16 加了探针后这一行成了 `st.Ready = main && !w.terminating && c.probeReady()`。**十六课以来，这是一个悄悄失效的检查** |
| `auth` | Bearer 令牌两边的空白不去掉 | `return check(strings.TrimSpace(tok))` 变成了 `s, why := check(…)` |
| `auth` | 身份里 KeyID 和租户对调 | Principal 后来多了 `Credential` 字段 |
| `ingress` | URI 路由丢掉 RawPath | 后面加了签名，返回值被包进 `withSignature(…, rest)` |
| `ingress` | 四个"头泄漏给沙箱" | 需要剥掉的头列表后面加了一项 `HeaderSecureAccess` |
| `k8s` | 列表不在内存里复检 / 别人的对象也能取到 | 加了租户判断，条件从 `!ok || !matches` 变成三项 |
| `server` | 环境变量的保留前缀 / ErrAbortHandler 被吃掉 | 保留前缀从一个常量变成一个列表；`abort` 变成了单独的变量 |

**修的时候不能只改 `sed`**：要确认新的变异确实被测试抓住——否则只是把"匹配不到"换成了"匹配到但抓不住"。所以这里用了一个小工具 `demo/mutate-one.sh`：只跑脚本里描述匹配某个正则的变异，把脚本里不是变异的行（函数、变量）原样保留。

**新建 `demo/mutate-one.sh`**

```bash
#!/usr/bin/env bash
# 只跑某个变异脚本里描述匹配正则的那几个变异（O.32）。
#   demo/mutate-one.sh mutate-auth.sh 'Bearer|KeyID'
# 脚本里所有不是变异的行（函数、变量定义）原样保留，只挑变异行。
d=$(cd "$(dirname "$0")" && pwd); f=$1; re=$2
tmp="$d/.one-$f"
{ grep -v -E '^(try|survives) "|^exit ' "$d/$f"; grep -E "^(try|survives) \".*($re)" "$d/$f"; echo 'exit $rc'; } > "$tmp"
bash "$tmp"; rc=$?
rm -f "$tmp"
exit $rc
```

**修改 `demo/mutate-kubelet2.sh`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```bash
try "终止期间仍然报告就绪" worker.go 's/ \&\& allRunning \&\& !w.terminating/ \&\& allRunning/' 'TestDeleteSendsSIGTERMAndWaitsForGracefulExit'
```

新：

```bash
try "终止期间仍然报告就绪" worker.go 's/st.Ready = main \&\& !w.terminating \&\& c.probeReady()/st.Ready = main \&\& c.probeReady()/' 'TestDeleteSendsSIGTERMAndWaitsForGracefulExit'
```

**修改 `demo/mutate-auth.sh`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```bash
try "Bearer 令牌两边的空白不去掉" auth/keys.go $A 's/return check(strings.TrimSpace(tok))/return check(tok)/'
```

新：

```bash
try "Bearer 令牌两边的空白不去掉" auth/keys.go $A 's/s, why := check(strings.TrimSpace(tok))/s, why := check(tok)/'
```

旧：

```bash
try "身份里 KeyID 和租户对调" auth/keys.go $A 's/server.Principal{KeyID: k.ID, Tenant: k.Tenant}/server.Principal{KeyID: k.Tenant, Tenant: k.ID}/'
```

新：

```bash
try "身份里 KeyID 和租户对调" auth/keys.go $A 's/server.Principal{KeyID: k.ID, Tenant: k.Tenant, Credential: header}/server.Principal{KeyID: k.Tenant, Tenant: k.ID, Credential: header}/'
```

**修改 `demo/mutate-ingress.sh`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```bash
try "URI 路由丢掉 RawPath" route.go 's/RawPath: nonCanonical(path, rawPath)}, nil/RawPath: ""}, nil/' "$PP"
```

新：

```bash
try "URI 路由丢掉 RawPath" route.go 's/RawPath: nonCanonical(path, rawPath)}, rest)/RawPath: ""}, rest)/' "$PP"
```

旧：

```bash
try "路由头 OpenSandbox-Ingress-To 泄漏给沙箱" proxy.go 's/\[\]string{HeaderIngressTo, HeaderIngressToDeprecated, HeaderAccessRenew, HeaderSkipActivity}/[]string{HeaderIngressToDeprecated, HeaderAccessRenew, HeaderSkipActivity}/' 'TestRoutingHeaders'
```

新：

```bash
try "路由头 OpenSandbox-Ingress-To 泄漏给沙箱" proxy.go 's/\[\]string{HeaderIngressTo, HeaderIngressToDeprecated, HeaderAccessRenew, HeaderSkipActivity, HeaderSecureAccess}/[]string{HeaderIngressToDeprecated, HeaderAccessRenew, HeaderSkipActivity, HeaderSecureAccess}/' 'TestRoutingHeaders'
```

旧：

```bash
try "旧路由头泄漏给沙箱" proxy.go 's/\[\]string{HeaderIngressTo, HeaderIngressToDeprecated, HeaderAccessRenew, HeaderSkipActivity}/[]string{HeaderIngressTo, HeaderAccessRenew, HeaderSkipActivity}/' 'TestRoutingHeaders'
```

新：

```bash
try "旧路由头泄漏给沙箱" proxy.go 's/\[\]string{HeaderIngressTo, HeaderIngressToDeprecated, HeaderAccessRenew, HeaderSkipActivity, HeaderSecureAccess}/[]string{HeaderIngressTo, HeaderAccessRenew, HeaderSkipActivity, HeaderSecureAccess}/' 'TestRoutingHeaders'
```

旧：

```bash
try "Access-Renew 泄漏给沙箱" proxy.go 's/\[\]string{HeaderIngressTo, HeaderIngressToDeprecated, HeaderAccessRenew, HeaderSkipActivity}/[]string{HeaderIngressTo, HeaderIngressToDeprecated, HeaderSkipActivity}/' 'TestRoutingHeaders'
```

新：

```bash
try "Access-Renew 泄漏给沙箱" proxy.go 's/\[\]string{HeaderIngressTo, HeaderIngressToDeprecated, HeaderAccessRenew, HeaderSkipActivity, HeaderSecureAccess}/[]string{HeaderIngressTo, HeaderIngressToDeprecated, HeaderSkipActivity, HeaderSecureAccess}/' 'TestRoutingHeaders'
```

旧：

```bash
try "Skip-Activity 泄漏给沙箱" proxy.go 's/\[\]string{HeaderIngressTo, HeaderIngressToDeprecated, HeaderAccessRenew, HeaderSkipActivity}/[]string{HeaderIngressTo, HeaderIngressToDeprecated, HeaderAccessRenew}/' 'TestRoutingHeaders'
```

新：

```bash
try "Skip-Activity 泄漏给沙箱" proxy.go 's/\[\]string{HeaderIngressTo, HeaderIngressToDeprecated, HeaderAccessRenew, HeaderSkipActivity, HeaderSecureAccess}/[]string{HeaderIngressTo, HeaderIngressToDeprecated, HeaderAccessRenew, HeaderSecureAccess}/' 'TestRoutingHeaders'
```

**修改 `demo/mutate-k8s.sh`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```bash
try "列表不在内存里复检" service.go 's/if !ok || !matches(sb, q) {/if !ok {/'
```

新：

```bash
try "列表不在内存里复检" service.go 's/ || !matches(sb, q) {/ {/'
```

旧：

```bash
try "别人的对象也能取到" service.go '/sb, ok := ToSandbox(o)$/{n;s/if !ok {/if false \&\& !ok {/}'
```

新：

```bash
try "别人的对象也能取到" service.go 's/if !ok || sb.Tenant != server.TenantFrom(ctx) {/if !ok {/'
```

**修改 `demo/mutate-server.sh`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```bash
try "环境变量的保留前缀可以设置" validate.go 's/if strings.HasPrefix(k, ReservedEnvPrefix) {/if false \&\& strings.HasPrefix(k, ReservedEnvPrefix) {/'
```

新：

```bash
try "环境变量的保留前缀可以设置" validate.go 's/if strings.HasPrefix(k, p) {/if false \&\& strings.HasPrefix(k, p) {/'
```

旧：

```bash
try "ErrAbortHandler 被吃掉" handler.go 's/if p == http.ErrAbortHandler {/if false {/'
```

新：

```bash
try "ErrAbortHandler 被吃掉" handler.go 's/^\t\t\tif abort {$/\t\t\tif false \&\& abort {/'
```

运行：

```bash
bash demo/mutate-all.sh 2>&1 | tail -30
```

你应该看到（节选，时间/数字会略有出入）：

```
mutate-auth.sh               ✓ 0   ○ 0   ✗ 0   · 92
mutate-batchsandbox.sh       ✓ 0   ○ 0   ✗ 0   · 36
mutate-ingress.sh            ✓ 0   ○ 0   ✗ 0   · 53
mutate-k8s.sh                ✓ 0   ○ 0   ✗ 0   · 57
mutate-kubelet.sh            ✓ 0   ○ 0   ✗ 0   · 14
mutate-kubelet2.sh           ✓ 0   ○ 0   ✗ 0   · 10
mutate-network-policy.sh     ✓ 0   ○ 0   ✗ 0   · 61
mutate-node.sh               ✓ 0   ○ 0   ✗ 0   · 30
mutate-one.sh                ✓ 0   ○ 0   ✗ 0   · 0
mutate-pool.sh               ✓ 0   ○ 0   ✗ 0   · 52
mutate-probes.sh             ✓ 0   ○ 0   ✗ 0   · 16
mutate-queue.sh              ✓ 0   ○ 0   ✗ 0   · 2
mutate-renew.sh              ✓ 0   ○ 0   ✗ 0   · 48
mutate-restart.sh            ✓ 0   ○ 0   ✗ 0   · 33
mutate-scheduler.sh          ✓ 1   ○ 0   ✗ 0   · 1
mutate-secure-access.sh      ✓ 0   ○ 0   ✗ 0   · 80
mutate-secure.sh             ✓ 0   ○ 0   ✗ 0   · 54
mutate-server.sh             ✓ 0   ○ 0   ✗ 0   · 82
mutate-system.sh             ✓ 0   ○ 0   ✗ 0   · 80
mutate-ws-proxy.sh           ✓ 0   ○ 0   ✗ 0   · 55
mutate-ws.sh                 ✓ 0   ○ 0   ✗ 0   · 79
合计: 被抓住 1，预期存活 0，失败 0，只施加未运行 935
```

全部 ✗ 0。然后把改过的 12 个变异**真的跑一遍**（不是只验证 sed 能匹配）：

运行：

```bash
bash demo/mutate-one.sh mutate-kubelet2.sh '终止期间仍然报告就绪' 2>&1 | grep -v '^    '; bash demo/mutate-one.sh mutate-auth.sh 'Bearer 令牌两边|KeyID 和租户对调' 2>&1 | grep -v '^    '; bash demo/mutate-one.sh mutate-ingress.sh 'URI 路由丢掉 RawPath|泄漏给沙箱' 2>&1 | grep -v '^    '; bash demo/mutate-one.sh mutate-k8s.sh '列表不在内存里复检|别人的对象也能取到' 2>&1 | grep -v '^    '; bash demo/mutate-one.sh mutate-server.sh '环境变量的保留前缀|ErrAbortHandler 被吃掉' 2>&1 | grep -v '^    '
```

你应该看到（节选，时间/数字会略有出入）：

```
✓ 变异被抓住: 终止期间仍然报告就绪
✓ 变异被抓住: Bearer 令牌两边的空白不去掉
✓ 变异被抓住: 身份里 KeyID 和租户对调
✓ 变异被抓住: URI 路由丢掉 RawPath
✓ 变异被抓住: 路由头 OpenSandbox-Ingress-To 泄漏给沙箱
✓ 变异被抓住: 旧路由头泄漏给沙箱
✓ 变异被抓住: Access-Renew 泄漏给沙箱
✓ 变异被抓住: Skip-Activity 泄漏给沙箱
✓ 变异被抓住: "m" 后缀当成兆
✓ 变异被抓住: 列表不在内存里复检
✓ 变异被抓住: 别人的对象也能取到
✓ 变异被抓住: 环境变量的保留前缀可以设置
✓ 变异被抓住: ErrAbortHandler 被吃掉
```

快速检查通过说明：**每个变异都还能被施加**，也就是 sed 还能匹配。它不能证明测试还抓得住——那要 `FULL=1`，一小时以上，这一课的构建里没有放（占着一个小时的时间不值得）。但上面那个 `demo/mutate-one.sh` 把「这一课改过的变异」单独真跑了一遍。

## 第 10 步：全量回归——以及一个没能复现的失败

最后一步：整个仓库从头编译、`vet`、跑全部测试。**这一步在构建这一课时失败过一次**：

```
--- FAIL: TestSignalReachesWholeProcessGroup (5.17s)
    runtime_test.go:106: 进程 31432 应该已经被清掉，却还活着
```

这是 O.15 的 kubelet 测试：主进程用 `trap : TERM` 接住 SIGTERM 继续跑，测试要证明信号是发给**整个进程组**的——后台的 `sleep 300` 会死。

我**没能复现**：同一个测试单独重复 60 次、整个 kubelet 包重复 3 次、把进程绑在一个 CPU 上同时开四个空转循环重复 400 次，全部通过。所以下面是**推测**，不是确诊：

`sleep 300 &` 之后 `$!` 立刻就有了，测试看到 `child.pid` 就发信号。但 shell 是先 `fork` 再 `exec`，在两者之间，子进程还是 shell 的副本，带着继承来的 `trap`。这个窗口里收到的 SIGTERM 被 trap 吞掉，之后才 `exec` 出来的 `sleep` 再也等不到信号。窗口极小，机器忙的时候会被撞上。

修法不依赖这个推测对不对——**测试里等到 `/proc/<pid>/comm` 变成 `sleep` 再发信号**，是无论如何都更严格的前置条件。如果以后这个失败再出现，说明推测是错的，到那时再继续查。

**修改 `kube/kubelet/runtime_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	if !alive(child) {
		t.Fatal("子进程应该在运行")
	}
	if err := p.Signal(syscall.SIGTERM); err != nil {
		t.Fatal(err)
	}
	waitDead(t, child)
}

```

新：

```go
	if !alive(child) {
		t.Fatal("子进程应该在运行")
	}
	// $! 在 fork 之后就有了，但此时子进程可能还是"shell 的副本"，没来得及 exec 成 sleep。
	// 这个窗口里收到的 SIGTERM 会被副本里继承的 trap 吞掉，之后才 exec 出来的 sleep 就再也收不到了。
	// 等它真的变成 sleep 再发信号。
	waitComm(t, child, "sleep")
	if err := p.Signal(syscall.SIGTERM); err != nil {
		t.Fatal(err)
	}
	waitDead(t, child)
}

// waitComm 等 pid 的可执行文件名变成 want（即 fork 之后的 exec 已经完成）。
func waitComm(t *testing.T, pid int, want string) {
	t.Helper()
	for i := 0; i < 500; i++ {
		if b, err := os.ReadFile("/proc/" + strconv.Itoa(pid) + "/comm"); err == nil && strings.TrimSpace(string(b)) == want {
			return
		}
		time.Sleep(10 * time.Millisecond)
	}
	t.Fatalf("进程 %d 一直没有变成 %s", pid, want)
}

```

运行：

```bash
go build ./... && go vet ./... && (go test -count=1 ./... > all.out 2>&1; echo "go test 退出码: $?"; grep -v 'no test files' all.out | tail -40; rm -f all.out)
```

你应该看到（节选，时间/数字会略有出入）：

```
go test 退出码: 0
ok  	example.com/miniosb/cmd/miniosb	4.260s
ok  	example.com/miniosb/egress	3.073s
ok  	example.com/miniosb/egress/nft	8.931s
ok  	example.com/miniosb/egress/sidecar	0.323s
ok  	example.com/miniosb/execd	5.368s
ok  	example.com/miniosb/ingress	5.232s
ok  	example.com/miniosb/ingress/ws	0.444s
ok  	example.com/miniosb/internal/dnsmsg	0.003s
ok  	example.com/miniosb/internal/httpx	0.004s
ok  	example.com/miniosb/kube/apiserver	0.163s
ok  	example.com/miniosb/kube/batchsandbox	11.127s
ok  	example.com/miniosb/kube/client	0.008s
ok  	example.com/miniosb/kube/controller	3.670s
ok  	example.com/miniosb/kube/core	0.008s
ok  	example.com/miniosb/kube/informer	0.981s
ok  	example.com/miniosb/kube/kubelet	17.930s
ok  	example.com/miniosb/kube/nodelifecycle	2.035s
ok  	example.com/miniosb/kube/scheduler	1.961s
ok  	example.com/miniosb/kube/workqueue	0.323s
ok  	example.com/miniosb/server	0.143s
ok  	example.com/miniosb/server/audit	0.004s
ok  	example.com/miniosb/server/auth	0.025s
ok  	example.com/miniosb/server/k8s	14.629s
ok  	example.com/miniosb/server/quota	0.008s
ok  	example.com/miniosb/system	13.788s
```

## 这一课留下的缺口

先把前面几课说好“留给总装”的那些账结一下：

| 之前写下的缺口 | 现在 |
| --- | --- |
| O.28 #7 / O.30 #7 / O.31 #7：`cmd/server` 还是内存运行时，没有 Pod、没有数据面 | **结了**——`cmd/miniosb` 是真正的系统。`cmd/server` 保留：它是“只想要一个 API 形状的假服务”（比如给 SDK 做测试）时用的 |
| O.28 #2：没有创建超时，沙箱卡在 Pending 会永远 Pending | **没结**。这一课的测试里 sidecar 死了就是这样（O.31 #1）。要一个“谁来判定超时”的决定 |
| O.31 #5：没有网络命名空间 | **没结**。本课用 `nstest` 让**测试**跑在命名空间里，但沙箱之间仍共享宿主机网络；DNS 之外的出站只有 nftables 层，需要 root |

然后是装配本身留下的：

1. **控制面状态在内存里。** `miniosb` 一重启，所有沙箱的记录都没了（进程还在，由下次启动当孤儿清掉，或者关机时 `ReapOnExit` 杀掉）。真正的 Kubernetes 把状态放 etcd。`apiserver.Store` 要有一个持久化后端（WAL + 快照）才能让“重启不丢沙箱”成立——这是最大的一个缺口，也是 miniosb 作为“能放在生产里的东西”和作为“能理解 OpenSandbox 的东西”之间的分界线。
2. **一台机器。** 一个节点、一个 kubelet、一个进程。多节点要把 kubelet 拆成独立进程（它已经只通过 HTTP 访问 apiserver，所以这不难），并且 ingress 要能路由到别的节点上的 Pod IP——今天的 `127.0.0.1:端口` 做不到。
3. **一台机器上同一时刻只能有一个 execd。** 它固定监听 44772，而 Pod 之间共享宿主机端口。真实的 Kubernetes 每个 Pod 有自己的网络命名空间和 IP，所以每个都可以监听 44772。这里要么每个 Pod 一个命名空间（需要 root 和 CNI 的简化版），要么 ingress 做端口映射（今天的路由只认沙箱 ID 和容器端口）。
4. **没有配置文件，也不能热加载。** 密钥只在启动时读一次；轮换 = 重启。控制面没有认证的前提是“只绑回环”，一旦想把 kubelet 拆到别的机器，就需要给 apiserver 加认证（mTLS 或令牌）。
5. **没有 TLS。** API 和 ingress 都是明文 HTTP；令牌和 API 密钥在网络上是明文的。生产里前面必须有终止 TLS 的东西（负载均衡、Ingress controller）。
6. **组件失败是“整体关机”，没有重启。** 简单可预测，但对一个想长期跑的服务，需要一个监督者（systemd、Kubernetes 的 Deployment）把它拉起来——而拉起来之后因为第 1 条，状态是空的。
7. **没有指标，没有追踪。** 日志是结构化的（slog），审计是结构化的，但没有 `/metrics`，没有请求 ID 贯穿 API → 控制器 → kubelet 的追踪。系统有十几个 goroutine 在互相等，出问题时只有日志可看。
8. **完整的变异跑一遍是一个小时以上的事。** `mutate-all.sh` 的快速模式只能证明脚本还能用，不能证明测试还抓得住。把完整跑法接进 CI 的夜间任务，才是真正的防线。

## 你现在有的

三十二课之后，这个仓库里有：

- 一个沙箱里的守护进程（execd），一个出站控制 sidecar（egress）；
- 一个能装下它们的控制面：对象存储、watch、控制器框架、调度器、kubelet、BatchSandbox 控制器、预热池；
- 一个数据面（ingress）：路由、WebSocket、令牌与签名、访问即续期；
- 一个生命周期 API（server）：认证、租户、配额、审计、代理、网络策略；
- 一个把它们装成一个进程的 `miniosb`；
- 二十个变异测试脚本和一个入口。

每一行都是你**跟着敲出来**的，每一课的测试都真的跑过。如果你在读 OpenSandbox 的源码时看到 `BatchSandbox`、`Pool`、`execd`、`egress`、`ingress`、`server`——你知道它们为什么长成那样，因为你自己写过一个简化的版本，也知道简化的版本漏掉了什么。

接下来的路：补上持久化（缺口 1），你就有了一个能重启的系统；补上多节点（缺口 2、3），就走向真正的调度问题；把 execd 的命令执行接上一个编码智能体，沙箱就有了第一个真正的使用者。

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 控制面绑 `0.0.0.0` | apiserver 没有认证，能连上就能改任何对象、绕过 server 的全部检查；不是回环地址就拒绝启动 |
| 无认证却监听所有网卡 | 本机开发的默认值变成生产事故；必须显式 `AllowAnonymous` |
| 装配到一半失败不清理 | 端口和 goroutine 泄漏（informer 处理器的 goroutine 只在 informer 跑过并停下才退出）；用撤销栈并让它们“跑一遍” |
| 控制面用 `Shutdown` 关闭 | 刚连上没发请求头的连接会让它多等 5 秒；控制面的客户端都已停掉，用 `Close` |
| 给接口类型赋一个值为 nil 的指针 | 得到非 nil 的接口，后面对 nil 指针调方法；没开就不赋值 |
| 变异脚本写完不再跑 | 重构后 sed 悄悄匹配不到，保护失效而无人知晓；要有统一入口定期检查 |

## 思考题

1. （原理）为什么缓存同步完成之后才开放前门？
2. （变形）`ReapOnExit` 开或关的取舍？
3. （场景）怎么知道变异脚本没有悄悄失效？

## 艾宾浩斯复习区

**次日**：不看代码，写出 `Start` 的主要阶段顺序和 `Stop` 的反向顺序。
**第 4 天**：手写一个最小的“撤销栈”：`defer`-like 的 undo 函数列表，装配失败时反向执行，并写测试证明不留 goroutine。

- 答案要点（先自己做，再看答案）
    1. 缓存未同步时 ingress 查不到任何沙箱，所有请求都 404；这是启动期最典型的“假故障”。
    2. 开：关机杀掉所有沙箱进程，不留孤儿，但升级会杀业务；关：进程留着，下次用同一 DataDir 启动时由 kubelet 当孤儿清理（因为控制面状态在内存里，重启不认旧沙箱）。
    3. 跑 `demo/mutate-all.sh` 的快速模式：每个变异都被施加一遍（不跑测试），sed 匹配不到会立刻报 ✗。完整验证需要 `FULL=1`，一小时以上。

> ⚠️
>
> **需核对**：这是教学版系统：控制面状态在内存里（重启丢失所有沙箱记录）、单节点、明文 HTTP、没有指标追踪——课末列了完整缺口清单。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.31 Server：出站策略与 execd 令牌——networkPolicy 落到 egress sidecar](O.31-Server%EF%BC%9A%E5%87%BA%E7%AB%99%E7%AD%96%E7%95%A5%E4%B8%8E-execd-%E4%BB%A4%E7%89%8C%E2%80%94%E2%80%94networkPolicy-%E8%90%BD%E5%88%B0-egress-sidecar.md)　｜　下一篇：[6.1b 用 go work、replace 和 vendor 管理开发边界](../../../foundations/go-basics/6-tooling/6.1b-%E7%94%A8-go-work%E3%80%81replace-%E5%92%8C-vendor-%E7%AE%A1%E7%90%86%E5%BC%80%E5%8F%91%E8%BE%B9%E7%95%8C.md)
