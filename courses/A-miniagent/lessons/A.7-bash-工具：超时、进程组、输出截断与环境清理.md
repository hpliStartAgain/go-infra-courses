# A.7 bash 工具：超时、进程组、输出截断与环境清理

> 必修 ｜ 建议 90 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 A · P0 必修｜预计 90 分钟｜前置：A.5｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

`bash` 是 coding agent 里最强也最危险的工具。你要解决四个工程问题：**会卡死**（超时+Ctrl-C 立即停）、**杀不干净**（进程组一起杀）、**输出巨大**（保留开头和结尾地截断）、**泄露密钥**（清理环境变量）。测试里要能区分“被杀死但未回收的僵尸进程”和“还活着”。

## 为什么要有这一课（和你的工作的联系）

这就是你每天在做的事：运维脚本超时、残留子进程占端口、日志撑爆、环境里的 token 被打印出来。`Setpgid` + 杀负 pid、`WaitDelay`、stdin 接 `/dev/null` 这些细节，直接可用于你的巡检和发布工具。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `07-a7`。

**这一课做什么。** `bash` 是 coding agent 里最强大也最危险的工具：跑测试、编译、`git`、装依赖都靠它。它有四个必须解决的工程问题：

1. **会卡死**：命令可能永远不结束（等输入、死循环、`sleep 1000`）→ 要有**超时**，并且用户按 Ctrl-C 时要能立刻停；
2. **杀不干净**：`bash -c "server & wait"` 里的 bash 被杀了，它启动的子进程还活着，继续占着端口和 CPU → 要用**进程组**一起杀；
3. **输出可能巨大**：`cat` 一个日志、`find /` → 要**截断**，且保留开头和结尾；
4. **泄露密钥**：Agent 进程的环境里有 `ANTHROPIC_API_KEY`，模型只要让命令执行 `env` 就能读到并写进对话 → 要**清理环境变量**。

（真正的隔离——限制它能读写什么、能不能联网——不是这一课的事，那是沙箱课程（minibox）和本课程 A.19 的事。这里的清理环境变量只是"不要主动递出去"，不是安全边界。）

**第 1 步：输出捕获器。** 要同时保留开头和结尾，又不能把几 GB 的输出全存进内存。做法：开头存满 `head` 字节后，后面的数据进一个**只保留最后 `tail` 字节**的缓冲区。为了避免每次写入都搬移数据，允许缓冲区涨到 `2*tail` 再一次性裁掉一半。记录总字节数，就知道中间丢了多少。

截断位置可能正好切在一个多字节字符中间，所以最后用 `strings.ToValidUTF8` 把残缺字节换成 `�`，不然把非法 UTF-8 放进 JSON 请求，有的环境会直接报错。

**新建 `agent/capture.go`**

```go
package agent

import (
	"fmt"
	"strings"
	"sync"
)

// capture 是一个 io.Writer，只保留写入内容的开头 head 字节和结尾 tail 字节。
type capture struct {
	mu         sync.Mutex
	head, tail int
	headBuf    []byte
	tailBuf    []byte
	total      int
}

func newCapture(head, tail int) *capture { return &capture{head: head, tail: tail} }

func (c *capture) Write(p []byte) (int, error) {
	c.mu.Lock()
	defer c.mu.Unlock()
	n := len(p)
	c.total += n
	if room := c.head - len(c.headBuf); room > 0 {
		k := min(room, len(p))
		c.headBuf = append(c.headBuf, p[:k]...)
		p = p[k:]
	}
	if len(p) > 0 {
		c.tailBuf = append(c.tailBuf, p...)
		if len(c.tailBuf) > 2*c.tail { // 涨到两倍再裁，均摊下来每个字节只搬一次
			c.tailBuf = append(c.tailBuf[:0], c.tailBuf[len(c.tailBuf)-c.tail:]...)
		}
	}
	return n, nil
}

// String 返回捕获的内容；中间丢掉的部分用一行提示代替。
func (c *capture) String() string {
	c.mu.Lock()
	defer c.mu.Unlock()
	tail := c.tailBuf
	if len(tail) > c.tail {
		tail = tail[len(tail)-c.tail:]
	}
	dropped := c.total - len(c.headBuf) - len(tail)
	s := string(c.headBuf)
	if dropped > 0 {
		s += fmt.Sprintf("\n…[输出太长，中间省略了 %d 字节]…\n", dropped)
	}
	s += string(tail)
	return strings.ToValidUTF8(s, "�")
}
```

