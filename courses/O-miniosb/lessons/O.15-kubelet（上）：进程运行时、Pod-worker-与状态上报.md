# O.15 kubelet（上）：进程运行时、Pod worker 与状态上报

> 必修 ｜ 建议 180 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 180 分钟｜前置：O.14｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

**kubelet（上）**：每个节点上把 Pod 变成真实进程、再把观察结果写回 `status` 的守护进程。本课做前一半：**进程运行时**（进程组、日志、环境隔离）、`$(VAR)` 展开、端口分配、**状态写回（多写者安全）**、**Pod worker**（init 容器按序跑完、共享卷、启动、退出、按重启策略重启）、删除时的清理。对应 OpenSandbox：init 容器把 execd 拷进共享卷，主容器入口先拉起 execd 再跑用户负载。

## 为什么要有这一课（和你的工作的联系）

kubelet 是唯一同时活在 API 世界和操作系统世界的组件，所以最容易写出“状态说谎”和“进程泄漏”。理解它，你排查任何“Pod 显示 Running 但实际没起来/进程没清理”的问题都有了方向。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `15-o15`。
到目前为止，控制平面已经完整：apiserver 存对象，调度器决定"Pod 去哪个节点"，控制器让对象数量对得上。但**没有任何东西真的在运行**——`spec.nodeName` 填上之后，对象就停在那里了。

这一课开始写 **kubelet**：每个节点上的那个守护进程，它盯着"调度到我这个节点的 Pod"，把它们变成真实的进程，再把观察到的结果（哪些在跑、退出码是多少、是否就绪）写回 Pod 的 `status`。它是整个系统里唯一同时**活在 API 的世界和操作系统的世界**的组件，所以也是最容易写出"状态说谎"和"进程泄漏"的地方。

先看 OpenSandbox 为什么需要这些能力。服务端创建沙箱时（`server/opensandbox_server/services/k8s/batchsandbox_provider.py` 里的 `_build_execd_init_container`）生成的 Pod 大致是这样：

- 一个 **init 容器**，把 `execd` 的二进制拷贝到一个**共享的 emptyDir 卷**里；
- 用户的**主容器**，入口被包了一层 bootstrap，启动时先去共享卷里拉起 `execd`，再运行用户的工作负载；
- 可选的 **egress 边车**；
- 就绪探针指向 `execd`，探针通过之前沙箱对外不可用。

于是 kubelet 要做的事一下子清楚了：**init 容器按顺序跑完、卷在容器之间共享、端口不能冲突、进程退出要按重启策略处理、状态要如实上报**。这一课做前一半，后两课补齐：

| 课 | 内容 |
| --- | --- |
| **O.15（本课）** | 进程运行时（进程组、日志、环境隔离）→ `$(VAR)` 展开 → 端口分配 → 状态写回（多写者安全）→ Pod worker（init 容器、启动、退出、重启）→ 删除时的清理 |
| O.16 | 重启退避（CrashLoopBackOff）、优雅终止（SIGTERM → 宽限期 → SIGKILL）、容器退出的各种边角 |
| O.17 | 就绪/存活探针 |
| O.18 | 节点注册、租约心跳、节点失联后的驱逐 |
| O.19 | **kubelet 自己重启后接管已有进程** |

**本课的约定**：我们没有网络命名空间和容器镜像，"容器"就是宿主机上的一个进程，所有 Pod 共享宿主机网络。这是对真实 Kubernetes 的刻意简化，下面每遇到一处简化都会点明。

## 先把设计的三个要点记牢

1. **kubelet 是一个控制器，但它的"世界"在 API 之外。** 期望状态是 Pod 的 spec，实际状态是节点上的进程。和上一部分的控制器一样，它也是**水平触发**的：不管收到的是什么事件，都重新对比"期望 vs 实际"再行动。所以每次 `sync` 必须**幂等**。
2. **每个 Pod 一个 worker goroutine。** 停一个进程可能要等 30 秒宽限期，不能卡住别的 Pod；同一个 Pod 的"启动 / 重启 / 终止 / 上报"又必须串行。一个 Pod 一个 goroutine，两个要求同时满足。
3. **status 有多个写者，不能整体覆盖。** 调度器写 `PodScheduled`，kubelet 写其余的一切。写回时必须"读最新 → 只改我负责的字段 → 带 resourceVersion 写回"。

## 第 1 步：进程运行时

先定义 kubelet 和"容器运行时"之间的接口。真实的 kubelet 通过 CRI 和 containerd 说话；我们用一个很小的 `Runtime` 接口，真实实现 `ExecRuntime` 用 `os/exec` 直接启动宿主机进程。把它抽成接口有一个实用的理由：测试里可以包一层来**计数每一次启动**，上面"幂等"的承诺才能被验证。

`ExecRuntime` 里的每一个选择都有原因：

- **独占进程组**（`Setpgid`）。信号发给**整个组**（`kill(-pgid)`），而不是只发给主进程。否则 `sh -c "app &"` 这类脚本启动的后台进程在容器"停止"之后依然活着。
- **容器的生命周期 = 主进程的生命周期。** 主进程一退出，组里剩下的进程一并 `SIGKILL`。真实容器靠 PID 命名空间做到这一点（init 进程退出，整个命名空间被销毁）；我们靠进程组近似。为什么在这里直接 `kill(-pid)` 是安全的？进程组 ID 就是主进程的 pid，只要组里还有成员，内核不会把这个号码再分配给别的进程，所以不会误杀无关进程。
- **日志直接写文件，而不是用管道。** 给 `cmd.Stdout` 传 `*os.File`，子进程直接继承这个文件描述符，Go 不需要起复制 goroutine。如果用管道，`cmd.Wait()` 会一直等到**所有**持有管道写端的进程都退出——一个泄漏的后台进程就能让 `Wait` 永远不返回，容器"退不出来"。
- **环境隔离。** 进程只能看到 Pod 里声明的环境变量（外加 `PATH`），不继承 kubelet 的环境。否则 kubelet 自己的密钥、token 会泄漏进每个沙箱。
- **被信号杀死的退出码 = 128+信号编号**（143 = SIGTERM，137 = SIGKILL），和 shell、Kubernetes 一致。

**新建 `kube/kubelet/runtime.go`**

```go
// Package kubelet 在一个节点上把 Pod 变成真正的进程，并把观察到的状态写回 API。
package kubelet

import (
	"errors"
	"os"
	"os/exec"
	"sort"
	"syscall"
)

// ErrExited 表示进程已经退出，不能再给它发信号。
var ErrExited = errors.New("kubelet: process already exited")

// ProcSpec 描述要启动的一个容器进程。
type ProcSpec struct {
	Name    string // 只用于日志和测试，形如 "ns/pod/container"
	Argv    []string
	Env     map[string]string // 进程只能看到这些变量（外加 PATH），不继承 kubelet 自己的环境
	Dir     string
	LogPath string // stdout 和 stderr 都追加写到这个文件
}

// ExitStatus 是进程的退出结果。被信号杀死时 Code = 128+信号编号（shell 和 Kubernetes 的共同约定）。
type ExitStatus struct {
	Code   int
	Signal string
}

// Proc 是一个运行中（或已经结束）的容器进程。
type Proc interface {
	PID() int
	// Done 在进程退出、并且同组的残留进程也清理完之后关闭。
	Done() <-chan struct{}
	// Exit 只能在 Done 关闭之后调用。
	Exit() ExitStatus
	// Signal 把信号发给整个进程组；进程已经结束则返回 ErrExited。
	Signal(sig syscall.Signal) error
}

// Runtime 是"容器运行时"的抽象。kubelet 只依赖这个接口，测试里可以包一层来计数、注入故障。
type Runtime interface {
	Start(spec ProcSpec) (Proc, error)
}

// ExecRuntime 用 os/exec 直接在宿主机上启动进程，每个进程独占一个进程组。
type ExecRuntime struct{}

type execProc struct {
	pid  int
	done chan struct{}
	exit ExitStatus
}

// Start 启动进程。
func (ExecRuntime) Start(spec ProcSpec) (Proc, error) {
	if len(spec.Argv) == 0 {
		return nil, errors.New("kubelet: empty command")
	}
	logf, err := os.OpenFile(spec.LogPath, os.O_CREATE|os.O_WRONLY|os.O_APPEND, 0o644)
	if err != nil {
		return nil, err
	}
	cmd := exec.Command(spec.Argv[0], spec.Argv[1:]...)
	cmd.Dir = spec.Dir
	cmd.Env = environ(spec.Env)
	cmd.Stdout, cmd.Stderr = logf, logf // 直接传文件而不是管道：见课文
	cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true}
	if err := cmd.Start(); err != nil {
		logf.Close()
		return nil, err
	}
	p := &execProc{pid: cmd.Process.Pid, done: make(chan struct{})}
	go p.wait(cmd, logf)
	return p, nil
}

func (p *execProc) wait(cmd *exec.Cmd, logf *os.File) {
	cmd.Wait()
	// 容器的生命周期等于它的主进程：主进程一退出，同一进程组里还活着的进程一并清掉。
	// 进程组 ID 等于主进程的 pid，而只要组里还有成员，内核就不会把这个号码分配给别人，所以这里不会误杀。
	syscall.Kill(-p.pid, syscall.SIGKILL)
	logf.Close()
	if ps := cmd.ProcessState; ps != nil {
		if ws, ok := ps.Sys().(syscall.WaitStatus); ok && ws.Signaled() {
			p.exit = ExitStatus{Code: 128 + int(ws.Signal()), Signal: ws.Signal().String()}
		} else {
			p.exit = ExitStatus{Code: ps.ExitCode()}
		}
	}
	close(p.done) // 先写 exit 再关闭 done：读者看到 done 关闭时一定能看到 exit
}

func (p *execProc) PID() int              { return p.pid }
func (p *execProc) Done() <-chan struct{} { return p.done }
func (p *execProc) Exit() ExitStatus      { return p.exit }

func (p *execProc) Signal(sig syscall.Signal) error {
	select {
	case <-p.done:
		return ErrExited
	default:
	}
	return syscall.Kill(-p.pid, sig)
}

func environ(env map[string]string) []string {
	m := map[string]string{"PATH": os.Getenv("PATH")}
	for k, v := range env {
		m[k] = v
	}
	out := make([]string, 0, len(m))
	for k, v := range m {
		out = append(out, k+"="+v)
	}
	sort.Strings(out)
	return out
}
```

测试用真实进程，每个测试证明一条上面的承诺。其中两个值得细看：

- `TestSignalReachesWholeProcessGroup`：主进程用 `trap : TERM` **接住** SIGTERM 继续运行（很多服务的优雅退出逻辑就是这样），后台 `sleep` 没有接住。只有信号真的发给整个进程组，`sleep` 才会死。如果只发给主进程，主进程忽略信号，`sleep` 就永远活着。
- `TestContainerEndsWhenMainProcessExits`：主进程把后台进程留在身后就退出了——容器没了，后台进程不能漏出去。

`alive` 把僵尸进程（已经死、等着被收尸）算作已死，因为我们只关心它还会不会干活。

**新建 `kube/kubelet/runtime_test.go`**

