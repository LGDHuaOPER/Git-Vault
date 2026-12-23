---
source_url: "https://mp.weixin.qq.com/s?__biz=MzkwOTAxOTY4Nw%3D%3D&mid=2247485408&idx=1&sn=71893310a8ba1a68ef4ddc0e882f6cd5&chksm=c0c058a8f7b7d1be0c8becd8a3211dec5a6914ab933d6bef37d5403309a3c4f8a4599398a997"
title: "AI Agent 工程化指南：Foundation（基础）深度解读"
account: "Ai修行手记"
published_at: "2026-11-26 07:42:24"
saved_at: "2026-12-15 00:32:38"
sync_id: "art_9feab36fd7d24281bf622e21812a6f1c"
parse_status: "ok"
---

# AI Agent 工程化指南：Foundation（基础）深度解读

## 概述

在开始搭建任何 Agent 之前，有一个最基础、却最容易被跳过的问题必须先回答清楚：**到底什么才叫「Agent」？**

2026 年，「Agent（智能体）」这个词被用得太滥了。一段固定的自动化脚本、一个带分支判断的工作流、一个能聊天的机器人……似乎都能往「Agent」这个筐里装。但如果连「Agent 是什么、不是什么」都分不清，后面的架构选型、自主级别、多智能体协作就全都失去了坐标。

第一部分「基础（Foundations）」就是要帮我们把地基打牢，它只聚焦三件事：

- Agent 的准确定义 ：一句话讲清 Agent 的本质，以及它和 Pipeline（流水线）、Workflow（工作流）的根本区别。Anthropic 和 OpenAI 这两家头部厂商又是怎么定义它的？
- Agent 的分类体系 ：从「自主程度」「应用领域」「系统架构」三个维度，给市面上五花八门的 Agent 建立一张清晰的地图（三张表）。
- Agent 的光谱 ：为什么真实系统往往不是非黑即白，而是落在「确定性 ↔ 自主性」之间的一段区间上？2026 年的整体趋势又往哪个方向走？

这一部分的核心立场非常鲜明：**Agent 的本质不在于它用了多少花哨的工具、做了多复杂的规划，而只在于一件事——把「控制流（control flow）」交给大模型（LLM）来动态决定。** 其余的一切，都是建立在这个内核之上的增强。

## 摘要内容

### 一、什么是 Agent（What Is an Agent）

**一句话定义**

> Agent 就是一个**由 LLM 动态决定应用程序控制流**的系统。就这么简单。

这句话是整本手册的基石。理解它的关键在于「**控制流（control flow）**」这四个字——也就是「下一步该做什么、按什么顺序做、要不要调用工具、什么时候停」这些决策权归谁。

- 在传统程序里，控制流是 开发者 用代码写死的（  `if...else`  、  `for`  循环）。
- 在 Agent 里，控制流是 模型 在运行时根据上下文自己决定的。

手册特别强调：**工具（tools）、记忆（memory）、规划（planning）、多智能体（multi-agent）** 这些听起来很高级的东西，统统都是在上述这个核心思想之上的**增强（enhancement）**，而不是 Agent 的本质。不要被这些名词吓到——内核其实朴素得惊人。

**最简 Agent：一个 7 行循环**

手册给出了一个「最小可能」的 Agent，朴素到只有 7 行：

```python
while True:
    response = llm(messages)
    if response.has_tool_calls:
        results = execute(response.tool_calls)
        messages.append(results)
    else:
        return response.text
```

读懂这个循环，就读懂了所有 Agent 的心脏：

- 让 LLM 基于当前的消息历史  `messages`  生成一次回复。
- 如果回复里 包含工具调用（  `has_tool_calls`  ） ，就去真正执行这些工具调用，把结果拿回来，再追加进消息历史。
- 如果回复里 没有工具调用 ，说明模型认为「事情办完了、该给最终答案了」，于是返回文本、结束循环。

这个小小的  `while`  循环被称为「内核（kernel）」，它强大到足以驱动从极简的  `mini-swe-agent` （仅 100 行代码，在 SWE-bench 上拿到 74% 的成绩）到爆火的 OpenClaw（21 万 GitHub stars）等一切系统。

