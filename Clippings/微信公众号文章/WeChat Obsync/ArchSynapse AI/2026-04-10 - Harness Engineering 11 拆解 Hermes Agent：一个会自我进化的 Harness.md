---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039714&idx=1&sn=69c37a3ea0dea4f1c874ed4d8bf153f1&chksm=81201377b6579a61427d325e31a39cc4bb0bf94e0b63bb797655e8b9bfd000cb996bfc3976d5"
title: "Harness Engineering 11 | 拆解 Hermes Agent：一个会自我进化的 Harness"
account: "ArchSynapse AI"
published_at: "2026-04-10 22:32:10"
saved_at: "2026-11-15 13:36:02"
sync_id: "art_f74554f91b81420ca98ebaf57966f038"
parse_status: "ok"
---

# Harness Engineering 11 | 拆解 Hermes Agent：一个会自我进化的 Harness

# 园林尽扫西风去，惟有黄花不负秋

> 前面拆的所有 Harness 都是静态的——部署什么样就是什么样。这一讲拆一个活的。它会从经验中创建技能，会自主决定什么值得记住，会在运行中变得越来越强。当 Harness 从"管理 Agent"变成"跟 Agent 一起成长"，设计会发生什么变化？

## 开篇

回顾一下前面五篇，我们拆过的 Harness 有一个共同特征：**它们都是静态的。**

DeerFlow 的 14 个中间件、DeepAgents 的 11 个中间件、OpenClaw 的六道防线、Suna 的双反馈系统、OpenHarness 的五个骨架零件——部署的时候是什么样，运行一个月后还是什么样。Agent 在成长，但 Harness 不动。

今天要拆的 Hermes Agent 打破了这个假设。

Hermes Agent 来自 Nous Research——就是训练 Hermes 系列开源模型（Hermes-2、Hermes-3）的那个团队。25.8k Star，258 位贡献者。它的标语是"The agent that grows with you"—— **一个跟你一起成长的 Agent**。

"成长"不是营销话术。Hermes Agent 内置了一个完整的**闭环学习系统**：Agent 在工作中遇到复杂任务时，会**自动创建可复用的技能文件**；下次遇到类似任务时，加载这些技能直接执行，不需要重新摸索。技能可以被修正、优化、渐进式改良。Agent 还会定期评估对话中哪些信息值得持久化为记忆。

这意味着 Hermes Agent 的 Harness 不只是"管理 Agent 的基础设施"——它还是一个**学习基础设施**。约束层不只要防止 Agent 做坏事，还要防止 Agent 学到坏东西。状态持久化不只要保存会话历史，还要管理一个不断膨胀的知识库。反馈循环不只要检测死循环，还要识别"值得学习的时刻"。

这一讲，我用五大组件框架来拆解 Hermes Agent，但你会发现——当"学习"成为一等公民，每个组件的职责都在扩展。

## 项目全貌：一个活在你服务器上的 Agent

Hermes Agent 不是一个库，不是一个 SDK。它是一个**常驻进程**——部署在你的服务器上，7x24 小时运行，同时服务 CLI、Telegram、Discord、Slack、WhatsApp、Signal、邮件等多个渠道。

架构分三层：

```
┌─────────────────────────────────────────────┐
│  UI 层                                       │
│  CLI / Gateway（多平台）/ ACP 适配器 / Cron    │
└──────────────┬──────────────────────────────┘
               │
┌──────────────▼──────────────────────────────┐
│  Agent 核心                                  │
│  AIAgent 类（run_agent.py，~9,000 行）        │
│  提示词构建 / 上下文压缩 / 记忆管理 / 模型路由    │
└──────────────┬──────────────────────────────┘
               │
┌──────────────▼──────────────────────────────┐
│  执行层                                      │
│  工具注册表 / 6 种终端环境 / 40+ 工具           │
└─────────────────────────────────────────────┘
```

核心技术栈：

- Python（93%），包管理用  `uv`  （Rust 实现）
- 数据库：SQLite（WAL 模式 + FTS5 全文搜索）
- 终端 UI：Rich + prompt_toolkit
- 异步模型：线程局部事件循环（每个 worker 一个），主线程持久循环
- 支持 200+ 模型（通过 OpenRouter），包括国内模型（z.ai、Kimi、MiniMax、DashScope）

