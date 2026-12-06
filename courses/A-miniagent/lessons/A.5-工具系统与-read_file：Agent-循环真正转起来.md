# A.5 工具系统与 read_file：Agent 循环真正转起来

> 必修 ｜ 建议 150 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 A · P0 必修｜预计 150 分钟｜前置：A.4｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

Agent 循环真正转起来：定义 `Tool` 接口与按固定顺序的注册表，用泛型 `NewTool[T]` 省掉重复的“解码参数→判错→执行”，实现带五类防护（`../`、前缀欺骗、符号链接逃逸、不存在的新文件、悬空符号链接）的工作区路径解析，再实现 `read_file`。循环里严守 `tool_use`/`tool_result` 配对的硬性规则。

## 为什么要有这一课（和你的工作的联系）

工具调用是所有 coding agent 的骨架。路径安全这一块与你做沙箱、做 k8s 挂载卷的权限检查是同一类问题：任何“只允许访问某个目录”的功能都会遇到符号链接逃逸。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `05-a5`。

**第 1 步：什么是"工具调用"。** 模型只会输出文字，不能自己读文件、跑命令。工具调用是一套协议：

1. 你在请求里告诉模型"你可以用这些工具"，每个工具有名字、说明、参数的 JSON Schema；
2. 模型觉得需要时，回答里会出现 `tool_use` 块（`id`、`name`、`input`），并且 `stop_reason` 是 `tool_use`；
3. **你的程序**去真正执行，然后把结果放进一条**用户消息**里的 `tool_result` 块（`tool_use_id` 对上 `id`），再发给模型；
4. 模型看到结果，继续回答——也可能又调用工具。这个循环就是 Agent 循环。

其中有一条**硬性规则**，违反了 API 直接返回 400：**每个 `tool_use` 都必须在紧接着的下一条用户消息里有且只有一个对应的 `tool_result`，并且 `tool_result` 要排在其他内容的前面**。不管执行成功、失败、被拒绝还是被用户中断，都要给结果。后面所有的功能（权限、中断、压缩……）都要小心不破坏这条规则，所以我们先写一个检查函数，之后每个测试都拿它验收历史。

**新建 `llm/pairing.go`**

```go
package llm

import "fmt"

// CheckPairing 检查消息历史是否满足 API 对工具调用的硬性要求：
//   - 助手消息里的每个 tool_use，都在紧接着的下一条用户消息里有且只有一个同 ID 的 tool_result；
//   - 用户消息里的 tool_result 必须排在其他内容之前；
//   - 用户消息里不能有没有对应 tool_use 的 tool_result。
func CheckPairing(msgs []Message) error {
	for i, m := range msgs {
		switch m.Role {
		case Assistant:
			uses := m.ToolUses()
			if len(uses) == 0 {
				continue
			}
			if i+1 >= len(msgs) {
				return fmt.Errorf("消息 %d 里的 tool_use 没有对应的 tool_result（历史在这里就结束了）", i)
			}
			next := msgs[i+1]
			if next.Role != User {
				return fmt.Errorf("消息 %d 里的 tool_use 后面跟的不是用户消息", i)
			}
			want := map[string]bool{}
			for _, u := range uses {
				want[u.ID] = true
			}
			sawOther := false
			for _, b := range next.Content {
				if b.Type != TypeToolResult {
					sawOther = true
					continue
				}
				if sawOther {
					return fmt.Errorf("消息 %d：tool_result 必须排在其他内容之前", i+1)
				}
				if !want[b.ToolUseID] {
					return fmt.Errorf("消息 %d：tool_result %q 没有对应的 tool_use，或者重复了", i+1, b.ToolUseID)
				}
				delete(want, b.ToolUseID)
			}
			for id := range want {
				return fmt.Errorf("消息 %d 里的 tool_use %q 没有对应的 tool_result", i, id)
			}
		case User:
			for _, b := range m.Content {
				if b.Type != TypeToolResult {
					continue
				}
				if i == 0 || msgs[i-1].Role != Assistant {
					return fmt.Errorf("消息 %d：tool_result %q 前面没有助手消息", i, b.ToolUseID)
				}
				found := false
				for _, u := range msgs[i-1].ToolUses() {
					if u.ID == b.ToolUseID {
						found = true
					}
				}
				if !found {
					return fmt.Errorf("消息 %d：tool_result %q 没有对应的 tool_use", i, b.ToolUseID)
				}
			}
		}
	}
	return nil
}
```

**新建 `llm/pairing_test.go`**

```go
package llm

import (
	"strings"
	"testing"
)

func use(id string) Block { return Block{Type: TypeToolUse, ID: id, Name: "x"} }

func TestCheckPairing(t *testing.T) {
	asst := func(bs ...Block) Message { return Message{Role: Assistant, Content: bs} }
	user := func(bs ...Block) Message { return Message{Role: User, Content: bs} }
	text := Block{Type: TypeText, Text: "t"}
	for _, tc := range []struct {
		name string
		msgs []Message
		bad  string // 空表示应该合法；否则是错误信息里应该出现的片段
	}{
		{"没有工具", []Message{UserText("a"), AssistantText("b")}, ""},
		{"一次调用", []Message{UserText("a"), asst(use("1")), user(ToolResult("1", "r", false))}, ""},
		{"并行调用，结果顺序不同", []Message{UserText("a"), asst(use("1"), use("2")), user(ToolResult("2", "r", false), ToolResult("1", "r", false))}, ""},
		{"结果后面跟文本", []Message{UserText("a"), asst(use("1")), user(ToolResult("1", "r", false), text)}, ""},
		{"历史在 tool_use 处结束", []Message{UserText("a"), asst(use("1"))}, "没有对应的 tool_result"},
		{"缺一个结果", []Message{UserText("a"), asst(use("1"), use("2")), user(ToolResult("1", "r", false))}, `"2"`},
		{"文本排在结果前面", []Message{UserText("a"), asst(use("1")), user(text, ToolResult("1", "r", false))}, "排在其他内容之前"},
		{"结果重复", []Message{UserText("a"), asst(use("1")), user(ToolResult("1", "r", false), ToolResult("1", "r", false))}, "重复"},
		{"孤立的结果", []Message{UserText("a"), AssistantText("b"), user(ToolResult("9", "r", false))}, "没有对应的 tool_use"},
		{"后面不是用户消息", []Message{UserText("a"), asst(use("1")), AssistantText("c")}, "不是用户消息"},
	} {
		err := CheckPairing(tc.msgs)
		switch {
		case tc.bad == "" && err != nil:
			t.Errorf("%s: 应该合法，得到 %v", tc.name, err)
		case tc.bad != "" && (err == nil || !strings.Contains(err.Error(), tc.bad)):
			t.Errorf("%s: 应该报错并包含 %q，得到 %v", tc.name, tc.bad, err)
		}
	}
}
```

**第 2 步：`Tool` 接口与注册表。** 一个工具要回答六个问题：叫什么、干什么用（给模型看的说明）、参数长什么样（JSON Schema）、这次调用会不会改东西（`ReadOnly`，权限系统要用）、一句话描述这次调用（`Summary`，给人看）、怎么执行（`Run`）。

