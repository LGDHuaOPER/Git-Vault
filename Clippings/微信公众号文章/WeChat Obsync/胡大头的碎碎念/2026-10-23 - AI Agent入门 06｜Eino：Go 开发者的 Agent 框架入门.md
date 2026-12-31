---
source_url: "https://mp.weixin.qq.com/s?__biz=MzcwMTQyODE0MQ%3D%3D&mid=2247483730&idx=1&sn=ddd17cdba9dd2d1069bc237ff4a20e58&chksm=f4a1f990c3d670868dbe934b4a858c51161b352c851564e3ab861c7e59379f86babfb974bd16"
title: "AI Agent入门 06｜Eino：Go 开发者的 Agent 框架入门"
account: "胡大头的碎碎念"
published_at: "2026-10-23 06:53:34"
saved_at: "2026-12-28 09:38:25"
sync_id: "art_c3ce4e5e623d48eb815f98c235b925f7"
parse_status: "ok"
---

# AI Agent入门 06｜Eino：Go 开发者的 Agent 框架入门

核心观点

从一次模型调用开始，把模型、工具、流程和运行状态逐步连接起来。

假设你要做一个知识问答助手：用户提出问题，助手检索相关资料，根据资料回答；资料不足时，它还可以换一个关键词继续检索。

第一步很容易想到：调用大模型 API。但真正写代码时，很快会遇到一连串问题：工具怎样描述给模型？模型要求检索后，谁来执行 Go 函数？结果怎样交回模型？多步调用如何停止？用户追问时，历史又由谁保存？

Eino 提供了组织这些能力的框架。它面向 Go 开发者，既有模型、工具、检索等组件，也有固定流程编排和 Agent 运行机制。

前面的第 04 篇，我们用 LangChain 把模型、工具和 Agent 循环搭起来；第 05 篇，再用 LangGraph 显式表达状态、分支、回路和中断恢复。来到 Eino，仍然可以沿着“谁提供能力、谁决定下一步、谁维护状态”这条线理解，只是本篇把这些问题放到 Go 的接口与运行机制中展开。

这篇文章围绕一个独立的知识问答示例，先理解框架的能力地图，再把一个最小 Agent 串起来，最后讨论状态、流式输出、中间件和协作。读完后，你应该能够判断：当前任务适合直接调用模型、使用编排，还是交给 Agent 循环。

示例锁定 **Eino v0.9.22、EinoExt OpenAI v0.1.13**，使用 schema.Message 这一组 API。Eino 同时提供 Typed API 和 AgenticMessage 路径；接入时应保持消息、模型和 Agent 类型一致。

本文看点

01

Components、compose 与 ADK 怎样分工

02

从一个知识问答示例理解模型与工具循环

03

按需求选择固定编排、状态管理和协作机制

01

FRAMEWORK

### Eino 帮我们组织哪些东西

一次简单的文本改写，可能只需要一条模型请求。任务变成“先查资料，根据结果决定是否继续查，再生成带依据的回答”后，程序就需要维护一个持续执行的过程。

可以先把这个过程拆成四件事：

1**提供能力**：访问模型、查询资料、读取文件或执行其他业务动作。

2**组织流程**：规定哪些步骤必须先后执行，哪些地方允许分支。

3**驱动运行**：让模型选择工具，把工具结果交回模型，并处理停止与错误。

4**管理过程**：处理状态、流式输出、上下文长度、记录和恢复。

Eino 围绕这些需求提供抽象。应用仍需要定义资料来源、业务规则、工具权限和完成标准，再把它们接入框架。

对于已经使用 Go 的服务，Eino 的一个直接价值是：工具可以封装现有 Go 函数，模型和检索能力通过接口接入，整个执行过程继续使用 Go 的 context、错误处理和工程组织方式。

先区分 Eino 与 EinoExt

Eino 核心仓库提供数据结构、组件接口、编排与 Agent 运行机制；EinoExt 提供模型供应商、检索存储等具体实现与集成。

例如，components/model 定义模型接口，eino-ext/components/model/openai 提供一种模型适配实现。应用依赖接口组织流程，再选择合适的实现访问真实服务。

02

CAPABILITY MAP

### 用 Components、compose 和 ADK 建立能力地图

Eino 的入口较多，先按职责分组会更容易理解。

| 能力 | 主要职责 | 典型入口 |
| --- | --- | --- |
| Components | 封装一种可替换的能力 | ChatModel、Tool、ChatTemplate、Retriever |
| compose | 组织组件与数据流 | Chain、Graph、Workflow、Lambda |
| ADK | 组织 Agent 的执行与协作 | ChatModelAgent、Runner、Middleware、各类 Agent |

