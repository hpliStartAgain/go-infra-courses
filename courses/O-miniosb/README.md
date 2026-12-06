# O · miniosb：复刻 OpenSandbox（32 篇）

用 Go 标准库从零复刻 OpenSandbox 的完整架构：沙箱里的守护进程 execd、出站控制 egress（策略引擎、DNS 代理、nftables、动态放行）、
迷你控制面（apiserver、Informer、控制器运行时、调度器、kubelet、节点生命周期）、BatchSandbox 和预热池控制器、数据面 ingress（反向代理、令牌、手写 WebSocket、访问即续期）、
生命周期 API server（租户、配额、访问控制、出站策略），最后在 O.32 总装成一个能跑的 `miniosb` 进程。必修 31 篇、进阶 1 篇（O.24），约 85 小时，全部逐课跟敲，
每课都经过真实运行、`-race` 和变异测试。

    客户端 → server（生命周期 API：认证/租户/配额/审计/代理）→ apiserver ← 调度器 / 控制器 / kubelet（真进程）
    客户端 → ingress（数据面：路由/令牌/WebSocket/续期）→ 沙箱里的 execd / 应用
    沙箱出站 → egress sidecar（策略引擎 / DNS 代理 / nftables）

## 环境

Go 模块 `example.com/miniosb`，只用标准库；测试环境是 Linux。O.8、O.9 的 nftables 部分需要 root 和独立的网络命名空间。

## 和其他课的关系

- 前置：Go 基础的第 0～5 阶段，建议先学完 [X · 平台与沙箱补充](../X-platform-sandbox/README.md) 的 S.1、S.2。原顺序里排在 6.1a 之后。
- O.11～O.19 的控制面和 kubelet，可以和 [K · mini-Kubernetes](../K-mini-kubernetes/README.md)、[N · mini-node](../N-mini-node/README.md) 对照：O 只写沙箱平台需要的部分，K、N 讲得更全。O.7 的 DNS 报文编解码和 N.10 是同一个主题。
- [D · mini-dsh](../D-mini-dsh/README.md) 的 D.12 把命令交给 miniosb 的 execd 远程执行。
- O.24（手写 WebSocket）是进阶课，时间紧可以先跳过，但 O.25 依赖它。每课末尾的"缺口"一节如实写了简化版漏掉的东西，读 OpenSandbox 官方实现时可以拿它当检查清单。

## 课程

### 沙箱里的守护进程 execd（O.1～O.5）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| O.1 | [execd 骨架：HTTP 服务、令牌鉴权与优雅退出](lessons/O.1-execd-%E9%AA%A8%E6%9E%B6%EF%BC%9AHTTP-%E6%9C%8D%E5%8A%A1%E3%80%81%E4%BB%A4%E7%89%8C%E9%89%B4%E6%9D%83%E4%B8%8E%E4%BC%98%E9%9B%85%E9%80%80%E5%87%BA.md) | 必修 | 60 分钟 |
| O.2 | [前台命令：POST /command 与 SSE 流式输出](lessons/O.2-%E5%89%8D%E5%8F%B0%E5%91%BD%E4%BB%A4%EF%BC%9APOST-command-%E4%B8%8E-SSE-%E6%B5%81%E5%BC%8F%E8%BE%93%E5%87%BA.md) | 必修 | 90 分钟 |
| O.3 | [后台命令：命令表、增量日志、中断与保留期](lessons/O.3-%E5%90%8E%E5%8F%B0%E5%91%BD%E4%BB%A4%EF%BC%9A%E5%91%BD%E4%BB%A4%E8%A1%A8%E3%80%81%E5%A2%9E%E9%87%8F%E6%97%A5%E5%BF%97%E3%80%81%E4%B8%AD%E6%96%AD%E4%B8%8E%E4%BF%9D%E7%95%99%E6%9C%9F.md) | 必修 | 90 分钟 |
| O.4 | [文件与目录 API：原子写入、Range 下载、权限与搜索](lessons/O.4-%E6%96%87%E4%BB%B6%E4%B8%8E%E7%9B%AE%E5%BD%95-API%EF%BC%9A%E5%8E%9F%E5%AD%90%E5%86%99%E5%85%A5%E3%80%81Range-%E4%B8%8B%E8%BD%BD%E3%80%81%E6%9D%83%E9%99%90%E4%B8%8E%E6%90%9C%E7%B4%A2.md) | 必修 | 90 分钟 |
| O.5 | [execd 收尾：绑定、指标与优雅关闭](lessons/O.5-execd-%E6%94%B6%E5%B0%BE%EF%BC%9A%E7%BB%91%E5%AE%9A%E3%80%81%E6%8C%87%E6%A0%87%E4%B8%8E%E4%BC%98%E9%9B%85%E5%85%B3%E9%97%AD.md) | 必修 | 60 分钟 |

