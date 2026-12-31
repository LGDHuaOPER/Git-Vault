---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247483783&idx=1&sn=8453786756febc88aa3d92a53733afe3&chksm=f59cc81bd7bdcfff0d1b6257f03f647927372a8935701c6355d2a18998e75d4c74ecea8c497c"
title: "KV Cache 深度拆解：从显存杀手到 vLLM / SGLang 的内存魔法"
account: "AI学习与进阶"
published_at: "2026-08-27 16:11:38"
saved_at: "2026-12-30 12:43:18"
sync_id: "art_6bdd49087e8e43c3ac51fdf921d36a62"
parse_status: "ok"
---

# KV Cache 深度拆解：从显存杀手到 vLLM / SGLang 的内存魔法

![](附件资源/KV%20Cache%20深度拆解：从显存杀手到%20vLLM%20SGLang%20的内存魔法/img_1.png)

KV Cache（键值缓存）是大模型推理性能的"隐形主角"：它决定了推理速度、决定了显存占用、决定了能支持多长的上下文、多高的并发。vLLM 的 PagedAttention、SGLang 的 RadixAttention，本质都是在跟它"抢内存"。

这篇文章我会从注意力公式一路拆到vLLM / SGLang 的源码实现，再讲到MLA、DeepSeek-V4 这些架构是怎么从根上给 KV Cache 瘦身的。全程配公式、配代码、配数据，尽量一步步讲透。

## 一、KV Cache 是什么：从注意力公式说起

### 1.1 自回归解码的两阶段

大模型生成文本的方式是自回归（Autoregressive）：一次只生成一个 token，然后把它拼进输入，再预测下一个。

以"今天天气"为例：

```css
第 1 步：输入 [今天]        → 预测 ”天气”
第 2 步：输入 [今天, 天气]   → 预测 ”真”
第 3 步：输入 [今天, 天气, 真] → 预测 ”好”
```

每次预测，模型都要算一遍注意力。而注意力是每个新 token 要和之前所有 token 做关联计算的：

![](附件资源/KV%20Cache%20深度拆解：从显存杀手到%20vLLM%20SGLang%20的内存魔法/img_2.png)

问题来了：前一步算过的信息，下一步还要重算一遍。比如第 3 步，注意力要重新计算"真"和"今天""天气"的关系——但这两个 token 的 Key 和 Value，第 1、2 步就已经算过了。

### 1.2 为什么不重算：缓存 K 和 V

观察上面的公式：新 token 的Q（Query）是新的（它在问"我应该关注谁"），但历史 token 的 K（Key）和 V（Value）是固定的——它们不随新 token 变化。

![](附件资源/KV%20Cache%20深度拆解：从显存杀手到%20vLLM%20SGLang%20的内存魔法/img_3.jpg)

于是就有了最朴素也最有效的优化：把历史 token 的 K 和 V 存起来，下次直接用。这就是 KV Cache：

```css
Prefill（预填充）阶段：一次性并行处理所有输入 token
  ├─ 计算每一层的 K、V，存入 KV Cache
  └─ 同时算出第一个输出 token

Decode（解码）阶段：逐 token 生成
  ├─ 只计算当前 token 的 Q、K、V
  ├─ 新 K、V 追加进 Cache
  └─ 用缓存的全部 K、V 算注意力
```

### 1.3 KV Cache 具体缓存了什么

每一层 Transformer 都要存一份 K 和 V。假设模型有 L 层、每层 n_kv_heads 个 KV 头、每个头维度 head_dim，那么对于一个长度为 seq_len 的序列，单个请求的 KV Cache 显存是：

![](附件资源/KV%20Cache%20深度拆解：从显存杀手到%20vLLM%20SGLang%20的内存魔法/img_4.png)

-  `× 2：K 和 V 各一份；`
-  `bytes_per_elem：FP16 是 2 字节，FP8 是 1 字节，INT8 也是 1 字节。`

> 为什么是"单请求"？因为每个请求的 KV Cache 是独立的——张三问的问题和李四问的问题不可能共享（有前缀共享的情况后面讲）。所以并发一高，KV Cache 会按倍数膨胀。

## 二、用 PyTorch 手写一个 KV Cache

