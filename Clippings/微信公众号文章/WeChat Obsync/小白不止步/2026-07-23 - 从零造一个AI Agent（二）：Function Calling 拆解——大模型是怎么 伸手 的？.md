---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483775&idx=1&sn=62ed9f37eb363350bc84ba78d59bf15a&chksm=f19d29415c432bfdf8df1f06087172f6d591ad180e8ecef0d6bda40ef3f95256dca364cfe27d"
title: "从零造一个AI Agent（二）：Function Calling 拆解——大模型是怎么\"伸手\"的？"
account: "小白不止步"
published_at: "2026-07-23 12:07:03"
saved_at: "2026-12-19 18:03:32"
sync_id: "art_b354fc3fbdf94896aa9c791a8955c0ac"
parse_status: "ok"
---

# 从零造一个AI Agent（二）：Function Calling 拆解——大模型是怎么"伸手"的？

# 从零造一个 AI Agent（二）：Function Calling 拆解——大模型是怎么"伸手"的？

你好，我是小白。

上一篇我们用了 60 行 Python，从零搭出了一个能查天气、能发提醒的 Agent。关键代码长这样：

```
response = client.chat.completions.create(
    model="gpt-4o",
    messages=messages,
    tools=tools,  # ← 把工具说明书塞进去
)
```

就这一行，大模型突然"知道"它能调  `get_weather`  和  `send_message`  了。然后我们根据它返回的  `tool_calls` ，帮它真的执行了函数，把结果塞回  `messages` ，循环继续。

但问题来了—— **这一行代码背后到底发生了什么？**

大模型不是只能处理文字吗？你把一段 JSON Schema 扔给它，它怎么就"看懂"了？它怎么"决定"该调哪个工具？参数又是怎么填出来的？如果工具描述写得太模糊会发生什么？

这些问题的答案，就是 Function Calling 的底层逻辑。不搞清楚这些，你写的 Agent 永远是在"碰运气"——运气好用对了工具，运气不好翻车了你也不知道为什么。

这一篇，我们把 Function Calling 从头到尾拆开来看。

## 一、Function Calling 到底是什么？

先纠正一个常见的误解。

**Function Calling 不是大模型"调用"了你的函数。**

大模型没有执行任何代码。它甚至不知道你的函数存在。整个过程是：

- 你把工具的描述（JSON Schema）当成 prompt 的一部分发给模型
- 模型读完用户消息和工具描述后，输出一段结构化 JSON，说"我想调这个工具，参数是这些"
- 你的代码 解析这段 JSON，真正执行函数
- 你的代码 把执行结果发回给模型

所以准确地说，Function Calling 做的事是：**让大模型输出一段"调用指令"，你的代码负责执行。**

把这段"调用指令"拆开，它包含两个关键决策：

- 选哪个工具？ （从你给的候选列表里挑一个）
- 填什么参数？ （从用户的自然语言里提取出参数值）

这两个决策凭的是什么？答案就藏在  `tools`  参数里。

## 二、把 tools 参数拆开——模型到底"看"到了什么？

回顾上一篇我们写的工具定义：

```
tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "获取指定城市在指定日期的天气信息，返回天气状况、温度和降水概率",
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {
                        "type": "string",
                        "description": "城市名，如 上海、北京"
                    },
                    "date": {
                        "type": "string",
                        "description": "日期，如 今天、明天、2025-01-15"
                    }
                },
                "required": ["city"]
            }
        }
    },
    {
        "type": "function",
        "function": {
            "name": "send_message",
            "description": "给用户发送一条提醒或通知消息",
            "parameters": {
                "type": "object",
                "properties": {
                    "content": {
                        "type": "string",
                        "description": "要发送的消息内容"
                    }
                },
                "required": ["content"]
            }
        }
    }
]
```

这段 JSON 在发给大模型之前，会被 OpenAI 的 SDK 转换成一个特殊的系统消息，追加到 prompt 里。不同的模型提供商处理方式略有不同，但本质上都是：**把工具描述"翻译"成大模型能理解的自然语言格式。**

也就是说，模型收到的不是 JSON，而是类似这样的文字（简化示意）：

```
你可以使用以下函数：

函数名: get_weather
描述: 获取指定城市在指定日期的天气信息，返回天气状况、温度和降水概率
参数:
  - city (string, 必填): 城市名，如 上海、北京
  - date (string, 可选): 日期，如 今天、明天、2025-01-15

函数名: send_message
描述: 给用户发送一条提醒或通知消息
参数:
  - content (string, 必填): 要发送的消息内容

当你需要调用函数时，请输出一个包含函数名和参数的 JSON 对象。
```

