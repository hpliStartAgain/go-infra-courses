# A.18 钩子（Hooks）：用你自己的脚本约束和扩展 Agent

> 进阶 ｜ 建议 120 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 A · P1 进阶｜预计 120 分钟｜前置：A.17｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

权限系统只能是通用的“放行/询问/拒绝”；团队规则却很具体（`.go` 必须 gofmt、不碰 `migrations/`、提交前必须跑测试）。**钩子**在生命周期固定位置运行**用户自己配置的 shell 命令**，由**退出码**决定拦不拦：提示词是“请你这样做”，钩子是“你只能这样做”。四个事件：`PreToolUse`（权限检查之前，bypass 模式下也生效）、`PostToolUse`、`UserPromptSubmit`、`Stop`；退出码 2 阻止，其他失败只警告（fail-open）；子代理继承工具钩子。

## 为什么要有这一课（和你的工作的联系）

这就是你熟悉的 admission webhook / pre-commit / CI 门禁的 Agent 版：策略不写在提示词里，而是写成外部可执行的检查。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `18-a18`。

**这一课做什么。** 权限系统（A.8）回答"这个操作能不能做"，但它只能是通用的：放行、询问、拒绝。真实团队的规则是具体的：

- "写完 `.go` 文件必须是 gofmt 过的"；
- "不要碰 `migrations/` 目录"；
- "提交前必须跑过测试"；
- "每次提问前，先把当前 git 分支告诉模型"。

这些规则不应该写进提示词（模型可能忘、可能理解偏），也不值得为每一条改 Agent 的 Go 代码。**钩子**是答案：在 Agent 生命周期的固定位置，运行**用户自己配置的 shell 命令**，由命令的**退出码**决定要不要拦、要不要把反馈送回给模型。**提示词是"请你这样做"，钩子是"你只能这样做"。**

## 协议（本课程的简化版）

| 事件 | 触发时机 | `matcher` | 退出码 0 | 退出码 2 | 其他退出码 / 超时 |
| --- | --- | --- | --- | --- | --- |
| `PreToolUse` | 工具执行**之前**（早于权限检查） | 按工具名 | 放行 | **阻止**这次调用；stderr 作为原因告诉模型 | 警告，**不阻止** |
| `PostToolUse` | 工具执行**之后**（无论成败） | 按工具名 | 无事 | 把 stderr 作为反馈**追加**到工具结果后面 | 警告 |
| `UserPromptSubmit` | 用户提交提示、尚未发给模型 | 无 | stdout 作为附加上下文随提示一起发出 | **丢弃**这条提示，向用户显示原因 | 警告 |
| `Stop` | 模型准备结束这一轮 | 无 | 结束 | **不许结束**：stderr 作为一条新消息发给模型，让它继续 | 警告 |

命令从 **stdin** 收到一个 JSON（事件名、工具名、工具参数、工具输出、当前目录……），环境变量 `MINIAGENT_PROJECT_DIR` 是工作目录。几个设计决定值得单独讲：

1. **为什么用退出码 2，而不是 1 表示"阻止"？** 因为 1 是"脚本自己出错了"的默认退出码（语法错误、命令找不到是 127、`set -e` 触发是 1）。如果 1 就阻止，一个写错的日志脚本就会让整个 Agent 瘫痪。所以出错 = **警告但放行**（fail-open），只有脚本**明确**选择 2 才阻止。代价：**安全相关的钩子要自己保证出错也阻止**，比如脚本开头写 `trap 'exit 2' ERR`；
2. **PreToolUse 在权限检查之前。** 钩子阻止的操作不该再去打扰用户"是否允许"，而且**即使在 bypass 模式下钩子也生效**——bypass 放行的是"需要询问"的操作，不是"被规则禁止"的操作；
3. **Stop 钩子要防死循环。** 一个永远 exit 2 的 Stop 钩子会让 Agent 永远停不下来。两层保险：输入里带 `stop_hook_active`（第二次起为 true，脚本可以据此放行）；Agent 自己最多接受 3 次"不许结束"，之后强行结束；
4. **子代理继承 Pre/PostToolUse 钩子，但不继承 UserPromptSubmit 和 Stop。** 如果子代理不继承工具钩子，模型只要把"改文件"委托给 `task`，就绕过了你的规则——这是一个真实的绕过路径。而 UserPromptSubmit 是给"用户的提示"准备的，子代理的任务说明不是用户的提示；
5. **钩子在宿主机上运行，不进沙箱**（A.19 的沙箱只包住 `bash` 工具）。它们是**你写的、你信任的**代码，用你的权限执行。所以：**绝不要自动加载来自陌生仓库的项目级钩子配置**——克隆一个仓库就等于让它在你的机器上执行任意命令。A.20 会把钩子配置限定为用户级设置；
6. 钩子的环境变量同样经过 `CleanEnv`，不会带上 `ANTHROPIC_API_KEY` 之类的密钥。

> 这是**简化版**协议，和 Claude Code 的设置格式相近但**不保证兼容**（后者还支持用 JSON 输出做更细的决定、异步钩子等，细节 需核对）。
> 

## 第 1 步：配置、匹配和执行

**新建 `agent/hooks.go`**

