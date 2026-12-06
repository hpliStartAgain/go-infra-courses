# O.6 出站策略模型：目标语法、匹配规则与可回滚的 Engine

> 必修 ｜ 建议 90 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 90 分钟｜前置：O.1｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

egress（出站控制）部分的第一课，只做最底层、最纯粹的**策略模型**：一份策略长什么样、一个目标（域名、通配、IP、网段）怎么匹配、多条规则冲突时谁优先，以及——最重要的——更新策略时如何做到“**要么全部生效，要么保持原样**”（多个 Applier 之间的事务性与回滚）。这一层没有任何网络代码，所以能被充分测试。

## 为什么要有这一课（和你的工作的联系）

agent 能在沙箱里跑任意命令，也就能 `curl` 任意地址：外传源码、下载恶意脚本、扫内网。出站管控是 Agent 平台的安全底线，而“两层防线必须一起生效或一起不生效”是任何多层策略系统（防火墙 + 代理、WAF + 网关）都会踩的坑。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `06-o6`。
**从这一课开始是 egress（出站控制）部分，共 5 课。** 先搞清楚它要解决什么问题：

agent 在沙箱里能跑任意命令，也就能 `curl` 任意地址——把你的源码发到别人的服务器、去下载恶意脚本、扫描内网。**出站网络必须可控**：只允许它访问 `pypi.org`、`*.github.com` 这类白名单，其余一律拒绝。

OpenSandbox 的做法是在沙箱 Pod 里放一个 **egress sidecar**，分两层：

1. **DNS 层**：沙箱里所有 DNS 查询被重定向到 sidecar 的 DNS 代理。域名不在白名单里 → 直接返回 NXDOMAIN，程序连 IP 都拿不到；
2. **网络层（nftables）**：光拦 DNS 不够——程序可以硬编码 IP，或自己跑 DoH。所以 sidecar 还要用 nftables 默认丢弃所有出站包，**只放行 DNS 代理刚刚放行过的那些 IP**（带 TTL 的动态集合）。

这五课依次做：**策略模型（本课）→ DNS 代理 → nftables 规则 → 动态 IP 集合 → sidecar 组装与策略 API**。

**本课**只做最底层、最纯粹的部分：一份策略长什么样、一个目标（域名/通配/IP/网段）怎么匹配、多条规则冲突时谁优先，以及——很重要的——**更新策略时如何做到"要么全部生效，要么保持原样"**。这一层没有任何网络代码，所以能被充分测试。

**策略的 JSON 长这样**（与 OpenSandbox 的 NetworkPolicy 一致）：

```json
{
  "defaultAction": "deny",
  "egress": [
    {"action": "allow", "target": "pypi.org"},
    {"action": "allow", "target": "*.github.com"},
    {"action": "deny",  "target": "10.0.0.0/8"}
  ]
}
```

**四种目标**：

| 写法 | 含义 | 作用于 |
| --- | --- | --- |
| `pypi.org` | 恰好这个域名 | DNS 查询 |
| `*.github.com` | 所有**子域名**（`api.github.com`、`a.b.github.com`），**不含** `github.com` 本身 | DNS 查询 |
| `1.2.3.4` / `::1` | 单个 IP | 出站连接 |
| `10.0.0.0/8` | 网段 | 出站连接 |

**优先级**（从高到低）：运维配置的 `AlwaysDeny`（比如云厂商的元数据地址 `169.254.169.254`，用户无论如何不能放行）→ `AlwaysAllow`（比如集群 DNS）→ 用户规则（**自上而下，第一条匹配的生效**）→ `defaultAction`。

有两处设计要提前说明：

- 域名规则只匹配**域名查询**，IP 规则只匹配**IP 连接**，互不干扰。`deny 10.0.0.0/8` 不会让 `internal.example.com` 的 DNS 查询失败——但它解析出的 `10.1.2.3` 在网络层会被拒绝。
- 通配符不含裸域名，是因为大多数人写 `*.github.com` 时的意图确实是"子域"；想要两者都放行就写两条。这个选择与 OpenSandbox 一致，也避免了 `*.com` 这样的写法悄悄放行整个 TLD 之外的东西。

