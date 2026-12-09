---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247484250&idx=1&sn=c64e07fc8f921c339f1daae4f17ad619&chksm=f39a7a0dc4edf31be0ffee6d3f8029c8f0f246d6dba1e7b2b7632aa07d294cc8b4c1077bda79"
title: "第二十课：Kubernetes高频面试题深度解析"
account: "从CRUD到架构师"
published_at: "2026-10-23 08:06:00"
saved_at: "2026-12-05 16:07:56"
sync_id: "art_0441bcf425cf4972bdcba8afa217b1ab"
parse_status: "ok"
---

# 第二十课：Kubernetes高频面试题深度解析

**❤️ 面试宝典**

# 第二十课：Kubernetes高频面试题深度解析

发布于 2026-10-23 ｜ 预计阅读 18 分钟 ｜ 面试不再慌，答案都在这里

### 🎯 本课目标 1. 一句话说清 K8s 是什么、解决了 Docker 单机运行的哪些问题（调度、自愈、伸缩三件事） 2. 搞懂 Pod 与 Controller 的三层关系：Deployment → ReplicaSet → Pod，能画出层级图并解释 sidecar 模式 3. 吃透 Service 四种暴露方式与 iptables/ipvs 转发原理，能解释"Pod 漂移后 Service 为什么还能找到它" 4. 掌握滚动更新参数（maxSurge/maxUnavailable）、探针配置、ConfigMap/Secret 挂载与资源限制 QoS 等级，线上问题能定位

金九银十面试季，上一课我们把 Docker 单机玩透了，这一课顺理成章进入 **Kubernetes（K8s）**——容器编排领域的事实标准。K8s 面试题的特点是**概念多、层次深、连环追问狠**：从"K8s 是什么"一路追问到"为什么发布后接口大量超时"，考察的是你有没有真正在生产集群里趟过坑。本课继续按「面试官真正想考什么 → 标准回答 → 深度解析 → 代码示例 → 追问 → 加分项」拆解 6 道最高频题，建议先自己口述一遍再对照查漏补缺。

先给一张**考察地图**，这 6 道题分别对应面试官的六个考察维度，看完你就知道每题"值多少钱"：

- Q1 考 宏观认知 ：你是否理解 K8s 存在的价值与设计哲学（入门岗必问）
- Q2 考 对象模型 ：你能否画出资源对象的层级关系，而不是背孤立名词
- Q3 考 网络原理 ：区分"会用 Service"和"懂 Service"的分水岭（中高级必问）
- Q4 考 发布能力 ：你有没有从真实的发布事故里总结过经验
- Q5 考 配置实践 ：细节密集，一问就知道你是否真的写过 YAML
- Q6 考 稳定性功底 ：资源、驱逐、OOM 一条线，资深面试官的最爱

## Q1 ⭐⭐ Kubernetes 是什么？解决了 Docker 的什么问题？

这是 K8s 面试的**开场题**，看似简单，实则考察你对"编排"二字的理解。很多人只会背"K8s 是容器编排系统"，面试官想听到的是：**单机 Docker 到底缺什么，K8s 补上了什么**。答好这题的关键是抓住容器编排的三件核心事情：**调度、自愈、伸缩**。

### 核心回答

Kubernetes 是 Google 基于十几年容器管理经验（Borg 系统）开源的**容器编排平台**。Docker 解决的是"单个容器怎么跑"，但生产环境动辄几十上百个服务、成千上万个容器实例，分布在几十台机器上，单机工具就力不从心了。K8s 把一批机器组成一个**集群**，统一管理所有容器的生命周期，核心解决三件事：

- 调度（Scheduling） ：你只需声明"这个服务要跑 3 个副本、需要 1 核 2G"，K8s 的调度器自动决定每个 Pod 落在哪台 Node 上，综合考量资源余量、亲和性、污点容忍。
- 自愈（Self-healing） ：容器挂了自动重启，节点宕机了自动把 Pod 迁移到健康节点，始终让实际状态向你声明的期望状态收敛——这就是 K8s 的 声明式 API 与控制循环 。
- 伸缩（Scaling） ：一条命令或根据 CPU/内存指标自动扩缩副本数（HPA），流量高峰扩容、低谷缩容，省资源又保稳定。

此外还顺带解决了服务发现与负载均衡（Service）、配置管理（ConfigMap/Secret）、滚动发布与回滚（Deployment）、存储编排（PV/PVC）等生产刚需。

### 深度解析：与 Docker Compose / Swarm 的对比

面试官常追问"那 Docker 自带的编排工具不行吗？"标准答法是按**适用层级**区分：

- Docker Compose ：单机编排工具，一个 YAML 声明多服务依赖并一键拉起，但没有多机调度、没有自愈、没有自动扩缩——本质是开发/测试环境便利工具。
- Docker Swarm ：Docker 官方的多机编排方案，架构简单、上手快，但功能（网络策略、存储编排、生态）远不如 K8s，社区已基本停滞，生产采用率低。
- Kubernetes ：CNCF 事实标准，调度能力强、生态极其繁荣（Helm、Istio、Prometheus 等），学习曲线陡但值得。

┌─────────────────────────────────────────────────────────────┐

│                     你（声明式期望状态）                        │

│        "web 服务跑 3 个副本，每个 1 核 2G，暴露 80 端口"         │

└──────────────────────────┬──────────────────────────────────┘

│ kubectl apply -f deploy.yaml

┌──────────────────────────▼──────────────────────────────────┐

│                  K8s 控制平面 (Control Plane)                 │

│   API Server ◄ 控制循环: 期望状态 vs 实际状态 → 持续调谐        │

│   Scheduler: 决定 Pod 落在哪台 Node（资源/亲和/污点）           │

│   Controller Manager: 副本数不足就补、多了就删                 │

│   etcd: 存储整个集群的状态                                    │

└───────┬──────────────────────┬──────────────────────┬───────┘

│                      │                      │

┌───────▼───────┐      ┌───────▼───────┐      ┌───────▼───────┐

│   Node 1      │      │   Node 2      │      │   Node 3      │

│  kubelet+proxy │      │  kubelet+proxy │      │  kubelet+proxy │

│  [Pod][Pod]   │      │  [Pod] ✕ 挂了  │      │  [Pod][Pod]   │

└───────────────┘      └───────────────┘      └───────────────┘

Node2 上的 Pod 挂掉 → 控制循环发现副本数不足 → 自动在别的 Node 重建

# 查看集群基本信息：几个 Node、控制平面版本

kubectl cluster-info

# 查看所有节点及状态（Ready 才能接调度）

kubectl get nodes -o wide

# 输出示例:

# NAME           STATUS   ROLES           AGE   VERSION

# node-1         Ready    control-plane   90d   v1.28.2

# node-2         Ready    worker          90d   v1.28.2

# 声明式创建资源：不指定细节，让集群自己收敛到期望状态

kubectl apply -f deployment.yaml

# 一条命令把 web 服务扩到 5 个副本（无需关心落在哪台机器）

kubectl scale deployment web --replicas=5

# 查看副本分布：NAME 一列就是 Pod 被调度到了哪个 Node

kubectl get pods -o wide

💡**面试加分点：**主动点出 K8s 的灵魂是**"声明式 API + 控制循环（Reconcile Loop）"**——你不是命令集群"做什么动作"，而是声明"世界应该长什么样"，控制器持续对比期望状态与实际状态并自动调谐。理解了这一点，后面所有资源对象（Deployment、Service、HPA）的行为都能推导出来，而不是死记。

**追问：**你们公司为什么用 K8s？小团队服务少，有必要上 K8s 吗？

