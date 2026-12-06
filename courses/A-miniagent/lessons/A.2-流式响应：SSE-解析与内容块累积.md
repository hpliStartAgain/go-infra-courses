# A.2 流式响应：SSE 解析与内容块累积

> 必修 ｜ 建议 90 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 A · P0 必修｜预计 90 分钟｜前置：A.1｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

流式响应在 HTTP 层面就是**服务器发送事件（SSE）**。你分两层实现它：下层把字节流切成事件（SSE 解析，与 Anthropic 无关），上层按 Anthropic 的事件语义把 `content_block_delta` 一小段一小段**累积**成完整的助手消息，并正确处理被 `max_tokens` 截断的工具调用、流中途出错、流提前断开。

## 为什么要有这一课（和你的工作的联系）

Prometheus/Loki 的 HTTP 流、k8s 的 watch 本质上也是“长连接上的增量事件”。会写一个“能被一字节一字节喂”的解析器，你以后遇到任何分块协议都不会怕。另外这一课的错误分类（`Retryable`）是后面重试策略的地基。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `02-a2`。

**第 1 步：为什么要流式。** 一次回答可能要生成几千个 token，要等十几秒。非流式调用时用户盯着空白屏幕等；流式调用则是模型每生成一小段，服务器就推一小段给你，终端可以边收边显示。流式在 HTTP 层面就是**服务器发送事件（SSE）**：一个长连接的响应体，里面是一个个形如下面的事件：

```
event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"你"}}

```

这一课分两层做：**下层**把字节流切成一个个事件（SSE 解析，跟 Anthropic 无关）；**上层**按 Anthropic 的事件语义把一个个小事件**累积**成完整的助手消息。两层都是纯函数式的，不碰网络，所以可以用手写的字符串做测试——下一课再接 HTTP。

**第 2 步：SSE 解析。** 规则不多：以空行结束一个事件；`event:` 给事件起名；`data:` 是内容，同一个事件里可以有多行 `data:`，用换行拼起来；以 `:` 开头的行是注释（服务器常用来保活）；冒号后面的一个空格要去掉；行尾可能是 `\r\n`。还有一条容易漏的：**流在一个事件写完整之前就断了，这个不完整的事件必须丢弃**，不能当成真的。

**新建 `llm/sse.go`**

```go
package llm

import (
	"bufio"
	"bytes"
	"io"
	"strings"
)

// SSEEvent 是 SSE 流里的一个事件。
type SSEEvent struct {
	// event: 行给的名字，可能为空。
	Name string
	// data: 行的内容；多行 data 用 "\n" 连接。
	Data []byte
}

// ReadSSE 从 r 读取 SSE 流，每解析出一个完整事件就调用一次 fn。
// fn 返回错误则立刻停止并返回该错误。r 读到 EOF 时，没有以空行结束的事件会被丢弃（规范如此）。
func ReadSSE(r io.Reader, fn func(SSEEvent) error) error {
	br := bufio.NewReader(r)
	var name string
	var data [][]byte
	flush := func() error {
		if len(data) == 0 {
			name = ""
			return nil
		}
		ev := SSEEvent{Name: name, Data: bytes.Join(data, []byte("\n"))}
		name, data = "", nil
		return fn(ev)
	}
	for {
		line, err := br.ReadString('\n')
		if err != nil {
			// EOF（或读错误）：手里这半个事件不完整，丢弃。
			if err == io.EOF {
				return nil
			}
			return err
		}
		line = strings.TrimRight(line, "\r\n")
		switch {
		case line == "":
			if err := flush(); err != nil {
				return err
			}
		case line[0] == ':':
			// 注释，忽略
		default:
			field, value, _ := strings.Cut(line, ":")
			value = strings.TrimPrefix(value, " ")
			switch field {
			case "event":
				name = value
			case "data":
				data = append(data, []byte(value))
			}
			// id、retry 等其他字段对我们没用，忽略。
		}
	}
}
```

**第 3 步：错误类型。** API 出错有两种出现方式：HTTP 状态码不是 200（下一课处理），或者**流到一半**发来一个 `error` 事件（比如服务器过载）。两者共用同一个 `APIError`。`Retryable` 回答"重试有没有意义"：限流、过载、服务端错误值得重试；鉴权失败、请求格式错误重试一万次也一样。

**新建 `llm/errors.go`**

