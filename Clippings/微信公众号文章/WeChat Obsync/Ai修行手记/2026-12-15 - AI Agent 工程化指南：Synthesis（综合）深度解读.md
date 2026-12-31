---
source_url: "https://mp.weixin.qq.com/s?__biz=MzkwOTAxOTY4Nw%3D%3D&mid=2247485462&idx=1&sn=1eec731ae97bb82b1423cbfb63aa7c51&chksm=c19ce2994ea0bc97f445edf3c60714126b86b5eb87a9598a93fa30bcdedb04c5ae2da988bba9"
title: "AI Agent 工程化指南：Synthesis（综合）深度解读"
account: "Ai修行手记"
published_at: "2026-12-15 07:34:00"
saved_at: "2026-12-24 12:19:54"
sync_id: "art_da887f98639b4336903d9716c59d249c"
parse_status: "ok"
---

# AI Agent 工程化指南：Synthesis（综合）深度解读

## 概述

如果说前面的十三个部分是在分别打磨 Agent 的「大脑」（模型）、「手脚」（工具）、「记忆」（Memory）、「神经系统」（编排）和「免疫系统」（安全），那么**第十四部分「Synthesis（综合）」就是把这些零件组装成一台完整机器的总装车间**。

作者在这一部分没有引入任何新框架，而是做了三件更「重」的事情——把前面分析过的 **30+ 个开源框架**的经验，沉淀成一套可以照着抄作业的东西：

- 一张图 ：一张「Agent 团队参考架构（Reference Architecture）」，告诉你一个生产级的多 Agent 系统应该长什么样，每一层该干什么。
- 25 条军规（The 25 Commandments） ：把散落在各处的最佳实践，浓缩成 25 条可以贴墙上的准则，覆盖架构、系统提示、上下文记忆、工具、运维五大方面。
- 一个决策框架（Decision Framework） ：当你面对十几个框架不知道选哪个时，照着这张「问答流程图 + 选型矩阵」走，就能选出最适合的那一个。

这一部分的核心洞察可以一句话概括：**Agent 工程到 2026 年已经不再是「要不要做」的探索，而是「照着什么模式做」的执行。** 架构有参考图，实践有军规，选型有流程图——你要做的不是重新发明轮子，而是站在 30 个框架的肩膀上，把该做的做扎实。

## 摘要内容

### 一、第 56 节：参考架构（The Reference Architecture）

作者基于对全部 30 个框架的分析，总结出了一张「**Agent 团队参考架构**」。它采用经典的**分层设计**，从上到下一共六层。我们自顶向下逐层拆解。

