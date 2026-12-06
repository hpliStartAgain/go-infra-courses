# A.17 待办清单与子代理：让长任务不跑偏、让大搜索不撑爆上下文

> 必修 ｜ 建议 120 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 A · P0 必修｜预计 120 分钟｜前置：A.16｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

解决长任务的两个老问题。**待办清单**（`todo_write`）：整张清单替换、至多 50 项、恰有一项 `in_progress`，让计划变成显式状态，恢复会话时从历史重放。**子代理**（`task`）：开一个全新独立的对话去做大范围探索，只把**最后的结论**交回主对话；子代理没有 `task` 和 `todo_write`（防递归、防覆盖），共用主 Agent 的权限，用量计入但不影响主对话的计量。

## 为什么要有这一课（和你的工作的联系）

子代理就是“把一次大范围排查丢给另一个人，只要结论”。你查故障时也是这样：先让同事去翻日志，回来只汇报根因，而不是把翻过的所有日志贴给你。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `17-a17`。

**这一课做什么。** 前面的 Agent 已经能读写、执行、压缩、用技能。但真实的长任务有两个老问题：

1. **模型会忘记自己答应过的事。** 一个"改 3 个文件 + 加测试 + 跑全量测试"的任务，做到一半它可能漏掉一件。解法：给它一个**待办清单工具**（`todo_write`），让计划变成显式的、每一步都能看到的状态；
2. **探索会污染上下文。** 为了回答"这个函数在哪被调用"，模型可能 grep、读了十几个文件，几万 token 的中间过程留在主对话里，之后每一轮都要为它付费，还会提前触发压缩。解法：**子代理**（`task` 工具）——开一个**全新的、独立的对话**去做这件事，只把**最后的结论**交回来。中间过程随子代理一起丢弃。

两者的共同点是：**不是新机制，只是新工具。** `todo_write` 只是改一个内存里的列表；`task` 只是在工具里 `new` 一个 `Agent` 再调用 `Send`。Agent 循环一行都不用改。

## 第 1 步：待办清单

设计要点（都是被真实使用磨出来的）：

- **每次整体替换**，而不是"增删改某一项"。模型只需要一个操作、一个格式，不会出现"改第 3 项但列表已经变了"的错位；
- **同一时刻最多一项 `in_progress`**。这是让模型"专注于当前一步"的约束，也让界面能显示"正在做什么"；
- 每项有两种说法：`content`（祈使句，"修复登录 bug"）和 `active_form`（进行时，"正在修复登录 bug"）。进行中的那项显示进行时。`active_form` 可省略，省略就用 `content`；
- 非法的更新（两项进行中、未知状态、空内容、超过 50 项）**整体拒绝，旧列表保持不变**，错误信息告诉模型怎么改；
- 工具是**只读的**（不需要用户批准）：它只改内存里的一个列表，不碰文件系统；
- 状态**存在 `TodoList` 里，而不是对话历史里**。好处：压缩历史时它不会丢（摘要可能把早先的 todo_write 调用压没了）；代价是恢复会话时要重建——办法是**扫描历史里最后一次成功的 `todo_write` 调用**，把它重放一遍。历史本来就持久化了，不需要再多存一份。

**新建 `agent/todo.go`**

