---
source_url: "https://mp.weixin.qq.com/s?__biz=MzcwMTQyODE0MQ%3D%3D&mid=2247483814&idx=1&sn=50ddeb5ee501b346b41e5c9bb1f94c49&chksm=f4a1f964c3d67072cae438f62c52e4f2112549c1e005178dcda96d36450c0b2bbb18979914af"
title: "AI Agent 入门 10 ｜用 Eino ADK 搭建一个可控的告警诊断 Agent"
account: "胡大头的碎碎念"
published_at: "2026-11-06 07:36:33"
saved_at: "2026-12-28 09:59:56"
sync_id: "art_57d6001c05174d23a37d023b2ab9eb2c"
parse_status: "ok"
---

# AI Agent 入门 10 ｜用 Eino ADK 搭建一个可控的告警诊断 Agent

ALERT

billing 服务的 xx 接口错误率刚升高 10%

告警群里刚出现一条消息：

上一篇介绍了 Eino 的 Chain、Graph 和 Workflow：当程序知道每一步该做什么，可以把流程写成确定的编排。现在换一个场景：排查时先查日志还是先查手册，要看前一条工具返回了什么。此时可以让模型在有限工具集合中选择下一步，用 Eino ADK 的 ChatModelAgent 运行这个循环。

本文沿用同一条告警，串起 Agent 配置、工具执行、结构化结果、Runner 事件和 token 统计。模型只能调用程序注册的工具；程序负责检查参数、证据和最终结果。Instruction 负责告诉模型怎么完成任务，真正的权限边界仍由工具实现和业务代码控制。

本文看点

01

一、从固定流程进入 Agent Loop

02

二、一次告警如何变成多轮消息

03

三、把业务能力注册为工具

01

AGENT LOOP

### 一、从固定流程进入 Agent Loop

对同一条告警，可以选择固定流程，也可以让模型决定工具调用顺序。

| 方案 | 程序事先决定什么 | 告警排查示例 |
| --- | --- | --- |
| Chain、Graph 或 Workflow | 节点、分支和数据传递 | 每次都查日志和手册，再按规则检查证据 |
| ChatModelAgent | 可调用的工具、运行上限和业务规则 | 模型根据当前证据决定先查日志还是先搜手册，再判断是否继续 |

如果顺序固定、判断条件明确，上一篇的编排组件更直接。如果模型确实需要依据观察结果选择下一步，Agent Loop 才有价值。使用 Agent 不等于把整条业务流程交给模型：程序依然限定工具清单、数据范围、次数上限和结果校验。

一次典型的排查过程如下：

![Eino ChatModelAgent 的告警诊断工具调用循环](附件资源/AI%20Agent%20入门%2010%20｜用%20Eino%20ADK%20搭建一个可控的告警诊断%20Agent/img_1.png)

Eino ChatModelAgent 的告警诊断工具调用循环

图里的回路由 ADK 管理：每轮调用模型，模型可能返回工具调用；工具执行后，结果再作为消息送回模型。循环会在模型不再请求工具、某个工具设置了直接返回，或达到迭代上限等条件下结束。模型选择动作，Eino 执行已注册工具，应用校验业务结果。

02

MESSAGE FLOW

### 二、一次告警如何变成多轮消息

假设当前的 queryLogsTool 和 searchRunbookTool 都是只读工具，并且工具结果中带有稳定的证据 ID。Agent 可能按下面的顺序运行：

| 步骤 | 模型或程序的动作 | 消息或状态变化 |
| --- | --- | --- |
| 1 | Runner 接收告警 | 输入消息包含 billing 、 xx 、 错误率升高 10% |
| 2 | 模型选择 query_logs | assistant 消息里出现工具名和参数；此时还没有日志结果 |
| 3 | Eino 执行日志工具 | 工具消息返回日志片段及 ID，例如 LOG-231 |
| 4 | 模型读取观察结果，再选择 search_runbook | 当前消息历史包含告警、日志工具调用和 LOG-231 结果 |
| 5 | Eino 执行手册搜索 | 工具消息返回手册片段及 ID，例如 RB-07 |
| 6 | 模型决定提交结论 | assistant 消息调用 submit_diagnosis ，参数符合结果结构 |
| 7 | Eino 直接返回提交工具结果 | Runner 事件带回 JSON 结果；应用解析并校验证据 ID |

