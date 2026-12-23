---
source_url: "https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484747&idx=1&sn=0b69913a23e5155da90870730fac0631&chksm=fa59b139cd2e382fbd1154b912810e7d9935eefa23efc773ecfdcd5e29f78ae7208aa3a3e2c5"
title: "Transformer与大语言模型：第17章 Embedding Model"
account: "怒江小屋"
published_at: "2026-10-15 18:55:00"
saved_at: "2026-12-13 13:13:23"
sync_id: "art_779e961b73eb4e0eb851f1904359a576"
parse_status: "ok"
---

# Transformer与大语言模型：第17章 Embedding Model

# 第17章 Embedding Model

> **本章目标：**
> 理解 Embedding Model 和 LLM 的本质区别，以及 BGE、E5、GTE 等模型是如何训练的。

## 本章目录

- 17.1 Embedding Model 是什么？
- 17.2 Embedding Model vs LLM
- 17.3 为什么用 Encoder-Only？
- 17.4 为什么原始 BERT 不适合做 Sentence Embedding？
- 17.5 对比学习（Contrastive Learning）
- 17.6 从 Token 向量到句子向量：Pooling 策略
- 17.7 为什么 Embedding 需要 L2 归一化？
- 17.8 对称检索 vs 非对称检索
- 17.9 主流 Embedding Model
- 17.10 Embedding Model 的评测
- 17.11 使用 Embedding Model
- 17.12 Embedding 的维度与质量
- 本章总结
- 本章思考题
- 下一章预告

## 17.1 Embedding Model 是什么？

Embedding Model 的任务是：

> **把一段文本映射到一个固定维度的向量，使得语义相近的文本，向量也相近。**

![](附件资源/Transformer与大语言模型：第17章%20Embedding%20Model/img_1.png)

向量之间的距离：

```apache
cos(向量1, 向量3) = 0.92  ← 语义相近（都是水果）
cos(向量1, 向量2) = 0.31  ← 语义不同（苹果的不同含义）
```

## 17.2 Embedding Model vs LLM

| 特性 | Embedding Model | LLM |
| --- | --- | --- |
| 架构 | Encoder-Only | Decoder-Only |
| 输出 | 固定维度向量 | Token 序列 |
| 任务 | 语义表示 | 文本生成 |
| 代表 | BGE, E5, GTE | GPT, Qwen, Llama |
| 参数量 | 小（100M-1B） | 大（7B-700B） |
| 推理速度 | 快 | 慢 |
| 用途 | 检索、聚类 | 对话、生成 |

## 17.3 为什么用 Encoder-Only？

Embedding Model 需要的是：

> **对整个句子的全局理解。**

Encoder 的双向 Attention 可以让每个 Token 同时看左右，更好地理解整个句子。

Decoder 的单向 Attention 只能看左边，不适合做全局理解。

![](附件资源/Transformer与大语言模型：第17章%20Embedding%20Model/img_2.png)

## 17.4 为什么原始 BERT 不适合做 Sentence Embedding？

很多人第一次做 Embedding 会想：BERT 不是很强的语义理解模型吗？直接取它的  `[CLS]`  向量，或者把所有 token 向量做平均（mean pooling），不就得到句向量了吗？

实践证明，这样做效果很差——在语义相似度（STS）基准上，**原始 BERT 的句向量甚至可能不如更早的 GloVe 平均词向量**（这是 Sentence-BERT 论文中一个著名结论）。原因主要有四个。

### 17.4.1 预训练目标不是"句子表示"

BERT 的预训练任务是 **MLM（掩码语言模型）** 和 **NSP（下一句预测）**：

- MLM 是"根据上下文预测被遮住的词"，它优化的是 每个 token 的上下文表示 ，而不是 整句的语义压缩表示 。
-  `[CLS]`  在预训练时只被 NSP 用来判断"两句话是不是相邻"，这是一个非常粗糙的二分类信号， 并没有被训练成"能代表整句语义"的向量 。

所以直接拿  `[CLS]`  当句向量，等于用一个"为别的任务训练出来的副产品"，去做它从没被训练过的事。

### 17.4.2 向量空间没有对齐：各向异性（Anisotropy）

BERT 从来没有被告知"语义相近的句子向量要靠近、不同的要远离"。结果它输出的向量空间存在严重的 **各向异性（anisotropy）**——所有句子的向量都挤在一个狭窄的锥形区域里：

![](附件资源/Transformer与大语言模型：第17章%20Embedding%20Model/img_3.png)

