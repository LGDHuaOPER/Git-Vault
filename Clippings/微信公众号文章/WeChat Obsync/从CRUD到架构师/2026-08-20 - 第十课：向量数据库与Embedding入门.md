---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247483990&idx=1&sn=d9dc0bdd9f3a50ea9fb7de6eed489193&chksm=f2be66b5b0d99d7546b4df988bc83e52f67ab293a20aef5d34031f5c253394f1922f3bcdd0c0"
title: "第十课：向量数据库与Embedding入门"
account: "从CRUD到架构师"
published_at: "2026-08-20 08:06:00"
saved_at: "2026-12-03 22:03:08"
sync_id: "art_77a1503a116a4626a237d5693dac4a44"
parse_status: "ok"
---

# 第十课：向量数据库与Embedding入门

AI零基础

# 第十课：向量数据库与Embedding入门

2026-08-20

**本节课你将学会：**

✅ 理解Embedding是什么，以及如何生成文本向量

✅ 掌握向量数据库的核心概念与工作原理

✅ 了解Milvus、Pinecone、Chroma等主流向量数据库的实际用法

✅ 实践RAG（检索增强生成）+ 向量数据库的完整流程

## 一、Embedding入门：从文字到数字的魔法

### 1.1 为什么文字要变成数字？

在计算机的世界里，一切都是数字。图片是像素值的矩阵，声音是采样点的序列，但文字呢？文字是人类智慧的结晶，包含丰富的语义、情感和上下文信息。要让机器真正"理解"文字，我们就需要把文字转换成一串数字 — 这就是**Embedding（嵌入/向量化）**的本质。

举个例子：假设有两个句子——"我喜欢吃苹果"和"我喜欢吃水果"。人类一眼就能看出这两句话含义相近，但计算机不行。如果我们把每个词变成一个向量（一串数字），那么"苹果"的向量和"水果"的向量在数学空间中的距离就会很近，而"苹果"和"汽车"的向量距离就会很远。这就是Embedding的核心思想：**用向量在数学空间中的位置来表达语义。**

### 1.2 一个通俗的比喻：地图上的坐标点

想象你有一张巨大的语义地图，每个词或句子都是地图上的一个坐标点。含义相近的词（如"快乐"和"高兴"）位置相邻，含义相反的词（如"快乐"和"悲伤"）位置相对，无关的词（如"快乐"和"冰箱"）则相距甚远。

在这个地图上：

- "国王"和"皇后"距离很近（都是皇室成员）
- "国王"和"男人"距离也很近（都是男性）
- 奇妙的是，「国王」-「男人」+「女人」的结果向量，恰好指向「皇后」的位置
- 这就是Embedding的神奇之处：它把语义关系编码成了 向量空间的几何关系

类比理解：就像我们用经纬度（两个数字）可以定位地球上的任何位置一样，Embedding用几百到几千个数字来定位一个词或句子在"语义空间"中的位置。维度越多，表达的语义信息就越丰富。

### 1.3 Embedding的维度是什么意思？

常见的Embedding维度有：

- 384维 ：轻量级模型（如 all-MiniLM-L6-v2），速度快，适合资源受限场景
- 768维 ：BERT-base 的标准维度（如 text2vec-base-chinese）
- 1024维 ：较大模型（如 BGE-large-zh），效果更好
- 1536维 ：OpenAI text-embedding-ada-002 的维度
- 4096维 ：超大规模 Embedding 模型

这就像用多少种颜色来调一幅画。只有红绿蓝（3维）能表达的颜色有限，而有几千种颜色（高维）就能表达出极其丰富的画面。同理，维度越高，向量能承载的语义信息就越多，但计算成本也越高。在实际应用中，**768维是一个很好的平衡点**。

### 1.4 语义相似度 = 向量距离

这是Embedding最核心的应用原理：两个文本的语义相似度，可以用它们对应向量之间的距离来衡量。

向量A和向量B距离近 → 两个文本含义相近
向量A和向量B距离远 → 两个文本含义不相关

这句话是所有向量搜索、语义检索、RAG系统的理论基础。无论是Google搜索、ChatGPT的知识库检索，还是推荐系统中的"猜你喜欢"，底层都依赖于这个简单的原理。

常见的距离度量方式有：