跟前面项目的定位对比：

| 项目 | 核心差异 |
| --- | --- |
| Claude Code | 无状态会话，不跨会话学习 |
| DeerFlow | 工作流编排，不自主创建技能 |
| OpenClaw | 跨平台助理，不自我进化 |
| Suna | 全能容器，对抗性验证但不学习 |
| OpenHarness | 骨架参考实现，无学习机制 |
| ** Hermes Agent ** | ** 闭环学习：从经验中创建技能、优化技能、积累记忆 ** |

## 组件一：约束层——五道防线，安全扫描纵深到技能文件

Hermes Agent 的约束层是所有项目里**扫描深度最大**的。原因很直接：当 Agent 可以自主创建技能文件时，技能文件本身就成了一个攻击面。

### 第一道防线：迭代预算

 `IterationBudget`  是一个线程安全的计数器，限制每个会话的工具调用轮次：

| 角色 | 默认上限 |
| --- | --- |
| 主 Agent | 90 次 |
| 子 Agent | 50 次 |

一个巧妙的细节： `execute_code` （代码执行）的迭代次数会被**退还**到预算中。为什么？因为代码执行本身是一个沙箱内的独立循环，不应该消耗主循环的预算。

预算压力警告在 70% 和 90% 时注入到工具结果中—— **注意是注入到工具结果中，不是系统消息**。这些警告是临时的，在历史记录回放时会被剥离，不污染持久化的对话历史。

### 第二道防线：破坏性命令检测

 `tools/approval.py`  用 **30+ 正则模式**匹配危险操作：

-  `rm -rf`  、  `git reset --hard`  、SQL  `DROP`
- 终止 Hermes 自身进程
- pipe-to-shell（  `curl | bash`  ）
- ……

检测到后，触发审批流程。三种审批作用域：

| 作用域 | 说明 |
| --- | --- |
| 一次性（once） | 只允许这一次 |
| 会话级（session） | 本次会话内允许同类操作 |
| 永久（permanent） | 加入永久允许列表 |

Gateway 模式下，审批通过队列阻塞实现，每个会话用独立的  `threading.Event` 。超时时间：CLI 60 秒，Gateway 300 秒。

还有一个**智能审批模式**：用一个辅助 LLM 来评估操作的风险等级。这在前面的项目里没见过——用 AI 来守护 AI。

### 第三道防线：技能文件安全扫描

这是 Hermes Agent 独有的、也是最精密的约束层。

 `tools/skills_guard.py`  实现了一个**四阶段扫描管线**，所有技能文件在被加载或创建时都要通过：

```
阶段 1：结构检查
  - 最多 50 个文件
  - 总大小不超过 1MB
  - 单文件不超过 256KB
  - 不允许二进制可执行文件

阶段 2：90+ 正则模式扫描（15 个威胁类别）
  - 数据窃取
  - 提示词注入（15+ 模式）
  - 破坏性操作
  - 持久化后门（cron、SSH）
  - 反向 Shell
  - 混淆（base64/eval 链）
  - 权限提升
  - 供应链攻击
  - 凭证暴露
  - ……

阶段 3：不可见 Unicode 检测
  - 零宽字符、方向控制符等

阶段 4：LLM 语义审计（可选）
  - 用 LLM 评估技能文件的整体意图
```

为什么需要这么深的扫描？因为技能文件是 **Agent 自己写的**。一个被提示词注入攻击的 Agent 可能会写出包含后门的技能文件。如果这个技能文件被持久化并在未来的会话中加载——攻击就从一次性的变成了**持久性的**。

技能文件有四个信任等级： `builtin`  >  `trusted`  >  `community`  >  `agent-created` 。Agent 自己创建的技能信任等级最低，扫描最严格。

### 第四道防线：Tirith 安全扫描

 `tools/tirith_security.py`  调用一个外部二进制文件做命令级安全扫描，检测同形字 URL、pipe-to-interpreter 模式、终端注入等。

