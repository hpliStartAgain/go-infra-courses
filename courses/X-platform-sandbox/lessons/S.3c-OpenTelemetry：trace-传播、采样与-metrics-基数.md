# S.3c OpenTelemetry：trace 传播、采样与 metrics 基数

> 进阶 ｜ 建议 75 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 S · P1 进阶｜预计 75 分钟｜前置：S.3a、5.4a、4.9b｜先学 Prometheus 再学它，工作中用到链路追踪再补也可以

## 🎯 今天学什么

OpenTelemetry（OTel）的 Go SDK 里最容易踩的几件事：①span 的父子关系靠 `context.Context` 传递；②没初始化 SDK 时一切都是 noop；③跨进程要显式注入/提取 `traceparent`；④采样器选错会让链路断在中间；⑤批处理导出器在进程退出前不 `Shutdown` 就丢数据；⑥metrics 同样有基数问题。

## 为什么要有这一课（和你的工作的联系）

你的监控里 Prometheus 管"数值"，Loki 管"日志"，而跨服务的一次调用谁慢、慢在哪一段，靠 trace。把 trace ID 写进日志（Loki）、把 TRACEPARENT 传给子进程（沙箱里的程序），就能把三类信号串起来。

## 1. span 的父子关系由 ctx 决定

`tracer.Start(ctx, name)` 返回新的 `ctx`，**它里面带着这个 span**。下一步要嵌套在它下面就传这个新 ctx；传旧 ctx 得到的是兄弟；传 `context.Background()` 则开启一条全新的 trace。

```go
ctx, run := tr.Start(context.Background(), "sandbox.run")
_, a := tr.Start(ctx, "cgroup.create"); a.End()   // run 的子 span
ctx2, b := tr.Start(ctx, "spawn")
_, c := tr.Start(ctx2, "wait")                      // wait 嵌套在 spawn 下
c.End(); b.End()
_, d := tr.Start(context.Background(), "orphan.cleanup") // 丢了 ctx：新 trace
d.End(); run.End()
```

`span.End()` 必须调用：导出器只导出已结束的 span，忽略 End 在后端看不到任何东西。重复 `End` 是安全的。

## 2. 没初始化 SDK = noop

全局的 TracerProvider 和 Propagator 默认都是 noop：`IsRecording()` 为 false，SpanContext 无效，`Fields()` 为空。也就是说**库代码可以放心埋点**，由主程序决定要不要真记录。反过来，主程序忘了初始化，结果就是一片空白，且不报错。

## 3. 跨进程传播

传播器没设置时，请求里没有 `traceparent` 头，服务端会开启一条独立的 trace。必须显式设置 `propagation.TraceContext{}`（W3C 标准）。沙箱场景里父进程到子进程没有 HTTP，就用环境变量 `TRACEPARENT` 传递同样格式的字符串。

```go
carrier := propagation.MapCarrier{}
propagation.TraceContext{}.Inject(ctx, carrier)
cmd.Env = append(os.Environ(), "TRACEPARENT="+carrier["traceparent"])
// 子进程里：用 Extract 从环境变量恢复 ctx，再 Start
```

## 4. 采样

- `TraceIDRatioBased(0.1)`：按 trace ID 哈希决定，与父的决定无关。
- `ParentBased(root)`：有父就跟随父的采样决定，没有父才用 root 采样器。

服务端用纯 `TraceIDRatioBased` 会把上游已经决定采样的链路继续随机丢弃，链路在这里断掉。常规做法是 `ParentBased(TraceIDRatioBased(...))`。

## 5. 错误与状态

`RecordError` 只添加一个 exception 事件，**不改变** span 的 Status。要把 span 标成失败必须再调用 `SetStatus(codes.Error, msg)`。`Ok` 是终态：一旦设置成 Ok，后面的 `SetStatus(Error)` 会被忽略。

## 6. 批处理与关机

`BatchSpanProcessor` 缓存 span，达到数量或时间才一起导出。进程退出前必须 `ForceFlush` 或 `Shutdown`，否则最后一批会丢。`Shutdown` 之后再产生的 span 会被静默丢弃。

## 7. Metrics 基数

和 Prometheus 一样：属性（attribute）里放高基数值会把时间序列撕爆。OTel metrics SDK 提供两种工具：`View` 的 `AttributeFilter` 把某些属性在 SDK 一侧丢掉；`WithCardinalityLimit(n)` 设置上限，超过的部分合并进一个溢出桶（`otel.metric.overflow`）。

## 代码先行

实测（Go 1.24.7，otel v1.38.0）：