```go
package agent

import (
	"context"
	"encoding/json"
	"fmt"
	"strings"
	"sync"

	"example.com/miniagent/llm"
)

// 待办的三种状态。
const (
	TodoPending    = "pending"
	TodoInProgress = "in_progress"
	TodoCompleted  = "completed"
)

// MaxTodos 是待办列表的最大长度。
const MaxTodos = 50

// Todo 是待办列表里的一项。
type Todo struct {
	// Content 是祈使句形式的任务描述，如“修复登录 bug”。
	Content string `json:"content"`
	// ActiveForm 是进行时形式，如“正在修复登录 bug”；进行中的项显示它。可以为空。
	ActiveForm string `json:"active_form,omitempty"`
	Status     string `json:"status"`
}

// TodoList 是模型的待办清单。并发安全。
type TodoList struct {
	mu    sync.Mutex
	items []Todo
	// OnChange 在列表被整体替换（或清空）之后调用，参数是新列表的副本。可以为 nil。
	OnChange func([]Todo)
}

// validateTodos 检查并规范化一个新列表（去掉首尾空白，补全 ActiveForm）。
func validateTodos(in []Todo) ([]Todo, error) {
	if len(in) > MaxTodos {
		return nil, fmt.Errorf("待办太多了（%d 项，最多 %d 项）。合并相近的步骤，只保留关键的", len(in), MaxTodos)
	}
	out := make([]Todo, len(in))
	doing := 0
	for i, t := range in {
		t.Content = strings.TrimSpace(t.Content)
		t.ActiveForm = strings.TrimSpace(t.ActiveForm)
		if t.Content == "" {
			return nil, fmt.Errorf("第 %d 项的 content 是空的", i+1)
		}
		switch t.Status {
		case TodoPending, TodoCompleted:
		case TodoInProgress:
			doing++
		default:
			return nil, fmt.Errorf("第 %d 项的 status %q 不合法，只能是 pending、in_progress、completed", i+1, t.Status)
		}
		if t.ActiveForm == "" {
			t.ActiveForm = t.Content
		}
		out[i] = t
	}
	if doing > 1 {
		return nil, fmt.Errorf("有 %d 项是 in_progress，同一时刻只能有一项。先把做完的标成 completed，再开始下一项", doing)
	}
	return out, nil
}

// Set 整体替换列表。不合法时返回错误，旧列表保持不变。
func (l *TodoList) Set(items []Todo) error {
	clean, err := validateTodos(items)
	if err != nil {
		return err
	}
	l.mu.Lock()
	l.items = clean
	cb := l.OnChange
	l.mu.Unlock()
	if cb != nil {
		cb(append([]Todo(nil), clean...))
	}
	return nil
}

// Items 返回列表的副本。
func (l *TodoList) Items() []Todo {
	if l == nil {
		return nil
	}
	l.mu.Lock()
	defer l.mu.Unlock()
	return append([]Todo(nil), l.items...)
}

// Clear 清空列表。
func (l *TodoList) Clear() {
	if l == nil {
		return
	}
	_ = l.Set(nil)
}

// String 把列表渲染成给人和模型看的文本；空列表返回空字符串。
func (l *TodoList) String() string {
	var sb strings.Builder
	for _, t := range l.Items() {
		switch t.Status {
		case TodoCompleted:
			fmt.Fprintf(&sb, "[x] %s\n", t.Content)
		case TodoInProgress:
			fmt.Fprintf(&sb, "[>] %s\n", t.ActiveForm)
		default:
			fmt.Fprintf(&sb, "[ ] %s\n", t.Content)
		}
	}
	return sb.String()
}

// Restore 从历史里还原列表：重放最后一次成功的 todo_write 调用。历史里没有就清空。
func (l *TodoList) Restore(msgs []llm.Message) {
	if l == nil {
		return
	}
	failed := map[string]bool{} // 失败的调用没有生效，不能重放
	for _, m := range msgs {
		for _, b := range m.Content {
			if b.Type == llm.TypeToolResult && b.IsError {
				failed[b.ToolUseID] = true
			}
		}
	}
	for i := len(msgs) - 1; i >= 0; i-- {
		for j := len(msgs[i].Content) - 1; j >= 0; j-- {
			b := msgs[i].Content[j]
			if b.Type != llm.TypeToolUse || b.Name != "todo_write" || failed[b.ID] {
				continue
			}
			var in todoInput
			if json.Unmarshal(b.Input, &in) == nil && l.Set(in.Todos) == nil {
				return
			}
		}
	}
	l.Clear()
}

type todoInput struct {
	Todos []Todo `json:"todos"`
}

// TodoWriteTool 让模型维护待办清单。
func TodoWriteTool(l *TodoList) Tool {
	return NewTool(
		"todo_write",
		"创建并更新当前任务的待办清单，用来规划多步骤的工作，也让用户看到进度。每次调用传入完整的清单（会整体替换旧的）。\n"+
			"什么时候用：任务需要 3 步以上，或者用户一次给了好几件事。一两步就能做完的小事不要用。\n"+
			"怎么用：开始做某一项之前，把它标成 in_progress；做完立刻标成 completed，不要攒到最后一起标。同一时刻只能有一项 in_progress。"+
			"只有真正做完才能标 completed——测试还在失败、只做了一半、遇到了没解决的错误，就保持 in_progress，需要的话新增一项来描述要解决的问题。\n"+
			"每项有 content（祈使句，如“修复登录 bug”）、可选的 active_form（进行时，如“正在修复登录 bug”）和 status。",
		`{"type":"object","properties":{"todos":{"type":"array","description":"完整的待办清单","items":{"type":"object","properties":{"content":{"type":"string","description":"祈使句形式的任务描述"},"active_form":{"type":"string","description":"进行时形式的任务描述"},"status":{"type":"string","enum":["pending","in_progress","completed"]}},"required":["content","status"]}}},"required":["todos"]}`,
		func(todoInput) bool { return true }, // 只改内存里的列表，不需要批准
		func(in todoInput) string { return fmt.Sprintf("%d 项", len(in.Todos)) },
		func(_ context.Context, in todoInput) (string, error) {
			if err := l.Set(in.Todos); err != nil {
				return "", err
			}
			items := l.Items()
			if len(items) == 0 {
				return "待办已清空", nil
			}
			done := 0
			for _, t := range items {
				if t.Status == TodoCompleted {
					done++
				}
			}
			msg := fmt.Sprintf("待办已更新（%d 项，%d 项已完成）:\n%s", len(items), done, l.String())
			if done == len(items) {
				msg += "全部完成。"
			} else {
				msg += "继续按清单推进。"
			}
			return msg, nil
		},
	)
}
```

**接进 REPL。** 三件事：`/todos` 命令查看；`/clear` 清空；恢复会话时从历史重放。会话切换都经过 `attach`，改这一处就够了。

**修改 `agent/repl.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
Skills      *Skills
SkillErrors []SkillError
```

新：

```go
Skills      *Skills
SkillErrors []SkillError
// Todos 是待办清单，/todos 显示它。开新对话时清空，恢复会话时从历史里还原。可以为 nil。
Todos *TodoList
```

**修改 `agent/repl_sessions.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	r.Agent.Journal = sess
	r.Agent.ResetMeter()
}
```

新：

```go
	r.Agent.Journal = sess
	r.Agent.ResetMeter()
	r.Todos.Restore(msgs) // 待办不在历史里存第二份：重放历史里最后一次成功的 todo_write
}
```

**修改 `agent/repl_sessions.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
r.Agent.Messages = nil
r.Agent.ResetMeter()
if r.Sessions != nil {
```

新：

```go
r.Agent.Messages = nil
r.Agent.ResetMeter()
r.Todos.Clear()
if r.Sessions != nil {
```

