# S.3b 自定义 Collector：写一个 sandbox exporter

> 必修 ｜ 建议 75 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 S · P0 必修｜预计 75 分钟｜前置：S.3a、S.1c｜把 S.1c 学的 /proc 读取变成一个真正的 exporter，最贴近你的日常工作

## 🎯 今天学什么

普通指标适合"程序自己计数"。当数据源是**外部状态**（某些进程当前的 CPU、内存、fd）时，要用自定义 `Collector`：每次抓取时现读现算、现发现存在什么。你会写一个 **sandbox exporter**，把所有正在运行的沙箱 init 进程的 `/proc` 数据暴露成指标，并学会解决三个实际问题：进程消失的竞态、过期序列、并发抓取下的数据竞争。

## 为什么要有这一课（和你的工作的联系）

你维护过 node_exporter、各类 exporter 和自己的脚本。写一个正确的 exporter 不难，写一个"在容器不断创建销毁时也不出假数据、不产生幽灵序列、不负载过重"的 exporter 才是工程问题。

## 1. Collector 接口与契约

```go
type Collector interface {
	Describe(chan<- *Desc)   // 声明我会产出哪些指标家族
	Collect(chan<- Metric)   // 每次抓取时调用，把当前值送进来
}
```

- `Collect` 会被**并发调用**（多个 Prometheus 或手工 curl 同时抓取）。任何共享状态都要加锁或返回副本。
- 不要在 `Collect` 里持锁做 I/O：先把注册表拍快照（拷贝），再释放锁，再读 `/proc`。
- 用 `MustNewConstMetric` 构造每一个序列：Counter 用 `CounterValue`，Gauge 用 `GaugeValue`。

## 2. 为什么不用 GaugeVec

最常见的做法是给每个沙箱用 `GaugeVec.WithLabelValues(id).Set(...)`。问题在于沙箱结束后这条序列不会自己消失，除非有人调用 `Delete`。用自定义 Collector，每次抓取都从"当前存在的沙箱"重新生成，沙箱一旦从注册表里移除，序列立刻从下一次抓取里消失。

## 3. 实现

```go
func (c *SandboxCollector) Collect(ch chan<- prometheus.Metric) {
	start := time.Now()
	snap := c.reg.Snapshot() // 拷贝，不在持锁时读 /proc
	ids := sortedKeys(snap)
	failed := 0
	for _, id := range ids {
		st, err := ReadStat(snap[id])
		if err != nil { // 列出与读取之间进程退出：正常竞态，跳过并计数
			failed++
			continue
		}
		ch <- prometheus.MustNewConstMetric(c.cpu, prometheus.CounterValue,
			float64(st.UTime+st.STime)/clkTck, id)
		// ... rss / fds / threads 同理
	}
	// 自监控：累计读取失败次数、本次抓取耗时
}
```

`clkTck` 常量是 100（`USER_HZ`），不要和内核的 `CONFIG_HZ` 混淆；`/proc/<pid>/stat` 的 comm 字段可能带空格和括号，必须从最后一个右括号之后切分（S.1c）。

## 代码先行

实测（Go 1.24.7；两个沙箱进程，一个忙等、一个空闲）：

```
t=0.3s
  sandbox_collect_errors_total 0
  sandbox_cpu_seconds_total{sandbox="sb-burn"} 0.22
  sandbox_cpu_seconds_total{sandbox="sb-idle"} 0
  sandbox_open_fds{sandbox="sb-burn"} 3
  sandbox_running 2
  sandbox_threads{sandbox="sb-burn"} 1
t=0.8s（counter 只增不减）
  sandbox_cpu_seconds_total{sandbox="sb-burn"} 0.58
进程已死、注册表未更新：
  sandbox_collect_errors_total 1          ← 失败被计数，沙箱的序列被跳过，抓取仍然成功
  sandbox_cpu_seconds_total{sandbox="sb-burn"} 0.58
  sandbox_running 2
注册表已移除：
  sandbox_running 1

[Vec 的过期序列]
sb-2 已结束但没人 Delete：sandbox_rss_vec_bytes{sandbox="sb-2"} 200 仍在
Delete 之后才消失

[Collector 契约违反]
重复（同名同标签采集两次）Gather → collected metric "dup_metric" ... was collected before with the same name and label values
未在 Describe 里声明：Gather → nil（不报错）
unchecked（空 Describe）：Gather → nil
NewConstMetric 标签个数不对 → inconsistent label cardinality；MustNewConstMetric → panic
NewConstMetric counter 负数 → 没有报错（服务端会当作 reset）

[并发]
竞态版本（Collect 里直接读被其他 goroutine 写的 map）用 -race 运行 → WARNING: DATA RACE
安全版本 16 个并发抓取 x 50 次 + 并发增删沙箱，-race 通过

[抓取成本随沙箱数线性增长]
   10 个沙箱：一次抓取 900us（43 个序列）
  100 个沙箱：一次抓取 19.9ms（403 个序列）
 1000 个沙箱：一次抓取 130.1ms（4003 个序列）
```

