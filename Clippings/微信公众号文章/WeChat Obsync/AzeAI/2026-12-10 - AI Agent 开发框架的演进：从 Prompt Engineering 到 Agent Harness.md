---
source_url: "https://mp.weixin.qq.com/s?__biz=MzcwOTQwOTA0Mg%3D%3D&mid=2247485539&idx=1&sn=15c346d2c1b820f6e26e07c966675391&chksm=f527a81ec2502108bdad2ae869311f2800fcd593f6a4be3c763fc2d26f3b35b642c3c64ddc79"
title: "AI Agent 开发框架的演进：从 Prompt Engineering 到 Agent Harness"
account: "AzeAI"
published_at: "2026-12-10 07:50:00"
saved_at: "2026-12-10 23:00:22"
sync_id: "art_37a639df3f5641469538fd59fecf46a2"
parse_status: "ok"
---

# AI Agent 开发框架的演进：从 Prompt Engineering 到 Agent Harness

“过去，开发者主要为确定性计算机编写确定性程序。未来，要为概率性的模型构建可靠的执行环境。

—— Agent 框架的终局 不是框架，是基础设施

> 真正成熟的 AI Agent，不是拥有最大自主权的 Agent，而是在明确约束下，能够稳定、持续、低成本完成真实任务的 Agent。本文从 LangChain、AutoGPT 到 LangGraph、Agent SDK、MCP 与 Agent Harness，理解 AI Agent 开发范式的底层变化。

2023 年，AutoGPT 让很多人第一次看到一种新可能：只给一个目标，AI 就能自己拆解任务、搜索资料、调用工具，最后交付结果。

两年后，真正把 Agent 放进生产环境的团队，先问的却是另一组问题：失败了能不能恢复？成本可控吗？权限边界在哪里？结果由谁验证？

这组问题的变化，正好对应 AI Agent 开发框架的六个阶段。

**//**

## 目录

- ❖ 一、前言：AI Agent 正在成为一种新的软件架构
- ❖ 二、AI Agent 开发框架的演进全景
- ❖ 三、第一阶段：Prompt Engineering
- ❖ 四、第二阶段：LangChain 与 ReAct
- ❖ 五、第三阶段：AutoGPT 与 Multi-Agent
- ❖ 六、第四阶段：LangGraph
- ❖ 七、第五阶段：Agent Runtime 与协议标准化
- ❖ 八、第六阶段：Agent Harness
- ❖ 九、主流 AI Agent 开发框架的技术路线对比
- ❖ 十、未来的 Agent 技术栈：走向分层架构
- ❖ 十一、AI Agent 开发框架的五大发展趋势
- ❖ 十二、开发者应该如何选择 Agent 框架？
- ❖ 十三、结语：Agent 框架的终局不是框架，而是基础设施
- ❖ 参考资料

**//**

## 一、前言：AI Agent 正在成为一种新的软件架构

如果说 2022 年是大语言模型（LLM）的爆发元年，2023 年是 AI Agent 的探索元年，那么 2024 年至 2026 年，则可以看作 AI Agent 从实验性应用走向工程化、标准化和基础设施化的阶段。

过去几年，AI 应用的开发模式发生了深刻变化。

传统软件开发以确定性的代码逻辑为核心，开发者需要预先定义业务流程、执行条件以及异常处理机制。而在 AI Agent 架构中，部分决策逻辑被交给了大语言模型，由模型根据目标、上下文、环境反馈和可用工具，动态决定下一步行动。

这种变化不仅催生了新的应用形态，也催生了一系列全新的开发框架。

从早期的 LangChain、AutoGPT，到多智能体框架 AutoGen、CrewAI，再到面向生产环境的 LangGraph、OpenAI Agents SDK、Google ADK，以及逐渐兴起的 Agent Harness，整个技术生态经历了一次又一次架构升级。

**AI Agent 框架演进的本质，是如何将具有不确定性的模型能力，转化为可靠、可控、可扩展的软件系统。**

**//**

## 二、AI Agent 开发框架的演进全景

