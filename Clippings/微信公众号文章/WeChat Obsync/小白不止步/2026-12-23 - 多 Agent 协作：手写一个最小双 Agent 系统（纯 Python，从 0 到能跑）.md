---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483968&idx=1&sn=59077a553a970d9e2b926fb45b78e810&chksm=f1e660adb16b0836caa5120c1d5ff8bffe539862e9d9a96b4eb9746d83acac71e8858f574b1d"
title: "多 Agent 协作：手写一个最小双 Agent 系统（纯 Python，从 0 到能跑）"
account: "小白不止步"
published_at: "2026-12-23 12:46:54"
saved_at: "2026-12-24 12:33:16"
sync_id: "art_b017786be98e41d29f87360262fdc7e4"
parse_status: "ok"
---

# 多 Agent 协作：手写一个最小双 Agent 系统（纯 Python，从 0 到能跑）

> 🏷️ #Agent #多智能体 #AI工程

上一篇我们把四种协作模式讲完了——流水线、路由、主管-工人、群聊，各自"怎么搭、什么时候用、坑在哪"。但那些都还是骨架图。真到动手的时候，有个东西一直悬着没落地：**两个 Agent 到底怎么真的串起来，跑通一件事。**

这一篇，我们就写一个最小但完整的双 Agent 系统。纯 Python，不依赖任何框架，复制下来就能跑。写完这个，你对"消息怎么传、状态存哪、什么时候交接"这三个多 Agent 最核心的问题，会有切实的手感。

先定任务。

## 先定一个具体任务

选任务别选太花的，就用一个最朴素的：**一个 Agent 写代码，另一个 Agent 审代码**——coder 写一个函数，reviewer 审，审出问题就退回给 coder 改，改完再审，直到通过。

为什么选它？因为它小，却把多 Agent 系统的所有关键问题都逼出来了：

- coder 写出来的代码要 传给 reviewer，这是消息
- reviewer 审完要 交回 给 coder 改，这是交接
- 改了几轮、代码现在什么样、审到哪了，这些得 记在哪 ，这是状态
- 什么时候算完、会不会 审起来没完 ，这是终止和死循环

这四个问题解决了，换成什么任务、加几个 Agent，都是同一套骨架。所以别小看"写代码 + 审代码"，它是最合适的教学样板。

动手前，先把三个核心问题摊开：消息怎么传、状态存哪、什么时候交接。下面一个一个解决，每个都给代码。

## 1. 消息：先定一个统一的数据结构

多 Agent 系统里，Agent 之间**只能靠消息沟通**——没有共享内存里的直接函数调用，没有互相传返回值。所以第一步，是给"消息"定一个统一的结构：

```
from __future__ import annotations

from dataclasses import dataclass
from typing import Optional

@dataclass
class Message:
    sender: str                       # 谁发的
    content: str                      # 说了什么
    recipient: Optional[str] = None   # 交给谁；None 表示到此为止
    kind: str = "text"                # 消息类型：text / code / review / approve
```

四个字段，每个都有讲究：

-  `sender`  和  `recipient`  ：消息的来和去。 尤其  `recipient`  ，它是"交接"的载体 ——一条消息说"交给 coder"，系统就知道下一步该叫谁。
-  `content`  ：消息本体，一段文本。
-  `kind`  ：消息的类型。为什么要单独一个类型字段？因为接收方要 区别对待 ——  `code`  是要审的代码，  `review`  是要改的意见，  `approve`  是"通过了，收工"。类型字段让逻辑不用去 content 里瞎猜装的是什么。

有读者会想：就两个 Agent，我直接 A 调 B、B 调 A 不就行了，搞什么消息结构？——两个 Agent 确实能糊过去，但**一旦变成三个、四个，或者要加"记录每一步干了啥"的日志，这种直接互调会立刻拧成麻花**。消息结构是把"谁跟谁说话"从代码里抽出来，变成数据。数据可以记录、可以重放、可以审查，这是后面所有能力（调试、回放、单步重跑）的地基。

## 2. 状态：消息流和共享状态，要分开

很多人的第一版多 Agent，是把所有东西塞进一个  `list` ，边跑边 append。能跑，但会越来越乱。更好的做法是**拆成两个东西**：

- 消息流（history） ：  `list[Message]`  ，完整的沟通记录，谁在什么时候说了什么，一字不漏。它负责**"发生过什么"**。
- 共享状态（state） ：一个  `dict`  或  `dataclass`  ，只放 当前工作的关键结果 ——代码写到哪版了、审到第几轮了。它负责**"现在是什么样"**。

为什么一定要分开？因为两者的用途完全不同：

