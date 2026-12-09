---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247484288&idx=1&sn=d3cbc59d1efd08fc44af81dd8a8e33d7&chksm=f39a7ad7c4edf3c126477b28d2d79c7012d9e4547f3324f27f847ca9645e70a95711e476d4be"
title: "第二十二课：Kubernetes核心原理与云原生实践"
account: "从CRUD到架构师"
published_at: "2026-11-04 08:06:00"
saved_at: "2026-12-04 00:14:15"
sync_id: "art_5e1c0e2baa344096985af2727cb13626"
parse_status: "ok"
---

# 第二十二课：Kubernetes核心原理与云原生实践

**💜 架构师之路**

# 第二十二课：Kubernetes核心原理与云原生实践

2026-11-04 · 阅读约 20 分钟 · 上一课把镜像做小了，这一课解决"20 个实例到底谁来管"

### 🎯 本课目标 1. 说清楚 Docker 解决的是什么、K8s 又额外解决了什么——多机部署、扩缩容、故障自愈、滚动发布这四件"手工活"，编排分别用什么机制接管 2. 吃透 K8s 架构全貌：Master 四大组件与 Node 三件套的职责边界，以及 声明式 API + 控制器模式 这把"理解 K8s 的钥匙" 3. 把 Pod / ReplicaSet / Deployment / Service / Ingress / ConfigMap / Secret 串成一条"从一份 yaml 到流量真的进来"的完整链路 4. 掌握调度与自愈原理：预选 + 优选两阶段、亲和与反亲和、污点与容忍，以及探针三兄弟的区别与配错后果 5. 会写生产可用的 Deployment / Service / HPA / PDB YAML，理解 requests/limits 与三种 QoS，并避开 5 类真实生产事故

## 一、问题背景：Docker 解决了单机，然后呢？

上一课我们把镜像从 1.2GB 瘦到 180MB，把一个 Java 服务连同它的 JDK、时区、字体、依赖全部打包成了不可变的交付物。这一步很关键，但它只解决了"**一个容器在一台机器上跑起来**"这件事。

而真实的线上环境不长这样。真实环境是：一个服务 20 个实例分布在 8 台机器上，其中 3 台是去年上的旧机型；每天平均发版 4 次；凌晨两点被告警叫醒是常事。这时候你会发现，Docker 给你的所有能力，在一台机器外面就全部失效了。

### 三个现场，指向同一个空白

**现场一：扩容是一场手工劳动。**大促前要把订单服务从 4 个实例扩到 20 个。手工做法是：先看哪几台机器资源有空闲，再 SSH 上去  `docker run` ，再把这 16 个新容器 IP 逐个加进 Nginx 的 upstream，再 reload。整个过程 40 分钟，而且这 16 个 IP 是**硬编码**的——容器一重启 IP 就变，配置立刻失效。

**现场二：故障自愈靠"人肉监控"。**某个实例的 JVM 卡死了，进程还在、端口还听着、但已经不能处理请求。Docker 的  `--restart=always`  完全不起作用，因为它只看"进程死没死"，不看"服务还能不能用"。于是这个坏实例一直挂在 Nginx 的列表里，把 1/4 的流量吃进去然后全部超时。

**现场三：发布就是一次心跳。**手写脚本一个一个停、一个一个起，中间那几分钟没有实例在提供旧版本服务，也没有优雅停机的保证，用户请求直接被拒。想回滚？重新把上一版镜像再手工滚一遍，耗时和风险是双份的。

# 手工编排的"日常"，每一个箭头都是一次人肉操作

$ ssh node-03

$ docker run -d --name order-5 -p 8085:8080 order-service:1.4.2

# ... 重复 16 次，分布在 4 台机器上，还要记住哪个实例在哪台机器

$ vim /etc/nginx/conf.d/order.conf      # 手工加 16 个 server 行

$ nginx -t && nginx -s reload

# 故障：容器还活着（Up 3 days），但接口 500 -> restart 策略不生效

$ docker ps --filter name=order

CONTAINER ID   STATUS         PORTS                    NAMES

a1b2c3d4e5f6   Up 3 days      0.0.0.0:8085->8080/tcp   order-5

# 于是它继续在 upstream 里吃流量，直到有人肉眼发现

# 发布：中间 4 个实例全部不可用，用户看到的就是 502

$ for i in 1 2 3 4; do docker stop order-$i && docker rm order-$i; done

$ for i in 1 2 3 4; do docker run -d --name order-$i order-service:1.4.3; done

# 本质：状态散落在"人的记忆"和"机器的现状"里，没有唯一真相

把这三个现场抽象一下，就得到了编排要回答的四个问题。K8s 的全部设计，都是在回答这四个问题：

| 四个问题 | 手工时代的做法 | K8s 的接管方式 |
| --- | --- | --- |
| ** 部署到多台机器 ** 哪个实例放哪台机器 | 人看资源、人手选机器 | ** Scheduler 两阶段调度 ** ：预选筛掉不满足条件的节点，优选打分选出最优节点，自动绑定 |
| ** 按需扩缩容 ** 流量涨了要 20 个、跌了要 3 个 | 手工  `docker run`  + 改 Nginx 配置 | ** 声明式副本数 + HPA ** ：你只写  `replicas: 4`  ，控制器负责把实际副本数调到位；HPA 按 CPU/自定义指标自动改这个数 |
| ** 故障自愈 ** 实例挂了、机器宕机了 |  `--restart=always`  + 人肉看告警 | ** 控制器调谐循环 ** ：期望 4 个实际 3 个就补 1 个； ** readiness 探针 ** 把"活着但不能服务"的实例摘出流量 |
| ** 滚动发布与回滚 ** 不停机换版本、随时能退回 | 手工脚本逐个停起，无优雅停机 | ** Deployment 滚动更新 ** ：按  `maxSurge`  /  `maxUnavailable`  控制节奏，配合探针保证新实例真可用；回滚就是  `rollout undo`  |

💡**架构师视角的一句话总结：**Docker 解决的是**交付物**问题（一个可复现的镜像），K8s 解决的是**期望状态**问题（"我要 4 个实例运行在集群里"这件事怎么自动成立）。前者是名词，后者是动词。**容器编排真正的难点不是"怎么起容器"，而是"怎么知道现在需要起几个、起在哪里、以及怎么知道它到底好不好用"**——这也是后面每一章都在回答的三件事。

### 所以 K8s 到底是一层什么东西

换个角度看得更清楚。K8s 是压在你所有机器之上的一层**抽象**，它把"机器"这个概念彻底抹掉了：

- 第一层：把 N 台机器变成一台"逻辑计算机"。 你不再关心集群里有几台机器、什么配置、哪台有空闲。你面对的是一个统一的资源池，Scheduler 负责在里面找位置。
- 第二层：把进程变成"可声明的对象"。 你不再写  `java -jar xxx.jar`  这种命令，而是写一份 yaml 描述"我要一个什么样子的 Pod"。命令是过程，对象是状态，状态可以被存储、被对比、被修正。
- 第三层：把运维动作变成"控制器"。 扩容不是一个动作，而是一个持续运行的控制器；自愈不是一个脚本，而是一个永不停止的对比循环。这就是下一章的 声明式 API 。

## 二、架构全貌：Master、Node 与"声明式"这把钥匙

先把组件地图摊开。整个集群在物理上分成两类节点：负责"做决定"的**控制平面（Control Plane / Master）**，和负责"干活"的**工作节点（Node）**。

### 控制平面：四个组件，各管一段

- kube-apiserver：唯一入口，也是唯一会和 etcd 说话的人。 所有组件（包括 kubectl、Scheduler、kubelet）都只跟 apiserver 通信，彼此之间 从不直连 。它负责认证（你是谁）、鉴权（你能干什么）、准入控制（这个请求合不合规），然后把对象写进 etcd。 整个 K8s 的组件解耦，全靠这个"星型拓扑" 。
- etcd：集群的唯一数据源。 所有对象都存这里，是判断"期望状态是什么"的 唯一真相 。它用 Raft 保证强一致。 etcd 挂了，集群就失去了记忆 ——已有容器还能跑，但任何变更都做不了、任何控制器都无法调谐。
- kube-scheduler：决定 Pod 落在哪个节点。 它 watch 到"有 Pod 还没绑定节点"就进入两阶段决策：先 预选 筛掉资源不够/不满足亲和性的节点，再 优选 给剩下的节点打分，最后把最高分节点写回 Pod 的  `spec.nodeName`  （这叫 Bind）。注意： Scheduler 只负责做决定，不负责启动容器 。
- kube-controller-manager：三十多个控制器的集合体。 Deployment、ReplicaSet、Node、EndpointSlice、Job 控制器……它们全都是同一个模式： watch 对象 → 对比期望与现状 → 发起变更 。这是下一节要讲的调谐循环。

### 工作节点：三件套，负责让容器真的跑起来

