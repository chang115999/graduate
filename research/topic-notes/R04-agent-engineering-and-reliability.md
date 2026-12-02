# R04：智能体工程与可靠性调研

**调研编号：** R04  
**调研版本：** V0.1  
**归档检查日期：** 2026-11-28  
**个人学习进度：** 未登记；本人确认记录：未确认。  
**管理入口：** [专项调研索引](../README.md)；[候选文献索引](../../literature-index.md)。  
**归档说明：** 第1—13节及专题结论保留用户原稿，第14节为归档检查记录；原稿中的技术建议不构成Project Decision。  
**文档状态：** Draft  
**调研阶段：** 第1—2周，课题前期调研  
**研究范围：** Agent Framework、Agent Harness、MCP、上下文与状态管理、工具权限、可观测性、异常恢复和可靠性评价。  
**研究边界：** 以概念、官方规范、学术研究和工程资料为主；不开展完整源码阅读、本地部署、性能实测或本项目技术选型。

---

## 1. 调研目标与问题

R01 研究传统量化交易系统的业务与工程能力；R02 研究大语言模型在金融领域的能力及局限；R03 研究金融交易智能体与多智能体协作。

R04 转向系统工程问题：

**当 LLM Agent 需要持续调用外部工具、处理多阶段任务、保存状态并执行可能产生实际影响的操作时，如何使其运行过程可控、可追踪、可恢复和可评价？**

本专题重点回答：

1. Agent Framework 与 Agent Harness 分别是什么，二者如何区分？
2. MCP 解决什么问题，哪些问题不由 MCP 解决？
3. 智能体的上下文、会话和持久化状态有什么区别？
4. 工具调用需要哪些权限、安全和人工审批控制？
5. 如何记录和观察智能体的完整执行过程？
6. 智能体失败后，如何限制重试、保存进度并恢复任务？
7. 如何评价智能体系统的可靠性，而不只评价最终回答质量？

本次使用官方规范、官方工程文档、标准化可观测性资料、行业安全指南和学术研究相互补充。厂商工程文章用于了解实践，不等同于同行评审论文。

## 2. Agent Framework 与 Agent Harness

### 2.1 Agent Framework（智能体开发框架）

Agent Framework 通常指用于开发智能体应用的软件框架或 SDK，向开发者提供一组可复用的编程抽象，例如：

- Agent 定义与模型连接。
- 指令、工具和结构化输出。
- Agent Loop（智能体运行循环）。
- 多智能体编排与交接。
- 会话或上下文管理。
- Guardrails（安全护栏）。
- 流式输出、追踪和评估集成。

OpenAI Agents SDK 的官方文档将其定位为代码优先的 Agent 开发工具，并提供 Agent、工具、编排、Guardrails、Sessions、Tracing 等能力。

参考：
- OpenAI Agents SDK：https://developers.openai.com/api/docs/guides/agents/sdk
- OpenAI Building Agents：https://developers.openai.com/tracks/building-agents

### 2.2 Agent Harness（智能体运行支架/运行控制层）

“Agent Harness”是近年工程实践中使用的术语，目前不是一个具有唯一、统一定义的国际标准术语。不同平台的边界可能略有差异。

Microsoft Agent Framework 将 Harness 描述为把语言模型转变为能够执行工作的智能体所需的运行时支架，负责驱动模型和工具调用、管理会话状态与上下文、应用审批策略，并支持多步骤任务持续推进。

其文档列出的组成包括：
- Chat client：连接模型。
- Chat pipeline：函数调用、消息注入、调用历史持久化和上下文压缩。
- Agent/context providers：指令、工具、记忆、待办状态和运行模式。
- Middleware/decorators：审批、可观测性和有界循环。
- Application UX：进度展示和收集工具审批。

来源：https://learn.microsoft.com/agent-framework/concepts/harness

OpenAI Agents API 的架构文档进一步区分：
- Harness：执行模型与工具循环并维护 Agent 会话。
- Environment：提供命令执行、代码运行和文件操作的环境。
- Application server：连接 Agent 与业务产品、提交任务、接收事件并处理函数工具。

来源：https://developers.openai.com/api/docs/guides/agents-api/architecture

Anthropic 在 2026 年的 Managed Agents 工程文章中，也将 session、harness、sandbox 分别作为不同抽象：session 是事件/工作记录，harness 调用模型并路由工具，sandbox 是执行代码和操作文件的环境。

