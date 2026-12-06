# O.9 动态放行：DNS 答案变成带 TTL 的 nftables 租约（失败即关闭）

> 必修 ｜ 建议 90 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 90 分钟｜前置：O.7、O.8｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

把两道防线焊在一起：DNS 放行某个域名时，把它解析出的 IP 按 TTL 做成**租约**动态加进 nftables 放行集合，到期由内核自动删除。重点是几个工程上的坑——**失败即关闭**（IP 没加进集合就不把 DNS 答案交给程序）、**TTL 夹在合理范围**（下限 30 秒、上限 1 小时，可配）、**刷新而不是缩短**、**租约数量上限**（防通配符域名把集合撑爆）。

## 为什么要有这一课（和你的工作的联系）

“动态放行 + 自动过期”是所有零信任出站网关的核心机制。fail-closed 的判断（宁可 SERVFAIL 也不给一个必然被拒的 IP）会让排查简单一个数量级——这是你设计任何安全组件时都该先想的问题。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `09-o9`。
**这一课做什么，把两道防线焊在一起。** 现在的状态是：

- **DNS 层**（O.7）：`pypi.org` 被放行，查询得到 `10.1.1.1`；
- **网络层**（O.8）：默认拒绝一切出站，除非 IP 在静态规则里。

于是矛盾出现了——程序拿到了 `10.1.1.1`，但去连的时候被防火墙拒绝。**缺的就是这一环：DNS 放行某个域名时，把它解析出的 IP 动态加进放行集合。** 这就是 OpenSandbox egress sidecar 里 "dns+nft" 模式的核心。

这个 IP 在集合里要待多久？我们叫它**租约（lease）**：按 DNS 应答的 TTL 给一个有效期，内核在到期时自动删除（O.8 里已经用 `TestLeaseExpiresInKernel` 验证了内核的这个行为）。程序过了 TTL 还想连？它应该重新解析——这和正常的 DNS 缓存语义一致。

这一课要想清楚的几个"工程上的坑"，比代码本身更重要：

1. **失败即关闭（fail-closed）**。如果 IP 没能加进集合，我们**不能**把 DNS 答案交给程序。否则程序拿着一个必然被拒的 IP，表现为"连接被拒绝"，而且排查时 DNS 看起来一切正常。上一课的 `OnAnswer` 返回错误 → `SERVFAIL`，就是为此准备的。
2. **TTL 要夹在一个合理范围里**。有的域名 TTL 只有 5 秒（负载均衡场景），程序建立新连接、连接池重连、HTTP 重定向到同一主机都可能发生在 5 秒后——太短会造成莫名其妙的失败。下限 30 秒（可配）。太长也不好：DNS 记录里写一个 7 天的 TTL，等于永久放行，攻击者可以控制自己域名的记录，所以上限 1 小时（可配）。
3. **刷新而不是缩短**。同一个 IP 被反复解析（几乎所有程序都这样）时，只在新的到期时间**更晚**时才更新内核里的元素，不让一个 TTL 很短的新答案把一个长租约缩短；顺便省掉大量无谓的 `nft` 调用。
4. **容量上限**。恶意程序可以对一个被放行的通配符域名（`*.example.com`）疯狂解析 `a1.example.com`、`a2.example.com`……每个名字指向不同 IP，把集合撑爆。所以有最大租约数，满了就拒绝（同样走 SERVFAIL）。
5. **策略重载与租约的竞态**——这是本课最精妙的 bug，见第 2 步。

**第 1 步：`Leases`——租约表。** 它在内存里记着"每个 IP 的到期时间"，同时负责把变更写进内核。

内存里为什么要再记一份？因为策略重载（O.8 的 `Ruleset`）是**删表重建**，集合里的元素会随表一起消失，需要靠内存里的这份记录重新写回去。内核是真正执行放行的地方，内存里的是重建所需的"账本"。

`Add` 的流程（全程持锁）：

1. 对每个答案：夹 TTL → 算新到期时间；已存在且到期时间不早于新值 → 跳过；
2. 检查容量（先清掉过期的）；
3. 把需要写的元素拼成**一个**脚本，一次 `nft` 调用提交（原子）；
4. 成功后才更新内存账本。**顺序很重要**：先内核后内存，内核失败时账本不会"撒谎"。

