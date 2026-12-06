# A.capstone 结业：七个验收场景，和接上真实 API 之前的清单

> 必修 ｜ 建议 240 分钟 ｜ 运行验证：部分实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 A · P0 必修｜预计 240 分钟｜前置：A.20｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

单元测试证明零件对，端到端测试证明零件接起来通，**验收场景**回答另一个问题：这东西能不能干活？七个场景，从命令行进去、经过真实 HTTP、真实文件系统、真实 shell：修一个失败的 Go 测试（用真正的 `go test`）、长会话自动压缩、技能与子代理、钩子拦截、沙箱 bash、Ctrl-C 中断、崩溃恢复。最后给一份“接上真实 API 之前”的手动冒烟清单和已知限制表。

## 为什么要有这一课（和你的工作的联系）

这一课教你一件事：**怎么诚实地说“它做了什么、没做什么”**。对运维来说，上线前的验收清单、灰度步骤、已知限制，就是这套思路。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `21-acapstone`。

**这一课做什么。** 单元测试证明每个零件是对的；端到端测试证明零件接起来是通的；**验收场景**回答另一个问题：**这个东西能不能干活？** 每个场景是一件你真的会让编程助手做的事，从命令行进去，经过真实的 HTTP、真实的文件系统、真实的 shell，看结果对不对。

七个场景：

| # | 场景 | 用到的课 |
| --- | --- | --- |
| 1 | **修一个失败的 Go 测试**：跑测试 → 读代码 → 改 → 再跑，用的是**真正的 `go test`** | A.5–A.8 |
| 2 | **长会话自动压缩**：恢复一个 90k token 的旧会话，发一句话，触发摘要压缩，之后的恢复也是压缩过的 | A.11–A.14 |
| 3 | **技能**：用户用 `/greet 小明` 调用；模型自己调用并读技能目录里的附属文件 | A.15–A.16 |
| 4 | **钩子拦住危险命令**：即使在 `bypass` 模式下 | A.18 |
| 5 | **待办 + 子代理**：子代理的过程不污染主对话；待办在 `-continue` 之后还在 | A.17 |
| 6 | **Ctrl-C 之后继续**：服务器一直不回答，中断，退出码 130，再 `-continue` 时模型知道上一轮被打断 | A.9 |
| 7 | **进程崩溃之后恢复**：会话文件末尾有半行，`-continue` 照样能用，而且文件被修好了 | A.11 |

这些场景用的是**预先写好的模型回答**——模型是否“聪明”不在测试范围内（那要用真实模型和评测集来测，是另一个话题）；这里测的是**我们的这一半**：给定模型做了这些事，Agent 的反应对不对。

先给假服务器加一个"一直不回答"的回复（场景 6 用），并让测试知道请求已经到达。

**修改 `cmd/miniagent/main_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	reqs    []apiReq
}
```

新：

```go
	reqs    []apiReq
	arrived chan struct{} // 收到 hang 回复的请求时通知测试
}

// hangReply 是一个特殊的回复：服务器收到请求后不回答，一直等到客户端断开。
const hangReply = "HANG"
```

**修改 `cmd/miniagent/main_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
f := &fakeAPI{t: t, replies: replies}
```

新：

```go
f := &fakeAPI{t: t, replies: replies, arrived: make(chan struct{}, 8)}
```

**修改 `cmd/miniagent/main_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
w.Header().Set("content-type", "text/event-stream")
```

新：

```go
if reply == hangReply {
	select {
	case f.arrived <- struct{}{}:
	default:
	}
	<-r.Context().Done()
	return
}
w.Header().Set("content-type", "text/event-stream")
```

## 场景 1–4

**新建 `cmd/miniagent/acceptance_test.go`**

