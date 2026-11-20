---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651038648&idx=1&sn=c7502cbd8c853aad8bc0c70ffaa85420&chksm=8120172db6579e3b87a8d43909e51a07274068da1e1ab0f0048aa0501d5485e630440bfba948"
title: "深入解析开源 AI Agent 平台 Suna 的记忆系统：从对话中「记住」用户，让 AI 更懂你"
account: "ArchSynapse AI"
published_at: "2026-02-21 22:00:00"
saved_at: "2026-11-15 12:20:22"
sync_id: "art_f66ee24113a24cef95cf3829931bf40e"
parse_status: "ok"
---

# 深入解析开源 AI Agent 平台 Suna 的记忆系统：从对话中「记住」用户，让 AI 更懂你

![图片 1](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的记忆系统：从对话中「记住」用户，让%20AI%20更懂你/img_1.gif)

![图片 2](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的记忆系统：从对话中「记住」用户，让%20AI%20更懂你/img_2.gif)

![图片 3](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的记忆系统：从对话中「记住」用户，让%20AI%20更懂你/img_3.svg)

![图片 4](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的记忆系统：从对话中「记住」用户，让%20AI%20更懂你/img_4.gif)

![图片 5](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的记忆系统：从对话中「记住」用户，让%20AI%20更懂你/img_5.svg)

![图片 6](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的记忆系统：从对话中「记住」用户，让%20AI%20更懂你/img_6.svg)

![图片 7](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的记忆系统：从对话中「记住」用户，让%20AI%20更懂你/img_7.gif)

![图片 8](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的记忆系统：从对话中「记住」用户，让%20AI%20更懂你/img_8.gif)

![图片 9](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的记忆系统：从对话中「记住」用户，让%20AI%20更懂你/img_9.gif)

![图片 10](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的记忆系统：从对话中「记住」用户，让%20AI%20更懂你/img_10.svg)

![图片 11](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的记忆系统：从对话中「记住」用户，让%20AI%20更懂你/img_11.gif)

![图片 12](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的记忆系统：从对话中「记住」用户，让%20AI%20更懂你/img_12.gif)

![图片 13](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的记忆系统：从对话中「记住」用户，让%20AI%20更懂你/img_13.gif)

# 吹灯窗更明，月照一天雪

> 本文基于 Suna（Kortix）后端代码，详细解析其**记忆系统**的作用、架构与实现，适合对 AI 产品架构与 RAG/记忆能力感兴趣的读者。

## 一、记忆系统的作用与价值

在长线使用的 AI 助手场景里，**上下文窗口**只能容纳最近若干轮对话，一旦刷新或新开会话，模型就「失忆」了。Suna 的**记忆系统（Memory）要解决的是：把用户在对话中暴露的关键信息**持久化下来，在后续任意会话中按需检索并注入，让 AI 始终「记得」用户是谁、偏好什么、在做什么项目，从而提供更连贯、个性化的体验。

具体来说，记忆系统承担三类能力：

- 写入（提取与存储） 从对话中自动识别「值得记住」的信息（如姓名、角色、偏好、项目背景），经 LLM 抽取为结构化记忆，再向量化存入数据库。
- 读取（检索与注入） 在每次构建 Agent 系统提示或上下文时，用当前会话的 首条用户消息 （或等价 query）做语义检索，将相关记忆格式化后注入到上下文中，供模型使用。
- 管理与配置 支持按用户/会话开关记忆、按订阅等级限制条数与检索数，并提供列表、删除、统计等 API，方便前端做「记忆管理」和设置页。

整体上，这是一个典型的 **「对话 → 抽取 → 向量存储 → 检索 → 注入」** 的 RAG 式架构，只不过「文档」来自对话内容，且与账号、会话、计费深度集成。

## 二、整体架构一览