```go
package llm

import (
	"fmt"
	"time"
)

// APIError 是 Anthropic API 返回的错误。
type APIError struct {
	// HTTP 状态码；流中途收到的 error 事件没有状态码，为 0。
	Status int
	// 错误类型，例如 authentication_error、rate_limit_error、overloaded_error、api_error。
	Type string
	// 人类可读的信息。
	Message string
	// 服务器通过 retry-after 头建议的等待时间，没有则为 0。
	RetryAfter time.Duration
}

func (e *APIError) Error() string {
	if e.Status != 0 {
		return fmt.Sprintf("anthropic: %d %s: %s", e.Status, e.Type, e.Message)
	}
	return fmt.Sprintf("anthropic: %s: %s", e.Type, e.Message)
}

// Retryable 报告重试这次请求是否可能成功。
func (e *APIError) Retryable() bool {
	switch e.Type {
	case "rate_limit_error", "overloaded_error", "api_error":
		return true
	}
	switch {
	case e.Status == 408 || e.Status == 409 || e.Status == 429:
		return true
	case e.Status >= 500:
		return true
	}
	return false
}
```

**第 4 步：响应类型。** `Response` 是一次调用的完整结果：助手消息 + 为什么停下（`StopReason`）+ token 用量。`StopReason` 决定了 Agent 循环下一步做什么：`tool_use` 表示"我要调用工具，请执行后把结果还给我"；`end_turn` 表示说完了；`max_tokens` 表示被截断了；`pause_turn`、`refusal`、`model_context_window_exceeded` 是较新的取值，先如实记录下来，后面的课会处理其中的一部分。

**新建 `llm/response.go`**

```go
package llm

// 停止原因（stop_reason）的取值。
const (
	StopEndTurn       = "end_turn"
	StopMaxTokens     = "max_tokens"
	StopStopSequence  = "stop_sequence"
	StopToolUse       = "tool_use"
	StopPauseTurn     = "pause_turn"
	StopRefusal       = "refusal"
	StopContextWindow = "model_context_window_exceeded"
)

// Usage 是 token 用量。输入侧分三部分：没命中缓存的、写入缓存的、从缓存读的，三者之和才是这次请求的上下文大小。
type Usage struct {
	InputTokens              int `json:"input_tokens"`
	OutputTokens             int `json:"output_tokens"`
	CacheCreationInputTokens int `json:"cache_creation_input_tokens"`
	CacheReadInputTokens     int `json:"cache_read_input_tokens"`
}

// ContextTokens 返回这次请求占用的上下文大小（输入侧三部分之和）。
func (u Usage) ContextTokens() int {
	return u.InputTokens + u.CacheCreationInputTokens + u.CacheReadInputTokens
}

// Response 是一次模型调用的完整结果。
type Response struct {
	// 服务器给的消息 ID。
	ID string
	// 实际响应的模型名。
	Model string
	// 助手消息。
	Message Message
	// 为什么停下，见上面的 Stop* 常量。
	StopReason string
	// token 用量。
	Usage Usage
}
```

**第 5 步：累积器。** 这是本课的核心。Anthropic 的流事件有这几种：

| 事件 | 含义 |
| --- | --- |
| `message_start` | 消息开始，带 ID、模型、输入侧用量 |
| `content_block_start` | 第 `index` 个内容块开始，带块的"骨架"（比如 `tool_use` 的 `id` 和 `name`） |
| `content_block_delta` | 第 `index` 个块的增量：`text_delta`、`input_json_delta`、`thinking_delta`、`signature_delta` |
| `content_block_stop` | 第 `index` 个块结束 |
| `message_delta` | 消息级别的变化：`stop_reason`，以及**累计**的用量 |
| `message_stop` | 结束 |
| `ping` | 保活，忽略 |
| `error` | 出错 |

最容易错的地方是工具参数：模型是**一小段一小段**吐 JSON 的（`{"loc`、`ation": "Par`、`is"}`），每一段单独看都不是合法 JSON，必须全部拼起来、等 `content_block_stop` 之后才能解析。另外要保证**不认识的事件和块不报错**：API 会演进，旧客户端不能因此崩溃。

**新建 `llm/stream.go`**

