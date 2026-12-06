# O.3 后台命令：命令表、增量日志、中断与保留期

> 必修 ｜ 建议 90 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 90 分钟｜前置：O.2｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

后台命令：`POST /command` 带 `background: true` 立刻返回命令 ID，命令脱离请求独立运行；`GET /command/status/{id}` 查状态，`GET /command/{id}/logs?cursor=N` **增量**拉日志（像文件里 seek），`DELETE /command` 优雅中断（SIGTERM → 宽限期 → SIGKILL）；完成记录保留一段时间再清理，运行中的永远不删。新增三块基础设施：命令表 `registry`、有上限的日志缓冲 `logBuffer`、优雅中断。

## 为什么要有这一课（和你的工作的联系）

长任务 + 增量日志 + 可中断，是几乎所有“任务执行平台”的共同形状（CI、批处理、Notebook 内核）。游标式增量读取和“有上限的缓冲”也是你排查日志丢失/内存暴涨时最该怀疑的两处。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `03-o3`。
**这一课做什么。** 前台命令的输出要求调用方一直连着。但 agent 常常要启动一个**长时间运行**的东西——开发服务器、`pip install`、训练脚本——然后继续干别的事，过一会儿回来看它跑得怎么样了。这就需要**后台命令**：

- `POST /command` 带 `"background": true`：命令在 execd 里**脱离请求**独立运行，请求立刻返回；
- `GET /command/status/{id}`：查它是否还在运行、退出码、开始和结束时间；
- `GET /command/{id}/logs?cursor=N`：增量拉取日志——"我上次读到第 N 行，把之后的给我"，像在文件里 `seek`；
- `DELETE /command?id=...`：中断它；
- 完成后的记录保留一段时间（OpenSandbox 是至少 24 小时），再由定时清理删掉；**运行中的永远不删**。

新增三块基础设施：

1. **命令表 `registry`**：所有命令（前台、后台）都登记在里面，状态可查；
2. **有上限的日志缓冲 `logBuffer`**：后台命令的 stdout+stderr 合并存进去，按行号读取；
3. **优雅中断**：先发 `SIGTERM` 给整个进程组，给一小段宽限期，进程还不退就 `SIGKILL`。

**第 1 步：日志缓冲。** 几个设计决定：

- **只返回"完整的行"**：命令正在运行时，末尾可能有一行还没写完（比如 `printf "loading..."`）。如果把这半行返回给调用方，下次这一行补全了，同一个行号的内容就变了，增量读取就会出现重复或错位。所以运行中只返回以 `\\n` 结尾的行，命令结束后才把最后那半行也放出来。
- **行号语义**（与 OpenSandbox 的 execd 规范一致）：`cursor=N` 返回**行号大于 N** 的行；响应头 `EXECD-COMMANDS-TAIL-CURSOR` 是目前最后一行的行号，下次请求直接把它当 `cursor` 用；一行都没有时是 `-1`（调用方这时不带 `cursor` 即可）。
- **总量有上限**：一个 `yes` 命令一分钟能写出几个 GB，不能全存内存。超过上限后丢弃后面的输出，并在日志里留一行说明，免得调用方以为命令没输出了。
- `Write` 永远返回成功：如果日志满了就返回错误，`os/exec` 会把它当成"写 stdout 失败"而中止命令——因为日志满了而杀死用户的命令是不对的。

**新建 `execd/logbuf.go`**

```go
package execd

import (
	"strings"
	"sync"
)

const truncNote = "\n[execd: log limit reached, further output discarded]\n"

// logBuffer 保存后台命令的合并输出（stdout 和 stderr），按行读取。
type logBuffer struct {
	mu        sync.Mutex
	data      []byte
	limit     int
	truncated bool
}

func newLogBuffer(limit int) *logBuffer { return &logBuffer{limit: limit} }

// Write 永远返回成功：日志满了只是丢弃后面的内容，不能让命令因此失败。
func (b *logBuffer) Write(p []byte) (int, error) {
	b.mu.Lock()
	defer b.mu.Unlock()
	if b.truncated {
		return len(p), nil
	}
	if room := b.limit - len(b.data); len(p) > room {
		b.data = append(b.data, p[:room]...)
		b.data = append(b.data, truncNote...)
		b.truncated = true
		return len(p), nil
	}
	b.data = append(b.data, p...)
	return len(p), nil
}

// Read 返回行号大于 after 的所有行（after 为 -1 表示从头），以及当前最后一行的行号（没有行时为 -1）。
// 命令还在运行（finished 为 false）时，末尾没有换行符的半行不算数。
func (b *logBuffer) Read(after int, finished bool) (string, int) {
	b.mu.Lock()
	s := string(b.data)
	b.mu.Unlock()

	lines := strings.SplitAfter(s, "\n")
	if n := len(lines); n > 0 && (lines[n-1] == "" || (!finished && !strings.HasSuffix(lines[n-1], "\n"))) {
		lines = lines[:n-1] // 最后一个元素要么是空串，要么是还没写完的半行
	}
	last := len(lines) - 1
	start := after + 1
	if start > len(lines) {
		start = len(lines)
	}
	return strings.Join(lines[start:], ""), last
}
```

**新建 `execd/logbuf_test.go`**

