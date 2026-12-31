---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY4MzQ2NzYzMw%3D%3D&mid=2247483859&idx=1&sn=5e80e8ac5456b3bde1609f4544215511&chksm=f3b3f7cdc4c47edbf802984d61c822f1849e8639351685215f2c746ae698a871b83204ba44c2"
title: "第12讲 LangChain 工程化落地：从 Chain 到 Agent——给“单个智能体“盖一栋结实的楼"
account: "PASM认知引擎"
published_at: "2026-11-07 11:26:47"
saved_at: "2026-12-30 00:14:31"
sync_id: "art_103d8fc77fdd452aa8e28ee8ac054549"
parse_status: "ok"
---

# 第12讲 LangChain 工程化落地：从 Chain 到 Agent——给“单个智能体“盖一栋结实的楼

> 本讲承接第11讲《多智能体框架实战：CrewAI / AutoGen / AgentScope 对比》，把镜头从"团队"拉回"个体"：第11讲解决了"多个智能体怎么协同"，但单个智能体自身的工程化还没答案。本讲用 LangChain / LangGraph 把这件事讲透——提示词链怎么组织（LCEL）、记忆怎么分层、工具怎么标准化（Function Calling）、复杂状态怎么管理（LangGraph 状态机）、跑出问题怎么查（可观测）。读完你能带走四件事：① 一句  `prompt | llm | parser`  背后的"可运行单元（Runnable）"心智模型；② 一份可插拔的会话记忆方案（换存储不动链）；③ 一个真正会"想—做—看"的 ReAct 智能体（LangGraph 两行搞定）；④ 一套从第一天就开着的可观测习惯。

## 一、引子·为什么：你会调 LLM，但你还不会"盖楼"

第11讲结尾我给你留了句话：**LangGraph 的状态机、第10讲的 DAG 画布、第11讲的 Team 原语，本质是同一个东西的三种方言。** 本讲先把"方言"这件事放下，回到更底层的一个问题——

你已经能写一段 Python 调通 DeepSeek 了（呼应第04讲选型）。第05/06讲你也学会写系统提示词、画 5 步主干图了。第09讲看过 Manus 的"规划—执行—反思"循环。可是当老板说"把这个客服机器人上线、要能记住用户上句话、能查库存、挂到我们 API 上、出问题能查日志"，你会发现：**调通一个 LLM 调用，和交付一个生产级智能体，中间差着一整栋楼。**

这栋楼有五层，每一层第11讲之前我们都没有正经盖过：

- 编排层 ：提示词 + 模型 + 解析，三个步骤怎么优雅地串起来？手写  `resp = llm(prompt.format(x))`  当然能跑，但你要异步、要流式输出、要批量、要重试——每一件都得自己造轮子。
- 记忆层 ：多轮对话的记忆，不能每次都把整段历史塞给模型（第11讲成本表里你已经见过"历史全量传递"怎么烧 token）。
- 工具层 ：让模型"调用函数"而不是"输出一段你还得自己解析的文字"，这是从"聊天"到"干活"的分水岭。
- 状态层 ：复杂任务要走"想一步→调工具→看结果→再想"的循环，用 if/while 硬写会很快变成意大利面。
- 可观测层 ：第11讲避坑清单第 7 条说"没有 trace 就上线 = 瞎子开车"，本讲给具体工具。

作者做 **OPC 一人公司平台** 时，第一步就是把"编排"做成可视化：画布上一个节点，代码里其实就是  `prompt | llm | parser`  这一行—— **LangChain 的 LCEL 和 OPC 的 DAG 节点，是同一思想的两种皮肤**。而 **PASM 认知引擎** 的"记忆层 / 事实层"设计，恰好能帮我们看懂 LangChain 记忆抽象为什么要把"存储"和"链"拆开。所以本讲不是孤立讲一个库，而是用 LangChain 把前 11 讲散落的概念，钉成一套可落地的工程方法。

