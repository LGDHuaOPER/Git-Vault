---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651040633&idx=1&sn=e9ab647644ce7902153d42467a44f730&chksm=81201fecb65796fa067648cea2e0b9d96a58e916006346c37e6dc3d3daba7417ff53def8fbb8"
title: "《讲透 LLM Gateway》05 | 上手：10 分钟跑起你的第一个 LLM Gateway"
account: "ArchSynapse AI"
published_at: "2026-10-28 21:00:00"
saved_at: "2026-11-18 10:55:19"
sync_id: "art_c7e9de360a3e44a9957aefc290abf1cf"
parse_status: "ok"
---

# 《讲透 LLM Gateway》05 | 上手：10 分钟跑起你的第一个 LLM Gateway

![](附件资源/《讲透%20LLM%20Gateway》05%20上手：10%20分钟跑起你的第一个%20LLM%20Gateway/img_1.png)

FEATURE

05 | 上手：10 分钟跑起你的第一个 LLM Gateway

你好，这里是公众号：【ArchSynapse AI】。

**前**面四讲，我们一直在讲概念：LLM Gateway 是什么、它和 API 网关有什么不同、它由哪四层能力组成、业界有哪些主流方案。概念讲得再清楚，也不如亲手跑一遍来得直观。

这一讲，我们就动手搭建一个最简单的 LLM Gateway，并用它完成五个小实验：**统一接口调用、用 OpenAI SDK 接入、流式响应、故障转移、访问鉴权**。最后，再用四层模型复盘网关做了哪些事，以及从 Demo 到生产还差什么。

**默认实验不需要任何模型厂商的 API Key。** 我们先用 LiteLLM 内置的模拟响应跑通整条链路，再介绍如何换成真实模型。标题里的“10 分钟”，指 Docker 等工具准备好后，启动网关并拿到第一次响应；安装工具、下载镜像以及完成全部扩展实验的时间另计。

01

选择实验工具

这一讲使用 **LiteLLM Proxy**：一个配置文件、一条启动命令就能搭起实验环境，也便于观察逻辑模型名、统一接口和故障转移这些机制。

我们固定使用官方镜像  `ghcr.io/berriai/litellm:v1.103.0` ，方便对照同一版本的配置与行为。还记得上一讲提到的供应链投毒事件吗？官方公告指出，2026 年 3 月那次事件影响了 PyPI 上的 1.82.7 和 1.82.8，官方 Docker 镜像未受该次事件影响。这也是本讲采用官方镜像、固定版本的背景；镜像来源与后续更新仍然需要核查。

02

准备工作

下面的命令适用于 **Bash 或 Zsh**，请在同一个终端中依次执行。需要准备：

1. **Docker**：安装后启动 Docker Desktop 或 Docker Engine，执行  `docker info`  确认能连接到服务。

2. **curl 和 OpenSSL**：分别用于发送请求和生成实验密钥。

3. **Python 3.10 或以上版本**：仅实验二需要；其余实验可以只用 curl 完成。

下载镜像和安装 SDK 需要联网，但默认实验中的模型调用不访问真实厂商，也不产生模型调用费用。

先来看看我们要搭建的环境。主、备两个模拟响应都由 LiteLLM 内部生成，逻辑上代表两个可路由的模型，并不是额外部署的两台模型服务器。

![05-实验环境.png](附件资源/《讲透%20LLM%20Gateway》05%20上手：10%20分钟跑起你的第一个%20LLM%20Gateway/img_2.png)

05-实验环境.png_图 5-1：默认路径在本机完成；扩展到真实模型时，再由网关使用厂商密钥访问外部服务。_

03

第一步：编写配置文件

新建实验目录：

■  BASH

```
mkdir -p llm-gateway-lab
cd llm-gateway-lab
```

在其中创建  `config.yaml` ，内容如下：

■  YAML

```
model_list:
  - model_name: chat-default
    litellm_params:
      model: openai/mock
      api_key: fake
      mock_response: "来自主模型的模拟回复"

  - model_name: chat-backup
    litellm_params:
      model: openai/mock
      api_key: fake
      mock_response: "来自备用模型的模拟回复"

router_settings:
  num_retries: 0
  fallbacks: [{"chat-default": ["chat-backup"]}]

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
```

这个配置很短，却包含了几个核心概念。

**第一，** `model_name`  **和**  `model`  **的职责不同。**  `model_name`  是应用请求中的逻辑模型名； `litellm_params.model`  指定后端模型及其适配方式。这里的  `openai/mock`  配合  `mock_response`  返回固定内容， `api_key: fake`  只是模拟调用的占位值，不是真实密钥。