记忆系统在代码上集中在  `backend/core/memory/` ，与计费、线程、Agent 管道等模块协作，整体数据流可以概括为：

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           记忆系统整体数据流                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  [ 对话消息 ]                                                                 │
│       │                                                                     │
│       ▼                                                                     │
│  ┌─────────────────┐     ┌──────────────────┐     ┌─────────────────────┐   │
│  │ 后台任务         │────▶│ MemoryExtraction │────▶│ 提取结果              │   │
│  │ run_memory_     │     │ Service          │     │ (content, type,     │   │
│  │ extraction()    │     │ (LLM + Prompt)   │     │  confidence, meta)  │   │
│  └─────────────────┘     └──────────────────┘     └──────────┬──────────┘   │
│                                                              │              │
│                                                              ▼              │
│  ┌─────────────────┐     ┌──────────────────┐     ┌─────────────────────┐   │
│  │ run_memory_     │────▶│ EmbeddingService │────▶│ user_memories       │   │
│  │ embedding()     │     │ (OpenAI/Voyage/  │     │ (pgvector 1536)     │   │
│  │                 │     │  Local)          │     │                     │   │
│  └─────────────────┘     └──────────────────┘     └─────────────────────┘   │
│                                                                             │
│  [ 每次请求构建 Prompt ]                                                      │
│       │                                                                     │
│       ▼                                                                     │
│  ┌─────────────────┐     ┌──────────────────┐     ┌─────────────────────┐   │
│  │ PromptManager   │────▶│ MemoryRetrieval  │────▶│ search_memories_    │   │
│  │ _fetch_user_    │     │ Service          │     │ by_similarity RPC   │   │
│  │ memories()      │     │ (embed query +   │     │                     │   │
│  │                 │     │  vector search)  │     │                     │   │
│  └─────────────────┘     └──────────────────┘     └──────────┬──────────┘   │
│                                                              │              │
│                                                              ▼              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ format_memories_for_prompt() → "[CONTEXT - User Memory]\n...\n..."  │    │
│  │ 作为一条 user 消息与 system / 文件上下文一起注入到 LLM 消息列表            │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

核心模块对应关系：

| 模块 | 路径 | 职责 |
| --- | --- | --- |
| 数据模型 |  `core/memory/models.py`  | 记忆类型枚举、MemoryItem / ExtractedMemory 等 |
| 存储与 RPC |  `core/memory/repo.py`  + Supabase 迁移 | 表结构、RLS、  `search_memories_by_similarity`  /  `get_memory_stats`  |
| 抽取 |  `core/memory/extraction_service.py`  | 对话格式化 → LLM 抽取 → JSON 解析 |
| 嵌入 |  `core/memory/embedding_service.py`  | 多 Provider（OpenAI / Voyage / Local）抽象与调用 |
| 检索 |  `core/memory/retrieval_service.py`  | 检索、列表、统计、删除、格式化注入文本 |
| 后台任务 |  `core/memory/background_jobs.py`  | 异步执行「提取」与「嵌入并落库」 |
| HTTP API |  `core/memory/api.py`  | 记忆 CRUD、统计、用户/会话级记忆开关 |
| 计费与开关 |  `core/billing/shared/config.py`  | 按 tier 的  `memory_config`  （enabled / max_memories / retrieval_limit） |

下面按「数据模型 → 存储 → 抽取 → 嵌入 → 检索与注入 → API → 配置」顺序展开实现细节。

## 三、数据模型与存储

### 3.1 记忆类型（MemoryType）

记忆被分为四类，便于检索时按类型分组展示和注入：

```
# backend/core/memory/models.py
class MemoryType(str, Enum):
    FACT = "fact"                      # 个人事实：姓名、角色、公司、地点等
    PREFERENCE = "preference"          # 偏好：沟通风格、工具、框架、语言等
    CONTEXT = "context"                # 项目/领域上下文：在做什么、技术栈、目标
    CONVERSATION_SUMMARY = "conversation_summary"  # 重要对话的要点或决策
```

抽取结果使用  `ExtractedMemory` （content、memory_type、confidence_score、metadata）；落库并参与检索的实体用  `MemoryItem` ，额外包含 id、account_id、embedding、source_thread_id、时间戳等。

### 3.2 表结构（Supabase / PostgreSQL）

迁移文件  `20251211102440_user_memories.sql`  中定义：

- user_memories
-  `memory_id`  (UUID)、  `account_id`  、  `content`  (TEXT)、  `memory_type`  (enum)、
-  `embedding`  **vector(1536)**（与 OpenAI text-embedding-3-small 维度一致）、
-  `source_thread_id`  、  `confidence_score`  、  `metadata`  (JSONB)、时间戳。
- 外键：  `account_id`  → basejump.accounts，  `source_thread_id`  → threads。

- memory_extraction_queue 用于后台任务队列：  `account_id`  、  `thread_id`  、  `message_ids`  (JSONB)、  `status`  （pending/processing/completed/failed）等。

