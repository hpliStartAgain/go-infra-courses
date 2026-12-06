# mini-GPU：逐课可敲的 Go 课程（G.1～G.12）

用 Go 标准库写一个 GPU 集群的调度和运维体系的每一层：GPU 的硬件拓扑、device plugin、调度框架（队列、过滤、打分、抢占）、gang 调度、Kueue 风格的作业级准入（配额、cohort 借用、公平分享）、
GPU 共享（MIG/MPS/time-slicing）、cluster autoscaler 和弹性训练、GPU 健康和自动修复、网络拓扑感知调度、checkpoint 的算术和故障演练，最后是多租户治理和 AI agent 沙箱。

依据是 Kubernetes（kube-scheduler、device plugin、cluster-autoscaler）、Kueue、scheduler-plugins（coscheduling）、Volcano、NVIDIA（GPU Operator、MIG、MPS、DCGM、XID 目录）、PyTorch（torchrun、DCP）的公开文档，
以及 DRF（NSDI 2011）、Young（1974）、Daly（2006）的论文。不确定的地方都在每课的"这一课的账"里标了**需核对**。

## 环境

- Go 1.24，不需要第三方依赖。
- **不需要 GPU**：所有的硬件、集群、时间都是模拟的（假时钟、确定的伪随机数），每次运行的输出都一样。

## 关于这个目录

这里只有**渲染好的课文**（`lessons/`）：每课是一串"说明 → 新建文件 / 打补丁 → 运行命令"，命令的输出是构建课程时真实跑出来的。
从第一课开始，按顺序在一个空目录里照着敲，就能得到和课文一致的代码。原课程包里的逐课源码快照、开发树和构建工具没有放进这个仓库。

每课末尾有"这一课的账"：新增了什么、哪些细节**需核对**、做了哪些简化。

## 课程

| 课 | 标题 |
|---|---|
| G.1 | [GPU 服务器：硬件、拓扑、扩展资源和容量规划](lessons/01-g01.md) |
| G.2 | [device plugin 和 kubelet 的设备管理](lessons/02-g02.md) |
| G.3 | [调度器框架：队列、过滤、打分、绑定；分散、装箱和碎片](lessons/03-g03.md) |
| G.4 | [gang 调度：PodGroup、Permit 等待、死锁与活锁](lessons/04-g04.md) |
| G.5 | [队列、配额、cohort 借用和 DRF：作业级准入](lessons/05-g05.md) |
| G.6 | [优先级和抢占：调度器的 PostFilter、准入层的回收和公平分享](lessons/06-g06.md) |
| G.7 | [GPU 共享：MIG、time-slicing、MPS](lessons/07-g07.md) |
| G.8 | [弹性：cluster autoscaler、原子扩容和弹性训练](lessons/08-g08.md) |
| G.9 | [GPU 健康：XID、DCGM 指标、自动修复、熔断和慢节点](lessons/09-g09.md) |
| G.10 | [网络拓扑感知调度：把 gang 放进尽量小的网络域](lessons/10-g10.md) |
| G.11 | [故障的算术和演练：checkpoint 间隔、异步保存、端到端的故障演练](lessons/11-g11.md) |
| G.12 | [多租户治理、agent 沙箱和三门课的回顾](lessons/12-g12.md) |

← 返回[学习指引](../../README.md)