```go
package llm

import (
	"encoding/json"
	"errors"
	"fmt"
	"sort"
	"strings"
)

// Accumulator 把流事件累积成一个完整的 Response。零值可以直接使用。
type Accumulator struct {
	// 文本增量到达时调用。
	OnText func(string)
	// 思考增量到达时调用。
	OnThinking func(string)
	// 一个 tool_use 块开始时调用（此时已经知道工具名，参数还在路上）。
	OnToolStart func(id, name string)

	resp   Response
	blocks map[int]*partial
	done   bool
	err    error
}

// partial 是一个还没结束的内容块。
type partial struct {
	block   Block
	text    strings.Builder
	think   strings.Builder
	sig     strings.Builder
	jsonBuf strings.Builder
	bad     bool // tool_use 的参数拼起来不是合法 JSON（通常是被 max_tokens 截断了）
}

// Feed 处理一个 SSE 事件。
func (a *Accumulator) Feed(ev SSEEvent) error {
	if a.err != nil {
		return a.err
	}
	if a.blocks == nil {
		a.blocks = map[int]*partial{}
	}
	var head struct {
		Type string `json:"type"`
	}
	if err := json.Unmarshal(ev.Data, &head); err != nil {
		a.err = fmt.Errorf("llm: 事件 %q 的数据不是 JSON: %w", ev.Name, err)
		return a.err
	}
	var err error
	switch head.Type {
	case "message_start":
		err = a.onMessageStart(ev.Data)
	case "content_block_start":
		err = a.onBlockStart(ev.Data)
	case "content_block_delta":
		err = a.onBlockDelta(ev.Data)
	case "content_block_stop":
		err = a.onBlockStop(ev.Data)
	case "message_delta":
		err = a.onMessageDelta(ev.Data)
	case "message_stop":
		a.done = true
	case "error":
		var e struct {
			Error struct {
				Type    string `json:"type"`
				Message string `json:"message"`
			} `json:"error"`
		}
		_ = json.Unmarshal(ev.Data, &e)
		err = &APIError{Type: e.Error.Type, Message: e.Error.Message}
	default:
		// ping 和将来新增的事件类型：忽略。
	}
	if err != nil {
		a.err = err
	}
	return err
}

func (a *Accumulator) onMessageStart(data []byte) error {
	var v struct {
		Message struct {
			ID    string `json:"id"`
			Model string `json:"model"`
			Usage Usage  `json:"usage"`
		} `json:"message"`
	}
	if err := json.Unmarshal(data, &v); err != nil {
		return err
	}
	a.resp.ID, a.resp.Model, a.resp.Usage = v.Message.ID, v.Message.Model, v.Message.Usage
	return nil
}

func (a *Accumulator) onBlockStart(data []byte) error {
	var v struct {
		Index int             `json:"index"`
		Block json.RawMessage `json:"content_block"`
	}
	if err := json.Unmarshal(data, &v); err != nil {
		return err
	}
	var b Block
	if err := json.Unmarshal(v.Block, &b); err != nil {
		return err
	}
	a.blocks[v.Index] = &partial{block: b}
	if b.Type == TypeToolUse && a.OnToolStart != nil {
		a.OnToolStart(b.ID, b.Name)
	}
	return nil
}

func (a *Accumulator) onBlockDelta(data []byte) error {
	var v struct {
		Index int `json:"index"`
		Delta struct {
			Type        string `json:"type"`
			Text        string `json:"text"`
			PartialJSON string `json:"partial_json"`
			Thinking    string `json:"thinking"`
			Signature   string `json:"signature"`
		} `json:"delta"`
	}
	if err := json.Unmarshal(data, &v); err != nil {
		return err
	}
	p := a.blocks[v.Index]
	if p == nil {
		return fmt.Errorf("llm: 收到未开始的内容块 %d 的增量", v.Index)
	}
	switch v.Delta.Type {
	case "text_delta":
		p.text.WriteString(v.Delta.Text)
		if a.OnText != nil && v.Delta.Text != "" {
			a.OnText(v.Delta.Text)
		}
	case "input_json_delta":
		p.jsonBuf.WriteString(v.Delta.PartialJSON)
	case "thinking_delta":
		p.think.WriteString(v.Delta.Thinking)
		if a.OnThinking != nil && v.Delta.Thinking != "" {
			a.OnThinking(v.Delta.Thinking)
		}
	case "signature_delta":
		p.sig.WriteString(v.Delta.Signature)
	}
	return nil
}

func (a *Accumulator) onBlockStop(data []byte) error {
	var v struct {
		Index int `json:"index"`
	}
	if err := json.Unmarshal(data, &v); err != nil {
		return err
	}
	p := a.blocks[v.Index]
	if p == nil {
		return fmt.Errorf("llm: 收到未开始的内容块 %d 的结束", v.Index)
	}
	b := &p.block
	switch b.Type {
	case TypeText:
		b.Text += p.text.String()
	case TypeThinking:
		b.Thinking += p.think.String()
		b.Signature += p.sig.String()
	case TypeToolUse:
		raw := strings.TrimSpace(p.jsonBuf.String())
		switch {
		case raw == "":
			b.Input = json.RawMessage(`{}`) // 没有参数的工具调用，增量里一个字符都没有
		case json.Valid([]byte(raw)):
			b.Input = json.RawMessage(raw)
		default:
			p.bad = true
		}
	}
	return nil
}

func (a *Accumulator) onMessageDelta(data []byte) error {
	var v struct {
		Delta struct {
			StopReason string `json:"stop_reason"`
		} `json:"delta"`
		Usage Usage `json:"usage"`
	}
	if err := json.Unmarshal(data, &v); err != nil {
		return err
	}
	if v.Delta.StopReason != "" {
		a.resp.StopReason = v.Delta.StopReason
	}
	// message_delta 里的用量是累计值：非零的字段直接覆盖。
	u := &a.resp.Usage
	if v.Usage.InputTokens != 0 {
		u.InputTokens = v.Usage.InputTokens
	}
	if v.Usage.OutputTokens != 0 {
		u.OutputTokens = v.Usage.OutputTokens
	}
	if v.Usage.CacheCreationInputTokens != 0 {
		u.CacheCreationInputTokens = v.Usage.CacheCreationInputTokens
	}
	if v.Usage.CacheReadInputTokens != 0 {
		u.CacheReadInputTokens = v.Usage.CacheReadInputTokens
	}
	return nil
}

// Response 返回累积好的结果。如果流没有正常结束（没收到 message_stop），返回错误。
func (a *Accumulator) Response() (Response, error) {
	if a.err != nil {
		return Response{}, a.err
	}
	if !a.done {
		return Response{}, errors.New("llm: 流在 message_stop 之前就结束了")
	}
	idx := make([]int, 0, len(a.blocks))
	for i := range a.blocks {
		idx = append(idx, i)
	}
	sort.Ints(idx)
	msg := Message{Role: Assistant}
	for _, i := range idx {
		p := a.blocks[i]
		if p.bad {
			// 参数 JSON 不完整的 tool_use 没法执行。只有被 max_tokens 截断时才合理，其他情况是协议错误。
			if a.resp.StopReason != StopMaxTokens {
				return Response{}, fmt.Errorf("llm: 工具 %s 的参数不是合法 JSON: %q", p.block.Name, p.jsonBuf.String())
			}
			continue // 被截断的调用丢掉，保证不会留下没有结果的 tool_use
		}
		msg.Content = append(msg.Content, p.block)
	}
	r := a.resp
	r.Message = msg
	return r, nil
}
```