有了这层映射，后端替换可以集中在网关配置中完成。但接口名不变，不代表行为完全相同：接入真实模型后，工具调用、结构化输出、上下文长度和回答质量仍需验证。

**第二，** `fallbacks`  **定义了故障转移规则。**  `chat-default`  发生可回退的调用错误时，网关尝试  `chat-backup` 。本讲将  `num_retries`  设为  `0` ，先观察一次失败、一次切换的过程；重试与超时预算留到后面讨论。

**第三，** `master_key`  **是网关的管理员凭证。** 本地实验暂时用它调用模型；生产应用应使用权限受限的虚拟 Key。配置它之后，模型调用等受保护接口需要有效凭证，存活检查等公开接口则是例外。也不要把“未配置  `master_key` ”理解成“自动拒绝所有访问”：在没有其他鉴权设置时，网关可能以无鉴权模式运行。

04

第二步：启动网关

先生成随机的网关密钥，并保留在当前终端的环境变量中：

■  BASH

```
export LITELLM_MASTER_KEY="sk-$(openssl rand -hex 24)"
```

然后在  `config.yaml`  所在目录启动容器：

■  BASH

```
docker run -d --name llm-gateway-lab \
  -v "$PWD/config.yaml:/app/config.yaml:ro" \
  -e LITELLM_MASTER_KEY \
  -p 127.0.0.1:4000:4000 \
  ghcr.io/berriai/litellm:v1.103.0 \
  --config /app/config.yaml
```

这里有三个小细节：配置文件以只读方式挂载； `-e LITELLM_MASTER_KEY`  读取已经设置好的变量；端口只绑定到本机  `127.0.0.1` ，适合本地实验。后续请求继续使用同一个环境变量，新开终端后不能直接沿用。

首次启动可能需要下载镜像。容器启动后，用下面的命令等待存活检查通过，最多尝试 30 次：

■  BASH

```
for attempt in {1..30}; do
  if curl -fsS --max-time 2 \
    http://127.0.0.1:4000/health/liveliness >/dev/null; then
    printf '网关存活检查通过\n'
    break
  fi
  sleep 2
done

curl -sS --max-time 2 -o /dev/null -w 'HTTP %{http_code}\n' \
  http://127.0.0.1:4000/health/liveliness
```

看到  `HTTP 200` ，说明服务已能响应存活检查。**这还不能证明模型调用成功**，下一步的实际请求才是端到端验证。如果没有得到 200，先按下面的提示排查，不必急着继续。

| 现象 | 优先检查 |
| --- | --- |
| Docker 提示无法连接 daemon | 启动 Docker Desktop 或 Docker Engine，再执行  `docker info`  |
| 提示容器名称已存在 | 用  `docker ps -a --filter name=llm-gateway-lab`  确认；仅当它是之前的本讲实验容器时，再删除重建 |
| 提示端口已占用 | 用  `docker ps`  检查；可将宿主机端口改为  `4001`  ，并同步修改后续请求地址 |
| 存活检查始终失败，或容器退出 | 用  `docker logs --tail 80 llm-gateway-lab`  检查 YAML 缩进、文件路径和环境变量 |
| 真实模型扩展返回鉴权或模型不存在错误 | 检查厂商密钥、账户权限、模型名以及服务地域对应的 API 地址 |

“

**可选：校验镜像签名。** 已安装 cosign 的读者，可以在运行镜像前按该版本发布说明执行  `cosign verify --key https://raw.githubusercontent.com/BerriAI/litellm/v1.103.0/cosign.pub ghcr.io/berriai/litellm:v1.103.0` 。日常部署还应管理受信任的签名公钥，并按需固定镜像摘要；升级时重新验证。

05

实验一：通过统一接口调用模型

先看看网关对外提供了哪些模型：

■  BASH

```
curl -sS http://127.0.0.1:4000/v1/models \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY"
```

结果中应包含  `chat-default`  和  `chat-backup` 。它们是逻辑模型名，应用不需要填写配置里的  `openai/mock` 。

然后发起一次调用：

■  BASH

```
curl -sS http://127.0.0.1:4000/v1/chat/completions \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "chat-default",
    "messages": [{"role": "user", "content": "用一句话介绍一下你自己"}]
  }'
```

响应采用 OpenAI Chat Completions 兼容结构。下面只展示需要关注的字段，其余字段省略：

■  JSON

```
{
  "choices": [{
    "message": {
      "role": "assistant",
      "content": "来自主模型的模拟回复"
    }
  }]
}
```