**新建 `agent/capture_test.go`**

```go
package agent

import (
	"strings"
	"testing"
)

func TestCapture(t *testing.T) {
	// 没超限：原样。
	c := newCapture(10, 5)
	c.Write([]byte("hello"))
	c.Write([]byte(" world"))
	if got := c.String(); got != "hello worl"+"d" {
		t.Fatalf("%q", got)
	}

	// 超限：开头 10 字节 + 提示 + 结尾 5 字节。
	c = newCapture(10, 5)
	for i := 0; i < 100; i++ { // 分很多次写，覆盖"涨到两倍再裁"的路径
		c.Write([]byte("0123456789"))
	}
	got := c.String()
	if !strings.HasPrefix(got, "0123456789\n") || !strings.HasSuffix(got, "\n56789") || !strings.Contains(got, "省略了 985 字节") {
		t.Fatalf("%q", got)
	}

	// 一次写入跨过 head 的边界。
	c = newCapture(4, 4)
	c.Write([]byte("abcdefghijklmnop"))
	if got := c.String(); !strings.HasPrefix(got, "abcd") || !strings.HasSuffix(got, "mnop") || !strings.Contains(got, "8 字节") {
		t.Fatalf("%q", got)
	}
}

func TestCaptureNeverEmitsInvalidUTF8(t *testing.T) {
	c := newCapture(4, 4)
	c.Write([]byte(strings.Repeat("汉字", 20))) // 每个汉字 3 字节，边界必然切在字符中间
	got := c.String()
	for _, r := range got {
		if r == '�' {
			return // 残缺字节被替换了，没有留下非法 UTF-8
		}
	}
	t.Fatalf("预期边界处出现替换字符: %q", got)
}
```

**第 2 步：清理环境变量。** 规则是"黑名单"：去掉 `ANTHROPIC_*`，以及名字以 `_API_KEY`、`_TOKEN`、`_SECRET`、`_PASSWORD`、`_ACCESS_KEY` 结尾的变量。黑名单天生不完整（名字叫 `FOO_CREDS` 的就漏了），所以这是"减少意外泄露"，**不是**安全边界；要保证安全，只能靠沙箱不让它看到宿主环境。

另外加几个让命令更适合"非交互"的变量：`PAGER=cat` / `GIT_PAGER=cat`（防止 `git log` 打开分页器卡住）、`GIT_TERMINAL_PROMPT=0`（git 要密码时直接失败而不是等输入）、`NO_COLOR=1`、`TERM=dumb`（输出里不要颜色转义码，它们只会浪费 token）。

`Runner` 是个小抽象：给定"在哪个目录、跑什么脚本、什么环境"，返回一个准备好的 `*exec.Cmd`。现在只有本地实现；A.19 会加一个把命令包进 minibox 沙箱的实现，到时候 `bash` 工具本身一行都不用改。

**新建 `agent/runner.go`**

