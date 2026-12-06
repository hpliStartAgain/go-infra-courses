# A.14 摘要压缩：让长任务不会死在上下文窗口上

> 必修 ｜ 建议 150 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 A · P0 必修｜预计 150 分钟｜前置：A.13｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

压缩的**昂贵层**：让模型把早先的对话写成摘要，用摘要替换旧消息。必须同时做对四件事：**何时压缩**（太早丢细节，太晚请求失败）、**压哪一段**（近期原样保留）、**边界不切坏工具配对**、**压缩失败不能让会话死掉**。还要有被动防线：API 以“超出上下文”拒绝时压缩一次并重试，只重试一次，并配熔断。

## 为什么要有这一课（和你的工作的联系）

长任务死在上下文窗口上，是 coding agent 最典型的线上故障。这一课的“性质测试”思路（对大量不同的切点都验证不变量）可以直接用到你的任何边界逻辑：分页、分片、日志切割。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `14-a14`。

**这一课做什么。** 微压缩（A.13）清掉了过期的工具输出，但对话本身——用户的要求、模型的决定、做过的修改——还在涨。上下文终归会满。这一课做第二层压缩：**让模型把早先的对话写成一份摘要，用摘要替换那些旧消息。** 这是 coding agent 里最考验工程功底的一块，因为它必须同时做对四件事：

1. **何时压缩**：太早浪费（还有很多空间就把细节丢了），太晚会失败（请求直接超限）；
2. **压缩哪一段**：近期的消息原样保留（模型正在用），只压缩更早的部分；
3. **边界不能切坏工具调用配对**：A.5 的铁律又来了——保留下来的那段历史的开头，不能是一条引用了"已被压缩掉的 tool_use"的工具结果，否则 API 报 400，会话彻底坏掉；
4. **压缩这个动作本身不能失败于上下文超限**：此时历史正好快满了，把整个历史发给模型让它总结——这个请求本身就可能超出窗口！

**关于这四点的做法：**

**① 何时：** 三道防线。

- 每次调用模型之前，估算上下文用量。先微压缩（免费）；仍然 ≥ `ContextLimit`（窗口 − 输出预留 − 缓冲，A.12）才做摘要压缩；
- 用户随时可以手动 `/compact [重点说明]`；
- **被动防线**：万一估算偏小，请求还是被 API 以"超出上下文"拒绝了，就压缩一次再重试这次调用。这一道是必须的——估算永远有误差，不能把正确性押在估算准不准上。

**② 压缩哪一段：** 从后往前累计，保留约 `KeepTokens`（默认 2 万）的近期消息，更早的做摘要。

**③ 合法的边界：** 保留段的第一条消息必须是**助手消息**（它引用的 `tool_use` 和对应的结果都在保留段里），或者是**不含 `tool_result` 的用户消息**。除此之外的位置都不能切。切完之后历史的开头必须是用户消息（API 的要求），所以：保留段以助手消息开头时，前面放一条"摘要"用户消息；以用户消息开头时，把摘要作为第一个内容块并进去。两种情况下角色都严格交替。

**④ 压缩请求自己不能超限：** 不把原始历史直接发过去，而是**转成纯文本记录**发送：每个工具结果截断到 1500 字节（摘要不需要 10 万字节的文件内容）；记录总量再受预算限制，放不下就丢掉最旧的几条并注明；如果 API 还是说超限，预算减半再试，最多 3 次。把工具调用转成文本还有一个好处：摘要请求不需要带 `tools` 定义。

**两个"别让它失控"的保护：**

- 自动压缩失败时**不中断用户的任务**，只提示一下，继续发原请求（那时往往还没到真正的窗口上限）；
- **断路器**：连续失败 3 次就不再自动尝试。否则一个持续出错的压缩（比如服务端问题）会让每一轮都白白多花一次失败的调用。

**第 1 步：配置与 Agent 的通知通道。** 压缩发生在循环中间，需要一个通知用户的出口（`OnNotice`），REPL 把它接到终端上。

**修改 `agent/compact.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	// MicroMinTokens 小于这么多 token 的工具结果不清理，0 表示 100。
	MicroMinTokens int
}
```

新：

```go
	// MicroMinTokens 小于这么多 token 的工具结果不清理，0 表示 100。
	MicroMinTokens int
	// KeepTokens 是摘要压缩时原样保留的近期消息大小（token），0 表示 20000。
	KeepTokens int
	// SummaryMaxTokens 是摘要最多生成多少 token，0 表示 4096。
	SummaryMaxTokens int
}

// maxCompactFailures 是断路器的阈值：连续失败这么多次之后不再自动压缩。
const maxCompactFailures = 3
```

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
// Compact 配置上下文压缩。
Compact CompactConfig
```

新：

```go
// Compact 配置上下文压缩。
Compact CompactConfig
// OnNotice 在发生了值得告诉用户的事情时调用（比如上下文被自动压缩了）。
OnNotice func(msg string)

compactFailures int // 连续自动压缩失败的次数（断路器）
```

**第 2 步：压缩本体。** 先写不依赖模型的部分——找边界、生成文字记录——这些可以单独测，也是最容易出 bug 的地方。

**新建 `agent/summary.go`**

```go
package agent

import (
	"context"
	"errors"
	"fmt"
	"slices"
	"strings"

	"example.com/miniagent/llm"
)

// ErrNothingToCompact 表示历史太短，没有可以压缩的部分。
var ErrNothingToCompact = errors.New("agent: 没有可以压缩的内容")

const (
	// minCompactHead：要被摘要替换的部分小于这么多 token 就不压缩——摘要本身都比它大，越压越长。
	minCompactHead = 1000

	summaryHeader    = "[以下是此前对话的摘要。上下文快满了，所以早先的对话被压缩成了这份摘要；请基于它继续工作。需要细节时重新读文件或重新执行命令。]\n\n"
	transcriptResult = 1500 // 记录里每个工具结果最多保留多少字节
)

