---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651037114&idx=1&sn=0aae9345d5e4d423619b21fbd87f30c9&chksm=80eac4a5e2b3e87752759a78e2a43a51f18acc67090ccfaafabea209120b59773f9347db8866"
title: "AI Agent 设计模式深度解析：内存管理模式（Memory Management Pattern）"
account: "ArchSynapse AI"
published_at: "2025-12-08 09:13:14"
saved_at: "2026-11-13 12:42:08"
sync_id: "art_bd67b66b74434ae98136c95fd3aea394"
parse_status: "ok"
---

# AI Agent 设计模式深度解析：内存管理模式（Memory Management Pattern）

# AI Agent 设计模式深度解析：内存管理模式（Memory Management Pattern）

## 理论基石：认知科学启发下的记忆分层模型

![](附件资源/AI%20Agent%20设计模式深度解析：内存管理模式（Memory%20Management%20Pattern）/img_1.png)

通用型 AI Agent 的内存管理并非凭空创造的技术模块，其设计理念深刻植根于数十年的人类认知科学研究。通过模拟人类大脑处理信息的方式，先进的 Agent 内存架构得以超越简单的对话历史记录，构建出能够持续学习、适应并具备上下文感知能力的复杂心智模型 [13]。这一理论根基主要体现在对三大核心记忆系统的划分上，它们分别是短期工作记忆、长期语义记忆和情景记忆，这些概念直接映射了 ACT-R 和 Soar 等经典认知架构的核心思想 [11, 12, 33]。

**短期工作记忆（Short-Term Memory, STM）**，也常被称为**工作记忆（Working Memory）**，是 Agent 在执行当前任务时的“中央处理器” [25, 40]。它的主要功能是维持多轮交互的连贯性，承载正在进行的任务逻辑和即时信息 [23]。在工程实现上，它通常被表现为一个大小有限的滑动窗口或缓冲区，例如 LangChain 框架中的  `ConversationBufferMemory`  [34]。这个窗口内的内容是临时的，一旦任务结束或窗口溢出，信息就会被覆盖或丢弃 [25]。这种设计模拟了人类在处理复杂问题时，只能同时关注少量信息片段的限制。ACT-R 架构中对工作记忆容量的量化研究为此提供了理论支撑，该研究引入了一个名为“源激活”（source activation）的资源参数 W，它决定了 Agent 能够有效处理的信息量，并直接影响信息检索的概率和速度 [50]。

**长期记忆（Long-Term Memory, LTM）**则是 Agent 的“知识库”，负责持久化存储跨越多个会话的知识和经验 [39]。LTM 本身又可进一步细分为多个功能各异的子系统。**情景记忆（Episodic Memory）**记录的是 Agent 亲身经历过的、带有时间戳的具体事件，例如特定的对话历史、成功或失败的操作案例 [23, 44]。这使得 Agent 能够回溯过往，进行反思和总结，从而避免重复犯错。**语义记忆（Semantic Memory）**则存储了更为抽象和普适性的知识，如事实、概念、规则和用户偏好 [23, 40]。这是检索增强生成（Retrieval-Augmented Generation, RAG）技术的主要信息来源，使 Agent 能够利用外部知识库进行推理，极大地扩展了其知识边界 [20]。**程序性记忆（Procedural Memory）**编码了完成任务的步骤、流程或“技能” [23, 40]。例如，Agent 可以学习并优化执行特定任务的工作流，甚至动态修改自身的行为逻辑来适应新的情况 [40, 43]。

