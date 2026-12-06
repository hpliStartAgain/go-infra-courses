# O.27 Server：生命周期 API 骨架

> 必修 ｜ 建议 240 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-24 新写）｜miniosb 阶段 O · P0 必修｜预计 240 分钟｜前置：O.1｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

控制面入口 **Server** 的骨架：生命周期接口（创建 202 / 列表 / 详情 / 删除 204 / 改 metadata / 设绝对过期 / 查端点）。分四层、依赖单向向下：handler（HTTP）→ validate（纯校验）→ service（接口）/ state（状态机）→ memory（内存实现）。先定 `Service` 接口并用内存实现把每个行为测清楚，**下一课再换 Kubernetes，且必须通过同一套契约测试**——API 的行为由契约定义，而不是某个运行时碰巧的行为。要防住：悄悄忽略的拼写错误（`{"timout":3600}` 会变成永不过期的沙箱）→ 解码严格，未知字段/多余内容/`null` 体全是 400。

## 为什么要有这一课（和你的工作的联系）

“先写接口 + 契约测试，再换实现”是你设计任何可替换后端（存储、队列、运行时）的方法。严格解码、统一错误模型、幂等与分页的边界，是 API 质量的基本功。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `27-o27`。
前面五课做的都是**数据面**——请求怎么进沙箱（ingress）、沙箱的网络怎么管（egress）。但沙箱本身是谁创建的？用户怎么说"给我一个 Python 环境，512Mi 内存，一小时后自动销毁"？这是**控制面**的事，它就是 OpenSandbox 的 `server`：一组 HTTP 接口，SDK、命令行、控制台都只和它说话。

上游用 Python（FastAPI + pydantic）写，约 3.7 万行，大头在 Docker 运行时、Kubernetes 运行时、快照、凭据保险库、模板……这一课只取它的**骨架**——生命周期接口：

| 方法与路径 | 作用 | 成功 |
| --- | --- | --- |
| `POST /sandboxes` | 创建 | 202（异步，返回 Pending） |
| `GET /sandboxes` | 列表：按状态/metadata 过滤，分页 | 200 |
| `GET /sandboxes/{id}` | 详情 | 200 |
| `DELETE /sandboxes/{id}` | 删除 | 204（清理在后台继续） |
| `PATCH /sandboxes/{id}/metadata` | 改标签（JSON merge patch） | 200 |
| `POST /sandboxes/{id}/renew-expiration` | 设置绝对过期时间 | 200 |
| `GET /sandboxes/{id}/endpoints/{port}` | 怎么访问沙箱里的某个端口 | 200 |

暂停/恢复、快照、网络策略、凭据保险库不在 miniosb 的范围内。

## 设计：分四层，依赖单向向下

```
handler.go    HTTP：路由、解码、错误翻译、请求 ID、panic 恢复
validate.go   请求校验——纯函数，不碰 HTTP，不碰状态
service.go    Service 接口（"控制面能做什么"）   state.go  状态机
memory.go     Service 的内存实现——这一课的"运行时"
```

先定 `Service` 接口，用内存实现把 API 的每一个行为测清楚，**下一课再接 Kubernetes**，并且要求那个实现通过同一套契约测试。这是整个设计最重要的一个决定：API 的行为（状态码、分页、幂等、错误）由契约测试定义，而不是由某个运行时碰巧的行为定义。

## 这一课要防住的几类问题

1. **悄悄忽略的拼写错误。** `{"timout": 3600}` 如果被当成"没有这个字段"，创建出来的是一个**永不过期**的沙箱，而用户以为自己设了一小时。所以解码是严格的：未知字段、多余内容、错误的类型、`null` 请求体全部是 400。（上游的 pydantic 模型也是 `extra="forbid"`，但校验失败返回的是 422，和它自己的规范里写的 400 不一致——我们统一用 400。）
2. **秘密回显。** 镜像仓库的密码、环境变量里的令牌，既不能出现在任何响应里，也不能出现在错误信息和日志里。`encoding/json` 的错误信息里会带字段名甚至值，所以所有解码错误都翻译成固定的措辞。
3. **内部细节泄漏。** 不是我们自己造的错误（数据库连接串、Pod 地址、堆栈）一律只给客户端 `internal error (request id …)`，细节进日志，请求 ID 把两边对上。
4. **整数溢出。** `timeout` 秒数乘成纳秒会回绕成负数——沙箱一创建就过期。这和 O.26 里 `ParseRenewExtend` 的坑是同一类：先在"秒"上比范围，再乘。
5. **两边对"同一个值"的认法不一致。** 服务端写进注解的"访问即续期秒数"，ingress 读出来必须是同一个数；服务端发出去的沙箱 ID，ingress 必须能从主机名里解析回来；服务端写的端口，和 ingress 认的必须是同一种写法。这些不靠文档约定，靠**跨包的测试**把两边钉在一起。
6. **状态机被绕过。** 任何状态变化都经过一张迁移表，对着规范的状态图把全部 8×8 个组合逐一检查。

## 第 1 步：线上格式与错误体

字段名和上游的 OpenAPI 规范一致（驼峰），这样现成的 SDK 能直接用。几个细节：

- `Image.Auth` 是**只进不出**的：Go 里它和别的字段一样会被序列化，所以靠 handler 的 `wire()` 在输出前统一去掉——而不是靠每个处理函数记得去。
- 创建的响应（`CreateResponse`）**没有 `image`**；要完整信息请再 `GET` 一次。这是规范规定的，也让创建响应不会把请求里的东西原样带回。
- `ListResponse.Items` 永远是数组。Go 里 `nil` 切片序列化成 `null`，客户端的 `for item in resp.items` 会崩。
- 状态是 `string` 而不是封闭的枚举：规范明说"以后可能增加新状态，客户端要容忍不认识的值"。服务端自己也一样——不认识的状态不算"活着"。
- `Lifecycle` 只实现了 `renewalPolicy`（O.26 的访问即续期）。上游还有 `preStart`、`periodic`、`idlePolicy`——在这里它们是**未知字段，被拒绝**，而不是悄悄忽略。"我以为设置了的东西没生效"比"明确告诉我不支持"糟糕得多。

错误体只有两个字段：`code`（机器可读，客户端据此处理）和 `message`（给人看）。HTTP 状态码给大类，`code` 给具体原因。注意 `SANDBOX::NOT_FOUND`（没有这个沙箱）和 `SANDBOX::ROUTE_NOT_FOUND`（没有这个接口）是两个 code——客户端分得清是自己拼错了路径还是沙箱真的没了。

**新建 `server/types.go`**

```go
// Package server 是 OpenSandbox 的控制面：生命周期 API。
//
// 客户端（SDK、命令行、控制台）只和它说话：创建沙箱、查状态、续期、删除、问"我怎么访问沙箱里的 8080 端口"。
// 它自己不跑任何东西——真正创建沙箱的是 Service 的实现（这一课是内存实现，下一课接 Kubernetes）。
//
// 这个包分四层，依赖方向单向向下：
//
//	handler.go   HTTP：路由、解码、错误翻译、请求 ID
//	validate.go  请求校验（纯函数）
//	service.go   Service 接口 + state.go 状态机
//	memory.go    Service 的内存实现
package server

import "time"

// ---- 线上格式（JSON 字段名与 OpenSandbox 的 sandbox-lifecycle.yml 一致）----

// ImageSpec 描述沙箱的镜像。Auth 是拉私有镜像用的凭据：只进不出——响应里永远没有它。
type ImageSpec struct {
	URI  string     `json:"uri"`
	Auth *ImageAuth `json:"auth,omitempty"`
}

// ImageAuth 是镜像仓库凭据。
type ImageAuth struct {
	Username string `json:"username,omitempty"`
	Password string `json:"password,omitempty"`
}

// PlatformSpec 是对运行平台的约束。
type PlatformSpec struct {
	OS   string `json:"os"`
	Arch string `json:"arch"`
}

// RenewalPolicy 是沙箱对"访问即续期"（O.26）的声明：每次被访问，过期时间推到 now+ExtendSeconds。
type RenewalPolicy struct {
	ExtendSeconds int `json:"extendSeconds"`
}

// Lifecycle 是生命周期配置。miniosb 只实现 renewalPolicy；
// 上游还有 preStart / periodic / idlePolicy——写了会被当成未知字段拒绝，而不是悄悄忽略。
type Lifecycle struct {
	RenewalPolicy *RenewalPolicy `json:"renewalPolicy,omitempty"`
}

// CreateRequest 是 POST /sandboxes 的请求体。
type CreateRequest struct {
	Image          *ImageSpec        `json:"image,omitempty"`
	Platform       *PlatformSpec     `json:"platform,omitempty"`
	Timeout        *int              `json:"timeout,omitempty"` // 秒；省略或 null = 不自动过期，必须手动删除
	ResourceLimits map[string]string `json:"resourceLimits,omitempty"`
	Env            map[string]string `json:"env,omitempty"`
	Metadata       map[string]string `json:"metadata,omitempty"`
	Entrypoint     []string          `json:"entrypoint,omitempty"`
	Lifecycle      *Lifecycle        `json:"lifecycle,omitempty"`
	Extensions     map[string]string `json:"extensions,omitempty"`
}

// 扩展里 miniosb 认识的键。
const (
	ExtPoolRef     = "poolRef"                     // 从预热池分配，而不是直接按镜像创建
	ExtRenewExtend = "access.renew.extend.seconds" // 旧写法的访问即续期；被 lifecycle.renewalPolicy 取代
)

// Status 是沙箱的状态。
type Status struct {
	State            State      `json:"state"`
	Reason           string     `json:"reason,omitempty"`  // 机器可读：user_delete、ttl_expiry、provision_timeout ……
	Message          string     `json:"message,omitempty"` // 给人看的
	LastTransitionAt *time.Time `json:"lastTransitionAt,omitempty"`
}

// Sandbox 是沙箱的完整表示（GET /sandboxes/{id}）。
type Sandbox struct {
	ID         string            `json:"id"`
	Image      *ImageSpec        `json:"image,omitempty"`
	Platform   *PlatformSpec     `json:"platform,omitempty"`
	Status     Status            `json:"status"`
	Metadata   map[string]string `json:"metadata,omitempty"`
	Extensions map[string]string `json:"extensions,omitempty"`
	Entrypoint []string          `json:"entrypoint"`
	ExpiresAt  *time.Time        `json:"expiresAt,omitempty"` // nil = 不自动过期
	CreatedAt  time.Time         `json:"createdAt"`
}

// CreateResponse 是创建的响应：没有启动源（image）。要完整信息请再 GET 一次。
type CreateResponse struct {
	ID         string            `json:"id"`
	Status     Status            `json:"status"`
	Metadata   map[string]string `json:"metadata,omitempty"`
	Extensions map[string]string `json:"extensions,omitempty"`
	Platform   *PlatformSpec     `json:"platform,omitempty"`
	ExpiresAt  *time.Time        `json:"expiresAt,omitempty"`
	CreatedAt  time.Time         `json:"createdAt"`
	Entrypoint []string          `json:"entrypoint"`
}

// Pagination 是列表响应里的分页信息。
type Pagination struct {
	Page        int  `json:"page"`
	PageSize    int  `json:"pageSize"`
	TotalItems  int  `json:"totalItems"`
	TotalPages  int  `json:"totalPages"`
	HasNextPage bool `json:"hasNextPage"`
}

// ListResponse 是 GET /sandboxes 的响应。Items 永远是数组，没有结果时是 []，不是 null。
type ListResponse struct {
	Items      []Sandbox  `json:"items"`
	Pagination Pagination `json:"pagination"`
}

// RenewRequest / RenewResponse：设置绝对的过期时间。
type RenewRequest struct {
	ExpiresAt *time.Time `json:"expiresAt"`
}
type RenewResponse struct {
	ExpiresAt time.Time `json:"expiresAt"`
}

// Endpoint 告诉客户端怎么访问沙箱里的一个端口。
type Endpoint struct {
	Endpoint string            `json:"endpoint"`
	Headers  map[string]string `json:"headers,omitempty"`
}

// ErrorResponse 是所有非 2xx 响应的统一格式。
type ErrorResponse struct {
	Code    string `json:"code"`
	Message string `json:"message"`
}
```

**新建 `server/errors.go`**

```go
package server

import (
	"errors"
	"fmt"
	"net/http"
	"strconv"
)

// 错误码：机器可读，客户端据此做程序化处理。HTTP 状态码给出大类，code 给出具体原因。
const (
	CodeInvalidRequest   = "SANDBOX::INVALID_REQUEST"   // 请求体不是合法的 JSON / 含未知字段 / 类型不对
	CodeInvalidParameter = "SANDBOX::INVALID_PARAMETER" // 参数的值不合法
	CodeInvalidMetadata  = "SANDBOX::INVALID_METADATA_LABEL"
	CodeInvalidMetaQuery = "SANDBOX::INVALID_METADATA_FORMAT"
	CodeInvalidEntry     = "SANDBOX::INVALID_ENTRYPOINT"
	CodeInvalidPort      = "SANDBOX::INVALID_PORT"
	CodeInvalidExpire    = "SANDBOX::INVALID_EXPIRATION"
	CodeNotFound         = "SANDBOX::NOT_FOUND"
	CodeRouteNotFound    = "SANDBOX::ROUTE_NOT_FOUND"
	CodeMethodNotAllowed = "SANDBOX::METHOD_NOT_ALLOWED"
	CodeInvalidState     = "SANDBOX::INVALID_STATE"
	CodeNotSupported     = "SANDBOX::API_NOT_SUPPORTED"
	CodeTooLarge         = "SANDBOX::REQUEST_TOO_LARGE"
	CodeUnsupportedMedia = "SANDBOX::UNSUPPORTED_MEDIA_TYPE"
	CodeInternal         = "SANDBOX::INTERNAL_ERROR"
)

// Error 是带 HTTP 语义的错误：Service 返回它，handler 原样翻译成响应。
// 不是 *Error 的错误一律当 500 处理，并且不把错误文本发给客户端（见 handler.writeErr）。
type Error struct {
	Status     int
	Code       string
	Message    string
	RetryAfter int // >0 时响应带 Retry-After（秒）
	Allow      string
}

func (e *Error) Error() string { return fmt.Sprintf("%d %s: %s", e.Status, e.Code, e.Message) }

func errf(status int, code, format string, args ...any) *Error {
	return &Error{Status: status, Code: code, Message: fmt.Sprintf(format, args...)}
}

// BadRequest 等是最常用的几种。
func BadRequest(code, format string, args ...any) *Error {
	return errf(http.StatusBadRequest, code, format, args...)
}

// NotFound：沙箱不存在。
func NotFound(id string) *Error {
	return errf(http.StatusNotFound, CodeNotFound, "sandbox %q not found", id)
}

// Conflict：沙箱当前的状态不允许这个操作。
func Conflict(format string, args ...any) *Error {
	return errf(http.StatusConflict, CodeInvalidState, format, args...)
}

// asError 取出链上的 *Error。
func asError(err error) (*Error, bool) {
	var e *Error
	if errors.As(err, &e) {
		return e, true
	}
	return nil, false
}

func retryAfterHeader(e *Error) string {
	if e.RetryAfter <= 0 {
		return ""
	}
	return strconv.Itoa(e.RetryAfter)
}
```

## 第 2 步：状态机

规范里的状态图：

```
Pending → Running            创建完成
Running → Pausing → Paused → Resuming → Running   暂停与恢复
Running / Paused → Stopping  删除请求，或 TTL 到期
Stopping → Terminated        清理完成
Pending / Running / Paused / Resuming → Failed    出错
```

我们和它有三处不同，都写在注释里：

- **`Pending → Stopping`**：创建到一半的沙箱也要能删，否则用户只能干等它创建完或失败。
- **`Failed → Stopping`**：失败的沙箱仍然占着资源，要能清理。
- **`Pausing → Failed`**：规范漏了，暂停过程中也会出错。

`Terminated` 是终点：真正终止之后沙箱从表里消失，`GET` 返回 404——所以客户端**永远看不到 Terminated**，只会看到 `Stopping`，然后是 404。这和规范里"删除是异步的，Stopping 期间可查询，清理完成后 404"一致。

测试 `TestEveryPairOfStatesAgainstTheSpecGraph` 把规范里的每条边抄成一张表，对 64 个 (from, to) 组合逐一检查：**不在表里的一律不合法**。所以以后给状态机加一条边，必须同时改这张表，不可能悄悄多出一条路。另外两个性质测试：没有状态能迁移到自己；每个状态都至少有一条路能走到 `Terminated`（否则会有永远删不掉的沙箱）。

**新建 `server/state.go`**

```go
package server

// State 是沙箱的生命周期状态。
//
// 新状态以后可能增加——客户端要能容忍不认识的值（所以它是 string，不是封闭的枚举）。
type State string

const (
	StatePending    State = "Pending"    // 正在创建
	StateRunning    State = "Running"    // 可用
	StatePausing    State = "Pausing"    // 正在暂停
	StatePaused     State = "Paused"     // 已暂停，状态保留
	StateResuming   State = "Resuming"   // 正在恢复
	StateStopping   State = "Stopping"   // 正在终止（删除请求已接受，清理进行中）
	StateTerminated State = "Terminated" // 已终止
	StateFailed     State = "Failed"     // 出错
)

// AllStates 按生命周期顺序列出全部状态。
var AllStates = []State{StatePending, StateRunning, StatePausing, StatePaused, StateResuming, StateStopping, StateTerminated, StateFailed}

// transitions 是合法的状态迁移。规范里的图：
//
//	Pending → Running            创建完成
//	Running → Pausing → Paused   暂停
//	Paused → Resuming → Running  恢复
//	Running/Paused → Stopping    删除请求或 TTL 到期
//	Stopping → Terminated        清理完成
//	Pending/Running/Paused/Resuming → Failed   出错
//
// 有两处和规范不同，都是为了让"删除"总是可行：
//   - Pending → Stopping：创建到一半的沙箱也要能删（否则用户只能等它创建完或失败）。
//   - Failed → Stopping：失败的沙箱仍然占着资源，要能清理。
//
// Terminated 是终点。
var transitions = map[State][]State{
	StatePending:    {StateRunning, StateStopping, StateFailed},
	StateRunning:    {StatePausing, StateStopping, StateFailed},
	StatePausing:    {StatePaused, StateFailed},
	StatePaused:     {StateResuming, StateStopping, StateFailed},
	StateResuming:   {StateRunning, StateFailed},
	StateStopping:   {StateTerminated},
	StateTerminated: {},
	StateFailed:     {StateStopping},
}

// CanTransition 报告 from → to 是否合法。同一个状态到自己不算迁移。
func CanTransition(from, to State) bool {
	for _, s := range transitions[from] {
		if s == to {
			return true
		}
	}
	return false
}

// Live 报告沙箱是否还"活着"：还没有开始被终止，也没有失败。
// 改 metadata、续期、取访问地址都只对活着的沙箱有意义。
func (s State) Live() bool {
	switch s {
	case StatePending, StateRunning, StatePausing, StatePaused, StateResuming:
		return true
	}
	return false
}
```

**新建 `server/state_test.go`**

```go
package server

import "testing"

// 规范里的状态图，逐条抄下来。测试对着它检查全部 8×8=64 个 (from, to) 组合：
// 不在表里的一律不合法——所以以后给状态机加一条边，必须同时改这里。
var specEdges = map[[2]State]bool{
	{StatePending, StateRunning}:     true, // 创建完成
	{StateRunning, StatePausing}:     true,
	{StatePausing, StatePaused}:      true,
	{StatePaused, StateResuming}:     true,
	{StateResuming, StateRunning}:    true,
	{StateRunning, StateStopping}:    true, // 删除 / TTL 到期
	{StatePaused, StateStopping}:     true,
	{StateStopping, StateTerminated}: true,
	{StatePending, StateFailed}:      true, // 出错
	{StateRunning, StateFailed}:      true,
	{StatePausing, StateFailed}:      true, // 规范写的是 Pending/Running/Paused/Resuming → Failed；Pausing 也会出错
	{StatePaused, StateFailed}:       true,
	{StateResuming, StateFailed}:     true,
	// miniosb 为了让"删除"总是可行加的两条（见 state.go）
	{StatePending, StateStopping}: true,
	{StateFailed, StateStopping}:  true,
}

func TestEveryPairOfStatesAgainstTheSpecGraph(t *testing.T) {
	if len(AllStates) != 8 {
		t.Fatalf("AllStates has %d entries", len(AllStates))
	}
	n := 0
	for _, from := range AllStates {
		for _, to := range AllStates {
			want := specEdges[[2]State{from, to}]
			if got := CanTransition(from, to); got != want {
				t.Errorf("CanTransition(%s, %s) = %v, want %v", from, to, got, want)
			}
			n++
		}
	}
	if n != 64 {
		t.Fatal(n)
	}
}

func TestNoStateCanMoveToItselfAndTerminatedIsTheEnd(t *testing.T) {
	for _, s := range AllStates {
		if CanTransition(s, s) {
			t.Errorf("%s → %s must not be a transition", s, s)
		}
		if CanTransition(StateTerminated, s) {
			t.Errorf("Terminated → %s: Terminated is final", s)
		}
	}
	if CanTransition("Nonsense", StateRunning) || CanTransition(StateRunning, "Nonsense") {
		t.Error("unknown states have no transitions")
	}
}

func TestEveryStateCanReachTerminated(t *testing.T) {
	// 无论沙箱现在处在哪个状态，都应该存在一条路让它最终被清理掉——否则会有永远删不掉的沙箱。
	// （Pausing / Resuming 要先走完当前的操作，所以路径长一点；但必须存在。）
	for _, from := range AllStates {
		seen := map[State]bool{from: true}
		queue := []State{from}
		for len(queue) > 0 {
			s := queue[0]
			queue = queue[1:]
			for _, to := range transitions[s] {
				if !seen[to] {
					seen[to] = true
					queue = append(queue, to)
				}
			}
		}
		if !seen[StateTerminated] {
			t.Errorf("a sandbox in %s can never be terminated", from)
		}
	}
}

func TestLiveStates(t *testing.T) {
	live := map[State]bool{StatePending: true, StateRunning: true, StatePausing: true, StatePaused: true, StateResuming: true}
	for _, s := range AllStates {
		if s.Live() != live[s] {
			t.Errorf("%s.Live() = %v", s, s.Live())
		}
	}
	if State("Hibernating").Live() {
		t.Error("an unknown state is not live: clients and servers must be conservative about states they do not know")
	}
}
```

运行：

```bash
gofmt -l server/; go vet ./server/ && go test -count=1 -run 'Pair|NoState|EveryStateCan|LiveStates' -v ./server/ 2>&1 | grep -E '^(--- |ok|FAIL)'
```

你应该看到（节选，时间/数字会略有出入）：

```
--- PASS: TestEveryPairOfStatesAgainstTheSpecGraph (0.00s)
--- PASS: TestNoStateCanMoveToItselfAndTerminatedIsTheEnd (0.00s)
--- PASS: TestEveryStateCanReachTerminated (0.00s)
--- PASS: TestLiveStates (0.00s)
ok  	example.com/miniosb/server	0.006s
```

## 第 3 步：请求校验

校验全是纯函数：输入请求，输出 `*Error`（都是 400）或 nil。不碰 HTTP，不碰状态——这样一张表就能测遍所有规则。顺序是"先看形状，再看值"：模式（池 / 镜像）→ 镜像 → 入口 → 资源 → 超时 → 环境 → metadata → 平台 → 续期。

挑几条值得说的：

- **池模式和镜像模式互斥。** 池（`extensions.poolRef`）的镜像、资源、平台由池的模板决定；请求里再给就是矛盾，**直接拒绝而不是悄悄忽略其中一个**。
- **`timeout`**：省略 = 不自动过期（要手动删）；给了就 ≥ 60；不超过操作员配置的上限（`-max-timeout`）；并且换成纳秒不能溢出。注意**上限只管创建**——续期不受它限制（规范明确）。
- **资源数量**：`500m`、`2`、`512Mi`、`1Gi` 这种 Kubernetes 写法，并且必须大于零。`0`、`0m`、`0.0Gi` 都是 400——一个申请 0 内存的沙箱不是"不限制"，而是下游会得到一个难以解释的错误。
- **环境变量**：`OPENSANDBOX_` 开头的名字由服务端注入（execd、egress 的配置），用户不能设——否则用户能改写自己沙箱的出口策略。
- **metadata**：规则就是 Kubernetes label 的规则（它最终会变成 label，才能被过滤）；`opensandbox.io/` 前缀保留给系统。**补丁里删除一个保留键也要报错**——否则"删除一个本来就不存在的保留键"会悄悄成功，掩盖客户端的错误。
- **访问即续期的声明**有两种写法：新的 `lifecycle.renewalPolicy.extendSeconds` 和旧的 `extensions["access.renew.extend.seconds"]`。同时给就必须是同一个值。

最后一条还有一个坑，和 O.26 的 `ParseRenewExtend` 是同一类。上游用 Python 的 `int()` 解析旧写法——它认 `" 400 "`、`"+400"`、`"4_00"`，甚至全角数字。而这个值之后会被写进注解、被 ingress 再解析一遍，**两边认的写法必须完全一样**。所以这里一种写法只对应一个值：纯十进制数字，不带符号、空白、下划线、前导零。我们的 `parseExtend` 是手写的逐位累加，所以必须自己防溢出：`18446744073709552016`（2⁶⁴+400）如果不限长度地累加，会回绕成 400——恰好落在合法范围里。测试里有这个具体的数。

**跨包一致性测试**（`validate_test.go` 里的三个）：

- `TestServerAndIngressAgreeOnTheRenewExtend`：把 −5 到 90000 每个整数都过一遍，服务端接受的，ingress 必须也接受并且是同一个数；两边的边界常量必须相等。
- `TestValidID`：服务端认为合法的沙箱 ID，ingress 必须能从 `<id>-8080.sandbox.example.com` 里解析回来；
- `TestValidatePortAgreesWithIngress`：同一个端口语料，两边的结论必须相同。

**新建 `server/validate.go`**

