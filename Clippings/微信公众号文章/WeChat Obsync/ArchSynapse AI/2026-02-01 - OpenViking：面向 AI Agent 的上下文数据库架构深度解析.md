---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651037829&idx=1&sn=184c6258596deea65e08d76a660496b1&chksm=81201410b6579d06ea193216f1d591ed73a7a81ca3c38f0f28d42cf2191c1feeaf0d7be91e4e"
title: "OpenViking：面向 AI Agent 的上下文数据库架构深度解析"
account: "ArchSynapse AI"
published_at: "2026-02-01 22:00:00"
saved_at: "2026-11-14 13:44:39"
sync_id: "art_443990d4966b42b19ad2ee2d23e32694"
parse_status: "ok"
---

# OpenViking：面向 AI Agent 的上下文数据库架构深度解析

![图片 1](附件资源/OpenViking：面向%20AI%20Agent%20的上下文数据库架构深度解析/img_1.gif)

![图片 2](附件资源/OpenViking：面向%20AI%20Agent%20的上下文数据库架构深度解析/img_2.svg)

# 春归何处，寂寞无行路

> 本文将深入剖析 OpenViking 的后端架构设计，带你了解如何用文件系统范式解决 AI Agent 的上下文管理难题。

## 一、为什么需要上下文数据库？

在 AI Agent 的开发过程中，你是否遇到过这些问题：

- 上下文碎片化 ：用户记忆、项目资源、Agent 技能分散在不同系统中，难以统一管理
- 上下文爆炸 ：长时间运行的任务会产生海量上下文，Token 消耗急剧增加
- 检索效果差 ：传统 RAG 系统使用扁平存储，缺乏层级结构和全局视角
- 黑盒检索 ：检索链路不透明，难以调试和优化
- 缺乏自迭代 ：Agent 无法从历史任务中学习，每次都是"从零开始"

OpenViking 正是为解决这些痛点而生的**上下文数据库（Context Database）**。它采用独特的**文件系统范式**，将所有上下文统一组织为虚拟文件系统，支持分层投递、语义检索和自动记忆抽取。

## 二、整体架构概览

OpenViking 采用经典的分层架构设计，从上到下依次为：

```
┌─────────────────────────────────────────────────────────────┐
│                     客户端接口层 (Python)                     │
│               SyncOpenViking / AsyncOpenViking              │
├─────────────────────────────────────────────────────────────┤
│      解析层          │      检索层          │     会话层       │
│   (Parse Module)    │  (Retrieve Module)  │ (Session Mgmt)  │
├─────────────────────────────────────────────────────────────┤
│                        存储抽象层                             │
│          VikingFS (URI 映射) + VectorDB (向量索引)            │
├─────────────────────────────────────────────────────────────┤
│                     C++ 高性能后端                            │
│        IndexEngine (索引引擎) + KVStore (存储引擎)             │
└─────────────────────────────────────────────────────────────┘
```

这种设计的核心理念是：**Python 负责业务逻辑和 LLM 交互，C++ 负责高性能计算和存储**。

## 三、核心概念：Context 与 Viking URI

### 3.1 统一的 Context 抽象

在 OpenViking 中，无论是文档、代码、用户记忆还是 Agent 技能，都被抽象为统一的  `Context`  对象：

| 属性 | 说明 | 示例 |
| --- | --- | --- |
| ** URI ** | 唯一标识符 |  `viking://resources/docs/api.md`  |
| ** Abstract (L0) ** | 一句话摘要，约 100 tokens | "API 文档描述了用户认证接口" |
| ** Overview (L1) ** | 核心信息，约 2000 tokens | 包含主要 API 列表和参数说明 |
| ** Details (L2) ** | 完整原始内容 | 完整的 API 文档 |
| ** Vector ** | 语义向量 | Dense + Sparse 混合向量 |
| ** Metadata ** | 元数据 | 类型、时间戳、关系链接等 |

### 3.2 Viking URI 命名空间

OpenViking 使用类似文件系统的 URI 来组织所有上下文：

