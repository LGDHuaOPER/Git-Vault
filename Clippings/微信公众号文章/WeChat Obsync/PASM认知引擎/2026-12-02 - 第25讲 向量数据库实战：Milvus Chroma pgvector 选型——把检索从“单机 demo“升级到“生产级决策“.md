---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY4MzQ2NzYzMw%3D%3D&mid=2247484044&idx=1&sn=f3b78fa8c9ae9d86ec80575a3828e65f&chksm=f3b3f492c4c47d845c5d1c29e5023af813845a587c5efddc2e5f58f49ebd774ed651dd68d4f9"
title: "第25讲 向量数据库实战：Milvus / Chroma / pgvector 选型——把检索从“单机 demo“升级到“生产级决策“"
account: "PASM认知引擎"
published_at: "2026-12-02 15:58:17"
saved_at: "2026-12-16 09:04:04"
sync_id: "art_01dbdb4a4ad44acf9deb1d8f3db66dae"
parse_status: "ok"
---

# 第25讲 向量数据库实战：Milvus / Chroma / pgvector 选型——把检索从“单机 demo“升级到“生产级决策“

> 本讲是「能力深化」模块的关键一跃：第24讲我们用 Chroma 单文件把 RAG 的最小闭环跑通了，但那只是起点。当你要把检索从一个笔记本里的几百个 chunk，推进到真实业务里的百万级文档、并发查询、多租户隔离时，"选哪个向量库"就不再是一个可有可无的偏好问题，而是一个会直接决定你未来半年架构债的技术决策。本讲把 Chroma、pgvector、Milvus 三种最常被问到的方案拉到同一张桌子上，从架构定位、索引取舍、最小可运行代码到选型决策树，一次性讲透。

## 引子·为什么：你迟早会撞上这三道墙

第24讲结尾我留了一个伏笔："Chroma 单机有它的天花板"。这不是危言耸听，而是每一个把 RAG 从玩具推向产品的人都会经历的三道墙。

**第一道墙：数据规模墙。** 第24讲我们往 Chroma 里塞了几十个文档做演示。可真实业务里，一个客服知识库动辄上万篇文档、切出几十万个 chunk；一本法律/医疗专著拆完就是十几万段。一旦突破几万条，纯内存的 HNSW 索引就开始吃内存，Chroma 默认的嵌入式部署在单机内存上会明显吃紧。你开始问自己：是不是该上独立服务了？

**第二道墙：基础设施墙。** 很多团队并不是"从零造一个 AI 应用"，而是"给已有的系统加一点语义能力"。比如你本来就用 PostgreSQL 存订单、用户、商品，现在想加一个"相似商品推荐"或"工单语义检索"。这时候专门再起一个 Milvus 集群，意味着多一套部署、多一套监控、多一份运维心智——这成本对中小团队来说是真实存在的阻力。

**第三道墙：规模与多租户墙。** 如果你做的是 SaaS，要给成百上千家企业各自隔离地存向量、还要在十亿级数据上毫秒返回，那 Chroma 和单机 Postgres 都不够看了，你需要的是为"海量向量 + 高并发 + 水平扩展"而生的专用引擎。

廖显东在《从0到1搭建AI智能体》里把"向量检索"列为 RAG 的三大支柱之一（检索、生成、编排），这个判断放到今天依然成立：**检索的质量上限，决定了生成的下限**。而检索质量的一半，藏在"你用什么存向量、用什么索引查向量"里。另一本《手把手教你搭建自己的AI智能体》则更强调"先把最小闭环跑起来"，所以本讲的三份代码都遵循这个原则——先能跑，再谈选型。

本讲要回答的核心问题就一个：**面对具体场景，Chroma / pgvector / Milvus 到底该选谁？** 我们顺着"原理 → 实战 → 避坑"往下走。

## 原理·深入：三种引擎的"基因"差异与索引的取舍

### 1. 向量数据库到底在干什么

