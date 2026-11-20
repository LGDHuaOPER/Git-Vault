---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651038464&idx=1&sn=2363cecc51607c5acfdc68470ed5a84e&chksm=81201795b6579e8341b0681d7483501f17c3752de443234ab92be0771224b01c2a11cead8315"
title: "深入解析 Suna AI Agent 的沙箱系统：从架构设计到代码实现"
account: "ArchSynapse AI"
published_at: "2026-02-17 20:00:00"
saved_at: "2026-11-15 11:38:48"
sync_id: "art_fbec37b31b634edcbf37376123766b74"
parse_status: "ok"
---

# 深入解析 Suna AI Agent 的沙箱系统：从架构设计到代码实现

![图片 1](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_1.gif)

![图片 2](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_2.gif)

![图片 3](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_3.svg)

![图片 4](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_4.gif)

![图片 5](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_5.svg)

![图片 6](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_6.svg)

![图片 7](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_7.svg)

![图片 8](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_8.gif)

![图片 9](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_9.svg)

![图片 10](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_10.svg)

![图片 11](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_11.svg)

![图片 12](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_12.svg)

![图片 13](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_13.gif)

![图片 14](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_14.svg)

![图片 15](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_15.svg)

![图片 16](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_16.svg)

![图片 17](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_17.svg)

![图片 18](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_18.svg)

![图片 19](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_19.svg)

![图片 20](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_20.svg)

![图片 21](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_21.gif)

![图片 22](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_22.svg)

![图片 23](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_23.svg)

![图片 24](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_24.svg)

![图片 25](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_25.svg)

![图片 26](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_26.svg)

![图片 27](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_27.svg)

![图片 28](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_28.gif)

![图片 29](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_29.svg)

![图片 30](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_30.svg)

![图片 31](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_31.gif)

![图片 32](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_32.svg)

![图片 33](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_33.gif)

![图片 34](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_34.svg)

![图片 35](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_35.svg)

![图片 36](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_36.svg)

![图片 37](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_37.gif)

![图片 38](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_38.svg)

![图片 39](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_39.gif)

![图片 40](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_40.svg)

![图片 41](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_41.svg)

![图片 42](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_42.gif)

![图片 43](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_43.svg)

![图片 44](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_44.gif)

![图片 45](附件资源/深入解析%20Suna%20AI%20Agent%20的沙箱系统：从架构设计到代码实现/img_45.gif)

# 秋风杂秋雨，夜凉添几许

> Suna 是一个开源的通用 AI Agent，能够帮助用户完成各种实际任务。本文将深入剖析 Suna 沙箱系统的核心实现——这是 Suna 实现"能做事"而非"只能说"的关键基础设施。

## 一、为什么 AI Agent 需要沙箱？

在讨论技术实现之前，我们先理解一个关键问题：**为什么 AI Agent 需要沙箱系统？**

传统的 LLM 应用（如 ChatGPT）主要通过文本对话与用户交互，但一个真正有用的 AI Agent 需要能够：

- 执行代码 ：运行 Python、Node.js 脚本，安装依赖包
- 操作文件 ：创建、编辑、删除文件，管理项目目录
- 浏览网页 ：打开浏览器，与网页交互，提取内容
- 运行服务 ：启动 Web 服务器，预览生成的网站

这些操作如果直接在宿主机上执行，存在严重的安全隐患。沙箱（Sandbox）提供了一个**隔离的执行环境**，让 Agent 能在其中自由操作，而不会影响到用户的真实系统。

Suna 的沙箱系统就是为了解决这个问题而设计的。**每个用户项目都拥有独立的沙箱容器**，内含完整的 Linux 环境、Chrome 浏览器、VNC 远程桌面和各种开发工具。

## 二、整体架构概览

Suna 的沙箱系统可以分为以下几个核心层次：

```
┌──────────────────────────────────────────────────────────┐
│                      前端展示层                            │
│  SandboxStatusIndicator / SandboxInfoCard / FileViewer   │
├──────────────────────────────────────────────────────────┤
│                    Sandbox REST API                      │
│    文件操作 / 状态查询 / 终端执行 / SSH 接入                  │
├──────────────────────────────────────────────────────────┤
│                   SandboxResolver 解析器                  │
│    缓存查询 → 数据库查询 → 沙箱池认领 → 新建沙箱               │
├──────────────────────────────────────────────────────────┤
│                SandboxToolsBase 工具基类                  │
│  Shell / Files / Browser / Vision / Git / Spreadsheet... │
├──────────────────────────────────────────────────────────┤
│              Sandbox Pool 沙箱池预热服务                  │
│    创建预热 / 保活 Keepalive / 过期清理 / 认领分配        │
├──────────────────────────────────────────────────────────┤
│               Daytona SDK 容器管理层                      │
│    create / start / stop / archive / delete              │
├──────────────────────────────────────────────────────────┤
│                  Docker 容器运行时                         │
│    Xvfb + VNC + noVNC + Chrome + Supervisor + HTTP       │
└──────────────────────────────────────────────────────────┘
```

下面我们从底向上，逐层深入分析。

## 三、Docker 容器：沙箱的"地基"

### 3.1 容器镜像构建

