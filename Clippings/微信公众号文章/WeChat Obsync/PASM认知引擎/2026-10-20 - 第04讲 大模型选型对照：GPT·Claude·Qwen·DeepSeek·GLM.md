---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY4MzQ2NzYzMw%3D%3D&mid=2247483737&idx=1&sn=c0aedf1b947c7bac70dcc3341eccb86d&chksm=f3b3f747c4c47e5165a891eb86419b4b373548be515470ae8a49fcec7266a8fcc2a515c1dad5"
title: "第04讲 大模型选型对照：GPT·Claude·Qwen·DeepSeek·GLM"
account: "PASM认知引擎"
published_at: "2026-10-20 10:13:43"
saved_at: "2026-12-29 10:14:50"
sync_id: "art_92accc4ffcf2499e971fa076c133d3f6"
parse_status: "ok"
---

# 第04讲 大模型选型对照：GPT·Claude·Qwen·DeepSeek·GLM

> 本讲目标：面对满屏模型名不再选择困难。给你一张"场景→模型"速查表和一个可落地的选型决策流程，并附 2026 年主流模型的定位与计费快照（价格会变动，记住方法论比记数字重要）。

## 一、通俗入口：选模型像选车

买车不看马力看"用途"：通勤买省油的两厢，跑长途买舒适轿车，拉货买皮卡。选大模型一模一样—— **没有"最好"的模型，只有"最适合你这个任务"的模型**。

很多人陷入两个极端：要么"无脑追新"，哪个版本号高用哪个，结果贵十倍、体验却没快多少；要么"一个模型打天下"，让一个中等模型硬扛从闲聊到复杂推理的所有活儿，效果稀烂。本讲教你用"用途分层法"把活儿分给对的模型。

## 二、原理拆解

### 2.1 五大家族定位（2026 快照）

| 家族 | 代表型号（2026 在售系列） | 强项定位 | 适合谁 |
| --- | --- | --- | --- |
| OpenAI GPT | GPT-5.x 系列 | 通用全能、生态成熟、工具链广 | 想"最省心"一把梭的团队 |
| Anthropic Claude | Claude Opus / Sonnet 系列 | 长文本、代码、遵循复杂指令、写作质感 | 重度编码、长文档、企业写作 |
| 阿里 Qwen（通义千问） | Qwen-Max / Plus / Turbo | 中文/多语性强、开源可自部署、性价比高 | 中文场景、私有化、出海多语 |
| DeepSeek | V3 / R1 系列 | 推理强、价格极低、开放权重 | 成本敏感、推理任务、自托管 |
| 智谱 GLM | GLM 系列（开源权重） | 中文知识、学术/政企合规、可自部署 | 政企、学术、需合规不出境 |

> 加餐：Google Gemini 系列以超长上下文（百万 token 级）和原生多模态见长，做"整本书 / 整个代码库"分析很强，可作为第六选择。

### 2.2 选型的四个维度

不要只看"谁更聪明"，要看这四个最实用的维度：

- 能力匹配 ：编码强？中文强？推理强？多模态？
- 上下文窗口 ：要一次喂进多少资料（千字 vs 百万字）？
- 成本 ：按 token 计费，输入 / 输出单价差异巨大（见 2.4）。
- 可控性 ：能否私有化、能否微调、数据是否出境。

### 2.3 场景→模型速查表

| 你的场景 | 首选 | 平替 / 省钱方案 |
| --- | --- | --- |
| 日常客服 / 闲聊问答 | GPT / Qwen-Plus | DeepSeek-V3（成本约 1/10） |
| 复杂编码 / 调试 | Claude Sonnet 级 | DeepSeek-V3（约 1/13 价） |
| 深度推理 / 数学证明 | Claude Opus 级 / DeepSeek-R1 | DeepSeek-R1（约 1/20 价） |
| 长文档 / 代码库分析 | Gemini（超长上下文） | GLM / Qwen 长窗口版 |
| 中文创作 / 公文 | Qwen / GLM | Qwen-Turbo |
| 私有化 / 不出境 | Qwen / DeepSeek / GLM（开源权重） | 自托管 |

### 2.4 价格快照（参考，务必以官方为准）

> ⚠️ 模型版本与单价每月都在变，下表为 2026 年大致**量级**（美元 / 百万 token，输入 / 输出），只用来建立"量级感"，落地前请查官方最新价。

