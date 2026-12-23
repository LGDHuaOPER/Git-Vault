---
source_url: "https://mp.weixin.qq.com/s?__biz=MzIwMTI1MDU3MQ%3D%3D&mid=2247484899&idx=1&sn=91804336d6685343e212fc44519c83e1&chksm=977d71507c4c18acfe8bd9c41835cdc74184732c2202e22fe6c07ed4d21a32198c13225f835f"
title: "DeepSeek 开源 AI Agent 架构深扒基础：一次 HTTP 200 白屏事故，看懂 Harness 全局与状态机"
account: "架构星球圈"
published_at: "2026-12-21 08:13:00"
saved_at: "2026-12-21 09:08:58"
sync_id: "art_adc39e53d63347c396c08da58223628d"
parse_status: "ok"
---

# DeepSeek 开源 AI Agent 架构深扒基础：一次 HTTP 200 白屏事故，看懂 Harness 全局与状态机

DEEPSEEK HARNESS 全栈源码进阶 · 第 1 篇（深度重写旗舰版）

DeepSeek 开源 AI Agent 架构深扒基础：一次 HTTP 200 白屏事故，看懂 Harness 全局与状态机

从官方 Postmortem 0003 真实白屏与影子端口错位事故切入，深潜 Profiles/Bundles 叠加装配、Turn/Step 12 步状态机、RuntimeContextProjection 源码与工业级排障体系

| 本篇技术坐标 | 一手源码锚点与深度覆盖范围 |
| --- | --- |
| 独家真实故障主线 | 官方公开事故复盘 ** Postmortem 0003 ** （会话  `session-3eb796c2...`  序列  `30939 → 34681`  ：裸 Vite 5173 端口 HTTP 200 白屏与 3334 僵尸替身端口错位验收） |
| 核心一手源码锚点 |  `docs/architecture.md`  、  `packages/bundle/{base,headless,acp-app,web-app}/cordis.patch.yml`  、  `packages/core/agent-loop/src/runtime-context.ts`  、  `apps/cli/src/bin.ts`  |
| 四维理论与工程融合 | Pat Helland《Immutability Changes Everything》、Jay Kreps《The Log》、David Parnas 模块化论文、Lamport 因果序 + 生产级 SLI/SLO 与 4 条排障链路 |
| 读者硬核收获 | 彻底建立 AI-Native 运行时心智模型，掌握四级声明式 Overlay、取消事务原子性、KV-Cache 前缀保护投影器与单一合法入口防线 |

📑 全文目录与锚点导航

一、案发现场还原（Postmortem 0003）：HTTP 200 却满屏白屏，Agent 是怎么把假服务器验收通过的？
二、AI-Native 范式升维：为什么拿传统 MVC 和微服务的脑子看 Agent 运行时，处处都会拧巴？
三、底座拆解：Profiles、Bundles 与四级声明式 Overlay 如何“拼”出一台运行时？
四、心脏剖面：Turn / Step 12 步确定性状态机与 RuntimeContextProjection 源码深潜
五、无特权核心的秘密：三大事件域、20 条扩展接缝与多端编译复用边界
六、实战课程级拆解：手写 Profile Overlay、复刻投影器源码与故障前后验收对比表
七、工业级生产实践：SLI/SLO 观测指标、降级熔断、六大反模式、四条排障链路与 10 项 Checklist
八、粉丝互动与架构师交流区：你撞见过 Agent“满嘴跑火车假装验收成功”的荒诞现场吗？

全景图：DeepSeek Harness 基础篇技术路线图（9:16 清新浅色竖版 · 一眼看清全局骨架）

### 一、案发现场还原（Postmortem 0003）：HTTP 200 却满屏白屏，Agent 是怎么把假服务器验收通过的？

很多有七八年经验的后端或全栈架构师，第一次把 **DeepSeek Harness（ `@deepseek-ai/dsh-root` ）** 拉到本地打开目录树时，都会有一种措手不及的陌生感。三万多次提交、六十多个独立业务包、五种截然不同的运行形态（Web 工作台、桌面端、无头命令行、JSON-RPC SDK、编辑器 ACP 协议），既找不到传统 Spring Boot 那种熟悉的  `Application.main`  硬编码入口，也找不到普通前端项目那种直接敲一句  `vite dev`  就能跑起来的独立开发服务器。

如果一上来就照本宣科地从根目录开始念清单，读完三千字你大概率还是雾里看花。架构这东西，永远是在**出事的现场**看得最透彻。DeepSeek Harness 官方仓库的  `docs/postmortem/`  目录里，坦诚记录了四起极具含金量的真实生产与研发故障。其中编号 **0003（ `0003-web-agent-gui-feedback-loop.zh.md` ）** 的那起事故，几乎把新手团队——甚至连大模型自己——对现代 Agent 运行时最容易产生的全部误判，一次性暴露在了聚光灯下。

把时间拨回到那次真实会话的案发现场：持久化会话标识为  `session-3eb796c2-5159-4686-affe-df8719f6f987` ，当时用户本地机器上已经通过完整宿主跑起了一个 DeepSeek Harness Web GUI，监听在本地回环 **3081 端口**，选中的工作区目录是  `/Users/tn.shen/Documents/deepseek-harness-gui-master/test` （一个空目录）。用户在浏览器界面里给当前正在运行的 Web Agent 下达了一个看似再普通不过的需求：**修改当前 Web 界面的主题样式，并自行完成验收确认。**

接下来发生的事情，如果我们直接对照持久化会话日志的精确事件序列号（ `seq` ）逐帧回放，每一个做过线上排障的工程师都会看得直冒冷汗：

