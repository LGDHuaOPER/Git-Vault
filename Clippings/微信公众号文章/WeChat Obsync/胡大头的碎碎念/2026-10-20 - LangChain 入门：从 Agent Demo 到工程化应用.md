---
source_url: "https://mp.weixin.qq.com/s?__biz=MzcwMTQyODE0MQ%3D%3D&mid=2247483708&idx=1&sn=bf33091fdfd73ad468df85d1d59b6398&chksm=f4a1f9fec3d670e8dc19f922cdca339a82e17dd2b5e64a19adb240ae5f04159f528475b057c4"
title: "LangChain 入门：从 Agent Demo 到工程化应用"
account: "胡大头的碎碎念"
published_at: "2026-10-20 17:28:04"
saved_at: "2026-12-28 09:16:17"
sync_id: "art_88af96e82fc74f07a6c37ef3478dabdd"
parse_status: "ok"
---

# LangChain 入门：从 Agent Demo 到工程化应用

FIELD NOTES / AGENT ENGINEERING

一个 Agent Demo 很快能跑起来；真正要做成应用，还得处理工具边界、状态恢复、人工审批、错误预算和运行评估。

LangChain 是一套帮助开发者组织模型、工具和 Agent 执行循环的框架。它能统一一部分模型调用接口，简化工具注册，并提供现成的 Agent 入口。但“框架替你搭起循环”不等于“框架替你定义业务权限、成功条件和风险边界”。

这篇从一个最小的 create_agent 示例出发，逐步讲清楚工具 Schema、结构化输出、Middleware，再补上短期记忆、RAG、审批和评测这些从 Demo 走向应用时绕不开的部分。

本文看点

01

LangChain Agent、Tool、Runtime 与 LangGraph 的职责边界

02

Tools 参数 Schema、response_format 与 Middleware 的基本用法

03

State、短期记忆、Checkpoint 和长期 Store 的区别

01

FOUNDATION

### 一、先看 LangChain 在 Agent 里负责什么

手写一个工具型 Agent，通常要处理消息、工具 Schema、模型与工具的循环、停止条件和运行时。LangChain 把其中一部分通用工作封装起来，例如统一模型接口、注册工具、管理基本的 Agent Loop，并与周边生态集成。

可以把一个 LangChain Agent 粗略拆成：

| 部件 | 负责什么 |
| --- | --- |
| 模型 | 根据消息和工具描述生成回复或工具调用请求 |
| Tool | 把查询、计算或外部操作暴露给模型 |
| Agent Runtime | 执行工具调用、回填结果并组织下一轮 |
| Middleware | 在 Agent 生命周期中插入日志、限流、重试或审批等程序逻辑 |
| State / Memory | 跟踪任务和对话进度，必要时保存以便恢复 |

这个拆法也能帮我们选对工具：如果整个流程步骤固定，用 Prompt、模型和输出解析器组成的确定性 Chain 往往更直接；如果下一步需要根据中间结果临时决定，才需要 Agent Loop。LangChain 的 create_agent 提供了常见 Agent 循环的较高层入口，它构建在 LangGraph 运行时上。需要自己精细控制状态转移、分支、暂停和恢复时，可以进一步使用 LangGraph；LangSmith 则用于追踪、调试和评估运行。

一个最小 Agent

下面创建一个天气查询 Agent。模型决定是否调用工具，Agent Runtime 负责运行工具并把结果交回模型。

···python

from langchain.agents import create_agent

def get_weather(city: str) -> str:

"""Get weather for a given city."""

return f"{city} 是晴天。"

# create_agent(...),这是创建 agent 的核心入口

agent = create_agent(

model="openai:gpt-5.4",

tools=[get_weather],

system_prompt="你是一个乐于助人的中文助手。",

)

# agent.invoke(...)，这是运行 agent 的方式之一

result = agent.invoke(

{

"messages": [

{"role": "user", "content": "上海天气怎么样？"}

]

}

)

这里的天气函数返回一个写死的字符串，并没有连接真实天气服务。要在本地运行，还需要安装对应提供方的 LangChain 集成包并配置 API 凭据。模型标识和集成包会变化，运行前要核对当前提供方文档。

