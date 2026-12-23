---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483783&idx=1&sn=b9d1d4fc3aeed0be69617c9c48af8e4d&chksm=f1256734aebb8daa996b64d5cc9719daa3ef8890c041c5246ee562b5473ced80d421c59fcb92"
title: "从零造一个AI Agent（四）：给Agent配上工具箱——多工具怎么管、怎么选、怎么不翻车"
account: "小白不止步"
published_at: "2026-07-29 09:35:55"
saved_at: "2026-12-19 18:04:12"
sync_id: "art_b5d962523b2f4a6f9c17ea37650ee5d1"
parse_status: "ok"
---

# 从零造一个AI Agent（四）：给Agent配上工具箱——多工具怎么管、怎么选、怎么不翻车

# 从零造一个 AI Agent（四）：给 Agent 配上工具箱——多工具怎么管、怎么选、怎么不翻车

你好，我是小白。

前三篇我们干了一件很硬核的事：从零搭了一个 Agent，拆开了 Function Calling 的底层逻辑，然后手写了一个不依赖任何框架的 ReAct 循环。如果你跟着写下来了，你的 Agent 现在已经有三个工具——查天气、发消息、查火车票——而且每一步推理都透明可见。

但现在有一个问题，一直没正面回答。

你的 Agent 只有 3 个工具。真实世界呢？

一个稍微像样的 Agent ——比如一个智能助理——可能需要这些工具：

-  `get_weather` ：查天气
-  `send_email` ：发邮件
-  `create_calendar_event` ：创建日历事件
-  `search_web` ：搜索互联网
-  `search_knowledge_base` ：搜索内部知识库
-  `get_stock_price` ：查股价
-  `translate_text` ：翻译
-  `summarize_article` ：总结文章
-  `calculate` ：做数学计算
-  `query_database` ：查数据库
-  `generate_report` ：生成报表
-  `manage_todo` ：管理待办
-  `book_meeting_room` ：订会议室
-  `check_flight` ：查航班
-  `find_restaurant` ：找餐厅
- ... 可能还要加 10 个

**当你 Agent 有 20 个、50 个工具的时候，所有我们之前的假设都要重新审视。**

这一篇，我们直面三个工程问题：

- Token 爆炸 ：50 个工具的 JSON Schema 塞进 prompt，还没干活已经烧了几千 token
- 模型选错 ：工具越多，大模型选错的概率越高，尤其是相似工具
- 动态扩展 ：加一个新工具要不要改代码？能不能热插拔？

每一个问题，我们都给出可运行的代码方案。

## 一、先直面问题：50 个工具是什么体验？

在动手解决之前，先感受一下问题的严重性。

以下是一个有 15 个工具的 Agent 的 system prompt（简化版，实际 JSON Schema 更长）：

```
# 假设你的 Agent 有15个工具
tools = [
    weather_tool, email_tool, calendar_tool,
    web_search_tool, kb_search_tool, stock_tool,
    translate_tool, summarize_tool, calculate_tool,
    db_query_tool, report_tool, todo_tool,
    meeting_room_tool, flight_tool, restaurant_tool,
]
```

每个工具的 JSON Schema 大约 200~500 个字符。15 个工具 ≈ 5000 字符 ≈ 1200 token。加上 system prompt、对话历史、用户消息……你会发现：**用户还没开始问问题，prompt 已经吃掉了一大块上下文窗口。**

而这还算少的。生产环境的 Agent 动辄几十上百个工具。全部塞进去，轻则烧 token 烧预算，重则超出上下文窗口直接报错。

但更致命的是第二个问题。

## 二、工具越多，模型越容易"犯糊涂"

我们做个小实验。假设你的 Agent 有这些工具：

```
# 三个功能有重叠的工具
search_web_tool = {
    "name": "search_web",
    "description": "从互联网搜索信息"
}

search_kb_tool = {
    "name": "search_knowledge_base",
    "description": "从内部知识库搜索文档和资料"
}

search_code_tool = {
    "name": "search_code_repo",
    "description": "从代码仓库搜索代码和commit记录"
}
```

用户说："帮我找一下用户登录模块的实现代码。"

模型需要从 15 个工具里选出正确的那个。它看到的 description 分别是"搜索信息"、"搜索文档"、"搜索代码"——坦白讲，这三个描述放在一起，人类都不一定能一眼选对，更别说大模型了。

**核心矛盾：工具多了之后，"选工具"本身就变成了一个难题。**

