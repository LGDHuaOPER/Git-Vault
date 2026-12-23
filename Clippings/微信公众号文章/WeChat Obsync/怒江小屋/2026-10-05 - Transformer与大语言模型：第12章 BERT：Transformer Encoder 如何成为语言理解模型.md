---
source_url: "https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484470&idx=1&sn=d4774a3df4297630d84319735f4a5629&chksm=fa59b044cd2e39528fb9555d68ae6c6bf7202dd7ce9031759fb9ce35449a51b91301971c17c9"
title: "Transformer与大语言模型：第12章 BERT：Transformer Encoder 如何成为语言理解模型"
account: "怒江小屋"
published_at: "2026-10-05 21:03:00"
saved_at: "2026-12-13 13:10:08"
sync_id: "art_eacc8e0801ab4ff3928ffaf7b21b34aa"
parse_status: "ok"
---

# Transformer与大语言模型：第12章 BERT：Transformer Encoder 如何成为语言理解模型

# 第12章 BERT：Transformer Encoder 如何成为语言理解模型

> **本章目标**
> 学完本章，你不需要记住 BERT 的所有实现细节，但应该能够回答：
> - BERT 为什么出现？
> - BERT 到底解决了什么问题？
> - BERT 和 Transformer Encoder 是什么关系？
> - BERT 到底能做什么？
> - 为什么 BERT 能够理解上下文？
> - BERT 和 GPT 有什么不同？
> - BERT 与 Embedding、RAG 又有什么关系？本章只建立完整的 BERT 认知框架。MLM、CLS、Sentence-BERT、Embedding、预训练和源码实现等深入内容，将在后续专门的 BERT 专题中展开。

## 本章目录

- 12.1 为什么需要 BERT？
- 12.2 BERT 是什么？
- 12.3 BERT 到底能做什么？
- 12.4 BERT 与 Transformer Encoder 是什么关系？
- 12.5 为什么 BERT 能理解上下文？
- 12.6 为什么 BERT 是"双向"的？
- 12.7  `[CLS]`  在 BERT 中有什么用？
- 12.8 BERT 是如何训练的？
- 12.9  `[MASK]`  是 Transformer 必须的吗？
- 12.10 BERT 与 GPT 的关系
- 12.11 BERT 与 Embedding、RAG 的关系
- 12.12 BERT 的位置：从语言表示到现代 AI
- 12.13 本章不深入哪些内容？
- 本章总结
- 本章思考题
- 下一章预告

## 12.1 为什么需要 BERT？

在学习 BERT 之前，先思考一个问题：

> **为什么我们不能直接把一个词转换成一个固定向量？**

例如：

```
bank
```

在：

```css
I deposited money in the bank.
```

中表示"银行"。

而：

```nginx
I sat on the river bank.
```

中表示"河岸"。

如果我们使用传统的静态词向量：

```nginx
bank → 一个固定向量
```

那么无论  `bank`  出现在哪个句子中，它的基础表示都相同。

但人类理解语言时，会根据上下文判断一个词的具体含义。

因此我们真正希望得到的是：

```nginx
Token + 上下文
       ↓
上下文相关的向量
```

即：

同一个 Token 在不同上下文中，可以得到不同的表示

这就是 BERT 要解决的核心问题之一。

## 12.2 BERT 是什么？

BERT 的全称是：

> **Bidirectional Encoder Representations from Transformers**

即：

> **基于 Transformer 的双向编码器表示模型。**

BERT 由 Google 于 2018 年提出。

理解 BERT 最重要的一句话是：

> **BERT 的核心不是直接生成文本，而是把输入文本编码成包含上下文语义的向量表示。**

可以把 BERT 看成一个**文本理解器 / 文本编码器**。

其基本过程是：

![](附件资源/Transformer与大语言模型：第12章%20BERT：Transformer%20Encoder%20如何成为语言理解模型/img_1.png)

BERT 的输出通常不是一个答案，而是一组 Hidden States：

![](附件资源/Transformer与大语言模型：第12章%20BERT：Transformer%20Encoder%20如何成为语言理解模型/img_2.png)