- kubelet：节点上的"总管"。 它 watch 分配给自己节点的 Pod，然后指挥容器运行时去拉镜像、起容器、挂卷；同时周期性地执行 探针 ，把 Pod 的真实状态上报回 apiserver。 探针是 kubelet 在跑，不是容器自己在跑 ——这一点想清楚，很多探针的坑就通了。
- kube-proxy：Service 转发规则的维护者。 它把 Service 的虚拟 IP（ClusterIP）翻译成本节点上真实的 iptables/ipvs 规则，让发往 ClusterIP 的包能被负载均衡到某个 Pod IP 上。
- 容器运行时（containerd / CRI-O）：真正干活的那双手。 kubelet 通过 CRI 接口调用它，由它去调 runc、拉镜像、起容器。Docker 从 1.24 起不再是默认运行时，因为它不符合 CRI 规范——这也是"K8s 抛弃 Docker"这个传言的真相： 抛弃的是 dockershim 这层适配，不是容器镜像标准 。

### 架构总览图

┌─ 控制平面 Control Plane（生产建议 3 节点高可用）─────────────────────

│   kubectl / CI / Dashboard

│        │  只认一个入口

│        ▼

│   ┌──────────────────┐      ┌──────────────────────────────┐

│   │  kube-apiserver  │◀────▶│  etcd（唯一数据源 / 唯一真相） │

│   │  认证·鉴权·准入   │      │  Raft 强一致 · 必须定期备份     │

│   └────────┬─────────┘      └──────────────────────────────┘

│            │  ↑↓ watch（所有组件只跟 apiserver 说话，互相不直连）

│   ┌────────▼─────────┐      ┌──────────────────────────────┐

│   │ kube-scheduler   │      │ kube-controller-manager      │

│   │ 预选 -> 优选      │      │ Deployment / RS / Node /     │

│   │ 只做决定不干活     │      │ EndpointSlice 等 30+ 控制器   │

│   └──────────────────┘      └──────────────────────────────┘

└──────────────────────────────────────────────────────────────────

│ 下发 Pod 与转发规则

▼

┌─ 工作节点 Node 1 / Node 2 / Node 3 ... ─────────────────────────

│   kubelet       管本节点 Pod 生命周期 · 执行探针 · 上报状态

│   kube-proxy    维护 Service 转发规则（iptables / ipvs）

│   containerd    经 CRI 接口真正拉镜像、起容器

│   ┌───────────┐  ┌───────────┐  ┌───────────┐

│   │  Pod A    │  │  Pod B    │  │  Pod C    │  最小调度单位，

│   └───────────┘  └───────────┘  └───────────┘  共享 Network/IPC/UTS

└──────────────────────────────────────────────────────────────────

### 声明式 vs 命令式：理解 K8s 的唯一钥匙

如果这一课只能记住一件事，那应该是这一节。官方文档里反复出现一句话：**Kubernetes 是一个声明式系统**。很多人把它当成一句宣传语，而实际上它是整个系统能成立的**机制**。

# ── 命令式：我告诉你"做什么动作" ────────────────────────────

$ kubectl run order --image=order-service:1.4.2

$ kubectl scale deployment order --replicas=8

# 动作执行完就结束了，集群不会记住"你的意图"

# 后果：别人再 scale 一下、Pod 被误删了、节点重启了——没人知道该恢复成什么样

# ── 声明式：我告诉你"我要的结果是什么" ───────────────────────

# order-deploy.yaml

apiVersion: apps/v1

kind: Deployment

metadata: { name: order-service }

spec:

replicas: 4            # ← 期望状态：集群里应该始终有 4 个

$ kubectl apply -f order-deploy.yaml

deployment.apps/order-service configured

# 这份 yaml 就是"意图"，被持久化进 etcd，控制器会持续把现实拉回"4 个"

# 同样的意图，重复 apply 100 次，结果一致 —— 这叫幂等

$ kubectl apply -f order-deploy.yaml && kubectl apply -f order-deploy.yaml

deployment.apps/order-service unchanged

deployment.apps/order-service unchanged

| 维度 | 命令式（run / scale / edit） | 声明式（apply -f） |
| --- | --- | --- |
| ** 表达内容 ** | 一个动作："把副本改成 8" | 一个状态："副本数应该是 8" |
| ** 是否持久化 ** | 动作本身不留痕，只有结果进了 etcd | 意图直接作为对象存进 etcd |
| ** 能否自动纠偏 ** | 不能，执行完就没人管了 | 能，控制器在无限循环里对比期望与实际 |
| ** 是否幂等 ** | 不幂等，重复执行会反复触发变更流程 | 幂等，重复 apply 结果是  `unchanged`  |
| ** 可版本化 ** | 只能靠人记、靠 shell history | yaml 进 Git 就是完整变更历史，可 review、可回滚 |
| ** 多环境一致性 ** | 几乎不可能保证 | 同一份 yaml + 不同 overlay，天然一致 |
| ** 适合场景 ** | 临时排查、看状态（  `get`  /  `describe`  /  `logs`  ） | 一切生产变更。生产环境应 ** 禁止手工 edit ** |

⚠️ **一条铁律： `kubectl get`  随便用， `kubectl edit`  生产禁用。**手工  `edit`  改出来的状态**只活在集群里，不在 Git 里**。下次有人执行  `kubectl apply -f` ，你改的东西会被静默覆盖；更糟的是，这次改动成了"没人知道的配置漂移"，出故障时排查会绕很大弯路。**正确做法是改 yaml、提 PR、合并后由 CI 执行 apply。**

### 调谐循环：期望状态如何一步步变成现实

声明式要能成立，必须有一个永不停歇的"校对员"。在 K8s 里，这个校对员就是**控制器（Controller）**，它跑的是一个最朴素但极其强大的循环：**观察现状 → 对比期望 → 发起变更 → 观察新现状 → ……**

控制器模式：Reconcile Loop（调谐循环）

① 期望状态 Desired State

Deployment.spec.replicas = 4     ← 来自你写的 yaml

│

▼

② 观察实际状态 Observed State

list Pods where owner = 这个 Deployment  ->  发现 3 个 Running

│

▼

③ diff = 4 - 3 = +1

┌───────┴────────┐

▼                ▼

缺了就补          多了就删（没 OwnerRef 的先删）

│

▼

④ 写回 apiserver（etcd）-> 触发下一轮 watch 事件 -> 回到 ①，永不停止

关键特性：循环是"看状态"驱动的，不是"看事件"驱动的。

所以丢一个事件不会导致系统失准 —— 下一轮扫描一定会发现差异并修正。

这叫 level-triggered（状态驱动），而不是 edge-triggered（事件驱动）。

── 这也是 K8s 在极端故障下依然能自愈的根本原因。

这个循环有一个极其重要的设计细节值得单独说：它是 **level-triggered（看状态）**而不是 **edge-triggered（看事件）**。意思是控制器不关心"错过了哪些变化事件"，它每一轮都重新读一遍全量现状再做 diff。这带来一个漂亮的工程结论：**丢事件不会让集群失准，最多让收敛慢一轮**。这就是为什么 K8s 能在网络抖动、组件重启、apiserver 短时不可用的各种恶劣条件下，最终仍然收敛到正确状态。

💡**用这个模型解释三件事：**① 为什么 Pod 删了会自动重建？因为 Deployment 控制器下一轮 diff 就发现少了一个。**② 为什么改了挂载的 ConfigMap，有时候要过十几秒才生效？**因为 kubelet 的同步周期是分钟级的。**③ 为什么  `kubectl apply`  之后 Pod 不是立刻就有？**因为 apply 只是把期望状态写进 etcd，接下来还要经过 Scheduler 绑定 → kubelet 拉镜像 → 容器启动 → 探针通过，这是一条异步链路。**理解"异步 + 最终一致"，能解释你在 K8s 里 80% 的"怎么还没好"。**

## 三、核心对象：从一份 yaml 到流量进来的完整链路

K8s 的对象名字很多，但它们不是并列关系，而是**层层委托**的关系。理解了委托链，也就理解了"为什么我改的是 Deployment，出来的却是 Pod"。

### Pod：为什么最小调度单位不是容器

K8s 不做"调度容器"这件事，它调度的是 Pod。很多人第一次听到会问：一个 Pod 里通常就一个业务容器，包一层有什么意义？

答案是：**Pod 是"共享一组命名空间的容器组"**。同一个 Pod 里的所有容器共享 Network / IPC / UTS 命名空间，也就是**共享同一个 IP 和端口空间**。它们之间用  `localhost`  就能互相访问，可以挂载同一个 Volume，可以通过进程间通信协作（比如 Service Mesh 的 sidecar 注入）。

为了实现这套共享，每个 Pod 里都会先起一个**pause 容器**（也叫 infra 容器），它什么都不干，只负责持有这些命名空间。业务容器加入它的命名空间，共享它的 IP。pause 容器生命周期跟 Pod 完全一致，业务容器重启不影响 Pod 的 IP—— **这就是 Pod IP 在容器重启后保持不变的原因**。

