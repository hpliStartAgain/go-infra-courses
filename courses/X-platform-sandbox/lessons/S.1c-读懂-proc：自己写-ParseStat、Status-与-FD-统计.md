# S.1c 读懂 /proc：自己写 ParseStat、Status 与 FD 统计

> 必修 ｜ 建议 60 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> ⌨️
>
> 本课现在是「逐课可敲」：往下翻到「跟敲」一节，按步骤照着敲就能把 minibox 的这一课实现出来；原来的「巩固实验」改为选做。

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 S · P0 必修｜预计 60 分钟｜前置：S.1b｜为 S.3b（给沙箱写 exporter）准备数据来源

## 🎯 今天学什么

`/proc/<pid>/` 里最常用的四个文件：`stat`（状态、父进程、CPU 时间）、`status`（内存、线程）、`fd/`（打开的文件描述符）、`limits` 与 `cgroup`；以及怎样**正确解析**它们，并在"进程随时会消失"的前提下写出稳健的采集代码。

## 为什么要有这一课（和你的工作的联系）

node_exporter、cAdvisor、process-exporter 本质上都在读 /proc 和 cgroup 文件。你维护 Prometheus 和 sandbox 平台，排查"这个沙箱占多少内存/CPU/FD、为什么是僵尸"时，最后看的就是这些文件。自己写一遍解析，才知道指标背后的单位与坑。

## 1. `/proc` 不是磁盘文件

每次 `read` 内核当场生成文本。所以：读到的是某一瞬间的快照；文件大小是 0；列表目录（`ls /proc`）与读取单个进程是两步，**中间进程可能已经退出**，读取会得到 `ENOENT`——这不是错误，是正常竞态，采集代码必须容忍。

## 2. `stat` 的解析陷阱：comm 字段含空格和括号

`/proc/<pid>/stat` 第二个字段是用括号包起来的进程名 `comm`，进程名可以是任意字节，包括空格和括号。**必须从最后一个 `)` 之后再切分**，不能直接按空格切。

```go
type Stat struct {
	PID, PPID, PGRP, Session int
	Comm                     string
	State                    byte
	UTime, STime             uint64 // 单位：时钟 tick（USER_HZ）
	NumThreads               int
	StartTime                uint64
}

const clkTck = 100 // USER_HZ：用户态接口恒为 100，不要和内核 CONFIG_HZ 混淆

func ParseStat(line string) (Stat, error) {
	l := strings.IndexByte(line, '(')
	r := strings.LastIndexByte(line, ')')
	if l < 0 || r < l {
		return Stat{}, fmt.Errorf("bad stat line: %q", line)
	}
	var s Stat
	s.PID, _ = strconv.Atoi(strings.TrimSpace(line[:l]))
	s.Comm = line[l+1 : r]
	f := strings.Fields(line[r+1:]) // f[0]=state f[1]=ppid f[2]=pgrp f[3]=session ...
	if len(f) < 20 {
		return s, fmt.Errorf("short stat: %d fields", len(f))
	}
	s.State = f[0][0]
	s.PPID, _ = strconv.Atoi(f[1])
	s.PGRP, _ = strconv.Atoi(f[2])
	s.Session, _ = strconv.Atoi(f[3])
	s.UTime, _ = strconv.ParseUint(f[11], 10, 64)
	s.STime, _ = strconv.ParseUint(f[12], 10, 64)
	s.NumThreads, _ = strconv.Atoi(f[17])
	s.StartTime, _ = strconv.ParseUint(f[19], 10, 64)
	return s, nil
}
```

## 3. 单位：tick、kB、页

`stat` 里的 CPU 时间单位是时钟 tick（换算 `秒 = tick / 100`）；`status` 里的 `VmRSS`、`VmSize` 单位是 kB；`stat` 里的 rss 字段单位是**页**。把 tick 当毫秒、把页当字节，是自制 exporter 最常见的单位错误。

## 4. 采样 CPU 使用率需要两次采样

`utime+stime` 是累计值。"现在占几个核"= 两次采样的差 / 采样间隔（秒）/ 100。进程退出后累计值随之消失，退出后的最终 CPU 用 `ProcessState.SysUsage()`（`rusage`）拿。

## 5. FD 数量与 limits

`len(ReadDir("/proc/<pid>/fd"))` 就是打开的 FD 数；`/proc/<pid>/limits` 给出各项资源上限，可与 FD 数对比做"快到上限"的告警。读其他用户进程的 `fd` 需要权限（root 或同 uid）。

## 代码先行

