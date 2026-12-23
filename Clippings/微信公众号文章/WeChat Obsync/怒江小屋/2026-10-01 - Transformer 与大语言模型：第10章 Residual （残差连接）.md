---
source_url: "https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484368&idx=1&sn=387f6ebd92094670b08965984bf080c6&chksm=fa59b7a2cd2e3eb40f79a5c34a9ef6e5eb45c962fbe1bf7b21de8ab773ae9576880a2b4b7b9b"
title: "Transformer 与大语言模型：第10章 Residual （残差连接）"
account: "怒江小屋"
published_at: "2026-10-01 19:27:00"
saved_at: "2026-12-13 13:07:10"
sync_id: "art_61460d908f324bbdb5df4859f2d26ce1"
parse_status: "ok"
---

# Transformer 与大语言模型：第10章 Residual （残差连接）

# 第10章 Residual（残差连接）

> **本章目标：**
> 理解残差连接为什么能防止梯度消失，以及它在 Transformer 中的作用。

## 本章目录

- 10.1 深层网络的问题
- 10.2 梯度消失的原因
- 10.3 残差连接的思想
- 10.4 为什么残差连接能防止梯度消失？
- 10.5 残差连接的另一个好处
- 10.6 那梯度爆炸呢？
- 10.7 退化问题的解决
- 10.8 在 Transformer 中的应用
- 10.9 与 ResNet 的对比
- 10.10 TensorFlow 实现
- 10.11 深度与残差连接
- 本章总结
- 本章思考题
- 下一章预告

## 10.1 深层网络的问题

假设我们有一个 100 层的神经网络：

![](附件资源/Transformer%20与大语言模型：第10章%20Residual%20（残差连接）/img_1.png)

理论上，层数越多，表达能力越强。

但实际上，层数太多会出现两个问题：

- 梯度消失 ：反向传播时，梯度越来越小，前面的层几乎不更新
- 退化问题 ：更深的网络反而比浅层网络效果差

## 10.2 梯度消失的原因

反向传播时，梯度通过链式法则传递：

![](附件资源/Transformer%20与大语言模型：第10章%20Residual%20（残差连接）/img_2.png)

如果每一层的梯度都小于 1（例如 0.9）：

![](附件资源/Transformer%20与大语言模型：第10章%20Residual%20（残差连接）/img_3.png)

梯度几乎为 0，第一层几乎无法更新。

## 10.3 残差连接的思想

ResNet（2015年）提出了残差连接：

> **不学习 F(x)，而是学习 F(x) + x。**

![](附件资源/Transformer%20与大语言模型：第10章%20Residual%20（残差连接）/img_4.png)

数学表示：

![](附件资源/Transformer%20与大语言模型：第10章%20Residual%20（残差连接）/img_5.png)

**用 bank 的例子理解这个设计的深意：**

假设当前  `bank`  的向量表示"可能是河岸"。Attention 从上下文收集信息后，认为"可能是银行"。

如果**没有残差连接**：

```nginx
bank → Attention → 直接输出"银行"（原始的"河岸"信息被覆盖了）
```

如果 Attention 算错了呢？原始信息彻底丢失，无法挽回。

如果**有残差连接**：

```nginx
bank → Attention 输出 + 原始 bank → "河岸信息 + 银行信息 都保留"
```

即使 Attention 犯了错，原始信息也还在——后面的层仍然有机会纠正。

> 💡 **核心直觉**：残差连接意味着每一层的输出是**建议（suggestion）**，不是**命令（override）**。子层说"我觉得应该这样修改"，然后把修改量叠加到原有信息上。如果修改是错的，至少原始信息还在。

**这很像人类学习的过程**：

你一直认为  `bank`  是"河岸"。有一天老师告诉你，在金融语境下  `bank`  是"银行"。你不会立刻把"河岸"这个含义从脑子里删掉——你会保留原有认知，同时**叠加**新的理解。这就是：

![](附件资源/Transformer%20与大语言模型：第10章%20Residual%20（残差连接）/img_6.png)

## 10.4 为什么残差连接能防止梯度消失？

反向传播时：

![](附件资源/Transformer%20与大语言模型：第10章%20Residual%20（残差连接）/img_7.png)

关键在于这个 **+1**。

即使

![](附件资源/Transformer%20与大语言模型：第10章%20Residual%20（残差连接）/img_8.png)

很小（接近 0），梯度也至少是 1。

梯度不会消失！

![](附件资源/Transformer%20与大语言模型：第10章%20Residual%20（残差连接）/img_9.png)

## 10.5 残差连接的另一个好处

残差连接提供了一条**信息高速公路**：

![](附件资源/Transformer%20与大语言模型：第10章%20Residual%20（残差连接）/img_10.png)

原始输入 x 可以直接流到任何深度，不需要经过所有层的变换。

这意味着：

> **即使某些层学到了错误的东西，原始信息也不会丢失。**

## 10.6 那梯度爆炸呢？

前面说残差连接让梯度"至少为1"，解决了梯度消失。但一个自然的疑问随之而来：

