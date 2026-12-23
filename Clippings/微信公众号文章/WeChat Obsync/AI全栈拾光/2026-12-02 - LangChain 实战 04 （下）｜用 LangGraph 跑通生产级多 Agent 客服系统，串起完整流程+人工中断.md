---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484371&idx=1&sn=cfdf73c4c74fe77034ce622c4600ac19&chksm=f0cbbce0c7bc35f6201eebc3230e97105adc2e52d44ee0439a737ea3f4b308bf2fe7c7feef63"
title: "LangChain 实战 04 （下）｜用 LangGraph 跑通生产级多 Agent 客服系统，串起完整流程+人工中断"
account: "AI全栈拾光"
published_at: "2026-12-02 09:06:00"
saved_at: "2026-12-16 09:13:42"
sync_id: "art_ad91beaaa2c447bc9bde7518917758b5"
parse_status: "ok"
---

# LangChain 实战 04 （下）｜用 LangGraph 跑通生产级多 Agent 客服系统，串起完整流程+人工中断

AI全栈转型笔记·框架篇

接上回，咱们已经把所有核心节点都实现完了，骨架和肉都有了。今天就做最后一步：把所有节点用边串起来，拼成完整的流程图，跑通整个流程；再加上人工中断能力，往生产级再迈一步。

最后我还会把 LangGraph 和 Dify 工作流的概念做个一一对应，两边的认知彻底打通，以后不管用哪个工具，都能清清楚楚的运用。

## 一、第三步：串起完整流程图

节点都准备好了，接下来就是拼积木：定义路由规则，加条件边，把节点按流程连起来。

### 先写路由函数：根据意图走不同分支

这个函数就是条件分支的判断逻辑，对应 Dify 里的条件分支节点。

```python
def route_by_intent(state: CustomerServiceState) -> str:
    """意图路由：根据分类结果分发到对应节点"""
    intent = state["intent"]
    route_map = {
        "pre_sale": "pre_sale_agent", # 售前 Agent
        "after_sale": "after_sale_agent", # 售后 Agent
        "order": "order_agent", # 订单 Agent
        "other": "human_transfer" # 转人工
    }
    return route_map.get(intent, "human_transfer")
```

### 再拼完整的状态图

```powershell
from langgraph.graph import StateGraph, END

# 初始化状态图
workflow = StateGraph(CustomerServiceState)

# 1. 注册所有节点
workflow.add_node("intent_classify", intent_classify_node)
workflow.add_node("pre_sale_agent", pre_sale_agent_node)
workflow.add_node("after_sale_agent", after_sale_agent_node)
workflow.add_node("order_agent", order_agent_node)
workflow.add_node("order_tools", tool_node)
workflow.add_node("human_transfer", human_transfer_node)

# 2. 设置入口节点
workflow.set_entry_point("intent_classify")

# 3. 意图分类后按条件路由
workflow.add_conditional_edges(
    "intent_classify",
    route_by_intent,
    {
        "pre_sale_agent": "pre_sale_agent",
        "after_sale_agent": "after_sale_agent",
        "order_agent": "order_agent",
        "human_transfer": "human_transfer"
    }
)

# 4. 订单Agent的工具调用小循环
workflow.add_conditional_edges(
    "order_agent",
    # 判断模型要不要调用工具
    lambda state: "order_tools" if state["messages"][-1].tool_calls else END,
    {
        "order_tools": "order_tools",
        END: END
    }
)

# 工具执行完，回到订单Agent继续判断
workflow.add_edge("order_tools", "order_agent")

# 5. 售前、售后、人工节点处理完直接结束
workflow.add_edge("pre_sale_agent", END)
workflow.add_edge("after_sale_agent", END)
workflow.add_edge("human_transfer", END)

# 6. 编译成可运行的应用
app = workflow.compile()
```

到这里，整套多角色客服系统就完全拼好了。咱们来测试几个场景：

```bash
# 测试售前问题
result = app.invoke({
    "user_question": "这款手机有几种颜色可选？",
    "messages": [("user", "这款手机有几种颜色可选？")]
})
print(result["final_answer"])

# 测试订单查询
result = app.invoke({
    "user_question": "帮我查下ORD123的物流到哪了",
    "messages": [("user", "帮我查下ORD123的物流到哪了")]
})
print(result["messages"][-1].content)
```

