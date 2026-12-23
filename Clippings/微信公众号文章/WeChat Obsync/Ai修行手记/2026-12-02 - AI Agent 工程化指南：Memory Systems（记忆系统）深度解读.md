---
source_url: "https://mp.weixin.qq.com/s?__biz=MzkwOTAxOTY4Nw%3D%3D&mid=2247485424&idx=1&sn=d8af59560275867c11a560e18eb47c30&chksm=c0c058b8f7b7d1aee7d2e4ec20e3cfb117e8c0247b6fabd36db9c5fe064fceb034bfe1208b00"
title: "AI Agent 工程化指南：Memory Systems（记忆系统）深度解读"
account: "Ai修行手记"
published_at: "2026-12-02 07:16:32"
saved_at: "2026-12-15 00:41:21"
sync_id: "art_7cf61be8dbba460f921e83b6c0ec389a"
parse_status: "ok"
---

# AI Agent 工程化指南：Memory Systems（记忆系统）深度解读

## 概述

如果把大模型（LLM）比作一个极其聪明的人，那么它有一个天生的短板：**每次开口，都是一次"失忆"**。模型本身并不记得上一轮对话说了什么，也不记得昨天帮用户做过什么。它之所以能"记得"，全靠外部注入的上下文。

**Memory Systems（记忆系统）** 就是解决这个问题的工程方案——它决定了 Agent 能记住什么、记住多久、以及如何在下一次需要时快速想起来。

本部分围绕一条清晰的**记忆分层（Memory Hierarchy）** 主线展开，从最快但最小的"工作记忆"，一直讲到永久保存的"情景记忆"，并逐一拆解了 6 种关键记忆机制：

- Working Memory（工作记忆）：即上下文窗口，模型的"内存条"
- Short-Term / Session Memory（短期/会话记忆）：一次对话内的状态
- Long-Term Memory（长期记忆）：跨会话持久保存
- Episodic Memory（情景记忆）：记录"试过什么、成败如何"
- Observational Memory（观察记忆）：从对话中提炼离散事实
- User Modeling（用户建模）：不断深化的用户画像

最后通过一张对比表，横向比较了主流框架在记忆能力上的差异。下面逐节展开。

## 摘要内容

### 18. The Memory Hierarchy（记忆的分层结构）

原文用一张从快到慢、从小到大的分层图，勾勒出 Agent 记忆的完整结构。理解这张图是理解后续所有内容的前提：

```sql
┌──────────────────────────────────────────────┐
│  WORKING MEMORY（工作记忆）                    │  ← 最快
│  = Context Window（上下文窗口）                 │    最小
│  当前对话                                       │    ~200k tokens
│  生命周期：单次请求                              │
├──────────────────────────────────────────────┤
│  SHORT-TERM MEMORY（短期记忆）                  │
│  = Session State（会话状态）                    │
│  压缩摘要（compaction summaries）               │
│  生命周期：单次对话                              │
├──────────────────────────────────────────────┤
│  LONG-TERM MEMORY（长期记忆）                    │
│  = Persistent Store（持久化存储）                │
│  文件、向量数据库、观察记录                        │
│  生命周期：跨对话                                 │
├──────────────────────────────────────────────┤
│  EPISODIC MEMORY（情景记忆）                     │  ← 最慢
│  = Experience Log（经验日志）                    │    最大
│  什么成功、什么失败                               │    永久保存
│  生命周期：永远                                   │
└──────────────────────────────────────────────┘
```

**核心要点：**

- 速度 vs. 容量成反比 ：越往上越快但越有限，越往下越慢但越庞大、越持久。
- 工作记忆 最快，但只能存活"单次请求"，容量约 ~200k tokens 。
- 情景记忆 最慢，但容量最大、永久保存。
- 数据从上层流向下层（通过箭头连接）：工作记忆里的关键信息会被沉淀到短期记忆，再进一步固化到长期记忆和情景记忆中。