**第 6 步：测试。** 用手写的 SSE 文本做夹具。重点测"容易出错"的情形：事件被切成一个字节一个字节地到达、工具参数被切在字符串中间、没有参数的工具调用、被 `max_tokens` 截断的工具调用、流中途出错、流提前断开。

**新建 `llm/stream_test.go`**

```go
package llm

import (
	"encoding/json"
	"errors"
	"strings"
	"testing"
	"testing/iotest"
)

// sse 把若干 (事件名, JSON 数据) 拼成一段 SSE 文本。
func sse(pairs ...string) string {
	var sb strings.Builder
	for i := 0; i < len(pairs); i += 2 {
		sb.WriteString("event: " + pairs[i] + "\ndata: " + pairs[i+1] + "\n\n")
	}
	return sb.String()
}

// feed 把 SSE 文本喂给累积器。
func feed(t *testing.T, a *Accumulator, text string) error {
	t.Helper()
	return ReadSSE(strings.NewReader(text), func(ev SSEEvent) error { return a.Feed(ev) })
}

func TestReadSSE(t *testing.T) {
	in := ": 这是注释\r\n" +
		"event: a\r\ndata: 1\r\n\r\n" +
		"data:没有空格\n\n" + // 冒号后面没有空格
		"event: multi\ndata: 第一行\ndata: 第二行\n\n" +
		"id: 7\nretry: 100\nevent: b\ndata: 2\n\n" +
		"event: half\ndata: 没写完" // 流在事件中间断了：必须丢弃
	var got []SSEEvent
	if err := ReadSSE(strings.NewReader(in), func(e SSEEvent) error { got = append(got, e); return nil }); err != nil {
		t.Fatal(err)
	}
	want := []SSEEvent{
		{"a", []byte("1")}, {"", []byte("没有空格")}, {"multi", []byte("第一行\n第二行")}, {"b", []byte("2")},
	}
	if len(got) != len(want) {
		t.Fatalf("得到 %d 个事件 %q，期望 %d 个", len(got), got, len(want))
	}
	for i := range want {
		if got[i].Name != want[i].Name || string(got[i].Data) != string(want[i].Data) {
			t.Errorf("事件 %d: 得到 %q/%q，期望 %q/%q", i, got[i].Name, got[i].Data, want[i].Name, want[i].Data)
		}
	}
}

func TestReadSSEOneByteAtATime(t *testing.T) {
	text := sse("a", `{"x":1}`, "b", `{"y":"你好"}`)
	var n int
	err := ReadSSE(iotest.OneByteReader(strings.NewReader(text)), func(SSEEvent) error { n++; return nil })
	if err != nil || n != 2 {
		t.Fatalf("n=%d err=%v", n, err)
	}
}

func TestReadSSEStopsOnCallbackError(t *testing.T) {
	boom := errors.New("boom")
	err := ReadSSE(strings.NewReader(sse("a", `{}`, "b", `{}`)), func(SSEEvent) error { return boom })
	if err != boom {
		t.Fatalf("err=%v", err)
	}
}

const textStream = `event: message_start
data: {"type":"message_start","message":{"id":"msg_01","type":"message","role":"assistant","content":[],"model":"claude-test","stop_reason":null,"usage":{"input_tokens":25,"output_tokens":1}}}

