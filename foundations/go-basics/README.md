# Go 语言基础（198 篇）

一套按前置依赖组织的 Go 原子课程：语言语义、测试、标准库、并发、HTTP 与数据库、工具链与性能诊断、运行时，以及常用框架，最后是四条贯穿全程的连续实践和一次掌握自评。
这是本仓库所有课程的前置。

- 共 198 篇：必修 141 篇（约 151 小时），进阶 30 篇，选修 27 篇。每个阶段以一篇 capstone（阶段验收）收尾。
- 版本基线 Go 1.27.1，资料核对日期 2026 年 10 月 3 日；依据 Go 语言规范、内存模型、标准库文档、发行说明和各框架官方文档。
- 每篇顶部是**教学版**（通俗讲解、代码先行、思考题、20～30 分钟的编程实验和答案要点），下面完整保留**原教材**：目标、前置、预测、最小实验与原理、边界与故障、修复任务、验证与证据、迁移题与参考答案。
- 每篇开头标了层级、建议用时和"运行验证"：已实跑＝本课的最小实验和列出的命令实际执行过；部分实跑＝正文写明了覆盖到哪里；待运行＝需要学习者自己完成。

## 怎么学

1. 按下面的顺序学，必修课组成主线；进阶和选修课在完成前置后按需展开。少数编号会回跳（例如 1.8c 排在 1.9b 之后），那是为了先补足它需要的概念。
2. 每篇：先写预测 → 跑最小实验 → 解释结果（分清语言保证、库契约和某个版本的实现观察）→ 制造边界或故障并修复 → 用测试或工具输出留证据 → 回答迁移题。
3. 掌握标准是能解释、能独立实现、能处理失败、能给出验证证据；实验跑通只是其中一步。
4. 第 9 阶段的四条主线（文件处理 CLI、并发任务处理器、本地任务服务、故障与性能实验集）贯穿前面各阶段，可以边学边推进。

## 和补充课程的穿插

原课程顺序里，三门补充课插在基础课中间，学到对应位置可以转过去：


- 学完 **4.capstone** 之后：[X · 平台与沙箱补充](../../courses/X-platform-sandbox/README.md) 的 S.1a～S.2capstone（10 篇）
- 学完 **5.capstone** 之后：[X · 平台与沙箱补充](../../courses/X-platform-sandbox/README.md) 的 S.3a～S.4c（6 篇）
- 学完 **5.capstone** 之后：[A · miniagent](../../courses/A-miniagent/README.md) 的 A.1～A.capstone（21 篇）
- 学完 **6.1a** 之后：[O · miniosb](../../courses/O-miniosb/README.md) 的 O.1～O.32（32 篇）

## 0 环境与基础工具（9 篇）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| 0.1a | [确认 Go 工具链、环境与编辑器](0-env/0.1a-%E7%A1%AE%E8%AE%A4-Go-%E5%B7%A5%E5%85%B7%E9%93%BE%E3%80%81%E7%8E%AF%E5%A2%83%E4%B8%8E%E7%BC%96%E8%BE%91%E5%99%A8.md) | 必修 | 45 分钟 |
| 0.1b | [区分工具链版本、go 指令与依赖版本](0-env/0.1b-%E5%8C%BA%E5%88%86%E5%B7%A5%E5%85%B7%E9%93%BE%E7%89%88%E6%9C%AC%E3%80%81go-%E6%8C%87%E4%BB%A4%E4%B8%8E%E4%BE%9D%E8%B5%96%E7%89%88%E6%9C%AC.md) | 必修 | 45 分钟 |
| 0.2a | [读懂源文件、导入与导出边界](0-env/0.2a-%E8%AF%BB%E6%87%82%E6%BA%90%E6%96%87%E4%BB%B6%E3%80%81%E5%AF%BC%E5%85%A5%E4%B8%8E%E5%AF%BC%E5%87%BA%E8%BE%B9%E7%95%8C.md) | 必修 | 45 分钟 |
| 0.2b | [用包路径与模块路径拆分程序](0-env/0.2b-%E7%94%A8%E5%8C%85%E8%B7%AF%E5%BE%84%E4%B8%8E%E6%A8%A1%E5%9D%97%E8%B7%AF%E5%BE%84%E6%8B%86%E5%88%86%E7%A8%8B%E5%BA%8F.md) | 必修 | 45 分钟 |
| 0.3a | [建立格式化、测试与构建流程](0-env/0.3a-%E5%BB%BA%E7%AB%8B%E6%A0%BC%E5%BC%8F%E5%8C%96%E3%80%81%E6%B5%8B%E8%AF%95%E4%B8%8E%E6%9E%84%E5%BB%BA%E6%B5%81%E7%A8%8B.md) | 必修 | 45 分钟 |
| 0.3b | [从编译诊断、测试失败与文档定位问题](0-env/0.3b-%E4%BB%8E%E7%BC%96%E8%AF%91%E8%AF%8A%E6%96%AD%E3%80%81%E6%B5%8B%E8%AF%95%E5%A4%B1%E8%B4%A5%E4%B8%8E%E6%96%87%E6%A1%A3%E5%AE%9A%E4%BD%8D%E9%97%AE%E9%A2%98.md) | 必修 | 45 分钟 |
| 0.4a | [用 TestXxx 与明确断言建立第一项测试](0-env/0.4a-%E7%94%A8-TestXxx-%E4%B8%8E%E6%98%8E%E7%A1%AE%E6%96%AD%E8%A8%80%E5%BB%BA%E7%AB%8B%E7%AC%AC%E4%B8%80%E9%A1%B9%E6%B5%8B%E8%AF%95.md) | 必修 | 45 分钟 |
| 0.4b | [按输入分区设计正常、边界与错误案例](0-env/0.4b-%E6%8C%89%E8%BE%93%E5%85%A5%E5%88%86%E5%8C%BA%E8%AE%BE%E8%AE%A1%E6%AD%A3%E5%B8%B8%E3%80%81%E8%BE%B9%E7%95%8C%E4%B8%8E%E9%94%99%E8%AF%AF%E6%A1%88%E4%BE%8B.md) | 必修 | 45 分钟 |
| 0.capstone | [阶段验收：独立完成模块、函数、测试与构建](0-env/0.capstone-%E9%98%B6%E6%AE%B5%E9%AA%8C%E6%94%B6%EF%BC%9A%E7%8B%AC%E7%AB%8B%E5%AE%8C%E6%88%90%E6%A8%A1%E5%9D%97%E3%80%81%E5%87%BD%E6%95%B0%E3%80%81%E6%B5%8B%E8%AF%95%E4%B8%8E%E6%9E%84%E5%BB%BA.md) | 必修 | 90 分钟 |