```go
package server

import (
	"math"
	"net/url"
	"regexp"
	"strconv"
	"strings"
	"time"
	"unicode/utf8"
)

// 数值边界。
const (
	MinTimeoutSeconds = 60
	MinRenewExtend    = 300   // 与 ingress.MinRenewExtend 必须一致（测试里对照）
	MaxRenewExtend    = 86400 // 同上
	MaxMetadataKeys   = 64
	MaxEnvVars        = 256
	MaxEnvBytes       = 64 << 10
	MaxResourceKeys   = 16
	MaxEntrypointArgs = 256
	MaxArgBytes       = 4096
	MaxImageURIBytes  = 1024
	DefaultPageSize   = 20
	MaxPageSize       = 200
	maxPage           = 999_999_999 // 9 位十进制数；乘以 MaxPageSize 仍在 int64 内
)

// Limits 是操作员配置的上限。
type Limits struct {
	// MaxTimeoutSeconds > 0 时，创建时的 timeout 不能超过它。注意它只管创建：续期不受它限制。
	MaxTimeoutSeconds int
}

// DefaultEntrypoint 是池模式下省略 entrypoint 时的默认值：让容器活着，什么也不做。
var DefaultEntrypoint = []string{"tail", "-f", "/dev/null"}

var (
	dnsLabelRE   = regexp.MustCompile(`^a-z0-9?$`)
	dnsSubdomain = regexp.MustCompile(`^a-z0-9?(\.a-z0-9?)*$`)
	labelNameRE  = regexp.MustCompile(`^A-Za-z0-9?$`)
	labelValueRE = regexp.MustCompile(`^(A-Za-z0-9?)?$`)
	resourceKey  = regexp.MustCompile(`^a-z0-9?$`)
	quantityRE   = regexp.MustCompile(`^([0-9]+(\.[0-9]+)?|\.[0-9]+)(m|k|M|G|T|P|E|Ki|Mi|Gi|Ti|Pi|Ei)?$`)
	envNameRE    = regexp.MustCompile(`^[A-Za-z_][A-Za-z0-9_.-]*$`)
)

// ReservedPrefix 是系统保留的 metadata 键前缀：这些键由服务端写，用户不能碰。
const ReservedPrefix = "opensandbox.io/"

// ReservedEnvPrefix：OPENSANDBOX_ 开头的环境变量由服务端注入（execd、egress 的配置），用户不能设。
const ReservedEnvPrefix = "OPENSANDBOX_"

// ValidID 判断是不是一个可能存在的沙箱 ID：DNS-1123 label 的子集（小写字母、数字、连字符，首尾是字母数字，≤63）。
// 沙箱 ID 会出现在主机名里（<id>-<port>.域名），所以不能有更宽的字符集。
func ValidID(id string) bool {
	if id == "" || len(id) > 63 {
		return false
	}
	for i, c := range id {
		alnum := (c >= 'a' && c <= 'z') || (c >= '0' && c <= '9')
		if !alnum && (c != '-' || i == 0 || i == len(id)-1) {
			return false
		}
	}
	return true
}

// ValidateCreate 检查创建请求。返回的 *Error 都是 400。
//
// 顺序按"先看形状，再看值"：模式（池 / 镜像）→ 镜像 → 入口 → 资源 → 超时 → 环境 → metadata → 平台 → 续期。
func ValidateCreate(req *CreateRequest, lim Limits) error {
	pool, err := validateExtensions(req)
	if err != nil {
		return err
	}
	if pool != "" {
		// 池模式：镜像、资源、平台都由池的模板决定。给了就是矛盾，直接拒绝，而不是悄悄忽略其中一个。
		switch {
		case req.Image != nil:
			return BadRequest(CodeInvalidParameter, "image must not be set together with extensions.%s: the pool defines it", ExtPoolRef)
		case len(req.ResourceLimits) > 0:
			return BadRequest(CodeInvalidParameter, "resourceLimits must not be set together with extensions.%s: the pool defines them", ExtPoolRef)
		case req.Platform != nil:
			return BadRequest(CodeInvalidParameter, "platform must not be set together with extensions.%s: the pool defines it", ExtPoolRef)
		}
	} else {
		if req.Image == nil {
			return BadRequest(CodeInvalidParameter, "image is required (or set extensions.%s to allocate from a pool)", ExtPoolRef)
		}
		if err := validateImage(req.Image); err != nil {
			return err
		}
		if len(req.Entrypoint) == 0 {
			return BadRequest(CodeInvalidEntry, "entrypoint must contain at least one command when image is set")
		}
		if len(req.ResourceLimits) == 0 {
			return BadRequest(CodeInvalidParameter, "resourceLimits is required (for example cpu=500m, memory=512Mi)")
		}
	}
	if len(req.Entrypoint) > 0 {
		if err := validateEntrypoint(req.Entrypoint); err != nil {
			return err
		}
	}
	if err := validateResources(req.ResourceLimits); err != nil {
		return err
	}
	if err := validateTimeout(req.Timeout, lim); err != nil {
		return err
	}
	if err := validateEnv(req.Env); err != nil {
		return err
	}
	if err := ValidateMetadata(req.Metadata); err != nil {
		return err
	}
	if req.Platform != nil {
		if err := validatePlatform(req.Platform); err != nil {
			return err
		}
	}
	return validateRenewal(req)
}

func validateImage(img *ImageSpec) error {
	u := img.URI
	if strings.TrimSpace(u) == "" {
		return BadRequest(CodeInvalidParameter, "image.uri is required")
	}
	if len(u) > MaxImageURIBytes {
		return BadRequest(CodeInvalidParameter, "image.uri is longer than %d bytes", MaxImageURIBytes)
	}
	for _, r := range u {
		if r <= ' ' || r == 0x7f {
			return BadRequest(CodeInvalidParameter, "image.uri must not contain whitespace or control characters")
		}
	}
	return nil
}

func validateEntrypoint(ep []string) error {
	if len(ep) > MaxEntrypointArgs {
		return BadRequest(CodeInvalidEntry, "entrypoint has more than %d arguments", MaxEntrypointArgs)
	}
	if ep[0] == "" {
		return BadRequest(CodeInvalidEntry, "entrypoint[0] (the command) must not be empty")
	}
	for i, a := range ep {
		if len(a) > MaxArgBytes {
			return BadRequest(CodeInvalidEntry, "entrypoint[%d] is longer than %d bytes", i, MaxArgBytes)
		}
		if strings.ContainsRune(a, 0) {
			return BadRequest(CodeInvalidEntry, "entrypoint[%d] contains a NUL byte", i)
		}
	}
	return nil
}

// validateResources 检查 cpu / memory / gpu 这类资源。键是资源名，值是 Kubernetes 的"数量"写法，且必须大于零。
func validateResources(res map[string]string) error {
	if len(res) > MaxResourceKeys {
		return BadRequest(CodeInvalidParameter, "resourceLimits has more than %d entries", MaxResourceKeys)
	}
	for k, v := range res {
		if len(k) > 63 || !resourceKey.MatchString(k) {
			return BadRequest(CodeInvalidParameter, "resourceLimits key %q is invalid", k)
		}
		if !quantityRE.MatchString(v) {
			return BadRequest(CodeInvalidParameter, "resourceLimits[%q] = %q is not a valid quantity (examples: 500m, 2, 512Mi, 1Gi)", k, v)
		}
		if isZeroQuantity(v) {
			return BadRequest(CodeInvalidParameter, "resourceLimits[%q] must be greater than zero", k)
		}
	}
	return nil
}

// isZeroQuantity：数字部分是不是全零（"0"、"0m"、"0.0Gi"、".0"）。
func isZeroQuantity(q string) bool {
	for _, c := range q {
		if c >= '1' && c <= '9' {
			return false
		}
		if c != '0' && c != '.' {
			return true // 到了单位，前面全是零
		}
	}
	return true
}

func validateTimeout(t *int, lim Limits) error {
	if t == nil {
		return nil // 不自动过期，必须手动删除
	}
	n := *t
	if n < MinTimeoutSeconds {
		return BadRequest(CodeInvalidParameter, "timeout must be at least %d seconds (got %d); omit it for no automatic expiration", MinTimeoutSeconds, n)
	}
	// time.Duration 是纳秒的 int64。超过这个值，后面 now+timeout 会回绕成过去的时间——沙箱一创建就过期。
	if n > math.MaxInt64/int(time.Second) {
		return BadRequest(CodeInvalidParameter, "timeout %d seconds is too large", n)
	}
	if lim.MaxTimeoutSeconds > 0 && n > lim.MaxTimeoutSeconds {
		return BadRequest(CodeInvalidParameter, "timeout %ds exceeds the configured maximum of %ds", n, lim.MaxTimeoutSeconds)
	}
	return nil
}

func validateEnv(env map[string]string) error {
	if len(env) > MaxEnvVars {
		return BadRequest(CodeInvalidParameter, "env has more than %d variables", MaxEnvVars)
	}
	total := 0
	for k, v := range env {
		if !envNameRE.MatchString(k) {
			return BadRequest(CodeInvalidParameter, "env name %q is invalid", k)
		}
		if strings.HasPrefix(k, ReservedEnvPrefix) {
			return BadRequest(CodeInvalidParameter, "env name %q uses the reserved prefix %q (set by the server)", k, ReservedEnvPrefix)
		}
		if strings.ContainsRune(v, 0) {
			return BadRequest(CodeInvalidParameter, "env %q contains a NUL byte", k)
		}
		total += len(k) + len(v)
	}
	if total > MaxEnvBytes {
		return BadRequest(CodeInvalidParameter, "env is larger than %d bytes in total", MaxEnvBytes)
	}
	return nil
}

func validatePlatform(p *PlatformSpec) error {
	if p.OS != "linux" && p.OS != "windows" {
		return BadRequest(CodeInvalidParameter, "platform.os must be linux or windows")
	}
	if p.Arch != "amd64" && p.Arch != "arm64" {
		return BadRequest(CodeInvalidParameter, "platform.arch must be amd64 or arm64")
	}
	return nil
}

// ValidMetadataKey / ValidMetadataValue 是 Kubernetes label 的规则：沙箱的 metadata 最终会变成 label，才能按它过滤。
func ValidMetadataKey(key string) bool {
	name := key
	if i := strings.IndexByte(key, '/'); i >= 0 {
		prefix := key[:i]
		name = key[i+1:]
		if prefix == "" || name == "" || len(prefix) > 253 || !dnsSubdomain.MatchString(prefix) {
			return false
		}
	}
	return len(name) <= 63 && labelNameRE.MatchString(name)
}

func ValidMetadataValue(v string) bool { return len(v) <= 63 && labelValueRE.MatchString(v) }

// ValidateMetadata 检查创建时的 metadata。
func ValidateMetadata(m map[string]string) error {
	if len(m) > MaxMetadataKeys {
		return BadRequest(CodeInvalidMetadata, "metadata has more than %d keys", MaxMetadataKeys)
	}
	for k, v := range m {
		if err := checkMetadataKV(k, &v); err != nil {
			return err
		}
	}
	return nil
}

func checkMetadataKV(k string, v *string) error {
	if strings.HasPrefix(k, ReservedPrefix) {
		return BadRequest(CodeInvalidMetadata, "metadata key %q uses the reserved prefix %q: those keys are managed by the system", k, ReservedPrefix)
	}
	if !ValidMetadataKey(k) {
		return BadRequest(CodeInvalidMetadata, "metadata key %q is invalid: use a name (≤63 chars of [A-Za-z0-9-_.], starting and ending alphanumeric), optionally preceded by a DNS-subdomain prefix and '/'", k)
	}
	if v != nil && !ValidMetadataValue(*v) {
		return BadRequest(CodeInvalidMetadata, "metadata value for %q is invalid: at most 63 chars of [A-Za-z0-9-_.], starting and ending alphanumeric (or empty)", k)
	}
	return nil
}

// ValidateMetadataPatch 检查 merge-patch：值为 nil 的键表示删除，只检查键。
// 键在补丁里出现就要合法——即使是删除。否则 "删除一个保留键" 会因为本来就不存在而悄悄成功，掩盖客户端的错误。
func ValidateMetadataPatch(p map[string]*string) error {
	if len(p) > MaxMetadataKeys {
		return BadRequest(CodeInvalidMetadata, "patch has more than %d keys", MaxMetadataKeys)
	}
	for k, v := range p {
		if err := checkMetadataKV(k, v); err != nil {
			return err
		}
	}
	return nil
}

// validateExtensions 检查 extensions，返回池名（没有则空）。认识的键只有两个；其它的拒绝，而不是悄悄丢掉。
func validateExtensions(req *CreateRequest) (pool string, err error) {
	for k, v := range req.Extensions {
		switch k {
		case ExtPoolRef:
			if !dnsLabelRE.MatchString(v) || len(v) > 63 {
				return "", BadRequest(CodeInvalidParameter, "extensions.%s must be a valid pool name", ExtPoolRef)
			}
			pool = v
		case ExtRenewExtend:
			if _, err := parseExtend(v); err != nil {
				return "", BadRequest(CodeInvalidParameter, "extensions[%q]: %v", k, err)
			}
		default:
			return "", BadRequest(CodeNotSupported, "extensions key %q is not supported", k)
		}
	}
	return pool, nil
}

// parseExtend 解析"每次访问延长多少秒"：只接受十进制数字（不带符号、空白、下划线），并且在 [300, 86400]。
// Python 的 int() 认 " 400 "、"+400"、"4_00" 和全角数字；这里一种写法只对应一个值，
// 因为这个值之后会被写进注解、被 ingress 再解析一遍——两边认的写法必须完全一样。
func parseExtend(s string) (int, error) {
	if s == "" || len(s) > 6 {
		return 0, errExtend
	}
	n := 0
	for i := 0; i < len(s); i++ {
		if s[i] < '0' || s[i] > '9' {
			return 0, errExtend
		}
		n = n*10 + int(s[i]-'0')
	}
	if s[0] == '0' || n < MinRenewExtend || n > MaxRenewExtend {
		return 0, errExtend
	}
	return n, nil
}

type extendError struct{}

func (extendError) Error() string {
	return "must be a base-10 integer between " + strconv.Itoa(MinRenewExtend) + " and " + strconv.Itoa(MaxRenewExtend) + " seconds"
}

var errExtend error = extendError{}

// validateRenewal 检查两种声明"访问即续期"的写法：新的 lifecycle.renewalPolicy 和旧的 extensions 键。
// 同时给就必须是同一个值——否则以哪个为准？
func validateRenewal(req *CreateRequest) error {
	var declared int
	if rp := req.Lifecycle; rp != nil && rp.RenewalPolicy != nil {
		n := rp.RenewalPolicy.ExtendSeconds
		if n < MinRenewExtend || n > MaxRenewExtend {
			return BadRequest(CodeInvalidParameter, "lifecycle.renewalPolicy.extendSeconds must be between %d and %d (5 minutes to 24 hours), got %d", MinRenewExtend, MaxRenewExtend, n)
		}
		declared = n
	}
	if raw, ok := req.Extensions[ExtRenewExtend]; ok && declared != 0 {
		legacy, _ := parseExtend(raw) // 已经在 validateExtensions 里检查过
		if legacy != declared {
			return BadRequest(CodeInvalidParameter, "lifecycle.renewalPolicy.extendSeconds (%d) and extensions[%q] (%d) must match when both are set", declared, ExtRenewExtend, legacy)
		}
	}
	return nil
}

// RenewExtend 返回请求里声明的"访问即续期"秒数；没有声明返回 0。假定请求已经通过 ValidateCreate。
func RenewExtend(req *CreateRequest) int {
	if req.Lifecycle != nil && req.Lifecycle.RenewalPolicy != nil {
		return req.Lifecycle.RenewalPolicy.ExtendSeconds
	}
	n, _ := parseExtend(req.Extensions[ExtRenewExtend])
	return n
}

// PoolRef 返回请求里的池名；没有返回空。
func PoolRef(req *CreateRequest) string { return req.Extensions[ExtPoolRef] }

// ValidateRenew 检查续期的目标时间：必须有，且在未来。可以比当前的早（缩短）、相等或更晚。
func ValidateRenew(r *RenewRequest, now time.Time) (time.Time, error) {
	if r.ExpiresAt == nil {
		return time.Time{}, BadRequest(CodeInvalidExpire, "expiresAt is required")
	}
	t := r.ExpiresAt.UTC()
	if !t.After(now) {
		return time.Time{}, BadRequest(CodeInvalidExpire, "expiresAt must be in the future")
	}
	return t, nil
}

// ValidatePort 解析端口：只接受 1–65535 的十进制数字，一种写法对应一个端口（与 ingress.ParsePort 一致）。
func ValidatePort(s string) (int, error) {
	if s == "" || len(s) > 5 || (len(s) > 1 && s[0] == '0') {
		return 0, BadRequest(CodeInvalidPort, "port must be a number between 1 and 65535")
	}
	n := 0
	for i := 0; i < len(s); i++ {
		if s[i] < '0' || s[i] > '9' {
			return 0, BadRequest(CodeInvalidPort, "port must be a number between 1 and 65535")
		}
		n = n*10 + int(s[i]-'0')
	}
	if n < 1 || n > 65535 {
		return 0, BadRequest(CodeInvalidPort, "port must be a number between 1 and 65535")
	}
	return n, nil
}

// ListQuery 是列表请求的解析结果。
type ListQuery struct {
	States   []string          // 多个值是"或"；比较时不分大小写。空 = 不过滤
	Metadata map[string]string // 全部相等才算匹配（"与"）。空 = 不过滤
	Page     int               // 从 1 开始
	PageSize int
}

// ParseListQuery 解析 GET /sandboxes 的查询参数。
//
// metadata 参数的值本身是一个 URL 编码的查询串：?metadata=project%3DApollo%26team%3Dml
// 解码一次得到 "project=Apollo&team=ml"，再按查询串解析。格式严格：缺少 = 的片段、重复的键、非法转义都是 400。
func ParseListQuery(q url.Values) (ListQuery, error) {
	out := ListQuery{Page: 1, PageSize: DefaultPageSize}
	for _, s := range q["state"] {
		if s == "" || len(s) > 32 {
			return out, BadRequest(CodeInvalidParameter, "state must be a non-empty state name")
		}
		out.States = append(out.States, s)
	}
	if v, ok := q["page"]; ok {
		n, err := parseBounded("page", v, 1, maxPage)
		if err != nil {
			return out, err
		}
		out.Page = n
	}
	if v, ok := q["pageSize"]; ok {
		n, err := parseBounded("pageSize", v, 1, MaxPageSize)
		if err != nil {
			return out, err
		}
		out.PageSize = n
	}
	if v, ok := q["metadata"]; ok {
		if len(v) != 1 {
			return out, BadRequest(CodeInvalidMetaQuery, "metadata may be given only once")
		}
		m, err := parseMetadataFilter(v[0])
		if err != nil {
			return out, err
		}
		out.Metadata = m
	}
	return out, nil
}

func parseBounded(name string, vals []string, lo, hi int) (int, error) {
	if len(vals) != 1 {
		return 0, BadRequest(CodeInvalidParameter, "%s may be given only once", name)
	}
	s := vals[0]
	if s == "" || len(s) > 9 {
		return 0, BadRequest(CodeInvalidParameter, "%s must be an integer between %d and %d", name, lo, hi)
	}
	n := 0
	for i := 0; i < len(s); i++ {
		if s[i] < '0' || s[i] > '9' {
			return 0, BadRequest(CodeInvalidParameter, "%s must be an integer between %d and %d", name, lo, hi)
		}
		n = n*10 + int(s[i]-'0')
	}
	if n < lo || n > hi {
		return 0, BadRequest(CodeInvalidParameter, "%s must be an integer between %d and %d", name, lo, hi)
	}
	return n, nil
}

func parseMetadataFilter(s string) (map[string]string, error) {
	if s == "" {
		return nil, nil
	}
	if len(s) > 8<<10 {
		return nil, BadRequest(CodeInvalidMetaQuery, "metadata filter is too long")
	}
	m := map[string]string{}
	for _, part := range strings.Split(s, "&") {
		i := strings.IndexByte(part, '=')
		if i <= 0 {
			return nil, BadRequest(CodeInvalidMetaQuery, "metadata filter must look like key=value&key2=value2")
		}
		k, err1 := url.QueryUnescape(part[:i])
		v, err2 := url.QueryUnescape(part[i+1:])
		if err1 != nil || err2 != nil || !utf8.ValidString(k) || !utf8.ValidString(v) {
			return nil, BadRequest(CodeInvalidMetaQuery, "metadata filter contains an invalid escape sequence")
		}
		if _, dup := m[k]; dup {
			return nil, BadRequest(CodeInvalidMetaQuery, "metadata filter repeats the key %q", k)
		}
		m[k] = v
	}
	return m, nil
}
```

**新建 `server/validate_test.go`**

