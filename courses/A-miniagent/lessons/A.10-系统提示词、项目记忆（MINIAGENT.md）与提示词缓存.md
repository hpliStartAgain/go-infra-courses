# A.10 系统提示词、项目记忆（MINIAGENT.md）与提示词缓存

> 必修 ｜ 建议 120 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 A · P0 必修｜预计 120 分钟｜前置：A.9｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

补三样东西：**系统提示词**（它是谁、在哪、做事的规矩）、**项目记忆 `MINIAGENT.md`**（从当前目录往上到 git 根，从外到内拼接，另有用户级文件）、**提示词缓存**（缓存按 `tools → system → messages` 的**前缀**匹配，所以第一个系统块必须逐字节稳定，断点打在每次请求的最后一个内容块上，且不能写进历史）。

## 为什么要有这一课（和你的工作的联系）

提示词缓存直接决定账单和延迟。更重要的是，“把项目约定写进仓库让工具自动读取”这个思路和你维护的运维手册/Runbook 一样——写一次，所有人（和所有 Agent）都按它做事。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `10-a10`。

**这一课做什么。** 到目前为止 `Agent.System` 一直是空的，模型只靠工具描述猜自己该怎么做。这一课补三样东西：

1. **系统提示词**：告诉模型它是谁、在哪、做事的规矩（先读后改、改完要验证、被拒绝不要重试）；
2. **项目记忆 `MINIAGENT.md`**：用户把"这个项目怎么构建、有什么约定"写在项目里，Agent 每次启动自动读进去。这是 coding agent 最实用的功能之一，实现却很简单；
3. **提示词缓存（prompt caching）**：每一轮请求都会把"工具定义 + 系统提示词 + 全部历史"重新发一遍。这些前缀每轮都一样，缓存让服务端不必重新处理，**更快也更便宜**。写 Agent 的人必须理解它，因为你的提示词拼接方式直接决定缓存能不能命中。

**缓存的规则（一定要理解）：**

- 缓存匹配的是**前缀**，按固定顺序 `tools → system → messages`，**逐字节**比较。前面任何一个字节变了，后面全部失效；
- 你用 `cache_control` 标记"缓存到这里为止"。一次请求最多 4 个断点；
- 所以铁律是 **"稳定的在前，易变的在后"**：不会变的指令放最前面并加断点；每天才变一次的日期、偶尔变的项目记忆放后面；
- 易变内容千万不要塞进前面稳定的部分。最常见的坑是在系统提示词开头写"当前时间：12:03:45"，那就等于每秒都在让缓存失效；
- 工具定义的**顺序**也是前缀的一部分——A.5 里我们特意用切片保存注册顺序，就是为了这个。

我们用两个断点：① 稳定的系统提示词末尾（它同时覆盖了前面的工具定义）；② **最后一条消息的最后一个内容块**——这样每一轮请求都会命中上一轮缓存的全部历史，只有新增的部分需要重新处理。

（缓存的最小长度、存活时间、价格倍率因模型而异，写进文档前请对照官方文档核对，本课程不硬编码这些数字。）

**第 1 步：让消息块能带缓存标记。** 系统提示词和工具定义（A.3）早就有 `CacheControl` 字段了，但消息里的内容块还没有。给 `Block` 加一个 `Cache` 开关（不属于对话数据本身，所以不参与 JSON 的读入），编码时在对象末尾补上 `cache_control`。只有 `text`、`tool_use`、`tool_result` 允许带断点——`thinking` 块带上 API 会报错，所以对它忽略这个开关。

**修改 `llm/message.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	// 不认识的块类型：原始 JSON，原样保存、原样回传。
	Raw json.RawMessage
}
```

新：

```go
	// 不认识的块类型：原始 JSON，原样保存、原样回传。
	Raw json.RawMessage

	// Cache 为 true 时，编码时加上 cache_control：缓存到这个块为止的整个前缀。
	// 它是发请求时的临时标记，不属于对话内容，不会从 JSON 读入。
	Cache bool
}
```