// SummarizerSystem 是摘要请求的系统提示词。
const SummarizerSystem = "你负责压缩一段「用户与编程助手」的对话记录。你的输出会代替这段对话，让另一个模型能无缝接着干活。不要调用工具，不要回答记录里的问题，只输出摘要。"

const summaryInstructions = `请为下面的对话记录写一份摘要，按编号分节：
1. 用户的目标，以及所有明确的要求、偏好和约束（关键措辞保留原话）
2. 已完成的工作：改了哪些文件，做了什么决定，为什么
3. 重要的发现：代码结构、约定、构建和测试命令、踩过的坑
4. 当前状态和遇到的问题：失败的测试、错误信息（保留关键原文）
5. 还没完成的事，以及接下来的步骤
6. 后面继续工作必须知道的其他细节：文件路径、函数名、命令
写得精炼，但不要丢掉会让后续工作出错的信息。`

// validBoundary 判断能否把历史从第 i 条消息切开（msgs[i:] 作为保留段的开头）。
// 助手消息可以：它的 tool_use 和对应结果都在保留段里。用户消息只有不含 tool_result 时可以：
// 否则它引用的 tool_use 在被压缩掉的部分里，会让配对失效。
func validBoundary(msgs []llm.Message, i int) bool {
	if i <= 0 || i >= len(msgs) {
		return false
	}
	if msgs[i].Role == llm.Assistant {
		return true
	}
	for _, b := range msgs[i].Content {
		if b.Type == llm.TypeToolResult {
			return false
		}
	}
	return true
}

// splitPoint 选出保留段的起点：在不超过 keepTokens 的前提下尽量多保留，并且必须是合法边界。
// 近期消息放不下预算时，宁可多保留一些，也不切在非法的位置。返回 -1 表示无处可切。
func splitPoint(msgs []llm.Message, keepTokens int) int {
	best, acc := -1, 0
	for i := len(msgs) - 1; i >= 1; i-- {
		acc += EstimateMessage(msgs[i])
		if validBoundary(msgs, i) && (best == -1 || acc <= keepTokens) {
			best = i
		}
		if acc > keepTokens && best != -1 {
			break
		}
	}
	return best
}

// buildTranscript 把一段历史转成纯文本记录。工具结果截断到 resultCap 字节；
// 总量超过 budget（token 估算）时丢掉最旧的几条消息并注明。
func buildTranscript(msgs []llm.Message, resultCap, budget int) string {
	parts := make([]string, len(msgs))
	total := 0
	for i, m := range msgs {
		who := "用户"
		if m.Role == llm.Assistant {
			who = "助手"
		}
		var sb strings.Builder
		for _, b := range m.Content {
			switch b.Type {
			case llm.TypeText:
				fmt.Fprintf(&sb, "%s: %s\n", who, b.Text)
			case llm.TypeToolUse:
				fmt.Fprintf(&sb, "助手调用工具 %s: %s\n", b.Name, Truncate(string(b.Input), 500))
			case llm.TypeToolResult:
				label := "工具结果"
				if b.IsError {
					label = "工具结果（出错）"
				}
				fmt.Fprintf(&sb, "%s: %s\n", label, Truncate(b.Content, resultCap))
			}
		}
		parts[i] = sb.String()
		total += EstimateTokens(parts[i])
	}
	dropped := 0
	for total > budget && len(parts)-dropped > 1 { // 至少留一条
		total -= EstimateTokens(parts[dropped])
		dropped++
	}
	text := strings.Join(parts[dropped:], "")
	if dropped > 0 {
		text = fmt.Sprintf("（更早的 %d 条消息太长，没有放进这份记录）\n", dropped) + text
	}
	return text
}

// isContextExceeded 判断错误是不是“请求超出了上下文窗口”。
// 具体的报错文案以官方文档为准（需核对）；这里同时认状态码、类型和常见的关键词。
func isContextExceeded(err error) bool {
	var ae *llm.APIError
	if !errors.As(err, &ae) || ae.Status != 400 {
		return false
	}
	m := strings.ToLower(ae.Message)
	return strings.Contains(m, "prompt is too long") || (strings.Contains(m, "context") && (strings.Contains(m, "exceed") || strings.Contains(m, "too long")))
}

// summarize 让模型把 head 写成摘要。请求本身如果超限，把记录预算减半重试，最多 3 次。
func (a *Agent) summarize(ctx context.Context, head []llm.Message, focus string) (string, error) {
	maxTokens := orDefault(a.Compact.SummaryMaxTokens, 4096)
	instr := summaryInstructions
	if focus != "" {
		instr += "\n特别注意保留与下面这些内容有关的信息：" + focus
	}
	budget := max(4000, a.ContextWindowSize()-maxTokens-AutoCompactBuffer-EstimateTokens(instr))
	var lastErr error
	for attempt := 0; attempt < 3; attempt++ {
		req := llm.Request{
			Model: a.Model, MaxTokens: maxTokens,
			System:   []llm.SystemBlock{llm.SystemText(SummarizerSystem)},
			Messages: []llm.Message{llm.UserText(instr + "\n\n<对话记录>\n" + buildTranscript(head, transcriptResult, budget) + "</对话记录>")},
		}
		resp, err := a.Provider.Stream(ctx, req, llm.Handler{})
		switch {
		case err == nil && resp.StopReason != llm.StopContextWindow:
			a.account(resp.Usage)
			s := strings.TrimSpace(resp.Message.Text())
			if s == "" {
				return "", errors.New("模型返回的摘要是空的")
			}
			return s, nil
		case err == nil:
			lastErr = errors.New("摘要生成到一半窗口就满了")
		case isContextExceeded(err):
			lastErr = err
		default:
			return "", err
		}
		budget /= 2
	}
	return "", fmt.Errorf("摘要请求一直超出上下文窗口: %w", lastErr)
}