```go
package agent

import (
	"bytes"
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"maps"
	"os/exec"
	"path"
	"slices"
	"strings"
	"syscall"
	"time"
)

// 钩子事件。
const (
	EventPreToolUse       = "PreToolUse"
	EventPostToolUse      = "PostToolUse"
	EventUserPromptSubmit = "UserPromptSubmit"
	EventStop             = "Stop"
)

// hookEvents 是所有事件，按显示顺序。
var hookEvents = []string{EventPreToolUse, EventPostToolUse, EventUserPromptSubmit, EventStop}

func isToolEvent(ev string) bool { return ev == EventPreToolUse || ev == EventPostToolUse }

const (
	defaultHookTimeout = 60 * time.Second
	// MaxStopContinuations 是一次 Send 里最多接受几次 Stop 钩子的“不许结束”。
	MaxStopContinuations = 3
)

// HookCommand 是一条要执行的 shell 命令。
type HookCommand struct {
	Command string `json:"command"`
	// Timeout 是超时秒数，0 表示 60 秒。
	Timeout int `json:"timeout,omitempty"`
}

// HookMatcher 把一组命令绑定到一类工具上。
type HookMatcher struct {
	// Matcher 只对 PreToolUse / PostToolUse 有意义：用 | 分隔的工具名，可以带 * ? 通配符；空或 * 匹配所有工具。
	Matcher string        `json:"matcher,omitempty"`
	Hooks   []HookCommand `json:"hooks"`
}

// HookConfig 是 事件名 → 匹配器列表。
type HookConfig map[string][]HookMatcher

// Validate 检查配置：事件名要认识，命令不能为空，matcher 的语法要对，且只有工具事件才有 matcher。
func (c HookConfig) Validate() error {
	for _, ev := range slices.Sorted(maps.Keys(c)) {
		if !slices.Contains(hookEvents, ev) {
			return fmt.Errorf("未知的钩子事件 %q（可用的: %s）", ev, strings.Join(hookEvents, ", "))
		}
		for i, m := range c[ev] {
			if m.Matcher != "" && !isToolEvent(ev) {
				return fmt.Errorf("%s[%d]: 事件 %s 不支持 matcher", ev, i, ev)
			}
			for _, alt := range strings.Split(m.Matcher, "|") {
				if _, err := path.Match(strings.TrimSpace(alt), ""); err != nil {
					return fmt.Errorf("%s[%d]: matcher %q 不合法: %v", ev, i, m.Matcher, err)
				}
			}
			if len(m.Hooks) == 0 {
				return fmt.Errorf("%s[%d]: hooks 不能为空", ev, i)
			}
			for _, h := range m.Hooks {
				if strings.TrimSpace(h.Command) == "" {
					return fmt.Errorf("%s[%d]: command 不能为空", ev, i)
				}
				if h.Timeout < 0 {
					return fmt.Errorf("%s[%d]: timeout 不能是负数", ev, i)
				}
			}
		}
	}
	return nil
}

// matchesTool 报告工具名 name 是否匹配 matcher。
func matchesTool(matcher, name string) bool {
	matcher = strings.TrimSpace(matcher)
	if matcher == "" || matcher == "*" {
		return true
	}
	for _, alt := range strings.Split(matcher, "|") {
		if ok, _ := path.Match(strings.TrimSpace(alt), name); ok {
			return true
		}
	}
	return false
}

// HookInput 是通过 stdin 交给钩子命令的 JSON。
type HookInput struct {
	Event          string          `json:"hook_event_name"`
	Cwd            string          `json:"cwd"`
	ToolName       string          `json:"tool_name,omitempty"`
	ToolInput      json.RawMessage `json:"tool_input,omitempty"`
	ToolResponse   string          `json:"tool_response,omitempty"`
	IsError        bool            `json:"is_error,omitempty"`
	Prompt         string          `json:"prompt,omitempty"`
	LastMessage    string          `json:"last_assistant_message,omitempty"`
	StopHookActive bool            `json:"stop_hook_active,omitempty"`
}

// HookOutcome 是一个事件上所有钩子执行的汇总结果。
type HookOutcome struct {
	// Blocked 表示有钩子以退出码 2 要求阻止。Reason 是它的 stderr。
	Blocked bool
	Reason  string
	// Context 是 UserPromptSubmit 钩子（退出码 0）输出的 stdout，要作为附加上下文。
	Context string
	// Warnings 是不阻止的失败：其他退出码、超时、无法启动。
	Warnings []string
}

// Hooks 执行配置好的钩子。零值（nil）什么都不做。
type Hooks struct {
	Config HookConfig
	// Dir 是命令的工作目录，也是 MINIAGENT_PROJECT_DIR。
	Dir string
	// Runner 构造命令，nil 表示 LocalRunner。
	Runner Runner
	// Env 是命令的环境变量，nil 表示当前环境经过 CleanEnv 清理后的样子。
	Env []string
}

// ToolOnly 返回只保留 PreToolUse / PostToolUse 的副本，子代理用它。nil 安全。
func (h *Hooks) ToolOnly() *Hooks {
	if h == nil {
		return nil
	}
	c := *h
	c.Config = HookConfig{}
	for ev, ms := range h.Config {
		if isToolEvent(ev) {
			c.Config[ev] = ms
		}
	}
	return &c
}

// Run 依次执行 in.Event 上匹配的钩子。遇到第一个要求阻止的就停止（后面的不再执行）。
// 用户中断时尽快返回，不算阻止。
func (h *Hooks) Run(ctx context.Context, in HookInput) HookOutcome {
	var out HookOutcome
	if h == nil {
		return out
	}
	if in.Cwd == "" {
		in.Cwd = h.Dir
	}
	payload, _ := json.Marshal(in)
	for _, m := range h.Config[in.Event] {
		if isToolEvent(in.Event) && !matchesTool(m.Matcher, in.ToolName) {
			continue
		}
		for _, hc := range m.Hooks {
			code, stdout, stderr, err := h.exec(ctx, hc, payload)
			label := oneLine(hc.Command, 60)
			switch {
			case ctx.Err() != nil:
				return out
			case err != nil:
				out.Warnings = append(out.Warnings, fmt.Sprintf("钩子 %q 没有正常完成: %v", label, err))
			case code == 0:
				if in.Event == EventUserPromptSubmit {
					if s := strings.TrimSpace(stdout); s != "" {
						out.Context += s + "\n"
					}
				}
			case code == 2:
				out.Blocked = true
				out.Reason = Truncate(strings.TrimSpace(stderr), 2000)
				if out.Reason == "" {
					out.Reason = "钩子 " + label + " 要求阻止，但没有给出原因"
				}
				return out
			default:
				w := fmt.Sprintf("钩子 %q 退出码 %d", label, code)
				if s := strings.TrimSpace(stderr); s != "" {
					w += ": " + oneLine(s, 200)
				}
				out.Warnings = append(out.Warnings, w)
			}
		}
	}
	out.Context = strings.TrimSpace(out.Context)
	return out
}

// exec 执行一条钩子命令。err 表示它没有正常跑完（超时、被信号杀死、无法启动、被中断）；跑完了就看 code。
func (h *Hooks) exec(ctx context.Context, hc HookCommand, payload []byte) (code int, stdout, stderr string, err error) {
	timeout := defaultHookTimeout
	if hc.Timeout > 0 {
		timeout = time.Duration(hc.Timeout) * time.Second
	}
	runner, env := h.Runner, h.Env
	if runner == nil {
		runner = LocalRunner
	}
	if env == nil {
		env = hostEnv()
	}
	env = append(append([]string(nil), env...), "MINIAGENT_PROJECT_DIR="+h.Dir)

	runCtx, cancel := context.WithTimeout(ctx, timeout)
	defer cancel()
	cmd := runner(runCtx, h.Dir, hc.Command, env)
	cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true}
	cmd.Cancel = func() error { return syscall.Kill(-cmd.Process.Pid, syscall.SIGKILL) }
	cmd.WaitDelay = 2 * time.Second
	cmd.Stdin = bytes.NewReader(payload)
	so, se := newCapture(4000, 1000), newCapture(4000, 1000)
	cmd.Stdout, cmd.Stderr = so, se

	runErr := cmd.Run()
	stdout, stderr = so.String(), se.String()
	var exit *exec.ExitError
	switch {
	case ctx.Err() != nil:
		return 0, stdout, stderr, ctx.Err()
	case runCtx.Err() != nil:
		return 0, stdout, stderr, fmt.Errorf("超时（%v），已终止", timeout)
	case errors.As(runErr, &exit):
		if ws, ok := exit.Sys().(syscall.WaitStatus); ok && ws.Signaled() {
			return 0, stdout, stderr, fmt.Errorf("被信号 %v 终止", ws.Signal())
		}
		return exit.ExitCode(), stdout, stderr, nil
	case runErr == nil, errors.Is(runErr, exec.ErrWaitDelay):
		return 0, stdout, stderr, nil
	default:
		return 0, stdout, stderr, fmt.Errorf("无法运行: %v", runErr)
	}
}

// HookBlockedError 表示一条用户提示被 UserPromptSubmit 钩子拒绝了。
type HookBlockedError struct {
	Event  string
	Reason string
}

func (e *HookBlockedError) Error() string {
	return fmt.Sprintf("被 %s 钩子拒绝: %s", e.Event, e.Reason)
}

func isHookBlocked(err error) bool {
	var hb *HookBlockedError
	return errors.As(err, &hb)
}
```

