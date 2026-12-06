# mini-eBPF：逐课可敲的 Go 课程（E.1～E.12）

用 Go 标准库从零写 eBPF 的用户态工具链。不用 clang，程序直接用 Go 写成汇编；也不用 cilium/ebpf、libbpf，每一个系统调用和 netlink 消息都自己拼。课程内容：

- 指令集：汇编器、反汇编器、解释器；
- `bpf()` 系统调用：map、加载、测试运行；
- 一个小的 verifier，和内核的判决逐一对照；
- tracepoint、ring buffer、BTF 和简化的 CO-RE；
- 工具：runqlat、uprobe 观察 Go 程序；
- 网络钩子：cgroup 的流量统计和 connect 策略、TC 和 netlink；
- 一个导出给前一个系列 mini-Prometheus 的 exporter。

依据是 RFC 9669（BPF 指令集）、内核文档 `Documentation/bpf/`、`bpf(2)`、`perf_event_open(2)`、`netlink(7)`、`rtnetlink(7)` 和 `include/uapi/linux/bpf.h`，不是任何库的源码走读。
不确定的地方，以及试出来、手册里没有写的行为，都在每课的"这一课的账"里标了**需核对**。

## 环境

- Linux x86-64，root。或者具备 `CAP_BPF`、`CAP_PERFMON`、`CAP_NET_ADMIN`、`CAP_SYS_ADMIN`。
- 内核需要打开 BTF（`/sys/kernel/btf/vmlinux`）和 `CONFIG_UPROBE_EVENTS`。课程在 6.18 上构建；不需要 kprobe。
- tracefs 没有挂载时，程序会自己挂载。
- cgroup 的那一课用 cgroup v2，可以是 `/sys/fs/cgroup/unified` 或者 `/sys/fs/cgroup`。
- Go 1.24，不需要第三方依赖。
- E.11 的端到端脚本需要前一个系列 P.14 的 mini-Prometheus 源码，用 `MINIPROM_SRC` 指向它。

## 关于这个目录

这里只有**渲染好的课文**（`lessons/`）：每课是一串"说明 → 新建文件 / 打补丁 → 运行命令"，命令的输出是构建课程时真实跑出来的。
从第一课开始，按顺序在一个空目录里照着敲，就能得到和课文一致的代码。原课程包里的逐课源码快照、开发树和构建工具没有放进这个仓库。

每课末尾有"这一课的账"：新增了什么、哪些细节**需核对**、做了哪些简化。

## 课程

| 课 | 标题 |
|---|---|
| E.1 | [eBPF 的指令集：汇编器、反汇编器、解释器](lessons/01-e01.md) |
| E.2 | [bpf() 系统调用：map、加载、测试运行、socket filter](lessons/02-e02.md) |
| E.3 | [verifier：读懂内核的拒绝，自己写一个小的](lessons/03-e03.md) |
| E.4 | [tracepoint 和 perf_event_open](lessons/04-e04.md) |
| E.5 | [ring buffer：从内核到用户态的事件流](lessons/05-e05.md) |
| E.6 | [BTF：内核的类型信息，以及简化的 CO-RE](lessons/06-e06.md) |
| E.7 | [直方图类的工具：runqlat](lessons/07-e07.md) |
| E.8 | [uprobe：观察用户程序，以及 Go 的寄存器 ABI](lessons/08-e08.md) |
| E.9 | [cgroup：按容器统计流量、控制出口](lessons/09-e09.md) |
| E.10 | [TC 和 netlink：网卡出入口上的程序](lessons/10-e10.md) |
| E.11 | [导出到 mini-Prometheus](lessons/11-e11.md) |
| E.12 | [收官：系统里的程序、它们的开销，以及回顾](lessons/12-e12.md) |

← 返回[学习指引](../../README.md)
