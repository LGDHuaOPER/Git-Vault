---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039322&idx=1&sn=98c422b73298e2e1357be5d00eb6b1d1&chksm=812012cfb6579bd99dc38c5778db38fef4b75be1bdfc0cbc778697f7449f52a0962c33db014a"
title: "从 Google 到 OpenClaw，为什么大半个 AI 圈都在押注这个协议？"
account: "ArchSynapse AI"
published_at: "2026-03-10 23:00:00"
saved_at: "2026-11-15 12:40:32"
sync_id: "art_27c9c86e096f4153a01bd8f4be5c464e"
parse_status: "ok"
---

# 从 Google 到 OpenClaw，为什么大半个 AI 圈都在押注这个协议？

![图片 1](附件资源/从%20Google%20到%20OpenClaw，为什么大半个%20AI%20圈都在押注这个协议？/img_1.gif)

![图片 2](附件资源/从%20Google%20到%20OpenClaw，为什么大半个%20AI%20圈都在押注这个协议？/img_2.gif)

![图片 3](附件资源/从%20Google%20到%20OpenClaw，为什么大半个%20AI%20圈都在押注这个协议？/img_3.gif)

![图片 4](附件资源/从%20Google%20到%20OpenClaw，为什么大半个%20AI%20圈都在押注这个协议？/img_4.svg)

![图片 5](附件资源/从%20Google%20到%20OpenClaw，为什么大半个%20AI%20圈都在押注这个协议？/img_5.svg)

![图片 6](附件资源/从%20Google%20到%20OpenClaw，为什么大半个%20AI%20圈都在押注这个协议？/img_6.gif)

![图片 7](附件资源/从%20Google%20到%20OpenClaw，为什么大半个%20AI%20圈都在押注这个协议？/img_7.svg)

![图片 8](附件资源/从%20Google%20到%20OpenClaw，为什么大半个%20AI%20圈都在押注这个协议？/img_8.gif)

![图片 9](附件资源/从%20Google%20到%20OpenClaw，为什么大半个%20AI%20圈都在押注这个协议？/img_9.gif)

![图片 10](附件资源/从%20Google%20到%20OpenClaw，为什么大半个%20AI%20圈都在押注这个协议？/img_10.gif)

![图片 11](附件资源/从%20Google%20到%20OpenClaw，为什么大半个%20AI%20圈都在押注这个协议？/img_11.gif)

![图片 12](附件资源/从%20Google%20到%20OpenClaw，为什么大半个%20AI%20圈都在押注这个协议？/img_12.gif)

# 儿童急走追黄蝶，飞入菜花无处寻

2026 年 2 月 26 日，OpenClaw 发布新版本，将 ACP 线程绑定 Agent 提升为一等公民运行时。

仅仅 10 天后的 3 月 8 日，它又在 v2026.3.8 中为 ACP 加入了来源追踪和会话历史持久化——这个拥有 **28 万+ GitHub Star** 的开源 AI 助手，正在以两周一迭代的节奏，把 ACP 深度融入自己的核心架构。

而在它之前，已经有一长串名字排在了同一阵营：**Google Gemini CLI、Anthropic Claude Code、OpenAI Codex CLI、JetBrains Junie……** 短短半年，超过 30 个 AI Agent 涌入了同一个协议。

这不是巧合。

当这个行业里最聪明的一群人，不约而同地押注同一件事，你至少应该搞清楚—— **他们看到了什么？**

故事要从一个让开发者抓狂的日常说起。

想在 JetBrains 里用 Claude Code？不行，人家只支持 VS Code。想在 Neovim 里跑 Gemini CLI？抱歉，得自己折腾半天适配。好不容易在 Cursor 里用顺手了一个 Agent，换个编辑器，一切从零开始。

**选了 Agent 就等于选了编辑器。** 这种荒谬的绑定，像极了十年前的另一个场景。