这导致**任意两个句子的余弦相似度都偏高**（哪怕语义完全无关），相似度失去了区分能力。

### 17.4.3 朴素 pooling 方式都不理想

| 做法 | 问题 |
| --- | --- |
| 取  `[CLS]`  向量 | 只被 NSP 弱监督过，语义表达能力弱 |
| 对所有 token 向量做 mean pooling | 受各向异性影响，句间区分度低 |

### 17.4.4 计算方式不适合大规模检索

原始 BERT 做句子对相似度的标准用法是 **Cross-encoder**：把两句话拼在一起  `[CLS] 句A [SEP] 句B [SEP]`  一起过模型。效果好，但比较 N 个句子两两相似度需要

![](附件资源/Transformer与大语言模型：第17章%20Embedding%20Model/img_4.png)

次前向推理，**无法预先算好向量、无法建索引**。

而 Embedding / 检索场景需要的是 **Bi-encoder（双塔）**：每句话**独立**编码成固定向量，存进向量库，检索时只算一次 query 向量再做近邻搜索。

![](附件资源/Transformer与大语言模型：第17章%20Embedding%20Model/img_5.png)

### 17.4.5 所以现代 Embedding Model 做了两件事

针对上面的问题，现代 Embedding Model（Sentence-BERT、SimCSE，以及 BGE、E5、GTE）本质上还是 BERT 类 Encoder，但**换了使用方式和训练目标**：

![](附件资源/Transformer与大语言模型：第17章%20Embedding%20Model/img_6.png)

用一句话总结：

> **原始 BERT 是为"理解每个词"训练的，不是为"用一个向量代表整句语义"训练的。它的  `[CLS]`  / mean 向量既没有语义对齐（各向异性），也不是为独立编码检索设计的，所以必须通过对比学习重新训练成 Embedding Model 才好用。**

而这里提到的"对比学习"，正是下一节的核心。

## 17.5 对比学习（Contrastive Learning）

现代 Embedding Model 使用**对比学习**来训练：

![](附件资源/Transformer与大语言模型：第17章%20Embedding%20Model/img_7.png)

**损失函数（InfoNCE Loss）**：

![](附件资源/Transformer与大语言模型：第17章%20Embedding%20Model/img_8.png)

其中：

- ![](附件资源/Transformer与大语言模型：第17章%20Embedding%20Model/img_9.png) ：query 向量
- ![](附件资源/Transformer与大语言模型：第17章%20Embedding%20Model/img_10.png) ：正样本向量
- ![](附件资源/Transformer与大语言模型：第17章%20Embedding%20Model/img_11.png) ：所有样本（包括负样本）
- ![](附件资源/Transformer与大语言模型：第17章%20Embedding%20Model/img_12.png) ：温度参数

### 17.5.1 正样本从哪来？

| 来源 | 方法 | 质量 |
| --- | --- | --- |
| 搜索日志 | (query, 用户点击的文档) | 高 |
| 问答对 | (问题, 答案) | 高 |
| 平行语料 | (中文句, 英文翻译) | 中 |
| 数据增强 | (原句, dropout后的同一句) | 低但免费 |
| NLI 数据集 | (前提, 蕴含) | 高 |

### 17.5.2 负样本的构造方法

负样本的质量**直接决定**模型质量。构造方法从简单到复杂：

**方法一：In-batch Negatives（最常用）**

同一 batch 内其他样本的正样本就是负样本：

```makefile
Batch:
  (q1, p1+)   ← q1 的正样本是 p1+
  (q2, p2+)   ← q2 的正样本是 p2+
  (q3, p3+)   ← q3 的正样本是 p3+
对于 q1：
  正样本 = p1+
  负样本 = p2+, p3+（batch内其他正样本）
```

Batch=1024 时，每个样本自动获得 1023 个负样本，零成本。

**方法二：Hard Negatives（困难负样本）**

用 BM25 或旧版本模型检索出"看起来相关但实际不匹配"的文档：

```javascript
Query: "如何训练 Transformer"
Easy negative: "今天天气不错"          ← 太简单，模型轻松区分
Hard negative: "如何部署 Transformer"   ← 有难度，迫使模型学习精细差异
```

Hard negatives 比随机负样本有效得多，因为它们迫使模型关注**细粒度语义差异**。

**方法三：Cross-batch Negatives**

维护一个动态队列，存储之前 batch 的 Embedding，扩大负样本数量。MoCo 风格。

### 17.5.3 假负样本（False Negatives）怎么办？

