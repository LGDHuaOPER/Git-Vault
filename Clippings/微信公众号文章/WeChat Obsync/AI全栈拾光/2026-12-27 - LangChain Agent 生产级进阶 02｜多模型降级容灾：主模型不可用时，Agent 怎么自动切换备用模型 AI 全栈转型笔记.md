---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484793&idx=1&sn=5af51a89d5c4d69b7c15b1eeff12cfc6&chksm=f0cbba4ac7bc335c2f11940fa3e571468075ef8a0de4827a1899e4c879d703c862ddda5f052d"
title: "LangChain Agent 生产级进阶 02｜多模型降级容灾：主模型不可用时，Agent 怎么自动切换备用模型 | AI 全栈转型笔记"
account: "AI全栈拾光"
published_at: "2026-12-27 09:06:00"
saved_at: "2026-12-27 12:49:17"
sync_id: "art_8e8b9e04d2db457c9ca0578c7bffc82c"
parse_status: "ok"
---

# LangChain Agent 生产级进阶 02｜多模型降级容灾：主模型不可用时，Agent 怎么自动切换备用模型 | AI 全栈转型笔记

AI全栈转型·生产落地篇

Agent 上线之后，模型调用成了最容易出问题的环节：限流、超时、区域波动，甚至模型安全策略直接拒绝回答。前面讲的异常处理里，重试针对的是临时抖动；但如果主模型持续不可用，只靠重试没有用，就要靠多模型降级。

官方目前把这件事做得比较直接：LangChain v1 的 Agent 中间件提供 ModelFallbackMiddleware，LCEL 链和普通模型调用用 Runnable.with_fallbacks。今天把这两种写法、参数细节，以及我在设计降级链时的几个考虑整理出来。

![](附件资源/LangChain%20Agent%20生产级进阶%2002｜多模型降级容灾：主模型不可用时，Agent%20怎么自动切换备用模型%20AI%20全栈转型笔记/img_1.png)

## 一、先分清三件事：重试、降级、熔断

这三件事容易混在一起写，但职责不一样。

- 重试 ：同一个模型再调用一次，解决瞬时抖动、偶发限流，一般配合指数退避。
- 降级 ：直接换一个模型，解决主模型持续故障、长时间限流、能力不可用。
- 熔断 ：主模型刚失败过，短时间内就不再去调它，直接走备用，避免每个请求都先等一次超时再切换。

顺序上，我一般按 “先重试、再降级、再兜底” 来设计：同模型重试 1 到 2 次，还失败就切备用模型；备用模型也全部失败，才走最后的人工兜底。这样正常请求的延迟不会被拉得太高，故障时也能尽快拿到可用回答。

## 二、写法一：模型对象上的 with_fallbacks（适合 LCEL 链、自定义节点）

如果你的 LangGraph 节点里直接调用 ChatOpenAI 这类模型对象，最省事的办法是 with_fallbacks。它属于 LangChain Core 的 Runnable 能力，失败时按顺序尝试备用对象，直到一个成功。

```javascript
from langchain_openai import ChatOpenAI
from langchain_anthropic import ChatAnthropic

primary = ChatOpenAI(
    model="gpt-5.4-mini",
    timeout=20,
    max_retries=1,
)

backup = ChatAnthropic(
    model="claude-sonnet-4-6",
    timeout=20,
    max_retries=0,
)

model = primary.with_fallbacks([backup])
```

with_fallbacks 的几个关键参数：

-  `fallbacks：备用 Runnable 列表，按顺序尝试；`
- exceptions_to_handle ：默认是  `(Exception,)`  ，也就是捕获所有异常；想只在限流、超时时切换，可以传对应 SDK 的异常类型，比如  `openai.RateLimitError`  、  `openai.APITimeoutError`  ；
-  `exception_key：可选，把触发的异常作为输入传给备用对象，适合需要在备用分支里记录或提示错误的场景。`

放到 LangGraph 节点里，业务图基本不用改：

```python
from langgraph.graph import StateGraph, START, END
from langchain_core.messages import HumanMessage
from typing import TypedDict, Annotated
from langgraph.graph.message import add_messages

class State(TypedDict):
    messages: Annotated[list, add_messages]

def chat_node(state: State):
    # model 就是上面 with_fallbacks 包装过的对象
    return {"messages": [model.invoke(state["messages"])]}

builder = StateGraph(State)
builder.add_node("chat", chat_node)
builder.add_edge(START, "chat")
builder.add_edge("chat", END)
```

这里有个小细节：我给主模型留了 max_retries=1，备用模型设成 0。原因是 SDK 自带重试和 with_fallbacks 的降级会叠加，如果两边都重试三次，一次故障可能要等半分钟；把重试次数集中管理，超时时间更好预估。

## 三、写法二：Agent 中间件 ModelFallbackMiddleware（create_agent 场景）

如果你用的是 LangChain v1 的 create_agent，官方已经把降级做成内置中间件了，不用再手动包一层。

```javascript
from langchain.agents import create_agent
from langchain.agents.middleware import ModelFallbackMiddleware, ModelRetryMiddleware

agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[],
    middleware=[
        ModelRetryMiddleware(max_retries=2),
        ModelFallbackMiddleware(
            "openai:gpt-5.4-mini",
            "anthropic:claude-sonnet-4-6",
        ),
    ],
)
```

ModelFallbackMiddleware 的配置项：

