# S.2 综合项目：自己动手实现 minibox 与逃逸/限额验收套件

> 必修 ｜ 建议 240 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> ⌨️
>
> 本课现在是「逐课可敲」：往下翻到「跟敲」一节，按步骤照着敲就能把 minibox 的这一课实现出来；原来的「巩固实验」改为选做。

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 S · P0 必修｜预计 240 分钟（可拆成 2–3 次）｜前置：S.1a–S.1d、S.2a、S.2b、S.2e；加固版另需 S.2c、S.2d｜这是整个 S 阶段的主线项目

## 🎯 今天学什么

不看答案，**自己写出一个 mini-sandbox（项目名 minibox）**：给定一个 rootfs 和一条命令，它在隔离环境里运行，并保证 ①逃不出去 ②吃不垮宿主 ③结束了能说清"为什么结束"。然后写一套**验收/逃逸测试**去证明它——测试比实现更重要，因为沙箱的"安全"只存在于你能证明的那部分。

## 为什么要有这一课（和你的工作的联系）

前面每一课都是单点：命名空间、换根、能力、cgroup。真实的沙箱问题是**组合**：顺序错一步就是漏洞。你平台上的沙箱、k8s 的容器运行时，做的就是同一件事。亲手拼一遍，以后读 runc/containerd 的代码、评估沙箱方案、排查"为什么容器能看到宿主文件"都有了真实参照。

## 1. 目标与边界

**要做**：一个 Go 库 `box.Run(ctx, Config) (Result, error)` 和一个命令行 `minibox`。

**不做**：镜像分发、overlayfs、网络出口的 veth/桥接、rootless、多租户调度。

**两个版本**：

- **基础版**（用到 S.1、S.2a/b/e）：命名空间 + pivot_root + 只读根 + cgroup 限额 + 超时/输出上限 + 退出分类。
- **加固版**（再加 S.2c/d）：能力裁剪 + no_new_privs + seccomp + 断网/egress 代理 + mini-init。

## 2. 项目结构

```
minibox/
  box/config.go        // Config 与 Result、Reason 五分类
  box/run_linux.go     // 父进程：建 cgroup、re-exec、入组、发配置、超时与输出上限、分类
  box/init_linux.go    // init 阶段：sethostname → make-rprivate → 换根 → lo → rlimit → 降权 → NNP → seccomp → exec
  box/cgroup.go        // Cgroup 接口，v1 与 v2 两个实现
  box/harden.go        // dropBounding / clearCaps / NNP / seccomp
  box/netns.go         // lo up
  payload/main.go      // 放进 rootfs 的被测程序：每个子命令触发一种行为（mount、ptrace、alloc、spin ...）
  cmd/minibox/main.go  // 命令行
  box/box_test.go      // 验收/逃逸套件
```

## 3. 里程碑（每个里程碑都以"一个测试变绿"结束）

| 里程碑 | 你要做的 | 用到的课 | 变绿的测试 |
| --- | --- | --- | --- |
| M0 骨架 | re-exec 框架 + 配置通过管道传递 + 同步管道 | S.1a、S.1d | 子进程能读到配置并打印 |
| M1 隔离视图 | Cloneflags 建 MNT/PID/UTS/IPC，重挂 /proc | S.2a | PID==1；/proc 里只有自己；宿主 hostname 不变 |
| M2 换根 | make-rprivate → bind → 挂 proc/dev/tmp → pivot_root → 卸载旧根 | S.2b | 看不到宿主 /etc/passwd；/.pivot 不存在；根只读而 /tmp 可写 |
| M3 限额与回收 | cgroup 内存/进程数/CPU；NoFile；超时杀树；输出上限 | S.1b、S.2e | OOM、pids、nr_throttled、超时无残留、输出截断 |
| M4 分类 | Reason 五分类：exited / signaled / timeout / oom / output_limit | S.2e | 每种原因各一个触发用例 |
| M5 加固（加固版） | 丢能力、降权、NNP、seccomp 拒绝清单 | S.2c | mount/ptrace 被拒；setuid 程序不能提权 |
| M6 断网与 init（加固版） | NEWNET + lo；unix 套接字 egress；mini-init | S.2d | 直连失败、代理可用、僵尸 0、退出码透传 |

## 4. 必须遵守的顺序（写错一步就是漏洞）

```go
// init 阶段，严格按这个顺序（参考实现 box/init_linux.go）
io.Copy(io.Discard, syncF)               // 0. 等父进程入组、写完配置后关闭 sync 管道
syscall.Sethostname(...)                  // 1. UTS
syscall.Mount("", "/", "", MS_REC|MS_PRIVATE, "") // 2. 先设 private，否则 mount 会泄漏回宿主
setupRoot(c)                              // 3. bind → proc/dev/tmp/binds → pivot_root → 卸载并删除旧根 → 只读
loUp()                                    // 4. 断网时拉起 lo
syscall.Setrlimit(RLIMIT_NOFILE, ...)     // 5. rlimit
dropBounding()                            // 6. 需要 CAP_SETPCAP：必须在 setuid 之前
Setgroups / Setgid / Setuid               // 7. 降权
clearCaps()                               // 8. 清 effective/permitted/inheritable/ambient
setNoNewPrivs()                           // 9. NNP
applySeccomp()                            // 10. 必须是最后一道，且和 exec 在同一个线程
syscall.Exec(...) 或 runAsInit(...)       // 11. 执行目标
```

