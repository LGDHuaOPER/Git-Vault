---
source_url: "https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484807&idx=1&sn=24cb4a5c46ddabca3785df2c2b450397&chksm=fa59b1f5cd2e38e37aa26911c7aeb54bdb4a973a1fd6cc6af67fe02cd767f7bf933a7ffcf836"
title: "第19章 RAG（Retrieval-Augmented Generation）"
account: "怒江小屋"
published_at: "2026-10-20 19:51:00"
saved_at: "2026-12-13 13:14:33"
sync_id: "art_2ede83808a4842b9bbc7d5d01fb0fde2"
parse_status: "ok"
---

# 第19章 RAG（Retrieval-Augmented Generation）

# 第19章 RAG（Retrieval-Augmented Generation）

> **本章目标：**
> 理解 RAG 的完整流程，包括 Chunk、Embedding、Retrieval、Reranker 和 Prompt 设计。

## 本章目录

- 19.1 为什么需要 RAG？ —— LLM 的知识截止与幻觉问题，RAG 如何解决
- 19.2 RAG 的完整流程 —— 从文档入库到检索生成的全链路
- 19.3 Chunking（文档分块） —— RAG 中对效果影响最大的环节
- 19.3.1 为什么要分块？
- 19.3.2 Chunk Size 的选择
- 19.3.3 Chunk Overlap（重叠）
- 19.3.4 分块策略
- 19.3.5 变长切分：chunk 大小不必统一
- 19.3.6 语义切分及其缺陷（含论文场景的超长块问题）
- 19.3.7 进阶：LLM 切分与 Contextual Retrieval
- 19.3.8 没有万能切法：按文档类型选择策略

- 19.4 Tokenizer Splitter —— 按 token 精确控制 chunk 长度
- 19.5 Embedding 与存储 —— 向量库存的是"向量 + 原文"，embedding 不可逆
- 19.6 Retriever（检索器） —— Top-K 召回相关 chunk
- 19.7 Reranker（重排序） —— 两阶段检索，用 Cross-Encoder 精排
- 19.8 Prompt 设计 —— 把检索结果拼进 Prompt 交给 LLM
- 19.9 完整 RAG 系统 —— 端到端可运行代码
- 19.10 RAG 的评估 —— 如何量化对比两次切分/改动的优劣
- 19.10.1 核心思想：评估下游效果，不是切分本身
- 19.10.2 检索层评估（Recall@K / MRR / NDCG）
- 19.10.3 回答层评估（Faithfulness / Answer Relevance）
- 19.10.4 线上评估（A/B 测试）
- 19.10.5 关键：控制变量
- 19.10.6 最小可行流程
- 19.10.7 测试集是评估的地基

- 19.11 RAG 的常见问题与解决方案

## 19.1 为什么需要 RAG？

LLM 有两个核心问题：

- 知识截止 ：训练数据有截止日期，不知道最新信息
- 幻觉（Hallucination） ：LLM 会自信地说出错误信息

RAG 的解决方案：

> **在生成回答之前，先从知识库中检索相关文档，然后把文档内容提供给 LLM。**

![](附件资源/第19章%20RAG（Retrieval-Augmented%20Generation）/img_1.png)

## 19.2 RAG 的完整流程

![](附件资源/第19章%20RAG（Retrieval-Augmented%20Generation）/img_2.png)

## 19.3 Chunking（文档分块）

### 19.3.1 为什么要分块？

- Embedding Model 有最大长度限制（通常 512 Token）
- 太长的文档向量化后语义模糊
- 检索时需要精确定位相关段落

### 19.3.2 Chunk Size 的选择

| Chunk Size | 优点 | 缺点 |
| --- | --- | --- |
| 小（128-256 Token） | 精确，语义集中 | 可能截断完整语义 |
| 中（512 Token） | 平衡 | 常用选择 |
| 大（1024+ Token） | 上下文完整 | 语义模糊，检索不精确 |

### 19.3.3 Chunk Overlap（重叠）

为了避免在 Chunk 边界截断重要信息，通常设置重叠：

```
Chunk 1: [Token 1 ... Token 512]
Chunk 2: [Token 462 ... Token 973]  ← 重叠 50 Token
Chunk 3: [Token 923 ... Token 1434]
```

![](附件资源/第19章%20RAG（Retrieval-Augmented%20Generation）/img_3.png)

