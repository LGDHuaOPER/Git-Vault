---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651037183&idx=1&sn=efaf0c2762672cb5fffd5215ce56539f&chksm=803854999274df45088820ddb490e50598b3b4babc22316e4134bfb77f01107e7b0c34bd6fd1"
title: "AI Agent 开发中的 Prompt Caching 技术深度解析"
account: "ArchSynapse AI"
published_at: "2025-12-15 23:35:40"
saved_at: "2026-11-13 12:53:26"
sync_id: "art_54a043685e4c4ab7a62f26ac4c6224d2"
parse_status: "ok"
---

# AI Agent 开发中的 Prompt Caching 技术深度解析

![图片 1](附件资源/AI%20Agent%20开发中的%20Prompt%20Caching%20技术深度解析/img_1.gif)

# AI Agent 开发中的 Prompt Caching 技术深度解析

## Prompt Caching 的多层次技术实现机制

Prompt Caching 已经从一个简单的缓存概念演变为一个覆盖应用层、推理过程乃至任务规划等多个层次的复杂技术体系。对于开发者、架构师和技术决策者而言，深入理解这些不同层级的技术实现机制，是设计高效、经济且可靠的 AI Agent 系统的关键。该技术的发展路径清晰地展示了从简单的字符串匹配，到基于人工智能的意图理解，再到深入模型内部的计算优化，最终上升到对 Agent 执行策略的抽象和复用的演进趋势。

### 应用层缓存

最基础且直观的缓存形式是应用层缓存（Application-Level Caching），它主要解决重复查询的问题。其中，**精确匹配（Exact-Match）缓存**是最直接的方法，它使用提示符内容的哈希值（如 MD5）作为唯一的键，将整个请求-响应对存储起来 [27]。当新的请求到来时，系统会计算其哈希值，并检查该键是否存在于缓存中。如果存在，则直接返回缓存中的结果；否则，执行完整的 LLM 调用并将其结果存入缓存。LangChain 框架在其生态系统中提供了这种原生支持，允许用户轻松配置  `RedisCache`  或  `SQLiteCache`  来实现精确匹配 [35, 36]。这种方法的优点在于实现简单、逻辑确定，且命中条件明确。然而，其致命弱点也显而易见：它对输入文本的任何微小变化都极为敏感。例如，“What is the refund policy?” 和 “Can I send back an item I bought last week?” 这两个问题虽然语义上完全等价，但在精确匹配缓存中会被视为两个完全不同的请求，导致缓存失效 [25]。这使得**在真实世界的对话式应用中，精确匹配缓存的实际利用率极低** [35]。

为了克服精确匹配的局限性，**语义匹配（Semantic Matching）**应运而生，这是应用层缓存的核心创新。其核心思想是超越字面字符串的比较，转而理解用户的意图或查询的本质含义 [25]。其实现依赖于现代自然语言处理技术，特别是嵌入模型（Embedding Models）。当一个新查询进入系统时，首先通过一个预训练的嵌入模型（如 OpenAI, Cohere, SentenceTransformers 等）将其转换为一个高维向量 [24, 34]。同样，缓存中存储的每个历史查询也会被转换为其对应的向量。当需要进行匹配时，系统不再比较原始字符串，而是计算新查询向量与缓存中所有向量之间的语义相似度（通常使用余弦距离 Cosine Similarity 或欧氏距离等度量方式）[27]。**如果相似度得分超过了预先设定的阈值，则判定为一次缓存命中**，并返回相应的缓存答案 [32]。这种方法极大地提升了缓存的有效性，能够识别出“Ingredients of pizza”和“What are the ingredients of a pizza?”这类语义等价但表达各异的查询 [1]。GPTCache 是这一范式的典型代表，它不仅支持多种嵌入模型，还允许用户自定义相似度评估函数，实现了高度灵活的语义缓存 [32, 34]。Portkey 通过其 LlamaIndex 集成也提供了类似的语义缓存能力，进一步降低了开发者集成的门槛 [1]。Amazon Bedrock 的知识库和代理解决方案则更进一步，提出了三档响应逻辑：强匹配（相似度 > 80%）直接返回缓存答案，部分匹配（60%-80%）将缓存内容作为少样本示例注入当前 prompt 中，无匹配（< 60%）则走完整流程，这种精细化的设计有效平衡了性能与准确性 [23]。

### 推理过程缓存

