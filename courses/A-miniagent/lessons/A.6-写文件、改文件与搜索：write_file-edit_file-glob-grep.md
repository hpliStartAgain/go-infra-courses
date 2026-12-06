# A.6 写文件、改文件与搜索：write_file / edit_file / glob / grep

> 必修 ｜ 建议 120 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 A · P0 必修｜预计 120 分钟｜前置：A.5｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

补齐“写代码”的四个工具：`write_file`（原子写入：临时文件→fsync→改权限→rename）、`edit_file`（`old_string` 必须唯一）、`glob`（自己实现 `**`）、`grep`。贯穿的规则是**先读后改，且读过之后文件没变**：这能同时防止“凭记忆覆盖”和“基于过期内容修改”。

## 为什么要有这一课（和你的工作的联系）

`rename` 原子替换配置文件的套路，你在写 Prometheus 规则、nginx 配置的发布脚本时都应该用。“要求读过且没变才允许写”这条乐观并发控制，和 etcd/k8s 的 resourceVersion 是同一个思想。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `06-a6`。

**这一课做什么。** 上一课 Agent 能读文件了。要真正"写代码"，还需要三类能力：**改文件**（`write_file`、`edit_file`）、**按名字找文件**（`glob`）、**按内容找代码**（`grep`）。它们看着简单，但每个都有几条"不踩就不知道"的规则，我们逐条做进去并用测试钉住。

**第 1 步：原子写入。** 直接 `os.WriteFile` 有两个问题：写到一半进程被杀或磁盘满，文件就变成半截；以及它会把已有文件的权限改掉（比如可执行脚本 0755 变成 0644）。正确做法是 **写临时文件 → fsync → 改权限 → rename**。`rename` 在同一个文件系统内是原子的：别人要么看到旧文件，要么看到新文件，不会看到半截。临时文件必须建在**目标文件的同一目录**，否则 `rename` 会跨文件系统失败。

**新建 `agent/atomic.go`**

```go
package agent

import (
	"os"
	"path/filepath"
)

// writeFileAtomic 原子地把 data 写到 path：写临时文件，再 rename 覆盖。
// 出错时临时文件会被清理，原文件保持不变。
func writeFileAtomic(path string, data []byte, mode os.FileMode) (err error) {
	tmp, err := os.CreateTemp(filepath.Dir(path), ".miniagent-*.tmp")
	if err != nil {
		return err
	}
	defer func() {
		if err != nil {
			tmp.Close()
			os.Remove(tmp.Name())
		}
	}()
	if _, err = tmp.Write(data); err != nil {
		return err
	}
	if err = tmp.Chmod(mode); err != nil {
		return err
	}
	if err = tmp.Sync(); err != nil {
		return err
	}
	if err = tmp.Close(); err != nil {
		return err
	}
	return os.Rename(tmp.Name(), path)
}
```

**第 2 步：write_file 与 edit_file，以及"先读后改"规则。**

模型改文件有两个典型事故：

1. **凭记忆改**：它没读过文件，凭印象写了一份"新版本"覆盖进去，把文件里它不知道的内容全丢了；
2. **改了过期的内容**：它读过文件，但读完之后用户（或者编辑器、格式化工具）改了这个文件，它还按旧内容去改，把用户的修改冲掉。

对策是同一个机制：`read_file` 时记下文件的修改时间和大小；写已有文件时，**要求读过，并且读过之后没变**。新文件不受限制。我们在上一课已经把"读过的记录"放进了 `Files`，这里加上检查。

`edit_file` 的设计比 `write_file` 更重要，因为大部分修改都是局部的：只传 `old_string`（要被替换的原文）和 `new_string`，比重写整个文件省 token，也不容易误伤别处。规则：

- `old_string` 必须在文件里**恰好出现一次**；出现多次就报错并告诉模型出现了几次，让它多带几行上下文，或者显式设 `replace_all`；
- 找不到时要提示最常见的原因：**把 read_file 输出里的行号和制表符也抄进去了**；
- `old_string` 不能为空（空串匹配所有位置）；`old_string` 和 `new_string` 相同是无意义的修改，也报错；
- 成功后返回修改发生的行号，让模型有个确认。

**新建 `agent/edit.go`**