每个工具的参数都是一个不同的结构体，如果每个工具都手写"解码 JSON → 判错 → 执行"，会有大量重复。用 Go 泛型写一个 `NewTool[T]`：你只需要提供一个接收 `T` 的普通函数，解码和报错由它负责。**参数解码失败不是程序错误**，是模型传错了参数，所以错误信息要写清楚，原样回给模型，它看到后通常会自己改对。

注册表有一个容易忽略的要求：**工具的顺序必须稳定**。工具定义是提示词缓存前缀的一部分，顺序变了缓存就全部失效。所以用切片保存注册顺序，不要遍历 map。

**新建 `agent/tool.go`**

```go
package agent

import (
	"context"
	"encoding/json"
	"fmt"
	"strings"

	"example.com/miniagent/llm"
)

// Tool 是 Agent 可以调用的一个能力。
type Tool interface {
	// Name 是工具名，模型靠它来调用。只能用字母、数字、下划线、短横线。
	Name() string
	// Description 是给模型看的说明：这个工具干什么、什么时候该用、有什么限制。写得好不好直接决定模型会不会用对。
	Description() string
	// Schema 是参数的 JSON Schema，顶层必须是 object。
	Schema() json.RawMessage
	// ReadOnly 报告这次调用是否只读、不会改变任何东西。权限系统据此决定要不要询问用户。
	ReadOnly(input json.RawMessage) bool
	// Summary 用一句话描述这次调用，给人看（权限询问、终端显示）。
	Summary(input json.RawMessage) string
	// Run 执行。返回的字符串是工具输出；返回 error 表示执行失败，错误信息会原样告诉模型。
	Run(ctx context.Context, input json.RawMessage) (string, error)
}

// typedTool 是 NewTool 返回的实现：先把 JSON 解码成 T，再调用你给的函数。
type typedTool[T any] struct {
	name, desc string
	schema     json.RawMessage
	readOnly   func(T) bool
	summary    func(T) string
	run        func(context.Context, T) (string, error)
}

// NewTool 用一组函数构造一个工具。readOnly 与 summary 可以为 nil（视为"会修改"和"只显示工具名"）。
func NewToolT any bool, summary func(T) string, run func(context.Context, T) (string, error)) Tool {
	if !json.Valid([]byte(schema)) {
		panic("agent: 工具 " + name + " 的 schema 不是合法 JSON") // 程序员的错误，启动时就该暴露
	}
	return &typedTool[T]{name, desc, json.RawMessage(schema), readOnly, summary, run}
}

func (t *typedTool[T]) Name() string            { return t.name }
func (t *typedTool[T]) Description() string     { return t.desc }
func (t *typedTool[T]) Schema() json.RawMessage { return t.schema }

func (t *typedTool[T]) decode(in json.RawMessage) (v T, err error) {
	if len(in) == 0 {
		in = json.RawMessage(`{}`)
	}
	if err := json.Unmarshal(in, &v); err != nil {
		return v, fmt.Errorf("参数不合法: %v（期望的格式见工具的 schema）", err)
	}
	return v, nil
}

func (t *typedTool[T]) ReadOnly(in json.RawMessage) bool {
	v, err := t.decode(in)
	if err != nil || t.readOnly == nil {
		return false // 拿不准就当成会修改，宁可多问一次
	}
	return t.readOnly(v)
}

func (t *typedTool[T]) Summary(in json.RawMessage) string {
	v, err := t.decode(in)
	if err != nil || t.summary == nil {
		return t.name
	}
	return t.name + "(" + t.summary(v) + ")"
}

func (t *typedTool[T]) Run(ctx context.Context, in json.RawMessage) (string, error) {
	v, err := t.decode(in)
	if err != nil {
		return "", err
	}
	return t.run(ctx, v)
}

// Registry 保存一组工具，并保持注册顺序。
type Registry struct {
	tools []Tool
}

// NewRegistry 创建注册表。工具名重复会 panic（程序员的错误）。
func NewRegistry(tools ...Tool) *Registry {
	r := &Registry{}
	for _, t := range tools {
		if err := r.Add(t); err != nil {
			panic(err)
		}
	}
	return r
}

// Add 注册一个工具。
func (r *Registry) Add(t Tool) error {
	if _, ok := r.Get(t.Name()); ok {
		return fmt.Errorf("agent: 工具 %q 重复注册", t.Name())
	}
	r.tools = append(r.tools, t)
	return nil
}

// Get 按名字查找。
func (r *Registry) Get(name string) (Tool, bool) {
	if r == nil {
		return nil, false
	}
	for _, t := range r.tools {
		if t.Name() == name {
			return t, true
		}
	}
	return nil, false
}

// Names 按注册顺序返回所有工具名。
func (r *Registry) Names() []string {
	if r == nil {
		return nil
	}
	out := make([]string, len(r.tools))
	for i, t := range r.tools {
		out[i] = t.Name()
	}
	return out
}

// Defs 生成发给模型的工具定义，顺序与注册顺序一致。
func (r *Registry) Defs() []llm.ToolDef {
	if r == nil {
		return nil
	}
	out := make([]llm.ToolDef, len(r.tools))
	for i, t := range r.tools {
		out[i] = llm.ToolDef{Name: t.Name(), Description: t.Description(), InputSchema: t.Schema()}
	}
	return out
}

// Truncate 把过长的文本截成"开头 + 提示 + 结尾"。工具输出过长会撑爆上下文，而且错误信息和结论往往在结尾，所以两头都要留。
func Truncate(s string, max int) string {
	if len(s) <= max {
		return s
	}
	head, tail := max*2/3, max/3
	// 别把一个多字节字符切成两半。
	for head > 0 && !isRuneStart(s[head]) {
		head--
	}
	start := len(s) - tail
	for start < len(s) && !isRuneStart(s[start]) {
		start++
	}
	return s[:head] + fmt.Sprintf("\n…[已截断 %d 字节]…\n", len(s)-head-(len(s)-start)) + s[start:]
}

func isRuneStart(b byte) bool { return b&0xC0 != 0x80 }

// oneLine 把文本压成一行并截短，用于 Summary。
func oneLine(s string, max int) string {
	s = strings.Join(strings.Fields(s), " ")
	if r := []rune(s); len(r) > max {
		return string(r[:max]) + "…"
	}
	return s
}
```

**第 3 步：路径安全。** 工具能读写文件，就必须保证它只能碰工作区里的文件。这是整个 Agent 里**最容易写出漏洞**的地方之一，几个经典的坑：

1. **`../` 穿越**：`src/../../etc/passwd`。先 `Clean` 再检查；
2. **前缀欺骗**：工作区是 `/work/proj`，路径是 `/work/proj-secrets/x`。用字符串前缀判断 `HasPrefix(p, root)` 会放行！必须按路径组件判断；
3. **符号链接逃逸**：工作区里有个 `link -> /etc`，路径 `link/passwd` 字面上在工作区内，实际指向外面。必须先解析符号链接再检查；
4. **文件还不存在**：写新文件时路径不存在，没法对它求真实路径。做法是找到**最长的已存在前缀**求真实路径，再把剩下的部分接回去；
5. **悬空的符号链接**：`evil -> /etc/newfile`（目标不存在）。它"不存在"，但写入它会在 `/etc` 创建文件。所以遇到"不存在"时要再用 `Lstat` 确认它是真的不存在，而不是一个悬空链接。

