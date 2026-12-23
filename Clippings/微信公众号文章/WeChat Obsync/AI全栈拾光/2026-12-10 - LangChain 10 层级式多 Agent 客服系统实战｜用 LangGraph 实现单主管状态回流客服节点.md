---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484550&idx=1&sn=e5eaab18bb4a7cbdeec074816a85b9f1&chksm=f0cbbbb5c7bc32a3368f6f237fb7cff818510d314b0c94dcb1463040a7a9776da2434e551172"
title: "LangChain 10 层级式多 Agent 客服系统实战｜用 LangGraph 实现单主管状态回流客服节点"
account: "AI全栈拾光"
published_at: "2026-12-10 09:06:00"
saved_at: "2026-12-17 16:59:51"
sync_id: "art_3e5e1372ae0144eb87718d2bba0c428e"
parse_status: "ok"
---

# LangChain 10 层级式多 Agent 客服系统实战｜用 LangGraph 实现单主管状态回流客服节点

AI全栈转型·Agent 专栏·多 Agent 协作深化篇

上一篇我们拆解了层级式多 Agent 的架构思路，也给出了拆分版的实现。现实业务中，可能更希望用一个统一的主管节点完整承担「对接用户 + 调度专员 + 汇总回复」全部职责，更贴合真实团队里主管全程对接的运作模式，也对应统一的主管角色提示词。

这篇我们就按这个思路重写完整实战版：全程只有一个主管节点，通过状态流转 + 循环回流，自动完成「理解需求→派发任务→回收结果→汇总输出」全流程。

![](附件资源/LangChain%2010%20层级式多%20Agent%20客服系统实战｜用%20LangGraph%20实现单主管状态回流客服节点/img_1.png)

## 一、整体设计：一个主管管全程

和拆分版相比，单主管的架构更贴近真实工作场景：

用户全程只和主管对话，主管自己判断什么时候该派活、派给谁、什么时候该汇总回答，不需要额外的拆分节点。就像现实里你找客服主管解决问题，他自己会去协调各个部门，最后统一给你答复，中间过程你不用关心。

### 核心逻辑

- 入口阶段 ：主管第一次接收用户问题，理解需求，判断要派给哪些专员，可以同时派多个；
- 执行阶段 ：各个专员并行/串行执行，完成后把结果返回给主管；
- 收口阶段 ：主管确认所有任务都完成了，整理所有专员的结果，生成最终回答返回给用户。

整个过程只有一个主管节点，通过状态标记来区分当前处于哪个阶段，靠循环回流实现多轮调度。

用传统开发的视角看，这就是一个标准的状态机：同一个调度入口，根据当前状态走不同的分支逻辑，直到达到终止条件。

### 统一主管提示词

就用你给出的原版职责定义，这是整个系统的灵魂：

```ini
SUPERVISOR_PROMPT = """
你是客服团队主管，负责对接用户、调度专员、汇总回复。

团队成员：
- 售前专员：负责商品、价格、活动、物流咨询
- 售后专员：负责退换货、发票、售后政策咨询
- 订单专员：负责订单状态、物流、余额查询

你的职责：
1. 理解用户需求，模糊的可以追问澄清
2. 把任务拆给对应专员，可以同时派给多人
3. 拿到专员结果后，整理成通顺的回答返回用户
4. 不要自己回答专业问题，必须派给专员处理
"""
```

## 二、核心代码实现

### 第 1 步：定义全局状态

状态是单主管模式的关键。我们用独立字段存每个专员的结果，同时用一个集合记录已经完成的专员，主管靠它判断是不是所有任务都做完了。

```python
class AgentState(TypedDict):
    messages: Annotated[Sequence[BaseMessage], add_messages]
    # 完整对话历史
    user_question: str  # 用户原始问题

    assigned_agents: List[str]  # 主管派发的专员列表
    completed_agents: List[str] # 已经返回结果的专员

    pre_sale_result: str        # 售前专员结果
    after_sale_result: str      # 售后专员结果
    order_result: str           # 订单专员结果

    final_answer: str           # 最终回答
```

### 第 2 步：三个专员节点 + 工具准备

专员节点和之前一致，职责单一，只处理自己领域的事，处理完把结果写回对应字段。例如售前专员：

```cpp
def pre_sale_agent(state: AgentState):
    system_prompt = "你是售前专员，只回答商品、价格、活动、物流相关问题，简洁分点，不编造信息。"
    messages = [
        SystemMessage(content=system_prompt),
        HumanMessage(content=state["user_question"])
    ]
    result = llm.invoke(messages)
    return {
        "pre_sale_result": result.content,
        "completed_agents": ["pre_sale"]
    }
```

### 第 3 步：核心：统一主管节点

这是全篇最核心的部分。同一个节点，根据当前状态自动判断：该派发任务、还是该汇总回答。