### 19.3.4 分块策略

| 策略 | 说明 | 适用场景 |
| --- | --- | --- |
| 固定大小 | 按 Token 数量切分 | 简单，通用 |
| 句子分割 | 按句子边界切分 | 保持语义完整 |
| 段落分割 | 按段落切分 | 结构化文档 |
| 语义分割 | 按语义相似度切分 | 效果最好，复杂 |
| 递归分割 | 先大后小，递归切分 | LangChain 默认 |

### 19.3.5 变长切分：chunk 大小不必统一

一个常见误解是"一篇文档必须用统一的 chunk size"。其实**完全可以变长**，而且这往往是更好的做法。因为一篇文档内部的语义单元本来就有长有短：

- 一段简短的定义 → 切成小 chunk（几十 token）
- 一段复杂的推导 → 保留成大 chunk（几百 token）
- 一张表格 → 整张表作为一个 chunk（不拦腰切断）

只要每个 chunk 是"一个完整、独立、能被理解的语义单元"即可。前面提到的按段落、按句子、按结构切，天然产生的就是**不等长**的 chunk——固定 size 反而是为了实现简单而做的妥协。

### 19.3.6 语义切分及其缺陷

**语义切分（Semantic Chunking）** 的思路是：不按字数硬切，而是**逐句计算 Embedding，在"语义突变"处下刀**。

```
逐句算 embedding → 相邻句子相似度高 = 同一主题，合在一起
                → 相似度突然下降 = 话题变了，在这里切一刀
```

它比固定字数切更能保持语义完整，比 LLM 切分便宜（LlamaIndex、LangChain 都有现成的 SemanticChunker）。**但它有一个重要缺陷**：

> 对于**话题高度连贯的文档（如论文的某一节）**，相邻句子相似度一直很高，语义切分找不到"突变点"，会把一整节切成一个巨大的 chunk，从而**超过 Embedding 模型的长度上限**。

![](附件资源/第19章%20RAG（Retrieval-Augmented%20Generation）/img_4.png)

**解决办法：语义切分必须加"最大长度上限"兜底**——在语义突变处切；但如果一个语义块还没遇到突变点就已达到  `max_tokens` ，就强制先切一刀：

![](附件资源/第19章%20RAG（Retrieval-Augmented%20Generation）/img_5.png)

但要注意：**如果  `max_tokens`  频繁被触发**（比如论文连贯段落一路没有突变点，全靠上限强制切），语义切分就退化了——它被迫切在"第 400 个 token 处"，这个位置很可能正好在一句话中间，效果甚至比简单方法还差。

> **这其实是一个重要信号：当某个切分方法的"长度上限频繁触发"时，说明这类文档根本不适合这种方法，应该换一种切分策略。**

那么问题来了：**怎么知道"长度上限频繁触发"了？** 这个信号不需要额外的复杂监测——切分是你自己跑的流程，每一刀到底是"因为遇到语义突变而切"还是"因为达到  `max_tokens`  被强制切"，程序自己是知道的。只要在切分时把每一刀的**原因**记录下来，跑完统计一下比例即可。

**方法一（最直接）：给每一刀打"切分原因"标记，统计上限占比。** 回顾上面的流程图，切分只有两个触发点（语义突变 / 达到上限），在这两处分别打标记：

```
from collections import Counter
chunks, reasons = [], []          # reasons: 每个 chunk 是被哪种原因"结束"的
cur = []
for sent in sentences:
    cur.append(sent)
    if is_semantic_boundary(sent, next_sent):   # 语义突变点
        chunks.append(cur); reasons.append("semantic")
        cur = []
    elif token_len(cur) >= max_tokens:           # 触发长度上限
        chunks.append(cur); reasons.append("maxlen")   # ← 关键：标记为"被上限强制切"
        cur = []
if cur:
    chunks.append(cur); reasons.append("tail")
c = Counter(reasons)
maxlen_ratio = c["maxlen"] / len(reasons)
print(f"上限强制切占比: {maxlen_ratio:.0%}  ({c['maxlen']}/{len(reasons)})")
```

 `maxlen_ratio`  就是"长度上限触发频率"。经验判断：

-  30%~50% ：就是这里说的" 频繁触发 "，说明这类文档（如话题高度连贯的论文段落）几乎没有明显语义突变点，语义切分已退化成"变相的定长切分"，该换策略了。

