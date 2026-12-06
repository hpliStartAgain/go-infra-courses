# A.15 技能（Skills）上：SKILL.md 的格式、解析与发现

> 必修 ｜ 建议 90 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 A · P0 必修｜预计 90 分钟｜前置：A.10｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

`MINIAGENT.md` 适合短小、普遍的内容；只在特定任务里才用到的**长**知识（发布 20 步清单、迁移写法）应该做成**技能（Skill）**，采用渐进式披露：目录（名字+一句话，始终在上下文）→ 完整正文（模型判断匹配时才加载）→ 附属文件（正文提到时才读）。你要实现 `SKILL.md` 的 frontmatter 解析、三层校验、两级来源（项目覆盖用户）、以及放进系统提示词的目录（有总量上限）。

## 为什么要有这一课（和你的工作的联系）

这就是把你的 Runbook 变成 Agent 可执行知识的方式：“怎么发布这个服务”“怎么排查某类告警”写成技能放进仓库，团队共享。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `15-a15`。

**这一课做什么。** `MINIAGENT.md`（A.10）是"每次都读进去的项目说明"，适合短小、普遍适用的内容。但有一类知识不一样：**只在特定任务里才用得到、而且很长**——比如"怎么给我们的服务做发布"（20 步清单）、"这个仓库里怎么写数据库迁移"、"怎么修 Go 测试"。把它们全塞进系统提示词，既占上下文又干扰无关任务；不放进去，模型就不会。

**技能（Skill）** 的解决办法叫**渐进式披露（progressive disclosure）**，分三层：

| 层 | 内容 | 什么时候进上下文 |
| --- | --- | --- |
| 1. 目录 | 每个技能的**名字 + 一句话描述** | 始终在（很短：每个技能 1~2 行） |
| 2. 正文 | `SKILL.md` 里的完整说明 | 模型判断"任务匹配这个技能"时，调用 `skill` 工具才加载（或用户输入 `/技能名`） |
| 3. 附属文件 | 技能目录里的脚本、参考文档 | 正文里提到，模型再用 `read_file` / `bash` 按需读取 |

一个技能就是一个目录：

```
.miniagent/skills/go-test-fixer/
├── SKILL.md            ← 必须有：元数据 + 正文
├── reference.md        ← 可选的参考资料
└── scripts/run.sh      ← 可选的脚本
```

`SKILL.md` 的开头是一段元数据（"frontmatter"），用 `---` 包起来：

```markdown
---
name: go-test-fixer
description: 修复失败的 Go 测试。用户说测试挂了、go test 报错，或者要求让测试通过时使用。
---

# 修复 Go 测试
1. 先运行 `go test ./... 2>&1 | head -50` 看失败的是哪个包……
```

**description 是技能最重要的字段**——模型只靠它判断什么时候该用这个技能。要写成"做什么 + 什么时候用"，而不是只写"测试相关"。

这一课（上）做**文件格式**：解析 frontmatter、校验、从用户目录和项目目录发现技能。下一课（下）把它接给模型和用户。

**为什么自己写 frontmatter 解析器？** 完整的 YAML 解析需要第三方库，而我们只用到很小的子集：`key: value`、带引号的字符串、`>` / `|` 多行块、`[a, b]` 行内列表、`#` 注释。自己写一个 100 行的解析器，**对不支持的语法明确报错**，比引入依赖更合适。写解析器时的原则是：宁可严格拒绝，也不要悄悄把输入解析成作者不想要的意思。

**第 1 步：frontmatter 解析器。** 几个值得注意的点：

- 兼容 Windows 的 `\r\n` 和文件开头的 BOM（`\ufeff`），这两个都是从编辑器里拷出来的文件常见的"隐形字符"问题；
- 普通（不带引号）的值取第一个冒号之后的全部内容。`description: 修复测试: 当 go test 失败时使用` 照样能解析（标准 YAML 反而会报错，我们更宽容）；
- 双引号字符串用 `strconv.Unquote`，它支持 `\n`、`\"`、`\uXXXX` 这些转义，和 YAML 双引号字符串基本一致；
- `>` 折叠块：连续的行用空格拼成一行，空行分段；`|` 字面块：保留换行。块里去掉公共缩进；
- **遇到意外的缩进就报错**，并提示"多行文本请用 > 或 |"——否则作者以为写的是多行描述，实际被悄悄丢掉了后面几行。

**新建 `agent/frontmatter.go`**

