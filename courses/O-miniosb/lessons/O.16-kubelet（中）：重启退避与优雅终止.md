# O.16 kubelet（中）：重启退避与优雅终止

> 必修 ｜ 建议 120 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 120 分钟｜前置：O.15｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

**kubelet（中）补两个会在生产里出事的缺口：重启退避（指数退避、稳定运行后清零——你看到的 `CrashLoopBackOff`）与优雅终止**（SIGTERM → 宽限期 → SIGKILL，宽限期从 `deletionTimestamp` 算起）。两件事的共同难点是“都跟时间有关，而时间最难测试”——所以测试策略本身就是内容：退避用**假时钟**，优雅终止用**真进程 + 真时钟**，宽限期用**网络分区**场景。

## 为什么要有这一课（和你的工作的联系）

“与时间有关的逻辑怎么测”是所有后端工程师的必修课。假时钟 + 真进程的组合，让你既能快速验证退避序列，又不失真实行为。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `16-o16`。
上一课的 kubelet 能把 Pod 跑起来，但留下了两个会在生产里出事的缺口，这一课补上：

1. **重启是固定延迟。** 一个一启动就崩溃的容器，每 100ms 被拉起一次——烧 CPU、把日志和 API 写满。反过来，一个偶发失败的容器，也不会因为"后来稳定运行了很久"而恢复快速重启。需要 **指数退避**，并且稳定运行之后要**清零**（Kubernetes 里你看到的 `CrashLoopBackOff` 就是它）。
2. **终止是 SIGKILL。** 沙箱里的工作负载没有机会保存状态、关闭连接、通知客户端。需要 **SIGTERM → 宽限期 → SIGKILL**。

这两件事看起来是两个独立功能，但有一个共同的难点：**都跟时间有关，而时间最难测试。** 所以这一课的测试策略本身就是内容：

| 要测的 | 怎么测 |
| --- | --- |
| 退避 10s → 20s → 40s → 80s → 80s | 假时钟：kubelet 用 `FakeClock`，测试用 `Advance` 一步步推进，进程是真的（毫秒退出），时间是假的 |
| 稳定运行后清零 | 同上：让容器"运行"假时钟上的 2 分钟，再让它崩溃，看下一次等多久 |
| SIGTERM 之后优雅退出 | 真进程 + 真时钟：容器用 `trap` 接住 SIGTERM，收尾 0.6 秒才退出 |
| 宽限期到了强制杀 | 真进程忽略 SIGTERM，宽限期设成 1 秒，计时断言"不早于 0.9s、不晚于 4s" |
| 宽限期从 `deletionTimestamp` 算起 | 真进程 + 网络分区：kubelet 晚 2 秒才看到删除事件 |

## 第 1 步：退避策略是一个纯函数

把"下一次等多久"抽成纯函数 `Next(prev, ranFor)`，规则一目了然，也能用一张表格测试覆盖所有边界：

- 第一次失败（`prev == 0`）等 `Base`；
- 之后每次翻倍，封顶 `Max`；
- 如果刚结束的这次运行持续了至少 `ResetAfter`，说明容器后来是健康的，退避**清零**；
- 翻倍溢出（`prev` 非常大）要停在 `Max`，而不是变成负数——负的等待时间等于"立刻重启"，是最坏的 bug。

默认值照搬 Kubernetes：10 秒起步、5 分钟封顶、稳定运行 10 分钟清零。

**新建 `kube/kubelet/backoff.go`**

```go
package kubelet

import "time"

// BackoffPolicy 决定容器退出之后要等多久才重启。
//
// 一个一启动就崩溃的容器如果每 100ms 重启一次，会烧 CPU、写满日志、淹没 API；所以每连续失败一次，
// 等待时间翻倍，直到上限。反过来，一个稳定运行了很久才崩溃的容器，不该继承很久以前的惩罚——
// 运行满 ResetAfter 就让退避从头开始。
type BackoffPolicy struct {
	Base       time.Duration // 第一次重启前的等待，默认 10s
	Max        time.Duration // 等待的上限，默认 5min
	ResetAfter time.Duration // 一次运行至少持续这么久，才把退避清零，默认 10min
}

func (p BackoffPolicy) withDefaults() BackoffPolicy {
	if p.Base <= 0 {
		p.Base = 10 * time.Second
	}
	if p.Max <= 0 {
		p.Max = 5 * time.Minute
	}
	if p.Max < p.Base {
		p.Max = p.Base
	}
	if p.ResetAfter <= 0 {
		p.ResetAfter = 10 * time.Minute
	}
	return p
}

// Next 返回这次退出之后要等待多久。prev 是上一次等待的时长（0 表示之前没有失败过），
// ranFor 是刚刚结束的这次运行持续了多久。它是纯函数，所以可以用表格测试把规则一次说清。
func (p BackoffPolicy) Next(prev, ranFor time.Duration) time.Duration {
	if prev <= 0 || ranFor >= p.ResetAfter {
		return p.Base
	}
	next := prev * 2
	if next <= 0 || next > p.Max { // next <= 0 防止乘法溢出
		return p.Max
	}
	return next
}
```

**新建 `kube/kubelet/backoff_test.go`**