这些记忆系统的划分并非凭空而来，而是对 ACT-R 和 Soar 等认知架构的直接工程化映射。**ACT-R 认知架构**是一个模块化的框架，明确区分了声明性记忆（facts）和程序性记忆（skills）[12]。其声明性记忆由一系列称为“chunks”的符号化记录组成，每个 chunk 包含属性-值对，并且其被检索的概率取决于一个基于激活值的数学模型，该模型受到使用频率、时间衰减和情境激活等多种因素的影响 [15, 16]。这种基于概率的检索机制，为 AI Agent 的“遗忘”和“巩固”过程提供了计算上的依据。**Soar 架构**则以其独特的“问题空间计算模型”（PSCM）为核心，强调通过“子状态”（subgoaling）机制来处理复杂任务 [14]。当 Agent 遇到无法立即解决的问题时，它会自动创建一个新的、独立的状态分区来探索解决方案，确保主任务不受干扰 [11, 14]。这种层次化的状态管理思想，为 Agent 内存的组织和一致性维护提供了强大的理论框架。因此，对于架构师而言，理解并明确所设计 Agent 的核心记忆需求——例如，是否需要回顾详细的对话历史（情景记忆），还是需要掌握通用的知识（语义记忆），或者要不断优化自身的行动策略（程序性记忆）——是选择或设计合适内存架构的第一步，也是至关重要的一步。

| 记忆类型 | 功能描述 | 工程实现示例 | 认知架构对应 |
| --- | --- | --- | --- |
| ** 短期工作记忆 (STM) ** | 维持当前任务的连贯性，处理即时信息 [23, 25]。 | LangChain 的  `ConversationBufferMemory`  [34], MemGPT 的 "working context" [41]。 | ACT-R 的缓冲区 [16], EPIC 的工作记忆 [49]。 |
| ** 长期语义记忆 ** | 存储抽象的、普适性的知识，如事实、概念、规则 [23, 40]。 | Pinecone, Weaviate, ChromaDB 等向量数据库 [1, 20]；LangChain 的 VectorStoreRetrieverMemory [35]。 | ACT-R 的声明性记忆 (Chunks) [15], Soar 的语义记忆 (SMEM) [11]。 |
| ** 长期情景记忆 ** | 记录具体的、带时间戳的过去事件，如对话历史、操作日志 [23, 44]。 | SQLite, MongoDB, Azure Cosmos DB [22, 26]；LangChain 的  `ConversationSummaryMemory`  [34]。 | Soar 的情景记忆 (EPMEM) [11], ACT-R 的情景记忆。 |
| ** 长期程序性记忆 ** | 编码完成任务的步骤、流程或行为规则 [23, 40]。 | 动态更新的 Python 字典注入系统提示 [40]；LangMem 的 Prompt Optimizers [43]。 | ACT-R 的程序性记忆 (Production Rules) [12], Soar 的程序性记忆 [12]。 |

## 核心实现技术栈：数据库生态系统与关键组件

![](附件资源/AI%20Agent%20设计模式深度解析：内存管理模式（Memory%20Management%20Pattern）/img_2.png)

AI Agent 内存管理的理论框架最终需要通过具体的底层技术来实现。一个成熟的内存系统依赖于一个**丰富而异构**的数据库生态系统，其中不同类型的数据库根据其特性被用于存储不同类型的记忆。此外，缓存策略和压缩算法等关键技术组件也扮演着至关重要的角色，共同构成了 Agent 内存的基础设施。

向量数据库（Vector Databases）是当前实现语义记忆最主流的技术 [20, 27]。它们通过预训练的嵌入模型将文本转换为高维向量，然后利用高效的索引算法（如 FAISS）在向量空间中进行相似性搜索 [6, 20]。这种方式使得 Agent 能够理解“意思相近”的查询，即使词语完全不同。例如，查询“法国的首都是哪里？”和“告诉我巴黎是哪个国家的首都？”可以匹配到同一个答案向量 [6]。常用工具包括 Pinecone、Weaviate、ChromaDB 和 FAISS [1, 6, 34]。然而，向量数据库也存在局限性，它本质上是无结构的，难以捕捉精确的关键词匹配和严格的逻辑关系，且**检索结果的质量高度依赖于嵌入模型的质量** [20]。

