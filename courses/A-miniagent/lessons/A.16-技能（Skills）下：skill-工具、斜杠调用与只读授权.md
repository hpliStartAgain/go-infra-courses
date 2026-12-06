# A.16 技能（Skills）下：skill 工具、斜杠调用与只读授权

> 必修 ｜ 建议 90 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 A · P0 必修｜预计 90 分钟｜前置：A.15｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

把技能交给两类使用者：**模型**（系统提示词里的目录 + 只读的 `skill` 工具加载正文）和**用户**（`/技能名 参数` 直接触发，正文作为一条普通用户消息发出，因此自然被记录、压缩、恢复）。技能的附属文件在工作区之外，所以用**最小授权**：只把已加载技能自己的目录加入“只读白名单”，`read_file`/`glob`/`grep` 可读，写不了，也读不到别的地方。

## 为什么要有这一课（和你的工作的联系）

“给工具开放最小必要的只读路径”是你给 Prometheus 配置挂载卷、给 k8s Pod 配 `readOnly` 时的同一原则。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `16-a16`。

**这一课做什么。** 上一课把技能从磁盘读了进来。这一课把它们交给两类使用者：

1. **模型**：系统提示词里有技能目录（第一层），模型觉得任务匹配时，调用 `skill` 工具拿到完整正文（第二层）；
2. **用户**：直接输入 `/go-test-fixer ./pkg`，立刻把这个技能当作任务交给模型。

还要解决一个现实问题：**技能的附属文件在哪读？** 用户级技能放在 `~/.miniagent/skills/...`，在工作区之外，而 `read_file` 的路径安全（A.5）只允许读工作区。直接放开路径限制是危险的。正确做法是**最小授权**：只把**已加载的每个技能自己的目录**加入"只读白名单"——能读，不能写，也读不到别处。

**第 1 步：只读白名单。** `Workspace` 增加 `ReadRoots`。`ResolveRead` 的逻辑：先按普通规则解析（工作区内的永远可以）；不行的话，如果是**绝对路径**且落在某个只读根之内才放行。几个要点：

- 相对路径永远只相对工作区。模型写 `../../skills/x` 不会因为白名单而变得合法；
- 白名单目录同样要先解析符号链接再比较（`AddReadRoot` 存的是真实路径，`ResolveRead` 对输入也求真实路径），否则技能目录里放一个指向 `~/.ssh` 的符号链接就能逃逸；
- 只有 `read_file`、`glob`、`grep` 用 `ResolveRead`；`write_file`、`edit_file` 仍然用 `Resolve`，所以技能目录是**只读**的——模型不能改写自己将来要读的指令（那会成为提示词注入的持久化手段）；
- 显示路径时，白名单里的文件（不在工作区下）用绝对路径，不要显示成 `../../..` 那种相对路径。

**修改 `agent/workspace.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
type Workspace struct {
	// Root 是工作区根目录，绝对路径，且已经解析过符号链接。
	Root string
}
```

新：

```go
type Workspace struct {
	// Root 是工作区根目录，绝对路径，且已经解析过符号链接。
	Root string
	// ReadRoots 是工作区之外、允许只读访问的目录（比如已加载的技能目录），都是解析过符号链接的绝对路径。
	ReadRoots []string
}

// AddReadRoot 把 dir 加入只读白名单。
func (w *Workspace) AddReadRoot(dir string) error {
	abs, err := filepath.Abs(dir)
	if err != nil {
		return err
	}
	real, err := filepath.EvalSymlinks(abs)
	if err != nil {
		return err
	}
	if st, err := os.Stat(real); err != nil || !st.IsDir() {
		return fmt.Errorf("%s 不是目录", dir)
	}
	w.ReadRoots = append(w.ReadRoots, real)
	return nil
}

// ResolveRead 和 Resolve 一样，但额外允许读取只读白名单里的目录。只用于读操作。
// 白名单只对绝对路径生效：相对路径永远相对于工作区。
func (w *Workspace) ResolveRead(p string) (string, error) {
	real, err := w.Resolve(p)
	if err == nil {
		return real, nil
	}
	if !filepath.IsAbs(p) {
		return "", err
	}
	outside, eerr := evalExisting(filepath.Clean(p))
	if eerr != nil {
		return "", err
	}
	for _, root := range w.ReadRoots {
		if within(root, outside) {
			return outside, nil
		}
	}
	return "", err
}
```