```go
package kubelet

import (
	"testing"
	"time"
)

func TestBackoffNext(t *testing.T) {
	p := BackoffPolicy{Base: 10 * time.Second, Max: 80 * time.Second, ResetAfter: 10 * time.Minute}
	s := time.Second
	cases := []struct {
		name      string
		prev, ran time.Duration
		want      time.Duration
	}{
		{"第一次失败等 Base", 0, 0, 10 * s},
		{"翻倍", 10 * s, 1 * s, 20 * s},
		{"继续翻倍", 20 * s, 1 * s, 40 * s},
		{"到上限", 40 * s, 1 * s, 80 * s},
		{"停在上限", 80 * s, 1 * s, 80 * s},
		{"稳定运行够久：清零", 80 * s, 10 * time.Minute, 10 * s},
		{"差一点点不够久：不清零", 40 * s, 10*time.Minute - 1, 80 * s},
		{"翻倍会溢出时停在上限", time.Duration(1 << 62), 0, 80 * s},
	}
	for _, c := range cases {
		if got := p.Next(c.prev, c.ran); got != c.want {
			t.Errorf("%s: Next(%v, %v) = %v, 想要 %v", c.name, c.prev, c.ran, got, c.want)
		}
	}
}

func TestBackoffDefaults(t *testing.T) {
	d := BackoffPolicy{}.withDefaults()
	if d.Base != 10*time.Second || d.Max != 5*time.Minute || d.ResetAfter != 10*time.Minute {
		t.Fatalf("defaults = %+v", d)
	}
	// Max 小于 Base 是配置错误，宁可把 Max 抬到 Base，也不能让等待时间比 Base 还短。
	if d := (BackoffPolicy{Base: time.Minute, Max: time.Second}).withDefaults(); d.Max != time.Minute {
		t.Fatalf("Max 应被抬到 Base: %+v", d)
	}
}
```

运行：

```bash
go vet ./kube/kubelet/ && go test -count=1 -v -run 'TestBackoff' ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestBackoffNext
--- PASS: TestBackoffNext (0.00s)
=== RUN   TestBackoffDefaults
--- PASS: TestBackoffDefaults (0.00s)
PASS
ok  	example.com/miniosb/kube/kubelet	0.005s
```

## 第 2 步：把退避接进 worker

改动不大，但每处都有原因：

- **`ctr.delay`**：当前这一轮的退避时长，下一次 `Next` 的输入。**`ctr.last`**：上一次运行的终止状态。
- **`maybeRestart`**：第一次发现"该重启"时算出 `restartAt = 退出时刻 + delay`，到点才重启。用的是 `c.finished.Sub(c.started)`——**这次运行持续了多久**，不是"距离上次重启多久"。
- **重启时把终止状态挪进 `lastState`。** 容器重启之后，`state` 变成新的运行，想知道"为什么重启"只能看 `lastState`。这是排查崩溃循环时最重要的一条信息（退出码、时间点）。
- **等待中的容器对外是 `waiting / CrashLoopBackOff`**，刚结束那次运行的细节在 `lastState`。这不是装饰：控制器和 ingress 靠 `state` 判断容器能不能用；`terminated` 会被理解成"这个容器已经完成使命"，而 `waiting` 才是"它还会回来"。

另外把 `Options.RestartDelay` 换成 `Options.Backoff`，测试夹具里用 20ms 起步、80ms 封顶，这样上一课的重启测试依旧是毫秒级。

**修改 `kube/core/pod.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	Ready        bool `json:"ready"`
	RestartCount int  `json:"restartCount"`
}
```

新：

```go
	Ready        bool `json:"ready"`
	RestartCount int  `json:"restartCount"`
	// LastState 是上一次运行结束时的样子。容器重启之后 State 变成新的运行，
	// 想知道"为什么重启"只能看这里（kubectl describe 里的 Last State）。
	LastState *ContainerState `json:"lastState,omitempty"`
}
```

**修改 `kube/kubelet/worker.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	restarts  int
	restartAt time.Time
}
```

新：

```go
	restarts  int
	restartAt time.Time
	// delay 是当前这一轮退避的时长（0 = 还没失败过）；last 是上一次运行的终止状态。
	delay time.Duration
	last  *core.ContainerState
}
```

旧：

```go
	if c.restartAt.IsZero() {
		c.restartAt = c.finished.Add(w.k.opt.RestartDelay)
	}
	if now.Before(c.restartAt) {
		w.wakeAt(c.restartAt.Sub(now))
		return
	}
	c.restarts++
```

新：

```go
	if c.restartAt.IsZero() {
		c.delay = w.k.opt.Backoff.Next(c.delay, c.finished.Sub(c.started))
		c.restartAt = c.finished.Add(c.delay)
	}
	if now.Before(c.restartAt) {
		w.wakeAt(c.restartAt.Sub(now))
		return
	}
	last := w.terminatedState(c)
	c.last = &last
	c.restarts++
```

旧：

```go
func (w *podWorker) ctrStatus(c *ctr, waitingReason string, main bool) core.ContainerStatus {
	st := core.ContainerStatus{RestartCount: c.restarts}
	switch {
	case c.exit != nil:
		code, fin := c.exit.Code, c.finished.UTC()
		reason := "Completed"
		if c.startErr {
			reason = "StartError"
		} else if code != 0 {
			reason = "Error"
		}
		st.ContainerState = core.ContainerState{State: "terminated", Reason: reason, ExitCode: &code, FinishedAt: &fin}
		if !c.startErr {
			s := c.started.UTC()
			st.StartedAt = &s
		}
	case c.proc != nil:
		s := c.started.UTC()
		st.ContainerState = core.ContainerState{State: "running", StartedAt: &s}
		st.Ready = main
	default:
```

新：

```go
// terminatedState 描述容器最近一次结束的样子。
func (w *podWorker) terminatedState(c *ctr) core.ContainerState {
	code, fin := c.exit.Code, c.finished.UTC()
	reason := "Completed"
	if c.startErr {
		reason = "StartError"
	} else if code != 0 {
		reason = "Error"
	}
	st := core.ContainerState{State: "terminated", Reason: reason, ExitCode: &code, FinishedAt: &fin}
	if !c.startErr {
		s := c.started.UTC()
		st.StartedAt = &s
	}
	return st
}

// restartPending 报告容器已经退出、并且还会被重启，也就是正处在退避等待里。
func (w *podWorker) restartPending(c *ctr, main bool) bool {
	if c.exit == nil || w.failed != "" {
		return false
	}
	if main {
		return w.shouldRestart(c)
	}
	return c.exit.Code != 0 && restartPolicy(w.spec) != core.RestartNever
}

func (w *podWorker) ctrStatus(c *ctr, waitingReason string, main bool) core.ContainerStatus {
	st := core.ContainerStatus{RestartCount: c.restarts, LastState: c.last}
	switch {
	case c.exit != nil:
		term := w.terminatedState(c)
		if w.restartPending(c, main) {
			// 等着重启的容器对外就是 waiting/CrashLoopBackOff，刚结束的那次运行挪到 lastState。
			st.ContainerState = core.ContainerState{State: "waiting", Reason: "CrashLoopBackOff"}
			st.LastState = &term
		} else {
			st.ContainerState = term
		}
	case c.proc != nil:
		s := c.started.UTC()
		st.ContainerState = core.ContainerState{State: "running", StartedAt: &s}
		st.Ready = main
	default:
```

