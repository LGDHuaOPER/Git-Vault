---
source_url: "https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484184&idx=1&sn=2e995e9ec12add1b1d7048a0d6f4bf23&chksm=fa59b76acd2e3e7c2e0eb9cb56d54a4497cc432a2c4ea3b047ca9f83dda3b5a239dd9f529c0c"
title: "Transformer 与大语言模型：第6章 Self-Attention自注意"
account: "怒江小屋"
published_at: "2026-09-24 20:29:00"
saved_at: "2026-12-13 13:04:53"
sync_id: "art_2529aa9e34ad4eee8567e7ed389941b9"
parse_status: "ok"
---

# Transformer 与大语言模型：第6章 Self-Attention自注意

# 第6章 Self-Attention

> **本章目标：**
> 完整推导 Self-Attention 的计算过程，手算一个例子，理解每一步的含义。

## 本章目录

- 6.1 Self-Attention 的输入
- 6.2 三个权重矩阵
- 6.3 计算 Q、K、V
- 6.4 计算 Attention Score
- 6.5 为什么要除以 √d_k？
- 6.6 Softmax
- 6.7 加权求和
- 6.8 完整公式
- 6.9 完整流程图
- 6.10 手算一个完整例子
- 6.11 Attention Matrix 的含义
- 6.12 TensorFlow 实现
- 6.13 Self-Attention 的复杂度
- 本章总结
- 本章思考题
- 下一章预告

## 6.1 Self-Attention 的输入

Self-Attention 的输入是一个矩阵

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_1.png)

：

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_2.png)

例如，句子  `I love AI` （3个Token），d_model=4：

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_3.png)

每一行是一个 Token 的向量表示。

## 6.2 三个权重矩阵

Self-Attention 有三个可学习的权重矩阵：

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_4.png)

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_5.png)

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_6.png)

通常

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_7.png)

，即三个矩阵的 Shape 实际相同。

> 💡 **为什么
> ![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_8.png)
> 写成
> ![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_9.png)
> 而不是
> ![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_10.png)
> ？** Q 和 K 必须维度相同（都是 ），因为它们需要做点积来计算注意力分数。但 V 的作用是提供"被加权求和的内容"，它的输出维度  决定了最终 Attention 输出的维度，理论上可以和  不同。论文中用不同符号是为了强调这一设计自由度。**但在所有主流实现中（包括原始论文），
> ![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_11.png)
> ，你可以直接把它们当成同一个值。**

> 📌 **本章聚焦单头 Attention 的完整计算过程**。这里的  实际上是多头注意力中每个 Head 分配到的维度（例如
> ![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_12.png)
> , 8 个 Head 时
> ![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_13.png)
> ）。关于为什么要拆成多个 Head、以及多头之间如何协作，将在第7章详细展开。本章你只需要把它当作"一个 Head 内部的维度"来理解即可。

## 6.3 计算 Q、K、V

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_14.png)

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_15.png)

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_16.png)

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_17.png)

**注意**：Q、K、V 都来自同一个输入 X，这就是"Self"的含义。

## 6.4 计算 Attention Score

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_18.png)

Shape：

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_19.png)

这是一个  `seq × seq`  的矩阵，表示每对 Token 之间的相关度。

### 6.4.1 为什么用点积（Dot Product）？

计算两个向量"有多像"有很多方法，为什么 Transformer 选择了点积？

| 方法 | 公式 | 优点 | 缺点 |
| --- | --- | --- | --- |
| 欧氏距离 | ![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_20.png) | 直觉简单 | 需要开根号，GPU 慢；距离越小越相似（反直觉） |
| 余弦相似度 | ![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_21.png) | 只关注方向 | 需要算向量长度再除法，GPU 慢 |
| ** 点积 ** | ![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_22.png) | ** 只需矩阵乘法，GPU 极快 ** | 受向量长度影响 |

Transformer 每次 Attention 需要计算 N² 个 Score（N 个 Query × N 个 Key）。如果每次都算欧氏距离或余弦，计算量会大幅增加。

而**点积本质上就是"不归一化的余弦"**：

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_23.png)

方向相同时（

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_24.png)

），点积最大；方向相反时（

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_25.png)

），点积为负。所以点积天然包含了方向信息，同时只需要一次矩阵乘法——GPU 最擅长的操作。