```go
package kubelet

import (
	"os"
	"path/filepath"
	"strconv"
	"strings"
	"syscall"
	"testing"
	"time"
)

// alive 报告 pid 是否还在运行。僵尸进程（已死、等着被收尸）算死了。
func alive(pid int) bool {
	b, err := os.ReadFile("/proc/" + strconv.Itoa(pid) + "/stat")
	if err != nil {
		return false
	}
	s := string(b)
	i := strings.LastIndex(s, ")")
	return i >= 0 && i+2 < len(s) && s[i+2] != 'Z'
}

func startSh(t *testing.T, script string, env map[string]string) (Proc, string, string) {
	t.Helper()
	dir := t.TempDir()
	log := filepath.Join(dir, "c.log")
	p, err := ExecRuntime{}.Start(ProcSpec{Name: "t", Argv: []string{"/bin/sh", "-c", script}, Env: env, Dir: dir, LogPath: log})
	if err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() { p.Signal(syscall.SIGKILL) })
	return p, log, dir
}

func waitDone(t *testing.T, p Proc) ExitStatus {
	t.Helper()
	select {
	case <-p.Done():
		return p.Exit()
	case <-time.After(5 * time.Second):
		t.Fatal("进程没有在 5 秒内退出")
		return ExitStatus{}
	}
}

func waitFile(t *testing.T, path string) string {
	t.Helper()
	for i := 0; i < 500; i++ {
		if b, err := os.ReadFile(path); err == nil && len(b) > 0 {
			return strings.TrimSpace(string(b))
		}
		time.Sleep(10 * time.Millisecond)
	}
	t.Fatalf("等不到文件 %s", path)
	return ""
}

func waitDead(t *testing.T, pid int) {
	t.Helper()
	for i := 0; i < 500; i++ {
		if !alive(pid) {
			return
		}
		time.Sleep(10 * time.Millisecond)
	}
	t.Fatalf("进程 %d 应该已经被清掉，却还活着", pid)
}

func TestExitCodeAndLog(t *testing.T) {
	p, log, _ := startSh(t, "echo out; echo err >&2; exit 3", nil)
	if st := waitDone(t, p); st.Code != 3 || st.Signal != "" {
		t.Fatalf("exit = %+v", st)
	}
	b, _ := os.ReadFile(log)
	if !strings.Contains(string(b), "out\n") || !strings.Contains(string(b), "err\n") {
		t.Fatalf("日志里应该有 stdout 和 stderr，实际: %q", b)
	}
	if err := p.Signal(syscall.SIGTERM); err != ErrExited {
		t.Fatalf("进程结束后发信号应返回 ErrExited，实际 %v", err)
	}
}

func TestKilledBySignalReports128PlusN(t *testing.T) {
	p, _, _ := startSh(t, "exec sleep 300", nil)
	if err := p.Signal(syscall.SIGTERM); err != nil {
		t.Fatal(err)
	}
	st := waitDone(t, p)
	if st.Code != 143 || st.Signal != "terminated" {
		t.Fatalf("exit = %+v，期望 143/terminated", st)
	}
}

func TestSignalReachesWholeProcessGroup(t *testing.T) {
	// 主进程"接住"了 SIGTERM 继续运行（就像很多服务的优雅退出逻辑），所以不会因为信号而退出。
	// 只有信号真正发给整个进程组，后台的 sleep 才会死。
	p, _, dir := startSh(t, "trap : TERM; sleep 300 & echo $! > child.pid; while :; do sleep 0.1; done", nil)
	child, _ := strconv.Atoi(waitFile(t, filepath.Join(dir, "child.pid")))
	if !alive(child) {
		t.Fatal("子进程应该在运行")
	}
	if err := p.Signal(syscall.SIGTERM); err != nil {
		t.Fatal(err)
	}
	waitDead(t, child)
}

func TestContainerEndsWhenMainProcessExits(t *testing.T) {
	// 主进程把一个后台进程留在身后就退出了。容器没了，后台进程不能漏出去。
	p, _, dir := startSh(t, "sleep 300 & echo $! > child.pid; exit 0", nil)
	child, _ := strconv.Atoi(waitFile(t, filepath.Join(dir, "child.pid")))
	waitDone(t, p)
	waitDead(t, child)
}

func TestEnvironmentIsIsolated(t *testing.T) {
	t.Setenv("KUBELET_HOST_SECRET", "leak")
	p, log, _ := startSh(t, "env", map[string]string{"FOO": "bar"})
	waitDone(t, p)
	b, _ := os.ReadFile(log)
	out := string(b)
	if !strings.Contains(out, "FOO=bar") || !strings.Contains(out, "PATH=") {
		t.Fatalf("缺少应有的变量: %q", out)
	}
	if strings.Contains(out, "KUBELET_HOST_SECRET") {
		t.Fatalf("kubelet 自己的环境变量泄漏进了容器: %q", out)
	}
}

func TestStartErrors(t *testing.T) {
	dir := t.TempDir()
	if _, err := (ExecRuntime{}).Start(ProcSpec{Argv: []string{"/no/such/binary"}, LogPath: filepath.Join(dir, "x.log")}); err == nil {
		t.Fatal("可执行文件不存在应该报错")
	}
	if _, err := (ExecRuntime{}).Start(ProcSpec{LogPath: filepath.Join(dir, "x.log")}); err == nil {
		t.Fatal("空命令应该报错")
	}
}
```

运行：

```bash
go vet ./kube/kubelet/ && go test -race -count=1 -v ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestExitCodeAndLog
--- PASS: TestExitCodeAndLog (0.00s)
=== RUN   TestKilledBySignalReports128PlusN
--- PASS: TestKilledBySignalReports128PlusN (0.00s)
=== RUN   TestSignalReachesWholeProcessGroup
--- PASS: TestSignalReachesWholeProcessGroup (0.03s)
=== RUN   TestContainerEndsWhenMainProcessExits
--- PASS: TestContainerEndsWhenMainProcessExits (0.01s)
=== RUN   TestEnvironmentIsIsolated
--- PASS: TestEnvironmentIsIsolated (0.01s)
=== RUN   TestStartErrors
--- PASS: TestStartErrors (0.00s)
PASS
ok  	example.com/miniosb/kube/kubelet	1.070s
```

## 第 2 步：`$(VAR)` 展开

端口和卷的路径是**节点上动态分配**的，Pod 的 spec 事先不可能知道。所以 Kubernetes 提供了 `$(VAR)` 展开：容器的命令、参数、环境变量里写 `$(NAME)`，kubelet 在启动容器之前替换成真实值。我们照搬它的三条规则：

1. 变量有定义就替换；**没有定义就原样保留**（不是展开成空串——展开成空串会让拼写错误悄悄变成"空参数"，很难排查）；
2. `$$(NAME)` 是转义，得到字面的 `$(NAME)`；
3. 替换进去的值**不会被再次展开**（避免递归和注入）。

注意这和 shell 的 `$NAME`、`${NAME}` 是两回事——后者留给容器里的 shell 自己处理，kubelet 不碰。

**新建 `kube/kubelet/vars.go`**

```go
package kubelet

import (
	"strings"
)

// Expand 展开 s 里的 $(NAME) 引用。规则和 Kubernetes 的命令展开一致：
//   - $(NAME) 在 vars 里有定义就替换，没有定义就原样保留（不报错，也不展开成空串）；
//   - $$(NAME) 是转义，结果是字面的 $(NAME)；
//   - 替换进去的值不会被再次展开。
//
// 注意：这和 shell 的 $NAME / ${NAME} 无关，shell 语法由容器里的 shell 自己处理。
func Expand(s string, vars map[string]string) string {
	var b strings.Builder
	for i := 0; i < len(s); {
		if s[i] != '$' {
			b.WriteByte(s[i])
			i++
			continue
		}
		if strings.HasPrefix(s[i:], "$$(") {
			b.WriteString("$(")
			i += 3
			continue
		}
		if strings.HasPrefix(s[i:], "$(") {
			if end := strings.IndexByte(s[i:], ')'); end > 0 {
				if v, ok := vars[s[i+2:i+end]]; ok {
					b.WriteString(v)
					i += end + 1
					continue
				}
			}
		}
		b.WriteByte('$')
		i++
	}
	return b.String()
}

// envKey 把端口名、卷名变成环境变量名：http-api -> PORT_HTTP_API。
func envKey(prefix, name string) string {
	return prefix + strings.ToUpper(strings.NewReplacer("-", "_", ".", "_").Replace(name))
}
```

**新建 `kube/kubelet/vars_test.go`**

```go
package kubelet

import "testing"

func TestExpand(t *testing.T) {
	vars := map[string]string{"X": "1", "Y": "2", "Z": "$(X)"}
	cases := []struct{ name, in, want string }{
		{"没有引用", "hello", "hello"},
		{"普通替换", "a-$(X)-b", "a-1-b"},
		{"相邻两个", "$(X)$(Y)", "12"},
		{"未定义的原样保留", "$(NOPE)", "$(NOPE)"},
		{"转义", "$$(X)", "$(X)"},
		{"转义后面还能正常展开", "$$(X) $(Y)", "$(X) 2"},
		{"没有右括号", "$(X", "$(X"},
		{"空名字", "$()", "$()"},
		{"孤立的美元符号", "cost $5 $", "cost $5 $"},
		{"shell 语法不归我们管", "${X} $X", "${X} $X"},
		{"值里的引用不会被再次展开", "$(Z)", "$(X)"},
		{"中文", "端口=$(X)", "端口=1"},
	}
	for _, c := range cases {
		if got := Expand(c.in, vars); got != c.want {
			t.Errorf("%s: Expand(%q) = %q，期望 %q", c.name, c.in, got, c.want)
		}
	}
}

func TestEnvKey(t *testing.T) {
	if got := envKey("PORT_", "http-api.v2"); got != "PORT_HTTP_API_V2" {
		t.Fatalf("got %q", got)
	}
}
```

运行：

```bash
go vet ./kube/kubelet/ && go test -race -count=1 -v -run 'TestExpand|TestEnvKey' ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestExpand
--- PASS: TestExpand (0.00s)
=== RUN   TestEnvKey
--- PASS: TestEnvKey (0.00s)
PASS
ok  	example.com/miniosb/kube/kubelet	1.018s
```

## 第 3 步：端口分配

所有 Pod 共享宿主机网络，所以 Pod 里声明的每个命名端口（`http`、`grpc`……）都要换成一个宿主机上**独一无二**的端口号。kubelet 把它们通过环境变量 `PORT_<NAME>`（以及 `$(PORT_<NAME>)` 展开）告诉进程，并写进 `status.ports`，这样别的组件（后面的 ingress）才知道去连哪个端口。

分配器的关键细节只有一个：**先登记，再返回**。

想象只做"试着监听一下，能监听就用"：分配器返回端口 30001 时探测的监听器已经关了，进程却要几十毫秒后才会真正启动并绑定这个端口。这段空窗里，下一个 Pod 的分配器探测同一个端口——它也"能监听"——于是两个 Pod 拿到了同一个号码，后启动的那个直接启动失败。解决办法是分配器在内存里**记账**：一个端口一旦分配出去，在被 `Release` 之前不会再给别人，不管它当前有没有真的被占用。探测（`canBind`）只用来跳过**别的进程**占着的端口。

其余细节：轮转着往后找（刚释放的端口不会立即复用，避免和还没关闭的连接撞上）；一次分配**要么全成功要么一个不占**（失败时回滚已经登记的）。

**新建 `kube/kubelet/ports.go`**

```go
package kubelet

import (
	"fmt"
	"net"
	"sort"
	"sync"
)

// PortAllocator 给 Pod 的命名端口分配宿主机端口。
//
// 我们没有网络命名空间：所有 Pod 共享宿主机的网络，两个 Pod 不能同时监听 8080。
// 所以每个声明了端口的容器端口都会拿到一个宿主机上独一无二的端口号，并通过 $(PORT_<NAME>) 告诉进程。
type PortAllocator struct {
	mu      sync.Mutex
	lo, hi  int // 可分配范围 [lo, hi)
	next    int // 下一次从这里开始找，轮转着用，避免刚释放的端口立刻被复用
	byPort  map[int]string
	byOwner map[string][]int
	canBind func(port int) bool // 该端口当前没有被别的进程占用
}

// NewPortAllocator 创建分配器。
func NewPortAllocator(lo, hi int) *PortAllocator {
	return &PortAllocator{lo: lo, hi: hi, next: lo, byPort: map[int]string{}, byOwner: map[string][]int{}, canBind: bindable}
}

// bindable 试着监听一下，能监听说明没人占用。
func bindable(port int) bool {
	l, err := net.Listen("tcp", fmt.Sprintf("127.0.0.1:%d", port))
	if err != nil {
		return false
	}
	l.Close()
	return true
}

// Allocate 为 owner 的每个名字分配一个端口，要么全部成功，要么一个都不占。
func (a *PortAllocator) Allocate(owner string, names []string) (map[string]int, error) {
	a.mu.Lock()
	defer a.mu.Unlock()
	if _, dup := a.byOwner[owner]; dup {
		return nil, fmt.Errorf("kubelet: ports for %q already allocated", owner)
	}
	got := map[string]int{}
	var taken []int
	cursor := a.next
	scanned := 0
	for _, name := range names {
		for {
			if scanned >= a.hi-a.lo {
				for _, p := range taken {
					delete(a.byPort, p)
				}
				return nil, fmt.Errorf("kubelet: no free host port in [%d,%d) for %q", a.lo, a.hi, owner)
			}
			p := cursor
			cursor++
			if cursor >= a.hi {
				cursor = a.lo
			}
			scanned++
			if _, used := a.byPort[p]; used || !a.canBind(p) {
				continue
			}
			a.byPort[p] = owner // 先登记再返回：进程还没启动的这段时间里，别人不能拿到同一个号码
			taken = append(taken, p)
			got[name] = p
			break
		}
	}
	a.next = cursor
	a.byOwner[owner] = taken
	return got, nil
}

// Release 归还 owner 占用的所有端口。
func (a *PortAllocator) Release(owner string) {
	a.mu.Lock()
	defer a.mu.Unlock()
	for _, p := range a.byOwner[owner] {
		delete(a.byPort, p)
	}
	delete(a.byOwner, owner)
}

// InUse 返回已分配的端口数。
func (a *PortAllocator) InUse() int {
	a.mu.Lock()
	defer a.mu.Unlock()
	return len(a.byPort)
}

// Of 返回 owner 持有的端口（升序）。
func (a *PortAllocator) Of(owner string) []int {
	a.mu.Lock()
	defer a.mu.Unlock()
	out := append([]int(nil), a.byOwner[owner]...)
	sort.Ints(out)
	return out
}
```

