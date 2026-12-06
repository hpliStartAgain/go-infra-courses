# A.12 Token 计量：知道上下文还剩多少

> 必修 ｜ 建议 90 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 A · P0 必修｜预计 90 分钟｜前置：A.11｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

压缩要先回答两个问题：现在用了多少上下文？什么时候该压缩？这一课做第一个。三种办法：用上一次响应的 `usage`（精确、免费但只反映上一次）、本地估算（随时可用、不精确）、`count_tokens` 接口（精确、免费但有速率限制，不能每轮调）。Agent 记下“上次用量”和“那一刻历史多长”，只估算之后新增的部分；还有 `/context` 展示谁占的地方最多，`/cost` 加缓存命中率。

## 为什么要有这一课（和你的工作的联系）

容量计量是你的老本行：Prometheus 的 `usage + 增量估算`、告警阈值要留余量，同样的思路。`/context` 找“谁占了最多”就是 `topk` 的思路。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `12-a12`。

**这一课做什么。** 下一课开始做上下文压缩。压缩要回答两个问题：**现在用了多少上下文？**和**什么时候该压缩？**——这一课先把第一个问题回答好，并且回答得足够准确。

为什么这是个正经问题：模型的上下文窗口是固定的。Agent 一次次读文件、跑命令，工具输出不断累积，不管它，迟早有一次请求超出窗口，API 直接报错，用户的长任务就断在半路上。coding agent 最大的工程难点之一，就是让长任务不会因为上下文用完而失败。

**三种得到 token 数的办法，各有优缺点：**

| 办法 | 准确度 | 代价 |
| --- | --- | --- |
| ① **用上一次响应里的 `usage`** | 精确（服务端算的） | 免费，但只反映"上一次请求发出时"的大小 |
| ② 调 `count_tokens` 接口 | 精确 | 多一次网络请求，有延迟，有速率限制 |
| ③ 本地估算（字符数 / 4 之类） | 粗略，可能偏差 20% 以上 | 免费，瞬时 |

我们的做法是**组合**：平时用 ①，再加上"上一次响应之后新增的消息"的 ③ 估算。因为每次请求发出之前，只有上一次响应以后追加的那几条消息（新的用户输入、刚拿到的工具结果）是服务端还没数过的，估算的误差只作用在这一小部分上，整体仍然很准。③ 单独用只在还没有任何响应（刚恢复会话、刚压缩完）的时候兜底；② 留给用户主动查看（`/context exact`）。

**读懂 `usage`（重要）：** 开启了提示词缓存之后，一次请求的输入被分成三部分，`input_tokens` **只是没有命中缓存、也没有写入缓存的那一小段**：

```
输入总量 = input_tokens + cache_creation_input_tokens + cache_read_input_tokens
```

只看 `input_tokens` 会觉得"才用了 3 个 token"——这是新手最常见的错误。`llm.Usage.ContextTokens()`（A.2 就写好了）正是这三者之和。

**当前上下文大小** = 上一次响应的 `输入总量 + output_tokens`（这次的回答也会成为下一次请求的一部分）+ 此后新增消息的估算。

**第 1 步：估算函数。** 对 ASCII 文本，业界常用的经验值是约 4 个字符一个 token；中文等非 ASCII 字符，一个字符常常就是 1 个或更多 token。我们的估算偏保守：非 ASCII 每字符按 1 个 token。估算偏大比偏小安全——偏小会让压缩来得太晚。

另一个细节：每条消息、每个内容块在 JSON 里都有结构开销，所以每块加几个 token 的固定值。这些常数都是**经验近似**，目标不是准，而是量级对、方向保守。

**新建 `agent/estimate.go`**