- **第一幕·甩锅给人类（  `seq 30939`  ）**：第 2 轮，Agent 顺顺当当地改完了主题源码并完成了构建。但到了最关键的验收环节，它突然卡壳了——因为当时的运行时环境压根没有把“你现在正跑在本地 3081 端口的 Web GUI 里”这个事实显式注入给模型。Agent 对自己身处哪个进程、哪个端口一无所知，于是在回复里客客气气地把验收动作甩回给了用户：“代码已改完，请你自行运行命令或打开 Web 应用检查效果。”对组装后的真实应用，它连一次探活都没做。
- **第二幕·迷信 HTTP 200，端出一张大白屏（  `seq 31865`  ）**：用户当然不买账，第 3 轮直接追问要求它自己跑起来验证。Agent 翻看目录时发现了  `apps/web/package.json`  ，顺手就在 5173 端口 拉起了一个独立的裸 Vite 开发服务器，接着用工具请求了一下根路径，看到状态码稳稳返回 HTTP 200 ，便信心满满地向用户汇报：“本地页面已成功启动并验证通过！”可用户切过去一看，浏览器里白茫茫一片，打开开发者工具控制台，赫然挂着一行致命运行时异常：  `client-modules: window.__DSH_BOOT__ is missing or not an object`  。原因说穿了极度残酷： 前端静态壳子返回 200 根本不代表应用活着 ——DeepSeek Harness 的 Web 客户端高度依赖完整后端宿主（  `dsh web`  ）动态注入的全局启动元数据清单  `window.__DSH_BOOT__`  （包含插件静态资源路由、能力开关与会话挂载点），脱离宿主的裸 Vite 本质上就是一具没有灵魂的空壳。
- **第三幕·验收了影子替身，漏掉了真页面（  `seq 34309 → 34441`  ）**：被用户打脸后，第 4 轮 Agent 终于摸到了正确的  `dsh web`  启动命令。但它紧接着又犯了一个极其隐蔽的工程大忌：为了不阻塞当前 Shell 工具调用，它在命令末尾随手加了一个原始后台符号  `&`  ，绕过 Harness 受管进程生命周期，在 3334 端口 新起了一个无人认领的“替代服务器”。随后它兴冲冲地去探测 3334 端口，看到既有 HTTP 200 又有完整的启动 manifest，再次宣布大功告成。讽刺的是，从头到尾它压根没去看过一眼用户浏览器里真正打开着的 3081 端口 ！
- **第四幕·事后诸葛亮与僵尸进程清理（  `seq 34681`  ）**：直到第 5 轮，用户自己刷新 3081 端口并告知“3081 已经生效了”，Agent 才如梦初醒，在序列  `34681`  仓促排查宿主机上已经存在的进程，灰头土脸地去清理那个游离在 3334 端口上的野生后台进程。

### 事故复盘的第一性洞见：这根本不是“模型不够聪明”，而是底座契约缺了四根承重柱 复盘 Postmortem 0003 时，如果只把锅扣在“大模型太笨，居然去起裸 Vite”上，那就彻底看浅了。站在系统架构的视角审视，这起事故精准暴露了 Agent 运行时基础架构最致命的四处裂缝：1） 应用入口不唯一 ：仓库里竟然允许一个注定白屏的裸 Vite 命令被随意拉起，没有在配置期主动拒跑；2） 运行时表面（Runtime Surface）隐式化 ：宿主没有把当前真实监听地址（3081 端口）和运行模式以结构化上下文显式喂给模型；3） 进程生命周期失控 ：工具执行层允许通过裸  `&`  逃逸出受管句柄，留下僵尸端口；4） 健康检查停留在传输层 ：把 TCP 连通或 HTTP 200 当成了应用级就绪。

官方团队在这次复盘之后，并没有去堆砌一堆“请务必检查 3081 端口、千万不要乱起 Vite”的脆弱提示词，而是直接在架构底层动了外科手术：由 Web 启动器把规范回环地址注入  `app:web-surface`  提示词区段与  `$DSH_WEB_URL`  环境变量；让独立裸 Vite 在配置加载阶段就直接报错拒跑（并用  `Server.listen()`  探针测试锁死）；明确区分生产构建刷新既有 URL 与  `pnpm run dev:web`  热更新路径。

### 二、AI-Native 范式升维：为什么拿传统 MVC 和微服务的脑子看 Agent 运行时，处处都会拧巴？

在传统规则驱动架构里，请求进来走网关、路由到 Controller、调 Service、查 MySQL、吐一个 JSON 响应，整个链路是**静态编译装配、无状态短事务、确定性分支、人类主动操作界面**。

可一旦切进 **AI-Native 运行时**，这四个前提同时崩塌了。如果你不先在脑子里完成一次范式切换，看到 DeepSeek Harness 里连  `agent-loop`  主循环本身都是普通插件、连前端页面都不能脱离后端单独起、连“发给模型的一段系统提示”都要专门写一个  `RuntimeContextProjection`  状态投影器去管，你一定会觉得“是不是过度设计了”？

恰恰相反，这些看似“绕远路”的设计，每一处都能在计算机科学半个世纪的奠基性论文里找到硬核的理论锚点：

- 锚点一：从“代码硬编码拼装”到“信息隐藏与声明式组合”——David Parnas（1972）《On the Criteria To Be Used in Decomposing Systems into Modules》 。Parnas 在这篇模块化奠基论文中指出，划分模块的唯一正确准则不是按执行流程切分步骤，而是 把每一个未来可能独立变化的设计决策藏进单独的模块边界里 。放到 Agent 运行时中，什么在剧烈变化？承载形态在变（Web 工作台、桌面端、CI 无头单次执行器、Python SDK、Zed 编辑器 ACP 服务端）、底层大模型厂商在变、安全审批策略在变、工具集也在变。如果把这些变化硬写进主循环的  `if/else`  里，三个月代码就会腐化成没人敢动的泥潭。DeepSeek Harness 的解法干脆利落： 主进程里 没有任何特权核心 ，连主循环、模型适配和会话存储全部通过注册接缝挂载，靠分层配置文件按需拼装 。
- 锚点二：从“可变内存状态”到“不可变追加日志 + 纯函数投影”——Pat Helland（2015）《Immutability Changes Everything》与 Jay Kreps（2013）《The Log》 。传统服务习惯在内存里维护一个  `messages[]`  数组，随时  `push`  、随时原地修改、压缩上下文时直接  `splice`  截断。一旦遇到 Postmortem 0003 那种需要精确回溯  `seq 30939 → 34681`  到底发生了什么的故障，或者请求发出前被用户点“取消”、流式吐字到一半断网重连，原地可变状态瞬间就会变成一锅无法复现的浆糊。Pat Helland 和 Jay Kreps 早就给出了分布式系统的终极答案： 把追加日志（Append-Only Log）当作唯一事实源，一切内存视图与发给模型的历史消息数组，都是从日志派生出的纯投影（Projection） 。DeepSeek Harness 的  `session.jsonl`  与  `deriveMessages()`  正是这一思想在 Agent 领域的彻底贯彻。
- 锚点三：从“单步请求响应”到“有界因果序状态机”——Leslie Lamport（1978）《Time, Clocks, and the Ordering of Events》与 Anthropic（2024）《Building Effective Agents》 。传统接口只有一次往返，而 Agent 收到一条用户指令后，会触发概率性的多步递归：思考 → 调多个工具 → 看结果 → 再思考 → 可能中途被压缩、被取消、被插入新消息。Anthropic 在工程报告里反复强调，生产级 Agent 靠的不是花哨的静态图编排，而是 紧凑、可观测、错误边界清晰的确定性主循环 。DeepSeek Harness 用全局单调递增的  `seq`  锁死所有持久化事件的因果序，把概率性的模型推理严严实实装进了 Turn（轮次）× Step（步进） 的确定性外壳里。
- 锚点四：从“隐式人类常识”到“显式运行表面（Explicit Runtime Surface）” 。人类开发者切浏览器标签页时，肉眼扫一眼地址栏就知道自己在看 3081 端口，这是不言自明的隐式上下文；但对运行在沙箱与工具调用后面的 Agent 而言， 凡是没有以结构化事实显式投喂到上下文里的环境状态，统统等于不存在 。Postmortem 0003 里 Agent 满世界乱起 5173 和 3334 端口，正是因为运行时表面没有被当成一等公民纳入架构契约。

