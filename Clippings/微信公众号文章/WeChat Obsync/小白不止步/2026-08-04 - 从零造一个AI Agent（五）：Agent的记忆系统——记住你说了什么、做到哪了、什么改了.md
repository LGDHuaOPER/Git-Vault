---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483787&idx=1&sn=05256b7a303143af913ae112fd4c3c0f&chksm=f1dde9a9fd52bc22ff6460a598c905b11c01f335528134b61d61d2e83a648c745692b0fd02e1"
title: "从零造一个AI Agent（五）：Agent的记忆系统——记住你说了什么、做到哪了、什么改了"
account: "小白不止步"
published_at: "2026-08-04 09:47:44"
saved_at: "2026-12-19 18:08:39"
sync_id: "art_722980aa484d4bc1b9309114ecc53be5"
parse_status: "ok"
---

# 从零造一个AI Agent（五）：Agent的记忆系统——记住你说了什么、做到哪了、什么改了

# 从零造一个 AI Agent（五）：Agent 的记忆系统——记住你说了什么、做到哪了、什么改了

你好，我是小白。

前四篇我们干了一件挺硬的事：从零搭了一个 Agent，拆了 Function Calling，手写了 ReAct 循环，还给 Agent 配上了可插拔的工具箱。你的 Agent 现在能查天气、发邮件、搜网页——能干一堆事了。

但它有一个致命缺陷。

**每次对话结束，它就把你忘干净了。**

你上周让它帮你整理了一份差旅报销单，这周你跟它说"把上次那个报销再改一下"。它一脸懵："什么报销？"

你让它帮你追踪一个项目的进度，聊了 20 轮，它不记得第 3 轮你说了什么关键信息。第 21 轮开始胡言乱语。

你让它"先查一下竞品 A 的财报，再对比我们的数据，最后生成一份竞争分析报告"。它查到一半，忘了自己第一步查了什么。

这三个问题，分别对应 Agent 记忆的三个维度。这一篇，我们把记忆系统从零搭起来。

## 一、Agent 失忆症：三个真实翻车现场

在动手写代码之前，先看看"没记忆的 Agent"有多蠢。这样你才知道我们到底在解决什么问题。

### 翻车 1：跨会话失忆

```
用户（周一）：帮我整理这个月的差旅发票，按部门归类。
Agent：好的，已整理完成。市场部 ¥3,200，研发部 ¥1,800，行政部 ¥900。

用户（周三）：上次那个报销单，行政部那笔改成 ¥1,200。
Agent：什么报销单？我没见过任何报销单。
```

Agent 的每一次对话都是"全新大脑"。它没有长期记忆，记不住跨会话的内容。

### 翻车 2：超长对话中的"金鱼记忆"

```
用户：我想做一份竞品分析报告。先查一下 A 公司的财报。
Agent：A 公司 Q2 营收 12 亿，净利润 1.8 亿。

（中间聊了 15 轮，用户问了各种细节问题）

用户：好，现在基于前面查到的数据，生成分析报告。
Agent：好的。不过我需要知道 A 公司的营收和净利润数据。
用户：……我前面不是让你查过了吗？
```

对话太长，早期的信息被 token 窗口截断了。Agent 忘了自己查过什么。

### 翻车 3：多步任务中的"失忆断片"

```
Agent（第 1 步）：正在查询 A 公司财报……查到营收 12 亿。
Agent（第 2 步）：正在查询 B 公司财报……查到营收 8 亿。
Agent（第 3 步）：正在生成对比报告……诶，A 公司营收是多少来着？

Agent 又调了一次 get_financial_data("A公司")。
```

Agent 在中间推理步骤中，不记得自己已经拿到了什么数据。它反复调用同一个工具，浪费时间和 token。

这三个翻车现场，恰好对应 Agent 记忆的三个层次：

| 翻车场景 | 问题本质 | 需要的记忆类型 |
| --- | --- | --- |
| 跨会话失忆 | 对话结束就忘 | **长期记忆** |
| 金鱼记忆 | 上下文超 token 限制 | **短期记忆（管理）** |
| 多步断片 | 中间结果丢失 | **工作记忆** |

接下来，我们一层一层搭。

## 二、记忆的三层模型：一张图讲清楚

在写代码之前，先建立一个心理模型。

Agent 的记忆不是"一个大池子"。它分三层，每层管不同的事：

```
┌─────────────────────────────────────────────────┐
│                   Agent 记忆系统                   │
├─────────────────────────────────────────────────┤
│  第一层：短期记忆（Short-term Memory）              │
│  ├─ 当前对话的完整历史                             │
│  ├─ 存在 token 窗口内                             │
│  └─ 策略：滑动窗口 + 自动摘要                      │
├─────────────────────────────────────────────────┤
│  第二层：长期记忆（Long-term Memory）               │
│  ├─ 跨会话的重要信息                               │
│  ├─ 存在向量数据库里                               │
│  └─ 策略：Embedding → 存储 → 语义检索              │
├─────────────────────────────────────────────────┤
│  第三层：工作记忆（Working Memory）                 │
│  ├─ 当前任务的中间状态                             │
│  ├─ 存在 scratchpad 里                            │
│  └─ 策略：结构化 notepad，每步更新                  │
└─────────────────────────────────────────────────┘
```

