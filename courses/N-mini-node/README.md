# mini-node：kubelet、kube-proxy、CoreDNS（N.0～N.12）

接着 S 课程（mini-etcd）的代码，用 Go 标准库写 Kubernetes **节点和数据面**的组件：最小控制面（registry、apiserver、informer、ReplicaSet 控制器、调度器），
kubelet（进程运行时、pod worker、PLEG、重启退避、探针、优雅终止），节点生命周期控制器，Service/EndpointSlice，kube-proxy（iptables、nftables），CoreDNS，最后串成全链路。

## 环境

- Go 1.24，只用标准库。
- 从 N.8 起需要 root（kube-proxy 改宿主机的 iptables/nftables、删 conntrack 条目，DNS 服务器绑定 53 端口；演示结束时会清理并打印确认）。
- N.9 起用到 `nft`（nftables 1.0 左右）和 `/proc/net/nf_conntrack`。
- Pod IP 用 `127.10.x.y`、ClusterIP 用 `127.96.x.y`：整个 `127.0.0.0/8` 都在 lo 上，不用建网卡。
- 演示是并发的，Pod 名字、调度到哪个节点每次运行不同；kubelet 的"一秒"在演示里是 100ms。

## 关于这个目录

这里只有**渲染好的课文**（`lessons/`）：每课是一串"说明 → 新建文件 / 打补丁 → 运行命令"，命令的输出是构建课程时真实跑出来的。
从第一课开始，按顺序在一个空目录里照着敲，就能得到和课文一致的代码。原课程包里的逐课源码快照、开发树和构建工具没有放进这个仓库。

每课末尾有"这一课的账"：新增了什么、哪些细节**需核对**、做了哪些简化。

## 课程

| 课 | 标题 |
|---|---|
| N.0 | [起点：S 课程（mini-etcd）第 14 课结束时的代码](lessons/00-n00.md) |
| N.1 | [资源类型和 registry：在 etcd 上存 Kubernetes 对象](lessons/01-n01.md) |
| N.2 | [mini-apiserver：REST、watch 流、选择器、binding、ClusterIP 分配](lessons/02-n02.md) |
| N.3 | [client、informer、workqueue；ReplicaSet 控制器和最小调度器](lessons/03-n03.md) |
| N.4 | [kubelet（一）：节点注册、心跳、进程运行时、pod worker、状态上报](lessons/04-n04.md) |
| N.5 | [kubelet（二）：PLEG、重启策略和 CrashLoopBackOff、探针、preStop 和宽限期](lessons/05-n05.md) |
| N.6 | [节点生命周期控制器：心跳超时、污点、驱逐、大规模故障保护、Pod GC](lessons/06-n06.md) |
| N.7 | [Service 和 EndpointSlice 控制器：ready/serving/terminating、命名端口、切片、headless](lessons/07-n07.md) |
| N.8 | [kube-proxy 的 iptables 模式：KUBE-SERVICES/SVC/SEP、概率负载均衡、REJECT、会话保持](lessons/08-n08.md) |
| N.9 | [nftables 模式、终止中后端的兜底、规模对比、UDP 和 conntrack（netlink）](lessons/09-n09.md) |
| N.10 | [DNS 协议：报文、名字压缩、权威区域、UDP 截断和 TCP、客户端](lessons/10-n10.md) |
| N.11 | [CoreDNS：插件链、kubernetes 插件（headless、SRV、PTR）、缓存、转发、search/ndots](lessons/11-n11.md) |
| N.12 | [全链路：CoreDNS 作为 Pod、kube-dns Service、Pod 里解析并访问 web；故障演练；复习和自测](lessons/12-n12.md) |

← 返回[学习指引](../../README.md)