⚠️ **由此推出三条硬约束：**① 同一个 Pod 内的两个容器**不能监听同一个端口**（端口空间共享）；② Pod 是**临时且不可修复**的——Pod 挂了不该去"修"它，而是让控制器重建一个新的；③ **不要直接创建裸 Pod**（ `kind: Pod` ）。裸 Pod 没有控制器托管，节点故障时它就永久消失了，没有人会补一个新的。生产环境永远通过 Deployment / StatefulSet / DaemonSet 创建 Pod。

### Deployment 与 ReplicaSet：谁在管副本数

三者是明确的**三层委托**：**Deployment** 是你写的对象，声明"我要 4 个实例、用哪个镜像、什么滚动策略"，它**不直接管 Pod**；**ReplicaSet** 由 Deployment 创建，代表"某一个镜像版本的副本集合"，它才是真正保证"副本数等于 N"的角色；**Pod** 由 ReplicaSet 创建，带上  `ownerReferences`  指向自己的 RS。

为什么要多一层 ReplicaSet？答案在滚动更新上：发布新版本时，Deployment 会**新建一个 ReplicaSet**（v2），把它的副本数从 0 慢慢加到 4，同时把旧 RS（v1）的副本数从 4 慢慢降到 0。整个过程两个 RS 并存，节奏由  `maxSurge`  /  `maxUnavailable`  控制。**旧 RS 不会被立刻删除**（保留  `revisionHistoryLimit`  个），所以  `rollout undo`  才能秒级回滚——它只是把旧 RS 的副本数又调回去而已。

### Service 与 Ingress：一个对内，一个对外

Pod IP 是**易失**的：Pod 重建就换一个 IP，扩缩容时 IP 集合一直在变，所以客户端绝对不能直接连 Pod IP。**Service** 提供**一个稳定的虚拟 IP（ClusterIP）和稳定的 DNS 名字**，背后自动维护一组 Pod。它靠**标签选择器**找到 Pod，把它们的 IP 写进 EndpointSlice 对象；Pod 来去无常，Service 名字永远不变。**Ingress** 解决的是**七层**问题：集群外的流量怎么按域名和路径进来。HTTP 路由、TLS 终止这些事，Service 这个四层抽象做不了。

### ConfigMap 与 Secret：让配置离开镜像

上一课我们强调镜像不可变，那配置怎么办？答案是把配置抽出来，以对象形式注入：**ConfigMap** 存普通配置，**Secret** 存敏感信息（base64 编码，注意**只是编码不是加密**，生产要开 etcd 静态加密 + RBAC 严格管控）。注入方式有两种：作为**环境变量**（启动时读一次，改了必须重启才生效），或作为**文件挂载**（kubelet 周期性同步，改了最终会生效）。**这个区别是后面一个经典事故的根源。**

### 一条完整链路：从 yaml 到流量进来

① 你提交的声明

kubectl apply -f order-deploy.yaml   （kind: Deployment, replicas: 4）

→ 写入 etcd，被持久化为"期望状态"

② Deployment 控制器（跑在 Master 的 controller-manager 里）

发现没有对应的 ReplicaSet  ->  创建一个 RS（带 pod-template-hash）

③ ReplicaSet 控制器

发现期望 4 个实际 0 个  ->  创建 4 个 Pod（此时 nodeName 为空）

④ kube-scheduler：watch 到 4 个未绑定的 Pod

预选 Filter：资源够不够 / 污点能不能容忍 / 亲和性满不满足

优选 Score：镜像是否已缓存 / 负载是否均衡 / 拓扑是否分散

->  Bind：把选中的节点写进 Pod.spec.nodeName

⑤ 目标节点的 kubelet

经 CRI 调 containerd：拉镜像 -> 建 sandbox（pause）-> 起业务容器

执行 startupProbe -> readinessProbe 通过，上报 Running / Ready

⑥ EndpointSlice 控制器

发现 Pod 标签匹配 Service 的 selector 且 Ready == true

->  把这个 Pod IP 加进 EndpointSlice（不 Ready 的会被摘掉）

⑦ Service（ClusterIP: 10.96.13.42）

CoreDNS 生成域名：order-service.order-prod.svc.cluster.local

kube-proxy 生成 iptables/ipvs 规则：

10.96.13.42:8080  ->  { 10.244.1.7:8080, 10.244.2.9:8080, ... }

⑧ 集群内调用方访问 http://order-service:8080/order  -> 负载均衡到某个 Ready 的 Pod

⑨ Ingress（对外）：用户访问 https://api.example.com/order

->  Ingress Controller 按 host + path 匹配 -> 转发到 order-service:8080

### 生产可用的 Deployment 完整 YAML

下面这份不是"能跑"的最小示例，而是**生产该有的样子**：资源限制、三类探针、优雅停机、滚动策略、拓扑分散、安全上下文一个都不少。请对着注释逐行看。

# order-deploy.yaml —— 生产版 Deployment（逐行注释）

apiVersion: apps/v1

kind: Deployment

metadata:

name: order-service

namespace: order-prod

labels: { app: order-service, version: "1.4.2" }

spec:

replicas: 4

revisionHistoryLimit: 5              # 保留 5 个历史 RS，决定能回滚多少步

progressDeadlineSeconds: 600         # 10 分钟无进展则标记发布失败（不会自动回滚）

strategy:

type: RollingUpdate

rollingUpdate:

maxSurge: 1                      # 最多多出 1 个

maxUnavailable: 0                # 一个都不许不可用 —— 零中断发布的关键

selector: { matchLabels: { app: order-service } }   # 一旦创建不可修改

template:

metadata:

labels: { app: order-service, version: "1.4.2" }

spec:

terminationGracePeriodSeconds: 45 # 优雅停机宽限期，要大于应用自身收尾时间

securityContext: { runAsNonRoot: true, runAsUser: 1000 }

topologySpreadConstraints:        # 4 个副本尽量分散到不同节点

- { maxSkew: 1, topologyKey: kubernetes.io/hostname, whenUnsatisfiable: ScheduleAnyway,

labelSelector: { matchLabels: { app: order-service } } }

containers:

- name: app

image: registry.example.com/order-service:1.4.2

imagePullPolicy: IfNotPresent   # 生产禁用 Always（:latest 本身也不该用）

ports: [ { name: http, containerPort: 8080 } ]

env:

- { name: SPRING_PROFILES_ACTIVE, value: "prod" }

- name: JAVA_TOOL_OPTIONS

value: "-XX:MaxRAMPercentage=70.0 -XX:MaxMetaspaceSize=256m -XX:+UseG1GC"

- name: DB_PASSWORD

valueFrom: { secretKeyRef: { name: order-db-secret, key: password } }  # 敏感信息走 Secret

resources:                          # ★ 最重要的两行，第六章详细讲

requests: { cpu: "500m", memory: "1Gi" }     # 调度依据 + 保底

limits:   { cpu: "2",    memory: "1536Mi" }  # 硬上限

startupProbe:   { httpGet: { path: /actuator/health/readiness, port: 8080 }, periodSeconds: 5,  failureThreshold: 30 }

readinessProbe: { httpGet: { path: /actuator/health/readiness, port: 8080 }, periodSeconds: 5,  failureThreshold: 3 }

livenessProbe:  { httpGet: { path: /actuator/health/liveness,  port: 8080 }, periodSeconds: 10, failureThreshold: 3 }

lifecycle:

preStop: { exec: { command: ["sh", "-c", "sleep 5"] } }   # 先摘流量再退出

volumeMounts: [ { name: config, mountPath: /app/config, readOnly: true } ]

volumes: [ { name: config, configMap: { name: order-config } } ]

### Service 与 Ingress 的对应配置

# order-svc.yaml —— 集群内访问入口

apiVersion: v1

kind: Service

metadata: { name: order-service, namespace: order-prod }

spec:

type: ClusterIP                   # 默认类型，只在集群内可达

selector: { app: order-service }   # ← 与 Pod 模板标签一致，Service 靠它"收拢" Pod

ports:

- { name: http, port: 8080, targetPort: http, protocol: TCP }

# port 是 Service 暴露的端口；targetPort 是转发到 Pod 的哪个端口（写名字更稳）

# order-ingress.yaml —— 集群外访问入口（七层）

apiVersion: networking.k8s.io/v1

kind: Ingress

metadata:

name: order-ingress

namespace: order-prod

annotations: { nginx.ingress.kubernetes.io/proxy-body-size: "20m" }

spec:

ingressClassName: nginx          # 交给哪个 Ingress Controller 处理

tls:

- { hosts: ["api.example.com"], secretName: api-tls-secret }   # TLS 在这一层终止

rules:

- host: api.example.com

http:

paths:

- path: /order

pathType: Prefix

backend:

service: { name: order-service, port: { number: 8080 } }   # 转发到 Service，不是 Pod

### 常用 kubectl 速查（多看状态，少改对象）

# ── 看：定位问题的第一步，永远是看"对象现在长什么样" ────────

$ kubectl -n order-prod get deploy,rs,pod -o wide

$ kubectl -n order-prod get pod -w

$ kubectl -n order-prod describe pod <pod-name>            # ★ 最重要，重点看 Events

$ kubectl -n order-prod get events --sort-by='.lastTimestamp' | tail -30

