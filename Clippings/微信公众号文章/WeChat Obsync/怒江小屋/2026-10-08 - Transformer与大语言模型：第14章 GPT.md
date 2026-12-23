---
source_url: "https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484576&idx=1&sn=7b11715233be08047136956a60740835&chksm=fa59b0d2cd2e39c4f9d9bc63f0234ac9f9bb3349de944740c0716eeac9f7bb3eee9a9879493e"
title: "Transformer与大语言模型：第14章 GPT"
account: "怒江小屋"
published_at: "2026-10-08 22:40:25"
saved_at: "2026-12-13 13:12:14"
sync_id: "art_26f6b04c3eda4ade805033733d077a82"
parse_status: "ok"
---

# Transformer与大语言模型：第14章 GPT

# 第14章 GPT

> **本章目标：**
> 理解 GPT 的 Decoder-Only 架构，Next Token Prediction 的工作原理，以及为什么 GPT 能聊天。

## 本章目录

- 14.1 GPT 是什么？
- 14.2 GPT 为什么采用 Decoder-Only 架构？
- 14.3 GPT 最核心的训练任务：Next Token Prediction
- 14.4 Causal Mask：为什么不能看到答案？
- 14.5 GPT 的架构
- 14.6 GPT 的生成过程
- 14.7 为什么 GPT 能聊天？
- 14.8 GPT 系列的演进
- 14.9 从 GPT 到 ChatGPT：Instruction Tuning 与 RLHF
- 14.10 GPT 的 Tokenizer
- 14.11 TensorFlow 实现（简化版 GPT）
- 14.12 采样策略
- 14.13 GPT 完整推理流程：从 Prompt 到输出
- 14.14 GPT 为什么不是"数据库"？
- 14.15 GPT、BERT、RAG 的关系
- 本章总结
- 本章思考题
- 下一章预告

## 14.1 GPT 是什么？

GPT（Generative Pre-trained Transformer）是 OpenAI 发布的语言模型系列。

核心思想：

> **在大量文本上预训练，学会预测下一个 Token，然后微调用于各种任务。**

## 14.2 GPT 为什么采用 Decoder-Only 架构？

原始 Transformer 包含 Encoder + Decoder。其中：

- Encoder 更适合理解和编码输入序列（BERT 走的这条路）
- Decoder 更适合根据已有上下文生成输出序列

GPT 的核心目标是**生成**，因此选择了 Decoder 作为基础。但它没有使用原始 Decoder 的全部结构：

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_1.png)

GPT 去掉了 Cross-Attention——因为它没有 Encoder，不需要"关注编码器的输出"。

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_2.png)

## 14.3 GPT 最核心的训练任务：Next Token Prediction

GPT 的预训练任务非常简单：

> **给定前面的 Token，预测下一个 Token。**

```makefile
输入: I love deep
预测: learning
输入: I love deep learning
预测: .
输入: The capital of France is
预测: Paris
```

以  `I love deep learning .`  为例，GPT 学习的是一系列条件概率：

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_3.png)

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_4.png)

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_5.png)

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_6.png)

统一写成：

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_7.png)

这个任务看起来简单，但要做好，模型必须理解语法、语义、记住事实知识、理解上下文。

### 14.3.1 一整句话如何变成训练数据？

关键做法：把序列**错开一位**，输入是原序列，目标是右移一位的序列。

```http
Input:   I    love  deep      learning
Target:  love deep  learning  .
```

即：

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_8.png)

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_9.png)

对应关系：

```css
输入位置                  预测目标
I                         → love
I love                    → deep
I love deep               → learning
I love deep learning      → .
```

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_10.png)

## 14.4 Causal Mask：为什么不能看到答案？

训练时我们明明知道整个句子  `I love deep learning .` ——那模型预测  `love`  时会不会直接从输入里"偷看"到答案？

会。所以 GPT 必须使用 **Causal Mask（因果掩码）**：

> **当前位置只能看到自己和过去，不能看到未来。**

