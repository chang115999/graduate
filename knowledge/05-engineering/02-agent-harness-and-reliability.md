# E02 Agent Harness 与可靠运行管理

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

理解运行层如何约束模型调用、管理状态及恢复异常。

## 2. 基本概念与背景（Concepts and Background）

Agent Harness 可理解为围绕模型组织智能体运行的工程机制，通常包括上下文组装、工具执行循环、状态记录、限制及停止条件。它不是统一标准，也不等同于某个特定框架。Agent Framework 提供构建能力；Harness 关注运行过程及其控制，两者边界因实现而异。

## 3. 原理、机制与方法（Principles and Mechanisms）

可靠运行需要记录任务状态、操作意图、结果、版本与错误。检查点（Checkpoint）支持恢复；超时、有限重试、权限校验和审计日志减少不可控行为。幂等性（Idempotency）意味着重复请求不会产生额外不应有的效果；对结果未知的写操作，应优先查询状态及核对幂等标识，而不是盲目重试。

## 4. 教学示例（Example）

模拟订单请求超时后，可能已被外部服务接收。恢复时先核对原请求标识及订单状态；若仍无法确认，进入待处理状态。此例是通用工程原则，不是已确定交易实现。

## 5. 优势、局限与常见误区（Limitations）

保存对话不等于保存业务状态。不同框架对持久化与恢复的支持不相同；工具返回、日志与外部服务可能含敏感数据。

## 6. 与毕业设计的关系（Project Relevance）

任务书要求 Harness 包含上下文管理、状态保存、日志追踪、调用限制、异常恢复和防重复下单。具体框架和存储方式待选。

## 7. 待研究问题（Open Questions）

怎样定义可恢复状态、权限边界、调用预算及副作用一致性？

## 8. 学习检查（Self-check）

- 能否不看文档解释核心概念、典型工作机制及其边界？
- 能否说明本主题与相邻知识的关系，并区分通用知识、教学例子和本项目的待确认选择？

## 9. 相关知识（Related Knowledge）

- [A01：智能体、规划与记忆](../04-agent/01-agent-fundamentals.md)
- [A03：智能体失败模式与反馈机制](../04-agent/03-agent-failure-and-feedback.md)
- [E01：模型上下文协议 MCP](01-mcp.md)
- [E03：智能体测试、故障注入与实验评价](03-testing-and-evaluation.md)

## 10. 参考资料（References）

- [R1] Young, J. Effective harnesses for long-running agents. Anthropic Engineering, 2025-11-26. [原始入口](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)
- [R2] Cloudflare Agents docs, Harnesses, updated 2026-11-10. [原始入口](https://developers.cloudflare.com/agents/harnesses/)
- [R3] OpenAI API documentation, Function calling. [原始入口](https://developers.openai.com/api/docs/guides/function-calling)
资料入口查阅日期：2026-11-28。此版为概念级综合整理，未逐篇全文精读；引用不代表每一技术细节已经逐项核验。示例均为教学假设。

## 导入变更记录

| 版本 | 日期 | 修改内容 | 审核情况 |
| --- | --- | --- | --- |
| V0.1 | 2026-11-28 | 按原相对路径导入；补充管理元信息、引用标识与链接格式，保留原专业正文 | Draft，个人学习进度未登记；内容待核验 |
