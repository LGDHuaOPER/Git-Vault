---
source_url: "https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484409&idx=1&sn=51fbfeaaf57e1e4d05ec8c7795d72d38&chksm=fa59b78bcd2e3e9dcadfed192f7c5695bb04f65851de6f19a793241d4be9114776b19fc9bff3"
title: "Transformer与大语言模型：第11章 Encoder 是如何理解句子的"
account: "怒江小屋"
published_at: "2026-10-03 21:27:00"
saved_at: "2026-12-13 13:09:20"
sync_id: "art_ca4eeca073614b6d882d772c2744315c"
parse_status: "ok"
---

# Transformer与大语言模型：第11章 Encoder 是如何理解句子的

# 第11章 Encoder 是如何理解句子的

> **本章目标：**
> 理解 Encoder 如何逐层建立对句子的理解，CLS Token 的作用，以及如何得到 Sentence Embedding。

## 本章目录

- 11.1 Encoder 的整体流程
- 11.2 每一层学到了什么？
- 11.3 Attention Matrix 的可视化
- 11.4 Token 如何逐渐理解上下文
- 11.5 CLS Token
- 11.6 CLS Token 的用途
- 11.7 Mean Pooling
- 11.8 Sentence Embedding 的质量
- 11.9 TensorFlow 实现
- 11.10 Encoder 输出的 Shape
- 本章总结
- 本章思考题
- 下一章预告

## 11.1 Encoder 的整体流程

![](附件资源/Transformer与大语言模型：第11章%20Encoder%20是如何理解句子的/img_1.png)

## 11.2 每一层学到了什么？

研究表明，Encoder 的不同层学到了不同层次的特征：

| 层次 | 学到的特征 | 例子 |
| --- | --- | --- |
| 浅层（1-3层） | 词法、语法 | 词性、句法结构 |
| 中层（4-8层） | 语义 | 词义消歧、实体识别 |
| 深层（9-12层） | 抽象语义 | 语义角色、推理 |

## 11.3 Attention Matrix 的可视化

每一层的 Attention Matrix 可以可视化，展示 Token 之间的关注关系：

**第1层（语法层）**：

```apache
         The  animal  didn't  cross  the  street  because  it  was  tired
The     [0.8   0.1    0.0    0.0   0.1   0.0     0.0     0.0  0.0   0.0]
animal  [0.1   0.7    0.1    0.0   0.0   0.0     0.0     0.1  0.0   0.0]
it      [0.0   0.6    0.0    0.0   0.0   0.1     0.0     0.2  0.0   0.1]
```

 `it`  在第1层就开始关注  `animal` （0.6）。

**深层（语义层）**：

```apache
it → animal: 0.9  （强烈指代关系）
```

## 11.4 Token 如何逐渐理解上下文

以  `bank`  为例：

```makefile
句子1: I went to the bank to deposit money.
句子2: We sat by the river bank.
```

**初始 Embedding**：两个句子中的  `bank`  向量完全相同（查表得到）。

**经过 Encoder 后**：

![](附件资源/Transformer与大语言模型：第11章%20Encoder%20是如何理解句子的/img_2.png)

这就是 **上下文相关的词向量（Contextual Embedding）**。

### 11.4.1 Encoder 输出的是"语义"，不是"英文"

这是一个容易被忽略但极其重要的观点：

> **Encoder 的输出不是"英文向量"，而是"语言无关的语义表示"。**

以翻译  `I love AI`  →  `我爱AI`  为例：

经过6层 Encoder 后， `I`  的向量已经不再代表"英文单词 I"，而是代表**第一人称、主语、句子起始**这些与语言无关的语义信息。

```javascript
"I" 的 Encoder 输出 ≈ "第一人称"（语义）
"我" 如果送进同样的 Encoder ≈ 也接近"第一人称"（语义）
```

这解释了 Cross-Attention 为什么能工作：

```makefile
Encoder 输出: 语义空间（语言无关）
    ↕ Cross-Attention
Decoder: 用中文表达这些语义
```

Decoder 通过 Cross-Attention 读取的不是"英文"，而是"意义"。然后用目标语言（中文）的词汇来表达这些意义。

> 💡 **这也是为什么现代多语言模型（如 mBERT、mT5）能够只用一个模型处理几十种语言**——不同语言的相同含义，在训练后会自然聚集到语义空间的相近位置。

## 11.5 CLS Token

BERT 在输入序列的开头加了一个特殊 Token： `[CLS]` 。

```makefile
输入: [CLS] I love deep learning [SEP]
```

很多教材会直接说：

> “经过 Encoder 后，[CLS] 向量代表整个句子。”

但这句话背后的机制值得仔细展开—— `[CLS]`  到底是怎么"一步步变成整句话的代表"的？

### 11.5.1 一开始，CLS 什么都不知道

初始时， `[CLS]`  只是一个特殊 token 的 Embedding 向量——它**并不包含任何句子信息**：

