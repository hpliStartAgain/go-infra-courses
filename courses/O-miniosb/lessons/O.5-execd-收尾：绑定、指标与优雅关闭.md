# O.5 execd 收尾：绑定、指标与优雅关闭

> 必修 ｜ 建议 60 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 60 分钟｜前置：O.1、O.3｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

execd 收尾，补上能在真实集群里被调度的三件事：**绑定（bind）**——预热的沙箱启动时没有租户令牌，被分配时才 `POST /bind` 把令牌绑进来（只能成功一次，之前只回答探活）；**资源指标**——`/metrics` 与 SSE 的 `/metrics/watch`；**优雅关闭**——拒绝新请求、通知后台命令、等待退出或超时、结束长连接再退出。顺带学一个重构技巧：把“固定令牌”的中间件改成“每次请求动态取令牌”而不破坏已有测试。

## 为什么要有这一课（和你的工作的联系）

“先预热、后分配”是降低冷启动延迟的通用手法，难点在**分配那一刻怎么安全地把身份交给一个已在运行的进程**。优雅关闭则是所有长连接服务在 Kubernetes 里被滚动更新时的必修课。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `05-o5`。
**这一课做什么。** execd 的"功能"已经齐了（命令 + 文件），这一课补上让它能在**真实集群里被调度**的三件事：

1. **分配绑定（bind）**。OpenSandbox 的 Pool 会**预热**一批空闲沙箱，用户来了才分配一个给他。预热时没人知道将来的使用者是谁，所以这些沙箱的 execd 启动时**没有租户令牌**；等被分配出去时才由控制器把令牌"绑"进来。在绑定之前，execd 只回答探活（`/ping`），`/ready` 回 503，其余一律 503。我们复刻成：`POST /bind {"token": "..."}`，只能成功一次。
2. **资源指标**。`GET /metrics` 一次性返回 CPU/内存/运行时长，`GET /metrics/watch` 用 SSE 每秒推一次。控制台和 agent 都靠它判断"沙箱是不是快撑爆了"。
3. **优雅关闭**。Pod 被删除时 kubelet 会发 `SIGTERM`。此时 execd 该做的是：拒绝新请求 → 给所有还在跑的命令发 `SIGTERM`（让它们有机会清理）→ 等它们退出或超时 → 结束 SSE 长连接 → 才退出进程。如果直接退出，用户的后台任务会被 SIGKILL 打断，日志也丢了。

顺带会学到一个 Go 重构技巧：把"固定令牌"的中间件改造成"每次请求动态取令牌"，而不破坏已有的测试。

**第 1 步：让令牌可以动态变化。** 现在的 `httpx.RequireToken(header, token, ...)` 在构造时把令牌固定下来了。绑定之后令牌会变，所以抽出一个 `RequireTokenFunc`，每次请求现取令牌；原来的 `RequireToken` 变成一行包装，**所有旧测试一个字都不用改**——这就是为什么先写测试再重构是安全的。

注意两点：一，"令牌为空 = 不鉴权"的判断从构造时挪到了每次请求里；二，仍然用 `subtle.ConstantTimeCompare`。

**修改 `internal/httpx/httpx.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
// RequireToken 要求请求头 header 里带着 token。open 列出不需要令牌的路径（精确匹配）。
// token 为空表示不开启鉴权。
func RequireToken(header, token string, open ...string) Middleware {
```

新：

```go
// RequireToken 要求请求头 header 里带着固定的 token。open 列出不需要令牌的路径（精确匹配）。
// token 为空表示不开启鉴权。
func RequireToken(header, token string, open ...string) Middleware {
	return RequireTokenFunc(header, func() string { return token }, open...)
}

// RequireTokenFunc 与 RequireToken 相同，但令牌在每次请求时才通过 tokenFor 取得，因此可以在运行中改变。
func RequireTokenFunc(header string, tokenFor func() string, open ...string) Middleware {
```

旧：

```go
		if token == "" {
			return next
		}
		want := []byte(token)
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			if openSet[r.URL.Path] {
				next.ServeHTTP(w, r)
				return
			}
```

新：

```go
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			want := []byte(tokenFor())
			if openSet[r.URL.Path] || len(want) == 0 {
				next.ServeHTTP(w, r)
				return
			}
```

**第 2 步：绑定状态机。** 状态只有两个：`unbound` 和 `bound`。

| 状态 | 令牌来源 | 行为 |
| --- | --- | --- |
| 未启用 `WaitForBind` | `Config.Token`，启动即 bound | 和以前完全一样 |
| `unbound` | `Config.Token` 当作**引导令牌**（控制器知道它） | 只有 `/ping`、`/bind` 可用；`/ready` 和其他都是 503 |
| `bound` | `/bind` 提供的新令牌 | 正常；再 `/bind` 回 409 |

