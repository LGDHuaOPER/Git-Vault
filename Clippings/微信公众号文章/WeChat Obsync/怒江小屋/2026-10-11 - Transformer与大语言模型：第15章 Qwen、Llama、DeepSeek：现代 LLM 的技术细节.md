---
source_url: "https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484627&idx=1&sn=92b695e37038ce8e371847fb502f40d5&chksm=fa59b0a1cd2e39b7320e71698bab20110823caf19d0333dd9ec0510049451a032beca521e5d8"
title: "Transformer与大语言模型：第15章 Qwen、Llama、DeepSeek：现代 LLM 的技术细节"
account: "怒江小屋"
published_at: "2026-10-11 16:26:00"
saved_at: "2026-12-13 13:12:42"
sync_id: "art_7f5f44f2b8774684a9ae8f5a666c50c9"
parse_status: "ok"
---

# Transformer与大语言模型：第15章 Qwen、Llama、DeepSeek：现代 LLM 的技术细节

# 第15章 Qwen、Llama、DeepSeek：现代 LLM 的技术细节

> **本章目标：**
> 理解现代 LLM 相比原始 Transformer 做了哪些改进，包括 RoPE、RMSNorm、GQA、KV Cache、FlashAttention 和 MoE。

## 本章目录

- 15.1 现代 LLM 的架构演进
- 15.2 RoPE（Rotary Position Embedding）
- 15.3 RMSNorm：更快的归一化
- 15.4 GQA（Grouped Query Attention）
- 15.5 KV Cache
- 15.6 FlashAttention
- 15.7 MoE（Mixture of Experts）
- 15.8 现代 LLM 架构对比
- 15.9 长上下文技术
- 本章总结
- 本章思考题
- 下一章预告

## 15.1 现代 LLM 的架构演进

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_1.png)

## 15.2 RoPE（Rotary Position Embedding）

### 15.2.1 为什么需要 RoPE？

原始 Transformer 的绝对位置编码有一个问题：

> **训练时最长 512 Token，推理时遇到更长的序列就不行了。**

RoPE 的核心思想：

> **把位置信息编码到 Q 和 K 的旋转中，使得 Attention Score 只依赖相对位置。**

### 15.2.2 RoPE 的数学原理

对于位置

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_2.png)

的 Query 向量

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_3.png)

，RoPE 将其旋转：

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_4.png)

其中旋转矩阵

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_5.png)

对每对维度

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_6.png)

旋转角度

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_7.png)

：

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_8.png)

两个位置  和

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_9.png)

的 Attention Score：

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_10.png)

只依赖相对位置

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_11.png)

！

### 15.2.3 RoPE 的直觉：时钟类比

RoPE 的数学看起来复杂，但直觉很简单：

**把高维向量想象成一堆时钟**：

- 把 512 维向量分成 256 对，每对维度 形成一个 2D 平面
- 每个 2D 平面就是一个"时钟表盘"
- 位置 的 Token，在第 ![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_12.png) 个"时钟"上旋转角度 ![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_13.png)

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_14.png)

- 底层维度的时钟转得快 （高频）：捕捉局部位置差异（“相邻"还是"隔一个”）
- 高层维度的时钟转得慢 （低频）：捕捉全局位置关系（“在段落开头"还是"在段落结尾”）

就像看一个真实的时钟：看秒针、分针、时针的组合角度，就能唯一确定时间。同理，看 256 个"时钟"的旋转角度，就能唯一确定位置。

**关键性质**：两个向量旋转后的内积，只取决于它们**旋转角度的差**（即相对位置），不取决于各自的绝对角度（绝对位置）。这就是 RoPE 天然支持相对位置编码的几何原因。

### 15.2.4 RoPE 的优势

| 特性 | 绝对位置编码 | RoPE |
| --- | --- | --- |
| 外推能力 | 差 | 好（配合 YaRN 等） |
| 相对位置感知 | 间接 | 直接 |
| 长序列支持 | 有限 | 强 |
| 计算开销 | 低 | 低 |

## 15.3 RMSNorm：更快的归一化

### 15.3.1 从 LayerNorm 到 RMSNorm

第9章中我们详细推导了 LayerNorm 的数学原理。原始 Transformer 和 GPT-2 使用的都是标准 LayerNorm：

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_15.png)

它需要两步统计量计算：先算均值

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_16.png)

，再算方差

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_17.png)

。

**Llama、Qwen、DeepSeek 统一换成了 RMSNorm**（**R**oot **M**ean **S**quare Normalization，均方根归一化），直接去掉了均值中心化和偏置项：

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_18.png)