一个真实的风险：随机选的"负样本"可能语义上和 query 是相关的。

```javascript
Query: "苹果是水果"
"负样本": "香蕉是水果"  ← 语义其实很相近！
```

解决方案：

| 策略 | 做法 |
| --- | --- |
| ** 大 batch ** | Batch 越大，假负样本的影响被稀释 |
| ** 温度参数 τ ** | 较高的 τ 让模型对假负样本更宽容 |
| ** 去重过滤 ** | 训练数据中移除高相似度的"负样本" |
| ** 人工标注 ** | 高质量数据集明确标注正/负，如 MS MARCO |

> BGE-M3 的论文花了大量篇幅讨论训练数据构造，说明负样本策略是 Embedding Model 质量的关键因素之一。

### 17.5.4 温度参数 τ 的作用

InfoNCE 损失里的 （温度）看起来不起眼，却对训练效果影响很大。它出现在指数的分母上：

控制的是相似度分布的"尖锐程度"——和第14章 GPT 采样里的 Temperature 是同一个数学思想：

|  | 效果 | 影响 |
| --- | --- | --- |
| ** 小 ** （如 0.01~0.05） | 相似度差距被放大，分布尖锐 | 模型对难负样本更敏感，梯度集中在最难区分的样本上 |
| ** 大 ** （如 0.5~1.0） | 相似度差距被压平，分布平滑 | 对所有负样本一视同仁，对假负样本更宽容 |

直觉： 越小，模型越"斤斤计较"——哪怕正负样本相似度只差一点，也会被放大成巨大的 loss，逼模型学会精细区分。但  太小也危险：如果训练数据里有假负样本（本该是正样本却被当负样本），过小的  会让模型死磕这些错误标签，反而受损。

实践中  通常取 **0.05 左右**，是精细区分和鲁棒性之间的平衡点。

## 17.6 从 Token 向量到句子向量：Pooling 策略

这是 Embedding Model 一个容易被忽略但至关重要的步骤。

Encoder 处理完一个句子后，输出的是**每个 Token 的向量**，形状是  `[seq_len, d_model]` 。但我们要的是**一个**代表整句话的向量  `[d_model]` 。怎么从"一堆 Token 向量"变成"一个句子向量"？这一步叫 **Pooling（池化）**。

![](附件资源/Transformer与大语言模型：第17章%20Embedding%20Model/img_13.png)

主要有三种策略：

### 17.6.1 CLS Pooling

直接取  `[CLS]`  位置的向量作为句子表示（BERT 原生做法）。

```ini
sentence_vec = last_hidden_state[:, 0, :]  # 取第0个Token（[CLS]）
```

- 优点 ：简单，  `[CLS]`  本就是为汇聚全局信息设计的（第12章）
- 缺点 ：原始 BERT 的  `[CLS]`  未经句子级优化，质量往往不如 Mean Pooling

### 17.6.2 Mean Pooling（最常用）

对所有 Token 的向量取平均：

```ini
sentence_vec = last_hidden_state.mean(dim=1)  # 对seq维度取平均
```

- 优点 ：利用了所有 Token 的信息，不依赖单个位置，实践中通常效果最好
- 注意 ：要排除 padding 位置（用 attention mask 加权平均，只对真实 Token 求平均）

这也是 17.10 节代码里用的方法，也是 BGE、GTE 等主流模型的默认选择。

### 17.6.3 Last-token Pooling

取最后一个 Token 的向量。主要用于 **Decoder-based Embedding 模型**（如 e5-mistral-7b、gte-Qwen2）——因为 Decoder 是单向的，只有最后一个 Token 通过 Causal Attention "看过"了整个句子。

```ini
sentence_vec = last_hidden_state[:, -1, :]  # 取最后一个Token
```

| Pooling | 适用架构 | 说明 |
| --- | --- | --- |
| CLS | Encoder（BERT类） | 取  `[CLS]`  ，需微调 |
| Mean | Encoder（BERT类） | 取平均，最常用，效果稳定 |
| Last-token | Decoder（GPT类） | 取最后一个，因单向注意力只有它看过全句 |

## 17.7 为什么 Embedding 需要 L2 归一化？

得到句子向量后，几乎所有 Embedding Model 都会做一步 **L2 归一化**——把向量除以自己的模长，变成单位向量：

![](附件资源/Transformer与大语言模型：第17章%20Embedding%20Model/img_14.png)

```ini
embeddings = embeddings / embeddings.norm(dim=-1, keepdim=True)
```

