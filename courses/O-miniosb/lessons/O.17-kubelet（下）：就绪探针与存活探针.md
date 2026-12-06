# O.17 kubelet（下）：就绪探针与存活探针

> 必修 ｜ 建议 120 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 120 分钟｜前置：O.15、O.16｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

**kubelet（下）**：就绪探针与存活探针。两者职责截然不同——就绪回答“现在能不能接流量”（失败只摘流量、不重启，初始为否），存活回答“这个进程还有救吗”（失败杀容器，交给重启策略与退避，初始为是）。本课做：`Gate`（把有噪声的探针结果折成稳定状态的纯状态机：阈值、连续性）、探针的数据模型与校验、TCP/HTTP/exec 三种处理器、把探针接进容器生命周期，并用假时钟 + 真进程 + 真 HTTP 服务测试。

## 为什么要有这一课（和你的工作的联系）

混淆就绪与存活，是线上雪崩的经典来源：把“依赖的数据库连不上”写进存活探针，数据库一抖所有实例被一起杀掉重启。对沙箱来说，就绪探针决定了 ingress 何时能把第一个请求送进 execd，是创建体验的一部分。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `17-o17`。
到上一课为止，kubelet 对"容器好不好"的全部认知是：**进程还在不在**。这在沙箱场景里远远不够：

- `execd` 进程启动后要几百毫秒才开始监听端口；这段时间里进程是"运行中"的，但沙箱**还不能用**。如果这时就把 Pod 标记为 Ready，ingress 会把第一个请求送进一个还没准备好的沙箱。
- 反过来，一个进程可能**活着但已经卡死**（死锁、被 OOM 压得动不了、依赖的东西丢了）。只看进程在不在，它永远是"健康"的。

Kubernetes 的答案是两种探针，职责截然不同，混淆它们是线上事故的常见来源：

|  | 就绪探针（readiness） | 存活探针（liveness） |
| --- | --- | --- |
| 回答的问题 | 现在**能不能接流量**？ | 这个进程**还有救吗**？ |
| 失败的后果 | 摘掉流量（`Ready=false`），**不重启** | **杀掉容器**，交给重启策略和退避 |
| 初始状态 | **否**（没证明过自己就不接流量） | **是**（没证明它坏就不杀） |
| 典型误用 | —— | 把"依赖的数据库连不上"写进存活探针：数据库一抖，所有实例被一起杀掉重启，雪上加霜 |

这一课的安排：

1. `Gate`：把有噪声的探针结果折成稳定状态的纯状态机（阈值、连续性）。
2. 探针的数据模型和校验（`core`）。
3. 三种探针处理器：TCP、HTTP、exec。
4. 把探针接进容器的生命周期：每次容器运行一组探针、结果落到 `Ready`、存活失败时 SIGTERM → 宽限期 → SIGKILL。
5. 用假时钟 + 真进程 + 真 HTTP 服务测试，再做变异验证。

## 第 1 步：Gate——把噪声折成稳定的状态

单次探针结果是有噪声的：一次 GC 停顿、一次瞬时丢包就能让一次检查失败。如果每次失败都立刻摘流量或者杀容器，系统会随噪声抖动。所以状态翻转需要**连续**多次同样的结果：

- 当前为否，**连续**成功 `successThreshold` 次 → 变为是；
- 当前为是，**连续**失败 `failureThreshold` 次 → 变为否；
- 方向相反的结果会把另一边的连续计数清零（"连续"二字的含义）。

它是一个不碰时间、不碰 I/O 的纯状态机，所以可以用一张表格测试把规则全部说清，包括"中间夹一次失败会清零"这种最容易写错的边界。

**新建 `kube/kubelet/gate.go`**

```go
package kubelet

// Gate 把一连串探针结果折成一个稳定的布尔状态。
//
// 单次探针结果是有噪声的：一次 GC 停顿、一次瞬时丢包都可能让一次检查失败。如果每次失败都立刻摘流量或者重启
// 容器，系统会随着噪声抖动。所以状态翻转需要"连续"多次同样的结果：
//
//   - 当前为否，连续成功 successThreshold 次 → 变为是；
//   - 当前为是，连续失败 failureThreshold 次 → 变为否；
//   - 方向相反的结果会把另一边的连续计数清零。
//
// 就绪探针的初始状态是"否"（没证明过自己，就不接流量），存活探针的初始状态是"是"（没证明它坏，就不杀）。
type Gate struct {
	State bool

	succ, fail           int
	successTh, failureTh int
}

// NewGate 创建一个 Gate。阈值小于 1 的按 1 处理。
func NewGate(initial bool, successTh, failureTh int) *Gate {
	return &Gate{State: initial, successTh: max(successTh, 1), failureTh: max(failureTh, 1)}
}

// Observe 记录一次探针结果，返回状态是否因此翻转。
func (g *Gate) Observe(ok bool) bool {
	if ok {
		g.succ, g.fail = g.succ+1, 0
	} else {
		g.fail, g.succ = g.fail+1, 0
	}
	switch {
	case !g.State && g.succ >= g.successTh:
		g.State = true
		return true
	case g.State && g.fail >= g.failureTh:
		g.State = false
		return true
	}
	return false
}
```

**新建 `kube/kubelet/gate_test.go`**

```go
package kubelet

import "testing"

func TestGate(t *testing.T) {
	type step struct {
		ok          bool
		wantState   bool
		wantChanged bool
	}
	cases := []struct {
		name           string
		initial        bool
		succTh, failTh int
		steps          []step
	}{
		{"就绪探针：没证明过自己就是否", false, 1, 3, []step{{false, false, false}, {false, false, false}}},
		{"就绪探针：一次成功就翻转", false, 1, 3, []step{{true, true, true}, {true, true, false}}},
		{"成功阈值 2：要连续两次", false, 2, 3, []step{{true, false, false}, {true, true, true}}},
		{"成功阈值 2：中间夹一次失败会清零", false, 2, 3, []step{{true, false, false}, {false, false, false}, {true, false, false}, {true, true, true}}},
		{"失败阈值 3：前两次失败不翻转", true, 1, 3, []step{{false, true, false}, {false, true, false}, {false, false, true}}},
		{"失败阈值 3：中间夹一次成功会清零", true, 1, 3, []step{{false, true, false}, {false, true, false}, {true, true, false}, {false, true, false}, {false, true, false}, {false, false, true}}},
		{"存活探针：初始为是", true, 1, 1, []step{{true, true, false}, {false, false, true}}},
		{"翻转之后可以再翻回来", true, 2, 2, []step{{false, true, false}, {false, false, true}, {true, false, false}, {true, true, true}}},
		{"阈值小于 1 按 1 处理", false, 0, 0, []step{{true, true, true}, {false, false, true}}},
	}
	for _, c := range cases {
		g := NewGate(c.initial, c.succTh, c.failTh)
		for i, s := range c.steps {
			changed := g.Observe(s.ok)
			if g.State != s.wantState || changed != s.wantChanged {
				t.Errorf("%s: 第 %d 步 Observe(%v): state=%v changed=%v，想要 state=%v changed=%v",
					c.name, i+1, s.ok, g.State, changed, s.wantState, s.wantChanged)
				break
			}
		}
	}
}
```

运行：

```bash
go vet ./kube/kubelet/ && go test -count=1 -v -run 'TestGate' ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestGate
--- PASS: TestGate (0.00s)
PASS
ok  	example.com/miniosb/kube/kubelet	0.005s
```

## 第 2 步：探针的数据模型与校验

`core.Probe` 在 O.14 里已经有了 TCP 和 HTTP 两种；这里补上 `Exec`——在容器的环境里运行一条命令，退出码 0 即通过（`execd` 的 bootstrap 脚本最适合这种：检查某个文件是否存在、某个 socket 是否可连）。

校验放在 apiserver 的 `Validate` 里，这样**非法的探针根本进不了系统**，kubelet 不用每次运行时再防御：