那时候，每个编程语言要为每个编辑器单独写语法高亮、代码补全、跳转定义的插件。M 个语言 × N 个编辑器 = M×N 份重复劳动。直到 2016 年，微软推出了 **LSP（Language Server Protocol）**，一切才改变——语言只需实现一次 LSP，就能在所有支持 LSP 的编辑器里工作。

现在，AI Agent 领域的"LSP 时刻"来了。

它叫 **ACP——Agent Client Protocol**。

Google、JetBrains、Anthropic、OpenAI、OpenClaw……它们押注的，就是这个东西。

## 一、ACP 到底是什么？

**ACP（Agent Client Protocol）** 是一个开放标准协议，定义了 AI 编程 Agent 与代码编辑器（Client）之间的通信规范。

简单说：**它让任何 AI Agent 可以接入任何代码编辑器，不需要为每个编辑器单独做适配。**

这个协议由 **Zed 编辑器团队** 发起，与 **Google** 合作首发（首个接入的是 Gemini CLI），随后 **JetBrains** 深度参与共建。2025 年 8 月正式发布，采用 **Apache License** 开源。

截至 2026 年 3 月，ACP 生态已经相当可观：

- 30+ 个 Agent 已接入，包括 Claude Code、Gemini CLI、Codex CLI、Cursor、Cline、Goose、OpenHands、OpenClaw、Kimi CLI、Mistral Vibe 等
- 6+ 个编辑器/客户端 支持，包括 Zed（原生）、JetBrains 全家桶、Neovim、Emacs、marimo、AionUi 等
- ACP Registry 已于 2026 年 1 月上线，Agent 注册一次，所有兼容编辑器自动可用

Zed CEO Nathan Sobo 说得很直白：**ACP 的目标，就是像 LSP 打破语言工具的集成壁垒一样，打破 AI Agent 的集成壁垒。**

## 二、ACP 解决了什么问题？

要理解 ACP 的价值，先看看没有它的世界有多痛。

### 痛点 1：N×M 的集成噩梦

假设市面上有 10 个主流 AI 编程 Agent，8 个主流编辑器。没有标准协议的情况下，要让每个 Agent 在每个编辑器里都能用，理论上需要 **10×8 = 80 份定制集成工作**。

每一份都意味着：理解编辑器的 API、适配 UI 交互、处理文件系统访问、调试兼容性问题……

这不是理论推演。现实中，Claude Code 最初只能在 VS Code 里用，Cursor 自己就是一个编辑器，Copilot 深度绑定 GitHub 生态。每个 Agent 团队都在重复造轮子。

有了 ACP，这个 N×M 问题变成了 **N+M**——每个 Agent 实现一次 ACP，每个编辑器实现一次 ACP，就能互相连通。

### 痛点 2：开发者被锁定

这是更隐蔽但更严重的问题。

当你选择了一个 AI Agent，你实际上也被迫选择了它绑定的编辑器。喜欢 Neovim 的键位操作？抱歉，这个 Agent 不支持。习惯了 JetBrains 的重构功能？对不起，那个 Agent 只能在 VS Code 里跑。

**开发者应该有权选择自己喜欢的编辑器，同时使用自己喜欢的 AI Agent。** 这两个选择不应该互相绑定。

The Register 在报道 ACP 时用了一个很精准的标题："Google and Zed push protocol to pry AI agents out of VS Code's clutches"（Google 和 Zed 推出协议，把 AI Agent 从 VS Code 的掌控中解放出来）。

### 痛点 3：Agent 开发者被迫分心

对于 Agent 开发者来说，他们最擅长的是 AI 能力——模型调优、工具调用、代码理解、上下文管理。但在没有标准协议的情况下，他们不得不花大量精力去适配各种编辑器的 API、处理 UI 渲染、管理文件系统权限。

这就像让一个后端工程师同时写前端、做运维、搞设计——不是不行，但效率极低。

ACP 的出现让分工变得清晰：**Agent 专注 AI 逻辑，编辑器专注用户体验，协议负责连接两者。**

## 三、技术架构深度拆解

