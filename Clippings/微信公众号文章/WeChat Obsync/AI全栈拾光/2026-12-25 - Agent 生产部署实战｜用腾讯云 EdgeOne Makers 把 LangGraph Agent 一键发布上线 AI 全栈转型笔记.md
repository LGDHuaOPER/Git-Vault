---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484776&idx=1&sn=a2f590e86cba0808a830dd9e0bda2aca&chksm=f0cbba5bc7bc334d2ec8f45b7d9df2b6bdd640011a6cfb021d7d15dc00c9e8a49c13d800e5f9"
title: "Agent 生产部署实战｜用腾讯云 EdgeOne Makers 把 LangGraph Agent 一键发布上线 | AI 全栈转型笔记"
account: "AI全栈拾光"
published_at: "2026-12-25 09:55:52"
saved_at: "2026-12-27 12:48:46"
sync_id: "art_290fc82068134d9bb91c3201496ec7ad"
parse_status: "ok"
---

# Agent 生产部署实战｜用腾讯云 EdgeOne Makers 把 LangGraph Agent 一键发布上线 | AI 全栈转型笔记

AI 全栈转型·生产落地篇

前面我们把 Agent 的业务逻辑、异常处理、权限风控、可观测性都做扎实了，但一直停留在本地运行阶段。还未关注的朋友可以关注并查看往期文章补齐知识。

很多朋友都会问：写好的 LangGraph 项目，怎么真正发布成线上可用的服务？

部署这件事，咱们传统开发再熟悉不过了。早年自己搭服务器、配环境、挂反向代理；后来有了容器化、Serverless，再到现在的一站式应用平台，核心诉求一直没变：部署简单、运行稳定、不用花太多精力在运维上。

今天就拿 EdgeOne Makers 来实战，把我们之前写好的 LangGraph Agent，完整部署成公网可访问的线上服务。全程不用管服务器、不用配环境，从本地项目到线上可用，几步就能搞定。

![](附件资源/Agent%20生产部署实战｜用腾讯云%20EdgeOne%20Makers%20把%20LangGraph%20Agent%20一键发布上线%20AI%20全栈转型笔记/img_1.png)

## 一、先聊选型：Agent 部署的几种常见方式

在讲实战之前，先简单梳理一下目前主流的部署方案，各自适合什么场景，和我们熟悉的传统部署方式一一对应，大家可以按需选择。

### 1. 自建服务器部署

最传统的方式：买台云服务器，装 Python 环境，跑 FastAPI 服务，前面挂 Nginx 反向代理。

- 优点：完全可控，想怎么配怎么配；
- 缺点：运维成本高，要自己管扩容、监控、安全、高可用，适合有专职运维的团队。 类比：早年我们自己搭 LAMP 环境跑网站，什么都要自己管。

### 2. 容器化 + K8s 部署

把项目打包成 Docker 镜像，扔到 K8s 集群里跑。

- 优点：弹性伸缩、标准化部署，适合大规模生产环境；
- 缺点：学习成本高、运维复杂度高，小团队玩不转。 类比：传统微服务的容器化部署方案，重型但专业。

### 3. Serverless 函数部署

把 Agent 包装成云函数，按调用量付费。

- 优点：免运维、按次付费，冷启动能接受的场景很划算；
- 缺点：长对话、流式输出体验一般，状态管理麻烦。 类比：以前的接口用 Serverless 函数托管，适合短平快的请求。

### 4. Agent 专属平台部署（EdgeOne Makers 这类）

专门面向 AI Agent 的部署平台，原生支持 LangGraph、LangChain 等框架，自带模型网关、边缘加速、监控日志。

- 优点：部署快、免运维、自带 AI 基础设施，适合快速把 Demo 变成线上服务；
- 缺点：定制化程度比自建略低，绝大多数业务场景足够。 类比：相当于以前的 PaaS 应用平台，专门针对 AI 场景做了优化。

## 二、为什么选 EdgeOne Makers 来做这次实战

EdgeOne Makers 是腾讯云于 2026 年 6 月 23 日发布的边缘 Web 与 AI Agent 托管平台。它基于 Tencent EdgeOne 基础设施，提供从 Web 前端、动态 API 到 AI Agent 的一站式全栈开发与部署服务。

![](附件资源/Agent%20生产部署实战｜用腾讯云%20EdgeOne%20Makers%20把%20LangGraph%20Agent%20一键发布上线%20AI%20全栈转型笔记/img_2.png)