```css
┌──────────────────────────────────────────────────────────────────────┐
│                     AGENT TEAM REFERENCE ARCHITECTURE                  │
│                                                                        │
│  ═══════════════════════  INTERFACE LAYER  ═══════════════════════    │
│  │ CLI │ Web │ Slack │ Discord │ API │ Webhooks │ IDE Extension │     │
│  └─────┴─────┴───────┴─────────┴─────┴──────────┴──────────────┘     │
│                              │                                        │
│  ═══════════════════════  GATEWAY LAYER  ═══════════════════════     │
│  │ Message normalization │ Session management │ Auth │ Rate limit │   │
│  └───────────────────────┴────────────────────┴──────┴───────────┘   │
│                              │                                        │
│  ═══════════════════════  ROUTING LAYER  ═══════════════════════     │
│  │ Classifier (fast, no LLM) → routes to best agent                 │ │
│  │ Fallback: Supervisor agent (LLM-based) for ambiguous cases       │ │
│  └──────────────────────────────────────────────────────────────────┘ │
│                              │                                        │
│  ═══════════════════════  AGENT LAYER  ══════════════════════════    │
│  │                                                                │   │
│  │  ┌─────────────────────────────────────────────────────────┐  │   │
│  │  │  AGENT INSTANCE                                          │  │   │
│  │  │  ┌─────────────────────────────────────┐                │  │   │
│  │  │  │ Prompt Assembly                      │                │  │   │
│  │  │  │ identity + soul + tools(JIT) +       │                │  │   │
│  │  │  │ skills(on-demand) + memory(relevant) │                │  │   │
│  │  │  └─────────────────────────────────────┘                │  │   │
│  │  │                    │                                     │  │   │
│  │  │  ┌─────────────────▼─────────────────┐                 │  │   │
│  │  │  │ Agent Loop (ReAct + Compaction)    │                 │  │   │
│  │  │  │ reason → act → observe → compact?  │                 │  │   │
│  │  │  └─────────────────┬─────────────────┘                 │  │   │
│  │  │                    │                                     │  │   │
│  │  │  ┌─────────────────▼─────────────────┐                 │  │   │
│  │  │  │ Tool Execution (sandboxed)         │                 │  │   │
│  │  │  │ MCP servers + built-in tools       │                 │  │   │
│  │  │  └───────────────────────────────────┘                 │  │   │
│  │  └─────────────────────────────────────────────────────────┘  │   │
│  │                                                                │   │
│  │  Multiply above for each agent in the team:                    │   │
│  │  Planner | Coder | Reviewer | Researcher | Custom              │   │
│  └────────────────────────────────────────────────────────────────┘   │
│                              │                                        │
│  ═══════════════════════  SHARED INFRASTRUCTURE  ════════════════    │
│  │  Memory System │ State Manager │ Observability │ Human-in-the-Loop│
│  │  Compaction    │ Heartbeat     │ Security      │                  │
│  └────────────────────────────────────────────────────────────────┘   │
│                                                                        │
│  ═══════════════════════  CONFIGURATION  ════════════════════════    │
│  │  AGENTS.md  │  SOUL.md  │  CLAUDE.md  │  skills/  │  memory/  │   │
│  │  (what)     │  (how)    │  (persist)   │  (extend) │  (learn)  │   │
│  └─────────────┴───────────┴──────────────┴───────────┴───────────┘   │
└──────────────────────────────────────────────────────────────────────┘
```

#### 第 1 层：接口层（Interface Layer）

这是用户「看得见、摸得着」的入口。一个成熟的 Agent 系统往往要同时支持多种接入方式：

- CLI （命令行）、 Web （网页）、 Slack / Discord （聊天机器人）、 API （给别的程序调用）、 Webhooks （事件触发）、 IDE Extension （如 VS Code 插件）。

> 这一层只负责「接待」——把不同渠道来的请求收进来，交给下一层。

#### 第 2 层：网关层（Gateway Layer）

所有入口的请求在这里被统一处理，做四件事：

- 消息规范化（Message normalization） —— 把 Slack、Web、API 等不同格式的输入，统一成内部标准格式。
- 会话管理（Session management） —— 维护对话的连续性（这是哪一轮、属于哪个会话）。
- 认证（Auth） —— 确认「你是谁、能干什么」。
- 限流（Rate limit） —— 防止请求打爆系统。

> 网关层是「前台」和「大脑」之间的缓冲带，把杂乱的现实世界挡在外面，给内部一个干净、统一的接口。

#### 第 3 层：路由层（Routing Layer）

这一层负责「**把任务分给最合适的 Agent**」。它用了**两级路由**：

- 分类器（Classifier） ：一个 快的、不调用 LLM 的轻量组件，负责绝大多数明确的路由决策（比如判断一句话是要「写代码」还是「查资料」）。
- 兜底的主管 Agent（Supervisor agent） ：当分类器也拿不准（ambiguous cases，模糊情况）时，交给一个 基于 LLM 的 Supervisor 来做更智能的判断。

> 这个「**先用便宜快的规则，搞不定再用贵的 LLM**」的分级思路，是 2026 年多 Agent 系统的标准省钱技巧。

#### 第 4 层：Agent 层（Agent Layer）——核心

这是整个架构的心脏。每个 **Agent 实例（Agent Instance）** 内部又包含三个关键部件，形成一个流水线：

**① 提示词组装（Prompt Assembly）**

每次任务开始时，动态地把以下部件拼装成这个 Agent 这一次的完整提示词：

- identity（身份） + soul（性格/价值观）
- tools（工具） —— JIT（Just-in-Time，即时）加载 ，只装当前任务需要的
- skills（技能） —— on-demand（按需）加载
- memory（记忆） —— 只注入**相关的（relevant）**部分