为什么 `/bind` 本身也要引导令牌？否则集群里任何能连到这个 Pod 的人都能抢先绑定、拿到沙箱。引导令牌由控制器在创建 Pod 时通过环境变量注入，只有控制器知道。绑定之后引导令牌作废，换成用户的令牌。

状态放在一个 `sync.RWMutex` 后面：每个请求都会读（取令牌、判断是否 bound），只有 `/bind` 写一次，读写锁最合适。

**新建 `execd/bind.go`**

```go
package execd

import (
	"net/http"
	"sync"

	"example.com/miniosb/internal/httpx"
)

// bindState 保存"是否已绑定"和当前有效的访问令牌。
type bindState struct {
	mu    sync.RWMutex
	bound bool
	token string
}

func (b *bindState) current() (token string, bound bool) {
	b.mu.RLock()
	defer b.mu.RUnlock()
	return b.token, b.bound
}

// bind 只能成功一次。
func (b *bindState) bind(token string) bool {
	b.mu.Lock()
	defer b.mu.Unlock()
	if b.bound {
		return false
	}
	b.bound, b.token = true, token
	return true
}

type bindRequest struct {
	Token string `json:"token"`
}

func (s *Server) handleBind(w http.ResponseWriter, r *http.Request) {
	var req bindRequest
	if err := decodeBody(r, &req); err != nil {
		writeErr(w, err)
		return
	}
	if req.Token == "" {
		writeErr(w, badRequest("INVALID_REQUEST_BODY", "token must not be empty"))
		return
	}
	if !s.bind.bind(req.Token) {
		httpx.WriteError(w, http.StatusConflict, "ALREADY_BOUND", "this sandbox is already bound")
		return
	}
	httpx.WriteJSON(w, http.StatusOK, map[string]string{"status": "bound"})
}

// gate 是在鉴权之后的闸门：关闭中一律 503（探活除外）；未绑定时只放行 /ping 和 /bind。
func (s *Server) gate(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		path := r.URL.Path
		if path != "/ping" {
			select {
			case <-s.closing:
				httpx.WriteError(w, http.StatusServiceUnavailable, "SHUTTING_DOWN", "execd is shutting down")
				return
			default:
			}
		}
		if _, bound := s.bind.current(); !bound && path != "/ping" && path != "/bind" && path != "/ready" {
			httpx.WriteError(w, http.StatusServiceUnavailable, "NOT_BOUND", "sandbox has not been allocated yet")
			return
		}
		next.ServeHTTP(w, r)
	})
}
```

**第 3 步：指标。** 从 `/proc` 读，纯函数解析：

- **CPU 使用率**不能从一个快照得出——`/proc/stat` 第一行里是自开机以来累计的 jiffies。要采样**两次**，用差值：`忙碌增量 / 总增量`。
- **内存**用 `MemTotal - MemAvailable`，而不是 `MemFree`。Linux 会把空闲内存拿去做页缓存，`MemFree` 总是很小，真正"还能给程序用的"是 `MemAvailable`。
- 解析函数只吃字符串、不碰文件系统，所以可以用固定样例测试，不依赖运行机器。

一个值得知道的局限：容器里的 `/proc/stat` 和 `/proc/meminfo` 默认显示的是**宿主机**的数据（除非用 lxcfs 之类）。精确的做法是读 cgroup（`cpu.stat`、`memory.current`），后面可以替换采样函数，接口不变。

**新建 `execd/metrics.go`**

