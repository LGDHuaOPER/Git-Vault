---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247484919&idx=1&sn=de19e50f2844b027ba15216de320d37f&chksm=f55f005a28bff08b9dc4137d114bebcc5dbfe745aedf82e7d87c1604cea8dcdd1ea8ccad1d43"
title: "第31篇 | 检查点与人工审批：checkpointer 和 interrupt 的真实语义"
account: "AI学习与进阶"
published_at: "2026-11-24 08:05:00"
saved_at: "2026-12-25 08:51:27"
sync_id: "art_78f122f1c48d40bda113832138a13ecc"
parse_status: "ok"
---

# 第31篇 | 检查点与人工审批：checkpointer 和 interrupt 的真实语义

> 上一篇的图跑在内存里，进程退出状态全丢。第18篇手写的检查点能把任务续上，是因为我们自己把状态写进了文件。这一篇看框架的对应物，以及一个容易踩的坑： `interrupt()`  恢复之后，节点会从头再执行一遍。

## 一、手写检查点缺了什么

第18篇的做法是：每轮结束把「已完成步骤 + 关键状态」写成 JSON，崩溃后从文件读回来，跳过已完成的步骤。

这个方案能工作，但有三处要自己补。

**第一，落盘时机靠自觉。** 写早了浪费 IO，写晚了崩溃就丢一轮。手工维护「什么时候该存」比想象中容易错。

**第二，恢复粒度和状态结构耦合。** 存什么、怎么反序列化、哪些字段可以丢弃，都要在代码里写清楚。状态结构一改，旧检查点就废了。

**第三，审批中断没有天然位置。** 审批发生在工具执行之前，此时状态是「模型已决策、尚未执行」。这个中间态在手写版里只能靠约定，没法表达成「暂停在这里，等人回来」。

框架的 checkpointer 把第一、第二件变成了基础设施， `interrupt()`  解决第三件。

## 二、checkpointer 的三个概念

**thread_id** 是会话标识。同一个  `thread_id`  的所有执行共享一条状态历史，不同  `thread_id`  互不干扰。它对应第09篇长期记忆里的「会话键」，但语义更强：不只是隔离，还是恢复的入口。

**checkpoint** 是每一步之后的完整状态快照。图的每个节点执行完，checkpointer 存一份。所以恢复时可以回到任意一步，而不是只能回到「最后一次保存」。

**下一步指针**（ `next` ）记录「暂停在哪个节点、接下来该去哪」。崩溃恢复的本质就是这个指针：状态加上指针，等于可以从断点继续。

Storage 的选择很直接： `MemorySaver`  只在进程内有效，重启即丢，适合开发和测试；生产用  `SqliteSaver`  或 Postgres 实现，状态写到数据库，进程重启后仍能按  `thread_id`  续上。

## 三、interrupt 的语义

 `interrupt(payload)`  做的事情是：把当前状态存成检查点，挂起执行，把  `payload`  交给调用方。调用方拿到之后展示给用户，用户决定，再通过  `Command(resume=...)`  把结果送回去。

这里有一个必须理解的细节：**恢复时，包含  `interrupt()`  的那个节点会从头重新执行**，而不是从  `interrupt()`  那一行继续。

原因是恢复依赖状态快照，而快照只记录节点边界，不记录节点内部的执行位置。所以节点里  `interrupt()`  之前的代码会再跑一遍。

这个设计带来一个直接的工程要求：**节点内  `interrupt()`  之前不能有不可重复的副作用**。发消息、扣款、写文件这类操作，要么放到  `interrupt()`  之后，要么做幂等。

![](附件资源/第31篇%20检查点与人工审批：checkpointer%20和%20interrupt%20的真实语义/img_1.png)

## 四、看代码

下面的例子是一个带审批的文件删除任务：模型决定删除，图在删除前中断，等人工确认后继续。

