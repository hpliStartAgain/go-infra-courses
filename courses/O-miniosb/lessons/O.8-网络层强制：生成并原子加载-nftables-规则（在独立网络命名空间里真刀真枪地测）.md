# O.8 网络层强制：生成并原子加载 nftables 规则（在独立网络命名空间里真刀真枪地测）

> 必修 ｜ 建议 120 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 120 分钟｜前置：O.6、O.7｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

DNS 层拦不住绕过 DNS 的流量（硬编码 IP、自己走 DoH/DoT），所以需要内核里的第二道防线：把已编译的策略翻译成 **nftables 脚本**（纯函数，直接对文本断言），用 `nft -f -` **原子加载**，用 **UID 豁免**让 sidecar 自己不被自己拦住，把 **DNS 流量重定向**到代理，再接进上一课的 `Engine` 让策略更新事务性地同时更新内核规则。测试用**独立网络命名空间**（`unshare -n`）+ 非特权用户，真刀真枪验证“该通的通、该拒的立刻被拒、撤销后恢复”。

## 为什么要有这一课（和你的工作的联系）

用网络命名空间做测试，是你以后测任何网络/防火墙/CNI 相关代码的标准姿势：没有 mock，全是真内核行为，而且不污染宿主机。nftables 的原子加载也是理解 iptables-restore/nft 事务语义的最好入口。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `08-o8`。
**这一课做什么。** 上一课的 DNS 代理拦得住"按名字访问"，但拦不住**绕过 DNS 的流量**：

- 程序里**硬编码 IP**（`curl http://203.0.113.5/`）；
- 程序**自己走 DoH/DoT**（直接连 `1.1.1.1:443`），不用 `/etc/resolv.conf` 里的服务器；
- 程序把 `/etc/hosts` 改了，或者用自己带的解析库。

所以必须有**第二道、不依赖应用配合的防线**，放在内核里：用 **nftables** 在出站方向默认拒绝所有包，只放行策略允许的。这一课造这道防线的**静态部分**：

1. 把已编译的策略翻译成一份 **nftables 脚本**（一个纯函数，可以直接对着输出的文本做断言）；
2. 用 `nft -f -` **原子地**加载它；
3. 用 **UID 豁免**让 sidecar 自己不被自己拦住；
4. 把 **DNS 流量重定向**到我们的代理（`53` 端口 → `15353`），这样程序无论配置了哪个 DNS 服务器，查询都会落到我们手里；
5. 接进上一课的 `Engine`，让策略更新**事务性地**同时更新内核规则。

下一课再做**动态部分**：DNS 放行了某个域名后，把它解析出的 IP（带 TTL）加进放行集合。

**这一课最有价值的地方是测试方式：** 我们会用 Linux **网络命名空间**（`unshare -n`）造一个与宿主机隔离的、全新的网络栈，在里面真的加载规则，然后以一个**非特权用户**身份去发起连接，亲眼看到：该通的通、该拒的立刻被拒、规则撤销后恢复。没有 mock，全是真的内核行为。

**nftables 速成。** 只讲用到的概念：

| 概念 | 含义 | 我们怎么用 |
| --- | --- | --- |
| **table** | 规则的容器，属于某个地址族。`inet` 同时处理 IPv4 和 IPv6 | 一张表 `miniosb_egress`，整张表是我们的"领地"，不碰别人的规则 |
| **chain** | 一串规则。**base chain** 挂在内核的 **hook** 上；`output` hook = 本机进程发出的包 | `egress`（过滤）、`dns_redirect`（NAT） |
| **priority** | 同一个 hook 上多个 chain 的执行顺序，数字小的先执行 | NAT 用 `-100`，过滤用 `0`（先改目的地址，再过滤） |
| **verdict** | 规则的结论：`accept`（放行，结束）、`drop`（静默丢弃）、`reject`（丢弃并回一个错误）、`jump 链`（跳进子链） |  |
| **set** | 一组地址。`flags timeout` 的集合里每个元素有自己的**过期时间**，内核到期自动删除 | `allow4` / `allow6`，下一课往里加元素 |
| `meta skuid N` | 发包进程的有效 UID | sidecar 豁免 |
| `ct state established,related` | 连接跟踪：属于已建立连接的包 | 已经放行的连接不会被中途掐断；也让回包顺利通过 |

**为什么用 `reject` 而不是 `drop`？** `drop` 让程序干等到超时（`curl` 会卡 2 分钟），而 agent 最怕"卡住不知道为什么"。`reject` 会立刻回一个 TCP RST 或 ICMP "管理上禁止"，程序马上得到 `Connection refused`，能快速失败并换思路。

**规则的整体顺序**（先匹配到的先生效）：

```
ct state established,related accept     已建立的连接不打断
meta skuid <sidecar> accept             sidecar 自己不受限
ip daddr 127.0.0.1 / ip6 daddr ::1 accept   本机服务
icmpv6 邻居发现 accept                    没有它 IPv6 连网关都找不到
<策略里的 IP/CIDR 规则，按优先级顺序>
ip daddr @allow4 accept                  DNS 放行过的域名解析出的 IP
ip6 daddr @allow6 accept
<默认动作：accept 或 jump deny>
```

静态 IP 规则排在动态集合**前面**，所以 `deny 10.0.0.0/8` 能压住"某个被允许的域名恰好解析到 10.x"的情况——这正是 O.6 里说的"域名规则管名字，IP 规则管连接，各管各的"。

**第 1 步：生成脚本——纯函数。** `Ruleset(compiled, cfg, leases)` 只做字符串拼接，没有任何副作用，所以：

- 能用普通单测检查**文本内容和顺序**；
- 脚本以 `table T` / `delete table T` / `table T { ... }` 开头——这三行的意义：`table T` 在表不存在时创建一张空表（已存在则什么都不做），这样紧接着的 `delete table T` 一定不会因为"表不存在"而失败。**整份脚本由 `nft -f` 作为一个事务提交**：要么全部生效，要么（任何一行出错）全部不生效，旧规则原封不动。不存在"删了旧的、新的没装上"的空窗期——在安全组件里，规则空窗期就是漏洞。

