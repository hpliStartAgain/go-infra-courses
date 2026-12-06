# A.9 交互循环：REPL、Ctrl-C 中断与斜杠命令

> 必修 ｜ 建议 120 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 A · P0 必修｜预计 120 分钟｜前置：A.8｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

给 Agent 做终端外壳 REPL。三件事做不好就很难用：Ctrl-C 只中断**这一轮**而不退出程序；中断之后历史必须仍然合法（满足 A.5 的配对规则）；批准提示和主循环共用**同一个**输入流（一个 goroutine 读、其他地方从通道取）。还有流式文本的换行管理和斜杠命令。

## 为什么要有这一课（和你的工作的联系）

任何交互式运维工具（自写的 CLI、巡检控制台）都会遇到“长任务怎么优雅中断”。`signal.Notify` + 派生可取消 `ctx` + 单读者输入，是 Go 里这类工具的标准写法。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `09-a9`。

**这一课做什么。** 前面的 Agent 只能被测试代码调用。现在做它的"外壳"：一个终端交互循环（REPL）。听起来只是"读一行、调一次 `Send`、打印"，但有三件事做不好就会很难用：

1. **Ctrl-C 要有分寸。** Agent 在跑一个 10 分钟的命令时，按 Ctrl-C 应该**只中断这一轮**，而不是退出整个程序、丢掉整段对话；在提示符下按 Ctrl-C 才不该做任何破坏性的事；
2. **中断之后历史必须仍然合法。** 这是最容易出 bug 的地方：被中断时模型可能说了一半，也可能有 `tool_use` 还没有结果。下一次请求如果历史不满足 A.5 的配对规则，API 直接 400，会话就"坏"了；
3. **批准提示和主循环要共用一个输入。** 上一课的 `Approver` 要在 `Send` 的中途向用户提问——它读的必须是同一个终端输入流，不能另起一个 `Scanner`（两个 Scanner 会各自缓存、互相抢字节）。

**关于 Ctrl-C 的底层事实：** 终端在"行模式"（默认）下，按 Ctrl-C 由终端驱动向**前台进程组**发 `SIGINT`。我们的 `bash` 工具（A.7）把命令放进了自己的进程组，所以命令**不会**直接收到这个信号——是我们的程序收到信号，取消 `context`，再由 `cmd.Cancel` 杀掉那个进程组。这是 A.7 设计的回报：中断能 100% 到达我们、由我们决定怎么收场。

**测试怎么做：** REPL 的输入、输出、中断信号都做成可注入的（`io.Reader`、`io.Writer`、`<-chan struct{}`），main 里再把 `os.Stdin`、`os.Stdout`、`signal.Notify` 接上去（A.20）。测试里用 `io.Pipe` 一行一行"打字"，用一个 channel 模拟 Ctrl-C。

**第 1 步：被中断时保留已有的进度。** 之前的 `Send` 在模型调用失败时会把历史退回到调用之前，这对网络错误是对的（重试就好）。但对"用户主动中断"不对：用户看到模型说了半句话就按了 Ctrl-C，那半句话和用户的问题都应该留在对话里，下一轮模型才知道"刚才被打断了"。做法：流式过程中把已经收到的文本攒起来；被取消时，把它加上一句中断标记作为助手消息追加进历史。此时历史的最后一条一定是用户消息（用户的提问，或者一组工具结果），后面接一条助手消息，配对规则仍然成立。

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
resp, err := a.Provider.Stream(ctx, a.request(), llm.Handler{OnText: a.OnText})
if err != nil {
	a.restore(cp) // 只退回这一次调用；之前完成的步骤（可能已经改了文件）要保留
	return Result{}, err
}
```

新：

```go
var partial strings.Builder
h := llm.Handler{OnText: func(s string) {
	partial.WriteString(s)
	if a.OnText != nil {
		a.OnText(s)
	}
}}
resp, err := a.Provider.Stream(ctx, a.request(), h)
if err != nil {
	if ctx.Err() != nil {
		// 用户主动中断：保留他的提问和模型已经说出的半句话，让下一轮模型知道发生了什么。
		a.interrupted(partial.String())
		return Result{}, ctx.Err()
	}
	a.restore(cp) // 其他错误（网络等）：只退回这一次调用；之前完成的步骤（可能已经改了文件）要保留
	return Result{}, err
}
```

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
// account 把一次调用的用量累加进总用量。
```

