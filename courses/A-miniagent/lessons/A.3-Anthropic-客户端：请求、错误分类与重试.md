# A.3 Anthropic 客户端：请求、错误分类与重试

> 必修 ｜ 建议 90 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 A · P0 必修｜预计 90 分钟｜前置：A.2｜**逐课可敲**：按顺序把下面的代码敲进同一个项目，每课结束都能编译并通过测试

## 🎯 今天学什么

把“一次调用”拆成两层：`once` 管一次 HTTP 尝试，`Stream` 管重试策略。核心规则有三条：只重试“重试有意义”的错误；服务器给了 `retry-after` 就听它的（但设上限）；**已经把输出给用户看过就不能重试**。你还会定义整个项目最重要的接口 `Provider`，让后面所有测试都能不联网。

## 为什么要有这一课（和你的工作的联系）

任何调用外部 API 的运维工具都要处理限流和过载。这一课的退避、`retry-after`、“输出过就不重试”的规则，可以直接搬到你写的告警回调、查询 VictoriaMetrics/Loki 的客户端里。

## 跟敲

接着上一课的项目往下敲（规则同 A.1：「新建」「整体替换」「修改」）。卡住时对照配套参考仓库的快照目录 `03-a3`。

**第 1 步：请求与接口。** 先把"向模型提一次请求要带什么"定下来：模型名、`max_tokens`（**必填**，API 不会替你猜）、系统提示词、消息历史、工具定义。再定义整个程序里最重要的一个接口 `Provider`：给它一个请求，它一边流式回调、一边返回完整结果。

**为什么要抽成接口？** 因为后面所有测试都不想真的联网：我们会写一个"剧本化"的假 Provider，让 Agent 循环、工具、压缩……全部可以确定性地测试。真实的 Anthropic 客户端只是这个接口的一个实现。

两个和**提示词缓存**有关的细节先预留好：系统提示词是**块数组**而不是字符串（因为 `cache_control` 要挂在某个块上），工具定义也能带 `cache_control`。第 10 课会真正用它。

**新建 `llm/provider.go`**

```go
package llm

import (
	"context"
	"encoding/json"
)

// CacheControl 标记"到这里为止的前缀可以被缓存"。目前 API 只支持 ephemeral 一种。
type CacheControl struct {
	Type string `json:"type"`
}

// Ephemeral 返回一个 ephemeral 缓存标记。
func Ephemeral() *CacheControl { return &CacheControl{Type: "ephemeral"} }

// SystemBlock 是系统提示词里的一个文本块。
type SystemBlock struct {
	Type         string        `json:"type"`
	Text         string        `json:"text"`
	CacheControl *CacheControl `json:"cache_control,omitempty"`
}

// SystemText 构造一个普通的系统提示词块。
func SystemText(s string) SystemBlock { return SystemBlock{Type: TypeText, Text: s} }

// ToolDef 是告诉模型"你可以调用这个工具"的定义。
type ToolDef struct {
	Name        string `json:"name"`
	Description string `json:"description"`
	// InputSchema 是描述参数的 JSON Schema，顶层必须是 object。
	InputSchema  json.RawMessage `json:"input_schema"`
	CacheControl *CacheControl   `json:"cache_control,omitempty"`
}

// Request 是一次模型调用的输入。
type Request struct {
	// 模型名。
	Model string
	// 最多生成多少 token。API 要求必填。
	MaxTokens int
	// 系统提示词。
	System []SystemBlock
	// 对话历史。
	Messages []Message
	// 可用的工具。
	Tools []ToolDef
}

// Handler 接收流式过程中的实时事件，全部可选。
type Handler struct {
	// 文本增量。
	OnText func(string)
	// 思考增量。
	OnThinking func(string)
	// 模型开始调用某个工具（参数还没生成完）。
	OnToolStart func(id, name string)
}

// Provider 是"能回答请求的东西"。真实实现见 Anthropic；测试里用 Script（第 4 课）。
type Provider interface {
	// Stream 发送请求，流式回调 h，结束后返回完整的响应。ctx 取消时尽快返回。
	Stream(ctx context.Context, req Request, h Handler) (Response, error)
}
```

**第 2 步：给 `APIError` 加请求 ID。** 排查线上问题时，服务端日志靠 `request-id` 定位，所以错误里要带上它。

