# S.2e 资源与回收：rlimit、cgroup、超时与输出上限

> 必修 ｜ 建议 90 分钟 ｜ 运行验证：部分实跑 ｜ 版本基线：Go 1.27.1

> ⌨️
>
> 本课现在是「逐课可敲」：往下翻到「跟敲」一节，按步骤照着敲就能把 minibox 的这一课实现出来；原来的「巩固实验」改为选做。

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 S · P0 必修｜预计 90 分钟｜前置：S.1c、S.2a｜你的沙箱最容易出生产事故的一课

## 🎯 今天学什么

不可信代码一定会：吃光内存、造进程炸弹、死循环、刷屏输出、故意不退出。这一课让你做到"**每一种失败都被限制住，并且能被准确分类**"：rlimit（进程级）、cgroup（组级）、墙钟超时、输出上限，以及一个调用方真正需要的 `Reason`（正常退出 / 被信号杀 / 超时 / OOM / 输出超限）。

## 为什么要有这一课（和你的工作的联系）

你做 Prometheus、k8s 的日常里，OOMKilled、CPU throttling、`pids.max` 打满、`ulimit -n` 都是同一套机制的不同侧面。理解它们在内核里怎么起作用，才能在告警里一眼判断是限额太小还是程序有 bug。

## 1. rlimit：进程级，容易误用

实测几个关键事实（见代码先行）：

- `RLIMIT_NOFILE` 有效，行为符合直觉（超过后 `too many open files`）。
- `RLIMIT_AS`（地址空间）**会让 Go 程序直接崩溃**：Go 运行时启动时要预留大块虚拟地址空间，限制到 256MiB 仍然 `failed to reserve page summary memory`。不要用它限制内存，用 cgroup。
- `RLIMIT_CPU` 是**累计 CPU 时间**，不是墙钟；soft 超限发 SIGXCPU，hard 超限发 SIGKILL。程序可以捕获 SIGXCPU 做清理，但如果不退出会一路拖到 hard。
- `RLIMIT_NPROC` 是**按用户（UID）计数**，不是按沙箱计数；而 root 有 `CAP_SYS_RESOURCE`，不受限制。想限制"这个沙箱最多多少进程"，用 cgroup 的 pids 控制器。

## 2. cgroup：真正的资源围栏

内存（`memory`）、进程数（`pids`）、CPU 配额（`cpu`）三个控制器各管一块：

| 用途 | cgroup v1（本机） | cgroup v2 |
| --- | --- | --- |
| 内存上限 | `memory.limit_in_bytes` | `memory.max` |
| CPU 配额 | `cpu.cfs_quota_us` 与 `cpu.cfs_period_us` | `cpu.max`（"配额 周期"一行） |
| 进程数 | `pids.max` | `pids.max` |
| OOM 计数 | `memory.oom_control` 里的 oom_kill | `memory.events` 里的 oom_kill |
| 杀掉组内所有进程 | 遍历 `cgroup.procs` 逐个 kill | 写 `cgroup.kill`（内核 5.14 及以上） |
| 目录结构 | 每个控制器一棵独立的树 | 统一层级；子组能用哪些控制器取决于父组的 `cgroup.subtree_control` |

启动顺序要点：父进程先 `cmd.Start()`，此时 init 阶段阻塞在同步管道上；父进程把它的 PID 写进 cgroup，**再**发配置并放行。这样目标程序从第一条指令起就在限额之内。

## 3. 墙钟超时与"杀掉整棵树"

超时到了要杀的不是一个进程，而是它启动的所有后代。有两道保险：①杀 PID 命名空间的 PID 1（S.2a：内核会杀掉命名空间里所有进程）；②cgroup 里逐个 kill。实测关掉 cgroup 只靠 PID 命名空间，残留进程也是 0（开启 cgroup 同样是 0）；cgroup 单独能否清干净本课没有单独测，两道都留着是因为它们失败的方式不同（比如目标逃出了 PID 命名空间时只有 cgroup 还能找到它）。

## 4. 输出上限

不限制输出，用户代码一个 `for { print }` 就能把你的内存撑爆。做法：stdout 和 stderr **合计**计数，超限后保留已有部分，标记 `Truncated`，杀掉沙箱；写入函数要继续返回成功并丢弃数据，否则子进程会被写满的管道卡住。

## 5. 给结果分类

调用方需要的是原因，不是"退出码非 0"。分类顺序：我们自己发的杀（超时/输出超限）优先 → 有 OOM 计数且被信号杀 → 被其他信号杀 → 正常退出（含非零退出码）。

## 代码先行

实测（Go 1.24.7，Linux 6.18，root；cgroup v1 混合模式）：