- 调试时，看 history ，重放"这两个 Agent 是怎么一路聊过来的"
- 做决策时（比如判断"是不是该停了"），看 state ，它干净、结构化，一眼就知道进度
- 而 state 里 不该有 的，是那些冗长的中间对话——那些留在 history 里，别来污染 state

一句话：**history 是流水账，state 是工作台。** 流水账负责可追溯，工作台负责好判断。

## 3. 交接：谁把球传给谁

"交接"听着玄，落到代码上其实只有一件事：**一个 Agent 处理完消息后，返回的下一条消息的  `recipient`  指向谁。**

- reviewer 审完，发现有问题 → 返回  `recipient="coder"`  ，把球传回去改
- reviewer 审完，觉得 OK → 返回  `recipient=None`  ，表示"没有下一家了，收工"

所以整个系统最核心的动作，就是一个循环：

- 从邮箱里取出一条消息
- 找到  `recipient`  指向的那个 Agent
- 让它处理，产出回复消息
- 回复的  `recipient`  不是 None，就把它塞回邮箱

这个"邮箱循环"，就是多 Agent 系统的心脏。

## 4. 完整的循环：一个能跑的邮箱

把前面三样拼起来，就是一个完整的最小运行时：

```
from __future__ import annotations

from dataclasses import dataclass
from typing import Callable, Optional

# ============ 1. 消息 ============
@dataclass
class Message:
    sender: str
    content: str
    recipient: Optional[str] = None
    kind: str = "text"

# ============ 2. 模型调用（mock 版，无 key 直接跑） ============
REVIEWS = iter([
    "有问题：没有校验参数类型，传字符串会报错。",
    "有问题：报错信息不够友好，用户看不懂。",
    "通过：代码正确，可以合并。",
])
VERSIONS = iter(["v1", "v2", "v3"])

def llm(system: str, prompt: str) -> str:
    """mock：不调真实模型，按角色返回固定结果，让流程完整跑一遍。"""
    if "审查" in system:
        return next(REVIEWS)
    return f"def add(a, b):\n    return a + b  # {next(VERSIONS)}\n"

# ============ 3. Agent ============
@dataclass
class Agent:
    name: str
    system_prompt: str
    handle: Callable   # (msg, state, history) -> Message

# ============ 4. 运行时：邮箱循环 ============
def run(task: str, agents: dict, max_steps: int = 20) -> dict:
    state: dict = {"task": task, "code": "", "review": "", "iteration": 0}
    history: list[Message] = []
    mailbox: list[Message] = [Message(sender="user", content=task, recipient="coder")]

    step = 0
    while mailbox and step < max_steps:
        step += 1
        msg = mailbox.pop(0)
        reply = agents[msg.recipient].handle(msg, state, history)
        history.append(reply)
        if reply.recipient:            # 还有下一家 → 交接
            mailbox.append(reply)
    return state
```

然后是两个 Agent 的  `handle` ——它们各自接收消息、读状态、调模型、产出带  `recipient`  的回复：

```
def coder_handle(msg: Message, state: dict, history: list) -> Message:
    # 有审查意见就按意见改，否则写新代码
    if state["review"]:
        prompt = f"现有代码：\n{state['code']}\n\n审查意见：\n{state['review']}"
    else:
        prompt = f"任务：\n{state['task']}"
    state["code"] = llm("你是程序员，写简洁正确的 Python 代码。", prompt)
    state["iteration"] += 1
    return Message(sender="coder", content=state["code"], recipient="reviewer", kind="code")

def reviewer_handle(msg: Message, state: dict, history: list) -> Message:
    state["review"] = llm("你是代码审查员，找 bug、给意见。", f"代码：\n{state['code']}")
    if "通过" in state["review"]:
        return Message(sender="reviewer", content=state["review"], recipient=None, kind="approve")
    return Message(sender="reviewer", content=state["review"], recipient="coder", kind="review")

agents = {
    "coder": Agent("coder", "写代码", coder_handle),
    "reviewer": Agent("reviewer", "审代码", reviewer_handle),
}

result = run("写一个两数相加的函数 add(a, b)", agents)
print(result["code"])
```

（注：这里  `llm`  是 mock，为了让没配 API key 的人也能复制就跑。真正的模型调用放到下一节换掉，接口不动。）

## 跑起来看，每一步发生了什么

把上面代码存成一个文件跑一遍，邮箱循环走了 6 步：

```
[step 1] user -> coder     （text）     用户给 coder 派活
[step 2] coder -> reviewer （code）     coder 写完，交给 reviewer 审
[step 3] reviewer -> coder （review）   审出"没校验类型"，退回给 coder
[step 4] coder -> reviewer （code）     coder 改完，再交
[step 5] reviewer -> coder （review）   又审出"报错信息不友好"，再退回
[step 6] coder -> reviewer （code）     coder 再改，交回去
```

