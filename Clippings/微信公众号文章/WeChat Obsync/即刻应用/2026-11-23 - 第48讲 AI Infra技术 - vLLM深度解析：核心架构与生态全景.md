---
source_url: "https://mp.weixin.qq.com/s?__biz=MzIyMjc2MjYwMQ%3D%3D&mid=2247483913&idx=1&sn=fe75db072d9018bcca02f8b0debff88b&chksm=e94a9dc5591c1ed32e24dc0f07b73dbb72062470fc9226c664a43cbdbb093f333aa286c09384"
title: "第48讲 AI Infra技术 - vLLM深度解析：核心架构与生态全景"
account: "即刻应用"
published_at: "2026-11-23 06:20:15"
saved_at: "2026-12-16 00:58:55"
sync_id: "art_2f78a219f189483fb0e2981fb3f354b4"
parse_status: "ok"
---

# 第48讲 AI Infra技术 - vLLM深度解析：核心架构与生态全景

> 全文约3800字，阅读时长8分钟。先横向看清主流推理框架的生态位（TGI、vLLM、SGLang、TensorRT-LLM），再纵向拆解vLLM从V0到V1的架构重构、PagedAttention的BlockTable工程实现、连续批处理调度、多租户LoRA的“驻留悬崖”边界，以及生产部署中已经暴露的工程风险。

前面二十多讲我们把推理优化的单项技术讲了一遍：KV Cache、Paged Attention、前缀缓存、KV量化、投机解码、连续批处理。这些优化散落在论文里，而生产环境需要一个工程框架把它们组织起来，对外提供高并发推理服务。这个框架就是**推理引擎（Inference Engine）**。

这一讲以目前开源生态里最有代表性的vLLM为主线，看清一个生产级推理引擎的完整架构。它不是某个单点算法，而是一套把调度、显存管理、Kernel执行、多租户服务串起来的系统——而且是一个**仍在持续重构、解决新工程问题的活系统**。

## 一、生态位总览：主流推理框架对比

在进入vLLM之前，先把当前几类主流推理框架摆到一张图上，理解各自定位。

| 框架 | 出身与定位 | 主要特点 | 适用场景 |
| --- | --- | --- | --- |
| ** TGI ** （Text Generation Inference） | HuggingFace出品 | 与HF模型生态衔接顺，功能稳 | 接入HF模型的中等规模服务 |
| ** vLLM ** | UC Berkeley开源，高吞吐路线 | PagedAttention显存管理、连续批处理、生态活跃 | 高并发开源部署、学术与工业通用 |
| ** SGLang ** | 面向结构化/复杂推理与调度 | RadixAttention前缀复用、高级调度策略 | 多轮对话、共享前缀、复杂Agent负载 |
| ** TensorRT-LLM ** | NVIDIA官方 | 底层Kernel极致优化、硬件绑定深 | NVIDIA硬件上追求极致延迟/吞吐的生产部署 |

vLLM的生态位：**兼顾开源兼容性、高吞吐和活跃社区**，是目前多数团队做开源模型在线服务的默认起点。

## 二、vLLM整体架构：三层分工与V1引擎重构

vLLM的运行链路可以概括为三层：

![](附件资源/第48讲%20AI%20Infra技术%20-%20vLLM深度解析：核心架构与生态全景/img_1.png)

### 1. API Server层

最外层接收外部请求：暴露OpenAI兼容的HTTP/API接口，做请求校验、鉴权、参数解析，把请求送入调度器，把生成结果流式返回给客户端。

### 2. Scheduler调度层

调度器是引擎的大脑，决定“这一步哪些请求一起算、显存怎么分配”：

- 维护请求队列，跟踪每个请求的状态（Waiting/Running/Paused/Finished）；
- 结合显存余量、KV占用、优先级，组装当前这一步的Batch；
- 决定请求何时进入、何时暂停换出、何时结束；
- 管理KV Cache块的分配与回收。

**抢占与换出**：当并发太高、KV显存装不下时，调度器要做取舍—— **重算（Recompute）** 丢弃KV稍后重跑，或**换出（Swap）** 把KV换到CPU内存。选哪种取决于换出带宽、重算成本和请求优先级。

### 3. Worker执行层

Worker实际在GPU上执行计算：加载权重、跑前向Kernel、执行PagedAttention读写KV、采样生成下一个token。

### 4. V1引擎：从三层架构到统一调度

需要特别说明的是，前面描述的三层分工在V0时代成立，但**2025年发布的V1引擎已经正式废弃了V0**，对核心系统进行了“显著重构”。

V1的关键变化：

- Chunked Prefill默认开启 （V0是条件开启），长prompt会被切块，和Decode请求混合编排，避免长prompt堵住解码；
- 统一调度器 用  `{request_id: num_tokens}`  的动态字典分配每一步的token预算，不再严格区分Prefill和Decode阶段；
- CPU开销接近零 ，吞吐比V0最高提升 1.7倍 ；
- 前缀缓存和推测解码默认开启 （zero configs），无需额外配置；
- 内部仍然保留API Server/Scheduler/Worker的分层，但调度逻辑、KV管理器、采样器被重写。