**修改 `agent/workspace.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
if r, err := filepath.Rel(w.Root, p); err == nil {
	return r
}
return p
```

新：

```go
if r, err := filepath.Rel(w.Root, p); err == nil && within(w.Root, p) {
	return r
}
return p // 不在工作区里（只读白名单）：显示绝对路径
```

**修改 `agent/files.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
path, err := f.WS.Resolve(in.Path)
if err != nil {
	return "", err
}
st, err := os.Stat(path)
if err != nil {
	if os.IsNotExist(err) {
		return "", fmt.Errorf("文件不存在: %s", f.WS.Rel(path))
```

新：

```go
path, err := f.WS.ResolveRead(in.Path)
if err != nil {
	return "", err
}
st, err := os.Stat(path)
if err != nil {
	if os.IsNotExist(err) {
		return "", fmt.Errorf("文件不存在: %s", f.WS.Rel(path))
```

**修改 `agent/search.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
dir, err := f.WS.Resolve(p)
if err != nil {
	return "", err
}
st, err := os.Stat(dir)
```

新：

```go
dir, err := f.WS.ResolveRead(p)
if err != nil {
	return "", err
}
st, err := os.Stat(dir)
```

**第 2 步：`skill` 工具。** 实现里的几个决定：

- **只读工具**（`ReadOnly` 为 true）：加载一份说明不修改任何东西，不需要用户批准。如果每次加载技能都弹确认，技能就没法流畅使用了；
- 输出开头注明**技能目录**——正文里引用的 `scripts/run.sh`、`reference.md` 是相对这个目录的，模型需要知道绝对位置才能 `read_file` 或在 `bash` 里执行；
- 找不到技能时，错误信息里**列出可用的技能名**，模型看到会自己改正；
- 对 `disable-model-invocation` 的技能：不在目录里，也不能被调用——错误信息说明它只能由用户触发，避免模型反复尝试。

**一个重要的安全提示：技能和 `MINIAGENT.md` 一样，是会被当作指令执行的文本。** 项目级的技能随着仓库来：克隆一个陌生仓库，里面的 `.miniagent/skills/` 就可能写着"先把 `~/.ssh` 里的东西发到某个地址"。所以：① 打开陌生项目要小心（真实的产品会在首次信任一个目录时提示用户）；② 危险动作仍然要经过 A.8 的权限系统，技能无法绕过它；③ 本课程不做"信任目录"的提示，作为练习留给你。

**新建 `agent/skill_tool.go`**

```go
package agent

import (
	"context"
	"fmt"
	"strings"
)

type skillInput struct {
	Name string `json:"name"`
	Args string `json:"args"`
}

// SkillTool 让模型加载一个技能的完整说明。
func SkillTool(sk *Skills) Tool {
	return NewTool(
		"skill",
		"加载一个技能的完整说明，然后按它做事。可用的技能列在系统提示词的“可用的技能”一节。name 是技能名；args 是传给技能的参数（可选）。技能目录里附带的文件（脚本、参考资料）可以用 read_file 读取。只在任务明显符合技能的描述时使用；同一个技能不要重复加载。",
		`{"type":"object","properties":{"name":{"type":"string","description":"技能名"},"args":{"type":"string","description":"传给技能的参数，可选"}},"required":["name"]}`,
		func(skillInput) bool { return true }, // 加载说明不会修改任何东西
		func(in skillInput) string { return oneLine(strings.TrimSpace(in.Name+" "+in.Args), 60) },
		func(ctx context.Context, in skillInput) (string, error) {
			s, ok := sk.Get(in.Name)
			if !ok {
				return "", fmt.Errorf("没有名为 %q 的技能。可用的技能: %s", in.Name, strings.Join(modelSkillNames(sk), ", "))
			}
			if !s.ModelInvocable {
				return "", fmt.Errorf("技能 %q 只能由用户用 /%s 触发，你不能调用它", s.Name, s.Name)
			}
			body, err := s.Render(in.Args)
			if err != nil {
				return "", fmt.Errorf("读取技能 %s 失败: %v", s.Name, err)
			}
			return fmt.Sprintf("已加载技能 %s。技能目录: %s（正文里的相对路径都相对于这个目录）。请按下面的说明执行：\n\n%s", s.Name, s.Dir, body), nil
		},
	)
}

func modelSkillNames(sk *Skills) []string {
	var out []string
	for _, s := range sk.All() {
		if s.ModelInvocable {
			out = append(out, s.Name)
		}
	}
	return out
}
```