在应用层之下的更深层次，**推理过程缓存（Inference Process Caching）**直接作用于 Transformer 模型的内部计算过程，其效率远超应用层缓存。其核心技术是 Key-Value (KV) Cache Reuse [31]。在标准的自回归生成过程中，模型在处理序列中的每一个 token 时，都需要计算其 Query (Q), Key (K), Value (V) 向量。KV Cache 就是用来存储之前所有 token 的 K 和 V 状态的结构。当生成下一个 token 时，模型可以复用这个已计算好的 K/V 状态，从而避免了对序列中已有 token 的冗余计算，极大地加速了生成速度 [11, 40]。**KV Cache 的大小随着序列长度的增加而线性增长，这成为大规模 LLM 推理的一个关键内存瓶颈** [10, 40]。为了应对这一挑战，业界发展出了多种高级优化技术。例如，vLLM 框架提出的 PagedAttention 机制，借鉴操作系统虚拟内存的思想，通过固定大小的内存块（pages）来管理 KV Cache，有效消除了内存碎片，提高了 GPU 内存的利用率 。TensorRT-LLM 则通过 Blocked KV Caching 达到了类似的效果 [11]。此外，KV Cache 量化是一种重要的优化手段，通过降低存储精度（如从 FP16/BF16 转换为 INT8 或 FP8）来大幅减小 KV Cache 的体积，从而在不显著影响模型准确性的前提下提升吞吐量 [39]。vLLM 和 TensorRT-LLM 均已支持 FP8 KV Cache 量化，报告称其能带来高达 1.45 倍的吞吐量提升 [39]。

KV Cache Reuse 的一个重要应用场景是**前缀缓存（Prefix Caching）**，尤其适用于具有固定背景信息或指令的 Agent 场景 [30]。例如，在一个多轮对话系统中，系统提示（System Prompt）通常是固定的。Halo 系统的研究表明，维护一个共享的前缀缓存，对常见的前缀（如系统指令、RAG 上下文、few-shot 示例）进行预计算和存储，可以在后续的查询中直接重用这些已计算好的隐藏状态，从而显著减少 Time-to-First-Token (TTFT) [30]。TensorRT-LLM 更是利用早期 KV Cache 共享技术，在并发用户场景下，允许系统提示的 KV Cache 在生成过程中被多个用户共享，从而将 TTFT 提速高达 5 倍 [17]。最新的前沿研究《Prompt Cache: Modular Attention Reuse for Low-Latency Inference》提出了一个更进一步的概念——模块化缓存 [9]。它允许跨不同的提示之间（inter-prompt）复用那些可重用的文本模块（prompt modules），而不仅仅是同一提示内的前缀（intra-prompt）[9]。这通过一种名为 Prompt Markup Language (PML) 的标记语言来定义模块的结构，使得模型能够在不同上下文中智能地识别并复用这些模块化的计算，进一步释放了 KV Cache 的潜力，实现了高达 10 倍的 TTFT 改善 [9]。

### 任务/计划级缓存

在更高的抽象层面，出现了任务/计划级缓存（Task/Plan-Level Caching），这是一种面向 Agent 执行流程的缓存策略 [22]。Agentic Plan Caching 技术不直接缓存输入提示或输出响应，而是缓存 Agent 完成特定类型任务所采用的结构化执行计划模板 [22]。当一个新的任务请求到达时，系统首先通过关键词提取等方法识别其核心意图，然后在缓存中查找最匹配的计划模板。找到后，再利用一个轻量级的语言模型对该模板进行适应性调整（adaptation），填入当前任务的具体细节。这种方法的优势在于它避免了因语义相似但具体参数不同而导致的错误缓存命中。例如，它不会因为两次财务计算的公司名称不同就拒绝复用计算计划。实验证明，Agentic Plan Caching 能够在保持 96.67% 的应用级准确率的同时，将 LLM 服务成本降低 46.62%，其表现甚至优于传统的语义缓存 [22]。这标志着 Prompt Caching 正从简单的“记忆”阶段，迈向具备一定“推理”和“规划”能力的阶段。

| 缓存层级 | 核心机制 | 优点 | 缺点 | 适用场景 |
| --- | --- | --- | --- | --- |
| ** 应用层 - 精确匹配 ** | 基于提示符字符串哈希的键值存储 [27] | 实现简单，命中逻辑确定 | 对输入微小变化敏感，缓存利用率低 [25, 35] | 结构化、模板化的重复查询 |
| ** 应用层 - 语义匹配 ** | 使用嵌入模型将文本转换为向量，基于向量相似度检索 [24, 25] | 能理解用户意图，缓存命中率高 [1] | 引入额外计算开销（嵌入计算），需要调优相似度阈值 [15] | 动态、自由格式的用户查询（如聊天机器人、FAQ） |
| ** 推理过程 - KV Cache Reuse ** | 存储并复用 Transformer 层中的 Key-Value 状态 [31, 40] | 极大地加速 Token 生成过程，降低 TTFT [11] | 内存消耗大，是硬件瓶颈 [10] | 所有 LLM 推理任务，尤其是多轮对话和长上下文 |
| ** 推理过程 - 前缀缓存 ** | 复用相同前缀（如系统提示）的 KV Cache [17, 30] | 几乎消除固定前缀的预填充时间，TTFT 接近零 [31] | 仅适用于具有共同前缀的请求模式 | 具有固定指令或背景知识的 Agent、聊天机器人 |
| ** 推理过程 - 模块化缓存 ** | 跨不同提示复用可重用的文本模块（prompt modules）[9] | 进一步扩展了 KV Cache 的跨请求复用范围，最大化延迟削减 [9] | 技术较新，需要特定的标记语言和模型支持 [9] | 可以分解为通用子任务的复杂 Agent 工作流 |
| ** 任务/计划级 - Agentic Plan Caching ** | 缓存和复用结构化的任务执行计划 [22] | 成本效益极高，避免因参数不同导致的误命中，准确性高 [22] | 依赖于任务的可分解性和计划模板的质量 [22] | 需要遵循固定步骤的复杂任务（如数据分析、财务计算） |

