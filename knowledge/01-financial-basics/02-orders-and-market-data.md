# F02 订单、成交与行情数据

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

区分报价、成交、订单和持仓；认识数据时间语义。

## 2. 基本概念与背景（Concepts and Background）

订单（Order）是交易委托，成交（Fill）是订单部分或全部被执行的结果。市价单（Market Order）优先寻求成交而不保证价格；限价单（Limit Order）约束价格但不保证成交；止损触发类订单的实际行为依场所规则而异。OHLCV 分别表示开、高、低、收与成交量；盘口数据包含买卖报价、数量等信息。

## 3. 原理、机制与方法（Principles and Mechanisms）

订单通常经历提交、接受、部分成交、全部成交、取消或拒绝等状态（具体名称依接口）。行情应记录交易标的、时间戳、时区、频率、来源、价格调整口径和可用时间。交易时刻与数据发布时刻不是同一概念；回放只能使用当时已经可获得的信息。

## 4. 教学示例（Example）

假设最优卖价为10.01、买价为10.00，价差为0.01。提交买入限价10.00并不意味着立即成交。10股若先成交4股，应按实际成交更新持仓而非直接记10股。

## 5. 优势、局限与常见误区（Limitations）

K线不能完整重建盘中成交顺序；收盘价不保证是可执行价格。数据缺失、复权口径及跨时区对齐错误可能改变实验结论。

## 6. 与毕业设计的关系（Project Relevance）

理解未来数据接入与仿真验证的基本业务语义；不指定任何实际交易接口。

## 7. 待研究问题（Open Questions）

候选数据源能否提供可靠的历史时点信息与模拟订单状态？

## 8. 学习检查（Self-check）

- 能否不看文档解释核心概念、典型工作机制及其边界？
- 能否说明本主题与相邻知识的关系，并区分通用知识、教学例子和本项目的待确认选择？

## 9. 相关知识（Related Knowledge）

- [F01：金融市场与参与者](01-financial-market.md)
- [F03：量化交易与策略基础](03-quantitative-trading-and-strategies.md)
- [F05：历史回测与仿真实盘](05-backtest-and-paper-trading.md)

## 10. 参考资料（References）

- [R1] U.S. SEC, Investor.gov, Understanding Order Types（页面更新 2026-08-18）. [原始入口](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-14)
- [R2] Liu, X.-Y., et al. FinRL-Meta: Market Environments and Benchmarks for Data-Driven Financial Reinforcement Learning. NeurIPS 2022. [原始入口](https://papers.neurips.cc/paper_files/paper/2022/hash/0bf54b80686d2c4dc0808c2e98d430f7-Abstract-Datasets_and_Benchmarks.html)
资料入口查阅日期：2026-11-28。此版为概念级综合整理，未逐篇全文精读；引用不代表每一技术细节已经逐项核验。示例均为教学假设。

## 导入变更记录

| 版本 | 日期 | 修改内容 | 审核情况 |
| --- | --- | --- | --- |
| V0.1 | 2026-11-28 | 按原相对路径导入；补充管理元信息、引用标识与链接格式，保留原专业正文 | Draft，个人学习进度未登记；内容待核验 |
