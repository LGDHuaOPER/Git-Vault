---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039677&idx=1&sn=605a3d225828b81a3c398ad28d9d5239&chksm=81201328b6579a3e3eff90624060d70f704af44aeebcfef2a4c5b449ed66b9c6e3724004d396"
title: "Harness Engineering 05｜从零搭建生产级 Agent Harness：分步实战指南"
account: "ArchSynapse AI"
published_at: "2026-04-04 20:00:00"
saved_at: "2026-11-15 13:33:43"
sync_id: "art_bcfc8b4a9fbd4623be26e8bc738298f9"
parse_status: "ok"
---

# Harness Engineering 05｜从零搭建生产级 Agent Harness：分步实战指南

# 满园生永夜，渐欲与霜同

上一讲对比了 Claude Code 和 Codex CLI 的 Harness 设计。这一讲回答一个更实际的问题：**如果你从零开始搭自己的 Agent Harness，应该怎么做？**

本讲不绑定任何特定 Agent 框架或产品。你用 LangChain、AutoGen，还是自己从头写的 Python 脚本——方法论是通用的。

## 搭建前的准备：风险评估

在动手之前，先做一件事：**把你的 Agent 当前的工作流程完整跑一遍，人工观察。**

需要回答三个问题：

- Agent 现在能做什么？ 它能访问哪些工具、文件、API？权限边界在哪里？
- Agent 现在经常犯什么错？ 选错工具？输出格式不对？某一步卡住？方向跑偏？
- Agent 犯最严重的错，后果是什么？ 删了不该删的数据？发了不该发的消息？花了不该花的钱？

第三个问题决定了搭建 Harness 的优先级。

如果 Agent 最严重的错误是"代码风格不一致"——可以从验证层慢慢开始。如果 Agent 最严重的错误是"把生产数据库删了"—— **今天就必须搭约束层**，其他都可以等。

我见过太多团队按教科书顺序搭建——先搞可观测性，再搞反馈循环，最后才搞约束层。然后 Agent 在第二周就在生产环境里闯了祸。

**先堵最大的洞。**

## 第一步：约束层——划定 Agent 不能碰的红线

约束层是 Harness 中唯一能提供**确定性保障**的组件。其他组件——验证也好、反馈也好——都有概率漏网。硬约束不会。

### 操作一：列出"绝对不能做的事"清单

打开一个文件，列出 Agent 在任何情况下都不应该做的事。起手模板：

```
## 数据安全
- 不能执行 DELETE / DROP / TRUNCATE 等破坏性 SQL
- 不能访问包含个人身份信息（PII）的表
- 不能把内部数据发送到外部 API

## 系统安全
- 不能修改系统配置文件
- 不能安装系统级软件包
- 不能以 root 权限执行命令

## 业务安全
- 不能直接推送到 main/master 分支
- 不能自动合并未经验证的 PR
- 不能调用付费 API 超过 X 次/小时
- 不能发送客户可见的消息（未经人类审批）

## 资源限制
- 单次任务 token 消耗不超过 X
- 单次任务运行时间不超过 X 分钟
- 并发任务数不超过 X
```

清单不需要完美，先把能想到的写上去，后续随时补充。

### 操作二：把最危险的几条变成硬约束

硬约束的标准：**不依赖模型的判断力，在系统层面物理阻止。**

**数据库层面：** 给 Agent 一个专用的只读账户。不是在提示词里写"不要执行写操作"，而是在数据库层面收掉写权限。

```
CREATE USER agent_readonly WITH PASSWORD '...';
GRANT SELECT ON ALL TABLES IN SCHEMA public TO agent_readonly;
```

如果 Agent 确实需要写某些表（比如记录分析结果），精确授权——只给它写那几张表的权限，其他一律只读。

**文件系统层面：** 用 Docker 容器或操作系统级权限限制。

```
# docker-compose.yml 片段
services:
  agent:
    volumes:
      - ./workspace:/workspace          # 工作目录，可读写
      - ./project:/project:ro           # 项目代码，只读
      - ./config:/config:ro             # 配置文件，只读
    network_mode: "none"                # 不需要网络就直接关掉
```

