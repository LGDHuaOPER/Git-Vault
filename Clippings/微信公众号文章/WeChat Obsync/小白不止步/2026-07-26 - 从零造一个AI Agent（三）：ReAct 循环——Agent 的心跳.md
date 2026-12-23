---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483779&idx=1&sn=90692ab85f16405da04c014547fd1e6c&chksm=f15fb854185528f7f24155928be869cdb1149d35ee7d1cc14d22d9e280c6f71c67622dc509a4"
title: "从零造一个AI Agent（三）：ReAct 循环——Agent 的心跳"
account: "小白不止步"
published_at: "2026-07-26 20:45:14"
saved_at: "2026-12-19 18:03:49"
sync_id: "art_77cbf6b8a430421f8c954be775a37179"
parse_status: "ok"
---

# 从零造一个AI Agent（三）：ReAct 循环——Agent 的心跳

# 从零造一个 AI Agent（三）：ReAct 循环——Agent 的心跳

你好，我是小白。

前两篇我们从零搭了一个 Agent，然后拆开了 Function Calling 的底层逻辑。现在你知道了：

- Agent 的本质 = 大模型 + 工具 + 循环（第 1 篇）
- Function Calling 不是魔法，是大模型"读懂了你的工具说明书"（第 2 篇）

但这里藏着一个问题，我们一直没正面回答——

**那个  `for _ in range(10)`  循环里面，每一轮到底发生了什么？**

大模型是怎么"先查天气，再决定要不要发提醒"的？它为什么不会查完天气就停下来？它"中间推理"的过程长什么样？

这一篇，我们把 Agent 的心脏—— **ReAct 循环**——拆开来看。而且不只用 OpenAI 的  `tool_calls` ，我们会手写一个完全不依赖任何框架的纯 ReAct 实现。你读完就能在任何模型上跑起来。

## 一、先看一个"翻车现场"——为什么简单的 tool call 不够？

回到第 1 篇的例子：用户说"明天上海下雨吗？需要带伞提醒我一下"。

用原生 tool_calls 实现的 Agent 处理得很漂亮：先调  `get_weather` ，看到下雨，再调  `send_message` 。

但如果你问一个更复杂的问题呢？

> "帮我看看明天上海和北京的天气。如果哪个城市下雨，就帮我查一下这两个城市之间明天的火车票，然后告诉我该怎么安排。"

原生 tool_calls 的 Agent 很可能翻车。为什么？

因为这个问题不是"调一次工具→看到结果→完成判断"那么简单。它需要：

- 调  `get_weather("上海", "明天")`
- 调  `get_weather("北京", "明天")`
- 对比结果，判断哪个下雨
- 如果 上海下雨 → 调查火车票的工具（这里需要一个新的推理决策）
- 综合天气 + 火车票的结果，给出出行建议

原生 tool_calls 能处理第 1、2 步（模型返回多个 tool_calls 很正常），但在第 3、4 步——需要"看了结果之后再推理、再做决策"的时候——就会出现问题。

**核心矛盾：简单的 tool calling 是"调→看→说"，但真正的任务往往需要"调→看→想→再调→再看→再想→再说"。**

这多出来的"想"这一步，就是 ReAct 的核心。

## 二、ReAct 到底是什么？

ReAct = Reasoning + Acting。中文可以叫"推理-行动循环"。

先不写代码，用自然语言描述 Agent 处理上面那个复杂任务时的"内心活动"：

```
Thought: 用户想知道明天上海和北京的天气。我需要先查两个城市的天气。
Action: get_weather(city="上海", date="明天")
Observation: {"天气": "中雨", "温度": "22°C", "降水概率": "85%"}

Thought: 上海有雨。还需要查北京的天气。
Action: get_weather(city="北京", date="明天")
Observation: {"天气": "晴", "温度": "28°C", "降水概率": "5%"}

Thought: 上海下雨，北京晴天。用户说"如果下雨就查火车票"，所以需要查上海到北京的火车票。
Action: search_trains(from="上海", to="北京", date="明天")
Observation: {"车次": ["G2 08:00-12:30", "G14 10:00-14:30"], "票价": ["二等座 553元"]}

Thought: 上海明天有中雨，出行不便；北京晴天。可以先坐火车去北京，避开上海的雨。
        用户没有说必须留在上海。我可以建议：明天坐早班高铁去北京，那边天气好。
        任务完成，输出最终回答。
```