```go
package server

import (
	"net/http"
	"net/url"
	"reflect"
	"strconv"
	"strings"
	"testing"
	"time"

	"example.com/miniosb/ingress"
)

func ptrT any *T { return &v }

// valid 返回一个合法的创建请求，各个用例在它上面改一处。
func valid() CreateRequest {
	return CreateRequest{
		Image:          &ImageSpec{URI: "python:3.11"},
		Entrypoint:     []string{"python", "/app/main.py"},
		ResourceLimits: map[string]string{"cpu": "500m", "memory": "512Mi"},
		Timeout:        ptr(3600),
		Metadata:       map[string]string{"project": "apollo"},
	}
}

func wantErr(t *testing.T, err error, status int, code string) {
	t.Helper()
	e, ok := err.(*Error)
	if !ok {
		t.Fatalf("want *Error %d %s, got %v", status, code, err)
	}
	if e.Status != status || e.Code != code {
		t.Fatalf("got %d %s (%s), want %d %s", e.Status, e.Code, e.Message, status, code)
	}
}

func TestAValidRequestPasses(t *testing.T) {
	r := valid()
	if err := ValidateCreate(&r, Limits{}); err != nil {
		t.Fatal(err)
	}
}

func TestValidateCreateEveryRule(t *testing.T) {
	big := func(n int) string { return strings.Repeat("x", n) }
	cases := []struct {
		name string
		mod  func(*CreateRequest)
		lim  Limits
		code string // 空 = 应该通过
	}{
		// 模式
		{"没有镜像也没有池", func(r *CreateRequest) { r.Image = nil }, Limits{}, CodeInvalidParameter},
		{"池模式：不要镜像、资源、入口", func(r *CreateRequest) {
			r.Image, r.ResourceLimits, r.Entrypoint, r.Extensions = nil, nil, nil, map[string]string{ExtPoolRef: "default-pool"}
		}, Limits{}, ""},
		{"池模式 + 镜像 = 矛盾", func(r *CreateRequest) {
			r.ResourceLimits, r.Entrypoint, r.Extensions = nil, nil, map[string]string{ExtPoolRef: "p"}
		}, Limits{}, CodeInvalidParameter},
		{"池模式 + 资源 = 矛盾", func(r *CreateRequest) {
			r.Image, r.Entrypoint, r.Extensions = nil, nil, map[string]string{ExtPoolRef: "p"}
		}, Limits{}, CodeInvalidParameter},
		{"池模式 + 平台 = 矛盾", func(r *CreateRequest) {
			r.Image, r.ResourceLimits, r.Entrypoint, r.Extensions = nil, nil, nil, map[string]string{ExtPoolRef: "p"}
			r.Platform = &PlatformSpec{OS: "linux", Arch: "amd64"}
		}, Limits{}, CodeInvalidParameter},
		{"池名不是 DNS label", func(r *CreateRequest) {
			r.Image, r.ResourceLimits, r.Entrypoint, r.Extensions = nil, nil, nil, map[string]string{ExtPoolRef: "Bad_Pool"}
		}, Limits{}, CodeInvalidParameter},
		{"池名为空", func(r *CreateRequest) {
			r.Image, r.ResourceLimits, r.Entrypoint, r.Extensions = nil, nil, nil, map[string]string{ExtPoolRef: ""}
		}, Limits{}, CodeInvalidParameter},
		{"池名 64 个字符", func(r *CreateRequest) {
			r.Image, r.ResourceLimits, r.Entrypoint, r.Extensions = nil, nil, nil, map[string]string{ExtPoolRef: big(64)}
		}, Limits{}, CodeInvalidParameter},
		{"未知的 extensions 键", func(r *CreateRequest) { r.Extensions = map[string]string{"foo": "bar"} }, Limits{}, CodeNotSupported},

		// 镜像
		{"镜像 URI 为空", func(r *CreateRequest) { r.Image.URI = "" }, Limits{}, CodeInvalidParameter},
		{"镜像 URI 只有空白", func(r *CreateRequest) { r.Image.URI = "  " }, Limits{}, CodeInvalidParameter},
		{"镜像 URI 中间有空格", func(r *CreateRequest) { r.Image.URI = "python 3.11" }, Limits{}, CodeInvalidParameter},
		{"镜像 URI 有换行", func(r *CreateRequest) { r.Image.URI = "python:3.11\n" }, Limits{}, CodeInvalidParameter},
		{"镜像 URI 有 DEL", func(r *CreateRequest) { r.Image.URI = "python\x7f" }, Limits{}, CodeInvalidParameter},
		{"镜像 URI 正好 1024", func(r *CreateRequest) { r.Image.URI = big(1024) }, Limits{}, ""},
		{"镜像 URI 1025", func(r *CreateRequest) { r.Image.URI = big(1025) }, Limits{}, CodeInvalidParameter},
		{"私有仓库带凭据", func(r *CreateRequest) {
			r.Image = &ImageSpec{URI: "registry.example.com:5000/app:v1", Auth: &ImageAuth{Username: "u", Password: "p"}}
		}, Limits{}, ""},

		// 入口
		{"有镜像必须有入口", func(r *CreateRequest) { r.Entrypoint = nil }, Limits{}, CodeInvalidEntry},
		{"入口是空数组", func(r *CreateRequest) { r.Entrypoint = []string{} }, Limits{}, CodeInvalidEntry},
		{"入口第一项为空", func(r *CreateRequest) { r.Entrypoint = []string{"", "x"} }, Limits{}, CodeInvalidEntry},
		{"入口后面的参数可以为空", func(r *CreateRequest) { r.Entrypoint = []string{"echo", ""} }, Limits{}, ""},
		{"入口参数有 NUL", func(r *CreateRequest) { r.Entrypoint = []string{"echo", "a\x00b"} }, Limits{}, CodeInvalidEntry},
		{"入口参数正好 4096 字节", func(r *CreateRequest) { r.Entrypoint = []string{"echo", big(4096)} }, Limits{}, ""},
		{"入口参数 4097 字节", func(r *CreateRequest) { r.Entrypoint = []string{"echo", big(4097)} }, Limits{}, CodeInvalidEntry},
		{"入口 256 个参数", func(r *CreateRequest) { r.Entrypoint = make([]string, 256); r.Entrypoint[0] = "x" }, Limits{}, ""},
		{"入口 257 个参数", func(r *CreateRequest) { r.Entrypoint = make([]string, 257); r.Entrypoint[0] = "x" }, Limits{}, CodeInvalidEntry},

		// 资源
		{"没有 resourceLimits", func(r *CreateRequest) { r.ResourceLimits = nil }, Limits{}, CodeInvalidParameter},
		{"cpu 为 0", func(r *CreateRequest) { r.ResourceLimits["cpu"] = "0" }, Limits{}, CodeInvalidParameter},
		{"cpu 为 0m", func(r *CreateRequest) { r.ResourceLimits["cpu"] = "0m" }, Limits{}, CodeInvalidParameter},
		{"memory 为 0.0Gi", func(r *CreateRequest) { r.ResourceLimits["memory"] = "0.0Gi" }, Limits{}, CodeInvalidParameter},
		{"cpu 为 0.5", func(r *CreateRequest) { r.ResourceLimits["cpu"] = "0.5" }, Limits{}, ""},
		{"cpu 为 2", func(r *CreateRequest) { r.ResourceLimits["cpu"] = "2" }, Limits{}, ""},
		{"memory 为 1Gi", func(r *CreateRequest) { r.ResourceLimits["memory"] = "1Gi" }, Limits{}, ""},
		{"memory 为 1Ei", func(r *CreateRequest) { r.ResourceLimits["memory"] = "1Ei" }, Limits{}, ""},
		{"memory 为 1E", func(r *CreateRequest) { r.ResourceLimits["memory"] = "1E" }, Limits{}, ""},
		{"数量带负号", func(r *CreateRequest) { r.ResourceLimits["cpu"] = "-1" }, Limits{}, CodeInvalidParameter},
		{"数量带空格", func(r *CreateRequest) { r.ResourceLimits["cpu"] = "1 " }, Limits{}, CodeInvalidParameter},
		{"数量是单位", func(r *CreateRequest) { r.ResourceLimits["cpu"] = "Mi" }, Limits{}, CodeInvalidParameter},
		{"数量单位写错", func(r *CreateRequest) { r.ResourceLimits["memory"] = "512MB" }, Limits{}, CodeInvalidParameter},
		{"数量为空", func(r *CreateRequest) { r.ResourceLimits["cpu"] = "" }, Limits{}, CodeInvalidParameter},
		{"gpu 资源", func(r *CreateRequest) { r.ResourceLimits["nvidia.com/gpu"] = "1" }, Limits{}, ""},
		{"资源名大写", func(r *CreateRequest) { r.ResourceLimits["CPU"] = "1" }, Limits{}, CodeInvalidParameter},
		{"资源名为空", func(r *CreateRequest) { r.ResourceLimits[""] = "1" }, Limits{}, CodeInvalidParameter},
		{"资源 16 项", func(r *CreateRequest) {
			r.ResourceLimits = map[string]string{}
			for i := 0; i < 16; i++ {
				r.ResourceLimits["r"+strconv.Itoa(i)] = "1"
			}
		}, Limits{}, ""},
		{"资源 17 项", func(r *CreateRequest) {
			r.ResourceLimits = map[string]string{}
			for i := 0; i < 17; i++ {
				r.ResourceLimits["r"+strconv.Itoa(i)] = "1"
			}
		}, Limits{}, CodeInvalidParameter},

		// 超时
		{"不自动过期", func(r *CreateRequest) { r.Timeout = nil }, Limits{}, ""},
		{"timeout 正好 60", func(r *CreateRequest) { r.Timeout = ptr(60) }, Limits{}, ""},
		{"timeout 59", func(r *CreateRequest) { r.Timeout = ptr(59) }, Limits{}, CodeInvalidParameter},
		{"timeout 0", func(r *CreateRequest) { r.Timeout = ptr(0) }, Limits{}, CodeInvalidParameter},
		{"timeout 负数", func(r *CreateRequest) { r.Timeout = ptr(-1) }, Limits{}, CodeInvalidParameter},
		{"timeout 正好等于上限", func(r *CreateRequest) { r.Timeout = ptr(7200) }, Limits{MaxTimeoutSeconds: 7200}, ""},
		{"timeout 超过上限 1 秒", func(r *CreateRequest) { r.Timeout = ptr(7201) }, Limits{MaxTimeoutSeconds: 7200}, CodeInvalidParameter},
		{"没有上限时大 timeout 可以", func(r *CreateRequest) { r.Timeout = ptr(10 * 365 * 86400) }, Limits{}, ""},
		{"timeout 大到换成纳秒会回绕", func(r *CreateRequest) { r.Timeout = ptr(9223372037) }, Limits{}, CodeInvalidParameter},
		{"timeout 是 int64 最大值", func(r *CreateRequest) { r.Timeout = ptr(int(^uint(0) >> 1)) }, Limits{}, CodeInvalidParameter},
		{"timeout 刚好不回绕", func(r *CreateRequest) { r.Timeout = ptr(9223372036) }, Limits{}, ""},

		// 环境变量
		{"env 正常", func(r *CreateRequest) { r.Env = map[string]string{"DEBUG": "true", "a.b-c_d": "1"} }, Limits{}, ""},
		{"env 名以数字开头", func(r *CreateRequest) { r.Env = map[string]string{"1A": "x"} }, Limits{}, CodeInvalidParameter},
		{"env 名含等号", func(r *CreateRequest) { r.Env = map[string]string{"A=B": "x"} }, Limits{}, CodeInvalidParameter},
		{"env 名为空", func(r *CreateRequest) { r.Env = map[string]string{"": "x"} }, Limits{}, CodeInvalidParameter},
		{"env 名是保留前缀", func(r *CreateRequest) { r.Env = map[string]string{"OPENSANDBOX_EGRESS_TOKEN": "x"} }, Limits{}, CodeInvalidParameter},
		{"env 名恰好以保留前缀开头的一部分", func(r *CreateRequest) { r.Env = map[string]string{"OPENSANDBOXX": "x"} }, Limits{}, ""},
		{"env 值含 NUL", func(r *CreateRequest) { r.Env = map[string]string{"A": "x\x00y"} }, Limits{}, CodeInvalidParameter},
		{"env 256 个", func(r *CreateRequest) {
			r.Env = map[string]string{}
			for i := 0; i < 256; i++ {
				r.Env["V"+strconv.Itoa(i)] = "1"
			}
		}, Limits{}, ""},
		{"env 257 个", func(r *CreateRequest) {
			r.Env = map[string]string{}
			for i := 0; i < 257; i++ {
				r.Env["V"+strconv.Itoa(i)] = "1"
			}
		}, Limits{}, CodeInvalidParameter},
		{"env 总量正好 64KiB", func(r *CreateRequest) { r.Env = map[string]string{"A": big(MaxEnvBytes - 1)} }, Limits{}, ""},
		{"env 总量超过 64KiB", func(r *CreateRequest) { r.Env = map[string]string{"A": big(MaxEnvBytes)} }, Limits{}, CodeInvalidParameter},

		// metadata
		{"metadata 键是保留前缀", func(r *CreateRequest) { r.Metadata = map[string]string{"opensandbox.io/id": "x"} }, Limits{}, CodeInvalidMetadata},
		{"metadata 值太长", func(r *CreateRequest) { r.Metadata = map[string]string{"a": big(64)} }, Limits{}, CodeInvalidMetadata},
		{"metadata 值正好 63", func(r *CreateRequest) { r.Metadata = map[string]string{"a": big(63)} }, Limits{}, ""},
		{"metadata 值有空格", func(r *CreateRequest) { r.Metadata = map[string]string{"a": "Demo Test"} }, Limits{}, CodeInvalidMetadata},
		{"metadata 值为空", func(r *CreateRequest) { r.Metadata = map[string]string{"a": ""} }, Limits{}, ""},
		{"metadata 键带前缀", func(r *CreateRequest) { r.Metadata = map[string]string{"team.example.com/owner": "ml"} }, Limits{}, ""},
		{"metadata 键 64 字符", func(r *CreateRequest) { r.Metadata = map[string]string{big(64): "x"} }, Limits{}, CodeInvalidMetadata},
		{"metadata 64 个", func(r *CreateRequest) {
			r.Metadata = map[string]string{}
			for i := 0; i < 64; i++ {
				r.Metadata["k"+strconv.Itoa(i)] = "v"
			}
		}, Limits{}, ""},
		{"metadata 65 个", func(r *CreateRequest) {
			r.Metadata = map[string]string{}
			for i := 0; i < 65; i++ {
				r.Metadata["k"+strconv.Itoa(i)] = "v"
			}
		}, Limits{}, CodeInvalidMetadata},

		// 平台
		{"平台正常", func(r *CreateRequest) { r.Platform = &PlatformSpec{OS: "linux", Arch: "arm64"} }, Limits{}, ""},
		{"平台 os 不认识", func(r *CreateRequest) { r.Platform = &PlatformSpec{OS: "darwin", Arch: "arm64"} }, Limits{}, CodeInvalidParameter},
		{"平台 arch 不认识", func(r *CreateRequest) { r.Platform = &PlatformSpec{OS: "linux", Arch: "riscv64"} }, Limits{}, CodeInvalidParameter},
		{"平台 windows/arm64", func(r *CreateRequest) { r.Platform = &PlatformSpec{OS: "windows", Arch: "arm64"} }, Limits{}, ""},
		{"平台缺 arch", func(r *CreateRequest) { r.Platform = &PlatformSpec{OS: "linux"} }, Limits{}, CodeInvalidParameter},
		{"平台缺 os", func(r *CreateRequest) { r.Platform = &PlatformSpec{Arch: "amd64"} }, Limits{}, CodeInvalidParameter},
		{"平台大小写敏感", func(r *CreateRequest) { r.Platform = &PlatformSpec{OS: "Linux", Arch: "amd64"} }, Limits{}, CodeInvalidParameter},

		// 访问即续期
		{"renewalPolicy 下限", func(r *CreateRequest) { r.Lifecycle = &Lifecycle{&RenewalPolicy{300}} }, Limits{}, ""},
		{"renewalPolicy 上限", func(r *CreateRequest) { r.Lifecycle = &Lifecycle{&RenewalPolicy{86400}} }, Limits{}, ""},
		{"renewalPolicy 下限差一", func(r *CreateRequest) { r.Lifecycle = &Lifecycle{&RenewalPolicy{299}} }, Limits{}, CodeInvalidParameter},
		{"renewalPolicy 上限差一", func(r *CreateRequest) { r.Lifecycle = &Lifecycle{&RenewalPolicy{86401}} }, Limits{}, CodeInvalidParameter},
		{"renewalPolicy 为 0（缺省值）", func(r *CreateRequest) { r.Lifecycle = &Lifecycle{&RenewalPolicy{0}} }, Limits{}, CodeInvalidParameter},
		{"旧写法", func(r *CreateRequest) { r.Extensions = map[string]string{ExtRenewExtend: "600"} }, Limits{}, ""},
		{"旧写法越界", func(r *CreateRequest) { r.Extensions = map[string]string{ExtRenewExtend: "299"} }, Limits{}, CodeInvalidParameter},
		{"旧写法不是数字", func(r *CreateRequest) { r.Extensions = map[string]string{ExtRenewExtend: "abc"} }, Limits{}, CodeInvalidParameter},
		{"两种写法一致", func(r *CreateRequest) {
			r.Lifecycle = &Lifecycle{&RenewalPolicy{600}}
			r.Extensions = map[string]string{ExtRenewExtend: "600"}
		}, Limits{}, ""},
		{"两种写法不一致", func(r *CreateRequest) {
			r.Lifecycle = &Lifecycle{&RenewalPolicy{600}}
			r.Extensions = map[string]string{ExtRenewExtend: "900"}
		}, Limits{}, CodeInvalidParameter},
	}
	for _, c := range cases {
		t.Run(c.name, func(t *testing.T) {
			r := valid()
			c.mod(&r)
			err := ValidateCreate(&r, c.lim)
			if c.code == "" {
				if err != nil {
					t.Fatalf("应该通过，但是: %v", err)
				}
				return
			}
			wantErr(t, err, http.StatusBadRequest, c.code)
		})
	}
}

func TestPoolDefaultsAndDeclaredRenewal(t *testing.T) {
	r := CreateRequest{Extensions: map[string]string{ExtPoolRef: "pool-a"}}
	if err := ValidateCreate(&r, Limits{}); err != nil {
		t.Fatal(err)
	}
	if PoolRef(&r) != "pool-a" {
		t.Fatal(PoolRef(&r))
	}
	if RenewExtend(&r) != 0 {
		t.Fatal("没有声明就是 0")
	}
	r.Lifecycle = &Lifecycle{&RenewalPolicy{900}}
	if RenewExtend(&r) != 900 {
		t.Fatal(RenewExtend(&r))
	}
	r.Lifecycle = nil
	r.Extensions[ExtRenewExtend] = "1200"
	if RenewExtend(&r) != 1200 {
		t.Fatal(RenewExtend(&r))
	}
	// 两个都有时以新写法为准（校验保证它们相等，所以这只是在固定"优先级"这个约定）
	r.Lifecycle = &Lifecycle{&RenewalPolicy{1200}}
	if RenewExtend(&r) != 1200 {
		t.Fatal(RenewExtend(&r))
	}
}

// 服务端写进去的值，ingress 读出来必须是同一个数：两边对"秒数"的认法不能有分歧。
// 服务端更严（只认规范写法），所以只要求：服务端接受的，ingress 一定也接受，并且数值相同。
func TestServerAndIngressAgreeOnTheRenewExtend(t *testing.T) {
	if time.Duration(MinRenewExtend)*time.Second != ingress.MinRenewExtend || time.Duration(MaxRenewExtend)*time.Second != ingress.MaxRenewExtend {
		t.Fatalf("边界不一致: server %d..%d, ingress %v..%v", MinRenewExtend, MaxRenewExtend, ingress.MinRenewExtend, ingress.MaxRenewExtend)
	}
	accepted := 0
	for n := -5; n <= 90000; n++ {
		s := strconv.Itoa(n)
		got, err := parseExtend(s)
		d, ok := ingress.ParseRenewExtend(s)
		if err == nil {
			accepted++
			if !ok || d != time.Duration(got)*time.Second {
				t.Fatalf("%q: server accepts %d but ingress says %v %v", s, got, d, ok)
			}
		} else if n >= MinRenewExtend && n <= MaxRenewExtend {
			t.Fatalf("%q is in range but the server rejects it", s)
		}
	}
	if accepted != MaxRenewExtend-MinRenewExtend+1 {
		t.Fatalf("accepted %d", accepted)
	}
	// 服务端不接受的写法：ingress 读起来有的认（所以服务端才必须挡在前面）
	// 2^64+400：逐位累加成 int 会回绕成 400，落在合法范围内。和 O.26 里 "先乘后比" 的是同一类错误
	for _, s := range []string{"", " ", " 400", "400 ", "+400", "0400", "4_00", "400.0", "٤٠٠", "1e3", "0x190", "-400", "00", "86400 ", "99999999999999999999", "18446744073709552016", "1000000"} {
		if _, err := parseExtend(s); err == nil {
			t.Errorf("%q: server must reject", s)
		}
	}
	if _, ok := ingress.ParseRenewExtend("+400"); !ok {
		t.Error("（前提）ingress 读取方对 +400 是宽松的——这正是服务端要严格的原因")
	}
}

func TestValidateMetadataPatch(t *testing.T) {
	cases := []struct {
		name  string
		patch map[string]*string
		code  string
	}{
		{"加、改、删", map[string]*string{"a": ptr("1"), "b": nil}, ""},
		{"空补丁", map[string]*string{}, ""},
		{"值为空串是合法的值，不是删除", map[string]*string{"a": ptr("")}, ""},
		{"删除保留键也要报错", map[string]*string{"opensandbox.io/id": nil}, CodeInvalidMetadata},
		{"设置保留键", map[string]*string{"opensandbox.io/id": ptr("x")}, CodeInvalidMetadata},
		{"键非法，即使是删除", map[string]*string{"bad key": nil}, CodeInvalidMetadata},
		{"值非法", map[string]*string{"a": ptr("bad value")}, CodeInvalidMetadata},
	}
	for _, c := range cases {
		t.Run(c.name, func(t *testing.T) {
			err := ValidateMetadataPatch(c.patch)
			if c.code == "" {
				if err != nil {
					t.Fatal(err)
				}
				return
			}
			wantErr(t, err, 400, c.code)
		})
	}
	big := map[string]*string{}
	for i := 0; i < 65; i++ {
		big["k"+strconv.Itoa(i)] = nil
	}
	wantErr(t, ValidateMetadataPatch(big), 400, CodeInvalidMetadata)
}

func TestMetadataKeyAndValueRules(t *testing.T) {
	longPrefix := strings.Repeat("a", 253)
	good := []string{"a", "A1", "a-b_c.d", "project", "example.com/name", longPrefix + "/n", "a.b.c/d"}
	bad := []string{"", "-a", "a-", "_a", "a b", "a/", "/a", "a//b", "a/b/c", strings.Repeat("a", 64), "Ex.com/n", "ex..com/n", "-ex.com/n", strings.Repeat("a", 254) + "/n", "a/" + strings.Repeat("n", 64), "é"}
	for _, k := range good {
		if !ValidMetadataKey(k) {
			t.Errorf("key %q should be valid", k)
		}
	}
	for _, k := range bad {
		if ValidMetadataKey(k) {
			t.Errorf("key %q should be invalid", k)
		}
	}
	for _, v := range []string{"", "a", "a-b", "A.b_c", strings.Repeat("a", 63)} {
		if !ValidMetadataValue(v) {
			t.Errorf("value %q should be valid", v)
		}
	}
	for _, v := range []string{"-a", "a-", "a b", strings.Repeat("a", 64), "é", "a\n"} {
		if ValidMetadataValue(v) {
			t.Errorf("value %q should be invalid", v)
		}
	}
}

func TestValidID(t *testing.T) {
	good := []string{"a", "0", "abc", "a-b", "123e4567-e89b-12d3-a456-426614174000", strings.Repeat("a", 63)}
	bad := []string{"", "-", "-a", "a-", "A", "a_b", "a.b", "a b", "a/b", "é", strings.Repeat("a", 64), "a\n", "../etc"}
	for _, id := range good {
		if !ValidID(id) {
			t.Errorf("%q should be a valid id", id)
		}
	}
	for _, id := range bad {
		if ValidID(id) {
			t.Errorf("%q should not be a valid id", id)
		}
	}
	// 服务端认为合法的 ID，ingress 必须能从主机名里解析回来；反过来 ingress 拒绝的，服务端也不能发出去。
	for _, id := range append(good, bad...) {
		rt, err := ingress.ParseHostRoute(id + "-8080.sandbox.example.com")
		switch {
		case ValidID(id) && (err != nil || rt.SandboxID != id || rt.Port != 8080):
			t.Errorf("%q: ingress cannot route a server-valid id: %+v %v", id, rt, err)
		case !ValidID(id) && err == nil && rt.SandboxID == id:
			t.Errorf("%q: ingress accepts an id the server never issues", id)
		}
	}
}

func TestValidateRenew(t *testing.T) {
	now := time.Date(2030, 1, 1, 0, 0, 0, 0, time.UTC)
	_, err := ValidateRenew(&RenewRequest{}, now)
	wantErr(t, err, 400, CodeInvalidExpire)
	_, err = ValidateRenew(&RenewRequest{ExpiresAt: ptr(now)}, now) // 正好是现在：不在未来
	wantErr(t, err, 400, CodeInvalidExpire)
	_, err = ValidateRenew(&RenewRequest{ExpiresAt: ptr(now.Add(-time.Hour))}, now)
	wantErr(t, err, 400, CodeInvalidExpire)
	got, err := ValidateRenew(&RenewRequest{ExpiresAt: ptr(now.Add(time.Nanosecond))}, now)
	if err != nil || !got.Equal(now.Add(1)) {
		t.Fatal(got, err)
	}
	// 带时区的输入统一成 UTC
	cst := time.FixedZone("CST", 8*3600)
	got, err = ValidateRenew(&RenewRequest{ExpiresAt: ptr(now.Add(time.Hour).In(cst))}, now)
	if err != nil || got.Location() != time.UTC || !got.Equal(now.Add(time.Hour)) {
		t.Fatal(got, got.Location(), err)
	}
}

func TestValidatePortAgreesWithIngress(t *testing.T) {
	corpus := []string{"", "0", "1", "80", "8080", "65535", "65536", "99999", "100000", "-1", "+80", "080", "00", " 80", "80 ", "8 0", "0x50", "1e3", "٨٠", "80.0", "abc", "4294967376"}
	for n := 0; n <= 70000; n += 7 {
		corpus = append(corpus, strconv.Itoa(n))
	}
	for _, s := range corpus {
		got, err1 := ValidatePort(s)
		want, err2 := ingress.ParsePort(s)
		if (err1 == nil) != (err2 == nil) || (err1 == nil && got != want) {
			t.Errorf("%q: server %d %v, ingress %d %v", s, got, err1, want, err2)
		}
		if err1 != nil {
			wantErr(t, err1, 400, CodeInvalidPort)
		}
	}
}

func TestParseListQuery(t *testing.T) {
	q := func(s string) url.Values {
		v, err := url.ParseQuery(s)
		if err != nil {
			t.Fatal(err)
		}
		return v
	}
	got, err := ParseListQuery(q(""))
	if err != nil || got.Page != 1 || got.PageSize != 20 || got.States != nil || got.Metadata != nil {
		t.Fatal(got, err)
	}
	got, err = ParseListQuery(q("state=Running&state=Paused&page=3&pageSize=50&metadata=project%3DApollo%26team%3Dml"))
	if err != nil {
		t.Fatal(err)
	}
	if !reflect.DeepEqual(got.States, []string{"Running", "Paused"}) || got.Page != 3 || got.PageSize != 50 ||
		!reflect.DeepEqual(got.Metadata, map[string]string{"project": "Apollo", "team": "ml"}) {
		t.Fatalf("%+v", got)
	}
	// 规范里的例子：值本身再编码一次（空格 → %20 → %2520）
	got, err = ParseListQuery(q("metadata=project%3DApollo%26note%3DDemo%2520Test"))
	if err != nil || got.Metadata["note"] != "Demo Test" || got.Metadata["project"] != "Apollo" {
		t.Fatal(got, err)
	}
	// 边界
	for _, s := range []string{"pageSize=1", "pageSize=200", "page=1", "page=999999999"} {
		if _, err := ParseListQuery(q(s)); err != nil {
			t.Errorf("%s: %v", s, err)
		}
	}
	bad := []struct{ q, code string }{
		{"page=0", CodeInvalidParameter}, {"page=-1", CodeInvalidParameter}, {"page=abc", CodeInvalidParameter}, {"page=", CodeInvalidParameter},
		{"page=1000000000", CodeInvalidParameter}, {"page=99999999999999999999", CodeInvalidParameter}, {"page=1&page=2", CodeInvalidParameter},
		{"page=%2B1", CodeInvalidParameter}, {"page=1.0", CodeInvalidParameter},
		{"pageSize=0", CodeInvalidParameter}, {"pageSize=201", CodeInvalidParameter}, {"pageSize=x", CodeInvalidParameter}, {"pageSize=5&pageSize=6", CodeInvalidParameter},
		{"state=", CodeInvalidParameter}, {"state=" + strings.Repeat("x", 33), CodeInvalidParameter},
		{"metadata=a%3D1%26broken", CodeInvalidMetaQuery}, {"metadata=%3D1", CodeInvalidMetaQuery}, {"metadata=a%3D1%26a%3D2", CodeInvalidMetaQuery},
		{"metadata=a%3D%25zz", CodeInvalidMetaQuery}, {"metadata=a%3D1&metadata=b%3D2", CodeInvalidMetaQuery}, {"metadata=a%3D%25ff", CodeInvalidMetaQuery},
		{"metadata=" + strings.Repeat("a%3D1%26", 2000) + "z%3D1", CodeInvalidMetaQuery},
	}
	for _, c := range bad {
		_, err := ParseListQuery(q(c.q))
		if err == nil {
			t.Errorf("%q should be rejected", c.q)
			continue
		}
		wantErr(t, err, 400, c.code)
	}
	// 空的 metadata 参数 = 没有过滤；值可以是空串
	got, err = ParseListQuery(q("metadata="))
	if err != nil || got.Metadata != nil {
		t.Fatal(got, err)
	}
	got, err = ParseListQuery(q("metadata=a%3D"))
	if err != nil || got.Metadata["a"] != "" || len(got.Metadata) != 1 {
		t.Fatal(got, err)
	}
}
```

运行：

```bash
gofmt -l server/; go vet ./server/ && go test -count=1 ./server/ 2>&1 | tail -5
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/server	0.017s
```

## 第 4 步：Service 与内存实现

`Service` 接口的约定写在注释里：请求已经校验过（Service 只做依赖当前状态的检查）；错误如果是 `*Error` 就原样翻译成响应，否则一律 500；**返回值是副本**；返回的 `Sandbox` 可能带着 `Image.Auth`（由 handler 去掉）。

内存实现 `Memory` 做三件事：先在没有 Kubernetes 的情况下把 API 的行为测清楚；作为下一课 Kubernetes 实现要对齐的参考；本地演示。真实运行时里"沙箱变成 Running"是控制器和 kubelet 的事，这里把这些**外部事件做成显式的驱动方法**——`Settle`（创建完成）、`Fail`、`Finish`（清理完成）、`Expire`（TTL 到期）——测试想让时间怎么走就怎么走。`Tick()` 把它们串起来，供 `cmd/server` 的演示使用，并且**一个沙箱一步只走一格**：否则刚到期的沙箱会在同一个 Tick 里走完 Stopping → 消失，外面永远看不到 Stopping。

行为上值得记住的：

- **列表按创建先后排序**，并且是稳定的（时钟没动、时间戳全相同时靠创建序号）。新建的追加在最后，所以已经翻过的页不会因为新沙箱而变化。（缺点：删除仍会让后面的页前移——这是 offset 分页的固有缺陷，见"缺口"。）
- **分页的起点用 int64 算**：`(page-1)*pageSize` 在 `page` 很大时会溢出。解析阶段已经限制了 `page` 最多 9 位，这里是第二道防线。
- **删除是幂等的**：对已经在 Stopping 的沙箱再删一次，成功，并且**不重置**状态的迁移时间。
- **改 metadata 和续期只对活着的沙箱**；已经在停止的沙箱，续期被拒绝（409）而且不改变过期时间。
- **续期可以缩短**：规范说"设置绝对时间，可以缩短、不变或延长"。过期时间统一成 UTC。
- **所有返回值和存储之间都是深拷贝**——契约测试里专门有一条：调用方改返回值、改传入的 map / 指针，都不能漏进存储。
- **ID 撞了就报错，不覆盖**。128 位随机数撞了，要么是生成器坏了，要么是测试注入的，无论哪种覆盖已有沙箱都是最坏的选择。

**契约测试**（`contract_test.go`）是这一课最值得带走的东西：`runServiceContract(t, mk)` 接收一个创建 Service 的工厂，对它跑全部行为检查。下一课的 Kubernetes 实现只需要提供一个工厂和一个"驱动"（让沙箱变 Running 的假 kubelet），就能跑同一套测试。

**新建 `server/service.go`**

```go
package server

import (
	"context"
	"time"
)

// Service 是控制面的业务层：handler 只负责 HTTP，真正管沙箱的是它。
//
// 约定：
//   - 传进来的请求已经通过了 ValidateCreate / ValidateMetadataPatch / ValidateRenew；Service 不重复做语法检查，
//     只做依赖当前状态的检查（沙箱存不存在、处在什么状态）。
//   - 返回的错误如果是 *Error，handler 原样翻译成响应；其它错误一律是 500，文本不会发给客户端。
//   - 返回值是副本：调用方随便改，不影响 Service 里的数据。
//   - 返回的 Sandbox 可能带着 Image.Auth（内存实现原样保留创建请求）；handler 在输出前必须去掉它。
type Service interface {
	// Create 接受创建请求，返回 Pending 状态的沙箱。创建是异步的：Pending → Running 之后才可用。
	Create(ctx context.Context, req CreateRequest) (*Sandbox, error)
	// List 按过滤条件列出沙箱。返回 (本页, 满足条件的总数)。顺序稳定：按创建先后。
	List(ctx context.Context, q ListQuery) ([]Sandbox, int, error)
	// Get 取一个沙箱；不存在返回 404。
	Get(ctx context.Context, id string) (*Sandbox, error)
	// Delete 请求删除：沙箱进入 Stopping，清理在后台进行，清理完 Get 才返回 404。
	// 对已经在 Stopping 的沙箱是幂等的（成功）。
	Delete(ctx context.Context, id string) error
	// PatchMetadata 按 JSON merge patch 修改 metadata：值为 nil 的键删除，其它新增或覆盖。只对活着的沙箱。
	PatchMetadata(ctx context.Context, id string, patch map[string]*string) (*Sandbox, error)
	// Renew 把过期时间设为 t（绝对时间；可以缩短）。只对活着的沙箱。
	Renew(ctx context.Context, id string, t time.Time) (time.Time, error)
}
```

**新建 `server/memory.go`**