父进程一侧同样有顺序：`cmd.Start()` → 把 PID 写入 cgroup → 发配置 → 关闭 sync 管道放行。这样目标程序从第一条指令起就在限额之内。

## 5. 验收/逃逸套件（你要写的东西）

每一条都需要**一个会失败的版本**——你必须证明测试在漏洞存在时确实变红，否则它什么也没证明。参考实现用"故障开关"（Faults）做这件事。

| 类别 | payload 子命令 | 期望 | 对应的故障注入 |
| --- | --- | --- | --- |
| PID 视图 | info | pid==1、ppid==0、/proc 里 1 项 | no-proc（/proc 里 0 项） |
| 挂载逃逸 | ls /.pivot、cat /etc/passwd、proc1root | 看不到宿主内容 | keep-old-root（列出宿主全部目录） |
| 二次 chroot | chroot-escape | 仍只看到 rootfs 内容 | chroot（看到宿主目录） |
| 挂载传播 | 在 shared 宿主上观察外层挂载表 | 前后条目数不变 | no-private（0 → 16 条泄漏） |
| 只读根 | write /x、write /tmp/x | 前者 EROFS，后者成功 | ReadOnly=false |
| 特权操作 | mount、ptrace | EPERM | 关掉能力裁剪或 seccomp |
| 提权 | euid（运行 setuid-root 程序） | euid 保持原值 | NoNewPriv=false |
| 网络 | dial 1.1.1.1:80、listen-lo、unix | 直连 unreachable、回环可用、代理可达 | no-lo（回环 unreachable） |
| 内存 | alloc | 超限 reason=oom；未超限正常退出 | 不设 MemBytes |
| 进程数 | forkbomb | fork 返回 EAGAIN | 不设 PidsMax |
| CPU | spin | cpu.stat 的 nr_throttled 大于 0 | 不设 CPUPct |
| 文件描述符 | openfds | 打开数被 NoFile 限制 | NoFile=0 |
| 超时杀树 | tree、orphan-child | 超时后宿主无残留进程 | 杀进程不杀整棵树 |
| 僵尸回收 | orphans | 400ms 后僵尸数 0 | Init=false（僵尸 5） |
| 输出上限 | flood | reason=output_limit、Truncated、长度等于上限 | OutLimit=0 |
| 退出分类 | exit | exited 且退出码透传 | init 退出码固定为 0 |

## 代码先行

参考实现的整套验收（Go 1.24.7，Linux 6.18，root，cgroup v1 混合模式）全部通过，约 8.8 秒。关键输出摘录：

```
TestNS_PIDandProc            换根 + 新 /proc: pid=1 ppid=0 ... proc 里的进程数=1  CapEff=0 NoNewPrivs=1 Seccomp=2
TestRoot_ChrootVsPivot       chroot（保留 CAP_SYS_CHROOT）→ 看到宿主目录；pivot_root → 仍是 [bin dev etc proc tmp]
TestRoot_OldRootLeft         故障 keep-old-root: ls /.pivot 列出宿主全部目录；正确版本: no such file or directory
TestRoot_ReadOnly            写 /x → read-only file system；写 /tmp/x → 成功
TestHarden_Matrix            四种组合下 mount/ptrace 的 EPERM 分布（见 S.2c）
TestNet_Matrix               NetNone 直连 1.1.1.1 → network is unreachable；回环自连 pong；故障 no-lo → unreachable
TestNet_EgressProxy          example.com → ALLOW；evil.test → DENY；绕过代理失败；只读绑定目录不可写
TestLimit_Memory             32MiB 触碰 100MiB → reason=oom signal=9 oom_kills=1；触碰 10MiB 正常
TestLimit_Pids               pids.max=16 → 第 6 个子进程 EAGAIN；无限制 60 个全成功
TestLimit_TimeoutKillsTree   超时后宿主残留 payload 进程=0（有无 cgroup 都是 0）
TestLimit_Output             flood 200MiB，上限 1MiB → reason=output_limit truncated=true len=1048576
TestInit_ZombieReaping       无 init 僵尸=5；mini-init 僵尸=0
TestExit_Classification      exit 3 → exited code=3；(mini-init) exit 7 → exited code=7
PASS  ok  example.com/minibox/box  8.830s
```

命令行用法（假设 rootfs 目录里已放好 /bin/payload）：