这三组能力可以组合使用。你可以直接调用一个 ChatModel，也可以把 Retriever 和 ChatModel 接成固定流程，或把检索能力做成 Tool 供 Agent 选择。

Components：每个组件完成一种明确的工作

| 组件 | 输入与输出的直观理解 | 常见用途 |
| --- | --- | --- |
| ChatModel | 消息列表 → 模型消息或消息流 | 对话、分类、生成、工具调用决策 |
| ChatTemplate | 模板变量 → 消息列表 | 统一组织角色、问题和资料 |
| Tool | 调用参数 → 执行结果 | 检索、读取文件、调用业务接口 |
| Document Loader | 数据来源 → 文档 | 加载文件或其他文档源 |
| Document Transformer | 文档 → 处理后的文档 | 切分、清洗、转换 |
| Embedding | 文本 → 向量 | 为语义检索等任务构造表示 |
| Indexer | 文档 → 索引写入结果 | 建立可查询的知识索引 |
| Retriever | 查询 → 相关文档 | 获取回答问题需要的资料 |

Tool 和 Retriever 的区别在于使用位置。Retriever 是检索组件；Tool 是可以交给模型选择调用的能力接口。你可以在工具函数内部调用 Retriever，让检索同时具备组件复用与 Agent 调用两种入口。

compose：由程序表达执行关系

固定的资料问答流程可以是“检索 → 构造消息 → 调用模型 → 整理回答”。开发者规定每一步的连接关系，框架按编排执行。

ADK：让模型在运行中选择动作

当问题需要查几次、下一次查什么，需要根据中间结果决定时，可以使用 ChatModelAgent。它围绕模型和工具运行循环，Runner 则负责启动一次执行并提供事件输出。

因此，选择入口可以从任务形态出发：单步生成从组件开始，路径清楚的任务从 compose 开始，需要动态选择动作的任务从 ADK 开始。

和 LangChain、LangGraph 的概念怎样对应

把前两篇学过的职责放进这张表，可以更快找到 Eino 的入口：

| 已经学过的能力 | 前两篇中的入口 | Eino 中的对应思路 |
| --- | --- | --- |
| 组织模型输入与回复 | LangChain 的模型接口与 Messages | ChatModel 与 schema.Message |
| 让模型选择工具并继续执行 | LangChain 的 Tool 与 create_agent | utils.InferTool 、ChatModelAgent 与 Runner |
| 自己规定节点、分支和回路 | LangGraph 的 StateGraph、Node、Edge | compose.Graph 、组件节点与条件分支 |
| 在 Agent 调用过程中介入行为 | LangChain Middleware | ADK 的 ChatModelAgentMiddleware |
| 中断后继续运行 | LangGraph 的 interrupt、checkpointer 与恢复输入 | ADK 的中断、CheckPointStore 与 Resume |

这是一组职责类比，具体 API、数据结构和保存机制需要分别理解。LangChain 的 Agent 构建在 LangGraph 运行时之上，LangGraph 也可以独立使用。Eino 则在同一套 Go 框架中提供组件、compose 编排和 ADK。学习时，可以把 ADK 与前文较高层的 Agent 入口联系起来，把 compose 与显式控制流程的思路联系起来。

前两篇采用 Python 示例，LangChain 和 LangGraph 也提供 JavaScript/TypeScript 接口。本篇的 Eino 使用 Go：工具由 Go 函数、参数结构体和字段 tag 描述，节点连接关注输入输出类型，取消与超时通过 context 传递。迁移的是模型、工具、控制流和状态的设计思路，具体实现仍要适应各自的语言生态。

03

MESSAGES

### 从 Message 理解模型和工具怎样对话

ChatModel 接收消息列表，并返回一条模型消息或消息流。一次最简单的调用可以写成：

go

msg, err := cm.Generate(ctx, []*schema.Message{

schema.SystemMessage("你是一名技术助手，请用简洁中文回答。"),

schema.UserMessage("Eino 的 Tool 有什么作用？"),

})

if err != nil {

return err

}

fmt.Println(msg.Content)

这里的 cm 是已经初始化的模型实例。这段代码完成一次请求，适合改写、分类或提取字段等任务。

消息中的 role 用来区分内容来自哪里：

