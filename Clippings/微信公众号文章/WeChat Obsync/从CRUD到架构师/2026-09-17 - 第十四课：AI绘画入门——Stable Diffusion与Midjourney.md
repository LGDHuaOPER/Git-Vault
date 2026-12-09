---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247484089&idx=1&sn=b5162704f6df35250d40cebb7e57c5a0&chksm=f39a7beec4edf2f818c8fbd8f50b98630b6e537fd1111a7f9485ca99478d0bf077a57ea416f5"
title: "第十四课：AI绘画入门——Stable Diffusion与Midjourney"
account: "从CRUD到架构师"
published_at: "2026-09-17 08:06:00"
saved_at: "2026-12-03 22:09:25"
sync_id: "art_ba4c530ff5ff4ab8bc3d0b719a85326a"
parse_status: "ok"
---

# 第十四课：AI绘画入门——Stable Diffusion与Midjourney

🧡 AI零基础

# 第十四课：AI绘画入门——Stable Diffusion与Midjourney

📅 2026-09-17 · ⏱ 阅读约15分钟 · 第十四课

**🎯 本课目标**1. 了解AI绘画的三大流派与各自定位2. 掌握Stable Diffusion文本生成图像的核心参数3. 学会Midjourney的高效提示词写法4. 理解ControlNet、图生图等进阶玩法

## 一、AI绘画三大流派

2026年了，AI绘画早已不是新鲜事。从最早粗糙的像素拼图，到现在能以假乱真的高清大图，背后的技术迭代让人眼花缭乱。但归根结底，主流工具就三大流派—— **开源派、云端派、对话派**。

### 1. Stable Diffusion——开源本地部署，自由度高

Stable Diffusion（简称SD）是** Stability AI** 公司开源的扩散模型，2022年发布后引爆了整个AI绘画社区。它的核心优势在于_完全开源_——你可以把模型下载到本地电脑上跑，无需联网，无需付费，想怎么改就怎么改。社区围绕SD构建了庞大的生态：数万个微调模型（Checkpoint）、风格化LoRA、ControlNet控制插件……可以说，SD是_技术极客和创作者的首选_。

### 2. Midjourney——云端闭源，效果好上手快

Midjourney（简称MJ）走的是**云端闭源**路线。你不需要下载任何东西，只需要在Discord聊天框里输入 `/imagine` 命令，30秒后就能收到4张高质量图片。MJ的出图_美学效果公认最强_，尤其在插画、概念设计、摄影风格方面几乎"开箱即用"。代价是定制性有限——你没法装插件、没法换模型，只能用官方提供的参数微调。

### 3. DALL·E——OpenAI出品，集成ChatGPT

DALL·E 3是**OpenAI**的图像生成模型，直接集成在ChatGPT里。你只需要用自然语言描述想要什么，ChatGPT会自动帮你优化提示词并生成图片。它的特点是_理解能力极强_——你说"画一只戴帽子在雨中散步的猫"，它真的能画出来，不需要你堆叠关键词。但风格偏保守，安全限制多。

| 对比维度 | Stable Diffusion | Midjourney | DALL·E 3 |
| --- | --- | --- | --- |
| ** 开源性 ** | 完全开源 | 闭源 | 闭源 |
| ** 部署方式 ** | 本地部署 / 云GPU | Discord云端 | ChatGPT集成 |
| ** 上手难度 ** | ★★★☆☆ 需要学习参数 | ★★☆☆☆ 会打字就行 | ★☆☆☆☆ 对话即可 |
| ** 效果风格 ** | 高度可定制，风格多样 | 美学强，艺术感突出 | 写实，安全保守 |
| ** 费用 ** | 免费（需显卡） | $10～60/月 | $20/月（含ChatGPT Plus） |
| ** 适用人群 ** | 技术用户、开发者 | 设计师、创作者 | 普通用户、非技术人员 |

一句话总结：_想要自由选SD，想要效果选MJ，想要省事选DALL·E_。本课重点讲SD和MJ，因为它们是程序员最能"玩出花"的两个工具。

## 二、Stable Diffusion核心概念

