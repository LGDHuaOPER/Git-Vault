---
source_url: "https://mp.weixin.qq.com/s?__biz=MzcwMTQyODE0MQ%3D%3D&mid=2247483722&idx=1&sn=351a69382503b4c4f68b1bfc6ea7167e&chksm=f4a1f988c3d6709e8fac9acc9eba16e1a0c378c9a0737d986ef1a60c2954c8ef1095aa2c8b2d"
title: "AI Agent入门 05｜LangGraph：把 Agent 流程、状态和控制权画出来"
account: "胡大头的碎碎念"
published_at: "2026-10-21 07:12:58"
saved_at: "2026-12-28 09:20:10"
sync_id: "art_a1679a6e615648249a90b21f08317ac5"
parse_status: "ok"
---

# AI Agent入门 05｜LangGraph：把 Agent 流程、状态和控制权画出来

核心观点

一个简单 Agent 可以靠循环跑起来；任务一旦需要分支、暂停、恢复和人工审批，就要把流程与状态显式地表达出来。

LangGraph 不是“另一个 Agent 封装库”。它更像一个用图来组织 Agent 流程、状态和控制的底层框架。

LangChain 提供较高层的 Agent 构建方式，适合快速搭建常见 Agent；LangGraph 更关注有状态、长时间运行、可恢复、可流式输出以及人机协作的流程。如果刚开始学习 Agent，可以先从 LangChain 入手；当你需要更强的流程控制时，再进一步学习 LangGraph。

本文看点

01

从 State、Node 和 Edge 搭出最小图

02

用 Reducer、条件边和循环控制流程

03

理解 ReAct、人工介入与记忆

01

OVERVIEW

### 一、为什么要把 Agent 画成图

一个普通 Agent 通常有这些组成部分：

- messages：用户、模型和工具之间的消息

- tools：Agent 可以调用的工具

- loop：模型判断、调用工具、读取结果并继续判断的循环

- state：记录当前任务和中间结果的数据

- stop condition：决定任务何时结束的条件

当任务越来越复杂，高层封装可能不再方便回答这些问题：

- 我想自己控制每一步的顺序。

- 我想把确定性逻辑和 LLM 决策混合起来。

- 我想让状态在长流程里持续存在。

- 我想支持暂停、恢复和审批。

- 我想更清楚地看 Agent 是怎么走的。

这时可以把 LangGraph 理解成：**用图结构显式表达 Agent 流程和状态流转的框架。**

图由三个核心部分组成：

- **Node（节点）**：一个处理步骤。

- **Edge（边）**：步骤之间的连接关系。

- **State（状态）**：这些步骤共享和更新的数据。

最简单的理解方式，就是“流程图 + 共享状态”。任务被拆成一系列明确步骤，再由边描述这些步骤怎样流转。

02

MINIMAL GRAPH

### 二、先跑通一个最小图

LangGraph 最核心的四个概念是 State、Node、Edge，以及表示图起点和终点的 START / END。

**State** 是整个 graph 运行过程中共享的数据。例如消息、分类结果、检索结果、是否需要人工审批等。

**Node** 是一个函数，只负责完成一个明确步骤，例如分类请求、调用工具读取文件、生成答案或请求人工确认。

**Edge** 表示流程从哪个节点走到哪个节点。比如  `START → classify → search_docs → draft_answer → END` 。

**START / END** 分别表示任务从哪里开始、在哪里结束。

下面是一个最小的“Hello World”图：

from langgraph.graph import StateGraph, MessagesState, START, END

# MessagesState：这是一个内置的 state 结构，适合基于 message 的场景。

# 你可以先理解成：它是 LangGraph 给你的一个“消息型共享状态模板”

def mock_llm(state: MessagesState):

return {"messages": [{"role": "ai", "content": "hello world"}]}

# 构建一个 graph

graph = StateGraph(MessagesState)

# add_node(mock_llm)，往图里加一个节点（注册一个步骤）

graph.add_node(mock_llm)

# 表示执行从起点进入 mock_llm，定义流程

graph.add_edge(START, "mock_llm")

# 表示执行完 mock_llm 就结束

graph.add_edge("mock_llm", END)

# 将graph 编译成一个可运行对象

graph = graph.compile()

graph.invoke({"messages": [{"role": "user", "content": "hi!"}]})