```go
package agent

import (
	"errors"
	"fmt"
	"regexp"
	"strconv"
	"strings"
)

var keyRe = regexp.MustCompile(`^[A-Za-z][A-Za-z0-9_-]*$`)

// ParseFrontmatter 解析以 --- 包起来的元数据块，返回键值对和正文。
// 只支持一个很小的 YAML 子集：key: value、引号字符串、> 和 | 块、[a, b] 行内列表（原样保留成字符串）、# 注释。
// 遇到不支持的写法一律报错。
func ParseFrontmatter(src string) (map[string]string, string, error) {
	src = strings.TrimPrefix(src, "\ufeff")
	src = strings.ReplaceAll(src, "\r\n", "\n")
	lines := strings.Split(src, "\n")
	if strings.TrimRight(lines[0], " \t") != "---" {
		return nil, "", errors.New("文件必须以 --- 开头的元数据块开始")
	}
	end := -1
	for i := 1; i < len(lines); i++ {
		if strings.TrimRight(lines[i], " \t") == "---" {
			end = i
			break
		}
	}
	if end < 0 {
		return nil, "", errors.New("元数据块没有用 --- 结束")
	}
	meta, err := parseKV(lines[1:end])
	if err != nil {
		return nil, "", err
	}
	body := strings.TrimLeft(strings.Join(lines[end+1:], "\n"), "\n")
	return meta, body, nil
}

func parseKV(lines []string) (map[string]string, error) {
	out := map[string]string{}
	for i := 0; i < len(lines); i++ {
		line, no := lines[i], i+2 // 文件的第 1 行是开头的 ---
		trimmed := strings.TrimSpace(line)
		if trimmed == "" || strings.HasPrefix(trimmed, "#") {
			continue
		}
		if line[0] == ' ' || line[0] == '\t' {
			return nil, fmt.Errorf("第 %d 行: 意外的缩进（多行文本请用 > 或 | 块）", no)
		}
		key, val, ok := strings.Cut(line, ":")
		key = strings.TrimSpace(key)
		if !ok || !keyRe.MatchString(key) {
			return nil, fmt.Errorf("第 %d 行: 需要 key: value 的形式", no)
		}
		if _, dup := out[key]; dup {
			return nil, fmt.Errorf("第 %d 行: 重复的键 %q", no, key)
		}
		val = strings.TrimSpace(val)

		switch {
		case val == ">" || val == "|" || val == ">-" || val == "|-":
			var blk []string
			for i+1 < len(lines) && (strings.TrimSpace(lines[i+1]) == "" || lines[i+1][0] == ' ' || lines[i+1][0] == '\t') {
				i++
				blk = append(blk, lines[i])
			}
			text, err := blockScalar(blk, val[0] == '>')
			if err != nil {
				return nil, fmt.Errorf("第 %d 行: %v", no, err)
			}
			out[key] = text
		case strings.HasPrefix(val, `"`):
			s, err := strconv.Unquote(val)
			if err != nil {
				return nil, fmt.Errorf("第 %d 行: 双引号字符串不合法（要在同一行闭合）", no)
			}
			out[key] = s
		case strings.HasPrefix(val, "'"):
			if len(val) < 2 || !strings.HasSuffix(val, "'") {
				return nil, fmt.Errorf("第 %d 行: 单引号字符串没有闭合", no)
			}
			out[key] = strings.ReplaceAll(val[1:len(val)-1], "''", "'")
		case strings.HasPrefix(val, "["):
			if !strings.HasSuffix(val, "]") {
				return nil, fmt.Errorf("第 %d 行: 列表没有用 ] 闭合", no)
			}
			out[key] = strings.TrimSpace(val[1 : len(val)-1])
		default:
			if j := strings.Index(val, " #"); j >= 0 { // 行尾注释
				val = strings.TrimSpace(val[:j])
			}
			out[key] = val
		}
	}
	return out, nil
}

// blockScalar 处理 > 和 | 块：去掉公共缩进；folded 时同一段的行用空格连起来，空行分段。
func blockScalar(lines []string, folded bool) (string, error) {
	for len(lines) > 0 && strings.TrimSpace(lines[len(lines)-1]) == "" {
		lines = lines[:len(lines)-1]
	}
	indent := -1
	for _, l := range lines {
		if strings.TrimSpace(l) == "" {
			continue
		}
		if strings.Contains(l[:len(l)-len(strings.TrimLeft(l, " \t"))], "\t") {
			return "", errors.New("块里不能用 Tab 缩进")
		}
		if n := len(l) - len(strings.TrimLeft(l, " ")); indent < 0 || n < indent {
			indent = n
		}
	}
	if indent < 0 {
		return "", nil
	}
	for i, l := range lines {
		if len(l) >= indent {
			lines[i] = l[indent:]
		} else {
			lines[i] = ""
		}
	}
	if !folded {
		return strings.Join(lines, "\n"), nil
	}
	var paras []string
	var cur []string
	for _, l := range lines {
		if strings.TrimSpace(l) == "" {
			if len(cur) > 0 {
				paras = append(paras, strings.Join(cur, " "))
				cur = nil
			}
			continue
		}
		cur = append(cur, strings.TrimSpace(l))
	}
	if len(cur) > 0 {
		paras = append(paras, strings.Join(cur, " "))
	}
	return strings.Join(paras, "\n"), nil
}
```

**新建 `agent/frontmatter_test.go`**

```go
package agent

