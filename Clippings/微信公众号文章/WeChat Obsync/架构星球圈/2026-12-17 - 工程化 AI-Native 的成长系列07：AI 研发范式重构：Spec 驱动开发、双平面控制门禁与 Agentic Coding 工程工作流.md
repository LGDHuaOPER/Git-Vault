---
source_url: "https://mp.weixin.qq.com/s?__biz=MzIwMTI1MDU3MQ%3D%3D&mid=2247484866&idx=1&sn=044b6645c52a42d6d6fe6c87cae3a3ef&chksm=97c01bdbb3bdf2d9ba1a35f80d6172f8a104efe99925378cc577287f5b795ce695b90027cf1c"
title: "工程化 AI-Native 的成长系列07：AI 研发范式重构：Spec 驱动开发、双平面控制门禁与 Agentic Coding 工程工作流"
account: "架构星球圈"
published_at: "2026-12-17 08:06:00"
saved_at: "2026-12-17 10:52:33"
sync_id: "art_cc2074d616804518930ed7beb2a57041"
parse_status: "ok"
---

# 工程化 AI-Native 的成长系列07：AI 研发范式重构：Spec 驱动开发、双平面控制门禁与 Agentic Coding 工程工作流

SPEC-DRIVEN ENGINEERING · 架构师深度指南（第 07 篇）

AI 研发范式重构：Spec 驱动开发、双平面控制门禁与 Agentic Coding 工程工作流

基于 45 人供应链金融团队“Vibe Coding 三周失控”复盘，拆解 EARS 规格语法、分层 AGENTS.md、Hooks/ArchUnit 确定性控制面与 Git Worktree 多 Agent 并行闭环

| 文档规格 | 详细说明 |
| --- | --- |
| ** 文档定位 ** | 《工程化 AI-Native 的成长之路》第 07 篇 · 面向研发负责人、Tech Lead、资深后端与 AI 效能工程师 |
| ** 基准工具链 ** | Claude Code / Cursor Agent · EARS / OpenSpec · Git Worktree · ArchUnit / Ruff / Pytest · CI Hooks |
| ** 核心主线 ** | Vibe Coding 崩盘复盘 × 双平面架构理论 × EARS 规格化 × 确定性控制面落地 × 多 Agent 并行实战 |
| ** 参考基线 ** | IEEE RE 2009 (EARS) · SWE-bench (ICLR 2024) · AutoCodeRover (ISSTA 2024) · Thoughtworks SDD 实践 |
| ** 核心结论 ** | 把 AI 编程从“聊天补全”推向生产级效能，关键是把重心前移到无歧义 Spec，并用 Hooks、ArchUnit 和 TDD 构建确定性控制面 |

文档导读：架构师视角：为什么全员配齐 AI 编程工具，三周后代码库反而变烂了？

很多研发团队满怀期待采购了全套 AI 编程工具，头两周看着 PR 代码量翻倍很兴奋，第三周代码评审和预发环境却接连炸锅：**AI 在 Controller 里裸写 SQL、自造三套包装类、篡改已上线的历史数据库迁移脚本、漏掉并发幂等锁引发双花出款，甚至在共享工作目录里一条 git reset 清空了同事半天代码**。问题不在模型写代码不够快，而在于团队把一个没拿到施工图纸、也没有质检卡口的施工队直接放进了正在运转的核心机房。本文围绕一支 45 人 Java 供应链金融团队从 Vibe Coding 失控到全面切换 Spec-Driven Agentic Coding 的真实改造历程，从 EARS 需求语法、双平面架构（非确定性指导面 × 确定性控制面）、AI-TDD 与 ArchUnit 架构防腐，到 Git Worktree 并行隔离与 6 周量化对比，给出一套可直接搬进企业代码库的工程落地手册。

**目录与阅读导览**：全篇按「生产事故 — 范式升维 — 底层原理 — 规格与规范 — 控制面落地 — 实战与量化 — 演进前瞻」组织为 7 章：

![](附件资源/工程化%20AI-Native%20的成长系列07：AI%20研发范式重构：Spec%20驱动开发、双平面控制门禁与%20Agentic%20Coding%20工程工作流/img_1.png)

| 章节 | 核心主题 | 重点涵盖的底层原理与工程模块 |
| --- | --- | --- |
| ** 第 1 章 ** | 45 人团队的“Vibe Coding 三周失控”现场复盘 | 180 万行 Java 仓库四重事故：分层溃败、6 笔双花出款、2,600 行规则失效、多 Agent 工作区踩踏 |
| ** 第 2 章 ** | 战略升维：从手写代码到 Spec-Driven Agentic Coding | Vibe Coding vs 规格驱动开发全景对比；SWE-bench 与 AutoCodeRover 揭示的执行反馈铁律 |
| ** 第 3 章 ** | 底层机理深潜：欠约束幻觉、上下文腐烂与双平面分离 | 模型为何在模糊需求下“乱造轮子”；长规则文件注意力塌缩；指导面 vs 控制面职责正交 |
| ** 第 4 章 ** | 非确定性指导面工程：EARS 规格语法与分层 AGENTS.md | IEEE RE 2009 EARS 五大句式；高密度 ≤100 行根目录 AGENTS.md 与子目录渐进加载策略 |
| ** 第 5 章 ** | 确定性控制面工程：Hooks、Deny Rules 与 ArchUnit 防腐 | PreToolUse/PostToolUse 拦截闭环；permissions.deny 高危封杀；把架构红线编译进单元测试 |
| ** 第 6 章 ** | 多 Agent 并行实战：AI-TDD、Git Worktree 与 6 周效能大盘 | Worktree 隔离脚本 + ArchUnit 守卫代码；45 人团队改造前后 6 项核心研发指标与上线 Checklist |
| ** 第 7 章 ** | 架构演进思考与未来方向 | 代码沦为“编译产物”后的工程师护城河；后台多 Agent 互审与规范即资产（Spec-as-Asset） |