- 恰好一种处理方式（零个是笔误，两个是歧义）；
- TCP/HTTP 探针引用的端口名必须是**这个容器**声明过的；
- 数值不能为负；
- 存活探针的 `successThreshold` 只能是 1（存活探针是否"恢复"没有意义——它失败就杀，杀了就是新的一轮）；
- init 容器不支持探针（它们本来就是"跑完就算成功"）。

**修改 `kube/core/pod.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	HTTPGet            *HTTPGetAction `json:"httpGet,omitempty"`
	InitialDelayMillis
```

新：

```go
	HTTPGet            *HTTPGetAction `json:"httpGet,omitempty"`
	Exec               []string       `json:"exec,omitempty"` // 命令退出码 0 即通过；$(VAR) 会被展开
	InitialDelayMillis
```

旧：

```go
		names[c.Name] = true
		if len(c.Command) == 0 || c.Command[0] == "" {
```

新：

```go
		names[c.Name] = true
		if err := validateProbe(kind, c, "readinessProbe", c.ReadinessProbe); err != nil {
			return err
		}
		if err := validateProbe(kind, c, "livenessProbe", c.LivenessProbe); err != nil {
			return err
		}
		if len(c.Command) == 0 || c.Command[0] == "" {
```

旧：

```go
// ValidatePod 校验 Pod：
```

新：

```go
// validateProbe 校验探针：恰好一种处理方式；引用的端口必须是本容器声明过的；数值不能为负。
func validateProbe(kind string, c Container, field string, p *Probe) error {
	if p == nil {
		return nil
	}
	where := fmt.Sprintf("%s %q: %s", kind, c.Name, field)
	if kind == "initContainers" {
		return fmt.Errorf("%s: init containers do not support probes", where)
	}
	handlers, port := 0, ""
	if len(p.Exec) > 0 {
		handlers++
	}
	if p.HTTPGet != nil {
		handlers, port = handlers+1, p.HTTPGet.Port
	}
	if p.TCPPort != "" {
		handlers, port = handlers+1, p.TCPPort
	}
	if handlers != 1 {
		return fmt.Errorf("%s: must specify exactly one of exec, httpGet, tcpPort", where)
	}
	if port != "" {
		declared := false
		for _, cp := range c.Ports {
			declared = declared || cp.Name == port
		}
		if !declared {
			return fmt.Errorf("%s: refers to undeclared port %q", where, port)
		}
	}
	for _, n := range []struct {
		name string
		v    int
	}{
		{"initialDelayMillis", p.InitialDelayMillis}, {"periodMillis", p.PeriodMillis},
		{"timeoutMillis", p.TimeoutMillis}, {"failureThreshold", p.FailureThreshold},
		{"successThreshold", p.SuccessThreshold},
	} {
		if n.v < 0 {
			return fmt.Errorf("%s: %s must not be negative", where, n.name)
		}
	}
	if field == "livenessProbe" && p.SuccessThreshold > 1 {
		return fmt.Errorf("%s: successThreshold must be 1 for liveness probes", where)
	}
	return nil
}

// ValidatePod 校验 Pod：
```

**新建 `kube/core/probe_validate_test.go`**

```go
package core

import (
	"testing"

	"example.com/miniosb/internal/kubetest"
	"example.com/miniosb/kube/api"
)

func TestProbeValidation(t *testing.T) {
	e := kubetest.New(t, 0, PodResource)
	withPort := func(s *PodSpec) { s.Containers[0].Ports = []ContainerPort{{Name: "http", ContainerPort: 8080}} }
	bad := map[string]func(*PodSpec){
		"没有处理方式": func(s *PodSpec) { s.Containers[0].ReadinessProbe = &Probe{} },
		"同时有 exec 和 tcp": func(s *PodSpec) {
			withPort(s)
			s.Containers[0].ReadinessProbe = &Probe{Exec: []string{"true"}, TCPPort: "http"}
		},
		"tcp 探针引用了没声明的端口": func(s *PodSpec) {
			withPort(s)
			s.Containers[0].LivenessProbe = &Probe{TCPPort: "grpc"}
		},
		"http 探针引用了没声明的端口": func(s *PodSpec) {
			s.Containers[0].ReadinessProbe = &Probe{HTTPGet: &HTTPGetAction{Port: "http"}}
		},
		"周期为负": func(s *PodSpec) { s.Containers[0].ReadinessProbe = &Probe{Exec: []string{"true"}, PeriodMillis: -1} },
		"失败阈值为负": func(s *PodSpec) {
			s.Containers[0].LivenessProbe = &Probe{Exec: []string{"true"}, FailureThreshold: -1}
		},
		"存活探针的成功阈值只能是 1": func(s *PodSpec) {
			s.Containers[0].LivenessProbe = &Probe{Exec: []string{"true"}, SuccessThreshold: 2}
		},
		"init 容器不支持探针": func(s *PodSpec) {
			s.InitContainers = []Container{{Name: "i", Command: []string{"true"}, ReadinessProbe: &Probe{Exec: []string{"true"}}}}
		},
	}
	for name, m := range bad {
		if _, err := e.Store.Create("pods", podObj("p", m)); !api.IsInvalid(err) {
			t.Errorf("%s: 应被拒绝: %v", name, err)
		}
	}
	good := map[string]func(*PodSpec){
		"exec 就绪探针": func(s *PodSpec) { s.Containers[0].ReadinessProbe = &Probe{Exec: []string{"true"}} },
		"http 就绪 + tcp 存活": func(s *PodSpec) {
			withPort(s)
			s.Containers[0].ReadinessProbe = &Probe{HTTPGet: &HTTPGetAction{Port: "http", Path: "/healthz"}, SuccessThreshold: 2}
			s.Containers[0].LivenessProbe = &Probe{TCPPort: "http", FailureThreshold: 5}
		},
	}
	i := 0
	for name, m := range good {
		i++
		if _, err := e.Store.Create("pods", podObj("ok"+string(rune('a'+i)), m)); err != nil {
			t.Errorf("%s: 应被接受: %v", name, err)
		}
	}
}
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/core/ && go test -race -count=1 ./kube/core/
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/kube/core	1.027s
```

## 第 3 步：三种探针处理器

`runProbe(ctx, probe, target)` 执行**一次**探针，返回"是否通过 + 一句说明"。三种处理方式各有一个值得记住的细节：

- **TCP**：能建立连接即通过。最便宜，但只能证明"端口在监听"，不能证明"服务能处理请求"。
- **HTTP**：状态码在 `[200, 400)` 算通过。**不跟随重定向**——重定向本身说明服务在响应；如果跟随，一个 302 到外部站点的就绪检查，会把"外部站点是否健康"算成这个容器的健康。
- **exec**：用容器同样的环境变量运行命令。**超时必须杀掉整个进程组**：探针脚本如果后台启动了子进程（`sleep 30 &`），只杀 shell 会留下孤儿。（真实的 exec 探针是在容器的命名空间里执行的；我们没有命名空间，只能在宿主机上以同样的环境运行——又一处诚实的简化。）

超时用的是真实的 `context.WithTimeout`，**不**走可注入的时钟：超时是对 I/O 的截止时间，不是调度。

**新建 `kube/kubelet/prober.go`**