这张图奠定了全篇的世界观：**记忆不是单一的"存/取"，而是一个分层的、有取舍的体系。**

### 19. Working Memory（Context Window）—— 工作记忆（上下文窗口）

工作记忆就是 LLM 的 **“内存条（RAM）”**——即当前这一轮对话能"看到"的全部内容。模型此刻能处理的一切，都在这个窗口里。

#### 优化策略（Optimization Strategies）

原文给出四条黄金法则：

- 精简系统提示词（Minimize system prompt size） ——只组装当前真正需要的内容，不要把什么都塞进去。
- 按需加载工具（JIT tool loading） ——不要一次性把所有工具描述都放进上下文，用到再加载。
- 尽早压缩（Compact early） ——别等窗口满了才压缩，要提前。
- 结构化消息（Structured messages） ——消息要密集、事实化，去掉废话。

#### 什么应该放进工作记忆（What Belongs）

- 当前任务描述（Current task description）
- 最近的对话轮次（最后 5-10 轮）
- 正在进行的工具返回结果（Active tool results）
- 当前正在编辑的文件内容
- 对更早历史做的压缩摘要（Compaction summary）

#### 什么不该放进工作记忆（What Doesn’t Belong）

- 完整的对话历史 → 交给**压缩（compaction）**处理
- 全部可用工具的描述 → 用 JIT（按需加载）
- 全部技能指令（skill instructions）→ 用**目录（catalogs）**管理
- 用户的整个项目历史 → 交给 长期记忆（long-term memory）

**一句话总结**：工作记忆极其宝贵，只放"此刻要用"的东西，其余全部下沉到低层级记忆。

### 20. Short-Term / Session Memory（短期 / 会话记忆）

短期记忆在**单次对话会话内**持久存在，但会话结束后就消失，不会跨会话保留。它解决的是"在同一段对话里，Agent 如何记住自己已经做了什么、决定了什么"。

原文给出了三种主流实现方式。

#### 实现一：状态对象（State Object）

用一个普通的类来维护单次会话的状态：

```python
class SessionState:
    """Maintains state across a single conversation session."""
    def __init__(self):
        self.goal: str = ""
        self.decisions: list[Decision] = []
        self.files_modified: list[FileChange] = []
        self.errors: list[Error] = []
        self.plan: Optional[Plan] = None
        self.compaction_summaries: list[str] = []
    def to_context(self) -> str:
        """Format state for injection into context."""
        return f"""
## Session State
Goal: {self.goal}
Decisions: {self.format_decisions()}
Files Modified: {self.format_files()}
Current Plan: {self.plan}
"""
```

**含义解读**： `SessionState`  把本次会话的关键信息（目标、决策、改过的文件、遇到的错误、当前计划、压缩摘要）集中管理，并通过  `to_context()`  方法格式化成一段文本，重新注入到上下文里。这样即使上下文窗口滚动，Agent 也不会丢失"我已经做了什么"。

#### 实现二：Pydantic 状态（CrewAI）

CrewAI 用 Pydantic 模型来定义结构化状态：

```javascript
from
```

```python
from pydantic import BaseModel
class ResearchState(BaseModel):
    topic: str
    sources_found: list[str] = []
    key_findings: list[str] = []
    draft_report: str = ""
    review_feedback: str = ""
    is_complete: bool = False
# State flows through the pipeline, validated at each step
```

****： `ResearchState`  描述了一个研究任务从"主题 → 找到来源 → 关键发现 → 草稿 → 评审反馈 → 完成"的完整流程。Pydantic 的好处是**自带类型校验**——状态在流程的每一步流转时都会被验证，保证数据的完整与正确。

#### 实现三：LangGraph Checkpoints（检查点）

LangGraph 采用"检查点"机制，自动在每一步之后保存状态：

```

```

```makefile
from langgraph.checkpoint.memory import MemorySaver
# State is automatically checkpointed after every node
app = graph.compile(checkpointer=MemorySaver())
# Can resume from any checkpoint
config = {"configurable": {"thread_id": "session-123"}}
result = app.invoke(input, config)
# Later: resume the same session
result = app.invoke(new_input, config)  # Picks up from checkpoint
```

