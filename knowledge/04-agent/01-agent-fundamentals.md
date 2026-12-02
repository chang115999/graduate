# A01 智能体、规划与记忆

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

理解 Agent 与一次性 LLM 调用的区别及行动反馈。

## 2. 基本概念与背景（Concepts and Background）

智能体（AI Agent）在环境中获取信息、围绕目标选择行动并接收反馈。LLM-based Agent 常结合模型、工具、任务状态和控制循环。规划（Planning）决定后续行动，记忆（Memory）保留相关信息，观察（Observation）是外部操作的反馈。Agent 自主性可以受约束，并不等于不受程序控制。

## 3. 原理、机制与方法（Principles and Mechanisms）

抽象循环为目标→观察→选择行动→执行→新观察→停止判断。ReAct 研究推理和行动交替的方式。工程上可以用显式流程或受限循环实现；状态与任务事实应能从可审查的数据恢复，而不只依赖自然语言对话。

## 4. 教学示例（Example）

查询型智能体先发现需要市场数据，再调用查询工具，检查返回时点和完整性；若缺失，可按规则重试或报告无法继续。

## 5. 优势、局限与常见误区（Limitations）

规划可能错误、工具调用可能失败、历史上下文可能不完整。不能假设智能体具有真实自主意识或完美的长期记忆。

## 6. 与毕业设计的关系（Project Relevance）

理解任务书中“任务分工、工具调用、信息交接和反馈修正”的基本概念，不分配具体角色。

## 7. 待研究问题（Open Questions）

何种任务需要模型自主选择，何种任务更适合确定性程序？

## 8. 学习检查（Self-check）

- 能否不看文档解释核心概念、典型工作机制及其边界？
- 能否说明本主题与相邻知识的关系，并区分通用知识、教学例子和本项目的待确认选择？

## 9. 相关知识（Related Knowledge）

- [L03：工具调用与结构化输出](../03-llm/03-tool-calling-and-structured-output.md)
- [A02：多智能体协作模式](02-multi-agent-collaboration.md)
- [E02：Agent Harness 与可靠运行管理](../05-engineering/02-agent-harness-and-reliability.md)

## 10. 参考资料（References）

- [R1] Wang, L., Ma, C., Feng, X., et al. A survey on large language model based autonomous agents. Frontiers of Computer Science, 2024, 18:186345. [原始入口](https://doi.org/10.1007/s11704-024-40231-1)
- [R2] Yao, S., et al. ReAct: Synergizing Reasoning and Acting in Language Models. ICLR 2023. [原始入口](https://arxiv.org/abs/2210.03629)
资料入口查阅日期：2026-11-28。此版为概念级综合整理，未逐篇全文精读；引用不代表每一技术细节已经逐项核验。示例均为教学假设。

## 导入变更记录

| 版本 | 日期 | 修改内容 | 审核情况 |
| --- | --- | --- | --- |
| V0.1 | 2026-11-28 | 按原相对路径导入；补充管理元信息、引用标识与链接格式，保留原专业正文 | Draft，个人学习进度未登记；内容待核验 |