import (
	"reflect"
	"strings"
	"testing"
)

func TestParseFrontmatter(t *testing.T) {
	src := "---\n" +
		"# 这是注释\n" +
		"name: go-test-fixer\n" +
		"description: 修复测试: 当 go test 失败时使用   # 行尾注释\n" +
		"quoted: \"含 # 号和 \\\"引号\\\"\\n换行\"\n" +
		"single: 'it''s: fine'\n" +
		"list: [read_file, edit_file,  bash]\n" +
		"empty:\n" +
		"folded: >\n" +
		"  第一行\n" +
		"    缩得更深的行\n" +
		"  第三行\n" +
		"\n" +
		"  第二段\n" +
		"literal: |\n" +
		"  行 1\n" +
		"    行 2（缩进保留）\n" +
		"\n" +
		"  行 4\n" +
		"after: ok\n" +
		"---\n" +
		"\n\n# 正文标题\n正文第一行\n"
	meta, body, err := ParseFrontmatter(src)
	if err != nil {
		t.Fatal(err)
	}
	want := map[string]string{
		"name":        "go-test-fixer",
		"description": "修复测试: 当 go test 失败时使用",
		"quoted":      "含 # 号和 \"引号\"\n换行",
		"single":      "it's: fine",
		"list":        "read_file, edit_file,  bash",
		"empty":       "",
		"folded":      "第一行 缩得更深的行 第三行\n第二段",
		"literal":     "行 1\n  行 2（缩进保留）\n\n行 4",
		"after":       "ok",
	}
	if !reflect.DeepEqual(meta, want) {
		t.Fatalf("得到 %#v\n期望 %#v", meta, want)
	}
	if body != "# 正文标题\n正文第一行\n" {
		t.Fatalf("正文 %q", body)
	}
}

func TestParseFrontmatterToleratesWindowsFiles(t *testing.T) {
	src := "\ufeff---\r\nname: a\r\ndescription: >\r\n  多行\r\n  描述\r\n---\r\n正文\r\n"
	meta, body, err := ParseFrontmatter(src)
	if err != nil || meta["name"] != "a" || meta["description"] != "多行 描述" || body != "正文\n" {
		t.Fatalf("%v %#v %q", err, meta, body)
	}
}

func TestParseFrontmatterErrors(t *testing.T) {
	for _, c := range []struct{ name, src, want string }{
		{"没有元数据", "# 只有正文\n", "必须以 ---"},
		{"空文件", "", "必须以 ---"},
		{"没有结束", "---\nname: a\n正文\n", "没有用 --- 结束"},
		{"重复的键", "---\nname: a\nname: b\n---\n", "第 3 行: 重复的键"},
		{"不是 key: value", "---\nname a\n---\n", "第 2 行: 需要 key: value"},
		{"键不合法", "---\n1abc: x\n---\n", "需要 key: value"},
		{"意外的缩进", "---\nname: a\ndescription: 第一行\n  第二行\n---\n", "第 4 行: 意外的缩进"},
		{"引号没闭合", "---\nname: \"abc\n---\n", "第 2 行: 双引号"},
		{"单引号没闭合", "---\nname: 'abc\n---\n", "单引号"},
		{"列表没闭合", "---\ntools: [a, b\n---\n", "列表"},
		{"块里有 Tab", "---\nd: >\n  a\n\t b\n---\n", "Tab"},
	} {
		_, _, err := ParseFrontmatter(c.src)
		if err == nil || !strings.Contains(err.Error(), c.want) {
			t.Errorf("%s: err=%v，期望包含 %q", c.name, err, c.want)
		}
	}
}
```

**第 2 步：技能的数据结构与发现。**

- **三层校验**：`name` 必须是小写字母数字加短横线（会作为 `/斜杠命令` 和工具参数使用，限制字符能避免一堆转义问题），而且**必须和目录名一致**——否则 `ls` 看到的名字和模型看到的名字不是一回事，排查起来很折磨；`description` 必填，且不超过 1024 字符；`SKILL.md` 不超过 100KB；
- **一个坏技能不能挡住其他技能**：每个技能单独加载，出错的收集成 `SkillError` 列表，让 `/skills` 显示出来，其余照常可用；
- **两级来源，项目覆盖用户**：`~/.miniagent/skills/`（个人习惯）和 `<项目根>/.miniagent/skills/`（跟着仓库走，团队共享）。同名时项目级的生效，因为它更具体；
- 目录可以是符号链接（很多人把共享的技能仓库软链接进来），所以用 `os.Stat`（跟随链接）而不是 `DirEntry.IsDir`；
- **`disable-model-invocation: true`**：这个技能只能由用户用 `/名字` 触发，模型不会看到它，也不能调用它。给"部署到生产"这类有副作用的技能用，你不希望模型自己觉得"该部署了"；
- **正文不在启动时缓存**：`Skill` 只保存元数据和文件路径，正文每次使用时现读。好处是用户编辑了 `SKILL.md` 马上生效，不用重启；
- 正文里的 **`$ARGUMENTS`** 会被替换成用户 `/名字 后面的文字`；没有这个占位符但用户给了参数，就把参数附在末尾，不让用户的输入丢掉。

**新建 `agent/skills.go`**

```go
package agent

