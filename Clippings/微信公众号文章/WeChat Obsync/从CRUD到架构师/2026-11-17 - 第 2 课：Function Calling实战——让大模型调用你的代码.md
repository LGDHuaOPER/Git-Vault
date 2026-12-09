---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247484349&idx=1&sn=fa62a60d5daa082835bd46b4c6b80afa&chksm=f39a7aeac4edf3fcbf4b7e96e9391a3e605d902a82c3f3f3e8661e16840725843b86883c4d9b"
title: "第 2 课：Function Calling实战——让大模型调用你的代码"
account: "从CRUD到架构师"
published_at: "2026-11-17 08:06:00"
saved_at: "2026-12-01 14:49:14"
sync_id: "art_e731137379b14998810adb4cbda15c8e"
parse_status: "ok"
---

# 第 2 课：Function Calling实战——让大模型调用你的代码

**🤖 AI Agent开发实战**

# 第 2 课：Function Calling实战——让大模型调用你的代码

发布日期：2026-11-17 · 预计阅读：18分钟 · 关键词：FunctionCalling

### 本课目标 1. 说清 LLM 的三个天生缺陷，理解 Function Calling 到底补上了哪块短板 2. 完整走通一次工具调用的生命周期（六步链路），亲手画出时序图 3. 掌握工具 Schema 的写法：description 不是注释，是写给模型看的提示词 4. 用 Python 写出一份完整可运行的代码：查天气 + 查订单两个工具，含多轮循环 5. 认清工程化的六个坑与安全红线，并知道 Java 侧（Spring AI / LangChain4j）怎么落地

🚀 **承接第 1 课：**上一课我们拆了 Agent 的架构五要素——规划、记忆、**工具使用**、反思、执行环境。当时留了一个悬念： `llm.chat(messages, tools=tools)`  里，模型到底是怎么"选中"一个工具的？那个  `tools`  参数的黑盒，就是本课的全部内容。一句话概括两者的关系：**第 1 课讲了 Agent 能"想"，本课讲 Agent 怎么"动手"**——而 Agent 能动手，靠的就是 Function Calling。

## 一、为什么需要 Function Calling：给 LLM 装上手脚

先做个思想实验。你把一个最先进的大模型拉到一个真实业务里，对它说三句话，它会给你三种不同的"无能"：

第一句："我们公司 2026 年 Q3 的营收是多少？"——它不知道。模型的训练数据有一个**知识截止点**，之后发生的事它一无所知，你公司的私有数据它更是从没见过。第二句："把 137 万乘以 0.13 再除以 1.06，精确到分。"——它大概率会给你一个看着很像、其实算错了的数。大模型是逐 token 生成的概率模型，**它擅长的是语言，不是算术**。第三句："帮我把这个订单标记为已发货，并给用户发条短信。"——它只能说"好的，建议您打开发货系统……"。它没有手，**它不能改变世界上的任何东西**。

把这三句话抽象一下，就是 LLM 的三个天生缺陷：

- 知识截止（Knowledge Cutoff） ——训练数据停在某个时间点，实时信息和私有数据一概不知；
- 算不准（No Exact Computation） ——擅长语义理解与生成，不擅长精确计算、排序、统计；
- 不能动手（No Side Effects） ——输出永远只是文字，无法查库、发请求、写文件、发消息。

更麻烦的是，这三个缺陷**靠"喂更多上下文"是治不好的**。你把整个数据库导出成文本塞给它？装不下，而且实时数据每分钟都在变。你让它"仔细算"？它没有计算器，再仔细也是概率生成。

于是答案就非常自然了：**既然模型天生不会这些，那就给它外部能力——给它手脚**。查数据的事交给 API，算数的事交给计算器，动手的事交给业务接口。模型只负责一件事：**判断"现在该用哪个工具、参数是什么"**。这个机制就叫 **Function Calling（函数调用 / 工具调用）**。

### 一句话讲透原理（本课最重要的一句话）

很多人第一次听到 "Function Calling" 会误解：以为是模型内部真的执行了那个函数。不是。**模型不执行函数，它只是告诉你该调用哪个函数、参数填什么。**

这句话请你读三遍。展开说一遍：模型接收到你注册的工具清单后，在需要的时候不再输出普通文字，而是输出一段**结构化的 JSON**，里面写着"我要调  `get_weather` ，参数是  `{"city": "上海"}` "。**真正去执行这个函数的，永远是你的代码**。模型出的只是"指令"，你的程序才是"执行者"。

这个边界极其重要，它同时是三个东西：一是**安全边界**——模型再怎么幻觉，也执行不了你没写的函数；二是**能力边界**——Agent 能干什么，等于你给了它哪些函数；三是**调试边界**——出问题时你能明确知道该查模型还是查代码。

# 同一个问题，有/没有 Function Calling 的区别

# ---- 没有工具：模型只能"根据记忆瞎猜" ----

用户: 上海明天天气怎么样？

模型: 我无法获取实时天气信息，建议您查看天气预报 App……

用户: 订单 ORD-20261103-0088 发货了吗？

模型: 抱歉，我无法访问您的订单系统。（或者更糟：编一个状态给你）

# ---- 有工具：模型负责"决策"，代码负责"执行" ----

用户: 订单 ORD-20261103-0088 发货了吗？

模型: （不输出文字，输出一段结构化指令）

{

"name": "query_order",

"arguments": { "order_id": "ORD-20261103-0088" }

}

# ↓ 你的代码拿到这段 JSON，去查真实数据库，把结果回传

# ↓ 模型再基于真实结果,生成人话回答

模型: 这笔订单已于 11 月 2 日 15:40 发货，承运商顺丰，单号 SF138……

# 注意：模型从头到尾没碰过数据库。它只是"点菜"，

# 你的代码才是"后厨"。

### Function Calling 和以前的"意图识别"到底差在哪

如果你是 Java 后端，可能第一反应是："这不就是以前做的意图识别吗？我早就做过 NLP 分类 + 槽位抽取了。" 表面像，本质完全不同。传统方案的底层是**分类问题**，Function Calling 的底层是**生成问题**。这个差别会在工程上放大成数量级的维护成本差异。

| 维度 | 传统意图识别（NLU 方案） | Function Calling |
| --- | --- | --- |
| 技术本质 | 文本分类 + 槽位序列标注 | 模型按 Schema 生成结构化输出 |
| 工具如何注册 | 标注意料、训练分类模型、写抽取规则 | 写一段 JSON Schema，塞进请求参数 |
| 新增一个工具 | 补数据、重训、评测、上线，周期以周计 | 往 tools 数组里加一个对象，改完即生效 |
| 参数抽取 | 正则 / 标注模型，同义词要人工穷举 | 模型语义理解，自然语言自动归一化 |
| 多轮依赖 | 靠状态机手工编排，分支爆炸 | 模型基于上下文自主决定调用顺序 |
| 扩展性 | 意图一多，规则互相冲突 | 线性增长，只是描述文本变长 |
| 谁来决策 | 你写的规则 / 分类器 | 模型在运行时现场决策 |

