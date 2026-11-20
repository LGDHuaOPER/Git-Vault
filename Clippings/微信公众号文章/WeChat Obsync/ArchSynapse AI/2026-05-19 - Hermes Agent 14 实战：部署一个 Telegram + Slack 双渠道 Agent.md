---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039818&idx=1&sn=69bd4d268c0a31866e6132f73dcda95a&chksm=81201cdfb65795c98c025002c43c720c3c03d754b970f0f1df1bf4522f1cac179a4af1a58789"
title: "Hermes Agent 14 | 实战：部署一个 Telegram + Slack 双渠道 Agent"
account: "ArchSynapse AI"
published_at: "2026-05-19 20:00:00"
saved_at: "2026-11-16 09:16:04"
sync_id: "art_46e6721a9f984b35ae20e4b9c492eef4"
parse_status: "ok"
---

# Hermes Agent 14 | 实战：部署一个 Telegram + Slack 双渠道 Agent

# 理论的终点是实践的起点——部署才是真正的考试。

> 上一讲我们拆了 Gateway 的架构——适配器接口、session key 公式、消息归一化。这一讲动手实践：从零开始，配一个同时跑在 Telegram 和 Slack 上的 Hermes Agent。你会亲手走完整条链路：创建 Bot、配 Token、发语音消息看它转写、发图片看它理解、配 Cron 定时任务让日报自动投递到两个平台。

## 准备工作

确保你已经完成了基础安装：

```
# 安装 Hermes Agent（如已安装可跳过）
pip install hermes-agent

# 确认可用
hermes --version
```

你需要准备三样东西：一个 Telegram 账号（用来创建 Bot）、一个 Slack 工作区（你需要有管理员权限创建 App）、以及一个能跑 Hermes 的环境（本地机器或 VPS 都行）。

## 第一步：创建 Telegram Bot

### 1.1 找 BotFather 要 Token

在 Telegram 里搜索  `@BotFather` ，发送  `/newbot` ，按提示设置 Bot 名称和用户名。BotFather 会返回一个 Token：

```
Use this token to access the HTTP API:
7123456789:AAF1234567890abcdefghijklmnopqrstuv
```

这个 Token 就是  `TELEGRAM_BOT_TOKEN` 。**不要泄露它**——拿到 Token 就等于拿到了 Bot 的完全控制权。

### 1.2 关闭隐私模式

这一步**很容易漏掉**，但不做会导致 Bot 在群组里收不到消息。

在 BotFather 里发送  `/mybots`  → 选择你的 Bot → Bot Settings → Group Privacy → Turn off。

关闭后，Bot 可以接收群组里的所有消息。如果不关，Bot 只能看到  `/command`  格式的消息和 @提及——这意味着用户的正常对话 Bot 完全看不见。

### 1.3 获取你的用户 ID

在 Telegram 里搜索  `@userinfobot` ，给它发条消息，它会返回你的数字 ID（比如  `123456789` ）。这个 ID 用于授权控制——只有允许名单里的用户才能使用你的 Bot。

## 第二步：创建 Slack App

### 2.1 在 Slack API 控制台创建 App

