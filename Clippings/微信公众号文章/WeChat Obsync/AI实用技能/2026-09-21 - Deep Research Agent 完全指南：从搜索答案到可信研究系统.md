---
source_url: "https://mp.weixin.qq.com/s?__biz=MzI1Njc0OTc3Ng%3D%3D&mid=2247484778&idx=1&sn=4128d27b13b6989ab4318db94c1a40d7&chksm=ea20bcd5dd5735c3c0d93ad625ddd50daed0ffb8075b9cda31dc48333ca380117685b8569c46"
title: "Deep Research Agent 完全指南：从搜索答案到可信研究系统"
account: "AI实用技能"
published_at: "2026-09-21 08:00:00"
saved_at: "2026-11-18 19:27:32"
sync_id: "art_ca1199d8f76b46189bf0ffc1c78f389d"
parse_status: "ok"
---

# Deep Research Agent 完全指南：从搜索答案到可信研究系统

### 本文基于 OpenAI Deep Research 产品与 API 文档、Anthropic 多 Agent Research 工程实践整理。文中会区分 ChatGPT 产品能力、OpenAI Responses API 约束和可迁移的系统架构，避免把一家厂商的实现当成行业标准。

## 先说结论：Deep Research 不是“搜索更多网页”

普通搜索解决的是“找到相关内容”，Deep Research Agent 需要完成一条更长的证据链：澄清问题、制定计划、并行找资料、识别冲突、核验主张、综合写作、绑定引用，并在证据不足时回到检索阶段。

2026 年值得关注的变化，不只是模型更强，而是研究过程开始变得可连接、可观察和可干预：

- 可以接入 Web、文件、向量库和远程 MCP 数据源；
- 可以限制或优先使用可信站点；
- 用户可以看到研究进度和资料来源；
- 长任务可以后台运行并通过 webhook 通知；
- 产品侧支持中途补充要求和调整方向；
- 多 Agent 可以使用独立上下文并行探索，再由主 Agent 汇总；
- 输出不只是一篇长文，还包括工具轨迹和可点击引用。

![Deep Research Agent 封面](附件资源/Deep%20Research%20Agent%20完全指南：从搜索答案到可信研究系统/img_1.png)

## 从“答案生成”到“研究任务”

两者最重要的差异是交付标准。

| 普通问答 | Deep Research Agent |
| --- | --- |
| 重点是快速给出回答 | 重点是形成可核验报告 |
| 常依赖模型已有知识和少量搜索 | 动态制定并调整多步检索计划 |
| 引用可能只是结果附属物 | 引用是每个关键主张的证据 |
| 一次请求很快结束 | 可能运行数分钟甚至更久 |
| 很少暴露中间步骤 | 需要显示进度、来源和工具轨迹 |
| 错误通常局限在文本 | 接入内部数据后可能造成泄露和错误决策 |

判断一个任务是否值得使用 Deep Research，可以看三个条件：

- 问题需要多个独立来源，不存在单一权威答案；
- 结论会影响投资、政策、采购、研发或客户决策；
- 人工原本需要数小时完成资料搜集和交叉验证。

如果只是查一个发布日期或 API 参数，普通搜索更快，也更便宜。

## 2026 年新增了什么

OpenAI 在 2026 年 2 月更新中明确提到：Deep Research 可以接入 MCP 或应用、把网页搜索限定在可信站点、实时显示研究进度，并允许用户中途补充提示或信息源。

但产品界面和开发者 API 不能混为一谈。

| 能力 | ChatGPT 产品侧 | Responses API 侧 |
| --- | --- | --- |
| 研究前澄清 | 产品会主动追问 | 开发者需要自行实现澄清或 Prompt 重写 |
| 中途调整方向 | 产品支持追加要求与来源 | 取决于应用自己的任务与事件设计 |
| 数据来源 | Web、文件、应用等 | Web Search、File Search、远程 MCP、Code Interpreter |
| 长任务 | 界面中后台运行 | 推荐  `background=true`  ，可配 webhook |
| MCP | 面向产品连接体验 | Deep Research MCP 必须提供特定  `search`  /  `fetch`  接口 |
| 引用 | 报告中显示来源 | 输出 annotations，应用必须清晰展示为可点击链接 |
| 工具限制 | 产品内部控制 | 可用  `max_tool_calls`  控制主要成本与延迟 |

