# S.2d 网络隔离、egress 代理与 PID 1 的 init 职责

> 进阶 ｜ 建议 75 分钟 ｜ 运行验证：部分实跑 ｜ 版本基线：Go 1.27.1

> ⌨️
>
> 本课现在是「逐课可敲」：往下翻到「跟敲」一节，按步骤照着敲就能把 minibox 的这一课实现出来；原来的「巩固实验」改为选做。

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 S · P1 进阶｜预计 75 分钟｜前置：S.2b｜基础版 capstone 可以跳过网络部分；加固版需要

## 🎯 今天学什么

两件事。①**网络**：新建的网络命名空间里只有一张 DOWN 的回环网卡；沙箱要么完全断网，要么只放行受控出口。你会实现"断网 + 回环可用 + 通过 unix 套接字访问宿主上的出口代理"。②**PID 1 的职责**：它收养孤儿并回收、对信号有特殊规则、退出码要透传——不处理的话会出现僵尸堆积和 `docker stop` 要等 10 秒的现象。

## 为什么要有这一课（和你的工作的联系）

沙箱最常见的两个需求是"别让用户代码随便联网"和"别让容器里堆满僵尸进程"。你排查过的容器里 `Z` 状态进程、`kubectl delete pod` 迟迟不结束，原因都在这里。

## 1. 网络命名空间：新建出来是断的

`CLONE_NEWNET` 之后，进程看到的只有一个 `lo`，而且**默认是 DOWN**。结果有两个：访问任何外部地址是 `network is unreachable`；连访问自己的 `127.0.0.1` 也是 unreachable，直到把 `lo` 拉起来（等价于 `ip link set lo up`）。

```go
// 通过 ioctl 把 lo 拉起来（见 box/netns.go）
fd, _ := syscall.Socket(syscall.AF_INET, syscall.SOCK_DGRAM, 0)
var r ifreqFlags
copy(r.name[:], "lo")
syscall.Syscall(syscall.SYS_IOCTL, uintptr(fd), syscall.SIOCGIFFLAGS, uintptr(unsafe.Pointer(&r)))
r.flags |= syscall.IFF_UP
syscall.Syscall(syscall.SYS_IOCTL, uintptr(fd), syscall.SIOCSIFFLAGS, uintptr(unsafe.Pointer(&r)))
```

## 2. 受控出口：unix 套接字 + 只读绑定

与其给沙箱一张真实网卡再用防火墙限制，不如**根本不给网**，只把宿主上一个代理的 unix 套接字所在目录以**只读**方式绑定进沙箱。沙箱里的程序连上套接字，把目标域名发给代理，由代理决定放行与否并替它访问。这样出口策略（白名单、审计、限速）集中在宿主一处。

注意：对 unix 套接字 `connect` 需要的是对套接字文件的写权限，而不是对目录的写权限；只读绑定的目录里仍然可以连接，但不能在里面创建文件。

真实网络方案（veth 对 + 网桥 + nftables 或者 CNI）本课**只讲概念，没有实跑**，见末尾核对说明。

## 3. PID 1 的三件事

- **收养孤儿并回收**：命名空间里所有孤儿都挂到 PID 1 下；它不 `wait` 就会堆成僵尸。
- **信号规则**：内核对 PID 1 有保护，**没有安装 handler 的信号会被忽略**（来自命名空间内部的信号）。所以普通程序当 PID 1 时收到 SIGTERM 会装作没听见。
- **退出码透传**：PID 1 退出，命名空间就销毁；如果 PID 1 是你写的 init，它必须把目标程序的退出状态原样退出，否则调用方永远看到 0。

最小 init 做的就是：fork 出目标 → 转发 SIGTERM/SIGINT/SIGHUP → 循环 `wait4(-1)` 回收所有子进程 → 目标退出时以相同状态退出。

```go
for {
	var ws syscall.WaitStatus
	wpid, err := syscall.Wait4(-1, &ws, 0, nil)
	if err == syscall.EINTR { continue }
	if err != nil { os.Exit(0) } // ECHILD：没有子进程了
	if wpid == pid {
		switch {
		case ws.Exited():   os.Exit(ws.ExitStatus())
		case ws.Signaled(): os.Exit(128 + int(ws.Signal()))
		}
	}
}
```

## 代码先行

实测（Go 1.24.7，Linux 6.18，root）：