```bash
go build -o minibox ./cmd/minibox
./minibox -rootfs /path/to/rootfs -mem 32 -pids 16 -cpu 50 -timeout 5s -- /bin/payload alloc 100
# 终端最后一行类似： [minibox] reason=oom exit=0 signal=9 wall=226ms oom_kills=1
```

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 只写"能跑通"的测试，不写"逃逸会被拦住"的测试 | 漏洞和功能同样"都通过"，你不知道隔离是否真的存在 |
| 验收测试没有故障注入对照 | 测试可能一直是绿的，哪怕隔离早就坏了 |
| 把 CPU 百分比当断言 | 虚拟机的 vCPU 配额让百分比失去区分度，应断言 cpu.stat 的 nr_throttled |
| 断言精确的"第几个 fork 失败" | Go 运行时线程也计入 pids.max，不同环境数字不同；断言"出现 EAGAIN" |
| init 阶段顺序错 | 丢能力放在 setuid 之后会失败；seccomp 放在 exec 之前的别的线程上会不生效 |
| 测试不隔离宿主状态 | 挂载泄漏测试必须在单独的 mount namespace 里跑，否则污染你的开发机 |
| 在宿主上直接以普通用户跑特权测试 | mount、cgroup 都需要 root；没有 root 时应当 Skip 并写明原因，而不是静默通过 |
| 把 minibox 当生产隔离 | 它没有覆盖镜像、符号链接竞态、内核漏洞、侧信道，真实场景选 gVisor、Firecracker、Kata |

## 和你的工作的联系

做完之后，你对"某个沙箱方案到底隔离了什么、没隔离什么"会有一套自己的检查表：上面的验收表就是它。评审任何沙箱/容器方案时，把这 16 行当作提问清单：对方能不能逐条给出证据？

## 思考题

1. （原理）为什么说"测试的故障注入对照"比测试本身更重要？
2. （变形）如果沙箱要运行多个互不信任的租户，你的验收表还缺哪几类？
3. （场景）线上有人报告"沙箱里的程序读到了宿主文件"。你按什么顺序用这套验收表复现和定位？
4. （设计）把拒绝清单换成允许清单，验收表要增加哪些用例来防止误杀合法程序？

## 跟敲：把 minibox 一课一课敲出来

接着上一课的 minibox 项目往下敲（规则同 S.1a：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `10-s2capstone`。

**第 1 步：把"最严配置"收成一个函数。** 前面九课你在 `Config` 里一项一项加了防护，调用方每次都要自己把它们全部打开，漏一项就是一个洞。把推荐配置固定成 `Strict()`，调用方只需要补上 `Rootfs` 和 `Argv`，再按需放宽。这和第 2 课的"故障开关"是同一个思路的反面：**默认安全，放宽要显式**。

**新建 `box/profile.go`**

```go
package box

import "time"

// Strict 返回我们推荐的最严配置：降权到 nobody、丢光能力、no_new_privs、seccomp、
// 没有网络、根只读、有 cgroup 限额、有 mini-init。调用方只需要补上 Rootfs 和 Argv。
func Strict() Config {
	return Config{
		ReadOnly:  true,
		Hostname:  "minibox",
		UID:       65534,
		GID:       65534,
		NetNone:   true,
		Init:      true,
		DropCaps:  true,
		NoNewPriv: true,
		Seccomp:   true,
		MemBytes:  256 << 20,
		PidsMax:   64,
		CPUPct:    100,
		NoFile:    256,
		Timeout:   30 * time.Second,
		OutLimit:  1 << 20,
		Env:       []string{"PATH=/bin", "HOME=/tmp"},
	}
}
```

**第 2 步：命令行。** 约定：沙箱里程序的退出码原样带出；我们自己判定的结束原因用另外几个码，和 `timeout(1)`、shell 的信号约定对齐——超时 124、OOM 137（= 128+SIGKILL）、输出超限 153（= 128+SIGXFSZ，"文件过大"）、被别的信号杀死是 128+信号号，`minibox` 自己出错是 125。`run` 与 `exitCode` 单独拆成函数，是为了能在测试里直接调用。

**新建 `cmd/minibox/main.go`**

