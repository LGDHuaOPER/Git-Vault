---
source_url: "https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484303&idx=1&sn=b0d900574b0b5e97f54e0f19de5e77b1&chksm=fa59b7fdcd2e3eeb579da6ce661be0b981c954488603d014716f1728d209a4fbe8c27ace084a"
title: "Transformer 与大语言模型：第8章 Feed Forward Network（FFN 网络）"
account: "怒江小屋"
published_at: "2026-09-28 20:03:00"
saved_at: "2026-12-13 13:05:39"
sync_id: "art_65069582df24494c91ec8087e65d31e3"
parse_status: "ok"
---

# Transformer 与大语言模型：第8章 Feed Forward Network（FFN 网络）

# 第8章 Feed Forward Network

> **本章目标：**
> 理解 FFN 在 Transformer Block 中的作用，以及为什么维度要扩大四倍，GELU/SwiGLU 的原理。

## 本章目录

- 8.1 如果没有 FFN 会怎样？
- 8.2 FFN 的结构
- 8.3 为什么需要 FFN？
- 8.4 为什么维度扩大四倍？
- 8.5 激活函数
- 8.6 FFN 存储了什么？
- 8.7 TensorFlow 实现
- 8.8 参数量分析
- 8.9 FFN 与 CNN 的对比
- 本章总结
- 本章思考题
- 下一章预告

## 8.1 如果没有 FFN 会怎样？

在进入 FFN 的结构之前，我们先问一个关键问题：**如果 Transformer Block 只有 Attention，没有 FFN，会发生什么？**

假设一句话：

```nginx
The bank approved my loan.
```

Attention 工作以后， `bank`  去查看所有 Token，算出注意力权重：

```apache
The       5%
approved  40%
loan      55%
```

于是  `bank`  的新向量变成了：

```apache
bank_new = 0.05×The + 0.40×approved + 0.55×loan
```

请问： `bank`  现在理解自己的含义了吗？

**没有。**

因为 Attention 只做了一件事：**把别人的信息拿过来**。它没有对收集到的信息进行任何"加工"或"推理"。

**一个生活中的类比**

假设你准备买房，于是问了三个朋友：

- 朋友 A：“位置很好”
- 朋友 B：“学区不错”
- 朋友 C：“价格偏贵”

这就是 Attention 干的事—— **收集意见**。

但收集完意见之后，你做出决定了吗？当然没有。你还需要**自己思考**：综合位置、学区、价格，结合自己的预算和需求，形成判断。

**FFN 就是那个"自己思考"的环节。**

```ini
Attention = 和别人聊天，收集信息
FFN       = 回家自己思考，形成判断
```

所以 FFN 更准确的名字应该叫 **Per-Token Thinker（每个 Token 的独立思考器）**。

## 8.2 FFN 的结构

理解了 FFN 的定位，再来看它的数学形式就很自然了：

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_1.png)

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_2.png)

关键参数：

-  `d_model`  ：输入/输出维度（如 512）
-  `dff`  ：中间层维度（如 2048，通常是 d_model 的 4 倍）

其中

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_3.png)

、

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_4.png)

、

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_5.png)

、

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_6.png)

**全部是通过反向传播训练出来的可学习参数**——和 Attention 中的

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_7.png)

、

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_8.png)

、

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_9.png)

、

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_10.png)

一样，它们在训练过程中不断更新，学习如何对 Token 进行最有效的非线性变换。

注意：**FFN 对每个 Token 独立计算，Token 之间互不干扰**。这和 Attention 完全不同——Attention 是 Token 之间的交流，FFN 是每个 Token 的内部加工。同一层内所有 Token 共享同一套

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_11.png)

、

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_12.png)

（参数共享），但**不同层的 FFN 参数是完全独立的**——第 1 层有自己的

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_13.png)

、

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_14.png)

，第 2 层有自己的

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_15.png)

、

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_16.png)

，互不共享。这使得不同层的 FFN 可以学习不同层次的知识和变换模式。

## 8.3 为什么需要 FFN？

继续  `bank`  的例子。

Attention 之后， `bank_new`  里已经融合了  `loan`  和  `approved`  的信息。但 Transformer 还不知道"哦，这是金融银行！"——因为 Attention **只做融合，不做推理**。

FFN 收到  `bank_new`  后，开始"思考"。它内部可能学到了这样的模式：

```
如果：loan 信息很强 + approved 信息很强
那么：bank → 金融银行（而不是河岸）
```

于是输出一个更精确的语义向量—— `bank`  从"可能是银行也可能是河岸"变成了"确定是金融银行"。

