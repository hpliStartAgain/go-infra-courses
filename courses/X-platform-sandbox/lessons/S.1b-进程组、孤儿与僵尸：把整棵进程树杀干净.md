# S.1b 进程组、孤儿与僵尸：把整棵进程树杀干净

> 必修 ｜ 建议 75 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> ⌨️
>
> 本课现在是「逐课可敲」：往下翻到「跟敲」一节，按步骤照着敲就能把 minibox 的这一课实现出来；原来的「巩固实验」改为选做。

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 S · P0 必修｜预计 75 分钟｜前置：S.1a｜结论预告：进程组能杀树，但**不是**安全边界

## 🎯 今天学什么

如何可靠地终止"一个进程以及它派生的所有后代"：进程组 `Setpgid` + `kill(-pgid)`、孤儿被谁收养、僵尸何时消失、`Pdeathsig` 与 subreaper，以及为什么 `setsid` 就能逃出进程组——这引出下一阶段的 PID namespace 与 cgroup。

## 为什么要有这一课（和你的工作的联系）

用户脚本经常是 `sh -c "a | b & c"` 这种进程树。超时后只杀 `sh`，后台的 `sleep`、`python` 还在跑、还占着内存。平台上最常见的资源泄漏就是"任务显示结束了，宿主上进程还在"。

## 1. 只杀 leader：孙进程变孤儿

杀掉 `sh` 以后，它的子进程不会跟着死，而是被**重新挂到别的进程名下**（通常是 PID 1，或你设置的 subreaper）。实测 `ppid` 变成了 1，状态仍是 `S`（还在睡眠运行）。

## 2. 进程组：一次 `kill(-pgid)` 杀一整组

`SysProcAttr{Setpgid: true}` 让子进程自成一组（pgid 等于它自己的 pid），它之后 fork 的后代默认留在同一组。`syscall.Kill(-pgid, sig)`（注意负号）把信号发给组内所有进程。

```go
cmd := exec.Command("sh", "-c", "sleep 30 & sleep 30 & wait")
cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true}
_ = cmd.Start()
pgid := cmd.Process.Pid
// ...到期后：
_ = syscall.Kill(-pgid, syscall.SIGTERM)
```

## 3. TERM → 宽限 → KILL，并在 leader 退出后再清扫一次

有些程序（或者被 `trap '' TERM` 的脚本）忽略 SIGTERM。可靠的做法是：先对整组发 TERM；宽限期过后对整组发 KILL；`Wait` 返回后还要再对整组 KILL 一次，因为 leader 先退出并不代表组里没有残留成员。

```go
func runGroup(ctx context.Context, grace time.Duration, name string, args ...string) (*exec.Cmd, error) {
	cmd := exec.Command(name, args...)
	cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true}
	if err := cmd.Start(); err != nil {
		return nil, err
	}
	pgid := cmd.Process.Pid
	done := make(chan struct{})
	go func() {
		select {
		case <-ctx.Done():
			_ = syscall.Kill(-pgid, syscall.SIGTERM)
			select {
			case <-time.After(grace):
				_ = syscall.Kill(-pgid, syscall.SIGKILL)
			case <-done:
			}
		case <-done:
		}
	}()
	err := cmd.Wait()
	close(done)
	_ = syscall.Kill(-pgid, syscall.SIGKILL) // 清扫遗留成员
	return cmd, err
}
```

## 4. 逃逸：`setsid` 让进程离开你的组

组只是一个"约定"。组里的任何进程调用 `setsid()`（`setsid sleep 30` 就行）会创建新的会话和新的进程组，从此 `kill(-pgid)` 碰不到它。进程组用来**管理善意的进程树**，抵御不了不可信代码。

## 5. 收养、僵尸与 subreaper

孤儿默认由 PID 1 收养。`prctl(PR_SET_CHILD_SUBREAPER)` 可以让**你自己**成为收养者：孙进程退出后会变成你的子进程的僵尸，必须由你 `wait4` 回收。这就是容器里需要 init（如 tini）的原因，下一阶段的 mini-init 会实现它。

## 6. `Pdeathsig`：父进程死了就杀子进程？

`Pdeathsig: SIGKILL` 的语义是"创建这个子进程的**线程**退出时，给它发信号"，不是进程。Go 的 goroutine 可能在任何线程上运行并创建子进程，线程回收时机由运行时决定，所以不能把它当作确定性的保证。

## 代码先行

实测（Go 1.24.7，Linux 6.18，root）：

