# F04 收益、风险与评价指标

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

掌握收益率、净值、回撤、波动和风险调整指标的基本含义。

## 2. 基本概念与背景（Concepts and Background）

净值（Equity/NAV）是现金与按一致口径计价的持仓价值之和，必要时扣除负债。单期简单收益率为 r_t=(V_t-V_{t-1})/V_{t-1}，假定没有外部现金流。累计收益率为各期(1+r_t)连乘减1。风险不等于损失，波动率衡量收益变化幅度，回撤衡量净值相对历史峰值的下降。

## 3. 原理、机制与方法（Principles and Mechanisms）

最大回撤 MDD=max_t(1−V_t/max_{s≤t}V_s)，要求净值序列有效、峰值为正。夏普比率（Sharpe Ratio）为平均超额收益除以超额收益标准差；常见年化乘数 sqrt(K) 依赖频率及统计假设。交易费用、滑点、融资费用与未实现盈亏应按一致口径计入。风险控制可涉及仓位、现金、集中度、交易额度等确定性限制。

## 4. 教学示例（Example）

无外部现金流的模拟净值100→120→90→108，累计收益8%，最大回撤为(120−90)/120=25%。因此最终盈利与中途风险并不矛盾。

## 5. 优势、局限与常见误区（Limitations）

样本短、收益非独立、极端事件、外部资金流等会影响指标解释。不能单凭一个收益指标评价系统。

## 6. 与毕业设计的关系（Project Relevance）

为理解回测结果、审核约束和评价指标提供基础；实际指标集合和阈值待研究。

## 7. 待研究问题（Open Questions）

如何在相同成本、风险和时间范围下对比策略及智能体协作？

## 8. 学习检查（Self-check）

- 能否不看文档解释核心概念、典型工作机制及其边界？
- 能否说明本主题与相邻知识的关系，并区分通用知识、教学例子和本项目的待确认选择？

## 9. 相关知识（Related Knowledge）

- [F03：量化交易与策略基础](03-quantitative-trading-and-strategies.md)
- [F05：历史回测与仿真实盘](05-backtest-and-paper-trading.md)
- [E03：智能体测试、故障注入与实验评价](../05-engineering/03-testing-and-evaluation.md)

## 10. 参考资料（References）

- [R1] Liu, X.-Y., et al. FinRL-Meta: Market Environments and Benchmarks for Data-Driven Financial Reinforcement Learning. NeurIPS 2022. [原始入口](https://papers.neurips.cc/paper_files/paper/2022/hash/0bf54b80686d2c4dc0808c2e98d430f7-Abstract-Datasets_and_Benchmarks.html)
- [R2] Yang, X., et al. Qlib: An AI-oriented Quantitative Investment Platform. 2020, arXiv:2009.11189. [原始入口](https://arxiv.org/abs/2009.11189)
资料入口查阅日期：2026-11-28。此版为概念级综合整理，未逐篇全文精读；引用不代表每一技术细节已经逐项核验。示例均为教学假设。

## 导入变更记录

| 版本 | 日期 | 修改内容 | 审核情况 |
| --- | --- | --- | --- |
| V0.1 | 2026-11-28 | 按原相对路径导入；补充管理元信息、引用标识与链接格式，保留原专业正文 | Draft，个人学习进度未登记；内容待核验 |
