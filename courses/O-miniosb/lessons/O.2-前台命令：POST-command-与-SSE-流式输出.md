# O.2 前台命令：POST /command 与 SSE 流式输出

> 必修 ｜ 建议 90 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 90 分钟｜前置：O.1｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

execd 最核心的接口 `POST /command`：在沙箱里执行一条命令，输出**边产生边返回**（SSE）。事件类型 `init / stdout / stderr / error / execution_complete`，换行符原样保留；请求体 `command`（交给 shell）与 `argv`（直接执行）二选一；超时或客户端断开时要杀掉**整个进程组**。

## 为什么要有这一课（和你的工作的联系）

agent 跑 `pip install`、`go test` 可能要几分钟，调用方既要实时看到进度，也要能在卡死时中断。流式输出 + 进程组清理，是你以后做任何“远程执行”类服务（CI runner、运维平台、在线 IDE）的基础。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `02-o2`。
**这一课做什么。** execd 最核心的接口：`POST /command`，在沙箱里执行一条命令，并把输出**边产生边返回**。为什么不等命令结束一次性返回？因为 agent 跑 `pip install` 或 `go test` 可能要几分钟，调用方需要实时看到进度，也需要在命令卡死时能中断。

流式用的是 **SSE（Server-Sent Events）**：一个普通的 HTTP 响应，`Content-Type: text/event-stream`，服务器不断往里写 `data: <一行 JSON>\n\n`，每写一段就 `Flush`。事件类型（与 OpenSandbox 的 execd 规范一致）：

| `type` | 含义 |
| --- | --- |
| `init` | 命令已接受，`text` 是命令 ID（以后用它查状态、拉日志、中断） |
| `stdout` / `stderr` | 一段输出，`text` 里**保留原有的换行符**（`\n`、`\r`、`\r\n`） |
| `error` | 命令出错：`error.ename` 是 `CommandExecError`，`error.evalue` 是退出码或错误信息，`error.exit_code` 是非零退出码（被信号杀死是 -1） |
| `execution_complete` | 结束事件。**只有成功退出时才带 `exit_code: 0`**，所以"没有收到这个事件、或没带 exit_code"不能当成功 |

这一课要解决的工程问题：

1. **请求体二选一**：`command`（交给 shell，支持管道、重定向）或 `argv`（直接执行，不经过 shell，参数里有用户输入时更安全）；
2. **输出按行切成事件**，并且保留换行符，这样把所有 `stdout` 事件的 `text` 拼起来就是命令的完整输出；
3. **进程组**：命令可能再起子进程，超时或客户端断开时要把**整棵进程树**杀掉；
4. **超时**与**客户端断开**：连接一断，就没人看输出了，命令也该被终止。

**第 1 步：事件与 SSE 写出器。** 注意 `json.Marshal` 会把文本里的换行符转义成 `\n` 两个字符，所以一个 JSON 对象永远是**单行**，一行 `data:` 就够了，不需要处理多行 data 的拼接规则。

`X-Accel-Buffering: no` 是写给 nginx 的：nginx 默认会缓冲上游响应，SSE 会被攒成一大块才发出去，流式就失效了。这个头告诉它不要缓冲。

`http.NewResponseController(w).Flush()` 是 Go 1.20 起的写法，比 `w.(http.Flusher)` 好：它能穿透中间件包装过的 `ResponseWriter`（只要包装者实现了 `Unwrap`）。

**新建 `execd/events.go`**

```go
package execd

import (
	"encoding/json"
	"fmt"
	"net/http"
	"sync"
	"time"
)

// 事件类型。
const (
	EvInit     = "init"
	EvStdout   = "stdout"
	EvStderr   = "stderr"
	EvError    = "error"
	EvComplete = "execution_complete"
)

// EventError 是 error 事件的详情。
type EventError struct {
	Name     string `json:"ename"`
	Value    string `json:"evalue"`
	ExitCode *int   `json:"exit_code,omitempty"`
}

// Event 是 SSE 里的一条事件。
type Event struct {
	Type          string      `json:"type"`
	Text          string      `json:"text,omitempty"`
	ExitCode      *int        `json:"exit_code,omitempty"`
	ExecutionTime int64       `json:"execution_time,omitempty"` // 毫秒
	Timestamp     int64       `json:"timestamp"`                // Unix 毫秒
	Error         *EventError `json:"error,omitempty"`
}

// sseStream 把事件写成 SSE。多个 goroutine（stdout、stderr）可以同时 Send。
type sseStream struct {
	mu  sync.Mutex
	w   http.ResponseWriter
	rc  *http.ResponseController
	err error // 第一次写失败（客户端走了）后记下来，之后不再写
}

func newSSE(w http.ResponseWriter) *sseStream {
	h := w.Header()
	h.Set("Content-Type", "text/event-stream")
	h.Set("Cache-Control", "no-cache")
	h.Set("X-Accel-Buffering", "no") // 告诉 nginx 不要缓冲
	w.WriteHeader(http.StatusOK)
	s := &sseStream{w: w, rc: http.NewResponseController(w)}
	s.err = s.rc.Flush() // 立刻把响应头发出去，客户端马上就知道请求被接受了
	return s
}

// Send 写出一条事件并立刻 Flush。
func (s *sseStream) Send(ev Event) {
	if ev.Timestamp == 0 {
		ev.Timestamp = time.Now().UnixMilli()
	}
	b, _ := json.Marshal(ev)
	s.mu.Lock()
	defer s.mu.Unlock()
	if s.err != nil {
		return
	}
	if _, err := fmt.Fprintf(s.w, "data: %s\n\n", b); err != nil {
		s.err = err
		return
	}
	s.err = s.rc.Flush()
}
```

