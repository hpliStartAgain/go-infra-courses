# X · 平台与沙箱补充（16 篇）

在 Go 基础课之外，面向平台和沙箱工作的补充：进程控制、手写一个 minibox 沙箱、Prometheus 和 OpenTelemetry 的客户端、client-go 与控制器。
S.1、S.2 是逐课跟敲的（S.2 综合项目最终得到 minibox 和一套逃逸/限额验收测试）；S.3、S.4 使用官方的第三方库（client_golang、OpenTelemetry Go、client-go）。

> 在原 Notion 知识库里这个阶段叫"S 平台与沙箱补充"，课号保留了 S.1a 这样的原编号；放进本仓库时目录改名为 X，以免和 [S · mini-etcd](../S-mini-etcd/README.md) 重名。

## 和其他课的关系

- 前置：Go 基础的第 0～4 阶段（S.3、S.4 还需要第 5 阶段的 HTTP）。原顺序里 S.1～S.2 排在 4.capstone 之后，S.3～S.4 排在 5.capstone 之后。
- 和 [C · mini-container](../C-mini-container/README.md) 大量重叠，C 讲得更系统（overlayfs、镜像、容器网络、运行时）；S.3 是 [P](../P-mini-prometheus/README.md)、[T](../T-mini-otel/README.md) 的客户端视角，S.4 是 [K](../K-mini-kubernetes/README.md) 的官方库视角。
- [A.19](../A-miniagent/README.md) 要用到 S.2 做出来的 minibox。

## 课程

### 进程控制（S.1）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| S.1a | [控制子进程：ctx 取消、WaitDelay、退出码与信号](lessons/S.1a-%E6%8E%A7%E5%88%B6%E5%AD%90%E8%BF%9B%E7%A8%8B%EF%BC%9Actx-%E5%8F%96%E6%B6%88%E3%80%81WaitDelay%E3%80%81%E9%80%80%E5%87%BA%E7%A0%81%E4%B8%8E%E4%BF%A1%E5%8F%B7.md) | 必修 | 60 分钟 |
| S.1b | [进程组、孤儿与僵尸：把整棵进程树杀干净](lessons/S.1b-%E8%BF%9B%E7%A8%8B%E7%BB%84%E3%80%81%E5%AD%A4%E5%84%BF%E4%B8%8E%E5%83%B5%E5%B0%B8%EF%BC%9A%E6%8A%8A%E6%95%B4%E6%A3%B5%E8%BF%9B%E7%A8%8B%E6%A0%91%E6%9D%80%E5%B9%B2%E5%87%80.md) | 必修 | 75 分钟 |
| S.1c | [读懂 /proc：自己写 ParseStat、Status 与 FD 统计](lessons/S.1c-%E8%AF%BB%E6%87%82-proc%EF%BC%9A%E8%87%AA%E5%B7%B1%E5%86%99-ParseStat%E3%80%81Status-%E4%B8%8E-FD-%E7%BB%9F%E8%AE%A1.md) | 必修 | 60 分钟 |
| S.1d | [re-exec 与 init 阶段：在 exec 目标程序之前完成准备](lessons/S.1d-re-exec-%E4%B8%8E-init-%E9%98%B6%E6%AE%B5%EF%BC%9A%E5%9C%A8-exec-%E7%9B%AE%E6%A0%87%E7%A8%8B%E5%BA%8F%E4%B9%8B%E5%89%8D%E5%AE%8C%E6%88%90%E5%87%86%E5%A4%87.md) | 必修 | 75 分钟 |