```go
package kubelet

import (
	"context"
	"fmt"
	"net"
	"net/http"
	"os/exec"
	"strconv"
	"syscall"
	"time"

	"example.com/miniosb/kube/core"
)

// probeTarget 是执行探针所需要的、关于被探测容器的事实。
type probeTarget struct {
	HostIP string
	Ports  map[string]int    // 端口名 -> 宿主机端口
	Env    map[string]string // exec 探针和容器看到同样的环境变量
	Dir    string
}

const (
	defaultProbePeriod  = time.Second
	defaultProbeTimeout = time.Second
	defaultFailureTh    = 3
)

func ms(n int, def time.Duration) time.Duration {
	if n <= 0 {
		return def
	}
	return time.Duration(n) * time.Millisecond
}

// runProbe 执行一次探针，返回是否通过和一句说明。超时是真实的 I/O 截止时间，不走可注入的时钟。
func runProbe(ctx context.Context, p *core.Probe, t probeTarget) (bool, string) {
	ctx, cancel := context.WithTimeout(ctx, ms(p.TimeoutMillis, defaultProbeTimeout))
	defer cancel()
	switch {
	case len(p.Exec) > 0:
		return probeExec(ctx, p.Exec, t)
	case p.HTTPGet != nil:
		return probeHTTP(ctx, p.HTTPGet, t)
	case p.TCPPort != "":
		return probeTCP(ctx, p.TCPPort, t)
	}
	return false, "probe has no handler"
}

func (t probeTarget) addr(portName string) (string, error) {
	port, ok := t.Ports[portName]
	if !ok {
		return "", fmt.Errorf("unknown port %q", portName)
	}
	return net.JoinHostPort(t.HostIP, strconv.Itoa(port)), nil
}

func probeTCP(ctx context.Context, portName string, t probeTarget) (bool, string) {
	addr, err := t.addr(portName)
	if err != nil {
		return false, err.Error()
	}
	conn, err := (&net.Dialer{}).DialContext(ctx, "tcp", addr)
	if err != nil {
		return false, err.Error()
	}
	conn.Close()
	return true, ""
}

// probeHTTP：状态码在 [200,400) 算通过。不跟随重定向——重定向本身就说明服务在响应；
// 如果跟随，一个 302 到外部站点的就绪检查会把"外部站点是否健康"算成容器的健康。
func probeHTTP(ctx context.Context, g *core.HTTPGetAction, t probeTarget) (bool, string) {
	addr, err := t.addr(g.Port)
	if err != nil {
		return false, err.Error()
	}
	path := g.Path
	if path == "" {
		path = "/"
	}
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, "http://"+addr+path, nil)
	if err != nil {
		return false, err.Error()
	}
	cl := &http.Client{CheckRedirect: func(*http.Request, []*http.Request) error { return http.ErrUseLastResponse }}
	resp, err := cl.Do(req)
	if err != nil {
		return false, err.Error()
	}
	resp.Body.Close()
	if resp.StatusCode < 200 || resp.StatusCode >= 400 {
		return false, "HTTP " + resp.Status
	}
	return true, ""
}

// probeExec 在容器的环境里运行一条命令，退出码 0 算通过。超时要杀掉整个进程组：
// 探针脚本如果后台启动了子进程（sleep 30 &），只杀 shell 会把它们留成孤儿。
// 真实的 exec 探针是在容器内部（它的命名空间里）执行的；我们没有命名空间，在宿主机上以同样的环境运行。
func probeExec(ctx context.Context, argv []string, t probeTarget) (bool, string) {
	args := make([]string, len(argv))
	for i, a := range argv {
		args[i] = Expand(a, t.Env)
	}
	cmd := exec.CommandContext(ctx, args[0], args[1:]...)
	cmd.Env = environ(t.Env)
	cmd.Dir = t.Dir
	cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true}
	cmd.Cancel = func() error { return syscall.Kill(-cmd.Process.Pid, syscall.SIGKILL) }
	if err := cmd.Run(); err != nil {
		if ctx.Err() != nil {
			return false, "timed out"
		}
		return false, err.Error()
	}
	return true, ""
}
```

**新建 `kube/kubelet/prober_test.go`**

```go
package kubelet

import (
	"context"
	"net"
	"net/http"
	"net/http/httptest"
	"os"
	"path/filepath"
	"strconv"
	"strings"
	"testing"
	"time"

	"example.com/miniosb/kube/core"
)

func portOf(t *testing.T, addr string) int {
	t.Helper()
	_, p, err := net.SplitHostPort(addr)
	if err != nil {
		t.Fatal(err)
	}
	n, _ := strconv.Atoi(p)
	return n
}

func TestTCPProbe(t *testing.T) {
	ln, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		t.Fatal(err)
	}
	tgt := probeTarget{HostIP: "127.0.0.1", Ports: map[string]int{"p": portOf(t, ln.Addr().String())}}
	p := &core.Probe{TCPPort: "p", TimeoutMillis: 500}
	if ok, msg := runProbe(context.Background(), p, tgt); !ok {
		t.Fatalf("端口在监听，探针应通过: %s", msg)
	}
	ln.Close()
	if ok, _ := runProbe(context.Background(), p, tgt); ok {
		t.Fatal("端口已关闭，探针应失败")
	}
	if ok, msg := runProbe(context.Background(), &core.Probe{TCPPort: "nope"}, tgt); ok || !strings.Contains(msg, "unknown port") {
		t.Fatalf("未知端口名: %v %q", ok, msg)
	}
}

func TestHTTPProbeStatusCodes(t *testing.T) {
	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		switch r.URL.Path {
		case "/ok":
		case "/redirect":
			http.Redirect(w, r, "/boom", http.StatusFound)
		case "/slow":
			time.Sleep(2 * time.Second)
		default:
			http.Error(w, "boom", http.StatusInternalServerError)
		}
	}))
	defer srv.Close()
	tgt := probeTarget{HostIP: "127.0.0.1", Ports: map[string]int{"http": portOf(t, strings.TrimPrefix(srv.URL, "http://"))}}
	cases := []struct {
		path string
		want bool
	}{
		{"/ok", true},
		{"/redirect", true}, // 3xx 算通过，且不跟随（跟随的话会落到 /boom 的 500）
		{"/boom", false},
		{"", false}, // 空路径是 "/"，handler 对它返回 500
	}
	for _, c := range cases {
		p := &core.Probe{HTTPGet: &core.HTTPGetAction{Port: "http", Path: c.path}, TimeoutMillis: 500}
		if ok, msg := runProbe(context.Background(), p, tgt); ok != c.want {
			t.Errorf("GET %q: got %v (%s)，想要 %v", c.path, ok, msg, c.want)
		}
	}
	// 超时：服务 2 秒才响应，探针 300ms 就应该放弃。
	start := time.Now()
	p := &core.Probe{HTTPGet: &core.HTTPGetAction{Port: "http", Path: "/slow"}, TimeoutMillis: 300}
	if ok, _ := runProbe(context.Background(), p, tgt); ok {
		t.Fatal("超时的探针应失败")
	}
	if d := time.Since(start); d > 1500*time.Millisecond {
		t.Fatalf("超时没有生效: %v", d)
	}
}

func TestExecProbe(t *testing.T) {
	tgt := probeTarget{Env: map[string]string{"WANT": "yes"}, Dir: t.TempDir()}
	run := func(script string, timeout int) (bool, string) {
		return runProbe(context.Background(), &core.Probe{Exec: sh(script), TimeoutMillis: timeout}, tgt)
	}
	if ok, msg := run("exit 0", 1000); !ok {
		t.Fatalf("退出码 0 应通过: %s", msg)
	}
	if ok, _ := run("exit 3", 1000); ok {
		t.Fatal("退出码非 0 应失败")
	}
	if ok, msg := run(`test "$WANT" = yes`, 1000); !ok {
		t.Fatalf("探针应看到容器的环境变量: %s", msg)
	}
	if ok, msg := run(`test "$(VOLUME_X)" != ""`, 1000); ok {
		t.Fatalf("$(VAR) 里没有定义的变量原样保留，所以这里应失败: %s", msg)
	}
}

func TestExecProbeTimeoutKillsTheWholeProcessGroup(t *testing.T) {
	dir := t.TempDir()
	pidfile := filepath.Join(dir, "pid")
	start := time.Now()
	ok, msg := runProbe(context.Background(),
		&core.Probe{Exec: sh("sleep 30 & echo $! > " + pidfile + "; wait"), TimeoutMillis: 300}, probeTarget{Dir: dir})
	if ok || msg != "timed out" {
		t.Fatalf("应超时: %v %q", ok, msg)
	}
	if d := time.Since(start); d > 2*time.Second {
		t.Fatalf("超时之后应立刻返回: %v", d)
	}
	b, err := os.ReadFile(pidfile)
	if err != nil {
		t.Fatal(err)
	}
	pid, _ := strconv.Atoi(strings.TrimSpace(string(b)))
	eventually(t, "后台子进程也被杀掉", func() bool { return !alive(pid) })
}
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/core/ ./kube/kubelet/ && go test -race -count=1 -v -run 'TestTCPProbe|TestHTTPProbe|TestExecProbe' ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestTCPProbe
--- PASS: TestTCPProbe (0.00s)
=== RUN   TestHTTPProbeStatusCodes
--- PASS: TestHTTPProbeStatusCodes (2.00s)
=== RUN   TestExecProbe
--- PASS: TestExecProbe (0.01s)
=== RUN   TestExecProbeTimeoutKillsTheWholeProcessGroup
--- PASS: TestExecProbeTimeoutKillsTheWholeProcessGroup (0.30s)
PASS
ok  	example.com/miniosb/kube/kubelet	3.350s
```

