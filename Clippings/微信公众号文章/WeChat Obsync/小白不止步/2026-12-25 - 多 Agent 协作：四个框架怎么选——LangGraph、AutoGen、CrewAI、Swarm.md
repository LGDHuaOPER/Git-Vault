---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483978&idx=1&sn=d4cd285365def29fd107f60204675d68&chksm=f0e801fec79f88e8fa8a3397007e4aee398ca7ba354b40819367f22b5710f027562f837ab577"
title: "多 Agent 协作：四个框架怎么选——LangGraph、AutoGen、CrewAI、Swarm"
account: "小白不止步"
published_at: "2026-12-25 13:49:00"
saved_at: "2026-12-26 09:16:56"
sync_id: "art_17edc760566b4d1cb68ac45a1133ffeb"
parse_status: "ok"
---

# 多 Agent 协作：四个框架怎么选——LangGraph、AutoGen、CrewAI、Swarm

> 🏷️ #Agent #多智能体 #AI工程

上一篇我们手写了一整套骨架，把多 Agent 系统里最核心的三件事拎了出来：**消息**（Agent 之间怎么传话）、**黑板**（共享状态记在哪、谁改）、**交接**（谁把球传给谁）。写完那套几十行的代码，一个很自然的问题会冒出来：这些我都得自己写吗？有没有现成框架帮我把消息路由、状态管理、交接协议都做掉？

有。而且不止一个——LangGraph、AutoGen、CrewAI、OpenAI Swarm，是现在绕不开的四个名字。但问题也来了：**四个框架，各有各的一套概念、一套 API，怎么选、怎么接、各自怎么翻车？**

这篇文章就把这事讲穿。先说一个能让你省掉一半纠结的核心结论：

**这四个框架，本质都是"消息、黑板、交接"这三件事的不同封装。区别只在于，它们各自把哪一件事放在中心、把另外两件封装进黑盒。**

理解了这一层，你就不用背四套 API 了——先认出"它把哪件事放在中心"，剩下的都是对号入座。下面逐个拆。

## 先把三件事重新摆出来

动手拆框架之前，把上一篇的三个结论压缩成三句话，后面所有分析都拿它当尺子：

- 消息 ：Agent 之间靠消息沟通，消息是数据，可以过滤、记录、回放。多 Agent 系统最容易翻的车是"把完整流水账全塞给模型"，上下文爆炸。
- 黑板 ：共享状态要有结构、有版本号、有写入规则，而不是散装 dict。它是"工作台"，不是流水账。
- 交接 ：交接要带"最小充分集"，接手方不看历史也能直接开工，而不是甩一句"该你了"。

记住这三句，下面四个框架你就能一眼看穿。

## LangGraph：把「状态」放在中心

**一句话定位**：LangGraph 严格说不是"多 Agent 框架"，而是"有状态的图/状态机"框架——多 Agent 只是它的一个用法。但它可能是四个里最稳、生产用得最多的一个。

它把哪件事放在中心？**状态（State）**。整个框架的骨架是一张图：节点（Node）是干活的地方，边（Edge）是流转的方向，而贯穿所有节点的是一个显式的  `State`  对象。这个  `State` ，就是我们上一篇说的黑板。

对号入座地看三件事：

- 黑板 → State 。  `State`  是一个显式的结构（  `TypedDict`  或 Pydantic 模型），每个节点读写同一份 State。这正好对应"有结构、有纪律的共享状态"。
- 交接 → 边（Edge） 。谁干完下一步交给谁，用图里的边表达。 条件边 （conditional edge）就是"路由"——根据 State 的当前值决定往哪走。这跟上一篇 reviewer 返回  `recipient`  决定下一步，是同一件事，只是换成了图的语言。
- 消息 → State 里的字段 。节点之间不直接"发消息"，而是往 State 里写结果，下一个节点从 State 里读。

直接用上一篇的"coder 写、reviewer 审"这个任务，看它在 LangGraph 里长什么样：

```
from typing import TypedDict, Literal
from langgraph.graph import StateGraph, START, END

class State(TypedDict):
    code: str
    review: str

def coder(state: State) -> State:
    # 真实版：调 llm 写代码；这里用占位，先看图的走向。
    return {"code": "def add(a, b): return a + b"}

def reviewer(state: State) -> State:
    ok = "return a + b" in state["code"]
    return {"review": "通过" if ok else "有问题，重写"}

def route(state: State) -> Literal["coder", "END"]:
    # 条件边：review 通过了就收工，否则退回 coder 重写。
    return "END" if state["review"] == "通过" else "coder"

graph = StateGraph(State)
graph.add_node("coder", coder)
graph.add_node("reviewer", reviewer)
graph.add_edge(START, "coder")
graph.add_edge("coder", "reviewer")
graph.add_conditional_edges("reviewer", route, {"coder": "coder", "END": END})
app = graph.compile()

final = app.invoke({"code": "", "review": ""})
print(final)
```

