---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039505&idx=1&sn=03c163444d61ba7e9222dae515b8830a&chksm=81201384b6579a92f18508c19d7384fcef88270b73f59de1f192f63096676301824260f81400"
title: "CLI-Anything：让 AI 智能体操控一切 GUI 软件的开源框架"
account: "ArchSynapse AI"
published_at: "2026-03-18 22:00:00"
saved_at: "2026-11-15 12:57:25"
sync_id: "art_07efaee3bdb74c3f825fa9b766b96cf4"
parse_status: "ok"
---

# CLI-Anything：让 AI 智能体操控一切 GUI 软件的开源框架

![图片 1](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_1.gif)

![图片 2](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_2.gif)

![图片 3](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_3.gif)

![图片 4](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_4.gif)

![图片 5](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_5.gif)

![图片 6](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_6.gif)

![图片 7](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_7.svg)

![图片 8](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_8.gif)

![图片 9](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_9.svg)

![图片 10](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_10.gif)

![图片 11](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_11.svg)

![图片 12](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_12.gif)

![图片 13](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_13.svg)

![图片 14](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_14.svg)

![图片 15](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_15.svg)

![图片 16](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_16.gif)

![图片 17](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_17.svg)

![图片 18](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_18.svg)

![图片 19](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_19.gif)

![图片 20](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_20.svg)

![图片 21](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_21.gif)

![图片 22](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_22.svg)

![图片 23](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_23.gif)

![图片 24](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_24.gif)

![图片 25](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_25.svg)

![图片 26](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_26.gif)

![图片 27](附件资源/CLI-Anything：让%20AI%20智能体操控一切%20GUI%20软件的开源框架/img_27.gif)

# 竹深树密虫鸣处，时有微凉不是风

## 前言：当 AI 遇上传统软件

我们正处于一个 AI 智能体崛起的时代。ChatGPT、Claude、Gemini 等大语言模型已经能够写代码、分析数据、规划任务。然而，有一道看不见的鸿沟始终横亘在 AI 与生产力工具之间——那些我们每天使用的专业软件：GIMP、Blender、Audacity、LibreOffice……它们都是为人类的眼睛和双手而设计的 GUI 应用，没有任何 API，没有任何命令行接口，AI 智能体根本无从调用。

**CLI-Anything** 就是为解决这个问题而生的。它的核心理念简洁而震撼：

> "Today's software serves humans. Tomorrow's users will be agents." （今天的软件服务人类。明天的用户将是智能体。）

这个开源项目的目标，是为任意一款 GUI 软件自动生成一套功能完整、状态管理健全、AI 可发现的命令行接口（CLI），让 AI 智能体能够像操作 API 一样操控专业软件。

本文将深入剖析这个项目的设计哲学、系统架构和核心实现，带你理解这套让 AI "学会"使用软件的工程方法论。

## 一、项目整体概览

CLI-Anything 目前已为 **13 款主流 GUI 软件** 生成了完整的命令行接口，涵盖图像处理、3D 建模、音频编辑、视频剪辑、办公套件、直播推流等多个领域。

| 软件 | 领域 | 测试数量 | 后端策略 |
| --- | --- | --- | --- |
| GIMP | 图像编辑 | 107 | Pillow + gimp 批处理模式 |
| Blender | 3D建模 | 208 | Python bpy 脚本 |
| Inkscape | 矢量图形 | 202 | 直接操作 SVG/XML |
| Audacity | 音频编辑 | 161 | Python wave + sox |
| LibreOffice | 办公套件 | 158 | ODF XML + headless 模式 |
| OBS Studio | 直播推流 | 153 | JSON 场景文件 |
| Kdenlive | 视频剪辑 | 155 | MLT XML + melt 渲染器 |
| Shotcut | 视频剪辑 | 154 | MLT XML + melt + ffmpeg |
| Zoom | 视频会议 | 22 | REST API (OAuth2) |
| Draw.io | 流程图 | 138 | mxGraph XML + CLI |
| Mermaid | 图表绘制 | 10 | Mermaid 状态 + 渲染器 |
| AnyGen | 内容生成 | 50 | REST API |
| ComfyUI | AI 图像生成 | 70 | REST API |

