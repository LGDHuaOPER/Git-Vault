---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247484383&idx=1&sn=f4bc9959185c1bcca920d0f48c4bb3f2&chksm=f5efe912122f8e139e5e3634cd93390c53da350fe1c77e104b9eb85bc768b6101b6c807f7f59"
title: "第04篇 | 工具调用（Function Calling）的原理与手写实现"
account: "AI学习与进阶"
published_at: "2026-10-27 13:08:25"
saved_at: "2026-12-31 09:56:39"
sync_id: "art_c9aa8187096e45fda254a8f43f7ad911"
parse_status: "ok"
---

# 第04篇 | 工具调用（Function Calling）的原理与手写实现

> 第02篇我们已经“用过”工具调用，但那只是照着协议填空。这篇把协议本身拆开：schema 的每个字段是给谁看的、模型怎么“选择”工具、参数填错了怎么办。最后做一件多数教程不会做的事——不用 SDK 的 tools 参数，把这套协议用手写提示词的方式重新实现一遍。做完你会发现：工具调用不是魔法，只是一份格式约定。

## 一、schema：写给模型看的接口文档

先修正一个常见误解：模型看不到你的函数代码，它只看得到 schema。函数体写得再漂亮，模型也不知道；它能依据的只有那份 JSON 格式的说明书。所以 schema 的质量直接决定工具好不好用：

![](附件资源/第04篇%20工具调用（Function%20Calling）的原理与手写实现/img_1.png)

五个关键字段，按重要性排序：

- description（最重要） ：模型判断“何时用、何时不用”的唯一依据。要写清适用范围、不支持的场景、返回什么。“查询指定城市当前的天气情况。仅支持国内主要城市，不提供未来天气预报”就比“查询天气”好用得多。
- parameters.properties ：每个参数的类型与含义。说明写得越具体，模型填参越准。
- enum（枚举） ：能枚举的参数尽量枚举（如城市白名单），把模型的填写范围限制住，从源头避免“参数幻觉”——模型编造不存在的值。
- required ：必填项。只列真正必需的，漏填时接口会直接报错。
- name ：工具的唯一标识，用动词短语命名（get_weather、search_order），一眼能看出用途。

经验法则：一个工具一半的工作量在 schema 的文字上。这也是后面工具设计专题的核心观点，先在这里立个碑。

## 二、模型是怎么“选择”工具的

把幻觉揭开：所谓“模型调用工具”，实际发生的事情是——

- 你把所有工具的 schema 随请求发给模型；
- 模型服务把这些 schema 拼进模型的输入；
- 模型在训练时学过“需要外部信息时，输出特定格式的结构化数据”；
- 于是它返回一段 JSON（tool_calls），声明“我想用某工具、参数是这些”。

注意第 4 步：模型返回的只是声明，函数从未在模型那边执行。而且这个“选择”不是精确的规则匹配，是概率行为——所以它会犯三类典型错误：

- 选错工具 ：该用 A 却用了 B → 改进 description，写清边界；
- 参数幻觉 ：给枚举外的值、编造不存在的参数 → 用 enum 和 required 约束，程序里再做校验；
- 该调不调 ：明明需要外部信息却直接硬答 → 在 system 提示词里明确要求。

## 三、tool_call_id：消息配对的身份证

上一篇提过 messages.append(msg) 不能省，这里补充另一半：tool 消息必须带 tool_call_id，与 assistant 消息里的 tool_calls 一一对应。

这在并行工具调用时尤其重要：一次响应里模型可能同时返回多个 tool_calls（比如同时查两个城市的天气），每个都有唯一的 id。回填时程序要为每个 id 生成一条 tool 消息，少一条、多一条、id 对不上，接口都会直接拒绝。SDK 在这里充当了严格的门卫——这是“用 SDK”比“手写”省心的地方之一。

## 四、错误回填：Agent 容错的第一课