### 扩散模型是怎么工作的？

SD背后的核心技术叫**扩散模型（Diffusion Model）**。理解它有个很形象的比喻：

想象一张清晰的照片，你往上面不断撒"雪花点"（噪声），撒够100步后，照片变成了一团纯噪声——完全看不出原来画的是什么。这个过程叫_前向扩散_。

现在反过来：给AI一团纯噪声，让它学会一步步"擦掉"雪花点，最终还原出一张清晰图像——这个过程叫_反向扩散（去噪）_。AI通过海量训练学会了"从噪声中恢复图像"的能力，这就是AI绘画的本质。

关键在于：去噪的方向由_文本提示词_引导。你说"画一只猫"，AI就在去噪过程中朝着"猫"的方向靠拢。

### SD的三大核心组件

SD不是一个单一模型，而是三个组件协同工作：

- CLIP Text Encoder ：把你的文本提示词编码成768维的语义向量（77个token），告诉AI"你要什么"
- UNet ：核心降噪网络，在潜空间中一步步去噪，每一步都参考CLIP提供的文本引导
- VAE（变分自编码器） ：负责图像的压缩与还原——把512×512的图片压缩到64×64的潜空间（编码），生成后再还原回像素空间（解码）

```css
  文本 Prompt
      │
      ▼
┌─────────────────┐
│ CLIP Text       │  → 语义向量 (77 tokens × 768 dim)
│ Encoder         │
└────────┬────────┘
         │ 文本引导
         ▼
┌─────────────────┐
│  UNet 降噪网络  │  ← 随机噪声 → 逐步去噪 (Steps步迭代)
│  (迭代去噪)     │
└────────┬────────┘
         │ 潜空间表示
         ▼
┌─────────────────┐
│  VAE Decoder    │  → 潜空间(64×64) → 像素空间(512×512)
└────────┬────────┘
         │
         ▼
    最终图像 (512×512)
```

### 必须掌握的四个核心参数

| 参数 | 含义 | 推荐值 | 说明 |
| --- | --- | --- | --- |
| ** Steps ** | 采样步数 | 20～30 | 去噪迭代次数。太少模糊，太多边际递减且变慢 |
| ** CFG Scale ** | 提示词相关性 | 7～12 | 越高越忠实提示词，太高会过曝色彩失真 |
| ** Sampler ** | 采样器 | DPM++ 2M Karras | 不同算法效果差异大，Euler a偏柔和，DPM++偏锐利 |
| ** Seed ** | 随机种子 | -1（随机） | 固定种子可复现结果，方便微调对比 |

新手记住一个组合就行：_Steps=25, CFG=7.5, Sampler=DPM++ 2M Karras, Seed=-1_。这是社区公认的"万能起步配置"。

## 三、Stable Diffusion实战操作

### 正提示词与负提示词

SD的提示词分两部分：

- 正提示词（Prompt） ：你想要什么——主体、场景、风格、画质修饰词
- 负提示词（Negative Prompt） ：你不想要什么——常见的是  `lowres, bad anatomy, bad hands, text, watermark`  等

负提示词的作用是告诉AI"避开这些方向"，相当于反向引导去噪过程。

### 实战示例：生成一只赛博朋克猫

```apache
# 正提示词 (Prompt)
masterpiece, best quality, ultra-detailed, 1 cat sitting on rooftop,
cyberpunk city at night, neon lights reflection, glowing cyan eyes,
mechanical cybernetic parts on body, futuristic atmosphere,
cinematic lighting, dramatic shadows, rain, wet fur,
bokeh background, 8k wallpaper, highly detailed
# 负提示词 (Negative Prompt)
lowres, bad anatomy, bad hands, extra digits, fewer digits,
blurry, watermark, text, signature, low quality, worst quality,
JPEG artifacts, ugly, deformed, mutated, extra limbs
```

**效果说明**：这只猫会坐在赛博朋克城市的屋顶上，眼睛发出青色荧光，身体有机械义肢改造痕迹，背景是霓虹灯和雨天的景深感。负提示词确保不会出现多脚、畸形、水印等问题。

### 常用模型推荐

