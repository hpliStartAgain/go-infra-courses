# A.11 会话持久化：追加式 JSONL 日志、恢复与崩溃修复

> 必修 ｜ 建议 120 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 A · P0 必修｜预计 120 分钟｜前置：A.10｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

把会话存到磁盘并能恢复（`-continue`、`/resume`）。格式用**追加式 JSONL**：追加一行最坏只丢最后一行，不像“整体重写一个 JSON”那样崩溃就全毁。难点是历史不只会追加，还会**合并最后一条用户消息、回滚、被中断标记**，所以 Agent 每次改历史都要通知日志；测试用“跑一遍真实对话，再从文件恢复，要求与内存逐字节一致”一条断言覆盖所有变化。

## 为什么要有这一课（和你的工作的联系）

追加式日志是数据库 WAL、Kafka、Loki chunk 共有的思想。会话 ID 来自用户输入、必须校验字符集防路径穿越，也是你做任何“按名字读文件”的接口时都要守的规矩。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `11-a11`。

**这一课做什么。** 现在对话只活在内存里：退出就没了，崩溃也没了。要让 Agent 真正能"明天接着干"，需要把会话存到磁盘，并能恢复（`--continue`、`/resume`）。

**存储格式：追加式 JSONL（每行一个 JSON）。** 为什么不是"整个历史存成一个 JSON 文件"？

- 每轮对话都要整个重写，历史越长越慢；
- 写到一半崩溃，**整个文件**损坏，什么都救不回来；
- 追加一行只是在文件末尾加字节：最坏情况只丢最后一行，前面完好无损。

这是日志类存储的通用套路（数据库的 WAL、Kafka 都是这个思想）。

**难点：历史不只是追加。** 在 Agent 里，历史会这样变化：

1. 追加一条消息（常见）；
2. **把用户的新输入合并进最后一条用户消息**（A.5：上一轮停在工具结果之后时）——最后一条消息的内容变了；
3. **回滚**：模型调用失败，`restore` 把历史退回到调用之前（A.5）；
4. 之后（A.14）还有压缩：整段历史被摘要替换。

纯追加的日志表达不了 2、3。我们的办法是让日志记录的是**操作**而不是消息快照，只有三种：

```
{"t":"set","i":3,"m":{...}}    # 把第 3 条消息设为 m，并丢掉第 3 条之后的所有消息
{"t":"truncate","n":3}         # 只保留前 3 条
{"t":"reset"}                  # 清空
```

读的时候按顺序重放这些操作，得到的就是内存里当时的状态。`set` 的"同时丢掉后面的"这个语义很关键：回滚之后再追加，天然就覆盖了被回滚的部分，不需要额外处理。文件的第一行是 `meta`（会话 ID、目录、模型、时间）。未知类型的行直接忽略——以后加新类型时旧版本程序不会崩（A.14 就要加 `compact`）。

**可靠性的几个细节：**

- 每条记录**一次 `Write` 调用**写完（带结尾换行）。文件以 `O_APPEND` 打开，内核保证每次追加都写在末尾；
- **读到末尾没有换行的残片就丢弃**——那是上次崩溃写了一半的行。而且重新打开准备继续追加之前，必须先把文件**截断回最后一个完整行的末尾**，否则新的一行会粘在残片后面，把两行都毁了；
- **中间**某一行损坏则报错并指出行号，不去猜——如果静默跳过，历史的含义可能已经变了；
- 序号对不上（`i` 比当前长度还大，说明中间丢了记录）也报错；
- 一行可能很大（工具输出最多 100KB，A.5），所以不用 `bufio.Scanner`（有行长上限），用 `ReadBytes('\n')`；
- 文件权限 `0600`、目录 `0700`：对话里可能有源码和密钥；
- **写盘失败不能让 Agent 停下来**：会话记录是辅助功能，磁盘满了用户的对话还要继续。记下第一个错误，之后不再写，让界面提示一次。

**第 1 步：日志格式与重放。**

**新建 `agent/journal.go`**

```go
package agent

import (
	"bufio"
	"bytes"
	"encoding/json"
	"fmt"
	"io"
	"time"

	"example.com/miniagent/llm"
)

// Journal 记录对话历史的变化。Agent 在每次修改 Messages 之后调用它。
type Journal interface {
	// Set 把第 i 条消息设为 m，并丢弃第 i 条之后的所有消息。
	Set(i int, m llm.Message)
	// Truncate 只保留前 n 条消息。
	Truncate(n int)
	// Reset 清空历史。
	Reset()
}

// Meta 是会话的基本信息，写在日志的第一行。
type Meta struct {
	ID    string    `json:"id"`
	Cwd   string    `json:"cwd"`
	Model string    `json:"model"`
	At    time.Time `json:"at"`
}

type metaEntry struct {
	T string `json:"t"`
	Meta
}

type setEntry struct {
	T string      `json:"t"`
	I int         `json:"i"`
	M llm.Message `json:"m"`
}

type truncEntry struct {
	T string `json:"t"`
	N int    `json:"n"`
}

// Replayed 是重放日志的结果。
type Replayed struct {
	Messages []llm.Message
	Meta     Meta
	// Good 是最后一个完整行结束的字节偏移。其后的内容是崩溃留下的残片。
	Good int64
}

// Replay 按顺序重放日志。末尾没有换行的残片会被丢弃；中间损坏的行返回错误。
func Replay(r io.Reader) (Replayed, error) {
	br := bufio.NewReaderSize(r, 64*1024)
	var res Replayed
	var off int64
	for n := 1; ; n++ {
		line, err := br.ReadBytes('\n')
		if err == io.EOF {
			return res, nil // 剩下的（可能为空）是没写完的残片
		}
		if err != nil {
			return res, err
		}
		off += int64(len(line))
		if len(bytes.TrimSpace(line)) > 0 {
			if err := res.apply(line); err != nil {
				return res, fmt.Errorf("第 %d 行: %w", n, err)
			}
		}
		res.Good = off
	}
}

func (r *Replayed) apply(line []byte) error {
	var head struct {
		T string `json:"t"`
	}
	if err := json.Unmarshal(line, &head); err != nil {
		return fmt.Errorf("不是合法的 JSON: %v", err)
	}
	switch head.T {
	case "meta":
		var e metaEntry
		if err := json.Unmarshal(line, &e); err != nil {
			return err
		}
		r.Meta = e.Meta
	case "set":
		var e setEntry
		if err := json.Unmarshal(line, &e); err != nil {
			return err
		}
		if e.I < 0 || e.I > len(r.Messages) {
			return fmt.Errorf("消息序号 %d 超出了当前长度 %d（日志缺了中间的记录）", e.I, len(r.Messages))
		}
		r.Messages = append(r.Messages[:e.I], e.M)
	case "truncate":
		var e truncEntry
		if err := json.Unmarshal(line, &e); err != nil {
			return err
		}
		if e.N < 0 {
			return fmt.Errorf("truncate 的长度 %d 不合法", e.N)
		}
		if e.N < len(r.Messages) {
			r.Messages = r.Messages[:e.N]
		}
	case "reset":
		r.Messages = nil
	}
	return nil // 未知类型：忽略，向前兼容
}

// RepairTail 修复“进程在工具执行到一半时退出”留下的历史：最后一条助手消息里的 tool_use 没有结果，
// 就补上错误结果。API 要求每个 tool_use 都有 tool_result，不修复的话这个会话永远无法继续。
func RepairTail(msgs []llm.Message) ([]llm.Message, bool) {
	n := len(msgs)
	if n == 0 || msgs[n-1].Role != llm.Assistant {
		return msgs, false
	}
	var blocks []llm.Block
	for _, u := range msgs[n-1].ToolUses() {
		blocks = append(blocks, llm.ToolResult(u.ID, "会话在这个工具执行的过程中被中断了（程序退出或崩溃）：它可能没有执行，也可能只执行了一部分。继续之前请先检查现场的实际状态。", true))
	}
	if len(blocks) == 0 {
		return msgs, false
	}
	return append(msgs, llm.Message{Role: llm.User, Content: blocks}), true
}
```