`TestPortsNeverHandedOutTwice` 是针对"记账"这条的：100 个端口，A 占 60 个，B 再要 60 个必须失败，B 要 40 个则必须和 A 不重叠。如果分配器只靠轮转游标而不记账，游标绕回来就会把 A 的端口再发给 B。

**新建 `kube/kubelet/ports_test.go`**

```go
package kubelet

import (
	"net"
	"sync"
	"testing"
)

func newTestPorts(lo, hi int) *PortAllocator {
	a := NewPortAllocator(lo, hi)
	a.canBind = func(int) bool { return true } // 隔离真实环境，只测分配逻辑
	return a
}

func TestPortsAreDistinctAndReleased(t *testing.T) {
	a := newTestPorts(41000, 41010)
	m1, err := a.Allocate("p1", []string{"http", "grpc"})
	if err != nil {
		t.Fatal(err)
	}
	m2, _ := a.Allocate("p2", []string{"http"})
	seen := map[int]bool{}
	for _, m := range []map[string]int{m1, m2} {
		for _, p := range m {
			if seen[p] || p < 41000 || p >= 41010 {
				t.Fatalf("端口重复或越界: %d (m1=%v m2=%v)", p, m1, m2)
			}
			seen[p] = true
		}
	}
	if a.InUse() != 3 {
		t.Fatalf("InUse = %d", a.InUse())
	}
	a.Release("p1")
	if a.InUse() != 1 || len(a.Of("p1")) != 0 {
		t.Fatalf("释放后 InUse = %d", a.InUse())
	}
	if _, err := a.Allocate("p2", []string{"x"}); err == nil {
		t.Fatal("同一个 owner 不能重复分配")
	}
}

func TestPortsNeverHandedOutTwice(t *testing.T) {
	// 范围 100 个端口。A 占 60 个；B 要 60 个只能失败（只剩 40 个）；B 要 40 个则必须和 A 不重叠。
	a := newTestPorts(41100, 41200)
	names := func(n int) []string {
		out := make([]string, n)
		for i := range out {
			out[i] = string(rune('a'+i/26)) + string(rune('a'+i%26))
		}
		return out
	}
	ma, err := a.Allocate("A", names(60))
	if err != nil {
		t.Fatal(err)
	}
	if _, err := a.Allocate("B", names(60)); err == nil {
		t.Fatal("只剩 40 个端口，分配 60 个应该失败")
	}
	if a.InUse() != 60 {
		t.Fatalf("失败的分配不能占用端口，InUse = %d", a.InUse())
	}
	mb, err := a.Allocate("B", names(40))
	if err != nil {
		t.Fatal(err)
	}
	used := map[int]bool{}
	for _, p := range ma {
		used[p] = true
	}
	for _, p := range mb {
		if used[p] {
			t.Fatalf("端口 %d 被分配给了两个 owner", p)
		}
	}
}

func TestPortsConcurrent(t *testing.T) {
	a := newTestPorts(41300, 41400)
	var wg sync.WaitGroup
	var mu sync.Mutex
	seen := map[int]string{}
	for i := 0; i < 50; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			owner := string(rune('A' + i))
			m, err := a.Allocate(owner, []string{"p"})
			if err != nil {
				t.Error(err)
				return
			}
			mu.Lock()
			defer mu.Unlock()
			if prev, dup := seen[m["p"]]; dup {
				t.Errorf("端口 %d 同时给了 %s 和 %s", m["p"], prev, owner)
			}
			seen[m["p"]] = owner
		}()
	}
	wg.Wait()
}

func TestPortsSkipOnesTheOSIsUsing(t *testing.T) {
	l, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		t.Fatal(err)
	}
	defer l.Close()
	busy := l.Addr().(*net.TCPAddr).Port
	a := NewPortAllocator(busy, busy+1) // 真实的 canBind；整个范围只有这一个被占用的端口
	if _, err := a.Allocate("p", []string{"x"}); err == nil {
		t.Fatalf("端口 %d 正被别的进程监听，不应该分配出去", busy)
	}
}
```

运行：

```bash
go vet ./kube/kubelet/ && go test -race -count=1 -v -run 'TestPorts' ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestPortsAreDistinctAndReleased
--- PASS: TestPortsAreDistinctAndReleased (0.00s)
=== RUN   TestPortsNeverHandedOutTwice
--- PASS: TestPortsNeverHandedOutTwice (0.00s)
=== RUN   TestPortsConcurrent
--- PASS: TestPortsConcurrent (0.00s)
=== RUN   TestPortsSkipOnesTheOSIsUsing
--- PASS: TestPortsSkipOnesTheOSIsUsing (0.00s)
PASS
ok  	example.com/miniosb/kube/kubelet	1.016s
```

## 第 4 步：把状态写回 API（多写者安全）

Pod 的 `status` 至少有两个写者：调度器写 `PodScheduled` 条件，kubelet 写阶段、容器状态、`Ready` 条件、IP、端口。两个写者的写入互不知道对方。

如果 kubelet 拿自己内存里的 `PodStatus` 整体覆盖，调度器写的条件就被抹掉了。所以 `statusWriter.update` 的流程是：

1. **GET** 最新的 Pod（不用 informer 缓存——缓存可能是旧的）；
2. 检查 **UID**：同名的 Pod 可能已经被删除重建，我们手里是旧 Pod 的状态，绝不能写到新 Pod 身上；
3. 在最新的 status 上调用 `mutate`，**只修改我负责的字段**；
4. 如果没有任何变化，**什么都不写**（不产生请求，也不产生事件）；
5. 带着 resourceVersion `PUT` 回去；`409 Conflict` 说明别人抢先改了，**回到第 1 步重来**。

为什么不用 JSON merge patch？merge patch 对"字段消失"需要显式写 `null`，而容器状态里 `exitCode` 在容器重启后要被清掉——手工维护这些 `null` 极易出错。"读-改-写 + 冲突重试"让 mutate 函数直接操作结构体，简单得多。代价是多一次 GET，对 kubelet 的写频率来说完全可以接受（并且第 4 步保证没变化时不写）。

另外一个小坑：比较"有没有变化"不能用 `reflect.DeepEqual`——结构里的 `time.Time` 带单调时钟读数和时区指针，同一个时间点从 JSON 解码出来和 `time.Now()` 得到的值 `DeepEqual` 不相等，结果就是**永远认为有变化，每次都写**。我们比较 JSON 编码。

先给 `core` 补一个条件类型（init 容器全部成功结束 → `Initialized`）：

**修改 `kube/core/pod.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	CondPodScheduled = "PodScheduled"
	CondReady        = "Ready"
```

新：

```go
	CondPodScheduled = "PodScheduled"
	CondInitialized  = "Initialized" // 所有 init 容器都成功结束
	CondReady        = "Ready"
```

**新建 `kube/kubelet/status.go`**

```go
package kubelet

import (
	"bytes"
	"context"
	"encoding/json"
	"errors"
	"sync/atomic"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/client"
	"example.com/miniosb/kube/core"
)

// errPodGone 表示要写状态的那个 Pod 已经不存在，或者同名的 Pod 已经被重建（UID 变了）。
var errPodGone = errors.New("kubelet: pod is gone or was replaced")

// statusWriter 把 kubelet 观察到的结果写进 Pod 的 status 子资源。
//
// status 有好几个写者：调度器写 PodScheduled，kubelet 写其余的一切。kubelet 如果拿自己内存里的那份
// 去整体覆盖，就会把调度器写的东西抹掉。所以每次写都是"读最新版本 → 只改我负责的字段 → 带着
// resourceVersion 写回"，冲突了就重来。
type statusWriter struct {
	res           *client.Resource
	reads, writes *atomic.Int64
}

// update 读取最新的 Pod，用 mutate 修改它的 status，必要时写回。uid 非空时要求对象的 UID 与之一致。
func (w *statusWriter) update(ctx context.Context, ns, name, uid string, mutate func(*core.PodStatus)) error {
	var err error
	for attempt := 0; attempt < 5; attempt++ {
		w.reads.Add(1)
		var cur *api.Object
		cur, err = w.res.Get(ctx, ns, name)
		if api.IsNotFound(err) {
			return errPodGone
		}
		if err != nil {
			return err
		}
		if uid != "" && cur.Metadata.UID != uid {
			return errPodGone // 同名的新 Pod：别把旧 Pod 的状态写到它身上
		}
		var before, after core.PodStatus
		if err = cur.DecodeStatus(&before); err != nil {
			return err
		}
		if err = cur.DecodeStatus(&after); err != nil {
			return err
		}
		mutate(&after)
		if sameJSON(before, after) {
			return nil // 没有变化就不写：不产生请求，也不产生事件
		}
		next := cur.DeepCopy()
		if err = next.SetStatus(after); err != nil {
			return err
		}
		w.writes.Add(1)
		if _, err = w.res.UpdateStatus(ctx, next); api.IsConflict(err) {
			continue
		} else if api.IsNotFound(err) {
			return errPodGone
		}
		return err
	}
	return err
}

// sameJSON 用 JSON 编码比较两个值。直接用 reflect.DeepEqual 比较含 time.Time 的结构会因为
// 单调时钟读数、时区指针不同而误判"不相等"。
func sameJSON(a, b any) bool {
	x, _ := json.Marshal(a)
	y, _ := json.Marshal(b)
	return bytes.Equal(x, y)
}
```

四个测试对应四条承诺：不覆盖别人写的字段、没变化不写、冲突后重读重算（测试在 `mutate` 里偷偷让"另一个写者"抢先改了对象，逼出 409）、拒绝写到被替换的 Pod 身上。

**新建 `kube/kubelet/status_test.go`**

```go
package kubelet

import (
	"context"
	"sync/atomic"
	"testing"
	"time"

	"example.com/miniosb/internal/kubetest"
	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/core"
)

func statusEnv(t *testing.T) (*kubetest.Env, *statusWriter, *api.Object) {
	t.Helper()
	e := kubetest.New(t, 0, core.PodResource)
	o := &api.Object{Metadata: api.ObjectMeta{Name: "p", Namespace: "default"}}
	o.SetSpec(core.PodSpec{NodeName: "n1", Containers: []core.Container{{Name: "c", Command: []string{"true"}}}})
	created, err := e.Store.Create("pods", o)
	if err != nil {
		t.Fatal(err)
	}
	sw := &statusWriter{res: e.Client.Resource("pods"), reads: new(atomic.Int64), writes: new(atomic.Int64)}
	return e, sw, created
}

// otherWriter 模拟"别的组件"（比如调度器）直接往 status 里加一个条件。
func otherWriter(t *testing.T, e *kubetest.Env, cond string) {
	t.Helper()
	cur, err := e.Store.Get("pods", "default", "p")
	if err != nil {
		t.Fatal(err)
	}
	var st core.PodStatus
	cur.DecodeStatus(&st)
	if st.Conditions == nil {
		st.Conditions = map[string]core.Condition{}
	}
	now := time.Now()
	st.Conditions[cond] = core.Condition{Status: "True", LastTransition: &now}
	cur.SetStatus(st)
	if _, err := e.Store.Update("pods", cur, "status"); err != nil {
		t.Fatal(err)
	}
}

func readStatus(t *testing.T, e *kubetest.Env) core.PodStatus {
	t.Helper()
	got, err := e.Store.Get("pods", "default", "p")
	if err != nil {
		t.Fatal(err)
	}
	var st core.PodStatus
	got.DecodeStatus(&st)
	return st
}

func setRunning(s *core.PodStatus) {
	s.Phase = core.PhaseRunning
	if s.Conditions == nil {
		s.Conditions = map[string]core.Condition{}
	}
	s.Conditions[core.CondReady] = core.Condition{Status: "True"}
}

func TestStatusWriterKeepsOtherWritersFields(t *testing.T) {
	e, sw, p := statusEnv(t)
	otherWriter(t, e, core.CondPodScheduled)
	if err := sw.update(context.Background(), "default", "p", p.Metadata.UID, setRunning); err != nil {
		t.Fatal(err)
	}
	st := readStatus(t, e)
	if st.Phase != core.PhaseRunning || st.Conditions[core.CondReady].Status != "True" {
		t.Fatalf("kubelet 的字段没写进去: %+v", st)
	}
	if st.Conditions[core.CondPodScheduled].Status != "True" {
		t.Fatalf("调度器写的 PodScheduled 被覆盖掉了: %+v", st.Conditions)
	}
}

func TestStatusWriterSkipsNoOpWrites(t *testing.T) {
	_, sw, p := statusEnv(t)
	for i := 0; i < 3; i++ {
		if err := sw.update(context.Background(), "default", "p", p.Metadata.UID, setRunning); err != nil {
			t.Fatal(err)
		}
	}
	if sw.writes.Load() != 1 || sw.reads.Load() != 3 {
		t.Fatalf("三次相同的更新应该只写一次: reads=%d writes=%d", sw.reads.Load(), sw.writes.Load())
	}
}

func TestStatusWriterRetriesOnConflict(t *testing.T) {
	e, sw, p := statusEnv(t)
	calls := 0
	err := sw.update(context.Background(), "default", "p", p.Metadata.UID, func(s *core.PodStatus) {
		calls++
		if calls == 1 {
			// 读完之后、写回之前，别人抢先改了对象：我们手里的 resourceVersion 过期了。
			otherWriter(t, e, core.CondPodScheduled)
		}
		setRunning(s)
	})
	if err != nil {
		t.Fatal(err)
	}
	if calls != 2 {
		t.Fatalf("冲突后应该重新读取再算一次，mutate 被调用了 %d 次", calls)
	}
	st := readStatus(t, e)
	if st.Phase != core.PhaseRunning || st.Conditions[core.CondPodScheduled].Status != "True" {
		t.Fatalf("两个写者的结果都应该保留: %+v", st)
	}
}

func TestStatusWriterRefusesReplacedOrMissingPod(t *testing.T) {
	e, sw, _ := statusEnv(t)
	if err := sw.update(context.Background(), "default", "p", "someone-elses-uid", setRunning); err != errPodGone {
		t.Fatalf("UID 不符应该返回 errPodGone，实际 %v", err)
	}
	if err := sw.update(context.Background(), "default", "missing", "", setRunning); err != errPodGone {
		t.Fatalf("对象不存在应该返回 errPodGone，实际 %v", err)
	}
	if sw.writes.Load() != 0 || readStatus(t, e).Phase != "" {
		t.Fatal("不该写任何东西")
	}
}
```