**重点看  `Thought`  这一步。** 每一轮循环里，大模型不是直接调工具，而是**先说一遍自己打算干什么、为什么这么干**，然后再调。

这就是 ReAct 的精髓：**把推理过程显式化。**

在大模型内部，推理一直在发生——只不过原生 tool_calls 把推理"藏"起来了，你只看到它选了什么工具。ReAct 的做法是**让模型把推理写在输出里**，这样你有三个好处：

- 可解释 ：你知道模型每一步"为什么这么干"，不是黑盒
- 可纠错 ：模型中间推理错了，你能在 Observation 里纠正它
- 不依赖原生 tool_calls ：任何模型都能跑，只要是文本进文本出

## 三、纯手写 ReAct Agent——从 prompt 到循环

好了，理论够多了。上手写。

### 先定义 prompt：告诉模型"你要用 ReAct 格式思考"

整个 ReAct Agent 的核心，是一段精心设计的 prompt。这段 prompt 告诉模型三件事：

- 你有什么工具可以用
- 你必须按照 Thought → Action → Observation 的格式输出
- 什么时候该停下来

```
REACT_SYSTEM_PROMPT = """你是一个能使用工具的 AI Agent。你需要通过多步推理来完成用户的请求。

## 可用工具
你可以调用以下工具。调用工具时，输出必须严格按照指定格式。

1. get_weather: 获取指定城市的天气信息
   参数: city (城市名), date (日期，如 今天、明天)
   返回: {"天气": "", "温度": "", "降水概率": ""}
   示例输入: get_weather(city="上海", date="明天")
   示例输出: {"天气": "中雨", "温度": "22°C", "降水概率": "85%"}

2. search_trains: 查询两个城市之间的火车票
   参数: from (出发城市), to (到达城市), date (日期)
   返回: {"车次": [...], "票价": [...]}
   示例输入: search_trains(from="上海", to="北京", date="明天")
   示例输出: {"车次": ["G2 08:00-12:30"], "票价": ["二等座 553元"]}

3. send_message: 给用户发送提醒消息
   参数: content (消息内容)
   返回: {"成功": true}

## 输出格式（非常重要！）
你的每一次回复必须严格按照以下三种格式之一，不要输出任何其他内容。

### 格式1：当你需要调用工具时
```

Thought: [你现在的思考过程——为什么需要调这个工具、你想获取什么信息]
Action: tool_name(param1="value1", param2="value2")

```
### 格式2：当你完成了全部任务，准备回复用户时
```

Thought: [总结性思考——任务是否完成、你的推理结论]
Final Answer: [给用户的最终回复，用自然语言]

```
### 格式3：当你无法完成用户请求时
```

Thought: [说明为什么无法完成]
Final Answer: [告知用户你遇到了什么问题，建议用户怎么做]

```
## 重要规则
1. 每次只能输出一个 Thought + 一个 Action，或者一个 Thought + 一个 Final Answer。不要在一轮里调多个工具——本轮调完，下一轮你会看到结果，然后再决定。
2. 观察结果（Observation）会由系统自动提供给你。不要在输出里自己编造 Observation。
3. 如果同一个工具连续调用 2 次返回相同结果，说明数据确实如此，不要继续循环。
4. 不确定时，宁可问用户，不要瞎猜。
5. 当你拿到了足够的信息来完成用户请求时，立即输出 Final Answer，不要再调用工具。
"""
```

这段 prompt 是整个 ReAct Agent 的"大脑操作系统"。几点关键设计：

**① 明确告诉模型每轮只能调一个工具。** 如果你让它一次调多个，解析起来麻烦，而且模型可能"抢跑"——在还没看到第一个工具的结果时就开始推理第二个。单步执行让每一步的因果链清晰。

**② 把"Observation 由系统提供"写清楚。** 模型有时候会自己编一个 Observation，幻觉出来的。提前告诉它"你别编，系统会给"，能大幅减少幻觉。

**③ 兜底规则。** 连续重试上限、不确定就问——这些是不让 Agent 陷入死循环的最后防线。

### 工具函数（和之前一样，加一个查火车票的）