模型发出的工具调用不是工具结果。前者是 assistant 消息中的动作请求；后者由程序执行工具后生成，通常通过 ToolCallID 与对应请求配对。模型只有在读到工具结果后，才能据此决定是否继续调用另一个工具。

03

TOOLS

### 三、把业务能力注册为工具

ChatModelAgent 需要一个支持工具调用的 chatModel，以及实际实现了 tool.BaseTool 的工具。这里的模型适配器由应用已有的 Eino 接入层提供；Agent 代码不依赖某个模型厂商的 SDK。

下面的代码片段使用这些 Eino 包和标准库；chatModel 与两项查询工具由应用初始化后传入：

go

import (

"context"

"encoding/json"

"errors"

"fmt"

"github.com/cloudwego/eino/adk"

"github.com/cloudwego/eino/components/model"

"github.com/cloudwego/eino/components/tool"

"github.com/cloudwego/eino/components/tool/utils"

"github.com/cloudwego/eino/compose"

"github.com/cloudwego/eino/schema"

)

日志和手册工具的参数应表达各自真实需要的字段。例如日志查询需要服务、接口和查询窗口；手册搜索需要服务名和告警文本。工具函数内部还要校验查询时间范围、结果条数和超时，不能把安全边界只写进提示词。

两个检索工具约定返回相同的证据包结构，方便后续核验 ID：

go

type Evidence struct {

ID      string `json:"id"`

Kind    string `json:"kind"` // log 或 runbook

Source  string `json:"source"`

Section string `json:"section"`

Text    string `json:"text"`

}

type EvidenceBatch struct {

Items []Evidence `json:"items"`

}

queryLogsTool 和 searchRunbookTool 可以通过 utils.InferTool 从 Go 入参结构生成工具参数 Schema。两者应把实际返回的证据 ID 保存在本次运行的证据集合中，或者按上面的 EvidenceBatch 结构返回，供最终结果校验。

04

STRUCTURED RESULT

### 四、用一个虚拟工具接收结构化结论

ChatModelAgent的常规最终回答是 assistant 消息文本；只对文本调用 json.Unmarshal，无法保证模型先按指定格式输出。这里沿用 Eino 已经需要的工具调用能力，注册一个只接收结果、不产生外部副作用的 submit_diagnosis 工具。它的 Go 入参定义结果 Schema，Agent 调用它提交最终结论。

结果对象使用通用的AlertAnalysisResult 命名，字段也对应应用真正要处理的内容：

go

type AlertAnalysisResult struct {

Status      string   `json:"status" jsonschema:"description=need_more 或 evidence_ready"`

Summary     string   `json:"summary" jsonschema:"description=基于证据的告警分析摘要"`

EvidenceIDs []string `json:"evidence_ids" jsonschema:"description=本次工具结果中真实存在的证据 ID"`

Missing     []string `json:"missing" jsonschema:"description=仍需补充的信息"`

}

func NewBillingDiagnoser(

ctx context.Context,

chatModel model.BaseChatModel,

queryLogsTool tool.BaseTool,

searchRunbookTool tool.BaseTool,

) (adk.Agent, error) {

submitDiagnosisTool, err := utils.InferTool(

"submit_diagnosis",

"提交最终告警分析结果；只回传结果，不修改外部系统",

func(ctx context.Context, input *AlertAnalysisResult) (*AlertAnalysisResult, error) {

return input, nil

},

)

if err != nil {

return nil, err

}

return adk.NewChatModelAgent(ctx, &adk.ChatModelAgentConfig{

Name:        "billing_diagnoser",

Description: "根据 billing 告警查询日志和手册",

Instruction: `查询阶段只使用 queryLogsTool 和 searchRunbookTool 这两个只读工具。

完成证据收集后，必须调用 submit_diagnosis 提交结果。

证据不足时 status 填 need_more，并列出 missing；证据足以支撑结论时才填 evidence_ready。

evidence_ids 只能使用工具实际返回的 ID。不要推断“升高 10%”的统计口径。`,

Model: chatModel,

ToolsConfig: adk.ToolsConfig{

ToolsNodeConfig: compose.ToolsNodeConfig{

Tools: []tool.BaseTool{

queryLogsTool,

searchRunbookTool,

submitDiagnosisTool,

},

},

ReturnDirectly: map[string]bool{

"submit_diagnosis": true,

},

},

MaxIterations: 6,

})

}

