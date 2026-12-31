---
source_url: "https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ%3D%3D&mid=2650459960&idx=1&sn=b37700e46cb7e80ecc5185c0b2cf2709&chksm=bf16964c4f0b0fc5710b0cd56ca3f41e37a4f46df46221daa8637ebf5054c0b03b1704a47df9"
title: "LangChain实战复盘：如何把LangSmith Chat改造成常驻Agent"
account: "AINLP"
published_at: "2026-12-24 20:16:56"
saved_at: "2026-12-25 10:45:50"
sync_id: "art_e21f1543748a4143971206ae66653d0b"
parse_status: "ok"
---

# LangChain实战复盘：如何把LangSmith Chat改造成常驻Agent

本文译自LangChain官方博客《How we rebuilt LangSmith Chat into a persistent agent》，作者为Vishnu Suresh与Tom Nguyen。文章完整记录了LangChain团队把问答型聊天机器人LangSmith Chat与LangSmith Engine合二为一、改造成常驻Agent（Persistent Agent）的一线工程实践，涵盖首笔5万行PR起步的跨语言重写评测防回归体系、托管运行时与沙箱调度、基于MCP按需搜索砍掉约2.47万行工具代码，以及接入Slack团队群聊后如何解决多用户权限隔离、凭据续期和“什么时候该闭嘴”等真实难题，以下是全文翻译。

随着模型和Agent Harness在长时运行任务上的能力不断增强，人们交给Agent的目标也越来越大。这正是常驻Agent（Persistent Agents）的用武之地：它们始终在线，围绕特定结果持续推进，并拥有完成工作所需的团队协作渠道、工具与上下文。

在LangChain内部，我们自己的Agent也在朝这个方向演进。LangSmith Chat最初只是一个用来回答Agent追踪日志（trace）问题的聊天机器人。你可以给它提一次性请求：“为什么我们的客服Agent把这个工单转给了人工？”但它很难胜任长周期、目标导向的分析工作，比如“帮我们的客服Agent提高自主解决工单的比例”，或者“每天给我汇总一次最常见的用户请求”。

正因如此，我们将LangSmith Chat与LangSmith Engine合二为一。现在，用户可以在聊天界面里直接使用常驻Agent的能力，它具备三个特征：

- 目标导向（Goal-oriented） ：用户可以要求Engine设定目标，Engine会通过扫描生产环境trace持续推进目标，并给出对应的Agent改动建议。
- 主动执行（Proactive） ：用户可以委托Engine开展持续分析、定期跟进汇报，并代为配置告警、看板、监控器等各类LangSmith资源。
- 多人协作与多端触达（Multiplayer and multi-surface） ：我们将Engine接入了Slack，让整个团队都能在日常沟通的场景里与它协同排查并持续改进Agent。

以下是我们的具体做法，以及一路总结出的经验。

## 第一部分 打造胜任复杂工作的Agent

用户现在可以直接与Engine对话，让它在LangSmith里与你并肩工作：大规模分析数据、构建评测器与数据集、搭建在线评测和告警。我们将其构建在LangSmith平台其余组件之上，并提炼出四套可以直接复用到你自家Agent上的工程模式。

![LangSmith Engine对话层、Managed Deep Agents运行时与LangSmith MCP服务端的整体架构图](附件资源/LangChain实战复盘：如何把LangSmith%20Chat改造成常驻Agent/img_1.png)

LangSmith Engine对话层、Managed Deep Agents运行时与LangSmith MCP服务端的整体架构图

### 先建真实评测再放手改代码

增加这些能力意味着要对Engine的运行时和代码库动大手术，其中就包括一次从TypeScript到Python的彻底重写——开局第一个Pull Request就高达50,000行代码。Agent很难安全地修改。一条修好某个问题的提示词微调，往往会在别处引发隐蔽故障，而且通常只有终端用户真正用起来才会暴露。

正是靠一套扎实的评测集与评测框架，我们才不到一个月就完成了全部改造，且没有对用户造成负面影响。四个关键设计让我们敢于信任这套评测：