```
[网络]
NetNone 网卡=[lo(up|loopback|running)]                         ← 我们把 lo 拉起来了
NetNone dial 1.1.1.1:80      → dial tcp 1.1.1.1:80: connect: network is unreachable
NetNone 回环自连             → "pong\n"
故障 no-lo 回环自连           → dial tcp 127.0.0.1:40397: connect: network is unreachable
共享宿主网络 网卡=[lo ifb0 ifb1 eth0(up|broadcast|multicast|running)]   ← 对照：没隔离

[egress 代理，unix 套接字，目录只读绑定到 /egress]
允许的目标 example.com → 代理应答: ALLOW example.com
不允许的目标 evil.test → 代理应答: DENY evil.test
绕过代理直连 1.1.1.1:80 → dial tcp 1.1.1.1:80: connect: network is unreachable
在只读绑定目录里写文件 → open /egress/pwn: read-only file system

[PID 1]
目标自己是 PID 1（无 init）→ 制造 5 个孤儿；400ms 后僵尸数 = 5
PID 1 是 mini-init         → 制造 5 个孤儿；400ms 后僵尸数 = 0
exit 3                     → reason=exited code=3
(mini-init) exit 7         → reason=exited code=7     ← 退出码透传
PID 1（/bin/sleep 无 handler）收到 SIGTERM → 1.9s 才结束
对照：非 PID 1 的 sleep 收到 SIGTERM       → 0s 结束 err=signal: terminated
```

示例里的代理只回 ALLOW/DENY，不真的转发流量——它验证的是**沙箱能连上代理、代理能决策、绕过代理会失败**这条链路，不是一个可用的代理。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 新建 netns 后没拉起 `lo` | 程序连自己的 127.0.0.1 也失败，很多语言运行时/测试框架会因此启动失败 |
| 只读绑定的套接字目录被误解为"不能连" | 只读不影响 connect；真正要防的是在目录里放文件或替换套接字 |
| 套接字文件权限太严 | 降权后的用户 connect 被拒；示例里把套接字设成了 0666，真实环境要结合 uid 和目录权限设计 |
| 用户程序自己是 PID 1 又不处理 SIGTERM | 停止时一直拖到被强杀（docker stop 等 10 秒就是这个现象） |
| 不回收孤儿 | 僵尸堆积，占满 PID 额度（cgroup 的 pids.max），后面的 fork 全部失败 |
| init 退出码固定为 0 | 调用方无法区分成功与失败，重试逻辑失效 |
| 以为 NetNone 就够安全 | unix 套接字、继承的文件描述符、共享的 IPC 都是旁路，需要逐个审视 |

## 和你的工作的联系

k8s 的 pause 容器、tini、`shareProcessNamespace` 都是围绕"PID 1 谁来当"设计的；Pod 的 NetworkPolicy 与 egress 网关解决的是第 2 节同一个问题的另一种实现。你的沙箱平台如果有"用户代码需要访问包仓库"的需求，egress 代理就是标准形态。

## 思考题

1. （原理）为什么新建 netns 里连 127.0.0.1 也会 unreachable？
2. （变形）PID 1 的 mini-init 为什么要转发信号而不是自己处理后退出？
3. （场景）线上容器里出现几十个僵尸，应该从镜像、启动命令、运行时三个层面分别检查什么？
4. （设计）egress 代理应该按域名还是按 IP 放行？各自的绕过方式是什么？

## 跟敲：把 minibox 一课一课敲出来

接着上一课的 minibox 项目往下敲（规则同 S.1a：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `08-s2d`。

**第 1 步：`Config` 再加两个字段，故障开关多一个名字。** `NetNone` 让沙箱进入一个全新的、没有任何网卡的网络命名空间；`Init` 让沙箱里的 1 号进程换成我们自己写的一个最小 init。

**修改 `box/config.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
// no-clone-rule（seccomp 里不拦带 CLONE_NEW* 标志的 clone）。
```

新：

```go
// no-clone-rule（seccomp 里不拦带 CLONE_NEW* 标志的 clone）、
	// no-lo（新网络命名空间里不把 lo 拉起来）。
```

**修改 `box/config.go`**：在下面这行之后插入新代码

锚点行：

```go
Seccomp bool
```

插入的代码：