**修改 `llm/message.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
// MarshalJSON 只输出与 Type 相关的字段。
func (b Block) MarshalJSON() ([]byte, error) {
```

新：

```go
// MarshalJSON 只输出与 Type 相关的字段；Cache 为 true 时在末尾加上 cache_control。
func (b Block) MarshalJSON() ([]byte, error) {
	out, err := b.marshalBare()
	if err != nil || !b.Cache {
		return out, err
	}
	switch b.Type {
	case TypeText, TypeToolUse, TypeToolResult: // thinking 等块不允许带 cache_control
		return append(out[:len(out)-1:len(out)-1], []byte(`,"cache_control":{"type":"ephemeral"}}`)...), nil
	}
	return out, nil
}

func (b Block) marshalBare() ([]byte, error) {
```

**新建 `llm/cache_test.go`**

```go
package llm

import (
	"encoding/json"
	"strings"
	"testing"
)

func TestBlockCacheControl(t *testing.T) {
	for _, b := range []Block{
		{Type: TypeText, Text: "你好"},
		{Type: TypeToolUse, ID: "t1", Name: "ls", Input: json.RawMessage(`{"a":1}`)},
		{Type: TypeToolResult, ToolUseID: "t1", Content: "ok"},
	} {
		plain, _ := json.Marshal(b)
		if strings.Contains(string(plain), "cache_control") {
			t.Errorf("%s: 默认不该带 cache_control: %s", b.Type, plain)
		}
		b.Cache = true
		got, err := json.Marshal(b)
		if err != nil || !json.Valid(got) {
			t.Fatalf("%s: %v %s", b.Type, err, got)
		}
		var m map[string]any
		_ = json.Unmarshal(got, &m)
		if cc, _ := m["cache_control"].(map[string]any); cc["type"] != "ephemeral" {
			t.Errorf("%s: %s", b.Type, got)
		}
		// 其余字段不受影响。
		if want := strings.TrimSuffix(string(plain), "}") + `,"cache_control":{"type":"ephemeral"}}`; string(got) != want {
			t.Errorf("%s:\n得到 %s\n期望 %s", b.Type, got, want)
		}
	}
	// thinking 块不允许带缓存标记：忽略这个开关。
	th := Block{Type: TypeThinking, Thinking: "嗯", Signature: "sig", Cache: true}
	if got, _ := json.Marshal(th); strings.Contains(string(got), "cache_control") {
		t.Errorf("thinking 不该带 cache_control: %s", got)
	}
	// 标记不会从 JSON 读回来。
	var back Block
	_ = json.Unmarshal([]byte(`{"type":"text","text":"x","cache_control":{"type":"ephemeral"}}`), &back)
	if back.Cache || back.Text != "x" {
		t.Errorf("%+v", back)
	}
}

func TestCacheControlOnTheWire(t *testing.T) {
	f := newFake(t, okStream)
	c, _ := client(f, 0)
	req := simpleReq // system 块已带 ephemeral
	req.Messages = []Message{{Role: User, Content: []Block{{Type: TypeText, Text: "a"}, {Type: TypeText, Text: "b", Cache: true}}}}
	if _, err := c.Stream(t.Context(), req, Handler{}); err != nil {
		t.Fatal(err)
	}
	f.mu.Lock()
	body := f.last
	f.mu.Unlock()
	var w struct {
		System   []map[string]any `json:"system"`
		Messages []struct {
			Content []map[string]any `json:"content"`
		} `json:"messages"`
	}
	if err := json.Unmarshal(body, &w); err != nil {
		t.Fatal(err)
	}
	if w.System[0]["cache_control"] == nil || w.Messages[0].Content[0]["cache_control"] != nil || w.Messages[0].Content[1]["cache_control"] == nil {
		t.Fatalf("请求体: %s", body)
	}
}
```

**第 2 步：项目记忆 `MINIAGENT.md`。** 约定：