- 任务源自真实使用场景 ：61个评测任务反映了用户真正会向Engine提的问题及其频率，包括用户手打的问题、点击过的推荐提示词、生产环境出现过的故障（其中5个最初就是Engine自己发现的），以及少量线上流量尚未覆盖但预先设计的用例。
- 每次改动都在固定版本的LangSmith实例上运行 ：每次评测都会拉起独立的Harbor沙箱，里面是从锁定快照恢复出来的完整LangSmith后端。Engine每次都用生产代码去跑同一份数据集，这样分数变化就一定说明是Agent变了，而不是底层数据变了。
- 同时考核结果与过程路径 ：由LLM-as-a-judge对照“是/否”清单审查完整执行轨迹，同时用代码评测器检查Engine实际改了什么。只把正确步骤说得头头是道、却没有真正执行，是过不了关的。
- 先测试判分检查项，再用来测线上Agent ：每道任务都配有一个正确答案和一个看起来像模像样的错误答案；在正式跑评测前，检查项必须先对前者放行、对后者拦截。

举个例子：有一道评测任务会打开一条trace，其中某个Agent根本没读搜索结果就作答了，因为搜索返回体积过大，被静默替换成了一个占位符。Engine必须准确识别出这一点才能通过；如果它在每一步都执行成功的情况下误判成“工具报错”，就会判负。

![每次改动在锁定快照恢复的LangSmith沙箱中执行61项真实任务的四步评测流程图](附件资源/LangChain实战复盘：如何把LangSmith%20Chat改造成常驻Agent/img_2.png)

每次改动在锁定快照恢复的LangSmith沙箱中执行61项真实任务的四步评测流程图新旧版本并排跑同一批任务，任何能力回退都会立刻体现在评测分下降上。你也可以用LangSmith的数据集（datasets）与实验（experiments）为自己的Agent搭出同样的评测闭环。

### 运行在专为常驻Agent打造的基础设施上

Engine的对话服务运行在Managed Agents之上——也就是开发者自己也可以用来部署Agent的同一套运行时。它为我们提供了按对话隔离的代码执行沙箱，以及处理长链条多步骤问题的子Agent（subagent），同时自带长对话摘要压缩、定时任务调度，以及随每次发版自动部署的能力。如果没有这套底座，这些设施我们都得自己从头造轮子并长期维护。正是它让Engine能够接手大规模分析、按计划定期回访检查，还能在自定义应用自己的沙箱里直接编辑应用，而我们无需亲自维护这一整套底层代码。

沙箱是最直观的例子。每条对话都会分到一个独立的LangSmith沙箱，里面不存任何凭据，且网络访问受限。Engine可以把你的运行记录拉进去，用Python做统计分析、画图表，全程代码既碰不到我们的服务器，也接触不到你的密钥。定时检查同理：每一个定时任务都归属于发起该请求的用户本人，运行时只使用该用户的权限，不借用任何他人的权限。

如果你的Agent也需要沙箱、子Agent或定时调度，直接部署到Managed Agents就能获得同样的能力。

### 给Agent一套可扩展的工具接入方式

Engine调用的LangSmith工具全部来自LangSmith MCP Server——与你自己的Agent和编程助手接入的是同一个服务。它以提问用户的身份调用该服务端，因此权限边界完全与用户本人一致。在Engine这样的规模下，两项设计让这套架构跑通了：

- 工具按需搜索（Tool search） ：大约100个工具的Schema如果全部塞进上下文，每次模型调用都会凭空多出约20k token。改用延迟加载（deferred loading）后，只把模型主动搜出来的那几个工具发过去。
- 零改造成本获得新工具 ：当MCP服务端新增了在线评测和自动化规则工具时，Engine在上线当天就能直接调用，自身一行代码都不用改。

![通过MCP服务端工具延迟加载与按需搜索接入LangSmith工具的示意图](附件资源/LangChain实战复盘：如何把LangSmith%20Chat改造成常驻Agent/img_3.png)

通过MCP服务端工具延迟加载与按需搜索接入LangSmith工具的示意图现在Engine能调用的工具数量接近原来的三倍，但我们自己只需要维护其中16个——全是只有聊天Agent才用得上的操作，比如把你跳转到某个页面或在Slack里发回复。其余工具全部由MCP服务端提供，这也让我们直接删掉了大约24,700行手写工具代码。

我们现在定了一条铁律：凡是Agent需要调用的LangSmith操作，一律进MCP服务端，这样所有Agent都能共享。你也可以把这条原则用到自家产品上，LangSmith Remote MCP就是一套现成范例。

### 让Engine自己抓出最难发现的隐蔽Bug

最糟糕的Agent Bug从来不会抛异常。某一步返回“成功”，最终回答看着也合情合理，日志里干干净净，你往往只能等用户找上门来才知道出事了——甚至根本没人会告诉你。人眼不可能逐条翻完所有trace，但Engine可以。我们把Engine自己的运行trace送进一个专门的LangSmith项目，让Engine像监控客户Agent一样盯着自己。它会持续筛查新trace里的异常迹象，跨多条trace追查疑似问题，再把结果聚合成附带trace证据的Issue；一旦根因清晰，甚至能直接给出修改方案，直到提起Pull Request（关于Engine如何大规模执行这一流程，可参见《How we built LangSmith Engine》一文）。

