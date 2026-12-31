---
source_url: "https://mp.weixin.qq.com/s?__biz=MzcwMTQyODE0MQ%3D%3D&mid=2247483808&idx=1&sn=699c11cc7303ec16916b2e2be24c352e&chksm=f4a1f962c3d670744b759b8203420456e4c3626c99740eba271ea31aabd4112269d27b888d76"
title: "AI Agent 入门 09 ｜用 Eino 把业务流程写清楚：Chain、Graph 与 Workflow"
account: "胡大头的碎碎念"
published_at: "2026-11-05 07:26:06"
saved_at: "2026-12-28 09:57:33"
sync_id: "art_5d1e4a30610846a4aaaef57d6187daa0"
parse_status: "ok"
---

# AI Agent 入门 09 ｜用 Eino 把业务流程写清楚：Chain、Graph 与 Workflow

ALERT

billing 服务的 xx 接口错误率刚升高 10%

告警群里刚出现一条告警：

上一篇把 RAG 链路固定为“检索资料 → 把告警和证据交给模型 → 生成初查摘要”。现在，排查还要同时查日志和检索值班手册。两项工作互不依赖，可以并行；结果到齐后，程序再检查证据是否足够。证据缺少告警窗口或指标口径时，先说明缺口；证据满足要求后，才让模型整理分析。

这类流程已经不止是一个简单的“检索后生成”。Eino 的 Chain、Graph 和 Workflow 都能组织业务步骤，但它们表达流程的方式不同。理解时可以先抓住三件事：**顺序执行、条件路由、并行任务**。

本文看点

01

一、先把业务流程和数据说清楚

02

二、Chain：用顺序构建器串起常见流程

03

三、Graph：节点和边显式描述拓扑

01

DATA MODEL

### 一、先把业务流程和数据说清楚

告警文本里能识别出服务、接口和变化描述，但“升高 10%”的口径、告警统计窗口未必在文本里。排查日志时可以按系统策略查最近 15 分钟，但这个查询窗口不能替代告警本身的统计窗口。

可以先把输入结构化：

go

type Alert struct {

Raw          string

Service      string // billing

Endpoint     string // xx

DeltaText    string // 10%

DeltaMeaning string // relative / percentage point / unknown

AlertWindow  string // 告警规则的统计窗口，未知时为空

QueryWindow  string // 排查日志的查询范围，例如最近 15 分钟

}

type LogEvidence struct {

Timestamp string

Detail    string

}

type DocEvidence struct {

ID      string

Source  string

Section string

Version string

Text    string

}

type EvidenceBundle struct {

Alert   Alert

Logs    []LogEvidence

Runbook []DocEvidence

}

type Decision struct {

Evidence EvidenceBundle

Missing  []string

}

type Answer struct {

Text    string

Sources []string

}

这个流程的状态也需要明确：

| 阶段 | 数据变化 | 示例 |
| --- | --- | --- |
| 告警到达 | 保留原文并提取字段 | Service=billing 、 Endpoint=xx 、 DeltaText=10% |
| 并行查询完成 | 获得两路独立结果 | 日志记录；手册片段及其资料 ID、章节、版本 |
| 证据整理 | 合并成一个可检查对象 | EvidenceBundle{Alert, Logs, Runbook} |
| 证据门禁 | 产生明确判断 | Missing=[告警统计窗口, 10%口径] |
| 条件路由 | 选择一条后续路径 | 请求补充，或生成有出处的初查摘要 |

这里的“合并”由业务代码定义：例如把日志列表和手册片段放进同一个 EvidenceBundle。Eino 的并行结构会收集各路输出，但不会自动理解证据、判断是否足够或替我们写摘要。

![billing 告警的 Chain、Graph 与 Workflow 编排流程](附件资源/AI%20Agent%20入门%2009%20｜用%20Eino%20把业务流程写清楚：Chain、Graph%20与%20Workflow/img_1.png)

billing 告警的 Chain、Graph 与 Workflow 编排流程

02

CHAIN

### 二、Chain：用顺序构建器串起常见流程

Chain 使用 Append...方法表达构建顺序。它不只支持线性步骤，也能组合分支和并行：

- AppendLambda：追加一个自定义处理步骤，例如解析告警或整理证据。

- AppendParallel：把当前输入交给多个并行子任务，输出按 key 收集成 map[string]any。

- AppendBranch：根据当前输入判断执行哪个分支。