| role | 表示什么 | 例子 |
| --- | --- | --- |
| system | 应用给模型的规则与任务说明 | 根据检索到的资料回答 |
| user | 用户输入 | Eino 怎样支持工具调用？ |
| assistant | 模型输出 | 回答文字，或请求调用工具 |
| tool | 工具执行结果 | 检索到的资料片段 |

当模型需要检索时，它可能返回一个 ToolCall，包含工具名、参数和调用 ID。程序再根据这个请求运行工具，把结果通过 ToolCallID 关联回去。

一次工具往返在消息层可以这样理解：

text

user:      Eino 的 Tool 和 Agent 有什么关系？

assistant: 调用 search_docs，参数为 query="Eino Tool Agent"

tool:      返回相关资料片段，并关联此次 ToolCallID

assistant: 根据资料组织回答，或提出下一次工具调用

**模型负责生成调用请求，工具的真实动作由程序执行。** 工具名称、描述和参数 schema 帮助模型选择和填写参数；实际访问哪个服务、使用什么凭证，以及参数是否允许执行，都由应用控制。

04

FIRST AGENT

### 搭出一个最小知识问答 Agent

先用三条内置资料模拟知识库。检索函数只做关键词匹配，便于观察完整过程。以后接入真实文档或向量检索时，可以替换这个函数。

这个示例包含五个部分：模型、工具、ChatModelAgent、Runner 和事件消费。

准备依赖与模型配置

在一个独立目录中创建 Go 模块，并保存后面的代码为 main.go：

bash

go mod init example.com/eino-intro

go get github.com/cloudwego/eino@v0.9.22

go get github.com/cloudwego/eino-ext/components/model/openai@v0.1.13

运行前设置 MODEL_API_KEY 和 MODEL_NAME。如果使用自定义兼容端点，再设置 MODEL_BASE_URL。需要选择支持工具调用的模型和服务端点。

完整示例

go

package main

import (

"context"

"encoding/json"

"fmt"

"log"

"os"

"strings"

"time"

"github.com/cloudwego/eino-ext/components/model/openai"

"github.com/cloudwego/eino/adk"

"github.com/cloudwego/eino/components/tool"

"github.com/cloudwego/eino/components/tool/utils"

"github.com/cloudwego/eino/compose"

"github.com/cloudwego/eino/schema"

)

type searchInput struct {

Query string `json:"query" jsonschema:"required,description=需要检索的关键词"`

}

type document struct {

ID       string   `json:"id"`

Text     string   `json:"text"`

Keywords []string `json:"-"`

}

func searchDocs(ctx context.Context, in searchInput) (string, error) {

if err := ctx.Err(); err != nil {

return "", err

}

query := strings.ToLower(strings.TrimSpace(in.Query))

if query == "" {

return "检索关键词为空，请补充关键词。", nil

}

docs := []document{

{"doc-1", "Eino 是 Go 大模型应用开发框架，提供组件、编排与 ADK。", []string{"eino", "框架"}},

{"doc-2", "Tool 提供能力说明与执行接口；ChatModelAgent 根据模型输出调用工具并继续处理结果。", []string{"tool", "agent", "工具"}},

{"doc-3", "消息历史、运行状态和持久化记忆承担不同职责，需要按任务设计。", []string{"memory", "state", "记忆", "状态"}},

}

hits := make([]document, 0)

for _, doc := range docs {

for _, keyword := range doc.Keywords {

if strings.Contains(query, keyword) {

hits = append(hits, doc)

break

}

}

}

log.Printf("search_docs query=%q hits=%d", in.Query, len(hits))

data, err := json.Marshal(hits)

return string(data), err

}