我最终选它来演示，核心是四个原因，非常适合我们转型开发者快速上线项目：

第一，对 LangChain/LangGraph 原生友好。不用大改代码，之前写好的 LangGraph 图、LangServe 服务，稍微调整就能直接部署，不用为了平台重写业务逻辑。

第二，自带 AI 模型网关。平台内置了多家模型的统一网关，不用自己管理各家的 API Key，也不用操心限流、降级、密钥安全。对小项目来说，省了很多基础设施的活。

第三，边缘节点加速。基于 EdgeOne 的边缘节点部署，国内国外访问都快，流式输出体验好。不用自己再去配 CDN、搞全球加速。

第四，全链路免运维。环境、扩容、监控、日志、HTTPS 证书，平台全给你包了。我们只需要专注写业务代码，不用花精力在运维上，对个人开发者和小团队非常友好。

> 简单说就是：你把 Agent 写好，剩下的服务器、网络、模型网关、监控运维，平台全给你兜了。和我们当年从自己搭服务器，转向用 PaaS 平台部署应用是一个路子——把重复的基建活交出去，专注在业务价值上。

## 三、先搞懂 EdgeOne Agent 运行模型，再动手改

这是最容易走弯路的地方，先把规则说清楚。

平台按目录把服务端代码分成三类执行单元，目录名决定运行模式，而且**不会出现在 URL 里**：

![](附件资源/Agent%20生产部署实战｜用腾讯云%20EdgeOne%20Makers%20把%20LangGraph%20Agent%20一键发布上线%20AI%20全栈转型笔记/img_3.png)

路由约定同样简单：

-  `agents/customer-service/index.py 映射到 POST /customer-service；`
-  `agents/customer-service/stop.py 映射到POST /customer-service/stop；`
- 以  `_`  开头的文件或目录是私有模块，不生成路由。

换句话说，这里没有 “监听端口、启动命令” 那一套，平台识别的是目录，不需要启动进程。

## 四、实战部署：五步把本地 LangGraph 项目发上线

### 前置准备

- 一个可本地运行的 LangGraph 项目；
- 注册并登录腾讯云 EdgeOne 账号，进入 Makers 控制台；

### 步骤1：整理本地项目结构

先把项目整理成标准结构，方便平台识别和构建。参考结构如下：

```bash
customer-service-agent/
├── agents/
│   ├── requirements.txt          # Agent 的 Python 依赖
│   ├── _graph.py                 # 私有模块，不生成路由
│   └── customer-service/
│       └── index.py              # 入口：handler(context) → POST /customer-service
└── edgeone.json                  # 声明 Agent 框架
```

**1）edgeone.json：必须声明 framework**

 `agents.framework`  是**必填**字段，决定  `context.store`  /  `context.tools`  按哪个框架的形态做适配，可选值包括  `claude-agent-sdk` 、 `openai-agents-sdk` 、 `langgraph` 、 `crewai` 、 `deepagents` 。这里填  `langgraph` 。

```json
{
  "agents": {
    "framework": "langgraph",
    "dir": "agents",
    "timeout": 300,
    "idleTimeout": 300,
    "sandbox": {
      "timeout": 300
    }
  }
}
```

各字段默认值如下：

![](附件资源/Agent%20生产部署实战｜用腾讯云%20EdgeOne%20Makers%20把%20LangGraph%20Agent%20一键发布上线%20AI%20全栈转型笔记/img_4.png)

还有三个时间概念容易混：单次执行超时返回  `504` ；空闲超时会回收实例、释放内存；会话实例最长存活 6 小时。需要跨实例延续的数据，写进  `context.store` 。

### 2）agents/requirements.txt：依赖放这里

按官方 Python 模板的组织方式，Agent 依赖写在这个文件里：

```nginx
langgraph
langchain-openai
langchain-core
```

**3）handler (context)：唯一入口**

Python 运行时是 3.10+，入口函数签名固定为  `async def handler(context)` ；TS 则是  `onRequest(context)` 。handler 里**不需要 import 任何平台 SDK**，平台能力全从  `context`  上取。

先把 LangGraph 图放在私有模块里（ `_`  前缀不生成路由）：

