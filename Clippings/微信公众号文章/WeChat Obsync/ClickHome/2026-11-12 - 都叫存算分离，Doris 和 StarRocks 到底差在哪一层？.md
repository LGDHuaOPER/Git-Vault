---
source_url: "https://mp.weixin.qq.com/s?__biz=MzkwNjIwNTg4MA%3D%3D&mid=2247484344&idx=1&sn=9ec8c294aeaa76b81faf530cbc437f4c&chksm=c1bb0ca0afd0b3a6c57a4eb0910e59d794737cb8c38dec5e21e9b8734b65d89f4e4e8951d141"
title: "都叫存算分离，Doris 和 StarRocks 到底差在哪一层？"
account: "ClickHome"
published_at: "2026-11-12 09:17:17"
saved_at: "2026-11-12 13:11:51"
sync_id: "art_7e51dd65c6ea4f4ab5a3f887abc3b3d5"
parse_status: "ok"
---

# 都叫存算分离，Doris 和 StarRocks 到底差在哪一层？

Apache Doris 和 StarRocks 都提供了原生内部表的存算分离形态。很多团队选型时只比到“支不支持”，很少往下问“怎么实现”。这一篇把两者的实现机制放在一起对了一遍，看哪些地方用的是同一套做法，哪些地方是真正的设计分歧。

先把范围说清楚。这篇只讨论两者的内部表存算分离，不涉及通过 External Catalog 查询 Hive、Iceberg、Hudi、Paimon 等外部表的联邦查询；版本以3.x/4.x 公开社区版架构和截至 2026 年的官方文档为基础，具体参数以实际部署版本为准。

📌 本文看点

01

同一范式，两套控制面，分歧究竟在哪一层

02

Compaction 的真实代价，请求费用与写放大

03

选型建议与 12 项上线检查清单

**01**SAME PARADIGM

### 同一范式，不同的控制面

先说相同点。两者的**存算分离**遵循同一套范式。

对象存储或 HDFS 保存权威数据

计算节点只保留可丢失的本地缓存和运行时状态

数据按 Partition、Tablet、Rowset、Segment 组织

新数据和 Compaction 输出先生成不可变文件，再发布新版本

计算资源独立扩缩容，不需要随计算节点迁移数据

但在控制面上，两者走了不同的路线。先看图，细节在后面两章展开。

**StarRocks Shared-data**

以 FE + CN 为主。FE 管理 SQL 元数据、事务、可见版本、调度和 Publish；Tablet 各版本元数据与 Segment 位于共享存储。

**Doris Cloud Mode**

FE 之外增加了 Meta Service、FoundationDB 和 Recycler。FE 管 SQL 层元数据，Meta Service + FDB 管数据层事务与 Tablet/Rowset 元数据，Recycler 独立回收对象文件。

### 「StarRocks 更接近 FE 驱动的版本发布体系；Doris 更接近由 Meta Service + FoundationDB 驱动的数据元数据事务体系。」

读后面章节前，先统一几个术语。后面说的“无状态计算节点”，意思是节点丢失只影响任务进度和缓存命中率，不应造成已提交数据丢失。

| 术语 | 含义 |
| --- | --- |
| Partition | 表的一级数据裁剪和生命周期管理单元，常按时间划分 |
| Tablet | Partition 内按分桶规则拆出的并行存储与调度单元 |
| Rowset | 一次导入或一次 Compaction 在某个 Tablet 中产生的数据集合 |
| Segment | Rowset 中实际保存列数据和索引的不可变文件 |
| Visible Version | 查询当前能读取的 Tablet/Partition 版本 |
| Publish | 将已持久化数据文件纳入新可见版本的过程 |
| Data/File Cache | CN/BE 本地 SSD 上的远端文件缓存，不是权威副本 |
| Query Cache | per-tablet 聚合中间结果缓存，必须校验 Tablet 版本 |
| Compaction | 将多个小 Rowset/Segment 合并成更少大文件，并生成新版本 |

**02**STARROCKS

### StarRocks Shared-data，版本发布由 FE 驱动

StarRocks Shared-data 的公开部署拓扑以 FE + CN 为主。FE 是控制面中枢，CN 只负责计算和缓存。

**客户端**

客户端 / BI / ETL

**▼**　SQL 请求

**FE 集群（控制面）**

FE Leader / Follower / Observer

Catalog / Schema / 权限

BDB JE + Edit Log

事务 / Commit / Publish Version

Tablet / Compaction 调度

**▼**　执行计划与后台任务

**计算层（一个或多个 Warehouse）**

CN

MPP 引擎 + Data Cache（本地 SSD）

CN

MPP 引擎 + Data Cache（本地 SSD）

**⇅**　GET / PUT

**共享存储层（Storage Volume）**

