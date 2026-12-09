---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY4NTQyNzE1Mw%3D%3D&mid=2247485164&idx=1&sn=557b65bd8d04308641ab73a849a4f2da&chksm=f3959652c4e21f446d43fccc5f64e10542b42a72cf7ea234723f3b2a1e0708bd7ed077b38b02"
title: "多模态湖仓解决方案：Apache Spark+Flink+Ray+Doris+RustFS+Iceberg+Paimon+Lance"
account: "品睿.数往知来"
published_at: "2026-11-29 16:14:24"
saved_at: "2026-12-01 08:32:38"
sync_id: "art_646216a5c02547509d3caded66c1c92f"
parse_status: "ok"
---

# 多模态湖仓解决方案：Apache Spark+Flink+Ray+Doris+RustFS+Iceberg+Paimon+Lance

![](附件资源/多模态湖仓解决方案：Apache%20Spark+Flink+Ray+Doris+RustFS+Iceberg+Paimon+Lance/img_1.png)

全链路解耦架构，一份数据，多引擎协同与向量检索。

**摘要**：大模型时代，企业数据同时呈现结构化、半结构化与非结构化三态并存，数据平台需要同时承接BI、实时与AI多模态负载。本文系统提出一套多模态湖仓一体方案：以RustFS（Rust原生、Apache2.0、S3兼容）为统一存储底座，Iceberg / Paimon / Lance 三种开放表格式分类承接批式、流式与 AI 多模态数据，Flink / Spark / Ray / Doris 四引擎按"延迟 × 算力 × 语义"分工，以 Iceberg REST Catalog 为**主元数据入口**（Lance 经专用 REST、Paimon 经官方桥接接入），开源嵌入模型生成向量资产、Doris 原生 ANN 承担向量检索。文中给出总体架构、关键时序与端到端可运行配置，客观评估三格式元数据统一的开源组件现状，论证不采用Hive Metastore的原因并给出替代服务选型。

**关键词**：湖仓一体；多模态数据；开放表格式；REST Catalog；Hive Metastore；向量嵌入；HNSW；实时 OLAP；AI 数据基础设施

### 目录

- 背景与动因：湖仓一体进入多模态时代
- 总体架构设计
- 存储底座与元数据统一
- 表格式层与向量嵌入模型层
- 计算层：Flink、Spark、Ray、Doris 各司其职
- 关键工作流与端到端落地代码
- 架构优势与落地建议
- 挑战与展望
- 参考文献

## 一、背景与动因：湖仓一体进入多模态时代

### 1.1 数据形态的深刻变化

大模型兴起以来，用于预训练的海量原始语料、图文音视频等二进制资产、Embedding 向量与模型产物被同时推向舞台中央。数据平台的处理对象，已经从"行与列"扩展为"表格、文档、图像、音频、视频、向量、张量"的**全谱系多模态数据**。企业中非结构化数据的体量早已超过结构化数据数倍，而传统 MPP 数仓以行列存储与 SQL 优化器为中心的设计难以承接这类**"重二进制、重语义"的数据**：Parquet 里的**BLOB 列存不动一张医学影像**，数仓的更新语义也**伺候不了亿级向量行的随机读写**。

### 1.2 从数据湖到湖仓，再到多模态湖仓

第一代数据湖以裸文件为特征，缺乏事务、质量与治理，最终沦为"数据沼泽"。2021 年 Lakehouse 论文[1]提出以开放表格式为基础、在湖上获得数仓级管理能力的新范式：Iceberg[2]成为批式湖表事实标准；流计算社区主导的 Paimon[3]将高频更新与流读能力带入湖表；面向 AI 的 Lance[4]把向量、张量与随机访问当作一等公民。湖仓一体正在从"批式湖仓"走向"流批一体 + BI 与 AI 一体"的多模态湖仓新阶段。

### 1.3 核心命题

多模态湖仓必须回答四个问题：**数据放在哪里、以什么格式管理、由谁来计算、如何统一服务**。**本文的答案是：**RustFS 统一存放、Iceberg / Paimon / Lance 分类管理、Flink / Spark / Ray / Doris 各司其职、REST Catalog 主入口全局寻址、开源 Embedding 模型生成向量资产、Doris 原生 ANN 提供向量检索服务。八件套各占一层、彼此解耦，构成一套可演进、可替换、可自主可控的完整技术栈。

## 二、总体架构设计

### 2.1 分层架构总览

架构自下而上分为七层：基础设施层、统一存储底座、多模态表格式层、统一元数据与目录层、计算引擎层、向量嵌入模型层与应用服务层，如图 1 所示。

![](附件资源/多模态湖仓解决方案：Apache%20Spark+Flink+Ray+Doris+RustFS+Iceberg+Paimon+Lance/img_2.png)

图 1　多模态湖仓一体分层总体架构（Embedding 模型为参考选型，REST Catalog 主线承载 Iceberg + Lance，Paimon 经桥接进入）多模态湖仓的本质，是"一套存储底座 + 多种开放表格式 + 多引擎计算 + 一个 REST Catalog 主入口 + 一组开源嵌入模型 + 原生向量索引"的完全解耦架构——存储只管字节，格式只管事务与语义，引擎只管计算，Catalog 只管寻址，模型只管把语义变成向量，向量检索由 Doris 原生承担。[1][16]任何一层都可以独立演进与替换，而数据本身始终只有一份。

### 2.2 选型逻辑

**其一，存算分离。**所有引擎通过 S3 协议访问 RustFS，计算节点无状态、可弹性伸缩。

**其二，格式即接口。**Iceberg / Paimon / Lance 是开放规范而非私有黑盒[2][3][4]。

**其三，引擎按负载属性分工。**Flink 以原生流图与事件时间语义承担实时入湖与低延迟加工[12]，Spark 负责确定性大吞吐批加工，Ray 负责 AI 负载与 Embedding 计算[10]，Doris 在承担 OLAP 的同时提供原生 ANN 向量检索[11][22][23]。

**其四，元数据统一。**以 Iceberg REST Catalog 规范为**主入口**（服务端可选 Gravitino、Polaris、Nessie、Lakekeeper 等[16][18]），Lance 经 Gravitino Lance REST 专用协议接入[25]，Paimon 经官方 Iceberg 兼容层桥接[19]——"主入口 + 双旁路"而非"单一入口"。为什么不用 Hive Metastore 的完整论证见 3.5 节，元数据统一的三条现实路径见 3.3 节，Paimon 桥接可行性与边界见 3.6 节。

**其五，向量嵌入走开源。**文本用 BGE-M3、图文用 CLIP / BGE-VL、音频用 Whisper 转录 + BGE-M3 嵌入、视频用 CLIP 抽帧嵌入，全部经 Ray Data 大规模生成后写入 Lance / Doris[26][27][28][33]。

## 三、存储底座与元数据统一

### 3.1 为什么对象存储决定湖仓的上限

湖仓所有表格式最终都落在对象存储的对象上：Iceberg 的数据与元数据文件、Paimon 的 LSM 文件、Lance 的分片文件，无一例外。对象存储必须提供四件事：S3 语义兼容（尤其是 PutObject/ETag 的原子提交语义）、高并发小 IO 与高吞吐大 IO 兼备、纠删码带来的低成本冗余、强一致的读写视图。对象存储的性能与可靠性上限，直接决定了整个湖仓的并发能力、数据新鲜度与成本下限。这也是湖仓阵营长期默认选择 S3 兼容协议作为统一访问面的根本原因。

### 3.2 RustFS：Rust 原生的 S3 兼容存储底座

MinIO 的开源演变轨迹使其不再适合作为新建湖仓的默认底座：**2025 年 12 月进入维护模式，2026 年 4 月归档主代码仓库，2026 年 9 月从 Docker Hub 删除官方镜像**[5]——社区版不再接收新功能、安全修复停滞、分发渠道关闭，且 AGPL-3.0 许可证对 SaaS 形态输出存在传染性约束。（维护模式与"仅源码分发"见 MinIO 官方 README 公告，镜像分发状态以 Docker Hub 官方页面为准。）

在此背景下，本方案选择 **RustFS** 作为统一存储底座[6][7]。其核心事实：使用 Rust 编写的分布式对象存储，采用商业友好的 **Apache 2.0 许可证**（无 AGPL 传染性问题）；完整兼容 S3 API，另原生支持 Swift API 与 Keystone 认证；采用纠删码（Reed-Solomon）实现数据冗余，分布式与单机模式均遵循 read-after-write 一致性模型；自带 Web 管理控制台与 K8s Helm 部署路径；2026 年发布 1.0.0 GA，核心存储引擎进入生产可用状态，已加入 NVIDIA Inception 计划并规划 RDMA/DPU 卸载等 AI 数据中心特性。