```
只杀 sh 之后：sleep pid=9425 state=S ppid=1    ← 孙进程成了孤儿，还活着
只杀 sh 之后：sleep pid=9427 state=S ppid=1
sh pid=9708 pgid=9708；子进程 pgid=[9708 9708]  ← 后代默认在同一组
kill(-pgid) 之后：两个 sleep 均 alive=false
setsid 的进程 pid=6622 pgid=6622 sid=6622；leader pgid=6620
kill(-pgid) 之后：逃逸进程 alive=true          ← 进程组杀不到它
TERM 后 50ms：两个 sleep 和 leader sh 都 alive=true   ← trap '' TERM 把 TERM 设为忽略，而"被忽略"的处置会跨 exec 继承给 sleep
KILL 后：leader alive=false, children=false false；总耗时=250ms
runGroup（TERM 宽限 300ms 后 KILL）：耗时 450ms err=signal: killed；
sh 已退出，孙进程 sleep pid=11524 被收养：state=R ppid=6600 (=我们，已设为 subreaper)
sleep 自己退出后、我们还没 wait4：state=Z ppid=6600
Wait4(11524) → exited=true；收割之后 /proc 里 state=-（已消失）
Pdeathsig：父进程（整个进程）退出后：child state=Z ppid=1 alive=false
Pdeathsig：创建线程退出后，同一实验重复 26 次：25 次子进程被杀、1 次仍存活
```

最后一行说明为什么不能依赖它：我之前另一轮同样的重复里是 22/26，结果受线程调度影响，**不确定**。另外注意上面的 TERM 实验：`trap '' TERM` 设置的"忽略"会被后代继承，所以连 `sleep` 也不理会 TERM，只有 KILL 能收拾——这也是为什么必须有 KILL 这一步。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 超时只 `cmd.Process.Kill()` | 孙进程孤儿化继续运行 |
| 忘了 `-` 号：`Kill(pgid, ...)` | 只发给组长一个进程 |
| 只发 TERM 不跟 KILL | 忽略 TERM 的脚本永远杀不掉 |
| leader 退出就认为已清干净 | 组里可能还有后台成员，要再扫一次 |
| 把进程组当隔离手段 | `setsid`、双 fork 都能逃出 |
| 用 `pgrep -f 'sleep 30'` 数进程 | `-f` 会匹配到自己所在的 `sh -c` 命令行，数字偏大；应记录确切 pid 再检查 |
| 依赖 `Pdeathsig` 做兜底 | 语义绑定线程，实测并非每次都触发 |

## 和你的工作的联系

平台上"任务已结束但宿主上仍有进程占 CPU/内存"的排查，第一步就是看这些进程的 `ppid` 是否变成 1、是否在原来的进程组里。结论：真要保证清理，必须用 PID namespace（杀 init 即杀全部）或 cgroup（`cgroup.kill`）——这是 S.2 的内容。

## 思考题

1. （原理）`kill(-pgid)` 和 `kill(pgid)` 有什么区别？
2. （变形）leader 先于孙进程退出，孙进程的 `ppid` 会变成什么？设置了 subreaper 后呢？
3. （场景）用户脚本里写了 `setsid nohup ./miner &`，你的超时清理为什么杀不掉它？有哪两种内核机制能杀掉？
4. （设计）为什么说 `Pdeathsig` 不能作为"runner 崩溃后清理沙箱"的唯一手段？你会再加什么？

## 跟敲：把 minibox 一课一课敲出来

接着上一课的 minibox 项目往下敲（规则同 S.1a：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `02-s1b`。

**第 1 步：先写一个测试用的小工具。** 我们要读 `/proc/<pid>/stat` 的第三个字段（状态）来判断一个进程是不是"真的还活着"。注意 `comm`（括号里的程序名）里可以有空格甚至 `)`，所以必须从**最后一个** `)` 往后解析。

**新建 `box/helpers_test.go`**

```go
package box_test

import (
	"os"
	"strconv"
	"strings"
	"time"
)

// procStat 读 /proc/<pid>/stat，返回状态字母（R/S/D/Z…）和父进程号。进程不存在时 ok 为 false。
func procStat(pid int) (state byte, ppid int, ok bool) {
	b, err := os.ReadFile("/proc/" + strconv.Itoa(pid) + "/stat")
	if err != nil {
		return 0, 0, false
	}
	s := string(b)
	i := strings.LastIndexByte(s, ')') // comm 里可以有任意字符，包括 ')'
	if i < 0 || len(s) < i+4 {
		return 0, 0, false
	}
	f := strings.Fields(s[i+1:]) // f[0]=state f[1]=ppid
	n, _ := strconv.Atoi(f[1])
	return f[0][0], n, true
}

// alive：进程存在且不是僵尸。僵尸"已经死了"，只是还没被父进程收尸。
func alive(pid int) bool {
	st, _, ok := procStat(pid)
	return ok && st != 'Z'
}

// waitDead 最多等 d，给内核留出收尸的时间；返回时进程是否已死。
func waitDead(pid int, d time.Duration) bool {
	for end := time.Now().Add(d); time.Now().Before(end); time.Sleep(10 * time.Millisecond) {
		if !alive(pid) {
			return true
		}
	}
	return !alive(pid)
}
```

