# M02 金融时间序列、特征工程与数据泄漏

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

理解时间顺序、预测时点、标签构造和时序验证。

## 2. 基本概念与背景（Concepts and Background）

时间序列（Time Series）是按时间排列的观测。特征工程（Feature Engineering）从原始数据构造滞后收益、移动平均、波动等输入。数据泄漏（Data Leakage）是预测时不可用的信息进入训练、特征或评估。金融序列常具有非平稳性，历史关系可能随市场变化。

## 3. 原理、机制与方法（Principles and Mechanisms）

设决策时点为t、预测期为h：特征 x_t 只能使用截至t已经可获得的信息，标签可定义为未来区间收益 y_t= P_(t+h)/P_t−1。训练、验证和测试按时间前后划分，必要时在区间边界留出间隔以防标签重叠。标准化、缺失填补、特征筛选等只在训练区间拟合，再用于其他区间。滚动或扩展窗口用于观察不同时段效果。

## 4. 教学示例（Example）

若先对全数据计算均值与标准差，再切分训练和测试，测试分布便可能影响训练。使用未来收盘价作为当前日特征同样属于泄漏。

## 5. 优势、局限与常见误区（Limitations）

TimeSeriesSplit 的适用性受采样与标签窗口影响；多标的面板数据需同时检查同日和跨标的泄漏。复权、公告发布时间和退市样本也需核实。

## 6. 与毕业设计的关系（Project Relevance）

为后续两种模型的公平比较和回测提供数据时序意识。

## 7. 待研究问题（Open Questions）

数据源提供的时间字段是否足以重建可用信息集？预测窗口是否重叠？

## 8. 学习检查（Self-check）

- 能否不看文档解释核心概念、典型工作机制及其边界？
- 能否说明本主题与相邻知识的关系，并区分通用知识、教学例子和本项目的待确认选择？

## 9. 相关知识（Related Knowledge）

- [M01：机器学习与监督学习](01-machine-learning-basics.md)
- [M03：常见策略模型与模型评价](03-model-families-and-evaluation.md)
- [F05：历史回测与仿真实盘](../01-financial-basics/05-backtest-and-paper-trading.md)

## 10. 参考资料（References）

- [R1] scikit-learn, TimeSeriesSplit. [原始入口](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html)
- [R2] scikit-learn, Common pitfalls and recommended practices, §12.2. [原始入口](https://scikit-learn.org/stable/common_pitfalls.html)
- [R3] Liu, X.-Y., et al. FinRL-Meta: Market Environments and Benchmarks for Data-Driven Financial Reinforcement Learning. NeurIPS 2022. [原始入口](https://papers.neurips.cc/paper_files/paper/2022/hash/0bf54b80686d2c4dc0808c2e98d430f7-Abstract-Datasets_and_Benchmarks.html)
资料入口查阅日期：2026-11-28。此版为概念级综合整理，未逐篇全文精读；引用不代表每一技术细节已经逐项核验。示例均为教学假设。

## 导入变更记录

| 版本 | 日期 | 修改内容 | 审核情况 |
| --- | --- | --- | --- |
| V0.1 | 2026-11-28 | 按原相对路径导入；补充管理元信息、引用标识与链接格式，保留原专业正文 | Draft，个人学习进度未登记；内容待核验 |