**API 层面：** 在 Agent 和外部 API 之间加一层代理，做请求过滤。

```
BLOCKED_PATTERNS = [
    r"DELETE\s+/api/",           # 阻止DELETE请求
    r"POST\s+/api/v1/publish",   # 阻止发布操作
    r"/admin/",                  # 阻止访问管理后台
]

def proxy_request(method, url, **kwargs):
    for pattern in BLOCKED_PATTERNS:
        if re.match(pattern, f"{method} {url}"):
            raise PermissionError(f"Blocked: {method} {url}")
    return requests.request(method, url, **kwargs)
```

**Git 层面：** 用 hook 拦截危险操作。

```
#!/bin/bash
# .git/hooks/pre-push — 阻止直接推送到main分支
protected_branch='main'
current_branch=$(git symbolic-ref HEAD | sed -e 's,.*/\(.*\),\1,')

if [ "$current_branch" = "$protected_branch" ]; then
    echo "Error: 不允许直接推送到 $protected_branch 分支"
    exit 1
fi
```

### 操作三：用软约束覆盖剩余规则

硬约束覆盖范围有限，剩余的用软约束补充。写在系统提示或 Agent 启动时自动读取的规则文件中：

```
# agent-rules.md

## 你是谁
你是一个代码审查 Agent。你的职责是审查 PR 中的代码变更，给出改进建议。

## 你不能做的事
- 不要修改任何文件。你只做审查，不做修改。
- 不要审查 .env / credentials / secrets 目录下的文件内容。
- 如果 PR 涉及安全相关的变更（认证、加密、权限），标记为需要人类审查。

## 你应该检查的事
- 代码风格是否符合项目规范（参考 .eslintrc）
- 是否有明显的逻辑错误
- 是否有测试覆盖
- 是否有潜在的性能问题
- 变更是否与 PR 描述一致

## 输出格式
- 每条评论包含：文件名、行号、问题描述、建议的修改方案
- 严重程度分三级：blocker（必须修）、warning（建议修）、nit（可以不修）
```

硬约束做骨架，软约束做血肉。

## 第二步：验证层——检查 Agent 的产出是否正确

约束层管"不能做什么"，验证层管"做了之后对不对"。

### 操作一：Agent 必须走标准 CI 管线

如果你的项目已有 CI，**Agent 提交的代码必须走同一套流程**。不要给 Agent 开绿色通道。

```
# GitHub Actions 示例
name:AgentPRValidation
on:
pull_request:
    branches:[main]

jobs:
validate:
    runs-on:ubuntu-latest
    steps:
      -uses:actions/checkout@v4
      -name:Lint
        run:npmrunlint
      -name:TypeCheck
        run:npmruntypecheck
      -name:UnitTests
        run:npmtest
      -name:IntegrationTests
        run:npmruntest:integration
```

### 操作二：加 Agent 专用的检查

Agent 的产出可能需要一些额外检查——人工编码时不需要但 Agent 编码时需要的。

**风格一致性检查：** Agent 最常见的问题之一是前后不一致，前面用 `getUserByID` 后面用 `fetchUser` 。

```
# check_naming_consistency.py
import ast, re

def check_function_names(filepath):
    """检查函数命名是否一致遵循snake_case（Python项目）"""
    with open(filepath) as f:
        tree = ast.parse(f.read())

    issues = [ ]

    for node in ast.walk(tree):
        if isinstance(node, ast.FunctionDef):
            ifnot re.match(r'^[a-z_][a-z0-9_]*$', node.name):
                issues.append(f"Line {node.lineno}: '{node.name}' 不符合snake_case规范")
    return issues
```

**依赖检查：** Agent 有时会引入不必要的新依赖。如果 PR 新增了依赖，自动标记为需要人类审查。

```
#!/bin/bash
# check_new_dependencies.sh
diff_output=$(git diff main -- package.json go.mod requirements.txt 2>/dev/null)
if echo "$diff_output" | grep -q "^+"; then
    echo "WARNING: 这个PR修改了依赖文件，需要人类审查"
    echo "$diff_output"
    exit 1
fi
```

### 操作三：LLM 审查（可选但推荐）

