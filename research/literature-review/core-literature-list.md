# T06：推荐核心参考文献清单

版本：0.1.0｜状态：Draft｜创建/更新日期：2026-12-13

整理角色：Codex（AI辅助文献调研与引文整理）｜本人确认：未确认｜个人学习进度：未登记。

本文件是T06研究辅助记录，不是可提交的开题报告或论文正文；筛选、分级及项目关联均为Interpretation，待本人审阅，不形成Project Decision。书目事实与作者报告结果按来源分别记录；AI查阅不等于学生已读。

本次建议16篇（S6+A10）：正式发表12篇、预印本4篇、工作论文0篇；出版/阅读限制见[核验记录](literature-verification.md)，不等于全部已读或决定正式引用。

| 编号 | 等级 | 题名与正式年/类型 | 推荐理由 |
| --- | --- | --- | --- |
| [P01](core-reading-notes.md#p01) | S | TradingAgents: Multi-Agents LLM Financial Trading Framework；2024；预印本 | 直接展示金融交易角色协作，可与单智能体研究对照。 |
| [P02](core-reading-notes.md#p02) | S | FinRobot: An Open-Source AI Agent Platform for Financial Applications using Large Language Models；2024；预印本 | 与任务书中的金融工作流相关，但用于平台背景而非收益有效性证明。 |
| [P03](core-reading-notes.md#p03) | S | FinMem: A Performance-Enhanced LLM Trading Agent With Layered Memory and Character Design；2025；正式发表 | 提供单智能体及内部记忆模块的关键对照，避免把模块误判为多个智能体。 |
| [P04](core-reading-notes.md#p04) | A | AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversations；2024；正式发表 | 支撑通用对话协作机制；与金融专用系统互补，不等于框架选型。 |
| [P05](core-reading-notes.md#p05) | S | A Multimodal Foundation Agent for Financial Trading: Tool-Augmented, Diversified, and Generalist；2024；正式发表 | 多模态单智能体代表；补充记忆、反思、工具与实验设置的阅读对象。 |
| [P06](core-reading-notes.md#p06) | A | Large Language Model Agents in Finance: A Survey Bridging Research, Practice, and Real-World Deployment；2025；正式发表 | 连接金融任务与LLM研究挑战，作为领域综述而非独立实验证明。 |
| [P08](core-reading-notes.md#p08) | A | FinBen: A Holistic Financial Benchmark for Large Language Models；2024；正式发表 | 金融能力基准补充交易系统文献；不把语言任务分数等同交易收益。 |
| [P12](core-reading-notes.md#p12) | A | ReAct: Synergizing Reasoning and Acting in Language Models；2023；正式发表 | 单智能体推理与行动的基础，可区分工具使用与多智能体协作。 |
| [P14](core-reading-notes.md#p14) | S | Why Do Multi-Agent LLM Systems Fail?；2025；正式发表 | 直接支撑协作失败与验证问题，制衡只关注成功案例的偏差。 |
| [P15](core-reading-notes.md#p15) | A | AI Agents That Matter；2025；正式发表 | 成本、准确性、留出集及可复现性与任务书评价要求直接互补。 |
| [P21](core-reading-notes.md#p21) | S | Dynamic datasets and market environments for financial reinforcement learning；2024；正式发表 | 为传统量化、数据环境与回测提供期刊支撑；替代核心中重复计入P09。 |
| [P23](core-reading-notes.md#p23) | A | FinanceBench: A New Benchmark for Financial Question Answering；2023；预印本 | 金融问答证据与幻觉边界，补充只观察交易收益的盲点。 |
| [P27](core-reading-notes.md#p27) | A | AgentOps: Enabling Observability of LLM Agents；2024；预印本 | 运行可观测性与任务书追踪要求直接相关，补充交易论文的工程盲区。 |
| [P28](core-reading-notes.md#p28) | A | Evaluation and Benchmarking of LLM Agents: A Survey；2025；正式发表 | 评价目标与评价过程的二维分类，连接准确性、协作、成本与可靠性。 |
| [P30](core-reading-notes.md#p30) | A | MultiAgentBench: Evaluating the Collaboration and Competition of LLM Agents；2025；正式发表 | 把协作过程与最终成功分开，支持评价问题讨论。 |
| [P31](core-reading-notes.md#p31) | A | Collab-Overcooked: Benchmarking and Evaluating Large Language Models as Collaborative Agents；2025；正式发表 | 细粒度过程评价补充P30，帮助讨论收益指标难以识别的协作问题。 |

## 近五年与数量检查（Fact＋工作口径）

依据[学院通知](../../计算机学院（国家示范性软件学院）2027届本科生毕业设计（论文）开题通知.pdf)，参考文献不少于10篇，背景、成果及方案支撑应引用近五年相关文献。本次按2022—2026自然年筛选，16篇均在窗口；12篇有正式发表依据（P03、P04、P05、P06、P08、P12、P14、P15、P21、P28、P30、P31），即使暂不使用连续页码待直接复核的P28仍有11篇正式资料储备。预印本P01、P02、P23、P27单独标明，不用官方技术文档或P34凑数。

因此“可供本人筛选的近五年相关文献储备”达到不少于10篇；不等于已经满足最终报告的阅读、实际引用、准确引文或教师审核要求。P03核心采用2025期刊版，2024三页短文与长预印本分列、P04/P12/P15的正式入口访问、P28页码及撤稿更正复查须保留限制。正式版本优先，版本重复不另计。

## 按研究主题覆盖

| 主题 | 核心编号 | 核心外补充（不新增候选） |
| --- | --- | --- |
| 1. 传统量化交易与机器学习 | P21 | P09、P10；B01仅经典背景 |
| 2. 大语言模型在金融领域的应用 | P02、P06、P08、P23 | P07、P19、P22、P24、P25、P26 |
| 3. 金融交易智能体 | P01、P02、P03、P05、P06 | P17、P18、P20、P33；P34待核验 |
| 4. 多智能体协作机制 | P01、P02、P04、P12、P14、P30、P31 | P13、P32、P33；P11为C级状态冲突，暂缓采用 |
| 5. 智能体工程与运行可靠性 | P02、P04、P12、P14、P15、P27、P28 | P16、P29 |
| 6. 多智能体评价与交易实验方法 | P01、P03、P05、P08、P14、P15、P21、P23、P28、P30、P31 | P09、P17、P18、P19、P20、P25、P29、P32、P33 |

## 入口与使用限制

- [证据矩阵](research-evidence-matrix.md)：从具体证据位置选择可支撑的观点，不把候选研究问题写成决策。
- [阅读卡片](core-reading-notes.md)：注明实际查阅范围及建议阅读顺序；个人进度未登记。
- [GB/T 7714候选清单](reference-list-gbt7714.md)：只供引文整理，未核实字段保留标记。
- [评价与取舍](literature-classification.md)：不唯发表渠道、不过度解释收益。

## 变更记录

- 2026-12-13，0.1.0：提出16篇核心阅读组合，尚待本人筛选确认。
