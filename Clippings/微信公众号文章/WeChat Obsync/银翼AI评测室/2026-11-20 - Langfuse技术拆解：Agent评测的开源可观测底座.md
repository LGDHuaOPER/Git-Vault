---
source_url: "https://mp.weixin.qq.com/s?__biz=MzU5NTc4MzA1Ng%3D%3D&mid=2247485261&idx=1&sn=a6657bbe0eb0112f9cfb1db092b12bd5&chksm=fe6dfbb2c91a72a45fbf5433b518eb2de90a755b522528dd5e9bce065bb2fe46ee4a4896f61d"
title: "Langfuse技术拆解：Agent评测的开源可观测底座"
account: "银翼AI评测室"
published_at: "2026-11-20 14:13:11"
saved_at: "2026-11-20 18:08:09"
sync_id: "art_55edc19cc77a4dcea87060c08b50ba2a"
parse_status: "ok"
---

# Langfuse技术拆解：Agent评测的开源可观测底座

> 📖 本文目录

一、框架概述与核心设计哲学

二、核心架构与工作流拆解

三、埋点与评测实战：从 Trace 到 Experiment

四、面向 Agent 的轨迹评测

五、优缺点评估与生态演进

## 一、框架概述与核心设计哲学

### 1.1 什么是 Langfuse

Langfuse 是一个开源的 AI 工程平台，核心仓库 2023 年 5 月创建，TypeScript 编写，目前 37,600+ star。它把四件事嵌入了同一个平台：轨迹追踪、提示词管理、评测、模型网关。

### 1.2 设计哲学：三条原则

① 开放：押注 OpenTelemetry

底层直接构建在 OTel 之上，SDK 是 OTel span 的包装。100+ 框架集成（OpenAI SDK、LangChain、LlamaIndex）加上 LiteLLM 这类网关都能接入。好处是将来换掉 Langfuse，埋点数据不会跟着陪葬。

② 自托管版就是完整版

自己在服务器上部署，跑的是和 Langfuse Cloud 官方云完全相同的代码库，不是阉割版。数据不出门，这一点在金融、医疗客户那里几乎是入场券。

③ 为生产负载优化

SDK 全异步上报，官方说法是"几乎不增加延迟"。这条不是口号：摄取链路专门为流量尖峰做了设计。

### 1.3 传统 APM 为什么接不住这个问题

APM 的世界观里，‘健康’取决于 QPS、延迟、错误率三个数。LLM 应用恰恰在这三个数全绿的时候容易出事：模型调用成功返回 200，吐出来的话是错的。ClickHouse 收购公告里管这个状态叫 "vibe-checking"——凭手感上线，赌的是输出质量没有任何度量。

所以这一层需要新的东西：内容质量的度量。它和 APM 不冲突，是叠在上面的一层。这也是最近一年"LLM 可观测性"和传统"可观测性"分开谈的原因。

### 1.4 在评测体系里的定位

一套评测体系有三块：判据（什么算对）、数据（拿什么测）、执行（怎么跑起来）。Langfuse 不替你定判据——断言逻辑、裁判 prompt 都是你的——但它把另外两块做扎实了：Trace 是原料（生产里真实发生的事），Dataset 是配方（结构化的测试集），Experiment 是批次（每次回归的记录），Score 是检验结果。

用一句话概括它在生态里的位置：OpenAI Evals 给了评测协议，Promptfoo 给了断言引擎，Langfuse 给的是让这一切持续运转的数据底座。没有底座，评测就是一次性脚本。

![](附件资源/Langfuse技术拆解：Agent评测的开源可观测底座/img_1.png)

## 二、核心架构与工作流拆解

### 2.1 整体架构：双容器 + 四存储

自托管架构只有两个应用容器。Langfuse Web 提供 UI 和 API，Langfuse Worker 在后台异步处理事件。另有一个可选的 AI Gateway，把发往各家模型的请求统一收口并自动记成 trace。

存储组件四个：