```
# lg_checkpoint.py —— checkpointer + interrupt 实现审批与恢复
import json
from typing import Annotated, TypedDict

from langchain_core.messages import ToolMessage
from langgraph.checkpoint.memory import MemorySaver
from langgraph.graph import StateGraph, START, END
from langgraph.graph.message import add_messages
from langgraph.types import Command, interrupt
from openai import OpenAI

client = OpenAI(api_key="你的API Key", base_url="https://api.openai.com/v1")
MODEL = "gpt-4o-mini"

class State(TypedDict):
    messages: Annotated[list, add_messages]
    plan: dict          # 模型给出的操作计划
    result: str

# ---------- 节点一：规划 ----------
def plan_node(state: State) -> dict:
    resp = client.chat.completions.create(
        model=MODEL, temperature=0,
        messages=[
            {"role": "system", "content":
             "把用户请求转成操作计划，输出 JSON："
             "{\"action\":\"delete|archive|none\",\"path\":\"文件路径\",\"reason\":\"依据\"}。"
             "不确定时 action 填 none。"},
            {"role": "user", "content": state["messages"][-1].content},
        ],
        response_format={"type": "json_object"},
    )
    return {"plan": json.loads(resp.choices[0].message.content)}

# ---------- 节点二：审批（中断点） ----------
def approval_node(state: State) -> dict:
    plan = state["plan"]
    if plan.get("action") == "none":
        return {"result": "无需操作"}

    # interrupt 之前不要做任何有副作用的动作
    decision = interrupt({
        "type": "approval",
        "action": plan.get("action"),
        "path": plan.get("path"),
        "reason": plan.get("reason"),
    })

    if not decision.get("approved"):
        return {"result": f"已拒绝：{decision.get('note', '未说明原因')}"}
    return {"result": f"已执行 {plan['action']} {plan['path']}"}

def route(state: State) -> str:
    return "approval" if state["plan"].get("action") != "none" else END

builder = StateGraph(State)
builder.add_node("plan", plan_node)
builder.add_node("approval", approval_node)
builder.add_edge(START, "plan")
builder.add_conditional_edges("plan", route, {"approval": "approval", END: END})
builder.add_edge("approval", END)

# 生产环境换成 SqliteSaver.from_conn_string("checkpoints.db")
checkpointer = MemorySaver()
app = builder.compile(checkpointer=checkpointer)

if __name__ == "__main__":
    config = {"configurable": {"thread_id": "task-20261117-01"}}

    # 第一次执行：会在 approval 节点中断
    first = app.invoke(
        {"messages": [{"role": "user", "content": "把 /logs/2026-10-01.log 删掉"}]},
        config,
    )
    snapshot = app.get_state(config)
    print("暂停节点：", snapshot.next)
    print("待审批：", first.get("__interrupt__", [{}])[0].value
          if "__interrupt__" in first else "无")

    # 模拟人工批准后恢复
    second = app.invoke(Command(resume={"approved": True, "note": "已确认归档"}), config)
    print("结果：", second.get("result"))

    # 换个线程看同一个图的状态是否隔离
    other = {"configurable": {"thread_id": "task-20261117-02"}}
    print("新线程历史：", app.get_state(other).values)
```

## 五、逐段拆解

### 中断点是节点边界，不是代码位置

```
def approval_node(state: State) -> dict:
    plan = state["plan"]
    if plan.get("action") == "none":
        return {"result": "无需操作"}
    decision = interrupt({...})
```

 `interrupt()`  的返回值来自恢复时传入的  `Command(resume=...)` 。第一次执行到这个函数时，它抛出中断；恢复时，整个  `approval_node`  重新执行， `interrupt()`  这次直接返回 resume 的值。

所以上面的  `if plan.get("action") == "none"`  在恢复时也会再跑一遍。它是纯判断，没有副作用，没问题；如果换成「发一条审批消息给管理员」，恢复后就会发两次。

**判断标准很简单： `interrupt()`  之前的代码，必须是可重复执行的。**

### 状态快照包含什么

 `app.get_state(config)`  返回的内容里有三样： `values` （当前状态字段）、 `next` （下一个要执行的节点，暂停时非空）、 `config` （含 checkpoint id 等元信息）。

