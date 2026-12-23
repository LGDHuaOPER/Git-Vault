---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484591&idx=1&sn=f35c2095a6b68f1bc2b26e1c265c8385&chksm=f0cbbb9cc7bc328a93123cba4df7456f6365f11d4cb2a172f48fc6e647f02b18e5829ca58854"
title: "LangChain 实战 12｜将 LangGraph 已有 Agent 接入 A2A 标准：让我们的 Agent 能和外部系统无缝对话"
account: "AI全栈拾光"
published_at: "2026-12-12 09:06:00"
saved_at: "2026-12-17 17:00:35"
sync_id: "art_ad3b2feb2249490d9e4b78b72a75ad7b"
parse_status: "ok"
---

# LangChain 实战 12｜将 LangGraph 已有 Agent 接入 A2A 标准：让我们的 Agent 能和外部系统无缝对话

AI全栈转型·多 Agent 协作深化篇·LangGraph 实现 A2A 标准协议

上回咱们把多 Agent 团队升级成了并行执行，内部主管带专员的协作已经很顺畅了。但走到真实企业落地你很快会遇到新问题：要对接其他部门的 Agent、其他厂商的智能服务，每家的接口格式、调用方式都不一样，对接一个就要重写一遍适配代码，成本特别高。

这件事咱们做传统开发的太熟悉了：早年不同系统之间对接，各有各的私有协议，联调成本极高，直到 REST/OpenAPI 这类标准普及，才真正做到了一次开发、处处对接。

Agent 世界也正在经历同样的过程，而这个通用标准，就是咱们之前聊过的 A2A（Agent-to-Agent）协议。