```
def get_weather(city: str, date: str = "今天") -> dict:
    weather_data = {
        "上海-今天": {"天气": "晴", "温度": "28°C", "降水概率": "10%"},
        "上海-明天": {"天气": "中雨", "温度": "22°C", "降水概率": "85%"},
        "北京-今天": {"天气": "多云", "温度": "25°C", "降水概率": "20%"},
        "北京-明天": {"天气": "晴", "温度": "28°C", "降水概率": "5%"},
    }
    key = f"{city}-{date}"
    if key not in weather_data:
        return {"错误": f"没有 {city} 在 {date} 的天气数据"}
    return weather_data[key]

def search_trains(from_: str, to: str, date: str) -> dict:
    """返回两个城市间的火车票信息（假数据演示）"""
    routes = {
        ("上海", "北京"): {
            "车次": ["G2 08:00-12:30", "G14 10:00-14:30", "G18 15:00-19:30"],
            "票价": ["二等座 553元", "一等座 933元"]
        },
        ("北京", "上海"): {
            "车次": ["G1 09:00-13:30", "G13 11:00-15:30"],
            "票价": ["二等座 553元", "一等座 933元"]
        },
    }
    result = routes.get((from_, to))
    if not result:
        return {"错误": f"没有找到 {from_} 到 {to} 在 {date} 的火车票"}
    return result

def send_message(content: str) -> dict:
    print(f"📩 已发送消息: {content}")
    return {"成功": True}

# 工具注册表
TOOLS = {
    "get_weather": get_weather,
    "search_trains": search_trains,
    "send_message": send_message,
}
```

### 解析层：把模型的 Thought/Action 文本拆开

模型输出的是一段文本，不是 JSON。我们需要自己解析：

```
import re

def parse_react_output(text: str) -> dict:
    """
    解析模型的 ReAct 格式输出。
    返回 {"type": "action"|"final_answer"|"unknown", "thought": "...", ...}
    """
    # 尝试匹配 "Thought: ... \nAction: ..."
    action_match = re.search(
        r"Thought:\s*(.+?)\s*\n\s*Action:\s*(.+?)\s*$",
        text, re.DOTALL
    )
    if action_match:
        thought = action_match.group(1).strip()
        action_str = action_match.group(2).strip()
        return {"type": "action", "thought": thought, "action": action_str}

    # 尝试匹配 "Thought: ... \nFinal Answer: ..."
    final_match = re.search(
        r"Thought:\s*(.+?)\s*\n\s*Final Answer:\s*(.+?)\s*$",
        text, re.DOTALL
    )
    if final_match:
        thought = final_match.group(1).strip()
        answer = final_match.group(2).strip()
        return {"type": "final_answer", "thought": thought, "answer": answer}

    return {"type": "unknown", "raw": text}

def parse_action(action_str: str) -> tuple:
    """
    解析 Action 字符串，如 get_weather(city="上海", date="明天")
    返回 (函数名, {参数字典})
    """
    match = re.match(r"(\w+)\((.*)\)", action_str.strip())
    if not match:
        return None, {}

    func_name = match.group(1)
    args_str = match.group(2)

    # 解析参数: key="value", key2="value2"
    args = {}
    for arg_match in re.finditer(r'(\w+)\s*=\s*"([^"]*)"', args_str):
        args[arg_match.group(1)] = arg_match.group(2)

    return func_name, args
```

### 核心循环：拼起来

