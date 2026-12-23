---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484312&idx=1&sn=c89c7fe83ec8b41f67c9e28a9bb99a77&chksm=f0cbbcabc7bc35bd08e562957bfc2acc56eb8a6cbfa88f6f863fc869670ac954e976b4ba3915"
title: "LangChain 实战 03｜入门 LangGraph：把 Agent 从黑盒变可控流程，终于懂了 Dify 工作流的底层逻辑 | AI 全栈转型笔记"
account: "AI全栈拾光"
published_at: "2026-11-27 09:06:00"
saved_at: "2026-12-16 09:08:57"
sync_id: "art_0ad32f3cb3144a9dbca8fe1cbd151e95"
parse_status: "ok"
---

# LangChain 实战 03｜入门 LangGraph：把 Agent 从黑盒变可控流程，终于懂了 Dify 工作流的底层逻辑 | AI 全栈转型笔记

AI全栈转型·框架篇｜上回[LangChain 实战 02](https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg==&mid=2247484271&idx=1&sn=16b48c88003bb84400229f8bae15914a&scene=21#wechat_redirect)咱们写出了第一个带记忆、带工具的最简 Agent，跑通了“模型决策→调用工具→生成答案”的完整循环。但真用起来你大概率会发现问题：默认的 Agent 更像个黑盒，下一步怎么走全凭模型自己定，容易死循环、不好插自定义逻辑、出了问题难排查，想加个人工审核节点都费劲。

这段时间我把 LangGraph 啃了一遍，最大的感受就是：它把 Agent 的执行流程彻底交回了开发者手里。以前是黑盒跑，现在是你亲手画流程图，每一步走哪、怎么走、什么时候停，全由你自己定义。

今天咱们就从入门讲起：为什么需要 LangGraph、核心概念是什么、最简代码怎么写，以及它和咱们之前用的 Dify 工作流到底是什么对应关系。看完你会发现，本质上就是代码版的工作流引擎，咱们传统开发那套流程编排、状态机的思想，完完整整能用得上。

## 一、为什么我们需要 LangGraph？旧版 Agent 的 3 个痛点

最开始我也觉得：Agent 能跑不就行了，干嘛还要再学个图框架？真到想往生产落地的时候，才发现旧版 Agent 的问题一个比一个致命。

### 1. 黑盒执行，排障全靠猜

旧版 AgentExecutor 你把工具和模型扔进去，它就自己跑起来了。你只知道输入和输出，中间到底走了几步、为什么调用了不该调用的工具、哪一步出的错，不打详细日志根本看不清。

就像你接了个第三方黑盒接口，报错只返回“失败”，连个错误码都没有，排查起来特别难受。

### 2. 流程不可控，容易死循环

模型有时候会陷入“调用工具→结果不对→再调用同一个工具”的死循环，你想加个最大次数限制、想在中间插一步数据清洗、想加个异常兜底，都不太好插手。

业务里最怕的就是不可控，尤其是企业场景，你必须知道每一步在干什么、出了异常怎么走兜底。

### 3. 状态不落地，没法做人工介入

旧版 Agent 默认状态都在内存里，程序一重启就全没了。想实现“关键步骤暂停，等人工确认后再继续”这种企业里特别常见的需求，实现起来非常别扭。

而真实业务里，比如售后审批、大额订单处理，不可能让 Agent 全自动跑完，必须有人工审核节点。

LangGraph 就是专门解决这些问题的：用有向图的方式，把 Agent 的每一步流程、每一次状态流转、每一个分支判断，全都明明白白定义出来。它不是让模型自由发挥，而是你画好轨道，模型在轨道里做决策。

## 二、核心概念拆解：其实就是代码版的工作流引擎

刚看官方文档的时候，一堆名词看着挺唬人，真正写了两个 Demo 就反应过来了：这和咱们以前接触的工作流引擎、状态机，本质上是一回事。对应到 Dify 里，就是咱们天天拖的那个工作流画布。

### 1. State（状态）：全程共享的全局上下文

这是最核心的概念。图里所有节点共享一份状态数据，每个节点处理完都可以更新状态，后面的节点能读到最新的值。

- 存什么：用户问题、对话历史、工具调用结果、中间变量、最终答案；
- 类比：就相当于工作流里的全局变量，或者咱们后端接口里的请求上下文，整个链路都能读写。

### 2. Node（节点）：每个步骤的处理逻辑

节点就是一个个执行步骤，你想让 Agent 做几件事，就定义几个节点。

常见的节点比如：

- 模型决策节点：判断要不要调用工具、调用哪个；
- 工具执行节点：真正跑工具函数，拿到结果；
- 答案生成节点：整理信息，输出最终回答；
- 人工审核节点：暂停流程，等人确认。
- 类比：就是 Dify 画布上你拖的每一个方块，每个节点干一件事。

### 3. Edge（边）：节点之间的流转顺序

定义节点之间的先后顺序，从 A 节点执行完，自动走到 B 节点。对应工作流里的连线。

### 4. Conditional Edge（条件边）：根据状态走不同分支

这是实现复杂逻辑的关键。根据当前状态里的值，判断下一步该走哪个分支。

比如：模型判断需要调用工具，就走工具执行节点；不需要调用工具，就直接走答案输出节点。

- 类比：就是 Dify 里的条件分支节点，if/else 逻辑。

### 5. END 终止点：流程什么时候结束

必须明确终止条件，走到 END 节点流程就停了，不会无限循环下去。这就从根上解决了旧版 Agent 容易死循环的问题。

![](附件资源/LangChain%20实战%2003｜入门%20LangGraph：把%20Agent%20从黑盒变可控流程，终于懂了%20Dify%20工作流的底层逻辑%20AI%20全栈转型笔记/img_1.png)

## 三、最简实战：用 LangGraph 重写工具调用 Agent

光说概念太干，咱们直接写代码，把上一篇的订单查询 Agent，用 LangGraph 重写一遍。对比着看，一下就能理解区别在哪。

### 第1步：先定义状态

所有节点共享的数据结构，咱们先把需要的字段列出来。

```python
from typing import Annotated, Sequence, TypedDict
from langchain_core.messages import BaseMessage
from langgraph.graph.message import add_messages

# 定义图的状态
class AgentState(TypedDict):
    messages: Annotated[Sequence[BaseMessage], add_messages] # 对话历史
```

add_messages 是 LangGraph 提供的消息追加方法，新消息会自动追加到历史里，不用自己手动拼。

### 第2步：定义两个核心节点

咱们这个最简 Agent 只需要两个节点：一个让模型决策要不要调用工具，一个真正执行工具。

```python
from langchain_openai import ChatOpenAI
from langgraph.prebuilt import ToolNode

# 1. 准备工具和模型
tools = [query_order] # 沿用咱们上一篇写的订单查询工具
llm = ChatOpenAI(model="gpt-4o-mini", temperature=0).bind_tools(tools)

# 2. 模型决策节点：判断下一步做什么
def agent_node(state: AgentState):
    messages = state["messages"]
    response = llm.invoke(messages)
    return {"messages": [response]} # 更新状态，追加模型回复

# 3. 工具执行节点：调用工具
tool_node = ToolNode(tools)
```

### 第3步：定义条件分支：判断该走哪条路

模型回复之后，判断它是不是想调用工具。是，就走工具节点；不是，就直接结束。

```python
from langgraph.graph import END

def should_continue(state: AgentState):
    messages = state["messages"]
    last_message = messages[-1]
    # 如果模型说要调用工具，就继续走工具节点
    if last_message.tool_calls:
        return "tools"
    # 否则直接结束
    return END
```

### 第4步：拼出完整的图

把节点和边都加上，一张完整的 Agent 流程图就拼好了。

```python
from langgraph.graph import StateGraph

# 初始化图
workflow = StateGraph(AgentState)

# 添加两个节点
workflow.add_node("agent", agent_node)
workflow.add_node("tools", tool_node)

# 设置入口节点
workflow.set_entry_point("agent")

# 添加条件边：agent节点走完，判断下一步
workflow.add_conditional_edges(
    "agent",
    should_continue,
    {
        "tools": "tools",
        END: END
    }
)

# 工具执行完，回到agent节点，继续判断
workflow.add_edge("tools", "agent")

# 编译成可运行的图
app = workflow.compile()
```

### 第5步：运行起来

```bash
# 传入用户问题
result = app.invoke({
    "messages": [("user", "帮我查一下ORD123的订单状态")]
})

# 打印最终回答
print(result["messages"][-1].content)
```

运行之后你会看到完整的流转：入口 → agent节点决策 → 调用工具 → 回到agent → 生成答案 → 结束。

整个流程是咱们亲手定义的，每一步走哪、怎么走，全在掌控之中，再也不是黑盒了。

![](附件资源/LangChain%20实战%2003｜入门%20LangGraph：把%20Agent%20从黑盒变可控流程，终于懂了%20Dify%20工作流的底层逻辑%20AI%20全栈转型笔记/img_2.png)

## 四、对照 Dify 工作流：这下彻底打通了

写完这个最简 Demo 我最大的感受就是：这不就是代码版的 Dify 工作流嘛！以前在画布上拖节点、连线，现在换成写代码定义节点、加边，底层逻辑一模一样。

我给你对应一下，瞬间就通透了：

| LangGraph | Dify 工作流 |
| --- | --- |
| State 状态 | 流程变量 / 全局参数 |
| Node 节点 | 画布上的各类节点（LLM、工具、知识库） |
| Conditional Edge 条件边 | 条件分支节点 |
| 图编译运行 | 工作流发布执行 |
| 状态持久化 | 会话记录 / 流程中断恢复 |
| Human-in-the-loop | 人工审核节点 |

以前用 Dify 的时候，我只知道拖节点、连线就能跑，但总觉得“背后到底怎么传参、怎么流转”有点虚。写完 LangGraph 再回去看工作流，每一根线、每一个分支、每一个变量传递，心里都清清楚楚。调参数、排问题，思路完全不一样了。

![](附件资源/LangChain%20实战%2003｜入门%20LangGraph：把%20Agent%20从黑盒变可控流程，终于懂了%20Dify%20工作流的底层逻辑%20AI%20全栈转型笔记/img_3.png)

## 五、LangGraph 真正的价值：生产级 Agent 必备能力

如果只是复刻一个工具调用 Agent，好像也没什么惊艳的。它真正的厉害之处，是解决了旧版 Agent 没法落地生产的几个核心问题。

### 1. 流程完全可控，想加什么加什么

你可以在任意两个节点之间插入自定义逻辑：日志埋点、数据清洗、异常兜底、权限校验，想加什么加什么。

再也不用对着黑盒 Agent 发愁，想怎么改造就怎么改造，完全符合企业级系统的定制需求。

### 2. 状态持久化，对话断了能续上

搭配 MemorySaver 或者数据库持久化，流程执行到一半，关掉程序下次还能接着跑。

用户聊到一半退出了，第二天进来还能继续上次的话题，不用从头再说一遍。这在真实产品里是刚需。

### 3. 人工介入（Human-in-the-loop）

可以在指定节点暂停流程，等人工确认、审批、修改之后，再继续往下执行。

比如售后退款申请，Agent 先查订单信息，然后暂停等客服审核，审核通过再执行退款操作。这是企业落地必不可少的能力。

### 4. 多 Agent 协作，天生支持

你可以把每个角色的 Agent 做成一个节点，在一张图里协同工作。售前、售后、订单查询各司其职，由调度节点分发任务，和咱们之前在 Dify 里搭的多角色客服系统逻辑完全一致，只是用代码实现更灵活。

### 5. 可观测性拉满

配合 LangSmith，每一步节点的输入输出、状态变化、耗时、错误，全链路都能看到。出了问题一眼定位到哪个节点出的错，和咱们传统后端的全链路追踪是一个道理。

## 六、踩坑经验：新手别上来就搞复杂

### 1. 先跑通单循环，再慢慢加节点

我最开始上来就想搭多 Agent 大图，节点一堆、分支一堆，最后到处是bug，调了半天跑不通。

正确姿势是：先把 “agent决策→工具执行→回到agent” 这个最简循环跑通，确认没问题了，再逐个加节点、加分支。

### 2. 状态字段别乱加

状态里的字段够用就行，别什么都往里塞，到后面自己都记不住每个字段干嘛的。需要什么加什么，保持精简。

### 3. 一定要有明确的终止条件

哪怕是循环，也要设置最大迭代次数，防止极端情况下陷入死循环。生产环境里，可控永远比聪明重要。

### 4. 配合 LangSmith 调试

别光靠 print 打日志，接上 LangSmith 看每一步的状态流转、消息变化，排障效率高很多。这就和咱们前端调试用开发者工具、后端看链路追踪一个道理。

## 转型感悟

学完 LangGraph 我更深信一点：AI 应用开发，本质还是软件工程。

从 Dify 的可视化工作流，到 LangGraph 的代码级流程编排，底层全都是咱们做了十几年的东西：状态机、流程编排、分支判断、异常处理、人工节点。变的只是实现载体和调用的能力，核心的工程思想一点都没变。

咱们传统开发转型，根本不用从零开始。你以前会设计工作流、会写状态机、会做链路追踪，这些能力换一套 API 就能直接用在 Agent 开发上。这就是咱们的优势，也是很多纯算法背景的人欠缺的地方。

## 结尾

到这里，LangGraph 的入门概念和最简实战就讲完了。你现在应该已经能理解：为什么生产级 Agent 都往图编排方向走，以及它和咱们熟悉的可视化工作流是什么关系。

下一篇咱们直接上实战：用 LangGraph 复刻一套咱们之前在 Dify 里搭过的电商多角色客服系统，把售前、售后、订单查询三个角色做成独立节点，加上意图分类和人工兜底，真正写出一套可落地的多 Agent 流程。

我会持续分享传统开发转型 AI 全栈进阶学习内容，如果感兴趣，可以点赞收藏 + 关注我。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484312&idx=1&sn=c89c7fe83ec8b41f67c9e28a9bb99a77&chksm=f0cbbcabc7bc35bd08e562957bfc2acc56eb8a6cbfa88f6f863fc869670ac954e976b4ba3915