**防注入**：脚本里会出现的变量只有表名、端口、UID、IP/网段、TTL。IP 和网段来自 `netip` 类型，它们的 `String()` 只会产生合法的地址文本；表名我们用正则严格限制；其余是整数。**永远不要把用户给的字符串直接拼进要交给 shell 或 nft 的脚本**，要么先解析成强类型，要么白名单校验。

**新建 `egress/nft/ruleset.go`**

```go
// Package nft 把出站策略翻译成 nftables 规则并加载到内核。
package nft

import (
	"fmt"
	"net/netip"
	"regexp"
	"sort"
	"strings"
	"time"

	"example.com/miniosb/egress"
)

// Config 是规则生成的参数。
type Config struct {
	// Table 是 nftables 表名，默认 "miniosb_egress"。
	Table string
	// DNSPort 是 DNS 代理监听的端口，所有目的端口 53 的流量会被重定向到这里，默认 15353。
	DNSPort int
	// BypassUID 是不受过滤的进程 UID（即 sidecar 自己）；-1 表示不豁免任何进程。
	// 注意：零值 0 表示 root。生产里 sidecar 应该用一个与沙箱用户不同的专用 UID，否则沙箱里的同 UID 进程也被豁免了。
	BypassUID int
}

// Lease 是动态放行的一个 IP 及其剩余寿命。
type Lease struct {
	Addr netip.Addr
	TTL  time.Duration
}

var tableName = regexp.MustCompile(`^[a-z_][a-z0-9_]{0,31}$`)

func (c Config) withDefaults() (Config, error) {
	if c.Table == "" {
		c.Table = "miniosb_egress"
	}
	if c.DNSPort == 0 {
		c.DNSPort = 15353
	}
	if !tableName.MatchString(c.Table) {
		return c, fmt.Errorf("invalid table name %q", c.Table)
	}
	if c.DNSPort < 1 || c.DNSPort > 65535 {
		return c, fmt.Errorf("invalid DNS port %d", c.DNSPort)
	}
	if c.BypassUID < -1 {
		return c, fmt.Errorf("invalid bypass uid %d", c.BypassUID)
	}
	return c, nil
}

const (
	minLease = time.Second
	maxLease = 24 * time.Hour
)

func family(a netip.Addr) string {
	if a.Is4() {
		return "ip"
	}
	return "ip6"
}

// elements 生成一个集合的 elements 子句；没有元素时返回空串。
func elements(leases []Lease, want4 bool) string {
	var parts []string
	for _, l := range leases {
		a := l.Addr.Unmap()
		if a.Is4() != want4 {
			continue
		}
		ttl := l.TTL
		if ttl < minLease {
			ttl = minLease
		}
		if ttl > maxLease {
			ttl = maxLease
		}
		parts = append(parts, fmt.Sprintf("%s timeout %ds", a, int(ttl.Seconds())))
	}
	if len(parts) == 0 {
		return ""
	}
	sort.Strings(parts) // 输出稳定，便于测试和比较
	return "\n    elements = { " + strings.Join(parts, ", ") + " }"
}

// Ruleset 生成完整的 nftables 脚本。脚本整体是一个事务：加载失败时旧规则保持不变。
func Ruleset(c *egress.Compiled, cfg Config, leases []Lease) (string, error) {
	cfg, err := cfg.withDefaults()
	if err != nil {
		return "", err
	}
	var b strings.Builder
	w := func(format string, args ...any) { fmt.Fprintf(&b, format, args...) }

	// 先确保表存在，再删除，再重建：整份脚本是一个事务。
	w("table inet %s\ndelete table inet %s\n", cfg.Table, cfg.Table)
	w("table inet %s {\n", cfg.Table)

	// 动态放行集合：元素带各自的超时，到期内核自动删除。
	w("  set allow4 {\n    type ipv4_addr\n    flags timeout%s\n  }\n", elements(leases, true))
	w("  set allow6 {\n    type ipv6_addr\n    flags timeout%s\n  }\n", elements(leases, false))

	// 拒绝链：先计数，TCP 回 RST，其他协议回 ICMP "管理上禁止"，让客户端立刻失败而不是干等超时。
	w("  chain deny {\n    counter\n    meta l4proto tcp reject with tcp reset\n    reject with icmpx type admin-prohibited\n  }\n")

	// NAT：把所有 53 端口的流量重定向到 DNS 代理（sidecar 自己的查询除外，否则会死循环）。
	w("  chain dns_redirect {\n    type nat hook output priority -100; policy accept;\n")
	if cfg.BypassUID >= 0 {
		w("    meta skuid %d return\n", cfg.BypassUID)
	}
	w("    udp dport 53 redirect to :%d\n    tcp dport 53 redirect to :%d\n  }\n", cfg.DNSPort, cfg.DNSPort)

	// 过滤。
	w("  chain egress {\n    type filter hook output priority 0; policy accept;\n")
	w("    ct state established,related accept\n")
	if cfg.BypassUID >= 0 {
		w("    meta skuid %d accept\n", cfg.BypassUID)
	}
	w("    ip daddr 127.0.0.1 accept\n    ip6 daddr ::1 accept\n")
	w("    icmpv6 type { nd-neighbor-solicit, nd-neighbor-advert, nd-router-solicit, nd-router-advert } accept\n")
	for _, r := range c.IPRules() {
		verdict := "jump deny"
		if r.Action == egress.Allow {
			verdict = "accept"
		}
		target := r.Prefix.String()
		if r.Prefix.IsSingleIP() {
			target = r.Prefix.Addr().String() // 单个 IP 不写 /32
		}
		w("    %s daddr %s %s\n", family(r.Prefix.Addr()), target, verdict)
	}
	w("    ip daddr @allow4 accept\n    ip6 daddr @allow6 accept\n")
	if c.DefaultAction() == egress.Allow {
		w("    accept\n")
	} else {
		w("    jump deny\n")
	}
	w("  }\n}\n")
	return b.String(), nil
}
```

