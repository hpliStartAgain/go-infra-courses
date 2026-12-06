# O.19 kubelet 重启：认领还在跑的进程，清理没人要的孤儿

> 必修 ｜ 建议 180 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 180 分钟｜前置：O.15、O.16、O.18｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

关上 O.18 留下的脑裂缺口：让 kubelet **重启后认领还在跑的进程、清理没人要的孤儿**。三件事：**记住**——每个 Pod 的运行记录（进程、启动时间、退出码）原子落盘；**认得**——用不会被复用的进程身份（不是 pid，pid 会被回收再分配）去认领；**对账**——磁盘上有记录而 API 里已经没有的 Pod 就是孤儿，杀掉。依赖顺序：`procfs`（进程身份）→ `adopt`（非子进程的监督者）→ `state`（原子落盘）→ `ports`（认领时保留端口）→ worker 接线 + `recover` → 重启测试。

## 为什么要有这一课（和你的工作的联系）

“升级 agent 不能影响正在跑的业务”是所有节点代理（kubelet、监控 agent、容器运行时 shim）的共同要求。用 pid + 启动时间区分进程身份、用原子落盘记录状态，是你写任何有状态本地守护进程都会用到的手法。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `19-o19`。
O.18 结尾留下了一个故意暴露的缺口：节点失联、Pod 被强制删除，API 里已经没有 `pod/web`，可节点上的 `sleep 600` 还在跑。这是**脑裂**。关上它的地方是 kubelet 回来的那一刻——但今天的 kubelet 一重启就**失忆**了：

- 进程是它 fork 出来的，它一退出，这些进程要么成了没人认识的孤儿，要么（我们的 `ExecRuntime` 在父进程退出时会杀进程组）直接陪葬；
- 它不记得自己启动过什么，所以哪怕只是升级一下 kubelet 二进制，节点上所有容器都会被重启一遍。

真实的 Kubernetes 把这两件事处理得很干净：升级 kubelet **不影响**正在运行的容器（容器由运行时管，kubelet 只是监工）；kubelet 重启后会根据磁盘上的记录和 API 里的 Pod 对账，**认领**还活着的、**清理**不该存在的。我们的容器就是 kubelet 的子进程，没有 containerd 兜底，所以这一课要自己做三件事：

1. **记住**：每个 Pod 的运行记录（哪个进程、什么时候启动、退出码）原子地落盘；
2. **认得**：重启后凭一个**不会被复用**的进程身份去认领，不是凭 pid——pid 是会被回收再分配的，认错了就可能杀掉一个无辜的进程；
3. **对账**：磁盘上有记录、API 里已经没有的 Pod，就是孤儿，杀掉。

按依赖顺序：`procfs`（进程身份）→ `adopt`（非子进程的监督者）→ `state`（原子落盘）→ `ports`（认领时保留端口）→ kubelet/worker 接线 + `recover` → 一大组重启测试 → 把 O.18 的端到端闭环 → 变异验证。

## 第 1 步：进程身份——pid 不是身份

`kill(1234, SIGKILL)` 杀的是"现在的 1234 号进程"。如果我们记录的那个 1234 早就退出，pid 被内核分配给了别人（容器里 pid 空间小、循环快，真实机器上也会发生），这一刀就砍在了无辜者身上。

Linux 给每个进程一个**启动时刻**：`/proc/<pid>/stat` 的第 22 个字段 `starttime`，单位是"开机后的时钟滴答"。`(pid, starttime)` 这一对在同一次开机内不会重复，所以它才是身份。**换了一次开机**，starttime 会重新计数，同一对数字可能指向另一个进程——所以状态文件里还要记 `/proc/sys/kernel/random/boot_id`，开机 ID 不同，一切记录作废。

解析 `/proc/<pid>/stat` 有一个经典的坑：第 2 个字段是进程名，放在括号里，**名字本身可以带括号和空格**（`(a) b (c)`）。所以必须找**最后一个** `)`，而不是第一个。第 3 个字段是状态：`Z` 是僵尸——进程已经死了，只是父进程还没 `wait`，对"它还在不在跑"来说，僵尸算**死了**。（我们这个容器里 pid 1 不负责回收僵尸，所以这一条不是理论问题。）

另外两个函数留给后面用：

- `groupMembers(pgid, uid)`：列出进程组里还活着的、**环境变量里带 `POD_UID=<uid>`** 的进程。kubelet 启动的每个容器进程都带着这个标记。为什么要标记？进程组 id 同样可能被复用，光凭 pgid 扫一遍就可能误伤；而标记是我们自己放进去的，别人身上不会有。
- `sweepGroup`：对 `groupMembers` 的结果逐个 SIGKILL。领头进程死了，它 fork 出来的子进程（比如 shell 脚本里后台启动的东西）可能还活着，这是容器退出时"清场"的依据。

**新建 `kube/kubelet/procfs.go`**

```go
package kubelet

import (
	"bytes"
	"fmt"
	"os"
	"strconv"
	"strings"
	"syscall"
)

// procStat 是 /proc/<pid>/stat 里我们关心的几个字段。
type procStat struct {
	State      byte   // 第 3 个字段：R S D Z T …… Z 是僵尸（已经退出，只是父进程还没来收尸）
	PGrp       int    // 第 5 个字段：进程组 ID
	StartTicks uint64 // 第 22 个字段：进程启动时刻，单位是"开机以来的时钟滴答"
}

// parseStat 解析 /proc/<pid>/stat 的一行。
//
// 难点在第 2 个字段 comm：进程名放在括号里，而进程名本身可以包含空格甚至括号，例如 "(a b) c)"。
// 所以不能按空格切分——必须找**最后一个**右括号，从它后面开始数字段。
func parseStat(s string) (procStat, error) {
	i := strings.LastIndexByte(s, ')')
	if i < 0 || i+2 > len(s) {
		return procStat{}, fmt.Errorf("procfs: malformed stat %q", s)
	}
	f := strings.Fields(s[i+1:]) // f[0] 是第 3 个字段（state）
	if len(f) < 20 {
		return procStat{}, fmt.Errorf("procfs: stat has only %d fields after comm", len(f))
	}
	pgrp, err := strconv.Atoi(f[2]) // 第 5 个字段
	if err != nil {
		return procStat{}, err
	}
	ticks, err := strconv.ParseUint(f[19], 10, 64) // 第 22 个字段
	if err != nil {
		return procStat{}, err
	}
	return procStat{State: f[0][0], PGrp: pgrp, StartTicks: ticks}, nil
}

func readStat(pid int) (procStat, error) {
	b, err := os.ReadFile("/proc/" + strconv.Itoa(pid) + "/stat")
	if err != nil {
		return procStat{}, err
	}
	return parseStat(string(b))
}

// procID 是一个进程的身份：pid 加上它的启动时刻。
//
// 只记 pid 是危险的：pid 会被复用。kubelet 停了一小时，当初的 pid 4242 早就退出了，
// 现在可能是某个完全无关的进程（甚至是别人的数据库）。按 pid 去"接管"或者"清理"，就是在赌运气。
// 而"启动时刻"在同一次开机里对一个 pid 号码是唯一的：号码可以被复用，但复用之后启动时刻一定不同。
type procID struct {
	PID        int
	StartTicks uint64
}

// captureID 读取刚启动的进程的身份。读不到（进程已经消失）返回零值。
func captureID(pid int) procID {
	st, err := readStat(pid)
	if err != nil {
		return procID{}
	}
	return procID{PID: pid, StartTicks: st.StartTicks}
}

// alive 报告"这个身份对应的进程"是否还活着：pid 存在、启动时刻一致、并且不是僵尸。
//
// 僵尸要单独处理：kill(pid, 0) 对僵尸返回成功，但它早就退出了。如果父进程（比如 kubelet 崩溃后接手孤儿的 init）
// 不去收尸，僵尸会一直留在那里——把它当成"活着"，容器就永远不会被判定为已退出。
func (id procID) alive() bool {
	if id.PID <= 0 || id.StartTicks == 0 {
		return false
	}
	st, err := readStat(id.PID)
	return err == nil && st.StartTicks == id.StartTicks && st.State != 'Z' && st.State != 'X'
}

// bootID 返回本次开机的随机 ID。重启之后启动时刻的计数会从头开始，
// 理论上可能"碰巧"和旧记录一致；开机 ID 不同，就说明上一次开机留下的进程一个都不可能还在。
func bootID() string {
	b, err := os.ReadFile("/proc/sys/kernel/random/boot_id")
	if err != nil {
		return ""
	}
	return strings.TrimSpace(string(b))
}

// groupMembers 找出进程组 pgid 里仍然存活、并且环境变量里带着 POD_UID=<uid> 的进程。
//
// 容器的主进程退出时，execProc 会把同组的残留进程清掉。但 kubelet 不在的时候没人做这件事：
// 主进程死了，它派生的子进程还活着。这时主进程的身份已经无法验证（它没了），
// 而"进程组 ID 等于某个 pid"本身并不可靠——组里的成员都走光之后，这个号码可以分配给无关的进程。
// 所以用环境变量里的 POD_UID 作为最后一道身份证明：它是 kubelet 启动容器时注入的，无关的进程不会有。
func groupMembers(pgid int, uid string) []int {
	ents, err := os.ReadDir("/proc")
	if err != nil {
		return nil
	}
	marker := []byte("POD_UID=" + uid)
	var out []int
	for _, e := range ents {
		pid, err := strconv.Atoi(e.Name())
		if err != nil {
			continue
		}
		st, err := readStat(pid)
		if err != nil || st.PGrp != pgid || st.State == 'Z' || st.State == 'X' {
			continue
		}
		env, err := os.ReadFile("/proc/" + e.Name() + "/environ")
		if err != nil {
			continue
		}
		for _, kv := range bytes.Split(env, []byte{0}) {
			if bytes.Equal(kv, marker) {
				out = append(out, pid)
				break
			}
		}
	}
	return out
}

// sweepGroup 杀掉进程组里属于这个 Pod 的残留进程，返回杀了几个。
func sweepGroup(pgid int, uid string) int {
	n := 0
	for _, pid := range groupMembers(pgid, uid) {
		if syscall.Kill(pid, syscall.SIGKILL) == nil {
			n++
		}
	}
	return n
}
```

**新建 `kube/kubelet/procfs_test.go`**

```go
package kubelet

import (
	"bufio"
	"os"
	"os/exec"
	"strconv"
	"syscall"
	"testing"
)

func TestParseStat(t *testing.T) {
	// 第 3 个字段起：state ppid pgrp session tty tpgid flags minflt cminflt majflt cmajflt utime stime cutime cstime priority nice threads itrealvalue starttime ……
	tail := " S 1 77 77 0 -1 4194560 100 0 0 0 1 2 0 0 20 0 1 0 987654 12345 67 18446744073709551615"
	for _, tc := range []struct {
		name, comm string
	}{
		{"普通进程名", "sleep"},
		{"进程名带空格", "my proc"},
		{"进程名带右括号和空格", "a) S 9 9 9 (b"},
		{"进程名为空", ""},
	} {
		t.Run(tc.name, func(t *testing.T) {
			st, err := parseStat("4242 (" + tc.comm + ")" + tail)
			if err != nil {
				t.Fatal(err)
			}
			if st.State != 'S' || st.PGrp != 77 || st.StartTicks != 987654 {
				t.Fatalf("解析错误: %+v", st)
			}
		})
	}
	for _, bad := range []string{"", "no parens at all", "1 (x)", "1 (x) S 1 2"} {
		if _, err := parseStat(bad); err == nil {
			t.Errorf("%q 应该解析失败", bad)
		}
	}
}

func TestProcIDTracksIdentityNotJustThePID(t *testing.T) {
	id := captureID(os.Getpid())
	if id.StartTicks == 0 || !id.alive() {
		t.Fatalf("自己应该是活的: %+v", id)
	}
	reused := procID{PID: id.PID, StartTicks: id.StartTicks + 1}
	if reused.alive() {
		t.Fatal("同一个 pid、不同的启动时刻：这是 pid 被复用了，不能认作同一个进程")
	}
	if (procID{}).alive() || (procID{PID: id.PID}).alive() {
		t.Fatal("没有身份就不能算活着")
	}
}

func TestZombieDoesNotCountAsAlive(t *testing.T) {
	cmd := exec.Command("sleep", "300")
	if err := cmd.Start(); err != nil {
		t.Fatal(err)
	}
	id := captureID(cmd.Process.Pid)
	if !id.alive() {
		t.Fatal("刚启动的进程应该是活的")
	}
	cmd.Process.Kill() // 故意不 Wait：它会停在僵尸状态
	eventually(t, "进程变成僵尸", func() bool {
		st, err := readStat(id.PID)
		return err == nil && st.State == 'Z'
	})
	if syscall.Kill(id.PID, 0) != nil {
		t.Fatal("前置条件：kill(pid,0) 对僵尸应该成功——这正是不能用它判断存活的原因")
	}
	if id.alive() {
		t.Fatal("僵尸已经退出了，不能算活着")
	}
	cmd.Wait()
}

func TestGroupMembersNeedTheEnvironmentMarker(t *testing.T) {
	// 同一个进程组里两个进程：一个带 POD_UID，一个环境被清空。只有前一个属于这个 Pod。
	cmd, r := startGroup(t, "uid-marker-test", "sleep 300 & echo $!; env -i sleep 301 & echo $!; exec sleep 302")
	marked, bare := readPID(t, r), readPID(t, r)
	pg := cmd.Process.Pid
	eventually(t, "能找到带标记的成员", func() bool {
		for _, m := range groupMembers(pg, "uid-marker-test") {
			if m == marked {
				return true
			}
		}
		return false
	})
	for _, m := range groupMembers(pg, "uid-marker-test") {
		if m == bare {
			t.Fatal("环境里没有 POD_UID 的进程不能算这个 Pod 的")
		}
	}
	if got := groupMembers(pg, "some-other-uid"); len(got) != 0 {
		t.Fatalf("别的 Pod 的 UID 不该匹配到任何成员: %v", got)
	}
}

// startGroup 在独立进程组里启动 sh 脚本，环境里带 POD_UID；脚本按行输出子进程的 pid。
func startGroup(t *testing.T, uid, script string) (*exec.Cmd, *bufio.Reader) {
	t.Helper()
	cmd := exec.Command("/bin/sh", "-c", script)
	cmd.Env = append(os.Environ(), "POD_UID="+uid)
	cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true}
	out, _ := cmd.StdoutPipe()
	if err := cmd.Start(); err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() { syscall.Kill(-cmd.Process.Pid, syscall.SIGKILL); cmd.Wait() })
	return cmd, bufio.NewReader(out)
}

func readPID(t *testing.T, r *bufio.Reader) int {
	t.Helper()
	line, err := r.ReadString('\n')
	if err != nil {
		t.Fatal(err)
	}
	n, err := strconv.Atoi(line[:len(line)-1])
	if err != nil {
		t.Fatal(err)
	}
	return n
}
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/kubelet/ && go test -race -count=1 -v -run 'TestParseStat|TestProcID|TestZombie|TestGroupMembers' ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestParseStat
=== RUN   TestParseStat/普通进程名
=== RUN   TestParseStat/进程名带空格
=== RUN   TestParseStat/进程名带右括号和空格
=== RUN   TestParseStat/进程名为空
--- PASS: TestParseStat (0.00s)
    --- PASS: TestParseStat/普通进程名 (0.00s)
    --- PASS: TestParseStat/进程名带空格 (0.00s)
    --- PASS: TestParseStat/进程名带右括号和空格 (0.00s)
    --- PASS: TestParseStat/进程名为空 (0.00s)
=== RUN   TestProcIDTracksIdentityNotJustThePID
--- PASS: TestProcIDTracksIdentityNotJustThePID (0.00s)
=== RUN   TestZombieDoesNotCountAsAlive
--- PASS: TestZombieDoesNotCountAsAlive (0.01s)
=== RUN   TestGroupMembersNeedTheEnvironmentMarker
--- PASS: TestGroupMembersNeedTheEnvironmentMarker (0.03s)
PASS
ok  	example.com/miniosb/kube/kubelet	1.085s
```