**第 2 步：Agent 在每次修改历史时通知日志。** 要通知的地方恰好是上面列的几种变化：追加用户输入（可能是合并）、追加助手消息、追加工具结果、追加中断标记，以及 `restore` 回滚。注意回滚时如果有"被合并过的最后一条消息"，要用 `Set` 把它恢复成合并之前的样子。

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
// NoCache 为 true 时不给消息打缓存断点（用于不支持提示词缓存的后端）。
NoCache bool
```

新：

```go
// NoCache 为 true 时不给消息打缓存断点（用于不支持提示词缓存的后端）。
NoCache bool
// Journal 记录历史的每次变化（会话持久化），可以为 nil。
Journal Journal
```

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
func (a *Agent) restore(c checkpoint) {
	a.Messages = a.Messages[:c.n]
	if c.last != nil {
		a.Messages[c.n-1] = *c.last
	}
}
```

新：

```go
func (a *Agent) restore(c checkpoint) {
	a.Messages = a.Messages[:c.n]
	if c.last != nil {
		a.Messages[c.n-1] = *c.last
	}
	if a.Journal != nil {
		a.Journal.Truncate(c.n)
		if c.last != nil { // 最后一条可能被合并过，要恢复成合并之前的样子
			a.Journal.Set(c.n-1, *c.last)
		}
	}
}

// changed 通知日志：第 i 条消息是新的（或被改过）。
func (a *Agent) changed(i int) {
	if a.Journal != nil {
		a.Journal.Set(i, a.Messages[i])
	}
}
```

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	if n := len(a.Messages); n > 0 && a.Messages[n-1].Role == llm.User {
		a.Messages[n-1].Content = append(append([]llm.Block(nil), a.Messages[n-1].Content...), b)
		return
	}
	a.Messages = append(a.Messages, llm.Message{Role: llm.User, Content: []llm.Block{b}})
}
```

新：

```go
	if n := len(a.Messages); n > 0 && a.Messages[n-1].Role == llm.User {
		a.Messages[n-1].Content = append(append([]llm.Block(nil), a.Messages[n-1].Content...), b)
		a.changed(n - 1)
		return
	}
	a.Messages = append(a.Messages, llm.Message{Role: llm.User, Content: []llm.Block{b}})
	a.changed(len(a.Messages) - 1)
}
```

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
a.Messages = append(a.Messages, resp.Message)
```

新：

```go
a.Messages = append(a.Messages, resp.Message)
a.changed(len(a.Messages) - 1)
```

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
a.Messages = append(a.Messages, llm.Message{Role: llm.User, Content: results})
```

新：

```go
a.Messages = append(a.Messages, llm.Message{Role: llm.User, Content: results})
a.changed(len(a.Messages) - 1)
```

**修改 `agent/agent.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	a.Messages = append(a.Messages, llm.AssistantText(text))
}
```

新：

```go
	a.Messages = append(a.Messages, llm.AssistantText(text))
	a.changed(len(a.Messages) - 1)
}
```

**第 3 步：会话存储。** `Store` 管一个目录下的所有会话文件，`Session` 是一个打开着的、可以追加的会话（它实现 `Journal`）。

- **按项目分目录**：`~/.miniagent/projects/<项目键>/`。项目键由工作目录变换而来；只把非字母数字换成 `-` 会冲突（`/a-b` 和 `/a/b` 变成同一个），所以再附上路径哈希的前 4 个字节；
- **会话 ID** 形如 `20261016-120345-a1b2c3`：时间前缀便于肉眼辨认，随机后缀避免同一秒创建的冲突。`Create` 用 `O_EXCL`，万一撞了就报错而不是覆盖别人的文件；
- **ID 来自用户输入**（`/resume xxx`、`--resume xxx`），拼进路径之前必须校验只含 `[A-Za-z0-9_-]`，否则 `../../etc/passwd` 就能让你读写任意文件；
- `Open` 的流程：读 → 重放 → 把文件截断回 `Good` → 修复尾部残缺的工具调用（并把修复写回日志）→ 校验配对 → 以追加方式重新打开；
- `List` 按最近修改时间倒序，标题取第一条用户消息的前 50 个字。

**新建 `agent/session.go`**

```go
package agent