![](附件资源/AI%20Agent%20开发框架的演进：从%20Prompt%20Engineering%20到%20Agent%20Harness/img_1.png)

_AI Agent 开发框架的六个演进阶段。各阶段相互重叠，并非严格的替代关系。_

| 阶段 | 代表技术或框架 | 核心关注点 |
| --- | --- | --- |
| 第一阶段 | Prompt、LLM API | 如何使用模型 |
| 第二阶段 | LangChain、LlamaIndex | 如何组合模型与工具 |
| 第三阶段 | AutoGPT、AutoGen、CrewAI | 如何自主完成任务 |
| 第四阶段 | LangGraph | 如何控制复杂执行流程 |
| 第五阶段 | OpenAI Agents SDK、Google ADK、MCP、A2A | 如何运行、集成与协作 |
| 第六阶段 | Claude Agent SDK、Deep Agents、Agent Harness | 如何可靠执行长程任务 |

这条演进路线背后，实际上是 AI 应用开发的核心抽象不断发生变化：从函数到链，从链到循环，从循环到图，再从图扩展到完整的运行环境。

**//**

## 三、第一阶段：

## Prompt Engineering——以模型为中心的应用开发（2020—2022）

在 AI Agent 框架出现之前，大语言模型应用的开发方式非常简单：开发者构造 Prompt，调用模型 API，然后获取生成结果。

python

```
response = llm.generate(prompt)
```

这一时期的核心架构是：

![](附件资源/AI%20Agent%20开发框架的演进：从%20Prompt%20Engineering%20到%20Agent%20Harness/img_2.png)

开发者的主要工作集中在 Prompt Engineering，包括角色定义、Few-shot Learning、Chain of Thought、上下文构造和输出格式约束。

但这种架构存在明显的局限性：模型无法主动获取外部信息，缺乏持续的任务状态，也无法独立完成复杂的多步骤操作。

此时的 AI 更像一个具有自然语言理解能力的函数，而不是一个可以自主执行任务的智能体。

**这一阶段的核心抽象是 Function（函数）。**

**//**

## 四、第二阶段：

## LangChain 与 ReAct——从模型调用到工具编排（2022—2023）

❖

### 4.1 LangChain：AI 应用开发的组件化

2022 年 10 月，LangChain 发布了早期 Python 软件包，成为早期 LLM 应用开发的重要框架之一。

LangChain 的核心思想是将 LLM 应用拆解为一系列可复用、可组合的组件，例如 Model、Prompt、Chain、Tool、Memory、Retriever 和 Output Parser。

![](附件资源/AI%20Agent%20开发框架的演进：从%20Prompt%20Engineering%20到%20Agent%20Harness/img_3.png)

与此同时，LlamaIndex 等框架开始围绕数据索引、知识检索和 RAG（检索增强生成）构建自己的技术体系。

这一阶段的重要贡献，是让开发者不再需要从零构建每一个 AI 应用。

❖

### 4.2 ReAct：Agent Loop 的重要基础

2022 年 10 月，ReAct 论文提出将推理与行动交替执行，让大语言模型在任务执行过程中不断获取外部反馈，并调整后续行动。这成为现代 LLM Agent 的重要基础模式之一。

其核心机制可以概括为：

![](附件资源/AI%20Agent%20开发框架的演进：从%20Prompt%20Engineering%20到%20Agent%20Harness/img_4.png)

一个最简化的 Agent Loop，可以用以下伪代码表示：

![](附件资源/AI%20Agent%20开发框架的演进：从%20Prompt%20Engineering%20到%20Agent%20Harness/img_5.png)

> 以上仅为概念性伪代码。生产实现还需要最大执行步数、预算控制、超时、权限检查、错误处理以及模型消息协议等机制。

与传统 Chain 不同，Agent 的执行路径不再完全由开发者预先定义，而是由模型根据环境反馈动态决定。

这意味着控制权发生了第一次重要转移：**从开发者编写的固定流程，转向由模型参与决策的动态流程。**

**这一阶段的核心抽象是 Chain（链）和 Loop（循环）。**

**//**

## 五、第三阶段：