**它们怎么协作？**

- 用户说一句话 → Agent 先查 长期记忆 ，看有没有相关信息
- 把查到的记忆 + 当前对话（ 短期记忆 ）一起发给大模型
- 大模型推理过程中，把中间结果记在 工作记忆 里
- 任务完成后，把重要信息存入 长期记忆

用代码的视角看，就是这个流程：

```
def agent_step(user_input):
    # 1. 检索长期记忆
    relevant_memories = long_term_memory.search(user_input)

    # 2. 组装上下文：长期记忆 + 短期记忆（对话历史）+ 工作记忆
    context = assemble_context(
        long_term=relevant_memories,
        short_term=conversation_history,
        working=scratchpad
    )

    # 3. 发给大模型
    response = llm.chat(context + [user_input])

    # 4. 更新工作记忆
    scratchpad.update(response)

    # 5. 如果需要，存入长期记忆
    if is_important(response):
        long_term_memory.store(response)

    return response
```

每一条线我们都会给出可运行的代码。先从最基础的第一层开始。

## 三、第一层：短期记忆——管好对话历史

短期记忆是最直观的一层：就是你和 Agent 的对话记录。

但"管好"两个字，藏着三个工程问题：

- 存什么 ：user 消息、assistant 消息、tool call 结果——全存还是挑着存？
- 存多少 ：token 窗口有限（比如 128K），对话长了怎么办？
- 怎么裁 ：砍掉最早的？还是做摘要？

### 3.1 最小实现：一个消息列表

最朴素的做法——一个 list，来一条塞一条：

```
class ShortTermMemory:
    """最基本的短期记忆：一个消息列表"""

    def __init__(self):
        self.messages: list[dict] = []

    def add(self, role: str, content: str):
        self.messages.append({"role": role, "content": content})

    def get_all(self) -> list[dict]:
        return self.messages

    def clear(self):
        self.messages = []
```

够简单吧？但问题很快就来了。

### 3.2 问题：token 窗口会爆

假设你的 Agent 一次对话聊了 100 轮，每轮平均 500 token。100 × 500 = 50,000 token。再加上 system prompt（2,000 token）和工具定义（3,000 token），已经 55,000 了。

如果用的是 128K 窗口的模型（比如 GPT-4o），还撑得住。但如果模型窗口只有 8K 或 32K 呢？或者用户聊了 500 轮呢？

**token 窗口一爆，最老的消息就会被截断。Agent 变成一个"金鱼脑"。**

### 3.3 方案 A：滑动窗口

最简单粗暴的解决方案——只保留最近 N 条消息。

```
class SlidingWindowMemory:
    """滑动窗口：只保留最近 N 条消息"""

    def __init__(self, max_messages: int = 20):
        self.messages: list[dict] = []
        self.max_messages = max_messages

    def add(self, role: str, content: str):
        self.messages.append({"role": role, "content": content})
        # 超出窗口就砍掉最老的
        if len(self.messages) > self.max_messages:
            self.messages = self.messages[-self.max_messages:]

    def get_all(self) -> list[dict]:
        return self.messages
```

**优点**：实现简单，性能好，token 用量可控。

**缺点**：用户在第 3 轮说了一个关键信息，聊到第 25 轮的时候，窗口里已经没这条了。Agent 就忘了。

滑动窗口适合**对话结构扁平、不需要记住早期信息的场景**，比如客服的 FAQ 问答。

但如果用户说"帮我追踪这个项目进度"，把项目名称放在了第 3 轮——你就需要一个更聪明的策略。

### 3.4 方案 B：滑动窗口 + 摘要（推荐）

核心思路：老消息不直接丢弃，而是先**压缩成摘要**再丢弃。这样既控制了 token，又保留了关键信息。