手册点出一个深刻的洞察：**真正的「 sophistication（精妙之处）」不在于循环本身，而在于「包裹这个循环」的外围设计**——比如怎么组织记忆、怎么设计工具、怎么做错误恢复。内核永远朴素，功力全在包装。

**两家巨头的定义**

手册引用了 Anthropic 和 OpenAI 这两家最具影响力的厂商给出的官方定义，二者侧重点略有不同，但内核一致：

- Anthropic 的定义 ：「模型根据上下文，自己决定控制流和工具的使用。」 它特别点出了与 Pipeline 的关键区别： 在 Pipeline 里，是开发者把一系列 LLM 调用的顺序硬编码（hardcode）死的；而在 Agent 里，是模型自己决定下一步做什么。
- OpenAI 的定义 ：「Agent 是一个能够 独立 代表用户完成任务的系统，它借助工具和推理来 应对不确定性（ambiguity） 、并 自主地做出决策 。」 这个定义多强调了两个词：一是「应对 不确定性 」——Agent 要能处理那些没有被预先规定好的模糊情况；二是「 自主（autonomously） 」——它能自己拿主意，而不是步步等人下指令。

把两个定义合起来，Agent 的画像就完整了：**一个把控制流交给模型、能自主决策、能应对模糊情境、能调用工具真正把事情办成的系统。**

#### Agent vs. Workflow vs. Pipeline（三者对比）

为了把「Agent 到底特别在哪里」讲透，手册用一段 ASCII 图把三个容易混淆的概念并排摆出来：

```sql
Pipeline:     Step A → Step B → Step C  (hardcoded sequence)
Workflow:     Step A → [if X: Step B, else: Step C] → Step D  (hardcoded branching)
Agent:        LLM decides → [any step] → LLM decides → [any step] → ...  (dynamic)
```

逐个解释：

- Pipeline（流水线） ：步骤 A → B → C 一条直线走到底， 顺序是写死的 。就像工厂的流水线，每个工件都经过完全相同的工序，没有任何判断。
- Workflow（工作流） ：在 Pipeline 的基础上加了 写死的分支（hardcoded branching） ——「如果出现 X 就走 B，否则走 C」，最后汇合到 D。注意， 分支的条件和走向依然是开发者提前定好的 ，模型没有发言权。
- Agent（智能体） ：每一步「接下来走哪一步」都由 LLM 动态决定 ，可以跳向任何步骤，没有预设的轨道。这才是它和前两者的本质分野。

**一个重要的现实判断：真实系统往往是「混合体」**

手册没有把三者对立起来，而是指出了一个更务实的洞察：

> **LangGraph 故意模糊了这条界线**——它让你用同一套原语（primitives），既能搭 Workflow，也能搭 Agent。背后的理念是：**大多数生产级系统都是「混合体（hybrids）」。**

换句话说，你不该执着于「我做的到底算不算纯 Agent」这种洁癖问题。真正好的工程实践是：

- 在需要 确定性、可预测 的地方，用 Workflow 式的固定结构 兜底；
- 在确实需要 灵活性、判断力 的地方，才嵌入 Agent 式的自主决策 。

即「**以确定性的骨架为主，在必要的节点上点缀自主性**」。这也是 2026 年落地系统的主流形态。

### 二、Agent 的分类体系（Taxonomy of Agents）

市面上的 Agent 五花八门，名字层出不穷。为了不被绕晕，手册从**三个相互正交的维度**给它们建立了分类地图。这三张表是这一节的绝对重点，务必逐一读懂。

#### 分类维度一：按自主级别（By Autonomy Level）

这是最重要的一张表，它用 **L1–L5** 五个级别，刻画了一个 Agent「从完全被动到高度自主」的成长阶梯：

| 级别 | 描述 | 例子 |
| --- | --- | --- |
| ** L1: Chatbot（聊天机器人） ** | 只回答问题， ** 不调用任何工具 ** | 基础版 ChatGPT |
| ** L2: Tool-User（工具使用者） ** | ** 被要求时 ** 才会调用工具 | 带搜索功能的 Claude |
| ** L3: Task Solver（任务解决者） ** | ** 自主地 ** 解决被定义清楚的任务 | SWE-agent、Aider |
| ** L4: Autonomous（自主型） ** | ** 自己设定目标 ** 、主动开展工作 | OpenClaw 的 heartbeat（心跳）、Hermes |
| ** L5: Self-Improving（自我进化型） ** | ** 随时间推移不断提升自身能力 ** | Hermes 的自我进化 |

