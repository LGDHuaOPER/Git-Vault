---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484629&idx=1&sn=359f350d14dceff4d7c729cbf8ab478f&chksm=f0cbbbe6c7bc32f090d6588070865245136b44a6175aa553aadb6b7fe49cda570a3ab036c833"
title: "Agent 工程化生产落地实战 04｜LangServe一键部署：把本地 LangChain Agent 变成可调用的 HTTP API 服务"
account: "AI全栈拾光"
published_at: "2026-12-16 09:06:00"
saved_at: "2026-12-17 17:02:02"
sync_id: "art_7fb1487e7b534643a190c7bb23284238"
parse_status: "ok"
---

# Agent 工程化生产落地实战 04｜LangServe一键部署：把本地 LangChain Agent 变成可调用的 HTTP API 服务

AI全栈转型·企业级工程化落地实战篇

很多人把 Agent 逻辑写通之后，都会遇到一个很实际的问题：代码只能在本地脚本里跑，想给前端页面用、或者让其他业务系统对接，就得自己再套一层 Web 服务。写路由、解析参数、处理流式输出、补接口文档，零零碎碎的活不少，还容易漏细节。

有没有更省事的办法？有，就是 LangChain 官方配套的服务化工具 LangServe。

几行代码，就能把本地写好的链或者 Agent，一键发布成标准的 HTTP 接口。路由、流式、文档、调试页面这些通用能力，官方都帮你封装好了，不用自己从零重复造轮子。

![](附件资源/Agent%20工程化生产落地实战%2004｜LangServe一键部署：把本地%20LangChain%20Agent%20变成可调用的%20HTTP%20API%20服务/img_1.png)

## 一、LangServe 到底是什么？

用传统开发的视角讲，它就是一个专门面向 LangChain 生态的应用服务化框架。

你不用自己从零搭 Web 服务、处理网络通信、解析请求参数，它把这些通用的底层工作都做好了。你只需要专注写 Agent 的业务逻辑，剩下 “发布成可调用服务” 这件事，交给它几行配置就能搞定。

和咱们做业务开发的思路完全对应：业务逻辑和接口层分离，通用的接口能力框架封装，开发者只关心核心业务。

它的几个核心优势：

- 代码量极少 ：不用手写接口层，几行配置就能完成服务发布；
- 原生支持流式 ：SSE 流式输出开箱即用，不用自己处理流式响应逻辑；
- 自带调试页面 ：内置 Playground，改完直接在页面上测试，不用额外装接口工具；
- 标准 REST 接口 ：前端、后端、其他系统都能对接，和调用普通接口没有区别；
- 生态无缝兼容 ：普通的 LCEL 链、LangGraph 状态图，都能直接发布，业务代码基本不用改。

## 二、实战：三步把 Agent 发布成服务

### 第一步：安装依赖

两个核心包，langserve 是服务本身，uvicorn 用来启动服务：

```nginx
pip install langserve uvicorn sse_starlette
```

sse_starlette 用来实现 langserve 内部的流式端点。

### 第二步：最简示例：发布一条问答链

先用最简单的问答链练手，感受一下发布流程。整个服务文件加起来不到二十行：

```python
from fastapi import FastAPI
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langserve import add_routes

# 1. 定义业务逻辑：一条最简单的问答链
prompt = ChatPromptTemplate.from_template("你是简洁的客服助手，请回答用户问题：{question}")
model = ChatOpenAI(model="gpt-4o-mini", temperature=0)
chain = prompt | model | StrOutputParser()

# 2. 创建FastAPI应用
app = FastAPI(title="Agent服务", version="1.0")

# 3. 一键挂载链，生成接口
add_routes(
    app,
    chain,
    path="/chat",  # 接口路径
)

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8001)
```

启动脚本之后，服务就跑起来了。你直接就能用：

![](附件资源/Agent%20工程化生产落地实战%2004｜LangServe一键部署：把本地%20LangChain%20Agent%20变成可调用的%20HTTP%20API%20服务/img_2.png)

- 访问  `http://localhost:8001/docs`  ：看自动生成的 OpenAPI 接口文档； ![](附件资源/Agent%20工程化生产落地实战%2004｜LangServe一键部署：把本地%20LangChain%20Agent%20变成可调用的%20HTTP%20API%20服务/img_3.png)
- 访问  `http://localhost:8001/chat/playground`  ：用自带的可视化调试页面直接对话测试。 ![](附件资源/Agent%20工程化生产落地实战%2004｜LangServe一键部署：把本地%20LangChain%20Agent%20变成可调用的%20HTTP%20API%20服务/img_4.png)