## 第 2 步：监督一个不是自己孩子的进程

现在 kubelet 监督容器靠的是 `exec.Cmd.Wait()`——只有父进程才能 `wait`。重启之后，认领来的进程已经不是我们的孩子了（它的父亲是 1 号进程，或者是已经退出的旧 kubelet）。怎么知道它什么时候退出？

**`pidfd_open`（Linux 5.3+）**：给一个 pid 换一个文件描述符，进程退出时这个 fd 变成"可读"，可以放进 epoll。它比轮询好，因为它**不会认错人**——fd 一旦拿到，永远指向那个进程，pid 被复用也不影响。Go 的 `os.NewFile` + `SyscallConn().Read` 能把它接到运行时的网络轮询器上，不占线程。

次序有讲究：**先** `pidfd_open`，**再**核对一遍身份。反过来的话，两步之间进程死了、pid 被复用，我们拿到的 fd 就指向了别人。内核太旧、或者系统调用被禁（沙箱里常见）时，退化为每 100 毫秒检查一次 `(pid, starttime)`。

等待本身有一个必须小心的地方，也是我在压力测试里踩到的：领头进程被 `SIGKILL` 之后，在父进程 `wait` 之前它是**僵尸**；而 pidfd 的可读通知是内核在进程退出时给的，理论上可靠，但我用 `-race -count=80` 跑清场测试时有大约 1/80 的概率"领头进程退了、`Done` 迟迟不关"。原因我没有完全查清——与其赌内核/运行时的边角行为，不如多加一道保险：**每 500 毫秒从等待中醒一次，核对一遍身份**。最坏情况是晚半秒发现，而不是永远等下去、让 worker 一直以为容器在跑。（这是一类很实用的防御：对"通知可能丢"的机制，加一个低频的轮询兜底。）

`adoptedProc` 实现了和 `execProc` 同一个 `Proc` 接口：

- `Signal`：先核对身份，再 `kill(-pgid)` 打整个进程组。身份对不上就返回 `ErrExited`，**绝不发信号**；
- `Exit()`：我们不是它的父亲，拿不到真实的退出码——报告 137 并标 `Unknown: true`。这需要在 `ExitStatus` 上加一个字段（下面的补丁）；
- `watch`：等领头进程退出 → `sweepGroup` 清场 → 关闭 `Done`。

**修改 `kube/kubelet/runtime.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
type ExitStatus struct {
	Code   int
	Signal string
}
```

新：

```go
type ExitStatus struct {
	Code   int
	Signal string
	// Unknown 表示这个进程是被 kubelet 重启后"认领"来的：我们不是它的父进程，拿不到真实的退出码，
	// Code 只是约定俗成的 137。
	Unknown bool
}
```

**新建 `kube/kubelet/adopt.go`**

```go
package kubelet

import (
	"errors"
	"os"
	"sync/atomic"
	"syscall"
	"time"
)

// sysPidfdOpen 是 pidfd_open(2) 的系统调用号（所有架构统一为 434，Linux 5.3 起）。标准库的 syscall 包没有导出它。
const sysPidfdOpen = 434

// noPidfd 为 true 时退回到轮询 /proc。测试里用它把两条路径都跑一遍。
// （用原子变量：前一个测试遗留的监视 goroutine 可能还在读它。）
var noPidfd atomic.Bool

// pollNanos 是轮询 /proc 的间隔（纳秒）。
var pollNanos atomic.Int64

// pidfdRecheck 是等 pidfd 时周期性核对身份的间隔。
const pidfdRecheck = 500 * time.Millisecond

func init() { pollNanos.Store(int64(100 * time.Millisecond)) }

// adoptedProc 是 kubelet 重启后"认领"来的进程：它不是我们启动的，所以不是我们的子进程。
//
// 这带来三个后果，都是和 execProc 不同的地方：
//
//  1. 不能 wait(2)。只有父进程才能等子进程退出并拿到退出码。认领来的进程，我们既等不了，也拿不到它的退出码——
//     只能知道"它没了"。所以 Exit() 报告的是 137 + Unknown（真实的 kubelet 在这种情况下报告的也是
//     ContainerStatusUnknown / 137）。
//  2. 等待要用别的办法：pidfd（内核 5.3 起）可以放进 epoll，进程退出时变为可读，不需要轮询；
//     不支持就退回到每 100ms 读一次 /proc。
//  3. 每次发信号前都要重新核对身份，防止在我们不注意的时候 pid 已经被别人复用了。
type adoptedProc struct {
	id   procID
	uid  string
	done chan struct{}
}

// adoptProc 认领一个进程并开始监视它。调用者应该已经确认过 id.alive()。
func adoptProc(id procID, uid string) *adoptedProc {
	p := &adoptedProc{id: id, uid: uid, done: make(chan struct{})}
	go p.watch()
	return p
}

func (p *adoptedProc) PID() int              { return p.id.PID }
func (p *adoptedProc) Done() <-chan struct{} { return p.done }
func (p *adoptedProc) Exit() ExitStatus {
	return ExitStatus{Code: 137, Signal: "unknown", Unknown: true}
}

// Signal 把信号发给整个进程组——但只有确认领头的进程还是当初那个进程时才发。
// （检查和发送之间理论上还有一个极小的窗口；要完全关上它需要 pidfd_send_signal，且要求领头进程仍然存活——
// 而领头进程存活期间，内核保证这个进程组号不会被分配给别的组，所以窗口实际上只存在于"领头进程恰好在这一微秒退出"。）
func (p *adoptedProc) Signal(sig syscall.Signal) error {
	select {
	case <-p.done:
		return ErrExited
	default:
	}
	if !p.id.alive() {
		return ErrExited
	}
	return syscall.Kill(-p.id.PID, sig)
}

// watch 等领头进程退出，清理同组的残留进程，然后关闭 done。
func (p *adoptedProc) watch() {
	defer close(p.done)
	if noPidfd.Load() || !p.waitPidfd() {
		for p.id.alive() {
			time.Sleep(time.Duration(pollNanos.Load()))
		}
	}
	sweepGroup(p.id.PID, p.uid) // 对应 execProc.wait 里"主进程一退出就清同组"
}

// waitPidfd 用 pidfd 等进程退出。返回 false 表示这条路走不通（内核太老、没有权限……），调用者退回轮询。
func (p *adoptedProc) waitPidfd() bool {
	fd, _, errno := syscall.Syscall(sysPidfdOpen, uintptr(p.id.PID), uintptr(syscall.O_NONBLOCK), 0)
	if errno != 0 {
		return false
	}
	f := os.NewFile(fd, "pidfd")
	defer f.Close()
	// 先打开 pidfd，再核对身份：pidfd 一旦打开，就指向打开那一刻的那个进程，之后 pid 被复用也不会变。
	// 反过来（先核对再打开）中间有窗口，pid 可能恰好在这时被复用，我们就会等着一个无关的进程。
	if !p.id.alive() {
		return true
	}
	rc, err := f.SyscallConn()
	if err != nil {
		return false
	}
	// 带超时地等：每 500ms 醒来核对一次身份。pidfd 的可读通知本身是可靠的，这里是腰带加背带——
	// 万一漏掉一次唤醒，最坏也只是晚半秒发现，而不是永远等下去，让 worker 一直以为容器还在跑。
	for p.id.alive() {
		f.SetReadDeadline(time.Now().Add(pidfdRecheck))
		first := true
		// RawConn.Read 的语义：f 返回 false 就等到 fd 可读再调用一次。第一次返回 false，就是"等到可读"。
		// pidfd 在进程退出时变为可读。
		err = rc.Read(func(uintptr) bool {
			if first {
				first = false
				return false
			}
			return true
		})
		if err == nil {
			return true
		}
		if !errors.Is(err, os.ErrDeadlineExceeded) {
			return false
		}
	}
	return true
}
```

**新建 `kube/kubelet/adopt_test.go`**

```go
package kubelet

import (
	"os"
	"os/exec"
	"strconv"
	"syscall"
	"testing"
	"time"
)

// 两条等待路径都要测：pidfd（内核支持时）和轮询 /proc（退路）。
func eachWaitMode(t *testing.T, f func(t *testing.T)) {
	for _, pidfd := range []bool{true, false} {
		name := "轮询/proc"
		if pidfd {
			name = "pidfd"
		}
		t.Run(name, func(t *testing.T) {
			oldPoll := pollNanos.Load()
			noPidfd.Store(!pidfd)
			pollNanos.Store(int64(10 * time.Millisecond))
			t.Cleanup(func() { noPidfd.Store(false); pollNanos.Store(oldPoll) })
			f(t)
		})
	}
}

func TestAdoptedProcNoticesExitEvenWhileTheCorpseIsUnreaped(t *testing.T) {
	eachWaitMode(t, func(t *testing.T) {
		cmd := exec.Command("sleep", "300")
		cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true}
		if err := cmd.Start(); err != nil {
			t.Fatal(err)
		}
		id := captureID(cmd.Process.Pid)
		ap := adoptProc(id, "u1")
		never(t, 150*time.Millisecond, "进程还活着，Done 不该关闭", func() bool {
			select {
			case <-ap.Done():
				return true
			default:
				return false
			}
		})
		cmd.Process.Kill() // 不 Wait：尸体还在（僵尸），但进程已经退出
		select {
		case <-ap.Done():
		case <-time.After(3 * time.Second):
			t.Fatal("进程退出了（虽然还是僵尸），应该被发现")
		}
		if ex := ap.Exit(); ex.Code != 137 || !ex.Unknown {
			t.Fatalf("认领来的进程拿不到真实退出码: %+v", ex)
		}
		cmd.Wait()
	})
}

func TestAdoptedProcRefusesToSignalAnImpostor(t *testing.T) {
	cmd := exec.Command("sleep", "300")
	cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true}
	if err := cmd.Start(); err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() { cmd.Process.Kill(); cmd.Wait() })
	id := captureID(cmd.Process.Pid)
	// 状态文件说"pid 是 X、启动时刻是 T"，但现在这个 pid 上的进程启动时刻不是 T——pid 被复用了。
	// （直接构造而不是 adoptProc：后者发现身份对不上会立刻把自己标成"已退出"，那就测不到 Signal 本身的检查。）
	p := &adoptedProc{id: procID{PID: id.PID, StartTicks: id.StartTicks + 1}, uid: "u", done: make(chan struct{})}
	if err := p.Signal(syscall.SIGKILL); err != ErrExited {
		t.Fatalf("身份对不上应该拒绝: %v", err)
	}
	time.Sleep(50 * time.Millisecond)
	if !id.alive() {
		t.Fatal("无关的进程被误杀了")
	}
}

func TestAdoptedProcSignalReachesTheWholeGroup(t *testing.T) {
	eachWaitMode(t, func(t *testing.T) {
		// 子进程用 env -i 清掉了环境（没有 POD_UID 标记），所以领头进程退出后的残留清理不会碰它——
		// 它能死，只能是因为信号发给了整个进程组。
		cmd, r := startGroup(t, "u2", "env -i sleep 300 & echo $!; wait")
		child := readPID(t, r)
		childID := captureID(child)
		leader := captureID(cmd.Process.Pid)
		ap := adoptProc(leader, "u2")
		if err := ap.Signal(syscall.SIGTERM); err != nil {
			t.Fatal(err)
		}
		select {
		case <-ap.Done():
		case <-time.After(3 * time.Second):
			t.Fatal("发了 SIGTERM 之后领头进程应该退出")
		}
		eventually(t, "同组的子进程也被信号杀死", func() bool { return !childID.alive() })
		if err := ap.Signal(syscall.SIGTERM); err != ErrExited {
			t.Fatalf("退出之后再发信号应该返回 ErrExited: %v", err)
		}
		cmd.Wait()
	})
}

func TestAdoptedProcSweepsStragglersButOnlyTheOnesCarryingTheMarker(t *testing.T) {
	eachWaitMode(t, func(t *testing.T) {
		// 领头进程是最后 exec 出来的 sleep 302；组里另有两个后台进程，一个带标记，一个环境被清空。
		cmd, r := startGroup(t, "u3", "sleep 300 & echo $!; env -i sleep 301 & echo $!; exec sleep 302")
		marked, bare := readPID(t, r), readPID(t, r)
		markedID, bareID := captureID(marked), captureID(bare)
		t.Cleanup(func() { syscall.Kill(bare, syscall.SIGKILL) })
		leader := captureID(cmd.Process.Pid)
		// 等三个进程都 exec 完成：env -i 在 exec 之前环境里还带着标记，那时扫描会误以为它是我们的。
		for pid, cl := range map[int]string{leader.PID: "sleep\x00302\x00", marked: "sleep\x00300\x00", bare: "sleep\x00301\x00"} {
			eventually(t, "进程已经 exec 完成", func() bool {
				b, _ := os.ReadFile("/proc/" + strconv.Itoa(pid) + "/cmdline")
				return string(b) == cl
			})
		}
		ap := adoptProc(leader, "u3")
		syscall.Kill(leader.PID, syscall.SIGKILL) // 只杀领头进程，不杀组：它的子进程变成残留
		select {
		case <-ap.Done():
		case <-time.After(3 * time.Second):
			t.Fatal("领头进程退出后应该关闭 Done")
		}
		eventually(t, "带标记的残留被清掉", func() bool { return !markedID.alive() })
		if !bareID.alive() {
			t.Fatal("没有标记的进程不是我们的，不能杀")
		}
		cmd.Wait()
	})
}
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/kubelet/ && go test -race -count=1 -v -run 'TestAdoptedProc' ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestAdoptedProcNoticesExitEvenWhileTheCorpseIsUnreaped
=== RUN   TestAdoptedProcNoticesExitEvenWhileTheCorpseIsUnreaped/pidfd
=== RUN   TestAdoptedProcNoticesExitEvenWhileTheCorpseIsUnreaped/轮询/proc
--- PASS: TestAdoptedProcNoticesExitEvenWhileTheCorpseIsUnreaped (0.33s)
    --- PASS: TestAdoptedProcNoticesExitEvenWhileTheCorpseIsUnreaped/pidfd (0.16s)
    --- PASS: TestAdoptedProcNoticesExitEvenWhileTheCorpseIsUnreaped/轮询/proc (0.17s)
=== RUN   TestAdoptedProcRefusesToSignalAnImpostor
--- PASS: TestAdoptedProcRefusesToSignalAnImpostor (0.05s)
=== RUN   TestAdoptedProcSignalReachesTheWholeGroup
=== RUN   TestAdoptedProcSignalReachesTheWholeGroup/pidfd
=== RUN   TestAdoptedProcSignalReachesTheWholeGroup/轮询/proc
--- PASS: TestAdoptedProcSignalReachesTheWholeGroup (0.03s)
    --- PASS: TestAdoptedProcSignalReachesTheWholeGroup/pidfd (0.01s)
    --- PASS: TestAdoptedProcSignalReachesTheWholeGroup/轮询/proc (0.02s)
=== RUN   TestAdoptedProcSweepsStragglersButOnlyTheOnesCarryingTheMarker
=== RUN   TestAdoptedProcSweepsStragglersButOnlyTheOnesCarryingTheMarker/pidfd
=== RUN   TestAdoptedProcSweepsStragglersButOnlyTheOnesCarryingTheMarker/轮询/proc
--- PASS: TestAdoptedProcSweepsStragglersButOnlyTheOnesCarryingTheMarker (0.54s)
    --- PASS: TestAdoptedProcSweepsStragglersButOnlyTheOnesCarryingTheMarker/pidfd (0.52s)
    --- PASS: TestAdoptedProcSweepsStragglersButOnlyTheOnesCarryingTheMarker/轮询/proc (0.02s)
PASS
ok  	example.com/miniosb/kube/kubelet	1.981s
```