```go
package agent

import (
	"context"
	"fmt"
	"os"
	"path/filepath"
	"strings"
)

// checkFresh 检查"已有文件 path 是读过的，并且读过之后没被改过"。
func (f *Files) checkFresh(path string, st os.FileInfo) error {
	f.mu.Lock()
	s, ok := f.read[path]
	f.mu.Unlock()
	rel := f.WS.Rel(path)
	if !ok {
		return fmt.Errorf("%s 已经存在，但你还没有读过它。修改已有文件之前必须先用 read_file 读它", rel)
	}
	if !st.ModTime().Equal(s.mod) || st.Size() != s.size {
		return fmt.Errorf("%s 在你读过它之后被修改了（可能是用户或其他程序改的）。请重新 read_file，基于最新内容再修改", rel)
	}
	return nil
}

type writeInput struct {
	Path    string `json:"path"`
	Content string `json:"content"`
}

// WriteFileTool 创建文件，或者整个覆盖已有文件。
func WriteFileTool(f *Files) Tool {
	return NewTool(
		"write_file",
		"创建新文件，或者用 content 整个覆盖已有文件。覆盖已有文件前必须先 read_file 读过它。只改一小部分时请用 edit_file，不要重写整个文件。父目录不存在会自动创建。",
		`{"type":"object","properties":{"path":{"type":"string","description":"文件路径"},"content":{"type":"string","description":"完整的文件内容"}},"required":["path","content"]}`,
		nil,
		func(in writeInput) string { return in.Path },
		func(ctx context.Context, in writeInput) (string, error) { return f.writeFile(in) },
	)
}

func (f *Files) writeFile(in writeInput) (string, error) {
	path, err := f.WS.Resolve(in.Path)
	if err != nil {
		return "", err
	}
	mode := os.FileMode(0o644)
	verb := "创建"
	switch st, err := os.Stat(path); {
	case err == nil:
		if st.IsDir() {
			return "", fmt.Errorf("%s 是目录，不能当文件写", f.WS.Rel(path))
		}
		if err := f.checkFresh(path, st); err != nil {
			return "", err
		}
		mode, verb = st.Mode().Perm(), "覆盖"
	case !os.IsNotExist(err):
		return "", err
	}
	if err := os.MkdirAll(filepath.Dir(path), 0o755); err != nil {
		return "", err
	}
	if err := writeFileAtomic(path, []byte(in.Content), mode); err != nil {
		return "", err
	}
	f.noteRead(path) // 我们自己写的，当前内容就是最新的；接着再 edit 不用重新读
	return fmt.Sprintf("已%s %s（%d 行，%d 字节）", verb, f.WS.Rel(path), strings.Count(in.Content, "\n")+btoi(in.Content != "" && !strings.HasSuffix(in.Content, "\n")), len(in.Content)), nil
}

func btoi(b bool) int {
	if b {
		return 1
	}
	return 0
}

type editInput struct {
	Path       string `json:"path"`
	OldString  string `json:"old_string"`
	NewString  string `json:"new_string"`
	ReplaceAll bool   `json:"replace_all"`
}

// EditFileTool 把文件里的一段原文替换成新文本。
func EditFileTool(f *Files) Tool {
	return NewTool(
		"edit_file",
		"在已有文件里把 old_string 替换成 new_string。修改前必须先 read_file 读过该文件。old_string 必须和文件内容逐字一致（包括缩进和空白；read_file 输出里的行号和制表符不是文件内容，不要抄进来），并且在文件里恰好出现一次；要么多带几行上下文让它唯一，要么设 replace_all=true 替换所有出现的位置。",
		`{"type":"object","properties":{"path":{"type":"string","description":"文件路径"},"old_string":{"type":"string","description":"要被替换的原文，必须在文件里唯一"},"new_string":{"type":"string","description":"替换后的新文本，必须与 old_string 不同"},"replace_all":{"type":"boolean","description":"替换所有出现的位置，默认 false"}},"required":["path","old_string","new_string"]}`,
		nil,
		func(in editInput) string { return in.Path },
		func(ctx context.Context, in editInput) (string, error) { return f.editFile(in) },
	)
}

func (f *Files) editFile(in editInput) (string, error) {
	if in.OldString == "" {
		return "", fmt.Errorf("old_string 不能为空；要创建文件请用 write_file")
	}
	if in.OldString == in.NewString {
		return "", fmt.Errorf("old_string 和 new_string 相同，这不是一次修改")
	}
	path, err := f.WS.Resolve(in.Path)
	if err != nil {
		return "", err
	}
	st, err := os.Stat(path)
	if err != nil {
		if os.IsNotExist(err) {
			return "", fmt.Errorf("文件不存在: %s（要创建文件请用 write_file）", f.WS.Rel(path))
		}
		return "", err
	}
	if st.IsDir() {
		return "", fmt.Errorf("%s 是目录", f.WS.Rel(path))
	}
	if err := f.checkFresh(path, st); err != nil {
		return "", err
	}
	data, err := os.ReadFile(path)
	if err != nil {
		return "", err
	}
	s := string(data)
	n := strings.Count(s, in.OldString)
	switch {
	case n == 0:
		return "", fmt.Errorf("在 %s 里找不到 old_string。它必须和文件内容逐字一致，包括缩进和空白；注意 read_file 输出里的行号和制表符不属于文件内容", f.WS.Rel(path))
	case n > 1 && !in.ReplaceAll:
		return "", fmt.Errorf("old_string 在 %s 里出现了 %d 次，无法确定改哪一处。请多带几行上下文让它唯一，或者设 replace_all=true 全部替换", f.WS.Rel(path), n)
	}
	line := 1 + strings.Count(s[:strings.Index(s, in.OldString)], "\n")
	limit := 1
	if in.ReplaceAll {
		limit = -1
	}
	out := strings.Replace(s, in.OldString, in.NewString, limit)
	if err := writeFileAtomic(path, []byte(out), st.Mode().Perm()); err != nil {
		return "", err
	}
	f.noteRead(path)
	if in.ReplaceAll && n > 1 {
		return fmt.Sprintf("已编辑 %s：替换了 %d 处（第一处在第 %d 行）", f.WS.Rel(path), n, line), nil
	}
	return fmt.Sprintf("已编辑 %s：第 %d 行", f.WS.Rel(path), line), nil
}
```

**第 3 步：glob 与 grep。** 模型对一个陌生项目的第一反应是"先看看有什么"。这两个工具就是它的眼睛：`glob` 按**文件名**找，`grep` 按**内容**找。

设计要点：