```python
# agents/_graph.py
import os
from typing import TypedDict, Annotated

from langchain_openai import ChatOpenAI
from langgraph.graph import StateGraph, START, END
from langgraph.graph.message import add_messages

class AgentState(TypedDict):
    messages: Annotated[list, add_messages]

def build_graph():
    llm = ChatOpenAI(
        model=os.environ.get("AI_GATEWAY_MODEL", "@makers/deepseek-v4-flash"),
        base_url=os.environ.get("AI_GATEWAY_BASE_URL", "https://ai-gateway.edgeone.link/v1"),
        api_key=os.environ.get("AI_GATEWAY_API_KEY", ""),
        temperature=0,
    )

    def chat_node(state: AgentState):
        return {"messages": [llm.invoke(state["messages"])]}

    builder = StateGraph(AgentState)
    builder.add_node("chat", chat_node)
    builder.add_edge(START, "chat")
    builder.add_edge("chat", END)

    return builder
```

> 模型这块不用自己申请 Key：接入平台模型网关后，AI_GATEWAY_API_KEY、AI_GATEWAY_BASE_URL、AI_GATEWAY_MODEL 三个环境变量由平台注入，走 OpenAI 兼容协议。
> 换模型只改 AI_GATEWAY_MODEL。

再写入口，把图接到  `handler(context)`  上：

```python
# agents/customer-service/index.py
from langchain_core.messages import HumanMessage

from .._graph import build_graph

async def handler(ctx):
    body = ctx.request.body or {}
    message = (body.get("message") or "").strip()

    if not message:
        return {
            "status_code": 400,
            "body": {"status": "error", "message": "message is required"},
        }

    # 用平台内置的 LangGraph Checkpointer，按 conversation_id 自动持久化
    graph = build_graph().compile(
        checkpointer=ctx.store.langgraph_checkpointer
    )

    result = await graph.ainvoke(
        {"messages": [HumanMessage(content=message)]},
        config={"configurable": {"thread_id": ctx.conversation_id}},
    )

    return {"reply": result["messages"][-1].content}
```

这里有两个点值得单独说：

**第一**， `ctx.store.langgraph_checkpointer`  实现的就是 LangGraph 的  `BaseCheckpointSaver` ， `ctx.store.langgraph_store`  实现的是  `BaseStore` ，底层落到平台 Blob 存储，跨实例持久化。前面文章里讲的 “状态持久化”，在这里不需要自己接 SQLite 或 Postgres，直接用平台适配器即可。

**第二**， `ctx.conversation_id`  由平台从请求头解析注入，**不要自己从请求体里另拼一个**。所有  `agents/*`  调用都必须带请求头  `Makers-Conversation-Id` ，缺失或不合法会直接返回  `400` 。

### 步骤2：配置环境变量

不要把密钥写死在代码里，所有敏感配置通过环境变量注入。进入 EdgeOne Makers 项目后台，「设置」里找到「环境变量」页面，把需要的配置填进去：

- 模型网关 API Key（平台自带 AI 网关，直接用平台生成的密钥即可）；
- 业务自定义配置；
- 其他敏感信息。

和我们以前在服务器上配 .env 文件、在容器平台配环境变量是一个逻辑，代码里直接 os.getenv 读取就行，不用改业务逻辑。

![](附件资源/Agent%20生产部署实战｜用腾讯云%20EdgeOne%20Makers%20把%20LangGraph%20Agent%20一键发布上线%20AI%20全栈转型笔记/img_5.png)

### 步骤3：两种部署方式，按需选择

EdgeOne Makers 支持两种主流部署方式：Git 或 CLI 两种方式，对应不同的工作流，和我们熟悉的代码发布流程完全对齐。

### 方式一：Git 仓库部署（推荐）

- 把项目推到 GitHub、Gitee 或 Coding 仓库；
- 控制台进「项目」，点「导入 Git 仓库」，选仓库和分支；
- 在环境变量里填  `AI_GATEWAY_API_KEY`  、  `AI_GATEWAY_BASE_URL`  、  `AI_GATEWAY_MODEL`  。模板创建的项目这几个变量平台已预填；手动创建的话，在控制台 Models → API Key 新建一个 Key 即可；
- 开始部署。部署完成后，对生产分支（默认是 main）的每次提交都会自动触发新部署。

### 方式二：CLI 部署

### CLI 依赖 Node.js（要求 20+），本地 Python 需要 3.10+：

### 1）装 CLI 并关联项目