光看公式不过瘾，直接上代码。下面是一个最小但完整的带 KV Cache 的注意力实现（含 GQA 的 head 复制逻辑，后面讲 GQA 时会用到）：

```python
import torch
import torch.nn.functional as F

def attention_with_kv_cache(q, k, v, past_k=None, past_v=None):
    ”””
    带 KV Cache 的注意力。
    q:   (batch, n_heads, 1, head_dim)  当前 token 的 Query
    k/v: (batch, n_kv_heads, 1, head_dim) 当前 token 新增的 K/V
    past_k/past_v: 历史缓存的 K/V，形状 (batch, n_kv_heads, past_len, head_dim)
    ”””

# 1. 把当前增量拼接到历史缓存上
    if past_k is not None:
        k = torch.cat([past_k, k], dim=2)

# (b, n_kv_heads, past_len+1, d)
        v = torch.cat([past_v, v], dim=2)

# 2. GQA：把 n_kv_heads 个 KV 头复制成 n_heads 份，匹配 Q 的头数
    n_heads = q.shape[1]
    k = k.repeat_interleave(n_heads // k.shape[1], dim=1)
    v = v.repeat_interleave(n_heads // v.shape[1], dim=1)

# 3. 标准缩放点积注意力
    scores = (q @ k.transpose(-2, -1)) / (q.shape[-1] ** 0.5)
    attn = F.softmax(scores, dim=-1)
    out = attn @ v

# (b, n_heads, 1, head_dim)

    return out, k, v

# 返回更新后的 KV，供下一步继续用
```

再写一个自回归生成循环，对比"有无 KV Cache"的计算量：

```css
def generate_naive(model, x, n_new_tokens):
    ”””朴素版：每次把全部历史重新算一遍（无 KV Cache）”””
    for _ in range(n_new_tokens):
        logits = model(x)

# 对整段历史做完整前向
        new_token = logits[:, -1].argmax(-1)
        x = torch.cat([x, new_token], dim=1)
    return x

def generate_with_cache(model, x, n_new_tokens):
    ”””KV Cache 版：每次只算新增 token 的 Q，K/V 走缓存”””
    past_kv = None
    out = []
    for _ in range(n_new_tokens):
        logits, past_kv = model.step(x, past_kv)

# 增量前向 + 更新缓存
        new_token = logits[:, -1].argmax(-1)
        x = new_token
        out.append(new_token)
    return torch.cat(out)

# 朴素版每步注意力复杂度：O(n²)，n 是历史总长度
# Cache 版每步注意力复杂度：O(n)，只算新 token 与全部历史的点积
```

> 这就是 KV Cache 的本质：用显存换算力。它把解码阶段每步的注意力复杂度从 O(n²) 降到了 O(n)，代价是缓存要占一块显存，而且随序列长度线性增长。这也是为什么长上下文 = 大显存。

## 三、KV Cache 有多大：一张显存账单

用公式算一笔账。以 7B 规模的模型为例（约 40 层，n_kv_heads=32，head_dim=128），跑 FP16：

$$\text{batch}=1,\ \text{seq_len}=2048 \text{KV Cache} = 1 \times 2048 \times 40 \times 32 \times 128 \times 2 \times 2 = 1.34\ \text{GB}$$

注意这只是一个请求、一条会话。如果：

- 上下文拉到 32K：→ 约 21 GB （几乎吃掉一张 A100 的一半）；
- 并发 8 个请求：→ 再 ×8；
- 如果模型是 MHA 且 head 数更多：数字更夸张。

> 实测感受（vLLM 社区常见数据）：在典型部署里，KV Cache 能占到总显存的 50%~80%，模型权重反而只占小头。所以"显存不够"很多时候不是模型放不下，而是 KV Cache 放不下。

## 四、vLLM：PagedAttention 把 KV Cache 变成"虚拟内存"

既然 KV Cache 这么占内存，第一个要解决的问题就是：怎么高效地分配和管理这块内存。

### 4.1 朴素做法的致命伤：碎片化

最早期的做法是预分配连续内存：每个请求按"最大可能长度"（比如 8192）一次性申请一整块连续显存。

问题显而易见：

- 内部碎片 ：实际只生成了 500 token，剩下的 7692 个 token 的位置白占着；
- 无法共享 ：两个请求有相同前缀（系统提示词），但各自存了一份，白白浪费；
- 无法扩容 ：如果长度预估错了，还要整块搬移。