```
class SummarizingMemory:
    """滑动窗口 + 自动摘要：老消息压缩后保留"""

    def __init__(self, max_recent: int = 20, summary_interval: int = 15):
        self.full_messages: list[dict] = []      # 完整消息（近期的）
        self.summary: str = ""                    # 老消息的摘要
        self.max_recent = max_recent
        self.summary_interval = summary_interval

    def add(self, role: str, content: str):
        self.full_messages.append({"role": role, "content": content})

        # 当消息累积到一定数量，触发摘要
        if len(self.full_messages) >= self.max_recent + self.summary_interval:
            self._summarize_oldest()

    def _summarize_oldest(self, llm_client=None):
        """把最老的 N 条消息压缩成摘要，加入已有摘要中"""
        # 取出要被压缩的消息
        to_summarize = self.full_messages[:self.summary_interval]
        self.full_messages = self.full_messages[self.summary_interval:]

        # 构建摘要文本
        dialog_text = "\n".join(
            f"[{m['role']}]: {m['content'][:200]}" for m in to_summarize
        )

        # 调用大模型做摘要（这里用伪代码示意，实际调用你的 LLM）
        summary_prompt = f"""请用 2-3 句话总结以下对话的关键信息。只保留对后续对话有用的内容（决定、数据、偏好、待办事项）。

已有历史摘要：{self.summary if self.summary else '（无）'}

新对话：
{dialog_text}

请输出更新后的完整摘要："""

        # new_summary = llm_client.chat(summary_prompt)  # 实际调用
        new_summary = f"[摘要] 用户提到了{dialog_text[:50]}..."
        self.summary = new_summary

    def get_context(self) -> str:
        """返回组装好的上下文：摘要 + 最近消息"""
        parts = []
        if self.summary:
            parts.append(f"## 之前的对话摘要\n{self.summary}\n")
        parts.append("## 最近的对话")
        for m in self.full_messages[-self.max_recent:]:
            parts.append(f"[{m['role']}]: {m['content']}")
        return "\n".join(parts)

    def get_messages_for_llm(self) -> list[dict]:
        """返回可直接发给 LLM 的消息列表"""
        messages = []
        if self.summary:
            messages.append({
                "role": "system",
                "content": f"以下是之前对话的摘要，请结合这些信息回复用户：\n{self.summary}"
            })
        messages.extend(self.full_messages[-self.max_recent:])
        return messages
```

**工作机制：**

- 保留最近 20 条完整消息
- 每当累积了 15 条"待压缩"消息，调用一次 LLM 做摘要
- 摘要内容是增量更新的：新摘要 = 旧摘要 + 新对话的精简版

**效果对比：**

| 场景 | 纯滑动窗口 | 滑动窗口 + 摘要 |
| --- | --- | --- |
| 用户在第 3 轮说了项目名"凤凰计划" | 第 25 轮就丢了 | 摘要里保留"用户正在讨论凤凰计划" |
| 对话 100 轮后的 token 用量 | ~50,000（如果全保留） | ~8,000（摘要 500 + 最近 20 条） |
| 能否回答"上次我们聊到哪了" | ❌ | ✅ |

这就是短期记忆的核心。接下来，我们解决"跨会话失忆"的问题。

## 四、第二层：长期记忆——跨会话记住你

短期记忆解决"当前对话别忘事"的问题。但真正的挑战是**跨会话**——用户关掉聊天窗口，明天再打开，Agent 还记得他吗？

长期记忆的核心技术就两步：

- 存 ：把信息变成向量（Embedding），存入向量数据库
- 取 ：用户每次说话，用语义检索找到相关的历史记忆

不要被"向量数据库"这个名字吓到。我们用最简单的方案： `chromadb`  +  `sentence-transformers` 。20 行代码就能跑起来。

### 4.1 安装依赖

```
pip install chromadb sentence-transformers
```

### 4.2 最小可跑的长期记忆

```
import chromadb
from chromadb.utils import embedding_functions
from datetime import datetime
import json

class LongTermMemory:
    """长期记忆：基于向量数据库的语义存储和检索"""

    def __init__(self, collection_name: str = "agent_memory"):
        # 初始化 ChromaDB 客户端（数据存在本地文件）
        self.client = chromadb.PersistentClient(path="./agent_memory_db")

        # 使用轻量级的 Embedding 模型（免费、本地运行）
        self.embed_fn = embedding_functions.SentenceTransformerEmbeddingFunction(
            model_name="all-MiniLM-L6-v2"  # 80MB，启动快，够用
        )

        # 获取或创建 collection（相当于数据库的一张表）
        self.collection = self.client.get_or_create_collection(
            name=collection_name,
            embedding_function=self.embed_fn,
            metadata={"hnsw:space": "cosine"}  # 用余弦相似度
        )

    def store(self, content: str, metadata: dict = None, memory_id: str = None):
        """存一条记忆"""
        if memory_id is None:
            memory_id = f"mem_{datetime.now().strftime('%Y%m%d_%H%M%S_%f')}"

        if metadata is None:
            metadata = {}

        metadata.update({
            "timestamp": datetime.now().isoformat(),
            "content_preview": content[:100]
        })

        self.collection.add(
            documents=[content],        # 要被 Embedding 的文本
            metadatas=[metadata],       # 附带信息（时间、类型等）
            ids=[memory_id]             # 唯一 ID
        )

    def search(self, query: str, top_k: int = 5) -> list[dict]:
        """语义检索：找到最相关的记忆"""
        results = self.collection.query(
            query_texts=[query],
            n_results=top_k
        )

        # 整理返回格式
        memories = []
        if results['ids'] and results['ids'][0]:
            for i, doc_id in enumerate(results['ids'][0]):
                memories.append({
                    "id": doc_id,
                    "content": results['documents'][0][i],
                    "metadata": results['metadatas'][0][i] if results['metadatas'] else {},
                    "distance": results['distances'][0][i] if results['distances'] else None
                })

        return memories

    def search_by_metadata(self, key: str, value: str) -> list[dict]:
        """按元数据精确查找（比如找某个项目的所有记忆）"""
        results = self.collection.get(
            where={key: value}
        )
        memories = []
        if results['ids']:
            for i, doc_id in enumerate(results['ids']):
                memories.append({
                    "id": doc_id,
                    "content": results['documents'][i],
                    "metadata": results['metadatas'][i]
                })
        return memories

    def delete(self, memory_id: str):
        """删除一条记忆"""
        self.collection.delete(ids=[memory_id])

    def count(self) -> int:
        """记忆总数"""
        return self.collection.count()
```