《手把手教你搭建自己的AI智能体》有句被我反复引用的话—— **"框架是杠杆不是枷锁"**。本讲的目标，就是让你真正握住 LangChain 这杆杠杆，而不是被它的 API 数量吓退。

## 二、原理·深入：LangChain 不是"一个库"，是五层抽象

### 2.1 LCEL：把"步骤"变成"可组合单元"

LCEL（LangChain Expression Language）的核心就一句话：**每一段处理逻辑都是一个 Runnable，Runnable 之间用  `|`  管道符串联。** 最小闭环：

```nginx
Prompt ──▶ LLM ──▶ OutputParser
  (填槽)    (推理)      (抽字段)
```

 `ChatPromptTemplate`  填槽、 `ChatOpenAI`  推理、 `StrOutputParser`  把模型输出拆成字符串，三者都是 Runnable， `prompt | llm | parser`  拼起来还是个 Runnable。好处不是"少写几行"，而是：**只要是可运行单元，就自动获得 async（ `.ainvoke` ）、流式（ `.stream` ）、批量（ `.batch` ）、重试、并行**这些能力，你一行都不用写。这才是"编排层"该有的样子。

对比一下手写版就懂差距：

| 维度 | 手写  `llm(prompt.format(x))`  | LCEL `prompt | llm | parser` |
| --- | --- | --- | --- | --- |
| 异步 / 流式 | 自己包 asyncio / 攒 token | 免费获得  `.ainvoke`  /  `.stream`  |  |  |
| 批量 | for 循环 + 线程池 |  `.batch([...])`  一行 |  |  |
| 调试 | print 到处插 | 内置 tracer（见 2.5） |  |  |
| 复用 | 函数拷贝 | 任意 Runnable 拼装 |  |  |

廖显东在《从0到1搭建AI智能体》里把 LCEL 当作"智能体工程化第一课"，原因就在这：**它逼你把流程拆成"可替换的单元"，而不是一坨不可分的脚本。** 这和第10讲"节点间传消息不传记忆"、第11讲"角色/消息/终止三件套"是一脉相承的——都是"组件化思维"。

### 2.2 记忆层：存储和链，必须解耦

早期 LangChain 有个  `ConversationBufferMemory` ，塞在 Chain 内部当隐藏参数——它**在第 0.3 版已被废弃**，别再用。现代做法是  `RunnableWithMessageHistory` ：它把"链"和"历史存哪"彻底拆开。

关键认知：**记忆 = 一份按 session_id 取历史的函数 + 一份存储后端**。存储后端是可替换的——今天用内存  `InMemoryChatMessageHistory` ，明天换成 Redis、Postgres，链的逻辑一行不动。这正是 PASM 把"记忆层"独立出来的同款思想：**记忆的"怎么存"和"怎么用"是两件事，耦合在一起就永远上不了生产。**

记忆策略也得按对话长度选，别无脑全量缓冲：

| 策略 | 做法 | 适用 | 成本 |
| --- | --- | --- | --- |
| 全量缓冲 | 每轮塞全部历史 | 极短对话 | 高（随轮数线性涨） |
| Token 窗口 |  `trim_messages`  按 token 截断 | 中等对话 | 中 |
| 摘要压缩 | 旧轮压成摘要再注入 | 长对话 | 高（每轮多一次调用） |
| 向量检索 | 语义挑出相关轮次 | 超长 / 知识型 | 中（多一次检索） |

PASM 的"事实层"比这更狠——它不让智能体交换"一段话历史"，而是交换"一条可验证的结构化断言"。换言之，**自然语言历史是最松的契约，结构化事实是最紧的契约**（这条光谱第11讲 2.4 节讲过）。LangChain 的记忆是"松"的一端，好处是接入快；生产系统往往需要在紧的一端补一层建模——这正是 PASM 的用武之地。

### 2.3 工具层：从"输出文字"到"调用函数"