**第 1 步：目标的解析与校验。** 解析函数 `parseTarget` 返回一个**已规范化**的结构：域名转小写、去掉末尾的点（DNS 里 `Example.COM.` 和 `example.com` 是同一个名字）、CIDR 取网络地址（`10.1.2.3/8` → `10.0.0.0/8`）。**在入口处规范化一次，匹配时就不用再操心大小写和尾点了**——这是一个通用的好习惯：校验和规范化放在边界，内部代码信任规范化后的数据。

域名校验按 RFC 1035/1123：每个标签 1–63 个字符、字母数字和连字符、不能以连字符开头或结尾，总长 ≤ 253。我们额外允许下划线（`_dmarc.example.com` 这类名字在实际的 DNS 里存在）。

IPv4-mapped IPv6 地址（`::ffff:1.2.3.4`）要先 `Unmap()` 成 IPv4，否则 `1.2.3.4` 的规则匹配不上它——这是一个经典的绕过手法。

**新建 `egress/target.go`**

```go
package egress

import (
	"fmt"
	"net/netip"
	"strings"
)

type targetKind int

const (
	kindDomain targetKind = iota
	kindWildcard
	kindIP
	kindCIDR
)

func (k targetKind) String() string {
	return [...]string{"domain", "wildcard", "ip", "cidr"}[k]
}

// target 是解析并规范化后的规则目标。
type target struct {
	kind   targetKind
	name   string       // domain：完整域名；wildcard：后缀（不含 "*."）
	prefix netip.Prefix // ip（/32 或 /128）和 cidr
}

// normalizeName 把域名转成小写并去掉末尾的点。
func normalizeName(s string) string {
	return strings.TrimSuffix(strings.ToLower(strings.TrimSpace(s)), ".")
}

func validDomain(name string) error {
	if name == "" || len(name) > 253 {
		return fmt.Errorf("invalid domain length")
	}
	for _, label := range strings.Split(name, ".") {
		if label == "" || len(label) > 63 {
			return fmt.Errorf("bad label %q", label)
		}
		if label[0] == '-' || label[len(label)-1] == '-' {
			return fmt.Errorf("label %q starts or ends with '-'", label)
		}
		for _, c := range label {
			ok := c >= 'a' && c <= 'z' || c >= '0' && c <= '9' || c == '-' || c == '_'
			if !ok {
				return fmt.Errorf("label %q contains %q", label, c)
			}
		}
	}
	return nil
}

func parseTarget(s string) (target, error) {
	s = strings.TrimSpace(s)
	if s == "" {
		return target{}, fmt.Errorf("target must not be empty")
	}
	if strings.Contains(s, "/") {
		p, err := netip.ParsePrefix(s)
		if err != nil {
			return target{}, fmt.Errorf("bad CIDR %q: %w", s, err)
		}
		return target{kind: kindCIDR, prefix: unmapPrefix(p).Masked()}, nil
	}
	if a, err := netip.ParseAddr(s); err == nil {
		a = a.Unmap()
		return target{kind: kindIP, prefix: netip.PrefixFrom(a, a.BitLen())}, nil
	}
	name := normalizeName(s)
	if suffix, ok := strings.CutPrefix(name, "*."); ok {
		if err := validDomain(suffix); err != nil {
			return target{}, fmt.Errorf("bad wildcard %q: %w", s, err)
		}
		return target{kind: kindWildcard, name: suffix}, nil
	}
	if err := validDomain(name); err != nil {
		return target{}, fmt.Errorf("bad domain %q: %w", s, err)
	}
	return target{kind: kindDomain, name: name}, nil
}

// unmapPrefix 把 ::ffff:a.b.c.d/N（N>=96）转成 a.b.c.d/(N-96)。
func unmapPrefix(p netip.Prefix) netip.Prefix {
	a := p.Addr()
	if a.Is4In6() && p.Bits() >= 96 {
		return netip.PrefixFrom(a.Unmap(), p.Bits()-96)
	}
	return p
}

// matchesName 判断域名 name（已规范化）是否命中这个域名类目标。
func (t target) matchesName(name string) bool {
	switch t.kind {
	case kindDomain:
		return name == t.name
	case kindWildcard:
		return strings.HasSuffix(name, "."+t.name) // 只匹配子域名，不含 t.name 本身
	}
	return false
}

// matchesIP 判断 IP 是否命中这个 IP 类目标。
func (t target) matchesIP(a netip.Addr) bool {
	if t.kind != kindIP && t.kind != kindCIDR {
		return false
	}
	return t.prefix.Contains(a.Unmap())
}

// String 返回规范化的写法，用于回显。
func (t target) String() string {
	switch t.kind {
	case kindWildcard:
		return "*." + t.name
	case kindDomain:
		return t.name
	case kindIP:
		return t.prefix.Addr().String()
	}
	return t.prefix.String()
}

func (t target) isIPKind() bool { return t.kind == kindIP || t.kind == kindCIDR }
```