```go
package agent

import (
	"context"
	"os"
	"os/exec"
	"strings"
)

// Runner 构造一个在 dir 目录里执行 shell 脚本 script 的命令。
// 约定：必须用 exec.CommandContext(ctx, ...) 创建，bash 工具会设置它的 Cancel。
type Runner func(ctx context.Context, dir, script string, env []string) *exec.Cmd

// LocalRunner 直接在本机上执行：有 bash 就用 bash，否则用 sh。
func LocalRunner(ctx context.Context, dir, script string, env []string) *exec.Cmd {
	shell := "sh"
	if p, err := exec.LookPath("bash"); err == nil {
		shell = p
	}
	cmd := exec.CommandContext(ctx, shell, "-c", script)
	cmd.Dir = dir
	cmd.Env = env
	return cmd
}

var secretSuffixes = []string{"_API_KEY", "_TOKEN", "_SECRET", "_SECRET_KEY", "_ACCESS_KEY", "_PASSWORD"}

func isSecretName(name string) bool {
	n := strings.ToUpper(name)
	if strings.HasPrefix(n, "ANTHROPIC_") || strings.Contains(n, "PASSWORD") {
		return true
	}
	for _, s := range secretSuffixes {
		if strings.HasSuffix(n, s) {
			return true
		}
	}
	return false
}

// CleanEnv 从 base（KEY=VALUE 形式）里去掉疑似密钥的变量，并加上让命令更适合非交互执行的变量。
// 黑名单只能减少意外泄露，不是安全边界。
func CleanEnv(base []string) []string {
	extra := map[string]string{
		"PAGER": "cat", "GIT_PAGER": "cat", "GIT_TERMINAL_PROMPT": "0", "NO_COLOR": "1", "TERM": "dumb",
	}
	out := make([]string, 0, len(base)+len(extra))
	for _, kv := range base {
		name, _, _ := strings.Cut(kv, "=")
		if _, over := extra[name]; over || isSecretName(name) {
			continue
		}
		out = append(out, kv)
	}
	for k, v := range extra {
		out = append(out, k+"="+v)
	}
	return out
}

// hostEnv 是当前进程的环境经过清理之后的样子。
func hostEnv() []string { return CleanEnv(os.Environ()) }
```

**第 3 步：bash 工具。** 关键代码都在 `run` 里：

- `Setpgid: true`：让子进程成为**新进程组的组长**。`cmd.Cancel` 里 `syscall.Kill(-pid, SIGKILL)`——pid 取负数表示"杀整个进程组"，bash 和它启动的所有后代一起死；
- `WaitDelay = 2s`：即使有后代偷偷脱离了进程组（`setsid`），还握着输出管道不放，`Wait` 也最多多等 2 秒就强行关闭管道返回，不会永远卡住；
- `Stdin` 保持 `nil`（即 `/dev/null`）：`cat`、`read`、`git commit` 这类等输入的命令会直接读到 EOF，而不是卡到超时；
- stdout 和 stderr 指向**同一个** writer：这样两者的交错顺序和终端里看到的一致，`os/exec` 也只会起一个拷贝协程；
- 区分结束原因：**用户取消**（父 ctx）、**超时**（我们自己加的 ctx）、**命令自己的退出码**，以及一个容易漏掉的：**`exec.ErrWaitDelay`**——命令本身成功了，只是有后台进程握着管道不放。输出已经拿到了，应该当成功返回（附一句提示），而不是报"无法运行命令"；模型需要知道是哪一种——超时了就该换个思路，而不是原样重试；
- 非零退出码**返回错误**，并把输出一起带上（测试失败时最重要的信息就在输出里）。

每次调用都是一个**全新的 shell**：`cd` 和 `export` 不会保留到下一次调用。这是有意的简化——有状态的 shell 会让"上一条命令改了什么"变得不可预测。描述里要明说，让模型写 `cd sub && go test`。

**新建 `agent/bash.go`**

