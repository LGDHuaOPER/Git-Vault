---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247483754&idx=2&sn=3dfa74e568d2b01ee726e50470a04c2f&chksm=f5a8b42691ff052a11c4449d6b71efed8b7bc5683461af8e449bf5c675a4616008f6762f623a"
title: "大模型部署-AFD（Attention‑FFN Disaggregation）"
account: "AI学习与进阶"
published_at: "2026-08-26 14:33:28"
saved_at: "2026-12-23 19:24:44"
sync_id: "art_9f3367fbf3c54376a66728fdbf4f30c2"
parse_status: "ok"
---

# 大模型部署-AFD（Attention‑FFN Disaggregation）

AFD 全称：**Attention‑FFN Disaggregation，注意力‑前馈网络解耦**，专门面向 MoE 大模型分布式推理的架构方案。

**一、背景**

随着 MoE（混合专家）大模型规模化落地，模型推理呈现出明显的**负载二分特性**：Attention 注意力计算为显存密集型任务，FFN 专家计算为算力密集型任务。传统 LLM 分布式推理（TP/EP/PP）将 Attention 与 FFN 强制绑定在同一组 GPU 拓扑中执行，导致两类完全不同的负载共享相同硬件资源。

Attention 吃显存、FFN 吃算力，二者资源瓶颈完全不同，**绑定部署会造成严重的资源错配**：KV Cache 容易打满显存导致并发上限被锁死，而 GPU 浮点算力长期空闲；若为提升专家算力扩容整机，又会造成显存资源冗余、成本极高。传统耦合式部署无法独立扩缩显存与算力，极大限制了 MoE 模型的吞吐与扩展性。

- 显存先打满，GPU 算力大量空闲；
- GPU 算力跑满，但是 KV 缓存显存不足，无法扩容并发；
- 扩卡只能整体扩容，无法单独扩充 Attention 显存或者 FFN 计算能力，硬件 TCO 成本高；
- MoE 专家 All‑to‑All 通信与 Attention KV 缓存争抢 PCIe/NVLink 带宽，互相干扰。

为此业界提出 **AFD（Attention-FFN Disaggregation，注意力-前馈网络解耦）** 架构把 Attention、FFN 拆分为两套完全独立、可以单独扩缩容的分布式服务集群，中间通过高速连接器 (Connector) 完成层间激活值通信，实现**内存侧、算力侧资源独立伸缩。**

AFD 和传统张量并行 TP、流水线并行 PP、专家并行 EP 不是互斥关系，AFD 是**更高一层的服务级拆分**：Attention 集群内部仍然可以做 TP，FFN 专家集群内部仍然可以做 EP/DP。

**二、核心问题**

### 1. 现有 MoE 推理架构痛点

- 资源错配瓶颈 Attention 显存瓶颈、FFN 算力瓶颈耦合，只能整体扩容，无法单独扩显存或者算力。
- 负载特征完全异构 Attention 负载取决于请求数 & 上下文长度，FFN 负载取决于每个 step 激活 token 数目，两者负载波动规律不一致。
- 通信争抢 KV 缓存数据搬运、MoE All‑to‑All 通信抢占相同的高速链路带宽。
- 弹性伸缩困难 流量高峰需要提升并发，必须同时增加 FFN 算力，产生算力浪费；专家计算负载飙升，需要增卡，但 KV 显存还非常富余。

### 2 AFD 的设计目标

- 将 Attention 集群 (A 侧) 、 FFN 专家集群 (F 侧) 物理拆分，两套独立 Worker 进程、独立 GPU 资源池、独立并行策略。
- 层间只传输中间激活张量，不传输 KV 缓存；KV‑Cache 完全保存在 A 侧，F 侧全程无状态。
- 兼容原生 Transformer/MoE 计算逻辑， 不修改模型权重 ，保证输出结果与原版模型完全一致。

**三、AFD核心架构**

AFD（Attention‑FFN Disaggregation）最核心的创新就是**物理层面拆分 Transformer 解码器**，将注意力模块与 MoE 专家前馈模块部署到两套互相独立的 GPU 集群，实现显存资源与算力资源解耦。 下图展示了 AFD 整体分离架构：

