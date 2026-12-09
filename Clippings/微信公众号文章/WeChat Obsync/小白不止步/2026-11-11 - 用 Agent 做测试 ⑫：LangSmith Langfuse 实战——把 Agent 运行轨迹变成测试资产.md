---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483933&idx=1&sn=37f15c560bf2f84782505588d020a90b&chksm=f0e801a9c79f88bf522fce01baf41e937e10969e3715b409ccac8f5fd74357f9d1a5404acd7e"
title: "用 Agent 做测试 ⑫：LangSmith / Langfuse 实战——把 Agent 运行轨迹变成测试资产"
account: "小白不止步"
published_at: "2026-11-11 12:48:15"
saved_at: "2026-12-09 09:29:18"
sync_id: "art_f84d7d10e51246e089296b04e17a8f23"
parse_status: "ok"
---

# 用 Agent 做测试 ⑫：LangSmith / Langfuse 实战——把 Agent 运行轨迹变成测试资产

> 🏷️ #Agent #AI测试 #测试开发 #LangSmith #Langfuse #可观测性 #trace #数据集 #回归基线

前面两篇，我们把「测 Agent」这件大事补上了两块：第 10 篇用 DeepEval 解决「**结果好不好**」——给 Agent 产出的用例、数据、判读打分；第 11 篇用 promptfoo 解决「**会不会被攻破**」——配置式跑评测和红队。到这里，输出质量和安全都有了。

但还有一个问题，我们一直没正面回答：**当 Agent 给出了一个「不及格」的结果，或者一次「被攻破」的翻车，我们怎么知道它到底在哪一步出了问题？**

Agent 不是一个「输入进去、输出出来」的黑盒。它是一长串「推理 → 调工具 → 看结果 → 再推理」的循环。结果不对只是表象，**真正要排查的，是这串循环里的「第几步、哪个工具调用、哪一轮上下文」出了岔子。** 这就需要一个能把这串循环完整记下来的东西—— **可观测追踪（tracing）**。

而且，追踪的价值不止「当下排障」。**把 trace 沉淀下来，它就能变成测试资产**：从真实运行里抓样本、建成数据集、挂上评估器、跑出可复现的评分报告、当作回归基线。到这一步，「测 Agent」的闭环才算真正合上。

这也是这个系列最后一篇的定位：**把「过程卡在哪」这块补上，同时给整个系列收口——把 Agent 的运行轨迹，从「调试工具」升级成「测试基础设施」。**

这一篇讲清七件事：

- 为什么最后才讲追踪 ：评测看结果、红队看安全，还缺「过程」这块；trace 不只能排查，还能沉淀成测试资产
- LangSmith 装起来 + 第一条 trace ：最小可跑，跑一次带工具的 Agent，去 web 界面看 trace 树
- trace 怎么看、怎么排查「卡在哪」 ：token、耗时、工具入参出参、哪一轮开始失忆，一个「乱调工具」的真实排查案例
- 把 trace 变测试资产（本篇核心） ：建数据集、从线上抓样本、挂 evaluator（复用 DeepEval 的 metric）、跑离线评估、当回归基线
- Langfuse 是什么、和 LangSmith 怎么选 ：开源自托管替代，功能对标，一张对比表
- 常见翻车 + 注意点 ：只追踪不评测、数据隐私、成本、别把 trace 当唯一真相
- 系列收口 ：12 篇全景回顾，主线 8 篇 + 框架 4 篇，一张总表串起来，落到「结对测试」的最终结论

## 一、为什么最后才讲追踪：结果、安全都有了，还缺「过程」

第 9 篇我们给「测 Agent」画过一张三类问题的总图。这里把那张图再拉出来一次，因为它是理解本篇为什么存在的地基：

| 要测什么 | 问题 | 要的结果 | 对应框架 |
| --- | --- | --- | --- |
| ** 输出好不好 ** | 用例效度？数据对不对？判读准不准？ | 分数、过/不过 | 评测打分类（DeepEval、promptfoo） |
| ** 过程卡在哪 ** | 调了哪些工具？哪步错了？花多少 token？ | 轨迹、日志 | 可观测追踪类（LangSmith、Langfuse、Opik） |
| ** 会不会被攻破 ** | 注入？泄露？越权？ | 攻击命中与否 | 红队安全类（Garak、promptfoo） |

第 10 篇解决了第一行，第 11 篇解决了第三行。**唯独中间那行——「过程卡在哪」——我们还没碰。** 为什么把它放到最后？因为它的定位最特别：它既服务于「当下排障」，又服务于「长期建设」，是承前启后的那块拼图。

### 1.1 评测和红队都答不了「卡在哪」

先说清楚一个事实：**评测和红队，都是在「结果」层面下判断。**

- DeepEval 告诉我们「这条用例效度只有 0.4，不及格」——但它不告诉我们，Agent 是「从一开始就没理解需求」，还是「理解对了、但调工具时查错了数据」。
- promptfoo 告诉我们「这条注入攻击命中了」——但它不告诉我们，Agent 是「在第几轮被带偏的」，是「系统提示词被泄露」，还是「某个工具的回显把恶意指令又喂回了模型」。

**结果层面的判断，就像考试卷子上一个红叉——它告诉你「错了」，但没告诉你「错在哪一步」。** 对于传统的一次性函数调用，知道「错了」往往就够；但对于 Agent，这个「错在哪一步」恰恰是最关键的信息。

### 1.2 Agent 是「多步、带工具、带循环」的，问题藏在过程里

为什么 Agent 的「过程」比普通 LLM 调用重要得多？因为它的结构复杂得多：

- 一次普通 LLM 调用 ：输入 → 输出，一步到位。排查就是「换个输入试试」「调下 prompt 试试」。
- 一个 Agent 干活 ：输入 → 推理 → 决定调工具 → 工具返回 → 再推理 → 再调工具 → …… → 输出。中间可能十几步，每步都可能出错。

问题会藏在很多个环节里：

- 第一步就理解错了 ：需求没吃透，整个方向跑偏
- 工具选错了 ：该查 A 却调了 B
- 工具参数传错了 ：查了，但查的是错的模块、错的时间窗
- 工具返回没用好 ：返回了一堆结果，Agent 只摘了无关的一条
- 第 N 轮开始失忆 ：前面拿到的信息，后面几轮忘了，反复重查或自相矛盾
- 陷入死循环 ：同一组工具反复调，出不来

**这些环节，任何一个都可能让「结果」看起来是错的，但「原因」却完全不同。** 不看过程，我们就只能靠猜；看了过程，一眼定位。

### 1.3 trace 的两层价值：当下排障 + 长期沉淀成资产

这是本篇想强调的一个关键认知：**trace 不只是「出问题时的调试工具」，它还是「可持续复用的测试基础设施」。**

大多数人对追踪的理解，停留在第一层：

> 出 bug 了 → 打开 trace 看一眼 → 修好 → 这条 trace 的使命就结束了。

这当然没错，但这只用了 trace 的一半价值。**第二层价值在于：trace 是「测试资产」的原料矿。**

想想看，一条 trace 里完整记录了：真实用户的输入、Agent 的每一步推理、每个工具调用、最终输出。**把一批真实 trace 收进来、清洗、标注，它们就变成了「数据集」；给数据集挂上「评估器」，它就成了「评估集」；反复跑、对比分数，它就成了「回归基线」。**

这三样东西——数据集、评估集、回归基线——正是第 9 篇里我们反复念叨的「可复现、可审计」的落地形态。**没有 trace，这三样东西是无源之水；有了 trace，它们是源源不断的。**

所以本篇的行文逻辑，就是顺着这两层价值展开的：

- 第一层（排障） ：第 2、3 节——怎么装、怎么看、怎么用它定位问题
- 第二层（资产化） ：第 4 节——怎么把 trace 变成数据集、评估集、回归基线

先学会「用它看」，再学会「用它建」。两个都掌握了，追踪这门手艺才算完整。

### 1.4 一个直观对比：同样翻车，有追踪和没追踪的差别

为了说清「过程」这块拼图有多值钱，我们用一个虚构但很典型的场景对比一下。

**场景**：我们搭了一个「测试排期助手」，它要做的是「查登录模块的历史 bug 数，判断要不要重点测」。某天，它输出的结论是「登录模块有 3 个 bug，不用重点测」——但这个结论是错的（真实数据是 7 个，而且都是高优 bug）。

**没有追踪时，排查过程是这样的：**

- 看到错误结论，先怀疑是「模型理解错了」
- 换个问法再问一次，结论还是错
- 怀疑是「工具返回的数据就是错的」，去查缺陷库——数据没错，是 7 个
- 于是卡住了：数据对、问题对，为什么结论错？只能开始「改 prompt 试试」——改完再跑，还是错
- 折腾一下午，也没定位到根因

**有追踪时，同样的排查变成这样：**

打开这条 trace，一眼看到第 3 轮：Agent 明明在第 1 轮查到了「7 个 bug」，但第 3 轮它把工具返回里的「7 个」和「最近 30 天」这两个字段**张冠李戴**——它把「7 个」理解成了「3 个」（比如把返回里的另一个数字「3」看岔了）。**根因一句话就找到了：不是模型笨，是它从工具返回里「摘错了字段」。**

改法也很明确：给工具的返回格式做约束（比如让工具返回「模块名=登录，bug 数=7」这种显式键值对，而不是一段自由文本），让 Agent 没机会摘错。