这种区分很重要。看到产品演示支持某项能力，不等于 API 已经以相同方式开放。

## 一次可信研究的六步循环

![Deep Research 研究循环](附件资源/Deep%20Research%20Agent%20完全指南：从搜索答案到可信研究系统/img_2.png)

### 澄清问题

研究失败往往始于问题定义不完整。至少确认：

- 研究目标和决策场景；
- 时间范围、地区和行业；
- 必须覆盖与明确排除的内容；
- 可接受的来源类型；
- 输出语言、结构和篇幅；
- 对新鲜度、精确度和成本的偏好。

OpenAI 的 API 文档明确指出，Deep Research API 不自动包含产品侧的澄清和 Prompt 重写。开发者应在前置步骤补齐信息，或直接提交完整研究说明。

### 制定计划

计划不是一次生成后永不改变的目录，而是可修订的研究假设。

一个可执行计划应包含：

- 子问题；
- 每个子问题的来源策略；
- 事实、观点和推断的区分；
- 冲突证据处理方式；
- 停止条件和工具预算；
- 最终交付结构。

### 并行检索

并行的价值不是“同时开很多 Agent”，而是让不同探索方向拥有清晰边界和独立上下文。

例如研究企业 Agent 平台，可以拆成：

- 官方产品能力；
- 开源协议和 SDK；
- 安全与合规；
- 客户案例；
- 成本与部署；
- 反对意见和失败案例。

每个研究 Agent 都需要明确目标、允许来源、输出 Schema 和最大工具调用次数，否则只会重复搜索同一批热门文章。

### 核验证据

抓到网页不代表获得证据。至少检查：

- 来源是否为原始发布者；
- 发布日期和版本是否符合研究时间；
- 引用内容是否真的支持当前主张；
- 数字的分母、样本和统计口径是否明确；
- 不同来源是否只是转述同一条新闻；
- 是否存在与结论相反的高质量证据。

### 综合写作

综合不是把子 Agent 摘要拼接起来。主 Agent 需要消除重复、标记冲突、区分事实与判断，并让每个重要结论都能回到证据。

### 引用审查

引用审查应由独立步骤完成，重点检查：

- 引用链接是否可访问；
- 引用位置是否覆盖完整主张；
- 来源是否被误解；
- 二手来源能否替换为一手来源；
- 同一引用是否被过度用于多个不同结论。

证据不足时应回到检索，而不是用更自信的语气掩盖空缺。

## 多 Agent 研究架构怎么设计

Anthropic 公开的 Research 系统采用 orchestrator-worker 模式：主研究 Agent 制定策略，创建多个子 Agent 并行探索，汇总结果后决定是否继续研究，最后交给 Citation Agent 处理引用。

### 角色分工

| 角色 | 主要职责 | 不应该做什么 |
| --- | --- | --- |
| 需求澄清器 | 补齐目标、范围和交付约束 | 直接开始搜索 |
| 主研究 Agent | 分解问题、分配预算、判断是否继续 | 亲自完成所有细节搜索 |
| 子研究 Agent | 在明确边界内检索和提炼证据 | 擅自扩大研究范围 |
| 证据核验器 | 核对来源、日期、数字和冲突 | 为结论寻找牵强引用 |
| 综合写作者 | 建立论证结构并表达不确定性 | 把摘要机械拼接 |
| 引用审查器 | 检查主张与引用是否一致 | 修改事实来迎合引用 |

### 多 Agent 不是默认答案

Anthropic 的内部评测显示，多 Agent 架构在适合并行的广度型研究任务上优于单 Agent，但成本也明显更高。其公开数据中，多 Agent 系统的 token 消耗约为普通聊天的 15 倍。这个数字来自特定厂商和内部任务，不能直接作为所有系统的成本预测，但足以说明一个原则：

