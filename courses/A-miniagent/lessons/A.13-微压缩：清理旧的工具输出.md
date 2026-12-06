# A.13 微压缩：清理旧的工具输出

> 必修 ｜ 建议 60 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 A · P0 必修｜预计 60 分钟｜前置：A.12｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

上下文压缩的**便宜层**：长任务里 80% 以上是工具结果，而大部分早已过期。微压缩不调用模型，只把旧的 `tool_result` **内容**换成一句占位说明，保留最近几个；不删除消息，所以 `tool_use`/`tool_result` 配对仍然完整。要点：不原地修改共享切片（复制再赋值）、计量用带符号的修正量 `meterAdj` 而不是整体作废、检查放在每次调用模型之前（包括工具循环中间）。

## 为什么要有这一课（和你的工作的联系）

和日志降采样、Prometheus 的 downsampling 同一思路：旧的细节粒度换成摘要，近的保持原样，而且先用不花钱的手段。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `13-a13`。

**这一课做什么。** 上下文压缩分两层，这一课做**便宜的那一层**。

看一下长任务里上下文都被什么占了：通常 **80% 以上是工具结果**——读了十个文件、跑了二十次测试、搜了好几次代码。而其中绝大部分早就**过期了**：模型三十步之前读的那个文件，后来已经改过了，当时的内容既没用又占地方；那次失败的测试输出，早就修好了。

所以第一层压缩不需要调用模型：**把旧的工具结果的内容换成一句占位说明**，只保留最近几个。好处是不花钱、不花时间、不会"总结错"。只有它还不够的时候，才轮到下一课的"摘要压缩"（要调用模型，有成本，且有信息损失）。

**设计要点：**

1. **只替换内容，不删除消息。** `tool_use` 和 `tool_result` 必须成对（A.5 的铁律）。我们保留 `tool_result` 块，把 `content` 换成占位文字。配对不变，API 不会报错，模型还能看到"当时调用过什么"；
2. **占位文字要有信息**：写上原来是哪次调用（`read_file(src/a.go)`）、原来多大、"需要的话重新执行"。模型看到就知道该重新读，而不是把占位文字当成真实内容；
3. **保留最近的 N 个**（默认 6）：模型正在使用的就是它们；
4. **太小的不动**：一个 20 token 的结果换成 40 token 的占位符，是越压越大；
5. **幂等**：已经清理过的不会再清理一次（靠占位文字的固定前缀识别）；
6. **缓存代价（重要）**：A.10 说过，缓存匹配的是前缀。修改了历史里靠前的消息，从那一条起往后的缓存全部失效，下一次请求要重新处理整个历史。所以**不能每轮都清理一点点**（每轮都让缓存失效，等于没缓存），而要**攒到上下文用掉一定比例（默认 60% 的阈值）再一次性清理**，之后又能连续命中缓存很多轮。这是"省上下文"和"省缓存"之间的权衡，值得在面试里讲；
7. **持久化**：这是对**已有消息**的修改，不是追加。A.11 的 `set` 会丢掉后面的消息，所以要新增一种日志操作 `replace`：只替换第 i 条，不动其他。

**第 1 步：给日志加 `replace` 操作。** 注意是同时改三处：接口、`Session` 的实现、重放。

**修改 `agent/journal.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
// Truncate 只保留前 n 条消息。
Truncate(n int)
```

新：

```go
// Replace 替换第 i 条消息，不影响其他消息。
Replace(i int, m llm.Message)
// Truncate 只保留前 n 条消息。
Truncate(n int)
```

**修改 `agent/journal.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
case "truncate":
	var e truncEntry
```

新：

```go
case "replace":
	var e setEntry
	if err := json.Unmarshal(line, &e); err != nil {
		return err
	}
	if e.I < 0 || e.I >= len(r.Messages) {
		return fmt.Errorf("replace 的序号 %d 超出了当前长度 %d", e.I, len(r.Messages))
	}
	r.Messages[e.I] = e.M
case "truncate":
	var e truncEntry
```

**修改 `agent/session.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
// Truncate 实现 Journal。
```

新：

```go
// Replace 实现 Journal。
func (s *Session) Replace(i int, m llm.Message) { s.write(setEntry{"replace", i, m}) }

// Truncate 实现 Journal。
```