![](附件资源/大模型部署-AFD（Attention‑FFN%20Disaggregation）/img_1.jpg)

AFD 将整个 MoE 推理系统拆分为左右两大集群：

- 左侧 Attention 集群 ：负责所有有状态计算，保存 KV Cache、维持请求上下文、调度与采样。
- 右侧 FFN 专家集群 ：无状态算力池，只负责执行 MoE 专家矩阵计算。
- 中间通信链路 ：Dispatch（A→F 发送隐状态）、Combine（F→A 返回结果）。

整个架构最关键特征：**KV Cache 永远不跨机传输**，只有中间隐状态张量在集群间流转。

**四、vLLM AFD 实现和使用**

vllm blog: https://vllm.ai/blog/2026-07-23-vllm-afd-plugin

vLLM 于 2026 年 7 月正式开源 AFD 插件，以插件化方式原生支持 Attention/FFN 解耦推理，无需修改 vLLM 源码、无需改动模型权重（纯 vLLM 生态能力）。

![](附件资源/大模型部署-AFD（Attention‑FFN%20Disaggregation）/img_2.png)

vLLM AFD 插件通过将注意力机制和前馈神经网络 (FFN) 分离成独立部署的服务，将 AFD 引入到专家混合模型 (MoE) 中。该插件保留了 vLLM 现有的请求生命周期和与 OpenAI 兼容的服务接口，同时允许注意力机制和 FFN 路径独立扩展。

在 vLLM 架构中，AFD 被细化为 **A-Worker、F-Worker、Connector 三层组件**，并支持两种 Gate 路由部署模式。

### 1. AFD 三大核心组件

#### （1）A-Worker（Attention Role）

注意力工作进程维护 vLLM 的调度器、键值缓存、批处理、模型生命周期和采样路径。插件拥有的模型运行器将 AFD 元数据安装到前向上下文中，并将数据并行、ubatch、层和图状态发布到 FFN 端。

该进程承担全部有状态推理逻辑，是整个推理链路的主控端，功能总结如下：

- 全权保存、管理、更新所有 KV-Cache
- 执行 Attention、MLA、层归一化、残差连接
- 负责请求调度、Prefill/Decode 管理、采样输出
- 支持将 Gate 路由计算前置至 A 侧（可选开关）

#### （2）F-Worker（FFN/Expert Role）

#### FFN工作进程没有请求流量、调度器或键值缓存。后台循环接收元数据和激活信息，调用compute_ffn_output()插件拥有的模型包装器，并将结果发送回 Attention。请求始终发送到 Attention API 服务器。

该进程纯无状态算力服务，只负责密集计算，不保存任何上下文：

- 不存储 KV 缓存、不维护请求状态
- 接收 A 侧传输的 hidden_states 隐状态
- 执行 Gate 路由、专家选择、All-to-All 通信、专家矩阵计算
- 计算完成后返回 FFN 结果给 Attention 侧

#### （3）Connector 连接器

#### 在每个分割层，连接器将注意力机制的隐藏状态以及 FFN 服务所需的执行元数据一起传输，然后返回计算出的 FFN 输出。后端无关的连接器接口定义了这种交换过程，同时允许每个后端实现自己的通信和运行时优化。

Connector 连接器是 AFD 跨集群通信核心层，作用是：

- 负责张量序列化、跨进程/跨节点数据传输
- 管理同步/异步调度、元数据同步
- 屏蔽 GPU/NPU 硬件差异，统一 AFD 通信规范 连接器类型 模式 适用场景  `CAMM2NConnector`  同步阻塞 单机多卡、调试、稳定性优先  `CAMP2PConnector`  同步点对点 跨节点小规模部署  `CAMAsyncAFDConnector`  异步非阻塞 性能优先，支持计算通信重叠

### 连接器之间共享相同的高级交换机制——注意力机制输出到前端节点（FFN），前端节点输出返回到注意力机制。后端包保持独立，因此 CUDA 图行为、ACL 图行为、NCCL 通信和 Ascend 自定义运算符不会相互干扰。

### 2. AFD 标准逐层数据流（Gate 默认在 F 侧）