```go
package agent

import (
	"example.com/miniagent/llm"
)

// EstimateTokens 粗略估算一段文本的 token 数。
// ASCII 约 4 个字符一个 token；非 ASCII（中文等）保守地按每字符 1 个。这只是经验近似。
func EstimateTokens(s string) int {
	ascii, other := 0, 0
	for _, r := range s {
		if r < 128 {
			ascii++
		} else {
			other++
		}
	}
	return (ascii+3)/4 + other
}

// blockTokens 估算一个内容块。
func blockTokens(b llm.Block) int {
	switch b.Type {
	case llm.TypeText:
		return EstimateTokens(b.Text)
	case llm.TypeToolUse:
		return EstimateTokens(b.Name) + EstimateTokens(string(b.Input)) + 8
	case llm.TypeToolResult:
		return EstimateTokens(b.Content) + 8
	case llm.TypeThinking:
		return EstimateTokens(b.Thinking)
	}
	return EstimateTokens(string(b.Raw))
}

// EstimateMessage 估算一条消息（含每条消息固定的结构开销）。
func EstimateMessage(m llm.Message) int {
	n := 4
	for _, b := range m.Content {
		n += blockTokens(b)
	}
	return n
}

// EstimateMessages 估算一组消息。
func EstimateMessages(ms []llm.Message) int {
	n := 0
	for _, m := range ms {
		n += EstimateMessage(m)
	}
	return n
}

// EstimateSystem 估算系统提示词。
func EstimateSystem(sys []llm.SystemBlock) int {
	n := 0
	for _, b := range sys {
		n += EstimateTokens(b.Text)
	}
	return n
}

// EstimateTools 估算工具定义。
func EstimateTools(defs []llm.ToolDef) int {
	n := 0
	for _, d := range defs {
		n += EstimateTokens(d.Name) + EstimateTokens(d.Description) + EstimateTokens(string(d.InputSchema)) + 8
	}
	return n
}
```

**新建 `agent/estimate_test.go`**

```go
package agent

import "testing"

func TestEstimateTokens(t *testing.T) {
	for _, c := range []struct {
		s    string
		want int
	}{
		{"", 0},
		{"abcd", 1},
		{"abcde", 2}, // 向上取整
		{"abcdefgh", 2},
		{"你好", 2},          // 非 ASCII 每字符 1 个
		{"hi 你好世界", 4 + 1}, // 3 个 ASCII → 1，4 个汉字 → 4
	} {
		if got := EstimateTokens(c.s); got != c.want {
			t.Errorf("EstimateTokens(%q) = %d，期望 %d", c.s, got, c.want)
		}
	}
}
```

**第 2 步：Agent 的计量逻辑。** 需要记下两样东西：上一次响应的用量，以及那一刻 `Messages` 有多长（也就是"服务端数过的那一段历史"到哪里结束）。

- 每次拿到响应、把助手消息追加进历史之后记录：`lastUsage = resp.Usage`、`lastCount = len(Messages)`；
- `ContextTokens()`：有记录就是 `lastUsage.ContextTokens() + lastUsage.OutputTokens + 估算(Messages[lastCount:])`，没有就整个请求估算；
- 凡是**改动了 `Messages[:lastCount]` 的地方**（清空、恢复会话、以后的压缩）都必须调 `ResetMeter()`，让记录作废——否则会拿旧数字去配新历史。追加和合并用户输入发生在 `lastCount` 之后，不受影响；
- **能装多少**：窗口大小减去给输出预留的 `MaxTokens`，再减去一段缓冲（压缩本身也要调用模型，而且估算有误差）。窗口大小**因模型而异**，所以是可配置的字段，默认值只是个起点，**用之前请对照你用的模型的官方文档核对**。缓冲 13000 是我们自己的设计选择，不是 API 的规定。

**新建 `agent/meter.go`**