下面是关键 API 的组合片段，按 Eino v0.9.22 的 compose API 编写。parseAlert、passAlert、queryLogs、retrieveRunbook、buildDecision、askForMore 和 answerWithEvidence 是业务函数；代码展示 Eino 的编排结构，省略了这些函数的实现和错误处理，**不是完整可运行程序，也未在本轮编译验证**。

go

parallel := compose.NewParallel()

parallel.AddLambda("alert", compose.InvokableLambda(passAlert))

parallel.AddLambda("logs", compose.InvokableLambda(queryLogs))

parallel.AddLambda("runbook", compose.InvokableLambda(retrieveRunbook))

branch := compose.NewChainBranch[Decision](

func(ctx context.Context, d Decision) (string, error) {

if len(d.Missing) > 0 {

return "need_more", nil

}

return "answer", nil

},

)

branch.AddLambda("need_more", compose.InvokableLambda(askForMore))

branch.AddLambda("answer", compose.InvokableLambda(answerWithEvidence))

chain := compose.NewChain[string, Answer]()

chain.

AppendLambda(compose.InvokableLambda(parseAlert)).

AppendParallel(parallel).

AppendLambda(compose.InvokableLambda(buildDecision)).

AppendBranch(branch)

并行部分有三个输出 key：alert、logs 和 runbook。其中 alert 是一个透传结果，用来让后续整理步骤还能取到告警窗口和指标口径；另外两路分别执行日志查询与手册检索。并行结构结束后，buildDecision 从 map[string]any 中取出三项数据，构造 Decision。

证据门禁是应用逻辑，不是 Chain 或 AppendParallel 自带的功能。下面给出一个具体判断函数：

go

func buildDecision(ctx context.Context, outputs map[string]any) (Decision, error) {

alert, ok := outputs["alert"].(Alert)

if !ok {

return Decision{}, fmt.Errorf("missing alert output")

}

logs, ok := outputs["logs"].([]LogEvidence)

if !ok {

return Decision{}, fmt.Errorf("invalid logs output")

}

docs, ok := outputs["runbook"].([]DocEvidence)

if !ok {

return Decision{}, fmt.Errorf("invalid runbook output")

}

bundle := EvidenceBundle{Alert: alert, Logs: logs, Runbook: docs}

var missing []string

if len(logs) == 0 {

missing = append(missing, "日志证据")

}

if len(docs) == 0 {

missing = append(missing, "值班手册证据")

}

if alert.AlertWindow == "" {

missing = append(missing, "告警统计窗口")

}

if alert.DeltaMeaning == "" || alert.DeltaMeaning == "unknown" {

missing = append(missing, "错误率变化口径")

}

return Decision{Evidence: bundle, Missing: missing}, nil

}

以开头那条只有文本的告警为例，即使两路检索都返回结果，AlertWindow 和 DeltaMeaning 仍为空时，Decision.Missing 会带上这两项。need_more 分支据此请求补充；只有检查通过，answerWithEvidence 才调用上一课里的 ChatModel 生成摘要，并使用 EvidenceBundle 中的来源信息。

随后 AppendBranch 读取 Decision.Missing。本例使用NewChainBranch，一次只选择一个 key。need_more 和 answerWithEvidence 都返回同一种 Answer 类型，因此都可以作为这条 Chain 的输出。**两个分支是互斥的处理路径，不是并行结果，也不会把两个分支的输出合并。**

使用 Chain 时要留意类型对齐：每一步的输出要能作为下一步的输入；并行节点的输出是按 key 收集的 map，因此后续整理节点要接收相应结构。AppendParallel 表达“都执行并收集”，语义归纳仍要由后续 Lambda 或 ChatModel 完成。

03

GRAPH

### 三、Graph：节点和边显式描述拓扑

Graph 不用 Append...链式构建，而是先注册有名字的节点，再添加边。它没有与 Chain AppendParallel 一一对应的方法；并行关系通过同一个前置节点连到多个后续节点来表达：

go

g := compose.NewGraph[string, Answer]()

g.AddLambdaNode("parse", compose.InvokableLambda(parseAlert))

g.AddLambdaNode("logs", compose.InvokableLambda(queryLogs), compose.WithOutputKey("logs"))

g.AddLambdaNode("runbook", compose.InvokableLambda(retrieveRunbook), compose.WithOutputKey("runbook"))