完整单层执行流程：

- A侧：输入隐状态 → Input LN → Attention计算 → 残差 → Post-Attn LN → 发送 hidden_states 至 F 侧
- F侧：接收激活张量 → Gate路由 → MoE专家计算 → 返回 FFN 输出
- A侧：接收 FFN 结果 → 残差融合 → 进入下一层迭代

### 3. 两种 Gate 路由部署模式（AFD 工程核心优化）

Gate 路由位置直接决定 AFD 跨集群通信量，vLLM AFD 插件提供两种可切换模式：

#### 模式一：Gate 放置在 FFN 侧

A 侧传输全部 Token 隐状态，由 F 侧统一路由专家。优势是 Attention 侧逻辑最轻、调度最简单，适合专家规模极大、路由压力重的场景。

#### 模式二：Gate 放置在 Attention 侧（compute_gate_on_attention=True）

A 侧提前完成 Token 路由判断，**只发送被激活的 Token** 到 FFN 集群，大幅减少跨机通信数据量，极其适合超长上下文场景。

## 4. vLLM AFD 插件使用

### （1）支持的功能

## 原生 vLLM 服务界面 现有 vLLM 用户仍然通过启动 vLLM vllm serve，向 OpenAI 兼容的端点发送请求，并通过配置运行时--additional-config。

## GPU 和 NPU 实现 GPU工作线程继承自 vLLM v1 类，而 NPU 工作线程直接继承自 vLLM-Ascend 类。共享行为存在于配置、拓扑、元数据和连接器契约中，而非跨设备继承。 同步 AFD 用于解码吞吐量  `P2pNcclAFDConnector`  并  `CAMP2pAFDConnector`  同步交换注意力激活和 FFN 输出，从而使这两个角色能够在面向吞吐量的解码部署中独立扩展。它们当前的图路径  `FULL_DECODE_ONLY`  分别使用 CUDA 和 ACL 上的语义。 用于预填充的异步 AFD  `CAMAsyncAFDConnector`  使用 CAM 异步调度和组合操作符，将预填充的注意力节点与专家工作节点解耦。结合 AFD 管理的 MoE 解批处理，它使独立的注意力节点和 FFN 阶段重叠，从而减少流水线停顿。此路径目前针对预填充/解码分离部署中的预填充阶段，尚不支持图执行。 MoE 模型集成。 该插件注册了 DeepSeek V2/V3 系列架构（包括 DeepSeek V3.2）和 GLM MoE DSA 的封装器。该封装器公开了独立的注意力机制和前馈神经网络 (FFN) 计算，同时复用了上游层的实现。 图和分批处理路径。 同步的 GPU 和 NPU 连接器支持仅解码的图捕获。双批重叠支持恰好两个分批处理，CAM 异步为其预填充路径提供 AFD 管理的 MoE 分批处理。

### （2）核心部署逻辑

### AFD 部署必须启动两类独立服务：Attention 服务 + FFN 服务，通过 Connector 组网协同推理，用户流量仅接入 Attention 节点（vLLM 专属部署规范）。

**（3）vLLM‑AFD‑Plugin 插件详解**

- ### 版本依赖

- vLLM 版本最低要求：  `v0.26.0`
- 硬件后端支持：NVIDIA CUDA GPU、昇腾 NPU
- 当前支持模型：DeepSeek‑V2 / V3、Qwen3‑MoE、Qwen3.5‑MoE、Qwen3.6‑MoE、DeepSeek‑V4（新版本插件）
- 执行路径：Eager、  `FULL_DECODE_ONLY`  CUDA Graph、DBO 双批次

> 仓库地址：https://github.com/vllm‑project/afd‑plugin

### b. 插件安装

```nginx
pip install vllm-afd-plugin
```

安装完成后 vLLM 会自动通过 `general_plugins` 入口加载 AFD 能力，**无需修改 vLLM 源码**。

## c. 部署使用、完整启动示例

AFD 必须**分开启动两个独立 vLLM 进程**，一个 `afd_role=attention` ，一个 `afd_role=ffn` ，通过网络端口完成 Connector 通信。 示例拓扑  `2A‑2F` ：2 张 GPU 运行 Attention，2 张 GPU 运行 FFN 专家集群。