好，接下来进入硬核部分。我们来看 ACP 的技术架构到底是怎么设计的。

### 3.1 设计哲学：三个核心原则

ACP 的架构设计遵循三个原则，理解了这三个原则，就理解了它为什么长这样：

**① MCP-friendly（对 MCP 友好）**

ACP 基于 JSON-RPC 构建，并且主动复用 MCP（Model Context Protocol）的数据类型。这意味着如果你已经熟悉 MCP，学习 ACP 的成本非常低。两个协议不是竞争关系，而是互补关系（后面会详细讲）。

**② UX-first（用户体验优先）**

ACP 的设计目标不是"技术上最优雅"，而是"用户体验最好"。它提供了足够的灵活性来清晰渲染 Agent 的意图和操作，但不会过度抽象。换句话说，它是为了让编辑器能给用户呈现一个好用的 AI 交互界面而设计的。

**③ Trusted（基于信任模型）**

ACP 假设你在使用一个你信任的代码编辑器，与一个你信任的 AI 模型对话。在这个信任前提下，编辑器会给 Agent 提供本地文件访问和 MCP Server 连接的能力，同时你仍然保留对 Agent 工具调用的控制权。

### 3.2 通信层：JSON-RPC + 双向通信

ACP 的底层通信基于 **JSON-RPC 2.0**，这是一个成熟的、轻量级的远程过程调用协议。

**传输方式：**

- 本地 Agent ：通过 stdin/stdout 通信。编辑器启动 Agent 子进程，所有消息通过标准输入输出传递。
- 远程 Agent ：支持 HTTP + WebSocket，适用于云端部署的 Agent。

**关键特性：双向请求**

这一点非常重要。ACP 不是单向的"编辑器发指令，Agent 执行"模式。**Agent 也可以主动向编辑器发请求。**

比如，Agent 想执行一个可能有风险的操作（删除文件、运行 shell 命令），它可以通过 ACP 向编辑器发起权限请求，编辑器弹出确认框让用户决定。这种双向通信机制让 Agent 的行为更加可控和安全。

### 3.3 Session 机制：一个连接，多个对话

ACP 引入了 **Session** 的概念。一个 Agent 连接可以支持 **多个并发 Session**，每个 Session 是一个独立的对话线程。

你可以把它想象成浏览器的标签页——一个浏览器窗口（连接）里可以开多个标签页（Session），每个标签页里的对话互不干扰。

Session 的生命周期：

- 客户端通过  `new_session`  创建一个新 Session
- 在 Session 内通过  `prompt`  发送用户消息
- Agent 通过 Notification 流式返回结果
- Session 可以被列出（  `session/list`  ）、关闭（  `session/close`  ）或删除（  `session/delete`  ）

这种设计让用户可以同时进行多个独立的 AI 对话，比如一个 Session 在重构代码，另一个在写测试，互不影响。

### 3.4 实时流式更新：Notification 机制

AI Agent 的响应通常是流式的——一个 token 一个 token 地生成。ACP 通过 **JSON-RPC Notification** 机制实现了实时 UI 更新。

Agent 在处理请求时，会持续发送 Notification 给编辑器，编辑器收到后实时刷新界面。用户看到的效果就是：Agent 的回复像打字一样逐渐出现，而不是等半天突然蹦出一大段。

这个机制也用于更新 Session 状态。比如 Agent 正在执行一个耗时操作，它可以通过  `session/update`  Notification 告诉编辑器当前进度，编辑器可以展示一个进度条或状态提示。

### 3.5 终端能力：Agent 可以执行 Shell 命令

这是 ACP 一个非常实用的能力。Agent 可以通过  `terminal/create`  方法在编辑器环境中执行 shell 命令。

来看一个实际的 JSON-RPC 请求示例：

```
{
  "jsonrpc": "2.0",
  "id": 5,
  "method": "terminal/create",
  "params": {
    "sessionId": "sess_abc123def456",
    "command": "npm",
    "args": ["test", "--coverage"],
    "env": [
      { "name": "NODE_ENV", "value": "test" }
    ],
    "cwd": "/home/user/project",
    "outputByteLimit": 1048576
  }
}
```

