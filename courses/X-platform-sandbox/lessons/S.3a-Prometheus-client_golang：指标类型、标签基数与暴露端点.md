# S.3a Prometheus client_golang：指标类型、标签基数与暴露端点

> 必修 ｜ 建议 75 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 S · P0 必修｜预计 75 分钟｜前置：5.5a、4.6a｜你平时用 Prometheus，这一课让你从"被监控程序的作者"视角再看一遍

## 🎯 今天学什么

用 `client_golang` 给 Go 程序加指标：Counter、Gauge、Histogram 的语义和坑；标签基数为什么会把内存和抓取拖垮；Registry 注册规则；`promhttp` 的抓取端点怎么防住"抓取把自己拖死"；怎么用 `testutil` 写指标的单元测试。

## 为什么要有这一课（和你的工作的联系）

你天天在看 Grafana 面板和写 PromQL，但面板上每一条线都是某个程序里的一行 Go 代码写出来的。知道代码侧的约束，你就能解释为什么你调试的那个 p99 不准、为什么 Prometheus 的内存暂增、为什么某个 exporter 抓取超时。

## 1. 三种基本指标

- **Counter**：只增不减。`Add(-1)` 直接 panic；重启后从 0 开始，PromQL 的 `rate()` 会把它当作 reset 处理。
- **Gauge**：可增可减，表示"此刻的值"。
- **Histogram**：累计桶（`le` 是"小于等于"）+ `_sum` + `_count`。服务端用 `histogram_quantile` 从桶里**估算**分位数。

```go
reg := prometheus.NewRegistry()
h := prometheus.NewHistogram(prometheus.HistogramOpts{
	Name: "task_duration_seconds", Help: "d",
	Buckets: []float64{0.1, 0.5, 1},
})
reg.MustRegister(h)
for _, v := range []float64{0.05, 0.3, 0.3, 2.0} { h.Observe(v) }
```

## 2. 标签：基数是成本

每一个标签取值组合都是一条独立的时间序列。把用户 ID、请求 ID、完整 URL 路径放进标签，就是把无界集合当作维度。实测一个 `user_id` 标签 10 万个取值，仅客户端这一侧就增加约 38MiB 堆内存（约 396 字节/序列），一次抓取输出 4.5MB、耗时近 1 秒——还没算 Prometheus 服务端的存储和查询成本。

`WithLabelValues` 个数对不上会 **panic**，`GetMetricWithLabelValues` 返回 error。前者适合"标签是代码里写死的"，后者适合"标签来自输入"。

## 3. 桶要设计，不要照抄默认值

默认桶 `DefBuckets` = 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10，适合大多数 HTTP 延迟，不适合毫秒级或分钟级的业务。桶不满足分布时，分位数误差会很大（见代码先行）。用 `ExponentialBuckets(start, factor, count)` 很容易生成等比桶。

## 4. Registry：用自己的，不要默认的

`prometheus.DefaultRegisterer` 自带 Go 运行时和进程指标（实测该版本默认有 38 个），`NewRegistry()` 是空的。自己的 Registry 让测试互相隔离，也不会被某个依赖包的 `init()` 偷偷注册东西。重复注册同名同标签返回 `AlreadyRegisteredError`（可取出已有的 collector 复用）；同名但标签名或 Help 不同则直接报错。`MustRegister` 重复会 panic。

## 5. promhttp：暴露端点自己也要限流

```go
h := promhttp.HandlerFor(reg, promhttp.HandlerOpts{
	ErrorHandling:       promhttp.ContinueOnError, // 某个 collector 出错，其余指标仍返回 200
	MaxRequestsInFlight: 2,                        // 同时抓取上限，超过返回 503
	Timeout:             5 * time.Second,          // 抓取超时，超时返回 503
	EnableOpenMetrics:   false,
})
```

默认 `HTTPErrorOnError`：任一 collector 出错就整个返回 500。`ContinueOnError` 留下好的指标，但会隐藏错误，需要另外监控自身的错误计数。

## 代码先行

实测（Go 1.24.7，client_golang v1.23.2）：

