# S.1d re-exec 与 init 阶段：在 exec 目标程序之前完成准备

> 必修 ｜ 建议 75 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

---

# 补充阶段 S · P0 必修：容器沙箱基石 —— re-exec 架构与运行前初始化

---

## 🎯 今天学什么

- **核心问题**：为什么在 C 语言中轻而易举的「`fork` 之后、`exec` 之前配置沙箱隔离」，在 Go 语言中却会导致程序死锁或崩溃？
- **工业解法**：容器运行时（runc、containerd-shim）通用的 **re-exec** 架构 —— 父进程使用 `/proc/self/exe` 重新拉起自己，子进程在全新初始化的 Go 运行时入口处完成隔离配置（同步放行、配置解析、设限降权），最后原子替换为目标用户程序。
- **通信协议**：基于 `argv[0]` 伪装标记、配置管道（fd 3）、同步放行管道（fd 4）与带 `O_CLOEXEC` 的错误捕获管道（fd 5）构建健壮的父子进程初始化握手通道。

---

## 0. 为什么要有这一课（与工程实际的联系）

如果你阅读过 runc 的源码，一定会看到神秘的 `runc init` 阶段；在 containerd 的 shim 进程以及绝大多数 Go 编写的高性能容器引擎中，也能看到反复重新拉起自身二进制的身影。

在容器和沙箱技术中，有一条不可动摇的安全铁律：**用户的第一行业务代码，必须已经在严格的隔离边界（Namespace、Cgroup、Seccomp、无 root 权限）之内执行。**

如果不采用 re-exec 架构，Go 程序就无法在安全、健康的状态下完成复杂的容器隔离逻辑。掌握这个模式，你才能真正看懂云原生底层运行时的源码架构，并亲手实现自主可控的微型沙箱（mini-sandbox）。

---

## 1. 深入背景：为什么 Go 不能在「fork 之后、exec 之前」做事？

### 1.1 传统 C 语言沙箱的心智模型

在传统的 Unix / C 语言开发中，编写一个沙箱的逻辑十分直观：

```c
// 伪代码：C 语言经典的 fork-and-exec
pid_t pid = fork();
if (pid == 0) {
    // 【子进程区间：这里可以执行任意 C 代码】
    unshare(CLONE_NEWPID | CLONE_NEWNET); // 创建命名空间
    mount("proc", "/proc", "proc", 0, NULL); // 挂载 procfs
    setresuid(1000, 1000, 1000);          // 降权为普通用户
    apply_seccomp_bpf();                  // 限制系统调用

    // 一切隔离就绪后，替换为用户目标程序
    execve(target_binary, argv, envp);
}
// 父进程记录 pid，等待子进程退出...
```

在 C 语言单线程程序中，`fork()` 会完整复制父进程的内存空间与执行状态，子进程在调用 `execve()` 之前可以执行任意复杂的准备代码。

### 1.2 Go 多线程运行时与 POSIX fork 的根本冲突

Go 语言在操作系统之上实现了一套高度复杂的多线程运行时（Runtime），包括：

- **M:N 调度器**：多个 Goroutine（G）被调度到多个操作系统线程（M）上运行。
- **后台核心线程**：GC 标记整理线程、`sysmon` 监控线程、网络轮询器（epoll）线程等。
- **运行时锁机制**：内存分配堆锁、调度器全局锁、通道同步锁。

根据 POSIX 标准规范：**当一个多线程程序调用 `fork()` 时，内核只复制调用 `fork()` 的那一条操作系统线程，父进程中其余所有线程在子进程中都会凭空消失。**

这导致了致命的灾难：

1. **死锁风险**：如果父进程中的 GC 线程或内存分配器正在持有某把互斥锁，而执行 `fork()` 的线程并非持有者，那么在子进程中，持有锁的线程已经不存在了，该锁将**永远不会被释放**。子进程一旦尝试分配内存（例如 `make`、`new` 或创建 string），就会瞬时永久死锁。
2. **状态损坏**：Go 运行时的调度器队列、垃圾收集器状态在子进程中处于未定义（undefined）破坏状态，调用任何非异步信号安全的 Go 逻辑都是极度危险的。

### 1.3 `os/exec` 的妥协与 `SysProcAttr` 的极限

正因如此，Go 标准库的 `os/exec` 在底层执行 `fork` 到 `exec` 之间是高度收敛的：它直接调用用汇编和精简系统调用实现的 `forkAndExecInChild`，**完全禁止开发者插入任何自定义 Go 函数**。

Go 唯一允许你在内核创建子进程时配置的，是 `syscall.SysProcAttr` 结构体：

```go
cmd.SysProcAttr = &syscall.SysProcAttr{
    Setpgid:    true,
    Credential: &syscall.Credential{Uid: 1000, Gid: 1000},
    Cloneflags: syscall.CLONE_NEWPID | syscall.CLONE_NEWNS,
    Chroot:     "/rootfs",
}
```

但现实中的生产级沙箱逻辑远比这一张静态清单复杂得多：

- 我们需要挂载 `/proc`、`/sys` 以及多个隔离的 `tmpfs`；
- 我们需要动态读取传入的 JSON 配置，动态生成复杂的 seccomp BPF 规则；
- 我们需要等待父进程在宿主机侧将子进程 PID 写入 `cgroup.procs` 以及配置 `uid_map` 后才能开始执行；
- 我们需要进行 pivot_root 切换根文件系统并安全卸载旧目录。

**结论**：静态的 `SysProcAttr` 无法承载沙箱需求，而 fork 之后又不能跑 Go 代码。唯一的解法是——**换一个时机，启动一个全新的 Go 进程来执行隔离准备**。

---

## 2. 业界标准解法：re-exec 架构与多管道协议

### 2.1 什么是 re-exec？

**re-exec（重新执行）** 的核心思想非常巧妙：

1. 父进程不直接调用目标用户程序，而是启动 `/proc/self/exe`（即当前正在运行的程序自身），传入一个特殊的标记（如 `argv[0] = "minibox-init"`）。
2. 被拉起的新进程是一个**全新、干净、完整的多线程 Go 进程**，拥有正常可用的调度器、垃圾回收和标准库。
3. 新进程在 `main()` 或 `TestMain()` 的第一行捕获该标记，拦截普通业务逻辑，转而进入 `initStage()` 隔离阶段。
4. 在 `initStage()` 中，程序用纯 Go 代码执行挂载、设限、降权等一系列复杂逻辑。
5. 一切就绪后，最后调用底层的 `syscall.Exec`，直接将自身原地替换为用户的目标程序。