$ kubectl -n order-prod logs <pod-name> --previous         # 崩溃前那个容器的日志

$ kubectl -n order-prod exec -it <pod-name> -- sh          # distroless 镜像没 shell

$ kubectl -n order-prod get pod <pod-name>     -o jsonpath='{.status.containerStatuses[0].lastState.terminated.reason}'

# 常见状态：Pending（调度不了）/ ImagePullBackOff（拉不到镜像）

#   CrashLoopBackOff（起了又挂）/ OOMKilled（内存超限，退出码 137）

#   Running 但 0/1 Ready（探针没过，流量进不来）

# ── 发布与回滚 ──────────────────────────────────────────────

$ kubectl -n order-prod rollout status deploy/order-service

$ kubectl -n order-prod rollout undo deploy/order-service --to-revision=3

$ kubectl -n order-prod rollout restart deploy/order-service    # 改了 ConfigMap 后常用

# ── 集群级：etcd 备份（务必配成定时任务！）───────────────────

$ ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-$(date +%F).db --endpoints=https://127.0.0.1:2379

# 只备份不演练 = 没有备份。每季度至少做一次恢复演练。

💡**排障的通用顺序（比背命令有用）：** `get pod`  看状态 →  `describe pod`  看 Events 和 Conditions → 判断是"调度阶段"还是"运行阶段"问题。调度阶段问题（Pending）看资源、污点、亲和性；运行阶段问题看镜像、探针、日志、退出码。**绝大多数"起不来"的答案就在  `describe`  最后那几行 Events 里**，不需要猜。

## 四、调度与自愈：两阶段调度与探针三兄弟

Pod 创建出来了，接下来要决定它去哪台机器，还要决定它"算不算健康"。这是 K8s 里最容易出生产事故的两块，也是面试最爱问的两块。

### Scheduler 的两阶段：先排除，再打分

**第一阶段预选（Filter / Predicates）**把所有节点过一遍，**硬性条件**不满足的直接淘汰，没有商量余地。常见规则：节点资源是否满足 Pod 的  `requests`  总和（注意是 requests 不是实际用量）、有没有  `NoSchedule`  污点而 Pod 没有对应容忍、 `nodeAffinity`  是否匹配、节点是否  `NotReady`  或已被  `cordon` 、端口是否冲突。如果所有节点都被淘汰，Pod 就卡在  `Pending` ，此时  `describe pod`  的 Events 里通常有一行  `0/8 nodes are available: 3 Insufficient memory, 2 node(s) had taint...`  —— **这一行直接把 Pending 的根因告诉你**。

**第二阶段优选（Score / Priorities）**对通过预选的节点逐个打分（0~100）选最高分。打分维度包括：资源是否均衡（倾向于选利用率低的节点）、镜像是否已存在于本地（省去拉取时间）、同一 Deployment 的 Pod 是否已分布在别的节点上（拓扑分散，提升可用性）、 `preferred`  软亲和性是否满足。多个节点同分时随机选一个。

Scheduler 决策流程（给 order-service 新 Pod 找节点，requests: 500m/1Gi）

待调度的 Pod

│

▼

┌─ 第一阶段：预选 Filter（硬性条件，一票否决）─────────────────

│   node-01  可分配 cpu 300m     ──▶ 淘汰（Insufficient cpu）

│   node-02  可分配 cpu 4核/8Gi  ──▶ 通过

│   node-03  有 NoSchedule 污点   ──▶ 淘汰（taint 不容忍）

│   node-04  可分配 cpu 2核/4Gi  ──▶ 通过

│   node-05  NotReady            ──▶ 淘汰（节点不健康）

│   node-06  已被 cordon          ──▶ 淘汰（unschedulable）

│   node-07  可分配 cpu 8核/16Gi ──▶ 通过

│   node-08  nodeAffinity 不匹配  ──▶ 淘汰

└──────────────────────────────────────────────────────────────

│  剩下候选：node-02 / node-04 / node-07

▼

┌─ 第二阶段：优选 Score（软性偏好，打分排序）──────────────────

│   node-07  利用率 12% + 镜像已缓存 + 同类 Pod 0 个  ──▶ 92  ★ 选中

│   node-04  利用率 55% + 镜像已缓存 + 同类 Pod 1 个  ──▶ 71

│   node-02  利用率 78% + 需拉镜像   + 同类 Pod 0 个  ──▶ 58

└──────────────────────────────────────────────────────────────

│  Bind：把 node-07 写进 Pod.spec.nodeName

▼

node-07 上的 kubelet watch 到这个变化，开始拉镜像、起容器

注意：Scheduler 只是"写了个字段"，真正动手的是目标节点的 kubelet。

调度是一次性决策，后续不做负载再平衡（不会因 node-07 变忙而挪走 Pod）。

### 把 Pod 放到"想要的位置"：亲和、反亲和、污点容忍

# ① nodeAffinity —— 调度到指定节点（替代老旧的 nodeSelector）

affinity:

nodeAffinity:

requiredDuringSchedulingIgnoredDuringExecution:    # 硬性：不满足就不调度

nodeSelectorTerms:

- matchExpressions:

- { key: topology.kubernetes.io/zone, operator: In, values: ["az-a", "az-b"] }

preferredDuringSchedulingIgnoredDuringExecution:   # 软性：只是加分项

- { weight: 80, preference: { matchExpressions: [ { key: node-type, operator: In, values: ["memory-optimized"] } ] } }

# ② podAntiAffinity —— 同类 Pod 必须分散（高可用实战主力）

podAntiAffinity:

requiredDuringSchedulingIgnoredDuringExecution:    # 硬性：宁愿 Pending 也不挤一起

- { topologyKey: kubernetes.io/hostname, labelSelector: { matchLabels: { app: order-service } } }

# ⚠️ 硬性反亲和的代价：副本数 > 节点数时，多出来的 Pod 永远 Pending

#    生产更常用 preferred，或改用 topologySpreadConstraints

# ③ 污点与容忍 —— 节点主动"拒绝"，Pod 声明"我能忍"

$ kubectl taint nodes gpu-node-01 dedicated=gpu-training:NoSchedule

# 三种 effect：PreferNoSchedule 尽量不调度 / NoSchedule 不调度新 Pod

#              NoExecute 连存量 Pod 一起驱逐

tolerations:

- { key: "dedicated", operator: "Equal", value: "gpu-training", effect: "NoSchedule" }

# ④ 内置污点（Node 有问题时自动打上，驱逐与调度都靠它）：

#    not-ready / unreachable / memory-pressure / disk-pressure / unschedulable

⚠️ **亲和性配错最典型的两类后果：**① **硬性 podAntiAffinity 导致永久 Pending**——4 个副本 + 只有 3 个节点 = 永远有 1 个 Pending，而且  `describe`  里只会告诉你"没有满足条件的节点"，不查 yaml 很难想到。② **用  `nodeSelector`  把 Pod 钉死在少数节点上**——某次运维在 20 个 Pod 上加了同一个  `nodeSelector` ，结果这 20 个 Pod 全挤在 2 台机器上，这两台一挂就是全站故障，等于**用配置亲手毁掉了高可用**。

### 探针三兄弟：不是三种检查，而是三个不同的时机

这是本章最重要的一节，也是生产事故最高发的地方。先纠正一个普遍误解：**三种探针不是"三种检查方式"，而是"在三个不同时机做检查，检查失败后处理方式完全不同"**。

| 探针 | 回答的问题 | 失败后果 | 什么时候必须配 |
| --- | --- | --- | --- |
| ** startupProbe ** 启动探针 | "这个容器启动完了吗？" | 超过  `failureThreshold × periodSeconds`  仍未通过 → ** 重启容器 ** 。在它通过之前， ** liveness 和 readiness 都不会执行 ** | 启动慢的应用（Java 尤其典型）。它专门用来保护"慢启动"不被 liveness 误杀 |
| ** readinessProbe ** 就绪探针 | "这个副本现在能接流量吗？" | 从 EndpointSlice 中 ** 摘掉 ** ，不再接新流量。 ** 容器不会被重启 ** ，通过后自动重新加入 | 几乎 ** 所有 ** 对外提供服务的容器。依赖（DB/Redis/MQ）没就绪时也应该返回不 Ready |
| ** livenessProbe ** 存活探针 | "这个进程还活着吗？还是已经死锁了？" | ** kubelet 直接重启容器 ** 。如果是常驻性故障（比如依赖长时间不可用），会陷入 ** 反复重启的 CrashLoop ** | 只在"确实存在无法自愈的僵死状态"时才配。 ** 能只配 readiness 就只配 readiness ** |

三种探针的时间轴（同一份内容，但作用时机与后果完全不同）

容器时间轴 ─────────────────────────────────────────────────────▶

（健康运行中）

├─ startupProbe ─────────┤├─ readinessProbe ───────────────────────┤

│  只在启动阶段跑          ││  全程持续跑（periodSeconds: 5）         │

│  periodSeconds: 5       ││  失败 3 次 → 摘出 Endpoints，不接流量   │

