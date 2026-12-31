---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY4MzQ2NzYzMw%3D%3D&mid=2247483833&idx=1&sn=ae2706281a2f27e49829a06d7185dc67&chksm=f3b3f7a7c4c47eb168f0fde3d9147f78a5bf8b2e496d0799eaadec4ec38586330c53d00c5bb5"
title: "第11讲 多智能体框架实战：CrewAI / AutoGen / AgentScope 对比——把低代码里“画“出来的团队，翻译成代码"
account: "PASM认知引擎"
published_at: "2026-11-05 10:26:23"
saved_at: "2026-12-30 00:13:53"
sync_id: "art_c9fa58b9592c4817bf0ca8c067f7eba5"
parse_status: "ok"
---

# 第11讲 多智能体框架实战：CrewAI / AutoGen / AgentScope 对比——把低代码里“画“出来的团队，翻译成代码

> 本讲承接第10讲《多智能体协同：低代码编排入门》，把在扣子/Dify 画布上画出来的"调研 + 成稿"小队落成真正的 Python 代码；并回扣第07讲（扣子架构）、第09讲（Manus 的规划—执行—反思循环）。参考《从0到1搭建AI智能体》（廖显东，机械工业出版社，2026）、《手把手教你搭建自己的AI智能体》与《AI智能体实战：一人公司（OPC）从0到1落地手册》。
> 读完你能带走三件事：① 一个心智模型——任何多智能体框架拆开都是"角色、消息、终止"三件套；② 同一支团队在 CrewAI / AutoGen / AgentScope 里的三份可运行代码；③ 一份不踩坑的选型决策表。

## 一、引子·为什么：低代码画得出团队，画不进你的产品

第10讲结束，你已经能在扣子和 Dify 里拖出一支"调研员 + 写手"小队，跑通第一篇科普文。成就感是真的，但接下来几周，你会依次撞上三堵墙——每一堵都指向同一个结论：**低代码负责"验证思路"，代码负责"装进产品"**。

第一堵墙叫**平台锁定**。你的 bot 长在扣子的服务器里：人设是平台配置、知识库是平台存储、运行日志在平台后台。客户说"我们要私有部署，数据不出内网"，你只能两手一摊。第07讲拆扣子架构时我们说过，低代码平台把"编排"做成了产品，代价就是把"你的资产"变成了"平台的配置"。

第二堵墙叫**表达力天花板**。画布擅长表达"固定的流水线"，但真实业务里全是意外：检索结果少于 3 条要触发补充检索（第10讲 Dify 那个 IF/ELSE 就是雏形）、模型输出解析失败要自动重试、两个智能体结论冲突时要有仲裁规则、任务失败要能降级到人工。这些逻辑用拖拽节点表达，图会乱成一锅粥；用二十行 Python，清清楚楚。

第三堵墙叫**工程化缺失**。你的团队没法做 code review——因为"团队"是一堆平台配置而不是代码；没法写单元测试——因为没人能  `import`  一个画布；没法做 CI——因为每次改 prompt 都是线上手改。第08讲我们立过"配置即代码（Configuration as Code）"的规矩，多智能体时代这条准则只会更重要。

作者开发 **OPC 一人公司平台**时，这三堵墙是一起撞上的。OPC 的画布（WebGL + DAG）上，每个智能体节点的"执行体"最初只有平台内置的几种。当我们想开放给第三方开发者、想让你把自己写的 Python 智能体挂上画布时，必须先回答一个架构问题：**画布和节点之间，到底交换什么？** 我们最后抽象出的答案，就是本讲的主角——"角色、消息、终止"三件套。有趣的是，后来把这套抽象和 CrewAI、AutoGen、AgentScope 逐一对照，发现业界摸到了同一块石头：**框架之争全是表面，底层原语就这三样。**