**含义解读**：通过  `MemorySaver()`  检查点器，状态在每个节点（node）执行后自动保存。只要带上相同的  `thread_id` （如  `"session-123"` ），之后就能从任意检查点**恢复（resume）**同一次会话，继续往下执行。这为实现"可中断、可续跑"的多轮 Agent 流程打下了基础。

### 21. Long-Term Memory（长期记忆）

长期记忆**跨对话会话持久保存**，是赋予 Agent "连续性（continuity）"的关键——它让 Agent 今天能记得昨天发生的事。

原文介绍了三种实现方案，并明确推荐**混合方案（Hybrid）**为最佳实践。

#### 方案 A：基于文件（File-Based）—— OpenClaw、Claude Code 采用

用一组 Markdown 文件来组织记忆

```bash
memory/
├── user.md          # 用户是谁、偏好
├── project.md       # 项目背景、架构
├── feedback.md      # 纠正与已确认的做法
├── reference.md     # 外部资源索引
└── MEMORY.md        # 索引文件
```

**优点（Advantages）：**

- 人类可读、可手动编辑
- 可用 Git 做版本控制
- 无需数据库依赖
- 任何系统崩溃后依然存活
- 可检查、可调试

**记忆文件示例：**

```markdown
---
name: User Preferences
type: user
description: User's coding preferences and work style
---
- Senior engineer, 10+ years Python experience
- Prefers functional style over OOP
- Uses pytest, not unittest
- Deploys to AWS ECS
- Working hours: UTC+3, typically 9am-7pm
- Prefers terse responses, no hand-holding
```

**检索（Retrieval）：** 对记忆文件做关键词 + 语义搜索：

```python
def recall_memories(query: str, memory_dir: str) -> list[str]:
    """Simple keyword + semantic search over memory files."""
    memories = []
    for file in glob(f"{memory_dir}/*.md"):
        content = read(file)
        if is_relevant(content, query):  # Keyword or embedding search
            memories.append(content)
    return memories
```

#### 方案 B：向量存储（Vector Store）

用向量数据库做语义检索：

```makefile
from chromadb import Client
memory_db = Client()
collection = memory_db.create_collection("agent_memory")
# Store memory
collection.add(
    documents=["User prefers functional Python with type hints"],
    metadatas=[{"type": "user_preference", "date": "2026-03-15"}],
    ids=["mem_001"]
)
# Retrieve relevant memories
results = collection.query(
    query_texts=["What coding style does the user prefer?"],
    n_results=5
)
```

**优点（Advantages）：**

- 语义搜索（能找到概念上相似的记忆）
- 可扩展到大规模记忆库
- 自动按相关度排序

**缺点（Disadvantages）：**

- 需要嵌入模型（embedding model）
- 人类可读性差
- 有数据库依赖
- 可能返回不相关的结果

#### 方案 C：混合方案（Hybrid）—— 最佳实践（Best Practice）

原文推荐将"文件"与"向量"结合：

```python
class MemorySystem:
    def __init__(self):
        self.file_store = FileMemory("./memory/")      # Structured, human-readable
        self.vector_store = VectorMemory("./vectors/")  # Semantic search
    def store(self, memory: Memory):
        # Write to file (human-readable, persistent)
        self.file_store.write(memory)
        # Also index in vector store (semantic search)
        self.vector_store.embed_and_store(memory)
    def recall(self, query: str, top_k: int = 5) -> list[Memory]:
        # Combine results from both stores
        file_results = self.file_store.keyword_search(query)
        vector_results = self.vector_store.semantic_search(query, top_k)
        return deduplicate_and_rank(file_results + vector_results)
```

**含义解读**：