```css
npm install -g @edgeone/makers

# 登录（会打开浏览器）
makers login

# 关联项目（如果已有项目），把控制台的项目和环境变量同步到本地
makers link
```

### 2）启动本地调试

```css
# 本地开发调试
makers dev
```

默认起在  `http://localhost:8088` ，本地可观测面板在  `http://localhost:8088/agent-metrics` 。

### 3）调一次接口

请求头要带上 Makers-Conversation-Id，长度 6–36 个字符，只允许 0-9、a-z、A-Z、-、_、.：

```apache
curl -X POST http://localhost:8088/customer-service \
  -H "Content-Type: application/json" \
  -H "Makers-Conversation-Id: conv-0001-demo" \
  -d '{"message": "ORD123 这个订单能退款吗？"}'
```

用同一个 Makers-Conversation-Id 再发一次，就能验证多轮上下文有没有续上。

![](附件资源/Agent%20生产部署实战｜用腾讯云%20EdgeOne%20Makers%20把%20LangGraph%20Agent%20一键发布上线%20AI%20全栈转型笔记/img_6.png)

**4）部署上线**

```nginx
makers deploy
```

部署成功后，控制台会给出构建信息和线上 URL。

![](附件资源/Agent%20生产部署实战｜用腾讯云%20EdgeOne%20Makers%20把%20LangGraph%20Agent%20一键发布上线%20AI%20全栈转型笔记/img_7.png)

### 步骤4：验证服务是否正常

部署完成后，平台会生成一个默认的公网访问地址。你可以做两件事验证：

- 看部署状态：是否运行中；

- 服务是否正常：用同样的 curl，换成线上域名，带上 Makers-Conversation-Id 请求一次；

和我们部署完服务，先看部署状态、测接口、的排障流程完全一致。

![](附件资源/Agent%20生产部署实战｜用腾讯云%20EdgeOne%20Makers%20把%20LangGraph%20Agent%20一键发布上线%20AI%20全栈转型笔记/img_8.png)

### 步骤5：绑定自定义域名 + 开启安全防护

如果是正式对外的服务，可以绑定自己的域名，平台会自动签发 HTTPS 证书，不用自己申请和续期。同时 EdgeOne 自带的 WAF、DDoS 防护、访问控制也可以按需开启，相当于直接给服务套上了一层安全防护，不用自己再配防火墙、搞安全策略。

![](附件资源/Agent%20生产部署实战｜用腾讯云%20EdgeOne%20Makers%20把%20LangGraph%20Agent%20一键发布上线%20AI%20全栈转型笔记/img_9.png)

## 五、上线之后：监控和运维

部署上线只是第一步，后续的运行状态也很重要。平台自带了完整的运维能力，不用自己搭监控：

- 运行日志 ：实时查看输出日志，报错直接定位，和我们看服务器日志、容器日志一个逻辑；
- 调用监控 ：请求量、耗时、错误率，核心指标一目了然；
- 版本管理 ：每个发布版本都有记录，出问题一键回滚到历史版本；
- 扩缩容 ：平台自动根据流量弹性伸缩，不用自己管实例数。

![](附件资源/Agent%20生产部署实战｜用腾讯云%20EdgeOne%20Makers%20把%20LangGraph%20Agent%20一键发布上线%20AI%20全栈转型笔记/img_10.png)

说白了，以前我们自己搭监控、配告警、做扩容的那些活，平台都帮你做了。我们只需要关注业务逻辑和 Agent 效果优化就行。

## 结尾

其实部署这件事，本质从来没变过：把本地能跑的代码，变成稳定、可访问的线上服务。从自己搭服务器，到容器化，再到现在的 Agent 专属平台，变化的只是基础设施的封装程度，不变的是我们对稳定、高效、低运维成本的诉求。

对咱们转型开发者来说，不用什么都从零开始造轮子。把底层的基建交给专业平台，把精力放在业务逻辑、Agent 效果、用户体验这些更有价值的地方，才是最高效的落地方式。

下一篇我们继续深化生产落地，讲 **Agent ****成本优化实战**：花更少的钱，跑同样的效果。

我会持续分享 AI 转型相关学习内容，如果感兴趣，可以点赞 + 关注我。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484776&idx=1&sn=a2f590e86cba0808a830dd9e0bda2aca&chksm=f0cbba5bc7bc334d2ec8f45b7d9df2b6bdd640011a6cfb021d7d15dc00c9e8a49c13d800e5f9