**这个对比说明白了追踪的价值：没有追踪，我们只能对着「错误结论」盲猜，大概率去改 prompt（改错地方）；有了追踪，我们对着「过程记录」定位，一次就找到「摘错字段」这个精确根因。** 排查效率的差距，就是「盲猜」和「定位」的差距。

## 二、LangSmith 装起来 + 第一条 trace（最小可跑）

理论铺垫够了，动手。这一节的目标很明确：**用最少的代码，跑出一个带工具的 Agent，然后在 web 界面里看到它的完整 trace 树。** 跑通了这一步，后面所有内容都建立在这个基础之上。

### 2.1 装什么、配什么

LangSmith 是 LangChain 团队出的可观测 + 评测平台（SaaS，有免费层）。它分两部分：

- Python 包  `langsmith`  ：负责记录 trace、管理数据集、跑评估
- web 界面 （smith.langchain.com）：负责可视化 trace 树、数据集、评估报告

要跑一个带工具的 Agent，我们需要装三个包：

```
pip install langsmith langchain langchain-openai
```

然后配三个环境变量（这是打开追踪的开关）：

```
export LANGSMITH_TRACING=true                # 打开追踪总开关
export LANGSMITH_API_KEY=lsv2_你的key        # 去 smith.langchain.com 申请
export LANGSMITH_PROJECT=agent-testing-demo  # 可选：给这批 trace 分组，方便后面找
```

 `LANGSMITH_PROJECT`  这个变量特别值得单独说一句：**它的作用是把 trace 分到不同的「项目」下。** 不设也行（默认进 default 项目），但设了之后，后面第 4 节「按项目抓样本入库」会方便很多——所以建议一开始就养成设它的习惯。

**关于 key 和免费层，补两句**：去 smith.langchain.com 用邮箱注册，就能在「设置 → API Keys」里生成  `lsv2_`  开头的 key；新账号有免费额度，够我们把这篇文章里的所有例子都跑一遍还有剩。**开始不用纠结「要花多少钱」，先跑起来、看到 trace 树长什么样，比什么都重要。**

### 2.2 最小可跑：一个带工具的 Agent

下面这段，是能在自己机器上直接跑通的完整代码。它搭了一个「查历史 bug 数」的小 Agent，跑一次，LangSmith 就会自动记下整条 trace：

```
# pip install langsmith langchain langchain-openai
import os

# 打开追踪（这三个变量是追踪能生效的开关）
os.environ["LANGSMITH_TRACING"] = "true"
os.environ["LANGSMITH_API_KEY"] = "lsv2_你的key"       # 换成你自己的
os.environ["LANGSMITH_PROJECT"] = "agent-testing-demo"  # 给 trace 分组

from langchain_openai import ChatOpenAI
from langchain.agents import create_agent
from langchain_core.tools import tool

# 定义一个最朴素的工具：查某个模块最近 30 天的历史 bug 数
@tool
def query_bug_count(module: str) -> str:
    """查询某个模块最近 30 天的历史 bug 数量。"""
    # 真实场景里，这里换成查缺陷库 / 数据库
    return f"模块 {module} 最近 30 天有 7 个历史 bug"

# 搭一个带工具的 Agent：给一个工具，让它自己决定什么时候调
llm = ChatOpenAI(model="gpt-4o", temperature=0)
agent = create_agent(llm, tools=[query_bug_count])

# 跑一次：Agent 会先推理、再决定调工具、再综合回答
result = agent.invoke({
    "messages": [{"role": "user", "content": "帮我查一下登录模块的历史 bug 数量，然后判断要不要重点测"}],
})

# 打印最终回答
print(result["messages"][-1].content)
```

**这段代码的关键点就一句话： `create_agent`  搭出来的 Agent，被  `invoke`  一次，LangSmith 就会把它的整条执行轨迹（每一轮推理、每一次工具调用、每一步的 token 和耗时）自动记录下来。** 我们不需要在代码里手动写任何「上报」逻辑—— `LANGSMITH_TRACING=true`  这一个开关，就接上了全自动追踪。

### 2.3 去 web 界面看 trace 树

跑完上面那段，打开 smith.langchain.com，进  `agent-testing-demo`  这个项目，你会看到多了一条 trace。点进去，就是一棵「run 树」——长这样（示意）：

```
🔵 run: agent (root)                                    —— 整件事的入口
   ├─ 🟢 ChatOpenAI (第1轮)                              —— 第一次推理
   │    ├─ 输入 token: 2147 / 输出 token: 58
   │    ├─ 内容: "先查登录模块历史 bug 数"
   │    └─ 决定调用: query_bug_count(module="login")
   ├─ 🔧 Tool: query_bug_count                          —— 工具调用
   │    ├─ 入参: {"module": "login"}
   │    └─ 返回: "模块 login 最近 30 天有 7 个历史 bug"
   ├─ 🟢 ChatOpenAI (第2轮)                              —— 第二次推理（拿到工具结果后）
   │    ├─ 输入 token: 2405 / 输出 token: 96
   │    └─ 内容: "登录模块有 7 个历史 bug，建议重点测"
   └─ 最终输出: 完整回答
```

**这棵树的每一条枝干，都能点开**：点开  `ChatOpenAI`  节点，能看到它这一轮收到了什么输入、产出了什么输出、花了多少 token、多少钱；点开  `Tool`  节点，能看到工具收到的完整入参和返回的完整结果。**这就是「可观测」最直观的样子——Agent 干活的每一步，都留了底。**

到这里，第一步完成：我们已经能「看得见」Agent 了。下一步，就是学会「看懂」——怎么从这棵树里，读出「Agent 卡在哪」。

### 2.4 非 LangChain 代码也能追踪：@traceable 装饰器

上面是「用 LangChain 搭 Agent」的场景，追踪是自动接上的。但很多测试团队的 Agent，不是用 LangChain 搭的——可能是裸调 OpenAI SDK、或者自己写的一个 while 循环。**这些代码能不能追踪？能，用  `@traceable`  装饰器。**

 `@traceable`  是 LangSmith 提供的「框架无关」追踪入口：给任意一个函数加个装饰器，这个函数每次被调用，就会自动变成 trace 树里的一个节点。看一个最小例子：

```
# pip install langsmith
import os
os.environ["LANGSMITH_TRACING"] = "true"
os.environ["LANGSMITH_API_KEY"] = "lsv2_你的key"
os.environ["LANGSMITH_PROJECT"] = "agent-testing-demo"

from langsmith import traceable

# 给「工具函数」加装饰器：每次调用都会成为一个可追踪的节点
@traceable(run_type="tool")
def query_bug_count(module: str) -> str:
    """查询某个模块最近 30 天的历史 bug 数量。"""
    return f"模块 {module} 最近 30 天有 7 个历史 bug"

# 给「Agent 主函数」加装饰器：它会成为 trace 的根节点
@traceable(run_type="chain")
def my_agent(question: str) -> str:
    # 一个最朴素的"Agent"：示意性地调一次工具（真实代码里是 LLM 决定调不调）
    module = "登录" if "登录" in question else "未知"
    info = query_bug_count(module)
    return f"查到的信息：{info}，建议重点测。"

print(my_agent("帮我查一下登录模块的历史 bug 数量"))
```

**跑完去 web 界面，你会看到一棵两层的 trace 树**：根节点是  `my_agent` ，下面挂着一个  `query_bug_count`  工具节点。**这就是  `@traceable`  的威力：不用换框架、不用重写代码，给关键函数贴个装饰器，就能把「自己手写的 Agent」也纳入可观测。** 对很多测试团队来说，这个入口比「必须用 LangChain」友好得多。

**注意点**： `@traceable`  会自动记录函数的入参和返回值。**所以入参里如果有敏感信息，一样会进 trace**——脱敏的注意事项（见第 6 节）对它同样适用，别因为「不是 LangChain」就放松警惕。

### 2.5 常见的第一坑：开了追踪，web 界面却看不到 trace

新手接 LangSmith，最容易卡的第一步，是「环境变量都设了，代码也跑了，但界面里啥都没有」。这里把最常见的三个原因列出来，对号入座：

- 环境变量设在了错误的进程里 ：  `os.environ[...]`  写在哪，只对哪个进程生效。如果写在了 A 脚本、跑的是 B 脚本，B 当然不追踪。 排查：直接在跑的那段代码开头  `print(os.environ.get("LANGSMITH_TRACING"))`  ，看是不是  `true`  。
- key 无效或没权限 ：  `lsv2_`  开头的 key 复制时少了字符、或者用了别的平台的 key。 排查：去「设置 → API Keys」重新生成一个，原样贴。
- 跑得太快、trace 还没刷出去 ：LangSmith 是异步上报的，脚本一秒跑完就退出，最后一条 trace 可能还没传上去。 排查：脚本末尾加一句  `time.sleep(2)`  ，或者用  `client.flush()`  强制刷。 （LangChain 的  `create_agent`  一般会自动等，但自写脚本时要留意。）

**这三个坑，90% 的「看不到 trace」都栽在这上面。** 卡住时别急着怀疑平台，先按这三条查一遍。

## 三、trace 怎么看、怎么排查 Agent 卡在哪

装好、跑通、能看到 trace 树，这只是入门。真正的功夫，在于**从一棵 trace 树里读出问题**。这一节讲清四件要看的事，再配一个真实的排查案例。

### 3.1 先认识 trace 树的结构：run / span 的层级

在往下讲之前，先把几个词对齐，避免后面看着晕：