## 1 语言与数据语义（42 篇）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| 1.1a | [变量、零值与遮蔽：名字相同不等于同一变量](1-language/1.1a-%E5%8F%98%E9%87%8F%E3%80%81%E9%9B%B6%E5%80%BC%E4%B8%8E%E9%81%AE%E8%94%BD%EF%BC%9A%E5%90%8D%E5%AD%97%E7%9B%B8%E5%90%8C%E4%B8%8D%E7%AD%89%E4%BA%8E%E5%90%8C%E4%B8%80%E5%8F%98%E9%87%8F.md) | 必修 | 45 分钟 |
| 1.1b | [常量、无类型常量与 iota](1-language/1.1b-%E5%B8%B8%E9%87%8F%E3%80%81%E6%97%A0%E7%B1%BB%E5%9E%8B%E5%B8%B8%E9%87%8F%E4%B8%8E-iota.md) | 必修 | 45 分钟 |
| 1.1c | [包初始化依赖与 init 的执行边界](1-language/1.1c-%E5%8C%85%E5%88%9D%E5%A7%8B%E5%8C%96%E4%BE%9D%E8%B5%96%E4%B8%8E-init-%E7%9A%84%E6%89%A7%E8%A1%8C%E8%BE%B9%E7%95%8C.md) | 必修 | 45 分钟 |
| 1.2a | [整数宽度、运行期溢出与转换截断](1-language/1.2a-%E6%95%B4%E6%95%B0%E5%AE%BD%E5%BA%A6%E3%80%81%E8%BF%90%E8%A1%8C%E6%9C%9F%E6%BA%A2%E5%87%BA%E4%B8%8E%E8%BD%AC%E6%8D%A2%E6%88%AA%E6%96%AD.md) | 必修 | 45 分钟 |
| 1.2b | [浮点表示、常量计算与比较误差](1-language/1.2b-%E6%B5%AE%E7%82%B9%E8%A1%A8%E7%A4%BA%E3%80%81%E5%B8%B8%E9%87%8F%E8%AE%A1%E7%AE%97%E4%B8%8E%E6%AF%94%E8%BE%83%E8%AF%AF%E5%B7%AE.md) | 必修 | 45 分钟 |
| 1.2c | [定义类型、类型别名与明确转换](1-language/1.2c-%E5%AE%9A%E4%B9%89%E7%B1%BB%E5%9E%8B%E3%80%81%E7%B1%BB%E5%9E%8B%E5%88%AB%E5%90%8D%E4%B8%8E%E6%98%8E%E7%A1%AE%E8%BD%AC%E6%8D%A2.md) | 必修 | 45 分钟 |
| 1.3a | [字符串的字节长度、码点与 UTF-8 遍历](1-language/1.3a-%E5%AD%97%E7%AC%A6%E4%B8%B2%E7%9A%84%E5%AD%97%E8%8A%82%E9%95%BF%E5%BA%A6%E3%80%81%E7%A0%81%E7%82%B9%E4%B8%8E-UTF-8-%E9%81%8D%E5%8E%86.md) | 必修 | 45 分钟 |
| 1.3b | [非法 UTF-8、组合字符与用户可见字符](1-language/1.3b-%E9%9D%9E%E6%B3%95-UTF-8%E3%80%81%E7%BB%84%E5%90%88%E5%AD%97%E7%AC%A6%E4%B8%8E%E7%94%A8%E6%88%B7%E5%8F%AF%E8%A7%81%E5%AD%97%E7%AC%A6.md) | 必修 | 45 分钟 |
| 1.4a | [数组与结构体的值传递和复制边界](1-language/1.4a-%E6%95%B0%E7%BB%84%E4%B8%8E%E7%BB%93%E6%9E%84%E4%BD%93%E7%9A%84%E5%80%BC%E4%BC%A0%E9%80%92%E5%92%8C%E5%A4%8D%E5%88%B6%E8%BE%B9%E7%95%8C.md) | 必修 | 45 分钟 |
| 1.4b | [指针、nil、new 与 make 的职责](1-language/1.4b-%E6%8C%87%E9%92%88%E3%80%81nil%E3%80%81new-%E4%B8%8E-make-%E7%9A%84%E8%81%8C%E8%B4%A3.md) | 必修 | 45 分钟 |
| 1.5a | [切片长度、容量与底层数组的共享关系](1-language/1.5a-%E5%88%87%E7%89%87%E9%95%BF%E5%BA%A6%E3%80%81%E5%AE%B9%E9%87%8F%E4%B8%8E%E5%BA%95%E5%B1%82%E6%95%B0%E7%BB%84%E7%9A%84%E5%85%B1%E4%BA%AB%E5%85%B3%E7%B3%BB.md) | 必修 | 45 分钟 |
| 1.5b | [append 的两种路径与返回值责任](1-language/1.5b-append-%E7%9A%84%E4%B8%A4%E7%A7%8D%E8%B7%AF%E5%BE%84%E4%B8%8E%E8%BF%94%E5%9B%9E%E5%80%BC%E8%B4%A3%E4%BB%BB.md) | 必修 | 45 分钟 |
| 1.5c | [copy、浅拷贝与按所有权定义的深拷贝](1-language/1.5c-copy%E3%80%81%E6%B5%85%E6%8B%B7%E8%B4%9D%E4%B8%8E%E6%8C%89%E6%89%80%E6%9C%89%E6%9D%83%E5%AE%9A%E4%B9%89%E7%9A%84%E6%B7%B1%E6%8B%B7%E8%B4%9D.md) | 必修 | 45 分钟 |
| 1.5d | [nil 切片、空切片与大数组保留](1-language/1.5d-nil-%E5%88%87%E7%89%87%E3%80%81%E7%A9%BA%E5%88%87%E7%89%87%E4%B8%8E%E5%A4%A7%E6%95%B0%E7%BB%84%E4%BF%9D%E7%95%99.md) | 必修 | 45 分钟 |
| 1.6a | [map 的增删查改、缺失键与可比较键](1-language/1.6a-map-%E7%9A%84%E5%A2%9E%E5%88%A0%E6%9F%A5%E6%94%B9%E3%80%81%E7%BC%BA%E5%A4%B1%E9%94%AE%E4%B8%8E%E5%8F%AF%E6%AF%94%E8%BE%83%E9%94%AE.md) | 必修 | 45 分钟 |
| 1.6b | [map 赋值共享、元素副本与遍历顺序](1-language/1.6b-map-%E8%B5%8B%E5%80%BC%E5%85%B1%E4%BA%AB%E3%80%81%E5%85%83%E7%B4%A0%E5%89%AF%E6%9C%AC%E4%B8%8E%E9%81%8D%E5%8E%86%E9%A1%BA%E5%BA%8F.md) | 必修 | 45 分钟 |
| 1.6c | [map 并发边界：共享不等于同步](1-language/1.6c-map-%E5%B9%B6%E5%8F%91%E8%BE%B9%E7%95%8C%EF%BC%9A%E5%85%B1%E4%BA%AB%E4%B8%8D%E7%AD%89%E4%BA%8E%E5%90%8C%E6%AD%A5.md) | 必修 | 45 分钟 |
| 1.7a | [结构体字段、标签与可比较性](1-language/1.7a-%E7%BB%93%E6%9E%84%E4%BD%93%E5%AD%97%E6%AE%B5%E3%80%81%E6%A0%87%E7%AD%BE%E4%B8%8E%E5%8F%AF%E6%AF%94%E8%BE%83%E6%80%A7.md) | 必修 | 45 分钟 |
| 1.7c | [结构体大小、对齐与填充的观察边界](1-language/1.7c-%E7%BB%93%E6%9E%84%E4%BD%93%E5%A4%A7%E5%B0%8F%E3%80%81%E5%AF%B9%E9%BD%90%E4%B8%8E%E5%A1%AB%E5%85%85%E7%9A%84%E8%A7%82%E5%AF%9F%E8%BE%B9%E7%95%8C.md) | 必修 | 45 分钟 |
| 1.8a | [if、for、switch 与标签的控制边界](1-language/1.8a-if%E3%80%81for%E3%80%81switch-%E4%B8%8E%E6%A0%87%E7%AD%BE%E7%9A%84%E6%8E%A7%E5%88%B6%E8%BE%B9%E7%95%8C.md) | 必修 | 45 分钟 |
| 1.8b | [range 的元素副本与可变数据](1-language/1.8b-range-%E7%9A%84%E5%85%83%E7%B4%A0%E5%89%AF%E6%9C%AC%E4%B8%8E%E5%8F%AF%E5%8F%98%E6%95%B0%E6%8D%AE.md) | 必修 | 45 分钟 |
| 1.9a | [函数签名、多返回值、命名结果与可变参数](1-language/1.9a-%E5%87%BD%E6%95%B0%E7%AD%BE%E5%90%8D%E3%80%81%E5%A4%9A%E8%BF%94%E5%9B%9E%E5%80%BC%E3%80%81%E5%91%BD%E5%90%8D%E7%BB%93%E6%9E%9C%E4%B8%8E%E5%8F%AF%E5%8F%98%E5%8F%82%E6%95%B0.md) | 必修 | 45 分钟 |
| 1.9b | [函数值、闭包状态与递归终止](1-language/1.9b-%E5%87%BD%E6%95%B0%E5%80%BC%E3%80%81%E9%97%AD%E5%8C%85%E7%8A%B6%E6%80%81%E4%B8%8E%E9%80%92%E5%BD%92%E7%BB%88%E6%AD%A2.md) | 必修 | 45 分钟 |
| 1.8c | [Go 1.22 之后的循环变量与闭包捕获](1-language/1.8c-Go-1.22-%E4%B9%8B%E5%90%8E%E7%9A%84%E5%BE%AA%E7%8E%AF%E5%8F%98%E9%87%8F%E4%B8%8E%E9%97%AD%E5%8C%85%E6%8D%95%E8%8E%B7.md) | 必修 | 45 分钟 |
| 1.9c | [目录递归：终止、错误传播与测试替身](1-language/1.9c-%E7%9B%AE%E5%BD%95%E9%80%92%E5%BD%92%EF%BC%9A%E7%BB%88%E6%AD%A2%E3%80%81%E9%94%99%E8%AF%AF%E4%BC%A0%E6%92%AD%E4%B8%8E%E6%B5%8B%E8%AF%95%E6%9B%BF%E8%BA%AB.md) | 必修 | 45 分钟 |
| 1.10a | [值接收者、指针接收者与方法集](1-language/1.10a-%E5%80%BC%E6%8E%A5%E6%94%B6%E8%80%85%E3%80%81%E6%8C%87%E9%92%88%E6%8E%A5%E6%94%B6%E8%80%85%E4%B8%8E%E6%96%B9%E6%B3%95%E9%9B%86.md) | 必修 | 45 分钟 |
| 1.7b | [嵌入、方法提升与名称冲突](1-language/1.7b-%E5%B5%8C%E5%85%A5%E3%80%81%E6%96%B9%E6%B3%95%E6%8F%90%E5%8D%87%E4%B8%8E%E5%90%8D%E7%A7%B0%E5%86%B2%E7%AA%81.md) | 必修 | 45 分钟 |
| 1.10b | [方法值、方法表达式与接收者捕获时机](1-language/1.10b-%E6%96%B9%E6%B3%95%E5%80%BC%E3%80%81%E6%96%B9%E6%B3%95%E8%A1%A8%E8%BE%BE%E5%BC%8F%E4%B8%8E%E6%8E%A5%E6%94%B6%E8%80%85%E6%8D%95%E8%8E%B7%E6%97%B6%E6%9C%BA.md) | 必修 | 45 分钟 |
| 1.11a | [隐式接口、小接口与使用方依赖](1-language/1.11a-%E9%9A%90%E5%BC%8F%E6%8E%A5%E5%8F%A3%E3%80%81%E5%B0%8F%E6%8E%A5%E5%8F%A3%E4%B8%8E%E4%BD%BF%E7%94%A8%E6%96%B9%E4%BE%9D%E8%B5%96.md) | 必修 | 45 分钟 |
| 1.11b | [接口动态类型、动态值与 typed nil](1-language/1.11b-%E6%8E%A5%E5%8F%A3%E5%8A%A8%E6%80%81%E7%B1%BB%E5%9E%8B%E3%80%81%E5%8A%A8%E6%80%81%E5%80%BC%E4%B8%8E-typed-nil.md) | 必修 | 45 分钟 |
| 1.11c | [类型断言、type switch 与动态可比较性](1-language/1.11c-%E7%B1%BB%E5%9E%8B%E6%96%AD%E8%A8%80%E3%80%81type-switch-%E4%B8%8E%E5%8A%A8%E6%80%81%E5%8F%AF%E6%AF%94%E8%BE%83%E6%80%A7.md) | 必修 | 45 分钟 |
| 1.12a | [defer 的注册、参数求值与返回顺序](1-language/1.12a-defer-%E7%9A%84%E6%B3%A8%E5%86%8C%E3%80%81%E5%8F%82%E6%95%B0%E6%B1%82%E5%80%BC%E4%B8%8E%E8%BF%94%E5%9B%9E%E9%A1%BA%E5%BA%8F.md) | 必修 | 45 分钟 |
| 1.12b | [panic 展开、recover 条件与 goroutine 边界](1-language/1.12b-panic-%E5%B1%95%E5%BC%80%E3%80%81recover-%E6%9D%A1%E4%BB%B6%E4%B8%8E-goroutine-%E8%BE%B9%E7%95%8C.md) | 必修 | 45 分钟 |
| 1.13a | [error、哨兵错误与自定义错误类型](1-language/1.13a-error%E3%80%81%E5%93%A8%E5%85%B5%E9%94%99%E8%AF%AF%E4%B8%8E%E8%87%AA%E5%AE%9A%E4%B9%89%E9%94%99%E8%AF%AF%E7%B1%BB%E5%9E%8B.md) | 必修 | 45 分钟 |
| 1.13b | [包装、Is、As、Join 与文件错误链](1-language/1.13b-%E5%8C%85%E8%A3%85%E3%80%81Is%E3%80%81As%E3%80%81Join-%E4%B8%8E%E6%96%87%E4%BB%B6%E9%94%99%E8%AF%AF%E9%93%BE.md) | 必修 | 45 分钟 |
| 1.12c | [循环中的文件关闭责任与关闭错误](1-language/1.12c-%E5%BE%AA%E7%8E%AF%E4%B8%AD%E7%9A%84%E6%96%87%E4%BB%B6%E5%85%B3%E9%97%AD%E8%B4%A3%E4%BB%BB%E4%B8%8E%E5%85%B3%E9%97%AD%E9%94%99%E8%AF%AF.md) | 必修 | 60 分钟 |
| 1.14a | [类型参数、约束、底层类型集合与推断](1-language/1.14a-%E7%B1%BB%E5%9E%8B%E5%8F%82%E6%95%B0%E3%80%81%E7%BA%A6%E6%9D%9F%E3%80%81%E5%BA%95%E5%B1%82%E7%B1%BB%E5%9E%8B%E9%9B%86%E5%90%88%E4%B8%8E%E6%8E%A8%E6%96%AD.md) | 必修 | 45 分钟 |
| 1.8d | [迭代函数、iter 与提前停止契约](1-language/1.8d-%E8%BF%AD%E4%BB%A3%E5%87%BD%E6%95%B0%E3%80%81iter-%E4%B8%8E%E6%8F%90%E5%89%8D%E5%81%9C%E6%AD%A2%E5%A5%91%E7%BA%A6.md) | 进阶 | 60 分钟 |
| 1.14b | [泛型去重与栈：类型安全不替代所有权](1-language/1.14b-%E6%B3%9B%E5%9E%8B%E5%8E%BB%E9%87%8D%E4%B8%8E%E6%A0%88%EF%BC%9A%E7%B1%BB%E5%9E%8B%E5%AE%89%E5%85%A8%E4%B8%8D%E6%9B%BF%E4%BB%A3%E6%89%80%E6%9C%89%E6%9D%83.md) | 必修 | 45 分钟 |
| 1.14c | [comparable、类型集合与约束边界](1-language/1.14c-comparable%E3%80%81%E7%B1%BB%E5%9E%8B%E9%9B%86%E5%90%88%E4%B8%8E%E7%BA%A6%E6%9D%9F%E8%BE%B9%E7%95%8C.md) | 进阶 | 60 分钟 |
| 1.14d | [泛型方法、泛型别名与抽象选择](1-language/1.14d-%E6%B3%9B%E5%9E%8B%E6%96%B9%E6%B3%95%E3%80%81%E6%B3%9B%E5%9E%8B%E5%88%AB%E5%90%8D%E4%B8%8E%E6%8A%BD%E8%B1%A1%E9%80%89%E6%8B%A9.md) | 进阶 | 60 分钟 |
| 1.capstone | [阶段验收：数据转换与校验包](1-language/1.capstone-%E9%98%B6%E6%AE%B5%E9%AA%8C%E6%94%B6%EF%BC%9A%E6%95%B0%E6%8D%AE%E8%BD%AC%E6%8D%A2%E4%B8%8E%E6%A0%A1%E9%AA%8C%E5%8C%85.md) | 必修 | 150 分钟 |

