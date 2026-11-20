---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039741&idx=1&sn=f32a43a1d429d717f563c478a84572b0&chksm=80cb7035a3873a0508f2862cef0406c820bbbee669a549cfefef2d03f2128f34811216ae3eef"
title: "《深入 Hermes Agent：从原理到实战》技术专栏目录"
account: "ArchSynapse AI"
published_at: "2026-04-19 22:31:44"
saved_at: "2026-11-15 13:37:53"
sync_id: "art_9e4e0e948ea044d486850c6b8275a272"
parse_status: "ok"
---

# 《深入 Hermes Agent：从原理到实战》技术专栏目录

# 把 一个系统拆到没有秘密，就是理解它的最高敬意。

> 定位：本专栏面向有一定 AI Agent 开发经验的工程师，系统讲解 Hermes Agent 的核心原理、架构设计与实战落地。每篇 5000-8000 字，理论+代码+实战三段式。

## 开篇词 | 当 AI Agent 学会自我进化，一切都变了

- 所有 Agent 都有记忆了，但"记住"和"学会"是两回事
- 一个开源 Agent 快速冲上数万 Star 背后的信号（热度数据以外部来源为准）
- 从"有记忆的工具"到"会进化的伙伴"——Agent 范式的根本转变
- 专栏的学习路径与适合人群

## 第一部分：基础篇——理解 Hermes Agent 的设计哲学（4 讲）

### 01 | 全景图：Hermes Agent 的三层架构与核心理念

- UI 层（  `cli.py`  /  `gateway/`  ） / Agent 核心（  `run_agent.py`  ） / 执行层（  `tools/environments/`  ）的职责划分
- 与 Claude Code、Codex CLI 的定位差异：多入口共享 runtime 与状态策略，而不是单终端单入口
- "The self-improving AI agent" 背后的设计取舍
- 动手：5 分钟完成安装与第一次对话

### 02 | 模型无关的秘密：200+ 模型的统一接入层

- 四条路径：OpenRouter / Nous Portal / 直连厂商 / 本地 Ollama
-  `resolve_provider_client()`  与  `HermesOverlay`  注册表
- Non-Agentic 模型识别（含 Nous Hermes 3/4 的启动警告）
- Smart Model Routing：按消息复杂度路由到廉价模型
- 故障转移（  `_try_activate_fallback`  ）：主模型限速时的无感切换
- 凭证池轮换（  `credential_pool.py`  ）：同 Provider 多 Key 的四种策略
- 实战：配置多模型策略——开发用免费模型，生产用旗舰模型

### 03 | 工具系统全解析：从注册到执行的完整链路

- Registry 模式：schema + handler + check_fn 三件套
-  `ToolEntry`  的真实字段与命令式注册（非装饰器）
- 扁平  `tools/`  目录与  `TOOLSETS`  字典：分组机制的真相
- 50+ 内置工具的真实命名清单（terminal / read_file / search_files / web_search / ...）
- 参数类型强转  `coerce_tool_args()`  与 JSON 字符串返回值
- 大结果三层防线：工具内上限 /  `maybe_persist_tool_result`  /  `enforce_turn_budget`

### 04 | Agent 主循环：一次对话背后发生了什么

-  `run_agent.py`  的 AIAgent 类核心循环拆解
- 消息格式：OpenAI 兼容的 messages 协议
- 工具调用的并行执行：  `_should_parallelize_tool_batch()`  的路径感知安全
- 空响应恢复：reasoning-only 输出、长度截断续写、压缩重启与重试
- IterationBudget：预算制 + 退还机制 + 压力预警

## 第二部分：核心篇——闭环学习系统深度剖析（4 讲）

### 05 | 记忆系统（上）：内置记忆的冻结快照模式与 agent-curated 策展

- MEMORY.md（2,200 字符 / ~800 tokens）与 USER.md（1,375 字符 / ~500 tokens）的双文件分工
- 系统提示的冻结快照（frozen snapshot）：为什么不在 session 中实时同步
-  `memory`  工具的 add / replace / remove 语义，以及  `§`  分隔符的存储格式
- FTS5 会话搜索：SQLite 全文索引 + LLM 摘要，跨会话的"之前怎么处理"
- 核心权衡：信息新鲜度 vs Prompt Cache 效率

### 06 | 记忆系统（下）：可插拔的 Memory Provider 与 Agent 主动策展

-  `plugins/memory/`  下的 8 种 Provider：Byterover / Hindsight / Holographic / Honcho / mem0 / OpenViking / RetainDB / Supermemory
- 重点剖析 Honcho：dialectic reasoning、server-side conclusions、per-peer 多 Agent 画像隔离
- "定期 nudge" 机制：  `_memory_nudge_interval = 10`  、  `_memory_flush_min_turns = 6`
- Agent 如何自主判断什么值得记住（非"自动保存一切"、非"等用户说请记住"）
- 记忆注入的安全扫描：防止提示词注入跨会话传播
- 实战：接入 Honcho 作为外部记忆，观察用户画像如何随会话累积

