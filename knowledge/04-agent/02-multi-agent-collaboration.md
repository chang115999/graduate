# A02 多智能体协作模式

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

理解多智能体的组织、通信、编排及协作代价。

## 2. 基本概念与背景（Concepts and Background）

多智能体系统（Multi-Agent System, MAS）由多个可区分的智能体参与任务处理。角色、模型、工具权限和消息规则是不同维度；多个角色可使用同一个底层 LLM。协作（Collaboration）意味着存在信息交换、依赖或反馈，不是简单调用次数增加。

## 3. 原理、机制与方法（Principles and Mechanisms）

常见组织形式包括顺序交接、并行分析与汇总、协调者调度、交互讨论及条件反馈。显式工作流（Workflow）约束流转条件，开放式对话允许更灵活的行动选择。AutoGen 关注可交互的智能体组织；MetaGPT 探索将标准工作流程用于协作。它们都是研究案例而非本项目选型。

## 4. 教学示例（Example）

教学情形：同一分析任务可以由一个智能体完成，也可以由多个智能体分别生成证据并互相检查。比较时应统一输入、模型能力、工具和资源预算。

## 5. 优势、局限与常见误区（Limitations）

通信和协调增加耗时及调用成本；相同模型的多个角色可能共享相似偏差，产生虚假一致。协作结构本身需要实验论证。

## 6. 与毕业设计的关系（Project Relevance）

对应任务书核心研究方向，当前仅理解可选协作模式，不确定最终分工和编排。

## 7. 待研究问题（Open Questions）

不同协作模式在哪些正常与异常任务上具有可测量差异？

## 8. 学习检查（Self-check）

- 能否不看文档解释核心概念、典型工作机制及其边界？
- 能否说明本主题与相邻知识的关系，并区分通用知识、教学例子和本项目的待确认选择？

## 9. 相关知识（Related Knowledge）

- [A01：智能体、规划与记忆](01-agent-fundamentals.md)
- [A03：智能体失败模式与反馈机制](03-agent-failure-and-feedback.md)
- [E03：智能体测试、故障注入与实验评价](../05-engineering/03-testing-and-evaluation.md)

## 10. 参考资料（References）

- [R1] Wang, L., Ma, C., Feng, X., et al. A survey on large language model based autonomous agents. Frontiers of Computer Science, 2024, 18:186345. [原始入口](https://doi.org/10.1007/s11704-024-40231-1)
- [R2] Wu, Q., et al. AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation. 2023 preprint. [原始入口](https://arxiv.org/abs/2308.08155)
- [R3] Hong, S., et al. MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework. 2023 preprint. [原始入口](https://arxiv.org/abs/2308.00352)
- [R4] Cemri, M., et al. Why Do Multi-Agent LLM Systems Fail? 2025. [原始入口](https://arxiv.org/abs/2503.13657)
资料入口查阅日期：2026-11-28。此版为概念级综合整理，未逐篇全文精读；引用不代表每一技术细节已经逐项核验。示例均为教学假设。

## 导入变更记录

| 版本 | 日期 | 修改内容 | 审核情况 |
| --- | --- | --- | --- |
| V0.1 | 2026-11-28 | 按原相对路径导入；补充管理元信息、引用标识与链接格式，保留原专业正文 | Draft，个人学习进度未登记；内容待核验 |