所以本讲的路线是：先建立三件套的心智模型（第二节），再用同一支"调研 + 成稿"小队把三大框架各跑一遍（第三节），最后给一份避坑清单和选型决策（第四节）。廖显东在《从0到1搭建AI智能体》里有一句判断，本讲会反复验证它：**"编排原语比框架本身更重要——抓住原语，换框架只是换语法。"**

## 二、原理·深入：扒开任何框架，都是同一副骨架

### 2.1 三件套：角色、消息、终止

**第一件：角色定义（Role）。** 每个智能体上岗前要有一份"岗位说明书"：你是谁（role/name）、你要什么（goal/sys_prompt）、你懂什么背景（backstory）、你能调用什么工具（tools）、你能不能指挥别人（allow_delegation）。CrewAI 的  `Agent(role=..., goal=..., backstory=...)` 、AutoGen 的  `AssistantAgent(system_message=...)` 、AgentScope 的  `DialogAgent(sys_prompt=...)` ，写法不同，DNA 相同。作者在《AI智能体实战：一人公司（OPC）从0到1落地手册》里把这类岗位说明书称为"数字员工 JD"—— **判断一个多智能体系统靠不靠谱，先翻它的 JD，而不是先看模型**。第10讲避坑清单第 6 条"伪协同"（多个 bot 干同一件事），病根全在 JD 没写清。

**第二件：消息传递（Message）。** 角色之间怎么传话，决定了系统的结构。粗分两种：

- 对话流 ：A 说一段自然语言，B 接着这段自然语言往下想。灵活，但上下文会滚雪球——AutoGen 的群聊就是典型。

- 字段流 ：A 交出一份结构化产出（JSON/YAML），B 只消费自己需要的字段。稳定、省 token、可测试——CrewAI 的"任务输出作为下一个任务的上下文"、Dify Workflow 的变量传递（第10讲），都是字段流。

第10讲我们讲过"节点间传的是消息，不是记忆"，那是在画布上；到了代码里，这条准则变成：**给消息定契约（字段名、类型、缺失时怎么办），比给 prompt 雕花重要得多。**

**第三件：终止与仲裁（Termination & Arbitration）。** 多智能体系统最常见的死法不是"不会干"，而是"停不下来"：两个 bot 互相挑刺，对话滚到 50 轮，token 账单吓死人。所以每个团队都要显式回答两个问题：**什么时候算干完（终止条件）？谁说了算（仲裁者）？** AutoGen 把终止条件做成了可组合的一等公民（ `TextMentionTermination("APPROVED") | MaxMessageTermination(8)` ——"编辑批准"或"最多 8 条消息"，满足任一即停）；CrewAI 的答案是主管 agent 审查输出；AgentScope 则把控制权完全交给你写的 Python 循环。

记住这三件套，三大框架的文档你会越读越薄。

### 2.2 第10讲的三种范式，落到代码里长什么样

第10讲给出了主管、辩论、流水线三种编排范式，它们和框架原语的对应关系如下（这张表建议收藏）：

| 第10讲范式 | CrewAI | AutoGen 0.4（agentchat） | AgentScope 0.x |
| --- | --- | --- | --- |
| 流水线 |  `Process.sequential`  +  `Task(context=[...])`  |  `RoundRobinGroupChat`  （固定轮流） |  `sequential_pipeline([...])`  |
| 主管/调度 |  `Process.hierarchical`  +  `manager_llm`  /  `manager_agent`  |  `SelectorGroupChat`  （LLM 选下一个发言者） | 手写路由 / 自定义 Agent |
| 辩论/群聊 | 多轮 Task + 互评任务 |  `RoundRobinGroupChat`  + 文本终止词 |  `msghub`  广播 + 管道 |

看出来了吗：**范式是内容，框架只是语法**。第10讲你在 Dify 画布里拖的"知识检索 → 调研员 → IF/ELSE → 写手"，换成 CrewAI 就是四个 Task 串成 sequential，换成 AutoGen 就是 RoundRobin + 终止条件，换成 AgentScope 就是  `sequential_pipeline` 。