```go
package agent

import (
	"context"
	"errors"
	"fmt"
	"os/exec"
	"strings"
	"syscall"
	"time"
)

const (
	defaultBashTimeout = 120 * time.Second
	maxBashTimeout     = 600 * time.Second
	bashHead           = 20_000
	bashTail           = 10_000
)

// Bash 保存 bash 工具的配置。
type Bash struct {
	// Dir 是命令的工作目录。
	Dir string
	// Runner 构造命令，nil 表示 LocalRunner。
	Runner Runner
	// Env 是命令的环境变量，nil 表示当前进程环境经过 CleanEnv 清理后的样子。
	Env []string
}

type bashInput struct {
	Command string `json:"command"`
	Timeout int    `json:"timeout"` // 秒
}

// BashTool 在 shell 里执行命令。
func BashTool(b *Bash) Tool {
	return NewTool(
		"bash",
		"在 shell 里执行一条命令，返回合并后的 stdout 和 stderr。每次调用都是全新的 shell：cd 和 export 不会保留到下一次调用，需要换目录就写成 \"cd sub && 命令\"。命令不能等待交互输入（stdin 是空的）。默认超时 120 秒，最多可以用 timeout 参数（单位秒）设到 600；超时会终止整个进程组。输出过长会截断中间部分。读文件、搜索请优先用 read_file / glob / grep，不要用 cat / find / grep 命令。",
		`{"type":"object","properties":{"command":{"type":"string","description":"要执行的 shell 命令"},"timeout":{"type":"integer","description":"超时秒数，默认 120，最大 600"}},"required":["command"]}`,
		nil,
		func(in bashInput) string { return oneLine(in.Command, 80) },
		func(ctx context.Context, in bashInput) (string, error) { return b.run(ctx, in) },
	)
}

func (b *Bash) run(ctx context.Context, in bashInput) (string, error) {
	if strings.TrimSpace(in.Command) == "" {
		return "", errors.New("command 不能为空")
	}
	timeout := defaultBashTimeout
	if in.Timeout > 0 {
		timeout = min(time.Duration(in.Timeout)*time.Second, maxBashTimeout)
	}
	runner, env := b.Runner, b.Env
	if runner == nil {
		runner = LocalRunner
	}
	if env == nil {
		env = hostEnv()
	}

	runCtx, cancel := context.WithTimeout(ctx, timeout)
	defer cancel()
	cmd := runner(runCtx, b.Dir, in.Command, env)
	cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true}
	cmd.Cancel = func() error { return syscall.Kill(-cmd.Process.Pid, syscall.SIGKILL) } // 负数 = 整个进程组
	cmd.WaitDelay = 2 * time.Second
	out := newCapture(bashHead, bashTail)
	cmd.Stdout, cmd.Stderr = out, out

	err := cmd.Run()
	text := out.String()
	var exit *exec.ExitError
	switch {
	case ctx.Err() != nil:
		return "", fmt.Errorf("%s\n[命令被用户中断，已终止]", text)
	case runCtx.Err() != nil:
		return "", fmt.Errorf("%s\n[命令超过 %v 的时间限制，整个进程组已被终止。不要原样重试：确认命令会结束，或者调大 timeout]", text, timeout)
	case errors.As(err, &exit):
		if ws, ok := exit.Sys().(syscall.WaitStatus); ok && ws.Signaled() {
			return "", fmt.Errorf("%s\n[命令被信号 %v 终止]", text, ws.Signal())
		}
		return "", fmt.Errorf("%s\n[退出码 %d]", text, exit.ExitCode())
	case errors.Is(err, exec.ErrWaitDelay):
		// 命令本身成功退出了，但有后台进程（脱离了进程组）还握着输出管道不放。输出已经拿到，别当成失败。
		return text + "\n[注意：有后台进程仍占着输出管道，已停止等待它]", nil
	case err != nil:
		return "", fmt.Errorf("无法运行命令: %v", err)
	}
	return text, nil
}
```