Suna 使用了一个**功能极其丰富的 Docker 镜像**作为沙箱运行时。这个镜像基于  `python:3.11-slim-bookworm`  构建，内置了 AI Agent 执行任务所需的几乎所有工具。

来看看 Dockerfile 中安装了哪些核心组件：

```
FROM python:3.11-slim-bookworm

# 1. 图形显示系统 —— 让"无头"容器拥有虚拟屏幕
RUN apt-get install -y xvfb x11vnc tigervnc-tools

# 2. Chrome 浏览器 及 Playwright —— Agent 的"眼睛"
ENV PLAYWRIGHT_BROWSERS_PATH=/ms-playwright
RUN npx playwright install-deps
RUN npx playwright install chromium

# 3. noVNC —— 将 VNC 桌面暴露为 Web 页面
RUN git clone https://github.com/novnc/noVNC.git /opt/novnc

# 4. Node.js 20 + pnpm —— 前端开发能力
RUN curl -fsSL https://deb.nodesource.com/setup\_20.x | bash -
RUN npm install -g npm@latest
RUN corepack enable && corepack prepare pnpm@9.1.0 --activate

# 5. 文档处理工具链
RUN apt-get install -y \
    poppler-utils wkhtmltopdf \  # PDF 处理
    tesseract-ocr \              # OCR 文字识别
    antiword unrtf catdoc \      # Office 文档解析
    jq csvkit xmlstarlet          # 结构化数据处理
```

**镜像内暴露的关键端口：**

| 端口 | 服务 | 用途 |
| --- | --- | --- |
| 6080 | noVNC | Web 版远程桌面，用户可在浏览器中观看 Agent 操作 |
| 5901 | VNC | VNC 协议端口 |
| 9222 | Chrome DevTools | Chrome 远程调试协议，用于 Playwright 控制 |
| 8004 | Browser API | 浏览器自动化 API 服务 |
| 8080 | HTTP Server | 静态文件服务器，自动暴露 /workspace 目录 |

### 3.2 Supervisord 进程管理

容器内的多个服务通过 **Supervisord** 统一管理。这是一个精心设计的进程编排：

```
[program:xvfb]
# 虚拟帧缓冲 —— 为无显示器的容器创建虚拟屏幕
command=Xvfb :99 -screen 0 %(ENV_RESOLUTION)s -ac
priority=100  # 最先启动

[program:x11vnc]
# VNC 服务器 —— 将虚拟屏幕通过 VNC 协议暴露
command=x11vnc -display :99 -forever -shared -rfbport 5901
priority=200
depends_on=xvfb  # 依赖虚拟屏幕

[program:novnc]
# noVNC 代理 —— 将 VNC 转换为 WebSocket，实现浏览器访问
command=novnc_proxy --vnc localhost:5901 --listen 0.0.0.0:6080
priority=300
depends_on=x11vnc

[program:http_server]
# HTTP 文件服务器 —— 自动暴露 /workspace 目录
command=python /app/server.py
priority=400

[program:browserApi]
# 浏览器自动化 API —— 提供 Playwright 操控接口
command=npm start
environment=DISPLAY=":99"
priority=500
depends_on=xvfb

[program:kb_file_watcher]
# 文件监控器 —— 监控知识库文件变化
command=/app/file_watcher.sh
priority=600
```

**启动顺序链**：Xvfb → VNC Setup → x11vnc → noVNC → HTTP Server → Browser API → File Watcher

这个设计保证了服务之间的依赖关系：虚拟屏幕必须先于 VNC 启动，VNC 必须先于 noVNC 启动，浏览器 API 必须在虚拟屏幕就绪后才能启动。

### 3.3 Docker Compose 配置

本地开发时可以通过 Docker Compose 启动沙箱：

```
services:
  kortix-suna:
    image:kortix/suna:0.1.3.30
    ports:
      -"6080:6080"   # noVNC
      -"5901:5901"   # VNC
      -"9222:9222"   # Chrome 调试
      -"8004:8004"   # Browser API
      -"8080:8080"   # HTTP 服务
    shm_size:'2gb'   # Chrome 需要较大的共享内存
    cap_add:
      -SYS_ADMIN     # Chrome 沙箱模式需要
    security_opt:
      -seccomp=unconfined
```

注意  `shm_size: '2gb'`  和  `SYS_ADMIN`  权限——这是运行 Chrome 浏览器所必需的配置。

## 四、Daytona SDK：容器的生命周期管理

### 4.1 Daytona 是什么？

Suna 使用 **Daytona** 作为其沙箱基础设施提供商。Daytona 是一个云端开发环境平台，提供了容器的创建、启动、停止、归档和删除等生命周期管理能力。

Suna 通过 Daytona SDK 与其 API 交互：

```
from daytona_sdk import AsyncDaytona, DaytonaConfig,
    CreateSandboxFromSnapshotParams, AsyncSandbox

# 初始化 Daytona 客户端
daytona_config = DaytonaConfig(
    api_key=config.DAYTONA_API_KEY,       # API 密钥
    api_url=config.DAYTONA_SERVER_URL,     # API 地址
    target=config.DAYTONA_TARGET,          # 部署区域
)
daytona = AsyncDaytona(daytona_config)
```