**第 2 步：策略的编译与判定。** 用户传进来的是 `Policy`（原始 JSON 结构），校验后**编译**成 `Compiled`——规则已经解析好、按优先级排好序、带着"来源"标签（用于解释为什么被放行/拒绝）。判定函数 `Domain(name)` 和 `IP(addr)` 返回一个 `Decision`，里面有 `Reason`——**当一个沙箱的网络请求被拒时，用户最想知道的是"哪条规则拒的"**，把它作为一等公民返回，比事后加日志容易得多。

`Compiled` 一旦创建**永不修改**（不可变）。更新策略 = 编译一个新的、换掉指针。这样判定函数完全不需要锁——读到哪个版本就用哪个版本，天然一致。

**新建 `egress/policy.go`**

```go
package egress

import (
	"fmt"
	"net/netip"
)

type Action string

const (
	Allow Action = "allow"
	Deny  Action = "deny"
)

// Rule 是一条出站规则。
type Rule struct {
	Action Action `json:"action"`
	Target string `json:"target"`
}

// Policy 是用户提交的出站策略。
type Policy struct {
	DefaultAction Action `json:"defaultAction"`
	Egress        []Rule `json:"egress"`
}

// Options 是运维配置的、用户不能覆盖的规则。
type Options struct {
	AlwaysDeny  []string // 比如云元数据地址
	AlwaysAllow []string // 比如集群 DNS
}

const maxRules = 1000

// Decision 是一次判定的结果。
type Decision struct {
	Allow  bool
	Reason string // 哪条规则做出的决定
}

type compiledRule struct {
	action Action
	t      target
	source string // "always-deny" | "always-allow" | "rule #3"
}

// Compiled 是编译后的策略，创建后不可变，可以被任意多个 goroutine 同时读取。
type Compiled struct {
	def   Action
	rules []compiledRule // 已按优先级排好序
	raw   Policy         // 规范化后的原始策略，用于 GET 回显
}

func parseAction(a Action) (Action, error) {
	switch a {
	case Allow, Deny:
		return a, nil
	}
	return "", fmt.Errorf("action must be %q or %q, got %q", Allow, Deny, a)
}

// Compile 校验并编译策略。DefaultAction 为空时默认 deny（出站控制要"默认关闭"）。
func Compile(p Policy, opt Options) (*Compiled, error) {
	if len(p.Egress) > maxRules {
		return nil, fmt.Errorf("too many rules: %d (max %d)", len(p.Egress), maxRules)
	}
	def := p.DefaultAction
	if def == "" {
		def = Deny
	}
	def, err := parseAction(def)
	if err != nil {
		return nil, fmt.Errorf("defaultAction: %w", err)
	}
	c := &Compiled{def: def, raw: Policy{DefaultAction: def, Egress: []Rule{}}}

	add := func(a Action, text, source string) error {
		t, err := parseTarget(text)
		if err != nil {
			return fmt.Errorf("%s: %w", source, err)
		}
		c.rules = append(c.rules, compiledRule{action: a, t: t, source: source})
		return nil
	}
	for _, s := range opt.AlwaysDeny {
		if err := add(Deny, s, "always-deny"); err != nil {
			return nil, err
		}
	}
	for _, s := range opt.AlwaysAllow {
		if err := add(Allow, s, "always-allow"); err != nil {
			return nil, err
		}
	}
	for i, r := range p.Egress {
		a, err := parseAction(r.Action)
		if err != nil {
			return nil, fmt.Errorf("egress[%d]: %w", i, err)
		}
		if err := add(a, r.Target, fmt.Sprintf("rule #%d", i+1)); err != nil {
			return nil, fmt.Errorf("egress[%d]: %w", i, err)
		}
		c.raw.Egress = append(c.raw.Egress, Rule{Action: a, Target: c.rules[len(c.rules)-1].t.String()})
	}
	return c, nil
}

// Policy 返回规范化后的策略（不含运维规则）。
func (c *Compiled) Policy() Policy { return c.raw }

func (c *Compiled) decide(a Action, source string) Decision {
	return Decision{Allow: a == Allow, Reason: source}
}

// Domain 判定对域名 name 的 DNS 查询。只有域名类规则参与。
func (c *Compiled) Domain(name string) Decision {
	name = normalizeName(name)
	for _, r := range c.rules {
		if r.t.matchesName(name) {
			return c.decide(r.action, r.source)
		}
	}
	return c.decide(c.def, "default")
}

// IP 判定对 IP 的出站连接。只有 IP 类规则参与。
func (c *Compiled) IP(a netip.Addr) Decision {
	for _, r := range c.rules {
		if r.t.matchesIP(a) {
			return c.decide(r.action, r.source)
		}
	}
	return c.decide(c.def, "default")
}

// DefaultAction 返回默认动作。
func (c *Compiled) DefaultAction() Action { return c.def }

// IPRules 返回所有 IP 类规则（按优先级），供后面的 nftables 生成器使用。
func (c *Compiled) IPRules() []IPRule {
	var out []IPRule
	for _, r := range c.rules {
		if r.t.isIPKind() {
			out = append(out, IPRule{Action: r.action, Prefix: r.t.prefix, Source: r.source})
		}
	}
	return out
}

// IPRule 是一条 IP/CIDR 规则。
type IPRule struct {
	Action Action
	Prefix netip.Prefix
	Source string
}
```