访问  `https://api.slack.com/apps\` ，点 "Create New App" → "From scratch" → 输入 App 名称（比如 "Hermes Agent"）→ 选择你的工作区。

### 2.2 配置 Bot Token Scopes

进入 OAuth & Permissions → Scopes → Bot Token Scopes，添加以下权限：

| 权限 | 用途 |
| --- | --- |
|  `chat:write`  | 发送消息 |
|  `app_mentions:read`  | 检测 @提及 |
|  `channels:history`  | 读取公开频道消息 |
|  `channels:read`  | 列出公开频道 |
|  `groups:history`  | 读取私有频道消息 |
|  `im:history`  | 读取私聊消息 |
|  `im:read`  | 查看私聊信息 |
|  `im:write`  | 开启/管理私聊 |
|  `users:read`  | 查找用户信息 |
|  `files:read`  | 下载附件（语音、图片） |
|  `files:write`  | 上传文件（图片、音频、文档） |

### 2.3 启用 Socket Mode

进入 Settings → Socket Mode → 开启。

创建一个 App-Level Token，scope 选  `connections:write` ，取个名字（比如 "socket"）。你会拿到一个  `xapp-`  开头的 Token——这是  `SLACK_APP_TOKEN` 。

**为什么用 Socket Mode？** 因为它走 WebSocket 连接，不需要公网 HTTPS 端点。你的 Hermes 跑在家里的笔记本上也能用——不需要 nginx，不需要域名，不需要证书。

### 2.4 订阅事件

进入 Event Subscriptions → Subscribe to bot events，添加：

-  `message.im`  — 私聊消息
-  `message.channels`  — 公开频道消息
-  `message.groups`  — 私有频道消息
-  `app_mention`  — @提及事件

### 2.5 启用消息 Tab

进入 Features → App Home → 勾选 "Allow users to send Slash commands and messages from the messages tab"。

这样用户才能在 App 的 Messages 页面直接给 Bot 发私聊消息。

### 2.6 安装到工作区并获取 Token

回到 OAuth & Permissions，点 "Install to Workspace" → 授权。你会拿到一个  `xoxb-`  开头的 Bot Token——这是  `SLACK_BOT_TOKEN` 。

### 2.7 获取你的 Member ID

在 Slack 里点自己的头像 → Profile → 三个点菜单 → "Copy member ID"。这个 ID 用于授权控制。

## 第三步：配置 Hermes

有两种方式配置。用交互式向导更省心：

```
hermes gateway setup
```

向导会引导你填写 Token、允许用户列表等。

也可以直接写配置文件。Hermes 的 Gateway 配置从三个地方加载，优先级从高到低：

- 环境变量 （最高优先级）
-  `~/.hermes/config.yaml`
-  `~/.hermes/gateway.json`  （旧格式，兼容用）

下文如果提到  `~/.hermes/...` ，都默认指默认 profile 的目录；如果你启用了 profile，这些路径会随当前  `HERMES_HOME`  一起切换。

### 3.1 最简配置：环境变量

在  `~/.hermes/.env`  里写入：

```
# Telegram
TELEGRAM_BOT_TOKEN=7123456789:AAF1234567890abcdefghijklmnopqrstuv
TELEGRAM_ALLOWED_USERS=123456789

# Slack
SLACK_BOT_TOKEN=<SLACK_BOT_TOKEN>
SLACK_APP_TOKEN=<SLACK_APP_TOKEN>
SLACK_ALLOWED_USERS=U01ABC2DEF3
```

设了 `TELEGRAM_BOT_TOKEN` ，Gateway 就会自动启用 Telegram 适配器——不需要额外的  `enabled: true` 。Slack 同理，要配置 `SLACK_BOT_TOKEN` 和 `SLACK_APP_TOKEN`。

**授权控制**： `_is_user_authorized()`  的真实顺序，比“allow-all 在前、allowlist 在后”这种概念图更细一些：

- 先看平台级 allow-all
- 再处理少数平台的快捷放行分支
- 然后检查 DM pairing store 里是否已经配对成功
- 接着进入平台 / 群组 / 全局 allowlists
- 如果这些 allowlists 都没配置，再落到全局 allow-all 的兜底分支
- 仍不匹配，就拒绝

如果你不设允许名单，Gateway 启动时会打印警告提醒你。

### 3.2 进阶配置：config.yaml

如果你想精细控制，用  `~/.hermes/config.yaml` ：

```
platforms:
  telegram:
    enabled: true
    reply_to_mode: "first"          # 只有第一条分片回复原消息
    home_channel:
      chat_id: "123456789"          # 你的私聊 ID 或群组 ID
      name: "My Notes"
  slack:
    enabled: true
    extra:
      require_mention: true         # 频道里需要 @Hermes 才回复
      reply_in_thread: true         # 在线程里回复

# 语音转写
stt:
  enabled: true
  provider: "local"                 # 使用本地 faster-whisper，免费

# Session 策略
session_reset:
  mode: "both"                      # idle + daily 双重重置
  at_hour: 4                        # 每天凌晨 4 点重置
  idle_minutes: 1440                # 24 小时无活动重置

# 流式输出（可选，Telegram 效果尤其好）
streaming:
  enabled: true
  transport: "edit"                 # 通过编辑消息实现流式效果
  edit_interval: 1.0                # 每秒编辑一次（Telegram 限速约 1 次/秒）
  cursor: " ▉"                     # 流式光标