## 第 2 步：接进 Agent 循环

四个位置，每一处都很小：

- **`runTool`**：Pre 钩子在权限检查**之前**；Post 钩子在工具返回**之后**，包括失败的情况（钩子能看到 `is_error`），但**不包括**被拒绝或被 Pre 阻止的情况——那时工具根本没跑；
- **`Send` 的开头**：UserPromptSubmit。被拒绝时**什么都不记录**——历史里没有这条提示，提供者也没被调用；
- **`Send` 的结尾**（模型没有再调用工具、准备结束时）：Stop。被拒绝就追加一条用户消息让模型继续。这条消息紧跟在助手消息后面，所以角色交替依然合法；
- **钩子的警告**统一经 `Agent.notice` 告诉用户，不进入模型的上下文——"你的日志脚本退出码是 1"是用户该知道的，不是模型该操心的。

`runHooks` 是个小封装：执行并把警告转成 notice。

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
// 权限检查，nil 表示全部放行。
Permissions *Permissions
```

新：

```go
// 权限检查，nil 表示全部放行。
Permissions *Permissions
// 钩子，nil 表示没有。
Hooks *Hooks
```

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
cp := a.checkpoint()
a.appendUserText(text)
```

新：

```go
o := a.runHooks(ctx, HookInput{Event: EventUserPromptSubmit, Prompt: text})
if o.Blocked {
	return Result{}, &HookBlockedError{Event: EventUserPromptSubmit, Reason: o.Reason}
}
cp := a.checkpoint()
a.appendUserText(text)
if o.Context != "" { // 钩子提供的上下文：同一条用户消息里的第二个文本块
	a.appendUserBlock("[UserPromptSubmit 钩子提供的上下文]\n" + o.Context)
}
```

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
var last llm.Response
```

新：

```go
var last llm.Response
// stops 是 Stop 钩子已经让模型继续了几次。
stops := 0
```

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
uses := resp.Message.ToolUses()
if len(uses) == 0 {
	return Result{Text: resp.Message.Text(), StopReason: resp.StopReason}, nil
}
```

新：

```go
uses := resp.Message.ToolUses()
if len(uses) == 0 {
	if stops < MaxStopContinuations {
		so := a.runHooks(ctx, HookInput{Event: EventStop, LastMessage: resp.Message.Text(), StopHookActive: stops > 0})
		if so.Blocked { // 钩子不许结束：它的说明作为一条新的用户消息发给模型，继续
			stops++
			a.notice("Stop 钩子要求继续（第 %d 次）: %s", stops, oneLine(so.Reason, 80))
			a.appendUserBlockMessage("[Stop 钩子] 现在还不能结束这一轮：\n" + so.Reason)
			cp = a.checkpoint()
			continue
		}
	}
	return Result{Text: resp.Message.Text(), StopReason: resp.StopReason}, nil
}
```

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	if ok, why := a.Permissions.Check(ctx, tool, u.Input); !ok {
		return why, true
	}
	out, err := tool.Run(ctx, u.Input)
	if err != nil {
		return Truncate(err.Error(), MaxToolOutput), true
	}
	out = Truncate(out, MaxToolOutput)
	if out == "" {
		out = "（没有输出）"
	}
	return out, false
}
```

新：

```go
	// PreToolUse 钩子在权限检查之前：被钩子阻止的操作不该再去问用户“是否允许”，bypass 模式下也一样生效。
	if o := a.runHooks(ctx, HookInput{Event: EventPreToolUse, ToolName: u.Name, ToolInput: u.Input}); o.Blocked {
		return "被 PreToolUse 钩子阻止: " + o.Reason + "\n不要换个写法重试同一件事；按钩子的说明调整做法，或者向用户说明。", true
	}
	if ok, why := a.Permissions.Check(ctx, tool, u.Input); !ok {
		return why, true
	}
	out, err := tool.Run(ctx, u.Input)
	if err != nil {
		content, isErr = Truncate(err.Error(), MaxToolOutput), true
	} else {
		out = Truncate(out, MaxToolOutput)
		if out == "" {
			out = "（没有输出）"
		}
		content, isErr = out, false
	}
	// PostToolUse 钩子：工具已经执行了，不能撤销；它的反馈追加在结果后面，让模型接着处理。
	if o := a.runHooks(ctx, HookInput{Event: EventPostToolUse, ToolName: u.Name, ToolInput: u.Input, ToolResponse: Truncate(content, 20000), IsError: isErr}); o.Blocked {
		content += "\n\n[PostToolUse 钩子反馈] " + o.Reason
	}
	return content, isErr
}

