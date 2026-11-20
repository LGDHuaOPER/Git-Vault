---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651037879&idx=1&sn=5aaf3b254532ba987ff7fde374d7ceff&chksm=81201422b6579d34617eb4ec8995737adb38347e4de84a6f2743e25439000a6b876b7587cb62"
title: "OpenViking VectorDB 三表模型深度解析：如何用 C/D/T 三表支撑增量索引与崩溃恢复"
account: "ArchSynapse AI"
published_at: "2026-02-03 22:30:00"
saved_at: "2026-11-14 13:45:36"
sync_id: "art_7217f3fa63104617b360c0c33de09ffc"
parse_status: "ok"
---

# OpenViking VectorDB 三表模型深度解析：如何用 C/D/T 三表支撑增量索引与崩溃恢复

![图片 1](附件资源/OpenViking%20VectorDB%20三表模型深度解析：如何用%20C%20D%20T%20三表支撑增量索引与崩溃恢复/img_1.gif)

![图片 2](附件资源/OpenViking%20VectorDB%20三表模型深度解析：如何用%20C%20D%20T%20三表支撑增量索引与崩溃恢复/img_2.svg)

# 青史几番春梦，黄泉多少奇才

> 本文详细剖析 OpenViking 向量库（VikingVectorIndex）的**三表存储模型**：C 表、D 表、T 表各自职责、Key 设计、协同流程，以及如何在此基础上实现增量索引更新、崩溃恢复与 TTL 自动清理。

## 一、为什么需要「三表」而不是「一表」？

传统向量库往往采用「单表」或「索引 + 原始数据」的简单结构：写入时更新索引和存储，查询时从索引召回再从存储取详情。这种设计在以下场景会暴露短板：

- 崩溃恢复 ：进程异常退出时，若只持久化索引快照，未持久化的写入会丢失；若每次写入都刷盘，性能又难以接受。
- 增量索引 ：索引全量重建成本高，若能把「未进入索引的变更」单独记录，重启后只回放这部分即可追上进度。
- TTL 过期 ：需要按过期时间快速找到并删除过期数据，若只有主键表，只能全表扫描或维护额外结构。

OpenViking 的 VectorDB 模块针对上述需求，在存储层引入了**三张表各司其职**的模型：**C 表**存当前数据，**D 表**存变更历史，**T 表**按过期时间排序。三者配合，在保证可恢复性的前提下，支持增量更新索引和高效 TTL 清理。

## 二、三表模型总览

| 表名 | 英文全称 | Key 格式 | 核心职责 |
| --- | --- | --- | --- |
| ** C 表 ** | Candidate Table |  `label`  (uint64) | 存储当前最新的向量、标量字段及过期时间 |
| ** D 表 ** | Delta Table |  `timestamp_label`  | 记录每次 PUT/DELETE 的变更，供增量索引与崩溃恢复 |
| ** T 表 ** | TTL Table |  `expire_timestamp_label`  | 按过期时间排序，供后台任务快速扫描并清理过期数据 |

整体在系统中的位置如下（来自 VikingVectorIndex 分层架构）：

```
Application Layer (用户代码/API)
         ↓
Collection Layer (集合管理、数据操作、索引协调)
         ↓
   ┌─────┴─────┐
   ↓           ↓
Index Layer  Storage Layer
(向量检索)    (三表存储: C / D / T)
   ↓           ↓
C++ Engine (pybind11 绑定)
```

下面逐表说明其数据结构、读写方式以及在三表协同中扮演的角色。

## 三、C 表（Candidate Table）：当前数据的唯一真相源

### 3.1 职责与特点

- 职责 ：存储集合中每条记录在「当前时刻」的完整快照，包括主键、向量、标量字段和过期时间。
- Key ：  `label`  ，即记录的主键在内部的 uint64 表示（对应业务层的  `id`  或自动生成的 ID）。
- Value ：序列化后的  `CandidateData`  ，包含：
-  `label`
-  `vector`  （密集向量）
-  `sparse_raw_terms`  /  `sparse_values`  （稀疏向量，可选）
-  `fields`  （标量字段的序列化，如 JSON 字符串）
-  `expire_ns_ts`  （过期时间戳，纳秒；0 表示永不过期）

C 表是**点查、批量拉取、向量召回后取详情**的唯一数据源：索引层只负责产出  `label`  和分数，真实文档内容都从 C 表按  `label`  批量读取。