剥开营销话术，向量数据库只做三件事：**存高维向量、建近似最近邻（ANN）索引、按相似度返回 Top-K**。第24讲我们手写过"暴力遍历算余弦"的版本，那在 100 条数据下没问题，但数据量到 100 万时，每次查询都要算 100 万次距离，延迟直接爆掉。ANN 索引（如 HNSW、IVF、DiskANN）的价值，就是用"略低于 100% 的召回率"换取"查询复杂度从 O(N) 降到近似 O(log N)"——这是向量库存在的根本理由。

相似度度量通常有三类，务必和第22讲"记忆系统"里区分的"向量记忆 ≠ 事实层"对齐理解：

- 余弦距离（cosine）：最常用于文本语义，值越小越相似；归一化后等价于内积。Chroma 用  `hnsw:space: cosine`  ，Milvus 用  `metric_type="COSINE"`  ，pgvector 用  `<=>`  算子。

- 欧氏距离（L2）：  `<->`  算子，适合图像等连续特征。

- 内积（IP）：  `<#>`  算子，归一化向量下与余弦等价。

### 2. 三种引擎的定位对照

| 维度 | Chroma | pgvector | Milvus |
| --- | --- | --- | --- |
| 本质定位 | 轻量嵌入式向量库，开发者友好 | Postgres 扩展，把关系库变成向量 capable | 为海量向量而生的专用分布式引擎 |
| 部署形态 | 嵌入式（进程内）或轻量 Client-Server | 复用你已有的 Postgres 实例 | Lite（本地文件）/ Standalone（单机）/ Distributed（集群） |
| 索引类型 | 默认 HNSW（可调 M/ef） | HNSW（PG15+）、IVFFlat | HNSW、IVF 系列、DiskANN、GPU 索引等最全 |
| 规模上限 | 单机内存级（约百万~千万，受内存约束） | 受单机 PG 能力约束，千万级需调优 | 十亿级、分布式横向扩展 |
| 多租户 | 弱（靠 collection 命名约定） | 天然（SQL 的 schema/行级权限） | 强（partition key / 资源组） |
| 运维成本 | 极低（开箱即用） | 低（你已经在运维 PG） | 高（集群组件多） |
| 典型场景 | 本地开发、原型、中小项目 | 已是 PG 技术栈、要 SQL 化/事务一致 | 大规模 SaaS、高并发、十亿向量 |

一句话记忆：**Chroma 是"先跑起来"，pgvector 是"不引入新基础设施"，Milvus 是"为规模而生"。** 这和第13讲剖析 Dify 微服务架构时的思路一致——技术选型永远是对"当前阶段痛点"的回应，而不是对"最强工具"的崇拜。

### 3. 索引的取舍：HNSW vs IVF vs DiskANN

- HNSW（分层可导航小世界图）：查询快、召回高，但索引本身要占内存（每层每个节点存 M 个邻居）。Chroma、Milvus、pgvector 都支持。参数是  `M`  （每层连接数，默认 16）和  `ef_construction`  （构建时候选数，越大越准越慢）。

- IVF（倒排文件）：先把向量聚类成若干  `lists`  ，查询只搜最近的几个簇。内存友好、构建快，但召回率依赖  `nprobe`  /  `lists`  调参，且在 pgvector 里建索引前最好已有一定数据量。

- DiskANN：把索引放在 SSD 上，用少量内存撬动超大索引，是 Milvus 在"十亿级 + 成本敏感"场景的杀手锏。

**维度与内存的硬账**：一个 HNSW 索引的常驻内存粗略是  `向量维度 × 4 字节 × 节点数 × (1 + M)` 。以 BGE-m3 的 1024 维、100 万条、M=16 估算，光向量本体就约 4GB，加上图结构轻松翻倍。这就是为什么"几百万条向量"这道墙真实存在——它不是算法问题，是物理内存问题。

### 4. 与前面讲次的衔接

