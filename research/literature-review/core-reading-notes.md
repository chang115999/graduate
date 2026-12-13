# T06：核心文献简要阅读卡片

版本：0.1.0｜状态：Draft｜创建/更新日期：2026-12-13

整理角色：Codex（AI辅助调研与引文整理）｜本人确认：未确认｜个人学习进度：未登记。

仅为T06文献辅助材料；Fact表示核对的书目或作者报告，不等于独立验证；Interpretation为筛选和关联分析；Hypothesis与Research Question仍待研究。没有新增Project Decision，不生成正式报告正文，AI查阅不等于学生已读。

## 状态与建议阅读顺序

本卡片集记录AI实际查阅的摘要、元数据或局部正文，没有任何一篇标为本人已读或完整精读。每张卡片的完整作者顺序、首发年与正式年对照见[核验记录](literature-verification.md)。正文研究背景/问题及与项目关系属于辅助归纳，等待本人形成独立理解；不生成报告提交稿。

建议先用P06了解领域，再读P21的数据/回测背景；优先对照P01的角色协作、P03的内部记忆模块、P05的单主体工具与多模态方法，再看P02平台。随后读P14失败分析、P15成本与评价、P30/P31协作过程，最后按需要读P12、P04、P08、P23、P27、P28。建议优先次序不是已确认研究路线；可以只精读与本人问题直接相关者。

<a id="p01"></a>

## P01｜S级｜TradingAgents: Multi-Agents LLM Financial Trading Framework