看到最后一行了吗？**这一行就是"能不能算 Agent"的分水岭**。传统方案里，工具的调用路径是你写死的；Function Calling 里，**路径是模型现场决定的**。这正是第 1 课讲的"流程由谁决定"——也是为什么 Function Calling 会被称作"Agent 的第一块基石"。

⚠️ **别把 Function Calling 当成"更聪明的意图识别"。**它最大的价值不是识别得更准，而是**把决策权从你的代码交给了模型**。代价也随之而来：不确定性、幻觉、成本、调试难度全部上升。所以本课后半段会花大力气讲护栏—— **给了模型手脚，就必须同时给它戴上手铐**。

## 二、一次完整调用的生命周期（本课核心）

原理讲完，进入本课的正菜。Function Calling 最反直觉、也最容易把人绕晕的地方，是它的**执行顺序**——一次调用要经过六步，中间来回跑两趟模型。很多人代码写不对，就是因为脑子里这条链路是断的。

先把这张图刻进脑子：

┌────────────────────────────────────────────────────────────────────────┐

│            Function Calling 一次完整调用的生命周期（六步）              │

└────────────────────────────────────────────────────────────────────────┘

① 用户提问

用户 ─────────────► 你的程序

"北京明天要下雨吗？下雨就帮我把评审会改到线上"

② 带上"工具清单"请求模型（第一趟）

你的程序 ─────────► LLM

messages = [ user 的提问 ]

tools    = [ get_weather 的 schema, update_meeting 的 schema ]

└── 注意：工具清单是和提问一起发过去的

③ 模型返回"调用意图"，它不执行任何东西

LLM ─────────────► 你的程序

finish_reason = "tool_calls"

tool_calls = [ {

"id":        "call_a1b2",

"name":      "get_weather",

"arguments": { "city": "北京", "date": "2026-11-04" }

} ]

└── 模型到此为止。它没有联网，也没有真的查天气

④ 你的代码真正执行函数（关键：这一步与模型无关）

你的程序 ─────────► 本地函数 / 内部 API / 数据库

result = get_weather(city="北京", date="2026-11-04")

= { "weather": "小雨", "rain_prob": 0.8, "temp": "9~15℃" }

⑤ 把执行结果以 tool 角色回传（第二趟）

你的程序 ─────────► LLM

messages += assistant 消息   ◄── 原样带上 tool_calls（必须！）

messages += tool 消息        ◄── tool_call_id 对上，content 是结果

⑥ 模型基于真实结果生成自然语言答复（或再次发起调用）

LLM ─────────────► 你的程序 ─────────────► 用户

"北京明天小雨（降雨概率 80%，9~15℃）。

已按你的要求把产品评审会改到线上。"

┌────────────────────────────────────────────────────────────────────────┐

│ 一句话记忆法：  提问 ─► 带工具问模型 ─► 模型说"调谁" ─► 代码执行      │

│                 ─► 结果回传 ─► 模型说人话                             │

└────────────────────────────────────────────────────────────────────────┘

### 六步拆解：每一步都容易踩坑

**第 ② 步的关键是"工具清单随请求一起发"。**工具定义不是全局配置，而是**每一次请求的入参**。这意味着你可以针对不同场景给模型不同的工具集——客服会话只给查单和退款的工具，运维会话只给只读的查询工具。这是最小权限原则在 Function Calling 里的天然实现方式。

**第 ③ 步的关键是：模型输出的不是文字，而是结构化 JSON。**而且注意  `finish_reason`  变成了  `tool_calls` （不同厂商字段名略有差异，如  `tool_calls`  /  `function_call` ），这就是你代码里的**分支判断依据**：看到这个值，就知道该走"执行工具"分支，而不是直接把内容返回给用户。

**第 ④ 步是最容易被误解的一步。**很多教程把它一笔带过，但它才是整个机制的落点：**执行发生在你的进程里**。可能是查你的 MySQL，可能是调你的内部微服务，可能是读一个本地文件。所以这个函数的安全性、幂等性、超时控制，全部由你负责——模型对此一无所知。

**第 ⑤ 步有两个必须做对的动作。**第一，**先把带  `tool_calls`  的 assistant 消息原样加回 messages**；第二，再追加一条  `role="tool"`  的消息，并让它的  `tool_call_id`  与请求里的  `id`  一一对应。这两条少一条都会报错，原因很简单：模型需要从自己的"请求"和你的"结果"之间建立对应关系，尤其是**一次返回多个 tool_calls 的时候**。

**第 ⑥ 步有一个隐蔽的分支：模型可能再次发起调用。**如果它觉得信息还不够（比如发现查订单需要先拿到 user_id），它会再输出一批  `tool_calls` ，而不是最终答案。所以你的代码不能只处理一轮—— **必须写成循环**。这就是第五节的主题。

### 把这条链路落到 messages 数组上

光看图还不够，我们把它落到真实的数据结构上。看一次"查天气 + 改会议"的完整对话历史，六步链路在 messages 里长什么样：

# 六步走完，messages 数组的完整演化过程（每次请求都全量发送）

# ---------- 第 ① 步：用户提问，数组里有 2 条 ----------

[ { "role": "system", "content": "你是能调用工具的助理，不确定的信息必须先查再答。" },

{ "role": "user",   "content": "北京明天要下雨吗？下雨就帮我把评审会改到线上" } ]

# ---------- 第 ③ 步后：追加一条 assistant 消息 ----------

[ ...,

{ "role": "assistant",

"content": null,                       # 注意：这里没有文字！

"tool_calls": [ {

"id": "call_a1b2", "type": "function",

"function": { "name": "get_weather",

"arguments": "{\"city\":\"北京\",\"date\":\"2026-11-04\"}" }

} ] } ]

# ★ arguments 是一段"JSON 字符串"，不是对象！

#   新手第一个大坑：忘了 json.loads() 就直接当 dict 用。

# ---------- 第 ⑤ 步：把执行结果以 tool 角色回传 ----------

[ ...,

{ "role": "tool",

"tool_call_id": "call_a1b2",           # 必须与上面那个 id 对上

"content": "{\"weather\":\"小雨\",\"rain_prob\":0.8}" } ]

# ---------- 第 ⑥ 步：模型看到真实结果，再发起第二轮调用 ----------