**合计：1,588 个测试全部通过。**

这不是玩具项目，而是一套严肃的工程体系。

## 二、支持的 AI 平台矩阵

CLI-Anything 不依赖单一 AI 平台，而是为多个主流 AI 编程助手都提供了原生集成：

- Claude Code ：主要开发平台，作为插件提供 5 个斜杠命令
- OpenCode ：通过命令文件集成，支持子任务系统
- Codex（GitHub Copilot） ：通过 SKILL.md 格式集成
- Goose ：Block 工具集成
- OpenClaw ：原生 SKILL.md 格式
- Qodercli ：插件注册机制

这种多平台策略的背后是一个深刻洞见：AI 智能体生态目前尚未统一，聪明的做法是适配所有平台，而不是押注单一赢家。

## 三、核心设计哲学：真实软件，而非重新实现

在深入代码之前，有必要先理解 CLI-Anything 最重要的设计原则，这条原则贯穿了所有实现决策：

**"Wrap the real software, don't reimplement it."（封装真实软件，而非重新实现它。）**

这听起来显而易见，但其背后有深刻的工程理由。

假设你要为 GIMP 提供 AI 接口，有两条路：

**路径一：重新实现**——用 Python 重写 GIMP 的图像处理功能。这条路看似简单，实则危险。你写的图像处理算法永远无法复现 GIMP 二十多年积累的专业质量；更重要的是，你在花大量精力做一件没有价值的事——开发一个劣质的 GIMP 替代品。

**路径二：封装真实软件**——通过调用  `gimp -i -b` （批处理模式），把用户的意图翻译成 GIMP 能理解的 Script-Fu 脚本，让 GIMP 本身来执行工作。这样，AI 调用你的 CLI 时，享受的是真正 GIMP 的全部能力。

CLI-Anything 坚定选择了路径二。这也是为什么它的每个 harness（集成适配器）都有一个精心设计的  `backend.py`  文件，负责找到系统上已安装的软件并调用它。

## 四、七阶段方法论：HARNESS.md

CLI-Anything 最有价值的资产之一是一份名为  `HARNESS.md`  的方法论文档。这份长达762行的文档定义了为任意软件生成 CLI 的标准七阶段流水线。它本质上是一个元提示（meta-prompt），当 AI 智能体执行  `/cli-anything`  命令时，这套方法论指导 AI 完成整个生成过程。

### 第 0 阶段：源码获取（Source Acquisition）

如果目标软件有开源代码库，AI 会首先 clone 其 GitHub 仓库，分析源码结构，理解软件的内部数据模型。这一步是后续所有分析的基础。

### 第1阶段：代码库分析（Codebase Analysis）

AI 深入分析软件的架构，重点寻找三个要素：

- 后端接口 ：软件暴露了哪些可编程接口？（批处理模式、Python API、REST API、文件格式等）
- 数据模型 ：软件的原生文件格式是什么？如何表示项目状态？
- GUI 到 API 的映射 ：每一个图形界面操作，背后对应什么 API 调用？

以 Inkscape 为例，AI 会分析其 SVG 文件结构，理解图层、路径、变换、样式等概念如何在 XML 中表示，从而为后续的 CLI 设计奠定基础。

### 第 2 阶段：CLI 架构设计（CLI Architecture Design）

基于第 1 阶段的分析，设计命令组织结构（command groups）、状态模型（state model）和输出格式（output formats）。

好的 CLI 设计需要思考很多问题：

- 命令应该如何分组，才能让 AI 智能体最容易发现和使用？
- 项目状态如何在命令之间传递？用文件还是内存？
- 如何支持既有交互式 REPL 又有一次性执行两种使用模式？

### 第 3 阶段：实现（Implementation）

这是最核心的编码阶段，需要实现三个模块：

