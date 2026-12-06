# S.2a 隔离：namespace、PID 1 与用户命名空间

> 必修 ｜ 建议 90 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

## 🎯 今天学什么

- **核心概念**：**Namespace（命名空间）** 的本质是「为进程提供一份被改造过的系统全局资源全局视图」。
- **内核机制**：在 Go 语言中利用 `SysProcAttr.Cloneflags` 一次性创建并注入挂载（Mount）、进程（PID）、主机名（UTS）、进程间通信（IPC）等命名空间。
- **三大核心现象验证**：
    1. 子进程在沙箱内被内核赋予 **PID 1**，其父进程 PID 显示为 0；
    2. 为什么只建 PID 命名空间却不重挂 `/proc` 会产生**「隔离幻觉」**（沙箱里依然能看到全宿主机的进程）；
    3. **用户命名空间（User Namespace）** 的魔力：普通用户（nobody）如何在沙箱内成为「root」，以及为什么这个 root 依然无法越权读取宿主机敏感文件。

---

## 0. 为什么要有这一课（深度背景与架构定位）

在现代云原生基建中，Docker 容器、Kubernetes Pod、无服务器运行沙箱（Serverless Sandbox）的底层基石，都是 Linux 内核的这几个 Namespace。

你是否遇到过这些让人困惑的工程问题：

- *为什么进入容器执行 `ps -ef`，看到的进程号从 1 开始，而在宿主机上查看该进程时 PID 却是 38291？*
- *为什么执行 `docker stop` 时，某些容器总是要卡满整整 10 秒才会被强制杀死？*
- *为什么在 Kubernetes 容器里即使拥有了所谓的「root 权限」，仍然无法读取宿主机的 `/etc/shadow`？*

所有的答案，都深植于本课所实现的命名空间机制中。

> [!IMPORTANT]
**沙箱隔离的三大正交维度（切勿混淆）**：
> 
> 1. **Namespace（视界隔离，本课内容）**：决定进程**「能看见什么」**（如 PID 列表、挂载点、主机名）。它**不限制**资源的消耗。
> 2. **Cgroup（资源限制，S.2e 阶段）**：决定进程**「能消耗多少」**（如 CPU 配额、内存上限、磁盘 I/O）。
> 3. **Seccomp / Capabilities（权限防护，S.2c 阶段）**：决定进程**「能做什么系统调用」**（如禁止提权、禁止格式化磁盘）。

---

## 1. 核心理论：Namespace 的本质与 Cloneflags

### 1.1 什么是 Namespace？

在 Linux 内核未开启隔离时，操作系统的全局资源（全局进程树、全局文件系统挂载点、主机名、网络设备）对所有进程都是单一、平铺可见的。

**Namespace 是内核给进程戴上的一副「虚拟透镜」**。戴上这副透镜后，进程看到的系统资源被限制在该透镜所投影的局部集合中。Linux 目前支持 8 种命名空间：

| 命名空间 | 内核系统调用 Flag | 隔离的系统全局资源 | 本课应用场景 |
| --- | --- | --- | --- |
| **PID** | `CLONE_NEWPID` | 独立进程树编号，子进程成为 PID 1 | 防止沙箱感知宿主进程，杀 PID 1 可级联清理全树 |
| **Mount** | `CLONE_NEWNS` | 独立文件系统挂载点层次结构 | 为下一课重挂 `/proc` 与 `pivot_root` 换根做铺垫 |
| **UTS** | `CLONE_NEWUTS` | 主机名（Hostname）与域名 | 允许沙箱拥有独立主机名（如 `box`），不污染宿主 |
| **IPC** | `CLONE_NEWIPC` | System V 消息队列、共享内存、信号量 | 防止沙箱通过共享内存偷窥宿主机进程数据 |
| **Network** | `CLONE_NEWNET` | 网络设备、IP、端口、路由表 | 后续用于构建纯隔离的本地回环网络 |
| **User** | `CLONE_NEWUSER` | 用户 UID 与组 GID 映射映射表 | 实现免 Root 启动容器（Rootless）的核心机制 |
| **Cgroup** | `CLONE_NEWCGROUP` | Cgroup 虚拟文件视图 | 屏蔽宿主机全局 cgroup 挂载树 |
| **Time** | `CLONE_NEWTIME` | 单调时钟与系统引导时间 | 隔离沙箱内的系统时间偏移 |

### 1.2 在 Go 中如何创建？

Linux 提供了两种创建命名空间的方式：

1. `clone()`：创建新进程的同时，使其进入全新的命名空间；
2. `unshare()`：让已有进程脱离当前命名空间，进入新空间。

在 Go 的 `os/exec` 体系下，我们通过配置 `SysProcAttr.Cloneflags`，在 `clone` 系统调用派生新进程的瞬间应用这些 Flag：

