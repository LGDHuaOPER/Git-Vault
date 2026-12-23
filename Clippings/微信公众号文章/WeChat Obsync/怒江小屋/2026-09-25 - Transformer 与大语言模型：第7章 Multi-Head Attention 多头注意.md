---
source_url: "https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484254&idx=1&sn=1d41e9fe47029a160ecba7edbe3485c4&chksm=fa59b72ccd2e3e3a65feab842779a885dd8a71c01d6971a3dcf95f41099fe7355831ffc263f0"
title: "Transformer 与大语言模型：第7章 Multi-Head Attention 多头注意"
account: "怒江小屋"
published_at: "2026-09-25 22:23:21"
saved_at: "2026-12-13 13:05:16"
sync_id: "art_3cc11e0656e34517a6c6c42e06df53fa"
parse_status: "ok"
---

# Transformer 与大语言模型：第7章 Multi-Head Attention 多头注意

# 第7章 Multi-Head Attention

> **本章目标：**
> 理解为什么需要多个 Head，每个 Head 学到了什么，以及完整的 Tensor Shape 推导。

## 本章目录

- 7.1 为什么不是一个 Head？
- 7.2 Multi-Head Attention 的计算
- 7.3 Tensor Shape 完整推导
- 7.4 为什么要 Transpose？
- 7.5 Output Projection 的作用
- 7.6 不同 Head 学到了什么？
- 7.7 TensorFlow 实现
- 7.8 参数量分析
- 7.9 GQA（Grouped Query Attention）
- 本章总结
- 本章常见误区
- 本章思考题
- 下一章预告

## 7.1 为什么不是一个 Head？

假设句子：

```cpp
The bank can guarantee deposits will eventually cover future tuition costs.
```

 `bank`  这个词有两个含义：

- 银行（金融机构）
- 河岸

一个 Head 可能只关注到  `deposits` （存款），认为  `bank`  是银行。

但如果有多个 Head，不同的 Head 可以关注不同的方面：

- Head 1：关注语法关系（  `bank`  是主语）
- Head 2：关注语义关系（  `bank`  和  `deposits`  相关）
- Head 3：关注指代关系（  `it`  指向谁）

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_1.png)

### 7.1.1 为什么不同 Head 会学到不同东西？

一个自然的疑问：代码里没有写  `head1 = 金融专家` ，那模型怎么知道让不同 Head 学不同东西？

答案是：**训练过程中自然分化（Emergent Specialization）**。

训练刚开始时，所有 Head 都是随机初始化的，它们可能做着类似的事。但训练几百万步后：

- 假设 Head1 已经学会了"金融关系"（bank→loan）
- 如果 Head2 也学同样的关系，它对降低 Loss 没有帮助（信息冗余）
- 梯度会驱使 Head2 去寻找 其他有价值的模式 （比如语法关系）

最终，每个 Head 都会找到自己的"专业领域"——不是人为规定的，而是 Loss 驱动的。

### 7.1.2 为什么一个 512 维 Head 不如 8 个 64 维 Head？

直觉上，一个 512 维的 Head 参数量和 8 个 64 维的 Head 一样。为什么后者更好？

> 类比：一个全科医生 vs 八个专科医生。全科医生什么都要兼顾，结果什么都学不精；专科医生各自深耕一个方向，最后会诊时效果远好于一个人。

一个 512 维 Head 需要同时学习金融关系、语法关系、时间关系、指代关系……它倾向于学出一个"折中方案"，每种关系都学得不够好。而 8 个 Head 可以各自专注一种模式，组合起来覆盖更丰富的语言现象。

### 7.1.3 ⚠️ 常见误解：Head 不是把 Embedding "切"成8份

很多人以为 Multi-Head 是这样的：

```
❌ 错误理解：
bank 的 512 维向量
  → 前64维给 Head1
  → 第65-128维给 Head2
  → ...
  → 最后64维给 Head8
```

**这是错的。** 如果这样切，每个 Head 只能看到原始信息的 1/8。

真正的做法是：**每个 Head 都看到完整的 512 维输入，用自己独立的参数矩阵投影到 64 维**。

```css
✅ 正确理解：
bank 的 512 维向量
  → Head1 用 W₁[512,64] 投影 → 得到64维（混合了所有512维的信息）
  → Head2 用 W₂[512,64] 投影 → 得到64维（混合方式不同）
  → ...
  → Head8 用 W₈[512,64] 投影 → 得到64维
```

每个 Head 输出的 64 维中，**每一个值都是原始 512 维的加权组合**，不是截取的子集。这就是"投影（Projection）"的含义——降维但不丢信息。

> 📌 **那源码里为什么看起来像"先算再切"？** 为了GPU效率，代码把8个 Head 的参数拼成一个大矩阵  `W_Q:[512,512]` ，一次矩阵乘法得到  `[seq, 512]` ，然后 reshape 成  `[seq, 8, 64]` 。数学上等价于8次独立投影，但计算更快。第7.4节的 Transpose 就是为此服务的。