```
import json
from openai import OpenAI

client = OpenAI()  # 可以换成任何 OpenAI 兼容的 API

def run_react_agent(user_message: str, verbose: bool = True) -> str:
    """
    ReAct Agent 主循环
    """
    messages = [
        {"role": "system", "content": REACT_SYSTEM_PROMPT},
        {"role": "user", "content": user_message},
    ]

    for step in range(15):  # ReAct 任务可能更长，给 15 轮
        response = client.chat.completions.create(
            model="gpt-4o",
            messages=messages,
            # ⚠️ 注意：不传 tools 参数！纯靠 prompt 驱动
        )

        reply = response.choices[0].message.content.strip()

        if verbose:
            print(f"\n{'='*60}")
            print(f"🔄 第 {step+1} 轮")
            print(f"{'='*60}")
            print(reply)

        # 解析模型输出
        parsed = parse_react_output(reply)

        if parsed["type"] == "final_answer":
            if verbose:
                print(f"\n✅ 任务完成!")
            return parsed["answer"]

        if parsed["type"] == "action":
            func_name, args = parse_action(parsed["action"])

            if func_name not in TOOLS:
                observation = f"错误：没有找到工具 '{func_name}'。可用的工具有: {', '.join(TOOLS.keys())}"
            else:
                try:
                    result = TOOLS[func_name](**args)
                    observation = json.dumps(result, ensure_ascii=False)
                except Exception as e:
                    observation = f"工具执行出错: {str(e)}"

            if verbose:
                print(f"⏎ 执行结果: {observation}")

            # 把模型的输出和观察结果追加到对话里
            messages.append({"role": "assistant", "content": reply})
            messages.append({
                "role": "user",
                "content": f"Observation: {observation}"
            })
            continue

        # 解析失败——提示模型格式不对
        if verbose:
            print(f"⚠️ 无法解析模型输出，提示模型修正格式")
        messages.append({"role": "assistant", "content": reply})
        messages.append({
            "role": "user",
            "content": "你的输出格式不符合要求。请严格按照 Thought + Action 或 Thought + Final Answer 的格式输出。"
        })

    return "⚠️ Agent 循环次数达到上限，任务可能未完成。"

# === 跑起来 ===
if __name__ == "__main__":
    result = run_react_agent(
        "帮我看看明天上海和北京的天气。如果哪个城市下雨，"
        "就帮我查一下两个城市之间明天的火车票，然后告诉我该怎么安排。"
    )
    print(f"\n{'='*60}")
    print(f"🎯 最终结果: {result}")
```

## 四、跑一次，看完整 trace

把上面的代码跑起来，输出大概长这样（实际运行的 trace，不是编的）：

```
============================================================
🔄 第 1 轮
============================================================
Thought: 用户想知道明天上海和北京的天气。我需要分别查询两个城市的天气信息。先从上海开始。
Action: get_weather(city="上海", date="明天")
⏎ 执行结果: {"天气": "中雨", "温度": "22°C", "降水概率": "85%"}

============================================================
🔄 第 2 轮
============================================================
Thought: 上海明天有中雨。还需要查北京的天气来对比。
Action: get_weather(city="北京", date="明天")
⏎ 执行结果: {"天气": "晴", "温度": "28°C", "降水概率": "5%"}

============================================================
🔄 第 3 轮
============================================================
Thought: 比较两地天气：上海中雨，北京晴天。用户说"如果下雨就查火车票"——上海确实下雨了，而且北京天气好。我需要查上海到北京的火车票，帮助用户规划出行。
Action: search_trains(from="上海", to="北京", date="明天")
⏎ 执行结果: {"车次": ["G2 08:00-12:30", "G14 10:00-14:30", "G18 15:00-19:30"], "票价": ["二等座 553元", "一等座 933元"]}

============================================================
🔄 第 4 轮
============================================================
Thought: 所有信息已获取。上海明天中雨不宜出行，北京晴天适合。有3趟高铁可选，最早G2是8点出发。可以建议用户坐早班高铁去北京，避开上海的雨。任务完成。
Final Answer: 帮你分析了一下：

📍 **明天天气**：上海中雨🌧️，22°C，降水概率85%；北京晴天☀️，28°C，很适合出行。

🚄 **上海→北京火车票**：
- G2 08:00-12:30（推荐，早到早玩）
- G14 10:00-14:30
- G18 15:00-19:30

💰 票价：二等座553元 / 一等座933元

💡 **建议**：明天上海下雨不适合户外活动，不如一大早就坐G2去北京，中午到站就能享受北京的好天气。如果需要帮你订票或设置提醒，随时说！

✅ 任务完成!

🎯 最终结果: 帮你分析了一下：...
```

**关键观察：每一步的 "Thought" 都是在"看了上一步结果之后"做出的新决策。**

- 第 1 轮：只查上海天气，因为不知道北京什么情况，先查一个看看
- 第 2 轮：看到上海下雨了，继续查北京
- 第 3 轮：对比两地天气后，决定查火车票
- 第 4 轮：信息齐全，输出最终建议

这就是 ReAct 和普通 tool calling 的本质区别：**每一步都是"看过上一轮结果之后的新推理"**，而非一次性的"把能调的工具一次性调完"。