**修改 `llm/errors.go`**：把「旧」换成「新」（旧文本在文件里恰好出现一次）

旧：

```go
	// 服务器通过 retry-after 头建议的等待时间，没有则为 0。
	RetryAfter time.Duration
}

func (e *APIError) Error() string {
	if e.Status != 0 {
		return fmt.Sprintf("anthropic: %d %s: %s", e.Status, e.Type, e.Message)
	}
	return fmt.Sprintf("anthropic: %s: %s", e.Type, e.Message)
}
```

新：

```go
	// 服务器通过 retry-after 头建议的等待时间，没有则为 0。
	RetryAfter time.Duration
	// 服务器给的请求 ID，找服务端日志用。
	RequestID string
}

func (e *APIError) Error() string {
	s := fmt.Sprintf("anthropic: %s: %s", e.Type, e.Message)
	if e.Status != 0 {
		s = fmt.Sprintf("anthropic: %d %s: %s", e.Status, e.Type, e.Message)
	}
	if e.RequestID != "" {
		s += " (request-id " + e.RequestID + ")"
	}
	return s
}
```

**第 3 步：HTTP 客户端。** 把一次调用拆成两层：`Stream` 管**重试策略**，`once` 管**一次尝试**。

重试有三条铁律，每一条都对应一个测试：

1. **只重试"重试有意义"的错误**：网络断了、限流、过载、5xx。`401` 密钥错、`400` 请求格式错，重试多少次结果都一样，只会白白等待。
2. **服务器说等多久就等多久**：`429` 时 `retry-after` 头给了建议等待时间，优先于我们自己的退避。但要设上限，不能服务器说等一小时就真的等一小时。
3. **已经把输出给用户看了，就不能重试**。流到一半断了，如果此时重来一遍，用户屏幕上会出现重复的文字。只有"一个字都还没输出"时重试才是安全的。

另外两个细节：用 `ctx` 控制取消——用户按 Ctrl-C 时 HTTP 连接立刻断开；密钥只放在请求头里，错误信息里绝不会出现。

**新建 `llm/anthropic.go`**