```go
package server

import (
	"context"
	"crypto/rand"
	"encoding/hex"
	"sort"
	"strings"
	"sync"
	"time"
)

// Memory 是 Service 的内存实现：不碰任何真实的运行时，只维护一张沙箱表和状态机。
//
// 它存在的理由有三个：
//  1. 先把 API 的行为（状态码、分页、幂等、错误）在没有 Kubernetes 的情况下完全测清楚；
//  2. 作为 Service 接口的"参考实现"——下一课的 Kubernetes 实现要通过同一套契约测试；
//  3. 本地演示（cmd/server）。
//
// 真实运行时里"沙箱变成 Running"是别的组件（控制器、kubelet）的事。这里把这些外部事件做成显式的驱动方法：
// Settle（创建完成）、Fail、Finish（清理完成）、Expire（TTL 到期），测试想让时间怎么走就怎么走。
type Memory struct {
	mu    sync.Mutex
	now   func() time.Time
	newID func() string
	items map[string]*record
	seq   uint64
}

type record struct {
	sb  Sandbox
	seq uint64 // 创建顺序：列表按它排序，稳定
}

// MemoryOptions 配置 Memory。
type MemoryOptions struct {
	Now   func() time.Time // 默认 time.Now
	NewID func() string    // 默认随机 UUID v4
}

// NewMemory 创建一个空的内存 Service。
func NewMemory(opt MemoryOptions) *Memory {
	m := &Memory{now: opt.Now, newID: opt.NewID, items: map[string]*record{}}
	if m.now == nil {
		m.now = time.Now
	}
	if m.newID == nil {
		m.newID = newUUID
	}
	return m
}

// newUUID 生成 UUID v4（小写，带连字符，36 字符）。它同时是合法的 DNS label，可以直接放进主机名。
func newUUID() string {
	var b [16]byte
	if _, err := rand.Read(b[:]); err != nil {
		panic("server: crypto/rand failed: " + err.Error()) // 系统随机源坏了，继续运行只会生成可预测的 ID
	}
	b[6] = b[6]&0x0f | 0x40
	b[8] = b[8]&0x3f | 0x80
	h := hex.EncodeToString(b[:])
	return h[0:8] + "-" + h[8:12] + "-" + h[12:16] + "-" + h[16:20] + "-" + h[20:]
}

// ---- Service ----

func (m *Memory) Create(_ context.Context, req CreateRequest) (*Sandbox, error) {
	m.mu.Lock()
	defer m.mu.Unlock()
	now := m.now().UTC()
	id := m.newID()
	if _, dup := m.items[id]; dup {
		// 128 位随机数撞了，要么是生成器坏了，要么是测试注入的。不能覆盖已有的沙箱。
		return nil, errf(500, CodeInternal, "sandbox id collision")
	}
	sb := Sandbox{
		ID:         id,
		Image:      cloneImage(req.Image),
		Platform:   clonePlatform(req.Platform),
		Status:     Status{State: StatePending, Reason: "sandbox_accepted", Message: "sandbox creation accepted", LastTransitionAt: &now},
		Metadata:   cloneMap(req.Metadata),
		Extensions: cloneMap(req.Extensions),
		Entrypoint: append([]string(nil), req.Entrypoint...),
		CreatedAt:  now,
	}
	if len(sb.Entrypoint) == 0 {
		sb.Entrypoint = append([]string(nil), DefaultEntrypoint...)
	}
	if req.Timeout != nil {
		t := now.Add(time.Duration(*req.Timeout) * time.Second)
		sb.ExpiresAt = &t
	}
	m.seq++
	m.items[id] = &record{sb: sb, seq: m.seq}
	return clone(&sb), nil
}

func (m *Memory) Get(_ context.Context, id string) (*Sandbox, error) {
	m.mu.Lock()
	defer m.mu.Unlock()
	r, ok := m.items[id]
	if !ok {
		return nil, NotFound(id)
	}
	return clone(&r.sb), nil
}

func (m *Memory) List(_ context.Context, q ListQuery) ([]Sandbox, int, error) {
	m.mu.Lock()
	defer m.mu.Unlock()
	var match []*record
	for _, r := range m.items {
		if matches(&r.sb, q) {
			match = append(match, r)
		}
	}
	sort.Slice(match, func(i, j int) bool { return match[i].seq < match[j].seq })
	total := len(match)
	start := int64(q.Page-1) * int64(q.PageSize)
	if start >= int64(total) {
		return []Sandbox{}, total, nil
	}
	end := start + int64(q.PageSize)
	if end > int64(total) {
		end = int64(total)
	}
	out := make([]Sandbox, 0, end-start)
	for _, r := range match[start:end] {
		out = append(out, *clone(&r.sb))
	}
	return out, total, nil
}

// matches：状态之间是"或"（不分大小写），状态与 metadata 之间、metadata 的各个键之间都是"与"。
func matches(sb *Sandbox, q ListQuery) bool {
	if len(q.States) > 0 {
		ok := false
		for _, s := range q.States {
			if strings.EqualFold(s, string(sb.Status.State)) {
				ok = true
				break
			}
		}
		if !ok {
			return false
		}
	}
	for k, v := range q.Metadata {
		if got, has := sb.Metadata[k]; !has || got != v {
			return false
		}
	}
	return true
}

func (m *Memory) Delete(_ context.Context, id string) error {
	m.mu.Lock()
	defer m.mu.Unlock()
	r, ok := m.items[id]
	if !ok {
		return NotFound(id)
	}
	if r.sb.Status.State == StateStopping {
		return nil // 幂等：已经在删了
	}
	return m.moveLocked(r, StateStopping, "user_delete", "sandbox deletion requested")
}

func (m *Memory) PatchMetadata(_ context.Context, id string, patch map[string]*string) (*Sandbox, error) {
	m.mu.Lock()
	defer m.mu.Unlock()
	r, ok := m.items[id]
	if !ok {
		return nil, NotFound(id)
	}
	if !r.sb.Status.State.Live() {
		return nil, Conflict("sandbox is %s: metadata can only be changed while it is alive", r.sb.Status.State)
	}
	merged := cloneMap(r.sb.Metadata)
	if merged == nil {
		merged = map[string]string{}
	}
	for k, v := range patch {
		if v == nil {
			delete(merged, k) // 删除不存在的键：忽略
		} else {
			merged[k] = *v
		}
	}
	if len(merged) > MaxMetadataKeys {
		return nil, BadRequest(CodeInvalidMetadata, "metadata would have more than %d keys", MaxMetadataKeys)
	}
	if len(merged) == 0 {
		merged = nil
	}
	r.sb.Metadata = merged
	return clone(&r.sb), nil
}

func (m *Memory) Renew(_ context.Context, id string, t time.Time) (time.Time, error) {
	m.mu.Lock()
	defer m.mu.Unlock()
	r, ok := m.items[id]
	if !ok {
		return time.Time{}, NotFound(id)
	}
	if !r.sb.Status.State.Live() {
		return time.Time{}, Conflict("sandbox is %s: its expiration can only be changed while it is alive", r.sb.Status.State)
	}
	t = t.UTC()
	r.sb.ExpiresAt = &t
	return t, nil
}

// ---- 外部事件的驱动（测试和 cmd/server 用）----

// Settle：创建完成，Pending → Running。
func (m *Memory) Settle(id string) error {
	return m.drive(id, StateRunning, "sandbox_ready", "sandbox is running")
}

// Fail：沙箱出错。
func (m *Memory) Fail(id, reason, message string) error {
	return m.drive(id, StateFailed, reason, message)
}

// Finish：清理完成，Stopping → Terminated，沙箱从表里消失（之后 Get 返回 404）。
func (m *Memory) Finish(id string) error {
	m.mu.Lock()
	defer m.mu.Unlock()
	r, ok := m.items[id]
	if !ok {
		return NotFound(id)
	}
	if err := m.moveLocked(r, StateTerminated, "sandbox_terminated", "sandbox terminated"); err != nil {
		return err
	}
	delete(m.items, id)
	return nil
}

func (m *Memory) drive(id string, to State, reason, msg string) error {
	m.mu.Lock()
	defer m.mu.Unlock()
	r, ok := m.items[id]
	if !ok {
		return NotFound(id)
	}
	return m.moveLocked(r, to, reason, msg)
}

// Expire：把所有到了过期时间的活着的沙箱送进 Stopping，返回数量。过期时间正好等于现在也算到期。
func (m *Memory) Expire() int {
	m.mu.Lock()
	defer m.mu.Unlock()
	now := m.now()
	n := 0
	for _, r := range m.items {
		if r.sb.ExpiresAt == nil || r.sb.ExpiresAt.After(now) {
			continue
		}
		if r.sb.Status.State.Live() && m.moveLocked(r, StateStopping, "ttl_expiry", "sandbox expired") == nil {
			n++
		}
	}
	return n
}

// Tick 推进一步"世界"：Pending 的变 Running，Stopping 的清理掉，到期的开始停止。返回发生变化的沙箱数。
// cmd/server 定时调它，让演示像是有个真的运行时在后面。
func (m *Memory) Tick() int {
	// 先拍下"这一步开始时"各个沙箱的状态，再推进：一个沙箱一步只走一格。
	// 否则刚到期的沙箱会在同一个 Tick 里走完 Stopping → 消失，外面永远看不到 Stopping。
	m.mu.Lock()
	var settle, finish []string
	for id, r := range m.items {
		switch r.sb.Status.State {
		case StatePending:
			settle = append(settle, id)
		case StateStopping:
			finish = append(finish, id)
		}
	}
	m.mu.Unlock()
	n := m.Expire()
	for _, id := range settle {
		if m.Settle(id) == nil {
			n++
		}
	}
	for _, id := range finish {
		if m.Finish(id) == nil {
			n++
		}
	}
	return n
}

// moveLocked 按状态机迁移。非法迁移返回 409——对外部事件来说，"沙箱已经不在那个状态了"就是冲突。
func (m *Memory) moveLocked(r *record, to State, reason, msg string) error {
	from := r.sb.Status.State
	if !CanTransition(from, to) {
		return Conflict("sandbox is %s: cannot move to %s", from, to)
	}
	now := m.now().UTC()
	r.sb.Status = Status{State: to, Reason: reason, Message: msg, LastTransitionAt: &now}
	return nil
}

// Len 返回表里的沙箱数（包括正在 Stopping 的）。
func (m *Memory) Len() int {
	m.mu.Lock()
	defer m.mu.Unlock()
	return len(m.items)
}

// ---- 拷贝 ----

func cloneMap(in map[string]string) map[string]string {
	if in == nil {
		return nil
	}
	out := make(map[string]string, len(in))
	for k, v := range in {
		out[k] = v
	}
	return out
}

func cloneImage(in *ImageSpec) *ImageSpec {
	if in == nil {
		return nil
	}
	c := *in
	if in.Auth != nil {
		a := *in.Auth
		c.Auth = &a
	}
	return &c
}

func clonePlatform(in *PlatformSpec) *PlatformSpec {
	if in == nil {
		return nil
	}
	c := *in
	return &c
}

func cloneTime(in *time.Time) *time.Time {
	if in == nil {
		return nil
	}
	c := *in
	return &c
}

func clone(sb *Sandbox) *Sandbox {
	c := *sb
	c.Image = cloneImage(sb.Image)
	c.Platform = clonePlatform(sb.Platform)
	c.Metadata = cloneMap(sb.Metadata)
	c.Extensions = cloneMap(sb.Extensions)
	c.Entrypoint = append([]string(nil), sb.Entrypoint...)
	c.ExpiresAt = cloneTime(sb.ExpiresAt)
	c.Status.LastTransitionAt = cloneTime(sb.Status.LastTransitionAt)
	return &c
}
```

**新建 `server/contract_test.go`**

```go
package server

import (
	"context"
	"fmt"
	"net/http"
	"reflect"
	"sync"
	"testing"
	"time"
)

type fakeClock struct {
	mu sync.Mutex
	t  time.Time
}

func newClock() *fakeClock { return &fakeClock{t: time.Date(2030, 1, 1, 12, 0, 0, 0, time.UTC)} }

func (c *fakeClock) Now() time.Time {
	c.mu.Lock()
	defer c.mu.Unlock()
	return c.t
}

func (c *fakeClock) Advance(d time.Duration) {
	c.mu.Lock()
	c.t = c.t.Add(d)
	c.mu.Unlock()
}

// driver 是"外部世界"：在真实的运行时里这些是控制器和 kubelet 干的事。
// 契约测试通过它推动沙箱的状态，任何 Service 实现（内存的、Kubernetes 的）只要提供一个 driver 就能跑同一套测试。
type driver interface {
	Settle(id string) error
	Fail(id, reason, message string) error
	Finish(id string) error
	Expire() int
}

type env struct {
	svc   Service
	drv   driver
	clock *fakeClock
	ctx   context.Context
}

func (e *env) create(t *testing.T, mod ...func(*CreateRequest)) *Sandbox {
	t.Helper()
	r := valid()
	for _, m := range mod {
		m(&r)
	}
	sb, err := e.svc.Create(e.ctx, r)
	if err != nil {
		t.Fatal(err)
	}
	return sb
}

func (e *env) get(t *testing.T, id string) *Sandbox {
	t.Helper()
	sb, err := e.svc.Get(e.ctx, id)
	if err != nil {
		t.Fatal(err)
	}
	return sb
}

func (e *env) state(t *testing.T, id string) State { t.Helper(); return e.get(t, id).Status.State }

func (e *env) running(t *testing.T, mod ...func(*CreateRequest)) *Sandbox {
	t.Helper()
	sb := e.create(t, mod...)
	if err := e.drv.Settle(sb.ID); err != nil {
		t.Fatal(err)
	}
	return e.get(t, sb.ID)
}

func withMeta(kv ...string) func(*CreateRequest) {
	return func(r *CreateRequest) {
		r.Metadata = map[string]string{}
		for i := 0; i < len(kv); i += 2 {
			r.Metadata[kv[i]] = kv[i+1]
		}
	}
}

func ids(items []Sandbox) []string {
	out := make([]string, len(items))
	for i := range items {
		out[i] = items[i].ID
	}
	return out
}

func isErr(t *testing.T, err error, status int, code string) {
	t.Helper()
	wantErr(t, err, status, code)
}

// runServiceContract 是 Service 接口的契约：行为只由这些测试定义，而不是由某个实现定义。
func runServiceContract(t *testing.T, mk func(t *testing.T, clk *fakeClock) (Service, driver)) {
	t.Helper()
	run := func(name string, f func(t *testing.T, e *env)) {
		t.Run(name, func(t *testing.T) {
			clk := newClock()
			svc, drv := mk(t, clk)
			f(t, &env{svc: svc, drv: drv, clock: clk, ctx: context.Background()})
		})
	}

	run("创建：Pending、时间戳、过期时间", func(t *testing.T, e *env) {
		sb := e.create(t, func(r *CreateRequest) { r.Timeout = ptr(3600) })
		now := e.clock.Now()
		if sb.Status.State != StatePending || sb.Status.Reason == "" || sb.Status.LastTransitionAt == nil || !sb.Status.LastTransitionAt.Equal(now) {
			t.Fatalf("%+v", sb.Status)
		}
		if !sb.CreatedAt.Equal(now) || sb.ExpiresAt == nil || !sb.ExpiresAt.Equal(now.Add(time.Hour)) {
			t.Fatalf("createdAt %v expiresAt %v", sb.CreatedAt, sb.ExpiresAt)
		}
		if !ValidID(sb.ID) {
			t.Fatal(sb.ID)
		}
		if !reflect.DeepEqual(sb.Entrypoint, []string{"python", "/app/main.py"}) || sb.Metadata["project"] != "apollo" || sb.Image == nil || sb.Image.URI != "python:3.11" {
			t.Fatalf("%+v", sb)
		}
		if got := e.get(t, sb.ID); !reflect.DeepEqual(got, sb) {
			t.Fatalf("创建返回的和随后读到的不一样:\n%+v\n%+v", sb, got)
		}
	})

	run("创建：没有 timeout 就不过期；池模式的默认入口", func(t *testing.T, e *env) {
		sb := e.create(t, func(r *CreateRequest) { r.Timeout = nil })
		if sb.ExpiresAt != nil {
			t.Fatal(sb.ExpiresAt)
		}
		e.clock.Advance(1000 * time.Hour)
		if e.drv.Expire() != 0 || e.state(t, sb.ID) != StatePending {
			t.Fatal("不过期的沙箱不该被过期")
		}
		p := e.create(t, func(r *CreateRequest) {
			r.Image, r.ResourceLimits, r.Entrypoint, r.Extensions = nil, nil, nil, map[string]string{ExtPoolRef: "p"}
		})
		if !reflect.DeepEqual(p.Entrypoint, DefaultEntrypoint) || p.Image != nil {
			t.Fatalf("%+v", p)
		}
		p.Entrypoint[0] = "changed"
		if DefaultEntrypoint[0] != "tail" {
			t.Fatal("默认入口被调用方改掉了：返回的必须是副本")
		}
	})

	run("创建：ID 互不相同", func(t *testing.T, e *env) {
		seen := map[string]bool{}
		for i := 0; i < 300; i++ {
			id := e.create(t).ID
			if seen[id] {
				t.Fatalf("重复的 ID %s", id)
			}
			seen[id] = true
		}
	})

	run("读取：不存在是 404；返回的是副本", func(t *testing.T, e *env) {
		_, err := e.svc.Get(e.ctx, "nope")
		isErr(t, err, http.StatusNotFound, CodeNotFound)
		sb := e.create(t, withMeta("a", "1"))
		got := e.get(t, sb.ID)
		got.Metadata["a"] = "changed"
		got.Entrypoint[0] = "changed"
		got.Status.State = StateFailed
		got.ExpiresAt = nil
		again := e.get(t, sb.ID)
		if again.Metadata["a"] != "1" || again.Entrypoint[0] != "python" || again.Status.State != StatePending || again.ExpiresAt == nil {
			t.Fatalf("调用方的修改漏进了 Service: %+v", again)
		}
		sb.Metadata["a"] = "changed"
		if e.get(t, sb.ID).Metadata["a"] != "1" {
			t.Fatal("Create 返回的也必须是副本")
		}
	})

	run("列表：按创建先后，分页，总数", func(t *testing.T, e *env) {
		var want []string
		for i := 0; i < 7; i++ { // 时钟没动：时间戳全相同，顺序只能靠创建顺序
			want = append(want, e.create(t).ID)
		}
		page := func(p, size int) ([]string, int) {
			items, total, err := e.svc.List(e.ctx, ListQuery{Page: p, PageSize: size})
			if err != nil {
				t.Fatal(err)
			}
			if items == nil {
				t.Fatal("没有结果也要是空切片而不是 nil——JSON 里是 [] 而不是 null")
			}
			return ids(items), total
		}
		if got, total := page(1, 3); !reflect.DeepEqual(got, want[0:3]) || total != 7 {
			t.Fatal(got, total)
		}
		if got, _ := page(2, 3); !reflect.DeepEqual(got, want[3:6]) {
			t.Fatal(got)
		}
		if got, _ := page(3, 3); !reflect.DeepEqual(got, want[6:7]) {
			t.Fatal(got)
		}
		if got, total := page(4, 3); len(got) != 0 || total != 7 {
			t.Fatal(got, total)
		}
		if got, _ := page(1, 200); !reflect.DeepEqual(got, want) {
			t.Fatal(got)
		}
		if got, total := page(999_999_999, 200); len(got) != 0 || total != 7 {
			t.Fatal("很大的页码不能溢出", got, total)
		}
		// 新创建的追加在最后：已经翻过的页不会因此变化
		extra := e.create(t).ID
		if got, _ := page(1, 3); !reflect.DeepEqual(got, want[0:3]) {
			t.Fatal(got)
		}
		if got, _ := page(3, 3); !reflect.DeepEqual(got, []string{want[6], extra}) {
			t.Fatal(got)
		}
		items, _, _ := e.svc.List(e.ctx, ListQuery{Page: 1, PageSize: 1})
		items[0].Metadata = map[string]string{"x": "y"}
		if again, _, _ := e.svc.List(e.ctx, ListQuery{Page: 1, PageSize: 1}); again[0].Metadata["x"] != "" {
			t.Fatal("列表返回的也必须是副本")
		}
	})

	run("列表：空表", func(t *testing.T, e *env) {
		items, total, err := e.svc.List(e.ctx, ListQuery{Page: 1, PageSize: 20})
		if err != nil || items == nil || len(items) != 0 || total != 0 {
			t.Fatal(items, total, err)
		}
	})

	run("列表：按状态过滤（多个是或，不分大小写）", func(t *testing.T, e *env) {
		a := e.create(t)
		b := e.running(t)
		c := e.running(t)
		if err := e.svc.Delete(e.ctx, c.ID); err != nil {
			t.Fatal(err)
		}
		list := func(states ...string) []string {
			items, _, err := e.svc.List(e.ctx, ListQuery{States: states, Page: 1, PageSize: 50})
			if err != nil {
				t.Fatal(err)
			}
			return ids(items)
		}
		if got := list("Pending"); !reflect.DeepEqual(got, []string{a.ID}) {
			t.Fatal(got)
		}
		if got := list("running"); !reflect.DeepEqual(got, []string{b.ID}) {
			t.Fatal("状态名不分大小写", got)
		}
		if got := list("PENDING", "Stopping"); !reflect.DeepEqual(got, []string{a.ID, c.ID}) {
			t.Fatal(got)
		}
		if got := list("Hibernating"); len(got) != 0 {
			t.Fatal("不认识的状态：没有匹配，不是错误", got)
		}
		if got := list(); len(got) != 3 {
			t.Fatal(got)
		}
		if _, total, _ := e.svc.List(e.ctx, ListQuery{States: []string{"Running"}, Page: 1, PageSize: 1}); total != 1 {
			t.Fatal("total 是过滤之后的总数", total)
		}
	})

	run("列表：按 metadata 过滤（全部相等才算）", func(t *testing.T, e *env) {
		a := e.create(t, withMeta("project", "apollo", "team", "ml"))
		b := e.create(t, withMeta("project", "apollo", "team", "infra"))
		c := e.create(t, withMeta("project", "gemini"))
		e.create(t) // 默认只有 project=apollo（valid() 里的）——下面要排除它
		d := e.create(t, func(r *CreateRequest) { r.Metadata = nil })
		list := func(kv map[string]string) []string {
			items, _, _ := e.svc.List(e.ctx, ListQuery{Metadata: kv, Page: 1, PageSize: 50})
			return ids(items)
		}
		if got := list(map[string]string{"team": "ml"}); !reflect.DeepEqual(got, []string{a.ID}) {
			t.Fatal(got)
		}
		if got := list(map[string]string{"project": "apollo", "team": "infra"}); !reflect.DeepEqual(got, []string{b.ID}) {
			t.Fatal(got)
		}
		if got := list(map[string]string{"project": "apollo", "team": "none"}); len(got) != 0 {
			t.Fatal(got)
		}
		if got := list(map[string]string{"project": "gemini"}); !reflect.DeepEqual(got, []string{c.ID}) {
			t.Fatal(got)
		}
		if got := list(map[string]string{"team": ""}); len(got) != 0 {
			t.Fatal("键不存在不等于值为空", got)
		}
		if got := list(nil); len(got) != 5 {
			t.Fatal(got)
		}
		_ = d
		// 状态 + metadata 是"与"
		e.drv.Settle(a.ID)
		items, _, _ := e.svc.List(e.ctx, ListQuery{States: []string{"Running"}, Metadata: map[string]string{"project": "apollo"}, Page: 1, PageSize: 50})
		if got := ids(items); !reflect.DeepEqual(got, []string{a.ID}) {
			t.Fatal(got)
		}
	})

	run("删除：先 Stopping，清理完才 404；幂等", func(t *testing.T, e *env) {
		sb := e.running(t)
		if err := e.svc.Delete(e.ctx, sb.ID); err != nil {
			t.Fatal(err)
		}
		got := e.get(t, sb.ID)
		if got.Status.State != StateStopping || got.Status.Reason != "user_delete" || got.Status.LastTransitionAt == nil {
			t.Fatalf("%+v", got.Status)
		}
		e.clock.Advance(time.Minute)
		if err := e.svc.Delete(e.ctx, sb.ID); err != nil { // 再删一次：幂等
			t.Fatal(err)
		}
		if again := e.get(t, sb.ID); !again.Status.LastTransitionAt.Equal(*got.Status.LastTransitionAt) {
			t.Fatal("重复删除不该重置状态的迁移时间")
		}
		if items, _, _ := e.svc.List(e.ctx, ListQuery{Page: 1, PageSize: 10}); len(items) != 1 {
			t.Fatal("Stopping 的沙箱在列表里仍然可见")
		}
		if err := e.drv.Finish(sb.ID); err != nil {
			t.Fatal(err)
		}
		_, err := e.svc.Get(e.ctx, sb.ID)
		isErr(t, err, 404, CodeNotFound)
		isErr(t, e.svc.Delete(e.ctx, sb.ID), 404, CodeNotFound)
		if items, total, _ := e.svc.List(e.ctx, ListQuery{Page: 1, PageSize: 10}); len(items) != 0 || total != 0 {
			t.Fatal(items)
		}
		isErr(t, e.svc.Delete(e.ctx, "never-existed"), 404, CodeNotFound)
	})

	run("删除：Pending 和 Failed 的沙箱也能删", func(t *testing.T, e *env) {
		p := e.create(t)
		if err := e.svc.Delete(e.ctx, p.ID); err != nil {
			t.Fatal(err)
		}
		f := e.create(t)
		if err := e.drv.Fail(f.ID, "provision_timeout", "no capacity"); err != nil {
			t.Fatal(err)
		}
		if got := e.get(t, f.ID); got.Status.State != StateFailed || got.Status.Reason != "provision_timeout" || got.Status.Message != "no capacity" {
			t.Fatalf("%+v", got.Status)
		}
		if err := e.svc.Delete(e.ctx, f.ID); err != nil {
			t.Fatal(err)
		}
		if e.state(t, p.ID) != StateStopping || e.state(t, f.ID) != StateStopping {
			t.Fatal("两个都该在 Stopping")
		}
	})

	run("外部事件遵守状态机", func(t *testing.T, e *env) {
		sb := e.create(t)
		isErr(t, e.drv.Finish(sb.ID), 409, CodeInvalidState) // 不能跳过 Stopping
		if err := e.drv.Settle(sb.ID); err != nil {
			t.Fatal(err)
		}
		isErr(t, e.drv.Settle(sb.ID), 409, CodeInvalidState) // 已经是 Running
		e.svc.Delete(e.ctx, sb.ID)
		isErr(t, e.drv.Settle(sb.ID), 409, CodeInvalidState) // 已经在删了，不能"复活"
		isErr(t, e.drv.Fail(sb.ID, "x", "y"), 409, CodeInvalidState)
		if e.state(t, sb.ID) != StateStopping {
			t.Fatal("非法迁移不能改变状态")
		}
		e.drv.Finish(sb.ID)
		isErr(t, e.drv.Settle(sb.ID), 404, CodeNotFound)
		isErr(t, e.drv.Finish(sb.ID), 404, CodeNotFound)
		isErr(t, e.drv.Fail(sb.ID, "x", "y"), 404, CodeNotFound)
	})

	run("metadata：merge patch 的每条规则", func(t *testing.T, e *env) {
		sb := e.running(t, withMeta("keep", "1", "change", "old", "drop", "x"))
		got, err := e.svc.PatchMetadata(e.ctx, sb.ID, map[string]*string{"change": ptr("new"), "drop": nil, "add": ptr("v"), "ghost": nil})
		if err != nil {
			t.Fatal(err)
		}
		want := map[string]string{"keep": "1", "change": "new", "add": "v"}
		if !reflect.DeepEqual(got.Metadata, want) {
			t.Fatalf("%v", got.Metadata)
		}
		if !reflect.DeepEqual(e.get(t, sb.ID).Metadata, want) {
			t.Fatal("没有持久化")
		}
		// 空补丁：不变
		got, err = e.svc.PatchMetadata(e.ctx, sb.ID, map[string]*string{})
		if err != nil || !reflect.DeepEqual(got.Metadata, want) {
			t.Fatal(got, err)
		}
		// 值为空串是值，不是删除
		got, _ = e.svc.PatchMetadata(e.ctx, sb.ID, map[string]*string{"keep": ptr("")})
		if v, ok := got.Metadata["keep"]; !ok || v != "" {
			t.Fatalf("%v", got.Metadata)
		}
		// 全删光
		got, _ = e.svc.PatchMetadata(e.ctx, sb.ID, map[string]*string{"keep": nil, "change": nil, "add": nil})
		if len(got.Metadata) != 0 {
			t.Fatalf("%v", got.Metadata)
		}
		// 补丁的 map 之后被调用方改动，不影响已存的
		p := map[string]*string{"k": ptr("v1")}
		e.svc.PatchMetadata(e.ctx, sb.ID, p)
		*p["k"] = "v2"
		if e.get(t, sb.ID).Metadata["k"] != "v1" {
			t.Fatal("补丁里的指针漏进了存储")
		}
		// 合并之后超过 64 个键
		big := map[string]*string{}
		for i := 0; i < 64; i++ {
			big[fmt.Sprintf("k%d", i)] = ptr("v")
		}
		_, err = e.svc.PatchMetadata(e.ctx, sb.ID, big) // 已有 k，64 个新的 = 65
		isErr(t, err, 400, CodeInvalidMetadata)
		if _, ok := e.get(t, sb.ID).Metadata["k0"]; ok {
			t.Fatal("失败的补丁不能留下一半")
		}
	})

	run("metadata：只对活着的沙箱；不存在是 404", func(t *testing.T, e *env) {
		_, err := e.svc.PatchMetadata(e.ctx, "nope", map[string]*string{"a": ptr("1")})
		isErr(t, err, 404, CodeNotFound)
		stopping := e.running(t)
		e.svc.Delete(e.ctx, stopping.ID)
		_, err = e.svc.PatchMetadata(e.ctx, stopping.ID, map[string]*string{"a": ptr("1")})
		isErr(t, err, 409, CodeInvalidState)
		failed := e.create(t)
		e.drv.Fail(failed.ID, "x", "y")
		_, err = e.svc.PatchMetadata(e.ctx, failed.ID, map[string]*string{"a": ptr("1")})
		isErr(t, err, 409, CodeInvalidState)
		pending := e.create(t)
		if _, err := e.svc.PatchMetadata(e.ctx, pending.ID, map[string]*string{"a": ptr("1")}); err != nil {
			t.Fatal("Pending 的沙箱是活着的:", err)
		}
	})

	run("续期：绝对时间，可延长也可缩短", func(t *testing.T, e *env) {
		sb := e.running(t, func(r *CreateRequest) { r.Timeout = ptr(3600) })
		now := e.clock.Now()
		longer := now.Add(5 * time.Hour)
		got, err := e.svc.Renew(e.ctx, sb.ID, longer)
		if err != nil || !got.Equal(longer) || !e.get(t, sb.ID).ExpiresAt.Equal(longer) {
			t.Fatal(got, err)
		}
		shorter := now.Add(2 * time.Minute)
		got, err = e.svc.Renew(e.ctx, sb.ID, shorter)
		if err != nil || !got.Equal(shorter) || !e.get(t, sb.ID).ExpiresAt.Equal(shorter) {
			t.Fatal("续期可以缩短:", got, err)
		}
		got, _ = e.svc.Renew(e.ctx, sb.ID, shorter) // 相同的值：幂等
		if !got.Equal(shorter) {
			t.Fatal(got)
		}
		cst := time.FixedZone("CST", 8*3600)
		got, _ = e.svc.Renew(e.ctx, sb.ID, longer.In(cst))
		if got.Location() != time.UTC || !e.get(t, sb.ID).ExpiresAt.Equal(longer) || e.get(t, sb.ID).ExpiresAt.Location() != time.UTC {
			t.Fatal("过期时间统一用 UTC", got.Location())
		}
		// 不过期的沙箱也能设置过期时间
		forever := e.running(t, func(r *CreateRequest) { r.Timeout = nil })
		if _, err := e.svc.Renew(e.ctx, forever.ID, now.Add(time.Hour)); err != nil || e.get(t, forever.ID).ExpiresAt == nil {
			t.Fatal(err)
		}
	})

	run("续期：只对活着的沙箱；不存在是 404", func(t *testing.T, e *env) {
		future := e.clock.Now().Add(time.Hour)
		_, err := e.svc.Renew(e.ctx, "nope", future)
		isErr(t, err, 404, CodeNotFound)
		s := e.running(t)
		e.svc.Delete(e.ctx, s.ID)
		before := e.get(t, s.ID).ExpiresAt
		_, err = e.svc.Renew(e.ctx, s.ID, future.Add(time.Hour))
		isErr(t, err, 409, CodeInvalidState)
		if !e.get(t, s.ID).ExpiresAt.Equal(*before) {
			t.Fatal("被拒绝的续期不能改变过期时间")
		}
		f := e.create(t)
		e.drv.Fail(f.ID, "x", "y")
		_, err = e.svc.Renew(e.ctx, f.ID, future)
		isErr(t, err, 409, CodeInvalidState)
	})

	run("过期：到点（含）才算", func(t *testing.T, e *env) {
		sb := e.running(t, func(r *CreateRequest) { r.Timeout = ptr(100) })
		e.clock.Advance(100*time.Second - time.Nanosecond)
		if n := e.drv.Expire(); n != 0 || e.state(t, sb.ID) != StateRunning {
			t.Fatal("还差 1ns")
		}
		e.clock.Advance(time.Nanosecond) // 正好到点
		if n := e.drv.Expire(); n != 1 {
			t.Fatal(n)
		}
		got := e.get(t, sb.ID)
		if got.Status.State != StateStopping || got.Status.Reason != "ttl_expiry" {
			t.Fatalf("%+v", got.Status)
		}
		if n := e.drv.Expire(); n != 0 {
			t.Fatal("已经在 Stopping 的不再算", n)
		}
	})

	run("过期：续期把它救回来；失败的、已在停止的不动", func(t *testing.T, e *env) {
		saved := e.running(t, func(r *CreateRequest) { r.Timeout = ptr(100) })
		doomed := e.running(t, func(r *CreateRequest) { r.Timeout = ptr(100) })
		failed := e.create(t, func(r *CreateRequest) { r.Timeout = ptr(100) })
		e.drv.Fail(failed.ID, "x", "y")
		e.clock.Advance(50 * time.Second)
		if _, err := e.svc.Renew(e.ctx, saved.ID, e.clock.Now().Add(time.Hour)); err != nil {
			t.Fatal(err)
		}
		e.clock.Advance(60 * time.Second)
		if n := e.drv.Expire(); n != 1 {
			t.Fatalf("只有 doomed 到期: %d", n)
		}
		if e.state(t, saved.ID) != StateRunning || e.state(t, doomed.ID) != StateStopping || e.state(t, failed.ID) != StateFailed {
			t.Fatal(e.state(t, saved.ID), e.state(t, doomed.ID), e.state(t, failed.ID))
		}
	})

	run("并发：创建、删除、列表、改 metadata、续期同时进行", func(t *testing.T, e *env) {
		const N = 40
		var wg sync.WaitGroup
		created := make(chan string, N)
		for i := 0; i < N; i++ {
			wg.Add(1)
			go func(i int) {
				defer wg.Done()
				sb, err := e.svc.Create(e.ctx, func() CreateRequest { r := valid(); r.Metadata = map[string]string{"n": fmt.Sprint(i)}; return r }())
				if err != nil {
					t.Error(err)
					return
				}
				created <- sb.ID
				e.drv.Settle(sb.ID)
				e.svc.PatchMetadata(e.ctx, sb.ID, map[string]*string{"x": ptr("y")})
				e.svc.Renew(e.ctx, sb.ID, e.clock.Now().Add(time.Hour))
				e.svc.List(e.ctx, ListQuery{Page: 1, PageSize: 10})
				if i%2 == 0 {
					e.svc.Delete(e.ctx, sb.ID)
					e.drv.Finish(sb.ID)
				}
			}(i)
		}
		wg.Wait()
		close(created)
		seen := map[string]bool{}
		for id := range created {
			if seen[id] {
				t.Fatalf("并发创建出了重复的 ID %s", id)
			}
			seen[id] = true
		}
		_, total, _ := e.svc.List(e.ctx, ListQuery{Page: 1, PageSize: 200})
		if total != N/2 {
			t.Fatalf("剩下 %d，应该是 %d", total, N/2)
		}
	})
}
```