三种处理器各自能工作了，但还没有任何东西调用 `runProbe`。下一步把它们接进容器的生命周期。

## 第 4 步：把探针接进容器生命周期

核心结构是 `probeSet`：**一次容器运行对应一组探针**。容器每重启一次就换一个新的 `probeSet`，旧的被取消、新的从零开始。这样上一次运行遗留的失败计数、"已就绪"的结论，都不会带到新进程身上——这是探针实现里最容易出错的地方之一。

每个探针是一个独立的 goroutine（`probeLoop`）：等初始延迟 → 探一次 → 把结果喂给 `Gate` → 等一个周期 → 重复。关键点：

1. **所有等待都走 kubelet 的 `Clock`**。测试里换成假时钟，`Advance(1s)` 就恰好触发下一次探针——"第几次探针发生在什么时候"完全由测试掌控，不需要 `sleep`。
2. **被取消的探针结果直接丢弃。** 容器退出时，正在进行的探针会因为 context 被取消而"失败"，这不是探针失败，不能喂给 `Gate`——否则一个正常退出的容器会留下一条假的"存活探针失败"。
3. **探针 goroutine 只写两个原子变量**（`ready`、`liveFailed`），然后 `notify` 唤醒 worker。**所有决定都在 worker goroutine 里做**（`checkProbes`），不在探针 goroutine 里——这样"杀容器"和"启动、重启、终止"仍然被同一个 goroutine 串行化，不会互相踩。

`checkProbes` 在每次 `sync` 里把结论落实成动作：就绪状态变了 → 标脏让 `report` 写回；存活失败 → **SIGTERM，等宽限期，还不退出就 SIGKILL**（和上一课的 Pod 删除用同一套礼貌流程，宽限期也用同一个 `terminationGracePeriodSeconds`）。容器退出之后的事就和任何一次崩溃一样：重启策略 + 退避。被存活探针杀掉的容器，`lastState.reason` 是 `LivenessProbeFailed`，排查时能和"自己崩了"区分开。

Pod 的 `Ready` 现在的定义是：**所有主容器都在运行，并且各自的就绪探针（如果有）通过**。没有就绪探针的容器，一启动就算就绪——和之前的行为一致。

下面的补丁把这些接进 `worker.go`：

**修改 `kube/kubelet/worker.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	delay time.Duration
	last  *core.ContainerState
}
```

新：

```go
	delay time.Duration
	last  *core.ContainerState

	// 探针：每次运行一个 probeSet；readyReported 是已经让 report 看到的就绪结论；
	// 存活探针失败时记下被杀的原因和 SIGKILL 的期限。
	probes        *probeSet
	readyReported bool
	killReason    string
	killAt        time.Time
}
```

旧：

```go
	k             *Kubelet
	uid, ns, name string
	spec          core.PodSpec

```

新：

```go
	k             *Kubelet
	uid, ns, name string
	spec          core.PodSpec
	ctx           context.Context // worker 的生命周期；探针 goroutine 从它派生

```

旧：

```go
func (w *podWorker) run(ctx context.Context) bool {
	for {
```

新：

```go
func (w *podWorker) run(ctx context.Context) bool {
	w.ctx = ctx
	for {
```

旧：

```go
	w.prepare()
	w.advance()
	w.report(ctx)
```

新：

```go
	w.prepare()
	w.advance()
	w.checkProbes()
	w.report(ctx)
```

旧：

```go
	c.proc, c.exit, c.startErr = p, nil, false
	c.started = now

```

新：

```go
	c.proc, c.exit, c.startErr = p, nil, false
	c.started = now
	c.killReason, c.killAt, c.readyReported = "", time.Time{}, false
	c.probes = w.startProbes(c, probeTarget{HostIP: w.k.opt.HostIP, Ports: w.ports, Env: env, Dir: dir})

```

旧：

```go
			c.exit, c.finished = &st, w.k.clock.Now()
			w.dirty = true
```

新：

```go
			c.exit, c.finished = &st, w.k.clock.Now()
			c.stopProbes() // 容器没了，探针也没有意义了
			w.dirty = true
```

旧：

```go
func (w *podWorker) killAll() {
	for _, c := range w.all() {
		if c.proc != nil && c.exit == nil {
			c.proc.Signal(syscall.SIGKILL)
```

新：

```go
func (w *podWorker) killAll() {
	for _, c := range w.all() {
		c.stopProbes()
		if c.proc != nil && c.exit == nil {
			c.proc.Signal(syscall.SIGKILL)
```

旧：

```go
		w.terminating, w.dirty = true, true // 从此刻起 Ready=false，也不会再有重启

```

新：

```go
		w.terminating, w.dirty = true, true // 从此刻起 Ready=false，也不会再有重启
		for _, c := range w.all() {
			c.stopProbes() // 正在关闭的容器不需要再被探测，更不能被存活探针"补刀"
		}

```

旧：

```go
	} else if code != 0 {
		reason = "Error"
	}
	st := core.ContainerState{State: "terminated", Reason: reason
```

新：

```go
	} else if c.killReason != "" {
		reason = c.killReason // 被存活探针杀掉的，原因比退出码更说明问题
	} else if code != 0 {
		reason = "Error"
	}
	st := core.ContainerState{State: "terminated", Reason: reason
```

旧：

```go
		st.Ready = main && !w.terminating

```

新：

```go
		st.Ready = main && !w.terminating && c.probeReady()

```

旧：

```go
	allRunning := len(w.mains) > 0

```

新：

```go
	allReady := len(w.mains) > 0

```

旧：

```go
		if st.State != "running" {
			allRunning = false
		}
```

新：

```go
		if !st.Ready { // 就绪 = 正在运行，并且就绪探针（如果有）通过了
			allReady = false
		}
```

旧：

```go
	v.ready = v.phase == core.PhaseRunning && allRunning && !w.terminating
```

新：

```go
	v.ready = v.phase == core.PhaseRunning && allReady
```

**新建 `kube/kubelet/probes.go`**

