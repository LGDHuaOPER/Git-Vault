---
source_url: "https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484094&idx=1&sn=246f550c3e786379f9578877d14bfaff&chksm=fa59b6cccd2e3fda9833864989b3930c2d8d3da35112e8e0a5afb06be43aef67616b4435511f"
title: "Transformer 与大语言模型：第3章 输入是如何进入 Transformer 的"
account: "怒江小屋"
published_at: "2026-09-14 20:30:00"
saved_at: "2026-12-13 13:03:19"
sync_id: "art_9b8bfa3280624796be71032d5609bb01"
parse_status: "ok"
---

# Transformer 与大语言模型：第3章 输入是如何进入 Transformer 的

# 第3章 输入是如何进入 Transformer 的

> **本章目标：**
> 理解文字是如何一步步变成 Transformer 可以处理的向量的，以及为什么需要 Position Encoding。

## 本章目录

- 3.1 从文字到向量的三步
- 3.2 Tokenizer：文字变成数字
- 3.3 Embedding Layer：数字变成向量
- 3.4 为什么 Transformer 不认识顺序？
- 3.5 Absolute Position Encoding（绝对位置编码）
- 3.6 Learned Position Embedding（可学习位置编码）
- 3.7 RoPE（Rotary Position Embedding）
- 3.8 TensorFlow 实现
- 3.9 Tensor Shape 总结
- 本章总结
- 本章思考题
- 下一章预告

## 3.1 从文字到向量的三步

![](附件资源/Transformer%20与大语言模型：第3章%20输入是如何进入%20Transformer%20的/img_1.png)

三步：

- Tokenizer ：文字 → Token ID
- Embedding ：Token ID → 向量
- Position Encoding ：向量 + 位置信息

## 3.2 Tokenizer：文字变成数字

Tokenizer 的任务是把文字切成 Token，再把每个 Token 映射到一个整数 ID。

### 3.2.1 什么是 Token？

Token 不一定是一个完整的单词，可以是：

- 一个完整单词：  `love`  →  `2293`
- 一个子词：  `learning`  →  `[learn, ##ing]`  →  `[4553, 1075]`
- 一个字符：  `A`  →  `65`
- 一个标点：  `.`  →  `119`

### 3.2.2 为什么要用子词？

| 方案 | 优点 | 缺点 |
| --- | --- | --- |
| 字符级 | 词表小 | 序列太长，语义弱 |
| 单词级 | 语义强 | 词表太大，OOV问题 |
| 子词级（BPE/WordPiece） | 平衡 | 需要训练 |

现代 LLM 几乎都用子词方案：

- GPT 系列：BPE（Byte Pair Encoding）
- BERT：WordPiece
- Qwen/Llama：BPE（基于字节）

### 3.2.3 一个例子

```css
输入：I love deep learning.
Tokenizer 输出（BERT）：
[CLS] I love deep learning . [SEP]
 101  146 2293 1996  4083  119  102
```

 `[CLS]`  和  `[SEP]`  是特殊 Token，后面章节会详细讲。

## 3.3 Embedding Layer：数字变成向量

Token ID 只是一个整数，神经网络无法直接处理。

Embedding Layer 的作用是：

> **把每个 Token ID 映射到一个 d_model 维的向量。**

本质上是一个查找表（Lookup Table）：

```java
词表大小 = 30000
d_model = 512
Embedding 矩阵形状：[30000, 512]
Token ID = 2293
→ 取第 2293 行
→ 得到一个 512 维向量
```

![](附件资源/Transformer%20与大语言模型：第3章%20输入是如何进入%20Transformer%20的/img_2.png)

### 3.3.1 Embedding 是如何训练的？

Embedding 矩阵是随机初始化的，在训练过程中通过反向传播更新。

训练完成后，语义相近的词，向量也相近：

```powershell
向量(king) - 向量(man) + 向量(woman) ≈ 向量(queen)
```

### 3.3.2 Tensor Shape

```css
输入 Token ID：[batch_size, seq_len]
                例如 [32, 128]
经过 Embedding：[batch_size, seq_len, d_model]
                 例如 [32, 128, 512]
```

## 3.4 为什么 Transformer 不认识顺序？

这是一个非常重要的问题。

RNN 天然知道顺序，因为它按时间步处理：

```ini
t=1: I
t=2: love
t=3: AI
```

但 Transformer 的 Self-Attention 是：

