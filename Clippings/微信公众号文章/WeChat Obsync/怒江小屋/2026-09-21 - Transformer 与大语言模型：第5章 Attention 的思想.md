---
source_url: "https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484127&idx=1&sn=bc9dfaaa522fdb2997f27db33bf4c098&chksm=fa59b6adcd2e3fbbf9d57271d5b95fed3d80821c46aa6983ff625aab24d4493c15d5cb760428"
title: "Transformer 与大语言模型：第5章 Attention 的思想"
account: "怒江小屋"
published_at: "2026-09-21 22:15:56"
saved_at: "2026-12-13 13:04:27"
sync_id: "art_30ed2970783542a99084f2e79212c967"
parse_status: "ok"
---

# Transformer 与大语言模型：第5章 Attention 的思想

# 第5章 Attention 的思想

> **本章目标：**
> 不用公式，理解 Attention 为什么会出现，以及 Query、Key、Value 这三个名字的直觉含义。

## 本章目录

- 5.1 从一个问题开始
- 5.2 人类是如何理解"it"的？
- 5.3 RNN 是怎么做的？
- 5.4 Attention 是怎么做的？
- 5.5 Query、Key、Value 的直觉
- 5.6 一个更直观的例子
- 5.7 为什么需要三个矩阵？
- 5.8 Attention 的本质
- 5.9 与 CNN 的对比
- 本章总结
- 本章思考题
- 下一章预告

## 5.1 从一个问题开始

假设你在读一篇文章：

```nginx
The animal didn't cross the street because it was too tired.
```

请问： `it`  指的是什么？

你一眼就知道： `it`  指的是  `animal` ，而不是  `street` 。

但是你是怎么知道的？

你的大脑做了什么？

## 5.2 人类是如何理解"it"的？

你读到  `it`  的时候，你的大脑会：

- 扫描整个句子
- 找到所有可能的候选词（  `animal`  、  `street`  ）
- 根据语义判断：  `tired`  更可能描述  `animal`  ，而不是  `street`
- 得出结论：  `it = animal`

这个过程就是：

> **根据当前词，去整个句子中寻找相关的词，并根据相关程度加权。**

这就是 Attention 的核心思想。

## 5.3 RNN 是怎么做的？

RNN 的做法是：

![](附件资源/Transformer%20与大语言模型：第5章%20Attention%20的思想/img_1.png)

信息从左到右，一步一步传递。

当 RNN 处理到  `it`  的时候， `animal`  的信息已经经过了 7 步传递。

每一步都会有信息损失。

所以 RNN 很难记住  `animal` 。

## 5.4 Attention 是怎么做的？

Attention 的做法是：

![](附件资源/Transformer%20与大语言模型：第5章%20Attention%20的思想/img_2.png)

 `it`  直接和所有词交互，计算相关程度，然后加权求和。

不需要经过中间步骤。

## 5.5 Query、Key、Value 的直觉

这三个名字来自信息检索（Information Retrieval）的概念。

想象一个搜索引擎：

![](附件资源/Transformer%20与大语言模型：第5章%20Attention%20的思想/img_3.png)

| 概念 | 搜索引擎 | Attention |
| --- | --- | --- |
| Query | 搜索词 | 当前 Token 想找什么 |
| Key | 文档标题 | 每个 Token 能提供什么 |
| Value | 文档内容 | 每个 Token 的实际信息 |
| 相关度 | 匹配分数 | Attention Score |

## 5.6 一个更直观的例子

句子： `The cat sat on the mat.`

当处理  `sat`  这个词时：

- Query ：  `sat`  在问：“谁坐了？坐在哪里？”
- Key ：每个词都在说：“我是  `The`  ”、“我是  `cat`  ”、“我是  `on`  ”…
- Attention Score ：  `sat`  和  `cat`  的相关度高，和  `The`  的相关度低
- Value ：根据相关度，把  `cat`  、  `on`  、  `mat`  的信息加权融合到  `sat`  的表示中

最终， `sat`  的新表示包含了：

> **“cat 坐在 mat 上”** 这个完整的语义信息。

### 5.6.1 Embedding 是原材料，Attention 是雕刻师

这里有一个很重要的直觉：

Embedding 查表得到的初始向量，对于多义词（如 bank）**每次都一样**——它不知道当前语境是"银行"还是"河岸"。

真正区分多义词的是 **Self-Attention**。

```javascript
Embedding（原材料）：bank → 同一块"石材"
Attention（雕刻师）：
  - 上下文有 money, loan  → 雕刻成"金融银行"
  - 上下文有 river, boat  → 雕刻成"河岸"
```

所以 Embedding 像一块**通用的原材料**，它代表"bank 这个词所有可能的含义"。Attention 根据周围的 Token 把它**加工**成当前语境下的精确语义。这就是为什么 Transformer 的输出叫做 **Contextual Embedding（上下文词向量）**——同一个词在不同句子中会得到完全不同的向量。

> 📌 第11章会用可视化展示 bank 在不同语境中如何逐层从"模糊"变成"明确"。

