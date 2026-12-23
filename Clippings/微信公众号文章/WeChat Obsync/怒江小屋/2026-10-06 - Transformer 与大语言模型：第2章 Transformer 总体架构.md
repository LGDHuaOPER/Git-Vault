---
source_url: "https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484490&idx=1&sn=a45651a542ec0a51baa588c25435d9ae&chksm=fa59b038cd2e392e471229e0ea2232365401f1d91f86f78c8448d47bfe433b93d83222b8a438"
title: "Transformer 与大语言模型：第2章 Transformer 总体架构"
account: "怒江小屋"
published_at: "2026-10-06 12:43:54"
saved_at: "2026-12-13 13:11:22"
sync_id: "art_15879aecefcc4e7ca00518450037eafb"
parse_status: "ok"
---

# Transformer 与大语言模型：第2章 Transformer 总体架构

# 第2章 Transformer 总体架构

> **本章目标：**
> 从整体上理解 Transformer 的结构，知道每个模块负责什么，以及为什么 GPT 只有 Decoder，BERT 只有 Encoder。

## 本章目录

- 2.1 Transformer 到底是什么？
- 2.2 为什么叫 Transformer？
- 2.3 Transformer 架构演进时间线
- 2.4 Transformer 的整体结构
- 2.5 Transformer 的数据入口：文字是如何变成向量的？
- 2.6 Encoder 的结构
- 2.7 Encoder 输出什么？
- 2.8 Decoder 的结构
- 2.9 为什么 Decoder 需要 Cross-Attention？
- 2.10 数据流：一句话是如何被翻译的？
- 2.11 完整数据流：Tensor Shape 如何变化？
- 2.12 为什么 BERT 只有 Encoder？
- 2.13 为什么 GPT 只有 Decoder？
- 2.14 三种架构对比
- 2.15 与 CNN / LSTM 的对比
- 2.16 本章核心思想
- 本章常见误区
- 本章总结
- 本章思考题
- 下一章预告

## 2.1 Transformer 到底是什么？

Transformer 是一种**神经网络架构**（不是某个具体模型），最初用于机器翻译。

例如：

```css
输入：I love AI
输出：我爱AI
```

Transformer 的核心思想只有一句话：

> **不要让信息一步一步传递，而是让每个 Token 直接从所有 Token 中拉取需要的信息。**

## 2.2 为什么叫 Transformer？

Transformer 的名字来自它的功能：

> **Transform（变换）一个序列的表示。**

输入是一串 Token 的向量，输出也是一串向量，但每个向量已经包含了整个句子的上下文信息。

## 2.3 Transformer 架构演进时间线

![](附件资源/Transformer%20与大语言模型：第2章%20Transformer%20总体架构/img_1.png)

**趋势**：2018年之后，生成类任务（对话、写作）统一走向 Decoder-Only；理解类任务（搜索、分类）仍然使用 Encoder-Only。

## 2.4 Transformer 的整体结构

原始 Transformer（2017 年论文）由两部分组成：

![](附件资源/Transformer%20与大语言模型：第2章%20Transformer%20总体架构/img_2.png)

- Encoder：理解输入句子
- Decoder：根据理解，生成输出句子

但这张图有一个让几乎所有初学者困惑的地方：

> **"目标序列"不就是已经翻译好的中文吗？既然已经知道答案了，为什么还要 Decoder 去翻译？**

答案是：**这张图画的是训练阶段，不是推理阶段。Transformer 有两种完全不同的工作模式。**

### Transformer 完整逻辑架构图

上面的黑盒图只告诉你"有两个盒子"，但看不到盒子里面长什么样。把 Encoder 和 Decoder 展开，Transformer 的**完整逻辑架构**是这样的：

![](附件资源/Transformer%20与大语言模型：第2章%20Transformer%20总体架构/img_3.png)

从这张图可以一眼看清 Transformer 的三条主线：