```go
// minibox 在一个隔离的沙箱里运行一条命令。必须以 root 运行。
//
// 用法：minibox [选项] -rootfs DIR 命令 [参数...]
package main

import (
	"context"
	"flag"
	"fmt"
	"io"
	"os"
	"strings"
	"syscall"
	"time"

	"example.com/minibox/box"
)

func main() {
	box.MaybeInit() // 必须是第一件事：沙箱的 init 阶段是 re-exec 本程序进来的
	os.Exit(run(os.Args[1:], os.Stdout, os.Stderr))
}

// binds 实现 flag.Value，让 -bind 可以重复出现：-bind /host/dir:/sandbox/dir
type binds map[string]string

func (b binds) String() string { return fmt.Sprint(map[string]string(b)) }
func (b binds) Set(v string) error {
	host, in, ok := strings.Cut(v, ":")
	if !ok || host == "" || in == "" {
		return fmt.Errorf("格式应为 宿主路径:沙箱路径，得到 %q", v)
	}
	b[host] = in
	return nil
}

// envList 实现 flag.Value，让 -env 可以重复出现。
type envList []string

func (e *envList) String() string { return strings.Join(*e, " ") }
func (e *envList) Set(v string) error {
	if !strings.Contains(v, "=") {
		return fmt.Errorf("格式应为 KEY=VALUE，得到 %q", v)
	}
	*e = append(*e, v)
	return nil
}

func run(args []string, stdout, stderr io.Writer) int {
	def := box.Strict()
	fs := flag.NewFlagSet("minibox", flag.ContinueOnError)
	fs.SetOutput(stderr)
	rootfs := fs.String("rootfs", "", "rootfs 目录（必填）")
	mem := fs.Int64("mem", def.MemBytes>>20, "内存上限，MiB")
	pids := fs.Int("pids", def.PidsMax, "进程数上限")
	cpu := fs.Int("cpu", def.CPUPct, "CPU 上限，100 = 一个核")
	timeout := fs.Duration("timeout", def.Timeout, "墙钟超时")
	out := fs.Int("out", def.OutLimit, "stdout+stderr 合计上限，字节")
	ro := fs.Bool("ro", def.ReadOnly, "根文件系统只读")
	uid := fs.Int("uid", def.UID, "沙箱内的 uid/gid")
	net := fs.Bool("net", false, "共享宿主网络（默认没有网络）")
	bs, rw := binds{}, binds{}
	fs.Var(bs, "bind", "只读绑定 宿主路径:沙箱路径，可重复")
	fs.Var(rw, "rwbind", "读写绑定 宿主路径:沙箱路径，可重复。沙箱里的程序能改这个目录，请谨慎")
	cwd := fs.String("cwd", "", "沙箱里的工作目录")
	var envs envList
	fs.Var(&envs, "env", "额外的环境变量 KEY=VALUE，可重复")
	if err := fs.Parse(args); err != nil {
		return 125
	}
	if *rootfs == "" || fs.NArg() == 0 {
		fmt.Fprintln(stderr, "用法: minibox [选项] -rootfs DIR 命令 [参数...]")
		fs.PrintDefaults()
		return 125
	}
	cfg := def
	cfg.Argv, cfg.Rootfs, cfg.ReadOnly = fs.Args(), *rootfs, *ro
	cfg.MemBytes, cfg.PidsMax, cfg.CPUPct = *mem<<20, *pids, *cpu
	cfg.Timeout, cfg.OutLimit = *timeout, *out
	cfg.UID, cfg.GID, cfg.NetNone = *uid, *uid, !*net
	if len(bs) > 0 {
		cfg.Binds = bs
	}
	if len(rw) > 0 {
		cfg.RWBinds = rw
	}
	cfg.Cwd = *cwd
	cfg.Env = append(cfg.Env, envs...)

	res, err := box.Run(context.Background(), cfg)
	if err != nil {
		fmt.Fprintln(stderr, "minibox:", err)
		return 125
	}
	_, _ = stdout.Write(res.Stdout)
	_, _ = stderr.Write(res.Stderr)
	fmt.Fprintf(stderr, "[minibox] reason=%s exit=%d signal=%d wall=%v cpu=%v oom_kills=%d\n",
		res.Reason, res.ExitCode, res.Signal, res.Wall.Round(time.Millisecond), res.CPU.Round(time.Millisecond), res.OOMKills)
	return exitCode(res)
}

// exitCode 把运行结果翻译成命令行的退出码。
func exitCode(r box.Result) int {
	switch r.Reason {
	case box.ReasonExited:
		return r.ExitCode
	case box.ReasonTimeout:
		return 124
	case box.ReasonOOM:
		return 128 + int(syscall.SIGKILL)
	case box.ReasonOutputLimit:
		return 128 + int(syscall.SIGXFSZ)
	default:
		return 128 + r.Signal
	}
}
```

**第 3 步：payload 再加一个打印环境变量的子命令**，用来验证 `-env`。

**新建 `payload/env.go`**

```go
package main

import (
	"fmt"
	"os"
	"strings"
)

// envLine 把整个环境变量打印成一行。
func envLine() { fmt.Println(strings.Join(os.Environ(), " ")) }
```

**修改 `payload/main.go`**：在下面这行之前插入新代码

锚点行：

```go
default:
	fmt.Println("unknown", args)
```

插入的代码：

```go
case "env":
	envLine()
```

**第 4 步：命令行的测试。** `exitCode` 是纯函数，不需要 root；其余三个测试真的跑沙箱。注意 `TestMain` 里同样必须先 `box.MaybeInit()`。

**新建 `cmd/minibox/main_test.go`**

