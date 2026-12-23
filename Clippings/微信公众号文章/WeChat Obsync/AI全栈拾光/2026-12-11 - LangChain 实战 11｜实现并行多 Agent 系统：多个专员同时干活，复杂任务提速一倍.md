---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484560&idx=1&sn=e37efdc3072f1ce2e370eca67d376201&chksm=f0cbbba3c7bc32b5e499db70b969b84d41d9d491aa904c357d778bee0aa8f6c0094448bf654e"
title: "LangChain 实战 11｜实现并行多 Agent 系统：多个专员同时干活，复杂任务提速一倍"
account: "AI全栈拾光"
published_at: "2026-12-11 09:06:00"
saved_at: "2026-12-17 17:00:18"
sync_id: "art_897993c930bb45f2b1aebedf95cc2c5e"
parse_status: "ok"
---

# LangChain 实战 11｜实现并行多 Agent 系统：多个专员同时干活，复杂任务提速一倍

AI全栈转型·并行多 Agent 协作深化篇

上回咱们把单主管架构跑通了，一个主管全程对接用户，挨个派活给专员，角色统一、逻辑内聚，和真实团队的运作方式完全对齐。

> 单主管多 Agent 串行客服系统
> AI全栈拾光 公众号：AI全栈拾光 [LangChain 10 层级式多 Agent 客服系统实战｜用 LangGraph 实现单主管状态回流客服节点](https://mp.weixin.qq.com/s/bEkV7kHgV3tvH4fTpQsGBw)

但用久了就会遇到一个很现实的问题：用户同时问商品、售后、订单好几个问题，主管要等售前回复完，再派售后，再派订单，挨个排队走，总耗时是挨个叠加的，用户等得久。

这件事咱们做传统开发再熟悉不过了：多个独立接口挨个串行调用，慢；改成并发同时发请求，最后聚合结果，一下就快了。放到多 Agent 里也是同一个道理：没有依赖关系的专员任务，完全可以并行执行，大家一起开工，最慢的那个做完，整体就结束了。

今天咱们就在单主管架构的基础上，改造成真正的并行多 Agent。改动思路和接口并发优化一样，对比着看更容易上手。

![](附件资源/LangChain%20实战%2011｜实现并行多%20Agent%20系统：多个专员同时干活，复杂任务提速一倍/img_1.png)

## 一、为什么要做并行？串行的痛点很真实

先看一个典型场景：

用户问 “ORD123这个订单能退吗？现在还有什么同价位的新品活动？退款多久到账？”，同时涉及订单、售前、售后三个领域。

在串行架构里，主管要先派订单专员查状态，等结果回来，再派售后专员讲退款规则，等结果回来，再派售前专员推荐新品。三步排队走，光等待时间就翻了两倍。

但这三个子任务之间没有任何依赖关系：查订单不影响讲政策，讲政策也不影响推荐商品，谁先做谁后做都不影响最终结果。

这种场景，强行串行就是纯纯浪费时间。改成并行之后，三个专员同时开工，最慢的那个做完，整体就可以汇总输出，耗时直接降成原来的三分之一。

核心判断标准就一条：子任务之间没有前后依赖，就可以并行；有依赖，就老老实实串行。

这个判断逻辑和咱们做接口优化、页面加载优化的思路完全一致，不用学什么新概念，老经验直接复用。

## 二、整体设计：主管拆任务，并行派活，统一汇总

整体还是单主管的架构不变，只是把 “挨个派活” 改成 “一次性派给所有需要的专员，大家一起干”。

### 完整执行流程

- 第一步：主管拆任务 接收用户问题，判断需要哪几个专员处理，一次性列出来；
- 第二步：并行执行 所有需要的专员同时启动，各自处理自己领域的任务，写完结果存到自己的字段里；
- 第三步：主管汇总收口 所有专员都执行完成后，回到主管节点，把所有结果整理成通顺的回答，返回给用户。

和串行版最大的区别就是：中间执行阶段是并行的，不是排队的。

类比一下：以前是主管把活分给一个人，等他做完再分给下一个；现在是主管把活同时分给好几个人，大家各自去做，都交回来了主管再统一整理。

![](附件资源/LangChain%20实战%2011｜实现并行多%20Agent%20系统：多个专员同时干活，复杂任务提速一倍/img_2.png)

## 三、代码实战：基于单主管架构改造

咱们直接在上一篇单主管代码的基础上改，核心改动在路由和主管节点上，业务节点基本不用动。

### 第一步：状态不用改，沿用之前的设计

每个专员单独一个结果字段的设计刚好适配并行，大家各写各的，不会互相覆盖，和多线程里线程隔离变量是一个思路。

```python
class AgentState(TypedDict):
    messages: Annotated[Sequence[BaseMessage], add_messages]
    # 完整对话历史
    user_question: str  # 用户原始问题

    assigned_agents: List[str]  # 主管派发的专员列表
    # 👇 关键改一下：使用 operator.add 合并并行节点返回的完成状态，防死循环
    completed_agents: List[str] # 已经返回结果的专员

    pre_sale_result: str        # 售前专员结果
    after_sale_result: str      # 售后专员结果
    order_result: str           # 订单专员结果
    final_answer: str           # 最终回答
```

### 第二步：专员节点不变，三个角色照旧

售前、售后、订单三个专员节点的代码完全不用改，各自干好自己的活，写完结果更新自己的字段和完成标记就行。例如：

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

### 第三步：核心改动：并行分支怎么连

这是最关键的一步。以前是主管派完一个，执行完回来再派下一个；现在是主管判断完要派哪些人，一次性把所有需要的分支都启动。

LangGraph 里实现并行特别简单：从主管节点出发，同时连多条边到各个专员节点；然后所有专员节点，都连回主管节点。所有前置节点都执行完了，才会进入下一个节点。

**先改路由逻辑**

主管第一次决策后，返回所有要派发的专员，路由函数负责启动所有对应分支。

```python
def route_after_supervisor_agent(state: AgentState) -> str:
    """主管决策后的路由：派给所有对应专员，或结束，支持并行派发"""

    # 已经有最终回答了，直接结束
    if state.get("final_answer"):
        return END

    assigned = set(state.get("assigned_agents", []))
    completed = set(state.get("completed_agents", []))

    pending = assigned - completed

    # 👇 【核心并行修改】：如果存在未完成的，返回一个节点名称的列表
    # LangGraph 接收到列表后，会自动并行执行这些节点！
    branches = []
    if "pre_sale" in pending:
        branches.append("pre_sale_agent")
    if "after_sale" in pending:
        branches.append("after_sale_agent")
    if "order" in pending:
        branches.append("order_agent")

    if branches:
        return branches  # 返回列表，触发并行执行

    # 如果都没有 pending 且没有 final_answer (异常情况防御)，直接结束防止死循环
    return END
```

**图的连线**

所有专员节点执行完，都要回到主管节点，形成汇聚。

```bash
# 入口
workflow.set_entry_point("supervisor")

# 主管之后走条件分支，启动对应专员（并行）
workflow.add_conditional_edges(
    "supervisor",
    route_after_supervisor
)
# 所有专员执行完，都回到主管节点（汇聚）
workflow.add_edge("pre_sale_agent", "supervisor")
workflow.add_edge("after_sale_agent", "supervisor")
```

就这么改几行，串行派发就变成了并行执行。主管判断需要三个专员，三个节点就会同时启动，全部执行完才会回到主管节点做汇总。

### 第四步：主管节点微调一下

主管节点的逻辑基本不用动，只需要加一个判断：所有派发的专员都完成了，再汇总输出；还有没完成的，就继续等。这里较单主管那节的代码，我整体做了一下优化，核心点是：代码逻辑能判断的，不交给大模型去做。

```python
def supervisor_agent_node(state: AgentState):
    # 拼接当前上下文
    context_parts = []
    if state.get("pre_sale_result"):
        context_parts.append(f"售前专员回复：{state['pre_sale_result']}")
    ......
    context_text = "\n".join(context_parts) if context_parts else "暂无专员返回结果"

    assigned = set(state.get("assigned_agents", [])) # ["pre_sale", "order"]
    completed = set(state.get("completed_agents", [])) # ["pre_sale"]
    pending = assigned - completed

    # 【阶段1：还没分配过任务】让 LLM 决定是分配还是追问
    if not assigned:
    ......

    # 【阶段2：任务分配了，但还没做完】直接返回，不调用 LLM，交给路由去并行执行
    if pending:
        return {}

    # 【阶段3：所有任务都做完了】强制让 LLM 汇总，不需要模型去判断是否完成
    if assigned and not pending:
        prompt = f"""
{SUPERVISOR_PROMPT}
当前情况：
用户问题：{state['user_question']}
已收到的专员回复：
{context_text}

所有专员均已回复完毕，请直接整理上述内容，给用户一个通顺、完整的最终回答。只输出回答正文。
        """
        final_answer = llm.invoke(prompt).content.strip()
        return {"final_answer": final_answer}

    return {}
```

### 运行测试

和之前一样调用，混合问题会自动并行执行：

```sql
result = app.invoke(init_state("ORD123这个订单能退吗？退款多久到账？现在同价位还有什么新品？"))
print(result["final_answer"])
```

![](附件资源/LangChain%20实战%2011｜实现并行多%20Agent%20系统：多个专员同时干活，复杂任务提速一倍/img_3.png)

运行时你会发现，售前、售后、订单三个专员是同时启动执行的，不用等前一个做完才开始，整体耗时明显缩短。

## 四、可能踩的 4 个坑

### 1. 有依赖的任务别硬并行

这是最容易犯的错：比如要先查到订单状态，才能判断能不能走售后退款，这俩有前后依赖，就不能并行。

强行并行的结果就是售后专员拿不到订单信息，只能瞎答。拆任务的时候一定要先理清楚依赖关系，有依赖的老老实实串行。

### 2. 并行节点别写同一个状态字段

多个专员同时写同一个结果字段，就会出现覆盖问题，和多线程并发写变量不加锁一个道理。

解决办法也一样：每个专员单独一个字段，各写各的，汇总的时候再统一读，从根源上避免冲突。

### 3. 一个分支失败，别整体全崩

并行任务里某一个专员执行失败了，不能让整个对话都崩掉。

加个降级策略：某个分支异常就返回“该部分暂时无法查询”，其他正常结果照样返回给用户。和接口聚合层的降级思路一模一样，局部故障不影响整体可用。

### 4. 别为了并行而并行

不是拆得越细、并行越多越好。并行越多，状态越复杂，token 成本也越高。

普通场景 2-3 个并行收益最高，再往上边际效益递减，反而容易得不偿失。够用就好，别为了炫技搞过度设计。

## 转型感悟

改完这套并行架构我最深的感受就是：真的都是老知识新用法。

串行改并行、接口聚合、分支汇聚、异常降级、变量隔离……这些咱们做了十几年传统开发、做页面性能优化天天在用的思路，换了个 Agent 的壳，照样是核心优化手段。

很多人转型总焦虑要学多少新概念，其实真的沉下来做就会发现：底层的工程思想从来没变过。变的只是 API、框架、载体，不变的是拆分问题、架构设计、稳定性治理这些基本功。

## 结尾

到这里，我们的多 Agent 团队已经有层级、有分工、能并行，内部协作已经非常顺畅了。

但如果要和外部系统、其他厂商的 Agent 对接，就又会遇到新问题：各家的协议、格式都不一样，没法直接对话。就像早年不同系统之间对接，每家都有自己的接口规范，联调成本特别高。

下一篇咱们就聊聊 A2A 协议，并且给** ****LangGraph Agent 加上这个协议**：一套 Agent 之间的通用通信标准，让不同框架、不同厂商的 Agent 也能互相发现、互相委派任务，真正实现跨系统的智能体协作。

我会持续分享 AI 转型相关学习内容，如果感兴趣，可以收藏 + 关注我。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484560&idx=1&sn=e37efdc3072f1ce2e370eca67d376201&chksm=f0cbbba3c7bc32b5e499db70b969b84d41d9d491aa904c357d778bee0aa8f6c0094448bf654e