```go
package execd

import (
	"strings"
	"testing"
)

func TestLogBufferReadSemantics(t *testing.T) {
	b := newLogBuffer(1 << 20)
	if txt, last := b.Read(-1, false); txt != "" || last != -1 {
		t.Fatalf("空日志: %q %d", txt, last)
	}
	b.Write([]byte("a\nb\npart"))
	txt, last := b.Read(-1, false)
	if txt != "a\nb\n" || last != 1 {
		t.Fatalf("运行中不应返回半行: %q %d", txt, last)
	}
	if txt, last = b.Read(1, false); txt != "" || last != 1 {
		t.Fatalf("没有新行: %q %d", txt, last)
	}
	b.Write([]byte("ial\nc\n"))
	if txt, last = b.Read(1, false); txt != "partial\nc\n" || last != 3 {
		t.Fatalf("增量读取: %q %d", txt, last)
	}
	b.Write([]byte("tail-without-newline"))
	if txt, last = b.Read(3, true); txt != "tail-without-newline" || last != 4 {
		t.Fatalf("结束后应包含最后的半行: %q %d", txt, last)
	}
}

func TestLogBufferLimit(t *testing.T) {
	b := newLogBuffer(100)
	n, err := b.Write([]byte(strings.Repeat("x", 80) + "\n" + strings.Repeat("y", 500)))
	if err != nil || n != 581 {
		t.Fatalf("Write 必须报告全部写入: %d %v", n, err)
	}
	b.Write([]byte("more"))
	txt, _ := b.Read(-1, true)
	if len(txt) > 100+len(truncNote) || !strings.HasSuffix(txt, truncNote) {
		t.Fatalf("超限后应截断并留下说明，实际 %d 字节: %q", len(txt), txt[len(txt)-60:])
	}
}
```

**第 2 步：命令表。** `command` 记录一条命令的全部信息，`registry` 是 `id → command` 的并发安全 map。

要点：

- **锁的顺序**：`registry.sweep` 持有 `registry.mu` 时去拿每个 `command.mu`；别的地方永远不会"持有 `command.mu` 再去拿 `registry.mu`"。全局约定一个加锁顺序，就不会死锁。
- **`terminate` 的两段式**：先 `SIGTERM` 整个进程组（负的 pid），让程序有机会清理（flush、删临时文件、通知子进程）；再用 `time.AfterFunc` 安排一个定时的 `cancel()`——它会触发 O.2 里设置的 `cmd.Cancel`，对整个进程组发 `SIGKILL`。进程如果在宽限期内就退出了，这个延迟的 `cancel()` 只是个无害的空操作。
- **`finish` 只能调用一次**，它写入退出信息并把 `running` 置 false；`status()` 在同一把锁里读，所以不会读到"running 还是 true，但 exit_code 已经有了"这样的中间状态。

**新建 `execd/registry.go`**

```go
package execd

import (
	"context"
	"strings"
	"sync"
	"syscall"
	"time"
)

// CommandStatus 是 GET /command/status/{id} 的响应。
type CommandStatus struct {
	ID         string  `json:"id"`
	Content    string  `json:"content"`
	Running    bool    `json:"running"`
	ExitCode   *int    `json:"exit_code"`
	Error      string  `json:"error,omitempty"`
	StartedAt  string  `json:"started_at"`
	FinishedAt *string `json:"finished_at"`
}

// command 是命令表里的一条记录（前台、后台命令都有）。
type command struct {
	id         string
	content    string
	background bool
	startedAt  time.Time
	log        *logBuffer         // 只有后台命令有；创建后、登记前设置，之后只读
	cancel     context.CancelFunc // 同上

	mu         sync.Mutex
	pid        int
	running    bool
	exitCode   *int
	errMsg     string
	finishedAt time.Time
}

func newCommand(q *RunCommandRequest, background bool) *command {
	content := q.Command
	if len(q.Argv) > 0 {
		content = strings.Join(q.Argv, " ")
	}
	return &command{id: newID(), content: content, background: background, startedAt: time.Now(), running: true}
}

func (c *command) setPID(pid int) {
	c.mu.Lock()
	c.pid = pid
	c.mu.Unlock()
}

// finish 记录命令的结束，只应调用一次。
func (c *command) finish(o outcome, at time.Time) {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.running, c.exitCode, c.finishedAt = false, o.Code, at
	if o.Kind != "ok" {
		c.errMsg = o.Msg
		if o.Detail != "" {
			c.errMsg = o.Detail
		}
	}
}

func (c *command) status() CommandStatus {
	c.mu.Lock()
	defer c.mu.Unlock()
	st := CommandStatus{
		ID: c.id, Content: c.content, Running: c.running, ExitCode: c.exitCode,
		Error: c.errMsg, StartedAt: c.startedAt.UTC().Format(time.RFC3339),
	}
	if !c.running {
		f := c.finishedAt.UTC().Format(time.RFC3339)
		st.FinishedAt = &f
	}
	return st
}

// terminate 先 SIGTERM 整个进程组，grace 之后还没退出就 SIGKILL。命令没在运行则什么也不做。
func (c *command) terminate(grace time.Duration) bool {
	c.mu.Lock()
	pid, running := c.pid, c.running
	c.mu.Unlock()
	if !running || pid == 0 {
		return false
	}
	_ = syscall.Kill(-pid, syscall.SIGTERM)
	time.AfterFunc(grace, c.cancel) // cancel 会触发 cmd.Cancel：对整个进程组 SIGKILL
	return true
}

// registry 是 id → command 的并发安全表。
type registry struct {
	mu   sync.Mutex
	cmds map[string]*command
}

func newRegistry() *registry { return &registry{cmds: make(map[string]*command)} }

func (r *registry) add(c *command) {
	r.mu.Lock()
	r.cmds[c.id] = c
	r.mu.Unlock()
}

func (r *registry) get(id string) *command {
	r.mu.Lock()
	defer r.mu.Unlock()
	return r.cmds[id]
}

// sweep 删除已结束超过 keep 的记录，返回删除的数量。运行中的永远不删。
func (r *registry) sweep(now time.Time, keep time.Duration) int {
	r.mu.Lock()
	defer r.mu.Unlock()
	n := 0
	for id, c := range r.cmds {
		c.mu.Lock()
		old := !c.running && now.Sub(c.finishedAt) > keep
		c.mu.Unlock()
		if old {
			delete(r.cmds, id)
			n++
		}
	}
	return n
}
```

