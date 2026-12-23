---
source_url: "https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484344&idx=1&sn=00a0cd4d0732adf444489ad6317d255d&chksm=fa59b7cacd2e3edcef2c4436d95f9a9ba18a35a2fd091db8ac01e445eaa473d283b2c6b0da66"
title: "Transformer 与大语言模型：第9章 LayerNorm 归一化层"
account: "怒江小屋"
published_at: "2026-09-30 19:44:00"
saved_at: "2026-12-13 13:06:27"
sync_id: "art_e7d5c86d7cfd47ecad4a6c1ad6119a2a"
parse_status: "ok"
---

# Transformer 与大语言模型：第9章 LayerNorm 归一化层

# 第9章 LayerNorm

> **本章目标：**
> 理解为什么 Transformer 使用 LayerNorm 而不是 BatchNorm，以及 RMSNorm 的原理。

## 本章目录

- 9.1 为什么需要归一化？
- 9.2 BatchNorm 是什么？
- 9.3 为什么 Transformer 不用 BatchNorm？
- 9.4 LayerNorm 的思想
- 9.5 LayerNorm 的数学推导与手算
- 9.6 BatchNorm vs LayerNorm 对比
- 9.7 在 Transformer 中的位置
- 9.8 RMSNorm
- 9.9 TensorFlow 实现
- 9.10 各模型使用的归一化方案
- 本章总结
- 本章思考题
- 下一章预告

## 9.1 为什么需要归一化？

神经网络训练时，每一层的输入分布会随着参数更新而变化，这个现象叫做：

> **Internal Covariate Shift（内部协变量偏移）**

这会导致：

- 训练不稳定
- 需要很小的学习率
- 收敛慢

归一化层的作用是：

> **让每一层的输入保持稳定的分布。**

## 9.2 BatchNorm 是什么？

BatchNorm 对一个 batch 内的所有样本，在同一个特征维度上归一化：

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_1.png)

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_2.png)

其中

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_3.png)

和

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_4.png)

是 batch 内的均值和方差。

## 9.3 为什么 Transformer 不用 BatchNorm？

BatchNorm 有一个严重问题：

> **它依赖 batch 内的统计信息。**

对于 NLP 任务：

- 序列长度不同 ：不同样本的 Token 数量不同，很难对齐
- batch 太小时不稳定 ：LLM 训练时 batch 很小（受显存限制）
- 推理时问题 ：推理时 batch=1，BatchNorm 的统计信息不准确

## 9.4 LayerNorm 的思想

LayerNorm 不在 batch 维度归一化，而是在**每个样本的特征维度**上归一化：

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_5.png)

每个样本独立归一化，不依赖其他样本。

在 Transformer 中，这意味着：**对每个 Token 自己的 512 个特征值做归一化**。

```css
              512 个特征维度
          ┌──────────────────┐
The       │ x x x x ... x    │  ← 对这一行的512个数算均值和方差
bank      │ x x x x ... x    │  ← 对这一行的512个数算均值和方差
approved  │ x x x x ... x    │  ← 对这一行的512个数算均值和方差
loan      │ x x x x ... x    │  ← 对这一行的512个数算均值和方差
          └──────────────────┘
```

 `bank`  的归一化只看  `bank`  自己的 512 个数，不会把  `The` 、 `approved` 、 `loan`  混进来。

## 9.5 LayerNorm 的数学推导与手算

对于输入向量

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_6.png)

：

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_7.png)

我们用一个 4 维向量逐步手算，让每一步完全透明。

**假设  `bank`  的向量是：**

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_8.png)

**Step 1：计算均值**

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_9.png)

**Step 2：计算方差**

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_10.png)

**Step 3：计算标准差**

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_11.png)

**Step 4：归一化（每个值减均值，除以标准差）**

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_12.png)

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_13.png)

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_14.png)

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_15.png)

归一化后：

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_16.png)

