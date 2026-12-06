# A.1 消息模型：内容块与 JSON 联合类型

> 必修 ｜ 建议 60 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 A · P0 必修｜预计 60 分钟｜前置：无（需要会 Go 基础语法、`go test`、`net/http` 的基本用法）｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

大模型 API 里一条消息不是一段字符串，而是一个**内容块数组**（文本、工具调用、工具结果、思考过程……）。你要在 Go 里用一个扁平结构体加自定义 `MarshalJSON`/`UnmarshalJSON` 表示这种“带标签的联合类型”，并保证三件事：`tool_use` 的 `input` 永远是对象、带签名的 `thinking` 块原样回传、不认识的块类型原样保存。

## 为什么要有这一课（和你的工作的联系）

你以后无论是自己写 Agent、读别人的 Agent 源码，还是排查“API 为什么返回 400”，第一步都是看清消息结构。这一课的三个坑（`input` 发 `null`、`thinking` 签名被改、丢掉未知块）是线上真实会撞到的错误，而且都不是编译期能发现的。

## 跟敲

> ⌨️
>
> **怎么用这门课**：在任意空目录（比如 `~/miniagent`）里按顺序操作。「新建」＝创建这个文件并粘贴/敲入全部内容；「整体替换」＝用新内容覆盖整个文件；「修改」＝找到「旧」那段（必须与文件里**一字不差**，并且只出现一次），换成「新」那段。每课最后的「运行」命令必须得到所示结果才进入下一课。需要 Go 1.24 或更高；整个项目只用标准库，不需要联网下载依赖。卡住时可以对照配套参考仓库里对应课的快照目录 `01-a1`。

**第 1 步：建项目。** 整个 miniagent 只用 Go 标准库，没有任何第三方依赖，所以 `go.mod` 里只有一行模块名和 Go 版本。

**新建 `go.mod`**

```go
module example.com/miniagent

go 1.24
```

**第 2 步：消息模型。** 大模型 API 里一条消息不是一段字符串，而是一个**内容块数组**：文本、工具调用（`tool_use`）、工具结果（`tool_result`）、思考过程（`thinking`）……每个块有一个 `type` 字段，不同 `type` 带不同的字段。这是典型的"带标签的联合类型"，Go 没有联合类型。

我们的做法：用**一个扁平的结构体**装下所有可能的字段，再写自定义的 `MarshalJSON` / `UnmarshalJSON`，按 `Type` 决定编码哪些字段。这样调用方用起来最简单（`b.Type == "tool_use"` 然后用 `b.Name`），代价是结构体里有一些字段对当前类型没意义。

三个**容易踩的坑**，代码里都处理了：

1. `tool_use` 的 `input` 必须是 JSON **对象**，哪怕没有参数也要发 `{}`，发 `null` 会被 API 拒绝；
2. 带签名的 `thinking` 块在多轮工具调用里必须**原样**发回去，少一个字符签名校验就失败；
3. API 会不断新增块类型。遇到不认识的类型，宁可**原样保存、原样回传**，也不要丢掉或报错——`Raw` 字段就是干这个的。

**新建 `llm/message.go`**

