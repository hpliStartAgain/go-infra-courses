# S.2c 能力裁剪、no_new_privs 与 seccomp BPF 拒绝清单

> 进阶 ｜ 建议 90 分钟 ｜ 运行验证：部分实跑 ｜ 版本基线：Go 1.27.1

> ⌨️
>
> 本课现在是「逐课可敲」：往下翻到「跟敲」一节，按步骤照着敲就能把 minibox 的这一课实现出来；原来的「巩固实验」改为选做。

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 S · P1 进阶｜预计 90 分钟｜前置：S.2b｜S.2 capstone 的「基础版」不需要它，「加固版」需要

## 🎯 今天学什么

- **核心目标**：为沙箱装配最后三道互相独立的纵深防线，并彻底搞懂它们之间**绝对不能颠倒的生效顺序**（顺序一错，防线要么直接报错崩溃，要么静悄悄地失效）：
    1. **能力裁剪（Capabilities）**：把全能的 root 权限拆成 40 多个细粒度开关并彻底抽干；
    2. **`no_new_privs`（NNP）**：加上不可逆的单向防提权锁，禁止通过 `setuid` 二进制或文件能力重新提权；
    3. **seccomp-BPF**：在系统调用进入内核的咽喉处安装过滤器，拦截包括「普通用户也能调用」在内的所有危险系统调用。

## 0. 为什么要有这一课（深度背景与架构定位）

在 S.2a 和 S.2b 中，我们已经隔离了系统视图（Namespace）和根文件系统（`pivot_root`）。但沙箱的加固远未结束——如果此时沙箱里的进程仍然是 `uid=0`，或者里面躺着一个带有 `setuid` 位的程序，甚至仅仅是一个毫无特权的 `nobody`（`uid=65534`），依然有办法发起攻击：

- **场景 A（特权残留）**：如果容器以 root 身份跑在沙箱里，虽然看不见宿主机文件，但它依然拥有诸如加载内核模块、调用 `ptrace`、`mount` 等全套 root 能力；
- **场景 B（`setuid` 反弹）**：即便我们用 `setuid(65534)` 把进程降权成了 `nobody`，只要沙箱里存在带有 `setuid-root` 位的可执行文件，用户一执行它，权限立刻反弹回 `euid=0`；
- **场景 C（非特权危险系统调用）**：像 `ptrace(TRACEME)` 或 `clone(CLONE_NEWUSER)` 这类系统调用**根本不需要 root 权限**。尤其是后者，`nobody` 可以直接新建一个 User Namespace，瞬间在里面重新拿到全套 Capabilities 去探测内核其他接口。

在生产环境中，Docker 默认的 seccomp profile 与能力集、Kubernetes 里的 `securityContext.capabilities.drop: ["ALL"]` 与 `allowPrivilegeEscalation: false`，配置的正是本课要亲手实现的这三道防线。

---

## 1. 能力裁剪（Capabilities）：root 不是铁板一块

### 1.1 为什么会有 Capabilities？

早期 Unix 只有「绝对全能的 root（UID 0）」和「普通用户」之分。为了遵循最小权限原则，Linux 把 root 的超级权限拆解成了 40 多个独立的细粒度能力（例如 `CAP_NET_BIND_SERVICE` 允许绑定 1024 以下端口、`CAP_SYS_ADMIN` 允许挂载文件系统、`CAP_SETPCAP` 允许修改进程能力边界）。

### 1.2 能力的五个集合与权限流转

Linux 为每个进程维护了 5 个能力集合，理解它们的分工是掌握能力裁剪的关键：

| 集合名称 | 作用与含义 | 在沙箱加固中的处理 |
| --- | --- | --- |
| **Bounding (`CapBnd`)** | **能力上限（天花板）**。进程及其所有子孙进程未来无论 `execve` 什么程序，都绝对无法超越这个上限。一旦从 Bounding 丢掉某项能力，就**永远拿不回来**。 | 必须用 `prctl(PR_CAPBSET_DROP)` 逐一清空。 |
| **Permitted (`CapPrm`)** | 进程被允许使用的能力潜能池。 | 清零。 |
| **Effective (`CapEff`)** | 内核执行权限校验时真正检查的集合（当前已激活的能力）。 | 清零。 |
| **Inheritable (`CapInh`)** | 跨 `execve` 时可继承给子程序的能力集合。 | 清零。 |
| **Ambient (`CapAmb`)** | 方便非特权程序跨 `execve` 保留能力的快捷集合。 | 用 `prctl(PR_CAP_AMBIENT_CLEAR_ALL)` 清零。 |

### 1.3 致命的顺序坑：为什么必须先丢 Bounding，再 `setuid`，最后清能力集？

这三步的顺序有着严格的内核权限依赖：

1. **为什么 `dropBounding()` 必须在 `setuid` 之前？**
调用 `prctl(PR_CAPBSET_DROP)` 修改 Bounding 集合，要求当前进程的 `Effective` 集合里必须拥有 `CAP_SETPCAP`。如果你先调用 `setuid(65534)` 降权到非 0 用户，内核会自动把 `Effective` 和 `Permitted` 全部清零——你的 `CAP_SETPCAP` 没了，接下来再想丢 Bounding 就会直接报错 `EPERM`。
2. **为什么 `clearCaps()` 必须在 `setuid` 之后？**
    - 首先，降权（`setgroups` / `setgid` / `setuid`）本身就需要特权；
    - 其次，当你从 `0` 降权到 `65534` 时，内核只会自动清空 `Effective` 和 `Permitted`，**不会动 `Bounding` 和 `Inheritable`**，最后再补一次 `clearCaps()` 才能确保所有 5 个集合干干净净全为 0。

所以铁律顺序是：**丢 Bounding → `setgroups` / `setgid` / `setuid` 降权 → 清空能力集（`clearCaps`）**。

---

## 2. `no_new_privs`（NNP）：单向防提权锁

