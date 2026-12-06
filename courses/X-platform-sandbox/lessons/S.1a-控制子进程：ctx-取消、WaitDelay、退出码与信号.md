# S.1a 控制子进程：ctx 取消、WaitDelay、退出码与信号

> 必修 ｜ 建议 60 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> ⌨️
>
> 本课现在是「逐课可敲」：往下翻到「跟敲」一节，按步骤照着敲就能把 minibox 的这一课实现出来；原来的「巩固实验」改为选做。

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 S · P0 必修｜预计 60 分钟｜这是 mini-sandbox 的地基：先学会"可靠地启动并结束一个不可信子进程"

> 🗺️
>
> **补充阶段 S 怎么学**：S.1（进程）→ S.2（mini-sandbox，含最终验收）→ S.3（Prometheus/OTel）→ S.4（client-go/Controller）。建议位置：S.1–S.2 排在阶段 4（并发正确性，含 4.capstone）之后，S.3–S.4 排在阶段 5（HTTP 与数据库，含 5.capstone）之后；P0 必修先学，P1 进阶可以推迟。每课的"实测输出"都来自真实运行，页末标出了没法验证的部分。

## 🎯 今天学什么

`os/exec` 在"能跑起来"之后的四件事：①用 ctx 取消，并保证 `Run` 真的会返回（`WaitDelay`）；②区分"正常退出码"和"被信号杀死"；③不留僵尸，读管道和 `Wait` 的先后顺序；④环境变量与命令查找的边界。

## 🧱 目标拆解与系统编程基石（为什么 `minibox` 第一课长这样？）

如果只是在本地跑一个确定性的命令，一行 `exec.Command("ls").Run()` 就够了。但沙箱（Sandbox）面对的是**不可信、行为不可控的子进程**：它可能死循环、忽略终止信号、派生后台孙进程占用句柄，或者试图窃取宿主机的敏感凭据。

这一课写出的 `box.Config`、`box.Result` 和 `box.Run`，本质上是在 Go 标准库 `os/exec` 之上封装一层**防御性边界**。每一行配置和分支都对应一个 Linux 系统编程机制。

### 1. 目标拆解：从防线上事故到代码设计

| 沙箱核心诉求 | 线上如果不处理的后果 | 对应的 Linux 系统机制 | `minibox` 代码落点 |
| --- | --- | --- | --- |
| **调用方绝不永久阻塞** | 任务超时后子进程被杀，但 `cmd.Run()` 依然无限期卡死，耗尽 Worker 协程 | 匿名管道（Pipe）的文件描述符继承与写端引用计数 | `cmd.WaitDelay = grace` |
| **优雅退出与强制兜底** | 直接 `SIGKILL` 导致子进程来不及刷盘或清理临时文件；只发 `SIGTERM` 又怕流氓进程忽略信号 | 信号处理（Signal Handling）：`SIGTERM`（可捕获/忽略）与 `SIGKILL`（内核强制终止，不可捕获） | `cmd.Cancel` 发 `SIGTERM` + `WaitDelay` 到期转 `SIGKILL` |
| **精确区分死因** | 把 OOM Kill、超时强杀和用户代码 `exit(1)` 混为一谈，导致平台误报警或错误重试 | `wait4` 系统调用返回的 16 位 `status` 整型位图编码 | 解析 `syscall.WaitStatus` 拆分为 `ReasonTimeout` / `ReasonSignaled` / `ReasonExited` |
| **不泄漏僵尸进程** | 宿主机 PID 资源耗尽（`fork: retry: Resource temporarily unavailable`） | 进程退出状态机（`EXIT_ZOMBIE`）与父进程 `wait` 回收机制 | 始终走完 `cmd.Run()`（内含 `Wait`），绝不只 `Start` 不 `Wait` |
| **宿主环境零泄漏** | 子进程通过 `env` 拿到宿主机的云厂商 AK/SK、数据库密码或内部 Token | `execve(path, argv, envp)` 的环境块传递机制 | `cmd.Env = append([]string{}, cfg.Env...)`（强制非 `nil` 空切片起步） |

---

### 2. 系统编程背景知识补充

#### ① 为什么直接子进程死了，`Run()` 还会卡住？（Pipe EOF 与文件描述符继承）

当设置 `cmd.Stdout = &stdout`（`bytes.Buffer` 不是 `*os.File`）时，Go 标准库在底层做了三件事：