// runHooks 执行钩子，并把警告（不阻止的失败）作为 notice 告诉用户。
func (a *Agent) runHooks(ctx context.Context, in HookInput) HookOutcome {
	o := a.Hooks.Run(ctx, in)
	for _, w := range o.Warnings {
		a.notice("%s", w)
	}
	return o
}

// appendUserBlock 给最后一条（用户）消息追加一个文本块。
func (a *Agent) appendUserBlock(text string) {
	n := len(a.Messages) - 1
	a.Messages[n].Content = append(append([]llm.Block(nil), a.Messages[n].Content...), llm.Block{Type: llm.TypeText, Text: text})
	a.changed(n)
}

// appendUserBlockMessage 在历史末尾（一定是助手消息）追加一条只有文本的用户消息。
func (a *Agent) appendUserBlockMessage(text string) {
	a.Messages = append(a.Messages, llm.Message{Role: llm.User, Content: []llm.Block{{Type: llm.TypeText, Text: text}}})
	a.changed(len(a.Messages) - 1)
}
```

**子代理继承工具钩子**（第 4 条设计决定），REPL 里也要把"提示被钩子拒绝"显示得和普通错误区分开，并加一个 `/hooks` 命令看当前配置。

**修改 `agent/task.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
Permissions:   parent.Permissions, // 共用：子代理改文件、跑命令一样要问用户
```

新：

```go
Permissions:   parent.Permissions, // 共用：子代理改文件、跑命令一样要问用户
Hooks:         parent.Hooks.ToolOnly(),
```

**修改 `agent/repl.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
case errors.Is(err, ErrMaxTurns):
	fmt.Fprintln(r.out, "（达到单轮最大步数，已停止。输入“继续”可以让它接着做）")
```

新：

```go
case errors.Is(err, ErrMaxTurns):
	fmt.Fprintln(r.out, "（达到单轮最大步数，已停止。输入“继续”可以让它接着做）")
case isHookBlocked(err):
	fmt.Fprintf(r.out, "⛔ %v\n", err)
