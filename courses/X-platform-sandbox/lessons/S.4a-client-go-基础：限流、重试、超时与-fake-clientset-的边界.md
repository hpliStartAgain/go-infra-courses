# S.4a client-go 基础：限流、重试、超时与 fake clientset 的边界

> 必修 ｜ 建议 75 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 S · P0 必修｜预计 75 分钟｜前置：5.4a、4.9b｜你天天用 kubectl，这一课让你从 Go 程序的角度调 API server

## 🎯 今天学什么

用 client-go 写调 API server 的代码时四件事最容易出事：①**客户端限流**（默认 QPS=5）；②**重试**（哪些错误库会自动重试，哪些不会，冲突怎么重试）；③**超时**（`Config.Timeout` 和 `ctx` 的关系）；④用 **fake clientset** 写测试时，它到底模拟了什么、没模拟什么。

## 为什么要有这一课（和你的工作的联系）

你在 k8s 上维护平台，迁早会写 operator 或工具批量操作资源。"为什么我的脚本明明 API server 很空闲却跑得很慢"、"为什么测试都过了线上却出冲突错误"，答案都在这里。

## 1. 客户端限流

`rest.Config` 的 `QPS` 默认 5、`Burst` 默认 10。超过之后请求在**客户端**排队，服务端其实很空闲。把 `QPS` 设为负数表示关闭客户端限流（把保护交给服务端的 API Priority and Fairness）。

## 2. 重试

- **库自动重试**：服务端返回 `429`/`5xx` **并带** `Retry-After` 头时，client-go 会等待后重试（调用方只看到一次调用）。没有 `Retry-After` 的 500 不会自动重试。
- **冲突重试**：`Update` 遇到 `409 Conflict`（resourceVersion 过期）是正常现象，用 `retry.RetryOnConflict` 包住“读→改→写”整个过程，每次重新读，不要重用旧对象。

```go
err := retry.RetryOnConflict(retry.DefaultRetry, func() error {
	cur, err := kc.CoreV1().Pods(ns).Get(ctx, name, metav1.GetOptions{})
	if err != nil { return err }
	cur.Labels["x"] = "y"
	_, err = kc.CoreV1().Pods(ns).Update(ctx, cur, metav1.UpdateOptions{})
	return err
})
```

## 3. 超时

`rest.Config.Timeout` 是每次请求的总时限（会跟在 URL 里变成 `?timeout=...`）；每次调用传入的 `ctx` 是调用级的截止时间。两者哪个先到哪个生效。超时后返回 `context deadline exceeded`。

## 4. fake clientset 的边界

`fake.NewClientset()` 用一个内存对象跟踪器模拟 API（旧版本里的 `NewSimpleClientset` 已经被标为过时）。它**能**做：创建/获取/列表/更新/删除、AlreadyExists 和 NotFound、按标签过滤、记录所有动作、通过 reactor 注入错误。它**不能**做：分配 `resourceVersion`/`uid`、处理 `GenerateName`、按字段选择器过滤、检查乐观并发（用过期的 resourceVersion 更新也会成功）、看 `ctx`。所以"fake 上测试通过"并不能证明“真实集群上没有冲突/超时问题”。

```go
kc := fake.NewClientset()
n := 0
kc.PrependReactor("update", "pods", func(a k8stesting.Action) (bool, runtime.Object, error) {
	n++
	if n <= 2 {
		return true, nil, apierrors.NewConflict(schema.GroupResource{Resource: "pods"}, "p", errors.New("changed"))
	}
	return false, nil, nil // 继续走默认处理
})
```

## 代码先行

实测（Go 1.24.7，client-go v0.34.1；限流/重试/超时用 httptest 假 API server）：