实测（Go 1.24.7，Linux 6.18，root）：

```
原始行前 60 字符: 14053 (my (weird) 1 2) S 14038 13017 26399 0 -1 4194304 65 0
朴素 Fields 解析：state="(weird)" ppid="1"（本应是 S 与 14038）
按最后一个 ')' 解析：comm="my (weird) 1 2" state=S ppid=14038 (=我们 true)
helper pid=14326  VmSize=1520 MiB  VmRSS=67 MiB  VmHWM=67 MiB  Threads=4  fd 数=15
运行中采样：utime+stime=22 ticks ≈ 0.22s；退出后 rusage：user=0.35s sys=0.01s（ProcessState 总计 361.7ms）
读取已退出并回收的进程：open /proc/15331/stat: no such file or directory  is ErrNotExist=true
当前 /proc 里有 72 个进程；自己：comm="lab.test" state=S threads=5
/proc/self/limits、/proc/self/cgroup、/proc/self/io、/proc/self/oom_score、/proc/self/cmdline 均可读
```

注意：Go 程序的 `VmSize` 达到 1520 MiB 而 `VmRSS` 只有 67 MiB——Go 运行时会预留大量虚拟地址空间。**监控"内存使用"看 RSS（或 cgroup 的内存统计），不要看 VmSize**。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 按空格切分 `stat` 整行 | 进程名含空格/括号时所有字段错位（上面的例子里 state 和 ppid 全错） |
| 把 `ENOENT` 当作采集失败 | 进程在"列目录"与"读文件"之间退出是常态，应当跳过而不是报错 |
| 把 tick 当毫秒，把页当字节 | 指标数量级错误 |
| 用 `VmSize` 当内存占用 | Go 程序严重高估 |
| 只看累计 CPU 时间 | 需要差分才得到使用率；进程退出后数据消失 |
| 在容器里读 `/proc` 以为是宿主视角 | 看到的是容器的 PID namespace，PID 与宿主不同 |

## 和你的工作的联系

S.3b 会把这里的 `ParseStat`/`Status`/`FDCount` 变成 Prometheus 自定义 Collector：每次抓取读一次 /proc，进程已消失就跳过并计数。对 Hadoop/JVM 进程也是同一套思路：RSS、线程数、FD 数比 JMX 更便宜、更不容易被业务拖垮。

## 思考题

1. （原理）为什么解析 `stat` 必须从最后一个 `)` 之后切分？
2. （变形）进程在你读它的 `stat` 之前就退出并被回收，会返回什么错误？采集器应该如何处理？
3. （场景）告警"某沙箱 RSS 持续增长"，你该看 `VmRSS`、`VmSize` 还是 `VmHWM`？各自代表什么？
4. （设计）两次采样的间隔取多长合适？间隔太短和太长各有什么问题？

## 跟敲：把 minibox 一课一课敲出来

接着上一课的 minibox 项目往下敲（规则同 S.1a：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `03-s1c`。

**第 1 步：把上一课测试里随手写的 `/proc` 解析升级成正式代码。** 要点：`comm` 在括号里，可以包含空格和 `)`，所以先找第一个 `(` 和**最后一个** `)`；其余字段从 `)` 之后开始按空格切。

**新建 `box/procfs.go`**

