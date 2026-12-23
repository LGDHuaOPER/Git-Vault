---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484271&idx=1&sn=16b48c88003bb84400229f8bae15914a&chksm=f0cbbc5cc7bc354a167906b28a9ad8fb5503ff0516beaa2ff64f6db0caddb8faf36a527ddf28"
title: "LangChain 实战 02｜从单轮到多轮，再加工具调用，写出我的第一个 Agent｜AI 全栈转型 Agent 专栏"
account: "AI全栈拾光"
published_at: "2026-11-26 09:06:00"
saved_at: "2026-12-16 09:08:42"
sync_id: "art_51ca394ab05a423eb02b294e00b0df58"
parse_status: "ok"
---

# LangChain 实战 02｜从单轮到多轮，再加工具调用，写出我的第一个 Agent｜AI 全栈转型 Agent 专栏

AI 全栈转型·[Agent专栏开篇规划](https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg==&mid=2247484084&idx=1&sn=455cfb515fb2bc4079bce0817cf0a47a&scene=21#wechat_redirect)·框架篇｜上篇咱们用 LangChain 从零搭了一套最简 RAG 问答系统，把 Dify 知识库背后的代码逻辑彻底打通了。你如果跟着跑完，就会明白“上传文档→分段→建索引”背后到底在干什么，再回去调可视化参数心里有底多了。

> 上篇内容链接：LangChain 搭建 RAG 问答系统
> AI全栈拾光 公众号：AI全栈拾光 [LangChain 实战 01｜搭一套最简 RAG 问答系统，看懂 Dify 背后的代码逻辑 | AI 全栈转型笔记](https://mp.weixin.qq.com/s/sq02_kbYDXZCbxfwnDmsNA)

但单轮问答还是不够用。真实场景里用户都是多轮聊天的，问完一个问题接着问下一个，总不能每次都让用户把前因后果再说一遍；而且光有知识库还不够，很多时候需要调用外部接口、执行具体操作——这就轮到记忆和工具出场了。

今天咱们就分两步升级：先给 RAG 加上短期记忆，变成真正的多轮对话机器人；再加上工具调用，写出你的第一个可执行动作的 Agent。全程还是最简代码，重点是理解每一块对应什么能力，以及可视化平台里的功能到底是怎么实现的。

![](附件资源/LangChain%20实战%2002｜从单轮到多轮，再加工具调用，写出我的第一个%20Agent｜AI%20全栈转型%20Agent%20专栏/img_1.png)

## 一、第一步：给问答加上记忆，搞定多轮对话

### 先想明白：为什么会“失忆”？

咱们上一篇写的基础 RAG 链，是无状态的——每一次调用都是独立请求，不带任何历史信息。用户先问“A商品支持退换吗”，再接着问“那它的时效是多少天”，模型根本不知道“它”指的是什么，答非所问。

这就是最常见的对话失忆问题。对应到 Dify 里，就是「上下文轮数设置」这个开关，本质上都是在维护对话历史，把之前的消息一起传给大模型。

用咱们传统开发的视角看：记忆模块就相当于会话 Session，帮你把用户的历史对话存下来，每次请求自动带上，不用自己手动拼来拼去。

### 两种最常用的记忆方式

LangChain 里的记忆组件有很多种，不用全学，我自己用下来最实用的是两种：

- 完整缓存记忆 ：所有对话原封不动全存下来，适合短对话、简单场景；
- 滑动窗口记忆 ：只保留最近 N 轮对话，长对话也不会撑爆上下文，生产环境最常用。

我更推荐入门直接从滑动窗口开始，避免聊嗨了上下文溢出报错。

### 最简代码：给 RAG 加上滑动窗口记忆

咱们在上一篇 RAG 代码的基础上改，只需要加几步：

```python
from langchain.memory import ConversationBufferWindowMemory
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder

# 1. 初始化记忆：只保留最近5轮对话
memory = ConversationBufferWindowMemory(
    k=5,
    return_messages=True,
    memory_key="chat_history"
)

# 2. 提示词模板里加上历史对话占位符
prompt = ChatPromptTemplate.from_messages([
    ("system", "你是电商客服助手，严格根据参考内容回答，不知道就说无法解答。\n参考内容：{context}"),
    MessagesPlaceholder(variable_name="chat_history"),  # 历史对话会插到这里
    ("human", "{question}")
])
```

接下来把记忆和链结合起来，用 RunnableWithMessageHistory 包装一下，就能自动维护对话历史了：

```python
from langchain_core.runnables.history import RunnableWithMessageHistory

# 包装后的链，自动带上历史对话
conversational_rag_chain = RunnableWithMessageHistory(
    rag_chain,  # 咱们上一篇写好的RAG链
    lambda session_id: memory,  # 按会话ID区分不同用户
    input_messages_key="question",
    history_messages_key="chat_history"
)
```

测试一下多轮对话：

```bash
# 第一轮
answer1 = conversational_rag_chain.invoke(
    {
        "question": "A商品支持7天无理由退换吗"
    },
    config={
        "configurable": {
            "session_id": "user_001"
        }
    }
)
print(answer1)

# 第二轮，不用重复说商品名，模型能记住上下文
answer2 = conversational_rag_chain.invoke(
    {
        "question": "那它的退换货时效是多少天"
    },
    config={
        "configurable": {
            "session_id": "user_001"
        }
    }
)
print(answer2)
```

### 我踩的坑

一开始我图省事用了完整缓存记忆，想着记的越多越好，结果聊十几轮之后上下文直接爆了，而且前面的闲聊、废话会稀释关键信息，回答反而变差。

真实项目里基本都是滑动窗口 + 重要信息置顶，和咱们之前讲的记忆体系完全对应：不重要的对话该丢就丢，核心规则、用户画像钉在系统提示里。

> 引用咱们之前讲的记忆体系：上下文窗口有限，记不住咋办？
> AI全栈拾光 公众号：AI全栈拾光 [搞懂 Agent 记忆体系：让你的 Agent 真正“记得住”用户](https://mp.weixin.qq.com/s/zd8_Hrhp9JkKKWxWsWKxzA)

## 二、第二步：加上工具调用，写出第一个 Agent

### 先分清：RAG 和工具有什么区别？

很多人刚接触会混淆：都是给模型补充信息，RAG 和工具调用不一样吗？本质区别很大：

- RAG 是只读的 ：从知识库查资料，用来回答问题，不会改变外部状态；
- 工具是可执行的 ：可以调用接口、查数据库、执行命令、发消息，是真正能“做事”的能力。

对应到 Dify 里，就是「自定义 API 工具」「内置工具」那些功能，底层都是大模型的函数调用能力，LangChain 把它封装成了标准的 Tool 组件。

### 自定义一个工具特别简单

LangChain 里写工具只需要加个装饰器，普通函数直接就能变成模型可调用的工具。咱们模拟一个电商订单查询工具：

```python
from langchain_core.tools import tool

@tool
def query_order(order_id: str) -> str:
    """
    查询订单状态和物流信息，需要传入订单号
    只有用户提供了订单号的时候才能调用
    """
    # 真实项目里这里是调数据库/接口
    mock_data = {
        "ORD123": "订单已发货，顺丰快递，预计明天送达",
        "ORD456": "订单已签收，售后有效期至本月底"
    }
    return mock_data.get(order_id, "未找到该订单，请核对订单号")

  tools = [query_order]
```

重点提醒：工具的描述和参数说明一定要写清楚。模型就是看着这段文字判断“什么时候该调用、传什么参数”，描述越模糊，乱调用的概率越高。

### 搭出最简 Agent：让模型自己决定要不要调用工具

LangChain 1.0 之后推荐用 create_tool_calling_agent 来构建，

搭配 AgentExecutor 执行，写法非常统一。

```python
from langchain_openai import ChatOpenAI
from langchain.agents import create_tool_calling_agent, AgentExecutor
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder

# 1. 初始化模型
llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

# 2. Agent专用提示词模板，固定三个占位符
prompt = ChatPromptTemplate.from_messages([
    ("system", "你是电商客服助手，查询订单必须调用query_order工具，不要编造信息。"),
    MessagesPlaceholder(variable_name="chat_history"),
    ("human", "{input}"),
    MessagesPlaceholder(variable_name="agent_scratchpad")  # 工具调用过程会存在这里
])

# 3. 创建Agent和执行器
agent = create_tool_calling_agent(llm, tools, prompt)
agent_executor = AgentExecutor(
    agent=agent,
    tools=tools,
    verbose=True,  # 打开日志，能看到每一步调用过程
    max_iterations=5  # 防止死循环，最多执行5步
)
```

跑起来试试：

```bash
result = agent_executor.invoke({
    "input": "帮我查一下ORD123这个订单现在什么状态",
    "chat_history": []
})
print(result["output"])
```

打开 verbose 日志的话，你能清楚看到完整的执行循环：

- 模型收到问题，判断需要调用订单查询工具；
- 解析出参数 order_id=ORD123，执行工具；
- 工具返回结果，回填到对话里；
- 模型根据工具结果，生成最终回答。

这就是 Agent 的核心执行循环，和 Dify 里 Agent 节点的运行逻辑一模一样。你在可视化平台里点一下“添加工具”，背后做的就是这件事。

![](附件资源/LangChain%20实战%2002｜从单轮到多轮，再加工具调用，写出我的第一个%20Agent｜AI%20全栈转型%20Agent%20专栏/img_2.png)

## 三、可能踩的3个新手坑

### 1. 工具描述乱写，模型乱调用

这是最高发的问题。很多人写工具只写个名字，不写清楚适用场景、入参要求，模型要么该调用的时候不调用，要么不该调用的时候瞎调。

经验：工具描述就是给模型看的说明书，越清晰越好，甚至可以写上“什么时候不要用”。

### 2. 一下加十几个工具

刚上手容易贪多，把各种工具全加上，结果 Agent 频繁选错工具，效果一塌糊涂。

建议：先加 1-2 个工具跑通流程，确认调用稳定了再逐个加。工具越多，模型决策的出错概率越高，这是必然的。

### 3. 记忆 + 工具一起上，上下文膨胀很快

历史对话 + 工具返回结果，几轮下来上下文就会变得很长，既费钱又容易出错。

一定要控制记忆轮数，工具返回的长内容可以做摘要再塞回去，不要原封不动全堆进去。

## 四、转型感悟：本质还是那套工程逻辑

从单条 RAG 链，到加记忆，再加工具，一路写下来我最大的感受是：这和咱们传统开发的演进路径完全一样。

- 基础 RAG 链 = 无状态接口，一次请求一次响应；
- 加上记忆 = 带 Session 的会话服务，能识别用户上下文；
- 加上工具 = 集成外部接口，具备执行业务动作的能力；
- Agent = 多了一层智能路由，由大模型判断下一步走哪个分支、调用哪个接口。

变的是“分支判断由谁来做”，不变的是模块化、分层、异常控制这些工程思想。

很多人觉得 Agent 很玄乎，其实拆到底层，就是“大模型决策 + 循环执行 + 工具扩展”这么一套逻辑。可视化平台把它封装成了拖拽节点，代码里就是几个组件拼起来，本质完全相通。

## 结尾

到这里，我们已经从单条 RAG 链，升级到了带记忆、带工具的最简 Agent。

但你跑多了就会发现，这种默认 Agent 还是偏黑盒：执行步骤不可控、容易死循环、不好加人工介入、状态没法持久化——用来做 Demo 没问题，要上生产还是差点意思。

虽然很多老教程还在教 Chain 和 AgentExecutor，但 1.0 之后这些已经是历史包袱。所以我也只用了两篇文章来写 1.0 之前的 LangChain，目的是通过 “Chain” 更好地理解 Agent 的底层逻辑。

现在，“ `create_agent`  + LangGraph 运行时”才是 2026 年唯一值得投入的主线。

所以下一篇，咱们就正式进入 LangGraph，用图结构来定义 Agent 流程，把每一步都变得可控、可观测、可中断，真正向生产级 Agent 靠拢。

我会持续分享 AI 转型相关学习内容，如果感兴趣，可以点赞 + 关注我。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484271&idx=1&sn=16b48c88003bb84400229f8bae15914a&chksm=f0cbbc5cc7bc354a167906b28a9ad8fb5503ff0516beaa2ff64f6db0caddb8faf36a527ddf28