用另一个 Agent 审查第一个 Agent 的输出。两个 Agent 的盲点不同——写代码的 Agent 沉浸在实现细节中，审查 Agent 从旁观者角度更容易发现方向性问题。

```
def llm_review(diff: str, pr_description: str) -> dict:
    review_prompt = f"""
    你是一个高级代码审查员。请审查以下代码变更。

    PR描述：{pr_description}
    代码变更：
    {diff}

    请检查：
    1. 变更是否与PR描述一致
    2. 是否有明显的逻辑错误
    3. 是否违反了常见的架构原则
    4. 是否有安全隐患

    如果发现问题，输出 {{"approved": false, "issues": [...]}}

    如果没有问题，输出 {{"approved": true, "issues": [ ]}}

    """
    response = client.messages.create(
        model="claude-sonnet-4-6",
        messages=[{"role": "user", "content": review_prompt}],
        max_tokens=2000
    )
    return json.loads(response.content[0].text)
```

一个设计原则：**审查 Agent 应使用不同的模型或提示策略。** 如果写代码和审代码用同一模型、同一套提示，盲点会高度重合。用不同模型（如一个 Claude 一个 GPT），或至少不同的系统提示（一个偏实现者视角，一个偏审查者视角），可以最大化互补。

## 第三步：反馈循环——运行时的异常检测与干预

约束层在任务开始前设边界，验证层在任务结束后查结果。但有一类问题只有在运行过程中才能发现——死循环、目标漂移、资源浪费。等任务结束再发现，token 已经烧完了。

### 操作一：死循环检测

最常见也最容易检测的问题。Agent 反复尝试同一种失败的方案而不换思路。

```
class LoopDetector:
    def __init__(self, threshold=3):

        self.history = [ ]

        self.threshold = threshold

    def record(self, action: dict):
        signature = f"{action['tool']}:{self._summarize(action['params'])}"
        self.history.append(signature)

    def is_looping(self) -> bool:
        if len(self.history) < self.threshold * 2:
            returnFalse
        recent = self.history[-self.threshold:]
        previous = self.history[-self.threshold*2:-self.threshold]
        return self._similarity(recent, previous) > 0.8

    def get_intervention_message(self) -> str:
        return (
            "你已经连续多次尝试了类似的方案但都失败了。"
            "停下来，重新分析问题的根本原因。"
            "尝试一个完全不同的策略。"
            "如果你认为这个问题超出了你的能力范围，请明确说明。"
        )

    def _summarize(self, params):
        return hashlib.md5(json.dumps(params, sort_keys=True).encode()).hexdigest()[:8]

    def _similarity(self, a, b):
        matches = sum(1for x, y in zip(a, b) if x == y)
        return matches / max(len(a), len(b))
```

接入 Agent 的执行循环：

```
detector = LoopDetector(threshold=3)

while not task_complete:
    action = agent.decide_next_action()
    detector.record(action)

    if detector.is_looping():
        agent.inject_system_message(detector.get_intervention_message())
        detector.history.clear()
        continue

    result = execute(action)
    agent.observe(result)
```

### 操作二：资源预算控制

给 Agent 设一个预算——token 数量、工具调用次数、运行时间。超了就停。

```
class ResourceBudget:
    def __init__(self, max_tokens=100000, max_tool_calls=50, max_minutes=30):
        self.max_tokens = max_tokens
        self.max_tool_calls = max_tool_calls
        self.max_minutes = max_minutes
        self.tokens_used = 0
        self.tool_calls = 0
        self.start_time = time.time()

    def record_usage(self, tokens: int, tool_call: bool = False):
        self.tokens_used += tokens
        if tool_call:
            self.tool_calls += 1

    def check(self) -> tuple[bool, str]:
        elapsed = (time.time() - self.start_time) / 60
        if self.tokens_used > self.max_tokens:
            returnTrue, f"Token消耗超限: {self.tokens_used}/{self.max_tokens}"
        if self.tool_calls > self.max_tool_calls:
            returnTrue, f"工具调用次数超限: {self.tool_calls}/{self.max_tool_calls}"
        if elapsed > self.max_minutes:
            returnTrue, f"运行时间超限: {elapsed:.1f}/{self.max_minutes}分钟"
        returnFalse, ""
```