其中每一个

![](附件资源/Transformer与大语言模型：第12章%20BERT：Transformer%20Encoder%20如何成为语言理解模型/img_3.png)

都表示一个 Token 在当前上下文中的语义表示。

## 12.3 BERT 到底能做什么？

这是理解 BERT 最重要的问题。

BERT 本身更像一个 NLP Backbone，而不是一个最终业务应用。

它负责：理解上下文，产生高质量的语言表示。然后根据具体任务，在 BERT 后面连接不同的任务头。

![](附件资源/Transformer与大语言模型：第12章%20BERT：Transformer%20Encoder%20如何成为语言理解模型/img_4.png)

### 12.3.1 文本分类

例如：

```
这家餐厅非常好吃，服务也很好。
```

可以：

![](附件资源/Transformer与大语言模型：第12章%20BERT：Transformer%20Encoder%20如何成为语言理解模型/img_5.png)

因此 BERT 可以用于情感分析、新闻分类、用户意图识别、垃圾文本检测等。

### 12.3.2 命名实体识别

例如：

```
马云在杭州创办了阿里巴巴。
```

BERT 可以产生每个 Token 的上下文表示，再进行 Token 级分类：

```
马云       → PERSON
杭州       → LOCATION
阿里巴巴   → ORGANIZATION
```

这里使用的是

![](附件资源/Transformer与大语言模型：第12章%20BERT：Transformer%20Encoder%20如何成为语言理解模型/img_6.png)

，而不是只使用整个句子的一个向量。

### 12.3.3 问答

给定问题和文章，BERT 可以对整段输入进行编码，然后预测答案所在的位置。

![](附件资源/Transformer与大语言模型：第12章%20BERT：Transformer%20Encoder%20如何成为语言理解模型/img_7.png)

> 注意：BERT 更接近"从已有文章中找到答案"，而不是像 GPT 一样自由生成答案。

### 12.3.4 Embedding

BERT 还可以被用于生成文本向量，进一步用于语义相似度、语义搜索、聚类、推荐、向量检索、RAG 等。

不过需要注意：

> **原始 BERT 并不是专门针对 Sentence Embedding 设计的，因此后续出现了 Sentence-BERT 等专门模型。**

这个问题将在后续 BERT 专题中详细讨论。

## 12.4 BERT 与 Transformer Encoder 是什么关系？

这是理解 BERT 的另一个关键问题。

我们前面学习的 Transformer Block：

```css
Input → Multi-Head Self-Attention → Residual + LayerNorm → FFN → Residual + LayerNorm → Output
```

本身只是一个网络结构。

BERT 则是在这个结构之上建立起来的一个具体语言模型。

![](附件资源/Transformer与大语言模型：第12章%20BERT：Transformer%20Encoder%20如何成为语言理解模型/img_8.png)

因此：

Transformer 是架构。

BERT 是基于 Encoder 架构训练出来的语言表示模型

## 12.5 为什么 BERT 能理解上下文？

核心机制就是 **Self-Attention**。

假设输入：

```css
[CLS] 我 喜欢 学习 Python [SEP]
```

每个 Token 都拥有自己的 Hidden State，然后通过共享的

![](附件资源/Transformer与大语言模型：第12章%20BERT：Transformer%20Encoder%20如何成为语言理解模型/img_9.png)

、

![](附件资源/Transformer与大语言模型：第12章%20BERT：Transformer%20Encoder%20如何成为语言理解模型/img_10.png)

、

![](附件资源/Transformer与大语言模型：第12章%20BERT：Transformer%20Encoder%20如何成为语言理解模型/img_11.png)

产生 Q、K、V。

每个 Token 都可以与其他所有 Token 计算 Attention：

```objectivec
我      → 看到所有 Token
喜欢    → 看到所有 Token
学习    → 看到所有 Token
Python  → 看到所有 Token
CLS     → 看到所有 Token
```

因此一个 Token 最终得到的表示，不再只包含它自身的信息，而会融合上下文中的相关信息。经过多层 Encoder 后，模型得到 **Contextual Representation**——这就是 BERT 最核心的能力。

