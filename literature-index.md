# 毕业设计候选参考文献索引

- 课题：基于多智能体协同的量化交易系统设计与开发
- 检索日期：2026-11-28
- 更新日期：2026-12-13（T06逐篇核验、分级与核心筛选建议）
- 状态：Draft（候选文献及初步阅读索引，尚未完成全文精读与本人确认）
- 用途：供本人学习与 Codex 获取研究背景，不作为开题报告正文，不代表技术选型决策。
- 学院要求：参考文献不少于10篇，背景、研究成果和方案支撑应引用近五年相关文献。AI 仅用于文献调研、数据处理、引文整理等辅助工作；本人独立撰写正式报告与论文，并单独说明 AI 辅助使用情况。
- 候选主表现有34条记录（P01—P29保留编号，R05新增P30—P34），首次公开或正式发表年份为2022—2026年；另列经典背景B01（Qlib，2020），不计入近五年核心参考文献数量。候选数量不等于已选核心文献数。优先引用正式发表版本；预印本不可标记为已同行评审；P09和P21存在扩展关系，不作为两项独立验证证据重复加权，最终计数按学院要求及本人筛选结果确认。

## T06核验与筛选（2026-12-13）

版本：T06 0.1.0｜状态：Draft｜本人确认：未确认｜个人学习进度：未登记。

保留P01—P34原编号与主表前六列原候选信息，新增T06分级和核验列；原列不等于最新规范著录，差异以[逐篇原信息—核验结果对照](research/literature-review/literature-verification.md)为准，旧归档段落仍表示当时检查范围。P04题名、P13作者版本差异等未静默覆盖。

34条均建立核验记录：基础来源核对25条，部分待核实9条（P03、P04、P10、P11、P12、P15、P25、P28、P34）。正式发表记录21条（7条有直接访问/字段限制，另P11状态冲突，非均可正常采用）、预印本12条、工作论文1条；不表示34条已全部完成全文、首次公开时间及撤稿/更正核验。独立撤稿/更正检索仍未闭合。P34近似arXiv仅为版本去重线索，不扩充候选池。

推荐S6、A10，共16篇核心（12正式、4预印本）；B16、C2。按2022—2026自然年工作口径，核心资料储备达到不少于10篇近五年相关文献，最终阅读、引用和学院审核须本人完成，不将预印本、官方文档或工作论文混计为正式论文。

- [真实性、版本与访问记录](research/literature-review/literature-verification.md)
- [四级评价及取舍](research/literature-review/literature-classification.md)
- [16篇推荐核心清单](research/literature-review/core-literature-list.md)
- [研究主题与具体证据矩阵](research/literature-review/research-evidence-matrix.md)
- [GB/T 7714—2015候选引文](research/literature-review/reference-list-gbt7714.md)
- [16张简要阅读卡片及顺序](research/literature-review/core-reading-notes.md)

以上均为AI辅助调研与引文整理记录，非本人已读证明、最终引用决定或研究目标/技术路线确认。P03新增关联2025 IEEE期刊版且核心优先引用；P11出版状态冲突，暂列C但不认定已撤稿。T06完成后停止，不自动进入T07。

## 文献索引