event: content_block_start
data: {"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}

event: ping
data: {"type":"ping"}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"你"}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"好，世界"}}

event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"end_turn","stop_sequence":null},"usage":{"output_tokens":15}}

event: message_stop
data: {"type":"message_stop"}

`

func TestAccumulateText(t *testing.T) {
	var got []string
	a := &Accumulator{OnText: func(s string) { got = append(got, s) }}
	if err := ReadSSE(iotest.OneByteReader(strings.NewReader(textStream)), func(ev SSEEvent) error { return a.Feed(ev) }); err != nil {
		t.Fatal(err)
	}
	r, err := a.Response()
	if err != nil {
		t.Fatal(err)
	}
	if r.Message.Text() != "你好，世界" || r.StopReason != StopEndTurn || r.ID != "msg_01" || r.Model != "claude-test" {
		t.Fatalf("%+v", r)
	}
	// 用量：输入来自 message_start，输出以 message_delta 的累计值为准。
	if r.Usage.InputTokens != 25 || r.Usage.OutputTokens != 15 || r.Usage.ContextTokens() != 25 {
		t.Fatalf("usage=%+v", r.Usage)
	}
	if strings.Join(got, "|") != "你|好，世界" {
		t.Fatalf("回调收到 %q", got)
	}
	t.Logf("文本=%q stop=%s usage=%+v 回调=%q", r.Message.Text(), r.StopReason, r.Usage, got)
}

func toolStream(partials ...string) string {
	pairs := []string{
		"message_start", `{"type":"message_start","message":{"id":"msg_02","model":"claude-test","usage":{"input_tokens":10,"output_tokens":1}}}`,
		"content_block_start", `{"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}`,
		"content_block_delta", `{"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"我来读文件。"}}`,
		"content_block_stop", `{"type":"content_block_stop","index":0}`,
		"content_block_start", `{"type":"content_block_start","index":1,"content_block":{"type":"tool_use","id":"toolu_01","name":"read_file","input":{}}}`,
	}
	for _, p := range partials {
		b, _ := json.Marshal(p)
		pairs = append(pairs, "content_block_delta", `{"type":"content_block_delta","index":1,"delta":{"type":"input_json_delta","partial_json":`+string(b)+`}}`)
	}
	pairs = append(pairs,
		"content_block_stop", `{"type":"content_block_stop","index":1}`,
		"message_delta", `{"type":"message_delta","delta":{"stop_reason":"tool_use"},"usage":{"output_tokens":30}}`,
		"message_stop", `{"type":"message_stop"}`)
	return sse(pairs...)
}

func TestAccumulateToolUseWithSplitJSON(t *testing.T) {
	// 参数被切成几段，每一段单独看都不是合法 JSON，其中一次切在字符串中间。
	var started []string
	a := &Accumulator{OnToolStart: func(id, name string) { started = append(started, id+":"+name) }}
	if err := feed(t, a, toolStream(``, `{"pa`, `th": "src/`, `main.go", "limit": 10`, `}`)); err != nil {
		t.Fatal(err)
	}
	r, err := a.Response()
	if err != nil {
		t.Fatal(err)
	}
	uses := r.Message.ToolUses()
	if r.StopReason != StopToolUse || len(uses) != 1 || uses[0].ID != "toolu_01" || uses[0].Name != "read_file" {
		t.Fatalf("%+v", r.Message)
	}
	var in struct {
		Path  string `json:"path"`
		Limit int    `json:"limit"`
	}
	if err := json.Unmarshal(uses[0].Input, &in); err != nil || in.Path != "src/main.go" || in.Limit != 10 {
		t.Fatalf("input=%s err=%v", uses[0].Input, err)
	}
	if r.Message.Text() != "我来读文件。" || len(started) != 1 || started[0] != "toolu_01:read_file" {
		t.Fatalf("text=%q started=%v", r.Message.Text(), started)
	}
	t.Logf("工具参数拼起来：%s", uses[0].Input)
}