```go
package agent

import (
	"sort"

	"example.com/miniagent/llm"
)

const (
	// DefaultContextWindow 是上下文窗口的默认值（token）。不同模型不一样——使用前请核对所用模型的官方文档，
	// 并通过 Agent.ContextWindow 设置。
	DefaultContextWindow = 200_000
	// AutoCompactBuffer 是留给估算误差和压缩调用本身的缓冲（token）。这是本项目的设计选择，不是 API 规定。
	AutoCompactBuffer = 13_000
)

// ContextWindowSize 返回生效的上下文窗口大小。
func (a *Agent) ContextWindowSize() int {
	if a.ContextWindow > 0 {
		return a.ContextWindow
	}
	return DefaultContextWindow
}

func (a *Agent) maxTokens() int {
	if a.MaxTokens > 0 {
		return a.MaxTokens
	}
	return DefaultMaxTokens
}

// ContextLimit 是历史最多能长到多少 token：窗口大小，扣掉给输出预留的部分和缓冲。超过它就该压缩了。
func (a *Agent) ContextLimit() int {
	return a.ContextWindowSize() - a.maxTokens() - AutoCompactBuffer
}

// EstimateRequest 完全靠本地估算，估计下一次请求的输入大小。
func (a *Agent) EstimateRequest() int {
	return EstimateSystem(a.System) + EstimateTools(a.Tools.Defs()) + EstimateMessages(a.Messages)
}

// ContextTokens 返回当前对话占用的上下文大小：
// 上一次响应的（输入总量 + 输出）是服务端数过的精确值，再加上此后新增消息的估算。
func (a *Agent) ContextTokens() int {
	if a.lastCount <= 0 || a.lastCount > len(a.Messages) {
		return a.EstimateRequest()
	}
	return a.lastUsage.ContextTokens() + a.lastUsage.OutputTokens + EstimateMessages(a.Messages[a.lastCount:])
}

// ResetMeter 让“上一次响应的用量”作废。改动了已有历史（清空、恢复会话、压缩）之后必须调用。
func (a *Agent) ResetMeter() { a.lastCount = 0 }

// ResultSize 是某个工具结果占的大小。
type ResultSize struct {
	Tool   string
	Tokens int
}

// ContextReport 是上下文占用的明细，给 /context 命令用。分项是估算值。
type ContextReport struct {
	Window, Limit, Used     int
	System, Tools, Messages int
	UserText, AssistantText int
	ToolCalls, ToolResults  int
	Biggest                 []ResultSize // 最大的几个工具结果
}

// Report 生成上下文占用明细。
func (a *Agent) Report() ContextReport {
	r := ContextReport{
		Window: a.ContextWindowSize(), Limit: a.ContextLimit(), Used: a.ContextTokens(),
		System: EstimateSystem(a.System), Tools: EstimateTools(a.Tools.Defs()), Messages: EstimateMessages(a.Messages),
	}
	names := map[string]string{} // tool_use id → 工具名
	var results []ResultSize
	for _, m := range a.Messages {
		for _, b := range m.Content {
			switch n := blockTokens(b); b.Type {
			case llm.TypeText:
				if m.Role == llm.User {
					r.UserText += n
				} else {
					r.AssistantText += n
				}
			case llm.TypeToolUse:
				names[b.ID] = b.Name
				r.ToolCalls += n
			case llm.TypeToolResult:
				r.ToolResults += n
				results = append(results, ResultSize{names[b.ToolUseID], n})
			}
		}
	}
	sort.SliceStable(results, func(i, j int) bool { return results[i].Tokens > results[j].Tokens })
	r.Biggest = results[:min(3, len(results))]
	return r
}
```

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
// Journal 记录历史的每次变化（会话持久化），可以为 nil。
Journal Journal
```

新：

```go
// Journal 记录历史的每次变化（会话持久化），可以为 nil。
Journal Journal
// ContextWindow 是模型的上下文窗口大小（token），0 表示 DefaultContextWindow。
ContextWindow int

lastUsage llm.Usage // 上一次响应的用量
lastCount int       // 上一次响应之后 Messages 的长度；0 表示没有可用的记录
```

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
a.Messages = append(a.Messages, resp.Message)
a.changed(len(a.Messages) - 1)
```

新：

```go
a.Messages = append(a.Messages, resp.Message)
a.changed(len(a.Messages) - 1)
a.lastUsage, a.lastCount = resp.Usage, len(a.Messages)
```

**修改 `agent/repl_sessions.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	r.Session = sess
	r.Agent.Messages = msgs
	r.Agent.Journal = sess
}
```

新：

```go
	r.Session = sess
	r.Agent.Messages = msgs
	r.Agent.Journal = sess
	r.Agent.ResetMeter()
}
```

**修改 `agent/repl_sessions.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
func (r *REPL) newConversation() error {
	r.Agent.Messages = nil
```

新：

```go
func (r *REPL) newConversation() error {
	r.Agent.Messages = nil
	r.Agent.ResetMeter()
```

**第 3 步：`count_tokens` 客户端。** Anthropic 提供了 `POST /v1/messages/count_tokens`，传入和普通请求一样的 `model`、`system`、`messages`、`tools`（**没有** `max_tokens` 和 `stream`），返回 `{"input_tokens": N}`。它是免费的，但有自己的速率限制，所以不能每轮都调。