此时均值≈0，方差≈1。

**Step 5：缩放和平移（可学习参数

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_17.png)

,

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_18.png)

）**

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_19.png)

（scale）和 （shift）是**每个维度独立的可训练参数**，初始化为

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_20.png)

。

假设训练后模型学到

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_21.png)

：

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_22.png)

所以 LayerNorm 并不是强制让所有层永远保持"均值=0，方差=1"——归一化只是中间步骤，模型可以通过  和  学习适合当前任务的缩放和偏移。

## 9.6 BatchNorm vs LayerNorm 对比

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_23.png)

- BatchNorm ：对同一个特征维度，跨所有样本计算均值和方差（竖着看一列）
- LayerNorm ：对同一个样本，跨所有特征维度计算均值和方差（横着看一行）

| 特性 | BatchNorm | LayerNorm |
| --- | --- | --- |
| 归一化方向 | Batch 维度 | Feature 维度 |
| 依赖 batch | ✅ | ❌ |
| 适合 NLP | ❌ | ✅ |
| 适合 CV | ✅ | 可以 |
| 推理时稳定 | 需要运行均值 | ✅ |
| batch=1 时 | 不稳定 | ✅ |

## 9.7 在 Transformer 中的位置

LayerNorm 在 Transformer Block 中有两种放置方式：

**Post-Norm（原始论文）**：

```css
x → Attention → x + Attention(x) → LayerNorm → FFN → x + FFN(x) → LayerNorm
```

**Pre-Norm（现代 LLM）**：

```css
x → LayerNorm → Attention → x + Attention(LN(x)) → LayerNorm → FFN → x + FFN(LN(x))
```

现代 LLM 几乎都用 Pre-Norm，因为训练更稳定。

### 9.7.1 LayerNorm 会不会把不同 Token 的语义"洗掉"？

这是一个非常自然的疑问：如果每个 Token 都被归一化到均值≈0、方差≈1，不同 Token 会不会变得无法区分？

**我们先构造一个"吓人"的例子。**

假设：

```ini
bank = [1, 2, 3, 4]
loan = [10, 20, 30, 40]
```

对  `bank`  做 LayerNorm（前面已算过）：

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_24.png)

对  `loan`  做 LayerNorm：

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_25.png)

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_26.png)

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_27.png)

**它们变成完全一样了！** 😱

是不是说明 LayerNorm 把语义洗掉了？

**别慌。** 仔细看这个例子的特殊之处：

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_28.png)

 `loan`  的向量恰好是  `bank`  的 **10 倍**——它们内部各维度的比例关系完全一样。LayerNorm 消除的就是"整体偏移"和"整体缩放"，所以简单成比例的两个向量确实会变一样。

**但真实 Transformer 中，不同 Token 的向量几乎不可能是简单的比例关系。**

**换一个真实的例子：**

```ini
bank = [1, 2, 3, 4]
loan = [10, 18, 35, 22]
```

 `loan`  不是  `bank`  的等比放大——它们内部各维度的相对结构不同。

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_29.png)

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_30.png)

**完全不同！** 虽然都满足"均值≈0，方差≈1"，但内部数值模式完全不一样。

**山脉类比**

把每个 Token 的向量想象成一条山脉的轮廓：

```nginx
bank 的山脉：  低 → 中低 → 中高 → 高      （均匀上升）
loan 的山脉：  低 → 中低 → 很高 → 接近平均  （中间有尖峰）
```

LayerNorm 做的事情相当于：

> **把每条山脉都移动到海拔 0，并缩放到相同的整体高度范围。**

移动和缩放之后，山脉的**形状**（哪里高、哪里低、起伏的模式）仍然不同——这就是 Token 之间的语义差异。

**为什么数学上不会丢信息？**

LayerNorm 对所有维度减去**同一个**均值、除以**同一个**标准差，因此：