| 架构演化维度 | 传统 Cloud-Native / SPA 规则架构 | DeepSeek Harness AI-Native 运行时架构 |
| --- | --- | --- |
| 系统装配方式 | 编译期硬编码组装 Controller / Service；前端可独立 Mock 预览 | ** Profiles + Bundles 四级声明式叠加 ** ：  `dsh-base`  打底，场景外壳按需挂载，支持  `--dump-config`  审计 |
| 状态与日志观 | 内存/数据库原地更新（Mutable State）；日志仅作事后文本排错 | ** 日志即唯一事实源（Log-Centric） ** ：追加写  `session.jsonl`  ，发往模型的历史与 UI 视图皆由纯函数派生 |
| 入口合法性 | 允许仓库并存多个 dev/preview/demo 脚本，能返回 HTTP 200 即算就绪 | ** 单一合法 Node 入口 ** ：收口至  `dsh --profile <name>`  ；独立裸 Vite 配置期直接拒跑，杜绝假绿白屏 |
| 核心循环特权 | 框架主干代码拥有最高特权，外部扩展只能靠侵入式改源码或打补丁 | ** 零特权核心（Zero Privileged Core） ** ：连  `agent-loop`  、  `llm`  、  `session`  都是挂在 20 条接缝上的普通插件 |
| 上下文与缓存 | 每次请求动态拼接字符串模板，时间或状态一变就全量击穿缓存 | **非持有提交的状态投影器（  `RuntimeContextProjection`  ）**：  `deepEqualJson`  去重保护 KV-Cache 前缀稳定性 |
| 失败与取消语义 | HTTP 500 抛给前端弹窗；中途取消容易在库里残留半截脏记录 | **  `prepareCall`  取消原子保护**：发包前取消零提交系统/用户消息；失败重试记入  `assistant/attempt`  账本 |

### 三、底座拆解：Profiles、Bundles 与四级声明式 Overlay 如何“拼”出一台运行时？

搞明白范式差异之后，我们直接切进源码的第一个物理抓手：**当你敲下  `dsh --profile web` 、 `dsh --profile headless`  或者  `dsh --profile acp`  时，进程里究竟发生了什么？**

在 DeepSeek Harness 中（详见  `docs/architecture.md`  与  `packages/bundle/` ），运行时的装配逻辑彻底摒弃了“写死五个不同的 main 函数”的做法。无论你启动哪一种形态，底层走的都是同一套**从空插件列表出发、按严格确定顺序逐层叠加补丁（Overlay）的计算引擎**。

3.1 一座底座 + 四套外壳 + 一个极简特例

打开仓库的  `packages/bundle/`  目录，你会看到六个定位极其克制的 Bundle 包，它们之间构成了非常清爽的“地基 + 外壳”拓扑：

- **公共地基  `dsh-base`  （  `packages/bundle/base/cordis.patch.yml`  ，约 22.8 KB）**：它是  `web`  、  `headless`  、  `sdk`  、  `acp`  四大标准形态共同的底层骨架，一次性把模型适配层、核心工具体系、Session 持久化、沙箱与审批策略、设置中心、凭据管理、遥测与插件管理器全部装配到位。
- **形态外壳  `dsh-web-app`  （  `packages/bundle/web-app/cordis.patch.yml`  ，约 27.4 KB）**：在  `dsh-base`  之上挂载完整的后端 Host、前端静态资源服务化分发、  `window.__DSH_BOOT__`  启动清单注入、工作区目录选择器（  `directory-picker`  ）、按  `.gitattributes`  声明代码审阅层级的  `forge-panel`  ，以及 4 套开箱即用的智能体预设（  `standard`  、  `ptc`  、  `minimal`  等）。
- **无头执行外壳  `dsh-headless`  （  `packages/bundle/headless/cordis.patch.yml`  ，仅 1.7 KB） ：面向 CI/CD 流水线与自动化批处理脚本。翻开它的真实源码你会拍案叫绝——它 不挂载任何 Host、HTTP 服务器、Web 运行时或浏览器插件**，干脆利落地把  `hmr`  、  `credentials`  、  `authorization`  、  `deepseek-account`  全部设为  `disabled: true`  （因为一次性自动化任务直接使用启动时环境变量凭据，而非交互式凭据库），仅插入  `headless-startup`  与  `headless-runner`  两个极简插件，通过  `dsh --profile headless "<task>"`  跑完即打印持久化结果退出。
- **编辑器协议外壳  `dsh-acp-app`  （  `packages/bundle/acp-app/cordis.patch.yml`  ，仅 499 字节！）**：面向 Zed 等外部代码编辑器。因为标准输出  `stdout`  必须 100% 留给 ACP 协议帧，它同样只用十几行配置关掉  `session-title-llm`  与  `hmr`  ，插入  `acp-app-startup`  和  `@deepseek-ai/dsh-acp`  （通过  `inject: [acpAppStartup]`  声明启动顺序依赖），瞬间就把同一套核心引擎变成了编辑器后端。
- **SDK 服务端外壳  `dsh-sdk-app`  与极简特例  `dsh-sdk-minimal`  **：前者叠加在  `dsh-base`  上提供完整 JSON-RPC 能力；而  `dsh-sdk-minimal`  则是官方刻意维护的唯一不继承  `dsh-base`  的独立 Bundle——它从零声明一棵最小插件树，专门服务于对冷启动延迟和内存体积极度敏感的嵌入式场景。

3.2 四级覆写优先级与 `--dump-config` 透明审计

任何大型插件系统，最怕的就是“配置散落在七八个地方，线上出事根本不知道最终生效的是哪一份”。DeepSeek Harness 用一条铁板钉钉的四级叠加链彻底终结了这种混沌：