### 出站控制 egress（O.6～O.10）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| O.6 | [出站策略模型：目标语法、匹配规则与可回滚的 Engine](lessons/O.6-%E5%87%BA%E7%AB%99%E7%AD%96%E7%95%A5%E6%A8%A1%E5%9E%8B%EF%BC%9A%E7%9B%AE%E6%A0%87%E8%AF%AD%E6%B3%95%E3%80%81%E5%8C%B9%E9%85%8D%E8%A7%84%E5%88%99%E4%B8%8E%E5%8F%AF%E5%9B%9E%E6%BB%9A%E7%9A%84-Engine.md) | 必修 | 90 分钟 |
| O.7 | [DNS 代理：手写 DNS 报文编解码与按策略拦截](lessons/O.7-DNS-%E4%BB%A3%E7%90%86%EF%BC%9A%E6%89%8B%E5%86%99-DNS-%E6%8A%A5%E6%96%87%E7%BC%96%E8%A7%A3%E7%A0%81%E4%B8%8E%E6%8C%89%E7%AD%96%E7%95%A5%E6%8B%A6%E6%88%AA.md) | 必修 | 120 分钟 |
| O.8 | [网络层强制：生成并原子加载 nftables 规则（在独立网络命名空间里真刀真枪地测）](lessons/O.8-%E7%BD%91%E7%BB%9C%E5%B1%82%E5%BC%BA%E5%88%B6%EF%BC%9A%E7%94%9F%E6%88%90%E5%B9%B6%E5%8E%9F%E5%AD%90%E5%8A%A0%E8%BD%BD-nftables-%E8%A7%84%E5%88%99%EF%BC%88%E5%9C%A8%E7%8B%AC%E7%AB%8B%E7%BD%91%E7%BB%9C%E5%91%BD%E5%90%8D%E7%A9%BA%E9%97%B4%E9%87%8C%E7%9C%9F%E5%88%80%E7%9C%9F%E6%9E%AA%E5%9C%B0%E6%B5%8B%EF%BC%89.md) | 必修 | 120 分钟 |
| O.9 | [动态放行：DNS 答案变成带 TTL 的 nftables 租约（失败即关闭）](lessons/O.9-%E5%8A%A8%E6%80%81%E6%94%BE%E8%A1%8C%EF%BC%9ADNS-%E7%AD%94%E6%A1%88%E5%8F%98%E6%88%90%E5%B8%A6-TTL-%E7%9A%84-nftables-%E7%A7%9F%E7%BA%A6%EF%BC%88%E5%A4%B1%E8%B4%A5%E5%8D%B3%E5%85%B3%E9%97%AD%EF%BC%89.md) | 必修 | 90 分钟 |
| O.10 | [组装 egress sidecar：策略 API、启动顺序与"撤销要真的撤销"](lessons/O.10-%E7%BB%84%E8%A3%85-egress-sidecar%EF%BC%9A%E7%AD%96%E7%95%A5-API%E3%80%81%E5%90%AF%E5%8A%A8%E9%A1%BA%E5%BA%8F%E4%B8%8E%E6%92%A4%E9%94%80%E8%A6%81%E7%9C%9F%E7%9A%84%E6%92%A4%E9%94%80.md) | 必修 | 120 分钟 |

