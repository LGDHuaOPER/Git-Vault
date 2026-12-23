---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247483705&idx=1&sn=0eed661400dd6e1ecf38cf98d4bf1319&chksm=f45f335ac328ba4c470aa7744e9eff209e5d9b9794e37005b6c89145abfeca01ca7ae8ea1a4b"
title: "大模型网关-Litellm Proxy"
account: "AI学习与进阶"
published_at: "2026-08-15 22:18:57"
saved_at: "2026-12-18 09:18:59"
sync_id: "art_b0480ee494d24a259915c80df286ade7"
parse_status: "ok"
---

# 大模型网关-Litellm Proxy

**一、说明**

LiteLLM 整体分为SDK 直连与Proxy 网关两种使用模式，适配不同开发与部署场景。

- SDK 模式 ：轻量化本地调用方案，直接在业务代码中引入依赖，以统一 OpenAI 格式调用百款大模型，无需部署独立服务，适合快速开发、接口调试、小型脚本场景。缺点是无统一管控能力，不支持权限隔离、成本统计、限流路由，无法适配多客户端、多团队生产场景。
- Proxy 网关模式 ：将 LiteLLM 部署为独立 HTTP 微服务，是企业生产环境的核心方案。所有业务端（后端、Agent、RAG、前端服务）只需要对接这一个统一地址，网关自动完成鉴权、智能路由、负载均衡、成本统计、缓存限流，再转发请求到对应公有云、本地私有化大模型，具备完整的运维、安全、管控能力。

本文重点围绕**Proxy 网关模式**，详解企业级落地与生产部署全流程。

**二、****Litellm Proxy介绍**

LiteLLM Proxy是**功能完整的企业级大模型管控平台**，五大核心模块彻底解决 AI 开发、线上生产的各类核心痛点，是多模型项目落地的核心基础设施。

**1、多层级认证授权**

LiteLLM Proxy内置六大角色权限，精准分层管控：

- proxy_admin 全局管理员：全平台最高权限，管理所有团队、密钥、预算、系统配置
- proxy_admin_viewer 只读管理员：仅查看全平台数据，无修改、新增、删除操作权限
- internal_user 内部研发：可自主创建、管理个人密钥，查看个人模型消耗数据
- internal_user_viewer 内部只读用户：仅查看个人密钥与消费统计数据
- team 团队管理员：管控团队整体预算、成员权限、可调用模型列表
- customer 外部客户：仅可调用分配的指定模型，无任何后台管理权限 完整密钥生命周期管理： （1）支持一键生成、更新、轮换、撤销虚拟密钥，可自定义密钥有效期、可调用模型、请求限额。所有密钥在数据库中以 SHA-256 哈希存储，不保存明文数据，从根源规避密钥泄露风险。 （2）密钥校验流程：客户端请求 → Redis 缓存快速校验 → 数据库兜底查询 → 权限/限流/预算三重校验 → 合法请求转发模型。

**2、****智能路由+负载均衡，保障模型服务高可用**
内置 4 种开箱即用的路由策略，适配各类业务场景，无需开发者手动开发负载均衡、流量分发逻辑：

- 简单轮询：均匀分配请求，适合多节点同型号模型部署，均衡服务压力
- 最低延迟优先：自动选择响应最快的模型节点，适配实时对话、智能问答场景
- 成本优化优先：优先调用低价/免费开源模型，最大限度节省算力成本
- 自定义权重：按需分配流量比例，适配云端+本地混合部署场景 同时内置自动健康检查机制，实时探测各模型节点的响应时间、错误率，故障节点自动下线，请求无缝切换备用节点，保障线上服务稳定不宕机。

**3、****五层精细化预算成本管控**
这是 LiteLLM Proxy 最核心的企业级能力，支持全维度分层预算限制：全局预算 > 团队预算 > 用户预算 > 密钥预算 > 单模型预算。
- 多模式精准计费：适配市面所有模型计费规则，包含按 Token、按字符、按秒、按查询次数四种计费模式，完美覆盖文本生成、语音识别、TTS 语音合成、重排序等各类场景。

- 实时监控拦截：流式响应实时统计 Token 消耗与单请求成本，一旦达到预算上限，自动拦截请求并告警，彻底杜绝超额扣费、资源滥用问题。

- 同时支持按用户、团队、模型、时间维度生成消费报表，对接 Slack 实现阈值自动告警，全维度掌握成本开销。

