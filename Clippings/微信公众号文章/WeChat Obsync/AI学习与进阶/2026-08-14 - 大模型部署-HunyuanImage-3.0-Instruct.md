---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247483700&idx=1&sn=0cc8c7a7619ebd9cc7bd93a9419996ad&chksm=f45f3357c328ba41bf5e29068a4fab938878d5ed2758944f0b5d855348cb6ad405634c64de02"
title: "大模型部署-HunyuanImage-3.0-Instruct"
account: "AI学习与进阶"
published_at: "2026-08-14 21:16:16"
saved_at: "2026-12-18 09:24:32"
sync_id: "art_6324f89df768402282711e0bd07c9858"
parse_status: "ok"
---

# 大模型部署-HunyuanImage-3.0-Instruct

- 模型

https://huggingface.co/tencent/HunyuanImage-3.0-Instruct

- ## 文档

https://github.com/Tencent-Hunyuan/HunyuanImage-3.0/blob/main/README_zh_CN.md

- 说明

https://docs.clore.ai/guides/guides_v2-zh/tu-xiang-sheng-cheng/hunyuan-image3

- ascend部署文档

https://gitcode.com/zhixiong_sun/cann-recipes-infer_0515/blob/mxq_p/models/hunyuan-image-3.0/README.md

- vllm-omni支持的模型

https://docs.vllm.ai/projects/vllm-omni/en/latest/models/supported_models/#list-of-supported-models

**1. 说明**

**（1）主要特性**

- 最大的开源图像 MoE 模型， 总计 800 亿 / 推理时激活 130 亿 参数
- 统一的多模态架构：在同一模型中实现文本到图像、图像编辑、风格迁移和多图像合成
- 指令驱动的编辑：用自然语言描述你想要更改的内容，保留未被触及的元素
- 提供蒸馏检查点：HunyuanImage-3.0-Instruct-Distil 仅需 8 个采样步骤即可更快生成
- vLLM 加速：原生 vLLM 支持，在生产环境中显著加速推理
- 自回归框架：与基于 DiT 的模型（FLUX、SD3.5）不同，使用统一的自回归方法同时用于理解与生成

**（2）模型**

![](附件资源/大模型部署-HunyuanImage-3.0-Instruct/img_1.png)

**（3）资源配置**

 `2. 部署`

 `（1）模型下载`

```apache
export HF_ENDPOINT=https://hf-mirror.com
hf download tencent/HunyuanImage-3.0-Instruct --local-dir ./HunyuanImage-3-Instruct
```

```apache
modelscope download Tencent-Hunyuan/HunyuanImage-3.0-Instruct --local-dir ./Tencent-Hunyuan/HunyuanImage-3-Instruct
```

```
（2） vllm-omni推理
```

- 文档

https://github.com/vllm-project/vllm-omni/tree/main/vllm_omni/diffusion/models/hunyuan_image3

- 部署

```ruby
docker run -itd --gpus all --name hunyuanimage-3.0-vllm --net=host  --privileged --shm-size 120G -v /data/models/:/data/models/ --entrypoint /bin/bash vllm/vllm-omni:latest
```

- 配置文件

https://github.com/vllm-project/vllm-omni/blob/main/vllm_omni/deploy/hunyuan_image_3_moe.yaml

![](附件资源/大模型部署-HunyuanImage-3.0-Instruct/img_2.png)

```apache
export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
export UCX_RCACHE_MAX_UNRELEASED=1024
export VLLM_USE_DEEP_GEMM=0
export VLLM_WORKER_MULTIPROC_METHOD=spawn
vllm serve /data/models/Tencent-Hunyuan/HunyuanImage-3-Instruct \
    --omni \
    --host 0.0.0.0 \
    --port 8000 \
    --deploy-config /usr/local/lib/python3.12/dist-packages/vllm_omni/deploy/hunyuan_image_3_moe.yaml \
    --tensor-parallel-size 4 \
    --served-model-name hunyuanimage3-instruct \
    --api-key hunyuanimage3-instruct@2026 \
    --vae-use-tiling \
    --vae-use-slicing \
    --gpu-memory-utilization 0.9 \
    --dtype auto \
    --max-num-seqs 1 \
    --max-model-len 8192 \
    --max-num-batched-tokens 8192 \
    2>&1 | tee -a ./logs/HunyuanImage-$(date +%Y%m%d_%H%M%S).log &
```