### 3.2 在代码中的体现

常量定义（ `openviking/storage/vectordb/utils/constants.py` ）：

```
class TableNames(str, Enum):
    CANDIDATES = "C"  # Candidate data table
    DELTA = "D"       # Delta data table
    TTL = "T"         # TTL expiration time table
```

数据结构（ `openviking/storage/vectordb/store/data.py` ）：

```
@serializable
@dataclass
class CandidateData:
    label: int = 0
    vector: List[float] = field(default_factory=list)
    sparse_raw_terms: List[str] = field(default_factory=list)
    sparse_values: List[float] = field(default_factory=list)
    fields: str = ""           # 标量字段序列化
    expire_ns_ts: int = 0      # 过期时间（纳秒），0 表示无 TTL
```

写入与读取均由  `StoreManager`  通过底层  `IMutiTableStore`  完成，例如批量写入 C 表时 key 为  `str(data.label)` ，value 为  `data.serialize()` 。

## 四、D 表（Delta Table）：变更日志与恢复依据

### 4.1 职责与特点

- 职责 ：记录每一次「影响索引」的变更（PUT 与 DELETE），不记录具体业务字段的细粒度历史，只记录「某 label 被写入/删除」以及回放索引时所需的向量与字段信息。
- Key ：  `timestamp_label`  ，即「单调递增时间戳 + label」的组合，保证按时间有序，便于按时间区间扫描（例如「某时间点之后的全部变更」）。
- Value ：序列化后的  `DeltaRecord`  ，包含：
-  `type`  ：UPSERT(0) 或 DELETE(1)
-  `label`
-  `vector`  /  `sparse_*`  /  `fields`  （UPSERT 时的新值）
-  `old_fields`  （PUT 时可选保留旧值，DELETE 时记录被删条目的字段快照，便于调试或审计）

D 表的存在使得：

- 增量索引更新 ：索引只需消费「上次持久化版本之后」的 D 表记录，即可追上最新状态，无需每次全量扫 C 表。
- 崩溃恢复 ：持久化索引按版本目录保存快照（如  `versions/{ts}/`  ），进程重启后加载「最新快照」，再通过  `get_delta_data_after_ts(newest_version)`  从 D 表拉取该版本之后的变更并回放，索引即可与 C 表一致。

### 4.2 DeltaRecord 结构

```
@serializable
@dataclass
class DeltaRecord:
    class Type:
        UPSERT = 0
        DELETE = 1

    type: int = 0       # UPSERT or DELETE
    label: int = 0
    vector: List[float] = field(default_factory=list)
    sparse_raw_terms: List[str] = field(default_factory=list)
    sparse_values: List[float] = field(default_factory=list)
    fields: str = ""    # 新值（UPSERT）或空（DELETE）
    old_fields: str = ""# 旧值，用于覆盖前/删除时的快照
```

### 4.3 D 表的写入时机

- PUT（含 Upsert） ：在  `StoreManager.add_cands_data()`  中，若  `need_delta=True`  ，会先根据当前 C 表读到的旧值（若有）构造  `DeltaRecord(type=UPSERT)`  ，再以  `base_ts + i`  为 key 写入 D 表，最后再写 C 表。
- DELETE ：在  `StoreManager.delete_data()`  中，若  `need_record_delta=True`  ，会先从 C 表读出被删记录的字段，构造  `DeltaRecord(type=DELETE)`  ，以时间戳为 key 写入 D 表，再从 C 表删除对应 key。

这样，D 表天然按时间有序，恢复时只需  `seek_to_end(newest_version)`  即可拿到「需要回放」的增量。

### 4.4 D 表的清理策略

D 表会随时间增长，若永久保留会导致磁盘与扫描成本上升。OpenViking 的清理策略是：**只保留「所有索引中最旧版本」之后的 Delta**。

在  `LocalCollection._delete_expire_delta_record()`  中：

- 遍历所有索引，取每个索引的「最新持久化版本」  `get_newest_version()`  。
- 取这些版本中的最小值  `oldest_version`  （即所有索引都已应用过该时间点之前的变更）。
- 调用  `store_mgr.delete_delta_data_before_ts(oldest_version)`  ，删除 D 表中 key 小于等于该时间戳的记录。