我们把它做成一个可选接口 `llm.TokenCounter`，只有 `*Anthropic` 实现；脚本化的测试 Provider 没有，Agent 用类型断言判断是否可用。这个接口很小，调用方用类型断言按需发现能力，是 Go 里扩展接口而不破坏已有实现的惯用做法。这个调用我们不重试：它是诊断用的，失败了让用户看到错误就好。

**新建 `llm/count.go`**

```go
package llm

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"net/http"
	"strings"
)

// TokenCounter 是能精确计算一个请求有多少输入 token 的 Provider。
type TokenCounter interface {
	CountTokens(ctx context.Context, req Request) (int, error)
}

// CountTokens 调用 /v1/messages/count_tokens。它不重试：这是诊断用的调用。
func (c *Anthropic) CountTokens(ctx context.Context, req Request) (int, error) {
	body, err := json.Marshal(struct {
		Model    string        `json:"model"`
		System   []SystemBlock `json:"system,omitempty"`
		Messages []Message     `json:"messages"`
		Tools    []ToolDef     `json:"tools,omitempty"`
	}{req.Model, req.System, req.Messages, req.Tools})
	if err != nil {
		return 0, err
	}
	base := strings.TrimRight(c.BaseURL, "/")
	if base == "" {
		base = DefaultBaseURL
	}
	hreq, err := http.NewRequestWithContext(ctx, http.MethodPost, base+"/v1/messages/count_tokens", bytes.NewReader(body))
	if err != nil {
		return 0, err
	}
	hreq.Header.Set("x-api-key", c.APIKey)
	hreq.Header.Set("anthropic-version", APIVersion)
	hreq.Header.Set("content-type", "application/json")
	client := c.HTTP
	if client == nil {
		client = http.DefaultClient
	}
	hres, err := client.Do(hreq)
	if err != nil {
		return 0, err
	}
	defer hres.Body.Close()
	if hres.StatusCode != http.StatusOK {
		return 0, parseHTTPError(hres)
	}
	var out struct {
		InputTokens int `json:"input_tokens"`
	}
	if err := json.NewDecoder(hres.Body).Decode(&out); err != nil {
		return 0, fmt.Errorf("anthropic: 无法解析 count_tokens 的响应: %v", err)
	}
	return out.InputTokens, nil
}

var _ TokenCounter = (*Anthropic)(nil)
```

**新建 `llm/count_test.go`**

```go
package llm

import (
	"encoding/json"
	"errors"
	"io"
	"net/http"
	"net/http/httptest"
	"testing"
)

func TestCountTokens(t *testing.T) {
	var path, key, ver string
	var body map[string]any
	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		path, key, ver = r.URL.Path, r.Header.Get("x-api-key"), r.Header.Get("anthropic-version")
		b, _ := io.ReadAll(r.Body)
		_ = json.Unmarshal(b, &body)
		_, _ = w.Write([]byte(`{"input_tokens": 1234}`))
	}))
	defer srv.Close()
	c := &Anthropic{BaseURL: srv.URL, APIKey: "sk-test"}
	n, err := c.CountTokens(t.Context(), simpleReq)
	if err != nil || n != 1234 {
		t.Fatalf("%d %v", n, err)
	}
	if path != "/v1/messages/count_tokens" || key != "sk-test" || ver != APIVersion {
		t.Fatalf("%s %s %s", path, key, ver)
	}
	for _, k := range []string{"model", "system", "messages", "tools"} {
		if body[k] == nil {
			t.Errorf("请求体缺少 %s", k)
		}
	}
	for _, k := range []string{"max_tokens", "stream"} {
		if _, has := body[k]; has {
			t.Errorf("count_tokens 的请求体不该有 %s", k)
		}
	}
}

func TestCountTokensErrors(t *testing.T) {
	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.WriteHeader(400)
		_, _ = w.Write([]byte(`{"type":"error","error":{"type":"invalid_request_error","message":"model: 不存在"}}`))
	}))
	defer srv.Close()
	_, err := (&Anthropic{BaseURL: srv.URL, APIKey: "k"}).CountTokens(t.Context(), simpleReq)
	var ae *APIError
	if !errors.As(err, &ae) || ae.Status != 400 || ae.Type != "invalid_request_error" {
		t.Fatalf("%v", err)
	}
}
```

