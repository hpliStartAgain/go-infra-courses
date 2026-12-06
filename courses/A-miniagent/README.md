# A · miniagent：最小的 coding agent（21 篇）

用 Go 标准库从零写一个最小的 coding agent：消息模型和流式 API、Anthropic 客户端、工具系统（读写改文件、搜索、bash）、权限和用户批准、REPL、
系统提示词和项目记忆、会话持久化、token 计量和两种上下文压缩、技能、待办清单和子代理、钩子、把 bash 放进沙箱，最后组装成命令行程序并用七个验收场景结业。全部逐课跟敲。

## 和其他课的关系

- 前置：Go 基础的第 0～5 阶段（并发、HTTP、JSON）。原顺序里排在 S.4 之后、第 6 阶段之前。
- A.19 要用到 [X · 平台与沙箱补充](../X-platform-sandbox/README.md) 的 S.2 做出来的 minibox，建议先学完 S.1、S.2。
- [D · mini-dsh](../D-mini-dsh/README.md) 是一个完整得多的 agent 宿主（插件内核、事件日志、SDK、MCP、OTel），学完 A 再学 D，会看到同样的问题在更大系统里怎么组织。

## 课程

### 消息、流式响应与客户端（A.1～A.4）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| A.1 | [消息模型：内容块与 JSON 联合类型](lessons/A.1-%E6%B6%88%E6%81%AF%E6%A8%A1%E5%9E%8B%EF%BC%9A%E5%86%85%E5%AE%B9%E5%9D%97%E4%B8%8E-JSON-%E8%81%94%E5%90%88%E7%B1%BB%E5%9E%8B.md) | 必修 | 60 分钟 |
| A.2 | [流式响应：SSE 解析与内容块累积](lessons/A.2-%E6%B5%81%E5%BC%8F%E5%93%8D%E5%BA%94%EF%BC%9ASSE-%E8%A7%A3%E6%9E%90%E4%B8%8E%E5%86%85%E5%AE%B9%E5%9D%97%E7%B4%AF%E7%A7%AF.md) | 必修 | 90 分钟 |
| A.3 | [Anthropic 客户端：请求、错误分类与重试](lessons/A.3-Anthropic-%E5%AE%A2%E6%88%B7%E7%AB%AF%EF%BC%9A%E8%AF%B7%E6%B1%82%E3%80%81%E9%94%99%E8%AF%AF%E5%88%86%E7%B1%BB%E4%B8%8E%E9%87%8D%E8%AF%95.md) | 必修 | 90 分钟 |
| A.4 | [剧本化 Provider 与最小 Agent 循环](lessons/A.4-%E5%89%A7%E6%9C%AC%E5%8C%96-Provider-%E4%B8%8E%E6%9C%80%E5%B0%8F-Agent-%E5%BE%AA%E7%8E%AF.md) | 必修 | 60 分钟 |

### 工具系统（A.5～A.7）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| A.5 | [工具系统与 read_file：Agent 循环真正转起来](lessons/A.5-%E5%B7%A5%E5%85%B7%E7%B3%BB%E7%BB%9F%E4%B8%8E-read_file%EF%BC%9AAgent-%E5%BE%AA%E7%8E%AF%E7%9C%9F%E6%AD%A3%E8%BD%AC%E8%B5%B7%E6%9D%A5.md) | 必修 | 150 分钟 |
| A.6 | [写文件、改文件与搜索：write_file / edit_file / glob / grep](lessons/A.6-%E5%86%99%E6%96%87%E4%BB%B6%E3%80%81%E6%94%B9%E6%96%87%E4%BB%B6%E4%B8%8E%E6%90%9C%E7%B4%A2%EF%BC%9Awrite_file-edit_file-glob-grep.md) | 必修 | 120 分钟 |
| A.7 | [bash 工具：超时、进程组、输出截断与环境清理](lessons/A.7-bash-%E5%B7%A5%E5%85%B7%EF%BC%9A%E8%B6%85%E6%97%B6%E3%80%81%E8%BF%9B%E7%A8%8B%E7%BB%84%E3%80%81%E8%BE%93%E5%87%BA%E6%88%AA%E6%96%AD%E4%B8%8E%E7%8E%AF%E5%A2%83%E6%B8%85%E7%90%86.md) | 必修 | 90 分钟 |