- 作者：Yijia Xiao; Edward Sun; Di Luo; et al.。完整顺序见[本条核验](literature-verification.md#p01)。
- 正式发表信息：未核对到正式版；预印本；未核对到正式出版记录。
- 原文入口：[出版/原始记录](https://arxiv.org/abs/2412.20138)；[本卡实际证据版本](https://arxiv.org/html/2412.20138v7)。
- 研究背景/研究问题（Interpretation）：角色协作如何进入交易决策？
- 核心研究方法（作者描述）：角色分工、争辩与风险审查；作者给出历史回测比较。
- 主要实验及发现（实际核对范围）：作者将交易过程组织为角色团队、争辩及风险审查；表1报告特定回测的比较。 未读到的数值、显著性与复现实验不填列。
- 作者明确说明的局限：本次所读部分未找到独立局限节；不能代作者补写。
- 本次检查边界/与课题的关系（Interpretation）：直接展示金融交易角色协作，可与单智能体研究对照。 回测区间短；§5列的股票范围与表1展示列不完全相同，需逐表对齐；作者称无未来数据不等于排除了预训练知识泄漏。
- 值得本人重点阅读的位置：arXiv v7，§3—4；§5.1（2024-01-01—03-29）；§6表1。 建议结合实验设置和作者局限对照阅读；目前尚未定位的局限节不推定存在。
- 尚需核验：正式/预印本差异、引用时的原文位置与完整实验条件；撤稿和更正独立复查尚未完成。
- 当前AI阅读与核验状态：实验设置与表1局部已查；未逐项复算。 基础书目来源已核实；未完整精读、未复现。文档Draft；本人学习进度未登记。

<a id="p02"></a>

## P02｜S级｜FinRobot: An Open-Source AI Agent Platform for Financial Applications using Large Language Models

- 作者：Hongyang Yang; Boyu Zhang; Neng Wang; et al.。完整顺序见[本条核验](literature-verification.md#p02)。
- 正式发表信息：未核对到正式版；预印本；作者标为金融AI平台白皮书；未核对到正式出版记录。
- 原文入口：[出版/原始记录](https://arxiv.org/abs/2405.14767)；[本卡实际证据版本](https://arxiv.org/html/2405.14767v2)。
- 研究背景/研究问题（Interpretation）：平台、智能体与工作流如何区分？
- 核心研究方法（作者描述）：多层平台及多智能体工作流、金融任务演示。
- 主要实验及发现（实际核对范围）：§3.1.1描述多角色工作流，图2描述金融智能体层；属于平台设计描述。 本文为综述/平台或分类研究，不补造交易实验。
- 作者明确说明的局限：本次未定位作者系统性的局限声明。
- 本次检查边界/与课题的关系（Interpretation）：与任务书中的金融工作流相关，但用于平台背景而非收益有效性证明。 平台设计及演示不足以证明稳定盈利或所有工作流均为多智能体。
- 值得本人重点阅读的位置：arXiv v2，§3、§3.1、§3.1.1及图2；§5演示目录。 建议结合实验设置和作者局限对照阅读；目前尚未定位的局限节不推定存在。
- 尚需核验：正式/预印本差异、引用时的原文位置与完整实验条件；撤稿和更正独立复查尚未完成。
- 当前AI阅读与核验状态：摘要、工作流局部及演示目录；没有审完实验。 基础书目来源已核实；未完整精读、未复现。文档Draft；本人学习进度未登记。

<a id="p03"></a>

## P03｜S级｜FinMem: A Performance-Enhanced LLM Trading Agent with Layered Memory and Character Design

- 作者：Yangyang Yu; Haohang Li; Zhi Chen; et al.。完整顺序见[本条核验](literature-verification.md#p03)。
- 正式发表信息：2025；正式期刊论文；IEEE Transactions on Big Data, 11(6):3443–3459；DOI:10.1109/TBDATA.2025.3593370；2025-08-04在线发表。原2024短文另存于核验记录。
- 原文入口：[出版/原始记录](https://suchow.io/assets/docs/yu2024finmem.pdf)；[本卡实际证据版本](https://arxiv.org/html/2311.13743v2)。
- 研究背景/研究问题（Interpretation）：单智能体分层记忆与多智能体有何区别？
- 核心研究方法（作者描述）：分层记忆、角色配置与决策；预印本列有比较及消融实验。
- 主要实验及发现（实际核对范围）：§3明确Profiling、Memory、Decision-making三个内部模块；长版列有消融。 未读到的数值、显著性与复现实验不填列。
- 作者明确说明的局限（2023长版）：§7说明使用的金融新闻/报告范围与质量有限，骨干为通用LLM。
- 本次检查边界/与课题的关系（Interpretation）：提供单智能体及内部记忆模块的关键对照，避免把模块误判为多个智能体。 长版实验和正式三页短文内容范围须分别核对；不能将模块数当智能体数。
- 值得本人重点阅读的位置：arXiv v2，§3、§6目录、§7末段；原短文595–597；2025期刊§III p3445、§VII p3457。 建议结合实验设置和作者局限对照阅读；目前尚未定位的局限节不推定存在。
- 尚需核验：2025期刊/2024短文/2023长版作者和实验证据差异、引用时的原文位置与完整实验条件；访问受限字段见核验记录；撤稿和更正独立复查尚未完成。
- 当前AI阅读与核验状态：期刊版首页、§III和§VII局部；2023长版元数据、§3局部及§7，§6仅目录，未逐表审查。 部分待核实；未完整精读、未复现。文档Draft；本人学习进度未登记。

<a id="p04"></a>

## P04｜A级｜AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversations

- 作者：Qingyun Wu; Gagan Bansal; Jieyu Zhang; et al.。完整顺序见[本条核验](literature-verification.md#p04)。
- 正式发表信息：2024；正式发表；Conference on Language Modeling (COLM 2024)。
- 原文入口：[出版/原始记录](https://openreview.net/forum?id=BAakY1hNKS)；[本卡实际证据版本](https://openreview.net/attachment?id=BAakY1hNKS&name=pdf)。
- 研究背景/研究问题（Interpretation）：一般对话如何组织多个智能体？
- 核心研究方法（作者描述）：可定制可对话智能体及多种对话模式；论文报告跨任务演示。
- 主要实验及发现（实际核对范围）：正式PDF图1及首页描述可定制智能体、多智能体对话和灵活对话模式。 未读到的数值、显著性与复现实验不填列。
- 作者明确说明的局限：正式局限节未取得；不填造作者局限。
- 本次检查边界/与课题的关系（Interpretation）：支撑通用对话协作机制；与金融专用系统互补，不等于框架选型。 通用演示并非金融交易的实证，不能由本文决定采用AutoGen。
- 值得本人重点阅读的位置：COLM 2024官方PDF搜索可见p1摘要、p2图1。 建议结合实验设置和作者局限对照阅读；目前尚未定位的局限节不推定存在。
- 尚需核验：正式/预印本差异、引用时的原文位置与完整实验条件；访问受限字段见核验记录；撤稿和更正独立复查尚未完成。
- 当前AI阅读与核验状态：正式首页与图1搜索可见片段；直接全文受浏览器验证限制。 部分待核实；未完整精读、未复现。文档Draft；本人学习进度未登记。

<a id="p05"></a>

## P05｜S级｜A Multimodal Foundation Agent for Financial Trading: Tool-Augmented, Diversified, and Generalist

- 作者：Wentao Zhang; Lingxuan Zhao; Haochong Xia; et al.。完整顺序见[本条核验](literature-verification.md#p05)。
- 正式发表信息：2024；正式发表；Proceedings of the 30th ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD 2024)。
- 原文入口：[出版/原始记录](https://personal.ntu.edu.sg/boan/papers/KDD24_FinAgent.pdf)；[本卡实际证据版本](https://arxiv.org/html/2402.18485v3)。
- 研究背景/研究问题（Interpretation）：多模态、记忆和工具如何组成单一交易主体？
- 核心研究方法（作者描述）：将多模态信息、记忆、反思和工具接入一个决策主体；比较与组件分析。
- 主要实验及发现（实际核对范围）：长版§4列内部模块；§6表4/Fig.4报告与基线的金融指标比较。 未读到的数值、显著性与复现实验不填列。
- 作者明确说明的局限：§6比较段明确采用较激进偏好、风险控制存在取舍。
- 本次检查边界/与课题的关系（Interpretation）：多模态单智能体代表；补充记忆、反思、工具与实验设置的阅读对象。 收益属于作者数据和配置；组件比较不自动证明多智能体优势，正式版与长版位置勿混用。
- 值得本人重点阅读的位置：arXiv v3，§4、§5.1—5.4、§6表4及图4；正式PDF首页核对出版。 建议结合实验设置和作者局限对照阅读；目前尚未定位的局限节不推定存在。
- 尚需核验：正式/预印本差异、引用时的原文位置与完整实验条件；撤稿和更正独立复查尚未完成。
- 当前AI阅读与核验状态：模块目录、§5.4及§6比较段局部；表4未逐单元复核。 基础书目来源已核实；未完整精读、未复现。文档Draft；本人学习进度未登记。

<a id="p06"></a>

## P06｜A级｜Large Language Model Agents in Finance: A Survey Bridging Research, Practice, and Real-World Deployment

- 作者：Yifei Dong; Fengyi Wu; Kunlin Zhang; et al.。完整顺序见[本条核验](literature-verification.md#p06)。
- 正式发表信息：2025；正式发表；Findings of the Association for Computational Linguistics: EMNLP 2025:17889–17907。
- 原文入口：[出版/原始记录](https://aclanthology.org/2025.findings-emnlp.972/)；[本卡实际证据版本](https://aclanthology.org/2025.findings-emnlp.972.pdf)。
- 研究背景/研究问题（Interpretation）：金融业务与LLM能力缺口如何对应？
- 核心研究方法（作者描述）：从业务与研究双视角组织金融领域任务及评价资源。
- 主要实验及发现（实际核对范围）：摘要与正式p17889提出业务/研究双视角，讨论数值推理、提示敏感与实时适应问题。 本文为综述/平台或分类研究，不补造交易实验。
- 作者明确说明的局限：尚未读作者完整局限节。
- 本次检查边界/与课题的关系（Interpretation）：连接金融任务与LLM研究挑战，作为领域综述而非独立实验证明。 为综述性观点；不是对所有模型或金融场景的独立实验。
- 值得本人重点阅读的位置：ACL正式PDF p17889（摘要与引言）；出版页摘要。 建议结合实验设置和作者局限对照阅读；目前尚未定位的局限节不推定存在。
- 尚需核验：正式/预印本差异、引用时的原文位置与完整实验条件；撤稿和更正独立复查尚未完成。
- 当前AI阅读与核验状态：书目、摘要及首页；其他章节待本人阅读。 基础书目来源已核实；未完整精读、未复现。文档Draft；本人学习进度未登记。

<a id="p08"></a>

## P08｜A级｜FinBen: A Holistic Financial Benchmark for Large Language Models

- 作者：Qianqian Xie; Weiguang Han; Zhengyu Chen; et al.。完整顺序见[本条核验](literature-verification.md#p08)。
- 正式发表信息：2024；正式发表；Advances in Neural Information Processing Systems 37, Datasets and Benchmarks Track。
- 原文入口：[出版/原始记录](https://proceedings.nips.cc/paper_files/paper/2024/hash/adb1d9fa8be4576d28703b396b82ba1b-Abstract-Datasets_and_Benchmarks_Track.html)；[本卡实际证据版本](https://proceedings.nips.cc/paper_files/paper/2024/hash/adb1d9fa8be4576d28703b396b82ba1b-Abstract-Datasets_and_Benchmarks_Track.html)。
- 研究背景/研究问题（Interpretation）：金融LLM应按哪些任务评价？
- 核心研究方法（作者描述）：整合多类金融数据、任务及模型评价。
- 主要实验及发现（实际核对范围）：正式摘要介绍多任务金融基准及模型测试，能支持任务多样性的背景描述。 未读到的数值、显著性与复现实验不填列。
- 作者明确说明的局限：尚未核对作者局限节。
- 本次检查边界/与课题的关系（Interpretation）：金融能力基准补充交易系统文献；不把语言任务分数等同交易收益。 不能用摘要推导交易收益，或把2024年评测当2026年最新排名。
- 值得本人重点阅读的位置：NeurIPS 2024 Datasets and Benchmarks正式摘要；arXiv:2402.12659。 建议结合实验设置和作者局限对照阅读；目前尚未定位的局限节不推定存在。
- 尚需核验：正式/预印本差异、引用时的原文位置与完整实验条件；撤稿和更正独立复查尚未完成。
- 当前AI阅读与核验状态：正式元数据与摘要；没有核对结果表。 基础书目来源已核实；未完整精读、未复现。文档Draft；本人学习进度未登记。

<a id="p12"></a>

## P12｜A级｜ReAct: Synergizing Reasoning and Acting in Language Models

- 作者：Shunyu Yao; Jeffrey Zhao; Dian Yu; et al.。完整顺序见[本条核验](literature-verification.md#p12)。
- 正式发表信息：2023；正式发表；The Eleventh International Conference on Learning Representations (ICLR 2023)。
- 原文入口：[出版/原始记录](https://openreview.net/forum?id=WE_vluYUL-X)；[本卡实际证据版本](https://openreview.net/pdf?id=WE_vluYUL-X)。
- 研究背景/研究问题（Interpretation）：推理与外部行动怎样交替？
- 核心研究方法（作者描述）：交错生成推理与行动；作者在问答和交互任务进行比较。
- 主要实验及发现（实际核对范围）：摘要描述交错的推理轨迹与行动，并在问答与交互基准报告比较。 未读到的数值、显著性与复现实验不填列。
- 作者明确说明的局限：尚未取得正式局限节。
- 本次检查边界/与课题的关系（Interpretation）：单智能体推理与行动的基础，可区分工具使用与多智能体协作。 单主体推理—行动不等于多智能体通信，也非金融收益证据。
- 值得本人重点阅读的位置：ICLR 2023官方PDF搜索可见p1摘要；arXiv v3摘要。 建议结合实验设置和作者局限对照阅读；目前尚未定位的局限节不推定存在。
- 尚需核验：正式/预印本差异、引用时的原文位置与完整实验条件；访问受限字段见核验记录；撤稿和更正独立复查尚未完成。
- 当前AI阅读与核验状态：元数据与摘要/官方首页片段；未通读实验。 部分待核实；未完整精读、未复现。文档Draft；本人学习进度未登记。

<a id="p14"></a>

## P14｜S级｜Why Do Multi-Agent LLM Systems Fail?

- 作者：Mert Cemri; Melissa Z Pan; Shuyi Yang; et al.。完整顺序见[本条核验](literature-verification.md#p14)。
- 正式发表信息：2025；正式发表；Advances in Neural Information Processing Systems 38, Datasets and Benchmarks Track。
- 原文入口：[出版/原始记录](https://papers.nips.cc/paper_files/paper/2025/hash/b1041e52d3be19f0a9bc491657488e4a-Abstract-Datasets_and_Benchmarks_Track.html)；[本卡实际证据版本](https://papers.nips.cc/paper_files/paper/2025/hash/b1041e52d3be19f0a9bc491657488e4a-Abstract-Datasets_and_Benchmarks_Track.html)。
- 研究背景/研究问题（Interpretation）：多智能体失败如何分类与检查？
- 核心研究方法（作者描述）：构建多智能体轨迹数据、人工标注与失败分类，并比较自动标注。
- 主要实验及发现（实际核对范围）：正式摘要报告轨迹标注、MAST分类及人工一致性检验。 未读到的数值、显著性与复现实验不填列。
- 作者明确说明的局限：尚未核对作者完整局限节。
- 本次检查边界/与课题的关系（Interpretation）：直接支撑协作失败与验证问题，制衡只关注成功案例的偏差。 样本来自论文列出的框架和非金融任务；失败分类不能保证涵盖本项目全部故障。
- 值得本人重点阅读的位置：NeurIPS 2025正式摘要；arXiv v3摘要（2025-10-26版）。 建议结合实验设置和作者局限对照阅读；目前尚未定位的局限节不推定存在。
- 尚需核验：正式/预印本差异、引用时的原文位置与完整实验条件；撤稿和更正独立复查尚未完成。
- 当前AI阅读与核验状态：出版元数据与摘要，未精读标注协议或结果表。 基础书目来源已核实；未完整精读、未复现。文档Draft；本人学习进度未登记。

<a id="p15"></a>

## P15｜A级｜AI Agents That Matter

- 作者：Sayash Kapoor; Benedikt Stroebl; Zachary S. Siegel; et al.。完整顺序见[本条核验](literature-verification.md#p15)。
- 正式发表信息：2025；正式发表；Transactions on Machine Learning Research；正式PDF首页标05/2025。
- 原文入口：[出版/原始记录](https://openreview.net/forum?id=Zy4uFzMviZ)；[本卡实际证据版本](https://arxiv.org/html/2407.01502v1)。
- 研究背景/研究问题（Interpretation）：如何同时看成功、成本与评价可信度？
- 核心研究方法（作者描述）：对多个智能体基准做成本受控分析与评价审查。
- 主要实验及发现（实际核对范围）：§2讨论成本受控评价，§3以问答任务研究成本—准确性联合优化。 未读到的数值、显著性与复现实验不填列。
- 作者明确说明的局限：附录G明确价格变化、任务覆盖有限及人工/维护等成本未充分分析。
- 本次检查边界/与课题的关系（Interpretation）：成本、准确性、留出集及可复现性与任务书评价要求直接互补。 长版结论不能当当前报价；正式版与v1差异待复查。
- 值得本人重点阅读的位置：arXiv v1 §2—3、附录G；正式TMLR首页05/2025。 建议结合实验设置和作者局限对照阅读；目前尚未定位的局限节不推定存在。
- 尚需核验：正式/预印本差异、引用时的原文位置与完整实验条件；访问受限字段见核验记录；撤稿和更正独立复查尚未完成。
- 当前AI阅读与核验状态：摘要、相关章节局部及附录G；未逐表复算。 部分待核实；未完整精读、未复现。文档Draft；本人学习进度未登记。

<a id="p21"></a>

## P21｜S级｜Dynamic datasets and market environments for financial reinforcement learning

- 作者：Xiao-Yang Liu; Ziyi Xia; Hongyang Yang; et al.。完整顺序见[本条核验](literature-verification.md#p21)。
- 正式发表信息：2024；正式发表；Machine Learning, 113:2795–2839；2024-02-26在线发表。
- 原文入口：[出版/原始记录](https://link.springer.com/article/10.1007/s10994-023-06511-w)；[本卡实际证据版本](https://link.springer.com/article/10.1007/s10994-023-06511-w)。
- 研究背景/研究问题（Interpretation）：动态金融数据和市场环境为何重要？
- 核心研究方法（作者描述）：动态数据与金融强化学习市场环境；与P09为扩展研究关系。
- 主要实验及发现（实际核对范围）：出版社摘要介绍动态数据与金融强化学习环境；与P09为扩展研究。 未读到的数值、显著性与复现实验不填列。
- 作者明确说明的局限：作者正文局限尚待核对。
- 本次检查边界/与课题的关系（Interpretation）：为传统量化、数据环境与回测提供期刊支撑；替代核心中重复计入P09。 只能用于环境/数据背景，不能据摘要声称系统已消除偏差或本项目应采用该库。
- 值得本人重点阅读的位置：Machine Learning正式出版页摘要；113:2795–2839。 建议结合实验设置和作者局限对照阅读；目前尚未定位的局限节不推定存在。
- 尚需核验：正式/预印本差异、引用时的原文位置与完整实验条件；撤稿和更正独立复查尚未完成。
- 当前AI阅读与核验状态：出版社书目、摘要及可见附录；未完整获取正文。 基础书目来源已核实；未完整精读、未复现。文档Draft；本人学习进度未登记。

<a id="p23"></a>

## P23｜A级｜FinanceBench: A New Benchmark for Financial Question Answering

- 作者：Pranab Islam; Anand Kannappan; Douwe Kiela; et al.。完整顺序见[本条核验](literature-verification.md#p23)。
- 正式发表信息：未核对到正式版；预印本；未核对到正式出版记录。
- 原文入口：[出版/原始记录](https://arxiv.org/abs/2311.11944)；[本卡实际证据版本](https://arxiv.org/html/2311.11944v1)。
- 研究背景/研究问题（Interpretation）：金融问答的答案与证据如何核验？
- 核心研究方法（作者描述）：不同检索/上下文设置及人工标注评价。
- 主要实验及发现（实际核对范围）：§3—5组织数据及检索/上下文设置；§6列出基准覆盖和标签限制。 未读到的数值、显著性与复现实验不填列。
- 作者明确说明的局限：§6：单轮、公开上市公司文件、缺少跨公司比较、部分问题简单或金标准含歧义。
- 本次检查边界/与课题的关系（Interpretation）：金融问答证据与幻觉边界，补充只观察交易收益的盲点。 问答可靠性不是交易安全性的充分条件；历史模型表现不等于当前表现。
- 值得本人重点阅读的位置：arXiv v1 §3.3、§4—5、§6。 建议结合实验设置和作者局限对照阅读；目前尚未定位的局限节不推定存在。
- 尚需核验：正式/预印本差异、引用时的原文位置与完整实验条件；撤稿和更正独立复查尚未完成。
- 当前AI阅读与核验状态：摘要、设置/结果局部、§6限制；非全部样例审核。 基础书目来源已核实；未完整精读、未复现。文档Draft；本人学习进度未登记。

<a id="p27"></a>

## P27｜A级｜AgentOps: Enabling Observability of LLM Agents

- 作者：Liming Dong; Qinghua Lu; Liming Zhu。完整顺序见[本条核验](literature-verification.md#p27)。
- 正式发表信息：未核对到正式版；预印本；未核对到正式出版记录。
- 原文入口：[出版/原始记录](https://arxiv.org/abs/2411.05285)；[本卡实际证据版本](https://arxiv.org/html/2411.05285v2)。
- 研究背景/研究问题（Interpretation）：运行中应观察哪些对象和关联？
- 核心研究方法（作者描述）：映射研究与生命周期追踪分类。
- 主要实验及发现（实际核对范围）：§2—4通过工具映射研究形成AgentOps追踪分类。 本文为综述/平台或分类研究，不补造交易实验。
- 作者明确说明的局限：§5明确工具选择及数据属性覆盖可能不全，部分追踪关联可能遗漏。
- 本次检查边界/与课题的关系（Interpretation）：运行可观测性与任务书追踪要求直接相关，补充交易论文的工程盲区。 分类不是安全保证；HTML另显示2026-08-24而arXiv v2元数据为2024-11-30，排版日期含义待核实，出版年仍依提交历史。
- 值得本人重点阅读的位置：arXiv v2 §2、§3、§4；§5 Threats to Validity。 建议结合实验设置和作者局限对照阅读；目前尚未定位的局限节不推定存在。
- 尚需核验：正式/预印本差异、引用时的原文位置与完整实验条件；撤稿和更正独立复查尚未完成。
- 当前AI阅读与核验状态：元数据、局部分类和§5限制；未审所有工具。 基础书目来源已核实；未完整精读、未复现。文档Draft；本人学习进度未登记。

<a id="p28"></a>

## P28｜A级｜Evaluation and Benchmarking of LLM Agents: A Survey

- 作者：Mahmoud Mohammadi; Yipeng Li; Jane Lo; et al.。完整顺序见[本条核验](literature-verification.md#p28)。
- 正式发表信息：2025；正式发表；Proceedings of the 31st ACM SIGKDD Conference on Knowledge Discovery and Data Mining V.2:6129–6139（连续页码待出版社直接复核）。
- 原文入口：[出版/原始记录](https://dl.acm.org/doi/10.1145/3711896.3736570)；[本卡实际证据版本](https://arxiv.org/html/2507.21504v1)。
- 研究背景/研究问题（Interpretation）：评价什么与如何评价有何区别？
- 核心研究方法（作者描述）：评价综述：what/how二维框架。
- 主要实验及发现（实际核对范围）：§2—4按目标/过程组织能力、行为、可靠性、安全及评价方法。 本文为综述/平台或分类研究，不补造交易实验。
- 作者明确说明的局限：本次未定位独立局限节；§5是企业挑战，不能伪装成作者实验局限。
- 本次检查边界/与课题的关系（Interpretation）：评价目标与评价过程的二维分类，连接准确性、协作、成本与可靠性。 综述可支撑评价维度讨论，不提供金融效果证明；正式连续页码仍待直接复核。
- 值得本人重点阅读的位置：arXiv v1正式会议抬头；§2—4及§5目录/局部。 建议结合实验设置和作者局限对照阅读；目前尚未定位的局限节不推定存在。
- 尚需核验：正式/预印本差异、引用时的原文位置与完整实验条件；访问受限字段见核验记录；撤稿和更正独立复查尚未完成。
- 当前AI阅读与核验状态：会议抬头、摘要、局部分类；ACM直接入口受限。 部分待核实；未完整精读、未复现。文档Draft；本人学习进度未登记。

<a id="p30"></a>

## P30｜A级｜MultiAgentBench: Evaluating the Collaboration and Competition of LLM Agents

- 作者：Kunlun Zhu; Hongyi Du; Zhaochen Hong; et al.。完整顺序见[本条核验](literature-verification.md#p30)。
- 正式发表信息：2025；正式发表；Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers):8580–8622。
- 原文入口：[出版/原始记录](https://aclanthology.org/2025.acl-long.421/)；[本卡实际证据版本](https://aclanthology.org/2025.acl-long.421.pdf)。
- 研究背景/研究问题（Interpretation）：如何把协作过程与成功结果分别观察？
- 核心研究方法（作者描述）：交互任务的协作/竞争评价与过程指标。
- 主要实验及发现（实际核对范围）：摘要及§7说明超出成功率的过程评价；§8交代范围与消融不足。 未读到的数值、显著性与复现实验不填列。
- 作者明确说明的局限：§8：场景/模型覆盖、细粒度消融不足，竞争机制与开放任务仍有缺口。
- 本次检查边界/与课题的关系（Interpretation）：把协作过程与最终成功分开，支持评价问题讨论。 非金融环境；不能直接照搬指标，更不能据此归因交易收益。
- 值得本人重点阅读的位置：ACL正式PDF p8580摘要、§7 p8588、§8 p8588–8589。 建议结合实验设置和作者局限对照阅读；目前尚未定位的局限节不推定存在。
- 尚需核验：正式/预印本差异、引用时的原文位置与完整实验条件；撤稿和更正独立复查尚未完成。
- 当前AI阅读与核验状态：摘要、结论及局限；未阅读全文。 基础书目来源已核实；未完整精读、未复现。文档Draft；本人学习进度未登记。

<a id="p31"></a>

## P31｜A级｜Collab-Overcooked: Benchmarking and Evaluating Large Language Models as Collaborative Agents

- 作者：Haochen Sun; Shuwen Zhang; Lujie Niu; et al.。完整顺序见[本条核验](literature-verification.md#p31)。
- 正式发表信息：2025；正式发表；Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing:4922–4951。
- 原文入口：[出版/原始记录](https://aclanthology.org/2025.emnlp-main.249/)；[本卡实际证据版本](https://aclanthology.org/2025.emnlp-main.249.pdf)。
- 研究背景/研究问题（Interpretation）：如何评价协作发起、响应与过程效率？
- 核心研究方法（作者描述）：顺序交互任务与轨迹效率等过程指标。
- 主要实验及发现（实际核对范围）：摘要/引言介绍过程评价；p4930指出其覆盖及成本边界。 未读到的数值、显著性与复现实验不填列。
- 作者明确说明的局限：任务顺序且过程特定，复杂任务轨迹难穷举；提示和交互成本较大，基线较简单。
- 本次检查边界/与课题的关系（Interpretation）：细粒度过程评价补充P30，帮助讨论收益指标难以识别的协作问题。 游戏环境缺少金融微观结构与执行风险，指标需先研究适用性。
- 值得本人重点阅读的位置：ACL正式PDF p4922–4923摘要/引言；p4930 Limitations。 建议结合实验设置和作者局限对照阅读；目前尚未定位的局限节不推定存在。
- 尚需核验：正式/预印本差异、引用时的原文位置与完整实验条件；撤稿和更正独立复查尚未完成。
- 当前AI阅读与核验状态：摘要、引言、p4930限制；未精读所有实验。 基础书目来源已核实；未完整精读、未复现。文档Draft；本人学习进度未登记。

## 阅读后由本人补充的内容

记录本人实际阅读日期、版本、读过的页/节、能独立解释的问题、未理解之处和决定引用的证据。现在不预填个人理解、学习结果或审核签字。论文复现、源码通读和系统部署不是本次T06完成条件。

## 变更记录

- 2026-12-13，0.1.0：建立16张摘要/局部查阅卡片和建议顺序；未标记任何本人学习完成状态。
