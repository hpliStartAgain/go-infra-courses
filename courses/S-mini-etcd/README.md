# mini-etcd：逐课可敲的 Go 课程（S.1～S.14）

用 Go 标准库从零写一个迷你的 etcd：MVCC 存储、bbolt 风格的写时复制 B+ 树、WAL、完整的 Raft（选举、复制、持久化、快照、PreVote、CheckQuorum、
leader 转移、ReadIndex、成员变更），之后是 etcdserver、Watch、Lease、事务、HTTP API 和多节点集群、运维和故障演练，最后是 Kubernetes 怎么用 etcd。

Raft 部分采用 etcd/raft 的设计：一个只接受 `Tick` 和 `Step` 的确定性状态机，通过 `Ready`/`Advance` 和外界交互；配一个确定性的模拟网络（丢包、分区、崩溃重启），
每一课都用随机故障测试检查 Raft 的安全性质。

依据是 Raft 论文和 Diego Ongaro 的博士论文、etcd 和 etcd/raft、bbolt 的源码与文档。不确定的地方都在每课的"这一课的账"里标了**需核对**。

## 环境

- Go 1.24，只用标准库，不需要网络。任何能跑 Go 的系统都可以（S.12 起会在本机随机的空闲端口上起 HTTP 服务）。
- 从 S.8 起服务器是并发的：演示输出里的 leader 编号、操作次数每次运行可能不同，课文的讲解不依赖它们。可以用 `go test -race ./...` 检查数据竞争（需要 cgo）。

## 关于这个目录

这里只有**渲染好的课文**（`lessons/`）：每课是一串"说明 → 新建文件 / 打补丁 → 运行命令"，命令的输出是构建课程时真实跑出来的。
从第一课开始，按顺序在一个空目录里照着敲，就能得到和课文一致的代码。原课程包里的逐课源码快照、开发树和构建工具没有放进这个仓库。

每课末尾有"这一课的账"：新增了什么、哪些细节**需核对**、做了哪些简化。

## 课程

| 课 | 标题 |
|---|---|
| S.1 | [MVCC：revision、keyIndex 和代、历史版本、压缩](lessons/01-s01.md) |
| S.2 | [后端：一个 copy-on-write 的 B+ 树（mini-bbolt），MVCC 落盘](lessons/02-s02.md) |
| S.3 | [WAL：记录格式、CRC 链、分段、覆盖、截断修复、快照后清理](lessons/03-s03.md) |
| S.4 | [Raft（一）：任期、角色、投票、随机超时；模拟网络](lessons/04-s04.md) |
| S.5 | [Raft（二）：日志复制、一致性检查、多数派提交、投票限制](lessons/05-s05.md) |
| S.6 | [Raft（三）：Ready/Advance、WAL 持久化、崩溃重启、快照与 MsgSnap](lessons/06-s06.md) |
| S.7 | [Raft（四）：PreVote、CheckQuorum、leader 转移、ReadIndex、成员变更](lessons/07-s07.md) |
| S.8 | [etcdserver：把 Raft 和 MVCC 接起来——apply 循环、consistent index、两种读](lessons/08-s08.md) |
| S.9 | [Watch：synced/unsynced/victim 三组 watcher、历史补发、压缩、慢消费者](lessons/09-s09.md) |
| S.10 | [Lease：租约的授予、续约、过期撤销，以及换 leader 时的续命](lessons/10-s10.md) |
| S.11 | [Txn、压缩、配额与 NOSPACE 告警、碎片整理](lessons/11-s11.md) |
| S.12 | [真正的网络：HTTP 传输、JSON API、3 进程集群、会换成员重试的客户端、分布式锁与选举](lessons/12-s12.md) |
| S.13 | [运维：备份恢复、成员替换、故障演练、线性一致性检查器](lessons/13-s13.md) |
| S.14 | [Kubernetes 怎么用 etcd；全课回顾与自测](lessons/14-s14.md) |

← 返回[学习指引](../../README.md)
