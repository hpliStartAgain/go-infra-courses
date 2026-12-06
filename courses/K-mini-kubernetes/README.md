# mini-Kubernetes 控制面：逐课可敲的 Go 课程（K.1～K.12）

用 Go 标准库从零写一个 Kubernetes 控制面的核心：API server、client-go 的 Reflector/Informer/workqueue、控制器模式、CRD 和 Operator、准入 webhook、选主、kubectl、HPA 和 GitOps。
不用 client-go、controller-runtime、apimachinery，每一个机制都自己写一遍，再用一个确定的演示把它的行为（包括它出错的样子）打印出来。

依据是 Kubernetes 的官方文档（*API Concepts*、*api-conventions.md*、*Dynamic Admission Control*、*Horizontal Pod Autoscaling* 等）、client-go 和 controller-runtime 的公开设计，
不是逐行的源码走读。不确定的地方都在每课的"这一课的账"里标了**需核对**。

## 环境

- Go 1.24，不需要第三方依赖，不需要真实的集群。
- 所有演示都在一个进程里启动 API server（`httptest`）和需要的控制器；时钟和 uid 尽量是确定的，输出可以重现（个别地方标明了会变的部分）。

## 关于这个目录

这里只有**渲染好的课文**（`lessons/`）：每课是一串"说明 → 新建文件 / 打补丁 → 运行命令"，命令的输出是构建课程时真实跑出来的。
从第一课开始，按顺序在一个空目录里照着敲，就能得到和课文一致的代码。原课程包里的逐课源码快照、开发树和构建工具没有放进这个仓库。

每课末尾有"这一课的账"：新增了什么、哪些细节**需核对**、做了哪些简化。

## 课程

| 课 | 标题 |
|---|---|
| K.1 | [资源模型：对象、元数据、标签选择器、资源数量](lessons/01-k01.md) |
| K.2 | [API server：MVCC 存储、REST、乐观并发、watch](lessons/02-k02.md) |
| K.3 | [client 和 Reflector：list + watch、断线续传、410 之后重新 list](lessons/03-k03.md) |
| K.4 | [Informer：带索引的缓存、事件回调、墓碑、resync](lessons/04-k04.md) |
| K.5 | [工作队列：去重、处理中集合、延迟、限速](lessons/05-k05.md) |
| K.6 | [Controller 模式：Reconcile、水平触发、ReplicaSet 控制器](lessons/06-k06.md) |
| K.7 | [CRD、conditions、finalizer、级联删除的 GC](lessons/07-k07.md) |
| K.8 | [准入控制：mutating 和 validating webhook](lessons/08-k08.md) |
| K.9 | [Leader election：Lease、续约、抢占、fencing](lessons/09-k09.md) |
| K.10 | [命令行和 API：发现、小 kubectl、聚合 API](lessons/10-k10.md) |
| K.11 | [一个完整的 Operator：TrainingJob](lessons/11-k11.md) |
| K.12 | [弹性伸缩和 GitOps](lessons/12-k12.md) |

← 返回[学习指引](../../README.md)