```go
package kubelet

import (
	"context"
	"sync/atomic"
	"syscall"
	"time"

	"example.com/miniosb/kube/core"
)

// probeSet 是一次容器运行的全部探针。容器每重启一次就换一个新的 probeSet——
// 旧的被取消，新的从零开始，所以上一次运行遗留的失败计数、"已就绪"的结论都不会带到新进程身上。
type probeSet struct {
	cancel context.CancelFunc
	// 以下两个由探针 goroutine 写、worker goroutine 读，所以用原子变量。
	ready      atomic.Bool // 就绪探针的结论；没有就绪探针时恒为 true
	liveFailed atomic.Bool // 存活探针判定失败（粘性：这次运行里不会再变回 false）
}

// startProbes 为刚启动的容器起探针 goroutine。
func (w *podWorker) startProbes(c *ctr, t probeTarget) *probeSet {
	ctx, cancel := context.WithCancel(w.ctx)
	ps := &probeSet{cancel: cancel}
	rp, lp := c.spec.ReadinessProbe, c.spec.LivenessProbe
	ps.ready.Store(rp == nil)
	name := w.ns + "/" + w.name + "/" + c.spec.Name
	if rp != nil {
		g := NewGate(false, rp.SuccessThreshold, thOr(rp.FailureThreshold))
		go w.k.probeLoop(ctx, name+" readiness", rp, t, g, ps.ready.Store, w.notify)
	}
	if lp != nil {
		g := NewGate(true, 1, thOr(lp.FailureThreshold)) // 存活探针的成功阈值固定为 1
		go w.k.probeLoop(ctx, name+" liveness", lp, t, g, func(alive bool) {
			if !alive {
				ps.liveFailed.Store(true)
			}
		}, w.notify)
	}
	return ps
}

func thOr(n int) int {
	if n <= 0 {
		return defaultFailureTh
	}
	return n
}

// probeLoop 是一个探针的主循环：等初始延迟 → 探一次 → 把结果喂给 Gate → 等一个周期 → 重复。
// 所有等待都走 kubelet 的 Clock，所以测试里用假时钟一步一步推进，就能精确控制"第几次探针发生在什么时候"。
func (k *Kubelet) probeLoop(ctx context.Context, name string, p *core.Probe, t probeTarget, g *Gate, set func(bool), notify func()) {
	if !k.sleep(ctx, ms(p.InitialDelayMillis, 0)) {
		return
	}
	for {
		ok, msg := runProbe(ctx, p, t)
		if ctx.Err() != nil {
			return // 容器已经结束或 kubelet 在停：被取消的探针不是"探针失败"，结果直接丢弃
		}
		if g.Observe(ok) {
			k.opt.Logf("kubelet: %s probe -> %v (%s)", name, g.State, msg)
			set(g.State)
			notify()
		}
		if !k.sleep(ctx, ms(p.PeriodMillis, defaultProbePeriod)) {
			return
		}
	}
}

// sleep 等待 d（按 kubelet 的时钟），ctx 结束时提前返回 false。
func (k *Kubelet) sleep(ctx context.Context, d time.Duration) bool {
	if d <= 0 {
		return ctx.Err() == nil
	}
	fired := make(chan struct{})
	stop := k.clock.AfterFunc(d, func() { close(fired) })
	select {
	case <-fired:
		return true
	case <-ctx.Done():
		stop()
		return false
	}
}

func (c *ctr) stopProbes() {
	if c.probes != nil {
		c.probes.cancel()
	}
}

func (c *ctr) probeReady() bool { return c.probes == nil || c.probes.ready.Load() }

// graceFor 是杀一个容器时愿意等它自己退出多久：Pod 的终止宽限期。
func (w *podWorker) graceFor() time.Duration {
	if g := w.spec.TerminationGracePeriodSeconds; g != nil {
		return time.Duration(*g) * time.Second
	}
	return core.DefaultGracePeriodSeconds * time.Second
}

// checkProbes 在每次 sync 里把探针的结论落实成动作：
//   - 就绪状态变了 → 标脏，让 report 把 Ready 写回 API；
//   - 存活探针判定失败 → 先 SIGTERM，宽限期后还没退出就 SIGKILL。容器退出之后的事交给重启策略和退避，
//     和任何一次崩溃一样；终止原因记在 lastState 里，排查时能区分"自己崩了"和"被存活探针杀了"。
func (w *podWorker) checkProbes() {
	now := w.k.clock.Now()
	for _, c := range w.mains {
		if c.proc == nil || c.exit != nil || c.probes == nil {
			continue
		}
		if r := c.probes.ready.Load(); r != c.readyReported {
			c.readyReported, w.dirty = r, true
		}
		if c.probes.liveFailed.Load() && c.killAt.IsZero() {
			c.killReason, c.killAt = "LivenessProbeFailed", now.Add(w.graceFor())
			_ = c.proc.Signal(syscall.SIGTERM)
			w.wakeAt(w.graceFor())
		}
		if !c.killAt.IsZero() && !now.Before(c.killAt) {
			_ = c.proc.Signal(syscall.SIGKILL)
		}
	}
}
```

运行：

```bash
gofmt -l kube/ ; go vet ./kube/... && echo vet-ok
```

你应该看到（节选，时间/数字会略有出入）：

```
vet-ok
```

运行：

```bash
go test -race -count=1 ./kube/core/ ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/kube/core	1.034s
ok  	example.com/miniosb/kube/kubelet	12.075s
```

## 第 5 步：测试探针的每一条承诺

测试夹具 `probeLab` 用了一个小技巧：exec 探针每执行一次就往日志文件里追加一行，再检查一个"开关文件"。于是测试可以**精确数出探针跑了几次**（`runs()`），也可以用"创建/删除开关文件"控制探针通过与否。`tick(d)` 把假时钟推进一个周期，并等到探针真的又执行了一次。

`tick` 里有个**用假时钟测并发代码必然会遇到的竞态**：探针 goroutine 要在「探完、处理完结果」之后才为下一个周期登记定时器。测试如果在它登记之前就 `Advance`，这次推进会落空——定时器登记在推进**之后**的时间点上，于是探针永远等不到。我的第一版 `tick` 就是这样偶发超时的（在 `-race -count=3` 的压力下才暴露）。修法是循环：没看到日志多出一行，就再推进一次；落空的推进不会触发任何探针，所以不会多探。`TestInitialDelayIsHonored` 里同样的问题用 `Pending() >= 1` 解决——先等探针 goroutine 把定时器登记好。

| 测试 | 证明什么 |
| --- | --- |
| `TestReadinessGatesReadyWithThresholds` | 容器已经在运行但就绪探针没通过 → Pod 不就绪；成功阈值 2：成功一次**不够**；失败阈值 3：失败两次**仍然就绪**，第三次才摘；摘流量**不重启**；恢复后再次就绪 |
| `TestLivenessFailureKillsAndTheContainerRestarts` | 失败不到阈值不杀；第 3 次失败 → SIGTERM（退出码 143）→ 退避；`lastState.reason = LivenessProbeFailed`；退避结束后重启，**新的运行从零开始**（不会一出生就被杀），并且**再次变坏时还能再被杀**（上一次"已经杀过"的记录不会带过来） |
| `TestLivenessKillEscalatesToSIGKILLAfterTheGracePeriod` | 进程忽略 SIGTERM：宽限期 2 秒内不死，到期被 SIGKILL（137） |
| `TestProbesStopWhenTheContainerExits` | 容器退出后，推进 5 个周期，探针一次都没有再执行 |
| `TestInitialDelayIsHonored` | 初始延迟 5 秒：4.9 秒时一次都没探测，5 秒时第一次 |
| `TestHTTPAndTCPProbesAgainstARealServer` | 真实的 `python3 -m http.server`：服务起来之前不就绪、起来之后就绪；TCP 存活探针不杀健康的服务（需要 python3，没有就跳过） |

最后一个测试里有个值得记住的细节：存活探针必须设 `InitialDelayMillis`。我第一次写这个测试时没设，服务要 0.5 秒才起来，而假时钟推进得比真实时间快，存活探针在服务起来之前就连续失败了三次——**把慢启动的服务杀了**。这正是现实里存活探针最常见的误用，所以保留在测试里当注释。

**新建 `kube/kubelet/probes_test.go`**

