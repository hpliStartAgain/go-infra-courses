# A.19 把 bash 放进沙箱：用 minibox 限制命令的破坏半径

> 进阶 ｜ 建议 90 分钟 ｜ 运行验证：部分实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 A · P1 进阶｜预计 90 分钟｜前置：A.18、S.2capstone｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

两门课第一次相遇：用你在 S 阶段亲手写的 `minibox`，让 `bash` 工具在隔离环境里执行命令。`SandboxRunner` 拼出 `minibox -rootfs … -rwbind 工作区:工作区 -cwd … -- sh -c …`；带沙箱时可以用 `SandboxAutoAllow` 让 bash 不再逐条询问，但这个开关要克制；还要在系统提示词的**动态块**告诉模型“你在沙箱里”（没有联网、PATH 不同），免得它反复折腾。

## 为什么要有这一课（和你的工作的联系）

把“这条命令安全吗”（需要判断）换成“就算不安全，破坏半径也只在这里”（可以保证），是你平台沙箱设计的核心取舍。这一课把你 S 阶段的作业接到真实场景里。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `19-a19`。

**这一课做什么。** 这是两门课第一次碰到一起：用你在 S 阶段亲手写的 `minibox`，让 Agent 的 `bash` 工具在隔离环境里执行命令。

**为什么偏偏是 bash？** Agent 的工具里，只有 `bash` 能做"任何事"：删库、`curl | sh`、把环境变量里的密钥发到外网、起一个后台挖矿进程。其他工具各有天然的边界——`read_file`/`write_file` 受 `Workspace` 路径检查（A.5）约束，`task`/`skill` 不碰系统。权限系统（A.8）靠"问用户"来兜底，但问多了用户会麻木地一路点"允许"（这是真实世界里最常见的失败方式）。**沙箱把问题从"这条命令安全吗"（需要判断）换成"就算不安全，它能造成什么"（由内核保证）。**

沙箱不替代权限系统，二者叠加：

| 层 | 回答的问题 | 谁来保证 |
| --- | --- | --- |
| 规则/模式/询问（A.8） | 这个操作该不该做？ | Agent 的 Go 代码 + 用户 |
| 钩子（A.18） | 这个操作符不符合我们团队的规矩？ | 你的脚本 |
| **沙箱（本课）** | 就算做了，最坏会怎样？ | **内核**：命名空间、cgroup、seccomp、只读根 |

## 设计

`SandboxRunner` 是一个 `Runner`（A.7 里为此预留的接口）：给它 `dir`、`script`、`env`，它返回的不再是 `bash -c script`，而是：

```
minibox -rootfs R -rwbind WS:WS -cwd DIR [限制…] [-bind …] [-env …] /bin/sh -c SCRIPT
```

几个**需要想清楚**的决定：

1. **工作区挂载在和宿主完全相同的路径上**（`-rwbind /home/u/proj:/home/u/proj`），而不是统一挂到 `/work`。原因：模型同时用 `read_file`（宿主路径）和 `bash`（沙箱路径），如果两边路径不一样，它会把 `bash` 里 `pwd` 打印的 `/work/x.go` 传给 `read_file`，然后被路径检查拒绝。**同一个文件在两个世界里叫同一个名字**，是最省心的设计。代价：minibox 会在 rootfs 目录里为挂载点建空目录；
2. **只挂工作区读写**，其余都是 rootfs 自带的只读内容 + 可选的只读绑定（`Binds`，比如把宿主的 `/usr/local/go` 只读挂进去，沙箱里才有 Go 工具链）；
3. **宿主环境变量不进沙箱。** 沙箱的环境 = minibox 的默认 + 白名单里的几个无害变量（`PAGER`、`NO_COLOR`、`TERM` 等）+ 你显式配置的 `Env`。即使 `CleanEnv` 的黑名单漏掉了某个叫 `FOO_CREDENTIALS` 的变量，它也进不去——**白名单比黑名单可靠**；
4. **超时让 minibox 自己先到。** Agent 的 bash 工具有一个 ctx 超时（默认 120 秒），超时就杀进程组。直接杀 minibox 宿主进程虽然也能收场（沙箱 init 设了 `Pdeathsig`），但不如让 minibox 自己的超时先触发：它会干净地回收 cgroup 并报告 `reason=timeout`。所以把 ctx 的剩余时间减 1 秒，作为 `-timeout` 传下去；
5. **构造命令失败不 panic，也不悄悄退回宿主执行。** `Runner` 的签名不能返回 error，办法是设置 `cmd.Err`——`Run` 会原样返回它，bash 工具会把它显示给模型。**沙箱配置错了就应该直接失败，绝不能"沙箱没配好所以直接在宿主上跑"**；
6. **`Prefix`**：minibox 需要 root。普通用户可以配成 `["sudo", "-n"]`（`-n` 表示不弹密码提示，否则会卡住）；
7. **`UID`**：minibox 默认以 uid 65534（nobody）运行沙箱里的程序。工作区是你的目录，nobody 写不进去，或者写出来的文件属主是 nobody。把 `UID` 设成你的 uid，沙箱写出的文件就归你。