为了弥补向量数据库的不足，图数据库（Graph Databases）应运而生，为处理实体间的复杂关系和进行多跳推理提供了强大的能力 [44]。Neo4j 是该领域的典型代表。通过将记忆表示为节点（entities）和边（relationships），Agent 可以执行复杂的路径查询，例如找出“Alice 的老板是谁，他又是谁的老板”。LangChain 生态中的 Mem0-Graph 就是一个实例，它将记忆建模为实体和关系构成的有向标签图，并支持基于实体的子图遍历和语义三元组匹配 [37]。同样，A-Mem 也借鉴了 Zettelkasten 笔记法，通过 LLM 自动建立双向链接，构建一个能够自我演化的知识网络 [29]。这种结构化的方法非常适合存储程序性记忆（如工作流 DAGs）和需要因果分析的情景记忆。

对于带有丰富元数据的结构化数据，关系型数据库（Relational Databases）和键值存储（Key-Value Stores）仍然是不可或缺的选择。SQLite、MongoDB 和 Azure Cosmos DB 常被用于持久化聊天记录、用户偏好、配置信息等 [22, 26]。Azure Cosmos DB 尤其被定位为统一的内存系统，能够在一个平台内处理文档、表、代码、嵌入和元数据等多种数据类型，并支持多主写入和实时变更数据捕获（CDC），确保了数据的新鲜度 [18, 26]。这种多模型的能力使其成为构建复杂 Agent 内存的理想选择。

除了持久化存储，内存缓存（In-memory Caches）在提升响应速度和降低成本方面发挥着关键作用。Redis 和 Memcached 是生产环境中广泛使用的高性能缓存层 [7]。特别是在实现语义缓存时，它们可以存储经过向量化和索引的常见问答对或结果，从而在毫秒级别内响应高频请求，显著降低对 LLM API 的调用频率 [9]。IBM 的 Larimar 系统就采用了 FAISS 索引来实现高达 92% 的语义缓存命中率，极大地提升了系统性能 [18]。

最后，一些前沿技术正在重塑内存管理的底层机制。模型特定缓存，如 Transformer 架构内部的 Key-Value Cache（KV Cache），通过重用先前计算的注意力键值对来加速推理，Meta AI 的研究表明这可以将某些负载的推理时间减少高达 50% [7]。Dynamic Memory Compression (DMC) 则是一种 retrofit 技术，它可以在不改变模型架构的情况下，自适应地决定是否合并新的 KVPs，实现了高达 16 倍的压缩率，同时保持近似无损的下游性能 [48]。Memo 模型则通过在训练过程中周期性地插入可学习的摘要令牌来学习任务驱动的内存压缩，从而在大幅减少 token 使用的同时，提升了 RL 任务的成功率和泛化能力 [47]。这些技术共同构成了一个多层次、异构化的技术栈，为构建高效、可扩展的 Agent 内存系统提供了丰富的工具箱。

## 关键设计模式：从被动缓存到主动记忆管理

![](附件资源/AI%20Agent%20设计模式深度解析：内存管理模式（Memory%20Management%20Pattern）/img_3.png)

AI Agent 内存管理的设计模式正沿着一条清晰的演进路径发展：**从最基础的被动缓存，逐步进化到能够主动创建、更新和淘汰信息的智能管理系统**。理解这些关键模式对于架构师设计出既能满足性能要求又能支持复杂智能行为的 Agent 至关重要。

最基础的模式是**提示词缓存（Prompt Caching）**。它通过哈希原始输入 prompt 来存储和重用 LLM 的响应，仅适用于完全相同的查询 [2, 5]。尽管简单，但它能带来显著的效益，例如将延迟降低高达 80%，并将输入 token 成本削减 50% 至 90% [5]。LangChain 的  `SQLiteCache`  就是一个典型的本地持久化实现，它能将 CPU 时间从 22ms 减少到 7.26ms [2]。