测试里的几个设计：

- `eachWaitMode`：每个测试在 **pidfd 和轮询两种模式**下各跑一遍。一种模式只在新内核上测，另一种在旧内核上才会走到——不在 CI 里都跑，退化路径就等于没有测试。
- `...NoticesExitEvenWhileTheCorpseIsUnreaped`：被杀的领头进程是僵尸，测试故意不 `wait` 它，`Done` 仍然要关闭。
- `...RefusesToSignalAnImpostor`：构造一个"pid 对、starttime 错"的身份，`Signal` 必须拒绝。
- `...SweepsStragglersButOnlyTheOnesCarryingTheMarker`：进程组里有三个进程——领头一个、普通后台子进程一个、`env -i` 启动的（**清空了环境，没有 `POD_UID` 标记**）一个。领头退出后，带标记的被清掉，不带标记的**必须活着**。这条正面证明"标记"不是摆设。
    - 有一个竞态值得记录：`env -i sleep 301 &` 在 `fork` 之后、`exec` 完成之前，那个进程的环境还是父 shell 的（**带**标记）。测试要等三个进程都 `exec` 完成（看 `/proc/<pid>/cmdline`）才能继续，否则会随机地"清掉了不该清的"。

## 第 3 步：状态文件——原子地写下"做到哪里了"

每个 Pod 一个目录 `<RootDir>/pods/<uid>/state.json`，内容是 `savedPod`：开机 ID、Pod 的名字和 UID、端口、每个容器的 `(pid, starttime)`、启动/结束时间、重启次数，以及**亲眼看着它退出时的退出码**（有退出码说明是真的；没有则表示"最后记录时它在运行"）。

API 里的 Pod 对象告诉我们"应该是什么样"，这份文件告诉我们"上次做到了哪里"——两者缺一不可。

**写文件必须是原子的。** 直接 `os.WriteFile` 覆盖，如果写到一半崩溃，读者看到的是半个 JSON，而我们恰恰是在崩溃之后才会读它。标准做法：

1. 写到 `state.json.tmp`；
2. `fsync` 文件（数据落盘）；
3. `rename` 覆盖 `state.json`（同一文件系统内原子）；
4. `fsync` 目录（让改名本身落盘）。

任一步之前崩溃，读者看到的都是完整的旧文件，外加一个无害的 `.tmp`。测试钩子 `beforeRename` 让测试在"写完临时文件、还没改名"这一刻模拟崩溃。

**读文件要宽容，但不能破坏。** 读不懂的文件（损坏、版本不对、目录名和文件里的 UID 不一致）只记一行日志，**不删除**：删了，对应的进程就永远没人认识；留着，至少还能人工排查。上次崩溃遗留的 `.tmp` 则可以放心清掉。

**新建 `kube/kubelet/state.go`**

```go
package kubelet

import (
	"encoding/json"
	"os"
	"path/filepath"
	"strings"
	"time"
)

const stateFileName = "state.json"

// savedCtr 是一个容器留在状态文件里的记录。
type savedCtr struct {
	Name       string    `json:"name"`
	Init       bool      `json:"init,omitempty"`
	PID        int       `json:"pid,omitempty"`
	StartTicks uint64    `json:"startTicks,omitempty"`
	StartedAt  time.Time `json:"startedAt"`
	FinishedAt time.Time `json:"finishedAt"`
	ExitCode   *int      `json:"exitCode,omitempty"` // 非 nil：我们亲眼看着它退出的，退出码是真的
	Signal     string    `json:"signal,omitempty"`
	StartErr   bool      `json:"startErr,omitempty"`
	Restarts   int       `json:"restarts,omitempty"`
}

// savedPod 是 <RootDir>/pods/<uid>/state.json 的内容：kubelet 重启后重建世界所需要的最少信息。
// API 里的 Pod 对象告诉我们"应该是什么样"，这份文件告诉我们"上次做到了哪里"。
type savedPod struct {
	Version    int            `json:"version"`
	BootID     string         `json:"bootID"`
	Namespace  string         `json:"namespace"`
	Name       string         `json:"name"`
	UID        string         `json:"uid"`
	StartTime  time.Time      `json:"startTime"`
	Ports      map[string]int `json:"ports,omitempty"`
	Containers []savedCtr     `json:"containers"`
}

// beforeRename 是测试钩子：模拟"写完临时文件、还没改名时崩溃"。
var beforeRename func()

// atomicWrite 原子地替换文件内容：读者要么看到完整的旧内容，要么看到完整的新内容，永远不会看到写了一半的。
//
// 步骤：写临时文件 → fsync 文件 → rename 覆盖目标 → fsync 目录。
// rename 在同一个文件系统内是原子的；fsync 保证崩溃（断电）之后不会出现"改名成功了，但内容还没落盘"的空文件。
// 如果在 rename 之前崩溃，目标文件仍然是旧版本，只多出一个无害的 .tmp。
func atomicWrite(path string, data []byte) error {
	tmp := path + ".tmp"
	f, err := os.OpenFile(tmp, os.O_WRONLY|os.O_CREATE|os.O_TRUNC, 0o644)
	if err != nil {
		return err
	}
	if _, err = f.Write(data); err == nil {
		err = f.Sync()
	}
	if cerr := f.Close(); err == nil {
		err = cerr
	}
	if err != nil {
		os.Remove(tmp)
		return err
	}
	if beforeRename != nil {
		beforeRename()
	}
	if err := os.Rename(tmp, path); err != nil {
		return err
	}
	if d, err := os.Open(filepath.Dir(path)); err == nil {
		d.Sync()
		d.Close()
	}
	return nil
}

// loadStates 读出 RootDir 下所有 Pod 的状态文件，key 是 Pod UID。
// 读不懂的文件只记日志、不删除：删掉它就等于把对应进程永远变成了没人认识的孤儿，留着它至少还能人工排查。
func loadStates(root string, logf func(string, ...any)) map[string]*savedPod {
	out := map[string]*savedPod{}
	dirs, _ := os.ReadDir(filepath.Join(root, "pods"))
	for _, d := range dirs {
		dir := filepath.Join(root, "pods", d.Name())
		os.Remove(filepath.Join(dir, stateFileName+".tmp")) // 上次在 rename 之前崩溃留下的
		b, err := os.ReadFile(filepath.Join(dir, stateFileName))
		if err != nil {
			continue
		}
		var sp savedPod
		if err := json.Unmarshal(b, &sp); err != nil || sp.UID == "" || sp.UID != d.Name() || sp.Version != 1 {
			logf("kubelet: ignoring unreadable state file in %s: %v", dir, err)
			continue
		}
		out[sp.UID] = &sp
	}
	return out
}

// podKey 用于日志。
func (s *savedPod) podKey() string { return strings.Join([]string{s.Namespace, s.Name}, "/") }
```

**新建 `kube/kubelet/state_test.go`**

```go
package kubelet

import (
	"encoding/json"
	"os"
	"path/filepath"
	"testing"
	"time"
)

func writeState(t *testing.T, root string, dirName string, sp savedPod) string {
	t.Helper()
	dir := filepath.Join(root, "pods", dirName)
	if err := os.MkdirAll(dir, 0o755); err != nil {
		t.Fatal(err)
	}
	b, _ := json.Marshal(sp)
	p := filepath.Join(dir, stateFileName)
	if err := os.WriteFile(p, b, 0o644); err != nil {
		t.Fatal(err)
	}
	return p
}

func TestStateRoundTrip(t *testing.T) {
	root := t.TempDir()
	code := 3
	want := savedPod{
		Version: 1, BootID: "boot-1", Namespace: "default", Name: "web", UID: "uid-1",
		StartTime: time.Date(2026, 1, 2, 3, 4, 5, 0, time.UTC), Ports: map[string]int{"http": 20001},
		Containers: []savedCtr{{Name: "app", PID: 42, StartTicks: 999, Restarts: 2}, {Name: "init", Init: true, ExitCode: &code, Signal: "x"}},
	}
	dir := filepath.Join(root, "pods", "uid-1")
	os.MkdirAll(dir, 0o755)
	b, _ := json.Marshal(want)
	if err := atomicWrite(filepath.Join(dir, stateFileName), b); err != nil {
		t.Fatal(err)
	}
	got := loadStates(root, t.Logf)["uid-1"]
	if got == nil || got.Name != "web" || got.Ports["http"] != 20001 || len(got.Containers) != 2 ||
		got.Containers[0].StartTicks != 999 || *got.Containers[1].ExitCode != 3 || !got.StartTime.Equal(want.StartTime) {
		t.Fatalf("round trip = %+v", got)
	}
}

// 写状态文件的过程中崩溃（断电、被 kill -9），读者必须还能读到上一个完整的版本。
func TestAtomicWriteNeverExposesAHalfWrittenFile(t *testing.T) {
	path := filepath.Join(t.TempDir(), stateFileName)
	if err := atomicWrite(path, []byte(`{"v":"old"}`)); err != nil {
		t.Fatal(err)
	}
	var seen string
	beforeRename = func() { // 此刻：新内容已经写进临时文件，但还没改名
		b, _ := os.ReadFile(path)
		seen = string(b)
	}
	t.Cleanup(func() { beforeRename = nil })
	if err := atomicWrite(path, []byte(`{"v":"new"}`)); err != nil {
		t.Fatal(err)
	}
	if seen != `{"v":"old"}` {
		t.Fatalf("改名之前目标文件应该仍是旧版本完整内容，实际: %q", seen)
	}
	if b, _ := os.ReadFile(path); string(b) != `{"v":"new"}` {
		t.Fatalf("改名之后应该是新内容: %q", b)
	}
	if _, err := os.Stat(path + ".tmp"); !os.IsNotExist(err) {
		t.Fatal("改名之后不该留下临时文件")
	}
}

func TestLoadStatesIgnoresGarbageButDoesNotDeleteIt(t *testing.T) {
	root := t.TempDir()
	good := savedPod{Version: 1, UID: "good", Namespace: "default", Name: "g"}
	writeState(t, root, "good", good)
	// 崩溃留下的临时文件：应该被清理。
	os.WriteFile(filepath.Join(root, "pods", "good", stateFileName+".tmp"), []byte("{half"), 0o644)
	// 内容损坏。
	corrupt := writeState(t, root, "corrupt", savedPod{})
	os.WriteFile(corrupt, []byte("{not json"), 0o644)
	// 目录名和里面的 UID 对不上（被人手动拷贝过？）。
	writeState(t, root, "dirname", savedPod{Version: 1, UID: "other", Namespace: "default", Name: "x"})
	// 未知版本：不敢解释。
	writeState(t, root, "v2", savedPod{Version: 2, UID: "v2"})
	// 没有状态文件的目录（比如只创建了日志目录）。
	os.MkdirAll(filepath.Join(root, "pods", "empty"), 0o755)

	got := loadStates(root, t.Logf)
	if len(got) != 1 || got["good"] == nil {
		t.Fatalf("只有完好的那份该被读出来: %v", got)
	}
	if _, err := os.Stat(corrupt); err != nil {
		t.Fatal("读不懂的状态文件不能删：删了就再也没有人知道那些进程的存在，留着至少可以人工排查")
	}
	if _, err := os.Stat(filepath.Join(root, "pods", "good", stateFileName+".tmp")); !os.IsNotExist(err) {
		t.Fatal("崩溃遗留的临时文件应该被清理")
	}
}
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/kubelet/ && go test -race -count=1 -v -run 'TestStateRoundTrip|TestAtomicWrite|TestLoadStates' ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestStateRoundTrip
--- PASS: TestStateRoundTrip (0.01s)
=== RUN   TestAtomicWriteNeverExposesAHalfWrittenFile
--- PASS: TestAtomicWriteNeverExposesAHalfWrittenFile (0.00s)
=== RUN   TestLoadStatesIgnoresGarbageButDoesNotDeleteIt
    state.go:91: kubelet: ignoring unreadable state file in /tmp/TestLoadStatesIgnoresGarbageButDoesNotDeleteIt1760437407/001/pods/corrupt: invalid character 'n' looking for beginning of object key string
    state.go:91: kubelet: ignoring unreadable state file in /tmp/TestLoadStatesIgnoresGarbageButDoesNotDeleteIt1760437407/001/pods/dirname: <nil>
    state.go:91: kubelet: ignoring unreadable state file in /tmp/TestLoadStatesIgnoresGarbageButDoesNotDeleteIt1760437407/001/pods/v2: <nil>
--- PASS: TestLoadStatesIgnoresGarbageButDoesNotDeleteIt (0.00s)
PASS
ok  	example.com/miniosb/kube/kubelet	1.052s
```

## 第 4 步：端口——认领的 Pod 要保住自己的端口

O.17 的端口分配器每次启动都从池子里随机挑空闲端口。认领一个正在运行的 Pod 时，它的进程已经**占着**那些端口了（而且探针要用）：不能重新分配，必须**原样预订**。新增 `Reserve(owner, ports)`：要么全部预订成功，要么一个都不占（冲突就整体失败，不留下半截状态）。如果这一步漏了，新来的 Pod 会拿到同一个端口号，两个进程抢一个端口。

**修改 `kube/kubelet/ports.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
// Release 归还 owner 占用的所有端口。
```

新：

```go
// Reserve 为 owner 登记一组**已经确定**的端口——kubelet 重启后认领进程时用。
// 它不检查端口当前能不能监听：占着这个端口的往往正是那个被认领的进程。
// 但如果号码已经属于别的 owner，就必须失败，并且一个都不占。
func (a *PortAllocator) Reserve(owner string, ports map[string]int) (map[string]int, error) {
	a.mu.Lock()
	defer a.mu.Unlock()
	if _, dup := a.byOwner[owner]; dup {
		return nil, fmt.Errorf("kubelet: ports for %q already allocated", owner)
	}
	var taken []int
	for name, p := range ports {
		if other, used := a.byPort[p]; used {
			for _, t := range taken {
				delete(a.byPort, t)
			}
			return nil, fmt.Errorf("kubelet: port %d (%s) of %q is already held by %q", p, name, owner, other)
		}
		a.byPort[p] = owner
		taken = append(taken, p)
	}
	a.byOwner[owner] = taken
	out := make(map[string]int, len(ports))
	for n, p := range ports {
		out[n] = p
	}
	return out, nil
}

// Release 归还 owner 占用的所有端口。
```

**新建 `kube/kubelet/ports_reserve_test.go`**

```go
package kubelet

import "testing"

func TestReserveClaimsExactlyTheGivenPortsAtomically(t *testing.T) {
	a := NewPortAllocator(30000, 30100)
	got, err := a.Reserve("web", map[string]int{"http": 30007, "grpc": 30042})
	if err != nil || got["http"] != 30007 || got["grpc"] != 30042 {
		t.Fatalf("Reserve = %v, %v", got, err)
	}
	if a.InUse() != 2 {
		t.Fatalf("InUse = %d", a.InUse())
	}
	// 之后的分配不能拿到这两个号码。
	for i := 0; i < 30; i++ {
		m, err := a.Allocate("other-"+string(rune('a'+i)), []string{"p"})
		if err != nil {
			t.Fatal(err)
		}
		if p := m["p"]; p == 30007 || p == 30042 {
			t.Fatalf("端口 %d 已经预订给了 web", p)
		}
	}
	// 冲突：号码已属于别人。必须整体失败，且一个都不占。
	before := a.InUse()
	if _, err := a.Reserve("db", map[string]int{"x": 30090, "y": 30007}); err == nil {
		t.Fatal("30007 已被 web 持有，应该失败")
	}
	if a.InUse() != before || len(a.Of("db")) != 0 {
		t.Fatal("失败的预订不能留下任何占用")
	}
	if _, err := a.Reserve("web", map[string]int{"z": 30099}); err == nil {
		t.Fatal("同一个 owner 不能重复预订")
	}
	a.Release("web")
	if _, err := a.Reserve("db", map[string]int{"x": 30007}); err != nil {
		t.Fatalf("释放之后应该可以预订: %v", err)
	}
}
```

