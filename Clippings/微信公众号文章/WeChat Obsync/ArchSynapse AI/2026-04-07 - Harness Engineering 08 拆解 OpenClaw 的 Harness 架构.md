---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039699&idx=1&sn=9ac38cf5da3369df3fea0e478a56b7e0&chksm=81201346b6579a50679ca623273ee55c13e33e6d38698b6d16057ab4c0edd4c45d9e5a755017"
title: "Harness Engineering 08 | 拆解 OpenClaw 的 Harness 架构"
account: "ArchSynapse AI"
published_at: "2026-04-07 20:00:00"
saved_at: "2026-11-15 13:34:57"
sync_id: "art_de92e720ccd24c389cbf958bd68560c8"
parse_status: "ok"
---

# Harness Engineering 08 | 拆解 OpenClaw 的 Harness 架构

# 清溪流过碧山头，空水澄鲜一色秋

> 前两篇拆的是 Python 生态的中间件管道。这一讲换个画风——拆一个 TypeScript 写的、347k Star 的、跑在 20 多个聊天平台上的 Agent 框架。它的 Harness 设计，跟前面所有项目都不一样。

## 开篇

前两篇分别拆了 DeerFlow 2.0 和 DeepAgents，两个都是 Python + LangGraph 技术栈，都用中间件管道组织 Harness。你可能已经形成了一种印象：Harness 就该长成中间件管道的样子。

今天我要打破这个印象。

OpenClaw 是目前增长最快的开源 Agent 项目之一，GitHub 上 347k+ Star。它的前身叫 Clawdbot（2025 年 11 月），因商标问题改名 Moltbot，三天后又改名 OpenClaw。创建者是奥地利开发者 Peter Steinberger。

OpenClaw 不是一个编码 Agent，也不是一个研究框架。它是一个**个人 AI 助理**——跑在你的本地机器上，同时连接 WhatsApp、Telegram、Slack、Discord 等 20 多个聊天平台，用同一个 Agent 大脑响应所有渠道的消息。

它的 Harness 不是中间件管道，不是 hooks 系统，而是一种我称之为 **"Gateway + 安全层 + 会话树"** 的架构。约束层不是一个统一的 Guardrail Provider，而是分散在网关认证、工具策略、命令白名单、沙箱验证、SSRF 防护等十几个独立模块中。

这跟 DeerFlow、DeepAgents、Claude Code 都不一样。但它解决的核心问题是一样的：**怎么让 Agent 在复杂环境中安全、可控、可观测地运行。**

这一讲，我继续用五大组件框架来拆解 OpenClaw，但你会看到——同样的组件，可以用完全不同的方式实现。

## 项目全貌：一个跨平台的本地 Agent

先了解背景。

OpenClaw 的核心架构是**两层分离**：

```
┌──────────────────────────────────────────┐
│  Gateway（控制平面）                       │
│  WebSocket @ localhost:18789              │
│  会话管理 / 认证 / 配置 / 频道路由 / Cron  │
└──────────────┬───────────────────────────┘
               │ RPC
┌──────────────▼───────────────────────────┐
│  Pi（Agent 运行时）                        │
│  LLM 交互 / 工具执行 / 块流式输出          │
└──────────────────────────────────────────┘
```

- Gateway （  `src/gateway/`  ，311 个文件）：WebSocket 控制平面，管理所有的会话、认证、配置、定时任务、Webhook 和频道路由。它是整个系统的中枢神经。
- Pi ：一个极简的编码 Agent 运行时，通过 RPC 模式跟 Gateway 通信，负责实际的 LLM 调用和工具执行。

核心技术栈：

- TypeScript / JavaScript（ESM），Node 22+
- 包管理：pnpm
- 数据库：SQLite + 向量扩展，LanceDB
- Schema 验证：Zod（40+ 专用 schema 文件）
- 构建工具：Oxlint / Oxfmt，Vitest（70% 覆盖率门槛）
- 平台支持：macOS、iOS、Android、Linux、Windows（WSL2）

跟前面几个项目的定位对比：

| 项目 | 定位 | 用户界面 |
| --- | --- | --- |
| Claude Code | 终端编码 Agent | CLI |
| DeerFlow 2.0 | Agent 运行环境 | Web UI |
| DeepAgents | 可嵌入的 Agent SDK | API |
| ** OpenClaw ** | ** 跨平台个人 AI 助理 ** | ** 20+ 聊天平台 ** |

