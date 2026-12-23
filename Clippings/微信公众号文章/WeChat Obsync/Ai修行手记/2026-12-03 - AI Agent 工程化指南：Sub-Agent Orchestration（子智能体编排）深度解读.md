---
source_url: "https://mp.weixin.qq.com/s?__biz=MzkwOTAxOTY4Nw%3D%3D&mid=2247485428&idx=1&sn=2f0be52f3ced73d756aa58872f045cc7&chksm=c0c058bcf7b7d1aa87e42a52f31734721f911a188660d567f828079a64ccbd56ea18b4207914"
title: "AI Agent 工程化指南：Sub-Agent Orchestration（子智能体编排）深度解读"
account: "Ai修行手记"
published_at: "2026-12-03 07:12:29"
saved_at: "2026-12-15 00:52:56"
sync_id: "art_cb598e5744d947fe8cc05d5034a3241e"
parse_status: "ok"
---

# AI Agent 工程化指南：Sub-Agent Orchestration（子智能体编排）深度解读

## 概述

当一个 Agent（智能体）不够用时，我们就会引入多个 Agent 协同工作——这就是**子智能体编排（Sub-Agent Orchestration）**要解决的问题。

本部分围绕五个核心问题展开：

- 为什么要用多 Agent（Why Multi-Agent） ——什么时候该用单个 Agent，什么时候该拆成多个？多 Agent 要付出什么代价？
- 编排模式（Orchestration Patterns） ——多个 Agent 之间如何组织协作？原文给出了 6 种主流模式。
- Agent 之间的状态传递（State Passing） ——一个 Agent 的产出如何交给下一个 Agent？
- Agent 间协议（Agent-to-Agent Protocols） ——不同框架写的 Agent 如何互相"对话"？
- 规模与拓扑（Sizing and Topology） ——一个团队到底该有几个 Agent、几个工具？有哪些被验证过的结构？

贯穿全篇的一条主线是：**先用一个 Agent，只有在确实需要时才增加**。多 Agent 不是银弹，它带来能力的同时也带来成本与复杂度。下文会反复回到这个"经验法则"。

## 摘要内容

### 32. Why Multi-Agent（为什么要用多 Agent）

这一节回答的根本问题是：**我到底需不需要搞多 Agent？** 原文从"何时用单 Agent / 何时用多 Agent / 多 Agent 的代价 / 经验法则"四个角度给出判断。

#### 何时使用单个 Agent（When to Use Single Agent）

满足以下情况时，一个 Agent 就够了：

- 任务定义清晰且线性（well-defined and linear） ——一步接一步，没有复杂的分支。
- 只需要一个领域的专业知识（one domain of expertise is sufficient） ——不需要跨领域协作。
- 需要简单、可调试（simplicity and debuggability） ——出问题能一眼看穿。
- 对成本敏感（cost sensitivity is high） ——不想为多余的调用花钱。

#### 何时使用多 Agent（When to Use Multi-Agent）

出现以下信号时，才考虑拆成多个 Agent：

- 任务需要多个领域的专业知识（multiple domains of expertise） ——比如又要做研究、又要写代码、又要测试。
- 存在可并行的工作（parallel work is possible） ——例如同时修复多个互不相关的 bug。
- 不同阶段需要不同的工具 / 权限（different tools/permissions） ——规划阶段和研究阶段用的工具不一样。
- 需要职责分离（separation of concerns） ——典型的"规划者（planner）"与"执行者（executor）"分开。
- 需要质量控制（quality control） ——典型的"工作者（worker）+ 审查者（reviewer）"搭配。

#### 多 Agent 的代价（The Cost of Multi-Agent）

多 Agent 不是免费的，原文明确列出四项代价：

- 更多 Token（More tokens） ——每个 Agent 都有自己独立的系统提示词（system prompt），这些都是要花钱的。
- 更高延迟（More latency） ——串联的 Agent 每多一个，就多一次往返（round-trip）调用。
- 更复杂（More complexity） ——更难调试，失败的形态（failure modes）更多。
- 协调开销（Coordination overhead） ——Agent 之间需要互相传递状态，这本身就是额外的工作。

#### 经验法则（Rule of Thumb）

> **Start with one agent. Add agents only when you have a clear need.**
> 先用一个 Agent。只有当你有明确需求时，才增加 Agent。

这句话是全篇的"定海神针"，在第 36 节的清单里还会再次出现。