![Engine自动排查自身trace发现问题并起草修复PR的案例示意图](附件资源/LangChain实战复盘：如何把LangSmith%20Chat改造成常驻Agent/img_4.png)

Engine自动排查自身trace发现问题并起草修复PR的案例示意图举个Engine自己抓出来的真实故障：当一段长回复刚好在工具调用中途撞上模型的输出长度上限时，解析器把只写了一半的参数强行闭合，于是这次工具调用竟然继续执行了。结果一次写文件操作在半截被截断，硬生生落盘了半份文件，还汇报“执行成功”。Engine自己查明了根因并起草了修复代码，我们评审后直接合入上线。

![Engine监控自身trace、归类Issue并提PR修复的闭环示意图](附件资源/LangChain实战复盘：如何把LangSmith%20Chat改造成常驻Agent/img_5.png)

Engine监控自身trace、归类Issue并提PR修复的闭环示意图你也可以用Engine来改进自己的Agent：告诉它你的改进目标，让它持续产出有针对性的优化建议。

## 第二部分 把Engine放进团队工作流

现在，用户可以直接在Slack里和Engine对话，完成在LangSmith界面里能做的全部工作。把这套能力搬进Slack，核心工程量其实集中在三件事：搞清楚是谁在提问、这个人能看什么数据，以及Agent什么时候根本不该插嘴。

![Engine在Slack群聊中处理每一轮请求的完整流转图](附件资源/LangChain实战复盘：如何把LangSmith%20Chat改造成常驻Agent/img_6.png)

Engine在Slack群聊中处理每一轮请求的完整流转图

### 在问题被提出来的地方直接作答

现在有人在Slack话题串里问“客服机器人为什么老出错”，Engine就能在原话题串里直接回复。只要在频道里 `@LangSmith Engine` ，或者给它发私信，就能发起排查。被提及后，它会先通读整个话题串，基于已有讨论上下文起步，而不是面对一张白纸，还能在回复里直接 `@` 负责这个Agent的同事。

### 始终以提问者本人身份行动

在LangSmith的Web界面里，身份管理很简单：聊天面板就跑在你的登录会话里，权限由管理员统一控制。但Slack完全不同——同一个机器人待在满是不同权限成员的群里。最省事的做法是给机器人配一把全局服务密钥（service key），用它回答所有人的问题；可一旦这么做，机器人就成了权限漏洞，群里任何人都能借它的嘴读到机器人能读的一切数据。因此我们立下一条底线，让**Engine自身不持有任何权限**，每一轮运行都必须以发消息的那个人本人的身份执行。死守这条底线带来了三个工程难题。

**第一，Slack用户不等于LangSmith用户**。Slack只会告诉Engine：工作区 `T456` 里的用户 `U123` 发了一条消息。这个ID对LangSmith毫无意义，而且同一个用户ID可能出现在两个不同的Slack工作区里；同一个人也可能同时隶属于多个LangSmith工作区。如果要自己打通两套系统，我们就得从头实现：

- 一张跨系统用户映射表
- 一套完整的OAuth授权流程
- 每位用户凭据的加密存储
- Token刷新与吊销机制

这些全是事关安全的核心代码，跟Agent本身毫无关系，而且只要有一处出Bug，就可能把某人的敏感数据直接泄进公共群聊。

Agent Auth把这一层封装成了现成服务。每位Slack用户都会映射为一个主体（principal），由提供方Slack、签发方Slack工作区和主体标识用户ID三元组唯一标识，彻底避免不同Slack工作区之间的身份冲突。用户登录LangSmith时选择好目标工作区，授权结果会作为一条授权记录（grant）存到该主体下。每轮对话启动时，Engine用这条grant换取一个已限定在该工作区范围内的OAuth访问令牌，整轮所有LangSmith调用都携带这个令牌。LangSmith的API随后会像在Web界面里一样严格校验该用户的权限。Engine自己不存用户表，也不存任何凭据。