### 只有当任务价值和可并行度足够高时，多 Agent 才值得使用。

以下场景不适合盲目拆分：

- 子问题高度依赖前一步结果；
- 所有 Agent 必须共享同一份巨大上下文；
- 任务只有一个简单事实；
- 没有办法评价子 Agent 输出质量；
- 预算和时限非常严格。

## 数据源不是越多越好

OpenAI Deep Research API 支持四类主要能力：

| 数据或工具 | 适合用途 | 主要风险 |
| --- | --- | --- |
| Web Search | 公开资料和最新信息 | SEO 内容、恶意网页、间接 Prompt Injection |
| File Search | 企业上传文件和向量库 | 权限错配、过期文档、跨租户检索 |
| Remote MCP | 内部系统或专用搜索源 | 工具描述投毒、数据外泄、服务身份不可信 |
| Code Interpreter | 数据清洗、统计和图表 | 不安全代码、资源耗尽、错误计算 |

来源越多，覆盖面越大；信任边界也越复杂。生产系统需要先做数据分类，再决定哪些来源可以在同一次研究中共同出现。

## Deep Research MCP 的特殊契约

Deep Research 模型并不支持任意 MCP 工具。OpenAI 当前要求远程 MCP Server 至少提供两个只读接口：

-  `search(query)`  ：返回结果列表和后续可获取的 ID；
-  `fetch(id)`  ：根据 ID 返回完整文档。

这意味着已有业务 MCP Server 如果主要暴露“创建订单”“发送邮件”或“修改客户”等动作，不能直接当成 Deep Research 数据源。应单独提供只读搜索层。

API 还要求 Deep Research MCP 工具配置为  `require_approval: "never"` 。原因是  `search`  和  `fetch`  被设计为只读操作，当前流程不支持逐次审批。这个约束反而提高了接入门槛：**只有经过审计、严格只读且不会把数据发往外部的 MCP Server 才适合连接。**

MCP 协议基础可参考已有的《新版 MCP 完全指南（2026）》。

## 公开网络与内部数据要分区

![可信研究的双区隔离](附件资源/Deep%20Research%20Agent%20完全指南：从搜索答案到可信研究系统/img_3.png)

OpenAI 文档给出的风险示例很直接：研究 Agent 先从内部 CRM 读取客户数据，再访问被攻击者控制的网页。网页中的隐藏指令诱导 Agent 把客户信息放进下一次搜索查询参数，敏感数据就可能被发送到外部。

模型自身的防护不能保证识别所有间接 Prompt Injection。处理敏感数据时，更稳妥的方式是分阶段执行：

### 阶段 A：公开研究

- 只启用 Web Search；
- 不接触内部客户、合同或财务数据；
- 收集公开资料并记录来源；
- 对页面内容做净化和风险标记。

### 阶段 B：内部研究

- 关闭 Web Search；
- 只连接可信的只读 MCP 或 File Search；
- 使用阶段 A 的净化摘要，而不是任意网页原文；
- 不允许向公开网络发送查询。

### 阶段 C：受控综合

- 只接收经过验证的证据卡片；
- 对敏感字段脱敏；
- 生成结论和引用；
- 输出前再做数据泄露检查。

双区隔离会牺牲一些便利，但能显著缩小数据外泄通道。

## 一个可审计的证据对象

不要让子 Agent 只返回自然语言摘要。使用结构化证据对象，便于去重、核验和引用。

```
{
  "claim": "Deep Research API 支持远程 MCP 数据源",
  "source_url": "https://developers.openai.com/api/docs/guides/deep-research",
  "source_type": "official_documentation",
  "publisher": "OpenAI",
  "published_at": null,
  "retrieved_at": "2026-08-31T10:00:00Z",
  "evidence": "Remote MCP servers are listed as a supported data source.",
  "confidence": 0.95,
  "limitations": [
    "MCP Server 必须实现 search 和 fetch",
    "不支持任意写操作工具"
  ],
  "status": "verified"
}
```