这题考察技术选型的务实态度，切忌吹捧。参考答法：我们用 K8s 主要为了**统一部署规范、故障自愈和弹性伸缩**——十几个微服务频繁发布，靠脚本 SSH 部署既乱又不可回滚，K8s 的声明式清单 + 滚动更新 + 自动自愈把人力省了下来。但也应坦诚：服务只有两三个、没有专职运维的团队，用 Compose + 云厂商的托管负载均衡可能更划算，**上 K8s 的成本（学习曲线、集群运维、排障复杂度）要和收益匹配**。能说出"不盲目上 K8s"，反而显得成熟。

### 深度补充：K8s 集群架构速览

开场题答完，面试官大概率顺着问一句"那 K8s 集群由哪些组件组成？"。提前备好这道送分题：控制平面四件套（API Server / etcd / Scheduler / Controller Manager）+ 节点三件套（kubelet / kube-proxy / 容器运行时）。记住每件的"一句话职责"即可。

# 控制平面组件（生产通常以静态 Pod 形式跑在 master 节点）

kubectl -n kube-system get pods

# 输出示例:

# kube-apiserver-node-1          <- 唯一入口：所有读写都要过它，认证/鉴权/准入

# etcd-node-1                    <- 集群状态的唯一真实数据源(分布式 KV)

# kube-scheduler-node-1          <- 给没绑定节点的 Pod 打分选节点

# kube-controller-manager-node-1 <- 几十个控制器: 部署/副本/节点/端点...

# coredns-xxx                    <- 集群 DNS: Service 名解析成 ClusterIP

# 节点组件（每台 Node 都有）

# kubelet      <- 节点管家: 按绑定结果拉镜像/建容器/挂探针/上报状态

# kube-proxy   <- 网络代理: 维护 Service 的 iptables/ipvs 转发规则

# containerd   <- 容器运行时: 真正拉起容器进程的角色

# 一个 Pod 从创建到运行的完整链路(面试可背)

# kubectl apply -> API Server -> etcd 落库 -> Scheduler 打分绑定

# -> kubelet 发现新绑定 -> 拉镜像/创建容器/挂探针 -> 状态上报回 API Server

⚠️ 常见误解：以为 kube-proxy 是"负载均衡服务器"。它不是独立服务，而是每台 Node 上维护内核转发规则的代理——真正的转发发生在内核 iptables/ipvs 层，没有经过任何用户态代理进程。

### ⚡ 30 秒答题话术（背下来）

"K8s 是容器编排平台，解决单机 Docker 管不了集群的三大问题：**调度**——自动决定每个容器跑在哪台机器；**自愈**——容器或节点故障后自动重建，让实际状态向声明收敛；**伸缩**——一条命令或按指标自动扩缩副本。它的灵魂是声明式 API 加控制循环：你只声明期望状态，控制器持续调谐。Compose 是单机工具、Swarm 生态停滞，生产编排 K8s 是事实标准。"

**总结：**抓住"调度、自愈、伸缩"三件事 + "声明式 API + 控制循环"一句话，再用 Compose/Swarm 的层级对比收尾，这题就稳了。

## Q2 ⭐⭐⭐ Pod 与 Controller 是什么关系？为什么需要 ReplicaSet 和 Deployment？

这题考察你对 K8s **资源对象分层设计**的理解。很多候选人背得出"Pod 是最小调度单元"，却说不清为什么 Pod 上面还要再包一层 ReplicaSet、再包一层 Deployment——而这一层层"壳"恰恰是 K8s 设计哲学的体现。

### 核心回答

**Pod 是 K8s 的最小调度单元**，而不是容器。一个 Pod 封装一个或多个"关系紧密到不能分开调度"的容器，它们共享网络（同一个 IP、端口空间，可 localhost 互访）和存储卷，同生共死地被调度到同一台 Node。为什么不直接调度容器？因为有些容器天然是一体的——比如主应用 + 日志收集 sidecar，拆开调度就失去了"绑定在同一台机器"的前提。

但 Pod 本身是**脆弱的**：它没有自愈能力，Node 宕机、容器崩溃后 Pod 就没了，不会自动重建。于是需要 Controller（控制器）来托管 Pod：

- ReplicaSet ：保证指定数量的 Pod 副本始终存活——少了自动补建，多了自动删除，实现"副本数自愈"。
- Deployment ：管理 ReplicaSet，提供 滚动更新、版本回滚、暂停/恢复发布 等能力。每次改镜像版本，Deployment 会新建一个 ReplicaSet，滚动替换旧 ReplicaSet 里的 Pod。

┌───────────────────────────────────────────────────────────┐

│  Deployment: web (期望 3 副本, 镜像 v2)                      │

│  职责: 滚动更新 / 回滚 / 版本记录                              │

│                                                             │

│  ┌────────────────────────┐   ┌────────────────────────┐    │

│  │ ReplicaSet (web-7d9f)  │   │ ReplicaSet (web-5a2c)  │    │

│  │ 镜像 v1  副本数: 0      │   │ 镜像 v2  副本数: 3      │    │

│  │ (历史版本, 只留档)       │   │ (当前活跃)              │    │

│  └────────────────────────┘   └───────┬────────────────┘    │

│                                       │ 管理                 │

│            ┌──────────────────────────┼──────────────────┐  │

│            ▼                          ▼                  ▼  │

│   ┌─────────────────┐       ┌─────────────────┐  ┌────────────┐

│   │ Pod web-5a2c-x1 │       │ Pod web-5a2c-x2 │  │ Pod ...-x3 │

│   │ [app][sidecar]  │       │ [app][sidecar]  │  │ [app][...] │

│   └─────────────────┘       └─────────────────┘  └────────────┘

│        Pod 挂了 → ReplicaSet 检测到副本不足 → 自动重建新 Pod

### 深度解析：三层各司其职

为什么不等成一个对象搞定？因为**关注点分离**：ReplicaSet 只负责"副本数对不对"，能力单一；发布过程（新旧版本交替）逻辑复杂，交给 Deployment 这一层。这样设计的好处是：滚动更新时新旧 ReplicaSet 并存、副本数此消彼长，出问题  `rollout undo`  只需把旧 ReplicaSet 的副本数调回来，回滚天生就是"换个 ReplicaSet 活跃"，不需要重建任何 Pod 定义。

另外注意：直接创建的"裸 Pod"没有 Controller 托管，Node 宕机后无人重建，生产环境应始终通过 Deployment 等控制器创建 Pod。

# 典型 Deployment YAML：注意三层关系全在这一个文件里

apiVersion: apps/v1

kind: Deployment

metadata:

name: web                      # Deployment 名字

spec:

replicas: 3                    # 期望副本数，交给 ReplicaSet 保证

selector:                      # Deployment 靠 label 找到要管的 Pod

matchLabels:

app: web

template:                      # 这就是 Pod 模板

metadata:

labels:

app: web                 # 必须与 selector 匹配，否则报错

spec:

containers:

- name: app

image: myapp:2.0        # 改这里就触发滚动更新 → 新 ReplicaSet

ports:

- containerPort: 8080

- name: log-sidecar        # sidecar：与 app 同 Pod，共享网络和卷

image: filebeat:8.5

volumeMounts:

- name: logs

mountPath: /var/log/app

volumes:

- name: logs

emptyDir: {}             # Pod 内共享卷：app 写日志、sidecar 采集

# 查看三层关系：Deployment 下面挂着哪些 ReplicaSet

kubectl get deploy,rs,pod -l app=web

# 输出示例:

# NAME                  READY   UP-TO-DATE   AVAILABLE

# deployment.apps/web   3/3     3            3

# NAME                            DESIRED   CURRENT   READY

# replicaset.apps/web-5a2c7d      3         3         3      <- 当前

# replicaset.apps/web-7d9f4b      0         0         0      <- 旧版本留档

# NAME                  READY   STATUS    RESTARTS

# pod/web-5a2c7d-x1k2   2/2     Running   0

# 查看 Pod 内多个容器（sidecar 模式的证据）