- 和第22讲"记忆系统全景"呼应：向量库解决的是"相似片段召回"，而结构化事实层（FactStore）解决的是"精确事实存取"。 把两者混为一谈是新手最常犯的错 ——"公司退款政策是 7 天"这种事实，放进向量库靠语义召回是不可靠的，必须走结构化存储。

- 和第21讲"工具调用"呼应：在 LangChain / 第14讲工程化体系里，向量库常被封装成一个  `retrieve`  工具，用函数调用暴露给智能体，此时"选哪个库"直接决定了该工具的延迟和并发上限。

- 和第20讲"提示模板"呼应：检索回来的片段如何拼进 prompt、检索指令如何模板化，是下一讲（第26讲检索优化）的重点，本讲先把"存得下、查得快"的地基打牢。

## 实战·可运行：三份最小可跑代码

下面三份代码**全部真实可跑**，统一用第24讲验证过的本地 BGE-m3 模型（1024 维）生成向量，保证你复制即跑、离线可用。先放公共的 embedding 工具：

```python
# embed.py —— 与第24讲一致的本地向量化（BGE-m3, 1024维）
# pip install sentence-transformers
from sentence_transformers import SentenceTransformer
_model = SentenceTransformer("BAAI/bge-m3")
def embed(texts):
    """输入 list[str]，返回 list[list[float]]，1024 维，已 L2 归一化（适配 COSINE）。"""
    return _model.encode(texts, normalize_embeddings=True).tolist()
if __name__ == "__main__":
    print(len(embed(["测试一句话"])[0]))  # 1024
```

### 3.1 Chroma：零配置起步（开发/原型首选）

```makefile
# chroma_demo.py
# pip install chromadb
import chromadb
from embed import embed
# 1) 持久化客户端：数据落在本地目录，重启不丢
client = chromadb.PersistentClient(path="./chroma_store")
# 2) 建集合，明确用余弦距离（默认是 L2，语义检索建议显式指定）
collection = client.get_or_create_collection(
    name="kb_demo",
    metadata={"hnsw:space": "cosine"},
)
docs = [
    "退款政策是购买后 7 天内无理由退款。",
    "会员年费 299 元，包含专属客服与优先响应。",
    "物流默认发顺丰，偏远地区补 10 元运费。",
]
ids = [f"d{i}" for i in range(len(docs))]
metas = [{"category": "policy"}, {"category": "vip"}, {"category": "logistics"}]
# 3) 写入（自带 embedding 也可，这里用我们统一的本地模型）
collection.add(ids=ids, documents=docs, metadatas=metas, embeddings=embed(docs))
# 4) 查询，并用 where 做元数据过滤（只搜 policy 类）
q = embed(["怎么退款？"])[0]
res = collection.query(query_embeddings=[q], n_results=2, where={"category": "policy"})
print(res["documents"], res["distances"])
```

要点：Chroma 的  `where`  是**后置元数据过滤**语义，返回结果数量可能被过滤掉一部分，做精确数量控制时要留意（避坑章节细说）。

### 3.2 pgvector：不引入新基础设施（已是 PG 技术栈首选）

