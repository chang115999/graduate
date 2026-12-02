# R02：大语言模型在金融领域的应用调研

- 版本：V0.1
- 归档检查日期：2026-11-28
- 个人学习进度：未登记；本人确认记录：未确认。
- 管理入口：[专项调研索引](../README.md)；[候选文献索引](../../literature-index.md)；前置专题：[R01](R01-traditional-quantitative-trading-systems.md)。
- 归档说明：第1—12节保留用户原稿及证据边界，第13节记录本次去重与文件检查。原稿中的后续专题建议不是执行授权。
- 状态：Draft（案头调研记录，非正式报告正文）
- 调研日期：2026-11-28
- 阶段：第1—2周，认知与前期调研
- 前置专题：R01 传统量化交易系统
- 边界：不开展源码完整阅读、部署、性能实测、模型训练、技术框架选型或详细系统设计。上述工作不属于本次遗留任务。

## 1. 研究问题与方法

R01 已表明代表性传统系统具备模型预测、交易决策、风险管理、执行与评价能力。本专题研究 LLM 在此基础上提供哪些能力、有何证据、有哪些局限。采用有目的的代表性案例选择，不是系统性文献综述或行业普查。证据来源包括原始学术论文、正式会议与期刊页面、官方开源仓库、金融监管或国际金融机构资料。

区分四类陈述：来源事实（Fact）、研究作者报告的实验结果（Reported Result）、调研解释（Interpretation）、待研究问题（Research Question）。所有设计推论均非 Project Decision。

## 2. 金融应用背景

金融信息既包含行情、财务表格等结构化数据，也包含新闻、公告及报告等文本。传统 NLP 已经能够处理金融文本的分类、情感、实体识别任务；LLM 的潜在增量是利用统一语言接口完成多类任务，而不是首次实现文本处理。[S1, S2, S5]

Dong 等（2025）将应用分为数据分析、投资研究、交易、投资管理和风险管理，并指出数值推理、提示词敏感性及实时适应方面的不足。[S1]

FSB 2024 年报告介绍金融机构的 AI 使用情况：生成式 AI 应用包括摘要、检索、代码生成；金融机构对生成式 AI 的使用仍较谨慎，关注模型风险、数据质量、供应商依赖、信息安全等。[S10] 这属于行业层面的证据，不是量化交易盈利证据。

## 3. 领域模型路线：BloombergGPT 与 FinGPT

### 3.1 BloombergGPT

Wu 等（2023）构建 500 亿参数模型，建立 3630 亿金融语料 token 与 3450 亿通用语料 token 的混合数据集。注意这里是构建的数据集规模，不是断言实际训练中使用全部 token 一次。作者报告在选定金融 NLP 任务上优于其比较模型，同时保持通用任务表现。[S2] Bloomberg 官方介绍提供项目背景。[S3]

证据范围：2023 年论文的模型与实验，不是当前模型排名，不证明交易收益。

### 3.2 FinGPT

Yang、Liu 和 Wang（2023）提出以可获取金融数据和轻量模型适配为中心的开源路线，强调自动化数据整理与 LoRA（Low-Rank Adaptation）。[S4] 官方仓库提供金融情感分析、关系提取、问答、新闻标题分析等研究资源，公开模型及部分数据集另见 Hugging Face。[S4a, S4b]

证据范围：仓库说明证实资源及示例的存在，不证明全部功能可在本地复现或收益优越。各数据集许可和适用市场须分别检查。

| 维度 | BloombergGPT | FinGPT |
|---|---|---|
| 主要路线 | 大规模金融及通用语料训练 | 既有基础模型与轻量适配 |
| 数据重点 | 专有金融语料 | 数据可获取性及更新 |
| 研究目标 | 金融 NLP 性能 | 开放金融研究基础设施 |
| 证据 | 论文、机构介绍 | 论文、代码、模型和部分数据 |

调研解释：金融专用知识可通过不同方式获得。任务书要求基于 LLM API 开发应用，不要求从零训练金融大模型。因此当前不将训练作为研究前提，未选择任何具体模型。