## 12.6 为什么 BERT 是"双向"的？

BERT 的另一个核心特点是 **Bidirectional**。

例如：

```css
I [MASK] deep learning
```

BERT 在处理  `[MASK]`  时，可以同时看到左边的  `I`  和右边的  `deep learning` 。

![](附件资源/Transformer与大语言模型：第12章%20BERT：Transformer%20Encoder%20如何成为语言理解模型/img_12.png)

这种双向上下文能力，是 BERT 与 GPT 类模型的重要区别之一。

GPT 的目标是逐步生成下一个 Token，因此使用 Causal Attention，不允许当前位置看到未来 Token。BERT 则主要面向文本理解，因此可以使用左右两侧的上下文。

## 12.7  `[CLS]`  在 BERT 中有什么用？

BERT 通常会在输入开头加入  `[CLS]` ：

```css
[CLS] 我 喜欢 学习 Python [SEP]
```

 `[CLS]`  并不是一个真正的自然语言单词，而是一个特殊 Token。它与其他 Token 一样参与 Self-Attention。

由于 Self-Attention 允许它读取整个序列的信息，因此经过多层 Encoder 后，

![](附件资源/Transformer与大语言模型：第12章%20BERT：Transformer%20Encoder%20如何成为语言理解模型/img_13.png)

可以包含丰富的全局上下文信息。

因此在文本分类任务中经常：

![](附件资源/Transformer与大语言模型：第12章%20BERT：Transformer%20Encoder%20如何成为语言理解模型/img_14.png)

需要注意的是：

> **CLS 并不是天然拥有"整句话信息"。它之所以能够形成全局表示，是因为 Self-Attention 让它能够逐层读取整个序列，而具体训练任务又会进一步塑造它的表示。**

 `CLS`  的详细机制、它与普通 Token 的区别，以及为什么原始 BERT 的 CLS 并不是最佳 Sentence Embedding，将在后续 BERT 专题中详细讨论。

## 12.8 BERT 是如何训练的？

到目前为止，我们知道 BERT 可以产生 Contextual Representation，但还需要解决一个问题：

> **BERT 是怎样学会这些语言规律的？**

答案是**预训练**。早期 BERT 最重要的预训练任务之一是 **MLM（Masked Language Model）**。

例如原始文本：

```css
I love deep learning.
```

训练时把一个 Token 遮住：

```css
I [MASK] deep learning.
```

然后让模型预测  `[MASK] = love` 。

![](附件资源/Transformer与大语言模型：第12章%20BERT：Transformer%20Encoder%20如何成为语言理解模型/img_15.png)

## 12.9  `[MASK]`  是 Transformer 必须的吗？

不是。这是一个非常容易混淆的地方。

上面学习的 Transformer Encoder（Multi-Head Attention → FFN → Residual → LayerNorm）本身并不需要  `[MASK]` 。

 `[MASK]`  是 **BERT 的一种预训练数据构造方式**，而不是 **Transformer Encoder 的组成部分**。

```css
Transformer Encoder → 模型结构
MLM + [MASK]        → 训练方法
```

因此我们前面学习 Transformer Block 时没有看到  `[MASK]` ，这是完全正常的。

## 12.10 BERT 与 GPT 的关系

BERT 和 GPT 都建立在 Transformer 思想之上，但重点不同。

|  | BERT | GPT |
| --- | --- | --- |
| 核心结构 | Encoder | Decoder |
| Attention | 双向 | 因果/单向 |
| 主要方向 | 理解 | 生成 |
| 经典预训练 | MLM | Next Token Prediction |
| 常见任务 | 分类、NER、Embedding、问答 | 对话、文本生成、代码生成 |

简单理解：

> **BERT：把文本"理解并编码"。GPT：根据上下文"继续生成"。**

这也是为什么我们接下来学习 Decoder 和 GPT。

## 12.11 BERT 与 Embedding、RAG 的关系

BERT 本身不是 RAG。它们位于不同层次。