// CompactResult 描述一次压缩的结果。
type CompactResult struct {
	Before, After int // 压缩前后的上下文大小（token）
	Replaced      int // 被摘要替换掉的消息条数
	Summary       string
}

// CompactHistory 把较早的历史压缩成摘要，近期的消息原样保留。focus 是用户希望重点保留的内容（可以为空）。
// 压缩是原子的：摘要生成失败时历史保持原样。
func (a *Agent) CompactHistory(ctx context.Context, focus string) (CompactResult, error) {
	msgs := a.Messages
	b := splitPoint(msgs, orDefault(a.Compact.KeepTokens, 20_000))
	if b < 0 || EstimateMessages(msgs[:b]) < minCompactHead {
		return CompactResult{}, ErrNothingToCompact
	}
	before := a.ContextTokens()
	summary, err := a.summarize(ctx, msgs[:b], focus)
	if err != nil {
		return CompactResult{}, err
	}

	head := llm.Block{Type: llm.TypeText, Text: summaryHeader + summary}
	tail := slices.Clone(msgs[b:])
	var out []llm.Message
	if tail[0].Role == llm.User { // 摘要并进第一条用户消息，保证角色交替
		first := tail[0]
		first.Content = append([]llm.Block{head}, first.Content...)
		out = append([]llm.Message{first}, tail[1:]...)
	} else {
		out = append([]llm.Message{{Role: llm.User, Content: []llm.Block{head}}}, tail...)
	}

	a.Messages = out
	if a.Journal != nil { // 日志是追加式的：旧记录还在文件里，但重放的结果就是压缩后的状态
		a.Journal.Reset()
		for i, m := range out {
			a.Journal.Set(i, m)
		}
	}
	a.ResetMeter()
	a.compactFailures = 0
	return CompactResult{Before: before, After: a.ContextTokens(), Replaced: b, Summary: summary}, nil
}