**第 3 步：Engine——可回滚的策略更新。** `Engine` 持有当前策略的原子指针，并允许注册 **Applier**：策略变更时要做的"副作用"（比如后面的：重新生成并加载 nftables 规则）。

关键的一条语义是**事务性**：

1. 先 `Compile`——失败（语法错）→ 返回错误，旧策略原封不动；
2. 再依次调用所有 Applier——任何一个失败 → 返回错误，**旧策略仍然生效**，并且**已经成功的 Applier 会被再用旧策略调用一次来回滚**；
3. 全部成功才换指针。

为什么要这样？想象 nftables 加载失败了，但我们已经把内存里的策略换成了新的——DNS 层按新策略放行，网络层还是旧规则，两层不一致，要么误放行要么误拦截。**两层策略必须一起生效或一起不生效。**

另外 `Set` 用一把互斥锁串行化（策略更新是低频操作），而读取用 `atomic.Pointer`（高频，无锁）。

**新建 `egress/engine.go`**

```go
package egress

import (
	"fmt"
	"net/netip"
	"sync"
	"sync/atomic"
)

// Applier 在策略变更时执行副作用（比如更新 nftables）。old 在第一次设置时为 nil。
// 返回错误表示这次变更不能生效。
type Applier func(old, new *Compiled) error

// Engine 持有当前生效的策略。
type Engine struct {
	opt  Options
	mu   sync.Mutex // 串行化 Set
	cur  atomic.Pointer[Compiled]
	apps []Applier
}

// NewEngine 创建 Engine，初始策略是 initial（比如从环境变量读来的）。
func NewEngine(initial Policy, opt Options) (*Engine, error) {
	c, err := Compile(initial, opt)
	if err != nil {
		return nil, err
	}
	e := &Engine{opt: opt}
	e.cur.Store(c)
	return e, nil
}

// AddApplier 注册一个 Applier，并立刻用当前策略调用它一次（old 为 nil）。
// 注册失败（Applier 报错）时不会留下这个 Applier。
func (e *Engine) AddApplier(a Applier) error {
	e.mu.Lock()
	defer e.mu.Unlock()
	if err := a(nil, e.cur.Load()); err != nil {
		return err
	}
	e.apps = append(e.apps, a)
	return nil
}

// Set 事务性地替换策略：全部 Applier 成功才生效，否则保持旧策略并回滚已成功的 Applier。
func (e *Engine) Set(p Policy) error {
	next, err := Compile(p, e.opt)
	if err != nil {
		return err
	}
	e.mu.Lock()
	defer e.mu.Unlock()
	old := e.cur.Load()
	for i, a := range e.apps {
		if err := a(old, next); err != nil {
			for _, done := range e.apps[:i] {
				_ = done(next, old) // 尽力回滚；回滚失败也无能为力，但不影响返回原始错误
			}
			return fmt.Errorf("applying policy: %w", err)
		}
	}
	e.cur.Store(next)
	return nil
}

// Current 返回当前生效的已编译策略（可被并发读取）。
func (e *Engine) Current() *Compiled { return e.cur.Load() }

// Domain / IP 是 Current() 上判定的快捷方式。
func (e *Engine) Domain(name string) Decision { return e.Current().Domain(name) }
func (e *Engine) IP(a netip.Addr) Decision    { return e.Current().IP(a) }
```