`Resolve` 返回的是解析符号链接之后的**真实路径**，后续一律用它去读写，而不是用户给的原始路径，这样检查和使用的是同一个东西。

**新建 `agent/workspace.go`**

```go
package agent

import (
	"errors"
	"fmt"
	"io/fs"
	"os"
	"path/filepath"
	"strings"
)

// Workspace 是 Agent 被允许碰的目录。
type Workspace struct {
	// Root 是工作区根目录，绝对路径，且已经解析过符号链接。
	Root string
}

// NewWorkspace 创建工作区。root 必须是已存在的目录。
func NewWorkspace(root string) (*Workspace, error) {
	abs, err := filepath.Abs(root)
	if err != nil {
		return nil, err
	}
	real, err := filepath.EvalSymlinks(abs)
	if err != nil {
		return nil, err
	}
	st, err := os.Stat(real)
	if err != nil {
		return nil, err
	}
	if !st.IsDir() {
		return nil, fmt.Errorf("%s 不是目录", root)
	}
	return &Workspace{Root: real}, nil
}

// Resolve 把用户（模型）给的路径变成工作区内的真实绝对路径。相对路径相对于工作区根目录。
// 路径指向工作区之外（含符号链接逃逸）时返回错误。路径本身可以不存在。
func (w *Workspace) Resolve(p string) (string, error) {
	if strings.TrimSpace(p) == "" {
		return "", errors.New("路径不能为空")
	}
	if !filepath.IsAbs(p) {
		p = filepath.Join(w.Root, p)
	}
	p = filepath.Clean(p)
	real, err := evalExisting(p)
	if err != nil {
		return "", err
	}
	if !within(w.Root, real) {
		return "", fmt.Errorf("路径 %q 在工作区 %s 之外，不允许访问", p, w.Root)
	}
	return real, nil
}

// Rel 把工作区内的绝对路径转成相对于根目录的路径，用于显示。
func (w *Workspace) Rel(p string) string {
	if r, err := filepath.Rel(w.Root, p); err == nil {
		return r
	}
	return p
}

// within 判断 p 是否等于 root 或在 root 之下。按路径组件判断，不能用字符串前缀。
func within(root, p string) bool {
	rel, err := filepath.Rel(root, p)
	if err != nil {
		return false
	}
	return rel == "." || (rel != ".." && !strings.HasPrefix(rel, ".."+string(filepath.Separator)))
}

// evalExisting 对 p 求真实路径：找到最长的已存在前缀，解析它的符号链接，再把不存在的部分接回去。
func evalExisting(p string) (string, error) {
	rest := ""
	cur := p
	for {
		real, err := filepath.EvalSymlinks(cur)
		if err == nil {
			return filepath.Join(real, rest), nil
		}
		if !errors.Is(err, fs.ErrNotExist) {
			return "", err
		}
		// "不存在"有可能是悬空的符号链接：它存在，只是指向的地方不存在。写它会在链接目标处创建文件。
		if _, lerr := os.Lstat(cur); lerr == nil {
			return "", fmt.Errorf("%s 是指向不存在位置的符号链接，拒绝访问", cur)
		}
		parent := filepath.Dir(cur)
		if parent == cur {
			return "", err
		}
		rest = filepath.Join(filepath.Base(cur), rest)
		cur = parent
	}
}
```

**新建 `agent/workspace_test.go`**

```go
package agent

import (
	"os"
	"path/filepath"
	"strings"
	"testing"
)

func TestResolve(t *testing.T) {
	base := t.TempDir()
	root := filepath.Join(base, "proj")
	outside := filepath.Join(base, "proj-secrets") // 前缀和 root 一样，但不在 root 里
	for _, d := range []string{root, filepath.Join(root, "src"), outside} {
		if err := os.MkdirAll(d, 0o755); err != nil {
			t.Fatal(err)
		}
	}
	_ = os.WriteFile(filepath.Join(root, "src", "a.go"), []byte("x"), 0o644)
	_ = os.WriteFile(filepath.Join(outside, "key"), []byte("secret"), 0o644)
	// 工作区里的几个符号链接：指向外面的目录、指向外面的文件、指向里面的文件、悬空的。
	_ = os.Symlink(outside, filepath.Join(root, "link-dir"))
	_ = os.Symlink(filepath.Join(outside, "key"), filepath.Join(root, "link-file"))
	_ = os.Symlink(filepath.Join(root, "src", "a.go"), filepath.Join(root, "link-inside"))
	_ = os.Symlink(filepath.Join(base, "nowhere", "new"), filepath.Join(root, "dangling"))

	w, err := NewWorkspace(root)
	if err != nil {
		t.Fatal(err)
	}
	ok := func(p string) {
		t.Helper()
		got, err := w.Resolve(p)
		if err != nil || !within(w.Root, got) {
			t.Errorf("Resolve(%q) = %q, %v，应该允许", p, got, err)
		}
	}
	bad := func(p string) {
		t.Helper()
		if got, err := w.Resolve(p); err == nil {
			t.Errorf("Resolve(%q) = %q，应该拒绝", p, got)
		}
	}
	ok("src/a.go")
	ok("./src/../src/a.go")
	ok("src/new/dir/file.go") // 文件还不存在
	ok(".")
	ok(filepath.Join(root, "src", "a.go"))
	ok("link-inside") // 指向工作区内部的链接没问题

	bad("")
	bad("../proj-secrets/key")        // .. 穿越，且前缀欺骗
	bad("src/../../proj-secrets/key") // 中间的 ..
	bad(outside)                      // 绝对路径，前缀欺骗
	bad(filepath.Join(outside, "key"))
	bad("/etc/passwd")
	bad("link-dir/key")         // 目录符号链接逃逸
	bad("link-dir/new-file")    // 通过逃逸的目录创建新文件
	bad("link-file")            // 文件符号链接逃逸
	bad("dangling")             // 悬空链接：写它会在工作区外创建文件
	bad("src/../../../../etc/") // 多重 ..
	t.Logf("工作区根目录 %s；穿越、前缀欺骗、符号链接逃逸、悬空链接都被拒绝", w.Root)
}

func TestResolveErrorMentionsWorkspace(t *testing.T) {
	w, _ := NewWorkspace(t.TempDir())
	_, err := w.Resolve("/etc/passwd")
	if err == nil || !strings.Contains(err.Error(), "工作区") {
		t.Fatalf("err=%v", err)
	}
}
```

**第 4 步：read_file。** 看起来最简单的工具，细节其实最多——因为它的输出会占用模型宝贵的上下文：

- 输出带**行号**（`cat -n` 风格）。模型之后做编辑时靠行号和内容定位，没有行号它很容易数错行；
- 支持 `offset` / `limit` 读一段，大文件分几次读，而不是一口气塞满上下文；
- 默认最多读 2000 行；单行超过 2000 个字符就截断（压缩过的 JS、日志里的超长行）；
- 二进制文件直接拒绝（前 8000 字节里有 NUL）——把一张图片的字节当文字塞给模型，只会浪费上下文；
- 错误信息要**有用**：不存在时告诉它这是哪个路径，目录时告诉它该用什么工具；
- 记下"读过这个文件，当时的修改时间和大小"，下一课的 `edit_file` 要用它防止覆盖用户在中间做的修改。