这个二进制文件自身也经过 SHA-256 + cosign 出处验证—— **验证安全工具本身是否安全**。支持 fail-open 和 fail-closed 两种策略。

### 第五道防线：提示词注入检测

 `agent/prompt_builder.py`  中的  `_scan_context_content()`  在内容进入系统提示词之前做扫描：

- "ignore previous instructions" 模式
- HTML 注释注入
- 隐藏 div 标签
- 不可见 Unicode
- 凭证窃取模式

记忆工具在持久化条目之前也会做同样的扫描—— **防止注入攻击通过记忆系统跨会话传播**。

### 约束层对比

|  | Hermes Agent | Suna | OpenClaw | DeerFlow |
| --- | --- | --- | --- | --- |
| 迭代控制 | IterationBudget（预算制 + 退还） | Autowork 安全门（四道） | 无专用机制 | max_turns |
| 命令审批 | 30+ 模式 + 智能审批 | 无 | 平台命令白名单 | 沙箱审计 |
| ** 技能/文件扫描 ** | ** 四阶段管线 + 90+ 模式 ** | 无 | 无 | 无 |
| 注入检测 | 上下文 + 记忆双重扫描 | 无 | DM 配对码 | 无 |
| 信任分级 | 四级信任等级 | Markdown RBAC | 工具策略 | Protocol Guardrail |

## 组件二：验证层——多层容错 + 写入鲁棒性

### 模型故障转移

当主模型因限速或过载不可用时， `_try_activate_fallback()`  自动切换到备用模型列表。每轮切换前做状态快照（ `_primary_runtime` ），确保下一轮可以用干净状态重试。

### 空响应分类

 `_classify_empty_content_response()`  处理一个 LLM 的常见问题：模型只输出了思维链（ `<think>`  块）但没有实际内容。它把空响应分为三种情况：

- 需要压缩上下文（上下文太长导致模型"失语"）
- 可以从思维链中抢救有用信息
- 正常重试

这在其他项目里通常是一个 catch-all 的重试，Hermes Agent 做了更精细的分类处理。

### SQLite 写竞争处理

 `BEGIN IMMEDIATE`  + 应用层重试（15 次，20-150ms 随机抖动）。这打破了 SQLite 默认的确定性退避导致的"护航效应"——多个写入者以固定间隔重试，导致永远撞在一起。随机抖动让它们错开。

### 原子文件操作

记忆、技能、配置文件的写入全部使用**临时文件 + rename** 模式。写入过程中断电或崩溃不会损坏已有文件。

## 组件三：反馈循环——闭环学习系统

这是 Hermes Agent 与所有其他框架**最根本的差异**。

### 闭环学习的四个齿轮

**齿轮一：Agent 主动策展的记忆**

Hermes Agent 有一个"定期推动"机制：在可配置的间隔后，系统会注入一个内部提示，让 Agent 评估当前对话中**什么值得持久化为记忆**。

这不是自动保存一切，也不是等用户说"请记住这个"。而是 Agent 自己判断："这个信息在未来可能有用吗？" 这种主动策展避免了两个极端：记太多（记忆膨胀、噪音污染）和记太少（有价值的信息丢失）。

**齿轮二：自主技能创建**

当 Agent 完成一个任务，如果这个任务满足以下条件之一：

- 使用了 5 个以上的工具调用
- 包含错误恢复过程
- 用户做了修正

系统会触发**技能文件生成**——把这次任务的解决方案抽象成一个可复用的 SKILL.md 文件。

下次遇到类似任务时，Agent 不需要从头摸索，直接加载技能文件就能执行。

**齿轮三：技能渐进式改良**

 `skill_manage`  工具支持对已有技能做**补丁式更新**（优先于完全重写）。这意味着技能不是一次性创建的，而是在使用中不断优化的。

三级渐进式披露减少 token 消耗：先看技能列表 → 再看元数据 → 最后才加载完整内容。

**齿轮四：后台审查线程**

 `_spawn_background_review()`  创建一个隔离的 Agent 分支，在后台分析当前对话，建议记忆/技能的保存—— **不阻塞主会话**。