工具执行可能失败：参数非法、网络超时、业务异常。失败之后怎么办，是 Agent 工程和“API 调用脚本”的分水岭：

![](附件资源/第04篇%20工具调用（Function%20Calling）的原理与手写实现/img_2.png)

方式一是把异常往上抛，循环终止——最直观，也最差。方式二是把错误信息当作工具结果回填给模型：模型读到“错误：不支持的商品 '西瓜'”，会自己决定换个说法重查、放弃该路径、或者如实告诉用户查不到。

失败从“终结任务的事故”变成了“上下文里的普通信息”，Agent 由此获得自我修复的能力。上一篇的 max_steps 是防失控的保险丝，这一篇的错误回填是让 Agent “跌倒了爬起来”的第一步，也是后面反思模式（Reflection）的地基。

## 五、手写实现：拿掉 tools 参数

SDK 的 tools 参数本质上只做了两件事：把 schema 拼进请求、校验响应格式。我们把它拿掉——工具说明书写成 system 提示词里的普通文本，要求模型输出固定格式的 JSON，程序自己解析、执行、回填。亲手做一遍，协议就没有任何神秘感了。

## 六、看代码

第一段：SDK 正规写法（两个工具协作：先查单价、再算总价，并演示参数校验与错误回填）：

```python
# tool_call_sdk.py —— SDK 版：多工具协作 + 参数校验 + 错误回填

import json

from openai import OpenAI

client = OpenAI(api_key=”你的API Key”, base_url=”https://api.openai.com/v1”)

MODEL = ”gpt-4o-mini”

def calculator(expression: str) -> str:

    ”””计算四则运算表达式（演示版，仅允许数字与运算符）”””

    allowed = set(”0123456789+-*/(). ”)

    if not set(expression) <= allowed:

        return ”错误：表达式包含不允许的字符”

    try:

        return str(eval(expression))

    except Exception as e:

        return f”错误：{e}”

def query_price(item: str) -> str:

    ”””查询水果单价（演示用假数据）”””

    prices = {”苹果”: 3.5, ”橘子”: 5.8, ”香蕉”: 2.9}

    if item not in prices:

        return f”错误：没有名为'{item}'的商品，仅支持苹果、橘子、香蕉”

    return str(prices[item])

tools = [

    {”type”: ”function”, ”function”: {

        ”name”: ”calculator”,

        ”description”: ”计算一个四则运算表达式。凡是需要数学计算的地方都必须使用它，不要心算”,

        ”parameters”: {”type”: ”object”,

            ”properties”: {”expression”: {”type”: ”string”,

                ”description”: ”四则运算表达式，例如 '2.4*3.5'”}},

            ”required”: [”expression”]}}},

    {”type”: ”function”, ”function”: {

        ”name”: ”query_price”,

        ”description”: ”查询水果的单价。仅支持苹果、橘子、香蕉，其他商品会返回错误”,

        ”parameters”: {”type”: ”object”,

            ”properties”: {”item”: {”type”: ”string”,

                ”enum”: [”苹果”, ”橘子”, ”香蕉”],

                ”description”: ”商品名称”}},

            ”required”: [”item”]}}},

]

TOOL_MAP = {”calculator”: calculator, ”query_price”: query_price}

VALID_ITEMS = (”苹果”, ”橘子”, ”香蕉”)

def run_agent(question: str, max_steps: int = 6) -> str:

    messages = [

        {”role”: ”system”, ”content”: ”你是购物计算助手。查价格和计算都必须用工具，禁止心算。”},

        {”role”: ”user”, ”content”: question},

    ]

    for step in range(max_steps):

        resp = client.chat.completions.create(

            model=MODEL, messages=messages, tools=tools, temperature=0)

        msg = resp.choices[0].message

        if not msg.tool_calls: # 模型给出最终回答

            return msg.content

        messages.append(msg)

        for call in msg.tool_calls:

            name = call.function.name

            args = json.loads(call.function.arguments)
            # 程序侧参数校验：enum 不是万能的，关键参数再查一遍

            if name == ”query_price” and args.get(”item”) not in VALID_ITEMS:

                result = f”错误：不支持的商品 '{args.get('item')}'”

            else:

                result = TOOL_MAP[name](**args)

            print(f”[第{step + 1}步] {name}({args}) -> {result}”)

            messages.append({”role”: ”tool”, ”tool_call_id”: call.id, ”content”: result})

    return ”已达到最大步数，任务未完成。”

if __name__ == ”__main__”:

    print(run_agent(”我想买 2.4 斤苹果和 1.5 斤橘子，一共需要付多少钱？”))
```