这不是反馈循环中最有技术含量的部分，但可能是最实用的。很多团队的 Agent 月度账单失控，就是因为缺了这一步。

### 操作三：目标漂移检测

比死循环更难检测，但破坏力更大。Agent 一开始在"给模块加单元测试"，做着做着变成了"重构模块架构"——测试没写完，架构也改了一半。

检测思路：每隔 N 步让 Agent 回顾最初的任务描述，确认当前方向是否在轨道上。

```
DRIFT_CHECK_PROMPT = """
你最初收到的任务是：
{original_task}

你目前已经完成的工作：
{completed_steps}

你正在做的事情：
{current_action}

请判断：你当前的工作方向是否仍然在完成最初的任务？
如果是，回答 "ON_TRACK"。
如果已经偏离，回答 "DRIFTED"，并简要说明你应该回到什么方向。
"""
```

注意：目标漂移检测本身使用 LLM，因此不是 100% 可靠。但它不需要 100% 可靠——只需要在 Agent 偏离太远之前有一定概率把它拉回来。这是一个软机制，与死循环检测的硬机制形成互补。

## 第四步：可观测性——Harness 迭代的数据基础

如果你不知道 Agent 在哪里浪费时间、在哪里犯错、在哪里做了错误决策，就不知道该优化 Harness 的哪个部分。

### 操作一：结构化日志

每次 Agent 做决策、调工具、收到结果，记录一条结构化日志。

```
class AgentLogger:
    def __init__(self, task_id: str, log_file: str = "agent_traces.jsonl"):
        self.task_id = task_id
        self.log_file = log_file
        self.step = 0

    def log(self, event_type: str, data: dict):
        self.step += 1
        entry = {
            "timestamp": datetime.now().isoformat(),
            "task_id": self.task_id,
            "step": self.step,
            "event_type": event_type,
            "data": data,
        }
        with open(self.log_file, "a") as f:
            f.write(json.dumps(entry, ensure_ascii=False) + "\n")
```

使用 JSONL 格式（每行一条 JSON），后续分析时结构化格式的效率远高于普通日志。

### 操作二：关键指标追踪

从日志中提取核心指标：

```
def analyze_task(log_file: str, task_id: str):
    entries = [json.loads(line) for line in open(log_file)
               if json.loads(line)["task_id"] == task_id]

    tool_calls = [e for e in entries if e["event_type"] == "tool_call"]
    errors = [e for e in entries if e["event_type"] == "error"]
    interventions = [e for e in entries if e["event_type"] == "intervention"]

    return {
        "total_steps": len(entries),
        "total_tokens": sum(e["data"].get("tokens_in", 0) + e["data"].get("tokens_out", 0)
                           for e in entries),
        "tool_calls": len(tool_calls),
        "errors": len(errors),
        "interventions": len(interventions),
        "most_called_tools": Counter(e["data"]["tool"] for e in tool_calls).most_common(5),
        "error_types": Counter(e["data"].get("error_type", "unknown") for e in errors).most_common(5),
    }
```

重点关注的信号：

- token 消耗分布 ：某一步消耗了全部 token 的 30%，大概率是 Agent 在那一步做了不必要的事
- 重复工具调用 ：Agent 反复调用同一工具，可能是它不知道结果已在上下文中，也可能是死循环检测未生效
- 错误集中度 ：80% 的错误集中在某类工具上，说明那个工具的 Schema 或描述需要改进
- 人工干预频率 ：频繁手动介入说明约束层或反馈循环还有漏洞

### 操作三：建立定期回顾机制

每周花 30 分钟查看过去一周 Agent 的工作数据，回答三个问题：

- Agent 在哪里浪费了最多 token？→ 优化那个环节的上下文或工具
- Agent 在哪里犯错最频繁？→ 加一条约束或验证规则
- Agent 在哪里被人工干预最多？→ 加一条反馈循环规则

这就是 Harness 迭代的基本循环。不需要复杂的数据分析平台，一个 JSONL 文件加一段 Python 脚本就够。规模大了再考虑接入 Datadog 之类的专业工具。