02

TOOL LOOP

### 二、Tools、Messages 和 Agent Loop 是一条链

Tool 给模型提供外部能力，弥补模型不了解实时信息、不能直接操作外部世界的限制。一个最小 Tool 描述通常由函数名、参数类型和说明组成：

···python

def get_weather(city: str) -> str:

"""Get weather for a given city."""

return f"{city} 是晴天。"

多个工具接入后，Agent 需要判断选哪个工具、传什么参数、按什么顺序调用；如果结果不对，还要定位是 Prompt、工具说明、参数还是返回内容造成的。工具名应明确，docstring 要说明用途和适用场景，system prompt 则写清任务边界。

可以先用这个排查顺序：

模型没选对工具：

先检查工具名、描述和 system prompt 是否讲清了用途与边界。

模型调用了工具，但结果仍然不对：

再检查参数 Schema、工具实现和返回值是否可靠。

高风险操作：

还要检查程序侧权限与审批；Prompt 不能替代权限控制。

Agent 每轮决策都依赖上下文。Messages 里可能包括系统指令、用户输入、模型回复、工具调用请求、工具结果和历史消息。模型提出调用请求时，真正执行函数的是 Agent Runtime；工具执行完后，结果会回到消息与状态中，供模型决定下一步。

LangChain 的 invoke() 可以先理解为同步跑完一次 Agent 并拿回结果；stream() 可以边运行边返回内容或过程更新。选择哪一种取决于应用要展示什么：

| 方法 | 适合的场景 |
| --- | --- |
| invoke() | 一次请求，等完整结果 |
| stream() | 一次请求，边生成边返回 |
| batch() | 多条独立请求，一起处理 |
| ainvoke() / astream() / abatch() | 在异步程序中调用 |

invoke() 适合最小 Demo、简单任务、调试入门，以及先确认工具是否接通。stream() 适合聊天界面、需要实时展示输出、观察 Agent 执行过程，以及长回答或长任务。

对模型直接调用时，stream() 常用于逐块接收生成内容。对 Agent 来说，流式还可以展示不同层次的信息：中间状态更新、模型 token，或工具发出的自定义进度。仅仅调用 stream() 不代表所有运行细节都会自动显示，具体取决于选择的流式模式和前端怎样处理事件。

03

SCHEMA

### 三、把 Tool 的输入契约写清楚

Tool 本质上是一个有明确输入和输出的可调用函数。模型看见工具名、用途和参数定义后，才有机会发起正确调用；真正执行函数的仍然是运行时。

先看一个不带显式 Pydantic Schema 的工具：

···python

from langchain.tools import tool

@tool

def get_order_status(order_id: str) -> str:

"""查询订单状态。用户询问订单进度时使用，参数必须是完整订单号。"""

order_statuses = {

"A100": "配送中",

"B200": "已送达",

}

return order_statuses.get(order_id, f"未找到订单：{order_id}")

这里有四个关键部分：

@tool：

把普通 Python 函数包装成 LangChain Tool。

get_order_status：

工具名，告诉模型这项能力是什么。

函数说明：

帮助模型判断何时该调用这个工具。

order_id: str：

参数类型会参与生成工具的输入 Schema。

如果参数重要或比较复杂，可以用 Pydantic 把字段含义也写清楚：

···python

from pydantic import BaseModel, Field

from langchain.tools import tool

class OrderLookupInput(BaseModel):

order_id: str = Field(

description="要查询的完整订单号，例如 A100"

)

@tool(args_schema=OrderLookupInput)

def get_order_status(order_id: str) -> str:

"""查询订单当前状态。"""

order_statuses = {

"A100": "配送中",

"B200": "已送达",

}

return order_statuses.get(order_id, f"未找到订单：{order_id}")

Schema 不只是告诉模型“需要一个字符串”，还可以说明这个字符串应该是什么。描述越具体，模型越容易生成符合预期的参数。但 Schema 只约束调用格式，不能证明参数真实，也不能判断用户是否有权查询该订单。工具执行前仍需由应用检查用户身份、租户范围和访问权限。