func TestToolUseWithoutArguments(t *testing.T) {
	var a Accumulator
	if err := feed(t, &a, toolStream()); err != nil { // 一个 input_json_delta 都没有
		t.Fatal(err)
	}
	r, err := a.Response()
	if err != nil {
		t.Fatal(err)
	}
	if got := string(r.Message.ToolUses()[0].Input); got != "{}" {
		t.Fatalf("无参数调用的 input 应该是 {}，得到 %q", got)
	}
}

func TestParallelToolUsesKeepOrder(t *testing.T) {
	var a Accumulator
	err := feed(t, &a, sse(
		"message_start", `{"type":"message_start","message":{"id":"m","usage":{}}}`,
		"content_block_start", `{"type":"content_block_start","index":0,"content_block":{"type":"tool_use","id":"A","name":"x","input":{}}}`,
		"content_block_start", `{"type":"content_block_start","index":1,"content_block":{"type":"tool_use","id":"B","name":"y","input":{}}}`,
		"content_block_delta", `{"type":"content_block_delta","index":1,"delta":{"type":"input_json_delta","partial_json":"{\"k\":2}"}}`,
		"content_block_delta", `{"type":"content_block_delta","index":0,"delta":{"type":"input_json_delta","partial_json":"{\"k\":1}"}}`,
		"content_block_stop", `{"type":"content_block_stop","index":1}`,
		"content_block_stop", `{"type":"content_block_stop","index":0}`,
		"message_delta", `{"type":"message_delta","delta":{"stop_reason":"tool_use"},"usage":{"output_tokens":5}}`,
		"message_stop", `{"type":"message_stop"}`,
	))
	if err != nil {
		t.Fatal(err)
	}
	r, _ := a.Response()
	u := r.Message.ToolUses()
	if len(u) != 2 || u[0].ID != "A" || string(u[0].Input) != `{"k":1}` || u[1].ID != "B" || string(u[1].Input) != `{"k":2}` {
		t.Fatalf("%+v", u)
	}
}

func TestThinkingKeepsSignature(t *testing.T) {
	var think []string
	a := &Accumulator{OnThinking: func(s string) { think = append(think, s) }}
	err := feed(t, a, sse(
		"message_start", `{"type":"message_start","message":{"id":"m","usage":{}}}`,
		"content_block_start", `{"type":"content_block_start","index":0,"content_block":{"type":"thinking","thinking":""}}`,
		"content_block_delta", `{"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":"先想"}}`,
		"content_block_delta", `{"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":"一下"}}`,
		"content_block_delta", `{"type":"content_block_delta","index":0,"delta":{"type":"signature_delta","signature":"EqQB"}}`,
		"content_block_delta", `{"type":"content_block_delta","index":0,"delta":{"type":"signature_delta","signature":"Cg=="}}`,
		"content_block_stop", `{"type":"content_block_stop","index":0}`,
		"content_block_start", `{"type":"content_block_start","index":1,"content_block":{"type":"redacted_thinking","data":"ENC"}}`,
		"content_block_stop", `{"type":"content_block_stop","index":1}`,
		"message_delta", `{"type":"message_delta","delta":{"stop_reason":"end_turn"},"usage":{"output_tokens":5}}`,
		"message_stop", `{"type":"message_stop"}`,
	))
	if err != nil {
		t.Fatal(err)
	}
	r, _ := a.Response()
	c := r.Message.Content
	if len(c) != 2 || c[0].Thinking != "先想一下" || c[0].Signature != "EqQBCg==" || c[1].Type != TypeRedactedThinking || c[1].Data != "ENC" {
		t.Fatalf("%+v", c)
	}
	if strings.Join(think, "") != "先想一下" {
		t.Fatalf("回调收到 %q", think)
	}
}

func TestUnknownEventsAndBlocksAreTolerated(t *testing.T) {
	var a Accumulator
	err := feed(t, &a, sse(
		"message_start", `{"type":"message_start","message":{"id":"m","usage":{}}}`,
		"something_new", `{"type":"something_new","x":1}`,
		"content_block_start", `{"type":"content_block_start","index":0,"content_block":{"type":"future_block","foo":"bar"}}`,
		"content_block_delta", `{"type":"content_block_delta","index":0,"delta":{"type":"future_delta","z":1}}`,
		"content_block_stop", `{"type":"content_block_stop","index":0}`,
		"message_delta", `{"type":"message_delta","delta":{"stop_reason":"end_turn"},"usage":{"output_tokens":1}}`,
		"message_stop", `{"type":"message_stop"}`,
	))
	if err != nil {
		t.Fatal(err)
	}
	r, err := a.Response()
	if err != nil || len(r.Message.Content) != 1 || r.Message.Content[0].Type != "future_block" || len(r.Message.Content[0].Raw) == 0 {
		t.Fatalf("%+v %v", r.Message, err)
	}
}