```go
package execd

import (
	"bufio"
	"fmt"
	"net/http"
	"os"
	"runtime"
	"strconv"
	"strings"
	"time"

	"example.com/miniosb/internal/httpx"
)

// Metrics 是一次资源快照。
type Metrics struct {
	CPUCount    int     `json:"cpu_count"`
	CPUUsedPct  float64 `json:"cpu_used_pct"`
	MemTotalMiB float64 `json:"mem_total_mib"`
	MemUsedMiB  float64 `json:"mem_used_mib"`
	UptimeSec   int64   `json:"uptime_sec"`
	Timestamp   int64   `json:"timestamp"`
}

type cpuTimes struct{ busy, total uint64 }

// parseCPUTimes 解析 /proc/stat 的第一行："cpu user nice system idle iowait irq softirq steal ..."。
func parseCPUTimes(stat string) (cpuTimes, error) {
	line, _, _ := strings.Cut(stat, "\n")
	f := strings.Fields(line)
	if len(f) < 5 || f[0] != "cpu" {
		return cpuTimes{}, fmt.Errorf("unexpected /proc/stat line %q", line)
	}
	var vals []uint64
	for _, s := range f[1:] {
		n, err := strconv.ParseUint(s, 10, 64)
		if err != nil {
			return cpuTimes{}, err
		}
		vals = append(vals, n)
	}
	if len(vals) > 8 {
		vals = vals[:8] // user..steal；guest 已经算在 user 里了，不能重复加
	}
	var total uint64
	for _, v := range vals {
		total += v
	}
	idle := vals[3]
	if len(vals) > 4 {
		idle += vals[4] // iowait 也算空闲
	}
	return cpuTimes{busy: total - idle, total: total}, nil
}

func cpuPct(a, b cpuTimes) float64 {
	if b.total <= a.total {
		return 0
	}
	return 100 * float64(b.busy-a.busy) / float64(b.total-a.total)
}

// parseMemInfo 返回 MemTotal 和 MemAvailable（单位 KiB）。
func parseMemInfo(s string) (total, avail uint64, err error) {
	sc := bufio.NewScanner(strings.NewReader(s))
	var haveT, haveA bool
	for sc.Scan() {
		f := strings.Fields(sc.Text())
		if len(f) < 2 {
			continue
		}
		switch f[0] {
		case "MemTotal:":
			total, err = strconv.ParseUint(f[1], 10, 64)
			haveT = err == nil
		case "MemAvailable:":
			avail, err = strconv.ParseUint(f[1], 10, 64)
			haveA = err == nil
		}
	}
	if !haveT || !haveA {
		return 0, 0, fmt.Errorf("MemTotal/MemAvailable not found")
	}
	return total, avail, nil
}

func readCPU() (cpuTimes, error) {
	b, err := os.ReadFile("/proc/stat")
	if err != nil {
		return cpuTimes{}, err
	}
	return parseCPUTimes(string(b))
}

// snapshot 用上一次的 CPU 采样 prev 算出这一次的快照，同时返回新的采样点。
func (s *Server) snapshot(prev cpuTimes) (Metrics, cpuTimes) {
	m := Metrics{CPUCount: runtime.NumCPU(), UptimeSec: int64(time.Since(s.started).Seconds()), Timestamp: time.Now().UnixMilli()}
	cur, err := readCPU()
	if err == nil {
		m.CPUUsedPct = cpuPct(prev, cur)
	}
	if b, err := os.ReadFile("/proc/meminfo"); err == nil {
		if total, avail, err := parseMemInfo(string(b)); err == nil {
			m.MemTotalMiB = float64(total) / 1024
			m.MemUsedMiB = float64(total-avail) / 1024
		}
	}
	return m, cur
}

func (s *Server) handleMetrics(w http.ResponseWriter, r *http.Request) {
	first, _ := readCPU()
	select {
	case <-time.After(200 * time.Millisecond): // 采样窗口
	case <-r.Context().Done():
		return
	}
	m, _ := s.snapshot(first)
	httpx.WriteJSON(w, http.StatusOK, m)
}

// handleMetricsWatch 用 SSE 每秒推一次快照，直到客户端断开或 execd 关闭。
func (s *Server) handleMetricsWatch(w http.ResponseWriter, r *http.Request) {
	stream := newSSE(w)
	prev, _ := readCPU()
	t := time.NewTicker(time.Second)
	defer t.Stop()
	for {
		select {
		case <-r.Context().Done():
			return
		case <-s.closing:
			return
		case <-t.C:
			var m Metrics
			m, prev = s.snapshot(prev)
			stream.SendRaw(m)
			if stream.err != nil {
				return
			}
		}
	}
}
```

`handleMetricsWatch` 要发的是 `Metrics`，不是前面的 `Event`，所以给 `sseStream` 加一个通用的 `SendRaw`。先看看现有的 `Send` 是怎么写的，让 `SendRaw` 沿用同一套"加锁 → 写 `data:`  + 单行 JSON → Flush"的逻辑：

运行：

```bash
sed -n '/^func (s \*sseStream) Send/,/^}/p' execd/events.go
```

你应该看到（节选，时间/数字会略有出入）：

```
func (s *sseStream) Send(ev Event) {
	if ev.Timestamp == 0 {
		ev.Timestamp = time.Now().UnixMilli()
	}
	b, _ := json.Marshal(ev)
	s.mu.Lock()
	defer s.mu.Unlock()
	if s.err != nil {
		return
	}
	if _, err := fmt.Fprintf(s.w, "data: %s\n\n", b); err != nil {
		s.err = err
		return
	}
	s.err = s.rc.Flush()
}
```

把 `Send` 里的"序列化 + 写出"抽成 `SendRaw(v any)`，`Send` 补完时间戳后调用它。**这是纯重构**，行为不变，O.2 的测试会证明这点。

**修改 `execd/events.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	if ev.Timestamp == 0 {
		ev.Timestamp = time.Now().UnixMilli()
	}
	b, _ := json.Marshal(ev)
```

新：

```go
	if ev.Timestamp == 0 {
		ev.Timestamp = time.Now().UnixMilli()
	}
	s.SendRaw(ev)
}

// SendRaw 把任意值序列化成单行 JSON，作为一条 SSE data 写出并立刻 Flush。
func (s *sseStream) SendRaw(v any) {
	b, _ := json.Marshal(v)
```

运行：

```bash
sed -n '/^func (s \*sseStream) SendRaw/,/^}/p' execd/events.go
```