## 第 5 步：接线——kubelet 与 worker

补丁分两处。

**Kubelet 级别**（`kubelet.go`）：

- `New` 里读一次开机 ID；
- `Run` 里，**在处理任何 Pod 事件之前**先 `loadSaved()` 把磁盘上的状态读进内存；
- 创建 worker 时 `takeSaved(uid)`——取走即"这个 Pod 由它的 worker 负责认领"，只能取一次；
- informer 同步完成**之后**才 `gcOrphans`。不等同步就判断"API 里没有"，会把每一个 Pod 都当成孤儿杀掉；
- `Stats` 增加 `Adopted` / `Orphans` 计数，测试用它们断言。

**孤儿的判据是 UID + 节点，不是名字。** `ns/name` 相同的 Pod 被删了重建，是另一个 Pod，旧进程不属于它；Pod 被改绑到别的节点同理。判定和"worker 取走状态"在同一把锁下完成，每份状态只会被其中一方处理——否则可能出现"worker 刚认领，GC 又把它杀了"。

**Worker 级别**（`worker.go`）：

- 启动的每一个进程之后（成功或失败）、每一次进程退出之后都 `persist()`。**退出码只有退出的那一刻才拿得到**，不写下来，重启后已经成功的 init 容器就会被重跑；
- `prepare` 时，如果有状态文件就用 `Reserve` 保住原来的端口，然后 `adopt()` 恢复各个容器；
- 如果 Pod 在 kubelet 重启时**正好处于删除中**，要先 `prepare`（认领）再终止——否则 worker 手里没有进程句柄，终止了个寂寞，进程继续在后台跑；
- 容器在 kubelet 不在的时候死了：退出码未知，`Reason = ContainerStatusUnknown`（这个名字就是 Kubernetes 的）。

`recover.go` 是核心逻辑，`adopt()` 里每个容器只有四种可能：从没启动过 / 亲眼看着退出的 / 运行中且身份对得上（认领）/ 运行中但进程没了（退出码未知）。注意**同一次开机**这个条件：开机 ID 不同，所有记录作废，一律按"进程没了"处理，也**不去杀**——那个 pid 现在是谁的，天知道。

**修改 `kube/kubelet/kubelet.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
type Stats struct{ Starts, StatusReads, StatusWrites, NodeStatusWrites int64 }
```

新：

```go
type Stats struct{ Starts, StatusReads, StatusWrites, NodeStatusWrites, Adopted, Orphans int64 }
```

旧：

```go
NodeStatusWrites: k.nodeWrites.Load()}
```

新：

```go
NodeStatusWrites: k.nodeWrites.Load(), Adopted: k.adopted.Load(), Orphans: k.orphans.Load()}
```

旧：

```go
	starts, reads, writes, nodeWrites atomic.Int64

```

新：

```go
	starts, reads, writes, nodeWrites, adopted, orphans atomic.Int64

	boot  string // 本次开机的 ID：状态文件里记的开机 ID 不同，说明上一次开机留下的进程不可能还在
	smu   sync.Mutex
	saved map[string]*savedPod // 上一次运行留下的状态文件（按 Pod UID），等着被 worker 认领或被当作孤儿清理

```

旧：

```go
	k.sw = &statusWriter{res: opt.Client.Resource("pods"), reads: &k.reads, writes: &k.writes}

```

新：

```go
	k.sw = &statusWriter{res: opt.Client.Resource("pods"), reads: &k.reads, writes: &k.writes}
	k.boot = bootID()

```

旧：

```go
	k.wg.Add(1)
	go func() { defer k.wg.Done(); k.nodeLoop(ctx) }()

```

新：

```go
	k.loadSaved() // 在处理任何 Pod 事件之前：worker 创建时要能取到自己的状态
	k.wg.Add(1)
	go func() { defer k.wg.Done(); k.nodeLoop(ctx) }()

```

旧：

```go
	inf.Run(ctx)
	k.wg.Wait()
```

新：

```go
	k.wg.Add(1)
	go func() {
		defer k.wg.Done()
		if inf.WaitForSync(ctx) { // 缓存没同步完就判断"API 里没有"，会把所有 Pod 都当成孤儿
			k.gcOrphans(inf)
		}
	}()
	inf.Run(ctx)
	k.wg.Wait()
```

旧：

```go
	w := newWorker(k, o, spec)
	k.workers[uid] = w
```

新：

```go
	w := newWorker(k, o, spec)
	w.saved = k.takeSaved(uid)
	k.workers[uid] = w
```

旧：

```go
// onDelete 处理对象从 API 里彻底消失
```

新：

```go
// podNode 返回 Pod 绑定的节点名（没有绑定或解析失败返回空串）。
func podNode(o *api.Object) string {
	var spec core.PodSpec
	if json.Unmarshal(o.Spec, &spec) != nil {
		return ""
	}
	return spec.NodeName
}

// onDelete 处理对象从 API 里彻底消失
```

**修改 `kube/kubelet/worker.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	proc      Proc

```

新：

```go
	proc      Proc
	id        procID // 进程身份（pid + 启动时刻），写进状态文件，kubelet 重启后凭它认领

```

旧：

```go
	prepared     bool

```

新：

```go
	prepared     bool
	saved        *savedPod // 上一次运行留下的状态文件；prepare 时认领，只用一次

```

旧：

```go
	if pod.Metadata.DeletionTimestamp != nil {
		return w.terminate(ctx, pod)
	}
```

新：

```go
	if pod.Metadata.DeletionTimestamp != nil {
		if w.saved != nil {
			w.prepare() // kubelet 重启时 Pod 已经在被删除：也得先认领上次的进程，才有东西可以停
		}
		return w.terminate(ctx, pod)
	}
```

旧：

```go
	w.startTime = w.k.clock.Now()
	w.dir = filepath.Join
```

新：

```go
	w.startTime = w.k.clock.Now()
	if w.saved != nil {
		w.startTime = w.saved.StartTime
	}
	w.dir = filepath.Join
```

旧：

```go
		w.ports, err = w.k.ports.Allocate(w.uid, names)
	}
	if err != nil {
		w.fail("FailedPrepare", err.Error())
	}
}
```

新：

```go
		if w.saved != nil && len(w.saved.Ports) > 0 {
			w.ports, err = w.k.ports.Reserve(w.uid, w.saved.Ports) // 原来是哪些端口，还是哪些
		} else {
			w.ports, err = w.k.ports.Allocate(w.uid, names)
		}
	}
	if err != nil {
		w.fail("FailedPrepare", err.Error())
		return
	}
	w.adopt()
	w.persist()
}
```

旧：

```go
		c.started, c.finished = now, now
		return
	}
```

新：

```go
		c.started, c.finished, c.id = now, now, procID{}
		w.persist()
		return
	}
```

旧：

```go
	c.started = now
	c.killReason, c.killAt, c.readyReported = "", time.Time{}, false
```

新：

```go
	c.started, c.id = now, captureID(p.PID())
	c.killReason, c.killAt, c.readyReported = "", time.Time{}, false
```

旧：

```go
	go func() {
		<-p.Done()
		w.notify()
	}()
```

新：

```go
	w.persist() // 进程一启动就记下它的身份；记之前崩溃，这个进程就没人认识了（见"缺口"）
	go func() {
		<-p.Done()
		w.notify()
	}()
```

旧：

```go
			c.stopProbes() // 容器没了，探针也没有意义了
			w.dirty = true
```

新：

```go
			c.stopProbes() // 容器没了，探针也没有意义了
			w.dirty = true
			w.persist() // 退出码只有这一刻拿得到：记下来，已经成功的 init 容器重启之后就不会重跑
```

旧：

```go
	} else if c.killReason != "" {
```

新：

```go
	} else if c.exit.Unknown {
		reason = "ContainerStatusUnknown" // kubelet 不在的时候死的：退出码无从得知
	} else if c.killReason != "" {
```

**新建 `kube/kubelet/recover.go`**

```go
package kubelet

import (
	"encoding/json"
	"os"
	"path/filepath"
	"syscall"
	"time"

	"example.com/miniosb/kube/informer"
)

// ---- Kubelet 级别：启动时读状态、认领、清理孤儿 ----

// loadSaved 读出上一次运行留下的所有状态文件。必须在开始处理 Pod 事件之前调用。
func (k *Kubelet) loadSaved() {
	st := loadStates(k.opt.RootDir, k.opt.Logf)
	k.smu.Lock()
	k.saved = st
	k.smu.Unlock()
}

// takeSaved 取走某个 Pod 的状态文件内容（只能取一次）。取走意味着"这个 Pod 由它的 worker 负责认领"。
func (k *Kubelet) takeSaved(uid string) *savedPod {
	k.smu.Lock()
	defer k.smu.Unlock()
	s := k.saved[uid]
	delete(k.saved, uid)
	return s
}

// gcOrphans 清理孤儿：状态文件还在，但 API 里已经没有对应的 Pod 了。
//
// "对应"的判据是 **UID**，不是名字：同名的 Pod 被删除再重建，它是另一个 Pod，旧的进程不属于它。
// 同时还要确认 Pod 仍然绑定在本节点上。
//
// 这一步必须等 informer 缓存同步完成之后再做——缓存没同步完就判断"API 里没有"，会把所有 Pod 都当成孤儿。
// 另一个并发问题：这时 handle 可能正在为存在的 Pod 创建 worker 并取走它们的状态；孤儿的判定和取走
// 在同一把锁下完成，每个状态文件只会被其中一方处理。
func (k *Kubelet) gcOrphans(inf *informer.Informer) {
	k.smu.Lock()
	var orphans []*savedPod
	for uid, sp := range k.saved {
		o, ok := inf.Get(sp.Namespace, sp.Name)
		if ok && o.Metadata.UID == uid && podNode(o) == k.opt.NodeName {
			continue // Pod 还在，等它的 worker 来认领
		}
		orphans = append(orphans, sp)
		delete(k.saved, uid)
	}
	k.smu.Unlock()
	for _, sp := range orphans {
		k.killOrphan(sp)
	}
}

// killOrphan 终止一个孤儿 Pod 的全部进程并回收它的目录。
//
// 直接 SIGKILL，不走优雅终止：孤儿意味着 API 早已宣告这个 Pod 不存在（通常是被强制删除的），
// 宽限期已经用完，而且没有人在等它体面地结束。
func (k *Kubelet) killOrphan(sp *savedPod) {
	same := sp.BootID == k.boot
	for _, sc := range sp.Containers {
		if sc.PID <= 0 || sc.ExitCode != nil {
			continue
		}
		id := procID{PID: sc.PID, StartTicks: sc.StartTicks}
		if same && id.alive() { // 身份对得上才动手：pid 可能早就是别人的了
			syscall.Kill(-id.PID, syscall.SIGKILL)
			for deadline := time.Now().Add(5 * time.Second); id.alive() && time.Now().Before(deadline); {
				time.Sleep(5 * time.Millisecond)
			}
			k.opt.Logf("kubelet: killed orphan process %d of %s (pod no longer exists)", id.PID, sp.podKey())
		}
		sweepGroup(sc.PID, sp.UID) // 领头进程不在了也要找一遍残留
	}
	os.RemoveAll(filepath.Join(k.opt.RootDir, "pods", sp.UID))
	k.orphans.Add(1)
}

// ---- Pod 级别：认领与持久化 ----

// saveCtr 把一个容器的运行记录转成状态文件里的样子。
func (w *podWorker) saveCtr(c *ctr, init bool) savedCtr {
	sc := savedCtr{
		Name: c.spec.Name, Init: init, PID: c.id.PID, StartTicks: c.id.StartTicks,
		StartedAt: c.started, FinishedAt: c.finished, StartErr: c.startErr, Restarts: c.restarts,
	}
	if c.exit != nil {
		code := c.exit.Code
		sc.ExitCode, sc.Signal = &code, c.exit.Signal
	}
	return sc
}

// persist 把这个 Pod 的运行记录原子地写进状态文件。每当进程的启动或退出这类"外部世界发生了变化"的事发生就调用。
func (w *podWorker) persist() {
	if w.dir == "" {
		return
	}
	sp := savedPod{
		Version: 1, BootID: w.k.boot, Namespace: w.ns, Name: w.name, UID: w.uid,
		StartTime: w.startTime, Ports: w.ports,
	}
	for _, c := range w.inits {
		sp.Containers = append(sp.Containers, w.saveCtr(c, true))
	}
	for _, c := range w.mains {
		sp.Containers = append(sp.Containers, w.saveCtr(c, false))
	}
	b, err := json.Marshal(sp)
	if err == nil {
		err = atomicWrite(filepath.Join(w.dir, stateFileName), b)
	}
	if err != nil && !os.IsNotExist(err) { // 目录已经被回收了（Pod 正在被删除）不算错误
		w.k.opt.Logf("kubelet: persist state of %s/%s: %v", w.ns, w.name, err)
	}
}

// adopt 根据上一次留下的状态文件重建各个容器的运行记录。
//
// 每个容器只有四种可能：
//   - 从来没启动过：什么都不用做，advance 会按正常流程启动它；
//   - 我们亲眼看着它退出的（状态文件里有退出码）：原样恢复，已经成功的 init 容器不会重跑；
//   - 记录里是"运行中"，进程身份也对得上：认领，继续监督，**不重启**；
//   - 记录里是"运行中"，但进程已经不在了（或者 pid 被别人复用了）：它在 kubelet 不在的时候死了。
//     退出码无从得知，按 137 / ContainerStatusUnknown 处理，剩下的交给重启策略。
func (w *podWorker) adopt() {
	s := w.saved
	w.saved = nil
	if s == nil {
		return
	}
	sameBoot := s.BootID == w.k.boot
	now := w.k.clock.Now()
	lookup := map[string]*ctr{}
	for _, c := range w.inits {
		lookup["init/"+c.spec.Name] = c
	}
	for _, c := range w.mains {
		lookup["main/"+c.spec.Name] = c
	}
	for _, sc := range s.Containers {
		kind := "main/"
		if sc.Init {
			kind = "init/"
		}
		c := lookup[kind+sc.Name]
		if c == nil {
			continue
		}
		c.restarts, c.started, c.finished, c.startErr = sc.Restarts, sc.StartedAt, sc.FinishedAt, sc.StartErr
		id := procID{PID: sc.PID, StartTicks: sc.StartTicks}
		switch {
		case sc.ExitCode != nil:
			c.exit = &ExitStatus{Code: *sc.ExitCode, Signal: sc.Signal}
		case sc.PID == 0:
			// 从来没启动过
		case sameBoot && id.alive():
			ap := adoptProc(id, w.uid)
			c.proc, c.id = ap, id
			go func() { // 和 startCtr 里一样：进程一退出就叫醒 worker，否则要等到下一个无关事件才会发现
				<-ap.Done()
				w.notify()
			}()
			_, env, dir := w.render(c.spec)
			c.probes = w.startProbes(c, probeTarget{HostIP: w.k.opt.HostIP, Ports: w.ports, Env: env, Dir: dir})
			w.k.adopted.Add(1)
			w.k.opt.Logf("kubelet: adopted process %d of %s/%s/%s", id.PID, w.ns, w.name, c.spec.Name)
		default:
			c.exit, c.finished, c.id = &ExitStatus{Code: 137, Signal: "unknown", Unknown: true}, now, id
			sweepGroup(sc.PID, w.uid) // 领头进程死了，它派生的子进程可能还活着
			w.k.opt.Logf("kubelet: container %s/%s/%s died while kubelet was down", w.ns, w.name, c.spec.Name)
		}
	}
	w.dirty = true
}
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/kubelet/ && go test -race -count=1 -run 'TestReserve' -v ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestReserveClaimsExactlyTheGivenPortsAtomically
--- PASS: TestReserveClaimsExactlyTheGivenPortsAtomically (0.00s)
PASS
ok  	example.com/miniosb/kube/kubelet	1.029s
```