对照上一篇的邮箱循环，你会发现一个很有意思的对应：** `route`  函数就是  `recipient` ， `State`  就是  `state` ， `add_node`  就是  `agents`  注册表。** 上一篇我们手写的骨架，LangGraph 用一个类型化的图和一份显式 State 把它做成了生产级——节点函数返回  `dict`  表示"我要更新 State 的哪几个字段"，框架自动合并、自动传下去。

**它怎么翻车**，主要有三处：

**第一，State 的"部分更新"会静默坑人。** 节点函数返回的是  `{"code": "..."}`  这种字典，LangGraph 会自动合并进 State。但如果你写错了 key（比如写成了  `"codee"` ），它不会报错，只会往 State 里塞一个没人读的字段，而  `code`  保持原样——bug 静默发生，还特别难查。所以 State 字段一定要显式定义（ `TypedDict`  比裸 dict 强），并且别让 key 名出现笔误。

**第二，不用 checkpointer 等于没持久化。** LangGraph 最有价值的一个能力是  `checkpointer` ——每走一步，State 的快照都能存下来。配上它，你才能做到上一篇说的"崩了从断点重跑""把整条轨迹回放出来"。很多人第一次用 LangGraph 只写了图，没配 checkpointer，结果状态一崩全没，还得自己另写一套落盘逻辑，白瞎了框架最强的功能。

**第三，图会退化成"面条图"。** 节点一多、条件边一多，这张图会变得像一团乱麻：谁连谁、什么条件下走哪条边，光靠看代码根本理不清。LangGraph 擅长表达"流程"，但不擅长表达"对话"——如果你要做的是几个 Agent 自由讨论，用图去建模会非常别扭。这时候该换下一个。

## AutoGen：把「对话」放在中心

**一句话定位**：微软出品，核心哲学是"让 Agent 像人一样聊天"。它的最小单位不是"节点"，是"会对话的 Agent"（ConversableAgent）；让多个 Agent 一起商量，靠的是  `GroupChat` ——一个聊天室，几个 Agent 轮流发言， `GroupChatManager`  当主持人。

它把哪件事放在中心？**消息/对话**。Agent 之间的一切协同，都通过"你一句我一句"的对话完成。三件事对号入座：

- 消息 → 对话历史 ，是一等公民，整个框架围着它转。
- 交接 → 谁下一个发言 。  `GroupChat`  的"发言者选择"（speaker selection）决定下一个说话的是谁，这本质上就是我们上一篇的交接。
- 黑板 → 没有 。这是 AutoGen 最明显的短板：没有一个显式的共享状态，任务进展到哪、代码写到第几版，都散落在对话记录里。想读状态，得自己去对话历史里"抠"。

一个最小的双 Agent 对话，长这样（这是 0.2 的老 API，下面会讲为什么标这个版本）：

```
from autogen import ConversableAgent

# 真实版：llm_config 里填你的模型配置；这里只示意结构。
coder = ConversableAgent(
    name="coder",
    system_message="你是程序员，写简洁正确的 Python 代码。",
)
reviewer = ConversableAgent(
    name="reviewer",
    system_message="你是代码审查员，找出问题并给出意见。",
)

# reviewer 主动发起对话，coder 回复，一来一回直到结束
reviewer.initiate_chat(coder, message="请写一个两数相加的函数 add(a, b)")
```

**它怎么翻车**，这里有个必须先敲黑板的事：

**第一，版本大地震。** AutoGen 从 0.2 升到 0.4 是一次彻底重写： `ConversableAgent` 、 `GroupChat`  这套 API 被替换成了  `AssistantAgent` 、 `Team` 、 `RoundRobinGroupChat`  这套新概念；社区还分叉出了一个继续沿用旧 API 的 AG2。结果就是—— **你搜到的教程，十有八九是旧 API，照抄必报错。** 所以用 AutoGen 的第一条纪律是：先确认你装的是哪个版本、教程写的是哪个版本，对不上就别抄。