### 4.2 创建沙箱

创建沙箱是整个系统中最核心的操作之一，完整代码如下：

```
async def create_sandbox(password: str, project_id: str = None) -> AsyncSandbox:
    """创建一个新的沙箱环境，包含所有必需的服务。"""

    # 可选：为沙箱打上项目 ID 标签
    labels = {'id': project_id} if project_id elseNone

    params = CreateSandboxFromSnapshotParams(
        snapshot=Configuration.SANDBOX_SNAPSHOT_NAME,  # 快照镜像名
        public=True,                                    # 公开访问
        labels=labels,
        env_vars={
            "CHROME_PERSISTENT_SESSION": "true",
            "RESOLUTION": "1048x768x24",
            "VNC_PASSWORD": password,
            "ANONYMIZED_TELEMETRY": "false",
            "CHROME_DEBUGGING_PORT": "9222",
            "CHROME_DEBUGGING_HOST": "localhost",
        },
        auto_stop_interval=15,     # 15 分钟无活动自动停止
        auto_archive_interval=30,  # 30 分钟后自动归档
    )

    # 调用 Daytona API 创建沙箱
    sandbox = await daytona.create(params)

    # 在新沙箱中启动 Supervisord 进程管理器
    await start_supervisord_session(sandbox)

    return sandbox
```

**关键设计点**：

- 基于快照创建 ：使用预构建的镜像快照（  `kortix/suna:0.1.3.30`  ），避免每次都从 Dockerfile 构建，大幅提升创建速度
- 环境变量注入 ：通过环境变量配置 Chrome、VNC 密码和屏幕分辨率
- 自动生命周期管理 ：15 分钟无操作自动停止，30 分钟后归档，节省资源
- Supervisord 启动 ：创建完容器后，立即启动进程管理器来拉起内部所有服务

### 4.3 启动/恢复沙箱

沙箱可能处于停止或归档状态，需要时可以快速恢复：

```
async def get_or_start_sandbox(sandbox_id: str) -> AsyncSandbox:
    """获取沙箱，如果已停止则自动启动。"""

    sandbox = await daytona.get(sandbox_id)

    # 检查是否需要启动
    if sandbox.state in [SandboxState.ARCHIVED, SandboxState.STOPPED,
                          SandboxState.ARCHIVING]:
        await daytona.start(sandbox)

        # 等待沙箱达到 STARTED 状态（最多 30 秒）
        for _ in range(30):
            await asyncio.sleep(1)
            sandbox = await daytona.get(sandbox_id)
            if sandbox.state == SandboxState.STARTED:
                break

        # 重启 Supervisord 进程管理器
        await start_supervisord_session(sandbox)

    return sandbox
```

这个"获取或启动"模式意味着：

- 如果沙箱正在运行 → 直接返回
- 如果沙箱已停止/归档 → 自动唤醒，等待就绪后返回

### 4.4 Supervisord 启动

```
async def start_supervisord_session(sandbox: AsyncSandbox):
    """在沙箱中启动 Supervisord 进程管理器。"""
    session_id = "supervisord-session"
    try:
        await sandbox.process.create_session(session_id)
        await sandbox.process.execute_session_command(session_id,
            SessionExecuteRequest(
                command="exec /usr/bin/supervisord -n -c "
                        "/etc/supervisor/conf.d/supervisord.conf",
                var_async=True# 异步执行，不等待完成
            ))
    except Exception as e:
        # 如果 Supervisord 已在运行，忽略错误
        logger.warning(f"Could not start supervisord: {str(e)}")
```

## 五、SandboxResolver：智能沙箱解析器

### 5.1 设计思想

SandboxResolver 是沙箱系统的"大脑"，负责为每个项目找到或创建合适的沙箱。它采用了**多级解析策略**，类似于 CPU 的缓存层级设计：

```
L1 缓存命中 → 运行时内存缓存查找（毫秒级）
    ↓ 未命中
L2 数据库查找 → 查询 resources 表（百毫秒级）
    ↓ 未命中
L3 沙箱池认领 → 从预热池中获取（秒级）
    ↓ 池空
L4 新建沙箱 → 调用 Daytona API 创建（十秒级）
```

### 5.2 核心数据结构

```
@dataclass
class SandboxInfo:
    """沙箱信息的完整描述"""
    sandbox_id: str                       # Daytona 沙箱 ID
    sandbox: AsyncSandbox                 # Daytona SDK 沙箱对象
    password: str                         # VNC 密码
    sandbox_url: Optional[str] = None     # 沙箱预览 URL
    vnc_preview: Optional[str] = None     # VNC 预览 URL
    token: Optional[str] = None           # 访问令牌
```

### 5.3 单例模式与项目级锁