func run() error {

ctx, cancel := context.WithTimeout(context.Background(), 90*time.Second)

defer cancel()

apiKey, modelName := os.Getenv("MODEL_API_KEY"), os.Getenv("MODEL_NAME")

if apiKey == "" || modelName == "" {

return fmt.Errorf("MODEL_API_KEY and MODEL_NAME are required")

}

cfg := &openai.ChatModelConfig{APIKey: apiKey, Model: modelName}

if baseURL := os.Getenv("MODEL_BASE_URL"); baseURL != "" {

cfg.BaseURL = baseURL

}

cm, err := openai.NewChatModel(ctx, cfg)

if err != nil {

return err

}

search, err := utils.InferTool("search_docs",

"检索演示知识库，获取 Eino、Tool、Agent 和状态相关资料。", searchDocs)

if err != nil {

return err

}

agent, err := adk.NewChatModelAgent(ctx, &adk.ChatModelAgentConfig{

Name:          "KnowledgeAssistant",

Description:   "检索资料后回答框架问题",

Instruction:   "回答框架问题前先检索资料。只依据检索片段回答，并标出资料 ID；资料不足时说明缺口。",

Model:         cm,

MaxIterations: 6,

ToolsConfig: adk.ToolsConfig{

ToolsNodeConfig: compose.ToolsNodeConfig{

Tools: []tool.BaseTool{search},

},

},

})

if err != nil {

return err

}

runner := adk.NewRunner(ctx, adk.RunnerConfig{

Agent: agent, EnableStreaming: false,

})

question := "Eino 的 Tool 和 Agent 有什么关系？"

if len(os.Args) > 1 {

question = strings.Join(os.Args[1:], " ")

}

events := runner.Query(ctx, question)

var answer string

for {

event, ok := events.Next()

if !ok {

break

}

if event.Err != nil {

return event.Err

}

if event.Output == nil || event.Output.MessageOutput == nil {

continue

}

msg := event.Output.MessageOutput.Message

if msg != nil && msg.Role == schema.Assistant && len(msg.ToolCalls) == 0 {

answer = msg.Content

}

}

if strings.TrimSpace(answer) == "" {

return fmt.Errorf("agent completed without a text answer")

}

fmt.Println(answer)

return nil

}

func main() {

if err := run(); err != nil {

log.Fatal(err)

}

}

模型配置完成后，可以执行：

bash

go run . "Eino 的 Tool 和 Agent 有什么关系？"

示例使用真实模型 API，检索对象是代码中的演示资料。代码接口已按指定版本核对，尚未进行编译与真实模型联调；端点的工具调用支持需要在运行时确认。

应该观察什么

一次可能的运行过程是：模型请求 search_docs，控制台出现检索日志，工具返回资料，模型再生成带资料 ID 的回答。

重点观察三件事：工具是否真正被调用、返回了哪些资料、最终回答是否得到资料支持。模型在指令中看到“先检索”，仍可能不遵循。若业务要求检索步骤必须发生，应由程序或固定编排直接执行检索。

05

RUNTIME

### Agent、Runner 和事件各自负责什么

回到示例，可以沿调用关系逐层理解。

| 对象 | 负责什么 | 示例中的位置 |
| --- | --- | --- |
| ChatModel | 与模型服务通信 | openai.NewChatModel 创建的实例 |
| Tool | 描述并执行一种能力 | utils.InferTool 包装的检索函数 |
| ChatModelAgent | 驱动模型与工具的循环 | adk.NewChatModelAgent |
| Runner | 启动一次 Agent 执行并接入运行配置 | adk.NewRunner 、 Query 、 Run |
| AgentEvent | 表达运行中的输出、动作或错误 | events.Next() 得到的事件 |

常见的工具循环如下：

![模型与工具的执行循环](附件资源/AI%20Agent入门%2006｜Eino：Go%20开发者的%20Agent%20框架入门/img_1.png)

模型与工具的执行循环

工具错误也可以按应用策略转换成模型可读的结果，让模型调整参数后继续。选择向外返回错误还是把错误交给模型，需要根据错误性质和业务要求决定。

MaxIterations 限制模型生成的循环轮数。一轮模型输出可能包含多个工具调用，因此它也不能直接换算成工具数量。示例额外设置了 90 秒 context，时间预算与迭代预算分别生效。

为什么返回事件，而非只返回答案

运行中可能先有模型文字，再有工具请求、工具结果、更多模型文字或中断动作。事件使调用方能够持续处理这些变化。

AgentEvent 中需要关注三类内容：Err 表示错误，Output 承载消息输出，Action 表达控制动作。前面的最小示例只提取普通文本答案；做产品时还需要按需要展示工具执行、处理中状态和人工输入请求。

流式输出还有两层工作

ChatModel 的 Stream 返回模型消息流。Runner 开启流式后，消息事件也可能携带需要继续读取的流。接口层还要把读取到的内容通过 SSE 等方式发送给客户端。

因此，将示例的 EnableStreaming 改成 true 时，也应同步处理流读取与关闭。继续只读取 MessageOutput.Message，可能得不到预期输出。

编排层还提供四种输入输出形态：

| 范式 | 输入 | 输出 |
| --- | --- | --- |
| Invoke | 完整值 | 完整值 |
| Stream | 完整值 | 流 |
| Collect | 流 | 完整值 |
| Transform | 流 | 流 |

这些名称描述流的形态；它们与“是否使用 Agent”和“采用什么 HTTP 协议”是不同的问题。

06