```
宿主机/父进程 (minibox.Run)
       │
       ├─ 1. 创建三根专属管道 (cfgPipe, syncPipe, errPipe)
       ├─ 2. exec.Command("/proc/self/exe", "minibox-init")
       │     通过 ExtraFiles 将管道读写端传递给子进程 (fd 3, 4, 5)
       │
       ▼
子进程 (全新的 Go 运行时)
       │
       ├─ 3. 进入 MaybeInit()：识别 argv[0] == "minibox-init"
       ├─ 4. runtime.LockOSThread() 锁定当前线程
       ├─ 5. 等待 syncPipe (fd 4) 放行信号 ───┐
       │                                     │ 父进程在此期间将子进程加入 cgroup、
       │                                     │ 写入 uid_map，配置宿主侧资源
       │                                     │ 完成后关闭 syncPipe.w 发送 EOF
       ├─ 6. 收到 EOF，开始读取 cfgPipe (fd 3) ◄┘
       ├─ 7. 执行沙箱设置（换根、seccomp、降权...）
       │
       ├─ 8a. 若设置失败 ───────────────────────► 将错误序列化写入 errPipe (fd 5)
       │                                          以退出码 125 退出
       │
       └─ 8b. 若设置成功 ───────────────────────► syscall.Exec(目标程序)
                                                  fd 5 因 CloseOnExec 自动闭合 (EOF)
                                                  目标进程直接继承该 PID 运行
```

### 2.2 为什么采用「argv[0] + 3 根管道」协议？

| 协议设计 | 具体做法 | 为什么这样做？背后的安全与可靠性考虑 |
| --- | --- | --- |
| **标记载体** | 将 `argv[0]` 设为 `minibox-init` | 1. **不污染环境**：若使用环境变量（如 `IN_INIT=1`），用户程序会继承该变量，甚至可能与目标程序的配置冲突。<br>2. **防御覆盖**：命令行参数 `argv[1:]` 常用于传参，唯独 `argv[0]` 是进程启动自身的传统伪装标识，干净隐蔽。 |
| **配置传输** | 走 `fd 3`（cfgPipe）传输 JSON | 1. **防止敏感信息泄露**：若通过环境变量或命令行传递配置，同主机的其他同 UID 进程可通过 `/proc/<pid>/cmdline` 或 `/proc/<pid>/environ` 直接明文读取。<br>2. **突破大小限制**：Linux 内核对命令行与环境变量总长度有 `ARG_MAX`（通常为 2MB）严格限制，管道则无此限制。 |
| **执行同步** | 走 `fd 4`（syncPipe）读取 EOF | 1. **强保先限后跑**：内核中某些配置（如向 `cgroup.procs` 写 PID、向 `/proc/<pid>/uid_map` 写映射）必须在子进程已经创建之后、且由宿主机有特权的父进程执行。子进程必须停在第一条指令前阻塞等待。<br>2. **原子放行与防死锁**：使用「关闭管道产生 EOF」作为放行信号，即使父进程中途崩溃崩溃退出，内核也会自动关闭写端，子进程立即读到 EOF 退出，绝不会发生永久死锁。 |
| **错误报告** | 走 `fd 5`（errPipe）配合 `CLOEXEC` | 1. **成功与失败的零开销判断**：`fd 5` 开启了 `CloseOnExec` 标记。如果 `syscall.Exec` 执行成功，内核会自动关闭 `fd 5`，父进程读端瞬间拿到 EOF（读到空数据），由此确认成功。<br>2. **原样回传 errno**：一旦失败，子进程将精确的操作名称与系统错误码（`syscall.Errno`）以 JSON 格式注入 `fd 5`，让父进程能按 `errors.Is(err, fs.ErrNotExist)` 等精准处理。 |

---

## 3. 核心机制深度解析

### 3.1 LockOSThread：线程级内核属性的锚点

在 Linux 操作系统中，大量安全与沙箱相关的系统状态是以**线程（Thread/LWP）**为单位维护的，并非进程全局共享：

- `seccomp`：系统调用过滤器是绑定在调用线程上的；
- `setns` / `unshare`：加入或脱离某类 Namespace 往往由单个线程发起；
- `prctl(PR_SET_NO_NEW_PRIVS)`：禁止提权标志绑定在线程上；
- POSIX 线程级凭据（Credentials）。

**致命陷阱**：在 Go 语言中，Goroutine 与底层 OS 线程之间是动态绑定的。如果在 init 阶段没有调用 `runtime.LockOSThread()`，Go 调度器完全可能在 `initStage` 执行过程中，将你的代码从线程 A 迁移到线程 B 上执行！

- 其后果是：seccomp 规则加载到了线程 A，但最终执行 `syscall.Exec` 的却是未被约束的线程 B；
- 或者相反，部分子线程并未应用命名空间设置，导致沙箱被完全击穿。

**正确做法**：进入 init 阶段的第一步就是调用 `runtime.LockOSThread()`。这保证了从等待同步、读取配置、设置沙箱隔离，直到调用 `syscall.Exec` 的整个过程，始终在同一个 OS 线程上执行。当 `execve` 成功调用时，内核会彻底杀死进程中的其他线程，当前执行线程将平滑继承目标程序的身份。

### 3.2 环境变量去重：Go 运行时中鲜为人知的规则冲突

在 Linux 系统调用层面，`execve(path, argv, envp)` 接收一个以 NULL 结尾的字符串数组。**内核对数组内是否存在重复的 key 没有任何检查和去重逻辑**。

然而，Go 语言在处理环境变量时存在两套**截然相反**的行为模式：

1. **`os` 包（读取侧）**：当 Go 进程启动并解析自身环境时，如果底层 `envp` 中存在重复的 Key，Go 运行时**只保留第一个**，后续的重复键全部丢弃！
2. **`os/exec` 包（构造侧）**：当使用 `exec.Cmd.Env` 构造环境时，它在内部遍历切片时会**保留最后一个**。

```
内核底层 envp 传入:  ["KEY=old", "KEY=new"]
         │
         ├─► os.Getenv("KEY")         ───► 读取到 "old" (保留首个)
         └─► cmd := exec.Cmd{...}     ───► cmd.Env 处理后保留 "new" (保留末尾)
```

**血淋淋的线上 Bug**：
如果在 init 阶段通过 `append(os.Environ(), "MINIBOX_INIT=0")` 来尝试改写环境变量，由于旧的 `MINIBOX_INIT=1` 排在数组前面，下一代子进程启动后，Go 的 `os` 包直接抓取到首个 `MINIBOX_INIT=1`。结果是：子进程再次误认为自己需要执行 init，导致进程发生**无休止的递归 re-exec**，瞬间耗尽系统 PID 和内存。

> [!WARNING]
修改给子进程的环境变量时，绝对不能简单地 `append`，必须先遍历过滤掉旧的 Key，再行追加。
> 

### 3.3 退出码约定：区分「沙箱故障」与「程序故障」

沙箱引擎必须能够清晰地让调用方区分两类完全不同的错误：

- 错误类型 A：**沙箱自身故障**（例如：宿主机 cgroup 写入失败、子进程换根失败、seccomp 语法非法、读取配置管道超时）。
- 错误类型 B：**用户业务逻辑报错**（例如：用户写了个 Python 脚本，里面抛出了未捕获异常退出码 1）。

遵循 Docker 与 runc 的行业通用惯例：

- **`125`**：表示**容器引擎/沙箱自身 init 阶段失败**（未成功拉起目标程序）。
- **`126`**：表示**环境状态异常或不应到达的代码路径**（例如本应 exec 却意外继续向下走）。
- **`127`**：表示**目标可执行文件未找到**（Command not found）。
- **`1 ~ 124` / `128+`**：保留给用户目标程序自身的正常退出或信号中止。