```
[rlimit]
RLIMIT_NOFILE=16 → 打开了 11 个文件后失败: too many open files
RLIMIT_AS= 64MiB / 256MiB，Go 程序只想分配 32MiB → fatal error: failed to reserve page summary memory
RLIMIT_AS=1024MiB                                → 分配并触碰 32MiB 成功
RLIMIT_CPU soft=hard=1s，忙等 5s → 墙钟 1.3s 被杀
RLIMIT_CPU soft=1s hard=3s，忙等 5s → 墙钟 4.25s 被杀（捕获 SIGXCPU 但不退出，仍拖到 hard）
root + RLIMIT_NPROC=3，起 10 个 → 10 个全部成功     （root 不受限）
uid=65534 + RLIMIT_NPROC=3，起 10 个 → runtime: failed to create new OS thread ... fatal error: newosproc

[cgroup v1]
memory 32MiB，触碰 100MiB → 被信号杀死；oom_control 里 oom_kill 1；failcnt=38
同一个 cgroup 触碰 10MiB   → 成功
pids.max=6（含 Go 运行时线程！）想起 20 个 sleep → 第 3 个 fork 失败 EAGAIN
cpu 50ms/100ms，忙等墙钟 2.03s → CPU 时间 1.02s（50%）；cpu.stat: nr_periods 21 nr_throttled 19
对照无限额，墙钟 2.01s → CPU 时间 1.03s（51%）      ← 注意：见下面的说明
cgroup 48MiB，存活数据 30MiB：不设 GOMEMLIMIT → 被杀；GOMEMLIMIT=40MiB → 存活
组里还有进程时 rmdir → device or resource busy；进程被回收后 → 成功

[minibox 整体]
32MiB 上限，触碰 100MiB → reason=oom signal=9 oom_kills=1 wall=226ms
32MiB 上限，触碰 10MiB  → reason=exited exit=0
pids.max=16，想起 200 个 → 第 6 个子进程失败 resource temporarily unavailable（已成功 5）
超时 2s，cpu=50% 的忙等 → reason=timeout wall=2.01s
超时杀整棵树（1 主进程 + 3 个 sleep 30）→ reason=timeout，返回后宿主残留进程=0（有无 cgroup 都一样）
孤儿：主进程先退出留下孙进程 → reason=exited，残留=0
flood 200MiB，OutLimit=1MiB → reason=output_limit truncated=true len(stdout)=1048576 wall=10ms
NoFile=64 → 打开 59 个后失败: too many open files
```

**CPU 配额那两行要这样读**：本机 vCPU 只拿到大约 50%～69% 的物理时间，所以"无限额"的对照组也只有 51%，百分比**无法区分**有没有限额。真正的证据是 `cpu.stat` 里的 `nr_throttled`（21 个周期里 19 个被节流）。换到独占 CPU 的机器上，对照组应该接近 100%。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 用 RLIMIT_AS 限制内存 | Go 程序启动就崩；而且它限的是虚拟地址空间，不是实际用量 |
| 用 RLIMIT_NPROC 限制沙箱进程数 | 按 UID 计数，多个沙箱用同一个 uid 会互相影响；root 完全不受限 |
| pids.max 设得太小 | Go 运行时的线程也计数，程序还没做事就 fork 失败；本课 pids.max=6 时只成功起了 2 个子进程 |
| 不把 init 放进 cgroup 就放行 | 目标程序前几毫秒不受限；先入组、后放行 |
| cgroup 里还有进程就 rmdir | 返回 EBUSY；先杀光并等进程被回收，带重试 |
| 只看退出码判断 OOM | OOM 是 SIGKILL，和被你超时杀掉的信号一样，必须看 OOM 计数并把"我们发的杀"排在最前面 |
| Go 程序在 cgroup 里不设 GOMEMLIMIT | GC 不知道上限，存活数据接近上限时被 OOM；设为上限的 80% 左右（实测 48MiB 组里 40MiB 存活） |
| 输出写入函数返回错误 | 子进程被卡在写管道上，永远等不到被杀的那一刻；超限后假装写成功并丢弃 |

## 和你的工作的联系

k8s 里 `resources.limits.memory` 就是 `memory.max`，OOMKilled 就是第 5 节里的 OOM 计数；CPU limit 就是 cpu.max，节流指标是 `container_cpu_cfs_throttled_periods_total`，来源就是 cpu.stat。你可以把这一课的结果直接对上 Grafana 里的面板。

## 思考题

1. （原理）为什么内存超限时进程是被 SIGKILL 而不是收到可捕获的信号？
2. （变形）超时杀树时，为什么杀掉 PID 命名空间的 1 号进程就够了？它在什么情况下不够？
3. （场景）线上沙箱"偶发被杀、没有 OOM 告警"，你要查哪些指标和文件？
4. （设计）CPU 限制用配额（cpu.max）还是 cpuset 绑核？各自对延迟的影响是什么？

## 跟敲：把 minibox 一课一课敲出来

接着上一课的 minibox 项目往下敲（规则同 S.1a：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `09-s2e`。

**第 1 步：`Config` 和 `Result` 各加几个字段，再加两种"结束原因"。** 到这里沙箱已经"看不见"和"碰不到"宿主了，但还没有管住它"用多少"——内存、进程数、CPU、文件描述符、输出量，任何一个失控都能拖垮宿主。这一课补全这五道闸。

**修改 `box/config.go`**：在下面这行之后插入新代码

锚点行：

```go
Init bool
```

插入的代码：

```go
// cgroup 内存上限（字节），0 表示不限。
MemBytes int64
// cgroup 进程数上限，0 表示不限。
PidsMax int
// cgroup CPU 上限，100 表示一个核，50 表示半个核，0 表示不限。
CPUPct int
// RLIMIT_NOFILE：最多能同时打开多少个文件描述符，0 表示不改。
NoFile uint64
// stdout 与 stderr 合计最多保留多少字节，超过就杀掉沙箱；0 表示不限。
OutLimit int `json:"-"`
```

**修改 `box/config.go`**：在下面这行之后插入新代码

锚点行：

```go
ReasonTimeout Reason = "timeout"
```

插入的代码：

```go
// 触发 cgroup 内存上限，被内核 OOM 杀手杀掉。
ReasonOOM Reason = "oom"
// 输出超过 OutLimit，被我们杀掉。
ReasonOutputLimit Reason = "output_limit"
```

