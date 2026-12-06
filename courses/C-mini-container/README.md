# mini-container：逐课可敲的 Go 课程（C.1～C.12）

用 Go 标准库从零写一个迷你的 Docker / containerd：进程和 /proc、namespace、根文件系统和 pivot_root、overlayfs、OCI 镜像和构建器、cgroups、capabilities 和 seccomp 和 user namespace、
从零写的 netlink 和容器网络（veth、网桥、NAT、端口映射、conntrack）、OCI 运行时规范、shim 和守护进程，最后是 Kubernetes 节点上的 Pod 沙箱、pause 容器和 CNI 插件。

和其它几门课不同，**这门课的代码全部在真实的内核上运行**：真的创建 namespace、挂载 overlayfs、写 cgroup、安装 seccomp 过滤器、建 veth 和网桥、改 iptables。

依据是 Linux 的 man page（namespaces(7)、clone(2)、pivot_root(2)、capabilities(7)、seccomp(2)、netlink(7)、rtnetlink(7)……）、内核文档（overlayfs、cgroup-v1/v2）、
OCI 的 image-spec 和 runtime-spec、CNI 的 SPEC.md，以及 runc、containerd、Docker 的文档。不确定的地方都在每课的"这一课的账"里标了**需核对**。

## 环境

- Linux，**root**，Go 1.24，不需要第三方依赖。
- 开发和验证用的是内核 6.18、**cgroup v1**（C.6 同时写了 v2 的代码，但没有在 v2 上运行过）、iptables（nf_tables 后端）、util-linux 的 `nsenter`（C.10）。
- **请在虚拟机或测试机上做**：课程会挂载文件系统、创建网卡和网桥、修改 iptables、临时打开 `ip_forward`（演示结束时会恢复）。

## 关于这个目录

这里只有**渲染好的课文**（`lessons/`）：每课是一串"说明 → 新建文件 / 打补丁 → 运行命令"，命令的输出是构建课程时真实跑出来的。
从第一课开始，按顺序在一个空目录里照着敲，就能得到和课文一致的代码。原课程包里的逐课源码快照、开发树和构建工具没有放进这个仓库。

每课末尾有"这一课的账"：新增了什么、哪些细节**需核对**、做了哪些简化。

## 课程

| 课 | 标题 |
|---|---|
| C.1 | [容器只是进程：/proc、退出码、僵尸和孤儿；一个静态的 toolbox](lessons/01-c01.md) |
| C.2 | [namespace：clone 标志、re-exec 的 init、PID 1 的职责](lessons/02-c02.md) |
| C.3 | [根文件系统：挂载传播、pivot_root 和 chroot、/proc /sys /dev](lessons/03-c03.md) |
| C.4 | [overlayfs：lower、upper、work；copy-up、whiteout、opaque](lessons/04-c04.md) |
| C.5 | [镜像：OCI 布局、内容寻址、层的 tar、chain ID、构建器](lessons/05-c05.md) |
| C.6 | [cgroups：v1 和 v2、内存上限和 OOM、pids 和 fork 炸弹、CPU 配额和节流](lessons/06-c06.md) |
| C.7 | [安全：capabilities、no_new_privs、seccomp、user namespace](lessons/07-c07.md) |
| C.8 | [网络（一）：从零写 netlink；network namespace、veth、地址和路由](lessons/08-c08.md) |
| C.9 | [网络（二）：网桥、IPAM、转发和 MASQUERADE、端口映射、conntrack](lessons/09-c09.md) |
| C.10 | [运行时：OCI 规范、bundle、create/start/kill/delete、状态、exec](lessons/10-c10.md) |
| C.11 | [containerd 风格：content store、snapshotter、shim、守护进程和 API](lessons/11-c11.md) |
| C.12 | [Kubernetes 的那一层：CRI 的 Pod 沙箱、pause、CNI 插件；全课回顾](lessons/12-c12.md) |

← 返回[学习指引](../../README.md)