| 组件 | 职责 | 为什么需要它 |
| --- | --- | --- |
| PostgreSQL | 事务数据 | 账号、项目、API key、提示词这类强一致数据 |
| ClickHouse | 观测数据 | trace、observation、score 全在这，OLAP 引擎扛高写入和分析查询 |
| Redis / Valkey | 缓存 + 队列 | API key 内存缓存、prompt 读穿缓存、摄取任务队列 |
| S3 / Blob | 事件与附件 | 所有原始事件先落这里，多媒体输入（图/音频）也存这 |

### 2.2 接收流水线：先落 S3，再进库

这条链路是整个架构里最值得借鉴的设计。trace 上报后，Web 容器分批接收，立即写入 S3，只在 Redis 里留一条队列引用；Worker 再从 S3 捞事件，写入 ClickHouse。

两个直接的好处。一是削峰：流量尖峰不会把数据库打爆，请求超时的风险被卸给了对象存储。二是可恢复：即使 ClickHouse 暂时不可用，事件已经在 S3 里躺着，恢复后补写，一条不丢。官方文档原话是"even if the database is temporarily unavailable, the events are not lost"。

配套还有两处缓存：API key 缓在 Redis 内存里，未授权请求根本碰不到数据库；prompt 有读穿缓存，热提示词拉取不落库。这套组合让 SDK 端的全异步上报有了底气。

![](附件资源/Langfuse技术拆解：Agent评测的开源可观测底座/img_2.png)

图 2 · 数据模型三层：Trace、Observation、Score

### 2.3 数据模型：三层结构

最外层是 Trace，对应一轮完整请求。里面嵌 Observation，两种类型：Span 记普通步骤（检索、工具调用），Generation 记模型调用（带 token 用量、成本）。Score 独立于这两层，可以挂在整条 trace 上，也可以挂在某个具体 observation 上——评测"最后一步答得好不好"和"检索质量怎么样"就是靠这个区分的。

2026 年 8 月正式发布的 v4 做了一次大重构：把 trace 级和 span 级数据合并进一张宽的、只追加（append-only）的 events 表，每条 observation 只写一次，查询时不再需要 join 和去重。官方给出的数字是大项目仪表盘加载至少提速 10 倍，大表的初始加载从秒级降到毫秒级。注意一条隐性门槛：新表的直写路径要求 Python SDK 4.7.0 以上、JS SDK 5.4.0 以上，老版本 SDK 的数据走的还是旧路径。对自托管用户的实际意义是：同样一台机器，能装下更多的 trace。

### 2.4 部署实战：docker compose 起一套

本地体验两条命令。先改掉 docker-compose.yml 里所有标了 CHANGEME 的密钥（SALT、ENCRYPTION_KEY、NEXTAUTH_SECRET、CLICKHOUSE_PASSWORD），然后：

```
git clone https://github.com/langfuse/langfuse.git cd langfuse docker compose up   # 约 2-3 分钟后 langfuse-web-1 日志出现 "Ready"
```

compose 里跑起来的服务一共六个，端口只有一个对外：

| 服务 | 端口 | 说明 |
| --- | --- | --- |
| langfuse-web | 3000（对外） | UI 与 API，浏览器从这进 |
| langfuse-worker | 3030（仅本机） | 异步事件处理 |
| langfuse-ai-gateway | 3031（可选） | 模型网关，需在 .env 里加两个密钥才启动 |
| postgres / clickhouse / redis / minio | 仅容器网络 | 存储四件套，MinIO 的 9090 需对外供浏览器直传多媒体 |

## 三、埋点与评测实战：从 Trace 到 Experiment

### 3.1 两行代码开始记录

Python SDK 的 @observe 装饰器是最低成本的入口：函数入参自动记为 input，返回值自动记为 output，耗时和异常也在里面。标记 as_type="generation" 的是模型调用，SDK 会额外收 token 用量。

![](附件资源/Langfuse技术拆解：Agent评测的开源可观测底座/img_3.png)