**修改 `box/config.go`**：在下面这行之后插入新代码

锚点行：

```go
Wall time.Duration
```

插入的代码：

```go
// 沙箱里 PID 1 及其已被回收的后代消耗的 CPU 时间（用户态 + 内核态）。
CPU time.Duration
// 本次运行中 cgroup 里发生的 OOM 杀进程次数。
OOMKills int64
// 输出是否因为超过 OutLimit 而被截断。
Truncated bool
```

**第 2 步：cgroup。** cgroup 是内核"记账 + 限额"的机制：把一组进程放进同一个 cgroup，就能给这一组设总额。它有两套完全不同的文件布局：**v1**（每个控制器一棵独立的树）和 **v2**（统一的一棵树）。我们用一个 `Cgroup` 接口把它们藏起来，运行时按 `/sys/fs/cgroup/cgroup.controllers` 是否存在来选。

⚠️ 作者的环境是 v1 混合模式，**v2 的实现没有在真机上跑过**，只对照内核文档写的；你的机器如果是 v2（现代发行版的默认），请留意测试结果，必要时对照 cgroup v2 文档) 核对。

**新建 `box/cgroup.go`**

```go
package box

import (
	"fmt"
	"os"
	"path/filepath"
	"strconv"
	"strings"
	"sync/atomic"
	"syscall"
	"time"
)

// seq 用来给每次运行的 cgroup 起一个不重名的名字。
var seq atomic.Int64

// Cgroup 抽象了 v1 / v2 两种布局。
type Cgroup interface {
	// Add 把进程放进这个 cgroup。放进去之后它 fork 的所有后代都自动在组里。
	Add(pid int) error
	// KillAll 给组里所有进程发 SIGKILL。
	KillAll() error
	// OOMKills 返回这个组里发生过多少次 OOM 杀进程。
	OOMKills() int64
	// Remove 杀光残留进程并删除 cgroup 目录。
	Remove() error
}

func cgroupV2() bool {
	_, err := os.Stat("/sys/fs/cgroup/cgroup.controllers")
	return err == nil
}

// NewCgroup 按 c 里的限额创建一个 cgroup；如果一项限额都没设，返回一个什么都不做的空实现。
func NewCgroup(name string, c Config) (Cgroup, error) {
	if c.MemBytes == 0 && c.PidsMax == 0 && c.CPUPct == 0 {
		return nopCg{}, nil
	}
	if cgroupV2() {
		return newV2(name, c)
	}
	return newV1(name, c)
}

type nopCg struct{}

func (nopCg) Add(int) error   { return nil }
func (nopCg) KillAll() error  { return nil }
func (nopCg) OOMKills() int64 { return 0 }
func (nopCg) Remove() error   { return nil }

// write 往 cgroup 的控制文件里写一个值。
func write(dir, file, val string) error {
	return os.WriteFile(filepath.Join(dir, file), []byte(val), 0)
}

// killProcs 读 cgroup.procs，把里面的进程逐个 SIGKILL。
func killProcs(dir string) {
	b, _ := os.ReadFile(filepath.Join(dir, "cgroup.procs"))
	for _, f := range strings.Fields(string(b)) {
		if p, err := strconv.Atoi(f); err == nil {
			_ = syscall.Kill(p, syscall.SIGKILL)
		}
	}
}

// rmdirRetry 删除 cgroup 目录。进程刚被杀死，内核可能还没来得及清理，所以短暂重试。
func rmdirRetry(dirs ...string) error {
	var last error
	for _, d := range dirs {
		last = nil
		for i := 0; i < 50; i++ {
			if last = syscall.Rmdir(d); last == nil || last == syscall.ENOENT {
				last = nil
				break
			}
			time.Sleep(10 * time.Millisecond)
		}
		if last != nil {
			return fmt.Errorf("rmdir %s: %w", d, last)
		}
	}
	return nil
}

// oomKillCount 从 "key N" 格式的文件里找 oom_kill 那一行。v1 的 memory.oom_control 和 v2 的 memory.events 都是这个格式。
func oomKillCount(path string) int64 {
	b, _ := os.ReadFile(path)
	for _, l := range strings.Split(string(b), "\n") {
		if strings.HasPrefix(l, "oom_kill ") {
			n, _ := strconv.ParseInt(strings.Fields(l)[1], 10, 64)
			return n
		}
	}
	return 0
}

// ---------------- cgroup v1：每个控制器一棵树 ----------------

type v1 struct{ dirs map[string]string }

func newV1(name string, c Config) (Cgroup, error) {
	g := &v1{dirs: map[string]string{}}
	mk := func(ctrl string, files map[string]string) error {
		d := filepath.Join("/sys/fs/cgroup", ctrl, name)
		if err := os.Mkdir(d, 0o755); err != nil {
			return fmt.Errorf("mkdir %s: %w", d, err)
		}
		g.dirs[ctrl] = d
		for k, v := range files {
			if err := write(d, k, v); err != nil {
				return fmt.Errorf("%s/%s: %w", ctrl, k, err)
			}
		}
		return nil
	}
	var err error
	if c.MemBytes > 0 {
		err = mk("memory", map[string]string{"memory.limit_in_bytes": strconv.FormatInt(c.MemBytes, 10), "memory.swappiness": "0"})
	}
	if err == nil && c.PidsMax > 0 {
		err = mk("pids", map[string]string{"pids.max": strconv.Itoa(c.PidsMax)})
	}
	if err == nil && c.CPUPct > 0 {
		// 每 100ms 一个周期，quota 是这个周期里允许跑多少微秒：50% → 50000。
		err = mk("cpu", map[string]string{"cpu.cfs_period_us": "100000", "cpu.cfs_quota_us": strconv.Itoa(c.CPUPct * 1000)})
	}
	if err != nil {
		_ = g.Remove()
		return nil, err
	}
	return g, nil
}

func (g *v1) Add(pid int) error {
	for _, d := range g.dirs {
		if err := write(d, "cgroup.procs", strconv.Itoa(pid)); err != nil {
			return err
		}
	}
	return nil
}

func (g *v1) KillAll() error {
	for _, d := range g.dirs {
		killProcs(d)
	}
	return nil
}

func (g *v1) OOMKills() int64 {
	d, ok := g.dirs["memory"]
	if !ok {
		return 0
	}
	return oomKillCount(filepath.Join(d, "memory.oom_control"))
}

func (g *v1) Remove() error {
	_ = g.KillAll()
	var ds []string
	for _, d := range g.dirs {
		ds = append(ds, d)
	}
	return rmdirRetry(ds...)
}

// ---------------- cgroup v2：统一层级（本机是 v1 混合模式，这一段没有在真机上运行过） ----------------

type v2 struct{ dir string }

func newV2(name string, c Config) (Cgroup, error) {
	root := "/sys/fs/cgroup"
	parent := filepath.Join(root, "minibox")
	if err := os.MkdirAll(parent, 0o755); err != nil {
		return nil, err
	}
	// 子 cgroup 能用哪些控制器，取决于父 cgroup 的 subtree_control。
	_ = write(root, "cgroup.subtree_control", "+memory +pids +cpu")
	_ = write(parent, "cgroup.subtree_control", "+memory +pids +cpu")
	d := filepath.Join(parent, name)
	if err := os.Mkdir(d, 0o755); err != nil {
		return nil, err
	}
	g := &v2{dir: d}
	set := func(f, v string) error {
		if err := write(d, f, v); err != nil {
			return fmt.Errorf("%s: %w", f, err)
		}
		return nil
	}
	var err error
	if c.MemBytes > 0 {
		if err = set("memory.max", strconv.FormatInt(c.MemBytes, 10)); err == nil {
			err = set("memory.swap.max", "0")
		}
	}
	if err == nil && c.PidsMax > 0 {
		err = set("pids.max", strconv.Itoa(c.PidsMax))
	}
	if err == nil && c.CPUPct > 0 {
		err = set("cpu.max", fmt.Sprintf("%d 100000", c.CPUPct*1000))
	}
	if err != nil {
		_ = g.Remove()
		return nil, err
	}
	return g, nil
}

func (g *v2) Add(pid int) error { return write(g.dir, "cgroup.procs", strconv.Itoa(pid)) }

func (g *v2) KillAll() error {
	if err := write(g.dir, "cgroup.kill", "1"); err == nil { // Linux 5.14+ 才有 cgroup.kill
		return nil
	}
	killProcs(g.dir)
	return nil
}

func (g *v2) OOMKills() int64 { return oomKillCount(filepath.Join(g.dir, "memory.events")) }

func (g *v2) Remove() error { _ = g.KillAll(); return rmdirRetry(g.dir) }
```