**关键洞察：模型是用"语义匹配"来选工具的，不是用"规则匹配"。**

它不是看到"天气"两个字就调  `get_weather` 。它是理解了你的描述之后，在语义层面上判断"这个工具能不能帮用户解决当前的问题"。

这就是为什么  `description`  是整个工具定义里最重要的字段——它是模型判断"该不该用这个工具"的唯一依据。

## 三、一个实验：故意把 description 写烂

理论说完了，来做个实验。我们把  `get_weather`  的描述改成模糊版本，看看会发生什么。

```
# ❌ 烂版本——描述太含糊
{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "获取信息",  # ← 就四个字
        "parameters": {
            "type": "object",
            "properties": {
                "city": {"type": "string", "description": "名称"},
                "date": {"type": "string", "description": "时间"},
            },
            "required": ["city"]
        }
    }
}
```

然后问同样的问题："明天上海下雨吗？需要带伞提醒我一下。"

模型收到这个工具描述后，它的"内心活动"大概是：

> 用户想知道明天上海下雨吗……我有个工具叫  `get_weather` ，描述是"获取信息"……什么信息？天气信息？还是城市信息？还是航班信息？不知道。
> 参数  `city`  描述是"名称"，什么名称？城市名？人名？公司名？参数  `date`  描述是"时间"，什么时间？出发时间？查询时间？
> 算了，不太确定，我自己编一个回答吧。

于是模型可能直接**不调工具**，自己瞎编一个天气回复给你。

反之，如果把描述写好：

```
# ✅ 好版本——描述精确
"description": "获取指定城市在指定日期的天气信息，返回天气状况、温度和降水概率"
"city": {"description": "城市名，如 上海、北京"}
"date": {"description": "日期，如 今天、明天、2025-01-15"}
```

模型读完后：

> 哦，这个工具能查天气，返回天气状况、温度和降水概率。用户问的是"明天上海下雨吗"——下雨属于天气状况，正好对上了。 `city`  填"上海"， `date`  填"明天"。没问题，调它。

**同一个模型，同一个问题，唯一的变量是 description 写得好不好。结果差了一个"调不调工具"的决定。**

### description 的三条黄金法则

基于上面的实验，写工具描述时记住三条：

**① 说清楚"干什么"和"返回什么"。** 别只写"获取天气"，要写"获取指定城市在指定日期的天气信息，返回天气状况、温度和降水概率"。模型需要知道返回什么，才能判断"这个结果对我接下来的推理有没有用"。

**② 参数描述要给出示例。**  `"city": {"description": "城市名，如 上海、北京"}`  里的"如 上海、北京"是关键。它不仅告诉模型这个参数的语义，还给了格式参考。模型知道填"上海"而不是"上海市浦东新区"。

**③ 区分度要够。** 如果你的 Agent 有两个工具： `search_web`  和  `search_knowledge_base` ，描述只写"搜索"和"搜索"——模型分不清。要写出差异： `search_web`  写"从互联网搜索最新信息"， `search_knowledge_base`  写"从内部知识库搜索公司文档"。

## 四、参数是怎么"填"出来的？

选对了工具只是第一步。参数填对同样关键。

模型填参数的过程，本质上是从用户消息中做**信息抽取**。来看几个例子：

| 用户消息 | 模型怎么填 city | 模型怎么填 date |
| --- | --- | --- |
| "明天上海会下雨吗？" |  `"上海"`  |  `"明天"`  |
| "北京这周末天气怎么样？" |  `"北京"`  |  `"这周末"`  ← 注意，模型可能会填相对日期 |
| "帮我查天气" | 可能留空或瞎填 ← **问题** | 可能留空或瞎填 ← **问题** |
| "我想知道杭州后天会不会下雪" |  `"杭州"`  |  `"后天"`  |

几个关键发现：

**① 模型会自动做"指代消解"。** "这周末"、"后天"、"明天"——这些是相对时间，模型会保留原文（因为你的函数可能自己处理），也可能直接转成绝对日期。取决于你的参数描述怎么引导。

**② 缺少必要信息时，模型的行为不确定。** 如果用户说"帮我查天气"，没提城市—— `city`  是必填参数，模型可能会：

- 填一个默认值（如 "北京"）——瞎猜
- 返回一个追问（如"请问你想查哪个城市的天气？"）——更理想
- 直接不调工具，自己编一个回复——最差

这引出了一个重要问题：**required 字段不是万能的。** 它告诉模型"这个参数必须填"，但模型可能在缺少信息时仍然强行填一个。