```go
// Package llm 定义与大模型对话所需的数据结构和接口。
package llm

import (
	"bytes"
	"encoding/json"
	"fmt"
	"strings"
)

// Role 是消息的角色。API 里只有两种：用户和助手。
type Role string

const (
	User      Role = "user"
	Assistant Role = "assistant"
)

// 内容块的 type 取值。
const (
	TypeText             = "text"
	TypeToolUse          = "tool_use"
	TypeToolResult       = "tool_result"
	TypeThinking         = "thinking"
	TypeRedactedThinking = "redacted_thinking"
)

// Block 是消息里的一个内容块。
//
// API 里的内容块是"带 type 字段的联合类型"。这里用一个扁平结构体承载全部字段，
// 编码时只输出与 Type 相关的那几个。每个字段上面注明了它属于哪种块。
type Block struct {
	// 块的类型，决定下面哪些字段有意义。
	Type string

	// text：文本内容。
	Text string

	// tool_use：这次调用的唯一 ID，后面的 tool_result 靠它对应。
	ID string
	// tool_use：要调用的工具名。
	Name string
	// tool_use：工具参数，一定是 JSON 对象。
	Input json.RawMessage

	// tool_result：对应哪次 tool_use。
	ToolUseID string
	// tool_result：工具的输出（文本）。
	Content string
	// tool_result：工具是否执行失败。失败信息也要告诉模型，它才能自己纠正。
	IsError bool

	// thinking：模型的思考过程。
	Thinking string
	// thinking：思考内容的签名，多轮对话里必须原样回传。
	Signature string
	// redacted_thinking：被加密的思考内容。
	Data string

	// 不认识的块类型：原始 JSON，原样保存、原样回传。
	Raw json.RawMessage
}

// MarshalJSON 只输出与 Type 相关的字段。
func (b Block) MarshalJSON() ([]byte, error) {
	switch b.Type {
	case TypeText:
		return json.Marshal(struct {
			Type string `json:"type"`
			Text string `json:"text"`
		}{b.Type, b.Text})
	case TypeToolUse:
		in := b.Input
		if len(bytes.TrimSpace(in)) == 0 || string(bytes.TrimSpace(in)) == "null" {
			in = json.RawMessage(`{}`) // input 必须是对象，哪怕没有参数
		}
		return json.Marshal(struct {
			Type  string          `json:"type"`
			ID    string          `json:"id"`
			Name  string          `json:"name"`
			Input json.RawMessage `json:"input"`
		}{b.Type, b.ID, b.Name, in})
	case TypeToolResult:
		return json.Marshal(struct {
			Type      string `json:"type"`
			ToolUseID string `json:"tool_use_id"`
			Content   string `json:"content"`
			IsError   bool   `json:"is_error,omitempty"`
		}{b.Type, b.ToolUseID, b.Content, b.IsError})
	case TypeThinking:
		return json.Marshal(struct {
			Type      string `json:"type"`
			Thinking  string `json:"thinking"`
			Signature string `json:"signature"`
		}{b.Type, b.Thinking, b.Signature})
	case TypeRedactedThinking:
		return json.Marshal(struct {
			Type string `json:"type"`
			Data string `json:"data"`
		}{b.Type, b.Data})
	}
	if len(b.Raw) > 0 {
		return b.Raw, nil
	}
	return nil, fmt.Errorf("llm: 不能编码的内容块类型 %q", b.Type)
}

// UnmarshalJSON 按 type 解析；不认识的类型把原始 JSON 存进 Raw。
func (b *Block) UnmarshalJSON(data []byte) error {
	var head struct {
		Type string `json:"type"`
	}
	if err := json.Unmarshal(data, &head); err != nil {
		return err
	}
	*b = Block{Type: head.Type}
	switch head.Type {
	case TypeText:
		var v struct {
			Text string `json:"text"`
		}
		if err := json.Unmarshal(data, &v); err != nil {
			return err
		}
		b.Text = v.Text
	case TypeToolUse:
		var v struct {
			ID    string          `json:"id"`
			Name  string          `json:"name"`
			Input json.RawMessage `json:"input"`
		}
		if err := json.Unmarshal(data, &v); err != nil {
			return err
		}
		b.ID, b.Name, b.Input = v.ID, v.Name, v.Input
	case TypeToolResult:
		var v struct {
			ToolUseID string          `json:"tool_use_id"`
			Content   json.RawMessage `json:"content"`
			IsError   bool            `json:"is_error"`
		}
		if err := json.Unmarshal(data, &v); err != nil {
			return err
		}
		b.ToolUseID, b.IsError = v.ToolUseID, v.IsError
		b.Content = flattenContent(v.Content)
	case TypeThinking:
		var v struct {
			Thinking  string `json:"thinking"`
			Signature string `json:"signature"`
		}
		if err := json.Unmarshal(data, &v); err != nil {
			return err
		}
		b.Thinking, b.Signature = v.Thinking, v.Signature
	case TypeRedactedThinking:
		var v struct {
			Data string `json:"data"`
		}
		if err := json.Unmarshal(data, &v); err != nil {
			return err
		}
		b.Data = v.Data
	default:
		b.Raw = append(json.RawMessage(nil), data...)
	}
	return nil
}

// flattenContent 处理 tool_result 的 content：API 允许它是字符串，也允许是 [{"type":"text","text":...}] 数组。
func flattenContent(raw json.RawMessage) string {
	raw = bytes.TrimSpace(raw)
	if len(raw) == 0 || string(raw) == "null" {
		return ""
	}
	if raw[0] == '"' {
		var s string
		_ = json.Unmarshal(raw, &s)
		return s
	}
	var parts []struct {
		Type string `json:"type"`
		Text string `json:"text"`
	}
	if json.Unmarshal(raw, &parts) == nil {
		var sb strings.Builder
		for _, p := range parts {
			if p.Type == TypeText {
				sb.WriteString(p.Text)
			}
		}
		return sb.String()
	}
	return string(raw)
}

// Message 是对话里的一条消息。
type Message struct {
	Role    Role    `json:"role"`
	Content []Block `json:"content"`
}

// UnmarshalJSON 额外接受 "content": "一段字符串" 这种简写。
func (m *Message) UnmarshalJSON(data []byte) error {
	var v struct {
		Role    Role            `json:"role"`
		Content json.RawMessage `json:"content"`
	}
	if err := json.Unmarshal(data, &v); err != nil {
		return err
	}
	m.Role, m.Content = v.Role, nil
	c := bytes.TrimSpace(v.Content)
	if len(c) > 0 && c[0] == '"' {
		var s string
		if err := json.Unmarshal(c, &s); err != nil {
			return err
		}
		m.Content = []Block{{Type: TypeText, Text: s}}
		return nil
	}
	if len(c) == 0 || string(c) == "null" {
		return nil
	}
	return json.Unmarshal(c, &m.Content)
}

// UserText 构造一条只有一段文本的用户消息。
func UserText(s string) Message {
	return Message{Role: User, Content: []Block{{Type: TypeText, Text: s}}}
}

// AssistantText 构造一条只有一段文本的助手消息。
func AssistantText(s string) Message {
	return Message{Role: Assistant, Content: []Block{{Type: TypeText, Text: s}}}
}

// ToolResult 构造一个 tool_result 块。
func ToolResult(toolUseID, content string, isError bool) Block {
	return Block{Type: TypeToolResult, ToolUseID: toolUseID, Content: content, IsError: isError}
}

// Text 把消息里所有文本块按顺序拼起来。
func (m Message) Text() string {
	var sb strings.Builder
	for _, b := range m.Content {
		if b.Type == TypeText {
			sb.WriteString(b.Text)
		}
	}
	return sb.String()
}

// ToolUses 返回消息里所有的 tool_use 块，保持原来的顺序。
func (m Message) ToolUses() []Block {
	var out []Block
	for _, b := range m.Content {
		if b.Type == TypeToolUse {
			out = append(out, b)
		}
	}
	return out
}
```