- **项目级**：从当前目录往上找到 git 仓库根目录，把路径上每一层的 `MINIAGENT.md` 都读进来，**从外到内**排列（离当前目录最近的最后出现，也就是最"新"、优先级最高）。为什么以 git 根为界？否则 Agent 会读到 `/tmp` 或者 `$HOME` 上层某个无关目录里的同名文件；
- **用户级**：`~/.miniagent/MINIAGENT.md`，放你的个人习惯（"回答用中文"），排在最前面；
- 没有 git 仓库就只读当前目录那一份；
- 每个文件有大小上限（超出截断并注明），避免有人把整本手册塞进去吃掉上下文；
- 读不了、是空的就跳过——记忆是锦上添花，不能让它的失败挡住启动。

这个功能的本质就是**把文件内容拼进系统提示词**。更完整的实现还会支持 `@path` 引入其他文件、读到子目录文件时按需加载子目录的记忆，这些留作练习。

**新建 `agent/memory.go`**

```go
package agent

import (
	"fmt"
	"os"
	"path/filepath"
	"strings"
	"unicode/utf8"
)

const (
	memoryFileName = "MINIAGENT.md"
	maxMemoryBytes = 20_000
)

// MemoryFile 是一份被读进来的项目记忆。
type MemoryFile struct {
	Path      string
	Content   string
	Truncated bool
}

// findGitRoot 从 dir 往上找包含 .git 的目录（.git 可以是目录，也可以是 worktree 里的文件）。没有则返回 ""。
func findGitRoot(dir string) string {
	for {
		if _, err := os.Stat(filepath.Join(dir, ".git")); err == nil {
			return dir
		}
		parent := filepath.Dir(dir)
		if parent == dir {
			return ""
		}
		dir = parent
	}
}

// LoadMemory 读取记忆文件。顺序：用户级，然后项目里从 git 根到 cwd 逐层。
func LoadMemory(cwd, home string) []MemoryFile {
	var paths []string
	if home != "" {
		paths = append(paths, filepath.Join(home, ".miniagent", memoryFileName))
	}
	dirs := []string{cwd}
	if root := findGitRoot(cwd); root != "" {
		dirs = dirs[:0]
		for d := cwd; ; d = filepath.Dir(d) {
			dirs = append([]string{d}, dirs...) // 头插：外层在前
			if d == root {
				break
			}
		}
	}
	for _, d := range dirs {
		paths = append(paths, filepath.Join(d, memoryFileName))
	}

	var out []MemoryFile
	for _, p := range paths {
		b, err := os.ReadFile(p)
		if err != nil || strings.TrimSpace(string(b)) == "" {
			continue
		}
		mf := MemoryFile{Path: p, Content: strings.TrimSpace(string(b))}
		if len(mf.Content) > maxMemoryBytes {
			cut := maxMemoryBytes
			for cut > 0 && !utf8.RuneStart(mf.Content[cut]) { // 别把多字节字符切成两半
				cut--
			}
			mf.Content, mf.Truncated = mf.Content[:cut], true
		}
		out = append(out, mf)
	}
	return out
}

// formatMemory 把记忆文件拼成系统提示词里的一段。
func formatMemory(files []MemoryFile) string {
	if len(files) == 0 {
		return ""
	}
	var sb strings.Builder
	sb.WriteString("下面是用户写给你的项目指令（来自 " + memoryFileName + "）。它们的优先级高于你的默认做法，必须遵守。\n")
	for _, f := range files {
		fmt.Fprintf(&sb, "\n## %s\n%s\n", f.Path, f.Content)
		if f.Truncated {
			fmt.Fprintf(&sb, "[文件太长，只显示了前 %d 字节]\n", maxMemoryBytes)
		}
	}
	return sb.String()
}
```

**第 3 步：系统提示词。** 分成两块，对应前面的缓存规则：

- **第一块 `BasePrompt`**：固定不变的指令，末尾加缓存断点。它必须是一个**常量**——任何拼接（用户名、日期、工具列表）都会让它在不同会话之间不一致；
- **第二块**：每次启动才确定的内容——环境信息（工作目录、平台、日期、是不是 git 仓库）和项目记忆。