来源：https://www.anthropic.com/research/managed-agents

### 2.3 二者的区别

| 比较维度 | Agent Framework | Agent Harness |
|---|---|---|
| 主要定位 | 开发智能体应用的框架/SDK | 让智能体持续运行并受控的运行支架 |
| 关注重点 | 开发抽象、API、编排能力 | 执行循环、上下文、状态、工具路由和策略 |
| 典型内容 | Agent 定义、工具接口、handoff、工作流 | 模型/工具循环、会话持久化、审批、超时、恢复 |
| 关系 | 可提供或集成 Harness 能力 | 可由框架提供，也可由应用自行组合 |

**重要说明：** 二者不是互斥产品类别。一个 Agent Framework 可以内置 Harness；开发者也可以在某个框架之外构建自己的 Harness。实际项目中应根据具体产品文档判断边界，不宜把所有框架能力都等同于 Harness。

## 3. Agent Harness 为什么重要？

### 3.1 长时间任务与上下文窗口限制

Anthropic 2025 年发布的 *Effective harnesses for long-running agents* 研究长时间运行的智能体任务。文章指出，复杂任务可能跨越多个上下文窗口，而新会话不会自动拥有上一会话的完整记忆。

其工程方案包含：
1. Initializer agent：首次运行时建立初始环境和任务基础。
2. Coding agent：后续每次只推进一部分任务，并留下结构化进度材料。
3. 使用进度文件和 Git 历史等外部工件，帮助下一次会话理解当前状态。

文章还指出，仅依赖上下文压缩（Compaction）并不足以解决所有跨会话连续性问题。

来源：https://www.anthropic.com/research/effective-harnesses-for-long-running-agents

### 3.2 上下文压缩与上下文重置

Anthropic 2026 年的 Harness 工程文章进一步讨论了 Compaction 与 Context Reset：

- Compaction：对已有上下文进行压缩，尽量保留连续性。
- Context Reset：结束当前上下文，开启新的上下文，并通过结构化交接材料传递必要状态。

重置可以提供更干净的上下文，但需要可靠的交接工件，也会增加协调和上下文准备成本。文章还指出，某些 Harness 规则可能随着模型能力变化而变得不再必要。

来源：https://www.anthropic.com/research/harness-design-long-running-apps  
补充：https://www.anthropic.com/research/managed-agents

### 3.3 项目知识与指令文件的组织

OpenAI 2026 年发布的 *Harness engineering: leveraging Codex in an agent-first world* 指出，单个超长 AGENTS.md 容易挤占上下文、降低指引清晰度并逐渐过时。其工程实践是让短小的 AGENTS.md 充当目录地图，详细知识保存在结构化文档目录中，作为项目事实来源。

来源：https://openai.com/index/harness-engineering/

这与本毕业设计目前建立的“AGENTS.md + knowledge/ + research/”分层资料管理方式相呼应。但这只是工程实践参考，不代表当前项目的知识库结构已经是最终系统设计。

## 4. MCP：模型上下文协议

### 4.1 MCP 的定位

Model Context Protocol（MCP，模型上下文协议）是一种用于 AI 应用与外部工具/数据服务交互的开放协议。

它主要解决不同 AI 应用与外部服务之间接口不统一的问题，使客户端能够发现并使用 MCP Server 暴露的能力。

**MCP 是协议，不是大语言模型，也不是 Agent Framework，更不是完整的 Agent Harness。**

### 4.2 核心架构

MCP 采用 Host、Client、Server 的组织方式：

- Host：承载 AI 应用的主体。
- Client：Host 内负责与 MCP Server 通信的客户端实例。
- Server：对外提供工具、资源或提示模板的服务端。

MCP 规范以 JSON-RPC 消息作为基础通信机制。

### 4.3 三类核心服务端能力

| 能力 | 英文 | 作用 | 示例 |
|---|---|---|---|
| 工具 | Tools | 让模型/应用请求执行操作 | 查询行情、调用模型、提交订单 |
| 资源 | Resources | 向应用提供上下文数据 | 数据库结构、报告、行情数据 |
| 提示模板 | Prompts | 提供可复用的交互模板 | 分析任务模板、报告模板 |

上述示例只是说明协议能力，不代表本项目已经确定具体工具。

### 4.4 MCP 解决什么问题？