```
[fake clientset 语义]
Create → resourceVersion="" uid=""        （fake 不分配）
重复 Create → IsAlreadyExists=true
Get 不存在 → IsNotFound=true
GenerateName="gen-" → Name=""            （真实 API server 会补随机后缀；fake 不会）
LabelSelector pool=x → 1 个；FieldSelector metadata.name=b → 3 个（共 3 个；fake 忽略 fieldSelector）
Update → resourceVersion=""（不递增）
用过期 resourceVersion 更新 → err=nil          （fake 不做乐观并发检查）
已取消的 ctx 调用 fake.Get → err=nil     （fake 不看 ctx）

[注入冲突]
前两次 Update 被注入 Conflict：RetryOnConflict 共尝试 3 次，最终 err=nil
注入 ServerTimeout：IsServerTimeout=true IsTimeout=false

[客户端限流，25 次顺序 GET，服务端立即应答]
默认 QPS/Burst（5/10）：3s       （理论 (25-10)/5 = 3.0s）
QPS=100/Burst=200：45ms
QPS=-1（关闭客户端限流）：26ms

[Retry-After]
服务端前 2 次回 429 Retry-After:1：调用方只调 1 次 Get，服务端命中 3 次，耗时 2s，err=nil
500 且无 Retry-After：服务端命中 1 次（不自动重试），IsInternalError=true

[超时]
Config.Timeout=200ms：200ms 后失败，URL 带 ?timeout=200ms，client.Timeout exceeded
ctx 150ms：150ms 后失败，context deadline exceeded
```

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 不调 QPS/Burst 就批量操作 | 自己把自己限速：25 次调用花 3 秒，而服务端几乎没压力 |
| 把 QPS 直接调很大 | 压力转移给 API server，可能触发 429；应按环境和服务端限流策略设置 |
| Update 用旧对象重试 | 每次都冲突；RetryOnConflict 里面必须重新 Get |
| 指望 500 自动重试 | 没有 Retry-After 的 500 直接返回错误，需要调用方自己判断是否重试 |
| 不传带超时的 ctx | 网络卡住时调用一直阻塞；建议每次调用都带截止时间 |
| 以为 fake 通过就万事大吉 | fake 不检查乐观并发、不分配 uid、不支持 GenerateName、不处理 fieldSelector、不看 ctx |
| 用 IsTimeout 判断服务端超时 | ServerTimeout 是另一类错误，需要用 IsServerTimeout 单独判断（实测 IsTimeout=false） |

## 和你的工作的联系

你写的批量工具、operator、巡检脚本如果调用 k8s API，都会在这四个点上受影响。kubectl 自己也用同样的客户端限流。线上看到"客户端限流延迟"日志时，不用怀疑 API server。

## 思考题

1. （原理）为什么说 Update 发生 Conflict 是正常现象，而不是 bug？
2. （变形）把 QPS 改成 -1 后，谁来保护 API server？
3. （场景）测试在 fake 上全绿，线上偶尔报 `the object has been modified`。你怎么定位？
4. （设计）批量给 500 个 Pod 打标签，你怎么在限流、失败重试、并发上做设计？

## 编程实验（45–60 分钟）

1. 用 `fake.NewClientset()` 复现上面输出里的 fake 语义行为，逐条写断言（其中六条断言"fake 不支持"）。
2. 用 `PrependReactor` 注入前两次 Conflict，验证 `RetryOnConflict` 的次数。
3. 用 `httptest` 做假 API server，测默认限流、QPS=100、QPS=-1 的耗时。
4. 用假服务端复现 Retry-After（429）与无 Retry-After（500）的差异。
5. 分别用 `Config.Timeout` 和 ctx 超时，确认错误信息的区别。

## 艾宾浩斯复习区

**次日**：说出 client-go 默认的 QPS/Burst，以及为什么限流在客户端。

**第 4 天**：列出 fake clientset 不支持的六件事。

- 答案要点（先自己做，再看答案）
    1. API server 用乐观并发（resourceVersion）保证多个写者不互相覆盖，冲突就是“有人先改了”的正常信号，由调用方重读重试。
    2. API Priority and Fairness 在服务端限制不同流量的并发，但需要调用方自己控制并发数和使用分页。
    3. 检查是否缺少 RetryOnConflict、是否基于缓存里的旧对象 Update；fake 测试不会暴露这个问题。
    4. 用带上限的 worker 池 + 合理的 QPS/Burst；用 patch 而不是整体 Update；对 429/超时做退避重试；记录成功失败清单支持续跑。

> ⚠️
>
> **需核对**：实测使用 Go 1.24.7 和 k8s.io 系列 **v0.34.1**（与本地 Go 兼容的较旧版本），基线 Go 1.27.1 与更新的 client-go 未验证。限流/重试/超时的实验用 httptest 假服务端，**没有对真实集群或 envtest 跑过**；真实 API server 的 resourceVersion、准入、APF 行为没有验证。构造函数在不同版本之间有变化（本课用 `NewClientset`，较旧代码里常见 `NewSimpleClientset`），升级后请核对。耗时数字随机器波动。

---

上一篇：[S.3c OpenTelemetry：trace 传播、采样与 metrics 基数](S.3c-OpenTelemetry%EF%BC%9Atrace-%E4%BC%A0%E6%92%AD%E3%80%81%E9%87%87%E6%A0%B7%E4%B8%8E-metrics-%E5%9F%BA%E6%95%B0.md)　｜　下一篇：[S.4b Informer、Lister 与 workqueue：缓存和队列的契约](S.4b-Informer%E3%80%81Lister-%E4%B8%8E-workqueue%EF%BC%9A%E7%BC%93%E5%AD%98%E5%92%8C%E9%98%9F%E5%88%97%E7%9A%84%E5%A5%91%E7%BA%A6.md)