InferTool 根据输入结构生成工具参数 Schema，并将工具返回值编码成工具结果。这里模型的 submit_diagnosis 工具调用参数就是结构化结论；工具把同一个结构回传为 JSON。工具调用协议约束了模型提交的数据形状，应用仍需在收到结果后校验枚举、必填字段和证据 ID。

05

RUN

### 五、启动一次告警诊断

NewBillingDiagnoser 把工具列表、任务指令和循环上限一起交给 ADK。初始化后，传入告警文本启动 Runner：

go

func handleBillingAlert(

ctx context.Context,

chatModel model.BaseChatModel,

queryLogsTool tool.BaseTool,

searchRunbookTool tool.BaseTool,

) error {

agent, err := NewBillingDiagnoser(ctx, chatModel, queryLogsTool, searchRunbookTool)

if err != nil {

return err

}

result, totals, err := collectRun(ctx, agent, "billing 服务的 xx 接口错误率刚升高 10%")

if err != nil {

return err

}

fmt.Printf("status=%s summary=%s evidence=%v missing=%v\n",

result.Status, result.Summary, result.EvidenceIDs, result.Missing)

fmt.Printf("prompt=%d completion=%d total=%d\n",

totals.Prompt, totals.Completion, totals.Total)

return nil

}

ReturnDirectly 表示执行 submit_diagnosis 后直接将工具结果作为 Agent 返回，不再请求模型把同一结论改写成一段自由文本。MaxIterations: 6 限制 Agent 的循环次数，不是 token 预算，也不保证模型一定在六轮内完成排查；若达到上限仍没提交结果，应用应把它作为未完成运行处理。

这段 Instruction 只提供任务规则。真正允许调用哪些能力，取决于 ToolsNodeConfig.Tools 注册了什么；参数范围、权限、限流与超时，应由工具实现和服务端策略执行。

06

EVENTS

### 六、消费 Runner 事件，解析最终结果

NewChatModelAgent创建的是 Agent；应用通过 adk.NewRunner 启动一次运行，再从 AsyncIterator 逐个读取 AgentEvent。在非流式示例里，消息可以直接通过 GetMessage() 取出。

事件中，assistant 角色表示模型输出，tool 角色表示工具执行结果。下面的消费逻辑在读取每条 assistant 消息时累计用量；从 submit_diagnosis 工具结果中取得 JSON；从查询工具结果中收集实际证据 ID。

go

type TokenTotals struct {

Prompt     int

Completion int

Total      int

}

func (t *TokenTotals) Add(msg *schema.Message) {

if msg == nil || msg.ResponseMeta == nil || msg.ResponseMeta.Usage == nil {

return

}

usage := msg.ResponseMeta.Usage

t.Prompt += usage.PromptTokens

t.Completion += usage.CompletionTokens

t.Total += usage.TotalTokens

}

func collectRun(

ctx context.Context,

agent adk.Agent,

alertText string,

) (*AlertAnalysisResult, TokenTotals, error) {

var totals TokenTotals

var resultJSON string

evidenceIDs := make(map[string]struct{})

runner := adk.NewRunner(ctx, adk.RunnerConfig{

Agent:           agent,

EnableStreaming: false,

})

iter := runner.Query(ctx, alertText)

for {

event, ok := iter.Next()

if !ok {

break

}

if event.Err != nil {

return nil, totals, event.Err

}

if event.Output == nil || event.Output.MessageOutput == nil {

continue

}

messageOutput := event.Output.MessageOutput

msg, err := messageOutput.GetMessage()

if err != nil {

return nil, totals, err

}

if messageOutput.Role == schema.Assistant {

totals.Add(msg)

continue

}

if messageOutput.Role != schema.Tool {

continue

}

if messageOutput.ToolName == "submit_diagnosis" {

resultJSON = msg.Content

continue

}

// 示例约定两个查询工具都返回 JSON EvidenceBatch。

var batch EvidenceBatch

if err := json.Unmarshal([]byte(msg.Content), &batch); err == nil {

for _, evidence := range batch.Items {

evidenceIDs[evidence.ID] = struct{}{}

}

}

}

if resultJSON == "" {

return nil, totals, errors.New("Agent 未提交结构化诊断结果")

}

var result AlertAnalysisResult

if err := json.Unmarshal([]byte(resultJSON), &result); err != nil {

return nil, totals, fmt.Errorf("解析诊断结果失败: %w", err)

}

if err := validateResult(result, evidenceIDs); err != nil {

return nil, totals, err

}

return &result, totals, nil

}