```go
package kubelet

import (
	"os"
	"os/exec"
	"path/filepath"
	"strings"
	"testing"
	"time"

	"example.com/miniosb/kube/core"
	"example.com/miniosb/kube/workqueue"
)

// probeLab 是探针测试的小实验台：一个"开关文件"决定 exec 探针通过与否，
// 一个"日志文件"每执行一次探针就多一行，测试靠它精确数出探针跑了几次。
type probeLab struct {
	t         *testing.T
	f         *fixture
	clk       *workqueue.FakeClock
	flag, log string
}

func newProbeLab(t *testing.T, b BackoffPolicy) *probeLab {
	f, clk := fakeClockFixture(t, b)
	dir := t.TempDir()
	return &probeLab{t: t, f: f, clk: clk, flag: filepath.Join(dir, "healthy"), log: filepath.Join(dir, "runs")}
}

// probe 返回一个 exec 探针：每次执行先记一行日志，再检查开关文件。
func (l *probeLab) probe(p core.Probe) *core.Probe {
	p.Exec = sh(`echo x >> ` + l.log + `; test -e ` + l.flag)
	return &p
}

func (l *probeLab) set(healthy bool) {
	l.t.Helper()
	if healthy {
		if err := os.WriteFile(l.flag, nil, 0o644); err != nil {
			l.t.Fatal(err)
		}
	} else {
		os.Remove(l.flag)
	}
}

func (l *probeLab) runs() int {
	b, _ := os.ReadFile(l.log)
	return strings.Count(string(b), "x")
}

// tick 让探针恰好再执行一次：推进假时钟，等到日志里多出一行。
//
// 为什么是循环：探针 goroutine 在"探完、处理完结果"之后才会为下一个周期登记定时器。如果测试在
// 它登记之前就推进了时钟，这次推进会落空（定时器登记在推进之后的时间点上）。所以没看到新的一行就再推进一次。
// 落空的推进不会触发任何探针，所以不会多探；代价只是假时钟多走了一点，对按周期计的测试无影响。
func (l *probeLab) tick(d time.Duration) {
	l.t.Helper()
	want := l.runs() + 1
	deadline := time.Now().Add(5 * time.Second)
	for l.runs() < want {
		if time.Now().After(deadline) {
			l.t.Fatal("推进假时钟之后探针一直没有再执行")
		}
		l.clk.Advance(d)
		time.Sleep(20 * time.Millisecond) // 给真实的探针 I/O 留出时间
	}
}

func (l *probeLab) ctrStatus(pod, ctr string) core.ContainerStatus {
	if p := l.f.pod(pod); p != nil {
		return p.Status.ContainerStatuses[ctr]
	}
	return core.ContainerStatus{}
}

func TestReadinessGatesReadyWithThresholds(t *testing.T) {
	l := newProbeLab(t, BackoffPolicy{Base: 10 * time.Second})
	l.f.create("web", core.PodSpec{NodeName: "n1", Containers: []core.Container{{
		Name: "app", Command: sh("exec sleep 300"),
		ReadinessProbe: l.probe(core.Probe{SuccessThreshold: 2, FailureThreshold: 3}),
	}}})
	s := time.Second
	// 容器在运行，但还没证明过自己：第一次探针立即执行（失败），Pod 不就绪。
	l.f.waitPod("web", "容器运行但不就绪", func(p *core.Pod) bool {
		cs := p.Status.ContainerStatuses["app"]
		return cs.State == "running" && !cs.Ready && p.Status.Phase == core.PhaseRunning
	})
	eventually(t, "第一次探针执行", func() bool { return l.runs() == 1 })
	if l.f.pod("web").Status.Ready() {
		t.Fatal("就绪探针还没通过，Pod 不该就绪")
	}

	l.set(true)
	l.tick(s) // 连续成功第 1 次：阈值是 2，还不够
	never(t, 150*time.Millisecond, "只成功一次就就绪了", func() bool { return l.f.pod("web").Status.Ready() })
	l.tick(s) // 第 2 次
	l.f.waitReady("web")

	l.set(false)
	l.tick(s)
	l.tick(s) // 连续失败 2 次：阈值是 3，仍然就绪
	never(t, 150*time.Millisecond, "失败不到阈值就不就绪了", func() bool { return !l.f.pod("web").Status.Ready() })
	l.tick(s) // 第 3 次
	l.f.waitPod("web", "不再就绪", func(p *core.Pod) bool { return !p.Status.Ready() })

	// 就绪探针失败只摘流量，不重启：容器还是同一个进程。
	cs := l.ctrStatus("web", "app")
	if cs.State != "running" || cs.RestartCount != 0 || l.f.rt.count("default/web/app") != 1 {
		t.Fatalf("就绪探针失败不该重启容器: %+v", cs)
	}

	l.set(true)
	l.tick(s)
	l.tick(s)
	l.f.waitReady("web")
}

func TestLivenessFailureKillsAndTheContainerRestarts(t *testing.T) {
	l := newProbeLab(t, BackoffPolicy{Base: 10 * time.Second})
	l.set(true)
	l.f.create("live", core.PodSpec{NodeName: "n1", Containers: []core.Container{{
		Name: "app", Command: sh("exec sleep 300"), LivenessProbe: l.probe(core.Probe{FailureThreshold: 3}),
	}}})
	l.f.waitReady("live")
	eventually(t, "第一次探针通过", func() bool { return l.runs() == 1 })

	l.set(false)
	l.tick(time.Second)
	l.tick(time.Second)
	never(t, 200*time.Millisecond, "失败不到阈值就被杀了", func() bool { return l.ctrStatus("live", "app").State != "running" })
	l.tick(time.Second) // 第 3 次失败

	// SIGTERM 杀掉 sleep → 退出码 143；重启之前进入退避，lastState 说明是谁杀的。
	p := waitCrashLoop(l.f, "live", "app", 0)
	ls := p.Status.ContainerStatuses["app"].LastState
	if ls == nil || ls.Reason != "LivenessProbeFailed" || ls.ExitCode == nil || *ls.ExitCode != 143 {
		t.Fatalf("lastState 应记录被存活探针杀掉: %+v", ls)
	}

	l.set(true)
	l.clk.Advance(10 * time.Second) // 退避结束
	l.f.waitPod("live", "重启之后重新就绪", func(p *core.Pod) bool {
		cs := p.Status.ContainerStatuses["app"]
		return cs.State == "running" && cs.RestartCount == 1 && cs.Ready
	})
	// 新的运行从零开始：上一次运行留下的失败计数不能让它一出生就被杀。
	for i := 0; i < 5; i++ {
		l.tick(time.Second)
	}
	never(t, 200*time.Millisecond, "新的运行被误杀", func() bool { return l.f.rt.count("default/live/app") != 2 })

	// 新的运行再次变坏，必须能再次被杀：上一次"已经杀过了"的记录不能带到这次运行里。
	l.set(false)
	l.tick(time.Second)
	l.tick(time.Second)
	l.tick(time.Second)
	waitCrashLoop(l.f, "live", "app", 1)
}

func TestLivenessKillEscalatesToSIGKILLAfterTheGracePeriod(t *testing.T) {
	l := newProbeLab(t, BackoffPolicy{Base: time.Hour})
	grace := int64(2)
	l.f.create("stubborn", core.PodSpec{NodeName: "n1", TerminationGracePeriodSeconds: &grace, Containers: []core.Container{{
		Name: "app", Command: sh(`trap '' TERM; while :; do sleep 0.05; done`), LivenessProbe: l.probe(core.Probe{FailureThreshold: 1}),
	}}})
	pids := func() []int { return l.f.rt.pidsOf("default/stubborn/app") }
	eventually(t, "容器启动", func() bool { return len(pids()) == 1 })
	eventually(t, "第一次探针（失败）已经执行", func() bool { return l.runs() == 1 })
	// 存活探针失败 → SIGTERM 被忽略 → 进程还活着。
	never(t, 300*time.Millisecond, "SIGTERM 被忽略，进程不该死", func() bool { return alivePIDs(pids()) == 0 })
	l.clk.Advance(time.Second)
	never(t, 200*time.Millisecond, "宽限期 2s 还没到", func() bool { return alivePIDs(pids()) == 0 })
	l.clk.Advance(time.Second) // 到期
	eventually(t, "宽限期到了被 SIGKILL", func() bool { return alivePIDs(pids()) == 0 })
	p := waitCrashLoop(l.f, "stubborn", "app", 0)
	if ls := p.Status.ContainerStatuses["app"].LastState; ls == nil || *ls.ExitCode != 137 || ls.Reason != "LivenessProbeFailed" {
		t.Fatalf("lastState = %+v", ls)
	}
}

func TestProbesStopWhenTheContainerExits(t *testing.T) {
	l := newProbeLab(t, BackoffPolicy{})
	l.set(true)
	l.f.create("short", core.PodSpec{NodeName: "n1", RestartPolicy: core.RestartNever, Containers: []core.Container{{
		Name: "app", Command: sh("sleep 0.3"), ReadinessProbe: l.probe(core.Probe{}),
	}}})
	l.f.waitPod("short", "Succeeded", func(p *core.Pod) bool { return p.Status.Phase == core.PhaseSucceeded })
	time.Sleep(100 * time.Millisecond)
	n := l.runs()
	for i := 0; i < 5; i++ {
		l.clk.Advance(time.Second)
		time.Sleep(30 * time.Millisecond)
	}
	if got := l.runs(); got != n {
		t.Fatalf("容器退出之后探针还在跑: %d -> %d", n, got)
	}
	if l.f.pod("short").Status.Ready() {
		t.Fatal("已经结束的 Pod 不该就绪")
	}
}

func TestInitialDelayIsHonored(t *testing.T) {
	l := newProbeLab(t, BackoffPolicy{})
	l.f.create("slow", core.PodSpec{NodeName: "n1", Containers: []core.Container{{
		Name: "app", Command: sh("exec sleep 300"), ReadinessProbe: l.probe(core.Probe{InitialDelayMillis: 5000}),
	}}})
	eventually(t, "容器启动", func() bool { return l.f.rt.total() == 1 })
	// 探针 goroutine 在容器启动之后才登记"等 5 秒"的定时器；必须等它登记了再推进，否则这次推进会落空。
	eventually(t, "初始延迟的定时器已登记", func() bool { return l.clk.Pending() >= 1 })
	l.clk.Advance(4900 * time.Millisecond)
	never(t, 200*time.Millisecond, "初始延迟没到就探测了", func() bool { return l.runs() > 0 })
	l.clk.Advance(100 * time.Millisecond)
	eventually(t, "初始延迟到了才第一次探测", func() bool { return l.runs() == 1 })
}

func TestHTTPAndTCPProbesAgainstARealServer(t *testing.T) {
	if _, err := exec.LookPath("python3"); err != nil {
		t.Skip("需要 python3 来起一个真实的 HTTP 服务")
	}
	f, clk := fakeClockFixture(t, BackoffPolicy{})
	f.create("srv", core.PodSpec{NodeName: "n1", Containers: []core.Container{{
		Name: "app", Ports: []core.ContainerPort{{Name: "http", ContainerPort: 8080}},
		// 服务启动前先睡一会儿：这段时间里探针失败，Pod 不就绪。
		Command:        sh(`sleep 0.5; exec python3 -m http.server $(PORT_HTTP) --bind 127.0.0.1`),
		ReadinessProbe: &core.Probe{HTTPGet: &core.HTTPGetAction{Port: "http", Path: "/"}, TimeoutMillis: 500},
		// 存活探针要设初始延迟：慢启动的服务在起来之前不该被它杀掉（这是存活探针最常见的误用）。
		LivenessProbe: &core.Probe{TCPPort: "http", TimeoutMillis: 500, InitialDelayMillis: 30000},
	}}})
	f.waitPod("srv", "运行但服务还没起来", func(p *core.Pod) bool {
		cs := p.Status.ContainerStatuses["app"]
		return cs.State == "running" && !cs.Ready
	})
	// 每推进一个周期探一次，直到服务起来、HTTP 探针通过。
	deadline := time.Now().Add(8 * time.Second)
	for !f.pod("srv").Status.Ready() {
		if time.Now().After(deadline) {
			t.Fatalf("服务起来之后 Pod 应该就绪: %+v", f.pod("srv").Status)
		}
		clk.Advance(time.Second)
		time.Sleep(50 * time.Millisecond)
	}
	// 走过存活探针的初始延迟：服务一直健康，TCP 存活探针不会杀它。
	for i := 0; i < 60; i++ {
		clk.Advance(time.Second)
		time.Sleep(30 * time.Millisecond)
	}
	if cs := f.pod("srv").Status.ContainerStatuses["app"]; cs.RestartCount != 0 || !cs.Ready {
		t.Fatalf("健康的服务不该被重启: %+v", cs)
	}
}
```