```go
package box

import (
	"fmt"
	"os"
	"strconv"
	"strings"
	"time"
)

// ProcStat 是 /proc/<pid>/stat 里我们关心的字段。
type ProcStat struct {
	PID, PPID, PGRP int
	Comm            string // 程序名，最多 15 个字符，可以含空格和括号
	State           byte   // R 运行 S 睡眠 D 不可中断睡眠 T 停止 Z 僵尸 ...
	UTime, STime    uint64 // 用户态/内核态 CPU 时间，单位是 clock tick
	NumThreads      int
}

// clkTck 是 sysconf(_SC_CLK_TCK)。Linux 上它几乎总是 100；Go 标准库没有 sysconf，这里直接写死。
const clkTck = 100

// CPU 返回 UTime+STime 换算成的时长。
func (p ProcStat) CPU() time.Duration {
	return time.Duration(p.UTime+p.STime) * time.Second / clkTck
}

// ReadStat 读取并解析 /proc/<pid>/stat。
func ReadStat(pid int) (ProcStat, error) {
	b, err := os.ReadFile("/proc/" + strconv.Itoa(pid) + "/stat")
	if err != nil {
		return ProcStat{}, err
	}
	return ParseStat(string(b))
}

// ParseStat 解析 /proc/<pid>/stat 的一行内容。单独导出，方便用手工构造的怪名字去测试。
func ParseStat(s string) (ProcStat, error) {
	l, r := strings.IndexByte(s, '('), strings.LastIndexByte(s, ')')
	if l < 0 || r < l {
		return ProcStat{}, fmt.Errorf("procfs: 格式不对: %q", s)
	}
	var p ProcStat
	var err error
	if p.PID, err = strconv.Atoi(strings.TrimSpace(s[:l])); err != nil {
		return ProcStat{}, fmt.Errorf("procfs: pid: %w", err)
	}
	p.Comm = s[l+1 : r]
	f := strings.Fields(s[r+1:]) // f[0] 是第 3 个字段 state，所以第 n 个字段对应 f[n-3]
	if len(f) < 18 {
		return ProcStat{}, fmt.Errorf("procfs: 字段太少 (%d): %q", len(f), s)
	}
	atoi := func(i int) int { n, _ := strconv.Atoi(f[i]); return n }
	atou := func(i int) uint64 { n, _ := strconv.ParseUint(f[i], 10, 64); return n }
	p.State = f[0][0]
	p.PPID, p.PGRP = atoi(1), atoi(2)
	p.UTime, p.STime = atou(11), atou(12)
	p.NumThreads = atoi(17)
	return p, nil
}

// Alive 报告进程是否"真的还活着"：存在，并且不是僵尸。
func Alive(pid int) bool {
	p, err := ReadStat(pid)
	return err == nil && p.State != 'Z'
}

// FindByComm 返回所有 comm 完全等于 name 且还活着的进程号。
func FindByComm(name string) []int {
	ents, _ := os.ReadDir("/proc")
	var pids []int
	for _, e := range ents {
		pid, err := strconv.Atoi(e.Name())
		if err != nil {
			continue
		}
		if p, err := ReadStat(pid); err == nil && p.Comm == name && p.State != 'Z' {
			pids = append(pids, pid)
		}
	}
	return pids
}

// StatusField 读取 /proc/<pid>/status 里的一个字段，例如 "VmRSS"、"Seccomp"、"CapEff"。找不到返回 ""。
func StatusField(pid int, key string) string {
	b, err := os.ReadFile("/proc/" + strconv.Itoa(pid) + "/status")
	if err != nil {
		return ""
	}
	for _, line := range strings.Split(string(b), "\n") {
		if k, v, ok := strings.Cut(line, ":"); ok && k == key {
			return strings.TrimSpace(v)
		}
	}
	return ""
}
```

**第 2 步：测试里的辅助函数改成调用正式代码。** 上一课的 `group_test.go` 不用动。

**整体替换为 `box/helpers_test.go`**

```go
package box_test

import (
	"time"

	"example.com/minibox/box"
)

// procStat 保持原来的签名，内部改用 box.ReadStat。
func procStat(pid int) (state byte, ppid int, ok bool) {
	p, err := box.ReadStat(pid)
	if err != nil {
		return 0, 0, false
	}
	return p.State, p.PPID, true
}

func alive(pid int) bool { return box.Alive(pid) }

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

**第 3 步：测试。** 第一个测试喂一行手工构造的 stat，里面故意放了 `)`；第二个用真实进程名里带括号和空格的程序验证。

**新建 `box/procfs_test.go`**

```go
package box_test

import (
	"os"
	"os/exec"
	"path/filepath"
	"strconv"
	"strings"
	"testing"
	"time"

	"example.com/minibox/box"
)

func TestParseStatWeirdComm(t *testing.T) {
	// 手工构造的一行：comm 是 "a b) c"，里面有空格和右括号。
	line := "42 (a b) c) S 1 42 42 0 -1 4194560 100 0 0 0 7 3 0 0 20 0 2 0 123456 1000 10"
	p, err := box.ParseStat(line)
	if err != nil {
		t.Fatal(err)
	}
	if p.PID != 42 || p.Comm != "a b) c" || p.State != 'S' || p.PPID != 1 || p.PGRP != 42 ||
		p.UTime != 7 || p.STime != 3 || p.NumThreads != 2 {
		t.Fatalf("解析错误: %+v", p)
	}
	t.Logf("解析结果: %+v  CPU()=%v", p, p.CPU())
	if _, err := box.ParseStat("garbage"); err == nil {
		t.Fatal("坏格式应该报错")
	}
}

