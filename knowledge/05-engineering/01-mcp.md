# E01 模型上下文协议 MCP

- 版本：V0.1
- 文档状态：Draft（待逐项核验、本人确认）
- 学习状态：未登记（不代表本人已掌握）
- 更新日期：2026-11-28
- 个人学习进度：未登记（原稿学习状态未变，不代表本人已掌握）
- 整理来源：用户提供的 knowledge-v0.1-import.zip；本次仅导入和规范化格式。
- 来源可信度：待核实（入口检查与逐句内容核验分开记录）。
- 审核记录：2026-11-28，Codex 完成导入格式与关联检查；内容未逐项审核，不升级为 Reviewed。
- 本人确认记录：未确认。
- 内容类型标注：原稿未逐段区分 Fact 与 Interpretation，待核验；不据此新增项目决策。
- 检查与遗留问题：[V0.1 导入检查记录](../v0.1-import-review.md)。
- 用途：内部学习与研究辅助，不是开题报告或论文正文；不构成项目技术决策。

## 1. 学习目标（Learning Objectives）

理解 MCP 的用途、基本架构及其与工具调用的区别。

## 2. 基本概念与背景（Concepts and Background）

模型上下文协议（Model Context Protocol, MCP）为 AI 应用接入外部能力和上下文提供协议规范。典型组成包括 Host（宿主应用）、Client（客户端）和 Server（服务器）。协议使用 JSON-RPC 等机制；常见能力包括工具、资源和提示模板。具体协议行为以实现采用的规范版本为准。

## 3. 原理、机制与方法（Principles and Mechanisms）

宿主管理连接与模型交互；客户端通过协议访问服务器提供的能力；服务器将外部服务封装为可发现或可调用的接口。模型侧 Tool Calling 表达操作意图，MCP 提供宿主与外部服务间的标准接入方式。HTTP API、数据库驱动等仍可存在于服务器背后。

## 4. 教学示例（Example）

教学示例：一个行情服务可能通过 MCP 暴露数据查询能力；宿主可发现接口、校验请求、调用并处理错误。此过程不表示已确定本项目的工具命名、部署结构或协议传输方案。

## 5. 优势、局限与常见误区（Limitations）

MCP 并非自动授权或业务安全保证。应审查工具来源、权限边界、参数和输出；协议版本、传输、鉴权要求需实施时重新核对。

## 6. 与毕业设计的关系（Project Relevance）

任务书明确要求 MCP 封装数据查询、模型推理、回测和交易工具。这里只解释要求的技术背景。

## 7. 待研究问题（Open Questions）

后续应采用何种规范版本、SDK、部署方式和安全策略？

## 8. 学习检查（Self-check）

- 能否不看文档解释核心概念、典型工作机制及其边界？
- 能否说明本主题与相邻知识的关系，并区分通用知识、教学例子和本项目的待确认选择？

## 9. 相关知识（Related Knowledge）

- [L03：工具调用与结构化输出](../03-llm/03-tool-calling-and-structured-output.md)
- [E02：Agent Harness 与可靠运行管理](02-agent-harness-and-reliability.md)

## 10. 参考资料（References）

- [R1] Model Context Protocol, official specification, architecture, version 2026-07-28. [原始入口](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/architecture/index.mdx)
- [R2] Model Context Protocol, official architecture overview, version 2026-07-28. [原始入口](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/docs/2026-07-28/learn/architecture.mdx)
- [R3] OpenAI API documentation, Function calling. [原始入口](https://developers.openai.com/api/docs/guides/function-calling)
资料入口查阅日期：2026-11-28。此版为概念级综合整理，未逐篇全文精读；引用不代表每一技术细节已经逐项核验。示例均为教学假设。

## 导入变更记录

| 版本 | 日期 | 修改内容 | 审核情况 |
| --- | --- | --- | --- |
| V0.1 | 2026-11-28 | 按原相对路径导入；补充管理元信息、引用标识与链接格式，保留原专业正文 | Draft，个人学习进度未登记；内容待核验 |