```go
cmd := exec.Command("/proc/self/exe") // 配合 S.1d 搭建的 re-exec 架构
cmd.Args = []string{"minibox-init"}

// 一次性组合多个 Namespace 标志位
flags := uintptr(syscall.CLONE_NEWNS | syscall.CLONE_NEWPID | syscall.CLONE_NEWUTS | syscall.CLONE_NEWIPC)
if cfg.NetNone {
	flags |= syscall.CLONE_NEWNET
}

cmd.SysProcAttr = &syscall.SysProcAttr{
	Cloneflags: flags,
	Pdeathsig:  syscall.SIGKILL, // 父线程死亡时自动击杀子进程，防止孤儿残留
}
```

---

## 2. 深入核心命名空间：机制、陷阱与内核原理

### 2.1 PID Namespace：PID 1 的特权与孤儿收养机制

当父进程通过 `CLONE_NEWPID` 启动子进程时，内核会为该子进程分配一个**全新的进程命名空间**。

#### 特性 1：子进程成为 PID 1，父进程 PPID 显示为 0

在新的命名空间内部，第一个创建的进程其 PID 必定为 **1**。
而调用 `getppid()` 时，返回的父进程 PID 是 **0**。因为真实的父进程驻留在命名空间外部（属于宿主机顶层空间），在沙箱这个「小世界」里，根本不存在对应宿主父进程的有效编号，因此内核直接返回 0。

#### 特性 2：PID 1 拥有命名空间绝对生杀权（彻底解决 S.1b 进程逃逸问题）

在 S.1b 课程中，恶意进程可以通过调用 `setsid()` 逃脱既有的进程组（Process Group），使父进程的 `syscall.Kill(-pgid)` 无法命中它。
**但在 PID Namespace 面前，任何逃逸手段统统失效！**

- Linux 内核严格规定：**一个 PID 命名空间内的 1 号进程如果被杀死（退出），内核会强制向该命名空间内的所有其他进程投递 `SIGKILL`，将其彻底连根拔起并销毁整个空间。**
- 这意味着：治理沙箱残留孤儿进程的最可靠手段，就是直接终止该沙箱的 PID 1。

#### 特性 3：PID 1 独特的信号丢弃机制（为什么 `docker stop` 会卡 10 秒？）

在普通进程中，若收到未捕获的 `SIGTERM`，操作系统的默认行为是直接终止该进程。
**但 PID 1 是特例**：内核为了保护操作系统根基，规定：**如果 PID 1 没有为某个信号显式注册 Handler（信号处理函数），内核会自动丢弃该信号！**

- 典型案例：C 语言编写的 `/bin/sleep` 内部没有编写任何 `SIGTERM` 的监听函数。当它在沙箱里作为 PID 1 运行时，外部发来的 `SIGTERM` 会被内核无情丢弃；
- 容器引擎（Docker、minibox）只能无可奈何地等待设定的 Grace 宽限期（通常为 10 秒，minibox 测试中为 1 秒）耗尽，最后祭出不可被屏蔽的 `SIGKILL` 强行击杀。

---

### 2.2 致命陷阱：为什么命名空间隔离了，`/proc` 里还能看到宿主进程？

这是几乎所有容器初学者都会踩中并感到极度困惑的巨坑：

```
沙箱里 getpid() == 1，但 /proc 里仍然能数出 69 个进程（全都是宿主的！）
```

**为什么会这样？**

1. `getpid()` 是一个直接向内核任务结构体查询的系统调用，内核返回当前线程在当前 PID 命名空间内的局部投影值（`1`）。
2. 但 `ps`、`top` 以及绝大多数进程监控工具，根本不是通过调用 `getpid()` 来感知系统的，**它们是通过读取 `/proc` 文件系统中的数字目录（如 `/proc/1`、`/proc/22`）来列出进程的**。
3. **`/proc` 是一个被挂载的文件系统实体！** 它的内容是在挂载（`mount -t proc`）发生的那一瞬间，根据**当时发起挂载操作的那个进程所在的 PID 命名空间**来绑定的。

**结论**：如果我们只是用 `CLONE_NEWPID` 创建了新进程，但没有进入新的 Mount Namespace 重新执行挂载，子进程继承的仍然是宿主机初始化时挂载的那份 `/proc`。这导致了荒诞的现象：**进程号虽然变了，但看文件系统却依然把宿主机上的进程看得一清二楚。**（彻底修复该问题依赖下一课 S.2b 的换根与重新挂载）。

---

### 2.3 UTS 与 IPC Namespace：隔离主机名与跨进程内存