```
class SandboxResolver:
    _instance: Optional['SandboxResolver'] = None

    def __init__(self):
        # 每个项目拥有独立的锁，防止并发解析同一项目时创建多个沙箱
        self._resolution_locks: Dict[str, asyncio.Lock] = {}
        self._locks_lock = asyncio.Lock()  # 保护锁字典本身

    @classmethod
    def get_instance(cls) -> 'SandboxResolver':
        """全局单例"""
        if cls._instance isNone:
            cls._instance = cls()
        return cls._instance

    asyncdef _get_project_lock(self, project_id: str) -> asyncio.Lock:
        """获取项目级别的锁"""
        asyncwith self._locks_lock:
            if project_id notin self._resolution_locks:
                self._resolution_locks[project_id] = asyncio.Lock()
            return self._resolution_locks[project_id]
```

**为什么需要项目级锁？** 假设用户快速连续发送两条消息，会触发两次沙箱解析。如果没有锁，可能会为同一个项目创建两个沙箱，造成资源浪费。项目级锁确保同一时刻只有一个协程在为某个项目解析沙箱。

### 5.4 多级解析流程

```
async def _resolve_internal(self, project_id, account_id, db_client,
                             require_started):
    start_time = time.time()

    # ===== L1：缓存查询 =====
    cached = await get_cached_project_metadata(project_id)
    sandbox_data = cached.get('sandbox', {}) if cached else {}
    sandbox_id = sandbox_data.get('sandbox_id') or sandbox_data.get('id')

    if sandbox_id:
        try:
            sandbox = await get_or_start_sandbox(sandbox_id)
            elapsed = (time.time() - start_time) * 1000
            logger.debug(f"Cache hit: {sandbox_id} in {elapsed:.0f}ms")
            return SandboxInfo(
                sandbox_id=sandbox_id,
                sandbox=sandbox,
                password=sandbox_data.get('pass', ''),
                sandbox_url=sandbox_data.get('sandbox_url'),
                vnc_preview=sandbox_data.get('vnc_preview'),
            )
        except Exception:
            logger.warning(f"Cached sandbox {sandbox_id} failed")

    # ===== L2：数据库查询 =====
    if db_client:
        sandbox_info = await self._resolve_from_db(
            project_id, account_id, db_client
        )
        if sandbox_info:
            return sandbox_info

    # ===== L3 + L4：沙箱池认领或新建 =====
    sandbox_info = await self._claim_or_create(
        project_id, account_id, db_client
    )
    return sandbox_info
```

### 5.5 数据库解析

```
async def _resolve_from_db(self, project_id, account_id, db_client):
    """从数据库中查找项目关联的沙箱"""
    from core.resources import ResourceService, ResourceStatus

    # 查询 projects 表获取 sandbox_resource_id
    result = await db_client.table('projects').select(
        'sandbox_resource_id'
    ).eq('project_id', project_id).execute()

    ifnot result.data ornot result.data[0].get('sandbox_resource_id'):
        returnNone

    # 通过 resource_id 查找 resources 表
    resource_id = result.data[0]['sandbox_resource_id']
    resource_service = ResourceService(db_client)
    resource = await resource_service.get_resource_by_id(resource_id)

    # 只返回 active 状态的资源
    ifnot resource or resource.get('status') != ResourceStatus.ACTIVE.value:
        returnNone

    sandbox_id = resource.get('external_id')
    config = resource.get('config', {})

    # 获取或启动沙箱
    sandbox = await get_or_start_sandbox(sandbox_id)

    # 更新缓存，下次直接从缓存命中
    await self._update_cache(project_id, sandbox_id, config)

    return SandboxInfo(sandbox_id=sandbox_id, sandbox=sandbox, ...)
```

### 5.6 认领或创建

```
async def _claim_or_create(self, project_id, account_id, db_client):
    """尝试从沙箱池认领，失败则创建新沙箱"""
    from core.sandbox.pool_config import get_pool_config
    from core.sandbox.pool_service import claim_sandbox_from_pool

    pool_config = get_pool_config()

    # 如果沙箱池已启用，先尝试认领
    if pool_config.enabled:
        try:
            claimed = await claim_sandbox_from_pool(account_id, project_id)
            if claimed:
                sandbox_id, config = claimed
                sandbox = await get_or_start_sandbox(sandbox_id)
                await self._update_cache(project_id, sandbox_id, config)
                return SandboxInfo(...)
        except Exception as e:
            logger.warning(f"Pool claim failed: {e}")

    # 沙箱池为空或未启用，创建新沙箱
    returnawait self._create_new(project_id, account_id, db_client)
```

### 5.7 创建新沙箱并持久化

```
async def _create_new(self, project_id, account_id, db_client):
    """创建全新沙箱并保存到数据库"""
    password = str(uuid.uuid4())  # 生成随机 VNC 密码
    sandbox = await create_sandbox(password, project_id)
    sandbox_id = sandbox.id

    await asyncio.sleep(2)  # 等待服务初始化

    # 获取预览链接
    vnc_url, website_url, token = await self._get_preview_links(sandbox)

    config = {
        'pass': password,
        'vnc_preview': vnc_url,
        'sandbox_url': website_url,
        'token': token
    }

    # 持久化到数据库
    if db_client:
        resource_service = ResourceService(db_client)
        # 创建 resource 记录
        resource = await resource_service.create_resource(
            account_id=account_id,
            resource_type=ResourceType.SANDBOX,
            external_id=sandbox_id,
            config=config,
            status=ResourceStatus.ACTIVE
        )
        # 将 resource 关联到项目
        await resource_service.link_resource_to_project(
            project_id, resource['id']
        )

    # 更新缓存
    await self._update_cache(project_id, sandbox_id, config)

    return SandboxInfo(
        sandbox_id=sandbox_id, sandbox=sandbox,
        password=password, sandbox_url=website_url,
        vnc_preview=vnc_url, token=token
    )
```

