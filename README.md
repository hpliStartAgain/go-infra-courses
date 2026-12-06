# 用 Go 从零写基础设施：课程与学习指引

这里存放一系列"逐课可敲"的 Go 课程的课文。每门课都只用 Go 标准库，从零复刻一个真实系统的核心机制（Prometheus、OpenTelemetry、MCP、eBPF、Kubernetes 控制面和节点、etcd、容器运行时、RDMA、GPU 集群调度、coding agent 宿主），
每课给出要新建的文件和要打的补丁，并附上构建课程时真实运行的输出。

本仓库是这些课程**唯一的更新位置**：之后新增的课程、修订和学习指引都只更新在这里。

## 目录

| 方向 | 课程 | 课数 | 一句话 |
|---|---|---|---|
| 可观测 | [P · mini-Prometheus](courses/P-mini-prometheus/README.md) | 14 | 暴露格式、抓取、服务发现、TSDB（Gorilla、WAL、块和压实）、PromQL、规则和告警、远程写 |
| 可观测 | [T · mini-OTel](courses/T-mini-otel/README.md) | 12 | trace/指标/日志三种信号的 API 和 SDK、W3C Trace Context、手写 OTLP、指数直方图、mini-Collector |
| 可观测 | [E · mini-eBPF](courses/E-mini-ebpf/README.md) | 12 | 指令集、bpf() 系统调用、verifier、tracepoint、ring buffer、BTF、uprobe、cgroup 和 TC 程序 |
| AI 协议 | [M · minimcp](courses/M-minimcp/README.md) | 12 | MCP 的 JSON-RPC、生命周期、工具/资源/提示词、sampling 和 elicitation、Streamable HTTP、OAuth 授权 |
| AI agent | [D · mini-dsh](courses/D-mini-dsh/README.md) | 20 | coding agent 宿主：插件内核、会话日志、工具管线、agent 循环、沙箱与审批、SDK、子 agent、技能、上下文压缩 |
| 云原生 | [C · mini-container](courses/C-mini-container/README.md) | 12 | namespace、pivot_root、overlayfs、OCI 镜像、cgroups、seccomp、手写 netlink 和容器网络、containerd 风格、CRI |
| 云原生 | [S · mini-etcd](courses/S-mini-etcd/README.md) | 14 | MVCC、copy-on-write B+ 树、WAL、完整的 Raft、Watch、Lease、事务、多节点集群和运维 |
| 云原生 | [K · mini-Kubernetes 控制面](courses/K-mini-kubernetes/README.md) | 12 | API server、Reflector/Informer/workqueue、控制器、CRD 和 finalizer、准入 webhook、选主、Operator、HPA |
| 云原生 | [N · mini-node](courses/N-mini-node/README.md) | 13 | 接着 mini-etcd 的代码：apiserver、kubelet、节点生命周期、EndpointSlice、kube-proxy（iptables/nftables）、DNS、CoreDNS |
| 算力集群 | [R · mini-RDMA](courses/R-mini-rdma/README.md) | 9 | RDMA 对象模型和语义、RoCEv2 线格式、用户态 soft-RoCE、PFC、DCQCN、拓扑、集合通信 |
| 算力集群 | [G · mini-GPU](courses/G-mini-gpu/README.md) | 12 | device plugin、调度器框架、gang 调度、队列配额和 DRF、抢占、GPU 共享、弹性、健康、拓扑感知 |