| 模型 | 风格 | 分辨率 | 显存需求 | 特点 |
| --- | --- | --- | --- | --- |
| ** SD 1.5 ** | 通用写实 | 512×512 | 4GB+ | 经典稳定，社区生态最丰富，LoRA最多 |
| ** SDXL 1.0 ** | 高精度写实 | 1024×1024 | 8GB+ | 原生高分辨率，细节更丰富，文字理解更强 |
| ** Anything V5 ** | 二次元/动漫 | 512×512 | 4GB+ | 动漫风格标杆，线条清晰，色彩鲜艳 |
| ** Realistic Vision ** | 摄影级写实 | 512×512 | 4GB+ | 人脸逼真，适合写实人像 |

💡**提示词万能公式：** 主体 + 场景 + 风格 + 细节 + 画质例如：_1 cat（主体）+ cyberpunk city rooftop at night（场景）+ cinematic photography（风格）+ neon lights, rain, glowing eyes（细节）+ masterpiece, 8k, best quality（画质）_记住这个公式，90%的出图需求都能覆盖。

## 四、Midjourney入门

### Discord操作方式

Midjourney没有独立客户端，**完全运行在Discord内**。操作流程很简单：

- 注册Discord账号，加入Midjourney官方服务器（或邀请Bot到自己的服务器）
- 在任意频道输入  `/imagine prompt: 你的描述`
- 等待约30～60秒，Bot返回4张缩略图（2×2网格）
- 选择操作： U1～U4 （Upscale，放大某张）、 V1～V4 （Variation，生成某张的变体）、 🔄 （重新生成一组）

### 核心参数

| 参数 | 含义 | 示例 | 说明 |
| --- | --- | --- | --- |
|  `--ar`  | 宽高比 |  `--ar 16:9`  | 支持 1:1、4:3、16:9、9:16、3:2 等 |
|  `--v`  | 模型版本 |  `--v 6`  | V6是当前最新版，写实度大幅提升 |
|  `--style`  | 风格调整 |  `--style raw`  | raw减少MJ默认美化，更忠实提示词 |
|  `--chaos`  | 创意随机度 |  `--chaos 50`  | 0～100，越高四张图差异越大 |
|  `--stylize`  | 美学强度 |  `--s 250`  | 0～1000，越高MJ美学风格越浓 |
|  `--seed`  | 随机种子 |  `--seed 12345`  | 固定种子可复现结果 |

### SD vs MJ提示词写法对比

这是新手最容易困惑的点——两个工具的提示词_逻辑完全不同_：

| 对比 | Stable Diffusion | Midjourney |
| --- | --- | --- |
| ** 写法 ** | 关键词堆叠，逗号分隔 | 自然语言句子更有效 |
| ** 权重 ** |  `(keyword:1.3)`  调权重 |  `keyword::2`  或多重复关键词 |
| ** 负提示词 ** | 有独立负提示词框 |  `--no keyword`  参数 |
| ** 风格控制 ** | 换Checkpoint/LoRA | 用  `--style`  和描述词 |
| ** 美学 ** | 依赖模型和修饰词 | MJ自带美学优化，默认就好看 |

### 实战示例：用MJ生成UI界面

```kotlin
# Midjourney Prompt - UI界面设计
/imagine prompt: A modern mobile app UI design for a fitness tracking
application, clean dashboard interface showing daily activity rings,
step count and heart rate, minimalist style with soft pastel colors,
iOS design language, high fidelity mockup, white background,
professional UI/UX design --ar 9:16 --v 6 --style raw
# SD写法（对比）- 同样的需求
masterpiece, best quality, mobile app UI, fitness dashboard,
activity rings, step count, heart rate display, minimalist design,
pastel colors, iOS style, high fidelity mockup, white background,
clean interface, flat design, professional UI/UX
```

**效果说明**：MJ会生成一张竖版（9:16）的高保真UI概念图，风格偏iOS设计语言，色调柔和。注意MJ用的是_自然语言描述_，而SD用的是_关键词堆叠_。MJ的  `--style raw`  确保不过度美化，保持UI的真实感。

### 实用命令

