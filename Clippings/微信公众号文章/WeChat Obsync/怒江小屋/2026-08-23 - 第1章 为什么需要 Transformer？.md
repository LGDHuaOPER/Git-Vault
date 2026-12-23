---
source_url: "https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247483975&idx=1&sn=bea7de2b84bcc0f474a78d3edb1cb102&chksm=fa59b635cd2e3f23f0d060e12615b348c49cd1578720e6d498fc375dbc84accb3a8243e6064e"
title: "第1章 为什么需要 Transformer？"
account: "怒江小屋"
published_at: "2026-08-23 10:01:17"
saved_at: "2026-12-13 13:02:39"
sync_id: "art_f92cf99b5a4e4e8593c9a84564c2c796"
parse_status: "ok"
---

# 第1章 为什么需要 Transformer？

# 第1章 为什么需要 Transformer？

> **本章目标：**
> 理解 Transformer 为什么会出现，以及它解决了哪些 RNN、LSTM 无法解决的问题。

## 1.1 人工智能是如何理解一句话的？

假设有一句英文：

I love deep learning.
计算机看到的不是文字，而是一串 Token：

token1: I

token2: love

token3: deep

token4: learning
神经网络的任务是：

> **根据这些 Token，理解整句话的含义。**

问题在于：计算机怎么知道  `deep`  和  `learning`  组合在一起是  `deep learning` ，而不是  `deep apple` ？

早期的答案是 RNN。

## 1.2 RNN 的思想

RNN 的核心思想：

> **每读取一个 Token，就更新一次自己的记忆（Hidden State）。**

![](附件资源/第1章%20为什么需要%20Transformer？/img_1.png)

数学表示：

![](附件资源/第1章%20为什么需要%20Transformer？/img_2.png)

其中：

- ![](附件资源/第1章%20为什么需要%20Transformer？/img_3.png) ：当前 Token 的向量（例如 128 维）
- ![](附件资源/第1章%20为什么需要%20Transformer？/img_4.png) ：上一时刻的记忆向量（例如 256 维）
- ![](附件资源/第1章%20为什么需要%20Transformer？/img_5.png) ：更新后的新记忆向量（同样 256 维）

具体计算方式：

![](附件资源/第1章%20为什么需要%20Transformer？/img_6.png)

其中

![](附件资源/第1章%20为什么需要%20Transformer？/img_7.png)

的形状是 [256, 128]（将128维输入映射到256维），

![](附件资源/第1章%20为什么需要%20Transformer？/img_8.png)

的形状是 [256, 256]（将256维记忆映射到256维）。两个矩阵乘法的结果都是256维，所以可以直接相加。

也就是说，Hidden State 是一个**固定长度的向量**（比如 256 维）。每一步，RNN 把当前输入和上一步的记忆分别乘以权重矩阵（投影到相同维度），加在一起，再通过 tanh 激活函数压缩到 [-1, 1] 范围。

可以把 RNN 想象成一个人在听课：每听一句，就把新知识和旧记忆合并，形成新的记忆。但这个"记忆"的容量是固定的（256 维），无论句子多长，都要压缩到这 256 个数字里。

## 1.3 RNN 最大的问题：长距离依赖

假设有一句话：

I was born in Beijing and now I work in Shanghai.
当网络处理到  `Shanghai`  时，还记得  `Beijing`  吗？

理论上应该记得，但实际上越来越难。原因是信息需要经过很长的传递路径：

![](附件资源/第1章%20为什么需要%20Transformer？/img_9.png)

每经过一步，信息都会衰减。这就是：

> **长距离依赖问题（Long-term Dependency）**

类比：老师讲了 100 页课之后，再问你第 1 页的电话号码  `13812345678` ，大概率已经忘了。RNN 也是如此。

## 1.4 为什么会忘？梯度消失

RNN 每一步都会乘以一个权重矩阵。反向传播时，梯度也要经过同样多的乘法：

![](附件资源/第1章%20为什么需要%20Transformer？/img_10.png)

如果每次乘的值小于 1（例如 0.9）：

![](附件资源/第1章%20为什么需要%20Transformer？/img_11.png)

