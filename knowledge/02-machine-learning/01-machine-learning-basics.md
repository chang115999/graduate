# M01 机器学习与监督学习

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

掌握输入、标签、训练、验证、测试、分类和回归。

## 2. 基本概念与背景（Concepts and Background）

机器学习（Machine Learning）从数据估计映射或结构。监督学习使用样本(x,y)，分类预测离散类别或概率，回归预测连续变量；无监督学习寻找未标注结构。强化学习通过环境交互和奖励学习行为策略，与普通监督式价格预测不同。

## 3. 原理、机制与方法（Principles and Mechanisms）

模型训练最小化损失加适当正则项；验证集用于模型选择，独立测试集用于最终评估。分类可用准确率、精确率、召回率、F1和 ROC-AUC；回归可用 MAE、RMSE 等。指标应与预测目标、样本分布、误差代价相匹配。基线模型用于检验复杂方法是否具有增益。

## 4. 教学示例（Example）

使用前20日特征预测下一日涨跌是分类；预测下一日收益率是回归。即使概率预测正确率相同，若错判出现在大幅波动时，净收益仍可能不同。

## 5. 优势、局限与常见误区（Limitations）

训练误差小不等于泛化好；类别不平衡、分布变化、标签噪声都会影响结果。模型概率不一定已校准。

## 6. 与毕业设计的关系（Project Relevance）

理解机器学习策略模型的共性输入输出和评价方法，不预先指定算法。

## 7. 待研究问题（Open Questions）

本项目最终选择分类、回归、排序还是其他预测任务？如何设置可解释基线？

## 8. 学习检查（Self-check）

- 能否不看文档解释核心概念、典型工作机制及其边界？
- 能否说明本主题与相邻知识的关系，并区分通用知识、教学例子和本项目的待确认选择？

## 9. 相关知识（Related Knowledge）

- [M02：金融时间序列、特征工程与数据泄漏](02-financial-time-series.md)
- [M03：常见策略模型与模型评价](03-model-families-and-evaluation.md)
- [F03：量化交易与策略基础](../01-financial-basics/03-quantitative-trading-and-strategies.md)

## 10. 参考资料（References）

- [R1] James, G., et al. An Introduction to Statistical Learning with Applications in Python. 2023. [原始入口](https://www.statlearning.com/home)
- [R2] scikit-learn, Common pitfalls and recommended practices, §12.2. [原始入口](https://scikit-learn.org/stable/common_pitfalls.html)
资料入口查阅日期：2026-11-28。此版为概念级综合整理，未逐篇全文精读；引用不代表每一技术细节已经逐项核验。示例均为教学假设。

## 导入变更记录

| 版本 | 日期 | 修改内容 | 审核情况 |
| --- | --- | --- | --- |
| V0.1 | 2026-11-28 | 按原相对路径导入；补充管理元信息、引用标识与链接格式，保留原专业正文 | Draft，个人学习进度未登记；内容待核验 |