**第 2 步：让子进程自己当组长，并在 Run 返回前兜底杀整组。** 只改 `box/run.go` 的两处。

**修改 `box/run.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
cmd.Cancel = func() error { return cmd.Process.Signal(syscall.SIGTERM) }
cmd.WaitDelay = grace
```

新：

```go
// 让子进程自己当组长：pgid == pid。以后"杀整组"只需要对 -pid 发信号。
cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true}
cmd.Cancel = func() error { return syscall.Kill(-cmd.Process.Pid, syscall.SIGTERM) }
cmd.WaitDelay = grace
```

**修改 `box/run.go`**：在下面这行之后插入新代码

锚点行：

```go
res.Stdout, res.Stderr = stdout.Bytes(), stderr.Bytes()
```

插入的代码：

```go
// 兜底：不管怎么结束，组里还活着的进程一律 SIGKILL（ESRCH 说明组已空，忽略）。
if cmd.Process != nil {
	_ = syscall.Kill(-cmd.Process.Pid, syscall.SIGKILL)
}
```

**第 3 步：测试。** 前两个验证修复；后三个是"反面教材"，用来亲眼看到孤儿、泄漏和僵尸。

**新建 `box/group_test.go`**

```go
package box_test

import (
	"os/exec"
	"strconv"
	"strings"
	"syscall"
	"testing"
	"time"

	"example.com/minibox/box"
)

// pidFromStdout 读脚本打印的第一行（孙进程的 pid）。
func pidFromStdout(t *testing.T, out []byte) int {
	t.Helper()
	pid, err := strconv.Atoi(strings.TrimSpace(string(out)))
	if err != nil {
		t.Fatalf("stdout=%q: %v", out, err)
	}
	return pid
}

func TestTimeoutKillsWholeGroup(t *testing.T) {
	cfg := sh("sleep 30 & echo $!; wait")
	cfg.Timeout, cfg.Grace = 200*time.Millisecond, 300*time.Millisecond
	res := run(t, cfg)
	pid := pidFromStdout(t, res.Stdout)
	if res.Reason != box.ReasonTimeout {
		t.Fatalf("reason=%s", res.Reason)
	}
	if !waitDead(pid, time.Second) {
		t.Fatalf("孙进程 %d 还活着：只杀了组长，没杀整组", pid)
	}
	t.Logf("超时后孙进程 %d 已死（wall=%v）", pid, res.Wall.Round(10*time.Millisecond))
}

func TestBackgroundJobDoesNotOutliveRun(t *testing.T) {
	// 主进程立刻退出，留下一个孤儿 sleep。Run 返回前必须把它清掉。
	res := run(t, sh("sleep 30 & echo $!"))
	pid := pidFromStdout(t, res.Stdout)
	if res.Reason != box.ReasonExited || res.ExitCode != 0 {
		t.Fatalf("reason=%s exit=%d", res.Reason, res.ExitCode)
	}
	if !waitDead(pid, time.Second) {
		t.Fatalf("孤儿 %d 在 Run 返回后仍然活着", pid)
	}
	t.Logf("孤儿 %d 已被清理；Run 耗时 %v（孤儿握着管道，被 WaitDelay 拖住了约 500ms）", pid, res.Wall.Round(10*time.Millisecond))
}

func TestWithoutGroupKillItLeaks(t *testing.T) {
	// 反面教材：直接用 os/exec，主进程退出后孙进程成为孤儿，被 init 收养，继续活着。
	cmd := exec.Command("/bin/sh", "-c", "sleep 30 >/dev/null 2>&1 & echo $!")
	cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true}
	out, err := cmd.Output()
	if err != nil {
		t.Fatal(err)
	}
	pid := pidFromStdout(t, out)
	defer syscall.Kill(pid, syscall.SIGKILL) // 清理现场
	st, ppid, ok := procStat(pid)
	if !ok || st == 'Z' {
		t.Fatalf("孙进程应该还活着: ok=%v state=%c", ok, st)
	}
	if ppid == cmd.Process.Pid {
		t.Fatalf("孙进程的父进程还是已经退出的 sh（%d）？", ppid)
	}
	t.Logf("sh(%d) 已退出，孙进程 %d 仍在运行，状态=%c，新的父进程=%d（被收养）", cmd.Process.Pid, pid, st, ppid)
}

func TestZombieUntilWaited(t *testing.T) {
	cmd := exec.Command("/bin/true")
	if err := cmd.Start(); err != nil {
		t.Fatal(err)
	}
	pid := cmd.Process.Pid
	var st byte
	for end := time.Now().Add(2 * time.Second); time.Now().Before(end); time.Sleep(5 * time.Millisecond) {
		if s, _, ok := procStat(pid); ok && s == 'Z' {
			st = s
			break
		}
	}
	if st != 'Z' {
		t.Fatalf("子进程已退出但没人 Wait，应该是僵尸 Z，实际 %c", st)
	}
	t.Logf("父进程还没 Wait：/proc/%d 的状态 = %c（僵尸）", pid, st)
	_ = cmd.Wait()
	if _, _, ok := procStat(pid); ok {
		t.Fatal("Wait 之后 /proc 里不应该还有这个进程")
	}
	t.Logf("Wait 之后：/proc/%d 消失了", pid)
}
```