为什么要做这一步？两个关键原因：

**原因一：让余弦相似度 = 点积，检索更快**

余弦相似度公式是：

![](附件资源/Transformer与大语言模型：第17章%20Embedding%20Model/img_15.png)

如果

![](附件资源/Transformer与大语言模型：第17章%20Embedding%20Model/img_16.png)

、

![](附件资源/Transformer与大语言模型：第17章%20Embedding%20Model/img_17.png)

都已经归一化（

![](附件资源/Transformer与大语言模型：第17章%20Embedding%20Model/img_18.png)

），那么：

![](附件资源/Transformer与大语言模型：第17章%20Embedding%20Model/img_19.png)

向量数据库检索几百万个向量时，**点积比"点积再除以两个模长"快得多**。归一化后，检索只需算点积（甚至用矩阵乘法批量算），大幅提速。

**原因二：只比较方向，不受长度干扰**

归一化把所有向量放到**单位球面**上，长度信息被抹掉，相似度只取决于**方向（语义）**。

```javascript
"好" 和 "非常非常好"
→ 语义方向相近，但没归一化时后者向量可能更长
→ 归一化后长度都是1，只比较语义方向，更公平
```

> 💡 这也是为什么第 17.10 节代码里，Mean Pooling 之后紧跟一步  `/ norm` ——归一化是 Embedding 的标准收尾步骤。

## 17.8 对称检索 vs 非对称检索

有些 Embedding 模型（如 E5、BGE）在使用时需要给输入加上  `query:`  或  `passage:`  前缀，这背后其实是检索场景的一个重要区分：**对称检索**和**非对称检索**。

**对称检索（Symmetric）**：两边是同类文本，地位对等。

```css
句子A: "如何学习 Python"
句子B: "怎样入门 Python"
→ 找相似句子、去重、聚类
```

**非对称检索（Asymmetric）**：一边是短 query，一边是长 document，两者分布差异大。

```javascript
query:   "Python 怎么学"（短、口语、疑问）
passage: "Python 是一门易学的编程语言，初学者可以从..."（长、陈述、正式）
→ 用短问题找长答案，这是 RAG 的典型场景
```

因为 query 和 passage 的语言风格、长度差异很大，一些模型（如 E5、BGE）会用**不同的前缀**告诉模型"这是 query"还是"这是待检索的文档"，让模型对两者分别编码：

```ini
query_emb   = model.encode("query: Python 怎么学")
passage_emb = model.encode("passage: Python 是一门...")
```

> ⚠️ **实际使用的常见坑**：如果模型要求加前缀，你却忘了加，检索质量会明显下降。用任何 Embedding 模型前，先查它的文档确认是否需要前缀、是对称还是非对称设计。

## 17.9 主流 Embedding Model

### 17.9.1 BGE（BAAI General Embedding）

北京智源研究院（BAAI）发布，中文效果最好之一。

```diff
模型系列:
- bge-small-zh: 33M 参数，512维
- bge-base-zh: 102M 参数，768维
- bge-large-zh: 326M 参数，1024维
- bge-m3: 多语言，支持8192 Token
```

特点：

- 支持中英文
- 支持多种检索模式（dense, sparse, multi-vector）
- BGE-M3 支持超长文本

### 17.9.2 E5（Text Embeddings by Weakly-Supervised Contrastive Pre-training）

微软发布，使用弱监督对比学习。

```diff
模型系列:
- e5-small: 33M 参数
- e5-base: 110M 参数
- e5-large: 335M 参数
- e5-mistral-7b: 7B 参数（基于 Mistral）
```

特点：

- 输入需要加前缀：  `query:`  或  `passage:`
- 大模型版本效果很好

### 17.9.3 GTE（General Text Embeddings）

阿里巴巴发布。

```diff
模型系列:
- gte-small: 33M 参数
- gte-base: 110M 参数
- gte-large: 335M 参数
- gte-Qwen2-7B: 7B 参数（基于 Qwen2）
```

### 17.9.4 Jina Embeddings

Jina AI 发布，支持超长文本（8192 Token）。

## 17.10 Embedding Model 的评测

MTEB（Massive Text Embedding Benchmark）是最权威的 Embedding 评测基准：

| 任务类型 | 说明 | 例子 |
| --- | --- | --- |
| Retrieval | 检索 | 给定 query，找相关文档 |
| STS | 语义相似度 | 判断两句话是否相似 |
| Classification | 分类 | 情感分析 |
| Clustering | 聚类 | 把相似文本聚在一起 |
| Reranking | 重排序 | 对检索结果重新排序 |