对存量 MinIO 用户的迁移路径：RustFS 提供二进制/镜像直接替换能力，兼容大部分 MinIO 数据格式，可复用现有数据盘实现快速迁移。两条已知边界需在迁移前验证：MinIO 加密过的对象无法被 RustFS 直接读取，需解密后迁移；S3 Tables 与 MinIO 磁盘格式兼容仍为预览特性。[6]

**选型结论**：对新建多模态湖仓，RustFS 以 Apache 2.0 许可消除了 AGPL 合规负担，以 Rust 内核获得无 GC 停顿的内存安全与高性能，以 GA 版本状态满足生产要求，是存储地基层当前兼顾自主可控与工程可用性的务实选择。需要客观指出的是，RustFS 相比 MinIO 仍是较年轻的项目，其长期社区活跃度与大规模生产案例需在运行中持续观察。

### 3.3 元数据统一：问题与三条现实路径

元数据若各自独立维护，会带来"三套口径、三份血缘、三份权限"的运维负担。要实现"一次注册、全局寻址"，需要把三种格式的元数据统一进同一个控制面。截至 2026 年底，开源生态的真实状态是：**尚不存在"单一协议、开箱即用、原生统一管理 Iceberg + Paimon + Lance"的 REST Catalog**。这是三种表格式在事务模型、数据文件布局、提交协议三个维度语义差异的客观结果：Iceberg 是快照式不可变文件，Paimon 是 LSM 主键表与 Changelog，Lance 是版本化的向量/张量随机访问。

值得注意的是，**"三种格式都有 REST"不等于"三者共用同一 REST"**：**Iceberg REST Catalog 是 Iceberg 官方规范的一部分**，Polaris、Gravitino、Nessie、Lakekeeper、Unity Catalog、AWS S3 Tables 均已实现[16][18][39][41]；**Paimon 自 1.0 起稳定支持自有 REST Catalog 接口（1.2 起进一步增强）**[3][31]，但它是另一套协议、与 Iceberg REST 不兼容；**Lance 遵循独立的 Lance Namespace REST 规范**[25]。

Iceberg REST 规范是当前最接近"事实标准"的候选，但收敛方向是"以 Iceberg 为中心的互操作"，而非"三格式平等统一"。可落地的现实路径有三条：

- 路径① 统一控制面 + 各格式专用协议；
- 路径② Paimon 官方 Iceberg 桥接 （代价与边界深析见 3.6 节）；
- 路径③ XTable 元数据翻译 （适合存量过渡，不支持 Lance，见 3.4.2 节）。

**落地建议**：把"完全统一的 REST Catalog"列为观察项而非落地前提；生产采用"一个元数据控制面（Iceberg REST 主入口）+ Paimon 桥接 + Lance 专用 REST"组合，当前零扩展开发即可走通。组件级现状与支持矩阵见 3.4 节。值得跟踪：Gravitino Paimon 后端讨论[31]、Gravitino Iceberg 侧 Lance 发现交付进度[25]、Paimon 自有 REST 演进[3]。

### 3.4 开源组件全景：Gravitino、XTable 与支持矩阵

#### 3.4.1 Apache Gravitino：Iceberg 生产可用，Lance 可用但发现机制不完整

Gravitino 提供统一的元数据 REST 抽象层。**Iceberg**——Iceberg REST Server 子模块提供标准 REST Catalog 服务端，元数据后端默认 memory、生产可切换 Hive / JDBC（1.3 起新增 REST 后端），存储后端支持 HDFS / S3 / OSS / GCS / ADLS，可直接生产部署[18]。**Lance**——已提供 Lance REST 服务，**Spark 侧发现插件可用**，但兼容矩阵显示 **Iceberg 侧对应的 Lance 发现机制仍在计划中**，版本组合需自行验证后再投产[25]。**Paimon**——Gravitino 侧**尚未有正式的 Paimon REST Catalog 后端**，社区仍在 GitHub Discussion #8645 中讨论[31]。

落地建议：以 Gravitino Iceberg REST 为主元数据入口（生产可用），Lance REST 作为 AI 数据资产的辅助元数据面（Spark 插件可用，Iceberg 侧发现待交付前按专用协议接入），Paimon 经自身 Iceberg 桥接进入 Gravitino Iceberg REST 服务端，从而实现三格式"逻辑统一、物理各自"。"Lance 经 Iceberg REST 统一发现"依赖 Gravitino 后续版本交付，应列为观察项而非承诺项。

#### 3.4.2 Apache XTable：跨格式互操作的开源方案

Apache XTable（孵化中）提供 Delta / Hudi / Iceberg / Paimon 之间的全向元数据转换，仅翻译元数据而不重写数据文件[30]。局限：**Lance 不在支持列表中**；跨格式桥接丢失原格式独有特性（如 hidden partitioning、LSM 增量语义）[30][32]；每张表的桥接需单独配置调度。XTable 适合存量湖仓多引擎过渡，不适合作为主元数据入口。三种格式各自服务不同负载形态，元数据统一应走"统一控制面 + 各自原生寻址"路线，而非"全表转换为同一种格式"路线。

#### 3.4.3 支持矩阵

表 3-1　三种表格式元数据统一的开源组件支持矩阵

![](附件资源/多模态湖仓解决方案：Apache%20Spark+Flink+Ray+Doris+RustFS+Iceberg+Paimon+Lance/img_3.png)

> 以 Gravitino Iceberg REST 为锚点 + Paimon 经 Iceberg 桥接 + Lance 经专用 REST，是当前零扩展开发的可行组合。

### 3.5 为什么不用 Hive Metastore 做统一管理

**结论：HMS 统一三格式存在一个致命短板与四个结构性缺陷，且"改造代价小"只对存量 Hive 生态成立，对新建湖仓恰恰不成立。**

**致命短板：Lance 没有 HMS 实现。**Lance 的 catalog 选项仅有目录式、LanceDB Cloud 与 Lance Namespace REST 三类，以 HMS 为统一管理层，Lance 必然走独立路径，"统一"在起点即落空[4][35]。

**结构性缺陷一：HMS 不理解表格式语义。**HMS 本质是 schema + location 登记簿，不参与事务协调：快照 CAS 提交、LSM 快照链、Lance 版本管理均在 HMS 之外，分支/标签、时间旅行、快照治理一概无感；而 Iceberg REST 规范将 LoadTable / Commit / CreateBranch / CreateTag 定义为一等 API[16]。

**结构性缺陷二：三个格式社区都在降级 HMS 路线。**Iceberg HiveCatalog 处于维护模式[2][38]；Paimon 主推 filesystem + REST[3]；Lance 无 HMS 选项[4]；Doris 官方建议 Iceberg 优先用 Iceberg Catalog[17]。

**结构性缺陷三：工程能力全面落后。**命名空间仅两层 vs REST 任意深度嵌套；HMS 表锁为高并发提交瓶颈 vs REST 内置乐观并发控制；权限需外挂 Ranger vs 新一代原生 RBAC；静态凭证 vs vended credentials 短时凭证[39][41]；无分支语义 vs Nessie Git 式 branch/tag[40]；Java 重单体 vs 无状态易扩展。

**结构性缺陷四：成本账错位。**新建湖仓无存量 HMS，引入即多部署一个重组件；Spark / Flink / Doris / PyIceberg 对 REST Catalog 均为原生支持，引擎侧改造成本仅数行配置[16]。

**公平边界：HMS 何时仍合理。**存量 Hive 生态团队仅引入 Iceberg / Paimon 时，HMS 是接入成本最低的过渡选项[38]；Trino/Presto 旧版对 REST 支持滞后时，HMS 兼容面最广。**选型口诀**：要管 Lance 选 Gravitino；只管 Iceberg 重安全选 Polaris / Lakekeeper；要分支治理选 Nessie；云上免运维选托管服务；存量 Hive 过渡才选 HMS。

表 3-2　统一元数据服务选型对比：HMS 与新一代 Catalog

![](附件资源/多模态湖仓解决方案：Apache%20Spark+Flink+Ray+Doris+RustFS+Iceberg+Paimon+Lance/img_4.png)