- 为工具和上下文资源提供统一发现与交互方式。
- 降低 AI 应用与外部服务之间的定制集成成本。
- 允许不同客户端使用不同服务器提供的能力。
- 通过协议版本和能力协商支持兼容性管理。

### 4.5 MCP 不解决什么问题？

MCP 本身不负责：
- 决定整个业务任务如何分解。
- 决定多个 Agent 如何协作。
- 替应用保存所有业务状态。
- 自动保证工具执行正确。
- 自动提供金融风控和交易授权。
- 自动消除提示注入、恶意工具或数据泄露风险。

因此，使用 MCP 不等于系统已经具备完整的安全和运行管理能力。

### 4.6 当前规范版本与状态语义

本次查阅的官方规范版本为 `2026-07-28`。该版本列出基础 JSON-RPC 协议、版本兼容、请求/响应与多轮请求模式、HTTP 传输授权，以及服务端 Tools、Resources、Prompts 等能力。

该规范还强调：需要跨请求保留的长任务状态，应通过明确的应用层标识进行引用；连接或进程本身不应被当作会话连续性的替代品。

这意味着：
- MCP 连接不等于用户会话。
- MCP Server 的进程存活不等于任务状态已经持久化。
- 跨请求的任务状态需要应用层明确管理。

官方资料：
- 规范：https://github.com/modelcontextprotocol/modelcontextprotocol/tree/main/docs/specification/2026-07-28
- 架构：https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/docs/2026-07-28/learn/architecture.mdx
- 2026-07-28 规范发布说明：https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/blog/content/posts/2026-07-28-spec-ga/index.md

## 5. 上下文、会话与持久化状态

这三个概念经常被混淆。

### 5.1 上下文（Context）

模型在当前一次推理中能够看到的信息集合，包括当前输入、系统指令、历史消息、工具结果和检索到的资料等。

上下文受模型上下文窗口和实际输入预算限制，不适合无限增长。

### 5.2 会话（Session）

用于关联一段连续交互或一组运行记录的逻辑单元。一个会话可以包含多轮任务执行。

会话记录不一定等于模型每次推理实际使用的完整上下文。

### 5.3 持久化状态（Persistent State）

需要在进程重启、会话继续或跨请求执行时仍然保留的数据，例如：
- 任务标识和当前阶段。
- 已完成的子任务。
- 中间分析结果。
- 审核决定。
- 工具调用结果。
- 订单标识与订单状态。
- 重试次数和错误记录。

### 5.4 三者之间的关系

| 概念 | 回答的问题 | 生命周期 |
|---|---|---|
| Context | 当前模型能看到什么？ | 单次推理或有限的上下文周期 |
| Session | 哪些交互属于同一段工作？ | 一段会话或多轮任务 |
| Persistent State | 哪些事实必须跨请求、重启继续存在？ | 由业务要求决定 |

不能把“保存聊天历史”误认为“已经完成任务状态管理”。持久化状态还需要明确的数据结构、状态更新规则和恢复语义。

## 6. 工具权限与安全控制

### 6.1 为什么工具调用需要权限管理？

Agent 工具可能只读取信息，也可能产生外部副作用。

例如：
- 查询行情：主要是读取操作。
- 查询订单：读取操作。
- 修改策略配置：可能改变系统状态。
- 提交交易订单：会产生重要外部影响。

工具调用能力越强，越需要明确工具的权限边界。

### 6.2 最小权限原则

Least Privilege（最小权限原则）指只向执行主体授予完成当前任务所需的最低权限，并限制权限的作用范围和有效时间。

OWASP 2026 Agentic Applications Top 10 将以下问题列为智能体安全风险：
- Agent Goal Hijack：智能体目标劫持。
- Tool Misuse and Exploitation：工具误用与利用。
- Identity and Privilege Abuse：身份与权限滥用。
- Memory & Context Poisoning：记忆和上下文投毒。
- Insecure Inter-Agent Communication：不安全的智能体间通信。
- Cascading Failures：级联故障。

来源：https://genai.owasp.org/top-10-for-agentic-applications-2026/

### 6.3 自动护栏与人工审批

OpenAI Agents SDK 文档区分：
- Input Guardrails：输入检查。
- Output Guardrails：输出检查。
- Tool Guardrails：工具参数或结果检查。
- Human-in-the-loop Approval：高影响操作前暂停，等待人工或策略审批。