这个请求让 Agent 在用户的项目目录下执行  `npm test --coverage` 。注意几个细节：

- sessionId ：绑定到特定 Session，确保操作上下文正确
- env ：可以设置环境变量
- cwd ：指定工作目录
- outputByteLimit ：限制输出大小，防止 Agent 被海量日志淹没

但这个能力不是默认开启的。Agent 在使用前 **必须** 检查客户端是否支持终端能力：

```
{
  "jsonrpc": "2.0",
  "id": 0,
  "result": {
    "protocolVersion": 1,
    "clientCapabilities": {
      "terminal": true
    }
  }
}
```

只有当  `terminal`  为  `true`  时，Agent 才能调用终端方法。这种"能力协商"机制保证了协议的安全性和兼容性。

### 3.6 认证机制

ACP 支持  `authenticate`  方法，允许 Agent 在创建 Session 之前要求客户端先完成认证。

流程是这样的：

- Agent 在初始化响应中声明支持的认证方法
- 客户端调用  `authenticate`  ，传入认证方法 ID
- 认证成功后，客户端才能创建 Session

这对于需要付费订阅或企业级权限控制的 Agent 来说非常重要。

### 3.7 初始化握手：能力协商

ACP 连接建立的第一步是 **初始化握手**。客户端发送  `initialize`  请求，Agent 返回自己的能力信息。

这个过程中，双方会交换：

- 协议版本号 （protocolVersion）：确保兼容性
- 客户端能力 （clientCapabilities）：比如是否支持终端、是否支持 MCP 转发
- Agent 信息 （agentInfo）：Agent 的名称、版本等元数据
- 认证方法 ：Agent 支持哪些认证方式

这种"先握手再干活"的设计，让 Agent 和编辑器可以根据对方的能力动态调整行为，而不是硬编码假设对方支持什么。

### 3.8 可扩展性：_meta 字段

ACP 在所有请求和响应中都预留了  `_meta`  字段，用于附加自定义元数据。协议规范明确要求：**实现方不得对 _meta 中的值做任何假设。**

这意味着 Agent 和编辑器可以通过 _meta 传递协议之外的自定义信息，而不会破坏协议兼容性。这是一个非常聪明的设计——既保持了协议的简洁性，又为未来的扩展留足了空间。

## 四、ACP 与 MCP：不是竞争，是互补

很多人第一次听到 ACP 时会问： **"这跟 MCP 是什么关系？是要取代 MCP 吗？"**

答案是：**完全不是。它们解决的是不同层面的问题。**

用一句话概括：

> **MCP 管的是"Agent 怎么连接工具"，ACP 管的是"Agent 怎么连接编辑器"。**

更具体地说：

| 维度 | MCP（Model Context Protocol） | ACP（Agent Client Protocol） |
| --- | --- | --- |
| ** 解决的问题 ** | Agent 如何访问外部工具和数据源 | Agent 如何与代码编辑器交互 |
| ** 连接方向 ** | Agent ↔ 工具/数据源（纵向） | Agent ↔ 编辑器/客户端（横向） |
| ** 发起方 ** | Anthropic 发起，现已捐赠给 Linux 基金会 | Zed 发起，与 Google、JetBrains 共建 |
| ** 通信协议 ** | JSON-RPC 2.0 | JSON-RPC 2.0（复用 MCP 数据类型） |
| ** 典型场景 ** | Agent 调用搜索引擎、读取数据库、操作 API | Agent 在编辑器中编辑代码、执行命令、展示结果 |

在一个完整的 AI 编程工作流中，两者是这样协作的：

```
编辑器 ←——ACP——→ AI Agent ←——MCP——→ 工具/数据源
（Zed/JetBrains）        （Claude Code）      （GitHub API/数据库/搜索引擎）
```