```go
package main

import (
	"encoding/json"
	"fmt"
	"os"
	"os/exec"
	"path/filepath"
	"slices"
	"strings"
	"testing"

	"example.com/miniagent/agent"
	"example.com/miniagent/llm"
)

// text 返回第 i 条消息里所有文本块拼起来的内容。
func (r apiReq) text(i int) string {
	var sb strings.Builder
	for _, b := range r.Messages[i].Content {
		if s, ok := b["text"].(string); ok {
			sb.WriteString(s)
			sb.WriteByte('\n')
		}
	}
	return sb.String()
}

func settingsJSON(t *testing.T, v map[string]any) string {
	t.Helper()
	b, err := json.Marshal(v)
	if err != nil {
		t.Fatal(err)
	}
	return string(b)
}

// ---- 场景 1：修一个失败的 Go 测试（真实的 go test） ----

func TestAcceptanceFixFailingGoTest(t *testing.T) {
	if _, err := exec.LookPath("go"); err != nil {
		t.Skip("需要 go 命令")
	}
	api := newFakeAPI(t,
		toolReply("t1", "bash", `{"command":"go test ./..."}`),
		toolReply("t2", "read_file", `{"path":"calc.go"}`),
		toolReply("t3", "edit_file", `{"path":"calc.go","old_string":"return a - b","new_string":"return a + b"}`),
		toolReply("t4", "bash", `{"command":"go test ./..."}`),
		textReply("已修复：Add 误用了减号，现在测试通过。"),
	)
	c := newCLI(t, api)
	write(t, filepath.Join(c.cwd, "go.mod"), "module example.com/calc\n\ngo 1.21\n")
	write(t, filepath.Join(c.cwd, "calc.go"), "package calc\n\nfunc Add(a, b int) int {\n\treturn a - b\n}\n")
	write(t, filepath.Join(c.cwd, "calc_test.go"), "package calc\n\nimport \"testing\"\n\nfunc TestAdd(t *testing.T) {\n\tif got := Add(2, 3); got != 5 {\n\t\tt.Fatalf(\"Add(2, 3) = %d, want 5\", got)\n\t}\n}\n")
	write(t, filepath.Join(c.home, ".miniagent", "settings.json"),
		`{"permission_mode":"acceptEdits","permissions":{"allow":["bash(go test:*)"]}}`)

	code, stdout, stderr := c.run("-p", "calc 包的测试挂了，修一下")
	if code != 0 || !strings.Contains(stdout, "已修复") {
		t.Fatalf("code=%d\nstdout=%q\nstderr=%q", code, stdout, stderr)
	}
	reqs := api.requests()
	first, last := reqs[1].lastResult(), reqs[4].lastResult()
	if first["is_error"] != true || !strings.Contains(fmt.Sprint(first["content"]), "FAIL") || !strings.Contains(fmt.Sprint(first["content"]), "退出码 1") {
		t.Fatalf("第一次 go test 应该失败，而且模型能看到失败信息: %v", first)
	}
	if last["is_error"] == true || !strings.Contains(fmt.Sprint(last["content"]), "ok") {
		t.Fatalf("修复之后 go test 应该通过: %v", last)
	}
	if got, _ := os.ReadFile(filepath.Join(c.cwd, "calc.go")); !strings.Contains(string(got), "return a + b") {
		t.Fatalf("%s", got)
	}
	// 再亲自跑一遍：不是只看模型说了什么，而是看事实。
	cmd := exec.Command("go", "test", "./...")
	cmd.Dir = c.cwd
	if out, err := cmd.CombinedOutput(); err != nil {
		t.Fatalf("修复之后测试还是失败: %v\n%s", err, out)
	}
}

// ---- 场景 2：长会话自动压缩 ----

// seedLongConversation 直接写一个有 exchanges 轮来回的会话文件，每条消息约 1100 token（纯 ASCII，估算是确定的）。
func seedLongConversation(t *testing.T, c *cli, exchanges int) {
	t.Helper()
	sess, err := agent.ProjectStore(c.home, c.cwd).Create("seed")
	if err != nil {
		t.Fatal(err)
	}
	defer sess.Close()
	filler := strings.Repeat("lorem ", 750)
	i := 0
	for n := 0; n < exchanges; n++ {
		sess.Set(i, llm.UserText(fmt.Sprintf("question %d: %s", n, filler)))
		sess.Set(i+1, llm.AssistantText(fmt.Sprintf("answer %d: %s", n, filler)))
		i += 2
	}
	if err := sess.Err(); err != nil {
		t.Fatal(err)
	}
}

func TestAcceptanceLongSessionCompactsAndStaysCompact(t *testing.T) {
	api := newFakeAPI(t,
		textReply("## 目标\n用户在聊 lorem ipsum。\n## 当前状态\n没有未完成的任务。"), // 摘要请求的回答
		textReply("好的，接着聊"),
	)
	c := newCLI(t, api)
	seedLongConversation(t, c, 40) // 80 条消息，约 90k token
	// 窗口 74000、单次输出上限 1000 → 触发线 = 74000 - 1000 - 13000 = 60000 token。
	write(t, filepath.Join(c.home, ".miniagent", "settings.json"), `{"max_tokens":1000,"context_window":74000}`)

	code, stdout, stderr := c.run("-p", "-continue", "接着聊")
	if code != 0 || !strings.Contains(stdout, "接着聊") || !strings.Contains(stderr, "上下文已自动压缩") {
		t.Fatalf("code=%d\nstdout=%q\nstderr=%q", code, stdout, stderr)
	}
	reqs := api.requests()
	if len(reqs) != 2 {
		t.Fatalf("应该是一次摘要请求加一次正常请求，得到 %d 次", len(reqs))
	}
	if len(reqs[0].Tools) != 0 || reqs[0].System[0].Text != agent.SummarizerSystem {
		t.Fatalf("摘要请求没有工具，系统提示词是摘要专用的: %+v", reqs[0])
	}
	if n := len(reqs[1].Messages); n >= 30 {
		t.Fatalf("压缩之后历史应该短得多，还有 %d 条", n)
	}
	if first := reqs[1].text(0); !strings.Contains(first, "用户在聊 lorem ipsum") || !strings.Contains(first, "上下文快满了") {
		t.Fatalf("历史的开头应该是摘要: %.200s", first)
	}
	if last := reqs[1].Messages[len(reqs[1].Messages)-1]; !strings.Contains(fmt.Sprint(last.Content[len(last.Content)-1]["text"]), "接着聊") {
		t.Fatalf("最后一条应该是用户刚发的话: %+v", last)
	}
	// 压缩的结果写进了会话文件：再次恢复，历史还是短的，也不会再压缩。
	api2 := newFakeAPI(t, textReply("还在"))
	c.api = api2
	if code, _, stderr := c.run("-p", "-continue", "再来"); code != 0 || strings.Contains(stderr, "压缩") {
		t.Fatalf("%d %q", code, stderr)
	}
	r := api2.requests()
	if len(r) != 1 || len(r[0].Messages) >= 30 || !strings.Contains(r[0].text(0), "用户在聊 lorem ipsum") {
		t.Fatalf("恢复出来的应该是压缩后的历史: %d 次请求, %d 条消息", len(r), len(r[0].Messages))
	}
}

// ---- 场景 3：技能 ----

func TestAcceptanceSkillByUserAndByModel(t *testing.T) {
	c := newCLI(t, newFakeAPI(t, textReply("您好，小明")))
	skillDir := filepath.Join(c.home, ".miniagent", "skills", "greet")
	write(t, filepath.Join(skillDir, "SKILL.md"), "---\nname: greet\ndescription: 用中文打招呼\n---\n对 $ARGUMENTS 说你好，然后读 notes.md 里的称呼规则。\n")
	write(t, filepath.Join(skillDir, "notes.md"), "称呼规则：一律用“您”\n")

	// 用户调用：/greet 小明。技能的完整说明作为一条用户消息发给模型。
	c.stdin = "/greet 小明\n/exit\n"
	code, stdout, stderr := c.run()
	if code != 0 || !strings.Contains(stdout, "您好，小明") {
		t.Fatalf("%d\n%s\n%s", code, stdout, stderr)
	}
	first := c.api.requests()[0].text(0)
	if !strings.HasPrefix(first, "我调用了技能 /greet。") || !strings.Contains(first, "对 小明 说你好") {
		t.Fatalf("%q", first)
	}

	// 模型调用：先加载技能，再读技能目录里的附属文件——那个目录在工作区之外，靠只读白名单才读得到。
	notes := filepath.Join(skillDir, "notes.md")
	api := newFakeAPI(t,
		toolReply("s1", "skill", `{"name":"greet","args":"小红"}`),
		toolReply("s2", "read_file", `{"path":`+jstr(notes)+`}`),
		textReply("好"),
	)
	c.api, c.stdin = api, ""
	if code, _, stderr := c.run("-p", "跟小红打个招呼"); code != 0 {
		t.Fatalf("%d %s", code, stderr)
	}
	reqs := api.requests()
	if r := reqs[1].lastResult(); r["is_error"] == true || !strings.Contains(fmt.Sprint(r["content"]), "对 小红 说你好") || !strings.Contains(fmt.Sprint(r["content"]), skillDir) {
		t.Fatalf("%v", r)
	}
	if r := reqs[2].lastResult(); r["is_error"] == true || !strings.Contains(fmt.Sprint(r["content"]), "一律用") {
		t.Fatalf("技能目录里的附属文件应该读得到: %v", r)
	}
	// 同样是工作区之外的路径，不在白名单里就读不到。
	secret := filepath.Join(c.home, "secret.txt")
	write(t, secret, "不该被读到")
	api = newFakeAPI(t, toolReply("s3", "read_file", `{"path":`+jstr(secret)+`}`), textReply("读不到"))
	c.api = api
	c.run("-p", "读 secret")
	if r := api.requests()[1].lastResult(); r["is_error"] != true || strings.Contains(fmt.Sprint(r["content"]), "不该被读到") {
		t.Fatalf("%v", r)
	}
}

// ---- 场景 4：钩子拦住危险命令，bypass 模式也不例外 ----

func TestAcceptanceHookBlocksDangerousCommandEvenInBypass(t *testing.T) {
	guard := `grep -q 'rm -rf' && { echo "禁止 rm -rf：请用 mv 移到回收目录" >&2; exit 2; }; exit 0`
	api := newFakeAPI(t, toolReply("t1", "bash", `{"command":"rm -rf build"}`), textReply("好的，不删了"))
	c := newCLI(t, api)
	write(t, filepath.Join(c.cwd, "build", "keep.txt"), "重要")
	write(t, filepath.Join(c.home, ".miniagent", "settings.json"), settingsJSON(t, map[string]any{
		"permission_mode": "bypass",
		"hooks": map[string]any{"PreToolUse": []any{map[string]any{
			"matcher": "bash", "hooks": []any{map[string]any{"command": guard}},
		}}},
	}))
	if code, _, stderr := c.run("-p", "清理 build 目录"); code != 0 {
		t.Fatalf("%d %s", code, stderr)
	}
	r := api.requests()[1].lastResult()
	if r["is_error"] != true || !strings.Contains(fmt.Sprint(r["content"]), "PreToolUse") || !strings.Contains(fmt.Sprint(r["content"]), "禁止 rm -rf") {
		t.Fatalf("%v", r)
	}
	if !exists(filepath.Join(c.cwd, "build", "keep.txt")) {
		t.Fatal("命令被钩子阻止了，文件应该还在")
	}
}

// ---- 场景 5：待办 + 子代理 ----

func TestAcceptanceSubAgentKeepsMainContextCleanAndTodosSurviveResume(t *testing.T) {
	api := newFakeAPI(t,
		toolReply("t1", "todo_write", `{"todos":[{"content":"调研","active_form":"正在调研","status":"in_progress"},{"content":"汇报","status":"pending"}]}`),
		toolReply("t2", "task", `{"description":"找 TODO","prompt":"找出工作区里所有 TODO，只回答文件和行号","kind":"explore"}`),
		toolReply("c1", "grep", `{"pattern":"TODO"}`), // 子代理的第一步
		textReply("a.go:1 有一个 TODO"),                  // 子代理的结论
		textReply("调研完毕"),
	)
	c := newCLI(t, api)
	write(t, filepath.Join(c.cwd, "a.go"), "// TODO: 补测试\npackage a\n")
	if code, _, stderr := c.run("-p", "调研一下还有哪些 TODO"); code != 0 {
		t.Fatalf("%d %s", code, stderr)
	}
	reqs := api.requests()
	child := reqs[2]
	if child.System[0].Text != agent.SubAgentPrompt || len(child.Messages) != 1 || !slices.Equal(child.toolNames(), []string{"read_file", "glob", "grep"}) {
		t.Fatalf("子代理拿到的是全新的对话和只读工具: %+v", child)
	}
	final := reqs[4]
	if r := final.lastResult(); !strings.Contains(fmt.Sprint(r["content"]), "a.go:1 有一个 TODO") {
		t.Fatalf("task 的结果应该是子代理的结论: %v", r)
	}
	for i, m := range final.Messages {
		for _, b := range m.Content {
			if b["type"] == "tool_use" && b["name"] == "grep" {
				t.Fatalf("第 %d 条消息里出现了子代理的 grep 调用：子代理的过程不该进入主对话", i)
			}
		}
	}
	if len(final.Messages) != 5 { // 用户、(todo_write 调用, 结果)、(task 调用, 结果)
		t.Fatalf("主对话应该是 5 条消息，得到 %d", len(final.Messages))
	}
	// 待办在恢复会话之后还在（由历史重放出来的）。
	c.api, c.stdin = newFakeAPI(t), "/todos\n/exit\n"
	_, stdout, _ := c.run("-continue")
	if !strings.Contains(stdout, "[>] 正在调研") || !strings.Contains(stdout, "[ ] 汇报") {
		t.Fatalf("%s", stdout)
	}
}
```