把这段代码拆开看，执行过程就是：

1. 用  `StateGraph`  创建图定义容器。

2. 用  `MessagesState`  指定共享状态结构。

3. 用  `add_node`  往图里添加步骤。

4. 用  `add_edge`  连接步骤。

5. 用  `compile()`  得到可运行的 graph。

6. 用  `invoke()`  传入初始状态并执行。

这就是 LangGraph 的最小运行闭环。

如果把复杂 Agent 全写在一个 loop 里，后续会很难看清每一步做了什么，也难以中途暂停、恢复、插入人工审批、单独给节点增加重试策略，或单独调试某个步骤。把步骤显式表示成 node，能让复杂流程更可控、更可观察，也更容易恢复。

因此，LangGraph 特别适合需要显式状态、多步骤任务、失败恢复、durable execution、human-in-the-loop 和 checkpoint / persistence 的场景。

03

STATE DESIGN

### 三、用自定义 State 表达任务现场

 `MessagesState`  适合从消息型场景入门；复杂流程往往还需要跟踪任务目标、分类结果、计划、当前步骤、工具结果、错误、审批状态和是否完成。

如果所有信息都塞进 messages，内容会变乱；有些信息并不适合放进对话里，程序也更难稳定控制流程，更不方便做条件分支和恢复。因此可以为 graph 定义自己的 State schema。

一个最小的自定义 State 可以这样写：

from typing_extensions import TypedDict

from langchain.messages import AnyMessage

# 这就已经不是单纯的 MessagesState 了，而是：既有 messages，又有自己的任务字段

class State(TypedDict):

messages: list[AnyMessage]

goal: str

current_step: str

例如，一个文件分析 Agent 还可能需要这些字段：

from typing_extensions import TypedDict

from langchain.messages import AnyMessage

class FileAgentState(TypedDict):

messages: list[AnyMessage]

goal: str

file_path: str

file_content: str

line_count: int

summary: str

current_step: str

error: str

这组字段分别记录任务目标、中间结果、当前步骤和错误信息。每个 node 从 State 中读取自己需要的数据，再返回一份 State update，而不是直接“结束任务”：

def count_lines_node(state: FileAgentState):

content = state["file_content"]

return {

"line_count": len(content.splitlines()),

"current_step": "counted_lines"

}

State 会直接影响 graph 的设计，因为它决定了：node 能看到什么、node 能写什么、条件分支依据什么来判断，以及最终输出可以包含什么。设计流程时，一个重要的问题是：这条工作流需要哪些状态字段？

04

REDUCERS

### 四、Reducer：为每个字段定义合并方式

Reducer 决定某个 State 字段收到新更新时，怎样与旧值合并。每个 State key 都有自己的 reducer；如果没有显式指定，默认行为是用新值覆盖旧值。

假设 State 中有  `findings`  字段，两个 node 分别发现“token 校验分散”和“异常处理不一致”。如果只是依次更新且没有 reducer，后一次更新会覆盖前一次，最后可能只剩  `{"findings": ["异常处理不一致"]}` 。但如果希望积累结果，就需要为字段配置 reducer，使最终值成为  `{"findings": ["token 校验分散", "异常处理不一致"]}` 。

常见的累积型字段包括：

-  `messages`

-  `findings`

-  `tool_results`

-  `logs`

-  `errors`

-  `search_results`

而  `current_step` 、 `goal` 、 `status` 、 `classification` 、 `final_answer`  这类字段通常只需要保留最新状态。

一个简单的判断方法是：这个字段表示“最新状态”，还是“累积记录”？前者往往使用默认覆盖，后者通常需要 reducer。

先看一个最简单的 State：

class State(TypedDict):

messages: list[AnyMessage]

findings: list[str]

最简单的 reducer 是列表追加，可以用  `Annotated`  给字段绑定  `operator.add` ：

from typing_extensions import TypedDict, Annotated

from operator import add

class State(TypedDict):

# 当有新 list 更新进来时，用 add 合并，对 list 来说，add 本质上就是拼接

messages: Annotated[list, add]

Reducer 也可以自定义。例如，合并 findings 时去重：

def merge_findings(left: list[str], right: list[str]) -> list[str]:

return list(dict.fromkeys(left + right))