### 第 1 章 45 人团队的“Vibe Coding 三周失控”现场复盘

**1.1**蜜月期背后的暗流：PR 代码量涨 2.6 倍，发版却延期了一周

某 B2B 供应链金融与资金清分团队共有 45 名研发工程师，长期维护一个约 **180 万行代码** 的 Java 21 + Spring Boot 3 核心单体与微服务群。为了提效，团队给全员配齐了主流 AI IDE 与终端 Coding Agent，鼓励大家在日常迭代中全面用起来。

前两周的效能周报看上去非常漂亮：人均每日产出代码行数翻了 **2.6 倍**，过去需要两天的 CRUD 与对账接口，现在半小时就能提 PR。但到了第三周核心大版本封板前夜，灾难集中爆发：预发环境连续三次启动失败，压测跑出资金双花，代码评审队列积压了 60 多个动辄两三千行的巨型 PR，最终整个核心版本被迫延期整整一周。

**1.2**四重崩溃现场：为什么“模型很聪明”却写出了最难维护的屎山？

- 现场 ①｜架构分层溃败与篡改已上线 Flyway SQL ：审查 14 个新提 PR 发现，AI 压根不知道团队“Controller 严禁碰数据访问层、统一响应必须用  `ApiResult<T>`  ”的铁律——它在 6 个新接口里直接注入  `JdbcTemplate`  裸写 SQL，随手自造了 3 套命名各异的  `ResponseDto`  ；更致命的是，一个 Agent 在给商户表加索引时，直接修改了  `db/migration/`  下两份半年前已上生产的 Flyway 历史 SQL，导致预发环境 Checksum 校验报错直接起不来。
- 现场 ②｜一句话模糊需求诱发 6 笔并发双花出款 ：需求卡片里只写了“给商户提现加个大额拦截和失败重试”。开发者原话丢进对话框，AI 迅速吐出 2,400 行 Diff，顺手“贴心”补了一套基于内存标记的重试逻辑，既没加 Redis 分布式幂等锁，也没处理 Spring 事务传播与  `REPEATABLE_READ`  下的并发幻读。压测并发一打上去立刻出现 6 笔重复出款 。而面对 2,400 行密密麻麻的代码，资深 Tech Lead 根本审不动，平均 PR Review 耗时从 1.2 小时飙升至 6.8 小时 ，合入返工率高达 38.4% 。
- 现场 ③｜2,600 行巨型规则文件反致注意力塌缩 ：出了架构违例后，团队第一反应是把 Confluence 上积攒了五年的《Java 开发规约》共 2,600 行全量复制进仓库根目录的  `AGENTS.md`  。结果单这个规则文件就吃掉了 18,000 个输入 Token ，多轮改代码后关键红线被淹没在冗长文本中段，实测规则遵从率反而跌到 54% 。
- 现场 ④｜多 Agent 共用工作目录引发文件踩踏与误删 ：两位核心开发习惯在一个项目目录下同时开两个终端 Agent——一个排查线上清分 Bug，一个做新需求。结果两边频繁  `git checkout`  和修改公共配置，互相覆盖未提交改动；其中一个 Agent 在处理 Maven 依赖冲突时甚至自作主张执行了  `git reset --hard HEAD~1`  ，把同事写了半天还没来得及 push 的代码瞬间清空。

图 1-1：45 人供应链金融团队“Vibe Coding 三周失控”的四重现场复盘

**1.3**事故根因链路拆解：6 笔双花出款是如何穿透传统研发流程的？

复盘会上，团队把那 6 笔压测双花出款的调用链逐帧回放了一遍，发现这绝不是某位开发个人粗心，而是**AI 高速代码生成 × 传统弱约束研发流程**叠加后的必然产物。具体崩溃链路有三个环环相扣的放大器：

- 放大器 ①｜隐式并发假设被默认语料吞没 ：该提现接口跑在 MySQL 8.0 默认的  `REPEATABLE_READ`  隔离级别下，且上游网关在弱网场景会自动重发同一笔  `bizOrderNo`  。老员工写这段代码时下意识会加  `SELECT ... FOR UPDATE`  行锁与唯一键幂等表，但 AI 在没拿到明确 Spec 约束的情况下，直接生成了“先查余额 → 判断足够 → 调用下游银行 → 扣减余额”的经典四步曲。两笔并发请求在毫秒级窗口同时读到同一份快照余额，双双放行。
- 放大器 ②｜巨型 PR 击穿人类代码评审的认知带宽 ：传统研发团队把 Code Review 当作质量最后一道闸门，但这是建立在“单个 PR 200～400 行、评审人能逐行推演分支”的前提上的。当 AI 十分钟吐出 2,400 行夹杂着顺手重构的 Diff 时，评审人面临严重的“审批疲劳（Review Fatigue）”——扫完前 300 行命名和注释后，后面 2,000 行基本只剩下机械点  `LGTM`  ，把藏在第 1,740 行的事务传播漏洞直接放进了预发环境。
- 放大器 ③｜缺少“执行反馈闭环”的盲飞式修改 ：在未配置自动化 Hook 与架构单测前，Agent 修改完代码后只看了一眼编译通过就交差，既没有自动跑并发边界单测，也没有校验是否改动了只读历史 SQL。人类把本该由机器 3 秒拦截的机械合规检查，全部转嫁给了疲惫的肉眼评审。

### 第 2 章 战略升维：从随性 Vibe Coding 到 Spec-Driven Agentic Coding

**2.1**软件研发重心的历史性前移：从“手写实现”到“规格与门禁”

在传统手工编码时代，资深工程师在敲键盘的同时，大脑里会自动完成三件事：把产品经理模糊的口语需求翻译成精确的边界条件、在潜意识里遵守团队架构分层、边写边盘算并发锁与异常回滚。因为“思考规格”和“敲出实现”发生在同一个人脑子里，哪怕需求文档写得粗糙，老员工通常也能凭经验兜住。