最后 reviewer 那一步， `llm`  吐出"通过"，于是  `reviewer_handle`  返回  `recipient=None` ，邮箱空了，循环结束。最终代码是改了三版的  `v3` ， `iteration`  记的是 3。

看这 6 步，三个东西各司其职，很清楚：

- 消息 在  `mailbox`  和  `history`  里流转，谁发给谁一目了然
- 状态  `state["code"]`  、  `state["review"]`  每轮被覆盖更新，始终是"最新版"
- 交接 完全由  `recipient`  驱动——coder 永远交 reviewer，reviewer 要么交回 coder、要么交  `None`  收工

这套骨架跑通后，会发现一件有意思的事：**换任务、加 Agent，不用改  `run`  循环，只需要加  `handle` 、往  `agents`  里注册。** 运行时是通用的，业务逻辑在  `handle`  里。这个"分离"，是多 Agent 系统能长大的前提。

## 接真实模型：只换一个函数

上面  `llm`  是 mock。要接真的，把  `llm`  换成下面这个，其余代码一行不动：

```
from openai import OpenAI

client = OpenAI()   # 读 OPENAI_API_KEY；也可传 base_url 接 DeepSeek 等

def llm(system: str, prompt: str) -> str:
    resp = client.chat.completions.create(
        model="gpt-4o-mini",   # 随便换个便宜模型都行
        messages=[
            {"role": "system", "content": system},
            {"role": "user", "content": prompt},
        ],
    )
    return resp.choices[0].message.content
```

装个  `openai`  就能跑： `pip install openai` 。

**为什么把  `llm`  单独抽成一个函数？** 这是刻意的。多 Agent 系统的编排逻辑（消息、状态、交接）和"模型怎么被调用"是两件事，把它们耦合在一起，换模型、加 mock、做单测都会很痛苦。抽出来后，用 mock 测编排逻辑，用真实模型跑生产，互不干扰。下一篇讲"通信与共享记忆"时，这个  `llm`  抽象还会继续被用到。

## 几个不处理就会翻车的坑

骨架跑通了，但离"能用"还差几件事。这几点是真实系统里翻车率最高的：

**第一，死循环。** reviewer 要是个较真的模型，可能永远觉得"还能再改改"，两个 Agent 来回传个没完。上面  `max_steps=20`  是第一道保险——到上限强制停。但这只是兜底，更该做的是让 reviewer 的"通过"判定更明确：比如要求它输出结构化的  `通过/不通过`  字段，而不是在自然语言里猜"通过"两个字。上一篇讲主管模式时提过， `is_done`  要显式，这里同理。

**第二，上下文膨胀。** 现在的  `handle`  里，coder 每次只把"现有代码 + 最新意见"喂给模型，没把完整 history 全塞进去。这是对的—— **多 Agent 比单 Agent 更容易上下文爆炸**，因为每一轮都可能叠加历史。真实做法是：能传"最新状态"就别传"完整流水账"，history 只用来记录和调试，不参与每次推理。

**第三，状态要能落盘、能重跑。** 我们的 state 只是内存里的 dict，程序一崩就没了。真实系统里，state 至少应该能序列化（存 JSON），这样：哪一步崩了，能把 state 和 history 存下来，**从崩的那一步单独重跑**，而不是从头再来；出了 bug，能把整个轨迹回放，看两个 Agent 在哪一步想岔了。

**第四，交接目标会丢。** `agents[msg.recipient]`  这行，如果  `recipient`  写错名字（比如 coder 拼成 cooder），直接 KeyError。Agent 一多，"交接给一个不存在的 Agent"这种 bug 很常见。至少要有个兜底—— `recipient`  不在 agents 里就报一个清晰的错，而不是崩得莫名其妙。

这四点，前两点是"跑起来之前的红线"，后两点是"跑起来之后的工程债"。下一篇我们专门讲"通信与共享记忆"，会把前两点的解法（消息怎么不膨胀、状态怎么一致）展开。

到这里，一个最小但完整的双 Agent 系统就写完了。它只有几十行，却把多 Agent 最核心的三件事——消息、状态、交接——都装了进去。把这套骨架吃透，下一篇再去聊更复杂的通信方式和共享记忆，就是在这个地基上往上加楼层，而不是另起炉灶。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483968&idx=1&sn=59077a553a970d9e2b926fb45b78e810&chksm=f1e660adb16b0836caa5120c1d5ff8bffe539862e9d9a96b4eb9746d83acac71e8858f574b1d