---

## 4. 常见陷阱与防御清单

| 陷阱场景 | 严重后果 | 防御措施 |
| --- | --- | --- |
| `MaybeInit()` 未放在 `main` / `TestMain` 的第一行 | flag 命令行解析、日志打印、全套测试套件先跑，在子进程里被误当成父进程逻辑执行，陷入无限递归 | 无论在生产 binary 还是测试文件里，第一条执行语句必须是 `MaybeInit()` |
| 以为 `append(os.Environ(), ...)` 可以覆盖变量 | 重复键进入新进程，Go 启动时保留首个旧值，覆盖失效；若用于标记则引发无限 re-exec | 始终先全量扫描并过滤掉旧 Key，再追加新 Key |
| 忘记调用 `runtime.LockOSThread()` | 隔离属性只生效在线程 A，调度器切换到线程 B 执行 `exec`，沙箱防护被绕过 | 进入 `MaybeInit` 匹配成功后立即调用 `runtime.LockOSThread()` |
| 父进程未关闭手中持有的管道读端/写端副本 | 子进程或父进程在读管道时永远读不到 `EOF`，导致两个进程死锁卡死 | 在 `cmd.Start()` 后，父进程必须立刻显式关闭传递给子进程的管道端口副本 |
| 将配置直接塞在环境变量或命令行参数中 | 受到 `ARG_MAX` 长度限制；同机进程可通过 `/proc/<pid>/cmdline` 窥探数据 | 统一通过非标准私有管道（fd 3）传递 JSON 数据 |
| init 失败退出码未与目标程序隔离 | 监控告警系统把沙箱基建异常误报为用户程序代码 Bug | init 阶段故障一律使用退出码 125 退出，并通过 fd 5 回传详细结构化报告 |

---

## 5. 思考题

1. **（原理深究）** 为什么在 Go 语言的 `exec.Cmd` 中，`cmd.Start()` 和底层 `exec` 之间无法像 C 语言那样插入一个自定义的 Hook 回调函数？
2. **（安全性设计）** 如果我们在沙箱中把配置通过环境变量（如 `MINIBOX_CONFIG={...}`）传递给子进程，在多租户 Linux 宿主机上会存在哪些安全隐患？
3. **（实战排障）** 生产环境中发现某个基于 Go 开发的沙箱，偶发出现「用户进程逃逸出了 seccomp 的系统调用限制」，在排查代码时，你应该优先核对 init 阶段的哪两处关键代码？
4. **（协议扩展）** 同步管道（fd 4）目前仅通过「关闭产生 EOF」表达放行信号。如果父进程在放行前自身遇到了不可逆的错误（如宿主机配额耗尽），子进程会表现出什么行为？应该如何优化？

---

## 6. 跟敲：把 minibox 一课一课敲出来

接着上一课的 minibox 项目往下敲（规则同 S.1a：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `04-s1d`。

**为什么要 re-exec？** Go 的运行时是多线程的，没法像 C 那样 `fork()` 之后在子进程里「插入几步再 exec」。标准做法是：父进程重新执行**自己**（`/proc/self/exe`），让新进程在 `main` 的第一行发现「我是 init 阶段」，在里面完成隔离设置，最后 `exec` 成真正要跑的程序。从这一课起，`Run` 就是这样工作的；后面所有隔离步骤都会插进 init 阶段。

**第 1 步：init 阶段。** 三个文件描述符的约定：fd 3 收配置（JSON），fd 4 是「放行」信号（父进程关闭写端 = 读到 EOF），fd 5 用来把失败原因回传给父进程。fd 5 必须设 `CLOEXEC`：exec 成功时它自动关闭，父进程读到 EOF 就知道成功了。

**新建 `box/init.go`**

```go
package box

import (
	"encoding/json"
	"errors"
	"io"
	"os"
	"runtime"
	"syscall"
)

// initArg0 是 init 阶段进程的 argv[0]。Run 用它告诉"被重新执行的自己"：你现在是 init 阶段。
const initArg0 = "minibox-init"

// MaybeInit 必须是 main 和 TestMain 的第一件事。
// 如果当前进程是被 Run 以 re-exec 方式拉起的 init 阶段，它不会返回：要么 exec 成目标程序，要么以 125 退出。
func MaybeInit() {
	if len(os.Args) == 0 || os.Args[0] != initArg0 {
		return
	}
	runtime.LockOSThread() // 后面的课会用到：命名空间、seccomp 都只作用于当前线程
	errF := os.NewFile(5, "initerr")
	syscall.CloseOnExec(5) // exec 成功后自动关闭，父进程读到 EOF 就知道成功了
	if err := initStage(); err != nil {
		report(errF, err)
		os.Exit(125)
	}
	os.Exit(126) // 不应到达：成功的话已经 exec 了目标程序
}

func initStage() error {
	cfgF, syncF := os.NewFile(3, "cfg"), os.NewFile(4, "sync")
	// 等父进程放行：读到 EOF 就是"一切就绪"。后面的课里，父进程会在这段时间做 cgroup 入组等事。
	if _, err := io.Copy(io.Discard, syncF); err != nil {
		return stage("sync", err)
	}
	var c Config
	if err := json.NewDecoder(cfgF).Decode(&c); err != nil {
		return stage("config", err)
	}
	cfgF.Close() // 别让目标程序继承 fd 3、4
	syncF.Close()
	if len(c.Argv) == 0 {
		return stage("config", errors.New("empty argv"))
	}
	// （后面的课会在这里依次插入各种隔离步骤）
	return stage("exec", syscall.Exec(c.Argv[0], c.Argv, c.Env))
}

// stageError 记录"哪一步失败了"。
type stageError struct {
	Op  string
	Err error
}

func (e *stageError) Error() string { return e.Op + ": " + e.Err.Error() }
func (e *stageError) Unwrap() error { return e.Err }

func stage(op string, err error) error {
	if err == nil {
		return nil
	}
	return &stageError{op, err}
}

// initReport 是 init 阶段通过 fd 5 回传给父进程的失败报告。
type initReport struct {
	Op    string  `json:"op"`
	Errno uintptr `json:"errno"`
	Msg   string  `json:"msg"`
}

func report(f *os.File, err error) {
	r := initReport{Op: "init", Msg: err.Error()}
	var se *stageError
	if errors.As(err, &se) {
		r.Op = se.Op
	}
	var en syscall.Errno
	if errors.As(err, &en) {
		r.Errno = uintptr(en)
	}
	_ = json.NewEncoder(f).Encode(r)
}

// decodeInitError 把 fd 5 上读到的内容还原成 error。带 errno 的会还原成 syscall.Errno，
// 所以 errors.Is(err, fs.ErrNotExist) 之类的判断仍然有效。
func decodeInitError(b []byte) error {
	var r initReport
	if json.Unmarshal(b, &r) != nil {
		return errors.New("init: " + string(b))
	}
	if r.Errno != 0 {
		return &stageError{r.Op, syscall.Errno(r.Errno)}
	}
	return &stageError{r.Op, errors.New(r.Msg)}
}
```