**③ 参数类型约束很重要。** 如果你写了  `"type": "integer"` ，模型基本不会填  `"上海"` 。类型约束是防止低级错误的第一道防线。但如果你写了  `"type": "string"` ，模型可能填任何东西——所以  `description`  里的示例同样重要。

### 参数设计的实战建议

```
# ❌ 想当然的设计
"parameters": {
    "properties": {
        "query": {"type": "string", "description": "查询内容"},
        "limit": {"type": "integer", "description": "数量"},
    }
}

# ✅ 经过思考的设计
"parameters": {
    "properties": {
        "query": {
            "type": "string",
            "description": "搜索关键词，支持中文和英文，如 'Python教程'、'machine learning'"
        },
        "limit": {
            "type": "integer",
            "description": "返回结果的最大数量，默认 10，范围 1-50",
            "default": 10,
            "minimum": 1,
            "maximum": 50
        }
    },
    "required": ["query"]
}
```

多了什么？ `default` （默认值）、 `minimum` / `maximum` （范围约束）、更具体的描述和示例。每多一个约束，模型填错参数的概率就降一点。

## 五、手写一个 tool call 循环——理解底层到底在干什么

上一篇我们用了 OpenAI SDK 的  `tools`  参数和  `msg.tool_calls` ，一行代码搞定。但如果你用的是不支持原生 Function Calling 的模型（比如早期的开源模型），或者你想理解底层原理——你需要手写整个流程。

手写版的核心逻辑：**把工具描述拼到 prompt 里 → 让模型输出 JSON → 解析 JSON → 执行函数 → 把结果拼回去。**

```
import json
from openai import OpenAI

client = OpenAI()

# 把工具描述转成 prompt 里的文字
TOOL_PROMPT = """
你可以调用以下函数来完成用户的请求。当你需要调用函数时，请严格按照以下 JSON 格式输出，
不要输出任何其他内容：

{"function": "函数名", "arguments": {"参数名": "参数值"}}

可用的函数：

1. get_weather - 获取指定城市在指定日期的天气信息，返回天气状况、温度和降水概率
   参数:
     - city (string, 必填): 城市名，如 上海、北京
     - date (string, 可选): 日期，如 今天、明天、2025-01-15

2. send_message - 给用户发送一条提醒或通知消息
   参数:
     - content (string, 必填): 要发送的消息内容

如果不需要调用任何函数，直接回复用户即可。
"""

# 工具执行器（和上一篇一样）
def get_weather(city: str, date: str = "今天") -> dict:
    weather_data = {
        "上海-今天": {"天气": "晴", "温度": "28°C", "降水概率": "10%"},
        "上海-明天": {"天气": "中雨", "温度": "22°C", "降水概率": "85%"},
        "北京-今天": {"天气": "多云", "温度": "25°C", "降水概率": "20%"},
        "北京-明天": {"天气": "阴", "温度": "20°C", "降水概率": "40%"},
    }
    return weather_data.get(f"{city}-{date}", {"天气": "未知", "温度": "未知"})

def send_message(content: str) -> bool:
    print(f"📩 已发送消息: {content}")
    return True

available_functions = {
    "get_weather": get_weather,
    "send_message": send_message,
}

def run_agent_manual(user_message: str):
    """手写版 Agent——不依赖 OpenAI 原生 tool_calls"""
    # system prompt 里放工具说明
    messages = [
        {"role": "system", "content": TOOL_PROMPT},
        {"role": "user", "content": user_message},
    ]

    for step in range(10):
        # 注意：这里不传 tools 参数，工具描述已经在 system prompt 里了
        response = client.chat.completions.create(
            model="gpt-4o",
            messages=messages,
        )

        reply = response.choices[0].message.content.strip()
        print(f"\n📝 第 {step+1} 轮，模型输出: {reply[:200]}...")

        # 尝试解析 JSON——看模型是不是想调工具
        try:
            # 处理可能被 markdown 代码块包裹的情况
            if "```" in reply:
                reply = reply.split("```")[1]
                if reply.startswith("json"):
                    reply = reply[4:]
                reply = reply.strip()

            command = json.loads(reply)
            func_name = command.get("function", "")
            func_args = command.get("arguments", {})

            if func_name in available_functions:
                print(f"🔧 执行: {func_name}({func_args})")
                result = available_functions[func_name](**func_args)

                # 把"我调了什么 + 结果是什么"追加到对话
                messages.append({"role": "assistant", "content": reply})
                messages.append({
                    "role": "user",
                    "content": f"函数 {func_name} 的执行结果: {json.dumps(result, ensure_ascii=False)}"
                })
                continue  # 继续循环，让模型看结果后决定下一步

        except (json.JSONDecodeError, KeyError, IndexError):
            pass

        # 解析失败或没有 tool call → 模型在正常回复 → 任务结束
        print(f"🤖 Agent 最终回复: {reply}")
        return

    print("⚠️ Agent 循环达到上限")