不用写路由、不用处理参数、不用做返回格式化，所有通用的活，框架都帮你干了。

### 第三步：进阶：发布 LangGraph 多角色客服 Agent

普通链能发布，咱们之前写的复杂 LangGraph 图也一样能发，用法几乎一模一样，业务代码不用动。

```python
from fastapi import FastAPI
from langserve import add_routes
from your_agent_file import app as agent_graph
# 导入之前编译好的LangGraph图

app = FastAPI(title="多角色客服Agent服务")

# 直接把LangGraph图挂载上去就行
add_routes(
    app,
    agent_graph,
    path="/customer-service",
)

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8002)
```

就多了一行导入，之前写的所有状态、节点、权限校验、持久化逻辑，全部原样生效。发布之后，调用方传问题调接口就能返回结果，和本地调用的能力完全一致。

![](附件资源/Agent%20工程化生产落地实战%2004｜LangServe一键部署：把本地%20LangChain%20Agent%20变成可调用的%20HTTP%20API%20服务/img_5.png)

## 三、怎么对接调用？

发布出来的是标准 HTTP 接口，对接方式和普通接口没有任何区别，列两种最常用的。

### 1. 直接用 curl 调用

非流式调用，直接发 POST 请求就行：

```cpp
curl -X POST http://localhost:8002/customer-service/invoke \
  -H "Content-Type: application/json" \
  -d '{
    "input": {"user_question": "ORD123能退款吗"}
  }'
```

想要流式输出，调用 /stream 接口就行，服务端会按 SSE 格式返回，不用自己写流式逻辑。

### 2. 前端页面对接

前端用 EventSource 接收流式输出，和对接其他大模型接口的写法完全一致：

```javascript
const eventSource = new EventSource(
  "http://localhost:8002/customer-service/stream?input=你的问题"
);

eventSource.onmessage = (event) => {
  // 逐段接收输出，渲染到页面上
  console.log(event.data);
};
```

对于前端或者其他业务系统来说，不用关心你背后是 LangChain 还是 LangGraph，就是一个标准的 HTTP 接口，对接成本非常低。

## 四、补上基础鉴权：不能谁都能调

服务对外了，鉴权肯定不能少。加的方式和普通 Web 服务加鉴权完全一样，写个中间件校验请求头里的 API Key 就行。

```python
from fastapi import Request, HTTPException

@app.middleware("http")
async def verify_api_key(request: Request, call_next):
    api_key = request.headers.get("X-API-Key")

    # 真实场景从配置或数据库里校验
    if api_key != "你的合法密钥":
        raise HTTPException(status_code=401, detail="无权访问")
    response = await call_next(request)
    return response
```

加上这一层，就能和我们之前的权限体系衔接上：外层先做身份校验，内部 Agent 再做细粒度的工具权限控制，两层防护更稳妥。

## 五、落地的几点注意

第一，生产环境建议挂反向代理。和普通的 Web 服务一样，前面加一层 Nginx，处理跨域、限流、HTTPS 这些，不用把 LangServe 直接暴露在公网。

第二，可以嵌入现有系统。不用为了 Agent 单独部署一套服务，可以直接把 LangServe 的路由挂载到你们已有的 FastAPI/Flask 服务里，和现有业务逻辑共用一套基础设施。

第三，多实例部署配好共享存储。如果要扩多实例，记得把状态存储、持久化数据库换成共享的（比如 PostgreSQL），别用本地 SQLite，不然不同实例读不到对方的会话状态。

第四，复杂场景可以自定义扩展。LangServe 只是基础封装，你可以自己加路由、加中间件、加监控埋点，自由度很高，不会被框架限制死。

## 结尾

到这里，从写 Agent 逻辑，到加异常处理、状态持久化、权限风控，再到一键发布成标准服务，整套生产落地的链路就完整了。

从本地跑通的 Demo，到可以对外提供能力的正式服务，中间只需要多十几行配置代码。

接下来我们会进入业务场景实战篇，拿真实的业务场景练手，比如搭一套完整的智能工单流转系统，把前面学到的所有知识点串起来落地。

我会持续分享 AI 转型相关学习内容，如果感兴趣，可以点赞 + 关注我。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484629&idx=1&sn=359f350d14dceff4d7c729cbf8ab478f&chksm=f0cbbbe6c7bc32f090d6588070865245136b44a6175aa553aadb6b7fe49cda570a3ab036c833
