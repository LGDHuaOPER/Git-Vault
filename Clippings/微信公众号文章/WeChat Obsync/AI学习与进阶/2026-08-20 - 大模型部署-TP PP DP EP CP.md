---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247483733&idx=1&sn=bccedba4efb07b2228535db78790ef43&chksm=f45f3336c328ba203b1b0ce4aa32565bc77959e6646a087bc965a6110508c49eeb30d735e355"
title: "大模型部署-TP / PP / DP / EP / CP"
account: "AI学习与进阶"
published_at: "2026-08-20 22:36:19"
saved_at: "2026-12-18 09:26:52"
sync_id: "art_52612b036bd340009838bc220b5fae39"
parse_status: "ok"
---

# 大模型部署-TP / PP / DP / EP / CP

**一、分布式推理并行**

大模型单卡放不下或者单卡推理速度不够时，需要把模型 / 请求拆分到多张 GPU 上分布式推理。

- 模型并行：拆分模型权重，单条请求需要多张卡协同完成推理；包含 TP、PP、EP
- 数据并行 DP：完整模型多副本，不同请求分给不同 GPU 副本，卡之间权重完全一样
- 上下文并行 CP：单条长请求的 KV‑Cache 做分片，解决超长上下文 KV 显存爆炸，属于 vLLM 创新并行策略

| 缩写 | 全称 | 中文名称 | 拆分对象 |
| --- | --- | --- | --- |
| TP | Tensor Parallelism | 张量并行 | 权重矩阵、张量按列 / 行切分 |
| PP | Pipeline Parallelism | 流水线并行 | Transformer 层按层切块 |
| DP | Data Parallelism | 数据并行 | 推理请求 Batch |
| EP | Expert Parallelism | 专家并行 | MoE 里面各个 Expert 权重 |
| CP | Context Parallelism | 上下文并行 | 单条序列 KV‑Cache 分片 |

**二、各类并行方式的原理**

## 2.1 TP 张量并行 Tensor Parallelism

## ![](附件资源/大模型部署-TP%20PP%20DP%20EP%20CP/img_1.png)

### （1）原理

把单层 Transformer 权重矩阵，沿着行维度或者列维度切分，分到多张 GPU。以 QKV 投影矩阵举例：

- 按 列切分 (Column‑Parallel) ：把输出维度切开，每个 GPU 只计算一部分 head，计算完成后做 All‑Gather，拼接完整结果
- 按 行切分 (Row‑Parallel) ：输入张量切分，每个 GPU 只负责一部分输入，计算之后执行 All‑Reduce 求和

**（2）通信特征**：每一层都需要集合通信 (All‑Reduce / All‑Gather)，层内通信。**（3）****优点**：负载均衡好、延迟低、单请求可以拆分到多卡，适合单卡放不下模型

**（4）缺点**：高频集合通信，卡之间带宽压力大，不适合跨节点高速网络差的环境

## 2.2 PP 流水线并行 Pipeline Parallelism

![](附件资源/大模型部署-TP%20PP%20DP%20EP%20CP/img_2.png)

### （1）原理

**按 Transformer 层切分**。GPU0 负责前 N 层，GPU1 负责中间 N 层，GPU2 负责后面 N 层。请求像流水线一样，一层一层流过各个 GPU。单卡只保存一部分层的权重。为了提高硬件利用率，通常同时送入多个请求组成 micro‑batch 填充流水线气泡。

**（2）通信特征**：层与层之间点对点通信 (Send/Recv)，只传递 hidden state

**（3）优点**：通信量比 TP 小很多，非常适合多机大模型 (70B/400B)

**（4）缺点**：单条请求必须完整走完所有流水线 stage，单请求延迟高；micro‑batch 设置不当会出现流水线气泡，硬件利用率下降

## 2.3 DP 数据并行 Data Parallelism

![](附件资源/大模型部署-TP%20PP%20DP%20EP%20CP/img_3.png)

## 来自论文： https://arxiv.org/pdf/2104.04473