> HMS 是"登记簿"而非"事务控制面"：三格式语义均游离于 HMS 之外，且 Lance 无 HMS 实现。

### 3.6 Paimon 桥接 Iceberg：可行性与边界（现实路径②深析）

Paimon 通过  `metadata.iceberg.storage`  选项生成 Iceberg 兼容元数据是 Paimon 官方能力[19]，五种取值与适用范围如表 3-3。

表 3-3　 `metadata.iceberg.storage`  取值与适用范围

![](附件资源/多模态湖仓解决方案：Apache%20Spark+Flink+Ray+Doris+RustFS+Iceberg+Paimon+Lance/img_5.png)

 `rest-catalog`  模式允许 Paimon 在提交快照时同步向 Iceberg REST 服务端写入兼容元数据，使任何支持 Iceberg REST 的引擎（Trino、PyIceberg、Spark、Doris 等）能直接读取 Paimon 表。[19]落地需注意五条工程边界（原则级，配置与操作要点见 6.4.3 节）：

- 写入路径仍归 Paimon Iceberg 引擎只读不写桥接表，所有写入必须经 Flink / Spark 的 Paimon Connector 完成。
- merge-engine 语义有损失 隐式分区与部分 LSM 合并行为在转换时存在取舍，下游按"读时去重"处理 [20] 。
- format v3 依赖 主键表的 Deletion Vectors 与地理空间类型需 Iceberg format v3 才能完整保留。
- 同步延迟非零 每次 Paimon 快照提交触发一次 Iceberg 元数据同步，下游读取存在亚秒级延迟。
- Schema fieldId 偏移（关键） Paimon 的 fieldId 从 0 起始 ，Iceberg 从 1 起始 ，桥接转换时所有 fieldId 整体偏移 +1 [20] （见 Paimon Iceberg 兼容性文档 field id 映射小节）。跨格式读取、Schema 演进、分区演化场景下存在字段错位风险。

> **工程纪律：**桥接表的所有 Schema 变更（加列/删列/重命名/改类型）必须在 Paimon 侧执行并触发桥接元数据刷新，**严禁在 Iceberg 侧直接操作桥接表结构**；升级桥接版本前，务必在测试环境验证存量表 fieldId 映射一致性（校验方法见 6.4.3 节）。

综合而言，"Paimon 桥接 Iceberg"是官方文档背书、生产可落地的方案，本文 6.4.3 节配置即基于该能力；但 fieldId 偏移与 format v3 依赖共同构成桥接的语义边界，须纳入变更流程。

## 四、表格式层与向量嵌入模型层

本章覆盖七层架构中的"多模态表格式层"（4.1–4.4）与"向量嵌入模型层"（4.5）。

### 4.1 Apache Iceberg：通用批式湖表的事实标准

Iceberg[2]以"不可变元数据文件 + 快照"为核心机制，提供 ACID 事务、快照隔离、Schema 演进、分区演化、隐藏分区与时间旅行。Spark、Flink、Doris、Trino、StarRocks 均可原生读写，是数仓分层（ODS→DWD→DWS）、批式加工与长期归档的默认选择。

### 4.2 Apache Paimon：流式湖仓的代表

Paimon[3]源自 Flink 社区，以 LSM 树为核心结构，原生支持高频 Upsert/Delete、主键表、部分更新与聚合合并引擎，能生成 Changelog 供下游流读[14]，与 Flink 构成深度耦合的"流式湖仓"组合。

### 4.3 Lance：AI 原生的多模态格式

Lance[4]是专为 AI 设计的开放列式格式：原生向量、张量与大二进制列，随机访问性能显著优于 Parquet（部分点查负载可达一个数量级，具体以官方基准与负载形态为准），内建版本管理并支持零拷贝演化，适合训练数据集管理、特征库与 RAG 向量检索底座。

### 4.4 三种格式的协同

表 4-1　Iceberg / Paimon / Lance 能力对比

![](附件资源/多模态湖仓解决方案：Apache%20Spark+Flink+Ray+Doris+RustFS+Iceberg+Paimon+Lance/img_6.png)

> 三格式互补而非替代：Iceberg 管"稳"、Paimon 管"快"、Lance 管"智"。

### 4.5 多模态向量嵌入的开源模型选型

本方案覆盖**文本、图像、音频、视频四类基础模态**，并给出图文跨模态与音频双路径的可选方案。所列开源模型均为社区主流、许可证允许商用的模型，可作为参考选型而非强制方案；模型可按业务需要替换，但写入路径与索引参数是通用的。

#### 4.5.1 文本嵌入：BGE-M3（BAAI）

BGE-M3 是智源研究院开源的多语言嵌入模型，支持 100+ 工作语言，单条输入最长 8192 tokens，同一模型可同时产出 **dense / multi-vector / sparse** 三种检索表示[26]。dense 输出 1024 维。许可证为 MIT、允许商用。本方案文本模态默认使用 BGE-M3 dense 1024 维向量。

#### 4.5.2 图文嵌入：CLIP / OpenCLIP / BGE-VL

**OpenAI CLIP** 是图文对比学习范式的开创性模型，图像与文本编码器输出投影到同一向量空间[27]。**OpenCLIP** 是开源复刻，提供多种规模模型且自带 CLAP 音频-文本对比模型[28]。**BGE-VL** 是 BAAI 的多模态嵌入模型，支持更复杂的多模态检索任务，MIT 协议[29]。本方案图像模态推荐 OpenCLIP ViT-L/14（embed_dim = 768）为默认选项。

#### 4.5.3 音频嵌入：Whisper + BGE-M3 串联，或 CLAP

**路径 A（语义检索优先）**：Whisper[33]（推荐 large-v3）语音转写 → BGE-M3 嵌入为 1024 维向量，与文本模态共用向量空间；**路径 B（声学特征优先）**：CLAP 模型把音频片段与文本映射到同一空间，适合声学相似度检索[28]。本方案以路径 A 为主、路径 B 为辅。

#### 4.5.4 视频嵌入：抽帧 + CLIP

按固定帧率或场景切换点抽帧，每帧用 OpenCLIP 编码为 768 维向量，可再做时序池化得到整段视频全局向量。本方案推荐 Ray Data 抽帧 + OpenCLIP 编码，向量与原始帧指针一起写入 Lance。

#### 4.5.5 选型对照

表 4-2　四类基础模态 + 跨模态的开源嵌入模型参考选型（音频含双路径，图文为跨模态附加行）

![](附件资源/多模态湖仓解决方案：Apache%20Spark+Flink+Ray+Doris+RustFS+Iceberg+Paimon+Lance/img_7.png)

> 模型为参考选型，可按许可证与业务需要替换；写入路径与索引参数不依赖具体模型。

## 五、计算层：Flink、Spark、Ray、Doris 各司其职

### 5.1 Apache Flink：流式计算与 CDC 实时入湖的中枢

Flink[12][13]以"原生流图 + 状态算子 + 事件时间"为核心抽象，端到端 Exactly-Once 语义由 Checkpoint 与二阶段提交保证，RocksDB 状态后端支撑 TB 级窗口与 Join 状态。在本方案中承担三类任务：

**CDC 实时入湖**——Flink CDC 捕获 binlog/WAL，实时写入 Paimon[14]；

**流式 ETL**——订阅 ODS Changelog 实时打宽聚合；

**复杂事件处理**——事件时间窗口与 CEP 算子完成风控与实时画像。

Flink 与 Paimon 是同一社区血缘下的原生组合，构成流式湖仓的事实标准搭配；Paimon 亦支持 Spark 读写，上游实时入湖、下游批式深加工通过湖表天然解耦。

### 5.2 Apache Spark：确定性批加工的基石

Spark[8][9]以 RDD/DataFrame 抽象与 Catalyst 优化器成为批处理事实标准，AQE 支撑湖表上大规模清洗与分层加工[2]。本方案中承担确定性加工、周期 Compaction 与快照治理，以及热数据 T+1 重算对账的"修正批"。Flink 管"当下"，Spark 管"历史"。

### 5.3 Ray：AI 原生的分布式计算与向量嵌入工厂

Ray[10]提供 GPU 感知调度，Ray Data 承载大规模数据预处理，Lance 可被  `ray.data.read_lance`  直接消费并经  `streaming_split`  分配给多个训练副本[21]。Ray 承担双重角色：模型训练算力引擎 + 向量嵌入批量生成工厂——通过  `map_batches`  并行调用 BGE-M3 / OpenCLIP / Whisper，把 RustFS 上的原始多模态对象批量转换为向量，写入 Lance 与 Doris。