注意两点。大输入大输出可以按函数关掉捕获（capture_input=False），别什么都记，成本和噪音都是自己的。短生命周期脚本结束前调一次 flush()，事件是后台线程发的，不 flush 有丢失风险。

### 3.2 一套嵌套轨迹

装饰器适合快起步，生产里更常用上下文管理器来组织层级。下面这段对应客服 Agent 的真实结构：检索在模型调用之前，层级一目了然。

![](附件资源/Langfuse技术拆解：Agent评测的开源可观测底座/img_4.png)

propagate_attributes 把 user_id、session_id 传播给所有子观察，这是后面按用户、按会话聚合统计的前提。还有一个细节值得知道：trace 的输入输出镜像自根观察，想改 trace 层展示的内容，更新根观察就行。

### 3.3 数据集与实验：评测的执行层

有了轨迹，评测的原料就有了。Dataset 是输入和期望输出的集合，每条 item 可以带 JSON Schema 强校验，谁往里塞不合格的数据会直接报错。实验一次跑完整个数据集：

![](附件资源/Langfuse技术拆解：Agent评测的开源可观测底座/img_5.png)

这段代码里有三个设计点。task 只管跑业务逻辑，评测逻辑全部外置到 evaluator，两者解耦。evaluator 收到的 input、output、expected_output 是官方文档给出的固定签名，返回 Evaluation 就自动上报成 trace 上的 score。每次执行都会生成一条 trace——实验跑挂了哪一条，点进去就能看到完整轨迹，这是纯脚本评测给不了的调试体验。

懒得手写裁判还有一条捷径：autoevals 库的 Factuality 这类预置评估器，一行代码就能包装成 evaluator。自己的裁判逻辑成熟了再换掉。

### 3.4 生产流量到数据集的飞轮

Langfuse 把"线上翻车案例变成回归用例"做成了一条显式的路径，这是它和离线评测框架最大的差别。

![](附件资源/Langfuse技术拆解：Agent评测的开源可观测底座/img_6.png)

图 3 · 从生产翻车到回归基线的飞轮

具体四步：

- 第一步，trace 详情页点 "Add to Dataset"，对话框会预填这条 trace 的 input 和 output，并记录 source_trace_id 关联源头
- 第二步，在数据集上跑基线实验，把当前的失败率定下来。
- 第三步，改提示词或代码，跑第二个实验，UI 里两个批次的分数并排对比。
- 第四步，确认新版本分数达标，把提示词的 production 标签切到新版本——发布动作只是挪一个标签，代码零改动。

提示词版本管理在这里不是附属功能：每个版本自带 commit message，有版本级的延迟、成本、分数统计，还能链回使用它的每一条 trace。改了一版提示词导致线上变差这种事，在这个体系里会被版本对比表直接揪出来。

## 四、面向 Agent 的轨迹评测

## ![](附件资源/Langfuse技术拆解：Agent评测的开源可观测底座/img_7.png)

### 4.1 Agent 轨迹的呈现

Agent 的轨迹比普通 RAG 应用复杂得多：重试、循环、多角色交接。Langfuse 的 trace 详情页给了三种视图。Tree 是嵌套结构，适合看调用链；Timeline 把每步画成时间条，慢在哪一步一眼可见；Graph 是 Agent 专属，重复步骤默认折叠成一个节点（比如 "llm.chat (3/3)"），点开能看每一次的具体内容。多轮会话用 Session 聚合，一轮对话里的所有 trace 按时间排好。

这些呈现方式不是装饰。排查 Agent 故障的第一步是"把发生的事看清楚"，三个视图对应三种排查姿势：看结构、看耗时、看流程。

### 4.2 三种打分来源，各有各的位置

"答得好不好"这个问题，Langfuse 用三种来源回答，适用场景完全不同：

