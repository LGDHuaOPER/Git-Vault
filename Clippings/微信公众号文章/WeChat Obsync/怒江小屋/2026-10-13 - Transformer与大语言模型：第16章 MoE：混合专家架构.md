---
source_url: "https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484720&idx=1&sn=b729f51c13ea2e82333cfb65064b0af8&chksm=fa59b142cd2e385482db8f29f4d6f456ef6388944cd878165ffea5f5859a9b091d08f6c43d0d"
title: "Transformer与大语言模型：第16章 MoE：混合专家架构"
account: "怒江小屋"
published_at: "2026-10-13 19:22:00"
saved_at: "2026-12-13 13:12:58"
sync_id: "art_3a238bd025ff4fc2892e198cba219a09"
parse_status: "ok"
---

# Transformer与大语言模型：第16章 MoE：混合专家架构

# 第16章 MoE：混合专家架构

> **本章目标**
> 理解现代大模型为什么要用 MoE（Mixture of Experts）：它到底怎么计算、为什么有效、为什么难训练、为什么需要负载均衡，以及为什么 DeepSeek、Mixtral 这样的模型能把 MoE 做得如此激进。

上一章我们看到，Qwen、Llama、DeepSeek 相比原始 Transformer 做了一系列改进：RoPE、RMSNorm、GQA、KV Cache、FlashAttention。这些改进大多是在**优化 Attention**。而本章要讲的 MoE，优化的是另一半—— **FFN**。

MoE 是现代大模型（尤其是 DeepSeek 系列）最核心的架构创新之一。它回答了一个非常关键的问题：

> **能不能让模型拥有非常多的参数，但每个 Token 只使用其中一小部分？**

## 本章目录

- 16.1 从 Dense FFN 到稀疏专家
- 16.2 Dense FFN 为什么会成为瓶颈？
- 16.3 MoE 的核心思想
- 16.4 Router 到底在做什么？
- 16.5 MoE 在 Transformer 中的位置：每层独立的专家团队
- 16.6 为什么 Expert 不会变成完全一样？
- 16.7 负载均衡（Load Balancing）
- 16.8 Expert Capacity 与 Token Dispatch
- 16.9 为什么 MoE 的训练比 Dense 更复杂？
- 16.10 MoE 真正的优势不是"省参数"
- 16.11 Total Parameters 与 Active Parameters
- 16.12 Shared Expert 与 Fine-Grained Expert
- 16.13 DeepSeek / Mixtral 类现代 MoE
- 16.14 MoE 与 Dense 的最终对比
- 16.15 Expert 的维度到底是多少？
- 16.16 三个常见疑问：计算量、反向传播与数据
- 16.17 本章总结
- 本章思考题
- 下一章预告

## 16.1 从 Dense FFN 到稀疏专家

先回忆普通 Transformer 的 FFN。一个 Transformer Block 大致是：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_1.png)

Dense 模型里，所有 Token 都经过**同一个** FFN：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_2.png)

MoE 的核心变化是：把这一个固定的 FFN，换成**多个 FFN + 一个动态路由**：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_3.png)

用一句话概括这个变化：

> **一个固定 FFN → 多个 FFN + 动态路由**

这里要特别强调一点，否则很容易产生误解：

> **MoE 通常不是把整个 Transformer 复制成多个模型，而主要是把 FFN / MLP 部分专家化。** Attention 部分通常保持不变。

所以不要把"160 个专家"理解成"160 个完整的 Transformer"，而是"某个 FFN 层里有 160 个并列的 FFN 子网络"。

## 16.2 Dense FFN 为什么会成为瓶颈？

传统 Dense FFN 的计算是：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_4.png)

所有 Token 都经过同一套参数

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_5.png)

。也就是说：

> **每一个 Token 都使用同一套参数。**

假设模型有 100B 参数，那么每个 Token 都必须经过对应的大量计算。这导致一个非常关键的绑定关系：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_6.png)

想让模型更"聪明"（更多参数），每个 Token 的计算成本就会同比上升。这正是 Dense 架构的根本瓶颈。