你应该看到（节选，时间/数字会略有出入）：

```
func (s *sseStream) SendRaw(v any) {
	b, _ := json.Marshal(v)
	s.mu.Lock()
	defer s.mu.Unlock()
	if s.err != nil {
		return
	}
	if _, err := fmt.Fprintf(s.w, "data: %s\n\n", b); err != nil {
		s.err = err
		return
	}
	s.err = s.rc.Flush()
}
```

**第 4 步：优雅关闭。** `Shutdown(ctx)` 的步骤：

1. 关闭 `closing` 通道（`sync.Once` 保证只关一次——对已关闭的通道再 `close` 会 panic）。此后闸门对所有请求回 503，`/metrics/watch` 之类的长连接收到信号退出；
2. 对所有还在运行的命令 `terminate`（SIGTERM → 宽限期 → SIGKILL）；
3. 轮询等待"运行中的命令数"降到 0，或 `ctx` 超时。

**为什么在循环里反复 terminate？** 有个窗口期：一个请求在 `closing` 关闭**之前**通过了闸门，但命令还没登记进命令表。第一轮扫描看不到它，下一轮（20ms 后）就看到了。所以要让 `terminate` 对同一条命令只生效一次（用 `termed` 标记），不然会重复发信号、重复排定时器。

**新建 `execd/shutdown.go`**

```go
package execd

import (
	"context"
	"time"
)

// runningCommands 返回当前仍在运行的命令。
func (r *registry) runningCommands() []*command {
	r.mu.Lock()
	defer r.mu.Unlock()
	var out []*command
	for _, c := range r.cmds {
		c.mu.Lock()
		if c.running {
			out = append(out, c)
		}
		c.mu.Unlock()
	}
	return out
}

// Shutdown 优雅地关闭 execd：拒绝新请求，终止所有命令，等它们退出（或 ctx 超时）。
// 调用之后再关闭底层的 http.Server，那时已经没有长连接会卡住它了。
func (s *Server) Shutdown(ctx context.Context) error {
	s.closeOnce.Do(func() { close(s.closing) })
	for {
		left := s.reg.runningCommands()
		if len(left) == 0 {
			return nil
		}
		for _, c := range left {
			c.terminate(s.cfg.KillGrace) // 每条命令只会真正发一次信号
		}
		select {
		case <-ctx.Done():
			return ctx.Err()
		case <-time.After(20 * time.Millisecond):
		}
	}
}
```

**修改 `execd/registry.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	pid        int
	running    bool
```

新：

```go
	pid        int
	termed     bool // 已经发过 SIGTERM
	running    bool
```

旧：

```go
	c.mu.Lock()
	pid, running := c.pid, c.running
	c.mu.Unlock()
	if !running || pid == 0 {
		return false
	}
```

新：

```go
	c.mu.Lock()
	pid, running := c.pid, c.running
	if !running || pid == 0 || c.termed {
		c.mu.Unlock()
		return false
	}
	c.termed = true
	c.mu.Unlock()
```

**第 5 步：把它们接进 `Server`。** 改动点：

- `Config.WaitForBind`；`Server` 多了 `bind`、`started`、`closing`、`closeOnce`；
- `New` 里：不等待绑定就直接 `bound=true, token=cfg.Token`；等待绑定则 `bound=false`，`token` 用引导令牌；
- `Handler()` 的中间件链变成 **鉴权 → 闸门 → 路由**：先确认你是谁，再决定"现在能不能干活"；
- `/ready` 在未绑定时回 503。

**修改 `execd/server.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	LogLimit int
}
```

新：

```go
	LogLimit int
	// WaitForBind 为 true 时，execd 启动后处于"未绑定"状态：Token 只是引导令牌，只能用来 POST /bind，
	// 其余接口回 503，直到被分配（绑定）为止。
	WaitForBind bool
}
```

旧：

```go
	mux *http.ServeMux
	reg *registry
}
```

新：

```go
	mux *http.ServeMux
	reg *registry

	bind      bindState
	started   time.Time
	closing   chan struct{} // 关闭后表示 execd 正在退出
	closeOnce sync.Once
}
```

旧：

```go
	s := &Server{cfg: cfg, mux: http.NewServeMux(), reg: newRegistry()}
```

新：

```go
	s := &Server{cfg: cfg, mux: http.NewServeMux(), reg: newRegistry(), started: time.Now(), closing: make(chan struct{})}
	s.bind.token = cfg.Token
	s.bind.bound = !cfg.WaitForBind
```

旧：

```go
	s.mux.HandleFunc("GET /command/{a}/{b}", s.routeCommandGet)
```

新：

```go
	s.mux.HandleFunc("GET /command/{a}/{b}", s.routeCommandGet)
	s.mux.HandleFunc("POST /bind", s.handleBind)
	s.mux.HandleFunc("GET /metrics", s.handleMetrics)
	s.mux.HandleFunc("GET /metrics/watch", s.handleMetricsWatch)
```

