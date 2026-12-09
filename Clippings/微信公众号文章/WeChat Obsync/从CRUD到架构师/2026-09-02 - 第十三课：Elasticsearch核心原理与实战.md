---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247484035&idx=1&sn=5fae67957d1226f2da87a969ed09b369&chksm=f39a7bd4c4edf2c201ed935257ec0146c33689e6e4061f885c45a046b7435086db579719ef3d"
title: "第十三课：Elasticsearch核心原理与实战"
account: "从CRUD到架构师"
published_at: "2026-09-02 08:06:00"
saved_at: "2026-12-04 00:09:33"
sync_id: "art_4a10e784a97e410f9547f2baf7777efc"
parse_status: "ok"
---

# 第十三课：Elasticsearch核心原理与实战

架构师之路

# 第十三课：Elasticsearch核心原理与实战

发布于 2026-09-02 ｜ 预计阅读 14 分钟 ｜ 知其然，更知其所以然

**本课目标**理解ES为什么比MySQL搜索快100倍——倒排索引的底层魔法掌握ES的核心概念：索引、文档、分片、副本、Mapping学会用Kibana Dev Tools写Query DSL，覆盖全文搜索和聚合分析了解ES集群架构和分布式原理，面试高频考点

## 为什么MySQL搜不动了？

先回忆一下我们熟悉的MySQL。当你执行  `SELECT * FROM articles WHERE title LIKE '%Elasticsearch%'`  时，数据库在做什么？

一个字—— **扫全表**。因为百分号在前面，B+Tree索引完全失效，MySQL只能一行一行地读数据、一行一行地比对，就像你在一本没有目录的书里逐页翻找某个词。表里只有几千行数据时问题不大，但到了百万级、千万级，查询时间就会从毫秒变成秒级，用户体验急剧下降。

更致命的是，这种模糊搜索无法支持复杂的文本分析需求：分词、同义词、拼写纠错、相关性排序——这些都是MySQL的"盲区"。MySQL是为_精确匹配_和_结构化数据的增删改查_设计的，而全文搜索是一个完全不同的领域。

这时候就需要_Elasticsearch_上场了。ES是一个基于Lucene的分布式搜索引擎，专门为全文搜索场景而设计。它的核心思想很简单：**一次建索引，终身快查询**——在写入数据时就对文本完成分词和索引构建，查询时直接命中，不需要逐行扫描。

| 维度 | MySQL LIKE | Elasticsearch |
| --- | --- | --- |
| 核心机制 | 全表扫描（B+Tree失效） | 倒排索引直接命中 |
| 10万行查询 | ~500ms - 2s | ~5ms - 20ms |
| 分词支持 | 不支持 | 内置多种分词器 |
| 相关性打分 | 无 | TF-IDF / BM25 自动算分 |
| 同义词/纠错 | 需自己实现 | 开箱即用 |
| 分布式扩展 | 分库分表复杂 | 原生分布式，水平扩展 |

## 倒排索引：ES快100倍的秘密

倒排索引是ES的底层核心，也是面试中最常问的知识点。我们用一个简单的例子来理解。

假设你有三篇文章：

- 文档1：" 架构师 学习 Elasticsearch "
- 文档2：" Java架构师 必须掌握的搜索引擎"
- 文档3：" Elasticsearch 是 搜索引擎 的首选"

传统"正排索引"是从文档ID找到内容，而"倒排索引"是把这个过程反过来：**从词找到包含它的文档列表**。

```javascript
分词 → 建立倒排列表（Posting List）
  词条(Term)       →  文档ID列表(Posting List)
  ─────────────────────────────────────────
  "架构师"         →  [文档1, 文档2]
  "Elasticsearch"  →  [文档1, 文档3]
  "搜索引擎"       →  [文档2, 文档3]
  "Java"           →  [文档2]
  "学习"           →  [文档1]
  "掌握"           →  [文档2]
  "首选"           →  [文档3]
  当你搜索"Elasticsearch 搜索引擎":
  ① 取出 "Elasticsearch" 的Posting List → [1, 3]
  ② 取出 "搜索引擎" 的Posting List    → [2, 3]
  ③ 求交集 → [3]（两词都出现）
  ④ 对文档3计算相关性得分，返回结果
```

这对比MySQL的B+Tree有什么不同？B+Tree索引适合_精确查找_（"="）和_范围查找_（">", "BETWEEN"），它的查找路径是从根节点到叶子节点。但模糊搜索时，因为你不知道要找的内容在哪个"键"下，B+Tree完全帮不上忙，只能回退到全表扫描。

而倒排索引**天生就是为搜索设计的**：无论搜哪个词，直接跳转到对应词条的Posting List，时间复杂度接近O(1)，再取交集即可。这就是"快100倍"的根本原因。

小提示**倒排索引的两个核心结构：**1. **Term Dictionary**：所有词条的排序字典，支持二分查找。2. **Posting List**：每个词条对应的文档ID列表，通常使用_FOR（Frame of Reference）压缩_和_Roaring Bitmap_来节省内存。

