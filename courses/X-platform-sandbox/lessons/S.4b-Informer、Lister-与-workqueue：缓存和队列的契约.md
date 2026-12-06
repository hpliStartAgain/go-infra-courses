# S.4b Informer、Lister 与 workqueue：缓存和队列的契约

> 必修 ｜ 建议 90 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 S · P0 必修｜预计 90 分钟｜前置：S.4a、4.6a｜这是 client-go 里最值得花时间的一课，也是下一课写 controller 的基础

## 🎯 今天学什么

不要在循环里反复 `List` API server：用 **Informer** 在本地维护一份缓存，用 **Lister** 从缓存读，用 **workqueue** 把事件变成“需要处理的 key”。你要搞清楚三件事的契约：缓存里的对象能不能改、队列怎么去重、失败后怎么退避。

## 为什么要有这一课（和你的工作的联系）

你看过的几乎所有 k8s 组件（kube-controller-manager、各类 operator、ingress controller）都是这个结构。你排查"controller 为什么一直重试""为什么内存涿""为什么改了对象就把其他人也影响了"，理解这一课后都能定位到具体环节。

## 1. Informer 的事件

启动时 Informer 先 `List` 再 `Watch`，把结果放进本地 store，然后把变化以 Add/Update/Delete 事件交给你的处理函数。额外有**定期 resync**：每隔一段时间把 store 里全部对象以 Update 事件再发一遍，这时 old 和 new 的 resourceVersion 相同。resync 的用途是让你的处理逻辑有机会重新校正，不是重新从 API server 拉数据。

请求的 resync 周期如果低于库的最小值，会被抬高。实测请求 150ms，被自动调整为 1s，并在日志里打印 warning。

## 2. Lister 返回的是共享指针

`lister.Get/List` 直接返回缓存里的对象指针，**所有人共享同一份**。如果你在处理函数里直接修改它，就污染了所有其他使用者看到的数据，而 API server 里的真值并没有变。规则：**要修改先 `DeepCopy()`**。

## 3. key 与墓碑（tombstone）

队列里存的是 `namespace/name` 的字符串 key，而不是对象本身。处理时再用 key 去缓存里读最新状态。删除事件有个特殊情况：如果 Informer 没能观察到真正的删除事件（watch 断了再重建），会传给你一个 `cache.DeletedFinalStateUnknown`（墓碑）而不是原对象。删除处理函数里所有对 `o.(*v1.Pod)` 的断言都要先判断墓碑；最省事的办法是用 `cache.DeletionHandlingMetaNamespaceKeyFunc`。

```go
key, err := cache.DeletionHandlingMetaNamespaceKeyFunc(obj) // 对墓碑也有效
if err == nil { queue.Add(key) }
```

## 4. workqueue 的三个契约

- **去重**：同一个 key 连续 Add 多次只留一个。
- **同一个 key 不会并发处理**：处理期间（还没 `Done`）再 Add 同一个 key，队伍长度还是 1，不会让第二个 worker 同时拿到；`Done` 之后它才重新入队。这就是 controller 多 worker 不需要给同一个对象加锁的原因。
- **先进先出**。

`Forget` 清除该 key 的退避计数，必须在处理成功后调用；失败则 `AddRateLimited` 让它按退避再次入队。`ShutDown` 不会丢弃队里已有的项，它们会被排空后才返回 shutdown=true；关闭之后再 Add 会被忽略。

## 5. 限速器

`DefaultControllerRateLimiter` 是两个限速器取最大值：每个 key 的指数退避（5ms 起步，翻倍），以及全局令牌桶（10 qps，突发 100）。单个 key 反复失败时主要看指数退避；很多不同 key 同时失败时，令牌桶会把后面的拖得很慢。

## 代码先行

实测（Go 1.24.7，client-go v0.34.1，`-race` 通过）：

```
[Informer 事件与 resync]
创建 1 个对象后静置 2.5s（请求 resync=150ms，被上调为 1s）：Add=1 Update=2，其中 old/new resourceVersion 相同的 Update=2
删除后：Delete=1

[Lister 共享指针]
改了 lister 返回的对象：同指针=true；再读 lister → "POLLUTED"；API 里的真值 → "clean"
DeepCopy 之后修改副本：缓存里仍是 "POLLUTED"（前面已经污染过了）

[key 与墓碑]
key="ns/a" → ns="ns" name="a"
SplitMetaNamespaceKey("a/b/c") → err=unexpected key format
墓碑传给 MetaNamespaceKeyFunc → err=object has no meta；传给 DeletionHandlingMetaNamespaceKeyFunc → "ns/a" err=nil
直接 o.(*v1.Pod) 断言墓碑 → ok=false

[workqueue]
同一个 key Add 100 次：Len=1
FIFO：第一个取出 "ns/a"；Len=1
处理中再 Add 同一个 key：Len=1（还没 Done，不会让第二个 worker 同时拿到）
Done 之后：Len=2（该 key 因为 dirty 被重新入队）
ShutDown 时队里还有 2 项：Get → "a" shutdown=false（排空）；排空后 shutdown=true；ShutDown 之后 Add：Len=0

[限速器]
单 key 连续 10 次失败的等待：5ms 10ms 20ms 40ms 80ms 160ms 320ms 640ms 1.28s 2s
NumRequeues=10；Forget 后 NumRequeues=0，再 When=5ms
DefaultControllerRateLimiter 前 5 次：5ms 10ms 20ms 40ms 80ms
150 个不同 key 各失败 1 次：第 1、100、101、120、150 个的等待为 5ms 499ms 599ms 2.5s 5.5s
```