### 2.3 三大框架定位对比

| 维度 | CrewAI | AutoGen | AgentScope |
| --- | --- | --- | --- |
| 出身 | 社区项目（João Moura 发起） | 微软研究院 | 阿里 ModelScope 团队 |
| 抽象层级 | 最高：角色 + 任务，胶水代码最少 | 最低最灵活：对话即协议 | 中等：消息驱动 + 管道函数 |
| 编排控制 |  `Process`  枚举（sequential / hierarchical） | Team 类 + 可组合终止条件 | 手写循环 / 管道 / msghub |
| 消息格式 | 任务产出（含  `expected_output`  约束） | 类型化消息（TextMessage 等） |  `Msg(name, content, role)`  |
| 上手成本 | 低（半天出活） | 中（要理解异步与消息模型） | 中 |
| 生态延伸 | CrewAI Enterprise / AMP | autogen-core / agentchat / ext 三件套，能力正向 Microsoft Agent Framework 演进 | agentscope-studio、ReMe 记忆、OpenJudge 评测、多语言 SDK（Java/TS/Go） |
| 最适合 | 快速验证"团队分工"型产品 | 精细控制流、人机协同、代码执行沙箱 | 深度定制信息流，后续接评测/微调 |

一个必须说清的背景：**AutoGen 正在经历从 0.2（pyautogen）到 0.4（autogen-agentchat 等拆分包）的大版本分裂**。所以本讲 AutoGen 代码全部基于 0.4 的  `autogen-agentchat` ，旧教程里的  `autogen.AssistantAgent`  写法不要混用——这是本讲最大的一个坑，第四节还会展开。

### 2.4 独家视角：选框架，本质是选"消息协议的结构化程度"

三个框架都有消息总线，但"消息"的结构化程度是一条光谱，这决定了你的系统能走多远：

- 最松：纯自然语言对话流（AutoGen 群聊）——灵活、难复现；

- 中间：任务产出 + 期望输出约束（CrewAI）——有契约，但契约是写给模型看的 prompt；

- 最紧：显式字段/断言（OPC 画布的节点契约、PASM 的事实层）——给程序和模型共同遵守。

作者自研的 **PASM 认知引擎**把多智能体协同放在"共享事实层"上：智能体之间交换的不是"一段话"，而是"一条可验证的结构化断言"，配合记忆路由决定谁能看到哪部分事实（第09讲已铺垫过这套设计）。这比任何框架的消息总线都更"紧"，代价是接入时多做一层建模。OPC 平台则把这条光谱做成了产品选项：画布节点间传字段（紧），节点内部用自然语言驱动模型（松），两者在节点边界上转换。

**这条光谱就是你的选型依据**：Demo 阶段往松的选（快），生产阶段往紧的选（稳），中间用"节点边界"过渡。这正是第10讲"主体 DAG 保稳定、关键分支主管节点保灵活"的代码级翻版。《手把手教你搭建自己的AI智能体》提醒过"框架是杠杆不是枷锁"，本讲补上后半句：**杠杆的支点，就是你选的消息协议结构化程度。**

## 三、实战·可运行：同一支小队，三个框架各跑一遍

案例统一为第10讲那个：输入一个主题，产出"调研观点清单 + 1500 字科普文"。

### 3.0 环境约定

- Python 3.10+，先建虚拟环境：  `python -m venv .venv && source .venv/bin/activate`  （Windows 用  `.venv\Scripts\activate`  ）。

- 模型统一走 OpenAI 兼容端点 （呼应第04讲选型）：DeepSeek、Qwen、GLM 均可，换掉  `base_url`  和  `api_key`  即可，代码主体不动。

- API Key 一律走环境变量， 不要硬编码进代码 ——这是第08讲"配置即代码"的底线。

### 3.1 CrewAI：半小时出一支团队

```nginx
pip install crewai
```