第二段：手写版——同样的能力，不用 tools 参数：

```python
# tool_call_manual.py —— 纯提示词版工具调用：协议的全部秘密都在这里

import json

from openai import OpenAI

client = OpenAI(api_key=”你的API Key”, base_url=”https://api.openai.com/v1”)

MODEL = ”gpt-4o-mini”

def calculator(expression: str) -> str:

    allowed = set(”0123456789+-*/(). ”)

    if not set(expression) <= allowed:

        return ”错误：表达式包含不允许的字符”

    try:

        return str(eval(expression))

    except Exception as e:

        return f”错误：{e}”

def query_price(item: str) -> str:

    prices = {”苹果”: 3.5, ”橘子”: 5.8, ”香蕉”: 2.9}

    if item not in prices:

        return f”错误：没有名为'{item}'的商品，仅支持苹果、橘子、香蕉”

    return str(prices[item])

TOOL_MAP = {”calculator”: calculator, ”query_price”: query_price}

# 工具说明书从 JSON schema 变成了普通文本，约定一个输出格式

SYSTEM_PROMPT = ”””你是一个可以使用工具的助手。可用工具如下：

1. calculator(expression) —— 计算四则运算表达式，例如 {”action”: ”calculator”, ”action_input”: {”expression”: ”2.4*3.5”}}

2. query_price(item) —— 查询水果单价，仅支持 苹果/橘子/香蕉，例如 {”action”: ”query_price”, ”action_input”: {”item”: ”苹果”}}

每次回复只能输出以下两种格式之一：

A. 需要调用工具时，只输出一行 JSON：

{”action”: ”工具名”, ”action_input”: {”参数名”: ”参数值”}}

B. 信息足够回答时，直接输出最终答案，不要输出 JSON。

注意：数学计算必须用 calculator，禁止心算。”””

def run_agent(question: str, max_steps: int = 6) -> str:

    messages = [

        {”role”: ”system”, ”content”: SYSTEM_PROMPT},

        {”role”: ”user”, ”content”: question},

    ]

    for step in range(max_steps):

        text = client.chat.completions.create(

            model=MODEL, messages=messages, temperature=0,

        ).choices[0].message.content.strip()

# 1) 尝试从输出中解析 JSON；找不到就视为最终答案

        start, end = text.find(”{”), text.rfind(”}”)

        if start == -1:

            return text

        try:

            call = json.loads(text[start:end + 1])

        except json.JSONDecodeError:

# 2) 格式错误不崩溃：提醒模型重新输出

            messages.append({”role”: ”assistant”, ”content”: text})

            messages.append({”role”: ”user”, ”content”: ”你的输出不是合法 JSON，请严格按约定格式重新输出。”})

            continue

# 3) 执行工具；出错也不崩溃：错误信息回填

        name, args = call.get(”action”), call.get(”action_input”, {})

        try:

            result = TOOL_MAP[name](**args)

        except Exception as e:

            result = f”工具执行出错：{e}”

        print(f”[第{step + 1}步] {name}({args}) -> {result}”)

# 4) 用 user 消息把结果带回对话（没有 tool 角色可用）

        messages.append({”role”: ”assistant”, ”content”: text})

        messages.append({”role”: ”user”, ”content”: f”工具执行结果：{result}\n请继续。”})

    return ”已达到最大步数，任务未完成。”

if __name__ == ”__main__”:

    print(run_agent(”我想买 2.4 斤苹果和 1.5 斤橘子，一共需要付多少钱？”))

```