**方法二（不改切分代码，事后从产出的 chunk 反推）：** 即便拿不到切分原因标记，也能从结果间接判断：

- 看 chunk 长度分布 ：如果大量 chunk 的 token 数 几乎都卡在  `max_tokens`  附近 （如上限 512，结果一堆 chunk 都是 500~512），它们大概率是被上限截断的；自然在语义边界结束的 chunk 长度应该 长短不一 。
- 看切点是否落在句中 ：抽查 chunk 结尾，若很多不是完整句子（断在句中、逗号处），也是上限强制切的典型症状。
- 对比语义边界数与总 chunk 数 ：若"语义突变切点数"远小于"总 chunk 数"，说明大部分刀不是语义切出来的。

一句话：**不要把  `max_tokens`  当成一个静默的兜底参数，而要把它的触发频率当成一个诊断指标**——它频繁触发，就是文档在告诉你"这个切分策略选错了"。

### 19.3.7 进阶：LLM 切分与 Contextual Retrieval

更前沿的方向是让 **LLM 参与切分**。

**先澄清一个极易混淆的点：LLM 切分 ≠ 语义切分。** 上一节的"语义切分"虽然名字里有"语义"，但它用的是 **Embedding 模型**（如 BGE、E5）——只是把每句话编码成向量、算相邻句子的余弦相似度、在相似度突降处下刀，本质是一种**基于向量距离的数值信号处理**，模型并没有"读懂"文章在讲什么。而这里的 **LLM 切分用的是生成式大模型**（如 GPT、Claude），是真正让模型**通读全文、理解篇章逻辑、判断该在哪切**。二者用的模型和机制完全不同：

| 维度 | 语义切分（上一节） | LLM 切分（本节） |
| --- | --- | --- |
| 用什么模型 | Embedding 模型（BGE/E5 等） | 生成式 LLM（GPT/Claude 等） |
| 机制 | 算相邻句子向量相似度，找突降点 | 读懂全文，判断语义/篇章边界 |
| 是否理解内容 | 否，只比较向量距离 | 是，真正理解论点/举例/转折 |
| 成本 | 便宜（只做 Embedding） | 贵（要 LLM 读全文） |

一个类比：语义切分像"只会比对指纹、不懂内容的机器"——发现相邻两句指纹突然对不上就切一刀；LLM 切分像"真正读完文章的编辑"——知道这里从’背景’转到了’方法’，应该在这分段。

**LLM-based / Agentic Chunking**：先让 LLM 读一遍文档，由它判断"哪里是自然的语义边界、该在哪下刀"，而不是机械按字数切。

![](附件资源/第19章%20RAG（Retrieval-Augmented%20Generation）/img_6.png)

它能同时兼顾"语义完整"和"减少为防切断而设的重复 overlap"。相关的还有：

- Proposition Chunking ：让 LLM 把文档改写成一条条独立、自包含的"命题"，每条作为一个 chunk。
- Contextual Retrieval（Anthropic 提出） ：让 LLM 给每个 chunk 生成一段"它在全文中的上下文说明"，拼在 chunk 前再做 embedding，大幅提升检索准确率。这和"给 chunk 加面包屑（所属标题/章节）"是同一思路的自动化版本。

**但 LLM 切分的现实代价**：成本高（要用 LLM 读全部文档）、速度慢、结果可能不完全一致。因此实践中通常**只对高价值文档用 LLM 切分**，普通文档用更便宜的递归/语义切分。

**更完整的做法：把"LLM 切分"和"Contextual Retrieval"合并成一步。** 上面两种方法其实都需要"LLM 读懂全文"，可以合并——让 LLM 在通读全文、按语义边界切出 chunk 的**同时**，为每个 chunk 生成一段"它在全文中的上下文说明"，再交给 Embedding 编码入库：

![](附件资源/第19章%20RAG（Retrieval-Augmented%20Generation）/img_7.png)

这样把"切得准"（LLM 切分）和"补全局上下文、提升检索命中"（Contextual Retrieval）合并成**一次 LLM 调用**，既省一次全文阅读的开销，又保证切分与上下文说明彼此一致。使用时注意几点：