```css
[CLS]      → h_cls  （只是一个随机初始化的向量）
I          → h_1
love       → h_2
deep       → h_3
learning   → h_4
```

那它最终为什么能代表整个句子？

### 11.5.2 Self-Attention 让 CLS 逐层"读取"所有 Token

在每一层 Encoder Block 中， `[CLS]`  都会通过 Self-Attention 对所有 Token 计算注意力权重：

![](附件资源/Transformer与大语言模型：第11章%20Encoder%20是如何理解句子的/img_3.png)

![](附件资源/Transformer与大语言模型：第11章%20Encoder%20是如何理解句子的/img_4.png)

![](附件资源/Transformer与大语言模型：第11章%20Encoder%20是如何理解句子的/img_5.png)

也就是说， `[CLS]`  会根据自己的 Query 去"询问"每一个 Token，然后按注意力权重把它们的信息融合到自己的向量中：

```cs
              ┌── I         (α = 0.05)
              │
              ├── love      (α = 0.20)
              │
[CLS] ────────┼── deep      (α = 0.15)
              │
              ├── learning  (α = 0.55)
              │
              └── [SEP]     (α = 0.05)
```

![](附件资源/Transformer与大语言模型：第11章%20Encoder%20是如何理解句子的/img_6.png)

### 11.5.3 多层堆叠：信息越来越丰富

这个过程在 12 层 Encoder 中**反复进行**：

```objectivec
Layer 1:   CLS 读取所有 Token → 获得浅层信息（词法）
Layer 2:   CLS 读取已被上下文化的 Token → 获得更丰富的信息
Layer 3:   CLS 进一步融合 → 形成语义理解
...
Layer 12:  CLS 已包含高度抽象的全局语义表示
```

每一层  `[CLS]`  读取的不再是原始 Token，而是**已经被前面所有层加工过的 Token**（它们自己也越来越"聪明"了）。所以信息是逐层递进、越来越丰富的。

### 11.5.4 CLS 的特殊之处：没有自己的词汇语义

这是  `[CLS]`  设计的精妙之处。对比：

| Token | 自身语义 | Attention 时的角色 |
| --- | --- | --- |
|  `I`  | 人称代词 | 既要理解别人，也要表达"我"的含义 |
|  `love`  | 情感/动作 | 既要理解别人，也要表达"爱"的含义 |
|  `[CLS]`  | ** 无自然语言语义 ** | 不需要表达任何具体含义，专心汇聚全局信息 |

> 💡  `[CLS]`  像一个**没有立场的会议记录员**——其他 Token 都是发言者，既要说自己的观点又要听别人的；而  `[CLS]`  的唯一任务就是**倾听所有人，形成一份会议纪要**。

### 11.5.5 CLS 为什么能学会"代表整句话"？

 `[CLS]`  不是天生就有全局表示能力——这是**训练目标逼出来的**。

例如 BERT 做情感分类时：

```css
[CLS] 我 喜欢 学习 Python [SEP]
  │
  ▼
最终 [CLS] 向量
  │
  ▼
分类器 → 正面/负面
```

反向传播时，Loss 会传回  `[CLS]` ，迫使它的向量学会包含判断情感所需的信息。如果不去读取"喜欢""学习"等关键词，分类器就无法做出正确判断。

所以是**训练目标**驱动了  `[CLS]`  成为全局表示，而不是它的位置或某种特殊机制。

### 11.5.6 CLS 和其他 Token 在机制上是平等的

一个容易产生的误解是" `[CLS]`  有某种特殊的 Attention 权限"。

实际上：** `[CLS]`  和其他 Token 使用完全相同的

![](附件资源/Transformer与大语言模型：第11章%20Encoder%20是如何理解句子的/img_7.png)

、

![](附件资源/Transformer与大语言模型：第11章%20Encoder%20是如何理解句子的/img_8.png)

、

![](附件资源/Transformer与大语言模型：第11章%20Encoder%20是如何理解句子的/img_9.png)

**。它没有任何特殊的计算路径。

区别只在于：

- 它的初始 Embedding 不对应任何自然语言词汇
- 训练目标（分类 Loss）直接作用于它的输出

> 📌 **总结**：CLS 和其他 Token 在数学机制上完全平等；区别不在 Attention 的计算方式，而在它的**语义角色**（无具体词义）和**训练目标**（被逼着学会汇聚全局信息）。

## 11.6 CLS Token 的用途

 `[CLS]`  向量通常用于：

- 文本分类 ：在  `[CLS]`  向量上加一个分类头
- 句子相似度 ：比较两个句子的  `[CLS]`  向量
- Sentence Embedding ：用  `[CLS]`  向量表示整个句子

![](附件资源/Transformer与大语言模型：第11章%20Encoder%20是如何理解句子的/img_10.png)

### 11.6.1 为什么不直接用其他方式聚合？