## 17.11 使用 Embedding Model

```python
# 使用 Hugging Face 加载 BGE
from transformers import AutoTokenizer, AutoModel
import tensorflow as tf
import numpy as np
model_name = "BAAI/bge-base-zh-v1.5"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModel.from_pretrained(model_name)
def get_embeddings(texts, batch_size=32):
    all_embeddings = []
    for i in range(0, len(texts), batch_size):
        batch = texts[i:i+batch_size]
        encoded = tokenizer(
            batch,
            padding=True,
            truncation=True,
            max_length=512,
            return_tensors='pt'
        )
        import torch
        with torch.no_grad():
            output = model(**encoded)
        # Mean Pooling
        embeddings = output.last_hidden_state.mean(dim=1)
        # L2 归一化
        embeddings = embeddings / embeddings.norm(dim=-1, keepdim=True)
        all_embeddings.append(embeddings.numpy())
    return np.concatenate(all_embeddings, axis=0)
# 计算相似度
texts = [
    "苹果是一种水果",
    "香蕉也是水果",
    "苹果公司发布了新产品"
]
embeddings = get_embeddings(texts)
# 余弦相似度
def cosine_similarity(a, b):
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))
print(cosine_similarity(embeddings[0], embeddings[1]))  # 高（都是水果）
print(cosine_similarity(embeddings[0], embeddings[2]))  # 低（不同含义）
```

## 17.12 Embedding 的维度与质量

| 维度 | 优点 | 缺点 |
| --- | --- | --- |
| 小（256-512） | 存储小，检索快 | 信息损失多 |
| 大（1024-3072） | 信息丰富 | 存储大，检索慢 |

### 17.12.1 Matryoshka（套娃）表示学习

传统做法下，你必须在训练前就定死维度——想要 512 维和 1024 维得训两个模型。

**Matryoshka Representation Learning（MRL，套娃表示学习）** 解决了这个问题：一个模型输出一个高维向量（如 1024 维），但训练时特意让**前面的维度就能独立表达完整语义**。

```css
一个 1024 维向量：
[■■■■■■■■ ... ■■■■]
 └─前256维─┘             ← 单独取前256维，也能用！质量尚可
 └────前512维────┘        ← 取前512维，质量更好
 └────────全1024维───────┘ ← 全取，质量最好
```

就像俄罗斯套娃——大娃套小娃，每一层单独拿出来都是完整的。

**好处**：一次训练，部署时可按需截断。存储紧张就用前 256 维，追求精度就用全部 1024 维，无需重新训练。

> 💡 训练技巧：MRL 在损失函数里同时对多个前缀长度（256、512、768、1024…）计算对比损失并加权求和，迫使模型把最重要的语义信息"挤"到前面的维度里。

> 📌 **Bi-Encoder 预告**：本章的 Embedding Model 属于 **Bi-Encoder（双塔）**——query 和文档**分别独立**编码成向量，再算相似度。它快（文档向量可以提前算好存库），但因为两者从不"见面"，精度有上限。下一章 RAG 里会遇到 **Cross-Encoder（Reranker）**——把 query 和文档**拼在一起**送进模型，精度更高但慢。实际 RAG 常用"Bi-Encoder 粗筛 + Cross-Encoder 精排"两阶段策略。

## 本章总结

![](附件资源/Transformer与大语言模型：第17章%20Embedding%20Model/img_20.png)

## 本章思考题

- 为什么 Embedding Model 通常比 LLM 小得多？
- 对比学习中，负样本的质量为什么很重要？温度参数 τ 如何影响训练？
- Encoder 输出的是每个 Token 的向量，如何得到一个句子向量？三种 Pooling 各适合什么架构？
- 如果用 LLM（Decoder-Only）做 Embedding，应该取哪个位置的向量？为什么？
- 为什么 Embedding 向量通常需要 L2 归一化？它和检索速度有什么关系？
- 对称检索和非对称检索有什么区别？为什么 E5 要给输入加前缀？
- Matryoshka（MRL）如何做到"一个模型支持多种维度"？

## 下一章预告

下一章我们讲 **向量数据库**。

Chroma、FAISS、Milvus 是如何存储和检索向量的？HNSW 算法是什么？

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484747&idx=1&sn=0b69913a23e5155da90870730fac0631&chksm=fa59b139cd2e382fbd1154b912810e7d9935eefa23efc773ecfdcd5e29f78ae7208aa3a3e2c5