**第 2 步：按行切分输出。** 子进程的 stdout 是一个字节流，一次 `Write` 收到的数据可能只有半行，也可能有好几行。我们写一个实现了 `io.Writer` 的 `lineWriter`，把它直接赋给 `cmd.Stdout`：它把数据切成"以 `\n`、`\r` 或 `\r\n` 结尾"的片段，每个片段发一个事件。

三个边界情况（测试里都覆盖）：

1. **保留换行符**：进度条类程序用 `\r` 回到行首重绘，丢掉 `\r` 就还原不出原始输出；
2. **结尾没有换行符的残段**：命令结束时 `Close` 把它也发出去；
3. **超长的行**：`cat` 一个没有换行的 200MB 文件，不能攒在内存里等换行——攒到 64KiB 就强制发一个事件。切的位置不能落在一个多字节字符中间，否则两个事件各带半个汉字，JSON 编码会把残缺字节替换成 `�`，拼起来就还原不了了，所以要退回到最近的字符边界（`completeUTF8Prefix`）。

**新建 `execd/linewriter.go`**

```go
package execd

import "unicode/utf8"

// maxLine 是不含换行符时一个事件的最大字节数。
const maxLine = 64 << 10

// lineWriter 把写入的字节流切成以 \n、\r 或 \r\n 结尾的片段，每个片段回调一次 emit。
// 把所有片段按顺序拼起来，恰好等于写入的全部内容。
type lineWriter struct {
	emit func(string)
	buf  []byte
}

func newLineWriter(emit func(string)) *lineWriter { return &lineWriter{emit: emit} }

func (l *lineWriter) Write(p []byte) (int, error) {
	for i := 0; i < len(p); i++ {
		b := p[i]
		l.buf = append(l.buf, b)
		switch {
		case b == '\n':
			l.flush()
		case b == '\r':
			// \r\n 要放在同一个片段里；如果 \n 在下一次 Write 才来，它会单独成为一个片段，拼接结果不变。
			if i+1 < len(p) && p[i+1] == '\n' {
				l.buf = append(l.buf, '\n')
				i++
			}
			l.flush()
		case len(l.buf) >= maxLine:
			k := completeUTF8Prefix(l.buf)
			l.emit(string(l.buf[:k]))
			l.buf = l.buf[:copy(l.buf, l.buf[k:])]
		}
	}
	return len(p), nil
}

func (l *lineWriter) flush() {
	if len(l.buf) == 0 {
		return
	}
	l.emit(string(l.buf))
	l.buf = l.buf[:0]
}

// Close 把末尾没有换行符的残段也发出去。
func (l *lineWriter) Close() { l.flush() }

// completeUTF8Prefix 返回 b 里最长的"不以半个字符结尾"的前缀长度。
func completeUTF8Prefix(b []byte) int {
	end := len(b)
	for back := 1; back <= utf8.UTFMax && back <= end; back++ {
		if utf8.RuneStart(b[end-back]) {
			if utf8.FullRune(b[end-back:]) {
				return end
			}
			return end - back
		}
	}
	return end
}
```

**新建 `execd/linewriter_test.go`**

```go
package execd

import (
	"strings"
	"testing"
)

func feed(chunks ...string) []string {
	var got []string
	lw := newLineWriter(func(s string) { got = append(got, s) })
	for _, c := range chunks {
		lw.Write([]byte(c))
	}
	lw.Close()
	return got
}

func eq(a, b []string) bool {
	if len(a) != len(b) {
		return false
	}
	for i := range a {
		if a[i] != b[i] {
			return false
		}
	}
	return true
}

func TestLineWriterKeepsLineEndings(t *testing.T) {
	cases := []struct {
		name   string
		chunks []string
		want   []string
	}{
		{"LF", []string{"a\nb\n"}, []string{"a\n", "b\n"}},
		{"CR 和 CRLF 混合", []string{"a\r\nb\rc"}, []string{"a\r\n", "b\r", "c"}},
		{"一行被切成多次写入", []string{"he", "llo\nwor", "ld\n"}, []string{"hello\n", "world\n"}},
		{"CRLF 被切在两次写入之间", []string{"a\r", "\nb\n"}, []string{"a\r", "\n", "b\n"}},
		{"没有换行的残段", []string{"abc"}, []string{"abc"}},
		{"空输入", nil, nil},
	}
	for _, c := range cases {
		t.Run(c.name, func(t *testing.T) {
			got := feed(c.chunks...)
			if !eq(got, c.want) {
				t.Fatalf("got %q，期望 %q", got, c.want)
			}
			if strings.Join(got, "") != strings.Join(c.chunks, "") {
				t.Fatalf("拼接结果与输入不一致")
			}
		})
	}
}

func TestLineWriterSplitsLongLinesOnRuneBoundary(t *testing.T) {
	in := strings.Repeat("你", 30000) // 90000 字节，没有换行符
	got := feed(in)
	if len(got) < 2 {
		t.Fatalf("超长行应被拆成多个事件，实际 %d 个", len(got))
	}
	for i, g := range got {
		if len(g) > maxLine {
			t.Errorf("第 %d 个事件 %d 字节，超过上限 %d", i, len(g), maxLine)
		}
		if strings.ContainsRune(g, '�') {
			t.Errorf("第 %d 个事件含有被截断的字符", i)
		}
	}
	if strings.Join(got, "") != in {
		t.Fatal("拼接结果与输入不一致")
	}
}
```