- **`** `要自己实现。** 标准库` path.Match `的  *不跨目录，也没有 。我们把模式和路径都按` / `切成段，逐段匹配，遇到  就尝试匹配零段、一段、多段（递归）。`src/**/a.go `能匹配` src/a.go`，也能匹配` src/x/y/a.go`；
- **跳过 `.git` 和 `node_modules`**：里面文件极多，几乎没有搜索价值，会把结果淹没；
- **不跟随符号链接**：`filepath.WalkDir` 本来就不进入符号链接目录，我们再只处理"普通文件"，这样搜索不会逃出工作区；
- **结果要有上限**，超出时明说"还有更多"，让模型自己缩小范围，而不是悄悄给它残缺的结果；
- **没有匹配也要说清楚**，空输出会让模型怀疑工具坏了；
- grep 跳过二进制文件和超大文件；单行输出截断；输出的路径是**相对工作区根的路径**，可以直接传给 `read_file`；
- 搜索中途要能响应取消（每个文件前检查 `ctx`）。

**新建 `agent/search.go`**

```go
package agent

import (
	"bufio"
	"bytes"
	"context"
	"errors"
	"fmt"
	"io/fs"
	"os"
	"path"
	"path/filepath"
	"regexp"
	"strings"
)

const (
	maxSearchResults = 200
	maxGrepFileSize  = 2 << 20
	maxGrepLineChars = 300
)

var errStopWalk = errors.New("stop walk")

// FileTools 返回全部文件类工具，顺序固定（影响提示词缓存）。
func FileTools(f *Files) []Tool {
	return []Tool{ReadFileTool(f), WriteFileTool(f), EditFileTool(f), GlobTool(f), GrepTool(f)}
}

// matchGlob 判断 name（用 / 分隔的相对路径）是否匹配模式 pattern。支持 * ? [] 和跨目录的 **。
func matchGlob(pattern, name string) bool {
	return matchSegs(strings.Split(pattern, "/"), strings.Split(name, "/"))
}

func matchSegs(p, n []string) bool {
	if len(p) == 0 {
		return len(n) == 0
	}
	if p[0] == "**" {
		for i := 0; i <= len(n); i++ { // ** 匹配零段、一段或多段
			if matchSegs(p[1:], n[i:]) {
				return true
			}
		}
		return false
	}
	if len(n) == 0 {
		return false
	}
	if ok, err := path.Match(p[0], n[0]); err != nil || !ok {
		return false
	}
	return matchSegs(p[1:], n[1:])
}

func skipDir(name string) bool { return name == ".git" || name == "node_modules" }

// baseDir 解析搜索的起点目录；空表示工作区根目录。
func (f *Files) baseDir(p string) (string, error) {
	if p == "" {
		return f.WS.Root, nil
	}
	dir, err := f.WS.Resolve(p)
	if err != nil {
		return "", err
	}
	st, err := os.Stat(dir)
	if err != nil {
		return "", fmt.Errorf("目录不存在: %s", p)
	}
	if !st.IsDir() {
		return "", fmt.Errorf("%s 不是目录", p)
	}
	return dir, nil
}

// walk 遍历 base 下的普通文件（字典序），visit 返回 false 时停止。
func (f *Files) walk(ctx context.Context, base string, visit func(full, rel string) bool) error {
	err := filepath.WalkDir(base, func(p string, d fs.DirEntry, err error) error {
		if err != nil {
			return nil // 读不了的目录跳过
		}
		if ctx.Err() != nil {
			return ctx.Err()
		}
		if d.IsDir() {
			if p != base && skipDir(d.Name()) {
				return filepath.SkipDir
			}
			return nil
		}
		if !d.Type().IsRegular() { // 符号链接、设备文件等都不处理
			return nil
		}
		rel, _ := filepath.Rel(base, p)
		if !visit(p, filepath.ToSlash(rel)) {
			return errStopWalk
		}
		return nil
	})
	if errors.Is(err, errStopWalk) {
		return nil
	}
	return err
}

type globInput struct {
	Pattern string `json:"pattern"`
	Path    string `json:"path"`
}

// GlobTool 按文件名模式找文件。
func GlobTool(f *Files) Tool {
	return NewTool(
		"glob",
		"按文件名模式查找文件，返回相对工作区根目录的路径。支持 * ? [] 和 **（匹配任意层目录），例如 \"**/*.go\"、\"src/**/*_test.go\"。注意 \"*.go\" 只匹配起点目录这一层。最多返回 200 个。要看目录里有什么，用 \"*\" 或 \"dir/*\"。",
		`{"type":"object","properties":{"pattern":{"type":"string","description":"glob 模式"},"path":{"type":"string","description":"搜索的起点目录，默认是工作区根目录"}},"required":["pattern"]}`,
		func(globInput) bool { return true },
		func(in globInput) string { return in.Pattern },
		func(ctx context.Context, in globInput) (string, error) { return f.glob(ctx, in) },
	)
}

func (f *Files) glob(ctx context.Context, in globInput) (string, error) {
	if strings.TrimSpace(in.Pattern) == "" {
		return "", errors.New("pattern 不能为空")
	}
	if _, err := path.Match(strings.ReplaceAll(in.Pattern, "**", "*"), ""); err != nil {
		return "", fmt.Errorf("pattern 不合法: %v", err)
	}
	base, err := f.baseDir(in.Path)
	if err != nil {
		return "", err
	}
	var out []string
	more := false
	err = f.walk(ctx, base, func(full, rel string) bool {
		if !matchGlob(in.Pattern, rel) {
			return true
		}
		if len(out) >= maxSearchResults {
			more = true
			return false
		}
		out = append(out, f.WS.Rel(full))
		return true
	})
	if err != nil {
		return "", err
	}
	if len(out) == 0 {
		return "没有匹配的文件", nil
	}
	s := strings.Join(out, "\n") + "\n"
	if more {
		s += fmt.Sprintf("[结果超过 %d 个，只显示了前 %d 个；请缩小范围]\n", maxSearchResults, maxSearchResults)
	}
	return s, nil
}

type grepInput struct {
	Pattern    string `json:"pattern"`
	Path       string `json:"path"`
	Glob       string `json:"glob"`
	IgnoreCase bool   `json:"ignore_case"`
}

// GrepTool 按内容（正则表达式）搜索文件。
func GrepTool(f *Files) Tool {
	return NewTool(
		"grep",
		"在文件内容里搜索正则表达式（Go/RE2 语法），返回 \"相对路径:行号: 内容\"。可以用 path 限定目录，用 glob 过滤文件名（不含 / 时匹配文件名，例如 \"*.go\"；含 / 时匹配相对路径，例如 \"src/**/*.go\"）。自动跳过二进制文件、.git 和 node_modules。最多返回 200 条。",
		`{"type":"object","properties":{"pattern":{"type":"string","description":"正则表达式"},"path":{"type":"string","description":"搜索的起点目录，默认是工作区根目录"},"glob":{"type":"string","description":"只搜索文件名/路径匹配的文件"},"ignore_case":{"type":"boolean","description":"忽略大小写"}},"required":["pattern"]}`,
		func(grepInput) bool { return true },
		func(in grepInput) string { return in.Pattern },
		func(ctx context.Context, in grepInput) (string, error) { return f.grep(ctx, in) },
	)
}

func (f *Files) grep(ctx context.Context, in grepInput) (string, error) {
	if in.Pattern == "" {
		return "", errors.New("pattern 不能为空")
	}
	expr := in.Pattern
	if in.IgnoreCase {
		expr = "(?i)" + expr
	}
	re, err := regexp.Compile(expr)
	if err != nil {
		return "", fmt.Errorf("正则表达式不合法: %v（语法是 Go 的 RE2，不支持反向引用和环视）", err)
	}
	base, err := f.baseDir(in.Path)
	if err != nil {
		return "", err
	}
	var out strings.Builder
	count, more := 0, false
	err = f.walk(ctx, base, func(full, rel string) bool {
		if in.Glob != "" {
			target := rel
			if !strings.Contains(in.Glob, "/") {
				target = path.Base(rel)
			}
			if !matchGlob(in.Glob, target) {
				return true
			}
		}
		for _, m := range grepFile(full, re) {
			if count >= maxSearchResults {
				more = true
				return false
			}
			fmt.Fprintf(&out, "%s:%d: %s\n", f.WS.Rel(full), m.line, m.text)
			count++
		}
		return !more
	})
	if err != nil {
		return "", err
	}
	if count == 0 {
		return "没有匹配的内容", nil
	}
	if more {
		fmt.Fprintf(&out, "[匹配超过 %d 条，只显示了前 %d 条；请换更精确的 pattern，或用 path/glob 缩小范围]\n", maxSearchResults, maxSearchResults)
	}
	return out.String(), nil
}

type match struct {
	line int
	text string
}

// grepFile 返回文件中匹配 re 的行。二进制文件、过大的文件、读不了的文件都返回空。
func grepFile(full string, re *regexp.Regexp) []match {
	st, err := os.Stat(full)
	if err != nil || st.Size() > maxGrepFileSize {
		return nil
	}
	fh, err := os.Open(full)
	if err != nil {
		return nil
	}
	defer fh.Close()
	br := bufio.NewReader(fh)
	head, _ := br.Peek(8000)
	if bytes.IndexByte(head, 0) >= 0 {
		return nil
	}
	var ms []match
	sc := bufio.NewScanner(br)
	sc.Buffer(make([]byte, 64*1024), maxScanLine)
	for n := 1; sc.Scan(); n++ {
		line := sc.Text()
		if !re.MatchString(line) {
			continue
		}
		if r := []rune(line); len(r) > maxGrepLineChars {
			line = string(r[:maxGrepLineChars]) + "…"
		}
		ms = append(ms, match{n, strings.TrimSpace(line)})
	}
	return ms
}
```