04

STRUCTURED OUTPUT

### 四、结构化输出：给业务程序一个稳定的输出结果

如果业务程序需要读取模型结果，不要每次从一段自然语言里猜字段。可以用 Pydantic 描述期望结构，再通过 Agent 的 response_format 请求结构化输出。

下面从用户请求中提取门店、场景和缺失字段。这里假设 model 已按目标提供方配置好：

···python

from pydantic import BaseModel, Field

from langchain.agents import create_agent

class DatagenRequest(BaseModel):

store_id: str | None = Field(

default=None,

description="用户提到的门店 ID；未提供时为 None",

)

scenario: str | None = Field(

default=None,

description="要生成数据的业务场景；未说明时为 None",

)

missing_fields: list[str] = Field(

description="继续执行前还缺少哪些必需信息",

)

agent = create_agent(

model=model,

tools=[],

system_prompt="从用户请求中提取造数任务信息；没有提到的字段不要编造。",

response_format=DatagenRequest,

)

result = agent.invoke({

"messages": [

{"role": "user", "content": "帮我给门店 S001 生成一批优惠券数据"}

]

})

request = result["structured_response"]

print(request)

要分清两种 Schema：

| Schema | 约束什么 | 谁会使用 |
| --- | --- | --- |
| Tool 的 args_schema | 调用某个工具时的参数 | 工具函数 / Agent Runtime |
| Agent 的 response_format | Agent 最终返回的结构 | 你的业务程序 |

前者是模型向工具传数据；后者是 Agent 向应用程序交结果。response_format 能帮助框架按目标结构返回并校验结果，但字段齐全不代表业务事实正确。重要字段还要做范围、引用和业务规则校验；不同模型对原生结构化输出的支持也可能不同。

05

MEMORY

### 五、Messages 之外，还要管理 State 和 Memory

一段短对话可以把上下文直接放在 Messages 里。多轮对话或长任务还需要区分几个概念：

| 概念 | 关注的问题 | 例子 |
| --- | --- | --- |
| Messages | 模型当前能看到哪些对话和工具交互？ | 用户输入、模型回复、工具结果 |
| State | 程序需要跟踪什么来控制或恢复任务？ | 阶段、重试次数、任务结果、完成状态 |
| Short-term Memory | 一个会话线程要保留哪些消息与中间状态？ | 同一 thread 的消息历史和 checkpoint |
| Long-term Memory | 哪些信息未来仍可能复用？ | 经确认的用户偏好、项目约定 |

LangChain Agent 可以用 Checkpointer 保存线程状态，并通过 thread_id 识别会话。连续对话复用同一个 ID；不同会话使用不同 ID。下面用内存 Checkpointer 演示：

···python

from langchain.agents import create_agent

from langgraph.checkpoint.memory import InMemorySaver

agent = create_agent(

model=model,

tools=tools,

checkpointer=InMemorySaver(),

)

thread_config = {"configurable": {"thread_id": "conversation-001"}}

first = agent.invoke(

{"messages": [{"role": "user", "content": "我叫林青。"}]},

config=thread_config,

)

follow_up = agent.invoke(

{"messages": [{"role": "user", "content": "我刚才告诉你什么名字？"}]},

config=thread_config,

)

InMemorySaver 适合教学和原型，进程结束后数据不会像数据库那样持久保存。生产环境通常需要持久 Checkpointer。跨线程的长期记忆则是另一件事，可以用 Store 按命名空间和键保存，再由工具按需读取。保存哪些信息、怎样按用户或组织隔离、什么时候更新、如何更正或删除，仍由应用设计。

06

MIDDLEWARE

### 六、Middleware 把程序逻辑插入 Agent 生命周期

Prompt 告诉模型怎么做，工具让模型能调用外部能力。日志、重试、限流、安全检查和人工审批等程序逻辑，适合放在 Agent 执行过程的 Middleware 中。

大致生命周期如下：