- 余弦相似度 ：计算两个向量夹角的余弦值，只关心方向不关心长度，最常用
- 欧氏距离 ：计算几何空间中两点的直线距离，关心方向和长度
- 点积 ：两个向量对应维度相乘后求和，适合归一化后的向量
- 曼哈顿距离 ：沿坐标轴方向的距离和，计算效率高
- 汉明距离 ：两个二进制向量不同位数的计数，适合二值化场景

### 1.5 如何生成Embedding？

使用Python生成文本Embedding非常简单。下面是一个使用HuggingFace模型的例子：

```python
from sentence_transformers import SentenceTransformer
# 加载中文Embedding模型
model = SentenceTransformer('BAAI/bge-large-zh-v1.5')
# 要处理的中文文本
texts = [
    "向量数据库是专门存储和检索高维向量的数据库系统。",
    "我喜欢在周末去公园散步，感受大自然的美好。",
    "Milvus是一个开源的向量数据库，支持高性能向量相似度搜索。",
    "今天天气真好，阳光明媚。"
]
# 生成Embedding向量
embeddings = model.encode(texts)
# 查看向量的形状
print(f"共生成 {len(embeddings)} 个向量")
print(f"每个向量维度：{len(embeddings[0])}")
print(f"向量1前10个值：{embeddings[0][:10]}")
```

运行结果会显示：每个文本被转换成了一个1024维的浮点数向量。第1句和第3句（都关于向量数据库）的余弦相似度会很高，而第2句（关于散步）和第1句的相似度就会很低。这就是语义相似度的量化表达。

## 二、向量相似度搜索：从原理到实践

### 2.1 余弦相似度 — 最主流的度量方式

余弦相似度是向量检索中最常用的相似度度量方式。它的核心思想是：**两个向量的夹角越小，它们越相似。**无论向量有多长，只要它们指向同一个方向，相似度就高。

余弦相似度公式：

cos(θ) = (A · B) / (||A|| × ||B||)

其中：
A · B = Σ(A[i] × B[i]) —— 点积
||A|| = √(Σ A[i]²) —— A的模长（L2范数）
||B|| = √(Σ B[i]²) —— B的模长（L2范数）

余弦相似度的取值范围是[-1, 1]：

- 1 ：两个向量方向完全一致（最相似）
- 0 ：两个向量正交（不相关）
- -1 ：两个向量方向完全相反（最不相似）

在实际的Embedding模型中，由于向量通常是非负的，相似度一般在[0, 1]之间。

### 2.2 欧氏距离 — 最直观的度量方式

欧氏距离就是我们日常生活中所说的"直线距离"。在三维空间中，两点之间的距离公式扩展为n维，就是欧氏距离。

欧氏距离公式：

d(A, B) = √(Σ (A[i] - B[i])²)

欧氏距离越小，表示向量越相似。它同时考虑了方向差异和长度差异。需要注意的是，**在使用欧氏距离时通常需要对向量做归一化处理**，否则长向量天然地就会距离更远。

### 2.3 点积（Dot Product）

点积是最简单的相似度计算：直接将两个向量的对应维度相乘后求和。

点积公式：

A · B = Σ A[i] × B[i]

点积的优点是计算量最小，速度最快。如果向量已经做了L2归一化（每个向量的模长为1），那么点积等价于余弦相似度。所以在实际生产中，**先归一化向量，再用点积计算相似度，是一个常见的高效做法**。

### 2.4 三种度量方式对比

| 度量方式 | 含义 | 是否受向量长度影响 | 计算速度 | 最适用场景 |
| --- | --- | --- | --- | --- |
| 余弦相似度 | 方向相似度 | 否 | 中等 | 文本语义相似度 |
| 欧氏距离 | 几何距离 | 是 | 中等 | 图像特征匹配 |
| 点积 | 投影大小 | 是 | 最快 | 归一化向量检索 |

### 2.5 Python代码实战：批量计算相似度

下面演示如何用Python计算两个文本之间的向量相似度：

