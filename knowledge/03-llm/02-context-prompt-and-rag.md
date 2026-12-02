# L02 提示词、上下文与检索增强生成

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

理解上下文组织、外部知识检索和信息可信度。

## 2. 基本概念与背景（Concepts and Background）

提示词（Prompt）是给模型的任务指令与相关输入。上下文（Context）包含指令、任务数据、消息历史及工具结果等。检索增强生成（Retrieval-Augmented Generation, RAG）将外部检索得到的文档或数据提供给生成模型。原始 RAG 论文研究参数化记忆与外部检索的结合。

## 3. 原理、机制与方法（Principles and Mechanisms）

常见检索链路：文档处理→索引→按任务检索→构建上下文→生成带依据的输出→核对出处。提示词可明确目标、输入语义、限制和输出格式。上下文应优先保存与任务相关、来源清晰和时间有效的信息，而不是无界累积历史。

## 4. 教学示例（Example）

需要分析某份公告时，可检索原始公告及发布日期，再让模型提取事实，并通过引用字段回溯到原文。检索失败应明确缺少证据，而非补造内容。

## 5. 优势、局限与常见误区（Limitations）

RAG 不能保证输出正确；检索可能漏掉文档，外部文本可能含错误或提示注入。上下文不是永久记忆，知识库不等于必须搭建向量数据库。

## 6. 与毕业设计的关系（Project Relevance）

研究金融信息组织与上下文管理的基础知识。本项目是否需要 RAG 和索引机制尚未决定。

## 7. 待研究问题（Open Questions）

哪些信息必须在决策时点之前可获得？如何限制不可信外部指令？

## 8. 学习检查（Self-check）

- 能否不看文档解释核心概念、典型工作机制及其边界？
- 能否说明本主题与相邻知识的关系，并区分通用知识、教学例子和本项目的待确认选择？

## 9. 相关知识（Related Knowledge）

- [L01：大语言模型与 Transformer](01-llm-and-transformer.md)
- [L03：工具调用与结构化输出](03-tool-calling-and-structured-output.md)
- [E01：模型上下文协议 MCP](../05-engineering/01-mcp.md)
- [E02：Agent Harness 与可靠运行管理](../05-engineering/02-agent-harness-and-reliability.md)

## 10. 参考资料（References）

- [R1] Lewis, P., et al. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks. NeurIPS 2020. [原始入口](https://arxiv.org/abs/2005.11401)
- [R2] Wang, L., Ma, C., Feng, X., et al. A survey on large language model based autonomous agents. Frontiers of Computer Science, 2024, 18:186345. [原始入口](https://doi.org/10.1007/s11704-024-40231-1)
- [R3] OpenAI API documentation, Function calling. [原始入口](https://developers.openai.com/api/docs/guides/function-calling)
资料入口查阅日期：2026-11-28。此版为概念级综合整理，未逐篇全文精读；引用不代表每一技术细节已经逐项核验。示例均为教学假设。

## 导入变更记录

| 版本 | 日期 | 修改内容 | 审核情况 |
| --- | --- | --- | --- |
| V0.1 | 2026-11-28 | 按原相对路径导入；补充管理元信息、引用标识与链接格式，保留原专业正文 | Draft，个人学习进度未登记；内容待核验 |