| 命令 | 功能 | 使用场景 |
| --- | --- | --- |
|  `/blend`  | 混合2～5张图片 | 把两张图的特征融合成一张 |
|  `/describe`  | 图片反推提示词 | 上传一张图，MJ告诉你怎么写Prompt |
|  `/shorten`  | 精简提示词 | 分析冗长Prompt，建议精简版 |
|  `/remix`  | 混合模式变体 | 变体时修改Prompt，不从头来 |
|  `/pan`  | 画面延伸 | 向某个方向扩展画面 |

💡**MJ高阶技巧：**用  `/describe`  反推你喜欢的图片的Prompt，然后在此基础上修改——这是_学习MJ提示词最快的方法_。比看任何教程都有效。

## 五、进阶玩法——ControlNet精准控制

### 为什么需要ControlNet？

纯文本控制有个致命问题：**太模糊**。你说"一个人站着举手"，AI可能给你画100种不同的姿势。你想让人物精确摆出某个动作、保持某个构图、遵循某条线稿——纯文本做不到。

**ControlNet** 就是解决这个问题的。它允许你_输入一张参考图_，提取其中的结构信息（边缘、姿态、深度等），然后用这些信息精确引导生成过程。

### 四大核心模式

| 模式 | 提取信息 | 典型用途 |
| --- | --- | --- |
| ** Canny边缘检测 ** | 图像边缘线条 | 保留轮廓精确换风格/换色 |
| ** OpenPose姿态 ** | 人体骨骼关键点 | 固定人物姿势换场景/换服装 |
| ** Depth深度图 ** | 空间深度层次 | 保持构图层次换主体 |
| ** Line Art线稿 ** | 线稿提取 | 手绘线稿自动上色 |

### 应用场景

- 产品换背景 ：用Canny提取产品轮廓，换上任意场景背景，产品形状不变形
- 人物姿态固定 ：用OpenPose锁定姿势，换脸、换服装、换场景，姿势纹丝不动
- 线稿上色 ：手绘线稿→Line Art模式→AI自动上色，画师的生产力神器
- 建筑效果图 ：用Depth模式从草图生成写实建筑效果图，保持空间透视

```css
ControlNet 工作流程
  参考图 ──→ [Canny/OpenPose/Depth] ──→ 结构控制图
                                              │
  文本Prompt ──→ [CLIP] ──→ 文本引导          │
                                 │             │
                                 ▼             ▼
                            ┌────────────────────┐
                            │  UNet + ControlNet  │
                            │  (结构+文本双引导)   │
                            └─────────┬──────────┘
                                      │
                                      ▼
                              精准控制的生成图像
```

⚠️**版权与伦理提醒：**AI生成图片的版权归属目前_存在法律争议_。几点注意：1. 商用前务必确认所用模型的授权协议（SD系列大多可商用，但部分LoRA有限制）2. 不要用AI生成真实人物的虚假图片（deepfake），可能涉及肖像权和名誉权3. 不要用他人受版权保护的作品作为图生图/ControlNet的输入参考4. 建议在AI生成图片上标注"AI生成"，保持透明度

## 六、程序员怎么用AI绘画？

作为程序员，AI绘画不只是"好玩"——它是**实打实的生产力工具**。以下是几个高频使用场景：

### 1. 产品原型图 / UI占位图

做Demo时需要大量占位图，以前要么用Lorem Picsum随机图，要么自己P。现在一句话生成_贴合业务场景的UI概念图_，演示效果直接拉满。

### 2. 技术博客配图 / 封面图

写技术博客时，配图往往是最大的痛点。用SD/MJ生成_主题相关的概念图_，比千篇一律的Unsplash素材好太多。比如讲微服务架构，生成一张"城市交通网络"的隐喻图。

### 3. 公众号封面图

就像咱们每周的封面图——用SVG+AI生成的元素组合，_30分钟出一套高质量封面_，不用再找设计师排期。

### 4. 图标、Banner、海报

需要一套图标？用SD批量生成_统一风格的小图标_。需要活动Banner？MJ出一张概念图，再用Figma加工文字。效率提升10倍。