`now` 是个可替换的函数字段，测试里换成假时钟，就能不 `sleep` 地测试过期和容量逻辑。

**新建 `egress/nft/leases.go`**

```go
package nft

import (
	"context"
	"fmt"
	"net/netip"
	"sort"
	"strings"
	"sync"
	"time"

	"example.com/miniosb/egress"
	"example.com/miniosb/internal/dnsmsg"
)

// LeaseOptions 是租约的参数。零值使用默认：下限 30 秒、上限 1 小时、最多 4096 条。
type LeaseOptions struct {
	MinTTL     time.Duration
	MaxTTL     time.Duration
	MaxEntries int
}

func (o LeaseOptions) withDefaults() LeaseOptions {
	if o.MinTTL == 0 {
		o.MinTTL = 30 * time.Second
	}
	if o.MaxTTL == 0 {
		o.MaxTTL = time.Hour
	}
	if o.MaxEntries == 0 {
		o.MaxEntries = 4096
	}
	return o
}

// Leases 管理"DNS 放行过的 IP"：内存账本 + 内核里的 allow4/allow6 集合。
type Leases struct {
	r   Runner
	cfg Config
	opt LeaseOptions
	now func() time.Time // 测试里可替换成假时钟

	mu  sync.Mutex
	exp map[netip.Addr]time.Time
}

// NewLeases 创建租约表。cfg 必须与加载规则时用的相同（表名要一致）。
func NewLeases(r Runner, cfg Config, opt LeaseOptions) (*Leases, error) {
	cfg, err := cfg.withDefaults()
	if err != nil {
		return nil, err
	}
	return &Leases{r: r, cfg: cfg, opt: opt.withDefaults(), now: time.Now, exp: map[netip.Addr]time.Time{}}, nil
}

func setName(a netip.Addr) string {
	if a.Is4() {
		return "allow4"
	}
	return "allow6"
}

// pruneLocked 清掉账本里已过期的条目（内核自己会删元素，这里只是让账本与内核一致）。
func (l *Leases) pruneLocked(now time.Time) {
	for a, e := range l.exp {
		if !e.After(now) {
			delete(l.exp, a)
		}
	}
}

// Add 为一批 DNS 答案建立（或刷新）租约。任何一步失败都返回错误，且不改变账本——调用方应当据此让 DNS 查询失败。
func (l *Leases) Add(answers []dnsmsg.Answer) error {
	l.mu.Lock()
	defer l.mu.Unlock()
	now := l.now()
	l.pruneLocked(now)

	type item struct {
		addr netip.Addr
		exp  time.Time
	}
	var todo []item
	seen := map[netip.Addr]int{}
	for _, a := range answers {
		addr := a.Addr.Unmap()
		ttl := time.Duration(a.TTL) * time.Second
		if ttl < l.opt.MinTTL {
			ttl = l.opt.MinTTL
		}
		if ttl > l.opt.MaxTTL {
			ttl = l.opt.MaxTTL
		}
		exp := now.Add(ttl)
		if cur, ok := l.exp[addr]; ok && !cur.Before(exp) {
			continue // 已有的租约不比这个短：不缩短，也省一次内核调用
		}
		if i, dup := seen[addr]; dup { // 同一批答案里同一个 IP 出现多次，取最晚的
			if exp.After(todo[i].exp) {
				todo[i].exp = exp
			}
			continue
		}
		seen[addr] = len(todo)
		todo = append(todo, item{addr, exp})
	}
	if len(todo) == 0 {
		return nil
	}
	fresh := 0
	for _, it := range todo {
		if _, ok := l.exp[it.addr]; !ok {
			fresh++
		}
	}
	if len(l.exp)+fresh > l.opt.MaxEntries {
		return fmt.Errorf("lease table full (%d entries)", l.opt.MaxEntries)
	}

	// 一次 nft 调用提交整批元素（原子）。add element 对已存在的元素会刷新它的超时。
	var sb strings.Builder
	for _, it := range todo {
		remain := int(it.exp.Sub(now).Round(time.Second) / time.Second)
		if remain < 1 {
			remain = 1
		}
		fmt.Fprintf(&sb, "add element inet %s %s { %s timeout %ds }\n", l.cfg.Table, setName(it.addr), it.addr, remain)
	}
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	if err := l.r.Run(ctx, sb.String(), false); err != nil {
		return err // 内核没成功，账本保持原样
	}
	for _, it := range todo {
		l.exp[it.addr] = it.exp
	}
	return nil
}

// OnAnswer 返回可以直接赋给 DNSProxy.OnAnswer 的函数。
func (l *Leases) OnAnswer() func(name string, answers []dnsmsg.Answer) error {
	return func(_ string, answers []dnsmsg.Answer) error { return l.Add(answers) }
}

func (l *Leases) snapshotLocked(now time.Time) []Lease {
	out := make([]Lease, 0, len(l.exp))
	for a, e := range l.exp {
		if e.After(now) {
			out = append(out, Lease{Addr: a, TTL: e.Sub(now)})
		}
	}
	sort.Slice(out, func(i, j int) bool { return out[i].Addr.Less(out[j].Addr) })
	return out
}

// Snapshot 返回当前有效的租约（带剩余寿命）。
func (l *Leases) Snapshot() []Lease {
	l.mu.Lock()
	defer l.mu.Unlock()
	return l.snapshotLocked(l.now())
}

// Len 返回当前有效的租约数。
func (l *Leases) Len() int { return len(l.Snapshot()) }

// RunPruner 周期性清理账本里过期的条目，直到 ctx 结束。
func (l *Leases) RunPruner(ctx context.Context, every time.Duration) {
	t := time.NewTicker(every)
	defer t.Stop()
	for {
		select {
		case <-ctx.Done():
			return
		case <-t.C:
			l.mu.Lock()
			l.pruneLocked(l.now())
			l.mu.Unlock()
		}
	}
}

// Applier 返回一个 egress.Applier：重载规则时把现有租约一并写进新表。
//
// 它在整个"取快照 → 加载"期间持有租约锁。这很关键，见课文：没有这把锁，
// 一个正在返回给程序的 DNS 答案可能在重载中被悄悄丢掉。
func (l *Leases) Applier() egress.Applier {
	return func(_, next *egress.Compiled) error {
		l.mu.Lock()
		defer l.mu.Unlock()
		script, err := Ruleset(next, l.cfg, l.snapshotLocked(l.now()))
		if err != nil {
			return err
		}
		ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
		defer cancel()
		return l.r.Run(ctx, script, false)
	}
}
```