旧：

```go
	return httpx.Chain(s.mux, httpx.RequireToken(TokenHeader, s.cfg.Token, "/ping", "/ready"))
}
```

新：

```go
	tokenFor := func() string { t, _ := s.bind.current(); return t }
	return httpx.Chain(s.mux,
		httpx.RequireTokenFunc(TokenHeader, tokenFor, "/ping", "/ready"), // 先鉴权
		s.gate, // 再看现在能不能干活
	)
}
```

旧：

```go
// 就绪探针：目前启动即就绪；O.5 会加上"等待分配绑定"的状态。
func (s *Server) ready(w http.ResponseWriter, r *http.Request) {
	httpx.WriteJSON(w, http.StatusOK, map[string]string{"status": "ready"})
}
```

新：

```go
// 就绪探针：已绑定（被分配）才算就绪。Kubernetes 的 readinessProbe 会据此决定要不要把流量导过来。
func (s *Server) ready(w http.ResponseWriter, r *http.Request) {
	if _, bound := s.bind.current(); !bound {
		httpx.WriteJSON(w, http.StatusServiceUnavailable, map[string]string{"status": "waiting_for_bind"})
		return
	}
	httpx.WriteJSON(w, http.StatusOK, map[string]string{"status": "ready"})
}
```

旧：

```go
import (
	"net/http"
	"strings"
	"time"
```

新：

```go
import (
	"net/http"
	"strings"
	"sync"
	"time"
```

**第 6 步：`main` 里的接线。** 加一个 `-wait-bind` 开关；收到信号时**先** `d.Shutdown`（终止命令、结束长连接），**再** `srv.Shutdown`（关监听、等在途请求）。顺序反了，`srv.Shutdown` 会一直等着那些永远不结束的 SSE 连接，直到超时。

**修改 `cmd/execd/main.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	addr := flag.String("addr", ":44772", "监听地址")
	flag.Parse()

	token := os.Getenv("EXECD_ACCESS_TOKEN")
	d := execd.New(execd.Config{Token: token})
```

新：

```go
	addr := flag.String("addr", ":44772", "监听地址")
	waitBind := flag.Bool("wait-bind", false, "启动后等待 POST /bind 才开始提供服务（用于预热池里的沙箱）")
	flag.Parse()

	token := os.Getenv("EXECD_ACCESS_TOKEN")
	d := execd.New(execd.Config{Token: token, WaitForBind: *waitBind})
```

旧：

```go
		<-ctx.Done()
		sctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()
		_ = srv.Shutdown(sctx)
```

新：

```go
		<-ctx.Done()
		sctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
		defer cancel()
		if err := d.Shutdown(sctx); err != nil { // 先：终止命令、结束 SSE 长连接
			log.Printf("命令没能在期限内全部退出: %v", err)
		}
		_ = srv.Shutdown(sctx) // 后：关闭监听、等在途请求结束
```

**第 7 步：测试。** 重点：

- 解析函数用**固定样例**测，包括 `guest` 字段不能被重复计算；
- 绑定状态机的每一条迁移：未绑定时的 503、引导令牌、绑定后旧令牌作废、重复绑定 409；
- 优雅关闭：前台、后台各一个 `sleep 30`，`Shutdown` 要在远小于 30 秒内返回，关闭后新命令得 503，`/ping` 仍然 200；
- `/metrics/watch` 能收到连续事件，也会在 `Shutdown` 时主动结束。

**新建 `execd/ops_test.go`**