**第二，深度排查的耗时往往超过凭据有效期**。我们希望采用短时效Token，这样万一泄露也能把影响面压到最小；但一次复杂调查的运行时间可能比单个Token的寿命更长。为此，Engine从不持久保存Token，而是每次需要时现场获取。当正在使用的Token临近过期，Agent会自动暂停，由Worker重新换取一枚新Token，然后从断点接着往下跑——单轮内最多可无缝续期20次。至于长期有效的Slack机器人Token，则绝不允许进入Agent上下文：因为Agent的输入会被做检查点（checkpoint）和trace记录，一旦放进去就会同时落进日志和快照。所有读取Slack的操作全部放在Agent外部完成。

**第三，同一个话题串里可能混着多名不同权限的用户**。设想这样一个场景：拥有生产项目查看权限的Jamie在话题串里问Engine客服机器人报错率为什么飙升，Engine基于生产trace给出了数据。接着，只有预发布环境（staging）权限的Dev在同一个话题串里回复：“ `@LangSmith Engine` 是哪些工具在报错？”如果整个话题串共用同一条Agent对话上下文，Dev这一轮就会继承Jamie的对话记忆，顺带拿到他原本无权拉取的生产环境数据。

因此，在同一个Slack话题串背后，Engine会**按人拆分独立的Agent对话**，对话ID由工作区、频道、话题串和用户四个维度共同派生。Jamie的消息进Jamie的对话，Dev的消息进Dev的对话，服务端只允许对应所有者读取或继续各自那条会话。Dev这一轮依然能看到Slack话题串本身的内容（包括Engine之前在群里回复Jamie的话，因为Dev本来就在Slack里看得到），但所有新发起的数据查询都严格按Dev的权限执行。哪怕Dev问的是和Jamie一模一样的问题，拿到的也只会是staging环境的结果，绝不会越权读到Jamie的生产数据。

![Jamie Chen在Slack中@LangSmith Engine后，机器人仅对其本人弹出LangSmith登录授权提示以按个人权限作答的界面示意](附件资源/LangChain实战复盘：如何把LangSmith%20Chat改造成常驻Agent/img_7.png)

Jamie Chen在Slack中@LangSmith Engine后，机器人仅对其本人弹出LangSmith登录授权提示以按个人权限作答的界面示意你同样可以通过Agent Auth，为自己的Agent加上这套按人隔离的身份与权限机制。

### 懂得什么时候该保持沉默

Engine只在消息很可能是对它说的时候才插话，因为在团队群里话太多的Agent很快就会被静音。人们在话题串里接着聊时经常不会每次都 `@` 机器人，所以在Engine已经回复过的话题串中，一条未带 `@` 的新消息会先交给一个小型判断模型，由它评估这句话是不是在找机器人。人与人之间的讨论，就留给人与人自己聊。

![未带@提及的群聊消息经小型判断模型过滤决定是否回复的流程图](附件资源/LangChain实战复盘：如何把LangSmith%20Chat改造成常驻Agent/img_8.png)

未带@提及的群聊消息经小型判断模型过滤决定是否回复的流程图就算决定要回答，Engine也必须通过显式调用 `slack_reply` 工具才能发言——这套模式借鉴自我们的内部Agent Robin。该工具的描述里直接写死了回复规范：默认用一句话交代结论并附链接，仅在数据确有必要时才附加Slack原生图表或表格。草稿笔记以及“要不要我也顺便帮你……？”这类客套追问全都被拦在话题串之外；同时我们还配了一个配套工具，让Engine可以明确选择“什么都不说”。如果想照搬这套做法，只需给Agent配一个回复工具、一个静默工具，并把发言纪律写进工具描述里。

### 把一次性提问变成持续推进的工作

普通聊天在回答发出的那一刻就结束了。而常驻Agent必须在所有人离开话题串后继续干活：明天再去复查一遍指标、有变化时主动发群通知、任务达标后自动收手。要做到这一点，必须跨过三道坎。

**第一，没有人在群里盯着时，活儿也得照常跑**。持续型工作需要两样普通聊天请求给不了的东西：一个能扛长任务的Worker，和一个能按时间触发的调度器（scheduler）。这两样我们都直接从Managed Agents拿来就用，省去了自建成本。

- Worker ：Slack要求几秒内必须回执响应，而一次深度调查可能跑上好几分钟，因此每条Slack消息都会转成后台任务执行。Webhook立刻返回，后台运行独立于接收请求的服务器持久存在。任务还没跑完时用户又发来第二条消息，会自动排队等待，而不是和第一条抢状态。如果Worker中途挂了，重试机制会如实告知用户，不会闷声把请求重复跑两遍。在任务内部，Engine还能把耗时的查询派给子Agent、在跨轮持久化的沙箱里跑数据分析，并在对话快撑满上下文窗口时自动摘要压缩早期消息。
- 调度器 ：“5分钟后再看一眼”“每周一上午9点汇报”“接下来24小时帮我盯着这个指标”，全都会在同一套运行时上创建为Cron定时任务——支持单次检查、周期重复，或带截止日期的周期检查。每个定时任务都绑定到发起人和来源Slack话题串。触发执行时，它会像实时对话一样以发起人身份过一遍完整的权限校验；如果发起人之后失去了访问权限，任务会自动删除自己并在话题串里说明原因。定时任务在最后一次执行前也会先自删，防止重试导致重复发消息。

