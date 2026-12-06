# S.4c 写一个 SandboxPool controller：水平触发、幂等与测试

> 进阶 ｜ 建议 120 分钟 ｜ 运行验证：已实跑 ｜ 版本基线：Go 1.27.1

> 🧭
>
> 教学版（Claude 于 2026-10-16 新写）｜补充阶段 S · P1 进阶｜预计 120 分钟｜前置：S.4b、4.10a｜把 S.4a/S.4b 的零件拼成一个能自愈的 controller，并用 fake clientset 完整测试

## 🎯 今天学什么

写一个最小的 **SandboxPool** controller：一个带 `sandboxpool=true` 标签的 ConfigMap 表示期望状态（`data.replicas = N`），它负责保证集群里恰好有 N 个名为 `<pool>-<i>` 的 Pod。学会三个原则：**水平触发**（只看当前状态和期望状态的差，不依赖“发生了什么事件”）、**幂等**（同一个 key 跑多少次结果都一样）、**区分永久错误和临时错误**。

## 为什么要有这一课（和你的工作的联系）

“期望状态 vs 实际状态”是 k8s 的核心思想，也是你平台里管理沙箱池、预热实例的自然模型。这课的 controller 就是“维护一组预热沙箱”的最小版本。

## 1. 结构

```go
func New(kc kubernetes.Interface, ns string, resync time.Duration, rl workqueue.TypedRateLimiter[string]) *Controller
func (c *Controller) Run(ctx context.Context, workers int) error
func (c *Controller) Sync(ctx context.Context, key string) error // 协调函数
```

- 两个 Informer（ConfigMap、Pod）。ConfigMap 事件把它自己的 key 入队；Pod 事件通过 `sandboxpool` 标签找到所属池，把**池的 key** 入队。
- worker 循环：`Get` → `Sync` → 成功 `Forget`，失败 `AddRateLimited`，最后 `Done`。
- `Run` 先启动 Informer，等待缓存同步（`WaitForCacheSync`）后再启动 worker。

## 2. Sync：只看 key，读缓存，推向期望

```go
cm, err := c.cmLister.ConfigMaps(ns).Get(name)
if apierrors.IsNotFound(err) { return c.deleteAll(ctx, ns, name) } // 池被删：清理
want, err := strconv.Atoi(cm.Data["replicas"])
if err != nil || want < 0 { c.Invalid.Add(1); return nil }         // 永久错误：不重试
pods, _ := c.podLister.Pods(ns).List(labels.SelectorFromSet(labels.Set{PoolLabel: name}))
// 统计已有的编号；处于 Failed/Succeeded 的删掉；编号超出 want 的记为多余
for i := 0; i < want; i++ {
	if have[i] { continue }
	_, err := c.kc.CoreV1().Pods(ns).Create(ctx, newPod(name, i, cm), metav1.CreateOptions{})
	if err != nil && !apierrors.IsAlreadyExists(err) { return err } // AlreadyExists = 缓存落后，不算错
}
// 删除多余的
```

三个设计点：

- **永久错误返回 nil**：规格非法（`replicas="three"`）是用户的问题，重试不会自己变对，只计数并返回。
- **AlreadyExists 当成功**：缓存可能比 API server 慢一拍，Create 返回 AlreadyExists 不是错误。
- **当前状态从缓存读，写操作仍然对真实 API server**，所以要能容忍缓存落后。

“池被删除时清理 Pod”在真实集群里应该靠 `ownerReference` 由垃圾回收器完成；示例里代码两者都做了（创建时设了 ownerReference，池消失时也主动删），因为 fake clientset 没有 GC。

## 代码先行

实测（Go 1.24.7，client-go v0.34.1，fake clientset，`-race` 通过）：

```
[收敛]
创建池 replicas=3 → [sb-0 sb-1 sb-2]，syncs=3
手工删除 sb-1 → 自愈后 [sb-0 sb-1 sb-2]
缩容 replicas=1 → [sb-0]
sb-0 进入 Failed → 被删除并重建：true
非法规格 replicas="three"：Invalid=1，再等 300ms 后 Invalid=1（不重试=不增长），Errors=0
删除池 → Pod 被清理：true（真实集群由 ownerReference + GC 完成；fake 没有 GC）

[退避]
前 3 次 create 被注入 ServerTimeout：最终收敛，create 调用 4 次，相邻间隔 50ms 100ms 200ms（指数退避），Errors=3

[幂等与缓存落后]
状态已对时连续 Sync 3 次：写动作 0 次（幂等）
缓存可能落后时 Sync：err=nil（AlreadyExists 被当成成功）；最终 Pod=[sb-0 sb-1 sb-2]

[重启追赋]
控制器停止期间有人删了 2 个 Pod：现在 [sb-1]
新实例启动（没有历史事件）→ 收敛 [sb-0 sb-1 sb-2]，靠的是启动时的全量 List

[并发]
20 个池 x 2 副本、4 个 worker、resync=100ms（被上调到 1s）：收敛，Pod=40，重复 create=0，syncs=41

[fake clientset 的 watch 竞态]
HasSynced 后立刻连发 10 个 ConfigMap，共 20 轮：1 轮出现丢事件，累计 2 个池没被控制器看到
```