```go
// 进入全新的网络命名空间：没有网卡、没有路由，宿主网络完全不可见。
NetNone bool
// 在 PID 1 的位置放一个最小 init：回收孤儿进程、转发信号、把目标的退出状态原样带出来。
Init bool
```

**第 2 步：创建网络命名空间，并把 `lo` 拉起来。** 新的网络命名空间里只有一块处于 DOWN 状态的 `lo`——连 `127.0.0.1` 都不通，很多程序（包括测试里的本地服务）会因此莫名其妙地失败。Go 的标准库没有"设置网卡状态"的封装，我们直接用 `ioctl(SIOCSIFFLAGS)`，等价于 `ip link set lo up`。

**修改 `box/run.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true, Cloneflags: flags, Pdeathsig: syscall.SIGKILL}
```

新：

```go
if cfg.NetNone {
	flags |= syscall.CLONE_NEWNET
}
cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true, Cloneflags: flags, Pdeathsig: syscall.SIGKILL}
```

**新建 `box/netns.go`**

```go
package box

import (
	"syscall"
	"unsafe"
)

// ifreqFlags 是内核 struct ifreq 的一个视图：16 字节的网卡名 + 2 字节 flags + 22 字节填充，一共 40 字节。
type ifreqFlags struct {
	name  [16]byte
	flags uint16
	_     [22]byte
}

// loUp 把 lo 拉起来（等价于 ip link set lo up）。
func loUp() error {
	fd, err := syscall.Socket(syscall.AF_INET, syscall.SOCK_DGRAM, 0)
	if err != nil {
		return err
	}
	defer syscall.Close(fd)
	var r ifreqFlags
	copy(r.name[:], "lo")
	if _, _, e := syscall.Syscall(syscall.SYS_IOCTL, uintptr(fd), syscall.SIOCGIFFLAGS, uintptr(unsafe.Pointer(&r))); e != 0 {
		return e
	}
	r.flags |= syscall.IFF_UP
	if _, _, e := syscall.Syscall(syscall.SYS_IOCTL, uintptr(fd), syscall.SIOCSIFFLAGS, uintptr(unsafe.Pointer(&r))); e != 0 {
		return e
	}
	return nil
}
```

**修改 `box/init.go`**：在下面这行之前插入新代码

锚点行：

```go
if c.Cwd != "" {
```

插入的代码：

```go
// 新网络命名空间里的 lo 默认是 DOWN 的。必须在 seccomp 之前做（后面 ioctl 虽然没被拦，但原则上"先干活，再收紧"）。
if c.NetNone && !c.fault("no-lo") {
	if err := loUp(); err != nil {
		return stage("lo up", err)
	}
}
```

**第 3 步：payload 里加几个网络相关的子命令。** 放在一个新文件里，`main.go` 里只多几行 `case`。

**新建 `payload/netcmds.go`**

```go
package main

import (
	"fmt"
	"io"
	"net"
	"os"
	"time"
)

// nsNet 打印自己所在网络命名空间的标识，形如 net:[4026531840]。两个进程标识相同，才在同一个命名空间里。
func nsNet() {
	l, err := os.Readlink("/proc/self/ns/net")
	fmt.Println(l, err)
}

// ifaces 列出自己能看到的网卡和它们的状态。
func ifaces() {
	is, err := net.Interfaces()
	if err != nil {
		fmt.Println("interfaces →", err)
		return
	}
	for _, i := range is {
		state := "down"
		if i.Flags&net.FlagUp != 0 {
			state = "up"
		}
		fmt.Printf("%s(%s) ", i.Name, state)
	}
	fmt.Println()
}

// dial 尝试连一个 TCP 地址。
func dial(addr string) {
	c, err := net.DialTimeout("tcp", addr, 2*time.Second)
	if c != nil {
		c.Close()
	}
	fmt.Printf("连接 %s → %v\n", addr, err)
}

// listenLo 在回环地址上自己监听、自己连自己。
func listenLo() {
	l, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		fmt.Println("listen →", err)
		return
	}
	go func() {
		c, err := l.Accept()
		if err == nil {
			io.WriteString(c, "pong\n")
			c.Close()
		}
	}()
	c, err := net.Dial("tcp", l.Addr().String())
	if err != nil {
		fmt.Println("dial lo →", err)
		return
	}
	b, _ := io.ReadAll(c)
	fmt.Printf("本地回环自连 → %q\n", b)
}

// unixCall 连一个 unix 套接字，发一行主机名，打印对方的应答。
func unixCall(sock, host string) {
	c, err := net.Dial("unix", sock)
	if err != nil {
		fmt.Println("连接 unix 套接字 →", err)
		return
	}
	io.WriteString(c, host+"\n")
	b, _ := io.ReadAll(c)
	fmt.Printf("代理应答: %s", b)
}
```