![](附件资源/LangChain%20实战%2004%20（下）｜用%20LangGraph%20跑通生产级多%20Agent%20客服系统，串起完整流程+人工中断/img_1.png)

## 二、进阶能力：加上人工中断

跑通基础流程只是第一步，真要落地到企业场景，还有个能力必不可少：关键步骤可以暂停，等人工确认后再继续。

比如涉及退款、修改订单、大额操作这类高危动作，不能让 Agent 自己说了算，必须有人审核。

LangGraph 里实现这个特别简单，靠检查点 + 中断机制就能搞定：

```python
from langgraph.checkpoint.memory import MemorySaver

# 配置内存检查点，支持状态持久化和中断恢复
memory = MemorySaver()

# 编译时指定：执行订单工具前先中断，等人工确认
app = workflow.compile(
    checkpointer=memory,
    interrupt_before=["order_tools"]
)
```

使用的时候分两步：

```makefile
config = {"configurable": {"thread_id": "conv_001"}}

# 第一次调用：走到工具执行前自动暂停
app.invoke({
    "user_question": "帮我退掉ORD123这个订单",
    "messages": [("user", "帮我退掉ORD123这个订单")]
}, config)

# 人工审核确认后，恢复执行
app.invoke(None, config)
```

这个能力看起来简单，价值却非常大。它让我们可以很轻松地实现「AI 提方案，人做决策」的模式，既提效又可控，是企业落地最常用的模式之一。

## 三、对照 Dify：将两边认知打通

写完这套代码我最大的感受就是：和 Dify 工作流简直是一一映射的关系。

| LangGraph | Dify 工作流 |
| --- | --- |
| State 状态对象 | 流程全局变量 |
| Node 节点 | 画布上的LLM节点、工具节点 |
| 条件边 Conditional Edge | 条件分支节点 |
| 中断 + 检查点 | 人工审核节点 |
| MemorySaver | 会话状态持久化 |
| 编译后的 app | 发布后的工作流应用 |

说白了，Dify 就是把这些逻辑封装成了可视化界面，让你不用写代码，拖拖拽拽就能搭出工作流；而 LangGraph 是代码级的实现，自由度更高，想怎么定制就怎么定制。

懂了底层代码逻辑，再回去用可视化平台，就不是“跟着感觉调配置”，而是“知道它背后在干什么，知道为什么这么配”。

## 四、踩坑经验总结

最后把这一路踩过的坑汇总一下：

- 状态字段别乱加 ，够用就行，字段越多维护成本越高；
- 分类提示词要写细 ，入口分类不准，后面全白搭，边界场景和容错一定要做；
- 循环必须有退出条件 ，工具调用循环一定要加最大次数限制，防止死循环；
- 节点保持单一职责 ，一个节点干一件事，好调试、好复用、好排错；
- 兜底机制不能少 ，任何时候都要留好转人工的出口，可控比聪明重要。

## 转型感悟

从 Dify 可视化拖拽，到 LangGraph 代码实现，一路走下来我越来越确信：

AI 应用开发不是全新的学科，它就是软件工程在新场景下的延伸。状态机、流程编排、单一职责、异常兜底、人工介入……这些咱们写了十几年业务系统天天在用的思想，换一套 API，换一个载体，依然还是核心竞争力。

很多人转型总焦虑自己不懂算法、不懂模型原理。但真实企业落地里，90% 的工作都不是搞算法，而是把系统做的稳定、可控、可维护。这些，恰恰是咱们传统开发者最擅长的事。

## 结尾

到这里，咱们用三篇内容，从零到一跑通了一套完整的多角色客服 Agent 系统。从骨架到节点，再到完整流程和进阶能力，LangGraph 的核心用法基本就覆盖全了。

接下来，我会带着大家一起继续把 Agent 的内功练扎实，聊聊经典 Agent 范式有哪些，如何用 LangGraph 节点化实现。

我会持续分享传统开发转型 AI 相关学习内容，如果感兴趣，可以点赞收藏 + 关注。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484371&idx=1&sn=cfdf73c4c74fe77034ce622c4600ac19&chksm=f0cbbce0c7bc35f6201eebc3230e97105adc2e52d44ee0439a737ea3f4b308bf2fe7c7feef63