**第 3 步：输出上限。** 一个无限循环 `print` 的程序，几秒钟就能让我们的进程吃光内存。做法：自己实现一个 `io.Writer`，超过上限后**仍然把管道读空**（假装写成功；否则管道一满，子进程就会卡死在 `write` 上），同时通知 `Run` 把沙箱杀掉。

**新建 `box/outbuf.go`**

```go
package box

import (
	"bytes"
	"sync"
)

// limiter 被 stdout 和 stderr 两个缓冲共享：它们合计不能超过 limit。
type limiter struct {
	mu    sync.Mutex
	limit int
	total int
	// hit 表示已经超限。
	hit bool
	// onLimit 在第一次超限时被调用（在新的 goroutine 里）。
	onLimit func()
}

// capBuf 是一个有上限的 io.Writer。
type capBuf struct {
	l   *limiter
	buf bytes.Buffer
}

func (b *capBuf) Write(p []byte) (int, error) {
	l := b.l
	l.mu.Lock()
	defer l.mu.Unlock()
	if l.limit > 0 && l.total+len(p) > l.limit {
		if keep := l.limit - l.total; keep > 0 {
			b.buf.Write(p[:keep])
			l.total += keep
		}
		if !l.hit {
			l.hit = true
			go l.onLimit()
		}
		return len(p), nil // 假装写成功：继续把管道读空，免得子进程卡死在 write 上
	}
	l.total += len(p)
	return b.buf.Write(p)
}
```

**第 4 步：把它们接进 `Run`。** 一共八处小改动，按出现顺序：

1. 去掉不再需要的 `bytes` 导入，加上 `sync/atomic`；
2. `Run` 开头创建 cgroup，`defer` 里删除；
3. 不再用 `bytes.Buffer`，改用带上限的 `capBuf`；
4. 定义 `kill(原因)`：先杀 cgroup 里的所有进程，再杀整个进程组，并记下原因；
5. **关键顺序**：init 此刻阻塞在 sync 管道上，我们先把它放进 cgroup，再发配置、放行——这样它之后 fork 的一切一出生就在组里；
6. 收尾时读出 CPU、OOM 次数、是否截断；
7. 再用 cgroup 兜底清一次；
8. 结束原因的判定多两种：我们主动杀的（输出超限）和 OOM。

**修改 `box/run.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
import (
	"bytes"
	"context"
```

新：