运行：

```bash
go vet ./kube/kubelet/ && go test -race -count=1 -v -run 'Readiness|Liveness|ProbesStop|InitialDelay|HTTPAndTCP' ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestReadinessGatesReadyWithThresholds
    probes.go:62: kubelet: default/web/app readiness probe -> true ()
    probes.go:62: kubelet: default/web/app readiness probe -> false (exit status 1)
    probes.go:62: kubelet: default/web/app readiness probe -> true ()
--- PASS: TestReadinessGatesReadyWithThresholds (0.48s)
=== RUN   TestLivenessFailureKillsAndTheContainerRestarts
    probes.go:62: kubelet: default/live/app liveness probe -> false (exit status 1)
    probes.go:62: kubelet: default/live/app liveness probe -> false (exit status 1)
--- PASS: TestLivenessFailureKillsAndTheContainerRestarts (0.65s)
=== RUN   TestLivenessKillEscalatesToSIGKILLAfterTheGracePeriod
    probes.go:62: kubelet: default/stubborn/app liveness probe -> false (exit status 1)
--- PASS: TestLivenessKillEscalatesToSIGKILLAfterTheGracePeriod (0.52s)
=== RUN   TestProbesStopWhenTheContainerExits
    probes.go:62: kubelet: default/short/app readiness probe -> true ()
--- PASS: TestProbesStopWhenTheContainerExits (0.57s)
=== RUN   TestInitialDelayIsHonored
--- PASS: TestInitialDelayIsHonored (0.22s)
=== RUN   TestHTTPAndTCPProbesAgainstARealServer
    probes.go:62: kubelet: default/srv/app readiness probe -> true ()
--- PASS: TestHTTPAndTCPProbesAgainstARealServer (2.46s)
PASS
ok  	example.com/miniosb/kube/kubelet	5.936s
```

运行：

```bash
go test -race -count=3 ./kube/core/ ./kube/kubelet/
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/kube/core	1.043s
ok  	example.com/miniosb/kube/kubelet	48.847s
```

## 第 6 步：变异验证

16 个变异，分成三组：

- **Gate**：失败阈值被忽略 / 成功后不清零失败计数；
- **接线**：就绪探针初始状态是就绪 / Pod 就绪不看探针 / 就绪失败也杀容器 / 存活失败不动作 / 杀容器不给宽限期 / 不升级 SIGKILL / 重启时不重置"已被杀"记录 / 容器退出后探针不停 / 初始延迟被忽略；
- **处理器与校验**：exec 超时只杀 shell / HTTP 跟随重定向 / HTTP 500 也算通过 / 校验放过未声明的端口 / 校验放过存活探针成功阈值 >1。

这一组里有一个变异（"重启时不重置已被杀记录"）**第一次存活了下来**——测试没有发现它。原因是：重启后的新进程没有被立刻 SIGKILL（旧的 `killAt` 是 30 秒后，还没到），而测试也从没让新的运行**再次**变坏。补上"再次变坏必须能再次被杀"这一步之后，它才被抓住。这就是变异验证的价值：它找出的不是代码的 bug，而是测试的盲区。

**新建 `demo/mutate-probes.sh`**