综上所述，Prompt Caching 并非单一技术，而是一个由浅入深、层层递进的技术栈。开发者在选型时，必须根据具体的应用需求、性能目标和资源限制，综合考虑不同层级缓存的特点，并可能需要组合多种技术来构建最优的解决方案。

## 性能优化效果：量化收益与权衡分析

Prompt Caching 技术所带来的性能优化效果是其得以广泛应用的根本驱动力，众多来源提供了丰富的量化数据和案例研究，证实了其在降低推理成本和减少延迟方面的巨大价值。然而，这些看似惊人的数字背后，也蕴含着一系列复杂的权衡关系，包括准确性、系统复杂性以及基准测试条件的影响。因此，对性能优化效果的理解必须是全面和辩证的。

最宏观的指标显示，有效的 Prompt Caching 能够带来数量级的性能提升。多个行业报告和框架文档指出，通过实施 Prompt Caching，可以将 LLM 推理的成本削减高达 90%，同时将延迟降低 80% 至 85% [21, 27]。Autocache 这一透明代理工具的性能基准测试也得出了类似结论，声称其能实现高达 90% 的成本削减和 85% 的延迟削减 [5]。这些宏观指标的背后，是 API 提供商自身提供的激励措施。Anthropic、OpenAI 和 Google/Gemini 等主要 LLM API 提供商已经将 Prompt Caching 内化为基础设施的一部分，并为此提供高达 90% 的折扣 [19, 21]。例如，Claude 模型对缓存内容提供 90% 的折扣，而 Gemini 3 Pro 也为重复的上下文提供同样的优惠 [19]。这种行业巨头的背书，充分说明了 Prompt Caching 在经济上的重要性。

在更具体的案例中，性能提升的幅度更为惊人。Autocache 的一个基准测试展示了其强大的效果：一个包含 15,000 个 token 的复杂 Agent 请求，在首次调用时花费  $0.045，而在启用缓存后的第二次及后续调用中，成本骤降至$ 0.0045，节省了 90% [5]。另一个案例中，一个 8,000 个 token 的请求获得了 90% 的节省，而一个 12,000 个 token 的请求也实现了 75% 的节省 [5]。这些数据生动地说明了在处理大型、复杂的 Agent 查询时，缓存带来的经济效益是立竿见影的。收回投资所需的时间（Break-even point）非常短，Autocache 声称在 1 到 2 次请求后即可收回成本 [5]。在推理速度方面，vLLM 结合 LMCache 加载预计算的 KV Cache 的案例极具说服力。在一个 Qwen3-32B 模型处理 130,858 个 token 的长上下文任务中，加载 32 GB 的预计算 KV Cache 后，Time-to-First-Token (TTFT) 从超过 11 秒锐减至 1.5 秒，实现了 10 倍的改善 [41]。TensorRT-LLM 利用早期 KV Cache 共享技术，在企业聊天场景下，通过让多个并发用户共享系统提示的 KV Cache，也能将 TTFT 加速高达 5 倍 [17]。这些案例表明，针对推理过程的底层优化，尤其是在处理长序列和高并发负载时，其性能增益是巨大的。

尽管量化收益令人印象深刻，但对其进行解读时必须审慎，并认识到其中的权衡与局限性。首先，许多性能数据来源于特定的基准测试集和硬件环境。例如，《Prompt Cache: Modular Attention Reuse for Low-Latency Inference》这篇论文的实验是在 LongBench 基准测试（4K–10K 上下文）上，使用 NVIDIA RTX 4090, A40, 和 A100 GPU 进行的 [9]。另一项 GenerativeCache 的评估则是在 SQuAD v1.1 数据集上，运行在 Intel i7-12800H CPU 上的 [15]。这意味着报告中的 10x TTFT 改善或 60x 的 CPU inference 提升，是在这些特定条件下得出的结果。在实际生产环境中，由于网络延迟、模型版本更新、并发负载波动等因素，实际性能增益可能会有所不同。

