# minimcp：逐课可敲的 Go 课程（M.1～M.12）

用 Go 标准库从零写一个 MCP（Model Context Protocol）实现，协议的两端都写：
JSON-RPC、生命周期、工具、资源、提示词、补全、日志、分页、进度与取消、服务器调用客户端（sampling、roots、elicitation）、
stdio 和 Streamable HTTP 两种传输、OAuth 2.1 授权。最后做一个查询 Prometheus 的运维服务器和一个命令行 inspector。

依据是 modelcontextprotocol.io 的规范（基线 2025-06-18）和它引用的 RFC，不是任何 SDK 的源码走读。不确定的地方在每课的"这一课的账"里标了**需核对**。
M.10 和官方 Python SDK（mcp 2.3.0）做了双向互通测试，stdio 和 HTTP 都通过。

## 关于这个目录

这里只有**渲染好的课文**（`lessons/`）：每课是一串"说明 → 新建文件 / 打补丁 → 运行命令"，命令的输出是构建课程时真实跑出来的。
从第一课开始，按顺序在一个空目录里照着敲，就能得到和课文一致的代码。原课程包里的逐课源码快照、开发树和构建工具没有放进这个仓库。

每课末尾有"这一课的账"：新增了什么、哪些细节**需核对**、做了哪些简化。

## 课程

| 课 | 标题 |
|---|---|
| M.1 | [JSON-RPC 2.0 与 stdio 分帧](lessons/01-m01.md) |
| M.2 | [生命周期：握手、版本协商、能力、ping、关闭](lessons/02-m02.md) |
| M.3 | [工具：tools/list、tools/call、内容块、结构化结果、isError](lessons/03-m03.md) |
| M.4 | [JSON Schema：从 Go 类型生成、按 schema 校验](lessons/04-m04.md) |
| M.5 | [资源：list、read、URI 模板（RFC 6570）、订阅](lessons/05-m05.md) |
| M.6 | [提示词、补全、日志、分页](lessons/06-m06.md) |
| M.7 | [进度、取消、超时](lessons/07-m07.md) |
| M.8 | [服务器调用客户端：sampling、roots、elicitation](lessons/08-m08.md) |
| M.9 | [Streamable HTTP 服务端：会话、SSE、断点续传、Origin](lessons/09-m09.md) |
| M.10 | [HTTP 客户端，以及和官方 Python SDK 的双向互通](lessons/10-m10.md) |
| M.11 | [授权：资源服务器、迷你授权服务器、PKCE、客户端流程](lessons/11-m11.md) |
| M.12 | [收官：查询 Prometheus 的运维服务器、inspector、回顾](lessons/12-m12.md) |

← 返回[学习指引](../../README.md)