还可以按业务规则只保留最高优先级结果、合并字典字段，或自定义冲突解决方式。Reducer 的本质是“字段级合并策略”。

05

ROUTING

### 五、用条件边选择下一步

条件边让 graph 不再只是固定流水线，而可以根据当前 State 动态选择路径。

以文件助手为例：用户想总结内容，就走  `read_file` ；想统计行数，就走  `count_lines` ；目标不明确，就走  `ask_user` 。真实任务的路径不一定每次相同，因此可以让程序根据当前状态决定下一步。

条件边可以承载分类、re-plan、停止条件和向用户追问等决策。下面是一个最小示例：

from typing import Literal

from typing_extensions import TypedDict

from langgraph.graph import StateGraph, START, END

class State(TypedDict):

which: str

def a(state: State):

return {"which": "c"}

def b(state: State):

return {}

def c(state: State):

return {}

def route(state: State) -> Literal["b", "c"]:

return state["which"]

builder = StateGraph(State)

builder.add_node("a", a)

builder.add_node("b", b)

builder.add_node("c", c)

builder.add_edge(START, "a")

builder.add_edge("b", END)

builder.add_edge("c", END)

builder.add_conditional_edges("a", route)

graph = builder.compile()

这段代码先执行  `a` ，由它把  `which`  写入 State；随后  `route(state)`  读取该字段，并决定进入  `b`  还是  `c` 。条件边本质上是在回答：当前 State 下，下一步应该执行哪个 node？

判断依据通常来自分类结果、工具结果、错误状态、是否完成，或是否需要人工介入。也可以把条件边理解成 graph 中显式表达的  `if / else`  路由规则。

06

LOOPS

### 六、用回路表达迭代，并设计停止条件

LangGraph 里的 loop 不是用  `while`  直接写出来的，而是由节点、边和条件边共同形成回路：一个或多个 node、一条回到前面节点的 edge，以及一个决定是否结束的 conditional edge。

from typing import Literal

from typing_extensions import TypedDict, Annotated

import operator

from langgraph.graph import StateGraph, START, END

class State(TypedDict):

aggregate: Annotated[list, operator.add]

def a(state: State):

return {"aggregate": ["A"]}

def b(state: State):

return {"aggregate": ["B"]}

def route(state: State) -> Literal["b", END]:

if len(state["aggregate"]) < 7:

return "b"

else:

return END

builder = StateGraph(State)

builder.add_node("a", a)

builder.add_node("b", b)

builder.add_edge(START, "a")

builder.add_conditional_edges("a", route)

builder.add_edge("b", "a")

graph = builder.compile()

执行顺序是：从  `START`  进入  `a` ； `a`  执行后由  `route(state)`  判断；未满足终止条件就进入  `b` ； `b`  执行完再回到  `a` ；重复执行，直到条件满足并到达  `END` 。

循环通常依赖 State 中的工具调用次数、当前 step 数、是否已有最终答案、是否进入失败状态，或是否缺少用户信息来判断何时停止。最大的风险是无限循环，因此需要明确的终止条件。

框架也提供递归/步数上限作为保护：达到限制时会抛出  `GraphRecursionError` ，可以通过  `invoke(..., config={"recursion_limit": ...})`  调整。LangGraph 1.0.6 起，默认 recursion limit 为 1000 steps。

07

REACT

### 七、把 ReAct 拆成图中的几个步骤

ReAct（Reason + Act）在 LangGraph 中可以理解为一个循环： `reason → act → observe → route → repeat` 。模型根据当前上下文判断下一步；需要时调用工具；工具结果写回上下文或 State；模型基于新结果继续判断，直到条件满足并结束。

一个最小 ReAct Agent 可以拆成这些职责：

- **reason_node**：读取当前 messages / State，判断下一步。它可能直接回答、调用工具、询问用户，或停止。比如用户要看文件内容，就调用  `read_file` ；要统计行数，就调用  `count_lines` ；工具结果足够时就生成最终答案；信息不足时就询问用户或停止。

- **tool_node**：执行工具并获取真实结果，是 ReAct 中的 Act + Observe。它把结果写回 State / messages，但不负责判断“该不该调用工具”。

- **observe / update**：把工具结果写入 State，让下一轮 reasoning 能看到。

- **route**：判断接下来回到 reasoning，还是结束。