**修改 `payload/main.go`**：在下面这行之前插入新代码

锚点行：

```go
default:
	fmt.Println("unknown", args)
```

插入的代码：

```go
case "nsnet":
	nsNet()
case "ifaces":
	ifaces()
case "dial":
	dial(arg(1, "1.1.1.1:80"))
case "listen-lo":
	listenLo()
case "unix":
	unixCall(arg(1, "/egress/proxy.sock"), arg(2, "example.com"))
```

**第 4 步：测试网络隔离。** 最后一个测试是整门课里最有"产品味道"的设计：既然沙箱里没有网络，那沙箱里的程序要访问外部服务怎么办？答案是**一个 unix 套接字**——宿主上跑一个出口代理，把它所在的目录只读地绑定进沙箱。沙箱里的程序只能和这个代理说话，代理决定放行谁。注意路径形式的 unix 套接字**不受网络命名空间约束**（抽象套接字才受），这正是它能当"唯一出口"的原因。

**新建 `box/net_test.go`**

```go
package box_test

import (
	"fmt"
	"net"
	"os"
	"path/filepath"
	"strings"
	"testing"
)

func TestNetNamespaceIsolation(t *testing.T) {
	host, err := os.Readlink("/proc/self/ns/net")
	if err != nil {
		t.Skip(err)
	}
	shared := txt(P(t, rootBase(), "nsnet"))
	c := rootBase()
	c.NetNone = true
	own := txt(P(t, c, "nsnet"))
	if !strings.HasPrefix(shared, host) {
		t.Fatalf("不设 NetNone 应该和宿主同一个网络命名空间: host=%s sandbox=%s", host, shared)
	}
	if strings.HasPrefix(own, host) || !strings.HasPrefix(own, "net:[") {
		t.Fatalf("NetNone 应该有自己的网络命名空间: host=%s sandbox=%s", host, own)
	}
	t.Logf("宿主 %s；不设 NetNone → %s；NetNone → %s", host, shared, own)
}

func TestLoopbackMustBeBroughtUp(t *testing.T) {
	c := rootBase()
	c.NetNone = true
	if got := txt(P(t, c, "ifaces")); got != "lo(up)" {
		t.Fatalf("NetNone 应该只剩一块 lo 且是 up: %q", got)
	}
	if got := txt(P(t, c, "listen-lo")); !strings.Contains(got, `"pong\n"`) {
		t.Fatalf("lo 起来之后本地回环应该通: %s", got)
	}
	if got := txt(P(t, c, "dial", "1.1.1.1:80")); !strings.Contains(got, "network is unreachable") {
		t.Fatalf("没有路由，外网应该不可达: %s", got)
	}

	c.Faults = []string{"no-lo"}
	if got := txt(P(t, c, "ifaces")); got != "lo(down)" {
		t.Fatalf("故障 no-lo：lo 应该是 down: %q", got)
	}
	bad := txt(P(t, c, "listen-lo"))
	// lo 是 down 的：监听本地地址居然成功，但连接 127.0.0.1 会失败——这种"一半好使"的症状最难排查。
	if !strings.Contains(bad, "dial lo") || !strings.Contains(bad, "network is unreachable") {
		t.Fatalf("故障 no-lo：连 127.0.0.1 应该失败: %s", bad)
	}
	t.Logf("正常：ifaces=lo(up)；回环自连成功；外网 → network is unreachable")
	t.Logf("故障 no-lo：ifaces=lo(down)；%s", bad)
}

func TestEgressOnlyThroughUnixSocket(t *testing.T) {
	dir := t.TempDir()
	_ = os.Chmod(dir, 0o755)
	sock := filepath.Join(dir, "proxy.sock")
	l, err := net.Listen("unix", sock)
	if err != nil {
		t.Fatal(err)
	}
	defer l.Close()
	_ = os.Chmod(sock, 0o666) // 沙箱里的 nobody 要能连
	allow := map[string]bool{"example.com": true}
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
				host := strings.TrimSpace(string(buf[:n]))
				if allow[host] {
					fmt.Fprintf(c, "ALLOW %s\n", host)
				} else {
					fmt.Fprintf(c, "DENY %s\n", host)
				}
			}()
		}
	}()

	c := hard() // nobody + 全套防护
	c.Rootfs = freshRoot(t)
	c.NetNone = true
	c.Binds = map[string]string{dir: "/egress"}
	okRes := txt(P(t, c, "unix", "/egress/proxy.sock", "example.com"))
	denyRes := txt(P(t, c, "unix", "/egress/proxy.sock", "evil.test"))
	direct := txt(P(t, c, "dial", "1.1.1.1:80"))
	write := txt(P(t, c, "write", "/egress/pwn"))
	if okRes != "代理应答: ALLOW example.com" || denyRes != "代理应答: DENY evil.test" {
		t.Fatalf("代理应答不对: %q %q", okRes, denyRes)
	}
	if !strings.Contains(direct, "network is unreachable") {
		t.Fatalf("绕过代理直连应该失败: %s", direct)
	}
	if !strings.Contains(write, "read-only file system") {
		t.Fatalf("绑定目录应该只读，沙箱不能往里写: %s", write)
	}
	t.Logf("允许的目标 → %s", okRes)
	t.Logf("不允许的目标 → %s", denyRes)
	t.Logf("绕过代理直连 → %s", direct)
	t.Logf("在只读绑定目录里写文件 → %s", write)
}
```

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./box -v -count=1 -run 'NetNamespace|Loopback|Egress'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestNetNamespaceIsolation
    net_test.go:27: 宿主 net:[4026531833]；不设 NetNone → net:[4026531833] <nil>；NetNone → net:[4026532270] <nil>