### 33. Orchestration Patterns（编排模式）

原文一共介绍了 **6 种**编排模式（本部分任务说明中提到 4 种，但原文实际列出 6 种，为忠实完整，此处逐一覆盖）。每种模式都配有结构图示、代码思路和优缺点。

#### 模式 1：Supervisor / Manager（主管 / 经理模式）

这是最经典的"一个主管调度多个工人"的结构。

```css
┌───────────────┐
│  Supervisor    │ ← 决定调用哪个工人（worker）
│  (has overview │   维护整体状态
│   of all work) │   可以推翻 / 重定向
└───────┬───────┘
        │ 委派（delegates）
┌───────▼───────────────────────────┐
│ ┌────────┐ ┌────────┐ ┌────────┐ │
│ │Worker A│ │Worker B│ │Worker C│ │
│ │(search)│ │(code)  │ │(test)  │ │
│ └────────┘ └────────┘ └────────┘ │
└───────────────────────────────────┘
```

**含义解读**：顶部的 **Supervisor（主管）** 掌握全局，负责决定"下一步该谁干活"，并维护整体状态、在跑偏时进行纠偏。下方的三个 **Worker（工人）** 各司一职——搜索、写代码、测试。主管把任务"委派（delegates）"给合适的工人。

**代表框架（Used by）**：CrewAI（层级模式 hierarchical mode）、LangGraph。

**代码思路**（LangGraph 的主管示例）：

```python
# LangGraph supervisor example
def supervisor(state):
    response = supervisor_llm.generate(
        system="You manage a team of agents: researcher, coder, tester. "
               "Based on the current state, decide who should work next. "
               "Reply with the agent name or 'DONE' if complete.",
        user=f"Current state: {state}"
    )
    return {"next_agent": response.text}
# Graph routes to the chosen agent
graph.add_conditional_edges("supervisor", lambda s: s["next_agent"])
```

**中文解释**： `supervisor`  函数接收当前状态  `state` ，用一个大模型调用（ `supervisor_llm.generate` ）让主管"基于当前状态决定下一个该谁上场"，系统提示词里明确告诉它"你管理一个由 researcher、coder、tester 组成的团队"，并要求它"回复 Agent 名字，或在完成时回复 ‘DONE’"。函数返回  `{"next_agent": ...}` 。随后，图（graph）通过  `add_conditional_edges`  把流程**路由（route）**到被选中的那个 Agent。

**优点（Pros）**：灵活（flexible），能处理复杂的路由决策。
**缺点（Cons）**：主管成为瓶颈（bottleneck），而且每一步都要额外多一次大模型调用。

#### 模式 2：Sequential Pipeline（顺序流水线）

最朴素的"一个接一个"结构。

```css
Agent A → Agent B → Agent C → Agent D
(plan)    (code)    (review)   (test)
```

**含义解读**：四个 Agent 排成一条直线，A 的输出直接作为 B 的输入，依次流经"规划 → 写代码 → 审查 → 测试"。数据像工厂流水线上的工件一样一站站往下传。

**代表框架（Used by）**：MetaGPT、Aider（架构师 architect → 编辑 editor）。

**代码思路**（MetaGPT 的 SOP 流水线）：

```makefile
# MetaGPT's SOP pipeline
pipeline = [
    ProductManager(),   # → 产出 PRD 文档
    Architect(),        # → 系统设计与 API 规格
    ProjectManager(),   # → 任务拆解
    Engineer(),         # → 代码实现
    QAEngineer(),       # → 测试与 bug 报告
]
artifact = user_requirement
for agent in pipeline:
    artifact = agent.process(artifact)
```

**中文解释**：把各个角色（产品经理、架构师、项目经理、工程师、测试工程师）排进一个  `pipeline`  列表。然后用一个变量  `artifact` （工件）承载内容，初始为  `user_requirement` （用户需求），接着用  `for`  循环让每个 Agent 依次  `process` （处理）这个工件，并把处理结果重新赋值给  `artifact` ，传给下一个人。

**优点（Pros）**：简单、可预测（predictable），每个 Agent 都是某一环节的专家（specialist）。
**缺点（Cons）**：没有反馈回路（no feedback loops）——除非你额外添加；整体比较僵化（rigid）。

#### 模式 3：Graph with Conditional Edges（带条件边的图）

在流水线基础上加入"回路"和"分支"，是更通用的结构。