让模型干活，最笨的办法是让它输出  `"查一下北京"`  然后你用正则去解析。正解是 **Function Calling（函数调用）**：你把一个 Python 函数连同它的名字、参数 schema、docstring 交给模型，模型返回的是**结构化的调用请求**（ `tool_calls` ），你直接执行函数、把结果喂回去。

这里有个工程师容易忽略的细节：**模型的工具调用能力，取决于底座模型，不取决于框架**（呼应第04讲选型表、第11讲避坑第 6 条）。LangChain 的  `bind_tools`  只是把函数 schema 挂到模型请求上；如果底座模型（某些小参数 / 量化模型）function calling 不稳，框架再漂亮也白搭。所以选模型时，"工具调用稳定性"要列成硬指标。

### 2.4 状态层：智能体 = 一张图

"想一步→调工具→看结果→再想"这个循环，学名叫 **ReAct（Reasoning + Acting）**。用 if/while 硬写是这样的：

```python
while True:
    resp = llm(messages)
    if resp.tool_calls:
        messages += execute_tools(resp.tool_calls)
    else:
        break
```

能用，但一加"条件分支""人工确认""并行工具"就崩。LangGraph 的做法是**把智能体显式建成一张状态图（StateGraph）**：

```css
        ┌──(有 tool_calls)──▶ [tools: 执行工具] ──┐
START ─▶ [agent: 调用模型]                          ├──▶ 回到 agent
        └──(无 tool_calls)──▶ END ◀────────────────┘
```

每个节点是一个函数，每条边是一个状态转移， `agent`  节点根据"上一条消息有没有 tool_calls"决定下一步去哪。看到了吗？**这就是第10讲的 DAG 画布、第11讲的 Team 原语，在代码里的第三种长相。** 同一种"节点 + 流转"思想，OPC 画布上是拖拽，第11讲是 Team 配置，这里是一张图——本讲开头那句"三种方言"，到此闭环。

 `create_react_agent`  就是把上面这张图用两行封装好（第三节实战）；等你要在"调工具"前插一个"人工确认"、或让两个工具并行跑，再回到手动建图即可。

### 2.5 可观测层：先有 trace，才敢上线

第11讲避坑第 7 条"没有 trace 就上线 = 瞎子开车"。LangChain/LangGraph 给三档可观测能力：

- 零配置调试 ：  `from langchain_core.globals import set_debug; set_debug(True)`  打印所有中间步骤。

- 结构化追踪 ：  `ConsoleCallbackHandler`  （来自  `langchain_core.tracers`  ）输出每步的 Span 树，含 token 用量。

- 生产级平台 ：设  `LANGSMITH_TRACING=true`  +  `LANGSMITH_API_KEY`  ，上 LangSmith 看完整链路、做评测（第14讲"评测/可观测"会展开）。

PASM 的"记忆路由"（决定谁看得到哪部分事实）本质上也是一种可观测性——它让你能审计"这条信息流向了哪个智能体"。可观测不是装饰，是工程化的地基。

## 三、实战·可运行：从一行链到一个会干活的 Agent

### 3.0 环境约定

```nginx
pip install langchain langchain-openai langgraph
```

> 版本提醒（重要）：LangChain 早已拆包—— `langchain` （高层编排）、 `langchain-core` （原语）、 `langchain-openai` （OpenAI 兼容接入）各自独立。底座模型统一走 **OpenAI 兼容端点**（呼应第04讲），本讲用 DeepSeek 做示例，换 Qwen / GLM 只改  `base_url`  和  `api_key` 。 `langchain-community`  是第三方集成大杂烩、维护节奏不一，核心能力优先用第一方包（ `langchain-openai`  等）， `community`  谨慎选取。**所有示例锁定版本号再上线，别  `pip install -U`  一把梭。**

### 3.1 LCEL：最小可运行闭环