--- PASS: TestNetNamespaceIsolation (0.02s)
=== RUN   TestLoopbackMustBeBroughtUp
    net_test.go:52: 正常：ifaces=lo(up)；回环自连成功；外网 → network is unreachable
    net_test.go:53: 故障 no-lo：ifaces=lo(down)；dial lo → dial tcp 127.0.0.1:37983: connect: network is unreachable
--- PASS: TestLoopbackMustBeBroughtUp (0.05s)
=== RUN   TestEgressOnlyThroughUnixSocket
    net_test.go:104: 允许的目标 → 代理应答: ALLOW example.com
    net_test.go:105: 不允许的目标 → 代理应答: DENY evil.test
    net_test.go:106: 绕过代理直连 → 连接 1.1.1.1:80 → dial tcp 1.1.1.1:80: connect: network is unreachable
    net_test.go:107: 在只读绑定目录里写文件 → 写 /egress/pwn → open /egress/pwn: read-only file system
--- PASS: TestEgressOnlyThroughUnixSocket (0.07s)
PASS
ok  	example.com/minibox/box	0.599s
```

**第 5 步：最小 init。** 现在回到进程。上一课（S.2a）我们看到：PID 1 有两个特殊待遇——不带 handler 的信号会被忽略，而且所有孤儿都会被过继给它。如果沙箱里的目标程序恰好是 PID 1，它既收不了信号，又不会去回收孤儿（于是僵尸堆积）。解决办法和 Docker 的 `--init`、tini 一样：让**我们自己的、几十行的小程序**当 PID 1，目标程序当它的子进程。

三个要点，注释里都有：

1. `signal.Notify` 必须在 `ForkExec` **之前**注册，否则两者之间到达的信号会丢；
2. fork 成功后要关掉 fd 5。init 会一直活着，而父进程是靠"fd 5 读到 EOF"判断初始化阶段结束的；
3. 退出码约定同 Docker：目标正常退出就原样带出，被信号杀死就是 `128+信号号`。

**新建 `box/miniinit.go`**

```go
package box

import (
	"os"
	"os/signal"
	"syscall"
)