**第 4 步：测试写和改。** 重点是那些"模型会犯的错"：没读就改、读完后被外部改了、`old_string` 不唯一、权限被改掉、残留临时文件。

**新建 `agent/edit_test.go`**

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

func readAll(t *testing.T, f *Files, p string) string {
	t.Helper()
	b, err := os.ReadFile(filepath.Join(f.WS.Root, p))
	if err != nil {
		t.Fatal(err)
	}
	return string(b)
}

// mustRead 模拟模型先读了文件。
func mustRead(t *testing.T, f *Files, p string) {
	t.Helper()
	if _, err := call(t, ReadFileTool(f), `{"path":"`+p+`"}`); err != nil {
		t.Fatal(err)
	}
}

func TestWriteFileCreatesAndOverwrites(t *testing.T) {
	f := newFiles(t, map[string]string{"old.txt": "旧内容\n"})
	wt := WriteFileTool(f)

	out, err := call(t, wt, `{"path":"pkg/deep/new.go","content":"package deep\n"}`)
	if err != nil || !strings.Contains(out, "已创建") || readAll(t, f, "pkg/deep/new.go") != "package deep\n" {
		t.Fatalf("%q %v", out, err)
	}
	t.Log(out)

	// 覆盖已有文件：没读过 → 拒绝，且文件不变。
	if _, err := call(t, wt, `{"path":"old.txt","content":"新"}`); err == nil || !strings.Contains(err.Error(), "read_file") {
		t.Fatalf("没读过就覆盖应该被拒绝: %v", err)
	}
	if readAll(t, f, "old.txt") != "旧内容\n" {
		t.Fatal("被拒绝的写入不该改动文件")
	}
	mustRead(t, f, "old.txt")
	if out, err := call(t, wt, `{"path":"old.txt","content":"新内容\n"}`); err != nil || !strings.Contains(out, "已覆盖") {
		t.Fatalf("%q %v", out, err)
	}
	// 写完立刻可以再写：我们自己写的，不算"外部修改"。
	if _, err := call(t, wt, `{"path":"old.txt","content":"又一版\n"}`); err != nil {
		t.Fatal(err)
	}
	if _, err := call(t, wt, `{"path":"pkg","content":"x"}`); err == nil || !strings.Contains(err.Error(), "目录") {
		t.Fatalf("err=%v", err)
	}
	if _, err := call(t, wt, `{"path":"../x","content":"x"}`); err == nil {
		t.Fatal("工作区外必须拒绝")
	}
}