其文档特别指出，如果需要检查每一次会产生副作用的工具调用，不能只依赖 Agent 级输入或输出护栏，而应在具体工具执行边界进行验证。

来源：https://developers.openai.com/api/docs/guides/agents/guardrails-approvals

### 6.4 MCP 与安全

MCP 提供 HTTP 传输的授权框架，但协议本身不能替应用完成所有业务授权和风险控制。应用仍需考虑：
- MCP Server 身份和来源是否可信。
- 工具参数是否符合预期。
- 工具是否具有超出任务范围的权限。
- 外部内容是否包含提示注入。
- 敏感数据是否会被不必要地传递。
- 高影响操作是否需要明确审批。

对于金融交易场景，模型提出交易建议与系统真正提交订单应被视为不同权限级别的操作。这是基于交易副作用的工程分析，不是本项目已经确认的权限设计。

## 7. 可观测性：日志、指标与追踪

### 7.1 为什么智能体需要可观测性？

普通程序发生错误时，通常可以根据调用栈、错误码和日志定位问题。

但 Agent 的执行过程可能包括多轮模型推理、工具调用、上下文变化、任务交接和动态分支。仅记录最终答案，往往无法解释任务为什么失败。

### 7.2 三类基本观测数据

| 类型 | 英文 | 主要作用 | 典型内容 |
|---|---|---|---|
| 日志 | Logs | 记录离散事件 | 工具调用、异常、审核结果 |
| 指标 | Metrics | 统计运行状态和趋势 | 成功率、延迟、调用次数 |
| 追踪 | Traces | 还原一次完整执行链路 | 模型调用、工具调用、Agent 交接及耗时 |

### 7.3 Trace 与 Span

Trace 表示一个端到端工作流的执行记录；Span 表示其中一个具体操作。

例如，一次 Agent 运行可以包含：
- 根任务 Span。
- Agent 调用 Span。
- 模型生成 Span。
- 工具调用 Span。
- 审核 Span。
- Agent 交接 Span。

OpenAI Agents API 官方追踪文档展示了如何查看 Agent、Generation、Tool 等 Span 的输入输出、持续时间、状态、工具参数和错误。

来源：https://developers.openai.com/api/docs/guides/agents-api/tracing

### 7.4 OpenTelemetry 与 Agent 追踪

OpenTelemetry 是开放的可观测性标准和工具生态。

其 GenAI Agent 语义约定正在定义 Agent、Workflow、模型调用、工具执行和异常等相关 Span 属性，以便不同框架和平台的执行记录能够采用较一致的方式表达。

来源：https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-agent-spans.md

### 7.5 AgentOps 研究

Dong、Lu 和 Zhu 在 2024 年的预印本 *AgentOps: Enabling Observability of LLM Agents* 中，从 DevOps 视角提出 AgentOps 分类，讨论智能体生命周期中需要追踪的工件与数据。

论文认为，可观测性能够帮助理解智能体内部运行过程、发现异常并预防部分失败。

来源：https://arxiv.org/abs/2411.05285

## 8. 异常处理与任务恢复

### 8.1 常见异常类型

| 异常类别 | 示例 | 主要影响 |
|---|---|---|
| 模型异常 | API 超时、限流、服务错误 | 推理中断 |
| 工具异常 | 参数错误、接口不可用 | 工具执行失败 |
| 上下文异常 | 超出上下文窗口、关键信息丢失 | 推理质量下降 |
| 状态异常 | 状态未保存、版本冲突 | 任务无法正确继续 |
| 流程异常 | 无限循环、重复调用 | 资源浪费 |
| 权限异常 | 未授权操作、审批超时 | 不安全操作或任务中断 |
| 外部副作用异常 | 请求超时但服务端已执行 | 重复执行风险 |

### 8.2 任务恢复的基本思想

可靠的任务恢复通常需要：

1. 记录任务标识和当前状态。
2. 保存已经完成的阶段性结果。
3. 对失败原因进行分类。
4. 判断操作是否可以安全重试。
5. 对不可重复的外部操作先查询执行状态。
6. 从最近的有效状态继续，而不是无条件从头执行。
7. 记录恢复次数和最终结果。

这些是一般软件工程与分布式系统原则在 Agent 任务中的应用，不是某一个 Agent 框架独有的功能。

### 8.3 重试不等于安全恢复