**第 4 步：测试。** 这一层最值得测的是**边界和绕过**：大小写与尾点、通配符不含裸域名、IPv4-mapped IPv6、CIDR 的非规范写法、优先级顺序、以及 `Set` 的事务性（Applier 失败时旧策略必须保持，且先成功的 Applier 要被回滚）。

另外还有一个**并发测试**：一个 goroutine 疯狂 `Set`，几个 goroutine 疯狂判定，在 `-race` 下不应该报任何问题——这验证了"不可变 + 原子指针"的设计。

**新建 `egress/policy_test.go`**

```go
package egress

import (
	"errors"
	"net/netip"
	"strings"
	"sync"
	"testing"
)

func mustCompile(t *testing.T, p Policy, o Options) *Compiled {
	t.Helper()
	c, err := Compile(p, o)
	if err != nil {
		t.Fatal(err)
	}
	return c
}

func TestDomainMatching(t *testing.T) {
	c := mustCompile(t, Policy{DefaultAction: Deny, Egress: []Rule{
		{Allow, "pypi.org"},
		{Allow, "*.github.com"},
		{Deny, "evil.github.com"}, // 排在通配符后面，所以不会生效（第一条匹配的赢）
		{Allow, "Files.PythonHosted.org."},
	}}, Options{})
	cases := []struct {
		name string
		want bool
		why  string
	}{
		{"pypi.org", true, "rule #1"},
		{"PyPI.ORG.", true, "rule #1"}, // 大小写与尾点
		{"api.github.com", true, "rule #2"},
		{"a.b.github.com", true, "rule #2"},
		{"github.com", false, "default"}, // 通配符不含裸域名
		{"notgithub.com", false, "default"},
		{"evilgithub.com", false, "default"},
		{"evil.github.com", true, "rule #2"},
		{"files.pythonhosted.org", true, "rule #4"},
		{"pypi.org.evil.com", false, "default"},
		{"example.com", false, "default"},
	}
	for _, tc := range cases {
		d := c.Domain(tc.name)
		if d.Allow != tc.want || d.Reason != tc.why {
			t.Errorf("Domain(%q) = %+v，期望 allow=%v reason=%q", tc.name, d, tc.want, tc.why)
		}
	}
}

func TestIPMatching(t *testing.T) {
	c := mustCompile(t, Policy{DefaultAction: Allow, Egress: []Rule{
		{Deny, "10.0.0.0/8"},
		{Allow, "10.1.2.3"},       // 在 deny 之后，不会生效
		{Deny, "192.168.1.77/24"}, // 非规范写法，应被规范化为 192.168.1.0/24
		{Deny, "fd00::/8"},
	}}, Options{})
	cases := []struct {
		ip   string
		want bool
	}{
		{"10.1.2.3", false},
		{"11.0.0.1", true},
		{"192.168.1.200", false},
		{"192.168.2.1", true},
		{"::ffff:10.1.2.3", false}, // IPv4-mapped：必须当作 IPv4 匹配
		{"fd12::1", false},
		{"2001:db8::1", true},
	}
	for _, tc := range cases {
		if d := c.IP(netip.MustParseAddr(tc.ip)); d.Allow != tc.want {
			t.Errorf("IP(%s) = %+v，期望 allow=%v", tc.ip, d, tc.want)
		}
	}
	// 域名规则和 IP 规则互不干扰：IP 规则不影响域名查询。
	if d := c.Domain("internal.example.com"); !d.Allow || d.Reason != "default" {
		t.Errorf("域名查询不应受 IP 规则影响: %+v", d)
	}
}

func TestPrecedenceAlwaysRules(t *testing.T) {
	opt := Options{AlwaysDeny: []string{"169.254.169.254"}, AlwaysAllow: []string{"10.96.0.10", "kube-dns.local"}}
	c := mustCompile(t, Policy{DefaultAction: Allow, Egress: []Rule{
		{Allow, "169.254.169.254"}, // 用户试图放行元数据地址：无效
		{Deny, "10.96.0.10"},       // 用户试图拒绝集群 DNS：无效
		{Deny, "kube-dns.local"},
	}}, opt)
	if d := c.IP(netip.MustParseAddr("169.254.169.254")); d.Allow || d.Reason != "always-deny" {
		t.Errorf("元数据地址必须被 always-deny: %+v", d)
	}
	if d := c.IP(netip.MustParseAddr("10.96.0.10")); !d.Allow || d.Reason != "always-allow" {
		t.Errorf("集群 DNS 必须被 always-allow: %+v", d)
	}
	if d := c.Domain("kube-dns.local"); !d.Allow || d.Reason != "always-allow" {
		t.Errorf("%+v", d)
	}
}

func TestDefaultsAndValidation(t *testing.T) {
	// 空策略 = 全部拒绝（默认关闭）。
	c := mustCompile(t, Policy{}, Options{})
	if c.Domain("x.com").Allow || c.IP(netip.MustParseAddr("1.1.1.1")).Allow {
		t.Error("空策略应当拒绝一切")
	}
	bad := map[string]Policy{
		"坏的 defaultAction": {DefaultAction: "maybe"},
		"坏的 action":        {Egress: []Rule{{"permit", "a.com"}}},
		"空目标":              {Egress: []Rule{{Allow, ""}}},
		"带下划线开头的连字符":       {Egress: []Rule{{Allow, "-a.com"}}},
		"含非法字符":            {Egress: []Rule{{Allow, "a b.com"}}},
		"URL 不是域名":         {Egress: []Rule{{Allow, "https://a.com"}}},
		"裸通配符":             {Egress: []Rule{{Allow, "*"}}},
		"通配符不在开头":          {Egress: []Rule{{Allow, "a.*.com"}}},
		"坏 CIDR":           {Egress: []Rule{{Allow, "10.0.0.0/33"}}},
		"空标签":              {Egress: []Rule{{Allow, "a..com"}}},
		"标签过长":             {Egress: []Rule{{Allow, strings.Repeat("a", 64) + ".com"}}},
	}
	for name, p := range bad {
		if _, err := Compile(p, Options{}); err == nil {
			t.Errorf("%s: 应当报错", name)
		}
	}
	if _, err := Compile(Policy{}, Options{AlwaysDeny: []string{"not a target!"}}); err == nil {
		t.Error("运维配置里的坏目标也应报错")
	}
	tooMany := Policy{Egress: make([]Rule, maxRules+1)}
	for i := range tooMany.Egress {
		tooMany.Egress[i] = Rule{Allow, "a.com"}
	}
	if _, err := Compile(tooMany, Options{}); err == nil {
		t.Error("规则太多应报错")
	}
}

func TestPolicyRoundTripIsNormalized(t *testing.T) {
	c := mustCompile(t, Policy{Egress: []Rule{{Allow, "  *.GitHub.com "}, {Deny, "10.9.9.9/8"}}}, Options{AlwaysDeny: []string{"1.2.3.4"}})
	got := c.Policy()
	if got.DefaultAction != Deny || len(got.Egress) != 2 {
		t.Fatalf("%+v", got)
	}
	if got.Egress[0].Target != "*.github.com" || got.Egress[1].Target != "10.0.0.0/8" {
		t.Errorf("回显应是规范化后的写法: %+v", got.Egress)
	}
	if len(c.IPRules()) != 2 || c.IPRules()[0].Source != "always-deny" {
		t.Errorf("IPRules = %+v", c.IPRules())
	}
}

func TestEngineSetIsTransactional(t *testing.T) {
	e, err := NewEngine(Policy{Egress: []Rule{{Allow, "old.com"}}}, Options{})
	if err != nil {
		t.Fatal(err)
	}
	var log []string
	ok := func(name string) Applier {
		return func(old, new *Compiled) error {
			tag := "new"
			if new.Domain("old.com").Allow {
				tag = "old"
			}
			log = append(log, name+":"+tag)
			return nil
		}
	}
	boom := func(old, new *Compiled) error { return errors.New("nft exploded") }
	if err := e.AddApplier(ok("A")); err != nil {
		t.Fatal(err)
	}
	if err := e.AddApplier(boom); err == nil {
		t.Fatal("AddApplier 在 Applier 失败时应报错")
	}
	if len(e.apps) != 1 {
		t.Fatalf("失败的 Applier 不应被留下，现有 %d 个", len(e.apps))
	}
	log = nil

	if err := e.Set(Policy{Egress: []Rule{{Allow, "new.com"}}}); err != nil {
		t.Fatal(err)
	}
	if !e.Domain("new.com").Allow || e.Domain("old.com").Allow {
		t.Fatal("成功的 Set 应换成新策略")
	}

	// 现在加一个会失败的 Applier B：Set 应失败，旧策略保持，A 被回滚。
	e.apps = append(e.apps, boom)
	log = nil
	if err := e.Set(Policy{Egress: []Rule{{Allow, "third.com"}}}); err == nil || !strings.Contains(err.Error(), "nft exploded") {
		t.Fatalf("应返回 Applier 的错误，得到 %v", err)
	}
	if !e.Domain("new.com").Allow || e.Domain("third.com").Allow {
		t.Fatal("失败的 Set 必须保持旧策略")
	}
	if len(log) != 2 { // A 先被应用一次（新策略），随后因为 boom 失败被回滚一次（旧策略）
		t.Fatalf("A 应被调用两次（应用 + 回滚），实际 %v", log)
	}
	// 语法错误：根本不会调用 Applier。
	log = nil
	if err := e.Set(Policy{Egress: []Rule{{Allow, "bad target"}}}); err == nil || len(log) != 0 {
		t.Fatalf("语法错误应在调用任何 Applier 之前被拒绝: %v %v", err, log)
	}
}

func TestEngineConcurrentUse(t *testing.T) {
	e, _ := NewEngine(Policy{Egress: []Rule{{Allow, "a.com"}}}, Options{})
	var wg sync.WaitGroup
	stop := make(chan struct{})
	for i := 0; i < 4; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for {
				select {
				case <-stop:
					return
				default:
					e.Domain("a.com")
					e.IP(netip.MustParseAddr("1.2.3.4"))
				}
			}
		}()
	}
	for i := 0; i < 300; i++ {
		target := "a.com"
		if i%2 == 1 {
			target = "b.com"
		}
		if err := e.Set(Policy{Egress: []Rule{{Allow, target}}}); err != nil {
			t.Fatal(err)
		}
	}
	close(stop)
	wg.Wait()
}
```