- Click CLI ：基于 Python Click 框架的命令行接口定义
- REPL 界面 ：交互式读取-求值-打印循环
- 后端封装器 ：调用真实软件的桥接层

### 第 4 阶段：测试规划（Test Planning）

在写测试代码之前，先写测试计划。 `TEST.md`  文档详细列出所有需要测试的场景，包括单元测试和端到端测试的具体案例。

这种"先计划后实现"的方式确保了测试的全面性，避免了只测试"容易测"的部分。

### 第 5 阶段：测试实现（Test Implementation）

按照测试计划，实现两类测试文件：

-  `test_core.py`  ：纯单元测试，使用合成数据，不依赖真实软件
-  `test_full_e2e.py`  ：端到端测试，使用真实文件，调用实际软件

### 第 6 阶段：测试文档化（Test Documentation）

运行 pytest，将完整的测试输出追加到  `TEST.md` 。这使得每个 harness 的质量状态一目了然——不是"声称通过了测试"，而是"这里是完整的测试输出，自己看"。

### 第 6.5 阶段：SKILL.md 生成（SKILL.md Generation）

这是一个关键的附加阶段：自动生成 AI 可发现的技能定义文件。SKILL.md 让 AI 智能体能够在安装 CLI 后自动了解其能力，无需额外配置。

### 第 7 阶段：PyPI发布（PyPI Publishing）

创建  `setup.py` ，配置 namespace packages，发布到 PyPI，使得任何人都可以通过  `pip install cli-anything-gimp`  来安装。

## 五、统一 REPL 皮肤：一致的终端体验

所有 13 个 CLI harness 都使用同一个 REPL 皮肤组件（ `repl_skin.py` ），这是 CLI-Anything 在用户体验上的重要设计决策。

REPL 皮肤提供了一套标准化的终端 UI，包括：

- 品牌化启动横幅 ：显示软件名称、版本、SKILL.md 路径
- 彩色状态消息 ：成功（绿色）、错误（红色）、警告（黄色）、信息（蓝色）
- 格式化表格 ：整齐展示列表数据
- 进度条 ：长时间操作的视觉反馈
- 软件专属配色 ：GIMP 用橙色，Blender 用深橙色，每款软件都有独特的视觉标识

```
class ReplSkin:
    # 软件专属配色表
    ACCENT_COLORS = {
        "gimp":         "\033[38;5;208m",   # 橙色（GIMP的标志色）
        "blender":      "\033[38;5;202m",   # 深橙色（Blender配色）
        "inkscape":     "\033[38;5;28m",    # 深绿色（Inkscape配色）
        "audacity":     "\033[38;5;27m",    # 蓝色（Audacity配色）
        "libreoffice":  "\033[38;5;22m",    # 深绿色（LibreOffice配色）
        "obs-studio":   "\033[38;5;57m",    # 紫色（OBS配色）
    }

    def success(self, message: str):
        """显示带绿色勾号的成功消息"""
        print(f"{self.GREEN}✓{self.RESET} {message}")

    def error(self, message: str):
        """显示带红色叉号的错误消息"""
        print(f"{self.RED}✗{self.RESET} {message}")
```

这种统一设计带来了双重价值：对人类用户，所有 CLI 的操作体验保持一致；对 AI 智能体，标准化的输出格式更容易解析和处理。

## 六、SKILL.md：AI 可发现的技能定义

这是 CLI-Anything 最具创新性的特性之一。

传统的 CLI 工具，用户需要通过  `--help`  参数或者查阅文档才能了解其功能。但 AI 智能体不擅长这种"探索性"使用——它需要在调用工具之前就清楚地知道工具能做什么、怎么做。

SKILL.md 解决了这个问题。每个 CLI harness 安装后，都包含一个  `skills/SKILL.md`  文件，其结构如下：