kubectl get pod web-5a2c7d-x1k2 -o jsonpath='{.spec.containers[*].name}'

# 分别查看/进入 Pod 里的指定容器

kubectl logs web-5a2c7d-x1k2 -c app

kubectl exec -it web-5a2c7d-x1k2 -c app -- sh

💡**面试加分点：**① 讲清 **sidecar 模式**的应用场景：日志采集（Filebeat）、服务网格代理（Envoy/Istio）、配置同步代理——把"横切关注点"从业务代码剥离；② 提一句 K8s 1.28+ 引入的**原生 Sidecar（initContainer + restartPolicy: Always）**，解决了 sidecar 阻塞 Pod 终止的老问题，体现你跟进新版本。

**追问：**一个 Pod 里可以有多个容器吗？什么时候会这么做？

可以，且共享"网络 + 存储 + 生命周期"三大件：同一个 Pod 内容器用  `localhost`  互访、可共享 volume、一起被调度和销毁。典型场景就是 sidecar：主容器写日志到共享卷，sidecar 容器负责采集上报；或主容器 + Envoy 代理组成服务网格数据面。但要克制——Pod 内容器必须"同生共死、强绑定"，能拆成独立 Deployment 的服务不要硬塞进同一个 Pod，否则无法独立扩缩、故障隔离也变差。

### 深度补充：Deployment 与 StatefulSet 的边界

聊完 Pod 与 Controller，面试官常追问"那 StatefulSet 是干嘛的？"。一句话：StatefulSet 也是 Pod 控制器，但为**有状态服务**设计——它给每个 Pod 提供稳定的网络标识（ `web-0、web-1、web-2` ，重建后名字不变）和独立的存储（每个 Pod 绑定各自的 PVC，重建后还能挂回原来的数据），并按序号逐一启停。数据库、消息队列（MySQL 主从、Kafka、ZooKeeper）用它；普通无状态 Web 服务一律用 Deployment。能主动划清这条边界，说明你对控制器选型有实战判断。

### ⚡ 30 秒答题话术（背下来）

"Pod 是 K8s 最小调度单元，封装一个或多个共享网络和存储的容器，但它没有自愈能力。所以我从不用裸 Pod，而是用 Controller 托管：ReplicaSet 保证副本数——少了自动补、多了自动删；Deployment 再包一层管理 ReplicaSet，提供滚动更新和回滚。每次改镜像就生成新 ReplicaSet，新旧并存交替，回滚就是把旧 ReplicaSet 重新扩为活跃。三层各司其职：期望副本、维持副本、版本管理。"

### Pod 日常操作命令速查

# 查看 Pod 及所在节点

kubectl get pods -o wide

# 查看 Pod 详情（事件、探针、重启原因都在 Events 里）

kubectl describe pod web-5a2c7d-x1k2

# 看日志（-f 跟踪、-c 指定容器、--previous 看上次崩溃前）

kubectl logs web-5a2c7d-x1k2 -c app -f

# 进入容器 / 在容器内执行命令

kubectl exec -it web-5a2c7d-x1k2 -c app -- sh

# 把 Pod 端口临时映射到本机（调试利器）

kubectl port-forward pod/web-5a2c7d-x1k2 8080:8080

# 导出 Pod 的完整 YAML（学习资源对象的最好方式）

kubectl get pod web-5a2c7d-x1k2 -o yaml > pod.yaml

# 删除 Pod：注意删的是 Pod，ReplicaSet 会立刻重建一个——

# 想真正"下线"要改 Deployment 副本数，而不是删 Pod

kubectl delete pod web-5a2c7d-x1k2

⚠️ 常见误解：以为"删了 Pod 就是下线了服务"。有 Controller 托管的 Pod 删了会立刻重建（自愈机制反噬），正确下线姿势是  `kubectl scale`  缩副本或改 replicas 字段。

**总结：**Pod 是最小调度单元但无自愈能力；ReplicaSet 管副本数，Deployment 管 ReplicaSet 并提供发布/回滚；三层是"期望副本 → 维持副本 → 版本管理"的逐层委托关系。

## Q3 ⭐⭐⭐⭐ Service 与负载均衡原理？Pod 漂移后 Service 为什么还能找到它？

这是 K8s 面试的**核心区分题**。只会说"Service 做负载均衡"只能及格；能说清 ClusterIP 只是个虚拟 IP、流量转发靠 iptables/ipvs 规则、后端靠 Label Selector 动态绑定 Endpoints——才是懂原理的人。这题的追问"Pod IP 会变，Service 凭什么不变"直击 K8s 网络模型的核心。

### 核心回答

先理解背景：K8s 中每个 Pod 有独立 IP，但 **Pod 是随时生灭漂移的**——发布、扩缩容、节点故障都会导致 Pod IP 变化，客户端不可能直接依赖 Pod IP。Service 就是为此生的**稳定访问入口**：一组固定不变的虚拟 IP（ClusterIP）+ DNS 名字，背后通过 **Label Selector** 动态绑定一组符合条件的 Pod。

四种暴露方式，适用场景逐级递进：

- ClusterIP（默认） ：集群内部虚拟 IP，仅集群内可访问，微服务间互调的标准方式。
- NodePort ：在每个 Node 上开一个端口（默认 30000-32767），外部访问  `任意NodeIP:端口`  ，适合测试和简单场景。
- LoadBalancer ：云厂商自动创建外部负载均衡器（如 SLB/ELB）并转发到 NodePort，生产对外服务的标准方式，但要按实例/规则计费。
- Ingress ：七层（HTTP/HTTPS）反向抽象，按域名/路径路由到多个 Service，一个 Ingress 控制器（如 Nginx Ingress）就能接管全站入口，是"对外统一网关"的正解。

| 类型 | 访问范围 | 实现层 | 典型场景 | 注意事项 |
| --- | --- | --- | --- | --- |
| ** ClusterIP ** | 集群内 | kube-proxy 转发规则 | 微服务东西向互调 | 外部访问不了；配 DNS 名互访 |
| ** NodePort ** | 集群外 | Node 上开端口 + iptables | 临时调试、自建环境 | 端口范围受限、Node 宕机入口失效 |
| ** LoadBalancer ** | 公网/专有网络 | 云 LB → NodePort | 生产对外 TCP/UDP 服务 | 每个 Service 一个 LB，成本高 |
| ** Ingress ** | 公网（七层） | Ingress 控制器（Nginx 等） | 按域名/路径统一入口 | 需先部署控制器；只管 HTTP(S) |

### 深度解析：流量到底是怎么转发到 Pod 的

关键认知：**ClusterIP 是一个"不存在于任何网卡上"的虚拟 IP**，ping 它不靠路由，靠的是每台 Node 上的 **kube-proxy** 把"访问 ClusterIP:80 → 转发到某个真实 Pod IP:8080"写成转发规则。kube-proxy 有两种主流模式：

- iptables 模式（传统默认） ：在每个 Node 的 iptables 里写一大堆 NAT 规则，数据包经过内核时被 DNAT 到随机选中的 Pod。规则多了性能线性下降（O(n) 遍历），但简单稳定。
- IPVS 模式 ：基于内核 LVS，用哈希表存转发规则，查找 O(1)，支持 rr/lc/sh 等多种负载均衡算法，大规模集群（上千 Service）的推荐选择。

那"Pod 漂移后为什么还能找到"？因为 Service 与 Pod 之间不是写死的地址，而是**动态映射**：kubelet 监听所有 Pod 状态，只要 Pod 的 label 匹配 Service 的 selector，其 IP 就被写进对应的 **Endpoints（端点列表）**；Pod 死了自动摘除，新 Pod 起来自动加入，kube-proxy 同步刷新转发规则。DNS 层面同理：CoreDNS 把  `web.default.svc.cluster.local`  解析成 ClusterIP，这个映射永远稳定。

外部用户 https://api.example.com/orders