结果校验由应用代码完成。它检查允许的状态值、缺口描述和证据 ID 是否来自本轮工具结果：

go

func validateResult(

result AlertAnalysisResult,

evidenceIDs map[string]struct{},

) error {

switch result.Status {

case "need_more":

if len(result.Missing) == 0 {

return errors.New("need_more 状态必须列出缺少的信息")

}

case "evidence_ready":

if len(result.EvidenceIDs) == 0 {

return errors.New("evidence_ready 状态必须包含证据 ID")

}

default:

return fmt.Errorf("未知的 status: %q", result.Status)

}

for _, id := range result.EvidenceIDs {

if _, ok := evidenceIDs[id]; !ok {

return fmt.Errorf("结果引用了本轮未检索到的证据: %s", id)

}

}

return nil

}

如果工具没有返回约定的 EvidenceBatch JSON，收集器就拿不到证据 ID，应用也无法声称引用已经核验。此时应修正工具输出协议，或在工具执行时把证据 ID 写入本次运行专属的登记器。不能让模型自己提供一份“已验证 ID 列表”再拿这份列表验证模型。

对当前告警，如果日志和手册都没有提供统计窗口或对比基线，合理结果可能是：

json

{

"status": "need_more",

"summary": "错误率升高 10% 的统计口径尚不明确，现有证据不足以判断变化幅度。",

"evidence_ids": ["LOG-231", "RB-07"],

"missing": ["告警统计窗口", "错误率对比基线或阈值口径"]

}

这个 JSON 是工具调用结果经程序解析和校验后的业务对象。它保留了缺口，也没有把“10%”擅自解释成相对增长或百分点变化。

07

TOKEN USAGE

### 七、怎样理解 token 统计

Agent 一轮任务可能触发多次模型生成。假设第一次调用模型选择查日志，第二次读取日志后选择搜手册，第三次提交诊断；三条 assistant 消息分别携带的 ResponseMeta.Usage 都应累计。工具消息本身不代表模型生成，不从工具结果内容估算 token。

例如三次模型响应分别返回 prompt/completion：500/100、900/80、1300/120。本次运行合计 prompt=2700、completion=300。第二、三次请求通常会再次携带部分历史消息，所以应累计服务端每次请求返回的 prompt 用量，不能把重复上下文去重。

schema.Message.ResponseMeta.Usage 可能为空，模型适配器也可能不填用量。此时上述累计只代表“本次事件流中实际收到的 token 数据”，不能当成供应商的完整账单。如果检索工具内部又调用了模型，或应用使用了未向主 Runner 转发的子 Agent/摘要调用，还要在那些模型调用边界另行记账。

MaxIterations 限制循环轮数；token 累计反映已经报告的消耗。若需要预算控制，应在运行账本中按每次调用检查余额，并为单次请求设置输出上限。调用失败或中断时若服务端没有返回 usage，应用侧无法凭空恢复确切 token 数。

08

BOUNDARIES

### 八、Agent 的控制边界

这条链路里，模型负责根据当前证据选择下一步；框架负责把模型工具调用送到已注册的工具并把结果写回 Agent 消息；应用负责确定工具许可、输入范围、超时、循环上限、结构校验、证据核验和观测记录。

工具 Schema 能让模型更清楚地表达参数，但不等同于授权校验。Instruction 可以要求只读查询，却不能阻止某个已注册的写工具被模型调用；因此危险工具不应注册给这条 Agent，工具函数仍要做参数和权限检查。

结构化输出也只解决结果形状。submit_diagnosis 的字段类型可以由 Go 入参 Schema 表达；status 的合法枚举、证据引用范围和“结论是否被证据支持”，仍要由程序校验。即便 ID 存在，也只能证明它来自本轮结果，不能单凭 ID 证明结论正确。

∞

THE END

### 结语

从最小 RAG 到 Chain、Graph、Workflow，再到 ChatModelAgent，关键变化是下一步由谁决定：固定步骤交给编排代码；需要根据观察结果选择工具时，让 Agent 在有限能力中作出选择。无论哪一种，工具边界、停止条件、最终结果校验和运行用量都需要应用明确负责。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzcwMTQyODE0MQ%3D%3D&mid=2247483814&idx=1&sn=50ddeb5ee501b346b41e5c9bb1f94c49&chksm=f4a1f964c3d67072cae438f62c52e4f2112549c1e005178dcda96d36450c0b2bbb18979914af