把这张表读「活」的几种理解：

- L1 → L2 的跨越 ，是从「只会动嘴」到「开始动手」：L2 的关键限制是「 被要求时（when asked） 」——它不会主动用工具，你让它查它才查。
- L2 → L3 的跨越 ，是从「被动听令」到「主动解题」：L3 的关键词是「 自主地（autonomously） 」解决一个 已被定义清楚的任务 。给它一个目标，它自己规划步骤、调用工具、跑到终点。SWE-agent、Aider 这类编程 Agent 就是典型。
- L3 → L4 的跨越 ，是从「解决别人给的任务」到「自己给自己定目标」：L4 会**主动（proactively）**工作，比如 OpenClaw 的「心跳（heartbeat）」机制会定时自我触发去做事，不需要人在场。
- L4 → L5 的跨越 ，是从「会做事」到「会进化」：L5 能在运行过程中 不断改进自己的能力 ，是当前的最前沿（frontier）。手册举的例子是 Hermes 的「自我进化（self-evolution）」，其相关论文在 ICLR 2026 上被评为 Oral（口头报告，代表顶级认可）。

这张 L1–L5 表其实是后文「Agent 光谱」的离散版本，先记住这五个台阶，下面看光谱就会很顺。

#### 分类维度二：按应用领域（By Domain）

第二张表按「Agent 用在哪个行业场景」来分类。注意每个领域都配了代表性产品和该领域的「关键特征（Key Characteristics）」——这些特征往往就是该类 Agent 最核心的工具能力：

| 领域 | 代表产品 | 关键特征 |
| --- | --- | --- |
| ** Coding（编程） ** | Claude Code、OpenCode、Cline、Aider、SWE-agent、Goose | 文件编辑、终端（terminal）、Git、LSP（语言服务协议） |
| ** Personal（个人助理） ** | OpenClaw、Hermes Agent | 跨平台消息、记忆（memory）、主动性（proactive） |
| ** Research（研究） ** | smolagents、MetaGPT | 网页搜索、信息综合（synthesis）、生成报告 |
| ** Browser（浏览器操作） ** | browser-use、Stagehand、Skyvern | DOM 操作、页面导航、表单填写 |
| ** Workflow（工作流编排） ** | n8n、Dify、Langflow | 可视化搭建（visual builder）、集成能力、无代码（no-code） |
| ** Enterprise（企业级） ** | Microsoft Agent Framework、Google ADK | 多租户（multi-tenant）、安全性、合规（compliance） |

几个值得注意的点：

- 编程类 的特征全是「开发者日常」：改文件、跑命令、管版本、用 LSP 做代码理解——这正对应前面「工具是 Agent 的手脚」的说法。
- 个人助理类 的三大特征是「跨平台消息 + 记忆 + 主动」，这也解释了为什么它常被归到 L4 自主级（会主动做事）。
- 企业级 最看重的不是「酷」，而是「 多租户、安全、合规 」——这是企业落地绕不开的硬门槛。

#### 分类维度三：按系统架构（By Architecture）

第三张表回答「多个 Agent、或者一个 Agent 内部，是怎么组织起来的」，尤其聚焦**多智能体（multi-agent）**的不同组织方式：

| 架构 | 描述 | 代表产品 |
| --- | --- | --- |
| ** Single-loop（单循环） ** | 一个 Agent，跑一个 ReAct 循环 | Aider、SWE-agent |
| ** Multi-agent sequential（多智能体·顺序式） ** | Agent 像流水线一样依次接力 | MetaGPT |
| ** Multi-agent hierarchical（多智能体·层级式） ** | 主管（supervisor）把任务分派给工人（worker） | CrewAI 层级模式 |
| ** Multi-agent graph（多智能体·图式） ** | 显式的状态机（state machine） | LangGraph |
| ** Multi-agent event-driven（多智能体·事件驱动） ** | Agent 对事件流（event stream）做出反应 | AG2、CrewAI Flows |
| ** Multi-agent fleet（多智能体·舰队式） ** | 多个 Agent 并行、各自隔离的工作空间 | Composio |