## 7.2 Multi-Head Attention 的计算

### 7.2.1 每个 Head 独立计算

对于第

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_2.png)

个 Head：

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_3.png)

其中：

- ![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_4.png)
- ![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_5.png)
- ![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_6.png)
- ![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_7.png) （h 是 Head 数量）

### 7.2.2 Concat 所有 Head

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_8.png)

其中

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_9.png)

。

## 7.3 Tensor Shape 完整推导

以  `d_model=512, num_heads=8, seq_len=5, batch=2`  为例：

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_10.png)

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_11.png)

## 7.4 为什么要 Transpose？

在实现中，我们把 Head 维度放到 batch 维度旁边，这样可以并行计算所有 Head：

```bash
[batch, seq, num_heads, d_k]
→ Transpose →
[batch, num_heads, seq, d_k]
```

这样， `[batch * num_heads, seq, d_k]`  可以作为一个大 batch 并行计算 Attention。

## 7.5 Output Projection 的作用

Concat 之后，维度是  `[batch, seq, num_heads * d_v] = [batch, seq, d_model]` 。

Output Projection

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_12.png)

是一个**可训练的**权重矩阵（和

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_13.png)

、

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_14.png)

、

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_15.png)

一样，通过反向传播学习），Shape 为

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_16.png)

（例如

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_17.png)

）。它的作用是：

> **让不同 Head 的信息融合，而不是简单拼接。**

注意： 是 Multi-Head Attention 中的**第四个**可训练矩阵，容易被忽略。完整的参数列表是：、、（各 Head 共同组成 ）加上这个

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_18.png)

。

### 为什么不能只 Concat 就结束？

Concat 只是把各个 Head 的结果排在一起：

```apache
Concat后的某个Token向量：
[Head1的64维 | Head2的64维 | ... | Head8的64维]
```

此时 Head1 的信息和 Head2 的信息还是**互相隔离**的——第 1~64 维只包含 Head1 的信息，第 65~128 维只包含 Head2 的信息，彼此之间没有任何交互。

例如 Head1 发现了"bank → loan（金融关系）“，Head2 发现了"approved 是动作”。但"银行**批准了**贷款"这个更完整的语义，需要把两个 Head 的发现**组合**起来才能得到。

如果直接输出 Concat 的结果，后续的 FFN 看到的只是"排在一起的独立信息"，而不是"融合后的综合理解"。

### 如何实现跨 Head 融合？

的 Shape 是 （即 ）。它的每一个输出维度，都是所有 512 维（跨越所有 Head）的加权组合：

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_19.png)

其中

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_20.png)

是 Concat 后的 512 维向量的各个分量（

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_21.png)

来自 Head 1，

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_22.png)

来自 Head 2，依此类推），

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_23.png)

是  矩阵第  行第

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_24.png)

列的权重。

关键在于：输出的**每一个维度**都同时使用了所有 Head 的信息。这就是"融合"。

### 用 4 维向量的具体例子理解

为了让这个过程完全透明，我们用一个简化例子：假设

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_25.png)

，2 个 Head，每个 Head 的输出是 2 维。

**Step 1：各 Head 独立计算**

假设对于  `bank`  这个 Token：

```apache
Head1 输出（关注金融关系）：[5.0, 6.0]
Head2 输出（关注时间关系）：[3.4, 4.3]
```

**Step 2：Concat**

```css
Concat 后：[5.0, 6.0, 3.4, 4.3]
             ─────────  ─────────
              Head1       Head2
```

此时 Head1 和 Head2 的信息还是隔离的。

**Step 3：乘以 **

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_26.png)

计算输出第一维：

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_27.png)

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_28.png)

注意：**

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_29.png)

这一个数字同时融合了 Head1 的金融信息和 Head2 的时间信息。**

同理，

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_30.png)

的每一个值也都融合了所有 Head 的信息——只是各自的融合权重不同（由  的不同行决定）。

```ruby
Concat:  [5.0, 6.0, 3.4, 4.3]    ← Head 之间互相隔离
              │
              × W_O: [4, 4]
              │
              ▼
输出:    [4.59, ?, ?, ?]          ← 每个维度都融合了所有 Head
```

**本质**：Concat 后的向量中，前两维"只有金融信息"，后两维"只有时间信息"。经过  之后，每一维都变成了"金融 + 时间"的加权混合。 的权重通过训练学习到最佳的融合比例。

> 💡 **类比**：8 个专科医生各自看完病人后，还需要一次**会诊**（）才能形成最终诊断。如果只是把 8 份报告装订在一起（Concat），没有人综合分析，那就不是真正的"融合"。 就是那个阅读所有报告、综合出最终结论的主治医师。

## 7.6 不同 Head 学到了什么？

研究表明，不同的 Head 确实学到了不同的语言特征：