既然每个 Token 经过 Encoder 后都包含了上下文信息，为什么不直接取平均，而要专门设计一个  `[CLS]` ？

**平均池化**（Mean Pooling）：

![](附件资源/Transformer与大语言模型：第11章%20Encoder%20是如何理解句子的/img_11.png)

每个 Token 权重固定为

![](附件资源/Transformer与大语言模型：第11章%20Encoder%20是如何理解句子的/img_12.png)

——"学习"和"Python"和"的"的权重完全一样。

**CLS 通过 Attention**：

![](附件资源/Transformer与大语言模型：第11章%20Encoder%20是如何理解句子的/img_13.png)

每个 Token 的权重

![](附件资源/Transformer与大语言模型：第11章%20Encoder%20是如何理解句子的/img_14.png)

是**模型自己学出来的**——可能"学习"和"Python"权重很高，而"的"权重很低。

所以  `[CLS]`  相当于给模型提供了一个**可学习的信息汇聚方式**，比固定的平均池化更灵活。

> 💡 不过后续研究发现，原始 BERT 的  `[CLS]`  质量并不总是最优（因为 MLM 预训练没有专门优化句子级表示）。这就是为什么后来的 Sentence-BERT 等模型重新微调了  `[CLS]` ，或者干脆用 Mean Pooling。

## 11.7 Mean Pooling

除了  `[CLS]` ，另一种常用的方法是 **Mean Pooling**：

> **对所有 Token 的向量取平均，得到句子向量。**

```ini
# [CLS] 方法
sentence_embedding = encoder_output[:, 0, :]  # 取第0个Token（[CLS]）
# Mean Pooling 方法
sentence_embedding = tf.reduce_mean(encoder_output, axis=1)  # 对seq维度取平均
```

研究表明，对于 Sentence Embedding 任务，Mean Pooling 通常比  `[CLS]`  效果更好。

| 方法 | 优点 | 缺点 |
| --- | --- | --- |
| CLS Token | 简单，BERT 原生支持 | 需要专门训练 |
| Mean Pooling | 利用所有Token信息 | 忽略了Token的重要性差异 |
| Weighted Mean | 考虑重要性 | 需要额外计算权重 |

## 11.8 Sentence Embedding 的质量

原始 BERT 的  `[CLS]`  向量质量并不好，因为 BERT 的预训练任务（MLM）没有专门优化句子级别的表示。

改进方案：

![](附件资源/Transformer与大语言模型：第11章%20Encoder%20是如何理解句子的/img_15.png)

现代 Embedding Model（BGE、E5、GTE）都是在 BERT 基础上，通过对比学习（Contrastive Learning）微调得到的。

## 11.9 TensorFlow 实现

```python
import tensorflow as tf
class BERTEncoder(tf.keras.Model):
    def __init__(self, vocab_size, d_model, num_heads, dff, num_layers, max_seq_len):
        super().__init__()
        self.token_embedding = tf.keras.layers.Embedding(vocab_size, d_model)
        self.position_embedding = tf.keras.layers.Embedding(max_seq_len, d_model)
        self.blocks = [
            TransformerBlock(d_model, num_heads, dff)
            for _ in range(num_layers)
        ]
        self.norm = tf.keras.layers.LayerNormalization(epsilon=1e-6)
    def call(self, token_ids, training=False):
        seq_len = tf.shape(token_ids)[1]
        positions = tf.range(seq_len)[tf.newaxis, :]
        x = self.token_embedding(token_ids) + self.position_embedding(positions)
        for block in self.blocks:
            x = block(x, training=training)
        x = self.norm(x)
        return x
    def get_cls_embedding(self, token_ids):
        output = self(token_ids)
        return output[:, 0, :]  # [CLS] Token
    def get_mean_pooling(self, token_ids):
        output = self(token_ids)
        return tf.reduce_mean(output, axis=1)  # Mean Pooling
```

## 11.10 Encoder 输出的 Shape

![](附件资源/Transformer与大语言模型：第11章%20Encoder%20是如何理解句子的/img_16.png)

## 本章总结

![](附件资源/Transformer与大语言模型：第11章%20Encoder%20是如何理解句子的/img_17.png)

## 本章思考题

- 为什么  `[CLS]`  Token 能聚合整个句子的信息？
- Mean Pooling 和  `[CLS]`  各有什么适用场景？
- 为什么原始 BERT 的  `[CLS]`  向量不适合直接做 Sentence Embedding？
- 如果一个句子有 512 个 Token，Encoder 输出的 Shape 是什么？

## 下一章预告

下一章我们讲 **BERT**。

为什么 BERT 是双向的？MLM 和 NSP 是什么？为什么 BERT 适合做 Embedding？

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484409&idx=1&sn=51fbfeaaf57e1e4d05ec8c7795d72d38&chksm=fa59b78bcd2e3e9dcadfed192f7c5695bb04f65851de6f19a793241d4be9114776b19fc9bff3
