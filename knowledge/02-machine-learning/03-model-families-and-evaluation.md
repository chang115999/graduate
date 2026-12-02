# M03 常见策略模型与模型评价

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

了解线性、树集成和序列模型的不同归纳假设。

## 2. 基本概念与背景（Concepts and Background）

线性/逻辑回归适合建立可解释基线；随机森林通过多树聚合降低单树不稳定性；梯度提升树（Gradient Boosted Trees）逐步叠加树以优化损失，XGBoost 是常见实现。长短期记忆网络（LSTM）利用门控状态处理序列；Transformer 利用注意力机制建立序列位置间关系。

## 3. 原理、机制与方法（Principles and Mechanisms）

不同模型的数据形态不同：表格模型通常接收固定长度的特征向量；序列模型可接收历史窗口。比较时统一标的、时间区间、目标、特征可用范围、交易约束及成本；报告预测指标和独立交易指标。模型版本、超参数、预处理和随机种子应记录。

## 4. 教学示例（Example）

同一预测任务下，线性模型可以是基线，树集成和序列模型是候选对照；使用同一测试时段，并记录训练耗时和推理耗时。此例不构成选型结论。

## 5. 优势、局限与常见误区（Limitations）

复杂模型可能在小样本下过拟合；LSTM 和 Transformer 并不必然优于树模型。预测概率、排序分数和买卖决策不能混用。

## 6. 与毕业设计的关系（Project Relevance）

任务书要求接入至少两种机器学习策略模型，具体模型待数据和预算验证。

## 7. 待研究问题（Open Questions）

是否需要单独比较模型准确性、训练资源以及交易效果？

## 8. 学习检查（Self-check）

- 能否不看文档解释核心概念、典型工作机制及其边界？
- 能否说明本主题与相邻知识的关系，并区分通用知识、教学例子和本项目的待确认选择？

## 9. 相关知识（Related Knowledge）

- [M01：机器学习与监督学习](01-machine-learning-basics.md)
- [M02：金融时间序列、特征工程与数据泄漏](02-financial-time-series.md)
- [F04：收益、风险与评价指标](../01-financial-basics/04-returns-and-risk.md)

## 10. 参考资料（References）

- [R1] James, G., et al. An Introduction to Statistical Learning with Applications in Python. 2023. [原始入口](https://www.statlearning.com/home)
- [R2] XGBoost 3.4.2 documentation, Introduction to Boosted Trees. [原始入口](https://xgboost.readthedocs.io/en/stable/tutorials/model.html)
- [R3] Vaswani, A., et al. Attention Is All You Need. 2017. [原始入口](https://arxiv.org/abs/1706.03762)
资料入口查阅日期：2026-11-28。此版为概念级综合整理，未逐篇全文精读；引用不代表每一技术细节已经逐项核验。示例均为教学假设。

## 导入变更记录

| 版本 | 日期 | 修改内容 | 审核情况 |
| --- | --- | --- | --- |
| V0.1 | 2026-11-28 | 按原相对路径导入；补充管理元信息、引用标识与链接格式，保留原专业正文 | Draft，个人学习进度未登记；内容待核验 |