编辑器通过 ACP 把用户的指令传给 Agent，Agent 通过 MCP 调用各种外部工具获取信息，然后再通过 ACP 把结果返回给编辑器展示。

而且 ACP 在设计上主动拥抱了 MCP：

- 复用 MCP 的 JSON 数据类型 ，降低开发者的学习成本
- 编辑器可以把自己配置的 MCP Server 传递给 Agent ，Agent 直接连接使用
- 编辑器甚至可以把自己暴露为一个 MCP Server ，通过代理隧道让 Agent 访问编辑器的能力

这种"不重复造轮子，而是站在 MCP 肩膀上"的设计思路，大大降低了生态的碎片化风险。

值得一提的是，编辑器把 MCP Server 配置传递给 Agent 的过程也非常优雅。当用户在编辑器中配置了一些 MCP Server（比如连接 GitHub API 的 Server、连接数据库的 Server），编辑器在通过 ACP 发送 prompt 时，会把这些 MCP Server 的配置信息一并传过去。Agent 收到后，直接连接这些 MCP Server 使用，不需要用户在 Agent 端重复配置。

更进一步，编辑器自身也可以作为一个 MCP Server 存在。比如编辑器想把"当前打开的文件列表"、"光标位置"、"选中的代码片段"等信息暴露给 Agent，它可以启动一个本地 MCP Server，然后把这个 Server 的配置也传给 Agent。由于有些 Agent 只支持 stdio 方式连接 MCP，编辑器还可以提供一个小型代理（proxy），把请求隧道回自身。

这种设计的精妙之处在于：**ACP 和 MCP 各司其职，但又无缝衔接。** 开发者不需要关心底层的协议切换，一切都在幕后自动完成。

## 五、生态现状：谁在用 ACP？

ACP 从 2025 年 8 月发布到现在，不到一年时间，生态扩张速度相当惊人。

### 编辑器/客户端端

| 编辑器 | 状态 | 说明 |
| --- | --- | --- |
| ** Zed ** | ✅ 原生支持 | ACP 的发起者，支持实时编辑、语法高亮、Agent 跟随 |
| ** JetBrains 全家桶 ** | ✅ 集成中 | IntelliJ IDEA、PyCharm 等，2025.3.2 版本起支持 |
| ** Neovim ** | ✅ 插件支持 | CodeCompanion 和 avante.nvim 两个插件 |
| ** Emacs ** | ✅ 插件支持 | agent-shell 插件 |
| ** marimo ** | ✅ 内置支持 | Python notebook 环境 |
| ** AionUi ** | ✅ 支持 | 免费开源的本地 GUI 应用 |
| ** Eclipse ** | 🔄 原型阶段 | ACP/MCP 支持原型开发中 |

### Agent 端（部分列表）

已接入 ACP 的 Agent 超过 30 个，这里列举一些知名的：

- Claude Code （Anthropic）—— 通过 Zed 的 SDK 适配器接入
- Gemini CLI （Google）—— ACP 的首个合作伙伴，参考实现
- Codex CLI （OpenAI）—— 通过 Zed 的适配器接入
- Cursor —— 知名 AI 编辑器的 CLI 版本
- Cline —— 流行的开源 AI 编程助手
- Goose （Block）—— 开源 AI 开发工具
- OpenClaw —— GitHub 28 万+ Star 的开源 AI 助手。v2026.2.26 将 ACP 线程绑定 Agent 提升为一等公民运行时，支持 Discord/Telegram 持久化通道绑定；v2026.3.8 进一步新增 ACP 来源追踪元数据（  `--provenance`  ）和会话历史持久化修复，持续强化 ACP 的生产可用性
- OpenHands —— 社区驱动的 AI 开发平台
- Junie （JetBrains）—— JetBrains 自家的 AI Agent
- Kimi CLI （月之暗面）—— 国内 AI 公司的 CLI Agent
- GitHub Copilot —— 2026 年 1 月进入公开预览
- Augment Code、Blackbox AI、Mistral Vibe、OpenCode 等

### ACP Registry：一次注册，处处可用