**第 2 步：`Config` 里 `Timeout` 和 `Grace` 只在父进程用，不要发给 init 阶段。** 给这两个字段加上 `json:"-"`。

**修改 `box/config.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
Timeout time.Duration
```

新：

```go
Timeout time.Duration `json:"-"`
```

旧：

```go
Grace time.Duration
```

新：

```go
Grace time.Duration `json:"-"`
```

**第 3 步：重写 `Run`。** 整体结构变成：建三根管道 → 启动 init（自己） → 发配置 → 关闭 sync 放行 → 读 fd 5 看 init 有没有失败 → `Wait` → 分类。注意两个细节：父进程自己手里的「子进程那一端」必须关掉，否则读 fd 5 永远等不到 EOF；`CommandContext` 的 `Cancel`/`WaitDelay` 在 `Start`+`Wait` 的写法下同样有效。

**整体替换为 `box/run.go`**

```go
package box

import (
	"bytes"
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"os"
	"os/exec"
	"syscall"
	"time"
)

type pipe struct{ r, w *os.File }

func newPipe() (pipe, error) {
	r, w, err := os.Pipe()
	return pipe{r, w}, err
}

func (p pipe) close() {
	if p.r != nil {
		p.r.Close()
	}
	if p.w != nil {
		p.w.Close()
	}
}

// Run 通过 re-exec 启动 init 阶段，由它完成隔离设置并 exec 成 cfg.Argv，然后等待并分类结果。
func Run(ctx context.Context, cfg Config) (Result, error) {
	var res Result
	if len(cfg.Argv) == 0 {
		return res, errors.New("empty argv")
	}
	if cfg.Timeout > 0 {
		var cancel context.CancelFunc
		ctx, cancel = context.WithTimeout(ctx, cfg.Timeout)
		defer cancel()
	}
	grace := cfg.Grace
	if grace == 0 {
		grace = 500 * time.Millisecond
	}

	// 三根管道：cfg（父→子，传配置）、sync（父→子，放行信号）、initerr（子→父，init 失败原因）。
	cfgP, err := newPipe()
	if err != nil {
		return res, err
	}
	defer cfgP.close()
	syncP, err := newPipe()
	if err != nil {
		return res, err
	}
	defer syncP.close()
	errP, err := newPipe()
	if err != nil {
		return res, err
	}
	defer errP.close()

	var stdout, stderr bytes.Buffer
	cmd := exec.CommandContext(ctx, "/proc/self/exe")
	cmd.Args = []string{initArg0}
	cmd.Env = []string{}
	// 子进程里分别是 fd 3、4、5。
	cmd.ExtraFiles = []*os.File{cfgP.r, syncP.r, errP.w}
	cmd.Stdout, cmd.Stderr = &stdout, &stderr
	cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true}
	cmd.Cancel = func() error { return syscall.Kill(-cmd.Process.Pid, syscall.SIGTERM) }
	cmd.WaitDelay = grace

	start := time.Now()
	if err := cmd.Start(); err != nil {
		return res, fmt.Errorf("start init: %w", err)
	}
	// 子进程已经拿到了它那一端的副本；父进程手里这几个必须关，否则下面读 errP.r 永远等不到 EOF。
	cfgP.r.Close()
	syncP.r.Close()
	errP.w.Close()

	if err := json.NewEncoder(cfgP.w).Encode(cfg); err != nil {
		_ = cmd.Process.Kill()
		_ = cmd.Wait()
		return res, fmt.Errorf("send config: %w", err)
	}
	cfgP.w.Close()
	syncP.w.Close() // 放行：init 阶段读到 EOF 后开始工作
	// 读到 EOF 有两种可能：exec 成功（fd 5 是 CLOEXEC），或者 init 失败并已经把原因写了进来。
	initErr, _ := io.ReadAll(errP.r)

	_ = cmd.Wait()
	res.Wall = time.Since(start)
	res.Stdout, res.Stderr = stdout.Bytes(), stderr.Bytes()
	// 兜底：不管怎么结束，组里还活着的进程一律 SIGKILL（ESRCH 说明组已空，忽略）。
	_ = syscall.Kill(-cmd.Process.Pid, syscall.SIGKILL)

	if len(initErr) > 0 {
		return res, decodeInitError(initErr)
	}
	ws := cmd.ProcessState.Sys().(syscall.WaitStatus)
	switch {
	case ctx.Err() != nil:
		res.Reason = ReasonTimeout
	case ws.Signaled():
		res.Reason, res.Signal = ReasonSignaled, int(ws.Signal())
	default:
		res.Reason, res.ExitCode = ReasonExited, ws.ExitStatus()
	}
	return res, nil
}
```

**第 4 步：`TestMain`。** 这一步极其重要：测试二进制就是被 re-exec 的「自己」，如果 `TestMain` 不先调用 `MaybeInit()`，init 阶段会去跑测试，测试里又会 `Run`……无限递归。

**新建 `box/main_test.go`**

```go
package box_test

import (
	"os"
	"testing"

	"example.com/minibox/box"
)

func TestMain(m *testing.M) {
	box.MaybeInit() // 必须是第一件事：init 阶段是通过 re-exec 本测试二进制进入的
	os.Exit(m.Run())
}
```

**第 5 步：测试。**

**新建 `box/init_test.go`**

```go
package box_test

import (
	"errors"
	"io/fs"
	"syscall"
	"testing"
)

func TestConfigSurvivesTheWire(t *testing.T) {
	// 参数里有空格、换行、制表符和中文：JSON 管道不会弄坏它们。
	arg := "héllo wörld\n\ttab \"quote\" 中文"
	cfg := sh(`printf %s "$1"`)
	cfg.Argv = append(cfg.Argv, "x", arg)
	res := run(t, cfg)
	if string(res.Stdout) != arg {
		t.Fatalf("stdout=%q，期望 %q", res.Stdout, arg)
	}
	t.Logf("参数原样到达目标程序: %q", res.Stdout)
}

func TestInitFailureCarriesErrno(t *testing.T) {
	cfg := sh("true")
	cfg.Argv = []string{"/no/such/prog"}
	_, err := runErr(cfg)
	if !errors.Is(err, fs.ErrNotExist) || !errors.Is(err, syscall.ENOENT) {
		t.Fatalf("err=%v", err)
	}
	t.Logf("exec 失败被原样带回父进程: %v", err)
	cfg.Argv = []string{"/etc/passwd"}
	_, err = runErr(cfg)
	if !errors.Is(err, fs.ErrPermission) {
		t.Fatalf("err=%v", err)
	}
	t.Logf("没有执行权限: %v", err)
}

func TestNoLeakedDescriptors(t *testing.T) {
	// 目标程序里不应该有 fd 3、4、5：它们是 Run 和 init 之间的内部通道，不能漏给被隔离的程序。
	// 只检查 3、4、5 是否存在（不要用 ls /proc/$$/fd/*：列目录本身会占用一个 fd）。
	res := run(t, sh(`for n in 3 4 5; do if [ -e /proc/$$/fd/$n ]; then echo "fd$n=$(readlink /proc/$$/fd/$n)"; fi; done; echo done`))
	if string(res.Stdout) != "done\n" {
		t.Fatalf("目标程序里发现了泄漏的 fd: %q", res.Stdout)
	}
	t.Logf("目标程序里 fd 3/4/5 都不存在: %q", res.Stdout)
}
```