1. 调用 `pipe()` 创建一对内核匿名管道：`pr`（读端）和 `pw`（写端）。
2. `fork()` 出子进程后，通过 `dup2` 把 `pw` 复制到子进程的 `fd 1`（标准输出），随后父进程关闭自己手里的 `pw`。
3. 父进程启动一个后台拷贝 goroutine，持续执行 `io.Copy(&stdout, pr)`，**直到从 `pr` 读到 `EOF`**。

**内核规则**：管道读端 `pr` 只有在**所有指向写端 `pw` 的文件描述符都被关闭**（内核中该管道写端的引用计数归零）时，才会返回 `EOF`。

如果子进程 `sh` 又 `fork()` 出了孙进程 `sleep 3`，根据 Unix `fork` 语义，孙进程默认继承父进程打开的所有文件描述符——包括指向管道写端的 `fd 1`。此时即使 `ctx` 超时把 `sh` 杀死了，只要孙进程 `sleep 3` 还活着且没关闭 `fd 1`，管道写端引用计数依然为 `1`。父进程的拷贝 goroutine 读不到 `EOF`，`cmd.Wait()` 就会一直等下去。

`cmd.WaitDelay` 的作用是：**当子进程本身已经退出，但 I/O 拷贝 goroutine 在宽限期后仍未结束时，Go 主动关闭父进程侧的管道读端 `pr`**，让 `io.Copy` 报错返回，从而解除 `Wait()` 的阻塞。

#### ② 退出码与信号在内核里是怎么存的？（`waitpid` 的 16 位状态字）

为什么 `ExitError.ExitCode()` 在进程被信号杀死时只返回 `-1`，而拿不到具体的信号编号？因为 Unix 进程的结束状态并不是一个简单的整数退出码，而是由内核通过 `wait4`/`waitpid` 系统调用写入的一个 **16 位整型位图（`wstatus`）**：

- **低 7 位（Bits 0–6）**：记录导致进程终止的**信号编号**（Termination Signal）。
    - 如果全为 `0`（`wstatus & 0x7f == 0`），说明进程是调用 `_exit()` 或 `exit()` **正常退出**的（即 `ws.Exited() == true`）。
    - 如果非 `0`（且不是停止状态），说明进程是**被信号杀死**的（即 `ws.Signaled() == true`），这 7 位的值就是信号号（如 `SIGKILL` 为 `9`，`SIGTERM` 为 `15`）。第 7 位（Bit 7）还用来标记是否产生了 `core dump`。
- **高 8 位（Bits 8–15）**：仅当低 7 位为 `0`（正常退出）时有效，记录传给 `exit(code)` 的无符号 8 位整数（范围 `0–255`）。

这也解释了为什么在 Shell 里执行 `exit 255`（或 `exit -1`），内核截取低 8 位存为 `255`，属于正常退出（`Exited() == true, ExitStatus() == 255`）；而被 `kill -9` 杀死时，高 8 位根本没有退出码语义，Go 的 `ExitCode()` 才会统一返回 `-1`。

#### ③ 僵尸进程（Zombie）到底占用了什么？

进程调用 `exit()` 后，它占用的用户态内存、打开的文件描述符都会立刻被内核释放。但内核**不能**立刻销毁进程描述符（Linux 内核中的 `struct task_struct`），因为里面还保存着父进程可能关心的「遗言」：PID、退出状态字（上面说的 16 位 `wstatus`）、以及 CPU/内存资源使用统计（`rusage`，后续课做资源统计时会用到）。

处于这种「死透了但 `task_struct` 还没回收」状态的进程，在 `/proc/<pid>/stat` 中显示为 `Z`（`EXIT_ZOMBIE`）。只有当父进程调用 `wait4` 读取了状态字后，内核才会释放 `task_struct` 并归还 PID。

#### ④ 为什么 `StdoutPipe` 必须「先 Read 完、再 Wait」？

如果使用 `cmd.StdoutPipe()` 自己读管道（而不是交给 `bytes.Buffer`），Go 会把管道读端 `pr` 返回给你，并在 `cmd.Wait()` 内部注册清理逻辑：**一旦调用 `Wait()`，等进程收尸完毕后，Go 会立刻调用 `pr.Close()` 关闭读端**。因此如果先调 `Wait()` 再去 `Read()`，必然拿到 `file already closed`。

#### ⑤ 环境变量是怎么传给子进程的？（`execve` 与 `environ`）