**修改 `agent/repl_skills.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
contextCommands(), compactCommands(), skillCommands()} {
```

新：

```go
contextCommands(), compactCommands(), skillCommands(), todoCommands()} {
```

**新建 `agent/repl_todo.go`**

```go
package agent

import "context"

func todoCommands() []Command {
	return []Command{
		{"todos", "显示当前的待办清单", func(_ context.Context, r *REPL, _ string) error {
			if s := r.Todos.String(); s != "" {
				r.Printf("待办:\n%s", s)
			} else {
				r.Printf("没有待办\n")
			}
			return nil
		}},
	}
}
```

**测试。**

**新建 `agent/todo_test.go`**

```go
package agent

import (
	"context"
	"fmt"
	"strings"
	"testing"

	"example.com/miniagent/llm"
)

const threeTodos = `{"todos":[{"content":"读代码","active_form":"正在读代码","status":"completed"},{"content":"改 bug","active_form":"正在改 bug","status":"in_progress"},{"content":"跑测试","status":"pending"}]}`

func TestTodoWrite(t *testing.T) {
	tl := &TodoList{}
	changes := 0
	tl.OnChange = func([]Todo) { changes++ }
	tool := TodoWriteTool(tl)

	out, err := call(t, tool, threeTodos)
	if err != nil {
		t.Fatal(err)
	}
	for _, want := range []string{"3 项，1 项已完成", "[x] 读代码", "[>] 正在改 bug", "[ ] 跑测试", "继续按清单推进"} {
		if !strings.Contains(out, want) {
			t.Errorf("缺少 %q:\n%s", want, out)
		}
	}
	if items := tl.Items(); items[2].ActiveForm != "跑测试" {
		t.Errorf("没写 active_form 时应该用 content: %+v", items[2])
	}
	if changes != 1 {
		t.Errorf("OnChange 调用了 %d 次", changes)
	}
	// Items 返回的是副本。
	tl.Items()[0].Content = "被篡改"
	if tl.Items()[0].Content != "读代码" {
		t.Error("Items 应该返回副本")
	}
	// 整体替换。
	if _, err := call(t, tool, `{"todos":[{"content":"只剩这一项","status":"pending"}]}`); err != nil || len(tl.Items()) != 1 {
		t.Fatalf("%v %+v", err, tl.Items())
	}
	// 非法更新整体拒绝，旧列表不变。
	var many strings.Builder
	many.WriteString(`{"todos":[`)
	for i := 0; i < MaxTodos+1; i++ {
		if i > 0 {
			many.WriteByte(',')
		}
		fmt.Fprintf(&many, `{"content":"任务%d","status":"pending"}`, i)
	}
	many.WriteString(`]}`)
	bad := map[string]struct{ in, msg string }{
		"两项进行中": {`{"todos":[{"content":"a","status":"in_progress"},{"content":"b","status":"in_progress"}]}`, "同一时刻只能有一项"},
		"未知状态":  {`{"todos":[{"content":"a","status":"done"}]}`, "不合法"},
		"空内容":   {`{"todos":[{"content":"  ","status":"pending"}]}`, "是空的"},
		"太多":    {many.String(), "待办太多"},
		"格式错":   {`{"todos":"不是数组"}`, "参数不合法"},
	}
	for name, c := range bad {
		if _, err := call(t, tool, c.in); err == nil || !strings.Contains(err.Error(), c.msg) {
			t.Errorf("%s: 得到 %v，期望包含 %q", name, err, c.msg)
		}
		if items := tl.Items(); len(items) != 1 || items[0].Content != "只剩这一项" {
			t.Fatalf("%s: 非法更新不该改变旧列表: %+v", name, items)
		}
	}
	// 清空。
	if out, err := call(t, tool, `{"todos":[]}`); err != nil || out != "待办已清空" || len(tl.Items()) != 0 {
		t.Fatalf("%v %q", err, out)
	}
	// 全部完成。
	if out, _ := call(t, tool, `{"todos":[{"content":"a","status":"completed"}]}`); !strings.Contains(out, "全部完成") {
		t.Fatal(out)
	}
}

func TestTodoWriteNeedsNoApproval(t *testing.T) {
	tool := TodoWriteTool(&TodoList{})
	p := &Permissions{} // 没有批准器：任何需要询问的操作都会被拒绝
	if ok, why := p.Check(context.Background(), tool, []byte(threeTodos)); !ok {
		t.Fatal(why)
	}
}

func TestTodoRestoreReplaysLastSuccessfulCall(t *testing.T) {
	tl := &TodoList{}
	a, _ := newAgent(
		llm.CallTool("todo_write", threeTodos),
		llm.CallTool("todo_write", `{"todos":[{"content":"a","status":"in_progress"},{"content":"b","status":"in_progress"}]}`), // 失败的调用
		llm.Say("好"),
	)
	a.Tools = NewRegistry(TodoWriteTool(tl))
	if _, err := a.Send(context.Background(), "规划一下"); err != nil {
		t.Fatal(err)
	}
	if !a.Messages[4].Content[0].IsError {
		t.Fatal("第二次调用应该失败了")
	}
	fresh := &TodoList{}
	fresh.Restore(a.Messages)
	if fresh.String() != tl.String() || len(fresh.Items()) != 3 {
		t.Fatalf("恢复出来的应该是最后一次成功的清单:\n%s\n%s", fresh.String(), tl.String())
	}
	// 历史里没有 todo_write：清空。
	fresh.Restore([]llm.Message{llm.UserText("你好")})
	if len(fresh.Items()) != 0 {
		t.Fatal("没有记录时应该清空")
	}
	// nil 安全。
	var none *TodoList
	none.Restore(a.Messages)
	none.Clear()
	if none.String() != "" || none.Items() != nil {
		t.Fatal("nil 列表应该是空的")
	}
}

func TestREPLTodosCommandClearAndResume(t *testing.T) {
	ctx := context.Background()
	st := newStore(t)
	a1, _ := newAgent(llm.CallTool("todo_write", threeTodos), llm.Say("计划好了"))
	var out1 syncBuf
	r1 := NewREPL(a1, strings.NewReader(""), &out1)
	r1.Sessions, r1.Todos = st, &TodoList{}
	a1.Tools = NewRegistry(TodoWriteTool(r1.Todos))
	if err := r1.StartSession(""); err != nil {
		t.Fatal(err)
	}
	_ = r1.handle(ctx, "帮我规划一下")
	out1 = syncBuf{}
	_ = r1.handle(ctx, "/todos")
	if !strings.Contains(out1.String(), "[>] 正在改 bug") {
		t.Fatal(out1.String())
	}
	r1.Session.Close()

	// 重新启动并恢复会话：清单从历史里回来。
	a2, _ := newAgent()
	var out2 syncBuf
	r2 := NewREPL(a2, strings.NewReader(""), &out2)
	r2.Sessions, r2.Todos = st, &TodoList{}
	if err := r2.StartSession("latest"); err != nil {
		t.Fatal(err)
	}
	if len(r2.Todos.Items()) != 3 {
		t.Fatalf("恢复会话后清单应该回来: %+v", r2.Todos.Items())
	}
	// /clear 开新对话：清单清空。
	_ = r2.handle(ctx, "/clear")
	out2 = syncBuf{}
	_ = r2.handle(ctx, "/todos")
	if len(r2.Todos.Items()) != 0 || !strings.Contains(out2.String(), "没有待办") {
		t.Fatalf("%+v %s", r2.Todos.Items(), out2.String())
	}
	// 没配置 Todos 也不会崩。
	r2.Todos = nil
	_ = r2.handle(ctx, "/todos")
}
```