```
viking://
├── resources/             # 项目资源
│   ├── docs/              # 文档
│   ├── repos/             # 代码仓库
│   └── web/               # 网页内容
├── user/
│   └── memories/          # 用户记忆
│       ├── preferences/   # 偏好习惯
│       ├── entities/      # 重要实体（人物、项目）
│       └── events/        # 关键事件
├── agent/
│   ├── memories/          # Agent 记忆
│   │   ├── cases/         # 成功案例
│   │   └── patterns/      # 行为模式
│   └── skills/            # Agent 技能
└── session/               # 会话上下文
```

这种设计的好处是：**开发者可以像操作文件系统一样管理上下文**，支持  `ls` 、 `glob` 、 `grep`  等熟悉的操作。

### 3.3 分层加载策略（L0/L1/L2）

这是 OpenViking 的核心创新之一。不同于传统 RAG 一次性加载全部内容，OpenViking 采用**渐进式加载**：

```
┌────────────────────────────────────────────────────────┐
│  L0 (Abstract)                                         │
│  ├── 用途：快速判断相关性                                 │
│  ├── 大小：~100 tokens                                  │
│  └── 场景：向量召回、初筛                                 │
├────────────────────────────────────────────────────────┤
│  L1 (Overview)                                         │
│  ├── 用途：理解核心内容                                   │
│  ├── 大小：~2000 tokens                                 │
│  └── 场景：重排序、内容导航                                │
├────────────────────────────────────────────────────────┤
│  L2 (Details)                                          │
│  ├── 用途：获取完整信息                                   │
│  ├── 大小：完整内容                                      │
│  └── 场景：按需加载、深度分析                              │
└────────────────────────────────────────────────────────┘
```

这种设计大幅减少了 Token 消耗，同时保证了检索质量。

## 四、存储层：双存储架构

### 4.1 内容与索引分离

OpenViking 的存储层采用**双存储架构**：

```
┌─────────────────────────────────────────────────────────┐
│                  VikingFS (URI 抽象层)                   │
│            统一的 URI 映射 / 文件操作 / 关系管理            │
└─────────────────────┬───────────────────────────────────┘
                      │
        ┌─────────────┴─────────────┐
        ▼                           ▼
┌───────────────────┐      ┌───────────────────┐
│   AGFS            │      │   VectorDB        │
│   (内容存储)       │      │   (索引存储)       │
│                   │      │                   │
│   • L0/L1/L2 文件  │      │   • URI 索引      │
│   • 多媒体资源     │       │   • Dense 向量    │
│   • 关系 JSON     │       │   • Sparse 向量   │
│                   │      │   • 标量元数据     │
└───────────────────┘      └───────────────────┘
```

**为什么要分离？**

- AGFS 存储原始内容，支持文件级操作
- VectorDB 只存索引数据，搜索性能更高
- 两者通过 URI 关联，保持数据一致性

### 4.2 VectorDB 三表模型

VectorDB 内部使用三张表来管理数据：

| 表名 | Key 格式 | 用途 |
| --- | --- | --- |
| ** C Table ** |  `label`  | 存储最新的向量和标量数据 |
| ** D Table ** |  `timestamp_label`  | 记录数据变更历史（PUT/DELETE） |
| ** T Table ** |  `expire_timestamp_label`  | 按过期时间排序，支持 TTL 清理 |

这种设计支持：

- 增量索引更新（无需全量重建）
- 崩溃恢复（通过 D Table 回放）
- TTL 自动清理（通过 T Table 加速）

### 4.3 多后端支持

OpenViking 支持多种存储后端，适应不同场景：

```
# 本地持久化模式 - 适合开发和单机部署
config = VectorDBBackendConfig(backend="local", path="./data")

# 内存模式 - 适合测试和临时场景
config = VectorDBBackendConfig(backend="volatile")

# HTTP 服务模式 - 适合分布式部署
config = VectorDBBackendConfig(backend="http", endpoint="http://...")

# 火山引擎 VikingDB - 适合云上生产环境
config = VectorDBBackendConfig(backend="volcengine", ak="...", sk="...")
```

## 五、检索层：分层递归检索

### 5.1 传统 RAG vs OpenViking

传统 RAG 系统的检索方式：

```
Query → 向量化 → 全库搜索 → Top-K 结果
```

问题在于：扁平搜索忽略了文档的层级结构，容易"只见树木，不见森林"。

OpenViking 的**分层递归检索**：

```
Query → 意图分析 → 目录级搜索 → 递归深入 → 收敛停止
```

