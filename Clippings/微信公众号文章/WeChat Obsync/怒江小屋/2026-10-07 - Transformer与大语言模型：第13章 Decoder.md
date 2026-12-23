---
source_url: "https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484542&idx=1&sn=97a9382371ddabec9d314b30e769c2fa&chksm=fa59b00ccd2e391a530f39f8d1c642cfe9ffb082865a5ac0f61295829f32035b9475d428f29d"
title: "Transformer与大语言模型：第13章 Decoder"
account: "怒江小屋"
published_at: "2026-10-07 15:07:48"
saved_at: "2026-12-13 13:11:57"
sync_id: "art_4f1984ac5b044f6fbb78c27a681a937f"
parse_status: "ok"
---

# Transformer与大语言模型：第13章 Decoder

# 第13章 Decoder

> **本章目标：**
> 理解 Decoder 的 Mask 机制，为什么不能偷看未来，以及 Causal Attention 的实现。

## 本章目录

- 13.1 为什么 Decoder 不能偷看未来？
- 13.2 Causal Mask（因果掩码）
- 13.3 Causal Mask 的效果
- 13.4 Causal Mask 的实现
- 13.5 Decoder 的完整结构
- 13.6 Cross-Attention
- 13.7 GPT 的 Decoder 与原始 Decoder 的区别
- 13.8 Padding Mask
- 13.9 TensorFlow 实现（完整 Decoder Block）
- 13.10 Decoder 的两种工作模式：训练 vs 推理
- 本章总结
- 本章思考题
- 下一章预告

## 13.1 为什么 Decoder 不能偷看未来？

假设我们在训练一个翻译模型：

```makefile
输入（英文）: I love AI
目标（中文）: 我 爱 AI
```

训练时，Decoder 的输入是目标序列（右移一位）：

```nginx
Decoder 输入:  [START] 我 爱
Decoder 输出:  我 爱 AI
```

如果 Decoder 可以看到未来的 Token：

```javascript
预测"我"时，看到了"爱"和"AI" → 作弊！
```

这样训练出来的模型，推理时（没有未来 Token）会完全失效。

所以必须用 **Mask** 遮住未来的 Token。

## 13.2 Causal Mask（因果掩码）

Causal Mask 是一个上三角矩阵，用于遮住未来的 Token：

```makefile
序列长度 = 4
Mask:
     t=1  t=2  t=3  t=4
t=1 [ 0   -∞   -∞   -∞ ]
t=2 [ 0    0   -∞   -∞ ]
t=3 [ 0    0    0   -∞ ]
t=4 [ 0    0    0    0 ]
```

-  `0`  ：可以看到（不遮住）
-  `-∞`  ：不能看到（遮住，Softmax 后变为 0）

![](附件资源/Transformer与大语言模型：第13章%20Decoder/img_1.png)

## 13.3 Causal Mask 的效果

以序列  `[我, 爱, AI]`  为例：

**没有 Mask**（BERT 风格）：

```javascript
     我    爱    AI
我  [0.5  0.3  0.2]  ← 我可以看到"爱"和"AI"
爱  [0.2  0.6  0.2]  ← 爱可以看到"我"和"AI"
AI  [0.3  0.3  0.4]
```

**有 Causal Mask**（GPT 风格）：

```css
     我    爱    AI
我  [1.0  0.0  0.0]  ← 我只能看到自己
爱  [0.4  0.6  0.0]  ← 爱只能看到"我"和自己
AI  [0.3  0.3  0.4]  ← AI可以看到所有
```

### 13.3.1 为什么 Mask 值是 -∞ 而不是 0？

这是初学者最常问的问题。答案和 Softmax 的数学性质有关。

**如果把未来位置的 Score 设为 0：**

```makefile
Score:     [3,  0,  0]
Softmax:   [0.91, 0.045, 0.045]  ← 未来位置仍然分到了4.5%的权重！
```

因为

![](附件资源/Transformer与大语言模型：第13章%20Decoder/img_2.png)

，所以 Score=0 在 Softmax 中**不代表概率为零**，它仍然会分到权重。模型还是"偷看"了未来。

**如果把未来位置的 Score 设为 -∞：**