**第 2 步：计量要跟着改。** 清理之后，"服务端数过的那个数字"里包含了已经被清掉的内容。如果直接 `ResetMeter()` 退回全量估算，估算又偏大，可能马上误触发下一课的摘要压缩。更好的办法是保留服务端的精确基线，**再减去我们清掉的部分的估算**——只有被清掉的这一块是估算的，其余仍然精确。所以加一个带符号的修正量 `meterAdj`：清理时减少，下一次拿到新的响应（它的 usage 已经反映了清理后的真实大小）就清零。

**修改 `agent/meter.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	return a.lastUsage.ContextTokens() + a.lastUsage.OutputTokens + EstimateMessages(a.Messages[a.lastCount:])
}

// ResetMeter 让“上一次响应的用量”作废。改动了已有历史（清空、恢复会话、压缩）之后必须调用。
func (a *Agent) ResetMeter() { a.lastCount = 0 }
```

新：

```go
	return max(0, a.lastUsage.ContextTokens()+a.lastUsage.OutputTokens+a.meterAdj+EstimateMessages(a.Messages[a.lastCount:]))
}

// ResetMeter 让“上一次响应的用量”作废。把已有历史改得面目全非（清空、恢复会话、摘要压缩）之后必须调用。
// 只是清理了一部分内容时（微压缩）不用它，而是调整 meterAdj。
func (a *Agent) ResetMeter() { a.lastCount, a.meterAdj = 0, 0 }
```

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
lastUsage llm.Usage // 上一次响应的用量
lastCount int       // 上一次响应之后 Messages 的长度；0 表示没有可用的记录
```

新：

```go
// Compact 配置上下文压缩。
Compact CompactConfig

lastUsage llm.Usage // 上一次响应的用量
lastCount int       // 上一次响应之后 Messages 的长度；0 表示没有可用的记录
meterAdj  int       // 对上一次响应用量的修正（微压缩清掉了多少），下一次响应到来时清零
```

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
a.lastUsage, a.lastCount = resp.Usage, len(a.Messages)
```

新：

```go
a.lastUsage, a.lastCount, a.meterAdj = resp.Usage, len(a.Messages), 0
```

**第 3 步：微压缩本体。**

两个实现细节值得注意：

- **不要原地修改共享的切片。** `a.Messages[i].Content` 这个切片可能还被别处引用着（比如 `checkpoint` 里保存的副本、已经发出去的请求）。所以对每条要改的消息，先复制一份 `Content`，改复制品，再整体赋给 `a.Messages[i]`；
- 先收集再改，写日志按消息序号从小到大，保证日志内容是确定的。

**新建 `agent/compact.go`**

```go
package agent

import (
	"context"
	"fmt"
	"maps"
	"slices"
	"strings"

	"example.com/miniagent/llm"
)

// CompactConfig 配置上下文压缩。零值是合理的默认值。
type CompactConfig struct {
	// Disabled 关闭所有自动压缩。
	Disabled bool
	// MicroKeep 是微压缩时保留最近多少个工具结果，0 表示 6。
	MicroKeep int
	// MicroTrigger 是上下文用掉 ContextLimit 的百分之多少时触发微压缩，0 表示 60。
	MicroTrigger int
	// MicroMinTokens 小于这么多 token 的工具结果不清理，0 表示 100。
	MicroMinTokens int
}

func orDefault(v, def int) int {
	if v > 0 {
		return v
	}
	return def
}

// clearedPrefix 是被清理过的工具结果的固定开头，用来识别“已经清理过”。
const clearedPrefix = "[为节省上下文，旧的工具输出已清除"

func isCleared(b llm.Block) bool { return strings.HasPrefix(b.Content, clearedPrefix) }

type blockPos struct{ msg, blk int }

// Microcompact 把旧的工具结果的内容换成占位说明（保留最近 keep 个，小于 minTokens 的不动）。
// 消息和 tool_result 块都还在，tool_use / tool_result 的配对不变。返回清理了几个结果、省了多少 token。
func (a *Agent) Microcompact(keep, minTokens int) (cleared, saved int) {
	type call struct{ summary string }
	calls := map[string]call{}
	var results []blockPos
	for i, m := range a.Messages {
		for j, b := range m.Content {
			switch b.Type {
			case llm.TypeToolUse:
				sum := b.Name
				if t, ok := a.Tools.Get(b.Name); ok {
					sum = t.Summary(b.Input)
				}
				calls[b.ID] = call{sum}
			case llm.TypeToolResult:
				results = append(results, blockPos{i, j})
			}
		}
	}
	if len(results) <= keep {
		return 0, 0
	}

	changed := map[int][]llm.Block{} // 消息序号 → 改过的 Content 副本
	for _, p := range results[:len(results)-keep] {
		b := a.Messages[p.msg].Content[p.blk]
		n := EstimateTokens(b.Content)
		if isCleared(b) || n < minTokens {
			continue
		}
		c, ok := changed[p.msg]
		if !ok {
			c = slices.Clone(a.Messages[p.msg].Content) // 不要原地改共享的切片
			changed[p.msg] = c
		}
		nb := b
		nb.Content = fmt.Sprintf("%s（原来约 %d token）：%s。如果还需要，请重新执行这个操作。]", clearedPrefix, n, calls[b.ToolUseID].summary)
		c[p.blk] = nb
		cleared++
		saved += n - EstimateTokens(nb.Content)
	}
	for _, i := range slices.Sorted(maps.Keys(changed)) {
		a.Messages[i].Content = changed[i]
		if a.Journal != nil {
			a.Journal.Replace(i, a.Messages[i])
		}
	}
	a.meterAdj -= saved
	return cleared, saved
}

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

**第 4 步：接进 Agent 循环。** 检查放在每次调用模型**之前**——包括工具循环的中间。因为一次任务里模型可能连续读二十个大文件，每一步之后上下文都在涨，不能只在用户输入时检查一次。

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
var partial strings.Builder
```