## ES核心概念速通

理解ES的核心概念，可以用一个_酒店预订系统_来类比，非常直观：

| ES概念 | 类比酒店预订 | 通俗理解 |
| --- | --- | --- |
| ** Index（索引） ** | 一家酒店 | 一组相似文档的集合，类似MySQL的一个Database |
| ** Type ** | 酒店的房间类型（已废弃） | ES 7.x开始已废弃，一个Index下只允许一个Type |
| ** Document（文档） ** | 一个具体的客房 | ES中的最小数据单元，JSON格式，类似MySQL的一行数据 |
| ** Field（字段） ** | 客房的属性 | 文档中的键值对，如 "title": "Elasticsearch入门" |
| ** Mapping ** | 酒店的设计图纸 | 定义文档的字段类型和索引规则（类似MySQL的Schema） |
| ** Shard（分片） ** | 酒店的楼层 | 索引被水平拆分为多个分片，分布在不同的服务器上 |
| ** Replica（副本） ** | 每个楼层的备份 | 每个分片的冗余备份，提供故障转移和查询吞吐量 |

### Mapping：定义你的数据结构

创建Index时需要指定Mapping，告诉ES每个字段是什么类型、是否需要分词、是否需要建立索引：

```javascript
PUT /hotels
{
  "mappings": {
    "properties": {
      "name":      { "type": "text",    "analyzer": "ik_max_word" },  // 需要全文搜索
      "city":      { "type": "keyword" },                         // 精确匹配，不分词
      "price":     { "type": "integer" },                         // 数值类型
      "rating":    { "type": "float" },                           // 支持聚合统计
      "create_at": { "type": "date",    "format": "yyyy-MM-dd" }  // 日期类型
    }
  }
}
```

**关键区分：text vs keyword** `text`  类型会被分词，用于全文搜索（如文章标题）。 `keyword`  类型不会被分词，用于精确匹配和聚合（如城市名、标签、ID）。这就像"北京市海淀区"：text会拆成["北京","海淀","区"]，keyword则保持原样。

### 分片与副本：分布式的基础

一个索引的数据量可能非常巨大（TB级别），超出了单台服务器的存储和处理能力。ES的做法是：**把索引拆成多个分片（Primary Shard），每个分片可以放在不同的节点上，再为每个分片创建副本（Replica Shard）**。

- Primary Shard ：数据的"原件"，负责处理写入请求。分片数量在创建索引时确定， 之后不可修改 。
- Replica Shard ：主分片的完整副本，负责处理读取请求和故障转移。数量可以动态调整。

举个例子：3个Primary Shard + 1个Replica（每个主分片有1个副本）= 总共6个Shard分布在集群中。如果一个节点挂掉，只要该节点上的Primary Shard在其他节点上还有Replica，数据就不会丢失。

## Query DSL实战

ES使用JSON格式的查询语言——_Query DSL_，分为两大类：**全文搜索**（对text字段分词后搜索）和**精确匹配**（对keyword/数值/日期等精确比对）。

### 全文搜索四件套

```swift
// 1. match查询 — 最常用的全文搜索，会对搜索词分词
GET /articles/_search
{
  "query": {
    "match": { "title": "Elasticsearch核心原理" }
  }
}
// 2. match_phrase — 短语匹配，保持词的顺序和位置
GET /articles/_search
{
  "query": {
    "match_phrase": { "content": "分布式搜索" }
  }
}
// 3. multi_match — 同时搜索多个字段
GET /articles/_search
{
  "query": {
    "multi_match": {
      "query": "Elasticsearch",
      "fields": ["title", "content"]
    }
  }
}
// 4. bool复合查询 — 组合多个查询条件
GET /articles/_search
{
  "query": {
    "bool": {
      "must": [     // 必须匹配（相当于AND，影响评分）
        { "match": { "title": "Elasticsearch" } }
      ],
      "filter": [   // 必须匹配（不影响评分，性能更好）
        { "range": { "publish_date": { "gte": "2025-01-01" } } }
      ],
      "should": [   // 或匹配（相当于OR），匹配越多得分越高
        { "match": { "tags": "架构师" } }
      ],
      "must_not": [ // 必须不匹配（相当于NOT，也不影响评分）
        { "match": { "status": "deleted" } }
      ]
    }
  }
}
```

### 聚合分析：搜索之外的另一把利器

ES不仅能搜，还能做_聚合分析_（Aggregation），实现分组统计、求平均值、柱状图等数据分析功能：

```swift
GET /orders/_search
{
  "size": 0,  // 不需要返回具体文档，只要聚合结果
  "aggs": {
    "by_city": {   // 按城市分组统计订单数
      "terms": { "field": "city" }
    },
    "avg_price": {  // 计算平均价格
      "avg": { "field": "price" }
    },
    "price_histogram": {  // 价格区间分布柱状图
      "histogram": {
        "field": "price",
        "interval": 100
      }
    }
  }
}
```