- 写入（store） ：同一条记忆既写进文件（保证人类可读、持久化），又索引进向量库（获得语义搜索能力）。
- 召回（recall） ：同时从文件库做 关键词搜索 、从向量库做 语义搜索 ，然后把两边结果 去重 + 排序 后返回。
- 这样同时拿到了"可读可调试"和"语义智能检索"两种好处，兼顾了工程实用性与检索质量。

### 22. Episodic Memory（情景记忆）

这是 2026 年最具创新性的记忆模式，由 **Hermes Agent** 首创。

#### 什么是情景记忆（What Is Episodic Memory）

它是一份结构化的记录，专门记下 **Agent 尝试过什么、什么成功、什么失败**。

```python
class Episode:
    task_type: str          # "deploy"、"bug-fix"、"code-review"
    approach: str           # 用了什么策略
    outcome: str            # "success"、"partial"、"failure"
    key_actions: list[str]  # 具体采取了哪些步骤
    lessons: str            # 下次应该怎样做得不同
    timestamp: datetime
    similarity_embedding: list[float]  # 用于语义匹配
```

**含义解读**：每一个  `Episode` （情景）都是一条"经验记录"，包含任务类型、采用的方法、结果（成功/部分成功/失败）、关键动作、以及最重要的**经验教训（lessons）**，最后还有时间戳和用于相似匹配的嵌入向量。

#### 它是如何工作的（How It Works，以 Hermes Agent 为例）

```makefile
# 1. 完成任务后，写下一条情景记录
episode = Episode(
    task_type="deploy-to-ecs",
    approach="Used CDK to define infrastructure, then deployed via CLI",
    outcome="failure",
    key_actions=[
        "Created ECS task definition",
        "Built Docker image",
        "Pushed to ECR",
        "Deployed with `cdk deploy`"
    ],
    lessons="CDK deploy failed because the VPC subnet was private. "
            "Next time, check subnet type before deploying. "
            "Use `aws ec2 describe-subnets` to verify."
)
episodic_store.save(episode)
# 2. 下次遇到 SIMILAR（相似）任务前，检索相关情景
similar_episodes = episodic_store.search("deploy to ECS", top_k=3)
# 3. 在执行开始前，把情景注入上下文
context += format_episodes(similar_episodes)
# 此时 Agent 已经知道："上次我部署到 ECS 失败了，
# 因为子网是私有的。这次我应该先检查子网类型。"
```

**含义解读**：整个过程分三步——① 任务完成后复盘并存档；② 下次遇到相似任务时提前检索；③ 在动手**之前**就把历史经验注入上下文。这样 Agent 在还没开始犯错时，就已经"未卜先知"地避开了上次的坑。

#### 为什么它如此强大（Why This Is Powerful）

- 从错误中学习 ，而无需重新训练模型
- 迁移学习（transfer learning） ——把经验迁移到相似任务
- 持续改进 ——Agent 在重复性任务上越做越好
- 透明性（transparency） ——你可以检查 Agent 为何选择某种做法

#### 自我改进闭环（The Self-Improvement Loop）

```sql
Task（任务）→ Execute（执行）→ Record Episode（记录情景）→
Future Similar Task（未来相似任务）→ Recall Episodes（回忆情景）→
Adjust Approach（调整方法）→ Execute Better（更好地执行）→ Record（记录）→ ...
```

原文强调，这形成了一个**正反馈循环（positive feedback loop）**：Agent 随着时间推移真正地变得越来越强。

### 23. Observational Memory（观察记忆）

由 **Mastra** 首创，这种模式**不存储整段对话，而是提炼出离散的事实（discrete facts）**。

#### 传统记忆 vs. 观察记忆（Traditional vs. Observational）

原文用一组鲜明的 token 对比说明其价值：

```bash
传统记忆（Traditional Memory）:
  "User: Can you help me set up the project?
   I use TypeScript and deploy to Vercel.
   The database is Supabase."
  → 存储 47 个 tokens
观察记忆（Observational Memory）:
  - "User's language: TypeScript"   → 5 个 tokens
  - "Deploy target: Vercel"         → 4 个 tokens
  - "Database: Supabase"            → 3 个 tokens
  → 仅存储 12 个 tokens（节省 4 倍）
```