import (
	"fmt"
	"os"
	"path/filepath"
	"regexp"
	"sort"
	"strings"
)

const (
	skillFileName  = "SKILL.md"
	maxSkillFile   = 100 << 10
	maxDescription = 1024
)

var skillNameRe = regexp.MustCompile(`^[a-z0-9]+(-[a-z0-9]+)*$`)

// Skill 是一个已加载的技能。只保存元数据；正文每次使用时现读，所以改了文件立即生效。
type Skill struct {
	Name        string
	Description string
	Dir         string // 技能目录
	Path        string // SKILL.md 的路径
	Source      string // "user" 或 "project"
	// ModelInvocable 为 false 表示只能由用户用 /名字 触发，模型看不到也不能调用。
	ModelInvocable bool
}

// Body 读取并返回 SKILL.md 的正文（不含元数据）。
func (s *Skill) Body() (string, error) {
	data, err := os.ReadFile(s.Path)
	if err != nil {
		return "", err
	}
	_, body, err := ParseFrontmatter(string(data))
	return strings.TrimRight(body, "\n"), err
}

// Render 返回交给模型的完整说明：正文里的 $ARGUMENTS 换成 args；没有占位符但有参数时附在末尾。
func (s *Skill) Render(args string) (string, error) {
	body, err := s.Body()
	if err != nil {
		return "", err
	}
	if strings.Contains(body, "$ARGUMENTS") {
		return strings.ReplaceAll(body, "$ARGUMENTS", args), nil
	}
	if args != "" {
		body += "\n\nARGUMENTS: " + args
	}
	return body, nil
}

// SkillError 是某个技能加载失败的原因。
type SkillError struct {
	Path string
	Err  error
}

func (e SkillError) Error() string { return e.Path + ": " + e.Err.Error() }

// SkillRoot 是一个存放技能的根目录。
type SkillRoot struct {
	Dir    string
	Source string
}

// DefaultSkillRoots 返回默认的技能目录。顺序决定优先级：后面的覆盖前面的同名技能。
func DefaultSkillRoots(home, cwd string) []SkillRoot {
	var roots []SkillRoot
	if home != "" {
		roots = append(roots, SkillRoot{filepath.Join(home, ".miniagent", "skills"), "user"})
	}
	project := cwd
	if g := findGitRoot(cwd); g != "" {
		project = g
	}
	return append(roots, SkillRoot{filepath.Join(project, ".miniagent", "skills"), "project"})
}

// Skills 是一组已加载的技能。nil 表示没有技能。
type Skills struct {
	list   []*Skill
	byName map[string]*Skill
}

// All 按名字排序返回所有技能。
func (s *Skills) All() []*Skill {
	if s == nil {
		return nil
	}
	return s.list
}

// Get 按名字查找。
func (s *Skills) Get(name string) (*Skill, bool) {
	if s == nil {
		return nil, false
	}
	sk, ok := s.byName[name]
	return sk, ok
}