**修改 `kube/kubelet/kubelet.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	Runtime        Runtime // 默认 ExecRuntime{}
	RootDir        string  // 每个 Pod 的工作目录（卷、日志）都放在它下面
	HostIP         string  // 写进 status.podIP；默认 127.0.0.1
	PortLo, PortHi int     // 宿主机端口范围 [lo,hi)；默认 20000–30000
	RestartDelay   time.Duration

```

新：

```go
	Runtime        Runtime       // 默认 ExecRuntime{}
	RootDir        string        // 每个 Pod 的工作目录（卷、日志）都放在它下面
	HostIP         string        // 写进 status.podIP；默认 127.0.0.1
	PortLo, PortHi int           // 宿主机端口范围 [lo,hi)；默认 20000–30000
	Backoff        BackoffPolicy // 容器重启的指数退避；零值取默认（10s 起步，5min 封顶，稳定 10min 清零）

```

旧：

```go
	if opt.RestartDelay == 0 {
		opt.RestartDelay = 100 * time.Millisecond
	}

```

新：

```go
	opt.Backoff = opt.Backoff.withDefaults()

```

**修改 `kube/kubelet/kubelet_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
		PortLo: 42000, PortHi: 42500, RestartDelay: 20 * time.Millisecond,
		Logf: t.Logf,
```

新：

```go
		PortLo: 42000, PortHi: 42500,
		Backoff: BackoffPolicy{Base: 20 * time.Millisecond, Max: 80 * time.Millisecond},
		Logf:    t.Logf,
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/kubelet/ && echo vet-ok
```

你应该看到（节选，时间/数字会略有出入）：

```
vet-ok
```

## 第 3 步：用假时钟测退避

kubelet 的 `Clock` 已经是可注入的（上一课就把它传给了 `AfterFunc` 和所有时间戳）。测试里换成 `FakeClock`：

- 容器进程仍然是**真实的**——`exit 1` 几毫秒就退出；
- 但"退避等待多久"由测试**完全掌控**：`clk.Advance(9s)` 之后容器必须**还没**重启，`clk.Advance(1s)` 之后必须重启。

`TestCrashLoopBacksOffExponentially` 对 10 / 20 / 40 / 80 / 80 秒五轮都做这个"差一秒不动、到点就动"的检查。"差一秒不动"这半边尤其重要——只测"最终会重启"，一个**没有退避**的实现也能通过。

`TestBackoffResetsAfterAStableRun` 更精巧：容器脚本检查卷里有没有 `stable` 文件，有就一直运行到 `stop` 文件出现。流程是：崩溃两次（退避 10s、20s）→ 放行第三次运行并让假时钟走 2 分钟（超过 `ResetAfter=60s`）→ 让它崩溃 → 下一次只应该等 `Base=10s`，而不是 40s。

`TestFailingInitContainerAlsoBacksOff` 确认 init 容器失败走的是同一条路径，并且 init 一直失败时主容器一次都不启动。

**新建 `kube/kubelet/backoff_loop_test.go`**