索引包括：

-  `account_id`  、  `memory_type`  、  `created_at`  、  `source_thread_id`  ；
- 向量索引：  `ivfflat (embedding vector_cosine_ops)`  ，用于按余弦相似度检索。

### 3.3 向量检索 RPC

```
-- 语义检索：按 query 向量找最相似且超过阈值的记忆
CREATE OR REPLACE FUNCTION search_memories_by_similarity(
    p_account_id UUID,
    p_query_embedding vector(1536),
    p_limit INTEGER DEFAULT 10,
    p_similarity_threshold FLOAT DEFAULT 0.7
)
RETURNS TABLE (memory_id UUID, content TEXT, memory_type memory_type, ...)
```

实现里用  `1 - (um.embedding <=> p_query_embedding)`  作为相似度（pgvector 的  `<=>`  为余弦距离），只返回相似度 ≥ 阈值的行，并按距离排序、limit。

另外有  `get_memory_stats(p_account_id)`  返回该账号的记忆总数、按类型聚合、最早/最晚时间，供前端统计与展示。

### 3.4 行级安全（RLS）

 `user_memories`  与  `memory_extraction_queue`  均开启 RLS：

- 用户只能访问自己所属 account 的数据（通过 basejump.accounts / account_user 判定）；
-  `service_role`  拥有全部权限，供后端任务与 API 使用。

## 四、记忆提取管道（Extraction）

### 4.1 触发方式

提取在**后台异步**执行，不阻塞主请求。入口在  `core/memory/background_jobs.py` ：

- run_memory_extraction(thread_id, account_id, message_ids) 根据  `message_ids`  从 DB 拉取消息，调用  `MemoryExtractionService.extract_memories()`  ，若得到非空列表，再启动 run_memory_embedding 做向量化并写入  `user_memories`  。
- start_memory_extraction(thread_id, account_id, message_ids) 用  `asyncio.create_task(run_memory_extraction(...))`  投递任务。
- 对外暴露的 extract_memories_from_conversation 是一个带  `.send()`  的封装，内部在  `ENABLE_MEMORY=True`  时调用上述逻辑。

调用方只需在合适的时机（例如某轮对话消息落库后）传入  `thread_id / account_id / message_ids`  即可触发「提取 → 嵌入 → 存储」管道。

### 4.2 MemoryExtractionService：对话格式化与 LLM 抽取

 `extraction_service.py`  核心流程：

- 全局与订阅检查 若  `config.ENABLE_MEMORY`  为 False 或当前 tier 未开启记忆，直接返回空列表。
- 对话格式化  `_format_conversation(messages)`  将消息列表转成纯文本：
- 只保留  `user`  /  `assistant`  的 content；
- 若 content 为 JSON 则解析后取  `content`  或兼容 tool_calls 等结构。 若最终文本过短（如
-  `worth_extracting`  、  `reason`  、  `memories[ ]`  ，每项含  `content`  、  `memory_type`  、  `confidence_score`  、  `metadata`  。

- 先让模型判断对话是否「值得抽取」（避免无意义闲聊、纯测试等）；
- 若值得，再按类型（fact / preference / context / conversation_summary）输出结构化 JSON：

- 解析与校验
- 支持从 markdown 代码块中剥离 JSON；
- 若  `worth_extracting == False`  或  `memories`  为空，返回空列表；
- 否则将每条  `memories[i]`  转成  `ExtractedMemory`  并做类型/数值校验，失败项仅打日志并跳过。

这样就把「是否记、记什么、记成哪一类」都交给 LLM，在保证可控的前提下尽量自动化。

## 五、向量嵌入与存储（Embedding）

### 5.1 EmbeddingService 与多 Provider

 `embedding_service.py`  中定义了抽象类 **EmbeddingProvider**（ `embed(texts)`  /  `embed_single(text)` ），并实现：

- OpenAIEmbeddingProvider ：  `text-embedding-3-small`  （或  `config.MEMORY_EMBEDDING_MODEL`  ），用于生产常用。
- VoyageAIEmbeddingProvider ：Voyage 的  `voyage-2`  ，适合对成本/质量有不同要求的部署。
- LocalEmbeddingProvider ：如  `all-MiniLM-L6-v2`  ，本地 sentence-transformers，维度需与 DB 中 vector 一致或另行迁移。