> A2A 协议基础篇回看链接：
> AI全栈拾光 公众号：AI全栈拾光 [A2A协议实战：让Agent和Agent直接对话](https://mp.weixin.qq.com/s/wp3WFcuTMWr3IdF4WVJ42A)

今天就落到实地上：怎么给咱们现有的 LangGraph 客服 Agent，套上一层标准 A2A 接口，既能对外提供标准化服务，也能调用任意符合 A2A 标准的外部 Agent。思路和咱们给内部服务做 API 网关一模一样，老经验直接就能复用。

![](附件资源/LangChain%20实战%2012｜将%20LangGraph%20已有%20Agent%20接入%20A2A%20标准：让我们的%20Agent%20能和外部系统无缝对话/img_1.png)

## 一、先讲透本质：A2A 到底是什么？

用咱们最熟悉的传统开发视角翻译一句话：

A2A 就是 Agent 世界的通用 API 协议标准。

以前两个 Agent 要对接，得互相商量传参格式、怎么发任务、怎么拿结果，每家一套玩法；有了 A2A 之后，只要都符合这套标准，不用额外定制，直接就能互相发现、互相委派任务、互相返回结果。

它解决的核心问题，和当年的 Web Service、REST 标准一模一样：把点对点的碎片化对接，变成统一标准的网络化协作。

### 核心就三件事

再复杂的协议，拆到底层都是三个能力，和咱们调用普通接口的逻辑完全对应：

- 能力发现 ：先问问对方 “你能干什么”，拿到它的技能清单，对应咱们接口文档里的接口列表；
- 任务委派 ：把任务和参数发给对方，让它去执行，对应咱们调用接口传参；
- 结果同步 ：拿执行状态和最终结果，对应咱们的接口返回值。

Agent 之间所有的协作，本质都是围绕这三步展开的。标准统一了，不同厂商、不同框架写的 Agent，就能像微服务之间调用一样顺畅。

## 二、整体思路：加一层适配层，内部逻辑全不动

很多人一听到接标准协议就头大，觉得要把现有代码重写一遍。其实根本不用。

咱们做传统开发有个经典思路：对外标准接口，对内业务逻辑，中间加一层适配层做转换。这个思路放到 A2A 接入里依然成立。

### 架构设计非常清晰

- 内层 ：咱们已经写好的主管+专员多 Agent 系统，业务逻辑完全不动；
- 中间层 ：A2A 适配层，负责把标准 A2A 消息，转成咱们内部的 State 状态；再把内部执行结果，转成标准 A2A 格式返回；
- 外层 ：标准 A2A 服务端点，对外提供能力查询、任务创建、结果查询接口。

说白了就是给咱们的 Agent 套了一层 “标准 API 外壳”。内部业务怎么跑还是怎么跑，外面看过去，就是一个符合行业标准的 A2A 服务。

这和咱们给内部业务服务加一层 REST API 网关，是完全一样的设计思想。

![](附件资源/LangChain%20实战%2012｜将%20LangGraph%20已有%20Agent%20接入%20A2A%20标准：让我们的%20Agent%20能和外部系统无缝对话/img_2.png)

## 三、实战落地：给客服 Agent 加上 A2A 能力

下面咱们就在之前的电商客服 Agent 基础上，一步步加上 A2A 能力。重点是理解适配层的思想，不用死记 SDK 语法。

### 第 1 步：环境准备

目前主流的接入方式是用官方 SDK，也可以自己按协议规范实现，我们用 Python 生态的常用方式演示：

```nginx
pip install langchain langgraph a2a
```

核心依赖还是咱们原有的 LangGraph，只多了一个 A2A 协议层的包，原有业务代码零侵入。

### 第 2 步：先定义对外暴露的能力清单

第一步要告诉外部：我这个 Agent 能干什么。对应咱们写接口文档，把能提供的服务列出来。

```python
from a2a import AgentService, Skill

# 定义对外暴露的技能
skills = [
    Skill(
        name="pre_sale_consult",
        description="售前商品咨询，解答商品参数、价格活动、物流时效问题"
    ),
    Skill(
        name="after_sale_consult",
        description="售后政策咨询，解答退换货、发票、售后规则问题"
    ),
    Skill(
        name="order_query",
        description="订单物流查询，传入订单号返回订单状态和物流信息"
    )
]
```

这一步非常关键：对外只暴露能力，不暴露内部实现。外部不用知道你是单 Agent 还是多 Agent、用什么框架，只要知道你能提供这三项服务就行。

### 第 3 步：写适配层：标准请求 → 内部状态

这是最核心的一层：外部发过来的 A2A 标准任务，转换成咱们内部 Agent 的 State 状态。

```python
def a2a_request_to_state(task_input: dict) -> dict:
    """把A2A标准请求，转成内部Agent状态"""
    user_question = task_input.get("content", "")
    skill = task_input.get("skill", "pre_sale_consult")

    # 组装成内部熟悉的状态格式
    return {
        "user_question": user_question,
        "messages": [],
        "assigned_agents": [],
        "completed_agents": [],
        "pre_sale_result": "",
        "after_sale_result": "",
        "order_result": "",
        "final_answer": ""
    }
```

就这么简单：外部传参 → 内部状态，做一次格式转换。内部的 Agent 逻辑完全不用改，该怎么跑还怎么跑。

### 第 4 步：结果转换：内部输出 → 标准返回

内部 Agent 执行完，把最终结果再转成 A2A 标准格式返回：

```python
def state_to_a2a_response(state: dict) -> dict:
    """把内部执行结果，转成A2A标准响应"""
    return {
        "status": "completed",
        "result": state["final_answer"],
        "meta": {
            "assigned_agents": state["assigned_agents"],
            "completed_agents": state["completed_agents"]
        }
    }
```

### 第 5 步：包装成标准 A2A 服务

最后把适配层和咱们的 Agent 图拼在一起，对外提供服务：

```ruby
class CustomerServiceA2A(AgentService):
    def __init__(self, agent_app):
        super().__init__(skills=skills)
        self.agent_app = agent_app

    def execute_task(self, task_input: dict):
        # 1. 标准请求转内部状态
        state = a2a_request_to_state(task_input)
        # 2. 调用原有Agent执行，内部逻辑完全不动
        result = self.agent_app.invoke(state)
        # 3. 内部结果转标准响应
        return state_to_a2a_response(result)

# 启动服务
service = CustomerServiceA2A(app)
# 可以一键启动成HTTP服务，供外部调用
service.serve(host="0.0.0.0", port=8000)
```

到这里，咱们原本的多 Agent 客服系统，就变成了一个符合 A2A 标准的服务。其他系统、其他厂商的 Agent，只要也支持 A2A 协议，不用定制开发，直接就能调用咱们的客服能力。

![](附件资源/LangChain%20实战%2012｜将%20LangGraph%20已有%20Agent%20接入%20A2A%20标准：让我们的%20Agent%20能和外部系统无缝对话/img_3.png)

## 四、进阶：调用外部 A2A Agent

不光能对外提供服务，咱们也可以调用任意符合 A2A 标准的外部 Agent。

比如咱们的订单专员，以前是自己查本地模拟数据，现在可以改成调用外部专业的物流查询 A2A 服务，逻辑和咱们调用第三方 API 一模一样。

```python
from a2a import AgentClient

# 连接外部A2A服务
logistics_agent = AgentClient(base_url="https://外部物流Agent地址/a2a")

# 先查对方有什么能力
skills = logistics_agent.list_skills()

# 调用指定技能
result = logistics_agent.execute_task(
    skill="logistics_query",
    input={"order_id": "ORD123"}
)

print(result.result)
```

用法和咱们平时调用第三方 REST API 几乎没有区别：先看接口文档，再传参调用，再拿结果。

只是以前调的是普通接口，现在调的是另一个 Agent。底层的协议、格式、状态管理，A2A 标准都帮我们封装好了。

## 五、注意点，都是传统开发老经验

### 1. 鉴权不能少

对外提供 A2A 服务，不能谁都能调。一定要加 API Key、令牌校验，和咱们接口鉴权是一个道理。关键能力、敏感操作，还要做细粒度权限控制。

### 2. 超时 + 重试 + 降级三件套

跨系统调用一定会遇到超时、失败、对方服务不可用的情况。

该加重试加重试，该加降级加降级，极端情况直接走本地兜底逻辑，和咱们做微服务治理的思路完全一致。不能因为外部 Agent 挂了，咱们自己的服务也跟着崩。

### 3. 入参一定要校验

外部传过来的内容不能全信，必须做参数校验、格式校验、安全过滤。

就像咱们后端接口不能相信前端传参一样，A2A 请求也不能直接扔进 Agent 里，先洗一遍数据再说，避免提示词注入、越权调用这类风险。

### 4. 别为了标准改业务

不要为了适配 A2A 协议，去改动内部的业务逻辑。

永远是适配层去迁就协议，不是业务逻辑去迁就协议。内部该怎么写就怎么写，所有格式转换、协议兼容都放在适配层处理。这是做系统对接最基本的原则。

## 转型感悟

整套接完我最大的感受就是：又是一次老思想的新应用。

协议标准化、适配层、接口鉴权、超时降级、参数校验……这些咱们做了十几年传统开发、系统对接天天在用的东西，换了个 Agent 的壳，依然是落地的核心原则。

很多人觉得 A2A 是很新、很玄的概念，其实剥开外壳看本质，它就是 Agent 时代的接口标准。就像当年 REST 统一了 Web 服务，A2A 要做的，就是统一智能体之间的协作语言。

咱们不用死背协议细节，理解 “标准解耦、适配层转换 ”这八个字，就抓住了核心。

## 结尾

到这里，多 Agent 协作深化篇就告一段落了。

从平级路由到层级主管，从串行派发到并行执行，再到今天的标准化对外协议，我们的 Agent 团队已经从内部协作顺畅，升级到了可以跨系统、跨厂商标准化互通。

但能跑起来不代表能跑稳。接下来我们正式进入工程化生产落地篇，先从所有线上系统的基本功讲起：异常处理三板斧——重试、降级、熔断。工具调用失败、模型超时、第三方服务不可用，怎么让系统稳如老狗，不出故障、不崩流程。

我会持续分享 AI 转型相关学习内容，如果感兴趣，可以点赞 + 关注我。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484591&idx=1&sn=f35c2095a6b68f1bc2b26e1c265c8385&chksm=f0cbbb9cc7bc328a93123cba4df7456f6365f11d4cb2a172f48fc6e647f02b18e5829ca58854