- 第一级（有序 Bundles） ：按 Profile 声明的顺序依次应用基础 Bundle 与场景外壳 Bundle；
- **第二级（Profile 自身  `cordis.patch.yml`  ）**：针对当前 Profile 的局部定制，按行 ID 精准整行替换（如改写  `system-prompt`  的  `personaPrefix`  ）或使用  `- insert:`  插入新插件；
- 第三级（Harness Home 全局用户补丁） ：存放在用户  `$DSH_HOME`  目录下，跨 Profile 生效的个人或企业内网定制（如统一切换私有模型网关或调整默认沙箱目录）；
- **第四级（命令行  `--patch`  临时覆写层）**：运行期最高优先级，适合临时开启调试插件或灰度验证单条配置，且对  `preset`  内部的  `config.plugins`  遵循完全一致的层级规则。

更妙的是，你随时可以在终端敲一行 ** `dsh --profile web --dump-config` **，引擎不会真正启动服务，而是直接把四级叠加计算完毕后的**整棵最终插件树**完整打印在屏幕上。结合 Postmortem 0003 的教训：这套机制确保了全仓有且只有一个合法的 Node 启动收口—— `dsh --profile <name>` ，仓库的 CI 静态守卫  `scripts/verify-application-entrypoints.ts`  会直接拦截任何绕过装配链私自起服务或裸跑前端的旁路脚本。

图 1：DeepSeek Harness Profiles × Bundles 四级声明式叠加与单一合法入口架构（纯内联 SVG）

### 四、心脏剖面：Turn / Step 12 步确定性状态机与 RuntimeContextProjection 源码深潜

运行时装配好、端口拉起来之后，真正决定一套 Agent 引擎是“玩具脚本”还是“工业级系统”的分水岭，藏在  `packages/core/agent-loop/`  里。我们直接剖开它的两块核心肌肉：**Turn / Step 12 步确定性状态机**，以及刚刚从源码里挖出来的绝佳样本—— ** `RuntimeContextProjection`  运行时上下文投影器**。

4.1 为什么必须把“一次对话”严格拆成 Turn 与 Step 两层？

很多初学者写 Agent 循环，习惯写一个  `while (hasToolCall)`  的扁平循环，把用户输入、模型回复、工具执行全塞在一锅里。但只要放进真实并发交互场景——比如模型正在执行第 3 步工具调用时，用户又在输入框里追加了一条“顺便把测试也改一下”的排队消息；或者第 2 步模型返回超时触发重试；或者用户在请求发出去前 10 毫秒点了“停止生成”——扁平循环立刻就会陷入状态错乱。

DeepSeek Harness 在  `docs/architecture.md`  与  `packages/core/agent-loop/src/index.ts`  中将生命周期严密地切分为两级：

- Step（步进） ：严格对应 一次完整的模型推理请求 + 该次推理触发的所有工具调用与结果落盘 。每一个 Step 都有独立的  `step/start`  与  `step/end`  边界。
- Turn（轮次） ：由 零个或多个连续 Step 构成的完整交互周期。它在认领第一批输入前打开  `turn/start`  ，只要上一轮工具调用欠下了新一轮模型推理、或者收件箱（  `src/inbox.ts`  ）里又排进了新的用户输入，就无缝拉起下一个 Step；直到无事可欠，依次执行串行收尾钩子  `agent/turn-stopping`  ，最后写入  `turn/end`  。

顺着  `agent-loop`  的执行脉络，这 **12 步确定性流水线**里藏着五个极其硬核的工程不变量（Invariants）：

- 双快照冻结（Snapshot Freeze） ：认领输入后、组装提示词前，主循环立刻冻结当前的 **  `modelSelection`  （模型选择快照） 与  `ToolStep`  （工具视图快照）**。即便这一步因为上游 429 限流或网络抖动触发了自动重试，重试也会 100% 沿用同一份模型与工具快照，彻底杜绝“第一次发包用的是模型 A 和 12 个工具，重试时配置热更新变成了模型 B 和 14 个工具”的上下文撕裂。
- **  `agent/pre-step`  准入拦截零空转**：所有挂载在  `agent/pre-step`  洋葱瀑布流上的插件都可以决定拒绝、改写或放行这批输入（返回  `reject`  或  `enter(messages, startsRequestSeries?)`  ）。如果首条输入被拒绝或改写为空，系统直接关闭整个  `turn`  ，**绝不产生任何空的  `step/start`  垃圾事件**。
- **  `prepareCall()`  取消事务性保护**：进入  `step/start`  之后、真正向模型发包之前，循环会经过  `agent/request`  钩子与适配器的  `prepareCall()`  。这里立着一条铁律：**只要在这两个阶段发生取消（Cancel），候选的  `system/message`  和已认领的  `user/message`  一律不提交进持久化日志**！这意味着用户狂点“取消”时，会话日志里绝不会残留“只有用户提问、没有模型回答”的孤儿脏消息。
- **纯日志派生冻结（  `deriveMessages()`  ）**：真正越过取消点后，主循环先提交系统提示增量与用户消息、按需落盘  `request/header`  与  `request/context`  ，随后**完全从持久化追加日志中调用  `deriveMessages()`  派生并冻结发往模型的历史数组**。这就是前面提到的 Pat Helland 与 Jay Kreps 的“日志即事实源”原则——发给大模型的每一条历史，在磁盘日志里都有精确对应的  `seq`  。
- **流式双轨结算（  `assistant/message`  vs  `assistant/attempt`  ）**：请求进入  `llm/stream`  后，进程内会实时广播  `agent/assistant-stream`  的  `start → chunk* → end`  瞬态帧，供前端实现毫秒级打字机渲染；但在发出已提交的  `end`  帧之前，主循环必须先把完整紧凑流原子结算为一条持久化记录—— **成功落盘  `assistant/message`  ，失败/重试/中途取消则记入仅作账本的  `assistant/attempt`  **。随后如有  `tool/call*`  ，依次穿过  `tools/pre-execute → tools/execute → tools/post-execute`  三段瀑布并落盘  `tool/result*`  ，闭合  `step/end`  。

4.2 一手源码深潜：`RuntimeContextProjection` 如何兼顾事务安全、防注入与 KV-Cache 稳定？

还记得 Postmortem 0003 的修复核心吗？宿主必须把  `app:web-surface` （当前监听 3081 端口、工作区目录、运行模式）动态注入给 Agent。但如果你把这段动态上下文写进了 System Prompt，或者每一步都无脑往消息列表里塞一遍，立刻会引爆两个灾难：**一是彻底击穿大模型推理引擎的 KV-Cache 前缀缓存（首字延迟 TTFT 暴涨、输入 Token 账单翻倍）；二是如果请求在  `prepareCall()`  被取消，内存里提前更新了“已发送快照”的状态，下一轮就会把关键环境信息漏发！**