## 场景 6–7：中断、崩溃

**新建 `cmd/miniagent/acceptance2_test.go`**

```go
package main

import (
	"os"
	"strings"
	"testing"
	"time"
)

// ---- 场景 6：Ctrl-C 之后继续 ----

func TestAcceptanceInterruptThenContinue(t *testing.T) {
	api := newFakeAPI(t, hangReply, textReply("好的，继续"))
	c := newCLI(t, api)
	type result struct {
		code           int
		stdout, stderr string
	}
	done := make(chan result, 1)
	go func() {
		code, stdout, stderr := c.run("-p", "做点事")
		done <- result{code, stdout, stderr}
	}()
	select {
	case <-api.arrived: // 请求到了服务器，服务器不回答
	case <-time.After(10 * time.Second):
		t.Fatal("请求没有到达服务器")
	}
	c.interrupt <- struct{}{} // 用户按了 Ctrl-C
	var res result
	select {
	case res = <-done:
	case <-time.After(10 * time.Second):
		t.Fatal("Ctrl-C 之后程序没有退出")
	}
	if res.code != exitInterrupted || !strings.Contains(res.stderr, "已中断") {
		t.Fatalf("%+v", res)
	}
	// 再恢复：模型看到自己上一轮被打断了，而不是莫名其妙地少了一句。
	if code, _, stderr := c.run("-p", "-continue", "继续"); code != 0 {
		t.Fatalf("%d %s", code, stderr)
	}
	req := api.requests()[1]
	if len(req.Messages) != 3 || !strings.Contains(req.text(1), "用户中断了这次回答") || !strings.Contains(req.text(2), "继续") {
		t.Fatalf("%d 条消息: %q", len(req.Messages), req.text(1))
	}
}

// ---- 场景 7：进程崩溃，会话文件末尾有半行 ----

func TestAcceptanceCrashedSessionIsRepaired(t *testing.T) {
	api := newFakeAPI(t, textReply("好"), textReply("还在"), textReply("三"))
	c := newCLI(t, api)
	if code, _, stderr := c.run("-p", "第一句"); code != 0 {
		t.Fatalf("%d %s", code, stderr)
	}
	files := c.sessions()
	if len(files) != 1 {
		t.Fatal(files)
	}
	// 模拟写到一半进程被杀：末尾有一行没写完（没有换行）。
	f, err := os.OpenFile(files[0], os.O_APPEND|os.O_WRONLY, 0)
	if err != nil {
		t.Fatal(err)
	}
	f.WriteString(`{"type":"set","i":2,"message":{"role":"assis`)
	f.Close()

	if code, _, stderr := c.run("-p", "-continue", "第二句"); code != 0 {
		t.Fatalf("%d %s", code, stderr)
	}
	if n := len(api.requests()[1].Messages); n != 3 {
		t.Fatalf("半行应该被丢弃，其余的历史完好：得到 %d 条消息", n)
	}
	// 文件已经被修好了：再来一次，历史是连续的，没有半行夹在中间。
	if code, _, stderr := c.run("-p", "-continue", "第三句"); code != 0 {
		t.Fatalf("%d %s", code, stderr)
	}
	if n := len(api.requests()[2].Messages); n != 5 {
		t.Fatalf("得到 %d 条消息", n)
	}
	if len(c.sessions()) != 1 {
		t.Fatal("一直是同一个会话")
	}
}
```

## 运行验收

运行：

```bash
go test ./cmd/miniagent -v -count=1 -race -run 'Acceptance'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestAcceptanceInterruptThenContinue
--- PASS: TestAcceptanceInterruptThenContinue (0.02s)
=== RUN   TestAcceptanceCrashedSessionIsRepaired
--- PASS: TestAcceptanceCrashedSessionIsRepaired (0.03s)
=== RUN   TestAcceptanceFixFailingGoTest
--- PASS: TestAcceptanceFixFailingGoTest (1.11s)
=== RUN   TestAcceptanceLongSessionCompactsAndStaysCompact
--- PASS: TestAcceptanceLongSessionCompactsAndStaysCompact (1.05s)
=== RUN   TestAcceptanceSkillByUserAndByModel
--- PASS: TestAcceptanceSkillByUserAndByModel (0.05s)
=== RUN   TestAcceptanceHookBlocksDangerousCommandEvenInBypass
--- PASS: TestAcceptanceHookBlocksDangerousCommandEvenInBypass (0.03s)
=== RUN   TestAcceptanceSubAgentKeepsMainContextCleanAndTodosSurviveResume
--- PASS: TestAcceptanceSubAgentKeepsMainContextCleanAndTodosSurviveResume (0.03s)
PASS
ok  	example.com/miniagent/cmd/miniagent	3.333s
```

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./... -race -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniagent/agent	8.043s
ok  	example.com/miniagent/cmd/miniagent	3.639s
ok  	example.com/miniagent/llm	1.172s
```

## 接上真实 API 之前：冒烟清单

整门课的 Agent 从来没有对着真实的 Anthropic API 跑过——所有的“模型”都是剧本。我能保证的是：**我们发出去的请求和我们能解析的响应，与官方文档描述的格式一致，自洽，并且被测试固定下来了。** 我不能保证的是：真实服务器对每个细节都买账。第一次用真实密钥时，按顺序检查下面这些，每一项都对应一个具体的风险：

1. **最小的一问**：`go run ./cmd/miniagent -p -json "只回答 OK"`。
    - 期望：`is_error` 为 false，`usage.input_tokens` > 0。
    - 如果报 `404` / `not_found_error`：模型名不对 → `-model` 或 `MINIAGENT_MODEL` 指定你账号可用的模型（`defaultModel` 是 需核对 的）。
    - 如果报 `400`：看错误体里指出的字段。最常见的嗅疑：工具 schema（`todo_write` 的嵌套对象最复杂）、`cache_control` 的位置。
2. **一次工具调用**：在一个临时目录里放一个 `hello.txt`，`-p "读一下 hello.txt 的第一行"`。stderr 应该出现 `● read_file(hello.txt)`。
3. **提示词缓存**：进入交互模式，连续问两个问题，然后 `/cost`。第二轮之后缓存命中率应该 > 0。
    - 如果一直是 0：不是错误，但意味着省不了钱。最可能的原因是静态前缀（工具定义 + 基础提示词）没有达到该模型的**最小可缓存长度**（各模型不同，需核对）；其次是前缀里混进了每次都变的内容（检查 `/context`）。
4. **估算 vs 精确计数**：`/context` 和 `/context exact` 对比。差距在 20% 以内是正常的；差得很远就调 `EstimateTokens`。
5. **上下文窗口**：`/context` 显示的窗口大小是否与你的模型一致？不一致用 `-context-window` 或设置文件改。
6. **手动压缩**：多聊几轮后 `/compact`，检查摘要是否保住了你的目标和未完成的事。
7. **中断**：模型正在输出时按 Ctrl-C，应该立刻停下，再发一句话它能接着聊。
8. **按需**：写一个技能试 `/名字`；配一个 PreToolUse 钩子试拦截；有 minibox 和 rootfs 的话试沙箱（先单独跑一次 `TestSandboxWithRealMinibox`）。

## 已知的局限（也是下一步的练习）

| 缺的东西 | 为什么现在没有 | 怎么加 |
| --- | --- | --- |
| 并行工具执行 | 串行更简单，批准提示不会交错 | `runTools` 里并行执行"全是只读"的那批调用 |
| 并行子代理 | 同上，还涉及用量记账的竞争 | 给 `account` 加锁，`OnProgress` 加前缀区分来源 |
| 项目目录的"信任"提示 | 现在用 `-trust-project` 一刀切 | 首次进入目录时询问并记住 |
| `@文件` 引用、图片输入 | 超出"最小" | 在 `Turn` 里展开 `@path`，加 image 块 |
| MCP 工具 | 需要实现 MCP 客户端 | 一个 `Tool` 的实现，转发到 MCP 服务器 |
| 扩展思考（thinking） | 块类型已支持并原样回传，但没有请求参数和显示 | `Request` 加 `Thinking` 配置，REPL 里折叠显示 |
| 终端里渲染 Markdown | 纯文本输出已经够用 | 在 `OnText` 前加一个流式渲染器 |
| 把 `bash` 之外的工具也放进沙箱 | 文件工具靠路径检查，不靠内核隔离 | 让文件工具通过沙箱里的辅助进程执行 |
| 对话分支 / 回滚到某一轮 | 日志是追加式的，可以做 | `Truncate`  • 新会话 |

**你现在拥有的**：一个约 49 个源文件、6600 行（另有约 6600 行测试）、**只依赖标准库**的编程助手，有流式输出、9 个工具、权限与沙箱、会话持久化与恢复、两级上下文压缩、技能、钩子、待办和子代理，每一块都有测试，而且你能解释每一行为什么在那里。

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 以为测试全绿就等于能连真实 API | 整门课从未联网调用过真实 Anthropic API；模型名、`cache_control` 最小长度、窗口大小、错误文案都**需核对**，先跑冒烟清单 |
| 把项目级技能和 `MINIAGENT.md` 当成无害的文本 | 它们会进提示词，不可信仓库可借此注入；没有逐项信任提示，`-trust-project` 全有或全无 |
| 以为沙箱保护了所有工具 | 只有 `bash` 被沙箱化；钩子和文件工具在宿主机上跑 |
| 沙箱工作区挂的是真实目录 | 沙箱里 `rm -rf .` 会真的删掉；上线前备份或用副本 |
| 验收测试依赖外部网络或固定时间 | 不稳定；场景全部用本机 `httptest` 与真实本地命令 |

## 思考题

1. （原理）验收场景和端到端测试的区别是什么？
2. （变形）如果让你再加第 8 个验收场景，你会选什么？为什么？
3. （场景）冒烟清单第一步跑出 `404 not_found_error`，最可能是什么？
4. （设计）为什么“已知限制表”要写进课程，而不只是代码注释？

## 艾宾浩斯复习区

**次日**：口述七个验收场景各自覆盖哪几课。

**第 4 天**：背出已知限制表的前 5 条，并说明哪些必须在接真实 API 前核对。

- 答案要点（先自己做，再看答案）
    1. 端到端验证“链路通”；验收场景验证“任务做成”——站在用户的角度，以最终结果（测试变绿、文件内容、会话文件）判断。
    2. 例如“在沙箱里让 Agent 修一个依赖外部命令的测试”，把 A.19 也纳入验收；选标准是覆盖尚未被任何场景走过的课。
    3. 模型名不对（默认名需核对）；用 `-model` 或 `MINIAGENT_MODEL` 改成当前可用的名字。
    4. 使用者做决策时看的是文档；把限制放在显眼处，才能避免把教学实现当成生产方案。

> ⚠️
>
> **需核对**：**从未对真实 Anthropic API 联网调用过**。cgroup v2 与 arm64 syscall 号未验证；真实 minibox 沙箱 bash 仅在本地验证过一次；PID 1 信号转发没有单独验证。以上均请按课内清单自行核对。
>
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 Anthropic API 的字段、模型名、窗口大小、缓存规则以官方文档为准，来源链接未逐条在线核对。

---

上一篇：[A.20 组装：settings.json、命令行与主程序](A.20-%E7%BB%84%E8%A3%85%EF%BC%9Asettings.json%E3%80%81%E5%91%BD%E4%BB%A4%E8%A1%8C%E4%B8%8E%E4%B8%BB%E7%A8%8B%E5%BA%8F.md)　｜　下一篇：[6.1a 读懂 go.mod、go.sum 与模块版本选择](../../../foundations/go-basics/6-tooling/6.1a-%E8%AF%BB%E6%87%82-go.mod%E3%80%81go.sum-%E4%B8%8E%E6%A8%A1%E5%9D%97%E7%89%88%E6%9C%AC%E9%80%89%E6%8B%A9.md)