![ReAct agent 流程图：reason、ask、tool、observe 与 route 的分支和回路](附件资源/AI%20Agent入门%2005｜LangGraph：把%20Agent%20流程、状态和控制权画出来/img_1.png)

ReAct：reason → act → observe → route → repeat

08

HUMAN IN THE LOOP

### 八、在关键节点让人介入

Human-in-the-loop（HITL）是指 Agent 在关键时刻暂停，把决定权临时交还给人，等人输入或审批后再继续。

不是所有动作都适合完全自动执行。删除文件、修改数据库、发送邮件、调用高风险 API、成本很高的操作，以及需求不明确或关键步骤需要审核时，都可能需要人介入。成熟 Agent 不应该永远自动向前执行；它还要知道什么时候暂停、什么时候请求确认。

可以这样区分几个常见情形：

- **ask user**：缺少信息，向用户请求补充。

- **approval / review**：有动作要执行，但先请人确认。

- **HITL**：更大的机制，可以系统化处理询问、审批、拒绝、编辑和继续执行。

LangGraph 的一种 HITL 做法是在 node 中调用  `interrupt()`  暂停 graph，并向外界发出需要输入的信号。配合 persistence / checkpointer 保存状态，再通过相同的  `thread_id`  恢复，并用  `Command(resume=...)`  把人的输入传回 graph。

from langgraph.types import interrupt, Command

def approval_node(state):

is_approved = interrupt({

"question": "Do you want to proceed with this action?",

"details": state["action_details"]

})

if is_approved:

return Command(goto="proceed")

else:

return Command(goto="cancel")

这段代码表达的过程是：graph 执行到  `approval_node` ；调用  `interrupt(...)`  发送一个 JSON payload 并暂停；外部人员做决定；恢复执行时，这个决定成为  `interrupt()`  的返回值；node 再据此路由到  `proceed`  或  `cancel` 。

Checkpointing 是把 graph 运行过程中的状态保存下来，以便暂停、恢复或跨轮次延续。 `state`  是 graph 当前运行时的共享状态内容；checkpoint 是这份内容在某个时间点的存档。Checkpointing 保存已有状态，方便之后恢复。

09

MEMORY

### 九、分清 State、短期记忆和长期记忆

在 LangGraph 中，memory 不等于“所有保存下来的东西”，它强调未来仍有复用价值的信息。常见区分是 short-term memory 和 long-term memory：

| 类型 | 范围 | 用途 |
| --- | --- | --- |
| Short-term memory | 当前 thread | 支撑当前对话或任务的连续性 |
| Long-term memory | 跨 thread、跨会话或跨任务 | 保存未来可能复用的信息，并在需要时检索 |

messages 是短期记忆的重要载体，但短期连续性不一定只依赖 messages。State 中还可能需要当前任务摘要、计划、最近工具结果和进度信息。

State 是运行时共享结构；short-term memory 则是从“记忆作用”角度理解这些状态内容。两者角度不同，但经常重叠。当前 thread 的 State 可以记录  `messages` 、 `current_step` 、 `tool_results` 、 `findings` 、 `needs_human_review`  等任务现场信息。

长期记忆可能保存这些内容：

- 用户偏好，例如用户喜欢中文回答。

- 用户背景，例如用户是 AI Agent 初学者。

- 长期目标，例如用户正在系统学习 AI Agent。

- 跨任务经验，例如上次已经学完 LangGraph 的 loop 和 HITL。

- 可持续复用的知识片段，例如用户主要想走 Python 技术栈。

这些信息不仅服务当前 thread，也可能在未来的多个任务中复用。

把 LangGraph 学清楚，可以先抓住一条主线：先定义 State，再把工作拆成 node，用 edge 描述控制流；需要累积时为字段配置 reducer，需要分支和迭代时明确路由与停止条件，需要人工判断时用 interrupt 和 checkpoint 暂停、恢复。记忆则按当前 thread 与跨 thread 的复用范围分别设计。

END

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzcwMTQyODE0MQ%3D%3D&mid=2247483722&idx=1&sn=351a69382503b4c4f68b1bfc6ea7167e&chksm=f4a1f988c3d6709e8fac9acc9eba16e1a0c378c9a0737d986ef1a60c2954c8ef1095aa2c8b2d