新：

```go
// interrupted 在历史末尾（一定是用户消息）追加一条助手消息，记录这次回答被用户中断了。
func (a *Agent) interrupted(partial string) {
	const note = "[用户中断了这次回答]"
	text := strings.TrimRight(partial, " \t\n")
	if text == "" {
		text = note
	} else {
		text += "\n" + note
	}
	a.Messages = append(a.Messages, llm.AssistantText(text))
}

// account 把一次调用的用量累加进总用量。
```

**第 2 步：REPL。** 结构：

- 一个 goroutine 专门读输入，把每一行送进 `lines` 通道。主循环和批准提示都从这个通道取行，所以输入流只有一个读者；
- `Run` 的主循环 `select` 三件事：输入来了、Ctrl-C、整体 `ctx` 结束。提示符下的 Ctrl-C 只打印一句提示；
- `turn` 为每一轮对话派生一个可取消的 `ctx`，并起一个小 goroutine 等 Ctrl-C：收到就 `cancel()`。`Send` 里所有阻塞点（模型流、工具、批准提示）都认这个 `ctx`，所以中断可以随时生效；
- **输出的换行管理**：模型的文本是流式输出的，不一定以换行结尾；接下来要打印工具调用或下一个提示符时，必须先补一个换行，否则会粘在同一行。所以包一层 `termWriter` 记住"最后一个字节是不是换行"。用户敲回车后终端自己回显了换行，所以读到一行之后要把状态重置为"在行首"。

**新建 `agent/repl.go`**