```python
import numpy as np
from sentence_transformers import SentenceTransformer
# 加载模型
model = SentenceTransformer('BAAI/bge-large-zh-v1.5')
# 准备测试文本
query = "向量数据库如何加速AI应用？"
candidates = [
    "向量数据库通过近似最近邻搜索(ANN)算法大幅提升检索效率",
    "今天的午餐很好吃，我吃了一大碗面条",
    "Milvus使用HNSW和IVF_FLAT等索引来加速向量检索",
    "周末去爬山是个不错的选择",
    "Pinecone提供了全托管的向量搜索服务"
]
# 生成query和candidates的Embedding
query_emb = model.encode([query])[0]
cand_embs = model.encode(candidates)
# 计算余弦相似度
def cosine_similarity(a, b):
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))
# 计算欧氏距离
def euclidean_distance(a, b):
    return np.linalg.norm(a - b)
# 对每个候选计算相似度
print("文本\t\t余弦相似度\t欧氏距离")
print("-" * 60)
for text, emb in zip(candidates, cand_embs):
    cos_sim = cosine_similarity(query_emb, emb)
    euc_dist = euclidean_distance(query_emb, emb)
    short_text = text[:20] + "..." if len(text) > 20 else text
    print(f"{short_text}\t{cos_sim:.4f}\t\t{euc_dist:.4f}")
```

运行结果一目了然：与"向量数据库"相关的候选文本（第1、3、5条）余弦相似度显著高于无关文本（第2、4条），这直观地验证了**语义相似度 = 向量距离**的核心原理。

## 三、主流向量数据库横向对比

向量数据库是AI时代最重要的一类新型基础设施。与传统的SQL数据库不同，向量数据库专门为高维向量的存储和相似度搜索而设计。下面我们详细对比当前最主流的5款向量数据库。

### 3.1 Milvus — 开源界的王者

**Milvus**由Zilliz公司开发，是目前GitHub上Star数最多的开源向量数据库（超过30K stars）。它的特点包括：

- 支持多种索引类型：IVF_FLAT、IVF_SQ8、IVF_PQ、HNSW、ANNOY、DISKANN等
- 支持多种相似度度量：L2、IP（内积）、COSINE、JACCARD、HAMMING等
- 云原生架构：计算存储分离，支持弹性伸缩
- 多语言SDK：Python、Java、Go、Node.js、C#等
- 完善的生态：Attu可视化工具、Milvus Lite轻量版、Zilliz Cloud云服务

适用场景：中大型企业的自建AI检索系统、需要高性能和高可用的生产环境。

### 3.2 Pinecone — SaaS向量数据库领导者

**Pinecone**是一款全托管的向量数据库服务，用户无需关心底层基础设施。核心特点：

- 零运维：无需部署服务器，注册即可使用
- 自动扩缩容：根据数据量和查询负载自动调整
- 高性能：底层使用C++实现，查询延迟在毫秒级
- 内置元数据过滤：可以在向量搜索基础上增加标量过滤条件
- 免费额度：提供一定量的免费存储和查询

适用场景：中小团队、快速原型开发、不想运维基础设施的场景。

### 3.3 Chroma — 轻量级AI原生向量数据库

**Chroma**专为LLM应用设计，以"开发者体验"为核心：

- 超轻量级：pip安装即可使用，内置Embedding模型
- API简洁：Python风格的操作接口，学习成本极低
- 内置元数据和文档：可以直接存储原始文本和元数据
- 多种后端：支持DuckDB（默认）和ClickHouse
- LangChain/LlamaIndex原生集成

适用场景：个人项目、Jupyter Notebook实验、小型RAG应用。

### 3.4 Weaviate — AI原生向量搜索引擎

**Weaviate**是一个开源的向量搜索引擎，提供了丰富的AI集成：

- 内置向量化模块：可以直接调用OpenAI、Cohere等Embedding API
- GraphQL接口：使用GraphQL进行查询
- 混合搜索：同时支持向量搜索和关键词搜索（Hybrid Search）
- 多租户和RBAC：适合SaaS场景
- 模块化设计：通过插件扩展功能

适用场景：需要向量搜索+关键词搜索的中大型项目。

### 3.5 Qdrant — 高性能Rust向量数据库

**Qdrant**用Rust语言编写，以高性能和内存效率著称：

- 极致性能：Rust语言实现，内存占用低，查询速度快
- 丰富的过滤：支持复杂的payload过滤条件
- 量化支持：支持Scalar/Product/Binary量化以降低内存使用
- 分布式支持：内置集群模式
- Quantization-aware索引：在压缩状态下仍可高效查询

适用场景：对性能和内存效率有极致要求的场景。

### 3.6 五大向量数据库横向对比表