```go
package execd

import (
	"bufio"
	"context"
	"encoding/json"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"
	"time"
)

func startBoth(t *testing.T, cfg Config) (*httptest.Server, *Server) {
	t.Helper()
	d := New(cfg)
	ts := httptest.NewServer(d.Handler())
	t.Cleanup(ts.Close)
	return ts, d
}

func status(t *testing.T, ts *httptest.Server, method, path, token, body string) int {
	t.Helper()
	req, _ := http.NewRequest(method, ts.URL+path, strings.NewReader(body))
	if token != "" {
		req.Header.Set(TokenHeader, token)
	}
	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		t.Fatal(err)
	}
	resp.Body.Close()
	return resp.StatusCode
}

func TestParseCPUTimes(t *testing.T) {
	a, err := parseCPUTimes("cpu  100 0 50 800 50 0 0 0 999 999\ncpu0 1 2 3 4 5\n")
	if err != nil {
		t.Fatal(err)
	}
	// total = 100+0+50+800+50 = 1000（guest 之类的后两项不能计入）；idle = 800+50
	if a.total != 1000 || a.busy != 150 {
		t.Fatalf("%+v", a)
	}
	b := cpuTimes{busy: 150 + 90, total: 1000 + 100}
	if p := cpuPct(a, b); p != 90 {
		t.Fatalf("cpuPct = %v，期望 90", p)
	}
	if cpuPct(b, a) != 0 || cpuPct(a, a) != 0 {
		t.Fatal("没有增量或时间倒退时应为 0")
	}
	if _, err := parseCPUTimes("garbage"); err == nil {
		t.Fatal("坏输入应报错")
	}
}

func TestParseMemInfo(t *testing.T) {
	total, avail, err := parseMemInfo("MemTotal:       16000000 kB\nMemFree:          100 kB\nMemAvailable:    8000000 kB\n")
	if err != nil || total != 16000000 || avail != 8000000 {
		t.Fatalf("%d %d %v", total, avail, err)
	}
	if _, _, err := parseMemInfo("MemTotal: 1 kB\n"); err == nil {
		t.Fatal("缺 MemAvailable 应报错")
	}
}

func TestMetricsEndpoint(t *testing.T) {
	ts, _ := startBoth(t, Config{})
	resp, err := http.Get(ts.URL + "/metrics")
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	var m Metrics
	json.NewDecoder(resp.Body).Decode(&m)
	if m.CPUCount < 1 || m.MemTotalMiB <= 0 || m.MemUsedMiB <= 0 || m.MemUsedMiB > m.MemTotalMiB || m.CPUUsedPct < 0 || m.CPUUsedPct > 100 {
		t.Fatalf("%+v", m)
	}
}

func TestMetricsWatchStreams(t *testing.T) {
	ts, _ := startBoth(t, Config{})
	resp, err := http.Get(ts.URL + "/metrics/watch")
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	got := make(chan int, 4)
	go func() {
		sc := bufio.NewScanner(resp.Body)
		n := 0
		for sc.Scan() {
			if strings.HasPrefix(sc.Text(), "data: ") {
				n++
				got <- n
			}
		}
		close(got)
	}()
	deadline := time.After(5 * time.Second)
	for want := 1; want <= 2; want++ {
		select {
		case n := <-got:
			if n != want {
				t.Fatalf("第 %d 个事件序号 = %d", want, n)
			}
		case <-deadline:
			t.Fatalf("5 秒内没有收到第 %d 个事件", want)
		}
	}
}

func TestBindLifecycle(t *testing.T) {
	ts, _ := startBoth(t, Config{Token: "boot", WaitForBind: true})
	// 未绑定：探活可用，就绪 503，其余即使带着引导令牌也是 503。
	if c := status(t, ts, "GET", "/ping", "", ""); c != 200 {
		t.Errorf("/ping = %d", c)
	}
	if c := status(t, ts, "GET", "/ready", "", ""); c != 503 {
		t.Errorf("/ready = %d，期望 503", c)
	}
	if c := status(t, ts, "GET", "/files/info?path=/tmp", "boot", ""); c != 503 {
		t.Errorf("未绑定时的业务接口 = %d，期望 503", c)
	}
	if c := status(t, ts, "GET", "/files/info?path=/tmp", "wrong", ""); c != 401 {
		t.Errorf("错误令牌 = %d，期望 401（先鉴权后闸门）", c)
	}
	// 绑定需要引导令牌，且新令牌不能为空。
	if c := status(t, ts, "POST", "/bind", "", `{"token":"user-secret"}`); c != 401 {
		t.Errorf("无令牌绑定 = %d，期望 401", c)
	}
	if c := status(t, ts, "POST", "/bind", "boot", `{"token":""}`); c != 400 {
		t.Errorf("空令牌绑定 = %d，期望 400", c)
	}
	if c := status(t, ts, "POST", "/bind", "boot", `{"token":"user-secret"}`); c != 200 {
		t.Fatalf("绑定 = %d", c)
	}
	// 绑定后：就绪；引导令牌作废；用户令牌可用；不能重复绑定。
	if c := status(t, ts, "GET", "/ready", "", ""); c != 200 {
		t.Errorf("绑定后 /ready = %d", c)
	}
	if c := status(t, ts, "GET", "/files/info?path=/tmp", "boot", ""); c != 401 {
		t.Errorf("引导令牌应已作废，得到 %d", c)
	}
	if c := status(t, ts, "GET", "/files/info?path=/tmp", "user-secret", ""); c != 200 {
		t.Errorf("用户令牌 = %d", c)
	}
	if c := status(t, ts, "POST", "/bind", "user-secret", `{"token":"other"}`); c != 409 {
		t.Errorf("重复绑定 = %d，期望 409", c)
	}
}

func TestNoWaitModeIsAlreadyBound(t *testing.T) {
	ts, _ := startBoth(t, Config{Token: "t"})
	if c := status(t, ts, "GET", "/ready", "", ""); c != 200 {
		t.Errorf("/ready = %d", c)
	}
	if c := status(t, ts, "POST", "/bind", "t", `{"token":"x"}`); c != 409 {
		t.Errorf("= %d，期望 409", c)
	}
	if c := status(t, ts, "GET", "/files/info?path=/tmp", "t", ""); c != 200 {
		t.Errorf("原令牌应仍然有效，得到 %d", c)
	}
}

func TestShutdownTerminatesEverything(t *testing.T) {
	ts, d := startBoth(t, Config{KillGrace: 500 * time.Millisecond})
	bg := startBG(t, ts, `{"command":"sleep 30","background":true}`)

	fgDone := make(chan []Event, 1)
	go func() {
		resp, err := http.Post(ts.URL+"/command", "application/json", strings.NewReader(`{"command":"sleep 30"}`))
		if err != nil {
			fgDone <- nil
			return
		}
		fgDone <- readEvents(t, resp)
	}()
	waitFor(t, 3*time.Second, func() bool { return len(d.reg.runningCommands()) == 2 })

	// 另有一个会关观测流的 watcher，Shutdown 时它也该结束。
	wresp, err := http.Get(ts.URL + "/metrics/watch")
	if err != nil {
		t.Fatal(err)
	}
	watchEnded := make(chan struct{})
	go func() {
		bufio.NewReader(wresp.Body).WriteTo(discard{})
		close(watchEnded)
	}()

	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	start := time.Now()
	if err := d.Shutdown(ctx); err != nil {
		t.Fatalf("Shutdown: %v", err)
	}
	if took := time.Since(start); took > 2*time.Second {
		t.Errorf("Shutdown 用了 %v，不该等到 sleep 30 结束", took)
	}
	// 关闭后 HTTP 已经 503，所以直接查命令表。
	if st := d.reg.get(bg).status(); st.Running {
		t.Errorf("后台命令应已结束: %+v", st)
	}
	select {
	case evs := <-fgDone:
		if len(evs) == 0 || evs[len(evs)-1].Type != EvComplete && evs[len(evs)-1].Type != EvError {
			t.Errorf("前台命令的流应以 complete/error 事件结束: %+v", evs)
		}
	case <-time.After(3 * time.Second):
		t.Error("前台命令的 SSE 流没有结束")
	}
	select {
	case <-watchEnded:
	case <-time.After(3 * time.Second):
		t.Error("/metrics/watch 没有在关闭时结束")
	}
	// 关闭之后：新请求 503，探活仍然 200。
	if c := status(t, ts, "POST", "/command", "", `{"command":"echo hi"}`); c != 503 {
		t.Errorf("关闭后的新命令 = %d，期望 503", c)
	}
	if c := status(t, ts, "GET", "/ping", "", ""); c != 200 {
		t.Errorf("/ping = %d", c)
	}
}

func TestShutdownTimesOutWhenCommandsRefuseToDie(t *testing.T) {
	ts, d := startBoth(t, Config{KillGrace: time.Hour}) // 宽限期很长，SIGKILL 不会及时到来
	startBG(t, ts, `{"command":"trap '' TERM; while true; do sleep 0.1; done","background":true}`)
	time.Sleep(200 * time.Millisecond)
	ctx, cancel := context.WithTimeout(context.Background(), 400*time.Millisecond)
	defer cancel()
	if err := d.Shutdown(ctx); err != context.DeadlineExceeded {
		t.Fatalf("应超时返回 DeadlineExceeded，得到 %v", err)
	}
	for _, c := range d.reg.runningCommands() { // 收拾残局，免得遗留 sleep 进程
		c.cancel()
	}
}

func waitFor(t *testing.T, within time.Duration, cond func() bool) {
	t.Helper()
	deadline := time.Now().Add(within)
	for time.Now().Before(deadline) {
		if cond() {
			return
		}
		time.Sleep(10 * time.Millisecond)
	}
	t.Fatal("等待条件超时")
}

type discard struct{}

func (discard) Write(p []byte) (int, error) { return len(p), nil }
```