```makefile
Score:     [3,  -∞,  -∞]
Softmax:   [1.0, 0, 0]  ← 未来位置权重严格为零
```

因为

![](附件资源/Transformer与大语言模型：第13章%20Decoder/img_3.png)

，Softmax 后这些位置的概率**精确为零**。

### 13.3.2 为什么用加法而不是乘法？

另一个常见疑问：为什么不直接把 Score 乘以 0？

```java
❌ 乘法方案：Score × Mask = [3, 0, 0]
   → Softmax 后：[0.91, 0.045, 0.045]  ← 没有真正遮住！
✅ 加法方案：Score + Mask = [3, -∞, -∞]
   → Softmax 后：[1.0, 0, 0]  ← 完全遮住
```

**加法的优势**：

- 允许看的位置加 0（不改变原始 Score）
- 需要遮住的位置加 -∞（Softmax 后精确为 0）
- 不会像乘法那样遇到"负数×(-∞)=+∞"的数学问题

> 💡 **实际代码中**，-∞ 通常用  `-1e9`  或  `torch.finfo(dtype).min`  来近似，保证 Softmax 后的值足够接近 0。

### 13.3.3 Mask 没有删除 Token

一个重要认识：Mask 不会删除任何 Token、Embedding 或 Value。它**只修改 Attention Score**：

```bash
Token、Q、K、V → 全部正常计算，一个不少
Score = QK^T   → 正常算出完整的 [seq, seq] 矩阵
Score + Mask   → 只在这一步把未来位置变成 -∞
Softmax        → 未来位置的权重自然变成 0
Weight × V     → 未来位置对输出的贡献为 0
```

所以 Mask 的本质是：**让未来 Token 在 Attention 权重竞争中失去资格**，而不是物理删除它们。

## 13.4 Causal Mask 的实现

```python
import tensorflow as tf
def create_causal_mask(seq_len):
    """
    创建因果掩码（上三角矩阵）
    返回: [1, 1, seq_len, seq_len]，1表示遮住，0表示不遮住
    """
    mask = 1 - tf.linalg.band_part(tf.ones((seq_len, seq_len)), -1, 0)
    return mask[tf.newaxis, tf.newaxis, :, :]  # [1, 1, seq, seq]
# 测试
mask = create_causal_mask(4)
print(mask[0, 0])
# [[0. 1. 1. 1.]
#  [0. 0. 1. 1.]
#  [0. 0. 0. 1.]
#  [0. 0. 0. 0.]]
# 在 Attention 中使用
def masked_attention(Q, K, V, mask=None):
    d_k = tf.cast(tf.shape(K)[-1], tf.float32)
    scores = tf.matmul(Q, K, transpose_b=True) / tf.math.sqrt(d_k)
    if mask is not None:
        scores += (mask * -1e9)  # 遮住的位置加 -∞
    weights = tf.nn.softmax(scores, axis=-1)
    return tf.matmul(weights, V)
```

## 13.5 Decoder 的完整结构

原始 Transformer 的 Decoder Block 有三个子层：

![](附件资源/Transformer与大语言模型：第13章%20Decoder/img_4.png)

## 13.6 Cross-Attention

Cross-Attention 是 Decoder 特有的模块，用于与 Encoder 的输出交互：

![](附件资源/Transformer与大语言模型：第13章%20Decoder/img_5.png)

- Q ：来自 Decoder（当前生成的 Token 在问：我需要什么信息？）
- K, V ：来自 Encoder（源句子的所有 Token 在回答）

![](附件资源/Transformer与大语言模型：第13章%20Decoder/img_6.png)

### 13.6.1 Cross-Attention 中 Q、K、V 的角色

理解 Cross-Attention 的关键是理解三个矩阵的**来源**和**含义**：

| 角色 | 来源 | 含义 | 类比 |
| --- | --- | --- | --- |
| ** Q（Query） ** | Decoder 当前层的输出 | “我正在生成’爱’这个字，我需要知道源句子中哪些词和我相关” | 学生提问 |
| ** K（Key） ** | Encoder 的最终输出 | “这是源句子每个 Token 的’可被查询的索引’” | 老师列出的知识点标题 |
| ** V（Value） ** | Encoder 的最终输出 | “这是源句子每个 Token 的’实际内容’” | 知识点的具体内容 |