| 特性 | Milvus | Pinecone | Chroma | Weaviate | Qdrant |
| --- | --- | --- | --- | --- | --- |
| 开源 | ✅ 是 | ❌ 否 | ✅ 是 | ✅ 是 | ✅ 是 |
| 部署方式 | Docker/K8s/云 | SaaS全托管 | pip/Docker | Docker/K8s/云 | Docker/K8s/云 |
| 核心语言 | C++/Go | C++ | Python/Rust | Go | Rust |
| 索引类型 | 10+种 | 自动优化 | HNSW | HNSW/Flat | HNSW/量化 |
| 元数据过滤 | ✅ 丰富 | ✅ 丰富 | ✅ 基础 | ✅ 丰富 | ✅ 丰富 |
| 混合搜索 | ✅ | ❌ | ❌ | ✅ Hybrd | ❌ |
| 免费方案 | 完全免费 | 有限免费 | 完全免费 | 完全免费 | 完全免费 |
| 价格 | 免费 | $0.096/unit起 | 免费 | 免费 | 免费 |
| 适用场景 | 大型企业 | 中小团队 | 个人/小项目 | 中型企业 | 性能敏感型 |
| GitHub Stars | 30K+ | N/A | 15K+ | 12K+ | 20K+ |
| 社区活跃度 | ⭐️⭐️⭐️⭐️⭐️ | ⭐️⭐️⭐️ | ⭐️⭐️⭐️⭐️ | ⭐️⭐️⭐️⭐️ | ⭐️⭐️⭐️⭐️ |

### 3.7 如何选择适合你的向量数据库？

选择向量数据库时，可以从以下几个维度考虑：

- 数据规模 ：百万级以下用Chroma就够了，千万级以上考虑Milvus或Qdrant
- 运维能力 ：不想运维选Pinecone，有运维团队选Milvus
- 预算限制 ：零预算选开源的Milvus/Chroma/Qdrant，有预算可考虑Pinecone
- 开发效率 ：快速原型用Chroma，生产环境用Milvus或Qdrant
- 特殊需求 ：需要混合搜索选Weaviate，需要极致性能选Qdrant

对于大多数个人开发者和中小型项目，推荐的技术路线是：**先用Chroma快速验证想法，确认方案可行后迁移到Milvus或Qdrant做生产部署。**

## 四、Milvus实战：从零搭建向量检索系统

### 4.1 环境准备：Docker部署Milvus

Milvus Standalone是最简单的部署方式，适合开发和测试环境。首先确保已安装Docker和Docker Compose。

```bash
# 下载Milvus的docker-compose配置文件
wget https://github.com/milvus-io/milvus/releases/download/v2.3.9/milvus-standalone-docker-compose.yml
# 重命名为标准文件名
mv milvus-standalone-docker-compose.yml docker-compose.yml
# 启动Milvus服务
docker-compose up -d
# 验证服务是否正常运行
docker-compose ps
# 应该看到 milvus-standalone、minio、etcd 三个服务都是 Up 状态
```

部署架构说明：Milvus Standalone包含三个容器：

- milvus-standalone ：Milvus主服务，默认端口19530
- minio ：对象存储，用于持久化向量数据和索引
- etcd ：分布式键值存储，用于存储元数据

### 4.2 安装Python SDK

```nginx
# 安装PyMilvus SDK
pip install pymilvus
# 验证安装
python -c "from pymilvus import connections; print('PyMilvus 安装成功')"
```

### 4.3 创建Collection并插入向量数据

在Milvus中，Collection类似于传统数据库中的"表"，是存储向量数据的容器。Field Schema定义了每个字段的名称、类型和维度。