最后一行是一个有趣的警示：用 fake clientset 写测试时，`HasSynced` 可能先于内部 Watch 建立完成，紧接着创建的对象会丢事件（真实集群有 resourceVersion 保证不会丢，fake 没有）。解决方法是在测试里用 `PrependWatchReactor` 计数，等 ConfigMap 和 Pod 两个 watch 都建立再开始创建对象。这一行的数字每次运行会不同（有的轮次不丢）。

## 常见坑

| 坑 | 后果 |
| --- | --- |
| 依赖事件类型做判断（“这是 Add，所以创建”） | 丢一个事件就永远不收敛；水平触发只看“现状 vs 期望” |
| Sync 不幂等 | resync、重试、重启都会重复执行，产生重复创建或错误的删除 |
| 把 AlreadyExists 当错误返回 | 缓存落后时产生无效重试，错误计数漂高 |
| 把永久错误（规格非法）也返回 error | 无限退避重试，占用令牌桶；应当计数、记事件、写 status，然后返回 nil |
| Pod 事件不映射回所属的池 | 手工删除 Pod 后不自愈，要等下次 resync |
| 在缓存同步前启动 worker | 缓存是空的，会把“没找到”当成“不存在”，误创建、误删除 |
| 用 fake clientset 测试不等 watch 建立 | 偶发丢事件，测试时绿时红（本课实测复现） |
| 以为测试绝对真实 | fake 没有 GC、没有乐观并发、没有 admission；还需要 envtest 或真实集群的集成测试 |

## 和你的工作的联系

把这个模型和 S.2 capstone 结合：“期望状态”是“需要 N 个预热的 minibox”，“实际状态”是“当前存活的预热实例”，controller 负责补齐和回收。你自己运维的 operator，出问题时按这课的顺序查：是否幂等、是否区分了错误类型、是否等缓存同步、Pod 事件是否映射回所属对象。

## 思考题

1. （原理）水平触发和边缘触发的区别是什么？为什么 controller 选水平触发？
2. （变形）如果把“池的期望状态”同时保存在缓存和控制器内存里，重启后会发生什么？
3. （场景）线上发现某池的 Pod 被反复创建再删除（抖动），你从哪几个点查起？
4. （设计）为什么创建 Pod 时要设 ownerReference，而不是只靠 controller 自己清理？

## 编程实验（90–120 分钟）

1. 实现 `New/Run/Sync/processNext`，先写测试再实现：创建池、手工删除 Pod、缩容、Pod 失败、非法规格、删除池六个场景。
2. 用 `PrependReactor` 注入前 3 次 ServerTimeout，断言相邻重试间隔呈指数增长（用比例断言，不要断言精确毫秒数）。
3. 写幂等测试：状态对时连续 Sync，断言写动作为 0；以及缓存落后时 AlreadyExists 的处理。
4. 写重启追赋测试：停止控制器、删 Pod、再启动新实例。
5. 写 20 个池 x 4 worker 的并发测试，用 `-race` 运行，断言没有重复 create。
6. 复现 fake watch 竞态，然后用 `PrependWatchReactor` 修复测试。
7. 选做：给 controller 加上 status 回写、Events、领导选举（不要在一天里做完）。

## 艾宾浩斯复习区

**次日**：说出水平触发、幂等、永久/临时错误的定义。

**第 4 天**：默写 Sync 的五步流程（读期望、校验、读现状、补齐、清理）。

- 答案要点（先自己做，再看答案）
    1. 边缘触发依赖“变化事件”本身，丢一个就错；水平触发每次都重新比较期望和现状，容忍事件丢失、重复和乱序。
    2. 缓存和内存状态不一致时以谁为准会不确定；最佳实践是控制器不保存任何需要跨重启的状态，都从 API server 和 Informer 缓存重新计算。
    3. 查是否有两个 controller 同时管理同一批 Pod（互相删除）、编号和标签是否匹配、是否有人在手工删除、缓存是否落后导致误判。
    4. 控制器可能挂了、被升级、或删除事件丢失，ownerReference 让垃圾回收器在池对象消失后一定会清理下属资源。

> ⚠️
>
> **需核对**：实测使用 Go 1.24.7 和 k8s.io 系列 **v0.34.1**，基线 Go 1.27.1 与更新版本未验证。**全部在 fake clientset 上完成，没有对真实 API server、envtest 或 kind 跑过**；没实现 leader election、status 回写、Events、高级的 patch 策略，这也不是一个 CRD controller（用 ConfigMap 代替 CRD 只为省去代码生成）。退避间隔的毫秒数、“丢事件”的次数每次运行都会不同，重点看量级和机制。示例代码不是生产就绪的 operator。

---

上一篇：[S.4b Informer、Lister 与 workqueue：缓存和队列的契约](S.4b-Informer%E3%80%81Lister-%E4%B8%8E-workqueue%EF%BC%9A%E7%BC%93%E5%AD%98%E5%92%8C%E9%98%9F%E5%88%97%E7%9A%84%E5%A5%91%E7%BA%A6.md)　｜　下一篇：[A.1 消息模型：内容块与 JSON 联合类型](../../A-miniagent/lessons/A.1-%E6%B6%88%E6%81%AF%E6%A8%A1%E5%9E%8B%EF%BC%9A%E5%86%85%E5%AE%B9%E5%9D%97%E4%B8%8E-JSON-%E8%81%94%E5%90%88%E7%B1%BB%E5%9E%8B.md)