```

这里要注意一个实现细节：Gateway 这条配置链当前**不会**自动展开  `${TELEGRAM_BOT_TOKEN}`  这类占位符。也就是说，凭证更稳妥的放法仍然是  `.env`  / 环境变量； `config.yaml`  更适合放  `enabled` 、 `home_channel` 、 `reply_to_mode` 、 `stt`  这类结构化配置。

#### reply_to_mode 三种模式

 `PlatformConfig.reply_to_mode` （ `gateway/config.py`  第 155 行）控制 Bot 回复时是否引用用户的原始消息：

| 模式 | 行为 | 适用场景 |
| --- | --- | --- |
|  `"off"`  | 不引用 | 消息密集的群组，减少视觉噪音 |
|  `"first"`  | 仅第一条分片引用原消息 | ** 默认值 ** ，平衡可读性和上下文关联 |
|  `"all"`  | 所有分片都引用 | Bot 在群里回复多人时，方便追溯 |

## 第四步：启动 Gateway

```
hermes gateway
```

如果一切正常，你会看到类似输出：

```
[gateway] Telegram adapter connected (polling mode)
[gateway] Slack adapter connected (socket mode)
[gateway] 2 platforms connected
[hooks] Loaded hook 'boot-md' for events: ['gateway:startup']
[cron] ticker started (interval=60s)
```

现在去 Telegram 和 Slack 上给你的 Bot 发条消息试试。

## 消息格式适配：同一段 Markdown，两种渲染

Agent runtime 输出的是标准 Markdown。但 Telegram 和 Slack 对 Markdown 的支持差异很大。

### Telegram：MarkdownV2

Telegram 用自己的 MarkdownV2 格式。 `format_message()`  函数（ `telegram.py`  第 1973 行）做了完整的转换：

| 标准 Markdown | Telegram MarkdownV2 | 说明 |
| --- | --- | --- |
|  `**bold**`  |  `*bold*`  | 加粗语法不同 |
|  `*italic*`  |  `_italic_`  | 斜体语法不同 |
|  `~~strike~~`  |  `~strike~`  | 删除线语法不同 |
|  `## Header`  |  `*Header*`  | 标题变加粗（Telegram 没有标题） |
|  `[text](url)`  |  `[text](url)`  | 链接语法一致，但特殊字符需转义 |
| GFM 表格 | 代码块包裹 |  `_wrap_markdown_tables()`  把管道表格放进等宽代码块 |

转义是最麻烦的部分——MarkdownV2 要求  `_*[ ]()~>#+\-=|{}.!\`  这些字符在非格式化区域全部转义。 `_escape_mdv2()` （第 97 行）通过正则批量处理。

如果 MarkdownV2 解析失败（偶尔会遇到复杂嵌套），会自动降级为纯文本发送—— `_strip_mdv2()`  去掉所有转义字符。

### Slack：mrkdwn

Slack 的格式叫 mrkdwn（没有 a），跟标准 Markdown 也不同。 `format_message()`  函数（ `slack.py`  第 437 行）做转换：

| 标准 Markdown | Slack mrkdwn | 说明 |
| --- | --- | --- |
|  `**bold**`  |  `*bold*`  | 加粗用单星号 |
|  `*italic*`  |  `_italic_`  | 斜体用下划线 |
|  `~~strike~~`  |  `~strike~`  | 删除线用单波浪线 |
|  `## Header`  |  `*Header*`  | 标题变加粗（Slack 也没有标题） |
|  `[text](url)`  |  `<url|text>`  | 链接语法完全不同 |

额外注意：Slack 的  `&` 、 `<` 、 `>`  是控制字符，必须先转义为  `&amp;` 、 `&lt;` 、 `&gt;` ，再做格式转换。

### 长消息分片

Telegram 单条消息上限 4096 字符（按 UTF-16 code unit 计算），Slack 上限 39,000 字符。 `truncate_message()` （ `base.py`  第 2072 行）在超长时自动分片，关键细节：