│  failureThreshold: 30   ││  恢复通过 → 自动重新加入 Endpoints      │

│  → 最长给 150s 启动窗口   │└───────────────────────────────────────┘

│  ⚠️ 关键：只要 startupProbe ├─ livenessProbe ──────────────────────┐

│  还没通过，liveness 和     │  全程持续跑（periodSeconds: 10）        │

│  readiness 都"不执行"。    │  失败 3 次 → kubelet 重启容器 → 重走启动 │

│  这就是它存在的全部意义 ——  │  （根因是依赖挂了 → CrashLoopBackOff）  │

│  保护慢启动不被误杀         └──────────────────────────────────────┘

└─────────────────────────┘

┌───────────── 配错的后果，直接对照 ────────────────┐

│  只有 liveness、没有 startupProbe：Java 启动 60s   │

│    而 liveness 设 5s×3=15s → 活不到启动完成就重启   │

│    → 现象：CrashLoopBackOff，Spring banner 都没打完 │

├──────────────────────────────────────────────────┤

│  liveness 检查依赖（比如查 DB 连通性）：DB 抖动 30s │

│    → 全部 liveness 失败 → 全部重启 → 重启风暴       │

│    → ★ liveness 只查自身，依赖只放 readiness       │

├──────────────────────────────────────────────────┤

│  readiness 路径写错（写成 /health）：永远 404       │

│    → 0/N Ready，Service 无 Endpoint，全量不可用     │

│    → 但 Pod 状态是 Running，非常迷惑人！            │

└──────────────────────────────────────────────────┘

# Spring Boot Actuator 的探针端点（生产推荐姿势）—— application.yml

management:

endpoint:

health:

probes: { enabled: true }    # 开启 /actuator/health/liveness 和 /readiness

endpoints:

web:

exposure: { include: health,info,prometheus }

health:

livenessstate:  { enabled: true }

readinessstate: { enabled: true }

# ⚠️ 关键：不要给 liveness 配 db/redis 这些外部依赖的 healthIndicator。

#    Spring Boot 默认的 readiness 组已处理这一点：readinessState + 所有外部

#    依赖，而 livenessState 只有自身。两个端点语义不同：

#      /actuator/health/liveness   -> 应用内部状态，不包含依赖

#      /actuator/health/readiness  -> 应用 + 外部依赖，任一不可用即不 Ready

# 反例：livenessProbe 配成 /actuator/health  ← 包含了 db 检查！

# 排查探针问题（Pod 是 Running 但 0/1，八成是 readiness）

$ kubectl -n order-prod get pod -o wide

NAME                             READY   STATUS    RESTARTS   AGE

order-service-7c9d8f6b4-2kx9m    0/1     Running   0          3m   # ← 0/1 就是探针没过

$ kubectl -n order-prod describe pod order-service-7c9d8f6b4-2kx9m | tail -20

Warning  Unhealthy  20s (x8 over 2m)  kubelet  Readiness probe failed:

HTTP probe failed with statuscode: 404   # ← 路径配错，一眼定位

### 自愈的完整链条：从探针到重建

把前面所有零件拼起来看，"自愈"其实分四种情况，处理方式完全不同，别混为一谈：

- 容器进程崩了 →  `restartPolicy: Always`  （默认）→ kubelet 在本节点原地重启容器， Pod IP 不变 。
- 容器僵死但进程还在 →  `livenessProbe`  失败 → kubelet 重启容器。 这是  `--restart=always`  做不到的事，也是探针最大的价值 。
- 容器"活着但不能服务" （依赖挂了、还在预热） →  `readinessProbe`  失败 → 从 EndpointSlice 摘掉， 不重启 ，流量分给其他健康副本。
- 整个节点宕机 → Node 控制器把节点标记  `NotReady`  → 打上  `node.kubernetes.io/unreachable`  污点 → 5 分钟后（默认  `tolerationSeconds`  ）驱逐上面的 Pod → Deployment 控制器在别的健康节点上补足副本数。 注意这 5 分钟：这是"节点故障到业务恢复"的最短时间窗口。

## 五、服务发现与网络：Service、kube-proxy、CoreDNS 与 Ingress

K8s 的网络模型有三条基本约定：① **每个 Pod 有自己的 IP，所有 Pod 之间可以直接通信**（不经过 NAT）；② **同一节点上的所有容器可以在不 NAT 的情况下互相通信**；③ **Pod 看到的自己的 IP 和别人看到的它是一致的**。这个模型由 CNI 插件（Calico / Flannel / Cilium）落地。**在这个模型之上，Service 才是一个"虚拟"的抽象**。

### Service 的四种类型

| 类型 | 谁可以访问 | 实现方式 | 典型场景 |
| --- | --- | --- | --- |
| ** ClusterIP ** （默认） | 仅集群内部 | 分配一个虚拟 IP（如 10.96.13.42），kube-proxy 在各节点写转发规则 | 微服务之间的调用。 ** 90% 的 Service 都应该是这个类型 ** |
| ** NodePort ** | 集群外部（通过任意节点的固定端口） | 在 ClusterIP 基础上，每个节点都监听一个 30000-32767 的端口并转发 | 测试环境临时暴露、无法用 LB 的场景。 ** 生产直接暴露应用较少用 ** |
| ** LoadBalancer ** | 集群外部（通过云厂商 LB） | 在 NodePort 基础上调云厂商 API 申请外部 LB 并挂到所有节点上 | 云上直接暴露单个服务。注意 ** 每个 Service 会申请一个 LB，成本和数量都要管 ** |
| ** ExternalName ** | 集群内部（指向外部域名） | 不创建任何转发规则，只返回一条 CNAME 记录 | 把外部服务（如云数据库）映射成集群内域名，方便后续迁移 |

还有一类不通过 Service 的暴露方式叫 **Headless Service**（ `clusterIP: None` ）：它不分配虚拟 IP，DNS 查询直接返回所有 Pod IP 列表。这是 **StatefulSet 的标配**——因为有状态服务需要精确知道"哪个 Pod 是谁"（比如 MySQL 主从、Kafka broker），而不是被随机负载均衡到一个不确定的实例上。

### kube-proxy：iptables 还是 ipvs

Service 的虚拟 IP 并**不存在于任何网卡上**，也没有任何进程在监听它。它能在  `ping`  不通的情况下完成 TCP 转发，全部靠 kube-proxy 在每个节点上写的**内核转发规则**。

| 模式 | 原理 | 优点 | 缺点 / 适用 |
| --- | --- | --- | --- |
| ** iptables ** （默认） | 为每个 Service 生成一串规则，靠内核 netfilter 做 DNAT 和随机负载均衡 | 成熟稳定、无需额外内核模块、所有发行版都支持 | 规则数量随 Service/Endpoint 数 ** 线性增长 ** ，且匹配是 ** 串行遍历 ** 。上千 Service 时转发延迟上升、规则更新变慢 |
| ** ipvs ** | 基于内核 IPVS（LVS 的内核实现），用哈希表组织转发规则 | 规则查找是 ** O(1) ** ，支持多种负载均衡算法（rr / lc / sh），大集群下性能明显更好 | 需要内核支持 IPVS 模块；与 iptables 混用时偶有规则同步问题。中等规模以上集群推荐 |

# 查看当前 kube-proxy 模式

$ kubectl -n kube-system get cm kube-proxy -o yaml | grep mode

mode: "ipvs"

# ipvs 模式下看某个 Service 的真实转发表

$ ipvsadm -Ln | grep -A4 10.96.13.42

TCP  10.96.13.42:8080 rr

-> 10.244.1.7:8080            Masq    1      0          0

-> 10.244.2.9:8080            Masq    1      0          0

-> 10.244.3.5:8080            Masq    1      0          0

# 注意：只有 Ready 的 Pod 才会出现在这里

# readiness 失败 -> EndpointSlice 摘除 -> kube-proxy 删规则 -> 流量不再进来

# 这就是"摘流量"的完整实现链路，也是探针能救命的底层原因

### CoreDNS：服务发现的解析规则

# Service 的完整域名格式（从右往左读）

<service-name>.<namespace>.svc.cluster.local

│            │        │      │

│            │        │      └── 集群域后缀（默认 cluster.local）

│            │        └───────── 固定标识：Service 类型

│            └────────────────── 命名空间

└─────────────────────────────── Service 名字

# 同一命名空间内可简写为 order-service；跨命名空间必须写全：

#   ✗ http://order-service:8080                         会解析到本命名空间

#   ✓ http://order-service.order-stage.svc.cluster.local:8080

# Pod 的 DNS 配置（K8s 自动注入）

$ cat /etc/resolv.conf

nameserver 10.96.0.10                      # CoreDNS 的 ClusterIP

search order-prod.svc.cluster.local svc.cluster.local cluster.local

options ndots:5 timeout:2 attempts:3       # ← ndots:5 是 DNS 超时坑的根源

# 手动验证解析

$ kubectl run -it --rm dnstest --image=busybox:1.36 --restart=Never -- sh

/ # nslookup order-service.order-prod.svc.cluster.local