### 4.3 试一下

```
# 初始化
memory = LongTermMemory()

# 存几条记忆
memory.store(
    content="用户叫张三，是市场部负责人，偏好简洁直接的回复风格。",
    metadata={"type": "user_profile", "user": "zhangsan"}
)

memory.store(
    content="凤凰计划是2026年Q3的重点项目，目标是提升用户留存率10%。当前进度：需求评审完成。",
    metadata={"type": "project", "project": "phoenix"}
)

memory.store(
    content="用户上次要求报销单按部门归类：市场部¥3200，研发部¥1800，行政部¥900。",
    metadata={"type": "task", "task": "expense_report"}
)

# 一周后，用户问
results = memory.search("上次那个报销单多少钱？")
for r in results:
    print(f"[{r['metadata']['type']}] {r['content']}")
    # 输出: [task] 用户上次要求报销单按部门归类：市场部¥3200，研发部¥1800，行政部¥900。

# 查某个项目
results = memory.search_by_metadata("project", "phoenix")
for r in results:
    print(r['content'])
    # 输出: 凤凰计划是2026年Q3的重点项目...
```

看到了吗？用户说"上次那个报销单"，长期记忆靠语义匹配找到了报销相关的记忆。这就是 Embedding 的威力—— **不是关键词匹配，是语义理解**。

### 4.4 一个重要细节：记忆要分类型

一股脑把所有东西塞进向量数据库是不行的。一周后你的数据库里可能有 5000 条记忆，查询"报销单"可能会捞出"用户上次报销了一顿火锅"这种无关结果。

**给记忆打标签（type 字段），检索时加过滤：**

```
class TypedMemory:
    """带类型过滤的长期记忆"""

    MEMORY_TYPES = {
        "user_profile": "用户画像：名字、角色、偏好、习惯",
        "project": "项目信息：名称、目标、进度、关键决策",
        "task": "任务记录：已完成的任务、中间结果",
        "knowledge": "知识：用户教给 Agent 的事实、规则",
        "preference": "偏好：用户喜欢怎么做事、不喜欢什么"
    }

    def __init__(self, base_memory: LongTermMemory):
        self.memory = base_memory

    def store(self, content: str, mem_type: str, **extra_meta):
        if mem_type not in self.MEMORY_TYPES:
            raise ValueError(f"未知记忆类型: {mem_type}，可选: {list(self.MEMORY_TYPES.keys())}")
        metadata = {"type": mem_type, **extra_meta}
        self.memory.store(content, metadata)

    def search(self, query: str, mem_type: str = None, top_k: int = 5) -> list[dict]:
        """检索记忆，可选按类型过滤"""
        if mem_type:
            # 先做语义检索，再按类型过滤
            results = self.memory.search(query, top_k=top_k * 2)  # 多取一些再过滤
            return [r for r in results if r['metadata'].get('type') == mem_type][:top_k]
        return self.memory.search(query, top_k)
```

### 4.5 什么时候存记忆？

这个问题的答案直接影响长期记忆的质量。存太频繁 → 噪音太多，检索不准。存太少 → 重要信息丢失。

**一个实用的"重要性判断"规则：**

```
IMPORTANCE_TRIGGERS = [
    "记住", "别忘了", "以后", "下次",
    "我偏好", "我不喜欢", "我喜欢",
    "项目", "计划", "目标",
    "决定了", "确定了", "确认一下",
]

def should_remember(user_message: str, agent_response: str) -> bool:
    """判断一条交互是否值得存入长期记忆"""
    combined = user_message + agent_response

    # 规则 1：包含明确的关键词
    if any(trigger in combined for trigger in IMPORTANCE_TRIGGERS):
        return True

    # 规则 2：消息超过一定长度（通常包含更多信息）
    if len(user_message) > 50:
        return True

    # 规则 3：包含具体数据（数字、日期、名称）
    import re
    has_numbers = bool(re.search(r'\d+', user_message))
    has_date = bool(re.search(r'\d{4}[-/年]\d{1,2}[-/月]\d{1,2}[日号]?', user_message))
    if has_numbers or has_date:
        return True

    return False

def auto_remember(user_message: str, agent_response: str, memory: TypedMemory):
    """自动判断并存入长期记忆"""
    if should_remember(user_message, agent_response):
        # 让 LLM 提取关键信息而不是直接存原始对话
        summary_prompt = f"""请从以下对话中提取值得长期记住的信息。用一句简洁的话概括。
如果用户表达了偏好、习惯、个人特征，请标注为 user_profile。
如果涉及项目、计划、目标，请标注为 project。
如果是具体任务或数据，请标注为 task。

用户: {user_message}
助手: {agent_response}

输出格式（JSON）：
{{"type": "user_profile|project|task|knowledge|preference", "content": "一句话概括"}}
"""
        # result = json.loads(llm_client.chat(summary_prompt))  # 实际调用
        # memory.store(result['content'], result['type'])

        # 简化版：直接存
        memory.store(
            content=f"用户: {user_message[:200]}\n助手: {agent_response[:200]}",
            mem_type="task"
        )
```