import (
	"crypto/rand"
	"crypto/sha256"
	"encoding/hex"
	"encoding/json"
	"fmt"
	"os"
	"path/filepath"
	"regexp"
	"sort"
	"strings"
	"sync"
	"time"

	"example.com/miniagent/llm"
)

var validID = regexp.MustCompile(`^[A-Za-z0-9_-]+$`)

// projectKey 把工作目录变成可以做目录名的字符串。附上路径哈希是为了避免 /a-b 和 /a/b 冲突。
func projectKey(cwd string) string {
	var sb strings.Builder
	for _, r := range cwd {
		if r < 128 && (r >= 'a' && r <= 'z' || r >= 'A' && r <= 'Z' || r >= '0' && r <= '9') {
			sb.WriteRune(r)
		} else {
			sb.WriteByte('-')
		}
	}
	s := sb.String()
	if len(s) > 60 {
		s = s[len(s)-60:]
	}
	sum := sha256.Sum256([]byte(cwd))
	return s + "-" + hex.EncodeToString(sum[:4])
}

// Store 管理一个目录下的会话文件。
type Store struct {
	Dir string
	Cwd string // 新建会话时记进 meta
	// Now 返回当前时间，测试里可以替换。
	Now func() time.Time
}

// ProjectStore 返回 home 下对应 cwd 项目的会话存储。
func ProjectStore(home, cwd string) *Store {
	return &Store{Dir: filepath.Join(home, ".miniagent", "projects", projectKey(cwd)), Cwd: cwd}
}

func (s *Store) now() time.Time {
	if s.Now != nil {
		return s.Now()
	}
	return time.Now()
}

func (s *Store) path(id string) (string, error) {
	if !validID.MatchString(id) {
		return "", fmt.Errorf("会话 ID %q 不合法（只能包含字母、数字、下划线和短横线）", id)
	}
	return filepath.Join(s.Dir, id+".jsonl"), nil
}

// Session 是一个打开着的会话日志。写入失败不会影响 Agent：记下第一个错误，之后不再写。
type Session struct {
	Meta Meta

	mu   sync.Mutex
	f    *os.File
	err  error
	path string
}

// Create 新建一个会话。
func (s *Store) Create(model string) (*Session, error) {
	if err := os.MkdirAll(s.Dir, 0o700); err != nil {
		return nil, err
	}
	var rnd [3]byte
	if _, err := rand.Read(rnd[:]); err != nil {
		return nil, err
	}
	now := s.now()
	meta := Meta{ID: now.Format("20060102-150405") + "-" + hex.EncodeToString(rnd[:]), Cwd: s.Cwd, Model: model, At: now}
	p, err := s.path(meta.ID)
	if err != nil {
		return nil, err
	}
	f, err := os.OpenFile(p, os.O_CREATE|os.O_EXCL|os.O_WRONLY|os.O_APPEND, 0o600)
	if err != nil {
		return nil, err
	}
	sess := &Session{Meta: meta, f: f, path: p}
	sess.write(metaEntry{"meta", meta})
	return sess, sess.Err()
}

// Open 读取并恢复一个已有的会话，返回可继续追加的 Session 和它的历史。
func (s *Store) Open(id string) (*Session, []llm.Message, error) {
	p, err := s.path(id)
	if err != nil {
		return nil, nil, err
	}
	data, err := os.ReadFile(p)
	if err != nil {
		if os.IsNotExist(err) {
			return nil, nil, fmt.Errorf("找不到会话 %s", id)
		}
		return nil, nil, err
	}
	res, err := Replay(strings.NewReader(string(data)))
	if err != nil {
		return nil, nil, fmt.Errorf("会话 %s 已损坏: %w", id, err)
	}
	if res.Good < int64(len(data)) { // 丢掉崩溃留下的残片，否则新的一行会粘在它后面
		if err := os.Truncate(p, res.Good); err != nil {
			return nil, nil, err
		}
	}
	f, err := os.OpenFile(p, os.O_WRONLY|os.O_APPEND, 0o600)
	if err != nil {
		return nil, nil, err
	}
	sess := &Session{Meta: res.Meta, f: f, path: p}
	msgs, repaired := RepairTail(res.Messages)
	if repaired {
		sess.Set(len(msgs)-1, msgs[len(msgs)-1])
	}
	if err := llm.CheckPairing(msgs); err != nil {
		f.Close()
		return nil, nil, fmt.Errorf("会话 %s 的历史不合法，无法恢复: %v", id, err)
	}
	return sess, msgs, nil
}

func (s *Session) write(v any) {
	s.mu.Lock()
	defer s.mu.Unlock()
	if s.err != nil {
		return
	}
	b, err := json.Marshal(v)
	if err == nil {
		_, err = s.f.Write(append(b, '\n')) // 一次 Write 写完一整行
	}
	if err != nil {
		s.err = err
	}
}

// Set 实现 Journal。
func (s *Session) Set(i int, m llm.Message) { s.write(setEntry{"set", i, m}) }

// Truncate 实现 Journal。
func (s *Session) Truncate(n int) { s.write(truncEntry{"truncate", n}) }

// Reset 实现 Journal。
func (s *Session) Reset() {
	s.write(struct {
		T string `json:"t"`
	}{"reset"})
}

// Err 返回第一个写入错误，没有则为 nil。
func (s *Session) Err() error {
	s.mu.Lock()
	defer s.mu.Unlock()
	return s.err
}

// Close 关闭日志文件。
func (s *Session) Close() error { return s.f.Close() }

// Info 是会话列表里的一项。
type Info struct {
	ID       string
	Title    string
	Messages int
	Modified time.Time
	Err      string // 非空表示这个会话文件损坏
}