即使你把 5 个能力集合全清零、并且降权成了 `uid=65534`，只要沙箱里存在一个带有 `setuid-root` 位的文件（比如 `su`、`sudo` 或本课测试里的 `/bin/suidp`），`nobody` 运行它时，`euid` 依然会变回 `0`（虽然没有 Capabilities，但已经能直接读写 root 属主的文件）。

调用 `prctl(PR_SET_NO_NEW_PRIVS, 1)` 相当于给当前进程树锁上一把**不可逆的单向棘轮**：

- 此后无论 `execve` 执行任何程序，内核一律忽略其 `setuid` / `setgid` 位和文件能力（File Capabilities），绝不允许任何权限反弹；
- 一旦开启，**不可撤销**，且强制被所有子孙进程继承；
- **前置强制要求**：Linux 内核规定，非特权用户（非 root）想要安装 seccomp 过滤器，**必须先开启 `no_new_privs`**（防止恶意普通用户先装一个故意让特定检查失败的 seccomp 过滤器，再去执行 `setuid-root` 程序诱导其进入不安全的错误处理路径）。

---

## 3. seccomp-BPF：内核入口处的系统调用防火墙

Capabilities 和 NNP 管住了「特权」，但管不住**不需要特权也能调的危险系统调用**（如 `ptrace(TRACEME)`、使用 `clone(CLONE_NEWUSER)` 重新开启用户命名空间拿到满格 Capabilities、或者存在 0-day 漏洞的冷门内核调用）。

seccomp-BPF 的工作机制是在系统调用进入内核处理函数之前，先执行一段挂载在当前线程上的经典 BPF（cBPF）字节码程序。内核把本次系统调用的上下文 `seccomp_data` 喂给 BPF 虚拟机：

- 偏移 `0`：`nr`（系统调用号）
- 偏移 `4`：`arch`（CPU 架构 ABI 标识）
- 偏移 `16`：`args[0]`（第 1 个系统调用参数）

BPF 虚拟机根据规则返回裁决动作：放行（`ALLOW`）、直接返回错误码（`ERRNO(EPERM)` / `ERRNO(ENOSYS)`）或直接杀掉整个进程（`KILL_PROCESS`）。

### 3.1 编写 seccomp-BPF 绝对不能漏掉的三个护栏

1. **必须先校验 `arch`（架构号）**：
在 x86_64 的 Linux 上，内核默认兼容 32 位系统调用 ABI（`int 0x80`），而 32 位下的系统调用号和 64 位完全不同（例如 64 位下 `write` 是 1，32 位下 1 却是 `exit`！）。如果不先校验 `arch == AUDIT_ARCH_X86_64`，攻击者只要发起一个 32 位系统调用就能轻松绕过按号匹配的拒绝清单。
2. **amd64 上必须拦截 x32 ABI（`0x40000000` 标志位）**：
x86_64 架构还支持一种 `x32 ABI`，它的系统调用号会在原生调用号上按位或一个 `0x40000000` 标志位。如果不单独检测并杀掉带该标志位的调用，拒绝清单的精确相等判断（`nr == SYS_MOUNT`）就会全部失效。
3. **拦了 `unshare` 别忘了拦带 `CLONE_NEW*` 的 `clone` 和 `clone3`**：
`unshare(CLONE_NEWUSER)` 和 `clone(CLONE_NEWUSER)` 都能创建新用户命名空间。本课用 BPF 读取 `clone` 的 `args[0]`（偏移 16），只要包含任何 `CLONE_NEW*` 位就返回 `EPERM`；而新一代 `clone3` 把参数放在用户态指针指向的结构体里（BPF 无法解引用用户指针），因此对 `clone3` 直接返回 `ENOSYS`，迫使 libc/Go 运行时安全退回到老的 `clone`。

```go
add(bpfLdAbsW, 0, 0, 4)            // A = seccomp_data.arch
add(bpfJeqK, 1, 0, arch)           // 架构对 → 跳过下一条
add(bpfRetK, 0, 0, retKillProcess) // 架构不对 → 杀掉
add(bpfLdAbsW, 0, 0, 0)            // A = seccomp_data.nr
if runtime.GOARCH == "amd64" {
	add(bpfJsetK, 0, 1, 0x40000000) // x32 ABI 的调用号带这一位
	add(bpfRetK, 0, 0, retKillProcess)
}
for _, nr := range denied {
	add(bpfJeqK, 0, 1, uint32(nr)) // 不等 → 跳过下一条
	add(bpfRetK, 0, 0, retErrnoEPERM)
}
add(bpfRetK, 0, 0, retAllow)
```

> [!IMPORTANT]
seccomp 过滤器是**线程级**的：必须配合 S.1d 在 `MaybeInit()` 中先调用 `runtime.LockOSThread()`，保证安装过滤器和最终的 `syscall.Exec` 发生在同一条 OS 线程上。
> 

---

## 4. 拒绝清单（Denylist）vs 允许清单（Allowlist）

本课实现的是**拒绝清单**（列出 `mount`、`umount2`、`pivot_root`、`chroot`、`ptrace`、`reboot`、`kexec_load`、`init/delete/finit_module`、`swapon/off`、`unshare`、`setns`、`bpf`、`perf_event_open`、`keyctl` 等高危调用返回 `EPERM`，其余放行）。

- **拒绝清单的局限**：它只能防「已经想到的危险」。Linux 内核每升级一个版本都会新增系统调用，在拒绝清单模式下，新调用默认是放行的。
- **生产环境的做法**：Docker 默认配置、gVisor 等生产级沙箱一律采用**允许清单（Allowlist）**——默认拒绝所有调用，仅放行白名单里明确安全的几十个基础调用。本课采用拒绝清单仅仅是因为它足够短小，便于在一节课内完整读懂原理与 BPF 字节码构造。

---

## 代码先行