**第 3 步：测试。** 先用表格测"每种块编码出来长什么样"，再测一个**往返**：用一份接近真实 API 响应的 JSON（里面故意放了一个我们不认识的块）解码再编码，结果必须和原来语义相同。

**新建 `llm/message_test.go`**

```go
package llm

import (
	"encoding/json"
	"reflect"
	"testing"
)

// sameJSON 判断两段 JSON 语义是否相同（忽略键的顺序和空白）。
func sameJSON(t *testing.T, a, b []byte) bool {
	t.Helper()
	var x, y any
	if err := json.Unmarshal(a, &x); err != nil {
		t.Fatalf("不是合法 JSON: %s: %v", a, err)
	}
	if err := json.Unmarshal(b, &y); err != nil {
		t.Fatalf("不是合法 JSON: %s: %v", b, err)
	}
	return reflect.DeepEqual(x, y)
}

func TestBlockEncoding(t *testing.T) {
	for _, tc := range []struct {
		name string
		b    Block
		want string
	}{
		{"text", Block{Type: TypeText, Text: "你好"}, `{"type":"text","text":"你好"}`},
		{"tool_use", Block{Type: TypeToolUse, ID: "toolu_1", Name: "read_file", Input: json.RawMessage(`{"path":"a.go"}`)},
			`{"type":"tool_use","id":"toolu_1","name":"read_file","input":{"path":"a.go"}}`},
		{"tool_result", ToolResult("toolu_1", "ok", false), `{"type":"tool_result","tool_use_id":"toolu_1","content":"ok"}`},
		{"tool_result 出错", ToolResult("toolu_1", "boom", true), `{"type":"tool_result","tool_use_id":"toolu_1","content":"boom","is_error":true}`},
		{"thinking", Block{Type: TypeThinking, Thinking: "嗯", Signature: "sig=="}, `{"type":"thinking","thinking":"嗯","signature":"sig=="}`},
		{"redacted", Block{Type: TypeRedactedThinking, Data: "xyz"}, `{"type":"redacted_thinking","data":"xyz"}`},
	} {
		got, err := json.Marshal(tc.b)
		if err != nil {
			t.Fatalf("%s: %v", tc.name, err)
		}
		if !sameJSON(t, got, []byte(tc.want)) {
			t.Errorf("%s:\n got %s\nwant %s", tc.name, got, tc.want)
		}
	}
}

func TestToolUseInputIsAlwaysAnObject(t *testing.T) {
	for _, in := range []json.RawMessage{nil, json.RawMessage(``), json.RawMessage(`null`)} {
		got, err := json.Marshal(Block{Type: TypeToolUse, ID: "t", Name: "ls", Input: in})
		if err != nil {
			t.Fatal(err)
		}
		if !sameJSON(t, got, []byte(`{"type":"tool_use","id":"t","name":"ls","input":{}}`)) {
			t.Errorf("input=%q 编码成了 %s，应该是 {}", in, got)
		}
	}
}

// 一份接近真实 API 返回的助手消息：思考（带签名）+ 文本 + 工具调用 + 一个我们不认识的块。
const sample = `{
  "role": "assistant",
  "content": [
    {"type":"thinking","thinking":"先读文件","signature":"EqQBCg=="},
    {"type":"text","text":"我来看看。"},
    {"type":"tool_use","id":"toolu_01","name":"read_file","input":{"path":"main.go"}},
    {"type":"future_block","foo":{"bar":[1,2,3]},"id":"x"}
  ]
}`

func TestRoundTripKeepsUnknownBlocks(t *testing.T) {
	var m Message
	if err := json.Unmarshal([]byte(sample), &m); err != nil {
		t.Fatal(err)
	}
	if len(m.Content) != 4 || m.Content[3].Type != "future_block" || len(m.Content[3].Raw) == 0 {
		t.Fatalf("没有保留未知块: %+v", m.Content)
	}
	if m.Content[0].Signature != "EqQBCg==" || m.Text() != "我来看看。" {
		t.Fatalf("字段解析错误: %+v", m.Content)
	}
	out, err := json.Marshal(m)
	if err != nil {
		t.Fatal(err)
	}
	if !sameJSON(t, out, []byte(sample)) {
		t.Fatalf("往返之后不一致:\n got %s\nwant %s", out, sample)
	}
	t.Logf("往返之后语义一致，未知块 %s 原样保留", m.Content[3].Raw)
}

func TestToolResultContentMayBeArray(t *testing.T) {
	var b Block
	js := `{"type":"tool_result","tool_use_id":"t1","content":[{"type":"text","text":"第一行\n"},{"type":"text","text":"第二行"}]}`
	if err := json.Unmarshal([]byte(js), &b); err != nil {
		t.Fatal(err)
	}
	if b.Content != "第一行\n第二行" || b.ToolUseID != "t1" {
		t.Fatalf("%+v", b)
	}
}

func TestMessageContentMayBeString(t *testing.T) {
	var m Message
	if err := json.Unmarshal([]byte(`{"role":"user","content":"你好"}`), &m); err != nil {
		t.Fatal(err)
	}
	if m.Role != User || len(m.Content) != 1 || m.Text() != "你好" {
		t.Fatalf("%+v", m)
	}
}

func TestMessageHelpers(t *testing.T) {
	m := Message{Role: Assistant, Content: []Block{
		{Type: TypeText, Text: "a"},
		{Type: TypeToolUse, ID: "1", Name: "x"},
		{Type: TypeText, Text: "b"},
		{Type: TypeToolUse, ID: "2", Name: "y"},
	}}
	if m.Text() != "ab" {
		t.Errorf("Text()=%q", m.Text())
	}
	uses := m.ToolUses()
	if len(uses) != 2 || uses[0].ID != "1" || uses[1].ID != "2" {
		t.Errorf("ToolUses()=%+v", uses)
	}
	if _, err := json.Marshal(Block{Type: "mystery"}); err == nil {
		t.Error("没有 Raw 的未知类型应该编码失败，而不是悄悄输出垃圾")
	}
}
```