梯度几乎消失，前面的层无法更新。这就是**梯度消失（Vanishing Gradient）**。

## 1.5 LSTM 为什么出现？

1997 年，为了解决 RNN 的记忆问题，LSTM（Long Short-Term Memory，长短期记忆网络）被提出。

LSTM 在 Hidden State 之外增加了一条 **Cell State**，作为信息的"高速公路"：

![](附件资源/第1章%20为什么需要%20Transformer？/img_12.png)

三个门的作用：

| 门 | 作用 |
| --- | --- |
| Forget Gate | 决定遗忘 Cell State 中的哪些信息 |
| Input Gate | 决定把哪些新信息写入 Cell State |
| Output Gate | 决定从 Cell State 中输出哪些信息 |

Cell State 可以让信息跨越很多步直接传递，大幅缓解了梯度消失问题。

### 为什么 Cell State 能缓解梯度消失？

关键区别在于**信息传递的方式**：

- RNN ： ![](附件资源/第1章%20为什么需要%20Transformer？/img_13.png) ，每一步都要乘以权重矩阵 W 再过 tanh，梯度被反复压缩。
- LSTM Cell State ： ![](附件资源/第1章%20为什么需要%20Transformer？/img_14.png) ，信息是通过 逐元素乘法和加法 传递的。

这里的

![](附件资源/第1章%20为什么需要%20Transformer？/img_15.png)

是**逐元素乘法**（Hadamard product）：两个相同维度的向量，对应位置的元素分别相乘。例如

![](附件资源/第1章%20为什么需要%20Transformer？/img_16.png)

。这和矩阵乘法不同——矩阵乘法会混合所有维度，而逐元素乘法让每个维度独立地决定"保留多少"。

Cell State 的更新是"忘掉一部分旧信息（乘以 Forget Gate），加入一部分新信息（加法）"。这里的 Forget Gate

![](附件资源/第1章%20为什么需要%20Transformer？/img_17.png)

是一个 0 到 1 之间的值：

- 当 ![](附件资源/第1章%20为什么需要%20Transformer？/img_18.png) 时：信息 完全保留 ，梯度可以无损回传
- 当 ![](附件资源/第1章%20为什么需要%20Transformer？/img_19.png) 时：信息缓慢衰减，但比 RNN 好得多

这和 ResNet 的残差连接（第10章）思想相同——提供一条"梯度高速公路"，让梯度不需要穿过非线性变换就能传播。

## 1.6 GRU：LSTM 的简化版

2014 年，GRU（Gated Recurrent Unit）被提出。它的思想和 LSTM 相同——用门控制信息流——但结构更简单。

GRU 把 LSTM 的三个门简化为两个门，并且去掉了 Cell State：

![](附件资源/第1章%20为什么需要%20Transformer？/img_20.png)

| 门 | 作用 | 对应 LSTM |
| --- | --- | --- |
| Reset Gate | 决定忽略多少历史信息来计算候选状态 | 类似 Forget Gate |
| Update Gate | 决定保留多少旧状态、混入多少新信息 | 同时扮演 Forget + Input Gate |

### Reset Gate 和 Update Gate 的直觉

GRU 的计算可以简化理解为：

![](附件资源/第1章%20为什么需要%20Transformer？/img_21.png)

其中

![](附件资源/第1章%20为什么需要%20Transformer？/img_22.png)

是 Update Gate（0到1之间），

![](附件资源/第1章%20为什么需要%20Transformer？/img_23.png)

是用 Reset Gate 计算出的"候选新状态"。

**极端情况帮助理解**：

| 情况 | 含义 | 效果 |
| --- | --- | --- |
| Update Gate ![](附件资源/第1章%20为什么需要%20Transformer？/img_24.png) | 完全保留旧状态 | ![](附件资源/第1章%20为什么需要%20Transformer？/img_25.png) ，当前输入被忽略（“这句不重要，跳过”） |
| Update Gate ![](附件资源/第1章%20为什么需要%20Transformer？/img_26.png) | 完全使用新状态 | ![](附件资源/第1章%20为什么需要%20Transformer？/img_27.png) ，旧记忆被丢弃（“忘掉之前的，重新开始”） |
| Reset Gate ![](附件资源/第1章%20为什么需要%20Transformer？/img_28.png) | 计算候选状态时忽略历史 | 候选 ht~只依赖当前输入（“从零开始理解这个词”） |
| Reset Gate ![](附件资源/第1章%20为什么需要%20Transformer？/img_29.png) | 计算候选状态时保留历史 | 候选 结合了历史和当前输入（“基于上下文理解这个词”） |