### 权限、交互、提示词与会话（A.8～A.11）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| A.8 | [权限系统：模式、规则与用户批准](lessons/A.8-%E6%9D%83%E9%99%90%E7%B3%BB%E7%BB%9F%EF%BC%9A%E6%A8%A1%E5%BC%8F%E3%80%81%E8%A7%84%E5%88%99%E4%B8%8E%E7%94%A8%E6%88%B7%E6%89%B9%E5%87%86.md) | 必修 | 120 分钟 |
| A.9 | [交互循环：REPL、Ctrl-C 中断与斜杠命令](lessons/A.9-%E4%BA%A4%E4%BA%92%E5%BE%AA%E7%8E%AF%EF%BC%9AREPL%E3%80%81Ctrl-C-%E4%B8%AD%E6%96%AD%E4%B8%8E%E6%96%9C%E6%9D%A0%E5%91%BD%E4%BB%A4.md) | 必修 | 120 分钟 |
| A.10 | [系统提示词、项目记忆（MINIAGENT.md）与提示词缓存](lessons/A.10-%E7%B3%BB%E7%BB%9F%E6%8F%90%E7%A4%BA%E8%AF%8D%E3%80%81%E9%A1%B9%E7%9B%AE%E8%AE%B0%E5%BF%86%EF%BC%88MINIAGENT.md%EF%BC%89%E4%B8%8E%E6%8F%90%E7%A4%BA%E8%AF%8D%E7%BC%93%E5%AD%98.md) | 必修 | 120 分钟 |
| A.11 | [会话持久化：追加式 JSONL 日志、恢复与崩溃修复](lessons/A.11-%E4%BC%9A%E8%AF%9D%E6%8C%81%E4%B9%85%E5%8C%96%EF%BC%9A%E8%BF%BD%E5%8A%A0%E5%BC%8F-JSONL-%E6%97%A5%E5%BF%97%E3%80%81%E6%81%A2%E5%A4%8D%E4%B8%8E%E5%B4%A9%E6%BA%83%E4%BF%AE%E5%A4%8D.md) | 必修 | 120 分钟 |

### 上下文管理（A.12～A.14）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| A.12 | [Token 计量：知道上下文还剩多少](lessons/A.12-Token-%E8%AE%A1%E9%87%8F%EF%BC%9A%E7%9F%A5%E9%81%93%E4%B8%8A%E4%B8%8B%E6%96%87%E8%BF%98%E5%89%A9%E5%A4%9A%E5%B0%91.md) | 必修 | 90 分钟 |
| A.13 | [微压缩：清理旧的工具输出](lessons/A.13-%E5%BE%AE%E5%8E%8B%E7%BC%A9%EF%BC%9A%E6%B8%85%E7%90%86%E6%97%A7%E7%9A%84%E5%B7%A5%E5%85%B7%E8%BE%93%E5%87%BA.md) | 必修 | 60 分钟 |
| A.14 | [摘要压缩：让长任务不会死在上下文窗口上](lessons/A.14-%E6%91%98%E8%A6%81%E5%8E%8B%E7%BC%A9%EF%BC%9A%E8%AE%A9%E9%95%BF%E4%BB%BB%E5%8A%A1%E4%B8%8D%E4%BC%9A%E6%AD%BB%E5%9C%A8%E4%B8%8A%E4%B8%8B%E6%96%87%E7%AA%97%E5%8F%A3%E4%B8%8A.md) | 必修 | 150 分钟 |