**语义缓存（Semantic Caching）** 是 Prompt Caching 的重大升级。它不再依赖精确的字符串匹配，而是使用句子嵌入（sentence embeddings）将查询和缓存项转换为向量，并通过计算向量间的相似度来判断是否命中 [1, 8]。这意味着即使是同义句或改写后的查询，也能触发缓存，极大地扩展了缓存的有效范围 [8]。实证性能研究表明，在用户查询与向量数据库之间引入语义缓存后，数据检索时间减少了50%。 [6]。然而，这种灵活性也带来了新的挑战，例如 LangChain 的  `RedisSemanticCache`  与 LlamaIndex 的原生缓存钩子之间曾出现过严重的兼容性问题，导致无限循环执行，这凸显了生态碎片化带来的风险 [3]。

随着 Agent 功能的复杂化，仅仅缓存 LLM 的输出已不足以应对需求。出现了更多样化的缓存模式：

- 结果缓存（Result Caching） : 存储整个 AI 操作的最终输出，适用于重复的、确定性的任务，如 FAQs 或数据转换 [7]。
- 中间计算结果缓存（Intermediate Computation Caching） : 缓存解析后的输入、转换后的表示或部分推理链，有助于加速后续步骤 [7]。
- 模型特定缓存（Model-specific Caching） : 利用 Transformer 架构内部的 KV Cache 来加速推理，Meta AI 的研究表明这可将推理时间减少高达 50% [7]。此外，像 Dynamic Memory Compression (DMC) 这样的 retrofit 技术，可以在不改变模型架构的情况下对 KV Cache 进行自适应压缩，实现高达 16 倍的压缩率而不损失性能 [48]。

然而，真正的突破在于**主动记忆管理（Active Memory Management）**。这标志着内存从一个被动的数据仓库转变为一个能够自主运作的引擎。其核心在于一套完整的生命周期管理机制：

- 整合与摘要（Consolidation & Summarization） : Agent 主动从冗长的对话或文档中提取关键信息，并进行总结，形成更紧凑的记忆表示。AgentCore Memory 的 pipeline 就是一个例子，它实现了高达 89-95% 的压缩率 [42]。Memo 模型则通过学习插入可训练的摘要令牌来压缩历史 [47]。
- 遗忘与驱逐（Forgetting & Eviction） : 设计策略来主动删除低价值或过时的信息，以防止“灾难性遗忘”。MemoryOS 使用基于热度（heat-based）的替换算法来决定何时将记忆从中期提升到长期 [28]。FLOW-RAG 则专注于有意识的遗忘 [32]。
- 智能路由与选择（Intelligent Routing & Selection） : 当 Agent 需要检索记忆时，它需要知道去哪里找以及怎么找。MIRIX 的 Active Retrieval 机制就是一个典范，它首先推断当前主题，然后从所有相关的记忆组件中检索信息 [31]。LlamaIndex 的路由器功能也体现了这一点 [34]。

这些主动管理机制的引入，使得 Agent 内存不再是静态的，而是动态演化的。它能够根据任务需求、信息的价值和时效性，智能地调整自己的内部状态，从而在有限的资源下实现最佳的性能表现。这正是通用型 AI Agent 所必需的高级智能特征。

## 高级架构范式：集成化与智能化的内存操作系统

![](附件资源/AI%20Agent%20设计模式深度解析：内存管理模式（Memory%20Management%20Pattern）/img_4.png)

随着 Agent 应用的日益复杂，单一的数据库或简单的缓存模式已无法满足其对知识持久化、结构化和智能管理的需求。为此，业界涌现出一批高级内存架构范式，它们试图将多种数据库和管理策略集成在一个统一的“操作系统”中，赋予 Agent 更强大的记忆能力和自我演化能力。

