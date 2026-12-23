---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247483672&idx=1&sn=426e0580e787debc0305ada120d36bf8&chksm=f56382be537bee706855d8c457d50f73382610d7133d59ba913f40529bbef5eb9bac0bc2330a"
title: "大模型部署-deepseek-v4-flash-0731-w8a8"
account: "AI学习与进阶"
published_at: "2026-08-11 22:28:26"
saved_at: "2026-12-18 09:20:57"
sync_id: "art_6d7fb9fd4da2496290d229a81d21d624"
parse_status: "ok"
---

# 大模型部署-deepseek-v4-flash-0731-w8a8

- 模型：https://www.modelscope.cn/models/Eco-Tech/DeepSeek-V4-Flash-0731-w8a8
- 机器配置：910B3 8卡*64g

- vllm部署文档 https://docs.vllm.ai/projects/ascend/zh-cn/latest/tutorials/models/DeepSeek-V4-Flash.html

```swift
# 基于docker镜像构建
export IMAGE=quay.io/ascend/vllm-ascend:DeepSeekV4-flash-0731

docker run --rm \
    --name ds-v4-vllm-ascend \
    --shm-size=512g \
    --net=host \
    --privileged=true \
    --device /dev/davinci0 \
    --device /dev/davinci1 \
    --device /dev/davinci2 \
    --device /dev/davinci3 \
    --device /dev/davinci4 \
    --device /dev/davinci5 \
    --device /dev/davinci6 \
    --device /dev/davinci7 \
    --device /dev/davinci_manager \
    --device /dev/devmm_svm \
    --device /dev/hisi_hdc \
    -v /usr/local/dcmi:/usr/local/dcmi \
    -v /usr/local/Ascend/driver/tools/hccn_tool:/usr/local/Ascend/driver/tools/hccn_tool \
    -v /usr/local/bin/npu-smi:/usr/local/bin/npu-smi \
    -v /usr/local/Ascend/driver/lib64/:/usr/local/Ascend/driver/lib64/ \
    -v /usr/local/Ascend/driver/version.info:/usr/local/Ascend/driver/version.info \
    -v /etc/ascend_install.info:/etc/ascend_install.info \
    -v /etc/hccn.conf:/etc/hccn.conf \
    -v /mnt/sfs_turbo/.cache:/root/.cache \
    -v /data/models:/data/models \
    -itd $IMAGE /bin/bash
```

```swift
# 单节点在线推理-PD在相同的节点

export OMP_PROC_BIND=false
export OMP_NUM_THREADS=10
export PYTORCH_NPU_ALLOC_CONF=expandable_segments:True
export HCCL_BUFFSIZE=1024
export TASK_QUEUE_ENABLE=1
export HCCL_OP_EXPANSION_MODE="AIV"
vllm serve /data/models/Eco-Tech/DeepSeek-V4-Flash-0731-w8a8 \
    --host 0.0.0.0 \
    --port 8000 \
    --served-model-name deepseek-v4-flash \
    --api-key deepseek-v4-flash@2026 \
    --max-model-len 133120 \
    --max-num-batched-tokens 8192 \
    --gpu-memory-utilization 0.9 \
    --max-num-seqs 32 \
    --data-parallel-size 1 \
    --tensor-parallel-size 8 \
    --enable-expert-parallel \
    --tokenizer-mode deepseek_v4 \
    --tool-call-parser deepseek_v4 \
    --enable-auto-tool-choice \
    --reasoning-parser deepseek_v4 \
    --no-enable-prefix-caching \
    --model-loader-extra-config='{"enable_multithread_load": true, "num_threads": 128}' \
    --quantization ascend \
    --block-size 128 \
    --compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY"}' \
    --additional-config '
    {"ascend_compilation_config":{
        "enable_npugraph_ex":true,
        "enable_static_kernel":false
        },
    "enable_cpu_binding": true,
    "enable_dsa_cp": true,
    "enable_flashcomm1": true,
    "multistream_overlap_shared_expert": true}'
```

```cpp
# 测试
curl http://127.0.0.1:8000/v1/chat/completions \
    -H "Authorization: Bearer deepseek-v4-flash@2026" \
    -H "Content-Type: application/json" \
    -d '{
        "model": "deepseek-v4-flash",
        "messages": [
            {
                "role": "user",
                "content": "你是什么模型?"
            }
        ],
        "max_tokens": 256,
        "temperature": 0
    }'
```

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247483672&idx=1&sn=426e0580e787debc0305ada120d36bf8&chksm=f56382be537bee706855d8c457d50f73382610d7133d59ba913f40529bbef5eb9bac0bc2330a