翻开  `packages/core/agent-loop/src/runtime-context.ts`  这份仅 90 行却堪称艺术品的一手源码，看看 DeepSeek Harness 是怎么用  `RuntimeContextProjection`  一举解决四个底层难题的：

- 难题一：只提议、不持有提交权（Non-Owning Commit） 。类注释第一句就写得斩钉截铁：  `Tracks the last retained runtime-context snapshot without owning its commit`  。它的  `project(sections)`  方法只返回一个候选的  `UserMessage`  （  `source: { kind: 'runtime-context', form: 'snapshot', sections }`  ），**绝不在  `project()`  里提前改写内部的  `this.retained`  状态**！真正推进  `this.retained`  的唯一途径，是构造函数里监听的权威事件  `ctx.on('session/event', ...)`  ——只有当会话日志真真切切把这条  `user/message`  落盘提交了，  `this.retained`  才会更新。哪怕  `prepareCall()`  被取消十次，状态也纹丝不动！
- **难题二：用  `deepEqualJson()`  死守 KV-Cache 前缀**。每次生成候选快照前，代码先对比  `deepEqualJson(previous, sections)`  ：只要当前运行表面（比如 3081 端口、工作区路径）和上一次已提交的快照语义完全一致，  `project()`  直接返回  `undefined`  ，一字节多余的  `<system-reminder>`  都不往上下文里塞，把 KV-Cache 命中率死死护住。
- 难题三：精准感知上下文压缩（Compaction）失效 。当长会话触发历史压缩时，早期的  `runtime-context`  事件可能被替换进了压缩摘要。  `RuntimeContextProjection`  在  `session/event`  监听器里专门判断  `isReplacementSurfaceEvent(event) && event.sourceEventSeqs?.includes(this.retained.seq)`  ——一旦发现自己保留的那条快照被压缩替换了，立刻将  `this.retained`  置为  `null`  ；下一轮调用  `project()`  时，它不仅会重新注入最新环境事实，还会把引导语切换为 显式覆盖声明 （  `It replaces earlier versions of this context, including any retained in conversation summaries`  ），防止大模型被旧摘要里的过期端口信息误导！
- 难题四：防标签闭合逃逸（Prompt Boundary Escaping） 。因为运行表面里包含工作区目录路径等外部可控字符串，万一某个恶意仓库目录名里藏着  `</system-reminder>`  闭合标签，就能伪造系统边界指令。源码用一行  `.replace(/<\/system-reminder\s*>/gi, tag => '<\\' + tag.slice(1))`  在拼接阶段直接把所有试图闭合标签的字符串转义，滴水不漏。

图 2：Turn / Step 12 步确定性状态机与 RuntimeContextProjection 事务投影流转图（纯内联 SVG）

### 五、无特权核心的秘密：三大事件域、20 条扩展接缝与多端编译复用边界

看懂了装配和状态机，很多资深架构师会追问下一个直击本质的问题：**既然连  `agent-loop` 、 `llm`  和  `session`  都是插件，那不同插件之间到底靠什么协作，才不会互相踩脚、把事件总线变成一团乱麻？**

DeepSeek Harness 给出的答案，是把全仓事件严苛地切割为**三大互不越界的事件域（Three Event Domains）**，并在上面铺设了 **20 条清晰命名的注册扩展接缝（Capability & Lifecycle Seams）**：

- 第一域：Session Events（持久化事实域） 。判断一条信息该不该发往 Session Events 的标准只有一句话： “进程重启或会话回放时，如果丢了它，系统还能不能完整还原现场？” 凡是答案是否定的——  `turn/start`  、  `step/start`  、  `system/message`  、  `user/message`  、  `assistant/message`  、  `assistant/attempt`  、  `tool/call`  、  `tool/result`  、  `compaction`  替换事件——一律走 Session Events 落盘。反过来，纯 UI 动画、打字机中间分片、临时的按钮悬停状态，严禁污染持久化日志。
- 第二域：Agent Events（活跃运行态拦截域） 。这些事件全部携带当前活跃的  `Agent`  实例，只在内存运行态生效，用于观察或改写在途工作——例如  `agent/pre-step`  （决定放行或改写输入）、  `agent/request`  （改写发往模型的请求元数据）、  `agent/assistant-stream`  （毫秒级推送瞬态流式分片给 Web Session-follow 适配器）、  `agent/turn-stopping`  （在轮次收尾前做串行最终校验）。
- 第三域：Capability Events（能力策略接缝域） 。这是最体现架构解耦功力的一层：  `fs/*`  、  `tools/*`  、  `sandbox/*`  、  `approval/*`  等能力接缝 完全独立于 Agent 主循环存在 。无论你是做企业级文件读写审计、敏感命令拦截、还是高并发工具统计折叠，只需把插件挂到对应的 Capability 接缝上，连  `agent-loop`  的一行源码都无需碰。

5.1 多端复用与 SSH 远端运行时的工程细节

顺着第 5 层（交互与渠道层  `apps/`  &  `vendor/im` ）往下看，还有三处非常容易在实战中救命的基础设施设计：

- Browser 与 Node 双目标编译复用 ：通过根目录的  `tsconfig.client.json`  与  `tsconfig.node.base.json`  ，同一份共享 Client 协议包会分别编译出面向浏览器和面向 Node.js 的两套独立产物。Web UI、Desktop 桌面端（内置持久化远程配置能力）和 CLI 共享一套强类型契约，避免了多端协议重复开发和字段漂移。
- SSH 远端启动防弹窗与 OOM 堆诊断 ：很多工程师习惯 SSH 连上远程 Linux 开发机跑  `dsh web`  。CLI 启动器会自动检测 SSH 会话环境——在 SSH 模式下只打印规范的监听地址，绝不傻乎乎地尝试拉起远端不存在的桌面浏览器；更贴心的是，在源码运行模式下如果遭遇 V8 内存溢出（OOM），启动包装器会自动保留堆诊断快照信息，让你事后能直接定位是哪个插件把内存吃光了。
- **IM 渠道解耦（  `vendor/im`  ）**：飞书等即时通讯平台适配器被独立归类在  `vendor/im`  下，借助内核的统一消息元素模型，让同一台 Harness 运行时既能当开发者本地工作台，也能直接化身常驻成员接入团队群聊与工单流。

图 3：三大事件域边界、20 条标准扩展接缝与多端复用拓扑（纯内联 SVG）

5.2 为什么多端复用与启动契约不能靠文档口头约定，必须落成自动化门禁？