⚠️ **经典坑：DNS 解析偶发 5 秒超时。**根因就在上面那行  `options ndots:5` 。当你在代码里写一个**外部域名**（比如  `api.weixin.qq.com` ，它只有 3 个点，**小于 ndots=5**），glibc 会认为"这可能是个集群内短名"，于是**先依次尝试所有 search 域**： `api.weixin.qq.com.order-prod.svc.cluster.local`  → 不存在的域名，超时 5s → 再试下一个……直到全部失败才拿原始域名去查，最终解析成功。**结果是"能通，但慢 5 秒"**。三种解法：① 代码里写**带结尾点的绝对域名** `api.weixin.qq.com.` （推荐，改动最小）；② 把  `dnsConfig.options.ndots`  调成 2；③ 上 NodeLocal DNSCache。这个坑非常隐蔽——因为服务"是好的"，只是慢了 5 秒。

### Ingress 与网关：七层流量的入口

Service 是四层（TCP/UDP）抽象，它只能做"IP + 端口 → 一组 Pod"。而真实的对外入口需要的是七层能力：**按域名路由、按路径路由、TLS 终止、灰度分流、限流、重写 URL**。这些是 Ingress 的活。

需要特别澄清一个概念：**Ingress 只是一个"路由规则的声明"，它本身不会做任何事**。真正干活的是 **Ingress Controller**（Nginx Ingress / Traefik / Envoy Gateway / APISIX 等）——它是一个跑在集群里的 Pod，watch Ingress 对象，然后把自己的配置改成对应的样子。**如果集群里没装 Ingress Controller，你写再多 Ingress 也没用，而且不会有任何报错**，这是新手最常见的"静默失败"。

从外部流量到 Pod 的完整链路（七层视角）

用户浏览器  https://api.example.com/order/123

│

▼

① DNS：api.example.com  ->  云 LB / 自建 VIP 的地址

│

▼

② 云 LB / NodePort：把流量送到某个节点的 30080 端口

│

▼

③ Ingress Controller（Nginx / Envoy 的 Pod）

· 匹配 Ingress 规则：host=api.example.com, path=/order

· TLS 终止：用 api-tls-secret 里的证书解开 HTTPS

· 七层能力：限流 / 重写 / 灰度 / 超时

│  转发到 Service 名（不是 Pod IP）

▼

④ Service order-service（ClusterIP 10.96.13.42:8080）

由 kube-proxy 生成的 iptables/ipvs 规则做四层负载均衡

│  在 EndpointSlice 里挑一个 Ready 的 Pod

▼

⑤ Pod（容器 8080 端口）

一句话：Ingress 管"怎么进来"，Service 管"进来之后给谁"，Pod 才是真正干活的。

三层各自解决一个层面的寻址问题，不要互相替代。

💡**Ingress 的下一步是 Gateway API。**Ingress 这套 API 有两个公认的短板：表达能力弱（只支持 host + path 两种匹配，超时、重试、金丝雀只能靠  `annotations`  打补丁，而  `annotations`  是**各 Controller 私有的**，换一个 Ingress Controller 就要重写）；职责边界模糊（基础设施团队和业务团队都在改同一个 Ingress 对象）。社区的答案是 **Gateway API**：把网关拆成  `GatewayClass` （厂商实现）、 `Gateway` （基础设施团队管，定义监听器与 TLS）、 `HTTPRoute` （业务团队管，定义路由）三类资源，并把超时、重试、流量切分升级成**标准字段**。新项目建议直接从 Gateway API 起步。

## 六、生产实践：资源、扩缩容、发布与避坑

前面五章讲清了"K8s 是怎么运作的"，这一章讲"怎么用它才不出事故"。这一章里的每一条，背后都对应着真实发生过的线上故障。

### requests 与 limits：K8s 里最重要的两个数字

** `requests`  是"调度依据"，也是"保底资源"。**Scheduler 做预选时，看的是节点上**所有 Pod 的 requests 之和**是否还有空间。**它不代表 Pod 只能用到这么多**，只代表"我至少需要这么多"。CPU 的 requests 还会被 cgroup 的  `cpu.shares`  用来决定竞争时的分配权重。** `limits`  是"硬上限"**：CPU 超限会被 CFS 限流（throttle，表现为**响应变慢但不会被杀**）；**内存超限会直接被内核 OOM Killer 杀掉（OOMKilled，退出码 137）**。原因是 CPU 是"可压缩资源"（少给一点只是跑得慢），内存是"不可压缩资源"（已经分配出去的内存没法瞬间收回）。

| QoS 等级 | 触发条件 | 节点资源紧张时的命运 | 适用场景 |
| --- | --- | --- | --- |
| ** Guaranteed ** （最高保障） | 每个容器都 ** 同时设置了 requests 和 limits，且两者完全相等 ** （CPU 和内存都相等） | ** 最后 ** 被驱逐，几乎不会被杀（除非超过自己的 limit） | 核心链路、数据库、有状态服务、对延迟极敏感的服务 |
| ** Burstable ** （弹性） | 设置了 requests，但 requests # ── 三种 QoS 的写法对照 ─────────────────────────────────────

# ① Guaranteed：requests == limits，一个字都不能差

resources:

requests: { cpu: "2",   memory: "2Gi" }

limits:   { cpu: "2",   memory: "2Gi" }

# ② Burstable：requests < limits（生产业务推荐）

resources:

requests: { cpu: "500m", memory: "1Gi" }    # 按日均水位设

limits:   { cpu: "2",   memory: "1536Mi" }  # 按峰值 + 安全边际设

# ③ BestEffort：什么都不写 —— 生产业务服务禁止

# ── 怎么定这两个值？看真实数据：requests = P95 用量 × 1.2

#                               limits   = P99 用量 × 1.3，再持续按监控调优

$ kubectl top pod -n order-prod --sort-by=memory

# ── 确认容器是不是被 OOMKilled（Java 应用最常见的死法）───────

$ kubectl -n order-prod get pod <pod-name> -o jsonpath='{.status.containerStatuses[0].lastState.terminated}'

{"exitCode":137,"reason":"OOMKilled",...}   # 137 = 128 + 9（SIGKILL）

# ── Java 容器内存账：堆外内存一定要留出来 ───────────────────

# limit 1536Mi + MaxRAMPercentage=75 -> 堆最大 1152Mi，剩下 ~384Mi 要装：

# Metaspace(128~256M) + 线程栈 + 直接内存(NIO/Netty) + CodeCache + GC 结构

# 结论：limit = 堆上限 + 400Mi 是安全水位，别贴着 limit 设堆

# 更稳的写法：-XX:MaxRAMPercentage=70.0 -XX:MaxMetaspaceSize=256m

#             -XX:MaxDirectMemorySize=128m -XX:+UseG1GC

⚠️ **头号事故：requests 没设，或者设得太小，导致节点雪崩。**把 requests 设成  `cpu: 100m / memory: 256Mi`  而实际用 1 核 2G，会发生一连串的事：**①** Scheduler 以为这个 Pod 很轻，一台 8 核 16G 的机器上可能塞进去 30 个；**②** 实际负载远高于 requests，节点真实内存被打爆；**③** 节点进入  `MemoryPressure` ，kubelet 按 QoS 从低到高驱逐 Pod，BestEffort 和 Burstable 被批量杀掉；**④** 这些 Pod 被调度到别的节点，把压力传导过去—— **一个节点的问题演变成整个集群的雪崩**。**requests 不是"随便填填的占位符"，它是你对 Scheduler 做出的承诺，填小了等于对集群撒谎。**

### HPA：让副本数跟着负载走

Deployment 里的  `replicas`  是静态的。真正的弹性要交给 **HPA（Horizontal Pod Autoscaler）**——它本身也是一个控制器，周期性地（默认 15s）读取指标，按公式算出目标副本数并改 Deployment 的  `replicas` 。

# order-hpa.yaml —— autoscaling/v2（v1 已废弃，别再用）

apiVersion: autoscaling/v2

kind: HorizontalPodAutoscaler

metadata: { name: order-service-hpa, namespace: order-prod }

spec:

scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: order-service }

minReplicas: 4                    # 下限：至少要能扛住单节点故障

maxReplicas: 30                   # 上限：防止故障时无限扩容打爆下游 DB

behavior:                         # ★ 扩容要快、缩容要慢，否则会"抖动"

scaleUp:

stabilizationWindowSeconds: 0

policies:

- { type: Percent, value: 100, periodSeconds: 15 }   # 每 15s 最多翻倍

- { type: Pods,    value: 4,   periodSeconds: 15 }   # 或每 15s 最多加 4 个

selectPolicy: Max                    # 取两种策略里更激进的那个

scaleDown:

stabilizationWindowSeconds: 300      # 缩容前观察 5 分钟，避免误缩

policies:

- { type: Percent, value: 10, periodSeconds: 60 }

metrics:

- { type: Resource, resource: { name: cpu,    target: { type: Utilization, averageUtilization: 70 } } }

- { type: Resource, resource: { name: memory, target: { type: Utilization, averageUtilization: 80 } } }