```python
# lcel_basic.py
import os
from langchain_core.prompts import ChatPromptTemplate
from langchain_openai import ChatOpenAI
from langchain_core.output_parsers import StrOutputParser
llm = ChatOpenAI(
    model="deepseek-chat",
    base_url="https://api.deepseek.com/v1",   # OpenAI 兼容端点
    api_key=os.environ["DEEPSEEK_API_KEY"],
    temperature=0,
)
prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一名资深技术编辑，回答专业且通俗。"),
    ("human", "用 200 字以内解释什么是 {concept}。"),
])
chain = prompt | llm | StrOutputParser()   # 三个 Runnable 拼成一条链
print(chain.invoke({"concept": "LCEL"}))
```

这就是 2.1 节那张图的全部代码。 `chain`  是 Runnable，所以  `chain.astream(...)`  /  `chain.batch([...])`  都能直接用。

### 3.2 记忆层：可插拔的多轮对话

```python
# memory_basic.py
from langchain_core.chat_history import InMemoryChatMessageHistory
from langchain_core.runnables.history import RunnableWithMessageHistory
from langchain_core.prompts import MessagesPlaceholder
prompt = ChatPromptTemplate.from_messages([
    ("system", "你是袜子品牌顾问。"),
    MessagesPlaceholder(variable_name="history"),  # 历史注入点
    ("human", "{question}"),
])
chain = prompt | llm | StrOutputParser()
store = {}
def get_session_history(session_id: str) -> InMemoryChatMessageHistory:
    # 工厂函数：按 session_id 取/建历史；生产环境换成 Redis 后端，这里逻辑不动
    return store.setdefault(session_id, InMemoryChatMessageHistory())
chat = RunnableWithMessageHistory(
    chain,
    get_session_history,
    input_messages_key="question",
    history_messages_key="history",
)
cfg = {"configurable": {"session_id": "user-001"}}   # 同一 session = 共享记忆
print(chat.invoke({"question": "我叫小舟"}, config=cfg).content)
print(chat.invoke({"question": "我叫什么"}, config=cfg).content)  # 输出：你叫小舟
```

换 Redis 只需改  `get_session_history`  内部一行（用  `langchain_community.chat_message_histories.RedisChatMessageHistory` ），其余代码原封不动——这就是 2.2 节说的"存储和链解耦"。

### 3.3 工具层：让模型"调用函数"

```python
# tools_basic.py
from langchain_core.tools import tool
@tool
def get_weather(city: str) -> str:
    """获取指定城市的天气概况。Args: city: 城市名"""
    # 示意：真实场景请对接气象 API，此处返回假数据
    return f"{city}：晴，22℃，微风（示意数据）"
tools = [get_weather]
llm_with_tools = llm.bind_tools(tools)   # 把工具 schema 挂到模型上
msg = llm_with_tools.invoke("北京今天天气怎么样？")
print(msg.tool_calls)
# 输出形如：[{'name': 'get_weather', 'args': {'city': '北京'}, 'id': 'call_xxx'}]
```

注意 docstring—— **模型靠它来判断"什么时候该调哪个工具"**，写含糊了就会漏调。参数用类型注解（ `city: str` ），LangChain 据此自动生成 JSON schema。

### 3.4 状态层：两行跑通一个 ReAct Agent

把 3.3 的工具交给  `create_react_agent` ，"想—做—看"循环自动闭合：

```python
# agent_basic.py
from langgraph.prebuilt import create_react_agent
from langchain_core.messages import HumanMessage
agent = create_react_agent(llm, tools)   # 两行：建好 ReAct 图
result = agent.invoke({"messages": [HumanMessage(content="北京今天天气怎么样？")]})
print(result["messages"][-1].content)     # 最终自然语言回答
# 想看完整轨迹？打印 result["messages"]：人话 → 工具调用请求 → 工具返回 → 最终答案
```

 `result["messages"]`  就是 2.4 节那张图的"执行日志"：你能看到模型哪一轮决定调工具、工具返回了什么、最终怎么总结。这正是可观测的起点。