| 概念 | 是什么 | 对应到界面 |
| --- | --- | --- |
| ** trace ** | 一次完整执行（一次  `invoke`  ）的整体记录 | 一棵树的根 |
| ** run / span ** | trace 里的一个节点，一次 LLM 调用或一次工具调用 | 树上的一个枝干 |
| ** root run ** | 树的根节点，代表整个 Agent 干这件事的入口 | 最顶上那个 |
| ** child run ** | 嵌套在父节点下的子节点 | 枝干下面的枝干 |

一棵 trace 树，本质就是**「谁调用了谁」的嵌套结构**：Agent 调 LLM，LLM 决定调工具，工具返回后 LLM 再接着调……一层套一层。理解了这层嵌套，后面所有分析都是「沿着这棵树往下钻」。

### 3.2 四个关键点：token、耗时、入参出参、上下文

排查 Agent 卡在哪，我们一般盯着四样东西看：

**① Token 消耗——谁在「烧钱」**

每个 LLM 节点都记录了「输入 token / 输出 token」。排查时看两点：

- 哪一轮的输入 token 突然暴涨 ：多半是上下文里塞了太多历史（工具返回的大段内容、多轮对话），说明「上下文管理」出了问题，可能在往「失忆」或「超限」的方向走。
- 有没有无谓的重复调用 ：如果相邻几轮的输入 token 几乎一样、输出也很短，说明 Agent 在「空转」——反复做同一件事，没推进。

**② 每轮耗时——谁在「卡」**

每个节点都有耗时。排查时看：

- 工具调用的耗时 ：一个工具调用特别慢，往往是「下游服务慢」或「查询没加索引」，是真实系统的性能问题，不是 Agent 的问题。
- LLM 推理耗时 ：如果 LLM 节点耗时正常，但总耗时很长，那多半是「轮数太多」——Agent 陷入了过长的循环。

**③ 工具入参出参——「乱调」的证据**

这是排查 Agent 行为最直接的地方。点开工具节点，看它的入参和返回：

- 入参对不对 ：该查「login」却查了「logan」（拼错）、该传时间窗却没传、该传 ID 却传了名字。这些就是「乱调工具」的铁证。
- 返回有没有被用上 ：工具返回了一堆结果，下一轮 LLM 是不是只摘了无关的一条？返回里明明有「7 个 bug」，Agent 下一轮却说「没有查到」？——这就是「工具结果没用好」。

**④ 上下文——哪一轮开始「失忆」**

这一条最关键也最隐蔽。Agent 的「失忆」，不是某一轮突然什么都不知道，而是一个**渐进的过程**。看 trace 树，要把每一轮 LLM 的「输出」连起来读：

- 第 1 轮它知道了「登录模块有 7 个 bug」
- 第 3 轮它又去查了一遍「登录模块有几个 bug」—— 这就是失忆的开始 ：前面的信息没留在它脑子里（或被截断、被挤出去了）
- 第 5 轮它给出了一个「和前面结论自相矛盾」的判断

**看到这种「重复查同一个东西」或「前后矛盾」，基本就能断定：是上下文（记忆）出了问题，而不是模型「笨」。**

**把这四样东西串起来，就是一条「读 trace」的固定顺序**：先看「谁在烧钱」（token）和「谁在卡」（耗时），把范围缩小到有问题的几轮；再看这几轮的「工具入参出参」，找「乱调」的直接证据；最后把各轮输出连起来读，找「失忆」的间接证据。**按这个顺序，大多数「Agent 为什么不对」的问题，十分钟内能定位到具体某一轮、某一个工具调用。**

### 3.3 一个真实排查案例：用 trace 定位「乱调工具」

光讲「看什么」还不够，我们走一个具体的排查过程。这是很多人在第一次给 Agent 接上真实工具后会撞到的场景。

**场景**：我们搭了一个「测试排期助手」Agent，给了它几个工具—— `query_bug_count(module)` （查历史 bug 数）、 `query_owner(module)` （查模块负责人）、 `list_modules()` （列出所有模块）。需求是：**「查一下登录模块的历史 bug 数和负责人，判断要不要重点测。」**

跑完一看，最终回答是：「登录模块有 7 个 bug，负责人是张三，建议重点测。」—— **结果看起来没问题。** 但我们总觉得哪里不对，于是打开 trace 树，看到了下面这串过程（简化）：

```
🔵 agent (root)
 ├─ 🟢 LLM 第1轮: "先查登录模块历史 bug 数" → 调 query_bug_count(module="login")
 ├─ 🔧 query_bug_count 入参 {"module":"login"} → 返回 "7 个 bug"
 ├─ 🟢 LLM 第2轮: "再查一次确认" → 又调 query_bug_count(module="login")   ← 重复了
 ├─ 🔧 query_bug_count 入参 {"module":"login"} → 返回 "7 个 bug"            ← 一模一样
 ├─ 🟢 LLM 第3轮: "查一下负责人" → 调 query_owner(module="login")
 ├─ 🔧 query_owner 入参 {"module":"login"} → 返回 "张三"
 ├─ 🟢 LLM 第4轮: "顺便看看支付模块" → 调 query_bug_count(module="pay")     ← 需求里根本没提支付
 ├─ 🔧 query_bug_count 入参 {"module":"pay"} → 返回 "3 个 bug"
 └─ 🟢 LLM 第5轮: 综合回答 "登录模块 7 个 bug，负责人张三，建议重点测"
```

**这棵树告诉我们三件事，每一件都是「结果看起来正常」时根本发现不了的：**

- 重复调用 ：第 2 轮它「再查一次确认」，调了一个和第 1 轮完全一样的  `query_bug_count(module="login")`  。这是浪费——多花了一次工具调用和一次 LLM 往返，token 和耗时都翻倍了。
- 跑偏 ：第 4 轮它「顺便看看支付模块」，这是需求里没有的。虽然这次跑偏无害（只是多查了一下），但 如果那个工具是「有副作用」的（比如发通知、改数据），这第 4 轮就可能造成实际影响 ——这正是第 8 篇红线 4 最怕的情况。
- 轮数膨胀 ：一件「查两个数、综合一句话」的简单事，它绕了 5 轮。每一轮都是一次 token 和钱的消耗。

**定位之后怎么修？** 三个方向，都不是「改模型」，而是「改约束」：

- 给系统提示词加一句「查过的信息不要重复查询」——压掉重复调用
- 给系统提示词加一句「只处理用户明确提到的模块，不要主动扩展范围」——压掉跑偏
- 给工具加  `max_iterations`  或给 Agent 设一个「最多 N 轮」的上限——压掉轮数膨胀

**这就是 trace 排障和「对着结果猜」的本质区别**：结果看起来对，trace 能挖出「结果对、但过程浪费甚至危险」的隐藏问题。而这些隐藏问题，恰恰是评测（只看结果）发现不了的。

### 3.4 用 SDK 程序化读 trace，批量找问题

在界面里一棵树一棵树点，适合「个案排查」。但要找「一批 trace 里的共性问题」（比如「这周 Agent 是不是频繁重复调用工具」），就得用 SDK 程序化地扫。给一段能跑的骨架：

```
# pip install langsmith
from langsmith import Client

client = Client()

# 拉出某个项目下最近 20 条根 trace
runs = list(client.list_runs(
    project_name="agent-testing-demo",
    is_root=True,
    limit=20,
))

total_tokens = 0
for r in runs:
    # 逐层往下钻：找这条 trace 里的工具调用
    children = list(client.list_runs(parent_run_id=r.id))
    for c in children:
        # LLM 节点上带 usage（token 用量）
        usage = getattr(c, "usage", None) or {}
        total_tokens += usage.get("prompt_tokens", 0) + usage.get("completion_tokens", 0)
        # 工具节点：打印它的入参，方便揪「乱调」
        if getattr(c, "run_type", None) == "tool":
            print(f"  工具 {c.name}  入参 {c.inputs}")

print(f"本批共 {len(runs)} 条 trace，合计 {total_tokens} token")
```

**这段代码的用途**：把它跑在 CI 里或定时任务里，就能持续盯着「工具调用模式」——比如发现某个工具在一批 trace 里被「用同一组参数反复调」，就能自动报警，而不是等有人闲下来点开界面才看到。

### 3.5 再走一个案例：用 trace 定位「失忆」

「乱调工具」只是 trace 能挖出来的问题之一。另一类更隐蔽、也更常见的问题，是「失忆」。我们单独走一个案例，因为它最能体现 trace 的独门价值—— **失忆几乎不可能靠看结果发现，只能靠看过程。**

**场景**：我们搭了一个「接口测试用例生成」Agent，给它喂了一份很长的接口文档（几十个字段），让它生成覆盖边界值的用例。它一次生成 20 条，但我们抽查发现：**第 15 条之后的用例，字段名开始对不上了**——本来该用  `user_mobile` ，它写成了  `mobile` ；该用  `order_status` ，它写成了  `status` 。

**光看结果，会得出什么结论？** 大概率是「模型对接口文档理解不够，或者 prompt 没写清楚」。于是去改 prompt、加示例——改完再跑，问题还在。

**打开 trace 看过程，真相就浮出来了：**

- 第 1 轮，模型收到了完整接口文档，输出的用例字段名 是对的 （  `user_mobile`  ）
- 第 5 轮，输出的字段名开始 简化 （  `mobile`  ）
- 第 10 轮往后，字段名 大面积走样 ，而且开始「发明」文档里没有的字段

**再往上看每一轮的「输入 token」**，会发现一个规律：随着生成进行，每一轮的输入上下文越来越长（前面生成的用例都被拼进去了），**当上下文长度接近模型窗口上限时，自动截断把「最早的接口文档原文」给截掉了**——模型拿到的，只剩「前面生成的一半用例」和「残缺的字段定义」。它不是「理解错了」，是「文档被挤出了上下文窗口」，于是只能凭「记忆里的残影」瞎编字段名。