**新建 `server/memory_test.go`**

```go
package server

import (
	"context"
	"testing"
	"time"
)

func newTestMemory(t *testing.T, clk *fakeClock) (Service, driver) {
	m := NewMemory(MemoryOptions{Now: clk.Now})
	return m, m
}

func TestMemoryHonoursTheServiceContract(t *testing.T) { runServiceContract(t, newTestMemory) }

func TestMemoryKeepsTheCreationRequestVerbatimIncludingRegistryAuth(t *testing.T) {
	// Service 的约定是"可能带着 Image.Auth，由 handler 去掉"。内存实现原样保留——
	// handler 的测试要靠这一点来证明它确实把凭据去掉了（否则那个测试什么也没证明）。
	m := NewMemory(MemoryOptions{})
	r := valid()
	r.Image = &ImageSpec{URI: "reg.example.com/app:1", Auth: &ImageAuth{Username: "u", Password: "s3cret"}}
	sb, err := m.Create(context.Background(), r)
	if err != nil {
		t.Fatal(err)
	}
	if sb.Image.Auth == nil || sb.Image.Auth.Password != "s3cret" {
		t.Fatalf("%+v", sb.Image)
	}
	// 调用方改请求或返回值里的凭据，不影响存的
	r.Image.Auth.Password = "changed"
	sb.Image.Auth.Password = "changed"
	got, _ := m.Get(context.Background(), sb.ID)
	if got.Image.Auth.Password != "s3cret" {
		t.Fatal("凭据的指针被共享了")
	}
}

func TestMemoryCopiesEveryRequestFieldOnCreate(t *testing.T) {
	m := NewMemory(MemoryOptions{})
	r := valid()
	r.Platform = &PlatformSpec{OS: "linux", Arch: "amd64"}
	r.Extensions = map[string]string{ExtRenewExtend: "600"}
	sb, _ := m.Create(context.Background(), r)
	r.Metadata["project"] = "changed"
	r.Entrypoint[0] = "changed"
	r.Platform.OS = "windows"
	r.Extensions[ExtRenewExtend] = "1"
	got, _ := m.Get(context.Background(), sb.ID)
	if got.Metadata["project"] != "apollo" || got.Entrypoint[0] != "python" || got.Platform.OS != "linux" || got.Extensions[ExtRenewExtend] != "600" {
		t.Fatalf("创建请求里的 map / 切片 / 指针被存储共享了: %+v", got)
	}
}

func TestMemoryRefusesToOverwriteOnIDCollision(t *testing.T) {
	m := NewMemory(MemoryOptions{NewID: func() string { return "fixed" }})
	first, err := m.Create(context.Background(), valid())
	if err != nil {
		t.Fatal(err)
	}
	_, err = m.Create(context.Background(), valid())
	isErr(t, err, 500, CodeInternal)
	if got, _ := m.Get(context.Background(), first.ID); got == nil || m.Len() != 1 {
		t.Fatal("已有的沙箱不能被覆盖")
	}
}

func TestMemoryTickDrivesTheWholeLifecycle(t *testing.T) {
	clk := newClock()
	m := NewMemory(MemoryOptions{Now: clk.Now})
	ctx := context.Background()
	r := valid()
	r.Timeout = ptr(120)
	sb, _ := m.Create(ctx, r)
	if n := m.Tick(); n != 1 { // Pending → Running
		t.Fatal(n)
	}
	if got, _ := m.Get(ctx, sb.ID); got.Status.State != StateRunning {
		t.Fatal(got.Status)
	}
	if n := m.Tick(); n != 0 {
		t.Fatal("没事发生", n)
	}
	clk.Advance(2 * time.Minute)
	if n := m.Tick(); n != 1 { // 到期 → Stopping
		t.Fatal(n)
	}
	if got, _ := m.Get(ctx, sb.ID); got.Status.State != StateStopping || got.Status.Reason != "ttl_expiry" {
		t.Fatal(got.Status)
	}
	if n := m.Tick(); n != 1 { // Stopping → 没了
		t.Fatal(n)
	}
	if _, err := m.Get(ctx, sb.ID); err == nil || m.Len() != 0 {
		t.Fatal("应该被清理掉了")
	}
	// 用户删除的也一样
	sb2, _ := m.Create(ctx, valid())
	m.Tick()
	m.Delete(ctx, sb2.ID)
	if n := m.Tick(); n != 1 || m.Len() != 0 {
		t.Fatal(n, m.Len())
	}
}

func TestNewUUIDIsAVersion4UUIDAndAValidID(t *testing.T) {
	seen := map[string]bool{}
	for i := 0; i < 1000; i++ {
		id := newUUID()
		if len(id) != 36 || id[8] != '-' || id[13] != '-' || id[18] != '-' || id[23] != '-' || id[14] != '4' || !ValidID(id) {
			t.Fatalf("%q", id)
		}
		if c := id[19]; c != '8' && c != '9' && c != 'a' && c != 'b' {
			t.Fatalf("variant 位不对: %q", id)
		}
		if seen[id] {
			t.Fatal("duplicate", id)
		}
		seen[id] = true
	}
}
```

运行：

```bash
gofmt -l server/; go vet ./server/ && go test -race -count=1 ./server/ 2>&1 | tail -5
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/server	1.107s
```

## 第 5 步：HTTP 层

**路由用 Go 1.22 的 `net/http`**，不引入框架：`mux.HandleFunc("GET /sandboxes/{id}", …)`，取参数用 `r.PathValue("id")`。有三个坑 `ServeMux` 不替你处理，这里补上：

1. **405 和 404 是纯文本。** 客户端要的是统一的 JSON 错误。所以为每条路径再注册一个"任何方法"的兜底（带方法的模式更具体，永远优先）→ 回 JSON 的 405，带 `Allow`；再注册一个 `/` 兜底 → 回 JSON 的 404（`ROUTE_NOT_FOUND`）。
2. **不规范的路径会被 301 重定向。** `//sandboxes`、`/a/../b` 这类路径，`ServeMux` 的默认行为是重定向到清理过的路径。对 `GET` 无所谓，但对 `POST` / `DELETE`，客户端可能把重定向当成"成功"，或者改成 `GET` 再来一次。API 没有理由接受不规范的路径：直接 404。
3. **不可能存在的 ID 就没必要问 Service。** `ValidID` 在 handler 就答 404——在 Kubernetes 实现里省一次 API 调用。测试用一个计数的 Service 钩子证明"一次都没问"。

**请求体的读取（`decode`）** 是安全上最重要的一段：Content-Type 必须是 `application/json`（带 charset 可以，大小写不敏感）→ 大小有上限（默认 1 MiB，超过是 413）→ 顶层必须是对象（`null`、数组、数字、字符串会被 `encoding/json` 悄悄解成零值）→ `DisallowUnknownFields` → 解码之后不能还有内容。`decodeError` 把 `encoding/json` 的错误翻译成固定措辞（"field X has the wrong type"），不回显输入。

**中间件**：

- *请求 ID*：客户端给的、长得合规的就沿用（跨系统追踪），否则自己生成。不合规的（过长、含空格或非 ASCII）一律丢掉——它会被写进响应头和日志，不能让客户端控制里面的内容。
- *panic 恢复*：记日志（含堆栈）、回通用的 500。注意 `http.ErrAbortHandler` 必须原样重新抛出——它是 `net/http` 约定的"安静地中止这个连接"，吃掉它客户端会收到一个看起来完整的响应。
- *访问日志*：记方法、**路由模式**（`GET /sandboxes/{id}`，不是实际路径）、状态码、耗时。不记查询串——过滤条件里可能有敏感内容。

**`writeJSON` 先序列化再写**：序列化失败还来得及回 500，而不是留下一个写了一半的 200。所有响应带 `Cache-Control: no-store`——沙箱状态是实时的，中间的缓存不该替它回答。

**`endpoint` 接口**：根据路由模式拼出访问地址，必须和 ingress 的解析方式配套（O.22）：`header` 模式返回 ingress 的地址加一个 `OpenSandbox-Ingress-To: <id>-<port>` 头；`uri` 模式 `<地址>/<id>/<port>`；`wildcard` 模式 `<id>-<port>.<域名>`。沙箱不是 Running 就 409。两个查询参数 `expires`（签名地址）和 `use_server_proxy` 先**明确回 501**，留给 O.30——**不能返回一个没签名的地址**：调用方要的是受保护的地址，拿到不受保护的会以为自己安全。

测试 `TestEndpointsInEveryRouteModeAreRoutableByIngress` 把三种模式生成的 `Endpoint` 都当成客户端会做的那样变成一个请求，交给 ingress 的 `RouteOf` 解析，验证拿回来的沙箱 ID 和端口一致。

**新建 `server/handler.go`**

```go
package server

import (
	"bytes"
	"context"
	"crypto/rand"
	"encoding/hex"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"log/slog"
	"mime"
	"net/http"
	"runtime/debug"
	"strconv"
	"strings"
	"time"
)

// RouteMode 决定 Endpoint 响应里怎么写"访问地址"——必须和 ingress 的解析方式配套（O.22）。
type RouteMode string

const (
	// RouteWildcard：<id>-<port>.<域名>，靠泛域名解析。ingress 从 Host 读。
	RouteWildcard RouteMode = "wildcard"
	// RouteURI：<地址>/<id>/<port>。没有泛域名时用，ingress 的 uri 模式。
	RouteURI RouteMode = "uri"
	// RouteHeader：地址不变，目标放在 OpenSandbox-Ingress-To 头里。适合前面有 L7 网关的环境。
	RouteHeader RouteMode = "header"
)

// HeaderIngressTo 是 header 模式下带目标的请求头；与 ingress.HeaderIngressTo 必须一致（测试里对照）。
const HeaderIngressTo = "OpenSandbox-Ingress-To"

// Options 配置 handler。
type Options struct {
	Limits Limits
	// Endpoint 配置访问地址的生成。Address 是 ingress 对外的地址（不带 scheme）：
	// wildcard 模式下是泛域名的基础部分（sandbox.example.com 或 *.sandbox.example.com），其它模式是 host[:port]。
	RouteMode RouteMode
	Address   string
	// MaxBodyBytes 限制请求体大小，默认 1 MiB。
	MaxBodyBytes int64
	Now          func() time.Time
	Logger       *slog.Logger
}

// Handler 是生命周期 API。
type Handler struct {
	svc Service
	opt Options
	mux *http.ServeMux
}

// NewHandler 创建 handler。Address / RouteMode 不合法返回错误——配错了就别起来。
func NewHandler(svc Service, opt Options) (http.Handler, error) {
	if svc == nil {
		return nil, errors.New("server: nil Service")
	}
	if opt.RouteMode == "" {
		opt.RouteMode = RouteHeader
	}
	switch opt.RouteMode {
	case RouteWildcard, RouteURI, RouteHeader:
	default:
		return nil, fmt.Errorf("server: unknown route mode %q", opt.RouteMode)
	}
	opt.Address = strings.TrimSuffix(strings.TrimPrefix(opt.Address, "*."), "/")
	if opt.Address == "" || strings.ContainsAny(opt.Address, " \t\r\n/?#") {
		return nil, fmt.Errorf("server: invalid endpoint address %q (want host[:port], no scheme or path)", opt.Address)
	}
	if opt.MaxBodyBytes <= 0 {
		opt.MaxBodyBytes = 1 << 20
	}
	if opt.Now == nil {
		opt.Now = time.Now
	}
	if opt.Logger == nil {
		opt.Logger = slog.New(slog.NewTextHandler(io.Discard, nil))
	}
	h := &Handler{svc: svc, opt: opt, mux: http.NewServeMux()}
	h.routes()
	return h.chain(), nil
}

func (h *Handler) routes() {
	m := h.mux
	m.HandleFunc("GET /health", func(w http.ResponseWriter, r *http.Request) {
		h.writeJSON(w, r, http.StatusOK, map[string]string{"status": "healthy"})
	})
	m.HandleFunc("POST /sandboxes", h.create)
	m.HandleFunc("GET /sandboxes", h.list)
	m.HandleFunc("GET /sandboxes/{id}", h.get)
	m.HandleFunc("DELETE /sandboxes/{id}", h.delete)
	m.HandleFunc("PATCH /sandboxes/{id}/metadata", h.patchMetadata)
	m.HandleFunc("POST /sandboxes/{id}/renew-expiration", h.renew)
	m.HandleFunc("GET /sandboxes/{id}/endpoints/{port}", h.endpoint)

	// 路径对、方法错：Go 的 mux 会自己回 405，但是是纯文本。客户端要的是统一的 JSON 错误，
	// 所以为每条路径再注册一个"任何方法"的兜底（带方法的模式更具体，永远优先）。
	m.HandleFunc("/health", methodNotAllowed("GET"))
	m.HandleFunc("/sandboxes", methodNotAllowed("GET, POST"))
	m.HandleFunc("/sandboxes/{id}", methodNotAllowed("DELETE, GET"))
	m.HandleFunc("/sandboxes/{id}/metadata", methodNotAllowed("PATCH"))
	m.HandleFunc("/sandboxes/{id}/renew-expiration", methodNotAllowed("POST"))
	m.HandleFunc("/sandboxes/{id}/endpoints/{port}", methodNotAllowed("GET"))
	// 其它路径：同样是 JSON 的 404，并且用不同的 code，让客户端分得清"没有这个沙箱"和"没有这个接口"。
	m.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		h.writeErr(w, r, errf(http.StatusNotFound, CodeRouteNotFound, "no such route"))
	})
}

func methodNotAllowed(allow string) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		e := errf(http.StatusMethodNotAllowed, CodeMethodNotAllowed, "method %s is not allowed here", r.Method)
		e.Allow = allow
		(*Handler)(nil).writeErr(w, r, e)
	}
}

// ---- 中间件：恢复 panic、请求 ID、访问日志 ----

type ctxKey struct{}

// RequestID 取出请求的 ID（没有则空）。
func RequestID(r *http.Request) string {
	id, _ := r.Context().Value(ctxKey{}).(string)
	return id
}

func validRequestID(s string) bool {
	if s == "" || len(s) > 128 {
		return false
	}
	for _, c := range s {
		ok := (c >= 'a' && c <= 'z') || (c >= 'A' && c <= 'Z') || (c >= '0' && c <= '9') || c == '-' || c == '_' || c == '.' || c == ':'
		if !ok {
			return false
		}
	}
	return true
}

func newRequestID() string {
	var b [8]byte
	_, _ = rand.Read(b[:])
	return hex.EncodeToString(b[:])
}

type recorder struct {
	http.ResponseWriter
	status int
	wrote  bool
}

func (r *recorder) WriteHeader(code int) {
	if !r.wrote {
		r.status, r.wrote = code, true
	}
	r.ResponseWriter.WriteHeader(code)
}

func (r *recorder) Write(b []byte) (int, error) {
	if !r.wrote {
		r.status, r.wrote = http.StatusOK, true
	}
	return r.ResponseWriter.Write(b)
}

func (h *Handler) chain() http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		// 请求 ID：客户端给的、长得合规的就沿用（跨系统追踪），否则自己生成。
		// 不合规的（过长、含换行或空格）一律丢掉：它会被写进响应头和日志，不能让客户端控制里面的内容。
		id := r.Header.Get("X-Request-ID")
		if !validRequestID(id) {
			id = newRequestID()
		}
		w.Header().Set("X-Request-ID", id)
		r = r.WithContext(contextWithID(r, id))
		rec := &recorder{ResponseWriter: w, status: http.StatusOK}
		start := time.Now()
		defer func() {
			if p := recover(); p != nil {
				if p == http.ErrAbortHandler {
					panic(p)
				}
				h.opt.Logger.Error("server: handler panic", "request_id", id, "panic", fmt.Sprint(p), "stack", string(debug.Stack()))
				if !rec.wrote { // 已经写了一半的响应没法再改状态码
					h.writeErr(rec, r, errf(http.StatusInternalServerError, CodeInternal, "internal error"))
				}
			}
			h.opt.Logger.Info("server: request", "request_id", id, "method", r.Method, "route", r.Pattern, "status", rec.status, "duration", time.Since(start))
		}()
		// 路径里有 //、/./、/../ 的请求：ServeMux 会回一个 301 重定向到"清理过的"路径。
		// 对 GET 无所谓，但对 POST / DELETE 来说客户端可能把重定向当成"成功"或者改成 GET 再来一次。
		// API 没有理由接受不规范的路径，直接说 404。
		if !cleanPath(r.URL.Path) {
			h.writeErr(rec, r, errf(http.StatusNotFound, CodeRouteNotFound, "no such route"))
			return
		}
		h.mux.ServeHTTP(rec, r)
	})
}

// cleanPath：路径是不是已经是规范形式（没有空段、. 和 ..；结尾的 / 允许）。
func cleanPath(p string) bool {
	if p == "" || p[0] != '/' {
		return p == "*" || p == "" // OPTIONS * 之类，交给 mux
	}
	body := strings.TrimSuffix(p, "/")
	if body == "" {
		return true
	}
	for _, seg := range strings.Split(body[1:], "/") {
		if seg == "" || seg == "." || seg == ".." {
			return false
		}
	}
	return true
}

// ---- 响应 ----

func (h *Handler) writeJSON(w http.ResponseWriter, r *http.Request, status int, v any) {
	// 先序列化再写：序列化失败还来得及回 500，而不是留下一个写了一半的 200。
	body, err := json.Marshal(v)
	if err != nil {
		h.writeErr(w, r, fmt.Errorf("encode response: %w", err))
		return
	}
	w.Header().Set("Content-Type", "application/json")
	w.Header().Set("Cache-Control", "no-store") // 沙箱状态是实时的，中间的缓存不该替它回答
	w.WriteHeader(status)
	_, _ = w.Write(append(body, '\n'))
}

// writeErr 把错误翻译成响应。h 可以是 nil（405 兜底用，不需要日志）。
func (h *Handler) writeErr(w http.ResponseWriter, r *http.Request, err error) {
	e, ok := asError(err)
	if !ok {
		// 不是我们自己造的错误：里面可能有文件路径、地址、堆栈……全都不该发给客户端。
		// 只发一个请求 ID，运维凭它去日志里找。
		if h != nil {
			h.opt.Logger.Error("server: internal error", "request_id", RequestID(r), "err", err.Error())
		}
		e = errf(http.StatusInternalServerError, CodeInternal, "internal error (request id %s)", RequestID(r))
	}
	if e.Allow != "" {
		w.Header().Set("Allow", e.Allow)
	}
	if ra := retryAfterHeader(e); ra != "" {
		w.Header().Set("Retry-After", ra)
	}
	body, _ := json.Marshal(ErrorResponse{Code: e.Code, Message: e.Message})
	w.Header().Set("Content-Type", "application/json")
	w.Header().Set("Cache-Control", "no-store")
	w.WriteHeader(e.Status)
	_, _ = w.Write(append(body, '\n'))
}

// wire 把内部的 Sandbox 变成可以发给客户端的样子：去掉镜像仓库凭据。
func wire(sb *Sandbox) Sandbox {
	out := *sb
	if sb.Image != nil {
		img := *sb.Image
		img.Auth = nil
		out.Image = &img
	}
	return out
}

// ---- 请求体 ----

// decode 严格地读一个 JSON 对象：Content-Type 对、大小有上限、没有未知字段、没有多余内容。
//
// 严格不是洁癖。{"timout": 3600} 如果被悄悄忽略，创建出来的是一个永远不会过期的沙箱，
// 而用户以为自己设了一小时。
func (h *Handler) decode(w http.ResponseWriter, r *http.Request, dst any) error {
	if ct := r.Header.Get("Content-Type"); ct != "" {
		mt, _, err := mime.ParseMediaType(ct)
		if err != nil || mt != "application/json" {
			return errf(http.StatusUnsupportedMediaType, CodeUnsupportedMedia, "Content-Type must be application/json")
		}
	} else {
		return errf(http.StatusUnsupportedMediaType, CodeUnsupportedMedia, "Content-Type must be application/json")
	}
	raw, err := io.ReadAll(http.MaxBytesReader(w, r.Body, h.opt.MaxBodyBytes))
	if err != nil {
		var mbe *http.MaxBytesError
		if errors.As(err, &mbe) {
			return errf(http.StatusRequestEntityTooLarge, CodeTooLarge, "request body is larger than %d bytes", mbe.Limit)
		}
		return BadRequest(CodeInvalidRequest, "could not read the request body")
	}
	// 顶层必须是对象。null、数组、数字、字符串都不是：它们会被 encoding/json 悄悄解成"零值"。
	if t := bytes.TrimLeft(raw, " \t\r\n"); len(t) == 0 || t[0] != '{' {
		return BadRequest(CodeInvalidRequest, "request body must be a JSON object")
	}
	dec := json.NewDecoder(bytes.NewReader(raw))
	dec.DisallowUnknownFields()
	if err := dec.Decode(dst); err != nil {
		return decodeError(err)
	}
	if _, err := dec.Token(); err != io.EOF {
		return BadRequest(CodeInvalidRequest, "request body has trailing data after the JSON object")
	}
	return nil
}

// decodeError 把 encoding/json 的错误翻译成稳定、不回显输入内容的消息。
// 请求体里可能有镜像仓库密码和环境变量：错误信息不能把它们原样带回去。
func decodeError(err error) *Error {
	var syn *json.SyntaxError
	var typ *json.UnmarshalTypeError
	switch {
	case errors.As(err, &syn):
		return BadRequest(CodeInvalidRequest, "malformed JSON at byte %d", syn.Offset)
	case errors.As(err, &typ):
		field := typ.Field
		if field == "" {
			field = "(root)"
		}
		return BadRequest(CodeInvalidRequest, "field %q has the wrong type: expected %s", field, typ.Type.String())
	case errors.Is(err, io.ErrUnexpectedEOF):
		return BadRequest(CodeInvalidRequest, "malformed JSON: unexpected end of input")
	}
	if s := err.Error(); strings.HasPrefix(s, "json: unknown field ") {
		return BadRequest(CodeInvalidRequest, "unknown field %s", strings.TrimPrefix(s, "json: unknown field "))
	}
	return BadRequest(CodeInvalidRequest, "invalid request body")
}

// ---- 路由处理 ----

func (h *Handler) create(w http.ResponseWriter, r *http.Request) {
	var req CreateRequest
	if err := h.decode(w, r, &req); err != nil {
		h.writeErr(w, r, err)
		return
	}
	if err := ValidateCreate(&req, h.opt.Limits); err != nil {
		h.writeErr(w, r, err)
		return
	}
	sb, err := h.svc.Create(r.Context(), req)
	if err != nil {
		h.writeErr(w, r, err)
		return
	}
	w.Header().Set("Location", "/sandboxes/"+sb.ID)
	h.writeJSON(w, r, http.StatusAccepted, CreateResponse{
		ID: sb.ID, Status: sb.Status, Metadata: sb.Metadata, Extensions: sb.Extensions,
		Platform: sb.Platform, ExpiresAt: sb.ExpiresAt, CreatedAt: sb.CreatedAt, Entrypoint: sb.Entrypoint,
	})
}

func (h *Handler) list(w http.ResponseWriter, r *http.Request) {
	q, err := ParseListQuery(r.URL.Query())
	if err != nil {
		h.writeErr(w, r, err)
		return
	}
	items, total, err := h.svc.List(r.Context(), q)
	if err != nil {
		h.writeErr(w, r, err)
		return
	}
	resp := ListResponse{Items: make([]Sandbox, 0, len(items))}
	for i := range items {
		resp.Items = append(resp.Items, wire(&items[i]))
	}
	pages := (total + q.PageSize - 1) / q.PageSize
	resp.Pagination = Pagination{Page: q.Page, PageSize: q.PageSize, TotalItems: total, TotalPages: pages, HasNextPage: q.Page < pages}
	h.writeJSON(w, r, http.StatusOK, resp)
}

// sandboxID 取路径里的沙箱 ID。不可能存在的 ID 直接 404，不去问 Service。
func (h *Handler) sandboxID(w http.ResponseWriter, r *http.Request) (string, bool) {
	id := r.PathValue("id")
	if !ValidID(id) {
		h.writeErr(w, r, NotFound(truncate(id, 64)))
		return "", false
	}
	return id, true
}

func truncate(s string, n int) string {
	if len(s) <= n {
		return s
	}
	return s[:n] + "…"
}

func (h *Handler) get(w http.ResponseWriter, r *http.Request) {
	id, ok := h.sandboxID(w, r)
	if !ok {
		return
	}
	sb, err := h.svc.Get(r.Context(), id)
	if err != nil {
		h.writeErr(w, r, err)
		return
	}
	h.writeJSON(w, r, http.StatusOK, wire(sb))
}

func (h *Handler) delete(w http.ResponseWriter, r *http.Request) {
	id, ok := h.sandboxID(w, r)
	if !ok {
		return
	}
	if err := h.svc.Delete(r.Context(), id); err != nil {
		h.writeErr(w, r, err)
		return
	}
	w.WriteHeader(http.StatusNoContent)
}

func (h *Handler) patchMetadata(w http.ResponseWriter, r *http.Request) {
	id, ok := h.sandboxID(w, r)
	if !ok {
		return
	}
	var patch map[string]*string
	if err := h.decode(w, r, &patch); err != nil {
		h.writeErr(w, r, err)
		return
	}
	if err := ValidateMetadataPatch(patch); err != nil {
		h.writeErr(w, r, err)
		return
	}
	sb, err := h.svc.PatchMetadata(r.Context(), id, patch)
	if err != nil {
		h.writeErr(w, r, err)
		return
	}
	h.writeJSON(w, r, http.StatusOK, wire(sb))
}

func (h *Handler) renew(w http.ResponseWriter, r *http.Request) {
	id, ok := h.sandboxID(w, r)
	if !ok {
		return
	}
	var req RenewRequest
	if err := h.decode(w, r, &req); err != nil {
		h.writeErr(w, r, err)
		return
	}
	t, err := ValidateRenew(&req, h.opt.Now())
	if err != nil {
		h.writeErr(w, r, err)
		return
	}
	got, err := h.svc.Renew(r.Context(), id, t)
	if err != nil {
		h.writeErr(w, r, err)
		return
	}
	h.writeJSON(w, r, http.StatusOK, RenewResponse{ExpiresAt: got})
}

func (h *Handler) endpoint(w http.ResponseWriter, r *http.Request) {
	id, ok := h.sandboxID(w, r)
	if !ok {
		return
	}
	port, err := ValidatePort(r.PathValue("port"))
	if err != nil {
		h.writeErr(w, r, err)
		return
	}
	q := r.URL.Query()
	proxy, err := parseBool(q, "use_server_proxy")
	if err != nil {
		h.writeErr(w, r, err)
		return
	}
	expires, hasExpires := q["expires"]
	if hasExpires {
		if len(expires) != 1 || !validExpires(expires[0]) {
			h.writeErr(w, r, BadRequest(CodeInvalidParameter, "expires must be a decimal number of Unix seconds"))
			return
		}
		if proxy {
			h.writeErr(w, r, BadRequest(CodeInvalidParameter, "expires cannot be combined with use_server_proxy=true"))
			return
		}
		// 签名路由由 O.30 实现。现在明确说"不支持"，而不是悄悄返回一个没签名的地址——
		// 调用方要的是受保护的地址，拿到不受保护的会以为自己安全。
		h.writeErr(w, r, errf(http.StatusNotImplemented, CodeNotSupported, "signed endpoints are not supported yet"))
		return
	}
	if proxy {
		h.writeErr(w, r, errf(http.StatusNotImplemented, CodeNotSupported, "server-proxied endpoints are not supported yet"))
		return
	}
	sb, err := h.svc.Get(r.Context(), id)
	if err != nil {
		h.writeErr(w, r, err)
		return
	}
	if sb.Status.State != StateRunning {
		h.writeErr(w, r, Conflict("sandbox is %s: it has no reachable endpoint until it is Running", sb.Status.State))
		return
	}
	h.writeJSON(w, r, http.StatusOK, h.buildEndpoint(id, port))
}

func parseBool(q map[string][]string, name string) (bool, error) {
	v, ok := q[name]
	if !ok {
		return false, nil
	}
	if len(v) == 1 {
		switch v[0] {
		case "true":
			return true, nil
		case "false":
			return false, nil
		}
	}
	return false, BadRequest(CodeInvalidParameter, "%s must be true or false", name)
}

// validExpires：^(0|[1-9][0-9]*)$，最长 20 位（uint64 的十进制位数）。
func validExpires(s string) bool {
	if s == "" || len(s) > 20 || (len(s) > 1 && s[0] == '0') {
		return false
	}
	for i := 0; i < len(s); i++ {
		if s[i] < '0' || s[i] > '9' {
			return false
		}
	}
	return true
}

func (h *Handler) buildEndpoint(id string, port int) Endpoint {
	p := strconv.Itoa(port)
	switch h.opt.RouteMode {
	case RouteWildcard:
		return Endpoint{Endpoint: id + "-" + p + "." + h.opt.Address}
	case RouteURI:
		return Endpoint{Endpoint: h.opt.Address + "/" + id + "/" + p}
	default:
		return Endpoint{Endpoint: h.opt.Address, Headers: map[string]string{HeaderIngressTo: id + "-" + p}}
	}
}

func contextWithID(r *http.Request, id string) context.Context {
	return context.WithValue(r.Context(), ctxKey{}, id)
}
```