OpenClaw 的独特之处在于它的**多平台暴露面**。Claude Code 只需要保护一个终端，DeerFlow 只需要保护一个 Web API。OpenClaw 需要同时保护 WhatsApp、Telegram、Slack、Discord、邮件、短信……每一个都是一个潜在的攻击入口。

这个暴露面的差异，直接塑造了它的 Harness 设计。

## 架构基石：不是中间件管道，而是分布式安全层

DeerFlow 和 DeepAgents 的 Harness 都围绕一条有序的中间件管道组织。OpenClaw 没有这样的管道。

它的 Harness 是**一组分布式的安全模块**，散布在 Gateway 和 Agent 运行时的各个层级。没有统一的管道调度器，每个模块各管各的。

这不是设计疏忽—— **这是架构决策**。

中间件管道适合"请求-处理-响应"的线性流程。但 OpenClaw 的运行模式不是线性的：它同时处理来自 20 多个平台的消息，每个平台有不同的协议、不同的限速规则、不同的安全特征。一条统一的中间件管道很难优雅地处理这种多源并发。

所以 OpenClaw 选择了另一种方式：**在每个可能出问题的点上放一个独立的安全模块**。Gateway 层有认证和限速，路由层有频道策略，Agent 层有工具策略和沙箱，网络层有 SSRF 防护。每一层各自为战，但共同构成了完整的防线。

你可以把它想象成一栋大楼的安保系统：DeerFlow 是"所有人进大门前过同一个安检通道"，OpenClaw 是"每层楼、每个房间都有自己的门禁卡"。

## 组件一：约束层——六道独立的防线

OpenClaw 的约束层是所有项目里**防线最多、覆盖面最广**的。我数了一下，至少有六道独立的防线。

### 第一道：高危工具黑名单

 `src/security/dangerous-tools.ts`  维护了一份集中的高危工具清单，包含 14 个工具： `exec` 、 `spawn` 、 `shell` 、 `fs_write` 、 `fs_delete` 、 `sessions_spawn` 、 `cron` 、 `gateway`  等。

这些工具在 HTTP 表面（即外部可访问的接口）上**默认全部禁用**。不是"需要审批"，不是"记审计日志"，是直接不可用。

跟 DeepAgents 的"功能默认不存在"策略类似，但 OpenClaw 更细——它不是简单地关掉整个 Shell 执行，而是精确到每个工具级别。 `exec`  被禁了，但  `read`  没有。你可以读文件，但不能执行命令。

### 第二道：多层工具策略

 `src/agents/tool-policy.ts`  实现了一个**多层工具访问控制**系统：

- 所有者专属审批类 ：  `control_plane`  （控制平面操作）、  `exec_capable`  （可执行工具）、  `interactive`  （交互式工具）这三类工具需要所有者身份才能使用
- 显式白名单 / 黑名单 ：可以精确配置哪些工具对哪些用户可用
- 插件组展开 ：插件可以注册工具组，策略引擎会自动展开组到具体工具

这跟 DeerFlow 的  `GuardrailProvider`  Protocol 是同一个层级的设计，但实现思路不同。DeerFlow 是"每次调用过一道检查"，OpenClaw 是"先算好谁能用什么，运行时查表"。后者的运行时开销更低，但灵活性也更低——你很难做"根据当前上下文动态决定是否放行"这样的事。

### 第三道：平台命令白名单

 `src/gateway/node-command-policy.ts`  对不同平台实施不同的命令白名单。这是 OpenClaw 独有的设计——因为它跑在 macOS、iOS、Android 等不同平台上，每个平台的安全边界不同。

它做了**三层验证**：

- 平台检测 ：当前运行在什么操作系统上？
- 白名单匹配 ：这条命令在当前平台是否被允许？
- 声明验证 ：命令是否已经在配置中显式声明？

iOS 上可以执行的命令和 macOS 上可以执行的命令是不同的列表。同时维护一个"危险命令注册表"，其中的命令需要显式 opt-in 才能使用。

### 第四道：DM 配对码

所有来自未知发送者的私信都需要通过**配对码验证**。跨所有聊天平台生效。

这是一个非常务实的设计。当你的 Agent 同时连接 20 个聊天平台时，任何人都可能给它发消息。如果 Agent 对所有消息都响应，它就变成了一个开放的攻击面——恶意用户可以通过精心构造的消息来注入指令。

配对码机制把**所有外部输入默认视为不可信**，只有通过验证的发送者才能跟 Agent 交互。

### 第五道：SSRF 防护

 `src/plugin-sdk/ssrf-policy.ts`  实现了完整的 SSRF（Server-Side Request Forgery）防护：