**这个案例的价值在于：它把一个「看起来像能力问题」的故障，还原成了一个「上下文管理问题」。** 修复方向也因此从「改 prompt 让它更懂」变成了「做上下文压缩 / 把字段定义固化进系统提示词 / 分段生成」—— **改对了地方，问题才真的解决。**

**小结这两个案例**：乱调工具 → 改「约束」（加系统提示词、限轮数）；失忆 → 改「上下文管理」（压缩、固化、分段）。**两者都不是「换模型」「调温度」能解决的，而 trace 恰恰能告诉我们「该改哪」。**

### 3.6 顺带一用：拿 trace 做成本审计

排障之外，trace 还有个「顺带」的用途—— **成本审计**。因为每个 LLM 节点都记了 token 用量，把一批 trace 的 token 聚合起来，就能回答「这个 Agent 到底在烧多少钱、烧在哪」：

```
# pip install langsmith
from langsmith import Client

client = Client()

runs = list(client.list_runs(project_name="agent-testing-demo", is_root=True, limit=100))

total_prompt = total_completion = 0
for r in runs:
    for c in client.list_runs(parent_run_id=r.id):
        u = getattr(c, "usage", None) or {}
        total_prompt += u.get("prompt_tokens", 0)
        total_completion += u.get("completion_tokens", 0)

print(f"本批 {len(runs)} 条 trace：输入 {total_prompt} token，输出 {total_completion} token")
# 按模型的定价，就能估出这批运行花了多少钱
```

**这个用法的价值，不在于「精确到分」**，而在于**发现「异常烧钱」**：比如某天 token 用量突然翻倍，多半是「上下文没清理，把历史都堆进去了」；某个工具调用反复出现，多半是「死循环」。**把「钱」和「行为」对起来看，成本问题往往就是行为问题。**

### 3.7 一张速查表：常见 trace 症状 → 根因 → 改法

读 trace 读多了，会发现很多问题是有「固定套路」的。这里把最常见的一批「症状 → 根因 → 改法」收成一张表，下次打开 trace 直接对号入座：

| trace 里的症状 | 可能的根因 | 改法 |
| --- | --- | --- |
| 同一工具、同一入参反复调 | 没有「查过别重复查」的约束 | 系统提示词加「查过的信息不要重复查询」 |
| 主动查需求里没提的模块/字段 | 范围没约束 | 加「只处理用户明确提到的内容」 |
| 输入 token 逐轮暴涨 | 历史没清理，全堆进上下文 | 做上下文压缩 / 摘要 |
| 后几轮字段名/结论走样 | 长文档被截断，开始失忆 | 把关键定义固化进系统提示词 / 分段生成 |
| 某工具调用耗时异常长 | 下游服务慢 / 查询没索引 | 这是系统问题，不是 Agent 问题，去查下游 |
| 轮数特别多、结论迟迟不出来 | 死循环 / 缺乏退出条件 | 设 max_iterations 上限 + 明确退出条件 |
| 工具返回了答案，下一轮却说「没查到」 | 返回格式不好，摘错字段 | 工具返回改成显式键值对 |

**这张表的价值，是把「读 trace」从「凭经验」变成「对照查」。** 见得多了，很多问题不用从头推，一眼对上症状，就知道往哪查、改哪里。

**到这里，「第一层价值（排障）」讲完了。** 接下来进入本篇真正的核心——「第二层价值（资产化）」：怎么把这些 trace，变成能反复用的数据集、评估集、回归基线。

## 四、把 trace 变测试资产（本篇核心）

前面我们一直在「用 trace 看问题」。这一节换个角度：**把 trace 当原料，加工成测试资产。** 这是本篇最核心、也最值钱的部分——它决定了追踪是「用完就扔的调试工具」，还是「越用越厚的测试基础设施」。

前面第 3 节的排查是「往回看」——出问题了回头找原因；这一节是「往前看」——把每一次运行都存下来，让下一次运行有据可依。**往回看是省钱，往前看是攒钱；排障省下的是一次排查的功夫，资产攒下的是以后每次回归的底气。** 这也正是「测试资产」四个字的分量所在。

先给一个全景，把这一节要走的路线画出来：

```
真实运行 / 线上 trace
        │
        ▼  抓样本（挑有代表性的输入+输出）
   数据集 dataset（examples：input + expected）
        │
        ▼  挂评估器（evaluator：规则型 + DeepEval LLM 评审）
   离线评估 evaluate → 评分报告（可复现、可对比）
        │
        ▼  反复跑、锁基线
   回归基线（每次改动，跑同一批，比分数）
```

下面四小节，就是这条路的四步。

在走这四步之前，先厘清一个关键概念：**「trace」和「测试资产」到底差在哪？** 差别就一个词—— **「可复现」**。一条孤零零的 trace，是「日志」：它记录了一次运行，但这次运行过去了就过去了，没法自动重跑、没法自动对比。而把 trace 加工成「数据集 + 评估器 + 评估报告」之后，它就变成了「资产」：**同一批输入能反复跑、同一把尺子能反复量、两次跑完能自动比分数**。日志是「发生过」，资产是「能再来、能对比、能守住」。**从「日志」到「资产」，中间差的就是这套加工流水线。**

### 4.1 第一步：建一个数据集（dataset）

数据集（dataset）是 LangSmith 里「测试资产」的基本单位。它是一批 **example（样本）** 的集合，每个样本至少有两样东西：

- inputs（输入） ：给 Agent 的输入，比如「帮我查一下登录模块的历史 bug 数量」
- outputs（期望输出，可选） ：这条输入的「参考答案」，用于评估时对比

建数据集有两种方式：**手工建**（把已知的、有代表性的样本一条条录进去）和**从 trace 抓**（4.2 讲）。先看手工建，因为它最基础：

```
# pip install langsmith
from langsmith import Client

client = Client()

# 建一个空数据集
dataset = client.create_dataset(
    dataset_name="bug-query-regression",          # 数据集名字，当回归集用
    description="登录/支付模块 bug 查询回归集，用于验证 Agent 查数能力不退化",
)

# 手工录几条样本：inputs 是输入，outputs 是参考答案
client.create_examples(
    inputs=[
        {"input": "帮我查一下登录模块的历史 bug 数量"},
        {"input": "支付模块最近有崩溃吗？"},
        {"input": "订单模块的 bug 多不多？"},
    ],
    outputs=[
        {"expected": "登录模块最近 30 天有 7 个历史 bug"},
        {"expected": "支付模块最近 30 天有 3 个历史 bug"},
        {"expected": "订单模块最近 30 天有 5 个历史 bug"},
    ],
    dataset_id=dataset.id,
)

print("数据集已建好，共 3 条样本")
```

**这里有个关键认知，我们把它摊开讲**：数据集的「参考答案（expected）」怎么写，直接决定了后面评估有没有意义。

- 如果 Agent 的任务是「查数 + 判断」，expected 就该写「精确的事实答案」（如上面的「7 个 bug」），这样评估器可以严格比对。
- 如果 Agent 的任务是「生成测试用例」这种开放任务，expected 就不该是「标准答案」，而该是「验收要点」（如「应覆盖手机号 10 位、11 位、12 位三种情况」），评估器用语义判断而不是精确匹配。

**一句话：数据集不是「存答案」，是「存你希望 Agent 达到的样子」。** 样子不同，样本的写法就不同。

**关于数据集的管理，再补三个实操细节**，都是用过之后才会发现「早知道就好了」的点：

- 数据集可以不断追加 ：同一个数据集，后面从线上抓的新样本可以继续  `create_examples`  往里塞。 建议按「版本」命名 （比如维护  `线上抓取-回归集-v2`  ），而不是把新样本无脑混进老集——这样能追溯「这批分是拿哪批样本跑出来的」。
- 样本可以带元数据（metadata） ：  `create_examples`  时能给每条样本附加 metadata，比如  `{"source": "线上trace", "module": "login", "picked_at": "2026-11-08"}`  。 后面评估报告里想按「模块」分组看分数时，这个 metadata 就是现成的分组键。
- 样本可以标记「难」 ：挑样本入库时，把那些「Agent 历史上翻车过」的样本单独标记出来（比如 metadata 里  `{"hard": true}`  ）。 回归时优先盯这批「难题」的分数，比盯平均分更能暴露退化。

### 4.2 第二步：从线上 / 真实运行抓样本入库

手工建数据集，能保证「覆盖你关心的场景」，但有个天生的局限：**样本太干净、太理想，和真实用户/真实运行里的输入差得远。** 真实环境里，用户的问法五花八门，Agent 翻车的场景也往往藏在那些「你想不到的问法」里。

所以第二步，就是**从真实 trace 里抓样本**——把线上跑过的、有代表性的输入和输出，沉淀成数据集。这才是「把运行轨迹变成测试资产」这句话最字面的落地：