**第二，上下文爆炸是它的老毛病。** 因为一切靠对话，每一轮发言都要把**完整的对话历史**喂给模型。聊得越长越贵，几个 Agent 商量几十轮，token 直接失控。上一篇我们花一整个章节讲"别把流水账全塞给模型"，AutoGen 恰恰是默认就往这个坑里走的框架——用它，摘要、裁剪、限轮数这几件事一个都不能少。

**第三，没有显式状态，导致"现在干到哪了"要靠猜。** 想做一个"写代码 → 审 → 改"的循环，你会发现状态（代码当前版本、审到第几轮）全埋在对话里，没法结构化地读、没法落盘、没法回放。真要做需要状态的任务，往往得在 AutoGen 之外再套一层自己的状态管理——那还不如直接用 LangGraph。

AutoGen 适合的，是那种"确实需要几个 Agent 自由讨论、没有固定流程"的场景——头脑风暴、方案评审。一旦你的任务有明确的先后和状态，它的短板就全暴露了。

## CrewAI：把「角色和任务」放在中心

**一句话定位**：四个里最"产品化"、抽象最厚的一个。它不让你碰消息、不让你碰图，而是给你一套"公司"的比喻： `Agent`  是员工（有 role 角色、goal 目标、backstory 背景故事）， `Task`  是活儿， `Crew`  是一支团队， `Process`  是团队干活的方式（ `sequential`  顺序流水线， `hierarchical`  主管-工人）。

它把哪件事放在中心？**角色 + 任务**。三件事对号入座：

- 交接 → Task 的顺序 （sequential 里，上一个 Task 的产出交给下一个）或 经理派活 （hierarchical 里，一个 manager Agent 负责把任务分给其他人）。
- 黑板 → 被封装了 。Task 的产出会自动传给下一个 Task，框架内部还可以开 memory，但你摸不到一个显式的、可版本化的 State。
- 消息 → 也被封装了 。你根本看不到消息流，Agent 之间怎么"说话"是框架替你做的。

看一个最小例子，还是"写代码 + 审代码"：

```
from crewai import Agent, Task, Crew, Process

coder = Agent(
    role="程序员",
    goal="写出正确、简洁的 Python 代码",
    backstory="一个资深后端工程师",
)
reviewer = Agent(
    role="审查员",
    goal="找出代码里的问题",
    backstory="一个严谨的代码审查专家",
)

write = Task(description="写一个两数相加的函数 add(a, b)", agent=coder, expected_output="一段 Python 代码")
review = Task(description="审查上面写的代码，指出问题", agent=reviewer, expected_output="通过 或 不通过")

crew = Crew(agents=[coder, reviewer], tasks=[write, review], process=Process.sequential)
result = crew.kickoff()
print(result)
```

看出来了吗——CrewAI 把上一篇我们手写的所有东西（消息、黑板、交接）**全藏起来了**。你只写"谁是什么角色、要干什么活、按什么顺序"，剩下的它接管。这既是它的卖点，也是它的翻车点：

**第一，抽象太厚、黑盒。** 出了 bug，你很难判断到底是 prompt 没写好、流程配错了、还是框架内部干了啥。因为没有显式的 State 和消息流，可观测性很差——上一篇我们强调"history 是流水账、state 是工作台，出问题能回放"，CrewAI 恰恰把这些藏得太深，回放和定位都难。

**第二，版本迭代快、API 变。** CrewAI 是个很活跃的项目， `Agent` 、 `Task`  的参数名经常加加减减，老教程失效速度很快。照抄网上半年前的例子， `kickoff`  的返回结构可能都变了。

**第三，"魔法"太多，你失去控制权。** 自动 memory、自动 delegation（Agent 之间自动转交任务）、自动的 prompt 包装……这些便利的代价是：你控制不了每一轮喂给模型的上下文是什么、token 花在哪、流程的边界在哪。简单任务用它是杀鸡用牛刀，复杂任务又嫌它不够透明。

CrewAI 适合的场景：**想快速把"一群有角色的员工按流水线组织起来"跑通、不太在乎内部细节、愿意接受黑盒**——比如做内容生产的流水线（选题 → 写稿 → 审稿 → 排版）。一旦你要精确控制状态和成本，它就开始拖后腿。

## OpenAI Swarm：把「交接」放在中心

**一句话定位**：极简到极致的框架。整个库的核心就一个概念—— **handoff（交接）**。一个 Agent 通过"调用一个返回另一个 Agent 的函数"，把球传过去。全局只有一个共享状态  `context_variables` （一个 dict）。