### 控制面基础（O.11～O.14）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| O.11 | [迷你 apiserver：resourceVersion、乐观并发、watch 与 finalizer](lessons/O.11-%E8%BF%B7%E4%BD%A0-apiserver%EF%BC%9AresourceVersion%E3%80%81%E4%B9%90%E8%A7%82%E5%B9%B6%E5%8F%91%E3%80%81watch-%E4%B8%8E-finalizer.md) | 必修 | 150 分钟 |
| O.12 | [client、Informer 与限速工作队列：控制器的"眼睛"和"待办清单"](lessons/O.12-client%E3%80%81Informer-%E4%B8%8E%E9%99%90%E9%80%9F%E5%B7%A5%E4%BD%9C%E9%98%9F%E5%88%97%EF%BC%9A%E6%8E%A7%E5%88%B6%E5%99%A8%E7%9A%84%E7%9C%BC%E7%9D%9B%E5%92%8C%E5%BE%85%E5%8A%9E%E6%B8%85%E5%8D%95.md) | 必修 | 150 分钟 |
| O.13 | [控制器运行时：Manager、Builder、期望值（expectations）与垃圾回收](lessons/O.13-%E6%8E%A7%E5%88%B6%E5%99%A8%E8%BF%90%E8%A1%8C%E6%97%B6%EF%BC%9AManager%E3%80%81Builder%E3%80%81%E6%9C%9F%E6%9C%9B%E5%80%BC%EF%BC%88expectations%EF%BC%89%E4%B8%8E%E5%9E%83%E5%9C%BE%E5%9B%9E%E6%94%B6.md) | 必修 | 150 分钟 |
| O.14 | [Pod 模型、优雅删除与调度器](lessons/O.14-Pod-%E6%A8%A1%E5%9E%8B%E3%80%81%E4%BC%98%E9%9B%85%E5%88%A0%E9%99%A4%E4%B8%8E%E8%B0%83%E5%BA%A6%E5%99%A8.md) | 必修 | 150 分钟 |

### kubelet 与节点（O.15～O.19）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| O.15 | [kubelet（上）：进程运行时、Pod worker 与状态上报](lessons/O.15-kubelet%EF%BC%88%E4%B8%8A%EF%BC%89%EF%BC%9A%E8%BF%9B%E7%A8%8B%E8%BF%90%E8%A1%8C%E6%97%B6%E3%80%81Pod-worker-%E4%B8%8E%E7%8A%B6%E6%80%81%E4%B8%8A%E6%8A%A5.md) | 必修 | 180 分钟 |
| O.16 | [kubelet（中）：重启退避与优雅终止](lessons/O.16-kubelet%EF%BC%88%E4%B8%AD%EF%BC%89%EF%BC%9A%E9%87%8D%E5%90%AF%E9%80%80%E9%81%BF%E4%B8%8E%E4%BC%98%E9%9B%85%E7%BB%88%E6%AD%A2.md) | 必修 | 120 分钟 |
| O.17 | [kubelet（下）：就绪探针与存活探针](lessons/O.17-kubelet%EF%BC%88%E4%B8%8B%EF%BC%89%EF%BC%9A%E5%B0%B1%E7%BB%AA%E6%8E%A2%E9%92%88%E4%B8%8E%E5%AD%98%E6%B4%BB%E6%8E%A2%E9%92%88.md) | 必修 | 120 分钟 |
| O.18 | [节点的生与死：租约心跳、失联检测与驱逐](lessons/O.18-%E8%8A%82%E7%82%B9%E7%9A%84%E7%94%9F%E4%B8%8E%E6%AD%BB%EF%BC%9A%E7%A7%9F%E7%BA%A6%E5%BF%83%E8%B7%B3%E3%80%81%E5%A4%B1%E8%81%94%E6%A3%80%E6%B5%8B%E4%B8%8E%E9%A9%B1%E9%80%90.md) | 必修 | 180 分钟 |
| O.19 | [kubelet 重启：认领还在跑的进程，清理没人要的孤儿](lessons/O.19-kubelet-%E9%87%8D%E5%90%AF%EF%BC%9A%E8%AE%A4%E9%A2%86%E8%BF%98%E5%9C%A8%E8%B7%91%E7%9A%84%E8%BF%9B%E7%A8%8B%EF%BC%8C%E6%B8%85%E7%90%86%E6%B2%A1%E4%BA%BA%E8%A6%81%E7%9A%84%E5%AD%A4%E5%84%BF.md) | 必修 | 180 分钟 |

### 沙箱控制器：BatchSandbox 与预热池（O.20～O.21）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| O.20 | [BatchSandbox 控制器：一次声明 N 个沙箱](lessons/O.20-BatchSandbox-%E6%8E%A7%E5%88%B6%E5%99%A8%EF%BC%9A%E4%B8%80%E6%AC%A1%E5%A3%B0%E6%98%8E-N-%E4%B8%AA%E6%B2%99%E7%AE%B1.md) | 必修 | 180 分钟 |
| O.21 | [Pool 控制器：预热池与原子分配](lessons/O.21-Pool-%E6%8E%A7%E5%88%B6%E5%99%A8%EF%BC%9A%E9%A2%84%E7%83%AD%E6%B1%A0%E4%B8%8E%E5%8E%9F%E5%AD%90%E5%88%86%E9%85%8D.md) | 必修 | 240 分钟 |