## 第 2 步：子代理

**子代理就是"在工具里再开一个 Agent"。** 它和主 Agent 的区别只有输入输出：

|  | 主 Agent | 子代理 |
| --- | --- | --- |
| 历史 | 整个对话 | **空的**，只有一条任务说明 |
| 工具 | 全部 | 去掉了 `task`（防递归）和 `todo_write`（防覆盖主清单）；`explore` 类型只保留读/搜索 |
| 权限 | 自己的 | **和主 Agent 共用同一个 `Permissions`**——子代理改文件、跑命令一样要问用户，计划模式下一样只读 |
| 产出 | 完整对话 | 只有**最后一条消息的文本**，作为 `task` 工具的结果交回 |
| 用量 | 记在 `Usage` | **也记进主 Agent 的 `Usage`**（不然 `/cost` 会少算），但**不进入**主 Agent 的上下文估算（`lastUsage`），因为那些 token 不在主对话里 |

几个值得讲的决定：

- **子代理看不到主对话。** 所以任务说明（`prompt`）必须写完整：目标、已知信息、想要的输出格式。工具描述里要明确告诉模型这一点，否则它会写出"修复刚才那个 bug"这种子代理无从理解的说明；
- **按需从父 Agent 现取配置**（`TaskTool(parent, …)` 在 `Run` 时才读 `parent.Provider`、`parent.Tools`、`parent.System`）。这样 `/model` 切换模型、工具集变化之后，子代理自动跟上，不需要重新创建工具；
- **系统提示词**：第一块换成专门的 `SubAgentPrompt`（告诉它"你是子代理，最后一条消息就是结果"），后面的块（环境、项目指令、技能目录）沿用主 Agent 的；
- **`task` 工具标为只读**：启动一个子代理本身不改任何东西。真正危险的动作发生在子代理调用 `write_file`/`bash` 时，那时会走共享的权限检查。如果把 `task` 本身也设成"需要批准"，用户每次都要多点一次确认，却没有多得到任何保护；
- **子代理出错的三种形态**：达到最大步数——**不是错误**，把它最后说的话连同一句说明交回去，因为已经做的调研往往有价值；提供者报错——工具错误，主 Agent 看到后可以自己决定重试或换做法；用户中断——工具错误，并把中断继续往上传；
- 现在是**串行**执行：模型一次发了两个 `task` 调用，也是一个接一个跑。并行需要处理共享的批准提示、输出交错、用量竞争，作为练习留给你（提示：`runTools` 里并行执行"全是只读"的那些调用）。

先给注册表加两个过滤方法。

**新建 `agent/registry_filter.go`**

```go
package agent

import "slices"

func (r *Registry) subset(keep func(Tool) bool) *Registry {
	out := &Registry{}
	if r == nil {
		return out
	}
	for _, t := range r.tools {
		if keep(t) {
			out.tools = append(out.tools, t)
		}
	}
	return out
}

// Only 返回只含指定名字的工具的新注册表（保持原有顺序）。不存在的名字被忽略。
func (r *Registry) Only(names ...string) *Registry {
	return r.subset(func(t Tool) bool { return slices.Contains(names, t.Name()) })
}

// Without 返回去掉指定名字的工具的新注册表。
func (r *Registry) Without(names ...string) *Registry {
	return r.subset(func(t Tool) bool { return !slices.Contains(names, t.Name()) })
}
```