```css
# LangGraph: explicit graph with cycles
graph = StateGraph(State)
graph.add_node("planner", planner_agent)
graph.add_node("coder", coder_agent)
graph.add_node("reviewer", reviewer_agent)
graph.set_entry_point("planner")
graph.add_edge("planner", "coder")
graph.add_edge("coder", "reviewer")
# Reviewer can send back to coder (cycle!)
graph.add_conditional_edges("reviewer", {
    "approved": END,
    "needs_changes": "coder"
})
```

**含义解读**：这里用显式的**图（StateGraph）来定义流程。先  `add_node`  把三个节点（planner 规划者、coder 写作者、reviewer 审查者）加进图里； `set_entry_point`  设入口为 planner； `add_edge`  建立固定流向 planner → coder → reviewer。最关键的一步是  `add_conditional_edges` ：在 reviewer 处根据结果**分流——如果"approved（通过）"就走向  `END` （结束）；如果"needs_changes（需要修改）"就**回到 coder**，形成一个**环（cycle）**。这就是它比顺序流水线强的地方：支持"打回重做"的反馈回路。

**优点（Pros）**：流程显式清晰，支持环（cycles）和分支（branching），可设置检查点（checkpointed，便于中断恢复）。
**缺点（Cons）**：搭建更复杂（more setup），需要事先想清楚图的结构。

#### 模式 4：Event-Driven（事件驱动，CrewAI Flows）

用"事件触发"的方式把各个步骤串起来，更加反应式、可组合。

```ruby
from crewai.flow.flow import Flow, listen, start
class ContentPipeline(Flow):
    @start()
    def gather_topic(self):
        return {"topic": self.state.user_input}
    @listen(gather_topic)
    def research(self, topic_data):
        research_crew = Crew(agents=[researcher], tasks=[research_task])
        return research_crew.kickoff(topic_data)
    @listen(research)
    def write_draft(self, research_data):
        # 这一步只用一次大模型调用，而不是整个 crew
        return writer_llm.generate(research_data)
    @listen(write_draft)
    def review_and_publish(self, draft):
        review_crew = Crew(agents=[editor, publisher], tasks=[...])
        return review_crew.kickoff({"draft": draft})
```

**含义解读**：这是 CrewAI 的 **Flow（流程）** 写法。核心是两个装饰器：

-  `@start()`  标记流程的 起点 ——  `gather_topic`  从用户输入里取出主题。
-  `@listen(...)`  标记"监听上一个步骤"——谁  `@listen(gather_topic)`  ，谁就在 gather_topic 完成后被触发。

于是形成一条链： `gather_topic` （取主题）→  `research` （启动一个 research crew 做研究）→  `write_draft` （只用一次大模型调用写初稿）→  `review_and_publish` （再启动一个 editor+publisher 的 crew 来审稿并发布）。注意代码注释强调： `write_draft`  这一步**只用一次单独的大模型调用，而不是启动整个 crew**——说明事件驱动流程可以灵活地"混用"单次调用和完整的多 Agent 团队。

**优点（Pros）**：反应式（reactive）、可组合（composable），能把"单次大模型调用"和"完整 crew"混合使用。
**缺点（Cons）**：流程更难可视化（visualize），调试（debugging）可能较有挑战。

#### 模式 5：Parallel Fleet（并行舰队，Composio）

为"可并行的大规模独立任务"设计，每个 Agent 有自己独立的工作空间。

```swift
class AgentFleet:
    def orchestrate(self, task_list: list[Task]):
        # Planner 把任务拆解成可并行的子任务
        plan = self.planner.decompose(task_list)
        # 并行派出多个 Agent，每个都有独立工作空间
        agents = []
        for task in plan.parallel_tasks:
            workspace = create_git_worktree(task.branch_name)
            agent = CodingAgent(
                workspace=workspace,
                tools=self.select_tools(task),
                prompt=self.build_prompt(task)
            )
            agents.append(agent)
        # 所有 Agent 并行运行
        results = await asyncio.gather(*[a.run() for a in agents])
        # 每个 Agent 各自创建 PR（拉取请求）
        for agent, result in zip(agents, results):
            agent.create_pr(result)
        # 自主处理 CI（持续集成）
        for pr in created_prs:
            if pr.ci_failed:
                agent.fix_ci(pr)  # Agent 自己修复 CI
            if pr.has_review_comments:
                agent.address_comments(pr)  # Agent 自己回应审查意见
```

