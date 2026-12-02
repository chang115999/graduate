# L01 大语言模型与 Transformer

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

认识语言模型、Token、注意力、训练与推理的基本关系。

## 2. 基本概念与背景（Concepts and Background）

大语言模型（Large Language Model, LLM）在大量文本等数据上学习语言及统计关系。Token 是模型处理的离散单位。现代生成式模型通常根据已有上下文估计下一 Token 的概率，再逐步生成输出。Transformer 是基于注意力的网络架构，常见生成模型采用带因果约束的自注意力。

## 3. 原理、机制与方法（Principles and Mechanisms）

输入先转成 Token 与向量表示。注意力可写为 Attention(Q,K,V)=softmax(QK^T/sqrt(d_k))V，其中 Q、K、V 为查询、键和值，d_k 为键向量维数。预训练学习一般能力，后续指令训练等可提高任务适配性；推理是用已训练参数生成结果。上下文窗口有限，输入输出和工具信息都会占用相关预算（依接口而定）。

## 4. 教学示例（Example）

输入一段公告并要求提取日期和事件，模型能生成结构化文本，但其结果仍需与公告原文核对。语言生成机制不意味着模型具有实时交易数据。

## 5. 优势、局限与常见误区（Limitations）

模型可能生成貌似合理但错误的信息，数值计算与事实可靠性不能只靠流畅表达判断。当前模型能力依版本、任务和运行条件变化。

## 6. 与毕业设计的关系（Project Relevance）

理解项目使用 LLM API 的能力边界，不需要自行预训练大模型，也未决定 API 供应商。

## 7. 待研究问题（Open Questions）

模型的任务能力、结构化输出可靠性、费用和延迟如何评价？

## 8. 学习检查（Self-check）

- 能否不看文档解释核心概念、典型工作机制及其边界？
- 能否说明本主题与相邻知识的关系，并区分通用知识、教学例子和本项目的待确认选择？

## 9. 相关知识（Related Knowledge）

- [L02：提示词、上下文与检索增强生成](02-context-prompt-and-rag.md)
- [L03：工具调用与结构化输出](03-tool-calling-and-structured-output.md)
- [A01：智能体、规划与记忆](../04-agent/01-agent-fundamentals.md)

## 10. 参考资料（References）

- [R1] Vaswani, A., et al. Attention Is All You Need. 2017. [原始入口](https://arxiv.org/abs/1706.03762)
- [R2] Wang, L., Ma, C., Feng, X., et al. A survey on large language model based autonomous agents. Frontiers of Computer Science, 2024, 18:186345. [原始入口](https://doi.org/10.1007/s11704-024-40231-1)
资料入口查阅日期：2026-11-28。此版为概念级综合整理，未逐篇全文精读；引用不代表每一技术细节已经逐项核验。示例均为教学假设。

## 导入变更记录

| 版本 | 日期 | 修改内容 | 审核情况 |
| --- | --- | --- | --- |
| V0.1 | 2026-11-28 | 按原相对路径导入；补充管理元信息、引用标识与链接格式，保留原专业正文 | Draft，个人学习进度未登记；内容待核验 |