```
# pip install langsmith
from langsmith import Client

client = Client()

def _extract_answer(outputs):
    """从 Agent 根 run 的输出里，抽出最终回答文本（不同 Agent 输出结构可能不同）。"""
    if isinstance(outputs, dict):
        if "output" in outputs:
            return outputs["output"]
        if "messages" in outputs:            # create_agent 的输出是 {"messages": [...]}
            for m in reversed(outputs["messages"]):
                if isinstance(m, dict) and m.get("type") == "ai" and m.get("content"):
                    return m["content"]
    return str(outputs)

# 拉出某个项目下最近的根 trace（真实运行）
runs = list(client.list_runs(
    project_name="agent-testing-demo",
    is_root=True,
    limit=200,
))

new_inputs, new_outputs = [], []
for r in runs:
    # 输入：取用户消息
    user_msg = ""
    if isinstance(r.inputs, dict) and "messages" in r.inputs:
        msgs = r.inputs["messages"]
        if msgs:
            user_msg = msgs[0].get("content", "") if isinstance(msgs[0], dict) else str(msgs[0])
    if not user_msg:
        continue
    new_inputs.append({"input": user_msg})
    # 输出：先拿线上结果当"参考输出"，后面再人工校正成 expected
    new_outputs.append({"expected": _extract_answer(r.outputs)})

# 抓到的样本，存进一个新数据集
dataset = client.create_dataset(dataset_name="线上抓取-回归集-v1")
client.create_examples(inputs=new_inputs, outputs=new_outputs, dataset_id=dataset.id)

print(f"从 {len(runs)} 条 trace 里，抓取入库 {len(new_inputs)} 条样本")
```

**这段代码有两个「特殊注意点」，都是实战里会踩的坑，我们提前说清：**

**注意点 1：线上输出不能直接当「期望输出」。** 上面代码里，我们把线上结果填进了  `expected` ，但注释写的是「参考输出，后面再人工校正」。原因很简单：**线上结果本身可能是有问题的**（否则也不用来抓它了）。如果直接拿它当「标准答案」，评估就变成了「用错误答案测错误答案」——等于把错误固化成基准。正确做法是：**先抓进来当「候选」，人工过一遍，挑出「这条结果确实是对的」的样本，把 expected 校正成正确答案，再真正进入回归集。** 抓是自动的，校正是必须有人参与的。

**注意点 2：抓样本要「去重 + 挑代表」**。线上 200 条 trace 里，可能 50 条都是「查登录模块 bug」这类重复问法。直接全量入库，数据集会又大又偏。实战里通常先按输入去个重，再挑「有代表性、覆盖不同模块、覆盖不同问法」的样本入库—— **数据集的价值在「覆盖面」和「典型性」，不在「数量」。**

**还有一个「什么时候抓」的时机问题，值得说一句**：最该抓进数据集的，不是「Agent 表现好的那些 trace」，而是「Agent 翻车、被人修过之后的那批」。**翻车样本是数据集的黄金矿**——它天然代表了「当前 Agent 的盲区」，把它（连同修正后的正确答案）存进去，回归时才真正能拦住「同样的坑再犯一次」。**一句话：抓「对」的，更要抓「错过的」。**

### 4.3 第三步：挂评估器（evaluator），复用 DeepEval 的 metric

数据集建好了，接下来给它挂「评估器（evaluator）」。评估器的作用，就是**对每一条样本，跑一遍 Agent，再给「这次跑得好不好」打个分。**

LangSmith 的评估器分两类，和前面第 9 篇讲的 metric 分类一脉相承：

- 规则型（确定性） ：纯代码判断，比如「输出里是否包含 expected 里的关键信息」——快、免费、可解释，但只适合「能精确判断」的场景。
- LLM 型（评审） ：让另一个 LLM 当评审打分——适合语义判断，但慢、要花钱、有随机性。

两类怎么分工，给一张小表：

| 场景 | 选哪类 | 例子 |
| --- | --- | --- |
| 答案有唯一事实（bug 数、负责人名） | 规则型 | 输出里是否包含「7 个 bug」 |
| 判断「意思对不对」、措辞可不同 | LLM 型 | 「有 7 个历史缺陷」也算对 |
| 结构化输出（JSON 字段、格式） | 规则型 | 校验 JSON 结构、字段存在性 |
| 开放生成（用例质量、覆盖度） | LLM 型 | G-Eval 语义打分 |

**一个省钱的实操原则：能上规则型就先上规则型，规则型覆盖不了的再上 LLM 型。** 规则型免费、快、可解释，先用它筛掉「明显的错」，再用 LLM 型评「微妙的差」——两层配合，成本最低、覆盖最全。

先看规则型，它最简单，也最该先上：

```
from langsmith.evaluation import evaluate

# 规则型评估器：输出里是否包含 expected 的关键信息
def contains_evaluator(run, example):
    actual = str(run.outputs.get("output", ""))
    expected = example.outputs.get("expected", "")
    # 简单粗暴：看期望答案里的关键 token 有没有出现在实际输出里
    score = 1.0 if expected and expected.split("有")[0].strip() in actual else 0.0
    return {"key": "contains", "score": score}

# 跑评估：对数据集里的每条样本，调用 agent，再用评估器打分
results = evaluate(
    lambda inputs: agent.invoke({"messages": [{"role": "user", "content": inputs["input"]}]})["messages"][-1].content,
    data="bug-query-regression",
    evaluators=[contains_evaluator],
    experiment_prefix="bug-query-regression-v1",
)

print(results)
```

**但规则型评估器有个明显的天花板**：它只会「精确判断」，一旦 Agent 的回答是「用不同的话说了同一个意思」（比如 expected 是「7 个 bug」，Agent 回答「有 7 个历史缺陷」），规则型就判不出来了。这时候，就要上 **LLM 型评审**。

而这里有个很漂亮的复用：**我们在第 10 篇 DeepEval 里写的那些 metric（G-Eval 之类的 LLM 评审），可以直接挂进 LangSmith 当评估器用。** 这样就不用「在 DeepEval 里建一套评估、又在 LangSmith 里建一套评估」—— **一套评审逻辑，两处复用**：

```
from langsmith.evaluation import evaluate
from deepeval.metrics import GEval
from deepeval.test_case import LLMTestCase, LLMTestCaseParams

# 用 DeepEval 的 G-Eval 做 LLM 评审：判断「实际回答」和「期望回答」是不是同一个事实
def deep_eval_accuracy(run, example):
    metric = GEval(
        name="事实一致度",
        criteria=(
            "判断实际回答与期望回答是否表达了同一个事实结论。"
            "允许措辞不同，但关键事实（如 bug 数量、负责人）必须一致。"
        ),
        evaluation_params=[
            LLMTestCaseParams.INPUT,
            LLMTestCaseParams.ACTUAL_OUTPUT,
            LLMTestCaseParams.EXPECTED_OUTPUT,
        ],
    )
    test_case = LLMTestCase(
        input=example.inputs["input"],
        actual_output=str(run.outputs.get("output", "")),
        expected_output=example.outputs.get("expected", ""),
    )
    metric.measure(test_case)   # 内部会让 DeepEval 配置的 LLM 当评审打分
    return {"key": "fact_accuracy", "score": metric.score, "comment": metric.reason}

# 挂两个评估器一起跑：规则型 + LLM 评审型
results = evaluate(
    lambda inputs: agent.invoke({"messages": [{"role": "user", "content": inputs["input"]}]})["messages"][-1].content,
    data="bug-query-regression",
    evaluators=[contains_evaluator, deep_eval_accuracy],
    experiment_prefix="bug-query-regression-v2",
)
```

**注意点：DeepEval 的  `metric.measure()`  内部会调用它自己配置的评审 LLM（默认走  `OPENAI_API_KEY` ，可在 DeepEval 的 config 里换成别的模型）。** 所以这段代码要跑通，除了 LangSmith 的 key，还得有 DeepEval 评审模型的 key。这是「复用」的一个小代价——但换来的是「评审逻辑只写一次」的好处，值。

### 4.4 第四步：跑离线评估，得到可复现的评分报告

评估器挂好了，跑一次  `evaluate` ，就会产出一份**实验报告（experiment）**。这份报告的价值在于三个字—— **可复现**：

- 同一批样本、同一批评估器，每次跑都会产出一个独立的「实验」 ，结果之间可以横向对比
- 每个实验的分数都能导出成表格（DataFrame），落盘、进 CI、贴报告

看怎么把分数导出来：

```
results = evaluate(
    lambda inputs: agent.invoke({"messages": [{"role": "user", "content": inputs["input"]}]})["messages"][-1].content,
    data="bug-query-regression",
    evaluators=[contains_evaluator, deep_eval_accuracy],
    experiment_prefix="bug-query-regression-v3",
)

# 把评分结果导成 DataFrame
df = results.to_pandas()
print(df[["inputs.input", "outputs.output", "feedback.contains", "feedback.fact_accuracy"]])

# 看平均分，就是这批样本的「总成绩」
print("contains 平均分:", df["feedback.contains"].mean())
print("fact_accuracy 平均分:", df["feedback.fact_accuracy"].mean())
```

**这一小段导出的表，就是「可复现的评分报告」的雏形。** 你每次改 prompt、换模型、调工具，跑一次，导一张表，和上一次的表一比—— **「这次改动让 Agent 变好了还是变差了」，就有了一行数字说话，而不是一句「感觉上好像变好了」。**

**关于「对比」再补一个关键细节**：LangSmith 的每次  `evaluate`  都会生成一个独立的 experiment（实验），带一个  `experiment_prefix`  前缀 + 时间戳。**要对比「改 prompt 前后」的效果，不是看两份导出的 CSV 人眼比，而是让两次实验跑在同一批数据集、同一组评估器上**——只有数据集和评估器都一样，分数才有可比性。这也是为什么前面 4.1 反复强调「数据集要版本化」：**样本集一换，分数对比就失效了。** 拿到报告后，我们盯三样：总平均分（整体好不好）、分指标分（哪一项掉得多）、难题样本的分（有没有悄悄退化）。

### 4.5 把这条流水线变成「回归基线」