写提示词本身的几条经验，都体现在下面的 `BasePrompt` 里：

1. **讲原则和理由，少讲具体案例**。"改完要验证"比"改完运行 go test"更通用；
2. **把工具的使用规矩放在提示词里，而不仅仅是工具描述里**——比如"读文件用 `read_file` 而不是 `cat`"这种跨工具的偏好；
3. **明确"遇到拒绝怎么办"**——否则模型会换个写法重试同一件被拒绝的事；
4. **要求诚实汇报**：没跑测试就别说测试通过。这一条在实践中价值极高；
5. 回复风格要求简洁——终端里的长篇大论是噪音。

**新建 `agent/prompt.go`**

```go
package agent

import (
	"fmt"
	"runtime"
	"strings"
	"time"

	"example.com/miniagent/llm"
)

// BasePrompt 是固定不变的系统提示词。它必须是常量：任何随会话变化的内容都会让提示词缓存失效。
const BasePrompt = `你是 miniagent，一个在用户终端里工作的编程助手。你通过工具读写用户工作区里的文件、搜索代码、执行命令，帮用户完成软件工程任务：修 bug、加功能、重构、解释代码、跑测试。

# 做事的方式
- 先理解再动手。动手之前用 glob / grep / read_file 看清相关代码，不要凭印象修改你没读过的文件。
- 改已有文件优先用 edit_file，只改需要改的部分；不要为了小改动重写整个文件。不要创建用户没有要求的文件（文档、示例、备份）。
- 保持和周围代码一致的风格、命名和依赖，不要顺手重构无关的部分，也不要引入新的依赖，除非任务需要。
- 改完要验证：运行相关的测试或编译。失败了就读错误信息、定位原因、修复，再验证，而不是猜。
- 诚实汇报：没有运行过的东西不要说“已通过”；做不到或没做完的部分要明说。拿不准时说拿不准，不要编造文件内容、函数名或命令输出。

# 使用工具
- 读文件用 read_file，找文件用 glob，搜内容用 grep；不要用 bash 里的 cat / find / grep 代替它们。
- 互相独立的工具调用在同一次回答里一起发出，不要一个一个等。
- 每次 bash 调用都是全新的 shell，cd 不会保留；需要换目录就写成 “cd 子目录 && 命令”。
- 命令不能等待交互输入。不要运行会无限期阻塞的命令（比如不带超时的服务进程）。
- 不要运行有破坏性的命令（删除大量文件、强制推送、修改系统配置），除非用户明确要求。

# 权限
- 有些操作需要用户批准。如果用户拒绝了，或者规则禁止了，不要用别的写法重试同一件事；读用户给的理由，调整做法，或者直接问用户。
- 用户的项目指令（见下文）优先于上面的默认做法。

# 回答
- 简洁。终端里的长篇大论是噪音：先说结论，再说必要的细节。不要复述你刚做过的每一步。
- 引用代码位置时写成 文件路径:行号。
- 用户用什么语言提问就用什么语言回答。`

// PromptConfig 是构造系统提示词所需的环境信息。
type PromptConfig struct {
	Cwd  string
	Home string
	// Now 返回当前时间，测试里可以替换。nil 表示 time.Now。
	Now func() time.Time
}

// BuildSystem 构造系统提示词，返回两个块：
//  1. 固定的 BasePrompt，末尾带缓存断点（它同时把前面的工具定义也缓存了）；
//  2. 环境信息和项目记忆。每天、每个项目不同，放在断点之后。
func BuildSystem(cfg PromptConfig) []llm.SystemBlock {
	now := time.Now
	if cfg.Now != nil {
		now = cfg.Now
	}
	base := llm.SystemText(BasePrompt)
	base.CacheControl = llm.Ephemeral()

	git := "否"
	if findGitRoot(cfg.Cwd) != "" {
		git = "是"
	}
	var dyn strings.Builder
	fmt.Fprintf(&dyn, "# 环境\n- 工作目录: %s\n- 是否 git 仓库: %s\n- 平台: %s/%s\n- 今天的日期: %s\n",
		cfg.Cwd, git, runtime.GOOS, runtime.GOARCH, now().Format("2006-01-02"))
	if mem := formatMemory(LoadMemory(cfg.Cwd, cfg.Home)); mem != "" {
		dyn.WriteString("\n# 项目指令\n" + mem)
	}
	return []llm.SystemBlock{base, llm.SystemText(dyn.String())}
}
```