**一句话总结**：vLLM的架构不是“三层分工就完了”，V1把这三层从“严格阶段分工”变成了“统一token预算的动态调度”，这是2026年使用vLLM必须知道的架构前提。

## 三、PagedAttention工程实现：BlockTable

vLLM最核心的技术标签是第19讲讲过的PagedAttention。这里看它在工程上怎么落地。

### 1. 逻辑块、物理块与BlockTable

- 物理块 ： 显存里实际切好的固定大小KV块，是存储单位；
- 逻辑块 ： 一个请求视角下连续的序列位置；
- BlockTable ： 记录每个请求的逻辑块号对应到哪个物理块号的映射表。

这和CPU虚拟内存的页表是同一个思路：上层看到连续地址，下层物理块可以离散存放，通过表做映射。

### 2. 工程收益：碎片消失

PagedAttention把传统连续分配下**约80%的内部碎片降到约4%**，GPU显存利用率从pre-vLLM时代的**20%—40%拉到95%以上**。最终效果是：相比HuggingFace Transformers，**吞吐提升14—24倍**。

### 3. 块大小的权衡

块大小（每个Block包含多少个token的KV）是可调参数：

- 块太大 ： 块内最后不足一块的部分被浪费，短请求碎片化损失变多；
- 块太小 ： BlockTable条目和块数量暴涨，元数据开销、查表成本上升；
- 实际按请求长度分布和并发量实测选择，常见取值在数个到数十个token一块。

### 4. 前缀块自动复用

vLLM支持**Automatic Prefix Caching**：相同系统提示词、共享前缀的KV块只保留一份，后续请求直接复用。块是最小复用单位，由分页管理天然支持。

### 5. 生产级吞吐锚点

在生产环境中，vLLM的吞吐已经能与自研引擎对标：在GB300 NVL72机架上服务DeepSeek-V4.1-Flash，结合P/D分离和Wide-EP，实现了**954K tokens/s每GPU**的总吞吐，单用户**P90 （前面 90 百分位数的延迟）**  TPOT为196 ms，与DeepSeek自研引擎DeepInfer的解码吞吐差距在**6%以内**。

## 四、连续批处理：让GPU不停工

### 1. 静态批处理的问题

早期推理用**静态批处理**：凑齐一批请求一起前向，等整批最长的那个生成完，整批结束再放下一批。短请求等长请求，GPU利用率随请求长度差异大幅波动。

### 2. 连续批处理

vLLM采用**连续批处理**：

- 以 生成一步（one decode step） 为粒度组批；
- 某一请求生成完毕，立刻从Batch移除，空位马上补入排队的新请求；
- 新请求可以在任意一步插入正在运行的Batch。

### 3. Prefill与Decode

- Prefill ： 一次性处理整段prompt，计算密集、吃算力；
- Decode ： 每步只生成一个token，访存密集、单步计算量小。

V1引擎的Chunked Prefill默认开启后，长prompt被切成块，与Decode请求混合编排，避免长prompt的重计算把解码小步堵住。

### 4. 收益

- GPU利用率高 ： 每一步Batch尽量填满；
- 吞吐提升 ： 单位时间服务的请求数显著增加；
- 延迟更稳 ： 长请求不会一直阻塞短请求。

## 五、多租户与LoRA热加载：驻留悬崖是关键边界

### 1. 权重与Adapter分离

基座模型权重只加载一份常驻显存；不同用户/任务的适配能力通过**LoRA Adapter**挂载。一个基座 + 多个轻量Adapter，避免为每个任务复制全量权重。

### 2. LoRA热加载

服务运行中按需加载/卸载Adapter，不必重启引擎；不同请求在同一Batch里可以挂载不同Adapter；Adapter按活跃度保留在显存，冷门Adapter换出到内存。

### 3. 驻留悬崖：多LoRA Serving最被低估的工程边界

**这里需要非常小心**：多LoRA Serving不是“插上就能跑”的。

GPU显存大部分被KV Cache占用，留给Adapter的**驻留槽位（residency slots）只有K个**。当活跃适配器的工作集超过K时，不是平滑恶化，而是发生**拥塞崩塌（congestion collapse）** ——每次未驻留的Adapter请求都触发强制fetch，阻塞共享执行，放大全系统尾延迟。

ICML 2026的CLIMB论文给出了精确数据：通过**可行性优先的准入控制**（把非驻留Adapter请求排队在引擎外），将VIP的**p99（最后1百分位数的最大延迟） TTFT从38.7秒降至13.1秒**，同时保持吞吐不降（10.66 rps）。

在分布式MoE场景下还有一个更细粒度的挑战：不同 **DP（Data Parallelism） rank（指的就是数据并行组里的各个 GPU 节点）** 可能各自允许了不同的Adapter集合（如rank1允许{A,B}，rank2允许{C,D}），但MoE dispatch会让接收方处理**四个Adapter的组合**，导致 `max_loras` 容量被穿透。