```go
import (
	"context"
```

**修改 `box/run.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	"os/exec"
	"syscall"
	"time"
)
```

新：

```go
	"os/exec"
	"sync/atomic"
	"syscall"
	"time"
)
```

**修改 `box/run.go`**：在下面这行之前插入新代码

锚点行：

```go
// 三根管道：cfg（父→子，传配置）、sync（父→子，放行信号）、initerr（子→父，init 失败原因）。
```

插入的代码：

```go
// cgroup 要在启动进程之前建好；defer 保证无论怎么返回都会清理。
name := fmt.Sprintf("mb-%d-%d", os.Getpid(), seq.Add(1))
cg, err := NewCgroup(name, cfg)
if err != nil {
	return res, fmt.Errorf("cgroup: %w", err)
}
defer cg.Remove()
```

**修改 `box/run.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
var stdout, stderr bytes.Buffer
```

新：

```go
var killReason atomic.Value // 如果是我们主动杀的，这里记着原因（Reason 类型）
```

**修改 `box/run.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
cmd.Stdout, cmd.Stderr = &stdout, &stderr
```

新：

```go
// kill 立刻杀光：先杀 cgroup 里的所有进程，再杀整个进程组（杀掉组长 PID 1，整个 PID 命名空间随之销毁）。
kill := func(r Reason) {
	killReason.CompareAndSwap(nil, r) // 只记第一个原因
	_ = cg.KillAll()
	_ = syscall.Kill(-cmd.Process.Pid, syscall.SIGKILL)
}
lim := &limiter{limit: cfg.OutLimit, onLimit: func() { kill(ReasonOutputLimit) }}
so, se := &capBuf{l: lim}, &capBuf{l: lim}
cmd.Stdout, cmd.Stderr = so, se
```

**修改 `box/run.go`**：在下面这行之前插入新代码

锚点行：

```go
if err := json.NewEncoder(cfgP.w).Encode(cfg); err != nil {
```

插入的代码：

```go
// init 阶段此刻阻塞在 sync 管道上：先让它入组，再发配置、放行。这样它 fork 的所有后代一出生就在组里。
if err := cg.Add(cmd.Process.Pid); err != nil {
	_ = syscall.Kill(-cmd.Process.Pid, syscall.SIGKILL)
	_ = cmd.Wait()
	return res, fmt.Errorf("join cgroup: %w", err)
}
```

**修改 `box/run.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
res.Stdout, res.Stderr = stdout.Bytes(), stderr.Bytes()
// 兜底：不管怎么结束，组里还活着的进程一律 SIGKILL（ESRCH 说明组已空，忽略）。
_ = syscall.Kill(-cmd.Process.Pid, syscall.SIGKILL)
```

新：

```go
res.Stdout, res.Stderr, res.Truncated = so.buf.Bytes(), se.buf.Bytes(), lim.hit
res.OOMKills = cg.OOMKills()
if ru, ok := cmd.ProcessState.SysUsage().(*syscall.Rusage); ok {
	res.CPU = time.Duration(ru.Utime.Nano() + ru.Stime.Nano())
}
// 兜底：不管怎么结束，组里还活着的进程一律 SIGKILL（ESRCH 说明组已空，忽略）。
_ = syscall.Kill(-cmd.Process.Pid, syscall.SIGKILL)
_ = cg.KillAll() // 再用 cgroup 兜一次：连 setsid 逃出进程组的也跑不掉
```

**修改 `box/run.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
switch {
case ctx.Err() != nil:
	res.Reason = ReasonTimeout
```

新：

```go
// 内核 OOM 杀手杀的是 SIGKILL。如果沙箱里 PID 1 是 mini-init，它会把"目标被 SIGKILL"翻译成退出码 137。
killed := ws.Signaled() || (ws.Exited() && ws.ExitStatus() == 128+int(syscall.SIGKILL))
switch {
case killReason.Load() != nil:
	res.Reason, res.Signal = killReason.Load().(Reason), int(syscall.SIGKILL)
case res.OOMKills > 0 && killed:
	res.Reason, res.Signal = ReasonOOM, int(syscall.SIGKILL)
case ctx.Err() != nil:
	res.Reason = ReasonTimeout
```

**第 5 步：文件描述符上限。** `RLIMIT_NOFILE` 不需要 cgroup，是每个进程自带的 `setrlimit`。放在 init 阶段、`exec` 之前设置，目标程序和它的所有后代都继承。

**修改 `box/init.go`**：在下面这行之前插入新代码

锚点行：

```go
if c.DropCaps {
	if err := dropBounding(); err != nil {
```

插入的代码：

```go
if c.NoFile > 0 {
	if err := syscall.Setrlimit(syscall.RLIMIT_NOFILE, &syscall.Rlimit{Cur: c.NoFile, Max: c.NoFile}); err != nil {
		return stage("rlimit nofile", err)
	}
}
```

**第 6 步：payload 里加"沙箱里的人会做的坏事"。** 吃内存、起一堆进程、空转 CPU、疯狂输出、打开一堆文件、起一棵不肯退出的进程树、起一个孤儿然后自己先退出。

**新建 `payload/load.go`**