| 来源 | 机制 | 适用 | 注意 |
| --- | --- | --- | --- |
| 用户反馈 | 浏览器 SDK 或 API 上报点赞点踩 | 真实满意度，成本最低 | 稀疏且有偏差，主动反馈的人往往是极端体验 |
| LLM 裁判 | 托管 evaluator 对生产 trace 跑模型评判，可逐步骤 | 规模化初筛，先粗后细 | 要自备模型 API key，评判本身有成本和方差 |
| 人工标注 | Annotation Queue 把选中的 trace 排队给人复核 | 校准裁判、建黄金集 | 贵，只该花在刀刃上 |

还有第四条暗道：POST /api/public/scores 接口可以直接写入自定义评估结果。你自己的规则引擎、CI 里跑完的断言结果，都能以 score 的形态进入同一个体系。

### 4.3 生产监控与 CI 的接法

仪表盘汇总分数趋势、延迟分位、按用户的成本消耗。指标越线时可以通过 Slack、Webhook、GitHub Actions 发告警。到这里，"评测"和"监控"的边界开始融化：裁判分数就是生产监控指标，实验分数就是发布前门禁。

要接 CI/CD 的话，硬性门禁现在有官方答案：langfuse/experiment-action，2026 年 5 月上线的 GitHub Action。它按你给的路径跑实验脚本，结果直接评论到 PR 上，分数越过阈值就 fail 整个 workflow——某条断言不过就不让合并，这一步不用再自己搭。趋势信号和门禁判定还是分层看：score 记录在 Langfuse 里当回归曲线用，门禁阈值和基线策略写在实验脚本里自己维护。

## 五、优缺点评估与生态演进

### 5.1 四条核心局限

LANGFUSE在局限还是存在，以下每一条都有对应的解决办法

① 门禁是新的，策略得自己管

官方的 experiment-action 能把实验接进 GitHub Actions，分数不过阈值就阻塞合并，但它 2026 年 5 月才上线，周边配套还很薄。阈值怎么定、基线怎么更新、哪些用例是必须通过的，全都要你在实验脚本里自己写——平台只负责执行和报告。

② 没有内置基准数据集

OpenAI Evals 自带 registry 里一堆现成测试集，Langfuse 的数据集完全从零开始建。冷启动阶段要么自己攒，要么去别处导。

③ 自托管的运维账要认

Postgres、ClickHouse、Redis、S3、双容器加起来五个组件要维护升级。4C16G 是地板不是天花板，trace 数据只增不减，磁盘规划要提前。

④ 裁判不是免费的

LLM 裁判要接自己的模型 API，规模化跑生产评测时 token 账单真实存在。裁判本身的稳定性也依赖提示词设计，这又是另一个课题。

### 5.2 生态对比：同一张桌上的三家

| 能力 | Langfuse | OpenAI Evals | Promptfoo | LangSmith |
| --- | --- | --- | --- | --- |
| 开源 / 自托管 | 核心 MIT，可自托管 | 开源，维护近乎停滞（最后一次提交 2026 年 4 月） | 开源，可自托管 | 闭源 SaaS |
| 生产轨迹监控 | 强（核心场景） | 无 | 弱 | 强 |
| CI 门禁 | 官方 experiment-action（阈值在脚本里定义） | 无 | 强（YAML 声明式断言） | 部分 |
| 数据集 / 实验对比 | 强（版本化数据集） | registry 生态 | 中 | 强 |
| 数据主权 | 数据全在自己手里 | 本地 | 本地 | 在 LangChain 云上 |

选型上没有全都要的答案：要生产监控加数据闭环，Langfuse 最完整，CI 门禁用它官方的 action 也能落；要更细的声明式断言（YAML 里逐条写检查），Promptfoo 补位；OpenAI Evals 的价值在于协议设计的历史地位，新项目不建议起手就用；LangSmith 体验顺滑，代价是数据出域。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzU5NTc4MzA1Ng%3D%3D&mid=2247485261&idx=1&sn=a6657bbe0eb0112f9cfb1db092b12bd5&chksm=fe6dfbb2c91a72a45fbf5433b518eb2de90a755b522528dd5e9bce065bb2fe46ee4a4896f61d