### 5.2 HierarchicalRetriever 工作流程

```
┌─────────────────────────────────────────────────────────────┐
│ Step 1: 全局向量搜索                                          │
│         找到 Top-3 最相关的目录作为"种子"                       │
├─────────────────────────────────────────────────────────────┤
│ Step 2: 合并搜索起点                                          │
│         种子目录 + 根目录 → 初始搜索队列                        │
├─────────────────────────────────────────────────────────────┤
│ Step 3: 递归搜索                                             │
│         while 优先队列不为空:                                 │
│           ├── 取出最高分目录                                  │
│           ├── 搜索其子节点                                    │
│           ├── 分数传播: score = α×child + (1-α)×parent       │
│           ├── 叶子节点 → 加入结果集                            │
│           └── 目录节点 → 入队继续搜索                          │
├─────────────────────────────────────────────────────────────┤
│ Step 4: 收敛检测                                             │
│         Top-K 结果连续 3 轮不变 → 提前停止                      │
├─────────────────────────────────────────────────────────────┤
│ Step 5: 关系扩展                                             │
│         获取结果的关联上下文（最多 5 个）                        │
└─────────────────────────────────────────────────────────────┘
```

### 5.3 意图分析器

检索前，OpenViking 会先分析用户意图，生成多路查询计划：

```
# 输入：用户查询 + 会话上下文
query = "如何实现用户认证？"

# 输出：QueryPlan
{
    "queries": [
        {"type": "resource", "intent": "认证相关文档", "priority": 1},
        {"type": "skill", "intent": "认证实现技能", "priority": 2},
        {"type": "memory", "intent": "之前的认证讨论", "priority": 3}
    ],
    "reasoning": "用户询问认证实现，需要查找文档和相关技能"
}
```

### 5.4 混合向量搜索

OpenViking 支持 Dense + Sparse 混合搜索：

```
┌─────────────────────────────────────────────────────────────┐
│                      混合搜索策略                             │
├─────────────────────────────────────────────────────────────┤
│  Dense Vector (稠密向量)                                     │
│  └── 捕捉语义相似性，理解"意思相近"的内容                         │
│                                                             │
│  Sparse Vector (稀疏向量)                                    │
│  └── 捕捉关键词匹配，处理专有名词和术语                           │
│                                                             │
│  最终分数 = (1-α) × Dense分数 + α × Sparse分数                 │
└─────────────────────────────────────────────────────────────┘
```

这种混合策略兼顾了**语义理解**和**精确匹配**，效果优于单一向量。

## 六、解析层：智能文档处理

### 6.1 解析流水线

OpenViking 采用三阶段解析流水线：

```
┌──────────────┐     ┌──────────────┐     ┌──────────────────┐
│   Parser     │ ──▶ │ TreeBuilder  │ ──▶ │ SemanticProcessor│
│              │     │              │     │                  │
│ • 解析文档    │     │ • 移至 AGFS   │     │ • 生成 L0/L1      │
│ • 创建结构    │     │ • 入队处理     │     │ • 向量化          │
│ • 无 LLM     │     │               │     │ • 异步执行        │
└──────────────┘     └──────────────┘     └──────────────────┘
```

**设计亮点**：

- Parser 阶段不调用 LLM，纯结构解析，速度快
- 语义处理异步执行，不阻塞用户操作
- 底向上处理，子节点先于父节点

### 6.2 支持的文档类型

| 解析器 | 支持格式 | 处理策略 |
| --- | --- | --- |
| ** MarkdownParser ** |  `.md`  | 按标题层级分割，保留结构 |
| ** PDFParser ** |  `.pdf`  | 提取文本和结构，支持目录 |
| ** HTMLParser ** |  `.html`  | DOM 解析，提取正文 |
| ** CodeParser ** | 多种语言 | AST 解析，按函数/类分块 |
| ** MediaParser ** | 图片/音视频 | VLM 多模态理解 |

### 6.3 智能分割策略

以 Markdown 为例，OpenViking 采用自适应分割：

```
# 文件大小判断
if total_tokens < 4000:
    # 小文件：整体存储，不分割
    store_as_single_file()
else:
    # 大文件：按章节分割
    for section in sections:
        if section_tokens < 800:
            # 小章节：与相邻章节合并
            merge_with_adjacent()
        elif section_tokens > MAX_TOKENS:
            # 超大章节：按段落继续分割
            split_by_paragraphs()
        else:
            # 正常章节：独立存储
            store_section()
```