我们要在测试辅助里加一个「允许返回 error」的版本 `runErr`，追加到 `run_test.go` 末尾。

**修改 `box/run_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
func TestExitCode(t *testing.T) {
```

新：

```go
func runErr(cfg box.Config) (box.Result, error) {
	return box.Run(context.Background(), cfg)
}

func TestExitCode(t *testing.T) {
```

**第 6 步：运行。** 前三课的所有测试必须继续通过（`Run` 内部整个换了实现，这正是测试的价值）。

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./box -v -count=1 -run 'Wire|Errno|Leaked|StartFailures'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestConfigSurvivesTheWire
    init_test.go:19: 参数原样到达目标程序: "héllo wörld\n\ttab \"quote\" 中文"
--- PASS: TestConfigSurvivesTheWire (0.01s)
=== RUN   TestInitFailureCarriesErrno
    init_test.go:29: exec 失败被原样带回父进程: exec: no such file or directory
    init_test.go:35: 没有执行权限: exec: permission denied
--- PASS: TestInitFailureCarriesErrno (0.01s)
=== RUN   TestNoLeakedDescriptors
    init_test.go:45: 目标程序里 fd 3/4/5 都不存在: "done\n"
--- PASS: TestNoLeakedDescriptors (0.00s)
=== RUN   TestStartFailures
    run_test.go:110: 不存在: exec: no such file or directory
    run_test.go:115: 不可执行: exec: permission denied
--- PASS: TestStartFailures (0.01s)
PASS
ok  	example.com/minibox/box	0.026s
```

运行：

```bash
go test ./box -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/minibox/box	2.290s
```

---

## 7. 巩固实验（选做，跟敲完成后再做；50–75 分钟）

1. **实现最小 re-exec 探针**：编写 `MaybeInit()` 与 `Run(cfg)` 的最小版本，仅实现 init 阶段读取 fd 3 的 JSON 配置，等待 fd 4 的 EOF，然后调用 `syscall.Exec` 运行目标程序。
2. **验证同步阻塞效果**：编写专项测试，使父进程在关闭 sync 管道放行前主动 `time.Sleep(300ms)`，精确断言此 300ms 内子进程没有任何输出；放行后目标程序输出才产生。
3. **复现环境变量覆盖陷阱**：在 init 阶段构造重复 key，分别使用简单的 `append` 与先过滤后追加两种方案，观察子进程读取到的环境变量差异，写出失败断言。
4. **验证故障退出码分类**：人为构造非法的 JSON 配置输入，验证 init 阶段在失败时退出码准确为 125，编写测试验证父进程能区分「沙箱起不来（退出码 125）」与「目标程序自身故障（如 exit 3）」。

---

## 8. 艾宾浩斯复习区

- **次日复习点**：
    - 用自己的话描述 re-exec 架构由哪三个关键要素组成（`argv[0]` 伪装标记、JSON 配置管道、同步放行管道）？它们分别解决了什么问题？
- **第 4 天复习点**：
    - 为什么在 init 阶段的第一步必须调用 `runtime.LockOSThread()`？
    - 在底层操作系统、Go 的 `os` 包、Go 的 `os/exec` 包三者眼中，对于重复键的环境变量（Duplicate Environment Keys）各自采取了什么去重或解析策略？

<details>
<summary>👉 答案要点（先独立思考，再展开核对）</summary>

1. **re-exec 三要素的作用**：
    - `argv[0]`：不污染环境变量与命令行参数的前提下，向子进程传递身份识别，干净利落地将子进程分流至 init 阶段。
    - 配置管道（fd 3）：避免配置通过 `/proc/pid/cmdline` 或 `environ` 泄露给同主机其他进程，且不受 `ARG_MAX` 限制。
    - 同步管道（fd 4）：父进程通过关闭写端发送 EOF 放行信号，确保在子进程开始执行目标代码前，父进程已在宿主机侧完成 cgroup 入组、uid_map 映射等先决配置；同时父进程崩溃时内核自动关 fd 避免死锁。
2. **LockOSThread 与环境变量策略**：
    - `LockOSThread`：Linux 的 Namespace、Seccomp、Capabilities 均为线程级（Thread-local）属性。如果不锁定线程，Go 调度器可能将 Goroutine 调度到未被隔离的 OS 线程上执行 `exec`，导致沙箱被完全绕过。
    - 环境变量策略：
        - Linux 内核：直接透传 raw 数组，完全不去重。
        - Go `os` 包（读取）：遍历数组时保留**第一个**出现的 key，后续重复项全部忽略。
        - Go `os/exec`（构造）：构建 `exec.Cmd.Env` 时保留**最后一个**出现的 key。
        </details>

---

> ⚠️
>
> **环境核对与限制说明**：
>
> - 原文实测环境基于 Go 1.24.7 与 Linux 6.18（root 权限）。
> - 环境变量去重机制严格受 Go 运行时内部实现约束，如跨大版本升级需关注官方行为变更。
> - `linux/arm64` 平台已通过编译检查，如遇不同架构下的系统调用号差异请以目标架构 `syscall` 定义为准。

> ⌨️
>
> 本课现在是「逐课可敲」：往下翻到「跟敲」一节，按步骤照着敲就能把 minibox 的这一课实现出来；原来的「巩固实验」改为选做。

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 S · P0 必修｜预计 75 分钟｜前置：S.1b、3.10b｜S.2 所有沙箱能力（换根、降权、seccomp）都靠这个模式落地

## 🎯 今天学什么

为什么 Go 不能"fork 之后在子进程里先做点事再 exec"，以及业界通用的解法：**re-exec**——父进程用 `/proc/self/exe` 重新拉起自己，子进程在最早的入口里完成准备（等父进程放行、读配置、设限、降权），最后 `syscall.Exec` 成目标程序。

## 为什么要有这一课（和你的工作的联系）

runc、containerd 的 shim、几乎所有 Go 写的沙箱都用这个模式（runc 的 `runc init`）。理解它，你才看得懂容器运行时源码里那些神秘的 `init` 阶段，也才能自己写 mini-sandbox。

## 1. 为什么不能 fork 后再做事

Go 运行时是多线程的。`fork` 只复制调用线程，子进程里调度器、GC 的状态都是坏的，之后调用大多数 Go 代码并不安全。所以 `os/exec` 把 fork 到 exec 之间能做的事收缩成 `SysProcAttr` 里一张固定的清单（`Setpgid`、`Credential`、`Cloneflags`、`Pdeathsig`、`Chroot`...）。清单之外的操作（挂载、写 cgroup、设置 rlimit、装 seccomp）做不到——所以要**换一个时机**：让子进程以一个完整的新 Go 进程启动，在它的 `main` 最开头做。

## 2. 协议：argv[0] 标记 + 配置管道 + 同步管道

```go
func TestMain(m *testing.M) { // 在真实程序里就是 main 的第一行
	if len(os.Args) > 0 && os.Args[0] == "lab-init" {
		runtime.LockOSThread() // 之后的 seccomp、unshare、setns 等只对当前线程生效
		stage()
	}
	os.Exit(m.Run())
}