运行：

```bash
go vet ./kube/kubelet/ && go test -race -count=1 -v -run 'TestStatusWriter' ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestStatusWriterKeepsOtherWritersFields
--- PASS: TestStatusWriterKeepsOtherWritersFields (0.01s)
=== RUN   TestStatusWriterSkipsNoOpWrites
--- PASS: TestStatusWriterSkipsNoOpWrites (0.00s)
=== RUN   TestStatusWriterRetriesOnConflict
--- PASS: TestStatusWriterRetriesOnConflict (0.00s)
=== RUN   TestStatusWriterRefusesReplacedOrMissingPod
--- PASS: TestStatusWriterRefusesReplacedOrMissingPod (0.00s)
PASS
ok  	example.com/miniosb/kube/kubelet	1.029s
```

## 第 5 步：Pod worker 与 kubelet

终于到核心。先看 `podWorker.sync`，它是整个 kubelet 的心跳，只有五行：

```
reap()            // 把已经退出的进程记下来
被标记删除？→ terminate()   // 杀进程、回收资源、最终删除
prepare()         // 一次性：目录、卷、端口
advance()         // 该启动的启动：init 容器按顺序，然后主容器；该重启的重启
report()          // 本地状态变了就写回 API
```

几个设计点：

**唤醒合并。** `wake` 是容量为 1 的 channel，`notify` 非阻塞地往里放一个令牌。无论 informer 来了 20 个事件、还是 3 个进程同时退出，worker 都只醒一次，然后用**当下最新**的 Pod 对象和进程状态做一次完整的 `sync`——这就是水平触发。

**进程退出也会唤醒 worker。** 启动每个进程时顺手起一个 goroutine 等 `Done()` 然后 `notify`，所以 worker 不需要轮询。

**`dirty` 标志。** `report` 只在本地状态确实变了（启动了、退出了、重启了、失败了）才去读写 API。informer 在每次我们写 status 之后都会回送一个更新事件，如果每个事件都触发一次 GET，kubelet 会不停地"读自己刚写的东西"。`dirty` 切断了这个回路；就算它失效，`statusWriter` 的"没变化不写"还有第二道防线。上报失败时 `dirty` 保持为真，一秒后重试。

**init 容器串行。** `initIdx` 指向"正在运行或下一个要运行的 init 容器"：前一个成功退出（退出码 0）才推进。失败时看重启策略：`Never` → 整个 Pod 失败，`Always` / `OnFailure` → 重启它（目前是固定延迟，下一课换成指数退避）。主容器要等**所有** init 容器成功才启动。

**启动失败也是一种退出。** 可执行文件不存在不是 kubelet 的 bug，是用户的 Pod 写错了。我们把它记成"退出码 127、原因 StartError"，并把原因写进容器日志（`kubectl logs` 能看到），之后和普通退出一样走重启策略。

**墓碑（`done` 集合）。** 一个 Pod 被终止并做完最终删除之后，informer 里可能还有它更早的、晚到的 `Modified` 事件在排队。如果没有墓碑，这个晚到的事件会让 `handle` 为一个已经不存在的 Pod 重新创建 worker，**把它的进程又启动一遍**。UID 永不重复，所以用 UID 记墓碑；informer 送达该对象的 `Delete` 事件时（此后不会再有这个 UID 的事件）清掉墓碑。

**终止（本课的简化版）。** Pod 一旦带上 `deletionTimestamp`，worker 立刻 `SIGKILL` 全部进程、回收目录和端口，然后用 `ForceDelete`（宽限期 0，带 UID 前置条件）做最终删除，对象才真正从 API 消失。这里还没有优雅终止——下一课加。

**kubelet 停止 ≠ 容器停止。** `ctx` 结束时 `Run` 只是停止监督，不杀进程（真实的 kubelet 重启也不会杀掉容器）。这意味着**重启后的 kubelet 必须能接管之前启动的进程**，否则会出现孤儿进程或重复启动——这是 O.19 的主题。本课先如实把这个缺口记在最后一节。

**新建 `kube/kubelet/worker.go`**