```go
package kubelet

import (
	"os"
	"path/filepath"
	"testing"
	"time"

	"example.com/miniosb/kube/core"
	"example.com/miniosb/kube/workqueue"
)

// fakeClockFixture 起一个用假时钟的 kubelet：退避的等待时间由测试用 Advance 推进，
// 而容器进程仍然是真实的、毫秒级退出的进程。
func fakeClockFixture(t *testing.T, b BackoffPolicy) (*fixture, *workqueue.FakeClock) {
	clk := workqueue.NewFakeClock(time.Date(2026, 1, 1, 0, 0, 0, 0, time.UTC))
	f := newFixture(t, "n1", func(o *Options) { o.Clock = clk; o.Backoff = b })
	return f, clk
}

func waitCrashLoop(f *fixture, pod, ctr string, restarts int) *core.Pod {
	f.t.Helper()
	return f.waitPod(pod, "CrashLoopBackOff", func(p *core.Pod) bool {
		cs := p.Status.ContainerStatuses[ctr]
		return cs.State == "waiting" && cs.Reason == "CrashLoopBackOff" && cs.RestartCount == restarts
	})
}

func TestCrashLoopBacksOffExponentially(t *testing.T) {
	f, clk := fakeClockFixture(t, BackoffPolicy{Base: 10 * time.Second, Max: 80 * time.Second})
	f.create("loop", core.PodSpec{NodeName: "n1",
		Containers: []core.Container{{Name: "app", Command: sh("exit 1")}}})
	s := time.Second
	for i, delay := range []time.Duration{10 * s, 20 * s, 40 * s, 80 * s, 80 * s} {
		p := waitCrashLoop(f, "loop", "app", i)
		cs := p.Status.ContainerStatuses["app"]
		if cs.LastState == nil || cs.LastState.State != "terminated" || cs.LastState.ExitCode == nil || *cs.LastState.ExitCode != 1 {
			t.Fatalf("第 %d 次退避：lastState 应记录上一次的退出: %+v", i, cs.LastState)
		}
		if p.Status.Phase != core.PhaseRunning {
			t.Fatalf("退避期间 Pod 仍是 Running: %+v", p.Status)
		}
		clk.Advance(delay - s)
		never(t, 150*time.Millisecond, "退避没到就重启了", func() bool { return f.rt.count("default/loop/app") > i+1 })
		clk.Advance(s)
		eventually(t, "到期后重启", func() bool { return f.rt.count("default/loop/app") == i+2 })
	}
}

func TestBackoffResetsAfterAStableRun(t *testing.T) {
	f, clk := fakeClockFixture(t, BackoffPolicy{Base: 10 * time.Second, Max: 80 * time.Second, ResetAfter: 60 * time.Second})
	o := f.create("flaky", core.PodSpec{NodeName: "n1", Volumes: []string{"c"},
		Containers: []core.Container{{Name: "app", Command: sh(
			`if [ -e $(VOLUME_C)/stable ]; then while [ ! -e $(VOLUME_C)/stop ]; do sleep 0.02; done; fi; exit 1`)}}})
	vol := filepath.Join(f.root, "pods", o.Metadata.UID, "volumes", "c")
	touch := func(name string) {
		if err := os.WriteFile(filepath.Join(vol, name), nil, 0o644); err != nil {
			t.Fatal(err)
		}
	}
	waitCrashLoop(f, "flaky", "app", 0)
	clk.Advance(10 * time.Second) // 退避 10s
	waitCrashLoop(f, "flaky", "app", 1)
	touch("stable")
	clk.Advance(20 * time.Second) // 退避 20s；第三次运行会一直跑到我们放行
	p := f.waitPod("flaky", "第三次运行中", func(p *core.Pod) bool {
		cs := p.Status.ContainerStatuses["app"]
		return cs.State == "running" && cs.RestartCount == 2
	})
	if ls := p.Status.ContainerStatuses["app"].LastState; ls == nil || ls.ExitCode == nil || *ls.ExitCode != 1 {
		t.Fatalf("重启之后 lastState 仍应说明上一次为什么结束: %+v", ls)
	}
	clk.Advance(2 * time.Minute) // 稳定运行了两分钟，超过 ResetAfter
	touch("stop")
	waitCrashLoop(f, "flaky", "app", 2)
	// 没有清零的话，这里该等 40s；清零了，只等 Base=10s。
	clk.Advance(9 * time.Second)
	never(t, 150*time.Millisecond, "退避没到就重启了", func() bool { return f.rt.count("default/flaky/app") > 3 })
	clk.Advance(time.Second)
	eventually(t, "稳定运行之后只等 Base", func() bool { return f.rt.count("default/flaky/app") == 4 })
}

func TestFailingInitContainerAlsoBacksOff(t *testing.T) {
	f, clk := fakeClockFixture(t, BackoffPolicy{Base: 10 * time.Second})
	f.create("initloop", core.PodSpec{NodeName: "n1", RestartPolicy: core.RestartOnFailure,
		InitContainers: []core.Container{{Name: "setup", Command: sh("exit 2")}},
		Containers:     []core.Container{{Name: "app", Command: sh("exec sleep 300")}}})
	p := waitCrashLoop(f, "initloop", "setup", 0)
	if p.Status.Phase != core.PhasePending {
		t.Fatalf("init 阶段 Pod 应是 Pending: %+v", p.Status)
	}
	clk.Advance(9 * time.Second)
	never(t, 150*time.Millisecond, "退避没到就重启了", func() bool { return f.rt.count("default/initloop/setup") > 1 })
	clk.Advance(time.Second)
	eventually(t, "init 容器重启", func() bool { return f.rt.count("default/initloop/setup") == 2 })
	if n := f.rt.count("default/initloop/app"); n != 0 {
		t.Fatalf("init 一直失败时不能启动主容器: %d", n)
	}
}
```

运行：

```bash
go vet ./kube/kubelet/ && go test -race -count=1 -v -run 'CrashLoop|StableRun|InitContainerAlso' ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestCrashLoopBacksOffExponentially
    worker.go:518: kubelet: report status of default/loop: Put "http://127.0.0.1:44963/api/namespaces/default/pods/loop/status": context canceled
    worker.go:518: kubelet: report status of default/loop: Get "http://127.0.0.1:44963/api/namespaces/default/pods/loop": context canceled
--- PASS: TestCrashLoopBacksOffExponentially (0.82s)
=== RUN   TestBackoffResetsAfterAStableRun
    worker.go:518: kubelet: report status of default/flaky: Put "http://127.0.0.1:42899/api/namespaces/default/pods/flaky/status": context canceled
--- PASS: TestBackoffResetsAfterAStableRun (0.21s)
=== RUN   TestFailingInitContainerAlsoBacksOff
    worker.go:518: kubelet: report status of default/initloop: Put "http://127.0.0.1:41437/api/namespaces/default/pods/initloop/status": context canceled
--- PASS: TestFailingInitContainerAlsoBacksOff (0.18s)
PASS
ok  	example.com/miniosb/kube/kubelet	2.232s
```

运行：

```bash
go test -race -count=1 ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/kube/kubelet	5.110s
```

## 第 4 步：优雅终止

现在处理删除。回顾 apiserver 的行为（O.11）：对一个有宽限期的对象执行删除，**对象不会消失**，而是被打上 `deletionTimestamp = 删除时刻 + 宽限期` 和 `deletionGracePeriodSeconds`；负责停掉工作负载的一方（这里是 kubelet）做完清理后，再用宽限期 0 的 `ForceDelete` 让它真正消失。

kubelet 一侧的流程是：

```
第一次看到 deletionTimestamp：
    标记 terminating（从此 Ready=false、不再重启），给所有容器发 SIGTERM
之后每次 sync：
    还有进程在跑、期限没到 → 安排一个到期唤醒，上报状态，继续等
    进程都退出了        → 清理，ForceDelete
    期限到了还有进程    → SIGKILL，清理，ForceDelete
```

几个需要想清楚的点：