vLLM 团队把这个问题总结为：KV Cache 的分配模式像极了操作系统里的内存碎片问题。于是他们想到——那就像操作系统一样，分页不就行了？

![](https://mmbiz.qpic.cn/sz_mmbiz_png/g021thcAZRL8L8kLhjH173UHR6Zzny6e4iaFTrwD2FWkBWS6biaExhFC0C5G0730uafPq67Ub7TD7wiaG3052xXw6E9njXNgiasYPXgazPFhkibM/640?wx_fmt=png&from=appmsg)

### 4.2 PagedAttention：给 KV Cache 分页

PagedAttention（2023 年，vLLM 论文《Efficient Memory Management for Large Language Model Serving with PagedAttention》）的核心思想：

- 把 KV Cache 切分成 固定大小的块（block） ，每块存 B 个 token 的 KV（vLLM 默认 B=16）；
- 每个请求维护一张 块表（block table） ，记录逻辑块 → 物理块的映射；
- 逻辑上连续，物理上可以不连续。

```css
逻辑视角（请求内连续）：
  [token 0-15] [token 16-31] [token 32-47] [token 48-...]

物理视角（实际存放）：
  块表: 逻辑块0 → 物理块7
        逻辑块1 → 物理块3
        逻辑块2 → 物理块12
```

代码层面的样子：vLLM 的 KV Cache 是一个预分配的显存池，形状大致是：

```makefile
# vLLM 中 KV cache 池的 shape（简化示意）
# (num_blocks, 2, num_kv_heads, block_size, head_dim)
#   └────────┬─────────┘  └┬┘  └┬┘
#      物理块总数          2=K和V
kv_cache_pool = torch.empty(
    num_blocks, 2, num_kv_heads, block_size, head_dim,
    dtype=torch.float16, device=”cuda”
)
```

前向计算时，注意力核根据块表去对应物理块收集 K/V，而不是要求内存连续。这个设计带来的收益：

| 收益 | 说明 |
| --- | --- |
| 内部碎片归零 | 按需分配块，用多少申请多少，上限从"最大长度"变成"池总量" |
| 共享前缀 | 相同前缀的块可以只存一份，多个请求引用同一物理块 |
| 吞吐提升 | 论文数据：吞吐提升 2~4 倍，显存利用率接近最优 |

### 4.3 自动前缀缓存（APC）：连计算都省了

有了分页，vLLM 又往前推了一步：Automatic Prefix Caching（APC，自动前缀缓存）。

思路：对每个 block 计算一个哈希（块内容的指纹）。新请求进来时，如果它的前缀和之前某个请求完全一致（比如同一个系统提示词），直接复用那个物理块，连 Prefill 都省了——不用重新计算这些 token 的 KV。

```python
# 伪代码：APC 的命中判断
def find_common_prefix(request_tokens, prefix_cache):
    hit_blocks = 0
    for i, block_tokens in enumerate(chunk(request_tokens, 16)):
        key = hash(tuple(block_tokens))
        if key in prefix_cache:

# 块指纹命中
            hit_blocks += 1
        else:
            break

# 首次失配，后面不再可能命中
    return hit_blocks

# 前缀块直接复用，跳过 prefill
```

vLLM 0.6+ 默认开启 APC。它和 PagedAttention 是两个层面的优化：PagedAttention 省的是"内存"，APC 省的是"计算 + 内存"。

### 4.4 vLLM 0.22：把 KV Cache 卸载到 CPU 和 SSD

2026 年 6 月发布的 vLLM 0.22 针对 DeepSeek-V4 做了 KV Cache 的"异构卸载"：

- 把 KV Cache 从 GPU 显存 卸载到 CPU 内存 + NVMe SSD ；
- 效果： 首 token 延迟（TTFT）降低 2~22 倍 （取决于 prompt 长度），并发吞吐最高提升 9 倍；
- 一台 8×H100（640GB HBM）的机器，能服务的有效上下文长度 翻倍甚至更多 。

代价是延迟增加（毕竟跨设备访问），但对 Prefill 密集的批处理场景非常划算——这已经是"显存不够，硬盘来凑"的工程化落地。

## 五、SGLang：RadixAttention 用前缀树共享 KV

如果说 vLLM 的答案是"像操作系统一样分页"，那 SGLang 的答案是"像文件系统一样共享"。

### 5.1 先看清问题：KV Cache 里藏着一座"信息金矿"

SGLang 团队发现，真实业务里大量 KV Cache 是重复的：

- 系统提示词 ：所有请求都带同一段 system prompt；
- Few-shot 示例 ：同一个 agent 任务的示例几乎一样；
- 对话历史 ：多轮对话里，第 N 轮的请求包含前 N-1 轮的全部内容；
- 结构化生成 ：JSON schema、工具定义，每个请求都会重复。

这些共享前缀在 vLLM 的 APC 里只能按"完整块"复用，而 SGLang 想做到任意长度的前缀复用。

### 5.2 RadixAttention：把所有历史前缀放进一棵树

![](https://mmbiz.qpic.cn/mmbiz_png/g021thcAZRK5pSW6pmg6mRzCv34G386VQoVchU29oF1SPsNbvSTVrdez2ZTpGuyzWVz160fWjGhyxxdRFyicQTqeIp2tKm8yVOImAGiaCrccg/640?wx_fmt=png&from=appmsg)

RadixAttention 的机制是把所有请求的历史 KV Cache 组织成一棵前缀树（Radix Tree）：

- 树的每条边 = 一段 token 序列的 KV；
- 新请求先到树上 找最长公共前缀（最长匹配） ；
- 命中部分直接复用，只对 新增部分 做 Prefill；
- 新增的部分挂到树上，成为新分支。

```makefile
请求1: [系统提示词][张三的完整问答历史]
请求2: [系统提示词][张三的完整问答历史][新问题]   ← 前缀全部命中，只算”新问题”
请求3: [系统提示词][李四的问答历史]             ← 只命中”系统提示词”这段
```

三个核心操作：

| 操作 | 干什么 | 类比 |
| --- | --- | --- |
| Tree Lookup（找） | 从根节点开始匹配最长公共前缀 | 文件系统里找最长目录路径 |
| Tree Insert（接） | 把新生成的 KV 挂为子树 | 新建文件/目录 |
| Tree Evict（拆） | 空间不够时按 LRU 淘汰，必要时把共享节点拆开 | 缓存淘汰 |

代码层面的示意：

```python
class TreeNode:
    def __init__(self, parent=None):
        self.parent = parent
        self.children = {}

# key: 下一段 token 的哈希 → 子节点
        self.kv_cache = None

# 这一段序列的 KV Cache
        self.last_accessed = 0

# 用于 LRU 淘汰

def match_prefix(root, token_ids):
    ”””从根节点匹配最长公共前缀，返回命中的节点与未匹配的剩余 token”””
    node, matched = root, 0
    while node and matched < len(token_ids):
        child = node.children.get(hash(token_ids[matched]))
        if child is None:
            break
        node = child
        matched += len(child.tokens)
    return node, token_ids[matched:]
```

> 通俗类比：vLLM 的 APC 像"整本借书"（16 页一册，整册相同才能复用），RadixAttention 像"按章节共享"（任意长度的公共内容都能共享，哪怕只有一句）。

### 5.3 LRU 淘汰与缓存感知调度

树会无限膨胀，所以 SGLang 用LRU（最近最少使用）淘汰最久没被访问的分支。更妙的是它的调度器（Scheduler）是"缓存感知"的：

- 同一批请求里， 前缀重合度高的优先排在一起 （cache-aware scheduling），最大化前缀复用；
- 论文和实测数据显示：公共前缀命中率可达 74.1% ，吞吐提升 6.4 倍 ，延迟降低 3.7 倍 ，而缓存管理自身开销仅约 0.3% 。

数据来源说明：以上数字来自 SGLang 论文与社区实测（参考来源 4、5、6）。

### 5.4 前端配合：让"可复用"显式化

SGLang 还提供了一个配套的前端 DSL（结构化生成语言），让开发者显式标记可复用的前缀：

```php
from sglang import function, system, user, assistant, gen

@function
def multi_turn_dialog(history, new_question):
    for i, (u, a) in enumerate(history):
        user(u)

# 历史轮次，前缀可复用
        assistant(a)
    user(new_question)

# 只有这一行会触发新的 prefill
    gen(”answer”)
```

配合 @cache 装饰器，SGLang 能在多次调用间自动复用中间 KV，这在Agent 多轮工具调用场景尤其值钱——每一轮工具返回后，前面的 KV 不用重算。

## 六、vLLM vs SGLang：KV 管理对决

| 维度 | vLLM | SGLang |
| --- | --- | --- |
| 核心思想 | 分页（PagedAttention） | 前缀树（RadixAttention） |
| 内存粒度 | 固定 16 token 块 | 任意长度前缀 |
| 前缀复用 | APC：块级哈希匹配 | 树级最长前缀匹配 |
| 调度策略 | 经典批处理 + 抢占 | 缓存感知调度 |
| 代表作 | GPT-4 用的推理引擎（论文自称） | 多项模型（含 DeepSeek、GLM）官方首选 |
| 适用场景 | 高并发通用推理 | Agent / 多轮 / 结构化生成 |
| 对长上下文 | 0.22 支持 CPU/SSD 异构卸载 | 原生支持，配合前端 DSL |

一句话选型：纯高并发 API 服务，vLLM 成熟稳定；跑 Agent、多轮对话、工具调用密集的业务，SGLang 的前缀复用收益更大。如今两大引擎也都在互相吸收对方的优点。

## 七、架构层的 KV 瘦身：从 MQA 到 DeepSeek-V4

工程层（vLLM/SGLang）优化的是"怎么管内存"，架构层优化的是"KV 本身能不能更小"。这一节讲一条完整的技术演进线。

### 7.1 MQA / GQA：共享 KV 头

标准 MHA（多头注意力）每个头都有独立的 K、V，显存开销 ×n_heads。业界两板斧：

- MQA（Multi-Query Attention） ：所有 Q 头 共享同一组 KV （Noam Shazeer, 2019，《Fast Transformer Decoding》），KV 显存直接除以 head 数；
- GQA（Grouped-Query Attention） ：折中方案，把 Q 头分成若干组， 每组共享一份 KV （Ainslie et al., 2023）。Llama 2/3、Mistral 都用它。

```apache
# GQA 的 head 复制（对应 2.2 节的 repeat_interleave）
# 4 个 Q 头、2 个 KV 头、每组 2 个 Q 头共享 1 个 KV 头
k = k.repeat_interleave(2, dim=1)

# (b, 2, ...) -> (b, 4, ...)
```

GQA 的 KV 显存是 MHA 的1/group_size。这是性价比最高的第一板斧。

### 7.2 MLA：把 KV 压进潜在空间

GQA 治标不治本（KV 仍然随序列线性增长），DeepSeek 团队给出了更激进的答案——MLA（Multi-head Latent Attention，多头潜在注意力），首次出现在 DeepSeek-V2 论文中：

核心思想：K 和 V 不需要直接缓存，只需要缓存它们的低秩投影（潜在向量）。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/g021thcAZRJyO4QZPCbbwseH8o17Iz8QHTXAwwp3gZoO9rtWicd1HPp9O7zibOTc7RFrLosVa4Jn12XUInQqt0icf4WlCRdcdv8R7Dtj8RicsN4/640?wx_fmt=png&from=appmsg)

效果：每个 token 只需缓存潜在向量 c，而不是完整的 K、V 矩阵，KV Cache 比标准 MHA 缩小一个数量级以上（DeepSeek-V2 论文：KV Cache 减少约 93.3%）。MLA 从 V2 延续到 V3、V4，是 DeepSeek 全系的长上下文基石。

> 直观理解：MHA 缓存的是"每个头的完整钥匙柜"，MLA 缓存的是"一份共享的总钥匙清单，用时再配出各头的钥匙"——空间省一个量级。

### 7.3 DeepSeek-V4：压缩稀疏注意力 + 重压缩注意力

DeepSeek-V4（2026 年 4 月）把这条路线推到极致。官方技术报告显示，它的注意力架构是混合式的：

| 组件 | 机制 | KV 压缩效果 |
| --- | --- | --- |
| MLA | 潜在注意力（延续） | 基础压缩 |
| Swapped Attention（C4） | 窗口注意力， 每 4 个 token 压缩成 1 个 | 4:1 |
| Compressed Attention（C128） | 长距离压缩注意力， 每 128 个 token 压缩成 1 个 | 128:1 |

配合CSA（压缩稀疏注意力）和HCA（重压缩注意力），DeepSeek-V4 的 KV Cache 形态已经和传统模型完全不同——不同层的 KV 形状和访问模式都不一样。这也解释了为什么 vLLM 0.22 要大改架构支持"异构键值缓存布局"：传统 PagedAttention 的"统一块"假设在 V4 这里失效了。

智源社区的评价很精辟："从 V2 的 MLA 开始，每一代都在删 KV cache、删激活参数、删注意力计算量。"删到 V4，单 token 的推理成本已经降到肉眼可见的低。

### 7.4 GLM-5.3-Flash 的 IndexPool：又一条新路

就在我们上一篇拆解的 GLM-5.3-Flash 里，智谱给出了一个互补的方案——IndexPool：

- 把 KV Cache 里的 key 按组做 加权池化 ，每 4 个压缩成 1 个代表向量；
- 检索分两级：先在压缩池粗筛，命中组再回原始 key 细算；
- 叠加 MLA 潜空间压缩，最终 KV Cache 降低 4.4 倍 ，1M 上下文一台 8 卡节点可跑。

两条路线的区别值得记一下：DeepSeek 走"压缩存储"（把 KV 变小），智谱走"压缩索引"（把检索变快），vLLM/SGLang 走"内存管理"（把存放变高效）——三者可以叠加。

## 八、总结：一张图记住 KV Cache 优化全景

| 层级 | 手段 | 代表 |
| --- | --- | --- |
| 算法层 | 减少要缓存的 KV | MQA、GQA、MLA、C4/C128 |
| 索引层 | 让检索更快更省 | IndexPool、稀疏检索 |
| 内存层 | 让存放更高效 | PagedAttention（分页） |
| 复用层 | 让重复计算消失 | APC、RadixAttention（前缀共享） |
| 卸载层 | 让显存放不下就外溢 | vLLM CPU/SSD 卸载 |

核心心法：KV Cache 优化 = 减少重复 × 减小体积 × 提高利用率。

- 减少重复 ：相同前缀只算一次（RadixAttention、APC）；
- 减小体积 ：MQA/GQA/MLA 从架构上瘦身；
- 提高利用率 ：PagedAttention 把碎片化内存挤出来。

## 参考来源

- Vaswani et al., Attention Is All You Need , 2017（Transformer 原始论文，增量解码设计隐含 KV 缓存思想）→ arxiv.org/abs/1706.03762
- Noam Shazeer, Fast Transformer Decoding: One Write-Head is All You Need , 2019（MQA 论文）→ arxiv.org/abs/1911.02150
- Ainslie et al., GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints , 2023 → arxiv.org/abs/2305.13245
- Kwon et al., Efficient Memory Management for Large Language Model Serving with PagedAttention , 2023（vLLM 论文）→ arxiv.org/abs/2309.06180
- Zheng et al., SGLang: Efficient Execution of Structured Language Model Programs , 2023（RadixAttention 论文）→ arxiv.org/abs/2312.07104
- DeepSeek-V2 论文： A Strong, Economical, and Efficient Mixture-of-Experts Language Model , 2024（MLA）→ arxiv.org/abs/2405.04434
- DeepSeek-V4 官方技术报告（2026-05，见 DeepSeek 官方 Hugging Face 组织页）→ huggingface.co/deepseek-ai
- vLLM 0.22 发布说明：DeepSeek-V4 生产级优化与 KV Cache 卸载（2026-06）→ github.com/vllm-project/vllm/releases
- 智谱 GLM-5.3-Flash 发布资料（IndexPool 机制，2026-08）→ z.ai/blog/glm-5.3-flash

说明：文中显存测算为理论估值，实际部署请以目标框架的 profiling 为准；vLLM / SGLang 为活跃迭代的开源项目，具体 API 与默认参数请以官方最新文档为准。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247483783&idx=1&sn=8453786756febc88aa3d92a53733afe3&chksm=f59cc81bd7bdcfff0d1b6257f03f647927372a8935701c6355d2a18998e75d4c74ecea8c497c