# ── v1 只有 CPU，v2 支持内存与自定义指标。只看 CPU 往往不够：IO 密集型

#    服务 CPU 不高但延迟已经炸了。更贴近业务的方案是用 Prometheus Adapter

#    暴露 QPS / 队列积压数，再按"每 Pod QPS"扩容

# ── HPA 生效的前提：metrics-server 必须装 ────────────────────

$ kubectl top pod -n order-prod        # 这条命令不通 -> HPA 一定不工作

$ kubectl -n order-prod describe hpa order-service-hpa

ScalingActive False  FailedGetResourceMetric: missing request for cpu

# → 根因：容器没设 requests.cpu，而 HPA 的利用率是相对 requests 算的

💡**HPA 的三个反直觉点：**① **HPA 依赖 requests。**CPU 利用率 = 实际用量 / requests。 `requests`  没设就报  `missing request for cpu`  直接不工作； `requests`  设得离谱（设成 100m 而实际用 1 核），则利用率一上来就 1000%，HPA 会疯狂扩容—— **HPA 的失效往往不是 HPA 的问题，而是 requests 的问题**。**② 扩容有延迟，不能当"流量洪峰"的防线。**从"指标超阈值"到"新 Pod 加入 Endpoints"，Java 应用通常需要 1~3 分钟。**秒杀场景的瞬时洪峰，HPA 一定来不及**，要靠提前扩容 + 前端限流兜底。**③ 缩容必须保守。**扩容快是安全的，缩容快是危险的——刚缩完流量又涨回来就会抖动。 `scaleDown.stabilizationWindowSeconds: 300`  是必须的。

### 滚动更新：maxSurge 与 maxUnavailable

Deployment 默认就是  `RollingUpdate` ，但默认参数（ `maxSurge: 25%` 、 `maxUnavailable: 25%` ）对核心服务往往**不够安全**——它允许最多 25% 的实例同时不可用。

| 参数 | 含义 | 取值影响 | 推荐 |
| --- | --- | --- | --- |
|  `maxSurge`  | 更新过程中，允许 ** 超出 ** 期望副本数的 Pod 上限（数字或百分比） | 值越大发布越快，但瞬时资源占用越高（可能触发节点资源不足） | 1 或 25%。核心服务用  `1`  ，追求平稳 |
|  `maxUnavailable`  | 更新过程中，允许 ** 不可用 ** 的 Pod 上限 | 值越大发布越快，但发布期间的服务容量越小 | ** 核心服务必须为  `0` ** ：一个都不许不可用 |

# replicas: 4, maxSurge: 1, maxUnavailable: 0 的逐轮演算

# 总 Pod 数最多 = 4 + 1 = 5；可用数始终 >= 4（零中断）

轮次   旧版本可用   新版本可用   动作

──────────────────────────────────────────────────────────────

初始      4            0        起始状态

第1轮     4            1        新建 1 个 v2 并等它就绪（总数 5，可用 5）

第2轮     3            2        v2 就绪后才允许删 1 个 v1（可用 4）

第3轮     2            3        v2 就绪后再删 1 个 v1（可用 4）

第4轮     1            4        继续（可用 4）

第5轮     0            4        删掉最后一个 v1，发布完成

# ⚠️ 注意第 3~5 轮：删旧 Pod 的前提是"新 Pod 已经 Ready"

#    → readinessProbe 配错（永远不 Ready），发布就会永久卡住

#    → 现象：新旧版本各占一半，扩容到 5 个然后一动不动

#    → 这叫 ProgressDeadlineExceeded，到点只"标记失败"不会自动回滚

$ kubectl -n order-prod rollout status deploy/order-service --timeout=300s

$ kubectl -n order-prod get pod -l app=order-service -w

$ kubectl -n order-prod rollout undo deploy/order-service    # 出问题第一时间回滚

# 另外两个参数：minReadySeconds: 15 兜住"就绪了但马上崩"的假健康；

#   terminationGracePeriodSeconds: 45 配合 preStop 解决流量竞态

### PDB 与节点维护：别让一次运维把服务搞挂

 `replicas: 4`  意味着**只能承受 1 个实例挂掉**。但如果你同时  `cordon + drain`  两台节点，而恰好上面的 Pod 分布不均，可能一次性干掉 3 个实例—— **服务直接全挂，而且这不是 K8s 的错，是你没有声明"最低可用数"**。这就是 PDB（PodDisruptionBudget）的职责。

# order-pdb.yaml —— 声明"自愿中断时最少留几个"

apiVersion: policy/v1

kind: PodDisruptionBudget

metadata: { name: order-service-pdb, namespace: order-prod }

spec:

minAvailable: 3              # 4 个副本中至少保持 3 个可用（或写 maxUnavailable: 1）

selector: { matchLabels: { app: order-service } }

# ⚠️ PDB 只管"自愿中断"：drain、节点升级、集群缩容

#    管不了"非自愿中断"：节点宕机、内核 panic、OOM

# ── 节点维护的标准流程 ──────────────────────────────────────

$ kubectl cordon node-03                    # ① 标记不可调度（新 Pod 不再上来）

$ kubectl drain node-03 --ignore-daemonsets --delete-emptydir-data \

--grace-period=60 --timeout=300s        # ② 驱逐存量 Pod

#   drain 会遵守 PDB：驱逐会让可用数低于 minAvailable 时会等待重试，

#   所以 PDB 配好之后 drain 反而会"变慢" —— 慢比挂好

$ kubectl -n order-prod get pdb            # ALLOWED DISRUPTIONS 为 0 就不允许再驱逐

$ kubectl uncordon node-03                 # ③ 恢复调度（不会自动把 Pod 迁回来）

### 常见生产事故对照表

| 现象 | 根因 | 定位方式 | 修复 |
| --- | --- | --- | --- |
| 某个 Pod 一直 ** Pending ** | 资源不足 / 有污点不容忍 / 硬性亲和性不满足 / 节点被 cordon |  `describe pod`  看最后一行 Events，例如  `0/8 nodes are available: 3 Insufficient memory`  | 按 Events 提示对症处理：加节点、调 requests、加 toleration、放宽亲和性 |
| Pod 状态 ** Running 但 0/1 ** ，Service 无 Endpoint， ** 全量不可用 ** | ** readiness 探针路径配错 ** （实际是  `/actuator/health/readiness`  ，写成了  `/health`  ），永远返回 404 |  `describe pod`  的 Events 里有  `Readiness probe failed: statuscode: 404`  | 改对探针路径； ** 发布前本地  `curl`  验证过路径再上线 ** |
| ** CrashLoopBackOff ** ，日志里连 Spring banner 都没打完 | 只有  `livenessProbe`  没有  `startupProbe`  ，Java 启动 60s 但 liveness 15s 就判死 → 无限重启 |  `get pod`  看 RESTARTS 持续增长；  `logs --previous`  看崩溃前输出 | 加  `startupProbe`  （  `failureThreshold × periodSeconds`  覆盖最长启动时间），或调大 liveness 的  `initialDelaySeconds`  |
| Java 容器 ** 反复 OOMKilled ** （退出码 137），日志里 ** 没有任何 OOM 异常 ** | ① JVM 没感知容器内存限制（老 JDK）按宿主机内存算堆；② 堆外内存（Metaspace / 直接内存 / 线程栈）超限；③ limit 贴着堆上限设，没留余量 |  `get pod -o jsonpath='{.status.containerStatuses[0].lastState.terminated.reason}'`  →  `OOMKilled`  | JDK 10+ 用  `-XX:MaxRAMPercentage=70`  ；显式设  `MaxMetaspaceSize`  、  `MaxDirectMemorySize`  ； ** limit = 堆上限 + 400Mi ** |
| 节点内存被打满，多个 ** 不相干的 Pod 被批量驱逐 ** | ** requests 没设或设得过小 ** ，Scheduler 过度装箱，实际用量远超声明值 → 节点 MemoryPressure |  `describe node`  看 Allocated resources 与真实用量对比；  `top pod`  排序 | 按 P95 用量重设 requests；给业务服务加 limit；把 BestEffort 一律改成 Burstable |
| 改了 ** ConfigMap ** ，服务却还是老配置 | 配置 ** 以环境变量注入 ** ——环境变量只在容器启动时读一次，改了不重启永远不生效 | 对比 ConfigMap 内容与容器内  `env`  ；确认挂载方式 | 环境变量方案 → 改完执行  `rollout restart`  ；文件挂载方案 → 等 kubelet 同步（约 1 分钟）或应用自行 reload |
| ** DNS 解析偶发 5 秒延迟 ** ，服务"能通但很慢" |  `resolv.conf`  里  `ndots:5`  ，外部域名（点数 最后把视角拉到最高。K8s 之所以被称为"云原生的操作系统"，是因为它**定义了一套标准的扩展接口**——CNI（网络）、CSI（存储）、CRI（运行时）、Scheduler Framework、CRD + Operator 模式。所有云原生工具都可以挂到这套接口上，于是 K8s 从一个"容器编排软件"变成了**一整个生态的底座**。