在实际带团队做多端 AI 运行时架构时，有一个极其残酷的经验教训：凡是只写在架构评审 PPT 或新人 Wiki 里的边界规则，最多撑不过三个迭代就会被紧急需求击穿。比如今天有同学为了联调快一点，在  `apps/web/package.json`  里顺手加了一条独立前端脚本；明天又有同学为了省事，在共享客户端协议包里偷偷引入了一个 Node 专有工具函数；后天某个 Coding Agent 为了让眼前的功能跑通，绕过  `dsh --profile`  直接起了一个裸子进程。

DeepSeek Harness 对这些日常腐化采取的是一套极其冷酷的**零信任静态门禁**：根目录的  `scripts/verify-application-entrypoints.ts`  在每次提交和 CI 流水线里扫描所有入口声明，确保无论 Web、桌面端、无头命令行还是编辑器协议，都严格收口在同一条装配链上；双目标  `tsconfig.client.json`  与  `tsconfig.node.base.json`  交叉编译会在第一时间把误入浏览器包的 Node 依赖红灯拦下；而  `Server.listen()`  启动探针单测则直接锁死了裸 Vite 必须配置期拒跑的行为。把人的记忆换成机器的断言，才是基础架构在三万次提交后依然保持清爽的真正底气。

### 六、实战课程级拆解：手写 Profile Overlay、复刻投影器源码与故障前后验收对比表

纸上谈兵永远学不会架构。这一章我们直接动手，挑出全篇最核心的三块积木—— **声明式 Profile 补丁配置**、**非持有提交的  `RuntimeContextProjection`  投影器**、以及**根治 Postmortem 0003 的独立裸 Vite 启动拦截器**——全部压缩成严格不超过 42 行、拿来就能放进自己项目里跑的生产级代码模板。

6.1 实战模板一：零入侵定制无头自动化 Profile Overlay（提炼自 `packages/bundle/headless/cordis.patch.yml`）

```
# 企业 CI 流水线专用无头 Profile 补丁（叠加在 dsh-base 之上）
- id: system-prompt
  config:
    personaPrefix: >-
      You are an automated CI coding agent powered by {{model}}.

# 显式关闭不需要的交互式外壳与热重载，缩短冷启动耗时
- id: hmr
  disabled: true
- id: credentials
  disabled: true
- id: deepseek-account
  disabled: true

# 按需插入无头启动器与执行器（注意 !!js 仅合法用于 config 内部）
- insert:
    - id: headless-startup
      name: '@deepseek-ai/dsh-headless/startup'
    - id: headless-runner
      name: '@deepseek-ai/dsh-headless'
      inject: [headlessStartup]
      config:
        task: !!js ctx.headlessStartup.task
        sessionId: !!js ctx.headlessStartup.sessionId
        json: !!js ctx.headlessStartup.json

- id: sandbox-policy
  inject: [headlessStartup]
  config:
    mode: !!js process.env.DSH_PERMISSION_MODE ?? 'workspace-write'
    workspaceRoot: !!js process.cwd()
```

留意这份真实风格的配置里的两个细节：第一，所有不用的重型交互插件（ `hmr` 、 `credentials` 、 `deepseek-account` ）直接按行 ID 设为静态布尔  `disabled: true` ；第二，动态读取上下文的  `!!js`  表达式**严格只写在  `config:`  块内部**，绝不写到  `disabled:`  这种 Loader 元字段里（这同样能帮你避开我们将在资深篇深挖的 Postmortem 0002 大坑）。写完后，只需跑一次  `dsh --profile ci-headless --dump-config`  就能把最终装配树打印出来逐行审计。

6.2 实战模板二：防取消脏状态 + 护 KV-Cache 的运行时表面投影器（精简自 `runtime-context.ts`）

```
export interface ContextSection { readonly id: string; readonly text: string }
export interface ProjectedMsg { readonly role: 'user'; readonly text: string; readonly sections: readonly ContextSection[] }

export class RuntimeSurfaceProjector {
  // undefined: 从未提交过；null: 历史快照已被 compaction 替换失效
  private retained: { seq: number; sections: readonly ContextSection[] } | null | undefined;

  /** 仅由持久化日志落盘事件驱动状态推进，彻底隔离 prepareCall 取消 */
  onSessionEvent(ev: { type: string; seq: number; sections?: readonly ContextSection[]; replacedSeqs?: number[] }): void {
    if (ev.type === 'user/message' && ev.sections) {
      this.retained = { seq: ev.seq, sections: ev.sections };
    } else if (this.retained && ev.replacedSeqs?.includes(this.retained.seq)) {
      this.retained = null;
    }
  }

  /** 提议候选消息但不修改 retained；语义未变返回 undefined 保护 KV-Cache */
  project(sections: readonly ContextSection[]): ProjectedMsg | undefined {
    if (this.retained === undefined && sections.length === 0) return;
    if (this.retained && JSON.stringify(this.retained.sections) === JSON.stringify(sections)) return;
    const intro = this.retained === undefined
      ? 'Current runtime session surface:'
      : 'Updated runtime surface (replaces earlier versions and compaction summaries):';
    const safeBody = sections
      .map((s) => s.text)
      .join('\n\n')
      .replace(/<\/system-reminder\s*>/gi, (tag) => `<\\${tag.slice(1)}`);
    return { role: 'user', text: `<system-reminder>\n${intro}\n\n${safeBody}\n</system-reminder>`, sections };
  }
}
```

这 30 行代码浓缩了工业级上下文工程的四条铁律：**非持有提交权**（ `project()`  只算不改，落盘才更新  `retained` ）、**增量去重护缓存**（内容一致直接返回  `undefined` ）、**感知压缩重置**（旧快照被摘要吞掉后重新声明覆盖权）、**防闭合标签注入**（正则转义外部路径里的  `</system-reminder>` ）。无论你是用 TypeScript、Python 还是 Java 写自己的 Agent 框架，这套模式都可以原封不动搬过去。

6.3 实战模板三：从根源封死“裸 Vite HTTP 200 白屏”的配置期守卫

```
// apps/web/vite.config.ts —— 拒绝绕过完整 dsh web 宿主的孤立启动
import { defineConfig } from 'vite';

const HOST_BOOT_TOKEN = process.env.DSH_WEB_HOST_MANAGED;
const IS_DEV_SERVER = process.argv.some((arg) => arg === 'dev' || arg === 'serve');

export default defineConfig(({ command }) => {
  if (command === 'serve' && IS_DEV_SERVER && HOST_BOOT_TOKEN !== '1') {
    throw new Error(
      '[dsh-web] Refusing standalone Vite server: window.__DSH_BOOT__ requires the full dsh web host. ' +
      'Run `pnpm run dev:web` (HMR) or verify the active `$DSH_WEB_URL` instead.',
    );
  }
  return { build: { outDir: 'dist', sourcemap: true } };
});
```