🗄 S3 / OSS / COS / GCS / Azure Blob / MinIO / HDFS

Segment / 索引文件

Tablet 各版本 Metadata / Rowset 列表 / DelVector

StarRocks Shared-data 架构示意

元数据分两层。FE 控制面元数据（库表、权限、事务状态、可见版本，经 Image、BDB JE 和 Edit Log 持久化复制），以及Lake Tablet 版本元数据（Tablet 版本引用哪些 Rowset/Segment、主键表的 DelVector，以版本化 Metadata 文件存放在共享存储）。

一次写入从提交到查询可见，走的是这条路。

FE 创建事务 PREPARE

▼

CN 按 Partition / Bucket 分发数据

▼

MemTable Flush 为 Rowset / Segment

▼

Segment、索引和 Txn Log 写入共享存储

▼

FE Commit 事务 → Publish 新 Tablet Metadata

▼

事务 VISIBLE，新版本可被查询读取

写入与可见性流程

Publish 之前，数据会经历四个状态。

| 状态 | 含义 | 查询可见 |
| --- | --- | --- |
| PREPARE | FE 已记录事务，数据可能尚未写完 | 否 |
| WRITE | CN 正在生成或上传文件 | 否 |
| COMMITTED | 数据已可靠写入，但新版本尚未 Publish | 否 |
| VISIBLE | 新 Tablet Metadata 已发布 | 是 |

查询路径同样由版本元数据主导。查询不会把 CN 本地缓存和 S3 数据当成两套数据做 UNION，权威输入由可见版本引用的 Rowset/Segment 决定，Data Cache 只是远端文件的缓存副本。CN 依次尝试本地 Data Cache、Peer Cache（启用 Cache Sharing 时）和共享存储；Query Cache 则保存 per-tablet 聚合中间结果，必须校验 Tablet 版本，append-only 场景下才能将旧版本缓存与新版本增量合并。

**03**DORIS

### Doris Cloud Mode，Meta Service + FDB 的事务体系

Doris Cloud Mode 把数据层元数据独立了出去，分工是FE 管 SQL 层，Meta Service + FoundationDB 管数据层，Recycler 负责异步回收。

**客户端**

客户端 / BI / ETL

**▼**　SQL 请求

**FE 集群（SQL 层）**

FE Master / Follower / Observer

SQL 层元数据 / Planner

Database / Table / Schema / 权限

**⇅**　事务和数据层元数据　｜　**▼**　执行计划

**数据元数据层**

Meta Service

无状态、可水平扩展

FoundationDB

事务 / Tablet / Rowset Metadata

Recycler

异步垃圾回收

**▼**　执行计划（计算层按 Compute Group 划分）

**计算层**

Compute Group A

Stateless BE × 2

Compute Group B

Stateless BE（MPP + File Cache）

**⇅**　GET / PUT（元数据经 Meta Service 读写）

**共享存储层（Storage Vault）**

🗄 S3 / OSS / COS / OBS / MinIO / HDFS / Ceph

Segment / 倒排索引等数据文件

**▼**　Recycler 删除过期对象

Doris Cloud Mode 架构示意

Doris 把元数据拆成两个持久化域。FE/BDB JE 管库表 Schema、权限和 SQL 层任务；Meta Service 无状态、可水平扩展，借助 FoundationDB 的事务能力原子更新导入事务、Tablet 和 Rowset 元数据。数据文件格式两边差别不大，分歧出在数据层事务和元数据的权威落点上。

写入流程是这五步。

FE 解析导入并生成执行计划

▼

Meta Service 开启事务

▼

BE 构建 MemTable / Rowset / Segment，上传 Storage Vault

▼

BE 向 Meta Service 提交 Rowset 信息

▼

FoundationDB 原子提交事务，新版本可见

Doris 写入路径

读取顺序是本地 File Cache → 其他 BE 的 Peer Cache → 共享存储。Doris File Cache 提供多队列 LRU、TTL、预热和 Peer Cache Read，还可以对 Compaction 输出采用差异化策略，比如 Cumulative Compaction 保留热点输出，Base Compaction 避免冷数据污染缓存。

无用对象的回收由 Recycler 异步完成。元数据先标记待删除，Recycler 扫描 recycle KV，先删 Segment 等对象，再清理对应的元数据 KV。发布路径不同步逐个删除旧对象，避免拖慢 Publish。

**04**COMPARISON

### 关键差异对照

前面散在各章的差异点，收进下面这张表，可以收藏备查。