**新建 `server/handler_test.go`**

```go
package server

import (
	"bytes"
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"log/slog"
	"net/http"
	"net/http/httptest"
	"reflect"
	"strconv"
	"strings"
	"sync"
	"testing"
	"time"

	"example.com/miniosb/ingress"
)

type syncBuf struct {
	mu sync.Mutex
	b  bytes.Buffer
}

func (s *syncBuf) Write(p []byte) (int, error) { s.mu.Lock(); defer s.mu.Unlock(); return s.b.Write(p) }
func (s *syncBuf) String() string              { s.mu.Lock(); defer s.mu.Unlock(); return s.b.String() }

// hookService 在真实 Service 外面包一层，让测试能注入失败和 panic。
type hookService struct {
	Service
	get    func(string) (*Sandbox, error)
	create func(CreateRequest) (*Sandbox, error)
	list   func() ([]Sandbox, int, error)
}

func (h *hookService) Get(ctx context.Context, id string) (*Sandbox, error) {
	if h.get != nil {
		return h.get(id)
	}
	return h.Service.Get(ctx, id)
}
func (h *hookService) Create(ctx context.Context, r CreateRequest) (*Sandbox, error) {
	if h.create != nil {
		return h.create(r)
	}
	return h.Service.Create(ctx, r)
}
func (h *hookService) List(ctx context.Context, q ListQuery) ([]Sandbox, int, error) {
	if h.list != nil {
		return h.list()
	}
	return h.Service.List(ctx, q)
}

type rig struct {
	t   *testing.T
	mem *Memory
	clk *fakeClock
	srv *httptest.Server
	log *syncBuf
}

func newRig(t *testing.T, mod ...func(*Options)) *rig { return newRigWith(t, nil, mod...) }

func newRigWith(t *testing.T, wrap func(Service) Service, mod ...func(*Options)) *rig {
	t.Helper()
	clk := newClock()
	mem := NewMemory(MemoryOptions{Now: clk.Now})
	lg := &syncBuf{}
	opt := Options{Address: "ingress.example.com:8080", RouteMode: RouteHeader, Now: clk.Now, Logger: slog.New(slog.NewTextHandler(lg, nil))}
	for _, m := range mod {
		m(&opt)
	}
	var svc Service = mem
	if wrap != nil {
		svc = wrap(mem)
	}
	h, err := NewHandler(svc, opt)
	if err != nil {
		t.Fatal(err)
	}
	srv := httptest.NewServer(h)
	t.Cleanup(srv.Close)
	return &rig{t: t, mem: mem, clk: clk, srv: srv, log: lg}
}

// do 发一个请求。hdr 是成对的头；POST / PATCH 缺省带 Content-Type: application/json。
func (g *rig) do(method, path, body string, hdr ...string) (int, http.Header, []byte) {
	g.t.Helper()
	req, err := http.NewRequest(method, g.srv.URL+path, strings.NewReader(body))
	if err != nil {
		g.t.Fatal(err)
	}
	if method == "POST" || method == "PATCH" {
		req.Header.Set("Content-Type", "application/json")
	}
	for i := 0; i+1 < len(hdr); i += 2 {
		if hdr[i+1] == "-" {
			req.Header.Del(hdr[i])
		} else {
			req.Header.Set(hdr[i], hdr[i+1])
		}
	}
	resp, err := g.srv.Client().Do(req)
	if err != nil {
		g.t.Fatal(err)
	}
	defer resp.Body.Close()
	b, _ := io.ReadAll(resp.Body)
	return resp.StatusCode, resp.Header, b
}

func (g *rig) createOK(body string) CreateResponse {
	g.t.Helper()
	st, _, b := g.do("POST", "/sandboxes", body)
	if st != 202 {
		g.t.Fatalf("create: %d %s", st, b)
	}
	var out CreateResponse
	if err := json.Unmarshal(b, &out); err != nil {
		g.t.Fatal(err)
	}
	return out
}

const okBody = `{"image":{"uri":"python:3.11"},"entrypoint":["python","/app/main.py"],"resourceLimits":{"cpu":"500m","memory":"512Mi"},"timeout":3600,"metadata":{"project":"apollo"}}`

func parseErr(t *testing.T, b []byte) ErrorResponse {
	t.Helper()
	dec := json.NewDecoder(bytes.NewReader(b))
	dec.DisallowUnknownFields()
	var e ErrorResponse
	if err := dec.Decode(&e); err != nil || e.Code == "" || e.Message == "" {
		t.Fatalf("不是标准错误体: %s (%v)", b, err)
	}
	return e
}

func TestCreateHappyPathAndTheShapeOfTheResponse(t *testing.T) {
	g := newRig(t)
	st, h, b := g.do("POST", "/sandboxes", okBody)
	if st != 202 {
		t.Fatalf("%d %s", st, b)
	}
	if h.Get("Content-Type") != "application/json" || h.Get("Cache-Control") != "no-store" || h.Get("X-Request-ID") == "" {
		t.Fatalf("%v", h)
	}
	var raw map[string]any
	if err := json.Unmarshal(b, &raw); err != nil {
		t.Fatal(err)
	}
	id, _ := raw["id"].(string)
	if h.Get("Location") != "/sandboxes/"+id || !ValidID(id) {
		t.Fatalf("Location %q id %q", h.Get("Location"), id)
	}
	// 创建的响应不含启动源（image）；字段名是规范里的驼峰
	for _, k := range []string{"id", "status", "createdAt", "entrypoint", "expiresAt", "metadata"} {
		if _, ok := raw[k]; !ok {
			t.Errorf("响应缺少 %s: %s", k, b)
		}
	}
	for _, k := range []string{"image", "updatedAt", "env", "resourceLimits", "snapshotId"} {
		if _, ok := raw[k]; ok {
			t.Errorf("创建的响应不该含 %s", k)
		}
	}
	var resp CreateResponse
	json.Unmarshal(b, &resp)
	now := g.clk.Now()
	if resp.Status.State != StatePending || !resp.CreatedAt.Equal(now) || resp.ExpiresAt == nil || !resp.ExpiresAt.Equal(now.Add(time.Hour)) {
		t.Fatalf("%+v", resp)
	}
	// 完整表示里有 image
	st, _, b = g.do("GET", "/sandboxes/"+id, "")
	var full Sandbox
	json.Unmarshal(b, &full)
	if st != 200 || full.Image == nil || full.Image.URI != "python:3.11" || full.ID != id {
		t.Fatalf("%d %s", st, b)
	}
	// 没有 timeout 的沙箱：响应里没有 expiresAt 这个键
	resp2 := g.createOK(`{"image":{"uri":"x"},"entrypoint":["a"],"resourceLimits":{"cpu":"1"}}`)
	st, _, b = g.do("GET", "/sandboxes/"+resp2.ID, "")
	if strings.Contains(string(b), "expiresAt") || strings.Contains(string(b), "metadata") {
		t.Fatalf("没有就不输出这个键: %s", b)
	}
}

func TestEveryErrorHasTheStandardShape(t *testing.T) {
	g := newRig(t, func(o *Options) { o.MaxBodyBytes = 2048; o.Limits.MaxTimeoutSeconds = 7200 })
	sb := g.createOK(okBody)
	stopping := g.createOK(okBody)
	g.mem.Settle(stopping.ID)
	g.do("DELETE", "/sandboxes/"+stopping.ID, "")
	futureISO := g.clk.Now().Add(time.Hour).Format(time.RFC3339)
	pastISO := g.clk.Now().Add(-time.Hour).Format(time.RFC3339)
	big := `{"metadata":{"a":"` + strings.Repeat("x", 3000) + `"}}`

	cases := []struct {
		name         string
		method, path string
		body         string
		hdr          []string
		status       int
		code         string
	}{
		// 请求体
		{"不是 JSON", "POST", "/sandboxes", `{not json`, nil, 400, CodeInvalidRequest},
		{"空请求体", "POST", "/sandboxes", ``, nil, 400, CodeInvalidRequest},
		{"只有空白", "POST", "/sandboxes", ` `, nil, 400, CodeInvalidRequest},
		{"null", "POST", "/sandboxes", `null`, nil, 400, CodeInvalidRequest},
		{"数组", "POST", "/sandboxes", `[]`, nil, 400, CodeInvalidRequest},
		{"字符串", "POST", "/sandboxes", `"x"`, nil, 400, CodeInvalidRequest},
		{"对象后面还有东西", "POST", "/sandboxes", okBody + ` {}`, nil, 400, CodeInvalidRequest},
		{"对象后面有垃圾", "POST", "/sandboxes", okBody + `x`, nil, 400, CodeInvalidRequest},
		{"截断的 JSON", "POST", "/sandboxes", `{"image":`, nil, 400, CodeInvalidRequest},
		{"未知字段（拼错的 timeout）", "POST", "/sandboxes", `{"image":{"uri":"x"},"entrypoint":["a"],"resourceLimits":{"cpu":"1"},"timout":3600}`, nil, 400, CodeInvalidRequest},
		{"嵌套的未知字段", "POST", "/sandboxes", `{"image":{"uri":"x","tag":"1"},"entrypoint":["a"],"resourceLimits":{"cpu":"1"}}`, nil, 400, CodeInvalidRequest},
		{"上游有但这里没有的字段", "POST", "/sandboxes", `{"snapshotId":"s","entrypoint":["a"],"resourceLimits":{"cpu":"1"}}`, nil, 400, CodeInvalidRequest},
		{"上游有但这里没有的 lifecycle 字段", "POST", "/sandboxes", `{"image":{"uri":"x"},"entrypoint":["a"],"resourceLimits":{"cpu":"1"},"lifecycle":{"idlePolicy":{"idleTimeoutSeconds":60}}}`, nil, 400, CodeInvalidRequest},
		{"timeout 是字符串", "POST", "/sandboxes", `{"image":{"uri":"x"},"entrypoint":["a"],"resourceLimits":{"cpu":"1"},"timeout":"3600"}`, nil, 400, CodeInvalidRequest},
		{"timeout 是小数", "POST", "/sandboxes", `{"image":{"uri":"x"},"entrypoint":["a"],"resourceLimits":{"cpu":"1"},"timeout":3600.5}`, nil, 400, CodeInvalidRequest},
		{"timeout 大到装不进 int", "POST", "/sandboxes", `{"image":{"uri":"x"},"entrypoint":["a"],"resourceLimits":{"cpu":"1"},"timeout":1e30}`, nil, 400, CodeInvalidRequest},
		{"entrypoint 是字符串", "POST", "/sandboxes", `{"image":{"uri":"x"},"entrypoint":"python","resourceLimits":{"cpu":"1"}}`, nil, 400, CodeInvalidRequest},
		{"env 的值是数字", "POST", "/sandboxes", `{"image":{"uri":"x"},"entrypoint":["a"],"resourceLimits":{"cpu":"1"},"env":{"A":1}}`, nil, 400, CodeInvalidRequest},
		{"请求体超过上限", "POST", "/sandboxes", big, nil, 413, CodeTooLarge},
		{"Content-Type 是 text/plain", "POST", "/sandboxes", okBody, []string{"Content-Type", "text/plain"}, 415, CodeUnsupportedMedia},
		{"没有 Content-Type", "POST", "/sandboxes", okBody, []string{"Content-Type", "-"}, 415, CodeUnsupportedMedia},
		{"Content-Type 是 application/jsonx", "POST", "/sandboxes", okBody, []string{"Content-Type", "application/jsonx"}, 415, CodeUnsupportedMedia},
		{"Content-Type 带 charset 是可以的", "POST", "/sandboxes", okBody, []string{"Content-Type", "application/json; charset=utf-8"}, 202, ""},
		{"Content-Type 大小写不敏感", "POST", "/sandboxes", okBody, []string{"Content-Type", "Application/JSON"}, 202, ""},

		// 校验
		{"没有镜像", "POST", "/sandboxes", `{"entrypoint":["a"],"resourceLimits":{"cpu":"1"}}`, nil, 400, CodeInvalidParameter},
		{"没有入口", "POST", "/sandboxes", `{"image":{"uri":"x"},"resourceLimits":{"cpu":"1"}}`, nil, 400, CodeInvalidEntry},
		{"timeout 太小", "POST", "/sandboxes", `{"image":{"uri":"x"},"entrypoint":["a"],"resourceLimits":{"cpu":"1"},"timeout":30}`, nil, 400, CodeInvalidParameter},
		{"timeout 超过配置的上限", "POST", "/sandboxes", `{"image":{"uri":"x"},"entrypoint":["a"],"resourceLimits":{"cpu":"1"},"timeout":7201}`, nil, 400, CodeInvalidParameter},
		{"timeout 正好是上限", "POST", "/sandboxes", `{"image":{"uri":"x"},"entrypoint":["a"],"resourceLimits":{"cpu":"1"},"timeout":7200}`, nil, 202, ""},
		{"metadata 键是保留的", "POST", "/sandboxes", `{"image":{"uri":"x"},"entrypoint":["a"],"resourceLimits":{"cpu":"1"},"metadata":{"opensandbox.io/x":"1"}}`, nil, 400, CodeInvalidMetadata},
		{"env 名是保留的", "POST", "/sandboxes", `{"image":{"uri":"x"},"entrypoint":["a"],"resourceLimits":{"cpu":"1"},"env":{"OPENSANDBOX_X":"1"}}`, nil, 400, CodeInvalidParameter},
		{"extensions 键不认识", "POST", "/sandboxes", `{"image":{"uri":"x"},"entrypoint":["a"],"resourceLimits":{"cpu":"1"},"extensions":{"x":"1"}}`, nil, 400, CodeNotSupported},
		{"续期声明越界", "POST", "/sandboxes", `{"image":{"uri":"x"},"entrypoint":["a"],"resourceLimits":{"cpu":"1"},"lifecycle":{"renewalPolicy":{"extendSeconds":10}}}`, nil, 400, CodeInvalidParameter},

		// 路由
		{"没有这个沙箱", "GET", "/sandboxes/nope", ``, nil, 404, CodeNotFound},
		{"不可能存在的沙箱 ID", "GET", "/sandboxes/UPPER", ``, nil, 404, CodeNotFound},
		{"编码过的 .. 解码后是不规范的路径", "GET", "/sandboxes/..%2Fetc", ``, nil, 404, CodeRouteNotFound},
		{"ID 里藏一个编码过的斜杠（mux 把它当成一个段）", "GET", "/sandboxes/a%2Fb", ``, nil, 404, CodeNotFound},
		{"ID 里有点号", "GET", "/sandboxes/a.b", ``, nil, 404, CodeNotFound},
		{"ID 里有下划线", "GET", "/sandboxes/a_b", ``, nil, 404, CodeNotFound},
		{"超长的 ID", "GET", "/sandboxes/" + strings.Repeat("a", 500), ``, nil, 404, CodeNotFound},
		{"删除不存在的", "DELETE", "/sandboxes/nope", ``, nil, 404, CodeNotFound},
		{"改不存在的 metadata", "PATCH", "/sandboxes/nope/metadata", `{}`, nil, 404, CodeNotFound},
		{"续期不存在的", "POST", "/sandboxes/nope/renew-expiration", `{"expiresAt":"` + futureISO + `"}`, nil, 404, CodeNotFound},
		{"没有这个接口", "GET", "/nothing", ``, nil, 404, CodeRouteNotFound},
		{"根路径", "GET", "/", ``, nil, 404, CodeRouteNotFound},
		{"沙箱下没有这个接口", "GET", "/sandboxes/" + sb.ID + "/nothing", ``, nil, 404, CodeRouteNotFound},
		{"结尾多一个斜杠", "GET", "/sandboxes/", ``, nil, 404, CodeRouteNotFound},
		{"路径里有空段", "GET", "//sandboxes", ``, nil, 404, CodeRouteNotFound},
		{"路径里有 ..", "GET", "/sandboxes/../health", ``, nil, 404, CodeRouteNotFound},
		{"路径里有 . ", "POST", "/sandboxes/./", okBody, nil, 404, CodeRouteNotFound},
		{"方法不对：PUT /sandboxes", "PUT", "/sandboxes", okBody, nil, 405, CodeMethodNotAllowed},
		{"方法不对：POST /sandboxes/{id}", "POST", "/sandboxes/" + sb.ID, `{}`, nil, 405, CodeMethodNotAllowed},
		{"方法不对：GET metadata", "GET", "/sandboxes/" + sb.ID + "/metadata", ``, nil, 405, CodeMethodNotAllowed},
		{"方法不对：DELETE renew", "DELETE", "/sandboxes/" + sb.ID + "/renew-expiration", ``, nil, 405, CodeMethodNotAllowed},
		{"方法不对：POST endpoints", "POST", "/sandboxes/" + sb.ID + "/endpoints/80", `{}`, nil, 405, CodeMethodNotAllowed},
		{"方法不对：POST health", "POST", "/health", `{}`, nil, 405, CodeMethodNotAllowed},

		// metadata 补丁
		{"补丁不是对象", "PATCH", "/sandboxes/" + sb.ID + "/metadata", `[1]`, nil, 400, CodeInvalidRequest},
		{"补丁是 null", "PATCH", "/sandboxes/" + sb.ID + "/metadata", `null`, nil, 400, CodeInvalidRequest},
		{"补丁的值是数字", "PATCH", "/sandboxes/" + sb.ID + "/metadata", `{"a":1}`, nil, 400, CodeInvalidRequest},
		{"补丁改保留键", "PATCH", "/sandboxes/" + sb.ID + "/metadata", `{"opensandbox.io/x":"1"}`, nil, 400, CodeInvalidMetadata},
		{"补丁删保留键", "PATCH", "/sandboxes/" + sb.ID + "/metadata", `{"opensandbox.io/x":null}`, nil, 400, CodeInvalidMetadata},
		{"补丁的值非法", "PATCH", "/sandboxes/" + sb.ID + "/metadata", `{"a":"has space"}`, nil, 400, CodeInvalidMetadata},
		{"改正在停止的沙箱的 metadata", "PATCH", "/sandboxes/" + stopping.ID + "/metadata", `{"a":"1"}`, nil, 409, CodeInvalidState},
		{"补丁语法正确的空对象", "PATCH", "/sandboxes/" + sb.ID + "/metadata", `{}`, nil, 200, ""},

		// 续期
		{"续期缺 expiresAt", "POST", "/sandboxes/" + sb.ID + "/renew-expiration", `{}`, nil, 400, CodeInvalidExpire},
		{"续期 expiresAt 是 null", "POST", "/sandboxes/" + sb.ID + "/renew-expiration", `{"expiresAt":null}`, nil, 400, CodeInvalidExpire},
		{"续期到过去", "POST", "/sandboxes/" + sb.ID + "/renew-expiration", `{"expiresAt":"` + pastISO + `"}`, nil, 400, CodeInvalidExpire},
		{"续期时间格式不对", "POST", "/sandboxes/" + sb.ID + "/renew-expiration", `{"expiresAt":"tomorrow"}`, nil, 400, CodeInvalidRequest},
		{"续期时间是数字", "POST", "/sandboxes/" + sb.ID + "/renew-expiration", `{"expiresAt":1893456000}`, nil, 400, CodeInvalidRequest},
		{"续期多余字段", "POST", "/sandboxes/" + sb.ID + "/renew-expiration", `{"expiresAt":"` + futureISO + `","extra":1}`, nil, 400, CodeInvalidRequest},
		{"续期正在停止的沙箱", "POST", "/sandboxes/" + stopping.ID + "/renew-expiration", `{"expiresAt":"` + futureISO + `"}`, nil, 409, CodeInvalidState},
		{"续期成功", "POST", "/sandboxes/" + sb.ID + "/renew-expiration", `{"expiresAt":"` + futureISO + `"}`, nil, 200, ""},

		// endpoint
		{"端口 0", "GET", "/sandboxes/" + sb.ID + "/endpoints/0", ``, nil, 400, CodeInvalidPort},
		{"端口 65536", "GET", "/sandboxes/" + sb.ID + "/endpoints/65536", ``, nil, 400, CodeInvalidPort},
		{"端口不是数字", "GET", "/sandboxes/" + sb.ID + "/endpoints/http", ``, nil, 400, CodeInvalidPort},
		{"端口有前导零", "GET", "/sandboxes/" + sb.ID + "/endpoints/080", ``, nil, 400, CodeInvalidPort},
		{"端口非法时先报 400 而不是 404", "GET", "/sandboxes/nope/endpoints/0", ``, nil, 400, CodeInvalidPort},
		{"沙箱不存在", "GET", "/sandboxes/nope/endpoints/80", ``, nil, 404, CodeNotFound},
		{"沙箱还没 Running", "GET", "/sandboxes/" + sb.ID + "/endpoints/80", ``, nil, 409, CodeInvalidState},
		{"沙箱在停止", "GET", "/sandboxes/" + stopping.ID + "/endpoints/80", ``, nil, 409, CodeInvalidState},

		// 列表
		{"page 为 0", "GET", "/sandboxes?page=0", ``, nil, 400, CodeInvalidParameter},
		{"pageSize 太大", "GET", "/sandboxes?pageSize=201", ``, nil, 400, CodeInvalidParameter},
		{"metadata 过滤格式错", "GET", "/sandboxes?metadata=broken", ``, nil, 400, CodeInvalidMetaQuery},
		{"列表正常", "GET", "/sandboxes?state=Pending&pageSize=5", ``, nil, 200, ""},
	}
	for _, c := range cases {
		t.Run(c.name, func(t *testing.T) {
			st, h, b := g.do(c.method, c.path, c.body, c.hdr...)
			if st != c.status {
				t.Fatalf("状态码 %d，想要 %d: %s", st, c.status, b)
			}
			if h.Get("X-Request-ID") == "" {
				t.Error("每个响应都带请求 ID，错误响应尤其需要")
			}
			if c.code == "" {
				return
			}
			if ct := h.Get("Content-Type"); ct != "application/json" {
				t.Errorf("错误响应的 Content-Type 是 %q", ct)
			}
			if e := parseErr(t, b); e.Code != c.code {
				t.Errorf("code %q, 想要 %q (%s)", e.Code, c.code, e.Message)
			}
			if st == 405 && h.Get("Allow") == "" {
				t.Error("405 必须带 Allow")
			}
		})
	}
}

func TestAllowHeaderListsTheRightMethods(t *testing.T) {
	g := newRig(t)
	sb := g.createOK(okBody)
	for path, want := range map[string]string{
		"/sandboxes": "GET, POST", "/sandboxes/" + sb.ID: "DELETE, GET", "/sandboxes/" + sb.ID + "/metadata": "PATCH",
		"/sandboxes/" + sb.ID + "/renew-expiration": "POST", "/sandboxes/" + sb.ID + "/endpoints/80": "GET", "/health": "GET",
	} {
		_, h, _ := g.do("TRACE", path, "")
		if h.Get("Allow") != want {
			t.Errorf("%s: Allow = %q, want %q", path, h.Get("Allow"), want)
		}
	}
}

func TestRegistryCredentialsAndEnvAreNeverEchoedOrLogged(t *testing.T) {
	g := newRig(t)
	const pw, tok = "s3cret-registry-pw", "tok-abc-123"
	body := `{"image":{"uri":"reg.example.com/app:1","auth":{"username":"alice","password":"` + pw + `"}},"entrypoint":["a"],"resourceLimits":{"cpu":"1"},"env":{"API_TOKEN":"` + tok + `"},"metadata":{"k":"v"}}`
	st, _, b := g.do("POST", "/sandboxes", body)
	if st != 202 {
		t.Fatalf("%d %s", st, b)
	}
	var cr CreateResponse
	json.Unmarshal(b, &cr)
	// 前提：Service 里确实存着凭据（否则下面的"没有"什么也没证明）
	if stored, _ := g.mem.Get(context.Background(), cr.ID); stored.Image.Auth == nil || stored.Image.Auth.Password != pw {
		t.Fatal("前提不成立")
	}
	g.do("PATCH", "/sandboxes/"+cr.ID+"/metadata", `{"k2":"v2"}`)
	var all []string
	for _, p := range [][2]string{{"POST", "/sandboxes"}, {"GET", "/sandboxes/" + cr.ID}, {"GET", "/sandboxes"}, {"PATCH", "/sandboxes/" + cr.ID + "/metadata"}} {
		bd := ""
		if p[0] == "PATCH" {
			bd = `{"k3":"v3"}`
		}
		if p[0] == "POST" {
			bd = body
		}
		_, _, rb := g.do(p[0], p[1], bd)
		all = append(all, string(rb))
	}
	// 出错的响应也不能把请求体里的东西带回去
	for _, bad := range []string{
		strings.Replace(body, `"metadata":{"k":"v"}`, `"timout":1`, 1),                 // 未知字段
		strings.Replace(body, `"cpu":"1"`, `"cpu":1`, 1),                               // 类型不对
		strings.Replace(body, `"metadata":{"k":"v"}`, `"metadata":{"bad key":"v"}`, 1), // 校验失败
		body + `garbage`,
		body[:len(body)-5],
	} {
		_, _, rb := g.do("POST", "/sandboxes", bad)
		all = append(all, string(rb))
	}
	all = append(all, g.log.String())
	for i, s := range all {
		if strings.Contains(s, pw) || strings.Contains(s, tok) {
			t.Errorf("第 %d 份输出里出现了秘密:\n%s", i, s)
		}
	}
	if !strings.Contains(all[1], "reg.example.com/app:1") {
		t.Fatal("（前提）镜像地址本身是要返回的")
	}
	if strings.Contains(all[1], "alice") || strings.Contains(all[1], `"auth"`) {
		t.Errorf("用户名和 auth 字段也不该出现: %s", all[1])
	}
}

func TestRequestIDs(t *testing.T) {
	g := newRig(t)
	_, h1, _ := g.do("GET", "/health", "")
	_, h2, _ := g.do("GET", "/health", "")
	if h1.Get("X-Request-ID") == "" || h1.Get("X-Request-ID") == h2.Get("X-Request-ID") {
		t.Fatal("每个请求自己的 ID:", h1.Get("X-Request-ID"), h2.Get("X-Request-ID"))
	}
	_, h, _ := g.do("GET", "/health", "", "X-Request-ID", "trace-42.a_b:c")
	if h.Get("X-Request-ID") != "trace-42.a_b:c" {
		t.Fatalf("合规的沿用: %q", h.Get("X-Request-ID"))
	}
	_, h, _ = g.do("GET", "/nope", "", "X-Request-ID", "trace-77")
	if h.Get("X-Request-ID") != "trace-77" {
		t.Fatal("错误响应也沿用")
	}
	for _, bad := range []string{"has space", "a;b", "名字", strings.Repeat("a", 129), "a<b>", "a\"b"} {
		_, h, _ = g.do("GET", "/health", "", "X-Request-ID", bad)
		got := h.Get("X-Request-ID")
		if got == bad || got == "" || !validRequestID(got) {
			t.Errorf("%q 应该被换掉，得到 %q", bad, got)
		}
	}
	if _, h, _ = g.do("GET", "/health", "", "X-Request-ID", strings.Repeat("a", 128)); h.Get("X-Request-ID") != strings.Repeat("a", 128) {
		t.Error("128 个字符正好是上限")
	}
	if !strings.Contains(g.log.String(), "request_id=trace-77") {
		t.Fatalf("日志里要有请求 ID:\n%s", g.log.String())
	}
}

func TestAPanicInTheServiceBecomesAGeneric500AndTheServerKeepsServing(t *testing.T) {
	g := newRigWith(t, func(s Service) Service {
		return &hookService{Service: s, get: func(id string) (*Sandbox, error) {
			if id == "boom" {
				panic("secret internal detail: /var/lib/sandbox/xyz")
			}
			return s.Get(context.Background(), id)
		}}
	})
	st, h, b := g.do("GET", "/sandboxes/boom", "", "X-Request-ID", "req-boom")
	if st != 500 {
		t.Fatalf("%d %s", st, b)
	}
	e := parseErr(t, b)
	if e.Code != CodeInternal || strings.Contains(string(b), "secret") || strings.Contains(string(b), "/var/lib") || h.Get("X-Request-ID") != "req-boom" {
		t.Fatalf("%s", b)
	}
	if !strings.Contains(g.log.String(), "secret internal detail") || !strings.Contains(g.log.String(), "req-boom") {
		t.Fatalf("panic 的细节要进日志:\n%s", g.log.String())
	}
	if st, _, _ := g.do("GET", "/health", ""); st != 200 {
		t.Fatal("一个请求的 panic 不能带走整个服务")
	}
}

func TestErrAbortHandlerIsNotSwallowed(t *testing.T) {
	// http.ErrAbortHandler 是 net/http 约定的"安静地中止这个连接"。恢复中间件如果把它吃掉，客户端会收到一个看起来完整的响应。
	h, _ := NewHandler(&hookService{Service: NewMemory(MemoryOptions{}), get: func(string) (*Sandbox, error) { panic(http.ErrAbortHandler) }}, Options{Address: "x.example.com"})
	defer func() {
		if r := recover(); r != http.ErrAbortHandler {
			t.Fatalf("recovered %v", r)
		}
	}()
	h.ServeHTTP(httptest.NewRecorder(), httptest.NewRequest("GET", "/sandboxes/abc", nil))
	t.Fatal("应该 panic")
}

func TestAnUnexpectedErrorIsNotLeakedToTheClient(t *testing.T) {
	g := newRigWith(t, func(s Service) Service {
		return &hookService{Service: s, create: func(CreateRequest) (*Sandbox, error) {
			return nil, fmt.Errorf("create pod: %w", errors.New("dial tcp 10.0.0.5:6443: connect: connection refused"))
		}}
	})
	st, h, b := g.do("POST", "/sandboxes", okBody, "X-Request-ID", "req-leak")
	e := parseErr(t, b)
	if st != 500 || e.Code != CodeInternal || strings.Contains(string(b), "10.0.0.5") || strings.Contains(string(b), "dial") {
		t.Fatalf("%d %s", st, b)
	}
	if !strings.Contains(e.Message, "req-leak") || h.Get("X-Request-ID") != "req-leak" {
		t.Fatalf("消息里要带请求 ID 让运维能对上日志: %s", b)
	}
	if !strings.Contains(g.log.String(), "10.0.0.5") {
		t.Fatal("但是细节要在日志里")
	}
}

func TestServiceErrorsKeepTheirStatusAndHeaders(t *testing.T) {
	var ret error
	g := newRigWith(t, func(s Service) Service {
		return &hookService{Service: s, create: func(CreateRequest) (*Sandbox, error) { return nil, ret }}
	})
	ret = &Error{Status: 429, Code: "SANDBOX::POOL_CAPACITY_EXHAUSTED", Message: "no capacity", RetryAfter: 7}
	st, h, b := g.do("POST", "/sandboxes", okBody)
	if st != 429 || h.Get("Retry-After") != "7" || parseErr(t, b).Code != "SANDBOX::POOL_CAPACITY_EXHAUSTED" {
		t.Fatalf("%d %v %s", st, h, b)
	}
	ret = &Error{Status: 403, Code: "SANDBOX::QUOTA", Message: "quota"}
	st, h, _ = g.do("POST", "/sandboxes", okBody)
	if st != 403 || h.Get("Retry-After") != "" {
		t.Fatalf("没有 RetryAfter 就不带这个头: %d %v", st, h)
	}
	// 包在别的错误里也能认出来
	ret = fmt.Errorf("while creating: %w", NotFound("x"))
	if st, _, _ = g.do("POST", "/sandboxes", okBody); st != 404 {
		t.Fatalf("%d", st)
	}
}

func TestListShapeAndPaginationArithmetic(t *testing.T) {
	g := newRig(t)
	st, _, b := g.do("GET", "/sandboxes", "")
	if st != 200 || !strings.Contains(string(b), `"items":[]`) {
		t.Fatalf("没有结果也是 []: %d %s", st, b)
	}
	var empty ListResponse
	json.Unmarshal(b, &empty)
	if empty.Pagination != (Pagination{Page: 1, PageSize: 20, TotalItems: 0, TotalPages: 0, HasNextPage: false}) {
		t.Fatalf("%+v", empty.Pagination)
	}
	for i := 0; i < 7; i++ {
		g.createOK(okBody)
	}
	cases := []struct {
		query               string
		items, total, pages int
		page, size          int
		hasNext             bool
	}{
		{"pageSize=3&page=1", 3, 7, 3, 1, 3, true},
		{"pageSize=3&page=2", 3, 7, 3, 2, 3, true},
		{"pageSize=3&page=3", 1, 7, 3, 3, 3, false},
		{"pageSize=3&page=4", 0, 7, 3, 4, 3, false},
		{"pageSize=7", 7, 7, 1, 1, 7, false},
		{"pageSize=6", 6, 7, 2, 1, 6, true},
		{"pageSize=1&page=7", 1, 7, 7, 7, 1, false},
		{"", 7, 7, 1, 1, 20, false},
		{"state=Running", 0, 0, 0, 1, 20, false},
		{"page=999999999&pageSize=200", 0, 7, 1, 999999999, 200, false},
	}
	for _, c := range cases {
		st, _, b := g.do("GET", "/sandboxes?"+c.query, "")
		var lr ListResponse
		if st != 200 || json.Unmarshal(b, &lr) != nil {
			t.Fatalf("%s: %d %s", c.query, st, b)
		}
		want := Pagination{Page: c.page, PageSize: c.size, TotalItems: c.total, TotalPages: c.pages, HasNextPage: c.hasNext}
		if len(lr.Items) != c.items || lr.Pagination != want {
			t.Errorf("%q: items %d pagination %+v, want %d %+v", c.query, len(lr.Items), lr.Pagination, c.items, want)
		}
	}
	// 规范里的 metadata 例子（值再编码一次）
	g.createOK(strings.Replace(okBody, `"project":"apollo"`, `"project":"apollo","team":"ml"`, 1))
	_, _, b = g.do("GET", "/sandboxes?metadata=project%3Dapollo%26team%3Dml", "")
	var lr ListResponse
	json.Unmarshal(b, &lr)
	if len(lr.Items) != 1 || lr.Pagination.TotalItems != 1 {
		t.Fatalf("%s", b)
	}
}

func TestListPassesAServiceErrorThrough(t *testing.T) {
	g := newRigWith(t, func(s Service) Service {
		return &hookService{Service: s, list: func() ([]Sandbox, int, error) { return nil, 0, errors.New("db down") }}
	})
	st, _, b := g.do("GET", "/sandboxes", "")
	if st != 500 || strings.Contains(string(b), "db down") {
		t.Fatalf("%d %s", st, b)
	}
}

func TestMetadataPatchOverHTTP(t *testing.T) {
	g := newRig(t)
	sb := g.createOK(strings.Replace(okBody, `"project":"apollo"`, `"project":"apollo","drop":"x","keep":"1"`, 1))
	st, _, b := g.do("PATCH", "/sandboxes/"+sb.ID+"/metadata", `{"drop":null,"add":"v","keep":"2","ghost":null}`)
	var got Sandbox
	json.Unmarshal(b, &got)
	want := map[string]string{"project": "apollo", "keep": "2", "add": "v"}
	if st != 200 || !reflect.DeepEqual(got.Metadata, want) || got.ID != sb.ID {
		t.Fatalf("%d %s", st, b)
	}
	st, _, b = g.do("PATCH", "/sandboxes/"+sb.ID+"/metadata", `{}`)
	json.Unmarshal(b, &got)
	if st != 200 || !reflect.DeepEqual(got.Metadata, want) {
		t.Fatalf("空补丁什么也不改: %d %s", st, b)
	}
}

func TestRenewOverHTTP(t *testing.T) {
	g := newRig(t)
	sb := g.createOK(okBody)
	later := g.clk.Now().Add(10 * time.Hour).UTC()
	st, _, b := g.do("POST", "/sandboxes/"+sb.ID+"/renew-expiration", `{"expiresAt":"`+later.Format(time.RFC3339Nano)+`"}`)
	var rr RenewResponse
	json.Unmarshal(b, &rr)
	if st != 200 || !rr.ExpiresAt.Equal(later) {
		t.Fatalf("%d %s", st, b)
	}
	// 带时区偏移的时间：响应统一用 UTC
	st, _, b = g.do("POST", "/sandboxes/"+sb.ID+"/renew-expiration", `{"expiresAt":"`+later.In(time.FixedZone("x", 8*3600)).Format(time.RFC3339)+`"}`)
	if st != 200 || !strings.Contains(string(b), "Z") {
		t.Fatalf("%d %s", st, b)
	}
	// 缩短也是允许的
	short := g.clk.Now().Add(time.Minute)
	st, _, b = g.do("POST", "/sandboxes/"+sb.ID+"/renew-expiration", `{"expiresAt":"`+short.Format(time.RFC3339)+`"}`)
	json.Unmarshal(b, &rr)
	if st != 200 || !rr.ExpiresAt.Equal(short) {
		t.Fatalf("%d %s", st, b)
	}
	// 配置里的创建上限不限制续期
	g2 := newRig(t, func(o *Options) { o.Limits.MaxTimeoutSeconds = 3600 })
	sb2 := g2.createOK(okBody)
	far := g2.clk.Now().Add(1000 * time.Hour)
	if st, _, b := g2.do("POST", "/sandboxes/"+sb2.ID+"/renew-expiration", `{"expiresAt":"`+far.Format(time.RFC3339)+`"}`); st != 200 {
		t.Fatalf("%d %s", st, b)
	}
}

func TestEndpointsInEveryRouteModeAreRoutableByIngress(t *testing.T) {
	for _, mode := range []RouteMode{RouteWildcard, RouteURI, RouteHeader} {
		t.Run(string(mode), func(t *testing.T) {
			g := newRig(t, func(o *Options) { o.RouteMode = mode; o.Address = "gw.example.com:8080" })
			sb := g.createOK(okBody)
			g.mem.Settle(sb.ID)
			st, _, b := g.do("GET", "/sandboxes/"+sb.ID+"/endpoints/8080", "")
			var ep Endpoint
			json.Unmarshal(b, &ep)
			if st != 200 || ep.Endpoint == "" {
				t.Fatalf("%d %s", st, b)
			}
			// 把 Endpoint 当作客户端会做的那样变成一个请求，交给 ingress 的路由解析
			var rt ingress.Route
			var err error
			switch mode {
			case RouteWildcard:
				if ep.Endpoint != sb.ID+"-8080.gw.example.com:8080" || len(ep.Headers) != 0 {
					t.Fatalf("%+v", ep)
				}
				req := httptest.NewRequest("GET", "/x", nil)
				req.Host = ep.Endpoint
				rt, err = ingress.RouteOf(ingress.ModeHeader, req)
			case RouteURI:
				if ep.Endpoint != "gw.example.com:8080/"+sb.ID+"/8080" || len(ep.Headers) != 0 {
					t.Fatalf("%+v", ep)
				}
				path := strings.TrimPrefix(ep.Endpoint, "gw.example.com:8080") + "/x"
				rt, err = ingress.RouteOf(ingress.ModeURI, httptest.NewRequest("GET", path, nil))
			case RouteHeader:
				if ep.Endpoint != "gw.example.com:8080" || !reflect.DeepEqual(ep.Headers, map[string]string{"OpenSandbox-Ingress-To": sb.ID + "-8080"}) {
					t.Fatalf("%+v", ep)
				}
				req := httptest.NewRequest("GET", "/x", nil)
				for k, v := range ep.Headers {
					req.Header.Set(k, v)
				}
				rt, err = ingress.RouteOf(ingress.ModeHeader, req)
			}
			if err != nil || rt.SandboxID != sb.ID || rt.Port != 8080 || rt.Path != "/x" {
				t.Fatalf("ingress 解析不出来: %+v %v", rt, err)
			}
		})
	}
	if HeaderIngressTo != ingress.HeaderIngressTo && http.CanonicalHeaderKey(HeaderIngressTo) != ingress.HeaderIngressTo {
		t.Fatalf("头的名字两边不一致: %q vs %q", HeaderIngressTo, ingress.HeaderIngressTo)
	}
}

func TestEndpointOnlyForARunningSandbox(t *testing.T) {
	g := newRig(t)
	sb := g.createOK(okBody)
	path := "/sandboxes/" + sb.ID + "/endpoints/80"
	if st, _, _ := g.do("GET", path, ""); st != 409 {
		t.Fatalf("Pending: %d", st)
	}
	g.mem.Settle(sb.ID)
	if st, _, _ := g.do("GET", path, ""); st != 200 {
		t.Fatalf("Running: %d", st)
	}
	g.do("DELETE", "/sandboxes/"+sb.ID, "")
	if st, _, _ := g.do("GET", path, ""); st != 409 {
		t.Fatalf("Stopping: %d", st)
	}
	g.mem.Finish(sb.ID)
	if st, _, _ := g.do("GET", path, ""); st != 404 {
		t.Fatalf("gone: %d", st)
	}
	for _, p := range []string{"1", "65535"} {
		sb := g.createOK(okBody)
		g.mem.Settle(sb.ID)
		if st, _, _ := g.do("GET", "/sandboxes/"+sb.ID+"/endpoints/"+p, ""); st != 200 {
			t.Errorf("port %s: %d", p, st)
		}
	}
}

func TestEndpointQueryParameters(t *testing.T) {
	g := newRig(t)
	sb := g.createOK(okBody)
	g.mem.Settle(sb.ID)
	base := "/sandboxes/" + sb.ID + "/endpoints/80"
	cases := []struct {
		q      string
		status int
	}{
		{"", 200}, {"?use_server_proxy=false", 200},
		{"?use_server_proxy=true", 501}, // 还没实现：明说，不要悄悄返回别的东西
		{"?expires=1893456000", 501},    // 签名地址由 O.30 实现。不能返回一个没签名的地址让调用方以为是受保护的
		{"?expires=0", 501},
		{"?expires=1893456000&use_server_proxy=true", 400},
		{"?expires=1893456000&use_server_proxy=false", 501},
		{"?use_server_proxy=yes", 400}, {"?use_server_proxy=TRUE", 400}, {"?use_server_proxy=", 400},
		{"?use_server_proxy=true&use_server_proxy=false", 400},
		{"?expires=abc", 400}, {"?expires=", 400}, {"?expires=01", 400}, {"?expires=-1", 400}, {"?expires=1.5", 400},
		{"?expires=" + strings.Repeat("9", 20), 501}, {"?expires=" + strings.Repeat("9", 21), 400},
		{"?expires=1&expires=2", 400},
	}
	for _, c := range cases {
		if st, _, b := g.do("GET", base+c.q, ""); st != c.status {
			t.Errorf("%q: %d (想要 %d) %s", c.q, st, c.status, b)
		}
	}
}

func TestBodyLimitAndEmptyBodies(t *testing.T) {
	g := newRig(t, func(o *Options) { o.MaxBodyBytes = 100 })
	pad := func(n int) string { return `{"metadata":{"a":"` + strings.Repeat("x", n) + `"}}` }
	if st, _, _ := g.do("POST", "/sandboxes", pad(200)); st != 413 {
		t.Fatalf("%d", st)
	}
	// 正好在上限上的请求体：能读进来（然后因为别的原因被拒绝，而不是 413）
	body := pad(0)
	body = body + strings.Repeat(" ", 100-len(body))
	if st, _, b := g.do("POST", "/sandboxes", body); st != 400 {
		t.Fatalf("正好 100 字节: %d %s", st, b)
	}
	if st, _, _ := g.do("POST", "/sandboxes", body+" "); st != 413 {
		t.Fatalf("101 字节: %d", st)
	}
}

func TestOptionsAreCheckedAtStartup(t *testing.T) {
	m := NewMemory(MemoryOptions{})
	bad := []Options{
		{Address: ""}, {Address: "http://x.example.com"}, {Address: "x.example.com/path"}, {Address: "a b"}, {Address: "x.example.com?q"},
		{Address: "x.example.com", RouteMode: "bogus"},
	}
	for _, o := range bad {
		if _, err := NewHandler(m, o); err == nil {
			t.Errorf("%+v should be rejected", o)
		}
	}
	if _, err := NewHandler(nil, Options{Address: "x.example.com"}); err == nil {
		t.Error("nil service")
	}
	for _, a := range []string{"x.example.com", "x.example.com:8080", "*.sandbox.example.com", "127.0.0.1:9", "x.example.com/"} {
		if _, err := NewHandler(m, Options{Address: a}); err != nil {
			t.Errorf("%q: %v", a, err)
		}
	}
	// 泛域名的写法 *.x 和 x 等价，结尾的 / 被去掉
	g := newRig(t, func(o *Options) { o.RouteMode = RouteWildcard; o.Address = "*.sandbox.example.com/" })
	sb := g.createOK(okBody)
	g.mem.Settle(sb.ID)
	_, _, b := g.do("GET", "/sandboxes/"+sb.ID+"/endpoints/80", "")
	var ep Endpoint
	json.Unmarshal(b, &ep)
	if ep.Endpoint != sb.ID+"-80.sandbox.example.com" {
		t.Fatalf("%+v", ep)
	}
}

func TestFullLifecycleOverRealHTTP(t *testing.T) {
	g := newRig(t)
	// 创建 → 列表里看得到 → 还没就绪
	sb := g.createOK(okBody)
	st, _, b := g.do("GET", "/sandboxes?state=Pending", "")
	var lr ListResponse
	json.Unmarshal(b, &lr)
	if st != 200 || len(lr.Items) != 1 || lr.Items[0].ID != sb.ID {
		t.Fatalf("%s", b)
	}
	if st, _, _ := g.do("GET", "/sandboxes/"+sb.ID+"/endpoints/8080", ""); st != 409 {
		t.Fatal(st)
	}
	// 就绪 → 能拿 endpoint
	g.mem.Settle(sb.ID)
	if st, _, b := g.do("GET", "/sandboxes/"+sb.ID+"/endpoints/8080", ""); st != 200 || !strings.Contains(string(b), sb.ID+"-8080") {
		t.Fatalf("%d %s", st, b)
	}
	// 打标签、续期
	g.do("PATCH", "/sandboxes/"+sb.ID+"/metadata", `{"stage":"test"}`)
	g.do("POST", "/sandboxes/"+sb.ID+"/renew-expiration", `{"expiresAt":"`+g.clk.Now().Add(48*time.Hour).Format(time.RFC3339)+`"}`)
	_, _, b = g.do("GET", "/sandboxes?metadata=stage%3Dtest&state=running", "")
	json.Unmarshal(b, &lr)
	if len(lr.Items) != 1 || !lr.Items[0].ExpiresAt.Equal(g.clk.Now().Add(48*time.Hour)) {
		t.Fatalf("%s", b)
	}
	// 删除 → 204 → 立刻能看到 Stopping → 重复删除仍是 204 → 清理完 404
	if st, h, b := g.do("DELETE", "/sandboxes/"+sb.ID, ""); st != 204 || len(b) != 0 || h.Get("Content-Type") != "" {
		t.Fatalf("%d %q %v", st, b, h)
	}
	_, _, b = g.do("GET", "/sandboxes/"+sb.ID, "")
	var full Sandbox
	json.Unmarshal(b, &full)
	if full.Status.State != StateStopping || full.Status.Reason != "user_delete" {
		t.Fatalf("%s", b)
	}
	if st, _, _ := g.do("DELETE", "/sandboxes/"+sb.ID, ""); st != 204 {
		t.Fatal(st)
	}
	g.mem.Tick()
	if st, _, _ := g.do("GET", "/sandboxes/"+sb.ID, ""); st != 404 {
		t.Fatal(st)
	}
	if st, _, _ := g.do("DELETE", "/sandboxes/"+sb.ID, ""); st != 404 {
		t.Fatal(st)
	}
}

func TestTTLExpiryIsVisibleOverHTTP(t *testing.T) {
	g := newRig(t)
	sb := g.createOK(strings.Replace(okBody, `"timeout":3600`, `"timeout":60`, 1))
	g.mem.Tick() // Running
	g.clk.Advance(61 * time.Second)
	g.mem.Tick() // Stopping，原因 ttl_expiry
	_, _, b := g.do("GET", "/sandboxes/"+sb.ID, "")
	var full Sandbox
	json.Unmarshal(b, &full)
	if full.Status.State != StateStopping || full.Status.Reason != "ttl_expiry" {
		t.Fatalf("%s", b)
	}
}

func TestConcurrentRequestsOverRealHTTP(t *testing.T) {
	g := newRig(t)
	var wg sync.WaitGroup
	errs := make(chan error, 200)
	for i := 0; i < 40; i++ {
		wg.Add(1)
		go func(i int) {
			defer wg.Done()
			st, _, b := g.do("POST", "/sandboxes", okBody)
			if st != 202 {
				errs <- fmt.Errorf("create %d: %s", st, b)
				return
			}
			var cr CreateResponse
			json.Unmarshal(b, &cr)
			for _, r := range [][3]string{{"GET", "/sandboxes/" + cr.ID, ""}, {"GET", "/sandboxes?pageSize=5", ""}, {"PATCH", "/sandboxes/" + cr.ID + "/metadata", `{"i":"` + strconv.Itoa(i) + `"}`}} {
				if st, _, b := g.do(r[0], r[1], r[2]); st != 200 {
					errs <- fmt.Errorf("%s %s: %d %s", r[0], r[1], st, b)
				}
			}
			if i%2 == 0 {
				if st, _, _ := g.do("DELETE", "/sandboxes/"+cr.ID, ""); st != 204 {
					errs <- fmt.Errorf("delete %d", st)
				}
			}
		}(i)
	}
	wg.Wait()
	close(errs)
	for err := range errs {
		t.Error(err)
	}
	_, _, b := g.do("GET", "/sandboxes?pageSize=200", "")
	var lr ListResponse
	json.Unmarshal(b, &lr)
	if lr.Pagination.TotalItems != 40 {
		t.Fatalf("%d", lr.Pagination.TotalItems)
	}
}

func TestAccessLogHasRouteStatusAndNoQueryString(t *testing.T) {
	g := newRig(t)
	g.do("GET", "/sandboxes?metadata=secret%3Dvalue&state=Running", "")
	g.do("GET", "/nope", "")
	out := g.log.String()
	if !strings.Contains(out, `route="GET /sandboxes"`) || !strings.Contains(out, "status=200") || !strings.Contains(out, "status=404") {
		t.Fatalf("%s", out)
	}
	if strings.Contains(out, "secret") {
		t.Fatalf("查询串里可能有敏感的过滤条件，不进日志:\n%s", out)
	}
}

func TestHealth(t *testing.T) {
	g := newRig(t)
	st, h, b := g.do("GET", "/health", "")
	if st != 200 || strings.TrimSpace(string(b)) != `{"status":"healthy"}` || h.Get("Content-Type") != "application/json" {
		t.Fatalf("%d %s", st, b)
	}
}

func TestWireStripsRegistryAuthWithoutTouchingTheOriginal(t *testing.T) {
	sb := &Sandbox{ID: "a", Image: &ImageSpec{URI: "x", Auth: &ImageAuth{Password: "p"}}}
	out := wire(sb)
	if out.Image.Auth != nil || out.Image.URI != "x" {
		t.Fatalf("%+v", out.Image)
	}
	if sb.Image.Auth == nil {
		t.Fatal("原对象不能被改（Service 返回的是它自己的副本，但 wire 不该依赖这一点）")
	}
	if wire(&Sandbox{ID: "b"}).Image != nil {
		t.Fatal("没有镜像就没有镜像")
	}
}

func TestImpossibleIDsNeverReachTheService(t *testing.T) {
	// 不可能存在的 ID 在 handler 就答复 404：不占用 Service（Kubernetes 实现里那是一次 API 调用）。
	calls := 0
	g := newRigWith(t, func(s Service) Service {
		return &hookService{Service: s, get: func(id string) (*Sandbox, error) { calls++; return nil, NotFound(id) }}
	})
	for _, id := range []string{"UPPER", "a_b", "a.b", "-a", "a-", strings.Repeat("a", 64), "a%20b"} {
		if st, _, _ := g.do("GET", "/sandboxes/"+id, ""); st != 404 {
			t.Errorf("%s: %d", id, st)
		}
	}
	if calls != 0 {
		t.Fatalf("Service 被问了 %d 次", calls)
	}
	g.do("GET", "/sandboxes/abc", "")
	if calls != 1 {
		t.Fatalf("合法的 ID 要问 Service: %d", calls)
	}
}
```

运行：

```bash
gofmt -l server/; go vet ./server/ && go test -race -count=1 ./server/ 2>&1 | tail -5
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/server	1.409s
```

## 第 6 步：命令入口与实际跑一遍

`cmd/server` 把内存运行时、handler 和一个 `Tick` 定时器接起来。配置有错（地址写成带路径的 URL、路由模式不认识）就**不要启动**——`NewHandler` 返回错误，`main` 直接 `log.Fatal`。

下面的演示脚本编译真正的二进制、启动、用 `curl` 走一遍：创建、等它变 Running、拿访问地址、打标签并按标签过滤、拼错字段被拒绝、删除先看到 Stopping 再 404。

**新建 `cmd/server/main.go`**

```go
// 命令 server 启动 OpenSandbox 的生命周期 API。
//
// 这一课里运行时是内存的：沙箱只是表里的一行，由一个定时器假装"创建完成""清理完成"。
// 下一课换成真正的 Kubernetes 实现，API 层一行不改。
package main

import (
	"context"
	"errors"
	"flag"
	"log"
	"log/slog"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"

	"example.com/miniosb/server"
)

func main() {
	addr := flag.String("addr", ":8080", "监听地址")
	public := flag.String("ingress-address", "localhost:28888", "ingress 对外的地址（host[:port]，不带 scheme）；endpoint 接口据此生成访问地址")
	mode := flag.String("route-mode", "header", "访问地址的形式，必须与 ingress 的 -mode 配套：header（目标放在 OpenSandbox-Ingress-To 头里）、uri（/<id>/<port>）、wildcard（<id>-<port>.<域名>）")
	maxTimeout := flag.Duration("max-timeout", 24*time.Hour, "创建时 timeout 的上限；0 = 不限。续期不受它限制")
	tick := flag.Duration("tick", 500*time.Millisecond, "内存运行时推进一步的间隔：Pending→Running、Stopping→消失、到期的开始停止")
	flag.Parse()

	logger := slog.New(slog.NewTextHandler(os.Stderr, nil))
	svc := server.NewMemory(server.MemoryOptions{})
	h, err := server.NewHandler(svc, server.Options{
		Limits:    server.Limits{MaxTimeoutSeconds: int(maxTimeout.Seconds())},
		RouteMode: server.RouteMode(*mode),
		Address:   *public,
		Logger:    logger,
	})
	if err != nil {
		log.Fatal(err) // 配错了就别起来
	}

	ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
	defer stop()
	go func() {
		t := time.NewTicker(*tick)
		defer t.Stop()
		for {
			select {
			case <-ctx.Done():
				return
			case <-t.C:
				svc.Tick()
			}
		}
	}()

	srv := &http.Server{Addr: *addr, Handler: h, ReadHeaderTimeout: 10 * time.Second}
	go func() {
		<-ctx.Done()
		sctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
		defer cancel()
		_ = srv.Shutdown(sctx)
	}()
	logger.Info("server: listening", "addr", *addr)
	if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
		log.Fatal(err)
	}
}
```

**新建 `demo/server-demo.sh`**

```bash
#!/usr/bin/env bash
# 演示（O.27）：启动真正的 server 二进制，用 curl 走完一个沙箱的整个生命周期。
set -euo pipefail
cd "$(dirname "$0")/.."
go build -o /tmp/miniosb-server ./cmd/server
PORT=$((20000 + RANDOM % 20000))
/tmp/miniosb-server -addr 127.0.0.1:$PORT -ingress-address ingress.example.com:8080 -tick 300ms 2>/dev/null &
PID=$!
trap 'kill $PID 2>/dev/null || true' EXIT
for _ in $(seq 1 50); do curl -sf "127.0.0.1:$PORT/health" >/dev/null && break || sleep 0.1; done
api() { curl -s -H 'Content-Type: application/json' "$@"; }
B=127.0.0.1:$PORT

echo "== 创建"
ID=$(api -X POST $B/sandboxes -d '{"image":{"uri":"python:3.11"},"entrypoint":["python","-m","http.server"],"resourceLimits":{"cpu":"500m","memory":"512Mi"},"timeout":3600,"metadata":{"project":"demo"}}' | tee /dev/stderr | jq -r .id)
echo
echo "== 状态（刚创建是 Pending；等一个 tick 变 Running）"
sleep 0.7
api $B/sandboxes/$ID | jq -c '{id: .id, state: .status.state, reason: .status.reason}'
echo "== 访问地址"
api $B/sandboxes/$ID/endpoints/8080 | jq -c .
echo "== 打标签、按标签列出"
api -X PATCH $B/sandboxes/$ID/metadata -d '{"stage":"demo","project":null}' | jq -c .metadata
api "$B/sandboxes?metadata=stage%3Ddemo" | jq -c '{n: (.items|length), pagination}'
echo "== 拼错的字段会被拒绝，而不是悄悄变成'永不过期'"
api -X POST $B/sandboxes -d '{"image":{"uri":"x"},"entrypoint":["a"],"resourceLimits":{"cpu":"1"},"timout":60}' | jq -c .
echo "== 删除：先 Stopping，再消失"
curl -s -o /dev/null -w '%{http_code}\n' -X DELETE $B/sandboxes/$ID
api $B/sandboxes/$ID | jq -c '.status.state'
sleep 0.8
curl -s -o /dev/null -w '%{http_code}\n' $B/sandboxes/$ID
```

运行：

```bash
gofmt -l cmd/ server/; go vet ./cmd/server/ && bash demo/server-demo.sh 2>&1
```

你应该看到（节选，时间/数字会略有出入）：

```
== 创建
{"id":"8c432fc7-e3e4-45f5-ac7c-e854096a759f","status":{"state":"Pending","reason":"sandbox_accepted","message":"sandbox creation accepted","lastTransitionAt":"2026-10-23T23:05:34.899995363Z"},"metadata":{"project":"demo"},"expiresAt":"2026-10-24T00:05:34.899995363Z","createdAt":"2026-10-23T23:05:34.899995363Z","entrypoint":["python","-m","http.server"]}

== 状态（刚创建是 Pending；等一个 tick 变 Running）
{"id":"8c432fc7-e3e4-45f5-ac7c-e854096a759f","state":"Running","reason":"sandbox_ready"}
== 访问地址
{"endpoint":"ingress.example.com:8080","headers":{"OpenSandbox-Ingress-To":"8c432fc7-e3e4-45f5-ac7c-e854096a759f-8080"}}
== 打标签、按标签列出
{"stage":"demo"}
{"n":1,"pagination":{"page":1,"pageSize":20,"totalItems":1,"totalPages":1,"hasNextPage":false}}
== 拼错的字段会被拒绝，而不是悄悄变成'永不过期'
{"code":"SANDBOX::INVALID_REQUEST","message":"unknown field \"timout\""}
== 删除：先 Stopping，再消失
204
"Stopping"
404
```

## 第 7 步：重复运行与竞态

状态机、分页、并发读写——最怕十次里出一次。

运行：

```bash
go test -race -count=20 ./server/ 2>&1 | tail -5
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/server	7.878s
```

## 第 8 步：变异验证

82 个变异，每个拆掉一条保护，要求测试变红（必须是真正的 `--- FAIL` 或 panic，编译失败不算）。按保护的内容分：

- **状态机**：少一条边 / 多一条边 / 自环 / `Live` 的定义；
- **创建校验**：timeout 的下限、溢出、上限；保留前缀（metadata、环境变量）；资源数量；镜像 URI 里的空白；入口；平台；池模式的互斥；
- **访问即续期的声明**：前导零、任意字节、**不限长度的累加（回绕）**、范围、两种写法不一致；
- **参数**：续期的"未来"边界、端口、分页上限、metadata 过滤格式；
- **内存实现**：幂等删除、过滤（大小写、"与"、不存在的键）、排序、分页起点、到期的边界、只对活着的沙箱、UTC、深拷贝、ID 冲突、UUID 版本位；
- **HTTP 层**：凭据回显、未知字段、尾部垃圾、`null` 请求体、Content-Type、请求体上限、请求 ID、`ErrAbortHandler`、内部错误泄漏、不规范路径、不可能的 ID、各种状态码与响应头、日志里的查询串、校验用真实时钟。

写变异脚本时有五个没一次通过：

- **三个没编译过**：拿掉一个条件之后变量没用到（`strings` 包、`has`、`mt`）——要写成 `&& false` 之类保持变量被引用。
- **两个真的存活，而且原因很有意思：被另一道保护遮住了。**
    - "池模式下还能指定镜像"：测试用的请求同时带着 `resourceLimits`，于是即使镜像那一条被拆掉，下一条（资源）照样报同一个错误。**修测试，让每个用例只违反一条规则。**
    - "数量可以是负数"：`-1` 被正则拒绝；拆掉正则的负号之后，`isZeroQuantity("-1")` 碰到 `-` 会当成"到了单位"，认为是零，于是还是被拒绝。这两道关是冗余的，变异不可观测。换成能观测的变异——"数量后面可以跟任意东西"（去掉正则的 `$`），`512MB` 就能溜进去。

**新建 `demo/mutate-server.sh`**

```bash
#!/usr/bin/env bash
# 变异测试（O.27）：逐个拆掉服务端 API 里的一条保护，确认测试套件会变红。
set -u
src=$(cd "$(dirname "$0")/.." && pwd)
rc=0

try() { # try <描述> <server/ 下的文件> <sed 表达式>
  local desc=$1 file=$2 expr=$3 tmp
  tmp=$(mktemp -d)
  mkdir -p "$tmp/m" && cp -r "$src/go.mod" "$src/kube" "$src/internal" "$src/ingress" "$src/server" "$tmp/m/"
  sed -i "$expr" "$tmp/m/server/$file"
  if diff -q "$src/server/$file" "$tmp/m/server/$file" >/dev/null; then
    echo "✗ 变异没有生效（sed 没匹配到）: $desc"; rc=1; rm -rf "$tmp"; return
  fi
  if (cd "$tmp/m" && go test -count=1 -timeout 120s ./server/ >"$tmp/out" 2>&1); then
    echo "✗ 变异存活（测试没有发现）: $desc"; rc=1
  elif grep -q "\[build failed\]" "$tmp/out"; then
    echo "✗ 变异根本没编译过，这不算被抓住: $desc"; rc=1; head -3 "$tmp/out" | sed 's/^/    /'
  else
    echo "✓ 变异被抓住: $desc"
    grep -m1 -E -- "--- FAIL|panic" "$tmp/out" | sed 's/^/    /'
  fi
  rm -rf "$tmp"
}

# ---- 状态机 ----
try "Pending 不能进 Running" state.go 's/StatePending:    {StateRunning, StateStopping, StateFailed},/StatePending:    {StateStopping, StateFailed},/'
try "Terminated 还有出边" state.go 's/StateTerminated: {},/StateTerminated: {StateRunning},/'
try "Failed 删不掉" state.go 's/StateFailed:     {StateStopping},/StateFailed:     {},/'
try "同一个状态算迁移" state.go 's/if s == to {/if s == to || from == to {/'
try "Paused 不算活着" state.go 's/case StatePending, StateRunning, StatePausing, StatePaused, StateResuming:/case StatePending, StateRunning, StatePausing, StateResuming:/'

# ---- 创建校验 ----
try "timeout 下限差一" validate.go 's/if n < MinTimeoutSeconds {/if n <= MinTimeoutSeconds {/'
try "timeout 换成纳秒会回绕" validate.go 's/if n > math.MaxInt64\/int(time.Second) {/if false \&\& n > math.MaxInt64\/int(time.Second) {/'
try "timeout 上限差一" validate.go 's/n > lim.MaxTimeoutSeconds {/n >= lim.MaxTimeoutSeconds {/'
try "timeout 上限不生效" validate.go 's/if lim.MaxTimeoutSeconds > 0 \&\& n > lim.MaxTimeoutSeconds {/if false \&\& n > lim.MaxTimeoutSeconds {/'
try "metadata 保留前缀可以设置" validate.go 's/if strings.HasPrefix(k, ReservedPrefix) {/if false \&\& strings.HasPrefix(k, ReservedPrefix) {/'
try "删除保留键被当成无害" validate.go 's/if strings.HasPrefix(k, ReservedPrefix) {/if v != nil \&\& strings.HasPrefix(k, ReservedPrefix) {/'
try "metadata 值不检查" validate.go 's/if v != nil \&\& !ValidMetadataValue(\*v) {/if v != nil \&\& false {/'
try "环境变量的保留前缀可以设置" validate.go 's/if strings.HasPrefix(k, ReservedEnvPrefix) {/if false \&\& strings.HasPrefix(k, ReservedEnvPrefix) {/'
try "零数量的资源被接受" validate.go 's/if isZeroQuantity(v) {/if false \&\& isZeroQuantity(v) {/'
try "只有单位的数量被当成零以外的数" validate.go 's/return true \/\/ 到了单位，前面全是零/return false \/\/ 到了单位，前面全是零/'
try "数量后面可以跟任意东西" validate.go 's/|Ei)?\$`)/|Ei)?`)/'
try "镜像 URI 中间可以有空格" validate.go "s/if r <= ' ' || r == 0x7f {/if r < ' ' || r == 0x7f {/"
try "入口的第一项可以为空" validate.go 's/if ep\[0\] == "" {/if false {/'
try "入口参数可以含 NUL" validate.go 's/if strings.ContainsRune(a, 0) {/if false \&\& strings.ContainsRune(a, 0) {/'
try "windows 平台被拒绝" validate.go 's/if p.OS != "linux" \&\& p.OS != "windows" {/if p.OS != "linux" {/'
try "池模式下还能指定镜像" validate.go 's/case req.Image != nil:/case false \&\& req.Image != nil:/'

# ---- 访问即续期的声明 ----
try "声明的秒数允许前导零" validate.go "s/if s\[0\] == '0' || n < MinRenewExtend/if n < MinRenewExtend/"
try "声明的秒数允许任意字节" validate.go "s/if s\[i\] < '0' || s\[i\] > '9' {/if s[i] < '0' {/"
try "声明的秒数不限长度（累加回绕）" validate.go 's/if s == "" || len(s) > 6 {/if s == "" {/'
try "renewalPolicy 只检查下限" validate.go 's/if n < MinRenewExtend || n > MaxRenewExtend {/if n < MinRenewExtend {/'
try "两种写法不一致也放行" validate.go 's/if legacy != declared {/if false {/'

# ---- 续期、端口、分页参数 ----
try "续期到现在也算在未来" validate.go 's/if !t.After(now) {/if t.Before(now) {/'
try "续期不要求 expiresAt" validate.go 's/if r.ExpiresAt == nil {/if false {/'
try "端口允许前导零" validate.go "s/(len(s) > 1 \&\& s\[0\] == '0')/false/g"
try "端口上限差一" validate.go 's/if n < 1 || n > 65535 {/if n < 1 || n > 65536 {/'
try "pageSize 上限差一" validate.go 's/MaxPageSize *= 200/MaxPageSize = 201/'
try "分页参数不检查上限" validate.go 's/if n < lo || n > hi {/if n < lo {/'
try "metadata 过滤允许重复的键" validate.go 's/if _, dup := m\[k\]; dup {/if _, dup := m[k]; dup \&\& false {/'
try "metadata 过滤允许空键" validate.go 's/if i <= 0 {/if i < 0 {/'

# ---- 内存实现 ----
try "重复删除报错" memory.go 's/return nil \/\/ 幂等：已经在删了/return Conflict("already stopping") \/\/ 幂等：已经在删了/'
try "状态过滤区分大小写" memory.go 's/strings.EqualFold(s, string(sb.Status.State))/strings.EqualFold(s, string(sb.Status.State)) \&\& s == string(sb.Status.State)/'
try "metadata 过滤变成或" memory.go 's/!has || got != v {/!has \&\& got != v {/'
try "不存在的键等于空值" memory.go 's/!has || got != v {/(!has \&\& false) || got != v {/'
try "列表倒序" memory.go 's/match\[i\].seq < match\[j\].seq/match[i].seq > match[j].seq/'
try "分页起点错一页" memory.go 's/start := int64(q.Page-1) \* int64(q.PageSize)/start := int64(q.Page) * int64(q.PageSize)/'
try "正好到点的不算过期" memory.go 's/r.sb.ExpiresAt.After(now)/!r.sb.ExpiresAt.Before(now)/'
try "失败的沙箱也被过期" memory.go 's/if r.sb.Status.State.Live() \&\& m.moveLocked/if m.moveLocked/'
try "不活着的沙箱也能改 metadata" memory.go '/func (m \*Memory) PatchMetadata/,/^}/s/if !r.sb.Status.State.Live() {/if false {/'
try "不活着的沙箱也能续期" memory.go '/func (m \*Memory) Renew/,/^}/s/if !r.sb.Status.State.Live() {/if false {/'
try "续期不统一成 UTC" memory.go 's/t = t.UTC()/_ = t.UTC()/'
try "补丁里的 null 不删除" memory.go 's/delete(merged, k) \/\/ 删除不存在的键：忽略/_ = k/'
try "合并后的键数不限制" memory.go 's/if len(merged) > MaxMetadataKeys {/if false {/'
try "创建时共享调用方的 metadata" memory.go 's/Metadata:   cloneMap(req.Metadata),/Metadata:   req.Metadata,/'
try "返回的副本共享 metadata" memory.go 's/c.Metadata = cloneMap(sb.Metadata)/c.Metadata = sb.Metadata/'
try "清理完成后记录还在" memory.go 's/delete(m.items, id)$/_ = m.items/'
try "ID 撞了就覆盖" memory.go 's/if _, dup := m.items\[id\]; dup {/if _, dup := m.items[id]; dup \&\& false {/'
try "UUID 的版本位不对" memory.go 's/b\[6\] = b\[6\]\&0x0f | 0x40/b[6] = b[6]\&0x0f | 0x50/'

# ---- HTTP 层 ----
try "响应带着镜像仓库凭据" handler.go 's/img.Auth = nil/img.Auth = sb.Image.Auth/'
try "请求体里的未知字段被忽略" handler.go 's/dec.DisallowUnknownFields()/_ = dec/'
try "对象后面的垃圾被忽略" handler.go 's/if _, err := dec.Token(); err != io.EOF {/if _, err := dec.Token(); err != io.EOF \&\& false {/'
try "null 请求体被当成空对象" handler.go "s/t\[0\] != '{'/t[0] != '{' \&\& t[0] != 'n'/"
try "不检查 Content-Type 的值" handler.go 's/if err != nil || mt != "application\/json" {/if err != nil || mt != "application\/json" \&\& false {/'
try "请求体大小不设限" handler.go 's/http.MaxBytesReader(w, r.Body, h.opt.MaxBodyBytes)/r.Body/'
try "任何请求 ID 都沿用" handler.go 's/if !validRequestID(id) {/if id == "" {/'
try "请求 ID 长度上限差一" handler.go 's/len(s) > 128/len(s) > 129/'
try "ErrAbortHandler 被吃掉" handler.go 's/if p == http.ErrAbortHandler {/if false {/'
try "意外的错误原样发给客户端" handler.go 's/e = errf(http.StatusInternalServerError, CodeInternal, "internal error (request id %s)", RequestID(r))/e = errf(http.StatusInternalServerError, CodeInternal, "%s", err.Error())/'
try "不规范的路径只检查空段" handler.go 's/if seg == "" || seg == "." || seg == ".." {/if seg == "" {/'
try "不可能存在的 ID 也去问 Service" handler.go 's/if !ValidID(id) {/if id == "" {/'
try "没 Running 也给出访问地址" handler.go 's/if sb.Status.State != StateRunning {/if false {/'
try "expires 与 use_server_proxy 可以同时给" handler.go 's/^\t\tif proxy {$/\t\tif false {/'
try "签名地址假装成功" handler.go 's/errf(http.StatusNotImplemented, CodeNotSupported, "signed/errf(http.StatusBadRequest, CodeNotSupported, "signed/'
try "泛域名地址拼错" handler.go 's/Endpoint{Endpoint: id + "-" + p + "." + h.opt.Address}/Endpoint{Endpoint: id + "." + p + "." + h.opt.Address}/'
try "头的名字不一致" handler.go 's/const HeaderIngressTo = "OpenSandbox-Ingress-To"/const HeaderIngressTo = "OpenSandbox-Ingress"/'
try "总页数向下取整" handler.go 's/pages := (total + q.PageSize - 1) \/ q.PageSize/pages := total \/ q.PageSize/'
try "最后一页还有下一页" handler.go 's/HasNextPage: q.Page < pages/HasNextPage: q.Page <= pages/'
try "没有结果时 items 是 null" handler.go 's/resp := ListResponse{Items: make(\[\]Sandbox, 0, len(items))}/resp := ListResponse{}/'
try "创建响应没有 Location" handler.go 's/w.Header().Set("Location", "\/sandboxes\/"+sb.ID)/_ = w/'
try "响应允许被缓存" handler.go 's/w.Header().Set("Cache-Control", "no-store") \/\/ 沙箱状态是实时的/_ = w \/\/ 沙箱状态是实时的/'
try "创建返回 200" handler.go 's/h.writeJSON(w, r, http.StatusAccepted, CreateResponse{/h.writeJSON(w, r, http.StatusOK, CreateResponse{/'
try "删除返回 200" handler.go 's/w.WriteHeader(http.StatusNoContent)/w.WriteHeader(http.StatusOK)/'
try "405 没有 Allow" handler.go 's/if e.Allow != "" {/if false {/'
try "429 没有 Retry-After" handler.go 's/if ra := retryAfterHeader(e); ra != "" {/if ra := retryAfterHeader(e); false {\n\t\t_ = ra/'
try "RetryAfter 为 0 也发头" errors.go 's/if e.RetryAfter <= 0 {/if e.RetryAfter < 0 {/'
try "日志里带查询串" handler.go 's/"route", r.Pattern,/"route", r.URL.String(),/'
try "续期用真实时钟判断" handler.go 's/ValidateRenew(&req, h.opt.Now())/ValidateRenew(\&req, time.Now())/'
try "创建不应用操作员的上限" handler.go 's/ValidateCreate(&req, h.opt.Limits)/ValidateCreate(\&req, Limits{})/'
exit $rc
```