其次，也是最重要的一点，是性能优化与系统准确性之间的权衡。**特别是对于语义缓存，引入了一个新的工程挑战：如何定义“足够相似”。**如果相似度阈值设置过高，可能会漏掉一些本可以命中缓存的有效查询，导致召回率（Recall）偏低 [34]。反之，如果阈值设置过低，则可能导致缓存命中了不相关或过时的答案，损害应用的准确性，即产生高**假阳性率**（False Positives）。Amazon Bedrock 的实践指南为此提供了宝贵的参考，它建议采用一个分层的响应策略：当相似度得分高于 80% 时，可以直接返回缓存答案；当相似度在 60% 到 80% 之间时，可以将缓存内容作为一个少样本示例注入到当前的 prompt 中，引导 LLM 生成更相关的回答；只有低于 60% 的时候，才执行完整的、未经过缓存的处理流程 [23]。这种策略有效地平衡了性能与可靠性，确保了在追求高速响应的同时，不会牺牲核心的业务准确性。此外，GenerativeCache 提出的自适应相似度阈值机制，可以根据查询类型（如代码生成 vs. 文本问答）、模型成本和用户反馈动态调整阈值，进一步精细化地管理这种权衡 [15]。

最后，还需要考虑系统的整体复杂性。**实现高效的 Prompt Caching 往往需要引入额外的组件和服务**。例如，语义缓存需要一个嵌入模型和一个支持向量搜索的数据库（如 Redis Stack 或 Milvus）[15, 32]。KV Cache Offloading 则需要像 LMCache 这样的工具来支持将缓存数据转移到 CPU 内存或本地磁盘 [16]。这些组件的引入增加了系统的运维负担和潜在的故障点。开发者需要评估这种复杂性增加是否值得其所带来的性能回报。对于初创团队或希望快速验证想法的项目，像 Autocache 这样无需修改代码的透明代理可能是更好的选择，因为它将复杂性封装在了代理之后 [5]。而对于大型企业，则可能需要一个更加可控和可定制的解决方案，以满足其特定的安全、合规和性能要求。

| 性能维度 | 量化指标 | 典型数值 | 关键影响因素 | 权衡与注意事项 |
| --- | --- | --- | --- | --- |
| ** 成本节约 ** | 输入 token 成本削减 | 最高可达 90% [21, 27] | 缓存命中率、API 提供商折扣政策 [19] | 缓存命中率越高，节省越多；需注意 API 定价模型的变化。 |
| ** 延迟削减 ** | Time-to-First-Token (TTFT) 改善 | 85% [27], 10x (11s -> 1.5s) [41], 5x [17] | 序列长度、并发负载、KV Cache 管理策略 [41] | 长上下文和高并发场景下收益最大；受硬件和软件优化程度影响。 |
| ** 吞吐量提升 ** | Tokens per second (TPS) | 1.45x (FP8 vs BF16) [39], 3.6x (Lookahead Decoding) [18] | KV Cache 量化精度、解码算法 [18, 39] | 量化精度会影响模型准确性，需仔细评估。 |
| ** 系统效率 ** | 嵌入计算开销 | ~22ms (Facebook msmarco contriever model) [15] | 嵌入模型的大小和复杂性 [15] | 必须在缓存命中带来的收益和嵌入计算的开销之间取得平衡。 |
| ** 准确性 ** | 准确率/召回率 | 未提供具体数值，但强调了阈值的重要性 [23, 34] | 相似度阈值的设定、缓存数据质量 [23] | 存在缓存命中错误的风险，需要精细的阈值管理和混合策略。 |

总而言之，Prompt Caching 在性能优化方面确实展现出巨大的潜力，能够为企业带来显著的成本和效率优势。然而，成功部署一个高效的缓存系统，不仅需要关注其带来的正面收益，更需要深刻理解并妥善处理其背后涉及的准确性、复杂性和系统性权衡。通过对基准测试的审慎解读和对权衡关系的精细管理，才能真正发挥 Prompt Caching 的全部威力。

## 主流开发框架的生态支持现状

在 AI Agent 开发领域，选择合适的开发框架并充分利用其生态系统是决定项目成败的关键因素之一。Prompt Caching 的实现方式和能力范围，在很大程度上取决于所选用的框架及其周边工具链的支持。目前，LlamaIndex、LangChain 以及底层的推理框架如 vLLM 和 TensorRT-LLM，在 Prompt Caching 的支持上呈现出不同的策略和发展路径，为开发者和技术决策者提供了多样化的选择。

