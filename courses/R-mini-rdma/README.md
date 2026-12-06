# mini-RDMA：逐课可敲的 Go 课程（R.1～R.9）

用 Go 标准库从零写 RDMA/RoCE 的每一层：verbs 对象模型和操作语义、InfiniBand 传输层和 RoCEv2 的线格式、UDP 上的可靠传输（soft-RoCE）、
PFC 和 DCQCN 的离散事件模拟、leaf-spine 和轨道优化拓扑的流级模型、ring/tree all-reduce，最后是计数器诊断和 Kubernetes 里的 RDMA 配置。

依据是 libibverbs 的 man page、InfiniBand 规范（IBTA Vol.1）及其 RoCEv2 附录、IEEE 802.1Qbb、DCQCN 论文（SIGCOMM 2015）、NCCL 和 nccl-tests 的文档、
NVIDIA 的公开参考架构和计数器文档。不确定的地方都在每课的"这一课的账"里标了**需核对**。

## 环境

- Go 1.24，不需要第三方依赖。
- **不需要 RDMA 硬件**：R.1、R.2 是进程内的 verbs 模拟器；R.3、R.4 在本机的 UDP 套接字上收发真实的 RoCEv2 报文；R.5～R.8 是模拟和模型。
  在有 RDMA 网卡的机器上，概念一一对应到 `ibv_*`、`perftest`、`nccl-tests`、`ethtool -S` 和 `/sys/class/infiniband/*/hw_counters`。

## 关于这个目录

这里只有**渲染好的课文**（`lessons/`）：每课是一串"说明 → 新建文件 / 打补丁 → 运行命令"，命令的输出是构建课程时真实跑出来的。
从第一课开始，按顺序在一个空目录里照着敲，就能得到和课文一致的代码。原课程包里的逐课源码快照、开发树和构建工具没有放进这个仓库。

每课末尾有"这一课的账"：新增了什么、哪些细节**需核对**、做了哪些简化。

## 课程

| 课 | 标题 |
|---|---|
| R.1 | [RDMA 的对象模型：PD、MR、CQ、QP 和状态机](lessons/01-r01.md) |
| R.2 | [操作语义：SEND/RECV、WRITE/READ、原子操作、RNR 和错误](lessons/02-r02.md) |
| R.3 | [线格式：BTH/RETH/AETH、RoCEv2 封装、ICRC、分段](lessons/03-r03.md) |
| R.4 | [一个用户态的 soft-RoCE：带外交换、PSN、ACK/NAK、go-back-N](lessons/04-r04.md) |
| R.5 | [无损以太网：PFC、headroom、受害者流、死锁和看门狗](lessons/05-r05.md) |
| R.6 | [拥塞控制：ECN 和 DCQCN](lessons/06-r06.md) |
| R.7 | [拓扑：leaf-spine、ECMP 冲突、轨道优化、PXN](lessons/07-r07.md) |
| R.8 | [集合通信：ring 和 tree、α-β 模型、algbw 和 busbw](lessons/08-r08.md) |
| R.9 | [运维：计数器、基准、诊断规则、Kubernetes 里的 RDMA](lessons/09-r09.md) |

← 返回[学习指引](../../README.md)