```python
# crew_team.py
import os
from crewai import Agent, Task, Crew, Process
# 三个智能体 = 三份"数字员工 JD"
researcher = Agent(
    role="行业研究员",
    goal="围绕主题调研并输出结构化观点清单",
    backstory="你做了十年产业研究，只引用可追溯的来源，不编造数据",
    allow_delegation=False,      # 专精者不指挥别人
    verbose=True,
)
writer = Agent(
    role="专栏写手",
    goal="把调研要点写成 1500 字通俗科普文",
    backstory="你擅长把专业内容讲给小白听，开场必用一个反直觉事实",
    allow_delegation=False,
    verbose=True,
)
editor = Agent(
    role="审稿编辑",
    goal="核查成稿：观点有来源、无夸大、结尾有行动建议",
    backstory="你是苛刻的老编辑，专抓逻辑漏洞和词不达意",
    allow_delegation=False,
    verbose=True,
)
# 三个任务：注意 context 参数——这就是"字段流"交接
research_task = Task(
    description="调研主题：{topic}。输出 5-8 条观点，每条含：观点 / 来源类型 / 适用边界。",
    expected_output="Markdown 观点清单",
    agent=researcher,
)
write_task = Task(
    description="基于调研要点写一篇 1500 字科普文，禁止编造来源。",
    expected_output="结构完整的科普文",
    agent=writer,
    context=[research_task],     # 只把调研产出喂给写手，不喂它的内部过程
)
review_task = Task(
    description="审读成稿。不达标就列出具体修改意见；达标就只输出 APPROVED。",
    expected_output="修改意见列表，或 APPROVED",
    agent=editor,
    context=[research_task, write_task],
)
crew = Crew(
    agents=[researcher, writer, editor],
    tasks=[research_task, write_task, review_task],
    process=Process.sequential,   # 流水线范式（第10讲范式 C）
    verbose=True,
)
result = crew.kickoff(inputs={"topic": "AI智能体在中小企业的落地"})
print(result)
```

跑起来你会看到三个角色依次上岗， `context`  参数保证写手只消费调研清单、不消化调研员的"内心活动"——第10讲说的"记忆隔离"，在 CrewAI 里就是这一行。

**换成主管模式只要三行**（第10讲范式 A）：

```makefile
crew = Crew(
    agents=[researcher, writer, editor],
    tasks=[research_task, write_task, review_task],
    process=Process.hierarchical,   # 主管模式
    manager_llm="gpt-4o-mini",      # 主管自己的模型；也可用 manager_agent=... 指定自定义主管
)
```

注意： `Process.hierarchical`  必须指定  `manager_llm`  或  `manager_agent` ，否则构建 Crew 就会报错。主管模式下任务不再预分配给具体 agent，而是由主管按"能力"动态派活——灵活了，但主管每次派活都要读全部上下文，成本和延迟都会涨（第四节细说）。

国产模型接入：CrewAI 底层走 LiteLLM，接入 DeepSeek 这类 OpenAI 兼容服务时，模型名与  `base_url`  的具体写法以 CrewAI 与 LiteLLM 官方文档为准（不同版本有调整），核心就是三个参数：模型名、base_url、api_key。

### 3.2 AutoGen 0.4：把"对话"当协议

```nginx
pip install "autogen-agentchat" "autogen-ext[openai]"
```