## 第 1 步：SandboxRunner

**新建 `agent/sandbox.go`**

```go
package agent

import (
	"context"
	"fmt"
	"os/exec"
	"path/filepath"
	"slices"
	"sort"
	"strconv"
	"strings"
	"time"
)

// sandboxEnvPass 是允许从宿主环境传进沙箱的变量：都是让命令更适合非交互执行的无害变量。
var sandboxEnvPass = []string{"PAGER", "GIT_PAGER", "GIT_TERMINAL_PROMPT", "NO_COLOR", "TERM"}

// SandboxRunner 让 bash 工具通过 minibox 在沙箱里执行命令。把它的 Runner 方法赋给 Bash.Runner。
type SandboxRunner struct {
	// Prefix 是放在 minibox 前面的命令，比如 {"sudo", "-n"}。minibox 需要 root。
	Prefix []string
	// Bin 是 minibox 可执行文件，空表示在 PATH 里找 "minibox"。
	Bin string
	// Rootfs 是沙箱的根文件系统目录（绝对路径，必填）。里面至少要有 Shell。
	Rootfs string
	// Workspace 是宿主上的工作区根目录（绝对路径，必填）。它被读写挂载到沙箱里的同一个路径。
	Workspace string
	// Shell 是沙箱里的 shell，空表示 /bin/sh。
	Shell string
	// Net 为 true 时沙箱共享宿主网络。默认没有网络。
	Net bool
	// MemMiB、Pids、CPU 是资源上限，0 表示用 minibox 的默认值（256 MiB、64 个进程、100 即一个核）。
	// 编译大型项目要调大。
	MemMiB int64
	Pids   int
	CPU    int
	// UID 是沙箱里程序的 uid/gid，0 表示用 minibox 的默认值（65534）。
	UID int
	// Binds 是只读绑定 宿主路径 → 沙箱路径，比如把宿主的工具链挂进去。
	Binds map[string]string
	// Env 是额外的环境变量 KEY=VALUE。
	Env []string
}

// failedCmd 返回一个永远不会启动的命令：Run 会返回 err。
func failedCmd(ctx context.Context, err error) *exec.Cmd {
	cmd := exec.CommandContext(ctx, "false")
	cmd.Err = err
	return cmd
}

// Runner 实现 Runner 接口。
func (s *SandboxRunner) Runner(ctx context.Context, dir, script string, env []string) *exec.Cmd {
	ws := filepath.Clean(s.Workspace)
	switch {
	case s.Rootfs == "" || !filepath.IsAbs(s.Rootfs):
		return failedCmd(ctx, fmt.Errorf("沙箱配置错误: Rootfs 必须是绝对路径，得到 %q", s.Rootfs))
	case s.Workspace == "" || !filepath.IsAbs(ws) || ws == "/":
		return failedCmd(ctx, fmt.Errorf("沙箱配置错误: Workspace 必须是绝对路径，而且不能是 /，得到 %q", s.Workspace))
	case strings.Contains(ws, ":"):
		return failedCmd(ctx, fmt.Errorf("沙箱配置错误: 工作区路径 %q 含有冒号，minibox 的 -rwbind 无法表示", ws))
	case !within(ws, filepath.Clean(dir)):
		return failedCmd(ctx, fmt.Errorf("命令的工作目录 %s 在工作区之外（工作区是 %s），沙箱里没有这个目录", dir, ws))
	}
	bin := s.Bin
	if bin == "" {
		bin = "minibox"
	}
	argv0 := append(slices.Clone(s.Prefix), bin)
	path, err := exec.LookPath(argv0[0])
	if err != nil {
		return failedCmd(ctx, fmt.Errorf("找不到 %q: %v（先 go build ./cmd/minibox，或者设置 Bin）", argv0[0], err))
	}

	args := []string{"-rootfs", s.Rootfs, "-rwbind", ws + ":" + ws, "-cwd", filepath.Clean(dir)}
	if s.Net {
		args = append(args, "-net")
	}
	if s.MemMiB > 0 {
		args = append(args, "-mem", strconv.FormatInt(s.MemMiB, 10))
	}
	if s.Pids > 0 {
		args = append(args, "-pids", strconv.Itoa(s.Pids))
	}
	if s.CPU > 0 {
		args = append(args, "-cpu", strconv.Itoa(s.CPU))
	}
	if s.UID > 0 {
		args = append(args, "-uid", strconv.Itoa(s.UID))
	}
	if dl, ok := ctx.Deadline(); ok {
		// 让 minibox 自己的超时先到：它会干净地回收 cgroup 并报告 reason=timeout。
		secs := max(int(time.Until(dl).Seconds())-1, 1)
		args = append(args, "-timeout", strconv.Itoa(secs)+"s")
	}
	hosts := make([]string, 0, len(s.Binds))
	for host := range s.Binds {
		hosts = append(hosts, host)
	}
	sort.Strings(hosts) // 参数顺序要确定
	for _, host := range hosts {
		if strings.Contains(host, ":") || strings.Contains(s.Binds[host], ":") {
			return failedCmd(ctx, fmt.Errorf("沙箱配置错误: 绑定路径含有冒号: %s -> %s", host, s.Binds[host]))
		}
		args = append(args, "-bind", host+":"+s.Binds[host])
	}
	for _, kv := range env { // 宿主环境：只放行白名单里的变量
		name, _, _ := strings.Cut(kv, "=")
		if slices.Contains(sandboxEnvPass, name) {
			args = append(args, "-env", kv)
		}
	}
	for _, kv := range s.Env {
		args = append(args, "-env", kv)
	}
	shell := s.Shell
	if shell == "" {
		shell = "/bin/sh"
	}
	args = append(args, shell, "-c", script)

	cmd := exec.CommandContext(ctx, path, append(argv0[1:], args...)...)
	cmd.Env = []string{} // minibox 自己不需要环境变量；沙箱里的环境由上面的 -env 决定
	return cmd
}
```