```python
from pymilvus import (
    connections, Collection, CollectionSchema,
    FieldSchema, DataType, utility
)
import numpy as np
# ==========================================
# 1. 连接到Milvus服务器
# ==========================================
connections.connect(
    alias="default",
    host="localhost",
    port="19530"
)
print("成功连接到Milvus服务器")
# ==========================================
# 2. 定义Collection Schema
# ==========================================
collection_name = "demo_collection"
# 定义字段
fields = [
    # id字段：主键，自动生成
    FieldSchema(name="id", dtype=DataType.INT64,
                is_primary=True, auto_id=True),
    # embedding字段：向量数据，1024维
    FieldSchema(name="embedding", dtype=DataType.FLOAT_VECTOR,
                dim=1024),
    # text字段：原始文本，最大长度2000
    FieldSchema(name="text", dtype=DataType.VARCHAR,
                max_length=2000),
    # category字段：分类标签
    FieldSchema(name="category", dtype=DataType.VARCHAR,
                max_length=100)
]
# 创建Schema
schema = CollectionSchema(
    fields=fields,
    description="演示用的向量数据库Collection",
    enable_dynamic_field=True  # 允许动态添加额外字段
)
# ==========================================
# 3. 创建Collection
# ==========================================
# 如果Collection已存在，先删除
if utility.has_collection(collection_name):
    utility.drop_collection(collection_name)
    print(f"已删除旧的Collection: {collection_name}")
collection = Collection(
    name=collection_name,
    schema=schema
)
print(f"成功创建Collection: {collection_name}")
# ==========================================
# 4. 准备数据并插入
# ==========================================
from sentence_transformers import SentenceTransformer
model = SentenceTransformer('BAAI/bge-large-zh-v1.5')
# 模拟文档数据
documents = [
    {"text": "Milvus是一个开源向量数据库，支持高效的向量相似度搜索",
     "category": "技术"},
    {"text": "Pinecone提供了全托管的向量搜索服务，无需运维",
     "category": "技术"},
    {"text": "向量数据库在AI应用中扮演着越来越重要的角色",
     "category": "技术"},
    {"text": "今天天气很好，适合去公园散步",
     "category": "生活"},
    {"text": "昨天的足球比赛非常精彩，比分是三比二",
     "category": "体育"},
    {"text": "HNSW算法是最新的近似最近邻搜索算法之一",
     "category": "技术"},
    {"text": "我喜欢用Python编程，它简洁而强大",
     "category": "技术"},
    {"text": "周末和朋友们一起去爬山，风景很美",
     "category": "生活"},
    {"text": "深度学习模型需要大量向量存储和检索",
     "category": "技术"},
    {"text": "推荐系统常用向量相似度来做物品匹配",
     "category": "技术"},
]
# 生成Embedding
texts = [doc["text"] for doc in documents]
embeddings = model.encode(texts)
# 构造插入数据
insert_data = [
    embeddings.tolist(),           # embedding字段
    texts,                          # text字段
    [doc["category"] for doc in documents]  # category字段
]
# 插入数据
mr = collection.insert(insert_data)
print(f"成功插入 {collection.num_entities} 条数据")
```

```

```

### 4.4 创建索引以加速搜索

```python
# ==========================================
# 5. 创建索引
# ==========================================
# 定义索引参数
index_params = {
    "index_type": "IVF_FLAT",     # 索引类型
    "metric_type": "IP",          # 相似度度量：IP（内积）
    "params": {"nlist": 128}      # 聚类中心数量
}
# 创建索引
collection.create_index(
    field_name="embedding",
    index_params=index_params
)
print(f"成功在embedding字段上创建IVF_FLAT索引")
# 查看索引信息
index_info = collection.index()
print(f"索引详情：{index_info}")
```

```

```

这里的索引类型选择了**IVF_FLAT**（倒排文件+精确搜索）：先将向量空间划分为128个聚类（nlist），搜索时先在最近的几个聚类中查找，大幅减少计算量。对于更大规模的数据（百万级以上），推荐使用**HNSW**索引，它在构建阶段开销更大，但查询速度极快。

### 4.5 执行ANN（近似最近邻）搜索

```python
# ==========================================
# 6. 加载Collection到内存
# ==========================================
collection.load()
print(f"Collection已加载到内存，共 {collection.num_entities} 条数据")
# ==========================================
# 7. 执行向量相似度搜索
# ==========================================
# 准备查询文本
query_text = "使用向量数据库加速AI检索"
# 生成查询向量
query_embedding = model.encode([query_text])[0]
# 定义搜索参数
search_params = {
    "metric_type": "IP",     # 内积相似度
    "params": {"nprobe": 10} # 搜索10个最近的聚类
}
# 执行搜索
results = collection.search(
    data=[query_embedding.tolist()],  # 查询向量
    anns_field="embedding",            # 搜索的向量字段
    param=search_params,               # 搜索参数
    limit=3,                           # 返回Top-3
    output_fields=["text", "category"] # 返回的标量字段
)
# 输出搜索结果
print(f"\n查询：{query_text}")
print("搜索结果：")
print("-" * 70)
for i, hits in enumerate(results):
    for j, hit in enumerate(hits):
        print(f"  Top-{j+1}: [相似度: {hit.score:.4f}]")
        print(f"    文本: {hit.entity.get('text')}")
        print(f"    分类: {hit.entity.get('category')}")
        print()
```