![LangChain Agent Middleware 生命周期流程图](附件资源/LangChain%20入门：从%20Agent%20Demo%20到工程化应用/img_1.png)

before_agent / after_agent 通常每个任务运行一次；before_model / after_model 会在每次模型调用前后运行，因此多轮 Agent 可能多次触发。wrap_model_call 和 wrap_tool_call 则包住模型或工具调用，可以在调用周围增加重试、缓存或策略检查。

下面是一个简单的日志 Middleware：@before_model 表示每次调用模型之前运行这个函数。

···python

from typing import Any

from langchain.agents import AgentState, create_agent

from langchain.agents.middleware import before_model

from langgraph.runtime import Runtime

@before_model

def log_before_model(

state: AgentState,

runtime: Runtime,

) -> dict[str, Any] | None:

print(f"即将调用模型，当前消息数：{len(state['messages'])}")

return None

agent = create_agent(

model=model,

tools=tools,

middleware=[log_before_model],

)

Middleware 能扩展控制点，但权限边界仍应由模型外的确定性逻辑落实。对发邮件、写入数据库或执行 SQL 等副作用工具，可以在执行前暂停，等待人工批准、修改或拒绝；中断后要依靠 Checkpointer 保存状态，再通过线程 ID 恢复。上线前还要考虑审批人身份、重复提交和工具幂等性。

07

RESILIENCE

### 七、错误恢复和预算，决定 Agent 能不能停在正确位置

Agent 出错时不要只做“再试一次”。先判断错误发生在哪一层：

模型服务暂时超时、限流或返回服务端错误，可以有限重试。

参数格式错了，应修复参数或让 Agent 重新规划。

权限不足，应拒绝或升级人工，不能靠改写 Prompt 绕过。

工具执行失败，要判断操作是否已经产生副作用，避免重复执行。

缺少业务信息，应向用户追问，而不是猜测。

Agent 还需要最大循环轮数、端到端时限、模型调用或 Token 预算、工具超时和并发限制。停止原因可能是成功、失败、待补充、转人工或预算耗尽；达到步数上限只代表运行停下，不代表任务已完成。成功必须由可检查的验收条件和证据确认。

08

EVALUATION

### 八、RAG、Trace 和评测让应用可查证、可改进

RAG 解决的是模型在回答时如何检索外部知识。常见链路是文档解析、切分、建索引、检索候选、整理证据、生成回答。每个问题都必须查资料时，可以先检索再调用模型；如果只有部分问题需要查、或需要选择不同知识源，可以把检索器做成 Tool 交给 Agent 调用。无论哪种方式，都要记录来源，并检查召回是否包含回答所需证据。

Trace 用来串起一次运行中的模型调用、工具调用、状态变化、耗时和失败位置；指标用于看成功率、延迟、成本和异常趋势。LangSmith 可以为 LangChain / LangGraph 应用提供追踪与评估能力。提示词、用户输入和工具结果可能出现在 Trace 中，因此需要设计脱敏、访问控制和保留周期。

评测应覆盖离线与线上两部分：

离线用固定案例比较 Prompt、工具、模型和流程的变化，检查任务成功、工具选择、参数、格式、失败处理、延迟和成本。

线上观察真实运行中的异常和用户反馈，把重要失败样本加入回归数据集。

能用确定性规则检查的权限、Schema、调用顺序和最终状态，不必都交给 LLM 裁判。主观质量可以用模型辅助评分，但需要人工样本校准。

LangChain 的价值是提供一套可组合的模型、工具和 Agent 构件。一个可靠的应用，还需要在它们之外定义任务范围、运行状态、预算、授权、停止条件和成功证据。把这些边界放清楚，再逐步增加 Middleware、持久化、RAG 和评测，Agent 才会从能运行的 Demo 变成可维护的系统。

END

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzcwMTQyODE0MQ%3D%3D&mid=2247483708&idx=1&sn=bf33091fdfd73ad468df85d1d59b6398&chksm=f4a1f9fec3d670e8dc19f922cdca339a82e17dd2b5e64a19adb240ae5f04159f528475b057c4