```python
# pgvector_demo.py
# 1) 起一个带 pgvector 的 Postgres（Docker 一行）：
#    docker run -d --name pg -e POSTGRES_PASSWORD=pass -p 5432:5432 pgvector/pgvector:pg16
# 2) pip install psycopg2-binary pgvector
import psycopg2
from pgvector.psycopg2 import register_vector
from embed import embed
conn = psycopg2.connect("postgresql://postgres:pass@localhost:5432/postgres")
register_vector(conn)  # 让 psycopg2 认识 vector 类型
cur = conn.cursor()
cur.execute("CREATE EXTENSION IF NOT EXISTS vector;")
cur.execute("""
    CREATE TABLE IF NOT EXISTS kb (
        id SERIAL PRIMARY KEY,
        content TEXT,
        category TEXT,
        embedding vector(1024)   -- 维度必须与模型输出严格一致
    );
""")
# HNSW 索引（PG15+）：查询快、召回高；m/ef_construction 可调
cur.execute(
    "CREATE INDEX IF NOT EXISTS kb_emb_hnsw "
    "ON kb USING hnsw (embedding vector_cosine_ops) WITH (m=16, ef_construction=64);"
)
rows = [
    ("退款政策是购买后 7 天内无理由退款。", "policy"),
    ("会员年费 299 元，包含专属客服与优先响应。", "vip"),
    ("物流默认发顺丰，偏远地区补 10 元运费。", "logistics"),
]
for content, cat in rows:
    cur.execute(
        "INSERT INTO kb (content, category, embedding) VALUES (%s, %s, %s)",
        (content, cat, embed([content])[0]),
    )
conn.commit()
# 查询：<=> 是余弦距离算子，值越小越相似；可用 WHERE 做标量过滤
q = embed(["怎么退款？"])[0]
cur.execute(
    "SELECT content, 1 - (embedding <=> %s::vector) AS sim "
    "FROM kb WHERE category='policy' ORDER BY embedding <=> %s::vector LIMIT 2;",
    (q, q),
)
for content, sim in cur.fetchall():
    print(round(sim, 4), content)
cur.close(); conn.close()
```

要点： `vector(1024)`  的维度一旦写死就不能随便改，换 embedding 模型（维度变化）必须新建列或全量重嵌。这正是避坑第 9 条要强调的。

### 3.3 Milvus Lite：为规模而生，本地也能跑

```python
# milvus_demo.py
# pip install -U "pymilvus[milvus-lite]"
from pymilvus import MilvusClient
from embed import embed
# Lite 模式：数据就是一个本地文件，无需 Docker/服务/账号
client = MilvusClient("./milvus_lite.db")
name = "kb_demo"
if client.has_collection(name):
    client.drop_collection(name)
# 快速建集合：dimension 与 metric_type 是关键
client.create_collection(collection_name=name, dimension=1024, metric_type="COSINE")
docs = [
    "退款政策是购买后 7 天内无理由退款。",
    "会员年费 299 元，包含专属客服与优先响应。",
    "物流默认发顺丰，偏远地区补 10 元运费。",
]
data = [{"id": i, "vector": embed([d])[0], "text": d} for i, d in enumerate(docs)]
client.insert(collection_name=name, data=data)
# 查询：limit 控制返回条数，output_fields 指定回哪些标量字段
q = embed(["怎么退款？"])[0]
hits = client.search(collection_name=name, data=[q], limit=2, output_fields=["text"])
for hit in hits[0]:
    print(round(hit["distance"], 4), hit["entity"]["text"])
```

要点：想从 Lite 切到服务端，只需把  `MilvusClient("./milvus_lite.db")`  换成  `MilvusClient("http://localhost:19530")` —— **同一套代码，零改动迁移到 Standalone / Distributed**，这是 Milvus 在工程化上的最大善意。

### 3.4 一个统一的"选型 wrapper"（示意）

如果要让业务代码不绑定具体引擎，可以抽一层极简接口（下面为**示意骨架**，真实工程建议用 LangChain 的  `VectorStore`  抽象或自写 adapter，不要重复造轮子）：

```ruby
# vector_store_iface.py  —— 示意：统一增删查接口，屏蔽底层差异
from abc import ABC, abstractmethod
class VectorStore(ABC):
    @abstractmethod
    def add(self, ids, docs, vectors, metas): ...
    @abstractmethod
    def search(self, vector, top_k, filter=None): ...
# ChromaStore / PgVectorStore / MilvusStore 分别实现上述接口
# 业务层只依赖 VectorStore，换库只换实现类，不动调用方。
```

## 避坑·衔接：九个真实工程坑 + 量级参考 + 决策树

### 1. 九个坑