## 六、沙箱池（Sandbox Pool）：冷启动优化

### 6.1 为什么需要沙箱池？

创建一个新沙箱通常需要 **10-30 秒**（包括容器拉起、服务启动、健康检查等）。对于用户来说，这意味着首次对话时可能需要等待很长时间。

**沙箱池的核心思想**：提前创建好一批"空白沙箱"放在池中，当用户需要时直接"认领"一个，将冷启动时间从十几秒降低到**毫秒级**。

### 6.2 环境差异化配置

不同环境的池大小配置差异很大：

```
_DEFAULTS = {
    EnvMode.LOCAL: {
        "min_size": 5,        # 本地开发只需少量
        "max_size": 20,
        "check_interval": 30,  # 30 秒检查一次
        "parallel_create_limit": 3,
    },
    EnvMode.STAGING: {
        "min_size": 50,
        "max_size": 100,
        "check_interval": 20,
        "parallel_create_limit": 5,
    },
    EnvMode.PRODUCTION: {
        "min_size": 100,       # 生产环境保持 100 个预热沙箱
        "max_size": 300,       # 最多 300 个
        "check_interval": 15,  # 15 秒检查一次
        "parallel_create_limit": 10,  # 并行创建 10 个
    },
}
```

### 6.3 池维护循环

```
class SandboxPoolService:
    KEEPALIVE_INTERVAL_SECONDS = 600# 10 分钟
    KEEPALIVE_COMMAND = "echo keepalive"

    asyncdef _maintenance_loop(self):
        """后台维护循环"""
        while self._running:
            try:
                await self._run_maintenance_cycle()
            except Exception as e:
                logger.error(f"Maintenance cycle error: {e}")
            await asyncio.sleep(self.config.check_interval)

    asyncdef _run_maintenance_cycle(self):
        """每个维护周期执行三项任务（并行）"""
        tasks = [
            self.ensure_pool_size(),          # 补充池容量
            self.keepalive_pooled_sandboxes(), # 保活心跳
            self.cleanup_stale_sandboxes(),    # 清理过期沙箱
        ]
        await asyncio.gather(*tasks, return_exceptions=True)
```

池维护服务在后台持续运行，每隔固定时间（15-30 秒）执行一次维护循环，并行处理三项任务。

### 6.4 池容量补充

```
async def ensure_pool_size(self) -> int:
    """确保池中有足够的预热沙箱"""
    current_size = await self.get_pool_size()

    # 如果当前数量高于补充阈值，无需操作
    if current_size >= self.config.replenish_below:
        return0

    # 计算需要创建的数量
    target = self.config.min_size
    to_create = min(
        target - current_size,                   # 差额
        self.config.max_size - current_size,     # 不超过上限
        self.config.parallel_create_limit        # 不超过并行限制
    )

    # 并行批量创建
    tasks = [self.create_pooled_sandbox() for _ in range(to_create)]
    results = await asyncio.gather(*tasks, return_exceptions=True)

    created = sum(1for r in results
                  if r isnotNoneandnot isinstance(r, Exception))
    return created
```

### 6.5 保活机制

Daytona 沙箱默认 15 分钟无活动自动停止。池中的沙箱需要保持活跃状态，才能在被认领时立即可用：

```
async def _ping_sandbox(self, sandbox_id: str) -> bool:
    """发送保活心跳"""
    sandbox = await daytona.get(sandbox_id)

    if sandbox.state != SandboxState.STARTED:
        returnFalse

    # 创建临时会话，执行心跳命令
    session_id = f"keepalive_{uuid.uuid4().hex[:8]}"
    await sandbox.process.create_session(session_id)
    await sandbox.process.execute_session_command(
        session_id,
        SessionExecuteRequest(command="echo keepalive", var_async=False)
    )
    returnTrue
```

### 6.6 认领机制（关键 SQL）

认领沙箱的 SQL 使用了  `FOR UPDATE SKIP LOCKED` ，这是一个非常精巧的并发控制技巧：

```
WITH claimed AS (
    SELECTid, external_id, config
    FROM resources
    WHEREtype = 'sandbox'ANDstatus = 'pooled'
    ORDERBY pooled_at ASC    -- 先入先出
    LIMIT1
    FORUPDATESKIPLOCKED    -- 跳过已被其他事务锁定的行
)
UPDATE resources r
SET account_id = :account_id,
    status = 'active',
    updated_at = :now,
    pooled_at = NULL
FROM claimed c
WHERE r.id = c.id
RETURNING r.id, r.external_id, r.config
```

 `FOR UPDATE SKIP LOCKED`  **的作用**：当多个用户同时请求沙箱时，每个事务会锁定一行，其他事务会自动跳过已被锁定的行，选择下一个可用的沙箱。这避免了传统悲观锁的等待问题，实现了**无锁竞争的高并发认领**。