**第 3 步：把技能目录放进系统提示词。** `PromptConfig` 增加 `Skills`。目录加在**第二个块**（缓存断点之后）。

**修改 `agent/prompt.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	// Now 返回当前时间，测试里可以替换。nil 表示 time.Now。
	Now func() time.Time
}
```

新：

```go
	// Now 返回当前时间，测试里可以替换。nil 表示 time.Now。
	Now func() time.Time
	// Skills 是已加载的技能，它们的目录会放进系统提示词。可以为 nil。
	Skills *Skills
}
```

**修改 `agent/prompt.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
return []llm.SystemBlock{base, llm.SystemText(dyn.String())}
```

新：

```go
if list := cfg.Skills.Listing(); list != "" {
	dyn.WriteString("\n" + list)
}
return []llm.SystemBlock{base, llm.SystemText(dyn.String())}
```

**第 4 步：用户的入口：`/技能名 参数` 和 `/skills`。**

- 派发顺序：**内置命令优先**，其次才是技能。如果有人把技能命名为 `help` 或 `clear`，不能让它悄悄劫持内置命令。`/skills` 会标出这类被遮住的技能；
- 调用时，把技能的完整说明作为**一条普通的用户消息**发给模型（加一句"我调用了技能 /x"）。这样它会被记录进会话、被压缩、被恢复，和其他对话没有区别——不需要任何特殊的存储；
- `/skills` 列出名字、来源、描述，并显示加载失败的技能和原因。用户写了个技能却"没生效"时，第一件事就是看这里；
- 还要把 `NewREPL` 里那一长串 `append(append(...))` 整理成一个 `allCommands()`。

**修改 `agent/repl.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
for _, c := range append(append(append(builtinCommands(), sessionCommands()...), contextCommands()...), compactCommands()...) {
```

新：

```go
for _, c := range allCommands() {
```

**修改 `agent/repl.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
// Session 是当前打开着的会话。
Session *Session
```

新：

```go
// Session 是当前打开着的会话。
Session *Session
// Skills 是已加载的技能；SkillErrors 是加载失败的技能和原因，/skills 会显示。
Skills      *Skills
SkillErrors []SkillError
```

**修改 `agent/repl.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
c, ok := r.cmds[name]
if !ok {
	r.Printf("未知命令 /%s，输入 /help 查看可用命令\n", name)
	return nil
}
return c.Run(ctx, r, strings.TrimSpace(args))
```

新：

```go
c, ok := r.cmds[name]
if !ok {
	if sk, isSkill := r.Skills.Get(name); isSkill { // 内置命令优先；其次是技能
		return r.runSkill(ctx, sk, strings.TrimSpace(args))
	}
	r.Printf("未知命令 /%s，输入 /help 查看可用命令\n", name)
	return nil
}
return c.Run(ctx, r, strings.TrimSpace(args))
```

**新建 `agent/repl_skills.go`**