实测（Go 1.24.7，Linux 6.18，以 root 运行 payload）：

```
组合                 | mount           | ptrace(TRACEME)        | CapEff           NoNewPrivs Seccomp
root，什么都不做         | 成功            | errno 0（允许）          | 000001fffeffffff 0          0
root，仅 seccomp        | EPERM           | EPERM                  | 000001fffeffffff 1          2
root，仅丢能力           | EPERM           | errno 0（允许）          | 0                0          0
root，丢能力 + seccomp    | EPERM           | EPERM                  | 0                1          2

uid=65534 执行 setuid-root 程序：
  NoNewPrivs=false → uid=65534 euid=0     CapEff=000001fffeffffff    ← 通过 setuid 位提权成功
  NoNewPrivs=true  → uid=65534 euid=65534 CapEff=0                   ← 被挡住
```

从这张矩阵表里能直接读出两个关键结论：

1. `mount` 在「仅 seccomp」和「仅丢能力」下都被挡住了，但底层原因完全不同——丢能力是因为「没有 `CAP_SYS_ADMIN` 权限」，而 seccomp 是因为「系统调用在入口处就被直接禁止了」；
2. `ptrace(TRACEME)` 不需要任何特权，**只有 seccomp 能挡住它**，因此能力裁剪永远无法替代 seccomp。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 先 `setuid` 再丢 bounding | `CAP_SETPCAP` 已被内核清掉，`capset` / `PR_CAPBSET_DROP` 返回 `EPERM`，启动失败 |
| 只清 effective 不丢 bounding | 沙箱里执行带文件能力的二进制或 setuid 程序时，可以重新找回能力 |
| seccomp 前没有开启 `no_new_privs` | 非 root 进程无法安装 seccomp 过滤器（内核返回 `EACCES`） |
| 只检查系统调用号，不检查架构与 x32 | 32 位兼容 ABI / x32 ABI 使用不同的调用号或带 `0x40000000` 标志位，直接绕过拒绝清单 |
| 在没有锁线程的 goroutine 上装过滤器 | 过滤器只装在了线程 A 上，随后 `execve` 却在线程 B 上执行，隔离直接失效 |
| 拒绝清单「漏了一个等价调用」 | 比如只拦了 `unshare`，忘了拦带 `CLONE_NEW*` 的 `clone` 和 `clone3` |
| 把 seccomp 当成完整权限系统 | seccomp 不懂文件路径和用户身份，只看寄存器里的调用号和整型参数（且 BPF 无法解引用用户空间指针） |

## 和你的工作的联系

Kubernetes Pod Security 标准里的配置项与本课代码是一一对应的：

- `allowPrivilegeEscalation: false` → 对应本课的 `NoNewPriv`（`PR_SET_NO_NEW_PRIVS`）；
- `capabilities: { drop: ["ALL"] }` → 对应本课的 `DropCaps`（清空 Bounding 与四项能力集）；
- `seccompProfile: { type: RuntimeDefault }` → 对应容器运行时挂载的默认 seccomp-BPF 允许清单。

当你在为平台编写 OPA / Kyverno 安全基线策略或排查「为什么容器开了 seccomp 依然报某个系统调用 EPERM」时，底层看的正是这三项。

## 思考题

1. **（原理）** 为什么 `ptrace(TRACEME)` 在「仅丢能力」那一行仍然成功？
2. **（变形）** 如果漏掉 amd64 的 x32 检查，攻击者怎么绕过拒绝清单？
3. **（场景）** 线上审计发现某容器 `NoNewPrivs=0`，但 `CapEff=0`、镜像里也没扫描出 setuid 程序，风险还大吗？为什么还是要设？
4. **（设计）** 把拒绝清单改成允许清单，在工程落地时会遇到什么问题？（提示：Go 运行时自己需要哪些系统调用？）

---

## 跟敲：把 minibox 一课一课敲出来

接着上一课的 minibox 项目往下敲（规则同 S.1a：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `07-s2c`。

**第 1 步：**`Config` 再加五个字段，故障开关多一个名字。`UID/GID` 决定沙箱里以谁的身份跑；`DropCaps` 清空所有 capability；`NoNewPriv` 禁止通过 exec setuid 程序提权；`Seccomp` 装一个系统调用过滤器。

**修改 `box/config.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
chroot（用 chroot 代替 pivot_root）。
```

新：

```go
chroot（用 chroot 代替 pivot_root）、
	// no-clone-rule（seccomp 里不拦带 CLONE_NEW* 标志的 clone）。
```

**修改 `box/config.go`**：在下面这行之后插入新代码

锚点行：

```go
Cwd string
```

插入的代码：

```go
// 沙箱里运行的用户和组；UID 为 0 表示不降权（仍然是 root）。
UID, GID int
// 丢掉全部 capability（bounding / effective / permitted / inheritable / ambient）。
DropCaps bool
// 设置 no_new_privs：之后 exec 的程序不能靠 setuid 位或文件能力获得更多权限。
NoNewPriv bool
// 安装 seccomp 过滤器，拒绝一批危险的系统调用。
Seccomp bool
```

**第 2 步：标准库 `syscall` 没有的三个系统调用号。** 数值取自内核的系统调用表，不同 CPU 架构不一样，所以按文件名后缀拆成两个文件，Go 会自动按 `GOARCH` 选一个编译。

**新建 `box/sysnum_amd64.go`**

```go
package box

// 标准库 syscall 包没有这几个号；数值来自 Linux 的 arch/x86/entry/syscalls/syscall_64.tbl。
const (
	sysFinitModule = 313
	sysSetns       = 308
	sysBpf         = 321
)
```

**新建 `box/sysnum_arm64.go`**

```go
package box

// arm64 使用通用系统调用表（include/uapi/asm-generic/unistd.h）。
// 这三个数值没有在 arm64 机器上验证过，换架构时请对照内核头文件核对。
const (
	sysFinitModule = 273
	sysSetns       = 268
	sysBpf         = 280
)
```