## 七、逐段拆解

SDK 版的参数校验为什么还要程序做？enum 只是“建议”，模型偶尔仍会越界（尤其上下文复杂时）。关键参数在程序侧再校验一遍，配合错误回填，构成双保险。生产环境建议用 pydantic 定义参数模型，校验和报错信息都是现成的。

手写版的三处容错，各对应一种真实的失败模式：find("{") 找不到时视为最终答案——防止把模型的正常回答误判为格式错误；json.JSONDecodeError 时提醒模型重来——格式抖动是提示词版最常见的失败；except Exception 兜住工具执行的一切异常并回填——上一节讲的错误回填原则。

text[start:end + 1]的截取是必要的宽容。即使提示词里规定了“只输出 JSON”，模型偶尔也会在 JSON 前后多说一句话，截取大括号之间的部分比要求完美格式更可靠。

结果用 user 消息回填，是手写版的标志性技巧。因为没走 tools 参数，就没有 tool 角色可用，只能以 user 的名义把结果“转告”模型。这个技巧来自 Function Calling 普及之前的早期 Agent 框架，下一篇的 ReAct 会把它变成完整的方法论。

calculator 里的 eval 只是演示。它限制了字符白名单，但在真实项目里，执行模型生成的表达式必须用受限的解释器或沙箱——这是专题三“沙箱与代码执行”的主题，这里先埋个种子。

## 八、运行结果

两个脚本的任务相同，输出节奏也相似：

```javascript
[第1步] query_price({'item': '苹果'}) -> 3.5

[第2步] query_price({'item': '橘子'}) -> 5.8

[第3步] calculator({'expression': '3.5*2.4'}) -> 8.4

[第4步] calculator({'expression': '5.8*1.5'}) -> 8.7

[第5步] calculator({'expression': '8.4+8.7'}) -> 17.1

一共需要付 17.1 元。
```

注意模型自己规划了完整的执行路径：先查两个单价，再分别算金额，最后求和。这个路径不是我们写的——手写版连 tools 参数都没有，模型照样按说明书的约定一步步来。这印证了开头的结论：协议的本质是约定，而不是魔法。

## 九、延伸思考

- 生产中还是应该用 SDK 的 tools 参数。 手写版的价值在于理解原理、兼容不支持 Function Calling 的旧模型；而 SDK 走的是服务端的结构化输出通道，可靠性、并行支持、校验严格程度都更高。
- 工具一多，说明书就装不下了。 这篇只有两个工具；真实的 Agent 可能有几十上百个，schema 全部塞进提示词既贵又稀释注意力。解法是工具的动态发现与按需加载——专题三的 MCP 协议就是干这个的。
- 错误信息要写给模型看。 回填的错误信息不是给人看的日志，而是给模型的提示。“错误码 E1027”没用，“错误：城市名必须是中文全称，例如‘北京’”才能让模型自行修正。写工具时，把错误信息当成另一种 description 来写。

## 十、下一篇预告

下一篇是第05篇《ReAct：让模型学会“思考、行动、观察”》。手写版里“用文本回填工具结果”的技巧，其实是一个更古老、更通用方法论的冰山一角：ReAct——让模型把思考过程显式写出来（Thought），再决定行动（Action），看到结果（Observation）后继续思考。下一篇我们手写一个完整的 ReAct 循环，亲眼看到模型“在想什么”。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247484383&idx=1&sn=f4bc9959185c1bcca920d0f48c4bb3f2&chksm=f5efe912122f8e139e5e3634cd93390c53da350fe1c77e104b9eb85bc768b6101b6c807f7f59