**第 3 步：后台运行与三个接口。**

`runBackground` 的关键是 **context 的来源**：前台命令的 context 派生自 `r.Context()`（请求结束它就取消，命令跟着被杀）；后台命令必须**脱离请求**，所以从 `context.Background()` 派生，只受超时和 `DELETE` 控制。

流程是：先 `cmd.Start()`，**起不来就直接报错**（找不到可执行文件、cwd 不存在），再起一个 goroutine `cmd.Wait()` 等它结束并登记结果。调用方收到的 SSE 响应只有两个事件：`init`（带命令 ID）和一个**不带 `exit_code`** 的 `execution_complete`——后者表示"启动成功"，而不是"命令成功"，所以不能带退出码。

`cmd.Stdout` 和 `cmd.Stderr` 赋成**同一个** `logBuffer`：`os/exec` 发现两者相同时，会让子进程的 stdout 和 stderr 共用同一根管道，所以两路输出在日志里的先后顺序就是它们真实产生的顺序。如果是两个不同的 Writer，两根管道分别由两个 goroutine 搬运，顺序就无法保证了。

**新建 `execd/bg.go`**

```go
package execd

import (
	"context"
	"io"
	"net/http"
	"strconv"
	"time"

	"example.com/miniosb/internal/httpx"
)

// runBackground 启动一个脱离请求的后台命令，立即返回"已启动"。
func (s *Server) runBackground(w http.ResponseWriter, q *RunCommandRequest) {
	var ctx context.Context
	var cancel context.CancelFunc
	if q.Timeout > 0 {
		ctx, cancel = context.WithTimeout(context.Background(), time.Duration(q.Timeout)*time.Millisecond)
	} else {
		ctx, cancel = context.WithCancel(context.Background())
	}
	cmd, err := s.buildCmd(ctx, q)
	if err != nil {
		cancel()
		httpx.WriteError(w, http.StatusBadRequest, "INVALID_REQUEST_BODY", err.Error())
		return
	}
	c := newCommand(q, true)
	c.log, c.cancel = newLogBuffer(s.cfg.LogLimit), cancel
	s.reg.add(c)
	cmd.Stdout, cmd.Stderr = c.log, c.log // 同一个 Writer：两路输出共用一根管道，顺序有保证

	startErr := cmd.Start()
	stream := newSSE(w)
	stream.Send(Event{Type: EvInit, Text: c.id})
	if startErr != nil {
		o := classify(ctx, startErr, q.Timeout)
		c.finish(o, time.Now())
		cancel()
		s.finish(stream, o, 0)
		return
	}
	c.setPID(cmd.Process.Pid)
	go func() {
		err := cmd.Wait()
		c.finish(classify(ctx, err, q.Timeout), time.Now())
		cancel()
	}()
	stream.Send(Event{Type: EvComplete}) // 启动确认：故意不带 exit_code
}

// routeCommandGet 手动分发 /command/status/{id} 和 /command/{id}/logs。
// 这两个模式在 Go 1.22+ 的 ServeMux 里会冲突（"/command/status/logs" 两个都匹配，且谁都不比谁更具体），
// 注册时直接 panic，所以合并成一个模式，自己看第一段是不是 "status"。
func (s *Server) routeCommandGet(w http.ResponseWriter, r *http.Request) {
	a, b := r.PathValue("a"), r.PathValue("b")
	switch {
	case a == "status":
		r.SetPathValue("id", b)
		s.handleStatus(w, r)
	case b == "logs":
		r.SetPathValue("id", a)
		s.handleLogs(w, r)
	default:
		httpx.WriteError(w, http.StatusNotFound, "NOT_FOUND", "no such route")
	}
}

func (s *Server) handleStatus(w http.ResponseWriter, r *http.Request) {
	c := s.reg.get(r.PathValue("id"))
	if c == nil {
		httpx.WriteError(w, http.StatusNotFound, "COMMAND_NOT_FOUND", "no such command")
		return
	}
	httpx.WriteJSON(w, http.StatusOK, c.status())
}

func (s *Server) handleLogs(w http.ResponseWriter, r *http.Request) {
	c := s.reg.get(r.PathValue("id"))
	if c == nil {
		httpx.WriteError(w, http.StatusNotFound, "COMMAND_NOT_FOUND", "no such command")
		return
	}
	if c.log == nil {
		httpx.WriteError(w, http.StatusBadRequest, "NOT_BACKGROUND", "logs are only kept for background commands; use the SSE stream for foreground ones")
		return
	}
	after := -1
	if v := r.URL.Query().Get("cursor"); v != "" {
		n, err := strconv.Atoi(v)
		if err != nil || n < 0 {
			httpx.WriteError(w, http.StatusBadRequest, "INVALID_CURSOR", "cursor must be a non-negative integer")
			return
		}
		after = n
	}
	text, last := c.log.Read(after, !c.status().Running)
	w.Header().Set("Content-Type", "text/plain; charset=utf-8")
	w.Header().Set("EXECD-COMMANDS-TAIL-CURSOR", strconv.Itoa(last))
	_, _ = io.WriteString(w, text)
}

// handleInterrupt 中断一个命令。对已经结束的命令是空操作（幂等），仍然返回 200。
func (s *Server) handleInterrupt(w http.ResponseWriter, r *http.Request) {
	id := r.URL.Query().Get("id")
	if id == "" {
		httpx.WriteError(w, http.StatusBadRequest, "MISSING_QUERY_PARAMETER", "id is required")
		return
	}
	c := s.reg.get(id)
	if c == nil {
		httpx.WriteError(w, http.StatusNotFound, "COMMAND_NOT_FOUND", "no such command")
		return
	}
	c.terminate(s.cfg.KillGrace)
	httpx.WriteJSON(w, http.StatusOK, map[string]string{"status": "ok"})
}

// RunJanitor 每隔 every 清理一次已结束且过了保留期的命令记录，直到 ctx 结束。
func (s *Server) RunJanitor(ctx context.Context, every time.Duration) {
	t := time.NewTicker(every)
	defer t.Stop()
	for {
		select {
		case <-ctx.Done():
			return
		case now := <-t.C:
			s.reg.sweep(now, s.cfg.Retention)
		}
	}
}
```