最后一行值得仔细看：前 100 个 key（突发额度）基本没有延迟，超过 100 个后每个要额外等 0.1 秒（10 qps）。大规模同时故障时你会看到“重试越排越长”，原因在这。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 直接修改 lister 返回的对象 | 污染共享缓存，其他读者看到“幽灵数据”，而 API server 里没有变；这类 bug 极难复现 |
| 在删除处理函数里直接断言对象类型 | 遇到墓碑时 panic或跳过，造成漏删除 |
| 队列里存对象而不是 key | 处理的是排队时的旧快照，错过之后的变化；去重也失效 |
| 成功后不调用 Forget | 退避计数一直累加，下次失败从很长的等待开始 |
| 忘记调用 Done | 这个 key 再也不会被处理（一直在 processing 状态），很难发现 |
| 把永久性错误也退避重试 | 无意义的重试占用队列和令牌桶，拖慢其他 key |
| 用很短的 resync、期望它“重新拉取” | 它只是把本地缓存重发一遍；还会被库抬高到最小值 |
| 一大批 key 同时失败 | 全局令牌桶抢占决定重试顺序，延迟以秒计 |

## 和你的工作的联系

线上看到某个 controller 的 workqueue 深度不降、`retries` 指标持续增长，就对应这课的“退避 + 令牌桶”；controller 启动后内存暂增，对应 Informer 的全量 List 缓存。kube-state-metrics、各类 operator 在这两个点上的行为都一致。

## 思考题

1. （原理）为什么队列里只存 key、不存对象？
2. （变形）resync 和重新 List 的区别是什么？什么时候需要前者？
3. （场景）controller 的工作队列深度持续 800，你先看哪几项指标判断原因？
4. （设计）哪些错误应该重试，哪些不应该？列出你的分类规则。

## 编程实验（60–90 分钟）

1. 用 fake clientset + `SharedInformerFactory`，统计 Add/Update/Delete 和“相同 resourceVersion 的 Update”数量（注意等到超过 1s，不要以为 150ms 会生效）。
2. 复现 lister 污染：模拟一个修改了共享对象的 handler，然后写一个会在这个 bug 出现时变红的测试。
3. 写墓碑测试：手动构造 `DeletedFinalStateUnknown`，验证两种 key 函数的区别。
4. 用 workqueue 复现去重、处理中重新 Add、Done 后重新入队、ShutDown 排空。
5. 测单 key 退避序列和 150 个 key 的令牌桶效应，给出你自己的解释。

## 艾宾浩斯复习区

**次日**：说出 workqueue 的三个契约和 Forget/Done 各自的作用。

**第 4 天**：解释为什么要 DeepCopy、为什么删除处理函数要先判断墓碑。

- 答案要点（先自己做，再看答案）
    1. 对象在排队期间可能已经变了；只存 key，处理时读最新状态，并且支持同一对象的多次事件合并为一次处理。
    2. resync 只是把本地缓存重新分发给处理函数，不访问 API server；重新 List 是从服务端获取全量（watch 断开后自动发生）。处理函数依赖外部状态（比如检查云上资源）时才需要周期 resync。
    3. 看处理耗时分布、处理错误数、重试数、添加速率和完成速率、是否有大量不同 key 失败（令牌桶效应）。
    4. 重试：网络错误、服务端超时、冲突、429。5开头错误。不重试：规格非法、key 格式错误、资源不存在（已被删除）、权限不足（需要人工处理）。

> ⚠️
>
> **需核对**：实测使用 Go 1.24.7 和 k8s.io 系列 **v0.34.1**，基线 Go 1.27.1 与更新版本未验证；resync 的最小值、默认限速器参数都可能随版本变化。全部用 fake clientset，**没有对真实 API server（或 envtest）跑过**，所以 watch 断开重连、墓碑在真实情况下的触发时机是手工构造的。课文里“Lister 污染”这一行，DeepCopy 是在污染之后才做的，目的是说明不能事后补救，正确做法是修改前就 DeepCopy。

---

上一篇：[S.4a client-go 基础：限流、重试、超时与 fake clientset 的边界](S.4a-client-go-%E5%9F%BA%E7%A1%80%EF%BC%9A%E9%99%90%E6%B5%81%E3%80%81%E9%87%8D%E8%AF%95%E3%80%81%E8%B6%85%E6%97%B6%E4%B8%8E-fake-clientset-%E7%9A%84%E8%BE%B9%E7%95%8C.md)　｜　下一篇：[S.4c 写一个 SandboxPool controller：水平触发、幂等与测试](S.4c-%E5%86%99%E4%B8%80%E4%B8%AA-SandboxPool-controller%EF%BC%9A%E6%B0%B4%E5%B9%B3%E8%A7%A6%E5%8F%91%E3%80%81%E5%B9%82%E7%AD%89%E4%B8%8E%E6%B5%8B%E8%AF%95.md)