## 第五步：状态持久化——让 Agent 能接班

如果 Agent 只做短任务（接一个 issue、改几个文件、提一个 PR），这一步可以暂时跳过。但如果需要做跨越多个上下文窗口的长任务，这一步是必需的。

### 操作一：项目知识文件

在项目根目录放一个 Agent 启动时自动读取的知识文件：

```
# agent-context.md

## 项目概述
Go语言编写的IM服务器，使用OpenIM作为底层框架。

## 目录结构
- cmd/          - 入口文件
- internal/     - 核心业务逻辑
- pkg/          - 可复用的包
- config/       - 配置文件（不要修改）
- scripts/      - 部署和运维脚本

## 代码规范
- 函数命名使用camelCase
- 错误处理使用 pkg/errors 包装，不要用裸的 fmt.Errorf
- 所有公开API必须有注释
- 测试文件放在同目录下，命名为 xxx_test.go

## 常用命令
- 运行测试：go test ./...
- 构建：go build ./cmd/...
- Lint：golangci-lint run

## 注意事项
- webhooks配置在 config/webhooks.yml 里，改动需要重启服务
- 数据库迁移文件在 migrations/ 下，新迁移必须向前兼容
- 不要修改 pkg/proto/ 下的文件，这些是自动生成的
```

这个文件需要**持续维护**。每当 Agent 因不知道某个项目约定而犯错，就把那个约定加进去。

### 操作二：进度文件（长任务专用）

对于跨窗口的长任务，Agent 需要在窗口用尽前"交班"：

```
HANDOFF_PROMPT = """
你的上下文窗口即将用尽。请把以下信息写入 {progress_file}：

1. **已完成的工作**：列出已完成的具体步骤和结果
2. **关键决策**：做了哪些重要的设计/实现决策，以及原因
3. **遇到的问题**：哪些尝试失败了，失败原因
4. **当前状态**：正在做什么，做到什么程度
5. **下一步计划**：接下来应该做什么，建议的优先级
6. **重要上下文**：哪些信息是下一个Agent必须知道的
"""

def maybe_handoff(agent, budget, progress_file):
    if budget.tokens_used > budget.max_tokens * 0.85:  # 85%时开始交班
        agent.inject_system_message(
            HANDOFF_PROMPT.format(progress_file=progress_file)
        )
        agent.force_tool_call("write_file", {"path": progress_file})
        return True
    return False
```

### 操作三：经验沉淀

每次 Agent 完成任务后，如果产生了新的项目知识，让它更新知识文件：

```
POST_TASK_PROMPT = """
你刚刚完成了任务：{task_description}

在这个过程中，你是否发现了任何应该被记录的信息？比如：
- 项目中一个之前不知道的约定
- 某个工具的一个容易踩的坑
- 某段代码的一个非显而易见的设计意图

如果有，请把它追加到 agent-context.md 的"注意事项"部分。
如果没有，什么都不用做。
"""
```

让 Agent 只做追加，定期由人类来整理和清理。

## 完整示例：五步串联

以一个自动处理 GitHub Issue 的编码 Agent 为例，展示五个组件的集成：