**第二，得记住上一次跑出来的结果**。一份周报有没有价值，关键看它知不知道上周发生了什么。定时检查就跑在原始请求所在的那条对话里，天然带着自己历次运行的结果；同时它在触发那一刻还会重新拉取Slack话题串的最新记录，把同事们后来补充的讨论一并看进去。要不要发消息由模型自己裁决：如果对比上次结果没什么新情况，就调用“保持沉默”工具不打扰大家；一旦满足停止条件，它自己就会关掉定时任务。周一如果风平浪静，群里就不会收到废话周报。

**第三，不是所有事都该唤醒Agent去跑**。每隔5分钟叫醒一次大模型、只为判断一个数字有没有超过10%，纯属浪费。Engine会为不同需求挑成本最低的执行原语：

- 固定阈值类需求 ：比如“点踩率超过10%告诉我”，直接落成一条发往该频道的LangSmith告警规则，且只在你点击确认按钮后才创建。
- 每次需要综合判断类 ：落成定时检查任务。
- 开放式结果目标 ：比如“帮这个Agent解决更多工单”，落成一条Engine目标。Engine会先在话题串里向你追问，把衡量指标敲定下来，再把目标交给Engine的持续排查闭环去推进。

![Dev Patel设定的每周一上午9点定时检查任务在Slack频道自动发送周报与指标对比表的示例](附件资源/LangChain实战复盘：如何把LangSmith%20Chat改造成常驻Agent/img_9.png)

Dev Patel设定的每周一上午9点定时检查任务在Slack频道自动发送周报与指标对比表的示例当用户让你自家的Agent“帮我盯着某件事”时，不妨给它配上创建告警和定时任务的工具，把每个任务绑定到发起人身份，并允许Agent在确实没什么值得汇报时选择沉默。

## 用同样的方式构建你的Agent

把Engine扩展成一个随时随地可唤起的常驻Agent，让我们沉淀出几条可直接复用于日常Agent开发的经验：

- 先建评测集再动手 ：既评Agent说了什么，也评它实际做了什么，后续每一次大改动成本都会大幅降低。可以从LangSmith Evaluation起步。
- 砍掉重复造基础设施的包袱 ：用托管运行时现成的沙箱、子Agent和定时调度，把精力花在交付功能上，而不是运维底座。可参考LangSmith Managed Agents。
- 产品能力只向Agent暴露一次 ：把产品封装在MCP服务端后面，让你自己的Agent也作为它的客户端，这样外部所有Agent都能同步获得同一套工具。可参考LangSmith MCP Server。
- 始终以用户身份执行，多人频道里尤其如此 ：在团队群聊里赢得信任的前提，是分得清谁在发问、他能看什么，以及何时保持沉默。可参考Agent Auth。
- 用Agent来改进Agent ：把所有运行轨迹记录下来，让Engine替你揪出那些本来只能等用户投诉才会发现的隐蔽Bug。可参考LangSmith Engine。

## 立即体验

你现在就可以在LangSmith中直接与Engine对话：点击任意页面上的Engine图标即可打开。如果你此前用过LangSmith Chat，现在在同一个位置找到的就是Engine。

如需在Slack里使用，只需点击Engine顶部横幅关联LangSmith Engine应用，随后在任意频道 `@LangSmith Engine` 即可。

如果你是LangSmith新用户，我们的Plus套餐与Engine用量截至12月31日均免费开放。

## 相关链接

- 原文链接：https://www.langchain.com/blog/how-we-rebuilt-langsmith-chat-into-a-persistent-agent
- LangSmith Managed Agents文档：https://docs.langchain.com/langsmith/python/managed-agents-overview
- LangSmith Engine文档：https://docs.langchain.com/langsmith/engine

---
原文链接：https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ%3D%3D&mid=2650459960&idx=1&sn=b37700e46cb7e80ecc5185c0b2cf2709&chksm=bf16964c4f0b0fc5710b0cd56ca3f41e37a4f46df46221daa8637ebf5054c0b03b1704a47df9