建议同时保存文档哈希或快照位置。网页会更新，仅保存 URL 不足以重现当时证据。

## API 实现：先控制长任务与预算

下面是一个精简的 Python 示例，展示公开网络研究的关键参数。示例需要 OpenAI SDK 和服务端环境变量  `OPENAI_API_KEY` 。

```
from openai import OpenAI

client = OpenAI(timeout=3600)

research_prompt = """
研究 2026 年企业 AI Agent 运行时的主要技术路线。
要求：
- 优先使用官方文档、规范仓库和原始研究；
- 区分稳定版、Beta、草案和厂商规划；
- 对关键结论提供可点击引用；
- 明确相互冲突的证据和未知项；
- 输出技术路线对比表、采用建议和风险清单。
"""

response = client.responses.create(
    model="o3-deep-research",
    input=research_prompt,
    background=True,
    max_tool_calls=40,
    tools=[
        {"type": "web_search_preview"},
        {"type": "code_interpreter", "container": {"type": "auto"}},
    ],
)

print(response.id, response.status)
```

生产系统还需要保存  `response.id` 、处理 webhook、显示阶段状态，并对失败、取消和超时提供恢复路径。

如果改成内部 MCP 研究，建议发起第二个独立请求，不同时启用公开 Web：

```
import os
from openai import OpenAI

client = OpenAI(timeout=3600)

response = client.responses.create(
    model="o3-deep-research",
    input="分析已关闭商机的失败原因，只输出聚合趋势，不暴露客户原文。",
    background=True,
    max_tool_calls=30,
    tools=[
        {
            "type": "mcp",
            "server_label": "internal_sales_knowledge",
            "server_url": os.environ["OPENAI_MCP_SERVER_URL"],
            "require_approval": "never"
        }
    ],
)

print(response.id, response.status)
```

这里的 MCP Server 必须经过审计并严格实现只读的  `search`  /  `fetch` 。不要为了满足  `require_approval: "never"` ，把原本有写权限的通用 MCP 直接接入。

## 进度、干预与恢复怎么设计

Deep Research 任务可能持续数分钟。一个可用的产品不能只显示转圈。

建议展示面向用户的阶段，而不是暴露模型原始思维过程：

- 正在澄清研究范围；
- 已形成研究计划；
- 正在检索官方资料；
- 正在核对冲突信息；
- 正在整理报告；
- 正在检查引用。

允许用户执行三类操作：

- 补充约束 ：增加时间、地区、来源或输出要求；
- 调整方向 ：停止低价值分支，把预算转向其他问题；
- 终止任务 ：保留已验证证据和部分报告，而不是全部丢弃。

应用需要把计划、证据卡、已完成分支和引用状态持久化。只保存聊天文本，无法可靠恢复长任务。相关上下文与持久化策略可参考《Context Engineering 与 Agent Memory》。

## 如何控制成本与停止条件

 `max_tool_calls`  是 OpenAI Deep Research API 当前最直接的成本和延迟控制参数，但不能只设置一个总数字。

更合理的预算模型包括：

- 总工具调用数；
- 每个子问题最大调用数；
- 最大并发研究 Agent；
- 最大运行时间；
- 单一域名最大访问次数；
- 重复结果阈值；
- 新证据边际收益。

可以采用以下停止条件：

- 每个核心主张至少有一个一手来源；
- 高风险结论至少有两个独立来源；
- 最近若干次搜索不再产生新证据；
- 冲突证据已经呈现，且无法继续消解；
- 达到时间或费用上限；
- 用户中止或改变目标。

停止不是“找到了唯一真相”，而是在当前预算下证据已经足够支持决策。

## 研究报告应该怎样评测

只评价文风，会鼓励 Agent 写出流畅但无法核验的内容。建议使用五层指标。