**第 3 步：能力、`no_new_privs`、seccomp。** 三件事都靠 `prctl`，而且都只作用于**当前线程**，所以 `MaybeInit` 里早就 `LockOSThread` 了——我们必须在同一个线程上做完这些再 `exec`。

读代码时留意三个顺序约束，都写在注释里：

1. `dropBounding` 需要 `CAP_SETPCAP`，所以必须在 `setuid` **之前**；
2. `clearCaps` 要在 `setuid` **之后**（`setuid` 到非 0 时内核会自动清掉 permitted/effective，但不会动 bounding）；
3. seccomp 之前必须先 `no_new_privs`，否则非特权进程不允许装过滤器。

**新建 `box/harden.go`**

```go
package box

import (
	"fmt"
	"os"
	"runtime"
	"strconv"
	"strings"
	"syscall"
	"unsafe"
)

const (
	prSetNoNewPrivs   = 38
	prCapbsetDrop     = 24
	prCapAmbient      = 47
	prCapAmbientClear = 4
	prSetSeccomp      = 22
	seccompModeFilter = 2
	capVersion3       = 0x20080522
)

func prctl(op, a2, a3, a4, a5 uintptr) error {
	if _, _, e := syscall.RawSyscall6(syscall.SYS_PRCTL, op, a2, a3, a4, a5, 0); e != 0 {
		return e
	}
	return nil
}

// dropBounding 丢弃 bounding 集里的全部能力。需要 CAP_SETPCAP，所以必须排在 setuid 之前。
func dropBounding() error {
	last := 40
	if b, err := os.ReadFile("/proc/sys/kernel/cap_last_cap"); err == nil {
		if n, err := strconv.Atoi(strings.TrimSpace(string(b))); err == nil {
			last = n
		}
	}
	for c := 0; c <= last; c++ {
		// EINVAL 表示这个编号的能力在当前内核里不存在，可以忽略。
		if err := prctl(prCapbsetDrop, uintptr(c), 0, 0, 0); err != nil && err != syscall.EINVAL {
			return fmt.Errorf("capbset_drop %d: %w", c, err)
		}
	}
	return nil
}

// clearCaps 清 ambient，并把 effective / permitted / inheritable 全部置零。排在 setuid 之后。
func clearCaps() error {
	_ = prctl(prCapAmbient, prCapAmbientClear, 0, 0, 0)
	hdr := struct {
		version uint32
		pid     int32
	}{capVersion3, 0}
	var data [2]struct{ effective, permitted, inheritable uint32 }
	if _, _, e := syscall.RawSyscall(syscall.SYS_CAPSET, uintptr(unsafe.Pointer(&hdr)), uintptr(unsafe.Pointer(&data[0])), 0); e != 0 {
		return fmt.Errorf("capset: %w", e)
	}
	return nil
}

func setNoNewPrivs() error { return prctl(prSetNoNewPrivs, 1, 0, 0, 0) }

// denied 是拒绝清单：这些系统调用一律返回 EPERM。
// 注意它只是教学演示——拒绝清单防的是"已知的危险"，防不住"还没想到的"。生产环境更倾向允许清单。
var denied = []uintptr{
	syscall.SYS_MOUNT, syscall.SYS_UMOUNT2, syscall.SYS_PIVOT_ROOT, syscall.SYS_CHROOT,
	syscall.SYS_PTRACE, syscall.SYS_REBOOT, syscall.SYS_KEXEC_LOAD,
	syscall.SYS_INIT_MODULE, syscall.SYS_DELETE_MODULE, sysFinitModule,
	syscall.SYS_SWAPON, syscall.SYS_SWAPOFF, syscall.SYS_UNSHARE, sysSetns,
	sysBpf, syscall.SYS_PERF_EVENT_OPEN, syscall.SYS_KEYCTL, syscall.SYS_ADD_KEY, syscall.SYS_REQUEST_KEY,
}

// BPF 指令的操作码与 seccomp 的返回值。
const (
	bpfLdAbsW = 0x20 // BPF_LD|BPF_W|BPF_ABS：把 seccomp_data 里某偏移处的 32 位读进 A
	bpfJeqK   = 0x15 // BPF_JMP|BPF_JEQ|BPF_K：A == k ?
	bpfJsetK  = 0x45 // BPF_JMP|BPF_JSET|BPF_K：A & k != 0 ?
	bpfRetK   = 0x06 // BPF_RET|BPF_K

	retAllow       = 0x7fff0000
	retErrnoEPERM  = 0x00050000 | 1
	retErrnoENOSYS = 0x00050000 | 38
	retKillProcess = 0x80000000

	auditArchX86_64  = 0xc000003e
	auditArchAArch64 = 0xc00000b7

	// clone 的 flags 里所有 CLONE_NEW* 位（NEWNS NEWCGROUP NEWUTS NEWIPC NEWUSER NEWPID NEWNET）。
	cloneNewMask = 0x7e020000
	sysClone3    = 435 // 两种架构的 clone3 编号相同
)

// buildFilter 生成 seccomp 的 BPF 程序。seccomp_data 的布局：nr 在偏移 0，arch 在 4，args[0] 在 16。
func buildFilter(c Config) ([]syscall.SockFilter, error) {
	var arch uint32
	switch runtime.GOARCH {
	case "amd64":
		arch = auditArchX86_64
	case "arm64":
		arch = auditArchAArch64
	default:
		return nil, fmt.Errorf("seccomp: unsupported GOARCH %s", runtime.GOARCH)
	}
	var p []syscall.SockFilter
	add := func(code uint16, jt, jf uint8, k uint32) {
		p = append(p, syscall.SockFilter{Code: code, Jt: jt, Jf: jf, K: k})
	}
	add(bpfLdAbsW, 0, 0, 4)            // A = arch
	add(bpfJeqK, 1, 0, arch)           // 架构对 → 跳过下一条
	add(bpfRetK, 0, 0, retKillProcess) // 架构不对（例如 32 位兼容 ABI）→ 杀掉整个进程
	add(bpfLdAbsW, 0, 0, 0)            // A = 系统调用号
	if runtime.GOARCH == "amd64" {
		// x32 ABI：系统调用号带 0x40000000 位。它会让下面"按号匹配"的清单整个失效，所以直接杀。
		add(bpfJsetK, 0, 1, 0x40000000)
		add(bpfRetK, 0, 0, retKillProcess)
	}
	if !c.fault("no-clone-rule") {
		// 拒绝清单里拦了 unshare，但 clone 也能创建新的命名空间。
		// 所以：clone 且 flags 带任何 CLONE_NEW* → EPERM；clone3 的 flags 在结构体里，BPF 看不到 → 返回 ENOSYS，
		// 让调用方退回到老的 clone。
		add(bpfJeqK, 0, 4, uint32(syscall.SYS_CLONE)) // 不是 clone → 跳过接下来 4 条
		add(bpfLdAbsW, 0, 0, 16)                      // A = args[0] 低 32 位 = clone 的 flags
		add(bpfJsetK, 0, 1, cloneNewMask)             // 带 NEW* 位 → 执行下一条（EPERM）；否则跳过它
		add(bpfRetK, 0, 0, retErrnoEPERM)
		add(bpfLdAbsW, 0, 0, 0) // 把 A 恢复成系统调用号
		add(bpfJeqK, 0, 1, sysClone3)
		add(bpfRetK, 0, 0, retErrnoENOSYS)
	}
	for _, nr := range denied {
		add(bpfJeqK, 0, 1, uint32(nr)) // 不等 → 跳过下一条
		add(bpfRetK, 0, 0, retErrnoEPERM)
	}
	add(bpfRetK, 0, 0, retAllow)
	return p, nil
}

// applySeccomp 只对当前线程生效；调用方必须已经 LockOSThread，并在同一线程上 exec。
func applySeccomp(c Config) error {
	f, err := buildFilter(c)
	if err != nil {
		return err
	}
	prog := syscall.SockFprog{Len: uint16(len(f)), Filter: &f[0]}
	if err := prctl(prSetSeccomp, seccompModeFilter, uintptr(unsafe.Pointer(&prog)), 0, 0); err != nil {
		return fmt.Errorf("seccomp: %w", err)
	}
	return nil
}
```