## 4. 综合能力评价：FinBen

Xie 等，NeurIPS 2024 Datasets and Benchmarks Track，42 个数据集、24 项任务、21 个代表性模型。覆盖信息提取、文本分析、问答、文本生成、风险管理、预测、决策与双语评价。正式页面报告模型在信息提取和文本分析方面表现相对突出，复杂推理、生成及预测仍具挑战。[S5] HTML 版本第4节及附录 G 提供分任务结果和传统方法的参考结果。[S5a] 该附录引用早期工作，不宜当成统一配置下的直接复现实验。

公开评测工程：[S5b]。研究边界：2024 年模型快照及选定数据集，不能推广为 2026 年模型排名或所有市场表现。论文中交易与预测的市场、语言及数据覆盖均有局限。

调研解释：应分别评价文本理解、数值推理、预测及交易决策，不宜用一个金融知识问答指标代替其他能力。

## 5. 可靠性评价：FinanceBench 和 ConvFinQA

### 5.1 FinanceBench

Islam 等（2023）构建 10,231 个包含证据的金融问题，选取 150 题人工核查 16 种配置的 2,400 个回答。开源仓库公开 150 个样本。[S6, S6a]

下表是论文第5节 Table 2 的部分配置，使用该表的正确回答数，而非对当代模型的评测。由于闭卷行中的未回答数与总数、百分比不一致，不引用该行失败类别的具体计数。

| GPT-4-Turbo 配置 | 正确数（150题） | 论文报告正确率 |
|---|---:|---:|
| 闭卷 | 14 | 9% |
| 共享向量库 | 29 | 19% |
| 单文档向量库 | 75 | 50% |
| 长上下文 | 118 | 79% |
| Oracle（直接提供证据页） | 128 | 85% |

来源：[S6] Table 2。Oracle 是理想化参考条件，不是生产部署方法。共享向量库配置的失败包含错误及未回答，不应全部称为幻觉。即使直接提供证据页，仍有 22 个错误回答。

调研解释：区分检索错误、事实理解错误、计算错误与拒答，外部资料不是正确性的充分条件。金融事实的时间有效性、证据与结论一致性值得后续研究。

### 5.2 ConvFinQA

Chen 等（EMNLP 2022）研究多轮金融问答中的复杂数值推理，公开数据集与代码。[S7, S7a] 其意义在于单独检验跨问题上下文、表格/文本信息和多步计算，不证明所有 LLM 都不能计算。

虚构教学例：两年营收分别为 100 和 120 亿元，净利润分别为 10 和 18 亿元。净利润增长率 80%，净利润率由 10% 提高到 15%，即提高 5 个百分点。该例只用于理解计算、单位与术语，不是论文样本或实验结果。

## 6. 新闻与收益预测的实证研究

Lopez-Lira 和 Tang，Can ChatGPT Forecast Stock Price Movements? Return Predictability and Large Language Models。2023 年首次预印本，2025 年 10 月 arXiv v6；2026 年 Journal of Financial Economics, vol. 184, article 104335, DOI 10.1016/j.jfineco.2026.104335。[S8, S8a, S8b]

研究将新闻标题交给 LLM 解读，通过分析得分研究与市场反应、后续收益漂移的关系。使用模型知识截止日后的新闻。作者报告预测关系在小市值股票和负面新闻情形下较明显，并发现随着 LLM 使用扩展，策略收益下降。摘要中约 90% 的 portfolio-day hit rate 对应不可交易的初始反应，并非单只股票准确率、可执行交易胜率或投资收益率。

本次已核对期刊索引及出版社摘要搜索结果，正式出版社全文未能打开；不声称已审核最终版本全部实验条件、成本假设或统计检验。预印本与期刊版可能有差异，最终引用应核对正式版本。