**运行。** 注意这一课我们加 `-race`，因为设计的核心就是并发安全：

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test -race -count=1 ./...
```

你应该看到（节选，时间/数字会略有出入）：

```
?   	example.com/miniosb/cmd/execd	[no test files]
ok  	example.com/miniosb/egress	1.015s
ok  	example.com/miniosb/execd	6.616s
ok  	example.com/miniosb/internal/httpx	1.017s
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 域名匹配不处理大小写和尾点 | `Example.COM.` 绕过白名单；要先规范化再匹配 |
| `*.example.com` 也匹配裸域名 `example.com` | 通配符不含裸域名，是 DNS 的惯例也是常见绕过；两者要分开写 |
| 忽略 IPv4-mapped IPv6 与 CIDR 的非规范写法 | `::ffff:10.0.0.1` 或 `10.0.0.1/8` 会绕过网段规则；解析后统一成规范形式 |
| 策略更新“先改内存，再改内核” | 内核加载失败时内存已是新策略，DNS 层与网络层不一致；必须先应用、失败则回滚 |
| 同一优先级里允许/拒绝没有确定顺序 | 结果取决于规则书写顺序，难以排查；本课规定明确的优先级 |

## 思考题

1. （原理）为什么 `Set` 要求“要么全部生效，要么保持原样”？
2. （变形）默认策略应该是允许还是拒绝？
3. （场景）用户说 `*.github.com` 配了却访问不了 `github.com`，怎么回事？