- **UTS（UNIX Timesharing System）**：
在拥有 `CLONE_NEWUTS` 的沙箱中，子进程执行 `syscall.Sethostname([]byte("box"))` 只会修改本容器视图内的 Hostname，宿主机的真实主机名岿然不动。
- **IPC（Inter-Process Communication）**：
Linux 的传统 System V IPC 和 POSIX 消息队列允许通过全局 Key 共享内存段（Shared Memory）。如果沙箱没有开启 `CLONE_NEWIPC`，恶意程序便可能通过碰撞 IPC Key，直接读取宿主机或相邻沙箱留在内存中的敏感数据。

---

### 2.4 User Namespace：普通用户如何在沙箱内成为「root」？

`CLONE_NEWUSER` 是实现 **Rootless 容器（无特权容器）** 的关键核心。它允许完全没有 root 权限的普通用户（例如宿主上的 `nobody`，uid 65534）也能自由创建命名空间。

#### 原理：UID/GID 映射表（`uid_map`）

在用户命名空间创建后，内核允许写入映射规则，例如：

```
# 内部起始ID  宿主起始ID  映射长度
0            65534       1
```

这段规则告诉内核：将宿主机的 uid 65534，映射为该命名空间内部的 uid 0。

```
宿主机世界 (Host)                  用户命名空间世界 (Container)
──────────────────                ──────────────────────────
UID 65534 (nobody)  ────────────►  UID 0 (看似威风凛凛的 "root")
                                               │
                                               ├─► 执行 id：显示 uid=0(root)
                                               ├─► 挂载 tmpfs：成功（在专属 Mount ns 内允许）
                                               └─► 读取 /etc/shadow：
                                                   内核 VFS 回溯到真实凭证 UID 65534
                                                   拒绝访问！Permission denied
```

**安全边界**：

- 在这个命名空间内部，进程自查发现自己是 `uid=0`，并拥有该命名空间赋予的全部 Capability 能力（例如能在自己的 Mount 命名空间里挂载 `tmpfs`）；
- 但一旦它试图访问宿主机底层实体资源（如物理磁盘文件、全局网络栈），Linux 内核的 VFS 层会直接穿透还原其背后的真实宿主凭证（65534），权限依然被死死卡住。

---

## 3. 代码先行：实测输出与现象印证

实测环境（Go 1.24.7，Linux 6.18，root 运行测试）：

```
=== RUN   TestPIDNamespace
    ns_test.go:22: 沙箱里: pid=1 ppid=0 uid=0 gid=0 host=box cwd=/home/you/minibox/box procs=71
    ns_test.go:27: 沙箱里 getpid()==1，但 /proc 里仍然能数出 71 个进程（宿主的）
--- PASS: TestPIDNamespace (0.01s)
=== RUN   TestHostnameNamespace
    ns_test.go:40: 沙箱里 host=box；宿主 "vm" → "vm"，没有变化
--- PASS: TestHostnameNamespace (0.01s)
=== RUN   TestPID1IgnoresSignalsWithoutHandler
    ns_test.go:52: PID 1 的 sleep 忽略了 SIGTERM：wall=1.2s ≈ 200ms 超时 + 1s 宽限（docker stop 要等 10 秒就是这个原因）
--- PASS: TestPID1IgnoresSignalsWithoutHandler (1.20s)
=== RUN   TestPIDNamespaceCleansEscapedProcesses
    ns_test.go:85: 没有命名空间：杀掉进程组后，仍有 3 个逃逸的 payload 在跑 [10188 10189 10193]
    ns_test.go:100: 有命名空间：超时后宿主上残留的 pb380490461804 进程 = 0
--- PASS: TestPIDNamespaceCleansEscapedProcesses (0.92s)
=== RUN   TestUserNamespace
    ns_test.go:117: 非特权用户创建用户命名空间:
        host-uid=65534
        ns-uid=0
                 0      65534          1
        mount=ok
--- PASS: TestUserNamespace (0.03s)
PASS
```

**关键现象解读**：

1. `TestPIDNamespace`：`procs=71` 直接揭露了「仅开启 PID ns 但未重挂 procfs 时，旧挂载依然向沙箱泄露宿主全量进程」的错觉实况；
2. `TestPID1IgnoresSignalsWithoutHandler`：耗时稳定在 1.2 秒（200ms 超时 + 1s 优雅宽限期），证实内核确实把发给 PID 1 的 `SIGTERM` 丢弃了，直到宽限期过后 `SIGKILL` 发出才被消灭；
3. `TestPIDNamespaceCleansEscapedProcesses`：对照组中靠 `setsid` 逃出进程组的 3 个孤儿孙进程泄漏，而在有 PID 命名空间的实验组中，PID 1 死亡后全组被内核物理级清除干净（残留 = 0）。

---

## 4. 常见陷阱与避坑清单