`Files` 把工作区和"读过哪些文件"的记录绑在一起，后面所有文件类工具共用它。

**新建 `agent/files.go`**

```go
package agent

import (
	"bufio"
	"bytes"
	"context"
	"fmt"
	"io"
	"os"
	"strings"
	"sync"
	"time"
)

// Files 是文件类工具共享的状态：工作区，加上"读过哪些文件"的记录。
type Files struct {
	WS *Workspace

	mu   sync.Mutex
	read map[string]fileStamp
}

// fileStamp 记录读取文件那一刻文件的状态。
type fileStamp struct {
	mod  time.Time
	size int64
}

// NewFiles 创建以 root 为工作区的文件工具集。
func NewFiles(root string) (*Files, error) {
	ws, err := NewWorkspace(root)
	if err != nil {
		return nil, err
	}
	return &Files{WS: ws, read: map[string]fileStamp{}}, nil
}

func (f *Files) noteRead(path string) {
	if st, err := os.Stat(path); err == nil {
		f.mu.Lock()
		f.read[path] = fileStamp{st.ModTime(), st.Size()}
		f.mu.Unlock()
	}
}

const (
	defaultReadLimit = 2000
	maxLineChars     = 2000
	maxScanLine      = 1 << 20
)

type readInput struct {
	Path   string `json:"path"`
	Offset int    `json:"offset"`
	Limit  int    `json:"limit"`
}

// ReadFileTool 读取文件内容，带行号。
func ReadFileTool(f *Files) Tool {
	return NewTool(
		"read_file",
		"读取工作区里的一个文本文件，输出每行带行号。大文件用 offset（从第几行开始，从 1 计）和 limit（读几行）分段读；默认最多读 2000 行。路径可以是相对工作区根目录的相对路径。修改文件之前必须先读它。",
		`{"type":"object","properties":{"path":{"type":"string","description":"文件路径"},"offset":{"type":"integer","description":"起始行号，从 1 开始，默认 1"},"limit":{"type":"integer","description":"最多读多少行，默认 2000"}},"required":["path"]}`,
		func(readInput) bool { return true },
		func(in readInput) string { return in.Path },
		func(ctx context.Context, in readInput) (string, error) { return f.readFile(in) },
	)
}

func (f *Files) readFile(in readInput) (string, error) {
	path, err := f.WS.Resolve(in.Path)
	if err != nil {
		return "", err
	}
	st, err := os.Stat(path)
	if err != nil {
		if os.IsNotExist(err) {
			return "", fmt.Errorf("文件不存在: %s", f.WS.Rel(path))
		}
		return "", err
	}
	if st.IsDir() {
		return "", fmt.Errorf("%s 是目录，不是文件；列目录请用 glob 工具", f.WS.Rel(path))
	}
	fh, err := os.Open(path)
	if err != nil {
		return "", err
	}
	defer fh.Close()

	br := bufio.NewReader(fh)
	head, _ := br.Peek(8000)
	if bytes.IndexByte(head, 0) >= 0 {
		return "", fmt.Errorf("%s 看起来是二进制文件，不能当文本读取", f.WS.Rel(path))
	}
	f.noteRead(path)
	if st.Size() == 0 {
		return "（文件是空的）", nil
	}

	offset, limit := max(in.Offset, 1), in.Limit
	if limit <= 0 {
		limit = defaultReadLimit
	}
	sc := bufio.NewScanner(br)
	sc.Buffer(make([]byte, 64*1024), maxScanLine)
	var sb strings.Builder
	line, shown := 0, 0
	more := false
	for sc.Scan() {
		line++
		if line < offset {
			continue
		}
		if shown >= limit {
			more = true
			break
		}
		text := sc.Text()
		if r := []rune(text); len(r) > maxLineChars {
			text = string(r[:maxLineChars]) + fmt.Sprintf("…[这一行太长，已截断，共 %d 个字符]", len(r))
		}
		fmt.Fprintf(&sb, "%6d\t%s\n", line, text)
		shown++
	}
	if err := sc.Err(); err != nil && err != io.EOF {
		return "", fmt.Errorf("读取 %s 失败: %v（可能不是文本文件）", f.WS.Rel(path), err)
	}
	if shown == 0 {
		return "", fmt.Errorf("%s 只有 %d 行，offset=%d 超出范围", f.WS.Rel(path), line, offset)
	}
	if more {
		fmt.Fprintf(&sb, "[还有更多行没有显示；用 offset=%d 继续读]\n", offset+shown)
	}
	return sb.String(), nil
}
```

**第 5 步：Agent 循环。** 现在把工具接进循环。几个设计决定：

- **判断是否继续，看有没有 `tool_use` 块，而不是看 `stop_reason`。** 因为不管 `stop_reason` 是什么，只要助手消息里有 `tool_use`，就必须给结果，否则历史就坏了；
- **一条助手消息里的多个工具调用，结果放进同一条用户消息**，顺序和调用一致；
- **工具失败不是 Agent 失败。** 工具不存在、参数不对、执行出错、甚至 panic，都变成 `is_error: true` 的结果交给模型——它看到错误通常能自己改正。只有"模型调用本身失败"才终止循环；
- **模型调用失败时，只回滚"正在进行的这一次调用"**，不回滚已经完成的步骤。已经执行过的工具可能改了文件，历史里必须保留这个事实；
- **有轮数上限**，防止模型陷入死循环一直调用工具；检查放在"调用模型之前"，所以停下来时历史一定是完整的；
- **用户在工具执行中途取消**：还没执行的工具也要补一个"被中断"的结果，历史才合法；
- 如果上一轮是在工具结果之后失败的，历史最后一条是用户消息，这时新的用户输入要**合并进同一条消息**（`tool_result` 在前、文本在后），不要产生连续两条用户消息。

**整体替换为 `agent/agent.go`**