## 16.3 MoE 的核心思想

MoE 把 FFN 复制成多个 Expert（Expert 1、Expert 2、……、Expert N），然后规定：

> **每个 Token 只选择少量 Expert。**

例如总共 64 个 Expert，每个 Token 只激活 2 个：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_7.png)

于是就得到 MoE 最重要的性质：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_8.png)

这就是"参数规模"和"计算规模"的解耦——本章后面会反复回到这个核心。

## 16.4 Router 到底在做什么？

Router（路由器）可以理解成：

> **决定"这个 Token 应该交给哪些专家处理"。**

它的输入是一个 Token 的隐藏状态

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_9.png)

，通过一个小矩阵

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_10.png)

打分后做 softmax：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_11.png)

得到每个 Expert 的分数。例如：

| Expert | Score |
| --- | --- |
| E1 | 0.05 |
| E2 | 0.02 |
| E3 | ** 0.61 ** |
| E4 | 0.12 |
| E5 | ** 0.20 ** |
| … | … |

如果 Top-K = 2，就选出分数最高的 E3 和 E5，最终输出是这两个 Expert 结果的加权和：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_12.png)

整个 Router 的流程可以画成：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_13.png)

## 16.5 MoE 在 Transformer 中的位置：每层独立的专家团队

前面讲的都是"一个 MoE 层"内部发生了什么。但一个完整的 Transformer 有几十个 Block，MoE 到底装在哪里、各层之间是什么关系？这是初学者最容易混淆的地方。

先说结论：

> **在典型的 Transformer-based MoE 模型中，MoE 通常是替换某些 Transformer Block 里的 FFN / MLP 子层；如果每个 Block 都采用 MoE，那么每个 Block 都有自己独立的一组 Experts 和自己的 Router。**

### 16.5.1 普通 Transformer vs MoE Transformer

普通 Transformer 里，每个 Block 是 Attention + 一个 FFN。假设有 32 个 Block，这 32 个 FFN 本来就是不同的参数。MoE Transformer 只是把其中的 FFN 换成"Router + 多个 Expert"：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_14.png)

这里最重要的一点是：**不同 Block 的 Expert 不是同一套参数。** 用

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_15.png)

表示"第

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_16.png)

个 Block 的第

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_17.png)

个 Expert"，那么虽然它们都叫"Expert 1"，但：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_18.png)

参数完全独立。可以理解成**每一层都有自己的一家专家团队**：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_19.png)

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_20.png)

### 16.5.2 不是所有 Block 都一定是 MoE

"MoE 模型"并不意味着每一个 Block 都必须是 MoE。实际架构可以混用，例如某些层用 Dense FFN、某些层用 MoE：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_21.png)

也常见"前几层 Dense、后面大部分 MoE"的设计。所以更严谨的说法是：**MoE 通常用来替换 Transformer Block 中的 FFN / MLP，不同 Block 的 Expert 参数通常彼此独立；具体哪些层使用 MoE，取决于模型架构设计。**

### 16.5.3 为什么不共享 Expert？

假设所有 Block 都共享同一套 Expert，那么每一层都在修改同一批 Expert，会失去一个非常重要的能力—— **不同网络深度学习不同层次的特征**：

| 网络深度 | 通常学到的特征 |
| --- | --- |
| 浅层 | 词法、局部关系 |
| 中层 | 句法、实体关系 |
| 深层 | 语义、推理、任务相关表示 |

如果每一层都拥有独立 Expert，那么每一层可以发展自己的 specialization。

### 16.5.4 Router 也是每层独立的

不仅 Expert 独立，Router 也是每层独立的：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_22.png)

它们不是同一个 Router。因此**同一个 Token 在不同 Block 中，可以被路由到完全不同的 Expert**：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_23.png)

所以前面"每个 Token 从众多 Expert 中选几个"的理解要升级为：

> **每一个采用 MoE 的 Transformer Block 都会重新做一次路由选择。** 一个 Token 不是"一辈子绑定 Expert 3"，而是在每一层重新被路由。