想给 Agent 加"跨轮记忆"？挂一个 checkpointer 即可（呼应 3.2 的记忆主题）：

```cpp
from langgraph.checkpoint.memory import MemorySaver
agent = create_react_agent(llm, tools, checkpointer=MemorySaver())
cfg = {"configurable": {"thread_id": "user-001"}}
agent.invoke({"messages": [HumanMessage("北京天气？")]}, config=cfg)
agent.invoke({"messages": [HumanMessage("那上海呢？")]}, config=cfg)  # 记得上文
```

### 3.5 可观测层：从第一行就开着

```python
# observe_basic.py
from langchain_core.tracers import ConsoleCallbackHandler
from langchain_core.globals import set_debug
set_debug(True)   # 全局打印每一步；或用下面这行只看单链
print(chain.invoke(
    {"concept": "LCEL"},
    config={"callbacks": [ConsoleCallbackHandler()]},   # 结构化 Span 树
))
```

生产级建议直接上 LangSmith： `export LANGSMITH_TRACING=true`  +  `export LANGSMITH_API_KEY=...` ，链路自动上报，还能跑评测集（第14讲详述）。

### 3.6 把智能体接进你的 API（呼应第11讲 §3.4）

和 CrewAI 那段一样，用 FastAPI 包一层就变成你服务里的端点：

```python
# main.py
from fastapi import FastAPI
from pydantic import BaseModel
app = FastAPI()
class Q(BaseModel):
    concept: str
@app.post("/api/explain")
def explain(body: Q):
    return {"text": chain.invoke({"concept": body.concept})}
```

```apache
pip install fastapi uvicorn && uvicorn main:app --port 8000
curl -X POST http://127.0.0.1:8000/api/explain -H "Content-Type: application/json" -d '{"concept":"LCEL"}'
```

到这一步，"调 LLM 的脚本"变成了"你自己服务里的端点"——鉴权、限流、私有部署全回到你手里。这也是 OPC 平台把节点标准化成"输入字段 → 输出字段"的根本原因：**只有字段可编程，业务才可组装。**

### 3.7 跑起来花多少、卡在哪（量级示意）

以 DeepSeek-chat、同一主题为例（**以下数字为量级示意，以你本地实测为准**）：

| 观察项 | LCEL 单链 | 带记忆多轮 | ReAct Agent |
| --- | --- | --- | --- |
| 模型调用次数（示意） | 1 次 | 每轮 1 次 + 历史注入 | 2–5 次（看工具循环几轮） |
| 记忆 token 成本（示意） | 0 | 随轮数线性涨 | 随轮数涨 + 工具上下文 |
| 调试可见性 | Console tracer | 同上 + 历史落库 |  `result["messages"]`  全轨迹 |
| 代码行数（示意） | ~15 行 | ~30 行 | ~25 行（含 @tool） |

两条经验：① 记忆和 Agent 的 token 成本都随轮数涨，**长对话务必上 token 窗口截断或摘要**（见 2.2 表）；② Agent 每多一轮工具循环就多一次模型调用，循环层数要设上限，否则又回到第11讲那个"两个 bot 吵 50 轮烧钱"的坑。

## 四、避坑·衔接：别在工程化这栋楼上踩坑

九个坑，按踩到的概率排序：