> 这就是前面反复强调的「**组装而非堆砌（Assemble, don’t monolith）**」——提示词不是写死的一大坨，而是按需拼出来的。

**② Agent 循环（Agent Loop）**

这是 Agent 的「思考-行动」引擎，采用经典的 **ReAct（Reason + Act，推理 + 行动）** 模式，并叠加 **Compaction（上下文压缩）**：

```nginx
reason → act → observe → compact?
（推理 → 行动 → 观察 → 需要压缩吗？）
```

Agent 不断循环：先想，再动手调工具，然后观察结果，判断上下文是不是快满了、要不要压缩，接着继续下一轮。

**③ 工具执行（Tool Execution）**

所有的工具调用都在**沙箱（sandboxed，隔离环境）**里跑，来源有两类：

- MCP servers（MCP 服务端） —— 标准化的外部工具
- built-in tools（内置工具） —— 框架自带的

**团队化**：上面这一整套「Agent 实例」，会**按角色复制多份**，组成一个团队：

```
Planner（规划者） | Coder（编码者） | Reviewer（审查者） | Researcher（研究者） | Custom（自定义）
```

> 每个角色一个实例，各司其职——这就是「多 Agent 团队」的由来。

#### 第 5 层：共享基础设施（Shared Infrastructure）

所有 Agent 都要用的公共能力，作者列了 7 大块：

| 组件 | 作用 |
| --- | --- |
| ** Memory System（记忆系统） ** | 分层记忆：Working（工作记忆）→ Session（会话）→ Long-term（长期）→ Episodic（情景）→ User model（用户模型） |
| ** State Manager（状态管理器） ** | Checkpoints（检查点）、Durable Recovery（持久化恢复）、Branching（分支） |
| ** Observability（可观测性） ** | logs（日志）、traces（追踪）、costs（成本）、metrics（指标）、dashboards（仪表盘） |
| ** Human-in-the-Loop（人在回路） ** | approval queue（审批队列）、escalation policies（升级策略） |
| ** Compaction Engine（压缩引擎） ** | 在 ** 85–92% ** 上下文占用时触发压缩 |
| ** Heartbeat Scheduler（心跳调度器） ** | 周期性主动检查任务列表（proactive checks） |
| ** Security（安全） ** | sandbox（沙箱）、permissions（权限）、injection defense（注入防御）、credential mgmt（凭证管理） |

> 这七块是「**横切关注点（cross-cutting concerns）**」——不属于任何一个 Agent，但每个 Agent 都依赖它们。

#### 第 6 层：配置层（Configuration）——地基

最底层是**用文件来定义一切**，这是 2026 年 Agent 工程的核心范式—— **「配置即代码」**：

| 文件 / 目录 | 职责 | 一句话 |
| --- | --- | --- |
| ** AGENTS.md ** | what（做什么） | 操作指令、任务规则 |
| ** SOUL.md ** | how（怎么做） | 性格、价值观、语气 |
| ** CLAUDE.md ** | persist（持久规则） | 跨压缩存活的硬规则 |
| ** skills/ ** | extend（扩展能力） | 按需加载的技能文件 |
| ** memory/ ** | learn（持续学习） | 积累下来的记忆 |

> 把 Agent 的「灵魂」和「操作手册」写成人类可读、可版本控制的 Markdown 文件——这正是前面「Skills as Markdown」「Separate soul from brain」等军规的落地形态。

**小结**：这张参考架构，本质上是把「**一个会思考、能动手、有记忆、受约束、可观测、还能多人协作**」的 Agent 团队，拆成了六层清晰的责任边界。**你不需要一次全做，但可以照着这张图，知道自己还缺哪一层。**

### 二、第 57 节：25 条军规（The 25 Commandments）

这是本部分的**重头戏**。作者把散落在 30 个框架里的最佳实践，提炼成 **25 条「军规」**，按五个主题分类。我们逐条解读（保留英文原文，附中文说明）。

> 注：原文在「工具（Tools）」一节的编号上沿用了 16–20（与上一节「上下文与记忆」的编号有重复），这里**忠实保留原文编号**，按主题归类呈现。