**一个细节：`Args[0]`。** `exec.CommandContext(ctx, path, …)` 的第一个参数是要执行的程序，`Args[0]` 是 `path`，后面才是我们传的参数。如果有 `Prefix`（比如 `sudo -n`），要执行的程序是 `sudo`，`minibox` 就成了它的第一个参数——所以上面 `argv0[1:]` 放在 `args` 前面。

## 第 2 步：沙箱里的 bash 可以不问

用了沙箱，如果每条 bash 命令还要问用户，沙箱的价值就少了一半。给权限系统加一个**显式开关** `SandboxAutoAllow`：为 true 时，bash 命令不再询问。

**但这个开关要克制：**

- `deny` 规则**仍然有效**（比如 `bash(git push:*)`——推送是在沙箱外产生影响的，沙箱管不到）；
- 计划模式**仍然只读**；
- 只对 `bash` 生效；写文件的规则不变；
- **工作区是读写挂载的**：沙箱里的 `rm -rf .` 会真的删掉你工作区的文件。沙箱防的是"伤到工作区之外"，不是"伤到工作区之内"。所以用它的前提是：工作区在 git 里，重要改动已经提交。

**修改 `agent/permissions.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
// WS 用来规范化路径（解析 .. 和符号链接）。可以为 nil。
WS *Workspace
```

新：

```go
// WS 用来规范化路径（解析 .. 和符号链接）。可以为 nil。
WS *Workspace

// SandboxAutoAllow 为 true 时，bash 命令不再询问用户（前提是 bash 在沙箱里运行）。
// deny 规则和计划模式仍然有效。注意沙箱不保护工作区本身：工作区是读写挂载的。
SandboxAutoAllow bool
```

**修改 `agent/permissions.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
if p.allowed(name, input) || readOnly {
	return true, ""
}
switch p.Mode {
```

新：

```go
if p.allowed(name, input) || readOnly {
	return true, ""
}
if name == "bash" && p.SandboxAutoAllow {
	return true, ""
}
switch p.Mode {
```

## 第 3 步：让模型知道自己在沙箱里

模型默认认为 bash 跑在一台正常的开发机上：`curl` 能联网，`go` 在 PATH 里，家目录可写。沙箱里这些都不成立，它看到 `curl: not found` 或者联网失败会以为是命令写错了，反复折腾。所以在系统提示词的**动态块**里告诉它（静态块要保持不变，缓存才有效）。