LlamaIndex 的发展历程反映了社区对更强大、更灵活缓存机制的不断追求。在过去，LlamaIndex 曾经在其核心组件中提供过内置的缓存功能，例如通过  `LLMPredictor`  类来管理 LLM 调用的缓存 [42]。然而，根据近期版本的更新日志和社区讨论，这一内置的缓存功能已经被废弃（deprecated）[4, 42]。这意味着，在 LlamaIndex v0.10+ 的核心库中，开发者无法再直接通过简单的参数配置来启用第一类的、开箱即用的 Prompt Caching。这一转变的背后，可能是 LlamaIndex 团队希望保持核心框架的简洁性，并将更复杂的缓存逻辑交由更专业的第三方服务来处理。当前，LlamaIndex 用户若想实现缓存，主要依赖于外部集成。其中，Portkey 成为了官方推荐的集成路径 [42]。Portkey 通过与 LlamaIndex 的无缝集成，提供了一种基于语义相似度的缓存方案，它能够智能地识别“what are the ingredients of a pizza?”和“Ingredients of pizza”这类语义等价的查询并触发缓存命中 [1]。这种集成方式虽然有效，但也意味着用户需要依赖 Portkey 的云服务或自托管实例，并且需要接受其提供的 API 和配置方式 [42]。此外，一些开源解决方案如 GPTCache 也可以手动集成到 LlamaIndex 项目中，但这通常需要更多的配置工作，并且可能存在兼容性问题，例如有报告指出 LlamaIndex 的  `LLMPredictor`  构造函数会拒绝接收  `gptcache_obj`  参数，导致集成失败 [4]。LlamaIndex 的演变路径给其用户传递了一个明确的战略信号：他们需要积极评估外部集成方案（如 Portkey）是否符合其项目的成本、隐私和性能需求。

相比之下，LangChain 在这方面展现了更强的开放性和生态整合能力，其设计哲学更像是一个“胶水”框架，方便与其他工具和服务进行连接。虽然 LangChain 本身并未提供像 Portkey 那样深度集成的语义缓存引擎，但它通过与  `gptcache`  库的无缝集成，为开发者提供了实现语义缓存的强大能力 [34, 35]。只需寥寥数行代码，开发者就可以初始化 GPTCache 并将其设置为 LangChain 的全局缓存，从而将语义匹配的能力附加到所有的 LLM 调用链路中 [34]。GPTCache 本身是一个功能极其丰富的库，支持多种 LLM 适配器、嵌入模型、向量数据库和存储后端，使其成为一个高度可定制的解决方案 [32, 34]。除了强大的语义缓存能力，LangChain 还保留了原生的精确匹配缓存功能，支持  `InMemoryCache` ,  `SQLiteCache` ,  `RedisCache`  等多种存储后端 [35, 36]。开发者可以通过  `lang.set_cache()`  方法轻松地在精确匹配和语义匹配之间切换 [36]。此外，LangChain 社区还提供了  `RedisSemanticCache`  等专门用于语义缓存的实现 [27]。这种灵活性使得 LangChain 生态非常活跃，开发者可以快速地在不同的缓存策略之间进行实验和切换。然而，对于寻求极致性能和深度优化的生产环境而言，这种集成模式可能不如 LlamaIndex 与 Portkey 的深度绑定那样稳固和经过专门优化。

在底层，推理框架和 SDK 是 Prompt Caching 能力的基石，它们直接决定了 KV Cache 的效率和可扩展性。vLLM 是高性能 LLM 推理服务器领域的领导者，它在 KV Cache 管理方面做出了多项开创性的工作。其核心特性 PagedAttention 通过借鉴操作系统虚拟内存的理念，解决了传统 KV Cache 分配方式带来的严重内存碎片问题，从而在不增加内存浪费的情况下，支持更大的批处理大小和更高的并发量 [40]。更重要的是，vLLM 从 v0.3.0 版本开始支持 KV Cache 量化，允许用户将 FP16/BF16 的 KV Cache 转换为 INT8 或 FP8，从而在几乎不影响模型性能的前提下，将内存占用减少了 75% 以上 [31, 39]。vLLM 还与 LMCache 深度集成，后者是一个专门用于 KV Cache Offloading 的库，它支持将 KV Cache 从昂贵的 GPU 显存卸载（offload）到成本更低的 CPU 内存、本地 SSD 或远程存储（如 Redis）[16]。这对于处理长上下文（long-context）和高并发的 Agent 工作负载至关重要，因为它极大地缓解了 GPU 内存压力，使得系统能够处理更长的序列和更多用户 [16]。