![](附件资源/Transformer与大语言模型：第12章%20BERT：Transformer%20Encoder%20如何成为语言理解模型/img_16.png)

这里需要特别注意：

> **现代 RAG 通常使用专门训练的 Embedding / Retrieval 模型，而不是简单地直接拿原始 BERT 的 CLS 向量进行检索。**

BERT 更重要的历史贡献，是证明了通过双向 Transformer Encoder 可以学习强大的上下文语言表示。这个思想后来进一步发展：

```nginx
BERT → Sentence-BERT → Embedding Models → Dense Retrieval → RAG
```

## 12.12 BERT 的位置：从语言表示到现代 AI

现在可以把 BERT 放回整个 Transformer 技术体系：

![](附件资源/Transformer与大语言模型：第12章%20BERT：Transformer%20Encoder%20如何成为语言理解模型/img_17.png)

BERT 的意义并不只是"一个曾经很流行的 NLP 模型"，更重要的是：

> **BERT 展示了如何利用 Transformer Encoder 进行大规模预训练，并把文本转换成强大的上下文表示。**

这成为后来大量 Encoder、Embedding 和 Retrieval 模型的重要基础。

## 12.13 本章不深入哪些内容？

BERT 的内部机制非常庞大。为了保持本书主线，这里只建立整体认知。

以下内容将在后续推出的 BERT 专题中深入：

| 类别 | 内容 |
| --- | --- |
| Tokenizer | WordPiece、  `[CLS]`  /  `[SEP]`  /  `[MASK]`  |
| 预训练 | MLM 完整推导、80/10/10 Masking、NSP 与 RoBERTa |
| 内部机制 | Attention 逐层计算、CLS 信息聚合机制 |
| 下游任务 | Fine-tuning、文本分类、NER、Question Answering |
| Embedding | Sentence-BERT、对比学习、Dense Retrieval |
| 变体 | RoBERTa / ALBERT / DistilBERT / E5 / BGE / GTE |
| 实现 | TensorFlow 源码、训练与推理优化 |

因此本章只要求建立一个核心认知：

![](附件资源/Transformer与大语言模型：第12章%20BERT：Transformer%20Encoder%20如何成为语言理解模型/img_18.png)

## 本章总结

BERT 是一个基于 Transformer Encoder 的预训练语言表示模型。

我们需要 BERT，是因为传统的静态词向量无法很好地表示同一个词在不同上下文中的不同含义。

BERT 通过双向 Self-Attention，让每个 Token 可以利用整个上下文，从而得到 **Contextual Representation**。

这些表示可以进一步用于文本分类、NER、问答、Embedding、语义搜索，并可以进一步发展到 Embedding → Retrieval → RAG。

最终，可以把 BERT 记成：

![](附件资源/Transformer与大语言模型：第12章%20BERT：Transformer%20Encoder%20如何成为语言理解模型/img_19.png)

## 本章思考题

- 为什么传统 Word2Vec 无法很好地表示同一个词在不同上下文中的不同含义？
- BERT 和 Transformer Encoder 是什么关系？
- BERT 的核心输出是什么？
- 为什么 BERT 能够利用一个 Token 的左右上下文？
-  `[CLS]`  为什么可以用于文本分类？
-  `[MASK]`  是 Transformer Encoder 的结构组成部分吗？
- BERT 与 GPT 的核心区别是什么？
- BERT 与 Embedding、RAG 之间是什么关系？

## 下一章预告

下一章进入 **第四篇：Decoder**。

我们将从 BERT 使用的 Encoder 转向 GPT 使用的 Decoder，重点解决三个问题：

- 为什么 Decoder 不能偷看未来？
- Causal Mask 到底是什么？
- GPT 是如何一个 Token 一个 Token 生成文本的？

理解这三个问题之后，Encoder → Decoder → BERT → GPT 的整个 Transformer 演化路线就会真正串起来。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484470&idx=1&sn=d4774a3df4297630d84319735f4a5629&chksm=fa59b044cd2e39528fb9555d68ae6c6bf7202dd7ce9031759fb9ce35449a51b91301971c17c9