> **所有 Token 同时计算，互相交互。**

这意味着：

```cs
[I, love, AI]
```

和

```cs
[AI, love, I]
```

在 Self-Attention 看来，是完全一样的！

因为 Attention 只关心 Token 之间的关系，不关心顺序。

所以，必须手动告诉 Transformer：每个 Token 在第几个位置。

这就是 **Position Encoding**。

## 3.5 Absolute Position Encoding（绝对位置编码）

原始论文使用正弦/余弦函数生成位置编码：

![](附件资源/Transformer%20与大语言模型：第3章%20输入是如何进入%20Transformer%20的/img_3.png)

![](附件资源/Transformer%20与大语言模型：第3章%20输入是如何进入%20Transformer%20的/img_4.png)

其中：

-  `pos`  ：Token 的位置（0, 1, 2, …）
-  `i`  ：向量的维度索引
-  `d_model`  ：向量维度（如 512）

### 3.5.1 为什么用正弦/余弦？

| 特性 | 说明 |
| --- | --- |
| 有界 | 值在 [-1, 1] 之间，不会太大 |
| 唯一 | 每个位置的编码都不同 |
| 相对关系 | 任意两个位置的相对距离可以用线性变换表示 |
| 外推 | 可以处理训练时没见过的更长序列 |

### 3.5.2 如何使用？

```nginx
Token Embedding：[batch, seq_len, d_model]
Position Encoding：[seq_len, d_model]
最终输入 = Token Embedding + Position Encoding
```

![](附件资源/Transformer%20与大语言模型：第3章%20输入是如何进入%20Transformer%20的/img_5.png)

### 3.5.3 为什么相加不会互相干扰？

一个自然的疑问：位置信息和语义信息直接相加，后面的网络怎么分辨哪些是位置、哪些是语义？

答案有三层：

- 高维空间的正交性 ：在 512 维空间中，两个随机向量几乎总是接近正交的（夹角接近 90°）。这意味着 Position Encoding 和 Token Embedding 在大多数维度上不会互相干扰——它们各自占据了高维空间的不同"方向"。
- 网络会学着分辨 ：Attention 层的 ![](附件资源/Transformer%20与大语言模型：第3章%20输入是如何进入%20Transformer%20的/img_6.png) 、 ![](附件资源/Transformer%20与大语言模型：第3章%20输入是如何进入%20Transformer%20的/img_7.png) 、 ![](附件资源/Transformer%20与大语言模型：第3章%20输入是如何进入%20Transformer%20的/img_8.png) 矩阵是可学习的。它们可以学会用某些维度关注位置信息、用另一些维度关注语义信息。实际上，研究表明某些 Attention Head 确实学到了主要关注位置关系的模式。
- 这确实不是最优方案 ：你的直觉是对的——相加确实存在信息混淆的问题。这也是为什么后来 RoPE 取代了绝对位置编码。RoPE 不是把位置"加"到向量上，而是把位置编码到 Q 和 K 的 旋转 中（见第15章），从根本上避免了这个问题。

## 3.6 Learned Position Embedding（可学习位置编码）

BERT 和 GPT 使用的是可学习的位置编码：

> **位置编码也是一个 Embedding 矩阵，通过训练学习。**

```css
Position Embedding 矩阵：[max_seq_len, d_model]
                          例如 [512, 768]
位置 0 → 取第 0 行
位置 1 → 取第 1 行
...
```

| 方案 | 优点 | 缺点 |
| --- | --- | --- |
| 正弦/余弦（固定） | 可外推到更长序列 | 不能学习 |
| 可学习 | 更灵活 | 不能外推到训练时没见过的长度 |

### 3.6.1 绝对位置编码的根本问题

无论是正弦/余弦还是可学习方案，绝对位置编码都有一个深层问题：

**问题：同一个词在不同位置会得到完全不同的输入向量**

```css
句子A: "I love AI"        → love 的输入 = E(love) + P₂
句子B: "... I love AI"    → love 的输入 = E(love) + P₁₀₂
```

两个 love 的语义完全相同，但因为位置不同，送入 Transformer 的向量截然不同。

**更深的问题：语言真正在意的是相对位置，而非绝对位置**

```javascript
"The cat sits on the mat."
"Yesterday the little black cat sits on the old mat."
```

虽然 cat 的绝对位置从2变成了5，但 cat 和 sits 的**相对距离**没变——语法关系不取决于"第几个词"，而取决于"离谁多远"。