NVIDIA 的 TensorRT-LLM 则专注于在 NVIDIA 硬件上实现极致的性能。它通过一系列先进的技术来优化 KV Cache 的使用。Blocked KV Caching 将 KV Cache 组织成固定大小的块（blocks），类似于 vLLM 的 PagedAttention，以提高内存管理效率 [11]。Fine-grained block sizing 允许用户根据请求特点调整块大小，以最小化内存浪费和最大化重用率 [17]。其最具特色的技术之一是 Early KV Cache Sharing，该技术允许在生成过程中，多个并发请求共享相同的系统提示 KV Cache，从而将预填充阶段的延迟降至最低，TTFT 提速高达 5 倍 [17]。此外，TensorRT-LLM 还引入了 Lookahead Decoding，这是一种新颖的推测解码技术，它利用 Jacobi 迭代并复用 KV Cache 来一次性生成多个候选 token，避免了自回归生成的串行瓶颈，带来了高达 3.6 倍的吞吐量提升 [18]。对于追求极致性能的架构师和开发者来说，选择正确的底层推理后端是至关重要的。vLLM 和 TensorRT-LLM 不仅解决了 KV Cache 的存储效率问题，还提供了高级调度算法（如 RadixAttention [40]），能够在多个请求之间智能地共享和管理 KV Cache，这是应用层缓存无法比拟的。

| 框架/平台 | 内置缓存能力 | 第三方集成 | 核心优势 | 战略定位 |
| --- | --- | --- | --- | --- |
| ** LlamaIndex ** | 已废弃的  `LLMPredictor`  缓存 [4, 42] | ** 推荐 ** : Portkey [1, 42] ** 其他 ** : GPTCache (手动集成) [4] | 与专业语义缓存服务深度集成，简化开发流程 | 专注于构建高质量的数据连接和索引，缓存作为可插拔的增值服务 |
| ** LangChain ** | 原生精确匹配缓存 (  `RedisCache`  ,  `SQLiteCache`  ) [35, 36] | ** 无缝集成 ** : GPTCache [34, 35] ** 支持 ** : Redis Semantic Cache [27] | 极高的灵活性和可扩展性，易于与其他工具链结合 | 作为“胶水”框架，促进生态整合，赋能快速原型开发和实验 |
| ** vLLM ** | ** 核心功能 ** : PagedAttention, KV Cache Quantization (INT8/FP8) [39, 40] ** 集成 ** : LMCache (Offloading) [16] | 通过 LMCache 集成 Redis 等分布式存储 [16] | 极致的内存效率和吞吐量，强大的 KV Cache 管理能力 | 高性能 LLM 推理服务器，为上层应用提供底层优化基础 |
| ** TensorRT-LLM ** | ** 核心功能 ** : Blocked KV Caching, Early KV Cache Sharing, Lookahead Decoding [11, 17, 18] | 与 NVIDIA 硬件深度绑定 | 在 NVIDIA GPU 上实现最高的推理性能，专注于延迟和吞吐量优化 | NVIDIA 官方的高性能推理优化库，面向追求极致性能的场景 |
| ** 透明代理 ** | ** 自动注入 ** : 自动分析请求并添加缓存头 [5] | 无代码集成，部署在应用前端 | 零配置，无需修改应用代码即可获得缓存收益 [5] | 降低缓存门槛，适合快速验证和中小规模部署 |

总结而言，主流框架在 Prompt Caching 的支持上形成了一个互补的生态系统。LlamaIndex 和 LangChain 作为应用层框架，分别通过与 Portkey 和 GPTCache 的集成，提供了强大的语义缓存能力。而 vLLM 和 TensorRT-LLM 作为底层推理引擎，则为所有上层应用提供了坚实的 KV Cache 优化基础。开发者和技术决策者应根据项目的具体需求，例如对性能的极致追求、对灵活性的要求、以及对运维复杂性的容忍度，来做出明智的技术选型。

## 实际应用中的最佳实践与战略考量

将 Prompt Caching 技术从理论转化为生产环境中稳定、高效的实践，需要一套系统性的方法论和战略考量。这不仅涉及到具体的技术实现细节，如缓存失效策略和相似度阈值的调整，更关乎架构设计、成本效益分析以及长期的运维策略。以下是一套面向开发者的分层最佳实践指南，旨在帮助他们成功落地 Prompt Caching。

### 基础实践