- 协议强制 ：对后缀白名单中的域名强制 HTTPS
- DNS 验证 ：对 HTTP 目标做 DNS 解析，验证是否解析到私有 IP
- 域名后缀白名单 ：支持通配符规范化

这在前面几个项目里都没有出现，因为 Claude Code、DeerFlow、DeepAgents 都不处理外部网络请求。OpenClaw 因为连接了多个外部平台，需要处理各种 URL 和 Webhook，SSRF 防护是必须的。

### 第六道：信息隔离

 `src/security/context-visibility.ts`  控制**补充上下文的可见性**——对话历史、线程引用、转发消息、引用消息——哪些信息对哪些发送者可见，取决于发送者的权限级别。

这是一个纯粹的多用户场景需求。当同一个 Agent 服务多个用户时，用户 A 的对话历史不应该泄露给用户 B。

### 六道防线的总览

```
外部消息进入
    │
    ▼
[1] DM 配对码验证 ──── 未知发送者直接拒绝
    │
    ▼
[2] Gateway 认证 ────── 四种认证模式 + 限速
    │
    ▼
[3] 平台命令白名单 ──── 当前平台不允许的命令直接拒绝
    │
    ▼
[4] 高危工具黑名单 ──── 14 个高危工具在 HTTP 表面禁用
    │
    ▼
[5] 多层工具策略 ────── 所有者审批 + 白名单/黑名单
    │
    ▼
[6] 信息隔离 ────────── 补充上下文按权限过滤
    │
    ▼
Agent 处理消息
    │
    ▼
[*] SSRF 防护 ────────── 所有外部请求过 DNS 验证
```

跟其他项目对比，OpenClaw 的约束层覆盖面最广，但架构也最分散。DeerFlow 的三重防线像一个集中的安检站，OpenClaw 的六道防线像分布在各处的门禁系统。

## 组件二：验证层——Zod Schema + 沙箱安全验证

### 配置验证：40+ Zod Schema

OpenClaw 的  `src/config/`  目录有 259 个文件，其中包含 40 多个专用的 Zod schema 文件。所有的外部输入——配置文件、环境变量、运行时覆盖——都必须通过 Zod 验证。

这跟 DeerFlow 的 20 个 Pydantic 配置模块是同一个思路：**在系统边界做强类型验证。** DeerFlow 用 Python 的 Pydantic，OpenClaw 用 TypeScript 的 Zod。工具不同，原则一致。

OpenClaw 还做了一个 DeerFlow 没做的事：**merge-patch 时的原型链污染防护**。当配置对象做深度合并时，会检查并阻止  `__proto__` 、 `constructor` 、 `prototype`  等属性的注入。这是 JavaScript 生态特有的安全问题。

### 沙箱安全验证

 `src/agents/sandbox/validate-sandbox-security.ts`  对 Docker 容器的配置做了严格验证：

- 系统路径阻断 ：  `/etc`  、  `/proc`  、  `/sys`  、  `/dev`  、  `/root`  、  `.ssh`  、  `.aws`  、  `.docker`  、  `.gnupg`  等路径不允许绑定挂载
- 符号链接逃逸加固 ：绑定挂载路径会被解析到真实路径，防止通过符号链接逃出沙箱
- 网络模式限制 ：  `host`  网络模式被禁止
- 安全配置检查 ：  `unconfined`  的 seccomp 和 AppArmor 配置文件被阻止

这比 Codex CLI 的沙箱更细致。Codex CLI 用的是操作系统级别的沙箱隔离（macOS sandbox-exec / Linux 网络隔离），是粗粒度的。OpenClaw 的验证是在 Docker 配置层面做的，可以精确控制哪些路径可以挂载、哪种网络模式可以用。

### 危险配置审计

 `src/security/dangerous-config-flags.ts`  在审计时检测 7 种以上的不安全配置模式。这不是运行时验证，而是一个**静态审计工具**——你可以在部署前跑一遍，看看有没有安全隐患。

配合  `openclaw doctor`  命令的  `security audit --fix`  选项，可以自动修复 80% 以上的常见问题。这是一个非常实用的工程决策：**把安全审计做成 CLI 命令，而不是文档里的一段说明。**

## 组件三：反馈循环——三层自愈机制

OpenClaw 的反馈循环设计有一个鲜明的特点：**自愈优先。**

### 第一层：模型故障转移