**EmbeddingService** 根据  `config.MEMORY_EMBEDDING_PROVIDER`  创建对应 provider，对外提供：

-  `embed_text(text)`  → 单条向量；
-  `embed_texts(texts)`  /  `embed_batch(texts, batch_size)`  → 批量向量。

写入  `user_memories`  时使用的是 **1536 维**（与 OpenAI 默认一致），因此若切换为其他维度，需要改表结构或做映射。

### 5.2 run_memory_embedding：写入与配额

在 **run_memory_embedding(account_id, thread_id, extracted_memories)** 中：

- 再次检查  `ENABLE_MEMORY`  与当前 tier 的  `get_memory_config`  。
- 查询该 account 当前记忆条数，若本次写入后超过 max_memories ，则按 confidence_score 升序 删除最旧的若干条（即优先保留高置信度记忆），再插入新记录。
- 对  `extracted_memories`  中每条 content 调用  `embed_texts`  得到向量，与  `memory_type`  、  `confidence_score`  、  `metadata`  、  `source_thread_id`  一起 insert 到  `user_memories`  。

这样既保证「不超过订阅上限」，又尽量保留高质量记忆。

## 六、记忆检索与注入（Retrieval）

### 6.1 MemoryRetrievalService.retrieve_memories()

在每次需要为当前会话准备「用户记忆」时（见下节 Prompt 构建），会调用 **retrieve_memories(account_id, query_text, tier_name, similarity_threshold=0.1)** ：

- 开关与限额 若  `ENABLE_MEMORY=False`  或 tier 未启用记忆或  `retrieval_limit == 0`  ，直接返回空列表。
- 缓存 使用  `Cache.get(cache_key)`  ，key 含  `account_id`  与  `query_text`  的 hash，TTL 60s，避免同一会话短时间重复检索。
- 无记忆则跳过 若  `count_user_memories(account_id) == 0`  ，不再调 RPC。
- 向量检索
- 用 query_text 调用  `embedding_service.embed_text()`  得到 query 向量；
- 调用 Supabase RPC search_memories_by_similarity ，传入  `p_account_id`  、  `p_query_embedding`  、  `p_limit=retrieval_limit`  、  `p_similarity_threshold`  ；
- 将返回行转为  `MemoryItem`  列表并写回缓存。

删除/清空记忆时，会按 pattern 使该 account 的检索缓存失效（ `_invalidate_cache` ）。

### 6.2 注入到 Prompt：从哪里取 query？怎么塞进消息？

记忆的注入发生在 **PromptManager.build_system_prompt()** （ `core/agents/runner/prompt_manager.py` ）中，与知识库、用户上下文、文件等并行拉取：

- memory_task = PromptManager._fetch_user_memories(user_id, thread_id, client)

**_fetch_user_memories** 逻辑概要：

- 若  `ENABLE_MEMORY=False`  或缺少  `user_id`  /  `thread_id`  / client，返回 None。
- 检查 用户级 与 会话级 记忆开关：
-  `threads_repo.get_user_memory_enabled(user_id)`
-  `threads_repo.get_thread_memory_enabled(thread_id)`  任一关闭则不再取记忆。

- 取 当前线程的第一条用户消息 作为检索 query：
-  `threads_repo.get_first_user_message_content(thread_id)`  ，解析 JSON 后取  `content`  或整段文本；
- 若长度 **format_memories_for_prompt** 按类型分组，例如：

- Personal Facts: ...
- Preferences: ...
- Context: ...
- Past Conversations: ...

最终在  `build_system_prompt`  里，若有  `memory_data` ，会拼成：

```
[CONTEXT - User Memory]
# What You Remember About This User
...（上面格式化的记忆）...
[END CONTEXT]
```

作为 **一条 user 消息** 与「附件文件」等其它 context 一起，通过 **context_parts** 拼进返回的  `(system_message, memory_context)` 。   在 **prep_tasks** 与 **AgentPress** 的 pipeline 中， `memory_context`  会作为第一条 user 消息插入到消息列表，从而进入 LLM 的上下文，实现「每次请求都带上与本会话最相关的记忆」。

## 七、HTTP API 与配置

### 7.1 记忆 API（core/memory/api.py）

路由前缀  `/memory` ，在全局  `ENABLE_MEMORY=False`  时，多数接口直接返回空或 503。主要端点：