**第 2 步：加载——`Runner` 接口。** 真正的加载就是 `nft -f -`（脚本从标准输入喂进去）。我们把"怎么执行脚本"抽象成 `Runner` 接口：

- 生产用 `ExecRunner`，调用 `nft` 命令；
- `-c` 参数是**只检查语法、不加载**（`checkOnly`），适合在真正提交前做预检；
- 测试里可以换成假的 `Runner`，模拟加载失败，验证 `Engine` 的回滚逻辑（第 4 步）。

出错时把 `nft` 的 stderr 带进错误信息——`nft` 的报错通常指明了出错的行和列，排查时非常有用。

`NewApplier` 把"生成脚本 + 加载"包装成上一课 `Engine` 要的 `Applier`。注意它用的是**参数 `new`** 来生成规则：这样当 `Engine` 回滚时调用 `applier(new, old)`，传进来的就是旧策略，同一个函数既能前进也能回滚，不需要任何额外代码。

**新建 `egress/nft/apply.go`**

```go
package nft

import (
	"context"
	"fmt"
	"os/exec"
	"strings"
	"time"

	"example.com/miniosb/egress"
)

// Runner 执行一份 nftables 脚本。
type Runner interface {
	// Run 加载脚本；checkOnly 为 true 时只检查语法，不加载。
	Run(ctx context.Context, script string, checkOnly bool) error
}

// ExecRunner 通过 nft 命令行加载脚本。
type ExecRunner struct {
	Bin string // 默认 "nft"
}

func (r ExecRunner) Run(ctx context.Context, script string, checkOnly bool) error {
	bin := r.Bin
	if bin == "" {
		bin = "nft"
	}
	args := []string{"-f", "-"}
	if checkOnly {
		args = []string{"-c", "-f", "-"}
	}
	cmd := exec.CommandContext(ctx, bin, args...)
	cmd.Stdin = strings.NewReader(script)
	out, err := cmd.CombinedOutput()
	if err != nil {
		return fmt.Errorf("nft: %w: %s", err, strings.TrimSpace(string(out)))
	}
	return nil
}

// Teardown 删除整张表（表不存在也不报错），撤销所有出站限制。
func Teardown(ctx context.Context, r Runner, cfg Config) error {
	cfg, err := cfg.withDefaults()
	if err != nil {
		return err
	}
	return r.Run(ctx, fmt.Sprintf("table inet %s\ndelete table inet %s\n", cfg.Table, cfg.Table), false)
}

// NewApplier 返回一个 egress.Applier：策略变更时重新生成并原子加载规则。
// leases 提供当前动态放行的 IP（可为 nil）；重新加载时它们会被一并写入新规则，所以不会丢失。
func NewApplier(r Runner, cfg Config, leases func() []Lease) egress.Applier {
	return func(_, next *egress.Compiled) error {
		var ls []Lease
		if leases != nil {
			ls = leases()
		}
		script, err := Ruleset(next, cfg, ls)
		if err != nil {
			return err
		}
		ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
		defer cancel()
		return r.Run(ctx, script, false)
	}
}
```

**第 3 步：测试基础设施——在独立的网络命名空间里跑整个测试包。**

**网络命名空间**是 Linux 容器的基石之一：每个命名空间有自己独立的网卡、路由表、防火墙规则。`unshare -n` 启动的进程会进入一个全新的、除了一块 **down 状态的 `lo`** 之外什么都没有的网络栈。我们在里面装 nftables 规则，**完全不会影响宿主机**，测试结束命名空间随进程一起消失。

做法是在 `TestMain` 里"自己重新执行自己"：

1. 第一次运行（父进程）：检查有没有 root 权限和 `unshare`，没有就**干净地跳过**（而不是失败）；然后用 `unshare -n <测试二进制> <原参数>` 重新启动自己，设置环境变量 `MINIOSB_NETNS_CHILD=1`，把子进程的退出码原样传回；
2. 第二次运行（子进程，已在新命名空间里）：先**把 `lo` 拉起来**（命名空间里的 `lo` 默认是 down 的），再正常执行 `m.Run()`。

拉起 `lo` 没有 `ip` 命令可用，所以直接用 `ioctl(SIOCSIFFLAGS)`——这是 `ip link set lo up` 底层真正做的事。

另外提供两个测试用的辅助：`DialAs(uid, addr)` 以指定 UID 身份发起 TCP 连接（通过 `bash` 的 `/dev/tcp`，因为我们需要一个**真正的、UID 不同的进程**来触发 `meta skuid` 规则；goroutine 没法改变自己的 UID），以及 `UDPRoundTripAs`（用 python3 发 UDP）。

**新建 `internal/nstest/nstest.go`**