### 5.4 Apache Doris：湖仓查询加速器与原生向量检索

Doris[11]的 Multi-Catalog 能力可直接联邦查询 Iceberg[17]、Paimon[34]、Lance[35]、Hive 等外部湖表：谓词与投影下推、向量化执行、本地 IO 缓存，把湖上查询压到毫秒至秒级；同时承载高并发 BI 大屏与 Data API。

**Doris 自 4.0 起原生支持 ANN 向量索引**，基于 Faiss 实现 HNSW / IVF / IVF On-Disk 三种索引算法，亿级向量毫秒级 TopN，无需引入独立向量数据库。[22][23][24]

> **距离度量澄清：** `metric_type`  合法取值仅  `l2_distance`  与  `inner_product` ，**不存在 cosine 选项**。标准做法是写入前 L2 归一化、用  `inner_product`  检索——单位向量空间中内积与余弦相似度**排序一致**但**数值不等价**，业务侧若依赖相似度阈值过滤，必须先在同一套归一化约定下重新标定阈值。（本约束仅针对 Doris 侧 ANN 索引；Lance 原生索引支持 cosine，两套约定不可混淆，见 6.4.6 节。）

### 5.5 四引擎功能边界

边界按"延迟敏感度 × 负载确定性 × 数据访问模式"三维度切分：

**Flink**——延迟敏感、持续运行、精确一次语义的无界流，"实时中枢"；

**Spark**——延迟不敏感、周期调度、高吞吐的有限数据集，"批式基石"；

**Ray**——GPU、动态并行的 AI 负载，"智能引擎与嵌入工厂"；

**Doris**——高并发亚秒级在线查询，"服务引擎 + 向量服务引擎"。

工程准则：上游增量选 Flink，下游深度加工选 Spark，模型训练与向量生成选 Ray，对外服务与向量检索选 Doris。四者通过统一 Catalog 控制面实现物理数据一份、逻辑视图多份，避免 Lambda 架构"实时一套口径、离线一套口径"的顽疾。

表 5-1　Flink / Spark / Ray / Doris 四引擎功能边界与湖表适配

![](附件资源/多模态湖仓解决方案：Apache%20Spark+Flink+Ray+Doris+RustFS+Iceberg+Paimon+Lance/img_8.png)

> 四引擎通过统一 Catalog 控制面共享同一份物理数据，按"延迟 × 算力 × 语义"三维度切分边界。

## 六、关键工作流与端到端落地代码

### 6.1 实时链路时序

图 2 展示从业务库变更到实时大屏的完整时序：Flink CDC 实时写入 Paimon，Spark 周期加工进 Iceberg，Doris 联邦查询两张湖表并向 BI 提供毫秒至秒级服务。

![](附件资源/多模态湖仓解决方案：Apache%20Spark+Flink+Ray+Doris+RustFS+Iceberg+Paimon+Lance/img_9.png)

图 2　实时链路时序图：从 binlog 到实时大屏

### 6.2 多模态数据的接入与加工流程

图 3 给出全流程。三条支流分叉设计：结构化增量走 Flink + Paimon 保新鲜，确定性加工走 Spark + Iceberg 保稳定，多模态资产经 Ray 嵌入工厂后双写 Lance 与 Doris。

![](附件资源/多模态湖仓解决方案：Apache%20Spark+Flink+Ray+Doris+RustFS+Iceberg+Paimon+Lance/img_10.png)

**读路径：**应用 → 引擎 → Catalog → 表格式 → RustFS；**嵌入路径：**RustFS 原始 → Ray → 模型 → Lance / Doris（在线检索）

图 3　多模态数据接入与加工全流程（含嵌入工厂）

### 6.3 端到端落地实战：从 CDC 入湖到联邦查询（SQL 与运维命令）

#### 6.3.1 RustFS Bucket 初始化与权限隔离

```powershell
# 注册 RustFS 实例并创建分层 bucket（S3 兼容，复用 mc 客户端）
mc alias set rustfs http://rustfs.internal:9000 ${RUSTFS_AK} ${RUSTFS_SK}
mc mb rustfs/lakehouse-raw            # 原始多模态对象
mc mb rustfs/lakehouse-paimon         # Paimon 流式湖表
mc mb rustfs/lakehouse-iceberg        # Iceberg 批式湖表
mc mb rustfs/lakehouse-lance          # Lance 训练数据集
# 限定子前缀访问权限（最小化授权原则）
mc admin policy create rustfs lakehouse-rw /etc/rustfs/lakehouse-rw.json
mc admin policy attach rustfs lakehouse-rw --user flink_svc
mc admin policy attach rustfs lakehouse-rw --user spark_svc
mc admin policy attach rustfs lakehouse-rw --user doris_svc
mc admin policy attach rustfs lakehouse-rw --user ray_svc
```

#### 6.3.2 Flink SQL：CDC 实时写入 Paimon 流式湖表

```sql
-- 注册 Paimon Catalog，warehouse 指向 RustFS
-- 注意：Paimon 文件系统层 S3 参数采用 s3.* 键名[15]
CREATE CATALOG paimon_lake WITH (
  'type'                 = 'paimon',
  'warehouse'            = 's3://lakehouse-paimon/warehouse',
  's3.endpoint'          = 'http://rustfs.internal:9000',
  's3.access-key'        = '${RUSTFS_AK}',
  's3.secret-key'        = '${RUSTFS_SK}',
  's3.path.style.access' = 'true'
);
USE CATALOG paimon_lake;
CREATE DATABASE IF NOT EXISTS ods;
USE ods;
-- Paimon 主键表：LSM 结构，支持高频 Upsert 与下游流读 Changelog
CREATE TABLE ods_orders (
  order_id   BIGINT,
  user_id    BIGINT,
  amount     DECIMAL(18, 2),
  status     STRING,
  updated_at TIMESTAMP(3),
  PRIMARY KEY (order_id) NOT ENFORCED
) WITH (
  'bucket'                            = '4',
  'changelog-producer'                = 'input',
  'merge-engine'                      = 'deduplicate',
  'snapshot.num-retained.min'         = '10',
  'write-buffer-size'                 = '256 MB',
  'compaction.max-size-amplification' = '0.25'   -- 小数表示（默认 0.2）
);
-- MySQL CDC 源表
CREATE TABLE mysql_orders (
  order_id   BIGINT,
  user_id    BIGINT,
  amount     DECIMAL(18, 2),
  status     STRING,
  updated_at TIMESTAMP(3),
  PRIMARY KEY (order_id) NOT ENFORCED
) WITH (
  'connector'          = 'mysql-cdc',
  'hostname'           = 'mysql.internal',
  'port'               = '3306',
  'username'           = 'flink_cdc',
  'password'           = '${MYSQL_PWD}',
  'database-name'      = 'shop',
  'table-name'         = 'orders',
  'scan.startup.mode'  = 'initial'
);
INSERT INTO ods_orders SELECT * FROM mysql_orders;
```

▸ 整库同步推荐用 Flink CDC Pipeline YAML（自动建表 + Schema 演进）[14]

```apache
# mysql2paimon.yaml —— Flink CDC 3.x Pipeline 作业定义
source:
  type: mysql
  hostname: mysql.internal
  port: 3306
  username: flink_cdc
  password: ${MYSQL_PWD}
  tables: shop.order_\.*, shop.user_.*
  server-id: 5401-5404
sink:
  type: paimon
  catalog.properties.warehouse: s3://lakehouse-paimon/warehouse
  catalog.properties.s3.endpoint: http://rustfs.internal:9000
  catalog.properties.s3.access-key: ${RUSTFS_AK}
  catalog.properties.s3.secret-key: ${RUSTFS_SK}
pipeline:
  name: mysql_to_paimon_full_sync
  parallelism: 4
```

#### 6.3.3 Spark SQL：消费 Paimon 增量加工进 Iceberg