- 左侧 Encoder 栈 ：输入经过 Embedding + Position Encoding，向下堆叠 N 个 Encoder Block，最终输出 Context Vectors（每个 Token 一个向量）。
- 右侧 Decoder 栈 ：已生成的 Token 经过 Embedding + Position Encoding，向下堆叠 N 个 Decoder Block，顶端经 Linear + Softmax 得到下一个 Token 的概率分布。
- 中间的横向连接 ：Encoder 顶部的 Context Vectors 作为 K、V 送入每个 Decoder Block 的 Cross-Attention ——这正是 Decoder "听懂源句子"的通道（2.9 节会展开）。

> 📌 **本图中的 Encoder Block / Decoder Block 只画了名字，没有展开内部。** 它们内部的 Self-Attention、Cross-Attention、FFN、Add & LayerNorm 等子模块到底怎么连、怎么算，**第4章会逐个展开讲解**。本章先建立"整体长什么样"的全局印象，后面 2.6、2.8 会分别放大 Encoder 栈和 Decoder 栈，第4章再钻进单个 Block 的内部。

## 2.5 Transformer 的数据入口：文字是如何变成向量的？

在讲 Encoder 的内部结构之前，我们必须先回答一个问题：

> **Transformer 的第一层到底吃进去的是什么？**

答案是：**不是文字，不是 Token ID，而是向量矩阵。**

完整的入口流程：

![](附件资源/Transformer%20与大语言模型：第2章%20Transformer%20总体架构/img_4.png)

### 第一步：Tokenizer

把文字切成 Token，每个 Token 对应一个整数 ID：

```javascript
"I"    → 101
"love" → 2054
"AI"   → 993
```

Token ID 只是编号，没有数学意义（101 不代表"比 100 大一点"）。

### 第二步：Embedding Layer

一个查找表（参数矩阵），把每个整数 ID 映射到一个 d_model 维的向量：

```java
Embedding 矩阵形状：[vocab_size, d_model]
                    例如 [30000, 512]
Token ID = 2054 → 取第 2054 行 → 得到一个 512 维向量
```

经过 Embedding 后，Shape 变化：

```css
[3]        →    [3, 512]
(3个整数)       (3个512维向量)
```

### 第三步：Position Encoding

Transformer 的 Attention 是"所有 Token 同时计算"的，它**不知道谁在前谁在后**。

如果不加位置信息：

```javascript
"I love AI"  和  "AI love I"
→ 经过 Embedding 后，得到相同的三个向量（只是顺序不同）
→ Attention 会给出完全相同的结果！
```

所以必须加上位置信息，让 Transformer 知道每个 Token 在第几个位置：

```makefile
最终输入 = Token Embedding + Position Encoding
Shape: [3, 512] + [3, 512] = [3, 512]
```

> 📌 **第3章会详细讲** Tokenizer 的种类（BPE/WordPiece）、Position Encoding 的数学公式、以及为什么现代模型用 RoPE。这里只需要知道：进入 Encoder/Decoder Block 的是一个 **[seq_len, d_model] 的矩阵**。

### 两种 Embedding 的区分（避免后续混淆）

本书会出现两种"Embedding"，它们完全不同：

| 名称 | 位置 | 输入 | 输出 | 作用 |
| --- | --- | --- | --- | --- |
| ** Token Embedding Layer ** | Transformer 内部第一层 | Token ID（整数） | 向量（512维） | 把词变成向量 |
| ** Sentence Embedding ** | Embedding Model 的最终输出 | 一句话 | 一个语义向量（768维） | 用于 RAG 检索 |

第17章会详细讲 Sentence Embedding。现在只需要记住：这里讲的 Embedding 是 Token 级别的查表操作。

## 2.6 Encoder 的结构

Encoder 由 N 个相同的 Block 堆叠而成（原始论文 N=6）。

> ⚠️ **6 层不是固定的**。原始论文用 6 层是因为当时的计算资源和实验结果。现代模型远超这个数字：BERT 用 12/24 层，GPT-3 用 96 层，Llama 3 70B 用 80 层。层数是一个可调的超参数。

### Block 在 Encoder 中的位置