// runAsInit 让本进程留在 PID 1 的位置：启动目标、回收所有孤儿、转发信号，并以目标的退出状态退出。
// 注意：seccomp / no_new_privs 已经施加在当前（已 LockOSThread 的）线程上，fork 出的目标会继承它们。
func runAsInit(c Config) error {
	sigs := make(chan os.Signal, 8)
	signal.Notify(sigs, syscall.SIGTERM, syscall.SIGINT, syscall.SIGHUP) // 先注册，再 fork：不丢信号
	pid, err := syscall.ForkExec(c.Argv[0], c.Argv, &syscall.ProcAttr{
		Env: c.Env, Files: []uintptr{0, 1, 2},
	})
	if err != nil {
		return stage("fork target", err)
	}
	// 目标已经成功启动，初始化阶段到此结束：关掉 fd 5，父进程读到 EOF 就知道"没出错"。
	_ = syscall.Close(5)
	go func() {
		for s := range sigs {
			_ = syscall.Kill(pid, s.(syscall.Signal))
		}
	}()
	for {
		var ws syscall.WaitStatus
		wpid, err := syscall.Wait4(-1, &ws, 0, nil) // -1：任何子进程，包括被过继给我们的孤儿
		if err == syscall.EINTR {
			continue
		}
		if err != nil { // ECHILD：已经没有任何子进程了
			os.Exit(0)
		}
		if wpid == pid {
			switch {
			case ws.Exited():
				os.Exit(ws.ExitStatus())
			case ws.Signaled():
				os.Exit(128 + int(ws.Signal()))
			}
		}
	}
}
```

**修改 `box/init.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
return stage("exec", syscall.Exec(c.Argv[0], c.Argv, c.Env))
```

新：

```go
if c.Init {
	return runAsInit(c)
}
return stage("exec", syscall.Exec(c.Argv[0], c.Argv, c.Env))
```

**第 6 步：给 payload 加"制造孤儿"和"自杀"。**

**新建 `payload/procs.go`**

```go
package main

import (
	"fmt"
	"os"
	"os/exec"
	"strconv"
	"strings"
	"syscall"
	"time"
	"unsafe"
)

// orphanChild 启动一个孙进程但不等待，然后立刻退出 → 孙进程变成孤儿，被过继给 PID 1。
func orphanChild() {
	_ = exec.Command("/bin/payload", "sleep", "0.05").Start()
}

// orphans 制造 n 个孤儿，等它们退出，然后数一数 /proc 里的僵尸。
func orphans(n int) {
	for i := 0; i < n; i++ {
		_ = exec.Command("/bin/payload", "orphan-child").Run()
	}
	time.Sleep(400 * time.Millisecond)
	ents, _ := os.ReadDir("/proc")
	z := 0
	for _, e := range ents {
		if _, err := strconv.Atoi(e.Name()); err != nil {
			continue
		}
		b, _ := os.ReadFile("/proc/" + e.Name() + "/stat")
		s := string(b)
		if i := strings.LastIndexByte(s, ')'); i > 0 && len(s) > i+2 && s[i+2] == 'Z' {
			z++
		}
	}
	fmt.Printf("orphans=%d zombies=%d\n", n, z)
}

// sleepNoHandler 模拟一个 C 程序：把 SIGTERM 的处理方式改回内核默认（SIG_DFL）再睡觉。
// Go 运行时默认给每个信号都装了自己的 handler（收到 SIGTERM 会主动 exit），而真正的"没有 handler"
// 才是 PID 1 会被内核无视信号的情形。
func sleepNoHandler(sec string) {
	var sa struct{ handler, flags, restorer, mask uint64 } // 内核的 struct sigaction，全 0 即 SIG_DFL
	_, _, e := syscall.RawSyscall6(syscall.SYS_RT_SIGACTION, uintptr(syscall.SIGTERM), uintptr(unsafe.Pointer(&sa)), 0, 8, 0, 0)
	if e != 0 {
		fmt.Println("rt_sigaction →", e)
		return
	}
	d, _ := strconv.ParseFloat(sec, 64)
	time.Sleep(time.Duration(d * float64(time.Second)))
}

// selfKill 给自己发 SIGKILL。如果自己是 PID 1，这个信号会被内核忽略（来自命名空间内部）。
func selfKill() {
	_ = syscall.Kill(os.Getpid(), syscall.SIGKILL)
	time.Sleep(time.Second)
	fmt.Println("还活着")
}
```

**修改 `payload/main.go`**：在下面这行之前插入新代码

锚点行：

```go
default:
	fmt.Println("unknown", args)
```

插入的代码：

```go
case "orphan-child":
	orphanChild()
case "orphans":
	n, _ := strconv.Atoi(arg(1, "5"))
	orphans(n)
case "selfkill":
	selfKill()