当主模型（比如 Claude）返回 502/503/504 错误时，系统会自动级联到备用模型（GPT-4o → DeepSeek）。同时在认证层面，OAuth token 和 API key 之间也会自动轮换。

```
Claude 502 → 尝试 GPT-4o → 尝试 DeepSeek
OAuth 失败 → 尝试 API key → 尝试下一个 profile
```

这在前面的项目里都没有出现。Claude Code 只用 Claude，DeerFlow 和 DeepAgents 虽然支持多模型，但没有内置的自动故障转移。OpenClaw 因为定位是"个人助理"——7x24 小时运行，不能因为一个模型服务挂了就停摆——所以故障转移是必须的。

### 第二层：频道级退避

每个聊天频道有独立的指数退避策略：

- 429（限速） ：触发指数退避
- ETIMEDOUT（超时） ：触发退避
- ECONNRESET（连接重置） ：触发退避

退避是按频道隔离的。WhatsApp 被限速不影响 Telegram 的响应。这是多平台架构的必然需求。

### 第三层：树形会话——最独特的设计

这是 OpenClaw 里我认为**最有想象力的设计**。

传统的 Agent 会话是一个扁平的消息列表。OpenClaw 的会话是一棵**树**。

当 Agent 在执行任务时遇到问题，它可以**分支**出一个诊断子会话，在子会话中调查问题、尝试修复，然后**回溯**到主会话，带上修复结果继续执行。

```
主会话：A → B → C → [遇到错误]
                         │
                         ├── 诊断分支：D1 → D2 → D3 [找到原因]
                         │
                     C' → [应用修复] → D → E → ...
```

这跟 DeerFlow 的"优雅降级"（把错误转成消息让 Agent 继续）和 DeepAgents 的"Ralph Mode"（清空上下文重新开始）都不同。OpenClaw 的树形会话允许 Agent **保留主线上下文的同时，在隔离的分支中处理异常**。

优势很明显：主线上下文不被诊断过程的噪音污染。如果你在主线中处理错误，那些调试日志、重试记录都会占用上下文窗口。分支处理后，只有最终结论被带回主线。

这也是 OpenClaw 解决上下文窗口问题的方式之一。不像 DeerFlow 的摘要压缩、DeepAgents 的 Ralph Mode，OpenClaw 用**空间换时间**——通过分支隔离来减少主线的上下文消耗。

## 组件四：状态持久化——人类可读优先

OpenClaw 在状态持久化上做了一个非常鲜明的哲学选择：**人类可读优先。**

### Markdown 即状态

几乎所有的持久化状态都用 Markdown 或纯文本文件存储。不是 JSON Schema，不是二进制检查点，不是数据库记录—— **是你可以用任何编辑器打开、阅读、修改、Git 追踪的文本文件。**

| 状态类型 | 存储格式 |
| --- | --- |
| Agent 记忆 | AGENTS.md |
| 技能定义 | SKILL.md（YAML frontmatter） |
| 会话历史 | Markdown 文本 |
| 配置 | JSON / YAML |
| 审计记录 | 结构化日志文件 |

这是一个刻意的设计选择。官方文档里明确说：选择人类可读的文本文件，是为了让状态可审计、可 Git 追踪。

跟其他项目对比：

|  | OpenClaw | DeerFlow 2.0 | DeepAgents | Claude Code |
| --- | --- | --- | --- | --- |
| 状态格式 | Markdown / 文本 | 结构化 JSON + SQLite/PG | State channels + Store | Markdown + JSON |
| 可读性 | 最高 | 中等 | 低（抽象层隔离） | 高 |
| 查询能力 | 低（需要 grep） | 高（SQL 查询） | 高（Store API） | 低（文件读取） |
| Git 友好度 | 最高 | 低 | 低 | 高 |

OpenClaw 和 Claude Code 在这一点上很像——都偏好人类可读的文件格式。但 OpenClaw 走得更彻底：连数据库都用 SQLite（本地文件），向量存储用 LanceDB（也是本地文件）。**一切都在你的机器上，一切都可以用  `cat`  看到。**

### 会话生命周期状态机

 `src/gateway/session-lifecycle-state.ts`  实现了完整的会话生命周期追踪：

- 阶段 ：start / end / error
- 终态映射 ：failed / killed / timeout / done
- 运行时长计算 ：精确到会话级别

还有一个写前日志队列（write-ahead queue），在执行中途保存检查点，支持断点恢复。

### 技能系统：三层作用域

OpenClaw 的技能系统（ `skills/` ，53 个内置技能）用三层作用域管理：