```

```

运行这段代码，你会看到与"使用向量数据库加速AI检索"语义最相关的文档排在最前面。这展示了向量数据库的核心能力：**用语义而非关键词来检索信息。**即使查询词和文档原文用词完全不同，只要语义相近，就能被准确检索到。

## 五、RAG实战：向量数据库+大模型完整流程

### 5.1 什么是RAG？

**RAG（Retrieval-Augmented Generation，检索增强生成）**是当前AI应用最热门的架构模式。它的核心思想是：在LLM生成回答之前，先从外部知识库中检索相关信息，然后将检索结果作为上下文提供给LLM，从而让LLM能够回答超出其训练数据范围的问题。

RAG的工作流程可以概括为：

- 文档处理 ：将文档切分为小块（Chunk）
- 向量化 ：对每个Chunk生成Embedding向量
- 存储 ：将向量和原始文本存入向量数据库
- 检索 ：用户查询 → 生成查询向量 → 在向量数据库中搜索最相似的Chunk
- 生成 ：将检索到的Chunk作为上下文，与用户问题一起发送给LLM
- 输出 ：LLM基于检索到的知识生成准确回答

### 5.2 RAG架构图（ASCII）

┌──────────────────────────────────────────────────────┐
│ RAG 完整工作流程 │
├──────────────────────────────────────────────────────┤
│ │
│ [文档库] ──→ [文档切片Chunking] ──→ [Embedding生成] │
│ │ │
│ ▼ │
│ ┌───────────┐ │
│ │ 向量数据库 │ │
│ │ (Milvus) │ │
│ └─────┬─────┘ │
│ │ │
│ [用户问题] ──→ [Embedding生成] ──→ [向量检索] ──┘ │
│ │ │
│ ▼ │
│ ┌───────────┐ │
│ │ 上下文拼接 │ │
│ └─────┬─────┘ │
│ │ │
│ ▼ │
│ ┌───────────┐ │
│ [回答 ←] ← ← ← │ LLM │ │
│ │ (GPT/GLM) │ │
│ └───────────┘ │
│ │
└──────────────────────────────────────────────────────┘

### 5.3 完整RAG代码实现

下面是一个完整的RAG系统实现，包含文档处理、Embedding生成、Milvus存储、检索和LLM回答生成五个核心环节。

