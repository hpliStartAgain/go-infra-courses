# A.4 剧本化 Provider 与最小 Agent 循环

> 必修 ｜ 建议 60 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 A · P0 必修｜预计 60 分钟｜前置：A.3｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

Agent 的绝大部分逻辑（循环、工具、权限、压缩、会话）并不依赖模型聪明与否，只依赖模型**返回的数据形状**。所以先写一个“剧本化”的假模型 `Script`：按预先写好的剧本回答，并**深拷贝**记录收到的每个请求。再用它驱动一个最小的 Agent：历史属于 Agent、一轮对话是原子的（失败就回滚）。

## 为什么要有这一课（和你的工作的联系）

这是整门课所有测试的地基，也是你测试任何“依赖不确定外部系统”的程序的通用套路：把外部系统换成可编排的剧本，把“发给它的请求”记录下来断言。你的告警自愈、巡检脚本同样适用。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `04-a4`。

**第 1 步：为什么要先写一个"假模型"。** 一个 Agent 的绝大部分逻辑——循环、工具、权限、压缩、会话——都不依赖模型"聪明不聪明"，只依赖模型**返回了什么形状的数据**。如果每个测试都去调真模型：慢、花钱、结果不确定、没有网就跑不了。

所以我们写一个 `Script`：你事先写好一份"剧本"（模型第 1 次回答说什么、第 2 次调用哪个工具……），它按顺序照本宣科，并且**记录下收到的每一个请求**，测试就可以断言"Agent 发给模型的请求对不对"。这是后面 15 课所有测试的地基，值得认真读。

两个细节：

- 文本会被切成小块依次回调，模拟真实的流式，这样测"边收边显示"才有意义；
- 记录的请求是**深拷贝**。Agent 的历史是一个会不断增长、被修改的切片，如果只记引用，测试看到的就是"修改之后"的历史，而不是"发出请求那一刻"的历史。

**新建 `llm/script.go`**

