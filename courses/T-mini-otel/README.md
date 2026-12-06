# mini-OTel：逐课可敲的 Go 课程（T.1～T.12）

用 Go 标准库从零写一个 OpenTelemetry：三种信号（追踪、指标、日志）的 API 和 SDK、上下文传播、采样、OTLP 的 protobuf 编码和 OTLP/HTTP 导出器、
net/http 的自动埋点、Prometheus 的文本格式和 remote write、log/slog 的 bridge，最后是一个 mini-Collector 和一个端到端的演示。

依据是 opentelemetry.io 的规范、`opentelemetry-proto` 的 `.proto` 文件、W3C Trace Context 和 Baggage、语义约定、Prometheus 的格式和 remote write 规范，
不是任何 SDK 的源码走读。不确定的地方在每课的"这一课的账"里标了**需核对**。

和官方实现的核对：
- OTLP 的追踪（T.5）、指标（T.9）、日志（T.10）由官方 Python 包 `opentelemetry-proto`（1.45.2）解析后重新编码，字节完全相同。
- Prometheus 的文本格式（T.9）由官方 Python 客户端 `prometheus-client`（0.26.0）的解析器解析。
- remote write（T.9）推给前一个系列的 mini-Prometheus（P.14），再用 PromQL 查询。

## 关于这个目录

这里只有**渲染好的课文**（`lessons/`）：每课是一串"说明 → 新建文件 / 打补丁 → 运行命令"，命令的输出是构建课程时真实跑出来的。
从第一课开始，按顺序在一个空目录里照着敲，就能得到和课文一致的代码。原课程包里的逐课源码快照、开发树和构建工具没有放进这个仓库。

每课末尾有"这一课的账"：新增了什么、哪些细节**需核对**、做了哪些简化。

## 课程

| 课 | 标题 |
|---|---|
| T.1 | [trace 数据模型与 W3C Trace Context](lessons/01-t01.md) |
| T.2 | [API 和 context：Tracer、Span、属性、状态](lessons/02-t02.md) |
| T.3 | [SDK 的管道：Resource、限制、导出器、批量处理器](lessons/03-t03.md) |
| T.4 | [采样和 baggage](lessons/04-t04.md) |
| T.5 | [OTLP：手写 protobuf、用官方实现核对、OTLP/HTTP 导出器](lessons/05-t05.md) |
| T.6 | [net/http 埋点与 HTTP 语义约定](lessons/06-t06.md) |
| T.7 | [指标的 API 和 SDK：instrument、聚合、时间性、View、基数限制](lessons/07-t07.md) |
| T.8 | [指数直方图：自动选择精度的桶](lessons/08-t08.md) |
| T.9 | [指标的导出：OTLP、Prometheus 的文本格式、remote write](lessons/09-t09.md) |
| T.10 | [日志：bridge API、SDK、log/slog 的 bridge、OTLP](lessons/10-t10.md) |
| T.11 | [mini-Collector：接收、处理、导出、管道](lessons/11-t11.md) |
| T.12 | [收官：三种信号的汇合、回顾](lessons/12-t12.md) |

← 返回[学习指引](../../README.md)
