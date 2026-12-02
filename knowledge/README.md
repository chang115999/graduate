# 知识库索引与学习路线

版本：0.2.0｜状态：Draft｜更新日期：2026-11-28

本知识库服务于[毕业设计项目](../README.md)的系统学习、文献调研、方案讨论与后续工程工作，是本人、ChatGPT 和 Codex 的共同知识来源，不依赖单次对话记忆。已从用户提供的压缩包导入 V0.1 基础内容17篇，全部为 Draft，个人学习进度未登记。导入与格式检查不等于内容获批或本人已掌握。

## 使用入口

- [建设规范](construction-guidelines.md)：内容类型、来源、审核、更新与版本规则。
- [术语表](glossary.md)：统一中英文用词，已合并29条候选术语，定义及来源待核验。
- [知识文档模板](templates/knowledge-template.md)：逐篇整理时复制并调整。

## 五大领域

以下主题是初步学习分类，不是系统实现方案，也不表示每个主题必须立即生成独立文档。五个目录已有 V0.1 导入稿；主题列表保留为总体学习范围，不能据此推断已全面覆盖。

### 1. 金融与量化交易（Finance and Quantitative Trading）

目录：[01-financial-basics/](01-financial-basics/)

金融市场基础、股票交易机制、量化交易基本原理、金融数据、常见量化交易策略、量化交易基本流程、风险管理、历史回测、仿真实盘。

### 2. 机器学习（Machine Learning）

目录：[02-machine-learning/](02-machine-learning/)

机器学习基础、监督学习与无监督学习、分类与回归、时间序列分析、特征工程、常见机器学习模型、深度学习、模型评价、机器学习在量化交易中的应用。

### 3. 大语言模型（Large Language Models）

目录：[03-llm/](03-llm/)

大语言模型基础、Transformer、预训练与微调、提示词工程（Prompt Engineering）、上下文管理、函数调用（Function Calling）、工具调用（Tool Calling）、检索增强生成（Retrieval-Augmented Generation，RAG）、大语言模型的能力与局限。

### 4. 智能体与多智能体协作（AI Agents and Multi-Agent Systems）

目录：[04-agent/](04-agent/)

AI Agent 基础、Agent 与 LLM 的区别、智能体基本组成、任务规划、工具调用、单智能体系统、多智能体系统、智能体通信与协作、状态与记忆、反馈机制、多智能体系统评价。

### 5. 智能体工程技术（Agent Engineering）

目录：[05-engineering/](05-engineering/)

智能体框架（Agent Framework）、MCP、Agent Harness、运行管理、状态持久化、工具权限、日志追踪、异常处理、任务恢复、系统测试与实验评价。

## 建议学习路线

以下为学习建议（Interpretation），可根据前置知识和讨论结果调整，不构成技术选型。

1. 从任务书和金融量化流程入手，理解数据、风险、回测与仿真实盘的关系。
2. 学习机器学习基础、时间序列与评价方法，形成阅读策略研究所需的基础。
3. 学习大语言模型的原理、工具调用、上下文和能力边界。
4. 在此前提下理解单智能体、多智能体及协作评价。
5. 结合官方资料认识 MCP、Agent Harness 等工程概念，记录可行性问题，留待对应阶段验证。

当前阶段按需交叉学习，优先支持范围界定、评价方法、资源预算和开题准备；不以完成全部目录为开题前提。

## 文档与学习进度

文档状态仅表示内容审核程度；学习进度由本人提供。不能从文件存在、AI 已讲解或状态为 Approved 推断本人已掌握。

| 文档 | 状态 | 本人学习进度 | 备注 |
| --- | --- | --- | --- |
| [建设规范](construction-guidelines.md) | Draft | 未登记 | 初始化稿，待本人审阅 |
| [术语表](glossary.md) | Draft | 未登记 | 29条候选术语，待核验 |
| [知识模板](templates/knowledge-template.md) | Draft | 未登记 | 供后续逐篇使用 |

领域知识文档当前为17篇。来源包中的索引补充已合并到下表；所有个人学习进度均未登记，后续只按本人反馈更新。


## V0.1 已导入文档

### 01-financial-basics

| 文档 | 状态 | 个人学习进度 |
| --- | --- | --- |
| [F01 金融市场与参与者](01-financial-basics/01-financial-market.md) | Draft | 未登记 |
| [F02 订单、成交与行情数据](01-financial-basics/02-orders-and-market-data.md) | Draft | 未登记 |
| [F03 量化交易与策略基础](01-financial-basics/03-quantitative-trading-and-strategies.md) | Draft | 未登记 |
| [F04 收益、风险与评价指标](01-financial-basics/04-returns-and-risk.md) | Draft | 未登记 |
| [F05 历史回测与仿真实盘](01-financial-basics/05-backtest-and-paper-trading.md) | Draft | 未登记 |

### 02-machine-learning

| 文档 | 状态 | 个人学习进度 |
| --- | --- | --- |
| [M01 机器学习与监督学习](02-machine-learning/01-machine-learning-basics.md) | Draft | 未登记 |
| [M02 金融时间序列、特征工程与数据泄漏](02-machine-learning/02-financial-time-series.md) | Draft | 未登记 |
| [M03 常见策略模型与模型评价](02-machine-learning/03-model-families-and-evaluation.md) | Draft | 未登记 |

### 03-llm

| 文档 | 状态 | 个人学习进度 |
| --- | --- | --- |
| [L01 大语言模型与 Transformer](03-llm/01-llm-and-transformer.md) | Draft | 未登记 |
| [L02 提示词、上下文与检索增强生成](03-llm/02-context-prompt-and-rag.md) | Draft | 未登记 |
| [L03 工具调用与结构化输出](03-llm/03-tool-calling-and-structured-output.md) | Draft | 未登记 |

### 04-agent

| 文档 | 状态 | 个人学习进度 |
| --- | --- | --- |
| [A01 智能体、规划与记忆](04-agent/01-agent-fundamentals.md) | Draft | 未登记 |
| [A02 多智能体协作模式](04-agent/02-multi-agent-collaboration.md) | Draft | 未登记 |
| [A03 智能体失败模式与反馈机制](04-agent/03-agent-failure-and-feedback.md) | Draft | 未登记 |

### 05-engineering

| 文档 | 状态 | 个人学习进度 |
| --- | --- | --- |
| [E01 模型上下文协议 MCP](05-engineering/01-mcp.md) | Draft | 未登记 |
| [E02 Agent Harness 与可靠运行管理](05-engineering/02-agent-harness-and-reliability.md) | Draft | 未登记 |
| [E03 智能体测试、故障注入与实验评价](05-engineering/03-testing-and-evaluation.md) | Draft | 未登记 |

## 导入检查与覆盖边界

金融与量化交易5篇，机器学习、大语言模型、智能体与多智能体协作、智能体工程技术各3篇。内容为概念级初稿，不表示完整达到系统型知识深度。前置知识、独立学习总结、逐段内容类型、精准引文及部分主题深度仍待补充，详见[V0.1 导入检查与待核验记录](v0.1-import-review.md)。原包的两份补充文件已合并，不另建平行索引或术语表；原始包保持不变。

## 变更记录

| 版本 | 日期 | 修改内容 | 审核情况 |
| --- | --- | --- | --- |
| 0.1.0 | 2026-11-28 | 建立初始索引 | Draft |
| 0.2.0 | 2026-11-28 | 合并 V0.1 索引17项，更新覆盖及待核验入口 | Draft，个人学习进度未登记 |