**踩坑预告：路由冲突。** OpenSandbox 的接口是 `GET /command/status/{id}` 和 `GET /command/{id}/logs`。在 gin 里这没问题，但 Go 1.22+ 的 `ServeMux` 会在**注册时直接 panic**：路径 `/command/status/logs` 两个模式都匹配，而且谁也不比谁更具体，标准库拒绝替你做选择。我们的做法是只注册一个 `GET /command/{a}/{b}`，在 `routeCommandGet` 里自己看第一段是不是 `status`。（也可以把 API 改成 `/command/{id}/status` 回避，但这里我们要和原版接口保持一致。）这个 panic 是我第一次敲这节课时真实撞上的。

**第 4 步：把它们接进 `Server` 和 `POST /command`。** 对前台命令也要改三处：登记进命令表（这样 `init` 事件给出的 ID 随时可查状态、可中断）；context 要能被 `DELETE` 取消（所以总是先包一层 `WithCancel`）；用 `Start` + `Wait` 代替 `Run`，在两步之间记下 pid（`terminate` 需要它）。

**修改 `execd/server.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	WaitDelay time.Duration
}
```

新：

```go
	WaitDelay time.Duration
	// KillGrace 是中断命令时，SIGTERM 之后等多久再 SIGKILL（0 表示 3 秒）。
	KillGrace time.Duration
	// Retention 是已结束命令的记录保留多久（0 表示 24 小时）。
	Retention time.Duration
	// LogLimit 是每个后台命令最多保存多少字节日志（0 表示 8 MiB）。
	LogLimit int
}
```

旧：

```go
	mux *http.ServeMux
}
```

新：

```go
	mux *http.ServeMux
	reg *registry
}
```

旧：

```go
	s := &Server{cfg: cfg, mux: http.NewServeMux()}
```

新：

```go
	if cfg.KillGrace == 0 {
		cfg.KillGrace = 3 * time.Second
	}
	if cfg.Retention == 0 {
		cfg.Retention = 24 * time.Hour
	}
	if cfg.LogLimit == 0 {
		cfg.LogLimit = 8 << 20
	}
	s := &Server{cfg: cfg, mux: http.NewServeMux(), reg: newRegistry()}
```

旧：

```go
	s.mux.HandleFunc("POST /command", s.handleCommand)
```

新：

```go
	s.mux.HandleFunc("POST /command", s.handleCommand)
	s.mux.HandleFunc("DELETE /command", s.handleInterrupt)
	s.mux.HandleFunc("GET /command/{a}/{b}", s.routeCommandGet)
```

**修改 `execd/command.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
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
```

新：

```go
	if q.Background {
		s.runBackground(w, &q)
		return
	}

	// r.Context() 在客户端断开时被取消，命令随之被杀；再包一层 WithCancel，让 DELETE /command 也能取消它。
	ctx, cancel := context.WithCancel(r.Context())
	defer cancel()
	if q.Timeout > 0 {
		var stop context.CancelFunc
		ctx, stop = context.WithTimeout(ctx, time.Duration(q.Timeout)*time.Millisecond)
		defer stop()
	}
```

旧：

```go
	stream := newSSE(w)
	stream.Send(Event{Type: EvInit, Text: newID()})
```

新：

```go
	c := newCommand(&q, false)
	c.cancel = cancel
	s.reg.add(c)
	stream := newSSE(w)
	stream.Send(Event{Type: EvInit, Text: c.id})
```