**第 4 步：`/context` 命令。** 显示三件事：用了多少、离压缩阈值多远、**谁占的地方最多**。第三条对用户最有价值——大部分情况下罪魁祸首是某一两个超大的工具输出（比如读了一个巨大的日志文件），知道是谁，用户就能决定是 `/compact` 还是换个做法。

`/context exact` 调 `count_tokens` 拿精确值，并和本地的数字对比，让用户知道估算有多准。

**新建 `agent/meter_cmd.go`**

```go
package agent

import (
	"context"
	"fmt"
	"strings"

	"example.com/miniagent/llm"
)

// commas 把 1234567 写成 1,234,567。
func commas(n int) string {
	s := fmt.Sprint(n)
	if n < 0 {
		return "-" + commas(-n)
	}
	for i := len(s) - 3; i > 0; i -= 3 {
		s = s[:i] + "," + s[i:]
	}
	return s
}

func contextCommands() []Command {
	return []Command{
		{"context", "查看上下文占用: /context [exact]", func(ctx context.Context, r *REPL, args string) error {
			rep := r.Agent.Report()
			pct := 0
			if rep.Window > 0 {
				pct = rep.Used * 100 / rep.Window
			}
			var sb strings.Builder
			fmt.Fprintf(&sb, "上下文: %s / %s token (%d%%)    自动压缩阈值: %s\n", commas(rep.Used), commas(rep.Window), pct, commas(rep.Limit))
			fmt.Fprintf(&sb, "  系统提示词  ~%s\n  工具定义    ~%s\n  消息        ~%s（用户 %s，助手 %s，工具调用 %s，工具结果 %s）\n",
				commas(rep.System), commas(rep.Tools), commas(rep.Messages),
				commas(rep.UserText), commas(rep.AssistantText), commas(rep.ToolCalls), commas(rep.ToolResults))
			if len(rep.Biggest) > 0 {
				sb.WriteString("  最大的工具结果:")
				for _, b := range rep.Biggest {
					fmt.Fprintf(&sb, "  %s ~%s", b.Tool, commas(b.Tokens))
				}
				sb.WriteString("\n")
			}
			if args == "exact" {
				counter, ok := r.Agent.Provider.(llm.TokenCounter)
				if !ok {
					sb.WriteString("  当前后端不支持精确计数\n")
				} else if n, err := counter.CountTokens(ctx, r.Agent.request()); err != nil {
					fmt.Fprintf(&sb, "  精确计数失败: %v\n", err)
				} else {
					est := r.Agent.EstimateRequest()
					fmt.Fprintf(&sb, "  精确值（count_tokens）: %s；纯本地估算: %s（偏差 %+d%%）\n", commas(n), commas(est), (est-n)*100/max(n, 1))
				}
			}
			r.Printf("%s", sb.String())
			return nil
		}},
	}
}
```

**修改 `agent/repl.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
for _, c := range append(builtinCommands(), sessionCommands()...) {
```

新：

```go
for _, c := range append(append(builtinCommands(), sessionCommands()...), contextCommands()...) {
```

**第 5 步：把 `/cost` 也改得更有用。** 加一行**缓存命中率**——`cache_read / 输入总量`。它直接告诉你 A.10 的缓存设计有没有生效：如果一轮轮对话下来命中率一直是 0，说明前缀里有什么东西每轮都在变。

**修改 `agent/repl.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
r.Printf("输入 %d  输出 %d  缓存写入 %d  缓存读取 %d  (token)\n", u.InputTokens, u.OutputTokens, u.CacheCreationInputTokens, u.CacheReadInputTokens)
return nil
```

新：

```go
total := u.ContextTokens()
hit := 0
if total > 0 {
	hit = u.CacheReadInputTokens * 100 / total
}
r.Printf("输入 %d  输出 %d  缓存写入 %d  缓存读取 %d  (token)    缓存命中率 %d%%\n", u.InputTokens, u.OutputTokens, u.CacheCreationInputTokens, u.CacheReadInputTokens, hit)
return nil
```

**第 6 步：测试。** 重点：