**第 3 步：请求模型与执行。** 请求体的校验放在 `Validate`，规则来自规范：`command` 与 `argv` 恰好给一个；`argv[0]` 不能为空；字符串里不能有 NUL（C 语言的字符串结束符，混进命令行参数会让参数被悄悄截断）；`gid` 必须配 `uid`；`timeout` 不能是负数。

执行里的几个关键点：

- **进程组**：`Setpgid: true` 让子进程成为新进程组的组长，之后 `syscall.Kill(-pid, SIGKILL)`（负号表示"整个进程组"）能连同它启动的所有后代一起杀掉。只杀 bash 的话，`bash -c "server & wait"` 起的 server 会被留下，继续占着端口。
- **`exec.CommandContext` + 自定义 `cmd.Cancel`**：context 超时或被取消时，默认只杀主进程；我们把 `Cancel` 换成"杀整个进程组"。
- **`WaitDelay`**：子进程退出后，如果它的某个后代还握着 stdout 管道（比如 `sleep 30 &` 之后主进程就退出了），`Wait` 会一直等管道关闭——请求就卡住了。`WaitDelay` 规定主进程退出后最多再等这么久，到点就强行关掉管道（这个知识点在 S.1a 学过）。此时 `Wait` 返回 `exec.ErrWaitDelay`，命令本身是成功的，我们照成功处理。
- **`classify`：先看 context，再看错误**：超时和取消时进程是被我们 `SIGKILL` 的，`Wait` 返回的也是一个 `ExitError`（"signal: killed"）。如果先判断 `ExitError`，超时就会被误报成"命令以 -1 退出"。所以必须先检查 `ctx.Err()`。
- **环境变量**：以 execd 自己的环境为底，请求里的 `envs` 覆盖同名变量。
- **`cwd` 展开**：支持 `$NAME`、`${NAME}`（用命令的环境展开）和开头的 `~`；引用了不存在的变量就拒绝，而不是悄悄展开成空串——`cwd: "$WORKSPACE/src"` 展开成 `/src` 在根目录下执行，比报错危险得多。

**新建 `execd/command.go`**