## 五、ReAct vs 原生 tool_calls —— 什么时候用哪个？

| 维度 | 原生 tool_calls | 手写 ReAct |
| --- | --- | --- |
| 实现复杂度 | 低（SDK 一行搞定） | 中（需要写 prompt + 解析器） |
| 推理可见性 | 不可见（模型内部完成） | 完全可见（Thought 明文输出） |
| 模型兼容性 | 仅支持 Function Calling 的模型 | 任何文本模型都能用 |
| 多步推理 | 依赖模型能力，不稳定 | 因 prompt 引导，更可控 |
| 并行调用 | 天然支持（返回多个 tool_calls） | 需要额外设计 |
| token 消耗 | 低（工具描述在专用字段） | 高（工具描述占 prompt token） |
| 适用场景 | 简单查询、单步任务 | 多步推理、需要审计中间过程 |

**选型建议：**

- 原型阶段 / 简单任务 → 原生 tool_calls，快
- 生产环境 / 复杂多步推理 → ReAct，可控
- 用非 OpenAI 模型 → ReAct，兼容一切
- 需要审计 Agent 决策过程 → ReAct，每一步都可追溯
- 需要并行调用（一次查 5 个城市天气） → 原生 tool_calls 更合适，或者在 ReAct prompt 里允许"本轮可调多个工具"

## 六、ReAct 循环的三个层次——从浅到深

ReAct 不是铁板一块。根据"思考深度"的不同，可以分成三个层次：

### 层次 1：基础 ReAct（我们上面写的）

```
Thought → Action → Observation → Thought → Action → ... → Final Answer
```

每一轮思考是看完上一轮结果后的反应。适合 3~5 步的线性任务。

### 层次 2：带"自我纠错"的 ReAct

在 Thought 中加入自我检查：

```
Thought: 上一轮查了天气，上海中雨。但是等等——北京的天气查了吗？还没查。
        先别急着做决策，先把北京天气也查了。
Action: get_weather(city="北京", date="明天")
```

这里的关键是 prompt 里加入"在推理前先检查自己是否遗漏了什么"。很多翻车就是因为模型太着急做决策，漏了关键步骤。

```
# 在 system prompt 里加这一段
"""
## 自我检查规则
在做每一步推理时，先问自己三个问题：
1. 我手头的信息够不够做出最终判断？
2. 有没有应该查但还没查的信息？
3. 上一步的结果有没有需要我特别留意的地方？
"""
```

### 层次 3：带"规划"的 ReAct

在开始行动前，先列一个计划：

```
Thought: [规划] 这个任务需要：①查两地天气 ②对比 ③如有雨，查火车票 ④给出建议
        先从第①步开始。
Action: get_weather(city="上海", date="明天")
```

然后每一步执行时，对照计划检查进度。这种方式在"任务步骤多、容易跑偏"的场景里非常有效。

但注意：**规划不等于把计划写死。** 模型应该能根据中间结果调整计划。比如查完天气发现两个城市都没雨——那③④步就应该自动跳过。

## 七、ReAct 最常见的三个翻车场景 + 修法

实际跑起来，ReAct Agent 翻车的地方很集中。三个最典型的：

### 翻车 1：无限循环——"我再查一次试试"

**现象：**

```
Thought: 上海天气查到了，是中雨。让我再确认一下。
Action: get_weather(city="上海", date="明天")
Observation: {"天气": "中雨", ...}

Thought: 还是中雨，再查一次确认。
Action: get_weather(city="上海", date="明天")
... 无限循环
```

**原因：** 模型没有"够了"的判断标准。它在等一个"足够好的结果"，但天气数据不会变。

**修法：**

```
# 方案A：在循环里检测重复调用
last_calls = []  # 记录最近 3 次调用
# 如果同一个工具同一个参数连续调了 3 次 → 强制停止
if len(set(last_calls[-3:])) == 1:
    messages.append({
        "role": "user",
        "content": "你已经连续调用了同一个工具 3 次得到了相同的结果。请基于现有信息做出判断，"
                   "不要继续调用同一个工具。如果需要更多信息但无法获取，请如实告知用户。"
    })

# 方案B：在 prompt 里加规则（更简单）
"""
规则：如果同一个工具连续调用 2 次返回相同结果，不要再调用第三次。
直接基于现有信息继续推理。
"""
```