## 五、第三层：工作记忆——多步任务不迷路

前面两层解决"跨对话"和"长对话"的问题。还有一类更微妙的问题：**Agent 在推理过程中，忘了自己已经做了什么。**

还记得开头那个翻车现场吗：

```
Agent（第 1 步）：查 A 公司财报 → 营收 12 亿
Agent（第 2 步）：查 B 公司财报 → 营收 8 亿
Agent（第 3 步）：生成报告 → 诶，A 公司营收多少来着？再查一次。
```

Agent 在 ReAct 循环的每一步之间，没有一个地方"暂存中间结果"。它只能靠对话历史（messages）来回忆——但如果中间步骤太多，早期结果就被推出 token 窗口了。

### 5.1 工作记忆的本质：一个结构化 Notepad

工作记忆 = 一个结构化便签本，每步推理后自动更新。

```
┌─────────────────────────────┐
│      工作记忆 (Notepad)       │
├─────────────────────────────┤
│ 任务：生成竞品分析报告         │
│ 状态：进行中 (3/5 步完成)     │
│                             │
│ 已完成：                     │
│ ✅ 查询 A 公司财报：营收12亿   │
│ ✅ 查询 B 公司财报：营收8亿    │
│ ✅ 查询 A 公司毛利率：42%     │
│                             │
│ 待完成：                     │
│ ⬜ 对比分析 A vs B           │
│ ⬜ 生成最终报告               │
│                             │
│ 关键发现：                   │
│ • A 公司营收领先，但增速放缓   │
│ • B 公司毛利率更高            │
└─────────────────────────────┘
```

Agent 每一步推理时，把这个 notepad 附带在 system prompt 里。它就知道自己"做到哪了"、"拿到了什么数据"、"还剩什么要做"。

### 5.2 最小可跑的工作记忆

```
from dataclasses import dataclass, field
from typing import Any
import json

@dataclass
class TaskStep:
    """一个任务步骤"""
    description: str
    status: str = "pending"  # pending | in_progress | done | failed
    result: Any = None

@dataclass
class WorkingMemory:
    """工作记忆：结构化的任务便签本"""

    task: str = ""                          # 当前任务描述
    steps: list[TaskStep] = field(default_factory=list)
    findings: list[str] = field(default_factory=list)  # 关键发现
    current_step: int = 0                   # 当前在第几步

    def start_task(self, task: str, planned_steps: list[str]):
        """开始一个新任务"""
        self.task = task
        self.steps = [TaskStep(description=s) for s in planned_steps]
        self.findings = []
        self.current_step = 0

    def mark_step_done(self, result: Any = None):
        """标记当前步骤完成，记录结果"""
        if self.current_step < len(self.steps):
            self.steps[self.current_step].status = "done"
            self.steps[self.current_step].result = result
            self.current_step += 1

    def mark_step_failed(self, error: str):
        """标记当前步骤失败"""
        if self.current_step < len(self.steps):
            self.steps[self.current_step].status = "failed"
            self.steps[self.current_step].result = f"失败: {error}"

    def add_finding(self, finding: str):
        """添加一个关键发现"""
        self.findings.append(finding)

    def to_prompt(self) -> str:
        """生成可注入 system prompt 的工作记忆摘要"""
        if not self.task:
            return "（当前无进行中的任务）"

        lines = [
            f"## 工作记忆",
            f"当前任务：{self.task}",
            f"进度：{self.current_step}/{len(self.steps)} 步完成",
            "",
            "步骤状态：",
        ]

        for i, step in enumerate(self.steps):
            icon = {"pending": "⬜", "done": "✅", "failed": "❌", "in_progress": "🔄"}
            result_str = f" → {str(step.result)[:80]}" if step.result else ""
            lines.append(f"  {icon.get(step.status, '⬜')} {step.description}{result_str}")

        if self.findings:
            lines.append("")
            lines.append("关键发现：")
            for f in self.findings:
                lines.append(f"  • {f}")

        return "\n".join(lines)

    def clear(self):
        """清空工作记忆"""
        self.task = ""
        self.steps = []
        self.findings = []
        self.current_step = 0
```

### 5.3 把工作记忆接入 ReAct 循环

还记得第 3 篇写的 ReAct 循环吗？现在我们把工作记忆嵌进去：