- 代码块感知 ：分片点在 ````` 块内部时，会在当前分片末尾关闭代码块，下一个分片开头重新打开（带语言标签）
- 分片编号 ：多片时添加  `(1/3)`  、  `(2/3)`  指示器
- Telegram 用  `utf16_len`  而不是 Python  `len`  来计算长度——一个 emoji 在 UTF-16 里可能占 2 个 code unit

## 语音备忘录转写

这是移动端最实用的功能之一。在 Telegram 或 Slack 上发一段语音消息，Hermes 自动转写成文字再处理。

### 工作流程

```
用户发语音 → 适配器下载到音频缓存目录（默认 `~/.hermes/cache/audio/`）→ 转写引擎 → 文字注入 event.text → Agent 处理
```

- 下载 ：平台适配器通过  `cache_audio_from_url()`  （  `base.py`  第 490 行）把语音文件下载到本地缓存。Telegram 的  `.ogg`  、Slack 的  `.mp3`  /.webm` 都支持。
- 转写 ：如果  `stt.enabled: true`  （默认开启），  `transcribe_audio()`  （  `tools/transcription_tools.py`  第 562 行）自动选择可用的转写后端。
- 注入 ：转写结果替换原始的  `MessageEvent.text`  ，Agent 看到的直接是文字。

### 5 种转写后端

 `_get_provider()` （ `transcription_tools.py`  第 163 行）按优先级自动探测：

| 后端 | 配置 | 成本 | 延迟 |
| --- | --- | --- | --- |
| ** local ** （faster-whisper） | 无需配置，首次使用下载 ~150MB 模型 | 免费 | 取决于 CPU/GPU |
| ** local_command ** |  `HERMES_LOCAL_STT_COMMAND`  环境变量 | 免费 | 取决于命令 |
| ** groq ** |  `GROQ_API_KEY`  （有免费额度） | 免费/付费 | 快 |
| ** openai ** |  `OPENAI_API_KEY`  | 付费 | 快 |
| ** mistral ** |  `MISTRAL_API_KEY`  | 付费 | 快 |

**推荐**：本地开发用  `local` ，零成本零网络依赖；生产环境如果对延迟敏感，用  `groq` （有免费额度且速度快）。

配置示例：

```
stt:
  enabled: true
  provider: "local"     # 或 "groq"、"openai"
  local:
    model: "base"       # base / small / medium / large-v3
    language: "zh"       # 指定语言可提升准确率；不设则自动检测
```

## 图片理解

在 Telegram 或 Slack 上发一张图片（或截图），Agent 可以直接"看到"并理解它。

### 工作流程

```
用户发图片 → 适配器下载到图片缓存目录（默认 `~/.hermes/cache/images/`）→ media_urls 写入 MessageEvent → Agent 视觉理解
```

- 下载与缓存 ：  `cache_image_from_url()`  （  `base.py`  第 371 行）下载图片到本地，做 magic-byte 校验（确认是真图片而非 HTML 错误页），支持 PNG、JPEG、GIF、WebP。
- 相册合并 ：如果用户连发多张图片（Telegram 的 media group），真正负责收敛的是  `TelegramAdapter._queue_media_group_event()`  /  `_flush_media_group_event()`  ：它们按  `media_group_id`  做短暂缓冲，再把整组图片合成为一个  `MessageEvent`  。这样 Agent 拿到的不是一张张零散图片，而是一整组上下文完整的图片输入。
- 视觉输入 ：  `media_urls`  里的本地路径传给模型的 vision 能力。前提是你使用的模型支持多模态（Claude、GPT-4o 等）。

Telegram 上还有一个独特能力：**贴纸理解**。静态贴纸会被发给视觉模型识别，识别结果按  `file_unique_id`  缓存——同一个贴纸只需要识别一次。

## Home Channel 与自动投递

上一讲提到了 Home Channel 的概念。这里看看实际怎么配。

### 配置 Home Channel

每个平台可以设一个默认投递目的地：

```
# config.yaml
platforms:
  telegram:
    home_channel:
      chat_id: "123456789"    # 你的私聊 ID 或某个群组 ID
      name: "Hermes Notes"
  slack:
    home_channel:
      chat_id: "C01ABC2DEF3"  # Slack 频道 ID
      name: "#hermes-alerts"
```

也可以用环境变量：

```
TELEGRAM_HOME_CHANNEL=123456789
TELEGRAM_HOME_CHANNEL_NAME="Hermes Notes"
SLACK_HOME_CHANNEL=C01ABC2DEF3
SLACK_HOME_CHANNEL_NAME="#hermes-alerts"
```

### 投递路由的真实语义