func TestMaxTokensDropsTruncatedToolCall(t *testing.T) {
	var a Accumulator
	text := strings.Replace(toolStream(`{"path": "sr`), `"stop_reason":"tool_use"`, `"stop_reason":"max_tokens"`, 1)
	if err := feed(t, &a, text); err != nil {
		t.Fatal(err)
	}
	r, err := a.Response()
	if err != nil {
		t.Fatal(err)
	}
	if r.StopReason != StopMaxTokens || len(r.Message.ToolUses()) != 0 || r.Message.Text() != "我来读文件。" {
		t.Fatalf("被截断的工具调用应该被丢掉，只留下文本: %+v", r)
	}
	// 同样的坏参数，如果不是因为 max_tokens，就是协议错误。
	var b Accumulator
	if err := feed(t, &b, toolStream(`{"path": "sr`)); err != nil {
		t.Fatal(err)
	}
	if _, err := b.Response(); err == nil {
		t.Fatal("非 max_tokens 的坏参数应该报错")
	}
}

func TestErrorEvent(t *testing.T) {
	var a Accumulator
	err := feed(t, &a, sse(
		"message_start", `{"type":"message_start","message":{"id":"m","usage":{}}}`,
		"error", `{"type":"error","error":{"type":"overloaded_error","message":"Overloaded"}}`,
	))
	var ae *APIError
	if !errors.As(err, &ae) || ae.Type != "overloaded_error" || !ae.Retryable() {
		t.Fatalf("err=%v", err)
	}
	if _, err := a.Response(); !errors.As(err, &ae) {
		t.Fatalf("Response() 也应该返回这个错误: %v", err)
	}
	t.Logf("流中途的错误事件 → %v（可重试=%v）", ae, ae.Retryable())
}

func TestTruncatedStream(t *testing.T) {
	var a Accumulator
	cut := textStream[:strings.Index(textStream, "event: message_stop")]
	if err := feed(t, &a, cut); err != nil {
		t.Fatal(err)
	}
	if _, err := a.Response(); err == nil {
		t.Fatal("没收到 message_stop 应该报错，而不是返回一半的消息")
	}
}