| 陷阱场景 | 严重后果 | 防御措施 |
| --- | --- | --- |
| 只建 PID namespace，不重挂 `/proc` | 以为已经完成进程隔离，但 `ps` 和 `/proc` 读取的还是宿主机全局进程列表 | 必须配合 Mount namespace，并在进入新根后重新挂载专属 procfs |
| 以为 Namespace 能防止内存超用 | 沙箱肆无忌惮地消耗宿主机物理内存，导致宿主机触发全局 OOM 崩溃 | 清楚区分职责：Namespace 只管视界，资源管控必须靠 Cgroup |
| 把「命名空间内的 root」当成真正的 root | 产生不切实际的安全误判；或误以为 rootless 容器具备修改宿主系统配置的能力 | 牢记 Userns 内的 root 权能受限于它所拥有的命名空间，对宿主实体资源毫无特权 |
| 忽略 `CLONE_NEWIPC` 标志 | 沙箱内恶意代码可监听或篡改宿主进程遗留在共享内存中的数据 | 创建容器时，必须始终将 `CLONE_NEWIPC` 纳入标配选项 |
| `Pdeathsig: syscall.SIGKILL` 与多线程 Go 的冲突 | `Pdeathsig` 绑定的是**调用线程**而非进程；若创建进程的 OS 线程提前退出，子进程可能会被意外误杀 | 必须确保父进程创建逻辑在稳定主线程上运行（或如 S.1d 中调用 `runtime.LockOSThread()`） |

---

## 5. 思考题深度解析

1. **（原理）新 PID namespace 里的第一个进程为什么 ppid 是 0？**
    - 它的直接父进程位于该命名空间之外（属于宿主机顶层空间）。在当前的 PID 命名空间视角中，不存在宿主机进程的映射 ID，为了防止外部真实 PID 泄露，内核标准化将其父进程 PID 呈现为 0。
2. **（变形）如果沙箱里的进程用 `setsid` 逃出了进程组，PID namespace 能不能让它「逃不掉」？为什么？**
    - **能，绝对逃不掉。** `setsid` 改变的仅仅是会话（Session）与进程组（Process Group）的拓扑关系，但它依然被死死拘禁在同一个 PID 命名空间中。当该命名空间的 PID 1 进程死亡时，内核会无差别销毁该空间下的全部进程，与进程组无关。
3. **（场景）用户命名空间内的「root」可以挂载 tmpfs，这是漏洞吗？它能影响宿主吗？**
    - **不是漏洞，完全不会影响宿主。** 该进程被赋予的挂载特权（`CAP_SYS_ADMIN`）被严格限定在它所属的那个非特权 User Namespace 和专属 Mount Namespace 之内。它挂载的 `tmpfs` 只有该命名空间内部可见，宿主机全局文件系统毫发无损。
4. **（设计）你的 runner 本身就是 root，是否还有必要使用 User Namespace？各有什么优缺点？**
    - **不使用 userns（特权模式）**：
        - *优点*：架构极其精炼，不存在复杂的 UID 映射与文件所属权冲突，内核执行路径经过极度深度的验证，攻击面较小；
        - *缺点*：如果沙箱出现容器逃逸漏洞，逃逸出来的就是宿主机的真实 root，破坏力毁灭级。
    - **使用 userns（无特权 / Rootless 模式）**：
        - *优点*：纵深防御极强，即使容器完全逃逸，在宿主机上也只是普通 nobody 用户；
        - *缺点*：内核暴露了更多的用户态可触达代码（Userns 历史上出现过多次内核提权 CVE），且文件系统所有权映射极具挑战。

---

## 6. 跟敲：把 minibox 一课一课敲出来

接着上一课的 minibox 项目往下敲（规则同 S.1a：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `05-s2a`。

> [!IMPORTANT]
**前提：从这一课起，测试要在 Linux 上以 root 身份运行**（创建 PID/UTS/挂载命名空间需要 `CAP_SYS_ADMIN`）。可以用 `sudo -i` 进 root shell，或者在 `docker run --privileged` 的容器里做。
> 

**第 1 步：给 `Config` 加两个字段。** 沙箱里的主机名；以及「故障开关」——教学用的小机关：故意关掉某一道防护，亲眼看看它到底挡住了什么。以后每一课都会往里加新的开关名。

**修改 `box/config.go`**：在下面这行之后插入新代码

锚点行：

```go
Grace time.Duration `json:"-"`
```

插入的代码：

```go
// 沙箱里的主机名；空表示不设置。
Hostname string
// 教学用故障开关：故意关掉某一道防护，用来对照它的作用。每一课会加新的开关名。
// 已有：no-pidns（不创建 PID 命名空间）。
Faults []string
```

先写一个很小的辅助方法：

**新建 `box/fault.go`**

```go
package box

// fault 报告是否打开了名为 name 的教学故障开关。
func (c Config) fault(name string) bool {
	for _, f := range c.Faults {
		if f == name {
			return true
		}
	}
	return false
}
```