- GET /memory/memories 分页列表，可选按  `memory_type`  过滤；依赖 tier 的  `is_memory_enabled`  。
- GET /memory/stats 总条数、按类型统计、最早/最晚时间、当前 tier 的 max_memories / retrieval_limit、用户级 memory_enabled。
- POST /memory/memories 手动创建一条记忆（content、memory_type、confidence_score、metadata）；会做 embedding 并写入，并受 max_memories 限制（超限 402）。
- DELETE /memory/memories/{memory_id} 删除单条； DELETE /memory/memories?confirm=true 清空当前用户全部记忆。
- GET/PUT /memory/settings 用户级「记忆总开关」：读/写 basejump.accounts 的 memory_enabled（通过 RPC get_user_memory_enabled / set_user_memory_enabled）。
- GET/PUT /memory/thread/{thread_id}/settings 会话级「本线程是否使用记忆」：读/写 threads.memory_enabled（get_thread_memory_enabled / set_thread_memory_enabled）。

所有写操作都会校验订阅 tier 是否启用记忆（is_memory_enabled），未启用则 403。

### 7.2 配置项（core/utils/config.py）

- ENABLE_MEMORY （默认 False） 总开关：为 False 时，抽取、检索、API 均短路。
- MEMORY_EMBEDDING_PROVIDER  `openai`  /  `voyage`  /  `voyageai`  /  `local`  。
- MEMORY_EMBEDDING_MODEL 如  `text-embedding-3-small`  （OpenAI）。
- MEMORY_EXTRACTION_MODEL 抽取用的模型，如  `kortix/basic`  。

DB 侧还有 **memory_extraction_queue** 与 RPC（如 get_user_memory_enabled、set_thread_memory_enabled）在迁移  `20251211124058_memory_settings.sql`  等中定义，用于账号/会话级开关。

## 八、与计费、权限的集成

### 8.1 按 Tier 的 memory_config

在 **core/billing/shared/config.py** 中，每个 tier 有 **memory_config**：

- enabled ：该档是否开放记忆功能。
- max_memories ：单账号最大记忆条数（写入时超过会先删低置信度再插入）。
- retrieval_limit ：单次检索最多返回条数（retrieve_memories 的 limit）。

例如（节选）：

-  `none`  /  `free`  （未付费）：enabled=False 或 max/retrieval 很小（如 free 为 10 条、检索 2 条）。
-  `tier_2_20`  （Plus）：max_memories=100，retrieval_limit=15。
-  `tier_6_50`  （Pro）：max_memories=500，retrieval_limit=25。

**get_memory_config(tier_name)、**is_memory_enabled(tier_name) 被记忆的 API、检索、抽取、嵌入流程广泛使用，实现「按订阅等级控制记忆能力」。

### 8.2 用户与会话级开关

- 用户级 ：basejump.accounts 的 memory_enabled（或通过 RPC），关闭则所有会话都不再写入/检索记忆。
- 会话级 ：threads.memory_enabled，关闭则仅该线程不注入记忆（检索仍可能执行，但 _fetch_user_memories 会因 thread_memory_enabled=False 直接返回 None）。

这样既满足「全局不想被记住」的用户，也支持「这个敏感会话不用记忆」的细粒度控制。

## 九、小结

Suna 的记忆系统通过「**对话 → LLM 抽取 → 向量嵌入 → pgvector 存储 → 按首条用户消息检索 → 格式化注入 Prompt**」的闭环，在**不扩大单次请求上下文**的前提下，让 AI 在任意会话中都能复用用户的历史信息，实现连贯与个性化。   实现上具备：

- 类型化记忆 （fact / preference / context / conversation_summary）与 置信度 管理；
- 可插拔嵌入 （OpenAI / Voyage / Local）与 统一 1536 维 存储；
- 按订阅的条数/检索上限 与 用户/会话级开关 ；
- 后台异步抽取与嵌入 ，不阻塞主请求；
- 检索缓存 与 超限时按置信度淘汰 ，兼顾性能与质量。

若你正在做类似「AI 助手长期记忆」或「对话 RAG」的设计，希望这篇对 Suna 记忆系统的作用、架构与具体代码实现的拆解，能提供可直接参考的范本与细节。


---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651038648&idx=1&sn=c7502cbd8c853aad8bc0c70ffaa85420&chksm=8120172db6579e3b87a8d43909e51a07274068da1e1ab0f0048aa0501d5485e630440bfba948