**含义解读**： `AgentFleet` （Agent 舰队）的  `orchestrate`  方法先让 planner 把任务**拆解（decompose）**成可并行的子任务；然后为每个子任务创建一个独立的 git 工作树（ `create_git_worktree` ，对应独立分支），并据此装配出带相应工具和提示词的  `CodingAgent` ；接着用  `asyncio.gather` **并行**跑所有 Agent；每个 Agent 各自创建 PR；最后还能自主处理 CI——CI 失败就自己修，有审查意见就自己回应。

**优点（Pros）**：大规模并行（massive parallelism）、工作空间隔离（isolated workspaces）、能自主处理 CI。
**缺点（Cons）**：编排复杂（complex orchestration），在 PR 合并时可能出现**合并冲突（merge conflicts）**。

#### 模式 6：Classifier-Based Routing（基于分类器的路由，AWS Agent Squad）

用"分类器"而非大模型来做路由，追求快和确定性。

```ruby
class AgentSquad:
    def __init__(self, agents: list[Agent], classifier: Classifier):
        self.agents = agents
        self.classifier = classifier
    def route(self, user_input: str, conversation_history: list):
        # 分类器（不是大模型）挑选最合适的 Agent
        best_agent = self.classifier.classify(
            input=user_input,
            history=conversation_history,
            agent_descriptions=[a.description for a in self.agents]
        )
        # 路由到被选中的 Agent
        response = best_agent.handle(user_input, conversation_history)
        # 更新对话历史
        conversation_history.append(response)
        return response
```

**含义解读**： `AgentSquad` （Agent 小队）在初始化时持有一组 Agent 和一个  `classifier` （分类器）。 `route`  方法用分类器（注意注释强调**不是大模型**）根据用户输入、对话历史和各个 Agent 的描述，直接"分类"出最合适的 Agent；然后交给它处理，并把回复追加进对话历史。

**优点（Pros）**：路由快（routing 不需要大模型调用）、确定性（deterministic）。
**缺点（Cons）**：灵活性不如 supervisor 模式，且分类器需要足够好的 Agent 描述才能分得准。

### 34. State Passing Between Agents（Agent 之间的状态传递）

多个 Agent 协作，核心难题之一是：**前一个 Agent 的产出，怎么干净地交给下一个？** 原文给出三种方法。

#### 方法 1：共享状态对象（Shared State Object，LangGraph、CrewAI）

所有 Agent 读写同一份状态。

```python
# 所有 Agent 读取 / 写入同一个 state
class SharedState(TypedDict):
    messages: list
    plan: str
    code: str
    test_results: str
def planner(state: SharedState) -> dict:
    plan = llm("Create plan for: " + state["messages"][-1])
    return {"plan": plan}
def coder(state: SharedState) -> dict:
    code = llm("Implement: " + state["plan"])
    return {"code": code}
```

**含义解读**：定义一个  `SharedState` （共享状态），里面包含消息、计划、代码、测试结果等字段。每个 Agent（如 planner、coder）都接收整个  `state` ，从中读取自己需要的部分（如  `state["messages"][-1]`  最新消息、 `state["plan"]`  计划），然后只返回自己新增/修改的字段（如  `{"plan": ...}` 、 `{"code": ...}` ）。这是一种"大家共用一块黑板"的协作方式。

#### 方法 2：工件传递（Artifact Passing，MetaGPT）

每个 Agent 产出一份**带类型**的工件，交给下一个。

```python
# 每个 Agent 为下一个产出一个有类型的工件
class PRD(BaseModel):
    goals: list[str]
    user_stories: list[str]
    requirements: list[str]
class SystemDesign(BaseModel):
    architecture: str
    api_specs: list[APISpec]
    data_models: list[DataModel]
prd: PRD = product_manager.generate(requirement)
design: SystemDesign = architect.generate(prd)
code: CodeOutput = engineer.generate(design)
```

**含义解读**：这里用 Pydantic 的  `BaseModel`  定义了**结构化、带类型**的产物—— `PRD` （产品需求文档，含目标、用户故事、需求）和  `SystemDesign` （系统设计，含架构、API 规格、数据模型）。然后像流水线一样：产品经理  `generate`  出  `prd` ，架构师以  `prd`  为输入  `generate`  出  `design` ，工程师再以  `design`  为输入  `generate`  出  `code` 。每一步的输入输出类型都明确，形成强约束的"工件接力"。