```
bundled（内置） < global（全局） < workspace（工作区）
```

工作区级别的技能优先级最高，可以覆盖全局和内置技能。技能通过  `SKILL.md`  文件定义，支持热重载。

还有一个 **ClawHub** 注册中心，Agent 可以自主发现和安装新技能。这是其他框架里没有的——Agent 不只是使用技能，还能**自己找到需要的技能并安装**。

## 组件五：可观测性——日志审计 + 密钥脱敏

### 结构化日志系统

 `src/logging/`  目录有 32 个文件，实现了一套完整的结构化日志系统：

- 可配置的日志级别
- 控制台捕获
- 诊断状态追踪
- 日志文件大小上限
- 按子系统控制日志开关（  `src/logging/subsystem.ts`  ）

### 密钥自动脱敏

这是 OpenClaw 可观测性设计里最值得学习的部分。

 `src/logging/redact.ts`  定义了 **20 多种正则模式**，自动脱敏日志中的敏感信息：

- API Key（各家格式）
- Bearer Token
- PEM 密钥块
- GitHub PAT
- Telegram Bot Token
- ……

对长 token 的处理也很优雅：保留前 6 位 + 后 4 位，中间用掩码替换。既能在调试时辨识是哪个 token，又不会泄露完整密钥。

```
sk-ant-api03-aBcDeF...xYz → sk-ant-api03-aBcDeF...****xYz
```

为什么这很重要？因为 OpenClaw 跑在 20 多个平台上，配置中充满了各种 API Key 和 Token。如果日志不做脱敏，任何一次日志泄露（比如用户在 GitHub Issue 里贴了日志）都可能导致密钥泄露。

DeerFlow 和 DeepAgents 都没有内置这样的日志脱敏机制。它们的日志中如果出现了敏感信息，需要用户自己处理。

### 安全审计作为内置命令

 `src/security/audit.ts`  实现了一个综合安全审计器，检查项包括：

- 文件系统权限
- Gateway 认证模式
- 浏览器控制配置
- 日志脱敏是否启用
- 是否以特权模式运行
- 执行运行时策略

通过  `openclaw doctor`  命令触发，支持  `--repair` 、 `--deep` 、 `security audit --fix`  等选项。

**把安全审计做成 CLI 的一等公民**，这是一个其他框架都应该学习的做法。安全不应该只在文档里，它应该是一个你随时可以跑的命令。

## 两个独特的设计哲学

### 哲学一："软件构建软件"

OpenClaw 只有 4 个核心工具：**Read、Write、Edit、Bash**。

没有几十个专用工具，没有庞大的工具注册系统。Agent 需要新能力时，它**写代码来扩展自己**，而不是等人类预装插件。

这是一个跟 LangChain 生态（DeerFlow、DeepAgents）截然相反的哲学。LangChain 的思路是"预置尽可能多的工具和集成"。**OpenClaw 的思路是"给 Agent 最基本的能力，让它自己创造剩下的"** 。

从 Harness 的角度看，这个选择有一个深刻的安全含义：**工具越少，攻击面越小。** 4 个工具的安全审计比 40 个工具的安全审计简单一个数量级。

但代价是：Agent 需要更强的自主能力才能完成复杂任务。这就是为什么 OpenClaw 需要树形会话——Agent 在执行任务的过程中可能需要"写一个脚本来完成子任务"，这个"写脚本"的过程就是一个分支会话。

### 哲学二：Prompt Cache 稳定性

OpenClaw 的  `AGENTS.md`  里有一条明确的规则：**模型请求中的 payload 排序必须是确定性的。**

为什么？因为 Anthropic 的 prompt caching 是基于前缀匹配的。如果每次请求的 payload 顺序不同，即使内容相同，也会导致缓存失效。

这条规则在 DeerFlow 中体现为中间件排序的约束，在 DeepAgents 中体现为 Memory-Last 的排序优化。但 OpenClaw 是唯一一个把它**写进贡献指南**的项目——它不只是代码层面的约束，还是开发流程层面的规范。

这说明了一个重要的点：**Harness 的约束不只存在于运行时代码中，也存在于开发规范中。** 有些约束不适合用代码强制（比如"payload 排序"这种涉及所有模型调用的全局规则），用规范来约束开发者的行为反而更有效。

## 全景对比