运行：

```bash
go test -race -count=1 ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/kube/kubelet	18.465s
```

全部已有的 kubelet 测试（探针、重启策略、优雅终止、节点循环……）在接线之后仍然通过，说明新逻辑在"没有状态文件"的普通路径上是透明的。

## 第 6 步：重启测试——真的杀掉 kubelet 再起一个

测试夹具 `rlab` 让两个 `Kubelet` 实例共享同一个 `RootDir`、同一个 API server 和同一个假时钟：第一个"死掉"（取消 context、等它退出），第二个"启动"。几个关键点：

- 第一个 kubelet 退出时**不能带走容器进程**——真实的"崩溃"不会优雅地清理。测试用专门的运行时封装让进程在 kubelet 退出后继续存活。
- 同时覆盖**两类**"崩溃"：同一个测试进程里取消 context（快、好调试），以及 `TestAdoptionAfterTheKubeletProcessIsKilled` 里**真的起一个 helper OS 进程跑 kubelet、再 `kill -9` 它**。这两个不等价：进程内的模拟里，旧 kubelet 的 `wait` goroutine 还活着，领头进程一死它就会去杀进程组，把"没人管的残留进程"提前清掉，测不出真问题。

| 测试 | 证明什么 |
| --- | --- |
| `...AdoptsRunningProcessesWithoutRestartingThem` | 重启后 pid 不变、启动次数不增加、`Adopted` 计数 +1；认领之后停止 Pod，进程确实被终止 |
| `...OrphanIsKilledWhenItsPodWasForceDeleted...` | kubelet 不在时 Pod 被强制删除：回来后进程被杀、目录回收 |
| `...RecreatedPodWithTheSameName...` | 同名重建（新 UID）的 Pod **不**继承旧进程；旧进程被当孤儿清掉 |
| `...PodBoundToAnotherNode...` | Pod 改绑别的节点：这里的进程是孤儿 |
| `...ContainerThatDied...UnknownStatus` | Always/Never 两种重启策略：退出码 137、reason `ContainerStatusUnknown`，Always 会重启 |
| `...PidReuseNeverKillsAnUnrelatedProcess` | 状态文件里的 pid 现在是别人：孤儿路径和认领路径都不碰它 |
| `...RebootedHostForgetsTheOldProcesses` / `...DoesNotKillOrphanCandidatesEither` | 开机 ID 变了：不认领、也不杀 |
| `...InitContainersAreNotRerunAfterAKubeletRestart` | 已成功的 init 容器不重跑（靠持久化的退出码） |
| `...PodBeingDeletedWhileTheKubeletRestarts...` | 删除中重启：先认领再终止 |
| `...StragglersOfADeadContainerAreSweptDuringRecovery` | 领头进程在 kubelet 不在时死了，残留子进程在恢复阶段被清掉（用真 helper 进程） |
| `...AdoptionAfterTheKubeletProcessIsKilled` | 真的 `kill -9` kubelet 进程，新 kubelet 认领 |
| `...AdoptedContainersGetTheirProbesBack` | 认领来的容器重新挂上探针 |
| `...AnExitObservedBeforeTheRestartKeepsItsRealExitCode` | 亲眼看着退出的容器：重启后退出码是真的 |

写这组测试时踩过的坑，每一个都说明了设计上的某个点：

- **"pid 复用"和"换了开机"这两个测试第一版杀死了真正的 Pod 进程**——因为真进程身上带着 `POD_UID` 标记，`sweepGroup` 合法地把它清了，测试看到"进程没了"以为是被误杀的无辜者。改成用一个**毫不相关的 bystander 进程**当受害者。教训：测"不该被杀"，受害者必须是和被测系统完全没关系的东西。
- **认领来的进程退出之后 Pod 状态不更新**：`adopt` 漏了一个 goroutine——`<-ap.Done(); w.notify()`。worker 是事件驱动的，没有人叫醒它，就要等下一个无关事件。`startCtr` 里本来就有同样的一段，认领路径漏抄了。
- **`$VOLUME_data` 写成了小写**：环境变量名由卷名转大写得到。
- **全局测试开关的数据竞态**：我最初用包级变量切换 pidfd / 轮询模式，`-race` 立刻报警，改成原子变量。

**新建 `kube/kubelet/restart_test.go`**