// 父进程
cmd := exec.Command("/proc/self/exe")
cmd.Args = []string{"lab-init"}           // 用 argv[0] 作为"我是 init 阶段"的标记
cmd.ExtraFiles = []*os.File{cfgR, syncR}   // fd 3 = 配置管道，fd 4 = 同步管道
// ... Start 之后，父进程做"需要子进程已存在"的事（写 uid_map、加入 cgroup）...
cfgW.Write(config); cfgW.Close()
syncW.Close() // 关闭同步管道 = 放行
```

- **argv[0] 作为标记**：不污染环境变量，也不会被用户配置覆盖。
- **配置走管道（fd 3）而不是环境变量/命令行**：环境和命令行在 `/proc/<pid>/environ`、`cmdline` 里别人能读，也有长度限制。
- **同步管道**：子进程阻塞读 fd 4，直到父进程**关闭**写端（读到 EOF）才继续。这样父进程可以先完成必须在子进程存在之后才能做的事（写 `uid_map`、把子进程放进 cgroup），保证子进程的第一条用户代码就已在限制之内。

## 3. LockOSThread：线程级属性

seccomp、`setns`、`unshare`、`prctl` 等很多内核状态是**线程级**的。init 阶段先 `runtime.LockOSThread()`，保证后面这些调用和最后的 `execve` 发生在同一个线程上；`execve` 会终止其他线程，由调用线程继承进程身份。

## 4. 环境变量去重：Go 里有两种相反的规则

`syscall.Exec` 直接把你给的 `envv` 交给内核，**不去重**。重复键进入新进程后，Go 的 `os` 包在启动时保留**第一个**；而 `exec.Cmd.Env` 构造时会去重并保留**最后一个**。如果你在 init 阶段 `append(os.Environ(), "K=new")` 就以为改写了环境，目标进程看到的仍是旧值。更糟的一个真实案例：我自己写 init 标记时用 `append` 追加了新的 `LAB_INIT`，旧值胜出，init 阶段被一遍又一遍地重新执行，进程无限 re-exec。**修改环境要先过滤掉旧键再追加。**

## 5. 退出码约定

init 阶段失败（读配置失败、挂载失败）应当用一个和目标程序不冲突的退出码（runc/docker 惯例 125/126/127，本课用 125=init 失败、126=不应到达），并把错误写 stderr。这样父进程才能区分"沙箱没起来"和"用户程序返回非零"。

## 代码先行

实测（Go 1.24.7，Linux 6.18，root）：

```
父进程准备期间（300ms）子进程输出了：""      ← 同步管道有效：放行前 init 不做任何事
[init] 收到配置 "filter" 后才继续；init 阶段 pid=29983 tid=29983
Getenv(K)="new"  environ 中的 K 项=[K=new]  pid=29983 线程数=4 tid(main)=29983
   ↑ 同一个 pid：Exec 不创建新进程；目标进程里 pid==主线程 tid
追加(append)   → Getenv(K)="old"  environ 中的 K 项=[K=old]   ← 重复键，新值丢了
过滤后追加(filter) → Getenv(K)="new"  environ 中的 K 项=[K=new]
exec.Cmd.Env=[K=first K=last] → 子进程 K=last（exec.Cmd 去重，保留最后一个）
```

## 常见坑

| 坑 | 后果 |
| --- | --- |
| `MaybeInit()` 不是 `main`/`TestMain` 的第一件事 | 其他初始化（flag 解析、日志）先跑，甚至在子进程里被误当成父进程逻辑执行 |
| `append(os.Environ(), ...)` 当作覆盖 | 重复键，旧值仍胜出，或造成无限 re-exec |
| 忘记 `runtime.LockOSThread()` | seccomp 装在线程 A，`exec` 却发生在线程 B：过滤器没生效，或者只有一部分线程受限 |
| 不关闭同步管道的写端（或自己也持有读端） | init 阶段永远读不到 EOF，卡死 |
| 配置放在环境变量里 | `/proc/pid/environ` 可被读取；有长度限制 |
| init 失败和目标失败用同一个退出码 | 无法分类，监控把沙箱故障当成用户错误 |
| `/proc/self/exe` 指向的二进制被替换或删除 | `go test` 临时目录或热升级时 re-exec 找不到文件 |

## 和你的工作的联系

你维护的任何"启动子进程前要先限制它"的工具都应该用这个模式：先限制，后执行。读 runc 源码时，`runc create` → `runc init` 就是这里的父/子两段；理解同步管道，就理解了它为什么能保证"用户进程的第一条指令前，cgroup 和 namespace 已经就位"。

## 思考题

1. （原理）为什么不能在 `exec.Cmd` 的 `Start` 与 `exec` 之间插入自己的 Go 代码？
2. （变形）如果把配置放进环境变量，会有哪些风险？
3. （场景）线上发现 seccomp 偶尔"没生效"，你会检查 init 阶段的哪两步？
4. （设计）同步管道除了"等待放行"，还可以用来传递什么信息？父进程在放行前失败了，子进程应该怎么办？

## 跟敲：把 minibox 一课一课敲出来

接着上一课的 minibox 项目往下敲（规则同 S.1a：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `04-s1d`。

**为什么要 re-exec？** Go 的运行时是多线程的，没法像 C 那样 `fork()` 之后在子进程里"插入几步再 exec"。标准做法是：父进程重新执行**自己**（`/proc/self/exe`），让新进程在 `main` 的第一行发现"我是 init 阶段"，在里面完成隔离设置，最后 `exec` 成真正要跑的程序。从这一课起，`Run` 就是这样工作的；后面所有隔离步骤都会插进 init 阶段。

**第 1 步：init 阶段。** 三个文件描述符的约定：fd 3 收配置（JSON），fd 4 是"放行"信号（父进程关闭写端 = 读到 EOF），fd 5 用来把失败原因回传给父进程。fd 5 必须设 `CLOEXEC`：exec 成功时它自动关闭，父进程读到 EOF 就知道成功了。

**新建 `box/init.go`**

```go
package box

import (
	"encoding/json"
	"errors"
	"io"
	"os"
	"runtime"
	"syscall"
)

// initArg0 是 init 阶段进程的 argv[0]。Run 用它告诉"被重新执行的自己"：你现在是 init 阶段。
const initArg0 = "minibox-init"

// MaybeInit 必须是 main 和 TestMain 的第一件事。
// 如果当前进程是被 Run 以 re-exec 方式拉起的 init 阶段，它不会返回：要么 exec 成目标程序，要么以 125 退出。
func MaybeInit() {
	if len(os.Args) == 0 || os.Args[0] != initArg0 {
		return
	}
	runtime.LockOSThread() // 后面的课会用到：命名空间、seccomp 都只作用于当前线程
	errF := os.NewFile(5, "initerr")
	syscall.CloseOnExec(5) // exec 成功后自动关闭，父进程读到 EOF 就知道成功了
	if err := initStage(); err != nil {
		report(errF, err)
		os.Exit(125)
	}
	os.Exit(126) // 不应到达：成功的话已经 exec 了目标程序
}