### 16.5.5 这也解释了 MoE 参数量为什么会爆炸

假设 32 个 Block、每个 Block 64 个 Expert，那么总共有

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_24.png)

个 Expert。如果每个 Expert 有 100M 参数，光 Expert 就有

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_25.png)

参数。

但每个 Token 在每一层只激活 Top-2，整个网络真正激活的是

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_26.png)

个 Expert：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_27.png)

这就是 MoE 稀疏性在"整个网络"尺度上的体现。

### 16.5.6 Attention 通常不是 MoE

最后一个关键点：MoE 主要替换 FFN / MLP，**Attention 通常仍然是共享的 Dense Attention**。典型的 MoE Block 结构是：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_28.png)

也就是说，MoE 做的是  `Attention + MoE-FFN` ，而不是  `MoE-Attention + MoE-FFN` 。（研究中也存在稀疏 Attention / 混合架构，但经典 MoE LLM 的主流思路就是把 MLP / FFN 专家化。）

### 16.5.7 一句话彻底记住

> **MoE 不是在整个 Transformer 外面再套一层"专家系统"，而通常是把每一个采用 MoE 的 Transformer Block 中原来的 FFN 替换成"Router + 多个独立 Expert FFN"。不同 Block 的 Expert 和 Router 通常彼此独立；同一个 Token 在每一层都会重新进行路由。**

最终的整体结构如下：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_29.png)

这张图一下就解决了初学者最容易混淆的三个问题：**Expert 在哪里、是不是共享、一个 Token 为什么会在不同层选择不同 Expert。**

## 16.6 为什么 Expert 不会变成完全一样？

这是 MoE 非常值得解释的一件事。如果所有 Expert 最终都学成  `Expert 1 ≈ Expert 2 ≈ Expert 3` ，那 MoE 就没有意义了。

理想情况是不同 Expert 形成不同的分工：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_30.png)

但是这里要非常小心，避免一个常见误解：

> **这些"专家分工"通常不是人工指定的。** Router 和 Expert 在训练过程中共同学习，模型自己形成 specialization（专业化）。

也就是说：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_31.png)

而不是程序员写死"Expert 1 = 中文、Expert 2 = 数学、Expert 3 = Python"。虽然在一些实验分析中可以观察到某些 Expert 偏好某些模式，但**不能把这种现象简单等同于硬编码的职责分工**。更准确的说法是：每个 Expert 是一个独立参数化的 FFN，训练中可能形成某些倾向。

## 16.7 负载均衡（Load Balancing）

这是 Dense 模型完全不存在、而 MoE 必须面对的问题。

假设 Router 学得不好，把大部分 Token 都送给了少数几个 Expert：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_32.png)

结果 Expert 1 成为瓶颈，而 Expert 4 大量空闲。由于整个系统的速度取决于**最忙的那个 Expert**，其他设备只能干等。所以：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_33.png)

这就是 **Load Balancing**。实际训练中通常会加入一个**负载均衡损失（auxiliary loss）**，鼓励 Router 把 Token 尽量均匀地分给各个 Expert。

## 16.8 Expert Capacity 与 Token Dispatch

实际分布式训练中还会遇到一个工程问题：

> **一个 Expert 一次最多能处理多少 Token？**

这个上限叫 **Expert Capacity**。例如 capacity = 100，但 Router 突然把 150 个 Token 分给它，就会溢出：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_34.png)

因此 MoE 的工程实现还必须考虑 Capacity、Token Dropping、Padding、Dispatch（分发）、Combine（聚合）等一系列机制。这些在 Dense 模型里是完全不存在的。

## 16.9 为什么 MoE 的训练比 Dense 更复杂？

对比一下两者的数据流。Dense 模型很简单——Token 直接进入固定 FFN。而 MoE 多了 Router、动态分发、重新聚合三个环节：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_35.png)

因此 MoE 除了神经网络计算，还多了：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_36.png)

尤其在多 GPU / 多节点环境中，不同 Expert 往往分布在不同 GPU 上：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_37.png)

