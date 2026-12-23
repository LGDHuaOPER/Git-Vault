---
source_url: "https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484781&idx=1&sn=7f36051c8a32fac6099ebf608777aa82&chksm=fa59b11fcd2e3809006cb60e60866ff3c7638dd70a769bd3628fbd1743d4b94adb19ee123847"
title: "Transformer与大语言模型：第18章 向量数据库"
account: "怒江小屋"
published_at: "2026-10-17 21:13:42"
saved_at: "2026-12-13 13:13:39"
sync_id: "art_c5a698cf9f1a4bec93cc9328eabcc184"
parse_status: "ok"
---

# Transformer与大语言模型：第18章 向量数据库

# 第18章 向量数据库

> **本章目标：**
> 理解向量数据库的工作原理，以及 HNSW、IVF、PQ 等索引算法。

## 本章目录

- 18.1 为什么需要向量数据库？
- 18.2 相似度度量
- 18.3 HNSW（Hierarchical Navigable Small World）
- 18.4 IVF（Inverted File Index）
- 18.5 PQ（Product Quantization）
- 18.6 主流向量数据库对比
- 18.7 FAISS 使用示例
- 18.8 Chroma 使用示例
- 18.9 混合搜索（Hybrid Search）
- 本章总结
- 本章思考题
- 下一章预告

## 18.1 为什么需要向量数据库？

假设你有 100 万篇文章，每篇文章都有一个 768 维的 Embedding 向量。

用户输入一个 query，你需要找到最相似的 10 篇文章。

**暴力搜索**：

```
计算 query 与 100万个向量的余弦相似度
时间复杂度：O(N × d) = O(100万 × 768) ≈ 7.68亿次乘法
```

太慢了！

向量数据库的作用：

> **用近似最近邻（ANN）算法，在牺牲少量精度的情况下，大幅提升检索速度。**

## 18.2 相似度度量

| 度量方式 | 公式 | 适用场景 |
| --- | --- | --- |
| 余弦相似度 | ![](附件资源/Transformer与大语言模型：第18章%20向量数据库/img_1.png) | 文本语义相似度 |
| 欧氏距离 | ![](附件资源/Transformer与大语言模型：第18章%20向量数据库/img_2.png) | 图像特征 |
| 内积 | ![](附件资源/Transformer与大语言模型：第18章%20向量数据库/img_3.png) | 归一化后等价于余弦 |

对于 Embedding Model 的输出（L2 归一化后），余弦相似度 = 内积。

## 18.3 HNSW（Hierarchical Navigable Small World）

HNSW 是目前最流行的 ANN 算法，被 Chroma、Milvus 等广泛使用。

### 18.3.1 核心思想

HNSW 构建一个多层图结构：

![](附件资源/Transformer与大语言模型：第18章%20向量数据库/img_4.png)

搜索从**最顶层（第 2 层，入口）** 进入，利用稀疏的长程连接快速跳到目标附近；然后**逐层向下降落**，每一层的图越来越密；最终在**第 0 层（出口）** 用密集的短程连接做精确搜索，找到最近邻。

> 注：层数（这里画了 3 层）只是示意，实际 HNSW 的层数由构建时随机决定（每个节点的最高层数按指数分布采样）。其中 **第 0 层（Layer 0）是官方约定的最底层，包含全部节点**；层号越大越往上、图越稀疏。

**一个好用的类比：多粒度导航**

HNSW 的分层，本质上很像对同一批数据建立**不同粗细粒度的导航图**——就像看地图时从世界地图逐级放大到城市街区：

![](附件资源/Transformer与大语言模型：第18章%20向量数据库/img_5.png)

对应到 HNSW：

| 层 | 粒度 | 地图类比 |
| --- | --- | --- |
| 顶层（最稀疏） | 最粗粒度：极少节点 + 超长程跳跃 | 世界地图（只标大洲/大城市） |
| 上中层 | 粗粒度 | 国家地图（标主要城市） |
| 中间层 | 中粒度 | 省级地图（标城市和主干道） |
| 第 0 层（最密集，含全部点） | 最细粒度：全部节点 + 短程连接 | 城市地图（每条街道都有） |

搜索就是**从粗到细逐级放大**：先在"世界地图"上快速跳到目标国家/城市附近，再逐级切到"国家地图""省级地图"缩小范围，最后在"城市地图"上精确定位。层数越多，放大过程就分得越细。

但要注意 HNSW 和传统"多级索引"（如 B+ 树、分层聚类）有一个本质区别：

- 传统分层索引 ：上层是下层的 摘要/聚合 ，一个上层节点"代表"下面一堆点（父子隶属关系）。
- HNSW ：上层的点 本身就是下层点的抽样子集 。节点 A 出现在第 2 层，意味着 A 也存在于第 1 层和第 0 层，只是它在高层额外拥有长程连接。层与层之间靠"同一个点的副本"连接（就是上图  `A2 → A1 → A0`  那条降落线），不是父子摘要关系。

![](附件资源/Transformer与大语言模型：第18章%20向量数据库/img_6.png)

### 18.3.2 搜索过程