## 2 测试与程序组织（10 篇）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| 2.1a | [表驱动测试与子测试：让失败定位到一个输入](2-testing/2.1a-%E8%A1%A8%E9%A9%B1%E5%8A%A8%E6%B5%8B%E8%AF%95%E4%B8%8E%E5%AD%90%E6%B5%8B%E8%AF%95%EF%BC%9A%E8%AE%A9%E5%A4%B1%E8%B4%A5%E5%AE%9A%E4%BD%8D%E5%88%B0%E4%B8%80%E4%B8%AA%E8%BE%93%E5%85%A5.md) | 必修 | 60 分钟 |
| 2.1b | [测试辅助函数与清理：把资源生命周期写进测试](2-testing/2.1b-%E6%B5%8B%E8%AF%95%E8%BE%85%E5%8A%A9%E5%87%BD%E6%95%B0%E4%B8%8E%E6%B8%85%E7%90%86%EF%BC%9A%E6%8A%8A%E8%B5%84%E6%BA%90%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F%E5%86%99%E8%BF%9B%E6%B5%8B%E8%AF%95.md) | 必修 | 60 分钟 |
| 2.2a | [隔离全局状态、环境变量、文件与时间](2-testing/2.2a-%E9%9A%94%E7%A6%BB%E5%85%A8%E5%B1%80%E7%8A%B6%E6%80%81%E3%80%81%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F%E3%80%81%E6%96%87%E4%BB%B6%E4%B8%8E%E6%97%B6%E9%97%B4.md) | 必修 | 60 分钟 |
| 2.2b | [平行测试：隔离状态，再考虑加速](2-testing/2.2b-%E5%B9%B3%E8%A1%8C%E6%B5%8B%E8%AF%95%EF%BC%9A%E9%9A%94%E7%A6%BB%E7%8A%B6%E6%80%81%EF%BC%8C%E5%86%8D%E8%80%83%E8%99%91%E5%8A%A0%E9%80%9F.md) | 必修 | 60 分钟 |
| 2.3a | [构造函数注入与 fake：不访问网络也能验证业务](2-testing/2.3a-%E6%9E%84%E9%80%A0%E5%87%BD%E6%95%B0%E6%B3%A8%E5%85%A5%E4%B8%8E-fake%EF%BC%9A%E4%B8%8D%E8%AE%BF%E9%97%AE%E7%BD%91%E7%BB%9C%E4%B9%9F%E8%83%BD%E9%AA%8C%E8%AF%81%E4%B8%9A%E5%8A%A1.md) | 必修 | 60 分钟 |
| 2.3b | [mock 与行为断言：只锁定真正的协议](2-testing/2.3b-mock-%E4%B8%8E%E8%A1%8C%E4%B8%BA%E6%96%AD%E8%A8%80%EF%BC%9A%E5%8F%AA%E9%94%81%E5%AE%9A%E7%9C%9F%E6%AD%A3%E7%9A%84%E5%8D%8F%E8%AE%AE.md) | 必修 | 60 分钟 |
| 2.4a | [包边界与 internal：按职责组织可测试程序](2-testing/2.4a-%E5%8C%85%E8%BE%B9%E7%95%8C%E4%B8%8E-internal%EF%BC%9A%E6%8C%89%E8%81%8C%E8%B4%A3%E7%BB%84%E7%BB%87%E5%8F%AF%E6%B5%8B%E8%AF%95%E7%A8%8B%E5%BA%8F.md) | 必修 | 60 分钟 |
| 2.5a | [性质测试：先找不变量，再扩大输入](2-testing/2.5a-%E6%80%A7%E8%B4%A8%E6%B5%8B%E8%AF%95%EF%BC%9A%E5%85%88%E6%89%BE%E4%B8%8D%E5%8F%98%E9%87%8F%EF%BC%8C%E5%86%8D%E6%89%A9%E5%A4%A7%E8%BE%93%E5%85%A5.md) | 必修 | 60 分钟 |
| 2.5b | [Fuzz：让工具寻找输入，把反例留下来](2-testing/2.5b-Fuzz%EF%BC%9A%E8%AE%A9%E5%B7%A5%E5%85%B7%E5%AF%BB%E6%89%BE%E8%BE%93%E5%85%A5%EF%BC%8C%E6%8A%8A%E5%8F%8D%E4%BE%8B%E7%95%99%E4%B8%8B%E6%9D%A5.md) | 必修 | 60 分钟 |
| 2.capstone | [阶段验收：为数据转换包建立可靠测试集](2-testing/2.capstone-%E9%98%B6%E6%AE%B5%E9%AA%8C%E6%94%B6%EF%BC%9A%E4%B8%BA%E6%95%B0%E6%8D%AE%E8%BD%AC%E6%8D%A2%E5%8C%85%E5%BB%BA%E7%AB%8B%E5%8F%AF%E9%9D%A0%E6%B5%8B%E8%AF%95%E9%9B%86.md) | 必修 | 150 分钟 |