```go
package kubelet

import (
	"context"
	"errors"
	"fmt"
	"os"
	"path/filepath"
	"strconv"
	"sync"
	"syscall"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/core"
)

// ctr 是一个容器（init 或主容器）在 kubelet 里的运行时记录。
type ctr struct {
	spec      core.Container
	proc      Proc
	started   time.Time
	finished  time.Time
	exit      *ExitStatus // 非 nil：当前这次运行已经结束
	startErr  bool        // 这次"运行"其实是启动失败
	restarts  int
	restartAt time.Time
}

// podWorker 负责一个 Pod 的全部操作，且这些操作都发生在同一个 goroutine 里。
//
// 为什么每个 Pod 一个 worker，而不是像控制器那样共用一个工作队列？因为 kubelet 做的事很慢
// （停一个进程可能要等 30 秒宽限期），不能让一个 Pod 的慢操作拖住别的 Pod；同时同一个 Pod
// 的操作又必须串行，不然"启动"和"终止"会互相踩。每个 Pod 一个 goroutine 同时满足这两点。
type podWorker struct {
	k             *Kubelet
	uid, ns, name string
	spec          core.PodSpec

	mu     sync.Mutex
	latest *api.Object
	gone   bool
	wake   chan struct{}

	// 以下字段只被 worker 自己的 goroutine 访问，不需要锁。
	prepared     bool
	dir          string
	ports        map[string]int
	vols         map[string]string
	startTime    time.Time
	failed       string // 非空：Pod 已经失败，值是原因
	failMsg      string
	inits, mains []*ctr
	initIdx      int  // 下一个要运行（或正在运行）的 init 容器
	dirty        bool // 本地状态变了，还没有成功写回 API
}

func newWorker(k *Kubelet, o *api.Object, spec core.PodSpec) *podWorker {
	w := &podWorker{
		k: k, uid: o.Metadata.UID, ns: o.Metadata.Namespace, name: o.Metadata.Name,
		spec: spec, latest: o, wake: make(chan struct{}, 1),
	}
	for _, c := range spec.InitContainers {
		w.inits = append(w.inits, &ctr{spec: c})
	}
	for _, c := range spec.Containers {
		w.mains = append(w.mains, &ctr{spec: c})
	}
	w.notify()
	return w
}

func (w *podWorker) notify() {
	select {
	case w.wake <- struct{}{}:
	default: // 已经有一个待处理的唤醒了，合并
	}
}

func (w *podWorker) wakeAt(d time.Duration) { w.k.clock.AfterFunc(d, w.notify) }

func (w *podWorker) update(o *api.Object) {
	w.mu.Lock()
	w.latest = o
	w.mu.Unlock()
	w.notify()
}

func (w *podWorker) remove() {
	w.mu.Lock()
	w.gone = true
	w.mu.Unlock()
	w.notify()
}

func (w *podWorker) current() (*api.Object, bool) {
	w.mu.Lock()
	defer w.mu.Unlock()
	return w.latest, w.gone
}

// run 是 worker 的主循环。返回 true 表示这个 Pod 已经彻底收尾；false 表示只是 kubelet 停了。
func (w *podWorker) run(ctx context.Context) bool {
	for {
		select {
		case <-ctx.Done():
			return false
		case <-w.wake:
		}
		pod, gone := w.current()
		if gone {
			w.cleanup()
			return true
		}
		if w.sync(ctx, pod) {
			return true
		}
	}
}

// sync 让这个 Pod 朝期望状态前进一步。它是幂等的：任何时候、任意多次调用都安全。
func (w *podWorker) sync(ctx context.Context, pod *api.Object) bool {
	w.reap()
	if pod.Metadata.DeletionTimestamp != nil {
		return w.terminate(ctx)
	}
	w.prepare()
	w.advance()
	w.report(ctx)
	return false
}

func (w *podWorker) all() []*ctr {
	out := make([]*ctr, 0, len(w.inits)+len(w.mains))
	out = append(out, w.inits...)
	return append(out, w.mains...)
}

// prepare 做一次性的准备：目录、卷、端口。
func (w *podWorker) prepare() {
	if w.prepared {
		return
	}
	w.prepared, w.dirty = true, true
	w.startTime = w.k.clock.Now()
	w.dir = filepath.Join(w.k.opt.RootDir, "pods", w.uid)
	w.vols = map[string]string{}
	err := os.MkdirAll(filepath.Join(w.dir, "logs"), 0o755)
	for _, v := range w.spec.Volumes {
		if err != nil {
			break
		}
		d := filepath.Join(w.dir, "volumes", v)
		err = os.MkdirAll(d, 0o777)
		w.vols[v] = d
	}
	if err == nil {
		var names []string
		for _, c := range w.all() {
			for _, p := range c.spec.Ports {
				names = append(names, p.Name)
			}
		}
		w.ports, err = w.k.ports.Allocate(w.uid, names)
	}
	if err != nil {
		w.fail("FailedPrepare", err.Error())
	}
}

func (w *podWorker) fail(reason, msg string) {
	w.failed, w.failMsg, w.dirty = reason, msg, true
}

func restartPolicy(s core.PodSpec) string {
	if s.RestartPolicy == "" {
		return core.RestartAlways
	}
	return s.RestartPolicy
}

// shouldRestart 报告主容器这次退出之后，重启策略是否要求重启它。
func (w *podWorker) shouldRestart(c *ctr) bool {
	if c.exit == nil {
		return false
	}
	switch restartPolicy(w.spec) {
	case core.RestartAlways:
		return true
	case core.RestartOnFailure:
		return c.exit.Code != 0
	}
	return false
}

// advance 启动该启动的容器：init 容器按顺序一个一个来，全部成功之后才启动主容器。
func (w *podWorker) advance() {
	if w.failed != "" {
		return
	}
	now := w.k.clock.Now()
	for w.initIdx < len(w.inits) {
		c := w.inits[w.initIdx]
		switch {
		case c.proc == nil && c.exit == nil:
			w.startCtr(c)
			return
		case c.exit == nil:
			return // 还在运行，等它退出时的唤醒
		case c.exit.Code == 0:
			w.initIdx++
			w.dirty = true
		case restartPolicy(w.spec) == core.RestartNever:
			w.fail("InitContainerFailed", fmt.Sprintf("init container %q exited with code %d", c.spec.Name, c.exit.Code))
			return
		default:
			w.maybeRestart(c, now)
			return
		}
	}
	for _, c := range w.mains {
		switch {
		case c.proc == nil && c.exit == nil:
			w.startCtr(c)
		case w.shouldRestart(c):
			w.maybeRestart(c, now)
		}
	}
}

// maybeRestart 在重启时间到了的时候重启容器，没到就安排一个定时唤醒。
func (w *podWorker) maybeRestart(c *ctr, now time.Time) {
	if c.restartAt.IsZero() {
		c.restartAt = c.finished.Add(w.k.opt.RestartDelay)
	}
	if now.Before(c.restartAt) {
		w.wakeAt(c.restartAt.Sub(now))
		return
	}
	c.restarts++
	c.restartAt = time.Time{}
	w.startCtr(c)
}

// render 把容器的命令和环境变量里的 $(VAR) 展开。
func (w *podWorker) render(c core.Container) ([]string, map[string]string, string) {
	base := map[string]string{
		"POD_NAME": w.name, "POD_NAMESPACE": w.ns, "POD_UID": w.uid,
		"NODE_NAME": w.k.opt.NodeName, "POD_IP": w.k.opt.HostIP,
	}
	for name, port := range w.ports {
		base[envKey("PORT_", name)] = strconv.Itoa(port)
	}
	for name, dir := range w.vols {
		base[envKey("VOLUME_", name)] = dir
	}
	env := make(map[string]string, len(base)+len(c.Env))
	for k, v := range base {
		env[k] = v
	}
	for k, v := range c.Env {
		env[k] = Expand(v, base) // 用户定义的变量优先于内置变量
	}
	argv := make([]string, len(c.Command))
	for i, a := range c.Command {
		argv[i] = Expand(a, env)
	}
	dir := w.dir
	if c.WorkingDir != "" {
		dir = Expand(c.WorkingDir, env)
	}
	return argv, env, dir
}

func (w *podWorker) logPath(c *ctr) string { return w.k.LogPath(w.uid, c.spec.Name) }

func (w *podWorker) startCtr(c *ctr) {
	argv, env, dir := w.render(c.spec)
	now := w.k.clock.Now()
	w.k.starts.Add(1)
	w.dirty = true
	c.restartAt = time.Time{}
	p, err := w.k.opt.Runtime.Start(ProcSpec{
		Name: w.ns + "/" + w.name + "/" + c.spec.Name,
		Argv: argv, Env: env, Dir: dir, LogPath: w.logPath(c),
	})
	if err != nil {
		// 启动失败也是"这个容器结束了"：退出码 127，并把原因写进它的日志，kubectl logs 能看到。
		w.k.opt.Logf("kubelet: start %s/%s/%s: %v", w.ns, w.name, c.spec.Name, err)
		if f, ferr := os.OpenFile(w.logPath(c), os.O_CREATE|os.O_WRONLY|os.O_APPEND, 0o644); ferr == nil {
			fmt.Fprintf(f, "kubelet: failed to start container: %v\n", err)
			f.Close()
		}
		c.proc, c.exit, c.startErr = nil, &ExitStatus{Code: 127}, true
		c.started, c.finished = now, now
		return
	}
	c.proc, c.exit, c.startErr = p, nil, false
	c.started = now
	go func() {
		<-p.Done()
		w.notify()
	}()
}

// reap 把已经退出的进程记录下来。
func (w *podWorker) reap() {
	for _, c := range w.all() {
		if c.proc == nil || c.exit != nil {
			continue
		}
		select {
		case <-c.proc.Done():
			st := c.proc.Exit()
			c.exit, c.finished = &st, w.k.clock.Now()
			w.dirty = true
		default:
		}
	}
}

// killAll 立即杀死所有还在运行的容器并等它们退出。
func (w *podWorker) killAll() {
	for _, c := range w.all() {
		if c.proc != nil && c.exit == nil {
			c.proc.Signal(syscall.SIGKILL)
		}
	}
	for _, c := range w.all() {
		if c.proc != nil && c.exit == nil {
			select {
			case <-c.proc.Done():
			case <-time.After(5 * time.Second):
				w.k.opt.Logf("kubelet: %s/%s: container %s did not exit after SIGKILL", w.ns, w.name, c.spec.Name)
			}
		}
	}
	w.reap()
}

// cleanup 回收这个 Pod 占用的一切：进程、端口、目录。可以重复调用。
func (w *podWorker) cleanup() {
	w.killAll()
	w.k.ports.Release(w.uid)
	if w.dir != "" {
		os.RemoveAll(w.dir)
	}
}

// terminate 处理"Pod 被标记为删除"：停掉进程，然后做最终删除让对象真正消失。
// 这一课先用最简单的做法——直接 SIGKILL。下一课换成 SIGTERM → 宽限期 → SIGKILL。
func (w *podWorker) terminate(ctx context.Context) bool {
	w.cleanup()
	err := w.k.opt.Client.Resource("pods").ForceDelete(ctx, w.ns, w.name, w.uid)
	if err == nil || api.IsNotFound(err) || api.IsConflict(err) {
		return true // Conflict = UID 不符 = 这个 Pod 早就被别的同名 Pod 替换了
	}
	w.k.opt.Logf("kubelet: force delete %s/%s: %v", w.ns, w.name, err)
	w.wakeAt(time.Second)
	return false
}

// ---- 状态上报 ----

type view struct {
	phase, reason, message string
	initialized, ready     bool
	containers             map[string]core.ContainerStatus
}

// view 由本地记录的容器状态算出要上报的内容。
func (w *podWorker) view() view {
	v := view{containers: map[string]core.ContainerStatus{}}
	v.initialized = w.initIdx >= len(w.inits)
	for _, c := range w.inits {
		v.containers[c.spec.Name] = w.ctrStatus(c, "PodInitializing", false)
	}
	allRunning := len(w.mains) > 0
	for _, c := range w.mains {
		reason := "PodInitializing"
		if v.initialized {
			reason = "ContainerCreating"
		}
		st := w.ctrStatus(c, reason, true)
		v.containers[c.spec.Name] = st
		if st.State != "running" {
			allRunning = false
		}
	}
	switch {
	case w.failed != "":
		v.phase, v.reason, v.message = core.PhaseFailed, w.failed, w.failMsg
	case !v.initialized:
		v.phase = core.PhasePending
	default:
		v.phase = w.runPhase()
	}
	v.ready = v.phase == core.PhaseRunning && allRunning
	return v
}

func (w *podWorker) runPhase() string {
	allDone, anyFailed := true, false
	for _, c := range w.mains {
		if c.exit == nil || w.shouldRestart(c) {
			allDone = false
			continue
		}
		if c.exit.Code != 0 {
			anyFailed = true
		}
	}
	switch {
	case !allDone:
		return core.PhaseRunning
	case anyFailed:
		return core.PhaseFailed
	}
	return core.PhaseSucceeded
}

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
		st.ContainerState = core.ContainerState{State: "waiting", Reason: waitingReason}
	}
	return st
}

func setCondition(s *core.PodStatus, typ string, on bool, now time.Time) {
	want := "False"
	if on {
		want = "True"
	}
	if s.Conditions == nil {
		s.Conditions = map[string]core.Condition{}
	}
	if cur, ok := s.Conditions[typ]; ok && cur.Status == want {
		return // 没变化就不动，保留原来的 lastTransition
	}
	t := now.UTC()
	s.Conditions[typ] = core.Condition{Status: want, LastTransition: &t}
}

func (w *podWorker) apply(s *core.PodStatus, v view, now time.Time) {
	s.Phase, s.Reason, s.Message = v.phase, v.reason, v.message
	s.PodIP = w.k.opt.HostIP
	s.Ports = w.ports
	if s.StartTime == nil {
		t := w.startTime.UTC()
		s.StartTime = &t
	}
	s.ContainerStatuses = v.containers
	setCondition(s, core.CondInitialized, v.initialized, now)
	setCondition(s, core.CondReady, v.ready, now)
}

// report 在本地状态变化之后把它写回 API。没变化时什么都不做：不读、不写。
func (w *podWorker) report(ctx context.Context) {
	if !w.dirty {
		return
	}
	v := w.view()
	now := w.k.clock.Now()
	err := w.k.sw.update(ctx, w.ns, w.name, w.uid, func(s *core.PodStatus) { w.apply(s, v, now) })
	switch {
	case err == nil, errors.Is(err, errPodGone):
		w.dirty = false
	default:
		w.k.opt.Logf("kubelet: report status of %s/%s: %v", w.ns, w.name, err)
		w.wakeAt(time.Second) // 稍后重试；dirty 仍然为真
	}
}
```

**新建 `kube/kubelet/kubelet.go`**

```go
package kubelet

import (
	"context"
	"encoding/json"
	"errors"
	"path/filepath"
	"sync"
	"sync/atomic"
	"time"

	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/client"
	"example.com/miniosb/kube/core"
	"example.com/miniosb/kube/informer"
	"example.com/miniosb/kube/workqueue"
)

// Options 是 kubelet 的参数。
type Options struct {
	NodeName       string
	Client         *client.Client
	Runtime        Runtime // 默认 ExecRuntime{}
	RootDir        string  // 每个 Pod 的工作目录（卷、日志）都放在它下面
	HostIP         string  // 写进 status.podIP；默认 127.0.0.1
	PortLo, PortHi int     // 宿主机端口范围 [lo,hi)；默认 20000–30000
	RestartDelay   time.Duration
	Clock          workqueue.Clock
	Logf           func(format string, args ...any)
}

// Stats 是用于观测和测试的计数器。
type Stats struct{ Starts, StatusReads, StatusWrites int64 }

// Kubelet 监视 API 里调度到本节点的 Pod，并让节点上的进程与之一致。
type Kubelet struct {
	opt   Options
	clock workqueue.Clock
	ports *PortAllocator
	sw    *statusWriter

	starts, reads, writes atomic.Int64

	mu      sync.Mutex
	ctx     context.Context
	workers map[string]*podWorker // 按 Pod UID
	done    map[string]bool       // 已经收尾的 UID：晚到的旧事件不能让它们复活
	wg      sync.WaitGroup
}

// New 创建 kubelet。
func New(opt Options) (*Kubelet, error) {
	if opt.NodeName == "" || opt.Client == nil || opt.RootDir == "" {
		return nil, errors.New("kubelet: NodeName, Client and RootDir are required")
	}
	if opt.Runtime == nil {
		opt.Runtime = ExecRuntime{}
	}
	if opt.HostIP == "" {
		opt.HostIP = "127.0.0.1"
	}
	if opt.PortLo == 0 && opt.PortHi == 0 {
		opt.PortLo, opt.PortHi = 20000, 30000
	}
	if opt.RestartDelay == 0 {
		opt.RestartDelay = 100 * time.Millisecond
	}
	if opt.Clock == nil {
		opt.Clock = workqueue.RealClock()
	}
	if opt.Logf == nil {
		opt.Logf = func(string, ...any) {}
	}
	k := &Kubelet{
		opt: opt, clock: opt.Clock,
		ports:   NewPortAllocator(opt.PortLo, opt.PortHi),
		workers: map[string]*podWorker{}, done: map[string]bool{},
	}
	k.sw = &statusWriter{res: opt.Client.Resource("pods"), reads: &k.reads, writes: &k.writes}
	return k, nil
}

// Stats 返回计数器快照。
func (k *Kubelet) Stats() Stats {
	return Stats{Starts: k.starts.Load(), StatusReads: k.reads.Load(), StatusWrites: k.writes.Load()}
}

// LogPath 返回某个容器的日志文件路径（相当于 kubectl logs 读的那个文件）。
func (k *Kubelet) LogPath(uid, container string) string {
	return filepath.Join(k.opt.RootDir, "pods", uid, "logs", container+".log")
}

// Run 阻塞运行直到 ctx 结束。ctx 结束时 kubelet 只是停止监督：已经启动的进程继续跑，
// 就像真正的 kubelet 重启不会杀掉容器一样（O.19 会让新的 kubelet 重新接管它们）。
func (k *Kubelet) Run(ctx context.Context) error {
	k.mu.Lock()
	k.ctx = ctx
	k.mu.Unlock()
	inf := informer.New(k.opt.Client.Resource("pods"), informer.Options{RetryDelay: 100 * time.Millisecond})
	inf.AddHandler(informer.HandlerFuncs{
		Add:    k.handle,
		Update: func(_, cur *api.Object) { k.handle(cur) },
		Delete: k.onDelete,
	})
	inf.Run(ctx)
	k.wg.Wait()
	return nil
}

// handle 处理一个 Pod 的新增或更新事件：只关心调度到本节点的 Pod，每个 UID 对应一个 worker。
func (k *Kubelet) handle(o *api.Object) {
	var spec core.PodSpec
	if err := json.Unmarshal(o.Spec, &spec); err != nil || spec.NodeName != k.opt.NodeName {
		return
	}
	uid := o.Metadata.UID
	k.mu.Lock()
	defer k.mu.Unlock()
	if k.done[uid] {
		return
	}
	if w, ok := k.workers[uid]; ok {
		w.update(o)
		return
	}
	var st core.PodStatus
	_ = o.DecodeStatus(&st)
	if core.IsTerminalPhase(st.Phase) && o.Metadata.DeletionTimestamp == nil {
		return // 已经结束的 Pod 不再启动；只有它被删除时才需要我们去做最终删除
	}
	w := newWorker(k, o, spec)
	k.workers[uid] = w
	k.wg.Add(1)
	go func() {
		defer k.wg.Done()
		finished := w.run(k.ctx)
		k.mu.Lock()
		delete(k.workers, uid)
		if finished {
			k.done[uid] = true
		}
		k.mu.Unlock()
	}()
}

// onDelete 处理对象从 API 里彻底消失：杀掉进程，回收资源。
func (k *Kubelet) onDelete(o *api.Object) {
	k.mu.Lock()
	w := k.workers[o.Metadata.UID]
	delete(k.done, o.Metadata.UID) // informer 保证这个 UID 之后不会再有事件
	k.mu.Unlock()
	if w != nil {
		w.remove()
	}
}
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/kubelet/ && echo vet-ok
```