进入 AI-Native 研发时代，代码生成的边际成本趋近于零，但**代码验证与架构熵增的成本反而成倍放大**。如果你仍然沿用“聊一句、吐一堆代码、肉眼扫一遍就合入”的 Vibe Coding 模式，团队很快就会被低质量生成代码淹没。真正拉开研发效能代差的范式是 **Spec-Driven Development（SDD，规格驱动开发）× Agentic Coding**——把人的核心精力从“逐行敲实现”彻底前移到**定义无歧义规格（Spec）、编写验收测试（AI-TDD）与维护确定性门禁**。

| 研发维度 | Vibe Coding（随性对话生成） | Spec-Driven Agentic Coding（工业级工程流） |
| --- | --- | --- |
| ** 需求输入形态 ** | 聊天框里临时敲一句口语需求，边界全靠 AI 脑补 | 结构化 EARS 规格文档（前置条件、触发事件、异常分支、幂等要求） |
| ** 团队规范注入 ** | 靠个人记忆粘贴，或把数千行手册硬塞进根目录 | 分层精简 AGENTS.md（根 ≤100 行）+ 子目录按需加载局部规则 |
| ** 质量与安全防线 ** | 依赖模型自觉听话 + 评审人肉眼硬扛数千行 Diff | Pre/Post Hooks + Deny Rules + ArchUnit 架构单测 + AI-TDD 硬门禁 |
| ** 多任务并行隔离 ** | 多个会话共用同一工作目录，频繁文件覆盖与踩踏 | 基于 Git Worktree 物理隔离目录与分支，任务级原子提交与清理 |
| ** 人工 Review 焦点 ** | 陷入命名、分层、空指针等低级体力审查，极其疲惫 | 机器挡掉 90% 机械问题，人 100% 聚焦领域建模、事务与安全边界 |

**2.2**两篇顶级软件工程论文给出的实证铁律

- 1. 真实仓库级编码必须依赖“执行反馈闭环”（Jimenez et al., ICLR 2024, SWE-bench, arXiv:2310.06770） ：SWE-bench 用 2,294 个真实开源 Python 仓库 Issue 证明，仅凭静态代码补全或单轮生成几乎无法解决跨文件工程问题；只有把模型放进能反复运行真实编译、Lint 与测试套件的执行环境里，让它根据失败栈持续迭代修补，解决率才能跨过工程可用线。
- 2. 结构化代码检索远胜盲目全仓喂文本（Zhang et al., ISSTA 2024, AutoCodeRover, arXiv:2404.05427） ：AutoCodeRover 证明， 结合抽象语法树（AST）符号定位与测试执行反馈的 Agent， 在定位跨文件 Bug 与生成最小侵入补丁上大幅领先传统切片检索——这从侧面印证了为什么给 Agent 清晰的文件改动边界和定向单测命令，比把半个代码库塞进上下文有效得多。

### 第 3 章 底层机理深潜：欠约束幻觉、上下文腐烂与双平面分离

**3.1**为什么欠约束需求必然诱发“乱造轮子”和并发漏洞？

从信息论与自回归采样视角看，大语言模型在代码生成时的任务是在给定前缀条件下寻找高概率代码序列。当你的需求只给了一句高度欠约束（Under-specified）的“加个提现大额拦截和重试”时，合法实现空间的熵极高——模型训练语料里出现频率最高的是通用开源 Spring Demo 写法（直接用  `ResponseEntity`  或新建  `ResponseDto` 、用简单  `for`  循环重试），而不是你们公司私有仓库里的  `ApiResult<T>`  和分布式幂等组件。

所以，**AI 并不是故意不听话，而是你在规格里留出的每一个空白，都会被模型用公开语料里的统计平均值自动填满**。这在玩具项目里无伤大雅，在 180 万行存量金融核心系统里则是灾难性的架构腐化源头。

**3.2**为什么把 2,600 行手册全塞进 AGENTS.md 反而失效？

我们在第 02、03 篇拆解过 Transformer 的注意力衰减（Lost-in-the-Middle）与上下文腐烂（Context Rot）现象。在 Coding Agent 的多轮工具循环里，上下文窗口本来就要承载大量源码片段、终端编译日志、Git Diff 和单测报错栈。如果根目录  `AGENTS.md`  自己就占掉 18,000 Token，不仅每轮推理都要重复消耗巨量输入成本，更糟糕的是：海量低频细则（比如前端 CSS 命名规则、旧版导出脚本说明）会直接稀释核心红线（如“严禁修改历史 Flyway SQL”）的注意力权重，导致规则遵从率断崖式跌破 60%。

**3.3**架构破局：非确定性“指导面”与确定性“控制面”彻底分离

参考 Thoughtworks 规格驱动开发实践与 Claude Code / Cursor 工业级工作流，成熟企业团队必须把 Agentic Coding 基础设施严格切分为正交的双平面：

- 非确定性指导面（Guidance Plane） ：包含 EARS 规格文档、分层精简  `AGENTS.md`  与任务计划。它的本质是 概率引导 ——把模型的解空间从“全宇宙开源写法”收敛到“符合本仓库风格的高质量候选集”。但架构师必须清醒：文字提示永远存在被长上下文遗忘的概率，绝不能拿它当安全底线。
- 确定性控制面（Control Plane） ：包含 CLI 的  `permissions.deny`  硬禁止清单、  `PreToolUse / PostToolUse`  自动化 Hooks、静态安全扫描、  `ArchUnit`  架构防腐测试与 AI-TDD 单元测试套件。它的本质是 100% 确定性代码门禁 ——哪怕模型突发幻觉试图删库、改历史迁移脚本或在 Controller 写 SQL，都会被控制面毫秒级物理拦断并把报错直接打回给 Agent 修正。