**第 2 步：创建命名空间。** 只需要在 `Run` 里给 `SysProcAttr` 加 `Cloneflags`。`Pdeathsig` 让子进程在「创建它的那个线程」死亡时收到 SIGKILL——注意是**线程**不是进程，教学够用，生产环境要小心（见常见坑）。

**修改 `box/run.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true}
```

新：

```go
// 新的挂载 / PID / 主机名 / IPC 命名空间。子进程在新 PID 命名空间里是 1 号进程。
flags := uintptr(syscall.CLONE_NEWNS | syscall.CLONE_NEWUTS | syscall.CLONE_NEWIPC)
if !cfg.fault("no-pidns") {
	flags |= syscall.CLONE_NEWPID
}
cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true, Cloneflags: flags, Pdeathsig: syscall.SIGKILL}
```

**第 3 步：init 阶段设置主机名。** 主机名属于 UTS 命名空间，改它不会影响宿主。

**修改 `box/init.go`**：在下面这行之前插入新代码

锚点行：

```go
// （后面的课会在这里依次插入各种隔离步骤）
```

插入的代码：

```go
if c.Hostname != "" {
	if err := syscall.Sethostname([]byte(c.Hostname)); err != nil {
		return stage("sethostname", err)
	}
}
```

**第 4 步：沙箱里要跑的「测试程序」payload。** 它是一个静态编译的小程序，每个子命令做一件「沙箱里的人会做的事」。后面每一课都会往它里面加子命令。

**新建 `payload/main.go`**

```go
// payload 是放进沙箱里运行的静态测试程序：每个子命令做一件"沙箱里的人会做的事"。
package main

import (
	"fmt"
	"os"
	"os/exec"
	"strconv"
	"syscall"
	"time"
)

// countProcs 数一数 /proc 里有多少个数字目录，也就是"我能看到多少个进程"。
func countProcs() int {
	ents, _ := os.ReadDir("/proc")
	n := 0
	for _, e := range ents {
		if _, err := strconv.Atoi(e.Name()); err == nil {
			n++
		}
	}
	return n
}

func main() {
	args := os.Args[1:]
	if len(args) == 0 {
		args = []string{"info"}
	}
	arg := func(i int, def string) string {
		if len(args) > i {
			return args[i]
		}
		return def
	}
	switch args[0] {
	case "info":
		h, _ := os.Hostname()
		cwd, _ := os.Getwd()
		fmt.Printf("pid=%d ppid=%d uid=%d gid=%d host=%s cwd=%s procs=%d\n",
			os.Getpid(), os.Getppid(), os.Getuid(), os.Getgid(), h, cwd, countProcs())
	case "sleep":
		s, _ := strconv.ParseFloat(arg(1, "1"), 64)
		time.Sleep(time.Duration(s * float64(time.Second)))
	case "exit":
		n, _ := strconv.Atoi(arg(1, "3"))
		os.Exit(n)
	case "escape": // 起 n 个脱离进程组（setsid）的孙进程，自己也一直睡下去
		n, _ := strconv.Atoi(arg(1, "3"))
		for i := 0; i < n; i++ {
			c := exec.Command(os.Args[0], "sleep", "30")
			c.SysProcAttr = &syscall.SysProcAttr{Setsid: true}
			_ = c.Start()
		}
		time.Sleep(30 * time.Second)
	default:
		fmt.Println("unknown", args)
		os.Exit(64)
	}
}
```

**第 5 步：测试的「地基」。** `TestMain` 先 `MaybeInit()`，再把 payload 编译进一个临时目录（它从下一课起就是沙箱的根 `/`）。`P` 用来运行 payload 的某个子命令，`kv` 把 `a=1 b=2` 解析成 map。

**整体替换为 `box/main_test.go`**

```go
package box_test

import (
	"fmt"
	"os"
	"os/exec"
	"path/filepath"
	"testing"

	"example.com/minibox/box"
)

var (
	rootfs  string // 临时目录；从 S.2b 起它会成为沙箱里的 "/"
	payload string // payload 在宿主上的路径
)

func TestMain(m *testing.M) {
	box.MaybeInit() // 必须是第一件事：init 阶段是通过 re-exec 本测试二进制进入的
	dir, err := os.MkdirTemp("", "mbroot")
	if err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
	_ = os.Chmod(dir, 0o755) // pivot_root 之后它就是 "/"，必须允许非 root 用户进入
	_ = os.MkdirAll(filepath.Join(dir, "bin"), 0o755)
	build := exec.Command("go", "build", "-o", filepath.Join(dir, "bin", "payload"), "example.com/minibox/payload")
	build.Env = append(os.Environ(), "CGO_ENABLED=0") // 静态链接：沙箱里没有 libc
	if out, err := build.CombinedOutput(); err != nil {
		fmt.Fprintf(os.Stderr, "build payload: %v\n%s", err, out)
		os.Exit(1)
	}
	rootfs, payload = dir, filepath.Join(dir, "bin", "payload")
	code := m.Run()
	_ = os.RemoveAll(dir)
	os.Exit(code)
}
```