你应该看到（节选，时间/数字会略有出入）：

```
vet-ok
```

## 第 6 步：行为测试

测试的骨架是 `trackingRuntime`：它包住真正的 `ExecRuntime`，记录每一次启动（谁、启动了几次、pid 是多少），测试结束时统一杀掉所有进程，保证即使测试失败也不留孤儿。`fixture` 起一个真实的 apiserver（`kubetest`）和一个真实的 kubelet，测试代码只管往 apiserver 里创建 Pod、观察 status 和进程。

覆盖的场景，每个对应一个会出事的地方：

| 测试 | 证明什么 |
| --- | --- |
| `TestPodRunsAndReportsStatus` | 端到端：Pod 被拉起；`phase`、`podIP`、端口、容器状态、`Ready` 都正确；进程拿到了正确的 `$PORT_HTTP` |
| `TestInitContainersRunInOrderThenMainContainers` | init 容器严格串行（第一个故意 `sleep 0.3` 再写文件，如果并发，顺序会反）、通过共享卷传递数据、init 阶段 Pod 是 `Pending` 且 `Initialized=False` |
| `TestFailedInitContainerFailsPodWithRestartNever` | init 失败 → Pod 失败，主容器一次都没启动 |
| `TestRestartPolicies` | 三种重启策略 × 成功/失败的六种组合 |
| `TestStartFailureIsReportedLikeAnExit` | 可执行文件不存在 → 退出码 127，原因写进日志 |
| `TestEnvironmentAndExpansion` | `$(VAR)` 展开、转义、未定义保留、用户变量覆盖内置变量 |
| `TestOnlyRunsPodsScheduledToThisNode` | 别的节点的、未调度的 Pod 一概不碰 |
| `TestIrrelevantEventsDoNotRestartOrRewrite` | 20 个无关事件（改标签）：不重启、不读、不写 status |
| `TestKubeletKeepsSchedulersCondition` | 端到端验证调度器写的条件没被覆盖 |
| `TestDeletingAPodStopsProcessesAndRemovesIt` | 删除 → 进程死、对象消失、目录和端口被回收 |
| `TestObjectVanishingStopsItsProcesses` | 对象被强制删除（kubelet 没机会看到 `deletionTimestamp`）→ 进程仍被杀 |
| `TestRecreatedPodWithSameNameIsAFreshPod` | 同名重建的 Pod 是全新的 Pod（UID 不同），旧进程不留 |
| `TestFinishedPodIsNotResurrectedByALateEvent` | 墓碑：晚到的旧事件不能让已收尾的 Pod 复活 |

**新建 `kube/kubelet/kubelet_test.go`**