这里出现了一个重要术语 **ReAct**——它是「推理（Reasoning）+ 行动（Acting）」交替进行的经典 Agent 循环范式，也就是第一部分开头那个 7 行循环所体现的模式：想一步、动一步，再把结果反馈回来继续想。

理解这张表的几个抓手：

- Single-loop 是最基础的形态：一个 Agent、一个 ReAct 循环跑到底。
- 从 sequential（顺序）→ hierarchical（层级）→ graph（图）→ event-driven（事件驱动）→ fleet（舰队） ，是多智能体协作 组织复杂度逐步上升 的一条线：
- 顺序式 像接力赛，一个干完交给下一个；
- 层级式 像公司结构，有「主管」分派、「工人」执行；
- 图式 把整个流程做成一张 显式状态机 ，每一步的跳转都清晰可控（LangGraph 的看家本领）；
- 事件驱动式 让 Agent 监听并响应 事件流 ，更适合异步、松耦合的场景；
- 舰队式 则让多个 Agent 并行 在各自隔离的空间里干活，追求规模和吞吐。

三张表合起来，就构成了一张立体的「Agent 世界地图」：**它有多自主（L1–L5）、用在什么领域（6 大领域）、内部怎么组织（6 种架构）**。给任何一个真实 Agent，你都能用这三个坐标把它定位清楚。

### 三、Agent 的光谱（The Agent Spectrum）

前面 L1–L5 的分级是「离散的台阶」，但手册提醒我们：**现实中的系统很少是非黑即白的，它们大多落在一段连续的光谱上。** 这一节就是把视角从「台阶」切换到「斜坡」。

**光谱长什么样**

手册用一张图刻画了这段从「确定性」到「自主性」的连续谱：

```java
← More Deterministic（更确定）                    More Autonomous（更自主）→
  Workflow         Augmented         Autonomous        Self-Improving
  (n8n, Dify)      LLM              Agent              Agent
                   (Aider)          (OpenClaw)         (Hermes)
  Fixed steps      Human guides     Agent decides       Agent improves
  Visual builder   LLM assists      Agent acts          its own skills
  Predictable      Interactive      Proactive           Evolutionary
  Cheap            Moderate cost    Higher cost          Variable cost
```

从左到右，系统越来越「自主」，同时也越来越「贵」和「不可预测」。逐列拆解：

- 最左：Workflow（工作流） —— 代表是 n8n、Dify。
- 特征： 固定的步骤（fixed steps） 、可视化搭建、 可预测（predictable） 、 便宜（cheap） 。
- 这就是前面说的「确定性骨架」那一端。

- 左二：Augmented LLM（增强型 LLM） —— 代表是 Aider。
- 特征： 人类引导、LLM 辅助（human guides, LLM assists） 、交互式（interactive）、 成本中等（moderate cost） 。
- 人在回路里起主导，模型是强力助手。

- 右二：Autonomous Agent（自主型 Agent） —— 代表是 OpenClaw。
- 特征： Agent 自己决定、自己行动（decides & acts） 、主动性（proactive）、 成本更高（higher cost） 。
- 控制流正式交到了模型手上。

- 最右：Self-Improving Agent（自我进化型 Agent） —— 代表是 Hermes。
- 特征： Agent 改进自己的技能（improves its own skills） 、进化性（evolutionary）、 成本不定（variable cost） 。
- 这是光谱的最前沿，能力会随时间自我增长，代价是成本也变得难以预估。

把这张图和上一节的 L1–L5 表对照着看会非常清晰：Workflow 大致对应 L1–L2，Augmented LLM 对应 L2–L3，Autonomous Agent 对应 L4，Self-Improving Agent 对应 L5。**光谱是连续的斜坡，分级是斜坡上的几个里程碑。**

**2026 年的趋势：整体向右移动**

手册对趋势的判断非常明确，只有一句话，但分量很重：

> **2026 年的趋势，是在这个光谱上「向右移动（moving right）」——走向更自主。**

