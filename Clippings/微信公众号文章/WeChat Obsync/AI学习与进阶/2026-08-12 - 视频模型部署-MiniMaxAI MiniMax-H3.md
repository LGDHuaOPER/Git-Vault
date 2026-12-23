---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247483677&idx=1&sn=fd7f44e5ef3347773a8dc90c6f8ab678&chksm=f45f337ec328ba68bdcfcb37eda6aea16ce36b3ae0a87ed747ec0bed63b5f0e2b204e0234fc5"
title: "视频模型部署-MiniMaxAI/MiniMax-H3"
account: "AI学习与进阶"
published_at: "2026-08-12 17:45:10"
saved_at: "2026-12-18 09:21:38"
sync_id: "art_85ca1564cf7743a9ba11b095daed74d1"
parse_status: "ok"
---

# 视频模型部署-MiniMaxAI/MiniMax-H3

** 1. MiniMaxAI/MiniMax-H3模型下载**

```css
modelscope download MiniMax/MiniMax-H3 --local_dir ./MiniMaxAI/MiniMax-H3
```

**2. vllm部署**

- vllm部署文档：https://recipes.vllm.ai/MiniMaxAI/MiniMax-H3
- 视频api接口：https://docs.vllm.ai/projects/vllm-omni/en/latest/serving/videos_api/ #quick -start
- minmax-h3官方api: https://platform.minimaxi.com/docs/guides/video-generation

```bash
# 镜像
docker pull vllm/vllm-omni:minimax-h3
```

**2.1 文本/首尾帧生视频**

```apache
# H20 2*96G 启动模型服务
mkdir -p ./logs && docker run \
  --gpus all \
  --privileged --ipc=host -p 8000:8000 \
  -v /data/models/MiniMaxAI/MiniMax-H3/FL2VA:/data/models/MiniMaxAI/MiniMax-H3/FL2VA:ro \
  -e VLLM_WORKER_MULTIPROC_METHOD=spawn \
  -e VLLM_OMNI_VIDEO_SYNC_TIMEOUT=1800 \
  -e CUDA_VISIBLE_DEVICES=0,1 \
  vllm/vllm-omni:minimax-h3 \
  vllm serve \
  --model /data/models/MiniMaxAI/MiniMax-H3/FL2VA \
  --trust-remote-code \
  --host 0.0.0.0 \
  --port 8000 \
  --tensor-parallel-size 2 \
  --num-gpus 2 \
  --usp 1 \
  --ring 1 \
  --vae-patch-parallel-size 1 \
  --gpu-memory-utilization 0.8 \
  --vae-parallel-mode tile \
  --vae-use-tiling \
  --diffusion-attention-backend FLASH_ATTN \
  --omni \
  --served-model-name minimax-h3-fl2va \
  --api-key "minimax-h3@2026" \
  2>&1 | tee -a ./MiniMax-H3-FL2VA-$(date +%Y%m%d_%H%M%S).log &
```

**2.2 参考生视频**

```apache
CUDA_VISIBLE_DEVICES=0,1 docker run --gpus all \
  --privileged --ipc=host -p 8000:8000 \
  -v /data/models/MiniMaxAI/MiniMax-H3/Ref2VA:/data/models/MiniMaxAI/MiniMax-H3/Ref2VA:ro \
  -e VLLM_WORKER_MULTIPROC_METHOD=spawn \
  -e VLLM_OMNI_VIDEO_SYNC_TIMEOUT=1800 \
  vllm/vllm-omni:minimax-h3 \
  vllm serve \
  --model /data/models/MiniMaxAI/MiniMax-H3/Ref2VA \
  --trust-remote-code \
  --host 0.0.0.0 \
  --port 8000 \
  --tensor-parallel-size 2 \
  --num-gpus 2 \
  --ring 1 \
  --dtype float16 \
  --gpu-memory-utilization 0.8 \
  --vae-parallel-mode tile \
  --vae-use-tiling \
  --diffusion-attention-backend FLASH_ATTN \
  --omni \
  --served-model-name minimax-h3-ref2va \
  --api-key "minimax-h3-fl2va@srd*OBdfkosu898bhyysg65ThIYTgd76sfR" \
  2>&1 | tee -a ./MiniMax-H3-Ref2VA-$(date +%Y%m%d_%H%M%S).log &
```

**3. sglang部署（推荐）**

- 文档：https://lmsysorg.mintlify.app/cookbook/diffusion/MiniMax/MiniMax-H3
- 镜像： lmsysorg/sglang:dev

**3.1 文本/首尾帧生视频**

```apache
# H20 2*96G
docker run --gpus all \
  --shm-size 32g \
  -p 8000:8000 \
  -v /data/models/MiniMaxAI/MiniMax-H3:/data/models/MiniMaxAI/MiniMax-H3:ro \
  --ipc=host \
  -e CUDA_VISIBLE_DEVICES=0,1 \
  lmsysorg/sglang:dev \
  bash -lc 'python -m pip install -e "/sgl-workspace/sglang/python[diffusion]" && exec sglang serve "$@"' -- \
    --model-path /data/models/MiniMaxAI/MiniMax-H3 \
    --num-gpus 2 \
    --tp-size 2 \
    --ulysses-degree 1 \
    --performance-mode speed \
    --host 0.0.0.0 \
    --port 8000 \
    --model-variant fl2va \
    2>&1 | tee -a ./MiniMax-H3-FL2VA-$(date +%Y%m%d_%H%M%S).log &
```

