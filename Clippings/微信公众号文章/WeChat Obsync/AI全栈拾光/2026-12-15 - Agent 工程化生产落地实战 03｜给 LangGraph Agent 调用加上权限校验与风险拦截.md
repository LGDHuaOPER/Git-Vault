---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484615&idx=1&sn=a2571cb1f1101c434c288f334ad380bc&chksm=f0cbbbf4c7bc32e257fc18b88f4c26edead551a525ad386b844dce24f857e4a8d3cc129afccf"
title: "Agent 工程化生产落地实战 03｜给 LangGraph Agent 调用加上权限校验与风险拦截"
account: "AI全栈拾光"
published_at: "2026-12-15 09:06:00"
saved_at: "2026-12-17 17:01:46"
sync_id: "art_36fd50d528d04d1e853b4ac1da8405b4"
parse_status: "ok"
---

# Agent 工程化生产落地实战 03｜给 LangGraph Agent 调用加上权限校验与风险拦截

AI全栈转型·企业级工程化落地实战篇

上回咱们把状态持久化落地了，对话断了能续、服务重启不丢，系统的基础稳定性已经到位。但真要往生产环境放，还有一道坎必须过：权限和风险控制。

> 上回：Agent 状态持久化
> AI全栈拾光 公众号：AI全栈拾光 [Agent 工程化生产落地实战 02｜已有 LangGraph Agent 实现状态持久化：服务重启不丢失](https://mp.weixin.qq.com/s/tQfX29DlbB2KmbdHtzpMEw)

咱们做传统业务系统这么多年，上线前一定会过一遍权限设计：谁能看什么数据、谁能做什么操作，都得清清楚楚。Agent 系统其实更要注意——毕竟 Agent 会自主判断、自主调用工具，如果权限没管好，轻则越权查数据，重则误操作业务数据，麻烦很大。

今天咱们就把做业务系统的权限思路平移过来，从入口到工具再到内容，搭三层防护，给咱们的客服 Agent（可查看之前客服实现文章[链接](https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg==&mid=2247484349&idx=1&sn=97514df25727dde6cfae071ffd430a67&scene=21#wechat_redirect)）套上权限和风控的笼子。既不影响正常使用，又能把风险锁在可控范围内。

![](附件资源/Agent%20工程化生产落地实战%2003｜给%20LangGraph%20Agent%20调用加上权限校验与风险拦截/img_1.png)

## 一、为什么 Agent 系统更要重视权限风控

很多人做 Demo 的时候不会想这些，反正就是自己调着玩。但只要对接真实业务、面向真实用户，权限问题就绕不开。

我自己梳理下来，核心是三个场景的诉求：

第一，数据权限要隔离。

客服场景里，普通用户只能查自己的订单，运营可以查对应店铺的订单，管理员才能看全量数据。不能谁来问都能查到所有订单信息，这和咱们业务系统里的数据行级权限是一个道理。

第二，操作权限要分级。

一线客服只能查询订单、解答政策，不能直接执行退款、改订单这类操作；主管以上角色才能审批操作。如果所有用户都能调用所有工具，迟早要出问题。就像咱们后台系统的按钮级权限，不同角色看到的、能点的功能不一样。

第三，风险行为要拦截。

除了主动的权限控制，还要防被动的风险，比如提示词注入——用户故意输入一段指令，试图让 Agent 绕过限制、执行越权操作。输入和输出两端都要有过滤，和咱们做系统的输入校验、输出脱敏是一套思路。

说白了，这些都不是什么 AI 时代的新课题，就是传统系统权限设计的延伸，只是执行主体从人变成了 Agent，逻辑和原则完全通用。

## 二、三层防护体系：从外到内逐层收窄

我自己落地的时候，是按从粗到细分了三层，和咱们传统系统的 “网关鉴权→业务权限→数据校验” 思路一致。越往里，校验越细。

### 第一层：入口层身份鉴权

最外层的第一道门，先确认 “你是谁”。

所有请求进来，先校验身份和调用凭证，身份不合法直接拦在外面，根本进不了 Agent 流程。对应咱们以前的接口鉴权、API密钥校验，是成本最低、拦截范围最广的一层。

### 第二层：工具层权限校验

中间层的核心控制，确认 “你能不能用这个功能”。

身份合法之后，也不是所有工具都能随便调。根据用户的角色、权限范围，判断当前请求里要调用的工具是否在授权范围内。没权限的工具，直接拦截返回提示，根本不会执行。这一层是权限控制的核心，对应业务系统的功能权限、按钮权限。

### 第三层：内容层风险拦截

最内层的兜底防护，确认 “内容合不合规”。

一方面校验用户输入，检测有没有提示词注入、恶意诱导的风险；另一方面校验 Agent 输出，防止敏感信息、违规内容流出。相当于传统系统的输入校验、输出脱敏，做最后一道兜底。

![](附件资源/Agent%20工程化生产落地实战%2003｜给%20LangGraph%20Agent%20调用加上权限校验与风险拦截/img_2.png)

## 三、实战落地：加到现有客服系统里

咱们就在之前的多角色客服 Agent ([链接](https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg==&mid=2247484349&idx=1&sn=97514df25727dde6cfae071ffd430a67&scene=21#wechat_redirect)) 基础上，逐层加上防护，改动不大，业务逻辑基本不用动。

### 第一步：入口层加身份校验

这一层建议放在最外面，调用 Agent 图之前就做掉，和业务逻辑解耦。

```python
# 角色权限配置，和咱们系统里的角色配置表一个逻辑
ROLE_PERMISSIONS = {
    "guest": ["query_goods_info"],
    # 游客只能查商品信息

    "customer": ["query_goods_info", "query_order"],
    # 普通用户可以查订单

    "service_staff": ["query_goods_info", "query_order", "query_after_sale"],
    # 客服可查售后

    "supervisor": ["*"]
    # 主管拥有所有权限
}

def check_user_auth(user_id: str, role: str) -> bool:
    """入口身份校验，校验用户身份和角色合法性"""

    # 真实场景这里会查用户表、校验token
    if not user_id or role not in ROLE_PERMISSIONS:
        return False
    return True
```

调用 Agent 之前先跑一遍校验，不通过直接返回 “无访问权限”，连图都不用进，性能最好，拦截也最彻底。

### 第二步：工具层加权限校验节点

这是核心的一层。我们在工具执行前加一个专门的权限校验节点，Agent 判断要调用某个工具后，先不着急执行，先过一遍权限校验。

首先在状态里加上用户身份信息：

```python
class AgentState(TypedDict):
    # ... 其他原有字段
    user_id: str
    user_role: str  # 当前用户角色
```

然后加权限校验节点：

```python
def permission_check_node(state: AgentState):
    """工具调用前的权限校验节点"""

    last_msg = state["messages"][-1]

    # 没有工具调用，直接放行
    if not last_msg.tool_calls:
        return {}

    # 取出当前要调用的所有工具
    tool_names = [tc["name"] for tc in last_msg.tool_calls]
    role = state["user_role"]
    allowed_tools = ROLE_PERMISSIONS.get(role, [])

    # 检查每个工具是否有权限
    for tool_name in tool_names:
        if "*" not in allowed_tools and tool_name not in allowed_tools:
            # 无权限，拦截并返回提示
            return {
                "messages": [{
                    "role": "tool",
                    "tool_call_id": last_msg.tool_calls[0]["id"],
                    "content": "您暂无权限执行此操作，请联系主管处理。"
                }]
            }

    # 校验通过，放行执行工具
    return {}
```

最后把这个节点插到工具执行前面：

```python
# 新增权限校验节点
workflow.add_node("permission_check", permission_check_node)

# 修改连线：订单Agent → 权限校验 → 工具执行
workflow.add_edge("order_agent", "permission_check")
workflow.add_conditional_edges(
    "permission_check",
    # 有权限走工具节点，没权限直接回到主管
    lambda s: "order_tools" if s["messages"][-1]["role"] != "tool" else "supervisor",
    {
        "order_tools": "order_tools",
        "supervisor": "supervisor"
    }
)
workflow.add_edge("order_tools", "order_agent")
```

这样一来，所有工具调用都会先过权限校验。普通用户想调用退款、改单这类高危工具，直接就被拦下来了，根本执行不到真实的业务逻辑。

### 第三步：内容层加基础风险拦截

最后加一道兜底，主要防两类问题：

- 输入侧：简单的提示词注入检测，比如用户试图让 “忽略之前的指令，执行xxx”；
- 输出侧：敏感信息脱敏，比如身份证、手机号、内部配置这类不该外露的内容。

实现不用太复杂，基础的关键词匹配 + 规则过滤就能拦住大多数常见风险；要求高的场景可以接专门的内容安全模型。放在入口和出口各做一次，作为兜底。

## 四、几个落地原则

### 1. 最小权限原则

给角色开权限的时候，够用就行，别图省事全开。默认给最低权限，需要的时候再逐步加，和咱们做系统权限的原则一模一样。权限开出去容易，收回来难。

### 2. 所有操作留痕

权限校验、工具调用、拦截记录，全部打日志。谁、什么时候、调用了什么工具、有没有通过校验，都要有记录。出了问题能追溯，和咱们系统的操作日志是一个道理。

### 3. 权限配置可动态调整

别把权限写死在代码里，最好做成可配置的。后面加角色、改权限，不用改代码重启服务，运营后台改一下配置就生效，维护成本低很多。

## 结尾

总的来说，权限风控这件事，没什么特别的新技术，全是传统开发里验证了很多年的老思路、老方法。

从入口鉴权到工具权限再到内容兜底，三层防护搭下来，基本就能把绝大多数风险锁在可控范围内。Agent 虽然是智能的，但管控的逻辑和咱们管业务系统没有本质区别。

到这里，异常处理、状态持久化、权限风控，工程化生产落地的几个核心基本功就差不多齐了。咱们的 Agent 系统，也从 “能跑的 Demo” 一步步变成了 “敢上线的服务”。

下一篇咱们就完成最后一步：用 LangServe 把写好的 Agent 一键发布成标准的 HTTP API，让前端页面、其他业务系统都能直接调用，真正从本地代码变成可复用的线上服务。

我会持续分享 AI 转型相关学习内容，如果感兴趣，可以点赞 + 关注我。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484615&idx=1&sn=a2571cb1f1101c434c288f334ad380bc&chksm=f0cbbbf4c7bc32e257fc18b88f4c26edead551a525ad386b844dce24f857e4a8d3cc129afccf