**修改 `agent/prompt.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	// Skills 是已加载的技能，它们的目录会放进系统提示词。可以为 nil。
	Skills *Skills
}
```

新：

```go
	// Skills 是已加载的技能，它们的目录会放进系统提示词。可以为 nil。
	Skills *Skills
	// Sandbox 为 true 表示 bash 在沙箱里运行，提示词里要说明沙箱的限制。
	Sandbox bool
}
```

**修改 `agent/prompt.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
cfg.Cwd, git, runtime.GOOS, runtime.GOARCH, now().Format("2006-01-02"))
```

新：

```go
	cfg.Cwd, git, runtime.GOOS, runtime.GOARCH, now().Format("2006-01-02"))
if cfg.Sandbox {
	dyn.WriteString("- bash 命令在沙箱里运行：只能读写工作区（路径和上面的工作目录相同）和沙箱自带的只读根文件系统，没有网络，看不到宿主的环境变量和凭据，有内存/进程数/时间限制。命令找不到、联网失败、权限不足大多是沙箱的限制，不是命令写错了：不要反复重试，把限制告诉用户。\n")
}
```

## 第 4 步：测试

两层测试：

1. **参数构造**——直接检查 `cmd.Args`，不执行任何东西。这是最重要的一层：沙箱出问题往往是参数错了一个位置，而这类错误**悄无声息**（比如 `-rwbind` 漏了，命令照样跑，只是看不到工作区）；
2. **接线**——用一个**假的 minibox**（一个 shell 脚本：记录参数，再在宿主上执行最后的脚本）走完 `Bash` 工具 → `Runner` → 子进程 → 退出码的整条链路；
3. 最后还有一个**真实 minibox 的端到端测试**，默认跳过（需要 root、minibox 二进制和一个带 shell 的 rootfs），用环境变量打开。

**新建 `agent/sandbox_test.go`**