第 2 篇我们讲了单个工具的 description 该怎么写，但那是在"工具少"的前提下。当工具数量膨胀到几十个，光靠写好每个工具的 description 是不够的——你需要一个**系统性的工具管理策略**。

## 三、解决方案的总体思路——给 Agent 配一个"工具箱"

想象你自己是一个修理工。你的工具箱里有 50 把工具。

你不会在每次干活前把 50 把工具全部摊在面前，然后一把一把挑。你的做法是：

- 先看任务是什么 ——换灯泡 → 螺丝刀 + 灯泡，不需要电锯
- 只拿相关的工具 ——把不相关的放回箱子里
- 干活的时候工具就在手边 ——顺手就能拿到

Agent 的工具管理，核心思路完全一样。我们需要一个 **ToolRegistry**（工具箱），它做三件事：

- 注册工具 ——把所有工具登记在册
- 筛选工具 ——根据用户意图，只把相关的工具发给大模型
- 执行工具 ——根据大模型的选择，找到对应的函数并执行

用代码表示，就是这个架构：

```
# 工具箱的核心接口
class ToolRegistry:
    def register(self, tool):     # 注册新工具
        ...
    def select(self, intent):     # 根据意图筛选工具
        ...
    def execute(self, call):      # 执行工具调用
        ...
```

先别管实现细节。关键是理解这个思路：**工具箱 = 注册中心 + 筛选器 + 执行器。**

好，思路清楚了，我们一层一层往下拆。

## 四、第一层：工具注册——把工具统一管理

第一步很简单：把所有工具放在一个地方，用名字就能查到。

```
from typing import Callable, Any
import json

# ============================================================
# 工具定义标准格式
# ============================================================
class Tool:
    """单个工具的完整定义"""
    def __init__(
        self,
        name: str,
        description: str,
        parameters: dict,
        func: Callable,
        category: str = "general",      # 工具分类
        keywords: list[str] = None,      # 触发关键词
        priority: int = 0,               # 优先级（越大越优先）
    ):
        self.name = name
        self.description = description
        self.parameters = parameters
        self.func = func
        self.category = category
        self.keywords = keywords or []
        self.priority = priority

    def to_openai_schema(self) -> dict:
        """转为 OpenAI Function Calling 格式"""
        return {
            "type": "function",
            "function": {
                "name": self.name,
                "description": self.description,
                "parameters": self.parameters,
            }
        }

    def __repr__(self):
        return f"Tool(name='{self.name}', category='{self.category}')"
```

每个工具不再是散落的 dict，而是一个结构化的  `Tool`  对象。除了 name、description、parameters 这三个基本信息，我们还加了三个工程字段：

- category ：工具分类（天气类、搜索类、通信类……），后面筛选时用
- keywords ：触发关键词列表（如  `["天气", "下雨", "温度"]` ），用于快速匹配
- priority ：优先级，当多个工具都匹配时，优先选高优先级的

这些额外字段，就是解决"工具多了怎么办"的钥匙。

接下来实现注册中心：

```
# ============================================================
# 工具箱（注册中心）
# ============================================================
class ToolRegistry:
    def __init__(self):
        self._tools: dict[str, Tool] = {}           # name → Tool
        self._by_category: dict[str, list[Tool]] = {}  # category → [Tool]

    def register(self, tool: Tool):
        """注册一个工具"""
        self._tools[tool.name] = tool
        if tool.category not in self._by_category:
            self._by_category[tool.category] = []
        self._by_category[tool.category].append(tool)

    def get(self, name: str) -> Tool | None:
        """按名称获取工具"""
        return self._tools.get(name)

    def list_all(self) -> list[Tool]:
        """列出所有工具"""
        return list(self._tools.values())

    def list_categories(self) -> list[str]:
        """列出所有分类"""
        return list(self._by_category.keys())

    def count(self) -> int:
        return len(self._tools)
```

现在我们把工具注册进去：