```go
// Package agent 实现 Agent 循环以及围绕它的一切：工具、权限、会话、压缩、技能……
package agent

import (
	"context"
	"errors"
	"fmt"
	"strings"

	"example.com/miniagent/llm"
)

// DefaultMaxTokens 是每次回答最多生成多少 token。
const DefaultMaxTokens = 8192

// DefaultMaxTurns 是一次 Send 里最多调用几次模型，防止陷入工具调用的死循环。
const DefaultMaxTurns = 50

// MaxToolOutput 是单个工具输出的字节上限。
const MaxToolOutput = 100_000

// ErrMaxTurns 表示一次 Send 里模型调用的次数达到了上限。
var ErrMaxTurns = errors.New("agent: 达到了单轮最大步数")

// Agent 持有一场对话的全部状态。不是并发安全的：同一时刻只能有一个 Send 在运行。
type Agent struct {
	// 与模型对话的接口。
	Provider llm.Provider
	// 模型名。
	Model string
	// 每次回答的 token 上限，0 表示 DefaultMaxTokens。
	MaxTokens int
	// 单次 Send 最多调用几次模型，0 表示 DefaultMaxTurns。
	MaxTurns int
	// 系统提示词。
	System []llm.SystemBlock
	// 可用的工具，可以为 nil。
	Tools *Registry
	// 对话历史。
	Messages []llm.Message

	// 文本增量到达时调用，用来边收边显示。
	OnText func(string)
	// 工具开始执行时调用，summary 是一句话描述。
	OnToolCall func(name, summary string)
	// 工具执行完毕时调用。
	OnToolResult func(name, output string, isError bool)

	// 累计的 token 用量。
	Usage llm.Usage
}

// Result 是 Send 的结果。
type Result struct {
	// 助手最后一条消息里的文本。
	Text string
	// 最后一次模型调用为什么停下。
	StopReason string
}

// checkpoint 是历史的一个"安全点"，失败时可以退回到这里。
type checkpoint struct {
	n    int
	last *llm.Message // 安全点处最后一条消息的副本（合并用户输入时会修改它）
}

func (a *Agent) checkpoint() checkpoint {
	c := checkpoint{n: len(a.Messages)}
	if c.n > 0 {
		m := a.Messages[c.n-1]
		m.Content = append([]llm.Block(nil), m.Content...)
		c.last = &m
	}
	return c
}

func (a *Agent) restore(c checkpoint) {
	a.Messages = a.Messages[:c.n]
	if c.last != nil {
		a.Messages[c.n-1] = *c.last
	}
}

// appendUserText 追加用户输入。如果历史最后一条已经是用户消息（上一轮停在工具结果之后），就合并进去。
func (a *Agent) appendUserText(text string) {
	b := llm.Block{Type: llm.TypeText, Text: text}
	if n := len(a.Messages); n > 0 && a.Messages[n-1].Role == llm.User {
		a.Messages[n-1].Content = append(append([]llm.Block(nil), a.Messages[n-1].Content...), b)
		return
	}
	a.Messages = append(a.Messages, llm.Message{Role: llm.User, Content: []llm.Block{b}})
}

// Send 追加一条用户消息，让模型回答；模型要用工具就执行并把结果还给它，直到这一轮结束。
func (a *Agent) Send(ctx context.Context, text string) (Result, error) {
	if a.Provider == nil {
		return Result{}, errors.New("agent: 没有设置 Provider")
	}
	if strings.TrimSpace(text) == "" {
		return Result{}, errors.New("agent: 消息不能为空")
	}
	cp := a.checkpoint()
	a.appendUserText(text)

	maxTurns := a.MaxTurns
	if maxTurns <= 0 {
		maxTurns = DefaultMaxTurns
	}
	var last llm.Response
	for turn := 0; ; turn++ {
		if turn >= maxTurns {
			// 检查放在调用模型之前：走到这里时历史最后是一组完整的工具结果，是合法的。
			return Result{Text: last.Message.Text(), StopReason: last.StopReason}, ErrMaxTurns
		}
		resp, err := a.Provider.Stream(ctx, a.request(), llm.Handler{OnText: a.OnText})
		if err != nil {
			a.restore(cp) // 只退回这一次调用；之前完成的步骤（可能已经改了文件）要保留
			return Result{}, err
		}
		last = resp
		a.account(resp.Usage)
		a.Messages = append(a.Messages, resp.Message)

		uses := resp.Message.ToolUses()
		if len(uses) == 0 {
			return Result{Text: resp.Message.Text(), StopReason: resp.StopReason}, nil
		}
		results, ctxErr := a.runTools(ctx, uses)
		a.Messages = append(a.Messages, llm.Message{Role: llm.User, Content: results})
		if ctxErr != nil {
			return Result{Text: resp.Message.Text(), StopReason: resp.StopReason}, ctxErr
		}
		cp = a.checkpoint()
	}
}

// runTools 依次执行一组工具调用，返回对应的 tool_result 块。每个 tool_use 都一定有一个结果。
func (a *Agent) runTools(ctx context.Context, uses []llm.Block) ([]llm.Block, error) {
	out := make([]llm.Block, 0, len(uses))
	for _, u := range uses {
		if ctx.Err() != nil {
			out = append(out, llm.ToolResult(u.ID, "用户中断了操作，这个工具没有执行。", true))
			continue
		}
		content, isErr := a.runTool(ctx, u)
		out = append(out, llm.ToolResult(u.ID, content, isErr))
	}
	return out, ctx.Err()
}

// runTool 执行一次工具调用。任何失败都变成 isError 的结果，而不是终止 Agent。
func (a *Agent) runTool(ctx context.Context, u llm.Block) (content string, isErr bool) {
	tool, ok := a.Tools.Get(u.Name)
	if !ok {
		return fmt.Sprintf("没有名为 %q 的工具。可用的工具: %s", u.Name, strings.Join(a.Tools.Names(), ", ")), true
	}
	if a.OnToolCall != nil {
		a.OnToolCall(u.Name, tool.Summary(u.Input))
	}
	defer func() {
		if r := recover(); r != nil {
			content, isErr = fmt.Sprintf("工具 %s 内部出错（panic）: %v", u.Name, r), true
		}
		if a.OnToolResult != nil {
			a.OnToolResult(u.Name, content, isErr)
		}
	}()
	out, err := tool.Run(ctx, u.Input)
	if err != nil {
		return err.Error(), true
	}
	out = Truncate(out, MaxToolOutput)
	if out == "" {
		out = "（没有输出）"
	}
	return out, false
}

func (a *Agent) request() llm.Request {
	mt := a.MaxTokens
	if mt == 0 {
		mt = DefaultMaxTokens
	}
	return llm.Request{Model: a.Model, MaxTokens: mt, System: a.System, Messages: a.Messages, Tools: a.Tools.Defs()}
}

// account 把一次调用的用量累加进总用量。
func (a *Agent) account(u llm.Usage) {
	a.Usage.InputTokens += u.InputTokens
	a.Usage.OutputTokens += u.OutputTokens
	a.Usage.CacheCreationInputTokens += u.CacheCreationInputTokens
	a.Usage.CacheReadInputTokens += u.CacheReadInputTokens
}
```

**第 6 步：测试工具本身。**

**新建 `agent/files_test.go`**

