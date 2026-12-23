---
source_url: "https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484108&idx=1&sn=004743926a3cf1d690220e118725492d&chksm=fa59b6becd2e3fa8add18f12730f56a21ab07c4d7b489807d5f36e924ce4daff1daaeaab00d5"
title: "Transformer 与大语言模型：第4章 Transformer Block"
account: "怒江小屋"
published_at: "2026-09-19 08:57:58"
saved_at: "2026-12-13 13:03:53"
sync_id: "art_69c361f21b0a4de78ad4044835e678df"
parse_status: "ok"
---

# Transformer 与大语言模型：第4章 Transformer Block

# 第4章 Transformer Block

> **本章目标：**
> 理解一个完整的 Transformer Block 的结构，以及 Tensor 的 Shape 是如何在其中变化的。

## 本章目录

- 4.1 一个 Block 的全貌
- 4.2 Block 的四个组件
- 4.3 为什么这样排列？
- 4.4 Pre-Norm vs Post-Norm
- 4.5 Tensor Shape 的完整流程（Pre-Norm）
- 4.6 TensorFlow 实现
- 4.7 多个 Block 堆叠
- 4.8 一层 Block 有多少参数？
- 4.9 Hidden State——Block 中真正流动的数据
- 本章总结
- 本章思考题
- 下一章预告

## 4.1 一个 Block 的全貌

Transformer 是由多个相同的 Block 堆叠而成的。

原始论文（2017）使用的是 **Post-Norm** 结构，每个 Block 的结构如下：

![](附件资源/Transformer%20与大语言模型：第4章%20Transformer%20Block/img_1.png)

> ⚠️ **注意**：上图是原始论文的 Post-Norm 结构。现代 LLM（GPT-2、Llama、Qwen）使用 Pre-Norm 结构，区别见 4.4 节。

注意：**输入和输出的 Shape 完全相同**。

这是 Transformer 能堆叠多层的关键。

## 4.2 Block 的四个组件

| 组件 | 作用 | 章节 |
| --- | --- | --- |
| Multi-Head Self-Attention | 让每个 Token 和所有 Token 交互 | 第6、7章 |
| Residual（残差连接） | 防止梯度消失，保留原始信息 | 第10章 |
| LayerNorm | 稳定训练，加速收敛 | 第9章 |
| Feed Forward Network | 对每个 Token 做非线性变换 | 第8章 |

## 4.3 为什么这样排列？

Block 的排列顺序是：

```sql
Attention → Add & Norm → FFN → Add & Norm
```

这个顺序不是随意的：

- Attention 先 ：让 Token 先收集全局信息
- Add & Norm ：稳定 Attention 的输出，防止梯度爆炸
- FFN 后 ：对每个 Token 的表示做进一步变换（引入非线性）
- Add & Norm ：再次稳定

### 4.3.1 为什么要两次 Residual + 两次 LayerNorm？

很多人看到 Block 结构会疑惑：为什么不是只在最后做一次 Residual + LayerNorm？

答案在于：**一个 Block 做了两件本质不同的事情，每件事完成后都需要独立"提交"结果。**

| 阶段 | 做什么 | 类比 | 为什么需要独立的 Add & Norm |
| --- | --- | --- | --- |
| ** Attention ** | 收集其他Token的信息 | 开会听取意见 | 意见可能有错，不能直接覆盖旧认知 |
| ** FFN ** | 对已有信息独立加工 | 回家自己思考 | 推理可能跑偏，不能直接覆盖会议结论 |

**每个阶段的 Residual 含义**：

- 第一次 Residual（Attention后）：  `旧认知 + 从别人那里收集的新信息`
- 第二次 Residual（FFN后）：  `收集后的认知 + 自己深入思考的结果`

如果只在 Block 最后做一次 Residual：

```
❌  H_new = H_old + Attention(H_old) + FFN(...)
```

那就意味着 FFN 的输入是 Attention 的"裸输出"（未经稳定化），数值可能不稳定，且 Attention 的错误会直接传给 FFN。

两次独立的 Add & Norm 确保：

- FFN 收到的是 已经稳定化 的中间结果
- 每个阶段的错误都被 Residual “缓冲”——即使那个阶段失败了，原始信息也不会丢失