**第 4 步：在 init 阶段按正确的顺序调用。**

**修改 `box/init.go`**：在下面这行之前插入新代码

锚点行：

```go
// （后面的课会在这里依次插入各种隔离步骤）
```

插入的代码：

```go
if c.DropCaps {
	if err := dropBounding(); err != nil { // 需要 CAP_SETPCAP：必须在 setuid 之前
		return stage("drop bounding", err)
	}
}
if c.UID != 0 {
	if err := syscall.Setgroups(nil); err != nil {
		return stage("setgroups", err)
	}
	// 先 gid 后 uid：一旦 uid 不是 0，就没有权限再改 gid 了。
	if err := syscall.Setgid(c.GID); err != nil {
		return stage("setgid", err)
	}
	if err := syscall.Setuid(c.UID); err != nil {
		return stage("setuid", err)
	}
}
if c.DropCaps {
	if err := clearCaps(); err != nil {
		return stage("clear caps", err)
	}
}
if c.NoNewPriv || c.Seccomp { // 装 seccomp 过滤器之前必须先 no_new_privs
	if err := setNoNewPrivs(); err != nil {
		return stage("no_new_privs", err)
	}
}
if c.Seccomp {
	if err := applySeccomp(c); err != nil {
		return stage("seccomp", err)
	}
}
```

**第 5 步：往 payload 里加「沙箱里的人会做的坏事」。** `status` 把 `/proc/self/status` 里和权限有关的几行打出来；`userns-caps` 演示一个经典绕过：非特权用户新建用户命名空间，在里面重新获得全套能力；`x32` 用 x32 ABI 的调用号去敲系统调用。

**新建 `payload/status.go`**

```go
package main

import (
	"os"
	"strings"
)

// status 读取 /proc/self/status 里的一个字段，例如 "CapEff"、"Seccomp"、"NoNewPrivs"。
func status(key string) string {
	b, err := os.ReadFile("/proc/self/status")
	if err != nil {
		return "?"
	}
	for _, line := range strings.Split(string(b), "\n") {
		if k, v, ok := strings.Cut(line, ":"); ok && k == key {
			return strings.TrimSpace(v)
		}
	}
	return "?"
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
case "status":
	fmt.Printf("uid=%d euid=%d CapEff=%s CapPrm=%s CapBnd=%s NoNewPrivs=%s Seccomp=%s\n",
		os.Getuid(), os.Geteuid(), status("CapEff"), status("CapPrm"), status("CapBnd"), status("NoNewPrivs"), status("Seccomp"))
case "mount":
	_ = os.MkdirAll("/tmp/m", 0o755)
	fmt.Printf("mount tmpfs → %v\n", syscall.Mount("tmpfs", "/tmp/m", "tmpfs", 0, ""))
case "ptrace":
	_, _, e := syscall.Syscall6(syscall.SYS_PTRACE, 0 /* PTRACE_TRACEME */, 0, 0, 0, 0, 0)
	if e == 0 {
		fmt.Println("ptrace(TRACEME) → ok")
	} else {
		fmt.Println("ptrace(TRACEME) →", e)
	}
case "userns-caps":
	// 经典绕过：非特权用户新建用户命名空间，在里面自己就是 root 且拥有全套能力。
	// Go 是多线程的，unshare(CLONE_NEWUSER) 会失败，所以让子进程在 clone 时直接带上这些标志。
	c := exec.Command("/bin/payload", "status")
	c.SysProcAttr = &syscall.SysProcAttr{
		Cloneflags:  syscall.CLONE_NEWUSER,
		UidMappings: []syscall.SysProcIDMap{{ContainerID: 0, HostID: os.Getuid(), Size: 1}},
		GidMappings: []syscall.SysProcIDMap{{ContainerID: 0, HostID: os.Getgid(), Size: 1}},
	}
	out, err := c.CombinedOutput()
	fmt.Printf("userns 里: %q err=%v\n", out, err)
case "x32":
	// amd64 的 x32 ABI：系统调用号带上 0x40000000 位。没有 seccomp 时内核通常回答 ENOSYS。
	_, _, e := syscall.RawSyscall(syscall.SYS_GETPID|0x40000000, 0, 0, 0)
	fmt.Println("x32 getpid →", e)
```