**MemGPT** 是这一领域的开创性工作之一，它巧妙地将计算机操作系统中的内存管理概念引入 Agent 内存 [17]。它提出了一个两层架构：**主内存（Main Memory）** 类似于 RAM，是 Agent 进行快速、实时交互的高速缓存；而 **外部内存（External Memory）** 则类似于磁盘，用于归档海量的历史信息 [17]。Agent 的 LLM 核心能够自主地在两个层级之间移动信息，例如在任务结束后将非关键信息“交换”到外部内存，或在需要时将其“分页”回主内存。这种机制有效地打破了固定上下文窗口的限制，让 Agent 拥有了理论上近乎无限的记忆潜力。

另一个重要的范式是 **MemoryOS**，它提供了一个更为精细的四模块内存操作系统 [28]。其核心是一个三层存储架构：

- 短时记忆（STM） : 一个固定长度的先进先出（FIFO）队列，保存最近的对话页面 [28]。
- 中时记忆（MTM） : 采用分段页式管理，通过语义和关键词相似度阈值来组织页面 [28]。
- 长时个人记忆（LPM） : 包含用户和 Agent 的人格档案，以及动态演变的特质 [28]。

MemoryOS 设计了一套复杂的更新策略，例如从 STM 到 MTM 的转移遵循对话链 FIFO 规则，而从 MTM 到 LPM 的转移则采用基于“热度”（heat = α·retrieval_count + β·page_count + γ·time_decay）的替换算法，综合考虑了访问频率、页面数量和时间衰减三个因素 [28]。这种精细化的管理策略使其在 LoCoMo 等基准测试中取得了显著优于基线模型的性能 [28]。

**MIRIX** 则从 Agent 的任务分解和协作角度出发，构建了一个模块化的多 Agent 内存系统 [31]。它将记忆划分为六种功能明确的组件：核心记忆（Persona/Preferences）、情景记忆（Events）、语义记忆（Concepts）、程序性记忆（Workflows）、资源记忆（Documents）和知识库（Credentials）。这六个组件由专门的“记忆管理者”代理进行协调，而 Meta Memory Manager 则负责顶层的路由和调度。MIRIX 的核心创新在于其 **主动检索（Active Retrieval）** 机制：在执行任务前，Agent 会先推断当前的主题，然后从所有相关的记忆组件中检索信息并注入到系统提示中 [31]。这种前瞻性的检索策略极大地提高了检索的相关性和准确性，在 LoCoMo 数据集上达到了 85.38% 的整体准确率 [31]。

相比之下，**A-Mem** 则从知识组织的角度进行了大胆创新，它借鉴了 Zettelkasten 笔记法的思想 [29]。在 A-Mem 中，每个新记忆都被视为一个原子化的笔记，包含丰富的结构化属性（如上下文、关键词、标签）和密集的嵌入向量。更重要的是，它通过 LLM 自动建立笔记之间的双向链接，从而构建一个动态演化的知识网络。这种设计使得记忆不再是孤立的条目，而是相互关联、能够自我生长的有机体。实验证明，A-Mem 在多跳推理等复杂任务上表现出色，其 F1 分数远超 MemGPT 等基线模型，同时 token 使用量却大幅降低 [29]。

这些高级架构虽然在具体实现上各不相同，但都体现了几个共同的趋势：

- 分层与模块化 : 将内存划分为不同层级或功能模块，以适应不同的访问频率、持久性和成本要求。
- 主动管理 : 引入智能的更新、检索和驱逐策略，而非被动存储。
- 异构集成 : 结合向量、图、关系型等多种数据库的优势，构建一个统一的内存后端。
- 知识网络化 : 不再将记忆视为扁平列表，而是构建实体间的关系网络，以支持更深层次的推理。

这些范式为构建真正具备长期记忆和持续学习能力的通用型 AI Agent 提供了蓝图。