## 4.4 Pre-Norm vs Post-Norm

原始论文使用 **Post-Norm**（LayerNorm 在残差相加**之后**）：

```css
Post-Norm:  x → Attention(x) → x + Attention(x) → LayerNorm → ...
```

现代 LLM（GPT-2、Qwen、Llama）使用 **Pre-Norm**（LayerNorm 在子层**之前**）：

```css
Pre-Norm:   x → LayerNorm(x) → Attention(LayerNorm(x)) → x + Attention(LayerNorm(x)) → ...
```

![](附件资源/Transformer%20与大语言模型：第4章%20Transformer%20Block/img_2.png)

关键区别：

- Post-Norm ：残差加完之后再归一化。梯度必须"穿过" LayerNorm 才能走捷径。
- Pre-Norm ：残差连接是"干净的"  `x + F(LayerNorm(x))`  ，梯度可以无阻碍地直接回传。

| 方案 | 优点 | 缺点 | 使用模型 |
| --- | --- | --- | --- |
| Post-Norm | 原始论文，理论表达能力更优 | 训练不稳定，必须用 warmup | BERT, 原始 Transformer |
| Pre-Norm | 训练稳定，不需要精细的 warmup | 理论上表达能力略弱 | GPT-2, Llama, Qwen |

> 📌 **本书约定**：4.1 节展示的是原始论文的 Post-Norm 结构（理解历史）。4.5 节及后续实战代码统一使用 Pre-Norm（对接现代实践）。

> 💡 **Pre-Norm 的一个细节**：由于 Pre-Norm 把 LayerNorm 放在子层之前，最后一个 Block 的输出是未经 Norm 的残差。因此现代 LLM（GPT-2、Llama、Qwen）在所有 Block 结束后、送入 Linear Projection 之前，会额外加一个  `LayerNorm` （代码中通常叫  `model.norm`  或  `ln_f` ）。这确保最终 Hidden State 的数值范围稳定。

## 4.5 Tensor Shape 的完整流程（Pre-Norm）

以  `batch=2, seq_len=5, d_model=512`  为例，这是**现代 LLM 使用的 Pre-Norm 结构**：

![](附件资源/Transformer%20与大语言模型：第4章%20Transformer%20Block/img_3.png)

关键点：**整个 Block 的输入输出 Shape 都是  `[batch, seq, d_model]` **。

## 4.6 TensorFlow 实现

```python
import tensorflow as tf
class TransformerBlock(tf.keras.layers.Layer):
    def __init__(self, d_model, num_heads, dff, dropout_rate=0.1):
        super().__init__()
        self.attention = tf.keras.layers.MultiHeadAttention(
            num_heads=num_heads, key_dim=d_model // num_heads
        )
        self.ffn = tf.keras.Sequential([
            tf.keras.layers.Dense(dff, activation='relu'),
            tf.keras.layers.Dense(d_model)
        ])
        self.norm1 = tf.keras.layers.LayerNormalization(epsilon=1e-6)
        self.norm2 = tf.keras.layers.LayerNormalization(epsilon=1e-6)
        self.dropout1 = tf.keras.layers.Dropout(dropout_rate)
        self.dropout2 = tf.keras.layers.Dropout(dropout_rate)
    def call(self, x, training=False, mask=None):
        # Pre-Norm + Self-Attention + 残差
        attn_output = self.attention(
            self.norm1(x), self.norm1(x), attention_mask=mask
        )
        attn_output = self.dropout1(attn_output, training=training)
        x = x + attn_output  # 残差
        # Pre-Norm + FFN + 残差
        ffn_output = self.ffn(self.norm2(x))
        ffn_output = self.dropout2(ffn_output, training=training)
        x = x + ffn_output  # 残差
        return x
# 测试
block = TransformerBlock(d_model=512, num_heads=8, dff=2048)
x = tf.random.normal([2, 5, 512])
output = block(x)
print(output.shape)  # (2, 5, 512)
```

## 4.7 多个 Block 堆叠