运行：

```bash
bash demo/mutate-server.sh 2>&1 | grep -v '^    '
```

你应该看到（节选，时间/数字会略有出入）：

```
✓ 变异被抓住: Pending 不能进 Running
✓ 变异被抓住: Terminated 还有出边
✓ 变异被抓住: Failed 删不掉
✓ 变异被抓住: 同一个状态算迁移
✓ 变异被抓住: Paused 不算活着
✓ 变异被抓住: timeout 下限差一
✓ 变异被抓住: timeout 换成纳秒会回绕
✓ 变异被抓住: timeout 上限差一
✓ 变异被抓住: timeout 上限不生效
✓ 变异被抓住: metadata 保留前缀可以设置
✓ 变异被抓住: 删除保留键被当成无害
✓ 变异被抓住: metadata 值不检查
✓ 变异被抓住: 环境变量的保留前缀可以设置
✓ 变异被抓住: 零数量的资源被接受
✓ 变异被抓住: 只有单位的数量被当成零以外的数
✓ 变异被抓住: 数量后面可以跟任意东西
✓ 变异被抓住: 镜像 URI 中间可以有空格
✓ 变异被抓住: 入口的第一项可以为空
✓ 变异被抓住: 入口参数可以含 NUL
✓ 变异被抓住: windows 平台被拒绝
✓ 变异被抓住: 池模式下还能指定镜像
✓ 变异被抓住: 声明的秒数允许前导零
✓ 变异被抓住: 声明的秒数允许任意字节
✓ 变异被抓住: 声明的秒数不限长度（累加回绕）
✓ 变异被抓住: renewalPolicy 只检查下限
✓ 变异被抓住: 两种写法不一致也放行
✓ 变异被抓住: 续期到现在也算在未来
✓ 变异被抓住: 续期不要求 expiresAt
✓ 变异被抓住: 端口允许前导零
✓ 变异被抓住: 端口上限差一
✓ 变异被抓住: pageSize 上限差一
✓ 变异被抓住: 分页参数不检查上限
✓ 变异被抓住: metadata 过滤允许重复的键
✓ 变异被抓住: metadata 过滤允许空键
✓ 变异被抓住: 重复删除报错
✓ 变异被抓住: 状态过滤区分大小写
✓ 变异被抓住: metadata 过滤变成或
✓ 变异被抓住: 不存在的键等于空值
✓ 变异被抓住: 列表倒序
✓ 变异被抓住: 分页起点错一页
✓ 变异被抓住: 正好到点的不算过期
✓ 变异被抓住: 失败的沙箱也被过期
✓ 变异被抓住: 不活着的沙箱也能改 metadata
✓ 变异被抓住: 不活着的沙箱也能续期
✓ 变异被抓住: 续期不统一成 UTC
✓ 变异被抓住: 补丁里的 null 不删除
✓ 变异被抓住: 合并后的键数不限制
✓ 变异被抓住: 创建时共享调用方的 metadata
✓ 变异被抓住: 返回的副本共享 metadata
✓ 变异被抓住: 清理完成后记录还在
✓ 变异被抓住: ID 撞了就覆盖
✓ 变异被抓住: UUID 的版本位不对
✓ 变异被抓住: 响应带着镜像仓库凭据
✓ 变异被抓住: 请求体里的未知字段被忽略
✓ 变异被抓住: 对象后面的垃圾被忽略
✓ 变异被抓住: null 请求体被当成空对象
✓ 变异被抓住: 不检查 Content-Type 的值
✓ 变异被抓住: 请求体大小不设限
✓ 变异被抓住: 任何请求 ID 都沿用
✓ 变异被抓住: 请求 ID 长度上限差一
✓ 变异被抓住: ErrAbortHandler 被吃掉
✓ 变异被抓住: 意外的错误原样发给客户端
✓ 变异被抓住: 不规范的路径只检查空段
✓ 变异被抓住: 不可能存在的 ID 也去问 Service
✓ 变异被抓住: 没 Running 也给出访问地址
✓ 变异被抓住: expires 与 use_server_proxy 可以同时给
✓ 变异被抓住: 签名地址假装成功
✓ 变异被抓住: 泛域名地址拼错
✓ 变异被抓住: 头的名字不一致
✓ 变异被抓住: 总页数向下取整
✓ 变异被抓住: 最后一页还有下一页
✓ 变异被抓住: 没有结果时 items 是 null
✓ 变异被抓住: 创建响应没有 Location
✓ 变异被抓住: 响应允许被缓存
✓ 变异被抓住: 创建返回 200
✓ 变异被抓住: 删除返回 200
✓ 变异被抓住: 405 没有 Allow
✓ 变异被抓住: 429 没有 Retry-After
✓ 变异被抓住: RetryAfter 为 0 也发头
✓ 变异被抓住: 日志里带查询串
✓ 变异被抓住: 续期用真实时钟判断
✓ 变异被抓住: 创建不应用操作员的上限
```