排查问题主要看  `next` ：为空表示执行完了，非空表示卡在某个节点前。这比在日志里找「最后一行是什么」可靠得多。

### thread_id 就是会话主键

```
config = {"configurable": {"thread_id": "task-20261117-01"}}
```

所有  `invoke` 、 `get_state` 、 `update_state`  都靠它定位。设计上有两点要考虑：

第一， `thread_id`  要和业务实体绑定，比如订单号、工单号，而不是随机串。否则用户回来问「我上次那个任务怎么样了」，你找不到对应的线程。

第二，线程要有清理策略。每个线程都留着完整历史，存储会无限增长。按业务保留期清理，或者对已完成的线程只留最终状态。

### 审批内容用 interrupt 的 payload 传，不用状态字段

```
interrupt({"type": "approval", "action": ..., "path": ..., "reason": ...})
```

审批需要展示给用户的信息通过 payload 传，而不是先写进状态再中断。原因是：payload 会随中断事件直接返回给调用方，前端拿到的就是它；写进状态的话，调用方还得再查一次状态才能渲染审批界面。

### 图的结构和恢复能力是两件事

这段图的形状很朴素： `plan → approval → END` 。恢复能力不是图给的，是 checkpointer 给的。同一个图，编译时不传 checkpointer， `interrupt()`  会直接报错——因为没有办法保存中断点。

这条关系值得记住：**中断依赖持久化，持久化依赖 checkpointer**。三者是绑定的。

## 六、运行结果

以下为示意输出：

```
暂停节点： ('approval',)
待审批： {'type': 'approval', 'action': 'delete', 'path': '/logs/2026-10-01.log',
         'reason': '用户明确要求删除'}
结果： 已执行 delete /logs/2026-10-01.log
新线程历史： {}
```

第三行说明线程隔离生效：新的  `thread_id`  查不到任何历史，不会串到上一个任务。

如果把 resume 改成  `{"approved": False, "note": "该日志需保留 180 天"}` ，结果是「已拒绝：该日志需保留 180 天」，并且这条拒绝理由会留在状态里，下一轮对话中模型能看到——这正好复用了第15篇那条设计：**拒绝理由要进入对话轨迹，让模型下一轮换路**。

## 七、延伸思考

**幂等是这套机制的前提。** 恢复会重放节点，任何不可重复的副作用都要挪到  `interrupt()`  之后，或者用业务键做去重。文件删除、消息发送、数据库写入都属于这一类。团队里最容易出事的是「审批前顺手发个通知」，恢复后用户会收到两条。

**状态结构一旦写入就难改。** 旧检查点保存的是旧字段结构，代码升级后反序列化可能失败。常见做法是给状态加版本号，恢复时先做迁移；或者干脆不恢复跨版本的任务，让旧任务在旧版本上跑完。

**checkpointer 不等于事务。** 它保证的是「状态能被读回来」，不保证「工具执行的结果和状态一致」。如果工具已经执行成功但状态没写进去，恢复后会再执行一次。工具层的幂等要自己做，框架不管。

**审批界面要走异步。** 真实产品里，中断之后可能是几分钟甚至几小时才有人处理。这意味着恢复调用不在原请求的生命周期内，需要专门的服务来接收审批结果并触发  `Command(resume=...)` 。这一步和 web 应用的「消息回调」是同一类工程问题。

## 八、下一篇预告

到这里，主循环、状态、检查点、审批都有了框架对应物。还差一个最容易被包装得看不出来的部分：并行与子图。

第17篇的子 Agent 是独立上下文跑完整循环，LangGraph 里对应  `Send`  分发和子图。下一篇看它怎么把「一个任务拆给三个并行分支」表达成图，以及 fan-in 时结果怎么合并、某个分支失败怎么处理。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247484919&idx=1&sn=de19e50f2844b027ba15216de320d37f&chksm=f55f005a28bff08b9dc4137d114bebcc5dbfe745aedf82e7d87c1604cea8dcdd1ea8ccad1d43