```go
package kubelet

import (
	"context"
	"os"
	"path/filepath"
	"strconv"
	"strings"
	"sync"
	"syscall"
	"testing"
	"time"

	"example.com/miniosb/internal/kubetest"
	"example.com/miniosb/kube/api"
	"example.com/miniosb/kube/core"
)

// trackingRuntime 包住真正的运行时，记录每一次启动，测试结束时杀掉所有进程。
type trackingRuntime struct {
	inner Runtime
	mu    sync.Mutex
	specs []ProcSpec
	procs []Proc
}

func (r *trackingRuntime) Start(spec ProcSpec) (Proc, error) {
	p, err := r.inner.Start(spec)
	r.mu.Lock()
	defer r.mu.Unlock()
	r.specs = append(r.specs, spec)
	if err == nil {
		r.procs = append(r.procs, p)
	}
	return p, err
}

func (r *trackingRuntime) count(name string) int {
	r.mu.Lock()
	defer r.mu.Unlock()
	n := 0
	for _, s := range r.specs {
		if s.Name == name {
			n++
		}
	}
	return n
}

func (r *trackingRuntime) total() int {
	r.mu.Lock()
	defer r.mu.Unlock()
	return len(r.specs)
}

func (r *trackingRuntime) pidsOf(name string) []int {
	r.mu.Lock()
	defer r.mu.Unlock()
	var out []int
	for i, s := range r.specs {
		if s.Name == name && i < len(r.procs) {
			out = append(out, r.procs[i].PID())
		}
	}
	return out
}

func (r *trackingRuntime) killAll() {
	r.mu.Lock()
	defer r.mu.Unlock()
	for _, p := range r.procs {
		p.Signal(syscall.SIGKILL)
	}
}

type fixture struct {
	t    *testing.T
	e    *kubetest.Env
	k    *Kubelet
	rt   *trackingRuntime
	root string
}

func newFixture(t *testing.T, node string, tweak func(*Options)) *fixture {
	t.Helper()
	e := kubetest.New(t, 0, core.NodeResource, core.PodResource)
	rt := &trackingRuntime{inner: ExecRuntime{}}
	opt := Options{
		NodeName: node, Client: e.Client, Runtime: rt, RootDir: t.TempDir(),
		PortLo: 42000, PortHi: 42500, RestartDelay: 20 * time.Millisecond,
		Logf: t.Logf,
	}
	if tweak != nil {
		tweak(&opt)
	}
	k, err := New(opt)
	if err != nil {
		t.Fatal(err)
	}
	ctx, cancel := context.WithCancel(context.Background())
	done := make(chan struct{})
	go func() { k.Run(ctx); close(done) }()
	t.Cleanup(func() { cancel(); <-done; rt.killAll() })
	return &fixture{t: t, e: e, k: k, rt: rt, root: opt.RootDir}
}

func sh(script string) []string { return []string{"/bin/sh", "-c", script} }

func (f *fixture) create(name string, spec core.PodSpec) *api.Object {
	f.t.Helper()
	o := &api.Object{Metadata: api.ObjectMeta{Name: name, Namespace: "default"}}
	if err := o.SetSpec(spec); err != nil {
		f.t.Fatal(err)
	}
	created, err := f.e.Store.Create("pods", o)
	if err != nil {
		f.t.Fatal(err)
	}
	return created
}

func (f *fixture) pod(name string) *core.Pod {
	o, err := f.e.Store.Get("pods", "default", name)
	if err != nil {
		return nil
	}
	p, _ := core.PodFromObject(o)
	return p
}

func (f *fixture) waitPod(name, what string, cond func(*core.Pod) bool) *core.Pod {
	f.t.Helper()
	deadline := time.Now().Add(5 * time.Second)
	for time.Now().Before(deadline) {
		if p := f.pod(name); p != nil && cond(p) {
			return p
		}
		time.Sleep(5 * time.Millisecond)
	}
	f.t.Fatalf("等待 %s 超时；当前状态: %+v", what, f.pod(name))
	return nil
}

func (f *fixture) waitReady(name string) *core.Pod {
	f.t.Helper()
	return f.waitPod(name, "Pod Ready", func(p *core.Pod) bool { return p.Status.Ready() })
}

func (f *fixture) logs(uid, container string) string {
	b, _ := os.ReadFile(f.k.LogPath(uid, container))
	return string(b)
}

func eventually(t *testing.T, what string, cond func() bool) {
	t.Helper()
	deadline := time.Now().Add(5 * time.Second)
	for time.Now().Before(deadline) {
		if cond() {
			return
		}
		time.Sleep(5 * time.Millisecond)
	}
	t.Fatalf("超时未满足: %s", what)
}

func never(t *testing.T, d time.Duration, what string, cond func() bool) {
	t.Helper()
	deadline := time.Now().Add(d)
	for time.Now().Before(deadline) {
		if cond() {
			t.Fatalf("不该发生却发生了: %s", what)
		}
		time.Sleep(5 * time.Millisecond)
	}
}

func TestPodRunsAndReportsStatus(t *testing.T) {
	f := newFixture(t, "n1", nil)
	o := f.create("web", core.PodSpec{
		NodeName: "n1", RestartPolicy: core.RestartNever,
		Containers: []core.Container{{
			Name: "app", Command: sh(`echo "port=$PORT_HTTP name=$POD_NAME node=$NODE_NAME"; exec sleep 300`),
			Ports: []core.ContainerPort{{Name: "http", ContainerPort: 8080}},
		}},
	})
	p := f.waitReady("web")
	st := p.Status
	if st.Phase != core.PhaseRunning || st.PodIP != "127.0.0.1" || st.StartTime == nil {
		t.Fatalf("status = %+v", st)
	}
	if st.Conditions[core.CondInitialized].Status != "True" {
		t.Fatalf("Initialized 条件应为 True: %+v", st.Conditions)
	}
	port := st.Ports["http"]
	if port < 42000 || port >= 42500 {
		t.Fatalf("端口 %d 不在范围内", port)
	}
	cs := st.ContainerStatuses["app"]
	if cs.State != "running" || !cs.Ready || cs.RestartCount != 0 || cs.StartedAt == nil {
		t.Fatalf("containerStatus = %+v", cs)
	}
	eventually(t, "日志里出现端口信息", func() bool {
		return strings.Contains(f.logs(o.Metadata.UID, "app"), "port="+strconv.Itoa(port)+" name=web node=n1")
	})
}

func TestInitContainersRunInOrderThenMainContainers(t *testing.T) {
	f := newFixture(t, "n1", nil)
	o := f.create("job", core.PodSpec{
		NodeName: "n1", RestartPolicy: core.RestartNever, Volumes: []string{"data"},
		InitContainers: []core.Container{
			{Name: "first", Command: sh(`sleep 0.3; echo one > $(VOLUME_DATA)/order`)},
			{Name: "second", Command: sh(`echo two >> $(VOLUME_DATA)/order`)},
		},
		Containers: []core.Container{{Name: "main", Command: sh(`cat $(VOLUME_DATA)/order > $(VOLUME_DATA)/seen; exec sleep 300`)}},
	})
	// 在 init 阶段，Pod 是 Pending，主容器还是 waiting。
	p := f.waitPod("job", "Pending 且 Initialized=False", func(p *core.Pod) bool {
		return p.Status.Phase == core.PhasePending && p.Status.ContainerStatuses["main"].State == "waiting"
	})
	if p.Status.Conditions[core.CondInitialized].Status != "False" {
		t.Fatalf("init 阶段 Initialized 应为 False: %+v", p.Status.Conditions)
	}
	f.waitReady("job")
	seen := filepath.Join(f.root, "pods", o.Metadata.UID, "volumes", "data", "seen")
	eventually(t, "主容器读到了 init 容器写的数据", func() bool {
		b, _ := os.ReadFile(seen)
		return string(b) == "one\ntwo\n"
	})
	for _, name := range []string{"first", "second"} {
		cs := f.pod("job").Status.ContainerStatuses[name]
		if cs.State != "terminated" || cs.ExitCode == nil || *cs.ExitCode != 0 {
			t.Fatalf("init 容器 %s 应已成功结束: %+v", name, cs)
		}
	}
}

func TestFailedInitContainerFailsPodWithRestartNever(t *testing.T) {
	f := newFixture(t, "n1", nil)
	f.create("bad", core.PodSpec{
		NodeName: "n1", RestartPolicy: core.RestartNever,
		InitContainers: []core.Container{{Name: "setup", Command: sh("exit 3")}},
		Containers:     []core.Container{{Name: "main", Command: sh("exec sleep 300")}},
	})
	p := f.waitPod("bad", "Failed", func(p *core.Pod) bool { return p.Status.Phase == core.PhaseFailed })
	if p.Status.Reason != "InitContainerFailed" || !strings.Contains(p.Status.Message, "code 3") {
		t.Fatalf("status = %+v", p.Status)
	}
	if n := f.rt.count("default/bad/main"); n != 0 {
		t.Fatalf("init 失败之后不该启动主容器，启动了 %d 次", n)
	}
}

func TestRestartPolicies(t *testing.T) {
	cases := []struct {
		name, policy, script string
		wantPhase            string // 空表示"应该一直重启"
	}{
		{"Never+成功", core.RestartNever, "exit 0", core.PhaseSucceeded},
		{"Never+失败", core.RestartNever, "exit 1", core.PhaseFailed},
		{"OnFailure+成功", core.RestartOnFailure, "exit 0", core.PhaseSucceeded},
		{"OnFailure+失败", core.RestartOnFailure, "exit 1", ""},
		{"Always+成功", core.RestartAlways, "exit 0", ""},
		{"默认策略就是Always", "", "exit 0", ""},
	}
	for i, c := range cases {
		t.Run(c.name, func(t *testing.T) {
			f := newFixture(t, "n1", nil)
			name := "p" + strconv.Itoa(i)
			f.create(name, core.PodSpec{NodeName: "n1", RestartPolicy: c.policy,
				Containers: []core.Container{{Name: "c", Command: sh(c.script)}}})
			if c.wantPhase != "" {
				p := f.waitPod(name, "阶段 "+c.wantPhase, func(p *core.Pod) bool { return p.Status.Phase == c.wantPhase })
				time.Sleep(150 * time.Millisecond)
				if n := f.rt.count("default/" + name + "/c"); n != 1 {
					t.Fatalf("不该重启，却启动了 %d 次", n)
				}
				_ = p
				return
			}
			p := f.waitPod(name, "重启次数 >= 2", func(p *core.Pod) bool { return p.Status.ContainerStatuses["c"].RestartCount >= 2 })
			if p.Status.Phase != core.PhaseRunning {
				t.Fatalf("会一直重启的 Pod 阶段应为 Running，实际 %s", p.Status.Phase)
			}
		})
	}
}

func TestStartFailureIsReportedLikeAnExit(t *testing.T) {
	f := newFixture(t, "n1", nil)
	o := f.create("ghost", core.PodSpec{NodeName: "n1", RestartPolicy: core.RestartNever,
		Containers: []core.Container{{Name: "c", Command: []string{"/no/such/binary"}}}})
	p := f.waitPod("ghost", "Failed", func(p *core.Pod) bool { return p.Status.Phase == core.PhaseFailed })
	cs := p.Status.ContainerStatuses["c"]
	if cs.State != "terminated" || cs.Reason != "StartError" || cs.ExitCode == nil || *cs.ExitCode != 127 {
		t.Fatalf("containerStatus = %+v", cs)
	}
	if !strings.Contains(f.logs(o.Metadata.UID, "c"), "failed to start") {
		t.Fatalf("启动失败的原因应写进容器日志: %q", f.logs(o.Metadata.UID, "c"))
	}
}

func TestEnvironmentAndExpansion(t *testing.T) {
	f := newFixture(t, "n1", nil)
	o := f.create("env", core.PodSpec{NodeName: "n1", RestartPolicy: core.RestartNever,
		Containers: []core.Container{{
			Name: "c", Env: map[string]string{"GREETING": "hi $(POD_NAME)", "POD_NAME": "overridden"},
			Command: []string{"/bin/echo", "$(GREETING)|$$(LITERAL)|$(UNDEFINED)|$(POD_NAMESPACE)"},
		}}})
	f.waitPod("env", "Succeeded", func(p *core.Pod) bool { return p.Status.Phase == core.PhaseSucceeded })
	// 用户定义的变量优先于内置变量；环境变量的值只用内置变量展开，所以 GREETING 里的 $(POD_NAME) 取的是内置值 env。
	if got := strings.TrimSpace(f.logs(o.Metadata.UID, "c")); got != "hi env|$(LITERAL)|$(UNDEFINED)|default" {
		t.Fatalf("got %q", got)
	}
}

func TestOnlyRunsPodsScheduledToThisNode(t *testing.T) {
	f := newFixture(t, "n1", nil)
	f.create("elsewhere", core.PodSpec{NodeName: "n2", Containers: []core.Container{{Name: "c", Command: sh("exec sleep 300")}}})
	f.create("unscheduled", core.PodSpec{Containers: []core.Container{{Name: "c", Command: sh("exec sleep 300")}}})
	f.create("mine", core.PodSpec{NodeName: "n1", Containers: []core.Container{{Name: "c", Command: sh("exec sleep 300")}}})
	f.waitReady("mine")
	never(t, 300*time.Millisecond, "启动了别的节点或未调度的 Pod", func() bool { return f.rt.total() != 1 })
	if p := f.pod("elsewhere"); p.Status.Phase != "" {
		t.Fatalf("别的节点的 Pod 不该被写状态: %+v", p.Status)
	}
}

func TestIrrelevantEventsDoNotRestartOrRewrite(t *testing.T) {
	f := newFixture(t, "n1", nil)
	f.create("steady", core.PodSpec{NodeName: "n1", Containers: []core.Container{{Name: "c", Command: sh("exec sleep 300")}}})
	f.waitReady("steady")
	time.Sleep(100 * time.Millisecond)
	before := f.k.Stats()
	for i := 0; i < 20; i++ { // 用户或别的控制器不停地改标签：每次都是一个 Modified 事件
		o, _ := f.e.Store.Get("pods", "default", "steady")
		o.Metadata.Labels = map[string]string{"n": strconv.Itoa(i)}
		if _, err := f.e.Store.Update("pods", o, ""); err != nil {
			t.Fatal(err)
		}
	}
	// 事件是异步送达的；负载高时可能很晚才到。给足时间观察"不该发生"的事，而不是睡一小会儿就下结论。
	never(t, time.Second, "事件导致了重新启动", func() bool { return f.k.Stats().Starts != before.Starts })
	after := f.k.Stats()
	if after.Starts != before.Starts || f.rt.count("default/steady/c") != 1 {
		t.Fatalf("事件不该导致重新启动: before=%+v after=%+v", before, after)
	}
	if after.StatusReads != before.StatusReads || after.StatusWrites != before.StatusWrites {
		t.Fatalf("没有状态变化就不该读写 status: before=%+v after=%+v", before, after)
	}
}

func TestKubeletKeepsSchedulersCondition(t *testing.T) {
	f := newFixture(t, "n1", nil)
	o := f.create("sched", core.PodSpec{NodeName: "n1", Containers: []core.Container{{Name: "c", Command: sh("exec sleep 300")}}})
	// 调度器在 kubelet 之前（或之间）写了自己的条件。
	cur, _ := f.e.Store.Get("pods", "default", "sched")
	var st core.PodStatus
	cur.DecodeStatus(&st)
	now := time.Now().UTC()
	st.Conditions = map[string]core.Condition{core.CondPodScheduled: {Status: "True", LastTransition: &now}}
	cur.SetStatus(st)
	f.e.Store.Update("pods", cur, "status")
	_ = o
	p := f.waitReady("sched")
	if p.Status.Conditions[core.CondPodScheduled].Status != "True" {
		t.Fatalf("PodScheduled 丢了: %+v", p.Status.Conditions)
	}
}

func alivePIDs(pids []int) int {
	n := 0
	for _, p := range pids {
		if alive(p) {
			n++
		}
	}
	return n
}

func TestDeletingAPodStopsProcessesAndRemovesIt(t *testing.T) {
	f := newFixture(t, "n1", nil)
	o := f.create("doomed", core.PodSpec{NodeName: "n1", Volumes: []string{"v"},
		Containers: []core.Container{{Name: "c", Command: sh("exec sleep 300"), Ports: []core.ContainerPort{{Name: "p", ContainerPort: 1}}}}})
	f.waitReady("doomed")
	pids := f.rt.pidsOf("default/doomed/c")
	dir := filepath.Join(f.root, "pods", o.Metadata.UID)
	if f.k.ports.InUse() != 1 {
		t.Fatalf("应占用 1 个端口: %d", f.k.ports.InUse())
	}
	if err := f.e.Client.Resource("pods").Delete(context.Background(), "default", "doomed"); err != nil {
		t.Fatal(err)
	}
	eventually(t, "Pod 对象被 kubelet 做最终删除", func() bool { return f.pod("doomed") == nil })
	eventually(t, "进程被杀掉", func() bool { return alivePIDs(pids) == 0 })
	eventually(t, "目录和端口被回收", func() bool {
		_, err := os.Stat(dir)
		return os.IsNotExist(err) && f.k.ports.InUse() == 0
	})
}

func TestObjectVanishingStopsItsProcesses(t *testing.T) {
	f := newFixture(t, "n1", nil)
	o := f.create("vanish", core.PodSpec{NodeName: "n1", Containers: []core.Container{{Name: "c", Command: sh("exec sleep 300")}}})
	f.waitReady("vanish")
	pids := f.rt.pidsOf("default/vanish/c")
	// 别人强制删除了对象（比如 GC，或者管理员 --force）：kubelet 不会再收到 deletionTimestamp。
	if err := f.e.Client.Resource("pods").ForceDelete(context.Background(), "default", "vanish", o.Metadata.UID); err != nil {
		t.Fatal(err)
	}
	eventually(t, "进程被杀掉", func() bool { return alivePIDs(pids) == 0 })
}

func TestRecreatedPodWithSameNameIsAFreshPod(t *testing.T) {
	f := newFixture(t, "n1", nil)
	old := f.create("again", core.PodSpec{NodeName: "n1", Containers: []core.Container{{Name: "c", Command: sh("echo old; exec sleep 300")}}})
	f.waitReady("again")
	oldPids := f.rt.pidsOf("default/again/c")
	f.e.Client.Resource("pods").ForceDelete(context.Background(), "default", "again", old.Metadata.UID)
	eventually(t, "旧对象消失", func() bool { return f.pod("again") == nil })
	fresh := f.create("again", core.PodSpec{NodeName: "n1", Containers: []core.Container{{Name: "c", Command: sh("echo new; exec sleep 300")}}})
	p := f.waitReady("again")
	if p.Meta.UID != fresh.Metadata.UID || p.Meta.UID == old.Metadata.UID {
		t.Fatal("应该是新对象")
	}
	eventually(t, "旧进程已死", func() bool { return alivePIDs(oldPids) == 0 })
	if !strings.Contains(f.logs(fresh.Metadata.UID, "c"), "new") {
		t.Fatalf("新 Pod 的日志: %q", f.logs(fresh.Metadata.UID, "c"))
	}
}

func TestFinishedPodIsNotResurrectedByALateEvent(t *testing.T) {
	f := newFixture(t, "n1", nil)
	o := f.create("late", core.PodSpec{NodeName: "n1", Containers: []core.Container{{Name: "c", Command: sh("exec sleep 300")}}})
	f.waitReady("late")
	if err := f.e.Client.Resource("pods").Delete(context.Background(), "default", "late"); err != nil {
		t.Fatal(err)
	}
	eventually(t, "Pod 被删除", func() bool { return f.pod("late") == nil })
	// informer 的 Delete 事件到达之前，旧的 Modified 事件可能晚到。模拟这个窗口：墓碑还在。
	f.k.mu.Lock()
	f.k.done[o.Metadata.UID] = true
	f.k.mu.Unlock()
	starts := f.rt.total()
	f.k.handle(o) // o 是创建时的旧版本
	never(t, 200*time.Millisecond, "已经收尾的 Pod 又被启动了", func() bool { return f.rt.total() != starts })
}
```

运行：