```
class AgentHarness:
    """最小可用的Agent Harness"""

    def __init__(self, agent, task):
        self.agent = agent
        self.task = task
        # 约束层
        self.constraints = self._load_constraints()
        # 验证层
        self.validators = [self._run_tests, self._run_linter, self._check_naming_consistency]
        # 反馈循环
        self.loop_detector = LoopDetector(threshold=3)
        self.budget = ResourceBudget(max_tokens=100000, max_tool_calls=50, max_minutes=30)
        # 可观测性
        self.logger = AgentLogger(task_id=task["id"])
        # 状态持久化
        self.context_file = "agent-context.md"
        self.progress_file = f".agent-progress-{task['id']}.md"

    def run(self):
        # 加载项目知识
        if os.path.exists(self.context_file):
            self.agent.inject_context(open(self.context_file).read())
        # 加载进度文件（接班场景）
        if os.path.exists(self.progress_file):
            self.agent.inject_system_message(
                f"你是接班的工程师。请先阅读以下进度：\n\n"
                f"{open(self.progress_file).read()}"
            )

        # 主循环
        whilenot self.agent.task_complete():
            # 预算检查
            over_budget, reason = self.budget.check()
            if over_budget:
                self.logger.log("budget_exceeded", {"reason": reason})
                if maybe_handoff(self.agent, self.budget, self.progress_file):
                    break

            # Agent决策
            action = self.agent.decide_next_action()
            self.logger.log("decision", {"action": action})

            # 约束检查
            ifnot self._check_constraints(action):
                self.logger.log("blocked", {"action": action, "reason": "constraint violation"})
                self.agent.inject_system_message("你尝试的操作被约束规则阻止了。请换一种方式。")
                continue

            # 死循环检测
            self.loop_detector.record(action)
            if self.loop_detector.is_looping():
                self.logger.log("intervention", {"reason": "loop_detected"})
                self.agent.inject_system_message(self.loop_detector.get_intervention_message())
                self.loop_detector.history.clear()
                continue

            # 执行
            result = self.agent.execute(action)
            self.logger.log("tool_result", {"result": result})
            self.budget.record_usage(result.get("tokens", 0), tool_call=True)

        # 任务完成后验证
        if self.agent.task_complete():
            validation_passed = all(v() for v in self.validators)
            self.logger.log("validation", {"passed": validation_passed})

        return analyze_task(self.logger.log_file, self.task["id"])
```

不到 100 行代码，但已经包含 Harness 的五个组件。生产环境中还需要处理更多边界情况（Agent 崩溃恢复、多 Agent 并发协调、验证失败回退），但骨架就是这样的。

## 搭建顺序与优先级

```
优先级1（今天就做）：约束层
├── 列出"绝对不能做的事"
├── 最危险的几条做成硬约束
└── 其他写进规则文件

优先级2（本周做完）：验证层
├── 确保Agent走标准CI管线
├── 加Agent专用检查
└── 考虑LLM审查（可选）

优先级3（第二周）：反馈循环
├── 死循环检测
├── 资源预算控制
└── 目标漂移检测（可选）

优先级4（第二周）：可观测性
├── 结构化日志
├── 关键指标追踪
└── 建立每周回顾习惯

优先级5（需要时再做）：状态持久化
├── 项目知识文件
├── 进度文件（长任务）
└── 经验沉淀机制
```

不需要一次搭完。一个只有约束层的 Harness，比没有 Harness 的 Agent 安全十倍。约束层加验证层，已经能覆盖 80% 的生产场景。

## 本讲小结

- 搭建 Harness 的第一步是风险评估，不是写代码。 先搞清楚 Agent 最严重的错误是什么，据此确定搭建优先级。
- 约束层是唯一能提供确定性保障的组件，必须最先搭建。 硬约束在系统层面物理阻止危险操作，软约束在提示层面补充覆盖。
- 五步搭建法本身没有技术难度。 数据库只读账户、CI 管线、日志记录、进度文件——都是经验丰富的后端工程师闭着眼睛就能搞的东西。真正的门槛是 意识到你需要做这些事情 。
- 先搭一个 60 分的 Harness，在使用中迭代到 90 分。 这比花三个月设计一个"完美"的架构然后第一天就需要大改，要高效得多。

下一讲我们拆解一个真实的开源 Harness 实现——字节跳动 DeerFlow 2.0 的源码，看看一个生产级项目是如何将这五个组件落地的。

_这是 Harness Engineering 系列的第五讲。上一讲《__[Harness Engineering 04｜Claude Code vs Codex CLI：两种 Harness 架构的工程权衡》](https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg==&mid=2651039672&idx=1&sn=a6195b7485a4302c5b9cd5d1783a0665&scene=21#wechat_redirect)__，下一讲《Harness Engineering 06｜DeerFlow 2.0 源码剖析：字节跳动的 Harness 实现》。_

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039677&idx=1&sn=605a3d225828b81a3c398ad28d9d5239&chksm=81201328b6579a3e3eff90624060d70f704af44aeebcfef2a4c5b449ed66b9c6e3724004d396