**4、****全链路可观测监控，满足企业合规审计**
内置完善的监控体系，兼容主流可观测工具，完全适配生产环境运维、合规审计需求：

- 指标采集：Prometheus，统计请求量、成功率、响应耗时、并发数、模型错误率
- 分布式追踪：OpenTelemetry，快速排查慢请求、异常链路、性能瓶颈
- LLM 专项监控：Langfuse、Lunary，记录对话内容、Prompt 质量、全链路调用轨迹
- 审计日志：完整记录操作人、IP、时间、请求参数、消耗成本，满足 GDPR、HIPAA 行业合规要求

**5、****高阶增强功能，适配各类定制化业务场景**

- 双级缓存机制：本地内存缓存 + Redis 分布式缓存，重复 Prompt 直接返回缓存结果，大幅降低 Token 消耗、缩短接口响应延迟。

- 插件扩展机制：提供请求前、响应后、异常处理三大钩子，可自定义开发数据脱敏、请求过滤、日志定制、权限二次校验等个性化功能。
- 全方位安全防护：支持 TLS 1.3 传输加密、AES-256 存储加密、IP 白名单、速率限制（RPM/TPM 双限制）、全流程操作审计，全方位保障服务安全稳定。

**三、****Litellm Proxy实操**

**1、****生产级 Docker 部署**

- 环境前置准备 服务器提前安装 Docker、Docker Compose，兼容 CentOS / Ubuntu / Debian 主流服务器系统，无需复杂环境依赖。

- 标准化工程目录结构 统一文件夹管理，方便后续运维、迭代、迁移：

```bash
litellm-proxy/
├── config.yaml          # 模型、权限、路由核心配置
├── docker-compose.yml   # 容器编排生产配置
└── litellm-data/        # 数据持久化目录（自动生成）
```

- 生产级 docker-compose.yml 配置 包含端口映射、数据持久化、开机自启、日志挂载、故障重启策略，适配线上高稳定需求：

```bash
# 兼容所有新版Docker Compose
version: '3.8'
services:
  # LiteLLM Proxy 核心服务
  litellm-proxy:
    # 官方最新镜像，安全稳定、持续更新
    image: ghcr.io/berriai/litellm:latest
    container_name: litellm-proxy
    # 生产核心：容器异常、服务器重启自动恢复，保障7*24运行
    restart: always
    # 端口映射：对外网关端口 + 监控指标端口
    ports:
      - "4000:4000"   # 业务调用、UI后台、接口文档端口
      - "9090:9090"   # Prometheus指标采集端口
    # 数据挂载：配置文件+持久化数据，删除容器数据不丢失
    volumes:
      - ./config.yaml:/app/config.yaml       # 挂载本地配置，修改配置无需进容器
      - ./litellm-data:/app/litellm-data    # 数据库、日志持久化目录
    # 生产环境变量优化
    environment:
      - LITELLM_MASTER_KEY=sk-prod-master-668899 # 与config.yaml保持一致
      - DATABASE_URL=sqlite:///app/litellm-data/litellm.db
      - LITELLM_PRODUCTION=true  # 开启生产模式，关闭调试特性、优化性能
      - LITELLM_DEBUG=false      # 关闭调试日志，减少磁盘IO与资源占用
    # 启动命令：绑定0.0.0.0允许外网访问，指定配置与端口
    command: --config /app/config.yaml --port 4000 --host 0.0.0.0
    # 自定义网桥，隔离网络，提升安全性
    networks:
      - litellm-net
# 自定义网络
networks:
  litellm-net:
    driver: bridge
```

###

- ### 生产环境优化 config.yaml

针对线上场景优化，开启健康巡检、限流防护、关闭冗余日志，提升服务稳定性：