### 07 | 技能系统：Agent 如何从经验中创建可复用的技能

- SKILL.md 文件格式与 YAML 前置元数据
- 技能创建的真实触发机制：  `_skill_nudge_interval = 10`  的轮次 nudge + 后台审查
-  `_spawn_background_review()`  ：fork AIAgent、注入  `_SKILL_REVIEW_PROMPT`  、非阻塞写入
- 技能管理工具三件套：  `skills_list`  /  `skill_view`  /  `skill_manage`  （  `tools/skills_tool.py`  +  `tools/skill_manager_tool.py`  ）的分级展示（列表 → 元数据 → 完整内容）+ 创建/更新/删除
- 技能的渐进式改良：补丁优先于重写
- 四级信任等级：builtin > trusted > community > agent-created（  `INSTALL_POLICY`  表）
- 实战：手动创建一个高质量 SKILL.md

### 08 | Agent 的自我进化：nudge、后台审查与轨迹数据

- 自我进化不是玄学，而是工程化的三件事：记忆 nudge、技能 nudge、后台 review
-  `_memory_nudge_interval = 10`  、  `_memory_flush_min_turns = 6`  、  `_skill_nudge_interval = 10`  的触发逻辑
-  `_spawn_background_review()`  ：命中条件后 fork 轻量 review Agent，在响应完成后异步落盘
- 轨迹数据的收集：Batch trajectory generation（README 强调的特性）
- Atropos RL 环境集成：用 Agent 的真实工作轨迹训练下一代 tool-calling 模型
- 边界讨论：哪些"改进"可以自动化，哪些必须停在人类治理层

## 第三部分：安全篇——约束一个不断进化的 Agent（4 讲）

### 09 | 技能安全：静态扫描 + 信任级别策略如何防止"技能投毒"

- 为什么 Agent 自动生成的技能文件是最大的攻击面
- 扫描管线解构（
- 结构检查：遍历技能目录、识别  `SCANNABLE_EXTENSIONS`
- 120 条威胁正则 （  `THREAT_PATTERNS`  数组），12 大类别：exfiltration / injection / destructive / persistence / network / obfuscation / execution / traversal / mining / supply_chain / privilege_escalation / credential_exposure
- 不可见 Unicode 检测：  `INVISIBLE_CHARS`  集合（zero-width / bidi override 等 17 种字符）
- 基于来源的信任级别策略 （  `INSTALL_POLICY`  ）：builtin / trusted / community / agent-created 四档 × safe/caution/dangerous 裁决

- 为什么没有 LLM 语义审计：确定性、零额外成本、可审计
- agentskills.io 社区技能市场的信任模型

### 10 | 7 层安全防线：从用户授权到输入净化

- 官方安全文档
- 用户授权（允许名单 / DM 配对）
- 危险命令审批（  `tools/approval.py`  ：手动 / 智能 / off 三种模式 + 正则模式库）
- 容器隔离（Docker / Singularity / Modal 硬化）
- MCP 凭证过滤（子进程环境变量隔离）
- 上下文文件扫描（项目文件中的 prompt injection）
- 跨会话隔离（session 互不可见、cron 路径防穿越）
- 输入净化（工作目录参数白名单）

- 重点剖析两个：IterationBudget 预算制 + 退还机制；破坏性命令审批的三种作用域
- Tirith 外部扫描器（  `tools/tirith_security.py`  ）：SHA-256 + 可选 cosign 验证的自动下载

### 11 | 智能审批与平台化安全：当 AI 来守护 AI

- 智能审批模式：辅助 LLM 评估操作风险等级（  `approvals.mode: smart`  ）
- 多平台审批体验：CLI 确认 / Telegram 按钮 / Slack 交互
- MCP 集成的安全考量：OAuth 2.1 PKCE（  `tools/mcp_oauth.py`  ）+ OSV 恶意软件扫描（  `tools/osv_check.py`  ）
- SSRF / 时序攻击 / tar 遍历 / 凭证泄露的防御
- YOLO 模式：  `--yolo`  /  `/yolo`  /  `HERMES_YOLO_MODE=1`  的三种激活方式与边界

### 12 | 沙箱与执行环境：六种终端后端的安全隔离

- 六种后端对比（
- Local / Docker / SSH / Daytona / Singularity / Modal

- 无服务器后端（Daytona、Modal）的冷启动、休眠与持久化策略
- 检查点管理器（  `tools/checkpoint_manager.py`  ）：影子 Git 仓库的文件恢复机制
- 实战：用 Docker 后端搭建安全的代码执行环境，集成到 Telegram 部署

## 第四部分：多平台篇——从 CLI 到全渠道 Agent（3 讲）

### 13 | Gateway 架构：二十余渠道如何复用同一套 Agent Runtime