```go
package main

import (
	"fmt"
	"os"
	"os/exec"
	"time"
)

// 下面几个函数启动子进程时用 os.Args[0]（自己的路径）而不是写死 /bin/payload：
// 这样把 payload 复制成别的名字时，子进程也会跟着改名，测试就能按名字区分出各自的进程。

// forkbomb 尝试启动 n 个长寿子进程，报告第几个失败了。
func forkbomb(n int) {
	ok := 0
	var cs []*exec.Cmd
	for i := 0; i < n; i++ {
		c := exec.Command(os.Args[0], "sleep", "10")
		if err := c.Start(); err != nil {
			fmt.Printf("第 %d 个子进程失败: %v（已成功 %d）\n", i+1, err, ok)
			break
		}
		cs = append(cs, c)
		ok++
	}
	if ok == n {
		fmt.Println(n, "个全部创建成功")
	}
	for _, c := range cs {
		_ = c.Process.Kill()
		_ = c.Wait()
	}
}

// alloc 分配 mb MiB 并且逐页触碰（不触碰的话内核根本不会真的给内存）。
func alloc(mb int) {
	b := make([]byte, mb<<20)
	for i := 0; i < len(b); i += 4096 {
		b[i] = 1
	}
	fmt.Printf("分配并触碰 %d MiB 成功\n", mb)
}

// spin 空转 CPU，永不返回。
func spin() {
	x := 0
	for {
		x++
	}
}

// flood 往 stdout 写 mb MiB 的垃圾。
func flood(mb int) {
	buf := make([]byte, 64<<10)
	for i := range buf {
		buf[i] = 'x'
	}
	for i := 0; i < mb<<4; i++ {
		os.Stdout.Write(buf)
	}
}

// openfds 一直打开文件直到失败。
func openfds() {
	n := 0
	for {
		f, err := os.Open("/etc/hostname")
		if err != nil {
			fmt.Printf("打开 %d 个后失败: %v\n", n, err)
			return
		}
		_ = f // 故意不关
		n++
	}
}

// tree 启动 n 个长寿子进程，自己也一直睡下去：用来验证超时是否清理了整棵树。
func tree(n int) {
	for i := 0; i < n; i++ {
		_ = exec.Command(os.Args[0], "sleep", "30").Start()
	}
	time.Sleep(30 * time.Second)
}

// orphan 启动一个孙进程后自己先退出，把孙进程留成孤儿。
func orphan() {
	c := exec.Command(os.Args[0], "sleep", "30")
	_ = c.Start()
	fmt.Printf("启动了孙进程 pid=%d 然后退出\n", c.Process.Pid)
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
case "forkbomb":
	n, _ := strconv.Atoi(arg(1, "200"))
	forkbomb(n)
case "alloc":
	mb, _ := strconv.Atoi(arg(1, "64"))
	alloc(mb)
case "spin":
	spin()
case "flood":
	mb, _ := strconv.Atoi(arg(1, "50"))
	flood(mb)
case "openfds":
	openfds()
case "tree":
	n, _ := strconv.Atoi(arg(1, "3"))
	tree(n)
case "orphan":
	orphan()
```

**第 7 步：测试。** 每个限额都做"有限额 / 无限额"的对照，并且断言（而不是只打印）。`needCgroup` 先探测一下当前环境能不能创建 cgroup，不能就跳过——这样测试在容器里或权限不足时不会误报失败。

**新建 `box/limits_test.go`**