```apache
spark-sql \
  --packages org.apache.iceberg:iceberg-spark-runtime-3.5_2.12:1.6.1,\
org.apache.paimon:paimon-spark-3.5:0.9.0 \
  --conf spark.sql.catalog.iceberg_lake=org.apache.iceberg.spark.SparkCatalog \
  --conf spark.sql.catalog.iceberg_lake.type=rest \
  --conf spark.sql.catalog.iceberg_lake.uri=http://gravitino.internal:8080/iceberg \
  --conf spark.sql.catalog.iceberg_lake.warehouse=s3://lakehouse-iceberg/warehouse \
  --conf spark.sql.catalog.iceberg_lake.s3.endpoint=http://rustfs.internal:9000 \
  --conf spark.sql.catalog.iceberg_lake.s3.path-style-access=true \
  --conf spark.sql.catalog.iceberg_lake.s3.access-key=${RUSTFS_AK} \
  --conf spark.sql.catalog.iceberg_lake.s3.secret-key=${RUSTFS_SK} \
  --conf spark.sql.extensions=org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions \
  --conf spark.sql.catalog.paimon_lake=org.apache.paimon.spark.SparkCatalog \
  --conf spark.sql.catalog.paimon_lake.warehouse=s3://lakehouse-paimon/warehouse \
  --conf spark.sql.catalog.paimon_lake.s3.endpoint=http://rustfs.internal:9000 \
  --conf spark.sql.catalog.paimon_lake.s3.access-key=${RUSTFS_AK} \
  --conf spark.sql.catalog.paimon_lake.s3.secret-key=${RUSTFS_SK}
```

```sql
-- Iceberg 目标表：按 dt 分区
CREATE DATABASE IF NOT EXISTS iceberg_lake.dwd;
CREATE TABLE iceberg_lake.dwd.dwd_orders (
  order_id   BIGINT,
  user_id    BIGINT,
  amount     DECIMAL(18, 2),
  status     STRING,
  updated_at TIMESTAMP,
  dt         DATE
) USING iceberg
PARTITIONED BY (dt)
TBLPROPERTIES (
  'write.format.default'          = 'parquet',
  'write.target-file-size-bytes'  = '134217728',
  'write.distribution-mode'       = 'hash'
);
-- 静态分区覆写：SELECT 列表不含分区列 dt，列序与目标表非分区列一一对应
INSERT OVERWRITE iceberg_lake.dwd.dwd_orders PARTITION (dt = '${bizdate}')
SELECT o.*
FROM paimon_lake.ods.ods_orders o
  /*+ OPTIONS('scan.timestamp-millis'='${start_ts}',
              'scan.timestamp-millis-end'='${end_ts}') */
WHERE to_date(o.updated_at) = '${bizdate}';
```

#### 6.3.4 Spark SQL：Iceberg Compaction 与快照治理

```sql
-- 合并小文件（按排序策略）
CALL iceberg_lake.system.rewrite_data_files(
  table    => 'dwd.dwd_orders',
  strategy => 'sort',
  where    => "dt = '${bizdate}'",
  options  => map('target-file-size-bytes', '134217728')
);
-- 过期快照 + 清理孤儿文件
CALL iceberg_lake.system.expire_snapshots(
  table       => 'dwd.dwd_orders',
  older_than  => TIMESTAMP '2026-11-21 00:00:00',
  retain_last => 10
);
CALL iceberg_lake.system.remove_orphan_files(
  table      => 'dwd.dwd_orders',
  older_than => TIMESTAMP '2026-11-21 00:00:00'
);
```

#### 6.3.5 Doris：双 Catalog 联邦查询（Catalog 定义见 6.4.6）

```sql
-- 两个 Catalog 的完整定义见 6.4.6 节（iceberg_gravitino / paimon_rustfs）
-- 联邦查询：Iceberg 历史层 + Paimon 实时层合并口径
SELECT
  d.user_id,
  COUNT(DISTINCT COALESCE(p.order_id, d.order_id)) AS orders_cnt,
  SUM(COALESCE(p.amount, d.amount)) AS gmv
FROM iceberg_gravitino.dwd.dwd_orders d
LEFT JOIN paimon_rustfs.ods.ods_orders p
       ON d.order_id = p.order_id
      AND p.updated_at >= NOW() - INTERVAL 5 MINUTE
WHERE d.dt = CURRENT_DATE
GROUP BY d.user_id;
```

#### 6.3.6 Doris 原生向量检索：建表、建索引与混合查询

Doris 4.0+ 原生 ANN 让 RAG / 多模态语义检索无需独立向量数据库。[22][23][24]

▸ 步骤 1：创建向量表并定义 ANN 索引

```sql
CREATE TABLE doris_internal.mms.doc_vectors (
  id          BIGINT NOT NULL,
  doc_id      VARCHAR(64),
  source_uri  VARCHAR(512),   -- 指向 RustFS 原始对象，用于 RAG 召回后回读
  modality    VARCHAR(16),    -- text / image / audio / video / frame
  lang        VARCHAR(8),
  created_at  DATETIME,
  embedding   ARRAY<FLOAT> NOT NULL,
  INDEX idx_emb (embedding) USING ANN PROPERTIES (
    "index_type"      = "hnsw",
    -- metric_type 合法取值仅 l2_distance 与 inner_product，
    -- Doris 不支持 cosine：写入前 L2 归一化，用 inner_product 替代，
    -- 排序与 cosine 一致但数值不等价，阈值过滤需重新标定
    "metric_type"     = "inner_product",
    "dim"             = "1024",
    "max_degree"      = "32",
    "ef_construction" = "64",
    "quantizer"       = "sq8"
  )
) ENGINE = OLAP
DUPLICATE KEY(id)
DISTRIBUTED BY HASH(id) BUCKETS 8
PROPERTIES ("replication_num" = "3");
```

▸ 步骤 2：写入向量（由 Ray 嵌入工厂批量写入，写入前已 L2 归一化）

```cs
INSERT INTO doris_internal.mms.doc_vectors
VALUES (
  100001, 'doc_2026_001',
  's3://lakehouse-raw/docs/handbook_v3.pdf',
  'text', 'zh', NOW(),
  [0.0312, -0.0198, 0.0654, /*...1024 个归一化 float...*/ 0.0447]
);
```

▸ 步骤 3/4：向量检索与混合查询

```sql
-- score 为归一化向量的内积，排序等价 cosine 相似度，阈值需按内部约定标定
SELECT
  id, doc_id, source_uri,
  inner_product_approximate(embedding, [/* 查询向量（已归一化） */]) AS score
FROM doris_internal.mms.doc_vectors
WHERE created_at >= NOW() - INTERVAL 7 DAY
  AND lang = 'zh'
  AND modality IN ('text', 'audio_transcript')
ORDER BY score DESC
LIMIT 20;
```

▸ 步骤 5：联邦 RAG——湖表元数据 + Doris 向量召回 + RustFS 回读

```sql
WITH hits AS (
  SELECT doc_id,
         inner_product_approximate(embedding, [/* q（已归一化） */]) AS score
  FROM doris_internal.mms.doc_vectors
  WHERE modality = 'text'
  ORDER BY score DESC LIMIT 10
)
SELECT
  h.doc_id, h.score, m.title, m.author,
  m.source_uri              -- 上游 RAG 服务用此 URI 从 RustFS 拉取原始文档
FROM hits h
JOIN iceberg_gravitino.dwd.dwd_docs m ON h.doc_id = m.doc_id
ORDER BY h.score DESC;
```

### 6.4 REST Catalog 统一元数据对接

#### 6.4.1 部署 Gravitino Iceberg REST 服务端

```ini
# gravitino-iceberg-rest-server/conf/gravitino-iceberg-rest-server.conf
gravitino.iceberg-rest.catalog-backend  = jdbc
gravitino.iceberg-rest.jdbc-driver      = org.postgresql.Driver
gravitino.iceberg-rest.uri              = jdbc:postgresql://pg.internal:5432/iceberg_catalog
gravitino.iceberg-rest.jdbc-user        = gravitino
gravitino.iceberg-rest.jdbc-password    = ${PG_PWD}
gravitino.iceberg-rest.warehouse            = s3://lakehouse-iceberg/warehouse
gravitino.iceberg-rest.io-impl              = org.apache.iceberg.aws.s3.S3FileIO
gravitino.iceberg-rest.s3-endpoint          = http://rustfs.internal:9000
gravitino.iceberg-rest.s3-path-style-access = true
gravitino.iceberg-rest.s3-access-key-id     = ${RUSTFS_AK}
gravitino.iceberg-rest.s3-secret-access-key = ${RUSTFS_SK}
gravitino.iceberg-rest.s3-region            = us-east-1
```

#### 6.4.2 Spark 对接 Iceberg REST Catalog