```python
class TransformerEncoder(tf.keras.layers.Layer):
    def __init__(self, num_layers, d_model, num_heads, dff):
        super().__init__()
        self.blocks = [
            TransformerBlock(d_model, num_heads, dff)
            for _ in range(num_layers)
        ]
    def call(self, x, training=False):
        for block in self.blocks:
            x = block(x, training=training)
        return x
encoder = TransformerEncoder(num_layers=6, d_model=512, num_heads=8, dff=2048)
x = tf.random.normal([2, 5, 512])
output = encoder(x)
print(output.shape)  # (2, 5, 512)
```

### 4.7.1 每层的参数是独立的

注意上面的代码： `for _ in range(num_layers)`  创建了 6 个**独立的** Block。

这意味着：

```nginx
Layer 1：Wq₁, Wk₁, Wv₁, FFN₁  ← 一套独立参数
Layer 2：Wq₂, Wk₂, Wv₂, FFN₂  ← 另一套独立参数
Layer 3：Wq₃, Wk₃, Wv₃, FFN₃  ← 又一套独立参数
...
```

每一层的

![](附件资源/Transformer%20与大语言模型：第4章%20Transformer%20Block/img_4.png)

、

![](附件资源/Transformer%20与大语言模型：第4章%20Transformer%20Block/img_5.png)

、

![](附件资源/Transformer%20与大语言模型：第4章%20Transformer%20Block/img_6.png)

和 FFN **都是独立训练的**，互不共享。

这解释了为什么**不同层会学到不同层次的特征**：

| 层次 | 学到的内容 | 类比 |
| --- | --- | --- |
| 浅层（Layer 1-3） | 词法、局部搭配 | 认识每个字 |
| 中层（Layer 4-8） | 语法、语义关系 | 理解句子结构 |
| 深层（Layer 9-12） | 抽象语义、推理 | 理解言外之意 |

如果所有层共享同一套 、、，那每一层做的事情都一样——相当于同一层重复 6 次，表达能力大幅下降。

> 💡 这也是为什么 Transformer 越大（层数越多）越强：更多独立的层 = 更多层次的理解。GPT-3 有 96 层 = 96 套独立的 Attention + FFN 参数。

## 4.8 一层 Block 有多少参数？

以 d_model=512, num_heads=8, dff=2048 为例：

| 组件 | 参数 | Shape | 参数量 |
| --- | --- | --- | --- |
| Multi-Head Attention W_Q | 8个头拼成一个 | [512, 512] | 262,144 |
| Multi-Head Attention W_K | 同上 | [512, 512] | 262,144 |
| Multi-Head Attention W_V | 同上 | [512, 512] | 262,144 |
| Output Projection W_O |  | [512, 512] | 262,144 |
| ** Attention 小计 ** |  |  | ** 1,048,576 ≈ 105万 ** |
| LayerNorm 1 (γ, β) |  | [512] + [512] | 1,024 |
| FFN W_1 |  | [512, 2048] | 1,048,576 |
| FFN W_2 |  | [2048, 512] | 1,048,576 |
| ** FFN 小计 ** |  |  | ** 2,097,152 ≈ 210万 ** |
| LayerNorm 2 (γ, β) |  | [512] + [512] | 1,024 |
| ** 一层 Block 总计 ** |  |  | ** ≈ 315万 ** |

### 整个 Transformer 的参数公式

![](附件资源/Transformer%20与大语言模型：第4章%20Transformer%20Block/img_7.png)

以 BERT-Base（vocab=30000, d_model=768, 12层）为例：

```makefile
Embedding:     30000 × 768 ≈ 23M
12层Block:     12 × ~7M    ≈ 85M
LM Head:       768 × 30000 ≈ 23M（通常与Embedding共享，不额外计算）
──────────────────────────
总计 ≈ 110M
```

> 💡 **记忆要点**：
> - FFN 的参数量约是 Attention 的 2倍 （因为 dff = 4 × d_model）
> - 一层 Block 中，FFN 占 2/3 参数，Attention 占 1/3
> - LayerNorm 参数极少，可忽略

### Encoder-Only vs Decoder-Only 参数区别

| 架构 | 一层包含 | 参数量对比 |
| --- | --- | --- |
| Encoder Layer（BERT） | Self-Attention + FFN | 基准 |
| 原始 Decoder Layer（T5） | Self-Attention + ** Cross-Attention ** + FFN | 多了一套 Attention（约+33%） |
| GPT/Qwen/Llama Decoder Layer | Masked Self-Attention + FFN（ ** 无Cross-Attention ** ） | 和 Encoder 一样 |