为什么 K 和 V 来自同一个 Encoder 输出？

因为 Encoder 输出的每个向量同时扮演了"索引"和"内容"两个角色。

![](附件资源/Transformer与大语言模型：第13章%20Decoder/img_7.png)

和

![](附件资源/Transformer与大语言模型：第13章%20Decoder/img_8.png)

这两个不同的投影矩阵负责从同一个向量中提取不同的信息： 提取"容易被匹配"的特征， 提取"对生成有用"的内容。

> **对比 Self-Attention**：Self-Attention 的 Q、K、V 都来自同一个输入（自己问自己）。Cross-Attention 的 Q 来自 Decoder（提问者），K/V 来自 Encoder（信息源），是一种**跨序列的信息拉取**。

## 13.7 GPT 的 Decoder 与原始 Decoder 的区别

GPT 是 Decoder-Only 架构，去掉了 Cross-Attention：

| 组件 | 原始 Decoder | GPT Decoder |
| --- | --- | --- |
| Masked Self-Attention | ✅ | ✅ |
| Cross-Attention | ✅ | ❌（没有Encoder） |
| Feed Forward | ✅ | ✅ |

GPT 的 Decoder Block：

![](附件资源/Transformer与大语言模型：第13章%20Decoder/img_9.png)

### 13.7.1 Causal Mask 的隐藏功能：让训练可以并行

Causal Mask 不仅是为了"不偷看未来"，它还有一个极其重要的工程价值：

> **训练时，整句话一次性输入，利用 Mask 同时训练所有位置的预测。**

|  | 训练 | 推理 |
| --- | --- | --- |
| 输入 | 整句话一次性输入（如5个Token） | 逐个Token输入 |
| Mask | 用 Causal Mask 遮住未来 | 天然只有过去的Token |
| 并行度 | 所有位置 ** 同时计算 ** （高效） | 必须串行，一次生成一个（慢） |
| 一次Forward | 同时得到5个位置的预测结果 | 只得到1个新Token |

```
训练时（并行）：
  输入: [The, bank, approved, the, loan]  ← 一次全部输入
  Mask 保证: 位置3只能看位置0,1,2,3
  一次Forward → 同时得到5个预测
推理时（串行）：
  第1步: 输入 [The] → 预测 bank
  第2步: 输入 [The, bank] → 预测 approved
  第3步: 输入 [The, bank, approved] → 预测 the
  ...
```

这就是为什么 Transformer 训练比 RNN 快得多——训练时完全并行。而推理时不得不串行，是因为每一步的输出要作为下一步的输入（自回归）。

> 第15章的 **KV Cache** 正是为了加速这个串行推理过程——缓存已经计算过的 K 和 V，避免重复计算。

## 13.8 Padding Mask

除了 Causal Mask，还有 Padding Mask：

> **不同长度的序列需要 Padding（填充）到相同长度，Padding 的位置不应该参与 Attention 计算。**

```cs
序列1: [I, love, AI, PAD, PAD]
序列2: [The, cat, sat, on, mat]
Padding Mask（序列1）:
[0, 0, 0, 1, 1]  ← 1表示遮住PAD位置
```

```python
def create_padding_mask(token_ids, pad_id=0):
    """
    token_ids: [batch, seq_len]
    返回: [batch, 1, 1, seq_len]
    """
    mask = tf.cast(tf.equal(token_ids, pad_id), tf.float32)
    return mask[:, tf.newaxis, tf.newaxis, :]
```

## 13.9 TensorFlow 实现（完整 Decoder Block）