# tool_calls 变成了 update_meeting —— "下雨"条件成立，模型自己

# 决定执行第二步动作。这就是"流程由模型决定"。

{ "role": "assistant", "tool_calls": [ {

"id": "call_c3d4",

"function": { "name": "update_meeting",

"arguments": "{\"event\":\"产品评审会\",\"location\":\"线上\"}" } } ] }

# ---------- 最后一轮：没有 tool_calls，只有文字，循环结束 ----------

{ "role": "assistant",

"content": "北京明天小雨（降雨概率 80%），已把产品评审会改到线上。" }

💡 **抓住一个判断依据，就不用记六步：**每一轮循环结束后，只看模型返回里**有没有  `tool_calls` **。有 → 继续执行工具、继续循环；没有（ `finish_reason`  是正常的停止） → 输出  `content` ，结束。整段主循环的逻辑，就是这一个大 if。

回到那条 messages 数组，你会发现一件很有意思的事：**Function Calling 的"记忆"，就是这个数组本身。**模型没有记忆，它每一轮看到的都是你重新发过去的完整历史。第 1 课说的"短期记忆"，在实现层面就是这么一个不断追加的列表。这也是为什么第 3 课要专门讲上下文管理——当工具调用链越来越长，这个数组会迅速膨胀。

## 三、工具 Schema 怎么写：description 是写给模型看的提示词

链路搞清楚了，下一个问题就是：模型凭什么知道该调哪个工具？答案全在 **Schema** 里。Schema 是你和模型之间唯一的"接口文档"，它写得清楚，模型就调得准；写得含糊，模型就开始乱来。

工具 Schema 遵循 JSON Schema 规范，结构固定，四个必备字段：

-  `name`  ——函数名，模型返回时用它。建议用 动词 + 名词 的蛇形命名，如  `query_order`  、  `get_weather`  ，做到望文知义；
-  `description`  —— 功能描述，全文最关键的字段 （下面单独讲）；
-  `parameters`  ——参数定义，一个 JSON Schema 对象，含  `type`  /  `properties`  /  `required`  ；
- 每个参数的  `type`  /  `description`  /  `enum`  ——决定模型能不能把参数填对。

先看一个完整、可直接用的 Schema 示例：

# 一个完整的工具声明（放进 tools 数组里）