```
---
name:cli-anything-gimp
description:>
  Professional raster image processing via GIMP batch mode.
  Trigger when: editing images, applying filters, compositing layers,
  converting formats, batch processing photos.
---

## Available Commands

### project
-`new`-CreateanewGIMPprojectwithcanvassettings
-`open`-Openexistingimagefile
-`save`-Savecurrentprojectstate
-`export`-Exporttofinalimageformat

### layer
-`add`-Addanewlayer
-`move`-Reorderlayers
-`merge`-Mergelayerstogether

## Agent Guidance

Alwaysstartwith`projectnew`or`projectopen`.
Use`--json`flagforstructuredoutputinagenticworkflows.
```

当 REPL 皮肤在启动时检测到 SKILL.md 并展示其路径，AI 智能体可以立即读取这个文件，快速了解所有可用命令和最佳实践。这种"自述"机制大大降低了 AI 使用 CLI 工具的认知门槛。

## 七、项目状态管理：JSON 而非原生格式

一个看似简单实则深刻的设计选择：所有 CLI harness 都使用 **JSON 格式** 来存储项目状态，而不是各软件的原生格式。

以 GIMP 为例，GIMP 的原生文件是  `.xcf`  格式——这是一种复杂的二进制格式，充满了软件特有的内部数据结构。如果 CLI harness 直接操作  `.xcf`  文件，不仅解析复杂，还会因为版本更新而频繁失效。

CLI-Anything 的解决方案是引入一个中间层：**JSON 项目文件**。

```
{
  "version": "1.0",
"name": "my_design",
"canvas": {
    "width": 1920,
    "height": 1080,
    "color_mode": "RGB",
    "dpi": 72
  },
"layers": [
    {
      "id": 0,
      "name": "Background",
      "type": "image",
      "source": "/path/to/bg.jpg",
      "filters": [
        {
          "name": "brightness-contrast",
          "params": {"brightness": 10, "contrast": 5}
        }
      ]
    },
    {
      "id": 1,
      "name": "Overlay",
      "type": "text",
      "content": "Hello World",
      "position": {"x": 100, "y": 200}
    }
  ],
"metadata": {
    "created": "2026-03-18T10:00:00",
    "modified": "2026-03-18T15:30:00",
    "software": "gimp-cli 1.0"
  }
}
```

这个 JSON 项目文件是 CLI harness 的"工作记忆"。每次需要渲染或导出时，harness 才将 JSON 翻译成真实软件能理解的指令（Script-Fu 脚本、MLT XML 等），调用软件完成实际渲染。

这种设计的好处：

- JSON 格式对 AI 友好，可以直接读写和修改
- 操作历史、undo/redo 可以轻松实现（保存 JSON 快照）
- 项目文件不依赖特定软件版本，兼容性更好
- 多个 AI 智能体可以并发读取项目状态（只读场景）

## 八、会话管理与原子文件锁：并发安全的重要性

随着 AI 智能体越来越多地并发工作，并发安全成为一个不可忽视的问题。CLI-Anything 的会话管理系统提供了完整的状态管理能力，包括撤销/重做和原子写入。

### 会话类的核心结构

```
class Session:
    def __init__(self):
        self.project: Dict[str, Any] = {}    # 当前项目状态
        self.project_path: Optional[str] = None

        self._undo_stack: List[Dict] = [ ]    # 最多50个快照

        self._redo_stack: List[Dict] = [ ]

        self._modified: bool = False

    def snapshot(self, description: str = ""):
        """在任何修改操作前调用，保存当前状态快照"""
        import copy
        snapshot = copy.deepcopy(self.project)  # 深拷贝！
        self._undo_stack.append(snapshot)
        if len(self._undo_stack) > 50:
            self._undo_stack.pop(0)  # 限制历史深度
        self._redo_stack.clear()     # 新操作清除重做历史
        self._modified = True

    def undo(self) -> bool:
        ifnot self._undo_stack:
            returnFalse
        import copy
        self._redo_stack.append(copy.deepcopy(self.project))
        self.project = self._undo_stack.pop()
        returnTrue
```

深拷贝（ `copy.deepcopy` ）是这里的关键——如果只是浅拷贝引用，修改当前状态会同时修改快照，undo 功能就会失效。

### 原子文件锁：一个真实的 Bug 修复故事