1. 开了缓存时，只看 `input_tokens` 会严重低估——用一个"输入 1000、缓存读 5000、缓存写 500"的用量验证加起来是 6500；
2. 工具循环中途（请求发出时），新增的工具结果被估算进来，而且**只估算新增的那一段**，不会把整个历史重估一遍；
3. 作废（`ResetMeter`）之后退回全量估算。

**新建 `agent/meter_test.go`**

```go
package agent

import (
	"context"
	"strings"
	"testing"

	"example.com/miniagent/llm"
)

func TestContextTokensUsesServerUsage(t *testing.T) {
	a, _ := newAgent(llm.Step{Text: "ok", Usage: &llm.Usage{InputTokens: 1000, CacheReadInputTokens: 5000, CacheCreationInputTokens: 500, OutputTokens: 200}})
	if _, err := a.Send(context.Background(), "hi"); err != nil {
		t.Fatal(err)
	}
	// 输入总量 6500（不是 1000！）+ 输出 200。
	if got := a.ContextTokens(); got != 6700 {
		t.Fatalf("ContextTokens = %d，期望 6700", got)
	}
}

func TestContextTokensMidToolLoopEstimatesOnlyTheNewPart(t *testing.T) {
	f := newFiles(t, map[string]string{"a.txt": strings.Repeat("some file content\n", 50)})
	var a *Agent
	var got, wantNew int
	probe := llm.Step{Func: func(req llm.Request) (llm.Response, error) {
		got = a.ContextTokens()
		wantNew = EstimateMessage(a.Messages[2]) // 刚追加的工具结果
		return llm.Response{Message: llm.AssistantText("ok"), StopReason: llm.StopEndTurn}, nil
	}}
	first := llm.CallTool("read_file", `{"path":"a.txt"}`)
	first.Usage = &llm.Usage{InputTokens: 100, CacheReadInputTokens: 900, OutputTokens: 50}
	a, _ = newAgent(first, probe)
	a.Tools = NewRegistry(ReadFileTool(f))
	if _, err := a.Send(context.Background(), "读它"); err != nil {
		t.Fatal(err)
	}
	if wantNew < 100 {
		t.Fatalf("测试前提不对: 工具结果估算只有 %d", wantNew)
	}
	if want := 1000 + 50 + wantNew; got != want {
		t.Fatalf("请求发出时的上下文 = %d，期望 服务端数过的 1050 + 新增工具结果的估算 %d = %d", got, wantNew, want)
	}
}

func TestContextTokensFallsBackToEstimate(t *testing.T) {
	a, _ := newAgent(llm.Step{Text: "ok", Usage: &llm.Usage{InputTokens: 1_000_000, OutputTokens: 1}})
	a.System = []llm.SystemBlock{llm.SystemText(strings.Repeat("规则。", 100))}
	a.Messages = []llm.Message{llm.UserText("之前聊过的内容")}
	est := a.EstimateRequest()
	if est < 200 || a.ContextTokens() != est {
		t.Fatalf("还没有任何响应时应该用估算: %d vs %d", a.ContextTokens(), est)
	}
	_, _ = a.Send(context.Background(), "继续")
	if a.ContextTokens() < 1_000_000 {
		t.Fatal("有了响应之后应该用服务端的数字")
	}
	a.ResetMeter() // 改动了历史（比如压缩）：旧数字作废，退回估算
	if got := a.ContextTokens(); got != a.EstimateRequest() || got > 1000 {
		t.Fatalf("ResetMeter 之后: %d", got)
	}
}

func TestContextLimit(t *testing.T) {
	a := &Agent{}
	if a.ContextLimit() != DefaultContextWindow-DefaultMaxTokens-AutoCompactBuffer {
		t.Fatal(a.ContextLimit())
	}
	a.ContextWindow, a.MaxTokens = 1_000_000, 32_000
	if a.ContextWindowSize() != 1_000_000 || a.ContextLimit() != 1_000_000-32_000-AutoCompactBuffer {
		t.Fatal(a.ContextLimit())
	}
}

func TestReportFindsTheBiggestToolResults(t *testing.T) {
	use := func(id, name string) llm.Block {
		return llm.Block{Type: llm.TypeToolUse, ID: id, Name: name, Input: []byte(`{}`)}
	}
	a := &Agent{Messages: []llm.Message{
		llm.UserText("帮我看看"),
		{Role: llm.Assistant, Content: []llm.Block{use("1", "read_file"), use("2", "bash"), use("3", "grep")}},
		{Role: llm.User, Content: []llm.Block{
			llm.ToolResult("1", strings.Repeat("x", 40_000), false),
			llm.ToolResult("2", "ok", false),
			llm.ToolResult("3", strings.Repeat("y", 4_000), false),
		}},
		llm.AssistantText("看完了"),
	}}
	rep := a.Report()
	if len(rep.Biggest) != 3 || rep.Biggest[0].Tool != "read_file" || rep.Biggest[1].Tool != "grep" || rep.Biggest[2].Tool != "bash" {
		t.Fatalf("%+v", rep.Biggest)
	}
	if rep.ToolResults < rep.Biggest[0].Tokens || rep.ToolResults < 11_000 || rep.UserText == 0 || rep.AssistantText == 0 || rep.ToolCalls == 0 {
		t.Fatalf("%+v", rep)
	}
	if rep.Messages < rep.ToolResults {
		t.Fatalf("%+v", rep)
	}
}

// countingProvider 在 Script 之外多实现了 CountTokens。
type countingProvider struct {
	llm.Provider
	n   int
	err error
}

func (c countingProvider) CountTokens(context.Context, llm.Request) (int, error) { return c.n, c.err }

func TestREPLContextCommand(t *testing.T) {
	a, _ := newAgent()
	a.Messages = []llm.Message{llm.UserText("hello"), llm.AssistantText("hi")}
	var out syncBuf
	r := NewREPL(a, strings.NewReader(""), &out)
	_ = r.handle(context.Background(), "/context")
	got := out.String()
	for _, want := range []string{"上下文: ", "/ 200,000 token", "自动压缩阈值: 178,808", "系统提示词", "消息"} {
		if !strings.Contains(got, want) {
			t.Errorf("缺少 %q:\n%s", want, got)
		}
	}
	if strings.Contains(got, "精确值") {
		t.Fatal("不带 exact 不该调用精确计数")
	}

	// exact：Script 不支持；换成支持的就会显示精确值和偏差。
	out = syncBuf{}
	_ = r.handle(context.Background(), "/context exact")
	if !strings.Contains(out.String(), "不支持精确计数") {
		t.Fatalf("%s", out.String())
	}
	a.Provider = countingProvider{Provider: a.Provider, n: 100}
	out = syncBuf{}
	_ = r.handle(context.Background(), "/context exact")
	if !strings.Contains(out.String(), "精确值（count_tokens）: 100；纯本地估算:") {
		t.Fatalf("%s", out.String())
	}
	a.Provider = countingProvider{Provider: a.Provider, err: context.DeadlineExceeded}
	out = syncBuf{}
	_ = r.handle(context.Background(), "/context exact")
	if !strings.Contains(out.String(), "精确计数失败") {
		t.Fatalf("%s", out.String())
	}
}

func TestCommas(t *testing.T) {
	for in, want := range map[int]string{0: "0", 999: "999", 1000: "1,000", 1234567: "1,234,567", -4500: "-4,500"} {
		if got := commas(in); got != want {
			t.Errorf("commas(%d) = %q", in, got)
		}
	}
}

func TestCostShowsCacheHitRate(t *testing.T) {
	a, _ := newAgent()
	a.Usage = llm.Usage{InputTokens: 100, CacheReadInputTokens: 900, OutputTokens: 5}
	var out syncBuf
	_ = NewREPL(a, strings.NewReader(""), &out).handle(context.Background(), "/cost")
	if !strings.Contains(out.String(), "缓存命中率 90%") {
		t.Fatal(out.String())
	}
}
```