```go
package execd

import (
	"context"
	"crypto/rand"
	"encoding/hex"
	"encoding/json"
	"errors"
	"fmt"
	"net/http"
	"os"
	"os/exec"
	"sort"
	"strings"
	"syscall"
	"time"

	"example.com/miniosb/internal/httpx"
)

// RunCommandRequest 是 POST /command 的请求体。command 与 argv 恰好给一个。
type RunCommandRequest struct {
	Command    string            `json:"command,omitempty"`
	Argv       []string          `json:"argv,omitempty"`
	Cwd        string            `json:"cwd,omitempty"`
	Background bool              `json:"background,omitempty"`
	Timeout    int64             `json:"timeout,omitempty"` // 毫秒，0 表示不限
	UID        *uint32           `json:"uid,omitempty"`
	GID        *uint32           `json:"gid,omitempty"`
	Envs       map[string]string `json:"envs,omitempty"`
}

// Validate 检查请求体是否合法。
func (q *RunCommandRequest) Validate() error {
	hasCmd, hasArgv := q.Command != "", len(q.Argv) > 0
	if hasCmd == hasArgv {
		return errors.New("exactly one of command or argv is required")
	}
	if strings.ContainsRune(q.Command, 0) {
		return errors.New("command must not contain NUL")
	}
	if hasArgv {
		if q.Argv[0] == "" {
			return errors.New("argv[0] must not be empty")
		}
		for _, a := range q.Argv {
			if strings.ContainsRune(a, 0) {
				return errors.New("argv must not contain NUL")
			}
		}
	}
	if q.GID != nil && q.UID == nil {
		return errors.New("gid requires uid")
	}
	if q.Timeout < 0 {
		return errors.New("timeout must not be negative")
	}
	return nil
}

func newID() string {
	b := make([]byte, 8)
	_, _ = rand.Read(b)
	return "cmd-" + hex.EncodeToString(b)
}

func shellPath() string {
	if p, err := exec.LookPath("bash"); err == nil {
		return p
	}
	return "/bin/sh"
}

// mergeEnv 以 base 为底，over 里的同名变量覆盖它。
func mergeEnv(base []string, over map[string]string) []string {
	out := make([]string, 0, len(base)+len(over))
	for _, kv := range base {
		k, _, _ := strings.Cut(kv, "=")
		if _, ok := over[k]; !ok {
			out = append(out, kv)
		}
	}
	keys := make([]string, 0, len(over))
	for k := range over {
		keys = append(keys, k)
	}
	sort.Strings(keys)
	for _, k := range keys {
		out = append(out, k+"="+over[k])
	}
	return out
}

// expandCwd 展开 cwd 里的 $NAME / ${NAME} 和开头的 ~。引用了未定义的变量会报错。
func expandCwd(cwd string, env []string) (string, error) {
	if cwd == "" {
		return "", nil
	}
	vars := make(map[string]string, len(env))
	for _, kv := range env {
		if k, v, ok := strings.Cut(kv, "="); ok {
			vars[k] = v
		}
	}
	var missing []string
	out := os.Expand(cwd, func(k string) string {
		v, ok := vars[k]
		if !ok {
			missing = append(missing, k)
		}
		return v
	})
	if len(missing) > 0 {
		return "", fmt.Errorf("cwd references undefined variable(s): %s", strings.Join(missing, ", "))
	}
	if out == "~" || strings.HasPrefix(out, "~/") {
		home, err := os.UserHomeDir()
		if err != nil {
			return "", err
		}
		out = home + out[1:]
	}
	return out, nil
}

// buildCmd 根据请求构造 exec.Cmd。
func (s *Server) buildCmd(ctx context.Context, q *RunCommandRequest) (*exec.Cmd, error) {
	env := mergeEnv(os.Environ(), q.Envs)
	dir, err := expandCwd(q.Cwd, env)
	if err != nil {
		return nil, err
	}
	var cmd *exec.Cmd
	if len(q.Argv) > 0 {
		cmd = exec.CommandContext(ctx, q.Argv[0], q.Argv[1:]...)
	} else {
		cmd = exec.CommandContext(ctx, shellPath(), "-c", q.Command)
	}
	cmd.Env, cmd.Dir = env, dir
	cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true}
	if q.UID != nil {
		gid := *q.UID // 没给 gid 时与 uid 同号
		if q.GID != nil {
			gid = *q.GID
		}
		cmd.SysProcAttr.Credential = &syscall.Credential{Uid: *q.UID, Gid: gid}
	}
	cmd.Cancel = func() error { return syscall.Kill(-cmd.Process.Pid, syscall.SIGKILL) }
	cmd.WaitDelay = s.cfg.WaitDelay
	return cmd, nil
}

func (s *Server) handleCommand(w http.ResponseWriter, r *http.Request) {
	var q RunCommandRequest
	if err := json.NewDecoder(http.MaxBytesReader(w, r.Body, 1<<20)).Decode(&q); err != nil {
		httpx.WriteError(w, http.StatusBadRequest, "INVALID_REQUEST_BODY", "error parsing request: "+err.Error())
		return
	}
	if err := q.Validate(); err != nil {
		httpx.WriteError(w, http.StatusBadRequest, "INVALID_REQUEST_BODY", err.Error())
		return
	}
	if q.Background {
		httpx.WriteError(w, http.StatusNotImplemented, "NOT_IMPLEMENTED", "background commands arrive in O.3")
		return
	}

	ctx := r.Context() // 客户端断开时它会被取消，命令随之被杀
	if q.Timeout > 0 {
		var cancel context.CancelFunc
		ctx, cancel = context.WithTimeout(ctx, time.Duration(q.Timeout)*time.Millisecond)
		defer cancel()
	}
	cmd, err := s.buildCmd(ctx, &q)
	if err != nil {
		httpx.WriteError(w, http.StatusBadRequest, "INVALID_REQUEST_BODY", err.Error())
		return
	}

	stream := newSSE(w)
	stream.Send(Event{Type: EvInit, Text: newID()})
	stdout := newLineWriter(func(t string) { stream.Send(Event{Type: EvStdout, Text: t}) })
	stderr := newLineWriter(func(t string) { stream.Send(Event{Type: EvStderr, Text: t}) })
	cmd.Stdout, cmd.Stderr = stdout, stderr

	start := time.Now()
	runErr := cmd.Run()
	stdout.Close()
	stderr.Close()
	s.finish(stream, classify(ctx, runErr, q.Timeout), time.Since(start))
}

// outcome 描述命令是怎么结束的。
type outcome struct {
	Kind string // ok | timeout | canceled | exit | startfail
	Code *int   // ok 是 0；exit 是退出码（被信号杀死是 -1）；timeout、canceled 是 -1；startfail 为 nil
	Msg  string // 放进 error 事件的 evalue
	// Detail 是给人看的完整描述，比如 "exit status 3" 或 "signal: terminated"；O.3 的状态查询会用到。
	Detail string
}

// classify 把 cmd.Wait 的结果和 context 的状态归纳成一个 outcome。
// 顺序很重要：超时和取消也会让 Wait 返回 ExitError（进程被 SIGKILL 了），必须先看 context。
func classify(ctx context.Context, runErr error, timeoutMS int64) outcome {
	var ee *exec.ExitError
	switch {
	case runErr == nil || errors.Is(runErr, exec.ErrWaitDelay):
		zero := 0
		return outcome{Kind: "ok", Code: &zero}
	case errors.Is(ctx.Err(), context.DeadlineExceeded):
		code := -1
		return outcome{Kind: "timeout", Code: &code, Msg: fmt.Sprintf("timeout after %dms", timeoutMS)}
	case errors.Is(ctx.Err(), context.Canceled):
		code := -1
		return outcome{Kind: "canceled", Code: &code, Msg: "interrupted"}
	case errors.As(runErr, &ee):
		code := ee.ExitCode() // 被信号杀死时是 -1
		return outcome{Kind: "exit", Code: &code, Msg: fmt.Sprint(code), Detail: ee.Error()}
	default: // 根本没跑起来：找不到可执行文件、cwd 不存在、没有权限……
		return outcome{Kind: "startfail", Msg: runErr.Error()}
	}
}

// finish 根据 outcome 发出 error / execution_complete 事件。
func (s *Server) finish(stream *sseStream, o outcome, took time.Duration) {
	ms := took.Milliseconds()
	switch o.Kind {
	case "ok":
		stream.Send(Event{Type: EvComplete, ExitCode: o.Code, ExecutionTime: ms})
	case "canceled":
		// 客户端已经走了，没人接收事件。
	default: // timeout、exit、startfail：先报 error，再收尾（收尾事件不带 exit_code）
		stream.Send(Event{Type: EvError, Error: &EventError{Name: "CommandExecError", Value: o.Msg, ExitCode: o.Code}})
		stream.Send(Event{Type: EvComplete, ExecutionTime: ms})
	}
}
```