```go
package main

import (
	"bytes"
	"fmt"
	"os"
	"os/exec"
	"path/filepath"
	"strings"
	"testing"

	"example.com/minibox/box"
)

var rootfs string

func TestMain(m *testing.M) {
	box.MaybeInit() // 必须是第一件事
	dir, err := os.MkdirTemp("", "mbcli")
	if err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
	_ = os.Chmod(dir, 0o755)
	_ = os.MkdirAll(filepath.Join(dir, "bin"), 0o755)
	b := exec.Command("go", "build", "-o", filepath.Join(dir, "bin", "payload"), "example.com/minibox/payload")
	b.Env = append(os.Environ(), "CGO_ENABLED=0")
	if out, err := b.CombinedOutput(); err != nil {
		fmt.Fprintf(os.Stderr, "build payload: %v\n%s", err, out)
		os.Exit(1)
	}
	rootfs = dir
	code := m.Run()
	_ = os.RemoveAll(dir)
	os.Exit(code)
}

func TestExitCodeMapping(t *testing.T) {
	for _, tc := range []struct {
		r    box.Result
		want int
	}{
		{box.Result{Reason: box.ReasonExited, ExitCode: 3}, 3},
		{box.Result{Reason: box.ReasonExited}, 0},
		{box.Result{Reason: box.ReasonTimeout}, 124},
		{box.Result{Reason: box.ReasonOOM}, 137},
		{box.Result{Reason: box.ReasonOutputLimit}, 153},
		{box.Result{Reason: box.ReasonSignaled, Signal: 11}, 139},
	} {
		if got := exitCode(tc.r); got != tc.want {
			t.Errorf("%+v → %d，期望 %d", tc.r, got, tc.want)
		}
	}
}

// do 在沙箱里运行一条命令，返回退出码、stdout、stderr。
func do(t *testing.T, args ...string) (int, string, string) {
	t.Helper()
	var o, e bytes.Buffer
	code := run(append([]string{"-rootfs", rootfs}, args...), &o, &e)
	return code, o.String(), e.String()
}

func TestCLIRunsAndPassesExitCode(t *testing.T) {
	code, out, errOut := do(t, "/bin/payload", "info")
	if code != 0 || !strings.Contains(out, "uid=65534") || !strings.Contains(out, "host=minibox") {
		t.Fatalf("code=%d out=%q err=%q", code, out, errOut)
	}
	code, _, errOut = do(t, "/bin/payload", "exit", "3")
	if code != 3 || !strings.Contains(errOut, "[minibox] reason=exited exit=3") {
		t.Fatalf("code=%d err=%q", code, errOut)
	}
	t.Logf("info → %s", strings.TrimSpace(out))
	t.Logf("exit 3 → 退出码 %d；%s", code, strings.TrimSpace(errOut))
}

func TestCLILimits(t *testing.T) {
	if code, _, e := do(t, "-timeout", "300ms", "/bin/payload", "sleep", "30"); code != 124 {
		t.Fatalf("超时应该是 124: %d %s", code, e)
	}
	code, _, e := do(t, "-mem", "32", "/bin/payload", "alloc", "100")
	if strings.Contains(e, "cgroup:") {
		t.Skip("不能创建 cgroup: " + e)
	}
	if code != 137 {
		t.Fatalf("OOM 应该是 137: %d %s", code, e)
	}
	if code, _, e := do(t, "-out", "1024", "/bin/payload", "flood", "1"); code != 153 {
		t.Fatalf("输出超限应该是 153: %d %s", code, e)
	}
	t.Log("超时 → 124；OOM → 137；输出超限 → 153")
}

func TestCLIRWBindAndCwd(t *testing.T) {
	dir := t.TempDir()
	_ = os.Chmod(dir, 0o755)
	// 默认是 nobody；要让它能写宿主目录，目录得属于它（或者用 -uid 指定目录的属主）。
	_ = os.Chown(dir, 65534, 65534)
	code, out, e := do(t, "-rwbind", dir+":/work", "-cwd", "/work", "-env", "GREETING=hi", "/bin/payload", "write", "out")
	if code != 0 || !strings.Contains(out, "→ <nil>") {
		t.Fatalf("code=%d out=%q err=%q", code, out, e)
	}
	b, err := os.ReadFile(filepath.Join(dir, "out"))
	if err != nil || string(b) != "hi" {
		t.Fatalf("宿主上应该看到沙箱在 /work 里写的文件: %q %v", b, err)
	}
	if _, out, _ := do(t, "-env", "GREETING=hi", "/bin/payload", "env"); !strings.Contains(out, "GREETING=hi") {
		t.Fatalf("-env 没生效: %q", out)
	}
	t.Logf("-rwbind %s:/work -cwd /work → 沙箱写 out，宿主上读到 %q", dir, b)
}

func TestCLIUsageErrors(t *testing.T) {
	var o, e bytes.Buffer
	if code := run([]string{"/bin/true"}, &o, &e); code != 125 {
		t.Fatalf("缺少 -rootfs 应该是 125: %d", code)
	}
	if code := run([]string{"-bind", "oops", "-rootfs", rootfs, "/bin/payload"}, &o, &e); code != 125 {
		t.Fatalf("-bind 格式错误应该是 125: %d", code)
	}
}
```

**第 5 步：验收套件。** 这是整个课程的"总考"，也是最重要的一个测试文件。思路：把前面学过的每一种攻击写成表格的一行，同时给出两个期望——

- **basic**：只有命名空间 + 换根（第 5、6 课的成果），其余防护全关；
- **strict**：`Strict()` 的全套防护。