- 包拆分搞混（最高发） 。  `langchain`  /  `langchain-core`  /  `langchain-openai`  /  `langchain-community`  是四个包。  `ChatOpenAI`  在  `langchain_openai`  ，  `RunnableWithMessageHistory`  在  `langchain_core.runnables.history`  ，  `InMemoryChatMessageHistory`  在  `langchain_core.chat_history`  。导错包=满屏 ImportError。对策：核心用第一方包，社区集成谨慎用。
- 用了废弃的 Memory 。  `ConversationBufferMemory`  在 0.3 已废弃。对策：一律  `RunnableWithMessageHistory`  + 可插拔存储。
-  `pip install -U`  一把梭 。LangChain 大版本破坏性变更频繁，升级当迁移项目做，锁版本号再动。
- 工具 docstring 写得烂 。模型靠 docstring 选工具、靠类型注解生成参数。含糊描述 = 漏调 / 错调。对策：docstring 写清"何时用 + 参数含义"，参数用强类型。
- 底座模型 function calling 不稳 。某些小参数 / 量化模型调工具会吐出畸形  `tool_calls`  ，  `should_continue`  判断会误判（社区已有踩坑记录）。对策：选模型时把"工具调用稳定性"列硬指标（呼应第04讲），上线前用真实模型跑通工具循环再发布。
- 记忆无上限 。  `InMemoryChatMessageHistory`  不截断，200 轮对话每轮塞全部历史，token 爆炸。对策：  `trim_messages`  按 token 截断，或摘要 / 向量检索策略（2.2 表）。
- 一上来就  `create_react_agent`  然后改不动 。预建 Agent 适合起步；要插"人工确认""并行工具""条件分支"，得回到手动  `StateGraph`  。对策：先预建跑通，再按需手动建图。
- 没有 trace 就上线 （呼应第11讲避坑第 7 条、本讲 2.5）。对策：开发期  `set_debug(True)`  或  `ConsoleCallbackHandler`  ，生产期 LangSmith，第一天就开。
- 过度工程化 。  `prompt | llm | parser`  能解决的事，别上 LangGraph。呼应《手把手教你搭建自己的AI智能体》那句"框架是杠杆不是枷锁"—— 杠杆用对了省力，举着杠杆当杠铃练，累的是自己。

**选型决策（文字版）**：单个 prompt→回答，用 LCEL 就够了；要多轮记忆，加  `RunnableWithMessageHistory` ；要模型调函数干活，加  `@tool`  +  `bind_tools` ；要"想—做—看"自主循环，上  `create_react_agent`  /  `StateGraph` ；全链路要查问题，开 tracer / LangSmith。一层一层加，别一步到位。

**下讲预告（第13讲）：Dify 平台与架构深度剖析。** 本讲我们把智能体"个体"的工程化讲完了，但你也许会问：这些 LangChain 代码，和第07讲扣子、第10讲 Dify Workflow 里拖的节点，到底什么关系？第13讲我们正面拆解 **Dify**——工作流节点背后的执行模型、知识库 / RAG 管线怎么接、模型路由怎么配，并把它和第07讲扣子、本讲 LangChain/LangGraph 做一次"定位三岔口"对照：低代码平台、LangChain 代码库、自研引擎（OPC/PASM），各自站在哪、该选谁。**届时你会发现：Dify 的 Workflow 节点，和本讲的 LCEL Runnable、第10讲的 DAG、第11讲的 Team 原语，是同一棵知识树上结出的四颗果子。**

> 学习节奏建议：本讲代码建议**亲手跑一遍**，尤其 3.4 的 ReAct Agent——把  `result["messages"]`  打印出来，亲眼看看"模型决定调工具 → 工具返回 → 模型总结"的全过程。跑之前，回第04讲把 DeepSeek 端点配好、回第10讲把"调研员 + 写手"在 Dify 画布上走一遍；**同一个 ReAct 循环、低代码和代码两种实现对照着看，状态机心智模型才算真正长在你脑子里。**

_本讲完。下一讲回到"平台层"收口：用 Dify 把前 12 讲的知识串成一张对照图。专栏配套的 OPC 一人公司平台与 PASM 认知引擎源码导读，仍按承诺放在第 15–16 讲商业化部分统一展开。_

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY4MzQ2NzYzMw%3D%3D&mid=2247483859&idx=1&sn=5e80e8ac5456b3bde1609f4544215511&chksm=f3b3f7cdc4c47edbf802984d61c822f1849e8639351685215f2c746ae698a871b83204ba44c2