```sql
-- 在已挂载 REST Catalog 的 spark-sql 内直接建库建表（元数据走 HTTP）
CREATE DATABASE IF NOT EXISTS iceberg_lake.dws;
CREATE TABLE iceberg_lake.dws.user_gmv_daily (
  user_id   BIGINT,
  dt        DATE,
  gmv       DECIMAL(18, 2),
  order_cnt BIGINT
) USING iceberg
PARTITIONED BY (dt);
-- 时间旅行查询（读取 24 小时前快照）
SELECT * FROM iceberg_lake.dwd.dwd_orders
TIMESTAMP AS OF CURRENT_TIMESTAMP() - INTERVAL 24 HOURS
WHERE dt = '2026-11-27' LIMIT 100;
```

#### 6.4.3 Paimon 桥接 Iceberg REST Catalog

```sql
-- Paimon 建表时声明 Iceberg REST 桥接选项
-- 注意：桥接模块的 S3 参数位于 metadata.iceberg.rest.* 命名空间[19]，
--       与 Paimon 文件系统层的 s3.* [15] 相互独立、分别配置
CREATE TABLE paimon_lake.ods.ods_users (
  user_id  BIGINT,
  uname    STRING,
  city     STRING,
  PRIMARY KEY (user_id) NOT ENFORCED
) WITH (
  'metadata.iceberg.storage'                   = 'rest-catalog',
  'metadata.iceberg.rest.uri'                  = 'http://gravitino.internal:8080/iceberg',
  'metadata.iceberg.rest.name'                 = 'paimon_bridge',
  'metadata.iceberg.rest.s3.endpoint'          = 'http://rustfs.internal:9000',
  'metadata.iceberg.rest.s3.access-key-id'     = '${RUSTFS_AK}',
  'metadata.iceberg.rest.s3.secret-access-key' = '${RUSTFS_SK}',
  -- 主键表的 Deletion Vectors 与地理类型需要 Iceberg format v3
  'metadata.iceberg.format-version'            = '3'
);
-- 也可以在 Catalog 级别为整个 Paimon Catalog 默认开启桥接
CREATE CATALOG paimon_lake WITH (
  'type'                      = 'paimon',
  'warehouse'                 = 's3://lakehouse-paimon/warehouse',
  's3.endpoint'               = 'http://rustfs.internal:9000',
  's3.access-key'             = '${RUSTFS_AK}',
  's3.secret-key'             = '${RUSTFS_SK}',
  'metadata.iceberg.storage'  = 'rest-catalog',
  'metadata.iceberg.rest.uri' = 'http://gravitino.internal:8080/iceberg'
);
```

**桥接配置操作要点**（工程边界五条——写入归 Paimon、merge-engine 读时去重、format v3 依赖、同步亚秒延迟、fieldId 偏移纪律——详见 3.6 节，此处仅列与配置直接相关的操作项）：

- 依赖对应版本  `paimon-iceberg`  模块 jar，运行时需 JDK 11+；
- 下游不支持 format v3 时降级 v2，并接受 Deletion Vectors 不可用；
- 桥接表 Schema 变更后，需在 Paimon 侧提交快照以触发桥接元数据刷新；
- 升级桥接版本前，在测试环境验证存量表 fieldId 映射一致性：

```python
# fieldId 一致性校验（PyIceberg）：断言各列 field_id 与 Paimon 侧逐一相差 +1[20]
from pyiceberg.catalog import load_catalog
tbl = load_catalog("paimon_bridge").load_table("ods.ods_users")
print([(f.name, f.field_id) for f in tbl.schema().fields])
```

#### 6.4.4 Ray + Lance：训练数据集直读与分布式喂入

```python
import os
import ray
ray.init(address="auto")
# 1) 直读 Lance 训练数据集
ds = ray.data.read_lance(
    uri="s3://lakehouse-lance/train/image_cls_v1",
    storage_options={
        "endpoint":   "http://rustfs.internal:9000",
        "access_key": os.environ["RUSTFS_AK"],
        "secret_key": os.environ["RUSTFS_SK"],
        "region":     "us-east-1",
    },
    columns=["image_bytes", "label", "augmented"],
)
# 2) 预处理
def preprocess(batch):
    batch["pixel"] = [len(b) for b in batch["image_bytes"]]
    return batch
ds = ds.map_batches(preprocess, batch_format="pyarrow")
# 3) 流式切分为 N 个互斥子流，喂入 N 个训练副本
it1, it2 = ds.streaming_split(2, equal=True)
@ray.remote(num_gpus=1)
def train(it):
    for epoch in range(10):
        for batch in it.iter_batches(batch_size=64):
            ...  # forward + backward + optimizer step
ray.get([train.remote(it1), train.remote(it2)])
```

#### 6.4.5 Ray 向量嵌入工厂：批量生成多模态向量并写 Lance 与 Doris

```python
import os, base64, json
import ray
import numpy as np
from transformers import CLIPModel, CLIPProcessor, WhisperForConditionalGeneration, WhisperProcessor
from FlagEmbedding import BGEM3FlagModel
ray.init(address="auto")
# ============ 模型 Actor：每 GPU 一个实例 ============
@ray.remote(num_gpus=1)
class EmbeddingActor:
    def __init__(self):
        self.bge = BGEM3FlagModel("BAAI/bge-m3", use_fp16=True)                 # 文本 1024 维
        self.clip = CLIPModel.from_pretrained("openai/clip-vit-large-patch14")  # 图像 768 维
        self.clip_proc = CLIPProcessor.from_pretrained("openai/clip-vit-large-patch14")
        self.whisper = WhisperForConditionalGeneration.from_pretrained("openai/whisper-large-v3")
        self.whisper_proc = WhisperProcessor.from_pretrained("openai/whisper-large-v3")
    def _l2_norm(self, v):
        v = np.asarray(v, dtype=np.float32)
        return (v / np.linalg.norm(v, axis=-1, keepdims=True)).tolist()
    def embed_text(self, texts):
        out = self.bge.encode(texts, batch_size=32, max_length=8192)
        return self._l2_norm(out["dense_vecs"])
    def embed_image(self, image_paths):
        from PIL import Image
        imgs = [Image.open(p).convert("RGB") for p in image_paths]
        inputs = self.clip_proc(images=imgs, return_tensors="pt")
        feats = self.clip.get_image_features(**inputs)
        return self._l2_norm(feats.detach().cpu().numpy())
    def embed_audio(self, audio_paths):
        # Whisper 转写 → BGE-M3 嵌入（语义检索路径 A）
        texts = []
        for p in audio_paths:
            feats = self.whisper_proc(p, return_tensors="pt").input_features
            ids = self.whisper.generate(feats)
            texts.append(self.whisper_proc.batch_decode(ids, skip_special_tokens=True)[0])
        return self.embed_text(texts), texts
# ============ Ray Data 流水线 ============
manifest = ray.data.read_parquet(
    "s3://lakehouse-paimon/ods/multimodal_manifest",
    storage_options={"endpoint": "http://rustfs.internal:9000",
                     "access_key": os.environ["RUSTFS_AK"],
                     "secret_key": os.environ["RUSTFS_SK"]}
)
actors = [EmbeddingActor.remote() for _ in range(4)]   # 按 GPU 数量扩缩
def embed_batch(batch):
    mod = batch["modality"][0]
    actor = actors[batch["id"][0] % len(actors)]   # 确定性路由（勿用跨进程不稳定的 hash()）
    if mod == "text":
        vecs = ray.get(actor.embed_text.remote(batch["text"]))
    elif mod == "image":
        vecs = ray.get(actor.embed_image.remote(batch["uri"]))
    elif mod == "audio":
        vecs, _ = ray.get(actor.embed_audio.remote(batch["uri"]))
    else:
        raise ValueError(f"Unsupported modality {mod}")
    batch["embedding"] = vecs
    return batch
embedded = manifest.map_batches(embed_batch, batch_size=32, batch_format="pyarrow")
# 双写：Lance（AI 链路）+ Doris（在线检索链路，经 Stream Load）
# 向量已在 Actor 内完成 L2 归一化，以满足 inner_product ≈ cosine 排序的前提
embedded.write_lance(
    uri="s3://lakehouse-lance/mms/vectors_v1",
    storage_options={"endpoint": "http://rustfs.internal:9000",
                     "access_key": os.environ["RUSTFS_AK"],
                     "secret_key": os.environ["RUSTFS_SK"]}
)
def write_to_doris(batch):
    rows = [{"id": int(batch["id"][i]), "doc_id": batch["doc_id"][i],
             "source_uri": batch["uri"][i], "modality": batch["modality"][i],
             "lang": batch.get("lang", ["zh"])[i],
             "embedding": batch["embedding"][i]}
            for i in range(len(batch["id"]))]
    import requests
    requests.put(
        "http://doris-fe.internal:8030/api/mms/doc_vectors/_stream_load",
        headers={"label": f"ray_emb_{batch['id'][0]}", "format": "json",
                 "strip_outer_array": "false",
                 "Authorization": "Basic " + base64.b64encode(b"user:pwd").decode()},
        data="\n".join(json.dumps(r) for r in rows))
    return batch
embedded = embedded.map_batches(write_to_doris, batch_size=100)
embedded.count()  # 触发执行
```