> 如果梯度至少为1，堆96层（如GPT-3），梯度不会越来越大吗？

答案是：残差连接确实引入了梯度爆炸的**风险**，但 Transformer 通过**多种机制组合**来防止它：

### 10.6.1 梯度的真实路径

残差网络的梯度展开后是：

![](附件资源/Transformer%20与大语言模型：第10章%20Residual%20（残差连接）/img_11.png)

展开这个乘积，会得到

![](附件资源/Transformer%20与大语言模型：第10章%20Residual%20（残差连接）/img_12.png)

条不同的梯度路径（类似 DenseNet 的效果）：有的路径经过所有层的 F，有的跳过一些层。最终梯度是所有路径的**叠加**，而非简单的连乘。

### 10.6.2 防止梯度爆炸的完整武器库

| 机制 | 作用 |
| --- | --- |
| ** LayerNorm / RMSNorm ** | 限制每层输出的范围，防止数值爆炸 |
| ** 梯度裁剪（Gradient Clipping） ** | 当梯度范数超过阈值时直接截断 |
| ** 学习率 Warmup ** | 训练初期用极小学习率，等参数稳定后再增大 |
| ** Pre-Norm 结构 ** | 残差连接"干净"（不经过 Norm），梯度传播更平稳 |
| ** 初始化策略 ** | 用较小的初始权重，使 F(x) 初始时接近 0 |
| ** Weight Decay ** | 防止权重过大 |

### 10.6.3 为什么 GPT-3（96层）能工作？

深层 Transformer 能工作，不是单靠残差连接，而是上述所有技术的**组合效应**：

![](附件资源/Transformer%20与大语言模型：第10章%20Residual%20（残差连接）/img_13.png)

> 💡 **总结**：残差连接解决了梯度消失，但它不是万能的。需要 LayerNorm 控制范围 + 梯度裁剪兜底 + Warmup 稳定起步，三者配合才能训练出 96 层的模型。

## 10.7 退化问题的解决

残差连接还解决了退化问题：

如果某一层是多余的，它可以学习

![](附件资源/Transformer%20与大语言模型：第10章%20Residual%20（残差连接）/img_14.png)

，这样输出就是

![](附件资源/Transformer%20与大语言模型：第10章%20Residual%20（残差连接）/img_15.png)

（恒等映射）。

这比学习一个恒等映射

![](附件资源/Transformer%20与大语言模型：第10章%20Residual%20（残差连接）/img_16.png)

更容易。

## 10.8 在 Transformer 中的应用

Transformer 中**每个子层**都有残差连接——一个 Block 里有**两次** Add：

```powershell
H_i（输入 Hidden State）
 │
 ├──────────────────────────┐
 ▼                          │
Multi-Head Attention        │
 │                          │
 ▼                          │
第一次 Add：H_i + Attention(H_i)
 │
 ▼
LayerNorm
 │
 ├──────────────────────────┐
 ▼                          │
FFN                         │
 │                          │
 ▼                          │
第二次 Add：上面的结果 + FFN(...)
 │
 ▼
LayerNorm
 │
 ▼
H_{i+1}（输出 Hidden State）
```

代码实现：

```ini
# Attention 子层
x = x + self.attention(self.norm1(x))
# FFN 子层
x = x + self.ffn(self.norm2(x))
```

### 10.8.1 用 Shape 追踪整个过程

以  `seq_len=4, d_model=512`  为例：

```makefile
输入 X:             [4, 512]
                       │
Multi-Head Attention:  [4, 512]  （Attention 输出，和 X 的 Shape 相同）
                       │
第一次 Add:  X + A =  [4, 512] + [4, 512] = [4, 512]  ✅ Shape 不变
                       │
LayerNorm:            [4, 512]
                       │
FFN:                  [4, 512]  （内部先扩到 [4, 2048] 再压回 [4, 512]）
                       │
第二次 Add:           [4, 512] + [4, 512] = [4, 512]  ✅ Shape 不变
                       │
LayerNorm:            [4, 512]
                       │
输出:                 [4, 512]
```

> 📌 残差连接要求**输入和输出的 Shape 必须相同**，否则无法逐元素相加。这就是为什么 Transformer Block 的输入输出 Shape 始终是  `[batch, seq, d_model]` ，也是为什么
> ![](附件资源/Transformer%20与大语言模型：第10章%20Residual%20（残差连接）/img_17.png)
> 必须把 Concat 后的结果投影回  `d_model`  维。

### 10.8.2 为什么需要两次 Residual？

很多人疑惑：为什么不把两次 Add 合并成一次，在 Block 最后一次性加？

因为 Attention 和 FFN 做的是**两件完全不同的事**：

| 阶段 | 做什么 | 可能犯的错 | Residual 的作用 |
| --- | --- | --- | --- |
| Attention | 收集别人的信息 | 关注了错误的 Token | 保留原始表示，Attention 的错不会覆盖旧认知 |
| FFN | 对收集到的信息独立加工 | 推理出错误的结论 | 保留 Attention 后的中间结果，FFN 的错不会覆盖已收集的信息 |