当 Cron 任务或主动消息需要投递时， `DeliveryTarget.parse()` （ `gateway/delivery.py`  第 46 行）按以下优先级解析目标：

| 投递目标格式 | 含义 |
| --- | --- |
|  `"origin"`  | 回到创建任务时的原始聊天；原始目标缺失时，才会尝试回退到对应平台的 home channel |
|  `"telegram"`  | 发到 Telegram 的 home channel |
|  `"telegram:123456"`  | 发到指定 Telegram 聊天 |
|  `"telegram:-100123:17585"`  | 发到指定 Telegram 群组 topic / thread |
|  `"local"`  | 只保存到本地（默认  `~/.hermes/cron/output/`  ） |

这里有两个细节：

- 只有  `origin`  自带“回退到 home channel”的语义 。如果你写的是  `deliver: "telegram"`  ，但 Telegram 没配 home channel，它会直接解析失败，不会再自动变成  `local`  。
- 输出之所以通常不会丢，不是路由器总会回退到本地 ，而是调度器会先把结果  `save_job_output()`  落盘，再尝试投递。

### 跨平台投递

投递目标支持逗号分隔。一个 Cron 任务可以同时投递到两个平台：

```
deliver: "telegram,slack"
```

这会分别发到 Telegram 和 Slack 的 home channel。也可以精确指定：

```
deliver: "telegram:123456789,slack:C01ABC2DEF3"
```

Agent 在系统提示词里能看到所有可用的投递选项（第 13 讲的 Session Context 注入），所以当用户说"把结果发到我的 Telegram 和 Slack"时，Agent 可以正确填写  `deliver`  参数。

## Cron 调度：跨平台定时任务

Hermes 的 Cron 系统内置在 Gateway 进程里——不需要额外的 crontab 或系统服务。Gateway 启动时会 spawn 一个 daemon 线程（ `_start_cron_ticker` ），每 60 秒调用一次  `tick()`  检查到期任务。

### 支持的调度格式

 `parse_schedule()` （ `cron/jobs.py`  第 117 行）支持四种格式：

| 格式 | 示例 | 效果 |
| --- | --- | --- |
| 时长（一次性） |  `"30m"`  、  `"2h"`  、  `"1d"`  | 从现在起 N 时间后执行一次 |
| 间隔（循环） |  `"every 30m"`  、  `"every 2h"`  | 每隔 N 时间执行一次 |
| Cron 表达式 |  `"0 9 * * *"`  | 标准 5 字段 cron 语法 |
| ISO 时间戳 |  `"2026-05-01T09:00"`  | 在精确时间点执行一次 |

### 实战：配置一个双平台日报

在 Telegram 上告诉 Agent：

```
帮我创建一个每天早上 9 点执行的定时任务：
搜索 AI 领域最新的 3 条新闻，写一段简短的中文摘要。
结果同时发到 Telegram 和 Slack。
```

Agent 会调用  `cronjob`  工具创建任务，等效于：

```
{
    "name": "AI 日报",
    "prompt": "搜索 AI 领域最新的 3 条新闻，写一段简短的中文摘要。",
    "schedule": {"kind": "cron", "expr": "0 9 * * *", "display": "0 9 * * *"},
    "deliver": "telegram,slack",
    "enabled": true
}
```

任务默认存储在  `~/.hermes/cron/jobs.json` ；如果启用了 profile，就会落到当前  `HERMES_HOME`  下对应的  `cron/jobs.json` 。

### tick() 怎么决定运行哪些任务

 `tick()` （ `cron/scheduler.py` ）每 60 秒执行一次，核心逻辑：

- 获取文件锁（默认  `~/.hermes/cron/.tick.lock`  ）——防止并发执行
-  `get_due_jobs()`  返回  `next_run_at <= now`  的任务
- 循环任务 ：先推进  `next_run_at`  到下一次触发时间，再执行——这保证了即使执行过程中进程崩溃，任务不会重复触发
- 执行任务：创建一个临时的  `AIAgent`  实例，带独立工具集（禁用  `cronjob`  、  `messaging`  、  `clarify`  工具，防止递归创建任务）
- 投递结果到目标平台

一个实用的设计：**过期任务的快速追赶**。如果 Gateway 关机了一天后重启，不会把昨天没跑的 24 个"每小时"任务全补回来。 `get_due_jobs()`  会检查"过期窗口"——日级任务宽容 2 小时，小时级宽容 30 分钟，更频繁的宽容 5 分钟。超过窗口的直接跳到下一个未来时间点。