**第 2 步：为什么 `Applier` 必须和 `Add` 用同一把锁？** 设想没有这把锁的时间线：

```
重载线程:  取租约快照 [A, B]  ......................  nft -f（删旧表，建新表，写入 A、B）
DNS 线程:                  Add(C): nft add element → 旧表里 ✓ → 账本记 C → 把答案返回给程序
```

DNS 线程的 `add element` 落在**旧表**里，紧接着旧表被删掉，新表里只有快照时的 A、B。C 丢了，但程序已经拿到了 C 的 IP——它会被防火墙拒绝，而且**只会偶发**，几乎无法复现。这是并发系统里最典型的"检查-使用"竞态。

解决办法就是让"取快照 + 加载新表"和"写内核 + 写账本"互斥。`Leases.mu` 同时保护这两件事。为了确保这把锁不会被谁"优化"掉，测试里用一个钩子 `Runner` 把重载**卡在取完快照之后、加载之前**，再让 `Add` 去撞——时间线是确定的，不靠运气（第 3 步的 `TestAddWaitsForReload`）。另有一个压力测试（`TestAddAndReloadStress`）在 `-race` 下检查数据竞争和死锁。我最初写的是只有压力测试的版本，试着把锁拿掉之后它**仍然通过**——因为后续的重载会把丢失的租约"顺手补回来"，掩盖了问题。这是并发测试里很常见的陷阱：**一个测试能通过，不代表它能发现 bug；写完要故意把被测的保护删掉，确认测试会红。**