## AutoGPT 与 Multi-Agent——自主智能体的探索（2023—2024）

❖

### 5.1 AutoGPT：从回答问题到完成目标

2023 年，AutoGPT 等项目迅速走红，推动了自主智能体概念的普及。

AutoGPT 尝试解决一个更具挑战性的问题：用户是否可以只提供一个目标，而由 AI 自主完成剩余工作？

例如，用户提出“调研新能源汽车行业，并撰写一份市场分析报告”，Agent 就需要自主拆解任务、搜索资料、分析信息、生成报告，并检查任务是否完成。

这种架构通常由以下模块组成：

![](附件资源/AI%20Agent%20开发框架的演进：从%20Prompt%20Engineering%20到%20Agent%20Harness/img_6.png)

但早期自主 Agent 很快暴露出一系列问题，包括无限循环、目标偏移、上下文膨胀、错误累积、Token 成本失控，以及复杂任务成功率不稳定。

这些问题说明，能够自主执行任务，并不意味着能够可靠地完成任务。

❖

### 5.2 AutoGen 与 CrewAI：从单智能体到多智能体

为了提高复杂任务的处理能力，开发者开始尝试 Multi-Agent System（多智能体系统）。

微软的 AutoGen 通过多个 Agent 之间的消息交互和协作完成复杂任务。CrewAI 则强调角色、任务、团队和流程等组织化抽象。

![](附件资源/AI%20Agent%20开发框架的演进：从%20Prompt%20Engineering%20到%20Agent%20Harness/img_7.png)

_典型的 Supervisor 多智能体协作模式。_

多智能体架构的价值在于专业化分工、上下文隔离、并行执行和交叉验证。

然而，多 Agent 并不必然比单 Agent 更强。增加 Agent 数量也可能带来通信成本、协作冲突、执行延迟以及更复杂的调试问题。

事实上，许多多智能体系统使用同一个 LLM，配合不同的 Prompt 和工具权限，模拟不同角色。

因此，多智能体架构应当被视为一种解决复杂任务的设计模式，而非所有 AI 应用的默认方案。

**这一阶段的核心抽象是 Agent（智能体）和 Team（团队）。**

**//**

## 六、第四阶段：

## LangGraph——从自主智能体到可控工作流（2024—2025）

随着 AI Agent 进入企业生产环境，开发者逐渐意识到，真正重要的不仅是自主性，还有系统的确定性、可靠性和可维护性。

2024 年 1 月，LangGraph 推出，将图结构引入 Agent 编排。

LangGraph 的出现代表着 Agent 开发思路的一次重要转变：不再让模型完全控制整个执行流程，而是让模型在开发者定义的架构约束下进行动态决策。

❖

### 6.1 从 Chain 到 Graph

**Chain：固定执行路径**

![](附件资源/AI%20Agent%20开发框架的演进：从%20Prompt%20Engineering%20到%20Agent%20Harness/img_8.png)

**Graph：条件分支、循环与动态决策**

![](附件资源/AI%20Agent%20开发框架的演进：从%20Prompt%20Engineering%20到%20Agent%20Harness/img_9.png)

图结构让 Agent 可以支持条件路由、循环执行、并行任务、人工审批和共享状态。

其核心技术思想可以归纳为：

| 抽象 | 职责 |
| --- | --- |
| State | 保存任务执行状态 |
| Node | 执行模型调用或业务操作 |
| Edge | 定义执行路径 |
| Conditional Edge | 动态决定下一步操作 |
| Checkpoint | 持久化执行状态 |
| Interrupt | 暂停执行并等待外部输入 |

❖

### 6.2 Agent Workflow 与 Autonomous Agent 的融合

企业级 Agent 往往需要在确定性和自主性之间取得平衡。

例如，一个金融业务 Agent 可以自主分析客户需求、检索相关资料和生成建议，但涉及交易、资金转移等高风险操作时，必须经过确定性的权限校验和审批流程。

Anthropic 在 2024 年发布的 《Building Effective Agents》 中，也明确区分了由代码控制执行路径的 Workflow 和由模型动态决定行动的 Agent，并建议根据实际任务选择适当的复杂度。