**第 7 步：运行。**

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./llm ./agent -v -count=1 -race -run 'Estimate|CountTokens|ContextTokens|ContextLimit|Report|REPLContext|Commas|CostShows'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestCountTokens
--- PASS: TestCountTokens (0.00s)
=== RUN   TestCountTokensErrors
--- PASS: TestCountTokensErrors (0.00s)
PASS
ok  	example.com/miniagent/llm	1.042s
=== RUN   TestEstimateTokens
--- PASS: TestEstimateTokens (0.00s)
=== RUN   TestContextTokensUsesServerUsage
--- PASS: TestContextTokensUsesServerUsage (0.00s)
=== RUN   TestContextTokensMidToolLoopEstimatesOnlyTheNewPart
--- PASS: TestContextTokensMidToolLoopEstimatesOnlyTheNewPart (0.00s)
=== RUN   TestContextTokensFallsBackToEstimate
--- PASS: TestContextTokensFallsBackToEstimate (0.00s)
=== RUN   TestContextLimit
--- PASS: TestContextLimit (0.00s)
=== RUN   TestReportFindsTheBiggestToolResults
--- PASS: TestReportFindsTheBiggestToolResults (0.00s)
=== RUN   TestREPLContextCommand
--- PASS: TestREPLContextCommand (0.00s)
=== RUN   TestCommas
--- PASS: TestCommas (0.00s)
=== RUN   TestCostShowsCacheHitRate
--- PASS: TestCostShowsCacheHitRate (0.00s)
PASS
ok  	example.com/miniagent/agent	1.058s
```

运行：

```bash
go test ./... -race -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniagent/agent	4.978s
ok  	example.com/miniagent/llm	1.192s
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 开了缓存，却只用 `input_tokens` 当上下文大小 | 严重低估；要把缓存读、缓存写也加上（课上的例子 1000+5000+500=6500） |
| 每轮都调用 `count_tokens` | 有自己的速率限制，会被限流；应只在用户要求精确值时调 |
| 每次都把整个历史重新估算一遍 | 又慢又和服务端数字对不上；应在服务端精确值之上，只估算新增部分 |
| 改了历史前缀却没作废计量基线 | 基线对应的历史已变，数字错误；凡是改动 `Messages[:lastCount]` 的地方都要重置 |
| 以为本地估算和服务端数字一致 | 估算只是近似；`/context exact` 调 `count_tokens` 并和本地数字对比，让用户知道偏差多大 |