```
# ============================================================
# 定义工具函数
# ============================================================
def get_weather(city: str, date: str = "今天") -> dict:
    weather_data = {
        "上海-今天": {"天气": "晴", "温度": "28°C", "降水概率": "10%"},
        "上海-明天": {"天气": "中雨", "温度": "22°C", "降水概率": "85%"},
        "北京-今天": {"天气": "多云", "温度": "25°C", "降水概率": "20%"},
        "北京-明天": {"天气": "阴", "温度": "20°C", "降水概率": "40%"},
    }
    return weather_data.get(f"{city}-{date}", {"天气": "未知", "温度": "未知"})

def send_email(to: str, subject: str, body: str) -> dict:
    print(f"📧 发送邮件 → {to}")
    print(f"   主题: {subject}")
    print(f"   内容: {body}")
    return {"status": "sent", "to": to}

def search_web(query: str) -> dict:
    # 演示用假数据
    fake_results = {
        "Python": "Python 3.13 已发布，新增多项性能优化...",
        "GPT-5": "OpenAI 发布 GPT-5，支持多模态和超长上下文...",
    }
    for key, result in fake_results.items():
        if key in query:
            return {"results": [result]}
    return {"results": [f"关于 '{query}' 的搜索结果（演示数据）"]}

def search_knowledge_base(query: str) -> dict:
    fake_kb = {
        "请假": "员工请假流程：1. 在OA系统提交申请 2. 直属leader审批 3. HR备案",
        "报销": "报销流程：发票拍照上传OA → 填写报销单 → leader审批 → 财务打款（3个工作日内）",
    }
    for key, result in fake_kb.items():
        if key in query:
            return {"results": [result]}
    return {"results": [f"知识库中未找到关于 '{query}' 的相关文档"]}

def calculate(expression: str) -> dict:
    try:
        result = eval(expression)  # 演示用eval，生产环境用安全的表达式解析器
        return {"expression": expression, "result": result}
    except Exception as e:
        return {"error": str(e)}

def add_todo(task: str, priority: str = "normal") -> dict:
    print(f"✅ 已添加待办: [{priority}] {task}")
    return {"status": "added", "task": task, "priority": priority}

# ============================================================
# 注册所有工具
# ============================================================
registry = ToolRegistry()

registry.register(Tool(
    name="get_weather",
    description="获取指定城市在指定日期的天气信息，返回天气状况、温度和降水概率。当用户询问天气、气温、是否下雨、需要带伞时使用。",
    parameters={
        "type": "object",
        "properties": {
            "city": {"type": "string", "description": "城市名，如 上海、北京"},
            "date": {"type": "string", "description": "日期，如 今天、明天、2025-01-15"}
        },
        "required": ["city"]
    },
    func=get_weather,
    category="weather",
    keywords=["天气", "下雨", "温度", "气温", "带伞", "晴天", "阴天", "刮风"],
    priority=10,
))

registry.register(Tool(
    name="send_email",
    description="发送电子邮件。当用户要求发邮件、发通知、发送报告时使用。",
    parameters={
        "type": "object",
        "properties": {
            "to": {"type": "string", "description": "收件人邮箱地址"},
            "subject": {"type": "string", "description": "邮件主题"},
            "body": {"type": "string", "description": "邮件正文"}
        },
        "required": ["to", "subject", "body"]
    },
    func=send_email,
    category="communication",
    keywords=["邮件", "email", "发送", "通知"],
    priority=5,
))

registry.register(Tool(
    name="search_web",
    description="从互联网搜索最新公开信息。用于查找新闻、行业动态、技术文档、开源项目。不用于搜索公司内部文档（请用 search_knowledge_base）。",
    parameters={
        "type": "object",
        "properties": {
            "query": {"type": "string", "description": "搜索关键词，如 Python 3.13 新特性"}
        },
        "required": ["query"]
    },
    func=search_web,
    category="search",
    keywords=["搜索", "查找", "查询", "搜一下", "百度", "google", "检索"],
    priority=8,
))

registry.register(Tool(
    name="search_knowledge_base",
    description="从公司内部知识库搜索文档、Wiki、流程说明。用于查找内部流程、公司政策、项目文档、技术规范。不用于搜索互联网公开信息（请用 search_web）。",
    parameters={
        "type": "object",
        "properties": {
            "query": {"type": "string", "description": "搜索关键词，如 请假流程 报销规定"}
        },
        "required": ["query"]
    },
    func=search_knowledge_base,
    category="search",
    keywords=["内部", "知识库", "公司", "流程", "规定", "政策", "文档", "wiki"],
    priority=8,
))

registry.register(Tool(
    name="calculate",
    description="执行数学计算。当用户需要进行数学运算、数值计算、公式求值时使用。",
    parameters={
        "type": "object",
        "properties": {
            "expression": {"type": "string", "description": "数学表达式，如 3.14 * 2 ** 3"}
        },
        "required": ["expression"]
    },
    func=calculate,
    category="utility",
    keywords=["计算", "算", "等于", "多少", "数学", "公式"],
    priority=3,
))

registry.register(Tool(
    name="add_todo",
    description="添加一条待办事项。当用户说要记住某事、提醒自己、添加任务、记录待办时使用。",
    parameters={
        "type": "object",
        "properties": {
            "task": {"type": "string", "description": "待办事项内容"},
            "priority": {"type": "string", "description": "优先级: low, normal, high", "enum": ["low", "normal", "high"]}
        },
        "required": ["task"]
    },
    func=add_todo,
    category="productivity",
    keywords=["待办", "提醒", "记住", "别忘了", "todo", "任务"],
    priority=5,
))

print(f"✅ 已注册 {registry.count()} 个工具")
print(f"📂 分类: {registry.list_categories()}")
```