```go
package llm

import (
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"sync"
)

// Call 是剧本里的一次工具调用。
type Call struct {
	// 调用 ID，留空则自动生成 toolu_script_N。
	ID string
	// 工具名。
	Name string
	// 参数，JSON 对象的文本；留空表示 {}。
	Input string
}

// Step 是剧本里的一步：模型的一次回答。
type Step struct {
	// 先输出这段文本（会被切成小块依次回调）。
	Text string
	// 然后发起这些工具调用。
	Calls []Call
	// 覆盖 stop_reason。默认：有 Calls 是 tool_use，否则是 end_turn。
	Stop string
	// 覆盖 token 用量。默认按请求大小粗略估算。
	Usage *Usage
	// 非空则直接返回这个错误，不产生任何输出。
	Err error
	// 输出完 Text 之后一直阻塞，直到 ctx 取消——模拟用户在模型还在说话时按了 Ctrl-C。
	Wait bool
	// 完全自定义：根据请求生成响应（其他字段都被忽略）。
	Func func(Request) (Response, error)
}

// Script 是按剧本回答的 Provider，用于测试。并发安全。
type Script struct {
	mu    sync.Mutex
	steps []Step
	next  int
	ids   int
	reqs  []Request
}

// NewScript 创建剧本。
func NewScript(steps ...Step) *Script { return &Script{steps: steps} }

// Say 是"只说一段话然后结束"的一步。
func Say(text string) Step { return Step{Text: text} }

// CallTool 是"不说话，直接调用一个工具"的一步。
func CallTool(name, input string) Step { return Step{Calls: []Call{{Name: name, Input: input}}} }

// SayAndCall 是"先说一段话，再调用一个工具"的一步。
func SayAndCall(text, name, input string) Step {
	return Step{Text: text, Calls: []Call{{Name: name, Input: input}}}
}

// Requests 返回目前为止收到的所有请求（深拷贝，不受后续修改影响）。
func (s *Script) Requests() []Request {
	s.mu.Lock()
	defer s.mu.Unlock()
	return append([]Request(nil), s.reqs...)
}

// Remaining 返回还没用掉的剧本步数。
func (s *Script) Remaining() int {
	s.mu.Lock()
	defer s.mu.Unlock()
	return len(s.steps) - s.next
}

// Stream 实现 Provider。
func (s *Script) Stream(ctx context.Context, req Request, h Handler) (Response, error) {
	s.mu.Lock()
	if s.next >= len(s.steps) {
		n := len(s.reqs)
		s.mu.Unlock()
		return Response{}, fmt.Errorf("llm: 剧本用完了（这是第 %d 次请求）", n+1)
	}
	st := s.steps[s.next]
	s.next++
	s.reqs = append(s.reqs, cloneRequest(req))
	s.mu.Unlock()

	if st.Func != nil {
		return st.Func(req)
	}
	if st.Err != nil {
		return Response{}, st.Err
	}
	if err := ctx.Err(); err != nil {
		return Response{}, err
	}
	msg := Message{Role: Assistant}
	if st.Text != "" {
		msg.Content = append(msg.Content, Block{Type: TypeText, Text: st.Text})
		rs := []rune(st.Text)
		for i := 0; i < len(rs); i += 4 { // 每 4 个字符一块，模拟流式
			if h.OnText != nil {
				h.OnText(string(rs[i:min(i+4, len(rs))]))
			}
		}
	}
	if st.Wait {
		<-ctx.Done()
		return Response{}, ctx.Err()
	}
	for _, c := range st.Calls {
		id := c.ID
		if id == "" {
			s.mu.Lock()
			s.ids++
			id = fmt.Sprintf("toolu_script_%d", s.ids)
			s.mu.Unlock()
		}
		in := json.RawMessage(c.Input)
		if c.Input == "" {
			in = json.RawMessage(`{}`)
		}
		if h.OnToolStart != nil {
			h.OnToolStart(id, c.Name)
		}
		msg.Content = append(msg.Content, Block{Type: TypeToolUse, ID: id, Name: c.Name, Input: in})
	}
	stop := st.Stop
	if stop == "" {
		stop = StopEndTurn
		if len(st.Calls) > 0 {
			stop = StopToolUse
		}
	}
	u := Usage{InputTokens: roughTokens(req), OutputTokens: max(1, len(st.Text)/4)}
	if st.Usage != nil {
		u = *st.Usage
	}
	return Response{ID: "msg_script", Model: req.Model, Message: msg, StopReason: stop, Usage: u}, nil
}

// roughTokens 按"每 4 个字节约一个 token"粗略估算请求大小。
func roughTokens(req Request) int {
	n := 0
	for _, b := range req.System {
		n += len(b.Text)
	}
	if b, err := json.Marshal(req.Messages); err == nil {
		n += len(b)
	}
	if b, err := json.Marshal(req.Tools); err == nil {
		n += len(b)
	}
	return n / 4
}

// cloneRequest 深拷贝一个请求。
func cloneRequest(r Request) Request {
	c := r
	c.System = append([]SystemBlock(nil), r.System...)
	c.Tools = append([]ToolDef(nil), r.Tools...)
	c.Messages = CloneMessages(r.Messages)
	return c
}

// CloneMessages 深拷贝一组消息。
func CloneMessages(ms []Message) []Message {
	b, err := json.Marshal(ms)
	if err != nil {
		panic(errors.New("llm: 无法拷贝消息: " + err.Error()))
	}
	var out []Message
	if err := json.Unmarshal(b, &out); err != nil {
		panic(errors.New("llm: 无法拷贝消息: " + err.Error()))
	}
	return out
}
```

**新建 `llm/script_test.go`**