**第 6 步：给测试 rootfs 里放一个 setuid-root 的程序副本。** 用来演示 `no_new_privs` 到底拦住了什么。

**修改 `box/main_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
rootfs, payload = dir, filepath.Join(dir, "bin", "payload")
```

新：

```go
// 一个 setuid-root 的 payload 副本：用来演示 no_new_privs。
if b, err := os.ReadFile(filepath.Join(dir, "bin", "payload")); err == nil {
	suid := filepath.Join(dir, "bin", "suidp")
	_ = os.WriteFile(suid, b, 0o755)
	_ = os.Chmod(suid, 0o755|os.ModeSetuid)
}
rootfs, payload = dir, filepath.Join(dir, "bin", "payload")
```

**第 7 步：测试。** 每一道防护都是「对照实验」：关掉它，坏事发生；打开它，坏事被拦。其中的 `TestHardenMatrix` 用 2×2 的组合说明为什么要两层一起上：只有 seccomp 时 root 的能力还在，只丢能力时 `ptrace` 还能用。

**新建 `box/harden_test.go`**

```go
package box_test

import (
	"runtime"
	"strings"
	"testing"

	"example.com/minibox/box"
)

const zeroCaps = "0000000000000000"

// hard 是"降权到 nobody + 全套防护"的配置。
func hard() box.Config {
	c := rootBase()
	c.UID, c.GID = 65534, 65534
	c.DropCaps, c.NoNewPriv, c.Seccomp = true, true, true
	return c
}

// status 在沙箱里运行 exe 的 status 子命令，返回解析后的字段。
func status(t *testing.T, c box.Config, exe string) map[string]string {
	t.Helper()
	c.Argv = []string{exe, "status"}
	return kv(txt(run(t, c)))
}

func TestCapabilitySets(t *testing.T) {
	rootKeep := rootBase()
	rootDrop := rootBase()
	rootDrop.DropCaps = true
	nobody := rootBase()
	nobody.UID, nobody.GID = 65534, 65534
	nobodyDrop := nobody
	nobodyDrop.DropCaps = true

	a := status(t, rootKeep, "/bin/payload")
	if a["uid"] != "0" || a["CapEff"] == zeroCaps {
		t.Fatalf("root 不丢能力: %v", a)
	}
	b := status(t, rootDrop, "/bin/payload")
	if b["CapEff"] != zeroCaps || b["CapBnd"] != zeroCaps {
		t.Fatalf("root + DropCaps: %v", b)
	}
	c := status(t, nobody, "/bin/payload")
	// setuid 到非 0：内核自动清 effective/permitted，但 bounding 集纹丝不动。
	if c["uid"] != "65534" || c["CapEff"] != zeroCaps || c["CapPrm"] != zeroCaps || c["CapBnd"] == zeroCaps {
		t.Fatalf("nobody 不丢能力: %v", c)
	}
	d := status(t, nobodyDrop, "/bin/payload")
	if d["CapEff"] != zeroCaps || d["CapBnd"] != zeroCaps {
		t.Fatalf("nobody + DropCaps: %v", d)
	}
	t.Logf("root           CapEff=%s CapBnd=%s", a["CapEff"], a["CapBnd"])
	t.Logf("root+DropCaps  CapEff=%s CapBnd=%s", b["CapEff"], b["CapBnd"])
	t.Logf("nobody         CapEff=%s CapBnd=%s  ← 身份降了，bounding 集还在，exec setuid 程序时可以找回来", c["CapEff"], c["CapBnd"])
	t.Logf("nobody+Drop    CapEff=%s CapBnd=%s", d["CapEff"], d["CapBnd"])
}

func TestNoNewPrivs(t *testing.T) {
	// 场景：沙箱里有一个 setuid-root 的程序，nobody 去执行它。
	nobody := rootBase()
	nobody.UID, nobody.GID = 65534, 65534

	a := status(t, nobody, "/bin/suidp")
	if a["euid"] != "0" || a["CapEff"] == zeroCaps {
		t.Fatalf("什么都不做：应该提权成 root 且带全套能力: %v", a)
	}
	dropOnly := nobody
	dropOnly.DropCaps = true
	b := status(t, dropOnly, "/bin/suidp")
	if b["euid"] != "0" || b["CapEff"] != zeroCaps {
		t.Fatalf("只丢能力：euid 仍会变 0（能读写 root 的文件），但没有 capability: %v", b)
	}
	nnp := nobody
	nnp.NoNewPriv = true
	c := status(t, nnp, "/bin/suidp")
	if c["euid"] != "65534" || c["NoNewPrivs"] != "1" {
		t.Fatalf("no_new_privs：setuid 位不再生效: %v", c)
	}
	t.Logf("什么都不做    → uid=%s euid=%s CapEff=%s", a["uid"], a["euid"], a["CapEff"])
	t.Logf("只丢能力      → uid=%s euid=%s CapEff=%s（还是 root，只是没有 capability）", b["uid"], b["euid"], b["CapEff"])
	t.Logf("no_new_privs  → uid=%s euid=%s NoNewPrivs=%s", c["uid"], c["euid"], c["NoNewPrivs"])
}

func TestHardenMatrix(t *testing.T) {
	for _, tc := range []struct {
		name          string
		caps, seccomp bool
		mountBlocked  bool
		ptraceBlocked bool
		capsGone      bool
	}{
		{"root，什么都不做", false, false, false, false, false},
		{"root，仅 seccomp", false, true, true, true, false},
		{"root，仅丢能力", true, false, true, false, true},
		{"root，丢能力 + seccomp", true, true, true, true, true},
	} {
		c := rootBase()
		c.DropCaps, c.Seccomp, c.NoNewPriv = tc.caps, tc.seccomp, tc.seccomp
		m, p := txt(P(t, c, "mount")), txt(P(t, c, "ptrace"))
		st := status(t, c, "/bin/payload")
		if got := strings.Contains(m, "operation not permitted"); got != tc.mountBlocked {
			t.Errorf("%s: mount 被拦=%v，期望 %v（%s）", tc.name, got, tc.mountBlocked, m)
		}
		if got := strings.Contains(p, "operation not permitted"); got != tc.ptraceBlocked {
			t.Errorf("%s: ptrace 被拦=%v，期望 %v（%s）", tc.name, got, tc.ptraceBlocked, p)
		}
		if got := st["CapEff"] == zeroCaps; got != tc.capsGone {
			t.Errorf("%s: 能力清零=%v，期望 %v", tc.name, got, tc.capsGone)
		}
		t.Logf("%-16s | %-34s | %-44s | CapEff=%s", tc.name, m, p, st["CapEff"])
	}
}

func TestSeccompBasics(t *testing.T) {
	st := status(t, hard(), "/bin/payload")
	if st["uid"] != "65534" || st["Seccomp"] != "2" || st["NoNewPrivs"] != "1" || st["CapEff"] != zeroCaps {
		t.Fatalf("全套防护: %v", st)
	}
	if m := txt(P(t, hard(), "mount")); !strings.Contains(m, "operation not permitted") {
		t.Fatalf("mount 应该被拒: %s", m)
	}
	t.Logf("全套防护：uid=%s Seccomp=%s(2=过滤器模式) NoNewPrivs=%s CapEff=%s", st["uid"], st["Seccomp"], st["NoNewPrivs"], st["CapEff"])
	// 过滤器不能误伤正常程序：fork/exec、读写文件、睡眠都要正常。
	if r := P(t, hard(), "ls", "/"); !strings.Contains(txt(r), "[bin dev etc proc tmp]") {
		t.Fatalf("正常调用被误伤: %s", txt(r))
	}
}

// 拒绝清单的经典漏洞：清单里拦了 unshare，但 clone 带 CLONE_NEWUSER 也能得到一个有全套能力的新用户命名空间。
// 注意：seccomp 过滤器会被子进程继承，所以新命名空间里的 mount 仍然被拦（上面的 TestSeccompBasics 已经看到了）；
// 真正的问题是 nobody 在里面重新拥有了全部 capability，可以去碰内核里清单没想到的那些接口。
func TestUserNamespaceBypass(t *testing.T) {
	noSeccomp := hard()
	noSeccomp.Seccomp = false
	out := txt(P(t, noSeccomp, "userns-caps"))
	if strings.Contains(out, "fork/exec") {
		t.Skipf("此内核/配置不允许非特权用户命名空间: %s", out)
	}
	regained := func(s string) bool { return strings.Contains(s, "CapEff=000001") }
	if !regained(out) {
		t.Fatalf("没有 seccomp：nobody 应该在新用户命名空间里重新获得能力: %s", out)
	}
	holey := hard()
	holey.Faults = []string{"no-clone-rule"}
	out2 := txt(P(t, holey, "userns-caps"))
	if !regained(out2) {
		t.Fatalf("只有拒绝清单：clone(CLONE_NEWUSER) 应该绕过去了: %s", out2)
	}
	out3 := txt(P(t, hard(), "userns-caps"))
	if regained(out3) || !strings.Contains(out3, "operation not permitted") {
		t.Fatalf("补上 clone 规则之后应该被拦住: %s", out3)
	}
	t.Logf("丢了能力、降了权、装了 no_new_privs，但没有 seccomp → %s", out)
	t.Logf("seccomp 只有拒绝清单（unshare 被拦）              → %s", out2)
	t.Logf("加上 clone 的 CLONE_NEW* 规则                      → %s", out3)
}

func TestX32Guard(t *testing.T) {
	if runtime.GOARCH != "amd64" {
		t.Skip("x32 只存在于 amd64")
	}
	noSeccomp := hard()
	noSeccomp.Seccomp = false
	before := P(t, noSeccomp, "x32")
	after := P(t, hard(), "x32")
	if before.Reason != box.ReasonExited {
		t.Fatalf("没有 seccomp 时不该被杀: %+v", before)
	}
	if after.Reason != box.ReasonSignaled || after.Signal != 31 {
		t.Fatalf("有 seccomp 时应该被 SIGSYS(31) 杀掉: reason=%s signal=%d", after.Reason, after.Signal)
	}
	t.Logf("没有 seccomp：%s", txt(before))
	t.Logf("有 seccomp  ：reason=%s signal=%d（SIGSYS）", after.Reason, after.Signal)
}
```