**第 4 步：在每次请求里给最后一个内容块打断点。** 注意**不能直接改 `a.Messages`**：断点要随着对话增长而后移，如果标记留在历史里，下一轮就会有两个、三个、……断点，很快超过 4 个的上限。所以每次组装请求时，复制一份消息切片，只在副本的最后一个块上打标记。

`NoCache` 开关留给不支持缓存的后端（比如某些兼容接口会拒绝未知字段）。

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
// NoCache 为 true 时不给消息打缓存断点（用于不支持提示词缓存的后端）。
NoCache bool
```

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	return llm.Request{Model: a.Model, MaxTokens: mt, System: a.System, Messages: a.Messages, Tools: a.Tools.Defs()}
}
```

新：

```go
	return llm.Request{Model: a.Model, MaxTokens: mt, System: a.System, Messages: a.cachedMessages(), Tools: a.Tools.Defs()}
}

// cachedMessages 返回要发给模型的消息：最后一个内容块带缓存断点。不修改 a.Messages。
func (a *Agent) cachedMessages() []llm.Message {
	n := len(a.Messages)
	if a.NoCache || n == 0 || len(a.Messages[n-1].Content) == 0 {
		return a.Messages
	}
	out := append([]llm.Message(nil), a.Messages...)
	content := append([]llm.Block(nil), out[n-1].Content...)
	content[len(content)-1].Cache = true
	out[n-1].Content = content
	return out
}
```

**第 5 步：测试。** 记忆的测试覆盖顺序、git 根边界、大小上限；提示词的测试核心是一条**缓存契约**：不管工作目录、日期、记忆怎么变，第一个块必须逐字节相同。

**新建 `agent/prompt_test.go`**