**第 4 步：让错误信息也受长度限制。** `bash` 失败时输出放在了错误里（上面的 `Errorf`），而 `runTool` 目前只截断成功的输出。补上，保证任何工具的返回都不会撑爆上下文。

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
out, err := tool.Run(ctx, u.Input)
if err != nil {
	return err.Error(), true
}
```

新：

```go
out, err := tool.Run(ctx, u.Input)
if err != nil {
	return Truncate(err.Error(), MaxToolOutput), true
}
```

**第 5 步：测试。** 用的都是 POSIX shell 的基本功能；测"杀干净了"需要读 `/proc`，所以这组测试只在 Linux 上有意义。判断进程是否还活着时要排除**僵尸进程**——被杀掉但还没被父进程回收的进程，`kill(pid, 0)` 仍然成功。

**新建 `agent/bash_test.go`**

```go
package agent

import (
	"context"
	"os"
	"path/filepath"
	"strconv"
	"strings"
	"syscall"
	"testing"
	"time"

	"example.com/miniagent/llm"
)

func newBash(t *testing.T) (*Bash, Tool) {
	t.Helper()
	b := &Bash{Dir: t.TempDir()}
	return b, BashTool(b)
}

func TestBashBasics(t *testing.T) {
	b, bt := newBash(t)
	out, err := call(t, bt, `{"command":"echo hello; echo oops >&2; pwd"}`)
	if err != nil {
		t.Fatal(err)
	}
	real, _ := filepath.EvalSymlinks(b.Dir)
	if !strings.HasPrefix(out, "hello\noops\n") || !strings.Contains(out, real) {
		t.Fatalf("stdout 和 stderr 应该按顺序合并，并在工作目录里执行: %q", out)
	}
	if _, err := call(t, bt, `{"command":"  "}`); err == nil {
		t.Fatal("空命令应该报错")
	}
	// stdin 是空的：cat 立刻读到 EOF，而不是卡住。
	start := time.Now()
	if _, err := call(t, bt, `{"command":"cat; read x; echo done"}`); err != nil && !strings.Contains(err.Error(), "退出码") {
		t.Fatal(err)
	}
	if time.Since(start) > 3*time.Second {
		t.Fatal("读 stdin 的命令不该卡住")
	}
}

func TestBashExitCode(t *testing.T) {
	_, bt := newBash(t)
	_, err := call(t, bt, `{"command":"echo 'FAIL: TestX'; exit 3"}`)
	if err == nil || !strings.Contains(err.Error(), "FAIL: TestX") || !strings.Contains(err.Error(), "退出码 3") {
		t.Fatalf("非零退出码要返回错误，并带上输出: %v", err)
	}
	_, err = call(t, bt, `{"command":"kill -9 $$"}`)
	if err == nil || !strings.Contains(err.Error(), "信号") {
		t.Fatalf("被信号杀死要说明: %v", err)
	}
}

// alive 判断进程是否还活着。僵尸进程不算活着。
func alive(pid int) bool {
	b, err := os.ReadFile("/proc/" + strconv.Itoa(pid) + "/stat")
	if err != nil {
		return false
	}
	s := string(b)
	return s[strings.LastIndexByte(s, ')')+2] != 'Z'
}

func waitDead(pid int, within time.Duration) bool {
	for deadline := time.Now().Add(within); time.Now().Before(deadline); time.Sleep(20 * time.Millisecond) {
		if !alive(pid) {
			return true
		}
	}
	return !alive(pid)
}

func readPid(t *testing.T, path string) int {
	t.Helper()
	for i := 0; i < 100; i++ {
		if b, err := os.ReadFile(path); err == nil && strings.HasSuffix(string(b), "\n") {
			pid, err := strconv.Atoi(strings.TrimSpace(string(b)))
			if err != nil {
				t.Fatal(err)
			}
			return pid
		}
		time.Sleep(20 * time.Millisecond)
	}
	t.Fatal("没等到子进程写出 pid")
	return 0
}