一个在 GPU 0 上的 Token，可能被路由到 GPU 1 上的 Expert 3，于是需要跨设备搬运数据。当所有 GPU 上的 Token 都在互相往对方的 Expert 搬运时，就产生了：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_38.png)

这是 MoE 最重要的工程难点之一，也是后面讲分布式训练时 Expert Parallelism 的核心。

## 16.10 MoE 真正的优势不是"省参数"

这一点一定要讲清楚。很多资料容易写成"MoE 可以减少参数"，这其实**不准确**。MoE 的核心恰恰是：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_39.png)

对比一个简化例子：

|  | 总参数 | 每 Token 激活参数 |
| --- | --- | --- |
| Dense | 100B | 100B（全部） |
| MoE | 500B | 50B（一部分） |

所以 MoE 真正做的事情是：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_40.png)

这是本章最应该让读者记住的一句话。模型的"脑容量"可以很大，但每个 Token 的"思考成本"不必同比增长。

## 16.11 Total Parameters 与 Active Parameters

理解 MoE，必须把这四个概念分清楚：

| 指标 | 含义 |
| --- | --- |
| Total Parameters | 所有 Expert + Shared 参数（整个模型的规模） |
| Active Parameters | 当前 Token 实际参与计算的参数 |
| FLOPs | 当前 Token 实际发生的计算量 |
| Memory | 整个模型需要存储的参数（和 Total 相关） |

因此：

> **MoE 可以做到 Total Parameters 很大，但 Active Parameters 相对较小。**

这也解释了为什么一个 300B 的 MoE，在"每 Token 计算成本"上的体验，并不等同于一个 300B 的 Dense 模型——因为它每次只激活其中一部分。

需要特别注意的是：**显存仍然要保存所有参数**。一个 500B 的 MoE，这 500B 参数还是要存在显存 / 分布式设备里。所以 MoE 省的是"每 Token 的计算量"，不是"显存"。

## 16.12 Shared Expert 与 Fine-Grained Expert

现代 MoE（尤其是 DeepSeek 系列）在经典 MoE 基础上又做了改进。其中一个重要设计是 **Shared Expert（共享专家）**：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_41.png)

- Shared Expert ：所有 Token 都会经过，负责承载 通用知识 。
- Routed Expert ：由 Router 动态选择，负责 专业化能力 。

这样模型既保留了通用知识，又增加了动态专家能力。另一个改进方向是 **Fine-Grained Expert（细粒度专家）**：把 Expert 切得更小、数量更多，让路由更灵活、专业化更精细。

## 16.13 DeepSeek / Mixtral 类现代 MoE

MoE 并不是一个静止的概念，它经历了一条清晰的演化路线：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_42.png)

以 DeepSeek-V2 为例：它有 **236B 总参数**，但每个 Token 只激活约 **21B**，总专家数达 160、每次只激活 6 个左右（激活比例 ≈ 3.75%）。

这里的重点不是记住某个具体数字，而是理解一个趋势：

> **现代 MoE 已经从"少数几个大 Expert"演化到了更细粒度、更稀疏、更注重通信效率的设计。**

这也自然连接到后续的分布式训练：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_43.png)

当 Expert 分布在不同 GPU 上时，如何高效地把 Token 搬到正确的 Expert，成为比"矩阵乘法算得快不快"更关键的问题。

## 16.14 MoE 与 Dense 的最终对比

|  | Dense | MoE |
| --- | --- | --- |
| FFN | 一个 | 多个 Expert |
| 总参数 | 较少 | 可以非常大 |
| 每 Token 激活 | 全部 | Top-K |
| 参数 / 计算关系 | 强绑定 | ** 解耦 ** |
| Routing | 无 | 有 |
| Load Balance | 无需考虑 | 关键问题 |
| GPU 通信 | 相对简单 | ** All-to-All 很重要 ** |
| 工程复杂度 | 较低 | 高 |

## 16.15 Expert 的维度到底是多少？