在 Linux 中，启动新程序底层调用的是 `execve(pathname, argv, envp)`。内核本身并没有「默认继承父进程环境变量」的硬性规定，它只接收第三个参数 `envp`（字符串数组指针）。

所谓的「默认继承」，是语言运行时帮我们做的：当 Go 发现 `cmd.Env == nil` 时，会自动调用 `os.Environ()` 读取当前父进程的全局变量 `environ`，原封不动地作为 `envp` 传给 `execve`。而在 `minibox` 中，用 `append([]string{}, cfg.Env...)` 构造一个非 `nil` 切片，就能切断这条默认继承链。

## 为什么要有这一课（和你的工作的联系）

sandbox 平台上每个任务都是同一个动作：启动一个不可信的子进程，并保证它一定结束、结果可被正确分类。常见线上事故正是这几点：`Run` 被孙进程拖住不返回（任务"卡住"）、把被信号杀死当成成功、泄漏僵尸进程、把宿主机环境变量（token）漏进子进程。

## 1. ctx 取消只杀直接子进程，`Wait` 却在等管道

`exec.CommandContext` 超时后默认只对**直接子进程**调用 `Kill`。如果你给 `Stdout` 设了一个不是 `*os.File` 的 Writer（比如 `bytes.Buffer`），Go 会建一个管道并起 goroutine 拷贝数据，`Wait` 要等管道读到 EOF。孙进程继承了管道的写端，只要它活着，管道就不会关，`Run` 就不返回。

`Cmd.WaitDelay` 就是为这个设计的：进程已结束（或被取消）后，最多再等这么久，到时间强制关闭管道让 `Wait` 返回。注意它**不会**杀掉孙进程，只是让你的调用返回——孙进程变成孤儿继续跑，这正是下一课（进程组）要解决的。

```go
ctx, cancel := context.WithTimeout(context.Background(), 200*time.Millisecond)
defer cancel()
cmd := exec.CommandContext(ctx, "sh", "-c", "sleep 3; echo done")
cmd.Stdout = &out // bytes.Buffer：不是 *os.File，所以有拷贝 goroutine
cmd.WaitDelay = 300 * time.Millisecond
err := cmd.Run()
```

## 2. 退出码和信号是两回事

`Wait` 的结果来自内核的 wait status：要么"正常退出 + 退出码"，要么"被信号终止 + 信号号"。`ExitError.ExitCode()` 在被信号杀死时返回 **-1**，所以只看 `ExitCode()` 会把 `kill -9` 和"退出码 255"混在一起。要区分，请取 `ee.Sys().(syscall.WaitStatus)`，用 `Exited()`、`Signaled()`、`Signal()`。

沙箱里这条分类直接决定告警：退出码非零是用户程序的错；被 SIGKILL 杀死可能是超时、OOM 或我们自己杀的——后面 mini-sandbox 会专门用一个 `Reason` 字段把它们分开。

## 3. 僵尸与管道顺序

子进程退出后，在父进程 `Wait` 之前，它的状态是 `Z`（僵尸）：资源已释放，但内核还保留一条退出记录等你来收。`Wait` 之后 `/proc/pid` 才消失。长时间运行的服务如果 `Start` 之后忘了 `Wait`，僵尸会一直累积。

使用 `StdoutPipe` 时，**必须先读完、再 `Wait`**：`Wait` 会关闭管道的读端，先 `Wait` 再 `Read` 会读到 `file already closed`，丢掉输出。

## 4. Env 与命令查找

`cmd.Env == nil` 表示**继承父进程的全部环境**；设置成非 nil 才是"只有这些"。沙箱必须显式给出完整环境，否则宿主机上的 token、凭据会漏进去。

`exec.LookPath` 找不到命令返回 `exec.ErrNotFound`；找到但不可执行是 `fs.ErrPermission`，两种错误要分别处理。

## 5. 先礼后兵：TERM，宽限期，KILL

`cmd.Cancel` 可以自定义"取消时做什么"，配合 `WaitDelay` 就是经典的"先 SIGTERM，宽限期到了还没退就 SIGKILL"：

```go
cmd := exec.CommandContext(ctx, "sh", "-c", "trap '' TERM; sleep 5")
cmd.Cancel = func() error { return cmd.Process.Signal(syscall.SIGTERM) }
cmd.WaitDelay = 300 * time.Millisecond // 宽限期过后 Go 会 Kill
```