```go
package llm

import (
	"bytes"
	"context"
	"encoding/json"
	"errors"
	"io"
	"math/rand/v2"
	"net/http"
	"strconv"
	"strings"
	"time"
)

const (
	// DefaultBaseURL 是 Anthropic API 的地址。
	DefaultBaseURL = "https://api.anthropic.com"
	// APIVersion 是 anthropic-version 请求头的值。
	APIVersion = "2023-06-01"
	// DefaultModel 是默认模型名。模型名会更新换代，建议用环境变量 MINIAGENT_MODEL 覆盖。
	DefaultModel = "claude-sonnet-5-5"
	// maxRetryAfter 是我们愿意听从的 retry-after 上限。
	maxRetryAfter = 60 * time.Second
)

// Anthropic 是 Provider 的真实实现，说 Anthropic Messages API 的流式协议。
type Anthropic struct {
	// API 地址，空表示 DefaultBaseURL。
	BaseURL string
	// 密钥，放在 x-api-key 请求头里。
	APIKey string
	// HTTP 客户端，nil 表示 http.DefaultClient。流式响应可能持续很久，所以不要给它设整体超时。
	HTTP *http.Client
	// 最多重试几次（不含第一次）。0 表示不重试。
	MaxRetries int
	// 第 attempt 次失败后（从 0 开始）等多久再试。nil 表示指数退避加抖动。
	Backoff func(attempt int) time.Duration
	// 睡眠函数，测试里换成记录器。nil 表示真的睡，且 ctx 取消时立刻醒来。
	Sleep func(ctx context.Context, d time.Duration) error
}

// FromEnv 根据环境变量构造客户端：ANTHROPIC_API_KEY 必填，ANTHROPIC_BASE_URL 可选。
func FromEnv(getenv func(string) string) (*Anthropic, error) {
	key := getenv("ANTHROPIC_API_KEY")
	if key == "" {
		return nil, errors.New("缺少环境变量 ANTHROPIC_API_KEY")
	}
	return &Anthropic{BaseURL: getenv("ANTHROPIC_BASE_URL"), APIKey: key, MaxRetries: 4}, nil
}

// wireRequest 是发给 API 的 JSON。
type wireRequest struct {
	Model     string        `json:"model"`
	MaxTokens int           `json:"max_tokens"`
	System    []SystemBlock `json:"system,omitempty"`
	Messages  []Message     `json:"messages"`
	Tools     []ToolDef     `json:"tools,omitempty"`
	Stream    bool          `json:"stream"`
}

// netError 表示"网络层的问题"：连不上、连接被重置、响应体读到一半断了。这类错误值得重试。
type netError struct{ err error }

func (e *netError) Error() string { return e.err.Error() }
func (e *netError) Unwrap() error { return e.err }

// Stream 实现 Provider。
func (c *Anthropic) Stream(ctx context.Context, req Request, h Handler) (Response, error) {
	body, err := json.Marshal(wireRequest{
		Model: req.Model, MaxTokens: req.MaxTokens, System: req.System,
		Messages: req.Messages, Tools: req.Tools, Stream: true,
	})
	if err != nil {
		return Response{}, err
	}
	for attempt := 0; ; attempt++ {
		resp, emitted, err := c.once(ctx, body, h)
		if err == nil {
			return resp, nil
		}
		if ctx.Err() != nil {
			return Response{}, ctx.Err()
		}
		if emitted || attempt >= c.MaxRetries || !shouldRetry(err) {
			return Response{}, err
		}
		wait := c.backoff(attempt)
		var ae *APIError
		if errors.As(err, &ae) && ae.RetryAfter > 0 {
			wait = min(ae.RetryAfter, maxRetryAfter)
		}
		if err := c.sleep(ctx, wait); err != nil {
			return Response{}, err
		}
	}
}

func shouldRetry(err error) bool {
	var ae *APIError
	if errors.As(err, &ae) {
		return ae.Retryable()
	}
	var ne *netError
	return errors.As(err, &ne)
}

func (c *Anthropic) backoff(attempt int) time.Duration {
	if c.Backoff != nil {
		return c.Backoff(attempt)
	}
	d := min(500*time.Millisecond<<attempt, 8*time.Second)
	return d + time.Duration(rand.Int64N(int64(d/4)+1)) // 加最多 25% 的抖动，避免大家同时重试
}

func (c *Anthropic) sleep(ctx context.Context, d time.Duration) error {
	if c.Sleep != nil {
		return c.Sleep(ctx, d)
	}
	t := time.NewTimer(d)
	defer t.Stop()
	select {
	case <-t.C:
		return nil
	case <-ctx.Done():
		return ctx.Err()
	}
}

// once 做一次尝试。emitted 表示是否已经通过回调把内容交给了调用方（此时不能再重试）。
func (c *Anthropic) once(ctx context.Context, body []byte, h Handler) (resp Response, emitted bool, err error) {
	base := strings.TrimRight(c.BaseURL, "/")
	if base == "" {
		base = DefaultBaseURL
	}
	hreq, err := http.NewRequestWithContext(ctx, http.MethodPost, base+"/v1/messages", bytes.NewReader(body))
	if err != nil {
		return resp, false, err
	}
	hreq.Header.Set("x-api-key", c.APIKey)
	hreq.Header.Set("anthropic-version", APIVersion)
	hreq.Header.Set("content-type", "application/json")
	client := c.HTTP
	if client == nil {
		client = http.DefaultClient
	}
	hres, err := client.Do(hreq)
	if err != nil {
		return resp, false, &netError{err}
	}
	defer hres.Body.Close()
	if hres.StatusCode != http.StatusOK {
		return resp, false, parseHTTPError(hres)
	}

	// 包一层回调，记录"是否已经往外输出过东西"。
	acc := &Accumulator{
		OnText: func(s string) {
			emitted = true
			if h.OnText != nil {
				h.OnText(s)
			}
		},
		OnThinking: func(s string) {
			emitted = true
			if h.OnThinking != nil {
				h.OnThinking(s)
			}
		},
		OnToolStart: func(id, name string) {
			emitted = true
			if h.OnToolStart != nil {
				h.OnToolStart(id, name)
			}
		},
	}
	er := &errReader{r: hres.Body}
	err = ReadSSE(er, func(ev SSEEvent) error { return acc.Feed(ev) })
	if er.err != nil {
		return resp, emitted, &netError{er.err} // 读响应体时出错：网络问题
	}
	if err != nil {
		return resp, emitted, err // 事件内容有问题，或者流中途的 error 事件
	}
	resp, err = acc.Response()
	if err != nil {
		var ae *APIError
		if errors.As(err, &ae) {
			return resp, emitted, err
		}
		return resp, emitted, &netError{io.ErrUnexpectedEOF} // 流提前结束了
	}
	return resp, emitted, nil
}

// errReader 记住底层读取遇到的错误，用来区分"网络出错"和"内容出错"。
type errReader struct {
	r   io.Reader
	err error
}

func (e *errReader) Read(p []byte) (int, error) {
	n, err := e.r.Read(p)
	if err != nil && err != io.EOF {
		e.err = err
	}
	return n, err
}

// parseHTTPError 把非 200 的响应变成 *APIError。
func parseHTTPError(res *http.Response) error {
	b, _ := io.ReadAll(io.LimitReader(res.Body, 1<<20))
	ae := &APIError{
		Status:     res.StatusCode,
		RetryAfter: parseRetryAfter(res.Header.Get("retry-after")),
		RequestID:  res.Header.Get("request-id"),
	}
	var e struct {
		Error struct {
			Type    string `json:"type"`
			Message string `json:"message"`
		} `json:"error"`
		RequestID string `json:"request_id"`
	}
	if json.Unmarshal(b, &e) == nil && e.Error.Type != "" {
		ae.Type, ae.Message = e.Error.Type, e.Error.Message
		if ae.RequestID == "" {
			ae.RequestID = e.RequestID
		}
		return ae
	}
	// 不是预期的 JSON（比如网关返回的 HTML 错误页）：保留一小段原文。
	ae.Type = "http_error"
	ae.Message = strings.TrimSpace(string(b[:min(len(b), 200)]))
	if ae.Message == "" {
		ae.Message = res.Status
	}
	return ae
}

// parseRetryAfter 解析 retry-after 头（秒数，可以是小数）。无法解析返回 0。
func parseRetryAfter(s string) time.Duration {
	f, err := strconv.ParseFloat(strings.TrimSpace(s), 64)
	if err != nil || f <= 0 {
		return 0
	}
	return time.Duration(f * float64(time.Second))
}
```