case "sleep-nohandler":
	sleepNoHandler(arg(1, "30"))
```

**第 7 步：测试。**

**新建 `box/miniinit_test.go`**

```go
package box_test

import (
	"strconv"
	"testing"
	"time"

	"example.com/minibox/box"
)

func TestMiniInitReapsZombies(t *testing.T) {
	zombies := func(init bool) int {
		c := rootBase()
		c.Init = init
		m := kv(txt(P(t, c, "orphans", "5")))
		n, err := strconv.Atoi(m["zombies"])
		if err != nil {
			t.Fatalf("输出解析失败: %v", m)
		}
		return n
	}
	without, with := zombies(false), zombies(true)
	if without < 1 {
		t.Fatalf("目标自己是 PID 1 又不回收孤儿：应该堆出僵尸，实际 %d", without)
	}
	if with != 0 {
		t.Fatalf("mini-init 应该回收所有孤儿，实际还有 %d 个僵尸", with)
	}
	t.Logf("目标自己是 PID 1 → 5 个孤儿之后僵尸数 = %d", without)
	t.Logf("PID 1 是 mini-init → 僵尸数 = %d", with)
}

func TestMiniInitExitStatus(t *testing.T) {
	c := rootBase()
	c.Init = true
	r := P(t, c, "exit", "7")
	if r.Reason != box.ReasonExited || r.ExitCode != 7 {
		t.Fatalf("目标退出码 7 应该原样带出: %+v", r)
	}
	// 目标不是 PID 1，所以它可以被 SIGKILL 杀死（自己给自己也行）；mini-init 把它翻译成 128+9。
	k := P(t, c, "selfkill")
	if k.Reason != box.ReasonExited || k.ExitCode != 137 {
		t.Fatalf("被 SIGKILL 杀死应该是 128+9=137: %+v", k)
	}
	t.Logf("exit 7 → reason=%s code=%d；selfkill → reason=%s code=%d（128+9）", r.Reason, r.ExitCode, k.Reason, k.ExitCode)
}

// 目标是 PID 1 且没装 SIGTERM handler（像大多数 C 程序那样）时，来自外面的 SIGTERM 会被内核直接丢掉，
// 只能等宽限期过后被 SIGKILL。有了 mini-init，目标不再是 PID 1，SIGTERM 立刻生效。
func TestMiniInitMakesTermWork(t *testing.T) {
	wall := func(init bool) time.Duration {
		c := rootBase()
		c.Init = init
		c.Timeout, c.Grace = 200*time.Millisecond, 1500*time.Millisecond
		r := P(t, c, "sleep-nohandler", "30")
		if r.Reason != box.ReasonTimeout {
			t.Fatalf("init=%v: reason=%s", init, r.Reason)
		}
		return r.Wall
	}
	without, with := wall(false), wall(true)
	if without < 1500*time.Millisecond {
		t.Fatalf("目标是 PID 1：SIGTERM 应该被忽略，要等到宽限期后的 SIGKILL，实际 %v", without)
	}
	if with > time.Second {
		t.Fatalf("有 mini-init：SIGTERM 应该立刻生效，实际 %v", with)
	}
	t.Logf("目标是 PID 1 → 超时后 %v 才结束（吃满了 1.5s 宽限期）", without.Round(10*time.Millisecond))
	t.Logf("有 mini-init  → 超时后 %v 就结束了", with.Round(10*time.Millisecond))
}
```

**第 8 步：运行。**

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./box -v -count=1 -run 'NetNamespace|Loopback|Egress|MiniInit'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestMiniInitReapsZombies
    miniinit_test.go:29: 目标自己是 PID 1 → 5 个孤儿之后僵尸数 = 5
    miniinit_test.go:30: PID 1 是 mini-init → 僵尸数 = 0
--- PASS: TestMiniInitReapsZombies (0.86s)
=== RUN   TestMiniInitExitStatus
    miniinit_test.go:45: exit 7 → reason=exited code=7；selfkill → reason=exited code=137（128+9）
--- PASS: TestMiniInitExitStatus (0.02s)
=== RUN   TestMiniInitMakesTermWork
    miniinit_test.go:68: 目标是 PID 1 → 超时后 1.7s 才结束（吃满了 1.5s 宽限期）
    miniinit_test.go:69: 有 mini-init  → 超时后 200ms 就结束了
--- PASS: TestMiniInitMakesTermWork (1.90s)
=== RUN   TestNetNamespaceIsolation
    net_test.go:27: 宿主 net:[4026531833]；不设 NetNone → net:[4026531833] <nil>；NetNone → net:[4026532271] <nil>
--- PASS: TestNetNamespaceIsolation (0.02s)
=== RUN   TestLoopbackMustBeBroughtUp
    net_test.go:52: 正常：ifaces=lo(up)；回环自连成功；外网 → network is unreachable
    net_test.go:53: 故障 no-lo：ifaces=lo(down)；dial lo → dial tcp 127.0.0.1:37709: connect: network is unreachable
--- PASS: TestLoopbackMustBeBroughtUp (0.04s)
=== RUN   TestEgressOnlyThroughUnixSocket
    net_test.go:104: 允许的目标 → 代理应答: ALLOW example.com
    net_test.go:105: 不允许的目标 → 代理应答: DENY evil.test
    net_test.go:106: 绕过代理直连 → 连接 1.1.1.1:80 → dial tcp 1.1.1.1:80: connect: network is unreachable
    net_test.go:107: 在只读绑定目录里写文件 → 写 /egress/pwn → open /egress/pwn: read-only file system
--- PASS: TestEgressOnlyThroughUnixSocket (0.06s)
PASS
ok  	example.com/minibox/box	3.299s
```