func TestWriteFileLeavesNoTempFilesAndKeepsMode(t *testing.T) {
	f := newFiles(t, map[string]string{"run.sh": "#!/bin/sh\necho 1\n"})
	if err := os.Chmod(filepath.Join(f.WS.Root, "run.sh"), 0o755); err != nil {
		t.Fatal(err)
	}
	mustRead(t, f, "run.sh")
	if _, err := call(t, WriteFileTool(f), `{"path":"run.sh","content":"#!/bin/sh\necho 2\n"}`); err != nil {
		t.Fatal(err)
	}
	st, _ := os.Stat(filepath.Join(f.WS.Root, "run.sh"))
	if st.Mode().Perm() != 0o755 {
		t.Fatalf("可执行权限丢了: %v", st.Mode())
	}
	ents, _ := os.ReadDir(f.WS.Root)
	for _, e := range ents {
		if strings.HasSuffix(e.Name(), ".tmp") {
			t.Fatalf("残留了临时文件 %s", e.Name())
		}
	}
}

func TestStaleFileIsRejected(t *testing.T) {
	f := newFiles(t, map[string]string{"a.txt": "hello\n"})
	mustRead(t, f, "a.txt")
	// 模型读过之后，用户在编辑器里改了这个文件。
	p := filepath.Join(f.WS.Root, "a.txt")
	if err := os.WriteFile(p, []byte("hello, user edit\n"), 0o644); err != nil {
		t.Fatal(err)
	}
	future := time.Now().Add(time.Hour)
	_ = os.Chtimes(p, future, future)

	for name, tool := range map[string]struct {
		t  Tool
		in string
	}{
		"write": {WriteFileTool(f), `{"path":"a.txt","content":"x"}`},
		"edit":  {EditFileTool(f), `{"path":"a.txt","old_string":"hello","new_string":"bye"}`},
	} {
		if _, err := call(t, tool.t, tool.in); err == nil || !strings.Contains(err.Error(), "被修改") {
			t.Errorf("%s: 读过之后被外部修改，应该拒绝: %v", name, err)
		}
	}
	if readAll(t, f, "a.txt") != "hello, user edit\n" {
		t.Fatal("用户的修改被冲掉了")
	}
	// 重新读一遍就可以了。
	mustRead(t, f, "a.txt")
	if _, err := call(t, EditFileTool(f), `{"path":"a.txt","old_string":"hello","new_string":"bye"}`); err != nil {
		t.Fatal(err)
	}
}

func TestEditFile(t *testing.T) {
	src := "package a\n\nfunc One() int { return 1 }\n\nfunc Two() int { return 1 }\n"
	f := newFiles(t, map[string]string{"a.go": src})
	et := EditFileTool(f)

	// 没读过。
	if _, err := call(t, et, `{"path":"a.go","old_string":"One","new_string":"Uno"}`); err == nil || !strings.Contains(err.Error(), "read_file") {
		t.Fatalf("err=%v", err)
	}
	mustRead(t, f, "a.go")

	// 唯一匹配。
	out, err := call(t, et, `{"path":"a.go","old_string":"func One() int","new_string":"func Uno() int"}`)
	if err != nil || !strings.Contains(out, "第 3 行") {
		t.Fatalf("%q %v", out, err)
	}
	// 出现多次：报错并给出次数；文件不变。
	_, err = call(t, et, `{"path":"a.go","old_string":"return 1","new_string":"return 2"}`)
	if err == nil || !strings.Contains(err.Error(), "出现了 2 次") {
		t.Fatalf("err=%v", err)
	}
	if strings.Contains(readAll(t, f, "a.go"), "return 2") {
		t.Fatal("报错时不该改文件")
	}
	// replace_all。
	out, err = call(t, et, `{"path":"a.go","old_string":"return 1","new_string":"return 2","replace_all":true}`)
	if err != nil || !strings.Contains(out, "替换了 2 处") {
		t.Fatalf("%q %v", out, err)
	}
	if got := readAll(t, f, "a.go"); strings.Count(got, "return 2") != 2 || !strings.Contains(got, "Uno") {
		t.Fatalf("%q", got)
	}
	// 多行 old_string。
	if _, err := call(t, et, `{"path":"a.go","old_string":"func Two() int {\n\treturn 2\n}","new_string":"func Two() int { return 22 }"}`); err == nil {
		t.Fatal("文件里 Two 是单行写法，多行 old_string 应该找不到")
	}
	// 各种参数错误。
	for _, c := range []struct{ in, want string }{
		{`{"path":"a.go","old_string":"zzz","new_string":"y"}`, "找不到 old_string"},
		{`{"path":"a.go","old_string":"","new_string":"y"}`, "不能为空"},
		{`{"path":"a.go","old_string":"Uno","new_string":"Uno"}`, "相同"},
		{`{"path":"nope.go","old_string":"a","new_string":"b"}`, "文件不存在"},
		{`{"path":"../a.go","old_string":"a","new_string":"b"}`, "工作区"},
	} {
		if _, err := call(t, et, c.in); err == nil || !strings.Contains(err.Error(), c.want) {
			t.Errorf("%s: err=%v，应该包含 %q", c.in, err, c.want)
		}
	}
}