**第 8 步：运行。** 之前所有课的测试仍然要通过。

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./box -v -count=1 -run 'Capability|NoNewPrivs|HardenMatrix|SeccompBasics|UserNamespaceBypass|X32'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestCapabilitySets
    harden_test.go:54: root           CapEff=000001fffeffffff CapBnd=000001fffeffffff
    harden_test.go:55: root+DropCaps  CapEff=0000000000000000 CapBnd=0000000000000000
    harden_test.go:56: nobody         CapEff=0000000000000000 CapBnd=000001fffeffffff  ← 身份降了，bounding 集还在，exec setuid 程序时可以找回来
    harden_test.go:57: nobody+Drop    CapEff=0000000000000000 CapBnd=0000000000000000
--- PASS: TestCapabilitySets (0.04s)
=== RUN   TestNoNewPrivs
    harden_test.go:81: 什么都不做    → uid=65534 euid=0 CapEff=000001fffeffffff
    harden_test.go:82: 只丢能力      → uid=65534 euid=0 CapEff=0000000000000000（还是 root，只是没有 capability）
    harden_test.go:83: no_new_privs  → uid=65534 euid=65534 NoNewPrivs=1
--- PASS: TestNoNewPrivs (0.02s)
=== RUN   TestHardenMatrix
    harden_test.go:112: root，什么都不做       | mount tmpfs → <nil>                | ptrace(TRACEME) → ok                         | CapEff=000001fffeffffff
    harden_test.go:112: root，仅 seccomp   | mount tmpfs → operation not permitted | ptrace(TRACEME) → operation not permitted    | CapEff=000001fffeffffff
    harden_test.go:112: root，仅丢能力        | mount tmpfs → operation not permitted | ptrace(TRACEME) → ok                         | CapEff=0000000000000000
    harden_test.go:112: root，丢能力 + seccomp | mount tmpfs → operation not permitted | ptrace(TRACEME) → operation not permitted    | CapEff=0000000000000000