```go
package agent

import (
	"bufio"
	"context"
	"errors"
	"fmt"
	"io"
	"sort"
	"strings"
	"sync"
)

// ErrQuit 由斜杠命令返回，表示用户要退出。
var ErrQuit = errors.New("quit")

// Command 是一个斜杠命令。
type Command struct {
	Name string // 不含斜杠
	Help string // 一句话说明，/help 里显示
	Run  func(ctx context.Context, r *REPL, args string) error
}

// termWriter 记住最后一个字节是不是换行，让输出能在需要时补一个换行。并发安全。
type termWriter struct {
	mu      sync.Mutex
	w       io.Writer
	atStart bool
}

func (t *termWriter) Write(p []byte) (int, error) {
	t.mu.Lock()
	defer t.mu.Unlock()
	if len(p) > 0 {
		t.atStart = p[len(p)-1] == '\n'
	}
	return t.w.Write(p)
}

func (t *termWriter) ensureNL() {
	t.mu.Lock()
	start := t.atStart
	t.mu.Unlock()
	if !start {
		t.Write([]byte("\n"))
	}
}

// typed 表示用户刚敲了回车：终端已经回显了换行。
func (t *termWriter) typed() {
	t.mu.Lock()
	t.atStart = true
	t.mu.Unlock()
}

// REPL 是终端交互循环。
type REPL struct {
	Agent *Agent
	// Interrupt 收到值表示用户按了 Ctrl-C。可以为 nil（永远不会中断）。
	Interrupt <-chan struct{}
	// Prompt 是提示符，默认 "> "。
	Prompt string

	in    io.Reader
	out   *termWriter
	lines chan string
	cmds  map[string]Command
}

// NewREPL 创建 REPL，并把 Agent 的显示回调和批准器接到它上面。
func NewREPL(a *Agent, in io.Reader, out io.Writer) *REPL {
	r := &REPL{Agent: a, in: in, out: &termWriter{w: out, atStart: true}, cmds: map[string]Command{}}
	a.OnText = func(s string) { fmt.Fprint(r.out, s) }
	a.OnToolCall = func(_, summary string) {
		r.out.ensureNL()
		fmt.Fprintf(r.out, "● %s\n", summary)
	}
	a.OnToolResult = func(_, output string, isErr bool) {
		r.out.ensureNL()
		fmt.Fprint(r.out, formatResult(output, isErr))
	}
	if a.Permissions != nil && a.Permissions.Approve == nil {
		a.Permissions.Approve = r.approve
	}
	for _, c := range builtinCommands() {
		r.Register(c)
	}
	return r
}

// Register 注册（或覆盖）一个斜杠命令。
func (r *REPL) Register(c Command) { r.cmds[c.Name] = c }

// Printf 向终端输出。斜杠命令用它打印结果。
func (r *REPL) Printf(format string, args ...any) {
	r.out.ensureNL()
	fmt.Fprintf(r.out, format, args...)
}

// formatResult 把工具输出压缩成几行预览：完整输出是给模型看的，人只需要知道发生了什么。
func formatResult(out string, isErr bool) string {
	lines := strings.Split(strings.TrimRight(out, "\n"), "\n")
	const maxLines = 4
	first := "  ⎿ "
	if isErr {
		first = "  ⎿ 错误: "
	}
	var sb strings.Builder
	for i, l := range lines {
		if i == maxLines {
			fmt.Fprintf(&sb, "    … 另有 %d 行\n", len(lines)-maxLines)
			break
		}
		if rs := []rune(l); len(rs) > 160 {
			l = string(rs[:160]) + "…"
		}
		if i == 0 {
			sb.WriteString(first)
		} else {
			sb.WriteString("    ")
		}
		sb.WriteString(l + "\n")
	}
	return sb.String()
}

// startReader 起一个 goroutine 把输入按行送进通道。stop 关闭后它退出，不会泄漏。
func (r *REPL) startReader(stop <-chan struct{}) chan string {
	lines := make(chan string)
	go func() {
		defer close(lines)
		sc := bufio.NewScanner(r.in)
		sc.Buffer(make([]byte, 64*1024), 4<<20)
		for sc.Scan() {
			select {
			case lines <- sc.Text():
			case <-stop:
				return
			}
		}
	}()
	return lines
}

// Run 运行交互循环，直到用户退出（/exit 或 Ctrl-D）或 ctx 结束。
func (r *REPL) Run(ctx context.Context) error {
	stop := make(chan struct{})
	defer close(stop)
	r.lines = r.startReader(stop)
	prompt := r.Prompt
	if prompt == "" {
		prompt = "> "
	}
	for {
		r.out.ensureNL()
		fmt.Fprint(r.out, prompt)
		select {
		case <-ctx.Done():
			return ctx.Err()
		case <-r.Interrupt:
			fmt.Fprint(r.out, "\n（要退出请输入 /exit 或按 Ctrl-D）")
		case line, ok := <-r.lines:
			if !ok { // 输入结束（Ctrl-D）
				fmt.Fprintln(r.out)
				return nil
			}
			r.out.typed()
			if err := r.handle(ctx, strings.TrimSpace(line)); errors.Is(err, ErrQuit) {
				return nil
			} else if err != nil {
				fmt.Fprintf(r.out, "错误: %v\n", err)
			}
		}
	}
}

func (r *REPL) handle(ctx context.Context, line string) error {
	switch {
	case line == "":
		return nil
	case strings.HasPrefix(line, "/"):
		name, args, _ := strings.Cut(line[1:], " ")
		c, ok := r.cmds[name]
		if !ok {
			r.Printf("未知命令 /%s，输入 /help 查看可用命令\n", name)
			return nil
		}
		return c.Run(ctx, r, strings.TrimSpace(args))
	}
	return r.Turn(ctx, line)
}

// Turn 把 text 作为用户消息交给 Agent 跑完一整轮。Ctrl-C 只中断这一轮。
func (r *REPL) Turn(ctx context.Context, text string) error {
	tctx, cancel := context.WithCancel(ctx)
	defer cancel()
	done := make(chan struct{})
	defer close(done) // 先于 cancel 执行
	go func() {
		select {
		case <-r.Interrupt:
			cancel()
		case <-done:
		}
	}()

	_, err := r.Agent.Send(tctx, text)
	r.out.ensureNL()
	switch {
	case err == nil:
	case errors.Is(err, context.Canceled) && ctx.Err() == nil:
		fmt.Fprintln(r.out, "（已中断）")
	case errors.Is(err, ErrMaxTurns):
		fmt.Fprintln(r.out, "（达到单轮最大步数，已停止。输入“继续”可以让它接着做）")
	case ctx.Err() != nil:
		return ctx.Err()
	default:
		fmt.Fprintf(r.out, "错误: %v\n", err)
	}
	return nil
}

// approve 是 REPL 的批准器：从同一个输入通道读用户的回答。
func (r *REPL) approve(ctx context.Context, req ApprovalRequest) (Approval, error) {
	r.out.ensureNL()
	fmt.Fprintf(r.out, "? 允许 %s 吗？ [y]是  [a]以后都允许  [n]否（n 后面可以写理由）: ", req.Summary)
	select {
	case <-ctx.Done():
		return Approval{}, ctx.Err()
	case line, ok := <-r.lines:
		if !ok {
			return Approval{}, io.EOF
		}
		r.out.typed()
		return parseApproval(line), nil
	}
}

// parseApproval 解析用户的回答：y / a / n [理由]；其他任何输入当作"否，并把这句话转告模型"。
func parseApproval(line string) Approval {
	line = strings.TrimSpace(line)
	word, rest, _ := strings.Cut(line, " ")
	switch strings.ToLower(word) {
	case "y", "yes", "是", "好":
		return Approval{Allow: true}
	case "a", "always", "总是", "以后都允许":
		return Approval{Allow: true, Always: true}
	case "n", "no", "否", "不":
		return Approval{Feedback: strings.TrimSpace(rest)}
	}
	return Approval{Feedback: line}
}

func builtinCommands() []Command {
	return []Command{
		{"help", "列出所有命令", func(_ context.Context, r *REPL, _ string) error {
			names := make([]string, 0, len(r.cmds))
			for n := range r.cmds {
				names = append(names, n)
			}
			sort.Strings(names)
			var sb strings.Builder
			for _, n := range names {
				fmt.Fprintf(&sb, "  /%-10s %s\n", n, r.cmds[n].Help)
			}
			r.Printf("可用命令:\n%s", sb.String())
			return nil
		}},
		{"exit", "退出（也可以按 Ctrl-D）", func(context.Context, *REPL, string) error { return ErrQuit }},
		{"quit", "同 /exit", func(context.Context, *REPL, string) error { return ErrQuit }},
		{"clear", "清空对话历史，开始新的对话", func(_ context.Context, r *REPL, _ string) error {
			r.Agent.Messages = nil
			r.Printf("已清空对话\n")
			return nil
		}},
		{"model", "查看或切换模型: /model [名字]", func(_ context.Context, r *REPL, args string) error {
			if args != "" {
				r.Agent.Model = args
			}
			r.Printf("当前模型: %s\n", r.Agent.Model)
			return nil
		}},
		{"mode", "查看或切换权限模式: /mode [default|acceptEdits|plan|bypass]", func(_ context.Context, r *REPL, args string) error {
			a := r.Agent
			if args != "" {
				m, err := ParseMode(args)
				if err != nil {
					return err
				}
				if a.Permissions == nil {
					a.Permissions = &Permissions{Approve: r.approve}
				}
				a.Permissions.Mode = m
			}
			cur := ModeBypass // 没有 Permissions 就等于没有限制
			if a.Permissions != nil {
				cur = a.Permissions.Mode
			}
			r.Printf("当前权限模式: %s\n", cur)
			return nil
		}},
		{"cost", "本次会话累计的 token 用量", func(_ context.Context, r *REPL, _ string) error {
			u := r.Agent.Usage
			r.Printf("输入 %d  输出 %d  缓存写入 %d  缓存读取 %d  (token)\n", u.InputTokens, u.OutputTokens, u.CacheCreationInputTokens, u.CacheReadInputTokens)
			return nil
		}},
		{"tools", "列出可用的工具", func(_ context.Context, r *REPL, _ string) error {
			r.Printf("工具: %s\n", strings.Join(r.Agent.Tools.Names(), ", "))
			return nil
		}},
	}
}
```