- 如果归一化前 ![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_31.png) ，归一化后仍然 ![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_32.png) （大小顺序不变）
- 维度之间的相对差异模式被完整保留

唯一丢失的是"整体偏移"和"整体缩放"——而这两者对于区分不同 Token 的语义几乎没有贡献。

> 💡 **总结**：LayerNorm 只有在两个向量恰好成正比时才会"洗掉"区别。真实训练出的 Token 向量结构各不相同，LayerNorm 不会损害它们之间的语义差异。而且后面的 、 参数还允许模型学习恢复需要的缩放和偏移。

## 9.8 RMSNorm

RMSNorm（Root Mean Square Layer Normalization）是 LayerNorm 的简化版本。

**LayerNorm** 需要计算均值和方差：

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_33.png)

**RMSNorm** 只计算 RMS（均方根），去掉了均值：

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_34.png)

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_35.png)

### 9.8.1 为什么 Qwen 和 Llama 用 RMSNorm？

| 特性 | LayerNorm | RMSNorm |
| --- | --- | --- |
| 计算量 | 需要均值+方差 | 只需均方根 |
| 速度 | 较慢 | 更快（约快 10-15%） |
| 效果 | 好 | 接近 LayerNorm |
| 参数 | γ, β | 只有 γ |

RMSNorm 的假设是：

> **归一化的主要作用来自缩放（scale），而不是平移（shift）。**

去掉均值计算（去掉 β）后，效果几乎不变，但速度更快。

## 9.9 TensorFlow 实现

```python
import tensorflow as tf
# LayerNorm（Keras 内置）
layer_norm = tf.keras.layers.LayerNormalization(epsilon=1e-6)
x = tf.random.normal([2, 5, 512])
output = layer_norm(x)
print(output.shape)  # (2, 5, 512)
# RMSNorm 手动实现
class RMSNorm(tf.keras.layers.Layer):
    def __init__(self, d_model, epsilon=1e-6):
        super().__init__()
        self.epsilon = epsilon
        self.gamma = self.add_weight(
            shape=(d_model,), initializer='ones', name='gamma'
        )
    def call(self, x):
        # x: [batch, seq, d_model]
        rms = tf.sqrt(tf.reduce_mean(tf.square(x), axis=-1, keepdims=True) + self.epsilon)
        return x / rms * self.gamma
# 测试
rms_norm = RMSNorm(d_model=512)
x = tf.random.normal([2, 5, 512])
output = rms_norm(x)
print(output.shape)  # (2, 5, 512)
```

## 9.10 各模型使用的归一化方案

| 模型 | 归一化方案 | 位置 |
| --- | --- | --- |
| 原始 Transformer | LayerNorm | Post-Norm |
| BERT | LayerNorm | Post-Norm |
| GPT-2 | LayerNorm | Pre-Norm |
| GPT-3 | LayerNorm | Pre-Norm |
| Llama 1/2/3 | RMSNorm | Pre-Norm |
| Qwen 1/2 | RMSNorm | Pre-Norm |
| DeepSeek | RMSNorm | Pre-Norm |

## 本章总结

![](附件资源/Transformer%20与大语言模型：第9章%20LayerNorm%20归一化层/img_36.png)

## 本章思考题

- 为什么 BatchNorm 在 batch=1 时不稳定？
- LayerNorm 的 γ 和 β 参数的作用是什么？如果去掉它们会怎样？
- RMSNorm 去掉了均值计算，这意味着什么假设？
- Pre-Norm 为什么比 Post-Norm 训练更稳定？

## 下一章预告

下一章我们讲 **Residual（残差连接）**。

为什么残差连接能防止梯度消失？它和 ResNet 有什么关系？

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484344&idx=1&sn=00a0cd4d0732adf444489ad6317d255d&chksm=fa59b7cacd2e3edcef2c4436d95f9a9ba18a35a2fd091db8ac01e445eaa473d283b2c6b0da66