// LoadSkills 从各个根目录加载技能。后面的根目录覆盖前面的同名技能。
// 单个技能出错不影响其他技能，错误汇总返回。
func LoadSkills(roots ...SkillRoot) (*Skills, []SkillError) {
	byName := map[string]*Skill{}
	var errs []SkillError
	for _, root := range roots {
		ents, err := os.ReadDir(root.Dir)
		if err != nil {
			continue // 目录不存在是正常情况
		}
		for _, e := range ents {
			dir := filepath.Join(root.Dir, e.Name())
			if st, err := os.Stat(dir); err != nil || !st.IsDir() { // Stat 会跟随符号链接
				continue
			}
			path := filepath.Join(dir, skillFileName)
			if _, err := os.Stat(path); err != nil {
				continue // 没有 SKILL.md 的目录不是技能
			}
			sk, err := loadSkill(dir, path, e.Name(), root.Source)
			if err != nil {
				errs = append(errs, SkillError{path, err})
				continue
			}
			byName[sk.Name] = sk
		}
	}
	s := &Skills{byName: byName}
	for _, sk := range byName {
		s.list = append(s.list, sk)
	}
	sort.Slice(s.list, func(i, j int) bool { return s.list[i].Name < s.list[j].Name })
	return s, errs
}

func loadSkill(dir, path, dirName, source string) (*Skill, error) {
	st, err := os.Stat(path)
	if err != nil {
		return nil, err
	}
	if st.Size() > maxSkillFile {
		return nil, fmt.Errorf("文件太大（%d 字节，上限 %d）", st.Size(), maxSkillFile)
	}
	data, err := os.ReadFile(path)
	if err != nil {
		return nil, err
	}
	meta, _, err := ParseFrontmatter(string(data))
	if err != nil {
		return nil, err
	}
	name := meta["name"]
	if name == "" {
		name = dirName
	}
	if !skillNameRe.MatchString(name) || len(name) > 64 {
		return nil, fmt.Errorf("name %q 不合法（只能是小写字母、数字和短横线，不超过 64 个字符）", name)
	}
	if name != dirName {
		return nil, fmt.Errorf("name %q 必须和目录名 %q 一致", name, dirName)
	}
	desc := strings.TrimSpace(meta["description"])
	if desc == "" {
		return nil, fmt.Errorf("缺少 description：模型靠它判断什么时候该用这个技能")
	}
	if len([]rune(desc)) > maxDescription {
		return nil, fmt.Errorf("description 太长（超过 %d 个字符）", maxDescription)
	}
	return &Skill{
		Name: name, Description: desc, Dir: dir, Path: path, Source: source,
		ModelInvocable: !strings.EqualFold(meta["disable-model-invocation"], "true"),
	}, nil
}
```

**第 3 步：给模型的技能目录。** 第一层披露——名字加描述——要拼成一段文字放进系统提示词。三个约束：

- **放在缓存断点之后**（A.10 的第二个系统块）。技能列表因项目而异，不能污染稳定的第一块；
- **控制总量**。有人会装几十个技能，描述各一大段，目录自己就吃掉几千 token，违背了渐进式披露的初衷。每条描述压成一行、最多 250 个字符，总量封顶，放不下的注明"还有 N 个"；
- **`disable-model-invocation` 的技能不列出**。

**新建 `agent/skills_listing.go`**

```go
package agent

import (
	"fmt"
	"strings"
)

const (
	maxListedDescription = 250
	maxListingBytes      = 8 << 10
)

// Listing 生成放进系统提示词的技能目录（只含名字和一行描述）。没有可用的技能时返回空串。
func (s *Skills) Listing() string {
	var items []*Skill
	for _, sk := range s.All() {
		if sk.ModelInvocable {
			items = append(items, sk)
		}
	}
	if len(items) == 0 {
		return ""
	}
	var sb strings.Builder
	sb.WriteString("# 可用的技能\n下面是可以用 skill 工具加载的技能。只在任务明显符合某个技能的描述时才加载它，加载后按它的说明做事。\n")
	for i, sk := range items {
		line := fmt.Sprintf("- %s: %s\n", sk.Name, oneLine(sk.Description, maxListedDescription))
		if sb.Len()+len(line) > maxListingBytes {
			fmt.Fprintf(&sb, "- （还有 %d 个技能没有列出）\n", len(items)-i)
			break
		}
		sb.WriteString(line)
	}
	return sb.String()
}
```

**第 4 步：测试。** 发现逻辑的测试重点是"各种坏技能都不会拖累好技能"和"覆盖顺序"。

**新建 `agent/skills_test.go`**

```go
package agent

import (
	"os"
	"path/filepath"
	"strings"
	"testing"
)

func skillFile(name, desc, extra, body string) string {
	return "---\nname: " + name + "\ndescription: " + desc + "\n" + extra + "---\n" + body
}

func names(sk *Skills) string {
	var n []string
	for _, s := range sk.All() {
		n = append(n, s.Name+"("+s.Source+")")
	}
	return strings.Join(n, ",")
}