```go
package agent

import (
	"context"
	"os"
	"path/filepath"
	"strings"
	"testing"
	"time"

	"example.com/miniagent/llm"
)

func put(t *testing.T, path, content string) {
	t.Helper()
	if err := os.MkdirAll(filepath.Dir(path), 0o755); err != nil {
		t.Fatal(err)
	}
	if err := os.WriteFile(path, []byte(content), 0o644); err != nil {
		t.Fatal(err)
	}
}

func contents(fs []MemoryFile) string {
	var s []string
	for _, f := range fs {
		s = append(s, f.Content)
	}
	return strings.Join(s, ",")
}

func TestLoadMemoryOrderAndGitRoot(t *testing.T) {
	base := t.TempDir()
	home := filepath.Join(base, "home")
	root := filepath.Join(base, "work", "repo")
	cwd := filepath.Join(root, "pkg", "sub")
	put(t, filepath.Join(home, ".miniagent", memoryFileName), "用户级")
	put(t, filepath.Join(base, "work", memoryFileName), "仓库外面的，不该读到")
	put(t, filepath.Join(root, memoryFileName), "仓库根")
	put(t, filepath.Join(root, "pkg", memoryFileName), "pkg 层")
	put(t, filepath.Join(cwd, memoryFileName), "当前目录")
	put(t, filepath.Join(root, "other", memoryFileName), "兄弟目录，不该读到")
	if err := os.MkdirAll(filepath.Join(root, ".git"), 0o755); err != nil {
		t.Fatal(err)
	}

	got := LoadMemory(cwd, home)
	if want := "用户级,仓库根,pkg 层,当前目录"; contents(got) != want {
		t.Fatalf("得到 %s，期望 %s", contents(got), want)
	}
	// 从仓库根目录启动：只有用户级和根这两份。
	if want := "用户级,仓库根"; contents(LoadMemory(root, home)) != want {
		t.Fatalf("得到 %s", contents(LoadMemory(root, home)))
	}
	// worktree 里 .git 是文件，同样算仓库根。
	wt := filepath.Join(base, "wt")
	put(t, filepath.Join(wt, ".git"), "gitdir: /somewhere")
	put(t, filepath.Join(wt, memoryFileName), "worktree 根")
	if got := contents(LoadMemory(filepath.Join(wt, "x"), "")); got != "worktree 根" {
		t.Fatalf("%s", got)
	}
}

func TestLoadMemoryWithoutGitOnlyReadsCwd(t *testing.T) {
	base := t.TempDir()
	cwd := filepath.Join(base, "a", "b")
	put(t, filepath.Join(base, "a", memoryFileName), "上一层")
	put(t, filepath.Join(cwd, memoryFileName), "当前")
	if got := contents(LoadMemory(cwd, "")); got != "当前" {
		t.Fatalf("没有 git 仓库时不该往上找: %s", got)
	}
}

func TestLoadMemorySkipsEmptyAndTruncatesBigFiles(t *testing.T) {
	cwd := t.TempDir()
	put(t, filepath.Join(cwd, memoryFileName), strings.Repeat("规", 10_000)) // 30000 字节
	got := LoadMemory(cwd, "")
	if len(got) != 1 || !got[0].Truncated || len(got[0].Content) > maxMemoryBytes || strings.ContainsRune(got[0].Content, '\uFFFD') {
		t.Fatalf("应该被截断且不切坏字符: len=%d truncated=%v", len(got[0].Content), got[0].Truncated)
	}
	if !strings.Contains(formatMemory(got), "文件太长") {
		t.Fatal("截断要有提示")
	}
	put(t, filepath.Join(cwd, memoryFileName), "  \n\n ")
	if got := LoadMemory(cwd, ""); len(got) != 0 {
		t.Fatalf("空文件应该跳过: %+v", got)
	}
	if formatMemory(nil) != "" {
		t.Fatal("没有记忆时不输出任何东西")
	}
}

func TestBuildSystemCacheContract(t *testing.T) {
	base := t.TempDir()
	cwdA, cwdB := filepath.Join(base, "a"), filepath.Join(base, "b")
	put(t, filepath.Join(cwdA, memoryFileName), "本项目用 make test 跑测试")
	_ = os.MkdirAll(cwdB, 0o755)
	day := func(s string) func() time.Time {
		return func() time.Time { d, _ := time.Parse("2006-01-02", s); return d }
	}

	a := BuildSystem(PromptConfig{Cwd: cwdA, Now: day("2026-10-16")})
	b := BuildSystem(PromptConfig{Cwd: cwdB, Now: day("2026-10-17")})
	if len(a) != 2 || len(b) != 2 {
		t.Fatalf("应该是两个块: %d %d", len(a), len(b))
	}
	// 契约：第一块逐字节相同，并带缓存断点；第二块不带。
	if a[0].Text != b[0].Text || a[0].Text != BasePrompt {
		t.Fatal("第一块必须是常量，不能随目录、日期、记忆变化，否则缓存永远命中不了")
	}
	if a[0].CacheControl == nil || a[1].CacheControl != nil {
		t.Fatalf("断点应该只在第一块末尾: %+v %+v", a[0].CacheControl, a[1].CacheControl)
	}
	// 易变的内容都在第二块。
	for _, want := range []string{cwdA, "2026-10-16", "是否 git 仓库: 否", "本项目用 make test 跑测试", memoryFileName} {
		if !strings.Contains(a[1].Text, want) {
			t.Errorf("第二块缺少 %q:\n%s", want, a[1].Text)
		}
	}
	if strings.Contains(b[1].Text, "项目指令") || !strings.Contains(b[1].Text, "2026-10-17") {
		t.Errorf("没有记忆文件时不该有“项目指令”一节:\n%s", b[1].Text)
	}
	for _, line := range []string{cwdA, "2026-10-16"} {
		if strings.Contains(a[0].Text, line) {
			t.Errorf("易变内容 %q 混进了稳定的第一块", line)
		}
	}
	// 在 git 仓库里。
	_ = os.MkdirAll(filepath.Join(cwdB, ".git"), 0o755)
	if g := BuildSystem(PromptConfig{Cwd: cwdB}); !strings.Contains(g[1].Text, "是否 git 仓库: 是") {
		t.Errorf("%s", g[1].Text)
	}
}

func TestRequestMarksOnlyTheLastBlockForCaching(t *testing.T) {
	f := newFiles(t, map[string]string{"a.txt": "x"})
	check := func(wantFlagged int) llm.Step {
		return llm.Step{Func: func(req llm.Request) (llm.Response, error) {
			flagged := 0
			for _, m := range req.Messages {
				for _, b := range m.Content {
					if b.Cache {
						flagged++
					}
				}
			}
			last := req.Messages[len(req.Messages)-1]
			if flagged != wantFlagged || (wantFlagged == 1 && !last.Content[len(last.Content)-1].Cache) {
				t.Errorf("本次请求有 %d 个断点（期望 %d），最后一块是否带断点: %v", flagged, wantFlagged, last.Content[len(last.Content)-1].Cache)
			}
			return llm.Response{Message: llm.AssistantText("ok"), StopReason: llm.StopEndTurn}, nil
		}}
	}
	a, _ := newAgent(check(1), check(1), check(0))
	a.Tools = NewRegistry(ReadFileTool(f))
	ctx := context.Background()
	_, _ = a.Send(ctx, "第一句")
	_, _ = a.Send(ctx, "第二句") // 第二轮：断点后移到新的最后一块，旧的不能留着
	a.NoCache = true
	_, _ = a.Send(ctx, "第三句")
	// 标记只存在于发出去的副本里，历史没有被污染。
	for i, m := range a.Messages {
		for _, b := range m.Content {
			if b.Cache {
				t.Fatalf("历史消息 %d 被打上了缓存标记", i)
			}
		}
	}
	mustValid(t, a)
}

func TestToolResultsGetCacheBreakpointInsideToolLoop(t *testing.T) {
	f := newFiles(t, map[string]string{"a.txt": "x"})
	sawResultFlagged := false
	a, _ := newAgent(
		llm.CallTool("read_file", `{"path":"a.txt"}`),
		llm.Step{Func: func(req llm.Request) (llm.Response, error) {
			last := req.Messages[len(req.Messages)-1]
			sawResultFlagged = last.Content[0].Type == llm.TypeToolResult && last.Content[0].Cache
			return llm.Response{Message: llm.AssistantText("ok"), StopReason: llm.StopEndTurn}, nil
		}},
	)
	a.Tools = NewRegistry(ReadFileTool(f))
	_, _ = a.Send(context.Background(), "读它")
	if !sawResultFlagged {
		t.Fatal("工具循环中间的请求，断点应该在最后一个 tool_result 上")
	}
}
```