g.AddLambdaNode("carry_alert", compose.InvokableLambda(passAlert), compose.WithOutputKey("alert"))

g.AddLambdaNode("assemble", compose.InvokableLambda(assembleEvidence))

g.AddLambdaNode("gate", compose.InvokableLambda(evaluateEvidence))

g.AddLambdaNode("need_more", compose.InvokableLambda(askForMore))

g.AddLambdaNode("answer", compose.InvokableLambda(answerWithEvidence))

_ = g.AddEdge(compose.START, "parse")

_ = g.AddEdge("parse", "logs")

_ = g.AddEdge("parse", "runbook")

_ = g.AddEdge("parse", "carry_alert")

_ = g.AddEdge("logs", "assemble")

_ = g.AddEdge("runbook", "assemble")

_ = g.AddEdge("carry_alert", "assemble")

_ = g.AddEdge("assemble", "gate")

parse同时连到logs 和 runbook，两条独立路径表达并行；后续 assemble 负责接收并整理结果。WithOutputKey 将三路输出包装到不同 key，方便合并。Graph 的多路输入有类型和合并规则：默认情况下，多路输出需要符合 map 合并约定且 key 不冲突；复杂对象可以显式包装或定义合并逻辑。

再从 gate按条件路由：

go

branch := compose.NewGraphBranch(

func(ctx context.Context, d Decision) (string, error) {

if len(d.Missing) > 0 {

return "need_more", nil

}

return "answer", nil

},

map[string]bool{"need_more": true, "answer": true},

)

_ = g.AddBranch("gate", branch)

_ = g.AddEdge("need_more", compose.END)

_ = g.AddEdge("answer", compose.END)

carry_alert 通过 WithOutputKey("alert") 把原告警作为第三路数据送到汇总节点，否则只从日志和手册的输出无法恢复告警窗口等输入字段。这里仍是结构片段：正式程序还要检查每个 Add... 返回的错误。与 Chain 的 AppendBranch 不同，Graph 的 AddBranch 以节点 key 指定分支从哪里开始，图中的其他节点和连线也都由开发者显式安排。

Graph 的表达能力更灵活，适合节点关系复杂、需要检查拓扑或需要循环的流程。循环能力还取决于 Graph 的执行模式；不能仅凭“用了 Graph”就认为流程会自动循环。简单的“查询、整理、判断”链路如果没有这些复杂度，Graph 的显式配置可能比 Chain 更繁琐。

04

WORKFLOW

### 四、Workflow：声明依赖，并映射字段

Workflow 同样使用 AddLambdaNode 等方法添加节点，但节点间的数据关系主要通过 AddInput 声明。它适合业务函数有不同输入结构、需要把上游字段映射到下游字段的 DAG。

例如日志查询只需服务、接口和查询窗口；手册检索只需服务和告警文本。为了让两个函数保留各自的业务输入结构，可以定义：

go

type LogQuery struct {

Service     string

Endpoint    string

QueryWindow string

}

type RunbookQuery struct {

Service string

Raw     string

}

type WorkflowEvidenceInput struct {

Alert   Alert

Logs    []LogEvidence

Runbook []DocEvidence

}

字段级映射可以把Alert 的字段分别组装成这两种查询输入：

go

wf := compose.NewWorkflow[Alert, Answer]()

wf.AddLambdaNode("logs", compose.InvokableLambda(queryLogsByFields)).

AddInput(compose.START,

compose.MapFields("Service", "Service"),

compose.MapFields("Endpoint", "Endpoint"),

compose.MapFields("QueryWindow", "QueryWindow"),

)

wf.AddLambdaNode("runbook", compose.InvokableLambda(retrieveRunbookByFields)).

AddInput(compose.START,

compose.MapFields("Service", "Service"),

compose.MapFields("Raw", "Raw"),

)

wf.AddLambdaNode("assemble", compose.InvokableLambda(assembleEvidenceForWorkflow)).

AddInput(compose.START, compose.ToField("Alert")).

AddInput("logs", compose.ToField("Logs")).

AddInput("runbook", compose.ToField("Runbook"))

两个查询节点都依赖 START，且都不依赖对方；它们因此是独立的 DAG 路径。assemble 把日志输出映射到 Logs 字段，把手册输出映射到 Runbook 字段。完整流程还需要把告警字段映射进汇总输入，并将 assemble 后的证据检查、条件分支和最终输出节点接好。