运行结果：

```
✅ 已注册 6 个工具
📂 分类: ['weather', 'communication', 'search', 'utility', 'productivity']
```

注册完成了。但这只是把工具放进了箱子。现在要解决核心问题：**怎么只把相关的工具发给大模型？**

## 五、第二层：工具筛选——三套方案，从简到难

### 方案 A：按分类筛选（最简单）

用户说"明天天气怎么样"——显然是 weather 类。直接筛选  `category="weather"`  的工具发给模型。

```
def select_by_category(registry: ToolRegistry, category: str) -> list[dict]:
    """按分类筛选工具，返回 OpenAI 格式的工具列表"""
    tools = registry._by_category.get(category, [])
    return [t.to_openai_schema() for t in tools]

# 使用
weather_tools = select_by_category(registry, "weather")
print(f"天气类工具有 {len(weather_tools)} 个: {[t['function']['name'] for t in weather_tools]}")
# → 天气类工具有 1 个: ['get_weather']
```

**优点**：简单、确定性高、不烧 token
**缺点**：分类粒度不好把握。用户说"发邮件通知大家明天要下雨"，涉及 communication + weather——光靠一个 category 不够

### 方案 B：按关键词匹配（实用派）

给每个工具预设触发关键词，然后根据用户消息匹配：

```
def select_by_keywords(registry: ToolRegistry, user_message: str, top_k: int = 5) -> list[dict]:
    """根据用户消息中的关键词匹配工具"""
    scores = []
    for tool in registry.list_all():
        score = 0
        for kw in tool.keywords:
            if kw in user_message:
                score += 1
        # 优先级作为加权
        score += tool.priority * 0.01
        if score > 0:
            scores.append((tool, score))

    # 按得分排序，取 top_k
    scores.sort(key=lambda x: x[1], reverse=True)
    selected = [tool for tool, _ in scores[:top_k]]

    print(f"🔍 用户消息: '{user_message}'")
    print(f"📋 匹配到 {len(selected)} 个工具: {[t.name for t in selected]}")
    return [t.to_openai_schema() for t in selected]

# 测试
test_messages = [
    "明天上海会下雨吗？",
    "帮我搜索一下公司请假流程",
    "算一下 1234 * 5678 等于多少",
    "帮我查一下今天天气，如果下雨就发邮件提醒我",
]

for msg in test_messages:
    print(f"\n{'='*60}")
    tools = select_by_keywords(registry, msg, top_k=3)
```

运行效果：

```
============================================================
🔍 用户消息: '明天上海会下雨吗？'
📋 匹配到 1 个工具: ['get_weather']

============================================================
🔍 用户消息: '帮我搜索一下公司请假流程'
📋 匹配到 2 个工具: ['search_web', 'search_knowledge_base']

============================================================
🔍 用户消息: '算一下 1234 * 5678 等于多少'
📋 匹配到 1 个工具: ['calculate']

============================================================
🔍 用户消息: '帮我查一下今天天气，如果下雨就发邮件提醒我'
📋 匹配到 3 个工具: ['get_weather', 'send_email', 'add_todo']
```

注意第二个例子：用户说"搜索公司请假流程"， `search_web`  和  `search_knowledge_base`  都命中了——因为都有"搜索"关键词。这就是我们前面说的"相似工具区分"难题，关键词匹配没法完美解决。

第三个例子也值得注意：用户说"发邮件提醒我"，匹配到了  `send_email`  和  `add_todo` （因为 message 里有"提醒"关键词）。两个都发给模型，让它自己选——这是合理的兜底策略。

关键词匹配的优点和限制：