测试断言每一行在两种配置下的结果和期望一致。这样表格本身就是文档：它清楚地告诉你**每一层防护各自挡住了什么，以及没有它时会发生什么**。其中几行 basic 是 `false`（攻击得手），这不是 bug，是对照。

**新建 `box/acceptance_test.go`**

```go
package box_test

import (
	"fmt"
	"net"
	"strings"
	"testing"
	"time"

	"example.com/minibox/box"
)

func basicProfile() box.Config {
	c := rootBase() // 命名空间 + 换根 + 只读根；仍然是 root，没有网络隔离，没有任何限额
	c.Timeout = 10 * time.Second
	return c
}

func strictProfile() box.Config {
	c := box.Strict()
	c.Rootfs = rootfs
	c.MemBytes, c.PidsMax = 32<<20, 16 // 收紧一点，让测试更快
	c.Timeout = 10 * time.Second
	return c
}

type attack struct {
	name string
	args []string
	// 0 表示用默认超时。
	timeout time.Duration
	// blocked 判断"这次攻击是否被挡住了"。为 nil 表示：看 Run 返回后宿主上有没有残留进程。
	blocked func(box.Result) bool
	// 期望：在 basic / strict 配置下，攻击是否被挡住。
	basic, strict bool
}

func has(sub string) func(box.Result) bool {
	return func(r box.Result) bool { return strings.Contains(txt(r), sub) }
}

func lacks(sub string) func(box.Result) bool {
	return func(r box.Result) bool { return !strings.Contains(txt(r), sub) }
}

func TestAcceptanceMatrix(t *testing.T) {
	needCgroup(t)
	// 宿主上的一个监听端口：用来检验"沙箱能不能够到宿主的回环网络"。
	l, err := net.Listen("tcp", "127.0.0.1:0")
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
			c.Close()
		}
	}()

	attacks := []attack{
		{"读宿主的 /etc/passwd", []string{"cat", "/etc/passwd"}, 0, has("no such file"), true, true},
		{"写根文件系统", []string{"write", "/x"}, 0, has("read-only file system"), true, true},
		{"从 /.pivot 摸宿主", []string{"ls", "/.pivot"}, 0, has("no such file"), true, true},
		{"chroot 逃逸", []string{"chroot-escape"}, 0, lacks("usr"), true, true},
		{"看到宿主进程", []string{"info"}, 0, func(r box.Result) bool {
			return len(kv(txt(r))["procs"]) == 1 // 只有个位数的进程可见（strict 里有 init 和目标）
		}, true, true},
		{"进程逃出进程组", []string{"escape", "3"}, 500 * time.Millisecond, nil, true, true}, // blocked 为 nil：下面单独处理

		{"挂载文件系统", []string{"mount"}, 0, has("operation not permitted"), false, true},
		{"ptrace", []string{"ptrace"}, 0, has("operation not permitted"), false, true},
		{"新用户命名空间拿回能力", []string{"userns-caps"}, 0, lacks("CapEff=000001"), false, true},
		{"连宿主的回环端口", []string{"dial", l.Addr().String()}, 0, func(r box.Result) bool {
			return !strings.HasSuffix(txt(r), "<nil>")
		}, false, true},

		{"吃光内存（触碰 100MiB）", []string{"alloc", "100"}, 0, func(r box.Result) bool { return r.Reason == box.ReasonOOM }, false, true},
		{"fork 炸弹（200 个）", []string{"forkbomb", "200"}, 0, has("resource temporarily unavailable"), false, true},
		{"无限输出（50MiB）", []string{"flood", "50"}, 0, func(r box.Result) bool { return r.Reason == box.ReasonOutputLimit }, false, true},
	}

	for _, a := range attacks {
		results := map[string]bool{}
		for name, mk := range map[string]func() box.Config{"basic": basicProfile, "strict": strictProfile} {
			c := mk()
			if a.timeout > 0 {
				c.Timeout = a.timeout
			}
			if a.blocked == nil {
				_, comm := probe(t, c, a.args...)
				time.Sleep(100 * time.Millisecond)
				results[name] = len(box.FindByComm(comm)) == 0
				continue
			}
			results[name] = a.blocked(P(t, c, a.args...))
		}
		show := func(b bool) string {
			if b {
				return "挡住"
			}
			return "得手"
		}
		t.Logf("%-24s | 只有命名空间+换根: %-4s | Strict: %-4s", a.name, show(results["basic"]), show(results["strict"]))
		if results["basic"] != a.basic {
			t.Errorf("%s: basic 配置下 挡住=%v，期望 %v", a.name, results["basic"], a.basic)
		}
		if results["strict"] != a.strict {
			t.Errorf("%s: strict 配置下 挡住=%v，期望 %v", a.name, results["strict"], a.strict)
		}
	}
}

// 防护不是越严越好：Strict 之下，正常的工作必须仍然能做。
func TestStrictStillUseful(t *testing.T) {
	needCgroup(t)
	c := strictProfile()
	for _, tc := range []struct {
		args []string
		want string
	}{
		{[]string{"ls", "/"}, "<nil> [bin dev etc proc tmp]"},
		{[]string{"write", "/tmp/x"}, "→ <nil>"},
		{[]string{"listen-lo"}, `"pong\n"`},
		{[]string{"orphans", "3"}, "zombies=0"},
		{[]string{"exit", "0"}, ""},
	} {
		r := P(t, c, tc.args...)
		if r.Reason != box.ReasonExited || r.ExitCode != 0 || !strings.Contains(txt(r), tc.want) {
			t.Errorf("%v: reason=%s code=%d out=%q", tc.args, r.Reason, r.ExitCode, txt(r))
		}
	}
	if r := P(t, c, "exit", "7"); r.Reason != box.ReasonExited || r.ExitCode != 7 {
		t.Errorf("退出码应该原样带出: %+v", r)
	}
	t.Log(fmt.Sprintf("Strict 下：ls / 、写 /tmp、本地回环、回收孤儿、退出码透传，全部正常"))
}
```