```css
             I   love  deep  learning
I            ✓    ✗     ✗      ✗
love         ✓    ✓     ✗      ✗
deep         ✓    ✓     ✓      ✗
learning     ✓    ✓     ✓      ✓
```

### 14.4.1 Causal Mask 的数学形式

标准 Self-Attention：

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_11.png)

加入 Causal Mask 后：

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_12.png)

其中：

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_13.png)

未来位置加上

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_14.png)

，经过 Softmax 后

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_15.png)

，权重变为 0。

> **注意**：Causal Mask 并不会删除未来 Token。所有 Token 仍然存在、正常参与 Q/K/V 计算，只是未来 Token 对当前位置的**注意力权重被置零**——即未来 Token 无法对当前位置产生信息贡献。

### 14.4.2 为什么训练时可以并行，推理时却不行？

这是 Transformer 相比 RNN 的一个重大优势，也是理解 GPT 的关键。

**训练阶段：已知完整答案 → 可以并行**

因为训练时整句话  `I love deep learning .`  是已知的，配合 Causal Mask，可以**一次 Forward 同时计算所有位置的预测**：

```makefile
一次输入: I love deep learning
通过 Causal Mask 同时计算:
  I                    → love
  I love               → deep
  I love deep          → learning
  I love deep learning → .
```

原理是 Self-Attention 本质是矩阵运算：一次

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_16.png)

就得到

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_17.png)

的 Score 矩阵，Causal Mask 保证每个位置只用到它左边的信息。GPU 一次并行完成所有位置。

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_18.png)

**推理阶段：不知道答案 → 只能串行**

推理时我们不知道未来的 Token，只能用刚生成的 Token 作为下一步的输入：

```css
I love deep → learning → I love deep learning → . → ...
```

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_19.png)

## 14.5 GPT 的架构

GPT 是纯 Decoder 架构（去掉了 Cross-Attention）：

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_20.png)

## 14.6 GPT 的生成过程

GPT 是**自回归（Autoregressive）生成**：

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_21.png)

每次生成一个 Token，然后把它追加到输入，再预测下一个。

## 14.7 为什么 GPT 能聊天？

GPT 本身只是一个"续写"模型，它不知道什么是"聊天"。

让 GPT 能聊天的关键是 **Prompt 格式**：

```makefile
Human: 你好，请介绍一下自己。
Assistant: 我是一个AI助手，我可以...
Human: 你能做什么？
Assistant:
```

GPT 看到这个格式，会"续写"  `Assistant:`  后面的内容。

这就是 **Instruction Tuning（指令微调）** 的基础思想。

### 14.7.1 等等——只是续写，怎么就"理解"了？

这是一个深刻的问题。如果 GPT 只是在预测下一个 Token，它是怎么做到"理解问题并回答"的？

答案分三个层面：

**层面一：Next Token Prediction 隐含了理解**

要准确预测下一个词，模型**必须**理解上下文。例如：

```javascript
输入: "法国的首都是"
预测: "巴黎"
```

要正确预测"巴黎"，模型必须"知道"法国的首都是巴黎。这意味着在训练过程中，模型被迫学习了语法、语义、逻辑、世界知识——所有这些都是为了更好地预测下一个词。

**层面二：Masked Self-Attention 本身就在做"理解"**

虽然是单向的，但当 GPT 处理到第 N 个 Token 时，该位置的向量已经通过多层 Attention **看过了前面所有 Token**。

```javascript
输入: "What is the capital of France ?"
处理到 "?" 时，这个位置的向量经过 96 层 Attention 后，
已经融合了 "What" "is" "capital" "France" 的全部信息。
→ 这个向量就是对整个问题的"理解"。
→ 基于这个理解来续写答案。
```

**层面三：规模带来涌现**

当模型足够大（175B+参数）、训练数据足够多时，"续写"能力涌现出了推理、规划、多步问答等高级能力。这被称为 **Emergent Abilities（涌现能力）**。