```go
package kubelet

import (
	"context"
	"encoding/json"
	"os"
	"os/exec"
	"path/filepath"
	"strconv"
	"strings"
	"syscall"
	"testing"
	"time"

	"example.com/miniosb/internal/kubetest"
	"example.com/miniosb/kube/apiserver"
	"example.com/miniosb/kube/client"
	"example.com/miniosb/kube/core"
)

// rlab 是"同一台机器上 kubelet 反复重启"的实验室：apiserver 和 RootDir 在重启之间保持不变，
// 每次 boot 都是一个全新的 Kubelet 实例（相当于进程重启：内存里的一切都没了，只剩磁盘和还在跑的进程）。
type rlab struct {
	*fixture
	pids []int
}

type instance struct {
	k    *Kubelet
	rt   *trackingRuntime
	stop func()
}

func newRLab(t *testing.T) *rlab {
	t.Helper()
	e := kubetest.New(t, 0, core.NodeResource, core.PodResource, core.LeaseResource)
	l := &rlab{fixture: &fixture{t: t, e: e, root: t.TempDir()}}
	t.Cleanup(func() { // 不管测试成败，不留进程
		for _, pid := range l.pids {
			syscall.Kill(-pid, syscall.SIGKILL)
		}
	})
	return l
}

func (l *rlab) boot() *instance { return l.bootAs("n1") }

func (l *rlab) bootAs(node string) *instance {
	l.t.Helper()
	rt := &trackingRuntime{inner: ExecRuntime{}}
	k, err := New(Options{
		NodeName: node, Client: l.e.Client, Runtime: rt, RootDir: l.root, PortLo: 42000, PortHi: 42500,
		Backoff: BackoffPolicy{Base: 20 * time.Millisecond, Max: 80 * time.Millisecond}, Logf: l.t.Logf,
	})
	if err != nil {
		l.t.Fatal(err)
	}
	ctx, cancel := context.WithCancel(context.Background())
	done := make(chan struct{})
	go func() { k.Run(ctx); close(done) }()
	var stopped bool
	stop := func() {
		if !stopped {
			stopped = true
			cancel()
			<-done
		}
	}
	l.t.Cleanup(stop)
	l.fixture.k, l.fixture.rt = k, rt
	return &instance{k: k, rt: rt, stop: stop}
}

// spawn 登记一个测试里启动的进程，测试结束时清理。
func (l *rlab) track(pids ...int) { l.pids = append(l.pids, pids...) }

func (l *rlab) pidOf(in *instance, pod, ctr string) int {
	l.t.Helper()
	var pid int
	eventually(l.t, "容器已启动", func() bool {
		ps := in.rt.pidsOf("default/" + pod + "/" + ctr)
		if len(ps) == 0 {
			return false
		}
		pid = ps[len(ps)-1]
		return true
	})
	l.track(pid)
	return pid
}

func (l *rlab) running(name string) *core.Pod {
	return l.waitPod(name, "Pod Running", func(p *core.Pod) bool { return p.Status.Phase == core.PhaseRunning && p.Status.Ready() })
}

func (l *rlab) forceDelete(name string) {
	l.t.Helper()
	zero := int64(0)
	if _, err := l.e.Store.DeleteWith("pods", "default", name, apiserver.DeleteOptions{GracePeriodSeconds: &zero}); err != nil {
		l.t.Fatal(err)
	}
}

func (l *rlab) stateFile(uid string) string { return filepath.Join(l.root, "pods", uid, stateFileName) }

func (l *rlab) tamperState(uid string, f func(*savedPod)) {
	l.t.Helper()
	b, err := os.ReadFile(l.stateFile(uid))
	if err != nil {
		l.t.Fatal(err)
	}
	var sp savedPod
	json.Unmarshal(b, &sp)
	f(&sp)
	b, _ = json.Marshal(sp)
	os.WriteFile(l.stateFile(uid), b, 0o644)
}

func (l *rlab) uid(name string) string {
	l.t.Helper()
	o, err := l.e.Store.Get("pods", "default", name)
	if err != nil {
		l.t.Fatal(err)
	}
	return string(o.Metadata.UID)
}

func idAlive(pid int) bool { return captureID(pid).alive() }

func sleeper(name string, extra func(*core.PodSpec)) core.PodSpec {
	s := core.PodSpec{NodeName: "n1", Containers: []core.Container{{Name: "app", Command: sh("exec sleep 300"),
		Ports: []core.ContainerPort{{Name: "http", ContainerPort: 8080}}}}}
	if extra != nil {
		extra(&s)
	}
	return s
}

func TestRestartAdoptsRunningProcessesWithoutRestartingThem(t *testing.T) {
	l := newRLab(t)
	a := l.boot()
	// 先让一个 Pod 占用并释放第一个端口：于是 web 拿到的不是端口范围的起点。
	// 否则新的 kubelet 重新分配也会"碰巧"得到同一个号码，测不出认领是不是真的沿用了原来的端口。
	l.create("warmup", sleeper("warmup", nil))
	l.running("warmup")
	l.forceDelete("warmup")
	eventually(t, "warmup 被回收", func() bool { return a.k.ports.InUse() == 0 })
	l.create("web", sleeper("web", nil))
	before := l.running("web")
	pid := l.pidOf(a, "web", "app")
	a.stop() // kubelet 退出：进程不受影响

	if !idAlive(pid) {
		t.Fatal("kubelet 停了，容器进程应该继续跑")
	}
	b := l.boot()
	eventually(t, "新的 kubelet 认领了进程", func() bool { return b.k.Stats().Adopted == 1 })
	after := l.running("web")
	if b.rt.total() != 0 {
		t.Fatalf("认领不是重启：新 kubelet 不该启动任何进程，实际启动了 %d 个", b.rt.total())
	}
	if after.Status.ContainerStatuses["app"].RestartCount != 0 || after.Status.Ports["http"] != before.Status.Ports["http"] {
		t.Fatalf("认领之后状态应该保持: before=%+v after=%+v", before.Status, after.Status)
	}
	if !after.Status.StartTime.Equal(*before.Status.StartTime) {
		t.Fatal("Pod 的启动时间不该因为 kubelet 重启而改变")
	}
	if !idAlive(pid) {
		t.Fatal("进程应该还是同一个")
	}

	// 原来的端口已经被登记给了 web：新来的 Pod 不能拿到同一个号码。
	l.create("other", sleeper("other", nil))
	other := l.running("other")
	if other.Status.Ports["http"] == before.Status.Ports["http"] {
		t.Fatalf("认领来的 Pod 的端口 %d 被分配给了另一个 Pod", other.Status.Ports["http"])
	}

	// 认领来的进程要能被正常终止：删除 Pod → SIGTERM → 进程退出 → 对象消失。
	if err := l.e.Client.Resource("pods").Delete(context.Background(), "default", "web"); err != nil {
		t.Fatal(err)
	}
	eventually(t, "Pod 被删除、进程被终止", func() bool { return l.pod("web") == nil && !idAlive(pid) })
}

func TestOrphanIsKilledWhenItsPodWasForceDeletedWhileTheKubeletWasDown(t *testing.T) {
	l := newRLab(t)
	a := l.boot()
	uid := string(l.create("web", sleeper("web", nil)).Metadata.UID)
	l.running("web")
	pid := l.pidOf(a, "web", "app")
	a.stop()

	// 这正是 O.18 末尾的场景：节点生命周期控制器在 kubelet 不在的时候把 Pod 强制删除了。
	l.forceDelete("web")
	if !idAlive(pid) {
		t.Fatal("前置条件：API 里的 Pod 没了，进程还在（脑裂）")
	}
	b := l.boot()
	eventually(t, "孤儿进程被终止", func() bool { return !idAlive(pid) })
	eventually(t, "孤儿计数", func() bool { return b.k.Stats().Orphans == 1 })
	if _, err := os.Stat(filepath.Join(l.root, "pods", uid)); !os.IsNotExist(err) {
		t.Fatal("孤儿的目录（状态文件、日志、卷）应该被回收")
	}
	if b.rt.total() != 0 {
		t.Fatal("孤儿不该被重新启动")
	}
}

func TestRecreatedPodWithTheSameNameDoesNotInheritTheOldProcess(t *testing.T) {
	l := newRLab(t)
	a := l.boot()
	old := l.create("web", sleeper("web", nil))
	l.running("web")
	oldPid := l.pidOf(a, "web", "app")
	a.stop()

	l.forceDelete("web")
	fresh := l.create("web", sleeper("web", func(s *core.PodSpec) { s.Containers[0].Command = sh("exec sleep 301") }))
	if fresh.Metadata.UID == old.Metadata.UID {
		t.Fatal("前置条件：新旧 Pod 的 UID 应该不同")
	}
	b := l.boot()
	eventually(t, "旧 UID 的进程被当作孤儿清理", func() bool { return !idAlive(oldPid) })
	l.running("web")
	if b.k.Stats().Adopted != 0 {
		t.Fatal("同名不同 UID 是另一个 Pod，不能认领旧进程")
	}
	if b.rt.total() != 1 {
		t.Fatalf("新 Pod 应该被正常启动，启动数 = %d", b.rt.total())
	}
	l.pidOf(b, "web", "app")
}

func TestContainerThatDiedWhileTheKubeletWasDownIsRestartedWithUnknownStatus(t *testing.T) {
	for _, policy := range []string{core.RestartAlways, core.RestartNever} {
		t.Run(policy, func(t *testing.T) {
			l := newRLab(t)
			a := l.boot()
			l.create("job", sleeper("job", func(s *core.PodSpec) { s.RestartPolicy = policy }))
			l.running("job")
			pid := l.pidOf(a, "job", "app")
			a.stop()
			syscall.Kill(-pid, syscall.SIGKILL) // kubelet 不在的时候容器死了
			eventually(t, "进程确实没了", func() bool { return !idAlive(pid) })

			b := l.boot()
			if policy == core.RestartAlways {
				p := l.waitPod("job", "容器被重启", func(p *core.Pod) bool {
					cs := p.Status.ContainerStatuses["app"]
					return cs.RestartCount == 1 && cs.State == "running"
				})
				last := p.Status.ContainerStatuses["app"].LastState
				if last == nil || last.Reason != "ContainerStatusUnknown" || *last.ExitCode != 137 {
					t.Fatalf("上一次运行应该记为 ContainerStatusUnknown / 137: %+v", last)
				}
				if b.rt.total() != 1 {
					t.Fatalf("应该重启一次，实际启动 %d 次", b.rt.total())
				}
				l.pidOf(b, "job", "app")
				return
			}
			p := l.waitPod("job", "Pod 失败", func(p *core.Pod) bool { return p.Status.Phase == core.PhaseFailed })
			cs := p.Status.ContainerStatuses["app"]
			if cs.Reason != "ContainerStatusUnknown" || *cs.ExitCode != 137 {
				t.Fatalf("容器状态 = %+v", cs.ContainerState)
			}
			if b.rt.total() != 0 {
				t.Fatal("RestartNever 不该重启")
			}
		})
	}
}

// bystander 是一个与 kubelet 毫无关系的进程：没有 POD_UID，不是我们启动的。
func (l *rlab) bystander() (*exec.Cmd, procID) {
	l.t.Helper()
	cmd := exec.Command("sleep", "300")
	cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true} // 让它自成进程组，和真实容器的形状一致
	if err := cmd.Start(); err != nil {
		l.t.Fatal(err)
	}
	l.t.Cleanup(func() { cmd.Process.Kill(); cmd.Wait() })
	return cmd, captureID(cmd.Process.Pid)
}

// pid 会被复用。状态文件里记的 pid 现在可能是任何一个进程——绝不能因此误杀它。
// 这里让状态文件指向一个无关的"路人"进程（pid 相同，但启动时刻对不上），看新的 kubelet 会不会伤到它。
func TestPidReuseNeverKillsAnUnrelatedProcess(t *testing.T) {
	for _, podExists := range []bool{false, true} {
		name := "Pod已不存在(孤儿路径)"
		if podExists {
			name = "Pod仍存在(认领路径)"
		}
		t.Run(name, func(t *testing.T) {
			l := newRLab(t)
			a := l.boot()
			uid := string(l.create("web", sleeper("web", nil)).Metadata.UID)
			l.running("web")
			l.pidOf(a, "web", "app") // 真正的容器进程；状态文件改过之后没人认识它了，测试结束时清理
			a.stop()
			_, by := l.bystander()
			l.tamperState(uid, func(sp *savedPod) {
				sp.Containers[0].PID, sp.Containers[0].StartTicks = by.PID, by.StartTicks+1
			})
			if !podExists {
				l.forceDelete("web")
			}
			b := l.boot()
			if podExists {
				l.waitPod("web", "容器被当作已死亡而重启", func(p *core.Pod) bool { return p.Status.ContainerStatuses["app"].RestartCount == 1 })
			} else {
				eventually(t, "孤儿被处理", func() bool { return b.k.Stats().Orphans == 1 })
			}
			time.Sleep(100 * time.Millisecond)
			if !by.alive() {
				t.Fatal("路人进程被误杀了：身份对不上，说明它不是我们启动的那个")
			}
			if b.k.Stats().Adopted != 0 {
				t.Fatal("身份对不上不能认领")
			}
		})
	}
}

func TestRebootedHostForgetsTheOldProcesses(t *testing.T) {
	l := newRLab(t)
	a := l.boot()
	uid := string(l.create("web", sleeper("web", nil)).Metadata.UID)
	l.running("web")
	l.pidOf(a, "web", "app")
	a.stop()
	// 状态文件是上一次开机写的：就算 pid 和启动时刻碰巧**完全对得上**，也不可能是同一个进程。
	_, by := l.bystander()
	l.tamperState(uid, func(sp *savedPod) {
		sp.BootID, sp.Containers[0].PID, sp.Containers[0].StartTicks = "some-previous-boot", by.PID, by.StartTicks
	})
	b := l.boot()
	l.waitPod("web", "容器被当作已死亡而重启", func(p *core.Pod) bool { return p.Status.ContainerStatuses["app"].RestartCount == 1 })
	if b.k.Stats().Adopted != 0 {
		t.Fatal("开机 ID 不同，不能认领")
	}
	if !by.alive() {
		t.Fatal("不能杀：开机 ID 不同，我们无法证明它是我们启动的")
	}
}

func TestInitContainersAreNotRerunAfterAKubeletRestart(t *testing.T) {
	l := newRLab(t)
	a := l.boot()
	l.create("web", core.PodSpec{NodeName: "n1", Volumes: []string{"data"},
		InitContainers: []core.Container{{Name: "init", Command: sh(`echo ran >> $VOLUME_DATA/inits`)}},
		Containers:     []core.Container{{Name: "app", Command: sh("exec sleep 300")}}})
	l.running("web")
	l.pidOf(a, "web", "app")
	a.stop()
	b := l.boot()
	eventually(t, "认领", func() bool { return b.k.Stats().Adopted == 1 })
	l.running("web")
	time.Sleep(100 * time.Millisecond)
	uid := l.uid("web")
	data, _ := os.ReadFile(filepath.Join(l.root, "pods", uid, "volumes", "data", "inits"))
	if strings.Count(string(data), "ran") != 1 || b.rt.count("default/web/init") != 0 {
		t.Fatalf("init 容器不该重跑: inits=%q 新启动=%d", data, b.rt.count("default/web/init"))
	}
}

func TestPodBeingDeletedWhileTheKubeletRestartsIsStillStopped(t *testing.T) {
	l := newRLab(t)
	a := l.boot()
	l.create("web", sleeper("web", nil))
	l.running("web")
	pid := l.pidOf(a, "web", "app")
	a.stop()
	if err := l.e.Client.Resource("pods").Delete(context.Background(), "default", "web"); err != nil {
		t.Fatal(err) // 优雅删除：对象还在，只是带了 deletionTimestamp，没人去停进程
	}
	l.boot()
	eventually(t, "进程被终止、对象消失", func() bool { return l.pod("web") == nil && !idAlive(pid) })
}

// 容器的主进程在 kubelet 不在的时候死了，它派生的子进程还活着。恢复时要把属于这个 Pod 的残留扫干净。
// 这里必须用真正独立的 kubelet 进程：同一个测试进程里，旧 Kubelet 留下的 execProc.wait 会在主进程死时顺手清掉整个进程组，
// 把我们要测的场景抹掉了——而真正崩溃的 kubelet 不会有这个"善后"。
func TestStragglersOfADeadContainerAreSweptDuringRecovery(t *testing.T) {
	l := newRLab(t)
	helper := l.startHelperKubelet()
	l.create("web", core.PodSpec{NodeName: "n1", Volumes: []string{"data"}, Containers: []core.Container{{
		Name: "app", Command: sh(`sleep 300 & echo $! > $VOLUME_DATA/child; exec sleep 600`)}}})
	l.waitPod("web", "运行", func(p *core.Pod) bool { return p.Status.Phase == core.PhaseRunning })
	uid := l.uid("web")
	pid := l.savedPID(uid)
	var child int
	eventually(t, "子进程 pid 已写出", func() bool {
		b, err := os.ReadFile(filepath.Join(l.root, "pods", uid, "volumes", "data", "child"))
		child = atoi(strings.TrimSpace(string(b)))
		return err == nil && child > 0
	})
	l.track(child)
	childID := captureID(child)
	helper.Process.Kill() // kubelet 崩溃
	helper.Wait()
	syscall.Kill(pid, syscall.SIGKILL) // 然后主进程也死了，只杀它自己，不杀整个组
	eventually(t, "主进程没了", func() bool { return !idAlive(pid) })
	if !childID.alive() {
		t.Fatal("前置条件：子进程应该还活着")
	}
	l.boot()
	eventually(t, "残留的子进程被清掉", func() bool { return !childID.alive() })
}

// 真正的崩溃：kubelet 是另一个操作系统进程，被 SIGKILL。容器进程变成孤儿，被 init 收养——
// 它们不再是任何一个我们能 wait 的进程的子进程。
func TestAdoptionAfterTheKubeletProcessIsKilled(t *testing.T) {
	l := newRLab(t)
	helper := l.startHelperKubelet()
	l.create("web", sleeper("web", nil))
	l.waitPod("web", "Pod 在另一个进程里的 kubelet 下运行", func(p *core.Pod) bool { return p.Status.Phase == core.PhaseRunning })
	pid := l.savedPID(l.uid("web"))

	helper.Process.Kill()
	helper.Wait()
	if !idAlive(pid) {
		t.Fatal("kubelet 被杀了，容器进程应该继续跑")
	}
	if ppidOf(pid) == os.Getpid() {
		t.Fatal("前置条件：容器进程不该是本测试进程的子进程")
	}

	b := l.boot()
	eventually(t, "认领了一个不是我们子进程的进程", func() bool { return b.k.Stats().Adopted == 1 })
	if err := l.e.Client.Resource("pods").Delete(context.Background(), "default", "web"); err != nil {
		t.Fatal(err)
	}
	eventually(t, "非子进程也能被终止，并且能发现它退出了", func() bool { return l.pod("web") == nil && !idAlive(pid) })
}

// startHelperKubelet 在一个独立的操作系统进程里运行 kubelet（见 TestKubeletProcessHelper）。
func (l *rlab) startHelperKubelet() *exec.Cmd {
	l.t.Helper()
	cmd := exec.Command(os.Args[0], "-test.run=^TestKubeletProcessHelper$", "-test.v=false")
	cmd.Env = append(os.Environ(), "MINIOSB_KUBELET_HELPER=1", "MINIOSB_URL="+l.e.URL, "MINIOSB_ROOT="+l.root)
	if err := cmd.Start(); err != nil {
		l.t.Fatal(err)
	}
	l.t.Cleanup(func() { cmd.Process.Kill(); cmd.Wait() })
	return cmd
}

// savedPID 等状态文件里出现第一个容器的 pid，并登记它以便清理。
func (l *rlab) savedPID(uid string) int {
	l.t.Helper()
	var pid int
	eventually(l.t, "状态文件里有进程身份", func() bool {
		b, err := os.ReadFile(l.stateFile(uid))
		var sp savedPod
		if err != nil || json.Unmarshal(b, &sp) != nil || len(sp.Containers) == 0 {
			return false
		}
		pid = sp.Containers[0].PID
		return pid > 0
	})
	l.track(pid)
	return pid
}

// 不是测试：被上面的测试用 exec 重新启动，作为一个独立的"kubelet 进程"运行，直到被杀死。
func TestKubeletProcessHelper(t *testing.T) {
	if os.Getenv("MINIOSB_KUBELET_HELPER") != "1" {
		t.Skip("仅作为子进程使用")
	}
	k, err := New(Options{
		NodeName: "n1", Client: client.New(os.Getenv("MINIOSB_URL"), nil), RootDir: os.Getenv("MINIOSB_ROOT"),
		PortLo: 42000, PortHi: 42500,
	})
	if err != nil {
		t.Fatal(err)
	}
	k.Run(context.Background())
}

func ppidOf(pid int) int {
	b, err := os.ReadFile("/proc/" + itoa(pid) + "/stat")
	if err != nil {
		return -1
	}
	s := string(b)
	f := strings.Fields(s[strings.LastIndexByte(s, ')')+1:])
	return atoi(f[1])
}

func itoa(n int) string { return strconv.Itoa(n) }

func atoi(s string) int { n, _ := strconv.Atoi(s); return n }

// 节点改名（RootDir 沿用）：状态文件里的 Pod 现在属于另一个节点，对新名字的 kubelet 来说就是孤儿。
func TestPodBoundToAnotherNodeIsAnOrphanHere(t *testing.T) {
	l := newRLab(t)
	a := l.boot()
	l.create("web", sleeper("web", nil))
	l.running("web")
	pid := l.pidOf(a, "web", "app")
	a.stop()
	b := l.bootAs("n2")
	eventually(t, "进程被当作孤儿清理", func() bool { return !idAlive(pid) && b.k.Stats().Orphans == 1 })
	if b.k.Stats().Adopted != 0 {
		t.Fatal("绑定在别的节点上的 Pod 不能认领")
	}
}

// 开机 ID 不同的状态文件，孤儿路径上同样不能动手：就算 pid 和启动时刻碰巧完全一致。
func TestRebootedHostDoesNotKillOrphanCandidatesEither(t *testing.T) {
	l := newRLab(t)
	a := l.boot()
	uid := string(l.create("web", sleeper("web", nil)).Metadata.UID)
	l.running("web")
	l.pidOf(a, "web", "app")
	a.stop()
	_, by := l.bystander()
	l.tamperState(uid, func(sp *savedPod) {
		sp.BootID, sp.Containers[0].PID, sp.Containers[0].StartTicks = "some-previous-boot", by.PID, by.StartTicks
	})
	l.forceDelete("web")
	b := l.boot()
	eventually(t, "孤儿被处理", func() bool { return b.k.Stats().Orphans == 1 })
	time.Sleep(100 * time.Millisecond)
	if !by.alive() {
		t.Fatal("开机 ID 不同，无法证明是我们启动的，不能杀")
	}
}

// 认领来的容器要重新开始探针。注意这里测的是"否定"方向：没有探针的容器永远算就绪，
// 所以只有探针真的在跑并且失败了，Pod 才会变成未就绪。
func TestAdoptedContainersGetTheirProbesBack(t *testing.T) {
	l := newRLab(t)
	a := l.boot()
	l.create("web", core.PodSpec{NodeName: "n1", Volumes: []string{"data"}, Containers: []core.Container{{
		Name: "app", Command: sh("exec sleep 300"),
		ReadinessProbe: &core.Probe{Exec: sh(`test -f $VOLUME_DATA/ok`), PeriodMillis: 50, TimeoutMillis: 500},
	}}})
	uid := l.uid("web")
	l.waitPod("web", "运行但未就绪", func(p *core.Pod) bool { return p.Status.Phase == core.PhaseRunning && !p.Status.Ready() })
	ok := filepath.Join(l.root, "pods", uid, "volumes", "data", "ok")
	os.WriteFile(ok, nil, 0o644)
	l.running("web") // 探针通过，就绪
	l.pidOf(a, "web", "app")
	a.stop()

	os.Remove(ok) // kubelet 不在的时候，应用变得不健康了
	b := l.boot()
	eventually(t, "认领", func() bool { return b.k.Stats().Adopted == 1 })
	l.waitPod("web", "探针重新开始，发现不健康，Pod 变成未就绪", func(p *core.Pod) bool { return !p.Status.Ready() })
	os.WriteFile(ok, nil, 0o644)
	l.running("web")
}

// 我们亲眼看着退出的容器，退出码是真的，要原样记住：否则它会和"kubelet 不在时死掉"的容器混为一谈。
func TestAnExitObservedBeforeTheRestartKeepsItsRealExitCode(t *testing.T) {
	l := newRLab(t)
	a := l.boot()
	l.create("web", core.PodSpec{NodeName: "n1", RestartPolicy: core.RestartNever, Containers: []core.Container{
		{Name: "quick", Command: sh("exit 0")},
		{Name: "app", Command: sh("exec sleep 300")},
	}})
	l.waitPod("web", "quick 已正常结束", func(p *core.Pod) bool {
		cs := p.Status.ContainerStatuses["quick"]
		return cs.State == "terminated" && p.Status.ContainerStatuses["app"].State == "running"
	})
	l.pidOf(a, "web", "app")
	a.stop()
	b := l.boot()
	eventually(t, "认领", func() bool { return b.k.Stats().Adopted == 1 })
	time.Sleep(100 * time.Millisecond)
	p := l.pod("web")
	cs := p.Status.ContainerStatuses["quick"]
	if p.Status.Phase != core.PhaseRunning || cs.Reason != "Completed" || *cs.ExitCode != 0 {
		t.Fatalf("quick 的真实退出码应该保留: phase=%s quick=%+v", p.Status.Phase, cs.ContainerState)
	}
}
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/kubelet/ && go test -race -count=1 -v -run 'TestRestart|TestOrphan|TestRecreated|TestContainerThat|TestPidReuse|TestRebooted|TestInit|TestPodBeing|TestStragglers|TestAdoption|TestPodBound|TestAdoptedContainers|TestAnExit' ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
…（前面省略 45 行）
=== RUN   TestPidReuseNeverKillsAnUnrelatedProcess/Pod仍存在(认领路径)
    recover.go:173: kubelet: container default/web/app died while kubelet was down
--- PASS: TestPidReuseNeverKillsAnUnrelatedProcess (0.29s)
    --- PASS: TestPidReuseNeverKillsAnUnrelatedProcess/Pod已不存在(孤儿路径) (0.13s)
    --- PASS: TestPidReuseNeverKillsAnUnrelatedProcess/Pod仍存在(认领路径) (0.15s)
=== RUN   TestRebootedHostForgetsTheOldProcesses
    recover.go:173: kubelet: container default/web/app died while kubelet was down
--- PASS: TestRebootedHostForgetsTheOldProcesses (0.06s)
=== RUN   TestInitContainersAreNotRerunAfterAKubeletRestart
    worker.go:604: kubelet: report status of default/web: Put "http://127.0.0.1:40859/api/namespaces/default/pods/web/status": context canceled
    recover.go:169: kubelet: adopted process 8530 of default/web/app
--- PASS: TestInitContainersAreNotRerunAfterAKubeletRestart (0.14s)
=== RUN   TestPodBeingDeletedWhileTheKubeletRestartsIsStillStopped
    worker.go:604: kubelet: report status of default/web: Put "http://127.0.0.1:46729/api/namespaces/default/pods/web/status": context canceled
    recover.go:169: kubelet: adopted process 8531 of default/web/app
--- PASS: TestPodBeingDeletedWhileTheKubeletRestartsIsStillStopped (0.05s)
=== RUN   TestStragglersOfADeadContainerAreSweptDuringRecovery
    recover.go:173: kubelet: container default/web/app died while kubelet was down
    worker.go:604: kubelet: report status of default/web: Get "http://127.0.0.1:38695/api/namespaces/default/pods/web": context canceled
--- PASS: TestStragglersOfADeadContainerAreSweptDuringRecovery (0.08s)
=== RUN   TestAdoptionAfterTheKubeletProcessIsKilled
    recover.go:169: kubelet: adopted process 8548 of default/web/app
--- PASS: TestAdoptionAfterTheKubeletProcessIsKilled (0.08s)
=== RUN   TestPodBoundToAnotherNodeIsAnOrphanHere
    recover.go:73: kubelet: killed orphan process 8550 of default/web (pod no longer exists)
--- PASS: TestPodBoundToAnotherNodeIsAnOrphanHere (0.04s)
=== RUN   TestRebootedHostDoesNotKillOrphanCandidatesEither
--- PASS: TestRebootedHostDoesNotKillOrphanCandidatesEither (0.13s)
=== RUN   TestAdoptedContainersGetTheirProbesBack
    probes.go:62: kubelet: default/web/app readiness probe -> true ()
    worker.go:604: kubelet: report status of default/web: Put "http://127.0.0.1:33841/api/namespaces/default/pods/web/status": context canceled
    worker.go:604: kubelet: report status of default/web: Get "http://127.0.0.1:33841/api/namespaces/default/pods/web": context canceled
    recover.go:169: kubelet: adopted process 8554 of default/web/app
    probes.go:62: kubelet: default/web/app readiness probe -> true ()
--- PASS: TestAdoptedContainersGetTheirProbesBack (0.15s)
=== RUN   TestAnExitObservedBeforeTheRestartKeepsItsRealExitCode
    recover.go:169: kubelet: adopted process 8560 of default/web/app
--- PASS: TestAnExitObservedBeforeTheRestartKeepsItsRealExitCode (0.14s)
PASS
ok  	example.com/miniosb/kube/kubelet	4.058s
```