#### 主题一：架构（Architecture）

**1. Start with one agent.（从一个 Agent 开始。）**
只有当你有**明确、具体的理由**时，才增加更多 Agent。不要为了「看起来高级」而一上来就搞多 Agent。

**2. The loop is simple.（循环本身很简单。）**
把精力投在**包裹循环**的东西上：context（上下文）、tools（工具）、memory（记忆）、compaction（压缩）。真正的功力在循环之外。

**3. Use state machines for multi-agent.（多 Agent 用状态机。）**
LangGraph 的**图（graph）模式**让一切变得**显式（explicit）、可调试（debuggable）、可检查点（checkpointable）**。

**4. Separate planning from execution.（规划与执行分离。）**
Cline 的 **Plan/Act（计划/行动）模式**是这个做法的黄金标准——先想清楚，再动手。

**5. Checkpoint everything.（一切都要打检查点。）**
如果你不能从崩溃中**恢复（resume）**，你就还达不到生产级（production-ready）。

#### 主题二：系统提示（System Prompts）

**6. Assemble, don’t monolith.（组装，而不是堆成整体。）**
提示词由组件拼装而成：identity（身份）、constraints（约束）、tools（工具）、skills（技能）、memory（记忆）。

**7. Separate soul from brain.（把灵魂和大脑分开。）**
 `SOUL.md` （性格/人格）与  `AGENTS.md` （操作/运营）要分开。

**8. Put persistent rules in config files.（把持久规则放进配置文件。）**
 `CLAUDE.md`  能**扛过压缩（survives compaction）**，而对话消息不能。

**9. Use skill catalogs with on-demand loading.（用按需加载的技能目录。）**
轻量的**列表始终在场**，完整的**指令在需要时才加载**。

**10. Give agents roles and backstories.（给 Agent 角色和背景故事。）**
CrewAI 证明了：这能**显著（dramatically）提升输出质量**。

#### 主题三：上下文与记忆（Context & Memory）

**11. Fight context rot from day one.（从第一天起就对抗「上下文腐化」。）**
腐化从**填充到 25%** 就开始了，不是 100%。这就是著名的 **40–60% 规则**（在上下文用到 40–60% 时就要开始管理）。

**12. Re-inject instructions near the end.（在靠近结尾处重新注入指令。）**
这能击败「**指令 fade-out / centrifugation（指令淡化/离心流失）**」——长对话末尾容易被模型遗忘的问题。

**13. Use sub-agents for noisy work.（用子 Agent 干「嘈杂」的活。）**
搜索、探索产生的噪声，留在**子 Agent 自己的上下文**里，别污染主 Agent。

**14. Use structured summaries.（用结构化的摘要。）**
摘要应包含这些段落：**goal（目标）、decisions（决策）、artifacts（产物）、errors（错误）、next steps（下一步）**。

**15. Build tiered memory.（建立分层记忆。）**
Working（工作）→ Session（会话）→ Long-term（长期）→ Episodic（情景）。

**16. Files are the most robust memory.（文件是最健壮的记忆。）**
人类可读、可 Git 追踪、**崩溃也不会丢（crash-proof）**。

**17. Record episodes, not just conversations.（记录「情景」，而不只是对话。）**
记下：**什么有效、什么失败、下次该试什么**。

#### 主题四：工具（Tools）

**16. Design the ACI, not just the prompts.（设计 ACI，而不只是提示词。）**
SWE-agent 的关键洞察：**工具设计 > 提示词工程**。（ACI = Agent-Computer Interface，Agent 可用的工具/命令集合）

**17. Use MCP for extensibility.（用 MCP 做扩展。）**
它是**新兴标准（emerging standard）**。

**18. JIT load tools.（即时加载工具。）**
**每个 Agent 1–5 个**，整个团队**最多 10 个**。

**19. Sandbox everything.（一切都要沙箱。）**
Docker、E2B、worktrees——「**选你的毒药（pick your poison）**」，但一定要沙箱。

**20. Skills as Markdown.（技能即 Markdown。）**
**零重启的扩展性**：丢一个文件进去，就获得一项新能力。

