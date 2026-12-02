# F03 量化交易与策略基础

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

理解预测、策略、交易信号、组合和执行之间的区别。

## 2. 基本概念与背景（Concepts and Background）

量化交易（Quantitative Trading）使用可计算的规则或模型分析市场并形成交易行为。信号（Signal）是分析输出；策略（Strategy）还需要定义何时行动、目标仓位、风险约束和执行规则。常见思想包括趋势跟踪、均值回归、横截面排序、统计套利和机器学习预测。它们并非互斥分类。

## 3. 原理、机制与方法（Principles and Mechanisms）

一般研究链路为数据准备→特征与信号→交易规则→风险约束→执行模拟→评价。趋势跟踪依赖延续假设，均值回归依赖偏离回归假设，排序策略根据标的间相对评分形成组合。机器学习输出可为概率、收益预测或排序分数；从分数到订单还需独立决策规则。

## 4. 教学示例（Example）

教学例：某模型输出上涨概率0.6，规则可以输出观察信号，但仍需考虑预测校准、交易成本、当前持仓和约束。这里不推荐任何真实交易。

## 5. 优势、局限与常见误区（Limitations）

历史规律会失效；高准确率不保证高净收益。策略选择可能受到过拟合、数据泄漏和市场冲击影响。

## 6. 与毕业设计的关系（Project Relevance）

任务书要求至少两种机器学习策略模型；本节仅梳理候选策略思想，不选定模型或交易规则。

## 7. 待研究问题（Open Questions）

应如何定义两种模型的共同预测任务，使比较公平并可复现？

## 8. 学习检查（Self-check）

- 能否不看文档解释核心概念、典型工作机制及其边界？
- 能否说明本主题与相邻知识的关系，并区分通用知识、教学例子和本项目的待确认选择？

## 9. 相关知识（Related Knowledge）

- [F02：订单、成交与行情数据](02-orders-and-market-data.md)
- [F04：收益、风险与评价指标](04-returns-and-risk.md)
- [M01：机器学习与监督学习](../02-machine-learning/01-machine-learning-basics.md)

## 10. 参考资料（References）

- [R1] Yang, X., et al. Qlib: An AI-oriented Quantitative Investment Platform. 2020, arXiv:2009.11189. [原始入口](https://arxiv.org/abs/2009.11189)
- [R2] Liu, X.-Y., et al. FinRL-Meta: Market Environments and Benchmarks for Data-Driven Financial Reinforcement Learning. NeurIPS 2022. [原始入口](https://papers.neurips.cc/paper_files/paper/2022/hash/0bf54b80686d2c4dc0808c2e98d430f7-Abstract-Datasets_and_Benchmarks.html)
- [R3] James, G., et al. An Introduction to Statistical Learning with Applications in Python. 2023. [原始入口](https://www.statlearning.com/home)
资料入口查阅日期：2026-11-28。此版为概念级综合整理，未逐篇全文精读；引用不代表每一技术细节已经逐项核验。示例均为教学假设。

## 导入变更记录

| 版本 | 日期 | 修改内容 | 审核情况 |
| --- | --- | --- | --- |
| V0.1 | 2026-11-28 | 按原相对路径导入；补充管理元信息、引用标识与链接格式，保留原专业正文 | Draft，个人学习进度未登记；内容待核验 |