**修改 `execd/server.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	Token string
}
```

新：

```go
	Token string
	// WaitDelay 是命令主进程退出后，最多再等多久让它的后代放开输出管道（0 表示 2 秒）。
	WaitDelay time.Duration
}
```

旧：

```go
	s := &Server{cfg: cfg, mux: http.NewServeMux()}
```

新：

```go
	if cfg.WaitDelay == 0 {
		cfg.WaitDelay = 2 * time.Second
	}
	s := &Server{cfg: cfg, mux: http.NewServeMux()}
```

旧：

```go
	s.mux.HandleFunc("GET /ready", s.ready)
```

新：

```go
	s.mux.HandleFunc("GET /ready", s.ready)
	s.mux.HandleFunc("POST /command", s.handleCommand)
```

旧：

```go
	"net/http"
	"strings"
```

新：

```go
	"net/http"
	"strings"
	"time"
```

**第 4 步：测试。** 这一组测试用 `httptest.NewServer`（真的监听端口），而不是 `httptest.NewRecorder`——后者不会真正流式传输，也没法模拟"客户端中途断开"。其中两个测试需要观察**别的进程**是否还活着：`/proc/<pid>/stat` 里状态是 `Z`（僵尸，已死但还没被父进程收尸）也算死了，所以我们自己解析那一行（这是 S.1c 学过的 `/proc` 解析）。

**新建 `execd/command_test.go`**