### LSTM vs GRU

| 特性 | LSTM | GRU |
| --- | --- | --- |
| 门的数量 | 3 个 | 2 个 |
| 有 Cell State | ✅ | ❌（只有 Hidden State） |
| 参数量 | 较多 | 较少（约少 1/3） |
| 训练速度 | 较慢 | 较快 |
| 效果 | 略好（长序列） | 接近（短序列） |

GRU 的优势是参数少、训练快，在很多任务上效果接近 LSTM。但两者有一个共同的根本问题—— **都是串行计算，无法并行**。

> 💡 **总结**：RNN → LSTM → GRU 是一条"用门控改善记忆"的路线。但无论门设计得多巧妙，串行计算的本质没有变。Transformer 选择了一条完全不同的路：放弃串行，直接全局交互。

## 1.7 LSTM/GRU 仍然存在的两个大问题

LSTM 和 GRU 比原始 RNN 好很多，但还有两个根本性的问题没有解决。

### 问题一：不能并行计算

RNN/LSTM/GRU 必须按时间步顺序计算：

![](附件资源/第1章%20为什么需要%20Transformer？/img_30.png)

第 2 个 Token 必须等第 1 个算完，第 3 个必须等第 2 个算完。GPU 有成千上万个核心，却只能串行使用，利用率极低。

相比之下，CNN 处理图片时，所有像素的卷积可以同时计算，GPU 利用率很高。

### 问题二：长距离信息仍然难以传递

即使有了 Cell State，信息仍然需要经过每一个时间步传递。对于很长的文本（如 1000 个 Token），早期的信息依然容易被稀释。

## 1.8 Transformer 的核心思想

Google 的研究人员提出了一个大胆的想法：

> **既然每个 Token 最终都需要理解整个句子，那为什么不让它一开始就直接和所有 Token 交流？**

RNN 的信息传递方式（串行、逐步）：

![](附件资源/第1章%20为什么需要%20Transformer？/img_31.png)

Transformer 的信息传递方式（并行、直接）：

![](附件资源/第1章%20为什么需要%20Transformer？/img_32.png)

每个 Token 都独立地执行一次"拉取"操作（4个Token并行执行4次），最终所有 Token 都获得了全局信息。

更精确地说，Attention 是一个**拉取（Pull）操作**：每个 Token 主动从所有其他 Token 那里拉取信息，然后加权融合到自己的表示中。

这不是"互相交流"——当 Token “I” 拉取 “love” 的信息时，“love” 并不会因此获得 “I” 的信息。“love” 需要在自己作为 Query 时，才会主动去拉取 “I” 的信息。

最终效果是：经过一层 Attention 后，每个 Token 的新表示都融合了来自所有 Token 的信息，不需要经过中间步骤。这就是 **Attention**，也是 Transformer 最大的创新。

## 1.9 2017 年：一篇改变 AI 历史的论文

2017 年，Google 发布了论文：

> **Attention Is All You Need**

论文提出了 Transformer 架构。此后，几乎所有现代大语言模型都基于 Transformer：

| 模型 | 公司 | 基于 Transformer |
| --- | --- | --- |
| GPT 系列 | OpenAI | ✅ |
| BERT | Google | ✅ |
| Qwen | 阿里巴巴 | ✅ |
| Llama | Meta | ✅ |
| DeepSeek | DeepSeek | ✅ |
| Gemini | Google | ✅ |

## 本章总结

RNN/LSTM/GRU 存在的根本问题，以及 Transformer 如何解决：

| 问题 | RNN | LSTM | GRU | Transformer |
| --- | --- | --- | --- | --- |
| 长距离依赖 | ❌ | ⚠️ 改善 | ⚠️ 改善 | ✅ |
| 并行计算 | ❌ | ❌ | ❌ | ✅ |
| GPU 利用率 | 低 | 低 | 低 | 高 |
| 训练速度 | 慢 | 慢 | 中等 | 快 |
| 全局信息获取 | 差 | 一般 | 一般 | 强 |