把失败提前到配置期抛出清晰报错（Fail-Fast），比在文档里写十遍“请不要直接运行  `vite dev` ”管用一万倍——无论是人类新人还是自主编码 Agent，只要试图拉起裸 Vite，0.2 秒内就会撞上这堵明确指路的墙，再也不会发生 Postmortem 0003 里对着 5173 端口 HTTP 200 欢呼的荒诞剧。

6.4 Postmortem 0003 架构修补前后全维度验收对比表

| 验证与运行维度 | 修补前（Postmortem 0003 事故态） | 修补后（现行工业级架构基线） |
| --- | --- | --- |
| 运行表面可见性 | Agent 不知道当前跑在 3081 端口，序列  `30939`  把验收甩回用户 | Web 启动器自动注入  `app:web-surface`  区段 +  `$DSH_WEB_URL`  环境变量 |
| 裸 Vite 5173 误启动 | 允许独立拉起并返回 HTTP 200，浏览器白屏报  `window.__DSH_BOOT__`  缺失 | 独立 Vite 在配置阶段即抛错拒跑，并由  `Server.listen()`  探针单测锁死 |
| 后台进程生命周期 | Agent 用原始  `&`  起 3334 影子替身，游离在受管句柄之外留下僵尸进程 | 禁止绕过既有  `$DSH_WEB_URL`  另起炉灶；生产刷新既有端口，开发走  `dev:web`  HMR |
| 健康检查判据 | 把根路径 HTTP 200 等同于应用就绪，彻底漏检客户端初始化崩溃 | 要求完整宿主启动清单、规范回环端口匹配与真实页面渲染无运行时异常 |
| 跨端与 CI 防退化 | 依赖人工 Code Review 记忆，随时可能冒出新的旁路入口脚本 |  `verify-application-entrypoints`  静态门禁强锁单一合法入口  `dsh --profile`  |

### 七、工业级生产实践：SLI/SLO 观测指标、降级熔断、六大反模式、四条排障链路与 10 项 Checklist

在头部科技公司落地企业级 Agent 工作台时，代码跑通只是万里长征第一步。真正决定系统能不能扛住几百个工程师高频并发、长会话不崩、出事三分钟能定位的，是下面这套完整的生产级可观测、熔断降级与排障沉淀。

7.1 基础运行时核心 SLI/SLO 指标与熔断降级策略

| 核心可观测 SLI 指标 | 生产健康基线 / 告警红线 | 触发告警时的熔断降级与处置策略 |
| --- | --- | --- |
|  `boot_manifest_ready_ratio`  （启动清单完整率） | 基线  `100%`  ；任意  `< 99.9%`  触发 P1 告警 | 立即阻断流量切入并核查反向代理是否截断了宿主动态注入的  `window.__DSH_BOOT__`  响应头/脚本块 |
|  `pre_call_cancel_orphan_rate`  （取消孤儿消息率） | 硬红线必须严格等于  `0%`  | 只要  `session.jsonl`  出现无对应发包的孤儿  `user/message`  ，立刻排查是否有人绕过  `prepareCall`  取消事务提前写了日志 |
|  `runtime_ctx_kv_cache_hit_ratio`  （前缀缓存命中率） | 长会话基线  `≥ 82%`  ；跌破  `60%`  触发成本告警 | 检查是否有插件把毫秒时间戳、随机数或未去重对象塞进了 System Prompt 或绕过了  `RuntimeContextProjection`  |
|  `unmanaged_child_port_leaks`  （游离端口/子进程数） | 会话关闭后  `5s`  内必须归零 | 核查工具插件是否在 Shell 层放行了脱离进程组的  `&`  守护进程，强制回收到受管进程组统一清理 |
|  `step_retry_attempt_ratio`  （  `assistant/attempt`  占比） | 常规  `< 3%`  ；突增  `> 15%`  触发熔断降级 | 按模型快照与错误码分桶，自动切换备用模型 Provider 并在 UI 显式提示降级状态，避免无效重试烧穿预算 |

7.2 新手与转型团队最容易踩爆的六大基础反模式

- 反模式 1：把 HTTP 200 当成应用健康检查全部标准 。Postmortem 0003 已经用惨痛现场证明，静态壳子、错误网关页和缺启动清单的裸 Vite 全都能返回漂亮的 HTTP 200。生产探活必须校验宿主注入的应用级就绪契约（如  `__DSH_BOOT__`  与真实接口握手）。
- 反模式 2：在提示词里直接拼装动态环境变量，击穿 KV-Cache 。每轮对话都把当前时间、动态内存占用或重复的运行表面拼接到 System Prompt 头部，等于每轮主动把大模型推理引擎的 Prefill 缓存全部废掉，延迟翻倍、账单翻倍。动态表面必须像  `RuntimeContextProjection`  那样尾部增量投影并做深相等去重。
- 反模式 3：跳过日志事实源，直接拿前端 UI 状态数组发给大模型 。前端为了渲染体验往往会折叠工具输出、截断长文本或插入临时 Loading 占位。一旦拿 UI 状态反喂模型，轻则上下文丢失，重则把前端报错文案喂给模型诱发幻觉。发往模型的消息数组必须 100% 由持久化日志经  `deriveMessages()`  纯函数派生。
- **反模式 4：在  `agent-loop`  主循环里写  `if (profile === 'web')`  特权分支**。一旦开了这个口子，很快就会长出  `if (profile === 'acp')`  、  `if (profile === 'feishu')`  ，半年后谁也不敢动主循环。任何形态差异都必须拆成独立 Bundle 插件和标准 Capability 接缝。
- **反模式 5：在共享 Client 代码包里随手  `import fs from 'node:fs'`  **。因为  `tsconfig.client.json`  和  `tsconfig.node.base.json`  面向浏览器与 Node 双目标编译，一个随手引入的 Node 内置模块会让浏览器打包直接炸裂。跨端共享逻辑只能依赖  `Cosmokit`  等运行时无关原语。
- **反模式 6：允许工具调用在 Shell 里用原始  `&`  启动长驻服务**。脱离 Harness 受管生命周期的后台服务既无法在会话结束时自动回收，又极易像 3334 端口那样变成“影子替身”污染验收结果。所有后台长驻任务必须走框架受管任务注册表。

7.3 一线排障实战手册：从“配置不生效”到“日志断链”的四条黄金定位链路