2026 年 1 月 28 日，Zed 和 JetBrains 联合推出了 **ACP Registry**。

这是什么？简单说，就是一个 **Agent 的应用商店**。

Agent 开发者只需要在 Registry 注册一次自己的 Agent，所有兼容 ACP 的编辑器就能自动发现和安装它。用户在 Zed 里可以一键安装，在 JetBrains IDE 里也可以通过 "Install From ACP Registry..." 菜单安装。

这解决了 ACP 早期的一个痛点：虽然协议标准化了，但 Agent 的分发还是碎片化的——要么做成编辑器扩展，要么让用户手动安装。Registry 把这个最后一公里的问题也解决了。

目前 ACP Registry 采用 **策展制**（curated），只收录经过审核的、支持认证的 Agent。这保证了 Registry 中的 Agent 质量可靠、安全可控。首批上线的 Agent 包括 Gemini CLI、Claude Code、Codex CLI、Kimi CLI、Mistral Vibe 等 9 个。

对于 Agent 开发者来说，接入 Registry 的流程也很简单：按照 ACP 规范实现协议，提交注册信息，审核通过后就会出现在所有兼容编辑器的 Agent 列表中。Zed 和 JetBrains 的 IDE 都已经内置了 Registry 的浏览和安装界面。

### 治理结构

ACP 目前由两位核心维护者共同管理：

- Agus Zubiaga （Zed）—— Core Maintainer
- Sergey Ignatov （JetBrains）—— Lead Maintainer（2026 年 2 月加入）

JetBrains 的 Sergey 被提升为 Lead Maintainer，标志着 ACP 从"Zed 的项目"正式变成了一个 **多方共治的开放标准**。

## 六、发展时间线：从想法到生态

回顾 ACP 的发展历程，可以看到它的节奏非常快：

| 时间 | 里程碑 |
| --- | --- |
| ** 2025 年 8 月 27 日 ** | ACP 正式发布，Google Gemini CLI 首个接入 Zed |
| ** 2025 年 9 月 3 日 ** | Claude Code 通过 ACP 接入 Zed |
| ** 2025 年 10 月 2 日 ** | Zed 发布社区进展报告，Neovim、Emacs 等已接入 |
| ** 2025 年 10 月 6 日 ** | JetBrains 正式加入 ACP 共建 |
| ** 2025 年 10 月 16 日 ** | OpenAI Codex CLI 通过 ACP 接入 Zed |
| ** 2025 年 11 月 6 日 ** | Zed 推出 Agent Extensions 机制 |
| ** 2025 年 12 月 ** | 多个 RFD（Requests for Dialog）进入草案阶段 |
| ** 2026 年 1 月 28 日 ** | ACP Registry 上线，GitHub Copilot 进入公开预览 |
| ** 2026 年 2 月 26 日 ** | OpenClaw v2026.2.26 将 ACP 线程绑定 Agent 提升为一等公民运行时 |
| ** 2026 年 2 月 ** | JetBrains 的 Sergey Ignatov 成为 Lead Maintainer |
| ** 2026 年 3 月 8 日 ** | OpenClaw v2026.3.8 新增 ACP 来源追踪（Provenance）和会话历史持久化 |
| ** 2026 年 3 月 9 日 ** | ACP Registry RFD 完成，session/list 方法稳定 |

从发布到 JetBrains 加入只用了 **40 天**，到 Registry 上线只用了 **5 个月**。这个速度在开源协议领域是非常罕见的。

## 七、对开发者意味着什么？

说了这么多技术细节，回到最核心的问题：**ACP 对你——一个普通开发者——意味着什么？**

### 如果你是编辑器用户

**你终于可以"编辑器自由"了。**

喜欢 Neovim 的极简？用 Neovim。习惯 JetBrains 的强大重构？用 JetBrains。偏爱 Zed 的性能？用 Zed。无论你选哪个编辑器，都能用上 Claude Code、Gemini CLI、Codex 等主流 AI Agent。