![](附件资源/Transformer与大语言模型：第18章%20向量数据库/img_7.png)

### 18.3.3 HNSW 的参数

| 参数 | 说明 | 默认值 |
| --- | --- | --- |
| M | 每个节点的最大连接数 | 16 |
| ef_construction | 构建时的搜索宽度 | 200 |
| ef_search | 搜索时的候选集大小 | 50 |

M 越大，精度越高，但内存和构建时间也越大。

## 18.4 IVF（Inverted File Index）

IVF 是另一种常用的 ANN 算法：

### 18.4.1 核心思想

- 训练阶段 ：用 K-Means 把所有向量聚成  `nlist`  个簇
- 索引阶段 ：每个向量存入最近的簇
- 搜索阶段 ：只在最近的  `nprobe`  个簇中搜索

![](附件资源/Transformer与大语言模型：第18章%20向量数据库/img_8.png)

| 参数 | 说明 | 权衡 |
| --- | --- | --- |
| nlist | 簇的数量 | 大→精度高，慢 |
| nprobe | 搜索的簇数 | 大→精度高，慢 |

## 18.5 PQ（Product Quantization）

PQ 用于压缩向量，减少内存占用：

### 18.5.1 核心思想

把 768 维向量分成 8 段，每段 96 维，对每段独立量化：

![](附件资源/Transformer与大语言模型：第18章%20向量数据库/img_9.png)

| 方案 | 内存 | 精度 |
| --- | --- | --- |
| 原始 float32 | 3072 bytes | 100% |
| float16 | 1536 bytes | ~100% |
| PQ (8段) | 8 bytes | ~90% |

## 18.6 主流向量数据库对比

| 数据库 | 特点 | 适用场景 |
| --- | --- | --- |
| FAISS | Facebook 开源，纯内存，速度最快 | 研究、小规模 |
| Chroma | 轻量，易用，本地部署 | 开发、原型 |
| Milvus | 分布式，生产级 | 大规模生产 |
| Qdrant | Rust 实现，高性能 | 生产 |
| Weaviate | 支持混合搜索 | 生产 |
| Pinecone | 云服务，全托管 | 快速上线 |

## 18.7 FAISS 使用示例

```python
import faiss
import numpy as np
# 创建索引
d = 768  # 向量维度
n = 100000  # 向量数量
# 生成随机向量（实际使用时替换为真实 Embedding）
vectors = np.random.random((n, d)).astype('float32')
faiss.normalize_L2(vectors)  # L2 归一化
# 创建 HNSW 索引
index = faiss.IndexHNSWFlat(d, 32)  # M=32
index.add(vectors)
# 搜索
query = np.random.random((1, d)).astype('float32')
faiss.normalize_L2(query)
k = 10  # 返回最近的 10 个
distances, indices = index.search(query, k)
print("最近邻索引:", indices[0])
print("相似度:", distances[0])
```

## 18.8 Chroma 使用示例

```python
import chromadb
from chromadb.utils import embedding_functions
# 创建客户端
client = chromadb.Client()
# 使用 BGE 作为 Embedding 函数
ef = embedding_functions.SentenceTransformerEmbeddingFunction(
    model_name="BAAI/bge-base-zh-v1.5"
)
# 创建集合
collection = client.create_collection(
    name="my_docs",
    embedding_function=ef
)
# 添加文档
collection.add(
    documents=[
        "苹果是一种水果",
        "香蕉也是水果",
        "苹果公司发布了新产品",
        "深度学习是人工智能的一个分支"
    ],
    ids=["doc1", "doc2", "doc3", "doc4"]
)
# 查询
results = collection.query(
    query_texts=["什么是水果？"],
    n_results=2
)
print(results['documents'])
# [['苹果是一种水果', '香蕉也是水果']]
```

## 18.9 混合搜索（Hybrid Search）

只用向量搜索有时不够，现代系统通常结合关键词搜索：

![](附件资源/Transformer与大语言模型：第18章%20向量数据库/img_10.png)

| 搜索方式 | 优点 | 缺点 |
| --- | --- | --- |
| 向量搜索 | 语义理解，同义词 | 精确词匹配差 |
| 关键词搜索 | 精确匹配 | 不理解语义 |
| 混合搜索 | 两者兼顾 | 实现复杂 |

## 本章总结

![](附件资源/Transformer与大语言模型：第18章%20向量数据库/img_11.png)

## 本章思考题

- 为什么 ANN（近似最近邻）比精确最近邻更实用？
- HNSW 的多层结构为什么能加速搜索？
- PQ 压缩会损失精度，在什么场景下可以接受这种损失？
- 混合搜索中，如何平衡向量搜索和关键词搜索的权重？

## 下一章预告

下一章我们讲 **RAG（Retrieval-Augmented Generation）**。

这是目前最实用的 LLM 应用架构，把向量数据库和 LLM 结合起来。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484781&idx=1&sn=7f36051c8a32fac6099ebf608777aa82&chksm=fa59b11fcd2e3809006cb60e60866ff3c7638dd70a769bd3628fbd1743d4b94adb19ee123847