## 代码先行

实测（Go 1.24.7，Linux x86-64，root）：

```
WaitDelay=0      Run 耗时=3s     err=signal: killed  ctx.Err=context deadline exceeded
WaitDelay=300ms  Run 耗时=500ms  err=signal: killed  ctx.Err=context deadline exceeded
"exit 3"          err="exit status 3"   ExitCode()=3  Exited=true  Signaled=false
"kill -9 $$"      err="signal: killed"  ExitCode()=-1 Exited=false Signaled=true Signal=killed
"kill -TERM $$"   err="signal: terminated" ExitCode()=-1 Signaled=true Signal=terminated
未 Wait 的已退出子进程 state=Z (Z=僵尸)；Wait 之后 /proc/pid/stat → no such file or directory
先 Wait 后 Read: Wait=nil  Read n=0 err=read |0: file already closed data=""
先读完再 Wait: out="hello\nworld\n" Wait=nil
Env=nil → [abc]（继承了 SECRET_TOKEN）  Env=[FOO=bar] → [][bar]
LookPath 不存在: exec: "no-such-cmd-xyz": executable file not found in $PATH (ErrNotFound=true)
Run /etc/passwd: fork/exec /etc/passwd: permission denied (ErrPermission=true)
忽略 TERM 的进程 + Cancel(TERM) + WaitDelay=300ms：耗时 450ms err=signal: killed
```

第一、二行是关键对比：ctx 只有 200ms，但 `WaitDelay=0` 时调用方被拖了整整 3 秒（孙进程 `sleep 3` 握着管道）。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| `Stdout` 设成 `bytes.Buffer` 却不设 `WaitDelay` | 孙进程握着管道，ctx 超时后 `Run` 仍被拖住 |
| 只用 `ExitCode()` 判断成败 | 被信号杀死返回 -1，容易和"失败"混为一谈，也分不出超时与 OOM |
| `Start` 后不 `Wait` | 僵尸累积 |
| `StdoutPipe` 先 `Wait` 再读 | 输出丢失，报 file already closed |
| `Env` 留空 | 继承宿主全部环境变量，凭据泄漏给不可信程序 |
| 以为 `WaitDelay` 会杀孙进程 | 孙进程变孤儿继续运行（下一课解决） |

## 和你的工作的联系

任何"调用外部命令"的运维工具（巡检脚本、promtool、hadoop CLI 包装）都会遇到同样的问题：超时后返回了但子进程还在、退出码语义被吃掉。平台侧的 sandbox runner 更需要一个明确的结束原因分类，供重试、告警和计费使用。

## 思考题

1. （原理）`WaitDelay` 为 0 时，ctx 已超时、直接子进程也已被杀，为什么 `Run` 仍然不返回？
2. （变形）`kill -9 $$` 与 `exit 255` 的 `err.Error()` 有什么区别？只用 `ExitCode()` 能区分吗？
3. （场景）一个任务"偶尔卡住不结束"，你怎么在不改业务脚本的前提下判断是不是管道被孙进程占着？（提示：`/proc/<pid>/fd`、`lsof`）
4. （设计）为什么沙箱的 `Env` 应该白名单而不是在继承的基础上删除？

## 跟敲：把 minibox 一课一课敲出来

> ⌨️
>
> **怎么用这套课**：在任意空目录（比如 `~/minibox`）里按顺序操作。「新建」＝创建这个文件并粘贴/敲入全部内容；「整体替换」＝用新内容覆盖整个文件；「修改」＝找到「旧」那段（必须与文件里**一字不差**，并且只出现一次），换成「新」那段。每课最后的「运行」命令必须得到所示结果才进入下一课。需要 Go 1.24 或更高，只用标准库，需要 Linux（有 root 或用户命名空间权限）。卡住时可以对照配套参考仓库里对应课的快照目录 `01-s1a`。

从这一课起，你会一课一课把 **minibox** 敲出来。每课结束时目录都能编译、测试都能通过。先建项目：

**新建 `go.mod`**

```go
module example.com/minibox

go 1.24
```

**第 1 步：配置与结果的类型。** 后面的课会不断往 `Config` 里加字段，现在只放最小的几个。

**新建 `box/config.go`**