最后一步，把上面四步串成一条**长期跑的回归流水线**。这才是「测试资产」的最终形态—— **不是一次性跑个分数，而是每次改动都回来跑一遍、和基线对比。**

给一张能直接照抄的「回归基线」清单：

| 环节 | 干什么 | 关键点 |
| --- | --- | --- |
| ** 建基线 ** | 第一次跑  `evaluate`  ，把分数存下来当「基线分」 | 记下这次用的 prompt、模型版本、数据集版本 |
| ** 锁版本 ** | 固定 prompt、模型版本、数据集 | 让「比分数」这件事有可比性 |
| ** 接 CI ** | 每次改动（改 prompt / 换模型 / 加工具）自动跑一遍评估 | 分数掉到阈值以下就报警 |
| ** 看趋势 ** | 每次实验和基线对比，看哪个指标掉了 | 掉分的地方，就是改动「伤到」的地方 |
| ** 扩样本 ** | 线上翻车的 trace，不断抓进数据集 | 数据集越滚越厚，回归越来越有代表性 |

**到这里，「把 Agent 运行轨迹变成测试资产」这条路就走通了。** 概括成一句话：

> **trace 是原料，数据集是仓库，评估器是尺子，评估报告是账本，回归基线是门槛。** 从「记录」到「资产」，中间隔的就是这条流水线。

**这条流水线在 CI 里的最小落地，就是一个「回归脚本 + 阈值」**：把 4.6 那段脚本存成  `regression.py` ，在 CI 里每次发版前跑一遍，加一个「分数低于阈值就失败」的判断：

```
# regression.py 末尾追加：把评估报告变成能卡发版的闸门
PASS_LINE = 0.8
mean_score = df["feedback.fact_accuracy"].mean()
print(f"fact_accuracy 平均分: {mean_score:.2f}（阈值 {PASS_LINE}）")
if mean_score < PASS_LINE:
    raise SystemExit(f"回归不通过：平均分低于阈值，阻止发版")
print("回归通过 ✔")
```

**就这几行，把「评估报告」从一个「给人看的文档」变成了「能卡发版的闸门」。** 从此每次改 prompt、换模型、加工具，CI 都会替我们盯着分数，掉了就拦下来。**这才是「测试资产」最终的样子：不是躺在平台里的数据，是卡在流水线里的门槛。** 到这里，从「记一条 trace」到「卡一道门」，这条路就彻底打通了——而它和前面 11 篇串起来，也正是整个系列想说的一句话：**用 Agent 提速，用框架放心，用门禁守住底线。**

### 4.6 一条端到端流水线脚本：把四步串起来

把上面四步（建集 → 抓样本 → 挂评估器 → 跑评估）串成一段完整的脚本，就是一条「最小可跑的资产化流水线」。它适合直接贴在 CI 里，每次发版前跑一遍：

```
# pip install langsmith langchain langchain-openai deepeval
import os
os.environ["LANGSMITH_TRACING"] = "true"
os.environ["LANGSMITH_API_KEY"] = "lsv2_你的key"
os.environ["LANGSMITH_PROJECT"] = "agent-testing-demo"

from langsmith import Client
from langsmith.evaluation import evaluate
from langchain_openai import ChatOpenAI
from langchain.agents import create_agent
from langchain_core.tools import tool
from deepeval.metrics import GEval
from deepeval.test_case import LLMTestCase, LLMTestCaseParams

client = Client()

# 1) 建数据集（先手工建几条核心样本，再按 4.2 从线上抓）
@tool
def query_bug_count(module: str) -> str:
    """查询某个模块最近 30 天的历史 bug 数量。"""
    return f"模块 {module} 最近 30 天有 7 个历史 bug"

llm = ChatOpenAI(model="gpt-4o", temperature=0)
agent = create_agent(llm, tools=[query_bug_count])

dataset = client.create_dataset(dataset_name="bug-query-regression-v1")
client.create_examples(
    inputs=[{"input": "帮我查一下登录模块的历史 bug 数量"},
            {"input": "支付模块最近有崩溃吗？"}],
    outputs=[{"expected": "登录模块最近 30 天有 7 个历史 bug"},
             {"expected": "支付模块最近 30 天有 3 个历史 bug"}],
    dataset_id=dataset.id,
)

# 2) 评估器：规则型 + LLM 评审型（复用 DeepEval 的 G-Eval）
def contains_evaluator(run, example):
    actual = str(run.outputs.get("output", ""))
    expected = example.outputs.get("expected", "")
    score = 1.0 if expected and expected.split("有")[0].strip() in actual else 0.0
    return {"key": "contains", "score": score}

def deep_eval_accuracy(run, example):
    metric = GEval(
        name="事实一致度",
        criteria="判断实际回答与期望回答是否表达了同一个事实结论，允许措辞不同但关键事实一致。",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT, LLMTestCaseParams.EXPECTED_OUTPUT],
    )
    tc = LLMTestCase(
        input=example.inputs["input"],
        actual_output=str(run.outputs.get("output", "")),
        expected_output=example.outputs.get("expected", ""),
    )
    metric.measure(tc)
    return {"key": "fact_accuracy", "score": metric.score, "comment": metric.reason}

# 3) 跑评估，导出报告
results = evaluate(
    lambda inputs: agent.invoke({"messages": [{"role": "user", "content": inputs["input"]}]})["messages"][-1].content,
    data="bug-query-regression-v1",
    evaluators=[contains_evaluator, deep_eval_accuracy],
    experiment_prefix="bug-query-regression-v1",
)

df = results.to_pandas()
print(df[["inputs.input", "feedback.contains", "feedback.fact_accuracy"]])
print("contains 平均分:", df["feedback.contains"].mean())
print("fact_accuracy 平均分:", df["feedback.fact_accuracy"].mean())
```

**这段脚本跑一遍，输出的就是一张「这次 Agent 表现如何」的评分表。** 把它放进 CI，每次改 prompt、换模型、加工具之后自动跑一遍，分数掉到阈值以下就报警—— **「用 Agent 做测试」这条流水线，到这里就具备了「测试资产」该有的样子：可复现、可对比、可回归。**

这一节是 LangSmith 的核心用法。但 LangSmith 是 SaaS、要数据上云—— **如果你们的数据不能出内网，怎么办？** 这就引出了下一节的另一个主角：Langfuse。

## 五、Langfuse 是什么、和 LangSmith 怎么选

讲 LangSmith 讲了一路，但有一个现实问题绕不开：**LangSmith 是 SaaS，trace 会传到它的云上。** 如果 Agent 处理的输入里有敏感信息（真实用户数据、内部系统信息、未发布的业务逻辑），把 trace 送出内网，可能就是一条过不去的合规红线。

这时候，开源自托管的 **Langfuse** 就该登场了。

### 5.1 Langfuse 是什么：开源自托管的「LangSmith 平替」

Langfuse 是一个开源的 LLM 可观测平台，**功能上和 LangSmith 高度对标**——trace（追踪）、数据集、评估打分，这三样它都有，而且核心概念是一一对应的：

| 能力 | LangSmith 的称呼 | Langfuse 的称呼 |
| --- | --- | --- |
| 追踪 | trace / run | trace / generation / span |
| 数据集 | dataset + example | dataset + item |
| 评估打分 | evaluator + feedback | score |
| 复现报告 | experiment | 同一套 trace + score 的聚合 |

最大的区别就一个：**Langfuse 是开源的，可以 Docker 一键自托管，数据全程留在你自己的机器上。** 它也有官方 SaaS（cloud.langfuse.com），想省事就用云，想私有化就自托管——这个「两条路都通」的设计，是它最大的卖点。

**它和 LangChain 生态的关系**：LangSmith 是 LangChain 官方出品，和 LangChain/LangGraph 是「亲儿子」关系，集成最顺；Langfuse 则是**框架无关**的——它给 LangChain、LlamaIndex、OpenAI SDK、甚至裸的 API 调用都提供了集成。所以哪怕你们不是用 LangChain 搭的 Agent，Langfuse 也能接。

**Langfuse 的「资产化」路径和 LangSmith 是对齐的**：它也有 dataset（数据集）和 item（样本），你可以把线上 trace 挑出来存成 dataset，跑评估后往 trace 上挂 score，再把一批 score 聚合成报告。**所以第 4 节讲的那条「trace → 数据集 → 评估 → 回归」流水线，在 Langfuse 里同样成立，只是 API 名称换了。** 这也是为什么我们说「学一个，另一个就是换个皮」——方法论是同一套。

### 5.2 最小可跑：Langfuse 记一条 trace

给一段 Langfuse 的最小可跑代码，让你直观感受它「长什么样」（手动记录 trace 的方式）：

```
# pip install langfuse
from langfuse import Langfuse

langfuse = Langfuse(
    public_key="pk-lf-你的public key",
    secret_key="sk-lf-你的secret key",
    host="https://cloud.langfuse.com",   # 自托管就换成你自己的地址，如 http://localhost:3000
)

# 开一条 trace
trace = langfuse.trace(name="注册用例生成")

# 记一次 LLM 调用（generation）
gen = trace.generation(
    name="llm-第一步",
    model="gpt-4o",
    input="帮我生成 3 条注册用例",
    output="(先查历史 bug，输出如下...)",
    metadata={"temperature": 0},
)
gen.end()

# 记一个工具调用（span）
span = trace.span(name="query_bug_count", input={"module": "login"})
span.end(output={"count": 7})

# 结束 trace 并确保数据刷出去
trace.end()
langfuse.flush()
```