旧：

```go
	runErr := cmd.Run()
	stdout.Close()
	stderr.Close()
	s.finish(stream, classify(ctx, runErr, q.Timeout), time.Since(start))
```

新：

```go
	runErr := cmd.Start()
	if runErr == nil {
		c.setPID(cmd.Process.Pid)
		runErr = cmd.Wait()
	}
	stdout.Close()
	stderr.Close()
	o := classify(ctx, runErr, q.Timeout)
	c.finish(o, time.Now())
	s.finish(stream, o, time.Since(start))
```

**修改 `cmd/execd/main.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	srv := &http.Server{
		Addr:              *addr,
		Handler:           execd.New(execd.Config{Token: token}).Handler(),
		ReadHeaderTimeout: 10 * time.Second,
	}

	ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
	defer stop()
```

新：

```go
	d := execd.New(execd.Config{Token: token})
	srv := &http.Server{
		Addr:              *addr,
		Handler:           d.Handler(),
		ReadHeaderTimeout: 10 * time.Second,
	}

	ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
	defer stop()
	go d.RunJanitor(ctx, time.Hour) // 每小时清理一次过期的命令记录
```

**第 5 步：测试。** 重点验证几件"不明显但很重要"的事：

- 请求结束后命令**仍然活着**（后台的意义）；
- 日志增量读取**不丢不重**：边跑边按游标拉，拼起来必须等于完整输出；
- 运行中半行不外露；
- 优雅中断，以及进程忽略 `SIGTERM` 时升级为 `SIGKILL`；
- 保留期清理不会误删运行中的命令。

**新建 `execd/bg_test.go`**