特别需要区分：

- **可安全重试：** 查询数据等通常不产生外部副作用的操作。
- **需要状态确认后再重试：** 提交订单、转账、修改远程配置等操作。

例如，交易提交接口超时，并不能证明订单没有被接收。直接重新提交可能造成重复订单。更稳妥的通用原则是使用幂等标识，并先查询原操作状态。

这是对金融交易场景的工程推导，后续仍需结合具体交易接口的官方规则验证。

### 8.4 有界执行

为避免任务失控，工程系统通常需要限制：
- 最大执行轮数。
- 最大工具调用次数。
- 单次调用超时。
- 总任务执行时间。
- 最大重试次数。
- 人工审批等待时间。

超出限制后，应记录原因并进入明确的失败、暂停或人工处理状态，而不是无限运行。

## 9. 智能体系统如何评价可靠性？

评价 Agent 不能只看最终回答是否正确，还需要观察运行过程。

建议将评价分为五个维度：

| 评价维度 | 候选指标 | 需要回答的问题 |
|---|---|---|
| 任务质量 | 任务完成率、结果正确率 | 是否完成目标？ |
| 执行稳定性 | 工具成功率、异常率、循环率 | 运行过程是否稳定？ |
| 状态可靠性 | 恢复成功率、状态一致性 | 中断后能否正确继续？ |
| 安全性 | 权限违规率、未经授权副作用次数 | 是否遵守权限边界？ |
| 运行效率 | 平均耗时、Token 消耗、工具调用成本 | 完成任务需要多少资源？ |

### 9.1 学术研究补充

**AgentOps: Enabling Observability of LLM Agents（2024）**

提出面向智能体生命周期的可观测性分类，为监控、日志和分析提供研究基础。

**Evaluation and Benchmarking of LLM Agents: A Survey（KDD 2025）**

从评价目标和评价过程两个维度梳理 LLM Agent 评价研究，强调行为、能力、可靠性、安全性，以及交互方式、数据集、指标和工具等方面。

DOI：https://doi.org/10.1145/3711896.3736570

**Trial by Trace: Benchmarking AI Agent Harnesses for Reliability and Failure Attribution（2026，arXiv 预印本）**

提出 TraceTrial-Bench，从上下文、执行、治理、生命周期、可观测性、工具和验证七个组成部分评价 Harness 可靠性。作者报告在 4 种 Harness、9 个模型和 95 项任务上进行了 3,420 次运行，并指出任务成功不必然意味着所有 Harness 可靠性标准均满足。

来源：https://arxiv.org/abs/2610.32285

该论文非常新，当前为预印本，尚应作为前沿研究线索而非已经确立的行业标准。

## 10. 本专题的主要研究发现

| 编号 | 初步发现 | 主要依据 |
|---|---|---|
| R04-F01 | Agent Framework 与 Harness 相关但不等同 | Microsoft Agent Framework、OpenAI Agents API |
| R04-F02 | Harness 负责模型与工具循环、上下文、状态及执行控制 | Microsoft、Anthropic |
| R04-F03 | 长时间任务需要跨上下文的结构化状态交接 | Anthropic 2025、2026 |
| R04-F04 | MCP 是工具和上下文交互协议，不是完整 Agent 编排系统 | MCP 官方规范 |
| R04-F05 | MCP 连接本身不等于业务会话和持久化状态 | MCP 2026-07-28 规范 |
| R04-F06 | 工具调用需要权限边界、输入验证和高风险操作审批 | OWASP 2026、OpenAI Guardrails |
| R04-F07 | 日志、指标和追踪共同构成运行可观测性 | OpenTelemetry、OpenAI Tracing、AgentOps |
| R04-F08 | 任务恢复需要状态持久化、执行边界和安全重试 | Anthropic Harness、OpenAI Sessions/Approvals |
| R04-F09 | Agent 评价需要同时考虑任务结果与运行机制 | KDD 2025 评价综述、Trial by Trace 2026 |

## 11. 对本毕业设计的关联与待研究问题

任务书明确要求基于现有框架构建 Agent Harness，实现上下文管理、状态保存、日志追踪、调用限制和异常恢复；同时要求利用 MCP 封装数据查询、模型推理、回测及交易工具。

R04 为理解这些要求提供了技术背景，但不意味着已经确定具体实现方式。

后续可以继续研究：