在真实的多智能体工作流中，可能存在多个 AI 进程同时操作同一个项目文件。这时候，文件写入的原子性至关重要。

CLI-Anything 的一次重要提交（commit  `2f44c85` ）修复了一个隐蔽的竞态条件（race condition）。

**问题**：最初的实现使用了简单的文件写入：

```
# 危险！open("w") 会立即截断文件，锁还没获取
with open(path, "w") as f:
    fcntl.flock(f.fileno(), fcntl.LOCK_EX)  # 锁获取太晚了
    json.dump(data, f)
```

 `open("w")`  模式在打开文件时会立即将文件截断为零字节，此时锁还没有获取。如果两个进程同时执行到这里，一个进程可能读取到已被截断但尚未写入新内容的空文件。

**修复后的原子写入实现**：

```
def _locked_save_json(path: str, data: dict, **dump_kwargs):
    """原子写入JSON，使用排他文件锁防止并发冲突"""
    try:
        f = open(path, "r+")       # 不截断文件！
    except FileNotFoundError:
        f = open(path, "w")        # 仅首次创建时使用"w"模式

    with f:
        try:
            fcntl.flock(f.fileno(), fcntl.LOCK_EX)  # 获取排他锁
            f.seek(0)          # 移到文件开头
            f.truncate()       # 在锁内部才截断
            json.dump(data, f, **dump_kwargs)
            f.flush()          # 确保写入磁盘
        finally:
            fcntl.flock(f.fileno(), fcntl.LOCK_UN)  # 释放锁
```

关键改变是：用  `"r+"`  模式打开文件（不截断），先获取排他锁，然后再在锁的保护下  `truncate()`  并写入新内容。这确保了任何时刻文件要么包含完整的旧数据，要么包含完整的新数据，永远不会出现部分写入的中间状态。

## 九、PEP 420 命名空间包：零冲突多工具并存

当用户同时安装了  `cli-anything-gimp` 、 `cli-anything-blender`  和  `cli-anything-inkscape`  三个包时，如果它们都试图在  `cli_anything/`  目录下放置文件，会产生严重的 Python 包冲突问题。

CLI-Anything 的解决方案优雅而专业：使用 **PEP 420 命名空间包（Namespace Packages）**。

**关键规则**： `cli_anything/`  目录不包含  `__init__.py`  文件。

```
# 安装 cli-anything-gimp 后的结构：
site-packages/
└── cli_anything/           # 无 __init__.py！命名空间包
    └── gimp/               # 有 __init__.py，正常包
        ├── __init__.py
        ├── gimp_cli.py
        └── skills/
            └── SKILL.md

# 安装 cli-anything-blender 后，同一个环境：
site-packages/
└── cli_anything/           # 仍然无 __init__.py
    ├── gimp/               # 第一个子包完整保留
    └── blender/            # 新增子包，无冲突！
        ├── __init__.py
        ├── blender_cli.py
        └── skills/
            └── SKILL.md
```

在  `setup.py`  中，这通过  `find_namespace_packages`  实现：

```
from setuptools import setup, find_namespace_packages

setup(
    name="cli-anything-gimp",
    packages=find_namespace_packages(include=["cli_anything.*"]),
    entry_points={
        "console_scripts": [
            "cli-anything-gimp=cli_anything.gimp.gimp_cli:main"
        ]
    },
    package_data={
        "cli_anything.gimp": ["skills/*.md"]  # 打包SKILL.md文件
    },
)
```

这种设计使得任意数量的 CLI harness 可以在同一个 Python 环境中和平共存，pip 安装、卸载任何一个都不会影响其他包。

## 十、后端封装模式：GIMP 为例

来看一个具体的后端封装实现，以 GIMP 为例。

GIMP 提供了一个强大的批处理模式，可以通过命令行传入 Script-Fu（一种 Scheme 方言）脚本来执行操作。CLI-Anything 的 GIMP harness 就是利用这个机制来实现所有功能的。