## 3 标准库与资源管理（30 篇）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| 3.1a | [文本分解与数值转换：错误要定位到行和字段](3-stdlib/3.1a-%E6%96%87%E6%9C%AC%E5%88%86%E8%A7%A3%E4%B8%8E%E6%95%B0%E5%80%BC%E8%BD%AC%E6%8D%A2%EF%BC%9A%E9%94%99%E8%AF%AF%E8%A6%81%E5%AE%9A%E4%BD%8D%E5%88%B0%E8%A1%8C%E5%92%8C%E5%AD%97%E6%AE%B5.md) | 必修 | 60 分钟 |
| 3.1b | [正则表达式：识别局部模式，不替代格式解析器](3-stdlib/3.1b-%E6%AD%A3%E5%88%99%E8%A1%A8%E8%BE%BE%E5%BC%8F%EF%BC%9A%E8%AF%86%E5%88%AB%E5%B1%80%E9%83%A8%E6%A8%A1%E5%BC%8F%EF%BC%8C%E4%B8%8D%E6%9B%BF%E4%BB%A3%E6%A0%BC%E5%BC%8F%E8%A7%A3%E6%9E%90%E5%99%A8.md) | 必修 | 60 分钟 |
| 3.2a | [排序与比较：稳定性和比较契约比函数名更重要](3-stdlib/3.2a-%E6%8E%92%E5%BA%8F%E4%B8%8E%E6%AF%94%E8%BE%83%EF%BC%9A%E7%A8%B3%E5%AE%9A%E6%80%A7%E5%92%8C%E6%AF%94%E8%BE%83%E5%A5%91%E7%BA%A6%E6%AF%94%E5%87%BD%E6%95%B0%E5%90%8D%E6%9B%B4%E9%87%8D%E8%A6%81.md) | 必修 | 60 分钟 |
| 3.2b | [集合克隆与迭代：复制容器不等于复制对象](3-stdlib/3.2b-%E9%9B%86%E5%90%88%E5%85%8B%E9%9A%86%E4%B8%8E%E8%BF%AD%E4%BB%A3%EF%BC%9A%E5%A4%8D%E5%88%B6%E5%AE%B9%E5%99%A8%E4%B8%8D%E7%AD%89%E4%BA%8E%E5%A4%8D%E5%88%B6%E5%AF%B9%E8%B1%A1.md) | 必修 | 60 分钟 |
| 3.3a | [Reader 契约：先消费 n 个字节，再处理错误](3-stdlib/3.3a-Reader-%E5%A5%91%E7%BA%A6%EF%BC%9A%E5%85%88%E6%B6%88%E8%B4%B9-n-%E4%B8%AA%E5%AD%97%E8%8A%82%EF%BC%8C%E5%86%8D%E5%A4%84%E7%90%86%E9%94%99%E8%AF%AF.md) | 必修 | 60 分钟 |
| 3.3b | [Writer、Copy 与定长读取：把部分成功纳入契约](3-stdlib/3.3b-Writer%E3%80%81Copy-%E4%B8%8E%E5%AE%9A%E9%95%BF%E8%AF%BB%E5%8F%96%EF%BC%9A%E6%8A%8A%E9%83%A8%E5%88%86%E6%88%90%E5%8A%9F%E7%BA%B3%E5%85%A5%E5%A5%91%E7%BA%A6.md) | 必修 | 60 分钟 |
| 3.3c | [io.Pipe：用阻塞连接生产者与消费者](3-stdlib/3.3c-io.Pipe%EF%BC%9A%E7%94%A8%E9%98%BB%E5%A1%9E%E8%BF%9E%E6%8E%A5%E7%94%9F%E4%BA%A7%E8%80%85%E4%B8%8E%E6%B6%88%E8%B4%B9%E8%80%85.md) | 必修 | 60 分钟 |
| 3.4a | [Scanner 与超长记录：扫描结束不等于成功](3-stdlib/3.4a-Scanner-%E4%B8%8E%E8%B6%85%E9%95%BF%E8%AE%B0%E5%BD%95%EF%BC%9A%E6%89%AB%E6%8F%8F%E7%BB%93%E6%9D%9F%E4%B8%8D%E7%AD%89%E4%BA%8E%E6%88%90%E5%8A%9F.md) | 必修 | 60 分钟 |
| 3.4b | [缓冲 Reader 与 Writer：读预取、写延迟和 Flush](3-stdlib/3.4b-%E7%BC%93%E5%86%B2-Reader-%E4%B8%8E-Writer%EF%BC%9A%E8%AF%BB%E9%A2%84%E5%8F%96%E3%80%81%E5%86%99%E5%BB%B6%E8%BF%9F%E5%92%8C-Flush.md) | 必修 | 60 分钟 |
| 3.5a | [文件打开与关闭：权限、标志和失败路径](3-stdlib/3.5a-%E6%96%87%E4%BB%B6%E6%89%93%E5%BC%80%E4%B8%8E%E5%85%B3%E9%97%AD%EF%BC%9A%E6%9D%83%E9%99%90%E3%80%81%E6%A0%87%E5%BF%97%E5%92%8C%E5%A4%B1%E8%B4%A5%E8%B7%AF%E5%BE%84.md) | 必修 | 60 分钟 |
| 3.5b | [路径与 io/fs：区分操作系统路径和虚拟文件名](3-stdlib/3.5b-%E8%B7%AF%E5%BE%84%E4%B8%8E-iofs%EF%BC%9A%E5%8C%BA%E5%88%86%E6%93%8D%E4%BD%9C%E7%B3%BB%E7%BB%9F%E8%B7%AF%E5%BE%84%E5%92%8C%E8%99%9A%E6%8B%9F%E6%96%87%E4%BB%B6%E5%90%8D.md) | 必修 | 60 分钟 |
| 3.6a | [JSON v1 的数据语义：缺失、null、零值与大整数](3-stdlib/3.6a-JSON-v1-%E7%9A%84%E6%95%B0%E6%8D%AE%E8%AF%AD%E4%B9%89%EF%BC%9A%E7%BC%BA%E5%A4%B1%E3%80%81null%E3%80%81%E9%9B%B6%E5%80%BC%E4%B8%8E%E5%A4%A7%E6%95%B4%E6%95%B0.md) | 必修 | 60 分钟 |
| 3.6b | [严格 JSON 配置：未知字段与多余顶层值](3-stdlib/3.6b-%E4%B8%A5%E6%A0%BC-JSON-%E9%85%8D%E7%BD%AE%EF%BC%9A%E6%9C%AA%E7%9F%A5%E5%AD%97%E6%AE%B5%E4%B8%8E%E5%A4%9A%E4%BD%99%E9%A1%B6%E5%B1%82%E5%80%BC.md) | 必修 | 60 分钟 |
| 3.6c | [自定义 JSON 与流式解码：类型契约和记录边界](3-stdlib/3.6c-%E8%87%AA%E5%AE%9A%E4%B9%89-JSON-%E4%B8%8E%E6%B5%81%E5%BC%8F%E8%A7%A3%E7%A0%81%EF%BC%9A%E7%B1%BB%E5%9E%8B%E5%A5%91%E7%BA%A6%E5%92%8C%E8%AE%B0%E5%BD%95%E8%BE%B9%E7%95%8C.md) | 必修 | 60 分钟 |
| 3.6d | [CSV 到 JSON：按记录流式转换，不按逗号拆行](3-stdlib/3.6d-CSV-%E5%88%B0-JSON%EF%BC%9A%E6%8C%89%E8%AE%B0%E5%BD%95%E6%B5%81%E5%BC%8F%E8%BD%AC%E6%8D%A2%EF%BC%8C%E4%B8%8D%E6%8C%89%E9%80%97%E5%8F%B7%E6%8B%86%E8%A1%8C.md) | 必修 | 60 分钟 |
| 3.6e | [XML 结构与 token：元素、属性和命名空间](3-stdlib/3.6e-XML-%E7%BB%93%E6%9E%84%E4%B8%8E-token%EF%BC%9A%E5%85%83%E7%B4%A0%E3%80%81%E5%B1%9E%E6%80%A7%E5%92%8C%E5%91%BD%E5%90%8D%E7%A9%BA%E9%97%B4.md) | 选修 | 60 分钟 |
| 3.6f | [binary 编码：字节序、长度与截断](3-stdlib/3.6f-binary-%E7%BC%96%E7%A0%81%EF%BC%9A%E5%AD%97%E8%8A%82%E5%BA%8F%E3%80%81%E9%95%BF%E5%BA%A6%E4%B8%8E%E6%88%AA%E6%96%AD.md) | 选修 | 60 分钟 |
| 3.6g | [Go 1.27 JSON v2：按行为清单迁移](3-stdlib/3.6g-Go-1.27-JSON-v2%EF%BC%9A%E6%8C%89%E8%A1%8C%E4%B8%BA%E6%B8%85%E5%8D%95%E8%BF%81%E7%A7%BB.md) | 进阶 | 90 分钟 |
| 3.7a | [时间表示与时区：区分时刻、时长和日历规则](3-stdlib/3.7a-%E6%97%B6%E9%97%B4%E8%A1%A8%E7%A4%BA%E4%B8%8E%E6%97%B6%E5%8C%BA%EF%BC%9A%E5%8C%BA%E5%88%86%E6%97%B6%E5%88%BB%E3%80%81%E6%97%B6%E9%95%BF%E5%92%8C%E6%97%A5%E5%8E%86%E8%A7%84%E5%88%99.md) | 必修 | 60 分钟 |
| 3.7b | [Timer 与 Ticker：停止计时和停止任务是两件事](3-stdlib/3.7b-Timer-%E4%B8%8E-Ticker%EF%BC%9A%E5%81%9C%E6%AD%A2%E8%AE%A1%E6%97%B6%E5%92%8C%E5%81%9C%E6%AD%A2%E4%BB%BB%E5%8A%A1%E6%98%AF%E4%B8%A4%E4%BB%B6%E4%BA%8B.md) | 必修 | 90 分钟 |
| 3.8a | [slog 结构化日志：字段契约、级别与 Handler](3-stdlib/3.8a-slog-%E7%BB%93%E6%9E%84%E5%8C%96%E6%97%A5%E5%BF%97%EF%BC%9A%E5%AD%97%E6%AE%B5%E5%A5%91%E7%BA%A6%E3%80%81%E7%BA%A7%E5%88%AB%E4%B8%8E-Handler.md) | 必修 | 60 分钟 |
| 3.8b | [配置优先级：区分默认值与用户显式设置](3-stdlib/3.8b-%E9%85%8D%E7%BD%AE%E4%BC%98%E5%85%88%E7%BA%A7%EF%BC%9A%E5%8C%BA%E5%88%86%E9%BB%98%E8%AE%A4%E5%80%BC%E4%B8%8E%E7%94%A8%E6%88%B7%E6%98%BE%E5%BC%8F%E8%AE%BE%E7%BD%AE.md) | 必修 | 60 分钟 |
| 3.9a | [流式哈希：摘要、文件完整性与认证边界](3-stdlib/3.9a-%E6%B5%81%E5%BC%8F%E5%93%88%E5%B8%8C%EF%BC%9A%E6%91%98%E8%A6%81%E3%80%81%E6%96%87%E4%BB%B6%E5%AE%8C%E6%95%B4%E6%80%A7%E4%B8%8E%E8%AE%A4%E8%AF%81%E8%BE%B9%E7%95%8C.md) | 必修 | 60 分钟 |
| 3.9b | [随机数：可复现模拟与安全随机分开选择](3-stdlib/3.9b-%E9%9A%8F%E6%9C%BA%E6%95%B0%EF%BC%9A%E5%8F%AF%E5%A4%8D%E7%8E%B0%E6%A8%A1%E6%8B%9F%E4%B8%8E%E5%AE%89%E5%85%A8%E9%9A%8F%E6%9C%BA%E5%88%86%E5%BC%80%E9%80%89%E6%8B%A9.md) | 必修 | 60 分钟 |
| 3.10a | [子进程执行：参数、退出状态和取消](3-stdlib/3.10a-%E5%AD%90%E8%BF%9B%E7%A8%8B%E6%89%A7%E8%A1%8C%EF%BC%9A%E5%8F%82%E6%95%B0%E3%80%81%E9%80%80%E5%87%BA%E7%8A%B6%E6%80%81%E5%92%8C%E5%8F%96%E6%B6%88.md) | 必修 | 60 分钟 |
| 3.10b | [系统信号：将退出请求变成可等待的取消](3-stdlib/3.10b-%E7%B3%BB%E7%BB%9F%E4%BF%A1%E5%8F%B7%EF%BC%9A%E5%B0%86%E9%80%80%E5%87%BA%E8%AF%B7%E6%B1%82%E5%8F%98%E6%88%90%E5%8F%AF%E7%AD%89%E5%BE%85%E7%9A%84%E5%8F%96%E6%B6%88.md) | 必修 | 60 分钟 |
| 3.10c | [embed：把帮助与静态资源固定在构建产物里](3-stdlib/3.10c-embed%EF%BC%9A%E6%8A%8A%E5%B8%AE%E5%8A%A9%E4%B8%8E%E9%9D%99%E6%80%81%E8%B5%84%E6%BA%90%E5%9B%BA%E5%AE%9A%E5%9C%A8%E6%9E%84%E5%BB%BA%E4%BA%A7%E7%89%A9%E9%87%8C.md) | 必修 | 60 分钟 |
| 3.10d | [模板渲染：文本与 HTML 使用不同转义边界](3-stdlib/3.10d-%E6%A8%A1%E6%9D%BF%E6%B8%B2%E6%9F%93%EF%BC%9A%E6%96%87%E6%9C%AC%E4%B8%8E-HTML-%E4%BD%BF%E7%94%A8%E4%B8%8D%E5%90%8C%E8%BD%AC%E4%B9%89%E8%BE%B9%E7%95%8C.md) | 选修 | 60 分钟 |
| 3.10e | [压缩流：关闭写端、验证尾部并限制解压量](3-stdlib/3.10e-%E5%8E%8B%E7%BC%A9%E6%B5%81%EF%BC%9A%E5%85%B3%E9%97%AD%E5%86%99%E7%AB%AF%E3%80%81%E9%AA%8C%E8%AF%81%E5%B0%BE%E9%83%A8%E5%B9%B6%E9%99%90%E5%88%B6%E8%A7%A3%E5%8E%8B%E9%87%8F.md) | 选修 | 60 分钟 |
| 3.capstone | [阶段验收：流式文件分析 CLI](3-stdlib/3.capstone-%E9%98%B6%E6%AE%B5%E9%AA%8C%E6%94%B6%EF%BC%9A%E6%B5%81%E5%BC%8F%E6%96%87%E4%BB%B6%E5%88%86%E6%9E%90-CLI.md) | 必修 | 180 分钟 |