**第 4 步：测试。** 用 `httptest.Server` 扮演 Anthropic。每个测试都让假服务器记录收到了什么，然后断言：请求头、请求体、重试次数、等待时间、错误内容。`Sleep` 换成记录器，所以不用真的等。

**新建 `llm/anthropic_test.go`**

```go
package llm

import (
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"net/http"
	"net/http/httptest"
	"strings"
	"sync"
	"sync/atomic"
	"testing"
	"time"
)

// fakeServer 按顺序用 handlers 里的函数回答第 1、2、3…次请求；超出的次数沿用最后一个。
type fakeServer struct {
	*httptest.Server
	hits atomic.Int32
	mu   sync.Mutex
	last []byte // 最近一次收到的请求体
	hdr  http.Header
}

func newFake(t *testing.T, handlers ...func(w http.ResponseWriter, r *http.Request)) *fakeServer {
	t.Helper()
	f := &fakeServer{}
	f.Server = httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		n := int(f.hits.Add(1))
		b, _ := io.ReadAll(r.Body)
		f.mu.Lock()
		f.last, f.hdr = b, r.Header.Clone()
		f.mu.Unlock()
		if r.URL.Path != "/v1/messages" || r.Method != http.MethodPost {
			http.Error(w, "bad route", 404)
			return
		}
		i := n - 1
		if i >= len(handlers) {
			i = len(handlers) - 1
		}
		handlersi
	}))
	t.Cleanup(f.Close)
	return f
}

func okStream(w http.ResponseWriter, _ *http.Request) {
	w.Header().Set("content-type", "text/event-stream")
	_, _ = w.Write([]byte(textStream))
}

func errorJSON(status int, typ, msg string, hdr map[string]string) func(http.ResponseWriter, *http.Request) {
	return func(w http.ResponseWriter, _ *http.Request) {
		for k, v := range hdr {
			w.Header().Set(k, v)
		}
		w.WriteHeader(status)
		_, _ = fmt.Fprintf(w, `{"type":"error","error":{"type":%q,"message":%q},"request_id":"req_body"}`, typ, msg)
	}
}

func client(f *fakeServer, retries int) (*Anthropic, *[]time.Duration) {
	var sleeps []time.Duration
	return &Anthropic{
		BaseURL: f.URL, APIKey: "sk-test-secret", MaxRetries: retries,
		Backoff: func(attempt int) time.Duration { return time.Duration(attempt+1) * 100 * time.Millisecond },
		Sleep:   func(_ context.Context, d time.Duration) error { sleeps = append(sleeps, d); return nil },
	}, &sleeps
}

var simpleReq = Request{
	Model: "claude-test", MaxTokens: 1024,
	System:   []SystemBlock{{Type: TypeText, Text: "你是助手", CacheControl: Ephemeral()}},
	Messages: []Message{UserText("你好")},
	Tools:    []ToolDef{{Name: "ls", Description: "列目录", InputSchema: json.RawMessage(`{"type":"object","properties":{}}`)}},
}

func TestStreamHappyPath(t *testing.T) {
	f := newFake(t, okStream)
	c, _ := client(f, 0)
	var text strings.Builder
	resp, err := c.Stream(context.Background(), simpleReq, Handler{OnText: func(s string) { text.WriteString(s) }})
	if err != nil {
		t.Fatal(err)
	}
	if resp.Message.Text() != "你好，世界" || text.String() != "你好，世界" || resp.StopReason != StopEndTurn {
		t.Fatalf("%+v / %q", resp, text.String())
	}

	// 请求头
	if f.hdr.Get("x-api-key") != "sk-test-secret" || f.hdr.Get("anthropic-version") != "2023-06-01" ||
		!strings.HasPrefix(f.hdr.Get("content-type"), "application/json") {
		t.Fatalf("请求头不对: %v", f.hdr)
	}
	// 请求体
	var body map[string]any
	if err := json.Unmarshal(f.last, &body); err != nil {
		t.Fatal(err)
	}
	if body["model"] != "claude-test" || body["max_tokens"] != float64(1024) || body["stream"] != true {
		t.Fatalf("请求体: %s", f.last)
	}
	sys := body["system"].([]any)[0].(map[string]any)
	if sys["text"] != "你是助手" || sys["cache_control"].(map[string]any)["type"] != "ephemeral" {
		t.Fatalf("system: %v", sys)
	}
	msgs := body["messages"].([]any)
	if len(msgs) != 1 || msgs[0].(map[string]any)["role"] != "user" {
		t.Fatalf("messages: %v", msgs)
	}
	tools := body["tools"].([]any)[0].(map[string]any)
	if tools["name"] != "ls" || tools["input_schema"].(map[string]any)["type"] != "object" {
		t.Fatalf("tools: %v", tools)
	}
	t.Logf("请求体: %s", f.last)
}

func TestRetryHonorsRetryAfterThenSucceeds(t *testing.T) {
	f := newFake(t,
		errorJSON(529, "overloaded_error", "Overloaded", map[string]string{"retry-after": "3"}),
		errorJSON(500, "api_error", "Internal", nil),
		okStream,
	)
	c, sleeps := client(f, 4)
	resp, err := c.Stream(context.Background(), simpleReq, Handler{})
	if err != nil || resp.Message.Text() != "你好，世界" {
		t.Fatalf("resp=%v err=%v", resp.Message.Text(), err)
	}
	if f.hits.Load() != 3 || len(*sleeps) != 2 {
		t.Fatalf("请求 %d 次，睡眠 %v", f.hits.Load(), *sleeps)
	}
	// 第一次：服务器要求 3 秒，优先于我们自己的退避；第二次：没有 retry-after，用自己的退避（attempt=1 → 200ms）。
	if (*sleeps)[0] != 3*time.Second || (*sleeps)[1] != 200*time.Millisecond {
		t.Fatalf("等待时间 %v", *sleeps)
	}
	t.Logf("请求 %d 次；等待 %v", f.hits.Load(), *sleeps)
}

func TestRetryAfterIsCapped(t *testing.T) {
	f := newFake(t, errorJSON(429, "rate_limit_error", "slow down", map[string]string{"retry-after": "3600"}), okStream)
	c, sleeps := client(f, 2)
	if _, err := c.Stream(context.Background(), simpleReq, Handler{}); err != nil {
		t.Fatal(err)
	}
	if (*sleeps)[0] != 60*time.Second {
		t.Fatalf("服务器说等 1 小时，我们最多听从 60 秒，实际 %v", *sleeps)
	}
}

func TestNoRetryOnAuthError(t *testing.T) {
	f := newFake(t, errorJSON(401, "authentication_error", "invalid x-api-key", map[string]string{"request-id": "req_123"}))
	c, sleeps := client(f, 4)
	_, err := c.Stream(context.Background(), simpleReq, Handler{})
	var ae *APIError
	if !errors.As(err, &ae) || ae.Status != 401 || ae.Type != "authentication_error" || ae.RequestID != "req_123" {
		t.Fatalf("err=%v", err)
	}
	if f.hits.Load() != 1 || len(*sleeps) != 0 {
		t.Fatalf("401 不该重试: 请求 %d 次", f.hits.Load())
	}
	if strings.Contains(err.Error(), "sk-test-secret") {
		t.Fatal("错误信息里不能出现密钥")
	}
	t.Logf("err = %v", err)
}

func TestGiveUpAfterMaxRetries(t *testing.T) {
	f := newFake(t, errorJSON(500, "api_error", "boom", nil))
	c, _ := client(f, 2)
	_, err := c.Stream(context.Background(), simpleReq, Handler{})
	if err == nil || f.hits.Load() != 3 {
		t.Fatalf("应该试 1+2 次后放弃: 请求 %d 次 err=%v", f.hits.Load(), err)
	}
}

func TestNonJSONErrorBody(t *testing.T) {
	f := newFake(t, func(w http.ResponseWriter, _ *http.Request) {
		w.WriteHeader(502)
		_, _ = w.Write([]byte("<html>Bad Gateway</html>"))
	})
	c, _ := client(f, 0)
	_, err := c.Stream(context.Background(), simpleReq, Handler{})
	var ae *APIError
	if !errors.As(err, &ae) || ae.Status != 502 || !strings.Contains(ae.Message, "Bad Gateway") || !ae.Retryable() {
		t.Fatalf("err=%v", err)
	}
}

func canned(events string) func(http.ResponseWriter, *http.Request) {
	return func(w http.ResponseWriter, _ *http.Request) {
		w.Header().Set("content-type", "text/event-stream")
		_, _ = w.Write([]byte(events))
	}
}

func TestMidStreamErrorBeforeOutputIsRetried(t *testing.T) {
	// 第一次：开了头就报过载，一个字都没输出 → 可以安全重试。
	f := newFake(t, canned(sse(
		"message_start", `{"type":"message_start","message":{"id":"m","usage":{}}}`,
		"error", `{"type":"error","error":{"type":"overloaded_error","message":"Overloaded"}}`,
	)), okStream)
	c, _ := client(f, 3)
	resp, err := c.Stream(context.Background(), simpleReq, Handler{})
	if err != nil || resp.Message.Text() != "你好，世界" || f.hits.Load() != 2 {
		t.Fatalf("err=%v hits=%d", err, f.hits.Load())
	}
}

func TestMidStreamErrorAfterOutputIsNotRetried(t *testing.T) {
	// 第一次：已经输出了半句话才报错。如果重试，用户会看到重复的文字，所以必须把错误交给上层。
	f := newFake(t, canned(sse(
		"message_start", `{"type":"message_start","message":{"id":"m","usage":{}}}`,
		"content_block_start", `{"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}`,
		"content_block_delta", `{"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"我正在"}}`,
		"error", `{"type":"error","error":{"type":"overloaded_error","message":"Overloaded"}}`,
	)), okStream)
	c, _ := client(f, 3)
	var got strings.Builder
	_, err := c.Stream(context.Background(), simpleReq, Handler{OnText: func(s string) { got.WriteString(s) }})
	var ae *APIError
	if !errors.As(err, &ae) || f.hits.Load() != 1 || got.String() != "我正在" {
		t.Fatalf("err=%v hits=%d got=%q", err, f.hits.Load(), got.String())
	}
}