```python
import os
import numpy as np
from sentence_transformers import SentenceTransformer
from pymilvus import (
    connections, Collection, CollectionSchema,
    FieldSchema, DataType, utility
)
# ============================================
# 第1步：环境准备
# ============================================
print("="*50)
print("第1步：环境准备")
print("="*50)
# 加载Embedding模型
model = SentenceTransformer('BAAI/bge-large-zh-v1.5')
# 连接Milvus
connections.connect(host="localhost", port="19530")
print("✓ Embedding模型和Milvus已就绪")
# ============================================
# 第2步：文档处理（模拟一个AI知识库）
# ============================================
print("\n" + "="*50)
print("第2步：文档切片")
print("="*50)
# 模拟的AI知识库文档
knowledge_base = [
    "向量数据库(Vector Database)是专门存储和检索高维向量的数据库系统，它通过近似最近邻搜索(ANN)算法实现高效的向量相似度检索。",
    "Embedding是将文本、图像等非结构化数据转换为固定长度浮点数向量的技术，语义相近的内容在向量空间中距离更近。",
    "Milvus是由Zilliz公司开发的开源向量数据库，支持多种索引类型包括IVF_FLAT、HNSW和ANNOY，适合大规模向量检索场景。",
    "RAG即检索增强生成，通过将外部知识库中的相关信息作为上下文提供给LLM，解决LLM的知识截止和幻觉问题。",
    "HNSW(Hierarchical Navigable Small World)是一种基于图的近似最近邻搜索算法，具有极高的查询效率和良好的召回率。",
    "余弦相似度是向量相似度最常用的度量方式，它计算两个向量夹角的余弦值，只关心方向差异而不受向量长度影响。",
    "Pinecone是一个全托管的向量数据库SaaS服务，用户无需管理底层基础设施即可使用向量搜索功能。",
    "LLM的知识截止日期通常是训练数据收集的截止时间，对于该时间之后的信息，LLM无法回答或容易产生幻觉。",
    "Chroma是一个轻量级AI原生向量数据库，pip安装即可使用，内置Embedding模型，特别适合快速原型开发。",
    "欧氏距离通过计算高维空间中两点之间的直线距离来衡量相似度，距离越小越相似。",
    "近似最近邻搜索(ANN)在大规模向量检索中，用少量精度的损失换取数量级的性能提升。",
    "LangChain是一个LLM应用开发框架，提供了RAG、Agent等多种AI应用模式的标准化实现。"
]
# 文档切片策略：每段作为独立的Chunk
chunks = knowledge_base
print(f"✓ 共生成 {len(chunks)} 个文档切片(Chunk)")
# ============================================
# 第3步：生成Embedding
# ============================================
print("\n" + "="*50)
print("第3步：生成Embedding向量")
print("="*50)
# 为每个Chunk生成Embedding
chunk_embeddings = model.encode(chunks)
print(f"✓ 共生成 {len(chunk_embeddings)} 个Embedding向量")
print(f"  每个向量维度：{len(chunk_embeddings[0])}")
print(f"  第1个向量前5个值：[{', '.join(f'{v:.4f}' for v in chunk_embeddings[0][:5])}]")
# ============================================
# 第4步：存入Milvus向量数据库
# ============================================
print("\n" + "="*50)
print("第4步：存入Milvus向量数据库")
print("="*50)
collection_name = "rag_knowledge_base"
# 如果Collection已存在，先删除
if utility.has_collection(collection_name):
    utility.drop_collection(collection_name)
# 定义Schema
fields = [
    FieldSchema(name="id", dtype=DataType.INT64, is_primary=True, auto_id=True),
    FieldSchema(name="embedding", dtype=DataType.FLOAT_VECTOR, dim=1024),
    FieldSchema(name="text", dtype=DataType.VARCHAR, max_length=5000),
]
schema = CollectionSchema(fields=fields, description="RAG知识库")
collection = Collection(name=collection_name, schema=schema)
# 插入数据
insert_result = collection.insert([
    chunk_embeddings.tolist(),
    chunks
])
print(f"✓ 已存入 {collection.num_entities} 条知识到向量数据库")
# 创建索引
index_params = {
    "index_type": "IVF_FLAT",
    "metric_type": "IP",
    "params": {"nlist": len(chunks)}  # 数据量小的聚类数
}
collection.create_index(field_name="embedding", index_params=index_params)
print(f"✓ 已在embedding字段上创建索引")
# ============================================
# 第5步：检索相关Chunk
# ============================================
print("\n" + "="*50)
print("第5步：向量检索")
print("="*50)
def search(query_text, top_k=3):
    """在知识库中搜索与查询最相关的Top-K条知识"""
    # 生成查询向量
    query_embedding = model.encode([query_text])[0]
    # 加载Collection
    collection.load()
    # 搜索参数
    search_params = {
        "metric_type": "IP",
        "params": {"nprobe": len(chunks)}  # 搜索所有聚类
    }
    # 执行搜索
    results = collection.search(
        data=[query_embedding.tolist()],
        anns_field="embedding",
        param=search_params,
        limit=top_k,
        output_fields=["text"]
    )
    # 收集结果
    retrieved_texts = []
    for hits in results:
        for hit in hits:
            retrieved_texts.append({
                "text": hit.entity.get("text"),
                "score": hit.score
            })
    return retrieved_texts
# 测试查询
test_query = "什么是向量数据库？它有什么优势？"
retrieved = search(test_query, top_k=3)
print(f"查询问题：{test_query}\n")
print("检索到的相关知识：")
print("-" * 70)
for i, item in enumerate(retrieved):
    print(f"[{i+1}] 相似度: {item['score']:.4f}")
    print(f"    内容: {item['text'][:80]}...")
    print()
# ============================================
# 第6步：LLM生成回答（模拟）
# ============================================
print("="*50)
print("第6步：LLM生成回答（模拟）")
print("="*50)
def generate_answer(query, contexts):
    """模拟LLM基于检索上下文生成回答"""
    context_text = "\n".join([c["text"] for c in contexts])
    print(f"【构建的Prompt】\n")
    print(f"基于以下知识回答问题：\n{context_text}\n\n问题：{query}\n")
    print("【LLM生成答案】（模拟）\n")
    print("-" * 70)
    # 实际应用中，这里应该调用OpenAI API等LLM服务
    answer = """向量数据库是一种专门用于存储和检索高维向量的新型数据库系统。
    它的核心优势在于：
    1. 语义检索能力：不同于传统数据库的关键词匹配，向量数据库通过计算向量相似度来实现语义级别的检索，即使查询词和文档原文不同也能找到相关内容。
    2. 高性能：通过近似最近邻搜索(ANN)算法（如HNSW、IVF_FLAT），能够在大规模数据中快速找到最相似的Top-K条记录，延迟达到毫秒级。
    3. AI原生支持：与Embedding模型和LLM天然集成，是RAG架构的核心基础设施，可以有效解决LLM的知识截止和幻觉问题。
    4. 灵活扩展：支持多种索引类型和相似度度量方式，可以根据场景需求灵活选择。"""
    print(answer)
    print("-" * 70)
    return answer
# 调用生成
final_answer = generate_answer(test_query, retrieved)
print(f"\n✓ RAG完整流程执行完毕！")
```