**新建 `box/support_test.go`**

```go
package box_test

import (
	"strings"
	"testing"
	"time"

	"example.com/minibox/box"
)

// base 是后面所有测试共用的基础配置。每一课会往这里加更严格的选项。
func base() box.Config {
	return box.Config{
		Env:      []string{"PATH=/bin:/usr/bin"},
		Timeout:  10 * time.Second,
		Hostname: "box",
	}
}

// P 在沙箱里运行 payload 的一个子命令。
func P(t *testing.T, cfg box.Config, args ...string) box.Result {
	t.Helper()
	cfg.Argv = append([]string{payload}, args...)
	return run(t, cfg)
}

// kv 把 "a=1 b=2" 解析成 map。
func kv(s string) map[string]string {
	m := map[string]string{}
	for _, f := range strings.Fields(s) {
		if k, v, ok := strings.Cut(f, "="); ok {
			m[k] = v
		}
	}
	return m
}

func txt(r box.Result) string {
	s := strings.TrimSpace(string(r.Stdout) + string(r.Stderr))
	return strings.ReplaceAll(s, "\n", " ⏎ ")
}
```

**第 6 步：修一下前面的测试。** 进入 PID 命名空间后，沙箱里 `echo $!` 打印的是**命名空间内部**的 pid，宿主看不懂；1 号进程也不会被来自内部的 `kill -9` 杀死。S.1 的测试关心的是「进程控制」本身，所以让它们的 `sh()` 显式打开 `no-pidns` 故障开关，行为和之前完全一样：

**修改 `box/run_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
return box.Config{
	Argv: []string{"/bin/sh", "-c", script},
	Env:  []string{"PATH=/usr/bin:/bin"},
}
```

新：

```go
return box.Config{
	Argv: []string{"/bin/sh", "-c", script},
	Env:  []string{"PATH=/usr/bin:/bin"},
	// S.1 的测试关心的是进程控制本身，所以不进 PID 命名空间。
	Faults: []string{"no-pidns"},
}
```

**第 7 步：新的测试。** 五个测试对应五个现象：沙箱里 `getpid()` 是 1；主机名改了但宿主没变；1 号进程会无视没有 handler 的 SIGTERM；1 号进程一死整个命名空间被清理（即使进程逃出了进程组）；普通用户也能创建用户命名空间。

**新建 `box/ns_test.go`**