- 仍然贵，只对高价值文档用 ：虽然合并省了一次调用，但还是要 LLM 读全文。
- 长文档放不进一次上下文 ：文档超过 LLM 上下文窗口时，无法真正"一次通读全文"，需要先粗切成大块分批喂、或用滑动窗口并让 LLM 参考已切结果，这会削弱全局视角。
- 入库存两份 ：向量用「上下文说明 + 正文」编码以提升检索命中率，但检索命中后 喂给生成 LLM 的通常是原始正文 （上下文说明主要为检索服务）。
- LLM 与 Embedding 无需匹配 ：整个过程 LLM 产出文本、Embedding 消费文本，二者是文本接力、可自由搭配；真正需要同一模型/同一向量空间的，是"给 chunk 做 embedding"和"给 Query 做 embedding"这一对。

### 19.3.8 没有万能切法：按文档类型选择策略

综合前面的讨论，可以得到 chunking 最重要的一条原则：

> **没有"最优 chunking 方法"，只有"最适合这类文档的方法"。切分策略必须 content-aware（内容感知）。**

不同文档结构完全不同，硬用同一套策略必然有的场景好、有的场景差：

| 文档类型 | 结构特点 | 推荐切分方法 |
| --- | --- | --- |
| 论文 / 技术文档 | 有清晰章节、话题连贯 | 递归/结构切分：先按章节，超长再按段落/句子下钻 |
| FAQ / 问答 | 天然一问一答 | 按天然分隔符切，一条 Q&A 一个 chunk |
| 新闻 / 博客 | 话题可能跳变 | 段落切分 或 语义切分 |
| 合同 / 法律条款 | 按条款编号 | 按条款切，一条一个 chunk |
| 对话 / 聊天记录 | 按轮次 | 按发言轮次切 |
| 代码 | 按函数/类 | 按代码块切，别切在函数中间 |
| Markdown | 有  `#`  层级 | 按标题层级递归切 |
| 表格 | 结构化 | 整表一个 chunk，别拦腰切 |

选择切分策略的决策逻辑大致是：

![](附件资源/第19章%20RAG（Retrieval-Augmented%20Generation）/img_8.png)

工程上不必给每篇文档都写一套精细规则（维护成本太高），更务实的平衡是：

- 先分类 ：把文档分成结构化 / 半结构化 / 纯文本几大类。
- 每类配一个默认策略 ，而不是逐篇调参。
- 递归切分作为兜底 ：拿不准的、混杂的文档用递归切分（先大后小 + 字数上限），它是最稳健的通用默认。
- 只对高价值文档做精细化 ：核心知识库的关键文档才值得用 LLM 切分/语义切分精调。

最后，chunking 有两条本质原则值得记住：

![](附件资源/第19章%20RAG（Retrieval-Augmented%20Generation）/img_9.png)

![](附件资源/第19章%20RAG（Retrieval-Augmented%20Generation）/img_10.png)

其中"长度上限频繁触发"本身就是一个信号——它在提示你：这种文档选错了切分方法。

## 19.4 Tokenizer Splitter

使用 Tokenizer 来精确控制 Chunk 的 Token 数量：

```
from transformers import AutoTokenizer
tokenizer = AutoTokenizer.from_pretrained("BAAI/bge-base-zh-v1.5")
def split_by_tokens(text, max_tokens=512, overlap=50):
    tokens = tokenizer.encode(text)
    chunks = []
    start = 0
    while start < len(tokens):
        end = min(start + max_tokens, len(tokens))
        chunk_tokens = tokens[start:end]
        chunk_text = tokenizer.decode(chunk_tokens, skip_special_tokens=True)
        chunks.append(chunk_text)
        start = end - overlap  # 重叠
    return chunks
```

## 19.5 Embedding 与存储

在看代码之前，先澄清一个初学者最容易卡住的概念：

> **向量数据库里存的不只是向量，而是"向量 + 原始文本"一起存。检索时用向量算相似度，但返回给你的是当初一起存进去的原始文本——不是把向量"转回"文本。**

这一点非常关键，因为 **Embedding 是单向的、不可逆的**：从"文本 → 768 维向量"可以，但"向量 → 文本"做不到（768 个数字无法还原出原句）。所以每个 chunk 入库时，实际存的是一条包含三部分的记录：

| 字段 | 内容 | 作用 |
| --- | --- | --- |
| id | 唯一编号，如  `doc0_chunk1`  | 标识 |
| vector | 768 维向量 | ** 只用于算相似度、定位 ** |
| document（原文）+ metadata | chunk 原始文本、来源等 | ** 检索时返回给 LLM 用 ** |