> **一句话总结**：GPT 不是"先理解再回答"，而是"理解就隐含在预测下一个词的过程中"。每一层 Attention 都在做理解，最后一层的输出就是理解的结果，接下来的词就是基于理解生成的回答。

### 14.7.2 没有 Encoder，怎么还能翻译和理解多语言？

很多人以为"Encoder = 理解，Decoder = 生成"，所以没有 Encoder 就无法理解。

**这是错误的。**

关键在于：**整个 Prompt 对 Decoder 来说都是"过去"，已经全部可见。**

```swift
用户输入：
  "请把下面英文翻译成中文：I love AI"
模型实际看到的（全部在左边，已经是"过去"）：
  请 把 下面 英文 翻译 成 中文 ： I love AI
开始预测时，上面所有 Token 都已通过 Masked Self-Attention 完成编码。
→ 虽然是单向的，但整个英文句子都已被"理解"了。
→ 然后基于这个理解，预测：我 爱 AI
```

所以 Decoder 的"理解"和 Encoder 的区别只是：

|  | Encoder（BERT） | Decoder（GPT） |
| --- | --- | --- |
| Attention 方向 | 双向（每个词看所有词） | 单向（每个词只看左边） |
| 整个输入可见？ | ✅ 一次性全部可见 | ✅ 在生成第一个输出 Token 时，整个 Prompt 已全部可见 |
| 理解能力 | 强（双向更精确） | 强（足够多层 + 足够多数据后，接近双向） |

**为什么还能多语言？**

因为训练数据包含了数万亿 Token 的多语言文本，模型自然学会了：

- 看到"Translate into Chinese:"后面应该生成中文
- 看到"请回答"后面应该用中文回答
- “cat”、“猫”、"ねこ"在 Embedding 空间中距离很近（跨语言语义对齐）

这些能力不是因为有 Encoder，而是因为**预测下一个 Token 的目标迫使模型学会了语言之间的对应关系**。

> **更深层的理解**：LLM 没有一个独立的"理解模块"。所谓理解，就是为了更准确预测下一个 Token 而形成的内部表示。翻译、问答、推理、代码生成，都只是"预测下一个 Token"的自然涌现。

### 14.7.3 Hidden State 到底保存了什么？

每个 Token 经过多层 Transformer Block 后，得到的向量（Hidden State）不仅仅是"语义"。它实际上编码了模型当前的全部"理解状态"：

| Hidden State 中编码的信息 | 作用 |
| --- | --- |
| 语义（当前词是什么意思） | 选择正确的下一个词 |
| 语法（当前是主语/动词/宾语…） | 保证语法正确 |
| 当前语言（中文/英文/日文） | 保持语言一致性 |
| 上下文（之前说了什么） | 保持话题连贯 |
| 角色/语气（正式/口语/专业） | 保持风格一致 |
| 推理过程（逻辑链条） | 支持多步推理 |

这些信息**不是存储在某个特定变量里**，而是分散编码在 512/4096 维向量的各个维度中。模型通过训练自然学会了把这些信息融合到 Hidden State 里。

### 14.7.4 为什么 GPT 不会突然从中文跳到英文？

GPT 的词表包含所有语言的 Token，数学上每一步都可以输出任何语言的词。那为什么通常能保持语言一致？

**答案：Hidden State 编码了"当前语言"信息。**

```powershell
已生成: "我 爱"
此时 Hidden State 中隐含:
  - 当前语言 = 中文
  - 语法位置 = 即将生成宾语
  - 语义 = 表达喜爱的对象
→ Softmax 时，中文Token概率远高于英文Token
→ "AI" 概率 0.9, "love" 概率 0.0001
```

**这不是规则编程，而是训练出来的**：

- 训练数据中"我 爱 AI"出现百万次，"我 love AI"出现0次
- Loss 不断惩罚混合输出 → 模型学会保持语言一致

> 💡 但这也解释了为什么 ChatGPT 有时会中英混合（如"学习 Transformer architecture"）——因为训练语料中确实存在这种混合写法，模型认为这是合理的。

## 14.8 GPT 系列的演进