**第 8 步：运行。** 最后用真实的 `execd` 二进制演示整条链路：以 `-wait-bind` 启动 → 业务接口 503 → 绑定 → 正常工作 → 后台命令还在跑时发 `SIGTERM`，execd 会先终止命令、再干净退出（日志里能看到）。

运行：

```bash
go vet ./...
```

没有任何输出，就表示通过。

运行：

```bash
go test ./... -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
?   	example.com/miniosb/cmd/execd	[no test files]
ok  	example.com/miniosb/execd	5.398s
ok  	example.com/miniosb/internal/httpx	0.004s
```

运行：

```bash
go build -o /tmp/miniosb-bin/execd ./cmd/execd && (EXECD_ACCESS_TOKEN=boot /tmp/miniosb-bin/execd -addr 127.0.0.1:44772 -wait-bind 2>/tmp/miniosb-execd.log & PID=$!; sleep 0.6; B=http://127.0.0.1:44772; H='X-EXECD-ACCESS-TOKEN'; c() { curl -s -o /dev/null -w "$1 -> %{http_code}\n" "${@:2}"; }; echo "--- 未绑定"; c "/ping" $B/ping; c "/ready" $B/ready; c "/metrics（带引导令牌）" -H "$H: boot" $B/metrics; echo "--- 绑定"; curl -s -X POST -H "$H: boot" $B/bind -d '{"token":"tenant-1"}'; echo; c "/ready" $B/ready; c "/metrics（引导令牌）" -H "$H: boot" $B/metrics; echo "--- 指标"; curl -s -H "$H: tenant-1" $B/metrics | sed 's/"timestamp":[0-9]*/"timestamp":…/'; echo; echo "--- 启动后台任务再发 SIGTERM"; ID=$(curl -s -X POST -H "$H: tenant-1" $B/command -d '{"command":"sleep 61","background":true}' | sed -n 's/.*"text":"\(cmd-[0-9a-f]*\)".*/\1/p' | head -1); kill -TERM $PID; wait $PID 2>/dev/null; echo "execd 退出码: $?"; echo "--- 后台的 sleep 进程还在吗？"; ps -eo args | grep -q '^sleep 61' && echo "还在（泄漏！）" || echo "已被清理"; sed 's/^[0-9\/: ]* //' /tmp/miniosb-execd.log; true)
```