│

▼

┌───────────────────┐   七层路由: host + path 匹配规则

│  Ingress 控制器    │   api.example.com/orders -> order-svc:8080

│  (Nginx Ingress)  │──────────────────────────────┐

└───────────────────┘                              │

▼

┌──────────────────────────┐

集群内互调 │                  │  Service: order-svc      │

┌─────────┘                  │  ClusterIP 10.96.0.100   │

│                            │  selector: app=order     │

▼                            └────────────┬─────────────┘

┌───────────────────┐                             │ kube-proxy 转发

│  ClusterIP Service│                iptables/ipvs 规则: 随机挑一个 Endpoints

│  (虚拟 IP, 不宕机) │                             │

└───────────────────┘        ┌────────────────────┼────────────────────┐

▼                    ▼                    ▼

Pod 10.244.1.5       Pod 10.244.2.8        Pod 10.244.3.2

(Node 1)             (Node 2)              (Node 3)

Pod 挂 → 自动摘出 Endpoints，新 Pod → 自动加入

# ClusterIP Service：微服务间互调的标准写法

apiVersion: v1

kind: Service

metadata:

name: order-svc

spec:

type: ClusterIP            # 默认类型，可省略

selector:

app: order               # 动态绑定所有 label 匹配的 Pod

ports:

- port: 8080               # Service 自身暴露的端口

targetPort: 8080         # 容器实际监听的端口

# ---

# NodePort：每个 Node 开 30080 端口对外

# spec.type 改为 NodePort，增加 nodePort: 30080

# ---

# Ingress：按域名把流量路由到不同 Service

apiVersion: networking.k8s.io/v1

kind: Ingress

metadata:

name: main-ingress

spec:

rules:

- host: api.example.com

http:

paths:

- path: /orders

pathType: Prefix

backend:

service:

name: order-svc

port:

number: 8080

# 查看_service_绑定的后端 Pod 真实 IP（Endpoints 就是动态映射表）

kubectl get endpoints order-svc

# 输出示例:

# NAME        ENDPOINTS                                      AGE

# order-svc   10.244.1.5:8080,10.244.2.8:8080,10.244.3.2:8080

# 删掉一个 Pod，再看 Endpoints：IP 自动摘除，新 Pod 自动补上

kubectl delete pod order-5a2c7d-x1k2

kubectl get endpoints order-svc -w     # -w 持续观察变化

# 查看当前 kube-proxy 的工作模式

kubectl -n kube-system get cm kube-proxy -o yaml | grep mode

# 在 Pod 里用 DNS 名访问另一个服务（服务发现的最常用姿势）

kubectl exec -it order-5a2c7d-x1k2 -- curl http://user-svc:8080/health

💡**面试加分点：**① 点出 **EndpointSlice**：大规模集群下 Endpoints 对象会膨胀到几百 KB，API Server/iptables 同步压力巨大，K8s 1.21 起默认改用分片的 EndpointSlice，能讲出这个演进非常加分；② 提 **headless Service**（clusterIP: None）：不做负载均衡、直接解析出所有 Pod IP，是 StatefulSet 有状态服务的标配。

**追问：**Pod 漂移后 IP 变了，Service 为什么还能找到它？

因为 Service 根本不记 IP，它记住的是 **Label Selector**。整个链路是动态的：kubelet 持续上报 Pod 生命周期 → 匹配 selector 的 Pod IP 实时写入 Endpoints/EndpointSlice → kube-proxy 监听到变化后刷新本机 iptables/ipvs 规则 → CoreDNS 提供稳定的名字到 ClusterIP 解析。Pod 死了 IP 就从 Endpoints 摘除，新 Pod 的 IP 加入，客户端始终只访问"永远不变的 ClusterIP + DNS 名"，完全无感知。这就是**控制循环思想在网络层的体现**——不是保证 Pod 不变，而是保证"找到正确 Pod"的映射关系持续被调谐正确。

### 深度补充：headless Service 与会话保持

两个高频衍生知识点，答出来就是差异化：① **headless Service**（ `clusterIP: None` ）：不要虚拟 IP，DNS 直接解析出所有后端 Pod IP 列表，客户端自己决定连谁——StatefulSet 的标配（每个 Pod 有稳定的 DNS 名  `pod-0.svc-name.namespace.svc.cluster.local` ），数据库主从复制、gRPC 长连接场景必备。② **sessionAffinity**：Service 默认随机转发，需要会话保持时可设  `sessionAffinity: ClientIP` （iptables 模式按源 IP 哈希），让同一客户端始终落到同一个 Pod——但更推荐的方案是把会话外置到 Redis，应用保持无状态。

# headless Service：不做转发，DNS 直接解析出 Pod IP 列表

apiVersion: v1

kind: Service

metadata:

name: mysql-hs

spec:

clusterIP: None            # 关键：无虚拟 IP

selector:

app: mysql

ports:

- port: 3306

# 在 Pod 内解析 headless Service：直接返回所有 Pod IP

# nslookup mysql-hs.default.svc.cluster.local

# Address 1: 10.244.1.5 mysql-0.mysql-hs...

# Address 2: 10.244.2.8 mysql-1.mysql-hs...

# StatefulSet 的每个 Pod 都有稳定 DNS 名（重建不变）

# pod-0.svc-name.namespace.svc.cluster.local

### ⚡ 30 秒答题话术（背下来）

"Pod IP 随时漂移，所以需要 Service 做稳定入口：ClusterIP 虚拟 IP + DNS 名不变，后端通过 Label Selector 动态绑定。转发靠每台 Node 上的 kube-proxy 写 iptables 或 ipvs 规则，把访问 ClusterIP 的包 DNAT 到某个真实 Pod；小集群 iptables 够用，上千 Service 用 ipvs，哈希表 O(1) 查找。Pod 漂移之所以无感知，是因为 selector 到 Endpoints 的映射由控制循环持续调谐——Pod 换了，映射跟着换，入口永远不变。对外暴露四级递进：ClusterIP、NodePort、云 LoadBalancer、Ingress 七层网关。"

**总结：**Service = 稳定入口（ClusterIP/DNS）+ 动态后端（selector → Endpoints）+ 内核转发（iptables/ipvs）；四种类型按"集群内 → 节点 → 云 LB → 七层网关"逐级对外。

## Q4 ⭐⭐⭐⭐ 滚动更新与回滚机制是怎么工作的？发布后接口大量超时是哪个探针配错了？

这题是**生产事故高频复刻题**。面试官不满足于你背出 maxSurge/maxUnavailable 的定义，更想看到你理解 **readinessProbe 在发布链路中的关键作用**——以及"没配对会发生什么"。能主动讲出"没配 readinessProbe 导致发布期间 502"这类实战细节的候选人，面试官眼睛会亮。

### 核心回答

Deployment 的滚动更新本质是：**新旧两个 ReplicaSet 并存，副本数此消彼长**。改了 Pod 模板（如镜像版本）后，Deployment 先创建新 ReplicaSet 并按节奏扩容新 Pod、缩容旧 Pod，直到全部替换。节奏由两个参数控制：

- maxSurge ：更新过程中，允许超出期望副本数（replicas）的 最多新 Pod 数 。比如 replicas=3、maxSurge=1，则最多同时存在 4 个 Pod（先起一个新的，再杀一个旧的），保证发布期间容量不缩水。
- maxUnavailable ：更新过程中，允许 最多多少个 Pod 不可用 。设为 0 意味着必须等新 Pod 完全就绪才能杀旧 Pod，发布零损失但更慢。

而"新 Pod 什么时候算就绪"由 **readinessProbe（就绪探针）** 决定：就绪探针通过前，Pod 不会被加入 Service 的 Endpoints，不接流量。回滚则极其简单： `kubectl rollout undo`  把旧 ReplicaSet 重新扩为活跃，历史版本默认保留在  `revisionHistoryLimit` （默认 10）个 ReplicaSet 里。