新：

```go
if err := a.compactIfNeeded(ctx); err != nil {
	a.restore(cp)
	return Result{}, err
}
var partial strings.Builder
```

**第 5 步：测试。** 先造一段"读了很多文件"的历史，然后验证每一条设计要点。

**新建 `agent/compact_test.go`**

```go
package agent

import (
	"context"
	"fmt"
	"strings"
	"testing"

	"example.com/miniagent/llm"
)

// bigResult 返回大约 n 个 token 的工具输出。
func bigResult(n int) string { return strings.Repeat("0123456789abcdef", n/4) }

// readHistory 造一段历史：用户提问，然后 n 轮“模型读文件 fK.txt，拿到一个大结果”，最后模型总结。
func readHistory(n int) []llm.Message {
	msgs := []llm.Message{llm.UserText("把这些文件都看一遍")}
	for i := 1; i <= n; i++ {
		id := fmt.Sprintf("t%d", i)
		msgs = append(msgs,
			llm.Message{Role: llm.Assistant, Content: []llm.Block{{Type: llm.TypeToolUse, ID: id, Name: "read_file", Input: []byte(fmt.Sprintf(`{"path":"f%d.txt"}`, i))}}},
			llm.Message{Role: llm.User, Content: []llm.Block{llm.ToolResult(id, bigResult(1000), false)}},
		)
	}
	return append(msgs, llm.AssistantText("都看完了"))
}

func compactAgent(t *testing.T, n int, steps ...llm.Step) *Agent {
	t.Helper()
	a, _ := newAgent(steps...)
	a.Tools = NewRegistry(ReadFileTool(newFiles(t, nil)))
	a.Messages = readHistory(n)
	return a
}

func resultText(a *Agent, round int) string { return a.Messages[2*round].Content[0].Content }

func TestMicrocompactClearsOldResultsAndKeepsPairing(t *testing.T) {
	a := compactAgent(t, 10)
	before := EstimateMessages(a.Messages)
	oldContent := a.Messages[2].Content // 持有旧的切片，之后验证它没有被原地修改

	cleared, saved := a.Microcompact(6, 100)
	if cleared != 4 {
		t.Fatalf("10 个结果保留最近 6 个，应该清理 4 个: %d", cleared)
	}
	if after := EstimateMessages(a.Messages); before-after != saved || saved < 3500 {
		t.Fatalf("省了 %d，估算差 %d", saved, before-after)
	}
	for round := 1; round <= 10; round++ {
		got := resultText(a, round)
		if round <= 4 {
			for _, want := range []string{clearedPrefix, fmt.Sprintf("read_file(f%d.txt)", round), "原来约 1000 token", "重新执行"} {
				if !strings.Contains(got, want) {
					t.Errorf("第 %d 个结果的占位说明缺少 %q: %s", round, want, got)
				}
			}
		} else if got != bigResult(1000) {
			t.Errorf("第 %d 个结果是最近的，应该原样保留", round)
		}
	}
	if err := llm.CheckPairing(a.Messages); err != nil {
		t.Fatalf("清理不能破坏配对: %v", err)
	}
	if oldContent[0].Content != bigResult(1000) {
		t.Fatal("原来的 Content 切片被原地修改了")
	}
	// 幂等：再来一次什么都不会发生。
	if c, s := a.Microcompact(6, 100); c != 0 || s != 0 {
		t.Fatalf("第二次应该什么都不清理: %d %d", c, s)
	}
	// 结果不够多时不动。
	if c, _ := compactAgent(t, 5).Microcompact(6, 100); c != 0 {
		t.Fatal("结果数不超过 keep 时不该清理")
	}
}

func TestMicrocompactLeavesSmallResults(t *testing.T) {
	a := compactAgent(t, 8)
	a.Messages[2].Content[0].Content = "ok" // 最老的一个结果很小
	cleared, _ := a.Microcompact(6, 100)
	if cleared != 1 || resultText(a, 1) != "ok" {
		t.Fatalf("小结果不该被替换成更长的占位符: cleared=%d %q", cleared, resultText(a, 1))
	}
}

func TestMicrocompactAdjustsMeterInsteadOfDiscardingIt(t *testing.T) {
	a := compactAgent(t, 10)
	a.lastUsage = llm.Usage{InputTokens: 11_000, OutputTokens: 20}
	a.lastCount = len(a.Messages)
	before := a.ContextTokens()
	_, saved := a.Microcompact(6, 100)
	if got := a.ContextTokens(); got != before-saved || got < 7000 {
		t.Fatalf("清理之后应该是 服务端基线 %d - 省下的 %d，实际 %d", before, saved, got)
	}
}

func TestAutoMicrocompactTriggersBeforeTheModelCall(t *testing.T) {
	var sent []llm.Message
	probe := llm.Step{Func: func(req llm.Request) (llm.Response, error) {
		sent = llm.CloneMessages(req.Messages)
		return llm.Response{Message: llm.AssistantText("好"), StopReason: llm.StopEndTurn}, nil
	}}
	a := compactAgent(t, 8, probe)
	a.MaxTokens = 1000
	a.ContextWindow = 16_000 // 阈值 = 16000-1000-13000 = 2000；历史有 8000 多 token，必然超过 60%
	if _, err := a.Send(context.Background(), "总结一下"); err != nil {
		t.Fatal(err)
	}
	// 发给模型的请求里，旧结果已经是占位说明，最近 6 个完整。
	cleared := 0
	for _, m := range sent {
		for _, b := range m.Content {
			if b.Type == llm.TypeToolResult && isCleared(b) {
				cleared++
			}
		}
	}
	if cleared != 2 {
		t.Fatalf("8 个结果保留 6 个，请求里应该有 2 个被清理，实际 %d", cleared)
	}
	mustValid(t, a)
}

func TestNoMicrocompactBelowThresholdOrWhenDisabled(t *testing.T) {
	for name, tweak := range map[string]func(*Agent){
		"窗口很大": func(a *Agent) {},
		"被关闭":  func(a *Agent) { a.MaxTokens, a.ContextWindow, a.Compact.Disabled = 1000, 16_000, true },
	} {
		var sent []llm.Message
		probe := llm.Step{Func: func(req llm.Request) (llm.Response, error) {
			sent = llm.CloneMessages(req.Messages)
			return llm.Response{Message: llm.AssistantText("好"), StopReason: llm.StopEndTurn}, nil
		}}
		a := compactAgent(t, 8, probe)
		tweak(a)
		_, _ = a.Send(context.Background(), "总结一下")
		for _, m := range sent {
			for _, b := range m.Content {
				if b.Type == llm.TypeToolResult && isCleared(b) {
					t.Errorf("%s：不该清理", name)
				}
			}
		}
	}
}

func TestMicrocompactIsJournaledWithoutLosingLaterMessages(t *testing.T) {
	st := newStore(t)
	sess, _ := st.Create("m")
	a := compactAgent(t, 10)
	a.Journal = sess
	for i, m := range a.Messages {
		sess.Set(i, m)
	}
	a.Microcompact(6, 100)
	// 重放日志：被清理的消息是新内容，而它后面的消息一条都没丢。
	got := reload(t, st, sess, a.Messages)
	if len(got) != 22 || !isCleared(got[2].Content[0]) || isCleared(got[20].Content[0]) {
		t.Fatalf("%d 条消息", len(got))
	}
}

func TestReplayRejectsReplaceOutOfRange(t *testing.T) {
	log := `{"t":"replace","i":3,"m":{"role":"user","content":[{"type":"text","text":"x"}]}}` + "\n"
	if _, err := Replay(strings.NewReader(log)); err == nil || !strings.Contains(err.Error(), "第 1 行") {
		t.Fatalf("%v", err)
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
go test ./agent -v -count=1 -race -run 'Microcompact|ReplayRejectsReplace'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestMicrocompactClearsOldResultsAndKeepsPairing
--- PASS: TestMicrocompactClearsOldResultsAndKeepsPairing (0.01s)
=== RUN   TestMicrocompactLeavesSmallResults
--- PASS: TestMicrocompactLeavesSmallResults (0.00s)
=== RUN   TestMicrocompactAdjustsMeterInsteadOfDiscardingIt
--- PASS: TestMicrocompactAdjustsMeterInsteadOfDiscardingIt (0.00s)
=== RUN   TestAutoMicrocompactTriggersBeforeTheModelCall
--- PASS: TestAutoMicrocompactTriggersBeforeTheModelCall (0.04s)
=== RUN   TestNoMicrocompactBelowThresholdOrWhenDisabled
--- PASS: TestNoMicrocompactBelowThresholdOrWhenDisabled (0.08s)
=== RUN   TestMicrocompactIsJournaledWithoutLosingLaterMessages
--- PASS: TestMicrocompactIsJournaledWithoutLosingLaterMessages (0.05s)
=== RUN   TestReplayRejectsReplaceOutOfRange
--- PASS: TestReplayRejectsReplaceOutOfRange (0.00s)
PASS
ok  	example.com/miniagent/agent	1.212s
```