你应该看到（节选，时间/数字会略有出入）：

```
--- 未绑定
/ping -> 200
/ready -> 503
/metrics（带引导令牌） -> 503
--- 绑定
{"status":"bound"}

/ready -> 200
/metrics（引导令牌） -> 401
--- 指标
{"cpu_count":2,"cpu_used_pct":0,"mem_total_mib":8027.58203125,"mem_used_mib":568.60546875,"uptime_sec":0,"timestamp":…}

--- 启动后台任务再发 SIGTERM
execd 退出码: 0
--- 后台的 sleep 进程还在吗？
已被清理
execd 监听 127.0.0.1:44772（令牌鉴权：true）
execd 已退出
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| `/bind` 可以重复调用 | 第二个调用者能覆盖令牌，等于劫持沙箱；绑定只能成功一次 |
| 绑定之前 `/ready` 返回 200 | 调度方会把请求发给还没有主人的沙箱；未绑定时 `/ready` 必须 503 |
| 收到 SIGTERM 直接退出 | 用户的后台任务被 SIGKILL 打断、日志丢失；要先拒绝新请求、转发 SIGTERM、等待收尾 |
| 关闭时不结束 SSE 长连接 | `http.Server.Shutdown` 会一直等它们；要主动结束 `/metrics/watch` 这类流 |
| 中间件构造时就捕获令牌 | 令牌在运行中才绑定就无法生效；改成每次请求读取当前令牌 |

## 思考题

1. （原理）为什么预热沙箱不在启动时就带令牌？
2. （变形）绑定接口自己要不要鉴权？
3. （场景）滚动更新时用户抱怨命令被中断，你检查什么？

## 艾宾浩斯复习区

**次日**：不看代码，说出优雅关闭的五个步骤（顺序不能错）。
**第 4 天**：手写“绑定一次”的并发安全实现（`sync.Once` 或 CAS），并写出并发 100 次调用只有一次成功的测试。

- 答案要点（先自己做，再看答案）
    1. 预热时不知道将来的使用者是谁；把令牌写进启动参数既泄露给所有人，也无法按用户区分。分配时再绑定，令牌的生命周期才和用户一致。
    2. 绑定之前没有令牌可校验，所以它的保护来自“只能成功一次”和网络层只让控制器访问；这是个必须在文档里写明的信任假设。
    3. Pod 的 `terminationGracePeriodSeconds` 是否足够、execd 是否在收到 SIGTERM 后真的等待后台命令、探针是否在关闭开始时就变成 NotReady。

> ⚠️
>
> **需核对**：`/bind` 是本课为复刻“预热后分配”语义而设计的接口形状，OpenSandbox 的实际机制以官方实现为准。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.4 文件与目录 API：原子写入、Range 下载、权限与搜索](O.4-%E6%96%87%E4%BB%B6%E4%B8%8E%E7%9B%AE%E5%BD%95-API%EF%BC%9A%E5%8E%9F%E5%AD%90%E5%86%99%E5%85%A5%E3%80%81Range-%E4%B8%8B%E8%BD%BD%E3%80%81%E6%9D%83%E9%99%90%E4%B8%8E%E6%90%9C%E7%B4%A2.md)　｜　下一篇：[O.6 出站策略模型：目标语法、匹配规则与可回滚的 Engine](O.6-%E5%87%BA%E7%AB%99%E7%AD%96%E7%95%A5%E6%A8%A1%E5%9E%8B%EF%BC%9A%E7%9B%AE%E6%A0%87%E8%AF%AD%E6%B3%95%E3%80%81%E5%8C%B9%E9%85%8D%E8%A7%84%E5%88%99%E4%B8%8E%E5%8F%AF%E5%9B%9E%E6%BB%9A%E7%9A%84-Engine.md)