{ "type": "function",

"function": {

"name": "query_order",

"description": "根据订单号或用户ID查询订单详情，返回订单状态、下单时间、

金额、物流单号。适用场景：用户问'我的订单到哪了''发货了吗''多少钱'。

注意：本工具只能查询，不能修改订单状态。",

"parameters": {

"type": "object",

"properties": {

"order_id": {

"type": "string",

"description": "订单号，格式固定为 ORD-日期-序号，例如

ORD-20261103-0088。用户给的是纯数字时不要臆测补全前缀，

应先向用户确认。" },

"user_id": {

"type": "string",

"description": "用户ID，形如 U10086。与 order_id 二选一；

当用户问'我最近的订单'时用这个参数。" },

"status_filter": {

"type": "string",

"description": "按订单状态过滤。仅在用户明确指定状态时传。",

"enum": ["pending", "paid", "shipped",

"delivered", "refunded"] },

"limit": { "type": "integer",

"description": "返回的最大条数，默认 1，最大 20。",

"minimum": 1, "maximum": 20 }

},

"required": ["order_id"]

} } }

# 字段速记：

#   type       固定 "object"

#   properties 每个参数的 类型 + 描述 + 约束

#   required   哪些参数必填（模型会尽力凑齐）

#   enum       ★ 枚举是治"参数幻觉"最有效的一招

#   minimum / maximum 数值边界，同样能约束模型

### 为什么 description 是"写给模型看的提示词"

这是本课最值得记住的一个认知转换。传统开发里，注释是写给人看的，函数名是给编译器看的；**而在 Function Calling 里，description 是写给模型看的**——它是**决定模型行为的输入**，而不是文档。

这意味着：你写 description 时，不是在"填文档字段"，而是在**写提示词工程**。第 1 课说过"写工具描述本质上是在给 AI 写函数文档"，现在把这句话升级一下：**写 description 就是在给模型写一份"什么时候该用我、什么时候不该用我"的决策指南**。

对比一下同一段描述的两个版本，差别触目惊心：

# ❌ 反面示例：描述只有"是什么"，没有"什么时候用"

{ "name": "query_order", "description": "查询订单。" }

# 后果：用户说"我上周买的东西到哪了"，模型看到 query_order 和

# get_logistics 两个工具都像，只能随机选一个 —— 50% 概率调错。

# ✅ 正面示例：把"触发场景 + 边界 + 禁忌"都写清楚

{ "name": "query_order",

"description": "根据订单号或用户ID查询订单详情，返回状态、金额、下单时间。

适用场景：用户问'订单发货了吗''我的订单到哪了''多少钱'。

不适用场景：查快递实时轨迹请改用 track_logistics；

要退换货请改用 create_refund。" }

# 效果：模型看到"不适用场景"这一句，就会主动去选对的工具。

# 一份好的 description 通常包含四段：

#   ① 一句话功能  —— 我是干什么的

#   ② 返回什么    —— 我会给你哪些字段，便于模型判断信息够不够

#   ③ 触发场景    —— 用户说什么话的时候选我（举 2~3 个原话例子）

#   ④ 边界与禁忌  —— 什么时候别选我、该选谁；我有什么限制

💡 **description 写得越具体，模型越"乖"。**一个实用的检查方法：把 description 单独拿出来读一遍，问自己—— **如果我是新来的实习生，只看这段描述，能不能 100% 判断出什么时候该用这个工具？**如果答案是否定的，模型也一定会犹豫。工具调错，十次里有八次是描述的问题，不是模型的问题。

### 参数约束：把"模型可能乱填"提前掐死

光有好描述还不够，参数层面必须加硬约束。三个最有效的武器：** `enum`  枚举、 `required`  必填、数值边界**。

其中  `enum`  是性价比最高的一招。模型有时候会"创造性发挥"——你让它传订单状态，它可能传一个  `"finished"` ，而你的系统里只有  `"delivered"` 。加上 enum 之后，模型的输出空间被收窄到几个合法值里，**参数幻觉的概率直接下降一个数量级**。

# 用 enum 把模型的输出空间"框住"

{ "name": "update_meeting",

"description": "修改已存在的会议安排（时间/地点/参会人）。",

"parameters": {

"type": "object",

"properties": {

"event_name": { "type": "string",

"description": "会议名称，需与现有会议完全一致" },

"location": { "type": "string",

"enum": ["线上", "3F-会议室A", "5F-会议室B"],

"description": "会议地点，只能从给定选项中选" },

"new_time": { "type": "string",

"description": "新时间，格式 yyyy-MM-dd HH:mm" }

},

"required": ["event_name", "location"]

} }

# ⚠️ 但请记住：Schema 约束只是"引导"，不是"强制"。模型绝大多数时候

# 会遵守 enum，但仍可能偶发越界。所以服务端必须再校验一次 —— 永远

# 不要信任外部输入，哪怕这个外部输入是你自己请来的大模型。

# 服务端二次校验：Schema 是第一道闸，这里是第二道

from typing import Any

ALLOWED_LOCATIONS = {"线上", "3F-会议室A", "5F-会议室B"}

ALLOWED_STATUS    = {"pending", "paid", "shipped", "delivered", "refunded"}

def validate_args(name: str, args: dict) -> str | None:

"""返回错误提示字符串；None 表示校验通过。"""

if name == "update_meeting":

loc = args.get("location")

if loc not in ALLOWED_LOCATIONS:

# 关键技巧：把可选值列出来回给模型，它能自己纠错重试

return (f"location 非法: {loc}。只允许: "

f"{sorted(ALLOWED_LOCATIONS)}，请重新调用。")

if name == "query_order":

if not args.get("order_id") and not args.get("user_id"):

return "order_id 与 user_id 至少需要一个。"

oid = args.get("order_id", "")

if oid and not oid.startswith("ORD-"):

return "order_id 格式应为 ORD-YYYYMMDD-NNNN，请向用户确认后重试。"

return None

# 注意最后那个 return：把"校验失败的原因"作为工具结果回传，

# 模型下一轮就会拿着这个提示自我修正 —— 这是最廉价的容错机制。

最后一行那个技巧值得单独强调：**校验失败也是"观察结果"**。把错误原因写清楚回传给模型，它下一轮就能自己改对；如果你直接抛异常中断，模型永远没机会纠正。这与第 1 课讲的"反思修正"是同一套机制—— **报错信息也是喂给大脑的信息**。

## 四、实战：用 Python 写出你的第一个能动手的 AI

理论部分结束，开始动手。我们要实现一个最小但完整的 Agent：**两个工具（查天气 + 查订单），支持多轮工具调用，包含完整护栏**。用的是 OpenAI 兼容接口，所以 DeepSeek、通义千问、智谱、Moonshot 甚至本地 Ollama，改一下  `base_url`  和模型名就能跑。

先装依赖、建配置：

# 1. 环境准备

# pip install openai

# 2. 客户端初始化：兼容接口的好处是换厂商只改两行

from openai import OpenAI

client = OpenAI(

api_key="sk-你的Key",

base_url="https://api.deepseek.com/v1",

# 通义:   https://dashscope.aliyuncs.com/compatible-mode/v1

# 智谱:   https://open.bigmodel.cn/api/paas/v4

# Ollama: http://localhost:11434/v1

)

MODEL = "deepseek-chat"      # 换厂商时同步改这里

MAX_ROUNDS = 6                # 最大工具调用轮次，防死循环（护栏）

### 第一步：定义两个工具的 Schema

按第三节讲的结构写。注意每个 description 都按"功能 + 返回 + 触发场景 + 边界"四要素写全：

# tools.py —— 工具 Schema 清单（发给模型的"菜单"）

TOOLS = [

{ "type": "function",

"function": {

"name": "get_weather",

"description": (

"查询指定城市指定日期的天气，返回天气状况、降雨概率、气温区间。"

"适用场景：用户问某地天气、是否需要带伞。"

"仅支持未来 7 天内的日期，超出范围请如实告知用户。"),

"parameters": {

"type": "object",

"properties": {

"city": { "type": "string",

"description": "城市名，只写城市不带'市'，如 '北京'" },

"date": { "type": "string",

"description": "日期，格式 yyyy-MM-dd，'明天'需换算为具体日期" }

},

"required": ["city", "date"]

} } },

{ "type": "function",

"function": {

"name": "query_order",

"description": (

"查询订单详情，返回订单状态、下单时间、金额、物流单号。"

"适用场景：用户问'我的订单到哪了''发货了吗''多少钱'。"

"本工具只读，不能修改订单状态；如需退换货请另行引导。"),

"parameters": {

"type": "object",

"properties": {

"order_id": { "type": "string",

"description": (

"订单号，格式 ORD-yyyyMMdd-序号，如 ORD-20261103-0088。"

"用户未提供订单号时不要猜测，应先向用户索要。") },

"status_filter": { "type": "string",

"enum": ["pending", "paid", "shipped",

"delivered", "refunded"],

"description": "可选，按状态过滤。用户未明确说状态时不要传" }

},

"required": ["order_id"]

} } }

]

### 第二步：写出真正的工具函数（你的代码，模型碰不到）

这一步是纯业务代码。示例里用假数据模拟，真实项目替换成你的 DAO / Feign 调用即可。**注意返回值的处理：只挑模型需要的字段，不要把整个数据库行对象扔回去**——这一点第五节会展开讲原因。

# tools_impl.py —— 工具的真实实现（这就是 Agent 的"手脚"）

import json

from datetime import date

def get_weather(city: str, date_str: str) -> dict:

"""真实项目里这里换成 HTTP 调用天气 API。"""

fake_db = {                              # 模拟数据源

("北京", "2026-11-04"): {"weather": "小雨", "rain_prob": 0.8, "temp": "9~15C"},

("上海", "2026-11-04"): {"weather": "多云", "rain_prob": 0.2, "temp": "14~21C"},

}

data = fake_db.get((city, date_str))

if not data:

# ★ 返回"业务失败"而不是抛异常：模型能读懂并换方案

return {"error": f"未查询到 {city} {date_str} 的天气数据"}

return {"city": city, "date": date_str, **data}

def query_order(order_id: str, status_filter: str = None) -> dict:

"""真实项目里换成 orderMapper.selectByOrderId(...)。"""

orders = {"ORD-20261103-0088": {

"order_id": "ORD-20261103-0088", "status": "shipped",

"amount": 299.00, "created_at": "2026-11-01 10:23:00",

"logistics": {"carrier": "顺丰", "no": "SF1380009988"} }}

order = orders.get(order_id)

if not order:

return {"error": f"订单 {order_id} 不存在，请核对订单号格式"}

if status_filter and order["status"] != status_filter:

return {"info": f"订单存在但状态为 {order['status']}，非 {status_filter}"}

return order

# 函数名 -> 可调用对象的注册表（整个 Agent 的"能力清单"）

TOOL_REGISTRY = { "get_weather": get_weather,

"query_order": query_order }

### 第三步：主循环（本课最核心的 40 行）

现在把前面所有零件拼起来。这段代码请你逐行读，它就是你未来所有 Agent 的骨架：

# agent.py —— 完整可运行的最小 Agent 主循环

import json

from openai import OpenAI

from tools import TOOLS

from tools_impl import TOOL_REGISTRY

def run_agent(user_input: str) -> str:

messages = [

{"role": "system", "content": (

"你是能调用工具的助理。不确定的信息必须调用工具核实，不要凭记忆编造。"

"工具返回 error 时，如实告知用户并给出下一步建议。")},

{"role": "user", "content": user_input} ]

for step in range(MAX_ROUNDS):

# ---------- 第 ② 步：带工具清单请求模型 ----------

resp = client.chat.completions.create(model=MODEL, messages=messages,

tools=TOOLS, temperature=0.2)

msg = resp.choices[0].message

finish = resp.choices[0].finish_reason

# ---------- 第 ⑥ 步：没有工具调用 = 最终答案，结束 ----------

if finish != "tool_calls":

return msg.content

# ---------- 第 ③ 步：原样记账 assistant 消息 ----------

messages.append({                      # ★ 这一步漏了必报错

"role": "assistant", "content": msg.content,

"tool_calls": [tc.model_dump() for tc in msg.tool_calls]} )

# ---------- 第 ④⑤ 步：逐个执行工具并回传结果 ----------

for tc in msg.tool_calls:

name = tc.function.name

try:

args = json.loads(tc.function.arguments)  # ★ 字符串必须反序列化

except json.JSONDecodeError as e:

result = {"error": f"参数不是合法 JSON: {e}"}

else:

fn = TOOL_REGISTRY.get(name)

if fn is None:  # ★ 模型幻觉出了不存在的函数名

result = {"error": f"工具 {name} 不存在，可用: {list(TOOL_REGISTRY)}"}

else:

try:

result = fn(**args)

except Exception as e:

# ★ 工具异常也要"喂回"模型，而不是直接崩

result = {"error": f"工具执行失败: {e}"}

messages.append({"role": "tool",

"tool_call_id": tc.id,  # ★ 必须和请求里的 id 对上

"content": json.dumps(result, ensure_ascii=False)})

# ★ 只回必要字段 + 控制长度，防上下文爆炸（第五节细讲）

# ---------- 护栏：轮次用尽仍未收敛 ----------

return "抱歉，我尝试了多轮仍未完成任务，请补充更明确的信息。"

if __name__ == "__main__":

print(run_agent("订单 ORD-20261103-0088 发货了吗？顺便看下北京明天天气"))

跑起来之后，观察一下终端里的日志（加几行 print 就能看到），你会发现一次问答背后发生了这些东西：

# 运行 trace（节选）：一次提问，模型被调用了两趟

[round 1] 请求模型  finish_reason = tool_calls

├─ query_order  {"order_id": "ORD-20261103-0088"}

└─ get_weather  {"city": "北京", "date": "2026-11-04"}

# ★ 注意：模型一次返回了 2 个 tool_calls —— 并行调用

[执行]    query_order  -> {"status": "shipped", "logistics": {...}}

get_weather  -> {"weather": "小雨", "rain_prob": 0.8}

[round 2] 请求模型  finish_reason = stop

└─ content: 订单 ORD-20261103-0088 已于 11 月 2 日 15:40 发货，

承运商顺丰，单号 SF1380009988。

北京明天小雨，降雨概率 80%，气温 9~15℃，

记得带伞。

# 两个工具、一趟并行、两轮模型调用 —— 这就是 Function Calling 的

# 全部运行过程。你现在已经彻底理解第 1 课那个 tools 参数了。

💡 **三个上生产的必调参数：**①  `temperature=0.2`  甚至 0，工具调用要的是稳定而不是创意；②  `tool_choice`  可以强制模型必须调工具（ `{"type":"function","function":{"name":"query_order"}}` ）或"自动"（ `"auto"` ）；③ 加超时和重试： `client.with_options(timeout=20, max_retries=2)` 。这三项配好，你的 Agent 稳定性立刻上一个台阶。

## 五、多工具与连续调用：循环什么时候停

刚才的运行 trace 里藏着一个细节：第一轮模型**一次返回了两个 tool_calls**。这是新手最容易懵的地方——代码里只写"执行一个工具"就够了？显然不够。这一节把多工具与连续调用的三种情况彻底讲清。

### 情况一：并行调用——一次返回多个 tool_calls

当用户的问题里包含**互相独立**的多个需求时（"查订单 + 查天气"），模型会把它们打包成一批  `tool_calls`  一起返回。这时候你的处理策略就是上一节代码里的那个  `for tc in msg.tool_calls`  循环—— **逐个执行，逐个回传，每个结果都要带对应的  `tool_call_id` **。

这里有个必须记住的规则：**一批 tool_calls 必须全部回传结果，不能只回一部分**。因为模型的下一轮推理依赖完整的结果集，少一条会直接报"tool_call_id 未找到"的错。哪怕某个工具执行失败了，也要用 error 信息占位回传。

# 并行 tool_calls 的正确处理（关键在于"一个都不能少"）

# 模型返回：

tool_calls = [

{"id": "call_01", "function": {"name": "query_order", ...}},

{"id": "call_02", "function": {"name": "get_weather", ...}},

]

# 正确：逐个执行 + 逐个回传（顺序无所谓，id 对上就行）

for tc in tool_calls:

result = execute(tc)

messages.append({"role": "tool",

"tool_call_id": tc["id"],   # ← 唯一关联键

"content": json.dumps(result)})

# ❌ 错误：只回传一个，另一个直接 skip —— 下一轮请求必然报错

# ❌ 错误：把所有结果拼成一条 tool 消息 —— 关联关系丢失

# 进阶：工具之间没有依赖时，可以用线程池并行执行，

# 把 N 个串行 API 的耗时压成 1 个。注意每个工具要有独立超时。

### 情况二：工具调用链——前一个结果决定下一个参数

比并行更常见的是**串行依赖**：第二步的参数来自第一步的结果。典型场景是"先查用户、再查订单"——用户只说了"我最近的订单"，模型必须先调  `get_user_id`  拿到 ID，才能调  `query_order` 。看这个链条怎么在多轮循环里自然生长出来：

用户: "帮我看看我最近的订单到哪了"

┌──────────────────────────── 轮次 1 ────────────────────────────┐

│ LLM 决策: 不知道用户ID，先查用户                                  │

│      tool_calls = get_user_id( name="张伟" )                     │

│ 你的代码: 查库 -► { "user_id": "U10086" }                        │

│ messages += tool( call_01, { "user_id": "U10086" } )             │

└───────────────────────────────┬────────────────────────────────┘

▼

┌──────────────────────────── 轮次 2 ────────────────────────────┐

│ LLM 决策: 有了 user_id，可以查订单了                              │

│      tool_calls = query_order( user_id="U10086" )                │

│ 你的代码: 查库 -► [ { "order_id": "ORD-20261103-0088",           │

│                       "status": "shipped" } ]                    │

│ messages += tool( call_02, [ ... ] )                             │

└───────────────────────────────┬────────────────────────────────┘

▼

┌──────────────────────────── 轮次 3 ────────────────────────────┐

│ LLM 决策: 信息齐全，可以回答了                                    │

│      finish_reason = stop，无 tool_calls                         │

│      content = "您最近的订单 ORD-20261103-0088 已发货，           │

│                 承运商顺丰，单号 SF1380009988。"                  │

└───────────────────────────────┬────────────────────────────────┘

▼

循环终止，返回用户

★ 关键认知：这条"调用链"不是你编排的，是模型根据每轮观察

自己走出来的。你只提供了 get_user_id 和 query_order 两个

工具，剩下的路径规划全在模型脑子里。

请特别体会最后那行注释。传统方案里，这条链要靠状态机写死；而在这里，**你只是提供了两个工具，链是模型自己串起来的**。这就是第 1 课反复强调的"流程由谁决定"——也是 Agent 与传统自动化脚本的根本分界。

### 情况三：循环终止与最大轮次保护

循环能转起来，还得能停。Function Calling 的循环有三个正常出口和一个强制出口：

- 自然终止：  `finish_reason = "stop"`  ，模型给出最终文字答案（最常见）；
- 模型主动求助： 信息不足时它不调工具，而是直接反问用户（也是 stop）；
- 工具全部失败： 模型判断无法完成，如实告知（同样走 stop）；
- 轮次熔断： 达到  `MAX_ROUNDS`  强制退出—— 这是兜底，必须存在 。

为什么必须有第四种？因为模型的循环没有数学上的终止保证。我们看过太多真实事故：工具一直返回空结果，模型就一直重试；或者两个工具互相"喂"错误信息，来回调用十几轮。这类问题在生产环境里意味着**真金白银的 token 消耗**，甚至是下游系统的压力。

# 护栏三件套：轮次上限 + 单次超时 + 熔断收尾

MAX_ROUNDS = 6            # 轮次上限（一般 5~10，看任务复杂度）

TOOL_TIMEOUT = 10          # 单个工具执行超时（秒）

for step in range(MAX_ROUNDS):

resp = client.chat.completions.create(model=MODEL, messages=messages,

tools=TOOLS,

timeout=20)

if resp.choices[0].finish_reason != "tool_calls":

return resp.choices[0].message.content

# ...执行工具、回传结果...

# ★ 临近上限时，主动"催收"：让模型用现有信息给结论

if step == MAX_ROUNDS - 2:

messages.append({

"role": "user",

"content": "即将达到工具调用上限，请基于已获得的信息给出结论，不要再调用工具。"

})

# 熔断出口：绝不无限循环，也绝不假装成功

return "抱歉，任务复杂度超出预期，已执行 6 轮工具调用仍未完成。请补充信息后重试。"

# 工程细节点评：

#  1) 用 for + range 而不是 while True，轮次上限天然内建；

#  2) 倒数第二轮就"催收"，给模型留一轮组织语言的空间；

#  3) 熔断出口要如实告知，不要返回半成品让用户误以为成功；

#  4) 生产环境还要加 token 预算熔断（累计 tokens > 阈值则退出）。

⚠️ **最常见的事故形态：工具返回空结果导致的"无效循环"。**模型调了工具，工具返回  `{}`  或空数组。模型以为"没查到，换种参数再试"，于是换个日期、换个拼写再调一次，又空，再试……如果每次都返回空而不带任何提示，这个循环会一直烧到轮次上限。**正确做法：工具在"确实没有数据"时，返回明确的语义化提示**，例如  `{"result": [], "hint": "该用户近 30 天无订单记录"}` 。让模型知道"是没数据，不是你没查对"，它才会停止重试。

## 六、工程化的坑与安全红线：从能跑到敢上生产

到这里，你的 Agent 已经能跑起来了。但"能跑"和"能上生产"之间，隔着六个坑和一条红线。这一节把踩过的坑一次说清，最后给出 Java 侧的落地方案。

### 六个高频坑与对应防护

| 坑 | 典型表现 | 防护手段 |
| --- | --- | --- |
| 参数幻觉 | 编造不存在的 order_id、虚构日期、把"明天"填成 2026-01-01 | enum 收窄取值 + required 必填 + 数值边界 + 服务端二次校验 + 失败信息回传令其自纠 |
| 工具描述歧义 | 该调 query_order 却调了 track_logistics，两个工具来回打转 | description 写清"触发场景 + 不适用场景 + 该用谁"，工具职责不重叠 |
| 返回结果过长 | 工具返回完整表结构 JSON 或几千行列表，上下文瞬间被撑爆 | 工具内部裁剪，只回必要字段；大结果做摘要或分页；单条结果限长截断 |
| 超时与抖动 | 下游 API 偶发 5xx，整条链路抛异常，模型拿不到任何观察 | 单工具超时（如 10s）+ 有限重试（2 次）+ 失败也作为结果回传 |
| 幂等性缺失 | 模型因重试重复调用下单/发券接口，用户收到两条短信 | 写操作带幂等键（业务单号 / tool_call_id），服务端去重 |
| 循环失控 | 工具恒返回空，模型无限重试，token 成本飙升 | MAX_ROUNDS 上限 + token 预算熔断 + 空结果带语义化 hint |
| 安全红线 | 模型直接执行 DELETE / UPDATE，或调用转账类接口 | 危险操作人工确认 + 工具白名单 + 最小权限账号 + 全程审计日志 |

逐条说三个最容易出事的。

**① 参数幻觉：模型会"很有信心地编造"。**这是最危险的一类错误，因为它不像报错，而像"正常工作"。用户说"查下我上个月的订单"，模型可能直接给你一个  `ORD-20261015-0031`  这样格式完美、但根本不存在的订单号。**防御的核心是"永远不信任、永远再校验"**：能加 enum 就加 enum，能加格式约束就加格式约束，进到函数体第一件事就是校验，不合格就带着可选值清单退回给模型。

**② 返回结果过长：一个隐蔽的上下文杀手。**新手很容易写出  `return json.dumps(order_row)`  这种代码——把数据库整行对象序列化丢回去。真实业务表动辄三四十个字段，一次返回十条，上下文就去了几千 token。而且这里面往往包含模型根本不需要的敏感字段（手机号、身份证、内部备注）。**正确姿势是工具内部就做主键裁剪**：只返回模型决策和回答所需的字段，列表类结果强制分页或给聚合摘要。

# 结果裁剪：工具返回给模型的应该是"摘要"，不是"全表"

# ❌ 危险写法：整行对象直接丢回去

def query_order_v1(order_id: str):

return order_mapper.select_by_id(order_id)

# 返回 38 个字段，含用户手机号、内部风控标记、备注……

# 单条 2KB，查 10 条就是 20KB 上下文 —— 又贵又危险

# ✅ 正确写法：白名单挑字段 + 强制截断 + 只给模型要的

VISIBLE_FIELDS = ("order_id", "status", "amount",

"created_at", "logistics")

def query_order_v2(order_id: str, limit: int = 1) -> dict:

rows = order_mapper.select_by_id(order_id, limit=min(limit, 20))

if not rows:

# ★ 语义化空结果：告诉模型"确实没有"，避免它无限重试

return {"total": 0, "items": [],

"hint": "该订单号在系统中不存在，请核对后再试"}

items = [{k: r.get(k) for k in VISIBLE_FIELDS}

for r in rows]

return {"total": len(items), "items": items}

# 附带收益：字段白名单同时是一道"数据泄露防护墙"。

# 模型看不到手机号，就不可能把手机号说漏嘴。

**③ 幂等性：模型会重复调用，你别重复执行。**当模型对某个结果不满意，或者循环重试时，同一个写操作可能被调用两次。防护分两层：模型侧用  `tool_call_id`  做去重（同一个 id 只执行一次）；业务侧用业务幂等键（订单号 + 操作类型）在数据库层兜底。特别注意"模型重试"和"网络重试"是两回事，两个都要防。

### 安全红线：绝不能让模型直接执行删库

现在讲本课最不能含糊的一件事。Function Calling 给了模型手脚，但**模型的决策是不可 100% 预测的**。第 1 课讲过执行环境要沙箱化，这里把它落成可执行的工程规则：

⚠️ **安全红线（请当成铁律）：**① **绝不给模型"能删库的手"**——不注册 DELETE / DROP / TRUNCATE 之类的高危工具，从源头断掉；② **写操作必须人工确认**——下单、退款、转账、群发消息这类不可逆动作，一律先返回"待确认"给用户，用户点确认后才执行；③ **数据库账号最小权限**——给 Agent 用的连接默认只读，写操作走单独的、带审计的通道；④ **全量审计日志**——每一次工具调用的入参、出参、调用者都留痕，出事故能回放。
一句话：**给模型的手脚，必须同时戴上手铐。**

# 危险操作的"人机确认"模式：模型只能申请，不能执行

# ---- 工具白名单：只有登记在册的只读工具能被执行 ----

READONLY_TOOLS = {"get_weather", "query_order", "get_user_id"}

WRITE_TOOLS    = {"update_meeting", "create_refund"}   # 需确认

# 危险工具（如 delete_order）连注册都不注册，模型永远不会知道它存在

def execute_tool(name: str, args: dict, user_id: str) -> dict:

if name in READONLY_TOOLS:

audit_log(user_id, name, args)              # 记录审计

return TOOL_REGISTRY[name](**args)

if name in WRITE_TOOLS:

# ★ 不执行，改为生成"待确认工单"返回给前端

token = create_pending_action(user_id, name, args)   # 带超时失效

return {

"status": "awaiting_confirmation",

"action": name,

"params": args,

"confirm_token": token,

"hint": "该操作不可逆，已生成确认工单，请告知用户点击确认后执行",

}

return {"error": f"工具 {name} 不在白名单内，拒绝执行"}

# 审计日志样例：出事时能精确还原"模型当时调了什么、传了什么"

# 2026-11-03 10:12:07 | U10086 | query_order | {"order_id":"ORD-..."} | OK | 47ms

# 2026-11-03 10:12:09 | U10086 | create_refund | {"order_id":"...","amount":299} | PENDING

### Java 侧怎么做：Spring AI 与 LangChain4j

Java 读者最关心的问题来了：Python 那套  `tools`  数组，在 Java 里怎么写？好消息是—— **你不用手写 JSON Schema**。两个主流方案都提供了注解，框架会从方法签名和注解里**自动生成 Schema**。

先看 Spring AI（1.0 之后的版本），核心注解是  `@Tool`  和  `@ToolParam` ：

// Spring AI：注解即工具描述，框架自动生成 JSON Schema

@Service

public class AssistantTools {

private final WeatherClient weatherClient;

private final OrderRepository orderRepository;

// 构造器注入略

// description 就是写给模型看的提示词 —— 写得越清楚，模型调错的概率越低。

@Tool(description = """

查询指定城市指定日期的天气，返回天气状况、降雨概率、气温区间。

适用场景：用户问某地天气、是否要带伞。仅支持未来 7 天内的日期。

""")

public WeatherResult getWeather(

@ToolParam(description = "城市名，只写城市不带'市'，如 北京") String city,

@ToolParam(description = "日期，格式 yyyy-MM-dd") String date) {

return weatherClient.query(city, date);   // 第 ④ 步：你的代码真正执行

}

@Tool(description = "按订单号查询订单详情（只读）。"

+ "用户未提供订单号时不要猜测，应先索要。")

public OrderView queryOrder(

@ToolParam(description = "订单号，格式 ORD-yyyyMMdd-序号") String orderId) {

// ★ 返回值要裁剪：用 OrderView 而不是整个 Order 实体

return orderRepository.findView(orderId);

}

}

调用侧更简洁，把工具实例挂到  `tools()`  上，剩下的循环由框架负责：

// Spring AI 调用侧：框架自动处理多轮 tool_calls 循环

@RestController

public class ChatController {

private final ChatClient chatClient;

private final AssistantTools tools;

// 构造器注入略（defaultSystem 设置为"不确定必须先查再答"）

@GetMapping("/chat")

public String chat(@RequestParam String q) {

return chatClient.prompt()

.user(q)

.tools(tools)      // 注册工具，等价于 Python 的 tools=[...]

.call()

.content();        // 框架内部跑完整个循环，只把结论给你

}

}

// 想手动控制循环？用 ChatModel.call(Prompt) 拿 ChatResponse，

// 从 getResult().getOutput().getToolCalls() 读 tool_calls 自己执行，

// 与 Python 版逻辑一一对应。

再看 LangChain4j，风格是"声明一个接口，框架实现它"，注解叫  `@Tool` ：

// LangChain4j：声明接口 + @Tool 注解

public class OrderTools {

@Tool("按订单号查询订单详情，返回状态、金额、物流单号。本工具只读。")

public OrderView queryOrder(

@P("订单号，格式 ORD-yyyyMMdd-序号，如 ORD-20261103-0088") String orderId) {

return orderRepository.findView(orderId);

}

@Tool("修改已存在的会议安排（时间/地点/参会人）。此操作不可逆，需用户确认。")

public String updateMeeting(

@P("会议名称，需与现有会议完全一致") String eventName,

@P("会议地点，仅支持：线上 / 3F-会议室A / 5F-会议室B") String location) {

// 注意：这里返回的是"待确认工单"，不是直接执行

return pendingActionService.create(eventName, location);

}

}

// 组装：把工具挂到 AI Service 上

public interface Assistant {

@SystemMessage("你是能调用工具的助理，不确定的信息必须先查再答。")

String chat(String userMessage);

}

Assistant assistant = AiServices.builder(Assistant.class)

.chatLanguageModel(model)

.tools(new OrderTools())        // 等价于 Python 的 tools=[...]

.build();

String answer = assistant.chat("订单 ORD-20261103-0088 发货了吗？");

// 两个框架的共同点：注解里的 description 最终都会变成 JSON Schema

// 里的 description 字段发给模型。所以 —— 写注解就是在写提示词。

💡 **Java 读者的三条实践建议：**① **先手写一遍 Python 版主循环再上框架**——理解了  `tool_calls → 执行 → tool 消息回传`  这条链路，看框架源码就没有黑盒了；② **工具的返回值一定要新建 View 对象**，别直接把 JPA 实体暴露给模型，避免懒加载异常和敏感字段泄露；③ **危险操作在 Java 侧用"待确认工单"模式实现**，比你用提示词告诉模型"要小心"可靠一万倍。记住：**能用代码约束的，永远不要依赖模型的自觉。**

到这里，Agent 的第一只"手"已经装好了。你现在拥有一个能查天气、能查订单、能多轮调用工具、还带着护栏和确认机制的最小 Agent——它已经不是一个"只会聊天的机器人"了。

但你很快会撞上下一堵墙：这个 Agent 每问一句就失忆一次。**它不记得你是谁、上次问了什么、你的订单偏好是什么**。因为它的"记忆"只是那个随请求销毁的 messages 数组。下一课我们就来解决这个问题——让 Agent 真正记住该记住的东西。

## 本课小结

把本课的核心知识收进这张表，这是你后续每一课的坐标系：

| 知识点 | 核心要义 |
| --- | --- |
| 为什么要 Function Calling | LLM 三个天生缺陷：知识截止 / 算不准 / 不能动手，靠喂上下文治不好，只能给它手脚 |
| 一句话原理 | 模型不执行函数，它只输出"该调哪个函数 + 参数填什么"，执行永远是你的代码 |
| 调用生命周期六步 | 提问 → 带 schema 请求模型 → 返回 tool_calls → 代码执行 → tool 消息回传 → 生成答复 |
| messages 的两个必做动作 | 先原样回写 assistant 的 tool_calls，再追加 tool 消息且 tool_call_id 必须对上 |
| 工具 Schema | name + description + parameters(JSON Schema) + required；enum / 边界是治幻觉的利器 |
| description 的定位 | 不是注释，是写给模型看的提示词：功能 + 返回 + 触发场景 + 边界禁忌，四段写全 |
| 多工具与连续调用 | 并行调用一批 tool_calls 一个都不能少；串行调用链由模型自主走出；必须有轮次熔断 |
| 六个工程坑 | 参数幻觉 / 描述歧义 / 结果过长 / 超时抖动 / 幂等缺失 / 循环失控 |
| 安全红线 | 危险工具不注册 + 写操作人工确认 + 最小权限账号 + 全量审计日志 |
| Java 侧落地 | Spring AI 的 @Tool / LangChain4j 的 @Tool，注解自动生成 Schema，写注解即写提示词 |

一句话总结：**Function Calling 的本质不是"模型会调函数"，而是"模型会开菜单、你的代码负责后厨"**。把这条链路理解透，你就掌握了 Agent 从"会说"到"会做"的那把钥匙。

读完别急着走，用这张 5 分钟自查清单检验一下本课吸收了多少：

✅ **本课自查清单（能答上来才算过关）：**
1. 模型返回的  `tool_calls`  里， `arguments`  是对象还是字符串？忘了处理会怎样？
2. 为什么必须把带  `tool_calls`  的 assistant 消息原样加回 messages？少了会报什么错？
3. 模型一次返回 3 个 tool_calls，你只回传了 2 个结果，会发生什么？
4. 用户说"查我上个月的订单"，模型给了一个格式完美但不存在的订单号，你用什么手段防住？
5. 为什么"退款"这类工具即使写了完美的 description，也必须加人工确认？

下次课：**《第 3 课 · 记忆与上下文管理：让Agent记住该记住的》**——你的 Agent 现在有了手，但每问一句就失忆一次。下一课给它装上记忆：短期上下文怎么裁剪、长期记忆怎么落库、会话状态怎么持久化，让它第一次能喊出你的名字。

**📖 获取本课资料：**后台回复「**FunctionCalling**」，获取：
1. 本课完整可运行代码（天气+订单双工具，含多轮循环与全部护栏）
2. 工具 Schema 模板库（10 个高频工具描述写法，含正反面对比）
3. Java/Python 双版本示例（Spring AI @Tool + LangChain4j + OpenAI SDK）
4. Function Calling 安全清单（危险操作确认模式 + 白名单 + 审计日志实现）

💬 🤖 AI Agent开发实战 · 技术交流群

是不是也想让自己的模型能查数据库、发邮件、调你们公司的内部接口？
但一想到"万一把删库的工具给它了怎么办"，又不敢下手？
欢迎加入「从CRUD到架构师」AI Agent 交流群
群内分享工具 Schema 写法、多轮调用调试技巧、危险操作的确认模式设计
和 2000+ 开发者一起，从用 AI 进阶到造 AI

**👉 点击下方菜单「联系我」→ 扫码添加 → 备注「进群」**

### 🤖 AI Agent开发实战 · 每周二更新

关注「从CRUD到架构师」，从用AI到造AI，手写你的智能体
下周预告：第 3 课 · 记忆与上下文管理：让Agent记住该记住的

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247484349&idx=1&sn=fa62a60d5daa082835bd46b4c6b80afa&chksm=f39a7aeac4edf3fcbf4b7e96e9391a3e605d902a82c3f3f3e8661e16840725843b86883c4d9b