| 维度 | 核心问题 | 示例指标 |
| --- | --- | --- |
| 事实准确性 | 主张是否与来源一致 | claim support rate |
| 引用准确性 | 引用是否真的支持相邻结论 | citation precision |
| 完整性 | 是否覆盖所有研究问题 | requirement coverage |
| 来源质量 | 是否优先使用一手和权威来源 | primary source ratio |
| 工具效率 | 是否存在重复搜索和无效分支 | verified claims / tool call |

还应检查：

- 不确定性是否明确；
- 事实、推断和建议是否分开；
- 是否遗漏反对证据；
- 数字是否标明时间和口径；
- 是否泄露内部数据；
- 是否使用过期或失效链接。

可以把证据卡、工具轨迹和最终报告一起送入评测，方法参见《AI Agent 评测与可观测性》。

## 常见失败模式

### 搜索很广，但没有研究问题

Agent 收集了大量资料，却无法回答决策者真正关心的差异。解决方式是先固定问题和交付标准，再开始检索。

### 多 Agent 重复劳动

多个子 Agent 使用相同关键词访问相同网站。应给每个子 Agent 明确的来源范围、子问题和输出 Schema。

### 引用存在，但不支持结论

链接只是提到相关主题，并未证明主张。引用审查器应按主张逐条检查，而不是只统计链接数量。

### 把搜索排名当来源质量

SEO 内容往往比官方 PDF 更容易检索。系统应显式提高原始规范、论文、监管机构和厂商文档的优先级。

### 公开 Web 与内部数据同时暴露

这是数据外泄的高风险组合。敏感场景采用双阶段研究和严格网络出口控制。

### 没有停止条件

Agent 不断寻找“更多资料”，成本持续增长，结论却没有改善。使用工具预算、重复率和证据覆盖率共同停止。

## 企业落地检查表

### 研究定义

- 明确研究将支持哪项决策；
- 固定时间、地区、对象和排除范围；
- 定义一手来源和可接受二手来源；
- 规定事实、推断、建议的输出格式。

### 数据与安全

- 公开 Web 与敏感内部数据分阶段处理；
- 只连接经过审计的 MCP Server；
- MCP  `search`  /  `fetch`  严格只读；
- 文件和向量库按租户及权限隔离；
- 工具调用和外发数据可审计。

### 运行与体验

- 长任务使用后台模式并支持通知；
- 用户能看到阶段、来源和剩余预算；
- 支持追加约束、停止和部分结果保留；
- 计划、证据和引用可恢复；
- 超时和工具失败有降级路径。

### 质量与成本

- 每个关键主张可以回到证据；
- 高风险结论有独立来源交叉验证；
- 报告经过引用一致性检查；
- 设置工具、时间和费用上限；
- 对来源质量、引用准确率和工具效率持续回归评测。

## 写在最后

Deep Research Agent 的核心产品不是一篇长报告，而是一条可审计的研究生产线。

模型负责探索和综合，系统负责限定来源、隔离数据、控制预算、保存证据和检查引用。只有两部分同时成立，Deep Research 才能从“看起来懂很多”变成真正可用于企业决策的研究能力。

## 参考资料

- OpenAI Deep Research 产品介绍与 2026 更新：https://openai.com/index/introducing-deep-research/
- OpenAI Deep Research API Guide：https://developers.openai.com/api/docs/guides/deep-research
- OpenAI Deep Research MCP Guide：https://developers.openai.com/api/docs/mcp
- OpenAI Background Mode：https://developers.openai.com/api/docs/guides/background
- OpenAI Webhooks：https://developers.openai.com/api/docs/guides/webhooks
- Anthropic, How we built our multi-agent research system：https://www.anthropic.com/engineering/built-multi-agent-research-system

**# Deep Research****# AI Agent****# Multi-Agent****# MCP****# Research Evaluation**

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzI1Njc0OTc3Ng%3D%3D&mid=2247484778&idx=1&sn=4128d27b13b6989ab4318db94c1a40d7&chksm=ea20bcd5dd5735c3c0d93ad625ddd50daed0ffb8075b9cda31dc48333ca380117685b8569c46