**期限从哪里算起。** 我们每次 `sync` 都读最新 Pod 对象的 `deletionTimestamp`，不自己开表计时。区别在于：如果 kubelet 晚了 2 秒才看到删除事件（网络分区、kubelet 重启），"自己计时"会让容器实际多活 2 秒——宽限期被悄悄拉长了，而且不同 kubelet 的拉长程度不一样。从 `deletionTimestamp` 算起，总时长有上界。代价是依赖 kubelet 与 apiserver 的时钟大致同步；这里两者同机，所以没问题。（真实集群的取舍我不能保证和这里一致——这是这个简化版的设计选择，而不是对 Kubernetes 内部实现的断言。）

**"终止中"是一个本地状态，不能靠每次看 API 推断。** `terminating` 一旦置位就不会取消：就算之后 informer 送来一个更新，SIGTERM 也不会重发、容器也不会重启。`sync` 里 `terminate` 的位置也很关键——它在 `prepare/advance` **之前**并且直接 `return`，所以容器在宽限期内退出（比如 `RestartPolicy=Always`）时，不会被"该重启了"的逻辑拉回来。

**终止期间 Ready 要立刻变 false。** 否则 ingress 会继续把流量送给一个正在关闭的沙箱。所以进入终止时置 `dirty`，让 `report` 把 `Ready=False` 写回去；对象还在（Phase 仍是 Running），但已经不就绪了。

**同一个期限只安排一次唤醒。** 每次 `sync` 都 `wakeAt` 会在进程退出事件频繁时堆积定时器；`armedFor` 记住"已经为这个期限安排过了"。

**没有进程可停就别等。** 一个正处在退避等待里的 Pod（没有任何进程）被删除，不应该傻等 30 秒宽限期。判断条件是 `anyRunning()`，而不是"宽限期到没到"。

`anyRunning` 先 `reap`——判断必须基于最新事实：进程可能刚好在上一刻退出，如果还当它在运行，就会白白等到期限。

**修改 `kube/kubelet/worker.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	dirty        bool // 本地状态变了，还没有成功写回 API
}
```

新：

```go
	dirty        bool // 本地状态变了，还没有成功写回 API

	// 终止流程：第一次看到 deletionTimestamp 时发 SIGTERM，之后只等到期限。
	terminating bool
	armedFor    time.Time // 已经为这个期限安排过唤醒
}
```

旧：

```go
		return w.terminate(ctx)
	}
	w.prepare()
```

新：

```go
		return w.terminate(ctx, pod)
	}
	w.prepare()
```

旧：

```go
// killAll 立即杀死所有还在运行的容器并等它们退出。
```

新：

```go
// signalAll 给所有还在运行的容器发信号，不等待。进程在发信号前一刻退出了也没关系，忽略 ErrExited。
func (w *podWorker) signalAll(sig syscall.Signal) {
	for _, c := range w.all() {
		if c.proc != nil && c.exit == nil {
			_ = c.proc.Signal(sig)
		}
	}
}

// anyRunning 报告是否还有容器进程没有退出（先 reap，保证判断基于最新的事实）。
func (w *podWorker) anyRunning() bool {
	w.reap()
	for _, c := range w.all() {
		if c.proc != nil && c.exit == nil {
			return true
		}
	}
	return false
}

// killAll 立即杀死所有还在运行的容器并等它们退出。
```

旧：

```go
// terminate 处理"Pod 被标记为删除"：停掉进程，然后做最终删除让对象真正消失。
// 这一课先用最简单的做法——直接 SIGKILL。下一课换成 SIGTERM → 宽限期 → SIGKILL。
func (w *podWorker) terminate(ctx context.Context) bool {
	w.cleanup()
	err :=
```

新：

```go
// terminate 处理"Pod 被标记为删除"：SIGTERM → 等到期限 → SIGKILL，然后做最终删除让对象真正消失。
//
// 期限就是 deletionTimestamp——apiserver 在删除时把它设为"删除时刻 + 宽限期"。我们每次 sync 都从
// 最新的 Pod 对象里重新读它，而不是在第一次看到事件时自己开表计时。这样：kubelet 晚了一步才看到
// 删除事件（网络分区、kubelet 重启），已经过去的时间不会被重复计入；总时长始终有上界。
// 它依赖 kubelet 与 apiserver 的时钟大致同步——这里两者在同一台机器上。
func (w *podWorker) terminate(ctx context.Context, pod *api.Object) bool {
	now := w.k.clock.Now()
	deadline := *pod.Metadata.DeletionTimestamp
	if !w.terminating {
		w.terminating, w.dirty = true, true // 从此刻起 Ready=false，也不会再有重启
		if now.Before(deadline) {
			w.signalAll(syscall.SIGTERM)
		}
	}
	if w.anyRunning() {
		if now.Before(deadline) {
			if !w.armedFor.Equal(deadline) { // 同一个期限只安排一次唤醒
				w.armedFor = deadline
				w.wakeAt(deadline.Sub(now))
			}
			w.report(ctx) // 让外界在宽限期内看到：正在终止，不再就绪
			return false
		}
		w.killAll() // 宽限期用完了
	}
	w.cleanup()
	err :=
```

旧：

```go
	v.ready = v.phase == core.PhaseRunning && allRunning
```

新：

```go
	v.ready = v.phase == core.PhaseRunning && allRunning && !w.terminating
```

旧：

```go
	if c.exit == nil || w.failed != "" {
```

新：

```go
	if c.exit == nil || w.terminating || w.failed != "" {
```

旧：

```go
		st.Ready = main

```

新：