```go
package agent

import (
	"context"
	"encoding/json"
	"fmt"
	"os"
	"path/filepath"
	"strings"
	"testing"
)

// newFiles 在临时目录里建一个工作区，并写入 files（路径 → 内容）。
func newFiles(t *testing.T, files map[string]string) *Files {
	t.Helper()
	root := t.TempDir()
	for p, c := range files {
		full := filepath.Join(root, p)
		if err := os.MkdirAll(filepath.Dir(full), 0o755); err != nil {
			t.Fatal(err)
		}
		if err := os.WriteFile(full, []byte(c), 0o644); err != nil {
			t.Fatal(err)
		}
	}
	f, err := NewFiles(root)
	if err != nil {
		t.Fatal(err)
	}
	return f
}

// call 调用工具，返回输出或错误信息。
func call(t *testing.T, tool Tool, in string) (string, error) {
	t.Helper()
	return tool.Run(context.Background(), json.RawMessage(in))
}

func TestReadFileNumbersLines(t *testing.T) {
	f := newFiles(t, map[string]string{"a.go": "package a\n\nfunc A() {}\n"})
	out, err := call(t, ReadFileTool(f), `{"path":"a.go"}`)
	if err != nil {
		t.Fatal(err)
	}
	want := "     1\tpackage a\n     2\t\n     3\tfunc A() {}\n"
	if out != want {
		t.Fatalf("得到 %q\n期望 %q", out, want)
	}
	t.Logf("\n%s", out)
}

func TestReadFileOffsetLimit(t *testing.T) {
	var sb strings.Builder
	for i := 1; i <= 10; i++ {
		fmt.Fprintf(&sb, "line%d\n", i)
	}
	f := newFiles(t, map[string]string{"big.txt": sb.String()})
	out, err := call(t, ReadFileTool(f), `{"path":"big.txt","offset":4,"limit":3}`)
	if err != nil {
		t.Fatal(err)
	}
	if !strings.HasPrefix(out, "     4\tline4\n     5\tline5\n     6\tline6\n") || !strings.Contains(out, "offset=7") {
		t.Fatalf("%q", out)
	}
	// 读到最后：没有"还有更多"的提示。
	out, _ = call(t, ReadFileTool(f), `{"path":"big.txt","offset":9}`)
	if strings.Contains(out, "还有更多") || !strings.Contains(out, "line10") {
		t.Fatalf("%q", out)
	}
	if _, err := call(t, ReadFileTool(f), `{"path":"big.txt","offset":99}`); err == nil || !strings.Contains(err.Error(), "超出范围") {
		t.Fatalf("err=%v", err)
	}
}

func TestReadFileGuards(t *testing.T) {
	f := newFiles(t, map[string]string{
		"empty.txt":  "",
		"bin.dat":    "abc\x00def",
		"long.txt":   strings.Repeat("x", 5000) + "\nshort\n",
		"sub/in.txt": "hi",
	})
	rt := ReadFileTool(f)
	if out, err := call(t, rt, `{"path":"empty.txt"}`); err != nil || !strings.Contains(out, "空的") {
		t.Fatalf("%q %v", out, err)
	}
	if _, err := call(t, rt, `{"path":"bin.dat"}`); err == nil || !strings.Contains(err.Error(), "二进制") {
		t.Fatalf("err=%v", err)
	}
	if out, _ := call(t, rt, `{"path":"long.txt"}`); !strings.Contains(out, "已截断，共 5000 个字符") || !strings.Contains(out, "short") || len(out) > 2200 {
		t.Fatalf("长行没有被截断: len=%d", len(out))
	}
	if _, err := call(t, rt, `{"path":"sub"}`); err == nil || !strings.Contains(err.Error(), "是目录") {
		t.Fatalf("err=%v", err)
	}
	if _, err := call(t, rt, `{"path":"nope.txt"}`); err == nil || !strings.Contains(err.Error(), "文件不存在") {
		t.Fatalf("err=%v", err)
	}
	if _, err := call(t, rt, `{"path":"../outside"}`); err == nil || !strings.Contains(err.Error(), "工作区") {
		t.Fatalf("err=%v", err)
	}
	if _, err := call(t, rt, `{"path": 123}`); err == nil || !strings.Contains(err.Error(), "参数不合法") {
		t.Fatalf("err=%v", err)
	}
	if _, err := call(t, rt, `{}`); err == nil {
		t.Fatal("缺少 path 应该报错")
	}
}

func TestToolMetadata(t *testing.T) {
	f := newFiles(t, nil)
	rt := ReadFileTool(f)
	if !rt.ReadOnly(json.RawMessage(`{"path":"a"}`)) || rt.Summary(json.RawMessage(`{"path":"src/a.go"}`)) != "read_file(src/a.go)" {
		t.Fatal("元信息不对")
	}
	if rt.ReadOnly(json.RawMessage(`{bad json`)) {
		t.Fatal("参数解析失败时应该保守地当成会修改")
	}
	var schema map[string]any
	if err := json.Unmarshal(rt.Schema(), &schema); err != nil || schema["type"] != "object" {
		t.Fatalf("schema: %v %v", schema, err)
	}
}

func TestRegistryKeepsOrderAndRejectsDuplicates(t *testing.T) {
	f := newFiles(t, nil)
	other := NewTool("alpha", "d", `{"type":"object"}`, nil, nil, func(context.Context, struct{}) (string, error) { return "", nil })
	r := NewRegistry(ReadFileTool(f), other)
	if got := strings.Join(r.Names(), ","); got != "read_file,alpha" {
		t.Fatalf("顺序应该是注册顺序而不是字母序: %s", got)
	}
	defs := r.Defs()
	if len(defs) != 2 || defs[0].Name != "read_file" || defs[1].Name != "alpha" {
		t.Fatalf("%+v", defs)
	}
	if err := r.Add(other); err == nil {
		t.Fatal("重复注册应该报错")
	}
	var nilReg *Registry
	if nilReg.Defs() != nil || len(nilReg.Names()) != 0 {
		t.Fatal("nil 注册表应该表现得像空的")
	}
}

func TestTruncateKeepsBothEnds(t *testing.T) {
	s := strings.Repeat("头", 1000) + strings.Repeat("中", 5000) + strings.Repeat("尾", 1000)
	out := Truncate(s, 3000)
	if !strings.HasPrefix(out, "头头头") || !strings.HasSuffix(out, "尾尾尾") || !strings.Contains(out, "已截断") || len(out) > 3100 {
		t.Fatalf("len=%d", len(out))
	}
	for _, r := range out { // 不能切出非法 UTF-8
		if r == '�' {
			t.Fatal("切断了多字节字符")
		}
	}
	if Truncate("短", 100) != "短" {
		t.Fatal("短文本不该被改动")
	}
}
```

**第 7 步：测试 Agent 循环。** 这些测试每一个都对应循环里的一条设计决定，每个测试最后都用 `CheckPairing` 验收历史。

**新建 `agent/loop_test.go`**

```go
package agent

import (
	"context"
	"errors"
	"strings"
	"testing"

	"example.com/miniagent/llm"
)

// toolAgent 创建一个带 read_file 工具的 Agent。
func toolAgent(t *testing.T, files map[string]string, steps ...llm.Step) (*Agent, *llm.Script) {
	t.Helper()
	f := newFiles(t, files)
	a, s := newAgent(steps...)
	a.Tools = NewRegistry(ReadFileTool(f))
	return a, s
}

func mustValid(t *testing.T, a *Agent) {
	t.Helper()
	if err := llm.CheckPairing(a.Messages); err != nil {
		t.Fatalf("历史不合法: %v\n%+v", err, a.Messages)
	}
}

func TestToolLoopReadFile(t *testing.T) {
	a, s := toolAgent(t, map[string]string{"main.go": "package main\n"},
		llm.SayAndCall("我先读一下文件。", "read_file", `{"path":"main.go"}`),
		llm.Say("这是一个 main 包。"),
	)
	var calls, results []string
	a.OnToolCall = func(name, sum string) { calls = append(calls, sum) }
	a.OnToolResult = func(name, out string, isErr bool) { results = append(results, out) }

	r, err := a.Send(context.Background(), "看看 main.go")
	if err != nil {
		t.Fatal(err)
	}
	if r.Text != "这是一个 main 包。" || r.StopReason != llm.StopEndTurn {
		t.Fatalf("%+v", r)
	}
	mustValid(t, a)
	// user → assistant(tool_use) → user(tool_result) → assistant
	if len(a.Messages) != 4 || a.Messages[2].Role != llm.User || a.Messages[2].Content[0].Type != llm.TypeToolResult {
		t.Fatalf("历史结构: %+v", a.Messages)
	}
	if got := a.Messages[2].Content[0].Content; got != "     1\tpackage main\n" {
		t.Fatalf("工具结果: %q", got)
	}
	// 第二次请求必须带上工具定义和工具结果。
	reqs := s.Requests()
	if len(reqs) != 2 || len(reqs[0].Tools) != 1 || reqs[0].Tools[0].Name != "read_file" {
		t.Fatalf("请求: %+v", reqs)
	}
	if len(reqs[1].Messages) != 3 || reqs[1].Messages[2].Content[0].ToolUseID != a.Messages[1].ToolUses()[0].ID {
		t.Fatalf("第二次请求: %+v", reqs[1].Messages)
	}
	if len(calls) != 1 || calls[0] != "read_file(main.go)" || len(results) != 1 {
		t.Fatalf("回调: %v %v", calls, results)
	}
}

func TestParallelToolCallsShareOneUserMessage(t *testing.T) {
	a, _ := toolAgent(t, map[string]string{"a.txt": "AAA\n", "b.txt": "BBB\n"},
		llm.Step{Calls: []llm.Call{{Name: "read_file", Input: `{"path":"a.txt"}`}, {Name: "read_file", Input: `{"path":"b.txt"}`}}},
		llm.Say("好了"),
	)
	if _, err := a.Send(context.Background(), "读两个文件"); err != nil {
		t.Fatal(err)
	}
	mustValid(t, a)
	res := a.Messages[2].Content
	if len(res) != 2 || !strings.Contains(res[0].Content, "AAA") || !strings.Contains(res[1].Content, "BBB") {
		t.Fatalf("两个结果应该在同一条用户消息里，且顺序一致: %+v", res)
	}
}

func TestToolFailuresBecomeErrorResults(t *testing.T) {
	panicTool := NewTool("boom", "会 panic", `{"type":"object"}`, nil, nil, func(context.Context, struct{}) (string, error) { panic("炸了") })
	a, _ := toolAgent(t, nil,
		llm.Step{Calls: []llm.Call{
			{Name: "no_such_tool"},
			{Name: "read_file", Input: `{"path":"nope.txt"}`},
			{Name: "read_file", Input: `{"path": 5}`},
			{Name: "boom"},
		}},
		llm.Say("我知道了"),
	)
	_ = a.Tools.Add(panicTool)
	r, err := a.Send(context.Background(), "试试各种失败")
	if err != nil || r.Text != "我知道了" {
		t.Fatalf("工具失败不该终止 Agent: %v %+v", err, r)
	}
	mustValid(t, a)
	res := a.Messages[2].Content
	wants := []string{"没有名为", "文件不存在", "参数不合法", "panic"}
	for i, w := range wants {
		if !res[i].IsError || !strings.Contains(res[i].Content, w) {
			t.Errorf("结果 %d: %+v，应该是包含 %q 的错误", i, res[i], w)
		}
	}
	if !strings.Contains(res[0].Content, "read_file") {
		t.Errorf("找不到工具时应该列出可用的工具: %q", res[0].Content)
	}
}

func TestMaxTurnsStopsRunawayLoop(t *testing.T) {
	loop := llm.CallTool("read_file", `{"path":"a.txt"}`)
	a, s := toolAgent(t, map[string]string{"a.txt": "x"}, loop, loop, loop, loop, loop)
	a.MaxTurns = 3
	_, err := a.Send(context.Background(), "一直读")
	if !errors.Is(err, ErrMaxTurns) {
		t.Fatalf("err=%v", err)
	}
	if len(s.Requests()) != 3 {
		t.Fatalf("应该只调用 3 次模型，实际 %d", len(s.Requests()))
	}
	mustValid(t, a) // 停下时历史是完整的
}

func TestCancelDuringToolsFillsInterruptedResults(t *testing.T) {
	ctx, cancel := context.WithCancel(context.Background())
	stop := NewTool("stop", "取消 ctx", `{"type":"object"}`, nil, nil, func(context.Context, struct{}) (string, error) {
		cancel() // 模拟用户在第一个工具执行期间按了 Ctrl-C
		return "ok", nil
	})
	a, _ := toolAgent(t, map[string]string{"a.txt": "x"},
		llm.Step{Calls: []llm.Call{{Name: "stop"}, {Name: "read_file", Input: `{"path":"a.txt"}`}, {Name: "read_file", Input: `{"path":"a.txt"}`}}},
	)
	_ = a.Tools.Add(stop)
	_, err := a.Send(ctx, "go")
	if !errors.Is(err, context.Canceled) {
		t.Fatalf("err=%v", err)
	}
	mustValid(t, a) // 没执行的两个工具也必须有结果
	res := a.Messages[2].Content
	if len(res) != 3 || res[0].IsError || !res[1].IsError || !strings.Contains(res[1].Content, "中断") || !res[2].IsError {
		t.Fatalf("%+v", res)
	}
}

func TestProviderFailureAfterToolsKeepsProgress(t *testing.T) {
	a, _ := toolAgent(t, map[string]string{"a.txt": "x"},
		llm.CallTool("read_file", `{"path":"a.txt"}`),
		llm.Step{Err: errors.New("网络断了")}, // 工具执行完之后，第二次调用模型失败
		llm.Say("好的，继续"),
	)
	if _, err := a.Send(context.Background(), "读文件"); err == nil {
		t.Fatal("应该返回错误")
	}
	// 已经完成的步骤保留：user, assistant(tool_use), user(tool_result)。
	if len(a.Messages) != 3 || a.Messages[2].Content[0].Type != llm.TypeToolResult {
		t.Fatalf("历史: %+v", a.Messages)
	}
	mustValid(t, a)
	// 用户再说一句：文本要合并进最后那条用户消息（tool_result 在前），而不是产生连续两条用户消息。
	if _, err := a.Send(context.Background(), "继续"); err != nil {
		t.Fatal(err)
	}
	mustValid(t, a)
	u := a.Messages[2]
	if len(a.Messages) != 4 || len(u.Content) != 2 || u.Content[0].Type != llm.TypeToolResult || u.Content[1].Text != "继续" {
		t.Fatalf("合并后的历史: %+v", a.Messages)
	}
}

func TestFailedMergedSendRestoresLastMessage(t *testing.T) {
	a, _ := toolAgent(t, map[string]string{"a.txt": "x"},
		llm.CallTool("read_file", `{"path":"a.txt"}`),
		llm.Step{Err: errors.New("e1")},
		llm.Step{Err: errors.New("e2")},
	)
	_, _ = a.Send(context.Background(), "读文件")
	before := len(a.Messages[2].Content)
	if _, err := a.Send(context.Background(), "再试"); err == nil {
		t.Fatal("应该失败")
	}
	if len(a.Messages) != 3 || len(a.Messages[2].Content) != before {
		t.Fatalf("失败后应该恢复到合并之前: %+v", a.Messages[2])
	}
	mustValid(t, a)
}

func TestEmptyMessageRejected(t *testing.T) {
	a, _ := newAgent()
	if _, err := a.Send(context.Background(), "  \n"); err == nil {
		t.Fatal("空消息应该被拒绝")
	}
}
```

**第 8 步：运行。**

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./agent ./llm -v -count=1 -run 'CheckPairing|Resolve|ReadFile|ToolMetadata|Registry|Truncate|ToolLoop|Parallel|ToolFailures|MaxTurns|Cancel|ProviderFailure|FailedMerged|EmptyMessage'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestReadFileNumbersLines
    files_test.go:49: 
             1	package a
             2	
             3	func A() {}
--- PASS: TestReadFileNumbersLines (0.00s)
=== RUN   TestReadFileOffsetLimit
--- PASS: TestReadFileOffsetLimit (0.00s)
=== RUN   TestReadFileGuards
--- PASS: TestReadFileGuards (0.00s)
=== RUN   TestToolMetadata
--- PASS: TestToolMetadata (0.00s)
=== RUN   TestRegistryKeepsOrderAndRejectsDuplicates
--- PASS: TestRegistryKeepsOrderAndRejectsDuplicates (0.00s)
=== RUN   TestTruncateKeepsBothEnds
--- PASS: TestTruncateKeepsBothEnds (0.00s)
=== RUN   TestToolLoopReadFile
--- PASS: TestToolLoopReadFile (0.00s)
=== RUN   TestParallelToolCallsShareOneUserMessage
--- PASS: TestParallelToolCallsShareOneUserMessage (0.00s)
=== RUN   TestToolFailuresBecomeErrorResults
--- PASS: TestToolFailuresBecomeErrorResults (0.00s)
=== RUN   TestMaxTurnsStopsRunawayLoop
--- PASS: TestMaxTurnsStopsRunawayLoop (0.00s)
=== RUN   TestCancelDuringToolsFillsInterruptedResults
--- PASS: TestCancelDuringToolsFillsInterruptedResults (0.00s)
=== RUN   TestProviderFailureAfterToolsKeepsProgress
--- PASS: TestProviderFailureAfterToolsKeepsProgress (0.00s)
=== RUN   TestFailedMergedSendRestoresLastMessage
--- PASS: TestFailedMergedSendRestoresLastMessage (0.00s)
=== RUN   TestEmptyMessageRejected
--- PASS: TestEmptyMessageRejected (0.00s)
=== RUN   TestResolve
    workspace_test.go:62: 工作区根目录 /tmp/TestResolve2845558861/001/proj；穿越、前缀欺骗、符号链接逃逸、悬空链接都被拒绝
--- PASS: TestResolve (0.01s)
=== RUN   TestResolveErrorMentionsWorkspace
--- PASS: TestResolveErrorMentionsWorkspace (0.00s)
PASS
ok  	example.com/miniagent/agent	0.041s
=== RUN   TestContextCancelStopsStream
--- PASS: TestContextCancelStopsStream (0.06s)
=== RUN   TestCheckPairing
--- PASS: TestCheckPairing (0.00s)
=== RUN   TestParallelToolUsesKeepOrder
--- PASS: TestParallelToolUsesKeepOrder (0.00s)
=== RUN   TestMaxTokensDropsTruncatedToolCall
--- PASS: TestMaxTokensDropsTruncatedToolCall (0.00s)
=== RUN   TestTruncatedStream
--- PASS: TestTruncatedStream (0.00s)
PASS
ok  	example.com/miniagent/llm	0.066s
```

运行：

```bash
go test ./... -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniagent/agent	0.038s
ok  	example.com/miniagent/llm	0.121s
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 用 `strings.HasPrefix(path, root)` 判断是否在工作区内 | `/work/proj-secrets/x` 被误放行；必须按路径组件判断 |
| 不解析符号链接就检查路径 | 工作区内的 `link -> /etc` 让 `link/passwd` 读到工作区外 |
| 对不存在的新文件求真实路径失败 | 写新文件被拒；要找最长已存在前缀求真实路径，再接回剩余部分 |
| `tool_use` 没有对应的 `tool_result`（比如被取消或 panic） | 下一次请求 API 返回 400，会话坏掉；`CheckPairing` 就是用来验收这条的 |
| 用 `stop_reason` 决定是否继续循环 | 只要助手消息里有 `tool_use` 就必须回结果；应该看块，不看 `stop_reason` |
| 工具失败就让整个 Agent 失败 | 工具错误应变成 `is_error: true` 的结果交给模型，它通常能自己改正 |
| 遍历 map 生成工具定义 | 顺序不稳定，提示词缓存前缀每次都变，缓存全部失效 |

## 思考题

1. （原理）为什么工具的参数解码失败不算程序错误？错误信息应该写给谁看？
2. （变形）工作区里有符号链接 `a -> ../outside`，读 `a/x` 与写 `a/new.txt` 分别会怎样？
3. （场景）模型一次返回 3 个 `tool_use`，其中第 2 个执行时 panic，历史应该长什么样？
4. （设计）为什么 `read_file` 的输出要带行号、限制行数、拒绝二进制？

## 艾宾浩斯复习区

**次日**：背出路径安全的 5 个坑，并各给一个能触发它的路径。

**第 4 天**：口述 Agent 循环的 5 条设计决定（看块不看 stop_reason、同一条用户消息里放全部结果、工具失败≠Agent 失败、只回滚进行中的调用、轮数上限）。

- 答案要点（先自己做，再看答案）
    1. 是模型传错了参数，不是程序 bug；错误要写给模型看（说明哪个字段不对），它看到后通常会自己改对。
    2. 读：解析符号链接后落在工作区外，被拒；写：新文件不存在，先对最长已存在前缀 `a` 求真实路径，同样落在外面，被拒。
    3. 下一条用户消息里有 3 个 `tool_result`，顺序与调用一致，第 2 个是 `is_error: true`，其余正常；`CheckPairing` 通过。
    4. 行号让模型之后用行号和内容定位修改；限制行数与单行长度保护上下文预算；二进制字节塞给模型只会浪费上下文。

> ⚠️
>
> **需核对**：路径解析在 Linux 上实测；macOS 上 `/tmp` 是符号链接，Windows 的路径语义不同，均未验证。工具 JSON Schema 的写法对照官方 tool use 文档核对。
>
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 Anthropic API 的字段、模型名、窗口大小、缓存规则以官方文档为准，来源链接未逐条在线核对。

---

上一篇：[A.4 剧本化 Provider 与最小 Agent 循环](A.4-%E5%89%A7%E6%9C%AC%E5%8C%96-Provider-%E4%B8%8E%E6%9C%80%E5%B0%8F-Agent-%E5%BE%AA%E7%8E%AF.md)　｜　下一篇：[A.6 写文件、改文件与搜索：write_file / edit_file / glob / grep](A.6-%E5%86%99%E6%96%87%E4%BB%B6%E3%80%81%E6%94%B9%E6%96%87%E4%BB%B6%E4%B8%8E%E6%90%9C%E7%B4%A2%EF%BC%9Awrite_file-edit_file-glob-grep.md)