> 架构师洞见：判断一条规则该写进 AGENTS.md 还是写成控制面门禁？
> 用一条极简单的分水岭：凡是「一旦违背就会造成数据事故、安全泄露、架构腐化或编译失败」的红线（如禁止修改 migrations/、禁止 Controller 调 DAO、禁止执行 rm -rf），必须下沉到确定性控制面（Hooks / Deny Rules / ArchUnit）；AGENTS.md 里只保留那些无法纯静态检测的领域约定、构建命令与模块导航。

图 3-1：工业级 Agentic Coding 双平面分离架构——非确定性指导面 × 确定性控制面

### 第 4 章 非确定性指导面工程：EARS 规格语法与分层 AGENTS.md

**4.1**用 IEEE EARS 语法消灭需求歧义：让 AI 在写第一行代码前看清全貌

英国罗尔斯·罗伊斯（Rolls-Royce）工程师 Alistair Mavin 等人在 **IEEE RE 2009** 提出的 **EARS（Easy Approach to Requirements Syntax）** 原本用于航空发动机等高可靠嵌入式系统，如今却成了 Spec-Driven Agentic Coding 最趁手的需求建模语言。原因很简单：它只用五种固定句式就把自然语言里的隐藏前提、触发事件和异常分支全部逼了出来：

| EARS 句式类型 | 标准句式模板 | 供应链金融提现场景落盘示例 |
| --- | --- | --- |
| ** 1. 普遍约束 (Ubiquitous) ** | THE SYSTEM SHALL  | THE SYSTEM SHALL 对所有提现响应统一使用 ApiResult 包装并记录审计 TraceId。 |
| ** 2. 事件驱动 (Event-Driven) ** | WHEN , THE SYSTEM SHALL  | WHEN 收到商户提现请求时，THE SYSTEM SHALL 以 (merchant_id, request_no) 申请 Redis 幂等锁。 |
| ** 3. 状态驱动 (State-Driven) ** | WHILE , THE SYSTEM SHALL  | WHILE 商户账户处于风控冻结态时，THE SYSTEM SHALL 直接拒绝提现并返回 ERR_ACC_FROZEN。 |
| ** 4. 异常分支 (Unwanted) ** | IF , THEN THE SYSTEM SHALL  | IF 单笔提现金额超过 50,000 元，THEN THE SYSTEM SHALL 落库待审单并触发人工复核，禁止直连出款。 |
| ** 5. 可选特性 (Optional) ** | WHERE , THE SYSTEM SHALL  | WHERE 商户开通跨境多币种结算时，THE SYSTEM SHALL 锁定实时牌价 5 分钟再扣减余额。 |

把第一章那句引发 6 笔双花出款的口语需求改写成一份 25 行的 EARS Spec 后，模型连一次幂等锁和事务边界都没漏过：

代码清单 4-1｜specs/SPEC-2026-042_merchant_withdraw.md（高密度 EARS 规格契约）（15 行）

```
# SPEC-2026-042: 商户大额提现拦截与幂等重试## 1. 改动边界（Scope Guard）- 仅允许修改: withdraw-service/src/main/java/.../service/WithdrawService.java- 严禁修改: db/migration/ 下任何历史 SQL、公共 ApiResult 类## 2. EARS 行为规格- [REQ-1] WHEN 收到提现请求，THE SYSTEM SHALL 以 (merchantId, bizOrderNo) 写入唯一索引幂等表，重复请求直接返回原结果。- [REQ-2] IF 单笔金额 > 50000.00 CNY，THEN THE SYSTEM SHALL 状态置为 PENDING_APPROVAL 并发布审批事件，严禁调用银行出款接口。- [REQ-3] IF 下游银行网关返回 READ_TIMEOUT，THEN THE SYSTEM SHALL 置为 UNKNOWN_PENDING 交由定时对账任务查证，严禁在同步链路直接重试出款！- [REQ-4] THE SYSTEM SHALL 所有余额扣减在数据库行锁 SELECT ... FOR UPDATE 下执行，保证单商户并发零超扣。## 3. 验收测试矩阵（先红灯后实现）- T1: 并发 20 线程提交同一 bizOrderNo，仅落库 1 笔出款且余额扣减 1 次。- T2: 金额 50000.01 元触发 PENDING_APPROVAL，Mock 银行客户端调用次数 == 0。- T3: 模拟银行超时，系统返回 UNKNOWN_PENDING 且同步重试次数 == 0。
```

**4.2**根目录 AGENTS.md 瘦身铁律：严格 ≤ 100 行，按目录渐进加载

为了根治第一章“2,600 行规则文件导致遵从率跌到 54%”的惨剧，我们把根目录  `AGENTS.md`  强制压到 **60～80 行以内**，只写全仓最高频的构建命令、核心架构边界与绝对禁止事项；把支付、清分、对账等业务域的细节规范拆分到对应子目录（如  `withdraw-service/AGENTS.md` ），让 Coding Agent 在进入具体模块时按需渐进加载，既省 Token 又把规则遵从率拉回 **95%+**：

代码清单 4-2｜仓库根目录 AGENTS.md（精炼高密度生产范例）（20 行）

```
# Repository Engineering Guide (AGENTS.md)## 1. 核心构建与定向测试命令（修改后必跑）- 编译与单测: `mvn test -pl <module> -Dtest=<TestClass> -q`- 架构防腐检查: `mvn test -pl architecture-guard -Dtest=ArchitectureGuardTest`- 代码格式检查: `mvn spotless:check`## 2. 全局架构红线（由 ArchUnit 强制校验）- 分层调用严格遵循: `controller -> application -> domain -> infrastructure`- 严禁在 Controller 层注入 Repository / Mapper / JdbcTemplate。- 所有外部 HTTP 接口必须返回 `ApiResult<T>`，业务异常统一抛出 `BizException`。- 金额字段一律使用 `BigDecimal` 或整数“分（long）”，严禁 `double/float`。## 3. 绝对禁止操作（同时受 Control Plane Deny 拦截）- 严禁修改 `db/migration/` 中已提交的历史 Flyway SQL 脚本。- 严禁在代码中硬编码任何密钥、AK/SK 或脱敏前的客户银行卡号。## 4. 局部模块文档导航（按需读取）- 提现与清分域详细状态机见: `withdraw-service/AGENTS.md`- 银行渠道对接契约见: `channel-gateway/AGENTS.md`
```