```go
		st.Ready = main && !w.terminating

```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/kubelet/ && echo vet-ok
```

你应该看到（节选，时间/数字会略有出入）：

```
vet-ok
```

## 第 5 步：测试终止的每一条承诺

| 测试 | 证明什么 |
| --- | --- |
| `TestDeleteSendsSIGTERMAndWaitsForGracefulExit` | 容器收到的是 SIGTERM（`trap` 写下标记文件）；它花 0.6 秒收尾的这段时间里，对象还在、Phase 是 Running、`Ready` 为 false；进程自己退出后对象就被删除，没有等满 5 秒的宽限期；`RestartPolicy=Always` 的容器在终止期间**没有**被重启 |
| `TestStubbornProcessIsKilledAtTheDeadline` | 进程 `trap '' TERM` 忽略 SIGTERM；宽限期 1 秒：不早于 0.9 秒被杀（不是一上来就 SIGKILL），也不晚于 4 秒（到期必杀） |
| `TestGracePeriodIsMeasuredFromDeletionTimestamp` | 网络分区期间删除、2 秒后恢复：宽限期 3 秒应在删除后约 3 秒结束，而不是 5 秒 |
| `TestDeletingAPodInBackoffDoesNotWaitForTheGracePeriod` | 没有进程在运行的 Pod 被删除立刻消失 |

这些是真时钟测试，所以断言用的是**区间**而不是精确值：下界防止"提前杀"，上界防止"忘了杀"。区间的宽度取决于 CI 抖动，而不是代码逻辑——所以上界比理论值宽松 1 秒左右。

**新建 `kube/kubelet/terminate_test.go`**

```go
package kubelet

import (
	"context"
	"os"
	"path/filepath"
	"testing"
	"time"

	"example.com/miniosb/kube/apiserver"
	"example.com/miniosb/kube/core"
)

func TestDeleteSendsSIGTERMAndWaitsForGracefulExit(t *testing.T) {
	f := newFixture(t, "n1", nil)
	dir := t.TempDir()
	marker, started := filepath.Join(dir, "term"), filepath.Join(dir, "started")
	grace := int64(5)
	f.create("graceful", core.PodSpec{NodeName: "n1", TerminationGracePeriodSeconds: &grace,
		Containers: []core.Container{{Name: "app", Command: sh(
			`trap 'echo got > ` + marker + `; sleep 0.6; exit 0' TERM; touch ` + started + `; while :; do sleep 0.05; done`)}}})
	f.waitReady("graceful")
	eventually(t, "trap 已安装", func() bool { _, err := os.Stat(started); return err == nil })
	pids := f.rt.pidsOf("default/graceful/app")

	t0 := time.Now()
	if err := f.e.Client.Resource("pods").Delete(context.Background(), "default", "graceful"); err != nil {
		t.Fatal(err)
	}
	eventually(t, "进程收到了 SIGTERM", func() bool { _, err := os.Stat(marker); return err == nil })
	// 优雅退出的 0.6 秒里：对象还在、Phase 仍是 Running，但已经不再就绪。
	f.waitPod("graceful", "终止中且不再就绪", func(p *core.Pod) bool {
		return p.Meta.DeletionTimestamp != nil && p.Status.Phase == core.PhaseRunning &&
			!p.Status.Ready() && !p.Status.ContainerStatuses["app"].Ready
	})
	eventually(t, "进程自己退出之后对象被删除", func() bool { return f.pod("graceful") == nil })
	if d := time.Since(t0); d > 3*time.Second {
		t.Fatalf("进程 0.6s 就退出了，不该等满 5s 的宽限期: %v", d)
	}
	if n := f.rt.count("default/graceful/app"); n != 1 {
		t.Fatalf("终止期间不能重启容器（RestartPolicy=Always）: 启动了 %d 次", n)
	}
	eventually(t, "进程已死", func() bool { return alivePIDs(pids) == 0 })
}

func TestStubbornProcessIsKilledAtTheDeadline(t *testing.T) {
	f := newFixture(t, "n1", nil)
	started := filepath.Join(t.TempDir(), "started")
	grace := int64(1)
	f.create("stubborn", core.PodSpec{NodeName: "n1", TerminationGracePeriodSeconds: &grace,
		Containers: []core.Container{{Name: "app", Command: sh(
			`trap '' TERM; touch ` + started + `; while :; do sleep 0.05; done`)}}})
	f.waitReady("stubborn")
	eventually(t, "trap 已安装", func() bool { _, err := os.Stat(started); return err == nil })
	pids := f.rt.pidsOf("default/stubborn/app")

	t0 := time.Now()
	if err := f.e.Client.Resource("pods").Delete(context.Background(), "default", "stubborn"); err != nil {
		t.Fatal(err)
	}
	eventually(t, "宽限期过后对象被删除", func() bool { return f.pod("stubborn") == nil })
	d := time.Since(t0)
	if d < 900*time.Millisecond {
		t.Fatalf("宽限期是 1s，进程忽略了 SIGTERM，不该这么早就被杀: %v", d)
	}
	if d > 4*time.Second {
		t.Fatalf("宽限期过后应该立即 SIGKILL: %v", d)
	}
	eventually(t, "进程已死", func() bool { return alivePIDs(pids) == 0 })
}

func TestGracePeriodIsMeasuredFromDeletionTimestamp(t *testing.T) {
	f := newFixture(t, "n1", nil)
	started := filepath.Join(t.TempDir(), "started")
	f.create("late", core.PodSpec{NodeName: "n1",
		Containers: []core.Container{{Name: "app", Command: sh(
			`trap '' TERM; touch ` + started + `; while :; do sleep 0.05; done`)}}})
	f.waitReady("late")
	eventually(t, "trap 已安装", func() bool { _, err := os.Stat(started); return err == nil })

	// kubelet 与 apiserver 断开；这时 Pod 被删除，宽限期 3 秒。
	f.e.Chaos.Partition()
	grace := int64(3)
	t0 := time.Now()
	if _, err := f.e.Store.DeleteWith("pods", "default", "late", apiserver.DeleteOptions{GracePeriodSeconds: &grace}); err != nil {
		t.Fatal(err)
	}
	time.Sleep(2 * time.Second)
	f.e.Chaos.Heal() // 2 秒后 kubelet 才看到删除事件：只剩 1 秒
	eventually(t, "对象被删除", func() bool { return f.pod("late") == nil })
	d := time.Since(t0)
	if d < 2900*time.Millisecond {
		t.Fatalf("还没到期限就被杀了: %v", d)
	}
	// 如果宽限期从"看到事件"才开始计，这里会是 2s+3s=5s 以上。
	if d > 4200*time.Millisecond {
		t.Fatalf("宽限期应该从 deletionTimestamp 算起，而不是从看到事件算起: %v", d)
	}
}