把请求里的  `chat-default`  改成  `chat-backup`  再调用一次，应看到“来自备用模型的模拟回复”。两次请求格式相同，路由目标不同。

注意，模拟响应不会真的理解提示词。这一步验证的是**接口、鉴权和模型映射这条链路**；跨厂商的实际协议适配，要在接入真实模型后进一步验证。

06

实验二：用 OpenAI SDK 接入

SDK 接入需要检查三处：**请求地址**  `base_url` **、网关凭证**  `api_key` **、逻辑模型名**  `model` 。前提是 SDK 支持自定义地址，且调用的接口与参数在网关的兼容范围内。

在实验目录中创建独立的 Python 环境并安装 SDK：

■  BASH

```
python3 -m venv .venv
source .venv/bin/activate
python -m pip install openai
```

创建  `client.py` ：

■  PYTHON

```
import os
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:4000/v1",
    api_key=os.environ["LITELLM_MASTER_KEY"],
)

resp = client.chat.completions.create(
    model="chat-default",
    messages=[{"role": "user", "content": "你好"}],
)
print(resp.choices[0].message.content)
print(resp.usage)
```

执行  `python client.py` ，应打印主模型的模拟回复和用量对象。这里的用量是模拟数据，不能拿来估算真实账单。

支持自定义模型地址的框架和插件，通常也能沿用类似配置。接入时仍需逐项核对所用功能，不能仅凭“兼容 OpenAI”就假设所有接口都可直接迁移。

07

实验三：流式响应

在请求中加上  `"stream": true` ，并用  `-N`  关闭 curl 的输出缓冲：

■  BASH

```
curl -sS -N http://127.0.0.1:4000/v1/chat/completions \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "chat-default",
    "stream": true,
    "stream_options": {"include_usage": true},
    "messages": [{"role": "user", "content": "你好"}]
  }'
```

你会看到以  `data:`  开头的 SSE 事件，正文增量出现在  `choices[].delta.content`  中，正常结束时还有  `data: [DONE]` 。模拟回复较短，事件可能很快连续出现，不一定能看到明显的逐字显示效果。

观察这三件事即可：正文被拆成增量；生成有结束标记；启用  `include_usage`  后，流末尾附近是否出现非空的  `usage`  对象。**解析用量时，应独立检查**  `usage` **，不要依赖**  `choices[0]`  **一定存在。** OpenAI 官方的汇总用量分片中， `choices`  是空数组；兼容实现的细节可能不同。

这里也要区分“正常完成”与“中途断开”：当接口支持流式用量且正常结束时，通常能取得最终汇总；如果连接中断，客户端可能拿不到它。其他协议的用量事件位置也可能不同。不能把“请求了用量”直接当成“账单数据一定完整”。

本实验中的 Token 数仍是模拟数据。真实计量还涉及厂商返回值、缺失用量处理和账单核对，后面会逐步展开。

08

实验四：故障转移

接下来，我们让主模型主动报错，备用模型保持正常。先生成一份故障配置，原来的  `config.yaml`  保留不动：

■  BASH

```
sed 's/mock_response: "来自主模型的模拟回复"/mock_response: "litellm.InternalServerError"/' \
  config.yaml > config-fallback.yaml
```

在本讲固定的 LiteLLM 版本中， `mock_response: "litellm.InternalServerError"`  会在模拟调用时抛出内部服务错误。它不需要真实密钥，也不需要等待外部厂商故障。

将本讲的实验容器改用这份配置：

■  BASH

```
docker rm -f llm-gateway-lab

docker run -d --name llm-gateway-lab \
  -v "$PWD/config-fallback.yaml:/app/config.yaml:ro" \
  -e LITELLM_MASTER_KEY \
  -p 127.0.0.1:4000:4000 \
  ghcr.io/berriai/litellm:v1.103.0 \
  --config /app/config.yaml
```

再次执行第二步的存活检查，确认返回 200 后，仍然请求  `chat-default` 。这次加上  `-i`  查看响应头：

■  BASH

```
curl -sS -i http://127.0.0.1:4000/v1/chat/completions \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "chat-default", "messages": [{"role": "user", "content": "你好"}]}'
```

**成功判据要一起看：** HTTP 状态为 200；正文是“来自备用模型的模拟回复”；响应头中的  `x-litellm-attempted-fallbacks`  为  `1` ， `x-litellm-model-group`  指向  `chat-backup` 。如结果不符，结合容器日志排查，不要仅凭“请求成功”就判断发生了切换。

