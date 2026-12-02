# F05 历史回测与仿真实盘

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

区分历史回放、模拟交易与真实资金交易，理解实验偏差。

## 2. 基本概念与背景（Concepts and Background）

历史回测（Backtesting）使用过去的行情按时间顺序模拟策略行为。仿真实盘（Paper Trading）在持续更新的市场信息环境中模拟委托与成交，不使用真实资金。历史回放也可用于检验工作流程，但不能单独替代使用当前或持续更新数据的仿真实盘。

## 3. 原理、机制与方法（Principles and Mechanisms）

回测需要时间范围、初始资金、数据快照、决策时点、成交模型、成本模型、基准及评价口径。若使用日线收盘数据生成信号，应明确其实际可用时点和下一可成交时点。仿真实盘进一步检验接口延迟、状态反馈、限流和异常。FinRL-Meta 特别关注历史样本幸存者偏差、回测过拟合及金融数据低信噪比。

## 4. 教学示例（Example）

若用当天完整收盘价生成信号，再假设可无条件按同一收盘价买入，就可能产生时序偏差。可用下一可执行时点或与真实订单截止机制一致的模拟来避免。

## 5. 优势、局限与常见误区（Limitations）

仿真成交模型不一定重现真实排队、冲击和流动性；大模型也可能记得历史事件。应记录训练截止和数据时间，避免把回测当盈利承诺。

## 6. 与毕业设计的关系（Project Relevance）

任务书明确要求历史回测与仿真实盘；实现环境、市场、接口和实验区间尚未决定。

## 7. 待研究问题（Open Questions）

如何建立时点一致的回放环境，以及如何区别策略效果和系统功能验证？

## 8. 学习检查（Self-check）

- 能否不看文档解释核心概念、典型工作机制及其边界？
- 能否说明本主题与相邻知识的关系，并区分通用知识、教学例子和本项目的待确认选择？

## 9. 相关知识（Related Knowledge）

- [F02：订单、成交与行情数据](02-orders-and-market-data.md)
- [F04：收益、风险与评价指标](04-returns-and-risk.md)
- [M02：金融时间序列、特征工程与数据泄漏](../02-machine-learning/02-financial-time-series.md)
- [E03：智能体测试、故障注入与实验评价](../05-engineering/03-testing-and-evaluation.md)

## 10. 参考资料（References）

- [R1] Liu, X.-Y., et al. FinRL-Meta: Market Environments and Benchmarks for Data-Driven Financial Reinforcement Learning. NeurIPS 2022. [原始入口](https://papers.neurips.cc/paper_files/paper/2022/hash/0bf54b80686d2c4dc0808c2e98d430f7-Abstract-Datasets_and_Benchmarks.html)
- [R2] Yang, X., et al. Qlib: An AI-oriented Quantitative Investment Platform. 2020, arXiv:2009.11189. [原始入口](https://arxiv.org/abs/2009.11189)
- [R3] scikit-learn, TimeSeriesSplit. [原始入口](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html)
资料入口查阅日期：2026-11-28。此版为概念级综合整理，未逐篇全文精读；引用不代表每一技术细节已经逐项核验。示例均为教学假设。

## 导入变更记录

| 版本 | 日期 | 修改内容 | 审核情况 |
| --- | --- | --- | --- |
| V0.1 | 2026-11-28 | 按原相对路径导入；补充管理元信息、引用标识与链接格式，保留原专业正文 | Draft，个人学习进度未登记；内容待核验 |