> 📌 现代 GPT/Qwen/Llama 的 Decoder Layer 参数量和 Encoder Layer **基本相同**——因为它删掉了 Cross-Attention。它和 Encoder 的唯一区别是 Attention 时有 Causal Mask。

## 4.9 Hidden State——Block 中真正流动的数据

学完了Block的所有组件后，我们需要回答一个更本质的问题：

> **Transformer 里面，到底是什么东西在一层一层地流动？**

答案不是 Q、K、V，不是 Attention Matrix，甚至不是 Embedding——而是 **Hidden State（隐藏状态）**。

### 4.9.1 Embedding 只存在于第一层

```powershell
Token IDs
   │
Embedding Layer（只执行一次）
   │
   ▼
 H₀  ← 这就是初始 Hidden State
   │
Block 1
   │
   ▼
 H₁  ← 第1层处理后的 Hidden State
   │
Block 2
   │
   ▼
 H₂
   │
 ...
   │
   ▼
 H₁₂ ← 最终 Hidden State（送去预测/分类）
```

从 Block 1 开始，**再也没有 Embedding 了**。每一层的输入都是上一层输出的 Hidden State。

### 4.9.2 Q/K/V 是临时变量，Hidden State 才是持久数据

```css
每一层的生命周期：
H_i  ──→ 计算 Q, K, V（临时）
            │
            ▼
         Attention（临时）
            │
            ▼
      + Residual + Norm
            │
            ▼
         FFN（临时）
            │
            ▼
      + Residual + Norm
            │
            ▼
H_{i+1}  ──→ 传递给下一层
```

| 数据 | 生命周期 | 角色 |
| --- | --- | --- |
| ** Hidden State ** | 从第0层一直传到最后一层 | 正式文档（持续更新） |
| Q, K, V | 本层计算完就丢弃 | 草稿纸（用完即扔） |
| Attention Matrix | 本层计算完就丢弃 | 中间结果 |
| Context Vector | 本层计算完就丢弃 | 中间结果 |

**精确定义**：Hidden State 在一个 Block 内部经过两次"更新提交"——Attention 后一次、FFN 后一次——但只有 Block 完整结束后的输出才算作正式的

![](附件资源/Transformer%20与大语言模型：第4章%20Transformer%20Block/img_8.png)

：

```css
H_i（Block输入）
  │
  ├─ Attention → Add → Norm → 中间状态（Intermediate）
  │                              ↓
  └─────────────────── FFN → Add → Norm → H_{i+1}（Block输出）
```

中间状态（Attention+Norm后、FFN之前）不算独立的一层 Hidden State——它只是 Block 内部正在加工中的数据。

> 💡 **这也解释了为什么每层的 W_Q/W_K/W_V 必须独立**（4.7.1节）：因为每层接收的 Hidden State 已经不同了——它已经被上一层加工过，携带了更丰富的语义。基于不同的输入，当然需要不同的投影参数来提取有效的 Q/K/V。

### 4.9.3 重新理解 Transformer：Hidden State 演化系统

如果只用一句话定义 Transformer：

> **Transformer 是一个不断迭代 Hidden State 的系统。**

| 组件 | 对 Hidden State 做了什么 |
| --- | --- |
| Embedding | 创建初始 H₀ |
| Attention | 让 H 吸收其他 Token 的信息（全局交互） |
| FFN | 让 H 进行内部加工和抽象（独立思考） |
| Residual | 保留旧 H，叠加新信息（增量更新） |
| LayerNorm | 稳定 H 的数值范围（便于下一层处理） |

```powershell
H₀ ──Attention──→ 吸收上下文 ──FFN──→ 独立思考 ──→ H₁
H₁ ──Attention──→ 更深理解   ──FFN──→ 更深抽象 ──→ H₂
...
H₁₁──Attention──→ 最终理解   ──FFN──→ 最终抽象 ──→ H₁₂
```

每一层的 Hidden State 都比上一层更接近模型对这句话真正的理解。

> 📌 后面第11章会展示：不同层的 Hidden State 确实编码了不同层次的特征（浅层=词法，中层=语义，深层=推理）。第14章会讲 Hidden State 还编码了当前语言、角色、任务等信息。