> 💡 **工程优先**：Transformer 选点积不是因为它数学最优，而是因为它**工程最优**——用一次  `tf.matmul(Q, K, transpose_b=True)`  就能同时算出所有 Token 对的相关度。

> 💡 **语义层面**：语言中真正重要的是"相关性"（方向一致），而非"距离近"。例如 doctor 和 nurse 可能 Embedding 长度不同（距离远），但方向一致（语义相关）。点积测的正是方向一致性，这比欧氏距离更适合语言任务。

## 6.5 为什么要除以 √d_k？

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_26.png)

原因：

当  很大时，

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_27.png)

的值会很大，导致 Softmax 的梯度接近 0（梯度消失）。

**直觉理解**：

假设 Q 和 K 的每个元素都是均值为 0、方差为 1 的随机变量。

那么  的每个元素是  个随机变量的和，方差为 。

除以

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_28.png)

后，方差变为 1，Softmax 的输入不会太大。

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_29.png)

### 为什么维度越高，点积越大？

这是理解缩放的关键直觉。

点积 =  个元素逐一相乘后相加。维度越高，累加的项越多，结果自然越大：

```apache
2维向量点积：  2项相加 → 结果量级约 2
64维向量点积：  64项相加 → 结果量级约 64
512维向量点积：512项相加 → 结果量级约 512
```

如果不缩放，d_k=512 时 Score 动辄上百，Softmax 会**饱和**——输出接近 one-hot（某个位置接近1，其余接近0），梯度几乎消失，模型学不动。

**为什么偏偏是 √d_k？**（统计学推导）

假设 Q 和 K 的每一维都是独立的随机变量（均值0，方差1）：

- 每一项 ![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_30.png) 的方差 = 1
- 点积 = 项相加，总方差 = （独立变量方差相加）
- 标准差 =

所以 Score 的**波动幅度**随维度增长到 。除以  后，标准差恢复为1——无论 d_k=64 还是 d_k=4096，Softmax 输入的数值范围始终在同一尺度。

> 💡 **一句话**：除以 √d_k 不是为了让结果变小，而是为了**让不同维度的模型，Score 的统计分布保持一致**，从而让 Softmax 始终工作在最有效的区域。

### 6.5.1 训练后缩放还有意义吗？

一个自然的疑问：上面的推导假设 Q 和 K 的元素是"均值为0、方差为1"的。但训练之后，Q 和 K 的分布可能不满足这个假设了。缩放还有用吗？

答案是**有用**，原因有三：

- Pre-Norm 的帮助 ：现代 LLM 在 Attention 之前有 LayerNorm/RMSNorm，它会将输入归一化到接近零均值、单位方差的分布。所以 Q 和 K 的输入始终被"约束"在合理范围内。
- 缩放是必要条件 ：即使分布不完美， 个元素求和的 量级 仍然会随 增长。不缩放时，d_k=64 和 d_k=128 的 Score 数值范围完全不同，Softmax 的行为也完全不同。缩放保证了 Score 的数值范围 不随维度变化 。
- 实验验证 ：去掉缩放后，模型训练确实会不稳定或收敛更慢。这已被大量实验证实。

> 类比：空调的温度设定是基于"室温大约25度"的假设。即使实际室温波动到20-30度，空调设定仍然有意义——它不需要假设完美成立，只要保证了系统在合理范围内工作。

## 6.6 Softmax

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_31.png)

Softmax 将 Score 转换为概率分布（每行之和为 1）：

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_32.png)

### 6.6.1 Softmax 的本质：偏好放大器

Softmax 不只是"把分数变成概率"。它做了两件事：

- 把所有值变成正数 （ ![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_33.png) ，即使 x 为负）→ 确保能归一化为概率
- 放大差异 ：原来相差 1 的分数，经过指数后差距变成 e≈2.7 倍

```makefile
Score: [8.5, 8.0, 2.0]
直接归一化: [46%, 43%, 11%]  ← 差异不明显
Softmax:   [62%, 33%, 5%]   ← 模型的"偏好"被放大了
```

> 💡 为什么不直接除以总和？因为 Score 可以是负数（点积结果），直接归一化会出问题。指数函数保证全部为正。

### 6.6.2 从语义空间视角理解 Softmax

结合第4章4.9.4的"语义空间移动"视角：