func TestLoadSkillsPrecedenceAndErrors(t *testing.T) {
	base := t.TempDir()
	user, project := filepath.Join(base, "user"), filepath.Join(base, "project")
	put(t, filepath.Join(user, "alpha", "SKILL.md"), skillFile("alpha", "用户级的 alpha", "", "用户版正文"))
	put(t, filepath.Join(user, "shared", "SKILL.md"), skillFile("shared", "用户级的 shared", "", "用户版"))
	put(t, filepath.Join(project, "shared", "SKILL.md"), skillFile("shared", "项目级的 shared", "", "项目版"))
	put(t, filepath.Join(project, "zeta", "SKILL.md"), skillFile("zeta", "项目级的 zeta", "", "zeta 正文"))
	put(t, filepath.Join(project, "no-name", "SKILL.md"), "---\ndescription: 省略 name 时用目录名\n---\n正文")
	put(t, filepath.Join(project, "only-a-dir", "notes.txt"), "没有 SKILL.md，不是技能")
	put(t, filepath.Join(project, "stray-file.md"), "目录之外的文件被忽略")
	// 各种坏技能。
	put(t, filepath.Join(project, "wrong-name", "SKILL.md"), skillFile("other-name", "名字和目录不一致", "", ""))
	put(t, filepath.Join(project, "Bad_Name", "SKILL.md"), skillFile("Bad_Name", "名字有大写和下划线", "", ""))
	put(t, filepath.Join(project, "no-desc", "SKILL.md"), "---\nname: no-desc\n---\n正文")
	put(t, filepath.Join(project, "broken-yaml", "SKILL.md"), "---\nname: broken-yaml\ndescription 忘了冒号\n---\n")
	put(t, filepath.Join(project, "huge", "SKILL.md"), skillFile("huge", "太大", "", strings.Repeat("x", maxSkillFile)))
	put(t, filepath.Join(project, "long-desc", "SKILL.md"), skillFile("long-desc", strings.Repeat("长", maxDescription+1), "", ""))

	sk, errs := LoadSkills(SkillRoot{user, "user"}, SkillRoot{project, "project"}, SkillRoot{filepath.Join(base, "不存在"), "x"})
	if got, want := names(sk), "alpha(user),no-name(project),shared(project),zeta(project)"; got != want {
		t.Fatalf("得到 %s\n期望 %s", got, want)
	}
	if s, _ := sk.Get("shared"); s.Description != "项目级的 shared" {
		t.Fatal("同名时项目级应该覆盖用户级")
	}
	if s, _ := sk.Get("no-name"); s.Description != "省略 name 时用目录名" {
		t.Fatal("省略 name 应该用目录名")
	}
	wantErrs := map[string]string{
		"wrong-name": "必须和目录名", "Bad_Name": "不合法", "no-desc": "缺少 description",
		"broken-yaml": "第 3 行", "huge": "文件太大", "long-desc": "description 太长",
	}
	if len(errs) != len(wantErrs) {
		t.Fatalf("应该有 %d 个错误，实际 %d: %v", len(wantErrs), len(errs), errs)
	}
	for _, e := range errs {
		dir := filepath.Base(filepath.Dir(e.Path))
		if want, ok := wantErrs[dir]; !ok || !strings.Contains(e.Error(), want) {
			t.Errorf("%s: %v，期望包含 %q", dir, e, want)
		}
	}
	if _, ok := sk.Get("nope"); ok {
		t.Fatal("不存在的技能")
	}
}

func TestLoadSkillsFollowsSymlinkedDirs(t *testing.T) {
	base := t.TempDir()
	shared := filepath.Join(base, "shared-skills-repo", "deploy")
	put(t, filepath.Join(shared, "SKILL.md"), skillFile("deploy", "部署", "", "正文"))
	root := filepath.Join(base, "skills")
	_ = os.MkdirAll(root, 0o755)
	if err := os.Symlink(shared, filepath.Join(root, "deploy")); err != nil {
		t.Fatal(err)
	}
	sk, errs := LoadSkills(SkillRoot{root, "user"})
	if len(errs) != 0 || names(sk) != "deploy(user)" {
		t.Fatalf("%v %s", errs, names(sk))
	}
}