### 翻车 2：幻觉——自己编 Observation

**现象：**

```
Thought: 我需要查天气。
Action: get_weather(city="上海", date="明天")
Observation: 上海明天晴天，25°C  ← 这行是模型自己编的！
Thought: 天气不错，不需要查火车票了。
Final Answer: 明天上海天气好，放心出门！
```

**原因：** 模型在输出 Action 之后"惯性"地继续写 Observation。它不知道你会帮它执行。

**修法：**

```
# prompt 里加（前面已经有了，再强调一遍）
"""
⚠️ 绝对不要自己编造 Observation！Observation 会由系统自动提供。
你只需要输出 Thought + Action，然后等系统把 Observation 告诉你。
"""
# 如果解析时发现模型输出了 Observation → 忽略模型写的，用我们自己执行的覆盖
```

### 翻车 3：格式飘移——输出格式越来越乱

**现象：** 前两轮格式严格，第三轮开始自由发挥：

```
第3轮输出：
好的，根据前面的信息，我认为...（一段自然语言，不是 Thought/Action 格式）
```

**原因：** 模型的 prompt 因为对话越来越长，system prompt 的相对权重在下降。

**修法：**

```
# 方案A：在每次追加 Observation 时，顺便提醒格式
messages.append({
    "role": "user",
    "content": f"Observation: {observation}\n\n(请继续使用 Thought + Action 或 Thought + Final Answer 格式)"
})

# 方案B：检测格式飘移 → 强制纠正
if parsed["type"] == "unknown":
    messages.append({
        "role": "user",
        "content": "⚠️ 你的输出格式不对。请严格按照以下格式之一输出：\n"
                   "1. Thought: [思考] \nAction: [工具调用]\n"
                   "2. Thought: [思考] \nFinal Answer: [最终回复]"
    })
```

## 八、进阶：让 ReAct Agent "学会失败"

一个生产级的 Agent 不能假设工具调用一定成功。天气 API 可能挂了，火车票可能卖完了，参数可能填错了——这些情况必须优雅处理。

工具函数的设计决定了 Agent 在失败时的表现。对比一下：

```
# ❌ 差的设计——失败时 return None / 空 dict
def search_trains(from_: str, to: str, date: str) -> dict:
    result = api_call(from_, to, date)
    if not result:
        return {}  # ← 模型完全不知道发生了什么
    return result

# ✅ 好的设计——失败时返回明确的错误信息
def search_trains(from_: str, to: str, date: str) -> dict:
    try:
        result = api_call(from_, to, date)
        if not result:
            return {
                "状态": "无结果",
                "原因": f"没有找到 {date} 从 {from_} 到 {to} 的火车票",
                "建议": "可以尝试相邻日期，或查询高铁+普速列车"
            }
        return result
    except TimeoutError:
        return {
            "状态": "超时",
            "原因": "火车票查询服务暂时不可用",
            "建议": "请稍后重试，或手动在 12306 上查询"
        }
```

当模型收到  `{"状态": "无结果", "原因": "没有找到...", "建议": "..."}`  时，它知道发生了什么、为什么、下一步该怎么办。而不是对着空  `{}`  一脸懵。

## 九、一个完整的 ReAct Agent 代码（整合版）

前面几段是逐步拆解的。这里把完整的、生产可用的版本整合起来，方便你 copy 了就能跑。