```go
// Package box 是一个教学用的最小沙箱。从 S.1a 到 S.2capstone，我们一课一课把它长出来。
package box

import "time"

// Config 描述一次运行。后面的课会不断往里加字段。
//
// 小约定：每个字段上面单独写一行注释。这样以后往里插字段时，gofmt 不需要重新对齐其他行。
type Config struct {
	// 要执行的命令，Argv[0] 是可执行文件的路径。
	Argv []string
	// 完整的环境变量；不继承宿主环境。
	Env []string
	// 墙钟超时，0 表示不限。
	Timeout time.Duration
	// 超时后先发 SIGTERM，等多久再 SIGKILL；0 表示用默认的 500ms。
	Grace time.Duration
}

// Reason 是对"为什么结束"的分类，调用方据此决定重试、报错还是告警。
type Reason string

const (
	// 自己退出（含非零退出码）。
	ReasonExited Reason = "exited"
	// 被别人用信号杀死。
	ReasonSignaled Reason = "signaled"
	// 超时，被我们收拾掉。
	ReasonTimeout Reason = "timeout"
)

// Result 是一次运行的结果。
type Result struct {
	// 结束原因。
	Reason Reason
	// Reason == ReasonExited 时有意义。
	ExitCode int
	// Reason == ReasonSignaled 时有意义。
	Signal int
	// 子进程写到标准输出的全部内容。
	Stdout []byte
	// 子进程写到标准错误的全部内容。
	Stderr []byte
	// 从启动到回收的墙钟时间。
	Wall time.Duration
}
```

**第 2 步：`Run`。** 三个要点都在注释里：`Env` 必须是非 nil、取消时先 TERM 后 KILL、用 `WaitStatus` 区分退出码和信号。

**新建 `box/run.go`**

```go
package box

import (
	"bytes"
	"context"
	"errors"
	"fmt"
	"os/exec"
	"syscall"
	"time"
)

// Run 运行 cfg.Argv，等它结束，并把结束原因分类。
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

	var stdout, stderr bytes.Buffer
	cmd := exec.CommandContext(ctx, cfg.Argv[0], cfg.Argv[1:]...)
	// Env 必须非 nil：nil 表示"继承宿主的全部环境变量"。
	cmd.Env = append([]string{}, cfg.Env...)
	cmd.Stdout, cmd.Stderr = &stdout, &stderr
	// 先礼：ctx 结束时发 SIGTERM；后兵：宽限期一过，Go 会 Kill 并强制关闭管道。
	cmd.Cancel = func() error { return cmd.Process.Signal(syscall.SIGTERM) }
	cmd.WaitDelay = grace

	start := time.Now()
	err := cmd.Run()
	res.Wall = time.Since(start)
	res.Stdout, res.Stderr = stdout.Bytes(), stderr.Bytes()

	if cmd.ProcessState == nil { // 根本没启动起来：文件不存在、没有执行权限……
		return res, fmt.Errorf("start %s: %w", cfg.Argv[0], err)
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

**第 3 步：测试。** 每个测试都是一条"断言"，同时用 `t.Logf` 把现象打印出来，方便你对照课文。

**新建 `box/run_test.go`**

```go
package box_test

import (
	"context"
	"errors"
	"io/fs"
	"os/exec"
	"testing"
	"time"

	"example.com/minibox/box"
)

// sh 构造一个 "/bin/sh -c script" 的配置。Env 故意只给 PATH。
func sh(script string) box.Config {
	return box.Config{
		Argv: []string{"/bin/sh", "-c", script},
		Env:  []string{"PATH=/usr/bin:/bin"},
	}
}

func run(t *testing.T, cfg box.Config) box.Result {
	t.Helper()
	res, err := box.Run(context.Background(), cfg)
	if err != nil {
		t.Fatalf("Run: %v", err)
	}
	return res
}

func TestExitCode(t *testing.T) {
	res := run(t, sh("echo hello; echo oops >&2; exit 3"))
	if res.Reason != box.ReasonExited || res.ExitCode != 3 {
		t.Fatalf("reason=%s exit=%d", res.Reason, res.ExitCode)
	}
	if string(res.Stdout) != "hello\n" || string(res.Stderr) != "oops\n" {
		t.Fatalf("stdout=%q stderr=%q", res.Stdout, res.Stderr)
	}
	t.Logf("reason=%s exit=%d stdout=%q stderr=%q", res.Reason, res.ExitCode, res.Stdout, res.Stderr)
}