func TestSkillBodyIsReadFreshAndArgumentsAreSubstituted(t *testing.T) {
	dir := filepath.Join(t.TempDir(), "s")
	put(t, filepath.Join(dir, "greet", "SKILL.md"), skillFile("greet", "打招呼", "", "\n\n向 $ARGUMENTS 问好。\n再说一遍：$ARGUMENTS！\n\n"))
	put(t, filepath.Join(dir, "plain", "SKILL.md"), skillFile("plain", "没有占位符", "", "只有一句话"))
	sk, _ := LoadSkills(SkillRoot{dir, "user"})
	g, _ := sk.Get("greet")
	got, err := g.Render("世界")
	if err != nil || got != "向 世界 问好。\n再说一遍：世界！" {
		t.Fatalf("%q %v", got, err)
	}
	p, _ := sk.Get("plain")
	if got, _ := p.Render(""); got != "只有一句话" {
		t.Fatalf("%q", got)
	}
	if got, _ := p.Render("-v ./pkg"); got != "只有一句话\n\nARGUMENTS: -v ./pkg" {
		t.Fatalf("没有占位符时参数要附在末尾，不能丢: %q", got)
	}
	// 改文件立即生效，不需要重新加载。
	put(t, filepath.Join(dir, "plain", "SKILL.md"), skillFile("plain", "没有占位符", "", "改过的正文"))
	if got, _ := p.Body(); got != "改过的正文" {
		t.Fatalf("正文应该每次现读: %q", got)
	}
	_ = os.Remove(filepath.Join(dir, "plain", "SKILL.md"))
	if _, err := p.Body(); err == nil {
		t.Fatal("文件没了应该报错")
	}
}

func TestSkillsListing(t *testing.T) {
	dir := t.TempDir()
	put(t, filepath.Join(dir, "b-skill", "SKILL.md"), skillFile("b-skill", "第二个\n", "", ""))
	put(t, filepath.Join(dir, "a-skill", "SKILL.md"), "---\nname: a-skill\ndescription: >\n  折叠的\n  多行描述\n---\n")
	put(t, filepath.Join(dir, "deploy", "SKILL.md"), skillFile("deploy", "部署到生产", "disable-model-invocation: true\n", ""))
	sk, _ := LoadSkills(SkillRoot{dir, "user"})
	got := sk.Listing()
	if !strings.Contains(got, "- a-skill: 折叠的 多行描述\n- b-skill: 第二个\n") {
		t.Fatalf("按名字排序，描述压成一行:\n%s", got)
	}
	if strings.Contains(got, "deploy") {
		t.Fatal("只能由用户触发的技能不该出现在给模型的目录里")
	}
	if d, _ := sk.Get("deploy"); d.ModelInvocable {
		t.Fatal("deploy 应该是不可由模型调用的")
	}
	var none *Skills
	if none.Listing() != "" || len(none.All()) != 0 {
		t.Fatal("nil 表示没有技能")
	}

	// 描述太长被截断；技能太多时封顶并注明。
	many := t.TempDir()
	for i := 0; i < 200; i++ {
		n := "skill-" + strings.Repeat("x", 2) + string(rune('a'+i%26)) + string(rune('a'+i/26))
		put(t, filepath.Join(many, n, "SKILL.md"), skillFile(n, strings.Repeat("很长的描述", 80), "", ""))
	}
	sk, errs := LoadSkills(SkillRoot{many, "user"})
	if len(errs) != 0 {
		t.Fatal(errs)
	}
	got = sk.Listing()
	if len(got) > maxListingBytes+200 || !strings.Contains(got, "个技能没有列出") || strings.Contains(got, strings.Repeat("很长的描述", 80)) {
		t.Fatalf("目录要封顶: %d 字节", len(got))
	}
}

func TestDefaultSkillRoots(t *testing.T) {
	base := t.TempDir()
	repo := filepath.Join(base, "repo")
	put(t, filepath.Join(repo, ".git", "HEAD"), "ref")
	roots := DefaultSkillRoots("/home/u", filepath.Join(repo, "pkg", "sub"))
	if len(roots) != 2 || roots[0] != (SkillRoot{"/home/u/.miniagent/skills", "user"}) || roots[1] != (SkillRoot{filepath.Join(repo, ".miniagent", "skills"), "project"}) {
		t.Fatalf("项目级技能放在 git 根目录: %+v", roots)
	}
	if roots := DefaultSkillRoots("", "/x/y"); len(roots) != 1 || roots[0].Dir != "/x/y/.miniagent/skills" {
		t.Fatalf("没有 git 仓库就用当前目录: %+v", roots)
	}
}
```

**第 5 步：运行。**

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./agent -v -count=1 -race -run 'Frontmatter|LoadSkills|SkillBody|SkillsListing|DefaultSkillRoots'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestParseFrontmatter
--- PASS: TestParseFrontmatter (0.00s)
=== RUN   TestParseFrontmatterToleratesWindowsFiles
--- PASS: TestParseFrontmatterToleratesWindowsFiles (0.00s)
=== RUN   TestParseFrontmatterErrors
--- PASS: TestParseFrontmatterErrors (0.00s)
=== RUN   TestLoadSkillsPrecedenceAndErrors
--- PASS: TestLoadSkillsPrecedenceAndErrors (0.02s)
=== RUN   TestLoadSkillsFollowsSymlinkedDirs
--- PASS: TestLoadSkillsFollowsSymlinkedDirs (0.01s)
=== RUN   TestSkillBodyIsReadFreshAndArgumentsAreSubstituted
--- PASS: TestSkillBodyIsReadFreshAndArgumentsAreSubstituted (0.00s)
=== RUN   TestSkillsListing
--- PASS: TestSkillsListing (0.30s)
=== RUN   TestDefaultSkillRoots
--- PASS: TestDefaultSkillRoots (0.00s)
PASS
ok  	example.com/miniagent/agent	1.389s
```