func TestReadStatSelf(t *testing.T) {
	p, err := box.ReadStat(os.Getpid())
	if err != nil {
		t.Fatal(err)
	}
	if p.PID != os.Getpid() || p.PPID != os.Getppid() {
		t.Fatalf("pid=%d ppid=%d，期望 %d %d", p.PID, p.PPID, os.Getpid(), os.Getppid())
	}
	if p.State != 'R' && p.State != 'S' {
		t.Fatalf("state=%c", p.State)
	}
	if p.NumThreads < 1 {
		t.Fatalf("threads=%d", p.NumThreads)
	}
	t.Logf("自己: pid=%d ppid=%d comm=%q state=%c threads=%d", p.PID, p.PPID, p.Comm, p.State, p.NumThreads)
}

// 把 /bin/sleep 复制成一个名字里带括号和空格的文件：comm 就是 "x) R 1 (y"。
func weirdSleep(t *testing.T) string {
	t.Helper()
	b, err := os.ReadFile("/bin/sleep")
	if err != nil {
		t.Skip("找不到 /bin/sleep")
	}
	p := filepath.Join(t.TempDir(), "x) R 1 (y")
	if err := os.WriteFile(p, b, 0o755); err != nil {
		t.Fatal(err)
	}
	return p
}

func TestCommWithParens(t *testing.T) {
	cmd := exec.Command(weirdSleep(t), "30")
	if err := cmd.Start(); err != nil {
		t.Fatal(err)
	}
	defer func() { _ = cmd.Process.Kill(); _ = cmd.Wait() }()
	time.Sleep(50 * time.Millisecond) // 等它 exec 完成，comm 才是新名字
	p, err := box.ReadStat(cmd.Process.Pid)
	if err != nil {
		t.Fatal(err)
	}
	if p.Comm != "x) R 1 (y" || p.State != 'S' || p.PPID != os.Getpid() {
		t.Fatalf("comm=%q state=%c ppid=%d", p.Comm, p.State, p.PPID)
	}
	raw, _ := os.ReadFile("/proc/" + strconv.Itoa(cmd.Process.Pid) + "/stat")
	naive := strings.Fields(string(raw))[2] // 偷懒的写法：按空格切，取第 3 个
	t.Logf("正确解析: comm=%q state=%c；偷懒按空格切得到的\"状态\"= %q（错的）", p.Comm, p.State, naive)
	if naive == string(p.State) {
		t.Fatal("这个名字本该让偷懒写法出错")
	}
}

func TestFindByComm(t *testing.T) {
	path := weirdSleep(t)
	var cmds []*exec.Cmd
	for i := 0; i < 2; i++ {
		c := exec.Command(path, "30")
		if err := c.Start(); err != nil {
			t.Fatal(err)
		}
		cmds = append(cmds, c)
	}
	time.Sleep(50 * time.Millisecond)
	if got := box.FindByComm("x) R 1 (y"); len(got) != 2 {
		t.Fatalf("找到 %v，期望 2 个", got)
	}
	t.Logf("FindByComm 找到 %v", box.FindByComm("x) R 1 (y"))
	for _, c := range cmds {
		_ = c.Process.Kill()
		_ = c.Wait()
	}
	if got := box.FindByComm("x) R 1 (y"); len(got) != 0 {
		t.Fatalf("杀掉之后还剩 %v", got)
	}
}

func TestCPUTimeFromProc(t *testing.T) {
	cmd := exec.Command("/bin/sh", "-c", "while :; do :; done")
	if err := cmd.Start(); err != nil {
		t.Fatal(err)
	}
	defer func() { _ = cmd.Process.Kill(); _ = cmd.Wait() }()
	time.Sleep(500 * time.Millisecond)
	p, err := box.ReadStat(cmd.Process.Pid)
	if err != nil {
		t.Fatal(err)
	}
	if p.CPU() < 50*time.Millisecond {
		t.Fatalf("空转 500ms 后 CPU 时间只有 %v", p.CPU())
	}
	t.Logf("空转 500ms 后：utime+stime = %d ticks = %v", p.UTime+p.STime, p.CPU())
}

func TestStatusField(t *testing.T) {
	name := box.StatusField(os.Getpid(), "Name")
	seccomp := box.StatusField(os.Getpid(), "Seccomp")
	if name == "" || seccomp != "0" {
		t.Fatalf("Name=%q Seccomp=%q", name, seccomp)
	}
	t.Logf("Name=%q Seccomp=%q VmRSS=%q", name, seccomp, box.StatusField(os.Getpid(), "VmRSS"))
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
go test ./box -v -count=1 -run 'Stat|Comm|Find|CPU|Status'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestParseStatWeirdComm
    procfs_test.go:26: 解析结果: {PID:42 PPID:1 PGRP:42 Comm:a b) c State:83 UTime:7 STime:3 NumThreads:2}  CPU()=100ms