这就是为什么绝对位置编码最终被 RoPE 取代——RoPE 把位置编码到 Q 和 K 的**旋转**中，使得 Attention Score 天然只依赖相对距离。

## 3.7 RoPE（Rotary Position Embedding）

RoPE 是 Qwen、Llama、DeepSeek 等现代 LLM 使用的位置编码方案。

### 3.7.1 核心思想

RoPE 不是把位置信息加到向量上，而是：

> **把位置信息编码到 Query 和 Key 的旋转中。**

数学上，对于位置  `m`  的 Query 向量

![](附件资源/Transformer%20与大语言模型：第3章%20输入是如何进入%20Transformer%20的/img_9.png)

，RoPE 将其旋转一个角度：

![](附件资源/Transformer%20与大语言模型：第3章%20输入是如何进入%20Transformer%20的/img_10.png)

其中

![](附件资源/Transformer%20与大语言模型：第3章%20输入是如何进入%20Transformer%20的/img_11.png)

是一个旋转矩阵，角度与位置  `m`  相关。

这样，两个 Token 的 Attention Score 只依赖于它们的**相对位置**，而不是绝对位置。

### 3.7.2 为什么 RoPE 更好？

| 特性 | 绝对位置编码 | RoPE |
| --- | --- | --- |
| 外推能力 | 差 | 好 |
| 相对位置感知 | 间接 | 直接 |
| 长序列支持 | 有限 | 强（配合 YaRN 等技术） |
| 实现复杂度 | 简单 | 中等 |

## 3.8 TensorFlow 实现

### 3.8.1 Embedding Layer

```makefile
import tensorflow as tf
vocab_size = 30000
d_model = 512
seq_len = 128
batch_size = 32
# Token Embedding
embedding = tf.keras.layers.Embedding(vocab_size, d_model)
# 输入 Token ID: [batch, seq_len]
token_ids = tf.random.uniform([batch_size, seq_len], maxval=vocab_size, dtype=tf.int32)
# 输出: [batch, seq_len, d_model]
x = embedding(token_ids)
print(x.shape)  # (32, 128, 512)
```

### 3.8.2 正弦位置编码

```apache
import numpy as np
def get_positional_encoding(seq_len, d_model):
    positions = np.arange(seq_len)[:, np.newaxis]       # [seq_len, 1]
    dims = np.arange(d_model)[np.newaxis, :]             # [1, d_model]
    angle_rates = 1 / np.power(10000, (2 * (dims // 2)) / d_model)
    angles = positions * angle_rates
    # 分别计算 sin 和 cos，写入新数组（避免原地修改）
    pe = np.zeros((seq_len, d_model))
    pe[:, 0::2] = np.sin(angles[:, 0::2])
    pe[:, 1::2] = np.cos(angles[:, 1::2])
    return tf.cast(pe[np.newaxis, :, :], dtype=tf.float32)  # [1, seq_len, d_model]
pe = get_positional_encoding(128, 512)
print(pe.shape)  # (1, 128, 512)
# 加到 Embedding 上
x = x + pe
print(x.shape)  # (32, 128, 512)
```

## 3.9 Tensor Shape 总结

![](附件资源/Transformer%20与大语言模型：第3章%20输入是如何进入%20Transformer%20的/img_12.png)

## 本章总结

| 步骤 | 输入 | 输出 | 作用 |
| --- | --- | --- | --- |
| Tokenizer | 文字 | Token ID | 文字→整数 |
| Embedding | Token ID | 向量 | 整数→语义向量 |
| Position Encoding | 向量 | 向量+位置 | 告诉模型顺序 |

## 本章思考题

- 为什么 Transformer 需要显式的 Position Encoding，而 RNN 不需要？
- 如果去掉 Position Encoding，Transformer 会有什么问题？
- BPE 和 WordPiece 的主要区别是什么？
- 为什么 RoPE 比绝对位置编码更适合长序列？

## 下一章预告

下一章我们进入 **Transformer Block**。

这是整本书最核心的部分，我们将看到：

- Self-Attention 是如何计算的？
- Residual 为什么能防止梯度消失？
- LayerNorm 在哪里？
- Feed Forward 的作用是什么？

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484094&idx=1&sn=246f550c3e786379f9578877d14bfaff&chksm=fa59b6cccd2e3fda9833864989b3930c2d8d3da35112e8e0a5afb06be43aef67616b4435511f