## 4 并发正确性（31 篇）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| 4.1a | [区分并发、并行、阻塞与交错执行](4-concurrency/4.1a-%E5%8C%BA%E5%88%86%E5%B9%B6%E5%8F%91%E3%80%81%E5%B9%B6%E8%A1%8C%E3%80%81%E9%98%BB%E5%A1%9E%E4%B8%8E%E4%BA%A4%E9%94%99%E6%89%A7%E8%A1%8C.md) | 必修 | 60 分钟 |
| 4.1b | [区分数据竞争与业务逻辑竞态](4-concurrency/4.1b-%E5%8C%BA%E5%88%86%E6%95%B0%E6%8D%AE%E7%AB%9E%E4%BA%89%E4%B8%8E%E4%B8%9A%E5%8A%A1%E9%80%BB%E8%BE%91%E7%AB%9E%E6%80%81.md) | 必修 | 60 分钟 |
| 4.2a | [管理 goroutine 启动、参数与退出责任](4-concurrency/4.2a-%E7%AE%A1%E7%90%86-goroutine-%E5%90%AF%E5%8A%A8%E3%80%81%E5%8F%82%E6%95%B0%E4%B8%8E%E9%80%80%E5%87%BA%E8%B4%A3%E4%BB%BB.md) | 必修 | 60 分钟 |
| 4.3a | [用 happens-before 证明安全发布](4-concurrency/4.3a-%E7%94%A8-happens-before-%E8%AF%81%E6%98%8E%E5%AE%89%E5%85%A8%E5%8F%91%E5%B8%83.md) | 必修 | 60 分钟 |
| 4.4a | [推导 channel 的阻塞与方向规则](4-concurrency/4.4a-%E6%8E%A8%E5%AF%BC-channel-%E7%9A%84%E9%98%BB%E5%A1%9E%E4%B8%8E%E6%96%B9%E5%90%91%E8%A7%84%E5%88%99.md) | 必修 | 60 分钟 |
| 4.4b | [确定 channel 关闭权与共享数据所有权](4-concurrency/4.4b-%E7%A1%AE%E5%AE%9A-channel-%E5%85%B3%E9%97%AD%E6%9D%83%E4%B8%8E%E5%85%B1%E4%BA%AB%E6%95%B0%E6%8D%AE%E6%89%80%E6%9C%89%E6%9D%83.md) | 必修 | 60 分钟 |
| 4.5a | [使用 select，避免默认分支和关闭通道忙循环](4-concurrency/4.5a-%E4%BD%BF%E7%94%A8-select%EF%BC%8C%E9%81%BF%E5%85%8D%E9%BB%98%E8%AE%A4%E5%88%86%E6%94%AF%E5%92%8C%E5%85%B3%E9%97%AD%E9%80%9A%E9%81%93%E5%BF%99%E5%BE%AA%E7%8E%AF.md) | 必修 | 60 分钟 |
| 4.5b | [理解取消与发送同时就绪的边界](4-concurrency/4.5b-%E7%90%86%E8%A7%A3%E5%8F%96%E6%B6%88%E4%B8%8E%E5%8F%91%E9%80%81%E5%90%8C%E6%97%B6%E5%B0%B1%E7%BB%AA%E7%9A%84%E8%BE%B9%E7%95%8C.md) | 必修 | 60 分钟 |
| 4.6a | [用 Mutex 保护完整不变量并避免死锁](4-concurrency/4.6a-%E7%94%A8-Mutex-%E4%BF%9D%E6%8A%A4%E5%AE%8C%E6%95%B4%E4%B8%8D%E5%8F%98%E9%87%8F%E5%B9%B6%E9%81%BF%E5%85%8D%E6%AD%BB%E9%94%81.md) | 必修 | 60 分钟 |
| 4.6b | [判断 RWMutex 是否适合读多写少场景](4-concurrency/4.6b-%E5%88%A4%E6%96%AD-RWMutex-%E6%98%AF%E5%90%A6%E9%80%82%E5%90%88%E8%AF%BB%E5%A4%9A%E5%86%99%E5%B0%91%E5%9C%BA%E6%99%AF.md) | 必修 | 60 分钟 |
| 4.7a | [用 WaitGroup 等待完成并遵守复用边界](4-concurrency/4.7a-%E7%94%A8-WaitGroup-%E7%AD%89%E5%BE%85%E5%AE%8C%E6%88%90%E5%B9%B6%E9%81%B5%E5%AE%88%E5%A4%8D%E7%94%A8%E8%BE%B9%E7%95%8C.md) | 必修 | 60 分钟 |
| 4.7b | [使用 Once 并明确初始化失败策略](4-concurrency/4.7b-%E4%BD%BF%E7%94%A8-Once-%E5%B9%B6%E6%98%8E%E7%A1%AE%E5%88%9D%E5%A7%8B%E5%8C%96%E5%A4%B1%E8%B4%A5%E7%AD%96%E7%95%A5.md) | 必修 | 60 分钟 |
| 4.7c | [用 Cond 等待条件并防止丢失业务状态](4-concurrency/4.7c-%E7%94%A8-Cond-%E7%AD%89%E5%BE%85%E6%9D%A1%E4%BB%B6%E5%B9%B6%E9%98%B2%E6%AD%A2%E4%B8%A2%E5%A4%B1%E4%B8%9A%E5%8A%A1%E7%8A%B6%E6%80%81.md) | 进阶 | 60 分钟 |
| 4.8a | [选择原子计数、Load/Store 与 CAS](4-concurrency/4.8a-%E9%80%89%E6%8B%A9%E5%8E%9F%E5%AD%90%E8%AE%A1%E6%95%B0%E3%80%81LoadStore-%E4%B8%8E-CAS.md) | 必修 | 60 分钟 |
| 4.8b | [保护多字段不变量与发布不可变快照](4-concurrency/4.8b-%E4%BF%9D%E6%8A%A4%E5%A4%9A%E5%AD%97%E6%AE%B5%E4%B8%8D%E5%8F%98%E9%87%8F%E4%B8%8E%E5%8F%91%E5%B8%83%E4%B8%8D%E5%8F%AF%E5%8F%98%E5%BF%AB%E7%85%A7.md) | 必修 | 60 分钟 |
| 4.9a | [区分 context 取消请求与任务退出完成](4-concurrency/4.9a-%E5%8C%BA%E5%88%86-context-%E5%8F%96%E6%B6%88%E8%AF%B7%E6%B1%82%E4%B8%8E%E4%BB%BB%E5%8A%A1%E9%80%80%E5%87%BA%E5%AE%8C%E6%88%90.md) | 必修 | 60 分钟 |
| 4.9b | [传递 deadline、timeout 与取消原因](4-concurrency/4.9b-%E4%BC%A0%E9%80%92-deadline%E3%80%81timeout-%E4%B8%8E%E5%8F%96%E6%B6%88%E5%8E%9F%E5%9B%A0.md) | 必修 | 60 分钟 |
| 4.9c | [只用 context 传递请求范围数据](4-concurrency/4.9c-%E5%8F%AA%E7%94%A8-context-%E4%BC%A0%E9%80%92%E8%AF%B7%E6%B1%82%E8%8C%83%E5%9B%B4%E6%95%B0%E6%8D%AE.md) | 必修 | 60 分钟 |
| 4.10a | [用固定 worker 数量限制在途工作](4-concurrency/4.10a-%E7%94%A8%E5%9B%BA%E5%AE%9A-worker-%E6%95%B0%E9%87%8F%E9%99%90%E5%88%B6%E5%9C%A8%E9%80%94%E5%B7%A5%E4%BD%9C.md) | 必修 | 60 分钟 |
| 4.10b | [明确队列满时的背压与结果顺序](4-concurrency/4.10b-%E6%98%8E%E7%A1%AE%E9%98%9F%E5%88%97%E6%BB%A1%E6%97%B6%E7%9A%84%E8%83%8C%E5%8E%8B%E4%B8%8E%E7%BB%93%E6%9E%9C%E9%A1%BA%E5%BA%8F.md) | 必修 | 60 分钟 |
| 4.11a | [构建可提前结束的 pipeline](4-concurrency/4.11a-%E6%9E%84%E5%BB%BA%E5%8F%AF%E6%8F%90%E5%89%8D%E7%BB%93%E6%9D%9F%E7%9A%84-pipeline.md) | 必修 | 60 分钟 |
| 4.11b | [汇合 fan-in 与分发 fan-out](4-concurrency/4.11b-%E6%B1%87%E5%90%88-fan-in-%E4%B8%8E%E5%88%86%E5%8F%91-fan-out.md) | 必修 | 60 分钟 |
| 4.12a | [用 errgroup 统一等待、错误与取消](4-concurrency/4.12a-%E7%94%A8-errgroup-%E7%BB%9F%E4%B8%80%E7%AD%89%E5%BE%85%E3%80%81%E9%94%99%E8%AF%AF%E4%B8%8E%E5%8F%96%E6%B6%88.md) | 必修 | 60 分钟 |
| 4.12b | [用 singleflight 合并同键进行中的计算](4-concurrency/4.12b-%E7%94%A8-singleflight-%E5%90%88%E5%B9%B6%E5%90%8C%E9%94%AE%E8%BF%9B%E8%A1%8C%E4%B8%AD%E7%9A%84%E8%AE%A1%E7%AE%97.md) | 必修 | 60 分钟 |
| 4.12c | [用 semaphore 控制加权资源占用](4-concurrency/4.12c-%E7%94%A8-semaphore-%E6%8E%A7%E5%88%B6%E5%8A%A0%E6%9D%83%E8%B5%84%E6%BA%90%E5%8D%A0%E7%94%A8.md) | 必修 | 60 分钟 |
| 4.12d | [用 rate 控制速率并区分并发限制](4-concurrency/4.12d-%E7%94%A8-rate-%E6%8E%A7%E5%88%B6%E9%80%9F%E7%8E%87%E5%B9%B6%E5%8C%BA%E5%88%86%E5%B9%B6%E5%8F%91%E9%99%90%E5%88%B6.md) | 必修 | 60 分钟 |
| 4.13a | [使用 Pool 复用临时对象并测量分配](4-concurrency/4.13a-%E4%BD%BF%E7%94%A8-Pool-%E5%A4%8D%E7%94%A8%E4%B8%B4%E6%97%B6%E5%AF%B9%E8%B1%A1%E5%B9%B6%E6%B5%8B%E9%87%8F%E5%88%86%E9%85%8D.md) | 进阶 | 60 分钟 |
| 4.13b | [判断 sync.Map 的适用场景与复合操作](4-concurrency/4.13b-%E5%88%A4%E6%96%AD-sync.Map-%E7%9A%84%E9%80%82%E7%94%A8%E5%9C%BA%E6%99%AF%E4%B8%8E%E5%A4%8D%E5%90%88%E6%93%8D%E4%BD%9C.md) | 进阶 | 60 分钟 |
| 4.14a | [用 race 与断言诊断不同类型的并发失败](4-concurrency/4.14a-%E7%94%A8-race-%E4%B8%8E%E6%96%AD%E8%A8%80%E8%AF%8A%E6%96%AD%E4%B8%8D%E5%90%8C%E7%B1%BB%E5%9E%8B%E7%9A%84%E5%B9%B6%E5%8F%91%E5%A4%B1%E8%B4%A5.md) | 必修 | 60 分钟 |
| 4.14b | [结合 goroutine dump、阻塞分析与 trace 定位等待](4-concurrency/4.14b-%E7%BB%93%E5%90%88-goroutine-dump%E3%80%81%E9%98%BB%E5%A1%9E%E5%88%86%E6%9E%90%E4%B8%8E-trace-%E5%AE%9A%E4%BD%8D%E7%AD%89%E5%BE%85.md) | 必修 | 60 分钟 |
| 4.capstone | [可取消的有界文件哈希计算器](4-concurrency/4.capstone-%E5%8F%AF%E5%8F%96%E6%B6%88%E7%9A%84%E6%9C%89%E7%95%8C%E6%96%87%E4%BB%B6%E5%93%88%E5%B8%8C%E8%AE%A1%E7%AE%97%E5%99%A8.md) | 必修 | 240 分钟 |