```go
package execd

import (
	"bufio"
	"context"
	"encoding/json"
	"net/http"
	"net/http/httptest"
	"os"
	"strconv"
	"strings"
	"testing"
	"time"
)

func startServer(t *testing.T, cfg Config) *httptest.Server {
	t.Helper()
	ts := httptest.NewServer(New(cfg).Handler())
	t.Cleanup(ts.Close)
	return ts
}

func post(t *testing.T, ts *httptest.Server, path, body string) *http.Response {
	t.Helper()
	resp, err := http.Post(ts.URL+path, "application/json", strings.NewReader(body))
	if err != nil {
		t.Fatal(err)
	}
	return resp
}

func readEvents(t *testing.T, resp *http.Response) []Event {
	t.Helper()
	defer resp.Body.Close()
	var evs []Event
	sc := bufio.NewScanner(resp.Body)
	sc.Buffer(make([]byte, 1<<20), 1<<20)
	for sc.Scan() {
		if rest, ok := strings.CutPrefix(sc.Text(), "data: "); ok {
			var ev Event
			if err := json.Unmarshal([]byte(rest), &ev); err != nil {
				t.Fatalf("事件不是合法 JSON: %q", rest)
			}
			evs = append(evs, ev)
		}
	}
	return evs
}

func run(t *testing.T, ts *httptest.Server, body string) []Event {
	t.Helper()
	return readEvents(t, post(t, ts, "/command", body))
}

// text 把某个类型的事件的 text 拼起来。
func text(evs []Event, typ string) string {
	var sb strings.Builder
	for _, e := range evs {
		if e.Type == typ {
			sb.WriteString(e.Text)
		}
	}
	return sb.String()
}

func last(evs []Event) Event { return evs[len(evs)-1] }

func TestForegroundStreams(t *testing.T) {
	ts := startServer(t, Config{})
	evs := run(t, ts, `{"command":"echo hello; echo oops >&2"}`)
	if evs[0].Type != EvInit || !strings.HasPrefix(evs[0].Text, "cmd-") {
		t.Fatalf("第一个事件应是带命令 ID 的 init: %+v", evs[0])
	}
	if got := text(evs, EvStdout); got != "hello\n" {
		t.Errorf("stdout = %q", got)
	}
	if got := text(evs, EvStderr); got != "oops\n" {
		t.Errorf("stderr = %q", got)
	}
	l := last(evs)
	if l.Type != EvComplete || l.ExitCode == nil || *l.ExitCode != 0 {
		t.Errorf("成功时最后一个事件应是带 exit_code=0 的 execution_complete: %+v", l)
	}
}

func TestLineEndingsSurviveTheWire(t *testing.T) {
	ts := startServer(t, Config{})
	evs := run(t, ts, `{"argv":["printf","a\\r\\nb\\rc"]}`)
	var parts []string
	for _, e := range evs {
		if e.Type == EvStdout {
			parts = append(parts, e.Text)
		}
	}
	if strings.Join(parts, "") != "a\r\nb\rc" || len(parts) != 3 {
		t.Fatalf("stdout 事件 = %q", parts)
	}
}

func TestNonZeroExit(t *testing.T) {
	ts := startServer(t, Config{})
	evs := run(t, ts, `{"command":"echo before; exit 3"}`)
	var errEv *Event
	for i := range evs {
		if evs[i].Type == EvError {
			errEv = &evs[i]
		}
	}
	if errEv == nil || errEv.Error.Name != "CommandExecError" || errEv.Error.Value != "3" || *errEv.Error.ExitCode != 3 {
		t.Fatalf("error 事件 = %+v", errEv)
	}
	if l := last(evs); l.Type != EvComplete || l.ExitCode != nil {
		t.Errorf("失败时 execution_complete 不应带 exit_code: %+v", l)
	}
	if text(evs, EvStdout) != "before\n" {
		t.Errorf("失败前的输出应保留: %q", text(evs, EvStdout))
	}
}

func TestArgvDoesNotUseShell(t *testing.T) {
	ts := startServer(t, Config{})
	evs := run(t, ts, `{"argv":["echo","$HOME; rm -rf /"]}`)
	if got := text(evs, EvStdout); got != "$HOME; rm -rf /\n" {
		t.Fatalf("argv 不应经过 shell 展开: %q", got)
	}
}

func TestStartFailure(t *testing.T) {
	ts := startServer(t, Config{})
	evs := run(t, ts, `{"argv":["/no/such/binary"]}`)
	var found bool
	for _, e := range evs {
		if e.Type == EvError && e.Error.ExitCode == nil && strings.Contains(e.Error.Value, "no such file") {
			found = true
		}
	}
	if !found {
		t.Fatalf("应有一个不带 exit_code 的 error 事件: %+v", evs)
	}
}

func TestEnvsAndCwd(t *testing.T) {
	ts := startServer(t, Config{})
	dir := t.TempDir()
	body, _ := json.Marshal(map[string]any{
		"command": `echo "$FOO"; pwd -P`,
		"cwd":     "${WS}",
		"envs":    map[string]string{"FOO": "bar", "WS": dir},
	})
	evs := run(t, ts, string(body))
	real, _ := os.Readlink(dir)
	if real == "" {
		real = dir
	}
	want := "bar\n" + real + "\n"
	if got := text(evs, EvStdout); got != want {
		t.Fatalf("stdout = %q，期望 %q", got, want)
	}
}

func TestCwdWithUndefinedVariableIsRejected(t *testing.T) {
	ts := startServer(t, Config{})
	resp := post(t, ts, "/command", `{"command":"pwd","cwd":"$NO_SUCH_VAR_X/src"}`)
	defer resp.Body.Close()
	if resp.StatusCode != 400 {
		t.Fatalf("状态码 = %d，期望 400", resp.StatusCode)
	}
}

func TestValidation(t *testing.T) {
	ts := startServer(t, Config{})
	bad := map[string]string{
		"两个都没给":      `{}`,
		"两个都给了":      `{"command":"a","argv":["b"]}`,
		"argv[0] 为空": `{"argv":[""]}`,
		"gid 没有 uid": `{"command":"id","gid":1}`,
		"负超时":        `{"command":"id","timeout":-1}`,
		"不是 JSON":    `nope`,
	}
	for name, body := range bad {
		t.Run(name, func(t *testing.T) {
			resp := post(t, ts, "/command", body)
			defer resp.Body.Close()
			if resp.StatusCode != 400 {
				t.Fatalf("状态码 = %d，期望 400", resp.StatusCode)
			}
		})
	}
}

// dead 判断进程是否已经不在了（僵尸也算）。仅 Linux。
func dead(pid int) bool {
	b, err := os.ReadFile("/proc/" + strconv.Itoa(pid) + "/stat")
	if err != nil {
		return true
	}
	s := string(b)
	i := strings.LastIndexByte(s, ')')
	return i < 0 || len(s) < i+3 || s[i+2] == 'Z'
}

func waitDead(t *testing.T, pid int, within time.Duration) {
	t.Helper()
	deadline := time.Now().Add(within)
	for time.Now().Before(deadline) {
		if dead(pid) {
			return
		}
		time.Sleep(20 * time.Millisecond)
	}
	t.Fatalf("进程 %d 在 %v 内没有退出", pid, within)
}

func needProc(t *testing.T) {
	t.Helper()
	if _, err := os.Stat("/proc/self/stat"); err != nil {
		t.Skip("需要 /proc（Linux）")
	}
}

func TestTimeoutKillsWholeProcessGroup(t *testing.T) {
	needProc(t)
	ts := startServer(t, Config{WaitDelay: 300 * time.Millisecond})
	start := time.Now()
	// 主 shell 在后台起了一个 sleep 30，然后等它。只杀 shell 的话 sleep 会被留下。
	evs := run(t, ts, `{"command":"sleep 30 & echo $!; wait","timeout":300}`)
	if took := time.Since(start); took > 3*time.Second {
		t.Fatalf("超时后应很快返回，实际 %v", took)
	}
	pid, err := strconv.Atoi(strings.TrimSpace(text(evs, EvStdout)))
	if err != nil {
		t.Fatalf("没拿到后台进程的 pid: %v", err)
	}
	waitDead(t, pid, 2*time.Second)
	var timedOut bool
	for _, e := range evs {
		if e.Type == EvError && strings.HasPrefix(e.Error.Value, "timeout after") && *e.Error.ExitCode == -1 {
			timedOut = true
		}
	}
	if !timedOut {
		t.Errorf("应有 timeout 的 error 事件: %+v", evs)
	}
}

func TestClientDisconnectKillsCommand(t *testing.T) {
	needProc(t)
	ts := startServer(t, Config{})
	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()
	req, _ := http.NewRequestWithContext(ctx, "POST", ts.URL+"/command", strings.NewReader(`{"command":"echo $$; exec sleep 30"}`))
	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	var pid int
	sc := bufio.NewScanner(resp.Body)
	for sc.Scan() {
		rest, ok := strings.CutPrefix(sc.Text(), "data: ")
		if !ok {
			continue
		}
		var ev Event
		_ = json.Unmarshal([]byte(rest), &ev)
		if ev.Type == EvStdout {
			pid, _ = strconv.Atoi(strings.TrimSpace(ev.Text))
			break
		}
	}
	if pid == 0 {
		t.Fatal("没读到命令的 pid")
	}
	cancel() // 模拟客户端断开
	waitDead(t, pid, 3*time.Second)
}

func TestOrphanHoldingPipeDoesNotHangRequest(t *testing.T) {
	needProc(t)
	ts := startServer(t, Config{WaitDelay: 300 * time.Millisecond})
	start := time.Now()
	// 主进程立刻退出，但后台的 sleep 还握着 stdout 管道。
	evs := run(t, ts, `{"command":"(sleep 5 &) ; echo done"}`)
	if took := time.Since(start); took > 3*time.Second {
		t.Fatalf("请求被后台进程拖住了 %v", took)
	}
	if text(evs, EvStdout) != "done\n" {
		t.Errorf("stdout = %q", text(evs, EvStdout))
	}
	if l := last(evs); l.ExitCode == nil || *l.ExitCode != 0 {
		t.Errorf("命令本身成功，应按成功处理: %+v", l)
	}
}

func TestRunAsOtherUser(t *testing.T) {
	if os.Geteuid() != 0 {
		t.Skip("切换用户需要 root")
	}
	ts := startServer(t, Config{})
	evs := run(t, ts, `{"argv":["id","-u"],"cwd":"/","uid":65534,"gid":65534}`)
	if got := strings.TrimSpace(text(evs, EvStdout)); got != "65534" {
		t.Fatalf("id -u = %q（events: %+v）", got, evs)
	}
}

func TestLongLineIsSplitButNotLost(t *testing.T) {
	ts := startServer(t, Config{})
	evs := run(t, ts, `{"command":"head -c 200000 /dev/zero | tr '\\0' x"}`)
	n := 0
	for _, e := range evs {
		if e.Type == EvStdout {
			n++
			if len(e.Text) > maxLine {
				t.Fatalf("事件 %d 字节，超过上限", len(e.Text))
			}
		}
	}
	if got := len(text(evs, EvStdout)); got != 200000 || n < 3 {
		t.Fatalf("总长 %d（期望 200000），事件数 %d（期望 ≥3）", got, n)
	}
}
```