**4.3**分层规则目录树与上下文 Token 预算实测：从 18,000 Token 压回 1,400 Token

很多团队在清理根目录  `AGENTS.md`  时会有顾虑：“把 2,600 行删到 80 行，那支付状态机、渠道对账签名规则放哪儿？”答案不是删掉知识，而是**按代码目录就近分层挂载（Progressive Disclosure）**。主流 Coding Agent（如 Claude Code、Cursor Agent）均支持按当前编辑文件的路径逐级合并最近祖先目录的规则文件。改造后的目录结构如下：

- 第 1 层 · 仓库根规则（./AGENTS.md，~75 行 / 900 Token） ：全局高频构建命令、分层红线、禁止触碰的敏感目录，以及指向各业务域子文档的一行索引。每次会话必载，开销不到总上下文的 1%。
- 第 2 层 · 业务域局部规则（./withdraw-service/AGENTS.md，~60 行 / 500 Token） ：仅当 Agent 读取或修改提现模块源码时才动态加载，写清提现状态机流转图、幂等键格式与行锁规范，与无关模块彻底隔离。
- 第 3 层 · 需求级临时规格（./specs/SPEC-2026-042.md，~30 行 / 400 Token） ：随本次需求单创建，明确本次改动的文件白名单与 EARS 验收矩阵，PR 合入后归档，绝不污染常驻规则上下文。

| 规则组织形态 | 常驻 Token 占用 | 多轮改代码后规则遵从率 | 维护成本与典型问题 |
| --- | --- | --- | --- |
| ** 扁平巨型手册（根目录 2,600 行） ** | ~18,000 Tokens | 54%（中段红线高频遗忘） | 极高；任何模块改规范都要改全仓文件，噪音爆炸 |
| ** 无规则裸奔（口头临时粘贴） ** | 0 ～ 500 Tokens | 31%（全靠个人记忆与运气） | 规范无法沉淀到团队资产，新人与老手产出差距极大 |
| ** 三层渐进加载（根+子域+Spec） ** | ** ~1,400 Tokens（降 92%） ** | ** 95.6%（配合控制面 100%） ** | 低；规范随代码目录就近演进，PR 可同步更新局部文档 |

判断一句话配不配写进根目录  `AGENTS.md` ，团队立了一条极简的**“三问剪枝法则”**：第一，这句话能不能直接写成 Linter / ArchUnit 门禁？（能就别写文字）；第二，它是不是跨 3 个以上子模块都会踩到的高频坑？（不是就下沉到子目录）；第三，删掉这句话后，Agent 在真实任务里真的会犯错吗？（不会就立刻删掉，给核心红线腾出注意力预算）。

### 第 5 章 确定性控制面工程：Hooks、Deny Rules 与 ArchUnit 架构防腐

**5.1**把高危命令与自动回归变成 CLI 级硬护栏

在仓库里配好  `AGENTS.md`  只是第一步。如果 Agent 依然能执行  `git reset --hard` 、读取生产  `.env`  或者改完代码不跑单测就宣称“已完成”，事故迟早重演。现代 Agentic CLI（如 Claude Code 等）原生支持将确定性拦截钩子直接写入仓库版本控制配置（如  `.claude/settings.json` ），全员拉取仓库即自动生效：

代码清单 5-1｜.claude/settings.json（高危命令物理封杀 + 编辑后自动门禁 Hook）（24 行）

```
{  "permissions": {    "deny": [      "Bash(rm -rf *)",      "Bash(git push --force *)",      "Bash(git reset --hard *)",      "Edit(db/migration/**)",      "Read(.env*)"    ]  },  "hooks": {    "PostToolUse": [      {        "matcher": "Edit|Write",        "hooks": [          {            "type": "command",            "command": "mvn spotless:apply -q && mvn test -pl architecture-guard -q"          }        ]      }    ]  }}
```

这段不到 25 行的配置在团队里立竿见影地消除了两类事故：第一， `Edit(db/migration/**)`  与  `Bash(git reset --hard *)`  从工具权限层直接锁死，模型连尝试的机会都没有；第二，每当 Agent 修改完 Java 文件， `PostToolUse`  自动触发代码格式化与架构防腐检查，只要退出码非 0，错误堆栈立刻作为观测结果打回给 Agent，逼着它在向人类汇报前自己把问题修绿。

**5.2**把“文字规范”编译成可执行单测：ArchUnit 架构防腐门禁

针对 Java / Spring Boot 中大型后端仓库，防止 AI 代码腐化架构最狠的一招，是把架构师嘴上天天强调的规矩直接写成 **ArchUnit 单元测试**（Python 生态可用  `import-linter` ，Go 生态可用  `depguard` ，前端可用  `eslint-plugin-boundaries` ）。一旦 AI 在 Controller 里偷写了 SQL 或者自造了新的返回包装类，单测在 3 秒内直接爆红：

代码清单 6-1｜ArchitectureGuardTest.java（把架构红线变成 100% 确定性编译门禁）（28 行）

```
import com.tngtech.archunit.junit.AnalyzeClasses;import com.tngtech.archunit.junit.ArchTest;import com.tngtech.archunit.lang.ArchRule;importstatic com.tngtech.archunit.lang.syntax.ArchRuleDefinition.*;@AnalyzeClasses(packages = "com.fintech.clearing")publicclass ArchitectureGuardTest {    @ArchTest    staticfinal ArchRule controllers_must_not_touch_db =        noClasses().that().resideInAPackage("..controller..")            .should().dependOnClassesThat()            .resideInAnyPackage("..repository..", "..mapper..", "org.springframework.jdbc..")            .because("Controller 严禁直接访问数据库或注入 JdbcTemplate");    @ArchTest    staticfinal ArchRule controllers_must_return_api_result =        methods().that().arePublic()            .and().areDeclaredInClassesThat().resideInAPackage("..controller..")            .should().haveRawReturnType("com.fintech.clearing.common.ApiResult")            .because("所有对外 HTTP 接口必须统一返回 ApiResult<T>，禁止自造 DTO");    @ArchTest    staticfinal ArchRule no_float_double_in_money_domain =        fields().that().areDeclaredInClassesThat().resideInAPackage("..domain.money..")            .should().notHaveRawType(double.class).andShould().notHaveRawType(float.class)            .because("资金域严禁使用 float/double，必须使用 BigDecimal 或整数分");}
```