func TestBashTimeoutKillsProcessGroup(t *testing.T) {
	b, bt := newBash(t)
	pidFile := filepath.Join(b.Dir, "child.pid")
	// bash 启动一个后台子进程再等它；超时后必须连子进程一起杀掉。
	start := time.Now()
	_, err := call(t, bt, `{"timeout":1,"command":"sleep 300 & echo $! > child.pid; echo started; wait"}`)
	if err == nil || !strings.Contains(err.Error(), "时间限制") || !strings.Contains(err.Error(), "started") {
		t.Fatalf("超时应该报错，并保留超时前的输出: %v", err)
	}
	if d := time.Since(start); d > 5*time.Second {
		t.Fatalf("超时 1 秒的命令用了 %v", d)
	}
	pid := readPid(t, pidFile)
	if !waitDead(pid, 2*time.Second) {
		syscall.Kill(pid, syscall.SIGKILL)
		t.Fatalf("后台子进程 %d 在超时后还活着：进程组没杀干净", pid)
	}
}

func TestBashCancel(t *testing.T) {
	b, bt := newBash(t)
	ctx, cancel := context.WithCancel(context.Background())
	go func() { time.Sleep(300 * time.Millisecond); cancel() }()
	start := time.Now()
	_, err := bt.Run(ctx, []byte(`{"command":"sleep 300 & echo $! > child.pid; wait"}`))
	if err == nil || !strings.Contains(err.Error(), "用户中断") {
		t.Fatalf("err=%v", err)
	}
	if time.Since(start) > 3*time.Second {
		t.Fatal("取消之后应该很快返回")
	}
	if pid := readPid(t, filepath.Join(b.Dir, "child.pid")); !waitDead(pid, 2*time.Second) {
		syscall.Kill(pid, syscall.SIGKILL)
		t.Fatal("取消后子进程还活着")
	}
}

func TestBashBackgroundHoldingPipeDoesNotHang(t *testing.T) {
	// 后台进程自己 setsid 脱离了进程组，还握着输出管道。WaitDelay 保证我们不会永远等下去。
	_, bt := newBash(t)
	start := time.Now()
	out, err := call(t, bt, `{"timeout":30,"command":"setsid sleep 4 & echo parent-done"}`)
	if err != nil || !strings.HasPrefix(out, "parent-done\n") || !strings.Contains(out, "后台进程") {
		t.Fatalf("命令本身成功了，应该返回输出和一句提示: out=%q err=%v", out, err)
	}
	if d := time.Since(start); d > 3500*time.Millisecond {
		t.Fatalf("不该等后台进程把管道放开，用了 %v", d)
	}
}

func TestBashOutputIsTruncated(t *testing.T) {
	_, bt := newBash(t)
	out, err := call(t, bt, `{"command":"seq 1 200000"}`)
	if err != nil {
		t.Fatal(err)
	}
	if len(out) > bashHead+bashTail+200 {
		t.Fatalf("输出没被限制: %d 字节", len(out))
	}
	if !strings.HasPrefix(out, "1\n2\n3\n") || !strings.HasSuffix(out, "199999\n200000\n") || !strings.Contains(out, "省略了") {
		t.Fatalf("应该保留开头和结尾: %q ... %q", out[:20], out[len(out)-30:])
	}
}

func TestBashEnvIsScrubbed(t *testing.T) {
	t.Setenv("ANTHROPIC_API_KEY", "sk-ant-very-secret")
	t.Setenv("MY_SERVICE_TOKEN", "tok-123")
	t.Setenv("DB_PASSWORD", "pw-123")
	t.Setenv("KEEP_ME", "visible")
	t.Setenv("PAGER", "less")
	_, bt := newBash(t)
	out, err := call(t, bt, `{"command":"env"}`)
	if err != nil {
		t.Fatal(err)
	}
	for _, leak := range []string{"sk-ant-very-secret", "ANTHROPIC_API_KEY", "tok-123", "pw-123"} {
		if strings.Contains(out, leak) {
			t.Errorf("环境里泄露了 %q", leak)
		}
	}
	if !strings.Contains(out, "KEEP_ME=visible") || !strings.Contains(out, "PAGER=cat") || !strings.Contains(out, "PATH=") {
		t.Errorf("普通变量应该保留，PAGER 应该被设成 cat:\n%s", out)
	}
}