因此，D 表只需保留「尚未被所有索引持久化」的增量，既保证恢复时够用，又控制体积。

## 五、T 表（TTL Table）：按过期时间加速清理

### 5.1 职责与特点

- 职责 ：为带 TTL 的写入建立「过期时间 → label」的映射，使后台任务可以按时间顺序扫描，只处理已过期的 key，避免全表扫描 C 表。
- Key ：  `expire_timestamp_label`  ，即过期时间戳（纳秒）与 label 的组合，保证按过期时间有序。
- Value ：通常只需能反推回 label（如存  `str(label).encode("utf-8")`  ），用于在过期时到 C 表、D 表执行删除。

### 5.2 T 表的读写与过期流程

- 写入 ：当  `upsert_data(..., ttl=seconds)`  且  `ttl > 0`  时，  `StoreManager.add_cands_data()`  会：
- 计算  `expire_ns_ts = now_ns + ttl * 1e9`  ，并写入  `CandidateData.expire_ns_ts`  ；
- 在写 C 表之后，再向 T 表写入一批 key 为  `str(expire_ns_ts)`  、value 为  `str(label).encode("utf-8")`  的键值对（同一过期时间可能对应多条，key 需保证唯一，实践中可用  `expire_ns_ts_label`  等形式）。

- 过期清理 ：后台定时任务（如  `_expire_timeout_data()`  ）周期性地：
- 调用  `store_mgr.expire_data()`  ；
- 在  `StoreManager.expire_data()`  中，用  `begin_to_seek(str(now_time), TTLTable)`  从 T 表开头扫到当前时间，得到所有已过期条目的 (key, value)；
- 根据 value 解析出 label，再从 C 表读取并删除对应记录，并写入 D 表一条 DELETE 的 DeltaRecord；
- 最后删除 T 表中这批已处理的 key。

这样，TTL 清理的复杂度与「已过期条目数」相关，而不是与全表数据量相关。

### 5.3 在 StoreManager 中的实现要点

 `expire_data()`  的核心逻辑（节选自  `store_manager.py` ）：

- 使用  `begin_to_seek(str(now_time), TTLTable)`  获取所有  `expire_timestamp <= now`  的 (key, value)。
- 用 value 解析出 label，再从 C 表批量 get 这些 label，校验  `expire_ns_ts <= now`  （防止误删）。
- 构造 DELETE 类型的 DeltaRecord，依次对 C 表、D 表、T 表做批量删除/写入，保证「删除 + 写 Delta + 删 T 表」在同一批  `exec_sequence_batch_op`  中完成，逻辑一致。

## 六、三表协同：从写入到检索、恢复与清理

### 6.1 写入路径（Upsert）

以「带 TTL 的 Upsert」为例， `StoreManager.add_cands_data(cands_list, ttl=ttl, need_delta=True)`  会依次：

- D 表 ：若  `need_delta=True`  ，先读 C 表当前值（若有），构造 UPSERT 类型的  `DeltaRecord`  ，用  `base_ts + i`  作为 key 批量写入 D 表。
- C 表 ：若  `ttl > 0`  先更新  `CandidateData.expire_ns_ts`  ，再按  `label`  批量写入 C 表。
- T 表 ：若  `ttl > 0`  ，以  `expire_ns_ts`  （及必要去重信息）为 key、label 为 value 写入 T 表。
- 上述所有写操作通过  `exec_sequence_batch_op(batch_op_list)`  顺序执行，保证要么全部生效要么全部不生效（依赖底层存储的原子性）。

随后，Collection 层会把本批产生的  `DeltaRecord`  提交给所有已加载的索引，索引在内存中做增量更新；持久化索引则在后台或关闭时再将内存状态刷盘为新版本，并依赖 D 表做崩溃恢复。

### 6.2 删除路径（Delete）

 `StoreManager.delete_data(label_list, need_record_delta=True)` ：

- D 表 ：若需要记录 Delta，先从 C 表读出这些 label 的当前值，构造 DELETE 类型的  `DeltaRecord`  ，用当前时间戳写入 D 表。
- C 表 ：按 label 批量删除。
- T 表 ：若该记录曾带 TTL，理论上在写入时已在 T 表中有一条 key 为  `expire_ns_ts_...`  的条目；过期清理时会删 T 表；若用户主动 delete，则一般不会再去删 T 表（因为 C 表已无该 label，过期任务扫 T 表再查 C 表时会发现已无数据或已过期，可视为幂等）。代码中主动 delete 主要保证 C 表 + D 表一致。