如果只在最后做一次 Residual：

```
❌  H_new = H_old + Attention(H_old) + FFN(Attention(H_old))
```

FFN 接收的输入是 Attention 的"裸输出"——没经过 Add 稳定化，也没经过 Norm 归一化，数值可能不稳定。而且 Attention 如果出错，错误会直接传给 FFN，没有任何缓冲。

两次独立的 Residual 确保了：

- FFN 收到的是 已经稳定化的中间结果 （经过了第一次 Add + Norm）
- 每个阶段的错误都被残差"兜底"——无论 Attention 还是 FFN 犯错，原始信息都不会丢失

> 💡 **类比**：五个人开会。第一阶段是讨论（Attention），讨论完每个人先把听到的和自己原有的想法**合并记录**（第一次 Add）。第二阶段是个人思考（FFN），思考完再把结论和之前的记录**合并**（第二次 Add）。如果跳过中间的合并，讨论中的误解会直接污染后面的独立思考。

### 10.8.3 残差连接的本质：增量修改，而非重写

综合来看，残差连接意味着每一层不是"重写"Token 的表示，而是在原有表示上"增量补充"新信息：

```
没有残差连接：
  bank → Attention → 完全替换为新向量（原始信息可能丢失）
有残差连接：
  bank → Attention → 原始bank + Attention补充的上下文信息
```

类比：

- 没有残差 ：每一层像是把黑板擦干净重新写——层数多了，最早写的东西早就没了
- 有残差 ：每一层像是在原有笔记旁边添加批注——无论经过多少层，原始内容始终保留

所以 Transformer 经过 12 层后，每个 Token 的表示是：

![](附件资源/Transformer%20与大语言模型：第10章%20Residual%20（残差连接）/img_18.png)

这也解释了为什么 Transformer 可以堆很多层：每一层只需要学习"在现有理解基础上做什么修正"，而不是"从头理解整个句子"。

## 10.9 与 ResNet 的对比

| 特性 | ResNet | Transformer |
| --- | --- | --- |
| 残差连接 | ✅ | ✅ |
| 解决梯度消失 | ✅ | ✅ |
| 解决退化问题 | ✅ | ✅ |
| 应用场景 | 图像 | 序列 |
| 子层类型 | 卷积层 | Attention + FFN |

## 10.10 TensorFlow 实现

```python
import tensorflow as tf
class ResidualBlock(tf.keras.layers.Layer):
    def __init__(self, sublayer):
        super().__init__()
        self.sublayer = sublayer
        self.norm = tf.keras.layers.LayerNormalization(epsilon=1e-6)
    def call(self, x, **kwargs):
        # Pre-Norm + 残差
        return x + self.sublayer(self.norm(x), **kwargs)
# 验证梯度不消失
import numpy as np
# 模拟 100 层，有残差连接
x = tf.Variable(tf.ones([1, 10]))
with tf.GradientTape() as tape:
    h = x
    for _ in range(100):
        h = h + tf.zeros_like(h)  # F(x) = 0，模拟残差
    loss = tf.reduce_sum(h)
grad = tape.gradient(loss, x)
print("有残差连接，梯度:", grad.numpy())  # 梯度为 1，不消失
# 模拟 100 层，没有残差连接
x = tf.Variable(tf.ones([1, 10]))
with tf.GradientTape() as tape:
    h = x
    for _ in range(100):
        h = h * 0.9  # 每层梯度 0.9
    loss = tf.reduce_sum(h)
grad = tape.gradient(loss, x)
print("无残差连接，梯度:", grad.numpy())  # 梯度约为 0.9^100 ≈ 0
```

## 10.11 深度与残差连接

| 模型 | 层数 | 残差连接 |
| --- | --- | --- |
| 原始 Transformer | 6 | ✅ |
| BERT-Base | 12 | ✅ |
| BERT-Large | 24 | ✅ |
| GPT-3 | 96 | ✅ |
| Llama 3 70B | 80 | ✅ |

没有残差连接，这些深层模型根本无法训练。

## 本章总结

残差连接的三个作用：

![](附件资源/Transformer%20与大语言模型：第10章%20Residual%20（残差连接）/img_19.png)

核心公式：

## 本章思考题

- 为什么残差连接要求输入和输出的 Shape 相同？如果不同怎么办？
- 如果 F(x) 学到了一个很大的值，残差连接会有什么问题？
- 残差连接和 LSTM 的 Cell State 有什么相似之处？
- 为什么说残差连接让"学习恒等映射"变得更容易？

## 下一章预告

下一章我们进入 **第三篇：Encoder**。

我们将看到：

- Encoder 是如何一层一层理解句子的？
- CLS Token 是什么？
- 为什么 Encoder 的输出可以作为 Sentence Embedding？

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484368&idx=1&sn=387f6ebd92094670b08965984bf080c6&chksm=fa59b7a2cd2e3eb40f79a5c34a9ef6e5eb45c962fbe1bf7b21de8ab773ae9576880a2b4b7b9b