认领成功后，还需要将沙箱关联到用户的项目：

```
UPDATE projects
SET sandbox_resource_id = :resource_id
WHERE project_id = :project_id
```

## 七、SandboxToolsBase：工具与沙箱的桥梁

### 7.1 设计思想

Suna 的所有沙箱工具（Shell、文件操作、浏览器、图像处理等）都继承自  `SandboxToolsBase` 。这个基类提供了统一的沙箱生命周期管理，让每个工具只需关注自己的业务逻辑。

```
class SandboxToolsBase(Tool):
    def __init__(self, project_id: str, thread_manager=None):
        super().__init__()
        self.project_id = project_id
        self.thread_manager = thread_manager
        self.workspace_path = "/workspace"        # 统一工作目录
        self._sandbox_info: Optional[SandboxInfo] = None

    asyncdef _ensure_sandbox(self) -> AsyncSandbox:
        """懒初始化：首次调用时才解析沙箱"""
        if self._sandbox_info isNone:
            client = await self.thread_manager.db.client

            # 查询项目信息
            project = await client.table('projects').select(
                'project_id, account_id'
            ).eq('project_id', self.project_id).execute()

            account_id = project.data[0].get('account_id')

            # 通过 Resolver 获取或创建沙箱
            sandbox_info = await resolve_sandbox(
                project_id=self.project_id,
                account_id=str(account_id),
                db_client=client,
                require_started=True
            )

            self._sandbox_info = sandbox_info

        return self._sandbox_info.sandbox

    @property
    def sandbox(self) -> AsyncSandbox:
        """获取沙箱对象（必须先调用 _ensure_sandbox）"""
        if self._sandbox_info isNone:
            raise RuntimeError("Sandbox not initialized")
        return self._sandbox_info.sandbox
```

### 7.2 工具继承体系

```
SandboxToolsBase (tool_base.py)
├── SandboxShellTool        # Shell 命令执行
├── SandboxFilesTool        # 文件 CRUD 操作
├── SandboxFileReaderTool   # 文件读取
├── BrowserTool             # 浏览器自动化
├── SandboxExposeTool       # 端口暴露
├── SandboxVisionTool       # 截图/视觉
├── SandboxImageEditTool    # 图片编辑
├── SandboxKBTool           # 知识库管理
├── SandboxPresentationTool # 幻灯片制作
├── SandboxCanvasTool       # 画布操作
├── SandboxSpreadsheetTool  # 电子表格
├── SandboxUploadFileTool   # 文件上传
└── SandboxGitSyncTool      # Git 同步
```

## 八、Shell 工具：Agent 的"双手"

### 8.1 PTY 实时流式执行

Shell 工具是 Agent 最常用的工具之一。它使用 **PTY（伪终端）** 实现实时命令执行和输出流式传输：

```
class SandboxShellTool(SandboxToolsBase):

    asyncdef execute_command(self, command: str, folder: str = None,
                               timeout: int = 300) -> ToolResult:
        await self._ensure_sandbox()

        cwd = self.workspace_path
        if folder:
            cwd = f"{self.workspace_path}/{folder}"

        output_buffer = [ ]

        # PTY 数据回调 —— 实时流式传输输出到前端
        asyncdef on_pty_data(data: bytes):
            text = data.decode("utf-8", errors="replace")
            output_buffer.append(text)
            # 实时推送给前端
            await stream_tool_output(
                tool_call_id=tool_call_id,
                output_chunk=text,
                is_final=False,
                tool_name="execute_command"
            )

        # 创建 PTY 会话
        pty_handle = await self.sandbox.process.create_pty_session(
            id=pty_session_id,
            on_data=on_pty_data,
            pty_size=PtySize(cols=120, rows=40)
        )

        # 切换到工作目录
        await pty_handle.send_input(f"cd {cwd}\n")

        # 使用标记检测命令完成
        marker = f"__CMD_DONE_{str(uuid4())[:8]}__"
        full_command = f"{command}; echo '{marker}' $?\n"
        await pty_handle.send_input(full_command)

        # 等待完成标记出现（需要出现 2 次：回显 + 实际输出）
        while (time.time() - start_time) < timeout:
            await asyncio.sleep(0.1)
            current_output = "".join(output_buffer)
            if current_output.count(marker) >= 2:
                # 从标记行提取退出码
                break
```

**关键设计点**：

- PTY 而非普通进程 ：PTY 提供了完整的终端模拟，支持交互式命令、颜色输出、进度条等
- 实时流式传输 ：通过  `on_pty_data`  回调，命令输出实时推送给前端，用户可以看到命令执行过程
- 双重标记检测 ：命令回显会产生第一次标记出现，命令执行完成后 echo 产生第二次。等待两次出现确保命令真正执行完毕
- 降级机制 ：如果 PTY 失败，自动降级为普通会话执行

## 九、数据库模型：沙箱的持久化

### 9.1 resources 表

所有沙箱的元信息都存储在  `resources`  表中：