| 版本 | 年份 | 参数量 | 特点 |
| --- | --- | --- | --- |
| GPT-1 | 2018 | 117M | 首次提出 GPT |
| GPT-2 | 2019 | 1.5B | 零样本学习 |
| GPT-3 | 2020 | 175B | 少样本学习，涌现能力 |
| InstructGPT | 2022 | 175B | RLHF 对齐 |
| ChatGPT | 2022 | 未公开 | 对话优化 |
| GPT-4 | 2023 | 未公开 | 多模态 |

## 14.9 从 GPT 到 ChatGPT：Instruction Tuning 与 RLHF

GPT-3 虽然强大，但不一定按照人类意图回答。

### 14.9.1 Instruction Tuning：让 GPT 学会"听指令"

仅仅训练 Next Token Prediction，还不意味着模型会很好地执行人类指令。例如输入"解释一下 Transformer"，普通预训练模型可能只是继续写"Transformer 是…"，但不一定按照我们希望的方式回答。

因此需要 **Instruction Tuning（指令微调）**，用大量"指令 → 理想回答"的数据训练：

```makefile
指令: 解释 Transformer 的 Self-Attention。
理想回答: Self-Attention 是一种让每个 Token 关注序列中其他 Token 的机制...
```

模型学习从  `Instruction`  映射到符合要求的  `Response` ，于是开始更好地遵循用户问题、格式要求、角色要求和输出约束。

### 14.9.2 RLHF：与人类偏好对齐

在指令微调的基础上，ChatGPT 进一步使用 **RLHF（Reinforcement Learning from Human Feedback）**：

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_22.png)

整体演进路线：

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_23.png)

> 注意：不同 GPT 产品的具体训练流程和算法会有差异，本章只建立概念框架。

## 14.10 GPT 的 Tokenizer

GPT 使用 BPE（Byte Pair Encoding）Tokenizer：

```css
"Hello, world!" → ["Hello", ",", " world", "!"]
→ [15496, 11, 995, 0]
```

GPT-4 的词表大小约为 100,000。

## 14.11 TensorFlow 实现（简化版 GPT）

```python
import tensorflow as tf
class GPTBlock(tf.keras.layers.Layer):
    def __init__(self, d_model, num_heads, dff, dropout_rate=0.1):
        super().__init__()
        self.attention = tf.keras.layers.MultiHeadAttention(
            num_heads=num_heads, key_dim=d_model // num_heads
        )
        self.ffn = tf.keras.Sequential([
            tf.keras.layers.Dense(dff, activation='gelu'),
            tf.keras.layers.Dense(d_model),
            tf.keras.layers.Dropout(dropout_rate)
        ])
        self.norm1 = tf.keras.layers.LayerNormalization(epsilon=1e-5)
        self.norm2 = tf.keras.layers.LayerNormalization(epsilon=1e-5)
    def call(self, x, causal_mask=None, training=False):
        # Pre-Norm + Masked Self-Attention
        normed = self.norm1(x)
        attn = self.attention(normed, normed, attention_mask=causal_mask)
        x = x + attn
        # Pre-Norm + FFN
        x = x + self.ffn(self.norm2(x), training=training)
        return x
class SimpleGPT(tf.keras.Model):
    def __init__(self, vocab_size, d_model, num_heads, dff, num_layers, max_seq_len):
        super().__init__()
        self.token_emb = tf.keras.layers.Embedding(vocab_size, d_model)
        self.pos_emb = tf.keras.layers.Embedding(max_seq_len, d_model)
        self.blocks = [GPTBlock(d_model, num_heads, dff) for _ in range(num_layers)]
        self.norm = tf.keras.layers.LayerNormalization(epsilon=1e-5)
        self.lm_head = tf.keras.layers.Dense(vocab_size, use_bias=False)
    def call(self, token_ids, training=False):
        seq_len = tf.shape(token_ids)[1]
        positions = tf.range(seq_len)[tf.newaxis, :]
        x = self.token_emb(token_ids) + self.pos_emb(positions)
        # 创建 Causal Mask
        causal_mask = 1 - tf.linalg.band_part(
            tf.ones((seq_len, seq_len)), -1, 0
        )
        causal_mask = causal_mask[tf.newaxis, tf.newaxis, :, :]
        for block in self.blocks:
            x = block(x, causal_mask=causal_mask, training=training)
        x = self.norm(x)
        logits = self.lm_head(x)  # [batch, seq, vocab_size]
        return logits
    def generate(self, prompt_ids, max_new_tokens=50, temperature=1.0):
        """自回归生成"""
        generated = list(prompt_ids[0].numpy())
        for _ in range(max_new_tokens):
            input_ids = tf.constant([generated])
            logits = self(input_ids)
            next_logits = logits[0, -1, :] / temperature  # 取最后一个位置
            next_token = tf.random.categorical(
                next_logits[tf.newaxis, :], num_samples=1
            )[0, 0].numpy()
            generated.append(next_token)
        return generated
```