```
┌─────────────────────────┐
│        Encoder          │
├─────────────────────────┤
│   ┌─────────────────┐   │
│   │   Block 6       │   │
│   ├─────────────────┤   │
│   │   Block 5       │   │
│   ├─────────────────┤   │
│   │   Block 4       │   │
│   ├─────────────────┤   │
│   │   Block 3       │   │
│   ├─────────────────┤   │
│   │   Block 2       │   │
│   ├─────────────────┤   │
│   │   Block 1       │   │
│   └─────────────────┘   │
│           ↑             │
│    Embedding + Pos      │
└─────────────────────────┘
```

> 📌 **第4章就是展开讲一个 Block 的内部结构。** 当你读到第4章时，记住：你看到的那个 Block，就是上图中重复堆叠的基本单元。

![](附件资源/Transformer%20与大语言模型：第2章%20Transformer%20总体架构/img_5.png)

图中顶部的 “Input Embedding + Position Encoding” 就是 2.5 节讲的数据入口——经过 Tokenizer → Embedding → Position Encoding 之后得到的 [seq_len, d_model] 矩阵。

每个 Encoder Block 包含：

![](附件资源/Transformer%20与大语言模型：第2章%20Transformer%20总体架构/img_6.png)

## 2.7 Encoder 输出什么？

Encoder 的输出是一组向量，**每个 Token 对应一个向量**。

以  `I love AI` （3个Token）为例，Encoder 输出：

```css
[向量_I, 向量_love, 向量_AI]
```

每个向量的维度是 d_model（原始论文是 512）。

### ⚠️ 重要：Encoder 输出不是"一个向量"

这是初学者最容易搞错的地方：

```
❌ 错误理解：Encoder 把整句话压缩成一个 512 维向量
✅ 正确理解：Encoder 输出 N 个 512 维向量（N = Token 数量）
```

| 输入 | Token 数 | Encoder 输出 Shape |
| --- | --- | --- |
| I love AI | 3 | [3, 512] |
| I love deep learning | 4 | [4, 512] |
| Hello | 1 | [1, 512] |

这些向量不是简单的词向量，而是**包含了整个句子上下文信息的表示**。经过 6 层 Attention 之后，“I” 的向量已经"知道"了 “love” 和 “AI” 的信息。

> 💡 **这个 Shape 非常重要**：后面的 Embedding Model（第17章）输出的就是对这些向量做 Mean Pooling（平均）或取 [CLS] Token，得到一个句子级别的向量。

## 2.8 Decoder 的结构

Decoder 也由 N 个 Block 堆叠，但每个 Block 比 Encoder **多了一个 Cross-Attention 模块**（用于从 Encoder 输出中拉取源句子的信息）。

### Block 在 Decoder 中的位置

```
┌─────────────────────────────┐
│         Decoder             │
├─────────────────────────────┤
│   ┌─────────────────────┐   │
│   │   Block 6           │   │
│   ├─────────────────────┤   │
│   │   Block 5           │   │
│   ├─────────────────────┤   │
│   │   Block 4           │   │
│   ├─────────────────────┤   │
│   │   Block 3           │   │
│   ├─────────────────────┤   │
│   │   Block 2           │   │
│   ├─────────────────────┤   │
│   │   Block 1           │   │  ← 接收 Encoder 输出
│   └─────────────────────┘   │
│            ↑                │
│     Embedding + Pos         │
│     (目标语言Token)          │
└─────────────────────────────┘
```

对比：

```java
Encoder Block = Self-Attention → FFN            （2个子模块）
Decoder Block = Masked Self-Attention → Cross-Attention → FFN （3个子模块）
                                        ↑
                                    这是多出来的
```

![](附件资源/Transformer%20与大语言模型：第2章%20Transformer%20总体架构/img_7.png)

Decoder Block 的三个子模块：

- Masked Self-Attention ：只看已经生成的 Token，不能偷看未来
- Cross-Attention ：与 Encoder 的输出交互，获取源句子信息（第13章详细讲解公式和实现）
- Feed Forward ：逐位置的全连接网络