由于本实验配置了  `num_retries: 0` ，主模型失败后不先重试。整个过程如下：

![05-故障转移时序.png](附件资源/《讲透%20LLM%20Gateway》05%20上手：10%20分钟跑起你的第一个%20LLM%20Gateway/img_3.png)

05-故障转移时序.png_图 5-2：客户端发出一次请求，网关依次尝试两个目标；主、备模拟调用都发生在同一个 LiteLLM 进程内。_

应用这次不需要自行编写切换代码，但也不能把它理解成“完全无感知”：真实场景下，耗时、费用、模型能力和回答内容都可能变化。备用模型是否能承接业务，需要提前验证。

本实验的错误发生在网关向客户端交付响应之前。**如果流式正文已经输出了一半，就不能靠相同的回退规则保证后半段无缝接续。** 哪些错误适合重试、怎样分配总超时预算、何时还允许切换，我们会在第 13、14 讲讨论。

“

不要改用请求体中的  `mock_testing_fallbacks`  来完成这个 Proxy 实验：较新版本会移除这类客户端测试字段。本讲将故障注入明确放在服务端配置中。

实验结束后，删除本讲的实验容器，再执行第二步中挂载  `config.yaml`  的启动命令和存活检查，即可恢复正常路径。保持原来的  `LITELLM_MASTER_KEY`  不变。

09

实验五：访问鉴权

最后，用错误的网关凭证发起请求：

■  BASH

```
curl -sS -i http://127.0.0.1:4000/v1/chat/completions \
  -H "Authorization: Bearer sk-wrong" \
  -H "Content-Type: application/json" \
  -d '{"model": "chat-default", "messages": [{"role": "user", "content": "你好"}]}'
```

再删掉  `Authorization`  这一行发送一次。两种情况都应得到鉴权错误和非 2xx 状态，而不是模拟回复，请求不会进入模型调用。这里检查的是受保护的模型接口，不能用公开的存活检查接口替代。

目前我们用的是管理员凭证，相当于一把“万能钥匙”。真实场景需要给团队和应用签发权限受限的**虚拟 Key**，设置各自的模型权限、限流和预算。LiteLLM 的虚拟 Key 管理与预算功能需要接入数据库；本讲没有配置数据库，因此不能据此宣称已经具备预算管控。具体设计在第 16 讲展开。

10

可选扩展：接入真实模型

完成默认实验后，如果你有相应账户与 API Key，可以创建  `config-real.yaml` ，将主、备模型分别接到 DeepSeek 和通义千问：

■  YAML

```
model_list:
  - model_name: chat-default
    litellm_params:
      model: deepseek/deepseek-flash
      api_key: os.environ/DEEPSEEK_API_KEY

  - model_name: chat-backup
    litellm_params:
      model: dashscope/qwen-plus
      api_key: os.environ/DASHSCOPE_API_KEY
      api_base: https://dashscope.aliyuncs.com/compatible-mode/v1

router_settings:
  num_retries: 0
  fallbacks: [{"chat-default": ["chat-backup"]}]

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
```

上例使用百炼北京地域的兼容地址。模型可用性、账户权限以及密钥所属地域需要匹配；使用其他地域或工作空间专属地址时，按账户对应的官方说明修改  `api_base` 。此配置需要两家厂商的密钥，实际请求会按各自规则计费。

在当前终端预先设置好  `DEEPSEEK_API_KEY`  和  `DASHSCOPE_API_KEY` ，然后重建实验容器：

■  BASH

```
docker rm -f llm-gateway-lab

docker run -d --name llm-gateway-lab \
  -v "$PWD/config-real.yaml:/app/config.yaml:ro" \
  -e LITELLM_MASTER_KEY \
  -e DEEPSEEK_API_KEY \
  -e DASHSCOPE_API_KEY \
  -p 127.0.0.1:4000:4000 \
  ghcr.io/berriai/litellm:v1.103.0 \
  --config /app/config.yaml
```

存活检查通过后，分别请求  `chat-default`  和  `chat-backup` ，再检查 SDK 与流式调用。这时才能观察真实的模型适配、回答差异与用量。前面的模拟故障步骤只适用于模拟配置；不要把真实账户的密钥改错当作日常验证方法。

你会发现，应用侧仍使用网关凭证和逻辑模型名。**业务应用无需持有厂商 Key，网关侧负责管理和使用这些凭证。** 环境变量只是本地实验的注入方式，生产中还要结合密钥管理服务、访问控制、轮换与日志脱敏。

11

复盘：网关替我们做了什么

五个默认实验做完了，再用四层模型复盘：