**注意 `Applier` 是 `Leases` 的方法，不再需要 O.8 的 `NewApplier(runner, cfg, leasesFunc)` 那种"传一个取租约的函数"的设计**——O.8 的版本保留给没有动态租约的场景（比如纯静态策略）。

**第 3 步：测试。** 分成三组：

- **纯逻辑测试**（假 `Runner` + 假时钟，毫秒级）：TTL 夹取、刷新不缩短、同批去重、容量、失败即关闭时账本不变、过期条目不占容量；
- **真内核测试**：租约让 IP 立刻可连、过期后失效、策略重载后租约保留、**加/重载竞态的确定性复现 + 压力测试**；
- **端到端**：把 `fakedns` → `DNSProxy` → `Leases` → nftables 整条链路接起来，验证四个场景：被允许的域名解析后可连、被拒绝的域名拿不到 IP、硬编码 IP 被拒、**域名被允许但解析到被静态规则拒绝的网段**（网络层的静态 deny 优先于动态放行）。

**新建 `egress/nft/leases_test.go`**

```go
package nft

import (
	"context"
	"errors"
	"fmt"
	"net/netip"
	"os/exec"
	"strings"
	"sync"
	"sync/atomic"
	"testing"
	"time"

	"example.com/miniosb/egress"
	"example.com/miniosb/internal/dnsmsg"
	"example.com/miniosb/internal/fakedns"
	"example.com/miniosb/internal/nstest"
)

// recRunner 记录收到的脚本，可以注入失败。
type recRunner struct {
	mu      sync.Mutex
	scripts []string
	fail    error
}

func (r *recRunner) Run(_ context.Context, script string, _ bool) error {
	r.mu.Lock()
	defer r.mu.Unlock()
	if r.fail != nil {
		return r.fail
	}
	r.scripts = append(r.scripts, script)
	return nil
}

func (r *recRunner) count() int { r.mu.Lock(); defer r.mu.Unlock(); return len(r.scripts) }
func (r *recRunner) last() string {
	r.mu.Lock()
	defer r.mu.Unlock()
	if len(r.scripts) == 0 {
		return ""
	}
	return r.scripts[len(r.scripts)-1]
}

type clock struct{ t time.Time }

func (c *clock) now() time.Time { return c.t }

func ans(ip string, ttl uint32) dnsmsg.Answer {
	return dnsmsg.Answer{Addr: netip.MustParseAddr(ip), TTL: ttl}
}

func newFake(t *testing.T, opt LeaseOptions) (*Leases, *recRunner, *clock) {
	t.Helper()
	rr := &recRunner{}
	l, err := NewLeases(rr, Config{BypassUID: -1}, opt)
	if err != nil {
		t.Fatal(err)
	}
	clk := &clock{t: time.Unix(1_000_000, 0)}
	l.now = clk.now
	return l, rr, clk
}

func TestTTLIsClamped(t *testing.T) {
	l, rr, _ := newFake(t, LeaseOptions{MinTTL: 30 * time.Second, MaxTTL: time.Hour})
	if err := l.Add([]dnsmsg.Answer{ans("1.1.1.1", 5), ans("2.2.2.2", 999999), ans("2001:db8::1", 120)}); err != nil {
		t.Fatal(err)
	}
	s := rr.last()
	for _, want := range []string{
		"add element inet miniosb_egress allow4 { 1.1.1.1 timeout 30s }",
		"add element inet miniosb_egress allow4 { 2.2.2.2 timeout 3600s }",
		"add element inet miniosb_egress allow6 { 2001:db8::1 timeout 120s }",
	} {
		if !strings.Contains(s, want) {
			t.Errorf("缺少 %q:\n%s", want, s)
		}
	}
	if rr.count() != 1 {
		t.Errorf("一批答案应只调用一次 nft，实际 %d 次", rr.count())
	}
}

func TestRefreshNeverShortens(t *testing.T) {
	l, rr, clk := newFake(t, LeaseOptions{})
	l.Add([]dnsmsg.Answer{ans("1.1.1.1", 600)})
	if rr.count() != 1 {
		t.Fatal()
	}
	clk.t = clk.t.Add(10 * time.Second)
	l.Add([]dnsmsg.Answer{ans("1.1.1.1", 5)}) // 夹到 30 秒，到期时间比现有的早
	if rr.count() != 1 {
		t.Error("更短的新答案不应触发内核调用，也不应缩短租约")
	}
	l.Add([]dnsmsg.Answer{ans("1.1.1.1", 600)}) // 到期时间更晚：刷新
	if rr.count() != 2 || !strings.Contains(rr.last(), "timeout 600s") {
		t.Errorf("更晚的到期时间应刷新: %d %q", rr.count(), rr.last())
	}
	// 同一批里重复的 IP 只写一次，取最长的。
	l2, rr2, _ := newFake(t, LeaseOptions{})
	l2.Add([]dnsmsg.Answer{ans("3.3.3.3", 60), ans("3.3.3.3", 300)})
	if strings.Count(rr2.last(), "3.3.3.3") != 1 || !strings.Contains(rr2.last(), "timeout 300s") {
		t.Errorf("%q", rr2.last())
	}
}

func TestFailClosedLeavesLedgerUntouched(t *testing.T) {
	l, rr, _ := newFake(t, LeaseOptions{})
	rr.fail = errors.New("netlink: operation not permitted")
	if err := l.Add([]dnsmsg.Answer{ans("1.1.1.1", 60)}); err == nil {
		t.Fatal("内核失败必须向上报告")
	}
	if l.Len() != 0 {
		t.Fatal("内核没成功时，账本里不应有这条租约")
	}
	rr.fail = nil
	if err := l.Add([]dnsmsg.Answer{ans("1.1.1.1", 60)}); err != nil || l.Len() != 1 {
		t.Fatalf("恢复后应能再次添加: %v %d", err, l.Len())
	}
}

func TestCapacityCountsOnlyLiveLeases(t *testing.T) {
	l, _, clk := newFake(t, LeaseOptions{MaxEntries: 3, MinTTL: 10 * time.Second})
	if err := l.Add([]dnsmsg.Answer{ans("10.0.0.1", 10), ans("10.0.0.2", 10), ans("10.0.0.3", 10)}); err != nil {
		t.Fatal(err)
	}
	if err := l.Add([]dnsmsg.Answer{ans("10.0.0.4", 10)}); err == nil {
		t.Fatal("满了应拒绝新的 IP")
	}
	if err := l.Add([]dnsmsg.Answer{ans("10.0.0.1", 60)}); err != nil {
		t.Fatal("刷新已有的 IP 不占新容量")
	}
	clk.t = clk.t.Add(11 * time.Second) // 另外两条过期
	if err := l.Add([]dnsmsg.Answer{ans("10.0.0.4", 10), ans("10.0.0.5", 10)}); err != nil {
		t.Fatalf("过期的租约不应占容量: %v", err)
	}
	if l.Len() != 3 {
		t.Fatalf("Len = %d", l.Len())
	}
}

func TestSnapshotReportsRemainingLifetime(t *testing.T) {
	l, _, clk := newFake(t, LeaseOptions{})
	l.Add([]dnsmsg.Answer{ans("1.1.1.1", 100)})
	clk.t = clk.t.Add(40 * time.Second)
	snap := l.Snapshot()
	if len(snap) != 1 || snap[0].TTL != 60*time.Second {
		t.Fatalf("%+v", snap)
	}
	clk.t = clk.t.Add(100 * time.Second)
	if len(l.Snapshot()) != 0 {
		t.Fatal("过期的不应出现在快照里")
	}
}

func setupKernel(t *testing.T, table string, pol egress.Policy, opt LeaseOptions) (*egress.Engine, *Leases) {
	t.Helper()
	nstest.RequireTool(t, "nft", "bash", "timeout")
	cfg := Config{Table: table, BypassUID: 0}
	l, err := NewLeases(ExecRunner{}, cfg, opt)
	if err != nil {
		t.Fatal(err)
	}
	eng, err := egress.NewEngine(pol, egress.Options{})
	if err != nil {
		t.Fatal(err)
	}
	if err := eng.AddApplier(l.Applier()); err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() { Teardown(context.Background(), ExecRunner{}, cfg) })
	return eng, l
}

func TestLeaseOpensAndExpires(t *testing.T) {
	_, l := setupKernel(t, "t_l1", egress.Policy{}, LeaseOptions{MinTTL: time.Second, MaxTTL: 2 * time.Second})
	a := listen(t, "127.0.0.3:0")
	if can(nstest.NobodyUID, a) {
		t.Fatal("没有租约时应被拒绝")
	}
	if err := l.Add([]dnsmsg.Answer{ans("127.0.0.3", 1000)}); err != nil { // 夹到 2 秒
		t.Fatal(err)
	}
	if !can(nstest.NobodyUID, a) {
		t.Fatal("租约建立后应立刻可连")
	}
	time.Sleep(3 * time.Second)
	if can(nstest.NobodyUID, a) {
		t.Fatal("租约过期后应被拒绝")
	}
}

func TestLeasesSurviveReload(t *testing.T) {
	eng, l := setupKernel(t, "t_l2", egress.Policy{}, LeaseOptions{})
	a3, a2 := listen(t, "127.0.0.3:0"), listen(t, "127.0.0.2:0")
	l.Add([]dnsmsg.Answer{ans("127.0.0.3", 600)})
	if err := eng.Set(egress.Policy{Egress: []egress.Rule{{Action: egress.Allow, Target: "127.0.0.2"}}}); err != nil {
		t.Fatal(err)
	}
	if !can(nstest.NobodyUID, a3) {
		t.Fatal("重载策略后，已有的租约必须保留")
	}
	if !can(nstest.NobodyUID, a2) {
		t.Fatal("新策略的静态规则应已生效")
	}
}

func setContents(t *testing.T, table, set string) string {
	t.Helper()
	out, err := exec.Command("nft", "list", "set", "inet", table, set).CombinedOutput()
	if err != nil {
		t.Fatal(err, string(out))
	}
	return string(out)
}

// hookRunner 把"重载"卡在加载之前，让测试能确定性地构造出竞态时间线。
type hookRunner struct {
	inner   Runner
	armed   atomic.Bool
	started chan struct{}
	release chan struct{}
}

func (h *hookRunner) Run(ctx context.Context, script string, check bool) error {
	if strings.Contains(script, "delete table") && h.armed.CompareAndSwap(true, false) {
		close(h.started) // 告诉测试：重载已经取完快照、准备加载了
		<-h.release      // 等测试放行
	}
	return h.inner.Run(ctx, script, check)
}

// 确定性地重现第 2 步描述的时间线：重载取完快照、尚未加载时，一个 DNS 答案到达。
// 正确的实现里 Add 必须等重载结束；否则它写进旧表，随后被新表覆盖，程序拿到的 IP 就丢了。
func TestAddWaitsForReload(t *testing.T) {
	nstest.RequireTool(t, "nft", "bash", "timeout")
	cfg := Config{Table: "t_wait", BypassUID: 0}
	h := &hookRunner{inner: ExecRunner{}, started: make(chan struct{}), release: make(chan struct{})}
	l, err := NewLeases(h, cfg, LeaseOptions{})
	if err != nil {
		t.Fatal(err)
	}
	eng, _ := egress.NewEngine(egress.Policy{}, egress.Options{})
	if err := eng.AddApplier(l.Applier()); err != nil {
		t.Fatal(err)
	}
	defer Teardown(context.Background(), ExecRunner{}, cfg)
	a := listen(t, "127.0.0.3:0")

	h.armed.Store(true)
	setDone := make(chan error, 1)
	go func() {
		setDone <- eng.Set(egress.Policy{Egress: []egress.Rule{{Action: egress.Allow, Target: "127.0.0.2"}}})
	}()
	<-h.started // 重载进行中：快照已取，新表还没加载

	addDone := make(chan error, 1)
	go func() { addDone <- l.Add([]dnsmsg.Answer{ans("127.0.0.3", 600)}) }()
	select {
	case <-addDone:
		t.Fatal("重载进行中，Add 必须等待（否则它会写进即将被删除的旧表）")
	case <-time.After(300 * time.Millisecond):
	}

	close(h.release)
	if err := <-setDone; err != nil {
		t.Fatal(err)
	}
	if err := <-addDone; err != nil {
		t.Fatal(err)
	}
	if !can(nstest.NobodyUID, a) {
		t.Fatal("Add 返回之后，这个 IP 必须在生效的规则里")
	}
}

// 压力测试：多个 goroutine 不停地 Add，同时另一个 goroutine 不停地重载策略，最后账本与内核必须一致。
// 它不保证每次都能逼出竞态（上面的确定性测试负责这个），但能在 -race 下发现数据竞争和死锁。
func TestAddAndReloadStress(t *testing.T) {
	eng, l := setupKernel(t, "t_stress", egress.Policy{}, LeaseOptions{MinTTL: 600 * time.Second})
	var wg sync.WaitGroup
	for w := 0; w < 4; w++ {
		wg.Add(1)
		go func(w int) {
			defer wg.Done()
			for i := 0; i < 10; i++ {
				ip := fmt.Sprintf("127.0.%d.%d", w+1, i+1)
				if err := l.Add([]dnsmsg.Answer{ans(ip, 600)}); err != nil {
					t.Error(err)
				}
			}
		}(w)
	}
	wg.Add(1)
	go func() {
		defer wg.Done()
		for i := 0; i < 15; i++ {
			rule := egress.Rule{Action: egress.Allow, Target: fmt.Sprintf("192.0.2.%d", i+1)}
			if err := eng.Set(egress.Policy{Egress: []egress.Rule{rule}}); err != nil {
				t.Error(err)
			}
		}
	}()
	wg.Wait()
	// 最后再重载一次：账本里的每一条都必须被写回内核。
	if err := eng.Set(egress.Policy{}); err != nil {
		t.Fatal(err)
	}
	got := setContents(t, "t_stress", "allow4")
	for _, it := range l.Snapshot() {
		if !strings.Contains(got, it.Addr.String()) {
			t.Errorf("账本里有 %s，内核集合里没有", it.Addr)
		}
	}
	if l.Len() != 40 {
		t.Fatalf("账本 %d 条，期望 40", l.Len())
	}
}

// 端到端：fakedns → DNSProxy → Leases → nftables。
func TestEndToEndDNSToFirewall(t *testing.T) {
	up := fakedns.New(map[string][]string{
		"ok.test":    {"127.0.0.3"},
		"other.test": {"127.0.0.4"},
		"cdn.test":   {"127.0.0.5"},
	})
	upAddr, stop, err := up.Start("127.0.0.1:0")
	if err != nil {
		t.Fatal(err)
	}
	defer stop()

	pol := egress.Policy{Egress: []egress.Rule{
		{Action: egress.Deny, Target: "127.0.0.5"}, // 网络层的静态 deny
		{Action: egress.Allow, Target: "ok.test"},
		{Action: egress.Allow, Target: "cdn.test"},
	}}
	eng, l := setupKernel(t, "t_e2e", pol, LeaseOptions{})
	proxy := &egress.DNSProxy{Policy: eng, Upstream: upAddr, Timeout: time.Second, OnAnswer: l.OnAnswer()}

	ok, other, cdn := listen(t, "127.0.0.3:0"), listen(t, "127.0.0.4:0"), listen(t, "127.0.0.5:0")
	lookup := func(name string) int {
		resp := proxy.Handle(dnsmsg.BuildQuery(1, name, dnsmsg.TypeA), "udp")
		h, _ := dnsmsg.ParseHeader(resp)
		return h.Rcode()
	}

	if can(nstest.NobodyUID, ok) {
		t.Fatal("解析之前不应能连")
	}
	if lookup("ok.test") != dnsmsg.RcodeOK || !can(nstest.NobodyUID, ok) {
		t.Error("场景 1：被允许的域名，解析后其 IP 应可连")
	}
	if lookup("other.test") != dnsmsg.RcodeNXDomain || can(nstest.NobodyUID, other) {
		t.Error("场景 2：被拒绝的域名拿不到 IP，其 IP 也不可连")
	}
	if can(nstest.NobodyUID, other) {
		t.Error("场景 3：硬编码 IP 同样被拦在网络层")
	}
	if lookup("cdn.test") != dnsmsg.RcodeOK || can(nstest.NobodyUID, cdn) {
		t.Error("场景 4：域名被允许，但解析到的 IP 命中静态 deny，网络层仍应拒绝")
	}
}
```