// List 返回所有会话，最近修改的在前。
func (s *Store) List() ([]Info, error) {
	ents, err := os.ReadDir(s.Dir)
	if os.IsNotExist(err) {
		return nil, nil
	}
	if err != nil {
		return nil, err
	}
	var out []Info
	for _, e := range ents {
		id, ok := strings.CutSuffix(e.Name(), ".jsonl")
		if !ok || !validID.MatchString(id) {
			continue
		}
		st, err := e.Info()
		if err != nil {
			continue
		}
		info := Info{ID: id, Modified: st.ModTime()}
		if f, err := os.Open(filepath.Join(s.Dir, e.Name())); err == nil {
			res, rerr := Replay(f)
			f.Close()
			if rerr != nil {
				info.Err = rerr.Error()
			}
			info.Messages = len(res.Messages)
			info.Title = titleOf(res.Messages)
		}
		out = append(out, info)
	}
	sort.Slice(out, func(i, j int) bool {
		if !out[i].Modified.Equal(out[j].Modified) {
			return out[i].Modified.After(out[j].Modified)
		}
		return out[i].ID > out[j].ID
	})
	return out, nil
}

// Latest 返回最近修改的、没有损坏的会话 ID。
func (s *Store) Latest() (string, bool) {
	infos, _ := s.List()
	for _, in := range infos {
		if in.Err == "" {
			return in.ID, true
		}
	}
	return "", false
}

// titleOf 取第一条用户文本消息的前 50 个字作为标题。
func titleOf(msgs []llm.Message) string {
	for _, m := range msgs {
		if m.Role != llm.User {
			continue
		}
		for _, b := range m.Content {
			if b.Type == llm.TypeText && strings.TrimSpace(b.Text) != "" {
				return oneLine(b.Text, 50)
			}
		}
	}
	return "（空会话）"
}
```

**第 4 步：把会话接进 REPL。** 三个入口：

- 启动时 `StartSession("")` 新建、`StartSession("latest")` 接着最近的一个、`StartSession(id)` 恢复指定的（这就是后面 `--continue` / `--resume` 的底层）；
- `/sessions` 列出本项目的会话；`/resume [id]` 切换到另一个会话（不给 id 就是最近的）；
- `/clear` 现在要**开一个新会话**，而不只是清空内存：旧会话的文件原样保留，以后还能 `/resume` 回去。

切换会话时要先关掉旧的日志文件，再把 `Agent.Messages` 和 `Agent.Journal` 一起换掉——两个必须同时换，否则新历史会被写进旧文件。

**新建 `agent/repl_sessions.go`**

```go
package agent

import (
	"context"
	"errors"
	"fmt"
	"strings"

	"example.com/miniagent/llm"
)

// attach 切换到 sess：关闭旧会话，换上新的历史和日志。
func (r *REPL) attach(sess *Session, msgs []llm.Message) {
	if r.Session != nil {
		r.Session.Close()
	}
	r.Session = sess
	r.Agent.Messages = msgs
	r.Agent.Journal = sess
}

// StartSession 启动时调用：resume 为 "" 新建会话，"latest" 恢复最近的，其他当作会话 ID。
func (r *REPL) StartSession(resume string) error {
	if r.Sessions == nil {
		return errors.New("没有配置会话存储")
	}
	if resume == "latest" {
		id, ok := r.Sessions.Latest()
		if !ok {
			r.Printf("没有可以恢复的会话，开始一个新会话\n")
			resume = ""
		} else {
			resume = id
		}
	}
	if resume != "" {
		return r.resume(resume)
	}
	return r.newSession()
}

func (r *REPL) newSession() error {
	sess, err := r.Sessions.Create(r.Agent.Model)
	if err != nil {
		return err
	}
	r.attach(sess, nil)
	return nil
}

func (r *REPL) resume(id string) error {
	sess, msgs, err := r.Sessions.Open(id)
	if err != nil {
		return err
	}
	r.attach(sess, msgs)
	r.Printf("已恢复会话 %s（%d 条消息）\n", id, len(msgs))
	return nil
}

// newConversation 开始一段新对话：有会话存储就新开一个会话文件，旧的原样保留。
func (r *REPL) newConversation() error {
	r.Agent.Messages = nil
	if r.Sessions != nil {
		if err := r.newSession(); err != nil {
			return err
		}
	}
	r.Printf("已开始新对话\n")
	return nil
}