合计 11 门、142 课。另有更早写在 Notion 知识库里的部分（Go 语言基础和三个补充阶段），见[最后一节](#还在-notion-里的部分)。

## 课程之间的关系

实线：后一门课直接用到前一门课的代码或产物；虚线：概念上的铺垫，先学会更顺。

```mermaid
flowchart LR
    GO["Go 语言基础<br/>（Notion，198 篇）"]

    subgraph OBS[可观测]
        P[P mini-Prometheus]
        T[T mini-OTel]
        E[E mini-eBPF]
    end

    subgraph AGENT[AI agent]
        M[M minimcp]
        D[D mini-dsh]
        SB["沙箱补充 minibox<br/>（Notion S 阶段）"]
        A["A miniagent<br/>（Notion）"]
        O["O miniosb<br/>（Notion）"]
    end

    subgraph CN[云原生]
        C[C mini-container]
        S[S mini-etcd]
        K[K mini-Kubernetes]
        N[N mini-node]
    end

    subgraph XPU[算力集群]
        R[R mini-RDMA]
        G[G mini-GPU]
    end

    GO --> P & T & E & M & C & S & K & R & SB
    P -.-> T
    P --> E
    P --> M
    T -.-> E
    SB --> A
    SB -.-> O
    A -.-> D
    O --> D
    M -.-> D
    T -.-> D
    C -.-> K
    C -.-> N
    S --> N
    K -.-> N
    K -.-> G
    R -.-> G
    C -.-> SB
```

具体的衔接点：

- **P → E、M**：E.11 把 eBPF 的统计导出成 mini-Prometheus 能抓取的指标；M.12 写一个查询 Prometheus 的运维 MCP 服务器。T.9 的 Prometheus 文本格式和 remote write 也是 P 课里讲过的协议。
- **S → N**：N 课程是接着 mini-etcd 第 14 课结束时的代码往下写的（N.0 就是那份代码），apiserver 直接把对象存进自己写的 etcd。
- **C → N、K**：C.12 讲 CRI 的 Pod 沙箱和 CNI；N.4 的 kubelet 通过 CRI 风格的接口管理"进程容器"，N.12 加上沙箱的 DNS 配置。K 和 N 都有 apiserver、informer、控制器：K 讲得更全（CRD、准入、选主、Operator），N 只写节点和数据面需要的最小版本。
- **K、R → G**：G 课的调度器框架、gang 调度、配额、抢占建立在 K 课的控制器模式上；拓扑感知调度用到 R 课的 leaf-spine、轨道和集合通信的知识。G.12 是 K、R、G 三门课的总回顾。
- **O → D**：D.12 让 mini-dsh 把命令交给 miniosb 的 execd 远程执行。D.17 的 MCP 客户端、D.19 的 OTel 上报分别可以和 M、T 两门课对照着看（D 写得更早，只实现宿主需要的部分）。

## 建议的学习路线

先有 Go 基础（或者学过 Notion 知识库里的 0～9 章）。之后可以按兴趣选一条线，线内按顺序学：

1. **可观测线**：P → T → E → M。P 是这条线的地基；T 的指标部分和 P 对照；E 最后把内核数据接回 P；M 的收官课又回到 Prometheus。
2. **云原生线**：C → S → K → N。先弄清容器到底是什么（C），再看集群状态存在哪里、怎么保证一致（S），然后是控制面怎么工作（K），最后是节点和数据面——Pod 怎么跑起来、Service 怎么能访问、名字怎么解析（N）。N.12 末尾有整条链路的复习表和自测题。
3. **算力集群线**：（K 之后）R → G。R 讲网络，G 讲调度和治理，两者在拓扑感知调度那里汇合。
4. **agent 线**：沙箱补充（minibox）→ A miniagent → O miniosb → D mini-dsh，M 和 T 可以穿插。A 是最小的 coding agent，D 是一个完整得多的宿主，O 是 agent 运行代码的沙箱平台。

时间紧时的最短路径：P → C → S → K → N。

## 每课怎么学

1. 从课程目录的 `README.md` 进入，按顺序打开 `lessons/` 里的课文。
2. 每课依次是：说明 → 新建文件或打补丁 → 运行命令。照着在自己的目录里敲，运行同样的命令，对照课文里的真实输出。输出里会变的部分（Pod 名字、端口、随机数、耗时）课文会说明。
3. 读每课末尾的**这一课的账**：新增了什么、哪些细节标了**需核对**（课文依据官方规范和文档复刻，不是逐行的源码走读）、做了哪些简化。
4. 一门课的收官课通常有全课回顾；mini-etcd 和 mini-node 的最后一课有自测题和参考答案。

需要 root 或特定内核的课会在课程 README 的"环境"里写明：E（eBPF）、C（容器）、N.8 起（iptables/nftables、53 端口）、D.8（Landlock）。修改宿主机网络规则的演示结束时都会清理并打印确认。

## 还在 Notion 里的部分

下面这些写得更早，课文目前只在 Notion 的"Go 语言入门与深入知识库"里，还没有迁移到本仓库：

| 部分 | 篇数 | 内容 | 和本仓库的关系 |
|---|---|---|---|
| Go 语言基础 | 198 | 语言、标准库、并发、网络、数据库、工具链、运行时、常用框架；含 9 篇阶段验收和 4 条持续实践主线 | 所有课程的前置 |
| S 平台与沙箱补充 | 16 | 进程控制、/proc、re-exec；手写 minibox 沙箱（namespace、pivot_root、能力、seccomp、cgroup）；Prometheus/OTel 客户端；client-go | 和 C 课大量重叠，C 讲得更细；minibox 是 A.19 的前置 |
| A miniagent | 21 | 最小 coding agent：流式 API、工具、权限、会话、上下文压缩、skills、子代理、hooks、沙箱化 bash | D 课的简化版前身 |
| O miniosb | 32 | 复刻 OpenSandbox：execd、egress 控制、迷你控制面、预热池、ingress、生命周期 API | D.12 用到它的 execd |

注意命名：Notion 里的"S 平台与沙箱补充"和本仓库的"S mini-etcd"是两门不同的课。

---

所有课文由 Claude 编写并在 Linux 上实际构建、运行；版本基线是 Go 1.24（Notion 部分是 Go 1.27.1）。