- ### 启动 Attention 服务 (A 侧)

```makefile
CUDA_VISIBLE_DEVICES=0,1 python -m vllm.entrypoints.openai.api_server \
    --model deepseek‑v2‑lite \
    --tensor‑parallel‑size 2 \
    --port 8000 \
    --max‑model‑len 4096 \
    --enable‑dbo \
    --ubatch‑size 2 \
    --afd-config '{
        "afd_connector":"camm2nconnector",
        "afd_role":"attention",
        "afd_size":"2A2F",
        "afd_port":"29666",
        "compute_gate_on_attention":false
    }' \
    > attn.log 2>&1 &
```

- ### 启动 FFN 服务 (F 侧)

```makefile
CUDA_VISIBLE_DEVICES=2,3 python -m vllm.entrypoints.openai.api_server \
    --model deepseek‑v2‑lite \
    --tensor‑parallel‑size 2 \
    --port 8001 \
    --max‑model‑len 4096 \
    --afd-config '{
        "afd_connector":"camm2nconnector",
        "afd_role":"ffn",
        "afd_size":"2A2F",
        "afd_port":"29666"
    }' \
    > ffn.log 2>&1 &
```

> 用户请求只需要发送到 **Attention 侧的端口 8000**；FFN 服务不对外暴露用户流量，两个进程之间通过 `29666` 端口通信。

- ### afd‑config 关键参数说明

| 参数 | 说明 |
| --- | --- |
|  `afd_role`  | 二选一  `attention`  /  `ffn`  ，声明当前进程角色 |
|  `afd_connector`  | 连接器类型，  `camm2nconnector`  (同步)、  `camp2pconnector`  、  `CAMAsyncAFDConnector`  (异步) |
|  `afd_size`  | 拓扑字符串，例如  `2A4F`  代表 2 张 Attention 卡，4 张 FFN 卡 |
|  `afd_port`  | A/F 之间内部通信端口号，两边配置必须完全一致 |
|  `compute_gate_on_attention`  | 布尔，是否将 MoE Gate 路由放到 Attention 侧 |
|  `num_afd_stages`  | DBO 双批次重叠的 micro‑batch 数目 |

- ### OpenAI 接口调用

AFD 完全兼容原生 vLLM OpenAI 接口，调用方式无变化：

```cpp
curl http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v2-lite",
    "messages": [
      {
        "role": "user",
        "content": "hello afd"
      }
    ]
  }'
```

- ## AFD 数据流全流程

- 用户请求到达 A 侧 vLLM 引擎，prefill 阶段正常做 Attention 计算、分配 KV 缓存
- Attention 层计算完成，Connector 将层间 hidden_states 张量发送 FFN 集群
- FFN 集群无状态接收激活张量，执行 MoE 专家计算，完成 All‑to‑All 通信
- FFN 计算结果传回 Attention 侧
- A 侧执行残差、下一层 Attention；全部层跑完后 A 侧完成采样，返回 token
- KV 缓存全程保存在 A 侧，FFN 侧请求结束立刻释放全部张量，无任何状态留存

- 开启 DBO 双批次重叠：A 侧不等第一批 FFN 返回，提前发送第二个 micro‑batch 的激活数据，实现计算与传输时间重叠，提升整体吞吐。

**四、****AFD核心优势与限制**

**1. 优势**

- 显存与算力资源解耦，突破传统硬件绑定瓶颈
- KV Cache 本地化，通信开销远低于跨层拆分方案
- 模型无损、训练无感知、纯推理优化

**2. 局限（以vLLM为例）**

- 属于实验性功能，大规模生产验证仍在迭代
- 异步路径暂不支持图编译，仅 Prefill 阶段优化明显
- 极度依赖高速网络，网络延迟过高会抵消 3BO 收益（vLLM 官方适配限制）

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247483754&idx=2&sn=3dfa74e568d2b01ee726e50470a04c2f&chksm=f5a8b42691ff052a11c4449d6b71efed8b7bc5683461af8e449bf5c675a4616008f6762f623a