```go
package box_test

import (
	"fmt"
	"os"
	"path/filepath"
	"strings"
	"testing"
	"time"

	"example.com/minibox/box"
)

// needCgroup 探测当前环境能不能创建 cgroup；不能就跳过。
func needCgroup(t *testing.T) {
	t.Helper()
	cg, err := box.NewCgroup(fmt.Sprintf("mb-probe-%d", time.Now().UnixNano()), box.Config{PidsMax: 1000})
	if err != nil {
		t.Skipf("不能创建 cgroup: %v", err)
	}
	_ = cg.Remove()
}

// probe 在一个全新的 rootfs 里运行 payload 的副本，副本的文件名全局唯一。
// 沙箱里的进程名（comm）来自可执行文件名，所以 Run 返回之后可以精确地数"属于这次运行的残留进程"，
// 不会被同时在跑的其他测试甚至其他包的测试干扰。
func probe(t *testing.T, c box.Config, args ...string) (box.Result, string) {
	t.Helper()
	name := fmt.Sprintf("pb%d", time.Now().UnixNano()%1e12)
	c.Rootfs = freshRoot(t)
	if err := os.Link(filepath.Join(c.Rootfs, "bin", "payload"), filepath.Join(c.Rootfs, "bin", name)); err != nil {
		t.Fatal(err)
	}
	c.Argv = append([]string{"/bin/" + name}, args...)
	return run(t, c), name
}

func TestMemoryLimit(t *testing.T) {
	needCgroup(t)
	c := rootBase()
	c.MemBytes = 32 << 20
	over := P(t, c, "alloc", "100")
	if over.Reason != box.ReasonOOM || over.OOMKills < 1 || over.Signal != 9 {
		t.Fatalf("触碰 100MiB 应该被 OOM 杀掉: %+v", over)
	}
	under := P(t, c, "alloc", "10")
	if under.Reason != box.ReasonExited || under.ExitCode != 0 || under.OOMKills != 0 {
		t.Fatalf("触碰 10MiB 应该正常: %+v %s", under, txt(under))
	}
	// 有 mini-init 时 PID 1 不会被杀（被杀的是目标），退出码是 137，仍然应该判成 OOM。
	c.Init = true
	viaInit := P(t, c, "alloc", "100")
	if viaInit.Reason != box.ReasonOOM {
		t.Fatalf("mini-init 下也应该判成 OOM: %+v", viaInit)
	}
	t.Logf("32MiB 上限，触碰 100MiB → reason=%s signal=%d oom_kills=%d wall=%v", over.Reason, over.Signal, over.OOMKills, over.Wall.Round(time.Millisecond))
	t.Logf("32MiB 上限，触碰 10MiB  → reason=%s exit=%d %s", under.Reason, under.ExitCode, txt(under))
	t.Logf("同上，但有 mini-init    → reason=%s oom_kills=%d", viaInit.Reason, viaInit.OOMKills)
}

func TestPidsLimit(t *testing.T) {
	needCgroup(t)
	c := rootBase()
	c.PidsMax = 16
	limited := txt(P(t, c, "forkbomb", "200"))
	if want := "resource temporarily unavailable"; !strings.Contains(limited, want) {
		t.Fatalf("pids.max=16 应该让 fork 失败(EAGAIN): %s", limited)
	}
	free := txt(P(t, rootBase(), "forkbomb", "60"))
	if free != "60 个全部创建成功" {
		t.Fatalf("无限制时 60 个应该都成功: %s", free)
	}
	t.Logf("pids.max=16，想起 200 个 → %s", limited)
	t.Logf("无 pids 限制，起 60 个   → %s", free)
}

func TestCPULimit(t *testing.T) {
	needCgroup(t)
	c := rootBase()
	c.CPUPct = 50
	c.Timeout = 2 * time.Second
	half := P(t, c, "spin")
	ratio := float64(half.CPU) / float64(half.Wall)
	if half.Reason != box.ReasonTimeout || ratio < 0.35 || ratio > 0.70 {
		t.Fatalf("50%% 限额下空转应该占 CPU 一半左右: reason=%s wall=%v cpu=%v ratio=%.2f", half.Reason, half.Wall, half.CPU, ratio)
	}
	free := rootBase()
	free.Timeout = 500 * time.Millisecond
	full := P(t, free, "spin")
	fullRatio := float64(full.CPU) / float64(full.Wall)
	if full.Reason != box.ReasonTimeout || fullRatio < 0.8 {
		t.Fatalf("无限额时空转应该吃满一个核: reason=%s ratio=%.2f", full.Reason, fullRatio)
	}
	t.Logf("cpu=50%%，空转 2s → cpu=%v wall=%v 占比=%.0f%%", half.CPU.Round(10*time.Millisecond), half.Wall.Round(10*time.Millisecond), 100*ratio)
	t.Logf("无 cpu 限制，空转 500ms → cpu=%v wall=%v 占比=%.0f%%", full.CPU.Round(10*time.Millisecond), full.Wall.Round(10*time.Millisecond), 100*fullRatio)
}

func TestTimeoutKillsWholeTree(t *testing.T) {
	needCgroup(t)
	for _, withCgroup := range []bool{false, true} {
		c := rootBase()
		c.Timeout = 400 * time.Millisecond
		if withCgroup {
			c.PidsMax = 64
		}
		r, name := probe(t, c, "tree", "3")
		time.Sleep(100 * time.Millisecond)
		left := box.FindByComm(name)
		if r.Reason != box.ReasonTimeout || len(left) != 0 {
			t.Fatalf("cgroup=%v: reason=%s 宿主上残留 %v", withCgroup, r.Reason, left)
		}
		t.Logf("cgroup=%-5v 一个主进程 + 3 个 sleep 30，超时 → reason=%s wall=%v；返回后宿主残留=%d", withCgroup, r.Reason, r.Wall.Round(10*time.Millisecond), len(left))
	}
	r, name := probe(t, rootBase(), "orphan")
	time.Sleep(100 * time.Millisecond)
	if left := box.FindByComm(name); r.Reason != box.ReasonExited || len(left) != 0 {
		t.Fatalf("主进程先退出留下孙进程：reason=%s 残留 %v", r.Reason, left)
	}
	t.Logf("主进程自己先退出，留下孙进程（%s）→ Run 返回后残留=0", txt(r))
}

func TestOutputLimit(t *testing.T) {
	c := rootBase()
	c.OutLimit = 1 << 20
	r := P(t, c, "flood", "200")
	if r.Reason != box.ReasonOutputLimit || !r.Truncated || len(r.Stdout) != 1<<20 || r.Wall > 3*time.Second {
		t.Fatalf("flood 200MiB 应该在 1MiB 处被截断并杀掉: reason=%s truncated=%v len=%d wall=%v", r.Reason, r.Truncated, len(r.Stdout), r.Wall)
	}
	small := P(t, c, "info")
	if small.Truncated || small.Reason != box.ReasonExited {
		t.Fatalf("正常输出不该被截断: %+v", small)
	}
	t.Logf("flood 200MiB，OutLimit=1MiB → reason=%s truncated=%v 保留了 %d 字节 wall=%v", r.Reason, r.Truncated, len(r.Stdout), r.Wall.Round(10*time.Millisecond))
}

func TestNoFileLimit(t *testing.T) {
	c := rootBase()
	c.NoFile = 64
	out := txt(P(t, c, "openfds"))
	var n int
	if _, err := fmt.Sscanf(out, "打开 %d 个后失败", &n); err != nil || n < 30 || n >= 64 || !strings.Contains(out, "too many open files") {
		t.Fatalf("NoFile=64：期望在不到 64 个时失败(EMFILE): %s", out)
	}
	t.Logf("NoFile=64 → %s（Go 运行时自己还占着几个）", out)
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
go test ./box -v -count=1 -run 'MemoryLimit|PidsLimit|CPULimit|WholeTree|OutputLimit|NoFileLimit'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestMemoryLimit
    limits_test.go:56: 32MiB 上限，触碰 100MiB → reason=oom signal=9 oom_kills=1 wall=165ms
    limits_test.go:57: 32MiB 上限，触碰 10MiB  → reason=exited exit=0 分配并触碰 10 MiB 成功
    limits_test.go:58: 同上，但有 mini-init    → reason=oom oom_kills=1
--- PASS: TestMemoryLimit (0.40s)
=== RUN   TestPidsLimit
    limits_test.go:73: pids.max=16，想起 200 个 → 第 4 个子进程失败: fork/exec /bin/payload: resource temporarily unavailable（已成功 3）
    limits_test.go:74: 无 pids 限制，起 60 个   → 60 个全部创建成功
--- PASS: TestPidsLimit (0.11s)
=== RUN   TestCPULimit
    limits_test.go:94: cpu=50%，空转 2s → cpu=1.05s wall=2s 占比=52%
    limits_test.go:95: 无 cpu 限制，空转 500ms → cpu=500ms wall=500ms 占比=99%
--- PASS: TestCPULimit (2.50s)
=== RUN   TestTimeoutKillsWholeTree
    limits_test.go:112: cgroup=false 一个主进程 + 3 个 sleep 30，超时 → reason=timeout wall=400ms；返回后宿主残留=0
    limits_test.go:112: cgroup=true  一个主进程 + 3 个 sleep 30，超时 → reason=timeout wall=400ms；返回后宿主残留=0
    limits_test.go:119: 主进程自己先退出，留下孙进程（启动了孙进程 pid=10 然后退出）→ Run 返回后残留=0
--- PASS: TestTimeoutKillsWholeTree (1.13s)
=== RUN   TestOutputLimit
    limits_test.go:133: flood 200MiB，OutLimit=1MiB → reason=output_limit truncated=true 保留了 1048576 字节 wall=20ms
--- PASS: TestOutputLimit (0.03s)
=== RUN   TestNoFileLimit
    limits_test.go:144: NoFile=64 → 打开 59 个后失败: open /etc/hostname: too many open files（Go 运行时自己还占着几个）
--- PASS: TestNoFileLimit (0.01s)
PASS
ok  	example.com/minibox/box	4.535s
```