**这是第一次真正发生"语义加工"。**

| 组件 | 做什么 | 类比 | Token 之间交互？ |
| --- | --- | --- | --- |
| Self-Attention | 收集其他 Token 的信息 | 开会讨论 | ✅ |
| FFN | 对收集到的信息独立加工 | 回家自己整理笔记 | ❌ |

> **为什么 FFN 是独立计算而不是再次全局交互？** 因为 Attention 已经把需要的信息收集完了。就像开会时你已经听到了所有人的意见，回家整理笔记时不需要再打电话给同事——你需要的是**安静思考**，不是继续收集信息。

## 8.4 为什么维度扩大四倍？

原始论文中  `dff = 4 × d_model` （512 → 2048）。

**这也可以用"思考过程"来类比。**

当别人告诉你"苹果发布新手机"时，你的脑子里不会只有"苹果"两个字。你会联想到：

```nginx
iPhone → 发布会 → Tim Cook → 股价 → Apple Store → AI ...
```

这就是**展开（Expansion）**——大脑需要一个比输入更大的"思考空间"，才能充分处理信息。

FFN 的三步过程：

| 步骤 | 维度变化 | 做什么 | 类比 |
| --- | --- | --- | --- |
| 第一层 | 512 → 2048 | 展开到更大空间 | 把文件夹的纸全部摊开，联想更多内容 |
| 激活函数 | 2048 → 2048 | 非线性变换 | 做出判断：哪些联想有用，哪些要丢弃 |
| 第二层 | 2048 → 512 | 压缩回原始维度 | 整理总结，形成最终观点 |

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_17.png)

**为什么一定要有中间的非线性激活？**

如果没有激活函数：

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_18.png)

两个线性变换的组合**还是一个线性变换**——相当于什么都没做。加入非线性（ReLU/GELU），FFN 才能学习复杂的、非线性的语义模式。

## 8.5 激活函数

### 8.5.1 ReLU

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_19.png)

```perl
     |
  /  |
 /   |
/    |
─────┼─────
     |
```

优点：简单，计算快
缺点：负数区域梯度为 0（Dead ReLU 问题）

### 8.5.2 GELU

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_20.png)

其中

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_21.png)

是标准正态分布的累积分布函数。

近似公式：

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_22.png)

GELU 的特点：

- 在负数区域也有非零梯度（平滑过渡）
- 比 ReLU 更平滑
- BERT、GPT-2 使用 GELU

### 8.5.3 SwiGLU

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_23.png)

其中

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_24.png)

，

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_25.png)

是逐元素乘法。

SwiGLU 的特点：

- 使用门控机制（GLU = Gated Linear Unit）
- Llama、Qwen、PaLM 使用 SwiGLU
- 通常比 GELU 效果更好

### 8.5.4 SwiGLU 的维度调整

SwiGLU 有一个重要的实现细节：它有**三个**权重矩阵（W_gate、W_up、W_down），而标准 FFN 只有两个（W_1、W_2）。

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_26.png)

如果 dff 仍然是 4×d_model，SwiGLU 的参数量是标准 FFN 的 **1.5 倍**（3个矩阵 vs 2个矩阵）。

为了保持总参数量不变，现代 LLM 会**缩小** dff：

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_27.png)

实际上还会向上取整到 128 的倍数（为了 GPU 计算效率）。

| 模型 | d_model | dff | 比例 | 说明 |
| --- | --- | --- | --- | --- |
| 原始 Transformer | 512 | 2048 | 4× | ReLU, 标准FFN |
| GPT-2 | 768 | 3072 | 4× | GELU, 标准FFN |
| Llama 2 7B | 4096 | 11008 | 2.69× | SwiGLU, 缩小dff |
| Qwen2 7B | 3584 | 18944 | 5.29× | SwiGLU, 更大dff |

> 💡 **记忆要点**：SwiGLU 多了一个矩阵，所以要把 dff 缩小到约 2/3×4=8/3 倍，才能保持和标准 FFN 相同的参数量。

| 激活函数 | 使用模型 | 特点 |
| --- | --- | --- |
| ReLU | 原始 Transformer | 简单，有 Dead ReLU |
| GELU | BERT, GPT-2 | 平滑，效果好 |
| SwiGLU | Llama, Qwen | 门控，现代LLM首选，需调整dff |

## 8.6 FFN 存储了什么？

这是近年来 Transformer 研究的一个重要发现：**FFN 不仅仅是"变换器"，它还是"知识库"。**