首先，在基础实践中，明确缓存的目标和选择合适的存储后端是成功的起点。**开发者首先要问自己，缓存是为了应对哪种类型的重复？是完全相同的 FAQ 查询，还是语义上相似的问题？是固定的系统提示，还是复杂的 RAG 上下文？**这个问题的答案将直接决定应该采用何种缓存策略。对于需要语义搜索的动态查询场景，选择一个合适的向量数据库至关重要。Redis Stack 是一个强有力的选择，因为它将 Redis 的高性能键值存储与 RediSearch 模块（支持 HNSW 索引和向量相似度搜索）集成在一起，提供了一个统一的、可扩展的解决方案，避免了使用多个独立数据库带来的复杂性 [15]。对于纯键值存储或简单的分布式场景，标准的 Redis 本身就足以胜任 [26, 28]。而对于需要处理海量向量数据或对向量搜索有特殊要求的场景，Milvus 也是一个备选方案 [32]。无论选择何种存储后端，实施健壮的缓存失效策略都是必不可少的。简单的 TTL (Time-To-Live) 是必要的，它可以防止缓存数据无限期地陈旧下去。然而，对于动态更新的内容，如新闻资讯、产品目录或市场数据，仅仅依赖 TTL 可能会导致用户获取到过时的信息。在这种情况下，应考虑采用事件驱动的方式使缓存失效。例如，当后端数据源发生变更时，可以发布一条消息到 Redis Pub/Sub 通道，缓存管理器订阅该通道并主动删除或更新相关的缓存条目，从而确保数据的新鲜度 [27]。

### 高级实践

在高级实践中，**迭代优化相似度阈值和建立反馈闭环是提升语义缓存效果的关键**。语义缓存的成功与否高度依赖于相似度阈值的设定，这个阈值并非一成不变，需要根据具体的业务领域进行精细化调整。例如，一项经验法则是：通用聊天机器人为 0.80–0.85，技术支持场景为 0.85–0.90，而法律、医疗等对准确性要求极高的领域则需要设置更高的阈值，如 0.95 以上 [27]。**开发者应在生产环境中持续监控缓存命中率、准确率和用户反馈，动态调整此阈值，以达到最佳的性能-准确性平衡** [23]。一个好的缓存系统应该具备自我完善的机制。可以收集用户对缓存回答的反馈（如点赞/点踩），并用这些反馈来定期重新训练或调整嵌入模型，或者筛选出高质量的问答对加入缓存池，形成一个正向的反馈循环 [23]。对于复杂的 Agent 系统，单一的缓存策略可能力不从心。此时，可以考虑采用**混合缓存策略**，结合多种技术的优势。例如，使用 KV Cache 来处理高频出现的固定前缀（如系统提示）[30]，使用语义缓存来处理动态的用户查询 [1]，并在更高层面使用 Agentic Plan Caching 来复用复杂的操作流程 [22]。这需要一个精心设计的缓存管理层，能够根据请求特征智能地选择最合适的缓存路径。

### 战略考量

对于技术决策者和架构师而言，战略考量则更为深远。首要问题是**成本与效果的权衡**。透明代理（如 Autocache [5]）提供了一种零配置的“开箱即用”方案，它能在不修改任何代码的情况下，自动为 API 请求注入缓存控制头，并通过分析请求内容来智能地决定缓存策略。这种方式可以在短短几次请求后迅速收回成本，对于希望快速验证缓存价值的初创公司或团队极具吸引力 [5]。然而，对于大型企业而言，它们可能需要更可控、更安全、更具定制性的解决方案。自建 GPTCache 实例或与 Portkey 这样的商业平台合作，虽然前期投入更大，但能提供对数据流动的完全掌控、更灵活的配置以及更专业的技术支持，这对于满足企业的合规和安全要求至关重要。

其次，**控制权与便利性的权衡是另一个核心战略问题**。使用像 Portkey 或 OpenAI API 内置的缓存功能，意味着将一部分控制权交给了第三方服务商。这极大地简化了运维工作，让开发者可以更专注于业务逻辑。但与此同时，这也可能牺牲了某些灵活性，并且需要信任第三方服务商的数据处理能力和安全性。自托管方案（如自行部署 GPTCache）则提供了最大的控制权，但同时也带来了更高的运维复杂度，需要团队具备相应的 DevOps 能力。决策者需要根据组织的成熟度、资源分配和技术偏好来做出选择。

最后，**投资底层优化是实现长期、稳定性能优势的关键**。对于大规模、高并发的生产系统，仅仅依赖应用层缓存是远远不够的。架构师应优先投资于底层推理框架的优化。迁移到 vLLM 或 TensorRT-LLM 等先进的推理服务器，并充分利用它们提供的高级 KV Cache 管理和 Offloading 功能，是从根本上提升系统吞吐量和降低延迟的有效途径 [16, 18]。这些底层优化能够处理好内存碎片、内存溢出和计算效率等核心问题，为上层应用提供一个坚实、高效的性能基础。这不仅是技术升级，更是对未来业务增长的前瞻性投资。