## 第 7 步：关上 O.18 的脑裂

回到 O.18 的端到端测试。它原来的最后一个断言是"进程**还活着**"——那是一个故意写反的断言，用来标记缺口。现在补上后半段：

1. 老 kubelet 消失；控制器发现失联、打污点、驱逐、强制删除，`pod/web` 从 API 消失，进程还在（脑裂窗口）；
2. **用同一个 `RootDir` 启动一个新 kubelet**：它读到状态文件，发现 `pod/web` 的 UID 在 API 里不存在 → 孤儿 → 进程被杀；
3. 新 kubelet 注册、续约，`Ready` 改回 `True`，控制器摘掉污点——整条恢复链路闭环。

补丁里还有一处不起眼的修改，是修测试的：O.18 的"健康的三分钟"那一步原来一口气 `step(3 * time.Minute)`，在 O.18 里它一直是绿的，现在加上第二个 kubelet 和更重的负载后，偶发失败（`ready=Unknown`）。原因和 O.18 里讲过的"丢拍"同源，只是这次发生在**真 kubelet 在另一个 goroutine 里续约**的场景：时钟被一口气拨过去，它可能一拍都没赶上，控制器就合法地认为它失联了。**测试在替真实组件的节奏背书时，必须一格一格地等它跟上**——每拨 10 秒，等租约真的更新了，再拨下一格。

**修改 `kube/nodelifecycle/e2e_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
// 最后一步暴露了这个设计的代价——API 里的 Pod 没了，节点上的进程还在（脑裂）。O.19 会补上这一环。
```

新：

```go
// 中间有一段脑裂：API 里的 Pod 没了，节点上的进程还在。O.19 的 kubelet 重启后会清理这样的孤儿，测试最后验证这一点。
```

旧：

```go
	k, err := kubelet.New(kubelet.Options{
		NodeName: "n1", Client: f.e.Client, RootDir: t.TempDir(), Runtime: rt, Clock: f.clk, Logf: t.Logf,
```

新：

```go
	root := t.TempDir()
	k, err := kubelet.New(kubelet.Options{
		NodeName: "n1", Client: f.e.Client, RootDir: root, Runtime: rt, Clock: f.clk, Logf: t.Logf,
```

旧：

```go
	// 健康的时候，几分钟过去，什么都不会发生。
	f.step(3 * time.Minute)

```

新：

```go
	// 健康的时候，几分钟过去，什么都不会发生。
	// 和手动续约的测试不同，这里续约的是真 kubelet，它在另一个 goroutine 里按假时钟的节拍行动：
	// 时钟一口气拨三分钟，它可能一拍都没赶上，控制器就会合法地认为它失联了。所以每拨一格都要等它把这一格的续约写进去。
	for i := 0; i < 18; i++ {
		f.clk.Advance(10 * time.Second)
		now := f.clk.Now()
		renewed := func() bool {
			o, err := f.e.Store.Get("leases", core.LeaseNamespace, "n1")
			if err != nil {
				return false
			}
			var s core.LeaseSpec
			return o.DecodeSpec(&s) == nil && s.RenewTime != nil && !s.RenewTime.Before(now)
		}
		lastPush := time.Now()
		eventually(t, "kubelet 续约", func() bool {
			if renewed() {
				return true
			}
			if time.Since(lastPush) > 300*time.Millisecond {
				f.clk.Advance(10 * time.Second) // 这一拍被合法地跳过了（上一次还没结束）：再拨一格
				lastPush = time.Now()
			}
			return false
		})
		cur, _ := f.e.Store.Get("leases", core.LeaseNamespace, "n1")
		f.waitCache(f.c.leases, core.LeaseNamespace, "n1", func(o *api.Object) bool { return o.Metadata.ResourceVersion == cur.Metadata.ResourceVersion })
		f.settle()
	}

```

旧：

```go
	// 脑裂：API 里的 Pod 已经没了，可节点上的进程还活着。
	if !alive(proc.PID()) {
		t.Fatal("kubelet 退出时没有留下进程？那 O.19 就不需要了")
	}
	t.Logf("脑裂窗口：pod/web 已从 API 消失，进程 %d 仍在运行（O.19 的孤儿清理会处理它）", proc.PID())
}
```

新：

```go
	// 脑裂：API 里的 Pod 已经没了，可节点上的进程还活着。
	if !alive(proc.PID()) {
		t.Fatal("kubelet 退出时没有留下进程？那就没有脑裂可言")
	}
	t.Logf("脑裂窗口：pod/web 已从 API 消失，进程 %d 仍在运行", proc.PID())

	// ---- 关上它：kubelet 回来了 ----
	// 新的 kubelet 读到上次留下的状态文件，发现 pod/web 在 API 里已经不存在——孤儿，终止。
	k2, err := kubelet.New(kubelet.Options{
		NodeName: "n1", Client: f.e.Client, RootDir: root, Clock: f.clk, Logf: t.Logf, PortLo: 44000, PortHi: 44100,
	})
	if err != nil {
		t.Fatal(err)
	}
	ctx2, stop2 := context.WithCancel(context.Background())
	kdone2 := make(chan struct{})
	go func() { k2.Run(ctx2); close(kdone2) }()
	t.Cleanup(func() { stop2(); <-kdone2 })
	eventually(t, "孤儿进程被终止，脑裂窗口关闭", func() bool { return !alive(proc.PID()) })

	// 节点也随之恢复：租约重新开始续约，kubelet 把 Ready 改回 True，控制器摘掉污点。
	eventually(t, "节点恢复", func() bool {
		f.clk.Advance(10 * time.Second)
		return f.ready("n1") == "True" && !f.tainted("n1")
	})
}
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/... && go test -race -count=1 -v -run EndToEnd ./kube/nodelifecycle/
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestEndToEndKubeletDisappearsAndPodIsEvicted
    nodelifecycle.go:107: nodelifecycle: evicting pod default/web from unreachable node n1
    nodelifecycle.go:107: nodelifecycle: force deleting pod default/web: kubelet on n1 cannot confirm termination
    e2e_test.go:155: 脑裂窗口：pod/web 已从 API 消失，进程 8733 仍在运行
    recover.go:73: kubelet: killed orphan process 8733 of default/web (pod no longer exists)
--- PASS: TestEndToEndKubeletDisappearsAndPodIsEvicted (0.36s)
PASS
ok  	example.com/miniosb/kube/nodelifecycle	1.391s
```

运行：

```bash
go test -race -count=3 ./kube/...
```

你应该看到（节选，时间/数字会略有出入）：

```
?   	example.com/miniosb/kube/api	[no test files]
ok  	example.com/miniosb/kube/apiserver	1.707s
ok  	example.com/miniosb/kube/client	1.118s
ok  	example.com/miniosb/kube/controller	12.456s
ok  	example.com/miniosb/kube/core	1.096s
ok  	example.com/miniosb/kube/informer	4.203s
ok  	example.com/miniosb/kube/kubelet	58.239s
ok  	example.com/miniosb/kube/nodelifecycle	11.360s
ok  	example.com/miniosb/kube/scheduler	7.964s
ok  	example.com/miniosb/kube/workqueue	1.352s
```

## 第 8 步：变异验证

33 个变异，覆盖这一课加的每一条保护：

- **进程身份与监督**：解析 stat 时找第一个右括号 / 身份不看启动时刻 / 僵尸算活着 / 残留清扫不看 `POD_UID` 标记 / 发信号前不核对身份 / 信号只发给领头进程 / 领头退出后不清理同组残留 / pidfd 路径永远立刻返回；
- **原子落盘**：不是原子写入（直接写目标）/ 读不懂的文件被删除 / 不核对目录名和 UID / 不清理遗留 `.tmp`；
- **孤儿判定**：只看名字不看 UID / 不看节点 / 不等 informer 同步 / 杀之前不核对身份 / 不管开机 ID / 目录不回收 / 不计数；
- **认领**：启动时不读状态文件 / worker 不取自己的状态 / 不核对开机 ID / 认领后不通知 worker / 不启动探针 / 不沿用端口 / 端口不登记 / 预订端口不检查冲突；
- **持久化时机**：进程启动后不记身份 / 退出时不更新状态文件 / 亲眼看着退出的不恢复退出码；
- **其他**：删除中重启不先认领 / 死亡容器不标 `ContainerStatusUnknown` / 容器死亡时不清场。

脚本里有三个变异**第一次是"被抓住"的假象**：把 `if same && id.alive()` 改成 `if true` 之后，变量 `same` 没人用了，Go 编译不过，`go test` 当然失败。脚本现在会打印失败的具体来源，看到 `[build failed]` 就知道这不算数，给变异补上 `_ = same` 让它能编译，再重跑——这回抓住它的是 `TestPidReuseNeverKillsAnUnrelatedProcess`，才是真的。

**新建 `demo/mutate-restart.sh`**