- 优点 ：实现简单、不用调 API、关键词可以人工维护
- 限制 ：对同义词不敏感（"查阅"不会匹配"搜索"）、无法理解上下文（"帮我毙掉这个方案"不会匹配任何关键词）

### 方案 C：用 Embedding 做语义检索（进阶版）

如果想做得更聪明——让 Agent 自动理解"毙掉"≈"删除"≈"取消"——可以用 Embedding。

原理很简单：把每个工具的 description 转成向量，把用户消息也转成向量，算余弦相似度，取最相似的 top_k。

```
# 如果你有 OpenAI API key
from openai import OpenAI

client = OpenAI()

def get_embedding(text: str) -> list[float]:
    """获取文本的 Embedding 向量"""
    resp = client.embeddings.create(
        model="text-embedding-3-small",
        input=text,
    )
    return resp.data[0].embedding

def cosine_similarity(a: list[float], b: list[float]) -> float:
    """余弦相似度"""
    dot = sum(x * y for x, y in zip(a, b))
    norm_a = sum(x * x for x in a) ** 0.5
    norm_b = sum(x * x for x in b) ** 0.5
    return dot / (norm_a * norm_b) if norm_a and norm_b else 0.0

def select_by_embedding(registry: ToolRegistry, user_message: str, top_k: int = 5) -> list[dict]:
    """基于 Embedding 语义相似度选择工具"""
    # 提前算好的工具向量（实际项目中缓存在本地）
    tool_texts = [f"{t.name}: {t.description}" for t in registry.list_all()]
    tool_embeddings = [get_embedding(text) for text in tool_texts]

    # 用户消息的向量
    query_embedding = get_embedding(user_message)

    # 计算相似度
    scores = []
    for tool, emb in zip(registry.list_all(), tool_embeddings):
        sim = cosine_similarity(query_embedding, emb)
        scores.append((tool, sim))

    scores.sort(key=lambda x: x[1], reverse=True)
    selected = [tool for tool, score in scores[:top_k] if score > 0.3]

    print(f"🔍 语义匹配 Top {top_k}：")
    for tool, score in scores[:top_k]:
        print(f"   {tool.name}: {score:.3f}")

    return [t.to_openai_schema() for t in selected]
```

Embedding 方案的优势是真正理解了语义——"查阅资料"能匹配到  `search_knowledge_base` ，"毙掉方案"能匹配到相关的删除工具。缺点是多了 API 调用成本，而且需要预计算工具向量的缓存。

实际项目中的推荐做法：

| 工具数量 | 推荐方案 | 理由 |
| --- | --- | --- |
| ≤ 10 个 | 全量发给模型 | token 消耗可控，不需要筛选 |
| 10~30 个 | 关键词匹配 | 实现简单，成本低 |
| 30~100 个 | Embedding 语义检索 | 关键词不够用，需要语义理解 |
| 100+ 个 | Embedding + 分类 + 缓存 | 多级筛选，极致优化 |

## 六、第三层：把工具箱接入 Agent 循环

工具箱写好了，关键是把它和我们第 3 篇的 ReAct 循环结合起来。

整体流程：

```
用户输入 → 工具箱筛选（只发相关工具）→ ReAct 循环（Thought-Action-Observation）→ 工具箱执行 → 返回结果
```

完整代码如下：