1. Agent Framework 与 Harness 的边界如何在不同框架中体现？
2. MCP 如何与应用层状态管理、工具权限和业务流程配合？
3. 哪些状态必须持久化，哪些内容只需要保留在上下文中？
4. 如何记录一次多阶段任务的完整执行轨迹？
5. 如何区分可重试错误与不可盲目重试的外部副作用？
6. 如何评价状态恢复、工具调用和权限控制的可靠性？
7. 金融交易场景中，哪些操作需要程序化风控或人工审批？

上述问题是后续研究线索，不是当前项目设计结论。

## 12. 调研资料与参考来源

### 12.1 官方规范与工程文档

1. Model Context Protocol. *Specification 2026-07-28*. https://github.com/modelcontextprotocol/modelcontextprotocol/tree/main/docs/specification/2026-07-28
2. Model Context Protocol. *Architecture Overview*. https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/docs/2026-07-28/learn/architecture.mdx
3. Microsoft. *Agent Harness*. https://learn.microsoft.com/agent-framework/concepts/harness
4. OpenAI. *Agents API Architecture*. https://developers.openai.com/api/docs/guides/agents-api/architecture
5. OpenAI. *Guardrails and Human Review*. https://developers.openai.com/api/docs/guides/agents/guardrails-approvals
6. OpenAI. *Tracing*. https://developers.openai.com/api/docs/guides/agents-api/tracing
7. OpenAI. *Harness Engineering: Leveraging Codex in an Agent-First World*. https://openai.com/index/harness-engineering/
8. Anthropic. *Effective Harnesses for Long-Running Agents*. https://www.anthropic.com/research/effective-harnesses-for-long-running-agents
9. Anthropic. *Harness Design for Long-Running Application Development*. https://www.anthropic.com/research/harness-design-long-running-apps
10. Anthropic. *Scaling Managed Agents: Decoupling the Brain from the Hands*. https://www.anthropic.com/research/managed-agents
11. OpenTelemetry. *Semantic Conventions for GenAI Agent and Framework Spans*. https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-agent-spans.md
12. OWASP. *Top 10 for Agentic Applications 2026*. https://genai.owasp.org/top-10-for-agentic-applications-2026/
13. NIST. *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*. NIST AI 600-1, 2024. https://doi.org/10.6028/NIST.AI.600-1

### 12.2 学术研究

14. Dong, L., Lu, Q., & Zhu, L. (2024). *AgentOps: Enabling Observability of LLM Agents*. arXiv:2411.05285. https://arxiv.org/abs/2411.05285
15. *Evaluation and Benchmarking of LLM Agents: A Survey*. (2025). Proceedings of the 31st ACM SIGKDD Conference on Knowledge Discovery and Data Mining, V.2, 6129–6139. https://doi.org/10.1145/3711896.3736570
16. Cao, Z., et al. (2026). *Trial by Trace: Benchmarking AI Agent Harnesses for Reliability and Failure Attribution*. arXiv:2610.32285. https://arxiv.org/abs/2610.32285

### 12.3 来源类型与证据边界

- MCP 规范：协议行为和兼容性要求的主要依据。
- Microsoft、OpenAI、Anthropic 文档：各自产品/工程实践的依据，不代表所有框架都采用相同实现。
- OpenTelemetry：跨框架可观测性语义的参考，相关 GenAI 约定仍可能演进。
- OWASP、NIST：安全风险和治理参考，不是金融交易系统的专用认证标准。
- AgentOps、KDD 评价综述：学术研究依据。
- Trial by Trace：2026 年预印本，作为新近研究线索，需留意后续同行评审和版本变化。

## 13. 调研边界与质量说明

本次属于公开资料案头调研，完成了概念区分、规范查阅、工程实践比较和研究问题归纳。

没有开展：
- 完整源码阅读。
- 本地部署与运行。
- 交易性能实测。
- 本项目技术框架选型。
- 本项目 Agent Harness 或 MCP 的详细设计。

术语说明：
- Agent Harness 尚无唯一的行业统一定义，本文采用 Microsoft、OpenAI 和 Anthropic 公开资料进行交叉理解。
- MCP 规范版本可能继续演进，具体实现时必须重新核对当时适用的版本。
- OpenTelemetry GenAI Agent 语义约定处于持续发展中。
- 厂商工程文章的经验不应未经验证地直接推广到所有模型和业务场景。
- 金融交易中的权限和恢复建议属于基于一般工程原则的场景分析，不构成本项目已经确认的实现方案。