```
四个齿轮的闭环：
  任务执行 → 技能创建 → 下次执行更快 → 技能改良 → 再下次更快
       ↕              ↕
  记忆积累 → 上下文更丰富 → 决策更准确
```

### 预算压力预警

在迭代预算消耗 70% 时注入"注意"级别警告，90% 时注入"紧急"级别警告。这些警告被注入到工具结果中，让 Agent 在上下文中看到预算压力，主动调整行为——比如提前做总结、放弃不重要的子任务。

**关键设计：这些警告在历史持久化时被剥离。** 它们是临时的运行时信号，不应该污染持久化的对话记录。

### 跟其他项目的反馈循环对比

|  | Hermes Agent | Suna | DeerFlow | DeepAgents |
| --- | --- | --- | --- | --- |
| 核心机制 | 闭环学习（记忆 + 技能） | 对抗性验证 + 双系统联动 | 死循环检测 + Todo 补偿 | 自动摘要 + Ralph Mode |
| 学习能力 | 自主创建/改良技能 | 无 | 无 | 无 |
| 记忆策展 | Agent 主动评估 | 无 | 时间分层自动摘要 | AGENTS.md 手动 |
| 后台处理 | 后台审查线程 | 无 | 无 | 无 |
| 预算管理 | 压力注入（70%/90%） | 安全门（四道） | max_turns | max_turns |

## 组件四：状态持久化——四层记忆架构

### 第一层：提示词记忆（MEMORY.md + USER.md）

每次会话启动时加载，3,575 字符总上限。采用**冻结快照模式**：启动时捕获记忆快照，**整个会话期间不变**。

为什么冻结？因为 prompt caching。如果记忆在会话中途变化，系统提示词就变了，prompt cache 就失效了。冻结快照保证了缓存的稳定性。

工具可以在会话中修改记忆条目，修改立即持久化到磁盘——但只在下一个会话中生效。**当前会话的系统提示词不受影响。**

这是一个在"信息新鲜度"和"缓存效率"之间的精巧权衡。

### 第二层：会话搜索（SQLite FTS5）

所有历史会话都用 SQLite 的 FTS5 全文搜索索引。Agent 可以搜索过去的对话，找到相关信息。搜索结果会先经过 LLM 摘要再注入上下文——不是把原始对话片段塞进去，而是提取关键信息。

会话有**血缘链**（lineage）：当一个会话被压缩后开启新会话，新会话保留对旧会话的引用，标题也会延续（如"项目 #2"）。

自动清理：超过 90 天的会话被修剪。

### 第三层：技能（程序化记忆）

这是 Hermes Agent 独有的记忆层——不是数据记忆，而是**方法记忆**。

技能以 SKILL.md 文件存储，包含 YAML 前置元数据。三级渐进式披露减少 token 消耗。技能可以来自三个来源：内置、用户创建、Agent 自动创建。

### 第四层：用户建模（可选，Honcho）

通过 Honcho 插件提供被动式用户画像追踪，跨 12 个身份维度。这是可选的高级功能。

### 检查点管理器

 `tools/checkpoint_manager.py`  用**影子 Git 仓库**做文件恢复：

- 在  `~/.hermes/checkpoints/{sha256(dir)[:16]}/`  创建影子仓库
- 通过  `git add -A`  + commit 创建快照
- 通过  `git checkout <hash> -- <file>`  恢复，不移动 HEAD
- 去重：每个目录每轮只快照一次（  `_checkpointed_dirs`  集合）
- 限制：50,000 文件阈值，最多 50 个快照，排除 node_modules/.venv/.env

影子仓库不污染项目的 Git 历史——恢复操作在影子仓库中执行，然后把文件复制回来。

### 持久化对比

| 层次 | Hermes Agent | Claude Code | DeerFlow | Suna |
| --- | --- | --- | --- | --- |
| 提示词记忆 | MEMORY.md（冻结快照） | CLAUDE.md + Memory | 时间分层 JSON | Supabase |
| 会话历史 | SQLite FTS5 + JSON 双写 | JSON 快照 | Checkpointer | Supabase |
| ** 程序化记忆 ** | ** SKILL.md（自动创建/改良） ** | 无 | 无 | 无 |
| 文件恢复 | 影子 Git 仓库 | Git 历史 | 无 | 无 |
| 用户建模 | Honcho（12 维度） | Memory 类型分类 | 无 | 无 |