func TestKilledBySignal(t *testing.T) {
	res := run(t, sh("kill -9 $$"))
	if res.Reason != box.ReasonSignaled || res.Signal != 9 {
		t.Fatalf("reason=%s signal=%d", res.Reason, res.Signal)
	}
	t.Logf("kill -9 → reason=%s signal=%d exit=%d", res.Reason, res.Signal, res.ExitCode)
	// 对照：真正的 "exit 255" 不会被误判成信号
	res = run(t, sh("exit 255"))
	if res.Reason != box.ReasonExited || res.ExitCode != 255 {
		t.Fatalf("reason=%s exit=%d", res.Reason, res.ExitCode)
	}
	t.Logf("exit 255 → reason=%s exit=%d", res.Reason, res.ExitCode)
}

func TestTimeoutTermThenKill(t *testing.T) {
	// 忽略 SIGTERM 的进程：TERM 无效，必须等 Grace 过后被 KILL。
	cfg := sh("trap '' TERM; exec sleep 5")
	cfg.Timeout, cfg.Grace = 200*time.Millisecond, 300*time.Millisecond
	res := run(t, cfg)
	if res.Reason != box.ReasonTimeout {
		t.Fatalf("reason=%s", res.Reason)
	}
	if res.Wall < 450*time.Millisecond || res.Wall > 1500*time.Millisecond {
		t.Fatalf("wall=%v，应约等于 Timeout+Grace=500ms", res.Wall)
	}
	t.Logf("忽略 TERM：reason=%s wall=%v（≈ 200ms 超时 + 300ms 宽限）", res.Reason, res.Wall.Round(10*time.Millisecond))

	// 对照：愿意听 TERM 的进程在超时那一刻就结束了。
	cfg = sh("exec sleep 5")
	cfg.Timeout, cfg.Grace = 200*time.Millisecond, 300*time.Millisecond
	res = run(t, cfg)
	if res.Reason != box.ReasonTimeout || res.Wall > 450*time.Millisecond {
		t.Fatalf("reason=%s wall=%v", res.Reason, res.Wall)
	}
	t.Logf("响应 TERM：reason=%s wall=%v", res.Reason, res.Wall.Round(10*time.Millisecond))
}

func TestGrandchildHoldsPipe(t *testing.T) {
	// 孙进程 sleep 继承了 stdout 管道。没有 WaitDelay 的话，Run 会被它拖住整整 2 秒。
	cfg := sh("sleep 2 & wait")
	cfg.Timeout, cfg.Grace = 200*time.Millisecond, 300*time.Millisecond
	res := run(t, cfg)
	if res.Reason != box.ReasonTimeout || res.Wall > time.Second {
		t.Fatalf("reason=%s wall=%v", res.Reason, res.Wall)
	}
	t.Logf("孙进程握着管道：Run 在 %v 返回（孙进程其实还活着，下一课解决）", res.Wall.Round(10*time.Millisecond))
}

func TestEnvNotInherited(t *testing.T) {
	t.Setenv("SECRET_TOKEN", "hunter2")
	res := run(t, sh(`echo "token=${SECRET_TOKEN:-unset}"`))
	if string(res.Stdout) != "token=unset\n" {
		t.Fatalf("stdout=%q，宿主环境变量泄漏进了子进程", res.Stdout)
	}
	out, _ := exec.Command("/bin/sh", "-c", `echo "token=${SECRET_TOKEN:-unset}"`).Output()
	t.Logf("box.Run → %q；对照：直接 exec.Command 默认继承 → %q", res.Stdout, out)
}