> **RMS（Root Mean Square，均方根）** 是一个统计量：先对所有元素平方（Square），再求平均（Mean），最后开根号（Root）。公式分母
> ![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_19.png)
> 正是
> ![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_20.png)
> 各维度的均方根。RMSNorm 用 RMS 代替 LayerNorm 的标准差来做归一化。

### 15.3.2 为什么现代 LLM 全部切换到 RMSNorm？

| 对比维度 | LayerNorm | RMSNorm |
| --- | --- | --- |
| 统计量计算 | 均值 + 方差（两次 reduce） | 仅 RMS（一次 reduce） |
| 可学习参数 | ![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_21.png) 和 ![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_22.png) | 仅 |
| 计算开销 | 较高 | 约减少 15%~20% |
| 精度影响 | 基线 | 与 LayerNorm 几乎无差异 |

关键洞察来自实验发现：

> **LayerNorm 中"减去均值"这一步对模型精度的贡献微乎其微，但它消耗了接近一半的归一化计算时间。**

在几十层甚至上百层的深层 LLM 中，每一层的两个归一化操作（Attention 前 + FFN 前）乘以层数，累积的计算节省非常可观。

### 15.3.3 Pre-RMSNorm 的位置

现代 LLM 使用 **Pre-Norm** 结构——归一化放在子层（Attention / FFN）**之前**而非之后：

**Post-Norm（原始 Transformer）**：

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_23.png)

**Pre-RMSNorm（Llama / Qwen）**：

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_24.png)

Pre-Norm 的好处：训练更稳定（尤其是深层网络），梯度在残差路径上无需穿过归一化层，直接流通。

### 15.3.4 各模型的归一化方案

| 模型 | 归一化方式 | 位置 |
| --- | --- | --- |
| 原始 Transformer | LayerNorm | Post-Norm |
| GPT-2 | LayerNorm | Pre-Norm |
| Llama 1/2/3 | RMSNorm | Pre-Norm |
| Qwen 1.5/2 | RMSNorm | Pre-Norm |
| DeepSeek-V2 | RMSNorm | Pre-Norm |

> **总结**：自 Llama 1 以后，RMSNorm + Pre-Norm 已成为大模型的事实标准——用更少的计算量获得等价的训练稳定性。

## 15.4 GQA（Grouped Query Attention）

### 15.4.1 问题：KV Cache 太大

推理时，每个 Token 的 K 和 V 都需要缓存（KV Cache），以避免重复计算。

对于 MHA（Multi-Head Attention）：

```apache
KV Cache 大小 = 2 × num_heads × seq_len × d_k × num_layers × batch_size
```

对于 Llama 2 70B（40层，40头，d_k=128）：

```java
每个 Token 的 KV Cache = 2 × 40 × 128 × 40 = 409,600 个 float16
≈ 0.8 MB / Token
```

序列长度 4096 时：KV Cache ≈ 3.2 GB！

> ⚠️ **显存爆炸**：当上下文窗口拉长到 32K-128K Token 时，KV Cache 占用的显存可能**超过模型参数本身**。例如 Llama 2 70B 在 128K 上下文时，KV Cache 可达 100+ GB，而模型参数本身只占约 140GB（FP16）。这就是为什么必须用 GQA 压缩 KV Cache。

### 15.4.2 GQA 的解决方案

GQA 让多个 Query Head 共享同一组 K 和 V：

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_25.png)

| 方案 | Q heads | KV heads | KV Cache | 质量 |
| --- | --- | --- | --- | --- |
| MHA | 32 | 32 | 100% | 最好 |
| GQA | 32 | 8 | 25% | 接近MHA |
| MQA | 32 | 1 | 3% | 略差 |

**GQA 是 MHA 和 MQA 的折中**：MQA 虽然 KV Cache 最小，但所有 Q 头共享一组 KV，在复杂任务上精度可能轻微下滑。GQA 通过分组（如每4个Q头共享一组KV），在几乎不损失精度的前提下将 KV Cache 压缩到 25%，是目前 Llama 2/3、Qwen、Mistral 等主流模型的标准配置。

## 15.5 KV Cache

### 15.5.1 什么是 KV Cache？

自回归生成时，每次生成新 Token 都需要计算所有历史 Token 的 K 和 V。

没有 KV Cache：

```
生成第 n 个 Token 时，需要重新计算前 n-1 个 Token 的 K 和 V
时间复杂度：O(N²)
```