```go
package box_test

import (
	"fmt"
	"os"
	"os/exec"
	"path/filepath"
	"strings"
	"syscall"
	"testing"
	"time"

	"example.com/minibox/box"
)

func TestPIDNamespace(t *testing.T) {
	r := P(t, base(), "info")
	m := kv(string(r.Stdout))
	if m["pid"] != "1" || m["ppid"] != "0" {
		t.Fatalf("沙箱里 pid=%s ppid=%s，期望 1 和 0: %s", m["pid"], m["ppid"], txt(r))
	}
	t.Logf("沙箱里: %s", txt(r))
	// 注意 procs：/proc 还是宿主挂载的那一份，所以数出来的是宿主的进程数。下一课（pivot_root + 新 /proc）才会修好。
	if m["procs"] == "1" {
		t.Fatalf("procs=1？/proc 不应该已经是新的")
	}
	t.Logf("沙箱里 getpid()==1，但 /proc 里仍然能数出 %s 个进程（宿主的）", m["procs"])
}

func TestHostnameNamespace(t *testing.T) {
	before, _ := os.Hostname()
	r := P(t, base(), "info")
	after, _ := os.Hostname()
	if kv(string(r.Stdout))["host"] != "box" {
		t.Fatalf("沙箱里的主机名: %s", txt(r))
	}
	if before != after {
		t.Fatalf("宿主主机名被改了: %q → %q", before, after)
	}
	t.Logf("沙箱里 host=box；宿主 %q → %q，没有变化", before, after)
}

func TestPID1IgnoresSignalsWithoutHandler(t *testing.T) {
	// /bin/sleep 是 C 程序，没有 SIGTERM 处理函数。它作为 1 号进程时，来自命名空间外的 TERM 被内核直接丢弃。
	c := base()
	c.Argv = []string{"/bin/sleep", "30"}
	c.Timeout, c.Grace = 200*time.Millisecond, time.Second
	r := run(t, c)
	if r.Reason != box.ReasonTimeout || r.Wall < 1000*time.Millisecond {
		t.Fatalf("reason=%s wall=%v，期望 TERM 被忽略、等满宽限期才被 KILL", r.Reason, r.Wall)
	}
	t.Logf("PID 1 的 sleep 忽略了 SIGTERM：wall=%v ≈ 200ms 超时 + 1s 宽限（docker stop 要等 10 秒就是这个原因）", r.Wall.Round(10*time.Millisecond))
}

// uniqueCopy 把 payload 复制成一个名字全局唯一的文件。进程名（comm）来自可执行文件名，
// 所以用它就能精确地数"属于这个测试的进程"，不会被同时在跑的其他测试甚至其他包的测试干扰。
func uniqueCopy(t *testing.T) (path, comm string) {
	t.Helper()
	b, err := os.ReadFile(payload)
	if err != nil {
		t.Fatal(err)
	}
	comm = fmt.Sprintf("pb%d", time.Now().UnixNano()%1e12) // 进程名最长 15 个字符
	path = filepath.Join(t.TempDir(), comm)
	if err := os.WriteFile(path, b, 0o755); err != nil {
		t.Fatal(err)
	}
	return path, comm
}

func TestPIDNamespaceCleansEscapedProcesses(t *testing.T) {
	path, comm := uniqueCopy(t)
	// 对照组：不用命名空间。孙进程用 setsid 逃出进程组，杀进程组杀不到它们。
	cmd := exec.Command(path, "escape", "3")
	cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true}
	_ = cmd.Start()
	time.Sleep(200 * time.Millisecond)
	_ = syscall.Kill(-cmd.Process.Pid, syscall.SIGKILL)
	_ = cmd.Wait()
	time.Sleep(100 * time.Millisecond)
	leaked := box.FindByComm(comm)
	if len(leaked) != 3 {
		t.Fatalf("对照组应该泄漏 3 个，实际 %v", leaked)
	}
	t.Logf("没有命名空间：杀掉进程组后，仍有 %d 个逃逸的 payload 在跑 %v", len(leaked), leaked)
	for _, pid := range leaked {
		_ = syscall.Kill(pid, syscall.SIGKILL)
	}
	time.Sleep(100 * time.Millisecond)

	// 实验组：同样的程序放进沙箱。1 号进程被杀，内核销毁整个 PID 命名空间，所有进程一起死。
	c := base()
	c.Timeout = 400 * time.Millisecond
	c.Argv = []string{path, "escape", "3"}
	r := run(t, c)
	time.Sleep(100 * time.Millisecond)
	if r.Reason != box.ReasonTimeout || len(box.FindByComm(comm)) != 0 {
		t.Fatalf("reason=%s 残留=%v", r.Reason, box.FindByComm(comm))
	}
	t.Logf("有命名空间：超时后宿主上残留的 %s 进程 = %d", comm, len(box.FindByComm(comm)))
}

func TestUserNamespace(t *testing.T) {
	// 普通用户（nobody）也能创建用户命名空间，并在里面成为"root"、挂载 tmpfs；
	// 这个"root"在宿主上依然是 65534，什么都碰不了。用 util-linux 的 unshare 演示即可。
	if _, err := exec.LookPath("unshare"); err != nil {
		t.Skip("没有 unshare")
	}
	script := `echo "host-uid=$(id -u)"; unshare -U -r -m sh -c 'echo "ns-uid=$(id -u)"; cat /proc/self/uid_map; mkdir -p /tmp/uns-$$ && mount -t tmpfs t /tmp/uns-$$ && echo mount=ok'`
	cmd := exec.Command("/bin/sh", "-c", script)
	cmd.SysProcAttr = &syscall.SysProcAttr{Credential: &syscall.Credential{Uid: 65534, Gid: 65534}}
	out, err := cmd.CombinedOutput()
	s := string(out)
	if err != nil || !strings.Contains(s, "host-uid=65534") || !strings.Contains(s, "ns-uid=0") || !strings.Contains(s, "mount=ok") {
		t.Skipf("此内核/配置不允许非特权用户命名空间: err=%v out=%s", err, s)
	}
	t.Logf("非特权用户创建用户命名空间:\n%s", s)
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
go test ./box -v -count=1 -run 'Namespace|PID1'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestPIDNamespace
    ns_test.go:22: 沙箱里: pid=1 ppid=0 uid=0 gid=0 host=box cwd=/home/you/minibox/box procs=71
    ns_test.go:27: 沙箱里 getpid()==1，但 /proc 里仍然能数出 71 个进程（宿主的）
--- PASS: TestPIDNamespace (0.01s)
=== RUN   TestHostnameNamespace
    ns_test.go:40: 沙箱里 host=box；宿主 "vm" → "vm"，没有变化
--- PASS: TestHostnameNamespace (0.01s)
=== RUN   TestPID1IgnoresSignalsWithoutHandler
    ns_test.go:52: PID 1 的 sleep 忽略了 SIGTERM：wall=1.2s ≈ 200ms 超时 + 1s 宽限（docker stop 要等 10 秒就是这个原因）
--- PASS: TestPID1IgnoresSignalsWithoutHandler (1.20s)
=== RUN   TestPIDNamespaceCleansEscapedProcesses
    ns_test.go:85: 没有命名空间：杀掉进程组后，仍有 3 个逃逸的 payload 在跑 [10188 10189 10193]
    ns_test.go:100: 有命名空间：超时后宿主上残留的 pb380490461804 进程 = 0
--- PASS: TestPIDNamespaceCleansEscapedProcesses (0.92s)
=== RUN   TestUserNamespace
    ns_test.go:117: 非特权用户创建用户命名空间:
        host-uid=65534
        ns-uid=0
                 0      65534          1
        mount=ok
--- PASS: TestUserNamespace (0.03s)
PASS
ok  	example.com/minibox/box	2.488s
```