```
class AgentWithMemory:
    def __init__(self, llm_client, tools, short_term, long_term, working):
        self.llm = llm_client
        self.tools = tools
        self.short_term = short_term     # 短期记忆
        self.long_term = long_term       # 长期记忆
        self.working = working           # 工作记忆

    def run(self, user_input: str, max_steps: int = 10) -> str:
        # 步骤 1：检索长期记忆
        relevant = self.long_term.search(user_input, top_k=3)

        # 步骤 2：构建 system prompt（含工作记忆 + 长期记忆）
        system_prompt = self._build_system_prompt(relevant)

        # 步骤 3：组装消息列表
        messages = [{"role": "system", "content": system_prompt}]
        messages.extend(self.short_term.get_all())
        messages.append({"role": "user", "content": user_input})

        # 步骤 4：ReAct 循环
        for step in range(max_steps):
            response = self.llm.chat(messages, tools=self.tools)

            if response.content:  # 最终回复
                # 更新短期记忆
                self.short_term.add("user", user_input)
                self.short_term.add("assistant", response.content)

                # 自动存入长期记忆
                self._maybe_remember(user_input, response.content)

                # 清空工作记忆（任务完成）
                self.working.clear()

                return response.content

            if response.tool_calls:
                for tc in response.tool_calls:
                    # 执行工具
                    result = self.tools.execute(tc.name, tc.arguments)

                    # 更新工作记忆
                    self.working.add_finding(
                        f"调用 {tc.name}：{str(result)[:100]}"
                    )

                messages.append(response.message)
                messages.append({"role": "tool", "content": result})

        return "任务超过最大步数，请简化需求。"

    def _build_system_prompt(self, relevant_memories: list[dict]) -> str:
        parts = ["你是一个智能助理。"]

        # 注入长期记忆
        if relevant_memories:
            parts.append("\n## 相关历史记忆")
            for mem in relevant_memories:
                parts.append(f"- [{mem['metadata'].get('type', 'unknown')}] {mem['content'][:200]}")

        # 注入工作记忆
        parts.append("\n" + self.working.to_prompt())

        return "\n".join(parts)

    def _maybe_remember(self, user_input: str, response: str):
        if should_remember(user_input, response):
            self.long_term.store(
                content=f"用户: {user_input[:200]}\n助手: {response[:200]}",
                mem_type="task"
            )
```

## 六、三层联动：一个完整的记忆 Agent

把三段代码拼起来，就是一个带完整记忆系统的 Agent：