![](附件资源/第19章%20RAG（Retrieval-Augmented%20Generation）/img_11.png)

也就是说，**向量的唯一作用是"当索引、找位置"，一旦定位到是哪几条 chunk，后面全程用的是文本，向量就退场了。** 下面的代码里， `collection.add(documents=all_chunks, ...)`  就是把原文和向量一起存入；检索时  `results['documents']`  返回的正是这些原始文本。

```
import chromadb
from chromadb.utils import embedding_functions
# 初始化
client = chromadb.PersistentClient(path="./chroma_db")
ef = embedding_functions.SentenceTransformerEmbeddingFunction(
    model_name="BAAI/bge-base-zh-v1.5"
)
collection = client.get_or_create_collection("knowledge_base", embedding_function=ef)
def index_documents(documents, metadatas=None):
    """将文档分块并存入向量数据库"""
    all_chunks = []
    all_ids = []
    all_metas = []
    for i, doc in enumerate(documents):
        chunks = split_by_tokens(doc, max_tokens=512, overlap=50)
        for j, chunk in enumerate(chunks):
            all_chunks.append(chunk)
            all_ids.append(f"doc{i}_chunk{j}")
            all_metas.append({"doc_id": i, "chunk_id": j})
    collection.add(
        documents=all_chunks,
        ids=all_ids,
        metadatas=all_metas
    )
    print(f"已索引 {len(all_chunks)} 个 Chunk")
```

## 19.6 Retriever（检索器）

```
def retrieve(query, n_results=5):
    """检索最相关的 Chunk"""
    results = collection.query(
        query_texts=[query],
        n_results=n_results
    )
    return results['documents'][0], results['metadatas'][0]
# 测试
docs, metas = retrieve("什么是 Transformer？")
for doc, meta in zip(docs, metas):
    print(f"[Doc {meta['doc_id']}, Chunk {meta['chunk_id']}]")
    print(doc[:100])
    print()
```

## 19.7 Reranker（重排序）

向量检索召回的文档可能不够精确，Reranker 对召回结果重新排序：

![](附件资源/第19章%20RAG（Retrieval-Augmented%20Generation）/img_12.png)

**为什么会有 Reranker？根源在于向量检索为了"快"牺牲了"准"。** 向量检索用的是 **Bi-Encoder（双编码器）**：Query 和 Document 是**分开、独立**编码成向量的，编码时两边从没"见过面"——给文档编码时并不知道未来用什么 Query 来查，各自被压缩成一个固定长度向量（如 768 维），大量细节在压缩中丢失。用两个"各自压缩过的向量"算相似度，只能得到**粗略的相关性估计**，所以 Top-K 里常混进"向量看着像、其实不相关"的文档。

而 Reranker 用的是 **Cross-Encoder（交叉编码器）**：把  `[Query + Document]`  拼成一个序列送进模型，让两段文本在模型内部**逐词交互、直接判断相关性**，准得多——但代价是**极慢**（每个  `[Query+Doc]`  组合都要完整跑一遍模型，无法对百万文档全跑）。于是把两者串成**两阶段检索**，各取所长：

- 第一阶段（召回 / Recall） ：Bi-Encoder 向量检索从 百万文档 里快速捞出 Top-50~100 候选，目标是"别把相关的漏掉"（高召回），允许有噪声。
- 第二阶段（精排 / Rerank） ：Reranker（Cross-Encoder）只对这几十个候选逐一精细打分、重新排序，选出真正最相关的 Top-5 交给 LLM。因为只算几十次，慢也能接受。

一个类比：**Bi-Encoder 像用关键词从图书馆几百万本书里快速筛出 100 本"可能相关"的**（只看了书名标签，快但粗）；**Reranker 像馆员把这 100 本真的翻开、对着你的问题逐本判断，挑出最对口的 5 本**（慢但准）——你不会让馆员翻遍全馆，但翻 100 本可行，这就是两阶段的价值。

Reranker 通常是一个 Cross-Encoder 模型：

```
from sentence_transformers import CrossEncoder
reranker = CrossEncoder("BAAI/bge-reranker-base")
def rerank(query, documents, top_k=5):
    """对检索结果重新排序"""
    pairs = [[query, doc] for doc in documents]
    scores = reranker.predict(pairs)
    ranked = sorted(zip(scores, documents), reverse=True)
    return [doc for _, doc in ranked[:top_k]]
```