-  `gateway/run.py`  的事件循环与平台适配器注册
-  `gateway/platforms/`  下二十余个适配器的统一接口设计（  `base.py`  ）
-  `session_key`  的设计：按 platform / chat / thread / user 组合会话，而不是跨平台共享同一段上下文
- home channel 与自动投递：cron 结果、主动消息、跨平台通知如何落到用户真正能收到的地方
- 平台生命周期回调的设计与使用场景（具体数字以源码为准）
- 跨平台消息格式归一：Markdown / 按钮 / 文件上传 / 语音备忘录转写

### 14 | 实战：部署一个 Telegram + Slack 双渠道 Agent

- 从零配置 Telegram Bot 与 Slack App
- 消息格式适配：Markdown / 按钮 / 文件上传
- 语音备忘录转写与图片理解
- home channel、自动投递与多平台通知策略
- Cron 调度（  `cron/scheduler.py`  ）：用  `every 2h`  / cron 表达式 / ISO 时间戳配置定时任务，跨平台投递日报

### 15 | ACP 适配器：让 Hermes Agent 进入你的编辑器

- ACP（Agent Client Protocol）协议与编辑器集成
- 客户端 MCP 服务器：编辑器提供的工具如何注入 Agent
- 与 Claude Code / Copilot 的协作模式对比
- 支持的编辑器清单以  `website/docs/user-guide/features/acp.md`  为准

## 第五部分：进阶篇——定制与扩展（3 讲）

### 16 | 扩展机制：General Plugin、Memory Provider、Context Engine 三条扩展线

-  `~/.hermes/plugins/`  下的 general plugins：工具、hooks、CLI 扩展
-  `plugins/memory/`  ：8 种 Memory Provider，单选启用
-  `plugins/context_engine/`  ：上下文引擎替换点，单选启用
- 自定义工具：  `registry.register()`  全流程 + 命令式注册风格
- 实战：开发一个连接内部 API 的自定义扩展

### 17 | MCP 集成：连接万物的开放协议

- MCP 客户端实现深度解读（  `tools/mcp_tool.py`  ， 2500+ 行 ）
-  `discover_mcp_tools()`  与动态工具注册（  `RLock`  保证的线程安全 +  `notifications/tools/list_changed`  的 nuke-and-repave 刷新）
- OAuth 2.1 PKCE 认证流程（  `tools/mcp_oauth.py`  ）
- OSV 恶意软件扫描（  `tools/osv_check.py`  ）
- 实战：接入一个 MCP 服务器扩展 Agent 能力

### 18 | 长会话治理：上下文压缩、Token 管理与成本控制

- 上下文压缩策略（  `agent/context_compressor.py`  ）：何时触发、如何压缩、  `summary_model_override`  辅助模型
- Token 追踪与跨 Provider 计费（  `usage_pricing.py`  +  `/usage`  交互命令）
- 凭证池四种策略（  `fill_first`  /  `round_robin`  /  `random`  /  `least_used`  ）的选择逻辑
- 大结果三层防线在长会话中的表现
- SQLite WAL 模式 + 写竞争处理的性能优化

## 第六部分：实战项目篇（3 讲）

### 19 | 实战项目一：用 Hermes Agent 搭建个人知识助手

- 场景：跨会话积累知识、自动创建技能、支持多渠道访问
- 配置记忆策略与 skill_nudge 触发阈值
- 接入 Web 搜索 + 文件管理 + 会话搜索
- 效果评估：一周后  `~/.hermes/memories/`  和  `skills/`  目录长什么样

### 20 | 实战项目二：用 Hermes Agent 构建团队开发助手

- 场景：代码审查、文档生成、CI/CD 集成
- 多用户会话隔离与权限控制
- 团队技能共享：通过  `skills_hub.py`  和 agentskills.io 的 community 信任等级协作
- 与 Git 工作流集成的最佳实践

### 21 | 实战项目三：从 Hermes Agent 到自主 AI 研究员

- 场景：文献调研、实验设计、数据分析自动化
- 子 Agent 委派（  `delegate_task`  ）：并行工作流编排
- 浏览器自动化（Browserbase 远端 + browser-use 本地 + Firecrawl 抓取）在信息收集中的应用
- 将研究过程的轨迹数据导出，作为 Atropos RL 训练的素材

## 结束语 | 从 Harness 到 Agent OS：下一个十年的开发者工具

- Hermes Agent 对 Agent 框架竞争格局的影响
- "自我进化"能力的边界在哪里
- 从 Harness Engineering 到 Agent Operating System 的演进方向
- 写给开发者：如何在这个浪潮中找到自己的位置

**总计：开篇词 + 21 讲 + 结束语 = 23 篇**

分六大部分：基础篇（4）→ 核心篇（4）→ 安全篇（4）→ 多平台篇（3）→ 进阶篇（3）→ 实战篇（3），从浅入深，理论与实战交替。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039741&idx=1&sn=f32a43a1d429d717f563c478a84572b0&chksm=80cb7035a3873a0508f2862cef0406c820bbbee669a549cfefef2d03f2128f34811216ae3eef