```go
package execd

import (
	"context"
	"net/http"
	"net/http/httptest"
	"strconv"
	"strings"
	"testing"
	"time"
)

func startBG(t *testing.T, ts *httptest.Server, body string) string {
	t.Helper()
	evs := run(t, ts, body)
	if evs[0].Type != EvInit {
		t.Fatalf("第一个事件应是 init: %+v", evs)
	}
	return evs[0].Text
}

func getStatus(t *testing.T, ts *httptest.Server, id string) CommandStatus {
	t.Helper()
	resp, err := http.Get(ts.URL + "/command/status/" + id)
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	if resp.StatusCode != 200 {
		t.Fatalf("status 状态码 = %d", resp.StatusCode)
	}
	var st CommandStatus
	decode(t, resp, &st)
	return st
}

func waitFinished(t *testing.T, ts *httptest.Server, id string, within time.Duration) CommandStatus {
	t.Helper()
	deadline := time.Now().Add(within)
	for time.Now().Before(deadline) {
		if st := getStatus(t, ts, id); !st.Running {
			return st
		}
		time.Sleep(20 * time.Millisecond)
	}
	t.Fatalf("命令 %s 在 %v 内没有结束", id, within)
	return CommandStatus{}
}

// getLogs 读取日志；cursor 为 -1 表示不带 cursor 参数。
func getLogs(t *testing.T, ts *httptest.Server, id string, cursor int) (string, int) {
	t.Helper()
	url := ts.URL + "/command/" + id + "/logs"
	if cursor >= 0 {
		url += "?cursor=" + strconv.Itoa(cursor)
	}
	resp, err := http.Get(url)
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	last, err := strconv.Atoi(resp.Header.Get("EXECD-COMMANDS-TAIL-CURSOR"))
	if err != nil {
		t.Fatalf("缺少 EXECD-COMMANDS-TAIL-CURSOR 头 (状态码 %d)", resp.StatusCode)
	}
	var sb strings.Builder
	buf := make([]byte, 4096)
	for {
		n, err := resp.Body.Read(buf)
		sb.Write(buf[:n])
		if err != nil {
			break
		}
	}
	return sb.String(), last
}

func interrupt(t *testing.T, ts *httptest.Server, id string) {
	t.Helper()
	req, _ := http.NewRequestWithContext(context.Background(), "DELETE", ts.URL+"/command?id="+id, nil)
	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		t.Fatal(err)
	}
	resp.Body.Close()
	if resp.StatusCode != 200 {
		t.Fatalf("DELETE 状态码 = %d", resp.StatusCode)
	}
}

func TestBackgroundAcknowledgesImmediately(t *testing.T) {
	ts := startServer(t, Config{})
	start := time.Now()
	evs := run(t, ts, `{"command":"sleep 30","background":true}`)
	if took := time.Since(start); took > time.Second {
		t.Fatalf("后台命令应立即返回，用了 %v", took)
	}
	if len(evs) != 2 || evs[0].Type != EvInit || evs[1].Type != EvComplete || evs[1].ExitCode != nil {
		t.Fatalf("应只有 init 和不带 exit_code 的 execution_complete: %+v", evs)
	}
	id := evs[0].Text
	// 请求已经结束，命令必须还活着。
	if st := getStatus(t, ts, id); !st.Running || st.FinishedAt != nil {
		t.Fatalf("请求结束后命令应仍在运行: %+v", st)
	}
	interrupt(t, ts, id)
	waitFinished(t, ts, id, 3*time.Second)
}

func TestBackgroundLifecycleAndLogs(t *testing.T) {
	ts := startServer(t, Config{})
	id := startBG(t, ts, `{"command":"echo line1; echo err1 >&2; echo line2; exit 4","background":true}`)
	st := waitFinished(t, ts, id, 3*time.Second)
	if st.ExitCode == nil || *st.ExitCode != 4 || st.Error != "exit status 4" || st.FinishedAt == nil {
		t.Fatalf("状态 = %+v", st)
	}
	txt, last := getLogs(t, ts, id, -1)
	if txt != "line1\nerr1\nline2\n" || last != 2 {
		t.Fatalf("日志 = %q，tail cursor = %d", txt, last)
	}
	if txt, last = getLogs(t, ts, id, 1); txt != "line2\n" || last != 2 {
		t.Fatalf("cursor=1 应只返回第 2 行之后: %q %d", txt, last)
	}
}

func TestIncrementalLogsNeitherLoseNorRepeat(t *testing.T) {
	ts := startServer(t, Config{})
	id := startBG(t, ts, `{"command":"for i in 1 2 3 4 5 6; do echo n$i; sleep 0.08; done","background":true}`)
	var got strings.Builder
	cursor := -1
	deadline := time.Now().Add(5 * time.Second)
	for time.Now().Before(deadline) {
		txt, last := getLogs(t, ts, id, cursor)
		got.WriteString(txt)
		cursor = last
		if !getStatus(t, ts, id).Running {
			txt, _ = getLogs(t, ts, id, cursor) // 结束后再取一次，拿到最后几行
			got.WriteString(txt)
			break
		}
		time.Sleep(50 * time.Millisecond)
	}
	if got.String() != "n1\nn2\nn3\nn4\nn5\nn6\n" {
		t.Fatalf("增量拼接结果 = %q", got.String())
	}
}

func TestRunningCommandHidesPartialLine(t *testing.T) {
	ts := startServer(t, Config{})
	id := startBG(t, ts, `{"command":"printf partial; sleep 0.5; echo -done","background":true}`)
	time.Sleep(150 * time.Millisecond)
	if txt, last := getLogs(t, ts, id, -1); txt != "" || last != -1 {
		t.Fatalf("运行中的半行不应外露: %q %d", txt, last)
	}
	waitFinished(t, ts, id, 3*time.Second)
	if txt, _ := getLogs(t, ts, id, -1); txt != "partial-done\n" {
		t.Fatalf("结束后的日志 = %q", txt)
	}
}

func TestInterruptIsGraceful(t *testing.T) {
	ts := startServer(t, Config{})
	id := startBG(t, ts, `{"command":"sleep 30","background":true}`)
	start := time.Now()
	interrupt(t, ts, id)
	st := waitFinished(t, ts, id, 3*time.Second)
	if st.ExitCode == nil || *st.ExitCode != -1 || st.Error != "signal: terminated" {
		t.Fatalf("应因 SIGTERM 退出: %+v", st)
	}
	if time.Since(start) > time.Second {
		t.Errorf("优雅中断不应等到宽限期结束")
	}
	interrupt(t, ts, id) // 对已结束的命令再中断：幂等，仍然 200
}

func TestInterruptEscalatesToKill(t *testing.T) {
	ts := startServer(t, Config{KillGrace: 300 * time.Millisecond})
	// 这个 shell 忽略 SIGTERM；只有宽限期之后的 SIGKILL 能杀掉它。
	id := startBG(t, ts, `{"command":"trap '' TERM; while true; do sleep 0.1; done","background":true}`)
	time.Sleep(100 * time.Millisecond)
	interrupt(t, ts, id)
	st := waitFinished(t, ts, id, 3*time.Second)
	if st.ExitCode == nil || *st.ExitCode != -1 {
		t.Fatalf("应被强制杀死: %+v", st)
	}
}

func TestBackgroundTimeout(t *testing.T) {
	ts := startServer(t, Config{})
	id := startBG(t, ts, `{"command":"sleep 30","background":true,"timeout":200}`)
	st := waitFinished(t, ts, id, 3*time.Second)
	if st.ExitCode == nil || *st.ExitCode != -1 || st.Error != "timeout after 200ms" {
		t.Fatalf("状态 = %+v", st)
	}
}

func TestBackgroundStartFailure(t *testing.T) {
	ts := startServer(t, Config{})
	evs := run(t, ts, `{"argv":["/no/such/binary"],"background":true}`)
	if len(evs) < 2 || evs[1].Type != EvError {
		t.Fatalf("启动失败应当有 error 事件: %+v", evs)
	}
	st := getStatus(t, ts, evs[0].Text)
	if st.Running || st.ExitCode != nil || !strings.Contains(st.Error, "no such file") {
		t.Fatalf("状态 = %+v", st)
	}
}

func TestForegroundCommandsAreQueryable(t *testing.T) {
	ts := startServer(t, Config{})
	evs := run(t, ts, `{"command":"echo hi"}`)
	id := evs[0].Text
	st := getStatus(t, ts, id)
	if st.Running || st.ExitCode == nil || *st.ExitCode != 0 || st.Content != "echo hi" {
		t.Fatalf("状态 = %+v", st)
	}
	resp, err := http.Get(ts.URL + "/command/" + id + "/logs")
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	if resp.StatusCode != 400 {
		t.Fatalf("前台命令没有日志，应 400，得到 %d", resp.StatusCode)
	}
}

func TestForegroundCanBeInterrupted(t *testing.T) {
	ts := startServer(t, Config{})
	resp, err := http.Post(ts.URL+"/command", "application/json", strings.NewReader(`{"command":"sleep 30"}`))
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	buf := make([]byte, 512)
	n, _ := resp.Body.Read(buf) // 读到 init 事件
	ev := parseEvent(t, string(buf[:n]))
	time.Sleep(100 * time.Millisecond)
	interrupt(t, ts, ev.Text)
	waitFinished(t, ts, ev.Text, 3*time.Second)
}

func TestUnknownIDsAre404(t *testing.T) {
	ts := startServer(t, Config{})
	for _, p := range []string{"/command/status/cmd-nope", "/command/cmd-nope/logs"} {
		resp, _ := http.Get(ts.URL + p)
		resp.Body.Close()
		if resp.StatusCode != 404 {
			t.Errorf("GET %s = %d，期望 404", p, resp.StatusCode)
		}
	}
	req, _ := http.NewRequest("DELETE", ts.URL+"/command?id=cmd-nope", nil)
	resp, _ := http.DefaultClient.Do(req)
	resp.Body.Close()
	if resp.StatusCode != 404 {
		t.Errorf("DELETE 未知 id = %d，期望 404", resp.StatusCode)
	}
	req, _ = http.NewRequest("DELETE", ts.URL+"/command", nil)
	resp, _ = http.DefaultClient.Do(req)
	resp.Body.Close()
	if resp.StatusCode != 400 {
		t.Errorf("DELETE 缺 id = %d，期望 400", resp.StatusCode)
	}
}

func TestLogLimitOverHTTP(t *testing.T) {
	ts := startServer(t, Config{LogLimit: 100})
	id := startBG(t, ts, `{"command":"head -c 5000 /dev/zero | tr '\\0' x; echo","background":true}`)
	waitFinished(t, ts, id, 3*time.Second)
	txt, _ := getLogs(t, ts, id, -1)
	if len(txt) > 100+len(truncNote) || !strings.HasSuffix(txt, truncNote) {
		t.Fatalf("日志 %d 字节，应被截断并带说明", len(txt))
	}
}

func TestSweepKeepsRunningAndRecent(t *testing.T) {
	r := newRegistry()
	now := time.Now()
	mk := func(running bool, finished time.Time) *command {
		c := newCommand(&RunCommandRequest{Command: "x"}, false)
		c.running, c.finishedAt = running, finished
		r.add(c)
		return c
	}
	oldDone := mk(false, now.Add(-48*time.Hour))
	recent := mk(false, now.Add(-time.Hour))
	running := mk(true, time.Time{}) // 运行了很久也不能删
	if n := r.sweep(now, 24*time.Hour); n != 1 {
		t.Fatalf("应只删 1 条，实际 %d", n)
	}
	if r.get(oldDone.id) != nil || r.get(recent.id) == nil || r.get(running.id) == nil {
		t.Fatal("只应删掉过期且已结束的那条")
	}
}

func TestStatusIsRaceFreeWithFinish(t *testing.T) {
	c := newCommand(&RunCommandRequest{Command: "x"}, true)
	done := make(chan struct{})
	go func() {
		defer close(done)
		for i := 0; i < 1000; i++ {
			st := c.status()
			if !st.Running && st.ExitCode == nil {
				t.Error("running=false 时必须已经有退出码（读到了中间状态）")
				return
			}
		}
	}()
	zero := 0
	c.finish(outcome{Kind: "ok", Code: &zero}, time.Now())
	<-done
}
```