```go
package llm

import (
	"context"
	"errors"
	"strings"
	"testing"
	"time"
)

func TestScriptStreamsTextInChunks(t *testing.T) {
	s := NewScript(Say("你好，这是一段比较长的回答。"))
	var chunks []string
	r, err := s.Stream(context.Background(), Request{Model: "m"}, Handler{OnText: func(c string) { chunks = append(chunks, c) }})
	if err != nil {
		t.Fatal(err)
	}
	if len(chunks) < 3 || strings.Join(chunks, "") != "你好，这是一段比较长的回答。" || r.Message.Text() != strings.Join(chunks, "") {
		t.Fatalf("chunks=%q msg=%q", chunks, r.Message.Text())
	}
	if r.StopReason != StopEndTurn || r.Message.Role != Assistant {
		t.Fatalf("%+v", r)
	}
}

func TestScriptToolCalls(t *testing.T) {
	s := NewScript(SayAndCall("我来看看", "read_file", `{"path":"a.go"}`), Step{Calls: []Call{{Name: "a"}, {ID: "X", Name: "b", Input: `{"k":1}`}}})
	var started []string
	r1, _ := s.Stream(context.Background(), Request{}, Handler{OnToolStart: func(id, n string) { started = append(started, id+":"+n) }})
	u := r1.Message.ToolUses()
	if r1.StopReason != StopToolUse || len(u) != 1 || u[0].ID != "toolu_script_1" || string(u[0].Input) != `{"path":"a.go"}` {
		t.Fatalf("%+v", r1)
	}
	r2, _ := s.Stream(context.Background(), Request{}, Handler{})
	u = r2.Message.ToolUses()
	if len(u) != 2 || u[0].ID != "toolu_script_2" || string(u[0].Input) != `{}` || u[1].ID != "X" {
		t.Fatalf("%+v", u)
	}
	if len(started) != 1 || started[0] != "toolu_script_1:read_file" {
		t.Fatalf("started=%v", started)
	}
}

func TestScriptRecordsDeepCopies(t *testing.T) {
	s := NewScript(Say("a"), Say("b"))
	msgs := []Message{UserText("第一句")}
	_, _ = s.Stream(context.Background(), Request{Messages: msgs}, Handler{})
	msgs[0].Content[0].Text = "被改了"
	msgs = append(msgs, UserText("第二句"))
	_, _ = s.Stream(context.Background(), Request{Messages: msgs}, Handler{})
	reqs := s.Requests()
	if reqs[0].Messages[0].Text() != "第一句" || len(reqs[0].Messages) != 1 || len(reqs[1].Messages) != 2 {
		t.Fatalf("记录的请求被后来的修改影响了: %+v", reqs)
	}
}

func TestScriptExhaustedErrorsAndWait(t *testing.T) {
	s := NewScript(Step{Err: errors.New("boom")}, Step{Text: "说到一半", Wait: true})
	if _, err := s.Stream(context.Background(), Request{}, Handler{}); err == nil || err.Error() != "boom" {
		t.Fatalf("err=%v", err)
	}
	ctx, cancel := context.WithTimeout(context.Background(), 50*time.Millisecond)
	defer cancel()
	var got string
	_, err := s.Stream(ctx, Request{}, Handler{OnText: func(c string) { got += c }})
	if !errors.Is(err, context.DeadlineExceeded) || got != "说到一半" {
		t.Fatalf("err=%v got=%q", err, got)
	}
	if _, err := s.Stream(context.Background(), Request{}, Handler{}); err == nil || !strings.Contains(err.Error(), "剧本用完了") {
		t.Fatalf("err=%v", err)
	}
	if s.Remaining() != 0 || len(s.Requests()) != 2 {
		t.Fatalf("remaining=%d reqs=%d", s.Remaining(), len(s.Requests()))
	}
}
```

**第 2 步：最小的 Agent。** 此刻它还不会用工具，只是个"对话循环"：把用户输入追加到历史、发给模型、把回答追加到历史。但它已经有了几个后面一直要用的设计：

- **历史（`Messages`）属于 Agent**，每次请求都把完整历史发出去——模型没有记忆，"记忆"就是你每次重发的这个数组；
- **一轮对话是原子的**：如果这一轮中途失败了（网络断了），历史回滚到这一轮开始之前。否则用户重试时，历史里会留着一条没有回答的用户消息，再追加一条就变成连续两条用户消息；
- **回调只管显示，不管逻辑**：`OnText` 让 UI 边收边画，Agent 自己不关心输出到哪里。

**新建 `agent/agent.go`**

```go
// Package agent 实现 Agent 循环以及围绕它的一切：工具、权限、会话、压缩、技能……
package agent

import (
	"context"
	"errors"

	"example.com/miniagent/llm"
)

// DefaultMaxTokens 是每次回答最多生成多少 token。
const DefaultMaxTokens = 8192

// Agent 持有一场对话的全部状态。不是并发安全的：同一时刻只能有一个 Send 在运行。
type Agent struct {
	// 与模型对话的接口。
	Provider llm.Provider
	// 模型名。
	Model string
	// 每次回答的 token 上限，0 表示 DefaultMaxTokens。
	MaxTokens int
	// 系统提示词。
	System []llm.SystemBlock
	// 对话历史。
	Messages []llm.Message

	// 文本增量到达时调用，用来边收边显示。
	OnText func(string)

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

// Send 追加一条用户消息，让模型回答，直到这一轮结束。
func (a *Agent) Send(ctx context.Context, text string) (Result, error) {
	if a.Provider == nil {
		return Result{}, errors.New("agent: 没有设置 Provider")
	}
	mark := len(a.Messages) // 失败时回滚到这里
	a.Messages = append(a.Messages, llm.UserText(text))

	resp, err := a.Provider.Stream(ctx, a.request(), llm.Handler{OnText: a.OnText})
	if err != nil {
		a.Messages = a.Messages[:mark]
		return Result{}, err
	}
	a.account(resp.Usage)
	a.Messages = append(a.Messages, resp.Message)
	return Result{Text: resp.Message.Text(), StopReason: resp.StopReason}, nil
}

func (a *Agent) request() llm.Request {
	mt := a.MaxTokens
	if mt == 0 {
		mt = DefaultMaxTokens
	}
	return llm.Request{Model: a.Model, MaxTokens: mt, System: a.System, Messages: a.Messages}
}

// account 把一次调用的用量累加进总用量。
func (a *Agent) account(u llm.Usage) {
	a.Usage.InputTokens += u.InputTokens
	a.Usage.OutputTokens += u.OutputTokens
	a.Usage.CacheCreationInputTokens += u.CacheCreationInputTokens
	a.Usage.CacheReadInputTokens += u.CacheReadInputTokens
}
```