| 默认实验验证了什么 | 属于哪一层 | 还需要进一步验证什么 |
| --- | --- | --- |
| curl 和 SDK 都能通过兼容接口调用 | 接入层 | 真实厂商协议、工具调用与多模态兼容 |
| 模拟回复以 SSE 增量返回 | 接入层 | 真实流的断流处理、客户端取消传播 |
| 逻辑模型名映射到指定目标 | 流量层（路由） | 按成本、延迟、能力动态选择目标 |
| 主目标报错后切换到备用目标 | 流量层（容错） | 重试、熔断、超时预算与提交边界 |
| 缺失或错误凭证的模型请求被拒绝 | 治理层（鉴权） | 虚拟 Key、多租户隔离与预算控制 |
| 普通响应和流中可读取用量字段 | 治理层（计量） | 真实用量、成本归属与缺失数据处理 |

一个小实验已经让我们接触到前三层的基本机制，但还没有验证它们在真实业务和负载下的效果。基础设施层涉及推理资源感知、实例选择等能力，是否需要深入取决于部署方式和控制范围，本讲暂不涉及，模块六再展开。

12

从 Demo 到生产，还差什么

除了上表中的能力深化，把网关投入生产，还需要解决网关自身的问题：

**—****高可用与状态一致性**：单个容器是单点。多副本部署需要负载均衡，还要处理限流计数、预算等共享状态；Redis 是常见组件，具体机制取决于实现。

**—****数据持久化**：虚拟 Key、预算等管理数据需要可靠存储；调用日志和追踪数据则按架构送往合适的日志或观测系统，不必全部进入同一个数据库。

**—****可观测性**：统一采集错误率、延迟、用量与路由结果，并关联客户端请求和上游调用。

**—****密钥管理**：控制密钥的读取权限、注入过程与轮换，防止进入代码仓库、日志和无关进程；密钥管理服务也可以通过环境变量等方式向运行实例注入凭证。

**—****供应链安全**：固定版本，校验来源和签名，按需固定镜像摘要，关注安全公告并验证升级。

**—****性能验证**： `x-litellm-response-duration-ms`  是请求耗时，不能直接当作网关额外开销； `x-litellm-overhead-duration-ms`  可作为网关处理耗时的参考，也需结合该版本定义和直连对照实验理解。

这些是模块五“架构篇”的主题。若想体验其他网关，可以回到上一讲介绍的方案，用本讲五项操作逐一比较；不同产品的启动条件和功能边界，需要分别核对。

13

小结

这一讲，我们用 LiteLLM Proxy 搭建了第一个 LLM Gateway，通过无需厂商密钥的模拟路径完成五项操作：

1. **统一接口**：用同一种请求格式访问两个逻辑模型名。

2. **SDK 接入**：配置网关地址、凭证和逻辑模型名。

3. **流式响应**：观察 SSE 增量、结束标记和汇总用量。

4. **故障转移**：主动制造主目标错误，验证网关切换到备用目标。

5. **访问鉴权**：验证缺失或错误凭证的模型请求被拒绝。

模拟路径帮助我们看清网关机制；接入真实模型后，还需要验证协议细节、能力差异、实际用量和故障行为。从 Demo 到生产，也需要继续补齐高可用、持久化、观测与安全措施。

结束实验后，可删除本讲创建的容器；配置文件保留，便于下次复用：

■  BASH

```
docker rm -f llm-gateway-lab
unset LITELLM_MASTER_KEY
```

14

思考题

分别记录正常请求和故障转移请求的耗时。可以给 curl 增加  `-w '\n客户端总耗时：%{time_total} 秒\n'` ，多执行几次再比较，避免把某一次启动或缓存差异当成结论。模拟模型立即报错，只能展示切换流程，不能代表真实故障的等待时间。

现在设想：主模型一直不返回，直到 60 秒后才超时。这时用户会经历什么？如果还要留时间给备用模型，应怎样分配整次请求的超时预算？

欢迎在留言区分享你的实验结果和思考。从下一讲开始，我们进入模块二，深入接入层的第一个话题：各家模型的协议到底有什么不同，网关又是如何把它们统一起来的。我们下一讲见。

§

_版本说明：本讲以 LiteLLM 1.103.0 为配置与源码核对基线。模拟路径与真实模型接入分开说明；运行环境、SDK 和厂商接口变化时，应重新验证。_

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651040633&idx=1&sn=e9ab647644ce7902153d42467a44f730&chksm=81201fecb65796fa067648cea2e0b9d96a58e916006346c37e6dc3d3daba7417ff53def8fbb8