```go
// Package nstest 让一个测试包在独立的网络命名空间里运行，并提供以其他 UID 发起连接的辅助函数。
package nstest

import (
	"fmt"
	"net"
	"os"
	"os/exec"
	"syscall"
	"testing"
	"time"
	"unsafe"
)

const childEnv = "MINIOSB_NETNS_CHILD"

// Main 在包的 TestMain 里调用：os.Exit(nstest.Main(m))。
func Main(m *testing.M) int {
	if os.Getenv(childEnv) == "1" {
		if err := loUp(); err != nil {
			fmt.Fprintln(os.Stderr, "无法启用 lo:", err)
			return 1
		}
		return m.Run()
	}
	if os.Geteuid() != 0 {
		fmt.Println("SKIP: 需要 root 才能创建网络命名空间")
		return 0
	}
	if err := exec.Command("unshare", "-n", "true").Run(); err != nil {
		fmt.Println("SKIP: unshare -n 不可用:", err)
		return 0
	}
	cmd := exec.Command("unshare", append([]string{"-n", os.Args[0]}, os.Args[1:]...)...)
	cmd.Env = append(os.Environ(), childEnv+"=1")
	cmd.Stdout, cmd.Stderr = os.Stdout, os.Stderr
	if err := cmd.Run(); err != nil {
		if ee, ok := err.(*exec.ExitError); ok {
			return ee.ExitCode()
		}
		fmt.Fprintln(os.Stderr, err)
		return 1
	}
	return 0
}

// loUp 把 lo 网卡拉起来，等价于 `ip link set lo up`。
func loUp() error {
	fd, err := syscall.Socket(syscall.AF_INET, syscall.SOCK_DGRAM, 0)
	if err != nil {
		return err
	}
	defer syscall.Close(fd)
	var ifr struct {
		name  [16]byte
		flags uint16
		_     [22]byte // ifreq 总共 40 字节
	}
	copy(ifr.name[:], "lo")
	ifr.flags = syscall.IFF_UP | syscall.IFF_RUNNING
	if _, _, e := syscall.Syscall(syscall.SYS_IOCTL, uintptr(fd), syscall.SIOCSIFFLAGS, uintptr(unsafe.Pointer(&ifr))); e != 0 {
		return e
	}
	return nil
}

// RequireTool 在缺少命令时跳过测试。
func RequireTool(t *testing.T, names ...string) {
	t.Helper()
	for _, n := range names {
		if _, err := exec.LookPath(n); err != nil {
			t.Skipf("缺少 %s", n)
		}
	}
}

// NobodyUID 是用来模拟"沙箱里的应用进程"的非特权用户。
const NobodyUID = 65534

func asUser(cmd *exec.Cmd, uid int) {
	if uid != 0 {
		cmd.SysProcAttr = &syscall.SysProcAttr{Credential: &syscall.Credential{Uid: uint32(uid), Gid: uint32(uid)}}
	}
}

// DialAs 以 uid 的身份连接 TCP 地址，返回是否成功以及耗时。失败（被拒绝或超时）都返回 false。
func DialAs(uid int, addr string, timeout time.Duration) (bool, time.Duration) {
	host, port, _ := net.SplitHostPort(addr)
	cmd := exec.Command("timeout", fmt.Sprint(int(timeout.Seconds())), "bash", "-c", fmt.Sprintf("exec 3<>/dev/tcp/%s/%s", host, port))
	asUser(cmd, uid)
	start := time.Now()
	err := cmd.Run()
	return err == nil, time.Since(start)
}

// UDPRoundTripAs 以 uid 的身份向 addr 发一个 UDP 包并等待回包，返回回包内容（失败时返回空串）。
func UDPRoundTripAs(uid int, addr string, payload string) string {
	host, port, _ := net.SplitHostPort(addr)
	script := fmt.Sprintf(`import socket,sys
s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM); s.settimeout(1.5)
s.sendto(sys.argv[1].encode(),(%q,%s)); sys.stdout.write(s.recvfrom(200)[0].decode())`, host, port)
	cmd := exec.Command("python3", "-c", script, payload)
	asUser(cmd, uid)
	out, err := cmd.Output()
	if err != nil {
		return ""
	}
	return string(out)
}

// TCPRoundTripAs 以 uid 的身份连接 TCP 地址、发送 payload 并读回一行，失败返回空串。
func TCPRoundTripAs(uid int, addr string, payload string) string {
	host, port, _ := net.SplitHostPort(addr)
	script := fmt.Sprintf(`import socket,sys
s=socket.create_connection((%q,%s),timeout=1.5); s.sendall(sys.argv[1].encode()+b"\n"); sys.stdout.write(s.makefile().readline().strip())`, host, port)
	cmd := exec.Command("python3", "-c", script, payload)
	asUser(cmd, uid)
	out, err := cmd.Output()
	if err != nil {
		return ""
	}
	return string(out)
}
```

**第 4 步：测试。** 分成"纯文本"和"真内核"两类。

**纯文本测试**（`Ruleset` 的输出）：规则顺序是否按优先级、默认动作、配置校验、防注入。这类测试快、能精确定位问题。

**真内核测试**，每个都是一个完整的故事：

- **`TestEnforcement`**：策略是"默认拒绝；放行 `127.0.0.2`；拒绝 `127.0.0.5`"，另有一个动态租约 `127.0.0.3`。以 `nobody` 身份去连：放行的能连、没写的被**立刻**拒绝（耗时 < 1 秒，证明用的是 reject 而不是 drop）、被拒绝网段的被拒、`127.0.0.1` 本机永远能连、而作为 sidecar 的 root 能连任何地址。再把租约撤掉重新加载，`127.0.0.3` 马上失效。
- **租约过期**：给 `127.0.0.6` 一个 2 秒的租约，现在能连、3 秒后不能——验证内核真的会自己过期元素。
- **原子替换**：故意加载一份有语法错误的脚本，加载失败，**旧规则仍然完好**。
- **DNS 重定向**：以 `nobody` 向"某个外部 DNS 服务器"`127.0.0.3:53` 发 UDP 和 TCP 查询，实际由我们监听在 `127.0.0.1:15353` 的假代理应答。
- **`Engine` 集成**：用一个会在特定条件下失败的 `Runner`，验证 `Engine.Set` 失败时内核里还是旧规则。
- **`Teardown`** 之后全部放行。

测试里用 `127.0.0.2`、`127.0.0.3`…… 当作"外部地址"：它们都在 `lo` 上，所以不需要真实网卡；我们的规则只豁免 `127.0.0.1` 而不是整个 `127.0.0.0/8`，这样这些地址会像真正的外部 IP 一样受策略约束。

**新建 `egress/nft/nft_test.go`**