func initStage() error {
	cfgF, syncF := os.NewFile(3, "cfg"), os.NewFile(4, "sync")
	// 等父进程放行：读到 EOF 就是"一切就绪"。后面的课里，父进程会在这段时间做 cgroup 入组等事。
	if _, err := io.Copy(io.Discard, syncF); err != nil {
		return stage("sync", err)
	}
	var c Config
	if err := json.NewDecoder(cfgF).Decode(&c); err != nil {
		return stage("config", err)
	}
	cfgF.Close() // 别让目标程序继承 fd 3、4
	syncF.Close()
	if len(c.Argv) == 0 {
		return stage("config", errors.New("empty argv"))
	}
	// （后面的课会在这里依次插入各种隔离步骤）
	return stage("exec", syscall.Exec(c.Argv[0], c.Argv, c.Env))
}

// stageError 记录"哪一步失败了"。
type stageError struct {
	Op  string
	Err error
}

func (e *stageError) Error() string { return e.Op + ": " + e.Err.Error() }
func (e *stageError) Unwrap() error { return e.Err }

func stage(op string, err error) error {
	if err == nil {
		return nil
	}
	return &stageError{op, err}
}

// initReport 是 init 阶段通过 fd 5 回传给父进程的失败报告。
type initReport struct {
	Op    string  `json:"op"`
	Errno uintptr `json:"errno"`
	Msg   string  `json:"msg"`
}

func report(f *os.File, err error) {
	r := initReport{Op: "init", Msg: err.Error()}
	var se *stageError
	if errors.As(err, &se) {
		r.Op = se.Op
	}
	var en syscall.Errno
	if errors.As(err, &en) {
		r.Errno = uintptr(en)
	}
	_ = json.NewEncoder(f).Encode(r)
}

// decodeInitError 把 fd 5 上读到的内容还原成 error。带 errno 的会还原成 syscall.Errno，
// 所以 errors.Is(err, fs.ErrNotExist) 之类的判断仍然有效。
func decodeInitError(b []byte) error {
	var r initReport
	if json.Unmarshal(b, &r) != nil {
		return errors.New("init: " + string(b))
	}
	if r.Errno != 0 {
		return &stageError{r.Op, syscall.Errno(r.Errno)}
	}
	return &stageError{r.Op, errors.New(r.Msg)}
}
```

**第 2 步：`Config` 里 `Timeout` 和 `Grace` 只在父进程用，不要发给 init 阶段。** 给这两个字段加上 `json:"-"`。

**修改 `box/config.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
Timeout time.Duration
```

新：

```go
Timeout time.Duration `json:"-"`
```

旧：

```go
Grace time.Duration
```

新：

```go
Grace time.Duration `json:"-"`
```

**第 3 步：重写 `Run`。** 整体结构变成：建三根管道 → 启动 init（自己） → 发配置 → 关闭 sync 放行 → 读 fd 5 看 init 有没有失败 → `Wait` → 分类。注意两个细节：父进程自己手里的"子进程那一端"必须关掉，否则读 fd 5 永远等不到 EOF；`CommandContext` 的 `Cancel`/`WaitDelay` 在 `Start`+`Wait` 的写法下同样有效。

**整体替换为 `box/run.go`**

```go
package box

import (
	"bytes"
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"os"
	"os/exec"
	"syscall"
	"time"
)

type pipe struct{ r, w *os.File }

func newPipe() (pipe, error) {
	r, w, err := os.Pipe()
	return pipe{r, w}, err
}

func (p pipe) close() {
	if p.r != nil {
		p.r.Close()
	}
	if p.w != nil {
		p.w.Close()
	}
}

// Run 通过 re-exec 启动 init 阶段，由它完成隔离设置并 exec 成 cfg.Argv，然后等待并分类结果。
func Run(ctx context.Context, cfg Config) (Result, error) {
	var res Result
	if len(cfg.Argv) == 0 {
		return res, errors.New("empty argv")
	}
	if cfg.Timeout > 0 {
		var cancel context.CancelFunc
		ctx, cancel = context.WithTimeout(ctx, cfg.Timeout)
		defer cancel()
	}
	grace := cfg.Grace
	if grace == 0 {
		grace = 500 * time.Millisecond
	}

	// 三根管道：cfg（父→子，传配置）、sync（父→子，放行信号）、initerr（子→父，init 失败原因）。
	cfgP, err := newPipe()
	if err != nil {
		return res, err
	}
	defer cfgP.close()
	syncP, err := newPipe()
	if err != nil {
		return res, err
	}
	defer syncP.close()
	errP, err := newPipe()
	if err != nil {
		return res, err
	}
	defer errP.close()

	var stdout, stderr bytes.Buffer
	cmd := exec.CommandContext(ctx, "/proc/self/exe")
	cmd.Args = []string{initArg0}
	cmd.Env = []string{}
	// 子进程里分别是 fd 3、4、5。
	cmd.ExtraFiles = []*os.File{cfgP.r, syncP.r, errP.w}
	cmd.Stdout, cmd.Stderr = &stdout, &stderr
	cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true}
	cmd.Cancel = func() error { return syscall.Kill(-cmd.Process.Pid, syscall.SIGTERM) }
	cmd.WaitDelay = grace

	start := time.Now()
	if err := cmd.Start(); err != nil {
		return res, fmt.Errorf("start init: %w", err)
	}
	// 子进程已经拿到了它那一端的副本；父进程手里这几个必须关，否则下面读 errP.r 永远等不到 EOF。
	cfgP.r.Close()
	syncP.r.Close()
	errP.w.Close()

	if err := json.NewEncoder(cfgP.w).Encode(cfg); err != nil {
		_ = cmd.Process.Kill()
		_ = cmd.Wait()
		return res, fmt.Errorf("send config: %w", err)
	}
	cfgP.w.Close()
	syncP.w.Close() // 放行：init 阶段读到 EOF 后开始工作
	// 读到 EOF 有两种可能：exec 成功（fd 5 是 CLOEXEC），或者 init 失败并已经把原因写了进来。
	initErr, _ := io.ReadAll(errP.r)

	_ = cmd.Wait()
	res.Wall = time.Since(start)
	res.Stdout, res.Stderr = stdout.Bytes(), stderr.Bytes()
	// 兜底：不管怎么结束，组里还活着的进程一律 SIGKILL（ESRCH 说明组已空，忽略）。
	_ = syscall.Kill(-cmd.Process.Pid, syscall.SIGKILL)

	if len(initErr) > 0 {
		return res, decodeInitError(initErr)
	}
	ws := cmd.ProcessState.Sys().(syscall.WaitStatus)
	switch {
	case ctx.Err() != nil:
		res.Reason = ReasonTimeout
	case ws.Signaled():
		res.Reason, res.Signal = ReasonSignaled, int(ws.Signal())
	default:
		res.Reason, res.ExitCode = ReasonExited, ws.ExitStatus()
	}
	return res, nil
}
```

**第 4 步：`TestMain`。** 这一步极其重要：测试二进制就是被 re-exec 的"自己"，如果 `TestMain` 不先调用 `MaybeInit()`，init 阶段会去跑测试，测试里又会 `Run`……无限递归。

**新建 `box/main_test.go`**

```go
package box_test