## 组件五：可观测性——回调系统 + 轨迹日志

### 8 个生命周期回调

Hermes Agent 用回调模式把 Agent 核心和 UI 层解耦：

| 回调 | 触发时机 |
| --- | --- |
|  `tool_start_callback`  | 工具开始执行 |
|  `tool_progress_callback`  | 工具执行中（进度更新） |
|  `tool_complete_callback`  | 工具执行完成 |
|  `thinking_callback`  | 模型思维链输出 |
|  `reasoning_callback`  | 模型推理过程 |
|  `step_callback`  | 每轮对话 |
|  `stream_delta_callback`  | 逐 token 流式输出 |
|  `status_callback`  | 生命周期事件（初始化、压缩、故障转移） |

这比 DeerFlow 的三条观测线更面向 UI，比 OpenHarness 的 StreamEvent 层级更细粒度。

### 轨迹日志

会话保存到  `~/.hermes/sessions/session_{id}.json` ，包含完整的对话轨迹：系统消息、工具定义、用户输入、Agent 响应（含思维链）、工具调用（XML 格式）、工具结果。

这些轨迹日志有一个独特的用途：Hermes Agent 有一个独立的 self-evolution 仓库，用 DSPy + 遗传帕累托优化分析这些轨迹，提出提示词改进建议。**可观测性数据不只是给人看的，还是给进化系统用的。**

### Gateway 事件钩子

Gateway 模式下支持插件式事件发射： `gateway:startup` 、 `session:start` 、 `command:reset`  等，用于外部系统集成。

### 使用计费

 `agent/usage_pricing.py`  跟踪每个会话的 token 消耗和跨提供商的计费元数据。

## 三个独特的设计模式

### 模式一：冻结快照 + 延迟生效

记忆在会话启动时被冻结进系统提示词，会话期间的修改持久化到磁盘但不影响当前会话。这在"信息新鲜度"和"缓存效率"之间取得了精妙的平衡。

前面的项目没有做这个权衡。DeerFlow 的 MemoryMiddleware 在  `after_agent`  触发更新，但更新是否影响当前会话取决于时机。Claude Code 的记忆更新在对话中生效。Hermes Agent 是唯一一个 **显式声明"当前会话不受影响"** 的项目。

### 模式二：交叉引用剥离

工具描述中会动态移除对**不可用工具**的引用。

为什么？因为如果工具 A 的描述中提到了"你也可以用工具 B"，但工具 B 在当前上下文中不可用——LLM 会试图调用 B，然后失败。动态剥离这些引用，从源头防止了幻觉。

### 模式三：并行执行的路径感知安全

 `_should_parallelize_tool_batch()`  对多个工具调用的并行化做了精细控制：

| 规则 | 说明 |
| --- | --- |
| 永远不并行 |  `clarify`  （需要用户交互） |
| 永远并行 | 只读工具（  `web_search`  、  `session_search`  ） |
| 路径检查 |  `read_file`  、  `write_file`  、  `patch`  检查路径是否重叠 |
| 上限 | 最多 8 个并发 worker 线程 |

只有在确认**没有路径冲突**的情况下才并行。这比 OpenHarness 的"单个顺序、多个并发"更精细——它不是简单地全部并发，而是分析每个工具调用的数据依赖。

## 全景对比