LangGraph 等框架进一步将持久化执行、人工介入和流式输出纳入运行时能力。2025 年，LangChain 与 LangGraph 相继进入 1.0 版本阶段。

**这一阶段的核心抽象是 Graph（图）和 State（状态）。**

**//**

## 七、第五阶段：

##

##

##

##

## Agent Runtime 与协议标准化（2025—2026）

进入 2025 年，AI Agent 开发框架开始出现两个明显的趋势：一是由模型厂商提供更完整的 Agent SDK，二是不同 Agent、工具和应用之间逐渐建立标准化协议。

❖

### 7.1 模型厂商开始布局 Agent 开发生态

2025 年 3 月，OpenAI 推出 Responses API 和 Agents SDK，提供工具调用、Agent Handoff、Guardrails 和 Tracing 等能力。

Google 推出 Agent Development Kit（ADK），构建覆盖 Agent 开发、调试、部署及多智能体协作的技术体系。

微软则通过 Microsoft Agent Framework 整合 AutoGen 与 Semantic Kernel 的技术路线，将智能体抽象、企业级中间件、状态管理和图式工作流结合起来。

这意味着 Agent 框架的竞争，正在从简单的 API 封装，转向完整的应用开发与运行生态。

❖

### 7.2 MCP：工具与数据连接的标准化

2024 年 11 月 25 日，Anthropic 正式发布 Model Context Protocol（MCP）。

在 MCP 出现之前，每个 Agent 框架通常都需要自行开发不同的工具适配器。

![](附件资源/AI%20Agent%20开发框架的演进：从%20Prompt%20Engineering%20到%20Agent%20Harness/img_10.png)

_图中的协议接口是概念性抽象，并非中央服务器。实际连接由 Host 内部的 MCP Client 与相应 MCP Server 建立。_

MCP 通过标准化接口，使 AI 应用能够发现和使用外部工具、资源及提示模板，减少重复集成的成本。

可以将其类比为 AI 应用连接外部能力的通用接口。但 MCP 并不意味着所有工具自动安全可信，权限控制、身份认证、数据隔离仍需要应用系统负责。

❖

### 7.3 A2A：智能体之间的协作协议

2025 年 4 月 9 日，Google 发布 Agent2Agent Protocol（A2A），旨在解决不同厂商、不同框架构建的 Agent 之间的互操作问题。

MCP 与 A2A 分别解决不同层面的问题。

| 维度 | MCP | A2A |
| --- | --- | --- |
| 连接对象 | AI 应用与工具、数据 | Agent 与 Agent |
| 核心能力 | 工具调用、资源访问 | 能力发现、任务委托与协作 |
| 典型场景 | Agent 查询数据库 | Agent 委托另一 Agent 调研 |
| 架构定位 | 工具连接协议 | 智能体协作协议 |

![](附件资源/AI%20Agent%20开发框架的演进：从%20Prompt%20Engineering%20到%20Agent%20Harness/img_11.png)

当工具调用与 Agent 协作逐渐实现标准化后，开发框架便有机会将更多精力集中在执行效率、上下文管理、任务调度和运行可靠性上。

**这一阶段的核心抽象是 Runtime（运行时）和 Protocol（协议）。**

**//**

## 八、第六阶段：

## Agent Harness——从开发框架到智能体基础设施（2026 年及以后）

Agent 开发领域一个值得关注的变化，是 Harness Engineering（智能体运行支撑系统工程）的兴起。

早期开发者关注的是如何写好 Prompt，后来关注的是如何编排 Agent。而现在，一个更重要的问题正在出现：

**如何为 AI 模型构建一个能够持续工作、管理上下文、自我检查、操作环境并从失败中恢复的执行系统？**

❖

### 8.1 什么是 Agent Harness？

如果说 LLM 是智能体的大脑，那么 Agent Harness 就是围绕大脑构建的一整套工作机制。

它不仅负责模型调用，还负责上下文管理、任务规划、工具执行、工作空间、记忆、子智能体、权限控制和结果验证。