func sessionCommands() []Command {
	return []Command{
		{"sessions", "列出本项目的历史会话", func(_ context.Context, r *REPL, _ string) error {
			if r.Sessions == nil {
				return errors.New("没有配置会话存储")
			}
			infos, err := r.Sessions.List()
			if err != nil {
				return err
			}
			if len(infos) == 0 {
				r.Printf("还没有历史会话\n")
				return nil
			}
			var sb strings.Builder
			for i, in := range infos {
				if i == 15 {
					fmt.Fprintf(&sb, "  …… 还有 %d 个更早的会话\n", len(infos)-15)
					break
				}
				cur := " "
				if r.Session != nil && r.Session.Meta.ID == in.ID {
					cur = "*"
				}
				if in.Err != "" {
					fmt.Fprintf(&sb, " %s %s  （已损坏: %s）\n", cur, in.ID, in.Err)
					continue
				}
				fmt.Fprintf(&sb, " %s %s  %s  %3d 条  %s\n", cur, in.ID, in.Modified.Format("01-02 15:04"), in.Messages, in.Title)
			}
			r.Printf("本项目的会话（* 是当前会话）:\n%s用 /resume <ID> 恢复其中一个\n", sb.String())
			return nil
		}},
		{"resume", "恢复历史会话: /resume [ID]，不写 ID 就是最近的", func(_ context.Context, r *REPL, args string) error {
			if r.Sessions == nil {
				return errors.New("没有配置会话存储")
			}
			if args == "" {
				args = "latest"
				if cur := r.Session; cur != nil { // 最近的一个很可能就是当前会话，跳过它
					infos, _ := r.Sessions.List()
					args = ""
					for _, in := range infos {
						if in.ID != cur.Meta.ID && in.Err == "" {
							args = in.ID
							break
						}
					}
					if args == "" {
						r.Printf("没有别的会话可以恢复\n")
						return nil
					}
				}
			}
			return r.StartSession(args)
		}},
	}
}
```

**修改 `agent/repl.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
// Prompt 是提示符，默认 "> "。
Prompt string
```

新：

```go
// Prompt 是提示符，默认 "> "。
Prompt string
// Sessions 是会话存储，nil 表示不保存会话。
Sessions *Store
// Session 是当前打开着的会话。
Session *Session
```

**修改 `agent/repl.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
for _, c := range builtinCommands() {
	r.Register(c)
}
return r
```

新：

```go
for _, c := range append(builtinCommands(), sessionCommands()...) {
	r.Register(c)
}
return r
```

**修改 `agent/repl.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
r.Agent.Messages = nil
r.Printf("已清空对话\n")
return nil
```

新：

```go
return r.newConversation()
```

运行：

```bash
go build ./...
```

没有任何输出，就表示通过。

**第 5 步：更新 A.9 的测试。** `/clear` 现在的提示语变了（"已开始新对话"），`/help` 里多了两个命令。

**修改 `agent/repl_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
if !strings.Contains(got, "输入 ") || a.Model != "claude-test" || a.Permissions.Mode != ModePlan || len(a.Messages) != 0 {
```

新：

```go
if !strings.Contains(got, "已开始新对话") || !strings.Contains(got, "输入 ") || a.Model != "claude-test" || a.Permissions.Mode != ModePlan || len(a.Messages) != 0 {
```

**修改 `agent/repl_test.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
for _, want := range []string{"当前模型: claude-test", "当前权限模式: plan", "未知的权限模式", "工具: read_file,", "未知命令 /nope", "/help", "/clear", "已清空对话"} {
```

新：

```go
for _, want := range []string{"当前模型: claude-test", "当前权限模式: plan", "未知的权限模式", "工具: read_file,", "未知命令 /nope", "/help", "/clear", "/sessions", "/resume"} {
```

**第 6 步：写测试。** 核心思路：**让 Agent 带着日志跑一遍真实的对话，然后从文件里恢复，要求恢复出来的历史与内存里的逐字节一致**。这条断言同时覆盖了追加、合并、回滚、中断四种变化——任何一处漏了通知，两边就对不上。

**新建 `agent/session_test.go`**

```go
package agent

import (
	"context"
	"encoding/json"
	"errors"
	"os"
	"path/filepath"
	"strings"
	"testing"
	"time"

	"example.com/miniagent/llm"
)

func newStore(t *testing.T) *Store {
	t.Helper()
	return &Store{Dir: filepath.Join(t.TempDir(), "sessions"), Cwd: "/proj"}
}

func jsonOf(v any) string {
	b, _ := json.Marshal(v)
	return string(b)
}

// reload 重新打开会话，要求恢复出来的历史和内存里的完全一致。
func reload(t *testing.T, st *Store, sess *Session, want []llm.Message) []llm.Message {
	t.Helper()
	got, err := func() ([]llm.Message, error) {
		s2, msgs, err := st.Open(sess.Meta.ID)
		if err == nil {
			s2.Close()
		}
		return msgs, err
	}()
	if err != nil {
		t.Fatal(err)
	}
	if jsonOf(got) != jsonOf(want) {
		t.Fatalf("恢复的历史和内存里的不一致:\n恢复 %s\n内存 %s", jsonOf(got), jsonOf(want))
	}
	return got
}

func TestSessionRoundTripThroughAgent(t *testing.T) {
	st := newStore(t)
	sess, err := st.Create("claude-test")
	if err != nil {
		t.Fatal(err)
	}
	f := newFiles(t, map[string]string{"a.txt": "hello\n"})
	a, _ := newAgent(
		llm.SayAndCall("读一下", "read_file", `{"path":"a.txt"}`),
		llm.Say("内容是 hello"),
		llm.Say("好的"),
	)
	a.Tools = NewRegistry(ReadFileTool(f))
	a.Journal = sess
	ctx := context.Background()
	if _, err := a.Send(ctx, "看看 a.txt"); err != nil {
		t.Fatal(err)
	}
	if _, err := a.Send(ctx, "谢谢"); err != nil {
		t.Fatal(err)
	}
	if len(a.Messages) != 6 {
		t.Fatalf("%d", len(a.Messages))
	}
	reload(t, st, sess, a.Messages)
	if sess.Err() != nil {
		t.Fatal(sess.Err())
	}
}

func TestSessionStaysConsistentAcrossRollbackAndMerge(t *testing.T) {
	st := newStore(t)
	sess, _ := st.Create("m")
	f := newFiles(t, map[string]string{"a.txt": "x"})
	a, _ := newAgent(
		llm.CallTool("read_file", `{"path":"a.txt"}`),
		llm.Step{Err: errors.New("网络断了")}, // 工具执行完之后模型调用失败 → 回滚
		llm.Step{Err: errors.New("还是不行")}, // 用户再说一句（合并进最后一条用户消息）→ 又失败 → 回滚并恢复被合并的那条
		llm.Say("这次好了"),
	)
	a.Tools = NewRegistry(ReadFileTool(f))
	a.Journal = sess
	ctx := context.Background()
	_, _ = a.Send(ctx, "读文件")
	reload(t, st, sess, a.Messages)
	_, _ = a.Send(ctx, "继续")
	if got := reload(t, st, sess, a.Messages); len(got) != 3 || len(got[2].Content) != 1 {
		t.Fatalf("回滚后被合并的那条消息应该恢复原样: %s", jsonOf(got))
	}
	if _, err := a.Send(ctx, "再来"); err != nil {
		t.Fatal(err)
	}
	got := reload(t, st, sess, a.Messages)
	if len(got) != 4 || len(got[2].Content) != 2 {
		t.Fatalf("成功之后：用户的文本合并进了工具结果那条消息: %s", jsonOf(got))
	}
	mustValid(t, a)
}

func TestSessionKeepsInterruptedAnswer(t *testing.T) {
	st := newStore(t)
	sess, _ := st.Create("m")
	a, _ := newAgent(llm.Step{Text: "我想说", Wait: true})
	a.Journal = sess
	ctx, cancel := context.WithCancel(context.Background())
	go func() { time.Sleep(50 * time.Millisecond); cancel() }()
	_, _ = a.Send(ctx, "hello")
	got := reload(t, st, sess, a.Messages)
	if len(got) != 2 || !strings.Contains(got[1].Text(), "[用户中断了这次回答]") {
		t.Fatalf("%s", jsonOf(got))
	}
}

func TestOpenDropsTornLastLineAndKeepsAppending(t *testing.T) {
	st := newStore(t)
	sess, _ := st.Create("m")
	sess.Set(0, llm.UserText("第一句"))
	sess.Set(1, llm.AssistantText("回答"))
	sess.Close()
	p := filepath.Join(st.Dir, sess.Meta.ID+".jsonl")
	// 模拟崩溃：最后一行只写了一半，没有换行。
	f, _ := os.OpenFile(p, os.O_APPEND|os.O_WRONLY, 0o600)
	f.WriteString(`{"t":"set","i":2,"m":{"role":"us`)
	f.Close()

	s2, msgs, err := st.Open(sess.Meta.ID)
	if err != nil {
		t.Fatal(err)
	}
	if len(msgs) != 2 {
		t.Fatalf("残片应该被丢弃: %d", len(msgs))
	}
	// 继续追加：新记录不能粘在残片后面。
	s2.Set(2, llm.UserText("第二句"))
	s2.Close()
	_, msgs, err = st.Open(sess.Meta.ID)
	if err != nil || len(msgs) != 3 || msgs[2].Text() != "第二句" {
		t.Fatalf("追加之后文件应该仍然合法: %v %s", err, jsonOf(msgs))
	}
	data, _ := os.ReadFile(p)
	if strings.Contains(string(data), `"role":"us{`) || !strings.HasSuffix(string(data), "\n") {
		t.Fatalf("残片没被清掉:\n%s", data)
	}
}

func TestOpenRejectsCorruptionInTheMiddle(t *testing.T) {
	st := newStore(t)
	sess, _ := st.Create("m")
	sess.Set(0, llm.UserText("a"))
	sess.Close()
	p := filepath.Join(st.Dir, sess.Meta.ID+".jsonl")
	f, _ := os.OpenFile(p, os.O_APPEND|os.O_WRONLY, 0o600)
	f.WriteString("这不是 JSON\n")
	f.WriteString(`{"t":"set","i":1,"m":{"role":"assistant","content":[{"type":"text","text":"x"}]}}` + "\n")
	f.Close()
	if _, _, err := st.Open(sess.Meta.ID); err == nil || !strings.Contains(err.Error(), "第 3 行") {
		t.Fatalf("中间损坏要报错并指出行号: %v", err)
	}
	// 序号对不上：缺了中间的记录。
	sess2, _ := st.Create("m")
	sess2.Set(5, llm.UserText("跳号"))
	sess2.Close()
	if _, _, err := st.Open(sess2.Meta.ID); err == nil || !strings.Contains(err.Error(), "超出了当前长度") {
		t.Fatalf("%v", err)
	}
}

func TestReplayIgnoresUnknownEntryTypes(t *testing.T) {
	log := `{"t":"meta","id":"x","cwd":"/p","model":"m","at":"2026-10-16T00:00:00Z"}
{"t":"future-feature","whatever":1}
{"t":"set","i":0,"m":{"role":"user","content":[{"type":"text","text":"hi"}]}}
`
	res, err := Replay(strings.NewReader(log))
	if err != nil || len(res.Messages) != 1 || res.Meta.ID != "x" || res.Good != int64(len(log)) {
		t.Fatalf("%v %+v", err, res)
	}
}

func TestOpenRepairsHalfFinishedToolCall(t *testing.T) {
	st := newStore(t)
	sess, _ := st.Create("m")
	sess.Set(0, llm.UserText("跑个命令"))
	sess.Set(1, llm.Message{Role: llm.Assistant, Content: []llm.Block{
		{Type: llm.TypeToolUse, ID: "t1", Name: "bash", Input: json.RawMessage(`{"command":"make"}`)},
		{Type: llm.TypeToolUse, ID: "t2", Name: "bash", Input: json.RawMessage(`{"command":"make test"}`)},
	}})
	sess.Close() // 进程在工具执行的过程中崩了：有 tool_use，没有 tool_result

	s2, msgs, err := st.Open(sess.Meta.ID)
	if err != nil {
		t.Fatal(err)
	}
	s2.Close()
	if len(msgs) != 3 || llm.CheckPairing(msgs) != nil {
		t.Fatalf("应该补上结果: %s", jsonOf(msgs))
	}
	for _, b := range msgs[2].Content {
		if !b.IsError || !strings.Contains(b.Content, "中断") {
			t.Fatalf("%+v", b)
		}
	}
	// 修复被写回了日志：再打开一次，不需要再修复，长度一样。
	s3, again, err := st.Open(sess.Meta.ID)
	if err != nil || len(again) != 3 || jsonOf(again) != jsonOf(msgs) {
		t.Fatalf("%v %s", err, jsonOf(again))
	}
	s3.Close()
}

func TestStoreListLatestAndIDValidation(t *testing.T) {
	st := newStore(t)
	var ids []string
	for i, title := range []string{"最早的会话", "中间的会话", strings.Repeat("很长的标题", 20)} {
		sess, _ := st.Create("m")
		sess.Set(0, llm.UserText(title))
		sess.Close()
		ids = append(ids, sess.Meta.ID)
		ts := time.Now().Add(time.Duration(i-10) * time.Hour)
		_ = os.Chtimes(filepath.Join(st.Dir, sess.Meta.ID+".jsonl"), ts, ts)
	}
	// 一个损坏的会话文件：出现在列表里并标记损坏，但 Latest 会跳过它。
	_ = os.WriteFile(filepath.Join(st.Dir, "broken.jsonl"), []byte("garbage\n"), 0o600)
	future := time.Now().Add(time.Hour)
	_ = os.Chtimes(filepath.Join(st.Dir, "broken.jsonl"), future, future)
	_ = os.WriteFile(filepath.Join(st.Dir, "notes.txt"), []byte("x"), 0o600) // 不是会话，忽略

	infos, err := st.List()
	if err != nil || len(infos) != 4 {
		t.Fatalf("%v %+v", err, infos)
	}
	if infos[0].ID != "broken" || infos[0].Err == "" || infos[1].ID != ids[2] || infos[3].ID != ids[0] {
		t.Fatalf("顺序应该是最近修改的在前: %+v", infos)
	}
	if infos[1].Messages != 1 || len([]rune(infos[1].Title)) > 51 || !strings.HasSuffix(infos[1].Title, "…") {
		t.Fatalf("标题应该截短: %q", infos[1].Title)
	}
	if id, ok := st.Latest(); !ok || id != ids[2] {
		t.Fatalf("Latest 应该跳过损坏的: %q %v", id, ok)
	}

	for _, bad := range []string{"../escape", "a/b", "", "x y", "..", "a.b"} {
		if _, _, err := st.Open(bad); err == nil || !strings.Contains(err.Error(), "不合法") {
			t.Errorf("ID %q 应该被拒绝: %v", bad, err)
		}
	}
	if _, _, err := st.Open("nope"); err == nil || !strings.Contains(err.Error(), "找不到") {
		t.Fatalf("%v", err)
	}
	empty := &Store{Dir: filepath.Join(t.TempDir(), "none")}
	if infos, err := empty.List(); err != nil || infos != nil {
		t.Fatal("目录不存在时列表应该是空的，不是错误")
	}
	if _, ok := empty.Latest(); ok {
		t.Fatal("没有会话")
	}
}

func TestSessionFilePermissionsAndProjectKey(t *testing.T) {
	st := newStore(t)
	sess, _ := st.Create("m")
	sess.Close()
	d, _ := os.Stat(st.Dir)
	f, _ := os.Stat(filepath.Join(st.Dir, sess.Meta.ID+".jsonl"))
	if d.Mode().Perm() != 0o700 || f.Mode().Perm() != 0o600 {
		t.Fatalf("对话里可能有密钥，权限要收紧: dir=%v file=%v", d.Mode().Perm(), f.Mode().Perm())
	}
	a, b := projectKey("/a-b"), projectKey("/a/b")
	if a == b || !strings.HasPrefix(a, "-a-b-") {
		t.Fatalf("/a-b 和 /a/b 不能冲突: %s %s", a, b)
	}
	if k := projectKey("/home/用户/项目"); strings.ContainsAny(k, "/用户项目") {
		t.Fatal(k)
	}
	if got := ProjectStore("/home/u", "/w/p").Dir; !strings.HasPrefix(got, "/home/u/.miniagent/projects/") {
		t.Fatal(got)
	}
}

func TestWriteFailureDoesNotStopTheAgent(t *testing.T) {
	st := newStore(t)
	sess, _ := st.Create("m")
	a, _ := newAgent(llm.Say("一"), llm.Say("二"))
	a.Journal = sess
	sess.Close() // 模拟磁盘出问题：之后所有写入都会失败
	if _, err := a.Send(context.Background(), "hi"); err != nil {
		t.Fatalf("会话记录失败不该影响对话: %v", err)
	}
	if sess.Err() == nil {
		t.Fatal("应该记下写入错误")
	}
	if _, err := a.Send(context.Background(), "again"); err != nil {
		t.Fatal(err)
	}
}

// ---- REPL ----

func TestREPLSessionsResumeAndClear(t *testing.T) {
	st := newStore(t)
	run := func(input string, steps ...llm.Step) (*REPL, *Agent, string) {
		a, _ := newAgent(steps...)
		var out syncBuf
		r := NewREPL(a, strings.NewReader(input), &out)
		r.Sessions = st
		return r, a, out.String()
	}
	// 第一次运行：聊一句。
	r1, a1, _ := run("")
	if err := r1.StartSession(""); err != nil {
		t.Fatal(err)
	}
	a1.Provider = llm.NewScript(llm.Say("你好呀"))
	_ = r1.handle(context.Background(), "你好")
	first := r1.Session.Meta.ID
	r1.Session.Close()

	// 第二次运行：恢复最近的会话，历史回来了，接着聊。
	var out2 syncBuf
	a2, _ := newAgent(llm.Say("记得"))
	r2 := NewREPL(a2, strings.NewReader(""), &out2)
	r2.Sessions = st
	if err := r2.StartSession("latest"); err != nil {
		t.Fatal(err)
	}
	if len(a2.Messages) != 2 || a2.Messages[0].Text() != "你好" || r2.Session.Meta.ID != first {
		t.Fatalf("%s", jsonOf(a2.Messages))
	}
	_ = r2.handle(context.Background(), "还记得吗")
	if len(a2.Messages) != 4 {
		t.Fatal(len(a2.Messages))
	}

	// /clear 开新会话，旧的保留；/sessions 能看到两个；/resume 切回去。
	_ = r2.handle(context.Background(), "/clear")
	second := r2.Session.Meta.ID
	if second == first || len(a2.Messages) != 0 {
		t.Fatal("/clear 应该新开一个会话")
	}
	_ = r2.handle(context.Background(), "/sessions")
	if got := out2.String(); !strings.Contains(got, first) || !strings.Contains(got, "你好") || !strings.Contains(got, "* "+second) {
		t.Fatalf("%s", got)
	}
	_ = r2.handle(context.Background(), "/resume") // 不写 ID：跳过当前会话，恢复最近的另一个
	if r2.Session.Meta.ID != first || len(a2.Messages) != 4 {
		t.Fatalf("resume 之后: %s, %d 条", r2.Session.Meta.ID, len(a2.Messages))
	}
	// 恢复之后继续写，仍然写进同一个文件，并且可以再次恢复。
	a2.Provider = llm.NewScript(llm.Say("又一句"))
	_ = r2.handle(context.Background(), "继续")
	r2.Session.Close()
	_, msgs, err := st.Open(first)
	if err != nil || len(msgs) != 6 {
		t.Fatalf("%v %d", err, len(msgs))
	}
	// 没有会话可恢复 / ID 不对。
	if err := r2.handle(context.Background(), "/resume ../../x"); err == nil || !strings.Contains(err.Error(), "不合法") {
		t.Fatalf("非法 ID 应该报错: %v", err)
	}
}

func TestREPLStartSessionLatestWithNoSessions(t *testing.T) {
	var out syncBuf
	a, _ := newAgent()
	r := NewREPL(a, strings.NewReader(""), &out)
	r.Sessions = newStore(t)
	if err := r.StartSession("latest"); err != nil || r.Session == nil || !strings.Contains(out.String(), "没有可以恢复") {
		t.Fatalf("%v %q", err, out.String())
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
go test ./agent -v -count=1 -race -run 'Session|OpenDrops|OpenRejects|Replay|OpenRepairs|StoreList|WriteFailure|REPLSessions|REPLStart'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestAlwaysAllowRemembersWithinSession
--- PASS: TestAlwaysAllowRemembersWithinSession (0.00s)
=== RUN   TestSessionRoundTripThroughAgent
--- PASS: TestSessionRoundTripThroughAgent (0.01s)
=== RUN   TestSessionStaysConsistentAcrossRollbackAndMerge
--- PASS: TestSessionStaysConsistentAcrossRollbackAndMerge (0.01s)
=== RUN   TestSessionKeepsInterruptedAnswer
--- PASS: TestSessionKeepsInterruptedAnswer (0.05s)
=== RUN   TestOpenDropsTornLastLineAndKeepsAppending
--- PASS: TestOpenDropsTornLastLineAndKeepsAppending (0.00s)
=== RUN   TestOpenRejectsCorruptionInTheMiddle
--- PASS: TestOpenRejectsCorruptionInTheMiddle (0.00s)
=== RUN   TestReplayIgnoresUnknownEntryTypes
--- PASS: TestReplayIgnoresUnknownEntryTypes (0.00s)
=== RUN   TestOpenRepairsHalfFinishedToolCall
--- PASS: TestOpenRepairsHalfFinishedToolCall (0.01s)
=== RUN   TestStoreListLatestAndIDValidation
--- PASS: TestStoreListLatestAndIDValidation (0.01s)
=== RUN   TestSessionFilePermissionsAndProjectKey
--- PASS: TestSessionFilePermissionsAndProjectKey (0.00s)
=== RUN   TestWriteFailureDoesNotStopTheAgent
--- PASS: TestWriteFailureDoesNotStopTheAgent (0.00s)
=== RUN   TestREPLSessionsResumeAndClear
--- PASS: TestREPLSessionsResumeAndClear (0.01s)
=== RUN   TestREPLStartSessionLatestWithNoSessions
--- PASS: TestREPLStartSessionLatestWithNoSessions (0.00s)
PASS
ok  	example.com/miniagent/agent	1.169s
```

运行：

```bash
go test ./... -race -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniagent/agent	4.963s
ok  	example.com/miniagent/llm	1.164s
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 整个历史存成一个 JSON 文件，每轮重写 | 越写越慢；写到一半崩溃，整个文件损坏 |
| 日志只记“追加”，漏掉合并/回滚/中断 | 恢复出来的历史与内存不一致；一条“内存与文件逐字节一致”的断言能抓到所有遗漏 |
| 把非字母数字换成 `-` 作为项目目录名 | `/a-b` 和 `/a/b` 冲突；要再附上路径哈希 |
| 会话 ID 不校验就拼进路径 | `--resume ../../etc/passwd` 读写任意文件；只允许 `[A-Za-z0-9_-]` |
| `Create` 不用 `O_EXCL` | 同一秒创建两个会话时覆盖别人的文件 |
| 切换会话时只换 `Messages` 不换 `Journal`（或反过来） | 新历史写进旧文件 |
| 崩溃后文件末尾是半行 JSON，恢复时直接报错 | 应该丢弃残缺的最后一行并修复，前面的内容完好 |

## 思考题

1. （原理）为什么追加比重写更安全？最坏情况分别是什么？
2. （变形）如果用户的新输入被“合并进最后一条用户消息”，日志里怎么表达？
3. （场景）进程被 `kill -9` 在写一行的中途。下次 `--continue` 会发生什么？
4. （设计）`/clear` 为什么要“开新会话”而不是清空旧文件？

## 艾宾浩斯复习区

**次日**：解释 JSONL 追加式日志相对“整体 JSON”的三个优势，以及它需要通知日志的 4 种历史变化。

**第 4 天**：写出会话文件的存放路径规则（项目键如何生成、为什么要哈希）和会话 ID 的格式与校验。

- 答案要点（先自己做，再看答案）
    1. 追加最坏丢最后一行，之前的字节没动过；重写时崩溃可能让整个文件半新半旧。这就是日志类存储的通用套路。
    2. 用一条“替换最后一条消息”的记录（`Set`）；回放时按序应用。回滚合并时也要用 `Set` 恢复成合并前的样子。
    3. `Open` 发现末尾残缺行，丢弃并截断修复，从最后一条完整记录恢复；最多丢失最后一次未完成的写入。
    4. 旧会话文件原样保留，以后还能 `/resume` 回去；清空文件是不可逆的数据丢失。

> ⚠️
>
> **需核对**：文件系统语义在 Linux 实测；`fsync` 策略为教学简化，掉电一致性未做严格验证。会话文件含完整对话（可能包含代码和密钥片段），注意备份与权限。
>
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 Anthropic API 的字段、模型名、窗口大小、缓存规则以官方文档为准，来源链接未逐条在线核对。

---

上一篇：[A.10 系统提示词、项目记忆（MINIAGENT.md）与提示词缓存](A.10-%E7%B3%BB%E7%BB%9F%E6%8F%90%E7%A4%BA%E8%AF%8D%E3%80%81%E9%A1%B9%E7%9B%AE%E8%AE%B0%E5%BF%86%EF%BC%88MINIAGENT.md%EF%BC%89%E4%B8%8E%E6%8F%90%E7%A4%BA%E8%AF%8D%E7%BC%93%E5%AD%98.md)　｜　下一篇：[A.12 Token 计量：知道上下文还剩多少](A.12-Token-%E8%AE%A1%E9%87%8F%EF%BC%9A%E7%9F%A5%E9%81%93%E4%B8%8A%E4%B8%8B%E6%96%87%E8%BF%98%E5%89%A9%E5%A4%9A%E5%B0%91.md)