```makefile
# 文生图
curl -X POST http://127.0.0.1:8000/v1/images/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer hunyuanimage3-instruct@2026" \
  -d '{
    "model": "hunyuanimage3-instruct",
    "prompt": "一只可爱的小猫咪",
    "n": 1,
    "size": "1024x1024"
  }' | jq -r '.data[0].b64_json' | base64 -d > cat.png
```

```apache
# 图像编辑
curl -X POST http://127.0.0.1:8000/v1/images/edits \
  -H "Authorization: Bearer hunyuanimage3-instruct@2026" \
  -F "image=@./cat.png" \
  -F "prompt=将图中的小猫咪换成小狗" \
  -F "bot_task=it2i_think" \
  -F "n=1" \
  -F "num_inference_steps=50" \
  -F "guidance_scale=2.5" \
  -F "seed=42" \
  | jq -r '.data[0].b64_json' | base64 -d > result.png
```

## 3、tencent/HunyuanImage-3.0-Instruct-Distil

```apache
modelscope download Tencent-Hunyuan/HunyuanImage-3.0-Instruct-Distil --local-dir ./Tencent-Hunyuan/HunyuanImage-3.0-Instruct-Distil
```

```ruby
docker run -itd --gpus all --name hunyuanimage --net=host  --privileged --shm-size 30G -v /data/models/:/data/models/ --entrypoint /bin/bash vllm/vllm-omni:v0.20.0
```

```apache
export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
export UCX_RCACHE_MAX_UNRELEASED=1024
export VLLM_USE_DEEP_GEMM=0
export VLLM_WORKER_MULTIPROC_METHOD=spawn
vllm serve /data/models/Tencent-Hunyuan/HunyuanImage-3.0-Instruct-Distil \
    --omni \
    --host 0.0.0.0 \
    --port 8000 \
    --tensor-parallel-size 4 \
    --deploy-config /usr/local/lib/python3.12/dist-packages/vllm_omni/deploy/hunyuan_image_3_moe.yaml \
    --served-model-name hunyuanimage3-instruct \
    --api-key hunyuanimage3-instruct@2026 \
    --vae-use-tiling \
    --vae-use-slicing \
    --gpu-memory-utilization 0.9 \
    --dtype auto \
    --max-num-seqs 1 \
    --max-model-len 8192 \
    --max-num-batched-tokens 8192 \
    2>&1 | tee -a ./logs/HunyuanImage-$(date +%Y%m%d_%H%M%S).log &
```

```makefile
# 文生图
curl -X POST http://127.0.0.1:8000/v1/images/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer hunyuanimage3-instruct@2026" \
  -d '{
    "model": "hunyuanimage3-instruct",
    "prompt": "一只可爱的小猫咪",
    "n": 1,
    "size": "1024x1024"
  }' | jq -r '.data[0].b64_json' | base64 -d > cat.png
```

```powershell
curl -X POST http://127.0.0.1:8000/v1/images/edits \
  -H "Authorization: Bearer hunyuanimage3-instruct@2026" \
  -F "image=@./cat.png" \
  -F "model=hunyuanimage3-instruct" \
  -F "prompt=将图中的小猫咪换成小狗" \
  -F "n=1" \
  -F "guidance_scale=2.5" \
  -F "seed=42" \
  -F "bot_task=image" \   # 直接生成图像的模式
  | jq -r '.data[0].b64_json' | base64 -d > result.png
```

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247483700&idx=1&sn=0cc8c7a7619ebd9cc7bd93a9419996ad&chksm=f45f3357c328ba41bf5e29068a4fab938878d5ed2758944f0b5d855348cb6ad405634c64de02