func TestDeletingAPodInBackoffDoesNotWaitForTheGracePeriod(t *testing.T) {
	f, _ := fakeClockFixture(t, BackoffPolicy{Base: time.Hour})
	f.create("sleepy", core.PodSpec{NodeName: "n1",
		Containers: []core.Container{{Name: "app", Command: sh("exit 1")}}})
	waitCrashLoop(f, "sleepy", "app", 0)
	// 没有任何进程在运行，默认宽限期 30 秒不该被傻等。
	if err := f.e.Client.Resource("pods").Delete(context.Background(), "default", "sleepy"); err != nil {
		t.Fatal(err)
	}
	eventually(t, "没有进程要停，对象立刻被删除", func() bool { return f.pod("sleepy") == nil })
}
```

运行：

```bash
go vet ./kube/kubelet/ && go test -race -count=1 -v -run 'TestDelete|Stubborn|MeasuredFrom|InBackoff' ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestDeleteSendsSIGTERMAndWaitsForGracefulExit
--- PASS: TestDeleteSendsSIGTERMAndWaitsForGracefulExit (0.63s)
=== RUN   TestStubbornProcessIsKilledAtTheDeadline
--- PASS: TestStubbornProcessIsKilledAtTheDeadline (1.02s)
=== RUN   TestGracePeriodIsMeasuredFromDeletionTimestamp
--- PASS: TestGracePeriodIsMeasuredFromDeletionTimestamp (3.02s)
=== RUN   TestDeletingAPodInBackoffDoesNotWaitForTheGracePeriod
--- PASS: TestDeletingAPodInBackoffDoesNotWaitForTheGracePeriod (0.02s)
PASS
ok  	example.com/miniosb/kube/kubelet	5.712s
```

运行：

```bash
go test -race -count=1 ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/kube/kubelet	9.786s
```

运行：

```bash
go test -race -count=3 ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/kube/kubelet	27.305s
```

## 第 6 步：变异验证

这一课新增的每条保护各植入一个 bug：

- 退避：每次只等 `Base` / 没有上限 / 稳定运行后不清零 / 重启后不记 `lastState`；
- 终止：不发 SIGTERM 直接 SIGKILL / 宽限期到了不 SIGKILL / 宽限期从"看到事件"起算 / 终止期间仍然就绪 / 进入终止时不上报 / 没有进程也傻等宽限期。

一个值得留意的现象：「退避没有上限」这个变异首先被 `TestBackoffNext` 这个**纯函数表格**抓住，而不是端到端的 `TestCrashLoopBacksOffExponentially`。这正是把策略抽成纯函数的回报——失败的信息直接指向出错的规则，而不是"重启次数不对"。

**新建 `demo/mutate-kubelet2.sh`**

```bash
#!/usr/bin/env bash
# 变异测试（O.16）：逐个拆掉重启退避与优雅终止的保护机制，确认对应的测试会变红。
set -u
src=$(cd "$(dirname "$0")/.." && pwd)
rc=0

try() { # try <描述> <文件> <sed 表达式> <要运行的测试正则>
  local desc=$1 file=$2 expr=$3 pat=$4 tmp
  tmp=$(mktemp -d)
  mkdir -p "$tmp/m" && cp -r "$src/go.mod" "$src/kube" "$src/internal" "$tmp/m/"
  sed -i "$expr" "$tmp/m/kube/kubelet/$file"
  if diff -q "$src/kube/kubelet/$file" "$tmp/m/kube/kubelet/$file" >/dev/null; then
    echo "✗ 变异没有生效（sed 没匹配到）: $desc"; rc=1; rm -rf "$tmp"; return
  fi
  if (cd "$tmp/m" && go test -count=1 -run "$pat" ./kube/kubelet/ >"$tmp/out" 2>&1); then
    echo "✗ 变异存活（测试没有发现）: $desc"; rc=1
  else
    echo "✓ 变异被抓住: $desc"
    grep -m1 -E -- "--- FAIL|panic|build failed" "$tmp/out" | sed 's/^/    /'
  fi
  rm -rf "$tmp"
}

try "没有退避：每次都只等 Base" worker.go 's|c.delay = w.k.opt.Backoff.Next(c.delay, c.finished.Sub(c.started))|c.delay = w.k.opt.Backoff.Base|' 'TestCrashLoopBacksOffExponentially'
try "退避没有上限" backoff.go 's|next > p.Max {|next > 1<<62 {|' 'TestBackoffNext|TestCrashLoopBacksOffExponentially'
try "稳定运行之后也不清零" backoff.go 's/ || ranFor >= p.ResetAfter//' 'TestBackoffNext|TestBackoffResetsAfterAStableRun'
try "重启后不记录 lastState" worker.go 's|c.last = &last|_ = last|' 'TestBackoffResetsAfterAStableRun'
try "删除时不发 SIGTERM，直接 SIGKILL" worker.go 's|w.signalAll(syscall.SIGTERM)|w.signalAll(syscall.SIGKILL)|' 'TestDeleteSendsSIGTERMAndWaitsForGracefulExit'
try "宽限期到了也不 SIGKILL" worker.go 's|^\t\tw.killAll() // 宽限期用完了|\t\tw.wakeAt(time.Second)\n\t\treturn false|' 'TestStubbornProcessIsKilledAtTheDeadline'
try "宽限期从看到事件起算" worker.go 's|deadline := \*pod.Metadata.DeletionTimestamp|deadline := now.Add(time.Duration(*pod.Metadata.DeletionGracePeriodSeconds) * time.Second)|' 'TestGracePeriodIsMeasuredFromDeletionTimestamp'
try "终止期间仍然报告就绪" worker.go 's/ \&\& allRunning \&\& !w.terminating/ \&\& allRunning/' 'TestDeleteSendsSIGTERMAndWaitsForGracefulExit'
try "进入终止时不标记 dirty（状态不上报）" worker.go 's|w.terminating, w.dirty = true, true|w.terminating = true|' 'TestDeleteSendsSIGTERMAndWaitsForGracefulExit'
try "没有进程在运行也傻等宽限期" worker.go 's|^\tif w.anyRunning() {|\tif true {|' 'TestDeletingAPodInBackoffDoesNotWaitForTheGracePeriod'
exit $rc
```

运行：

```bash
bash demo/mutate-kubelet2.sh
```

你应该看到（节选，时间/数字会略有出入）：

```
✓ 变异被抓住: 没有退避：每次都只等 Base
    --- FAIL: TestCrashLoopBacksOffExponentially (0.17s)