#### 方法 3：消息传递（Message Passing，AG2）

Agent 通过"消息流"互相通信。

```python
# Agent 通过流（stream）上的消息进行通信
class Agent:
    async def handle_message(self, message: Message) -> Message:
        response = await self.llm.generate(message.content)
        return Message(
            sender=self.name,
            recipient=message.sender,  # 或者广播 broadcast
            content=response
        )
# 编排器（orchestrator）在 Agent 之间路由消息
memory_stream = MemoryStream()
memory_stream.subscribe("coder", coder_agent.handle_message)
memory_stream.subscribe("reviewer", reviewer_agent.handle_message)
memory_stream.emit(Message(sender="user", content="Fix the auth bug"))
```

**含义解读**：每个 Agent 能  `handle_message` （处理消息）并回一张新的  `Message` ，消息里带有  `sender` （发送者）、 `recipient` （接收者，也可以是广播）和  `content` （内容）。外层用一个  `MemoryStream` （消息流）作为总线：通过  `subscribe`  把不同 Agent 订阅到流上，再用  `emit`  发出一条消息（如用户说"修复认证 bug"），由编排器负责把消息路由给相应的订阅者。这是一种更松耦合、类似聊天室的通信方式。

### 35. Agent-to-Agent Protocols（Agent 间协议）

当 Agent 来自**不同框架**时，光有内部传递还不够，还需要统一的"通信协议"。原文介绍两种。

#### A2A（Agent-to-Agent Protocol，Agent 间协议）

由 AG2、Google ADK 支持，用于**跨框架**的 Agent 通信。

```json
{
  "protocol": "a2a",
  "sender": {"framework": "crewai", "agent": "researcher"},
  "recipient": {"framework": "langgraph", "agent": "coder"},
  "message": {
    "type": "task_handoff",
    "content": "Research complete. Findings attached.",
    "artifacts": [{"type": "report", "data": "..."}]
  }
}
```

**含义解读**：这是一条符合 A2A 协议的消息。它明确标注了  `protocol` （协议类型）、 `sender` （发送方：哪个框架、哪个 Agent）、 `recipient` （接收方）。消息体里  `type`  是  `task_handoff` （任务交接）， `content`  是文本内容， `artifacts`  携带结构化附件（如一份 report 报告）。

**为什么重要（Why it matters）**：在一个 Agent 团队里，你可能用 CrewAI 写"研究类 Agent"，用 LangGraph 写"编码类 Agent"。A2A 协议让它们即使分属不同框架，也能互相"对话"、交接任务。

#### MCP 作为 Agent 间协议（MCP as Inter-Agent Protocol）

Dify 的做法：把 Agent 工作流暴露成 MCP 服务器，其他 Agent 作为 MCP 客户端来连接。

```java
Agent A (LangGraph) ──MCP client──► Dify Workflow (MCP server)
  │                                      │
  │  "I need market research"            │ 运行研究流水线
  │                                      │
  │  ◄── 返回结构化结果 ──────────────────┘
```

**含义解读**：Agent A（用 LangGraph 写的）作为 **MCP 客户端（client）**，去调用一个作为 **MCP 服务器（server）** 的 Dify 工作流。Agent A 发出"我需要市场研究"的请求，Dify 工作流运行自己的研究流水线，最后把**结构化结果**返回给 Agent A。这样，一个 Agent 就能把另一个完整的工作流当作"工具/服务"来调用。

### 36. Sizing and Topology（规模与拓扑）

最后一个问题：**一个 Agent 团队到底该有多大？几个 Agent、几个工具才算合适？** 原文给出 Anthropic 的建议、几种被验证过的拓扑，以及一份自检清单。

#### Anthropic 的建议（Anthropic’s Recommendations）

- 每个团队 3–5 个 Agent（3-5 agents per team） ——再多就会产生协调开销（coordination overhead）。
- 每个 Agent 1–5 个工具（1-5 tools per agent） ——再多会导致困惑和幻觉（confusion and hallucination）。
- 整个团队最多 10 个工具（max 10 tools across team） ——总的工具面（tool surface）应可控。
- 从 1 个 Agent 开始（start with 1 agent） ——只有在有明确需求时才增加。

#### 被验证过的拓扑（Proven Topologies）