![](附件资源/AI%20Agent%20开发框架的演进：从%20Prompt%20Engineering%20到%20Agent%20Harness/img_12.png)

_Agent Harness 概念架构：模型与外部运行支撑系统共同组成可执行的 Agent。_

Anthropic 在 2025 年 11 月发布了关于长时间运行 Agent 的 Harness 研究，探讨如何通过 Harness Design 改善复杂软件开发任务的表现。

LangChain 也将自身开源技术栈划分为三个层次：LangChain 提供框架组件，LangGraph 提供持久化运行时，Deep Agents 提供包含规划、文件系统、子智能体和上下文管理的 Harness。

OpenAI Agents SDK 等框架也在向更完整的工具执行、沙箱及长程任务支撑能力扩展。

这些变化表明，框架正在从模型调用的封装层，演变为模型执行任务所依赖的基础设施。

❖

### 8.2 从 Prompt Engineering 到 Context Engineering

**Prompt Engineering** 解决的是如何向模型提出一个好的问题。

**Context Engineering** 解决的是在任务执行的每一个阶段，应该向模型提供什么信息。

对于长程任务而言，Agent 可能需要持续执行数百次工具调用。如果将所有历史信息都放进上下文窗口，不仅成本高昂，也可能导致模型注意力分散。

因此，现代 Agent 需要具备上下文压缩、按需加载、文件系统记忆、历史信息检索、子智能体上下文隔离和任务状态持久化等能力。

上下文不再只是一个字符串，而是需要被动态管理的计算资源。

❖

### 8.3 从 Context Engineering 到 Harness Engineering

| 工程范式 | 核心问题 |
| --- | --- |
| Prompt Engineering | 如何让模型更好地理解指令？ |
| Context Engineering | 如何在正确的时间提供正确的信息？ |
| Harness Engineering | 如何让模型在复杂环境中可靠地完成任务？ |

三者不是相互替代，而是逐层扩展。

Harness Engineering 的价值，在于**把模型不擅长稳定处理的部分交给外部工程机制**，例如任务检查点、自动化测试、权限验证、失败重试、资源限制和工作成果评估。

未来，Agent 能力的提升将不仅依赖模型参数、推理能力和训练数据，也将越来越取决于模型所处的执行环境与反馈机制。

**这一阶段的核心抽象是 Harness（运行支撑系统）和 Environment（执行环境）。**

**//**

## 九、主流 AI Agent 开发框架的技术路线对比

主流框架逐渐形成了不同的技术路线。

| 框架 | 核心抽象 | 主要定位 |
| --- | --- | --- |
| LangChain | Component / Agent | 通用 AI 应用与智能体开发 |
| LangGraph | State Graph | 有状态、可控的复杂工作流 |
| LlamaIndex | Data / Index | 知识检索与数据智能体 |
| AutoGPT | Goal / Task | 自主任务执行探索 |
| AutoGen | Conversation | 多智能体消息协作 |
| CrewAI | Role / Crew / Flow | 角色化团队与任务编排 |
| Semantic Kernel | Plugin / Kernel | 企业应用与 AI 能力集成 |
| Microsoft Agent Framework | Agent / Workflow | 企业级智能体与工作流 |
| OpenAI Agents SDK | Agent / Handoff | 轻量智能体开发与执行 |
| Google ADK | Agent / Event / Session | 智能体开发与部署生态 |
| Pydantic AI | Typed Agent | 类型安全与结构化输出 |
| Claude Agent SDK | Agent Harness | 长程任务与工具执行 |
| Deep Agents | Harness / Subagent | 规划、记忆与复杂任务执行 |
| Dify / Coze | Visual Workflow | 低代码 AI 应用开发 |

需要注意的是，这些框架并不完全处于同一个抽象层次。例如 MCP 是协议，LangGraph 偏向编排运行时，Deep Agents 偏向 Harness，而 Dify 更接近应用开发平台。

因此，未来的技术选型很可能不是选择一个框架解决所有问题，而是组合不同层次的基础设施。

**//**

## 十、未来的 Agent 技术栈：走向分层架构

随着生态不断成熟，AI Agent 技术栈可能逐渐形成类似传统云计算的分层体系。