有 KV Cache：

```
缓存前 n-1 个 Token 的 K 和 V
生成第 n 个 Token 时，只需计算新 Token 的 K 和 V
时间复杂度：O(N)
```

### 15.5.2 KV Cache 的工作流程

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_26.png)

### 15.5.3 为什么只缓存 K 和 V，不缓存 Q？

这是理解 KV Cache 的关键。回忆 Attention 的公式：

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_27.png)

自回归生成第 N 个 Token 时：

- Q ：只需要 当前新 Token 的 Query（一个向量），用来"提问"
- K ：需要 所有历史 Token 的 Key，因为新 Token 要和每个历史 Token 计算相关度
- V ：需要 所有历史 Token 的 Value，因为新 Token 要从所有历史中拉取信息

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_28.png)

| 角色 | 每次生成时需要 | 是否缓存 | 原因 |
| --- | --- | --- | --- |
| ** Q ** | 只需当前新 Token 的 | ❌ 不需要 | Q 是"提问"，历史的提问不再需要 |
| ** K ** | 需要所有历史 Token 的 | ✅ 必须缓存 | 新 Token 要和每个历史 Token 计算相关度 |
| ** V ** | 需要所有历史 Token 的 | ✅ 必须缓存 | 新 Token 要从所有历史中拉取信息 |

**生命周期对比**：

- Q 像一次性纸杯：当前 Token 用来"提问"一次，问完就丢弃，后续 Token 有自己的新 Q
- K/V 像保温杯：生成后一直留在 Cache 中，后续所有新 Token 都会反复查询它们

如果不缓存 K/V，每生成一个新 Token 就要对所有历史 Token 重新计算 K 和 V，时间从 O(1)（每 Token）变成 O(N)，总体从 O(N) 变成 O(N²)。

## 15.6 FlashAttention

### 15.6.1 标准 Attention 的内存问题

标准 Attention 需要存储完整的 Attention Matrix：

```nginx
Attention Matrix 大小 = seq_len × seq_len × batch × heads
对于 seq_len=4096, batch=1, heads=32:
= 4096 × 4096 × 1 × 32 × 2 bytes ≈ 1 GB
```

这是 GPU 显存的瓶颈。

### 15.6.2 FlashAttention 的思想

FlashAttention 通过**分块计算（Tiling）**，避免存储完整的 Attention Matrix：

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_29.png)

### 15.6.3 为什么 FlashAttention 更快？不是只省了内存吗？

FlashAttention 和标准 Attention 在数学上完全等价，计算量（FLOPs）甚至略多。那为什么它反而快 2-4 倍？

答案是：**GPU 的瓶颈不是计算，而是内存读写（IO）**。

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_30.png)

标准 Attention 的问题：

- 计算 QK^T → 写回 HBM（巨大的 N×N 矩阵）
- 从 HBM 读取 → 计算 Softmax → 写回 HBM
- 从 HBM 读取 → 乘 V → 写回 HBM

每一步都在 HBM 和计算单元之间搬运数据，IO 成为瓶颈。

FlashAttention 的优化：

- 把 Q、K、V 分成小块，每块能放进 SRAM
- 在 SRAM 中一次性完成"QK^T → Scale → Softmax → ×V"
- 只把最终结果写回 HBM，中间的 N×N 矩阵 从不写入 HBM

| 特性 | 标准 Attention | FlashAttention |
| --- | --- | --- |
| 计算量（FLOPs） | O(N²d) | O(N²d)（相同） |
| HBM 读写量 | O(N² + Nd) | 显著降低（避免物化N×N矩阵） |
| 实际速度 | 基准 | 2-4x 更快 |
| 是否物化 N×N Attention Matrix | ✅ 完整存储 | ❌ 不产生完整矩阵 |
| 数值精度 | 精确 | 精确（数学等价） |

> **一句话**：FlashAttention 不是减少了计算量，而是**避免物化 N×N 的 Attention Matrix 到 HBM**。它利用 Online Softmax 的数学可分解性，在 GPU 片上完成分块计算并直接累积输出，从而显著降低高带宽内存的访问量。

### 15.6.4 FlashAttention 的核心三板斧

| 技术 | 作用 | 解决的问题 |
| --- | --- | --- |
| ** 分块计算（Tiling） ** | 将Q/K/V切成小块，加载到SRAM片上计算 | 避免N×N中间矩阵写回HBM |
| ** 在线Softmax（Online Softmax） ** | 分块迭代计算时"边累加、边更新"归一化系数 | 传统Softmax需要完整N×N矩阵才能算分母 |
| ** 重计算（Recomputation） ** | 反向传播时不存中间激活，在片上重新前向算一次 | 用少量额外计算换取巨大显存节省 |