```python
def supervisor_agent_node(state: AgentState):
    # 拼接当前上下文：已有的结果 + 完成情况
    context_parts = []

    if state["pre_sale_result"]:
        context_parts.append(f"售前专员回复：{state['pre_sale_result']}")
    if state["after_sale_result"]:
        context_parts.append(f"售后专员回复：{state['after_sale_result']}")
    if state["order_result"]:
        context_parts.append(f"订单专员回复：{state['order_result']}")

    context_text = "\n".join(context_parts) if context_parts else "暂无专员返回结果"

    # 组装主管的完整提示词
    prompt = f"""
{SUPERVISOR_PROMPT}

当前情况：
用户问题：{state['user_question']}
已收到的专员回复：
{context_text}

请判断下一步动作：
- 如果还没派发任务，输出：ASSIGN: 专员名1,专员名2
- 如果所有专员都回复完毕，输出：ANSWER: 整理后的最终回答
- 如果问题模糊需要追问，输出：ASK: 你的追问内容

只输出动作前缀+内容，不要其他解释。
可用专员：pre_sale, after_sale, order
    """

    response = llm.invoke(prompt).content.strip()

    # 解析主管的决策
    if response.startswith("ASSIGN:"):
        # 派发任务：解析要派给哪些专员
        agents = [a.strip() for a in response.replace("ASSIGN:", "").strip().split(",")]
        return {"assigned_agents": agents}

    elif response.startswith("ANSWER:"):
        # 所有任务完成，输出最终回答
        answer = response.replace("ANSWER:", "").strip()
        return {"final_answer": answer}

    elif response.startswith("ASK:"):
        # 问题模糊，追问用户
        question = response.replace("ASK:", "").strip()
        return {"final_answer": question}

    else:
        # 容错：默认走售前兜底
        return {"assigned_agents": ["pre_sale"]}
```

### 第 4 步：路由函数 + 拼装完整流程图

有了主管节点，我们通过条件边判断下一步该去哪：是派给某个专员，还是直接结束。

```python
def route_after_supervisor_agent(state: AgentState) -> str:
    """主管决策后的路由：派给对应专员，或结束"""

    # 已经有最终回答了，直接结束
    if state.get("final_answer"):
        return END

    assigned = set(state.get("assigned_agents", []))
    completed = set(state.get("completed_agents", []))

    # 还有没完成的任务，继续派给对应专员
    pending = assigned - completed
    if "pre_sale" in pending:
        return "pre_sale_agent"
    if "after_sale" in pending:
        return "after_sale_agent"
    if "order" in pending:
        return "order_agent"

    # 都完成了，回到主管做汇总
    return "supervisor_agent"
```

**拼装流程图**

```makefile
# 入口是主管
workflow.set_entry_point("supervisor_agent")

# 主管之后按条件路由
workflow.add_conditional_edges(
    "supervisor_agent",
    route_after_supervisor,
    {
        "pre_sale_agent": "pre_sale_agent",
        "after_sale_agent": "after_sale_agent",
        "order_agent": "order_agent",
        "supervisor_agent": "supervisor_agent",
        END: END
    }
)

# 售前、售后专员执行完，回到主管
workflow.add_edge("pre_sale_agent", "supervisor_agent")
workflow.add_edge("after_sale_agent", "supervisor_agent")
```

![](附件资源/LangChain%2010%20层级式多%20Agent%20客服系统实战｜用%20LangGraph%20实现单主管状态回流客服节点/img_2.png)

## 三、关键设计细节 & 踩坑提醒

### 1. 为什么要用动作前缀解析？

主管节点的输出我们约定了 ASSIGN/ANSWER/ASK 三种前缀，这是让单节点实现多状态的关键。

就像咱们写后端接口，同一个接口通过状态码区分不同业务动作，不用拆成好几个接口。这样角色统一、提示词统一，更贴合 “一个主管全程对接” 的设定。

### 2. 专员结果分开存，避免覆盖

每个专员单独一个结果字段，不要共用同一个字段。

这和并发编程里“多线程不共享变量”的思路一致，每个专员只写自己的字段，主管汇总的时候统一读，不会出现互相覆盖的问题。

### 3. 一定要加容错

不要完全相信模型输出的格式一定正确。

解析动作前缀的时候一定要加兜底逻辑，格式不对、专员名不存在的时候，要有默认降级路径，不然流程直接就崩了。生产环境里，这一点尤其重要。

### 4. 防止死循环

理论上如果主管一直派发任务，会陷入死循环。

可以在状态里加一个 step_count 计数器，每循环一次加 1，超过阈值直接转人工兜底。和咱们接口里加超时、加最大重试次数是一个道理，可控永远比聪明重要。

## 四、可继续扩展的方向

这套单主管架构跑通之后，升级空间很大：

- 并行派发 ：现在是逐个派发，下一篇我们会改成真正的并行执行，多个专员同时干活，整体速度翻倍；
- 追问澄清 ：现在已经预留了  `ASK`  分支，用户问题模糊时主管可以主动追问，确认后再派活；
- 人工介入 ：在主管节点加中断点，高风险任务可以先人工确认再派发；
- 扩展专员 ：加财务、技术支持等新角色，只需要告诉主管新增了什么专员，不用大改架构。

## 结尾

单主管架构的好处非常明显：角色统一、逻辑内聚，和真实业务里的团队运作方式高度对齐。

本质上它就是一个带循环的状态机：同一个调度入口，根据当前状态判断下一步动作，直到任务完成。这种思路咱们传统开发早就用了十几年，平移到 Agent 开发里依然非常好用。

现在我们的多 Agent 团队还是串行逐个派发，下一篇我们就把它升级成真正的并行多 Agent，多个专员同时开工，复杂任务的处理效率再上一个台阶。

我会持续分享 AI 转型相关学习内容，如果感兴趣，可以点赞 + 关注我。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484550&idx=1&sn=e5eaab18bb4a7cbdeec074816a85b9f1&chksm=f0cbbbb5c7bc32a3368f6f237fb7cff818510d314b0c94dcb1463040a7a9776da2434e551172