### 什么是 Masked Self-Attention？

Encoder 的 Self-Attention 是"双向"的——每个 Token 可以看到所有其他 Token。

但 Decoder 不行。因为生成第 3 个字的时候，第 4、5 个字还没有生成，不能偷看。

所以 Decoder 用一个 **Mask（掩码）** 把未来的 Token 遮住：

```javascript
生成"爱"时能看到的 Token：
  我  爱  AI
我 [✓   ✗   ✗]   ← "我"只能看到自己
爱 [✓   ✓   ✗]   ← "爱"能看到"我"和自己，看不到"AI"
AI [✓   ✓   ✓]   ← "AI"能看到所有（它是最后一个）
```

这就是"Masked"的含义——用掩码把右上角（未来）遮住。也叫 **Causal Attention（因果注意力）**，因为只有"过去能影响未来"，不允许"未来影响过去"。

> 📌 第13章会详细讲 Causal Mask 的实现和数学原理。这里只需要记住：Masked = 遮住未来。

## 2.9 为什么 Decoder 需要 Cross-Attention？

这是一个初学者很少问、但非常关键的问题。

假设我们要翻译  `I love AI`  →  `我爱AI` 。Decoder 正在生成第二个字"爱"。

**如果没有 Cross-Attention**：

Decoder 只看到自己已经生成的"我"，它怎么知道下一个字是"爱"而不是"是"或"想"？它根本不知道源句子里有 “love” 这个词！

**有了 Cross-Attention**：

Decoder 生成"爱"的时候，通过 Cross-Attention 去 Encoder 输出中查找：

```javascript
Decoder（Q）："我已经生成了'我'，下一个字应该是什么？让我看看源句子..."
Encoder（K,V）："源句子有 I、love、AI 三个词的表示，请自取。"
Decoder：找到 'love' 的相关度最高 → 生成 '爱'
```

**生活类比**：

> Cross-Attention 就像**同声传译员的耳机**。翻译员（Decoder）一边说中文，一边通过耳机（Cross-Attention）听源语言（Encoder输出）。如果拔掉耳机，翻译员就是在瞎编——只能根据已经说过的中文来猜下一个字。

> 📌 Cross-Attention 的数学公式和 Self-Attention 完全相同（都是 Q·K^T → Softmax → ×V），唯一区别是 Q 来自 Decoder、K/V 来自 Encoder。第6章讲 Self-Attention 公式，第13章讲 Cross-Attention 的具体实现和 Q/K/V 角色。

## 2.10 数据流：一句话是如何被翻译的？

以翻译  `I love AI`  →  `我爱AI`  为例：

![](附件资源/Transformer%20与大语言模型：第2章%20Transformer%20总体架构/img_8.png)

注意：上图展示的是**推理时**的流程（Decoder 逐个生成 Token）。训练时 Decoder 的工作方式不同——会一次性输入完整目标序列，利用 Mask 防止偷看未来。这涉及 Teacher Forcing 和自回归生成的区别，详见第13章。

## 2.11 完整数据流：Tensor Shape 如何变化？

以  `I love AI`  →  `我爱AI`  为例，追踪完整的 Shape 变化：

![](附件资源/Transformer%20与大语言模型：第2章%20Transformer%20总体架构/img_9.png)

**关键观察**：

| 阶段 | Shape | 说明 |
| --- | --- | --- |
| 原始文本 | 字符串 | “I love AI” |
| Tokenizer 后 | [3] | 3个Token ID |
| Embedding 后 | [3, 512] | 每个Token变成512维向量 |
| Encoder 输出 | [3, 512] | Shape不变！但语义变了 |
| Decoder 每步输出 | [已生成长度, 512] | 逐步增长 |
| Linear 投影 | [vocab_size] | 映射到词表大小 |
| Softmax | [vocab_size] | 概率分布，取最大 |

### 为什么上图只生成了一个"我"？

因为 **Decoder 不是一次生成整句话，而是循环多次、每次生成一个 Token**。