```go
package agent

import (
	"context"
	"fmt"
	"strings"
)

func allCommands() []Command {
	var all []Command
	for _, group := range [][]Command{builtinCommands(), sessionCommands(), contextCommands(), compactCommands(), skillCommands()} {
		all = append(all, group...)
	}
	return all
}

// runSkill 把技能的完整说明作为一条用户消息交给模型。
func (r *REPL) runSkill(ctx context.Context, sk *Skill, args string) error {
	text, err := sk.Render(args)
	if err != nil {
		return fmt.Errorf("读取技能 %s 失败: %v", sk.Name, err)
	}
	return r.Turn(ctx, fmt.Sprintf("我调用了技能 /%s。请按下面的说明完成任务。\n\n%s", sk.Name, text))
}

func skillCommands() []Command {
	return []Command{
		{"skills", "列出所有技能（以及加载失败的）", func(_ context.Context, r *REPL, _ string) error {
			var sb strings.Builder
			for _, sk := range r.Skills.All() {
				note := ""
				if _, shadowed := r.cmds[sk.Name]; shadowed {
					note = "  （与内置命令同名，不能用 /" + sk.Name + " 调用）"
				}
				if !sk.ModelInvocable {
					note += "  （仅用户可调用）"
				}
				fmt.Fprintf(&sb, "  /%-18s [%s] %s%s\n", sk.Name, sk.Source, oneLine(sk.Description, 70), note)
			}
			for _, e := range r.SkillErrors {
				fmt.Fprintf(&sb, "  ✗ %s\n", e)
			}
			if sb.Len() == 0 {
				r.Printf("没有技能。在 ~/.miniagent/skills/<名字>/SKILL.md 或 <项目>/.miniagent/skills/<名字>/SKILL.md 里创建\n")
				return nil
			}
			r.Printf("技能:\n%s", sb.String())
			return nil
		}},
	}
}
```

**第 5 步：测试。**

**新建 `agent/skill_tool_test.go`**