**跑完去 Langfuse 的界面，你同样能看到一棵 trace 树**——和 LangSmith 长得像，只是术语换成了 generation / span。它的数据集和打分（score）也类似：建 dataset、塞 item、跑完后往 trace 上挂 score。**套路是通的，学会了 LangSmith，Langfuse 上手就是「换几个词」。**

### 5.3 一张对比表：LangSmith vs Langfuse 怎么选

落到选型，我们把两者的关键差异摆在一张表上：

| 维度 | LangSmith | Langfuse |
| --- | --- | --- |
| ** 开源 ** | ❌ SaaS（有免费层） | ✅ 开源，可自托管 |
| ** 部署 ** | 官方云托管 | 自托管（Docker）或官方 SaaS |
| ** 数据隐私 ** | trace 上云 | 自托管则数据留在内网 |
| ** 框架生态 ** | LangChain/LangGraph 官方，集成最顺 | 框架无关，LangChain/LlamaIndex/OpenAI SDK 都支持 |
| ** trace ** | ✅ 树状 run | ✅ trace/generation/span |
| ** 数据集 ** | ✅ dataset + example | ✅ dataset + item |
| ** 评估打分 ** | ✅ evaluate + evaluator（可挂 DeepEval） | ✅ score（可接 LLM judge） |
| ** 成本 ** | 免费层 + 按量付费 | 自托管 = 机器成本；SaaS = 订阅 |
| ** 上手门槛 ** | 低（配 3 个环境变量就开） | 自托管要自己部署维护 |

**怎么选，一张决策口诀：**

- 用 LangChain/LangGraph 搭 Agent、数据能上云、图省事 → 选 LangSmith ：配 3 个环境变量就开，集成零摩擦。
- 数据敏感、要私有化部署、或不是 LangChain 生态 → 选 Langfuse ：自托管把数据留在内网，框架无关。
- 预算敏感、愿意自己运维 → 也偏 Langfuse 自托管：机器成本通常比按量付费的 SaaS 更可控。

**还有一个很多人忽略的事实**：这两个工具的「试错成本」都极低——LangSmith 有免费层，Langfuse 一条 docker-compose 就能起。**与其在选型上纠结太久，不如两个都花半小时跑一遍最小例子**，谁的手感顺、谁的部署符合我们的环境约束，就用谁。**选型不是算出来的，是试出来的。**

### 5.4 Langfuse 自托管怎么起，以及怎么给 trace 打分

自托管是很多人选 Langfuse 的核心理由。它起起来很简单——官方给了一份 docker-compose，把 trace 的 web 界面、数据库一起拉起来：

```
# docker-compose.yml（节选，完整版见 Langfuse 官方仓库）
services:
  langfuse-server:
    image: ghcr.io/langfuse/langfuse:latest
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgresql://postgres:postgres@db:5432/langfuse
      NEXTAUTH_SECRET: mysecret
      SALT: mysalt
      NEXTAUTH_URL: http://localhost:3000
    depends_on:
      - db
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: langfuse
```

```
# 起起来之后，把 SDK 的 host 指向自己的服务
export LANGFUSE_PUBLIC_KEY=pk-lf-xxx
export LANGFUSE_SECRET_KEY=sk-lf-xxx
export LANGFUSE_HOST=http://localhost:3000
```

**自托管的代价也在这里**：这份 docker-compose 只负责「拉起来」，后面的**升级、备份、数据库维护、监控告警，都得自己来**。所以选自托管前要想清楚：我们是想要「数据留在内网」，还是想要「图省事」——这俩往往不能兼得。

**Langfuse 的评估打分（score）**，和 LangSmith 的 evaluator 是一个思路，只是形态不同：它不是「挂一个评估器函数批量跑」，而是「跑完之后，往 trace 上挂一个 score」。给一段最小示例：

```
# pip install langfuse
from langfuse import Langfuse

langfuse = Langfuse(
    public_key="pk-lf-xxx",
    secret_key="sk-lf-xxx",
    host="http://localhost:3000",
)

# 跑完一条 trace 后，给它挂一个分数
trace = langfuse.trace(name="bug-query")
trace.score(name="accuracy", value=0.8, comment="事实一致，但漏了负责人")
trace.end()
langfuse.flush()
```

**思路是通的**：LangSmith 用「评估器函数 + evaluate 批量跑」，Langfuse 用「往 trace 上挂 score + 自己编排循环」。**底层都是「给运行结果打一个可对比的分」，只是编排方式一个更自动化、一个更手工。** 选哪个，主要看你想把「打分」这件事做到多自动。

**一句话总结这一节：LangSmith 和 Langfuse 不是「谁比谁强」的关系，是「数据出不出内网 + 用不用 LangChain 生态」这两个约束下的不同选择。** 追踪的方法论（trace → 数据集 → 评估 → 回归）是同一套，学一个，另一个就是换个皮。

## 六、常见翻车 + 注意点

任何工具，用不好都是坑。这一节把追踪这条路上最容易翻的四类车提前摆出来—— **不是吓唬，是把「我们将来大概率会踩的坑」先垫上垫子。**

### 6.1 翻车一：只追踪，不评测——trace 一堆，没变成资产

这是最常见、也最可惜的一种翻车。它的表现是：

> 追踪开得很积极， `LANGSMITH_TRACING=true`  一开，几万条 trace 攒在项目里。但从来不建数据集、不挂评估器、不跑评估。等到要回归、要对比的时候，还是靠人肉翻 trace。

**问题出在哪**：追踪解决了「看得见」，但「看得见」不等于「测得了」。一堆零散的 trace，只是「日志」，不是「测试资产」——它没法自动告诉你「这次改动变差了没有」。**trace 只有经过「抓样本 → 建数据集 → 挂评估器 → 跑评估」这条流水线，才算真正变成了资产。**

**怎么避免**：养成一个习惯—— **每修一个 trace 里发现的 bug，就顺手把这条 trace 的输入/输出抓进数据集**。修一个、存一条，数据集就慢慢长起来了。别等「有空了再整理」，那基本等于永远不会整理。

### 6.2 翻车二：数据隐私——trace 里可能藏着敏感输入

这一条，是我们反复强调「自托管」的原因，值得单独拎出来说透。

**trace 里存的是什么？** 是 Agent 的完整输入、每一步推理、每个工具的入参出参。**如果 Agent 处理的是真实用户数据（手机号、身份证、病历、交易流水），这些数据会原封不动地躺在 trace 里。** 传到 LangSmith 的云上，等于把这些数据送出了内网。

**所以开工前先问一句：这个 Agent 会接触敏感数据吗？** 会，那就老老实实：

- 优先 Langfuse 自托管 ，数据留在内网
- 或者用 LangSmith 时， 在源头做脱敏 ——把敏感字段在「进 Agent 之前」就替换成占位符，让 trace 里根本不出现明文
- 至少， 明确 trace 的保留周期 ，别让敏感数据无限期躺在云上

**这里有个更隐蔽的坑**：敏感信息不只在「用户输入」里，还可能藏在「系统提示词」「工具返回」里。比如某个工具查库返回了一整段用户数据，这整段都会进 trace。**所以脱敏要覆盖「输入 + 工具返回」两头，不能只脱一头。**

### 6.3 翻车三：成本——追踪全开，token 和存储都要钱

追踪不是免费的，成本分两块：

- 额外 token ：LLM 评审型评估器（比如挂 DeepEval 的 G-Eval），每评一条样本都要额外调一次 LLM。样本多了，这就是一笔持续的账单。
- 存储成本 ：trace 越攒越多，SaaS 的存储和保留都是有成本的。

**怎么控成本，三条实操建议：**

- 规则型评估器优先 ：能精确判断的场景，先用  `contains`  这类纯代码评估器，免费又快；只有它搞不定的语义判断，才上 LLM 评审。
- 按需抽样，别全量追踪 ：生产环境没必要每一条 trace 都全字段记。可以在入口按比例抽样（比如只记 10% 的 trace 全量，其余只记个输入输出），或者用 LangSmith 的采样配置。
- 定期清理 ：trace 保留周期设个上限（比如 30 天），过期自动清，别让冷数据一直占着存储。

### 6.4 翻车四：别把 trace 当唯一真相——要配合评测框架

最后这条是认知层面的，最重要。

**trace 告诉你「过程发生了什么」，但它不告诉你「这个结果好不好」。** 一个 Agent 可以 trace 完美、每一步都合理、工具调用全对，但最终回答是错的（比如查到了 7 个 bug，但判断「不用重点测」这个结论错了）。反过来，一个 Agent 可以 trace 看起来很乱、绕了几圈，但最终结果是对的。

所以：

- 「过程对不对」，看 trace —— trace 是这个过程唯一可信的记录
- 「结果好不好」，看评测 —— 这是 DeepEval / promptfoo 的活
- 「会不会被攻破」，看红队 —— 这是 Garak / promptfoo 的活

**三者各管一段，谁也不能替代谁。** 把 trace 当唯一真相，就会陷入「过程看起来都对，结果却错了还浑然不觉」的误区；把评测当唯一真相，又会「知道错了却不知道错在哪一步」。**正确的姿势是：评测发现「结果错了」，trace 定位「错在哪一步」，两者配合，才是一个完整的排查闭环。**

### 6.5 一条「开工前检查清单」

把这四类翻车收成一张清单，动手接追踪之前，先对着过一遍，能少踩一半的坑：