```
CREATE TABLE resources (
    idUUID PRIMARY KEYDEFAULT gen_random_uuid(),
    account_id UUIDREFERENCES basejump.accounts(id),
    typeTEXTNOTNULL,           -- 'sandbox'
    external_id TEXT,             -- Daytona sandbox_id
    statusTEXTNOTNULLDEFAULT'active',  -- active/pooled/stopped/deleted
    config JSONB DEFAULT'{}',    -- {pass, vnc_preview, sandbox_url, token}
    created_at TIMESTAMPTZ DEFAULTNOW(),
    updated_at TIMESTAMPTZ DEFAULTNOW(),
    last_used_at TIMESTAMPTZ,
    pooled_at TIMESTAMPTZ         -- 入池时间
);
```

### 9.2 项目-沙箱关联

通过  `projects`  表的  `sandbox_resource_id`  外键关联：

```
projects.sandbox_resource_id  ──FK──►  resources.id
    ▲                                       │
    │                                       │ external_id
threads.project_id ──FK──► projects        │
                                      Daytona Sandbox
```

### 9.3 懒迁移机制

系统还实现了从旧版 JSONB 格式到新版 resources 表的**懒迁移**：

```
async def migrate_project_sandbox_if_needed(self, project_id: str):
    """访问时自动迁移：从 projects.sandbox JSONB → resources 表"""

    # 已迁移？跳过
    if project_data.get('sandbox_resource_id'):
        returnNone

    # 读取旧格式数据
    sandbox_jsonb = project_data.get('sandbox')
    ifnot sandbox_jsonb:
        returnNone

    # 创建新的 resource 记录
    resource = await self.create_resource(
        account_id=account_id,
        resource_type=ResourceType.SANDBOX,
        external_id=sandbox_jsonb.get('id'),
        config={
            'pass': sandbox_jsonb.get('pass'),
            'vnc_preview': sandbox_jsonb.get('vnc_preview'),
            'sandbox_url': sandbox_jsonb.get('sandbox_url'),
        },
        status=ResourceStatus.ACTIVE
    )

    # 关联到项目
    await self.link_resource_to_project(project_id, resource['id'])
```

这种懒迁移设计允许系统在不停机的情况下逐步完成数据迁移。

## 十、Sandbox API：REST 接口层

### 10.1 核心端点

Suna 提供了丰富的 REST API 来管理沙箱：

**沙箱生命周期**：

-  `POST /project/{id}/sandbox/start`  - 启动/创建沙箱
-  `GET /project/{id}/sandbox/status`  - 获取统一状态
-  `POST /project/{id}/sandbox/stop`  - 停止沙箱
-  `DELETE /sandboxes/{id}`  - 删除沙箱

**文件操作**：

-  `POST /sandboxes/{id}/files`  - 上传文件
-  `PUT /sandboxes/{id}/files`  - 更新文件内容
-  `GET /sandboxes/{id}/files`  - 列出目录
-  `GET /sandboxes/{id}/files/content`  - 读取文件内容
-  `GET /sandboxes/{id}/files/tree`  - 获取目录树

**终端操作**：

-  `POST /sandboxes/{id}/terminal/execute`  - 执行命令
-  `WebSocket /sandboxes/{id}/terminal/ws`  - WebSocket 终端

### 10.2 重试机制

API 层实现了智能的指数退避重试：

```
RETRY_MAX_ATTEMPTS = 5
RETRY_BASE_DELAY = 0.5   # 初始延迟 0.5 秒
RETRY_MAX_DELAY = 8.0    # 最大延迟 8 秒

asyncdef retry_with_backoff(operation, operation_name, ...):
    """指数退避重试"""
    for attempt in range(1, max_attempts + 1):
        try:
            returnawait operation()
        except Exception as e:
            ifnot is_retryable_error(e):
                raise# 非临时错误，直接抛出

            if attempt == max_attempts:
                raise# 达到最大重试次数

            # 计算指数退避延迟
            delay = min(base_delay * (2 ** (attempt - 1)), max_delay)
            # 0.5s → 1s → 2s → 4s → 8s
            await asyncio.sleep(delay)

def is_retryable_error(error):
    """判断是否为临时性错误"""
    retryable_patterns = [
        '502', 'bad gateway',
        '503', 'service unavailable',
        '504', 'gateway timeout',
        'connection reset', 'timeout',
        'starting', 'not ready',
    ]
    return any(p in str(error).lower() for p in retryable_patterns)
```

## 十一、前端状态管理

### 11.1 统一状态模型

前端使用了一个精心设计的**统一状态模型**，将 Daytona 原始状态和容器健康状态合并为用户友好的五种状态：

```
export type SandboxStatus =
  | 'LIVE'      // Daytona STARTED + 所有服务健康
  | 'STARTING'  // 正在转换状态或服务启动中
  | 'OFFLINE'   // 已停止/已归档
  | 'FAILED'    // Daytona 已启动但服务异常
  | 'UNKNOWN';  // 无法确定状态
```

### 11.2 状态推导逻辑