### 技能、待办与子代理（A.15～A.17）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| A.15 | [技能（Skills）上：SKILL.md 的格式、解析与发现](lessons/A.15-%E6%8A%80%E8%83%BD%EF%BC%88Skills%EF%BC%89%E4%B8%8A%EF%BC%9ASKILL.md-%E7%9A%84%E6%A0%BC%E5%BC%8F%E3%80%81%E8%A7%A3%E6%9E%90%E4%B8%8E%E5%8F%91%E7%8E%B0.md) | 必修 | 90 分钟 |
| A.16 | [技能（Skills）下：skill 工具、斜杠调用与只读授权](lessons/A.16-%E6%8A%80%E8%83%BD%EF%BC%88Skills%EF%BC%89%E4%B8%8B%EF%BC%9Askill-%E5%B7%A5%E5%85%B7%E3%80%81%E6%96%9C%E6%9D%A0%E8%B0%83%E7%94%A8%E4%B8%8E%E5%8F%AA%E8%AF%BB%E6%8E%88%E6%9D%83.md) | 必修 | 90 分钟 |
| A.17 | [待办清单与子代理：让长任务不跑偏、让大搜索不撑爆上下文](lessons/A.17-%E5%BE%85%E5%8A%9E%E6%B8%85%E5%8D%95%E4%B8%8E%E5%AD%90%E4%BB%A3%E7%90%86%EF%BC%9A%E8%AE%A9%E9%95%BF%E4%BB%BB%E5%8A%A1%E4%B8%8D%E8%B7%91%E5%81%8F%E3%80%81%E8%AE%A9%E5%A4%A7%E6%90%9C%E7%B4%A2%E4%B8%8D%E6%92%91%E7%88%86%E4%B8%8A%E4%B8%8B%E6%96%87.md) | 必修 | 120 分钟 |

### 扩展、沙箱与组装（A.18～A.20）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| A.18 | [钩子（Hooks）：用你自己的脚本约束和扩展 Agent](lessons/A.18-%E9%92%A9%E5%AD%90%EF%BC%88Hooks%EF%BC%89%EF%BC%9A%E7%94%A8%E4%BD%A0%E8%87%AA%E5%B7%B1%E7%9A%84%E8%84%9A%E6%9C%AC%E7%BA%A6%E6%9D%9F%E5%92%8C%E6%89%A9%E5%B1%95-Agent.md) | 进阶 | 120 分钟 |
| A.19 | [把 bash 放进沙箱：用 minibox 限制命令的破坏半径](lessons/A.19-%E6%8A%8A-bash-%E6%94%BE%E8%BF%9B%E6%B2%99%E7%AE%B1%EF%BC%9A%E7%94%A8-minibox-%E9%99%90%E5%88%B6%E5%91%BD%E4%BB%A4%E7%9A%84%E7%A0%B4%E5%9D%8F%E5%8D%8A%E5%BE%84.md) | 进阶 | 90 分钟 |
| A.20 | [组装：settings.json、命令行与主程序](lessons/A.20-%E7%BB%84%E8%A3%85%EF%BC%9Asettings.json%E3%80%81%E5%91%BD%E4%BB%A4%E8%A1%8C%E4%B8%8E%E4%B8%BB%E7%A8%8B%E5%BA%8F.md) | 必修 | 150 分钟 |

### 结业

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| A.capstone | [结业：七个验收场景，和接上真实 API 之前的清单](lessons/A.capstone-%E7%BB%93%E4%B8%9A%EF%BC%9A%E4%B8%83%E4%B8%AA%E9%AA%8C%E6%94%B6%E5%9C%BA%E6%99%AF%EF%BC%8C%E5%92%8C%E6%8E%A5%E4%B8%8A%E7%9C%9F%E5%AE%9E-API-%E4%B9%8B%E5%89%8D%E7%9A%84%E6%B8%85%E5%8D%95.md) | 必修 | 240 分钟 |

每篇顶部是教学版讲解和跟敲步骤，开头标了层级、建议用时和运行验证状态。

← 返回[学习指引](../../README.md)