### 数据面 ingress（O.22～O.26）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| O.22 | [Ingress：把外部请求送进沙箱](lessons/O.22-Ingress%EF%BC%9A%E6%8A%8A%E5%A4%96%E9%83%A8%E8%AF%B7%E6%B1%82%E9%80%81%E8%BF%9B%E6%B2%99%E7%AE%B1.md) | 必修 | 150 分钟 |
| O.23 | [Ingress：访问令牌与签名路由](lessons/O.23-Ingress%EF%BC%9A%E8%AE%BF%E9%97%AE%E4%BB%A4%E7%89%8C%E4%B8%8E%E7%AD%BE%E5%90%8D%E8%B7%AF%E7%94%B1.md) | 必修 | 150 分钟 |
| O.24 | [手写 WebSocket（RFC 6455）](lessons/O.24-%E6%89%8B%E5%86%99-WebSocket%EF%BC%88RFC-6455%EF%BC%89.md) | 进阶 | 240 分钟 |
| O.25 | [Ingress：WebSocket 代理](lessons/O.25-Ingress%EF%BC%9AWebSocket-%E4%BB%A3%E7%90%86.md) | 必修 | 180 分钟 |
| O.26 | [Ingress：活跃度与访问即续期](lessons/O.26-Ingress%EF%BC%9A%E6%B4%BB%E8%B7%83%E5%BA%A6%E4%B8%8E%E8%AE%BF%E9%97%AE%E5%8D%B3%E7%BB%AD%E6%9C%9F.md) | 必修 | 180 分钟 |

### 生命周期 API server（O.27～O.31）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| O.27 | [Server：生命周期 API 骨架](lessons/O.27-Server%EF%BC%9A%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F-API-%E9%AA%A8%E6%9E%B6.md) | 必修 | 240 分钟 |
| O.28 | [Server：接入 Kubernetes](lessons/O.28-Server%EF%BC%9A%E6%8E%A5%E5%85%A5-Kubernetes.md) | 必修 | 240 分钟 |
| O.29 | [Server：身份、租户与配额](lessons/O.29-Server%EF%BC%9A%E8%BA%AB%E4%BB%BD%E3%80%81%E7%A7%9F%E6%88%B7%E4%B8%8E%E9%85%8D%E9%A2%9D.md) | 必修 | 240 分钟 |
| O.30 | [Server：数据面的访问控制——令牌、签名链接与服务端代理](lessons/O.30-Server%EF%BC%9A%E6%95%B0%E6%8D%AE%E9%9D%A2%E7%9A%84%E8%AE%BF%E9%97%AE%E6%8E%A7%E5%88%B6%E2%80%94%E2%80%94%E4%BB%A4%E7%89%8C%E3%80%81%E7%AD%BE%E5%90%8D%E9%93%BE%E6%8E%A5%E4%B8%8E%E6%9C%8D%E5%8A%A1%E7%AB%AF%E4%BB%A3%E7%90%86.md) | 必修 | 240 分钟 |
| O.31 | [Server：出站策略与 execd 令牌——networkPolicy 落到 egress sidecar](lessons/O.31-Server%EF%BC%9A%E5%87%BA%E7%AB%99%E7%AD%96%E7%95%A5%E4%B8%8E-execd-%E4%BB%A4%E7%89%8C%E2%80%94%E2%80%94networkPolicy-%E8%90%BD%E5%88%B0-egress-sidecar.md) | 必修 | 240 分钟 |

### 总装（O.32）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| O.32 | [收官：总装成一个能跑的系统——miniosb](lessons/O.32-%E6%94%B6%E5%AE%98%EF%BC%9A%E6%80%BB%E8%A3%85%E6%88%90%E4%B8%80%E4%B8%AA%E8%83%BD%E8%B7%91%E7%9A%84%E7%B3%BB%E7%BB%9F%E2%80%94%E2%80%94miniosb.md) | 必修 | 300 分钟 |

每篇顶部是教学版讲解和跟敲步骤，开头标了层级、建议用时和运行验证状态。

← 返回[学习指引](../../README.md)
