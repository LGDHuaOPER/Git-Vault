---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484448&idx=1&sn=9a372ff79be44ecfdb3c3cd519c1e851&chksm=f0cbbb13c7bc3205fda325e8b391f629aa91d740251932378e6e6f01538c10ba853ea5615560"
title: "LangChain 实战 07｜用 LangGraph 实现 ReAct 范式 Agent - 解决客服多步骤复杂任务不可控问题"
account: "AI全栈拾光"
published_at: "2026-12-07 09:06:00"
saved_at: "2026-12-17 15:00:22"
sync_id: "art_06aea6bf44dc4eccbf2d3455c636d546"
parse_status: "ok"
---

# LangChain 实战 07｜用 LangGraph 实现 ReAct 范式 Agent - 解决客服多步骤复杂任务不可控问题

AI 全栈转型·核心能力进阶篇·经典 Agent 范式

上回咱们给客服系统加上了反思节点，相当于给输出加了一道事后质检，使得低级错误减少一大半。

> 反思节点文章链接：
> AI全栈拾光 公众号：AI全栈拾光 [实战 05：反思机制 Agent (下)｜LangGraph 实现：加一个反思节点，让 Agent 自己查错改错｜AI全栈转型笔记](https://mp.weixin.qq.com/s/A0_LRxr2vm6lXJtO23YhoA)

但做复杂任务时可能又会遇到新问题：比如让 Agent 查订单 + 算退款 + 生成处理方案，它经常想到哪做到哪，要么漏步骤，要么中途跑偏，最后结果对不对全靠幻觉。

相信很多刚接触 Agent 的朋友都有这个感受：简单任务怎么都好使，一到多步骤的复杂任务，稳定性就会下降。

今天就聊一个非常实用的解法：把 Agent 拆成「规划-执行-复盘」三步，不让它想到哪干到哪，而是按流程一步步来。先讲思路再上代码，让小白也能快速看懂。

## 一、为什么复杂任务容易翻车？

先说句实在的：默认的 Agent 执行模式，更适合 “一步到位” 的简单任务，比如查个订单、答个问题。

一遇到多步骤的复杂任务，它很容易出现几个毛病：

- 漏步骤 ：做了第二步忘了第一步，比如让它查三个订单，经常只查两个就结束了；
- 跑偏 ：做着做着话题拐到别的地方去了，原本的任务没完成；
- 不校验 ：工具返回结果对不对、全不全，它也不看，直接就生成最终答案。

本质原因和咱们做项目是一个道理：上来就动手写代码，不做需求拆解、不排计划，大概率会写歪、会漏需求。

Agent 也是一样，没有事前规划，全靠模型临场发挥，简单问题还好，复杂一点稳定性就没保障。

## 二、三步式 Agent：说白了就是按项目流程干活

这个模式学术上叫 ReAct + 反思，说直白点特别好理解，就是把做项目的思路套给 Agent：

先拆任务列计划，再按计划执行，最后复盘校验。

一共就三步，每一步干什么都非常清楚。

### 第一步：规划（Planning）

拿到任务先不着急动手，先把大任务拆成小步骤，列清楚：

- 要完成目标，一共分几步？
- 每一步要调用什么工具？
- 先后顺序是什么？

就像咱们做项目先出方案、排工期，定好路线再开工，不至于干到一半发现方向错了。

### 第二步：执行（Acting）

按照规划好的步骤，一步步执行。

该查数据查数据，该调接口调接口，每做完一步就把结果记下来，按顺序推进。

不是想到哪做到哪，而是照着计划走，不容易漏步骤、不容易跑偏。

### 第三步：复盘（Reviewing）

全部执行完，不着急输出结果，先回头检查一遍：

- 所有步骤都做完了吗？
- 结果符合预期吗？有没有遗漏？
- 要不要补做、修正？

没问题了，再整理成最终答案输出给用户。就和咱们项目上线前做验收、做复盘是一个逻辑。

![](附件资源/LangChain%20实战%2007｜用%20LangGraph%20实现%20ReAct%20范式%20Agent%20-%20解决客服多步骤复杂任务不可控问题/img_1.png)

好处也很明显：准确率提升、排障方便、方便人工介入。说白了就是把黑盒的“智能决策”，拆成了可控的工程流程。这也是我为什么特别喜欢用 LangGraph 做这件事——每个阶段都是独立节点，想加什么、想改什么，都清清楚楚。

当然也不是所有场景都要上三步式，简单单步问答、闲聊创意类场景就没必要，反而又慢又冗余。多步骤复杂任务、对准确性要求高、需要可追溯的企业级场景，用它收益最高。

## 三、动手实战：拆成三个节点落地

咱们就拿客服里最常见的「售后退款咨询」举例，用户报订单号，要查能不能退、退多少钱、怎么操作，属于典型的多步骤任务。

整体设计也很清晰：三个节点各司其职，对应团队里三个角色。

### 第一步：先更新状态和准备工具

给状态加两个字段，专门存计划和执行结果；再补两个工具：一个查询订单状态工具，一个售后政策查询工具，模拟知识库检索。

```python
class CustomerServiceState(TypedDict):
    messages: Annotated[Sequence[BaseMessage], add_messages]
    user_question: str
    plan: list[str] # 拆解后的执行计划
    step_results: list[str] # 每一步的执行结果
    final_answer: str
    need_human: bool
```

```python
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

@tool
def query_after_sale_policy() -> str:
    """查询售后退换货政策规则"""

    return
    "7天无理由退换，商品不影响二次销售即可申请，退款原路返回，1-3个工作日到账"
```

### 节点1：规划节点——先拆任务再动手

核心就是让模型别直接回答，先列步骤。提示词写死要求，输出编号列表就行。

```python
# 初始化基础模型，后面所有节点都可以复用
llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

def plan_node(state: CustomerServiceState):
    """规划节点：把用户任务拆成执行步骤"""

    prompt = ChatPromptTemplate.from_template("""
    用户提出了售后相关问题，请你先拆解执行步骤，不要直接回答。

    要求：
    1. 输出带编号的步骤列表，3步以内
    2. 只列要做什么，不要输出答案
    3. 可用工具：订单查询、售后政策查询

    用户问题：{question}
    """)

    chain = prompt | llm
    result = chain.invoke({"question": state["user_question"]})

    steps = [s.strip() for s in result.content.strip().split("\n") if s.strip()]
    return {"plan": steps}
```

### 节点2：执行节点——按计划调用工具

拿到计划之后，这一步就照着步骤调用工具，把结果记下来。

```python
tools = [query_order, query_after_sale_policy]
llm_with_tools = llm.bind_tools(tools)

# 定义工具节点
tool_executor = ToolNode(tools)

def execute_node(state: CustomerServiceState):
    """执行节点：按计划调用工具，获取结果"""

    messages = [
        ("system", f"执行计划：{state['plan']}，按需调用工具获取信息"),
        ("user", state["user_question"])
    ]

    response = llm_with_tools.invoke(messages)
    return {"messages": [response]}
```

### 节点3：复盘节点——查漏补缺再输出

所有结果都拿到了，最后统一检查一遍：步骤有没有做完、信息全不全，整理成清晰的最终回答。

```python
def review_node(state: CustomerServiceState):
    """复盘节点：检查结果，整理最终回答"""

    prompt = ChatPromptTemplate.from_template("""
    请对照执行计划和工具返回结果，整理最终回答。

    执行计划：{plan}
    工具结果：{messages}

    要求：
    1. 检查所有步骤是否都完成了，有遗漏就说明
    2. 回答分点说明，清晰易懂
    3. 不确定的内容不要编造
    """)

    chain = prompt | llm
    result = chain.invoke({
        "plan": state["plan"],
        "messages": state["messages"][-1].content
    })

    return {"final_answer": result.content}
```

## 四、串成流程图：三步行走完

节点都写好了，串起来特别简单，就是一条直线加一个工具调用小循环。

```makefile
workflow = StateGraph(CustomerServiceState)

# 注册节点
workflow.add_node("plan", plan_node) # 规划节点
workflow.add_node("execute_tools", tool_executor) # 工具节点
workflow.add_node("execute", execute_node) # 执行节点
workflow.add_node("review", review_node) # 复盘节点

# 连线
workflow.set_entry_point("plan")
workflow.add_edge("plan", "execute")
workflow.add_conditional_edges(
    "execute",
    lambda s: "execute_tools" if s["messages"][-1].tool_calls else "review",
    {"execute_tools": "execute_tools", "review": "review"}
)
workflow.add_edge("execute_tools", "execute")
workflow.add_edge("review", END)

app = workflow.compile()
```

最终的流程图如下：

![](附件资源/LangChain%20实战%2007｜用%20LangGraph%20实现%20ReAct%20范式%20Agent%20-%20解决客服多步骤复杂任务不可控问题/img_2.png)

运行测试一下：

```bash
result = app.invoke({
    "user_question": "ORD123这个订单能不能退款？怎么操作？",
    "messages": [("user", "ORD123这个订单能不能退款？怎么操作？")]
})
print(result["final_answer"])
```

![](附件资源/LangChain%20实战%2007｜用%20LangGraph%20实现%20ReAct%20范式%20Agent%20-%20解决客服多步骤复杂任务不可控问题/img_3.png)

## 五、实测感受

我拿同一批复杂问题对比过，三步式比默认黑盒 Agent 优势很明显：

- 漏步骤少了 ：默认 Agent 经常查了订单忘了查政策，三步式先列计划，基本不会漏项；
- 逻辑更顺 ：回答是按步骤整理出来的，不是想到哪说到哪，用户看着也清楚；
- 排障方便 ：回答不对，先看计划拆得对不对，再看工具返回对不对，最后看复盘整理有没有问题，一眼定位。

也有几个坑提醒大家：

- 规划不用太细 ：别让它拆出七八步，3步以内最合适。步骤太细反而束缚手脚，执行起来死板；
- 执行要加异常兜底 ：工具调用失败、查询不到信息，要正常记录下来，不能让流程崩了；
- 复盘别瞎改 ：复盘只查漏补缺、整理格式，别让它重新创作答案，不然前面的步骤就白拆了，又变回黑盒。

## 结尾

总的来说，三步式不是什么高深技术，就是把工程里“分阶段管控”的思想平移到了 Agent 开发里。

以前是人管项目要分阶段，现在是管 Agent 也要分阶段。拆得越细，可控性就越强，稳定性就越高。

下一篇咱们进入 Agent 核心能力进阶的最后一篇，讲讲状态管理机制：复杂任务如何设计状态？出了问题如何利用状态回滚？让 Agent 系统中的数据也能像传统系统一样，得到标准化的管理。

我会持续分享 AI 转型相关学习内容，如果感兴趣，可以点赞 + 关注我。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484448&idx=1&sn=9a372ff79be44ecfdb3c3cd519c1e851&chksm=f0cbbb13c7bc3205fda325e8b391f629aa91d740251932378e6e6f01538c10ba853ea5615560
