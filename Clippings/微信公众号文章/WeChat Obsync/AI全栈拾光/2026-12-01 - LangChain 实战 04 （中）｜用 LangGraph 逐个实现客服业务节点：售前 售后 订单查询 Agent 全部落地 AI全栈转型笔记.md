---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484362&idx=1&sn=c5df8c9ed5f3c85b5c914300c636cb54&chksm=f0cbbcf9c7bc35ef0fa4891440db80d507c521352d4630a029d8d233abb54b6d7be7aaa2287d"
title: "LangChain 实战 04 （中）｜用 LangGraph 逐个实现客服业务节点：售前/售后/订单查询 Agent 全部落地 | AI全栈转型笔记"
account: "AI全栈拾光"
published_at: "2026-12-01 09:06:00"
saved_at: "2026-12-16 09:13:23"
sync_id: "art_da94fec77c0147e8b0cffcf03a5de1d8"
parse_status: "ok"
---

# LangChain 实战 04 （中）｜用 LangGraph 逐个实现客服业务节点：售前/售后/订单查询 Agent 全部落地 | AI全栈转型笔记

AI全栈转型·框架篇

接上回[LangChain 实战 04（上）｜搭骨架搭起来](https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg==&mid=2247484349&idx=1&sn=97514df25727dde6cfae071ffd430a67&scene=21#wechat_redirect)，咱们已经把多角色客服系统的骨架搭好了：流程设计完了，状态定义好了，入口的意图分类节点也跑通了。

今天咱们就把各个业务角色的节点逐个实现，给骨架填上肉，让这套系统真正能处理业务问题。

四个业务节点，难度各有不同：售前、售后属于纯问答类，最简单；订单查询需要调用工具，稍微复杂一点；人工兜底是最后一道防线。咱们一个个来。

![](附件资源/LangChain%20实战%2004%20（中）｜用%20LangGraph%20逐个实现客服业务节点：售前%20售后%20订单查询%20Agent%20全部落地%20AI全栈转型笔记/img_1.png)

## 一、售前客服 Agent：纯问答类最基础

售前节点是最简单的一类，不需要调用外部工具，只需要根据设定的角色和规则回答问题就行。

真实项目里这里一般会接上知识库检索，咱们先把主体逻辑跑通，后面再加RAG也很方便。

```python
def pre_sale_agent_node(state: CustomerServiceState):
    """售前客服节点：解答商品、活动、物流相关问题"""
    prompt = ChatPromptTemplate.from_template("""
    你是电商平台售前客服专员，只负责解答商品、活动、物流相关问题。

    回答要求：
    1. 语气友好简洁，分点说明关键信息
    2. 不确定的内容不要编造，告知用户可咨询人工
    3. 遇到售后、退款、发票类问题，不要私自回答，引导用户转售后客服

    用户问题：{question}
    """)

    chain = prompt | llm
    result = chain.invoke({"question": state["user_question"]})

    return {
        "final_answer": result.content,
        "need_human": False
    }
```

### 设计要点

角色边界一定要写死。售前就只管售前的事，超出范围的一律引导转对应角色，不能什么都答。

这和咱们传统开发做微服务的思想是一样的：单一职责，边界清晰，各司其职。边界模糊了，后面各种串台、答非所问的问题就都来了。

## 二、售后客服 Agent：规则类场景要严谨

售后节点和售前结构差不多，只是角色定位和回答规则不一样。

售后场景的特点是规则性强、口径要求严，不能乱承诺，所以提示词里一定要把边界和禁忌写清楚。

```python
def after_sale_agent_node(state: CustomerServiceState):
    """售后客服节点：解答退换货、发票、售后政策问题"""
    prompt = ChatPromptTemplate.from_template("""
    你是电商平台售后客服专员，只负责退换货、发票、售后政策相关咨询。

    回答要求：
    1. 严格按照售后政策回答，不得私自承诺超出规则的内容
    2. 步骤类问题分点说明，清晰易懂
    3. 涉及商品咨询、活动优惠的问题，引导用户咨询售前客服

    用户问题：{question}
    """)

    chain = prompt | llm
    result = chain.invoke({"question": state["user_question"]})

    return {
        "final_answer": result.content,
        "need_human": False
    }
```

> 小技巧：
> 真实落地的时候，可以把具体的售后政策、退换货规则通过 RAG 检索注入进来，不用全写在提示词里。这里咱们先跑通主体逻辑，结构是一样的。

## 三、订单查询 Agent：带工具调用的节点，重点掌握

这个节点是今天的重点，它不是纯问答，需要调用外部订单查询工具，是一个带工具调用循环的小 Agent。

对应 Dify 里就是给 Agent 节点挂上自定义工具，底层逻辑是完全一致的。

### 第一步：先定义工具

还是用咱们之前写过的订单查询工具，模拟真实业务接口：

```python
from langchain_core.tools import tool
from langgraph.prebuilt import ToolNode

@tool
def query_order(order_id: str) -> str:
    """
    查询订单状态和物流信息
    只有用户提供了订单号的时候才能调用
    """
    mock_data = {
        "ORD123": "订单已发货，顺丰速运，预计明日送达",
        "ORD456": "订单已签收，售后有效期至本月底"
    }
    return mock_data.get(order_id, "未找到该订单，请用户核对订单号")

order_tools = [query_order]
tool_node = ToolNode(order_tools)  # LangGraph内置的工具执行节点
llm_with_tools = llm.bind_tools(order_tools)
```

### 第二步：实现订单 Agent 节点

```python
def order_agent_node(state: CustomerServiceState):
    """订单查询Agent节点：判断是否需要调用工具查询订单"""

    messages = state["messages"]
    response = llm_with_tools.invoke(messages)

    return {"messages": [response]}
```

你没看错，节点本身就这么简单。它只负责一件事：拿到当前对话，让模型判断要不要调用工具、调用哪个、传什么参数。

真正执行工具的是 ToolNode，这是 LangGraph 内置好的，不用自己写工具执行逻辑。后面我们会在图里把它俩连成一个小循环：模型决策→执行工具→回到模型→生成答案。

## 四、人工兜底节点：最后一道防线

最后是兜底节点，所有识别不了、处理不了的问题，都走到这里。

它是系统的安全垫，保证任何情况下用户都能得到一个明确的回复，而不是报错或者答非所问。

```python
def human_transfer_node(state: CustomerServiceState):
    """人工兜底节点：无法处理的问题转人工"""
    return {
        "final_answer": "很抱歉，这个问题我暂时无法解答，已为您转接人工客服，请稍候。",
        "need_human": True
    }
```

### 我的经验

别觉得兜底节点简单就不重视。真实线上环境里，各种各样的奇葩提问都有，兜底做得好不好，直接影响用户体验和系统稳定性。

宁可多转几次人工，也比模型瞎编、乱回答强。尤其是企业级场景，可控永远比 “看起来聪明” 重要。

## 结尾

到这里，四个核心业务节点就全部实现完了。售前、售后、订单查询、人工兜底，各司其职。

明天咱们就进入收尾阶段：用条件边把所有节点串成一张完整的图，编译运行，再加上人工中断、状态持久化这些生产级能力，一套完整可运行的多 Agent 系统就真正跑通了。

我会持续分享传统开发转型 AI 相关学习内容，如果感兴趣，可以点赞收藏 + 关注我。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484362&idx=1&sn=c5df8c9ed5f3c85b5c914300c636cb54&chksm=f0cbbcf9c7bc35ef0fa4891440db80d507c521352d4630a029d8d233abb54b6d7be7aaa2287d