**第 5 步：运行。** 先跑全部测试（超时和断开的测试会真的起子进程再确认它们被杀掉），再用 `curl -N`（`-N` 关闭 curl 自己的输出缓冲）亲眼看流式效果：命令每隔 0.3 秒输出一行，事件也是一条一条到的。

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./execd -count=1 -v -run 'LineWriter|Foreground|LineEndings|NonZero|Argv|StartFailure|EnvsAndCwd|Cwd|Validation|Timeout|Disconnect|Orphan|RunAsOther|LongLine'
```

你应该看到（节选，时间/数字会略有出入）：

```
…（前面省略 26 行）
    --- PASS: TestValidation/gid_没有_uid (0.00s)
    --- PASS: TestValidation/负超时 (0.00s)
=== RUN   TestTimeoutKillsWholeProcessGroup
--- PASS: TestTimeoutKillsWholeProcessGroup (0.30s)
=== RUN   TestClientDisconnectKillsCommand
--- PASS: TestClientDisconnectKillsCommand (0.02s)
=== RUN   TestOrphanHoldingPipeDoesNotHangRequest
--- PASS: TestOrphanHoldingPipeDoesNotHangRequest (0.31s)
=== RUN   TestRunAsOtherUser
--- PASS: TestRunAsOtherUser (0.00s)
=== RUN   TestLongLineIsSplitButNotLost
--- PASS: TestLongLineIsSplitButNotLost (0.01s)
=== RUN   TestLineWriterKeepsLineEndings
=== RUN   TestLineWriterKeepsLineEndings/LF
=== RUN   TestLineWriterKeepsLineEndings/CR_和_CRLF_混合
=== RUN   TestLineWriterKeepsLineEndings/一行被切成多次写入
=== RUN   TestLineWriterKeepsLineEndings/CRLF_被切在两次写入之间
=== RUN   TestLineWriterKeepsLineEndings/没有换行的残段
=== RUN   TestLineWriterKeepsLineEndings/空输入
--- PASS: TestLineWriterKeepsLineEndings (0.00s)
    --- PASS: TestLineWriterKeepsLineEndings/LF (0.00s)
    --- PASS: TestLineWriterKeepsLineEndings/CR_和_CRLF_混合 (0.00s)
    --- PASS: TestLineWriterKeepsLineEndings/一行被切成多次写入 (0.00s)
    --- PASS: TestLineWriterKeepsLineEndings/CRLF_被切在两次写入之间 (0.00s)
    --- PASS: TestLineWriterKeepsLineEndings/没有换行的残段 (0.00s)
    --- PASS: TestLineWriterKeepsLineEndings/空输入 (0.00s)