#### 主题五：运维（Operations）

**21. Build in observability from day one.（从第一天就内置可观测性。）**
日志、追踪、成本、指标，一个都不能少。

**22. Human-in-the-loop is a feature.（「人在回路」是一个特性，不是限制。）**
主动设计**审批工作流（approval workflows）**。

**23. Implement heartbeat for proactive agents.（用心跳实现主动型 Agent。）**
定期**检查任务列表（check task lists periodically）**。

**24. Track costs per task.（按任务追踪成本。）**
Agent 的成本**会很快（fast）失控**。

**25. Test compaction.（测试压缩。）**
跑**长对话**，验证**关键信息能否在压缩后存活**。

> **25 条军规速记**：架构上「**先单后多、状态机编排、规划执行分离、凡事打检查点**」；提示词上「**组件化组装、灵魂大脑分开、规则进文件、技能按需加载、给角色背景**」；记忆上「**早抗腐化、末尾补指令、噪声丢子 Agent、结构化摘要、分层记忆、文件最可靠、记录情景**」；工具上「**重 ACI 设计、用 MCP、JIT 加载、全沙箱、技能即 Markdown**」；运维上「**早建可观测、把审批当特性、心跳保主动、按任务算钱、务必测压缩**」。

### 三、第 58 节：决策框架（Decision Framework）

当你面对十几个框架不知道选哪个时，作者给了两套工具：一个**问答流程图**和一个**选型矩阵**。

#### 1. 选择你的技术栈（Choosing Your Stack）——问答流程图

照着下面这条链走，每一步根据答案分流：

```css
问：你在做一个「编码 Agent（coding agent）」吗？
  → 是：从 Claude Agent SDK 起步，或 fork Cline / Roo Code
  → 否：继续往下看
问：你需要「可视化 / 无代码（visual / no-code）」搭建吗？
  → 是：用 n8n（工作流）或 Dify（Agent 平台）或 Langflow
  → 否：继续往下看
问：它是一个「个人助理（personal assistant，跨多平台消息）」吗？
  → 是：从 OpenClaw 或 Hermes Agent 起步
  → 否：继续往下看
问：你需要「多 Agent 编排（multi-agent orchestration）」吗？
  → 要，且需要图控制（graph control）：LangGraph
  → 要，且需要基于角色的团队（role-based teams）：CrewAI
  → 要，且是企业级 / .NET：Microsoft Agent Framework
  → 要，且是 TypeScript：Mastra
  → 不要：继续往下看
问：你需要「极致的类型安全（type safety）」吗？
  → 是：PydanticAI
  → 否：继续往下看
问：你想要「极致的简单（radical simplicity）」吗？
  → 是：smolagents（核心不到 1000 行）
  → 否：用任意 SDK 自己从头构建
```

> 这条流程的精髓在于**先问场景、再选工具**：先确定「你要解决什么问题」，框架自然就被筛出来了。

#### 2. 框架选型矩阵（Framework Selection Matrix）

把「需求 → 最佳选择 → 次优选择」做成一张表，方便快速查阅：

| 需求（Need） | 最佳选择（Best Choice） | 次优选择（Runner-Up） |
| --- | --- | --- |
| ** 编码 Agent（Coding agent） ** | Claude Agent SDK | OpenCode / Cline |
| ** 个人助理（Personal assistant） ** | OpenClaw | Hermes Agent |
| ** 多 Agent 图（Multi-agent graphs） ** | LangGraph | Microsoft Agent Framework |
| ** 基于角色的团队（Role-based teams） ** | CrewAI | MetaGPT |
| ** 可视化搭建（Visual builder） ** | n8n / Dify | Langflow |
| ** 类型安全的 Agent（Type-safe agents） ** | PydanticAI | Mastra |
| ** 最小占用（Minimal footprint） ** | smolagents | mini-swe-agent |
| ** 浏览器自动化（Browser automation） ** | browser-use | Stagehand |
| ** 自我进化（Self-improving） ** | Hermes Agent | OpenClaw + 定制 |
| ** 企业级 Java/.NET ** | Google ADK / MS Agent Framework | AWS Agent Squad |
| ** 并行编码集群（Parallel coding fleet） ** | Composio | 基于 LangGraph 自研 |