| 架构范式 | 核心理念 | 主要创新点 | 适用场景 |
| --- | --- | --- | --- |
| ** MemGPT ** | 操作系统内存管理类比 [17] | 主内存 (RAM-like) vs. 外部内存 (Disk-like) 的分层架构，支持信息的自主 paging/swapping。 | 需要突破固定上下文窗口限制的 Agent。 |
| ** MemoryOS ** | 四模块内存操作系统 [28] | 三层存储架构 (STM/MTM/LPM)，基于热度的复杂替换算法，对话链管理。 | 对记忆组织和检索效率有较高要求的复杂对话 Agent。 |
| ** MIRIX ** | 模块化多 Agent 协作 [31] | 六种功能记忆组件 (Core/Episodic/Semantic/etc.)，专用记忆管理者，主动检索 (Active Retrieval)。 | 需要处理多种类型信息、协同工作的多 Agent 系统。 |
| ** A-Mem ** | Zettelkasten 笔记法 [29] | 原子化笔记，结构化属性，双向链接，动态演化的知识网络。 | 需要进行复杂多跳推理和知识发现的 Agent。 |

## 工程实践与战略权衡：构建高效能 Agent 内存系统

![](附件资源/AI%20Agent%20设计模式深度解析：内存管理模式（Memory%20Management%20Pattern）/img_5.png)

对于开发者和架构师而言，选择或设计合适的 AI Agent 内存系统是一项充满挑战的战略决策。不存在一种放之四海而皆准的“最优解”，最佳实践往往是在深入理解各种技术权衡的基础上，构建一个灵活、可插拔且针对具体应用场景优化的分层混合架构。

当前的最佳实践是采纳一个**分层混合架构**，它至少应包含以下三个层次：

- L1: 工作内存 (Working Memory) : 这是最高速的一层，通常位于易失性内存中（如 Python 的  `deque`  或字典），用于承载当前任务的临时上下文 [22]。其大小受限于 Agent 的“注意力”宽度，即一次能处理的信息量。
- L2: 语义缓存 (Semantic Cache) : 位于 L1 和 L3 之间，通常是分布式的内存数据库（如 Redis 或 Memcached）[7]。它存储经过向量化和索引的常见问答对或操作结果，用于快速响应高频、语义相似的请求，是降低延迟和 API 成本的关键 [9]。
- L3: 长期外部存储 (Long-Term External Storage) : 这是最持久、容量最大的一层，通常包含一个或多个持久化数据库。一个健壮的 L3 层应该是一个异构集合，例如一个向量数据库（用于语义记忆）、一个图数据库（用于关系记忆）和一个关系型数据库（用于结构化记忆）[26, 30]。这个层次定义了 Agent 的知识边界和长期学习能力。

在构建这样的系统时，架构师必须清醒地认识到一系列内在的权衡：

- 一致性 vs. 性能 : 实时更新索引至关重要，尤其是在知识库频繁变化的场景下。IBM Larimar 系统通过 Kafka-based CDC 实现实时索引更新，保证 为了成功实施，我们提出以下可操作的建议：

- 从简单开始，逐步迭代 : 对于大多数项目，可以从一个两级架构起步：工作内存 + 向量数据库 RAG。在此基础上，逐步引入语义缓存和更精细的记忆管理策略，避免一开始就陷入过度设计的陷阱。
- 拥抱混合方法 : 明确你的 Agent 需要回答不同类型的问题，并为其分配最适合的存储后端。例如，“巴黎的首都是哪里？”适合语义记忆（向量数据库）；“我上周三问过你什么问题？”适合情景记忆（带时间戳的关系型数据库）；“请按顺序列出安装 Python 的步骤。”则适合程序性记忆（图数据库或结构化文本）。
- 投资于记忆的“质量”而非仅仅是“数量” : 记忆的价值在于其准确性和相关性。建立一套机制来过滤、去噪、摘要和验证新进入的记忆至关重要。AgentCore Memory 的压缩和版本控制策略 [42] 是一个很好的范例，它通过提取和合并来提高记忆密度和质量。
- 关注关键性能指标（KPIs） : 监控缓存命中率（Cache Hit Rate）是衡量记忆系统效率的核心指标，通常被认为是最重要的 KPI 之一 [9]。同时，也要密切监控 token 成本、延迟和最终的任务成功率，以便全面评估系统的表现。
- 设计可插拔的内存模块 : 将内存管理作为一个独立的、可交换的模块来设计。这样做的好处是，可以在不影响核心业务逻辑的情况下，轻松尝试不同的内存策略或数据库后端，这对于实验、迭代和长期维护都极为有利 [34]。