```
def find_gimp() -> str:
    """在系统中定位 GIMP 可执行文件"""
    for name in ("gimp", "gimp-2.10", "gimp-2.99", "gimp-3.0"):
        path = shutil.which(name)
        if path:
            return path
    raise RuntimeError(
        "GIMP not found.\n"
        "Install: sudo apt install gimp  (Ubuntu/Debian)\n"
        "         brew install gimp      (macOS)"
    )

def batch_script_fu(script: str, timeout: int = 120) -> dict:
    """在 GIMP 批处理模式下执行 Script-Fu 脚本"""
    gimp = find_gimp()
    cmd = [
        gimp, "-i",
        "-b", script,         # 用户脚本
        "-b", "(gimp-quit 0)"# 执行完毕后退出
    ]
    result = subprocess.run(
        cmd, capture_output=True, text=True, timeout=timeout
    )
    return {
        "returncode": result.returncode,
        "stdout": result.stdout,
        "stderr": result.stderr
    }

def apply_brightness_contrast(image_path: str, brightness: int, contrast: int) -> dict:
    """通过 GIMP 调整图像亮度和对比度"""
    script = f"""
    (let* (
      (image (car (gimp-file-load RUN-NONINTERACTIVE "{image_path}" "{image_path}")))
      (drawable (car (gimp-image-get-active-drawable image)))
    )
      (gimp-brightness-contrast drawable {brightness} {contrast})
      (gimp-image-flatten image)
      (file-png-save RUN-NONINTERACTIVE image
                     (car (gimp-image-get-active-drawable image))
                     "{image_path}" "{image_path}" 0 9 1 1 1 1 1)
    )
    """
    return batch_script_fu(script)
```

这段代码展示了"封装真实软件"哲学的具体落地：Python 层负责接收命令参数、生成脚本、解析结果；真正的图像处理工作由 GIMP 自身完成。

## 十一、三层测试架构：质量保障体系

1,588 个通过的测试背后，是一套经过深思熟虑的三层测试架构。

### 第一层：单元测试（test_core.py）

纯 Python 单元测试，**不依赖任何外部软件**。使用合成数据和 mock 对象，测试所有核心逻辑：

- JSON 项目文件的创建、读取、修改
- 会话状态管理（undo/redo 逻辑）
- 参数验证和错误处理
- 数据结构转换

这层测试的优点是快速、可靠、可在任何环境运行，即使没有安装 GIMP 也能通过。

### 第二层：端到端测试（test_full_e2e.py）

使用真实文件、调用真实软件的集成测试：

- 创建真实的测试图像/音频/视频文件
- 通过 CLI 执行操作（调用真实软件后端）
- 验证输出文件的实际内容（像素分析、音频波形分析等）
- 清理临时文件

这层测试确保了整个链路的正确性，是"它确实能工作"的最强证明。

### 第三层：CLI 子进程测试

通过  `subprocess`  调用已安装的命令行工具，测试用户真实的使用方式：

```
def _resolve_cli(name: str) -> list:
    """解析 CLI 命令路径，支持开发和生产两种模式"""
    if os.environ.get("CLI_ANYTHING_FORCE_INSTALLED"):
        return [name]  # 测试已安装版本
    # 开发模式：通过 python -m 运行
    return [sys.executable, "-m", f"cli_anything.{name.replace('-', '_')}"]

def test_project_create_via_cli():
    """测试通过 CLI 命令创建项目"""
    result = subprocess.run(
        _resolve_cli("cli-anything-gimp") + [
            "project", "new", "--name", "test", "--width", "800", "--height", "600"
        ],
        capture_output=True, text=True
    )
    assert result.returncode == 0
    assert"Created project"in result.stdout
```

这三层测试相互补充：单元测试保证内部逻辑，E2E 测试保证功能正确，CLI 测试保证用户体验。

## 十二、Claude Code 插件集成

作为 Claude Code 插件，CLI-Anything 提供了5个斜杠命令：