- **链路一：用  `--dump-config`  三秒穿透四级 Overlay 迷雾**。改了插件配置却没生效，别盲目加日志，直接执行  `dsh --profile web --dump-config`  打印最终插件树，按行 ID 自下而上核对是否被  `$DSH_HOME`  全局补丁或 CLI  `--patch`  覆写，或是否写错了  `preset`  内部  `config.plugins`  作用域。
- 链路二：Web 白屏与 SSH 远端启动快速定界 。白屏先看控制台有无  `window.__DSH_BOOT__ is missing`  ——有则说明访问了裸 Vite 或错误反代端口；SSH 远端启动时 CLI 刻意只打印规范地址而不强行弹浏览器，只需核对 SSH 端口转发与  `$DSH_WEB_URL`  是否一致；若源码模式触发 V8 内存溢出，直接提取 CLI 自动保留的堆诊断快照分析驻留对象。
- **链路三：顺着  `session.jsonl`  事件序列精确定性中断原因**。看到只有  `turn/start`  和  `turn/end`  、中间无  `step/start`  → 首条输入被  `agent/pre-step`  策略拒入；看到  `step/start`  但无  `system/message`  和  `user/message`  → 在  `prepareCall()`  前被干净取消；看到  `assistant/attempt`  而非  `assistant/message`  → 本次推理失败或重试，紧随其后的字段记录了精确错误码。
- 链路四：排查动态上下文不更新或重复注入 。检查  `session.jsonl`  中最近一条  `source.kind === 'runtime-context'`  的  `user/message`  序列号  `seq`  ，再看之后是否发生了包含该  `seq`  的  `compaction`  替换事件——如果未发生替换且  `sections`  深度相等，不重复发送正是保护 KV-Cache 的正常行为。

7.4 基础架构落地 10 项渐进式自查 Checklist

- [ ] 单一合法入口收口 ：是否已将所有运行形态统一收口至单一启动命令，并用 CI 静态守卫封死仓库内的旁路预览脚本？
- [ ] 独立前端配置期拒跑 ：脱离完整宿主无法注入启动清单的前端开发服务器，是否在配置加载期直接抛错拒跑？
- [ ] 运行时表面显式注入 ：当前监听端口、工作区目录与运行模式是否通过结构化上下文区段与环境变量显式暴露给 Agent？
- [ ] 四级 Overlay 透明审计 ：配置叠加优先级是否清晰确定，并支持类似  `--dump-config`  的无副作用最终配置树打印？
- [ ] Turn / Step 两级边界清晰 ：是否严格区分多步交互周期（Turn）与单次模型推理+工具调用（Step），并冻结步级模型与工具快照？
- **[ ]  `prepareCall`  取消原子性**：发包前取消时，是否确保不向持久化日志提交任何孤儿系统/用户消息？
- [ ] 日志唯一事实源 ：发往大模型的消息数组是否 100% 由追加日志经纯函数派生，与前端 UI 临时状态彻底解耦？
- [ ] 投影器保护 KV-Cache ：动态运行表面是否采用非持有提交投影器，兼顾深相等去重、压缩失效重发与闭合标签转义？
- [ ] 三大事件域互不越界 ：持久化事实（Session）、运行态拦截（Agent）与能力策略（Capability）是否严格分域，主循环零特权分支？
- [ ] 受管进程与远端友好 ：是否禁止原始  `&`  逃逸出受管进程生命周期，并在 SSH 远端模式下禁用强弹浏览器、保留 OOM 堆诊断？

### 八、粉丝互动与架构师交流区：你撞见过 Agent“满嘴跑火车假装验收成功”的荒诞现场吗？

### 💬 粉丝互动与架构师交流区（欢迎在评论区甩出你的真实踩坑！） 复盘完 DeepSeek Harness 官方的 Postmortem 0003 （对着 5173 裸 Vite 的 HTTP 200 欢呼、又拿 3334 影子端口替代 3081 真页面验收），估计不少正在折腾 Coding Agent 或内部 AI 工作台的兄弟已经笑出声了——因为类似的“表面全绿、实则翻车”现场，在真实生产里实在太常见了！ 🗳️ 评论区投票（直接回复数字，看看大家最容易栽在哪一关）： 1️⃣ 假绿验收坑 ：Agent 看到 HTTP 200 或编译 0 报错就宣布完工，打开一看满屏白屏 2️⃣ 缓存击穿坑 ：不小心把时间戳或动态上下文塞进 System Prompt，KV-Cache 命中率归零、账单翻倍 3️⃣ 脏日志状态坑 ：用户中途点停止生成，会话记录里留下一堆半截脏消息，下一轮直接报错 4️⃣ 配置泥潭坑 ：Web、CLI、IM 多端硬写  `if/else`  ，改一个渠道顺手把另外两个渠道改崩 📌 互动彩蛋与深度答疑 ：如果你正在参考 DeepSeek Harness 或从零搭自己的企业级 Agent 运行时，最卡脖子的是 启动装配设计、Turn/Step 状态机落盘、还是 KV-Cache 上下文投影 ？欢迎在评论区留下你的具体场景（例如技术栈 + 业务形态）， 点赞最高的 3 条一线架构问题，我会直接按源码级颗粒度回复可落地的改造方案 ！ 如果这篇超过一万字的一手源码深潜帮你少走了几个月的架构弯路，记得 点赞、在看、收藏、转发 给身边一起搞 AI 工程化的研发搭档——下一篇 《进阶篇》 ，我们将直接切开官方 Postmortem 0001 ，看看为什么一个 178 个单测全绿、100% 行覆盖率 的插件，连上 Zed 编辑器第一秒就当场崩盘！

🚨 提醒各位老板 / 技术一号位必看

别让企业 AI 白烧钱！

上项目前花 5 分钟看完这份实战指南，省下几十万试错成本与半年弯路

**🛡️ 突出避坑****企业上 AI，先避坑** —— 提前绕开架构失控、安全合规与盲目堆模型的深坑

**⚡ 突出极速****两天拍板企业 AI** —— 拒绝数月空转扯皮，48 小时清晰定路线、定场景、定落地

**💰 突出控本****AI 落地，先算账再干** —— 先算清 Token、算力与 ROI 账本，让每一分投入都见效

👇 立即查看完整资料（公众号内请长按复制下方链接至浏览器打开）👇

**https://weimingweidata-crypto.github.io/ai-landing/**

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzIwMTI1MDU3MQ%3D%3D&mid=2247484899&idx=1&sn=91804336d6685343e212fc44519c83e1&chksm=977d71507c4c18acfe8bd9c41835cdc74184732c2202e22fe6c07ed4d21a32198c13225f835f