**新建 `agent/task.go`**

```go
package agent

import (
	"context"
	"errors"
	"fmt"
	"strings"

	"example.com/miniagent/llm"
)

// DefaultSubAgentTurns 是子代理最多调用几次模型。
const DefaultSubAgentTurns = 30

// SubAgentPrompt 是子代理的系统提示词（第一块）。
const SubAgentPrompt = `你是 miniagent 派出的子代理，负责完成主代理交给你的一个独立任务。

- 你看不到主代理和用户之间的对话，任务说明就是你知道的一切。缺信息时自己在工作区里查，不要反问。
- 你的最后一条消息会原样作为结果交还给主代理，用户看不到它。所以：直接给出结论和证据（文件路径:行号、关键输出），不要寒暄，不要复述过程。
- 只做任务要求的事。任务是调研就不要修改任何文件。
- 做不到就明说原因，不要编造。`

// TaskConfig 配置 task 工具。
type TaskConfig struct {
	// MaxTurns 是子代理最多调用几次模型，0 表示 DefaultSubAgentTurns。
	MaxTurns int
	// OnProgress 在子代理每调用一个工具时被调用，参数是一句话描述，用于在终端显示进度。可以为 nil。
	OnProgress func(msg string)
}

type taskInput struct {
	Description string `json:"description"`
	Prompt      string `json:"prompt"`
	Kind        string `json:"kind"`
}

// exploreTools 是 explore 类型的子代理能用的工具：只读、只搜索。
var exploreTools = []string{"read_file", "glob", "grep"}

// TaskTool 让模型把一个独立的子任务交给子代理，只拿回结论。
// 子代理使用 parent 的模型、提示词、权限和工具（去掉 task 和 todo_write）；配置在每次调用时才从 parent 读取。
func TaskTool(parent *Agent, cfg TaskConfig) Tool {
	return NewTool(
		"task",
		"启动一个子代理，去完成一个独立的子任务，只把它的最终结论交回给你。子代理有自己全新的对话，中间读过的文件、搜索的过程都不会留在你的上下文里。\n"+
			"适合：大范围的搜索和调研（“这个接口在哪些地方被实现”）、需要读很多文件才能回答的问题、可以独立完成的子任务。\n"+
			"不适合：已经知道文件位置的读取、几行的小改动、需要和用户来回确认的事——这些直接做更快。\n"+
			"重要：子代理看不到你和用户的对话。prompt 要写成一份完整的任务说明：要达成什么、你已经知道什么、希望结论以什么形式给出（比如“列出文件路径和行号，不超过 10 条”）。\n"+
			"kind: explore 只能读文件和搜索（默认建议用于调研）；general 拥有和你相同的工具（除了 task），可以修改文件，同样受权限约束。子代理的结果用户看不到，需要你转述要点。",
		`{"type":"object","properties":{"description":{"type":"string","description":"3 到 8 个字的任务概括，显示给用户看"},"prompt":{"type":"string","description":"完整的任务说明"},"kind":{"type":"string","enum":["explore","general"],"description":"子代理的类型，默认 general"}},"required":["description","prompt"]}`,
		func(taskInput) bool { return true }, // 启动子代理本身不改任何东西；子代理的每个工具调用各自走权限检查
		func(in taskInput) string { return oneLine(in.Description, 50) },
		func(ctx context.Context, in taskInput) (string, error) {
			return runSubAgent(ctx, parent, cfg, in)
		},
	)
}

func runSubAgent(ctx context.Context, parent *Agent, cfg TaskConfig, in taskInput) (string, error) {
	prompt := strings.TrimSpace(in.Prompt)
	if prompt == "" {
		return "", errors.New("prompt 不能为空：要写清楚让子代理做什么")
	}
	tools := parent.Tools.Without("task", "todo_write")
	switch in.Kind {
	case "", "general":
	case "explore":
		tools = tools.Only(exploreTools...)
	default:
		return "", fmt.Errorf("未知的 kind %q，只能是 explore 或 general", in.Kind)
	}
	turns := cfg.MaxTurns
	if turns <= 0 {
		turns = DefaultSubAgentTurns
	}
	sys := llm.SystemText(SubAgentPrompt)
	sys.CacheControl = llm.Ephemeral()
	system := []llm.SystemBlock{sys}
	if len(parent.System) > 1 {
		system = append(system, parent.System[1:]...) // 环境、项目指令、技能目录
	}
	child := &Agent{
		Provider:      parent.Provider,
		Model:         parent.Model,
		MaxTokens:     parent.MaxTokens,
		MaxTurns:      turns,
		System:        system,
		Tools:         tools,
		Permissions:   parent.Permissions, // 共用：子代理改文件、跑命令一样要问用户
		NoCache:       parent.NoCache,
		ContextWindow: parent.ContextWindow,
		Compact:       parent.Compact,
	}
	if cfg.OnProgress != nil {
		child.OnToolCall = func(_, summary string) { cfg.OnProgress("  ↳ " + summary) }
	}

	res, err := child.Send(ctx, prompt)
	parent.account(child.Usage) // 花了就是花了，无论成败都记账；但不进 lastUsage：这些 token 不在主对话里

	switch {
	case errors.Is(err, ErrMaxTurns):
		text := strings.TrimSpace(res.Text)
		if text == "" {
			return fmt.Sprintf("（子任务用完了 %d 步仍没有给出结论。可以把任务拆小，或者换个问法再试）", turns), nil
		}
		return fmt.Sprintf("（子任务用完了 %d 步仍没有结束，下面是它最后说的话，可能不完整）\n%s", turns, text), nil
	case err != nil && ctx.Err() != nil:
		return "", fmt.Errorf("子任务被中断: %w", ctx.Err())
	case err != nil:
		return "", fmt.Errorf("子任务失败: %w", err)
	}
	if text := strings.TrimSpace(res.Text); text != "" {
		return text, nil
	}
	return "（子任务结束了，但没有给出结论）", nil
}
```