总而言之，AI Agent 的内存管理是一个充满活力且快速发展的领域。对于寻求构建先进 Agent 的团队来说，深刻理解其背后的认知科学原理，并掌握分层、混合、智能化的实现模式，将是取得成功的关键。未来的挑战在于标准化缺失、评估基准不足以及在因果和反事实推理方面的局限，这些都是推动该领域继续向前发展的关键方向。

## References

- [1] 指南：使用 GPT 缓存与 LangChain 和 LlamaIndex 为 LLM 构建语义缓存以加速推理 ：https://www.e2enetworks.com/blog/guide-to-using-gpt-cache-with-langchain-and-llamaindex-the-semantic-cache-for-llms-to-speed-up-inferencing
- [2] 实现 LangChain 中的提示缓存 ：https://www.ibm.com/think/tutorials/implement-prompt-caching-langchain
- [3] GitHub Issue：LlamaIndex 语义缓存无限循环 ：https://github.com/run-llama/llama_index/issues/10645
- [5] 什么是提示缓存？它如何降低 LLM 成本？ ：https://labs.adaline.ai/p/what-is-prompt-caching-how-can-product
- [6] 使用 Chroma 向量数据库实现语义缓存 ：https://huggingface.co/learn/cookbook/en/semantic_cache_chroma_vector_database
- [7] 智能体 AI 缓存策略如何显著提升响应速度？ ：https://www.getmonetizely.com/articles/how-can-agentic-ai-caching-strategies-drastically-improve-response-times
- [8] LLM 缓存：你忽视的秘密武器 ：https://mrmaheshrajput.medium.com/llm-cache-the-secret-weapon-youre-overlooking-a26b6ddab7cc
- [9] 理解多智能体 GenAI 系统中的延迟 ：https://medium.com/@raj-srivastava/understanding-latency-in-multi-agent-genai-systems-1000dd34f6c4
- [11] Soar（认知架构）– 维基百科 ：https://en.wikipedia.org/wiki/Soar_(cognitive_architecture)
- [12] 认知架构 – ScienceDirect 主题 ：https://www.sciencedirect.com/topics/computer-science/cognitive-architecture
- [14] Soar 作为智能体架构的简介 ：https://www.researchgate.net/publication/228398068_An_introduction_to_Soar_as_an_agent_architecture
- [15] ACT-R：人类认知理论 ：https://wires.onlinelibrary.wiley.com/doi/abs/10.1002/wcs.1488
- [16] ACT-R 架构：从认知建模到现实应用 ：https://www.linkedin.com/pulse/act-r-architecture-from-cognitive-modeling-real-world-ankit-kashyap-ozzve
- [17] 推进智能体记忆：LLM 智能体中现代内存管理架构综述 ：https://vinithavn.medium.com/advancing-agentic-memory-an-overview-of-modern-memory-management-architectures-in-llm-agents-8df87b0da58f
- [18] 增强型 LLM 构建高效智能体 ：https://empathyfirstmedia.com/augmented-llms-for-building-effective-agents/
- [20] 为 LLM 智能体增强长期记忆 ：https://www.rohan-paul.com/p/augmenting-llm-agents-with-long-term
- [22] 长期 AI 智能体行为的内存架构 ：https://www.gocodeo.com/post/memory-architectures-for-long-term-ai-agent-behavior
- [23] AI 智能体内存系统 ：https://www.falkordb.com/blog/ai-agents-memory-systems/
- [25] 第 108 期：AI 智能体中的内存 ：https://mlpills.substack.com/p/issue-108-memory-in-ai-agents
- [26] Azure Cosmos DB 中的 AI 智能体 ：https://learn.microsoft.com/en-us/azure/cosmos-db/ai-agents
- [27] 智能体 AI 系统中内存管理范式的综述 ：https://arxiv.org/html/2402.01763v3
- [28] MemoryOS：面向 LLM 智能体的分层内存操作系统 ：https://arxiv.org/html/2506.06326v1
- [29] A-Mem：基于 Zettelkasten 链接的原子化记忆系统 ：https://arxiv.org/html/2502.12110v1
- [30] LangMem：具备自演化知识图谱的 LLM 长期记忆 ：https://arxiv.org/html/2507.19254v1
- [31] MIRIX：具备主动检索能力的模块化多智能体内存系统 ：https://arxiv.org/html/2507.07957v1
- [32] FLOW-RAG：在检索增强生成中实现有意识的遗忘 ：https://arxiv.org/html/2505.00675v2
- [33] 面向未来的认知架构：智能体 AI 系统中内存管理范式的全面综述 ：https://www.authorea.com/users/868916/articles/1324874-cognitive-architectures-for-tomorrow-a-comprehensive-survey-of-memory-management-paradigms-in-agentic-ai-systems
- [34] 顶级智能体框架：LangChain、LlamaIndex、AutoGen 与 CrewAI ：https://www.techaheadcorp.com/blog/top-agent-frameworks/
- [35] LlamaIndex 与 LangChain：该用哪一个？ ：https://www.zenml.io/blog/llamaindex-vs-langchain
- [37] Mem0-Graph：LLM 智能体的图结构内存 ：https://arxiv.org/html/2504.19413v1
- [38] 最佳向量数据库（面向 AI 应用） ：https://www.cake.ai/blog/best-vector-databases?hs_amp=true
- [39] AI 智能体的增强型记忆学习 ：https://www.ema.co/additional-blogs/addition-blogs/ai-agents-memory-enhanced-learning
- [40] 构建具备记忆系统的 AI 智能体：LLM 的认知架构 ：https://bluetickconsultants.medium.com/building-ai-agents-with-memory-systems-cognitive-architectures-for-llms-176d17e642e7
- [41] 智能体记忆：AI 智能体如何记住信息 ：https://www.mongodb.com/resources/basics/artificial-intelligence/agent-memory
- [42] 构建更智能的 AI 智能体：AgentCore 长期记忆深度解析 ：https://aws.amazon.com/blogs/machine-learning/building-smarter-ai-agents-agentcore-long-term-memory-deep-dive/
- [43] LangMem 概念指南 ：https://langchain-ai.github.io/langmem/concepts/conceptual_guide/
- [44] 构建真正具备记忆能力的 AI 智能体：内存架构深度解析 ：https://pub.towardsai.net/building-ai-agents-that-actually-remember-a-deep-dive-into-memory-architectures-db79a15dba70
- [47] Memo：面向强化学习智能体的任务驱动型内存压缩 ：https://arxiv.org/html/2510.19732v1
- [48] 动态内存压缩 – NVIDIA 开发者博客 ：https://developer.nvidia.com/blog/dynamic-memory-compression/
- [49] EPIC 认知架构 ：https://web.eecs.umich.edu/~kieras/epic.html
- [50] 源激活与工作记忆中的个体差异 ：https://pmc.ncbi.nlm.nih.gov/articles/PMC2597812/

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651037114&idx=1&sn=0aae9345d5e4d423619b21fbd87f30c9&chksm=80eac4a5e2b3e87752759a78e2a43a51f18acc67090ccfaafabea209120b59773f9347db8866