你的编辑器选择和 AI Agent 选择，终于解耦了。

### 如果你是 Agent 开发者

**你只需要实现一次 ACP，就能触达所有编辑器的用户。**

不用再为 VS Code 写一个插件、为 JetBrains 写一个插件、为 Neovim 写一个插件。实现 ACP 协议，注册到 ACP Registry，所有兼容编辑器的用户都能一键安装你的 Agent。

这大大降低了 Agent 的分发成本，让你可以把精力集中在 AI 能力本身。

### 如果你是技术决策者

**ACP 代表了 AI 编程工具走向"可组合架构"的关键一步。**

就像微服务架构让后端系统变得可组合一样，ACP + MCP 的组合让 AI 编程工具栈变得可组合：编辑器是可替换的，Agent 是可替换的，工具是可替换的。你可以根据团队需求自由组合，而不是被锁定在某个厂商的全家桶里。

## 八、写在最后

每一次"协议标准化"的浪潮，都会带来一次生态大爆发。

HTTP 标准化了 Web 通信，催生了整个互联网产业。LSP 标准化了语言工具，让 VS Code 从一个轻量编辑器变成了开发者的首选 IDE。MCP 标准化了 Agent 与工具的连接，让 AI Agent 的能力边界大幅扩展。

现在，ACP 正在标准化 Agent 与编辑器的连接。

它还很年轻——协议版本号还是 1，很多 RFD 还在草案阶段，生态还在快速演进中。但从 Google、JetBrains、Anthropic、OpenAI 等巨头的积极参与来看，ACP 已经不是一个"会不会成功"的问题，而是一个"会多快成功"的问题。

对于开发者来说，现在是关注 ACP 的最佳时机。不一定要立刻深度参与，但至少应该：

- 了解 ACP 的基本概念和架构 （你已经做到了，恭喜）
- 试试在你的编辑器里通过 ACP 接入一个 Agent （Zed 和 JetBrains 都已经支持）
- 关注 ACP 的 GitHub 仓库和官网更新 （agentclientprotocol.com）

AI 编程的未来，不是某一个公司的产品，而是一个开放、可组合、互操作的生态系统。

ACP，就是这个生态系统的连接层。

## 附：常见误解澄清

在研究 ACP 的过程中，我发现有几个常见的误解值得澄清：

**误解 1："ACP 就是另一个 MCP"**

不是。ACP 和 MCP 解决的是完全不同的问题。MCP 是 Agent 连接工具的协议，ACP 是 Agent 连接编辑器的协议。它们是互补关系，不是竞争关系。而且 ACP 主动复用了 MCP 的数据类型，两者可以无缝协作。

**误解 2："ACP 是 Zed 的私有协议"**

不是。虽然 ACP 由 Zed 发起，但它从一开始就是开源的（Apache License），而且 JetBrains 已经深度参与共建，Sergey Ignatov 已经成为 Lead Maintainer。Neovim、Emacs 等社区也在独立实现 ACP 支持。它是一个真正的社区驱动的开放标准。

**误解 3："有了 ACP，所有 Agent 都能在所有编辑器里完美运行"**

还没到那一步。ACP 目前的协议版本是 1，还有很多功能在 RFD（Requests for Dialog）阶段。比如 session/close、elicitation（Agent 主动向用户提问）、proxy chains 等功能还在草案中。不同 Agent 和编辑器对 ACP 的实现程度也不一样。但方向是对的，生态在快速完善中。

**误解 4："ACP 只适用于代码编辑器"**

目前确实主要用于代码编辑器场景，但协议本身的设计是通用的——它定义的是"AI Agent 与客户端应用"之间的通信标准。marimo（Python notebook 环境）已经接入 ACP 就是一个例子。未来，ACP 完全有可能扩展到其他类型的客户端应用。


---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039322&idx=1&sn=98c422b73298e2e1357be5d00eb6b1d1&chksm=812012cfb6579bd99dc38c5778db38fef4b75be1bdfc0cbc778697f7449f52a0962c33db014a