### 4. 多租户调度考量

- KV隔离 ： 不同请求的KV按块隔离；
- 优先级与配额 ： 可按租户分配并发额度、优先级；
- Adapter显存管理 ： Adapter数量多时同样受显存约束，必须做 准入控制 ，不能只靠LRU换出。

### 5. 框架内集成的其他优化

vLLM把量化加载（INT8/INT4/FP8）、投机解码、KV量化、多模态适配做成可开关的内置能力，用户不必从Kernel层实现。

## 六、vLLM的适用场景、边界与已知风险

### 1. 适合的场景

- 高并发在线服务 ： 连续批处理 + 分页显存管理，吞吐优势明显；
- 开源模型快速部署 ： 兼容大量HF格式模型；
- 多LoRA业务共用基座 ： 一套服务挂多个Adapter（需做准入控制）；
- 研究与二次开发 ： 社区活跃，调度、采样、扩展点丰富。

### 2. 与SGLang的边界：精确对比

在共享前缀负载上（Llama 3.1 8B、ShareGPT-like 1K prompts），SGLang达到约**16,200 tok/s**，vLLM约**12,500 tok/s**，SGLang领先约**29%**。**但vLLM在2026年也已加入automatic prefix caching**，差距在收窄；而在纯batch工作负载上，两者基本打平。

所以选型不是“SGLang永远更快”，而是：

- 共享前缀极重、复杂Agent编排 ： SGLang的RadixAttention更占优；
- 通用高并发、纯batch、开源生态 ： vLLM更平衡；
- 极致延迟、NVIDIA硬件 ： TensorRT-LLM仍有优势。

### 3. 已知风险与监控要点

vLLM在真实部署中已经暴露了若干系统性风险，生产部署必须监控：

- Pipeline Parallel下的token丢失 ： vLLM在PP模式高并发下曾出现prompt token丢失，导致推理准确率下降，2026年已修复；
- MooncakeConnector资源耗尽（CVE-2026-94625） ： 被拒绝的prefill请求创建无人回收的transfer占位符，攻击者可耗尽sender task pool，使有效请求延迟最高 480秒 ；
- ROCm/MI355X精度崩溃 ： 高并发下开启特定环境变量会导致准确率崩塌；
- CUDA Graph已知问题 ： GLM-5.3-Flash在tool call时触发“Input tensor addresses changed between capture and replay”错误。

这些不是“边缘bug”，而是生产部署中必须监控和规避的系统性风险。

### 4. 部署时看哪些指标

- 吞吐量 ： 每秒生成token数、每秒完成请求数；
- 延迟 ： 首token延迟（TTFT）和逐token延迟（TPOT/ITL）；
- 显存占用 ： 权重、KV、Adapter各占多少，是否触发换出；
- 调度效率 ： Batch平均大小、空位率、被抢占/换出的请求比例；
- 驻留命中率 ： Adapter驻留槽位的命中率，是否触发驻留悬崖。

## 七、本质：把推理当作一个持续调度的资源分配问题

回顾vLLM这套架构，核心思路是：**把推理服务拆成“请求调度 + 显存块管理 + Kernel执行”三件事，用工程手段把GPU利用率和并发容量拉满。**

但2026年的vLLM已经远不只是“PagedAttention+连续批处理”的静态组合。V1引擎的1.7倍提升、CLIMB对驻留悬崖的修复、CVE的快速响应，恰恰说明生产级推理引擎的竞争力不在单点算法，而在**持续解决规模化部署中涌现的系统性瓶颈**。

推理引擎和训练框架最大的不同：训练是大批量、同步、长周期的稳态作业；推理是大量短生命周期、异步到达、长短不一的请求流。因此推理引擎的核心矛盾不是单步算得多快，而是在请求动态进出的持续流里，把显存和GPU时间切分好、调度好。vLLM的分页管理、连续批处理、V1统一调度和驻留准入控制，正是针对这个矛盾设计的。

## 写在最后

vLLM代表了开源推理引擎里“高吞吐 + 通用兼容”这条路线。但在多轮对话和Agent场景里，请求之间往往共享大量前缀（系统提示、历史对话、工具定义），怎么把这部分KV复用做到极致，是另一个工程重点。

下一讲，也就是系列第49讲，我们就来解析另一个代表性框架**SGLang：RadixAttention与高效调度**，看它怎么用基数树管理共享前缀，把重复计算压到更低。

你们在线部署时，选型更看重吞吐、延迟，还是模型兼容生态？欢迎在评论区留言讨论。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzIyMjc2MjYwMQ%3D%3D&mid=2247483913&idx=1&sn=fe75db072d9018bcca02f8b0debff88b&chksm=e94a9dc5591c1ed32e24dc0f07b73dbb72062470fc9226c664a43cbdbb093f333aa286c09384