### 代码示例：用SD API批量生成图片

```python
import requests
import base64
import os
# Stable Diffusion WebUI API 地址
url = "http://127.0.0.1:7860/sdapi/v1/txt2img"
# 批量生成一组图标
prompts = [
    "a cute robot icon, flat design, white background, minimalist",
    "a cloud icon, flat design, white background, minimalist",
    "a database icon, flat design, white background, minimalist",
    "a security shield icon, flat design, white background, minimalist",
]
for i, prompt in enumerate(prompts):
    payload = {
        "prompt": f"masterpiece, best quality, {prompt}, "
                  "vector art, clean lines, centered",
        "negative_prompt": "lowres, text, watermark, "
                           "shadow, 3d, realistic",
        "steps": 25,
        "cfg_scale": 7.5,
        "width": 512,
        "height": 512,
        "sampler_name": "DPM++ 2M Karras",
        "seed": -1
    }
    response = requests.post(url, json=payload)
    result = response.json()
    # 保存图片
    img_data = base64.b64decode(result["images"][0])
    filename = f"icon_{i:02d}.png"
    with open(filename, "wb") as f:
        f.write(img_data)
    print(f"[{i+1}/{len(prompts)}] 已生成: {filename}")
print(f"批量生成完成，共 {len(prompts)} 张图片")
```

运行前需要先启动 **SD WebUI** 并加上  `--api`  参数： `./webui.sh --api` 。这段代码会循环调用API，批量生成4张统一风格的图标，_整个过程不到2分钟_。实际项目中，你可以把提示词列表换成从数据库/配置文件读取，实现自动化素材生成。

## 七、部署选择指南

工具有了，代码也有了，但到底_在哪跑_？这是新手最纠结的问题。三种方案各有利弊：

| 方案 | 代表平台 | 费用 | 优势 | 劣势 | 推荐指数 |
| --- | --- | --- | --- | --- | --- |
| ** 在线平台 ** | DreamStudio / Stability AI | 按次计费 | 免安装，打开浏览器即用 | 定制性有限，依赖网络 | ★★★☆☆ |
| ** 本地部署 ** | SD WebUI / ComfyUI | 免费（需显卡） | 完全自由，可装插件/LoRA/ControlNet | 需8GB+显存，安装有门槛 | ★★★★★ |
| ** 云GPU ** | AutoDL / Colab | 约¥1～3/小时 | 弹性算力，可选高端显卡 | 需配置环境，断开即丢失 | ★★★★☆ |

**推荐路线**：

- 纯新手 ：先用 Midjourney 或 DreamStudio 感受AI绘画，零安装零配置
- 有显卡的进阶者 ：本地装 SD WebUI（  `Automatic1111`  版），搭配Civitai上的模型和LoRA
- 没有显卡但想深度玩 ：用 AutoDL 租 RTX 4090，约¥2/小时，按需使用
- 追求节点式工作流 ：用 ComfyUI 替代 WebUI，可视化连线搭建生成管线

**📥 回复关键词获取资源**在公众号回复「**AI绘画**」，获取以下资料：1. SD提示词模板库（50+场景：人物、风景、图标、UI、logo等）2. MJ提示词速查卡（参数+命令+风格关键词一页纸）3. SD一键安装脚本（Windows环境，含模型下载）4. ControlNet使用指南（四大模式实操教程+示例图）

💬 AI交流群 · 创作者聚集地

群内每周分享AI绘画作品、Prompt技巧、新模型测评遇到安装问题、出图效果不佳，群友随时帮忙诊断不定期举办AI绘画主题创作挑战赛

扫码加入「AI绘画交流群」

### 下周预告：第十五课 · AI音乐与语音合成

Suno AI写一首完整歌曲、ElevenLabs三秒克隆声音、AI配音与播客制作AI让创作不再有门槛——不只是视觉，还有听觉 🎵

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247484089&idx=1&sn=b5162704f6df35250d40cebb7e57c5a0&chksm=f39a7beec4edf2f818c8fbd8f50b98630b6e537fd1111a7f9485ca99478d0bf077a57ea416f5