**新建 `agent/task_test.go`**

```go
package agent

import (
	"context"
	"errors"
	"os"
	"path/filepath"
	"slices"
	"strings"
	"testing"
	"time"

	"example.com/miniagent/llm"
)

// taskParent 造一个有文件工具、todo_write 和 task 的父 Agent。
func taskParent(t *testing.T, cfg TaskConfig, steps ...llm.Step) (*Agent, *llm.Script, *Files) {
	t.Helper()
	f := newFiles(t, map[string]string{"main.go": "package main\n// TODO: 修复\n"})
	a, s := newAgent(steps...)
	a.System = []llm.SystemBlock{llm.SystemText("父提示词"), llm.SystemText("环境: /proj")}
	a.Tools = NewRegistry(append(FileTools(f), TodoWriteTool(&TodoList{}))...)
	if err := a.Tools.Add(TaskTool(a, cfg)); err != nil {
		t.Fatal(err)
	}
	return a, s, f
}

func toolNames(r llm.Request) []string {
	var out []string
	for _, d := range r.Tools {
		out = append(out, d.Name)
	}
	return out
}

func usage(in, out int) *llm.Usage { return &llm.Usage{InputTokens: in, OutputTokens: out} }

func taskCall(input string) llm.Step {
	return llm.Step{Calls: []llm.Call{{Name: "task", Input: input}}, Usage: usage(10, 1)}
}

func TestRegistryOnlyAndWithout(t *testing.T) {
	f := newFiles(t, nil)
	r := NewRegistry(FileTools(f)...)
	if got := r.Only("grep", "read_file", "nope").Names(); !slices.Equal(got, []string{"read_file", "grep"}) {
		t.Fatalf("Only 应该保持原有顺序: %v", got)
	}
	if got := r.Without("write_file", "edit_file").Names(); !slices.Equal(got, []string{"read_file", "glob", "grep"}) {
		t.Fatalf("%v", got)
	}
	if len(r.Names()) != 5 {
		t.Fatal("原注册表不该被改动")
	}
	var nilReg *Registry
	if len(nilReg.Only("x").Names()) != 0 || len(nilReg.Without("x").Names()) != 0 {
		t.Fatal("nil 注册表过滤出来应该是空的")
	}
}

func TestTaskRunsChildAndReturnsOnlyItsConclusion(t *testing.T) {
	const prompt = "在工作区里找出所有 TODO 注释，只回答文件和行号"
	var progress []string
	a, s, _ := taskParent(t, TaskConfig{OnProgress: func(m string) { progress = append(progress, m) }},
		taskCall(`{"description":"找 TODO","prompt":"`+prompt+`","kind":"explore"}`),
		llm.Step{Calls: []llm.Call{{Name: "grep", Input: `{"pattern":"TODO"}`}}, Usage: usage(20, 2)},
		llm.Step{Text: "main.go:2 有一个 TODO", Usage: usage(30, 3)},
		llm.Step{Text: "找到了：main.go:2", Usage: usage(40, 4)},
	)
	r, err := a.Send(context.Background(), "项目里还有 TODO 吗")
	if err != nil {
		t.Fatal(err)
	}
	mustValid(t, a)
	if r.Text != "找到了：main.go:2" {
		t.Fatalf("%q", r.Text)
	}
	// 主对话里只有：用户提问、task 调用、task 结果、最终回答——子代理的 grep 过程不在里面。
	if len(a.Messages) != 4 {
		t.Fatalf("主对话应该只有 4 条消息，得到 %d", len(a.Messages))
	}
	if res := a.Messages[2].Content[0]; res.IsError || res.Content != "main.go:2 有一个 TODO" {
		t.Fatalf("%+v", res)
	}
	for _, m := range a.Messages {
		for _, u := range m.ToolUses() {
			if u.Name == "grep" {
				t.Fatal("子代理的工具调用不该出现在主对话里")
			}
		}
	}
	// 子代理收到的请求：任务说明是唯一的用户消息；explore 只有读/搜索；系统提示词的第一块换成了子代理的。
	reqs := s.Requests()
	if len(reqs) != 4 {
		t.Fatalf("总共应有 4 次模型调用，得到 %d", len(reqs))
	}
	c1 := reqs[1]
	if len(c1.Messages) != 1 || c1.Messages[0].Text() != prompt {
		t.Fatalf("子代理只该看到任务说明: %+v", c1.Messages)
	}
	if got := toolNames(c1); !slices.Equal(got, []string{"read_file", "glob", "grep"}) {
		t.Fatalf("explore 的工具: %v", got)
	}
	if c1.System[0].Text != SubAgentPrompt || c1.System[1].Text != "环境: /proj" || c1.System[0].CacheControl == nil {
		t.Fatalf("%+v", c1.System)
	}
	if got := toolNames(reqs[0]); !slices.Contains(got, "task") || !slices.Contains(got, "todo_write") {
		t.Fatalf("主 Agent 应该有 task: %v", got)
	}
	if last := reqs[2].Messages[2].Content[0]; last.Type != llm.TypeToolResult || !strings.Contains(last.Content, "main.go") {
		t.Fatalf("grep 的结果应该回到了子代理的对话里: %+v", last)
	}
	// 用量：四次调用都记在主 Agent 名下。
	if a.Usage.InputTokens != 100 || a.Usage.OutputTokens != 10 {
		t.Fatalf("用量: %+v", a.Usage)
	}
	// 但子代理的用量不算进主对话的上下文大小：最近一次用量是父 Agent 自己最后一次调用。
	if a.lastUsage.InputTokens != 40 {
		t.Fatalf("lastUsage: %+v", a.lastUsage)
	}
	if len(progress) != 1 || progress[0] != "  ↳ grep(TODO)" {
		t.Fatalf("进度: %q", progress)
	}
}

func TestTaskKindsAndInputErrors(t *testing.T) {
	a, s, _ := taskParent(t, TaskConfig{},
		taskCall(`{"description":"默认类型","prompt":"随便看看"}`),
		llm.Say("看完了"),
		llm.Say("好"),
	)
	if _, err := a.Send(context.Background(), "go"); err != nil {
		t.Fatal(err)
	}
	// 不写 kind 就是 general：有读写工具，但没有 task 和 todo_write。
	want := []string{"read_file", "write_file", "edit_file", "glob", "grep"}
	if got := toolNames(s.Requests()[1]); !slices.Equal(got, want) {
		t.Fatalf("general 的工具: %v", got)
	}
	// 输入错误：是工具错误，不是崩溃。
	tool, _ := a.Tools.Get("task")
	for _, in := range []string{`{"description":"x","prompt":"  "}`, `{"description":"x","prompt":"做事","kind":"turbo"}`} {
		if _, err := call(t, tool, in); err == nil {
			t.Errorf("%s 应该报错", in)
		}
	}
	if !tool.ReadOnly([]byte(`{}`)) || tool.Summary([]byte(`{"description":"找 TODO","prompt":"x"}`)) != "task(找 TODO)" {
		t.Fatal("启动子代理本身是只读操作")
	}
}

func TestTaskSharesPermissionsWithChild(t *testing.T) {
	var progress []string
	a, s, f := taskParent(t, TaskConfig{OnProgress: func(m string) { progress = append(progress, m) }},
		taskCall(`{"description":"写文件","prompt":"创建 x.txt"}`),
		llm.CallTool("write_file", `{"path":"x.txt","content":"hi"}`),
		llm.Say("写不了：需要用户批准"),
		llm.Say("子代理没能写入"),
	)
	a.Permissions = &Permissions{WS: f.WS} // 没有批准器：写文件会被拒绝；而 task 本身是只读的，不会被拒
	if _, err := a.Send(context.Background(), "建个文件"); err != nil {
		t.Fatal(err)
	}
	mustValid(t, a)
	if _, err := os.Stat(filepath.Join(f.WS.Root, "x.txt")); err == nil {
		t.Fatal("子代理绕过了权限检查")
	}
	denied := s.Requests()[2].Messages[2].Content[0]
	if !denied.IsError || !strings.Contains(denied.Content, "需要用户批准") {
		t.Fatalf("子代理的写入应该被共享的权限拒绝: %+v", denied)
	}
	if res := a.Messages[2].Content[0]; res.IsError || !strings.Contains(res.Content, "需要用户批准") {
		t.Fatalf("task 本身没有失败，应该把子代理的说法交回: %+v", res)
	}
	if len(progress) != 1 || !strings.HasPrefix(progress[0], "  ↳ write_file") {
		t.Fatalf("%q", progress)
	}
}

func TestTaskChildFailureModes(t *testing.T) {
	// 1. 提供者出错：task 失败（工具错误），主 Agent 继续。
	a, _, _ := taskParent(t, TaskConfig{},
		taskCall(`{"description":"查","prompt":"查一下"}`),
		llm.Step{Err: errors.New("网络断了")},
		llm.Say("子任务失败了，我自己来"),
	)
	if _, err := a.Send(context.Background(), "go"); err != nil {
		t.Fatal(err)
	}
	if res := a.Messages[2].Content[0]; !res.IsError || !strings.Contains(res.Content, "子任务失败") || !strings.Contains(res.Content, "网络断了") {
		t.Fatalf("%+v", res)
	}
	mustValid(t, a)

	// 2. 用完步数：不是错误，把最后说的话交回去，并说明不完整。
	grep := llm.Step{Text: "还在找……", Calls: []llm.Call{{Name: "grep", Input: `{"pattern":"TODO"}`}}}
	a, _, _ = taskParent(t, TaskConfig{MaxTurns: 2},
		taskCall(`{"description":"查","prompt":"查一下"}`),
		grep, grep,
		llm.Say("拿到了部分结果"),
	)
	if _, err := a.Send(context.Background(), "go"); err != nil {
		t.Fatal(err)
	}
	res := a.Messages[2].Content[0]
	if res.IsError || !strings.Contains(res.Content, "用完了 2 步") || !strings.Contains(res.Content, "还在找……") {
		t.Fatalf("%+v", res)
	}

	// 3. 用户中断：子任务被中断，中断继续往上传，历史依然合法。
	a, s, _ := taskParent(t, TaskConfig{},
		taskCall(`{"description":"查","prompt":"查一下"}`),
		llm.Step{Text: "开始", Wait: true},
	)
	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()
	done := make(chan error, 1)
	go func() { _, err := a.Send(ctx, "go"); done <- err }()
	for deadline := time.Now().Add(3 * time.Second); len(s.Requests()) < 2 && time.Now().Before(deadline); {
		time.Sleep(5 * time.Millisecond)
	}
	cancel()
	if err := <-done; !errors.Is(err, context.Canceled) {
		t.Fatalf("%v", err)
	}
	mustValid(t, a)
	if last := a.Messages[len(a.Messages)-1].Content[0]; !last.IsError || !strings.Contains(last.Content, "被中断") {
		t.Fatalf("%+v", last)
	}
}
```