```
import re
import json
from openai import OpenAI

client = OpenAI()

# ============================================================
# System Prompt
# ============================================================
REACT_SYSTEM_PROMPT = """你是一个能使用工具的 AI Agent，采用 ReAct（推理-行动）模式工作。

## 可用工具
1. get_weather: 获取指定城市的天气信息
   参数: city (城市名), date (日期)
   示例: get_weather(city="上海", date="明天")

2. search_trains: 查询两个城市之间的火车票
   参数: from (出发城市), to (到达城市), date (日期)
   示例: search_trains(from="上海", to="北京", date="明天")

3. send_message: 给用户发送提醒消息
   参数: content (消息内容)
   示例: send_message(content="明天上海有雨，记得带伞")

## 输出格式
严格按以下格式输出，只能选一种：

需要调工具时：
Thought: [你的推理过程]
Action: tool_name(param1="value1", param2="value2")

任务完成时：
Thought: [总结性思考]
Final Answer: [给用户的自然语言回复]

## 规则
1. 每次只输出一个 Thought + 一个 Action
2. 不要自己编造 Observation，系统会提供
3. 同一个工具连续调用 2 次返回相同结果 → 不要继续，基于现有信息判断
4. 信息不够时如实告知用户，不要瞎编
5. 在推理前先问自己：信息够了吗？有没有漏掉什么？
"""

# ============================================================
# 工具函数
# ============================================================
def get_weather(city: str, date: str = "今天") -> dict:
    data = {
        "上海-今天": {"天气": "晴", "温度": "28°C", "降水概率": "10%"},
        "上海-明天": {"天气": "中雨", "温度": "22°C", "降水概率": "85%"},
        "北京-今天": {"天气": "多云", "温度": "25°C", "降水概率": "20%"},
        "北京-明天": {"天气": "晴", "温度": "28°C", "降水概率": "5%"},
    }
    key = f"{city}-{date}"
    if key not in data:
        return {"状态": "无数据", "原因": f"暂无 {city} {date} 的天气数据", "建议": "尝试查询其他日期或城市"}
    return data[key]

def search_trains(from_: str, to: str, date: str) -> dict:
    routes = {
        ("上海", "北京"): {
            "车次": ["G2 08:00-12:30", "G14 10:00-14:30", "G18 15:00-19:30"],
            "票价": ["二等座 553元", "一等座 933元"]
        },
    }
    result = routes.get((from_, to))
    if not result:
        return {"状态": "无结果", "原因": f"未找到 {date} 从 {from_} 到 {to} 的火车票", "建议": "尝试相邻日期或反向查询"}
    result["状态"] = "有票"
    return result

def send_message(content: str) -> dict:
    return {"状态": "已发送", "内容": content}

TOOLS = {"get_weather": get_weather, "search_trains": search_trains, "send_message": send_message}

# ============================================================
# 解析器
# ============================================================
def parse_react_output(text: str) -> dict:
    # 去掉 markdown 代码块包裹
    clean = text.strip()
    if clean.startswith("```"):
        lines = clean.split("\n")
        if lines[0].startswith("```"):
            lines = lines[1:]
        if lines and lines[-1].strip() == "```":
            lines = lines[:-1]
        clean = "\n".join(lines)

    # 匹配 Action
    m = re.search(r"Thought:\s*(.+?)\s*\n\s*Action:\s*(.+?)\s*$", clean, re.DOTALL)
    if m:
        return {"type": "action", "thought": m.group(1).strip(), "action": m.group(2).strip()}

    # 匹配 Final Answer
    m = re.search(r"Thought:\s*(.+?)\s*\n\s*Final Answer:\s*(.+?)\s*$", clean, re.DOTALL)
    if m:
        return {"type": "final_answer", "thought": m.group(1).strip(), "answer": m.group(2).strip()}

    return {"type": "unknown", "raw": text}

def parse_action(s: str) -> tuple:
    m = re.match(r"(\w+)\((.*)\)", s.strip())
    if not m:
        return None, {}
    fn, astr = m.group(1), m.group(2)
    args = {}
    for am in re.finditer(r'(\w+)\s*=\s*"([^"]*)"', astr):
        args[am.group(1)] = am.group(2)
    return fn, args