```
from openai import OpenAI
import json, re

client = OpenAI()

# ============================================================
# 带工具箱的 ReAct Agent
# ============================================================
SYSTEM_PROMPT = """你是一个智能助理，可以使用工具来回答用户问题。

## 输出格式

如果需要调用工具，严格按以下格式输出：
Thought: [你的推理过程]
Action: [工具名称]
Action Input: [JSON格式的参数]

如果任务已完成，输出：
Thought: [你的推理过程]
Final Answer: [最终回答]

## 规则
1. 每次只能调用一个工具
2. 必须等待工具返回结果后，才能进行下一步推理
3. 如果工具返回了错误，分析原因后决定下一步
4. 不要编造工具返回的结果
"""

def run_agent_with_toolbox(
    registry: ToolRegistry,
    user_message: str,
    max_steps: int = 10,
    top_k_tools: int = 5,
) -> str:
    """
    带工具箱的 ReAct Agent

    Args:
        registry: 工具注册中心
        user_message: 用户输入
        max_steps: 最大推理步数
        top_k_tools: 每次发给模型的工具数量上限
    """
    # 第0步：筛选相关工具
    active_tools = select_by_keywords(registry, user_message, top_k=top_k_tools)

    # 如果关键词匹配没找到，回退到全量（工具少的情况）
    if not active_tools:
        active_tools = [t.to_openai_schema() for t in registry.list_all()]

    # 构建带工具描述的系统提示
    tool_descriptions = "\n".join([
        f"- {t['function']['name']}: {t['function']['description']}"
        for t in active_tools
    ])

    full_system = SYSTEM_PROMPT + f"\n\n## 可用工具\n{tool_descriptions}"

    messages = [
        {"role": "system", "content": full_system},
        {"role": "user", "content": user_message},
    ]

    step = 0
    seen_actions = []  # 防无限循环

    while step < max_steps:
        step += 1
        print(f"\n{'='*50}\n🔄 第 {step} 步")

        response = client.chat.completions.create(
            model="gpt-4o",
            messages=messages,
            temperature=0.3,
        )

        reply = response.choices[0].message.content
        print(f"📝 模型输出:\n{reply}")

        messages.append({"role": "assistant", "content": reply})

        # 检查是否是最终答案
        final_match = re.search(r'Final Answer:\s*(.*)', reply, re.DOTALL)
        if final_match:
            return final_match.group(1).strip()

        # 解析 Action
        action_match = re.search(r'Action:\s*(\S+)', reply)
        input_match = re.search(r'Action Input:\s*(\{.*?\})', reply, re.DOTALL)

        if not action_match or not input_match:
            # 格式不对，提示模型修正
            messages.append({
                "role": "user",
                "content": "请严格按照 Thought + Action + Action Input 格式输出，或给出 Final Answer。"
            })
            continue

        tool_name = action_match.group(1).strip()

        try:
            params = json.loads(input_match.group(1).strip())
        except json.JSONDecodeError:
            messages.append({
                "role": "user",
                "content": "Action Input 必须是合法的 JSON 格式。请重新输出。"
            })
            continue

        # 防重复：同一个工具+参数连续调2次
        action_key = f"{tool_name}:{json.dumps(params, sort_keys=True)}"
        if action_key in seen_actions:
            messages.append({
                "role": "user",
                "content": f"工具 {tool_name} 以相同参数已调用过，结果不变。请基于已有信息给出结论，或尝试其他方案。"
            })
            continue
        seen_actions.append(action_key)

        # 从工具箱获取工具并执行
        tool = registry.get(tool_name)
        if tool is None:
            # 检查是否在发给模型的列表里
            available_names = [t['function']['name'] for t in active_tools]
            messages.append({
                "role": "user",
                "content": f"工具 '{tool_name}' 不存在。可用工具: {available_names}。请重新选择。"
            })
            continue

        try:
            result = tool.func(**params)
        except Exception as e:
            result = {"error": str(e)}

        observation = json.dumps(result, ensure_ascii=False)
        print(f"🔧 执行 {tool_name}({params}) → {observation}")

        messages.append({
            "role": "user",
            "content": f"工具返回结果:\n{observation}"
        })

    return "⚠️ Agent 达到最大循环次数，任务未完成。"

# ============================================================
# 跑起来
# ============================================================
if __name__ == "__main__":
    # 更复杂的测试用例——需要用到多个工具
    test_cases = [
        "明天上海天气怎么样？如果下雨，帮我把'带伞'加入待办，同时发邮件给自己提醒一下（邮箱: test@example.com）",
        "帮我搜一下公司内部的请假流程，然后算一下如果我请3天年假，每天扣100块钱，一共扣多少",
    ]

    for msg in test_cases:
        print(f"\n{'#'*60}")
        print(f"👤 用户: {msg}")
        print(f"{'#'*60}")
        result = run_agent_with_toolbox(registry, msg)
        print(f"\n🎯 最终结果: {result}")
```

## 七、Token 优化——工具箱的"节流"策略

给 Agent 配上工具箱以后，我们还需要关心一个硬指标：**每次调用烧多少 token。**

给几个真实数字（以 gpt-4o 为例）：

| 场景 | 工具数量 | 工具描述 token 数 | 备注 |
| --- | --- | --- | --- |
| 全量发送（15个工具） | 15 | ~1800 token | 每个工具 ~120 token |
| 分类筛选（3个相关） | 3 | ~360 token | 节省 80% |
| 关键词匹配（top 5） | 5 | ~600 token | 节省 67% |