| 生态分层 | 解决的问题 | 代表项目 | 与 K8s 的关系 |
| --- | --- | --- | --- |
| ** 编排调度层 ** | 部署、扩缩容、自愈、发布 | Kubernetes 本身 | 底座。 ** 本课讲的全部内容 ** |
| ** 网络与存储层 ** | Pod 网络、网络策略、mTLS、持久卷供给 | Calico / Cilium / cert-manager / 云厂商 CSI | 通过 ** CNI / CSI ** 接口接入，是集群的刚需基础设施 |
| ** 服务网格层 ** | 流量治理、灰度、熔断、可观测性下沉到基础设施 | Istio / Linkerd / Cilium Service Mesh | 架在 K8s 之上。 ** 注意：不是所有系统都需要 ** ——服务数 💡**云原生的正确姿势不是"把所有工具都装上"。**CNCF 全景图上有上千个项目，但一个健康的落地路径通常是分阶段的：**第一阶段**只上 K8s 本体 + CNI + CoreDNS + metrics-server + Prometheus/Grafana，先把部署、自愈、发布这三件事做扎实；**第二阶段**再加 GitOps（Argo CD）和日志/链路（Loki + OTel），解决"变更可追溯"和"故障可定位"；**第三阶段**才按需考虑服务网格、Operator、Serverless。**跳过前两阶段直接上服务网格，是云原生落地的头号翻车方式**——你会得到一个非常先进、但没人能说清它为什么坏了的系统。

## 本课小结

| 知识点 | 核心要义 |
| --- | --- |
| ** K8s 要解决的四个问题 ** | 多机部署（Scheduler 两阶段）、按需扩缩容（声明式 replicas + HPA）、故障自愈（调谐循环 + 探针）、滚动发布与回滚（Deployment 策略 + rollout undo）。Docker 管交付物，K8s 管期望状态 |
| ** 控制平面四组件 ** | apiserver 是唯一入口且是唯一和 etcd 说话的人；etcd 是唯一数据源（必须备份）；scheduler 只做决定不干活；controller-manager 是 30+ 控制器的集合体 |
| ** Node 三件套 ** | kubelet 管 Pod 生命周期并发起探针（探针是它在跑）；kube-proxy 维护 Service 转发规则；containerd 经 CRI 真正拉镜像起容器 |
| ** 声明式 vs 命令式 ** | 命令式说"做什么动作"，不幂等不持久；声明式说"要什么状态"，幂等且被 etcd 持久化。  `kubectl get`  随便用，  `kubectl edit`  生产禁用 |
| ** 调谐循环 ** | 观察现状 → 对比期望 → 发起变更 → 再观察。 ** level-triggered（状态驱动）而非 edge-triggered（事件驱动） ** ，所以丢事件不会失准。这也是"异步 + 最终一致"的来源 |
| ** Pod 是调度单位 ** | Pod = 共享 Network/IPC/UTS 命名空间的容器组，靠 pause 容器持有命名空间。同 Pod 内端口不能冲突；Pod 不可修复只能重建； ** 禁止创建裸 Pod ** |
| ** 对象的三层委托 ** | Deployment（我要什么）→ ReplicaSet（某一版本的副本集合）→ Pod。多出的 RS 层正是滚动更新和秒级回滚（  `rollout undo`  ）能成立的原因 |
| ** Service 与 Ingress ** | Service 解决四层的稳定入口（靠 label selector 收拢 Pod 进 EndpointSlice）；Ingress 解决七层的域名/路径/TLS。 ** Ingress 只是规则，干活的是 Ingress Controller ** |
| ** ConfigMap / Secret ** | 配置与镜像分离。环境变量注入 → 改完必须重启；文件挂载 → kubelet 周期同步。Secret 只是 base64 编码不是加密，生产要开 etcd 静态加密 |
| ** Scheduler 两阶段 ** | 预选（硬性一票否决：资源/污点/亲和性/节点健康）→ 优选（打分：均衡度/镜像缓存/拓扑分散）→ Bind。  `describe pod`  的 Events 会直接告诉你哪个条件被卡 |
| ** 亲和 / 反亲和 / 污点 ** | 硬性 podAntiAffinity 会让"副本数 > 节点数"的 Pod 永久 Pending；  `nodeSelector`  用错会把 20 个 Pod 钉死在 2 台机器上；污点三种 effect 语义不同 |
| ** 探针三兄弟 ** | startup 只负责"启动完了吗"（通过前另两个都不跑，专门保护慢启动）；readiness 不通过→摘流量不重启；liveness 不通过→重启容器。 ** liveness 只查自身，依赖只放 readiness ** |
| ** 自愈的四种情况 ** | 进程崩 → 原地重启（IP 不变）；僵死 → liveness 重启；不能服务 → readiness 摘流量；节点宕机 → 5 分钟后驱逐并在别处补齐 |
| ** Service 四种类型 ** | ClusterIP（集群内，90% 场景）、NodePort（节点端口）、LoadBalancer（云 LB）、ExternalName（CNAME）。Headless（  `clusterIP: None`  ）是 StatefulSet 的标配 |
| ** kube-proxy 与 CoreDNS ** | iptables 规则线性增长且串行匹配，ipvs 用哈希表 O(1) 查找，中等规模以上推荐；DNS 格式为  `<service>.<namespace>.svc.cluster.local`  ，  `ndots:5`  是外部域名"能通但慢 5 秒"的根源 |
| ** requests 与 QoS ** | requests 是调度依据和保底（不是上限），limits 是硬上限。CPU 超限只是限流， ** 内存超限直接 OOMKilled(137) ** 。Guaranteed / Burstable（业务推荐）/ BestEffort（生产禁用） |
| ** HPA 三个反直觉点 ** | ① 依赖 requests，没设就报  `missing request for cpu`  ；② 扩容链路 1~3 分钟，挡不住瞬时洪峰；③ 缩容必须靠  `stabilizationWindowSeconds`  保守，否则抖动 |
| ** 滚动更新与 PDB ** |  `maxSurge`  控制超出上限、  `maxUnavailable`  控制不可用上限（核心服务必须 0），配合  `minReadySeconds`  兜假健康；PDB 声明自愿中断的最低可用数，drain 会遵守它（变慢是正确行为） |
| ** 五个必记事故根因 ** | requests 没设导致节点雪崩；readiness 路径配错导致全量不可用；只有 liveness 没 startup 导致 CrashLoop；Java 堆外内存没留导致 OOMKilled；etcd 没备份导致不可恢复 |
| ** 云原生生态分层 ** | K8s 靠 CNI/CSI/CRI/CRD 一套标准接口成为生态底座。落地路径应是：编排自愈发布 → GitOps 与可观测 → 服务网格 / Operator / Serverless， ** 别跳过前两阶段直接上 Mesh ** |

## 下期预告

**第二十三课：DDD领域驱动设计实战**
到这里，"怎么把服务跑起来"这件事我们已经彻底讲完了：镜像做小了、集群编排好了、弹性也有了。
但下一个问题更致命—— **服务到底该怎么切、边界画在哪里？**
为什么大多数微服务拆分最后都退化成了"分布式单体"？聚合根、限界上下文、防腐层这些概念
到底怎么落到代码里？下周三，我们从一次真实的"订单-库存-支付"拆分讲起。

**📖 获取本课资料：**后台回复「**K8s云原生**」，获取以下 4 项资料：
1. 生产级 YAML 模板合集（Deployment / Service / Ingress / HPA / PDB / ServiceAccount 六件套，含逐行注释与安全检查项）
2. K8s 架构与调度原理图解（Master/Node 组件时序图 + 预选优选决策流程图 + 从 yaml 到流量进来的完整链路图，可直接用于分享）
3. 探针配置对照表与排障手册（三种探针参数速查 + Spring Boot Actuator 正确配法 + Running 但 0/1、CrashLoopBackOff 等 12 类故障定位流程）
4. 集群上线检查清单（32 项可勾选清单，覆盖资源/QoS、探针、安全上下文、网络、存储、etcd 备份与恢复演练、可观测性）

💜 架构师之路 · 技术交流群

你是不是也遇到过 Pod 起不来，第一反应就是  `kubectl delete pod`  删掉重来，但从来不知道它为什么起不来？
是不是 yaml 都是"从别的项目复制过来改改"，requests 填多少全凭感觉，探针路径也是照着抄的？
或者已经踩过 readiness 配错导致全量不可用、requests 没设导致节点雪崩这些坑，却找不到人复盘……
欢迎加入「从CRUD到架构师」架构师交流群，和 2000+ 开发者一起，把 K8s 从"会用"练到"敢做架构决策"。

**👉 点击下方菜单「联系我」→ 扫码添加 → 备注「进群」**

### 💜 架构师之路 · 每周三更新

关注「从CRUD到架构师」，从会用到底层原理
下周预告：第 23 课 · DDD领域驱动设计实战

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247484288&idx=1&sn=d3cbc59d1efd08fc44af81dd8a8e33d7&chksm=f39a7ad7c4edf3c126477b28d2d79c7012d9e4547f3324f27f847ca9645e70a95711e476d4be