### 14.11.1 Linear Projection：Hidden State 如何变成 Token

GPT 经过所有 Transformer Block 后，最后一个位置的 Hidden State 是一个 [d_model] 维向量（如512维）。但词表有几万个 Token——怎么从512维变成几万维的概率分布？

**答案：再乘一个矩阵。**

```cs
Hidden State    ×    Projection Matrix    =    Logits
[1, 512]             [512, vocab_size]         [1, vocab_size]
                     (如 [512, 50000])         (50000个分数)
```

这个 Projection Matrix（代码中通常叫  `lm_head` ）的**每一列对应词表中的一个 Token**。

#### 本质：与词表做相似度比较

Hidden State 乘 Projection Matrix 的每一列，本质上就是在问：

> **当前 Hidden State 和词表中哪个 Token 的向量最像？**

这和 Attention 中 QK^T 计算相关性是**同一种数学操作**（向量点积 = 相似度）。

#### Weight Tying：Embedding 和 Projection 共享参数

Projection Matrix 的实现有**两种方式**：

**方式一：独立矩阵（不共享）**

 `lm_head`  是一个全新的、独立训练的矩阵，和输入的 Embedding Table 没有参数关系：

```ini
self.token_emb = tf.keras.layers.Embedding(vocab_size, d_model)  # 输入用
self.lm_head   = tf.keras.layers.Dense(vocab_size, use_bias=False)  # 输出用，独立参数
```

> **本章前面的  `SimpleGPT`  代码用的就是这种方式**—— `lm_head`  是独立的  `Dense`  层，便于直观理解"投影"这个操作。

**方式二：Weight Tying（共享参数）**

很多现代模型（GPT-2、Llama、Qwen）采用 Weight Tying——不单独训练 Projection Matrix，直接复用 Embedding Table 的转置：

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_24.png)

```css
Embedding Table:   [vocab_size, d_model]   每一行 = 一个 Token 的向量
Projection:        [d_model, vocab_size]   直接用 Embedding 的转置
```

**为什么可以共享？** 因为 Embedding 和 Projection 是互逆的两件事，共享同一套"Token 语义坐标"：

| 阶段 | 操作 | 用 Embedding Table 的方式 |
| --- | --- | --- |
| 输入 Embedding | Token ID → 向量 | ** 查表 ** ：取出第 ID 行 |
| 输出 Projection | 向量 → 每个 Token 的分数 | ** 点积 ** ：Hidden State 和每一行做点积（= 乘转置） |

Embedding Table 的第

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_25.png)

行就是"Token  在语义空间的位置"。输入时按 ID 取出位置向量，输出时问"Hidden State 离哪个位置最近"——同一张表既能"查"又能"比"，转置一下即可。

**两种方式对比：**

|  | 独立矩阵 | Weight Tying |
| --- | --- | --- |
| 参数量 | 多一个  `vocab_size × d_model`  矩阵 | 省下这个矩阵 |
| 语义一致性 | 输入/输出各学各的 | 输入/输出共享语义空间，更一致 |
| 过拟合风险 | 略高 | 更低（参数少） |
| 典型使用 | 教学、部分特殊架构 | GPT-2、Llama、Qwen 等主流模型 |