**含义解读**：同一段对话，传统做法原样保存要 47 个 token；而观察记忆把它提炼成 3 条独立事实，只需 12 个 token，**节省约 4 倍**。

#### 实现方式（Implementation）

用一个 LLM 调用从对话中抽取事实：

```python
def extract_observations(conversation: list[Message]) -> list[str]:
    """Extract discrete, standalone facts from a conversation."""
    return llm.generate(
        system="""Extract key facts from this conversation as discrete,
        standalone observations. Each should be:
        - Independently useful (doesn't need context from the conversation)
        - Factual (not opinion or sentiment)
        - Actionable (helps with future tasks)
        Format: one fact per line, start with the category.
        Examples:
        - [PREFERENCE] User prefers TypeScript over JavaScript
        - [ARCHITECTURE] Auth service uses JWT with RS256 signing
        - [CONVENTION] Team uses conventional commits format
        - [CONSTRAINT] API rate limit is 100 requests/minute
        """,
        user=format_conversation(conversation)
    )
```

**含义解读**：抽取出的每条"观察"都必须满足三个标准——

- 独立有用（Independently useful） ：脱离原对话也能看懂；
- 事实性（Factual） ：是事实而非观点或情绪；
- 可行动（Actionable） ：对未来的任务有帮助。

并且用**分类标签**组织，如  `[PREFERENCE]` （偏好）、 `[ARCHITECTURE]` （架构）、 `[CONVENTION]` （约定）、 `[CONSTRAINT]` （约束）。

#### 何时使用（When to Use）

- 当 token 成本重要时（可省 4-10 倍 ）
- 当需要快速召回时（短事实更易搜索）
- 当对话很长但信息稀疏时
- 当同样的事实适用于许多对话时

### 24. User Modeling（用户建模）

在这一节，Agent 会构建一个**不断演化（evolving）的用户画像**——记录"用户是谁"。

#### Claude Code 的用户记忆（User Memory）

```diff
---
name: user_preferences
type: user
---
- Senior engineer, deep Python expertise, new to React
- Prefers terse responses, no trailing summaries
- Uses vim keybindings
- Working on e-commerce platform (Django + React)
- Prefers single bundled PRs over many small ones for refactors
```

**含义解读**：Claude Code 把用户画像存成一个带 YAML frontmatter 的记忆文件，记录用户的资历、专长、偏好（如简洁回复、不要结尾总结）、工具习惯（vim 键位）、当前项目，甚至 PR 风格偏好（重构时喜欢合并成一个大 PR，而不是拆成很多小 PR）。

#### Hermes Agent 的深化模型（Deepening Model）

Hermes 的用户模型会**随会话不断加深（deepening）**：

```python
class UserModel:
    """Evolves across sessions."""
    # 第 1 次会话：基本事实
    name: str
    timezone: str
    language_preferences: list[str]
    # 第 5 次会话：工作模式
    typical_tasks: list[str]
    communication_style: str  # "terse"、"detailed"、"casual"
    expertise_areas: list[str]
    # 第 20 次会话：深度理解
    decision_patterns: list[str]
    common_mistakes: list[str]
    preferred_solutions: dict[str, str]  # problem_type → approach
    def update(self, observation: str):
        """Integrate new observation into user model."""
        # ... LLM-powered merging of new info
```

**含义解读**：这是一个**分层渐进**的用户画像——

- 初期（会话 1） ：只记录姓名、时区、语言偏好等基本信息；
- 中期（会话 5） ：积累典型任务、沟通风格、专长领域；
- 后期（会话 20） ：达到深度理解——掌握用户的决策模式、常见错误、以及"某类问题 → 偏好解法"的映射。

 `update()`  方法通过 LLM 把新观察**合并（merging）**进现有模型，使画像随时间越来越立体。