```python
# autogen_team.py
import asyncio
import os
from autogen_agentchat.agents import AssistantAgent
from autogen_agentchat.teams import RoundRobinGroupChat, SelectorGroupChat
from autogen_agentchat.conditions import TextMentionTermination, MaxMessageTermination
from autogen_ext.models.openai import OpenAIChatCompletionClient
model_client = OpenAIChatCompletionClient(
    model="deepseek-chat",                    # 换模型只改这里
    base_url="https://api.deepseek.com/v1",    # OpenAI 兼容端点
    api_key=os.environ["DEEPSEEK_API_KEY"],
)
researcher = AssistantAgent(
    name="researcher",
    model_client=model_client,
    system_message=(
        "你是行业研究员。围绕主题输出 5-8 条观点，"
        "每条含观点/来源类型/适用边界，用 Markdown 列表。"
        "完成后发送消息：RESEARCH_DONE"
    ),
)
writer = AssistantAgent(
    name="writer",
    model_client=model_client,
    system_message=(
        "你是专栏写手。基于调研清单写 1500 字科普文，"
        "禁止编造来源。完成后发送：WRITE_DONE"
    ),
)
editor = AssistantAgent(
    name="editor",
    model_client=model_client,
    system_message=(
        "你是审稿编辑。成稿达标就只回复 APPROVED；"
        "不达标就列出具体修改意见。"
    ),
)
# 终止条件：语义信号（APPROVED）+ 硬上限（8 条消息）双保险
termination = TextMentionTermination("APPROVED") | MaxMessageTermination(8)
async def main() -> None:
    # 流水线范式：三人轮流发言
    team = RoundRobinGroupChat(
        [researcher, writer, editor],
        termination_condition=termination,
    )
    result = await team.run(task="调研并撰写：AI智能体在中小企业的落地")
    for m in result.messages:
        print(f"[{m.source}] {str(m.content)[:120]}")
    await model_client.close()
asyncio.run(main())
```

注意三个工程细节，全是 AutoGen 的"原语味"：

- 终止条件必须组合 ：纯语义词（APPROVED）可能永远等不到，纯条数上限可能误杀好活。  `|`  是"或"——任一满足即停。

- 谁当"仲裁者"是显式的 ：上面 RoundRobin 没有仲裁者，三人顺序轮流转。要"谁来干活由模型决定"，换  `SelectorGroupChat`  ：

```swift
team = SelectorGroupChat(
    participants=[researcher, writer, editor],
    model_client=model_client,      # 选择发言者本身也是一次模型调用
    termination_condition=termination,
    selector_prompt=(
        "根据对话状态选择下一个发言者：\n"
        "- 还没有调研结论，选 researcher\n"
        "- 已有调研结论但未成稿，选 writer\n"
        "- 已成稿待审，选 editor\n"
        "只返回发言者名字。"
    ),
)
```

这就是第10讲范式 A（主管模式）的 AutoGen 形态——主管不是一个"角色"，而是每次发言前的一次"选人调用"。看清这一点，你就能回答第10讲结尾留的问题："主管模式和群聊模式怎么选"—— **要控制权清晰、可审计，选 RoundRobin 写死顺序；要动态应变、接受额外调用成本，选 SelectorGroupChat。**

- 旧版警告： 如果你搜到  `autogen.AssistantAgent`  、  `user_proxy.initiate_chat(...)`  、  `GroupChatManager`  这类写法，那是 0.2 时代的  `pyautogen`  ，和本文 0.4 的  `autogen-agentchat`  互不兼容 。看教程先看日期和包名。

### 3.3 AgentScope：消息驱动的"乐高"

```nginx
pip install agentscope
```

```python
# agentscope_team.py
import os
import agentscope
from agentscope.agents import DialogAgent
from agentscope.message import Msg
from agentscope.pipelines import sequential_pipeline
agentscope.init(
    model_configs=[
        {
            "config_name": "qwen",
            "model_type": "dashscope_chat",     # 通义千问
            "model_name": "qwen-max",
            "api_key": os.environ["DASHSCOPE_API_KEY"],
        }
    ],
)
researcher = DialogAgent(
    name="Researcher",
    model_config_name="qwen",
    sys_prompt="你是行业研究员，只输出可追溯的观点清单（Markdown）。",
)
writer = DialogAgent(
    name="Writer",
    model_config_name="qwen",
    sys_prompt="你是专栏写手，把调研清单写成 1500 字通俗科普文。",
)
# 一条 Msg 就是岗位间的"交接单"
msg = Msg(
    name="user",
    content="调研并撰写：AI智能体在中小企业的落地",
    role="user",
)
# 流水线：researcher 的回复直接成为 writer 的输入
final = sequential_pipeline([researcher, writer], x=msg)
print(final.content)
```