运行：

```bash
go test ./... -race -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniagent/agent	5.188s
ok  	example.com/miniagent/llm	1.174s
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 删除旧的 `tool_result` 消息 | 破坏配对规则，API 400；只能替换内容，不能删消息 |
| 原地修改 `a.Messages[i].Content` | 该切片可能还被检查点、已发出的请求引用，造成难查的数据竞争或回滚错误；先复制再赋值 |
| 清理后直接 `ResetMeter()` 退回全量估算 | 估算偏大，可能马上误触发昂贵的摘要压缩；用 `meterAdj` 减去被清掉部分的估算 |
| 只在用户输入时检查是否要压缩 | 一次任务里模型可能连读二十个大文件，每步之后上下文都在涨；每次调用模型前都要检查 |
| 写日志的顺序不确定 | 遍历 map 导致日志内容每次不同；按消息序号从小到大写 |

## 思考题

1. （原理）为什么先做微压缩、再做摘要压缩？
2. （变形）保留“最近 N 个”工具结果，N 太小会有什么副作用？
3. （场景）恢复一个旧会话，里面的工具结果已被微压缩过。日志怎么保证恢复后一致？
4. （设计）为什么 `meterAdj` 在下一次拿到新响应后清零？

## 艾宾浩斯复习区

**次日**：用一句话说明微压缩改什么、不改什么，以及为什么不会破坏配对。

**第 4 天**：说出微压缩接进循环的位置，和 `meterAdj` 的生命周期。

- 答案要点（先自己做，再看答案）
    1. 微压缩不花钱、不花时间、不会“总结错”；摘要压缩要调模型、有成本、有信息损失。便宜的手段先用。
    2. 模型可能需要回头看刚读过的文件，结果被清掉后它会重新读，产生重复调用；N 是成本与上下文之间的取舍。
    3. 清理动作本身写成日志记录（替换），回放时重放同样的替换；测试 `ReplayRejectsReplace…` 校验异常记录被拒。
    4. 新响应的 `usage` 已经反映了清理后的真实大小，旧的修正量不再适用，保留会重复扣减。

> ⚠️
>
> **需核对**：“保留最近几个”“占位文字”等参数是教学默认值，不是业界标准；真实 Agent 的策略更复杂（按类型、按大小）。
>
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 Anthropic API 的字段、模型名、窗口大小、缓存规则以官方文档为准，来源链接未逐条在线核对。

---

上一篇：[A.12 Token 计量：知道上下文还剩多少](A.12-Token-%E8%AE%A1%E9%87%8F%EF%BC%9A%E7%9F%A5%E9%81%93%E4%B8%8A%E4%B8%8B%E6%96%87%E8%BF%98%E5%89%A9%E5%A4%9A%E5%B0%91.md)　｜　下一篇：[A.14 摘要压缩：让长任务不会死在上下文窗口上](A.14-%E6%91%98%E8%A6%81%E5%8E%8B%E7%BC%A9%EF%BC%9A%E8%AE%A9%E9%95%BF%E4%BB%BB%E5%8A%A1%E4%B8%8D%E4%BC%9A%E6%AD%BB%E5%9C%A8%E4%B8%8A%E4%B8%8B%E6%96%87%E7%AA%97%E5%8F%A3%E4%B8%8A.md)