| 命令 | 功能 |
| --- | --- |
|  `/cli-anything [软件名]`  | 为指定软件生成完整的 CLI harness |
|  `/cli-anything:refine`  | 分析已生成 CLI 的差距，迭代改进 |
|  `/cli-anything:test`  | 运行测试套件，验证质量 |
|  `/cli-anything:validate`  | 检查是否符合标准规范 |
|  `/cli-anything:list`  | 列出已安装的所有 CLI harness |

插件配置文件  `.claude-plugin/plugin.json`  声明了插件的基本信息，各命令则以 Markdown 格式定义，其中嵌入了完整的执行提示词，包含了七阶段方法论的详细说明。

当你在 Claude Code 中执行  `/cli-anything blender`  时，Claude 会接收到完整的方法论指导，按照七个阶段逐步为 Blender 生成 CLI harness。整个过程可能需要几分钟到几十分钟，取决于软件的复杂度。

## 十三、CLI-Hub：集中发现机制

项目最近引入了  `registry.json` ，作为所有已生成 CLI 的中央索引。这是向"CLI 生态系统"演进的重要一步。

```
{
  "version": "1.0",
"updated": "2026-03-17",
"clis": [
    {
      "name": "gimp",
      "display_name": "GIMP",
      "version": "1.0.0",
      "description": "Professional raster image processing",
      "category": "image",
      "requires": "gimp (sudo apt install gimp)",
      "install_cmd": "pip install git+https://github.com/HKUDS/CLI-Anything.git#subdirectory=gimp/agent-harness",
      "entry_point": "cli-anything-gimp",
      "skill_md": "gimp/agent-harness/cli_anything/gimp/skills/SKILL.md"
    }
  ]
}
```

AI 智能体可以读取这个 registry，了解所有可用的 CLI 工具，然后根据任务需求选择安装合适的工具。这种"工具商店"模式让 AI 的工具获取和使用变得更加系统化。

## 十四、工程亮点总结

回顾整个项目，有几个工程决策特别值得关注：

**1. 方法论优先**：HARNESS.md 不仅是文档，更是可执行的提示词。通过将方法论编码进 AI 提示词，实现了"用 AI 为软件生成 CLI，再用 CLI 让 AI 使用软件"的闭环。

**2. 真实软件优先**：坚持封装而非重新实现，确保了 CLI 工具具备与原软件相同的专业质量。这是产品化和玩具项目的本质区别。

**3. 测试驱动**：1,588 个测试不是事后添加的，而是方法论的有机组成部分（第4、5、6阶段）。测试文档化（TEST.md）让质量透明可见。

**4. 多平台适配**：Claude Code、OpenCode、Codex、Goose、OpenClaw——不押注单一赢家，适配整个 AI 工具生态。

**5. 并发安全**：原子文件锁确保多智能体并发操作的数据一致性。这种生产级别的严谨性在开源 AI 项目中并不常见。

**6. 自描述设计**：SKILL.md 让 CLI 工具能够向 AI 智能体"自我介绍"，降低了工具发现和使用的门槛。

## 结语：软件的下一代用户

CLI-Anything 代表了一种重要的软件工程趋势——我们需要主动为 AI 智能体设计接口。

过去几十年，我们为人类用户设计了图形界面，为程序开发者设计了 REST API，为命令行用户设计了 shell 工具。现在，我们需要为 AI 智能体设计新的交互界面。这不是简单地暴露一些 API，而是要考虑：AI 如何发现工具？如何理解工具的能力？如何处理状态和并发？如何验证工具的正确性？

CLI-Anything 给出了一套完整的工程答案：七阶段方法论、JSON 状态管理、SKILL.md 自描述、统一 REPL 皮肤、原子文件锁、三层测试架构……每一个设计选择背后都有清晰的工程理由。

当 AI 智能体成为软件的主要用户时，今天为它们铺路的工程师，将成为这场技术革命的关键建设者。

**项目地址**：https://github.com/HKUDS/CLI-Anything


---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039505&idx=1&sn=03c163444d61ba7e9222dae515b8830a&chksm=81201384b6579a92f18508c19d7384fcef88270b73f59de1f192f63096676301824260f81400