## 思考题

1. （原理）为什么“上一次响应的用量”不是当前上下文大小？
2. （变形）`count_tokens` 不可用（脚本化 Provider、或后端不支持）怎么办？
3. （场景）`/context` 显示总量接近阈值，其中 70% 是一个 800KB 日志的读取结果。该怎么做？
4. （设计）为什么缓存命中率要进 `/cost`？

## 艾宾浩斯复习区

**次日**：列出三种拿 token 数的办法及各自的代价。

**第 4 天**：写出当前上下文大小的计算公式，并说明哪些操作会让基线失效。

- 答案要点（先自己做，再看答案）
    1. 它只描述发出那次请求时的输入，没包含模型的回答和之后追加的工具结果；所以当前大小 = 上次输入 + 上次输出 + 估算(新增部分)。
    2. 它是可选接口，Agent 用类型断言判断是否实现；不可用就退回本地估算，`/context exact` 提示不可用。
    3. 这是微压缩（A.13）最典型的对象；用户也可以 `/compact`，或让模型换成 `grep` 缩小范围而不是整份读入。
    4. 它直接反映 A.10 的缓存设计有没有生效；一直为 0 就说明前缀里有东西每轮都在变。

> ⚠️
>
> **需核对**：本地估算是经验近似，对中文、代码、JSON 的偏差不同；`count_tokens` 的请求/响应字段、速率限制和各模型的窗口大小请对照官方文档**需核对**。本课没有对真实 API 联网验证。
>
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 Anthropic API 的字段、模型名、窗口大小、缓存规则以官方文档为准，来源链接未逐条在线核对。

---

上一篇：[A.11 会话持久化：追加式 JSONL 日志、恢复与崩溃修复](A.11-%E4%BC%9A%E8%AF%9D%E6%8C%81%E4%B9%85%E5%8C%96%EF%BC%9A%E8%BF%BD%E5%8A%A0%E5%BC%8F-JSONL-%E6%97%A5%E5%BF%97%E3%80%81%E6%81%A2%E5%A4%8D%E4%B8%8E%E5%B4%A9%E6%BA%83%E4%BF%AE%E5%A4%8D.md)　｜　下一篇：[A.13 微压缩：清理旧的工具输出](A.13-%E5%BE%AE%E5%8E%8B%E7%BC%A9%EF%BC%9A%E6%B8%85%E7%90%86%E6%97%A7%E7%9A%84%E5%B7%A5%E5%85%B7%E8%BE%93%E5%87%BA.md)