调研解释：新闻解读得分可能提供增量信息，但统计可预测性不等于可实现净收益，更不证明自主交易或多智能体协作有优势。FinBen 与该研究的目标及数据不同，不能直接比较数字或断言相互矛盾。

## 7. 官方数据与现实约束

SEC EDGAR 官方文档说明可通过公开申报记录和 XBRL 数据 API 获取财报及申报历史，无需 API key，自动化访问仍须遵守公平访问与相关政策。[S9] 这仅证明存在一个权威信息来源示例，不代表本项目已选美股市场、SEC 数据或 RAG。

FSB 的报告指出模型风险、数据质量、外部供应商集中和信息安全等问题。[S10] 对课题的参考价值是区分研究原型与真实金融机构的要求；不直接将行业监管框架当作本毕设必须实现的完整功能。

## 8. 证据综合与能力边界

| 问题 | 证据 | 本次能够得出的认识 | 不支持的推论 |
|---|---|---|---|
| LLM 能否处理金融文本 | S2、S4、S5 | 具备多任务文本分析研究价值 | 所有任务优于传统 NLP |
| 外部资料能否提高事实准确性 | S6 | 信息获取方式影响表现 | RAG 保证正确 |
| 能否可靠处理数字 | S5、S7 | 数值推理需单独评价 | 所有模型都无法计算 |
| 新闻分析有无预测价值 | S8 | 特定实验存在统计预测关系 | 保证稳定净收益 |
| 行业是否成熟应用自主交易 | S10、S1 | 部分业务已采用 AI，风险仍需关注 | 行业已普遍采用 LLM 自主交易 |

工作假设：LLM 可以作为金融信息理解与任务组织的补充能力；传统数值模型、确定性计算及交易约束仍有独立价值。这不是已确认的项目架构。

## 9. 与本课题的关系及开放问题

- LLM 与机器学习策略模型能否互补？应在后续研究中区分信息提取、预测、决策与执行。
- 如何判断输出依据是否充分，避免模型幻觉、信息过时及不正确计算？
- 文本信息是否确有增量价值，是否需要纳入本项目研究范围？任务书并未强制新闻分析。
- 一个 LLM 能完成多个任务，为何还要引入多智能体？需要 R03 的专门研究，R02 不提供结论。
- 如何比较 LLM 的质量、耗时、成本及失败情况？留待 R04 和研究范围确定阶段。

## 10. 来源索引（2026-11-28 查阅）