### （1）原理

每一张 GPU 都拥有**完整模型权重副本**。输入请求 Batch 切分成多份，不同请求分发到不同 GPU 独立推理。推理过程卡与卡之间不需要通信。

DP 本身**不能拆分单条大模型权重**，只能提升整体吞吐，适合模型单卡放得下、QPS 不够的场景。

**（2）优点**：几乎零通信开销，横向扩容吞吐最简单

**（3）缺点**：每张卡都要存一份完整权重，显存开销成倍增加，无法解决单卡放不下大模型

## 2.4 EP 专家并行 Expert Parallelism（MoE 模型专用）

![](附件资源/大模型部署-TP%20PP%20DP%20EP%20CP/img_4.png)

### （1）原理

MoE 模型里面 FFN 层由很多独立 Expert (专家子网络) 组成。EP 把不同 Expert 分配给不同 GPU，每个 GPU 只负责一部分专家的前向计算。当 token 路由到对应专家，数据就发送到存放该专家的 GPU 执行计算。

EP 可以独立使用，也可以和 TP 组合使用：专家内部张量切分 + 专家之间分片。

**（2）优点**：MoE 显存压力极大缓解，专家负载天然可以分片

**（3）缺点**：Token 路由引入大量点对点通信，负载不均衡风险高

## 2.5 CP 上下文并行 Context‑Parallelism

![](附件资源/大模型部署-TP%20PP%20DP%20EP%20CP/img_5.png)

### （1）原理

普通 TP/PP 拆分权重，CP 拆分 KV‑Cache。超长上下文 (比如 128k、1M 上下文)，KV 缓存占用显存远超权重。CP 把单条长序列的 KV 沿着 sequence 长度维度切分到多张 GPU，每一块 GPU 只负责一部分位置的 KV。Attention 计算的时候多张 GPU 协同做分布式 Attention。

CP 可以和 TP 叠加使用，TP 切权重、CP 切 KV 缓存，专门解决超长上下文显存瓶颈。

**（1）优点**：支持百万级超长上下文推理，KV 显存线性分片

**（2）缺点**：Attention 计算需要跨卡通信，单条长序列延迟上升

**三、vLLM 分布式并行**

vLLM 原生支持 TP、PP、DP、EP、CP，同时支持多策略混合。

vLLM 底层分布式后端默认使用 Ray，也支持 torch‑run 方式启动

## 3.1 vLLM TP 张量并行

- ### 实现原理

vLLM 使用 Megatron‑LM 风格张量切分逻辑，QKV、O、Gate‑Up 投影矩阵行列切分，自动处理 All‑Reduce/All‑Gather 集合通信。参数

```css
--tensor-parallel-size N
```

N = 使用几张 GPU 做张量切分。TP 必须单节点内优先使用，推荐 NVLink 高速互联，跨节点 TP 带宽容易成为瓶颈。

## 3.2 vLLM PP 流水线并行

启动参数

```css
--pipeline-parallel-size N
```

vLLM 会自动将 Transformer 层均匀分配给各个 pipeline stage worker。PP 天然适合**多机超大规模模型**。例如 TP=2 PP=2，一个模型副本占用 4 张 GPU。

## 3.3 vLLM DP 数据并行

DP 本质：启动多个独立完整 TP×PP 模型副本。参数

```css
--data-parallel-size N
```

总 GPU = DP_size × TP_size × PP_size每个 DP 副本独立拥有完整模型分片，调度器把不同请求分发到不同 DP 副本，副本之间完全独立，无通信。

适用场景：模型已经可以放进单 TP×PP 分片，需要提升整体吞吐、QPS。

**3.4 vLLM EP 专家并行 MoE**

```css
--expert-parallel-size N
```

EP 用来切分 MoE 模型各个 Expert，EP 可以和 TP 组合，TP 切专家内部权重，EP 切专家列表。注意：普通稠密模型不能开启 EP

**四、SGLang 分布式并行**