## 5 HTTP 网络与数据库（20 篇）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| 5.1a | [用 Handler 与 ServeMux 建立方法和路径契约](5-http-db/5.1a-%E7%94%A8-Handler-%E4%B8%8E-ServeMux-%E5%BB%BA%E7%AB%8B%E6%96%B9%E6%B3%95%E5%92%8C%E8%B7%AF%E5%BE%84%E5%A5%91%E7%BA%A6.md) | 必修 | 60 分钟 |
| 5.1b | [正确写入 Header、状态码与响应 Body](5-http-db/5.1b-%E6%AD%A3%E7%A1%AE%E5%86%99%E5%85%A5-Header%E3%80%81%E7%8A%B6%E6%80%81%E7%A0%81%E4%B8%8E%E5%93%8D%E5%BA%94-Body.md) | 必修 | 60 分钟 |
| 5.2a | [设计中间件进入、退出与恢复顺序](5-http-db/5.2a-%E8%AE%BE%E8%AE%A1%E4%B8%AD%E9%97%B4%E4%BB%B6%E8%BF%9B%E5%85%A5%E3%80%81%E9%80%80%E5%87%BA%E4%B8%8E%E6%81%A2%E5%A4%8D%E9%A1%BA%E5%BA%8F.md) | 必修 | 60 分钟 |
| 5.2b | [包装 ResponseWriter 时保留必要接口能力](5-http-db/5.2b-%E5%8C%85%E8%A3%85-ResponseWriter-%E6%97%B6%E4%BF%9D%E7%95%99%E5%BF%85%E8%A6%81%E6%8E%A5%E5%8F%A3%E8%83%BD%E5%8A%9B.md) | 必修 | 60 分钟 |
| 5.3a | [在请求入口限制输入并统一错误响应](5-http-db/5.3a-%E5%9C%A8%E8%AF%B7%E6%B1%82%E5%85%A5%E5%8F%A3%E9%99%90%E5%88%B6%E8%BE%93%E5%85%A5%E5%B9%B6%E7%BB%9F%E4%B8%80%E9%94%99%E8%AF%AF%E5%93%8D%E5%BA%94.md) | 必修 | 60 分钟 |
| 5.3b | [严格解码单个 JSON 请求并处理 null 与未知字段](5-http-db/5.3b-%E4%B8%A5%E6%A0%BC%E8%A7%A3%E7%A0%81%E5%8D%95%E4%B8%AA-JSON-%E8%AF%B7%E6%B1%82%E5%B9%B6%E5%A4%84%E7%90%86-null-%E4%B8%8E%E6%9C%AA%E7%9F%A5%E5%AD%97%E6%AE%B5.md) | 必修 | 60 分钟 |
| 5.3c | [让请求取消传播到处理与存储](5-http-db/5.3c-%E8%AE%A9%E8%AF%B7%E6%B1%82%E5%8F%96%E6%B6%88%E4%BC%A0%E6%92%AD%E5%88%B0%E5%A4%84%E7%90%86%E4%B8%8E%E5%AD%98%E5%82%A8.md) | 必修 | 60 分钟 |
| 5.4a | [复用 HTTP Client 与 Transport 并设置超时](5-http-db/5.4a-%E5%A4%8D%E7%94%A8-HTTP-Client-%E4%B8%8E-Transport-%E5%B9%B6%E8%AE%BE%E7%BD%AE%E8%B6%85%E6%97%B6.md) | 必修 | 60 分钟 |
| 5.4b | [读取和关闭响应 Body，处理 HTTP 错误状态与断流](5-http-db/5.4b-%E8%AF%BB%E5%8F%96%E5%92%8C%E5%85%B3%E9%97%AD%E5%93%8D%E5%BA%94-Body%EF%BC%8C%E5%A4%84%E7%90%86-HTTP-%E9%94%99%E8%AF%AF%E7%8A%B6%E6%80%81%E4%B8%8E%E6%96%AD%E6%B5%81.md) | 必修 | 60 分钟 |
| 5.4c | [控制重定向并保留请求取消链](5-http-db/5.4c-%E6%8E%A7%E5%88%B6%E9%87%8D%E5%AE%9A%E5%90%91%E5%B9%B6%E4%BF%9D%E7%95%99%E8%AF%B7%E6%B1%82%E5%8F%96%E6%B6%88%E9%93%BE.md) | 必修 | 60 分钟 |
| 5.5a | [设置服务端超时并等待 Shutdown 完成](5-http-db/5.5a-%E8%AE%BE%E7%BD%AE%E6%9C%8D%E5%8A%A1%E7%AB%AF%E8%B6%85%E6%97%B6%E5%B9%B6%E7%AD%89%E5%BE%85-Shutdown-%E5%AE%8C%E6%88%90.md) | 必修 | 60 分钟 |
| 5.5b | [分层使用 httptest 构造请求与测试服务](5-http-db/5.5b-%E5%88%86%E5%B1%82%E4%BD%BF%E7%94%A8-httptest-%E6%9E%84%E9%80%A0%E8%AF%B7%E6%B1%82%E4%B8%8E%E6%B5%8B%E8%AF%95%E6%9C%8D%E5%8A%A1.md) | 必修 | 60 分钟 |
| 5.6a | [使用 net.Conn 与 deadline 管理字节流连接](5-http-db/5.6a-%E4%BD%BF%E7%94%A8-net.Conn-%E4%B8%8E-deadline-%E7%AE%A1%E7%90%86%E5%AD%97%E8%8A%82%E6%B5%81%E8%BF%9E%E6%8E%A5.md) | 进阶 | 60 分钟 |
| 5.6b | [实现有界长度前缀协议并处理部分读写](5-http-db/5.6b-%E5%AE%9E%E7%8E%B0%E6%9C%89%E7%95%8C%E9%95%BF%E5%BA%A6%E5%89%8D%E7%BC%80%E5%8D%8F%E8%AE%AE%E5%B9%B6%E5%A4%84%E7%90%86%E9%83%A8%E5%88%86%E8%AF%BB%E5%86%99.md) | 进阶 | 60 分钟 |
| 5.7a | [理解 database/sql 的驱动、DB、Conn 与连接池](5-http-db/5.7a-%E7%90%86%E8%A7%A3-databasesql-%E7%9A%84%E9%A9%B1%E5%8A%A8%E3%80%81DB%E3%80%81Conn-%E4%B8%8E%E8%BF%9E%E6%8E%A5%E6%B1%A0.md) | 必修 | 60 分钟 |
| 5.7b | [选择 Query、Exec 与 Scan，处理 NULL 和缺失行](5-http-db/5.7b-%E9%80%89%E6%8B%A9-Query%E3%80%81Exec-%E4%B8%8E-Scan%EF%BC%8C%E5%A4%84%E7%90%86-NULL-%E5%92%8C%E7%BC%BA%E5%A4%B1%E8%A1%8C.md) | 必修 | 60 分钟 |
| 5.7c | [关闭 Rows 并检查遍历结束后的错误](5-http-db/5.7c-%E5%85%B3%E9%97%AD-Rows-%E5%B9%B6%E6%A3%80%E6%9F%A5%E9%81%8D%E5%8E%86%E7%BB%93%E6%9D%9F%E5%90%8E%E7%9A%84%E9%94%99%E8%AF%AF.md) | 必修 | 60 分钟 |
| 5.8a | [用事务维护转账不变量并覆盖回滚路径](5-http-db/5.8a-%E7%94%A8%E4%BA%8B%E5%8A%A1%E7%BB%B4%E6%8A%A4%E8%BD%AC%E8%B4%A6%E4%B8%8D%E5%8F%98%E9%87%8F%E5%B9%B6%E8%A6%86%E7%9B%96%E5%9B%9E%E6%BB%9A%E8%B7%AF%E5%BE%84.md) | 必修 | 60 分钟 |
| 5.8b | [处理 Commit 失败并避免盲目重试事务](5-http-db/5.8b-%E5%A4%84%E7%90%86-Commit-%E5%A4%B1%E8%B4%A5%E5%B9%B6%E9%81%BF%E5%85%8D%E7%9B%B2%E7%9B%AE%E9%87%8D%E8%AF%95%E4%BA%8B%E5%8A%A1.md) | 必修 | 60 分钟 |
| 5.capstone | [带 SQLite 的本地任务记录服务](5-http-db/5.capstone-%E5%B8%A6-SQLite-%E7%9A%84%E6%9C%AC%E5%9C%B0%E4%BB%BB%E5%8A%A1%E8%AE%B0%E5%BD%95%E6%9C%8D%E5%8A%A1.md) | 必修 | 240 分钟 |