```
# === 完整记忆 Agent ===

from chromadb.utils import embedding_functions
import chromadb

class MemoryAgent:
    """三层记忆的完整 Agent"""

    def __init__(self, llm_client, tools):
        self.llm = llm_client
        self.tools = tools

        # 短期记忆：滑动窗口 + 摘要
        self.short_term = SummarizingMemory(max_recent=20, summary_interval=15)

        # 长期记忆：向量数据库
        base_memory = LongTermMemory(collection_name="my_agent")
        self.long_term = TypedMemory(base_memory)

        # 工作记忆：结构化便签
        self.working = WorkingMemory()

    def chat(self, user_input: str) -> str:
        """一次对话交互"""

        # 1. 如果是新任务，尝试规划步骤
        if self._is_new_task(user_input):
            plan = self._plan_steps(user_input)
            self.working.start_task(user_input, plan)

        # 2. 检索相关长期记忆
        relevant = self.long_term.search(user_input, top_k=3)

        # 3. 组装上下文
        system_prompt = self._build_context(relevant)
        messages = [{"role": "system", "content": system_prompt}]
        messages.extend(self.short_term.get_messages_for_llm())
        messages.append({"role": "user", "content": user_input})

        # 4. 调用 LLM（带 ReAct 循环）
        final_response = self._react_loop(messages)

        # 5. 更新记忆
        self.short_term.add("user", user_input)
        self.short_term.add("assistant", final_response)
        self._maybe_store_long_term(user_input, final_response)

        return final_response

    def _is_new_task(self, user_input: str) -> bool:
        """判断是否是新任务（简单启发式）"""
        task_keywords = ["帮我", "分析", "整理", "生成", "对比", "查询", "查一下"]
        return any(kw in user_input for kw in task_keywords)

    def _plan_steps(self, user_input: str) -> list[str]:
        """让 LLM 拆解任务步骤"""
        prompt = f"""请将以下任务拆解为 3-5 个步骤，每步一句话。
只输出步骤列表，每行一个步骤，不要编号。

任务：{user_input}

步骤："""

        response = self.llm.chat([{"role": "user", "content": prompt}])
        steps = [s.strip("- ").strip() for s in response.split("\n") if s.strip()]
        return steps[:5]  # 最多 5 步

    def _build_context(self, long_term_memories: list[dict]) -> str:
        """构建 system prompt"""
        parts = ["你是一个有记忆的智能助理。"]

        # 注入长期记忆
        if long_term_memories:
            parts.append("\n## 你可能需要知道的历史信息")
            for mem in long_term_memories:
                parts.append(f"- {mem['content'][:200]}")

        # 注入工作记忆
        parts.append("\n" + self.working.to_prompt())

        # 注入工具
        parts.append("\n你有以下工具可用，根据需要调用。")

        return "\n".join(parts)

    def _react_loop(self, messages: list[dict], max_steps: int = 10) -> str:
        """带工具的 ReAct 循环"""
        for _ in range(max_steps):
            response = self.llm.chat(
                messages,
                tools=self.tools.get_definitions()  # 从 ToolRegistry 获取工具定义
            )

            if response.content and not response.tool_calls:
                return response.content

            if response.tool_calls:
                messages.append(response.message)
                for tc in response.tool_calls:
                    result = self.tools.execute(tc.name, tc.arguments)
                    messages.append({
                        "role": "tool",
                        "tool_call_id": tc.id,
                        "content": str(result)
                    })
                    # 更新工作记忆
                    self.working.add_finding(
                        f"{tc.name}: {str(result)[:100]}"
                    )
                    # 标记步骤完成
                    self.working.mark_step_done(str(result)[:100])

        return "任务步骤较多，已完成部分工作。请告诉我接下来要做什么。"

    def _maybe_store_long_term(self, user_input: str, response: str):
        """自动判断是否存入长期记忆"""
        if should_remember(user_input, response):
            # 用 LLM 提取关键信息
            extract_prompt = f"""从以下对话中提取值得长期记住的信息。输出 JSON 格式：
{{"type": "task|project|user_profile|knowledge|preference", "content": "简洁的一句话"}}

用户: {user_input}
助手: {response}"""

            try:
                extract_result = self.llm.chat([
                    {"role": "user", "content": extract_prompt}
                ])
                # 尝试解析 JSON
                info = json.loads(extract_result)
                self.long_term.store(info['content'], info['type'])
            except:
                # 解析失败就粗存
                self.long_term.store(
                    content=f"用户: {user_input[:200]}",
                    mem_type="task"
                )

# === 使用示例 ===

# from openai import OpenAI
# client = OpenAI()
# tools = ToolRegistry()  # 第 4 篇的 ToolRegistry
# tools.register(weather_tool)
# tools.register(email_tool)

# agent = MemoryAgent(llm_client=client, tools=tools)

# # 第一次对话
# agent.chat("我叫张三，是市场部负责人")
# agent.chat("帮我追踪凤凰计划的项目进度")

# # 三天后，新对话
# agent.chat("上次那个凤凰计划进展怎么样了？")
# # → Agent 从长期记忆中检索到"凤凰计划"，能接上话
```

## 七、生产环境中你还需要考虑的事

上面给的是"最小可跑方案"。如果你要把记忆系统用到生产环境，还有几个工程问题需要考虑：

### 7.1 Embedding 模型的选择

| 模型 | 大小 | 维度 | 适用场景 |
| --- | --- | --- | --- |
|  `all-MiniLM-L6-v2`  | 80MB | 384 | 英文为主，速度快 |
|  `bge-small-zh-v1.5`  | 96MB | 512 | 中文场景首选 |
|  `text2vec-large-chinese`  | 420MB | 1024 | 中文，精度更高 |
|  `bge-m3`  | 2.2GB | 1024 | 中英混合，多语言 |

**中文场景建议用  `bge-small-zh-v1.5` **，体积小、速度快、效果够用。

```
# 切换到中文 Embedding
self.embed_fn = embedding_functions.SentenceTransformerEmbeddingFunction(
    model_name="BAAI/bge-small-zh-v1.5"
)
```

### 7.2 记忆衰减：老记忆权重降低

不是所有记忆都同样重要。三天前"帮我查天气"的记忆跟三个月前"我的邮箱是 xxx"不能同等对待。

```
def search_with_decay(self, query: str, top_k: int = 5) -> list[dict]:
    """检索时给老记忆降权"""
    results = self.memory.search(query, top_k=top_k * 2)

    scored = []
    for r in results:
        # 计算记忆的"年龄"
        timestamp = r['metadata'].get('timestamp', '')
        age_days = self._days_since(timestamp)

        # 衰减因子：7 天半衰期
        decay = 0.5 ** (age_days / 7)

        # 得分 = 语义相似度（距离越小越好） × 衰减因子
        distance = r.get('distance', 0.5)
        final_score = (1 - min(distance, 1)) * decay
        scored.append((final_score, r))

    # 按最终得分排序
    scored.sort(key=lambda x: x[0], reverse=True)
    return [r for _, r in scored[:top_k]]
```

### 7.3 隐私：什么不该记

不是所有对话都该存进长期记忆。密码、银行卡号、私密对话——这些不该进向量数据库。