func TestConnectionDropBeforeOutputIsRetried(t *testing.T) {
	// 第一次：直接把连接掐断（服务器 panic 后 net/http 会关闭连接）。
	f := newFake(t, func(w http.ResponseWriter, _ *http.Request) {
		hj, _ := w.(http.Hijacker)
		conn, _, _ := hj.Hijack()
		_ = conn.Close()
	}, okStream)
	c, _ := client(f, 3)
	resp, err := c.Stream(context.Background(), simpleReq, Handler{})
	if err != nil || resp.Message.Text() != "你好，世界" || f.hits.Load() != 2 {
		t.Fatalf("err=%v hits=%d", err, f.hits.Load())
	}
}

func TestContextCancelStopsStream(t *testing.T) {
	started := make(chan struct{})
	f := newFake(t, func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("content-type", "text/event-stream")
		_, _ = w.Write([]byte(sse(
			"message_start", `{"type":"message_start","message":{"id":"m","usage":{}}}`,
			"content_block_start", `{"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}`,
			"content_block_delta", `{"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"开头"}}`,
		)))
		w.(http.Flusher).Flush()
		close(started)
		<-r.Context().Done() // 一直挂着，直到客户端断开
	})
	c, _ := client(f, 3)
	ctx, cancel := context.WithCancel(context.Background())
	done := make(chan error, 1)
	go func() {
		_, err := c.Stream(ctx, simpleReq, Handler{})
		done <- err
	}()
	<-started
	time.Sleep(50 * time.Millisecond)
	cancel()
	select {
	case err := <-done:
		if !errors.Is(err, context.Canceled) {
			t.Fatalf("err=%v，期望 context.Canceled", err)
		}
		if f.hits.Load() != 1 {
			t.Fatalf("取消后不该重试: %d 次", f.hits.Load())
		}
	case <-time.After(3 * time.Second):
		t.Fatal("ctx 取消后 Stream 没有及时返回")
	}
}