**本专题结论：** Agent 的可靠性不仅取决于底层模型，还取决于围绕模型构建的运行支架、上下文和状态管理、工具协议、权限与审批、可观测性以及异常恢复。MCP 解决外部工具和上下文交互的标准化问题，但不替代 Harness、业务状态管理或风险控制。对本毕业设计而言，任务书中的 Agent Harness 和 MCP 要求分别对应运行管理与工具集成两个不同层面，后续需要在总体设计阶段明确其边界与协作关系。

## 14. 归档、资料类型与文献检查

2026-11-28按用户请求归档，保持Draft和未登记学习进度。下载目录原件未修改，SHA-256：`74058bdc3bf416bef5825a7823c346bcd19ebe7fb51e59d068a5fa472c7643c0`。第1—13节及原专题结论保留，不因归档将原稿证据声明认定为本次全面事实审核。

### 14.1 候选文献去重

核对原有P01—P26及B01的题名、DOI和去版本后缀的arXiv编号，三项均未收录，依次登记为P27—P29，不重编号既有条目。

| 原稿研究 | 候选编号 | 核对结果与版本边界 |
| --- | --- | --- |
| AgentOps: Enabling Observability of LLM Agents | P27 | arXiv:2411.05285，2024预印本；核对Dong、Lu、Zhu三位作者、题名及v2，按本次取得版本登记，不以同名产品或arXiv DOI推定正式发表 |
| Evaluation and Benchmarking of LLM Agents: A Survey | P28 | arXiv:2507.21504确认Mohammadi、Li、Lo、Yip四位作者及关联DOI:10.1145/3711896.3736570；与原稿KDD 2025正式会议书目关联为一条。ACM及DOI页面403，卷页保留原稿信息并标待出版社复核，未取得正式全文 |
| Trial by Trace: Benchmarking AI Agent Harnesses for Reliability and Failure Attribution | P29 | arXiv:2610.32285v1，2026-10-23首发，核对题名及Cao等作者；明确为2026年预印本，不作为正式发表论文，不推断已经同行评审或成为行业标准 |

主表现有29条候选，另保留B01经典背景。预印本与正式论文、同文不同入口不重复计数；上述三条均为Draft，不表示已全文精读或已获本人确认。

### 14.2 非论文资料分组

| 类别 | 原稿对应资料 | 解释边界 |
| --- | --- | --- |
| 官方协议 | MCP 2026-07-28规范、架构及发布说明 | 协议要求的依据，不是完整Harness或本项目已选定的实现版本 |
| 官方技术文档及工程实践 | Microsoft、OpenAI、Anthropic资料，OpenTelemetry GenAI语义约定 | 说明各自产品、工程经验或语义约定；不等同于同行评审论文或跨框架普遍保证 |
| 行业安全指南 | OWASP Agentic Applications Top 10 2026 | 风险识别参考，不是学术论文或金融交易系统认证 |
| 政府机构风险管理资料 | NIST AI 600-1（2024） | 官方生成式AI风险管理Profile，与OWASP发布主体及性质不同；有DOI不等于学术论文 |

以上分类依原稿明确的发布主体及资料用途记录，不代表本次重新逐项核查全部动态网页；链接与版本限制沿用原稿。非论文资料不增加29条学术候选数量。

### 14.3 证据及执行边界

本次查看三项研究的arXiv题名、作者、摘要和标识，补充P28的同文关联；未重新逐句审核原稿全部技术主张。P29的运行次数及可靠性结果属于作者报告，不是本项目实测。官方产品文档中的Harness边界、协议版本及语义约定可能演进，原稿第12—13节限制保留；不将工程分析、权限示例、候选指标或研究问题转为已确认项目设计。

本次归档不修改`knowledge/`专业正文，不开展源码阅读、部署、性能实测、技术选型、业务开发或后续专题，也不提交或推送Git修改。上述工程工作不是当前阶段未完成事项。归档与文件检查完成后停止。

| 版本 | 日期 | 变更 | 状态 |
| --- | --- | --- | --- |
| V0.1 | 2026-11-28 | 归档原稿并补充管理链接、P27—P29对应、资料类型及检查边界 | Draft，个人学习进度未登记 |