| 维度 | StarRocks Shared-data | Doris Cloud Mode |
| --- | --- | --- |
| SQL 入口 | FE | FE |
| 计算节点 | CN | Stateless BE，组成 Compute Group |
| SQL 层元数据 | FE / BDB JE | FE / BDB JE |
| Tablet/Rowset 元数据 | 版本化 Tablet Metadata 位于共享存储，FE 管理事务及可见版本 | Meta Service 管理并持久化到 FoundationDB |
| 事务中心 | FE 协调 Commit / Publish | Meta Service + FoundationDB |
| 权威数据文件 | Storage Volume 中的 Segment / 索引 | Storage Vault 中的 Segment / 索引 |
| 资源隔离 | Warehouse / 资源组 | Compute Group |
| 本地缓存 | Data Cache、Cache Sharing、预热 | File Cache、Peer Cache、预热、多队列 LRU |
| Compaction | FE 选择与调度，CN 执行并 Publish | BE 执行，Meta Service/FDB 更新元数据 |
| 垃圾回收 | Vacuum | 独立 Recycler |
| 外部元数据依赖 | 无强制独立 FoundationDB 层 | 需要 Meta Service 和 FoundationDB |
| 运维复杂度 | 组件相对少 | 组件更多，数据层事务职责更独立 |
| 共同瓶颈 | 小事务、过多 Tablet、低缓存命中、S3 请求成本、Compaction 写放大，两者相同 |  |

**05**COMPACTION

### Compaction 为什么不破坏“无状态”

做法是 Compaction 全程用**Copy-on-Write**，不做原地覆盖。“无状态”能成立，靠的就是这一点。

可见版本 V10（R1 + R2 + R3 + R4）

▼

CN/BE 本地执行 Merge / Sort / Aggregate

▼

生成新 Rowset C，写入共享存储

▼

发布 V11 Metadata，等待旧查询结束和版本保留期

▼

Vacuum / Recycler 删除 R1～R4

Compaction 的 Copy-on-Write 流程

“本地 Compaction”只表示 CPU、内存计算和必要的临时 Spill 发生在计算节点；任务调度、输入读取（本地缓存 / Peer Cache / 共享存储）和新版本发布，仍分别由 FE 或 Meta Service 协调。计算节点故障时，各阶段的结果都可预期。

| 故障时点 | 结果 |
| --- | --- |
| 尚未上传新 Segment | 临时输出丢失，旧版本继续可读，任务可重试 |
| 只上传了部分文件 | 新版本未发布、不可见；无引用对象后续回收 |
| 已上传但未 Commit | 旧版本继续可见；事务失败或超时后重试 |
| 已 Commit 但未 Publish | 保留 COMMITTED 状态，由其他计算节点从共享存储继续 Publish |
| Publish 已完成但响应丢失 | 根据 Txn ID、基础版本和目标版本检查或幂等重试 |

Compaction 期间，输入 Rowset 一直可见，输出 Rowset 在 Publish 前始终不可见。因此Compaction 拖慢的通常是查询性能，业务数据的可见性不受影响。

**06**REAL COST

### 对象存储 Compaction 的真实代价

Compaction 的 I/O 一点都没少，只是从本地磁盘挪到了对象存储，GET/Range GET、PUT/Multipart Upload、HEAD/LIST、延迟 DELETE，外加 CN/BE 与对象存储之间的网络流量。

算一笔账。假设一次 Compaction 输入 100 个 10 MB Rowset，输出约 1 GB Rowset。

...text

无缓存时的远端读取量 ≈ 1 GB

远端写入量　　　　　 ≈ 1 GB

GET/HEAD 数　　　　 ≈ 输入文件、索引和元数据对象数

PUT 数　　　　　　　 ≈ 输出 Segment、索引、Txn Log、Metadata 数

DELETE 数　　　　　 ≈ 旧对象数，通常延迟执行

如果同一批数据经历 10 MB → 100 MB → 1 GB → 10 GB 的多级合并，同一字节会被反复读写，产生**Compaction 写放大**。对象存储吞吐并不低，**单请求延迟高、不适合海量小随机 I/O**，大规模系统得把小而频繁的请求组织成大而并行的批次。

**07**PRACTICES

### 大规模生产部署的八个常见做法

下面八条做法不挑系统，两边都用得上。

1. 在入口合并微批

Kafka/Flink/Routine Load 按时间或数据量攒批，使用 Group Commit，让单次导入生成更大的 Rowset。先把事务数降下来，只靠加 Compaction 线程顶不住。

2. 控制 Tablet 数量

对象数近似等于事务数 × Partition 数 × Tablet 数 × Segment/索引数。避免过度分桶和大量空 Tablet，让单 Tablet 达到合理的 GB 级大小，并持续检查分布键倾斜。

3. 合并物理对象

StarRocks 4.0+ 的 file_bundling=true 可把 Loading、Compaction、Publish 产生的多个逻辑文件打包进更少的物理对象，降低 PUT/GET/HEAD/LIST/DELETE 请求数。注意它消除不了 Compaction 的字节级读写。