它把哪件事放在中心？**交接**。这是四个框架里唯一把交接当一等公民来设计的。三件事对号入座：

- 交接 → handoff ，整个框架的灵魂。函数返回另一个 Agent，就是一次交接。
- 黑板 → context_variables ，一个薄薄的 dict，够用但很原始。
- 消息 → messages 列表 ，朴素到几乎没有封装。

最小例子：

```
from swarm import Swarm, Agent

def transfer_to_reviewer() -> Agent:
    # 交接函数：返回另一个 Agent，就是"把球传过去"
    return reviewer

coder = Agent(
    name="coder",
    instructions="你是程序员，写代码。写完调用 transfer_to_reviewer 交接。",
    functions=[transfer_to_reviewer],
)
reviewer = Agent(
    name="reviewer",
    instructions="你是代码审查员，审查代码并给出结论。",
)

client = Swarm()
resp = client.run(
    agent=coder,
    messages=[{"role": "user", "content": "写一个两数相加的函数 add(a, b)"}],
)
print(resp.messages[-1]["content"])
```

Swarm 的价值，是它用几十行的 API 就把"交接"这件事讲得明明白白—— **理解了 Swarm，你才算真正理解了上一篇那个  `recipient`  字段背后的思想**。但也正因为极简，它的翻车点也很直白：

**第一，太薄，生产没法直接用。** 没有持久化、没有 memory、没有重试、没有可观测性、没有流式……这些你都得自己补。它更像一个"把交接思想讲清楚的示范"，而不是一个能扛生产负载的框架。

**第二，context_variables 太原始。** 它就是个 dict，没结构、没版本号、没写入规则。上一篇我们花大力气给黑板加"版本号 + 乐观锁"，Swarm 的  `context_variables`  全都没有——并发一上来就乱，几个 Agent 同时改一份状态照样丢更新。

**第三，它已经基本停更了。** OpenAI 后来出了一个更完整的 **Agents SDK**（ `openai-agents-python` ），把 Swarm 的 handoff 思想接了过去，做成了生产可用的一版。Swarm 现在基本处于维护/归档状态。所以学 Swarm，学的是"handoff 这个思想"，而不是"把这个库当生产工具"——真要用，去看 Agents SDK。

## 收口：怎么选

拆完四个，回头看，它们其实是**同一套三件事，四种不同的封装重心**：

- LangGraph 把 状态 放大，图只是状态的流转轨迹
- AutoGen 把 对话 放大，状态退化成对话历史
- CrewAI 把 角色和任务 放大，把消息、状态、交接全藏进黑盒
- Swarm 把 交接 放大，状态和消息都压到最薄

理解了这层，"怎么选"就不再是背对比表，而是问自己一个问题：**我的任务，核心是"管好一份状态"、"让它们聊起来"、"组织一群角色"，还是"干净地把球传下去"？**

落到决策顺序上，我一般这么走：

- 任务有明确的流程、状态、需要持久化和回放 → LangGraph。它是四个里最工程化、最稳的，写代码/审代码这种有状态循环，它最顺手。
- 任务是"没有标准答案、靠多视角碰撞"的讨论 → AutoGen。但要提前接受 token 贵、收敛难、状态散的代价，并且先搞清楚版本。
- 想最快把"一群有角色的员工按流水线组织起来"、不介意黑盒 → CrewAI。适合内容生产这类相对宽松的流水线。
- 只想把"交接"这件事想清楚、快速验证一个多 Agent 想法 → Swarm（学思想），真上生产去看 OpenAI Agents SDK。

最后说一句能帮你把这四篇串起来的话：**上一篇我们手写的几十行骨架，其实就是"LangGraph 的 State + Swarm 的 handoff + AutoGen 的对话"这三样东西各取一点的极简合集。** 框架会换、API 会变、今天的主流明天可能就过气，但"消息、黑板、交接"这三件事不变。把这三件事吃透，你换任何框架都只是"换个写法"，而不是"从头再学一遍"。

下一篇，我们把这四篇的账一起结了：多 Agent 系统的那些坑——死循环、抢活、丢状态、成本失控——以及怎么用一套测试手段去防它们。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483978&idx=1&sn=d4cd285365def29fd107f60204675d68&chksm=f0e801fec79f88e8fa8a3397007e4aee398ca7ba354b40819367f22b5710f027562f837ab577