```
[Counter / Gauge]
Counter.Add(-1) → panic: counter cannot decrease in value

[Histogram 暴露，观测值 0.05 0.3 0.3 2.0，桶 0.1 0.5 1]
task_duration_seconds_bucket{le="0.1"} 1
task_duration_seconds_bucket{le="0.5"} 3
task_duration_seconds_bucket{le="1"} 3
task_duration_seconds_bucket{le="+Inf"} 4
task_duration_seconds_sum 2.65
task_duration_seconds_count 4

[分位数估算误差（同一组数据，不同桶）]
粗桶 0.1/1/10      p50 真值=0.223 估计=0.478 | p99 真值=1.433 估计=7.028
DefBuckets          p50 真值=0.223 估计=0.229 | p99 真值=1.433 估计=2.051
指数桶 x1.5         p50 真值=0.223 估计=0.228 | p99 真值=1.433 估计=1.447

[标签基数]
WithLabelValues 个数不对 → panic: inconsistent label cardinality: expected 2 label values but got 1
GetMetricWithLabelValues 个数不对 → error（不 panic）
user_id 标签 100000 个取值 → 100000 条序列；堆增长 ≈ 37.8 MiB（约 396 字节/序列，仅客户端）
一次抓取：序列化 4500070 字节，耗时 945ms

[Registry]
第二次注册同名同标签 → duplicate metrics collector registration attempted；AlreadyRegisteredError=true
同名但标签名不同 / Help 不同 → a previously registered descriptor with the same fully-qualified name ... has different label names or a different help string
DefaultGatherer 默认已有 38 个指标（go_gc_duration_seconds, go_goroutines ...）；NewRegistry() 默认 0 个

[promhttp]
Content-Type="text/plain; version=0.0.4; charset=utf-8; escaping=underscores"
Accept-Encoding gzip → Content-Encoding="gzip"
ErrorHandling=HTTPErrorOnError   → HTTP 500，body 里是错误文字
ErrorHandling=ContinueOnError    → HTTP 200，只返回好的指标
3 个相隔 20ms 的并发抓取，每个耗时 300ms：
  不限制                → 状态 200 200 200
  MaxRequestsInFlight=1     → 状态 200 503 503
  Timeout=100ms             → 状态 503 503 503（都在 100ms 后返回）
EnableOpenMetrics=false，客户端 Accept openmetrics → 仍返回 text/plain
EnableOpenMetrics=true  → application/openmetrics-text，结尾有 # EOF

[testutil]
CollectAndCompare(错误期望) → 输出 -jobs_done_total 3 / +jobs_done_total 4 的 diff
lint: jobs_done: counter metrics should have "_total" suffix
lint: latency_ms: metric names should not contain abbreviated units
```

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 用户 ID、请求 ID、完整 URL 做标签 | 基数爆炸：客户端内存、抓取耗时、服务端存储都线性增长；标签应该是有限的枚举 |
| 照抄 DefBuckets | 分位数严重失真：粗桶下 p99 估 7.0，真值是 1.4 |
| 在默认 Registry 上写测试 | 测试之间互相干扰；包初始化重复注册直接 panic |
| 用 WithLabelValues 处理外部输入的标签 | 个数不匹配时进程 panic |
| Counter 名字没有 `_total`，单位缩写 | 违反命名约定，`testutil.GatherAndLint` 会报警，查询和告警规则不好写 |
| 抓取端点不设 MaxRequestsInFlight 和 Timeout | 抓取一慢就堆积，小监控拖垮大服务 |
| 用 ContinueOnError 却没监控自身错误 | 指标缺失无人发现 |
| 把 Histogram 的 Observe 放在热路径上且每次都 WithLabelValues | 每次查 map，热路径上应缓存返回的 Observer |

## 和你的工作的联系

你在 Grafana 上看到的"p99 延迟跳变"，很可能只是桶边界造成的假象；Prometheus 内存暴涨的常见原因是某个服务把高基数值放进了标签。排查时可以直接按这课的顺序找：标签基数→桶设计→抓取端点限流。

## 思考题

1. （原理）为什么 Histogram 的桶是累计的（`le` 表示小于等于），而不是各区间独立计数？
2. （变形）如果把所有观测值都落在最后一个有限桶之外，`histogram_quantile` 会得到什么结果？
3. （场景）某服务上线后 Prometheus 内存涿 30%，你怎么从抓取输出定位是哪个指标的哪个标签？
4. （设计）给沙箱平台设计执行延迟指标，标签应该有哪些？哪些绝对不能有？

## 编程实验（45–60 分钟）

1. 用自己的 Registry 注册 Counter、Gauge、Histogram，写测试输出抓取文本并用 `testutil.CollectAndCompare` 断言。
2. 用同一组观测值分别配粗桶、DefBuckets、指数桶，自己写一个分位数估算函数并对比真值，复现三行误差。
3. 制造高基数：循环创建 10 万个标签取值，测堆增长和抓取耗时；再用 `DeleteLabelValues` 和 `Reset` 清理。
4. 用 `httptest` 复现 `MaxRequestsInFlight` 与 `Timeout` 的状态码。
5. 用 `testutil.GatherAndLint` 对你的指标命名做检查。

## 艾宾浩斯复习区

**次日**：说出 Counter/Gauge/Histogram 的区别，并解释标签基数为什么是成本。

**第 4 天**：默写 `promhttp.HandlerOpts` 的三个防护选项及它们各自防的问题。

- 答案要点（先自己做，再看答案）
    1. 累计桶让每个桶都能独立解释为"小于等于某值的比例"，支持跨实例聚合、容忍部分桶缺失，并便于计算分位数。
    2. 落在最后一个有限桶之外时，分位数会被压到最高有限桶边界（服务端无法知道更大的值），这是一个典型的低估。
    3. 先对抓取输出按指标名统计行数，找出行数最多的指标，再对它按各标签统计不同取值数；服务端可用 TSDB 的基数统计。
    4. 可以有：语言运行时、结果类型（用 Reason 五分类）、租户组（有限）；绝对不能有：沙箱 ID、用户 ID、代码哈希、完整命令。

> ⚠️
>
> **需核对**：以上在 Go 1.24.7 下使用 client_golang **v1.23.2**（与本地 Go 兼容的较旧版本）实跑；课程基线 Go 1.27.1 与更新的 client_golang 未验证。Content-Type 里的 escaping=underscores 等细节随版本变化。序列内存和抓取耗时受机器影响，只看量级。分位数误差数字来自我写的估算函数（线性插值，和 Prometheus 服务端同思路），不是对 Prometheus 服务端的实测。

---

上一篇：[5.capstone 带 SQLite 的本地任务记录服务](../../../foundations/go-basics/5-http-db/5.capstone-%E5%B8%A6-SQLite-%E7%9A%84%E6%9C%AC%E5%9C%B0%E4%BB%BB%E5%8A%A1%E8%AE%B0%E5%BD%95%E6%9C%8D%E5%8A%A1.md)　｜　下一篇：[S.3b 自定义 Collector：写一个 sandbox exporter](S.3b-%E8%87%AA%E5%AE%9A%E4%B9%89-Collector%EF%BC%9A%E5%86%99%E4%B8%80%E4%B8%AA-sandbox-exporter.md)