![](附件资源/AI%20Agent%20开发框架的演进：从%20Prompt%20Engineering%20到%20Agent%20Harness/img_13.png)

_Agent Stack 概念性参考架构，并非行业统一的七层标准。协议、模型与运行时在实际系统中可以横跨多个层次，图示不代表严格调用关系。_

在这个架构中，模型只是整个系统的一部分。

Agent 系统的实际能力，可以用一个概念性公式来表达：

text

```
Agent Capability ≈ Model + Context + Tools + Runtime + Evaluation
```

即使使用相同的大语言模型，不同的上下文管理、工具设计、执行环境和评估机制，也可能导致截然不同的任务表现。

这也是为什么未来 AI 应用的竞争壁垒，不一定只来自更强的模型，而可能来自更成熟的 Agent Engineering。

**//**

## 十一、AI Agent 开发框架的五大发展趋势

❖

### 11.1 从重框架走向轻量化、模块化

早期框架通过大量抽象降低开发门槛，但随着模型原生工具调用能力增强，一些中间封装的价值正在下降。

未来框架可能更加聚焦于少量核心抽象，例如 Agent、Tool、State、Session、Runner 和 Middleware。

简单应用使用轻量 SDK，复杂应用使用独立的运行时和 Harness。

❖

### 11.2 从短任务走向 Long-running Agent

传统 Chatbot 的生命周期通常是一次请求和一次响应。

未来的 Agent 则可能持续执行数小时甚至数天，完成软件开发、行业研究、数据分析以及复杂业务流程。

这要求 Agent Runtime 具备 **Durable Execution（持久化执行）能力**，包括断点恢复、异步任务、状态持久化、事件驱动和人工介入机制。

Agent 开发将越来越接近分布式系统开发，而不再只是简单的 API 调用。

❖

### 11.3 从 Multi-Agent 走向分布式 Agent 网络

今天的 Multi-Agent 通常是在同一个应用内部定义多个角色。

未来，不同组织、不同平台和不同开发框架中的 Agent，可能通过 A2A 等协议实现能力发现、任务委托和跨系统协作。

例如，一个企业采购 Agent 可以与供应商 Agent、财务 Agent、合同审核 Agent 和物流 Agent 协同工作。

这种模式有机会形成跨组织的 Agent Network，但其前提是可靠的身份认证、信任体系、权限管理以及责任边界。

❖

### 11.4 从模型评估走向 Agent 系统评估

传统 LLM 评估主要关注模型回答的准确性，而 Agent 系统的评估必须覆盖完整的执行过程。

| 评估指标 | 衡量内容 |
| --- | --- |
| Task Success Rate | 任务最终成功率 |
| Tool Accuracy | 工具选择与调用准确率 |
| Cost per Task | 单个任务执行成本 |
| Execution Latency | 任务完成耗时 |
| Recovery Rate | 发生错误后的恢复能力 |
| Human Intervention Rate | 人工介入比例 |
| Safety & Compliance | 安全与合规表现 |

未来的 Agent 框架将更加重视 Tracing、Observability、Evals 和持续优化。

Agent 开发也将逐渐形成类似 DevOps、MLOps 的工程体系，即 AgentOps。

❖

### 11.5 从 Agent Framework 走向 Agent OS

更长期来看，Agent 基础设施可能逐渐具备一些类似操作系统的能力。

| 传统操作系统 | Agent 基础设施的对应概念 |
| --- | --- |
| Process | Agent Instance |
| CPU Scheduling | Model / Task Scheduling |
| Memory Management | Context Management |
| File System | Agent Workspace |
| System Call | Tool Calling |
| IPC | Agent Communication |
| Access Control | Agent Permissions |
| Process Monitoring | Agent Observability |

这种类比并不意味着 Agent OS 已经形成统一标准，而是说明 Agent 基础设施正在面临与操作系统相似的资源管理、任务调度、安全隔离和进程协作问题。

未来的 Agent OS，可能成为智能体应用与底层模型、计算资源之间的重要基础设施。

**//**

## 十二、开发者应该如何选择 Agent 框架？