| 拓扑（Topology） | Agent 数量 | 最适合的场景 |
| --- | --- | --- |
| ** Solo（单人） ** | 1 | 大多数任务。 ** 从这里开始。 ** |
| ** Pair（双人） ** | 2 | 规划者 + 执行者（Planner + Executor），或 工作者 + 审查者（Worker + Reviewer） |
| ** Pipeline（流水线） ** | 3–5 | 顺序工作流（如 MetaGPT） |
| ** Hub-and-Spoke（中心辐射 / 轮辐式） ** | 1 个主管 + 2–4 个工人 | 复杂路由 |
| ** Fleet（舰队） ** | N 个并行 | 可并行的独立任务 |

**术语说明**：

- Topology（拓扑） ：指 Agent 团队的组织结构形态。
- Hub-and-Spoke（中心辐射式） ：一个中心节点（Hub，即主管）连接多个外围节点（Spoke，即工人），对应第 33 节的 Supervisor 模式。

#### "我需要多 Agent 吗？"自检清单（The “Do I Need Multi-Agent?” Checklist）

- 单个 Agent 装不下所有上下文（can’t hold all context）？→ 用多 Agent
- 任务有可清晰拆分的子任务（clearly separable subtasks）？→ 用多 Agent（流水线 pipeline）
- 不同阶段需要不同的工具集（different tool sets）？→ 用多 Agent
- 质量上需要 工作者 + 审查者（worker + reviewer）？→ 用多 Agent（双人 pair）
- 多个独立任务可以并行跑（run in parallel）？→ 用舰队（Fleet）
- 以上都不是？→ 保持单 Agent（stay single-agent）

这份清单与第 32 节的"经验法则"首尾呼应：**能单干就别多干**。

## 总结

本部分（Part VII：Sub-Agent Orchestration）系统讲解了如何让多个 Agent 协同工作，核心要点如下：

- 先单后多的原则 ：单个 Agent 适用于任务清晰、单领域、重成本、要可调试的场景；只有当任务需要多领域、可并行、需职责分离或质量控制时，才考虑多 Agent。多 Agent 会带来更多 Token、更高延迟、更复杂、协调开销四大代价。 经验法则：先用一个 Agent，有明确需求再增加。
- 六种编排模式各有所长 ：
- Supervisor（主管） ：灵活但主管是瓶颈，每步多一次调用；
- Sequential Pipeline（顺序流水线） ：简单可预测，但无反馈、僵化；
- Graph with Conditional Edges（带条件边的图） ：支持回路与分支、可检查点，但搭建复杂；
- Event-Driven（事件驱动） ：反应式、可组合、能混用单次调用与完整团队，但难可视化；
- Parallel Fleet（并行舰队） ：大规模并行、工作空间隔离，但编排复杂、可能合并冲突；
- Classifier-Based Routing（基于分类器的路由） ：快且确定，但灵活性弱、依赖好的 Agent 描述。

- 状态传递有三种方式 ：共享状态对象（共用一块"黑板"，LangGraph/CrewAI）、工件传递（带类型的结构化接力，MetaGPT）、消息传递（基于消息流的松耦合通信，AG2）。
- 跨框架通信靠协议 ：A2A 协议让不同框架（如 CrewAI 与 LangGraph）的 Agent 能互相交接任务；MCP 则让一个 Agent 把另一个工作流当作服务来调用（Dify 的做法）。
- 规模与拓扑有章可循 ：Anthropic 建议每队 3–5 个 Agent、每 Agent 1–5 个工具、全队不超 10 个工具。常见拓扑从 Solo → Pair → Pipeline → Hub-and-Spoke → Fleet 逐级增强。最终的"是否需要多 Agent"清单再次强调： 以上都不满足，就保持单 Agent。

一句话概括全篇精神：**多 Agent 是手段而非目的——能用一个 Agent 干净解决的问题，就不要为了"看起来高级"而引入多个。**

## 参考 URL

- 主链接：https://github.com/vasilyevdm/ai-agent-handbook/blob/main/COMPREHENSIVE_AGENT_ENGINEERING_GUIDE_2026.md

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzkwOTAxOTY4Nw%3D%3D&mid=2247485428&idx=1&sn=2f0be52f3ced73d756aa58872f045cc7&chksm=c0c058bcf7b7d1aa87e42a52f31734721f911a188660d567f828079a64ccbd56ea18b4207914