Workflow 也提供 AddBranch，但要区分控制和数据：Workflow 分支决定哪些后续节点可执行，**不会自动把分支判断节点的输出传给下游**；需要的数据仍由 AddInput 映射。Workflow 固定采用 DAG 执行方式，不支持循环。

分支 API 形状如下。need_more 和 answer 节点还要各自通过 AddInput 声明需要的数据；AddBranch 本身只决定控制路径：

go

wf.AddBranch("gate", compose.NewGraphBranch(route, map[string]bool{

"need_more": true,

"answer":    true,

}))

05

CHOOSING

### 五、怎样选：按流程形状，而不是按名字选

选型从应从场景流程约束去判断。

场景一：主线固定，局部并行和分支 —— 先选 Chain

假设每条告警都按同一规则处理：解析字段后，并行查日志和手册；结果到齐后检查 AlertWindow、DeltaMeaning 以及证据是否存在；有缺口就请求补充，完整时调用 ChatModel。

这条链路的拓扑很稳定，分支条件也能写成代码。Chain 可以用 AppendLambda 串起解析和整理，用 AppendParallel 发起两项查询，再用 AppendBranch 选择补充信息或生成摘要。当前文章的 Chain 示例就是这个场景。

它的优势是构建顺序接近阅读顺序，初期少写节点 key 和连线。代价是并行输出会落在 map[string]any，需要整理步骤把结果变成业务对象；当分支、并行与嵌套子流程不断增加时，链式调用不一定还能一眼看出全图。Chain 可以表达常见并行和分支，但不支持 Graph 那样的循环。

**适合 Chain 的信号：**主流程可以用一两句话说清楚；分支数量有限；没有回边；多数节点的数据类型可以顺接，少量 map 转换有明确的整理 Lambda。

场景二：需要显式展示拓扑，或按条件受控重试 —— 选 Graph

再看同一条告警的一个更复杂版本：先用最近 5 分钟的范围查主日志库；如果没有 trace ID，就逐步扩大查询窗口后重查；最多重试两次，仍无结果就停止并说明证据缺口。这个流程会从查询结果回到同一个判断和查询节点，且每一步由程序根据日志结果和重试次数决定。

把状态写成具体字段后，变化过程就能检查：

| 时点 | RetryCount | QueryWindow | TraceID | 下一步 |
| --- | --- | --- | --- | --- |
| 初始查询前 | 0 | 5 分钟 | 空 | 查询日志 |
| 首查无 trace ID | 1 | 15 分钟 | 空 | 再查日志 |
| 第一次重试无 trace ID | 2 | 60 分钟 | 空 | 再查日志 |
| 第二次重试仍无 trace ID | 2 | 60 分钟 | 空 | 到达上限，转“说明资料不足” |
| 任一次查询找到 trace ID | 保留当前值 | 当前窗口 | tr-... | 查询关联调用并汇总证据 |

具体地，planRetry Lambda 在查询无结果且 RetryCount < 2 时负责把 RetryCount 加一，并将窗口从 5 分钟扩为 15 分钟，再扩为 60 分钟；条件分支读取 TraceID 和 RetryCount，决定汇总、回到查询节点，还是输出缺口。**Graph 不会自动重试或自动增加计数**，回路、状态更新、上限和终止条件都由应用代码定义。

Graph 适合回路、较多分支、多个合流点、需要逐节点审计或希望把子图复用的流程。它也能表达没有循环的普通 DAG。代价是节点 key、边、分支条件和 Fan-In 都要明确维护，类型转换及 map key 冲突也需要设计。Eino Graph 使用 AnyPredecessor 的 Pregel 模式时支持循环；AllPredecessor 的 DAG 模式不支持循环。因此决定使用 Graph 后，还要核对执行模式是否符合拓扑。

**适合 Graph 的信号：**节点图比顺序列表更能解释业务；存在可控回路或多次回查；必须清楚审查每条边和条件；流程规模已经让线性 builder 难以追踪。

场景三：步骤是 DAG，主要难点是不同函数的字段结构 —— 选 Workflow

假设日志 SDK 已有这样的函数：

go

func queryLogs(ctx context.Context, in LogQuery) ([]LogEvidence, error)

手册检索函数则接收另一种结构：

go

func retrieveRunbook(ctx context.Context, in RunbookQuery) ([]DocEvidence, error)