```
export function deriveSandboxStatus(
  daytonaState: DaytonaState,
  servicesHealth?: ServicesHealth
): SandboxStatus {
const state = daytonaState.toLowerCase();

// 已停止/已归档 → OFFLINE
if (state === 'stopped' || state === 'archived') return'OFFLINE';

// 正在归档/停止 → STARTING（便于前端快速轮询）
if (state === 'archiving' || state === 'stopping') return'STARTING';

// Daytona 已启动 → 检查服务健康状态
if (state === 'started') {
    if (!servicesHealth) return'STARTING';  // 尚无健康信息

    switch (servicesHealth.status) {
      case'healthy':   return'LIVE';
      case'starting':  return'STARTING';
      case'degraded':
      case'unhealthy': return'FAILED';
      default:          return'UNKNOWN';
    }
  }

return'UNKNOWN';
}
```

这个设计意味着：**即使容器启动了，如果内部服务（Chrome、VNC 等）还没就绪，用户看到的状态仍然是 STARTING，只有所有服务健康时才显示 LIVE**。

## 十二、完整工作流程

让我们把所有组件串联起来，看一个完整的用户交互流程：

```
用户发送消息："帮我创建一个 React 项目"
        │
        ▼
    Agent API 接收消息
        │
        ▼
    创建/获取 Thread & Project
        │
        ▼
    ┌─────────────────────────────┐
    │   SandboxToolsBase          │
    │   _ensure_sandbox()         │
    │         │                   │
    │         ▼                   │
    │   SandboxResolver.resolve() │
    │   ┌─ L1: 缓存查找 ────────┐ │
    │   │  缓存命中？            │ │
    │   │  → get_or_start_sandbox│ │
    │   │  → 返回 SandboxInfo   │ │
    │   ├─ L2: 数据库查找 ──────┤ │
    │   │  查询 projects →       │ │
    │   │  resources 表          │ │
    │   ├─ L3: 沙箱池认领 ──────┤ │
    │   │  FOR UPDATE SKIP LOCKED│ │
    │   │  认领成功？关联项目    │ │
    │   ├─ L4: 新建沙箱 ────────┤ │
    │   │  Daytona.create()      │ │
    │   │  启动 Supervisord      │ │
    │   │  保存到数据库          │ │
    │   │  更新缓存              │ │
    │   └────────────────────────┘ │
    └─────────────────────────────┘
        │
        ▼ 沙箱就绪
    ┌─────────────────────────────┐
    │  Agent 执行工具调用          │
    │                             │
    │  SandboxShellTool:          │
    │   → npx create-react-app   │
    │   → npm install             │
    │   → npm start               │
    │                             │
    │  SandboxFilesTool:          │
    │   → 修改 App.jsx           │
    │   → 创建组件文件            │
    │                             │
    │  BrowserTool:               │
    │   → 打开 localhost:3000    │
    │   → 截图预览效果            │
    └─────────────────────────────┘
        │
        ▼
    用户在前端看到：
    - 终端输出（实时流式）
    - 文件变化（实时更新）
    - 浏览器预览（通过 noVNC/截图）
    - 沙箱状态指示器（LIVE 绿灯）
```

## 十三、架构亮点总结

### 13.1 性能优化

- 多级缓存 ：运行时缓存 → 数据库 → 沙箱池 → 新建，逐层降级
- 沙箱池预热 ：生产环境预热 100 个沙箱，将冷启动从 30 秒降至毫秒级
-  `FOR UPDATE SKIP LOCKED`  ：无锁竞争的并发认领，高并发下零等待
- PTY 实时流式输出 ：命令执行结果实时推送，无需等待完成

### 13.2 可靠性设计

- 指数退避重试 ：API 层对临时性错误自动重试（502/503/504/超时等）
- 项目级锁 ：防止并发解析导致重复创建沙箱
- 降级机制 ：PTY 失败自动降级为普通会话执行
- 健康检查 ：双重状态检测（Daytona 状态 + 容器内服务健康）

### 13.3 资源管理

- 自动停止/归档 ：15 分钟无活动停止，30 分钟归档，节省成本
- 保活心跳 ：池中沙箱定期发送心跳，防止被自动停止
- 过期清理 ：超过 max_age 的池化沙箱自动清理
- 懒迁移 ：数据模型升级时无需停机，访问时自动迁移

### 13.4 可扩展性

- 统一的  `SandboxToolsBase`  ：新工具只需继承基类，自动获得沙箱管理能力
- Resource 抽象 ：沙箱作为  `resource`  存储，未来可扩展支持数据库等其他资源类型
- 环境差异化配置 ：LOCAL/STAGING/PRODUCTION 自动适配不同的池大小和检查频率

## 结语

Suna 的沙箱系统是一个**精心设计的分层架构**。从底层的 Docker 容器、到 Daytona 的生命周期管理、再到 SandboxResolver 的智能解析和沙箱池的预热优化，每一层都解决了特定的问题，共同构建了一个高效、可靠、可扩展的 Agent 执行环境。

对于想要构建类似 AI Agent 平台的开发者来说，Suna 的沙箱系统提供了一个很好的参考架构。其核心设计理念—— **多级缓存、池化预热、无锁竞争、懒初始化**——都是值得借鉴的工程实践。


---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651038464&idx=1&sn=2363cecc51607c5acfdc68470ed5a84e&chksm=81201795b6579e8341b0681d7483501f17c3752de443234ab92be0771224b01c2a11cead8315