```go
package agent

import (
	"context"
	"os"
	"os/exec"
	"path/filepath"
	"slices"
	"strconv"
	"strings"
	"testing"
	"time"
)

// shBin 是一个肯定存在的可执行文件，充当“minibox”：参数测试只看 cmd.Args，不会真的执行它。
func shBin(t *testing.T) string {
	t.Helper()
	p, err := exec.LookPath("sh")
	if err != nil {
		t.Skip("没有 sh")
	}
	return p
}

func TestSandboxRunnerBuildsArguments(t *testing.T) {
	sh := shBin(t)
	sr := &SandboxRunner{
		Bin: sh, Rootfs: "/rf", Workspace: "/ws/proj", MemMiB: 512, Pids: 128, CPU: 200, UID: 1000,
		Binds: map[string]string{"/usr/local/go": "/usr/local/go", "/opt/x": "/x"},
		Env:   []string{"GOFLAGS=-mod=mod"},
	}
	env := []string{"PATH=/host/bin", "NO_COLOR=1", "TERM=dumb", "ANTHROPIC_API_KEY=sk-x", "HOME=/root", "FOO_CREDENTIALS=zzz"}
	cmd := sr.Runner(context.Background(), "/ws/proj/sub", "echo hi", env)
	if cmd.Err != nil {
		t.Fatal(cmd.Err)
	}
	want := []string{sh,
		"-rootfs", "/rf", "-rwbind", "/ws/proj:/ws/proj", "-cwd", "/ws/proj/sub",
		"-mem", "512", "-pids", "128", "-cpu", "200", "-uid", "1000",
		"-bind", "/opt/x:/x", "-bind", "/usr/local/go:/usr/local/go",
		"-env", "NO_COLOR=1", "-env", "TERM=dumb", "-env", "GOFLAGS=-mod=mod",
		"/bin/sh", "-c", "echo hi"}
	if !slices.Equal(cmd.Args, want) {
		t.Fatalf("参数不对:\n得到 %q\n期望 %q", cmd.Args, want)
	}
	// 宿主环境里的密钥一个都没进去（白名单，不是黑名单）；minibox 进程自己的环境是空的。
	if joined := strings.Join(cmd.Args, " "); strings.Contains(joined, "sk-x") || strings.Contains(joined, "zzz") || strings.Contains(joined, "HOME=") {
		t.Fatalf("宿主环境泄露进了沙箱: %s", joined)
	}
	if cmd.Env == nil || len(cmd.Env) != 0 {
		t.Fatalf("minibox 进程的环境应该是空的: %v", cmd.Env)
	}
	// 可选项：-net、自定义 shell。
	sr2 := &SandboxRunner{Bin: sh, Rootfs: "/rf", Workspace: "/ws", Net: true, Shell: "/bin/bash"}
	args := sr2.Runner(context.Background(), "/ws", "x", nil).Args
	if !slices.Contains(args, "-net") || args[len(args)-3] != "/bin/bash" || slices.Contains(args, "-mem") {
		t.Fatalf("%q", args)
	}
}

func TestSandboxRunnerTimeoutAndPrefix(t *testing.T) {
	sh := shBin(t)
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	cmd := (&SandboxRunner{Bin: sh, Rootfs: "/rf", Workspace: "/ws"}).Runner(ctx, "/ws", "x", nil)
	i := slices.Index(cmd.Args, "-timeout")
	if i < 0 {
		t.Fatalf("有 ctx 超时就该传 -timeout: %q", cmd.Args)
	}
	secs, err := strconv.Atoi(strings.TrimSuffix(cmd.Args[i+1], "s"))
	if err != nil || secs < 7 || secs > 9 { // 比 ctx 的剩余时间短一点，让 minibox 自己的超时先触发
		t.Fatalf("-timeout %q", cmd.Args[i+1])
	}
	// 没有 ctx 超时就不传。
	cmd = (&SandboxRunner{Bin: sh, Rootfs: "/rf", Workspace: "/ws"}).Runner(context.Background(), "/ws", "x", nil)
	if slices.Contains(cmd.Args, "-timeout") {
		t.Fatalf("%q", cmd.Args)
	}
	// 即将到期时也至少给 1 秒。
	ctx2, cancel2 := context.WithTimeout(context.Background(), 300*time.Millisecond)
	defer cancel2()
	cmd = (&SandboxRunner{Bin: sh, Rootfs: "/rf", Workspace: "/ws"}).Runner(ctx2, "/ws", "x", nil)
	if i := slices.Index(cmd.Args, "-timeout"); i < 0 || cmd.Args[i+1] != "1s" {
		t.Fatalf("%q", cmd.Args)
	}
	// Prefix：要执行的程序是 Prefix[0]，minibox 成了它的参数。
	env, _ := exec.LookPath("env")
	cmd = (&SandboxRunner{Prefix: []string{env, "X=1"}, Bin: sh, Rootfs: "/rf", Workspace: "/ws"}).Runner(context.Background(), "/ws", "x", nil)
	if cmd.Path != env || !slices.Equal(cmd.Args[:3], []string{env, "X=1", sh}) || cmd.Args[3] != "-rootfs" {
		t.Fatalf("%q %q", cmd.Path, cmd.Args)
	}
}

func TestSandboxRunnerRefusesBadConfig(t *testing.T) {
	sh := shBin(t)
	good := func() *SandboxRunner { return &SandboxRunner{Bin: sh, Rootfs: "/rf", Workspace: "/ws"} }
	cases := map[string]struct {
		mutate func(*SandboxRunner)
		dir    string
		msg    string
	}{
		"没有 rootfs":   {func(s *SandboxRunner) { s.Rootfs = "" }, "/ws", "Rootfs"},
		"相对 rootfs":   {func(s *SandboxRunner) { s.Rootfs = "rf" }, "/ws", "Rootfs"},
		"没有工作区":       {func(s *SandboxRunner) { s.Workspace = "" }, "/ws", "Workspace"},
		"工作区是根":       {func(s *SandboxRunner) { s.Workspace = "/" }, "/", "Workspace"},
		"工作区有冒号":      {func(s *SandboxRunner) { s.Workspace = "/a:b" }, "/a:b", "冒号"},
		"目录在工作区外":     {func(*SandboxRunner) {}, "/other", "工作区之外"},
		"目录是前缀骗局":     {func(*SandboxRunner) {}, "/ws2", "工作区之外"},
		"绑定路径有冒号":     {func(s *SandboxRunner) { s.Binds = map[string]string{"/a:b": "/x"} }, "/ws", "冒号"},
		"找不到 minibox": {func(s *SandboxRunner) { s.Bin = "definitely-not-a-binary-xyz" }, "/ws", "找不到"},
	}
	for name, c := range cases {
		s := good()
		c.mutate(s)
		cmd := s.Runner(context.Background(), c.dir, "echo hi", nil)
		if cmd.Err == nil || !strings.Contains(cmd.Err.Error(), c.msg) {
			t.Errorf("%s: cmd.Err = %v，期望包含 %q", name, cmd.Err, c.msg)
		}
		if err := cmd.Run(); err == nil { // 绝不能悄悄退回到别的执行方式
			t.Errorf("%s: 配置错误时命令不该被执行", name)
		}
	}
}

// fakeMinibox 写一个假的 minibox：把参数记录到 argv.txt，再在 -cwd 目录里用宿主的 sh 执行最后的脚本。
func fakeMinibox(t *testing.T) (bin, argvFile string) {
	t.Helper()
	dir := t.TempDir()
	bin, argvFile = filepath.Join(dir, "minibox"), filepath.Join(dir, "argv.txt")
	script := `#!/bin/sh