**运行。** 这一课的测试里有一个压力测试和几个 `sleep`，整包会花十来秒。注意 `-race` 对竞态测试的价值：`Leases` 的 map 被多个 goroutine 访问，如果漏了锁，`-race` 会立刻指出来。

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test -race -count=1 ./egress/...
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/egress	3.612s
ok  	example.com/miniosb/egress/nft	11.289s
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| IP 加集合失败，仍把 DNS 答案交给程序 | 程序拿着必然被拒的 IP，表现为“连接被拒绝”而 DNS 看起来一切正常，排查极难；应当 SERVFAIL |
| 不限制最小 TTL | TTL 5 秒的域名在连接池重连、重定向时被拒；下限 30 秒 |
| 不限制最大 TTL | 攻击者控制自己域名的记录，写 7 天 TTL 等于永久放行；上限 1 小时 |
| 每次解析都覆盖到期时间 | 短 TTL 的新答案会缩短长租约，还造成大量无谓的 `nft` 调用；只有新到期时间更晚才更新 |
| 租约数量无上限 | 对被放行的通配符域名疯狂解析不同子名，把集合撑爆；满了就拒绝（同样走 SERVFAIL） |

## 思考题

1. （原理）为什么租约到期要靠内核而不是用户态定时器删除？
2. （变形）程序过了 TTL 还要连同一个 IP 会怎样？
3. （场景）用户抱怨“偶尔连不上”，DNS 查询却正常，你查什么？