// notice 通知用户。
func (a *Agent) notice(format string, args ...any) {
	if a.OnNotice != nil {
		a.OnNotice(fmt.Sprintf(format, args...))
	}
}
```

**第 3 步：把压缩接进循环。** 三处改动：

1. `compactIfNeeded` 升级：微压缩之后如果还超限，做摘要压缩；返回"是否压缩了"。压缩之后历史变了，`Send` 里的检查点 `cp`（它记录的是旧的长度）作废，必须重新取，否则之后的回滚会把历史截到错误的位置；
2. 压缩期间用户按 Ctrl-C：和模型流被中断一样处理——保留用户的提问，补一条中断标记；
3. 被动防线：模型调用被 API 以"超出上下文"拒绝时，压缩一次并重试，**只重试一次**，防止死循环。

**修改 `agent/compact.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
// compactIfNeeded 在每次调用模型之前检查上下文大小，必要时压缩。
func (a *Agent) compactIfNeeded(ctx context.Context) error {
	c := a.Compact
	limit := a.ContextLimit()
	if c.Disabled || limit <= 0 {
		return nil
	}
	if a.ContextTokens()*100 >= limit*orDefault(c.MicroTrigger, 60) {
		a.Microcompact(orDefault(c.MicroKeep, 6), orDefault(c.MicroMinTokens, 100))
	}
	return nil
}
```

新：

```go
// compactIfNeeded 在每次调用模型之前检查上下文大小，必要时压缩。返回历史是否被摘要压缩改写了。
// 压缩失败不会中断任务：提示一下，继续发原请求。连续失败 maxCompactFailures 次后不再自动尝试（断路器）。
func (a *Agent) compactIfNeeded(ctx context.Context) (bool, error) {
	c := a.Compact
	limit := a.ContextLimit()
	if c.Disabled || limit <= 0 {
		return false, nil
	}
	if a.ContextTokens()*100 < limit*orDefault(c.MicroTrigger, 60) {
		return false, nil
	}
	a.Microcompact(orDefault(c.MicroKeep, 6), orDefault(c.MicroMinTokens, 100)) // 先试免费的
	if a.ContextTokens() < limit || a.compactFailures >= maxCompactFailures {
		return false, nil
	}
	res, err := a.CompactHistory(ctx, "")
	switch {
	case err == nil:
		a.notice("上下文已自动压缩: 约 %s → %s token（%d 条旧消息被摘要替换）", commas(res.Before), commas(res.After), res.Replaced)
		return true, nil
	case ctx.Err() != nil:
		return false, ctx.Err()
	case errors.Is(err, ErrNothingToCompact):
		return false, nil
	}
	a.compactFailures++
	if a.compactFailures >= maxCompactFailures {
		a.notice("自动压缩连续失败 %d 次，已暂停自动压缩（最近一次: %v）。可以用 /compact 重试，或 /clear 开始新对话", a.compactFailures, err)
	} else {
		a.notice("自动压缩失败（第 %d 次）: %v", a.compactFailures, err)
	}
	return false, nil
}
```

**修改 `agent/compact.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
import (
	"context"
	"fmt"
```

新：

```go
import (
	"context"
	"errors"
	"fmt"
```

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
if err := a.compactIfNeeded(ctx); err != nil {
	a.restore(cp)
	return Result{}, err
}
```

新：

```go
compacted, err := a.compactIfNeeded(ctx)
if err != nil { // 压缩期间用户中断了
	a.interrupted("")
	return Result{}, err
}
if compacted {
	cp = a.checkpoint() // 历史被改写了，旧的检查点（记录的是旧长度）作废
}
```

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
var last llm.Response
for turn := 0; ; turn++ {
```

新：

```go
var last llm.Response
reactive := false // 是否已经做过一次“被 API 拒绝后的被动压缩”
for turn := 0; ; turn++ {
```

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
a.restore(cp) // 其他错误（网络等）：只退回这一次调用；之前完成的步骤（可能已经改了文件）要保留
return Result{}, err
```

新：

```go
if !reactive && isContextExceeded(err) {
	// 请求被 API 以“超出上下文”拒绝（估算偏小，或者窗口配置得太大）：压缩一次，然后重试这次调用。
	reactive = true
	if _, cerr := a.CompactHistory(ctx, ""); cerr == nil {
		a.notice("请求超出了上下文窗口，已压缩历史并重试")
		cp = a.checkpoint()
		continue
	}
}
a.restore(cp) // 其他错误（网络等）：只退回这一次调用；之前完成的步骤（可能已经改了文件）要保留
return Result{}, err
```

**第 4 步：REPL：`/compact` 与通知。** `/compact` 是一次可能耗时十几秒的模型调用，用户必须能 Ctrl-C。A.9 里 `Turn` 已经有"派生 ctx + 监听中断"的逻辑，这里把它抽成一个通用的 `interruptible`，`Turn` 和 `/compact` 共用。

**修改 `agent/repl.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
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
```

新：

```go
err := r.interruptible(ctx, func(tctx context.Context) error {
	_, err := r.Agent.Send(tctx, text)
	return err
})
r.out.ensureNL()
```

**修改 `agent/repl.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
a.OnText = func(s string) { fmt.Fprint(r.out, s) }
```

新：

```go
a.OnText = func(s string) { fmt.Fprint(r.out, s) }
a.OnNotice = func(msg string) {
	r.out.ensureNL()
	fmt.Fprintf(r.out, "（%s）\n", msg)
}
```

**修改 `agent/repl.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
for _, c := range append(append(builtinCommands(), sessionCommands()...), contextCommands()...) {
```

新：

```go
for _, c := range append(append(append(builtinCommands(), sessionCommands()...), contextCommands()...), compactCommands()...) {
```

**新建 `agent/repl_compact.go`**

```go
package agent

import (
	"context"
	"errors"
)

// interruptible 运行 fn；用户按 Ctrl-C 时取消传给它的 ctx。
func (r *REPL) interruptible(ctx context.Context, fn func(context.Context) error) error {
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
	return fn(tctx)
}

func compactCommands() []Command {
	return []Command{
		{"compact", "把早先的对话压缩成摘要: /compact [希望重点保留的内容]", func(ctx context.Context, r *REPL, args string) error {
			var res CompactResult
			err := r.interruptible(ctx, func(tctx context.Context) (err error) {
				r.Printf("正在压缩……\n")
				res, err = r.Agent.CompactHistory(tctx, args)
				return err
			})
			switch {
			case errors.Is(err, ErrNothingToCompact):
				r.Printf("历史太短，没有可以压缩的内容\n")
			case errors.Is(err, context.Canceled):
				r.Printf("（已中断，历史没有变化）\n")
			case err != nil:
				return err
			default:
				r.Printf("已压缩: 约 %s → %s token（%d 条旧消息被摘要替换）\n", commas(res.Before), commas(res.After), res.Replaced)
			}
			return nil
		}},
	}
}
```

**第 5 步：测试。** 最重要的一组是"性质测试"：造几种形状完全不同的历史（长工具链、多轮用户对话、混合），对一大堆不同的 `KeepTokens` 都做一遍压缩，要求**无论切在哪里**，结果都满足 ① 配对合法 ② 角色严格交替 ③ 开头是用户消息 ④ 保留段的消息原封不动。边界逻辑的 bug 几乎都能被这类测试抓到。

**新建 `agent/summary_test.go`**

```go
package agent

import (
	"context"
	"errors"
	"fmt"
	"strings"
	"testing"

	"example.com/miniagent/llm"
)

func toolRound(i int, result string) []llm.Message {
	id := fmt.Sprintf("r%d", i)
	return []llm.Message{
		{Role: llm.Assistant, Content: []llm.Block{{Type: llm.TypeToolUse, ID: id, Name: "read_file", Input: []byte(fmt.Sprintf(`{"path":"f%d.txt"}`, i))}}},
		{Role: llm.User, Content: []llm.Block{llm.ToolResult(id, result, false)}},
	}
}

// conversation 造几种形状的历史。
func conversation(shape string) []llm.Message {
	var m []llm.Message
	switch shape {
	case "长工具链": // 一个任务里连续很多步
		m = append(m, llm.UserText("修复所有的 bug"))
		for i := 1; i <= 12; i++ {
			m = append(m, toolRound(i, bigResult(300))...)
		}
		m = append(m, llm.AssistantText("修好了"))
	case "多轮对话": // 很多个来回，没有工具
		for i := 1; i <= 10; i++ {
			m = append(m, llm.UserText(fmt.Sprintf("问题 %d: %s", i, bigResult(300))), llm.AssistantText(fmt.Sprintf("回答 %d: %s", i, bigResult(300))))
		}
	case "混合": // 每一轮对话里都有工具调用，还有并行调用
		for i := 1; i <= 5; i++ {
			m = append(m, llm.UserText(fmt.Sprintf("任务 %d", i)))
			m = append(m, toolRound(i*10, bigResult(200))...)
			m = append(m, llm.Message{Role: llm.Assistant, Content: []llm.Block{
				{Type: llm.TypeToolUse, ID: fmt.Sprintf("pa%d", i), Name: "grep", Input: []byte(`{}`)},
				{Type: llm.TypeToolUse, ID: fmt.Sprintf("pb%d", i), Name: "glob", Input: []byte(`{}`)},
			}}, llm.Message{Role: llm.User, Content: []llm.Block{
				llm.ToolResult(fmt.Sprintf("pb%d", i), bigResult(200), false),
				llm.ToolResult(fmt.Sprintf("pa%d", i), bigResult(200), false),
			}})
			m = append(m, llm.AssistantText(fmt.Sprintf("任务 %d 完成", i)))
		}
	case "刚中断": // 最后一条是用户的工具结果（上一轮被打断了）
		m = append(m, llm.UserText("跑测试"))
		m = append(m, toolRound(1, bigResult(600))...)
		m = append(m, toolRound(2, bigResult(600))...)
	}
	return m
}

func TestCompactBoundaryNeverBreaksPairingOrAlternation(t *testing.T) {
	for _, shape := range []string{"长工具链", "多轮对话", "混合", "刚中断"} {
		for _, keep := range []int{1, 100, 500, 1500, 3000, 6000, 1_000_000} {
			a, _ := newAgent(llm.Say("这是摘要。"))
			a.Messages = conversation(shape)
			orig := llm.CloneMessages(a.Messages)
			a.Compact.KeepTokens = keep
			res, err := a.CompactHistory(context.Background(), "")
			if errors.Is(err, ErrNothingToCompact) {
				// 只有在“无处可切”或者“被替换的部分太小，不值得压缩”时才允许。
				if b := splitPoint(orig, keep); b >= 0 && EstimateMessages(orig[:b]) >= minCompactHead {
					t.Errorf("%s keep=%d: 明明可以压缩（切点 %d）", shape, keep, b)
				}
				continue
			}
			if err != nil {
				t.Fatalf("%s keep=%d: %v", shape, keep, err)
			}
			msgs := a.Messages
			if err := llm.CheckPairing(msgs); err != nil {
				t.Fatalf("%s keep=%d: 压缩后配对不合法: %v", shape, keep, err)
			}
			if msgs[0].Role != llm.User || !strings.HasPrefix(msgs[0].Content[0].Text, summaryHeader) {
				t.Fatalf("%s keep=%d: 开头应该是带摘要的用户消息", shape, keep)
			}
			for i := 1; i < len(msgs); i++ {
				if msgs[i].Role == msgs[i-1].Role {
					t.Fatalf("%s keep=%d: 第 %d 条起角色没有交替", shape, keep, i)
				}
			}
			// 保留段原封不动（第一条如果是用户消息，只是前面多了摘要块）。
			kept := msgs[len(msgs)-(len(orig)-res.Replaced):]
			for i, m := range kept {
				want := orig[res.Replaced+i]
				if i == 0 && want.Role == llm.User {
					m.Content = m.Content[1:]
				}
				if jsonOf(m) != jsonOf(want) {
					t.Fatalf("%s keep=%d: 保留段第 %d 条被改动", shape, keep, i)
				}
			}
			if res.Replaced < 1 || res.After >= res.Before || EstimateMessages(orig[:res.Replaced]) < minCompactHead {
				t.Fatalf("%s keep=%d: %+v", shape, keep, res)
			}
		}
	}
}

func TestSplitPoint(t *testing.T) {
	msgs := conversation("长工具链") // [u, (a,r)×12, a]，共 26 条
	// 预算够保留约 3 步（一步 = 一次调用 + 一个结果）：起点必须是助手消息。
	pair := EstimateMessage(msgs[1]) + EstimateMessage(msgs[2])
	i := splitPoint(msgs, 3*pair)
	if i < 0 || msgs[i].Role != llm.Assistant {
		t.Fatalf("起点 %d 不合法", i)
	}
	if len(msgs)-i > 9 || len(msgs)-i < 5 {
		t.Fatalf("预算约 3 步，应该保留 2~3 步加最后一条（5~7 条），实际保留 %d 条", len(msgs)-i)
	}
	if splitPoint(msgs[:1], 1000) != -1 || splitPoint(nil, 1000) != -1 {
		t.Fatal("只有一条消息时无处可切")
	}
	if validBoundary(msgs, 2) { // 第 2 条是用户的 tool_result
		t.Fatal("以 tool_result 开头的位置不能切")
	}
	if !validBoundary(msgs, 1) || validBoundary(msgs, 0) || validBoundary(msgs, len(msgs)) {
		t.Fatal("助手消息可以切；第 0 条和越界不行")
	}
}

func TestSummaryRequest(t *testing.T) {
	a, s := newAgent(llm.Step{Text: "1. 目标……", Usage: &llm.Usage{InputTokens: 700, OutputTokens: 30}})
	a.Tools = NewRegistry(ReadFileTool(newFiles(t, nil)))
	a.System = []llm.SystemBlock{llm.SystemText("主系统提示词")}
	a.Messages = readHistory(8) // 每个工具结果约 4000 字节
	a.Compact.KeepTokens = 100
	if _, err := a.CompactHistory(context.Background(), "文件名和报错原文"); err != nil {
		t.Fatal(err)
	}
	req := s.Requests()[0]
	if len(req.Tools) != 0 || len(req.Messages) != 1 || len(req.System) != 1 || req.System[0].Text != SummarizerSystem {
		t.Fatalf("摘要请求用独立的系统提示词，不带工具，只有一条用户消息: %+v", req)
	}
	text := req.Messages[0].Text()
	for _, want := range []string{"把这些文件都看一遍", "助手调用工具 read_file", "f1.txt", "工具结果:", "已截断", "特别注意保留与下面这些内容有关的信息：文件名和报错原文", "<对话记录>"} {
		if !strings.Contains(text, want) {
			t.Errorf("摘要请求缺少 %q", want)
		}
	}
	if strings.Contains(text, bigResult(1000)) {
		t.Error("工具结果应该被截断，而不是整个放进去")
	}
	if a.Usage.InputTokens != 700 {
		t.Error("摘要调用的用量也要计入")
	}
}

func TestCompactHistoryIsAtomicAndJournaled(t *testing.T) {
	st := newStore(t)
	sess, _ := st.Create("m")
	a, _ := newAgent(llm.Step{Err: errors.New("服务不可用")}, llm.Say("摘要"))
	a.Journal = sess
	a.Messages = conversation("多轮对话")
	for i, m := range a.Messages {
		sess.Set(i, m)
	}
	a.Compact.KeepTokens = 800
	before := jsonOf(a.Messages)
	if _, err := a.CompactHistory(context.Background(), ""); err == nil {
		t.Fatal("应该失败")
	}
	if jsonOf(a.Messages) != before {
		t.Fatal("摘要失败时历史必须保持原样")
	}
	res, err := a.CompactHistory(context.Background(), "")
	if err != nil {
		t.Fatal(err)
	}
	if len(a.Messages) >= 20 || res.Replaced < 10 {
		t.Fatalf("%d 条 %+v", len(a.Messages), res)
	}
	// 日志重放出来的就是压缩之后的状态。
	reload(t, st, sess, a.Messages)
}

func TestAutoCompactionInsideSend(t *testing.T) {
	var notices []string
	a, s := newAgent(llm.Say("这是摘要。"), llm.Say("好的，继续。"))
	a.OnNotice = func(m string) { notices = append(notices, m) }
	a.Messages = conversation("多轮对话")           // 约 6000 token，全是文本，微压缩帮不上忙
	a.MaxTokens, a.ContextWindow = 1000, 18_000 // 阈值 = 18000-1000-13000 = 4000
	a.Compact.KeepTokens = 1200
	r, err := a.Send(context.Background(), "继续刚才的工作")
	if err != nil || r.Text != "好的，继续。" {
		t.Fatalf("%v %+v", err, r)
	}
	reqs := s.Requests()
	if len(reqs) != 2 || reqs[0].System[0].Text != SummarizerSystem {
		t.Fatalf("应该先发摘要请求，再发主请求: %d", len(reqs))
	}
	main := reqs[1].Messages
	if !strings.HasPrefix(main[0].Content[0].Text, summaryHeader+"这是摘要。") {
		t.Fatalf("主请求应该以摘要开头: %q", main[0].Content[0].Text)
	}
	if main[len(main)-1].Text() != "继续刚才的工作" || len(main) >= 12 {
		t.Fatalf("用户刚发的消息必须在保留段里: %d 条", len(main))
	}
	if len(notices) != 1 || !strings.Contains(notices[0], "已自动压缩") {
		t.Fatalf("%v", notices)
	}
	mustValid(t, a)
	// 发送失败之后的回滚，用的是压缩之后的检查点，不会把历史截坏。
	a.Provider = llm.NewScript(llm.Step{Err: errors.New("断网")})
	before := len(a.Messages)
	_, _ = a.Send(context.Background(), "再来")
	if len(a.Messages) != before {
		t.Fatalf("回滚后应该是 %d 条，实际 %d", before, len(a.Messages))
	}
	mustValid(t, a)
}

var errTooLong = &llm.APIError{Status: 400, Type: "invalid_request_error", Message: "prompt is too long: 250000 tokens > 200000 maximum"}

func TestReactiveCompactionWhenAPIRejectsTheRequest(t *testing.T) {
	a, s := newAgent(
		llm.Step{Err: errTooLong}, // 主请求被拒绝（我们的估算以为还有空间）
		llm.Say("摘要"),
		llm.Say("重试成功"),
	)
	var notices []string
	a.OnNotice = func(m string) { notices = append(notices, m) }
	a.Messages = conversation("多轮对话") // 窗口是默认的 20 万：主动压缩不会触发
	a.Compact.KeepTokens = 1200
	r, err := a.Send(context.Background(), "继续")
	if err != nil || r.Text != "重试成功" {
		t.Fatalf("%v %+v", err, r)
	}
	if n := len(s.Requests()); n != 3 {
		t.Fatalf("主请求、摘要、重试，共 3 次: %d", n)
	}
	if len(notices) != 1 || !strings.Contains(notices[0], "重试") {
		t.Fatalf("%v", notices)
	}
	mustValid(t, a)

	// 只重试一次：压缩之后还是被拒绝，就把错误交给用户，历史保持合法。
	a2, s2 := newAgent(llm.Step{Err: errTooLong}, llm.Say("摘要"), llm.Step{Err: errTooLong})
	a2.Messages = conversation("多轮对话")
	a2.Compact.KeepTokens = 1200
	if _, err := a2.Send(context.Background(), "继续"); !isContextExceeded(err) {
		t.Fatalf("%v", err)
	}
	if len(s2.Requests()) != 3 {
		t.Fatalf("只该重试一次: %d", len(s2.Requests()))
	}
	mustValid(t, a2)
}

func TestSummarizerShrinksItsInputWhenItsOwnRequestIsTooLong(t *testing.T) {
	a, s := newAgent(llm.Step{Err: errTooLong}, llm.Step{Err: errTooLong}, llm.Say("终于成功了"))
	a.Messages = conversation("多轮对话")
	a.ContextWindow = 30_000 // 给记录的预算 = 30000-4096-13000-…≈12000，比对话记录大，减半几次之后才装不下
	a.Compact.KeepTokens = 200
	res, err := a.CompactHistory(context.Background(), "")
	if err != nil || res.Summary != "终于成功了" {
		t.Fatalf("%v %+v", err, res)
	}
	reqs := s.Requests()
	l0, l1, l2 := len(reqs[0].Messages[0].Text()), len(reqs[1].Messages[0].Text()), len(reqs[2].Messages[0].Text())
	if !(l1 < l0 || l2 < l1) || l2 >= l0 {
		t.Fatalf("每次重试记录都应该更短: %d %d %d", l0, l1, l2)
	}
	if !strings.Contains(reqs[2].Messages[0].Text(), "条消息太长，没有放进这份记录") {
		t.Fatal("丢掉旧消息时要注明")
	}
	// 三次都失败：报错，历史不变。
	a2, _ := newAgent(llm.Step{Err: errTooLong}, llm.Step{Err: errTooLong}, llm.Step{Err: errTooLong})
	a2.Messages = conversation("多轮对话")
	a2.ContextWindow = 30_000
	a2.Compact.KeepTokens = 200
	if _, err := a2.CompactHistory(context.Background(), ""); err == nil || !strings.Contains(err.Error(), "一直超出") {
		t.Fatalf("%v", err)
	}
}

func TestCircuitBreakerStopsAutoCompaction(t *testing.T) {
	boom := errors.New("摘要服务挂了")
	a, s := newAgent(
		llm.Step{Err: boom}, llm.Say("回答 1"), // 第 1 次发送：压缩失败，照样继续
		llm.Step{Err: boom}, llm.Say("回答 2"),
		llm.Step{Err: boom}, llm.Say("回答 3"), // 第 3 次失败，断路器打开
		llm.Say("回答 4"), // 第 4 次发送：不再尝试压缩
	)
	var notices []string
	a.OnNotice = func(m string) { notices = append(notices, m) }
	a.Messages = conversation("多轮对话")
	a.MaxTokens, a.ContextWindow = 1000, 18_000
	a.Compact.KeepTokens = 1200
	for i := 1; i <= 4; i++ {
		r, err := a.Send(context.Background(), fmt.Sprintf("消息 %d", i))
		if err != nil || r.Text != fmt.Sprintf("回答 %d", i) {
			t.Fatalf("第 %d 次: %v %+v", i, err, r)
		}
	}
	if n := len(s.Requests()); n != 7 {
		t.Fatalf("前三次各多一次失败的摘要请求，第 4 次没有: %d 次请求", n)
	}
	if len(notices) != 3 || !strings.Contains(notices[2], "已暂停自动压缩") {
		t.Fatalf("%q", notices)
	}
	mustValid(t, a)
}

func TestCancelDuringCompactionKeepsHistoryValid(t *testing.T) {
	a, _ := newAgent(llm.Step{Wait: true})
	a.Messages = conversation("多轮对话")
	a.MaxTokens, a.ContextWindow = 1000, 18_000
	a.Compact.KeepTokens = 1200
	n := len(a.Messages)
	ctx, cancel := context.WithCancel(context.Background())
	go func() { cancel() }()
	if _, err := a.Send(ctx, "继续"); !errors.Is(err, context.Canceled) {
		t.Fatalf("%v", err)
	}
	// 压缩没有发生；用户的提问保留，后面跟着中断标记。
	if len(a.Messages) != n+2 || !strings.Contains(a.Messages[n+1].Text(), "中断") {
		t.Fatalf("%d 条", len(a.Messages))
	}
	mustValid(t, a)
}

func TestBuildTranscript(t *testing.T) {
	msgs := []llm.Message{
		llm.UserText("第一句"),
		{Role: llm.Assistant, Content: []llm.Block{{Type: llm.TypeThinking, Thinking: "不该出现的思考"}, {Type: llm.TypeText, Text: "好"}}},
		llm.UserText(strings.Repeat("长", 5000)),
	}
	full := buildTranscript(msgs, 100, 1_000_000)
	if strings.Contains(full, "不该出现") || !strings.Contains(full, "用户: 第一句\n助手: 好\n用户: ") {
		t.Fatal(full)
	}
	small := buildTranscript(msgs, 100, 100)
	if !strings.Contains(small, "（更早的 2 条消息太长") || strings.Contains(small, "第一句") || !strings.Contains(small, "长长长") {
		t.Fatalf("预算不够时丢最旧的，至少留一条: %q", small[:60])
	}
	if got := buildTranscript([]llm.Message{{Role: llm.User, Content: []llm.Block{llm.ToolResult("x", "boom", true)}}}, 100, 1000); got != "工具结果（出错）: boom\n" {
		t.Fatal(got)
	}
}

func TestIsContextExceeded(t *testing.T) {
	for err, want := range map[error]bool{
		errTooLong: true,
		&llm.APIError{Status: 400, Type: "invalid_request_error", Message: "Input length and max_tokens exceed context limit"}: true,
		&llm.APIError{Status: 400, Type: "invalid_request_error", Message: "messages: 不能为空"}:                                   false,
		&llm.APIError{Status: 429, Type: "rate_limit_error", Message: "prompt is too long"}:                                    false,
		errors.New("prompt is too long"): false,
	} {
		if isContextExceeded(err) != want {
			t.Errorf("%v: 期望 %v", err, want)
		}
	}
}

func TestREPLCompactCommand(t *testing.T) {
	a, s := newAgent(llm.Say("摘要"))
	a.Messages = conversation("多轮对话")
	a.Compact.KeepTokens = 1200
	var out syncBuf
	r := NewREPL(a, strings.NewReader(""), &out)
	if err := r.handle(context.Background(), "/compact 保留所有文件名"); err != nil {
		t.Fatal(err)
	}
	if !strings.Contains(out.String(), "已压缩: 约 ") || !strings.Contains(s.Requests()[0].Messages[0].Text(), "保留所有文件名") {
		t.Fatalf("%s", out.String())
	}
	mustValid(t, a)
	// 太短的历史。
	a2, _ := newAgent()
	a2.Messages = []llm.Message{llm.UserText("hi")}
	var out2 syncBuf
	_ = NewREPL(a2, strings.NewReader(""), &out2).handle(context.Background(), "/compact")
	if !strings.Contains(out2.String(), "没有可以压缩的内容") {
		t.Fatal(out2.String())
	}
}

func TestREPLCompactCanBeInterrupted(t *testing.T) {
	a, _ := newAgent(llm.Step{Wait: true})
	a.Messages = conversation("多轮对话")
	a.Compact.KeepTokens = 1200
	h := startREPL(t, a)
	n := len(a.Messages)
	h.type_("/compact")
	h.out.waitFor(t, "正在压缩")
	h.ctrlC()
	h.out.waitFor(t, "已中断，历史没有变化")
	h.exit()
	if len(a.Messages) != n {
		t.Fatal("被中断的压缩不该改历史")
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
go test ./agent -v -count=1 -race -run 'Compact|SplitPoint|SummaryRequest|AutoCompaction|Reactive|Summarizer|CircuitBreaker|CancelDuringCompaction|BuildTranscript|IsContextExceeded'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestCompactBoundaryNeverBreaksPairingOrAlternation
--- PASS: TestCompactBoundaryNeverBreaksPairingOrAlternation (0.39s)
=== RUN   TestSplitPoint
--- PASS: TestSplitPoint (0.00s)
=== RUN   TestSummaryRequest
--- PASS: TestSummaryRequest (0.01s)
=== RUN   TestCompactHistoryIsAtomicAndJournaled
--- PASS: TestCompactHistoryIsAtomicAndJournaled (0.05s)
=== RUN   TestAutoCompactionInsideSend
--- PASS: TestAutoCompactionInsideSend (0.01s)
=== RUN   TestReactiveCompactionWhenAPIRejectsTheRequest
--- PASS: TestReactiveCompactionWhenAPIRejectsTheRequest (0.05s)
=== RUN   TestSummarizerShrinksItsInputWhenItsOwnRequestIsTooLong
--- PASS: TestSummarizerShrinksItsInputWhenItsOwnRequestIsTooLong (0.06s)
=== RUN   TestCircuitBreakerStopsAutoCompaction
--- PASS: TestCircuitBreakerStopsAutoCompaction (0.11s)
=== RUN   TestCancelDuringCompactionKeepsHistoryValid
--- PASS: TestCancelDuringCompactionKeepsHistoryValid (0.01s)
=== RUN   TestBuildTranscript
--- PASS: TestBuildTranscript (0.00s)
=== RUN   TestIsContextExceeded
--- PASS: TestIsContextExceeded (0.00s)
=== RUN   TestREPLCompactCommand
--- PASS: TestREPLCompactCommand (0.01s)
=== RUN   TestREPLCompactCanBeInterrupted
--- PASS: TestREPLCompactCanBeInterrupted (0.02s)
PASS
ok  	example.com/miniagent/agent	1.794s
```

运行：

```bash
go test ./... -race -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniagent/agent	6.016s
ok  	example.com/miniagent/llm	1.187s
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 保留段的开头恰好是引用了“已被压缩掉的 `tool_use`”的 `tool_result` | API 400；合法边界只有两种：助手消息开头（它引用的调用和结果都在保留段里），或不含 `tool_result` 的用户消息 |
| 压缩后仍用旧的检查点长度回滚 | 历史被截到错误位置；压缩改变了历史，`Send` 里的检查点必须重新取 |
| 被动防线无限重试 | 每次压缩都不够就死循环；只重试一次，并加熔断 |
| 压缩期间 Ctrl-C 不处理 | 用户的提问丢失或历史非法；和模型流被中断一样处理 |
| 压缩结果让角色不再严格交替，或开头不是用户消息 | API 400；保留段以助手消息开头就在前面放一条摘要用户消息，以用户消息开头就把摘要并进它的第一个内容块 |
| 摘要生成失败后历史被改了一半 | 压缩必须是原子的：失败时历史保持原样 |
| 只写几个固定切点的单元测试 | 边界 bug 几乎只在特定形状的历史上出现；用性质测试覆盖大量 `KeepTokens` |

## 思考题

1. （原理）为什么摘要压缩必须保留“最近的消息原样”？
2. （变形）摘要请求本身也超出了上下文怎么办？
3. （场景）压缩后用户发现模型“忘了”某个关键约束。可以怎么补救、怎么改进？
4. （设计）为什么说这类边界逻辑适合“性质测试”？

## 艾宾浩斯复习区

**次日**：背出摘要压缩要同时做对的四件事。

**第 4 天**：写出压缩后历史必须满足的 4 条不变量，并说明哪条最容易被边界切坏。

- 答案要点（先自己做，再看答案）
    1. 模型正在用它们推进当前任务，摘要会丢细节（具体行号、报错原文）；越近越需要精确，越早越可以概括。
    2. 摘要请求不带原始历史，而是转成纯文本记录：每个工具结果截到 1500 字节，总量受预算限制；API 仍说超限就把预算减半重试，最多 3 次。
    3. 补救：下次用 `/compact 重点保留……` 指定希望保留的内容；改进：在摘要指令（`summaryInstructions`）里把必须保留的内容分节列清楚，并用测试断言摘要请求包含这些要求。
    4. 输入空间（历史形状 × 切点）太大，列举不完；写下不变量（配对合法、角色交替、开头是用户、保留段原封不动），对大量组合自动验证。

> ⚠️
>
> **需核对**：摘要的质量取决于模型和提示词，本课只测试了流程和不变量，没有评估摘要内容的好坏；阈值、`KeepTokens` 为教学默认值，生产需要用你的真实任务调。
>
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 Anthropic API 的字段、模型名、窗口大小、缓存规则以官方文档为准，来源链接未逐条在线核对。

---

上一篇：[A.13 微压缩：清理旧的工具输出](A.13-%E5%BE%AE%E5%8E%8B%E7%BC%A9%EF%BC%9A%E6%B8%85%E7%90%86%E6%97%A7%E7%9A%84%E5%B7%A5%E5%85%B7%E8%BE%93%E5%87%BA.md)　｜　下一篇：[A.15 技能（Skills）上：SKILL.md 的格式、解析与发现](A.15-%E6%8A%80%E8%83%BD%EF%BC%88Skills%EF%BC%89%E4%B8%8A%EF%BC%9ASKILL.md-%E7%9A%84%E6%A0%BC%E5%BC%8F%E3%80%81%E8%A7%A3%E6%9E%90%E4%B8%8E%E5%8F%91%E7%8E%B0.md)