Transformer 的核心思想只有一句话：

> **不要让信息一步一步传递，而是让每个 Token 直接从所有 Token 中拉取需要的信息。**

注意：这里的"拉取"是精确的。每个 Token 作为"提问者"（Query），去所有 Token 中查找相关信息并加权获取。这个机制使得信息传递路径从 O(N) 缩短为 O(1)。

所谓"路径长度"是指：一个 Token 的信息要到达另一个 Token，最少需要经过几步计算。

RNN: token1的信息，经过token2，经过token3，.... 到达tokenN

路径长度等于N-1步（必须逐步传递）

Transformer：token1的信息直接被tokenN拉取

路径长度=1步（一次attention即可）

路径越短，信息损失越少，梯度传播也越容易。

这句话几乎贯穿了整本书。

## 本章核心模块：Attention（概念引入）

| 问题 | 回答 |
| --- | --- |
| **1. 为什么需要它？** | RNN/LSTM/GRU 的串行计算导致长距离依赖差、无法并行。Attention 让每个 Token 直接从全局拉取信息，解决了这两个根本问题。 |
| **2. 它位于整个架构的哪里？** | Attention 是 Transformer Block 的核心组件。每个 Block 里都有一个 Multi-Head Attention 层（第4章详讲）。 |
| **3. 输入 Tensor 的 Shape 是什么？** | [batch_size, seq_len, d_model]，例如 [1, 3, 512]（1个句子，3个Token，512维） |
| **4. 输出 Tensor 的 Shape 是什么？** | 与输入相同：[batch_size, seq_len, d_model]。Shape 不变，但每个 Token 的向量已融合了全局信息。 |
| **5. 它内部到底做了什么？** | 每个 Token 生成 Query，与所有 Token 的 Key 计算相关度，然后按相关度从所有 Token 的 Value 中加权拉取信息。（第6章详细推导） |
| **6. 如果没有它，会发生什么？** | 退回 RNN：信息逐步传递，长距离依赖差，无法并行，GPU 利用率低，训练极慢。 |

## 本章常见误区

| 误区 | 正确理解 |
| --- | --- |
| ❌ Transformer 完全取代了 RNN | ✅ 在某些低资源、短序列场景，RNN/GRU 仍然有用（如嵌入式设备） |
| ❌ LSTM 已经完全过时 | ✅ LSTM 在小数据、短序列、实时流式场景仍有优势 |
| ❌ Attention 是一种全新的数学发明 | ✅ Attention 的思想（加权求和）很早就有，Transformer 的贡献是证明"只用 Attention 就够了" |
| ❌ Transformer 一定比 RNN 好 | ✅ Transformer 的 O(N²) 复杂度在超长序列时可能不如线性 RNN（如 Mamba） |

## 本章思考题

- 为什么 RNN 必须按时间顺序计算，而 CNN 可以并行？
- LSTM 的三个门解决了什么问题？为什么仍然不能完全解决长距离依赖？
- 如果一句话有 10,000 个 Token，RNN 和 Transformer 在信息传播路径上有什么本质区别？
- 如果你设计一种新的神经网络，你会选择"逐步传递信息"还是"直接全局交互"？为什么？

## 下一章预告

下一章我们正式进入 **Transformer 的整体架构**，回答很多人最困惑的问题：

- Transformer 从2017年到2024年经历了怎样的演进？
- 文字是如何变成 Transformer 能处理的向量的？
- Encoder 和 Decoder 各自的结构是什么？
- Encoder 到底输出什么？
- 为什么 Decoder 需要 Cross-Attention？
- 为什么 BERT 只有 Encoder？为什么 GPT 只有 Decoder？
- 一句话从输入到输出，Tensor Shape 是如何变化的？

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247483975&idx=1&sn=bea7de2b84bcc0f474a78d3edb1cb102&chksm=fa59b635cd2e3f23f0d060e12615b348c49cd1578720e6d498fc375dbc84accb3a8243e6064e
