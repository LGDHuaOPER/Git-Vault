---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247483860&idx=1&sn=c905cc1f7c771218ec7223cb51b0162f&chksm=f5adfbc543ff240a38058a5a597c48e6625e8cf684c67fc26f698fda4142419ce55d50e3b2e6"
title: "大模型基础设施 ：Ring AllReduce 为什么是带宽最优？30 行代码讲透"
account: "AI学习与进阶"
published_at: "2026-09-08 10:30:07"
saved_at: "2026-12-30 12:44:35"
sync_id: "art_a6e2c1ffcb3746cdb09782abd30f5a99"
parse_status: "ok"
---

# 大模型基础设施 ：Ring AllReduce 为什么是带宽最优？30 行代码讲透

![](https://mmbiz.qpic.cn/sz_mmbiz_png/g021thcAZRJAI9Kia1cfmiadLxLia5Py38QxCy4Btf2ygoibRWpoG6D4PU7OiaSh2rKr0jqRRaUpqanXiaB650oKvMNh4tJfq2TzOKxoOv30NSRJY/640?wx_fmt=png&from=appmsg)

## 引言：路修好了，还得会调度

上一篇聊 RDMA 时留了句话：没有高速互联，再强的算力也只是孤岛。这篇补上后半句——没有好的调度，再宽的路也会堵车。

用 PyTorch 做数据并行训练时，每次反向传播结束都会触发一次梯度同步。社区公开实测中，这次同步在大规模集群上动辄吃掉两三成的训练时间。负责这次同步的，就是 NCCL（NVIDIA 集合通信库）和它的昇腾同行 HCCL，而它们最核心的算法，是 2017 年从 HPC 领域"移植"进深度学习的 Ring AllReduce。

这篇按四步拆：AllReduce 到底在解决什么 → Ring AllReduce 的流水线与公式（配 30 行可运行代码）→ NCCL/HCCL 在背后做了哪些决策 → 实战中 AllReduce 跑不满带宽怎么排查。

## 一、为什么需要 AllReduce：全员对答案

数据并行是最常用的训练方式：N 张卡各持一份完整模型，各自吃不同的数据算梯度。反向传播结束时，每张卡手里只有一个"本地梯度" g0、g1……gN-1，而参数更新要求所有人都用同一个平均值。

把 N 份梯度求和再广播回每张卡——这类"一组设备共同完成一个归约"的操作，叫集合通信（Collective Communication），AllReduce 是其中最常用的一种。

朴素做法是每张卡把自己的梯度发给其他所有卡：N 张卡就是 N×(N-1) 条点对点传输，链路数随卡数平方增长，万卡集群下网络瞬间被打爆。AllReduce 的全部意义，就是用精心设计的传递路线，把通信量压到接近线性。

## 二、Ring AllReduce：把大搬家拆成流水线

2017 年，百度把 HPC 界用熟了的 Ring AllReduce 引入深度学习训练，这就是后来 Horovod 和 NCCL 默认路线的源头。思路一句话：让 N 张卡手拉手围成一个环，梯度先切成 N 块，让数据块沿着环流动。

![](https://mmbiz.qpic.cn/mmbiz_png/g021thcAZRJdS9xeq4d4ZklOkqXCZ7xPNbDp68IquDVn9WFQpjVw1pV3EcQKz7mGOzHyjWS5CJy8VUK1F4xWTHpNgFg8PTprYDS6egibz80U/640?wx_fmt=png&from=appmsg)

▲ 图 2：以 4 卡为例，一次 AllReduce 被拆成 Scatter-Reduce 和 AllGather 两个阶段、共 6 步

整个过程分两个阶段，每阶段走 N-1 步：

- Scatter-Reduce（归约） ：每步每张卡把手里的一块发给右邻，收到左邻的块就累加进本地。N-1 步后，每张卡各持有一块"全员求和完成"的数据；
- AllGather（收集） ：再走 N-1 步，把各自归约好的块沿着环传一圈，最终每张卡集齐所有块的完整结果。

它被称为带宽最优，是因为每张卡的总收发量有固定上限：

![](https://mmbiz.qpic.cn/mmbiz_png/g021thcAZRLicicjTnrPW33yEmBT2MJPf5fz8ICOWwTz5X8RMHswGP1cziagKYaJVaMEjFB7bN1tKj80WibD1OjHno6CzVyOj8r9RH6Cpiaq6m4Y/640?wx_fmt=png&from=appmsg)

其中 S 是梯度大小，α 是每步固定时延，β 是链路带宽。关键在第二项：每卡只需收发约 2S 的数据，与卡数 N 几乎无关——1 万张卡和 8 张卡，单卡通信量一样。而步与时延项 α 成线性增长，这正是它的软肋：小消息场景下不如按 log(N) 跳数完成的 Tree 算法。

下面用 30 行代码完整模拟这个环（Python 3.8+，仅需 numpy），可以直接跑：

```python
import numpy as np

def ring_allreduce(grads, n):
    ”””教学模拟：N 卡 Ring AllReduce（求和）。
    grads: list[np.array]，第 r 张卡的完整梯度（长度任意）。
    ”””
    chunks = [g.reshape(n, -1).copy() for g in grads]

# 切成 N 块
    sent = 0
    for step in range(n - 1):

# 阶段一：Scatter-Reduce
        for r in range(n):
            peer, k = (r + 1) % n, (r - step) % n
            chunks[peer][k] += chunks[r][k]

# 只与右邻交换 1 块
            if r == 0:

# 各卡对称，只统计 0 号卡
                sent += chunks[r][k].size
    for step in range(n - 1):

# 阶段二：AllGather
        for r in range(n):
            peer, k = (r + 1) % n, (r + 1 - step) % n
            chunks[peer][k] = chunks[r][k]
            if r == 0:
                sent += chunks[r][k].size
    return [c.reshape(-1) for c in chunks], sent

n = 4
grads = [np.arange(8, dtype=float) + r * 10 for r in range(n)]
result, sent = ring_allreduce(grads, n)
assert all((result[0] == row).all() for row in result)

# 所有卡结果完全一致
print(f”每卡收发 {sent} 元素 / 梯度 {grads[0].size} = {sent / grads[0].size:.2f} 倍”)
# 输出：每卡收发 12 元素 / 梯度 8 = 1.50 倍，正好等于 2(N-1)/N
```

跑一下就能验证：4 张卡、梯度 8 个元素，每卡只收发 12 个元素，比值 1.5 正是 2(N-1)/N。环上的每一步，所有卡都在同时收发，链路没有一刻空转——这就是"流水线"的含义。

## 三、NCCL / HCCL：自动挡的调度中心

读到这里你可能会问：既然算法这么优雅，为什么训练代码里从没写过环、块、邻居？因为这些都发生在 NCCL/HCCL 内部。

NCCL（NVIDIA Collective Communications Library）是 NVIDIA 的集合通信库，PyTorch 里 torch.distributed 的 nccl 后端就是它；HCCL（Huawei Collective Communication Library）是它在昇腾生态的对应物，随 CANN 发布，torch_npu 的 hccl 后端接口语义与 NCCL 基本对齐。两者都实现了 AllReduce、AllGather、Broadcast、ReduceScatter 这套标准原语。

![](https://mmbiz.qpic.cn/mmbiz_jpg/g021thcAZRK7ibicxW6fcKRzn1hf8dNDECLrx1Itkic9qEYn5bDplAbIc6Zm8oM2KyXONx6jMLPkbzuHicEDYgL0VXmKYlzR8hBmjmBZG3ZgwTs/640?wx_fmt=jpeg)

▲ 图 3：从 all_reduce 调用到数据上"高铁"，中间有三步自动决策

一次调用背后，库做了三层决策：

| 算法 | 跳数 | 带宽 | 适用场景 |
| --- | --- | --- | --- |
| Ring | 2(N-1) 步 | 最优（约 2S） | 大消息（MB 级以上），梯度同步主力 |
| Tree | O(log N) 跳 | 一般 | 小消息（KB 级），时延敏感 |
| NVLS（CollNet） | 在 NVSwitch 内聚合 | 更优 | Hopper+ NVSwitch 集群，聚合不占 GPU 链路带宽 |

- 选算法 ：按消息大小和拓扑在 Ring、Tree、NVLS 之间自动切换——小消息走 Tree 省时延，大梯度走 Ring 吃带宽；
- 选通道 ：同机优先 NVLink，其次 PCIe P2P（GPUDirect 直传显存）；跨机走 InfiniBand GDR 或 RoCE——也就是上一篇的主角 RDMA，网卡直写对端 GPU 显存，中间 CPU 与内核全程旁观。

> NCCL 的环不是随便排的：它会优先把 NVLink 直连的卡、同一 PCIe 根复合体下的卡排成相邻节点，跨机链路留给环上"性价比最高"的那一跳。
> 解读：这也是为什么两台"配置完全相同"的服务器，AllReduce 性能可能差一倍——环的顺序由拓扑探测决定，而拓扑是否符合预期（网卡与 GPU 是否亲和），取决于机器的物理布线。

## 四、实战：AllReduce 跑不满带宽怎么排查

衡量 AllReduce 性能有个容易踩坑的地方：nccl-tests 会给两个带宽，口径不同：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/g021thcAZRKb9jfykyfFicO9TFHTOpUWoZEwfcttNwxjFSeptIxZDLYIqXZdNPZ27hawdC20FISY4fVC5DzgIkMIjD7DsdfcgabiaSMphjYNw/640?wx_fmt=png&from=appmsg)

▲ 公式 2：busbw 的计算——应用吞吐乘上 Ring 的链路系数

algbw = S/T 是应用视角的吞吐；busbw 把 Ring 的系数乘回去，才是链路上真实的带宽压力。看链路是否跑满，永远看 busbw。单机 8 卡实测一把：

```bash
# 编译 nccl-tests 后，单机 8 卡：消息从 8MB 到 512MB 翻倍扫
./build/all_reduce_perf -b 8M -e 512M -f 2 -g 8
# 输出关键两列：algbw（应用吞吐）与 busbw（链路压力，8 卡时 = algbw × 1.75）
# busbw 接近 NVLink 峰值（如 H100 约 450 GB/s 量级）才算健康
```

busbw 明显偏低时，按这个顺序排查：

- 先看走没走对路 ：  `export NCCL_DEBUG=INFO`  ，日志里跨节点应看到  `NET/IB`  或  `NET/Socket`  之外的网络插件标记；如果退化成了纯 Socket，说明 RDMA 没生效，直接掉回上一篇说的 TCP"老路"；
- 看拓扑亲和性 ：  `nvidia-smi topo -m`  确认网卡与 GPU 是否在同一 PCIe 根复合体，跨 NUMA 的布线会把 PCIe 一跳变成瓶颈；
- 检查无损网络 ：跨节点场景下交换机的 PFC、ECN 没配好，丢包重传会让吞吐出现锯齿——正是上一篇说的"无损是调出来的"；
- 别手动指定算法 ：  `NCCL_ALGO`  留空让库自动选，强行锁 Ring 处理小消息反而更慢。

## 结尾：一万张卡变一张卡

回头看这条完整的链路：框架调用一次 all_reduce，NCCL 探测拓扑、选好算法和通道，Ring AllReduce 把梯度切块送进流水线，NVLink 与 RDMA 负责最后一棒——每一层都在为"把带宽用到极致"服务。

> Ring AllReduce 是路线规划，NCCL/HCCL 是调度中心，NVLink 和 RDMA 是路。三者合力，一万张卡才能变成一张卡。

## 要点回顾

- AllReduce 解决什么 ：数据并行下 N 份梯度求平均，朴素做法 O(N²) 通信量不可行；
- Ring AllReduce 的核心 ：切块沿环绕圈，每卡收发 2(N-1)/N × S ≈ 2S，与卡数无关，带宽最优但时延随 N 线性涨；
- NCCL/HCCL 的角色 ：自动探测拓扑、按消息大小选 Ring/Tree/NVLS、按亲和性选 NVLink/PCIe/RDMA 通道；
- 排查口径 ：看 busbw 而非 algbw，  `NCCL_DEBUG=INFO`  确认 RDMA 生效，无损网络（PFC/ECN）是跨节点性能的前提。

第一步行动建议：在多卡机器上编译 nccl-tests，跑一次 all_reduce_perf -b 8M -e 512M -f 2 -g 8，对照 nvidia-smi topo -m 的输出看看 busbw 离链路峰值还有多远——十分钟即可摸清自己机器的"调度水平"。

觉得有用的话，点个"在看"或转发给正在调训练性能的朋友。这个系列持续拆解大模型基础设施——从显卡、推理加速到集群网络。下一篇回到硬件侧，聊聊 CXL 内存池化的落地现状，敬请期待。

## 参考来源

- Andrew Gibiansky：《Bringing HPC Techniques to Deep Learning》（2017，Ring AllReduce 进入深度学习的源头）
- Sergeev & Del Balso：《Horovod: fast and easy distributed deep learning in TensorFlow》（arXiv:1802.05799）
- Chan et al.：《Collective Communication: Theory, Practice, and Experience》（2007，Ring/Tree 通信复杂度经典分析）
- NVIDIA NCCL 官方文档：算法选择（Ring/Tree/CollNet/NVLS）、  `NCCL_DEBUG`  等环境变量说明
- NVIDIA nccl-tests 仓库：  `all_reduce_perf`  用法与 algbw / busbw 统计口径
- 华为 CANN 官方文档：HCCL 概述与 torch_npu 后端说明
- 文中通信占比为社区公开实测口径，随集群规模与网络配置差异较大

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247483860&idx=1&sn=c905cc1f7c771218ec7223cb51b0162f&chksm=f5adfbc543ff240a38058a5a597c48e6625e8cf684c67fc26f698fda4142419ce55d50e3b2e6