![](附件资源/LangChain%20Agent%20生产级进阶%2002｜多模型降级容灾：主模型不可用时，Agent%20怎么自动切换备用模型%20AI%20全栈转型笔记/img_2.png)

fallback_on 用来控制 “哪些错误才值得切换模型”，比如只在超时、连接错误时切换：

```python
ModelFallbackMiddleware(
    "openai:claude-sonnet-4-6",
    fallback_on=(TimeoutError, ConnectionError),
)

def should_fallback(exc: Exception) -> bool:
    return isinstance(exc, (TimeoutError, ConnectionError))

ModelFallbackMiddleware("gpt-6.1-terra", fallback_on=should_fallback)
```

文档里还特别说明了两个边界：

- 非匹配的异常会直接抛出，不会继续试后面的备用模型；
- LangGraph 的控制流异常总是直接抛出，不经过这个过滤器。

### 补充一个：模型拒答也能触发降级

模型因为安全策略拒绝回答时，在多数厂商那边是一次 “成功响应”，普通异常捕获抓不到。官方提供了 ModelRefusalMiddleware（需要 langchain>=1.4.9），它会把拒答转成 ModelRefusalError。

顺序有讲究：ModelFallbackMiddleware 要放在 ModelRefusalMiddleware 前面，这样拒答抛出的错误才有机会被降级逻辑接住。

```javascript
from langchain.agents import create_agent
from langchain.agents.middleware import (
    ModelFallbackMiddleware,
    ModelRefusalMiddleware,
)

agent = create_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[],
    middleware=[
        ModelFallbackMiddleware("openai:gpt-6.1-sol"),
        ModelRefusalMiddleware(),
    ],
)
```

还有一个细节是文档里提到的：ModelRetryMiddleware 不会重试拒答。也就是说，拒答这类问题必须靠降级或者业务层捕获来处理，重试没有意义。

## 四、如果想让主模型 “歇一会”：加一个简单的熔断

官方的中间件解决的是单次调用失败后怎么切换，但没有内置 “熔断” 的概念。如果主模型正在持续故障，每个请求都先尝试它、等一次超时，再切备用，整体延迟会被拖得很高。

我在自定义节点里做过一个很轻的实现，逻辑就是记录最近一次失败时间，冷却期内直接走备用：

```python
import time

_state = {"down_until": 0.0}
COOLDOWN = 60  # 秒

def call_model(messages):
    now = time.time()

    if now >= _state["down_until"]:
        try:
            return primary.invoke(messages)
        except Exception:
            _state["down_until"] = now + COOLDOWN
            # 当前请求继续走备用，不让这次失败影响用户

    return backup.invoke(messages)
```

这段逻辑和传统服务里的熔断是一个思路：失败一次后打开冷却窗口，窗口内直接走备用，窗口结束后再试一次主模型。生产里可以把状态放 Redis，多实例共享，冷却窗口和失败阈值都按实际流量来调。

## 五、设计降级链时的几个考虑

### 1. 备用模型要能力对齐

降级不是随便找个更便宜的模型顶上。至少确认这几件事能不能对上：

- 是否需要工具调用（function calling）；
- 是否需要结构化输出，比如 JSON Schema 约束；
- 上下文长度够不够当前对话；
- 多模态输入是否支持。

之前文章里提过 create_agent 里带工具调用的场景，如果备用模型不支持工具调用，切过去之后流程会直接卡住。所以降级链最好是 “同等级模型优先”，再往下降级到轻量模型时，要配合降能力后的兜底逻辑。

### 2. 降级链别太长

主模型加两到三个备用已经够用。链太长会导致故障时排队等一串超时，用户等得比收到报错还难受。超过这个数量，不如直接走兜底回复或者转人工。

### 3. 把 “切了模型” 这件事记下来

线上最少要有两个观测点：

- 每次请求实际用了哪个模型、哪一次触发了降级；
- 一段时间内降级比例的变化。

在 LangSmith 的 trace 里能看到每次模型调用的模型名，方便核对；同时可以在日志里补一条降级记录。如果某天降级比例突然升高，大概率是主模型侧出了问题，而不是业务逻辑出错。

### 4. 兜底话术提前写好

所有模型都不可用时，不要直接把异常抛给用户。提前准备一个明确的兜底回复，比如 “当前咨询量较大，已为您转接人工处理”，同时标记会话需要人工跟进。和前面文章里讲工具降级的逻辑是一致的：能力可以打折，服务不能断。

## 结尾

多模型降级本身没有太多新东西，传统服务里 “主备切换、熔断、兜底” 那套思路，被封装成了 with_fallbacks 和 ModelFallbackMiddleware 两个入口。

实际落地时，比较省事的做法是：普通链和自定义节点用 with_fallbacks，create_agent 场景直接用内置中间件；重试、降级、兜底分三层来做，再把选择备用模型的条件和能力对齐关系梳理清楚，基本就能覆盖线上常见故障。

下一篇继续生产落地，聊聊流式输出与中断处理：流式返回怎么接、用户中途取消怎么收尾、异常时已经输出的内容怎么处理，这些都是上线之后很实际的问题。

我会持续分享 AI 转型相关学习内容，如果感兴趣，可以点赞 + 关注我。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484793&idx=1&sn=5af51a89d5c4d69b7c15b1eeff12cfc6&chksm=f0cbba4ac7bc335c2f11940fa3e571468075ef8a0de4827a1899e4c879d703c862ddda5f052d