```
SENSITIVE_PATTERNS = [
    r'\b\d{16,19}\b',           # 银行卡号
    r'密码[：:]\s*\S+',          # 密码
    r'\b\d{6}(19|20)\d{8}\d{3}[\dXx]\b',  # 身份证号
    r'1[3-9]\d{9}',             # 手机号
]

def contains_sensitive_info(text: str) -> bool:
    import re
    return any(re.search(p, text) for p in SENSITIVE_PATTERNS)

# 在 store 之前检查
def safe_store(self, content: str, metadata: dict = None):
    if contains_sensitive_info(content):
        print("⚠️ 检测到敏感信息，跳过存储")
        return
    self.memory.store(content, metadata)
```

### 7.4 记忆清理：别让你的数据库变成垃圾场

定期清理过时、重复、无用的记忆。两种策略：

**策略 1：定时清理（按时间）**

```
def cleanup_old_memories(self, days: int = 90):
    """删除 N 天前的记忆"""
    cutoff = (datetime.now() - timedelta(days=days)).isoformat()
    # ChromaDB 的 where 过滤
    results = self.collection.get()
    to_delete = []
    for i, meta in enumerate(results['metadatas']):
        if meta.get('timestamp', '') < cutoff:
            to_delete.append(results['ids'][i])
    if to_delete:
        self.collection.delete(ids=to_delete)
```

**策略 2：去重（同一件事不要记 N 遍）**

```
def deduplicate(self, threshold: float = 0.95):
    """删除相似度过高的重复记忆"""
    all_memories = self.collection.get()
    # 两两比较相似度……实际实现略复杂
    # 核心思路：同一个 content 的 Embedding 距离 < threshold 就删掉一条
    pass
```

## 八、三种记忆怎么选？一张决策表

不是所有场景都需要三层全上。根据你的需求选择合适的组合：

| 场景 | 短期记忆 | 长期记忆 | 工作记忆 | 复杂度 |
| --- | --- | --- | --- | --- |
| 简单问答机器人 | ✅ 基础版 | ❌ | ❌ | ⭐ |
| 客服系统 | ✅ 滑动窗口 | ✅ 用户画像 | ❌ | ⭐⭐ |
| 个人助理 | ✅ 滑动+摘要 | ✅ 全类型 | ✅ | ⭐⭐⭐ |
| 企业知识助手 | ✅ 滑动+摘要 | ✅ 知识库 | ✅ | ⭐⭐⭐ |
| 自动化工作流 Agent | ✅ 滑动窗口 | ✅ 任务记录 | ✅ 完整版 | ⭐⭐⭐⭐ |

**一个简单原则：**

- 对话不超过 10 轮 → 短期记忆就够了
- 需要跨天记住用户是谁 → 加上长期记忆（用户画像）
- 需要多步推理、拆解任务 → 加上工作记忆

## 九、这一篇你只需要带走五件事

- Agent 的记忆分三层。 短期记忆管当前对话，长期记忆管跨会话，工作记忆管多步推理。三层各司其职，不是"一个大池子"。
- 短期记忆的关键是管理 token 窗口。 滑动窗口简单但粗暴，滑动窗口 + 自动摘要是更好的方案——老消息压缩而不是丢弃。
- 长期记忆的核心是 Embedding + 向量数据库。 把信息变成向量存起来，用语义相似度检索。不是关键词匹配，是"理解你的意思"。
- 工作记忆是一个结构化的便签本。 Agent 每做一步，把中间结果记下来。下一步推理时注入 system prompt。它就不需要反复调用同一个工具。
- 生产环境需要四个额外考量。 Embedding 模型选型（中文用 bge-small-zh）、记忆衰减（老记忆降权）、隐私过滤（敏感信息不存）、定期清理（别让数据库变垃圾场）。

## 十、完整的文件结构

写到这里，你的 Agent 项目目录应该长这样：

```
my_agent/
├── agent.py                 # Agent 主逻辑（第 1 篇）
├── function_calling.py      # Function Calling 封装（第 2 篇）
├── react_loop.py            # ReAct 循环（第 3 篇）
├── tool_registry.py         # 工具注册与筛选（第 4 篇）
├── memory.py                # ← 本篇：三层记忆系统
│   ├── ShortTermMemory      #     滑动窗口 + 摘要
│   ├── LongTermMemory       #     向量数据库
│   └── WorkingMemory        #     结构化便签
├── tools/
│   ├── weather.py
│   ├── email.py
│   └── ...
├── agent_memory_db/         # ChromaDB 数据文件（自动生成）
└── main.py                  # 入口
```

下一篇，我们进入本系列的最后一篇—— **第 6 篇：生产级 Agent 的工程问题**。记忆系统搭好了，Agent 能"记住"了。但当你把它部署到真实环境，还会遇到一堆新问题：错误处理怎么做？怎么评估 Agent 好不好用？什么时候不该用 Agent？我们会把这六篇的知识串起来，给你一个完整的 Agent 工程清单。

下次见。

_本系列正在连载中。如果觉得有用，欢迎关注「小白不止步」。_

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483787&idx=1&sn=05256b7a303143af913ae112fd4c3c0f&chksm=f1dde9a9fd52bc22ff6460a598c905b11c01f335528134b61d61d2e83a648c745692b0fd02e1