```bash
go vet ./kube/kubelet/ && go test -race -count=1 -v ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
…（前面省略 14 行）
--- PASS: TestRestartPolicies (0.67s)
    --- PASS: TestRestartPolicies/Never+成功 (0.17s)
    --- PASS: TestRestartPolicies/Never+失败 (0.16s)
    --- PASS: TestRestartPolicies/OnFailure+成功 (0.16s)
    --- PASS: TestRestartPolicies/OnFailure+失败 (0.06s)
    --- PASS: TestRestartPolicies/Always+成功 (0.06s)
    --- PASS: TestRestartPolicies/默认策略就是Always (0.06s)
=== RUN   TestStartFailureIsReportedLikeAnExit
    worker.go:289: kubelet: start default/ghost/c: fork/exec /no/such/binary: no such file or directory
--- PASS: TestStartFailureIsReportedLikeAnExit (0.01s)
=== RUN   TestEnvironmentAndExpansion
--- PASS: TestEnvironmentAndExpansion (0.01s)
=== RUN   TestOnlyRunsPodsScheduledToThisNode
--- PASS: TestOnlyRunsPodsScheduledToThisNode (0.31s)
=== RUN   TestIrrelevantEventsDoNotRestartOrRewrite
--- PASS: TestIrrelevantEventsDoNotRestartOrRewrite (1.11s)
=== RUN   TestKubeletKeepsSchedulersCondition
--- PASS: TestKubeletKeepsSchedulersCondition (0.01s)
=== RUN   TestDeletingAPodStopsProcessesAndRemovesIt
--- PASS: TestDeletingAPodStopsProcessesAndRemovesIt (0.02s)
=== RUN   TestObjectVanishingStopsItsProcesses
--- PASS: TestObjectVanishingStopsItsProcesses (0.02s)
=== RUN   TestRecreatedPodWithSameNameIsAFreshPod
--- PASS: TestRecreatedPodWithSameNameIsAFreshPod (0.01s)
=== RUN   TestFinishedPodIsNotResurrectedByALateEvent
--- PASS: TestFinishedPodIsNotResurrectedByALateEvent (0.22s)
=== RUN   TestPortsAreDistinctAndReleased
--- PASS: TestPortsAreDistinctAndReleased (0.00s)
=== RUN   TestPortsNeverHandedOutTwice
--- PASS: TestPortsNeverHandedOutTwice (0.00s)
=== RUN   TestPortsConcurrent
--- PASS: TestPortsConcurrent (0.00s)
=== RUN   TestPortsSkipOnesTheOSIsUsing
--- PASS: TestPortsSkipOnesTheOSIsUsing (0.00s)
=== RUN   TestExitCodeAndLog
--- PASS: TestExitCodeAndLog (0.00s)
=== RUN   TestKilledBySignalReports128PlusN
--- PASS: TestKilledBySignalReports128PlusN (0.00s)
=== RUN   TestSignalReachesWholeProcessGroup
--- PASS: TestSignalReachesWholeProcessGroup (0.02s)
=== RUN   TestContainerEndsWhenMainProcessExits
--- PASS: TestContainerEndsWhenMainProcessExits (0.01s)
=== RUN   TestEnvironmentIsIsolated
--- PASS: TestEnvironmentIsIsolated (0.00s)
=== RUN   TestStartErrors
--- PASS: TestStartErrors (0.00s)
=== RUN   TestStatusWriterKeepsOtherWritersFields
--- PASS: TestStatusWriterKeepsOtherWritersFields (0.00s)
=== RUN   TestStatusWriterSkipsNoOpWrites
--- PASS: TestStatusWriterSkipsNoOpWrites (0.00s)
=== RUN   TestStatusWriterRetriesOnConflict
--- PASS: TestStatusWriterRetriesOnConflict (0.00s)
=== RUN   TestStatusWriterRefusesReplacedOrMissingPod
--- PASS: TestStatusWriterRefusesReplacedOrMissingPod (0.00s)
=== RUN   TestExpand
--- PASS: TestExpand (0.00s)
=== RUN   TestEnvKey
--- PASS: TestEnvKey (0.00s)
PASS
ok  	example.com/miniosb/kube/kubelet	3.824s
```

运行：

```bash
go test -race -count=5 ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/kube/kubelet	15.069s
```

## 第 7 步：变异验证

每个保护机制都要证明"拿掉它，测试会变红"。脚本把源码拷到临时目录，用 `sed` 逐个植入 bug：

- 主进程退出后不清理同组残留进程 / 信号只发给主进程 / 容器继承 kubelet 的环境变量；
- 分配端口时不登记占用；
- 写 status 时不保留别人写的字段 / 没变化也照样写 / 冲突时不重试 / 不检查 UID；
- `OnFailure` 对成功退出也重启；
- 同一个 UID 的事件不复用 worker / 不过滤节点名 / 没变化也上报 / 收尾时不杀进程 / 不记墓碑。

只要有一个变异存活，说明有一条保护没有被测试覆盖——要么补测试，要么承认这条保护是多余的。

**新建 `demo/mutate-kubelet.sh`**

```bash
#!/usr/bin/env bash
# 变异测试：逐个拆掉 kubelet 的保护机制，确认对应的测试会变红。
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

try "主进程退出后不清理同组残留进程" runtime.go 's|^\tsyscall.Kill(-p.pid, syscall.SIGKILL)$|\t_ = 0|' 'TestContainerEndsWhenMainProcessExits'
try "信号只发给主进程而不是整个进程组" runtime.go 's|return syscall.Kill(-p.pid, sig)|return syscall.Kill(p.pid, sig)|' 'TestSignalReachesWholeProcessGroup'
try "容器继承 kubelet 的环境变量" runtime.go 's|cmd.Env = environ(spec.Env)|cmd.Env = append(os.Environ(), environ(spec.Env)...)|' 'TestEnvironmentIsIsolated'
try "分配端口时不登记占用" ports.go 's|a.byPort\[p\] = owner.*|_ = owner|' 'TestPortsNeverHandedOutTwice'
try "写 status 时不保留别人写的字段" status.go 's|^\t\tmutate(&after)$|\t\tafter = core.PodStatus{}\n\t\tmutate(\&after)|' 'TestStatusWriterKeepsOtherWritersFields|TestKubeletKeepsSchedulersCondition'
try "没有变化也照样写" status.go 's|if sameJSON(before, after) {|if false {|' 'TestStatusWriterSkipsNoOpWrites'
try "冲突时不重试" status.go 's|api.IsConflict(err) {|false {|' 'TestStatusWriterRetriesOnConflict'
try "不检查 Pod 的 UID" status.go 's|if uid != "" \&\& cur.Metadata.UID != uid {|if false {|' 'TestStatusWriterRefusesReplacedOrMissingPod'
try "重启策略 OnFailure 对成功退出也重启" worker.go 's|return c.exit.Code != 0$|return true|' 'TestRestartPolicies'
try "同一个 UID 的事件不复用 worker" kubelet.go 's|if w, ok := k.workers\[uid\]; ok {|if w, ok := k.workers[uid]; ok \&\& false {|' 'TestIrrelevantEventsDoNotRestartOrRewrite'
try "不过滤节点名" kubelet.go 's/err != nil || spec.NodeName != k.opt.NodeName/err != nil/' 'TestOnlyRunsPodsScheduledToThisNode'
try "没有变化也上报 status" worker.go 's|^\tif !w.dirty {$|\tif false {|' 'TestIrrelevantEventsDoNotRestartOrRewrite'
try "收尾时不杀进程" worker.go 's|^\tw.killAll()\n||; /^func (w \*podWorker) cleanup() {/,/^}/ s|^\tw.killAll()$|\t_ = 0|' 'TestDeletingAPodStopsProcessesAndRemovesIt|TestObjectVanishingStopsItsProcesses'
try "不记录已收尾的 UID" kubelet.go 's|if k.done\[uid\] {|if false {|' 'TestFinishedPodIsNotResurrectedByALateEvent'
exit $rc
```

运行：

```bash
bash demo/mutate-kubelet.sh
```

你应该看到（节选，时间/数字会略有出入）：

```
✓ 变异被抓住: 主进程退出后不清理同组残留进程
    --- FAIL: TestContainerEndsWhenMainProcessExits (5.26s)
✓ 变异被抓住: 信号只发给主进程而不是整个进程组
    --- FAIL: TestSignalReachesWholeProcessGroup (5.25s)
✓ 变异被抓住: 容器继承 kubelet 的环境变量
    --- FAIL: TestEnvironmentIsIsolated (0.01s)
✓ 变异被抓住: 分配端口时不登记占用
    --- FAIL: TestPortsNeverHandedOutTwice (0.00s)
✓ 变异被抓住: 写 status 时不保留别人写的字段
    --- FAIL: TestKubeletKeepsSchedulersCondition (0.01s)
✓ 变异被抓住: 没有变化也照样写
    --- FAIL: TestStatusWriterSkipsNoOpWrites (0.00s)
✓ 变异被抓住: 冲突时不重试
    --- FAIL: TestStatusWriterRetriesOnConflict (0.00s)
✓ 变异被抓住: 不检查 Pod 的 UID
    --- FAIL: TestStatusWriterRefusesReplacedOrMissingPod (0.00s)
✓ 变异被抓住: 重启策略 OnFailure 对成功退出也重启
    --- FAIL: TestRestartPolicies (5.50s)
✓ 变异被抓住: 同一个 UID 的事件不复用 worker
    --- FAIL: TestIrrelevantEventsDoNotRestartOrRewrite (5.00s)
✓ 变异被抓住: 不过滤节点名
    --- FAIL: TestOnlyRunsPodsScheduledToThisNode (0.03s)
✓ 变异被抓住: 没有变化也上报 status
    --- FAIL: TestIrrelevantEventsDoNotRestartOrRewrite (1.11s)
✓ 变异被抓住: 收尾时不杀进程
    --- FAIL: TestDeletingAPodStopsProcessesAndRemovesIt (5.02s)
✓ 变异被抓住: 不记录已收尾的 UID
    --- FAIL: TestFinishedPodIsNotResurrectedByALateEvent (0.02s)
```

## 这一课留下的缺口（后几课逐个补上）

诚实地列出现在**还不对**的地方，它们每一个都是真实 kubelet 的一个子系统：

1. **重启是固定延迟。** 一个一启动就崩溃的容器，每 100ms 重启一次——既烧 CPU，又把日志和 API 写满；而一个偶发失败的容器，又不会因为"稳定运行了很久"而恢复快速重启。需要**指数退避 + 稳定运行后重置**（CrashLoopBackOff）。→ O.16
2. **终止是 SIGKILL。** 沙箱里的工作负载没有机会保存状态、关闭连接。需要 **SIGTERM → 宽限期 → SIGKILL**，并且宽限期要从 `deletionTimestamp` 倒计时，而不是从 kubelet 看到事件的时刻算起。→ O.16
3. **"Ready"只是"所有容器都在运行"。** 进程在运行不等于服务可用——`execd` 启动要几百毫秒。需要就绪探针和存活探针。→ O.17
4. **没有节点注册和心跳。** 调度器不知道这个节点存在，节点挂了也没人发现。→ O.18
5. **kubelet 重启会丢掉对进程的掌控。** 现在的 kubelet 重启后会把所有 Pod 当作新的，重新启动一遍——旧进程变成孤儿，同一个 Pod 跑了两份，端口被占用。需要把进程的 pid 和启动时间持久化，重启后**接管**或**清理**。→ O.19

下一课先解决 1 和 2。

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 进程不放进独立进程组 | 停容器只杀了主进程，子进程泄漏；用进程组并整组发信号 |
| 状态写回覆盖别人写的字段 | 调度器写的 `PodScheduled` 被冲掉；只写自己拥有的字段，用合并补丁 |
| 容器环境继承宿主机环境 | 泄漏宿主机变量（含密钥）；环境要显式构造并隔离 |
| 端口分配没有占用记录 | 两个容器抢同一端口；分配要记录并在容器结束时释放 |
| init 容器没跑完就启动主容器 | 共享卷里还没有 execd；init 必须按序、成功后才启动主容器 |

## 思考题

1. （原理）为什么说 kubelet “状态说谎”是最危险的 bug？
2. （变形）init 容器失败会怎样？
3. （场景）Pod 被删除后宿主机上还有进程，你怎么查？

## 艾宾浩斯复习区

**次日**：不看代码，说出 Pod worker 的状态机主要阶段，以及什么叫“多写者安全”。
**第 4 天**：手写 `expandEnv(s, env)`，实现 `$(VAR)` 展开及 `$$(VAR)` 转义。

- 答案要点（先自己做，再看答案）
    1. 控制器完全依赖 status 做决策：说“Running”但进程已死，调度/GC/就绪都会基于错误事实行动，且问题表现在很远的地方。
    2. 按重启策略重试 init；主容器不会启动，Pod 停在 Init 阶段，status 里要如实反映。
    3. 检查删除路径是否对整个进程组发了信号并等待退出；检查 kubelet 是否在删除事件之前就已经丢失了对进程的引用（见 O.19 的重启认领）。

> ⚠️
>
> **需核对**：本课的“容器”是宿主机上的普通进程（没有镜像、没有隔离），只复刻 kubelet 的控制逻辑。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.14 Pod 模型、优雅删除与调度器](O.14-Pod-%E6%A8%A1%E5%9E%8B%E3%80%81%E4%BC%98%E9%9B%85%E5%88%A0%E9%99%A4%E4%B8%8E%E8%B0%83%E5%BA%A6%E5%99%A8.md)　｜　下一篇：[O.16 kubelet（中）：重启退避与优雅终止](O.16-kubelet%EF%BC%88%E4%B8%AD%EF%BC%89%EF%BC%9A%E9%87%8D%E5%90%AF%E9%80%80%E9%81%BF%E4%B8%8E%E4%BC%98%E9%9B%85%E7%BB%88%E6%AD%A2.md)