--- PASS: TestHardenMatrix (0.08s)
=== RUN   TestSeccompBasics
    harden_test.go:124: 全套防护：uid=65534 Seccomp=2(2=过滤器模式) NoNewPrivs=1 CapEff=0000000000000000
--- PASS: TestSeccompBasics (0.02s)
=== RUN   TestUserNamespaceBypass
    harden_test.go:155: 丢了能力、降了权、装了 no_new_privs，但没有 seccomp → userns 里: "uid=0 euid=0 CapEff=000001ffffffffff CapPrm=000001ffffffffff CapBnd=000001ffffffffff NoNewPrivs=1 Seccomp=0\n" err=<nil>
    harden_test.go:156: seccomp 只有拒绝清单（unshare 被拦）              → userns 里: "uid=0 euid=0 CapEff=000001ffffffffff CapPrm=000001ffffffffff CapBnd=000001ffffffffff NoNewPrivs=1 Seccomp=2\n" err=<nil>
    harden_test.go:157: 加上 clone 的 CLONE_NEW* 规则                      → userns 里: "" err=fork/exec /bin/payload: operation not permitted
--- PASS: TestUserNamespaceBypass (0.02s)
=== RUN   TestX32Guard
    harden_test.go:174: 没有 seccomp：x32 getpid → function not implemented
    harden_test.go:175: 有 seccomp  ：reason=signaled signal=31（SIGSYS）
--- PASS: TestX32Guard (0.02s)
PASS
ok  	example.com/minibox/box	0.516s
```

运行：

```bash
go test ./box -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/minibox/box	5.116s
```

## 巩固实验（选做，跟敲完成后再做；60–90 分钟）

1. 实现 `dropBounding`、`clearCaps`、`setNoNewPrivs`、`buildFilter`/`applySeccomp`，按「丢 bounding → 降权 → 清能力 → NNP → seccomp → exec」的顺序放进 init 阶段。
2. 复现上面的 2×2 矩阵和 setuid 测试，把四行输出各自断言。
3. 故意调换顺序（先 setuid 再丢 bounding），确认启动报错，把这个报错写进测试。
4. 给拒绝清单加 `open_by_handle_at`，写一个能触发它的 payload 子命令并断言 EPERM。
5. 阅读 Docker 默认 seccomp profile，挑 10 个你没见过的系统调用查手册。

## 艾宾浩斯复习区

**次日**：说出能力的五个集合，以及「丢 bounding → 降权 → 清能力」的顺序原因。

**第 4 天**：解释为什么 NNP 与 seccomp 是绑定的，以及拒绝清单为什么不够。

- 答案要点（先自己做，再看答案）
    1. `TRACEME` 不需要特权能力，只受 seccomp 或 yama 约束；「仅丢能力」一行没有 seccomp。
    2. x32 ABI 的系统调用号 = `原号 | 0x40000000`，不会等于清单里的号码，会被放行并实际执行对应调用。
    3. 风险较小，但 NNP 是纵深防御：任何后续出现的能力文件 / setuid 二进制都不会生效；它也是 seccomp 的先决条件。
    4. 需要先用 strace 枚举目标程序（含 Go 运行时）实际使用的调用，漏一个就崩溃；不同内核/libc/Go 版本调用集不同，需要持续维护。

> ⚠️
>
> **需核对**：本机实测仅覆盖 linux/amd64。arm64 的系统调用号与 seccomp 架构常量（`AUDIT_ARCH_AARCH64`）只做了编译检查，**未实跑**，所以本页运行验证标为「部分实跑」。这是教学用拒绝清单，**比允许清单弱**，不能当作生产隔离；Go 1.27.1 基线未在本地验证。

---

上一篇：[S.2b 文件系统：pivot_root、只读根与 bind mount 的传播](S.2b-%E6%96%87%E4%BB%B6%E7%B3%BB%E7%BB%9F%EF%BC%9Apivot_root%E3%80%81%E5%8F%AA%E8%AF%BB%E6%A0%B9%E4%B8%8E-bind-mount-%E7%9A%84%E4%BC%A0%E6%92%AD.md)　｜　下一篇：[S.2d 网络隔离、egress 代理与 PID 1 的 init 职责](S.2d-%E7%BD%91%E7%BB%9C%E9%9A%94%E7%A6%BB%E3%80%81egress-%E4%BB%A3%E7%90%86%E4%B8%8E-PID-1-%E7%9A%84-init-%E8%81%8C%E8%B4%A3.md)