最后一组结果要注意：**抓取时现读 /proc 的成本和沙箱数成正比**。如果沙箱数达到上千，要改为后台定时采样、抓取时只读缓存，并把采样年龄暴露为指标。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 读 /proc 失败就让整个 Collect 报错 | 一个沙箱正好退出，整页指标丢失；应跳过并计数 |
| 用 GaugeVec 表示每个沙箱 | 结束的沙箱序列不会自动消失，形成幽灵序列和基数泄漏 |
| 在锁里读 /proc | 抓取一慢，其他沙箱的创建和销毁也被阻塞 |
| Collect 里直接读共享 map | 并发抓取时数据竞争（用 -race 可复现） |
| 每次 Collect 返回不同的标签集 | 与 Desc 声明不一致，Gather 报错或行为不确定 |
| CPU 时间按 CONFIG_HZ 换算 | stat 里的 utime 以 USER_HZ=100 为单位，换算错会差几倍 |
| 以为 Describe 漏声明会报错 | 实测 Gather 不报错（无检查的 collector），错误会悔悔地混进来，靠测试和 lint 发现 |
| Counter 值减少 | 不报错，但服务端视为 reset，`rate()` 会出现尖刺 |

## 和你的工作的联系

这就是 cAdvisor、node_exporter 这类组件的基本形态；你自己维护的采集脚本，如果遇到"旧容器的指标还在"「抓取偶尔报错」这类问题，这课里的每一个坑都值得对照。

## 思考题

1. （原理）为什么用自定义 Collector 能自动避免幽灵序列，而 GaugeVec 不行？
2. （变形）如果一个沙箱的 PID 被复用成了另一个进程，你的 exporter 会报什么？怎么防？
3. （场景）一次抓取要 2 秒，Prometheus 报 scrape timeout，你从哪几个自监控指标开始判断？
4. （设计）什么时候应该把采集改成后台定时采样？代价是什么？

## 编程实验（60–75 分钟）

1. 实现 Registry 和 SandboxCollector，至少暴露 RSS、CPU、fd 数、线程数、运行数、读取错误、抓取耗时。
2. 写生命周期测试：启动两个沙箱→抓取→杀掉一个但不更新注册表→抓取→移除→抓取，逻辑断言每一步。
3. 写一个有数据竞争的版本，用 `-race` 确认报警；再修成安全版本。
4. 写性能测试测 10/100/1000 个沙箱的抓取耗时。
5. 把 exporter 接到 S.2 capstone 的 minibox：Run 开始时 Add，结束时 Remove。

## 艾宾浩斯复习区

**次日**：说出 Collector 两个方法的职责，以及为什么 Collect 必须并发安全。

**第 4 天**：解释为什么读取失败要跳过并计数，而不是报错或输出 0。

- 答案要点（先自己做，再看答案）
    1. Collector 每次抓取都从当前状态重新生成序列，状态里没有的就不输出；Vec 保留了创建过的所有序列，需要手动 Delete。
    2. 会把另一个进程的数据当成沙箱的数据，没有错误。防法：读取时校验 starttime（stat 第 22 字段）或进程的 pidfd，并在沙箱结束时主动从注册表移除。
    3. 看自监控的抓取耗时、沙箱数量、读取失败计数；再用 pprof 看 Collect 卡在哪一步。
    4. 当对象数超过抓取预算，或读取代价高（cgroup、网络）时；代价是数据会有采样延迟，需要暴露采样年龄。

> ⚠️
>
> **需核对**：Go 1.24.7 + client_golang v1.23.2 实跑，基线 Go 1.27.1 未验证。第 2 题的 PID 复用与防法是我的推理，没有实验。抓取耗时随机器波动，只看线性增长趋势。示例 exporter 只读 /proc，没有读 cgroup 文件（OOM 计数、节流计数），没有把它接入真实的 Prometheus 服务端。

---

上一篇：[S.3a Prometheus client_golang：指标类型、标签基数与暴露端点](S.3a-Prometheus-client_golang%EF%BC%9A%E6%8C%87%E6%A0%87%E7%B1%BB%E5%9E%8B%E3%80%81%E6%A0%87%E7%AD%BE%E5%9F%BA%E6%95%B0%E4%B8%8E%E6%9A%B4%E9%9C%B2%E7%AB%AF%E7%82%B9.md)　｜　下一篇：[S.3c OpenTelemetry：trace 传播、采样与 metrics 基数](S.3c-OpenTelemetry%EF%BC%9Atrace-%E4%BC%A0%E6%92%AD%E3%80%81%E9%87%87%E6%A0%B7%E4%B8%8E-metrics-%E5%9F%BA%E6%95%B0.md)