> 底层原理：为什么 AI-TDD（先红灯后实现）比先写代码再补单测有效 5 倍？
> 如果你让 AI 先写业务代码再补单元测试，它大概率会“照着有 Bug 的实现去写迎合型测试”，把错误逻辑写成绿色通过的断言！相反，在 AI-TDD 工作流里，研发只需先依据 EARS Spec 让 Agent 写出覆盖并发、边界与异常的失败测试（人工花 3 分钟就能审完几十行测试用例），确认运行呈红灯后，再放手让 Agent 迭代实现直到全部转绿。人审测试的认知负荷不到审业务实现的五分之一，却把业务正确性锁死在了确定性断言里。

**5.3**本地 Hook × CI/CD 双锁防绕过与单 PR 400 行 Diff 熔断

架构落地最怕“防君子不防小人”。本地 CLI 的  `PostToolUse`  Hook 虽然能把 90% 的低级违规挡在提交前，但在真实 45 人团队里，总有人在不同 IDE 之间切换、手抖敲了  `git commit --no-verify` ，或者忘记更新本地配置。因此，生产级控制面必须采用**“本地即时纠偏 + 远端 CI 终极硬锁”双保险**——本地 Hook 负责秒级反馈省时间，CI 流水线负责在合入  `main`  前做不可绕过的最终裁决。

我们在 GitLab CI 的 Merge Request 阶段加装了一份不到 30 行的轻量级确定性守卫脚本，专门锁死团队最痛的三条红线：**禁止修改历史 Flyway SQL、强制通过 ArchUnit 架构单测、拦截超过 400 行有效业务代码的巨型 PR**（除非打上经 Tech Lead 审批的  `large-pr-approved`  标签）：

代码清单 5-2｜scripts/check_pr_guard.sh（CI 终极硬锁：历史 SQL 不可变 + 400 行 Diff 熔断）（21 行）

```
#!/usr/bin/env bashset -euo pipefailBASE="origin/${CI_MERGE_REQUEST_TARGET_BRANCH_NAME:-main}"# 1. 绝对红线：禁止修改或删除历史 Flyway SQL（仅允许新增 A 状态文件）BAD_SQL=$(git diff --name-status "${BASE}...HEAD" -- 'db/migration/*.sql' | awk '$1 != "A" {print $2}')if [ -n "${BAD_SQL}" ]; then  echo "❌ 拦截：严禁修改或删除已提交的历史 Flyway 迁移脚本: ${BAD_SQL}"  exit 1fi# 2. 认知带宽红线：统计非测试/非自动生成代码的新增+修改行数，硬卡 400 行DIFF_LINES=$(git diff --numstat "${BASE}...HEAD" -- '*.java' ':!*Test.java' | awk '{s+=$1+$2} END {print s+0}')if [ "${DIFF_LINES}" -gt 400 ] && [ "${ALLOW_LARGE_PR:-false}" != "true" ]; then  echo "❌ 拦截：当前业务代码 Diff 为 ${DIFF_LINES} 行（上限 400 行），请按 EARS Spec 拆分为小 PR！"  exit 1fi# 3. 架构防腐终极核验：全仓运行 ArchUnitmvn test -pl architecture-guard -Dtest=ArchitectureGuardTest -qecho "✅ CI 确定性控制面全部放行（有效业务 Diff: ${DIFF_LINES} 行）"
```

这条 400 行硬熔断上线第一周，团队里抱怨声最大——但两周后成了 Tech Lead 们最拥护的规则。因为它从物理上倒逼开发者在写 Spec 阶段就把大需求拆成“数据契约 → 领域服务 → 接口适配”三个独立原子任务，每个 PR 干净利落，评审人 20 分钟就能看透每一行并发边界，再也不用对着两千行“AI 混装包”硬着头皮点通过。

### 第 6 章 多 Agent 并行实战：Git Worktree 隔离、6 周效能大盘与 Checklist

**6.1**Git Worktree 物理隔离：彻底消灭多 Agent 工作区踩踏

解决第一章“现场 ④”多 Agent 并发踩踏的零成本银弹，是 Git 原生自带的  `git worktree` 。它共享同一个底层  `.git`  对象库（几乎不额外占磁盘，创建耗时不到 1 秒），却为每个 Agent 任务分配完全独立的物理文件夹与独立分支。你可以同时开三个终端，让 Agent A 修 Bug、Agent B 开发新特性、Agent C 跑历史单测补全，彼此文件锁与构建产物完全隔离：

代码清单 6-2｜spawn_agent_worktree.sh（一键创建隔离沙箱分支与 Agent 工作目录）（14 行）

```
#!/usr/bin/env bashset -euo pipefailTASK_NAME="${1:?用法: ./spawn_agent_worktree.sh feat-withdraw-guard}"BASE_BRANCH="${2:-main}"WT_DIR="../wt-${TASK_NAME}"# 1. 从最新基线切出独立分支与独立物理工作目录，杜绝主目录污染git fetch origin "${BASE_BRANCH}" --quietgit worktree add -b "agent/${TASK_NAME}" "${WT_DIR}" "origin/${BASE_BRANCH}"# 2. 进入隔离目录，提示研发启动带控制面 Hooks 的 Coding Agentecho "✅ 已创建物理隔离工作区: ${WT_DIR} (分支: agent/${TASK_NAME})"echo "👉 执行: cd ${WT_DIR} && claude   # 完成后用 git worktree remove ${WT_DIR} 清理"
```