```go
package nft

import (
	"context"
	"errors"
	"io"
	"net"
	"net/netip"
	"os"
	"os/exec"
	"strings"
	"sync/atomic"
	"testing"
	"time"

	"example.com/miniosb/egress"
	"example.com/miniosb/internal/nstest"
)

func TestMain(m *testing.M) { os.Exit(nstest.Main(m)) }

func compile(t *testing.T, p egress.Policy) *egress.Compiled {
	t.Helper()
	c, err := egress.Compile(p, egress.Options{})
	if err != nil {
		t.Fatal(err)
	}
	return c
}

var rn = ExecRunner{}

func apply(t *testing.T, p egress.Policy, cfg Config, leases []Lease) {
	t.Helper()
	script, err := Ruleset(compile(t, p), cfg, leases)
	if err != nil {
		t.Fatal(err)
	}
	if err := rn.Run(context.Background(), script, false); err != nil {
		t.Fatalf("加载失败: %v\n%s", err, script)
	}
}

func teardown(t *testing.T, cfg Config) {
	t.Helper()
	if err := Teardown(context.Background(), rn, cfg); err != nil {
		t.Fatal(err)
	}
}

func index(t *testing.T, s, sub string) int {
	t.Helper()
	i := strings.Index(s, sub)
	if i < 0 {
		t.Fatalf("脚本里没有 %q:\n%s", sub, s)
	}
	return i
}

func TestRulesetOrderAndContent(t *testing.T) {
	c := compile(t, egress.Policy{Egress: []egress.Rule{
		{Action: egress.Deny, Target: "10.0.0.0/8"},
		{Action: egress.Allow, Target: "203.0.113.7"},
		{Action: egress.Allow, Target: "pypi.org"}, // 域名规则不进 nftables
		{Action: egress.Deny, Target: "fd00::/8"},
	}})
	s, err := Ruleset(c, Config{BypassUID: 1000, DNSPort: 5300}, []Lease{
		{netip.MustParseAddr("1.2.3.4"), 30 * time.Second},
		{netip.MustParseAddr("2001:db8::1"), time.Hour},
		{netip.MustParseAddr("::ffff:5.6.7.8"), 0}, // IPv4-mapped 当 IPv4 处理；TTL 过小被提到 1 秒
	})
	if err != nil {
		t.Fatal(err)
	}
	order := []string{
		"table inet miniosb_egress\ndelete table inet miniosb_egress\ntable inet miniosb_egress {",
		"meta skuid 1000 return",
		"udp dport 53 redirect to :5300",
		"ct state established,related accept",
		"meta skuid 1000 accept",
		"ip daddr 127.0.0.1 accept",
		"ip daddr 10.0.0.0/8 jump deny",
		"ip daddr 203.0.113.7 accept",
		"ip6 daddr fd00::/8 jump deny",
		"ip daddr @allow4 accept",
		"ip6 daddr @allow6 accept",
	}
	prev := -1
	for _, want := range order {
		i := index(t, s, want)
		if i <= prev {
			t.Errorf("%q 的位置不对（应排在前一项之后）", want)
		}
		prev = i
	}
	if !strings.HasSuffix(strings.TrimSpace(strings.SplitAfter(s, "ip6 daddr @allow6 accept")[1]), "jump deny\n  }\n}") {
		t.Errorf("默认拒绝时，egress 链的最后一条应是 jump deny:\n%s", s)
	}
	if strings.Contains(s, "pypi.org") {
		t.Error("域名规则不应出现在 nftables 里")
	}
	index(t, s, "elements = { 1.2.3.4 timeout 30s, 5.6.7.8 timeout 1s }")
	index(t, s, "elements = { 2001:db8::1 timeout 3600s }")
}

func TestRulesetDefaultAllowAndNoBypass(t *testing.T) {
	s, err := Ruleset(compile(t, egress.Policy{DefaultAction: egress.Allow}), Config{BypassUID: -1}, nil)
	if err != nil {
		t.Fatal(err)
	}
	if strings.Contains(s, "skuid") {
		t.Error("BypassUID=-1 时不应有 skuid 规则")
	}
	if !strings.Contains(s, "ip6 daddr @allow6 accept\n    accept\n  }") {
		t.Errorf("默认放行时最后一条应是 accept:\n%s", s)
	}
}

func TestConfigValidation(t *testing.T) {
	c := compile(t, egress.Policy{})
	for name, cfg := range map[string]Config{
		"表名注入":   {Table: "x; flush ruleset"},
		"表名含大写":  {Table: "Egress"},
		"端口越界":   {DNSPort: 70000},
		"UID 非法": {BypassUID: -5},
	} {
		if _, err := Ruleset(c, cfg, nil); err == nil {
			t.Errorf("%s: 应报错", name)
		}
	}
}

func TestApplyListAndCheck(t *testing.T) {
	nstest.RequireTool(t, "nft")
	cfg := Config{Table: "t_apply", BypassUID: 0}
	defer teardown(t, cfg)
	apply(t, egress.Policy{Egress: []egress.Rule{{Action: egress.Allow, Target: "1.2.3.0/24"}}}, cfg, []Lease{{netip.MustParseAddr("9.9.9.9"), time.Minute}})
	out, err := exec.Command("nft", "list", "table", "inet", "t_apply").CombinedOutput()
	if err != nil {
		t.Fatal(err, string(out))
	}
	for _, want := range []string{"set allow4", "chain egress", "chain dns_redirect", "9.9.9.9", "ip daddr 1.2.3.0/24 accept"} {
		if !strings.Contains(string(out), want) {
			t.Errorf("nft list 的输出里没有 %q:\n%s", want, out)
		}
	}
	// -c 只检查不加载：坏脚本报错，且错误信息里带着 nft 的诊断。
	err = rn.Run(context.Background(), "table inet t_apply { chain c { bogus } }", true)
	if err == nil || !strings.Contains(err.Error(), "nft:") {
		t.Fatalf("坏脚本应报错: %v", err)
	}
}

func listen(t *testing.T, addr string) string {
	t.Helper()
	l, err := net.Listen("tcp", addr)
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
			c.Close()
		}
	}()
	return l.Addr().String()
}

func can(uid int, addr string) bool { ok, _ := nstest.DialAs(uid, addr, 2*time.Second); return ok }

func TestEnforcement(t *testing.T) {
	nstest.RequireTool(t, "nft", "bash", "timeout")
	cfg := Config{Table: "t_enf", BypassUID: 0}
	defer teardown(t, cfg)
	a2, a3, a4 := listen(t, "127.0.0.2:0"), listen(t, "127.0.0.3:0"), listen(t, "127.0.0.4:0")
	a5, a1 := listen(t, "127.0.0.5:0"), listen(t, "127.0.0.1:0")

	pol := egress.Policy{DefaultAction: egress.Deny, Egress: []egress.Rule{
		{Action: egress.Deny, Target: "127.0.0.5"}, // 排在 allow 前面，先匹配
		{Action: egress.Allow, Target: "127.0.0.2"},
		{Action: egress.Allow, Target: "127.0.0.5/32"}, // 被前面的 deny 盖住
	}}
	apply(t, pol, cfg, []Lease{{netip.MustParseAddr("127.0.0.3"), time.Minute}})

	if !can(nstest.NobodyUID, a2) {
		t.Error("127.0.0.2 在 allow 规则里，应能连")
	}
	if !can(nstest.NobodyUID, a3) {
		t.Error("127.0.0.3 有动态租约，应能连")
	}
	if !can(nstest.NobodyUID, a1) {
		t.Error("127.0.0.1 本机应永远能连")
	}
	ok, took := nstest.DialAs(nstest.NobodyUID, a4, 2*time.Second)
	if ok || took > time.Second {
		t.Errorf("127.0.0.4 不在策略里应被立刻拒绝（reject 而不是 drop），ok=%v 耗时 %v", ok, took)
	}
	if can(nstest.NobodyUID, a5) {
		t.Error("127.0.0.5 被排在前面的 deny 规则拒绝")
	}
	if !can(0, a4) {
		t.Error("root 是 sidecar（BypassUID=0），不受限制")
	}

	// 撤销租约重新加载：127.0.0.3 立刻失效；其他保持不变。
	apply(t, pol, cfg, nil)
	if can(nstest.NobodyUID, a3) {
		t.Error("租约撤销后 127.0.0.3 应被拒绝")
	}
	if !can(nstest.NobodyUID, a2) {
		t.Error("重新加载不应影响静态规则")
	}

	// 默认放行 + 一条 deny。
	apply(t, egress.Policy{DefaultAction: egress.Allow, Egress: []egress.Rule{{Action: egress.Deny, Target: "127.0.0.5"}}}, cfg, nil)
	if !can(nstest.NobodyUID, a4) || can(nstest.NobodyUID, a5) {
		t.Error("默认放行：127.0.0.4 能连，127.0.0.5 被拒")
	}

	// 撤销所有限制。
	teardown(t, cfg)
	if !can(nstest.NobodyUID, a5) {
		t.Error("Teardown 之后应全部放行")
	}
}

func TestLeaseExpiresInKernel(t *testing.T) {
	nstest.RequireTool(t, "nft", "bash", "timeout")
	cfg := Config{Table: "t_lease", BypassUID: 0}
	defer teardown(t, cfg)
	a := listen(t, "127.0.0.6:0")
	apply(t, egress.Policy{}, cfg, []Lease{{netip.MustParseAddr("127.0.0.6"), 2 * time.Second}})
	if !can(nstest.NobodyUID, a) {
		t.Fatal("租约有效期内应能连")
	}
	time.Sleep(3 * time.Second)
	if can(nstest.NobodyUID, a) {
		t.Fatal("租约过期后应被拒绝：内核应自己删除过期元素")
	}
}

func TestFailedLoadKeepsOldRules(t *testing.T) {
	nstest.RequireTool(t, "nft", "bash", "timeout")
	cfg := Config{Table: "t_atomic", BypassUID: 0}
	defer teardown(t, cfg)
	a2, a4 := listen(t, "127.0.0.2:0"), listen(t, "127.0.0.4:0")
	apply(t, egress.Policy{Egress: []egress.Rule{{Action: egress.Allow, Target: "127.0.0.2"}}}, cfg, nil)

	bad := "table inet t_atomic\ndelete table inet t_atomic\ntable inet t_atomic { chain x { this is not valid } }\n"
	if err := rn.Run(context.Background(), bad, false); err == nil {
		t.Fatal("坏脚本应加载失败")
	}
	if !can(nstest.NobodyUID, a2) || can(nstest.NobodyUID, a4) {
		t.Fatal("失败的事务必须保持旧规则完好：127.0.0.2 仍可连，127.0.0.4 仍被拒")
	}
}

func TestDNSRedirect(t *testing.T) {
	nstest.RequireTool(t, "nft", "python3")
	cfg := Config{Table: "t_dns", BypassUID: 0, DNSPort: 15353}
	defer teardown(t, cfg)

	// 假的"DNS 代理"：UDP 回 "pong:"+内容，TCP 回 "tcp-pong:"+内容。
	pc, err := net.ListenPacket("udp", "127.0.0.1:15353")
	if err != nil {
		t.Fatal(err)
	}
	defer pc.Close()
	go func() {
		buf := make([]byte, 512)
		for {
			n, addr, err := pc.ReadFrom(buf)
			if err != nil {
				return
			}
			pc.WriteTo(append([]byte("pong:"), buf[:n]...), addr)
		}
	}()
	l, err := net.Listen("tcp", "127.0.0.1:15353")
	if err != nil {
		t.Fatal(err)
	}
	defer l.Close()
	go func() {
		for {
			c, err := l.Accept()
			if err != nil {
				return
			}
			go func() {
				defer c.Close()
				buf := make([]byte, 256)
				n, _ := c.Read(buf)
				io.WriteString(c, "tcp-pong:"+strings.TrimSpace(string(buf[:n]))+"\n")
			}()
		}
	}()

	// 先不加载规则：向"外部 DNS"127.0.0.3:53 发包没有任何人应答。
	if got := nstest.UDPRoundTripAs(nstest.NobodyUID, "127.0.0.3:53", "q"); got != "" {
		t.Fatalf("没有规则时不应有应答: %q", got)
	}
	apply(t, egress.Policy{}, cfg, nil) // 默认拒绝：127.0.0.3 本身不可达，只有重定向能让它通
	if got := nstest.UDPRoundTripAs(nstest.NobodyUID, "127.0.0.3:53", "q1"); got != "pong:q1" {
		t.Errorf("UDP 53 应被重定向到代理，得到 %q", got)
	}
	if got := nstest.TCPRoundTripAs(nstest.NobodyUID, "127.0.0.3:53", "q2"); got != "tcp-pong:q2" {
		t.Errorf("TCP 53 应被重定向到代理，得到 %q", got)
	}
	// 其他端口不受影响，仍被拒绝。
	if got := nstest.UDPRoundTripAs(nstest.NobodyUID, "127.0.0.3:5353", "q3"); got != "" {
		t.Errorf("非 53 端口不应被重定向: %q", got)
	}
}

// flakyRunner 在脚本里出现 marker 时失败，其余转给真实的 nft。
type flakyRunner struct {
	marker string
	calls  atomic.Int32
}

func (f *flakyRunner) Run(ctx context.Context, script string, checkOnly bool) error {
	f.calls.Add(1)
	if f.marker != "" && strings.Contains(script, f.marker) {
		return errors.New("injected nft failure")
	}
	return rn.Run(ctx, script, checkOnly)
}

func TestEngineKeepsKernelAndMemoryInSync(t *testing.T) {
	nstest.RequireTool(t, "nft", "bash", "timeout")
	cfg := Config{Table: "t_engine", BypassUID: 0}
	defer teardown(t, cfg)
	a2, a7 := listen(t, "127.0.0.2:0"), listen(t, "127.0.0.7:0")

	eng, err := egress.NewEngine(egress.Policy{Egress: []egress.Rule{{Action: egress.Allow, Target: "127.0.0.2"}}}, egress.Options{})
	if err != nil {
		t.Fatal(err)
	}
	fr := &flakyRunner{}
	if err := eng.AddApplier(NewApplier(fr, cfg, nil)); err != nil {
		t.Fatal(err) // 注册时就会用当前策略加载一次
	}
	if !can(nstest.NobodyUID, a2) || can(nstest.NobodyUID, a7) {
		t.Fatal("初始策略应已在内核生效")
	}

	if err := eng.Set(egress.Policy{Egress: []egress.Rule{{Action: egress.Allow, Target: "127.0.0.7"}}}); err != nil {
		t.Fatal(err)
	}
	if can(nstest.NobodyUID, a2) || !can(nstest.NobodyUID, a7) {
		t.Fatal("Set 之后内核规则应已切换")
	}

	// 注入失败：Set 返回错误，内存中的策略和内核里的规则都保持上一版。
	fr.marker = "127.0.0.99"
	err = eng.Set(egress.Policy{Egress: []egress.Rule{{Action: egress.Allow, Target: "127.0.0.99"}}})
	if err == nil || !strings.Contains(err.Error(), "injected") {
		t.Fatalf("应返回注入的错误: %v", err)
	}
	if eng.IP(netip.MustParseAddr("127.0.0.7")).Allow != true || eng.IP(netip.MustParseAddr("127.0.0.99")).Allow {
		t.Error("内存里的策略应保持上一版")
	}
	fr.marker = ""
	if can(nstest.NobodyUID, a2) || !can(nstest.NobodyUID, a7) {
		t.Error("内核规则应保持（或被回滚到）上一版")
	}
}
```