**第 3 步：测试。** 先写两个小工具：一个线程安全的输出缓冲（REPL 在别的 goroutine 里写，测试在这里读），带"等到输出里出现某句话"的轮询；一个把 REPL 跑在后台、用 `io.Pipe` 一行行"打字"的 harness。

测试覆盖：普通对话、工具显示、斜杠命令、批准流程，以及最重要的——**三种 Ctrl-C**：模型说话中、工具执行中、提示符下。前两种之后，都要验证**历史仍然合法，并且下一轮对话能继续**。

**新建 `agent/repl_test.go`**

```go
package agent

import (
	"bytes"
	"context"
	"fmt"
	"io"
	"os"
	"path/filepath"
	"strings"
	"sync"
	"testing"
	"time"

	"example.com/miniagent/llm"
)

// syncBuf 是线程安全的输出缓冲，可以等待某段输出出现。
type syncBuf struct {
	mu sync.Mutex
	b  bytes.Buffer
}

func (s *syncBuf) Write(p []byte) (int, error) {
	s.mu.Lock()
	defer s.mu.Unlock()
	return s.b.Write(p)
}

func (s *syncBuf) String() string {
	s.mu.Lock()
	defer s.mu.Unlock()
	return s.b.String()
}

func (s *syncBuf) waitFor(t *testing.T, sub string) {
	t.Helper()
	for deadline := time.Now().Add(5 * time.Second); time.Now().Before(deadline); time.Sleep(10 * time.Millisecond) {
		if strings.Contains(s.String(), sub) {
			return
		}
	}
	t.Fatalf("等不到输出 %q，目前的输出:\n%s", sub, s.String())
}

// harness 在后台运行 REPL，测试通过管道"打字"，通过 channel 按 Ctrl-C。
type harness struct {
	t    *testing.T
	in   *io.PipeWriter
	out  *syncBuf
	intr chan struct{}
	done chan error
	a    *Agent
}

func startREPL(t *testing.T, a *Agent) *harness {
	t.Helper()
	pr, pw := io.Pipe()
	out := &syncBuf{}
	r := NewREPL(a, pr, out)
	intr := make(chan struct{}, 1)
	r.Interrupt = intr
	done := make(chan error, 1)
	go func() { done <- r.Run(context.Background()) }()
	t.Cleanup(func() { pw.Close() })
	return &harness{t, pw, out, intr, done, a}
}

func (h *harness) type_(line string) { fmt.Fprintln(h.in, line) }
func (h *harness) ctrlC()            { h.intr <- struct{}{} }

func (h *harness) exit() {
	h.t.Helper()
	h.type_("/exit")
	select {
	case err := <-h.done:
		if err != nil {
			h.t.Fatal(err)
		}
	case <-time.After(5 * time.Second):
		h.t.Fatal("Run 没有退出")
	}
}

func TestREPLBasicTurnAndExit(t *testing.T) {
	a, s := newAgent(llm.Say("你好，我是 miniagent。"))
	var out syncBuf
	r := NewREPL(a, strings.NewReader("你好\n\n   \n/exit\n不会被处理\n"), &out)
	if err := r.Run(context.Background()); err != nil {
		t.Fatal(err)
	}
	if !strings.Contains(out.String(), "> 你好，我是 miniagent。\n> ") {
		t.Fatalf("流式文本之后应该换行再出现下一个提示符: %q", out.String())
	}
	if len(s.Requests()) != 1 || len(a.Messages) != 2 {
		t.Fatalf("空行不该触发请求; /exit 之后的输入不该被处理: %d 次请求", len(s.Requests()))
	}
}

func TestREPLEndsOnEOF(t *testing.T) {
	a, _ := newAgent()
	var out syncBuf
	if err := NewREPL(a, strings.NewReader(""), &out).Run(context.Background()); err != nil {
		t.Fatalf("Ctrl-D 应该正常退出: %v", err)
	}
}

func TestREPLShowsToolCalls(t *testing.T) {
	f := newFiles(t, map[string]string{"a.txt": "l1\nl2\nl3\nl4\nl5\nl6\n"})
	a, _ := newAgent(llm.SayAndCall("我来读一下。", "read_file", `{"path":"a.txt"}`), llm.CallTool("read_file", `{"path":"nope"}`), llm.Say("读完了"))
	a.Tools = NewRegistry(ReadFileTool(f))
	var out syncBuf
	_ = NewREPL(a, strings.NewReader("读文件\n/exit\n"), &out).Run(context.Background())
	got := out.String()
	for _, want := range []string{"我来读一下。\n● read_file(a.txt)\n  ⎿ ", "l1\n", "… 另有 2 行\n", "● read_file(nope)\n  ⎿ 错误: 文件不存在", "读完了\n"} {
		if !strings.Contains(got, want) {
			t.Errorf("输出里缺少 %q:\n%s", want, got)
		}
	}
}

func TestREPLSlashCommands(t *testing.T) {
	f := newFiles(t, nil)
	a, s := newAgent(llm.Say("hi"))
	a.Tools = NewRegistry(FileTools(f)...)
	var out syncBuf
	input := strings.Join([]string{"hi", "/model claude-test", "/mode plan", "/mode", "/mode yolo", "/cost", "/tools", "/nope", "/help", "/clear", "/exit"}, "\n") + "\n"
	if err := NewREPL(a, strings.NewReader(input), &out).Run(context.Background()); err != nil {
		t.Fatal(err)
	}
	got := out.String()
	for _, want := range []string{"当前模型: claude-test", "当前权限模式: plan", "未知的权限模式", "工具: read_file,", "未知命令 /nope", "/help", "/clear", "已清空对话"} {
		if !strings.Contains(got, want) {
			t.Errorf("输出里缺少 %q:\n%s", want, got)
		}
	}
	if !strings.Contains(got, "输入 ") || a.Model != "claude-test" || a.Permissions.Mode != ModePlan || len(a.Messages) != 0 {
		t.Fatalf("model=%q mode=%v msgs=%d", a.Model, a.Permissions.Mode, len(a.Messages))
	}
	_ = s
}

func TestREPLApprovalFlow(t *testing.T) {
	f := newFiles(t, nil)
	a, _ := newAgent(
		llm.CallTool("write_file", `{"path":"x.txt","content":"1"}`), llm.Say("被拒绝了"),
		llm.CallTool("write_file", `{"path":"x.txt","content":"2"}`), llm.Say("写好了"),
		llm.CallTool("write_file", `{"path":"y.txt","content":"3"}`), llm.Say("又写好了"),
	)
	a.Tools = NewRegistry(FileTools(f)...)
	a.Permissions = &Permissions{WS: f.WS}
	var out syncBuf
	// 输入：第 1 轮的提问；对第一次批准回答 n+理由；第 2 轮提问；对批准回答 a；第 3 轮提问（不会再问）。
	input := "写文件\nn 先别写，给我看方案\n再试一次\na\n再写一个\n/exit\n"
	if err := NewREPL(a, strings.NewReader(input), &out).Run(context.Background()); err != nil {
		t.Fatal(err)
	}
	mustValid(t, a)
	if n := strings.Count(out.String(), "? 允许"); n != 2 {
		t.Fatalf("应该只问 2 次（第 3 次被“以后都允许”覆盖），实际 %d:\n%s", n, out.String())
	}
	denied := a.Messages[2].Content[0]
	if !denied.IsError || !strings.Contains(denied.Content, "先别写，给我看方案") {
		t.Fatalf("用户的理由应该转告模型: %+v", denied)
	}
	for p, want := range map[string]string{"x.txt": "2", "y.txt": "3"} {
		if b, _ := os.ReadFile(filepath.Join(f.WS.Root, p)); string(b) != want {
			t.Errorf("%s = %q，期望 %q", p, b, want)
		}
	}
}

func TestParseApproval(t *testing.T) {
	for in, want := range map[string]Approval{
		"y":             {Allow: true},
		"YES":           {Allow: true},
		"a":             {Allow: true, Always: true},
		"n":             {},
		"n 太危险了":        {Feedback: "太危险了"},
		"":              {},
		"改成写到 docs 目录里": {Feedback: "改成写到 docs 目录里"},
	} {
		if got := parseApproval(in); got != want {
			t.Errorf("parseApproval(%q) = %+v，期望 %+v", in, got, want)
		}
	}
}

// ---- Ctrl-C ----

func TestInterruptWhileModelIsTalking(t *testing.T) {
	a, _ := newAgent(
		llm.Step{Text: "让我想想怎么", Wait: true}, // 说了半句话，然后一直阻塞，直到被取消
		llm.Say("好的，我们重新来。"),
	)
	h := startREPL(t, a)
	h.type_("帮我重构")
	h.out.waitFor(t, "让我想想怎么")
	h.ctrlC()
	h.out.waitFor(t, "（已中断）")

	// 历史：用户的提问 + 半句话和中断标记。合法，并且没有丢掉用户的提问。
	mustValid(t, a)
	if len(a.Messages) != 2 || a.Messages[0].Text() != "帮我重构" || !strings.Contains(a.Messages[1].Text(), "让我想想怎么\n[用户中断了这次回答]") {
		t.Fatalf("%+v", a.Messages)
	}
	// 中断之后继续对话：两条用户消息之间隔着助手消息，没有连续同角色。
	h.type_("继续")
	h.out.waitFor(t, "好的，我们重新来。")
	h.exit()
	mustValid(t, a)
	roles := ""
	for _, m := range a.Messages {
		roles += string(m.Role)[:1]
	}
	if roles != "uaua" {
		t.Fatalf("角色应该交替: %s", roles)
	}
}

func TestInterruptBeforeAnyOutput(t *testing.T) {
	a, _ := newAgent(llm.Step{Wait: true})
	h := startREPL(t, a)
	h.type_("hello")
	time.Sleep(50 * time.Millisecond)
	h.ctrlC()
	h.out.waitFor(t, "（已中断）")
	h.exit()
	if len(a.Messages) != 2 || a.Messages[1].Text() != "[用户中断了这次回答]" {
		t.Fatalf("%+v", a.Messages)
	}
	mustValid(t, a)
}

func TestInterruptWhileToolRuns(t *testing.T) {
	a, _ := newAgent(
		llm.CallTool("bash", `{"command":"sleep 30"}`),
		llm.Say("好的，那个命令被我停掉了。"),
	)
	a.Tools = NewRegistry(BashTool(&Bash{Dir: t.TempDir()}))
	h := startREPL(t, a)
	h.type_("跑个很慢的命令")
	h.out.waitFor(t, "● bash(sleep 30)")
	start := time.Now()
	h.ctrlC()
	h.out.waitFor(t, "（已中断）")
	if time.Since(start) > 3*time.Second {
		t.Fatal("中断之后应该很快回到提示符")
	}
	// 被中断的 tool_use 有对应的 tool_result（标记为错误），历史合法。
	mustValid(t, a)
	res := a.Messages[2].Content[0]
	if !res.IsError || !strings.Contains(res.Content, "中断") {
		t.Fatalf("%+v", res)
	}
	// 下一句话合并进最后那条用户消息（tool_result 在前），而不是产生连续两条用户消息。
	h.type_("继续")
	h.out.waitFor(t, "好的，那个命令被我停掉了。")
	h.exit()
	mustValid(t, a)
	if last := a.Messages[2]; len(a.Messages) != 4 || len(last.Content) != 2 || last.Content[0].Type != llm.TypeToolResult || last.Content[1].Text != "继续" {
		t.Fatalf("%+v", a.Messages)
	}
}

func TestInterruptWhileWaitingForApproval(t *testing.T) {
	f := newFiles(t, nil)
	a, _ := newAgent(llm.CallTool("write_file", `{"path":"x.txt","content":"1"}`))
	a.Tools = NewRegistry(FileTools(f)...)
	a.Permissions = &Permissions{WS: f.WS}
	h := startREPL(t, a)
	h.type_("写文件")
	h.out.waitFor(t, "? 允许 write_file(x.txt)")
	h.ctrlC() // 在批准提示上按 Ctrl-C：等于不批准，并中断这一轮
	h.out.waitFor(t, "（已中断）")
	h.exit()
	mustValid(t, a)
	if _, err := os.Stat(filepath.Join(f.WS.Root, "x.txt")); err == nil {
		t.Fatal("没批准的操作不该执行")
	}
}

func TestInterruptAtPromptDoesNotExit(t *testing.T) {
	a, _ := newAgent()
	h := startREPL(t, a)
	h.ctrlC()
	h.out.waitFor(t, "Ctrl-D")
	select {
	case err := <-h.done:
		t.Fatalf("提示符下的 Ctrl-C 不该退出: %v", err)
	case <-time.After(100 * time.Millisecond):
	}
	h.exit()
}
```

