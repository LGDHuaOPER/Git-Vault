---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484349&idx=1&sn=97514df25727dde6cfae071ffd430a67&chksm=f0cbbc8ec7bc359814bc20d5786897c79f83afc51e02cbc3d36bd1df96e2756034a4fac4e904"
title: "LangChain 实战 04 （上）｜用 LangGraph 复刻多角色客服：先把流程骨架搭起来 | AI 全栈转型笔记"
account: "AI全栈拾光"
published_at: "2026-11-30 21:00:44"
saved_at: "2026-12-16 09:09:11"
sync_id: "art_632e034954b847fd9ee023b8bd1aae1b"
parse_status: "ok"
---

# LangChain 实战 04 （上）｜用 LangGraph 复刻多角色客服：先把流程骨架搭起来 | AI 全栈转型笔记

AI 全栈转型·框架篇

上回[LangChain 实战 03 | 入门 LangGraph](https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg==&mid=2247484312&idx=1&sn=c89c7fe83ec8b41f67c9e28a9bb99a77&scene=21#wechat_redirect)咱们把 LangGraph 的核心概念讲透了，节点、状态、边、条件分支，整套逻辑和咱们熟悉的工作流、状态机完全是一回事。但光懂概念不够，得拿真实场景练手才能真正吃透。

这次我选了咱们之前在 Dify 里搭过的「[电商多角色客服系统](https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg==&mid=2247484131&idx=1&sn=f9fb69ca657c49cbefa1949f1a806da4&scene=21#wechat_redirect)」来复刻。

为什么选它？一来这套业务逻辑大家都熟悉，不用再花时间理解业务；二来可以一边写代码，一边和之前的可视化操作对照着学，两边的认知一打通，以后不管是用平台快速出活，还是用代码做深度定制，都能得心应手。

咱们分三天更完，今天先搭骨架：搞清楚整体流程怎么设计、全局状态怎么定义、以及最核心的入口节点——意图分类怎么实现。

![](附件资源/LangChain%20实战%2004%20（上）｜用%20LangGraph%20复刻多角色客服：先把流程骨架搭起来%20AI%20全栈转型笔记/img_1.png)

## 一、先想清楚：为什么要费力气用代码复刻一遍？

最开始我也觉得，Dify 里拖拖拽拽十几分钟就能搞定的事，写代码要写半天，是不是多此一举？

真正做了几个项目之后才发现，这俩不是替代关系，而是互补的：

- 简单需求、快速验证、运营要维护的场景，用 Dify 效率最高，半天就能出原型；
- 深度定制、要和内部系统深度集成、要做极致性能优化的场景，就得落到代码层，可视化平台的自由度不够用。

咱们做 AI 全栈转型，最好的状态就是两手都硬：简单场景用平台提效，复杂场景能用代码搞定。而且懂了底层代码逻辑，再回去调平台参数，思路都不一样，不再是瞎试参数，而是知道每一项配置背后在干什么。

## 二、先设计流程：和 Dify 工作流一一对应

动手写代码之前，先把流程画清楚，这和咱们做需求先画流程图是一个道理。

### 角色分工（和 Dify 版本完全一致）

- 调度器 ：接收用户问题，判断分类，分发给对应角色
- 售前客服 Agent ：处理商品、活动、物流、规格类咨询
- 售后客服 Agent ：处理退换货、发票、投诉、售后政策类问题
- 订单查询 Agent ：调用订单工具，查询订单状态、物流信息
- 人工兜底 ：识别不了、Agent答不了的问题，统一转人工

### 完整流转步骤

- 用户输入问题
- 意图分类：判断问题属于哪一类
- 条件分支：根据分类结果，路由到对应角色
- 对应 Agent 处理问题，生成回答
- 无法处理的问题走人工兜底
- 返回最终结果，流程结束

你看，整个结构和 Dify 工作流画布上的节点连线一模一样。本质上就是一个带状态的业务流程，每个节点干一件事，处理完更新状态，再走下一个分支。

![](附件资源/LangChain%20实战%2004%20（上）｜用%20LangGraph%20复刻多角色客服：先把流程骨架搭起来%20AI%20全栈转型笔记/img_2.png)

## 三、第一步：定义全局状态 State

所有节点共享的数据都存在 State 里，这是整个图的核心。

我一开始：什么都往里塞，字段又多又乱，后面自己都记不住哪个字段是干嘛的。其实够用就行，别贪多，字段越清晰，后面排错就会越省心。

```python
from typing import Annotated, Sequence, TypedDict, Literal
from langchain_core.messages import BaseMessage
from langgraph.graph.message import add_messages

# 定义意图枚举，就四种分类
IntentType = Literal[”pre_sale”, ”after_sale”, ”order”, ”other”]

class CustomerServiceState(TypedDict):
    messages: Annotated[Sequence[BaseMessage], add_messages]
    # 对话历史，自动追加

    user_question: str
    # 用户原始问题

    intent: IntentType
    # 识别出的意图分类

    need_human: bool
    # 是否需要转人工

    final_answer: str
    # 最终返回给用户的答案
```

五个字段，各司其职：

- messages ：对话历史，所有节点都能读写，新消息会自动追加进去
- user_question ：用户原始提问，贯穿全流程
- intent ：意图分类结果，后面条件分支全靠它判断
- need_human ：转人工标记位
- final_answer ：最终要返回的答案

> 转型视角：
> 这就和咱们写后端接口时，先定义请求上下文对象是一个道理。字段设计得清晰合理，后面开发、排错、维护都省心。一开始贪多加一堆没用的字段，后面全是负担。

## 四、第二步：实现入口节点——意图分类

意图分类是整个系统的门卫，分错了，后面能力再强也白搭。

它的职责很单一：接收用户问题，输出分类结果。

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate

# 初始化基础模型，后面所有节点都可以复用
llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

def intent_classify_node(state: CustomerServiceState):
    """意图分类节点：判断用户问题属于哪一类"""
    prompt = ChatPromptTemplate.from_template("""
    你是电商客服意图分类器，请严格按照规则判断用户问题类别。

    可选分类：
    pre_sale - 售前咨询：商品、价格、活动、物流、规格
    after_sale - 售后问题：退换货、发票、售后政策、投诉
    order - 订单查询：订单状态、物流、订单信息
    other - 其他问题：闲聊、无关问题、无法分类
    要求：只输出类别英文单词，不要输出任何其他内容。

    用户问题：{question}
    """)

    chain = prompt | llm
    result = chain.invoke({"question": state["user_question"]})
    intent = result.content.strip()

    # 容错处理：识别失败统一归为其他，走人工兜底
    if intent not in ["pre_sale", "after_sale", "order", "other"]:
        intent = "other"

    return {"intent": intent}
```

### 容易踩的坑

一开始我写分类提示词比较随意，就列了四个类别，结果边界场景经常分错。后来加了明确的边界说明、又补了几个典型示例，一下就提高了准确率。

另外一定要加容错逻辑，不能完全相信模型的输出。万一它返回了奇怪的内容，流程不能崩，统一走兜底就好。

## 结尾

今天咱们把整体流程设计好了，全局状态定义完了，入口的意图分类节点也写完了，整个系统的骨架就搭起来了。

明天咱们继续填肉：逐个实现售前、售后、订单查询三个业务 Agent 节点，再加上人工兜底，让这套系统真正具备处理业务的能力。

我会持续分享传统开发转型 AI 相关学习内容，如果感兴趣，可以点赞收藏 + 关注我。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484349&idx=1&sn=97514df25727dde6cfae071ffd430a67&chksm=f0cbbc8ec7bc359814bc20d5786897c79f83afc51e02cbc3d36bd1df96e2756034a4fac4e904