研究论文（Geva et al., 2021）发现，FFN 的每个神经元可以看作一个 **Key-Value 记忆单元**：

- 的每一行相当于一个 Key（匹配模式）
- 的每一列相当于一个 Value（存储的知识）

当输入匹配某个 Key 时，对应的 Value 就被"激活"并输出。

例如，FFN 内部可能学到了这些知识：

```javascript
Key: "...capital of France..."  →  Value: 巴黎相关的向量
Key: "...wrote Harry Potter..." →  Value: J.K. Rowling 相关的向量
Key: "...Python creator..."     →  Value: Guido van Rossum 相关的向量
```

这解释了一个重要现象：

> **Attention 负责"什么时候调用知识"，FFN 负责"存储知识本身"。**

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_28.png)

这也是为什么 GPT 这么大时，**FFN 的参数量远超 Attention**——因为知识需要存储空间。Attention 只需要学会"如何路由信息"，而 FFN 要记住整个世界的知识。

很多关于"知识编辑"的论文（如 ROME、MEMIT）发现：**只修改 FFN 中某几个神经元的权重，就可以改变模型对某个事实的记忆**（比如让模型认为"埃菲尔铁塔在伦敦"），而不需要重新训练整个模型。这进一步证明了 FFN 的"知识存储"角色。

## 8.7 TensorFlow 实现

```python
import tensorflow as tf
class FeedForward(tf.keras.layers.Layer):
    def __init__(self, d_model, dff, activation='gelu'):
        super().__init__()
        self.dense1 = tf.keras.layers.Dense(dff, activation=activation)
        self.dense2 = tf.keras.layers.Dense(d_model)
    def call(self, x):
        # x: [batch, seq, d_model]
        x = self.dense1(x)  # [batch, seq, dff]
        x = self.dense2(x)  # [batch, seq, d_model]
        return x
# SwiGLU 实现
class SwiGLU(tf.keras.layers.Layer):
    def __init__(self, d_model, dff):
        super().__init__()
        self.W = tf.keras.layers.Dense(dff, use_bias=False)
        self.V = tf.keras.layers.Dense(dff, use_bias=False)
        self.W2 = tf.keras.layers.Dense(d_model, use_bias=False)
    def call(self, x):
        # Swish(xW) ⊗ (xV)
        gate = tf.nn.silu(self.W(x))  # Swish = SiLU
        value = self.V(x)
        return self.W2(gate * value)
# 测试
ffn = FeedForward(d_model=512, dff=2048)
x = tf.random.normal([2, 5, 512])
output = ffn(x)
print(output.shape)  # (2, 5, 512)
```

## 8.8 参数量分析

| 参数 | Shape | 参数量 |
| --- | --- | --- |
| W_1 | [d_model, dff] | d_model × dff |
| b_1 | [dff] | dff |
| W_2 | [dff, d_model] | dff × d_model |
| b_2 | [d_model] | d_model |
| ** 总计 ** |  | ** ≈ 2 × d_model × dff ** |

对于 d_model=512, dff=2048：2 × 512 × 2048 = 2,097,152 ≈ 200万参数。

注意：FFN 的参数量是 Multi-Head Attention 的 2 倍！

## 8.9 FFN 与 CNN 的对比

FFN 本质上是一个 1×1 卷积：

| 特性 | FFN | 1×1 CNN |
| --- | --- | --- |
| 感受野 | 单个位置 | 单个位置 |
| 参数共享 | 所有位置共享 | 所有位置共享 |
| 并行计算 | ✅ | ✅ |
| 本质 | 逐位置 MLP | 逐像素 MLP |

## 本章总结

FFN = 两层全连接 + 激活函数：

![](附件资源/Transformer%20与大语言模型：第8章%20Feed%20Forward%20Network（FFN%20网络）/img_29.png)

## 本章思考题

- 为什么 FFN 对每个 Token 独立计算，而不是像 Attention 一样考虑所有 Token？
- 如果把 FFN 去掉，只保留 Attention，模型会有什么问题？
- SwiGLU 中的"门控"机制有什么好处？
- 为什么说 FFN 存储了"知识"？这和 Attention 存储的信息有什么区别？

## 下一章预告

下一章我们讲 **LayerNorm**。

为什么不用 BatchNorm？LayerNorm 的数学推导是什么？Qwen 为什么用 RMSNorm？

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484303&idx=1&sn=b0d900574b0b5e97f54e0f19de5e77b1&chksm=fa59b7fdcd2e3eeb579da6ce661be0b981c954488603d014716f1728d209a4fbe8c27ace084a