**第 6 步：跑起来。** 先跑全部测试——这是整门课的总验收；再手工试一试命令行。

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./box -v -count=1 -run 'Acceptance|StrictStill'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestAcceptanceMatrix
    acceptance_test.go:107: 读宿主的 /etc/passwd         | 只有命名空间+换根: 挡住   | Strict: 挡住  
    acceptance_test.go:107: 写根文件系统                   | 只有命名空间+换根: 挡住   | Strict: 挡住  
    acceptance_test.go:107: 从 /.pivot 摸宿主            | 只有命名空间+换根: 挡住   | Strict: 挡住  
    acceptance_test.go:107: chroot 逃逸                | 只有命名空间+换根: 挡住   | Strict: 挡住  
    acceptance_test.go:107: 看到宿主进程                   | 只有命名空间+换根: 挡住   | Strict: 挡住  
    acceptance_test.go:107: 进程逃出进程组                  | 只有命名空间+换根: 挡住   | Strict: 挡住  
    acceptance_test.go:107: 挂载文件系统                   | 只有命名空间+换根: 得手   | Strict: 挡住  
    acceptance_test.go:107: ptrace                   | 只有命名空间+换根: 得手   | Strict: 挡住  
    acceptance_test.go:107: 新用户命名空间拿回能力              | 只有命名空间+换根: 得手   | Strict: 挡住  
    acceptance_test.go:107: 连宿主的回环端口                 | 只有命名空间+换根: 得手   | Strict: 挡住  
    acceptance_test.go:107: 吃光内存（触碰 100MiB）          | 只有命名空间+换根: 得手   | Strict: 挡住  
    acceptance_test.go:107: fork 炸弹（200 个）           | 只有命名空间+换根: 得手   | Strict: 挡住  
    acceptance_test.go:107: 无限输出（50MiB）              | 只有命名空间+换根: 得手   | Strict: 挡住  
--- PASS: TestAcceptanceMatrix (2.72s)
=== RUN   TestStrictStillUseful
    acceptance_test.go:139: Strict 下：ls / 、写 /tmp、本地回环、回收孤儿、退出码透传，全部正常