```
[ctx 决定父子关系]
trace=51a5fc span=13038a parent=—        sandbox.run
trace=51a5fc span=68ef1d parent=13038a  cgroup.create
trace=51a5fc span=7a38c8 parent=13038a  spawn
trace=51a5fc span=b6b81e parent=7a38c8  wait
trace=0f521c span=708dd7 parent=—        orphan.cleanup      ← 丢了 ctx，另一条 trace

[End]
Start 后未 End：Started=1 Ended=0（导出的是 Ended 的 span，后端什么都看不到）
再次 End：Ended=1（重复 End 安全）

[noop]
未初始化 SDK：IsRecording=false  SpanContext.IsValid=false  TraceID=000...000
全局 propagator 默认：Fields()=[]

[HTTP 传播]
① 没有注入：发出的 traceparent=""
   client.call 在 trace=fb0f36，server.handle 在 trace=dd9f6f ← 两条不同的 trace
② TraceContext 注入：traceparent="00-88855f63...-01760bc1...-01"
   client.call 和 server.handle 同属 trace=88855f，server.handle 的 parent 是 client.call

[采样]
TraceIDRatioBased(0.1) 的 20000 个根 span：采样 2004 个
上游已采样、本服务只用 TraceIDRatioBased(0.1)：197/2000 个子 span 被保留 → 链路在这里断掉
ParentBased(Ratio 0.1)，上游已采样：2000/2000
ParentBased(AlwaysSample)，上游未采样：0/2000（跟随父的决定）
NeverSample：IsRecording=false Valid=true Sampled=false；traceparent 末尾是 -00

[错误状态]
只 RecordError：Status=Unset events=1（exception）
Error 之后再 SetStatus(Ok)：Status=Ok（可以覆盖）
Ok 之后再 SetStatus(Error)：Status=Ok（Ok 是终态，后续被忽略）

[批处理]
10 个 span 已 End：exporter 收到 0 个
ForceFlush 后：10
Shutdown 时把剩下的也冲出：累计 11
Shutdown 之后再产生 span：IsRecording=false，导出累计仍是 11（被静默丢弃）

[trace 串联日志和子进程]
日志行：{"level":"INFO","msg":"spawn","trace_id":"0453c95b...","span_id":"05e2a5cc..."}
child sees TRACEPARENT=00-0453c95b...-05e2a5cc...-01
子进程侧恢复后 payload.work 的 parent 就是 sandbox.run

[metrics 基数]
View(deny sandbox_id)：500 次加 1 → 3 个数据点（result=ok/timeout/oom）
CardinalityLimit=10：10 个数据点，溢出桶 otel.metric.overflow=491
```

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 当成嵌套传了旧 ctx | span 变成兄弟而不是父子，调用链视图不对 |
| 丢了 ctx，用 context.Background() | 新开一条 trace，和原链路断开 |
| 忘记 `span.End()` | 后端看不到这个 span |
| 忘记设置全局 propagator | 跨服务对不上，每边各自一条 trace，且没有任何报错 |
| 服务端用纯 TraceIDRatioBased | 上游采样的链路中途被丢弃，实测 2000 个只剩 197 个 |
| 只 RecordError 不 SetStatus | 错误率面板上这个 span 仍算成功 |
| 进程退出前不 Shutdown | 最后一批 span 丢失；这类短命令行工具尤其严重 |
| attribute 里放 sandbox_id、user_id | metrics 基数爆炸；用 View 过滤或设置 CardinalityLimit |

## 和你的工作的联系

你可以把沙箱的 `Run` 包成一个 span，把 trace ID 写进每一行日志（Loki 里用 trace_id 过滤），再把 TRACEPARENT 给沙箱里的程序。排查"某次执行为什么慢"时，从一个 trace ID 出发就能拉出排队、建 cgroup、启动、执行的分段耗时。

## 思考题

1. （原理）为什么 `tracer.Start` 要返回一个新的 ctx？
2. （变形）`NeverSample` 的 span 还会把 `traceparent` 传给下游吗？下游会怎么处理？
3. （场景）线上错误率面板显示 0%，但日志里有大量错误，你首先检查 trace 代码的哪一点？
4. （设计）沙箱执行很短（几百毫秒），且量很大，采样策略怎么设计？

## 编程实验（45–60 分钟）

1. 用内存 span recorder（`tracetest.SpanRecorder`）复现父子关系的三种写法。
2. 用 `httptest` 复现注入与不注入的区别，确认 trace ID 是否一致。
3. 用随机 trace ID（不要用固定值）测采样器的保留比例，复现"链路在中间断掉"。
4. 用计数型 exporter 复现 BatchProcessor 的丢数据和 Shutdown 后的静默丢弃。
5. 给 S.2 capstone 的 Run 加 span，用 TRACEPARENT 把 trace 传进沙箱里的 payload。

## 艾宾浩斯复习区

**次日**：说出 span 父子关系如何建立、跨进程靠什么传播。

**第 4 天**：解释 ParentBased 和 TraceIDRatioBased 的区别，以及各自何时使用。

- 答案要点（先自己做，再看答案）
    1. Go 没有线程局部存储，当前 span 只能放在 ctx 里显式传递；返回新 ctx 让调用方决定把这个 span 作为后续操作的父。
    2. 会，但末尾的 sampled 标志是 00，表示未采样；采用 ParentBased 的下游会跟随，不再采样。
    3. 检查是否只调用了 RecordError 而没有 SetStatus(codes.Error, ...)。
    4. 用 ParentBased，对根用比例采样；再加上"错误/慢请求优先保留"的尾部采样（由 Collector 完成，不在 SDK 内），并在日志里始终带 trace_id。

> ⚠️
>
> **需核对**：实测使用 Go 1.24.7 和 otel **v1.38.0**（与本地 Go 兼容的较旧版本），基线 Go 1.27.1 与更新版本未验证；metrics 的 `WithCardinalityLimit` 与溢出桶语义比较新，升级后请重新核对。所有实验都在内存中完成，**没有导出到真实的 OTLP Collector/Jaeger/Tempo**，也没有验证 OTLP 导出器的配置。第 4 题里的尾部采样是概念说明，没有实跑。

---

上一篇：[S.3b 自定义 Collector：写一个 sandbox exporter](S.3b-%E8%87%AA%E5%AE%9A%E4%B9%89-Collector%EF%BC%9A%E5%86%99%E4%B8%80%E4%B8%AA-sandbox-exporter.md)　｜　下一篇：[S.4a client-go 基础：限流、重试、超时与 fake clientset 的边界](S.4a-client-go-%E5%9F%BA%E7%A1%80%EF%BC%9A%E9%99%90%E6%B5%81%E3%80%81%E9%87%8D%E8%AF%95%E3%80%81%E8%B6%85%E6%97%B6%E4%B8%8E-fake-clientset-%E7%9A%84%E8%BE%B9%E7%95%8C.md)