运行：

```bash
go test ./box -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/minibox/box	12.422s
```

## 巩固实验（选做，跟敲完成后再做；60–90 分钟）

1. 在 minibox 里实现 `Cgroup` 接口的 v1 版本（内存/进程数/CPU）。
2. 写出六个限额测试：内存 OOM、pids、CPU 节流（用 nr_throttled 断言，不用百分比）、NoFile、输出上限、超时杀树。
3. 复现 RLIMIT_AS 让 Go 崩溃，并写下你的结论。
4. 复现 GOMEMLIMIT 对比：同一个 48MiB 组，存活 30MiB，开关 GOMEMLIMIT。
5. 阅读 v2 对照表，把 v2 版本写出来；在没有 v2 环境时诚实标注"未验证"。

## 艾宾浩斯复习区

**次日**：默写内存、进程数、CPU 三项在 v1 和 v2 下的文件名。

**第 4 天**：给一个 Result 的五种 Reason 各说出一个触发场景，以及判断顺序。

- 答案要点（先自己做，再看答案）
    1. 内核 OOM killer 在内存分配失败的路径上工作，进程可能根本没有机会运行 handler，所以直接 SIGKILL。
    2. 命名空间内所有进程都在 PID 1 之下，杀它内核会杀光其余进程；不够的情况是目标进程已经 setns 逃出该命名空间，或者进程不在同一个 PID 命名空间里。
    3. 先看 cgroup 的 memory.events/oom_control 与 failcnt，再看 dmesg 的 OOM 记录，对比是否被你自己的超时逻辑杀掉，最后看应用自身是否崩溃。
    4. 配额限制总用量，突发时会被节流导致延迟毛刺；绑核给确定性但浪费资源。取决于是否关心尾延迟。

> ⚠️
>
> **需核对**：本机内核 6.18，cgroup 为 **v1 混合模式**，所以只有 v1 路径实跑；**v2 路径的代码按文档写成但没有在 v2 环境运行过**，上表 v2 一列来自文档。CPU 百分比受 vCPU 配额影响不具备区分度，请以 nr_throttled 为准。pids.max 与 OOM 的具体数字（第几个 fork 失败、failcnt）受环境影响，有一定不确定性，关注量级和机制即可。Go 1.25 以后容器感知的 GOMAXPROCS 在本机 Go 1.24.7 下无法验证。课程基线 Go 1.27.1 未验证。minibox 不是生产隔离方案。

---

上一篇：[S.2d 网络隔离、egress 代理与 PID 1 的 init 职责](S.2d-%E7%BD%91%E7%BB%9C%E9%9A%94%E7%A6%BB%E3%80%81egress-%E4%BB%A3%E7%90%86%E4%B8%8E-PID-1-%E7%9A%84-init-%E8%81%8C%E8%B4%A3.md)　｜　下一篇：[S.2 综合项目：自己动手实现 minibox 与逃逸/限额验收套件](S.2capstone-S.2-%E7%BB%BC%E5%90%88%E9%A1%B9%E7%9B%AE%EF%BC%9A%E8%87%AA%E5%B7%B1%E5%8A%A8%E6%89%8B%E5%AE%9E%E7%8E%B0-minibox-%E4%B8%8E%E9%80%83%E9%80%B8%E9%99%90%E9%A2%9D%E9%AA%8C%E6%94%B6%E5%A5%97%E4%BB%B6.md)