**第 5 步：运行。** 注意输出里没有 `SKIP`，说明测试真的在新命名空间里跑了。最后一条命令是一个手动演示：自己开一个 `unshare -n` 的 shell，用 `nft` 命令行亲手验证——先用 `ruleset` 子命令（我们在下面的 `cmd` 里加）打印生成的脚本，再加载，再观察 nobody 用户的连接被立即拒绝。

**新建 `cmd/nftgen/main.go`**

```go
// 命令 nftgen 把一份策略 JSON 翻译成 nftables 脚本并输出到标准输出，用于查看和调试。
package main

import (
	"encoding/json"
	"flag"
	"fmt"
	"log"

	"example.com/miniosb/egress"
	"example.com/miniosb/egress/nft"
)

func main() {
	policyJSON := flag.String("policy", `{"defaultAction":"deny"}`, "出站策略 JSON")
	uid := flag.Int("bypass-uid", 0, "豁免的 sidecar UID，-1 表示不豁免")
	flag.Parse()
	var p egress.Policy
	if err := json.Unmarshal([]byte(*policyJSON), &p); err != nil {
		log.Fatal(err)
	}
	c, err := egress.Compile(p, egress.Options{AlwaysDeny: []string{"169.254.169.254"}})
	if err != nil {
		log.Fatal(err)
	}
	s, err := nft.Ruleset(c, nft.Config{BypassUID: *uid}, nil)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Print(s)
}
```

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test -race -count=1 ./egress/... ./internal/nstest/...
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/egress	3.605s
ok  	example.com/miniosb/egress/nft	7.154s
?   	example.com/miniosb/internal/nstest	[no test files]
```

**新建 `demo/nft-demo.sh`**

```bash
#!/bin/bash
# 手动演示：在全新的网络命名空间里加载生成的规则，用不同身份访问同一个地址。
set -e
BIN=${1:-/tmp/miniosb-bin}
POLICY='{"defaultAction":"deny","egress":[{"action":"allow","target":"203.0.113.0/24"},{"action":"deny","target":"10.0.0.0/8"},{"action":"allow","target":"pypi.org"}]}'
$BIN/nftgen -policy "$POLICY" > /tmp/miniosb-rules.nft
cat /tmp/miniosb-rules.nft
echo "=== 在全新的网络命名空间里加载并验证 ==="
exec unshare -n bash -c '
python3 -c "
import fcntl,socket,struct
s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM)
fcntl.ioctl(s,0x8914,struct.pack(\"16sh\",b\"lo\",0x41))"
nft -f /tmp/miniosb-rules.nft && echo "加载成功，当前表: $(nft list tables)"
python3 -m http.server 8099 --bind 127.0.0.9 >/dev/null 2>&1 &
SRV=$!
sleep 0.5
echo "--- nobody 访问 127.0.0.9（策略里没有它）:"
START=$(date +%s.%N)
setpriv --reuid=65534 --regid=65534 --clear-groups timeout 3 bash -c "exec 3<>/dev/tcp/127.0.0.9/8099" 2>&1 | head -1 || true
END=$(date +%s.%N)
echo "耗时 $(echo "$END - $START" | bc 2>/dev/null || echo 小于1) 秒（reject 立刻失败，drop 会卡到超时）"
echo "--- root(sidecar) 访问同一地址:"
timeout 3 bash -c "exec 3<>/dev/tcp/127.0.0.9/8099" && echo "连接成功"
echo "--- 被拒绝的包计数:"
nft list chain inet miniosb_egress deny | grep counter
kill $SRV
'
```

运行：

```bash
go build -o /tmp/miniosb-bin ./cmd/... && bash demo/nft-demo.sh
```

你应该看到（节选，时间/数字会略有出入）：

```
table inet miniosb_egress
delete table inet miniosb_egress
table inet miniosb_egress {
  set allow4 {
    type ipv4_addr
    flags timeout
  }
  set allow6 {
    type ipv6_addr
    flags timeout
  }
  chain deny {
    counter
    meta l4proto tcp reject with tcp reset
    reject with icmpx type admin-prohibited
  }
  chain dns_redirect {
    type nat hook output priority -100; policy accept;
    meta skuid 0 return
    udp dport 53 redirect to :15353
    tcp dport 53 redirect to :15353
  }
  chain egress {
    type filter hook output priority 0; policy accept;
    ct state established,related accept
    meta skuid 0 accept
    ip daddr 127.0.0.1 accept
    ip6 daddr ::1 accept
    icmpv6 type { nd-neighbor-solicit, nd-neighbor-advert, nd-router-solicit, nd-router-advert } accept
    ip daddr 169.254.169.254 jump deny
    ip daddr 203.0.113.0/24 accept
    ip daddr 10.0.0.0/8 jump deny
    ip daddr @allow4 accept
    ip6 daddr @allow6 accept
    jump deny
  }
}
=== 在全新的网络命名空间里加载并验证 ===
加载成功，当前表: table inet miniosb_egress
--- nobody 访问 127.0.0.9（策略里没有它）:
bash: connect: Connection refused
耗时 .010088081 秒（reject 立刻失败，drop 会卡到超时）
--- root(sidecar) 访问同一地址:
连接成功
--- 被拒绝的包计数:
		counter packets 1 bytes 60
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 规则逐条 `nft add` | 中途失败会留下半套规则，沙箱既没放开也没锁死；用 `nft -f -` 一次性原子加载整份脚本 |
| sidecar 自己的出站也被拦 | 代理连不上上游 DNS；要给 sidecar 的 UID 豁免 |
| 回滚时再写一套“撤销”逻辑 | `NewApplier` 用参数 `new` 生成规则，`Engine` 回滚时传入旧策略，同一个函数既前进又回滚 |
| 测试在宿主机网络里跑 | 会改到真实规则，且需要 root；必须在新的网络命名空间里跑 |
| 没有 root 或没有 nft 时测试直接失败 | 应该显式 `SKIP` 并说明；输出里没有 SKIP 才说明测试真的跑了 |

## 思考题

1. （原理）为什么 DNS 重定向要在内核做，而不是让程序改 `resolv.conf`？
2. （变形）默认拒绝的规则放在链的哪里？
3. （场景）规则加载成功，但沙箱里连放行的 IP 也连不上，怎么查？

## 艾宾浩斯复习区

**次日**：不看代码，说出 egress 的两道防线分别拦什么、各自绕不过什么。
**第 4 天**：手写一个把“允许的 CIDR 列表”翻译成 nftables 脚本的纯函数，并对输出文本写断言。

- 答案要点（先自己做，再看答案）
    1. 程序可以不用 `resolv.conf`（自带解析库、硬编码上游）；内核层的重定向不依赖应用配合，查询无论发往哪个 DNS 服务器都会落到代理手里。
    2. 出站方向的 filter 链，策略（policy）设为 drop，再按允许集合逐条放行；放行规则里要有 established/related 的回包处理，否则连回包都被丢。
    3. `nft list ruleset` 看规则是否在目标命名空间里；看 UID 豁免和回包规则；看集合里有没有这个 IP 以及租约是否过期。

> ⚠️
>
> **需核对**：本课需要 Linux、root 与 `nft`；没有这些环境时测试会显式跳过。规则细节随内核/nft 版本可能有差异。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.7 DNS 代理：手写 DNS 报文编解码与按策略拦截](O.7-DNS-%E4%BB%A3%E7%90%86%EF%BC%9A%E6%89%8B%E5%86%99-DNS-%E6%8A%A5%E6%96%87%E7%BC%96%E8%A7%A3%E7%A0%81%E4%B8%8E%E6%8C%89%E7%AD%96%E7%95%A5%E6%8B%A6%E6%88%AA.md)　｜　下一篇：[O.9 动态放行：DNS 答案变成带 TTL 的 nftables 租约（失败即关闭）](O.9-%E5%8A%A8%E6%80%81%E6%94%BE%E8%A1%8C%EF%BC%9ADNS-%E7%AD%94%E6%A1%88%E5%8F%98%E6%88%90%E5%B8%A6-TTL-%E7%9A%84-nftables-%E7%A7%9F%E7%BA%A6%EF%BC%88%E5%A4%B1%E8%B4%A5%E5%8D%B3%E5%85%B3%E9%97%AD%EF%BC%89.md)