前面反复说"Expert = FFN"，但一个 Expert 具体的输入维度、内部维度是多少？这决定了 MoE 的参数量到底怎么算。

### 16.15.1 Expert 就是一层 FFN

假设 Transformer 的 hidden size 是

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_44.png)

，那么每个 Token 进入 MoE 层时

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_45.png)

。一个 Expert 通常做的是"先升维、再降维"：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_46.png)

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_47.png)

所以：Expert 的输入维度 =

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_48.png)

，输出维度 = ，中间扩展维度 =

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_49.png)

（通常比  大很多）。

### 16.15.2 为什么可以理解成"多个 FFN"

普通 Dense Transformer 里 Token 经过一个 FFN；MoE 里 Router 从 N 个 FFN 中选出少数几个。每个 Expert 都有自己独立的参数

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_50.png)

：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_51.png)

所以如果有 64 个 Expert，就有 64 套独立的 FFN 参数。这正是为什么 MoE 的**总参数量非常大**。

### 16.15.3 一个容易误解的地方

不要把  理解成"Expert 1 = 4096 维、Expert 2 = 4096 维"就完了。更准确的描述是：一个 Expert 的核心矩阵是

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_52.png)

也就是"输入 4096 → 中间 11008 → 输出 4096"。

### 16.15.4 现代 LLM 的 SwiGLU Expert

现代 LLM 很多 FFN 已经不是

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_53.png)

，而是 SwiGLU：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_54.png)

所以一个 Expert 实际上有三个矩阵：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_55.png)

因此每个 SwiGLU Expert 的参数量大约是

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_56.png)

。这也是为什么 **MoE 一旦有很多 Expert，总参数量增长非常快**。

### 16.15.5 Router 的维度

假设 hidden size = 4096、Expert 数量 = 64。Router 要从  产生 64 个专家分数：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_57.png)

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_58.png)

### 16.15.6 输出维度必须保持一致

这一点非常重要。输入 ，Router 选出 Expert 3 和 Expert 17，分别计算

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_59.png)

、

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_60.png)

，它们都输出

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_61.png)

，最后加权求和：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_62.png)

所以从 Transformer 主干来看，**MoE 层仍然是输入 4096 维、输出 4096 维**。这就是为什么它能够直接替换原来的 Dense FFN，而不改变 Attention 的输入输出维度。

### 16.15.7 记住这个维度关系

对于一个现代 MoE Transformer Block，可以记住这条完整的维度链路：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_63.png)

从外面看，整个 MoE 层仍然是

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_64.png)

，只是中间把原来**一个 FFN**变成了**很多个 FFN，并且每个 Token 只走其中少数几个**。

## 16.16 三个常见疑问：计算量、反向传播与数据

学到这里，很多人会自然产生三个疑问。把它们讲清楚，才算真正理解 MoE。

### 16.16.1 Top-2 会不会让 FFN 计算量翻倍？

**如果每个 Expert 和原来的 Dense FFN 一样大，那么确实会翻倍。** 原来一个 Token 只算一次 FFN，现在算两个，就是

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_65.png)

。

但真实 MoE 的关键就在于：**Expert 往往不会让每个都和原来的 Dense FFN 一样大。** 工程设计时会重新调整  和 Expert 数量，让每 Token 的 **Active FLOPs** 保持在合理范围。

举个直观例子。Dense 是一个

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_66.png)

的 FFN，计算量记为

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_67.png)

。如果设计一个 8 Expert、Top-2 的 MoE，把每个 Expert 缩小到

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_68.png)

：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_69.png)

于是每 Token 的计算量可以保持在差不多的水平，但 Dense 只有 1 个 FFN，MoE 却有 8 个不同的 FFN—— **参数容量增加了，但单 Token 激活计算没有同比增加**。

### 16.16.2 每个 Token 只走部分 Expert，Backward 会不会更低效？

**从算法层面看，MoE 的梯度反而是稀疏的。** 一个 Token 如果只选了 Expert 3 和 Expert 7，那么它的梯度主要流向这两个 Expert，其余 Expert 不会因为这个 Token 得到 FFN 梯度：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_70.png)