| 探针类型 | 失败后果 | 作用阶段 | 典型用途 |
| --- | --- | --- | --- |
| ** livenessProbe ** （存活） | 重启容器 | 运行全程 | 检测死锁：应用假死自动拉起 |
| ** readinessProbe ** （就绪） | 摘出 Service，不接流量 | 启动后持续检测 | 发布期间挡住未就绪 Pod；依赖未恢复时临时下线 |
| ** startupProbe ** （启动） | 重启容器 | 仅启动阶段 | 慢启动应用（如大 JVM）：先屏蔽 liveness，成功后再启用其他探针 |

# 滚动更新 + 探针的完整配置（重点看 strategy 与三个探针）

apiVersion: apps/v1

kind: Deployment

metadata:

name: web

spec:

replicas: 4

revisionHistoryLimit: 10   # 保留 10 个历史 ReplicaSet 供回滚

strategy:

type: RollingUpdate

rollingUpdate:

maxSurge: 1             # 最多多起 1 个新 Pod（容量不缩水）

maxUnavailable: 0       # 不允许不可用：零损失发布，稍慢但稳

template:

spec:

containers:

- name: app

image: myapp:2.1

startupProbe:          # 慢启动保护：最多等 60s

httpGet:

path: /actuator/health

port: 8080

failureThreshold: 30

periodSeconds: 2

readinessProbe:        # 就绪探针：发布链路的命门

httpGet:

path: /actuator/health/readiness

port: 8080

initialDelaySeconds: 5

periodSeconds: 5

livenessProbe:         # 存活探针：假死自动重启

httpGet:

path: /actuator/health/liveness

port: 8080

periodSeconds: 10

# 触发滚动更新（改镜像即改 Pod 模板）

kubectl set image deployment/web app=myapp:2.1

# 实时观察发布过程：新旧 Pod 此消彼长

kubectl rollout status deployment/web

# 输出示例:

# Waiting for deployment "web" rollout to finish...

# Successfully rolled out "web"

# 查看历史版本（每个 revision 对应一个 ReplicaSet）

kubectl rollout history deployment/web

# 回滚到上一版（本质是把旧 ReplicaSet 重新扩为活跃）

kubectl rollout undo deployment/web

# 回滚到指定版本

kubectl rollout undo deployment/web --to-revision=2

# 发布出问题先暂停：修好配置再 resume 继续，避免半新半旧卡死

kubectl rollout pause deployment/web

kubectl rollout resume deployment/web

### 深度解析：发布后接口大量超时，最可能是哪个探针出问题？

这是追问的经典场景，按**故障路径**分析：

- 没配 readinessProbe（最常见） ：新 Pod 容器进程一起就被 K8s 认为就绪，立刻加进 Endpoints 接流量，但应用还在加载 Spring 上下文/建连接池/预热缓存 → 请求打过来就超时。表现是发布期间 大面积超时，发布完恢复正常 。
- readinessProbe 配了但检查端口/路径错误 ：探针一直失败，新 Pod 永远不就绪，Service 里后端被摘空 → 整个服务 503/无可用节点。
- livenessProbe 误杀 ：阈值太紧（如 periodSeconds=1、failureThreshold=1），应用 GC 停顿或慢请求就被重启 → Pod 反复 RESTARTS，发布雪上加霜。正确姿势：给足 startupProbe，liveness 宽松，readiness 严格。
- preStop 缺失 ：旧 Pod 被杀时直接断连，已到达的在途请求被打断 → 少量 502。配合  `preStop: sleep 5`  + 优雅停机可解。

💡**面试加分点：**① 讲清"readinessProbe 失败不会重启容器，只会摘流量"与 livenessProbe 失败会重启容器的区别，很多人混淆；② 提**发布金丝雀进阶**：maxSurge/maxUnavailable 只能做朴素灰度，严格的按比例灰度要走 Service mesh（Istio 流量切分）或 Ingress 注解（nginx 的 canary-weight），体现你对发布体系的纵深理解。

**追问：**maxSurge 和 maxUnavailable 都设为 0 会怎样？

不允许。两者至少有一个大于 0，否则没有任何"腾挪空间"：既不能多起新 Pod、也不能少旧 Pod，更新根本无法进行，kubectl 会直接报错。经验配置：**追求稳定用 maxSurge=1、maxUnavailable=0**（零损失发布）；追求速度可 maxUnavailable=25%。另外注意这两个值可以是数字也可以是百分比（如 25%），百分比按 replicas 向下/向上取整。

### 深度补充：优雅终止——发布不丢请求的最后一块拼图

滚动更新做对了"起"，还要做对"停"。Pod 收到删除指令后的完整流程是：Endpoints 摘除（并行进行）→ 向容器发  `SIGTERM`  → 等宽限期（默认 30 秒）→ 超时  `SIGKILL` 。但这里有个著名的竞态：摘除 Endpoints 与发送 SIGTERM 几乎同时发生，而转发规则刷新需要一点时间，如果应用立即退出，**已到达的在途请求会被打断**。生产标配是  `preStop`  钩子先 sleep 几秒，让规则刷新完成，再走应用的优雅停机（Spring Boot 的  `server.shutdown: graceful` ）。

# 优雅终止的标准配置（Java 应用示例）

spec:

terminationGracePeriodSeconds: 40   # 宽限期: 要大于 preStop + 应用停机时间

containers:

- name: app

image: myapp:2.1

lifecycle:

preStop:

exec:

command: ["sh", "-c", "sleep 10"]   # 等 Endpoints 摘除传播完

# 配合应用侧（Spring Boot 2.3+）:

# server.shutdown: graceful

# spring.lifecycle.timeout-per-shutdown-phase: 30s

# 观察终止过程: delete 后容器先经历 Terminating

kubectl get pod -w

# 强杀卡死的 Terminating Pod（先查 finalizer 再用）

kubectl delete pod web-5a2c7d-x1k2 --grace-period=0 --force

### ⚡ 30 秒答题话术（背下来）

"Deployment 滚动更新的本质是新旧 ReplicaSet 并存、副本数此消彼长：maxSurge 控制最多多起几个新 Pod，maxUnavailable 控制最多允许几个不可用，生产推荐 maxSurge=1、maxUnavailable=0 做零损失发布。新 Pod 什么时候接流量由 readinessProbe 把关——没就绪就不进 Endpoints。发布后接口大量超时，九成是没配 readinessProbe 或配错了端口路径，新 Pod 进程一起就接流量，应用还在初始化。回滚一条命令 rollout undo，本质是把旧 ReplicaSet 重新扩为活跃，历史版本由 revisionHistoryLimit 保留。"

**总结：**滚动更新 = 新旧 ReplicaSet 此消彼长，节奏由 maxSurge/maxUnavailable 控制，"就绪"由 readinessProbe 把关，回滚就是切换活跃 ReplicaSet；发布超时 90% 是 readinessProbe 缺失或误配。

## Q5 ⭐⭐⭐ ConfigMap 与 Secret？配置改了 Pod 里为什么没生效？

这题考察**配置与密钥管理**的实践细节。基础层面大家都会说"ConfigMap 放配置、Secret 放密码"，拉开差距的是：三种挂载方式的区别、热更新的生效条件、Secret 的安全性局限。追问"配置改了 Pod 里没生效"几乎每次 K8s 面试都会出现。

### 核心回答

**ConfigMap** 存非敏感配置（application.yml、nginx.conf、JVM 参数等），**Secret** 存敏感数据（密码、token、证书），二者用法几乎一致，区别在 Secret 会 base64 编码存储、可配合 RBAC 限制读取。使用方式有三种：