#### 6.4.6 Doris 对三类湖表 Catalog 的对接能力矩阵

Doris 是本方案中唯一同时具备 Iceberg / Paimon / Lance 三格式原生 Catalog 接入能力的引擎，Multi-Catalog 机制允许在同一 SQL 上下文里创建并查询三类湖表，是"统一查询服务"的天然承载点。[17][34][35][36][37]

![](附件资源/多模态湖仓解决方案：Apache%20Spark+Flink+Ray+Doris+RustFS+Iceberg+Paimon+Lance/img_11.png)

图 4　Doris 经 Multi-Catalog 抽象统一接入三类湖表下表汇总 Doris 4.x 对三类湖表、各元数据服务的支持情况[17][34][35][36][37]：

![](附件资源/多模态湖仓解决方案：Apache%20Spark+Flink+Ray+Doris+RustFS+Iceberg+Paimon+Lance/img_12.png)

> * Paimon"4.2 起可写"以 Doris 4.2 版本 Release Notes / 官方文档为最终依据（写作时点依据 VeloDB 官方博客）；Lance 全线为实验性，POC 验证后再投产。

▸ Iceberg REST / Paimon / Lance 三套 CREATE CATALOG 示例

```sql
-- Iceberg REST：对接 Gravitino（推荐主路径）
CREATE CATALOG iceberg_gravitino PROPERTIES (
  'type'                       = 'iceberg',
  'iceberg.catalog.type'       = 'rest',
  'iceberg.rest.uri'           = 'http://gravitino.internal:8080/iceberg',
  'warehouse'                  = 's3://lakehouse-iceberg/warehouse',
  's3.endpoint'                = 'http://rustfs.internal:9000',
  's3.access_key'              = '${RUSTFS_AK}',
  's3.secret_key'              = '${RUSTFS_SK}',
  's3.region'                  = 'us-east-1',
  's3.path.style.access'       = 'true',
  'iceberg.rest.security.type' = 'none'
);
-- Lakekeeper（OAuth2 场景）：Doris 对 OAuth2 尚未完整支持（官方标注 Not yet supported），
-- 短期由 FE 前置反向代理承担凭证注入，Doris 仅做内网无认证对接
CREATE CATALOG iceberg_lakekeeper PROPERTIES (
  'type'                 = 'iceberg',
  'iceberg.catalog.type' = 'rest',
  'iceberg.rest.uri'     = 'http://lakekeeper.internal:8181/catalog',
  'warehouse'            = 's3://lakehouse-iceberg/warehouse',
  's3.endpoint'          = 'http://rustfs.internal:9000',
  's3.access_key'        = '${RUSTFS_AK}',
  's3.secret_key'        = '${RUSTFS_SK}',
  's3.path.style.access' = 'true'
);
-- Paimon：直连 RustFS 文件系统，支持 Time Travel / Branch 读
CREATE CATALOG paimon_rustfs PROPERTIES (
  'type'                        = 'paimon',
  'paimon.catalog.type'         = 'filesystem',
  'warehouse'                   = 's3://lakehouse-paimon/warehouse',
  's3.endpoint'                 = 'http://rustfs.internal:9000',
  's3.access_key'               = '${RUSTFS_AK}',
  's3.secret_key'               = '${RUSTFS_SK}',
  'paimon.s3.path.style.access' = 'true'
);
SELECT * FROM paimon_rustfs.ods.ods_orders
FOR VERSION AS OF 8842          -- 快照级 Time Travel
WHERE user_id = 10023 LIMIT 10;
-- Lance：REST Namespace（Gravitino Lance REST），复用 Lance 原生向量索引
CREATE CATALOG lance_gravitino PROPERTIES (
  'type'                      = 'lance',
  'lance.catalog.type'        = 'rest',
  'lance.rest.uri'            = 'http://gravitino.internal:8080/lance',
  'lance.rest.bearer.token'   = '${LANCE_TOKEN}',
  'lance.namespace.parent'    = 'production$multimodal',
  'lance.namespace.delimiter' = '$',
  's3.endpoint'               = 'http://rustfs.internal:9000',
  's3.access_key'             = '${RUSTFS_AK}',
  's3.secret_key'             = '${RUSTFS_SK}',
  's3.path.style.access'      = 'true',
  'fs.s3.support'             = 'true'
);
-- 跨 Catalog 调用 Lance 原生 ANN 索引（无需在 Doris 内再建一份索引）
-- 注意：metric='cosine' 是 Lance 原生索引的度量参数（Lance 支持 cosine），
--       与 5.4 节 Doris ANN 的 metric_type（仅 l2_distance/inner_product）
--       是两套独立约定，不可混淆
SELECT doc_id, modality, source_uri, _distance
FROM vector_search(
  "table"        = "lance_gravitino.mms.doc_vectors",
  "column"       = "embedding",
  "query_vector" = "[0.0289, -0.0201, ...]",
  "top_k"        = "20",
  "metric"       = "cosine",
  "filter"       = "modality = 'text' AND lang = 'zh'",
  "use_index"    = "true"
)
ORDER BY _distance ASC;
```

**落地提示**：Doris 对 Iceberg REST 的 OAuth2 与  `iceberg.rest.prefix`  系列参数尚未启用，遇到需 OAuth2 或命名空间前缀的服务端建议经反向代理或服务端开关规避，并关注 Doris Roadmap（GitHub Issue #66418[37]、Iceberg REST 文档[36]）。建议 Doris 统一采用"三 Catalog 并存"策略：Iceberg 走 Gravitino REST（生产主路径，享受写回能力）；Paimon 直连 RustFS 文件系统（部署最简）；Lance 走 Gravitino Lance REST 或 Filesystem（实验性，POC 后投产）。

### 6.5 治理动作不可缺席

Iceberg 侧周期执行  `rewrite_data_files`   /   `expire_snapshots`   /   `remove_orphan_files` [2]；Paimon 侧依赖 Flink Compaction 控制 LSM 放大[3]；Lance 侧分片重写维持随机访问性能；Doris 侧定期  `BUILD INDEX`  重建 HNSW 并监控召回率[22]；Catalog 侧持续维护权限、血缘与统计信息。均由 Spark 批作业统一编排，形成"治理即代码"闭环。

## 七、架构优势与落地建议

### 7.1 核心优势

**其一**，一份数据服务所有负载。存储一份字节，经三种格式服务 BI、实时与 AI。

**其二**，流批一体天然成立。Flink + Paimon 承接热数据、Spark + Iceberg 沉淀冷数据。

**其三**，BI 与 AI 共享同一数据底座。Doris 的指标口径与 Ray 的训练样本源自同一湖表。

**其四**，REST Catalog 主入口 + 双旁路让"一次注册、全局寻址"成为现实（路径与边界见 3.3 节）[16][18]。

**其五**，向量检索不需要独立向量库。Doris 原生 ANN 让结构化过滤 + 向量检索在同一引擎内完成[22][23]。

**其六**，向量嵌入全栈开源可控。BGE-M3 / OpenCLIP / Whisper 均为商用友好许可[26][27][33]。

**其七**，RustFS 以 Apache 2.0 让存储地基自主可控且无 AGPL 合规负担[6]。

### 7.2 落地路径建议

按四期演进：

**一期**以 **Doris + Iceberg + Spark + RustFS + Gravitino REST** 起步，跑通批式湖仓与联邦查询；

**二期**引入 **Flink + Paimon** 并启用 Iceberg REST 桥接[14][19]；

**三期**引入 **Lance + Ray + Gravitino Lance REST** 建设向量资产库[21][25]；

**四期**引入**向量嵌入工厂 + Doris ANN**，向量双写 Lance 与 Doris[22][26][27]。工程细节：Catalog 选 REST 规范实现并做高可用；RustFS 容量按纠删码（如 EC 4+2）与 25GbE 网络吞吐倒推节点数；向量维度在选型阶段锁定，变更需重建索引；治理平台与湖仓同步建设。