func TestFromEnv(t *testing.T) {
	env := map[string]string{"ANTHROPIC_API_KEY": "k", "ANTHROPIC_BASE_URL": "http://localhost:1"}
	c, err := FromEnv(func(k string) string { return env[k] })
	if err != nil || c.APIKey != "k" || c.BaseURL != "http://localhost:1" || c.MaxRetries == 0 {
		t.Fatalf("%+v %v", c, err)
	}
	if _, err := FromEnv(func(string) string { return "" }); err == nil {
		t.Fatal("没有密钥应该报错")
	}
}

func TestParseRetryAfter(t *testing.T) {
	for in, want := range map[string]time.Duration{"3": 3 * time.Second, "0.5": 500 * time.Millisecond, "": 0, "abc": 0, "-1": 0, " 2 ": 2 * time.Second} {
		if got := parseRetryAfter(in); got != want {
			t.Errorf("parseRetryAfter(%q)=%v，期望 %v", in, got, want)
		}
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
go test ./llm -v -count=1 -run 'Stream|Retry|NoRetry|GiveUp|NonJSON|MidStream|Connection|ContextCancel|FromEnv|ParseRetry'
```

你应该看到（节选，时间/数字会略有出入）：

```
=== RUN   TestStreamHappyPath
    anthropic_test.go:118: 请求体: {"model":"claude-test","max_tokens":1024,"system":[{"type":"text","text":"你是助手","cache_control":{"type":"ephemeral"}}],"messages":[{"role":"user","content":[{"type":"text","text":"你好"}]}],"tools":[{"name":"ls","description":"列目录","input_schema":{"type":"object","properties":{}}}],"stream":true}
--- PASS: TestStreamHappyPath (0.00s)
=== RUN   TestRetryHonorsRetryAfterThenSucceeds
    anthropic_test.go:139: 请求 3 次；等待 [3s 200ms]
--- PASS: TestRetryHonorsRetryAfterThenSucceeds (0.00s)
=== RUN   TestRetryAfterIsCapped
--- PASS: TestRetryAfterIsCapped (0.00s)
=== RUN   TestNoRetryOnAuthError
    anthropic_test.go:167: err = anthropic: 401 authentication_error: invalid x-api-key (request-id req_123)
--- PASS: TestNoRetryOnAuthError (0.00s)
=== RUN   TestGiveUpAfterMaxRetries
--- PASS: TestGiveUpAfterMaxRetries (0.00s)
=== RUN   TestNonJSONErrorBody
--- PASS: TestNonJSONErrorBody (0.00s)
=== RUN   TestMidStreamErrorBeforeOutputIsRetried
--- PASS: TestMidStreamErrorBeforeOutputIsRetried (0.00s)
=== RUN   TestMidStreamErrorAfterOutputIsNotRetried
--- PASS: TestMidStreamErrorAfterOutputIsNotRetried (0.00s)
=== RUN   TestConnectionDropBeforeOutputIsRetried
--- PASS: TestConnectionDropBeforeOutputIsRetried (0.00s)
=== RUN   TestContextCancelStopsStream
--- PASS: TestContextCancelStopsStream (0.05s)
=== RUN   TestFromEnv
--- PASS: TestFromEnv (0.00s)
=== RUN   TestParseRetryAfter
--- PASS: TestParseRetryAfter (0.00s)
=== RUN   TestTruncatedStream
--- PASS: TestTruncatedStream (0.00s)
=== RUN   TestRetryable
--- PASS: TestRetryable (0.00s)
PASS
ok  	example.com/miniagent/llm	0.068s
```

运行：

```bash
go test ./... -count=1
```

你应该看到（节选，时间/数字会略有出入）：

```
ok  	example.com/miniagent/llm	0.066s
```

## 检查点

本课结束时：`go vet ./...` 无输出，`go test ./... -count=1` 全部通过。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 401/400 也重试 | 重试一万次结果相同，只会白白等待；要按状态码分类 |
| 无视 `retry-after`，只用自己的退避 | 被服务器再次限流；但也不能服务器说等一小时就真等一小时，要设上限 |
| 流到一半断了还重试 | 用户屏幕上出现重复的文字；只有“一个字都还没输出”时重试才安全 |
| 忘了用 `ctx` 控制 HTTP 请求 | 用户按 Ctrl-C 之后连接还挂着，进程退不干净 |
| 错误信息里带上完整请求头 | API 密钥泄露到日志；密钥只应出现在请求头里，不应出现在任何错误文本中 |
| 测试里真的 `time.Sleep` | 测试又慢又脆；把 `Sleep` 换成记录器，断言“等了多久”而不是真的等 |

## 思考题

1. （原理）为什么“已输出过”就不能重试？举一个具体后果。
2. （变形）如果改成非流式调用（一次拿回完整响应），这条规则还需要吗？
3. （场景）收到 `429` 且 `retry-after: 3600`，你的客户端应该怎么做？
4. （设计）为什么 `Provider` 是接口而不是直接用 `*Anthropic`？

## 艾宾浩斯复习区

**次日**：说出重试的三条铁律，以及哪些 HTTP 状态码值得重试。

**第 4 天**：画出 `Stream` → `once` 的调用关系，标出“重试决策”在哪一层做。

- 答案要点（先自己做，再看答案）
    1. 重试会重新生成回答，用户终端上已经显示的前半句会再显示一遍，形成重复文本；更糟的是模型可能给出不同的前半句。
    2. 不需要：没有任何输出给用户之前，任何失败都可以安全重试。这条规则是流式带来的代价。
    3. 超过上限就不等，把错误返回给上层并带上服务器建议的等待时间；不能让一个命令行工具挂一小时。
    4. 为了让 Agent 循环、工具、压缩等所有逻辑都能用假 Provider 确定性地测试；真实客户端只是其中一种实现，也方便以后换后端。

> ⚠️
>
> **需核对**：没有对真实 Anthropic API 联网验证；请求头（`x-api-key`、`anthropic-version`）、默认模型名和 `max_tokens` 均需对照最新官方文档核对。测试用 `httptest.Server` 模拟服务端。
>
> 基线：实测在 Go 1.24.7 / Linux；课程版本基线 Go 1.27.1 未逐项验证。涉及 Anthropic API 的字段、模型名、窗口大小、缓存规则以官方文档为准，来源链接未逐条在线核对。

---

上一篇：[A.2 流式响应：SSE 解析与内容块累积](A.2-%E6%B5%81%E5%BC%8F%E5%93%8D%E5%BA%94%EF%BC%9ASSE-%E8%A7%A3%E6%9E%90%E4%B8%8E%E5%86%85%E5%AE%B9%E5%9D%97%E7%B4%AF%E7%A7%AF.md)　｜　下一篇：[A.4 剧本化 Provider 与最小 Agent 循环](A.4-%E5%89%A7%E6%9C%AC%E5%8C%96-Provider-%E4%B8%8E%E6%9C%80%E5%B0%8F-Agent-%E5%BE%AA%E7%8E%AF.md)