## 艾宾浩斯复习区

**次日**：不看代码，说出四个工程决定：fail-closed、TTL 夹取、刷新不缩短、容量上限，各解决什么问题。
**第 4 天**：手写 `clampTTL(ttl, min, max)` 与“只在更晚时才刷新”的租约更新函数，并给出表格测试。

- 答案要点（先自己做，再看答案）
    1. 用户态进程崩溃或卡住时，定时器不会触发，放行就永远不过期；内核集合元素的 timeout 与 sidecar 进程无关，到期一定删除。
    2. 被拒绝。这与 DNS 缓存语义一致：程序应当重新解析；长连接已建立的流量由 conntrack 的 established 规则放行，不受影响。
    3. 看那个 IP 是否在放行集合里、剩余多少秒；看是否因为租约数量上限或 TTL 下限被拒；看有没有 SERVFAIL 的日志。

> ⚠️
>
> **需核对**：TTL 上下限的默认值是本课的取舍，OpenSandbox 的实际取值请以官方实现为准。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.8 网络层强制：生成并原子加载 nftables 规则（在独立网络命名空间里真刀真枪地测）](O.8-%E7%BD%91%E7%BB%9C%E5%B1%82%E5%BC%BA%E5%88%B6%EF%BC%9A%E7%94%9F%E6%88%90%E5%B9%B6%E5%8E%9F%E5%AD%90%E5%8A%A0%E8%BD%BD-nftables-%E8%A7%84%E5%88%99%EF%BC%88%E5%9C%A8%E7%8B%AC%E7%AB%8B%E7%BD%91%E7%BB%9C%E5%91%BD%E5%90%8D%E7%A9%BA%E9%97%B4%E9%87%8C%E7%9C%9F%E5%88%80%E7%9C%9F%E6%9E%AA%E5%9C%B0%E6%B5%8B%EF%BC%89.md)　｜　下一篇：[O.10 组装 egress sidecar：策略 API、启动顺序与"撤销要真的撤销"](O.10-%E7%BB%84%E8%A3%85-egress-sidecar%EF%BC%9A%E7%AD%96%E7%95%A5-API%E3%80%81%E5%90%AF%E5%8A%A8%E9%A1%BA%E5%BA%8F%E4%B8%8E%E6%92%A4%E9%94%80%E8%A6%81%E7%9C%9F%E7%9A%84%E6%92%A4%E9%94%80.md)