> 💡 **哪种更好？** 对标准语言模型，**Weight Tying 通常更好**——省下大量参数（以 Llama 为例约 1.3 亿参数），效果还持平甚至更优，是经过大规模验证的工业标准。独立矩阵理论上表达能力上限更高，但在实践中收益有限。本章  `SimpleGPT`  用独立矩阵是为了教学直观，真实项目建议改成 Weight Tying。

## 14.12 采样策略

Logits 经过 Softmax 变成概率后，还需要决定**如何从概率中选 Token**。这不属于 Transformer 本身，而是推理时的解码算法。

> ⚠️ 同一个模型，不改任何参数，仅换采样策略就能让输出变得保守或发散。

### Greedy Decoding（贪心）

```ini
next_token = argmax(probability)
```

永远选概率最高的。**缺点**：容易陷入重复（“很好很好很好…”），因为输出的 Token 又成为下一步的输入，形成正反馈循环。

### Temperature（温度）

**数学原理**：在 Softmax 前把 Logits 除以 T。

```css
原始 Logits:  [8, 7, 2]
T=1:  Softmax([8, 7, 2])   → [0.72, 0.27, 0.01]  ← 正常
T=2:  Softmax([4, 3.5, 1]) → [0.49, 0.40, 0.11]  ← 更平均（更随机）
T=0.5: Softmax([16, 14, 4]) → [0.88, 0.12, 0.00] ← 更集中（更确定）
```

Temperature 控制的不是"随机性"，而是**放大或缩小 Logits 之间的差距**。差距小→概率平均→采样更随机；差距大→赢者通吃→接近Greedy。

### Top-k

只保留概率最高的 k 个 Token，其余概率设为0，重新归一化后采样。避免抽到极低概率的荒谬词。

### Top-p（Nucleus Sampling）

从高到低累加概率，直到累计达到 p（如0.9），只在这些 Token 中采样。比 Top-k 更灵活——模型越确定，候选越少；越不确定，候选越多。

| 策略 | 说明 | 特点 |
| --- | --- | --- |
| Greedy | 选最大 | 确定性，易重复 |
| Temperature | 除以T再Softmax | 控制分布尖锐/平滑 |
| Top-k | 保留前k个 | 固定候选数 |
| Top-p | 累计概率达p | 自适应候选数 |

```apache
def sample_with_temperature(logits, temperature=1.0, top_k=50):
    logits = logits / temperature
    # Top-k 过滤
    top_k_logits, top_k_indices = tf.math.top_k(logits, k=top_k)
    # 采样
    sampled = tf.random.categorical(top_k_logits[tf.newaxis], num_samples=1)
    return tf.gather(top_k_indices, sampled[0, 0])
```

## 14.13 GPT 完整推理流程：从 Prompt 到输出

以  `Translate into Chinese: I love AI`  →  `我爱AI`  为例，追踪一次完整的推理过程：

### 第一轮（处理 Prompt + 生成第一个 Token）

```powershell
Step 1: Tokenizer
  "Translate into Chinese: I love AI" → [8912, 281, 5318, 58, 42, 891, 531]  (7个Token ID)
Step 2: Embedding + Position
  [7] → [7, 512]  → H₀
Step 3: Transformer Block × N
  H₀ → Block1 → Block2 → ... → Block32 → H_final  (Shape仍是[7, 512])
Step 4: 取最后一个 Token 的 Hidden State
  H_final[6] → [512]  ← 只用最后一个位置！因为它融合了整个上下文
Step 5: Linear Projection
  [512] × [512, vocab_size] → [vocab_size]  (Logits)
Step 6: Softmax → Sampling
  "我" 概率最高 → 输出 "我"
同时：每层的 K/V 存入 KV Cache（7个Token × 32层）
```

### 第二轮（利用 Cache + 生成第二个 Token）