### 动手实现 minibox 沙箱（S.2）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| S.2a | [隔离：namespace、PID 1 与用户命名空间](lessons/S.2a-%E9%9A%94%E7%A6%BB%EF%BC%9Anamespace%E3%80%81PID-1-%E4%B8%8E%E7%94%A8%E6%88%B7%E5%91%BD%E5%90%8D%E7%A9%BA%E9%97%B4.md) | 必修 | 90 分钟 |
| S.2b | [文件系统：pivot_root、只读根与 bind mount 的传播](lessons/S.2b-%E6%96%87%E4%BB%B6%E7%B3%BB%E7%BB%9F%EF%BC%9Apivot_root%E3%80%81%E5%8F%AA%E8%AF%BB%E6%A0%B9%E4%B8%8E-bind-mount-%E7%9A%84%E4%BC%A0%E6%92%AD.md) | 必修 | 90 分钟 |
| S.2c | [能力裁剪、no_new_privs 与 seccomp BPF 拒绝清单](lessons/S.2c-%E8%83%BD%E5%8A%9B%E8%A3%81%E5%89%AA%E3%80%81no_new_privs-%E4%B8%8E-seccomp-BPF-%E6%8B%92%E7%BB%9D%E6%B8%85%E5%8D%95.md) | 进阶 | 90 分钟 |
| S.2d | [网络隔离、egress 代理与 PID 1 的 init 职责](lessons/S.2d-%E7%BD%91%E7%BB%9C%E9%9A%94%E7%A6%BB%E3%80%81egress-%E4%BB%A3%E7%90%86%E4%B8%8E-PID-1-%E7%9A%84-init-%E8%81%8C%E8%B4%A3.md) | 进阶 | 75 分钟 |
| S.2e | [资源与回收：rlimit、cgroup、超时与输出上限](lessons/S.2e-%E8%B5%84%E6%BA%90%E4%B8%8E%E5%9B%9E%E6%94%B6%EF%BC%9Arlimit%E3%80%81cgroup%E3%80%81%E8%B6%85%E6%97%B6%E4%B8%8E%E8%BE%93%E5%87%BA%E4%B8%8A%E9%99%90.md) | 必修 | 90 分钟 |
| S.2capstone | [S.2 综合项目：自己动手实现 minibox 与逃逸/限额验收套件](lessons/S.2capstone-S.2-%E7%BB%BC%E5%90%88%E9%A1%B9%E7%9B%AE%EF%BC%9A%E8%87%AA%E5%B7%B1%E5%8A%A8%E6%89%8B%E5%AE%9E%E7%8E%B0-minibox-%E4%B8%8E%E9%80%83%E9%80%B8%E9%99%90%E9%A2%9D%E9%AA%8C%E6%94%B6%E5%A5%97%E4%BB%B6.md) | 必修 | 240 分钟 |

### 可观测客户端（S.3）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| S.3a | [Prometheus client_golang：指标类型、标签基数与暴露端点](lessons/S.3a-Prometheus-client_golang%EF%BC%9A%E6%8C%87%E6%A0%87%E7%B1%BB%E5%9E%8B%E3%80%81%E6%A0%87%E7%AD%BE%E5%9F%BA%E6%95%B0%E4%B8%8E%E6%9A%B4%E9%9C%B2%E7%AB%AF%E7%82%B9.md) | 必修 | 75 分钟 |
| S.3b | [自定义 Collector：写一个 sandbox exporter](lessons/S.3b-%E8%87%AA%E5%AE%9A%E4%B9%89-Collector%EF%BC%9A%E5%86%99%E4%B8%80%E4%B8%AA-sandbox-exporter.md) | 必修 | 75 分钟 |
| S.3c | [OpenTelemetry：trace 传播、采样与 metrics 基数](lessons/S.3c-OpenTelemetry%EF%BC%9Atrace-%E4%BC%A0%E6%92%AD%E3%80%81%E9%87%87%E6%A0%B7%E4%B8%8E-metrics-%E5%9F%BA%E6%95%B0.md) | 进阶 | 75 分钟 |

### client-go 与控制器（S.4）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| S.4a | [client-go 基础：限流、重试、超时与 fake clientset 的边界](lessons/S.4a-client-go-%E5%9F%BA%E7%A1%80%EF%BC%9A%E9%99%90%E6%B5%81%E3%80%81%E9%87%8D%E8%AF%95%E3%80%81%E8%B6%85%E6%97%B6%E4%B8%8E-fake-clientset-%E7%9A%84%E8%BE%B9%E7%95%8C.md) | 必修 | 75 分钟 |
| S.4b | [Informer、Lister 与 workqueue：缓存和队列的契约](lessons/S.4b-Informer%E3%80%81Lister-%E4%B8%8E-workqueue%EF%BC%9A%E7%BC%93%E5%AD%98%E5%92%8C%E9%98%9F%E5%88%97%E7%9A%84%E5%A5%91%E7%BA%A6.md) | 必修 | 90 分钟 |
| S.4c | [写一个 SandboxPool controller：水平触发、幂等与测试](lessons/S.4c-%E5%86%99%E4%B8%80%E4%B8%AA-SandboxPool-controller%EF%BC%9A%E6%B0%B4%E5%B9%B3%E8%A7%A6%E5%8F%91%E3%80%81%E5%B9%82%E7%AD%89%E4%B8%8E%E6%B5%8B%E8%AF%95.md) | 进阶 | 120 分钟 |

每篇顶部是教学版讲解和跟敲步骤，开头标了层级、建议用时和运行验证状态。

← 返回[学习指引](../../README.md)