- 环境变量注入（env） ：把某个 key 注入为环境变量，应用读  `System.getenv()`  。 缺点：Pod 启动后不会更新，改了配置必须重启 Pod 。
- envFrom 整体注入 ：把整个 ConfigMap 的所有 key 一次性注入为环境变量，适合配置项多但同样 不支持热更新 。
- 卷挂载（volumeMounts） ：ConfigMap 以文件形式挂载到容器目录。 这是唯一支持热更新的方式 ：kubelet 周期性（约 1 分钟同步周期）把更新后的文件刷新到容器里，应用需要支持"检测文件变化重新加载"（如 Spring Cloud Kubernetes 的 refresh、nginx 的 reload）。

| 方式 | 应用侧读取 | 热更新 | 适用场景 |
| --- | --- | --- | --- |
| env 单个注入 | 环境变量 | 不支持 | 少量关键参数（如 SPRING_PROFILES_ACTIVE） |
| envFrom 整体注入 | 环境变量 | 不支持 | 配置项较多、值都是短字符串 |
| volumeMounts 卷挂载 | 读文件 | ** 支持 ** （约 1 分钟内同步） | 完整配置文件（yml/conf），需应用支持动态刷新 |

# ConfigMap：非敏感配置

apiVersion: v1

kind: ConfigMap

metadata:

name: app-config

data:                          # data 存普通配置

LOG_LEVEL: "INFO"

application.yml: |

server:

port: 8080

app:

feature-x-enabled: true

# ---

# Secret：敏感数据，值必须 base64 编码

apiVersion: v1

kind: Secret

metadata:

name: db-secret

type: Opaque

data:                          # echo -n 'root123' | base64

username: cm9vdA==

password: cm9vdDEyMw==

stringData:                    # 也可以直接写明文，提交时自动转 base64

redis-url: redis://:pass@redis:6379

# Pod 里三种方式同时演示（生产常见组合）

spec:

containers:

- name: app

image: myapp:2.1

env:                       # 方式一：单个环境变量（不热更新）

- name: LOG_LEVEL

valueFrom:

configMapKeyRef:

name: app-config

key: LOG_LEVEL

envFrom:                   # 方式二：Secret 全部 key 注入（不热更新）

- secretRef:

name: db-secret

volumeMounts:              # 方式三：卷挂载（可热更新）

- name: config-vol

mountPath: /app/config

readOnly: true

volumes:

- name: config-vol

configMap:

name: app-config

# 命令行快速创建（不必手写 YAML）

kubectl create configmap app-config --from-file=application.yml

kubectl create secret generic db-secret --from-literal=password=root123

# 修改 ConfigMap 后观察卷挂载内容的同步（约 1 分钟内）

kubectl edit configmap app-config

kubectl exec -it web-5a2c7d-x1k2 -- cat /app/config/application.yml

# 查看 Secret（data 是 base64，需手动解码才能看到明文）

kubectl get secret db-secret -o jsonpath='{.data.password}'

# 输出: cm9vdDEyMw==  <- base64，不是加密！

# echo 'cm9vdDEyMw==' | base64 -d  即可还原明文

### 深度解析：配置改了 Pod 里没生效，为什么？

这是必考追问，按挂载方式分层回答：

- 环境变量方式 → 永远不会热生效 ：环境变量在容器启动时注入进程，之后改 ConfigMap 对已运行的进程毫无影响。必须重建 Pod（  `kubectl rollout restart`  ）才生效。
- 卷挂载方式 → 有约 1 分钟同步延迟 ：kubelet 周期性同步，改完立刻 cat 文件可能还是旧的，等一下再看。而且底层实现是 符号链接换目录 （..data 原子切换），如果应用启动时缓存了文件句柄或路径，可能永远读不到新内容。
- 应用本身不支持动态刷新 ：文件确实更新了，但普通 Java 应用不会自动重读配置——需要 Spring 的  `@RefreshScope`  + 配置中心，或 nginx 这类支持 reload 的组件主动触发。
- subPath 挂载的坑 ：用  `subPath`  挂载单个文件时， 热更新完全失效 ，即使卷挂载方式也一样——这是最高频的生产踩坑点。

💡**面试加分点：**① 直言 **Secret 的 base64 只是编码不是加密**，etcd 里是明文可见的，生产要做三件事：开启 etcd 加密（encryption provider）、收紧 RBAC（谁才能 get secret）、敏感信息外移到 Vault/云 KMS；② 提 **immutable: true**：不可变 ConfigMap/Secret 能减小 kubelet watch 压力，还防误改——能说出这两个细节，说明你真在生产里管过配置。

**追问：**ConfigMap 和 Secret 的本质区别是什么？密码放 ConfigMap 行不行？

机制上完全一样（都是 key-value 数据源），区别只有三点：① Secret 数据 base64 编码存储、kubectl get 默认隐藏；② Secret 有更细的暴露控制（如只挂载到 tmpfs 内存盘而非磁盘，用  `volumeMode: ...`  的 tmpfs 特性）；③ RBAC 可对 Secret 单独设权。密码放 ConfigMap 技术上能跑，但安全审计上是硬伤——规范上讲，凡是"泄露即事故"的数据一律走 Secret，并配合 etcd 加密与外部密钥管理体系。

### 深度补充：ConfigMap 还是不够用？配置中心的边界

高阶候选人会被问"有了 ConfigMap 为什么还要 Nacos/Apollo？"。答案在**实时性与灰度**：ConfigMap 的热更新依赖 kubelet 分钟级同步 + 应用自己刷新，没有推送、没有版本审计、没有权限灰度；Nacos/Apollo 提供秒级推送、配置版本回滚、按环境/实例灰度发布和多租户权限。实践共识：**与基础设施强相关、变化少的配置（端口、日志级别）放 ConfigMap；业务动态参数、开关、限流阈值放配置中心**。两者互补而非替代。

# 不可变 ConfigMap：创建后禁止修改（防误改 + 减轻 kubelet watch 压力）

apiVersion: v1

kind: ConfigMap

metadata:

name: app-config-immutable

immutable: true              # 关键字段: 只有删除重建才能"改"配置

data:

APP_MODE: "prod"

# Secret 挂载到内存盘而非磁盘（更安全的 tmpfs 挂载）

volumes:

- name: secret-vol

secret:

secretName: db-secret

defaultMode: 0400       # 只读权限, 防容器内其他用户读取

# 改配置后一键滚动重启所有 Pod（env 注入方式的标准刷新姿势）

kubectl rollout restart deployment/web

# 对比: 直接改 ConfigMap 后查 Pod 内文件同步情况

kubectl exec web-5a2c7d-x1k2 -- ls -l /app/config/

# 输出里 ..data 是符号链接, 热更新=换链接指向的新目录

### ⚡ 30 秒答题话术（背下来）

"ConfigMap 管非敏感配置、Secret 管敏感数据，用法三种：环境变量注入最方便但启动后不再更新；envFrom 整体注入适合配置项多的场景，同样不热更新；卷挂载成文件支持热更新——kubelet 分钟级同步，但要求应用自己支持动态刷新，而且用 subPath 挂载单个文件时热更新会失效，这是最大的坑。Secret 的 base64 只是编码不是加密，生产要做 etcd 加密、RBAC 收权和外部 KMS 三件事。配置改了没生效，先分清是哪种挂载方式，再对症下药。"

**总结：**ConfigMap 管普通配置、Secret 管敏感数据；环境变量注入方便但不热更新，卷挂载可热更新但依赖应用支持，subPath 挂载是热更新失效的头号坑；Secret 的 base64 不是加密，安全要靠 etcd 加密 + RBAC + 外部 KMS。

## Q6 ⭐⭐⭐⭐ requests 和 limits 的区别？三种 QoS 等级？线上 Pod 频繁重启先查什么？

这是**资源管理与稳定性**的压轴题，也是资深面试官最爱挖的题。它把"资源配置"和"节点驱逐、OOM、限流"串成一条线，能全面检验你是"背过 K8s"还是"管过 K8s 集群"。