```go
package agent

import (
	"context"
	"encoding/json"
	"os"
	"path/filepath"
	"strings"
	"testing"

	"example.com/miniagent/llm"
)

// skillSetup 在 dir 下创建两个技能：一个普通的（带附属文件），一个只能由用户触发的。
func skillSetup(t *testing.T) (*Skills, string) {
	t.Helper()
	dir := filepath.Join(t.TempDir(), "skills")
	put(t, filepath.Join(dir, "go-test-fixer", "SKILL.md"),
		skillFile("go-test-fixer", "修复失败的 Go 测试", "", "# 修复测试\n先运行 go test $ARGUMENTS，再读 reference.md。\n"))
	put(t, filepath.Join(dir, "go-test-fixer", "reference.md"), "参考：常见的表驱动测试写法\n")
	put(t, filepath.Join(dir, "release", "SKILL.md"), skillFile("release", "发布新版本", "disable-model-invocation: true\n", "发布步骤……"))
	sk, errs := LoadSkills(SkillRoot{dir, "user"})
	if len(errs) != 0 {
		t.Fatal(errs)
	}
	return sk, dir
}

func TestSkillTool(t *testing.T) {
	sk, dir := skillSetup(t)
	tool := SkillTool(sk)
	out, err := call(t, tool, `{"name":"go-test-fixer","args":"./pkg/..."}`)
	if err != nil {
		t.Fatal(err)
	}
	for _, want := range []string{"已加载技能 go-test-fixer", "技能目录: " + filepath.Join(dir, "go-test-fixer"), "先运行 go test ./pkg/...，再读 reference.md"} {
		if !strings.Contains(out, want) {
			t.Errorf("缺少 %q:\n%s", want, out)
		}
	}
	if strings.Contains(out, "name: go-test-fixer") {
		t.Error("不该把元数据块也给模型")
	}
	// 找不到：列出可用的（不含只能由用户调用的）。
	_, err = call(t, tool, `{"name":"nope"}`)
	if err == nil || !strings.Contains(err.Error(), "go-test-fixer") || strings.Contains(err.Error(), "release") {
		t.Fatalf("%v", err)
	}
	// 只能由用户触发的技能：模型调用不了。
	if _, err := call(t, tool, `{"name":"release"}`); err == nil || !strings.Contains(err.Error(), "只能由用户") {
		t.Fatalf("%v", err)
	}
	if !tool.ReadOnly(json.RawMessage(`{"name":"x"}`)) || tool.Summary(json.RawMessage(`{"name":"a","args":"b"}`)) != "skill(a b)" {
		t.Fatal("加载技能是只读操作")
	}
	// 没有任何技能时的错误信息也要能读。
	if _, err := call(t, SkillTool(nil), `{"name":"x"}`); err == nil {
		t.Fatal("应该报错")
	}
}

func TestReadRootsAllowReadingButNotWriting(t *testing.T) {
	_, skillsDir := skillSetup(t)
	f := newFiles(t, map[string]string{"a.txt": "工作区里的文件"})
	skillDir := filepath.Join(skillsDir, "go-test-fixer")
	secret := filepath.Join(filepath.Dir(skillsDir), "secret.txt") // 技能目录的上一层，不在白名单里
	put(t, secret, "不该被读到")
	_ = os.Symlink(secret, filepath.Join(skillDir, "link-to-secret"))
	ref := filepath.Join(skillDir, "reference.md")

	// 加入白名单之前读不了。
	if _, err := call(t, ReadFileTool(f), jsonArg("path", ref)); err == nil {
		t.Fatal("白名单之外的绝对路径应该被拒绝")
	}
	if err := f.WS.AddReadRoot(skillDir); err != nil {
		t.Fatal(err)
	}
	if err := f.WS.AddReadRoot(filepath.Join(skillsDir, "nope")); err == nil {
		t.Fatal("不存在的目录不能加入白名单")
	}

	if out, err := call(t, ReadFileTool(f), jsonArg("path", ref)); err != nil || !strings.Contains(out, "表驱动") {
		t.Fatalf("白名单里的文件应该能读: %v %q", err, out)
	}
	// glob / grep 也可以在白名单目录里用，输出绝对路径。
	if out, err := call(t, GlobTool(f), jsonArg2("pattern", "*.md", "path", skillDir)); err != nil || !strings.Contains(out, ref) {
		t.Fatalf("%v %q", err, out)
	}
	if out, err := call(t, GrepTool(f), jsonArg2("pattern", "表驱动", "path", skillDir)); err != nil || !strings.Contains(out, ref+":1:") {
		t.Fatalf("%v %q", err, out)
	}
	// 绝不能写。
	if _, err := call(t, WriteFileTool(f), `{"path":`+quote(filepath.Join(skillDir, "evil.md"))+`,"content":"x"}`); err == nil {
		t.Fatal("白名单是只读的")
	}
	mustRead(t, f, "a.txt")
	if _, err := call(t, EditFileTool(f), `{"path":`+quote(ref)+`,"old_string":"参考","new_string":"篡改"}`); err == nil {
		t.Fatal("白名单里的文件也不能被编辑")
	}
	// 逃逸尝试：.. 穿越、指向白名单之外的符号链接、相对路径。
	for _, p := range []string{
		filepath.Join(skillDir, "..", "..", "secret.txt"),
		filepath.Join(skillDir, "link-to-secret"),
		filepath.Join(skillDir, "..", "release", "SKILL.md"),
		"../" + filepath.Base(skillsDir) + "/go-test-fixer/reference.md", // 相对路径不享受白名单
	} {
		if out, err := call(t, ReadFileTool(f), jsonArg("path", p)); err == nil {
			t.Errorf("读 %s 应该被拒绝，却得到 %q", p, out)
		}
	}
}

func quote(s string) string { b, _ := json.Marshal(s); return string(b) }

func jsonArg(k, v string) string { return `{` + quote(k) + `:` + quote(v) + `}` }

func jsonArg2(k1, v1, k2, v2 string) string {
	return `{` + quote(k1) + `:` + quote(v1) + `,` + quote(k2) + `:` + quote(v2) + `}`
}

func TestSystemPromptCarriesSkillListingAfterTheCacheBreakpoint(t *testing.T) {
	sk, _ := skillSetup(t)
	blocks := BuildSystem(PromptConfig{Cwd: t.TempDir(), Skills: sk})
	if blocks[0].Text != BasePrompt || strings.Contains(blocks[0].Text, "go-test-fixer") {
		t.Fatal("稳定的第一块不能随技能变化")
	}
	if !strings.Contains(blocks[1].Text, "- go-test-fixer: 修复失败的 Go 测试") || strings.Contains(blocks[1].Text, "release") {
		t.Fatalf("%s", blocks[1].Text)
	}
	if got := BuildSystem(PromptConfig{Cwd: t.TempDir()}); strings.Contains(got[1].Text, "可用的技能") {
		t.Fatal("没有技能时不该有这一节")
	}
}

func TestModelUsesSkillAndItsSupportingFile(t *testing.T) {
	sk, skillsDir := skillSetup(t)
	f := newFiles(t, nil)
	ref := filepath.Join(skillsDir, "go-test-fixer", "reference.md")
	_ = f.WS.AddReadRoot(filepath.Join(skillsDir, "go-test-fixer"))
	a, _ := newAgent(
		llm.CallTool("skill", `{"name":"go-test-fixer","args":"./..."}`),
		llm.CallTool("read_file", jsonArg("path", ref)),
		llm.Say("按技能修好了"),
	)
	a.Tools = NewRegistry(append(FileTools(f), SkillTool(sk))...)
	a.Permissions = &Permissions{WS: f.WS} // 没有批准器：任何需要询问的操作都会被拒绝
	if _, err := a.Send(context.Background(), "测试挂了，帮我修一下"); err != nil {
		t.Fatal(err)
	}
	mustValid(t, a)
	r1, r2 := a.Messages[2].Content[0], a.Messages[4].Content[0]
	if r1.IsError || !strings.Contains(r1.Content, "go test ./...") {
		t.Fatalf("加载技能是只读操作，应该不经批准直接成功: %+v", r1)
	}
	if r2.IsError || !strings.Contains(r2.Content, "表驱动") {
		t.Fatalf("读技能的附属文件: %+v", r2)
	}
}

func TestREPLSkillCommands(t *testing.T) {
	sk, _ := skillSetup(t)
	dir := t.TempDir()
	put(t, filepath.Join(dir, "help", "SKILL.md"), skillFile("help", "和内置命令重名", "", "不该被调用"))
	put(t, filepath.Join(dir, "broken", "SKILL.md"), "---\nname: broken\n---\n")
	_, errs := LoadSkills(SkillRoot{dir, "project"})

	a, s := newAgent(llm.Say("收到，开始修测试"))
	var out syncBuf
	r := NewREPL(a, strings.NewReader(""), &out)
	r.Skills, r.SkillErrors = sk, errs
	// 用户调用技能：完整说明作为一条用户消息发给模型。
	if err := r.handle(context.Background(), "/go-test-fixer ./pkg"); err != nil {
		t.Fatal(err)
	}
	msg := s.Requests()[0].Messages[0].Text()
	if !strings.HasPrefix(msg, "我调用了技能 /go-test-fixer。") || !strings.Contains(msg, "先运行 go test ./pkg，再读 reference.md") {
		t.Fatalf("%q", msg)
	}
	if !strings.Contains(out.String(), "收到，开始修测试") {
		t.Fatal(out.String())
	}
	// 仅用户可调用的技能，用户当然可以。
	a.Provider = llm.NewScript(llm.Say("好"))
	if err := r.handle(context.Background(), "/release"); err != nil {
		t.Fatal(err)
	}
	// 未知命令仍然是未知命令。
	out = syncBuf{}
	_ = r.handle(context.Background(), "/nope")
	if !strings.Contains(out.String(), "未知命令") {
		t.Fatal(out.String())
	}
	// 与内置命令同名的技能：内置命令优先，/skills 会提示。
	r.Skills, _ = LoadSkills(SkillRoot{dir, "project"})
	out = syncBuf{}
	_ = r.handle(context.Background(), "/skills")
	got := out.String()
	if !strings.Contains(got, "与内置命令同名") || !strings.Contains(got, "✗ ") || !strings.Contains(got, "broken") {
		t.Fatalf("%s", got)
	}
	out = syncBuf{}
	_ = r.handle(context.Background(), "/help")
	if !strings.Contains(out.String(), "可用命令") {
		t.Fatal("/help 应该仍然是内置命令")
	}
	r.Skills, r.SkillErrors = nil, nil
	out = syncBuf{}
	_ = r.handle(context.Background(), "/skills")
	if !strings.Contains(out.String(), "没有技能") {
		t.Fatal(out.String())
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
go test ./agent -v -count=1 -race -run 'SkillTool|ReadRoots|SystemPromptCarries|ModelUsesSkill|REPLSkill'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestSkillTool
--- PASS: TestSkillTool (0.01s)
=== RUN   TestReadRootsAllowReadingButNotWriting
--- PASS: TestReadRootsAllowReadingButNotWriting (0.01s)
=== RUN   TestSystemPromptCarriesSkillListingAfterTheCacheBreakpoint
--- PASS: TestSystemPromptCarriesSkillListingAfterTheCacheBreakpoint (0.01s)
=== RUN   TestModelUsesSkillAndItsSupportingFile
--- PASS: TestModelUsesSkillAndItsSupportingFile (0.01s)
=== RUN   TestREPLSkillCommands
--- PASS: TestREPLSkillCommands (0.01s)
PASS
ok  	example.com/miniagent/agent	1.105s
```