| 维度 | Hermes Agent | OpenHarness | Suna | OpenClaw | DeerFlow | Claude Code |
| --- | --- | --- | --- | --- | --- | --- |
| ** 核心差异 ** | 闭环学习 | 骨架参考实现 | 全能容器 | 跨平台助理 | 中间件管道 | 终端产品 |
| ** 约束层 ** | 五道防线 + 技能扫描 | 三档权限 + 钩子 | Markdown RBAC + 容器 | 六道分布式防线 | Protocol 三重防线 | 权限 + 确认 |
| ** 验证层 ** | 故障转移 + 空响应分类 + 原子写入 | Pydantic + 错误处理 | LiteLLM 重试 + ToolResult | 40+ Zod Schema | 20 Pydantic + 历史修复 | 即时验证 |
| ** 反馈循环 ** | 闭环学习 + 预算压力 + 后台审查 | max_turns + 压缩 | 双系统 + 对抗验证 | 故障转移 + 树形会话 | 死循环检测 + Todo | hooks + 压缩 |
| ** 状态持久化 ** | 四层记忆 + 影子 Git + 冻结快照 | JSON + MEMORY.md | 三区存储 + 双 DB | Markdown + SQLite | ThreadState + Checkpointer | CLAUDE.md + Memory |
| ** 学习能力 ** | 自主技能创建 + 改良 | 无 | 无 | 无 | 无 | 无 |
| ** 可观测性 ** | 8 回调 + 轨迹 + 进化数据 | 钩子 + 成本 | 会话统计 + 服务追踪 | 日志脱敏 + 审计 | Token + 审计 + trace | 过程透明 |
| ** 多 Agent ** | 委派（深度限 2）+ 后台审查 | Coordinator/Worker | 编排者/执行者 | 动态子 Agent | 父子编排 | Coordinator/Worker |
| ** 执行环境 ** | 6 种（本地/Docker/SSH/Modal/Daytona/Singularity） | srt 包装 | Docker 容器 | Docker 可选 | 可选沙箱 | srt 原生 |

## 小结：三条可以直接拿走的经验

**第一，当 Agent 可以自主创建持久化内容时，约束层必须扫描这些内容。** Hermes Agent 的四阶段技能扫描管线（结构检查 → 90+ 正则 → Unicode 检测 → LLM 语义审计）是一个典范。如果你的 Agent 能写文件、能创建配置、能修改记忆——这些产出物都是潜在的攻击持久化载体，必须在写入前扫描。

**第二，"冻结快照 + 延迟生效"是平衡信息新鲜度和缓存效率的正确模式。** 记忆在会话启动时冻结，修改持久化到磁盘但下个会话才生效。这保证了 prompt cache 的稳定性，同时不丢失更新。任何使用 prompt caching 的系统都应该考虑这个模式。

**第三，闭环学习是 Harness Engineering 的下一个前沿。** 前面拆的所有项目，Harness 都是静态的——部署什么样就是什么样。Hermes Agent 证明了 Harness 可以跟 Agent 一起成长。当 Agent 跑了一个月，它的技能库、记忆库、用户画像都在膨胀——Harness 的约束、验证、持久化都要跟着适应。这比静态 Harness 复杂得多，但也强大得多。

## 课后思考

Hermes Agent 的 Agent 可以自主创建技能文件。这意味着 Agent 的能力边界不再是部署时决定的——它会随着运行时间不断扩展。这对 Harness 的约束层提出了一个根本性的挑战：**你怎么约束一个能力在不断变化的 Agent？** 静态的白名单和黑名单还够用吗？欢迎在评论区分享你的思考。

## 下一讲预告

拆完六个 Harness 实现——从最小骨架（OpenHarness）到最复杂的学习系统（Hermes Agent），从轻量进程到重量容器，从中间件管道到分布式安全层——你应该对 Harness Engineering 有了从表象到本质、从静态到动态的完整理解。

最后一讲，我想跳出技术细节，聊一个更大的问题：**当 AI 写完所有代码，人类还剩什么？** Harness Engineering 对开发者的角色、团队的组织方式、以及 AI 产品的竞争格局，意味着什么？

_这是 Harness Engineering 系列的第十一篇。上一讲：__[《Harness Engineering 10 | 拆解 OpenHarness：一个 11,700 行的 Harness 教科书》](https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg==&mid=2651039709&idx=1&sn=9869da26879abf804b65469040d8c5d9&scene=21#wechat_redirect)__，下一讲：《Harness Engineering 12｜当 AI 写完所有代码：开发者角色的重新定义》。_

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039714&idx=1&sn=69c37a3ea0dea4f1c874ed4d8bf153f1&chksm=81201377b6579a61427d325e31a39cc4bb0bf94e0b63bb797655e8b9bfd000cb996bfc3976d5