#### 3. 何时自研 vs. 何时用框架（When to Build Custom vs. Use a Framework）

**用框架（Use a framework）当：**

- 你的用例正好匹配该框架的设计目标
- 你需要 快速交付（ship fast）
- 框架的约束 不会限制你
- **社区支持（community support）**对你很重要

**自研（Build custom）当：**

- 你的架构 不适合任何现成框架
- 你需要 极致性能（maximum performance）
- 你有特定的**安全 / 合规（security / compliance）**要求
- 你本身就是在 造一个框架（meta）

**混合路线（The hybrid approach）——2026 年最常见：**

- 用框架做 编排（orchestration） ：LangGraph、CrewAI
- 自研 领域专属 Agent（domain-specific agents）
- 用 MCP 做工具集成
- 用 自己的记忆系统（your own memory system）

> 明确指出：**「什么都自己写」和「什么都用框架」都是极端，2026 年的主流是「框架管编排、自研管差异化」的混合模式。**

## 总结

第十四部分「Synthesis（综合）」是整本手册的**总装与收尾**。它不再引入新概念，而是把前十三部分、30+ 个框架的实战经验，结晶成三样可以「照着做」的东西：

- 一张参考架构图 ：把生产级 Agent 团队拆成六层——接口层（接待用户）、网关层（规范化/鉴权/限流）、路由层（轻量分类器 + LLM 主管兜底）、Agent 层（提示词组装 → ReAct+Compaction 循环 → 沙箱内执行工具，并按角色复制成团队）、共享基础设施层（记忆、状态、可观测、人在回路、压缩引擎、心跳、安全）、配置层（AGENTS.md / SOUL.md / CLAUDE.md / skills / memory）。这张图让你能对照着检查「我的系统还缺哪一层」。
- 25 条军规 ：按架构、系统提示、上下文记忆、工具、运维五大主题分类，把零散的最佳实践固化成可执行的准则。核心精神包括「 先单 Agent 后多 Agent、状态机编排、规划执行分离、提示词组件化、灵魂与大脑分离、早抗上下文腐化、文件是最可靠的记忆、重 ACI 设计、JIT 加载工具、全沙箱、把审批当特性、务必测压缩 」等。
- 一个决策框架 ：用「先问场景再选工具」的问答流程图 + 「需求→最佳→次优」的选型矩阵，帮你从十几个框架里快速定位；并明确指出 2026 年的主流是「 框架管编排 + 自研管差异化 + MCP 管工具 + 自有记忆 」的混合路线。

贯穿全篇的一条主线是：**到 2026 年，Agent 工程已经从「能不能做」的探索期，进入「照着成熟模式做」的执行期。** 架构有参考图可抄，实践有军规可循，选型有流程图可依。正如作者在全书结尾所暗示的——你不必重新发明轮子，真正拉开差距的，是谁能把这些**已被 30 个框架验证过的模式**，在自己的场景里**做扎实、做到位**。

## 参考 URL

- 项目仓库（ai-agent-handbook）：https://github.com/vasilyevdm/ai-agent-handbook
- 相关框架（决策框架中提及）：
- Claude Agent SDK：https://github.com/anthropics/claude-agent-sdk-python
- Cline（VS Code Agent，Plan/Act）：https://github.com/cline/cline
- LangGraph（图编排）：https://www.langchain.com/langgraph
- CrewAI（角色化多 Agent）：https://crewai.com
- Microsoft Agent Framework（企业级 .NET）：https://learn.microsoft.com/en-us/agent-framework/
- Mastra（TypeScript 原生）：https://mastra.ai
- PydanticAI（类型安全）：https://ai.pydantic.dev
- smolagents（极简，

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzkwOTAxOTY4Nw%3D%3D&mid=2247485462&idx=1&sn=1eec731ae97bb82b1423cbfb63aa7c51&chksm=c19ce2994ea0bc97f445edf3c60714126b86b5eb87a9598a93fa30bcdedb04c5ae2da988bba9