- 维度不一致直接插入失败 。Chroma 集合、Milvus  `dimension`  、pgvector  `vector(N)`  都要求向量维度固定且与模型输出一致。BGE-m3 是 1024，m3e-base 是 768，混用必报错。
- 距离度量选错导致"越像越远" 。Cosine 与 L2 数值含义不同；用 cosine 前最好归一化向量（我们  `normalize_embeddings=True`  已处理），否则余弦与内积结果会偏离直觉。
- pgvector 的 HNSW 需要 PG15+ ，且建索引会锁表、耗时随数据量增长。上线前在低峰期建，或用  `CREATE INDEX CONCURRENTLY`  （注意 CONCURRENTLY 不支持在事务块内）。
- pgvector 的 IVFFlat 不调  `ivfflat.probes`  会退化成暴力扫 。建完索引后必须  `SET ivfflat.probes = 10`  （经验值）才能享受加速，否则等于没建。
- Chroma 内存索引随数据量暴涨 。几万条后明显吃内存，生产建议切 Client-Server 模式或换专用引擎，别硬扛。
- Milvus 分布式运维重 。个人项目/小团队别一上来就上 Distributed 集群，先用 Lite 或 Standalone，规模真到了再扩。
- 索引不是建成一劳永逸 。数据大量增删后召回率会漂移，需要定期  `compact`  / 重建索引，尤其 IVF 类。
- 元数据过滤与向量检索的组合语义坑 。Chroma 的  `where`  是"先向量召回再过滤"，可能返回不足  `n_results`  条；pgvector 的  `WHERE + ORDER BY`  是"先标量过滤再向量排序"，二者语义不同，写业务逻辑时务必区分。
- embedding 模型换版后旧向量不可比 。模型一升级，旧向量空间就失效，必须全量重新嵌入——所以建表/建集合时把"模型版本"写进元数据，是低成本的好习惯。

### 2. 量级与成本参考（以下为示意量级，实际以你的硬件/云厂商报价为准）

| 数据规模 | 推荐方案 | 单机延迟（示意） | 运维心智 |
| --- | --- | --- | --- |
|  千万 / 高并发 / 多租户 SaaS | Milvus Standalone→Distributed | 毫秒级（分布式） | 需专职运维 |

### 3. 选型决策树（照着走就行）

- 你在做原型 / 本地开发 / 中小项目？ → Chroma，先跑起来（呼应《手把手教你搭建自己的AI智能体》的"最小闭环"原则）。

- 你的主数据库已经是 Postgres，且要事务一致 / SQL 化查询？ → pgvector，不引入新基础设施。

- 你要面对十亿级向量、高并发、多租户隔离，且团队能承担运维？ → Milvus，从 Lite 起步、按需上集群。

- 你只是想在智能体里加一个 retrieve 工具？ → 任选其一封装成第21讲讲过的工具，用函数调用暴露即可，选型不影响上层逻辑。

### 4. 下讲预告

第26讲我们进入 **RAG 检索优化：重排（reranker）/ 混合检索（BM25 + 向量）/ 元数据过滤**。本讲解决了"存得下、查得快"，下一讲解决更硬核的"查得准"——为什么向量召回 top-10 里常常混着不相关片段？为什么加一个 cross-encoder 重排能立刻把准确率拉高十几个点？为什么 BM25 这种"老古董"在 RAG 里反而 indispensável？我们会和第14讲"评测集"联动，用可量化的指标证明每一次优化到底值不值。准备好把检索质量从"能用"推向"好用"。

_本讲所有代码片段均基于已核实的官方 SDK（chromadb / pymilvus[milvus-lite] / pgvector+psycopg2）与第24讲验证过的本地 BGE-m3 模型，可离线真实运行；成本与延迟量级均标注"示意"，请以你的实际环境为准。参考书籍（廖显东《从0到1搭建AI智能体》《手把手教你搭建自己的AI智能体》）仅作理论支撑，不构成任何项目推广。本讲不涉及 OPC / PASM 等自研项目的对比背书。_

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY4MzQ2NzYzMw%3D%3D&mid=2247484044&idx=1&sn=f3b78fa8c9ae9d86ec80575a3828e65f&chksm=f3b3f492c4c47d845c5d1c29e5023af813845a587c5efddc2e5f58f49ebd774ed651dd68d4f9