## 第 3 步：运行

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./agent -v -count=1 -race -run 'Todo|Task|RegistryOnly'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestRegistryOnlyAndWithout
--- PASS: TestRegistryOnlyAndWithout (0.00s)
=== RUN   TestTaskRunsChildAndReturnsOnlyItsConclusion
--- PASS: TestTaskRunsChildAndReturnsOnlyItsConclusion (0.01s)
=== RUN   TestTaskKindsAndInputErrors
--- PASS: TestTaskKindsAndInputErrors (0.01s)
=== RUN   TestTaskSharesPermissionsWithChild
--- PASS: TestTaskSharesPermissionsWithChild (0.01s)
=== RUN   TestTaskChildFailureModes
--- PASS: TestTaskChildFailureModes (0.02s)
=== RUN   TestTodoWrite
--- PASS: TestTodoWrite (0.00s)
=== RUN   TestTodoWriteNeedsNoApproval
--- PASS: TestTodoWriteNeedsNoApproval (0.00s)
=== RUN   TestTodoRestoreReplaysLastSuccessfulCall
--- PASS: TestTodoRestoreReplaysLastSuccessfulCall (0.00s)
=== RUN   TestREPLTodosCommandClearAndResume
--- PASS: TestREPLTodosCommandClearAndResume (0.01s)
PASS
ok  	example.com/miniagent/agent	1.089s
```

运行：

```bash
go test ./... -race -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniagent/agent	6.566s
ok  	example.com/miniagent/llm	1.164s
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 待办工具做“增删改单项”的接口 | 模型容易漏更新；整张清单替换更简单、可校验（一项 `in_progress`、上限 50） |
| 子代理拥有 `task` 工具 | 无限递归，成本失控 |
| 子代理拥有 `todo_write` | 子代理覆盖主 Agent 的清单 |
| 子代理使用自己独立的权限对象 | 绕过主 Agent 的计划模式和用户批准；必须共用同一个 `Permissions` |
| 子代理的用量直接记进主对话的计量 | 子代理的上下文是独立的，会让主对话误以为上下文爆了；只计入成本，不计入 `lastUsage` |
| 子代理撞到轮数上限当成错误 | 应该作为带说明的非错误结果返回主 Agent，让它决定下一步 |