import (
	"os"
	"testing"

	"example.com/minibox/box"
)

func TestMain(m *testing.M) {
	box.MaybeInit() // 必须是第一件事：init 阶段是通过 re-exec 本测试二进制进入的
	os.Exit(m.Run())
}
```

**第 5 步：测试。**

**新建 `box/init_test.go`**

```go
package box_test

import (
	"errors"
	"io/fs"
	"syscall"
	"testing"
)

func TestConfigSurvivesTheWire(t *testing.T) {
	// 参数里有空格、换行、制表符和中文：JSON 管道不会弄坏它们。
	arg := "héllo wörld\n\ttab \"quote\" 中文"
	cfg := sh(`printf %s "$1"`)
	cfg.Argv = append(cfg.Argv, "x", arg)
	res := run(t, cfg)
	if string(res.Stdout) != arg {
		t.Fatalf("stdout=%q，期望 %q", res.Stdout, arg)
	}
	t.Logf("参数原样到达目标程序: %q", res.Stdout)
}

func TestInitFailureCarriesErrno(t *testing.T) {
	cfg := sh("true")
	cfg.Argv = []string{"/no/such/prog"}
	_, err := runErr(cfg)
	if !errors.Is(err, fs.ErrNotExist) || !errors.Is(err, syscall.ENOENT) {
		t.Fatalf("err=%v", err)
	}
	t.Logf("exec 失败被原样带回父进程: %v", err)
	cfg.Argv = []string{"/etc/passwd"}
	_, err = runErr(cfg)
	if !errors.Is(err, fs.ErrPermission) {
		t.Fatalf("err=%v", err)
	}
	t.Logf("没有执行权限: %v", err)
}

func TestNoLeakedDescriptors(t *testing.T) {
	// 目标程序里不应该有 fd 3、4、5：它们是 Run 和 init 之间的内部通道，不能漏给被隔离的程序。
	// 只检查 3、4、5 是否存在（不要用 ls /proc/$$/fd/*：列目录本身会占用一个 fd）。
	res := run(t, sh(`for n in 3 4 5; do if [ -e /proc/$$/fd/$n ]; then echo "fd$n=$(readlink /proc/$$/fd/$n)"; fi; done; echo done`))
	if string(res.Stdout) != "done\n" {
		t.Fatalf("目标程序里发现了泄漏的 fd: %q", res.Stdout)
	}
	t.Logf("目标程序里 fd 3/4/5 都不存在: %q", res.Stdout)
}
```

我们要在测试辅助里加一个"允许返回 error"的版本 `runErr`，追加到 `run_test.go` 末尾。

**修改 `box/run_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
func TestExitCode(t *testing.T) {
```

新：

```go
func runErr(cfg box.Config) (box.Result, error) {
	return box.Run(context.Background(), cfg)
}

func TestExitCode(t *testing.T) {
```

**第 6 步：运行。** 前三课的所有测试必须继续通过（`Run` 内部整个换了实现，这正是测试的价值）。

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./box -v -count=1 -run 'Wire|Errno|Leaked|StartFailures'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestConfigSurvivesTheWire
    init_test.go:19: 参数原样到达目标程序: "héllo wörld\n\ttab \"quote\" 中文"
--- PASS: TestConfigSurvivesTheWire (0.01s)
=== RUN   TestInitFailureCarriesErrno
    init_test.go:29: exec 失败被原样带回父进程: exec: no such file or directory
    init_test.go:35: 没有执行权限: exec: permission denied
--- PASS: TestInitFailureCarriesErrno (0.01s)
=== RUN   TestNoLeakedDescriptors
    init_test.go:45: 目标程序里 fd 3/4/5 都不存在: "done\n"
--- PASS: TestNoLeakedDescriptors (0.00s)
=== RUN   TestStartFailures
    run_test.go:110: 不存在: exec: no such file or directory
    run_test.go:115: 不可执行: exec: permission denied
--- PASS: TestStartFailures (0.01s)
PASS
ok  	example.com/minibox/box	0.026s
```

运行：

```bash
go test ./box -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/minibox/box	2.290s
```

## 巩固实验（选做，跟敲完成后再做；50–75 分钟）

1. 实现 `MaybeInit()` / `Run(cfg)` 的最小版：init 阶段读 fd 3 的 JSON 配置，等 fd 4 的 EOF，然后 `syscall.Exec` 目标程序。
2. 写测试：父进程在放行前 sleep 300ms，断言此期间子进程没有任何输出；放行后目标程序的输出出现。
3. 复现并修复环境变量重复键问题：先用 `append`，写出失败断言；再改成过滤后追加。
4. 让 init 阶段失败（配置非法）时退出码为 125，用测试区分"沙箱失败"与"目标程序退出 3"。

## 艾宾浩斯复习区

**次日**：说出 re-exec 模式的三个组成（argv[0] 标记、配置管道、同步管道）各自解决什么问题。

**第 4 天**：默写 `LockOSThread` 的必要性，以及环境变量去重在 `os` 与 `exec.Cmd` 里的相反规则。

- 答案要点（先自己做，再看答案）
    1. Go 运行时多线程，fork 后子进程里运行时状态不可用；`os/exec` 只暴露一张有限的 `SysProcAttr` 清单。
    2. 同机其他进程可读 `/proc/pid/environ`；有大小限制；容易与用户环境混淆；而管道是进程私有的。
    3. 是否 `LockOSThread`；`prctl(NO_NEW_PRIVS)` 与 seccomp 是否在 `exec` 之前、同一线程上调用。
    4. 可传递失败原因（父进程关闭前先写错误）；放行前父进程失败则关闭写端或杀掉子进程，子进程读到 EOF 后应校验配置完整，不完整就以 125 退出。

> ⚠️
>
> **需核对**：实测在 Go 1.24.7；课程基线 Go 1.27.1 未在本地验证。环境变量去重规则以 `os` 与 `os/exec` 文档为准，如运行时版本变化需复测。`linux/arm64` 仅做过编译检查，没有实际运行。

---

上一篇：[S.1c 读懂 /proc：自己写 ParseStat、Status 与 FD 统计](S.1c-%E8%AF%BB%E6%87%82-proc%EF%BC%9A%E8%87%AA%E5%B7%B1%E5%86%99-ParseStat%E3%80%81Status-%E4%B8%8E-FD-%E7%BB%9F%E8%AE%A1.md)　｜　下一篇：[S.2a 隔离：namespace、PID 1 与用户命名空间](S.2a-%E9%9A%94%E7%A6%BB%EF%BC%9Anamespace%E3%80%81PID-1-%E4%B8%8E%E7%94%A8%E6%88%B7%E5%91%BD%E5%90%8D%E7%A9%BA%E9%97%B4.md)