上面的 Shape 图展示的是"一次 Forward"的流程。完整的翻译过程需要多次循环：

```xml
时间 →
───────────────────────────────────────────────────────────
Encoder（只执行一次）：
  I love AI  →  [3, 512] Context Vectors  ✓ 完成
───────────────────────────────────────────────────────────
Decoder（循环执行 4 次）：
  第1次 Forward
  输入: <BOS>           → 预测: 我
  第2次 Forward
  输入: <BOS> 我        → 预测: 爱
  第3次 Forward
  输入: <BOS> 我 爱     → 预测: AI
  第4次 Forward
  输入: <BOS> 我 爱 AI  → 预测: <EOS> ← 停止
───────────────────────────────────────────────────────────
```

每次 Forward 时，Decoder 都会通过 Cross-Attention 查看同一份 Encoder 输出（[3, 512]），但 Decoder 自身的输入逐步增长：

| 第几次 | Decoder 输入长度 | Decoder 输入 Shape | 预测结果 |
| --- | --- | --- | --- |
| 1 | 1 | [1, 512] | 我 |
| 2 | 2 | [2, 512] | 爱 |
| 3 | 3 | [3, 512] | AI |
| 4 | 4 | [4, 512] |  |

> 💡 这就是为什么 Decoder 推理比 Encoder 慢——Encoder 一次并行处理所有 Token，Decoder 必须串行循环生成。第15章的 **KV Cache** 就是为了减少这种重复计算。

> 📌 **记住这张表**。后面每一章，我们都会回来看：当前讲的模块，对应这张表的哪一步。

## 2.12 为什么 BERT 只有 Encoder？

BERT 的任务是：

> **理解一句话的含义（用于分类、问答、Embedding 等）。**

这是一个**双向理解**的任务，需要同时看左边和右边的 Token。

所以 BERT 只保留 Encoder，去掉了 Decoder。

![](附件资源/Transformer%20与大语言模型：第2章%20Transformer%20总体架构/img_10.png)

每个 Token 都可以和所有其他 Token 直接交互。

## 2.13 为什么 GPT 只有 Decoder？

GPT 的任务是：

> **给定前面的 Token，预测下一个 Token。**

这是一个**单向**的任务，不需要"翻译"另一个句子，只需要"续写"。

### GPT 不需要 Encoder 的历史脉络

![](附件资源/Transformer%20与大语言模型：第2章%20Transformer%20总体架构/img_11.png)

**为什么续写不需要 Encoder？**

翻译任务：有一个"源句子"需要理解 → 需要 Encoder。

续写任务：没有"源句子"，只有"前面已经说过的话" → 前文已经在 Decoder 自己的 Masked Self-Attention 中了。

![](附件资源/Transformer%20与大语言模型：第2章%20Transformer%20总体架构/img_12.png)

GPT 的 Decoder 只有 Masked Self-Attention + FFN，没有 Cross-Attention（因为没有 Encoder 可以交互）。

> 💡 **一句话**：翻译需要"听源语言"（Cross-Attention），续写只需要"记住自己说过什么"（Masked Self-Attention）。

你可能会追问：**没有 Encoder，GPT 怎么还能翻译、理解多语言？** 答案是：用户的整个 Prompt（包括源语言句子）对 Decoder 来说都是"已经可见的过去"，所以它已经拥有了全部上下文来做理解。第14章会详细解释这个问题。

## 2.14 三种架构对比

| 架构 | 代表模型 | 有 Encoder | 有 Decoder | 适合任务 |
| --- | --- | --- | --- | --- |
| Encoder-Decoder | 原始 Transformer, T5 | ✅ | ✅ | 翻译、摘要 |
| Encoder Only | BERT, RoBERTa, BGE | ✅ | ❌ | 理解、分类、Embedding |
| Decoder Only | GPT, Qwen, Llama | ❌ | ✅ | 生成、对话 |

## 2.15 与 CNN / LSTM 的对比

Transformer 出现之前，处理序列数据主要有两种架构：