=== RUN   TestLineWriterSplitsLongLinesOnRuneBoundary
--- PASS: TestLineWriterSplitsLongLinesOnRuneBoundary (0.00s)
PASS
ok  	example.com/miniosb/execd	0.686s
```

运行：

```bash
go test ./... -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
?   	example.com/miniosb/cmd/execd	[no test files]
ok  	example.com/miniosb/execd	0.680s
ok  	example.com/miniosb/internal/httpx	0.004s
```

运行：

```bash
go build -o /tmp/miniosb-bin/execd ./cmd/execd && (/tmp/miniosb-bin/execd -addr 127.0.0.1:44772 2>/dev/null & PID=$!; sleep 0.6; curl -sN -X POST http://127.0.0.1:44772/command -d '{"command":"for i in 1 2 3; do echo tick $i; sleep 0.3; done; echo bad >&2; exit 2"}' | sed 's/"timestamp":[0-9]*/"timestamp":T/'; kill -TERM $PID; wait $PID 2>/dev/null; true)
```

你应该看到（节选，时间/数字会略有出入）：

```
data: {"type":"init","text":"cmd-88c37370bd1830fb","timestamp":T}

data: {"type":"stdout","text":"tick 1\n","timestamp":T}

data: {"type":"stdout","text":"tick 2\n","timestamp":T}

data: {"type":"stdout","text":"tick 3\n","timestamp":T}

data: {"type":"stderr","text":"bad\n","timestamp":T}

data: {"type":"error","timestamp":T,"error":{"ename":"CommandExecError","evalue":"2","exit_code":2}}

data: {"type":"execution_complete","execution_time":913,"timestamp":T}
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 超时后只杀 shell，不杀进程组 | 命令起的子进程继续跑，沙箱里留下孤儿进程；要给命令独立进程组，整组发信号 |
| 先判断 `ExitError` 再看 `ctx.Err()` | 超时被我们 SIGKILL 的进程，`Wait` 返回的也是 `ExitError`；顺序反了，超时会被误报成“退出码 -1” |
| 把“没收到结束事件”当成成功 | 只有 `execution_complete` 带 `exit_code: 0` 才是成功；连接中途断开必须是失败 |
| 字符串里放行 NUL | NUL 混进命令行参数会让参数被悄悄截断；`Validate` 里要拒绝 |
| 输出按块而不是按行切事件 | 拼起来可以对，但丢了换行语义；本课按行切并保留 `\n`/`\r\n`，拼接所有 stdout 等于完整输出 |

## 思考题

1. （原理）为什么命令的 context 要派生自请求的 context？
2. （变形）`command` 和 `argv` 同时给会怎样？为什么要二选一？
3. （场景）有人说“命令明明成功了，客户端却报失败”，你怎么排查？

## 艾宾浩斯复习区

**次日**：不看代码，说出 SSE 的五种事件类型，以及哪一个事件才能证明命令成功。
**第 4 天**：手写一个 `classify`：给定 `ctx.Err()` 和 `Wait` 的错误，返回“超时/取消/非零退出/成功”。

- 答案要点（先自己做，再看答案）
    1. 客户端一断开，就没人看输出了，命令应该跟着终止；把命令的生命周期绑在请求上，取消会自动传播到进程组。
    2. 返回 400。`command` 走 shell，支持管道和重定向；`argv` 不经 shell，参数里有用户输入时不会被注入。同时给就有歧义。
    3. 看是否收到了带 `exit_code: 0` 的 `execution_complete`：缺失通常是连接被中间代理（缓冲或超时）截断，而不是命令失败。

> ⚠️
>
> **需核对**：事件字段按 OpenSandbox execd 规范的主要部分复刻，细节以官方 specs 目录为准。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.1 execd 骨架：HTTP 服务、令牌鉴权与优雅退出](O.1-execd-%E9%AA%A8%E6%9E%B6%EF%BC%9AHTTP-%E6%9C%8D%E5%8A%A1%E3%80%81%E4%BB%A4%E7%89%8C%E9%89%B4%E6%9D%83%E4%B8%8E%E4%BC%98%E9%9B%85%E9%80%80%E5%87%BA.md)　｜　下一篇：[O.3 后台命令：命令表、增量日志、中断与保留期](O.3-%E5%90%8E%E5%8F%B0%E5%91%BD%E4%BB%A4%EF%BC%9A%E5%91%BD%E4%BB%A4%E8%A1%A8%E3%80%81%E5%A2%9E%E9%87%8F%E6%97%A5%E5%BF%97%E3%80%81%E4%B8%AD%E6%96%AD%E4%B8%8E%E4%BF%9D%E7%95%99%E6%9C%9F.md)