**但"算法稀疏"不等于"工程高效"。** GPU 最喜欢规则的大矩阵乘法，而 MoE 会把一个 Batch 里的 Token 动态分散到不同 Expert（Expert 1 拿到 37 个、Expert 2 拿到 5 个、Expert 4 拿到 0 个……），这带来两个麻烦：

- 负载不均衡 （见 16.6）：最忙的 Expert 成为瓶颈。
- All-to-All 通信 （见 16.8）：Token 要在 GPU 之间重新分发。

所以 MoE 的训练时间可能花在 Routing + Token Dispatch + All-to-All + Load Balancing + Expert Computation + Combine 上。这引出一个反直觉但非常重要的结论：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_71.png)

这和上一章 FlashAttention 的思想一脉相承：**理论计算量不是唯一决定性能的因素，内存和通信也可能成为瓶颈。**

### 16.16.3 MoE 是不是需要更多训练数据？

答案是：**不一定"必须"，但通常非常有利。** 关键在于理解——MoE 增加的是**模型容量**。

假设一个 500B 总参数、50B 激活的 MoE。既然有了 500B 的参数容量，就需要足够多、足够丰富的数据来把这些参数训练充分。尤其是 64 个 Expert 之间要形成不同的 specialization，如果数据太少，很多 Expert 就"没见过足够的 Token"，容量发挥不出来：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_72.png)

但这不是 MoE 独有的规律—— **Dense 模型扩大到 500B，同样需要大量数据**。所以更准确的说法是：

> **不是"因为用了 MoE 所以必须多训练数据"，而是"MoE 允许在相近的激活计算预算下增加总参数容量，而更大的容量通常需要足够的数据和训练计算才能发挥作用"。**

### 16.16.4 MoE 不是"免费增加参数"

你可能会想："既然只激活 10%，那我把参数做大 10 倍不就赚了？"没有这么简单，因为代价被转移了，而不是消失：

- 显存 ：所有 Expert（比如 500B）都要存在设备里。
- 通信 ：Expert 越多，Routing → Dispatch → All-to-All 越复杂。
- 训练复杂度 ：还要处理 Load Balancing、Capacity、Token Overflow、Expert Parallelism。

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_73.png)

也就是说：**稀疏计算 ≠ 一定高效**。

## 16.17 本章总结

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_74.png)

用两句话真正记住 MoE：

> **MoE 的核心不是让每个 Token 少算几个 FFN，而是让模型的"总参数容量"和"每 Token 的激活计算量"解耦：模型可以拥有更多参数，但每个 Token 只激活其中少量 Expert。**

> **MoE 的代价也不是凭空消失的——它把部分计算压力转化成了动态路由、Token Dispatch、负载均衡和 GPU 间通信压力。**

再浓缩成一个公式：

![](附件资源/Transformer与大语言模型：第16章%20MoE：混合专家架构/img_75.png)

## 本章思考题

- 为什么说 MoE 是"参数规模和计算规模的解耦"？请用 Total / Active Parameters 解释。
- 如果 8 个 Expert、Top-2，每个 Expert 都和原 Dense FFN 一样大，每 Token 计算量会怎样？工程上通常怎么解决？
- MoE 的梯度在算法层面是稀疏的，为什么训练在工程上反而更复杂？
- 为什么 MoE 特别需要负载均衡？不做负载均衡会发生什么？
- Shared Expert 和 Routed Expert 各自承担什么角色？
- 为什么说"MoE 不是免费增加参数"？它把代价转移到了哪里？

## 下一章预告

下一章我们进入 **第五篇：Embedding**。

我们将看到：

- Embedding Model 和 LLM 有什么本质区别？
- BGE、E5、GTE 是如何训练的？
- 为什么 Embedding Model 通常是 Encoder-Only？

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484720&idx=1&sn=b729f51c13ea2e82333cfb65064b0af8&chksm=fa59b142cd2e385482db8f29f4d6f456ef6388944cd878165ffea5f5859a9b091d08f6c43d0d