**第 4 步：运行。** `-race` 很重要：输出缓冲、中断 goroutine、读输入 goroutine 都在并发工作。

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./agent -v -count=1 -race -run 'REPL|ParseApproval|Interrupt'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestCancelDuringToolsFillsInterruptedResults
--- PASS: TestCancelDuringToolsFillsInterruptedResults (0.00s)
=== RUN   TestAgentApproverInterrupted
--- PASS: TestAgentApproverInterrupted (0.00s)
=== RUN   TestREPLBasicTurnAndExit
--- PASS: TestREPLBasicTurnAndExit (0.00s)
=== RUN   TestREPLEndsOnEOF
--- PASS: TestREPLEndsOnEOF (0.00s)
=== RUN   TestREPLShowsToolCalls
--- PASS: TestREPLShowsToolCalls (0.01s)
=== RUN   TestREPLSlashCommands
--- PASS: TestREPLSlashCommands (0.00s)
=== RUN   TestREPLApprovalFlow
--- PASS: TestREPLApprovalFlow (0.01s)
=== RUN   TestParseApproval
--- PASS: TestParseApproval (0.00s)
=== RUN   TestInterruptWhileModelIsTalking
--- PASS: TestInterruptWhileModelIsTalking (0.03s)
=== RUN   TestInterruptBeforeAnyOutput
--- PASS: TestInterruptBeforeAnyOutput (0.06s)
=== RUN   TestInterruptWhileToolRuns
--- PASS: TestInterruptWhileToolRuns (0.04s)
=== RUN   TestInterruptWhileWaitingForApproval
--- PASS: TestInterruptWhileWaitingForApproval (0.02s)
=== RUN   TestInterruptAtPromptDoesNotExit
--- PASS: TestInterruptAtPromptDoesNotExit (0.11s)
PASS
ok  	example.com/miniagent/agent	1.329s
```

运行：

```bash
go test ./... -race -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniagent/agent	4.829s
ok  	example.com/miniagent/llm	1.187s
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 批准提示另起一个 `bufio.Scanner` 读 stdin | 两个 Scanner 抢输入，各缓冲一部分，行丢失或顺序错乱；输入流只能有一个读者 |
| Ctrl-C 直接退出进程 | 10 分钟的长任务和整段对话一起丢掉 |
| 中断后不修补历史 | 被中断时可能有 `tool_use` 没有结果，下一次请求 400；要补上中断标记和缺失的结果 |
| 流式文本不管换行 | 下一行工具提示或提示符粘在模型输出末尾；要记住“最后一个字节是否换行” |
| REPL 测试不开 `-race` | 输出缓冲、中断 goroutine、读输入 goroutine 并发读写，竞争不会在普通运行里暴露 |