✓ 变异被抓住: 退避没有上限
    --- FAIL: TestCrashLoopBacksOffExponentially (5.81s)
✓ 变异被抓住: 稳定运行之后也不清零
    --- FAIL: TestBackoffResetsAfterAStableRun (5.20s)
✓ 变异被抓住: 重启后不记录 lastState
    --- FAIL: TestBackoffResetsAfterAStableRun (0.02s)
✓ 变异被抓住: 删除时不发 SIGTERM，直接 SIGKILL
    --- FAIL: TestDeleteSendsSIGTERMAndWaitsForGracefulExit (5.01s)
✓ 变异被抓住: 宽限期到了也不 SIGKILL
    --- FAIL: TestStubbornProcessIsKilledAtTheDeadline (5.01s)
✓ 变异被抓住: 宽限期从看到事件起算
    --- FAIL: TestGracePeriodIsMeasuredFromDeletionTimestamp (7.01s)
✓ 变异被抓住: 终止期间仍然报告就绪
    --- FAIL: TestDeleteSendsSIGTERMAndWaitsForGracefulExit (5.03s)
✓ 变异被抓住: 进入终止时不标记 dirty（状态不上报）
    --- FAIL: TestDeleteSendsSIGTERMAndWaitsForGracefulExit (5.02s)
✓ 变异被抓住: 没有进程在运行也傻等宽限期
    --- FAIL: TestDeletingAPodInBackoffDoesNotWaitForTheGracePeriod (5.01s)
```

## 这一课留下的缺口

1. **"Ready"仍然只是"进程在运行"。** `execd` 启动需要几百毫秒，进程在运行不等于服务可用；存活检查失败的容器应该被重启。→ O.17 探针
2. **没有节点注册和心跳。** 调度器不知道这个节点存在；节点挂了也没人发现、没人驱逐 Pod。→ O.18
3. **kubelet 重启会丢掉对进程的掌控。** 现在重启后的 kubelet 把所有 Pod 当作新的，重新启动一遍：旧进程变成孤儿、同一个 Pod 跑了两份、端口被占用。需要把进程的 pid 和启动时间持久化，重启后**接管**或**清理**。→ O.19
4. **kill -9 杀掉主进程之后，同组的后台进程已经被清理，但容器日志里不会有任何痕迹。** 真实运行时会记录 OOM、信号等原因（`reason: OOMKilled`）。我们只能从退出码 137 猜；沙箱场景里 OOM 很常见，后面做资源限制时再回来补。

下一课：就绪/存活探针；再往后是节点注册与心跳（O.18）和最难的——kubelet 重启后的接管（O.19）。

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 固定延迟重启 | 一启动就崩的容器每 100ms 被拉起一次，烧 CPU 并写满日志；指数退避并封顶 |
| 稳定运行很久后仍沿用旧退避 | 偶发失败也要等很久；运行超过阈值后清零 |
| 退避翻倍溢出变成负数 | 负的等待等于立刻重启；溢出必须停在 Max |
| 宽限期从“看到删除事件”算起 | kubelet 因网络分区晚看到事件，会让进程多活很久；从 `deletionTimestamp` 算起 |
| 没有进程在跑也傻等宽限期 | 处于退避中的 Pod 被删除不该等；没有运行中的进程直接结束 |

## 思考题

1. （原理）为什么退避要写成纯函数 `Next(prev, ranFor)`？
2. （变形）假时钟下进程怎么处理？
3. （场景）容器忽略 SIGTERM，Pod 删除会卡多久？

## 艾宾浩斯复习区

**次日**：不看代码，写出默认退避序列（10s 起步翻倍封顶 5 分钟，重置 10 分钟）及清零条件。
**第 4 天**：手写 `Next(prev, ranFor, base, max, resetAfter)` 并写出至少 8 行的表格测试。

- 答案要点（先自己做，再看答案）
    1. 纯函数规则一目了然，能用一张表格测试覆盖所有边界（首次、翻倍、封顶、清零、溢出），不需要启动任何进程。
    2. 进程是真的（毫秒级退出），时间是假的：测试用 `Advance` 推进时钟，观察 kubelet 在对应时刻的行为。这样既快又不失真。
    3. 最长是宽限期（从 `deletionTimestamp` 算起），到点 SIGKILL。测试断言“不早于 0.9s、不晚于 4s”来同时钉住两侧。

> ⚠️
>
> **需核对**：默认值（10s/5m/10m）参照 Kubernetes 的常见设置，本课实现可配置。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.15 kubelet（上）：进程运行时、Pod worker 与状态上报](O.15-kubelet%EF%BC%88%E4%B8%8A%EF%BC%89%EF%BC%9A%E8%BF%9B%E7%A8%8B%E8%BF%90%E8%A1%8C%E6%97%B6%E3%80%81Pod-worker-%E4%B8%8E%E7%8A%B6%E6%80%81%E4%B8%8A%E6%8A%A5.md)　｜　下一篇：[O.17 kubelet（下）：就绪探针与存活探针](O.17-kubelet%EF%BC%88%E4%B8%8B%EF%BC%89%EF%BC%9A%E5%B0%B1%E7%BB%AA%E6%8E%A2%E9%92%88%E4%B8%8E%E5%AD%98%E6%B4%BB%E6%8E%A2%E9%92%88.md)