两项工作都从 Alert 取得数据，但日志只需要服务、接口和查询窗口；手册只需要服务和原始告警文本。它们之间没有循环，查完后把结果映射进 WorkflowEvidenceInput。这时 Workflow 可以保持业务函数各自的输入结构，用 AddInput / MapFields 说明来源字段和目标字段，再声明汇总节点依赖两路结果。

Workflow 与 Graph 处于同一层级的编排 API，也可以表达条件分支、并行 DAG、State 和其他编排能力。它突出的设计是把执行依赖和数据映射分开描述。比如，AddBranch("gate", ...) 决定“ask_more”或“answer”哪个节点可运行；分支输出要传给节点哪些字段，仍由该节点的 AddInput 决定。

它适合拓扑无环、业务函数边界清楚、上游输出需要拆分或映射到不同下游字段的流程。代价是要维护字段路径；字段改名后要同步更新映射。当前 Workflow 也不支持让多个上游字段同时映射到同一个下游字段，因此汇总结构仍要设计好，必要时增加专门的组装节点。

**适合 Workflow 的信号：**流程是 DAG；日志、手册、模型等节点已经有不同的业务结构；希望不把业务函数改成通用 map[string]any，又不想写很多纯字段搬运的适配 Lambda；控制依赖和数据流需要分别审查。

放在一起比较

| 判断维度 | Chain | Graph | Workflow |
| --- | --- | --- | --- |
| 最自然的流程描述 | 顺序步骤，附带少量并行和条件分支 | 节点、边和条件组成的拓扑；按执行模式可表达回路 | 无环依赖图和字段级输入映射 |
| billing 告警例子 | 日志/手册并行后，按证据完整度分支 | 按查询结果扩大窗口并回到日志查询，达到上限后说明缺口 | 将 Alert 分别映射成 LogQuery 、 RunbookQuery ，再把结果映射进汇总输入 |
| 并行怎样表达 | AppendParallel ；输出收集成按 key 索引的 map | 多个节点由相同前置节点触发，合流需处理类型和合并规则 | 多个节点声明独立依赖；下游用 AddInput 映射所需数据 |
| 条件分支怎样表达 | AppendBranch ；分支再汇合到后续节点或结束 | AddBranch ；节点和边由开发者显式定义 | AddBranch 控制可执行路径，数据仍单独映射 |
| 循环 | 不支持 Graph 式回路 | 适当执行模式支持 | 不支持 |
| 主要维护成本 | 分支/并行嵌套多时，调用链较难整体审查；并行输出 map 需要整理 | 节点、边、路由、状态和合并规则都要逐项维护 | 字段路径和依赖关系需要同步维护；不能建环 |

一个实用的选择顺序

可以按下面顺序判断：

1**需要循环吗？** 需要时用支持回路的 Graph 执行模式，并为循环设置状态、次数上限和退出条件；不需要则看下一项。

2**函数之间主要靠字段映射连接吗？** 如果是稳定 DAG，且函数各自有不同输入结构，优先评估 Workflow。

3**流程主要是固定主线，只有少量并行和条件路由吗？** 如果是，从 Chain 开始通常更直接。

4**拓扑已经复杂到需要独立检查节点、边和分支吗？** 用 Graph 把控制结构显式展开；必要时也可以把 Chain 或 Workflow 作为子图组合进去。

多个条件可能同时成立，因此一个系统也可以组合几种编排形式。Chain 是 Graph 的简化构建接口；Workflow 与 Graph 在 compose 编排中处于相同层级，侧重点不同。外层可以用 Graph 管理复杂控制流，再把稳定子流程封装成 Chain 或 Workflow。下一步若需要模型根据中间结果动态选择工具，应把这部分放进 Agent Loop；固定业务步骤仍由程序显式编排。

最后把前面几节的 API 语义再对齐一次：**Chain 用 Append... 组织步骤；Graph 用节点和边描述拓扑；Workflow 用依赖和字段映射描述 DAG。并行收集结果，Lambda 负责业务组装，Branch 负责条件路由。**

下一篇将继续看 Eino 如何运行真正由模型参与决策的 Agent Loop，以及工具调用、事件和取消怎样接入执行过程。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzcwMTQyODE0MQ%3D%3D&mid=2247483808&idx=1&sn=699c11cc7303ec16916b2e2be24c352e&chksm=f4a1f962c3d670744b759b8203420456e4c3626c99740eba271ea31aabd4112269d27b888d76