4. 保持写入与 Compaction 的缓存局部性

近期写入和 Compaction 尽量落在同一 Warehouse/Compute Group，让本地 SSD 覆盖热数据和近期 Rowset 工作集；避免频繁扩缩容让缓存反复变冷，也避免一次性大查询污染热缓存。

5. 热分区和冷分区分开

最近数小时高频写入、积极增量 Compaction；最近数天降低频率；历史分区冻结。限制迟到数据回写历史分区的时间窗口。持续更新很老的大分区，往往是写放大的最大来源。

6. 分层 Compaction 和背压

用同量级 Rowset 合并（10 MB→100 MB→1 GB），避免每到一个小 Rowset 就重写整个 Base；当 Compaction Score 持续升高时，降低导入速度甚至拒绝新导入。

7. 对象存储和网络工程

多个对象前缀分散热点；CN/BE 与对象存储同 Region 部署；用 VPC Endpoint 避免 NAT 瓶颈；配置并行 Range GET、Multipart Upload、连接池和指数退避；SSE-KMS 场景单独评估 KMS TPS。

8. 异步垃圾回收

发布路径不同步删除旧对象，由 Vacuum/Recycler 在版本保留期后批量处理；持续监控 backlog、对象存储实际容量与逻辑容量的差值，以及删除请求是否与查询、导入争抢带宽。

**08**SELECTION

### 选型建议

适合存算分离的典型场景

数据规模大，存储增长明显快于计算需求

计算负载峰谷明显，需要快速扩缩容

多个计算资源组需要共享同一份数据

大部分写入可按秒级或更大批次合并

热数据可被有限本地 SSD 缓存覆盖，历史数据以追加为主

能接受冷查询的远端读取延迟

需要谨慎选择的场景

每秒大量细粒度事务，每次只有少量记录

高频随机 Primary Key 更新、频繁修改历史大分区

要求极低的写入可见延迟

本地缓存远小于活跃数据集

对对象存储 API 费用极度敏感，或网络/服务能力不足

命中“谨慎”场景时，可以考虑这几条替代路线。StarRocks Shared-nothing 或 Doris 存算一体；上游 Kafka/Flink 合并微批后再写 OLAP；热数据存算一体、冷数据对象存储的分层架构；或者 OLTP 接收细粒度更新、再批量同步到 OLAP。

**09**CHECKLIST

### 上线检查清单

**1**统计每分钟事务数、每事务数据量和命中 Tablet 数

**2**统计平均 Rowset/Segment 大小和对象数量增长速度

**3**检查 Partition、Bucket 和分布键设计

**4**StarRocks 4.0+ 确认新表是否启用 file_bundling=true

**5**导入和近期 Compaction 保持缓存局部性；本地 SSD 容量覆盖热数据和近期工作集

**6**验证 Peer Cache / Cache Sharing 与预热策略；限制历史分区迟到更新窗口

**7**使用多前缀和 VPC Endpoint；对高 Compaction Score 设置导入背压

**8**压测冷缓存、扩缩容和节点故障，别只测热缓存

**9**持续监控 Compaction Score、输入/输出与远端读取字节、缓存命中率、S3 请求量与费用、503 与首字节延迟、Publish Version 延迟、Vacuum/Recycler backlog、对象数与实际容量

**∞**THE END

### 结语

看懂了控制面的分歧，也就看懂了两套系统的运维重心。StarRocks 这边盯住 FE 的 Publish 与版本元数据，Doris 这边盯住 Meta Service/FDB 与 Recycler 的健康度。控制面不同，排障的路径也不同，这一点选型时最容易漏。

无论选哪一套，共同瓶颈都落在对象存储的账单上。小事务、过多 Tablet、低缓存命中和 Compaction 写放大，把这些管住，“存储便宜、弹性伸缩”才兑现得了。

📎 主要参考资料

· StarRocks 官方文档 Architecture / Shared-data FAQ / Compaction for Shared-data Clusters / Data Cache / Query Cache（docs.starrocks.io）

· Apache Doris 官方文档 Compute-storage Decoupled Overview / System Architecture / File Cache / Recycler（doris.apache.org）

· AWS S3 Performance Guidelines、Amazon S3 Tables Compaction 博客

**END**

我是禹鼎侯，做 ClickHouse 的工具和集群运维，场景集中在金融和信创。

如果你觉得今天这篇有收获，欢迎**点赞、在看、转发**三连，我们下篇见。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzkwNjIwNTg4MA%3D%3D&mid=2247484344&idx=1&sn=9ec8c294aeaa76b81faf530cbc437f4c&chksm=c1bb0ca0afd0b3a6c57a4eb0910e59d794737cb8c38dec5e21e9b8734b65d89f4e4e8951d141