## 思考题

1. （原理）子代理“只交回最后一条消息”有什么好处和风险？
2. （变形）`explore` 类型和 `general` 类型的工具集分别是什么？为什么要分？
3. （场景）用户在计划模式下让模型派子代理改文件，会怎样？
4. （设计）为什么恢复会话时要从历史重放待办清单？

## 艾宾浩斯复习区

**次日**：说出子代理和主 Agent 在历史、工具、权限、产出上的 4 个区别。

**第 4 天**：写出待办清单的 3 条校验规则，以及它如何在恢复会话时复原。

- 答案要点（先自己做，再看答案）
    1. 好处：中间的几万 token 探索不污染主对话，之后每一轮都不用为它付费；风险：结论里漏掉的细节主 Agent 看不到，所以任务说明要写清楚需要什么。
    2. `explore` 只有读/搜索工具，用于安全的大范围探索；`general` 是主 Agent 的工具去掉 `task` 和 `todo_write`，能改文件。最小权限，探索类任务不应有写能力。
    3. 子代理共用同一个 `Permissions`，计划模式下仍然只读，写入被拒绝；子代理无法绕过主 Agent 的约束。
    4. 清单状态来自 `todo_write` 的工具调用，历史里已经有完整记录；重放避免为清单另建持久化。

> ⚠️
>
> **需核对**：子代理是同步串行执行的简化实现，没有并行子代理、没有独立模型选择。上限（50 项、30 轮）为教学默认值。
>
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 Anthropic API 的字段、模型名、窗口大小、缓存规则以官方文档为准，来源链接未逐条在线核对。

---

上一篇：[A.16 技能（Skills）下：skill 工具、斜杠调用与只读授权](A.16-%E6%8A%80%E8%83%BD%EF%BC%88Skills%EF%BC%89%E4%B8%8B%EF%BC%9Askill-%E5%B7%A5%E5%85%B7%E3%80%81%E6%96%9C%E6%9D%A0%E8%B0%83%E7%94%A8%E4%B8%8E%E5%8F%AA%E8%AF%BB%E6%8E%88%E6%9D%83.md)　｜　下一篇：[A.18 钩子（Hooks）：用你自己的脚本约束和扩展 Agent](A.18-%E9%92%A9%E5%AD%90%EF%BC%88Hooks%EF%BC%89%EF%BC%9A%E7%94%A8%E4%BD%A0%E8%87%AA%E5%B7%B1%E7%9A%84%E8%84%9A%E6%9C%AC%E7%BA%A6%E6%9D%9F%E5%92%8C%E6%89%A9%E5%B1%95-Agent.md)