### 6.3 检索路径（Search）

- 查询向量（或 ID/标量条件）进入 Index Layer ，在 C++ 引擎中做向量检索/过滤，得到  `(label, score)`  列表。
- Collection 层用这些  `label`  调用  `store_mgr.fetch_cands_data(label_list)`  ，即从 C 表 按 key 批量读  `CandidateData`  。
- 将 C 表读出的内容与 score 组装为  `SearchResult`  返回。 整条路径中，D 表、T 表不参与读路径，只参与写与后台维护。

### 6.4 崩溃恢复路径（PersistentIndex + D 表）

以持久化集合  `PersistCollection`  为例，打开时会调用  `_recover()` ：

- 枚举索引目录，对每个索引加载其元数据，并创建  `PersistentIndex(..., initial_timestamp=0)`  ，以便后续能接受「任意时间的 Delta」。
- 调用  `index.get_newest_version()`  得到该索引在磁盘上的最新快照版本  `newest_version`  。
- 调用  `store_mgr.get_delta_data_after_ts(newest_version)`  ，从 D 表中读取所有 key >  `newest_version`  的  `DeltaRecord`  （即「快照之后发生的变更」）。
- 按时间顺序回放：UPSERT 则调用  `index.upsert_data(...)`  ，DELETE 则调用  `index.delete_data(...)`  ，使内存中的索引与 C 表一致。
- 将恢复后的索引注册回 Collection，后续查询与增量更新照常。

因此，**只要 C 表和 D 表持久化可靠（如底层 LevelDB/RocksDB），即使索引进程崩溃或未正常关闭，重启后也能通过「最新快照 + D 表回放」恢复到一致状态**。这也是三表模型中 D 表的核心价值。

### 6.5 TTL 与 D 表清理的定时任务

- TTL 清理 ：由  `_expire_timeout_data()`  定时执行，内部调用  `store_mgr.expire_data()`  ，利用 T 表按时间扫描过期 key，删除 C 表并写 D 表 DELETE，再删 T 表对应 key。
- D 表清理 ：由索引维护任务（如  `_register_index_manage_job`  ）在合适的周期内调用  `_delete_expire_delta_record()`  ，删除「所有索引都已应用」的旧 Delta，避免 D 表无限增长。

## 七、设计优势与适用场景小结

| 能力 | 依赖的表 | 说明 |
| --- | --- | --- |
| 当前值点查/批量拉取 | C 表 | 唯一真相源，按 label 访问 |
| 向量/标量检索 | 索引（从 C 表取数） | 索引只存向量与必要元数据，详情一律回 C 表 |
| 增量索引更新 | C 表 + D 表 | 新写入先落 C+D，索引消费 D 表或内存事件做增量 |
| 崩溃恢复 | 索引快照 + D 表 | 加载最新快照后，用 D 表回放未持久化的变更 |
| TTL 自动过期 | C 表 + T 表 + D 表 | T 表按时间扫过期 key，删 C 表并记 D 表 |
| 历史 Delta 压缩 | D 表 | 按「最旧索引版本」裁剪 D 表，平衡恢复与空间 |

整体上，**C 表负责「现在长什么样」，D 表负责「从某个版本到现在发生了什么」，T 表负责「什么时候该过期」**。三表分离使写入路径清晰、恢复逻辑可依赖、TTL 清理可扩展，适合需要持久化、可恢复、带 TTL 的向量检索场景（如 OpenViking 的上下文存储与检索）。

## 八、结语

OpenViking 的 VectorDB 三表模型（C/D/T）用「当前数据 + 变更日志 + 过期索引」的分工，在存储层解决了向量库常见的几大问题：崩溃后索引与数据一致、增量索引避免全量重建、TTL 按时间高效清理。理解三表的 Key 设计、写入顺序以及恢复与清理流程，有助于在二次开发或排查问题时快速定位到 C/D/T 中的哪一层，并合理配置持久化、TTL 和索引维护周期。


---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651037879&idx=1&sn=5aaf3b254532ba987ff7fde374d7ceff&chksm=81201422b6579d34617eb4ec8995737adb38347e4de84a6f2743e25439000a6b876b7587cb62