## 七、C++ 后端：高性能引擎

### 7.1 为什么需要 C++ 后端？

在向量检索场景中，性能至关重要：

- 向量相似度计算是 CPU 密集型操作
- 大规模数据需要高效的内存管理
- GIL（全局解释器锁）限制 Python 并发

因此，OpenViking 将核心计算下沉到 C++ 层：

```
Python 层                    C++ 层
   │                           │
   │  add_resource()           │
   ├──────────────────────────▶│  IndexEngine::add_data()
   │                           │     • 向量存储
   │  search()                 │     • 标量索引
   ├──────────────────────────▶│  IndexEngine::search()
   │                           │     • 向量召回
   │                           │     • 位图过滤
   │◀──────────────────────────│
   │     SearchResult          │
```

### 7.2 索引引擎架构

```
// 核心类结构
IndexEngine
    └── IndexManagerImpl
            ├── VectorIndexAdapter    // 向量索引
            │       └── BruteForceIndex
            │               ├── Dense Vector Storage
            │               └── Sparse Vector Support
            │
            ├── ScalarIndex           // 标量索引
            │       └── FieldBitmapGroupSet
            │               ├── Roaring Bitmap
            │               └── RangedMap
            │
            └── ManagerMeta           // 元数据管理
```

### 7.3 向量索引实现

当前实现为 **BruteForce Index**（暴力搜索），特点：

- Dense 向量 ：连续内存存储，支持 int8 量化
- Sparse 向量 ：稀疏行索引，高效存储
- 混合搜索 ：  `score = (1-α) × dense + α × sparse`

```
// 向量召回接口
std::vector<RecallResult> BruteForceIndex::recall(
    const float* query_vector,          // Dense 查询向量
    const SparseDatapoint& sparse_query, // Sparse 查询向量
    int top_k,                           // 返回数量
    const std::function<bool(uint64_t)>& filter  // 过滤函数
);
```

### 7.4 标量索引：Roaring Bitmap

标量过滤使用 **Roaring Bitmap** 实现，这是一种高效的压缩位图：

```
// 过滤 DSL 示例
{
    "op": "and",
    "conds": [
        {"op": "must", "field": "context_type", "conds": ["resource"]},
        {"op": "prefix", "field": "uri", "prefix": "viking://resources"},
        {"op": "range", "field": "score", "gte": 0.5}
    ]
}
```

支持的过滤操作：

-  `must`  /  `must_not`  ：包含/排除
-  `range`  ：范围查询
-  `prefix`  /  `contains`  /  `regex`  ：字符串匹配
-  `and`  /  `or`  ：逻辑组合

### 7.5 存储引擎

提供两种 KV 存储实现：

| 类型 | 底层实现 | 特点 | 适用场景 |
| --- | --- | --- | --- |
| ** PersistStore ** | LevelDB | 持久化、支持快照 | 生产环境 |
| ** VolatileStore ** | std::map | 内存存储、高性能 | 测试/临时 |

### 7.6 Python-C++ 桥接

通过 pybind11 实现无缝集成：

```
PYBIND11_MODULE(engine, m) {
    py::class_<IndexEngine>(m, "IndexEngine")
        .def("add_data", &IndexEngine::add_data,
             py::call_guard<py::gil_scoped_release>())  // 释放 GIL
        .def("search", &IndexEngine::search,
             py::call_guard<py::gil_scoped_release>());

    py::class_<PersistStore>(m, "PersistStore");
    py::class_<VolatileStore>(m, "VolatileStore");
}
```

**关键优化**： `py::gil_scoped_release`  在执行 C++ 代码时释放 GIL，允许 Python 多线程并发。

## 八、会话管理与记忆抽取

### 8.1 会话生命周期