运行：

```bash
go test ./... -race -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniagent/agent	6.305s
ok  	example.com/miniagent/llm	1.177s
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 技能名不等于目录名 | `ls` 看到的和模型看到的不是一回事，排查很折磨；加载时强制一致 |
| 一个坏技能让全部技能加载失败 | 每个技能单独加载，错误收集成列表在 `/skills` 显示，其余照常可用 |
| 把全部技能的完整描述塞进目录 | 目录自己吃掉几千 token，违背渐进式披露；每条压成一行、限制长度、总量封顶并注明“还有 N 个” |
| 技能目录放在第一个系统块 | 因项目而异，污染稳定前缀，缓存失效；放在缓存断点之后的第二块 |
| frontmatter 里多行文本遇到意外缩进时悄悄丢掉 | 作者以为写了多行描述实际被丢；应该报错并提示用 `>` 或 `|` |
| `disable-model-invocation` 的技能仍列在目录里 | 模型会去调用它；该类技能只能由用户触发 |

## 思考题

1. （原理）渐进式披露三层分别在什么时候进上下文？为什么这样设计？
2. （变形）用户级和项目级有同名技能，谁生效？为什么？
3. （场景）你写了个技能但“没生效”。第一步看什么？
4. （设计）为什么 `name` 限制成小写字母数字加短横线？

## 艾宾浩斯复习区

**次日**：说出渐进式披露的三层，以及技能与 `MINIAGENT.md` 的分工。

**第 4 天**：写出一个合法 `SKILL.md` 的完整示例（frontmatter 必填项 + 正文），并说出三层校验。

- 答案要点（先自己做，再看答案）
    1. 目录始终在（很短）；正文在模型决定使用时才进；附属文件在正文引用时才读。这样“有很多技能”不会等于“上下文被占满”。
    2. 项目覆盖用户：项目里的约定比个人习惯更具体、更贴近当前任务。
    3. `/skills`：看是否加载失败（frontmatter 错误、名字与目录不一致）、是否被同名内置命令遮住、是否 `disable-model-invocation`。
    4. 它既是 `/斜杠命令`又是工具参数，限制字符能避免转义、路径和歧义问题。

> ⚠️
>
> **需核对**：这里的 `SKILL.md` 格式是对 Claude Code 技能格式的**简化再实现**，字段集不保证与官方兼容；项目内的技能和 `MINIAGENT.md` 都会被读进提示词，来自不可信仓库时有提示词注入风险（见 A.20 的信任开关）。
>
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 Anthropic API 的字段、模型名、窗口大小、缓存规则以官方文档为准，来源链接未逐条在线核对。

---

上一篇：[A.14 摘要压缩：让长任务不会死在上下文窗口上](A.14-%E6%91%98%E8%A6%81%E5%8E%8B%E7%BC%A9%EF%BC%9A%E8%AE%A9%E9%95%BF%E4%BB%BB%E5%8A%A1%E4%B8%8D%E4%BC%9A%E6%AD%BB%E5%9C%A8%E4%B8%8A%E4%B8%8B%E6%96%87%E7%AA%97%E5%8F%A3%E4%B8%8A.md)　｜　下一篇：[A.16 技能（Skills）下：skill 工具、斜杠调用与只读授权](A.16-%E6%8A%80%E8%83%BD%EF%BC%88Skills%EF%BC%89%E4%B8%8B%EF%BC%9Askill-%E5%B7%A5%E5%85%B7%E3%80%81%E6%96%9C%E6%9D%A0%E8%B0%83%E7%94%A8%E4%B8%8E%E5%8F%AA%E8%AF%BB%E6%8E%88%E6%9D%83.md)