# 跑一下
run_agent_manual("明天上海下雨吗？需要带伞提醒我一下")
```

运行输出大概是这样：

```
📝 第 1 轮，模型输出: {"function": "get_weather", "arguments": {"city": "上海", "date": "明天"}}
🔧 执行: get_weather({'city': '上海', 'date': '明天'})

📝 第 2 轮，模型输出: {"function": "send_message", "arguments": {"content": "明天上海有中雨，温度22°C，降水概率85%，记得带伞！☔"}}
🔧 执行: send_message({'content': '明天上海有中雨...'})

📝 第 3 轮，模型输出: 已为您查询了明天上海的天气——中雨，22°C，降水概率85%。提醒消息已发送，出门记得带伞！
🤖 Agent 最终回复: 已为您查询了...
```

### 手写版 vs SDK 原生版，差别在哪？

|  | SDK 原生 tool_calls | 手写 prompt 版 |
| --- | --- | --- |
| 工具描述格式 | JSON Schema（结构化） | 自然语言（自由文本） |
| 模型输出格式 | 结构化的 tool_calls 字段 | 自由文本，自己解析 |
| 模型兼容性 | 仅支持 Function Calling 的模型 | 任何模型都能用，只要它够聪明 |
| 可靠性 | 高（格式固定，解析不会出错） | 中低（模型可能不遵循 JSON 格式） |
| token 消耗 | 工具描述占用额外 token | 工具描述占用 prompt token |
| 适用场景 | 生产环境 | 学习原理、兼容非 OpenAI 模型 |

**核心结论：原生 Function Calling 的本质，就是把"手写 prompt 版"的格式约定变成了模型内部的"原生能力"。** 底层做的事情是一样的——模型收到工具描述 → 做语义匹配 → 决定调哪个工具 → 输出调用指令。只是原生版更可靠、更方便。

## 六、一个你可能没想过的问题：多个工具怎么选？

上一篇我们只有 2 个工具，选择简单。但如果你的 Agent 有 10 个、20 个工具呢？

假设你有这些工具：

```
- get_weather: 查天气
- send_email: 发邮件
- search_web: 搜索互联网
- create_calendar_event: 创建日历事件
- get_stock_price: 查股价
- translate_text: 翻译文本
- summarize_article: 总结文章
- generate_image: 生成图片
- ... 还有 12 个
```

用户说："帮我查一下明天上海的天气，如果下雨就发邮件提醒我带伞。"

模型需要从 20 个工具里挑出 2 个（ `get_weather`  +  `send_email` ），然后按正确的顺序调用。

**模型是怎么做到的？**

答案和你猜的一样—— **语义匹配。** 模型把每个工具的  `description`  和用户意图做语义相似度计算，选出最相关的那个。这不是关键词匹配，而是真正的语义理解。

但这也带来一个工程问题：**工具越多，模型选错的概率越高。**

尤其是当你有两个功能相似的工具有：

```
- search_web: "从互联网搜索信息"
- search_knowledge_base: "从内部知识库搜索信息"
```

用户说"帮我搜索一下 X 项目的文档"——模型可能选  `search_web` ，可能选  `search_knowledge_base` ，也可能两个都选。没有明确区分度的 description 是选错的根源。

### 多工具环境的最佳实践

**① 每个工具只做一件事。** 如果一个工具有 5 个可选参数导致它能干 5 种不同的活——拆成 5 个工具。模型更擅长"从多个简单工具里选一个"而不是"理解一个复杂工具的所有用法"。

**② description 要写清楚触发条件。** 不止写"这个工具干什么"，还要写"什么时候该用它"。

```
# ❌ 太简单
"description": "搜索信息"

