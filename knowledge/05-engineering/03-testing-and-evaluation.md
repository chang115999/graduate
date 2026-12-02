# E03 智能体测试、故障注入与实验评价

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

区分功能验证、可靠性实验与策略表现评估。

## 2. 基本概念与背景（Concepts and Background）

功能测试确认业务需求是否实现；故障注入（Fault Injection）主动制造可控异常观察系统反应；对比实验（Comparative Experiment）在一致条件下比较候选方案。AI Agents That Matter 强调成本与准确性应共同考虑，不能只看任务成功。

## 3. 原理、机制与方法（Principles and Mechanisms）

定义任务样本、成功判据、基线、控制变量、预算及重复次数。完成率=满足判据的任务数/有效任务数；耗时应定义起止并报告分布；调用成本按实际计费口径和模型版本计算，同时记录 Token、工具次数、重试和失败。对故障注入应记录触发条件、预期与实际结果、是否恢复及是否产生不安全副作用。策略收益与协作成功是独立维度。

## 4. 教学示例（Example）

同一批合成任务上比较两种协作方式，统一数据快照、模型、工具可用性与预算；分别统计正常和异常任务。正确拒绝非法交易可算任务成功，但应预先规定，不能事后改口径。

## 5. 优势、局限与常见误区（Limitations）

LLM 输出存在随机性；只记录成功样本会导致偏差。不同方案若预算不同，应明确成本约束或展示成本—效果关系。实验数字必须来自实际运行，不能填造。

## 6. 与毕业设计的关系（Project Relevance）

任务书明确要求比较协作耗时、成本和完成率，并开展故障注入。实验方案尚待研究，本文件不提供伪造结果。

## 7. 待研究问题（Open Questions）

如何定义成功、正确拒绝、恢复与重复下单的判定条件？样本量及资源预算如何确定？

## 8. 学习检查（Self-check）

- 能否不看文档解释核心概念、典型工作机制及其边界？
- 能否说明本主题与相邻知识的关系，并区分通用知识、教学例子和本项目的待确认选择？

## 9. 相关知识（Related Knowledge）

- [A03：智能体失败模式与反馈机制](../04-agent/03-agent-failure-and-feedback.md)
- [F05：历史回测与仿真实盘](../01-financial-basics/05-backtest-and-paper-trading.md)
- [E02：Agent Harness 与可靠运行管理](02-agent-harness-and-reliability.md)

## 10. 参考资料（References）

- [R1] Kapoor, S., et al. AI Agents That Matter. 2024 preprint. [原始入口](https://arxiv.org/abs/2407.01502)
- [R2] Cemri, M., et al. Why Do Multi-Agent LLM Systems Fail? 2025. [原始入口](https://arxiv.org/abs/2503.13657)
- [R3] Liu, X.-Y., et al. FinRL-Meta: Market Environments and Benchmarks for Data-Driven Financial Reinforcement Learning. NeurIPS 2022. [原始入口](https://papers.neurips.cc/paper_files/paper/2022/hash/0bf54b80686d2c4dc0808c2e98d430f7-Abstract-Datasets_and_Benchmarks.html)
资料入口查阅日期：2026-11-28。此版为概念级综合整理，未逐篇全文精读；引用不代表每一技术细节已经逐项核验。示例均为教学假设。

## 导入变更记录

| 版本 | 日期 | 修改内容 | 审核情况 |
| --- | --- | --- | --- |
| V0.1 | 2026-11-28 | 按原相对路径导入；补充管理元信息、引用标识与链接格式，保留原专业正文 | Draft，个人学习进度未登记；内容待核验 |