```cpp
# 首尾帧生视频调用示例，frame_index固定为0和-1
curl -sS -X POST http://127.0.0.1:8000/v1/videos \
  -H 'Content-Type: application/json' \
  -d '{
  "model": "MiniMaxAI/MiniMax-H3",
  "prompt": "基于提供的首尾帧（或关键帧）自动插值生成连续画面，并同步匹配环境背景音",
  "seconds": 5,
  "task": "fl2va",
  "conditions": [
    {
      "type": "image",
      "uri": "{image_url_start}",
      "role": "keyframe",
      "frame_index": 0
    },
    {
      "type": "image",
      "uri": "{image_url_end}",
      "role": "keyframe",
      "frame_index": -1
    }
  ],
  "target": {
    "short_edge": 768,
    "aspect_ratio": "auto",
    "duration_seconds": 5
  },
  "num_outputs_per_prompt": 1,
  "num_inference_steps": 50,
  "flow_shift": 12,
  "audio_flow_shift": 3,
  "seed": 2101
}'
```

**3.2 参考生视频**

```apache
# H20 2*96G
docker run --gpus all \
  --shm-size 32g \
  -p 8000:8000 \
  -e CUDA_VISIBLE_DEVICES=0,1 \
  -v /data/models/MiniMaxAI/MiniMax-H3:/data/models/MiniMaxAI/MiniMax-H3:ro \
  --ipc=host \
  lmsysorg/sglang:dev \
  bash -lc 'python -m pip install -e "/sgl-workspace/sglang/python[diffusion]" && exec sglang serve "$@"' -- \
    --model-path /data/models/MiniMaxAI/MiniMax-H3 \
    --num-gpus 2 \
    --tp-size 2 \
    --ulysses-degree 1 \
    --performance-mode speed \
    --host 0.0.0.0 \
    --port 8000 \
    --model-variant ref2va \
    --quantization fp8 \
    2>&1 | tee -a ./MiniMax-H3-REF2VA_$(date +%Y%m%d_%H%M%S).log &
```

```cpp
# 调用示例：参考图最多9张
curl -sS -X POST http://127.0.0.1:8000/v1/videos \
  -H 'Content-Type: application/json' \
  -d '{
  "model": "MiniMaxAI/MiniMax-H3",
  "prompt": "使用 <图1> 作为视觉和风格参考，生成视频：电影级写实动态短片，平静无垠的暗夜海面，海面光滑如镜，只有细碎微弱波纹，清冷月光平铺在海面，夜空少量薄云，氛围静谧安宁。海面中心水域忽然泛起一圈环形涟漪，涟漪不断向外扩散，水下光影躁动，下一秒海面轰然炸裂，巨大白色水花冲天喷涌，一头苍劲威严的远古巨龙猛地冲破海面腾空而出。巨龙身躯修长庞大，暗青色厚实鳞片层层叠叠，龙须随风飘荡，琥珀色龙瞳透亮，口鼻飘出淡淡的白色水雾，巨大龙鳍舒展，龙身裹挟细碎水雾与飞溅浪花，巨龙冲破水面时带起漫天水雾，海浪向外层层激荡。镜头固定远景视角，先安静展现平和大海，再捕捉巨龙破水而出极具冲击力的瞬间，光影持续稳定，月光映照巨龙鳞片形成自然反光。东方奇幻风格，8K 超高清，写实物理水花，水体质感真实，云层柔和细腻，动态过渡自然流畅，动静反差强烈",
  "seconds": 5,
  "task": "ref2va",
  "conditions": [
    {
      "type": "image",
      "uri": "{image_url}",
      "role": "reference"
    }
  ],
  "target": {
    "short_edge": 768,
    "aspect_ratio": "auto",
    "duration_seconds": 5
  },
  "num_outputs_per_prompt": 1,
  "num_inference_steps": 50,
  "flow_shift": 12,
  "audio_flow_shift": 3,
  "seed": 3101
}'
```

```powershell
# 查看视频状态

while true; do
  status=$(curl -sS "http://127.0.0.1:8000/v1/videos/{task_id}" | jq -r '.status')
  [ "$status" = "completed" ] && break
  [ "$status" = "failed" ] && exit 1
  sleep 1
done
curl -sS -L "http://127.0.0.1:8000/v1/videos/{task_id}/content" \
-o minimax-h3-ref2va.mp4
```

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247483677&idx=1&sn=fd7f44e5ef3347773a8dc90c6f8ab678&chksm=f45f337ec328ba68bdcfcb37eda6aea16ce36b3ae0a87ed747ec0bed63b5f0e2b204e0234fc5