--- PASS: TestParseStatWeirdComm (0.00s)
=== RUN   TestReadStatSelf
    procfs_test.go:46: 自己: pid=9684 ppid=9640 comm="box.test" state=R threads=4
--- PASS: TestReadStatSelf (0.00s)
=== RUN   TestCommWithParens
    procfs_test.go:79: 正确解析: comm="x) R 1 (y" state=S；偷懒按空格切得到的"状态"= "R"（错的）
--- PASS: TestCommWithParens (0.05s)
=== RUN   TestFindByComm
    procfs_test.go:99: FindByComm 找到 [9691 9692]
--- PASS: TestFindByComm (0.06s)
=== RUN   TestCPUTimeFromProc
    procfs_test.go:123: 空转 500ms 后：utime+stime = 48 ticks = 480ms
--- PASS: TestCPUTimeFromProc (0.50s)
=== RUN   TestStatusField
    procfs_test.go:132: Name="box.test" Seccomp="0" VmRSS="4680 kB"
--- PASS: TestStatusField (0.00s)
PASS
ok  	example.com/minibox/box	0.621s
```

运行：

```bash
go test ./box -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/minibox/box	2.255s
```

## 巩固实验（选做，跟敲完成后再做；40–60 分钟）

1. 实现 `ParseStat`、`Status(pid)`、`FDCount(pid)`、`ListPIDs()`，用 `os.ReadFile`/`os.ReadDir`，不要引入第三方库。
2. 表驱动测试 `ParseStat`：comm 为 `a b`、`a)b`、`(x)`、空串；字段不足的行；全部期望结果写进测试。
3. 启动一个忙循环子进程，两次采样计算 CPU 使用率，与 `top` 对照，误差应在 10% 内；子进程退出后读取应得到 `ErrNotExist`。
4. 写一个 `Gone(err) bool`，把 `ErrNotExist` 与 `ESRCH` 统一识别为"进程已消失"。

## 艾宾浩斯复习区

**次日**：写出 `stat` 里 comm 字段的解析规则，并说明为什么。

**第 4 天**：默写 CPU 使用率的计算公式（含单位），并说明 `VmRSS`、`VmSize`、`VmHWM` 的区别。

- 答案要点（先自己做，再看答案）
    1. comm 可含空格和括号，只有最后一个 `)` 一定是 comm 的结束；之前的括号可能属于 comm 本身。
    2. `open /proc/<pid>/stat: no such file or directory`，即 `ErrNotExist`；应视为"进程已退出"并跳过，可单独计数而不是当作采集失败。
    3. 内存增长看 `VmRSS`（驻留）；`VmHWM` 是 RSS 的历史峰值，用于判断是否曾经冲高；`VmSize` 是虚拟地址空间，Go 里很大，没有告警价值。
    4. 太短：tick 精度为 10ms，差分噪声大；太长：看不到短时突发。通常和抓取间隔一致（15–60 秒），再用 rate() 在服务端平滑。

> ⚠️
>
> **需核对**：输出在本机（Firecracker 虚机，Linux 6.18，root）实测；不同内核对 `stat` 字段数有所增加，解析时应只依赖前面稳定的字段并检查长度。`USER_HZ=100` 在 x86-64 与 arm64 的 Linux 上成立，其他架构请查手册。课程基线 Go 1.27.1 未在本地验证。

---

上一篇：[S.1b 进程组、孤儿与僵尸：把整棵进程树杀干净](S.1b-%E8%BF%9B%E7%A8%8B%E7%BB%84%E3%80%81%E5%AD%A4%E5%84%BF%E4%B8%8E%E5%83%B5%E5%B0%B8%EF%BC%9A%E6%8A%8A%E6%95%B4%E6%A3%B5%E8%BF%9B%E7%A8%8B%E6%A0%91%E6%9D%80%E5%B9%B2%E5%87%80.md)　｜　下一篇：[S.1d re-exec 与 init 阶段：在 exec 目标程序之前完成准备](S.1d-re-exec-%E4%B8%8E-init-%E9%98%B6%E6%AE%B5%EF%BC%9A%E5%9C%A8-exec-%E7%9B%AE%E6%A0%87%E7%A8%8B%E5%BA%8F%E4%B9%8B%E5%89%8D%E5%AE%8C%E6%88%90%E5%87%86%E5%A4%87.md)