ORCHESTRATION

### 什么时候使用 Chain、Graph 和 Workflow

知识问答并不总需要模型自主决定检索。假如需求固定为“每次先检索，再回答”，可以直接把顺序写进流程。

| 编排方式 | 擅长表达什么 | 知识问答中的例子 |
| --- | --- | --- |
| Chain | 按主线串联组件，也可组合分支与并行 | 构造消息 → 模型 → 文本整理 |
| Graph | 显式节点、连接、条件分支和回路 | 分类后走不同检索路径，结果不足时重新查询 |
| Workflow | 明确依赖和字段级数据映射 | 多路结果分别映射到统一回答输入 |

和上一章的 LangGraph 对照时，要注意图的数据怎样流动。前文的 StateGraph 以共享 State 为主线，节点返回状态更新，再由各字段的 reducer 合并；Eino 的 compose.Graph 重点组织节点输入、输出与沿边传递的数据，也可以配置请求范围的 State，通过状态处理器读写。设计同一条流程时，应先确定节点接收什么、返回什么，再确定哪些数据放进 State，以及怎样更新。

Lambda 用于把自己的 Go 逻辑作为编排节点。例如将文档列表变成上下文文本，或从模型消息中提取答案。

下面是一段已初始化 cm 后可构建的简单 Chain，展示消息模板、模型和自定义处理怎样相连。需要导入 components/prompt、compose、schema 及标准库 context、fmt。

go

template := prompt.FromMessages(schema.FString,

schema.SystemMessage("用中文解释问题中的技术概念。"),

schema.UserMessage("{question}"),

)

chain := compose.NewChain[map[string]any, string]()

chain.AppendChatTemplate(template).

AppendChatModel(cm).

AppendLambda(compose.InvokableLambda(

func(ctx context.Context, msg *schema.Message) (string, error) {

if msg == nil {

return "", fmt.Errorf("empty model response")

}

return msg.Content, nil

},

))

flow, err := chain.Compile(ctx)

if err != nil {

return err

}

answer, err := flow.Invoke(ctx, map[string]any{

"question": "Eino 中的 Tool 是什么？",

})

if err != nil {

return err

}

fmt.Println(answer)

这里的 Compile 是 Eino 构建可运行编排对象的步骤，会检查连接关系和类型等问题。它不等于 Go 编译器编译，也不能证明一次运行的业务结果正确。

如果再接入 Retriever，固定知识问答流程可以表达为：

![固定知识问答流程](附件资源/AI%20Agent入门%2006｜Eino：Go%20开发者的%20Agent%20框架入门/img_2.png)

固定知识问答流程

固定编排可以包成 Tool 供 Agent 调用，Graph 中也可以放入 Agent。组合时要明确谁决定顺序、谁维护状态、谁判断完成；这些决策比先选 API 名称更重要。

07

STATE & MEMORY

### 状态、记忆与中断恢复应分别设计

最小示例每次启动只处理一个问题。要支持“再详细解释一下刚才那个概念”，应用需要保留并重新提供相关历史。

| 概念 | 解决的问题 | 常见承载方式 |
| --- | --- | --- |
| Messages | 模型本轮能看到哪些对话与工具结果 | 消息列表、必要资料与摘要 |
| State | 程序需要跟踪哪些运行信息 | 当前阶段、计数、任务结果等结构化数据 |
| SessionValues | 运行过程中怎样传递可共享的数据 | ADK session 中的键值 |
| 跨请求对话历史 | 下一次用户请求怎样接上之前内容 | 应用存储并加载问答或消息 |
| 长期记忆 | 未来任务需要复用哪些信息 | 持久化事实与按需检索 |
| Checkpoint | 被中断的运行怎样继续 | 运行快照、checkpoint 标识与恢复调用 |

这些数据可能存放在相同系统中，但需要明确作用范围。给请求加一个会话 ID，只完成了标识；还需要实际加载历史、构造模型输入并保存新结果。

SessionValues 可供运行中的 Agent 和工具读写，具体共享范围取决于调用方式。它不会自动建立业务会话数据库。长期记忆还需要选择、更新和检索策略，模型也只能使用本次实际拿到的信息。

前文 LangGraph 的 checkpointer 按 thread 保存图状态，Store 保存跨 thread 的应用数据。回到 Eino，也要分别考虑运行内的 SessionValues、跨请求历史以及中断恢复的 Checkpoint。选用存储机制时，应先明确要保存的数据、作用范围和恢复目标，再对照各自的配置与 API。

人工介入如何进入运行过程