### 管理 Cron 任务

在 Telegram 或 Slack 上：

```
/cron                    # 列出所有任务
/cron pause <job_id>     # 按任务 ID 暂停
/cron resume <job_id>    # 按任务 ID 恢复
```

这里用的是 **job id**，不是展示名。因为运行时真正管理的是  `jobs.json`  里的任务实体，而不是“AI 日报”这种给人看的标题。

任务的完整输出默认会保存在  `~/.hermes/cron/output/{job_id}/{timestamp}.md` ——即使投递失败也不会丢。

## 流式输出（可选增强）

默认情况下，Agent 处理完后一次性发送结果。开启流式输出后，用户可以看到文字逐步生成——体验提升明显，尤其是长回复。

 `StreamingConfig` （ `gateway/config.py`  第 191 行）控制流式行为：

```
streaming:
  enabled: true
  transport: "edit"          # 通过反复编辑同一条消息实现
  edit_interval: 1.0         # Telegram 限速约 1 次/秒
  buffer_threshold: 40       # 累积 40 字符后才编辑（减少 API 调用）
  cursor: " ▉"              # 生成中显示的光标
```

**原理**：Gateway 先发一条消息，然后在 Agent 生成过程中不断调用  `edit_message()`  更新内容。用户看到的效果就像 ChatGPT 网页版一样，文字在"跳出来"。

Telegram 的  `edit_message()` （ `telegram.py`  第 1079 行）有几个细节处理：

- 相同内容不会重复编辑（Telegram API 会报 "message is not modified"，适配器静默处理）
- 被 Telegram 限速时（flood control），等待时间 ≤ 5 秒就等，> 5 秒就放弃本次编辑
- 消息超长时自动截断到 4096 - 20 字符并加  `…`

Slack 的  `edit_message()` （ `slack.py`  第 314 行）用  `chat_update`  API，因为 Slack 的限速比 Telegram 宽松很多（39,000 字符上限，编辑频率更高），体验更流畅。

## Session 策略：什么时候重置上下文

长驻运行的 Gateway 需要考虑一个 CLI 不需要考虑的问题：**什么时候开始新对话？**

 `SessionResetPolicy` （ `gateway/config.py`  第 101 行）定义了自动重置策略：

```
@dataclass
class SessionResetPolicy:
    mode: str = "both"          # "daily" / "idle" / "both" / "none"
    at_hour: int = 4            # 每日重置的小时（0-23，本地时间）
    idle_minutes: int = 1440    # 空闲 N 分钟后重置（默认 24 小时）
    notify: bool = True         # 重置时通知用户
```

-  `daily`  ：每天凌晨 4 点重置。适合"日报"类场景——每天从白纸开始。
-  `idle`  ：24 小时没消息就重置。适合偶尔使用的场景。
-  `both`  （默认）：两个条件哪个先触发就重置。
-  `none`  ：永不自动重置。上下文只靠压缩管理，适合长期研究类任务。

策略可以按平台和聊天类型覆盖：

```
session_reset:
  mode: "both"
  at_hour: 4
  idle_minutes: 1440

  by_type:
    dm:
      idle_minutes: 2880       # 私聊宽松些，48 小时
    group:
      idle_minutes: 720        # 群组紧凑些，12 小时

  by_platform:
    slack:
      idle_minutes: 480        # Slack 工作场景节奏快，8 小时
```

优先级：平台覆盖 > 类型覆盖 > 默认策略。

## DM 配对：不在允许名单里也能用

如果你不想维护一个静态的用户 ID 列表，可以用 DM 配对模式。

 `unauthorized_dm_behavior` （ `gateway/config.py`  第 256 行）默认值是  `"pair"` ——不在允许名单里的用户给 Bot 发私聊时，Bot 会回复一条配对提示（通常包含一个确认按钮或指令）。你在另一个已授权的渠道确认后，该用户就永久加入允许名单。

如果改成  `"ignore"` ，未授权用户的消息会被静默丢弃。

## Telegram 网络穿越：Fallback IP

在某些网络环境下， `api.telegram.org`  不可达。Hermes 内置了 DNS fallback 机制。

 `TelegramFallbackTransport` （ `gateway/platforms/telegram_network.py`  第 51 行）的工作方式：