运行：

```bash
go build ./... && go vet ./server/... ./cmd/server/ && go test -race -count=1 ./server/... ./ingress/... 2>&1 | tail -8
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniosb/server	1.481s
ok  	example.com/miniosb/ingress	7.772s
ok  	example.com/miniosb/ingress/ws	1.631s
```

## 这一课留下的缺口

1. **没有认证。** 任何人都能创建、删除任何沙箱。这是 O.29 的事（API Key、租户隔离、配额）。在那之前这个服务只能放在可信网络里。
2. **offset 分页。** `page` / `pageSize` 简单，但删除会让后面的页前移（翻页时可能漏掉一个），大偏移量在数据库里是 O(n)。游标分页（"从这个 ID 之后的 N 个"）没有这些问题，代价是不能"跳到第 7 页"。
3. **列表是全量扫描。** 内存实现对每个请求把所有沙箱过一遍再排序；Kubernetes 实现要靠 label selector 把过滤下推到 API server（下一课）。
4. **创建不是幂等的。** 客户端超时重试会创建两个沙箱。上游同样没有幂等键；常见的解法是 `Idempotency-Key` 头加一张短期的去重表。
5. **没有请求级别的超时和取消。** `r.Context()` 传给了 Service，但内存实现不看它。真正的实现里创建可能很慢，客户端断开时应该停止。
6. **日志是文本。** 访问日志没有结构化的指标（延迟分布、按路由的状态码计数）。可观测性那一块（OpenTelemetry）会回来补。
7. **`Tick` 是假的。** 真实的运行时里状态变化来自控制器，且可能乱序、重复；内存实现里它们是确定的。这正是契约测试要覆盖的——下一课会发现内存实现没暴露的问题（比如读到旧状态再写）。
8. **暂停/恢复、快照、网络策略、凭据保险库、模板：没做。** 状态机里留着 `Pausing/Paused/Resuming`，因为客户端要能容忍这些状态，但没有接口能进入它们。

下一课（O.28）：把 `Service` 接到 Kubernetes——创建 `BatchSandbox`，从它的状态推导出 API 的状态，通过同一套契约测试。

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 解码宽松，忽略未知字段 | 拼写错误被当成“没有这个字段”，创建出永不过期的沙箱而用户以为设了一小时；开 `DisallowUnknownFields`，拒绝多余内容和 `null` 体 |
| 状态存成字段 | 多了一个会和现实不一致的副本；状态应从对象现状推导 |
| 校验失败有时 400 有时 422 | 规范与实现不一致，客户端要写两套处理；统一 400 |
| 删除接口返回 404 当作失败 | 幂等语义不清；明确 DELETE 对已不存在对象的行为并写进契约 |
| 分页游标暴露内部偏移 | 实现一换游标就失效；游标不透明且校验 |

## 思考题

1. （原理）为什么先做内存实现再接 Kubernetes？
2. （变形）创建为什么返回 202 而不是 201？
3. （场景）客户端抱怨“我设了 timeout 但没生效”，你先查什么？

## 艾宾浩斯复习区

**次日**：不看代码，画出 server 的四层结构及依赖方向。
**第 4 天**：手写严格 JSON 解码函数：拒绝未知字段、拒绝尾随内容、拒绝 `null`，并写表格测试。

- 答案要点（先自己做，再看答案）
    1. 内存实现让你在没有任何外部依赖时把 API 行为测清楚；之后的 k8s 实现必须通过同一契约测试，保证换实现不改 API。内存里天然成立的东西（原子性、读到刚写的）在 k8s 里都不成立，正好检验接口设计。
    2. 创建是异步的，返回时沙箱只是 Pending；202 表达“已接受、尚未完成”，调用方应轮询状态。
    3. 看是否拼错字段名（严格解码应已返回 400）、单位是秒还是纳秒、以及服务端 `MaxTimeout` 是否把它限制住了。

> ⚠️
>
> **需核对**：上游 server 是 Python（FastAPI）约 3.7 万行，本课只取生命周期骨架；其校验返回 422 与规范中的 400 不一致，本课统一为 400。
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 OpenSandbox 的接口字段、注解名、默认数值以官方仓库为准（本课程是教学复刻，不是官方实现），来源链接未逐条在线核对。

---

上一篇：[O.26 Ingress：活跃度与访问即续期](O.26-Ingress%EF%BC%9A%E6%B4%BB%E8%B7%83%E5%BA%A6%E4%B8%8E%E8%AE%BF%E9%97%AE%E5%8D%B3%E7%BB%AD%E6%9C%9F.md)　｜　下一篇：[O.28 Server：接入 Kubernetes](O.28-Server%EF%BC%9A%E6%8E%A5%E5%85%A5-Kubernetes.md)