- SGLang 底层分布式基于原生 Torch‑Distributed，没有依赖 Ray。原生支持 TP / PP / DP / EP。 目前官方暂不支持 vLLM 风格的 CP 上下文并行 。
- SGLang 基础系统论文： SGLang: Fast and Expressive LLM Serving with RadixAttention arXiv:2312.07104

## 4.1 TP 张量并行

启动参数

```css
--tp-size N
```

权重切分逻辑同样遵循 Megatron‑LM 标准，KV 缓存跟随 TP 分片。底层 NCCL 集合通信。RadixAttention KV 缓存分片绑定各个 TP Worker。

单机 TP=2 部署示例

```apache
python -m sglang.launch_server \
--model-path meta-llama/Llama‑3‑70B‑Instruct \
--tp-size 2
```

**4.2 PP 流水线并行**

```css
--pp-size N
```

按 Transformer 层划分流水线 Stage，Stage 之间点对点传递隐状态。超大规模模型推荐 TP × PP 组合部署。TP=2 PP=2，4 卡单副本

```apache
python -m sglang.launch_server \
--model-path meta-llama/Llama‑3‑70B‑Instruct \
--tp-size 2 --pp-size 2
```

**4.3 DP 数据并行**

```css
--dp-size N
```

启动多组独立 TP×PP 模型副本。请求分发在调度层完成，副本之间零通信，用来横向扩容吞吐。DP=2 TP=2，4 卡部署

```apache
python -m sglang.launch_server \
--model-path meta-llama/Llama‑3‑8B‑Instruct \
--tp-size 2 --dp-size 2
```

**4.4 EP 专家并行 MoE**

```css
--ep-size N
```

MoE 专家分片，支持 TP+EP 组合，分片范式对齐 Megatron‑MoE。

**五、总结**

| 能力 | vLLM | SGLang |
| --- | --- | --- |
| TP 张量并行 | ✅完整支持，Ray 分布式后端 | ✅完整支持，Torch‑Distributed |
| PP 流水线并行 | ✅0.7 + 版本稳定性成熟 | ✅原生支持 |
| DP 数据并行 | ✅原生命令行参数  `--data‑parallel‑size`  | ✅  `--dp‑size`  |
| EP 专家并行 (MoE) | ✅原生支持 | ✅原生支持 |
| CP 上下文并行超长 KV 分片 | ✅独有特性 | ❌暂无官方原生实现 |
| KV 缓存核心算法 | PagedAttention 分页 KV 缓存 | RadixAttention 基数树 KV 缓存 |
| 分布式后端 | Ray (默认)/torch‑run | PyTorch Distributed |
| 调度优化 | Fastoken 后端 | 内置调度优化 |

**1. 选型参考**

- 百万 Token 超长上下文业务优先 vLLM + CP
- 复杂 Prompt、结构化输出、极低调度延迟优先 SGLang
- 多机超大规模稠密模型，两个框架 TP+PP 都可用
- 需要快速扩容 QPS 吞吐，优先开启 DP

# 2. 并行策略组合选型指南

**（1）通用算力计算公式**

**单副本 GPU 数量 = TP × PP × CP (可选)****集群总 GPU = DP × TP × PP × CP (可选)**MoE 模型额外叠加 EP

## （2）典型场景方案

- 单机 8 卡部署 70B 稠密模型：推荐 TP=4，PP=2，DP=1
- 模型单卡可以放下，需要提升并发 QPS：TP=1，PP=1，DP 按需扩容
- 512k/1M 超长上下文场景：TP=2 + CP=2
- MoE 稀疏大模型：TP × EP 为主

## （3）通信开销从高到低

CP > TP > PP > DPDP 几乎无跨卡通信，性能最好；TP 层内高频集合通信，跨节点性能衰减严重；PP 适合多机；CP 会引入分布式 Attention 通信开销。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247483733&idx=1&sn=bccedba4efb07b2228535db78790ef43&chksm=f45f3336c328ba203b1b0ce4aa32565bc77959e6646a087bc965a6110508c49eeb30d735e355