func TestBashTimeoutBounds(t *testing.T) {
	// 超出上限的 timeout 被限制在 600 秒；这里只验证命令能正常执行，不真的等。
	_, bt := newBash(t)
	if out, err := call(t, bt, `{"command":"echo ok","timeout":99999}`); err != nil || out != "ok\n" {
		t.Fatalf("%q %v", out, err)
	}
	if out, err := call(t, bt, `{"command":"echo ok","timeout":-5}`); err != nil || out != "ok\n" {
		t.Fatalf("%q %v", out, err)
	}
}

func TestBashFailureOutputInAgentLoop(t *testing.T) {
	b := &Bash{Dir: t.TempDir()}
	a, _ := newAgent(
		llm.CallTool("bash", `{"command":"echo '--- FAIL: TestAdd'; exit 1"}`),
		llm.Say("测试失败了"),
	)
	a.Tools = NewRegistry(BashTool(b))
	if _, err := a.Send(context.Background(), "跑测试"); err != nil {
		t.Fatal(err)
	}
	mustValid(t, a)
	r := a.Messages[2].Content[0]
	if !r.IsError || !strings.Contains(r.Content, "FAIL: TestAdd") || !strings.Contains(r.Content, "退出码 1") {
		t.Fatalf("模型应该在 tool_result 里看到失败输出: %+v", r)
	}
}

func TestCleanEnv(t *testing.T) {
	got := strings.Join(CleanEnv([]string{"A=1", "ANTHROPIC_BASE_URL=x", "GITHUB_TOKEN=t", "AWS_SECRET_ACCESS_KEY=s", "TERM=xterm", "OPENAI_API_KEY=k"}), " ")
	for _, bad := range []string{"ANTHROPIC", "GITHUB_TOKEN", "AWS_SECRET", "OPENAI", "xterm"} {
		if strings.Contains(got, bad) {
			t.Errorf("不该保留 %q: %s", bad, got)
		}
	}
	if !strings.Contains(got, "A=1") || !strings.Contains(got, "TERM=dumb") {
		t.Errorf("%s", got)
	}
}
```

**第 6 步：运行。** `-race` 一并打开：捕获器会被 `os/exec` 的拷贝协程写入，这里最容易出数据竞争。

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./agent -v -count=1 -run 'Capture|Bash|CleanEnv'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestBashBasics
--- PASS: TestBashBasics (0.01s)
=== RUN   TestBashExitCode
--- PASS: TestBashExitCode (0.01s)
=== RUN   TestBashTimeoutKillsProcessGroup
--- PASS: TestBashTimeoutKillsProcessGroup (1.00s)
=== RUN   TestBashCancel
--- PASS: TestBashCancel (0.30s)
=== RUN   TestBashBackgroundHoldingPipeDoesNotHang
--- PASS: TestBashBackgroundHoldingPipeDoesNotHang (2.01s)
=== RUN   TestBashOutputIsTruncated
--- PASS: TestBashOutputIsTruncated (0.02s)
=== RUN   TestBashEnvIsScrubbed
--- PASS: TestBashEnvIsScrubbed (0.01s)
=== RUN   TestBashTimeoutBounds
--- PASS: TestBashTimeoutBounds (0.01s)
=== RUN   TestBashFailureOutputInAgentLoop
--- PASS: TestBashFailureOutputInAgentLoop (0.00s)
=== RUN   TestCleanEnv
--- PASS: TestCleanEnv (0.00s)
=== RUN   TestCapture
--- PASS: TestCapture (0.00s)
=== RUN   TestCaptureNeverEmitsInvalidUTF8
--- PASS: TestCaptureNeverEmitsInvalidUTF8 (0.00s)
PASS
ok  	example.com/miniagent/agent	3.371s
```