| 编号 | 资料及链接 | 类型与证据位置 |
|---|---|---|
| S1 | Dong Y, Wu F, Zhang K, et al. Large Language Model Agents in Finance: A Survey Bridging Research, Practice, and Real-World Deployment. Findings of EMNLP, 2025:17889–17907. [ACL](https://aclanthology.org/2025.findings-emnlp.972/) | 正式论文，摘要与出版信息 |
| S2 | Wu S, Irsoy O, Lu S, et al. BloombergGPT: A Large Language Model for Finance. 2023. [arXiv:2303.17564](https://arxiv.org/abs/2303.17564) | 预印本摘要 |
| S3 | Bloomberg. Introducing BloombergGPT. 2023. [官方发布](https://bloomberg.com/company/press/bloomberggpt-50-billion-parameter-llm-tuned-finance) | 项目方公告 |
| S4 | Yang H, Liu X Y, Wang C D. FinGPT: Open-Source Financial Large Language Models. 2023. [arXiv:2306.06031](https://arxiv.org/abs/2306.06031) | 预印本摘要 |
| S4a | [FinGPT 官方仓库](https://github.com/AI4Finance-Foundation/FinGPT) | README，项目资源 |
| S4b | [FinGPT Hugging Face](https://huggingface.co/FinGPT) | 官方仓库所链接的资源入口，未逐个核查 |
| S5 | Xie Q, Han W, Chen Z, et al. FinBen: A Holistic Financial Benchmark for Large Language Models. NeurIPS, 2024. [正式会议页面](https://proceedings.nips.cc/paper_files/paper/2024/hash/adb1d9fa8be4576d28703b396b82ba1b-Abstract-Datasets_and_Benchmarks_Track.html) | 正式论文摘要与发表信息 |
| S5a | [FinBen arXiv HTML v2](https://arxiv.org/html/2402.12659v2) | 第4节、附录 G、Limitations；本次查阅的是默认 HTML 所显示的 v2 |
| S5b | [FinBen 公开仓库](https://github.com/The-FinAI/FinBen) | README，评测工程入口 |
| S6 | Islam P, Kannappan A, Kiela D, et al. FinanceBench: A New Benchmark for Financial Question Answering. 2023. [arXiv HTML](https://arxiv.org/html/2311.11944) | 预印本第4–5节，Table 2，摘要 |
| S6a | [FinanceBench 公开数据仓库](https://github.com/patronus-ai/financebench) | README，150 个公开样本 |
| S7 | Chen Z, Li S, Smiley C, et al. ConvFinQA: Exploring the Chain of Numerical Reasoning in Conversational Finance Question Answering. EMNLP, 2022. [ACL](https://aclanthology.org/2022.emnlp-main.421/) | 正式论文摘要与书目信息 |
| S7a | [ConvFinQA 作者仓库](https://github.com/czyssrs/ConvFinQA) | ACL 摘要提供的链接，未独立运行 |
| S8 | Lopez-Lira A, Tang Y. Can ChatGPT forecast stock price movements? Return predictability and large language models. Journal of Financial Economics, 2026, 184:104335. [DOI](https://doi.org/10.1016/j.jfineco.2026.104335) | 期刊信息与摘要；出版社全文访问受限 |
| S8a | [arXiv:2304.07619v6](https://arxiv.org/abs/2304.07619v6) | 2025 年修订预印本摘要 |
| S8b | [RePEc 出版索引](https://ideas.repec.org/a/eee/jfinec/v184y2026ics0304405x26001066.html) | 核对正式发表元数据 |
| S9 | SEC. EDGAR Application Programming Interfaces. [官方文档](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) | 申报信息、XBRL 与访问要求 |
| S10 | Financial Stability Board. The Financial Stability Implications of Artificial Intelligence. 2024. [官方发布及报告入口](https://www.fsb.org/2024/11/fsb-assesses-the-financial-stability-implications-of-artificial-intelligence/) | 报告发布摘要 |
| S11 | Nimase O, Li Z, Wei X, et al. FinanceLLM: A Survey of Large Language Models in Finance. Findings of EMNLP, 2026. [ACL](https://aclanthology.org/2026.findings-emnlp.2265/) | 补充候选：摘要，评价与部署问题；本次未深入研究 |

## 11. 建议的文献索引补充

已有 FinGPT、FinBen、2025 金融智能体综述不重复登记。建议按 DOI/arXiv ID 去重后新增：BloombergGPT（2023，预印本）、FinanceBench（2023，预印本）、ConvFinQA（2022，正式会议）、Lopez-Lira 与 Tang（2026，正式期刊）、FinanceLLM（2026，正式会议 Findings，补充候选）。FSB 报告及 SEC 文档归为机构/技术资料，不混入学术论文计数。

## 12. 本次完成条件及限制

已经完成代表性研究的出处核验、摘要及部分全文关键章节查阅、工程入口核对、证据对比与适用范围分析。不是逐篇完整全文精读、复现实验或系统性文献综述；尚未独立核验每个公开数据集的许可、模型版本或全部统计假设。未读取本地项目中最新版本的文献索引，候选新增项需由 Codex 去重。个人学习状态不自动更新，文档保持 Draft。

R02 可在前期认知层面阶段性结束。下一专题 R03：金融交易智能体与多智能体系统。本文是辅助调研记录，不得直接用作开题、中期或毕业论文正文；核心论点由学生本人形成。

## 13. 归档与索引检查记录

2026-11-28按用户请求归档，保持Draft，个人学习进度未登记。下载目录原稿未改动，SHA-256：`2b9d8042fc34b6fc113c76507cfd99b934bfcbdff9da83c4d218071cbf32dac8`。本次只增加管理元信息及本节，不改写第1—12节专业正文，不把其中的研究假设、分析或候选技术转为Project Decision。

### 13.1 候选去重与登记

对既有P01—P21及背景B01按DOI、去版本后缀的arXiv编号、规范化题名和作者核对，五篇新增项无重复；无DOI或无arXiv信息的条目不编造标识，也不以缺少其中一个标识阻止题名去重。

| 原稿来源 | 处理 | 类型及核对范围 |
| --- | --- | --- |
| S1、S4、S5/S5a | 复用P06、P07、P08，不重复新增 | 分别为正式综述论文、现有FinGPT预印本条目、FinBen正式会议论文及对应HTML入口；相同标题、标识或发表入口匹配 |
| S2 BloombergGPT | 新增P22 | 预印本；arXiv:2303.17564，核对题名、作者、2023首发和v3信息，不以arXiv DOI或项目公告认定正式发表 |
| S6 FinanceBench | 新增P23 | 预印本；arXiv:2311.11944v1，核对题名、作者、2023首发信息 |
| S7 ConvFinQA | 新增P24 | 正式会议论文；ACL核对EMNLP 2022、页6279–6292及DOI:10.18653/v1/2022.emnlp-main.421 |
| S8/S8a/S8b 新闻预测论文 | 新增P25，正式期刊书目与预印本合为一条候选 | 期刊书目按用户原稿保留；DOI和ScienceDirect入口本次访问受限，Crossref入口也未取得结果，因此出版元数据标“待复核”。已核对arXiv:2304.07619的题名、作者及v6日期2025-10-28，不将预印本内容自动认作最终期刊全文 |
| S11 FinanceLLM | 新增P26 | 正式Findings论文；ACL核对2026年、页48501–48514及DOI:10.18653/2026.findings-emnlp.2265；与P06题名、作者、标识不同，不因同为综述而合并 |

新增后主表共26条候选，另保留B01经典背景；候选数量不是合格核心参考数量，且同一研究的版本不能重复计数。去重及类型记录另见[文献索引](../../literature-index.md)。

### 13.2 资料类型与证据边界

- 正式发表论文与预印本分别标注，未取得正式发表证据的预印本不升级为正式论文。P25的原稿期刊书目及本次核验限制并列保留。
- S10是FSB机构报告及其发布入口；S9是SEC官方技术文档。两者本次官方入口可访问，均不计入候选论文主表数量，也不证明量化交易盈利或已确定数据来源。
- S3是项目方公告；S4a/S4b、S5b、S6a、S7a分别为开源项目或模型、数据资源入口。它们与同名论文分开理解，不按仓库或资源入口增加论文数量，也不视为已部署或已实测。
- S8b是书目索引，可辅助检索，不是独立研究，也不替代最终出版物。出版元数据访问限制仅记录为资料可信度边界，不扩展为工程待办。
- 本次重点核对五条新增文献及既有条目对应关系，未逐一重新审查原稿所有来源或逐句核验全部统计数字。第5节FinanceBench表格为作者报告的历史结果，第6节约90%的含义按原稿明确限制理解；均不当作本项目实测或当代模型排名。原稿既有的全文精读、版本差异与资料许可限制继续保留。

### 13.3 当前阶段完成边界

本次归档、专项索引更新、五篇候选登记和文件检查完成后停止。完整源码阅读、系统部署、性能实测、模型训练、技术选型不是当前阶段未完成任务，不因未执行这些工作降低本次归档完成度。未开展详细系统设计、业务开发、正式报告或论文撰写，也不自动开展原稿所述R03、R04。

### 13.4 变更记录

| 版本 | 日期 | 内容 | 状态 |
| --- | --- | --- | --- |
| V0.1 | 2026-11-28 | 归档用户原稿，增加元信息及去重、资料类别、核验范围与阶段完成边界 | Draft，个人学习进度未登记 |