**新建 `agent/agent_test.go`**

```go
package agent

import (
	"context"
	"errors"
	"strings"
	"testing"

	"example.com/miniagent/llm"
)

func newAgent(steps ...llm.Step) (*Agent, *llm.Script) {
	s := llm.NewScript(steps...)
	return &Agent{Provider: s, Model: "claude-test", System: []llm.SystemBlock{llm.SystemText("你是助手")}}, s
}

func TestSendAppendsHistoryAndStreams(t *testing.T) {
	a, s := newAgent(llm.Say("你好！我是助手。"), llm.Say("我叫小 A。"))
	var streamed strings.Builder
	a.OnText = func(c string) { streamed.WriteString(c) }

	r, err := a.Send(context.Background(), "你好")
	if err != nil {
		t.Fatal(err)
	}
	if r.Text != "你好！我是助手。" || r.StopReason != llm.StopEndTurn || streamed.String() != r.Text {
		t.Fatalf("%+v streamed=%q", r, streamed.String())
	}
	if _, err := a.Send(context.Background(), "你叫什么"); err != nil {
		t.Fatal(err)
	}
	if len(a.Messages) != 4 || a.Messages[0].Role != llm.User || a.Messages[1].Role != llm.Assistant || a.Messages[3].Text() != "我叫小 A。" {
		t.Fatalf("历史: %+v", a.Messages)
	}

	// 模型没有记忆：第二次请求必须带上第一轮的全部内容。
	reqs := s.Requests()
	if len(reqs) != 2 || len(reqs[0].Messages) != 1 || len(reqs[1].Messages) != 3 {
		t.Fatalf("请求里的历史长度不对: %d %d", len(reqs[0].Messages), len(reqs[1].Messages))
	}
	if reqs[1].Messages[1].Text() != "你好！我是助手。" || reqs[1].Messages[2].Text() != "你叫什么" {
		t.Fatalf("第二次请求: %+v", reqs[1].Messages)
	}
	if reqs[0].Model != "claude-test" || reqs[0].MaxTokens != DefaultMaxTokens || reqs[0].System[0].Text != "你是助手" {
		t.Fatalf("第一次请求: %+v", reqs[0])
	}
	if a.Usage.OutputTokens == 0 || a.Usage.InputTokens == 0 {
		t.Fatalf("用量没有累加: %+v", a.Usage)
	}
}

func TestFailedTurnRollsBackHistory(t *testing.T) {
	a, s := newAgent(llm.Say("第一轮"), llm.Step{Err: errors.New("网络断了")}, llm.Say("重试成功"))
	if _, err := a.Send(context.Background(), "一"); err != nil {
		t.Fatal(err)
	}
	if _, err := a.Send(context.Background(), "二"); err == nil {
		t.Fatal("应该返回错误")
	}
	if len(a.Messages) != 2 {
		t.Fatalf("失败的一轮应该整体回滚，历史还有 %d 条: %+v", len(a.Messages), a.Messages)
	}
	// 重试同一句话：请求里不该有重复的用户消息。
	if _, err := a.Send(context.Background(), "二"); err != nil {
		t.Fatal(err)
	}
	last := s.Requests()[2]
	if len(last.Messages) != 3 || last.Messages[2].Text() != "二" {
		t.Fatalf("重试的请求: %+v", last.Messages)
	}
}

func TestSendWithoutProvider(t *testing.T) {
	if _, err := (&Agent{}).Send(context.Background(), "x"); err == nil {
		t.Fatal("没有 Provider 应该报错")
	}
}
```