运行：

```bash
go test ./box -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/minibox/box	8.214s
```

## 巩固实验（选做，跟敲完成后再做；45–60 分钟）

1. 实现 `loUp`，写测试：不拉起时回环自连失败，拉起后返回 pong。
2. 在宿主起一个 unix 套接字代理，把目录只读绑定进沙箱，复现表中四条结果。
3. 实现 mini-init（转发信号、回收孤儿、透传退出码），复现僵尸 5 → 0 和 exit 7。
4. 复现 PID 1 忽略 SIGTERM：对照实验必须包含"非 PID 1"的一组。
5. 扩展代理：真的转发 HTTP CONNECT 到白名单域名，并写出绕过代理的测试。

## 艾宾浩斯复习区

**次日**：说出 PID 1 的三件事，以及新建 netns 的初始状态。

**第 4 天**：画出"沙箱 → unix 套接字 → 宿主代理 → 外网"的链路，标出每一段的访问控制点。

- 答案要点（先自己做，再看答案）
    1. lo 默认 DOWN，路由表为空，内核没有可用于该地址的路由。
    2. 目标程序才知道如何优雅退出；init 自己退出会让整个命名空间立刻被杀，丢掉目标的清理机会。
    3. 镜像里是否带 init（tini）、命令是否 exec 形式、运行时是否启用 init 或 shareProcessNamespace，以及应用是否自己 fork 后不 wait。
    4. 域名放行易被 IP 直连或 DNS 欺骗绕过，需代理自己解析并校验；IP 放行会被 CDN/共享 IP 误放，也会随地址变化失效。两者都需要在代理侧强制，而不是依赖沙箱内自觉。

> ⚠️
>
> **需核对**：netns 的 lo、unix 套接字代理、PID 1 部分已在 Linux 6.18 / Go 1.24.7 / root 下实跑。**veth + 网桥 + nftables 的真实出口网络没有实跑**，只有概念说明。PID 1 忽略信号的结论针对"来自命名空间内部的信号"，来自父命名空间的 SIGKILL/SIGSTOP 仍然有效。示例代理不转发流量。课程基线 Go 1.27.1 未验证。minibox 不是生产隔离方案。

---

上一篇：[S.2c 能力裁剪、no_new_privs 与 seccomp BPF 拒绝清单](S.2c-%E8%83%BD%E5%8A%9B%E8%A3%81%E5%89%AA%E3%80%81no_new_privs-%E4%B8%8E-seccomp-BPF-%E6%8B%92%E7%BB%9D%E6%B8%85%E5%8D%95.md)　｜　下一篇：[S.2e 资源与回收：rlimit、cgroup、超时与输出上限](S.2e-%E8%B5%84%E6%BA%90%E4%B8%8E%E5%9B%9E%E6%94%B6%EF%BC%9Arlimit%E3%80%81cgroup%E3%80%81%E8%B6%85%E6%97%B6%E4%B8%8E%E8%BE%93%E5%87%BA%E4%B8%8A%E9%99%90.md)