```bash
#!/usr/bin/env bash
# 变异测试（O.19）：逐个拆掉持久化、认领、孤儿清理的保护机制，确认对应的测试会变红。
set -u
src=$(cd "$(dirname "$0")/.." && pwd)
rc=0

try() { # try <描述> <包目录> <文件> <sed 表达式> <要运行的测试正则>
  local desc=$1 pkg=$2 file=$3 expr=$4 pat=$5 tmp
  tmp=$(mktemp -d)
  mkdir -p "$tmp/m" && cp -r "$src/go.mod" "$src/kube" "$src/internal" "$tmp/m/"
  sed -i "$expr" "$tmp/m/kube/$pkg/$file"
  if diff -q "$src/kube/$pkg/$file" "$tmp/m/kube/$pkg/$file" >/dev/null; then
    echo "✗ 变异没有生效（sed 没匹配到）: $desc"; rc=1; rm -rf "$tmp"; return
  fi
  if (cd "$tmp/m" && go test -count=1 -run "$pat" "./kube/$pkg/" >"$tmp/out" 2>&1); then
    echo "✗ 变异存活（测试没有发现）: $desc"; rc=1
  else
    echo "✓ 变异被抓住: $desc"
    grep -m1 -E -- "--- FAIL|panic|build failed" "$tmp/out" | sed 's/^/    /'
  fi
  rm -rf "$tmp"
}

K=kubelet
# ---- 进程身份 ----
try "解析 stat 时找第一个右括号（进程名带括号就解析错）" $K procfs.go 's|strings.LastIndexByte(s, .).)|strings.IndexByte(s, 0x29)|' 'TestParseStat'
try "身份检查不看启动时刻（只认 pid）" $K procfs.go 's|err == nil \&\& st.StartTicks == id.StartTicks \&\& |err == nil \&\& |' 'TestProcID|TestAdoptedProcRefuses|TestPidReuse'
try "僵尸也算活着" $K procfs.go "s| \&\& st.State != 'Z' \&\& st.State != 'X'||" 'TestZombie|TestAdoptedProcNotices|TestAdoptionAfter'
try "残留进程不看环境变量里的 POD_UID 标记" $K procfs.go 's|if bytes.Equal(kv, marker) {|if len(kv) >= 0 \&\& len(marker) >= 0 {|' 'TestGroupMembers|TestAdoptedProcSweeps'

# ---- 认领来的进程 ----
try "发信号前不核对身份" $K adopt.go '/^func (p \*adoptedProc) Signal/,/^}/ s|if !p.id.alive() {|if false {|' 'TestAdoptedProcRefuses'
try "信号只发给领头进程，不发给整个进程组" $K adopt.go 's|return syscall.Kill(-p.id.PID, sig)|return syscall.Kill(p.id.PID, sig)|' 'TestAdoptedProcSignalReaches'
try "领头进程退出后不清理同组残留" $K adopt.go 's|^\tsweepGroup(p.id.PID, p.uid).*$|\t_ = p.uid|' 'TestAdoptedProcSweeps|TestStragglers'
try "pidfd 路径永远立刻返回（等不到退出）" $K adopt.go 's|^\tif !p.id.alive() {\n\t\treturn true|XX|; /^func (p \*adoptedProc) waitPidfd/,/^}/ s|err = rc.Read(func(uintptr) bool {|err = rc.Read(func(uintptr) bool { return true|' 'TestAdoptedProcNotices'

# ---- 状态文件 ----
try "状态文件不是原子写入（直接写目标）" $K state.go 's|tmp := path + ".tmp"|tmp := path|' 'TestAtomicWrite'
try "读不懂的状态文件被删除" $K state.go 's|logf("kubelet: ignoring unreadable state file in %s: %v", dir, err)|logf("x %s %v", dir, err); os.Remove(filepath.Join(dir, stateFileName))|' 'TestLoadStates'
try "不核对目录名和状态文件里的 UID" $K state.go 's/ || sp.UID != d.Name()//' 'TestLoadStates'
try "不清理崩溃遗留的临时文件" $K state.go 's|^\t\tos.Remove(filepath.Join(dir, stateFileName+".tmp")).*$|\t\t_ = 0|' 'TestLoadStates'

# ---- 孤儿清理 ----
try "孤儿判定只看名字，不看 UID" $K recover.go 's|ok \&\& o.Metadata.UID == uid \&\& podNode|ok \&\& podNode|' 'TestRecreatedPodWithTheSameName'
try "孤儿判定不看节点" $K recover.go 's| \&\& podNode(o) == k.opt.NodeName||' 'TestPodBoundToAnotherNode'
try "不等 informer 同步完就判定孤儿" $K kubelet.go 's|if inf.WaitForSync(ctx) {|if true {|' 'TestRestartAdopts|TestInitContainersAreNot'
try "杀孤儿不核对身份" $K recover.go 's|if same \&\& id.alive() {|if true {|;s|same := sp.BootID == k.boot|same := sp.BootID == k.boot; _ = same|' 'TestPidReuse'
try "不管开机 ID（孤儿路径）" $K recover.go 's|same := sp.BootID == k.boot|same := true|' 'TestRebooted|TestPidReuse'
try "孤儿的目录不回收" $K recover.go 's|^\tos.RemoveAll(filepath.Join(k.opt.RootDir, "pods", sp.UID))$|\t_ = 0|' 'TestOrphanIsKilled'
try "孤儿不计数" $K recover.go 's|^\tk.orphans.Add(1)$|\t_ = 0|' 'TestOrphanIsKilled'
try "启动时不读状态文件" $K kubelet.go 's|^\tk.loadSaved() .*$|\t_ = 0|' 'TestRestartAdopts|TestOrphanIsKilled'
try "worker 不取自己的状态" $K kubelet.go 's|^\tw.saved = k.takeSaved(uid)$|\t_ = uid|' 'TestRestartAdopts'

# ---- 认领 ----
try "认领不核对开机 ID" $K recover.go 's|case sameBoot \&\& id.alive():|case id.alive():|;s|sameBoot := s.BootID == w.k.boot|sameBoot := s.BootID == w.k.boot; _ = sameBoot|' 'TestRebooted'
try "认领后不通知 worker 进程已退出" $K recover.go '/^\t\t\tgo func() { \/\/ 和 startCtr/,/^\t\t\t}()/ s|w.notify()|_ = 0|' 'TestRestartAdopts|TestAdoptionAfter|TestPodBeingDeleted'
try "认领的容器不启动探针" $K recover.go 's|^\t\t\tc.probes = w.startProbes(c, probeTarget{HostIP: w.k.opt.HostIP, Ports: w.ports, Env: env, Dir: dir})$|\t\t\t_, _ = env, dir|' 'TestAdoptedContainersGet'
try "亲眼看着退出的容器不恢复退出码（init 会重跑）" $K recover.go 's|case sc.ExitCode != nil:|case false:|' 'TestInitContainersAreNot'
try "进程退出时不更新状态文件" $K worker.go 's|^\t\t\tw.persist() // 退出码只有这一刻拿得到.*$|\t\t\t_ = 0|' 'TestAnExitObserved'
try "进程启动后不记录它的身份" $K worker.go 's|^\tw.persist() // 进程一启动就记下它的身份.*$|\t_ = 0|' 'TestRestartAdopts|TestOrphanIsKilled'
try "认领时不沿用原来的端口（重新分配）" $K worker.go 's|w.ports, err = w.k.ports.Reserve(w.uid, w.saved.Ports)|w.ports, err = w.k.ports.Allocate(w.uid, names)|' 'TestRestartAdopts'
try "认领的端口不登记（别的 Pod 会拿到同一个号码）" $K ports.go 's|^\t\ta.byPort\[p\] = owner\n\t\ttaken|XX|; /^func (a \*PortAllocator) Reserve/,/^}/ s|^\t\ta.byPort\[p\] = owner$|\t\t_ = owner|' 'TestRestartAdopts|TestReserve'
try "预订端口不检查冲突" $K ports.go '/^func (a \*PortAllocator) Reserve/,/^}/ s|if other, used := a.byPort\[p\]; used {|if other, used := a.byPort[p]; used \&\& false {|' 'TestReserve'
try "Pod 在被删除时重启，不先认领就去终止" $K worker.go '/^func (w \*podWorker) sync/,/^}/ s|if w.saved != nil {|if false {|' 'TestPodBeingDeleted'
try "死亡的容器不标记为 ContainerStatusUnknown" $K worker.go 's|} else if c.exit.Unknown {|} else if false {|' 'TestContainerThatDiedWhile'
try "容器死亡时不清理组内残留" $K recover.go 's|^\t\t\tsweepGroup(sc.PID, w.uid) // 领头进程死了.*$|\t\t\t_ = 0|' 'TestStragglers'
exit $rc
```

运行：

```bash
bash demo/mutate-restart.sh
```

你应该看到（节选，时间/数字会略有出入）：

```
✓ 变异被抓住: 解析 stat 时找第一个右括号（进程名带括号就解析错）
    --- FAIL: TestParseStat (0.00s)
✓ 变异被抓住: 身份检查不看启动时刻（只认 pid）
    --- FAIL: TestAdoptedProcRefusesToSignalAnImpostor (0.00s)
✓ 变异被抓住: 僵尸也算活着
    --- FAIL: TestAdoptedProcNoticesExitEvenWhileTheCorpseIsUnreaped (3.31s)
✓ 变异被抓住: 残留进程不看环境变量里的 POD_UID 标记
    --- FAIL: TestAdoptedProcSweepsStragglersButOnlyTheOnesCarryingTheMarker (0.04s)
✓ 变异被抓住: 发信号前不核对身份
    --- FAIL: TestAdoptedProcRefusesToSignalAnImpostor (0.00s)
✓ 变异被抓住: 信号只发给领头进程，不发给整个进程组
    --- FAIL: TestAdoptedProcSignalReachesTheWholeGroup (5.09s)
✓ 变异被抓住: 领头进程退出后不清理同组残留
    --- FAIL: TestAdoptedProcSweepsStragglersButOnlyTheOnesCarryingTheMarker (10.03s)
✓ 变异被抓住: pidfd 路径永远立刻返回（等不到退出）
    --- FAIL: TestAdoptedProcNoticesExitEvenWhileTheCorpseIsUnreaped (0.18s)
✓ 变异被抓住: 状态文件不是原子写入（直接写目标）
    --- FAIL: TestAtomicWriteNeverExposesAHalfWrittenFile (0.01s)
✓ 变异被抓住: 读不懂的状态文件被删除
    --- FAIL: TestLoadStatesIgnoresGarbageButDoesNotDeleteIt (0.01s)
✓ 变异被抓住: 不核对目录名和状态文件里的 UID
    --- FAIL: TestLoadStatesIgnoresGarbageButDoesNotDeleteIt (0.01s)
✓ 变异被抓住: 不清理崩溃遗留的临时文件
    --- FAIL: TestLoadStatesIgnoresGarbageButDoesNotDeleteIt (0.00s)
✓ 变异被抓住: 孤儿判定只看名字，不看 UID
    --- FAIL: TestRecreatedPodWithTheSameNameDoesNotInheritTheOldProcess (5.03s)
✓ 变异被抓住: 孤儿判定不看节点
    --- FAIL: TestPodBoundToAnotherNodeIsAnOrphanHere (5.04s)
✓ 变异被抓住: 不等 informer 同步完就判定孤儿
    --- FAIL: TestRestartAdoptsRunningProcessesWithoutRestartingThem (5.04s)
✓ 变异被抓住: 杀孤儿不核对身份
    --- FAIL: TestPidReuseNeverKillsAnUnrelatedProcess (0.28s)
✓ 变异被抓住: 不管开机 ID（孤儿路径）
    --- FAIL: TestRebootedHostDoesNotKillOrphanCandidatesEither (0.13s)
✓ 变异被抓住: 孤儿的目录不回收
    --- FAIL: TestOrphanIsKilledWhenItsPodWasForceDeletedWhileTheKubeletWasDown (0.03s)
✓ 变异被抓住: 孤儿不计数
    --- FAIL: TestOrphanIsKilledWhenItsPodWasForceDeletedWhileTheKubeletWasDown (5.03s)
✓ 变异被抓住: 启动时不读状态文件
    --- FAIL: TestRestartAdoptsRunningProcessesWithoutRestartingThem (5.04s)
✓ 变异被抓住: worker 不取自己的状态
    --- FAIL: TestRestartAdoptsRunningProcessesWithoutRestartingThem (5.03s)
✓ 变异被抓住: 认领不核对开机 ID
    --- FAIL: TestRebootedHostForgetsTheOldProcesses (5.02s)
✓ 变异被抓住: 认领后不通知 worker 进程已退出
    --- FAIL: TestAdoptionAfterTheKubeletProcessIsKilled (5.04s)
✓ 变异被抓住: 认领的容器不启动探针
    --- FAIL: TestAdoptedContainersGetTheirProbesBack (5.09s)
✓ 变异被抓住: 亲眼看着退出的容器不恢复退出码（init 会重跑）
    --- FAIL: TestInitContainersAreNotRerunAfterAKubeletRestart (0.13s)
✓ 变异被抓住: 进程退出时不更新状态文件
    --- FAIL: TestAnExitObservedBeforeTheRestartKeepsItsRealExitCode (0.12s)
✓ 变异被抓住: 进程启动后不记录它的身份
    --- FAIL: TestRestartAdoptsRunningProcessesWithoutRestartingThem (5.04s)
✓ 变异被抓住: 认领时不沿用原来的端口（重新分配）
    --- FAIL: TestRestartAdoptsRunningProcessesWithoutRestartingThem (0.06s)
✓ 变异被抓住: 认领的端口不登记（别的 Pod 会拿到同一个号码）
    --- FAIL: TestReserveClaimsExactlyTheGivenPortsAtomically (0.00s)
✓ 变异被抓住: 预订端口不检查冲突
    --- FAIL: TestReserveClaimsExactlyTheGivenPortsAtomically (0.00s)
✓ 变异被抓住: Pod 在被删除时重启，不先认领就去终止
    --- FAIL: TestPodBeingDeletedWhileTheKubeletRestartsIsStillStopped (5.03s)
✓ 变异被抓住: 死亡的容器不标记为 ContainerStatusUnknown
    --- FAIL: TestContainerThatDiedWhileTheKubeletWasDownIsRestartedWithUnknownStatus (0.10s)
✓ 变异被抓住: 容器死亡时不清理组内残留
    --- FAIL: TestStragglersOfADeadContainerAreSweptDuringRecovery (5.04s)
```

## 这一课留下的缺口

1. **`Start` 和 `persist` 之间的崩溃窗口。** 进程已经 fork 出来，状态文件还没写——此刻 kubelet 被杀，这个进程没有任何记录，重启后无人认领、也不会被当孤儿清理。真实实现的做法是"先写意图、再启动、再补全"；我们的补救只有 `POD_UID` 标记 + 进程组，需要额外的全局扫描，没做。
2. **退避状态丢失。** `CrashLoopBackOff` 的当前延迟和 `lastState` 没有持久化，重启之后退避从头计。
3. **退出码未知。** 认领来的进程不是我们的孩子，拿不到真实退出码，统一报告 137。真实 Kubernetes 由容器运行时（containerd-shim）保存退出码；我们没有这一层。
4. **就绪状态重置。** 认领之后探针重新开始计数，Pod 会短暂地回到 NotReady，等探针重新成功。
5. **没有状态文件的 Pod 目录。** 目录存在但没有 `state.json`（比如在第一次 `persist` 之前崩溃），目前原样不动。
6. **没有目录锁。** 两个 kubelet 同时指向同一个 `RootDir` 会互相认领对方的进程。真实实现会用 `flock`。
7. **fsync 的效果无法在测试里验证。** 我们能验证"rename 之前崩溃时旧文件完好"，但没法验证"断电后数据真的在磁盘上"。
8. **一个极小的竞态。** 核对身份和 `kill` 之间不是原子的；`pidfd_send_signal` 能彻底关上它（用 pidfd 而不是 pid 发信号），我们的 `Signal` 在 pidfd 模式下没有这样做。
9. **孤儿直接 SIGKILL。** 不走优雅终止。对"API 早已宣告不存在"的 Pod 这是合理的，但没有给应用留下清理的机会。

下一课（O.20）：kubelet 这一半告一段落，转到 OpenSandbox 自己的 CRD——`BatchSandbox` 控制器：一次声明 N 个沙箱，控制器把它们调度、创建、收敛。

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 凭 pid 认领进程 | pid 会被回收再分配，认错就可能杀掉无辜进程；用 pid + 进程启动时间（starttime）作为身份 |
| 状态文件直接覆盖写 | 崩溃时留下半截文件；同目录临时文件 + rename 原子写入 |
| 重启后重新启动所有容器 | 每次升级 kubelet 都重启全部业务；先对账，能认领的就认领 |
| 认领后不保留端口 | 新 Pod 可能分到同一端口；认领时要把端口标记为占用 |
| 没有 API 里对应 Pod 的记录就放着不管 | 它们是孤儿，进程继续占资源；必须清理 |

## 思考题

1. （原理）为什么 pid + starttime 能唯一标识一个进程？
2. （变形）被认领的进程不是 kubelet 的子进程，怎么知道它退出了？
3. （场景）kubelet 重启后发现一个 Pod 的进程还在，但 API 里 Pod 已被删除，怎么办？

## 艾宾浩斯复习区

**次日**：不看代码，说出“记住、认得、对账”三件事分别对应哪个模块。
**第 4 天**：手写 `ProcID{pid, startTime}` 的读取（/proc/<pid>/stat 第 22 字段）和比较函数。

- 答案要点（先自己做，再看答案）
    1. 同一 pid 在不同时间可属于不同进程，但同一 pid 的启动时间（来自 /proc/<pid>/stat）不会相同；两者一起才不会认错。
    2. 不能 `Wait`；改为轮询 /proc 或 pidfd 检测，退出码拿不到时如实标记为未知——这是 `adopt` 监督者的局限。
    3. 这是孤儿：按优雅终止流程杀掉并清理目录和端口记录，而不是认领。

> ⚠️
>
> **需核对**：无法获得被认领进程的真实退出码是已知局限；/proc 字段解析依赖 Linux，其他系统不适用。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.18 节点的生与死：租约心跳、失联检测与驱逐](O.18-%E8%8A%82%E7%82%B9%E7%9A%84%E7%94%9F%E4%B8%8E%E6%AD%BB%EF%BC%9A%E7%A7%9F%E7%BA%A6%E5%BF%83%E8%B7%B3%E3%80%81%E5%A4%B1%E8%81%94%E6%A3%80%E6%B5%8B%E4%B8%8E%E9%A9%B1%E9%80%90.md)　｜　下一篇：[O.20 BatchSandbox 控制器：一次声明 N 个沙箱](O.20-BatchSandbox-%E6%8E%A7%E5%88%B6%E5%99%A8%EF%BC%9A%E4%B8%80%E6%AC%A1%E5%A3%B0%E6%98%8E-N-%E4%B8%AA%E6%B2%99%E7%AE%B1.md)