如果你每天跑 1000 次 Agent 调用，每次节省 1200 token —— 一年下来就是 438 万 token。按当前 API 价格，这不是小钱。

除了筛选工具减少数量之外，还有几个"抠 token"的技巧：

### 技巧 1：工具描述的"极简模式"

不是所有场景都需要完整的 JSON Schema。如果你的 Agent 不依赖原生 tool_calls（比如用我们第 3 篇手写的 ReAct 方案），你可以在 system prompt 里用更紧凑的格式描述工具：

```
# 完整 JSON Schema 模式（~150 token/工具）
full_schema = {
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "获取指定城市在指定日期的天气信息...",
        "parameters": {
            "type": "object",
            "properties": {
                "city": {"type": "string", "description": "城市名，如 上海、北京"},
                "date": {"type": "string", "description": "日期，如 今天、明天"}
            },
            "required": ["city"]
        }
    }
}

# 极简文本模式（~40 token/工具）
compact_desc = "get_weather(city: str, date: str = '今天') — 查天气，返回天气/温度/降水概率"
```

**节省约 70% 的工具描述 token。** 代价是失去了参数的类型约束和结构化校验——但对 ReAct 文本模式来说，这完全够用。

### 技巧 2：延迟加载——只在需要时才加入上下文

不是一开始就把筛选后的工具全部塞进 system prompt。而是：

- 第一轮：只给工具名称 + 一句话描述
- 模型选了某个工具后，在下一轮再把它的完整参数 Schema 发过去

```
# 第 1 轮：只发工具名+一句话
"可用工具: get_weather(查天气), send_email(发邮件), search_web(搜网页)"

# 模型选了 get_weather → 第 2 轮再加详细参数
"get_weather 参数: city (城市名, 必填), date (日期, 可选, 默认'今天')"
```

这种"渐进式"的工具暴露，在工具数 50+ 时能省大量 token。

### 技巧 3：缓存高频工具组合

用户说"查天气+发提醒"这种组合出现频率很高，可以直接把相关工具编成一个"工具包"，一次筛选直接命中。

```
# 预设常见组合
TOOL_BUNDLES = {
    "天气提醒": ["get_weather", "send_email", "add_todo"],
    "搜索总结": ["search_web", "search_knowledge_base"],
    "数据分析": ["query_database", "calculate", "generate_report"],
}
```

## 八、动态注册——让 Agent 学会"新技能"

工具箱的最后一个能力：**热插拔。**

你的 Agent 上线运行之后，怎么给它加新工具？难道要停服、改代码、重新部署？

用我们的 ToolRegistry，加一个新工具只需要一行注册：

```
# 需求来了：Agent 要能帮用户订会议室
def book_meeting_room(room: str, date: str, start_time: str, end_time: str) -> dict:
    """预订会议室（演示版）"""
    print(f"🏢 预订会议室: {room}, {date} {start_time}-{end_time}")
    return {"status": "booked", "room": room, "date": date, "time": f"{start_time}-{end_time}"}

registry.register(Tool(
    name="book_meeting_room",
    description="预订会议室。当用户需要预订、预约、占用会议室时使用。",
    parameters={
        "type": "object",
        "properties": {
            "room": {"type": "string", "description": "会议室名称，如 A201、B305"},
            "date": {"type": "string", "description": "日期，如 明天、2025-07-30"},
            "start_time": {"type": "string", "description": "开始时间，如 14:00"},
            "end_time": {"type": "string", "description": "结束时间，如 15:00"},
        },
        "required": ["room", "date", "start_time", "end_time"]
    },
    func=book_meeting_room,
    category="facility",
    keywords=["会议室", "预订", "预约", "book", "占用"],
    priority=5,
))

print(f"✅ 工具箱现在有 {registry.count()} 个工具")
# → ✅ 工具箱现在有 7 个工具
```

如果后续要支持"从配置文件动态加载"，也很简单：

```
import yaml  # 实际项目用 PyYAML

def load_tools_from_config(config_path: str, registry: ToolRegistry):
    """从 YAML 配置文件加载工具定义"""
    with open(config_path, 'r') as f:
        config = yaml.safe_load(f)

    for tool_def in config['tools']:
        # 通过函数名字符串动态获取函数对象
        func = globals().get(tool_def['function'])
        if func is None:
            print(f"⚠️ 跳过 {tool_def['name']}: 函数 {tool_def['function']} 未找到")
            continue

        registry.register(Tool(
            name=tool_def['name'],
            description=tool_def['description'],
            parameters=tool_def['parameters'],
            func=func,
            category=tool_def.get('category', 'general'),
            keywords=tool_def.get('keywords', []),
            priority=tool_def.get('priority', 0),
        ))

    print(f"✅ 从配置文件加载了 {registry.count()} 个工具")

# config.yaml 示例:
# tools:
#   - name: get_weather
#     function: get_weather
#     description: ...
#     ...
```