```
┌─────────────────────────────────────────────────────────────┐
│                        Session                              │
│                                                             │
│  ┌─────────────┐                                            │
│  │  Messages   │  对话消息累积                                │
│  └──────┬──────┘                                            │
│         │ 超过阈值                                           │
│         ▼                                                   │
│  ┌─────────────┐                                            │
│  │ Compressor  │  压缩历史，生成摘要                           │
│  └──────┬──────┘                                            │
│         │                                                   │
│         ▼                                                   │
│  ┌─────────────────────┐                                    │
│  │  Memory Extractor   │  抽取长期记忆                        │
│  └──────┬──────────────┘                                    │
│         │                                                   │
└─────────┼───────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────┐
│  viking://user/memories/     用户记忆持久化                   │
│  viking://agent/memories/    Agent 记忆持久化                │
└─────────────────────────────────────────────────────────────┘
```

### 8.2 记忆类型

| 记忆类型 | 存储路径 | 内容示例 |
| --- | --- | --- |
| 用户偏好 |  `viking://user/memories/preferences/`  | "用户喜欢简洁的代码风格" |
| 用户实体 |  `viking://user/memories/entities/`  | "Alice 是项目经理" |
| 用户事件 |  `viking://user/memories/events/`  | "上周完成了 API 重构" |
| Agent 案例 |  `viking://agent/memories/cases/`  | "成功解决了并发问题" |
| Agent 模式 |  `viking://agent/memories/patterns/`  | "用户倾向于先看示例" |

这些记忆会自动参与后续检索，实现 **Agent 的自迭代学习**。

## 九、异步队列系统

### 9.1 为什么需要异步处理？

语义处理（L0/L1 生成、向量化）涉及 LLM 调用，耗时较长。如果同步执行，用户体验很差。

OpenViking 采用**队列驱动的异步处理**：

```
┌─────────────────────────────────────────────────────────────┐
│                    Queue System                             │
│                                                             │
│  ┌───────────────┐         ┌─────────────────────────────┐  │
│  │ SemanticQueue │   ───▶  │ SemanticProcessor           │  │
│  │               │         │ • 生成 .abstract.md (L0)     │  │
│  │ 语义处理队列    │         │ • 生成 .overview.md (L1)     │  │
│  └───────────────┘         └─────────────────────────────┘  │
│                                                             │
│  ┌───────────────┐         ┌─────────────────────────────┐  │
│  │ EmbeddingQueue│   ───▶  │ TextEmbeddingHandler        │  │
│  │               │         │ • Dense 向量化               │  │
│  │ 向量化队列      │         │ • Sparse 向量化              │  │
│  └───────────────┘         └─────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 9.2 处理流程

```
# 1. 添加资源（立即返回）
await client.add_resource("./docs/api.md")

# 2. 后台异步处理
#    - SemanticQueue: 生成 L0/L1 摘要
#    - EmbeddingQueue: 向量化

# 3. 处理完成后可检索
results = await client.search("API 认证")
```

## 十、性能优化总结

| 优化策略 | 实现方式 | 效果 |
| --- | --- | --- |
| ** 向量量化 ** | int8 量化 | 内存减少 75% |
| ** 位图压缩 ** | Roaring Bitmap | 高效集合运算 |
| ** 批量写入 ** | LevelDB WriteBatch | 减少 I/O |
| ** 混合搜索 ** | Dense + Sparse | 提升召回质量 |
| ** GIL 释放 ** | pybind11 | 支持并发查询 |
| ** 分层加载 ** | L0 → L1 → L2 | 减少 Token 消耗 |
| ** 收敛检测 ** | 提前终止 | 减少无效搜索 |
| ** 异步处理 ** | 队列系统 | 非阻塞用户操作 |

## 十一、总结与展望

OpenViking 通过以下创新设计，为 AI Agent 提供了强大的上下文管理能力：

- 文件系统范式 ：用熟悉的 URI 和目录结构组织上下文
- **分层加载 (L0/L1/L2)**：渐进式内容投递，节省 Token
- 分层递归检索 ：利用文档层级结构，提升检索精度
- 混合向量搜索 ：Dense + Sparse 兼顾语义和精确匹配
- 自动记忆抽取 ：从对话中学习，实现 Agent 自迭代
- Python + C++ 混合架构 ：兼顾开发效率和运行性能

如果你正在开发 AI Agent，并且被上下文管理问题困扰，不妨试试 OpenViking。


---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651037829&idx=1&sn=184c6258596deea65e08d76a660496b1&chksm=81201410b6579d06ea193216f1d591ed73a7a81ca3c38f0f28d42cf2191c1feeaf0d7be91e4e