## 八、挑战与展望

挑战真实存在：**统一 Catalog 将成为新的关键单点**，需在 JDBC 后端做好主备与容量规划[18]；Paimon 桥接的三重语义边界（merge-engine 损失、快照同步延迟、fieldId 偏移）见 3.6 节[19][20]；Gravitino 的 Paimon REST 后端仍在讨论、Iceberg 侧 Lance 发现仍在计划中[25][31]；三种格式事务边界不同，跨格式流水线只能保证最终一致；Doris ANN 的 cosine 需经归一化 + inner_product 替代，阈值须重新标定[23]；RustFS 相对 MinIO 仍是较年轻的项目（1.0 GA），大规模生产案例需持续观察[6][7]；开源嵌入模型在垂直领域可能不及定制模型，需预留 fine-tune 路径。展望未来，向量索引将进一步下推到湖表内部，AI4Data 与 Data4AI 形成闭环，跨格式互操作标准有望让多格式在元数据层彼此翻译[30][32]。

若把整套多模态湖仓比作一栋建筑：RustFS 是地基，决定这栋楼能盖多高、站得多稳；Iceberg、Paimon、Lance 是承重骨架；Flink、Spark、Ray、Doris 是楼内的水电管网与电梯系统；REST Catalog 是"地址簿与门禁"；开源嵌入模型是把语义翻译为向量的"翻译官"；Doris 原生 ANN 是"语义检索前台"。地基求稳、骨架求正、系统求活、门禁求通、翻译求准、检索求快——各层各安其位、各尽其用，多模态湖仓才能从设计图纸变成可以放心使用的生产系统。

## 参考文献

[1] Armbrust M, Ghodsi A, Xin R, Zaharia M. Lakehouse: A New Generation of Open Platforms that Unify Data Warehousing and Advanced Analytics[C]//CIDR. 2021.

[2] Apache Iceberg Documentation[EB/OL]. https://iceberg.apache.org/

[3] Apache Paimon Documentation[EB/OL]. https://paimon.apache.org/

[4] LanceDB. Lance: A Modern Open Data Format for AI[EB/OL]. https://github.com/lancedb/lance

[5] MinIO. Community Edition Maintenance Mode (2025-12), Repository Archived (2026-04), Docker Hub Images Removed (2026-09)[EB/OL]. 官方 README：https://github.com/minio/minio；镜像状态：https://hub.docker.com/r/minio/minio

[6] RustFS. High-Performance S3 Object Storage for AI & Cloud-Native (Apache 2.0)[EB/OL]. https://github.com/rustfs/rustfs

[7] RustFS. Announcing RustFS 1.0.0 GA[EB/OL]. https://rustfs.com/blog/announcing-rustfs-1-0-0-ga

[8] Apache Spark Documentation[EB/OL]. https://spark.apache.org/docs/latest/

[9] Zaharia M, et al. Resilient Distributed Datasets[C]//NSDI. 2012.

[10] Moritz P, et al. Ray: A Distributed Framework for Emerging AI Applications[C]//OSDI. 2018.

[11] Apache Doris Documentation[EB/OL]. https://doris.apache.org/

[12] Apache Flink Documentation[EB/OL]. https://flink.apache.org/

[13] Carbone P, et al. Apache Flink: Stream and Batch Processing in a Single Engine[J]. IEEE Data Engineering Bulletin, 2015.

[14] Apache Flink CDC. Paimon Pipeline Connector[EB/OL]. https://nightlies.apache.org/flink/flink-cdc-docs-release-3.5/docs/connectors/pipeline-connectors/paimon

[15] Apache Paimon. S3 Filesystem Configuration[EB/OL]. https://paimon.apache.org/docs/0.8/filesystems/s3

[16] Apache Iceberg. REST Catalog Specification[EB/OL]. https://iceberg.apache.org/docs/nightly/rest-catalog

[17] Apache Doris. Iceberg Catalog Documentation[EB/OL]. https://doris.apache.org/docs/dev/lakehouse/catalogs/iceberg-catalog

[18] Apache Gravitino. Iceberg REST Server and Catalog Backend[EB/OL]. https://gravitino.apache.org/

[19] Apache Paimon. Iceberg REST Catalog Bridging (metadata.iceberg.storage=rest-catalog)[EB/OL]. https://paimon.apache.org/docs/master/iceberg/rest-catalog

[20] Apache Paimon. Iceberg Compatibility: Format Version Support and Field ID Mapping[EB/OL]. https://paimon.apache.org/docs/master/iceberg（field id 映射小节）

[21] Ray Project. Ray Data API — read_lance and Dataset.streaming_split[EB/OL]. https://docs.ray.io/en/latest/data/api/doc/ray.data.read_lance.html

[22] Apache Doris. ANN Vector Index Management (4.x)[EB/OL]. https://doris.apache.org/zh-CN/docs/4.x/table-design/index/vector-index/index-management

[23] Apache Doris. Vector Search Overview and Distance Functions[EB/OL]. https://doris.apache.org/docs/dev/table-design/index/vector-index/overview

[24] Apache Doris. Release Notes 4.0.0 — Native Vector Index Search[EB/OL]. https://doris.apache.org/releases/v4.0/release-4.0.0

[25] Apache Gravitino. Lance REST Service Integration and Compatibility Matrix[EB/OL]. https://gravitino.apache.org/docs/latest/lance-rest-service

[26] BAAI. BGE-M3: Multi-Lingual, Multi-Functionality, Multi-Granularity Embedding (MIT)[EB/OL]. https://huggingface.co/BAAI/bge-m3

[27] OpenAI. CLIP: Learning Transferable Visual Models From Natural Language Supervision[EB/OL]. https://huggingface.co/docs/transformers/en/model_doc/clip

[28] mlfoundations. OpenCLIP (ViT-L/14 embed_dim=768; including CLAP)[EB/OL]. https://github.com/mlfoundations/open_clip

[29] BAAI. FlagEmbedding / BGE-VL: Multimodal Embedding Models[EB/OL]. https://github.com/flagopen/flagembedding

[30] Apache XTable (Incubating). Omni-Directional Interoperability across Delta, Hudi, Iceberg, Paimon[EB/OL]. https://xtable.apache.org

[31] Apache Gravitino Community. Discussion #8645: Support for Apache Paimon REST Catalog Backend[EB/OL]. https://github.com/apache/gravitino/discussions/8645

[32] Van Lightly J. Table Format Interoperability, Future or Fantasy?[EB/OL]. https://jack-vanlightly.com/blog/2024/9/26/table-format-interoperability-future-or-fantasy

[33] OpenAI. Whisper-large-v3[EB/OL]. https://huggingface.co/openai/whisper-large-v3

[34] Apache Doris. Paimon Catalog Documentation[EB/OL]. https://doris.apache.org/docs/dev/lakehouse/catalogs/paimon-catalog

[35] Apache Doris. Lance Catalog Documentation — Filesystem and REST Namespace Support[EB/OL]. https://doris.apache.org/docs/dev/lakehouse/catalogs/lance-catalog

[36] Apache Doris. Iceberg REST Catalog API — Supported Properties and Limitations (OAuth2 Not yet supported)[EB/OL]. https://doris.apache.org/docs/dev/lakehouse/metastores/iceberg-rest

[37] Apache Doris. Multi-modal Lakehouse Roadmap, GitHub Issue #66418[EB/OL]. https://github.com/apache/doris/issues/66418

[38] Apache Iceberg. Hive Catalog Maintenance Mode Notice and REST Catalog Recommendation[EB/OL]. https://iceberg.apache.org/docs/nightly/hive/

[39] Apache Polaris. Open Source Iceberg REST Catalog with RBAC and Vended Credentials[EB/OL]. https://polaris.apache.org/

[40] Project Nessie. Git-like Catalog: Branch, Tag and Multi-Table Transactions; Credential Vending[EB/OL]. https://projectnessie.org/

[41] Lakekeeper. A Lightweight Iceberg REST Catalog Written in Rust[EB/OL]. https://lakekeeper.io/

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY4NTQyNzE1Mw%3D%3D&mid=2247485164&idx=1&sn=557b65bd8d04308641ab73a849a4f2da&chksm=f3959652c4e21f446d43fccc5f64e10542b42a72cf7ea234723f3b2a1e0708bd7ed077b38b02