测试文件里用到了两个小辅助函数 `decode` 和 `parseEvent`（把 JSON / 一条 SSE 文本解出来），放在一个单独的测试辅助文件里，不属于本课要学的内容，原样敲入即可：

**新建 `execd/helpers_test.go`**

```go
package execd

import (
	"encoding/json"
	"net/http"
	"strings"
	"testing"
)

func decode(t *testing.T, resp *http.Response, v any) {
	t.Helper()
	if err := json.NewDecoder(resp.Body).Decode(v); err != nil {
		t.Fatal(err)
	}
}

// parseEvent 从一段 SSE 文本（可能含多个事件）里解出第一个事件。
func parseEvent(t *testing.T, s string) Event {
	t.Helper()
	for _, line := range strings.Split(s, "\n") {
		if rest, ok := strings.CutPrefix(line, "data: "); ok {
			var ev Event
			if err := json.Unmarshal([]byte(rest), &ev); err != nil {
				t.Fatalf("事件不是合法 JSON: %q", rest)
			}
			return ev
		}
	}
	t.Fatalf("没有找到 data 行: %q", s)
	return Event{}
}
```

**第 6 步：运行。** 全部测试之后，用 `curl` 演示完整的"后台启动 → 增量拉日志 → 查状态 → 中断"流程。注意日志的 `cursor` 是怎么接力的：第一次不带，之后用上一次响应头里的 `Execd-Commands-Tail-Cursor`。

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./... -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
?   	example.com/miniosb/cmd/execd	[no test files]
ok  	example.com/miniosb/execd	2.560s
ok  	example.com/miniosb/internal/httpx	0.006s
```

运行：

```bash
go build -o /tmp/miniosb-bin/execd ./cmd/execd && (/tmp/miniosb-bin/execd -addr 127.0.0.1:44772 2>/dev/null & PID=$!; sleep 0.6; B=http://127.0.0.1:44772; ID=$(curl -s -X POST $B/command -d '{"command":"for i in 1 2 3 4 5; do echo step $i; sleep 0.3; done","background":true}' | sed -n 's/.*"text":"\(cmd-[0-9a-f]*\)".*/\1/p' | head -1); echo "命令 ID: ${ID:0:8}…"; sleep 0.7; echo "--- 第一次拉日志（不带 cursor）:"; curl -si "$B/command/$ID/logs" | tr -d '\r' | grep -iE '^execd-commands|^step'; echo "--- 第二次拉日志（cursor=1）:"; curl -si "$B/command/$ID/logs?cursor=1" | tr -d '\r' | grep -iE '^execd-commands|^step'; sleep 1.2; echo "--- 状态:"; curl -s "$B/command/status/$ID" | sed 's/"id":"[^"]*"/"id":"…"/; s/"started_at":"[^"]*"/"started_at":"…"/; s/"finished_at":"[^"]*"/"finished_at":"…"/'; echo "--- 再启动一个 sleep 然后中断:"; ID2=$(curl -s -X POST $B/command -d '{"command":"sleep 60","background":true}' | sed -n 's/.*"text":"\(cmd-[0-9a-f]*\)".*/\1/p' | head -1); curl -s -X DELETE "$B/command?id=$ID2"; sleep 0.3; curl -s "$B/command/status/$ID2" | sed 's/"id":"[^"]*"/"id":"…"/; s/"started_at":"[^"]*"/"started_at":"…"/; s/"finished_at":"[^"]*"/"finished_at":"…"/'; kill -TERM $PID; wait $PID 2>/dev/null; true)
```

你应该看到（节选，时间/数字会略有出入）：

```
命令 ID: cmd-80e9…
--- 第一次拉日志（不带 cursor）:
Execd-Commands-Tail-Cursor: 2
step 1
step 2
step 3
--- 第二次拉日志（cursor=1）:
Execd-Commands-Tail-Cursor: 2
step 3
--- 状态:
{"id":"…","content":"for i in 1 2 3 4 5; do echo step $i; sleep 0.3; done","running":false,"exit_code":0,"started_at":"…","finished_at":"…"}
--- 再启动一个 sleep 然后中断:
{"status":"ok"}
{"id":"…","content":"sleep 60","running":false,"exit_code":-1,"error":"signal: terminated","started_at":"…","finished_at":"…"}
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 后台命令的 context 仍派生自 `r.Context()` | 请求一结束命令就被杀；后台命令必须从 `context.Background()` 派生，只受超时和 `DELETE` 控制 |
| 日志缓冲没有上限 | 一个刷屏的命令能把 execd 内存撑爆；缓冲必须有界，并且读者要能知道自己落后被丢弃了多少 |
| 增量读取丢行或重复 | 游标必须“不丢不重”：按游标拉的片段拼起来要等于完整输出（测试里就这么断言） |
| 清理时删掉仍在运行的命令记录 | 调用方就查不到状态了；清理只删已完成且过了保留期的 |
| 中断只发 SIGKILL | 进程没有机会清理；先 SIGTERM、给宽限期，再 SIGKILL |

## 思考题

1. （原理）为什么日志用“行号游标”而不是“字节偏移”？
2. （变形）命令已完成但记录还在保留期内，`DELETE` 它应该怎样？
3. （场景）用户反馈“后台任务跑着跑着没了”，你怎么查？

## 艾宾浩斯复习区

**次日**：不看代码，说出后台命令比前台命令多出的三个接口，以及游标怎么接力。
**第 4 天**：手写一个有上限的行缓冲：`Append(line)`、`ReadFrom(cursor)`，并说明落后被丢弃时返回什么。

- 答案要点（先自己做，再看答案）
    1. 调用方关心“我读到第几行”，缓冲有上限时行号还能表达“最老的几行已被丢弃”；字节偏移在丢弃和行边界上都更难对齐。
    2. 幂等地返回成功或明确的“已结束”，不能报错也不能重复发信号；对已结束的进程发信号没有意义。
    3. 先看状态里的退出码和结束时间，区分是自己退出、被超时杀、还是被 `DELETE`；再看 execd 自己有没有重启（重启会丢掉内存里的命令表）。

> ⚠️
>
> **需核对**：保留期（至少 24 小时）等数值取自 OpenSandbox 的约定，本课实现可配置，以官方为准。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.2 前台命令：POST /command 与 SSE 流式输出](O.2-%E5%89%8D%E5%8F%B0%E5%91%BD%E4%BB%A4%EF%BC%9APOST-command-%E4%B8%8E-SSE-%E6%B5%81%E5%BC%8F%E8%BE%93%E5%87%BA.md)　｜　下一篇：[O.4 文件与目录 API：原子写入、Range 下载、权限与搜索](O.4-%E6%96%87%E4%BB%B6%E4%B8%8E%E7%9B%AE%E5%BD%95-API%EF%BC%9A%E5%8E%9F%E5%AD%90%E5%86%99%E5%85%A5%E3%80%81Range-%E4%B8%8B%E8%BD%BD%E3%80%81%E6%9D%83%E9%99%90%E4%B8%8E%E6%90%9C%E7%B4%A2.md)