### 4.9.4 另一种视角：Transformer 在语义空间中移动点

如果把每个 Token 的 Hidden State 想象成高维空间中的一个"点"，那么整个 Transformer 可以理解为：

> **不断把每个 Token 的"语义坐标"移动到越来越准确的位置。**

```nginx
bank 的 Embedding → 初始坐标（模糊：可能是银行也可能是河岸）
  │
  经过多层 Transformer Block
  │
bank 的最终 Hidden State → 最终坐标（精确：金融银行区域）
```

从这个视角看，Block中的四个组件就是**四种不同的移动方式**：

| 组件 | 移动方式 | 类比 |
| --- | --- | --- |
| ** Attention ** | 参考其他Token的位置，决定自己应该往哪个方向移动 | 问路：附近的人告诉我怎么走 |
| ** FFN ** | 根据自身当前位置，做一次内部判断和调整 | 看地图：结合自己的目标再调整方向 |
| ** Residual ** | 不要一步跳太远，在旧位置基础上平滑移动 | 小步走：每次只移动一小段 |
| ** LayerNorm ** | 保持所有维度的数值在合理范围 | 校准：防止某个方向走得过远 |

这个视角解释了为什么：

- 同一个词在不同上下文中有不同含义 ：同一个初始坐标，因为周围Token不同（Attention方向不同），最终移动到了不同区域
- 最后 Linear Projection 能预测下一个词 ：最终坐标和词表中哪个 Token 的 Embedding 最近，就输出哪个
- 维度没有固定含义 （不是"第1维=语法，第2维=颜色"）：是训练自然形成的连续空间，没有人工设计的对应关系

## 本章总结

一个 Transformer Block = 4 个组件：

![](附件资源/Transformer%20与大语言模型：第4章%20Transformer%20Block/img_9.png)

### 每个模块的角色区分

| 模块 | 做什么 | Token之间会交换信息吗？ | 数学操作类型 |
| --- | --- | --- | --- |
| Multi-Head Attention | 根据相关性从其他Token拉取信息 | ✅ 会 | 矩阵乘法（QK^T, ×V） |
| Residual Add | 保留原始表示，叠加新信息 | ❌ | 逐元素加法 |
| LayerNorm | 稳定数值分布，便于训练 | ❌ | 归一化（减均值除标准差） |
| Feed Forward | 对每个Token独立做非线性变换 | ❌ | 矩阵乘法 + 激活函数 |

> 💡 **记忆要诀**：一个 Block 中，只有 Attention 涉及 Token 之间的信息交换。其他三个模块（Residual、LayerNorm、FFN）都是对每个 Token **独立**操作的。

### Transformer 中三种数学操作的角色

| 操作 | 在 Transformer 中的作用 | 例子 |
| --- | --- | --- |
| ** 矩阵乘法 ** | 按可学习的规则重新组合、提取特征 | Q=XW_Q, Attention×V, FFN |
| ** 逐元素加法 ** | 保留旧信息，叠加新信息（增量修改） | x + Attention(x), x + FFN(x) |
| ** 归一化 ** | 调整数值分布到稳定范围 | LayerNorm |

**最重要的一点：Block 的输入输出 Shape 相同，所以可以任意堆叠。**

## 本章思考题

- 为什么 Block 的输入输出 Shape 必须相同？
- Pre-Norm 和 Post-Norm 在训练稳定性上有什么区别？
- 如果去掉残差连接，会发生什么？
- 为什么说 Q/K/V 是"临时变量"而 Hidden State 是"持久数据"？如果把上一层的 Q/K/V 直接传给下一层使用（不重新计算），会有什么问题？
- FFN 内部为什么要先扩展维度再压缩？

## 下一章预告

下一章我们讲 **Attention 的思想**。

不用公式，只讲：

- 为什么会想到 Attention？
- Attention 解决了什么问题？
- 为什么叫 Query、Key、Value？

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzUyOTk2NjM2NQ%3D%3D&mid=2247484108&idx=1&sn=004743926a3cf1d690220e118725492d&chksm=fa59b6becd2e3fa8add18f12730f56a21ab07c4d7b489807d5f36e924ce4daff1daaeaab00d5