框架选型不应仅仅取决于流行程度，而应取决于任务复杂度、执行风险、状态管理需求和业务约束。

| 应用场景 | 建议关注的框架 | 选型依据 |
| --- | --- | --- |
| 简单工具调用与 AI 助手 | 原生模型 SDK / OpenAI Agents SDK / Pydantic AI | 减少不必要的抽象层，使用轻量 Agent Loop 与结构化输出 |
| 企业知识库与 RAG | LlamaIndex / LangChain | 优先解决数据接入、知识索引、检索质量和回答可信度 |
| 复杂业务流程与人工审批 | LangGraph / Microsoft Agent Framework | 显式状态、流程编排、检查点与人工审批 |
| 多智能体团队协作 | CrewAI / Google ADK / Microsoft Agent Framework | 角色分工、消息交互、并行任务与协作机制 |
| 长程任务与自主软件开发 | Claude Agent SDK / Deep Agents / 支持沙箱的 Agents SDK | 上下文压缩、文件系统、持久化执行、沙箱隔离与成果验证 |
| 低代码快速搭建 | Dify / Coze | 可视化工作流快速验证业务场景，再逐步定制复杂运行机制 |

在实际项目中，建议遵循最小复杂度原则：能用单次 LLM 调用解决的问题，不必使用 Agent；能用单 Agent 解决的问题，不必使用 Multi-Agent；能用确定性工作流解决的问题，不必追求完全自主。

只有当额外的架构复杂度能够带来可衡量的业务价值时，才应该引入更复杂的框架。

**//**

## 十三、结语：Agent 框架的终局不是框架，而是基础设施

回顾 AI Agent 开发框架的演进过程，可以发现，其核心一直围绕着一个问题：如何将大语言模型的智能转化为现实世界中的执行能力。

![](附件资源/AI%20Agent%20开发框架的演进：从%20Prompt%20Engineering%20到%20Agent%20Harness/img_14.png)

过去，开发者主要为确定性计算机编写确定性程序。

未来，开发者还需要为具有概率性、推理能力和自主决策能力的模型，构建可靠的执行环境。

这一变化意味着软件工程的重心正在扩展：从编写业务逻辑，到设计智能体的能力、上下文、目标、约束和反馈机制。

在这个过程中，Prompt Engineering、Context Engineering、Agent Engineering 和 Harness Engineering 将共同构成新一代 AI 软件工程体系。

**真正成熟的 AI Agent，不是拥有最大自主权的 Agent，而是在明确约束下，能够稳定、持续、低成本地完成真实任务的 Agent。**

当 Agent 框架逐渐演变为 Agent Runtime、Agent Harness，乃至 Agent OS 时，我们看到的可能不仅是一个开发工具生态的演进，更是一种新的软件计算范式的形成。

**//**

## 参考资料

- ❖ ReAct: Synergizing Reasoning and Acting in Language Models（2022）
- ❖ AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation
- ❖ LangGraph 官方发布文章（2024）
- ❖ Anthropic: Building Effective Agents（2024）
- ❖ Model Context Protocol
- ❖ Google Agent2Agent Protocol（2025）
- ❖ OpenAI Agents SDK
- ❖ Microsoft Agent Framework
- ❖ Effective Harnesses for Long-running Agents（2025）
- ❖ Harness Design for Long-running Application Development
- ❖ Deep Agents、LangChain 与 LangGraph 的架构定位

_说明：本文以 LLM Agent 为主要研究对象，采用技术架构演进而非框架发布顺序进行阶段划分。六阶段演进模型、七层参考架构以及 Agent OS 的发展方向属于本文的归纳与趋势分析，并非已经确立的行业标准。本文档整理自 2026 年 12 月，参考链接及框架版本信息沿用原文，未重新进行实时核验。_

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzcwOTQwOTA0Mg%3D%3D&mid=2247485539&idx=1&sn=15c346d2c1b820f6e26e07c966675391&chksm=f527a81ec2502108bdad2ae869311f2800fcd593f6a4be3c763fc2d26f3b35b642c3c64ddc79