**第 6 步：运行。**

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./llm ./agent -v -count=1 -run 'CacheControl|BlockCache|LoadMemory|BuildSystem|RequestMarks|ToolResultsGet'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestBlockCacheControl
--- PASS: TestBlockCacheControl (0.00s)
=== RUN   TestCacheControlOnTheWire
--- PASS: TestCacheControlOnTheWire (0.00s)
PASS
ok  	example.com/miniagent/llm	0.011s
=== RUN   TestLoadMemoryOrderAndGitRoot
--- PASS: TestLoadMemoryOrderAndGitRoot (0.01s)
=== RUN   TestLoadMemoryWithoutGitOnlyReadsCwd
--- PASS: TestLoadMemoryWithoutGitOnlyReadsCwd (0.00s)
=== RUN   TestLoadMemorySkipsEmptyAndTruncatesBigFiles
--- PASS: TestLoadMemorySkipsEmptyAndTruncatesBigFiles (0.00s)
=== RUN   TestBuildSystemCacheContract
--- PASS: TestBuildSystemCacheContract (0.00s)
=== RUN   TestRequestMarksOnlyTheLastBlockForCaching
--- PASS: TestRequestMarksOnlyTheLastBlockForCaching (0.00s)
=== RUN   TestToolResultsGetCacheBreakpointInsideToolLoop
--- PASS: TestToolResultsGetCacheBreakpointInsideToolLoop (0.00s)
PASS
ok  	example.com/miniagent/agent	0.028s
```

运行：

```bash
go test ./... -race -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniagent/agent	4.862s
ok  	example.com/miniagent/llm	1.169s
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 在第一个系统块里拼用户名、日期、工具列表 | 不同会话之间前缀不一致，缓存永远命中不了；固定指令放第一块并加断点，易变内容放第二块 |
| 把缓存标记直接写进 `a.Messages` | 断点要随对话增长后移，标记留在历史里会越积越多，超过 4 个断点的上限；每次请求复制一份再标记 |
| 记忆文件不设大小上限 | 有人把整本手册塞进去，吃掉大量上下文 |
| 读记忆失败就让启动失败 | 记忆是锦上添花，读不了或为空应该跳过 |
| 不限定在 git 根之内向上找 | 会读到 `/tmp` 或 `$HOME` 上层无关目录里的同名文件 |
| 提示词里堆具体案例 | 不通用；讲原则和理由，比如“改完要验证”，而不是“改完运行 go test” |