这样的设计意味着：**加一个新工具 = 写一个函数 + 一行注册代码。** 不改 Agent 核心逻辑，不停服，甚至可以通过 API 动态注册——你的 Agent 可以"边跑边学"。

## 九、工具箱设计的反模式——这几种坑我帮你踩过了

### 反模式 1：把所有工具全塞给模型

> "反正模型能力强，50 个工具一起给它，让它自己选。"

**为什么是坑：** 不只是 token 的问题。大模型的选择准确率在候选工具超过 10~15 个后会明显下降——不是因为能力不行，而是 prompt 太长导致注意力分散。就像给你 50 道菜的菜单让你点，你大概率会随便选前几个。

**正确做法：** 先筛选再给。筛选不完美没关系，把相似的工具也带上（宁可多发 2 个，也不要漏掉对的）。

### 反模式 2：工具 description 写成技术文档

> "这个函数接收一个 string 类型的 query 参数，调用 ElasticSearch 的 match_phrase 查询..."

**为什么是坑：** 大模型不需要知道你的实现细节。它只需要知道"什么时候该用"和"能返回什么"。实现细节写进 description 只会干扰它。

**正确做法：** description = 触发条件 + 功能概括 + 返回内容描述。面向"使用者"写，不要面向"开发者"写。

### 反模式 3：相似工具不写"负面描述"

>  `search_web`  的 description: "搜索信息"
>  `search_knowledge_base`  的 description: "搜索信息"

**为什么是坑：** 模型根本分不清哪个是哪个。它会随机选一个，或者两个都选。

**正确做法：** 在 description 里明确写"用于 XX，不用于 YY"。如：

-  `search_web` ：用于搜索互联网公开信息、新闻、行业动态。 不用于 搜索公司内部文档。
-  `search_knowledge_base` ：用于搜索公司内部知识库、Wiki、流程文档。 不用于 搜索互联网公开信息。

### 反模式 4：工具粒度太粗

> 一个  `manage_document`  工具，通过  `action`  参数区分创建、编辑、删除、分享、导出、打印……

**为什么是坑：** 模型需要先理解"这个工具能干什么"，再理解"用哪个参数控制要干什么"——两层推理，准确率下降。

**正确做法：** 拆成  `create_document` 、 `edit_document` 、 `delete_document` ……模型擅长"从多个简单选项中选一个"，而不是"理解一个复杂选项的所有分支"。

## 十、这一篇你只需要带走五件事

- 工具多了必须管。 3 个工具全塞给模型没问题，50 个就是灾难。ToolRegistry 的核心思路：注册、筛选、执行——三层分离。
- 筛选是关键。 关键词匹配适合 10~30 个工具的规模，Embedding 语义检索适合 30+。但不管用哪种，目标都是一样的： 把候选工具压缩到 5 个以内发给模型。
- 工具描述是工业化标准，不是注释。 每个 description 必须包含三要素：做什么、什么时候用、返回什么。相似工具必须写"负面描述"（"不用于 XX"）。
- Tokenizer 是你的成本线。 极简文本模式省 70% token，延迟加载省更多，高频工具组合可以预缓存。省 token = 省钱 + 省时间。
- 工具应该是可插拔的。 加一个新工具 = 写一个函数 + 一行注册代码。不停服、不改核心逻辑。你的 Agent 应该能边跑边学。

下一篇，我们进入 **第 5 篇：Agent 的记忆系统**。工具让 Agent 能干更多事，但记忆让它能"记住"——用户上次说了什么？之前的工作做到哪了？什么改了、什么没改？我们会从短期记忆、长期记忆、工作记忆三个维度，把 Agent 的记忆系统搭起来。

下次见。

_本系列正在连载中。如果觉得有用，欢迎关注「小白不止步」。_

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483783&idx=1&sn=b9d1d4fc3aeed0be69617c9c48af8e4d&chksm=f1256734aebb8daa996b64d5cc9719daa3ef8890c041c5246ee562b5473ced80d421c59fcb92