假设助手下一步要更新一份共享文档，可以在执行写入前请求审批。Eino 提供中断与恢复机制；应用负责提供持久化存储、保存标识、展示审批请求，再把决定交回正确的中断点。

![人工审批与中断恢复](附件资源/AI%20Agent入门%2006｜Eino：Go%20开发者的%20Agent%20框架入门/img_3.png)

人工审批与中断恢复

恢复后如何解释人的输入、是否需要重入中断点、执行动作是否幂等，仍需配合所用中断模式设计。单独在 prompt 中写“请先确认”无法提供这套状态恢复机制。

08

EXTENSIONS

### 用 Middleware 管行为，用 Callback 观察过程

当多个 Agent 都需要摘要、工具结果处理或统一观测时，可以把这些逻辑放到扩展点中。

| 需求 | 适合的入口 | 为什么 |
| --- | --- | --- |
| 模型调用前替换过长消息 | Agent Middleware | 需要改变接下来使用的工作状态 |
| 包装工具调用、处理参数或结果 | 工具或 Agent Middleware | 需要介入调用过程 |
| 记录模型耗时、错误和 token | Callback | 需要在组件生命周期接收通知 |
| 摘要完成后保存相关状态 | 摘要 middleware 的专属钩子 | 需要处理这次摘要的前后状态 |

Middleware 的接口可以改写状态或包装调用；Callback 更适合日志、追踪和指标。Middleware 也能做记录，而不同 callback 的参数和作用范围需要按接口区分。

在 ChatModelAgent 的接口式 Middleware 中，常见入口包括：

- BeforeAgent：调整本次运行的配置或工具。

- BeforeModelRewriteState：在模型调用前改写状态。

- AfterModelRewriteState：处理模型返回后的状态。

- WrapModel：包装模型调用。

- 工具调用 wrappers：处理工具执行的输入、输出与错误。

初学时可以先加一个明确的行为，例如限制某类工具结果长度。处理多个 middleware 时，再确认执行顺序、共享数据范围和失败如何传播。

长任务的上下文管理

随着工具结果和历史增长，模型输入也会变长。常见策略有：限制检索数量、将大结果保存在外部并提供回读工具、清理不再相关的消息，以及把旧历史压成摘要。

Eino 提供摘要等 middleware。配置时要同时理解触发条件、计数方法、摘要生成和后处理。摘要生成的输出上限，不能直接当作下一轮全部上下文的总长度。

摘要会损失细节，外部保存也需要可用的回读入口。更可靠的设计是让当前工作上下文保留目标、已确认事实、未知项和证据引用；需要原始细节时，再按引用取回。

09

COLLABORATION

### 从单 Agent 扩展到协作与 DeepAgent

一个问题可以交给单个 Agent，也可以拆成检索、分析和整理等职责。拆分的价值来自清晰分工，同时也会增加通信、状态与结果合并的工作。

| 组织方式 | 控制关系 | 适用场景 |
| --- | --- | --- |
| Agent as Tool | 父 Agent 调用子任务，拿到结果后继续 | 将检索或专业分析交给专门 Agent |
| Agent Transfer | 控制权交给其他 Agent | 根据职责切换处理者 |
| Sequential / Parallel / Loop Agent | 按预先定义的顺序、并行或循环组织 Agent | 明确的协作流程 |
| Supervisor / Plan-Execute 等模式 | 由协调或计划机制组织任务 | 更复杂的任务分解与执行 |

子 Agent 能看到多少历史、是否共享 session、怎样返回结果，需要按协作方式配置。把目标、约束和必要证据清楚地传过去，比只给一个角色名称更有用。

DeepAgent 的位置

DeepAgent 是构建在 ChatModelAgent 之上的预构建方案，用配置组合规划、文件系统、Shell 和子任务委派等能力。它适合已经需要这些能力、希望复用现有组合方式的任务。

实际可用工具取决于 Backend、Shell、子 Agent 列表以及功能开关等配置。引入预构建 Agent 时，应查看最终工具集、状态保存位置和模型权限，而不能仅从构造函数名称推断它具备哪些能力。

学习顺序上，先把单 Agent 的模型与工具循环理解清楚，再引入协作，更容易追踪成本、失败和信息传递。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzcwMTQyODE0MQ%3D%3D&mid=2247483730&idx=1&sn=ddd17cdba9dd2d1069bc237ff4a20e58&chksm=f4a1f990c3d670868dbe934b4a858c51161b352c851564e3ab861c7e59379f86babfb974bd16