**第 4 步：运行。**

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./llm -v -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestBlockEncoding
--- PASS: TestBlockEncoding (0.00s)
=== RUN   TestToolUseInputIsAlwaysAnObject
--- PASS: TestToolUseInputIsAlwaysAnObject (0.00s)
=== RUN   TestRoundTripKeepsUnknownBlocks
    message_test.go:87: 往返之后语义一致，未知块 {"type":"future_block","foo":{"bar":[1,2,3]},"id":"x"} 原样保留
--- PASS: TestRoundTripKeepsUnknownBlocks (0.00s)
=== RUN   TestToolResultContentMayBeArray
--- PASS: TestToolResultContentMayBeArray (0.00s)
=== RUN   TestMessageContentMayBeString
--- PASS: TestMessageContentMayBeString (0.00s)
=== RUN   TestMessageHelpers
--- PASS: TestMessageHelpers (0.00s)
PASS
ok  	example.com/miniagent/llm	0.006s
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./llm` 通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| `tool_use` 没有参数时让 `input` 变成 `null` | API 直接拒绝（400）；必须编码成 `{}` |
| 改动、重排或丢弃 `thinking` 块 | 签名校验失败，多轮工具调用整段对话报错 |
| 遇到不认识的块类型就报错或丢弃 | API 新增块类型后你的 Agent 立刻坏掉，或悄悄丢数据；应该用 `Raw` 原样保存、原样回传 |
| `tool_result` 的 `content` 只当字符串解码 | API 允许它是字符串，也允许是块数组；只处理一种会在别的响应上解码失败 |
| 只测编码，不测“解码再编码”的往返 | 字段漏一个也看不出来；往返测试才能抓到静默丢字段 |

## 思考题

1. （原理）为什么用“一个扁平结构体 + 自定义编解码”，而不是每种块一个类型加接口？
2. （变形）如果 API 新增了一种块 `citations_delta`，你的代码要改哪里？不改会怎样？
3. （场景）线上报 `messages.3.content.1.tool_use.input: Input should be a valid dictionary`，你怀疑是哪一层？怎么复现？
4. （设计）`Message.Content` 既可能是字符串也可能是块数组，解码时为什么要两种都接受？

## 艾宾浩斯复习区

**次日**：不看代码，说出内容块的 5 种 `type`，以及哪三种情况必须“原样”处理。

**第 4 天**：手写一个 `tool_use` 块和一个 `tool_result` 块的 JSON，并指出它们靠哪个字段配对。

- 答案要点（先自己做，再看答案）
    1. 调用方最简单：`b.Type == "tool_use"` 之后直接用 `b.Name`，不用类型断言；代价是结构体里有些字段对当前类型没意义。块种类固定且少时这个取舍划算；块种类很多且各自行为不同时，接口更合适。
    2. 不需要改：未知类型走 `Raw`，原样保存、原样回传，Agent 照常运行，只是不理解它。只有你想“使用”它时才加新的 `Type` 常量和字段。
    3. 怀疑 `input` 被编码成了 `null` 或空串。写一个测试：`Block{Type: "tool_use", ID: "1", Name: "x"}` 不带 Input，`json.Marshal` 后断言含 `"input":{}`。
    4. 历史里可能有别的工具写的、或手写的 JSON（`"content": "你好"`），API 对输入也接受字符串简写；解码宽松、编码严格（总是输出块数组）能让两边都稳。

> ⚠️
>
> **需核对**：本课只依赖 Go 标准库；字段名按 Anthropic Messages API 文档整理，文档会更新，写进生产前请对照最新官方文档。Go 版本在 1.24.7 实测，课程基线 Go 1.27.1 未验证。
>
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 Anthropic API 的字段、模型名、窗口大小、缓存规则以官方文档为准，来源链接未逐条在线核对。

---

上一篇：[S.4c 写一个 SandboxPool controller：水平触发、幂等与测试](../../X-platform-sandbox/lessons/S.4c-%E5%86%99%E4%B8%80%E4%B8%AA-SandboxPool-controller%EF%BC%9A%E6%B0%B4%E5%B9%B3%E8%A7%A6%E5%8F%91%E3%80%81%E5%B9%82%E7%AD%89%E4%B8%8E%E6%B5%8B%E8%AF%95.md)　｜　下一篇：[A.2 流式响应：SSE 解析与内容块累积](A.2-%E6%B5%81%E5%BC%8F%E5%93%8D%E5%BA%94%EF%BC%9ASSE-%E8%A7%A3%E6%9E%90%E4%B8%8E%E5%86%85%E5%AE%B9%E5%9D%97%E7%B4%AF%E7%A7%AF.md)