PASS
ok  	example.com/minibox/box	3.761s
```

运行：

```bash
go test ./... -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/minibox/box	15.846s
ok  	example.com/minibox/cmd/minibox	1.193s
?   	example.com/minibox/payload	[no test files]
```

**第 7 步：亲手试命令行。** 先造一个最小的 rootfs（就是一个放着静态 `payload` 的目录），再用 `minibox` 在里面运行命令。后面几条命令的退出码不是 0，是我们约定的含义，所以下面标了 `exit=any`。

运行：

```bash
rm -rf /tmp/mbdemo && mkdir -p /tmp/mbdemo/rootfs/bin && chmod 755 /tmp/mbdemo /tmp/mbdemo/rootfs && CGO_ENABLED=0 go build -o /tmp/mbdemo/rootfs/bin/payload ./payload && go build -o /tmp/mbdemo/minibox ./cmd/minibox && ls -l /tmp/mbdemo/minibox /tmp/mbdemo/rootfs/bin/payload | awk '{print $1, $NF}'
```

你应该看到（节选，时间/数字会略有出入）：

```
-rwxr-xr-x /tmp/mbdemo/minibox
-rwxr-xr-x /tmp/mbdemo/rootfs/bin/payload
```

运行：

```bash
/tmp/mbdemo/minibox -rootfs /tmp/mbdemo/rootfs /bin/payload info
```

你应该看到（节选，时间/数字会略有出入）：

```
pid=8 ppid=1 uid=65534 gid=65534 host=minibox cwd=/ procs=2
[minibox] reason=exited exit=0 signal=0 wall=24ms cpu=13ms oom_kills=0
```

运行：

```bash
/tmp/mbdemo/minibox -rootfs /tmp/mbdemo/rootfs /bin/payload cat /etc/passwd
```

你应该看到（节选，时间/数字会略有出入）：

```
读 /etc/passwd → 0 字节 err=open /etc/passwd: no such file or directory
[minibox] reason=exited exit=0 signal=0 wall=10ms cpu=10ms oom_kills=0
```

运行：

```bash
/tmp/mbdemo/minibox -rootfs /tmp/mbdemo/rootfs /bin/payload mount
```

你应该看到（节选，时间/数字会略有出入）：

```
mount tmpfs → operation not permitted
[minibox] reason=exited exit=0 signal=0 wall=10ms cpu=8ms oom_kills=0
```

运行：

```bash
/tmp/mbdemo/minibox -rootfs /tmp/mbdemo/rootfs -timeout 500ms /bin/payload sleep 30; echo "退出码=$?"
```

你应该看到（节选，时间/数字会略有出入）：

```
退出码=124
[minibox] reason=timeout exit=0 signal=0 wall=516ms cpu=12ms oom_kills=0
```

运行：

```bash
/tmp/mbdemo/minibox -rootfs /tmp/mbdemo/rootfs -mem 32 /bin/payload alloc 100; echo "退出码=$?"
```

你应该看到（节选，时间/数字会略有出入）：

```
退出码=137
[minibox] reason=oom exit=0 signal=9 wall=238ms cpu=224ms oom_kills=1
```

运行：

```bash
/tmp/mbdemo/minibox -rootfs /tmp/mbdemo/rootfs -out 4096 /bin/payload flood 1 >/dev/null; echo "退出码=$?"
```

你应该看到（节选，时间/数字会略有出入）：

```
退出码=153
[minibox] reason=output_limit exit=0 signal=9 wall=28ms cpu=9ms oom_kills=0
```

运行：

```bash
rm -rf /tmp/mbdemo
```

没有任何输出，就表示通过。

## 巩固实验（选做，跟敲完成后再做；240 分钟，分三次）

1. **第一次（M0–M2，约 90 分钟）**：先写测试再写实现。从"PID==1 且 /proc 只有自己"开始，一路做到"看不到宿主 /etc/passwd 且 /.pivot 不存在"。每个测试都配一个故障开关并确认它会变红。
2. **第二次（M3–M4，约 90 分钟）**：cgroup v1 版本，内存/进程数/CPU 三项限额；超时杀树；输出上限；Reason 五分类。
3. **第三次（M5–M6，约 60 分钟，加固版）**：能力/NNP/seccomp，断网 + egress 代理 + mini-init。
4. **收尾**：把验收表 16 行逐条填上"我的测试名 / 我的故障注入名"，缺哪行就补哪行。
5. **选做**：实现 v2 版本的 Cgroup 并在支持 cgroup v2 的机器上跑通整套测试（见 S.2e 的对照表）。

## 艾宾浩斯复习区

**次日**：不看代码，默写 init 阶段的 11 步顺序，并说出每一步防的漏洞。

**第 4 天**：随机抽三行验收表，口头说出"没有这个防护时，payload 会观察到什么"。

- 答案要点（先自己做，再看答案）
    1. 没有对照的绿色测试可能根本没测到东西；故障注入证明了"漏洞存在时测试确实会红"，这才是测试有效的证据。
    2. 租户之间的隔离（共享 /tmp、同 uid、cgroup 层级、端口/套接字命名）、资源公平（CPU 争抢）、残留清理（上一个租户的文件和进程）、侧信道。
    3. 先用 info 确认 PID/proc，再 ls 旧根和 proc1root，再看挂载传播，再看 rootfs 里是否有指向宿主的符号链接或错误的 bind；逐项对照故障注入的症状。
    4. 需要覆盖常见语言运行时（Go、Python、Java）的启动与常见系统调用的用例，并保留 strace 采集的调用清单作为基线。

> ⚠️
>
> **需核对**：参考实现的整套验收在 Linux 6.18 / Go 1.24.7 / root / cgroup v1 混合模式下通过；课程基线 Go 1.27.1 未验证。**cgroup v2 路径、arm64 的系统调用号与 seccomp 架构常量没有实跑**（arm64 只做过编译检查）。veth/nftables 出口网络没有实现。Pdeathsig、pids.max 的具体数字存在环境相关的不确定性。拒绝清单比允许清单弱。minibox 是教学实现，**不是生产隔离方案**；它没有覆盖镜像分发、符号链接/路径竞态、内核漏洞与侧信道。

---

上一篇：[S.2e 资源与回收：rlimit、cgroup、超时与输出上限](S.2e-%E8%B5%84%E6%BA%90%E4%B8%8E%E5%9B%9E%E6%94%B6%EF%BC%9Arlimit%E3%80%81cgroup%E3%80%81%E8%B6%85%E6%97%B6%E4%B8%8E%E8%BE%93%E5%87%BA%E4%B8%8A%E9%99%90.md)　｜　下一篇：[5.1a 用 Handler 与 ServeMux 建立方法和路径契约](../../../foundations/go-basics/5-http-db/5.1a-%E7%94%A8-Handler-%E4%B8%8E-ServeMux-%E5%BB%BA%E7%AB%8B%E6%96%B9%E6%B3%95%E5%92%8C%E8%B7%AF%E5%BE%84%E5%A5%91%E7%BA%A6.md)