## 6 工具与性能诊断（14 篇）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| 6.1a | [读懂 go.mod、go.sum 与模块版本选择](6-tooling/6.1a-%E8%AF%BB%E6%87%82-go.mod%E3%80%81go.sum-%E4%B8%8E%E6%A8%A1%E5%9D%97%E7%89%88%E6%9C%AC%E9%80%89%E6%8B%A9.md) | 必修 | 60 分钟 |
| 6.1b | [用 go work、replace 和 vendor 管理开发边界](6-tooling/6.1b-%E7%94%A8-go-work%E3%80%81replace-%E5%92%8C-vendor-%E7%AE%A1%E7%90%86%E5%BC%80%E5%8F%91%E8%BE%B9%E7%95%8C.md) | 必修 | 60 分钟 |
| 6.2a | [控制构建文件、目标平台与版本信息](6-tooling/6.2a-%E6%8E%A7%E5%88%B6%E6%9E%84%E5%BB%BA%E6%96%87%E4%BB%B6%E3%80%81%E7%9B%AE%E6%A0%87%E5%B9%B3%E5%8F%B0%E4%B8%8E%E7%89%88%E6%9C%AC%E4%BF%A1%E6%81%AF.md) | 必修 | 60 分钟 |
| 6.2b | [理解 go generate 与生成代码的责任](6-tooling/6.2b-%E7%90%86%E8%A7%A3-go-generate-%E4%B8%8E%E7%94%9F%E6%88%90%E4%BB%A3%E7%A0%81%E7%9A%84%E8%B4%A3%E4%BB%BB.md) | 选修 | 60 分钟 |
| 6.3a | [分层使用 gofmt、go vet 与 golangci-lint](6-tooling/6.3a-%E5%88%86%E5%B1%82%E4%BD%BF%E7%94%A8-gofmt%E3%80%81go-vet-%E4%B8%8E-golangci-lint.md) | 必修 | 60 分钟 |
| 6.4a | [用 Delve 追踪值、调用栈与 goroutine](6-tooling/6.4a-%E7%94%A8-Delve-%E8%BF%BD%E8%B8%AA%E5%80%BC%E3%80%81%E8%B0%83%E7%94%A8%E6%A0%88%E4%B8%8E-goroutine.md) | 必修 | 60 分钟 |
| 6.5a | [解释覆盖率、测试缓存与重复执行](6-tooling/6.5a-%E8%A7%A3%E9%87%8A%E8%A6%86%E7%9B%96%E7%8E%87%E3%80%81%E6%B5%8B%E8%AF%95%E7%BC%93%E5%AD%98%E4%B8%8E%E9%87%8D%E5%A4%8D%E6%89%A7%E8%A1%8C.md) | 必修 | 60 分钟 |
| 6.5b | [组合 Fuzz、回归反例与 race 检查](6-tooling/6.5b-%E7%BB%84%E5%90%88-Fuzz%E3%80%81%E5%9B%9E%E5%BD%92%E5%8F%8D%E4%BE%8B%E4%B8%8E-race-%E6%A3%80%E6%9F%A5.md) | 必修 | 60 分钟 |
| 6.6a | [用 B.Loop 正确界定基准测试](6-tooling/6.6a-%E7%94%A8-B.Loop-%E6%AD%A3%E7%A1%AE%E7%95%8C%E5%AE%9A%E5%9F%BA%E5%87%86%E6%B5%8B%E8%AF%95.md) | 进阶 | 60 分钟 |
| 6.6b | [用多次采样与 benchstat 比较优化](6-tooling/6.6b-%E7%94%A8%E5%A4%9A%E6%AC%A1%E9%87%87%E6%A0%B7%E4%B8%8E-benchstat-%E6%AF%94%E8%BE%83%E4%BC%98%E5%8C%96.md) | 进阶 | 60 分钟 |
| 6.7a | [区分 CPU、存活内存与累计分配热点](6-tooling/6.7a-%E5%8C%BA%E5%88%86-CPU%E3%80%81%E5%AD%98%E6%B4%BB%E5%86%85%E5%AD%98%E4%B8%8E%E7%B4%AF%E8%AE%A1%E5%88%86%E9%85%8D%E7%83%AD%E7%82%B9.md) | 进阶 | 60 分钟 |
| 6.7b | [用 goroutine、block 与 mutex profile 找等待原因](6-tooling/6.7b-%E7%94%A8-goroutine%E3%80%81block-%E4%B8%8E-mutex-profile-%E6%89%BE%E7%AD%89%E5%BE%85%E5%8E%9F%E5%9B%A0.md) | 进阶 | 60 分钟 |
| 6.8a | [用 trace 解释低 CPU 下的长耗时](6-tooling/6.8a-%E7%94%A8-trace-%E8%A7%A3%E9%87%8A%E4%BD%8E-CPU-%E4%B8%8B%E7%9A%84%E9%95%BF%E8%80%97%E6%97%B6.md) | 进阶 | 60 分钟 |
| 6.capstone | [诊断三类缺陷并提交证据报告](6-tooling/6.capstone-%E8%AF%8A%E6%96%AD%E4%B8%89%E7%B1%BB%E7%BC%BA%E9%99%B7%E5%B9%B6%E6%8F%90%E4%BA%A4%E8%AF%81%E6%8D%AE%E6%8A%A5%E5%91%8A.md) | 必修 | 180 分钟 |

## 7 运行时与底层（17 篇）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| 7.1a | [用逃逸报告解释对象为何分配到堆](7-runtime/7.1a-%E7%94%A8%E9%80%83%E9%80%B8%E6%8A%A5%E5%91%8A%E8%A7%A3%E9%87%8A%E5%AF%B9%E8%B1%A1%E4%B8%BA%E4%BD%95%E5%88%86%E9%85%8D%E5%88%B0%E5%A0%86.md) | 进阶 | 60 分钟 |
| 7.1b | [区分内联、去虚拟化与优化后的代码](7-runtime/7.1b-%E5%8C%BA%E5%88%86%E5%86%85%E8%81%94%E3%80%81%E5%8E%BB%E8%99%9A%E6%8B%9F%E5%8C%96%E4%B8%8E%E4%BC%98%E5%8C%96%E5%90%8E%E7%9A%84%E4%BB%A3%E7%A0%81.md) | 进阶 | 60 分钟 |
| 7.2a | [用 G、M、P 模型理解调度与阻塞](7-runtime/7.2a-%E7%94%A8-G%E3%80%81M%E3%80%81P-%E6%A8%A1%E5%9E%8B%E7%90%86%E8%A7%A3%E8%B0%83%E5%BA%A6%E4%B8%8E%E9%98%BB%E5%A1%9E.md) | 进阶 | 60 分钟 |
| 7.3a | [观察 goroutine 栈增长及递归成本](7-runtime/7.3a-%E8%A7%82%E5%AF%9F-goroutine-%E6%A0%88%E5%A2%9E%E9%95%BF%E5%8F%8A%E9%80%92%E5%BD%92%E6%88%90%E6%9C%AC.md) | 进阶 | 60 分钟 |
| 7.3b | [理解大小类别与分配器层级](7-runtime/7.3b-%E7%90%86%E8%A7%A3%E5%A4%A7%E5%B0%8F%E7%B1%BB%E5%88%AB%E4%B8%8E%E5%88%86%E9%85%8D%E5%99%A8%E5%B1%82%E7%BA%A7.md) | 进阶 | 60 分钟 |
| 7.4a | [以可达性理解 GC、写屏障与暂停](7-runtime/7.4a-%E4%BB%A5%E5%8F%AF%E8%BE%BE%E6%80%A7%E7%90%86%E8%A7%A3-GC%E3%80%81%E5%86%99%E5%B1%8F%E9%9A%9C%E4%B8%8E%E6%9A%82%E5%81%9C.md) | 进阶 | 60 分钟 |
| 7.4b | [用 GOGC 与 GOMEMLIMIT 做受控调参](7-runtime/7.4b-%E7%94%A8-GOGC-%E4%B8%8E-GOMEMLIMIT-%E5%81%9A%E5%8F%97%E6%8E%A7%E8%B0%83%E5%8F%82.md) | 进阶 | 60 分钟 |
| 7.5a | [用 happens-before 推导并发可见性](7-runtime/7.5a-%E7%94%A8-happens-before-%E6%8E%A8%E5%AF%BC%E5%B9%B6%E5%8F%91%E5%8F%AF%E8%A7%81%E6%80%A7.md) | 进阶 | 60 分钟 |
| 7.6a | [从 slice 行为进入描述信息与扩容实现](7-runtime/7.6a-%E4%BB%8E-slice-%E8%A1%8C%E4%B8%BA%E8%BF%9B%E5%85%A5%E6%8F%8F%E8%BF%B0%E4%BF%A1%E6%81%AF%E4%B8%8E%E6%89%A9%E5%AE%B9%E5%AE%9E%E7%8E%B0.md) | 进阶 | 60 分钟 |
| 7.6b | [阅读当前 map 的 Swiss Table 实现](7-runtime/7.6b-%E9%98%85%E8%AF%BB%E5%BD%93%E5%89%8D-map-%E7%9A%84-Swiss-Table-%E5%AE%9E%E7%8E%B0.md) | 进阶 | 60 分钟 |
| 7.6c | [从 channel 语义追踪缓冲与等待队列](7-runtime/7.6c-%E4%BB%8E-channel-%E8%AF%AD%E4%B9%89%E8%BF%BD%E8%B8%AA%E7%BC%93%E5%86%B2%E4%B8%8E%E7%AD%89%E5%BE%85%E9%98%9F%E5%88%97.md) | 进阶 | 60 分钟 |
| 7.6d | [连接接口语义、类型信息与方法分派](7-runtime/7.6d-%E8%BF%9E%E6%8E%A5%E6%8E%A5%E5%8F%A3%E8%AF%AD%E4%B9%89%E3%80%81%E7%B1%BB%E5%9E%8B%E4%BF%A1%E6%81%AF%E4%B8%8E%E6%96%B9%E6%B3%95%E5%88%86%E6%B4%BE.md) | 进阶 | 60 分钟 |
| 7.7a | [比较 defer 的语言语义与编译实现](7-runtime/7.7a-%E6%AF%94%E8%BE%83-defer-%E7%9A%84%E8%AF%AD%E8%A8%80%E8%AF%AD%E4%B9%89%E4%B8%8E%E7%BC%96%E8%AF%91%E5%AE%9E%E7%8E%B0.md) | 进阶 | 60 分钟 |
| 7.8a | [用反射检查类型、字段与可设置性](7-runtime/7.8a-%E7%94%A8%E5%8F%8D%E5%B0%84%E6%A3%80%E6%9F%A5%E7%B1%BB%E5%9E%8B%E3%80%81%E5%AD%97%E6%AE%B5%E4%B8%8E%E5%8F%AF%E8%AE%BE%E7%BD%AE%E6%80%A7.md) | 进阶 | 60 分钟 |
| 7.9a | [在受控范围内理解 unsafe.Pointer 与 uintptr](7-runtime/7.9a-%E5%9C%A8%E5%8F%97%E6%8E%A7%E8%8C%83%E5%9B%B4%E5%86%85%E7%90%86%E8%A7%A3-unsafe.Pointer-%E4%B8%8E-uintptr.md) | 选修 | 60 分钟 |
| 7.10a | [跨越 cgo 边界时管理内存所有权](7-runtime/7.10a-%E8%B7%A8%E8%B6%8A-cgo-%E8%BE%B9%E7%95%8C%E6%97%B6%E7%AE%A1%E7%90%86%E5%86%85%E5%AD%98%E6%89%80%E6%9C%89%E6%9D%83.md) | 选修 | 60 分钟 |
| 7.capstone | [用三层证据解释一个运行时行为](7-runtime/7.capstone-%E7%94%A8%E4%B8%89%E5%B1%82%E8%AF%81%E6%8D%AE%E8%A7%A3%E9%87%8A%E4%B8%80%E4%B8%AA%E8%BF%90%E8%A1%8C%E6%97%B6%E8%A1%8C%E4%B8%BA.md) | 进阶 | 150 分钟 |