func TestEditFileHintsAboutLineNumbers(t *testing.T) {
	f := newFiles(t, map[string]string{"a.txt": "alpha\n"})
	mustRead(t, f, "a.txt")
	// 模型把 read_file 输出的行号前缀也抄进了 old_string。
	_, err := call(t, EditFileTool(f), "{\"path\":\"a.txt\",\"old_string\":\"     1\\talpha\",\"new_string\":\"beta\"}")
	if err == nil || !strings.Contains(err.Error(), "行号") {
		t.Fatalf("应该提示行号不是文件内容: %v", err)
	}
}

// 把读、改串在 Agent 循环里，确认整条链路通。
func TestAgentFixesFileWithEdit(t *testing.T) {
	f := newFiles(t, map[string]string{"greet.go": "package main\n\nfunc greet() string { return \"helo\" }\n"})
	a, _ := newAgent(
		llm.CallTool("read_file", `{"path":"greet.go"}`),
		llm.CallTool("edit_file", `{"path":"greet.go","old_string":"helo","new_string":"hello"}`),
		llm.Say("改好了"),
	)
	a.Tools = NewRegistry(FileTools(f)...)
	if _, err := a.Send(context.Background(), "修一下拼写"); err != nil {
		t.Fatal(err)
	}
	mustValid(t, a)
	if !strings.Contains(readAll(t, f, "greet.go"), `"hello"`) {
		t.Fatal("文件没被修改")
	}
}
```

**第 5 步：测试 glob 与 grep。**

**新建 `agent/search_test.go`**

```go
package agent

import (
	"fmt"
	"os"
	"path/filepath"
	"strings"
	"testing"
)

func TestMatchGlob(t *testing.T) {
	for _, c := range []struct {
		pat, name string
		want      bool
	}{
		{"*.go", "a.go", true},
		{"*.go", "src/a.go", false}, // * 不跨目录
		{"**/*.go", "a.go", true},   // ** 可以匹配零层
		{"**/*.go", "src/x/y/a.go", true},
		{"src/**/a.go", "src/a.go", true},
		{"src/**/a.go", "src/x/y/a.go", true},
		{"src/**/a.go", "lib/a.go", false},
		{"src/*/a.go", "src/a.go", false},
		{"src/*/a.go", "src/x/a.go", true},
		{"**", "a/b/c", true},
		{"a?c.txt", "abc.txt", true},
		{"[ab].txt", "c.txt", false},
		{"**/*_test.go", "pkg/x_test.go", true},
		{"**/*_test.go", "pkg/x.go", false},
	} {
		if got := matchGlob(c.pat, c.name); got != c.want {
			t.Errorf("matchGlob(%q, %q) = %v，期望 %v", c.pat, c.name, got, c.want)
		}
	}
}

func searchFixture(t *testing.T) *Files {
	return newFiles(t, map[string]string{
		"main.go":             "package main\n\nfunc main() { run() }\n",
		"run.go":              "package main\n\n// TODO: handle errors\nfunc run() {}\n",
		"run_test.go":         "package main\n\nfunc TestRun(t *testing.T) { run() }\n",
		"internal/util/u.go":  "package util\n\nfunc Helper() {} // todo: rename\n",
		"internal/util/u.txt": "helper notes\n",
		"data/blob.bin":       "TODO\x00binary",
		".git/config":         "[core] TODO\n",
		"node_modules/x/i.go": "package x // TODO\n",
		"docs/guide/intro.md": "# 介绍\nTODO 补充\n",
	})
}

func TestGlob(t *testing.T) {
	f := searchFixture(t)
	g := GlobTool(f)
	out, err := call(t, g, `{"pattern":"**/*.go"}`)
	if err != nil {
		t.Fatal(err)
	}
	if out != "internal/util/u.go\nmain.go\nrun.go\nrun_test.go\n" {
		t.Fatalf("应该包含各层的 .go 文件，不含 .git 和 node_modules: %q", out)
	}
	out, _ = call(t, g, `{"pattern":"*.go"}`)
	if out != "main.go\nrun.go\nrun_test.go\n" {
		t.Fatalf("*.go 只匹配顶层: %q", out)
	}
	// 指定起点目录：输出仍是相对工作区根的路径，可以直接传给 read_file。
	out, _ = call(t, g, `{"pattern":"*.go","path":"internal/util"}`)
	if out != "internal/util/u.go\n" {
		t.Fatalf("%q", out)
	}
	if out, _ := call(t, g, `{"pattern":"*.rs"}`); out != "没有匹配的文件" {
		t.Fatalf("%q", out)
	}
	for _, c := range []struct{ in, want string }{
		{`{"pattern":""}`, "不能为空"},
		{`{"pattern":"[a"}`, "不合法"},
		{`{"pattern":"*","path":"nope"}`, "目录不存在"},
		{`{"pattern":"*","path":"main.go"}`, "不是目录"},
		{`{"pattern":"*","path":"/etc"}`, "工作区"},
	} {
		if _, err := call(t, g, c.in); err == nil || !strings.Contains(err.Error(), c.want) {
			t.Errorf("%s: err=%v，应该包含 %q", c.in, err, c.want)
		}
	}
}