图 5-1：基于 Git Worktree 的多 Agent 并行研发闭环（AI-TDD × 自动门禁 × 轻量人工 Review）

**6.2**45 人团队 6 周实测大盘：从“失控返工”到“稳态提效 2.1 倍”

这套「EARS Spec + 分层精简 AGENTS.md + Hooks/Deny 控制面 + ArchUnit 防腐 + AI-TDD + Git Worktree」体系在 45 人团队全员推行 6 周后，我们拉取了 GitLab 与 CI/CD 流水线的真实工程度量数据，对比三阶段变化：

| 核心研发效能与质量指标 | 传统手工编码基线 | Vibe Coding 失控期（前 3 周） | Spec-Driven Agentic Coding（稳态 6 周） |
| --- | --- | --- | --- |
| ** 单 PR 平均代码 Diff 行数 ** | 310 行 | 1,850 行（评审崩盘） | ** 380 行（按 Spec 切片） ** |
| ** Tech Lead 单 PR Review 耗时 ** | 1.2 小时 | 6.8 小时（× 5.6） | ** 0.55 小时（聚焦架构/边界） ** |
| ** PR 合入后返工率 ** | 14.2% | 38.4% | ** 6.2% ** |
| ** 架构分层/规范违例数（周均） ** | 3.5 次 | 27.0 次 | ** 0 次合入（ArchUnit 拦截） ** |
| ** 核心业务需求端到端交付周期 ** | 5.4 天 | 6.1 天（被返工拖慢） | ** 2.5 天（净提效 2.16×） ** |
| ** 预发/线上 P1 级逻辑缺陷 ** | 1.8 个/月 | 7 个/3 周（含双花） | ** 0.5 个/月（AI-TDD 守门） ** |

数据揭示了一个极具反直觉的事实：**无护栏的 Vibe Coding 虽然让打字速度快了 2.6 倍，但因为评审拥堵与返工雪崩，需求端到端交付周期反而从 5.4 天变慢到了 6.1 天！**只有加上 Spec 规格与确定性控制面，AI 的生成速度才能真正转化成团队的净交付效能。

**6.3**架构师 Checklist：团队落地 Agentic Coding 必查 6 项

| 检查项 | 关键配置 / 落地机制 | 生产环境推荐基线 |
| --- | --- | --- |
| ** 1. 根目录规则瘦身 ** | 审计根目录 AGENTS.md / CLAUDE.md 行数 | 严格控制在 100 行以内，业务域细则下沉至子目录按需加载 |
| ** 2. 高危操作硬封杀 ** | 配置 CLI permissions.deny 拒绝清单 | 物理禁止 rm -rf、git reset --hard、强推主分支与修改历史 SQL |
| ** 3. 架构红线单测化 ** | 引入 ArchUnit / import-linter / depguard | 把分层约束、统一返回包装、金额类型写成自动化单测接入 PostToolUse |
| ** 4. AI-TDD 红灯前置 ** | 复杂需求强制先审 EARS Spec 与失败单测 | 先确认测试用例覆盖并发与异常边界呈红灯，再放手让 Agent 实现 |
| ** 5. 单 PR 体积上限 ** | 在 CI 设置 Diff 行数告警阈值 | 按 Spec 任务切片，建议单 PR 控制在 400 行以内，杜绝 2,000 行巨型 PR |
| ** 6. 多任务 Worktree 隔离 ** | 为并行 Agent 封装 git worktree 启动脚本 | 严禁两个 Agent 同时操作同一工作目录，合入后自动清理 worktree |

**6.4**存量百万行老仓库的“零痛感三周渐进改造路线图”

很多架构师看完这套体系会问一个非常现实的问题：“我们仓库已经跑了七八年、有上百万行历史遗留代码，里面本来就有一堆 Controller 调 Mapper 的老债。如果现在把 ArchUnit 和 400 行门禁一刀切上线，全仓 CI 岂不是瞬间全红、业务直接停摆？”

答案是绝不搞休克疗法。我们在这支 45 人团队里跑通的是一套**“存量冻结、增量严控、三周无痛切换”**的渐进路线，期间正常业务迭代一天没停：

- 第 1 周 · 先止血（冻结最痛的物理事故） ：全仓合并一份 ≤80 行的根目录  `AGENTS.md`  与  `.claude/settings.json`  拒绝清单，先把  `rm -rf`  、  `git reset --hard`  、篡改  `db/migration/`  和读取  `.env`  从权限层彻底物理封死；同时在 CI 上线历史 SQL 不可变检查，零成本消灭预发环境崩溃风险。
- 第 2 周 · 锁增量（用 ArchUnit FreezingArchRule 隔离历史旧债） ：ArchUnit 原生提供  `FreezingArchRule.freeze(rule)`  机制——首次运行时把老代码里已有的几百处分层违例拍成一份基线快照锁进仓库，此后只要老债不增加就不报错，但 任何新写或 AI 生成的代码只要敢多出 1 条违规，CI 立刻红灯阻断 。同步在核心支付/资金域强制启用 EARS Spec 模板与 400 行 Diff 软告警。
- 第 3 周 · 放产能（Worktree 并行 + AI-TDD 常态化） ：把 400 行 Diff 切换为硬阻断，在团队内推广  `spawn_agent_worktree.sh`  脚本与“先审 3 分钟失败单测、再放手让 Agent 跑绿”的 AI-TDD 节奏，并把 Tech Lead 的 PR Review 清单精简为只查领域建模、事务锁与权限边界三件事。