```bash
# ========================== 模型列表配置 ==========================
# 统一注册所有云端/本地模型，对外暴露统一模型名称，业务层无需区分模型厂商
model_list:
  # 1. 公有云 OpenAI 模型（GPT-4O）
  - model_name: gpt-4o  # 业务侧调用的统一模型名（自定义）
    litellm_params:
      model: openai/gpt-4o  # LiteLLM 标准模型标识
      api_key: "你的OpenAI官方API密钥"  # 官方密钥，请勿泄露
  # 2. 本地 vLLM 私有化模型（内网部署）
  - model_name: local-opt  # 本地模型对外统一名称
    litellm_params:
      model: hosted_vllm/facebook/opt-125m  # 固定vLLM托管模型标识
      api_base: "http://内网IP:8000/v1"  # 本地vLLM服务内网地址
# ========================== 全局生产配置 ==========================
litellm_settings:
  # 管理员最高权限密钥，用于创建子密钥、查看全局账单、修改配置
  master_key: "sk-prod-master-668899"
  # 数据库地址：生产低并发可用SQLite，高并发建议替换PostgreSQL
  database_url: "sqlite:///app/litellm-data/litellm.db"
  # 开启模型健康巡检：自动探测节点故障、错误率，故障节点自动摘除
  model_health_check: true
  # 日志开关：生产保留基础日志，关闭冗余调试日志
  disable_logging: false
  # 全局限流保护：防刷、防雪崩
  default_rpm_limit: 120   # 单密钥每分钟最大请求数
  default_tpm_limit: 20000 # 单密钥每分钟最大Token数
  # ========================== Prometheus 监控开启 ==========================
  # 开启标准化指标采集，供Grafana大盘展示
  enable_prometheus: true
  prometheus_port: 9090 # 监控指标暴露端口
  # ========================== Langfuse 全链路追踪 ==========================
  # 开启LLM业务级追踪，记录Prompt、返回体、耗时、错误链路
  langfuse_public_key: "你的Langfuse公钥"
  langfuse_secret_key: "你的Langfuse私钥"
  langfuse_host: "https://cloud.langfuse.com" # 自建Langfuse替换为内网地址
```

### config.yaml 关键配置说明

- model_list ：实现多模型统一接入，业务代码只需切换 model 名称，无需修改接口与适配逻辑，完美实现云端+本地模型混合调度。
- master_key ：网关超级管理员密钥，仅运维持有，用于生成用户虚拟密钥、管理团队预算、查看全局数据，禁止对外暴露。
- 限流配置 ：RPM/TPM 双重限流，从源头防止接口刷量、算力滥用、账单超额。
- 健康巡检 ：自动兜底容灾，节点挂掉自动切换备用节点，保障生产高可用。
- Prometheus监控 ：暴露QPS、延迟、错误率、Token消耗、成本等时序指标，支持Grafana可视化与告警。
- Langfuse追踪 ：补齐LLM业务可观测能力，解决线上黑盒问题，用于问题排查、Prompt优化、调用审计。

- 一键上线启动命令

```powershell
# 后台启动生产容器
docker-compose up -d
# 实时查看运行日志，排查异常
docker-compose logs -f litellm-proxy
# 查看容器运行状态
docker ps | grep litellm
```

 启动成功后，可通过 服务器IP:4000 访问网关接口与管理后台，直接投入线上业务使用。

## 2、部署与使用注意事项

在 LiteLLM Proxy 落地部署、日常使用过程中，需重点关注以下核心事项，规避业务风险、保障服务稳定运行：

- 本地模型部署场景取舍 ：仅单脚本临时调试本地 vLLM 模型时，无需部署 Proxy，直接使用 LiteLLM SDK 即可满足需求；若存在多设备、多服务并发调用场景，需要管控显卡算力资源、限制请求频次、留存调用审计日志，必须部署 Proxy，实现权限统一管控与资源隔离，有效避免资源滥用、算力挤占问题。
- 网关延迟性能说明 ：LiteLLM Proxy 网关转发损耗极低，官方实测仅增加 0.66ms 接口延迟，业务层面几乎无感知；同时服务内存占用极小，低配服务器、普通云主机均可稳定部署运行，不会影响整体对话与接口响应体验。
- 混合模型调度能力 ：完全支持云端付费大模型与本地开源私有化模型混合调度，通过单一份配置文件即可统一管理；业务侧无需修改核心代码，仅切换 model 参数即可无缝切换不同模型，适配多模型混合研发、灰度测试场景。
- 生产数据库选型规范 ：测试环境、低并发演示场景可直接使用 SQLite 本地数据库，零部署、开箱即用；企业正式生产、高并发大流量场景，建议替换为 PostgreSQL 数据库，显著提升系统并发处理能力、数据稳定性与可靠性，适配长期线上运维。

###

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247483705&idx=1&sn=0eed661400dd6e1ecf38cf98d4bf1319&chksm=f45f335ac328ba4c470aa7744e9eff209e5d9b9794e37005b6c89145abfeca01ca7ae8ea1a4b