| 维度 | OpenClaw | DeepAgents | DeerFlow 2.0 | Claude Code |
| --- | --- | --- | --- | --- |
| ** 定位 ** | 跨平台个人 AI 助理 | 可嵌入 SDK | Agent 运行环境 | 终端编码 Agent |
| ** 技术栈 ** | TypeScript / Node | Python / LangGraph | Python / LangGraph | TypeScript / Node |
| ** 架构模式 ** | Gateway + 分布式安全层 | 中间件管道（11 个） | 中间件管道（14 个） | 单 Agent 循环 + hooks |
| ** 约束层 ** | 六道分布式防线 | 分散式，功能默认关闭 | 集中式三重防线 | 权限白名单 + 确认 |
| ** 核心工具数 ** | 4 个 | 丰富（文件 + 子 Agent + 技能） | 完整工具集 | 丰富内置工具 |
| ** 验证层 ** | 40+ Zod Schema + 沙箱验证 | 路径/名称校验 + 写入保护 | 20 Pydantic 模块 + 历史修复 | 本地即时验证 |
| ** 反馈循环 ** | 模型故障转移 + 频道退避 + 树形会话 | 自动摘要 + Ralph Mode | 死循环检测 + Todo 补偿 | hooks + 压缩回顾 |
| ** 状态持久化 ** | Markdown 文本 + SQLite + LanceDB | 三后端 + 复合路由 | ThreadState + Checkpointer + Memory | CLAUDE.md + Memory |
| ** 可观测性 ** | 结构化日志 + 密钥脱敏 + 安全审计 CLI | LangSmith 集成 | Token 统计 + 审计日志 + trace | 过程实时透明 |
| ** 多 Agent ** | 动态子 Agent 生成 + 树形会话 | 同步 + 异步子 Agent | 完整父子编排 | 单 Agent |
| ** 多平台 ** | 20+ 聊天平台 | API | Web UI | CLI |
| ** 日志安全 ** | 20+ 模式自动脱敏 | 无内置 | 无内置 | 无内置 |

## 小结：四条可以直接拿走的经验

**第一，Harness 不一定是中间件管道。** DeerFlow 和 DeepAgents 用中间件管道，OpenClaw 用分布式安全模块。当你的系统面对多个异构的输入源时，"每个入口各管各的"可能比"所有请求走同一条管道"更务实。关键不是架构模式，而是覆盖是否完整。

**第二，树形会话是处理运行时错误的第三种范式。** DeerFlow 的"优雅降级"把错误留在主线上下文中，DeepAgents 的"Ralph Mode"清空上下文重新来。OpenClaw 的树形会话让 Agent 在隔离分支中处理错误，只把结论带回主线。三种方式各有适用场景，但树形会话在"保留主线上下文纯净度"这一点上有独特优势。

**第三，日志脱敏应该是可观测性的标配。** 只要你的系统涉及 API Key、Token 或任何敏感信息，日志脱敏就不是可选项。OpenClaw 的 20+ 正则模式脱敏方案可以直接拿来用。

**第四，安全审计应该做成 CLI 命令。**  `openclaw doctor`  的思路值得每个 Harness 项目借鉴。安全检查不应该只存在于文档或代码审查流程中——它应该是开发者随时可以运行的一条命令，而且能自动修复大多数问题。

## 课后思考

OpenClaw 选择了"4 个核心工具 + Agent 自己写扩展"的极简路线，LangChain 生态选择了"预置丰富工具 + 插件市场"的路线。这两种工具哲学对 Harness 的设计分别有什么影响？工具越少，Harness 越简单吗？欢迎在评论区分享你的思考。

## 下一讲预告

前面拆的项目，Agent 引擎和运行环境的复杂度大致匹配——引擎重，环境也重（或都轻）。下一讲我们拆一个打破这种对称的项目——Suna v1。整个 Agent 引擎只有约 1,000 行 Python，9 个工具，一个 XML 解析器。但每个 Agent 独占一个完整的 Linux 桌面沙箱。当 Harness 的"大脑"极简、"身体"极重时，设计会呈现一种有趣的张力。

_这是 Harness Engineering 系列的第八讲。上一讲：__[《Harness Engineering 07｜拆解 LangChain DeepAgents 的 Harness 架构》](https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg==&mid=2651039688&idx=1&sn=49eddccb6e528121e65cca3f6cf3f925&scene=21#wechat_redirect)__，下一讲：《Harness Engineering 09｜拆解 Suna 的 Harness 架构》。_

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039699&idx=1&sn=9ac38cf5da3369df3fea0e478a56b7e0&chksm=81201346b6579a50679ca623273ee55c13e33e6d38698b6d16057ab4c0edd4c45d9e5a755017