## ES集群架构

生产中ES必须部署为集群模式，单节点在故障时会丢失全部数据。理解集群的写入和读取流程，是面试中的高频考点，也是排查线上问题的基本功。

```css
ES集群架构（3节点，3 Primary Shard + 1 Replica）
  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
  │   Node 1     │  │   Node 2     │  │   Node 3     │
  │  (Master)    │  │  (Data)      │  │  (Data)      │
  │              │  │              │  │              │
  │  [P0] [R1]   │  │  [P1] [R2]   │  │  [P2] [R0]   │
  └──────────────┘  └──────────────┘  └──────────────┘
        ↑                  ↑                  ↑
        └──────────────────┼──────────────────┘
                   协同节点（任意节点都可接收请求）
  写入流程（协调节点→主分片→副本分片→响应客户端）:
  1. 客户端发送写入请求到任意节点（协调节点）
  2. 协调节点通过 routing 计算出目标主分片：shard_num = hash(doc_id) % num_primary_shards
  3. 主分片先写入数据并更新 translog（保证不丢数据）
  4. 主分片将写入请求并行转发给所有副本分片
  5. 所有分片确认写入成功后，协调节点才返回成功给客户端
  读取流程:
  1. 协调节点收到查询请求
  2. 请求分发到相关的所有分片（主分片或副本分片，优先本地分片以减少网络开销）
  3. 各分片返回 Top N 结果
  4. 协调节点合并排序，返回最终结果
```

### 节点角色

- Master节点 ：负责集群管理——创建/删除索引、分配分片、节点加入/离开。不处理数据写入和查询。小集群可以和Data节点混合部署。
- Data节点 ：负责数据存储和查询处理，是集群的资源消耗大户。
- 协调节点 ：每个节点默认都是协调节点。接收客户端请求，路由到对应的Shard，合并结果并返回。可以在大集群中设置专门的协调节点来分担负载。

## 面试高频考点

以下几个问题是ES面试中的"定番"，理解了它们的底层原理，面试官一定对你刮目相看。

### ES为什么是近实时搜索（Near Real-Time）？

ES写入的数据不是立刻就能搜到的，这个过程叫"近实时"（默认1秒）。原因在于：数据写入后先在内存中的_in-memory buffer_，然后被写入为一个不可更改的_Segment文件_——只有Segment被写入磁盘并打开后，才能被搜索到。

默认情况下，ES每1秒执行一次**Refresh**操作，将buffer中的文档打包成Segment并打开供查询。所以写入后最多等1秒就能搜到。如果接受更长的延迟，可以把 refresh_interval 调大来提高写入吞吐量。

另外，ES还有**Translog**（事务日志）机制来保证数据不丢：每次写入都先写Translog，即使服务器断电，重启后可以从Translog恢复数据。

同时，多个小Segment会不断做**Segment合并（Merge）**，减少文件句柄占用和搜索时的分片数，提升查询性能。

### 深度分页问题：from + size 的陷阱

ES的普通分页使用  `from`  和  `size` ，看起来很简单，但有一个巨大的坑：

假设你要获取第1000页（from=10000, size=10），ES的做法是：**从每个分片返回前10010条数据，协调节点汇总后排序，再取最后10条**。每个分片都要传输和处理成千上万条数据，分页越深，资源消耗越大。ES默认限制 from+size 不超过10000。

| 方案 | 原理 | 适用场景 |
| --- | --- | --- |
| from + size | 每个分片取全部，协调节点合并 | 浅分页（前几百页） |
| Scroll | 生成快照，用游标遍历 | 全量导出、大量数据遍历 |
| search_after | 用上一页最后一条的排序值定位 | 实时数据的深度分页 |

推荐方案是  `search_after` ：用上一页最后一条的结果值作为"锚点"来定位下一页，避免了每次都要从头算起的问题。

### Master选举过程

ES的Master选举使用_Bully算法变体_。当一个节点发现Master失联后，会发起选举。所有候选Master节点（master: true）互相投票，最终**节点ID最小的那个候选节点当选新Master**。

这里有个容易踩的坑：**脑裂（Split-Brain）**。当集群因为网络问题被分割成两部分时，两边都可能选出各自的Master，导致数据不一致。解决方法：设置  `discovery.zen.minimum_master_nodes = (候选Master数/2 + 1)` ，确保选举必须有超过半数节点的同意。

**本课关键词**Elasticsearch · 倒排索引 · Posting List · Term Dictionary · Query DSL · Bool Query · Shard & Replica · Near Real-Time · Segment Merge · Translog · search_after · 脑裂

**关注公众号后扫码添加微信备注入群**

### 架构师之路

从面试出发，深入源码，走向架构。每周更新，不见不散。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247484035&idx=1&sn=5fae67957d1226f2da87a969ed09b369&chksm=f39a7bd4c4edf2c201ed935257ec0146c33689e6e4061f885c45a046b7435086db579719ef3d