func TestStartFailures(t *testing.T) {
	ctx := context.Background()
	_, err := box.Run(ctx, box.Config{Argv: []string{"/no/such/prog"}})
	if !errors.Is(err, fs.ErrNotExist) {
		t.Fatalf("不存在的程序: %v", err)
	}
	t.Logf("不存在: %v", err)
	_, err = box.Run(ctx, box.Config{Argv: []string{"/etc/passwd"}})
	if !errors.Is(err, fs.ErrPermission) {
		t.Fatalf("不可执行的文件: %v", err)
	}
	t.Logf("不可执行: %v", err)
	if _, err = box.Run(ctx, box.Config{}); err == nil {
		t.Fatal("空 Argv 应该报错")
	}
}
```

**第 4 步：运行。**

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./box -v -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestExitCode
    run_test.go:39: reason=exited exit=3 stdout="hello\n" stderr="oops\n"
--- PASS: TestExitCode (0.00s)
=== RUN   TestKilledBySignal
    run_test.go:47: kill -9 → reason=signaled signal=9 exit=0
    run_test.go:53: exit 255 → reason=exited exit=255
--- PASS: TestKilledBySignal (0.00s)
=== RUN   TestTimeoutTermThenKill
    run_test.go:67: 忽略 TERM：reason=timeout wall=500ms（≈ 200ms 超时 + 300ms 宽限）
    run_test.go:76: 响应 TERM：reason=timeout wall=200ms
--- PASS: TestTimeoutTermThenKill (0.70s)
=== RUN   TestGrandchildHoldsPipe
    run_test.go:87: 孙进程握着管道：Run 在 500ms 返回（孙进程其实还活着，下一课解决）
--- PASS: TestGrandchildHoldsPipe (0.50s)
=== RUN   TestEnvNotInherited
    run_test.go:97: box.Run → "token=unset\n"；对照：直接 exec.Command 默认继承 → "token=hunter2\n"
--- PASS: TestEnvNotInherited (0.00s)
=== RUN   TestStartFailures
    run_test.go:106: 不存在: start /no/such/prog: fork/exec /no/such/prog: no such file or directory
    run_test.go:111: 不可执行: start /etc/passwd: fork/exec /etc/passwd: permission denied
--- PASS: TestStartFailures (0.00s)
PASS
ok  	example.com/minibox/box	1.221s
```

## 巩固实验（选做，跟敲完成后再做；40–60 分钟）

1. 实现 `Run(ctx, argv []string, grace time.Duration) (Result, error)`：`Result` 含 `Reason`（exited/signaled/timeout）、`ExitCode`、`Signal`、`Stdout`、`Stderr`；取消时先 TERM，`grace` 后 KILL。
2. 表驱动测试覆盖：`exit 3`、`kill -9 $$`、`trap '' TERM; sleep 5`（忽略 TERM）、`sleep 3 & wait`（孙进程）、命令不存在、无执行权限。断言 `Reason` 与耗时上限。
3. 循环运行 200 次短命令后，扫描 `/proc` 数出状态为 Z 的子进程，应为 0。

## 艾宾浩斯复习区

**次日**：不看笔记说出"为什么 ctx 超时了 `Run` 还会卡住"以及 `WaitDelay` 的作用边界。

**第 4 天**：默写 `Cancel` + `WaitDelay` 的"先 TERM 后 KILL"配置，并说明被信号杀死时 `ExitCode()` 的返回值。

- 答案要点（先自己做，再看答案）
    1. 孙进程继承了 stdout 管道的写端并且仍然存活，拷贝 goroutine 读不到 EOF，`Wait` 等的是管道而不是进程。
    2. `signal: killed` 与 `exit status 255`；`ExitCode()` 前者是 -1、后者是 255，所以能区分，但无法区分 TERM 还是 KILL，需要 `WaitStatus.Signal()`。
    3. 看 `/proc/<pid>/fd` 里 1 号描述符指向的管道，再用 `ls -l /proc/*/fd | grep 管道号` 找出还持有它的进程。
    4. 白名单不会因为宿主新增了敏感变量而悄悄泄漏。

> ⚠️
>
> **需核对**：以上输出在本机 Go 1.24.7 / Linux 6.18 上实测；课程基线 Go 1.27.1 未在本地验证。`WaitDelay`/`Cancel` 自 Go 1.20 起可用，行为描述请以 pkg.go.dev/os/exec 为准。

---

上一篇：[4.capstone 可取消的有界文件哈希计算器](../../../foundations/go-basics/4-concurrency/4.capstone-%E5%8F%AF%E5%8F%96%E6%B6%88%E7%9A%84%E6%9C%89%E7%95%8C%E6%96%87%E4%BB%B6%E5%93%88%E5%B8%8C%E8%AE%A1%E7%AE%97%E5%99%A8.md)　｜　下一篇：[S.1b 进程组、孤儿与僵尸：把整棵进程树杀干净](S.1b-%E8%BF%9B%E7%A8%8B%E7%BB%84%E3%80%81%E5%AD%A4%E5%84%BF%E4%B8%8E%E5%83%B5%E5%B0%B8%EF%BC%9A%E6%8A%8A%E6%95%B4%E6%A3%B5%E8%BF%9B%E7%A8%8B%E6%A0%91%E6%9D%80%E5%B9%B2%E5%87%80.md)