| 最佳实践类别 | 关键行动 | 目标 | 关联技术/工具 |
| --- | --- | --- | --- |
| ** 基础实践 ** | 明确缓存目标（重复类型） | 选择正确的缓存策略 | 语义缓存 vs. 精确匹配 vs. KV Cache |
|  | 选择合适的存储后端 | 保证性能、可扩展性和一致性 | Redis, Redis Stack, Milvus, PostgreSQL |
|  | 实施健壮的缓存失效策略 | 确保数据新鲜度，避免陈旧信息 | TTL, 事件驱动失效 (Redis Pub/Sub) [27] |
| ** 高级实践 ** | 迭代优化相似度阈值 | 平衡命中率与准确性 | Amazon Bedrock 三档策略 [23], Domain-specific tuning [27] |
|  | 建立反馈闭环 | 形成自我完善机制 | 用户反馈收集与应用 [23] |
|  | 采用混合缓存策略 | 发挥多种技术的协同效应 | KV Cache + 语义缓存 + Agentic Plan Caching [22] |
| ** 战略考量 ** | 评估成本效益 | 决定是否值得投资 | Break-even analysis (e.g., Autocache ROI) [5] |
|  | 权衡控制权与便利性 | 选择自建 vs. 商业服务 | Portkey vs. 自托管 GPTCache [1, 4] |
|  | 投资底层优化 | 获取长期、稳定的性能优势 | vLLM, TensorRT-LLM, LMCache [16, 18] |

总而言之，从理论到落地，Prompt Caching 的成功应用是一个系统工程。它要求开发者不仅要掌握具体的技术细节，更要具备全局视野，能够根据业务需求和长远目标，制定出合理的技术路线图和战略决策。通过遵循上述最佳实践，并结合持续的监控和迭代优化，企业可以最大限度地发挥 Prompt Caching 的潜力，构建出既高效又经济的下一代 AI Agent 系统。

## 参考文献

- [1] https://developers.llamaindex.ai/python/examples/llm/portkey/
- [4] https://github.com/run-llama/llama_index/issues/8178
- [5] https://github.com/montevive/autocache
- [9] https://arxiv.org/html/2311.04934v2
- [10] https://arxiv.org/abs/2502.07115
- [11] https://arxiv.org/html/2411.00136v1
- [15] https://arxiv.org/html/2503.17603v1
- [16] https://developer.nvidia.com/blog/how-to-reduce-kv-cache-bottlenecks-with-nvidia-dynamo/
- [17] https://developer.nvidia.com/blog/5x-faster-time-to-first-token-with-nvidia-tensorrt-llm-kv-cache-early-reuse/
- [18] https://developer.nvidia.com/blog/optimizing-qwen2-5-coder-throughput-with-nvidia-tensorrt-llm-lookahead-decoding/
- [19] https://langcopilot.com/posts/2025-11-27-best-ai-models-2025-comprehensive-comparison
- [21] https://medium.com/@michael.hannecke/llm-prompt-caching-what-you-should-know-2665d76d3d8d
- [22] https://arxiv.org/html/2506.14852v1
- [23] https://aws.amazon.com/blogs/machine-learning/reducing-hallucinations-in-llm-agents-with-a-verified-semantic-cache-using-amazon-bedrock-knowledge-bases/
- [24] https://redis.io/blog/what-is-semantic-caching/
- [25] https://medium.com/predict/semantic-caching-for-ai-agents-explained-7ebf9c64a605
- [26] https://developers.llamaindex.ai/python/examples/ingestion/redis_ingestion_pipeline/
- [27] https://uplatz.com/blog/a-solutions-architects-guide-to-caching-llm-prompt-embeddings-with-redis/
- [28] https://medium.com/accredian/rag-revolution-supercharge-query-search-with-llamaindex-bm25-and-redis-caching-efbc778cb24d
- [30] https://arxiv.org/html/2509.02121v1
- [31] https://www.aussieai.com/research/caching
- [32] https://gptcache.readthedocs.io/en/latest/usage.html
- [34] https://github.com/zilliztech/GPTCache
- [35] https://zilliz.com/blog/gptcache-langchain-strong-alliance
- [36] https://medium.com/@chatgpt-cheatsheet/supercharge-your-language-models-with-gptcache-get-faster-results-now-1519ab4d1d3d
- [39] https://blog.squeezebits.com/vllm-vs-tensorrtllm-8-kv-cache-quantization-35079
- [40] https://medium.com/@plienhar/llm-inference-series-4-kv-caching-a-deeper-look-4ba9a77746c8
- [41] https://www.vastdata.com/blog/accelerating-inference
- [42] https://github.com/run-llama/llama_index/discussions/10189


---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651037183&idx=1&sn=efaf0c2762672cb5fffd5215ce56539f&chksm=803854999274df45088820ddb490e50598b3b4babc22316e4134bfb77f01107e7b0c34bd6fd1