| ID | 作者（首作者及必要合作者） | 论文原名 | 年份与出处 | 初步调研方向 | 原文入口 | T06分级 | T06核验与修订（原列保留） |
|---|---|---|---|---|---|---|---|
| P01 | Xiao Y, Sun E, Luo D, Wang W | TradingAgents: Multi-Agents LLM Financial Trading Framework | 2024, arXiv:2412.20138 | 金融多智能体协作 | [arXiv](https://arxiv.org/abs/2412.20138) | S | [基础来源已核实](research/literature-review/literature-verification.md#p01)；完整作者、首发/正式年与边界见记录 |
| P02 | Yang H, Zhang B, Wang N, et al. | FinRobot: An Open-Source AI Agent Platform for Financial Applications using Large Language Models | 2024, arXiv:2405.14767（白皮书） | 金融智能体平台 | [arXiv](https://arxiv.org/abs/2405.14767) | S | [基础来源已核实](research/literature-review/literature-verification.md#p02)；完整作者、首发/正式年与边界见记录 |
| P03 | Yu Y, Li H, Chen Z, et al. | FinMem: A Performance-Enhanced LLM Trading Agent with Layered Memory and Character Design | 2024, Proceedings of the AAAI Symposium Series, 3(1):595–597；预印本2023 | 记忆与交易智能体 | [正式版本](https://doi.org/10.1609/aaaiss.v3i1.31290)；[预印本](https://arxiv.org/abs/2311.13743) | S | [部分待核实](research/literature-review/literature-verification.md#p03)；核心优先2025 IEEE期刊版，DOI:10.1109/TBDATA.2025.3593370；2024原短文及不同作者表保留 |
| P04 | Wu Q, Bansal G, Zhang J, et al. | AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation | 2024, COLM；预印本2023 | 通用多智能体协作 | [发表信息](https://www.microsoft.com/en-us/research/publication/autogen-enabling-next-gen-llm-applications-via-multi-agent-conversation-framework/)；[预印本](https://arxiv.org/abs/2308.08155) | A | [部分待核实](research/literature-review/literature-verification.md#p04)；正式题名末词为Conversations（复数） |
| P05 | Zhang W, Zhao L, Xia H, et al. | A Multimodal Foundation Agent for Financial Trading: Tool-Augmented, Diversified, and Generalist | 2024, ACM SIGKDD | 多模态金融智能体 | [正式版本](https://doi.org/10.1145/3637528.3671801)；[预印本](https://arxiv.org/abs/2402.18485) | S | [基础来源已核实](research/literature-review/literature-verification.md#p05)；完整作者、首发/正式年与边界见记录 |
| P06 | Dong Y, Wu F, Zhang K, et al. | Large Language Model Agents in Finance: A Survey Bridging Research, Practice, and Real-World Deployment | 2025, Findings of EMNLP, 17889–17907 | 金融智能体综述 | [ACL](https://aclanthology.org/2025.findings-emnlp.972/) | A | [基础来源已核实](research/literature-review/literature-verification.md#p06)；完整作者、首发/正式年与边界见记录 |
| P07 | Yang H, Liu X Y, Wang C D | FinGPT: Open-Source Financial Large Language Models | 2023, arXiv:2306.06031 | 金融大模型与数据 | [arXiv](https://arxiv.org/abs/2306.06031) | B | [基础来源已核实](research/literature-review/literature-verification.md#p07)；完整作者、首发/正式年与边界见记录 |
| P08 | Xie Q, Han W, Chen Z, et al. | FinBen: A Holistic Financial Benchmark for Large Language Models | 2024, NeurIPS | 金融能力评测 | [正式版本](https://proceedings.nips.cc/paper_files/paper/2024/hash/adb1d9fa8be4576d28703b396b82ba1b-Abstract-Datasets_and_Benchmarks_Track.html) | A | [基础来源已核实](research/literature-review/literature-verification.md#p08)；完整作者、首发/正式年与边界见记录 |
| P09 | Liu X Y, Xia Z, Rui J, et al. | FinRL-Meta: Market Environments and Benchmarks for Data-Driven Financial Reinforcement Learning | 2022, NeurIPS | 市场环境、回测偏差与可复现性；P21为其后续更新、扩展期刊研究 | [正式版本](https://papers.neurips.cc/paper_files/paper/2022/hash/0bf54b80686d2c4dc0808c2e98d430f7-Abstract-Datasets_and_Benchmarks.html) | B | [基础来源已核实](research/literature-review/literature-verification.md#p09)；arXiv:2211.03107；与P21扩展关系 |
| P10 | Li T, Liu Z, Shen Y, et al. | MASTER: Market-Guided Stock Transformer for Stock Price Forecasting | 2024, AAAI, 162–170 | 机器学习股票预测 | [DOI](https://doi.org/10.1609/aaai.v38i1.27767)；[索引](https://mlanthology.org/aaai/2024/li2024aaai-master/) | B | [部分待核实](research/literature-review/literature-verification.md#p10)；完整作者、首发/正式年与边界见记录 |
| P11 | Wang L, Ma C, Feng X, et al. | A survey on large language model based autonomous agents | 2024, Frontiers of Computer Science, 18:186345 | Agent基础综述 | [正式版本](https://doi.org/10.1007/s11704-024-40231-1) | C | [部分待核实](research/literature-review/literature-verification.md#p11)；HEP疑似撤稿模板与Springer未标记状态冲突；未确认撤稿，暂缓引用 |
| P12 | Yao S, Zhao J, Yu D, et al. | ReAct: Synergizing Reasoning and Acting in Language Models | 2023, ICLR | 推理、行动与外部工具 | [OpenReview](https://openreview.net/forum?id=WE_vluYUL-X) | A | [部分待核实](research/literature-review/literature-verification.md#p12)；完整作者、首发/正式年与边界见记录 |
| P13 | Hong S, Zhuge M, Chen J, et al. | MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework | 2024, ICLR | 标准化协作流程 | [正式版本](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6507b115562bb0a305f1958ccc87355a-Abstract-Conference.html) | B | [基础来源已核实](research/literature-review/literature-verification.md#p13)；正式版/预印本完整作者表不同，见核验记录 |
| P14 | Cemri M, Pan M Z, Yang S, et al. | Why Do Multi-Agent LLM Systems Fail? | 2025, NeurIPS | 协作失败分类 | [arXiv](https://arxiv.org/abs/2503.13657)；[正式版本](https://papers.nips.cc/paper_files/paper/2025/hash/b1041e52d3be19f0a9bc491657488e4a-Abstract-Datasets_and_Benchmarks_Track.html) | S | [基础来源已核实](research/literature-review/literature-verification.md#p14)；完整作者、首发/正式年与边界见记录 |
| P15 | Kapoor S, Stroebl B, Siegel Z S, et al. | AI Agents That Matter | 2025, Transactions on Machine Learning Research | 成本、准确性与可复现性 | [arXiv](https://arxiv.org/abs/2407.01502)；[发表信息](https://collaborate.princeton.edu/en/publications/ai-agents-that-matter/) | A | [部分待核实](research/literature-review/literature-verification.md#p15)；完整作者、首发/正式年与边界见记录 |
| P16 | Wu Z, Liu X, Zhang X, et al. | MCPMark: A Benchmark for Stress-Testing Realistic and Comprehensive MCP Use | 2025, arXiv:2509.24002 | MCP工具调用评测 | [arXiv](https://arxiv.org/abs/2509.24002) | B | [基础来源已核实](research/literature-review/literature-verification.md#p16)；完整作者、首发/正式年与边界见记录 |
| P17 | Chen Y, Yao Z, Liu Y, et al. | StockBench: Can LLM Agents Trade Stocks Profitably In Real-world Markets? | 2025, arXiv:2510.02209 | 连续交易评价 | [arXiv](https://arxiv.org/abs/2510.02209)；[项目](https://stockbench.github.io/) | B | [基础来源已核实](research/literature-review/literature-verification.md#p17)；完整作者、首发/正式年与边界见记录 |
| P18 | Qian L, Peng X, Wang Y, et al. | When Agents Trade: Live Multi-Market Trading Benchmark for LLM Agents | 2025, arXiv:2510.11695 | 实时多市场交易基准 | [arXiv](https://arxiv.org/abs/2510.11695) | B | [基础来源已核实](research/literature-review/literature-verification.md#p18)；完整作者、首发/正式年与边界见记录 |
| P19 | Ma T, Du J, Huang W, et al. | Agent Trading Arena: A Study on Numerical Understanding in LLM-Based Agents | 2025, Findings of EMNLP, 5496–5514 | 数值理解与交易仿真 | [ACL](https://aclanthology.org/2025.findings-emnlp.294/) | B | [基础来源已核实](research/literature-review/literature-verification.md#p19)；完整作者、首发/正式年与边界见记录 |
| P20 | Zhu T, Zhao W, Sun R, et al. | From Knowing to Doing: A Memory-Controlled Benchmark for LLM Trading Agents on Stock Markets | 2026, arXiv:2605.28359 | 历史知识泄漏与收益评价 | [arXiv](https://arxiv.org/abs/2605.28359) | B | [基础来源已核实](research/literature-review/literature-verification.md#p20)；完整作者、首发/正式年与边界见记录 |
| P21 | Liu X Y, Xia Z, Yang H, et al. | Dynamic datasets and market environments for financial reinforcement learning | 2024, Machine Learning, 113:2795–2839；2024-02-26正式发表；DOI:10.1007/s10994-023-06511-w | FinRL-Meta动态数据与市场环境；P09的更新、扩展期刊研究，非独立重复验证；Draft，待读全文 | [DOI](https://doi.org/10.1007/s10994-023-06511-w)；[出版社页面](https://link.springer.com/article/10.1007/s10994-023-06511-w) | S | [基础来源已核实](research/literature-review/literature-verification.md#p21)；2024正式发表，DOI中的2023非正式年 |
| P22 | Wu S, Irsoy O, Lu S, et al. | BloombergGPT: A Large Language Model for Finance | 2023，预印本，arXiv:2303.17564；本次核对页面为v3 | 金融领域模型与混合语料；不以预印本入口认定正式发表 | [arXiv](https://arxiv.org/abs/2303.17564) | B | [基础来源已核实](research/literature-review/literature-verification.md#p22)；完整作者、首发/正式年与边界见记录 |
| P23 | Islam P, Kannappan A, Kiela D, et al. | FinanceBench: A New Benchmark for Financial Question Answering | 2023，预印本，arXiv:2311.11944v1 | 金融问答、证据与检索可靠性；作者结果不代表当代模型排名 | [arXiv](https://arxiv.org/abs/2311.11944)；[HTML](https://arxiv.org/html/2311.11944) | A | [基础来源已核实](research/literature-review/literature-verification.md#p23)；完整作者、首发/正式年与边界见记录 |
| P24 | Chen Z, Li S, Smiley C, et al. | ConvFinQA: Exploring the Chain of Numerical Reasoning in Conversational Finance Question Answering | 2022，正式会议论文，EMNLP:6279–6292；DOI:10.18653/v1/2022.emnlp-main.421 | 多轮金融问答与数值推理；论文与代码入口分别管理 | [ACL](https://aclanthology.org/2022.emnlp-main.421/)；[DOI](https://doi.org/10.18653/v1/2022.emnlp-main.421) | B | [基础来源已核实](research/literature-review/literature-verification.md#p24)；完整作者、首发/正式年与边界见记录 |
| P25 | Lopez-Lira A, Tang Y | Can ChatGPT Forecast Stock Price Movements? Return Predictability and Large Language Models | 原稿书目：2026，正式期刊论文，Journal of Financial Economics, 184:104335，DOI:10.1016/j.jfineco.2026.104335；本次出版社访问受限，出版元数据待复核；预印本2023首发，v6修订于2025-10-28 | 新闻与收益预测；DOI与arXiv:2304.07619关联为同一候选，不重复计数，不以统计关系推定可交易收益 | [DOI](https://doi.org/10.1016/j.jfineco.2026.104335)；[arXiv v6](https://arxiv.org/abs/2304.07619v6) | B | [部分待核实](research/literature-review/literature-verification.md#p25)；官方搜索元数据相符；正文及完整出版页仍受限 |
| P26 | Nimase O, Li Z, Wei X, et al. | FinanceLLM: A Survey of Large Language Models in Finance | 2026，正式会议论文，Findings of EMNLP:48501–48514；DOI:10.18653/2026.findings-emnlp.2265 | 金融LLM综述；补充候选，未深入研究，不据此选择技术路线 | [ACL](https://aclanthology.org/2026.findings-emnlp.2265/)；[DOI](https://doi.org/10.18653/2026.findings-emnlp.2265) | B | [基础来源已核实](research/literature-review/literature-verification.md#p26)；完整作者、首发/正式年与边界见记录 |
| P27 | Dong L, Lu Q, Zhu L | AgentOps: Enabling Observability of LLM Agents | 2024，预印本，arXiv:2411.05285；本次核对v2 | 智能体生命周期可观测性分类；按本次取得的预印本登记，不自动认定正式发表 | [arXiv](https://arxiv.org/abs/2411.05285) | A | [基础来源已核实](research/literature-review/literature-verification.md#p27)；arXiv与HTML排版日期差异待核实 |
| P28 | Mohammadi M, Li Y, Lo J, Yip W | Evaluation and Benchmarking of LLM Agents: A Survey | 2025，正式会议论文书目：KDD V.2:6129–6139（原稿信息，卷页待出版社复核）；DOI:10.1145/3711896.3736570；对应预印本arXiv:2507.21504 | 智能体评价目标与过程；arXiv确认题名、作者及关联ACM DOI，出版社页面403；两入口只计一条 | [DOI](https://doi.org/10.1145/3711896.3736570)；[arXiv](https://arxiv.org/abs/2507.21504) | A | [部分待核实](research/literature-review/literature-verification.md#p28)；HTML确认KDD抬头及DOI；连续页码待直接复核 |
| P29 | Cao Z, Zhu H, Wang Y, et al. | Trial by Trace: Benchmarking AI Agent Harnesses for Reliability and Failure Attribution | 2026年预印本，arXiv:2610.32285v1，2026-10-23首发；不得视为正式发表论文 | Harness可靠性与失败归因的前沿研究线索；非已确立行业标准，作者实验不等于本项目实测 | [arXiv](https://arxiv.org/abs/2610.32285) | B | [基础来源已核实](research/literature-review/literature-verification.md#p29)；完整作者、首发/正式年与边界见记录 |
| P30 | Zhu K, Du H, Hong Z, et al. | MultiAgentBench: Evaluating the Collaboration and Competition of LLM Agents | 2025，正式会议论文，ACL:8580–8622；DOI:10.18653/v1/2025.acl-long.421 | 通用多智能体协作与竞争评价；不作为金融场景效果的直接证明 | [ACL](https://aclanthology.org/2025.acl-long.421/)；[DOI](https://doi.org/10.18653/v1/2025.acl-long.421) | A | [基础来源已核实](research/literature-review/literature-verification.md#p30)；完整作者、首发/正式年与边界见记录 |
| P31 | Sun H, Zhang S, Niu L, et al. | Collab-Overcooked: Benchmarking and Evaluating Large Language Models as Collaborative Agents | 2025，正式会议论文，EMNLP:4922–4951；DOI:10.18653/v1/2025.emnlp-main.249 | 交互任务的细粒度协作过程评价；不是金融交易专用基准 | [ACL](https://aclanthology.org/2025.emnlp-main.249/)；[DOI](https://doi.org/10.18653/v1/2025.emnlp-main.249) | A | [基础来源已核实](research/literature-review/literature-verification.md#p31)；完整作者、首发/正式年与边界见记录 |
| P32 | Zhang Y, Liu F, Shan Y, et al. | SILO-BENCH: A Scalable Environment for Evaluating Distributed Coordination in Multi-Agent LLM Systems | 2026，正式会议论文，ACL:29379–29398；DOI:10.18653/v1/2026.acl-long.1354 | 分布式信息下的多智能体协调评价；不自动转为本项目评价方案 | [ACL](https://aclanthology.org/2026.acl-long.1354/)；[DOI](https://doi.org/10.18653/v1/2026.acl-long.1354) | B | [基础来源已核实](research/literature-review/literature-verification.md#p32)；完整作者、首发/正式年与边界见记录 |
| P33 | Nguyen P, Pham T | Toward Reliable Evaluation of LLM-Based Financial Multi-Agent Systems: Taxonomy, Coordination Primacy, and Cost Awareness | 2026，arXiv预印本，arXiv:2603.27539v1；2026-03-29首发 | 金融多智能体评价分类与成本意识；Coordination Primacy Hypothesis是待验证假设。页面注明PAKDD 2026 DMO-FinTech Workshop接收，本次未核对正式出版记录，仍按预印本登记 | [arXiv](https://arxiv.org/abs/2603.27539) | B | [基础来源已核实](research/literature-review/literature-verification.md#p33)；完整作者、首发/正式年与边界见记录 |
| P34 | Xia Y, You P, Wang T, et al. | Agentic Trading: When Large Language Model Agents Meet Financial Markets | 2026，SSRN工作论文，abstract ID:7270343，2026-08-12发布；本次未取得DOI或arXiv标识 | 交易智能体研究的可比性与可复现性；仅核对SSRN官方搜索可见元数据、摘要，非正式同行评审论文，未阅读全文 | [SSRN](https://ssrn.com/abstract=7270343) | C | [部分待核实](research/literature-review/literature-verification.md#p34)；与arXiv:2605.19337近似记录身份待核实 |

## R05去重、类型与确认边界

2026-11-28按DOI、去版本后缀的arXiv编号、SSRN ID及规范化题名核对原有P01—P29和B01。五项均未命中已有条目，故续编号P30—P34；已有研究不重编号、不重复新增。无标识时按题名和作者核对，不编造缺失的DOI或arXiv编号；同一研究的正式版、预印本和其他入口不重复计数。

P30—P32通过ACL Anthology核对题名、作者、年份、页码及DOI，登记为正式会议论文。P33通过arXiv核对题名、两位作者、首发时间与摘要，仍登记为预印本，不能将其协调机制假设写成实证结论。P34为SSRN工作论文；直接页面返回访问限制，通过SSRN官方搜索结果核对题名、作者、发布日和摘要，未获取全文，不能作为正式同行评审论文。本次未重新逐句审核R05全部研究判断或复现实验。

五条候选均为Draft、个人学习进度未登记。它们用于支持[R05研究分析](research/topic-notes/R05-project-positioning-and-scope.md)，不表示学生已确认最终研究定位、研究问题、研究范围或实验方案。最终核心引用数量须经本人阅读、筛选和学院要求核对，不以候选总数替代。

## R04去重与资料类型

2026-11-28对照既有P01—P26及B01，按DOI、去版本后缀的arXiv编号及规范化题名核对，三项均未命中已有条目，因此继续编号P27—P29。P28的正式论文DOI和预印本关联为同一记录；P27 AgentOps论文不与同名工程产品混淆。三条均保持Draft，个人学习进度未登记，不表示全文已读或本人已掌握。

| 类型 | R04代表资料 | 管理与证据边界 |
| --- | --- | --- |
| 正式发表论文 | P28评价综述的KDD 2025书目 | 已核对arXiv题名、作者及关联ACM DOI；DOI和ACM页面403，卷页保留原稿信息并标待复核，不声称已读正式全文 |
| 预印本 | P27 AgentOps（2024）；P29 Trial by Trace（2026） | 核对arXiv题名、作者及版本；arXiv DOI不等于同行评审或正式出版，P29明确不能列作正式论文 |
| 官方协议 | MCP Specification 2026-07-28、架构及发布说明 | 协议行为依据，非学术论文；不是项目已选实现版本，不增加论文数量 |
| 官方技术文档与工程文章 | Microsoft Harness、OpenAI Agents文档与Harness文章、Anthropic工程文章、OpenTelemetry GenAI语义约定 | 具体产品、工程实践或语义约定，非正式发表学术论文；动态页面与实现边界保留 |
| 行业安全指南 | OWASP Top 10 for Agentic Applications 2026 | 风险识别与实践参考，不是同行评审论文或金融系统认证 |
| 政府机构风险管理资料 | NIST AI 600-1（2024） | 官方生成式AI风险管理Profile；有DOI也不因此归为学术论文，不与OWASP混为同一发布主体 |

资料链接及核查范围见[R04归档记录](research/topic-notes/R04-agent-engineering-and-reliability.md)。除三项学术候选的题名、作者、标识及基本分类检查外，不声称已重新审查R04全部官方技术材料或所有实验数字；技术分析、指标建议与研究假设均非Project Decision。未执行源码阅读、部署、实测、选型或业务开发。

## R02去重与资料类型

对照现有条目时，DOI统一小写并去除链接前缀和尾部标点；arXiv编号去掉`abs/`、`html/`与`vN`版本后缀；论文标题统一大小写、空白及标点后比较，另核对作者。不同入口、HTML/PDF和修订版本不重复计数。标题相近但研究对象不同不自动合并；不存在的标识不自行编造。

| R02来源 | 去重结果 | 类型与处理 |
| --- | --- | --- |
| S1：2025金融智能体综述 | 复用P06，标题及ACL入口匹配 | 正式论文，不新增 |
| S4：FinGPT | 复用P07，arXiv:2306.06031及标题匹配 | 按现有预印本条目复用；不因项目开源而认定正式论文版本 |
| S5、S5a：FinBen | 复用P08，标题、正式会议入口与arXiv:2402.12659关联 | 正式论文及其预印本/HTML入口，不新增 |
| S2：BloombergGPT | 新增P22；可用标识与标题未命中既有条目 | 预印本 |
| S6：FinanceBench | 新增P23；可用标识与标题未命中既有条目 | 预印本 |
| S7：ConvFinQA | 新增P24；DOI与标题未命中既有条目 | 正式会议论文 |
| S8、S8a、S8b：新闻预测研究 | 新增P25；作者及规范化标题关联DOI和arXiv，不将两版本各计一篇 | 原稿为正式期刊书目；本次出版元数据待复核，arXiv修订信息已核对；RePEc是书目索引，不是另一篇论文 |
| S11：FinanceLLM | 新增P26；DOI与标题未命中既有条目 | 正式会议Findings论文 |

以下资料仅作辅助证据，不计入26条候选论文主表数量；论文、机构公告与同名开源项目是不同资料对象。

| 类型 | R02资料 | 可支持的范围与限制 |
| --- | --- | --- |
| 机构报告 | S10：FSB《The Financial Stability Implications of Artificial Intelligence》（2024）及其发布页 | 行业应用与风险背景，非同行评审论文、非交易盈利证据；[官方入口](https://www.fsb.org/2024/11/fsb-assesses-the-financial-stability-implications-of-artificial-intelligence/) |
| 官方技术文档 | S9：SEC EDGAR API | 数据接口与访问规则说明，不代表已选定市场或数据源；[官方入口](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) |
| 项目方公告 | S3：Bloomberg官方发布 | 项目背景说明，不替代P22论文证据 |
| 开源项目与资源 | S4a/S4b：FinGPT仓库与Hugging Face，S5b：FinBen仓库，S6a：FinanceBench仓库，S7a：ConvFinQA仓库 | 项目、代码、模型或数据入口，不作为额外论文计数，不推断运行效果或数据许可；具体链接见[R02来源索引](research/topic-notes/R02-financial-large-language-models.md) |
| 书目索引 | S8b：RePEc | 辅助查找出版信息，不替代出版社最终版本，不构成独立研究成果 |

本次五条新增均为Draft，个人学习进度未登记，不记录为已读完或已掌握。核查范围是题名、作者、标识及资料类别；P25正式出版元数据访问限制已显式保留，未逐句审核原稿所有实验结果。预印本的arXiv DOI仅是标识，不代表正式期刊或会议发表。

## 版本关系与经典背景

P21于2024年正式发表于《Machine Learning》，DOI中的“023”不作为发表年份依据。2026-11-28核对出版社元数据、摘要及可见附录：摘要说明其为FinRL-Meta更新版本，附录“Usage”明确列出NeurIPS 2022会议版（P09）。据此按同一研究线的后续更新、扩展期刊研究关联记录；本次未逐段比较两篇全文，新增内容、实验差异和贡献边界仍待核验。不将二者当作相互独立的验证来源重复加权，也不自动把21条候选记录记为21项独立研究成果。

| ID | 作者 | 论文原名 | 年份与出处 | 用途与计数边界 | 原文入口 |
| --- | --- | --- | --- | --- | --- |
| B01 | Yang X, Liu W, Zhou D, Bian J, Liu T-Y | Qlib: An AI-oriented Quantitative Investment Platform | 2020, arXiv:2009.11189 | 经典背景资料；不计入近五年核心参考文献数量；Draft，待读全文，不代表选用Qlib | [原始论文](https://arxiv.org/abs/2009.11189) |

对应专项记录：[R01传统量化交易系统调研](research/topic-notes/R01-traditional-quantitative-trading-systems.md)。Qlib及其他工程官网、文档、仓库可以支持能力说明，但不替代符合学院要求的近期学术参考文献。

## 建议阅读顺序（非最终引用清单）

1. 全局认知：P06、P11。
2. 与课题直接相关的系统：P01、P05、P02、P03、P04。
3. 交易与机器学习基础：P09及扩展研究P21、P10、P07、P08；需要工作流背景时补读B01，B01不计入近期核心数量。
4. 通用智能体与协作：P12、P13。
5. 可靠性与工程评价：P14、P15、P16。
6. 前沿交易评价：P17、P18、P19、P20。

## 补充官方资料（不计入候选学术文献主表数量）

- [MCP 官方 2026-07-28 规范发布说明](https://blog.modelcontextprotocol.io/posts/2026-07-28/)。正式开发前重新核对实际采用的协议版本。
- [MCP 官方 Python SDK 文档](https://py.sdk.modelcontextprotocol.io/)。此链接仅为调研入口，不代表选定 Python SDK。

## 后续阅读记录模板

每篇文献记录：论文版本、作者、出处、研究问题、方法、数据与实验设置、结果、局限、与本课题的关联、个人疑问、原文页码、阅读状态。区分作者结论与个人解释；未经核实的说法不得作为事实。所有条目目前均为待精读。

## 核验限制

本轮主要核对公开论文元数据、摘要与发表信息，并未逐篇精读、复现实验或验证作者全部结论。P10 的出版社页面和 P12 的 OpenReview 页面本次访问受限，已参考学术索引核对基本信息，正式引用前需再次核实。arXiv 条目未核实有无更新的正式发表版本；同一论文的预印本与正式版只计一篇。正式参考文献请在本人阅读后按学院模板要求（例如 GB/T 7714，如适用）从出版方导出或复核完整书目信息。

2026-11-28归档补充：P21的DOI直接跳转在本次工具中失败，但出版社标准文章页面可访问；已核对题名、作者、卷页、正式发表日期和上述研究关系，未获取完整订阅正文。B01核对arXiv题名、作者和2020首发年份。两条仍为Draft，个人学习进度未登记；本次不重新审核P01—P20其余内容。

## 变更记录

| 日期 | 变更 | 状态 |
| --- | --- | --- |
| 2026-11-28 | 原有20篇候选基础上新增P21及B01经典背景，关联P09扩展关系，补充计数边界及R01链接 | Draft，个人学习进度未登记 |
| 2026-11-28 | R02去重后增补P22—P26，复用P06—P08；区分正式论文、预印本和非论文资料，记录P25访问限制 | Draft，个人学习进度未登记 |
| 2026-11-28 | R04去重后新增P27—P29，关联P28的DOI/arXiv，明确P29为2026年预印本，区分协议、技术文档与安全指南 | Draft，个人学习进度未登记 |
| 2026-11-28 | R05去重后新增P30—P34：三篇正式会议论文、一篇预印本、一篇工作论文；记录来源限制与研究定位待本人确认 | Draft，个人学习进度未登记 |