- Transformer Block （Attention + FFN）负责 移动 Hidden State到正确的位置
- Softmax 负责 测量 ：在当前位置，与谁最相似？

Softmax 从头到尾没有创造新知识——它只是把 Transformer 已经学出来的结果，翻译成人类和采样算法可以使用的概率分布。

## 6.7 加权求和

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_34.png)

Shape：

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_35.png)

## 6.8 完整公式

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_36.png)

## 6.9 完整流程图

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_37.png)

## 6.10 手算一个完整例子

设 seq_len=3，d_model=4，d_k=d_v=3。

**输入 X**：

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_38.png)

**权重矩阵**（简化）：

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_39.png)

**Step 1：计算 Q、K、V**

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_40.png)

**Step 2：计算 Score = Q·K^T**

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_41.png)

**Step 3：除以 √d_k = √3 ≈ 1.73**

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_42.png)

**Step 4：Softmax（对每行）**

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_43.png)

**Step 5：乘以 V**

第一行（Token “I”）的输出：

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_44.png)

这个向量包含了 “I” 对整个句子的理解。

## 6.11 Attention Matrix 的含义

Attention Weight 矩阵可以可视化：

```css
         I    love   AI
I      [0.79  0.06  0.15]
love   [0.10  0.67  0.23]
AI     [0.38  0.24  0.38]
```

-  `I`  主要关注自己（0.79），少量关注  `AI`  （0.15）
-  `love`  主要关注自己（0.67），少量关注  `AI`  （0.23）
-  `AI`  均匀关注所有词

## 6.12 TensorFlow 实现

```python
import tensorflow as tf
import numpy as np
def scaled_dot_product_attention(Q, K, V, mask=None):
    """
    Q: [batch, seq, d_k]
    K: [batch, seq, d_k]
    V: [batch, seq, d_v]
    """
    d_k = tf.cast(tf.shape(K)[-1], tf.float32)
    # Score: [batch, seq, seq]
    scores = tf.matmul(Q, K, transpose_b=True) / tf.math.sqrt(d_k)
    # Mask（用于 Decoder 的 Causal Attention）
    if mask is not None:
        scores += (mask * -1e9)
    # Attention Weight: [batch, seq, seq]
    weights = tf.nn.softmax(scores, axis=-1)
    # Output: [batch, seq, d_v]
    output = tf.matmul(weights, V)
    return output, weights
# 测试
batch, seq, d_k, d_v = 2, 5, 64, 64
Q = tf.random.normal([batch, seq, d_k])
K = tf.random.normal([batch, seq, d_k])
V = tf.random.normal([batch, seq, d_v])
output, weights = scaled_dot_product_attention(Q, K, V)
print(output.shape)   # (2, 5, 64)
print(weights.shape)  # (2, 5, 5)
```

## 6.13 Self-Attention 的复杂度

| 操作 | 时间复杂度 | 空间复杂度 |
| --- | --- | --- |
| Q·K^T | O(N² · d_k) | O(N²) |
| Softmax | O(N²) | O(N²) |
| Attention·V | O(N² · d_v) | O(N · d_v) |
| ** 总计 ** | ** O(N² · d) ** | ** O(N²) ** |

这就是为什么 Transformer 处理长序列时很慢：复杂度是序列长度的平方。

FlashAttention 通过分块计算解决了内存问题（第15章会讲）。

## 本章总结

Self-Attention 的完整公式：

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_45.png)

五步计算：

![](附件资源/Transformer%20与大语言模型：第6章%20Self-Attention自注意/img_46.png)

## 本章思考题

- 为什么 Self-Attention 叫"Self"？和普通 Attention 有什么区别？
- 如果 d_k 很大，不除以 √d_k 会发生什么？
- Attention Weight 矩阵的每一行之和是多少？为什么？
- 如果序列长度从 128 增加到 1024，计算量增加了多少倍？

## 下一章预告

下一章我们讲 **Multi-Head Attention**。

为什么不是一个 Head？多个 Head 各自学到了什么？

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484184&idx=1&sn=2e995e9ec12add1b1d7048a0d6f4bf23&chksm=fa59b76acd2e3e7c2e0eb9cb56d54a4497cc432a2c4ea3b047ca9f83dda3b5a239dd9f529c0c