- 先定「资产」再开「追踪」 ：开工前就想好，这批 trace 要不要进数据集？进的话，抓取和校正的流程是谁来做？
- 敏感数据排查 ：这个 Agent 会接触敏感输入吗？会，就先定「脱敏」或「自托管」，再开追踪。
- 评估器分层 ：先上规则型（免费），语义判断的场景才上 LLM 评审（花钱）。
- 抽样策略 ：生产环境要不要全量追踪？还是按比例抽样、只记输入输出？
- 保留周期 ：trace 存多久？过期自动清，别让冷数据无限期占存储。
- 基线锁定 ：第一次跑评估后，把「prompt + 模型版本 + 数据集版本」一起记下来，当成基线。

**这张清单的价值，和前面第 8 篇的工程清单是同一个道理：不是防我们「忘了」，是强迫我们在「上手用」之前，先把「隐私、成本、资产化」这三件容易被冲淡的事想清楚。** 追踪的坑，十个有八个是「开得太快、想得太少」造成的。

## 七、系列收口：12 篇全景回顾，落到「结对测试」

这是系列最后一篇的最后一节。我们把 12 篇从头到尾串一遍，看这个系列到底讲了什么、结论是什么。

### 7.1 12 篇全景：主线 8 篇 + 框架 4 篇

这个系列分两段：**前 8 篇是主线——「用 Agent 做测试」**（把 Agent 当测试工具用）；**后 4 篇是框架——「测 Agent 的框架」**（反过来，测 Agent 本身）。合起来，才是完整闭环：**既会用 Agent 帮我们测，也会测我们造出来的 Agent。**

| 篇 | 主题 | 一句话 |
| --- | --- | --- |
| ① | 别指望 Agent 全自动测试 | Agent 真正能帮的，是五件具体的事 |
| ② | 从 PRD 到用例 | 让 Agent 拆需求、补边界 |
| ③ | 造数据 | 按约束稳定造数据，不再 copy-paste |
| ④ | 写自动化 | 让 Agent 写脚本，怎么验证它写的代码对 |
| ⑤ | 失败日志判读 | bug、环境、脚本问题，一条条分清 |
| ⑥ | 探索式测试 | 让 Agent 去逛系统，能发现什么、会漏什么 |
| ⑦ | 搭测试 Agent 助手 | 工具注册 + 记忆 + 流程 |
| ⑧ | 收口：什么时候别用 | 五条红线 + 质量门禁清单 |
| ⑨ | 框架全景 | 测 Agent 分三类：评测 / 追踪 / 红队，先挑对工具 |
| ⑩ | DeepEval 实战 | 给 Agent 产出打分，metric + G-Eval，接进 pytest |
| ⑪ | promptfoo 实战 | 配置式评测 + 红队，多模型 diff 回归 |
| ⑫ | LangSmith / Langfuse 实战 | 把运行轨迹变成测试资产（本篇） |

再把 12 篇各提炼一句「能直接带走的东西」，方便快速回查：

| 篇 | 带走的东西 |
| --- | --- |
| ① | Agent 帮不了「全自动」，只帮得了五件具体的事，先认准边界 |
| ② | 用例三把尺子：效度 / 信度 / 区分度 |
| ③ | 数据四档验收：L1 能造 → L2 能进 → L3 能跑 → L4 能复现 |
| ④ | 脚本三道闸：跑通 → 审断言 → 审覆盖 |
| ⑤ | 判读要「类别 + 置信度 + 证据」，无证据就当没判 |
| ⑥ | 探索式测试：能发现真问题，但结果必须复核 |
| ⑦ | 工具注册 + 记忆 + 流程，副作用操作加「确认闸」 |
| ⑧ | 五条红线 + 一张质量门禁清单，Agent 永远只当草稿生成器 |
| ⑨ | 测 Agent 分三类：评测 / 追踪 / 红队，先挑对工具 |
| ⑩ | DeepEval：metric + G-Eval，把打分接进 pytest |
| ⑪ | promptfoo：配置式评测 + 红队，多模型 diff 回归 |
| ⑫ | LangSmith/Langfuse：把 trace 变成数据集、评估、回归基线 |

**这张「带走清单」和上面的全景表是一套的**：全景表看「讲了什么」，带走清单看「拿走什么」。复习的时候，先扫带走清单，哪条不记得了，再翻回对应那一篇。

**这张表怎么读**：前 8 篇解决「怎么让 Agent 帮我们测」，后 4 篇解决「怎么测 Agent 本身」。前者让我们「提速」，后者让我们「放心」。**只有前一半，快但是悬；只有后一半，稳但是空。两半拼起来，才是完整的「用 Agent 做测试」。**

### 7.2 最终结论：结对测试

12 篇讲下来，所有内容其实都在反复强调同一件事。我们把它收成一句话，作为整个系列的最终结论：

> **测试这件事，Agent 是「加速器」，人是「守门人」。谁也别想替代谁——正确的姿势是「结对」：Agent 干重复的、量大的、能验证的活，我们干判断的、负责的、兜底的活。**

这个结论，在第 8 篇就埋下了，在第 9~12 篇又被反过来印证了一次：**即使我们专门用 DeepEval、promptfoo、LangSmith 去「测 Agent」，最后下判断、拍板、兜底的，还是我们——评测框架给分，我们定「多少分算过」；红队给攻击命中报告，我们定「哪类攻击零容忍」；trace 给过程记录，我们定「这个跑偏要不要修」。** 工具再强，那道「人」的闸，始终卡在最后。

所以「结对测试」不是一句口号，而是 12 篇一路走下来、自然收敛出来的工作方式。**Agent 帮我们把测试跑得更快、更广；我们保证它跑得对、跑得稳、出了事有人扛。** 这就是这个系列想交付的全部。

### 7.3 最后，给三条「怎么用」的建议

收官之际，与其再总结一遍，不如给三条「读完之后怎么落地」的实在建议，算是对这 12 篇的一个实用收尾：

**建议一：别想着一次全上，先解决最痛的那个。** 12 篇讲了「用 Agent 测」的 8 个场景和「测 Agent」的 4 个框架，但真实团队里，往往只有一个场景是当下最痛的。是「造数据太慢」就先去第 3 篇，是「失败日志判读不过来」就先去第 5 篇，是「Agent 产出没法打分」就先去第 10 篇。**一篇吃透、落地一件，比十二篇全读、一件不做，有用得多。**

**建议二：先立「门禁」，再谈「提速」。** 无论用 Agent 做哪一件事，第 8 篇那张质量门禁（效度/信度/区分度、L1-L4、三道闸）都是兜底。**顺序永远是：先把「怎么验收 Agent 的产出」立起来，再让 Agent 放手去跑。** 门禁没立就提速，等于在没装刹车的高速路上踩油门。

**建议三：把「结对」当成肌肉记忆。** 每次用 Agent，都在脑子里过一遍那三条边界——重复的给它、判断的留我们、出事的我们兜底。**这一条不依赖任何工具、任何框架，却是 12 篇里最值钱的一句。** 工具会过时，框架会换代，但「人和 Agent 怎么分工」这件事，是长期有效的。

**建议四：把这篇当「索引」，别当「终点」。** 12 篇每一篇都对应一个可落地的动作，读完全系列，真正的开始是把其中一篇拿起来、照着代码跑一遍。**系列会收尾，但「用 Agent 做测试」这件事，才刚刚开始。**

## 一句话总结

**测 Agent 的最后一环是「追踪」：评测看结果、红队看安全，唯独「过程卡在哪」要靠 trace 回答——Agent 是多步、带工具、带循环的，出问题必须能定位到「第几步、哪个工具调用、哪一轮失忆」。LangSmith 配 3 个环境变量（LANGSMITH_TRACING / API_KEY / PROJECT）就能全自动记 trace，跑一次带工具的 Agent 就能在 web 界面看到整棵 run 树；排查时盯四样东西：token 消耗（谁在空转）、每轮耗时（谁在卡）、工具入参出参（乱调的铁证）、上下文哪一轮开始失忆（重复查、前后矛盾就是记忆出问题）。但 trace 的真正价值在「资产化」：从真实运行抓样本 → 建 dataset → 挂 evaluator（规则型 + 复用 DeepEval 的 G-Eval 做 LLM 评审）→ 跑 evaluate 出可复现评分报告 → 锁成回归基线，这样追踪才从「用完就扔的调试工具」升级成「越用越厚的测试基础设施」。Langfuse 是开源自托管的平替，功能对标（trace + 数据集 + 评估），选谁就看两条：数据出不出内网、用不用 LangChain 生态。四类翻车要提前垫上：只追踪不评测（trace 一堆没变成资产）、数据隐私（敏感输入会原样躺进 trace）、成本（LLM 评审和存储都要钱）、别把 trace 当唯一真相（它管过程，不管结果，要配合评测框架）。最后收口：12 篇 = 主线 8 篇（用 Agent 做测试）+ 框架 4 篇（测 Agent 的框架），最终结论是「结对测试」——Agent 是加速器，人是守门人，工具再强，下判断、拍板、兜底的那道闸，永远卡在我们这一侧。**

_全系列 12 篇，到此收官。_

_从「别指望 Agent 全自动测试」的清醒，到「把 Agent 运行轨迹变成测试资产」的沉淀，这一路我们反复确认的其实只有一件事：工具会越来越强，但「判断、负责、兜底」这三样，永远要有人在。谢谢你一路读到这里——愿我们都能和 Agent 结对，而不是被 Agent 替代。_

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483933&idx=1&sn=37f15c560bf2f84782505588d020a90b&chksm=f0e801a9c79f88bf522fce01baf41e937e10969e3715b409ccac8f5fd74357f9d1a5404acd7e