运行：

```bash
go test ./... -race -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniagent/agent	4.563s
ok  	example.com/miniagent/llm	1.178s
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 只杀 bash 进程，不杀进程组 | `server & wait` 里的后台服务继续占着端口和 CPU |
| 不设 `WaitDelay` | 后代用 `setsid` 脱离进程组还握着输出管道，`Wait` 永远卡住 |
| stdin 保持终端或管道 | `cat`、`read`、`git commit` 等待输入，一直卡到超时；应该接 `/dev/null` |
| stdout 与 stderr 分开收集 | 交错顺序丢失，和终端里看到的不一致 |
| 把环境变量黑名单当安全边界 | `FOO_CREDS` 这类名字会漏；它只是“减少意外泄露”，真正的隔离要靠沙箱（A.19） |
| 用 `kill(pid, 0)` 判断进程是否已死 | 僵尸进程仍然返回成功；要读 `/proc/<pid>/stat` 排除状态 Z |
| 忘了 `PAGER=cat`、`GIT_TERMINAL_PROMPT=0` | `git log` 打开分页器、git 要密码时卡住 |

## 思考题

1. （原理）`syscall.Kill(-pid, SIGKILL)` 里的负号是什么意思？
2. （变形）命令用 `setsid` 起了一个后台进程并脱离进程组，你的方案能杀掉它吗？
3. （场景）模型执行 `env` 想看看环境，结果里出现了你的 `ANTHROPIC_API_KEY`。这一课的哪一步防了它？为什么还不够？
4. （设计）输出截断为什么保留“开头和结尾”而不是只保留开头？

## 艾宾浩斯复习区

**次日**：背出 bash 工具要解决的 4 个问题，以及各自对应的一个机制。

**第 4 天**：写出 `exec.Cmd` 里 `Setpgid`、`Cancel`、`WaitDelay`、`Stdin` 各自的设置和作用。

- 答案要点（先自己做，再看答案）
    1. 负数 pid 表示“杀整个进程组”；配合 `Setpgid: true`（子进程成为新进程组组长），bash 和它启动的所有后代一起被杀。
    2. 进程组方案杀不掉；`WaitDelay` 只保证 `Wait` 不会永远卡住。真正兜底要靠沙箱的 PID namespace（杀 PID 1 就销毁全部）。
    3. 环境清理会去掉 `ANTHROPIC_*` 和 `_API_KEY/_TOKEN/_SECRET…` 结尾的变量；但黑名单不完整，也防不了命令读 `~/.aws/credentials` 之类的文件，所以只能算减少意外。
    4. 编译错误和测试失败的关键信息往往在结尾；开头有命令回显和上下文。两头都留信息损失最小。

> ⚠️
>
> **需核对**：进程组与 `/proc` 行为在 Linux 实测；macOS 无 `/proc`，僵尸进程的判断方式不同，未验证。
>
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 Anthropic API 的字段、模型名、窗口大小、缓存规则以官方文档为准，来源链接未逐条在线核对。

---

上一篇：[A.6 写文件、改文件与搜索：write_file / edit_file / glob / grep](A.6-%E5%86%99%E6%96%87%E4%BB%B6%E3%80%81%E6%94%B9%E6%96%87%E4%BB%B6%E4%B8%8E%E6%90%9C%E7%B4%A2%EF%BC%9Awrite_file-edit_file-glob-grep.md)　｜　下一篇：[A.8 权限系统：模式、规则与用户批准](A.8-%E6%9D%83%E9%99%90%E7%B3%BB%E7%BB%9F%EF%BC%9A%E6%A8%A1%E5%BC%8F%E3%80%81%E8%A7%84%E5%88%99%E4%B8%8E%E7%94%A8%E6%88%B7%E6%89%B9%E5%87%86.md)