运行：

```bash
go test ./box -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/minibox/box	4.810s
```

---

## 7. 巩固实验（选做，跟敲完成后再做；60–90 分钟）

1. **构造最小 Namespace 视界探针**：在 S.1d 的 re-exec 框架上，利用 `Cloneflags` 同时开启 MNT/PID/UTS/IPC 命名空间，运行 payload 的 `info` 命令打印 `pid`、`ppid`、`hostname` 与 `/proc` 目录中的进程统计。
2. **验证隔离幻觉边界**：精确断言沙箱内 `pid == 1`、`ppid == 0`，但 `/proc` 中的数字目录数严重大于 1（接近宿主机总进程数）。（思考：如何等到 S.2b 完成换根与重新挂载 `/proc` 后，让这个数字彻底变为 1？）
3. **验证主机名隔离纯洁性**：在沙箱内调用 `syscall.Sethostname([]byte("box"))`，退出后断言宿主机自身的主机名毫发无损。
4. **动手实践 Userns 的权限沙盒**：以宿主机 `nobody` 用户启动子进程创建用户命名空间，断言在空间内 `id` 命令显示为 `uid=0 gid=0`，在自己内部能够顺利挂载 `tmpfs`，但在尝试读取宿主机 `/etc/shadow` 时被内核抛出 `EACCES`（权限拒绝）。
5. **验证 PID 1 终结逃逸进程**：复现 S.1b 中通过 `setsid` 逃离进程组的后台孙进程，断言当把它们放入 PID 命名空间后，只要杀掉 1 号进程，逃逸的孙进程会瞬间被内核清理得一干二净。

---

## 8. 艾宾浩斯复习区

**次日**：说出 namespace 隔离的是什么、不隔离什么，以及为什么必须重挂 `/proc`。

**第 4 天**：画出 "宿主 root / 沙箱 PID 1 / userns 内 root" 三者的权限范围图。

- 答案要点（先自己做，再看答案）
    1. 它的父进程在命名空间之外，从命名空间内看不见，所以显示 0。
    2. 能。命名空间内所有进程都挂在这个 PID 1 之下，杀 PID 1 就是销毁整个命名空间；setsid 只改会话/进程组，不改 PID namespace。
    3. 不是漏洞：能力只对该 userns 所拥有的资源有效；挂载只发生在它自己的 mount namespace 里，宿主不受影响。
    4. 特权 runner 不依赖 userns 也能创建全部 namespace，攻击面更小；userns 的好处是 runner 可以不是 root（rootless），代价是内核暴露更多代码、需要处理 uid 映射和文件所有权。

> ⚠️
>
> **需核对**：实测在 Linux 6.18 / Go 1.24.7 / root；课程基线 Go 1.27.1 未验证。上面输出中"进程数 69/68"会随环境波动，看"接近宿主"这一点即可。`linux/arm64` 仅做过编译检查。minibox 是教学实现，不是生产隔离方案（生产请看 gVisor、Firecracker、Kata 等）。

---

上一篇：[S.1d re-exec 与 init 阶段：在 exec 目标程序之前完成准备](S.1d-re-exec-%E4%B8%8E-init-%E9%98%B6%E6%AE%B5%EF%BC%9A%E5%9C%A8-exec-%E7%9B%AE%E6%A0%87%E7%A8%8B%E5%BA%8F%E4%B9%8B%E5%89%8D%E5%AE%8C%E6%88%90%E5%87%86%E5%A4%87.md)　｜　下一篇：[S.2b 文件系统：pivot_root、只读根与 bind mount 的传播](S.2b-%E6%96%87%E4%BB%B6%E7%B3%BB%E7%BB%9F%EF%BC%9Apivot_root%E3%80%81%E5%8F%AA%E8%AF%BB%E6%A0%B9%E4%B8%8E-bind-mount-%E7%9A%84%E4%BC%A0%E6%92%AD.md)
