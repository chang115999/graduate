# L03 工具调用与结构化输出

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

区分模型提出调用、程序执行及结构化输出校验。

## 2. 基本概念与背景（Concepts and Background）

工具调用（Tool Calling/Function Calling）让模型通过声明的接口提出外部操作请求。工具可能执行查询、计算或有副作用的写入。结构化输出将结果限制为约定字段或格式，但格式正确不等于语义正确或具备执行授权。

## 3. 原理、机制与方法（Principles and Mechanisms）

典型流程：应用提供工具描述及参数模式→模型返回调用请求→应用校验参数和权限→运行工具→返回结果→模型继续处理。工具定义应包含输入语义、单位、错误返回等；执行应用需独立校验。工具调用次数、超时和成本也应受到控制。

## 4. 教学示例（Example）

假设模型提出 get_quote(symbol="DEMO")，宿主检查标的和访问权限后执行查询，返回时间戳与报价；若调用的是有副作用的模拟订单接口，则需要更严格的授权和结果核对。

## 5. 优势、局限与常见误区（Limitations）

模型不能仅凭请求参数宣称工具已执行成功；工具返回内容也可能不可信。结构化输出不能替代风控、授权和幂等机制。

## 6. 与毕业设计的关系（Project Relevance）

为理解 MCP 和智能体外部能力奠定基础，不预设具体函数和接口。

## 7. 待研究问题（Open Questions）

如何将工具成功、业务拒绝和执行状态未知分别表达？

## 8. 学习检查（Self-check）

- 能否不看文档解释核心概念、典型工作机制及其边界？
- 能否说明本主题与相邻知识的关系，并区分通用知识、教学例子和本项目的待确认选择？

## 9. 相关知识（Related Knowledge）

- [L02：提示词、上下文与检索增强生成](02-context-prompt-and-rag.md)
- [A01：智能体、规划与记忆](../04-agent/01-agent-fundamentals.md)
- [E01：模型上下文协议 MCP](../05-engineering/01-mcp.md)
- [E02：Agent Harness 与可靠运行管理](../05-engineering/02-agent-harness-and-reliability.md)

## 10. 参考资料（References）

- [R1] OpenAI API documentation, Function calling. [原始入口](https://developers.openai.com/api/docs/guides/function-calling)
- [R2] Yao, S., et al. ReAct: Synergizing Reasoning and Acting in Language Models. ICLR 2023. [原始入口](https://arxiv.org/abs/2210.03629)
资料入口查阅日期：2026-11-28。此版为概念级综合整理，未逐篇全文精读；引用不代表每一技术细节已经逐项核验。示例均为教学假设。

## 导入变更记录

| 版本 | 日期 | 修改内容 | 审核情况 |
| --- | --- | --- | --- |
| V0.1 | 2026-11-28 | 按原相对路径导入；补充管理元信息、引用标识与链接格式，保留原专业正文 | Draft，个人学习进度未登记；内容待核验 |