| Head 类型 | 关注内容 | 例子 |
| --- | --- | --- |
| 语法 Head | 主谓宾关系 |  `cat`  →  `sat`  |
| 指代 Head | 代词指向 |  `it`  →  `animal`  |
| 位置 Head | 相邻词关系 | 关注前后几个词 |
| 语义 Head | 语义相关词 |  `bank`  →  `deposits`  |

## 7.7 TensorFlow 实现

```python
import tensorflow as tf
class MultiHeadAttention(tf.keras.layers.Layer):
    def __init__(self, d_model, num_heads):
        super().__init__()
        assert d_model % num_heads == 0
        self.num_heads = num_heads
        self.d_k = d_model // num_heads
        self.W_Q = tf.keras.layers.Dense(d_model)
        self.W_K = tf.keras.layers.Dense(d_model)
        self.W_V = tf.keras.layers.Dense(d_model)
        self.W_O = tf.keras.layers.Dense(d_model)
    def split_heads(self, x, batch_size):
        # x: [batch, seq, d_model]
        # → [batch, seq, num_heads, d_k]
        # → [batch, num_heads, seq, d_k]
        x = tf.reshape(x, (batch_size, -1, self.num_heads, self.d_k))
        return tf.transpose(x, perm=[0, 2, 1, 3])
    def call(self, x, mask=None):
        batch_size = tf.shape(x)[0]
        Q = self.split_heads(self.W_Q(x), batch_size)  # [batch, heads, seq, d_k]
        K = self.split_heads(self.W_K(x), batch_size)
        V = self.split_heads(self.W_V(x), batch_size)
        # Scaled Dot-Product Attention
        d_k = tf.cast(self.d_k, tf.float32)
        scores = tf.matmul(Q, K, transpose_b=True) / tf.math.sqrt(d_k)
        if mask is not None:
            scores += (mask * -1e9)
        weights = tf.nn.softmax(scores, axis=-1)  # [batch, heads, seq, seq]
        context = tf.matmul(weights, V)            # [batch, heads, seq, d_k]
        # 合并 Heads
        context = tf.transpose(context, perm=[0, 2, 1, 3])  # [batch, seq, heads, d_k]
        context = tf.reshape(context, (batch_size, -1, self.num_heads * self.d_k))  # [batch, seq, d_model]
        output = self.W_O(context)  # [batch, seq, d_model]
        return output
# 测试
mha = MultiHeadAttention(d_model=512, num_heads=8)
x = tf.random.normal([2, 5, 512])
output = mha(x)
print(output.shape)  # (2, 5, 512)
```

## 7.8 参数量分析

| 参数 | Shape | 参数量 |
| --- | --- | --- |
| W_Q | [d_model, d_model] | d_model² |
| W_K | [d_model, d_model] | d_model² |
| W_V | [d_model, d_model] | d_model² |
| W_O | [d_model, d_model] | d_model² |
| ** 总计 ** |  | ** 4 × d_model² ** |

对于 d_model=512：4 × 512² = 1,048,576 ≈ 100万参数。

## 7.9 GQA（Grouped Query Attention）

现代 LLM（Llama 2、Qwen）使用 GQA 来减少 KV Cache 的内存占用：

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_31.png)

| 方案 | Q heads | K/V heads | KV Cache | 质量 |
| --- | --- | --- | --- | --- |
| MHA | h | h | 大 | 最好 |
| GQA | h | g (g

## 本章总结

![](附件资源/Transformer%20与大语言模型：第7章%20Multi-Head%20Attention%20多头注意/img_32.png)

## 本章常见误区

| 误区 | 正确理解 |
| --- | --- |
| ❌ Multi-Head 是把 Embedding 切成 8 份 | ✅ 每个 Head 都看完整输入，用独立参数投影到低维 |
| ❌ 第一个 Head 负责金融，第二个负责语法（人为指定） | ✅ 没有人指定，是训练中自然分化出来的 |
| ❌ Concat 后直接输出就行 | ✅ 还需要 融合不同 Head 的信息 |
| ❌ Head 越多越好 | ✅ Head 太多时每个 Head 维度太小（如4维），表达能力反而下降 |
| ❌ 多个 Head 的计算量是单 Head 的 8 倍 | ✅ 总参数量几乎一样（8个 [512,64] ≈ 1个 [512,512]），且可并行 |

## 本章思考题

- 为什么 d_k = d_model / num_heads，而不是 d_k = d_model？
- 如果所有 Head 的权重矩阵都初始化为相同的值，会发生什么？
- GQA 为什么能减少 KV Cache？（提示：推理时需要缓存什么？）
- 增加 Head 数量一定会提升性能吗？为什么？

## 下一章预告

下一章我们讲 **Feed Forward Network**。

为什么每个 Block 都有 FFN？为什么维度要扩大四倍？GELU 和 ReLU 有什么区别？

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484254&idx=1&sn=1d41e9fe47029a160ecba7edbe3485c4&chksm=fa59b72ccd2e3e3a65feab842779a885dd8a71c01d6971a3dcf95f41099fe7355831ffc263f0