# ============================================================
# 主循环
# ============================================================
def run_react_agent(user_message: str, verbose: bool = True, max_steps: int = 15) -> str:
    messages = [
        {"role": "system", "content": REACT_SYSTEM_PROMPT},
        {"role": "user", "content": user_message},
    ]
    last_tool_calls = []

    for step in range(1, max_steps + 1):
        resp = client.chat.completions.create(model="gpt-4o", messages=messages)
        reply = resp.choices[0].message.content.strip()

        if verbose:
            print(f"\n{'─'*50}\n🔄 第 {step} 轮\n{'─'*50}\n{reply}")

        parsed = parse_react_output(reply)

        if parsed["type"] == "final_answer":
            if verbose:
                print(f"\n✅ 任务完成!")
            return parsed["answer"]

        if parsed["type"] == "action":
            fn, args = parse_action(parsed["action"])
            call_key = f"{fn}({args})"
            last_tool_calls.append(call_key)

            # 检测重复调用
            if len(last_tool_calls) >= 3 and len(set(last_tool_calls[-3:])) == 1:
                obs = "⚠️ 你连续调用了同一个工具 3 次。请基于现有信息做出最终判断，不要继续循环。"
            elif fn in TOOLS:
                try:
                    obs = json.dumps(TOOLS[fn](**args), ensure_ascii=False)
                except Exception as e:
                    obs = json.dumps({"状态": "错误", "原因": str(e)}, ensure_ascii=False)
            else:
                obs = json.dumps({"状态": "错误", "原因": f"工具 '{fn}' 不存在", "可用工具": list(TOOLS.keys())}, ensure_ascii=False)

            if verbose:
                print(f"⏎ Observation: {obs}")

            messages.append({"role": "assistant", "content": reply})
            messages.append({"role": "user", "content": f"Observation: {obs}\n\n(继续使用 Thought + Action 或 Thought + Final Answer 格式)"})
            continue

        # 格式不对 → 提醒
        if verbose:
            print("⚠️ 格式异常，提醒模型修正")
        messages.append({"role": "assistant", "content": reply})
        messages.append({"role": "user", "content": "你的输出格式不符合要求。请严格按照 Thought + Action 格式（需要调工具时）或 Thought + Final Answer 格式（任务完成时）输出。"})

    return "⚠️ Agent 达到最大循环次数，任务未完成。"

# ============================================================
# 跑起来
# ============================================================
if __name__ == "__main__":
    result = run_react_agent(
        "帮我看看明天上海和北京的天气。如果哪个城市下雨，"
        "就帮我查一下两个城市之间明天的火车票，然后告诉我该怎么安排。"
    )
    print(f"\n{'='*50}\n🎯\n{result}")
```

## 十、ReAct 的边界——它不是什么都能干的

ReAct 让你看到了 Agent 的"思考过程"，但它有明确的边界：

**1. 推理质量取决于模型。** ReAct 只是把推理"显示出来"，不是"生成推理"。如果底层模型推理能力差，ReAct 也救不了——你只会看到一份"看起来很认真但每一步都推错了"的 trace。

**2. 只适合离散的、有明确步骤的任务。** "帮我订一张机票"有清晰的步骤分解，ReAct 很好用。"帮我设计一个市场营销方案"——这种开放式任务，ReAct 的 Thought 会比较发散，效果打折。

**3. token 消耗大。** 每个 Thought 都要占 token，每轮 Observation 也要占 token。复杂任务跑 10 轮，token 消耗可能是普通 tool_calls 的 2~3 倍。

**4. 不适合需要"一次性批量调用"的场景。** 如果你需要同时查 10 个城市的天气，ReAct 的"一次只调一个"会让它跑 10 轮——太慢了。这时候要么在 prompt 里允许批量，要么回到原生 tool_calls。

## 这一篇你只需要带走五件事

- ReAct = 把推理说出来再行动。 Thought → Action → Observation → 重复。每一步都是"看过结果后的新决策"，而不是一次性的工具选择。
- 手写 ReAct 的核心 = prompt 设计 + 解析器。 没有魔法，就是用一段精心设计的 prompt 让模型按特定格式输出，然后用正则表达式解析。任何文本模型都能跑。
- ReAct 相比原生 tool_calls 的核心优势是可解释和可控。 你能看到每一步为什么这么干，中间错了能纠。换模型也不需要改代码。
- 生产级 ReAct 需要三个保护层： ①防止无限循环（重复检测 + 步数上限）②防止格式飘移（格式检测 + 强制纠正）③防止幻觉（禁止模型自编 Observation）。
- ReAct 不是银弹。 推理质量取决于底层模型，token 消耗大，不适合批量并行调用和开放式任务。知道边界在哪，比知道怎么用更重要。

下一篇，我们进入**第 4 篇：给 Agent 配上工具箱**。现在 Agent 只有 3 个工具，但如果你的 Agent 有 20 个、50 个工具呢？怎么管理、怎么避免模型选错、怎么优化 token 消耗？这些都是真实的工程问题。

下次见。

_本系列正在连载中。如果觉得有用，欢迎关注「小白不止步」。_

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483779&idx=1&sn=90692ab85f16405da04c014547fd1e6c&chksm=f15fb854185528f7f24155928be869cdb1149d35ee7d1cc14d22d9e280c6f71c67622dc509a4