它用两个事实支撑这个判断：

- OpenClaw 的成功（21 万 GitHub stars）证明：用户想要的正是自主型 Agent。 市场用脚投票，说明「把控制流交给模型」不是学术幻想，而是真实需求。
- Hermes Agent 的自我进化能力（相关论文在 ICLR 2026 获 Oral）展示了前沿方向。 光谱最右端不再是概念，已经有研究把它做成了被顶级会议认可的成果。

换句话说，整个行业正在从「搭建固定流程」往「构建自主系统」迁移，而「自我进化」正在从科幻走向研究前沿。

## 总结

第一部分「基础」虽然篇幅不长，却为整本手册确立了全部后续讨论的坐标原点，其论证链条可以归纳为三步：

- 先立本质 ：Agent 的唯一本质，是「由 LLM 动态决定控制流」。工具、记忆、规划、多智能体都只是这个内核之上的增强。一个 7 行的  `while`  循环就是这个内核的最小实现，而 Anthropic 与 OpenAI 的定义分别从「模型自决控制流」和「自主应对不确定性、替用户成事」两个角度印证了这一点。
- 再辨差异 ：Agent 与 Pipeline、Workflow 的根本区别在于「控制流归谁」——Pipeline 是写死的直线，Workflow 是写死的分支，Agent 是模型动态决定。而真实生产系统往往是「确定性结构 + 局部自主」的混合体。
- 后建坐标 ：用三张表（按自主级别 L1–L5、按领域、按架构）给所有 Agent 建立立体地图，再用一条「确定性 ↔ 自主性」的连续光谱把它们串起来；并指出 2026 年的整体趋势是「向右移动」——OpenClaw 的流行证明用户要自主，Hermes 的自我进化代表前沿。

贯穿全篇的一条主线是：**判断一个系统是不是 Agent、有多「Agent」，别看它包装了多少时髦组件，只问一个问题——控制流到底掌握在谁手里。** 把这个问题想清楚，后面的工具架构、记忆、规划、多智能体协作才有了统一的评判基准。

## 参考 URL

- 主链接（本指南全文）：https://github.com/vasilyevdm/ai-agent-handbook/blob/main/COMPREHENSIVE_AGENT_ENGINEERING_GUIDE_2026.md
- 原文 Part I 锚点（Foundations）：https://github.com/vasilyevdm/ai-agent-handbook/blob/main/COMPREHENSIVE_AGENT_ENGINEERING_GUIDE_2026.md#part-i-foundations
- 相关项目与来源（供进一步核对）：
- mini-swe-agent：https://github.com/mini-swe/mini-swe-agent
- SWE-bench 评测：https://www.swebench.com
- OpenClaw：https://github.com/vasilyevdm/openclaw
- Anthropic 对 Agent 与控制的论述：https://docs.anthropic.com
- OpenAI Agents SDK：https://github.com/openai/openai-agents-python
- LangGraph：https://langchain-ai.github.io/langgraph/
- Aider：https://github.com/Aider-AI/aider
- SWE-agent：https://github.com/SWE-agent/SWE-agent
- Hermes Agent：https://github.com/weiweihuanghuang/Agent-Hermes
- MetaGPT：https://github.com/geekan/MetaGPT
- CrewAI：https://www.crewai.com
- AG2（原 AutoGen）：https://github.com/ag2ai/ag2
- Composio：https://composio.dev
- n8n：https://n8n.io ／ Dify：https://dify.ai ／ Langflow：https://www.langflow.org
- Microsoft Agent Framework：https://learn.microsoft.com/agent-framework ／ Google ADK：https://google.github.io/adk-docs/
- smolagents：https://github.com/huggingface/smolagents
- browser-use / Stagehand / Skyvern：https://browser-use.com ／ https://www.stagehand.dev ／ https://skyvern.com
- ICLR 2026（Hermes 自我进化论文会议）：https://iclr.cc

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzkwOTAxOTY4Nw%3D%3D&mid=2247485408&idx=1&sn=71893310a8ba1a68ef4ddc0e882f6cd5&chksm=c0c058a8f7b7d1be0c8becd8a3211dec5a6914ab933d6bef37d5403309a3c4f8a4599398a997