## 5.7 为什么需要三个矩阵？

一个自然的问题：为什么不直接用词向量计算相关度？

为什么要有 Q、K、V 三个矩阵？

原因是：

> **Q、K、V 让模型学习"如何查询"和"如何被查询"，而不是直接用原始向量。**

类比：

- 你去图书馆找书（Query）
- 书的索引卡（Key）和书的实际内容（Value）是分开的
- 索引卡是为了快速匹配，内容才是真正有用的信息

如果 Key 和 Value 是同一个东西，模型就失去了这种灵活性。

### 5.7.1 为什么 Key 和 Value 不能合并？

这是 Transformer 设计中最精妙的一步，很多教材一笔带过。

如果让同一个向量既负责"让别人容易找到我"（Key 的职责），又负责"提供真正的语义信息"（Value 的职责），这两个目标会**互相冲突**。

类比：一本书的**标题**和**正文**承担的职责完全不同：

| 角色 | 职责 | 优化方向 |
| --- | --- | --- |
| 标题（Key） | 让读者快速判断"这本书和我的需求相关吗" | 简洁、易匹配 |
| 正文（Value） | 提供真正完整的知识内容 | 丰富、有语义 |

如果强行让一个向量同时做标题和正文，就像让一本书的标题写满详细内容——别人反而找不到它了。

**拆开后的好处**：

- Key 可以自由地学习 ：“怎样让需要我的人更容易找到我”
- Value 可以自由地学习 ：“当别人找到我后，我应该贡献什么信息”
- 两者 解耦 ，模型学习更高效

> 💡 这也是为什么 Transformer 用三个独立的可训练矩阵
> ![](附件资源/Transformer%20与大语言模型：第5章%20Attention%20的思想/img_4.png)
> 、
> ![](附件资源/Transformer%20与大语言模型：第5章%20Attention%20的思想/img_5.png)
> 、
> ![](附件资源/Transformer%20与大语言模型：第5章%20Attention%20的思想/img_6.png)
> ——每个矩阵负责从同一个 Embedding 中"提取"出不同角色的表示。同一个词，站在"提问者"、“被匹配者”、"信息提供者"三个角度，应该有三种不同的表达方式。

## 5.8 Attention 的本质

Attention 的本质是：

> **软性的、可微分的、单向拉取式的信息检索。**

- 软性 ：不是硬性选择某一个词，而是对所有词加权求和
- 可微分 ：权重是通过 Softmax 计算的，可以反向传播
- 信息检索 ：根据 Query 从所有 Token 中检索相关信息

这三个特性使得 Attention 可以端到端训练。

### 5.8.1 Attention 是 Pull（拉取），不是 Exchange（交换）

这是一个容易产生误解的地方。我们常说"Token 之间交互"，但更精确的描述是：

> **每个 Token 作为 Query，主动从所有 Token 中拉取信息。**

![](附件资源/Transformer%20与大语言模型：第5章%20Attention%20的思想/img_7.png)

当  `sat`  拉取  `cat`  的信息时， `cat` **不会因此获得** `sat`  的任何信息。 `cat`  需要等到自己作为 Query 时，才会去拉取  `sat`  的信息。

最终效果：一层 Attention 之后，每个 Token 都独立地从全局拉取了信息，所以看起来"所有 Token 都更新了"。但本质上，这是 N 次独立的 Pull 操作并行执行，而非 N×N 次双向交换。

## 5.9 与 CNN 的对比

CNN 也有一种"注意力"机制，但它是局部的：

![](附件资源/Transformer%20与大语言模型：第5章%20Attention%20的思想/img_8.png)

| 特性 | CNN | Attention |
| --- | --- | --- |
| 感受野 | 局部（卷积核大小） | 全局（所有 Token） |
| 计算复杂度 | O(N) | O(N²) |
| 长距离依赖 | 需要多层叠加 | 一层即可 |
| 位置感知 | 隐式 | 需要 Position Encoding |

## 本章总结

Attention 的三句话总结：

- 为什么需要 Attention ：RNN 无法直接建立长距离依赖
- Attention 做什么 ：让每个 Token 直接和所有 Token 交互，计算相关度
- Q、K、V 是什么 ：Query 是问题，Key 是索引，Value 是内容

## 本章思考题

- 如果没有 Attention，如何让 RNN 处理长距离依赖？（提示：思考 LSTM 的局限）
- 为什么 Attention 的计算复杂度是 O(N²)？
- Query 和 Key 为什么可以不同？举一个例子说明它们不同的好处。
- Attention 是"软性"的，这意味着什么？有什么好处？

## 下一章预告

下一章我们正式推导 **Self-Attention**。

包括：

- Q、K、V 矩阵是如何计算的？
- Attention Score 是如何计算的？
- 为什么要除以 √d_k？
- 完整手算一个例子

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484127&idx=1&sn=bc9dfaaa522fdb2997f27db33bf4c098&chksm=fa59b6adcd2e3fbbf9d57271d5b95fed3d80821c46aa6983ff625aab24d4493c15d5cb760428