out="$(dirname "$0")/argv.txt"
: > "$out"
for a in "$@"; do printf '%s\n' "$a" >> "$out"; done
cwd=""
while [ $# -gt 0 ]; do
  case "$1" in
    -cwd) cwd="$2"; shift 2;;
    -rootfs|-rwbind|-bind|-env|-timeout|-mem|-pids|-cpu|-uid) shift 2;;
    -net) shift;;
    *) break;;
  esac
done
shift 2
cd "$cwd" || exit 125
sh -c "$1"
code=$?
echo "[minibox] reason=exited exit=$code" >&2
exit $code
`
	if err := os.WriteFile(bin, []byte(script), 0o755); err != nil {
		t.Fatal(err)
	}
	return bin, argvFile
}

func TestBashThroughSandboxRunner(t *testing.T) {
	bin, argvFile := fakeMinibox(t)
	ws := t.TempDir()
	if err := os.Mkdir(filepath.Join(ws, "sub"), 0o755); err != nil {
		t.Fatal(err)
	}
	sr := &SandboxRunner{Bin: bin, Rootfs: "/rf", Workspace: ws}
	tool := func(dir string) Tool { return BashTool(&Bash{Dir: dir, Runner: sr.Runner}) }

	out, err := call(t, tool(filepath.Join(ws, "sub")), `{"command":"echo hi && pwd","timeout":20}`)
	if err != nil {
		t.Fatal(err)
	}
	if !strings.Contains(out, "hi\n"+filepath.Join(ws, "sub")) || !strings.Contains(out, "[minibox] reason=exited exit=0") {
		t.Fatalf("%q", out)
	}
	argv := readFile(t, argvFile)
	for _, want := range []string{"-rootfs\n/rf\n", "-rwbind\n" + ws + ":" + ws + "\n", "-cwd\n" + filepath.Join(ws, "sub") + "\n", "-timeout\n", "/bin/sh\n-c\necho hi && pwd\n"} {
		if !strings.Contains(argv, want) {
			t.Errorf("minibox 的参数里缺少 %q:\n%s", want, argv)
		}
	}
	// minibox 的退出码照常翻译成 bash 工具的错误。
	if _, err := call(t, tool(ws), `{"command":"exit 3"}`); err == nil || !strings.Contains(err.Error(), "[退出码 3]") {
		t.Fatalf("%v", err)
	}
	// 工作目录在工作区之外：直接失败，命令一个字都没执行。
	if _, err := call(t, tool(t.TempDir()), `{"command":"touch should-not-exist"}`); err == nil || !strings.Contains(err.Error(), "工作区之外") {
		t.Fatalf("%v", err)
	}
}

func TestSandboxAutoAllowBash(t *testing.T) {
	ctx := context.Background()
	bash := BashTool(&Bash{})
	echo, rm := []byte(`{"command":"echo hi"}`), []byte(`{"command":"rm -rf x"}`)
	p := &Permissions{} // 没有批准器：需要询问的操作都会被拒绝
	if ok, _ := p.Check(ctx, bash, echo); ok {
		t.Fatal("默认情况下 bash 需要批准")
	}
	p.SandboxAutoAllow = true
	if ok, why := p.Check(ctx, bash, echo); !ok {
		t.Fatal(why)
	}
	// deny 规则仍然有效。
	deny, err := ParseRules([]string{"bash(rm:*)"})
	if err != nil {
		t.Fatal(err)
	}
	p.Deny = deny
	if ok, _ := p.Check(ctx, bash, rm); ok {
		t.Fatal("沙箱不能让 deny 规则失效")
	}
	// 计划模式仍然只读。
	p.Deny, p.Mode = nil, ModePlan
	if ok, _ := p.Check(ctx, bash, echo); ok {
		t.Fatal("计划模式下 bash 不能执行")
	}
	// 只对 bash 生效。
	p.Mode = ModeDefault
	f := newFiles(t, nil)
	if ok, _ := p.Check(ctx, WriteFileTool(f), []byte(`{"path":"a.txt","content":"x"}`)); ok {
		t.Fatal("写文件仍然要批准")
	}
}

func TestSystemPromptMentionsSandbox(t *testing.T) {
	cwd := t.TempDir()
	on, off := BuildSystem(PromptConfig{Cwd: cwd, Sandbox: true}), BuildSystem(PromptConfig{Cwd: cwd})
	if !strings.Contains(on[1].Text, "沙箱") || strings.Contains(off[1].Text, "沙箱") {
		t.Fatal("只有在沙箱里才该提到沙箱")
	}
	if on[0].Text != off[0].Text {
		t.Fatal("稳定的第一块不能因为沙箱而变化，否则缓存失效")
	}
}

// TestSandboxWithRealMinibox 用真正的 minibox 走一遍。默认跳过：需要 root、minibox 二进制，
// 和一个带 /bin/sh、cat、sleep 的 rootfs。
//
//	MINIBOX_BIN=/path/to/minibox MINIBOX_ROOTFS=/path/to/rootfs go test ./agent -run RealMinibox -v
func TestSandboxWithRealMinibox(t *testing.T) {
	bin, rootfs := os.Getenv("MINIBOX_BIN"), os.Getenv("MINIBOX_ROOTFS")
	if bin == "" || rootfs == "" {
		t.Skip("设置 MINIBOX_BIN 和 MINIBOX_ROOTFS 后运行真实的端到端测试")
	}
	if os.Getuid() != 0 {
		t.Skip("minibox 需要 root")
	}
	ws := t.TempDir()
	if err := os.Chown(ws, 65534, 65534); err != nil { // 沙箱里的程序默认是 nobody，要让它能写工作区
		t.Fatal(err)
	}
	put(t, filepath.Join(ws, "hello.txt"), "来自宿主\n")
	_ = os.Chown(filepath.Join(ws, "hello.txt"), 65534, 65534)
	t.Setenv("ANTHROPIC_API_KEY", "sk-must-not-leak")
	sr := &SandboxRunner{Bin: bin, Rootfs: rootfs, Workspace: ws, MemMiB: 128, Pids: 32}
	tool := BashTool(&Bash{Dir: ws, Runner: sr.Runner})

	// 能读写工作区：沙箱里写的文件在宿主上看得见。
	out, err := call(t, tool, `{"command":"cat hello.txt && echo 沙箱里写的 > out.txt","timeout":20}`)
	if err != nil || !strings.Contains(out, "来自宿主") || !strings.Contains(out, "reason=exited") {
		t.Fatalf("%v %q", err, out)
	}
	if got := readFile(t, filepath.Join(ws, "out.txt")); got != "沙箱里写的\n" {
		t.Fatalf("%q", got)
	}
	// 宿主的环境变量（密钥）进不去。
	if out, _ := call(t, tool, `{"command":"echo key=[$ANTHROPIC_API_KEY]","timeout":20}`); !strings.Contains(out, "key=[]") || strings.Contains(out, "sk-must-not-leak") {
		t.Fatalf("%q", out)
	}
	// 看不到宿主的文件系统：宿主的 /root 在沙箱里不存在。
	if out, err := call(t, tool, `{"command":"ls /root","timeout":20}`); err == nil {
		t.Fatalf("沙箱里不该看到宿主的 /root: %q", out)
	}
	// 超时由 minibox 自己收场。
	start := time.Now()
	_, err = call(t, tool, `{"command":"sleep 60","timeout":3}`)
	if err == nil || !strings.Contains(err.Error(), "reason=timeout") || time.Since(start) > 10*time.Second {
		t.Fatalf("%v (%v)", err, time.Since(start))
	}
}
```