func TestGlobLimit(t *testing.T) {
	files := map[string]string{}
	for i := 0; i < 250; i++ {
		files[fmt.Sprintf("d/f%03d.txt", i)] = "x"
	}
	out, err := call(t, GlobTool(newFiles(t, files)), `{"pattern":"**/*.txt"}`)
	if err != nil {
		t.Fatal(err)
	}
	if n := strings.Count(out, "\n"); n != 201 || !strings.Contains(out, "只显示了前 200 个") {
		t.Fatalf("行数=%d，末尾=%q", n, out[max(0, len(out)-80):])
	}
}

func TestGlobDoesNotFollowSymlinks(t *testing.T) {
	f := searchFixture(t)
	outside := t.TempDir()
	_ = os.WriteFile(filepath.Join(outside, "secret.go"), []byte("package secret // TODO"), 0o644)
	_ = os.Symlink(outside, filepath.Join(f.WS.Root, "escape"))
	_ = os.Symlink(filepath.Join(outside, "secret.go"), filepath.Join(f.WS.Root, "escape.go"))
	for _, tool := range []struct {
		t  Tool
		in string
	}{
		{GlobTool(f), `{"pattern":"**/*.go"}`},
		{GrepTool(f), `{"pattern":"TODO"}`},
	} {
		out, _ := call(t, tool.t, tool.in)
		if strings.Contains(out, "secret") || strings.Contains(out, "escape") {
			t.Fatalf("%s 通过符号链接泄露了工作区外的文件: %q", tool.t.Name(), out)
		}
	}
}

func TestGrep(t *testing.T) {
	f := searchFixture(t)
	g := GrepTool(f)
	out, err := call(t, g, `{"pattern":"TODO"}`)
	if err != nil {
		t.Fatal(err)
	}
	// 命中 run.go 和 intro.md；不含 .git、node_modules、二进制文件；大小写敏感所以不含 u.go 里的 todo。
	want := "docs/guide/intro.md:2: TODO 补充\nrun.go:3: // TODO: handle errors\n"
	if out != want {
		t.Fatalf("得到 %q\n期望 %q", out, want)
	}
	out, _ = call(t, g, `{"pattern":"todo","ignore_case":true,"glob":"*.go"}`)
	if out != "internal/util/u.go:3: func Helper() {} // todo: rename\nrun.go:3: // TODO: handle errors\n" {
		t.Fatalf("%q", out)
	}
	// glob 含 / 时匹配相对路径。
	out, _ = call(t, g, `{"pattern":"func","glob":"internal/**/*.go"}`)
	if out != "internal/util/u.go:3: func Helper() {} // todo: rename\n" {
		t.Fatalf("%q", out)
	}
	out, _ = call(t, g, `{"pattern":"run\\(\\)","path":"."}`)
	if !strings.Contains(out, "main.go:3:") || !strings.Contains(out, "run_test.go:3:") {
		t.Fatalf("%q", out)
	}
	if out, _ := call(t, g, `{"pattern":"不存在的内容"}`); out != "没有匹配的内容" {
		t.Fatalf("%q", out)
	}
	if _, err := call(t, g, `{"pattern":"("}`); err == nil || !strings.Contains(err.Error(), "正则表达式不合法") {
		t.Fatalf("err=%v", err)
	}
	if _, err := call(t, g, `{"pattern":""}`); err == nil {
		t.Fatal("空 pattern 应该报错")
	}
}

func TestGrepLimitAndLongLines(t *testing.T) {
	var sb strings.Builder
	for i := 0; i < 300; i++ {
		fmt.Fprintf(&sb, "hit %d\n", i)
	}
	sb.WriteString(strings.Repeat("长", 1000) + " hit\n")
	f := newFiles(t, map[string]string{"big.txt": sb.String()})
	out, err := call(t, GrepTool(f), `{"pattern":"hit"}`)
	if err != nil {
		t.Fatal(err)
	}
	if n := strings.Count(out, "\n"); n != 201 || !strings.Contains(out, "匹配超过 200 条") {
		t.Fatalf("行数=%d", n)
	}
	f2 := newFiles(t, map[string]string{"long.txt": strings.Repeat("长", 1000) + " hit\n"})
	out, _ = call(t, GrepTool(f2), `{"pattern":"hit"}`)
	if len([]rune(out)) > 400 {
		t.Fatalf("超长行没有被截断: %d", len([]rune(out)))
	}
}