| 方法 | 速度 | 精度 |
| --- | --- | --- |
| 向量检索（Bi-Encoder） | 快 | 中 |
| Reranker（Cross-Encoder） | 慢 | 高 |
| 两阶段（先召回再重排） | 中 | 高 |

**Cross-Encoder 到底怎么"判断相关不相关"？** 一句话概括：它把  `[Query + Document]`  拼成一个序列送进模型，让两段文本在内部**逐词交互、充分交融**，最后输出一个**相关性分数**；再按分数从高到低重排。它的判断能力是用带标签的数据训练出来的—— `(Query, 相关文档) → 高分` 、 `(Query, 不相关文档) → 低分` 。这正是 Bi-Encoder（Query 与 Document 分开独立编码、词与词从没跨段交互）做不到的细粒度匹配。

> 这里的"拼接输入、Self-Attention 逐词交互、取  `[CLS]`  表示接打分头、句对分类训练"等内部机制，属于 BERT / 句对模型的细节，本书不再展开。想深入理解 Cross-Encoder 为什么能这样判断相关性，可参阅笔者的《BERT》一书（Self-Attention、[CLS] 表示、句对分类等章节）。

顺带解释它为什么慢：每个  `[Query+Doc]`  组合都要完整跑一遍模型，而 Bi-Encoder 只需查一次预存向量——因此 Cross-Encoder 只能用在"精排少量候选"这一步。

## 19.8 Prompt 设计

```
def build_prompt(query, retrieved_docs):
    context = "\n\n".join([f"[文档{i+1}]\n{doc}" for i, doc in enumerate(retrieved_docs)])
    prompt = f"""请根据以下参考文档回答问题。如果文档中没有相关信息，请说"根据提供的文档，无法回答此问题"。
参考文档：
{context}
问题：{query}
回答："""
    return prompt
```

## 19.9 完整 RAG 系统

```
import requests
def rag_answer(query, n_retrieve=20, n_rerank=5):
    # Step 1: 检索
    docs, _ = retrieve(query, n_results=n_retrieve)
    # Step 2: 重排序
    reranked_docs = rerank(query, docs, top_k=n_rerank)
    # Step 3: 构建 Prompt
    prompt = build_prompt(query, reranked_docs)
    # Step 4: 调用 LLM（以 Ollama 为例）
    response = requests.post(
        "http://localhost:11434/api/generate",
        json={"model": "qwen2:7b", "prompt": prompt, "stream": False}
    )
    return response.json()["response"]
# 使用
answer = rag_answer("Transformer 的 Self-Attention 是如何计算的？")
print(answer)
```

## 19.10 RAG 的评估

前面讲了很多 chunking、检索、Rerank 的方法。但一个关键问题是：**换了一种切分方案（或改了 Embedding、Prompt），怎么知道到底是变好了还是变差了？** 不能靠感觉，要靠指标。

### 19.10.1 核心思想：评估的是"下游效果"，不是切分本身

Chunking 本身没有独立的"对错"——它的好坏最终体现在**检索准不准、回答对不对**。所以评估要分层进行：

![](附件资源/第19章%20RAG（Retrieval-Augmented%20Generation）/img_13.png)

### 19.10.2 第一层：检索层评估（最直接、性价比最高）

先建一个**测试集**：一批"问题 → 正确答案应该来自哪个原文片段"的标注对：

```
Q1: "Transformer 为什么要除以 √dk?" → 正确来源: 第6章 "Scaled Dot-Product" 那段
Q2: "BERT 用什么预训练任务?"        → 正确来源: 第12章 "MLM 和 NSP" 那段
...（通常几十到几百条）
```

然后对**同一测试集**，分别用"方案 A"和"方案 B"建库、检索，对比这几个指标：

| 指标 | 含义 | 关注点 |
| --- | --- | --- |
| ** Recall@K ** | Top-K 里有没有召回到正确来源 | 最重要——漏召回是致命的 |
| ** Precision@K ** | Top-K 里有多少是真正相关的 | 噪声多不多 |
| ** MRR ** | 正确结果排在第几位（越靠前越好） | 排序质量 |
| ** NDCG ** | 综合考虑相关性和排名位置 | 更精细的排序质量 |