## 思考题

1. （原理）为什么要一个 goroutine 专门读输入、其余地方从 `lines` 通道取？
2. （变形）Ctrl-C 恰好落在“提示符下”和“模型说话中”，行为分别是什么？为什么不同？
3. （场景）工具执行到一半被 Ctrl-C，历史里这条 `tool_use` 怎么办？
4. （设计）斜杠命令为什么由 REPL 处理而不是交给模型？

## 艾宾浩斯复习区

**次日**：说出 REPL 要做好的三件事，以及每件对应的机制。

**第 4 天**：画出一次“用户输入→Send→被 Ctrl-C 中断→回到提示符”的时序，标出哪里取消 `ctx`、哪里修补历史。

- 答案要点（先自己做，再看答案）
    1. 终端输入是一个流；谁都能读就会互相抢字节。单读者 + 通道让主循环和批准提示天然串行化，也方便 `select` 同时等输入和 Ctrl-C。
    2. 提示符下只打印一句提示（没有可中断的东西）；模型说话中取消这一轮的 `ctx`，Agent 回滚/修补历史后回到提示符，会话继续。
    3. 补一条对应的 `tool_result`（标记为被中断，`is_error`），再加一条中断说明，使历史满足配对规则，下一轮才能继续。
    4. 它们是对程序自身的控制（清空、查看、恢复）；交给模型既慢又花钱，还可能被模型误解。内置命令也应优先于后面课里的技能名。