func TestRetryable(t *testing.T) {
	for _, tc := range []struct {
		e    APIError
		want bool
	}{
		{APIError{Status: 429, Type: "rate_limit_error"}, true},
		{APIError{Status: 529, Type: "overloaded_error"}, true},
		{APIError{Status: 500, Type: "api_error"}, true},
		{APIError{Status: 503}, true},
		{APIError{Status: 401, Type: "authentication_error"}, false},
		{APIError{Status: 400, Type: "invalid_request_error"}, false},
		{APIError{Status: 404, Type: "not_found_error"}, false},
	} {
		if got := tc.e.Retryable(); got != tc.want {
			t.Errorf("%+v: Retryable()=%v，期望 %v", tc.e, got, tc.want)
		}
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
go test ./llm -v -count=1 -run 'SSE|Accumulate|ToolUse|Thinking|Unknown|MaxTokens|ErrorEvent|Truncated|Retryable|Parallel'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestToolUseInputIsAlwaysAnObject
--- PASS: TestToolUseInputIsAlwaysAnObject (0.00s)
=== RUN   TestRoundTripKeepsUnknownBlocks
    message_test.go:87: 往返之后语义一致，未知块 {"type":"future_block","foo":{"bar":[1,2,3]},"id":"x"} 原样保留
--- PASS: TestRoundTripKeepsUnknownBlocks (0.00s)
=== RUN   TestReadSSE
--- PASS: TestReadSSE (0.00s)
=== RUN   TestReadSSEOneByteAtATime
--- PASS: TestReadSSEOneByteAtATime (0.00s)
=== RUN   TestReadSSEStopsOnCallbackError
--- PASS: TestReadSSEStopsOnCallbackError (0.00s)
=== RUN   TestAccumulateText
    stream_test.go:113: 文本="你好，世界" stop=end_turn usage={InputTokens:25 OutputTokens:15 CacheCreationInputTokens:0 CacheReadInputTokens:0} 回调=["你" "好，世界"]
--- PASS: TestAccumulateText (0.00s)
=== RUN   TestAccumulateToolUseWithSplitJSON
    stream_test.go:160: 工具参数拼起来：{"path": "src/main.go", "limit": 10}
--- PASS: TestAccumulateToolUseWithSplitJSON (0.00s)
=== RUN   TestToolUseWithoutArguments
--- PASS: TestToolUseWithoutArguments (0.00s)
=== RUN   TestParallelToolUsesKeepOrder
--- PASS: TestParallelToolUsesKeepOrder (0.00s)
=== RUN   TestThinkingKeepsSignature
--- PASS: TestThinkingKeepsSignature (0.00s)
=== RUN   TestUnknownEventsAndBlocksAreTolerated
--- PASS: TestUnknownEventsAndBlocksAreTolerated (0.00s)
=== RUN   TestMaxTokensDropsTruncatedToolCall
--- PASS: TestMaxTokensDropsTruncatedToolCall (0.00s)
=== RUN   TestErrorEvent
    stream_test.go:285: 流中途的错误事件 → anthropic: overloaded_error: Overloaded（可重试=true）
--- PASS: TestErrorEvent (0.00s)
=== RUN   TestTruncatedStream
--- PASS: TestTruncatedStream (0.00s)
=== RUN   TestRetryable
--- PASS: TestRetryable (0.00s)
PASS
ok  	example.com/miniagent/llm	0.007s
```

运行：

```bash
go test ./... -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniagent/llm	0.005s
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 一个事件没写完流就断了，却把半个事件当成真的 | 拼出残缺的 JSON 或半截工具参数；规则是丢弃不完整的事件 |
| 多行 `data:` 直接拼接，不加换行 | JSON 或文本被粘在一起 |
| 按“一次 Read 就是一行”的假设解析 | 网络把一个事件切在任意位置，必须逐字节喂也能得到同样结果（测试里就这么测） |
| 没有参数的工具调用只收到空串 | `input_json_delta` 累积结果为空时要补成 `{}`，否则回传时 400 |
| 被 `max_tokens` 截断的 `tool_use` 当成完整调用去执行 | 参数 JSON 不完整，执行出错；应该识别截断并标记，而不是执行 |
| 把 `error` 事件当成普通数据忽略 | 流到一半的过载错误被吞掉，用户看到半截回答却不知道失败了 |

## 思考题

1. （原理）为什么要先做 SSE 解析层、再做累积层，而不是一个函数一起做？
2. （变形）流里出现了一个你不认识的 `delta` 类型，应该怎么办？
3. （场景）用户抱怨“回答显示到一半就停了，也没报错”。你从哪两个方向查？
4. （设计）`StopReason` 为什么要原样记录，而不是只关心 `tool_use` 和 `end_turn`？

## 艾宾浩斯复习区

**次日**：口述 SSE 的 5 条规则（空行、`event:`、`data:`、注释行、冒号后一个空格）和“不完整事件必须丢弃”。

**第 4 天**：按顺序写出一次带工具调用的流会收到哪几种事件，以及 `tool_use` 的参数是从哪种 delta 里拼出来的。

- 答案要点（先自己做，再看答案）
    1. 两层关心的东西不同：下层只管字节到事件的规则，可以脱离 Anthropic 单独测；上层只管事件语义，可以用现成的事件序列测，不必构造字节流。分层后每层的测试都很小。
    2. 不能崩溃，也不能悄悄当成文本：保留为未知并继续（测试 `Unknown` 覆盖这点）；未来要支持时再加分支。
    3. 一是流被提前断开而你的累积器把半截结果当成功（要看 `message_stop` 有没有到达）；二是服务端发了 `error` 事件被忽略。两者在代码里都应该变成明确的错误。
    4. 新的取值（`pause_turn`、`refusal`、`model_context_window_exceeded`）会出现；先如实记录，循环里按需处理，比一开始就枚举死要稳。

> ⚠️
>
> **需核对**：事件格式按 Anthropic 流式文档整理，未对真实 API 做过联网验证；本课所有测试都用手写的 SSE 文本作为夹具。
>
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 Anthropic API 的字段、模型名、窗口大小、缓存规则以官方文档为准，来源链接未逐条在线核对。

---

上一篇：[A.1 消息模型：内容块与 JSON 联合类型](A.1-%E6%B6%88%E6%81%AF%E6%A8%A1%E5%9E%8B%EF%BC%9A%E5%86%85%E5%AE%B9%E5%9D%97%E4%B8%8E-JSON-%E8%81%94%E5%90%88%E7%B1%BB%E5%9E%8B.md)　｜　下一篇：[A.3 Anthropic 客户端：请求、错误分类与重试](A.3-Anthropic-%E5%AE%A2%E6%88%B7%E7%AB%AF%EF%BC%9A%E8%AF%B7%E6%B1%82%E3%80%81%E9%94%99%E8%AF%AF%E5%88%86%E7%B1%BB%E4%B8%8E%E9%87%8D%E8%AF%95.md)