### 核心回答

每个容器可以声明两组资源值：

- requests（请求值） ：调度时的"占位承诺"。Scheduler 只把 Pod 调度到"剩余可分配资源 ≥ requests 之和"的节点上。它决定 你被分配到哪 ，是集群资源账本的记账依据。
- limits（上限值） ：运行时的硬顶。CPU 超过 limits 会被 限流（CFS throttling，进程被暂停等下一个周期） ，不会杀进程；内存超过 limits 会触发 OOMKilled ，容器直接被杀重启。

基于 requests/limits 的设置组合，Pod 被划入三种 **QoS（服务质量）等级**，这决定了节点资源紧张时"谁先被驱逐"：

| QoS 等级 | 判定条件 | 资源保障 | 驱逐优先级 | 典型场景 |
| --- | --- | --- | --- | --- |
| ** Guaranteed ** | 每个容器的 CPU/内存 requests == limits | 最强，资源完全预留 | 最后驱逐 | 核心数据库、支付链路 |
| ** Burstable ** | requests 节点资源不足时的驱逐顺序：先杀 **BestEffort**，再杀 **Burstable 中实际用量超出 requests 最多的**，最后才动 Guaranteed。而 Pod 内部内存超 limits 则是 **OOMKilled**（退出码 137），与驱逐是两回事。

# 资源声明 + QoS 的标准写法

spec:

containers:

- name: app

image: myapp:2.1

resources:

requests:              # 调度占位：集群按这个数记账

cpu: "500m"          # 0.5 核（m = milli，千分之一核）

memory: "1Gi"

limits:                # 运行硬顶

cpu: "1"             # 最多用 1 核，超出被限流（不杀进程）

memory: "2Gi"        # 超出立即 OOMKilled（退出码 137）

# 排查 Pod 频繁重启，第一套命令

kubectl get pods -A | grep -v Running

# 看 RESTARTS 列持续增长 + STATUS 是 OOMKilled / CrashLoopBackOff

# 第一步：看上次容器死因（最关键的一步）

kubectl describe pod web-5a2c7d-x1k2 | tail -20

# 输出示例:

#     State:          Running

#     Last State:     Terminated

#       Reason:       OOMKilled   <- 内存超 limits 被杀，调大 memory limits

#       Exit Code:    137

# 第二步：看应用日志是否 OOM 前有异常

kubectl logs web-5a2c7d-x1k2 --previous

# 第三步：看实时资源用量 vs 配额

kubectl top pod web-5a2c7d-x1k2 --containers

# 输出示例:

# POD               CONTAINER   CPU(cores)   MEMORY(bytes)

# web-5a2c7d-x1k2   app         480m         1980Mi   <- 逼近 limits 2Gi

# 查看节点上是否存在 CPU 限流（throttling）

kubectl exec -it web-5a2c7d-x1k2 -- cat /sys/fs/cgroup/cpu.stat | grep throttled

### 深度解析：CPU 超卖与限流的坑

集群所有 Pod 的 requests 之和**可以超过**节点物理资源（CPU 超卖，按 requests 调度、按 limits 运行），这是集群资源利用率的前提，但也埋了两个经典坑：

- CPU limits 限流导致接口毛刺 ：Java 应用多线程 GC、Netty 线程池容易被 CFS 突然掐断，表现为 平均 CPU 不高但 P99 延迟飙升 。业内经验是核心服务可以只设 requests 不设 CPU limits（保资源账本、不禁突发），内存则必须设 limits 防 OOM。
- JVM 不感知容器 limits ：老版本 JVM 按宿主机内存算堆大小，在 limits=2Gi 的容器里默认堆可能开到很大 → 频繁 OOMKilled。必须显式  `-Xmx`  或用 JVM 的容器感知参数（+UseContainerSupport，JDK 10+ 默认开启），且堆外内存也要留余量。

💡**面试加分点：**① 能区分两种"内存压力"：Pod 超 limits 走 OOMKilled（容器级），节点整机内存紧张走 **Node Pressure Eviction（驱逐）**，按 QoS 等级排序牺牲；② 提到 **PriorityClass** 可以在 QoS 之上进一步定义驱逐顺序，核心组件配高优先级；③ 说出"kubectl top 依赖 metrics-server，没装会报 metrics not available"这种实操细节。

**追问：**线上 Pod 频繁重启，你的排查思路是什么？

按"死因 → 资源 → 代码"三步走：**第一步** `kubectl describe pod`  看 Last State：如果 Reason 是 OOMKilled，说明内存超 limits，要么调大 memory limits，要么查内存泄漏（JVM 堆外/元空间/直接内存）；如果是 Error 且退出码是应用错误码（如 Spring 退出 1），走代码方向。**第二步** `kubectl logs --previous`  看死前的应用日志，OOM 前的 stack trace 往往直指元凶。**第三步** `kubectl top pod`  对比实际用量与 limits，判断是配额给小了还是用量异常。另外如果 STATUS 是 CrashLoopBackOff，要区分"启动即崩"（配置错误、探针误杀）与"运行一段时间后崩"（资源/内存问题），前者先查  `kubectl logs`  和探针配置，后者再查资源曲线。

### 深度补充：JVM 容器感知与资源参数实战

Java 面试必联动的一问："JVM 在容器里怎么配内存？"核心是三点：① JDK 10+ 默认开启  `+UseContainerSupport` ，JVM 能感知 cgroups 的 limits（MaxRAMPercentage 按比例算堆）；② 必须给堆外留余量——元空间、线程栈、DirectBuffer、Netty 的堆外内存都不算在 -Xmx 里，堆开到 limits 的 90% 必然 OOMKilled；③ CPU limits 影响的是 JIT 编译和 GC 线程数， `ActiveProcessorCount`  可以手动指定可用核数。

# JVM 容器感知的标准参数（limits: 2Gi 内存 / 1 核 CPU）

java -XX:+UseContainerSupport \

-XX:MaxRAMPercentage=70.0 \

-XX:InitialRAMPercentage=70.0 \

-XX:MaxDirectMemorySize=256m \

-jar app.jar

# 验证 JVM 看到的"容器内存"和核数

kubectl exec -it web-5a2c7d-x1k2 -- java -XX:+PrintFlagsFinal -version \

| grep -E 'MaxHeapSize|ActiveProcessorCount'

# 观察 CPU 限流: throttled_time 持续增长说明 limits 太紧

kubectl exec -it web-5a2c7d-x1k2 -- cat /sys/fs/cgroup/cpu.stat

# 节点维度: 查看节点可分配资源与已分配情况

kubectl describe node node-2 | grep -A 8 "Allocated resources"

### 深度补充：HPA 自动扩缩容——requests 的另一半价值

资源题的进阶考点是 HPA（Horizontal Pod Autoscaler，水平自动扩缩容）。它的计算公式是"期望副本数 = ceil(当前副本数 × 当前指标值 / 目标指标值)"，而**百分比指标的分子就是实际用量、分母基于 requests 计算**——所以没设 requests 的 Pod 根本无法用 CPU 百分比 HPA，这是"requests 必须设置"的又一理由。面试顺带能带出：HPA 扩容有稳定窗口防抖动，缩容默认要冷静 5 分钟，避免流量抖动导致副本反复横跳。

# HPA：CPU 平均利用率超过 60% 自动扩容（2~10 个副本）

apiVersion: autoscaling/v2

kind: HorizontalPodAutoscaler

metadata:

name: web-hpa

spec:

scaleTargetRef:

apiVersion: apps/v1

kind: Deployment

name: web

minReplicas: 2

maxReplicas: 10

metrics:

- type: Resource

resource:

name: cpu

target:

type: Utilization

averageUtilization: 60

# 查看 HPA 当前指标与决策（注意没有 requests 会报 unknown）