## 第 5 步：运行

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./agent -v -count=1 -race -run 'Sandbox|BashThroughSandbox|SystemPromptMentionsSandbox'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestSandboxRunnerBuildsArguments
--- PASS: TestSandboxRunnerBuildsArguments (0.00s)
=== RUN   TestSandboxRunnerTimeoutAndPrefix
--- PASS: TestSandboxRunnerTimeoutAndPrefix (0.00s)
=== RUN   TestSandboxRunnerRefusesBadConfig
--- PASS: TestSandboxRunnerRefusesBadConfig (0.00s)
=== RUN   TestBashThroughSandboxRunner
--- PASS: TestBashThroughSandboxRunner (0.02s)
=== RUN   TestSandboxAutoAllowBash
--- PASS: TestSandboxAutoAllowBash (0.00s)
=== RUN   TestSystemPromptMentionsSandbox
--- PASS: TestSystemPromptMentionsSandbox (0.00s)
=== RUN   TestSandboxWithRealMinibox
    sandbox_test.go:240: 设置 MINIBOX_BIN 和 MINIBOX_ROOTFS 后运行真实的端到端测试
--- SKIP: TestSandboxWithRealMinibox (0.00s)
PASS
ok  	example.com/miniagent/agent	1.079s
```

运行：

```bash
go test ./... -race -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniagent/agent	7.927s
ok  	example.com/miniagent/llm	1.180s
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| `Args[0]` 与程序路径搞混 | 加了 `Prefix`（如 `sudo -n`）时程序是 `sudo`，`minibox` 变成它的第一个参数；构造参数错一个位置，命令照样跑，只是看不到工作区，悄无声息 |
| 沙箱开了仍逐条询问 | 沙箱价值少一半；用显式开关 `SandboxAutoAllow`，且只对沙箱里的 bash 生效 |
| 工作区读写绑定漏了 `-rwbind` | 命令能跑但看不到（或改不了）工作区；参数构造测试要直接检查 `cmd.Args` |
| 没告诉模型自己在沙箱里 | 它把 `curl: not found`、联网失败当成命令写错，反复重试 |
| 以为沙箱里只有 bash 受保护就够了 | 读写文件工具、钩子仍在宿主机上跑；只有 `bash` 被沙箱隔离 |
| 沙箱工作区是可读写的 | 沙箱里 `rm -rf .` 是真的删光工作区；挂载点不是快照 |