![](附件资源/第19章%20RAG（Retrieval-Augmented%20Generation）/img_14.png)

这是验证两次切分优劣**最核心**的方法——同样的问题、同样的 Embedding 模型，只有切分不同，谁的检索指标高谁就更好。

### 19.10.3 第二层：回答层评估（端到端）

检索准不代表最终答案就好（还受 Prompt、LLM 影响），所以再看完整 RAG 输出的质量：

| 指标 | 含义 | 工具 |
| --- | --- | --- |
| ** Faithfulness（忠实度） ** | 答案是否基于检索内容，有没有幻觉 | RAGAS |
| ** Answer Relevance ** | 答案是否切题 | RAGAS |
| ** Context Precision ** | 检索到的上下文是否都有用 | RAGAS |
| ** Context Recall ** | 检索到的上下文是否足够回答 | RAGAS |

现在有现成工具做这类评估，如 **RAGAS**、**TruLens**、**LlamaIndex Evaluation**——把两套方案的 RAG 输出丢进去，它自动打分对比。

### 19.10.4 第三层：线上评估（最真实，成本最高）

- A/B 测试 ：一部分用户用方案 A、一部分用方案 B，比点击率、满意度、"有帮助"点赞率。
- 人工盲评 ：让人对两套方案的答案盲评打分。

### 19.10.5 关键：控制变量

验证"这次切分比上次好"时，**必须只改切分，其他全部固定**，否则分不清效果变化到底是谁的功劳：

![](附件资源/第19章%20RAG（Retrieval-Augmented%20Generation）/img_15.png)

### 19.10.6 最小可行流程

如果只是想快速判断"这次调整有没有用"，最省事的流程：

![](附件资源/第19章%20RAG（Retrieval-Augmented%20Generation）/img_16.png)

**一个测试集 + Recall@K + MRR，就能让"切分好不好"从"凭感觉"变成"有数字"。** 这是最低成本、最值得先做的一步。

### 19.10.7 测试集是评估的地基

上面所有评估都依赖一个"问题 → 正确来源"的测试集，它的构建方式：

- 人工标注 ：最准，但费时。
- 从历史 QA 日志反推 ：如果有线上问答记录。
- 用强 LLM 辅助生成 ：“问题 + 对应原文段落”，再人工抽检。

测试集一旦建好就能**反复复用**——以后每次调切分、换 Embedding、改 Prompt，都用它量化对比。这是 RAG 工程化的基础设施。

> **一句话总结**：切分好不好，不看切分本身，看它带来的下游效果。做法是建一个"问题→正确来源"的测试集，**固定其他所有变量、只换切分方案**，对比 Recall@K / MRR（检索层）和 Faithfulness / Answer Relevance（回答层）。指标高的那个方案就是更好的。

## 19.11 RAG 的常见问题与解决方案

| 问题 | 原因 | 解决方案 |
| --- | --- | --- |
| 检索不到相关文档 | Chunk 太大/太小 | 调整 Chunk Size |
| 答案不准确 | 检索文档不相关 | 加 Reranker |
| 答案不完整 | 信息分散在多个 Chunk | 增加 n_results |
| 幻觉 | LLM 忽略了文档 | 改进 Prompt |
| 速度慢 | 检索+重排+生成 | 缓存、异步 |

## 本章总结

![](附件资源/第19章%20RAG（Retrieval-Augmented%20Generation）/img_17.png)

RAG 的核心价值：

> **让 LLM 基于可信的外部知识回答问题，减少幻觉，支持知识更新。**

## 本章思考题

- Chunk Size 太小和太大分别会导致什么问题？
- 为什么两阶段检索（向量召回 + Reranker 重排）比单阶段效果好？
- 如果用户的问题需要综合多个文档的信息，RAG 应该如何处理？
- RAG 和 Fine-tuning 各有什么优缺点？什么时候用哪个？

## 下一章预告

下一章我们进入 **第六篇：实战**。

我们将从零开始：

- 用 Pytorch 实现一个完整的 Transformer
- 训练一个简单的 GPT
- 实现一个完整的 RAG 系统

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484807&idx=1&sn=24cb4a5c46ddabca3785df2c2b450397&chksm=fa59b1f5cd2e38e37aa26911c7aeb54bdb4a973a1fd6cc6af67fe02cd767f7bf933a7ffcf836