```python
import tensorflow as tf
class DecoderBlock(tf.keras.layers.Layer):
    def __init__(self, d_model, num_heads, dff, dropout_rate=0.1):
        super().__init__()
        self.self_attention = tf.keras.layers.MultiHeadAttention(
            num_heads=num_heads, key_dim=d_model // num_heads
        )
        self.cross_attention = tf.keras.layers.MultiHeadAttention(
            num_heads=num_heads, key_dim=d_model // num_heads
        )
        self.ffn = tf.keras.Sequential([
            tf.keras.layers.Dense(dff, activation='relu'),
            tf.keras.layers.Dense(d_model)
        ])
        self.norm1 = tf.keras.layers.LayerNormalization(epsilon=1e-6)
        self.norm2 = tf.keras.layers.LayerNormalization(epsilon=1e-6)
        self.norm3 = tf.keras.layers.LayerNormalization(epsilon=1e-6)
    def call(self, x, encoder_output, causal_mask=None, padding_mask=None, training=False):
        # Masked Self-Attention
        attn1 = self.self_attention(
            self.norm1(x), self.norm1(x),
            attention_mask=causal_mask
        )
        x = x + attn1
        # Cross-Attention（如果有 Encoder 输出）
        if encoder_output is not None:
            attn2 = self.cross_attention(
                self.norm2(x), encoder_output,
                attention_mask=padding_mask
            )
            x = x + attn2
        # FFN
        ffn_out = self.ffn(self.norm3(x))
        x = x + ffn_out
        return x
```

## 13.10 Decoder 的两种工作模式：训练 vs 推理

### 13.10.1 训练阶段：Teacher Forcing

训练时，我们已经有标准答案（平行语料）：

```css
英文：I love AI
中文：我 爱 AI
```

Decoder 的任务不是"翻译整句话"，而是**逐个预测下一个 Token**：

| Decoder 输入 | Decoder 应该预测 |
| --- | --- |
|  `<BOS>`  | 我 |
|  `<BOS> 我`  | 爱 |
|  `<BOS> 我 爱`  | AI |
|  `<BOS> 我 爱 AI`  |  `<EOS>`  |

>  `<BOS>`  = Begin of Sequence（序列开始标记）
>  `<EOS>`  = End of Sequence（序列结束标记）

**为什么输入正确答案而不是模型自己的预测？**

如果用模型自己的输出作为下一步输入：第一步预测错了（比如预测成"他"），后面全部跟着错——越错越远，训练根本收敛不了。

所以训练时直接喂正确答案：

> **不管模型预测了什么，下一步的输入永远是正确的前缀。**

这就是 **Teacher Forcing（教师强制）**——老师直接告诉学生正确答案，而不是让学生从自己的错误中摸索。

### 13.10.2 推理阶段：自回归生成

真正使用模型时，没有正确答案。Decoder 只能用自己生成的 Token 作为下一步输入：

```xml
第1步: 输入 [<BOS>]           → 生成: 我
第2步: 输入 [<BOS>, 我]       → 生成: 爱
第3步: 输入 [<BOS>, 我, 爱]   → 生成: AI
第4步: 输入 [<BOS>, 我, 爱, AI] → 生成: <EOS> ← 停止
```

每次只生成一个 Token，追加到输入中，再生成下一个，直到输出  `<EOS>` 。

### 13.10.3 训练 vs 推理 对比

|  | 训练（Teacher Forcing） | 推理（Auto-Regressive） |
| --- | --- | --- |
| Decoder 输入 | 正确答案的前缀 | 模型自己生成的前缀 |
| 速度 | 快（所有位置并行计算） | 慢（逐Token串行生成） |
| 是否知道答案 | ✅ 知道 | ❌ 不知道 |
| 可能出错吗 | 训练时不会偏离 | 可能"雪崩"（错误累积） |

> **Causal Mask 的作用**：训练时整句话一次输入，但 Mask 保证每个位置只能看到过去——模拟了推理时"只有已生成Token"的约束。这样训练可以并行，又不会作弊。

## 本章总结

![](附件资源/Transformer与大语言模型：第13章%20Decoder/img_10.png)

## 本章思考题

- 为什么 Causal Mask 是上三角矩阵，而不是下三角？
- 如果训练时不用 Mask，推理时会发生什么？
- Cross-Attention 中，Q 来自 Decoder，K 和 V 来自 Encoder，这样设计的原因是什么？
- GPT 去掉了 Cross-Attention，那它是如何"理解"输入的？

## 下一章预告

下一章我们讲 **GPT**。

为什么 GPT 能聊天？Next Token Prediction 是如何工作的？

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484542&idx=1&sn=97a9382371ddabec9d314b30e769c2fa&chksm=fa59b00ccd2e391a530f39f8d1c642cfe9ffb082865a5ac0f61295829f32035b9475d428f29d