## 8 框架与库（20 篇）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| 8.1a | [以 Chi 为主修迁移 HTTP 路由](8-frameworks/8.1a-%E4%BB%A5-Chi-%E4%B8%BA%E4%B8%BB%E4%BF%AE%E8%BF%81%E7%A7%BB-HTTP-%E8%B7%AF%E7%94%B1.md) | 选修 | 60 分钟 |
| 8.1b | [用 Gin 组织绑定、校验和错误响应](8-frameworks/8.1b-%E7%94%A8-Gin-%E7%BB%84%E7%BB%87%E7%BB%91%E5%AE%9A%E3%80%81%E6%A0%A1%E9%AA%8C%E5%92%8C%E9%94%99%E8%AF%AF%E5%93%8D%E5%BA%94.md) | 选修 | 60 分钟 |
| 8.1c | [以 Echo v5 对照处理器错误与中间件](8-frameworks/8.1c-%E4%BB%A5-Echo-v5-%E5%AF%B9%E7%85%A7%E5%A4%84%E7%90%86%E5%99%A8%E9%94%99%E8%AF%AF%E4%B8%8E%E4%B8%AD%E9%97%B4%E4%BB%B6.md) | 选修 | 60 分钟 |
| 8.2a | [用 sqlx 减少扫描代码并保留 SQL 控制](8-frameworks/8.2a-%E7%94%A8-sqlx-%E5%87%8F%E5%B0%91%E6%89%AB%E6%8F%8F%E4%BB%A3%E7%A0%81%E5%B9%B6%E4%BF%9D%E7%95%99-SQL-%E6%8E%A7%E5%88%B6.md) | 选修 | 60 分钟 |
| 8.2b | [用 GORM 观察模型、零值更新与生成 SQL](8-frameworks/8.2b-%E7%94%A8-GORM-%E8%A7%82%E5%AF%9F%E6%A8%A1%E5%9E%8B%E3%80%81%E9%9B%B6%E5%80%BC%E6%9B%B4%E6%96%B0%E4%B8%8E%E7%94%9F%E6%88%90-SQL.md) | 选修 | 60 分钟 |
| 8.2c | [从 Ent schema 生成类型安全的数据访问代码](8-frameworks/8.2c-%E4%BB%8E-Ent-schema-%E7%94%9F%E6%88%90%E7%B1%BB%E5%9E%8B%E5%AE%89%E5%85%A8%E7%9A%84%E6%95%B0%E6%8D%AE%E8%AE%BF%E9%97%AE%E4%BB%A3%E7%A0%81.md) | 选修 | 100 分钟 |
| 8.3a | [设计 protobuf 字段并管理生成代码](8-frameworks/8.3a-%E8%AE%BE%E8%AE%A1-protobuf-%E5%AD%97%E6%AE%B5%E5%B9%B6%E7%AE%A1%E7%90%86%E7%94%9F%E6%88%90%E4%BB%A3%E7%A0%81.md) | 选修 | 90 分钟 |
| 8.3b | [用 gRPC unary 调用理解 deadline 与状态错误](8-frameworks/8.3b-%E7%94%A8-gRPC-unary-%E8%B0%83%E7%94%A8%E7%90%86%E8%A7%A3-deadline-%E4%B8%8E%E7%8A%B6%E6%80%81%E9%94%99%E8%AF%AF.md) | 选修 | 60 分钟 |
| 8.3c | [管理 gRPC 流、metadata 与拦截器生命周期](8-frameworks/8.3c-%E7%AE%A1%E7%90%86-gRPC-%E6%B5%81%E3%80%81metadata-%E4%B8%8E%E6%8B%A6%E6%88%AA%E5%99%A8%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F.md) | 选修 | 100 分钟 |
| 8.4a | [用 Cobra 升级文件分析 CLI 并保留退出码](8-frameworks/8.4a-%E7%94%A8-Cobra-%E5%8D%87%E7%BA%A7%E6%96%87%E4%BB%B6%E5%88%86%E6%9E%90-CLI-%E5%B9%B6%E4%BF%9D%E7%95%99%E9%80%80%E5%87%BA%E7%A0%81.md) | 选修 | 60 分钟 |
| 8.4b | [用 Viper 明确配置来源与优先级](8-frameworks/8.4b-%E7%94%A8-Viper-%E6%98%8E%E7%A1%AE%E9%85%8D%E7%BD%AE%E6%9D%A5%E6%BA%90%E4%B8%8E%E4%BC%98%E5%85%88%E7%BA%A7.md) | 选修 | 60 分钟 |
| 8.5a | [保持日志字段契约并对照 slog 与 Zap](8-frameworks/8.5a-%E4%BF%9D%E6%8C%81%E6%97%A5%E5%BF%97%E5%AD%97%E6%AE%B5%E5%A5%91%E7%BA%A6%E5%B9%B6%E5%AF%B9%E7%85%A7-slog-%E4%B8%8E-Zap.md) | 选修 | 60 分钟 |
| 8.6a | [把 Validator 标签转换为稳定业务错误](8-frameworks/8.6a-%E6%8A%8A-Validator-%E6%A0%87%E7%AD%BE%E8%BD%AC%E6%8D%A2%E4%B8%BA%E7%A8%B3%E5%AE%9A%E4%B8%9A%E5%8A%A1%E9%94%99%E8%AF%AF.md) | 选修 | 60 分钟 |
| 8.6b | [用 Testify 改善断言而不削弱测试语义](8-frameworks/8.6b-%E7%94%A8-Testify-%E6%94%B9%E5%96%84%E6%96%AD%E8%A8%80%E8%80%8C%E4%B8%8D%E5%89%8A%E5%BC%B1%E6%B5%8B%E8%AF%95%E8%AF%AD%E4%B9%89.md) | 选修 | 60 分钟 |
| 8.6c | [在 fake 与 GoMock 之间选择合适的依赖替身](8-frameworks/8.6c-%E5%9C%A8-fake-%E4%B8%8E-GoMock-%E4%B9%8B%E9%97%B4%E9%80%89%E6%8B%A9%E5%90%88%E9%80%82%E7%9A%84%E4%BE%9D%E8%B5%96%E6%9B%BF%E8%BA%AB.md) | 选修 | 90 分钟 |
| 8.7a | [显式构造依赖并按相反顺序清理](8-frameworks/8.7a-%E6%98%BE%E5%BC%8F%E6%9E%84%E9%80%A0%E4%BE%9D%E8%B5%96%E5%B9%B6%E6%8C%89%E7%9B%B8%E5%8F%8D%E9%A1%BA%E5%BA%8F%E6%B8%85%E7%90%86.md) | 选修 | 60 分钟 |
| 8.7b | [用 Fx 管理依赖图与启动停止钩子](8-frameworks/8.7b-%E7%94%A8-Fx-%E7%AE%A1%E7%90%86%E4%BE%9D%E8%B5%96%E5%9B%BE%E4%B8%8E%E5%90%AF%E5%8A%A8%E5%81%9C%E6%AD%A2%E9%92%A9%E5%AD%90.md) | 选修 | 60 分钟 |
| 8.7c | [阅读遗留 Wire 项目与生成结果](8-frameworks/8.7c-%E9%98%85%E8%AF%BB%E9%81%97%E7%95%99-Wire-%E9%A1%B9%E7%9B%AE%E4%B8%8E%E7%94%9F%E6%88%90%E7%BB%93%E6%9E%9C.md) | 选修 | 60 分钟 |
| 8.8a | [用 OpenAPI 描述并验证真实 HTTP 契约](8-frameworks/8.8a-%E7%94%A8-OpenAPI-%E6%8F%8F%E8%BF%B0%E5%B9%B6%E9%AA%8C%E8%AF%81%E7%9C%9F%E5%AE%9E-HTTP-%E5%A5%91%E7%BA%A6.md) | 选修 | 90 分钟 |
| 8.capstone | [迁移同一服务并保留行为验收](8-frameworks/8.capstone-%E8%BF%81%E7%A7%BB%E5%90%8C%E4%B8%80%E6%9C%8D%E5%8A%A1%E5%B9%B6%E4%BF%9D%E7%95%99%E8%A1%8C%E4%B8%BA%E9%AA%8C%E6%94%B6.md) | 选修 | 240 分钟 |

## 9 连续实践与验收（5 篇）

| 课 | 标题 | 层级 | 建议用时 |
|---|---|---|---|
| 9.1a | [主线一：从记录解析到可组合文件分析 CLI](9-practice/9.1a-%E4%B8%BB%E7%BA%BF%E4%B8%80%EF%BC%9A%E4%BB%8E%E8%AE%B0%E5%BD%95%E8%A7%A3%E6%9E%90%E5%88%B0%E5%8F%AF%E7%BB%84%E5%90%88%E6%96%87%E4%BB%B6%E5%88%86%E6%9E%90-CLI.md) | 必修 | 180 分钟 |
| 9.1b | [主线二：从同步任务到有界可取消处理器](9-practice/9.1b-%E4%B8%BB%E7%BA%BF%E4%BA%8C%EF%BC%9A%E4%BB%8E%E5%90%8C%E6%AD%A5%E4%BB%BB%E5%8A%A1%E5%88%B0%E6%9C%89%E7%95%8C%E5%8F%AF%E5%8F%96%E6%B6%88%E5%A4%84%E7%90%86%E5%99%A8.md) | 必修 | 180 分钟 |
| 9.1c | [主线三：从 net/http 与 SQL 到框架和 gRPC](9-practice/9.1c-%E4%B8%BB%E7%BA%BF%E4%B8%89%EF%BC%9A%E4%BB%8E-nethttp-%E4%B8%8E-SQL-%E5%88%B0%E6%A1%86%E6%9E%B6%E5%92%8C-gRPC.md) | 必修 | 240 分钟 |
| 9.1d | [主线四：保存故障反例并建立性能实验集](9-practice/9.1d-%E4%B8%BB%E7%BA%BF%E5%9B%9B%EF%BC%9A%E4%BF%9D%E5%AD%98%E6%95%85%E9%9A%9C%E5%8F%8D%E4%BE%8B%E5%B9%B6%E5%BB%BA%E7%AB%8B%E6%80%A7%E8%83%BD%E5%AE%9E%E9%AA%8C%E9%9B%86.md) | 进阶 | 180 分钟 |
| 9.2a | [用解释、实现、失败处理和证据评估掌握程度](9-practice/9.2a-%E7%94%A8%E8%A7%A3%E9%87%8A%E3%80%81%E5%AE%9E%E7%8E%B0%E3%80%81%E5%A4%B1%E8%B4%A5%E5%A4%84%E7%90%86%E5%92%8C%E8%AF%81%E6%8D%AE%E8%AF%84%E4%BC%B0%E6%8E%8C%E6%8F%A1%E7%A8%8B%E5%BA%A6.md) | 必修 | 90 分钟 |

← 返回[学习指引](../../README.md)