# ✅ 有触发条件
"description": "从公司内部知识库搜索文档、Wiki 和项目资料。当用户询问关于公司内部流程、项目信息、技术文档时使用。不用于搜索互联网公开信息。"
```

**③ 区分度不够时，加  `usage_notes` 。** 在 description 里明确写"用于 XX 场景，不要用于 YY 场景"。

```
"description": "从互联网搜索最新公开信息。用于查找新闻、行业动态、开源项目。不要用于搜索公司内部文档（请用 search_knowledge_base）。"
```

## 七、常见翻车现场 + 怎么修

搞 Function Calling 最容易踩的坑，我帮你整理好了。

### 翻车 1：模型选错了工具

**现象：** 用户问"帮我查下苹果股价"，模型调了  `search_web`  而不是  `get_stock_price` 。

**原因：**  `search_web`  的 description 写了"搜索任何信息"，太泛了。

**修法：** 把  `search_web`  的 description 改成"搜索互联网上的网页、新闻、文章等文本内容。不用于查询股价、天气、日历等结构化数据。"同时在  `get_stock_price`  的 description 里明确写"当用户询问股票价格、股价、股票行情时使用"。

### 翻车 2：参数填错了

**现象：** 用户说"帮我查下上海明天的天气"，模型给  `date`  填了  `"上海"` 。

**原因：** 参数描述不够清晰，模型搞混了 city 和 date。

**修法：**

```
"city": {"description": "城市名称，只能是城市名，如 上海、北京、深圳。不要填日期、不要填区县"}
"date": {"description": "日期，如 今天、明天、后天、2025-01-15。不要填城市名"}
```

### 翻车 3：模型不调工具，自己编答案

**现象：** 用户问"今天北京天气怎么样"，模型直接回复"今天北京天气晴朗，25°C"——但这是它编的，根本没调  `get_weather` 。

**原因：** 工具描述写得太模糊，模型不确定该不该用；或者模型的训练数据里有大量天气信息，它觉得"我自己知道"。

**修法：**

- 在 system prompt 里加一句："遇到需要实时数据的问题（天气、股价、新闻等）， 必须调用工具获取，不得凭记忆回答。 "
- 把工具描述的触发条件写得更明确。

### 翻车 4：模型无限循环调工具

**现象：** Agent 调了一个工具，看了结果，不满意，又调一次，又不满意……

**原因：** 工具返回的结果格式让模型困惑。比如返回了空数据，或者返回的错误信息不够明确，模型以为"没调到，再试一次"。

**修法：**

- 设循环上限（你已经做了—— `for _ in range(10)` ）。
- 工具返回结果里明确写"失败原因"，让模型知道不是调错了参数，而是确实没有数据。
- 在 system prompt 里加规则："如果同一个工具连续调用 2 次返回相同结果，说明数据确实不可用，请告知用户。"

## 八、从"能跑"到"跑得好"——工具定义的迭代清单

写工具定义不是一次性的。上线之后，你会发现模型的选择行为总有不符合预期的地方。下面是一份迭代检查清单：

- 每个工具都经过 3 个以上真实用例的测试 ——用户可能用完全不同的说法表达同一个需求
- description 包含"做什么 + 返回什么 + 什么时候用" ——三要素缺一不可
- 参数 description 包含示例 —— `"如 上海、北京"`  比  `"城市名"`  强 10 倍
- 功能相似的工具有明确区分 ——在各自 description 里写明"用于 XX，不用于 YY"
- required 字段准确 ——只标记真正必填的，不要把"常用但可选的"标成必填
- 有类型约束和范围约束 —— `type` 、 `minimum` 、 `maximum` 、 `enum`  能加上就加上
- system prompt 有兜底规则 ——"不确定时优先调工具"或"不确定时优先问用户"，根据场景选一个

## 这一篇你只需要带走五件事

- Function Calling ≠ 模型执行了函数。 模型只输出"调用指令"，你的代码负责执行。模型是大脑，你的代码是手。
- description 是工具定义里最重要的字段。 它不是注释，是模型判断"该不该用这个工具"的唯一依据。写好 description，Agent 对了一半。
- 参数填对靠的是信息抽取。 给示例、加约束、设默认值——每多一个设计，模型填错的概率就降一点。
- 手写 tool call 循环 = 把工具描述拼进 prompt + 让模型输出 JSON + 你的代码解析执行。 如果哪天你用了一个不支持原生 Function Calling 的模型，这套手写方案就是你兜底的手段。
- 多工具环境需要刻意设计区分度。 相似的工具要在 description 里明确写"用于 XX 场景，不要用于 YY 场景"，否则模型大概率选错。

下一篇，我们进入 Agent 的心脏—— **ReAct 循环**。你会看到 Thought → Action → Observation 这三个步骤怎么组成一个完整的推理-行动闭环。我们会写一个不依赖任何框架的纯 ReAct 实现，让 Agent 在每一步都"说出自己的思考过程"。那才是真正理解 Agent 的分水岭。

下次见。

_本系列正在连载中。如果觉得有用，欢迎关注「小白不止步」。_

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483775&idx=1&sn=62ed9f37eb363350bc84ba78d59bf15a&chksm=f19d29415c432bfdf8df1f06087172f6d591ad180e8ecef0d6bda40ef3f95256dca364cfe27d