AgentScope 的特色在 **msghub（消息中心）**——把多个智能体拉进一个"聊天室"，公告消息广播给所有参与者，适合第10讲范式 B（辩论）：

```python
from agentscope import msghub
optimist = DialogAgent(name="乐观派", model_config_name="qwen",
                       sys_prompt="你从机会视角评估这个创业点子。")
realist = DialogAgent(name="风控派", model_config_name="qwen",
                      sys_prompt="你专挑风险，指出最致命的三个问题。")
with msghub(
    participants=[optimist, realist],
    announcement=Msg("user", "评估点子：面向餐饮小店主的AI记账SaaS", "user"),
) as hub:
    sequential_pipeline([optimist, realist], x=None)   # 先乐观、后风控，各一轮
```

**版本提醒**：以上是 AgentScope 0.x 的 API。2.0 起部分 import 路径与初始化签名有调整（如  `agentscope.agent`  模块、 `project`  参数），并新增 ReMe 记忆、OpenJudge 评测等组件。生产项目务必锁定版本号（如  `agentscope==0.1.6` ），对照你安装版本的官方文档微调—— **同一份代码跨大版本跑不通，是常态不是事故**。

### 3.4 把小队接进你的 API

框架跑通只是起点，真正的价值是**嵌进产品**。用 FastAPI 包一层（CrewAI 版）：

```python
# main.py
from fastapi import FastAPI
from pydantic import BaseModel
from crew_team import crew          # 复用 3.1 的 crew 对象
app = FastAPI()
class TopicIn(BaseModel):
    topic: str
@app.post("/api/research-article")
def run_team(body: TopicIn):
    # CrewAI.kickoff 是同步方法，def 端点会自动进线程池，不阻塞事件循环
    result = crew.kickoff(inputs={"topic": body.topic})
    return {"article": str(result)}
```

```apache
pip install fastapi uvicorn
uvicorn main:app --port 8000
```

```apache
curl -X POST http://127.0.0.1:8000/api/research-article \
  -H "Content-Type: application/json" \
  -d '{"topic": "AI智能体在中小企业的落地"}'
```

到这一步，"低代码平台里的 bot"就变成了"你自己服务里的一个端点"——私有部署、计费、限流、鉴权，全都回到你手里。这也是 OPC 平台把智能体节点标准化成"输入字段 → 输出字段"的根本原因：**只有字段可编程，业务才可组装。**

### 3.5 跑起来什么样，花多少钱

以 DeepSeek-chat、同一主题、三人小队为例（**以下数字为量级示意，以你本地实测为准**）：

| 观察项 | CrewAI sequential | AutoGen RoundRobin | AgentScope pipeline |
| --- | --- | --- | --- |
| 模型调用次数（示意） | 3 次（每任务一次） | 3–8 次（看终止早晚） | 2–3 次 |
| 单次任务 token 量级（示意） | 中（context 受控） | 中高（历史全量传递） | 低（字段交接） |
| 过程可观测性 | verbose 日志 | 逐条 message 可打印 | 日志 + agentscope-studio |
| 代码行数（示意） | 约 50 行 | 约 60 行 | 约 40 行 |

三条经验：① 调用次数和"交接粒度"成反比——字段交接越干净，模型翻旧账越少；② RoundRobin 的历史是全量传递的，人多轮多时 token 涨得最快， `MaxMessageTermination`  就是你钱包的保险丝；③ 三个框架都支持流式/逐条观察，调试期务必打开，**能看见"谁在想什么"比跑通更重要**——这也是第14讲"可观测"主题的预演。

## 四、避坑·衔接：从"跑通"到"敢上线"

七个坑，按踩到的概率排序：