kubectl get hpa web-hpa

### ⚡ 30 秒答题话术（背下来）

"requests 是调度时的记账占位，决定 Pod 落在哪个节点；limits 是运行硬顶。两者行为完全不同：CPU 超 limits 只会被 CFS 限流，表现为延迟毛刺；内存超 limits 直接 OOMKilled，退出码 137。按 requests/limits 组合，Pod 分三档 QoS：Guaranteed 全部相等，资源最保、最后被驱逐；Burstable 介于中间，实际用量超 requests 越多越先被驱逐；BestEffort 什么都不设，节点一紧张最先被杀。线上 Pod 频繁重启，第一步 describe 看 Last State 的 Reason 和退出码，OOMKilled 就查内存，应用退出码就查日志和探针。"

**总结：**requests 管调度记账、limits 管运行硬顶；CPU 超限是限流、内存超限是 OOMKilled；QoS 三档（Guaranteed/Burstable/BestEffort）决定节点紧张时谁先被驱逐；Pod 频繁重启先看 describe 的 Last State 和退出码 137。

## 🎯 面试前自检清单

对照下面 8 条，能张口就来才算真懂 K8s：

- 能一句话说清 K8s 解决的单机 Docker 三大短板：调度、自愈、伸缩
- 能画出 Deployment → ReplicaSet → Pod 层级图，并解释滚动更新时新旧 RS 并存
- 能说出 sidecar 模式的三个典型场景：日志采集、服务网格代理、配置同步
- 能讲全 Service 四种暴露方式，以及 iptables 与 ipvs 模式的性能差异
- 能解释"Pod 漂移 IP 变了 Service 为什么还能找到"：selector → Endpoints → kube-proxy 动态调谐
- 能说清三种探针的区别，以及发布超时 90% 是 readinessProbe 的问题
- 能列出 ConfigMap 三种使用方式及热更新生效条件（卷挂载 + 应用支持刷新 + 非 subPath）
- 能区分 requests/limits 的职责、CPU 限流与 OOMKilled、三种 QoS 的驱逐顺序

## 🔥 面试连环追问预测

面试官听完你的标准回答，常顺着往下挖这几刀，提前备好：

- Q： K8s 的控制平面由哪些组件组成？ A： API Server（唯一入口）、etcd（状态存储）、Scheduler（调度决策）、Controller Manager（各类控制器）；Node 上是 kubelet + kube-proxy + 容器运行时。
- Q： Deployment 和 StatefulSet 的区别？ A： StatefulSet 提供稳定的网络标识（pod-0/1/2）和稳定存储（PVC 模板），适合数据库/消息队列；Deployment 的 Pod 名随机、无状态、可任意替换。
- Q： Pod 一直 Pending 是为什么？ A： 调度不出去：资源不够（requests 过大）、节点有污点没容忍、亲和性不满足、PVC 未绑定，describe pod 的 Events 一看便知。
- Q： HPA 是怎么工作的？ A： metrics-server 采集指标 → HPA 控制器对比目标值（如 CPU 60%）计算期望副本数 → 调 Deployment 的 replicas，注意必须有 requests 才能算百分比。
- Q： Pod 优雅终止流程？ A： 删 Pod → Endpoints 摘除（并行）→ 发 SIGTERM → 等宽限期（默认 30s）→ 未退出则 SIGKILL；要配 preStop + 优雅停机才不丢在途请求。
- Q： 一个 Pod 的创建过程？ A： 提交到 API Server → etcd 落库 → Scheduler 打分选节点 → 绑定结果写回 → 目标 Node 的 kubelet 拉镜像、创建容器、挂探针 → 上报状态。

## 本课小结

| 面试题 | 核心要点 | 难度 |
| --- | --- | --- |
| ** Q1 K8s 是什么 ** | 解决单机 Docker 的调度/自愈/伸缩；声明式 API + 控制循环；Compose 单机、Swarm 落后、K8s 是生产事实标准 | ★★ |
| ** Q2 Pod 与 Controller ** | Pod 是最小调度单元但无自愈；ReplicaSet 保副本数、Deployment 管版本与回滚；三层逐层委托；sidecar 共享网络/存储/生命周期 | ★★★ |
| ** Q3 Service 与负载均衡 ** | 四种暴露方式（ClusterIP/NodePort/LoadBalancer/Ingress）；ClusterIP 是虚拟 IP，转发靠 iptables/ipvs；selector → Endpoints 动态映射 | ★★★★ |
| ** Q4 滚动更新与回滚 ** | 新旧 ReplicaSet 此消彼长；maxSurge/maxUnavailable 控节奏；readinessProbe 是发布命门；rollout undo 切换活跃 RS | ★★★★ |
| ** Q5 ConfigMap 与 Secret ** | env/envFrom 不热更新、卷挂载可热更新（subPath 除外）；Secret 的 base64 不是加密；etcd 加密 + RBAC + 外部 KMS | ★★★ |
| ** Q6 资源限制与 QoS ** | requests 管调度、limits 管硬顶；CPU 超限限流、内存超限 OOMKilled；Guaranteed/Burstable/BestEffort 决定驱逐顺序 | ★★★★ |

下次课：**《第二十一课：场景设计题高频面试题深度解析》**——秒杀系统怎么设计、短链服务怎么设计、怎么设计一个分布式 ID 生成器……大厂终面最爱考的场景设计题，给你一套可复用的答题框架与经典案例。

### 📚 延伸阅读建议

想把 K8s 面试答出纵深，建议顺着三条线深入：① 原理侧啃一啃 **kube-proxy 的 iptables/ipvs 转发链路**，动手  `iptables-save`  看真实规则；② 发布侧实践 **readinessProbe + preStop + 优雅停机**的完整组合，亲手复现"发布超时"事故；③ 稳定性侧理解 **QoS 与驱逐机制**，在测试集群模拟节点内存压力观察驱逐顺序。把"会 kubectl"升级为"懂原理、能排障"，面试官很难不给你加分。

最后提醒一句：K8s 面试最忌"背名词"。比如被问"Service 是什么"，别只答"做负载均衡的"，要能顺着说"Pod IP 随生灭漂移 → 需要稳定入口 → ClusterIP 是虚拟 IP 靠转发规则 → 后端靠 selector 动态写 Endpoints → 所以 Pod 漂移无感知"。这种"一句接一句"的因果链，才是和背题选手拉开差距的地方。下期我们进入场景设计题，教你在白板上讲出一个让面试官点头的方案。

**📖 获取完整资料包**

在公众号回复「**K8s面试**」，获取以下资料：
1. Kubernetes 高频面试题精选 40 道（含考察意图与标准答案）
2. Deployment / Service / Ingress 实战 YAML 模板合集
3. kubectl 排障命令速查表（Pending / OOMKilled / CrashLoopBackOff）
4. K8s 核心原理知识脑图 PDF（架构图 + 网络模型 + 调度流程）

💬 面试宝典 · 技术交流群

K8s 八股背了就忘、面试官一追问就露馅？kubectl 命令手生、PVC 和 PV 的关系总记不清？发布完接口超时、Pod 反复重启，对着报错干瞪眼？
加入面试交流群，和群友一起刷 K8s 高频题，拆解 Service 转发原理，实战滚动更新与排障命令！
群内每日推送面试题打卡，每周集群实战，带你从"背八股"到"懂原理、能落地"。

**👉 点击下方菜单「联系我」→ 扫码添加 → 备注「进群」**

### ❤️ 面试宝典 · 每周五更新

关注「从CRUD到架构师」，面试不再慌
下周预告：第二十一课 · 场景设计题高频面试题深度解析

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247484250&idx=1&sn=c64e07fc8f921c339f1daae4f17ad619&chksm=f39a7a0dc4edf31be0ffee6d3f8029c8f0f246d6dba1e7b2b7632aa07d294cc8b4c1077bda79