> ⚠️
>
> **需核对**：信号与终端行为在 Linux 实测；Windows 终端和 macOS 的控制台差异未验证。测试用 `io.Pipe` 模拟“打字”，不等同于真实 TTY 行为。
>
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 Anthropic API 的字段、模型名、窗口大小、缓存规则以官方文档为准，来源链接未逐条在线核对。

---

上一篇：[A.8 权限系统：模式、规则与用户批准](A.8-%E6%9D%83%E9%99%90%E7%B3%BB%E7%BB%9F%EF%BC%9A%E6%A8%A1%E5%BC%8F%E3%80%81%E8%A7%84%E5%88%99%E4%B8%8E%E7%94%A8%E6%88%B7%E6%89%B9%E5%87%86.md)　｜　下一篇：[A.10 系统提示词、项目记忆（MINIAGENT.md）与提示词缓存](A.10-%E7%B3%BB%E7%BB%9F%E6%8F%90%E7%A4%BA%E8%AF%8D%E3%80%81%E9%A1%B9%E7%9B%AE%E8%AE%B0%E5%BF%86%EF%BC%88MINIAGENT.md%EF%BC%89%E4%B8%8E%E6%8F%90%E7%A4%BA%E8%AF%8D%E7%BC%93%E5%AD%98.md)