**第 3 步：运行。**

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./llm ./agent -v -count=1 -run 'Script|Send|Failed'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestScriptStreamsTextInChunks
--- PASS: TestScriptStreamsTextInChunks (0.00s)
=== RUN   TestScriptToolCalls
--- PASS: TestScriptToolCalls (0.00s)
=== RUN   TestScriptRecordsDeepCopies
--- PASS: TestScriptRecordsDeepCopies (0.00s)
=== RUN   TestScriptExhaustedErrorsAndWait
--- PASS: TestScriptExhaustedErrorsAndWait (0.05s)
PASS
ok  	example.com/miniagent/llm	0.057s
=== RUN   TestSendAppendsHistoryAndStreams
--- PASS: TestSendAppendsHistoryAndStreams (0.00s)
=== RUN   TestFailedTurnRollsBackHistory
--- PASS: TestFailedTurnRollsBackHistory (0.00s)
=== RUN   TestSendWithoutProvider
--- PASS: TestSendWithoutProvider (0.00s)
PASS
ok  	example.com/miniagent/agent	0.007s
```

运行：

```bash
go test ./... -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniagent/agent	0.009s
ok  	example.com/miniagent/llm	0.119s
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 记录请求时只存引用，不深拷贝 | 历史切片后续会被修改，测试看到的是“修改之后”而不是“发出请求那一刻”的内容 |
| 一轮对话中途失败，历史里留下没有回答的用户消息 | 用户重试再追加就变成连续两条用户消息，API 报 400；失败必须回滚到这一轮之前 |
| 在 Agent 里直接 `fmt.Print` 输出 | 无法测试、无法换 UI；用 `OnText` 回调，Agent 只管逻辑 |
| 剧本用完了还继续调用 | 要返回明确的“剧本耗尽”错误，而不是 panic 或空回答，否则测试定位困难 |

## 思考题

1. （原理）“记录请求要深拷贝”不做会出什么错？怎么写一个测试证明？
2. （变形）如果要模拟“第二次调用失败”，剧本应该怎么表达？
3. （场景）你想测“模型先读文件，再改文件”的流程，剧本怎么写？
4. （设计）为什么“历史属于 Agent、每次重发完整历史”而不是让服务端记住？

## 艾宾浩斯复习区

**次日**：解释为什么要先写假模型，再写 Agent；它记录的请求对测试有什么价值。

**第 4 天**：口述“一轮对话是原子的”具体指什么，以及失败时回滚到哪里。

- 答案要点（先自己做，再看答案）
    1. 测试里先 `Send` 一次再 `Send` 一次，断言第一次记录的请求只有 1 条消息；如果只存引用，它会变成 3 条。
    2. 剧本的每一步可以是“一段回答”或“一个错误”；Agent 失败后检查历史是否回滚、Provider 是否收到预期次数的请求。
    3. 第 1 步返回一个 `tool_use`（read_file），第 2 步返回 `tool_use`（edit_file），第 3 步返回文本；然后断言工具实际被执行、请求里带了对应的 `tool_result`。
    4. 模型 API 是无状态的，没有会话；“记忆”就是你每次重发的数组。这也是后面压缩、持久化、恢复都围绕 `Messages` 展开的原因。

> ⚠️
>
> **需核对**：本课不涉及真实 API。`Script` 是教学用的测试替身，不是生产组件。
>
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 Anthropic API 的字段、模型名、窗口大小、缓存规则以官方文档为准，来源链接未逐条在线核对。

---

上一篇：[A.3 Anthropic 客户端：请求、错误分类与重试](A.3-Anthropic-%E5%AE%A2%E6%88%B7%E7%AB%AF%EF%BC%9A%E8%AF%B7%E6%B1%82%E3%80%81%E9%94%99%E8%AF%AF%E5%88%86%E7%B1%BB%E4%B8%8E%E9%87%8D%E8%AF%95.md)　｜　下一篇：[A.5 工具系统与 read_file：Agent 循环真正转起来](A.5-%E5%B7%A5%E5%85%B7%E7%B3%BB%E7%BB%9F%E4%B8%8E-read_file%EF%BC%9AAgent-%E5%BE%AA%E7%8E%AF%E7%9C%9F%E6%AD%A3%E8%BD%AC%E8%B5%B7%E6%9D%A5.md)