| 模型（量级参考） | 输入 $/M | 输出 $/M | 备注 |
| --- | --- | --- | --- |
| 旗舰闭源（GPT / Claude 顶配） | 3–8 | 15–40 | 质量天花板，贵 |
| 通用闭源（GPT / Claude 中端） | 1–4 | 5–20 | 性价比主力 |
| 国产开源权重（DeepSeek / Qwen / GLM） | 0.3–1.5 | 0.5–4 | 极致性价比 |
| 超低价 Flash / Turbo 档 | 0.1–0.8 | 0.3–2 | 高并发简单任务 |

**关键认知**：输出 token 通常比输入贵 3–5 倍（生成比理解更难）。你的成本大头往往是"模型说的话"，而不是"你问的话"。

### 2.5 一个可复用的选型决策流

代码图表

![](附件资源/第04讲%20大模型选型对照：GPT·Claude·Qwen·DeepSeek·GLM/img_1.png)

## 三、动手实战：用最小调用打通五家

概念清楚后，我们用各家官方 SDK 各写一段最小调用（Python 3.11+），让你看清"换模型只是换 endpoint 和 key"。

**python**

```python
# 环境：Python 3.11+，分别 pip install openai anthropic
# 说明：以下为各家调用范式对照，需各自配置 API Key（环境变量）
# ---- OpenAI GPT ----
from openai import OpenAI
client = OpenAI()  # 读取环境变量 OPENAI_API_KEY
resp = client.chat.completions.create(
    model="gpt-5",  # 以官方在售型号为准
    messages=[{"role": "user", "content": "用一句话解释什么是AI智能体"}]
)
print(resp.choices[0].message.content)
# ---- Anthropic Claude ----
import anthropic
ac = anthropic.Anthropic()  # 读取 ANTHROPIC_API_KEY
r = ac.messages.create(
    model="claude-sonnet-4",  # 以官方在售型号为准
    max_tokens=512,
    messages=[{"role": "user", "content": "用一句话解释什么是AI智能体"}]
)
print(r.content[0].text)
# ---- 阿里 Qwen / 智谱 GLM / DeepSeek（均兼容 OpenAI 接口规范）----
# 三者仅改 base_url 与 model 名即可复用上面的 OpenAI 写法：
# Qwen:    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1", model="qwen-max"
# GLM:     base_url="https://open.bigmodel.cn/api/paas/v4",            model="glm-4"
# DeepSeek:base_url="https://api.deepseek.com/v1",                     model="deepseek-chat"
from openai import OpenAI as CompatClient
qwen = CompatClient(api_key="<你的Key>",
                    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1")
q = qwen.chat.completions.create(model="qwen-max",
    messages=[{"role": "user", "content": "用一句话解释什么是AI智能体"}])
print(q.choices[0].message.content)
```

> 进阶思路（后续模块九会深化）：生产环境别写死一家，做一个"模型路由层"——简单任务路由到便宜模型，复杂任务路由到强模型，成本能降数倍。本讲先建立认知。

## 四、避坑清单 + 小结

**三个常见坑**

- 盲目追新追贵 ——多数业务 80% 的调用用中等模型就够，把顶配留给真正难的任务，成本立省。
- 忽略输出单价 ——只盯输入价，结果输出占了 70% 费用；长生成任务尤其要算总账。
- 闭源依赖过深 ——数据合规或断供风险场景下，提前留好"开源权重可自部署"的退路（Qwen / DeepSeek / GLM）。

**本讲小结（三句话背下来）**

- 没有最好模型，只有最适合任务的模型；按"能力 / 上下文 / 成本 / 可控性"四维选。
- 五大家族各有定位：GPT 通用、Claude 编码写作、Qwen 中文开源、DeepSeek 性价比、GLM 政企合规。
- 价格月月变，记住方法论 + 预留自部署退路，比记数字重要。

**下讲预告**：第05讲《系统提示词进阶 + 函数调用本质》——把"怎么跟模型说话"讲透：角色 / 约束 / 格式三层系统提示词，以及让模型"动手"的函数调用到底是怎么运转的。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY4MzQ2NzYzMw%3D%3D&mid=2247483737&idx=1&sn=c0aedf1b947c7bac70dcc3341eccb86d&chksm=f3b3f747c4c47e5165a891eb86419b4b373548be515470ae8a49fcec7266a8fcc2a515c1dad5