### 5.4 RAG系统效果分析

从上述代码的运行结果可以看出，RAG系统的工作原理非常清晰：

- 检索结果 ：搜索"什么是向量数据库？"时，Milvus返回了与向量数据库相关的3条知识，相似度依次递减，相关度高的排在最前面
- 上下文注入 ：检索到的知识被拼接到Prompt中，作为LLM回答的依据
- 知识增强 ：LLM基于提供的上下文生成了准确的回答，即使训练数据中没有这些信息

这就是RAG的本质：**用外部知识库弥补LLM的不足，让AI能够回答任何有据可查的问题。**

### 5.5 实际生产中的RAG优化技巧

在生产环境中部署RAG系统时，还需要考虑以下优化：

- 文档切片策略 ：Chunk大小要合理（通常256-1024个token），太大会稀释语义，太小会丢失上下文。建议使用滑动窗口重叠切分
- 混合检索 ：结合向量搜索和关键词搜索（如BM25），提高召回率
- 重排序（Re-ranking） ：用Cross-Encoder对初步检索结果进行精排
- 缓存机制 ：对常见问题的检索结果做缓存，减少重复计算
- 监控和评测 ：持续监控检索的召回率和生成答案的质量
- 数据更新 ：建立知识库的增量更新机制，保持信息时效性

## 六、总结与展望

本节课我们全面学习了向量数据库和Embedding的核心知识：

- Embedding 是将文本转换为向量的技术，语义相似的文本向量距离更近
- 相似度度量 （余弦相似度、欧氏距离、点积）是向量检索的数学基础
- 主流向量数据库 （Milvus、Pinecone、Chroma、Weaviate、Qdrant）各有特色，需要根据场景选择
- Milvus 是最强大的开源向量数据库，支持Docker快速部署和多种索引类型
- RAG （检索增强生成）是最重要的AI应用架构之一，向量数据库是其中的核心组件

随着AI技术的不断发展，向量数据库已经成为AI基础设施中的必修课。无论是构建智能问答系统、推荐引擎，还是知识管理平台，向量数据库+Embedding的组合都是不可或缺的技术底座。

下一节课，我们将学习**AI模型评估与测试方法**，教你如何衡量模型性能、进行A/B测试、建立评估体系。敬请期待！

下期预告：AI模型评估与测试方法 —— 如何量化模型的"聪明"程度？

你理解的"向量"是什么？用一句话试试看！
欢迎在评论区留言，分享你的理解。

后台回复「向量数据库」获取本课完整Notebook代码

RAG应用越来越多，来群里和大家讨论最新向量数据库方案！
扫描下方二维码加入技术交流群

AI零基础 · 每周四更新
关注「从CRUD到架构师」，和10万+开发者一起成长

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247483990&idx=1&sn=d9dc0bdd9f3a50ea9fb7de6eed489193&chksm=f2be66b5b0d99d7546b4df988bc83e52f67ab293a20aef5d34031f5c253394f1922f3bcdd0c0