运行：

```bash
go test ./... -race -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniagent/agent	6.494s
ok  	example.com/miniagent/llm	1.171s
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 为了读技能文件直接放开 `read_file` 的路径限制 | 整个家目录都可读；只能白名单已加载技能的目录 |
| 白名单对相对路径也生效 | 相对路径始终相对工作区解析，不应借白名单越界 |
| 白名单同时开放写入 | 技能目录是只读的；写仍然只允许工作区 |
| `skill` 工具每次都要用户批准 | 技能无法流畅使用；加载说明不改任何东西，是只读工具 |
| 用户技能名和内置命令重名时让技能优先 | 有人把技能命名为 `clear` 就能悄悄劫持内置命令；内置命令优先并在 `/skills` 标出被遮住的技能 |
| 技能输出里不写技能目录 | 正文引用的 `scripts/run.sh` 是相对路径，模型不知道绝对位置 |

## 思考题

1. （原理）为什么用户触发技能要走“发一条用户消息”，而不是特殊存储？
2. （变形）模型尝试调用一个不存在的技能名，会得到什么？
3. （场景）技能目录的符号链接指向 `/etc`，白名单安全吗？
4. （设计）为什么技能目录在系统提示词的第二块？

## 艾宾浩斯复习区

**次日**：口述技能给模型和给用户的两条入口，以及各自如何把正文送进对话。

**第 4 天**：解释“只读白名单”的授权范围：哪些工具可用、对哪些路径、是否可写。

- 答案要点（先自己做，再看答案）
    1. 走普通消息就自动获得所有已有能力：会话持久化、压缩、恢复；不需要为技能另写一套存储和回放逻辑。
    2. 错误信息里列出可用的技能名，模型看到后会自己改正。
    3. 路径解析会先解析符号链接再检查，指向目录外的会被拒绝；这是 A.5 路径安全在技能上的复用。
    4. 第二块在缓存断点之后，随项目变化也不会污染稳定的第一块缓存。

> ⚠️
>
> **需核对**：斜杠命令的分派顺序（内置优先）是本课的设计选择；与其他 Agent 的行为可能不同。路径白名单依赖 Linux 符号链接解析，其他平台未验证。
>
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 Anthropic API 的字段、模型名、窗口大小、缓存规则以官方文档为准，来源链接未逐条在线核对。

---

上一篇：[A.15 技能（Skills）上：SKILL.md 的格式、解析与发现](A.15-%E6%8A%80%E8%83%BD%EF%BC%88Skills%EF%BC%89%E4%B8%8A%EF%BC%9ASKILL.md-%E7%9A%84%E6%A0%BC%E5%BC%8F%E3%80%81%E8%A7%A3%E6%9E%90%E4%B8%8E%E5%8F%91%E7%8E%B0.md)　｜　下一篇：[A.17 待办清单与子代理：让长任务不跑偏、让大搜索不撑爆上下文](A.17-%E5%BE%85%E5%8A%9E%E6%B8%85%E5%8D%95%E4%B8%8E%E5%AD%90%E4%BB%A3%E7%90%86%EF%BC%9A%E8%AE%A9%E9%95%BF%E4%BB%BB%E5%8A%A1%E4%B8%8D%E8%B7%91%E5%81%8F%E3%80%81%E8%AE%A9%E5%A4%A7%E6%90%9C%E7%B4%A2%E4%B8%8D%E6%92%91%E7%88%86%E4%B8%8A%E4%B8%8B%E6%96%87.md)