> 避坑提醒：千万别为了追求完美，在第一周就试图让 AI 重构全仓旧代码
> 存量系统最忌讳借着引入 AI Coding 的名义发动“全仓重构大跃进”。AI 在缺乏完整集成测试覆盖的老模块里做大面积重构，极易悄悄改坏隐藏在边角里的历史兼容逻辑。正确姿势是用 FreezingArchRule 划出“新旧隔离带”：老代码稳如泰山，新需求全部跑在 Spec + 控制面的高速轨道上，随着业务自然迭代逐步替换旧模块。

### 第 7 章 架构演进思考与未来方向

**7.1**当代码越来越像“编译产物”，工程师的真正护城河在哪里？

把视角拉长到未来三到五年，随着后台异步 Coding Agent、云端隔离沙箱与仓库级多智能体协作的成熟，软件研发正在发生一次不可逆的角色迁移：

- 1. Spec-as-Asset（规格即核心资产） ：过去需求文档写完就烂在 Wiki 里，代码才是唯一真相；未来，与自动化验收测试集双向绑定的 EARS / OpenSpec 规格文档，将取代手写样板代码成为团队最值钱的长期资产——只要规格和测试套件足够严密，底层代码随时可以让下一代模型重新生成或跨语言重构。
- 2. 多 Agent 异构互审（Builder × Reviewer × Security Auditor） ：单一模型容易陷入自身盲区，未来的流水线会在隔离沙箱里并行拉起不同职责的 Agent：Builder 按 Spec 写实现，Reviewer 对照 EARS 逐条核查遗漏分支，Security Auditor 专门模拟越权与并发竞态攻击，三方全部通过后再呈给人类做最终架构拍板。
- 3. 资深工程师的核心壁垒重构 ：手写复杂 CRUD 或背诵框架 API 的含金量会迅速归零，但 领域建模能力、拆解复杂系统边界的直觉、定义无歧义验收标准的能力，以及设计确定性防线（控制面）的系统工程功底 ，将成为 AI 时代高薪架构师最难被替代的硬通货。

**7.2**组织与考核升级：AI 时代千万别再拿“代码行数”考核研发

工具链和双平面门禁全跑通后，最后一个决定团队能否长期稳态提效的开关是**效能度量指标的切换**。如果管理层依然用“人均新增代码行数”或“AI 代码生成占比”来做绩效看板，团队马上会进入反向激励——所有人都在制造冗余样板代码、把 80 行能写完的逻辑拆成 400 行，把控制面好不容易压下来的评审拥堵重新塞满。

- 指标 ①｜有效变更前置时间（Lead Time for Changes） ：衡量从 EARS Spec 定稿到 PR 通过 CI 门禁并稳定上生产的总耗时，而非单纯的编码敲字时间——这是识别“写得飞快但卡死在 Review 与返工”的照妖镜。
- 指标 ②｜14 天代码回滚与返工率（Churn & Rework Rate） ：统计代码合入主干后 14 天内被再次修改或回滚的比例。健康的 Agentic Coding 团队应把该指标压在 8% 以下 ，一旦飙升说明 Spec 粒度过粗或 AI-TDD 覆盖不足。
- 指标 ③｜自动化门禁一次通过率与人工 Review 等待时长 ：把 Tech Lead 从机械查错里解放出来后，重点盯防单 PR 等待评审时间（目标 ≤ 2 小时），防止小 PR 再次堆积成批量发版瓶颈。

> 本篇结语与下篇预告：用 Spec 收敛概率，用控制面锁死底线
> AI 编程不是给团队发一把更快的电锯让大家比赛砍树，而是重建一整套适配概率编码器的工程纪律：用 EARS 规格消灭需求留白，用百行精简 AGENTS.md 守住注意力，用 Deny Rules、PostToolUse Hooks 和 ArchUnit 筑牢确定性控制面，再用 AI-TDD 与 Git Worktree 释放多 Agent 并行产能。**📌 第一季收官预告（第 08 篇）**：《阶段实战：从零搭建高可靠 AI 业务底座——整合上下文分层、双层契约、零信任工具网关与快慢推理路由的开源脚手架 v0.1》。

💬 粉丝互动与架构师交流区

**🔥 互动一｜「AI 写代码帮倒忙最离谱的一次」评论区接龙**你们团队推行 AI Coding（Cursor / Claude Code / Copilot）后，遇到过最让人血压飙升的翻车是什么？是 AI 顺手改了历史 SQL 迁移脚本、造了一套谁也看不懂的新轮子，还是提了个 3,000 行 Diff 把评审人直接干沉默？欢迎在评论区聊聊你当时的治堵姿势，精选实战经验直接置顶！

**🗳️ 互动二｜你们团队当前的 AI 研发工作流处在哪一阶段？（评论区扣数字）**• 扣 **1**：个人自由使用阶段，还在聊一句生成一段代码（Vibe Coding）• 扣 **2**：仓库里已经写了 AGENTS.md / Rules，但还没配齐 Hooks、ArchUnit 和 AI-TDD 硬门禁• 扣 **3**：已落地「EARS 规格 + 确定性控制面门禁 + Git Worktree 多 Agent 并行」工程流

**📦 互动三｜本文 Spec 模板与控制面配置包领取**公众号后台回复关键词  `规范07` ，即可获取本文 **EARS 规格模板 + 根目录 AGENTS.md 范例 + Hooks/Deny 配置 + ArchUnit 防腐测试 + Worktree 脚本** 完整工具包，以及文中 3 张高清矢量架构图原图。

**🤝 团队落地转发建议**：如果你正准备在团队里治理 AI 代码质量、或者正在头疼 PR Review 爆仓，强烈建议把本文 **第 3 章双平面架构图** 和 **第 6 章 6 项落地 Checklist** 转发给团队 Tech Lead 和效能同学。觉得干货扎实，欢迎顺手点个 **【赞】+【在看】+【收藏】**！

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzIwMTI1MDU3MQ%3D%3D&mid=2247484866&idx=1&sn=044b6645c52a42d6d6fe6c87cae3a3ef&chksm=97c01bdbb3bdf2d9ba1a35f80d6172f8a104efe99925378cc577287f5b795ce695b90027cf1c