- CNN（卷积神经网络） ：最初为图像设计，用固定大小的卷积核扫描数据。后来也被用于文本（如 TextCNN），优势是可以并行计算，但卷积核大小有限，一次只能看局部信息。
- LSTM（长短期记忆网络） ：专门为序列设计，逐步读取 Token 并更新记忆。能捕捉上下文关系，但必须串行计算，无法充分利用 GPU。

Transformer 的出现正是为了**同时解决 CNN 的局部感受野问题和 LSTM 的串行计算问题**。下表展示了三者的核心区别：

| 内容 | CNN | LSTM | Transformer |
| --- | --- | --- | --- |
| 感受野 | 局部 | 顺序扩展 | 全局 |
| 是否并行 | ✅ | ❌ | ✅ |
| 长距离依赖 | 一般 | 较好 | 很强 |
| 参数共享 | ✅ | ✅ | ✅ |
| 主要机制 | 卷积 | 门控 | Attention |
| 位置信息 | 隐式（卷积顺序） | 隐式（时间步） | 显式（Position Encoding） |

> 💡 第1章详细讲解了 RNN/LSTM/GRU 的原理和局限。这里只做架构层面的对比总结。

## 2.16 本章核心思想

> **Transformer 是一种架构，不是一个模型。**

这句话非常重要。很多初学者认为 “Transformer = GPT”，但实际上：

| 概念 | 是什么 | 类比 |
| --- | --- | --- |
| Transformer | 一种架构设计 | 建筑图纸 |
| GPT | 基于 Transformer 的具体模型 | 按图纸建的一栋楼 |
| BERT | 基于 Transformer 的另一个模型 | 按同一图纸建的另一栋楼 |
| Qwen | 基于 Transformer 的又一个模型 | 又一栋楼 |

就像"卷积神经网络"是架构，ResNet、VGG、EfficientNet 是具体模型一样。

## 本章常见误区

| 误区 | 正确理解 |
| --- | --- |
| ❌ Transformer = GPT | ✅ Transformer 是架构，GPT/BERT/Qwen 都是基于它的具体模型 |
| ❌ Encoder 输出一个向量代表整句话 | ✅ Encoder 输出 N 个向量（N=Token数），每个 Token 一个 |
| ❌ Decoder 一定能聊天 | ✅ 原始 Transformer 的 Decoder 只是做翻译，需要 RLHF 才能聊天 |
| ❌ Transformer 一定有 Encoder + Decoder | ✅ 可以只用其中一个，GPT 只有 Decoder，BERT 只有 Encoder |
| ❌ Encoder 和 Decoder 的 Block 数量必须是 6 | ✅ 6 只是论文设置，现代模型用 12~96 层 |
| ❌ GPT 没有 Encoder 就无法理解文本 | ✅ Masked Self-Attention 本身就在做理解，只是单向的 |

## 本章总结

![](附件资源/Transformer%20与大语言模型：第2章%20Transformer%20总体架构/img_13.png)

三句话总结本章：

- Transformer = Encoder（理解）+ Decoder（生成）
- GPT 只要 Decoder，因为它只做生成
- BERT 只要 Encoder，因为它只做理解

## 本章思考题

- 为什么 Encoder 可以双向 Attention，而 Decoder 必须单向（Masked）？
- 如果你要做一个中英文翻译模型，你会选择哪种架构？为什么？
- Embedding Model（如 BGE）为什么选择 Encoder-Only 架构？
- GPT 的 Decoder 和原始 Transformer 的 Decoder 有什么区别？

## 下一章预告

下一章我们进入 **输入是如何进入 Transformer 的**。

这一章将回答：

- 文字是如何变成数字的？（Tokenizer）
- 数字是如何变成向量的？（Embedding）
- Transformer 为什么不认识顺序？（Position Encoding）
- RoPE 是什么？为什么 Qwen 和 Llama 都用它？

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484490&idx=1&sn=a45651a542ec0a51baa588c25435d9ae&chksm=fa59b038cd2e392e471229e0ea2232365401f1d91f86f78c8448d47bfe433b93d83222b8a438