```powershell
输入：只有新Token "我"（不是重新输入整个Prompt！）
Step 1: Embedding("我") → [1, 512]
Step 2: 每层 Attention 时：
  - Q_new：来自 "我" 的 Hidden State（只有1个向量）
  - K/V：从 Cache 读取历史7个Token的 + 新算 "我" 的 → 共8个
  - Score矩阵：[1, 8]（不是[8,8]！只算新Token对所有历史的注意力）
Step 3: FFN → 得到新的 Hidden State
Step 4: Linear → Softmax → 输出 "爱"
Step 5: 把新Token的 K/V 追加到 Cache（现在Cache有8个Token）
```

### 后续轮次

重复上述过程，每轮只计算一个新 Token，直到输出  `<EOS>` 。

### 关键要点

| 要点 | 说明 |
| --- | --- |
| ** 只用最后一个位置预测 ** | 最后一个 Token 的 Hidden State 已经融合了整个上下文 |
| ** 第二轮起只处理新 Token ** | 历史 K/V 全部来自 Cache，GPU 不重算 Prompt |
| ** Score矩阵是 [1, N] ** | 不是 [N, N]——新Token只需要和所有历史比较一次 |
| ** Cache 逐步增长 ** | 每生成一个 Token，Cache 增加一组 K/V |

> 💡 这就是为什么 GPT 回答长文本时会越来越慢——不是因为重新计算历史，而是因为每轮的 Attention 需要查询越来越长的 KV Cache（Score 矩阵从 [1,10] 增长到 [1,1000]）。

## 14.14 GPT 为什么不是"数据库"？

GPT 训练后，参数中确实包含大量统计规律和知识。但它**不是数据库**——它不是简单地存储  `法国 → 巴黎`  这样的键值对，而是通过大量参数和神经网络结构形成复杂的**分布式表示**。

> **GPT 更像一个学习了语言规律和大量知识的概率模型，而不是一个传统意义上的知识库。**

这也解释了 GPT 的两个特点：

- 会"记错" ：知识是分布式编码的，可能被相似模式干扰，产生幻觉
- 知识有截止日期 ：训练后无法自动更新，不知道训练之后发生的事

这正是 RAG 存在的意义——给 GPT 补充外部的、实时的、私有的知识。

## 14.15 GPT、BERT、RAG 的关系

现在可以把前面学习的内容串起来：

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_26.png)

简单理解：

- BERT ：更强调文本表示和理解
- GPT ：更强调文本生成
- RAG ：负责给 GPT 类生成模型提供外部知识（模型内部知识 + 实时/私有知识结合）

## 本章总结

![](附件资源/Transformer与大语言模型：第14章%20GPT/img_27.png)

## 本章思考题

- GPT 为什么采用 Decoder-Only，而不是 Encoder-Only？
- 对于  `I love deep learning.`  ，GPT 的 Input 和 Target 应该如何构造？
- 为什么训练时必须使用 Causal Mask？为什么它不会删除 Token？
- 为什么 GPT 训练时可以并行预测多个位置，而推理时必须逐 Token 生成？
- GPT 和 BERT 都是 Transformer，为什么 GPT 能生成文本而 BERT 不能？
- 为什么仅仅训练 Next Token Prediction，就能让 GPT 学到语法、语义和大量知识？
- Temperature 参数如何影响生成结果？温度趋近 0 时会发生什么？
- Instruction Tuning 解决了什么问题？为什么 RLHF 能让 GPT 更好地遵循人类指令？
- 为什么说 GPT 不是数据库？这和 RAG 的必要性有什么关系？

## 下一章预告

下一章我们讲 **Qwen、Llama、DeepSeek** 等现代 LLM 的技术细节。

包括：RoPE、RMSNorm、GQA、KV Cache、FlashAttention、MoE。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484576&idx=1&sn=7b11715233be08047136956a60740835&chksm=fa59b0d2cd2e39c4f9d9bc63f0234ac9f9bb3349de944740c0716eeac9f7bb3eee9a9879493e