### 25. Memory Implementations Compared（各种记忆实现的对比）

原文用一张表横向比较了主流框架在六项记忆能力上的覆盖情况：

| Framework（框架） | File-Based（基于文件） | Vector DB（向量库） | Episodic（情景记忆） | Observational（观察记忆） | User Model（用户建模） | Self-Nudging（自我提示） |
| --- | --- | --- | --- | --- | --- | --- |
| ** OpenClaw ** | ✅ 主要方式 | ✅ 搜索 | ❌ | ❌ | ❌ | ✅ |
| ** Claude Code ** | ✅ CLAUDE.md | ❌ | ❌ | ❌ | ✅ 记忆文件 | ✅ |
| ** Hermes Agent ** | ✅ | ✅ FTS5 | ✅ 主要方式 | ❌ | ✅ 深度模型 | ✅ |
| ** Mastra ** | ❌ | ✅ | ❌ | ✅ 主要方式 | ❌ | ❌ |
| ** LangGraph ** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| ** CrewAI ** | ❌ | ✅ 可选 | ❌ | ❌ | ❌ | ❌ |
| ** n8n ** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

**关键洞察（Key insight）**：

- 记忆最丰富的系统（Hermes、OpenClaw）都出现在"个人 Agent（personal agents）" 中——因为这类 Agent 重视与用户的 长期关系 ，所以愿意在记忆上深度投入。
- 框架级工具（LangGraph、CrewAI）则把记忆的实现留给开发者 ——它们本身只提供流程编排，不内置记忆能力，需要开发者自行选择和搭建。

**读表提示**：

- Hermes Agent 是唯一同时具备"文件 + 向量 + 情景记忆 + 深度用户建模 + 自我提示"的全能选手，尤其在 情景记忆 上做到"主要能力（Primary）"。
- Mastra 独辟蹊径，把 观察记忆 作为主打能力。
- Claude Code 以  `CLAUDE.md`  文件为核心，辅以用户记忆文件。
- 而 LangGraph、n8n 等纯编排框架在记忆这一列几乎全空，印证了"记忆能力需要开发者自己补"的结论。

## 总结

本部分（Part V: Memory Systems）系统地讲解了 AI Agent 的**记忆工程**，核心可以归纳为三点：

**第一，记忆是分层的。** 从快到慢、从小到大依次是：

- 工作记忆（Working Memory） = 上下文窗口，约 200k tokens，只活单次请求，要极力精简；
- 短期/会话记忆（Short-Term Memory） = 会话状态，靠 State 对象、Pydantic 模型或 LangGraph 检查点实现；
- 长期记忆（Long-Term Memory） = 持久化存储，最佳实践是"文件 + 向量"的混合方案；
- 情景记忆（Episodic Memory） = 经验日志，永久保存"什么成功、什么失败"。

**第二，2026 年有两个亮点模式。** 一是 **Hermes 的情景记忆**——让 Agent 无需重训就能"吃一堑长一智"，形成自我改进的正反馈闭环；二是 **Mastra 的观察记忆**——把对话提炼成离散事实，节省 4-10 倍 token。

**第三，记忆能力分布不均。** 记忆最完善的系统（Hermes、OpenClaw）集中在重视长期关系的个人 Agent；而框架级工具（LangGraph、CrewAI）把记忆实现留给开发者，需要自行选型与组合。

一句话概括全篇主旨：**聪明的模型 + 分层的记忆 = 真正有"连续性"和"成长性"的 Agent。**

## 参考 URL

- 主链接：https://github.com/vasilyevdm/ai-agent-handbook/blob/main/COMPREHENSIVE_AGENT_ENGINEERING_GUIDE_2026.md

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzkwOTAxOTY4Nw%3D%3D&mid=2247485424&idx=1&sn=d8af59560275867c11a560e18eb47c30&chksm=c0c058b8f7b7d1aee7d2e4ec20e3cfb117e8c0247b6fabd36db9c5fe064fceb034bfe1208b00