func TestSearchToolsAreReadOnly(t *testing.T) {
	f := newFiles(t, nil)
	for _, tool := range FileTools(f) {
		ro := tool.ReadOnly([]byte(`{"path":"a","pattern":"x","content":"c","old_string":"a","new_string":"b"}`))
		want := tool.Name() == "read_file" || tool.Name() == "glob" || tool.Name() == "grep"
		if ro != want {
			t.Errorf("%s: ReadOnly=%v，期望 %v", tool.Name(), ro, want)
		}
	}
	if got := strings.Join(NewRegistry(FileTools(f)...).Names(), ","); got != "read_file,write_file,edit_file,glob,grep" {
		t.Fatal(got)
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
go test ./agent -v -count=1 -run 'WriteFile|Stale|EditFile|AgentFixes|MatchGlob|Glob|Grep|SearchTools'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestWriteFileCreatesAndOverwrites
    edit_test.go:39: 已创建 pkg/deep/new.go（1 行，13 字节）
--- PASS: TestWriteFileCreatesAndOverwrites (0.01s)
=== RUN   TestWriteFileLeavesNoTempFilesAndKeepsMode
--- PASS: TestWriteFileLeavesNoTempFilesAndKeepsMode (0.00s)
=== RUN   TestStaleFileIsRejected
--- PASS: TestStaleFileIsRejected (0.00s)
=== RUN   TestEditFile
--- PASS: TestEditFile (0.00s)
=== RUN   TestEditFileHintsAboutLineNumbers
--- PASS: TestEditFileHintsAboutLineNumbers (0.00s)
=== RUN   TestAgentFixesFileWithEdit
--- PASS: TestAgentFixesFileWithEdit (0.00s)
=== RUN   TestMatchGlob
--- PASS: TestMatchGlob (0.00s)
=== RUN   TestGlob
--- PASS: TestGlob (0.01s)
=== RUN   TestGlobLimit
--- PASS: TestGlobLimit (0.10s)
=== RUN   TestGlobDoesNotFollowSymlinks
--- PASS: TestGlobDoesNotFollowSymlinks (0.01s)
=== RUN   TestGrep
--- PASS: TestGrep (0.01s)
=== RUN   TestGrepLimitAndLongLines
--- PASS: TestGrepLimitAndLongLines (0.00s)
=== RUN   TestSearchToolsAreReadOnly
--- PASS: TestSearchToolsAreReadOnly (0.00s)
PASS
ok  	example.com/miniagent/agent	0.168s
```

运行：

```bash
go test ./... -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniagent/agent	0.138s
ok  	example.com/miniagent/llm	0.120s
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 直接 `os.WriteFile` 覆盖 | 写到一半进程被杀或磁盘满，文件变成半截；还会改掉原有权限（0755 脚本变 0644） |
| 临时文件建在 `/tmp` 而不是目标文件同目录 | `rename` 跨文件系统失败（或退化为非原子） |
| `edit_file` 允许 `old_string` 出现多次时随便替换第一个 | 改错位置；应该报错并要求模型提供更多上下文，除非明确 `replace_all` |
| 模型没读过就覆盖已有文件 | 凭印象写一份新版本，文件里它不知道的内容全丢了 |
| 用 `path.Match` 实现 `**` | 它的 `*` 不跨目录，也没有 `**`；要按 `/` 分段自己匹配 |
| 搜索时不跳过 `.git`、`node_modules`，也不限制结果数 | 结果被淹没、上下文被撑爆；超出上限要明说“还有更多” |

## 思考题

1. （原理）rename 为什么是原子的？前提是什么？
2. （变形）用户在模型读文件之后、写文件之前，用编辑器保存了同一个文件。流程会怎样？
3. （场景）`edit_file` 报“出现了 3 次”，模型应该怎么办？
4. （设计）为什么新文件不受“先读后改”限制？

## 艾宾浩斯复习区

**次日**：写出原子写入的 4 步顺序，说明每一步在防什么。

**第 4 天**：解释“读过且没变”的检查记录了什么、在哪个工具里记、在哪个工具里查。

- 答案要点（先自己做，再看答案）
    1. 同一文件系统内 `rename` 要么完成要么没发生，别的进程只会看到旧文件或新文件；前提是临时文件与目标在同一文件系统（所以建在同目录）。
    2. 写入时发现修改时间/大小与读时记录不同，拒绝并提示重新读取；模型重新读后基于新内容修改，用户的改动得以保留。
    3. 把 `old_string` 扩大到包含周围上下文使其唯一；或者明确是要全部替换时使用 `replace_all`。
    4. 新文件不存在，没有可被覆盖的内容，也就没有“凭记忆覆盖”的风险；限制只针对已存在文件。

> ⚠️
>
> **需核对**：`fsync` 与 `rename` 的原子性语义在 Linux ext4/xfs 上实测假设；网络文件系统（NFS）行为不同，未验证。
>
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 Anthropic API 的字段、模型名、窗口大小、缓存规则以官方文档为准，来源链接未逐条在线核对。

---

上一篇：[A.5 工具系统与 read_file：Agent 循环真正转起来](A.5-%E5%B7%A5%E5%85%B7%E7%B3%BB%E7%BB%9F%E4%B8%8E-read_file%EF%BC%9AAgent-%E5%BE%AA%E7%8E%AF%E7%9C%9F%E6%AD%A3%E8%BD%AC%E8%B5%B7%E6%9D%A5.md)　｜　下一篇：[A.7 bash 工具：超时、进程组、输出截断与环境清理](A.7-bash-%E5%B7%A5%E5%85%B7%EF%BC%9A%E8%B6%85%E6%97%B6%E3%80%81%E8%BF%9B%E7%A8%8B%E7%BB%84%E3%80%81%E8%BE%93%E5%87%BA%E6%88%AA%E6%96%AD%E4%B8%8E%E7%8E%AF%E5%A2%83%E6%B8%85%E7%90%86.md)