```

**修改 `agent/repl_skills.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
skillCommands(), todoCommands()} {
```

新：

```go
skillCommands(), todoCommands(), hookCommands()} {
```

**新建 `agent/repl_hooks.go`**

```go
package agent

import (
	"context"
	"fmt"
	"strings"
)

func hookCommands() []Command {
	return []Command{
		{"hooks", "列出配置的钩子", func(_ context.Context, r *REPL, _ string) error {
			h := r.Agent.Hooks
			if h == nil || len(h.Config) == 0 {
				r.Printf("没有配置钩子\n")
				return nil
			}
			var sb strings.Builder
			for _, ev := range hookEvents {
				for _, m := range h.Config[ev] {
					for _, hc := range m.Hooks {
						match := m.Matcher
						if match == "" {
							match = "*"
						}
						fmt.Fprintf(&sb, "  %-17s [%s] %s\n", ev, match, oneLine(hc.Command, 70))
					}
				}
			}
			r.Printf("钩子:\n%s", sb.String())
			return nil
		}},
	}
}
```

## 第 3 步：测试

钩子测试用**真实的 shell 脚本**，不模拟——钩子的全部价值就在于"真的会执行一条命令并看退出码"。顺序是：先单独测 `Hooks.Run` 的协议（退出码、超时、stdin、环境、中断），再测它接进 Agent 之后的行为。

**新建 `agent/hooks_test.go`**

```go
package agent

import (
	"context"
	"encoding/json"
	"errors"
	"maps"
	"os"
	"path/filepath"
	"slices"
	"strings"
	"testing"
	"time"

	"example.com/miniagent/llm"
)

func hookCfg(event, matcher string, cmds ...string) HookConfig {
	var hs []HookCommand
	for _, c := range cmds {
		hs = append(hs, HookCommand{Command: c})
	}
	return HookConfig{event: {{Matcher: matcher, Hooks: hs}}}
}

func newHooks(t *testing.T, cfg HookConfig) *Hooks {
	t.Helper()
	return &Hooks{Config: cfg, Dir: t.TempDir()}
}

func readFile(t *testing.T, path string) string {
	t.Helper()
	b, err := os.ReadFile(path)
	if err != nil {
		t.Fatal(err)
	}
	return string(b)
}

func exists(path string) bool { _, err := os.Stat(path); return err == nil }

func TestHookMatcherAndValidate(t *testing.T) {
	for _, c := range []struct {
		matcher, tool string
		want          bool
	}{
		{"", "bash", true}, {"*", "anything", true}, {"bash", "bash", true}, {"bash", "bashful", false},
		{"write_file|edit_file", "edit_file", true}, {"write_file | edit_file", "edit_file", true},
		{"write_file|edit_file", "read_file", false}, {"read_*", "read_file", true}, {"read_*", "glob", false},
	} {
		if got := matchesTool(c.matcher, c.tool); got != c.want {
			t.Errorf("matchesTool(%q, %q) = %v", c.matcher, c.tool, got)
		}
	}
	hooks := []HookCommand{{Command: "true"}}
	if err := (HookConfig{EventPreToolUse: {{Matcher: "bash|write_*", Hooks: hooks}}, EventStop: {{Hooks: hooks}}}).Validate(); err != nil {
		t.Fatal(err)
	}
	bad := map[string]struct {
		cfg HookConfig
		msg string
	}{
		"未知事件":      {HookConfig{"PreToolUs": {{Hooks: hooks}}}, "未知的钩子事件"},
		"空命令":       {HookConfig{EventStop: {{Hooks: []HookCommand{{Command: "  "}}}}}, "command 不能为空"},
		"Stop 带匹配器": {HookConfig{EventStop: {{Matcher: "bash", Hooks: hooks}}}, "不支持 matcher"},
		"坏匹配器":      {HookConfig{EventPreToolUse: {{Matcher: "[", Hooks: hooks}}}, "不合法"},
		"没有命令":      {HookConfig{EventStop: {{}}}, "hooks 不能为空"},
		"负超时":       {HookConfig{EventStop: {{Hooks: []HookCommand{{Command: "true", Timeout: -1}}}}}, "timeout"},
	}
	for name, c := range bad {
		if err := c.cfg.Validate(); err == nil || !strings.Contains(err.Error(), c.msg) {
			t.Errorf("%s: %v", name, err)
		}
	}
}

func TestHookExitCodes(t *testing.T) {
	ctx := context.Background()
	run := func(event, script string, timeout int) HookOutcome {
		h := newHooks(t, HookConfig{event: {{Hooks: []HookCommand{{Command: script, Timeout: timeout}}}}})
		return h.Run(ctx, HookInput{Event: event, Prompt: "p"})
	}
	// 0：放行；UserPromptSubmit 的 stdout 是附加上下文，其他事件的 stdout 忽略。
	if o := run(EventUserPromptSubmit, `echo 当前分支: main`, 0); o.Blocked || o.Context != "当前分支: main" || len(o.Warnings) != 0 {
		t.Fatalf("%+v", o)
	}
	if o := run(EventStop, `echo 无关紧要`, 0); o.Blocked || o.Context != "" {
		t.Fatalf("%+v", o)
	}
	// 2：阻止，原因是 stderr。
	if o := run(EventPreToolUse, `echo 禁止 >&2; exit 2`, 0); !o.Blocked || o.Reason != "禁止" {
		t.Fatalf("%+v", o)
	}
	if o := run(EventPreToolUse, `exit 2`, 0); !o.Blocked || !strings.Contains(o.Reason, "没有给出原因") {
		t.Fatalf("%+v", o)
	}
	// 其他退出码：警告但放行（fail-open）。
	if o := run(EventPreToolUse, `echo 坏了 >&2; exit 1`, 0); o.Blocked || len(o.Warnings) != 1 || !strings.Contains(o.Warnings[0], "退出码 1") || !strings.Contains(o.Warnings[0], "坏了") {
		t.Fatalf("%+v", o)
	}
	if o := run(EventPreToolUse, `this-command-does-not-exist-xyz`, 0); o.Blocked || len(o.Warnings) != 1 || !strings.Contains(o.Warnings[0], "127") {
		t.Fatalf("命令找不到不该阻止: %+v", o)
	}
	// 被信号杀死：警告。
	if o := run(EventPreToolUse, `kill -9 $$`, 0); o.Blocked || len(o.Warnings) != 1 || !strings.Contains(o.Warnings[0], "信号") {
		t.Fatalf("%+v", o)
	}
	// 超时：警告但放行，而且真的被终止了。
	start := time.Now()
	if o := run(EventPreToolUse, `sleep 10`, 1); o.Blocked || len(o.Warnings) != 1 || !strings.Contains(o.Warnings[0], "超时") {
		t.Fatalf("%+v", o)
	}
	if time.Since(start) > 6*time.Second {
		t.Fatalf("超时没有生效: %v", time.Since(start))
	}
}

func TestHookInputEnvAndMatching(t *testing.T) {
	ctx := context.Background()
	t.Setenv("MY_SERVICE_API_KEY", "s3cret-value")

	// stdin 里是 JSON；工作目录和 MINIAGENT_PROJECT_DIR 都是 Dir；密钥类环境变量被清掉了。
	h := newHooks(t, hookCfg(EventPreToolUse, "bash|write_*", `cat > in.json; env > env.txt; echo "$MINIAGENT_PROJECT_DIR" > dir.txt; pwd > pwd.txt`))
	h.Run(ctx, HookInput{Event: EventPreToolUse, ToolName: "bash", ToolInput: json.RawMessage(`{"command":"ls"}`)})
	var got map[string]any
	if err := json.Unmarshal([]byte(readFile(t, filepath.Join(h.Dir, "in.json"))), &got); err != nil {
		t.Fatal(err)
	}
	if got["hook_event_name"] != "PreToolUse" || got["tool_name"] != "bash" || got["cwd"] != h.Dir || got["tool_input"].(map[string]any)["command"] != "ls" {
		t.Fatalf("%v", got)
	}
	if strings.TrimSpace(readFile(t, filepath.Join(h.Dir, "dir.txt"))) != h.Dir {
		t.Fatal("MINIAGENT_PROJECT_DIR 不对")
	}
	if p := strings.TrimSpace(readFile(t, filepath.Join(h.Dir, "pwd.txt"))); p != h.Dir {
		t.Fatalf("工作目录: %s", p)
	}
	if env := readFile(t, filepath.Join(h.Dir, "env.txt")); strings.Contains(env, "s3cret-value") {
		t.Fatal("钩子的环境里不该有密钥")
	}

	// 不匹配的工具：命令根本不执行。
	h = newHooks(t, hookCfg(EventPreToolUse, "bash", `touch ran`))
	h.Run(ctx, HookInput{Event: EventPreToolUse, ToolName: "read_file"})
	if exists(filepath.Join(h.Dir, "ran")) {
		t.Fatal("不匹配的钩子被执行了")
	}
	h.Run(ctx, HookInput{Event: EventPreToolUse, ToolName: "bash"})
	if !exists(filepath.Join(h.Dir, "ran")) {
		t.Fatal("匹配的钩子没有执行")
	}

	// 第一个阻止的钩子之后，后面的不再执行。
	h = newHooks(t, hookCfg(EventPreToolUse, "", `echo no >&2; exit 2`, `touch ran2`))
	if o := h.Run(ctx, HookInput{Event: EventPreToolUse, ToolName: "bash"}); !o.Blocked || exists(filepath.Join(h.Dir, "ran2")) {
		t.Fatalf("%+v", o)
	}

	// 用户中断：很快返回，不算阻止。
	h = newHooks(t, hookCfg(EventStop, "", `sleep 10`))
	cctx, cancel := context.WithCancel(ctx)
	time.AfterFunc(100*time.Millisecond, cancel)
	start := time.Now()
	if o := h.Run(cctx, HookInput{Event: EventStop}); o.Blocked || time.Since(start) > 4*time.Second {
		t.Fatalf("%+v %v", o, time.Since(start))
	}

	// nil 安全。
	var none *Hooks
	if o := none.Run(ctx, HookInput{Event: EventStop}); o.Blocked || o.Context != "" || none.ToolOnly() != nil {
		t.Fatal("nil 的 Hooks 什么都不做")
	}
}

func TestHooksToolOnly(t *testing.T) {
	cmd := []HookCommand{{Command: "true"}}
	h := &Hooks{Dir: "/x", Config: HookConfig{
		EventPreToolUse: {{Hooks: cmd}}, EventPostToolUse: {{Hooks: cmd}}, EventUserPromptSubmit: {{Hooks: cmd}}, EventStop: {{Hooks: cmd}},
	}}
	c := h.ToolOnly()
	if got := slices.Sorted(maps.Keys(c.Config)); !slices.Equal(got, []string{EventPostToolUse, EventPreToolUse}) || c.Dir != "/x" {
		t.Fatalf("%v", got)
	}
	if len(h.Config) != 4 {
		t.Fatal("原配置不该被改动")
	}
}

// ---- 接进 Agent ----

func TestPreToolUseHookBlocksBeforePermissions(t *testing.T) {
	const guard = `grep -q 'rm -rf' && { echo "禁止删除，请改用 mv 移到回收目录" >&2; exit 2; }; exit 0`
	for _, mode := range []Mode{ModeDefault, ModeBypass} {
		dir := t.TempDir()
		approvals := 0
		a, _ := newAgent(
			llm.CallTool("bash", `{"command":"echo hi"}`),
			llm.CallTool("bash", `{"command":"echo rm -rf demo > marker"}`),
			llm.Say("好"),
		)
		a.Tools = NewRegistry(BashTool(&Bash{Dir: dir}))
		a.Permissions = &Permissions{Mode: mode, Approve: func(context.Context, ApprovalRequest) (Approval, error) {
			approvals++
			return Approval{Allow: true}, nil
		}}
		a.Hooks = &Hooks{Dir: dir, Config: hookCfg(EventPreToolUse, "bash", guard)}
		if _, err := a.Send(context.Background(), "清理一下"); err != nil {
			t.Fatal(err)
		}
		mustValid(t, a)
		r1, r2 := a.Messages[2].Content[0], a.Messages[4].Content[0]
		if r1.IsError || !strings.Contains(r1.Content, "hi") {
			t.Fatalf("mode %v: 正常命令应该放行: %+v", mode, r1)
		}
		if !r2.IsError || !strings.Contains(r2.Content, "PreToolUse") || !strings.Contains(r2.Content, "禁止删除") {
			t.Fatalf("mode %v: %+v", mode, r2)
		}
		if exists(filepath.Join(dir, "marker")) {
			t.Fatalf("mode %v: 被阻止的命令竟然执行了", mode)
		}
		// 默认模式下：正常命令问了一次，被钩子阻止的命令没有再去问用户。bypass 模式下一次都不问。
		if want := map[Mode]int{ModeDefault: 1, ModeBypass: 0}[mode]; approvals != want {
			t.Fatalf("mode %v: 询问了 %d 次，期望 %d", mode, approvals, want)
		}
	}
}

func TestPostToolUseHookFeedback(t *testing.T) {
	f := newFiles(t, nil)
	a, _ := newAgent(
		llm.CallTool("write_file", `{"path":"a.go","content":"package a\n"}`),
		llm.CallTool("read_file", `{"path":"nope.txt"}`),
		llm.Say("好"),
	)
	a.Tools = NewRegistry(FileTools(f)...)
	var notices []string
	a.OnNotice = func(m string) { notices = append(notices, m) }
	a.Hooks = &Hooks{Dir: f.WS.Root, Config: HookConfig{EventPostToolUse: {
		{Matcher: "write_file|edit_file", Hooks: []HookCommand{{Command: `echo "a.go 需要 gofmt" >&2; exit 2`}}},
		{Matcher: "*", Hooks: []HookCommand{{Command: `cat >> post.log; echo >> post.log; exit 1`}}}, // 总是失败：只产生警告
	}}}
	if _, err := a.Send(context.Background(), "写个文件"); err != nil {
		t.Fatal(err)
	}
	mustValid(t, a)
	// 写入成功了，钩子的反馈追加在结果后面；结果本身不是错误。
	w := a.Messages[2].Content[0]
	if w.IsError || !strings.Contains(w.Content, "[PostToolUse 钩子反馈] a.go 需要 gofmt") {
		t.Fatalf("%+v", w)
	}
	if _, err := os.Stat(filepath.Join(f.WS.Root, "a.go")); err != nil {
		t.Fatal("文件应该已经写入（Post 钩子不能撤销）")
	}
	// 失败的工具调用也会触发 Post 钩子，而且钩子能看到 is_error 和工具输出。
	log := readFile(t, filepath.Join(f.WS.Root, "post.log"))
	if !strings.Contains(log, `"tool_name":"read_file"`) || !strings.Contains(log, `"is_error":true`) || !strings.Contains(log, "文件不存在") {
		t.Fatalf("%s", log)
	}
	if len(notices) != 1 || !strings.Contains(notices[0], "退出码 1") {
		t.Fatalf("钩子的警告应该变成 notice: %q", notices)
	}
	// 被 Pre 阻止、被权限拒绝的调用没有执行，就不该触发 Post。
	a2, _ := newAgent(llm.CallTool("write_file", `{"path":"b.go","content":"x"}`), llm.Say("好"))
	a2.Tools = NewRegistry(FileTools(f)...)
	a2.Permissions = &Permissions{}
	a2.Hooks = &Hooks{Dir: f.WS.Root, Config: hookCfg(EventPostToolUse, "", `touch post-ran`)}
	_, _ = a2.Send(context.Background(), "写 b.go")
	if exists(filepath.Join(f.WS.Root, "post-ran")) {
		t.Fatal("没执行的工具不该触发 PostToolUse")
	}
}

func TestUserPromptSubmitHook(t *testing.T) {
	ctx := context.Background()
	dir := t.TempDir()
	// 附加上下文：作为同一条用户消息的第二个块。
	a, s := newAgent(llm.Say("好"))
	a.Hooks = &Hooks{Dir: dir, Config: hookCfg(EventUserPromptSubmit, "", `echo "当前分支: main"`)}
	if _, err := a.Send(ctx, "你好"); err != nil {
		t.Fatal(err)
	}
	m := s.Requests()[0].Messages[0]
	if len(m.Content) != 2 || m.Content[0].Text != "你好" || !strings.Contains(m.Content[1].Text, "当前分支: main") {
		t.Fatalf("%+v", m.Content)
	}

	// 拒绝：历史里没有这条提示，提供者没有被调用，之后还能正常使用。
	a2, s2 := newAgent(llm.Say("正常回答"))
	a2.Hooks = &Hooks{Dir: dir, Config: hookCfg(EventUserPromptSubmit, "", `grep -q 密码 && { echo "提示里不能包含密码" >&2; exit 2; }; exit 0`)}
	_, err := a2.Send(ctx, "我的密码是 123456")
	var hb *HookBlockedError
	if !errors.As(err, &hb) || hb.Reason != "提示里不能包含密码" || !isHookBlocked(err) {
		t.Fatalf("%v", err)
	}
	if len(a2.Messages) != 0 || len(s2.Requests()) != 0 {
		t.Fatal("被拒绝的提示不该留下任何痕迹")
	}
	if r, err := a2.Send(ctx, "正常的问题"); err != nil || r.Text != "正常回答" {
		t.Fatalf("%v", err)
	}
}

func TestStopHookKeepsAgentWorking(t *testing.T) {
	dir := t.TempDir()
	var notices []string
	a, s := newAgent(
		llm.Say("改完了"),
		llm.CallTool("bash", `{"command":"touch tests-ran"}`),
		llm.Say("测试通过，改完了"),
	)
	a.Tools = NewRegistry(BashTool(&Bash{Dir: dir}))
	a.OnNotice = func(m string) { notices = append(notices, m) }
	a.Hooks = &Hooks{Dir: dir, Config: hookCfg(EventStop, "", `cat >> stops.log; echo >> stops.log; [ -f tests-ran ] && exit 0; echo "还没运行测试，先运行 go test 再结束" >&2; exit 2`)}
	r, err := a.Send(context.Background(), "修一下")
	if err != nil {
		t.Fatal(err)
	}
	mustValid(t, a)
	if r.Text != "测试通过，改完了" || len(a.Messages) != 6 {
		t.Fatalf("%q %d", r.Text, len(a.Messages))
	}
	if hook := a.Messages[2]; hook.Role != llm.User || !strings.Contains(hook.Text(), "[Stop 钩子]") || !strings.Contains(hook.Text(), "还没运行测试") {
		t.Fatalf("%+v", hook)
	}
	if got := s.Requests()[1].Messages[2].Text(); !strings.Contains(got, "还没运行测试") {
		t.Fatalf("模型应该在下一次请求里看到钩子的说明: %q", got)
	}
	log := readFile(t, filepath.Join(dir, "stops.log"))
	if strings.Count(log, "hook_event_name") != 2 || strings.Count(log, `"stop_hook_active":true`) != 1 || !strings.Contains(log, `"last_assistant_message":"改完了"`) {
		t.Fatalf("Stop 钩子的输入: %s", log)
	}
	if len(notices) != 1 || !strings.Contains(notices[0], "Stop 钩子要求继续") {
		t.Fatalf("%q", notices)
	}
}

func TestStopHookLoopIsBounded(t *testing.T) {
	a, s := newAgent(llm.Say("a"), llm.Say("b"), llm.Say("c"), llm.Say("d"))
	a.Hooks = &Hooks{Dir: t.TempDir(), Config: hookCfg(EventStop, "", `echo 再检查一下 >&2; exit 2`)}
	r, err := a.Send(context.Background(), "go")
	if err != nil {
		t.Fatal(err)
	}
	mustValid(t, a)
	// 1 条用户消息 + 4 条助手消息 + 3 条钩子消息；第 4 次回答后钩子再要求也不理了。
	if r.Text != "d" || len(a.Messages) != 8 || s.Remaining() != 0 {
		t.Fatalf("%q %d %d", r.Text, len(a.Messages), s.Remaining())
	}
}

func TestSubAgentInheritsToolHooksButNotPromptHooks(t *testing.T) {
	a, s, f := taskParent(t, TaskConfig{},
		taskCall(`{"description":"写文件","prompt":"创建 x.txt"}`),
		llm.CallTool("write_file", `{"path":"x.txt","content":"hi"}`),
		llm.Say("被钩子拦了"),
		llm.Say("子代理没写成"),
	)
	a.Hooks = &Hooks{Dir: f.WS.Root, Config: HookConfig{
		EventPreToolUse:       {{Matcher: "write_file", Hooks: []HookCommand{{Command: `echo "不许写" >&2; exit 2`}}}},
		EventUserPromptSubmit: {{Hooks: []HookCommand{{Command: `echo x >> prompts.log`}}}},
		EventStop:             {{Hooks: []HookCommand{{Command: `echo x >> stops.log`}}}},
	}}
	if _, err := a.Send(context.Background(), "建个文件"); err != nil {
		t.Fatal(err)
	}
	if exists(filepath.Join(f.WS.Root, "x.txt")) {
		t.Fatal("把活委托给子代理不能绕过工具钩子")
	}
	if r := s.Requests()[2].Messages[2].Content[0]; !r.IsError || !strings.Contains(r.Content, "不许写") {
		t.Fatalf("%+v", r)
	}
	// 用户提示和结束只发生在主 Agent 身上，各一次；子代理的任务说明不是“用户提示”。
	if n := strings.Count(readFile(t, filepath.Join(f.WS.Root, "prompts.log")), "x"); n != 1 {
		t.Fatalf("UserPromptSubmit 执行了 %d 次", n)
	}
	if n := strings.Count(readFile(t, filepath.Join(f.WS.Root, "stops.log")), "x"); n != 1 {
		t.Fatalf("Stop 执行了 %d 次", n)
	}
}

func TestREPLHooksCommand(t *testing.T) {
	a, _ := newAgent()
	var out syncBuf
	r := NewREPL(a, strings.NewReader(""), &out)
	_ = r.handle(context.Background(), "/hooks")
	if !strings.Contains(out.String(), "没有配置钩子") {
		t.Fatal(out.String())
	}
	a.Hooks = &Hooks{Config: hookCfg(EventPreToolUse, "bash", "./check.sh")}
	out = syncBuf{}
	_ = r.handle(context.Background(), "/hooks")
	for _, want := range []string{"PreToolUse", "[bash]", "./check.sh"} {
		if !strings.Contains(out.String(), want) {
			t.Fatalf("缺少 %q: %s", want, out.String())
		}
	}
	// 提示被钩子拒绝时，REPL 用 ⛔ 显示，而不是笼统的“错误”。
	a.Hooks = &Hooks{Dir: t.TempDir(), Config: hookCfg(EventUserPromptSubmit, "", `echo 不行 >&2; exit 2`)}
	out = syncBuf{}
	_ = r.handle(context.Background(), "你好")
	if !strings.Contains(out.String(), "⛔ 被 UserPromptSubmit 钩子拒绝: 不行") {
		t.Fatal(out.String())
	}
}
```

## 第 4 步：运行

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./agent -v -count=1 -race -run 'Hook|Stop|PreToolUse|PostToolUse|UserPromptSubmit|SubAgentInherits'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestHookMatcherAndValidate
--- PASS: TestHookMatcherAndValidate (0.00s)
=== RUN   TestHookExitCodes
--- PASS: TestHookExitCodes (1.05s)
=== RUN   TestHookInputEnvAndMatching
--- PASS: TestHookInputEnvAndMatching (0.12s)
=== RUN   TestHooksToolOnly
--- PASS: TestHooksToolOnly (0.00s)
=== RUN   TestPreToolUseHookBlocksBeforePermissions
--- PASS: TestPreToolUseHookBlocksBeforePermissions (0.04s)
=== RUN   TestPostToolUseHookFeedback
--- PASS: TestPostToolUseHookFeedback (0.03s)
=== RUN   TestUserPromptSubmitHook
--- PASS: TestUserPromptSubmitHook (0.02s)
=== RUN   TestStopHookKeepsAgentWorking
--- PASS: TestStopHookKeepsAgentWorking (0.03s)
=== RUN   TestStopHookLoopIsBounded
--- PASS: TestStopHookLoopIsBounded (0.02s)
=== RUN   TestSubAgentInheritsToolHooksButNotPromptHooks
--- PASS: TestSubAgentInheritsToolHooksButNotPromptHooks (0.02s)
=== RUN   TestREPLHooksCommand
--- PASS: TestREPLHooksCommand (0.01s)
=== RUN   TestMaxTurnsStopsRunawayLoop
--- PASS: TestMaxTurnsStopsRunawayLoop (0.00s)
=== RUN   TestWriteFailureDoesNotStopTheAgent
--- PASS: TestWriteFailureDoesNotStopTheAgent (0.00s)
=== RUN   TestCircuitBreakerStopsAutoCompaction
--- PASS: TestCircuitBreakerStopsAutoCompaction (0.11s)
PASS
ok  	example.com/miniagent/agent	2.509s
```

运行：

```bash
go test ./... -race -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniagent/agent	7.727s
ok  	example.com/miniagent/llm	1.178s
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 把团队规则只写在提示词里 | 模型可能忘、可能理解偏；强制规则应该用钩子 |
| 钩子出错（崩溃、超时）就阻止操作 | 一个坏脚本让整个 Agent 瘫痪；约定：只有退出码 2 阻止，其他失败变成警告（fail-open） |
| `PreToolUse` 放在权限检查之后 | bypass 模式会跳过它；Pre 钩子要在权限之前，任何模式都生效 |
| `Stop` 钩子无限要求继续 | 死循环；`MaxStopContinuations=3` 封顶 |
| 钩子继承完整环境变量 | API 密钥泄露给用户脚本；用与 bash 相同的清洁环境 |
| 子代理绕过钩子 | 主 Agent 被拦的操作，换成子代理做就放行；子代理必须继承工具钩子 |
| 钩子测试用模拟 | 钩子的全部价值就是“真的执行一条命令并看退出码”，必须用真实 shell 脚本测 |

## 思考题

1. （原理）“钩子是你只能这样做”与权限规则有什么区别？
2. （变形）`PostToolUse` 钩子在工具被权限拒绝时会运行吗？
3. （场景）`UserPromptSubmit` 钩子拒绝了一条提示，历史里应该留下什么？
4. （设计）为什么 fail-open 是对的默认？

## 艾宾浩斯复习区

**次日**：背出四个钩子事件及其位置，以及退出码的约定。

**第 4 天**：写出“提交前必须通过 gofmt”这条规则的钩子配置和脚本骨架（事件、匹配器、退出码）。

- 答案要点（先自己做，再看答案）
    1. 权限规则是内置的通用判断；钩子是用户自己的脚本，可以做任意检查（跑 gofmt、查分支、读外部系统），由退出码决定。
    2. 不会：工具根本没跑。它会在工具失败（`is_error`）时运行，钩子可以读到这个标志。
    3. 什么都不留：提示不进历史，也不调用模型；REPL 用 ⛔ 把这种拒绝和普通错误区分显示。
    4. 钩子是用户写的扩展，质量不可控；让坏脚本阻断所有工作代价太高。需要强制的场景让脚本明确返回 2。代价是脚本崩溃时规则不生效，所以会输出警告。

> ⚠️
>
> **需核对**：这是**简化版**协议，参考了 Claude Code 的钩子，但**不保证兼容**（后者还支持用 JSON 输出做更细的决定、异步钩子等）。钩子运行在宿主机上、不在沙箱里，等同于你自己的 shell 脚本权限。
>
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 Anthropic API 的字段、模型名、窗口大小、缓存规则以官方文档为准，来源链接未逐条在线核对。

---

上一篇：[A.17 待办清单与子代理：让长任务不跑偏、让大搜索不撑爆上下文](A.17-%E5%BE%85%E5%8A%9E%E6%B8%85%E5%8D%95%E4%B8%8E%E5%AD%90%E4%BB%A3%E7%90%86%EF%BC%9A%E8%AE%A9%E9%95%BF%E4%BB%BB%E5%8A%A1%E4%B8%8D%E8%B7%91%E5%81%8F%E3%80%81%E8%AE%A9%E5%A4%A7%E6%90%9C%E7%B4%A2%E4%B8%8D%E6%92%91%E7%88%86%E4%B8%8A%E4%B8%8B%E6%96%87.md)　｜　下一篇：[A.19 把 bash 放进沙箱：用 minibox 限制命令的破坏半径](A.19-%E6%8A%8A-bash-%E6%94%BE%E8%BF%9B%E6%B2%99%E7%AE%B1%EF%BC%9A%E7%94%A8-minibox-%E9%99%90%E5%88%B6%E5%91%BD%E4%BB%A4%E7%9A%84%E7%A0%B4%E5%9D%8F%E5%8D%8A%E5%BE%84.md)