## 艾宾浩斯复习区

**次日**：不看代码，说出域名匹配的三个规范化步骤，以及通配符与裸域名的关系。
**第 4 天**：手写一个“带回滚的多 Applier 事务”：依次应用，第 k 个失败时按相反顺序撤销前 k-1 个。

- 答案要点（先自己做，再看答案）
    1. DNS 层和网络层各有自己的 Applier，任何一个失败而另一个已生效，就会出现“DNS 放行但防火墙拒绝”或相反的不一致；失败时已成功的 Applier 要被回滚。
    2. 对安全组件应是拒绝（fail-closed）；但“没有配置策略”和“策略为空”的含义要区分清楚，并在 API 上显式。
    3. 通配符不含裸域名，需要同时放行 `github.com`；这是策略模型的设计，不是 bug。

> ⚠️
>
> **需核对**：策略语法按 OpenSandbox egress 的主要语义复刻简化版，以官方文档为准。本课带 `-race`，因为设计的核心是并发安全。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.5 execd 收尾：绑定、指标与优雅关闭](O.5-execd-%E6%94%B6%E5%B0%BE%EF%BC%9A%E7%BB%91%E5%AE%9A%E3%80%81%E6%8C%87%E6%A0%87%E4%B8%8E%E4%BC%98%E9%9B%85%E5%85%B3%E9%97%AD.md)　｜　下一篇：[O.7 DNS 代理：手写 DNS 报文编解码与按策略拦截](O.7-DNS-%E4%BB%A3%E7%90%86%EF%BC%9A%E6%89%8B%E5%86%99-DNS-%E6%8A%A5%E6%96%87%E7%BC%96%E8%A7%A3%E7%A0%81%E4%B8%8E%E6%8C%89%E7%AD%96%E7%95%A5%E6%8B%A6%E6%88%AA.md)