```bash
#!/usr/bin/env bash
# 变异测试（O.17）：逐个拆掉探针子系统的保护机制，确认对应的测试会变红。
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

try "失败阈值被忽略（第一次失败就翻转）" kubelet gate.go 's|g.fail >= g.failureTh|g.fail >= 1|' 'TestGate|TestReadinessGates'
try "成功之后不清零失败计数" kubelet gate.go 's|g.succ, g.fail = g.succ+1, 0|g.succ, g.fail = g.succ+1, g.fail|' 'TestGate'
try "就绪探针的初始状态是就绪" kubelet probes.go 's|NewGate(false, rp.SuccessThreshold|NewGate(true, rp.SuccessThreshold|' 'TestReadinessGates|TestHTTPAndTCP'
try "Pod 就绪不看就绪探针" kubelet worker.go 's| \&\& c.probeReady()||' 'TestReadinessGates|TestHTTPAndTCP'
try "就绪探针失败也杀容器" kubelet probes.go 's|ps.ready.Store, w.notify)|func(s bool) { ps.ready.Store(s); if !s { ps.liveFailed.Store(true) } }, w.notify)|' 'TestReadinessGates'
try "存活探针失败不采取任何动作" kubelet probes.go 's|if c.probes.liveFailed.Load() \&\& c.killAt.IsZero() {|if false {|' 'TestLiveness'
try "存活探针杀容器不给宽限期" kubelet probes.go 's|now.Add(w.graceFor())|now|' 'TestLivenessKillEscalates'
try "宽限期到了不升级成 SIGKILL" kubelet probes.go 's|if !c.killAt.IsZero() \&\& !now.Before(c.killAt) {|if false {|' 'TestLivenessKillEscalates'
try "容器重启时不重置上次被杀的记录" kubelet worker.go 's|^\tc.killReason, c.killAt, c.readyReported = .*$|\t_ = 0|' 'TestLivenessFailureKills'
try "容器退出之后探针还在跑" kubelet worker.go 's|^\t\t\tc.stopProbes() // 容器没了，探针也没有意义了$|\t\t\t_ = 0|' 'TestProbesStopWhenTheContainerExits'
try "初始延迟被忽略" kubelet probes.go 's|k.sleep(ctx, ms(p.InitialDelayMillis, 0))|k.sleep(ctx, 0)|' 'TestInitialDelayIsHonored'
try "exec 探针超时只杀 shell，不杀进程组" kubelet prober.go 's|return syscall.Kill(-cmd.Process.Pid, syscall.SIGKILL)|return cmd.Process.Kill()|' 'TestExecProbeTimeoutKillsTheWholeProcessGroup'
try "HTTP 探针跟随重定向" kubelet prober.go 's|cl := \&http.Client{CheckRedirect: .*$|cl := \&http.Client{}|' 'TestHTTPProbeStatusCodes'
try "HTTP 500 也算通过" kubelet prober.go 's|resp.StatusCode >= 400|resp.StatusCode >= 600|' 'TestHTTPProbeStatusCodes'
try "校验：探针引用未声明的端口也接受" core pod.go 's|if !declared {|if false {|' 'TestProbeValidation'
try "校验：存活探针成功阈值不限制为 1" core pod.go 's|p.SuccessThreshold > 1 {|p.SuccessThreshold > 99 {|' 'TestProbeValidation'
exit $rc
```

运行：

```bash
bash demo/mutate-probes.sh
```

你应该看到（节选，时间/数字会略有出入）：

```
✓ 变异被抓住: 失败阈值被忽略（第一次失败就翻转）
    --- FAIL: TestGate (0.00s)
✓ 变异被抓住: 成功之后不清零失败计数
    --- FAIL: TestGate (0.00s)
✓ 变异被抓住: 就绪探针的初始状态是就绪
    --- FAIL: TestReadinessGatesReadyWithThresholds (5.20s)
✓ 变异被抓住: Pod 就绪不看就绪探针
    --- FAIL: TestReadinessGatesReadyWithThresholds (5.00s)
✓ 变异被抓住: 就绪探针失败也杀容器
    --- FAIL: TestReadinessGatesReadyWithThresholds (0.42s)
✓ 变异被抓住: 存活探针失败不采取任何动作
    --- FAIL: TestLivenessFailureKillsAndTheContainerRestarts (5.27s)
✓ 变异被抓住: 存活探针杀容器不给宽限期
    --- FAIL: TestLivenessKillEscalatesToSIGKILLAfterTheGracePeriod (0.01s)
✓ 变异被抓住: 宽限期到了不升级成 SIGKILL
    --- FAIL: TestLivenessKillEscalatesToSIGKILLAfterTheGracePeriod (5.52s)
✓ 变异被抓住: 容器重启时不重置上次被杀的记录
    --- FAIL: TestLivenessFailureKillsAndTheContainerRestarts (5.67s)
✓ 变异被抓住: 容器退出之后探针还在跑
    --- FAIL: TestProbesStopWhenTheContainerExits (0.57s)
✓ 变异被抓住: 初始延迟被忽略
    --- FAIL: TestInitialDelayIsHonored (0.02s)
✓ 变异被抓住: exec 探针超时只杀 shell，不杀进程组
    --- FAIL: TestExecProbeTimeoutKillsTheWholeProcessGroup (5.30s)
✓ 变异被抓住: HTTP 探针跟随重定向
    --- FAIL: TestHTTPProbeStatusCodes (2.00s)
✓ 变异被抓住: HTTP 500 也算通过
    --- FAIL: TestHTTPProbeStatusCodes (2.01s)
✓ 变异被抓住: 校验：探针引用未声明的端口也接受
    --- FAIL: TestProbeValidation (0.00s)
✓ 变异被抓住: 校验：存活探针成功阈值不限制为 1
    --- FAIL: TestProbeValidation (0.00s)
```

## 这一课留下的缺口

1. **没有 `startupProbe`。** 真实 Kubernetes 为慢启动的应用单独设计了启动探针：它通过之前存活探针不生效。我们用 `InitialDelayMillis` 近似，代价是"慢启动时间"必须估计得足够保守。
2. **探针不是在容器里执行的。** exec 探针在宿主机上运行，网络探针连宿主机端口。没有命名空间隔离时这是唯一的做法，但意味着探针能看到容器看不到的东西。
3. **没有节点注册和心跳。** 调度器不知道这个节点存在；节点挂了也没人发现、没人驱逐 Pod。→ O.18
4. **kubelet 重启会丢掉对进程的掌控。** 重启后的 kubelet 把所有 Pod 当作新的，重新启动一遍。→ O.19

下一课：节点怎么「活着被看见」——注册、租约心跳，以及节点失联之后的驱逐。

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 把依赖的外部服务写进存活探针 | 依赖一抖所有实例同时被杀、同时重启，雪上加霜；存活只看进程自身是否卡死 |
| 进程一起来就标记 Ready | execd 还没开始监听，ingress 把第一个请求送进未就绪的沙箱；就绪初始必须为否，探针通过后才为是 |
| 探针单次失败就判死 | 网络抖动就杀容器；用 `failureThreshold` 连续失败才算，`successThreshold` 连续成功才恢复 |
| exec 探针没有超时 | 探针命令卡住会让探测循环卡住；每次探测必须有超时 |
| 存活失败直接 SIGKILL | 没有优雅退出机会；走与删除相同的 SIGTERM → 宽限期 → SIGKILL 路径 |

## 思考题

1. （原理）为什么就绪探针初始状态是“否”，存活探针初始是“是”？
2. （变形）就绪探针失败后进程要重启吗？
3. （场景）一个沙箱 Pod 一直 NotReady，排查顺序？

## 艾宾浩斯复习区

**次日**：不看代码，填表：就绪 vs 存活的“回答的问题 / 失败后果 / 初始状态”。
**第 4 天**：手写 `Gate`：输入一串 true/false 探测结果，按 success/failure 阈值输出稳定状态，并写表格测试。

- 答案要点（先自己做，再看答案）
    1. 就绪是“证明自己能接流量”，没证明就不接；存活是“证明它坏了才杀”，没证明就别杀。两个默认值的方向都选了代价小的一边。
    2. 不要。就绪失败只把 `Ready` 置为 false，让流量摘掉；进程可能只是暂时忙。重启是存活探针的职责。
    3. 先看探针类型和端口是否正确，再看进程是否真的在监听、探针命令/路径本身是否返回成功，最后看阈值与超时是否过严。

> ⚠️
>
> **需核对**：教学版探针只含 TCP/HTTP/exec，没有 gRPC、startup probe；时间相关测试使用假时钟。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.16 kubelet（中）：重启退避与优雅终止](O.16-kubelet%EF%BC%88%E4%B8%AD%EF%BC%89%EF%BC%9A%E9%87%8D%E5%90%AF%E9%80%80%E9%81%BF%E4%B8%8E%E4%BC%98%E9%9B%85%E7%BB%88%E6%AD%A2.md)　｜　下一篇：[O.18 节点的生与死：租约心跳、失联检测与驱逐](O.18-%E8%8A%82%E7%82%B9%E7%9A%84%E7%94%9F%E4%B8%8E%E6%AD%BB%EF%BC%9A%E7%A7%9F%E7%BA%A6%E5%BF%83%E8%B7%B3%E3%80%81%E5%A4%B1%E8%81%94%E6%A3%80%E6%B5%8B%E4%B8%8E%E9%A9%B1%E9%80%90.md)