**第 4 步：运行。** 所有课程 1 的测试仍然要通过。

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./box -v -count=1 -run 'Group|Background|Leaks|Zombie'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestTimeoutKillsWholeGroup
    group_test.go:35: 超时后孙进程 9517 已死（wall=200ms）
--- PASS: TestTimeoutKillsWholeGroup (0.20s)
=== RUN   TestBackgroundJobDoesNotOutliveRun
    group_test.go:48: 孤儿 9520 已被清理；Run 耗时 500ms（孤儿握着管道，被 WaitDelay 拖住了约 500ms）
--- PASS: TestBackgroundJobDoesNotOutliveRun (0.52s)
=== RUN   TestWithoutGroupKillItLeaks
    group_test.go:68: sh(9521) 已退出，孙进程 9522 仍在运行，状态=S，新的父进程=1（被收养）
--- PASS: TestWithoutGroupKillItLeaks (0.00s)
=== RUN   TestZombieUntilWaited
    group_test.go:87: 父进程还没 Wait：/proc/9523 的状态 = Z（僵尸）
    group_test.go:92: Wait 之后：/proc/9523 消失了
--- PASS: TestZombieUntilWaited (0.01s)
PASS
ok  	example.com/minibox/box	0.740s
```

运行：

```bash
go test ./box -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/minibox/box	1.644s
```

## 巩固实验（选做，跟敲完成后再做；50–75 分钟）

1. 在 S.1a 的 `Run` 上加进程组：超时先对整组 TERM、宽限后 KILL，返回前再清扫。
2. 写测试：启动 `sh -c 'sleep 30 & sleep 30 & wait'`，超时后断言**记录下来的两个 pid** 都不存在（不要用 `pgrep -f`）。
3. 写一个逃逸测试：`setsid sleep 30`，断言进程组方式杀不掉它（把这个测试留着，S.2 的 PID namespace 会让它翻转为"杀得掉"）。
4. 把自己设为 subreaper，演示孙进程变成你的子进程并用 `wait4` 回收。

## 艾宾浩斯复习区

**次日**：说出"为什么只杀 leader 不够"以及负号 pid 的含义。

**第 4 天**：口述 TERM → 宽限 → KILL → 再清扫 的完整流程，并指出哪一步防什么。

- 答案要点（先自己做，再看答案）
    1. 负数表示给整个进程组发信号；正数只发给那一个进程。
    2. 默认变成 1（容器里是容器的 init）；设置 subreaper 后变成设置者。
    3. `setsid` 让它离开了你的进程组和会话。PID namespace（杀 init 全部陪葬）和 cgroup（遍历 `cgroup.procs` 杀，或 v2 的 `cgroup.kill`）。
    4. 它绑定的是线程而不是进程且不确定；还需要 cgroup 兜底回收和 runner 重启后的孤儿扫描。

> ⚠️
>
> **需核对**：实测环境是 Firecracker 虚机里的 root，内核 6.18；`Pdeathsig` 的触发比例会随机器负载变化，请当作定性结论。课程基线 Go 1.27.1 未在本地验证。

---

上一篇：[S.1a 控制子进程：ctx 取消、WaitDelay、退出码与信号](S.1a-%E6%8E%A7%E5%88%B6%E5%AD%90%E8%BF%9B%E7%A8%8B%EF%BC%9Actx-%E5%8F%96%E6%B6%88%E3%80%81WaitDelay%E3%80%81%E9%80%80%E5%87%BA%E7%A0%81%E4%B8%8E%E4%BF%A1%E5%8F%B7.md)　｜　下一篇：[S.1c 读懂 /proc：自己写 ParseStat、Status 与 FD 统计](S.1c-%E8%AF%BB%E6%87%82-proc%EF%BC%9A%E8%87%AA%E5%B7%B1%E5%86%99-ParseStat%E3%80%81Status-%E4%B8%8E-FD-%E7%BB%9F%E8%AE%A1.md)