## 思考题

1. （原理）沙箱把什么问题换成了什么问题？
2. （变形）模型在沙箱里执行 `curl https://example.com`，会发生什么？这对系统提示词意味着什么？
3. （场景）单元测试通过了，为什么还需要一个跳过的“真实 minibox 端到端测试”？
4. （设计）`SandboxAutoAllow` 为什么必须是显式开关，而不是“有沙箱就自动放行”？

## 艾宾浩斯复习区

**次日**：说出沙箱解决的问题类型的转换，以及为什么只有 bash 被沙箱化。

**第 4 天**：写出 `SandboxRunner` 构造出的完整命令行，并指出每个参数的作用。

- 答案要点（先自己做，再看答案）
    1. 把“判断每条命令是否安全”换成“限制破坏半径”：命令即使恶意，也只能在隔离的文件系统/网络/进程空间里作恶。
    2. 默认没有网络（`-net` 才共享宿主网络），失败；提示词要明确告诉模型“没有联网”，让它换思路而不是重试。
    3. 单元测试用假 minibox 验证参数和接线；真实的隔离效果（挂载、PID、权限）只有真的跑 minibox 才能确认，它需要 root、二进制和 rootfs，所以默认跳过、用环境变量打开。
    4. 沙箱可能配置不当（比如读写绑定了整个家目录）；让用户明确声明“我信任这个沙箱”，默认保守。

> ⚠️
>
> **需核对**：**仅在本地 Linux/root 用 dash rootfs 对真实 minibox 做过一次端到端验证**；cgroup v2 代码路径和 arm64 syscall 号未验证；PID 1 信号转发没有单独验证。minibox 是教学实现，**不是生产隔离方案**（生产请看 gVisor、Firecracker、Kata 等）。
>
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 Anthropic API 的字段、模型名、窗口大小、缓存规则以官方文档为准，来源链接未逐条在线核对。

---

上一篇：[A.18 钩子（Hooks）：用你自己的脚本约束和扩展 Agent](A.18-%E9%92%A9%E5%AD%90%EF%BC%88Hooks%EF%BC%89%EF%BC%9A%E7%94%A8%E4%BD%A0%E8%87%AA%E5%B7%B1%E7%9A%84%E8%84%9A%E6%9C%AC%E7%BA%A6%E6%9D%9F%E5%92%8C%E6%89%A9%E5%B1%95-Agent.md)　｜　下一篇：[A.20 组装：settings.json、命令行与主程序](A.20-%E7%BB%84%E8%A3%85%EF%BC%9Asettings.json%E3%80%81%E5%91%BD%E4%BB%A4%E8%A1%8C%E4%B8%8E%E4%B8%BB%E7%A8%8B%E5%BA%8F.md)