**核心数学思想**：Softmax 看似需要全局信息（分母

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_31.png)

），但实际上只需维护两个标量（当前最大值  和指数和

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_32.png)

）。新块到来时，旧结果只需乘一个缩放因子

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_33.png)

即可修正。这使得分块计算在数学上**精确等价**于一次性计算——不是近似，而是完全相同的结果。

> 完整的数学推导和数值验证见**实战篇附录A**：从普通Softmax出发，逐步推导合并公式，并用具体数值证明两种计算方式结果完全一致。

### 15.6.5 FlashAttention 版本演进

| 版本 | 年份 | 硬件目标 | 核心突破 |
| --- | --- | --- | --- |
| FlashAttention-1 | 2022 | A100 (Ampere) | IO感知分块，减少HBM读写 |
| FlashAttention-2 | 2023 | Ampere + Ada | 优化工作切分与流水线并行，原生支持GQA/MQA |
| FlashAttention-3 | 2024 | H100 (Hopper) | 异步流水线、FP8低精度加速，性能比v2提升1.5-2x |

## 15.7 MoE（Mixture of Experts）

MoE 是一种稀疏激活的架构：

> **不是所有参数都参与每次计算，而是根据输入动态选择一部分"专家"。**

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_34.png)

它把原来的一个 Dense FFN 换成"多个 FFN + 动态路由"，从而让模型可以拥有巨大的**总参数量**，但每个 Token 只激活其中**少量参数**。DeepSeek-V2 就是典型例子：236B 总参数，每个 Token 只激活约 21B。

MoE 是现代大模型（尤其是 DeepSeek 系列）最核心的架构创新之一，涉及 Router、Top-K Routing、负载均衡、Expert Capacity、All-to-All 通信、Shared Expert 等一系列设计与工程难点。

> 由于 MoE 内容较多且自成体系，本书将其独立成章。完整讲解见 **第 16 章 MoE：混合专家架构**。

## 15.8 现代 LLM 架构对比

| 特性 | 原始 Transformer | BERT | GPT-2 | Llama 2 | Qwen2 |
| --- | --- | --- | --- | --- | --- |
| 架构 | Enc-Dec | Enc | Dec | Dec | Dec |
| 位置编码 | 正弦 | 可学习 | 可学习 | RoPE | RoPE |
| 归一化 | Post-LN | Post-LN | Pre-LN | Pre-RMSNorm | Pre-RMSNorm |
| 激活函数 | ReLU | GELU | GELU | SwiGLU | SwiGLU |
| Attention | MHA | MHA | MHA | GQA | GQA |
| MoE | ❌ | ❌ | ❌ | ❌ | ❌ |

## 15.9 长上下文技术

现代 LLM 支持越来越长的上下文：

| 模型 | 上下文长度 |
| --- | --- |
| GPT-3 | 4K |
| GPT-4 | 128K |
| Llama 3 | 128K |
| Qwen2 | 128K |
| Gemini 1.5 | 1M |

实现长上下文的技术：

- RoPE 外推 ：YaRN、LongRoPE 等
- 滑动窗口 Attention ：Mistral
- 稀疏 Attention ：只计算部分 Token 对

## 本章总结

![](附件资源/Transformer与大语言模型：第15章%20Qwen、Llama、DeepSeek：现代%20LLM%20的技术细节/img_35.png)

## 本章思考题

- 为什么 RoPE 比绝对位置编码更适合长序列？
- GQA 减少了 KV Cache，但会不会影响模型质量？
- FlashAttention 在数学上和标准 Attention 等价吗？为什么？
- MoE 模型的"总参数量"和"激活参数量"有什么区别？哪个更重要？

## 下一章预告

下一章我们深入 **MoE（混合专家架构）**。

我们将看到：

- 为什么要把一个 Dense FFN 换成多个 Expert？
- Router 如何决定"这个 Token 交给哪些专家"？
- 为什么 MoE 需要负载均衡和 All-to-All 通信？
- 为什么说 MoE 的核心是"参数规模和计算规模的解耦"？

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484627&idx=1&sn=92b695e37038ce8e371847fb502f40d5&chksm=fa59b0a1cd2e39b7320e71698bab20110823caf19d0333dd9ec0510049451a032beca521e5d8