- 版本断裂（最高发） 。AutoGen 0.2→0.4、AgentScope 0.x→2.0、CrewAI 大版本之间均有破坏性变更。对策：  `requirements.txt`  锁死版本号，升级当迁移项目做，别  `pip install -U`  一把梭。
- 简单任务上了多智能体 。三个 agent 干一个 agent 十行代码能干的事，成本翻三倍、延迟翻三倍、可调试性降三倍。判断标准：任务是否需要 不同的人设/工具/上下文隔离 ？不需要，就单 agent（呼应第10讲"伪协同"）。
- 没有终止条件 。纯语义终止词等不到，就是无限循环烧钱。永远"语义词 | 硬上限"双保险，硬上限具体数值按你的预算倒推。
- 用自然语言做交接 。上游输出散文，下游 prompt 里写"请从上面的内容中提取……"——解析失败率随长度指数上升。对策：上游约束结构化输出（CrewAI 的  `expected_output`  、AutoGen 的在 system_message 里定 JSON 约定、AgentScope 的 Msg 字段），下游按字段消费。
- 主管/选人者成为成本黑洞 。  `Process.hierarchical`  和  `SelectorGroupChat`  每一次调度都是全量上下文的一次模型调用。对策：给主管的上下文做摘要回传（第10讲那招在代码里照样用），或限定主管只在关键分支介入。
- 国产模型的"兼容"有落差 。OpenAI 兼容端点 ≠ 函数调用能力对等。部分模型 tool calling 偏弱、JSON 模式不稳，而多智能体框架又重度依赖工具调用——选模型时把"function calling 稳定性"列为硬指标（呼应第04讲选型表，那张表该补一列了）。
- 没有 trace 就上线 。三个 agent 吵了 8 轮，用户只看到最终一段话——中间谁跑偏了？全瞎。对策：从第一天就打印/落库每条 message 的 source、content、token 用量；这也是第14讲"可观测性"的起点。

**选型决策（文字版决策树）**：

- 想 30 分钟验证"团队分工"想法，团队里没有专职算法工程师 → CrewAI ；

- 要精细控制对话流、人机协同审批、代码执行沙箱，或后续接微软生态 → AutoGen 0.4 ；

- 要深度定制信息流，且规划中需要评测、记忆、微调闭环 → AgentScope ；

- 都不确定 → 回第10讲，用扣子/Dify 先把流程跑顺——那本来就是你该先做的事。

**下讲预告（第12讲）：LangChain 工程化落地——从 Chain 到 Agent。** 本讲解决了"多个智能体怎么协同"，但单个智能体自身的工程化还没答案：提示词链怎么组织（LCEL）、记忆怎么分层、工具怎么标准化（Function Calling）、复杂状态怎么管理（LangGraph 状态机）、跑了半天出了问题怎么查（可观测）。第12讲我们把镜头从"团队"拉回"个体"，用 LangChain/LangGraph 把这栋楼盖完。届时你会发现：LangGraph 的状态机，和第10讲的 DAG 画布、本讲的 Team 原语，本质是同一个东西的三种方言。

> 学习节奏建议：本讲三份代码建议**亲手跑一遍**，哪怕只是把主题换成你自己的业务。跑之前，回第10讲把"调研→成稿"在低代码里再走一遍—— **同一个任务、两种实现对照着看，三件套心智模型才算真正长在你脑子里。**

_本讲完。下一讲进入"工程化层"：给智能体个体盖一栋结实的楼。专栏配套的 OPC 一人公司平台与 PASM 认知引擎源码导读，仍按承诺放在第 15–16 讲商业化部分统一展开。_

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY4MzQ2NzYzMw%3D%3D&mid=2247483833&idx=1&sn=ae2706281a2f27e49829a06d7185dc67&chksm=f3b3f7a7c4c47eb168f0fde3d9147f78a5bf8b2e496d0799eaadec4ec38586330c53d00c5bb5