## 思考题

1. （原理）为什么缓存是“前缀匹配”，这对你拼提示词意味着什么？
2. （变形）两个 `MINIAGENT.md` 内容冲突（用户级写“用英文”，项目级写“用中文”），谁生效？
3. （场景）`/cost` 显示缓存命中率一直是 0。你查哪里？
4. （设计）`NoCache` 开关为什么存在？

## 艾宾浩斯复习区

**次日**：说出缓存按什么顺序、什么规则匹配，以及“第一块必须是常量”的原因。

**第 4 天**：写出 `MINIAGENT.md` 的查找与拼接顺序（用户级、git 根到当前目录）。

- 答案要点（先自己做，再看答案）
    1. 只有从开头起完全相同的部分才能命中；任何靠前的变化都会让其后的缓存全部失效。所以稳定的放前面、易变的放后面。
    2. 拼接顺序是用户级在最前、离当前目录最近的在最后；越靠后越“新”、优先级越高，所以项目里离得最近的那份生效。
    3. 先查第一个系统块是否每轮都在变（时间戳、随机 ID、map 遍历顺序），再查工具定义顺序是否稳定、是否达到该模型的最小缓存长度（需核对）。
    4. 有些兼容接口会拒绝未知字段 `cache_control`；开关让 Agent 对这类后端降级为不缓存。

> ⚠️
>
> **需核对**：缓存的最小可缓存长度、断点数量上限（本课按 4 个）、各模型的行为以官方文档为准，**需核对**；本课未对真实 API 验证缓存命中。
>
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 Anthropic API 的字段、模型名、窗口大小、缓存规则以官方文档为准，来源链接未逐条在线核对。

---

上一篇：[A.9 交互循环：REPL、Ctrl-C 中断与斜杠命令](A.9-%E4%BA%A4%E4%BA%92%E5%BE%AA%E7%8E%AF%EF%BC%9AREPL%E3%80%81Ctrl-C-%E4%B8%AD%E6%96%AD%E4%B8%8E%E6%96%9C%E6%9D%A0%E5%91%BD%E4%BB%A4.md)　｜　下一篇：[A.11 会话持久化：追加式 JSONL 日志、恢复与崩溃修复](A.11-%E4%BC%9A%E8%AF%9D%E6%8C%81%E4%B9%85%E5%8C%96%EF%BC%9A%E8%BF%BD%E5%8A%A0%E5%BC%8F-JSONL-%E6%97%A5%E5%BF%97%E3%80%81%E6%81%A2%E5%A4%8D%E4%B8%8E%E5%B4%A9%E6%BA%83%E4%BF%AE%E5%A4%8D.md)