- 正常连接  `api.telegram.org`
- 连接失败 → 通过 Google DoH 和 Cloudflare DoH 查询 Telegram API 的真实 IP
- 排除本地 DNS 返回的 IP（可能被污染）
- 逐个尝试替代 IP，SNI 仍然设为  `api.telegram.org`  （TLS 校验通过）
- 成功的 IP 变为"粘性"——后续请求直接用这个 IP

配置方式：

```
# 手动指定 fallback IP
TELEGRAM_FALLBACK_IPS=149.154.167.220,149.154.167.221

# 或完全禁用（如果你确定网络没问题）
HERMES_TELEGRAM_DISABLE_FALLBACK_IPS=true
```

## 完整部署清单

把上面的步骤总结成一张检查清单：

### Telegram 侧

- [ ] BotFather 创建 Bot，拿到
- [ ] 关闭 Bot 的 Group Privacy
- [ ] 获取你的用户 ID，设置
- [ ] （可选）配置
- [ ] （可选）配置

### Slack 侧

- [ ] 创建 Slack App
- [ ] 添加 11 个 Bot Token Scopes
- [ ] 启用 Socket Mode，拿到
- [ ] 订阅 4 个 Bot Events
- [ ] 启用 Messages Tab
- [ ] 安装到工作区，拿到
- [ ] 获取 Member ID，设置
- [ ] （可选）配置

### Hermes 侧

- [ ] Token 和允许名单写入默认的
- [ ] （可选）
- [ ]
- [ ] 分别在 Telegram 和 Slack 上发消息验证
- [ ] 发一段语音消息验证转写
- [ ] 发一张图片验证视觉理解
- [ ] 创建一个 Cron 任务验证跨平台投递

## 常见问题排查

**Telegram Bot 在群组里不回复** → 最常见原因：没关 Group Privacy。去 BotFather → Bot Settings → Group Privacy → Turn off。

**Slack Bot 收不到私聊消息** → 检查是否启用了 Messages Tab（App Home → Allow users to send messages）。

**语音转写不工作** → 检查  `stt.enabled`  是否为  `true` 。如果用  `local`  后端，首次使用需要下载模型，看日志是否有下载进度。

**Cron 任务不触发** → 确认 Gateway 进程在运行。Cron ticker 是 Gateway 内的后台线程——Gateway 停了，Cron 也停了。检查默认  `~/.hermes/cron/jobs.json` （profile 下是当前  `HERMES_HOME`  里的对应文件）里的  `next_run_at`  是否合理。

**消息格式混乱** → 通常是 MarkdownV2 / mrkdwn 转换的边界情况。检查 Agent 输出是否包含未转义的特殊字符。可以临时关闭流式输出（ `streaming.enabled: false` ）排除流式编辑的影响。

## 小结

这一讲我们从零完成了 Telegram + Slack 双渠道 Agent 的部署。回顾关键步骤：

**配置层面**：Telegram 需要 1 个 Token + 关闭隐私模式；Slack 需要 2 个 Token + 11 个 Scope + 4 个事件订阅 + Socket Mode。配置可以全走环境变量，也可以用  `config.yaml`  做精细控制。

**消息格式**：Telegram 的 MarkdownV2 和 Slack 的 mrkdwn 各有各的转义规则，Gateway 的  `format_message()`  在每个适配器里做平台特异的转换。长消息自动分片，代码块感知。

**多媒体**：语音消息自动转写（5 种后端可选），图片自动走视觉理解，相册连发自动合并。

**投递与调度**：Home channel 提供默认投递目的地，Cron 任务支持 4 种调度格式，跨平台投递用逗号分隔目标。过期任务智能追赶而不是盲目补回。

**运维**：Session 自动重置策略防止上下文无限膨胀，DM 配对免去静态允许名单的维护成本，Telegram 的 DNS fallback 处理网络可达性问题。

下一讲，我们看另一种接入方式—— **ACP 适配器**，让 Hermes Agent 直接进入你的 VS Code 和 JetBrains IDE。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039818&idx=1&sn=69bd4d268c0a31866e6132f73dcda95a&chksm=81201cdfb65795c98c025002c43c720c3c03d754b970f0f1df1bf4522f1cac179a4af1a58789
