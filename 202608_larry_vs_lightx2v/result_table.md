| 条件 | LoRA | steps | sampler | scheduler | 平均総生成時間 | Baseline比短縮 | 平均Sampling | Peak Dedicated VRAM | Peak Shared GPU | Peak RAM | Peak ComfyUI RSS |
|---|---|---:|---|---|---:|---:|---:|---:|---:|---:|---:|
| Baseline | なし | 20 | euler | beta | 272.97 s | — | 242.00 s | 10.66 GiB | 19.18 GiB | 36.97 GiB | 28.15 GiB |
| Larry/drbaph | minimax_h3_turbo_v4_step600_ema_pruned_comfyui.safetensors | 8 | euler | beta | 130.30 s | 52.3% (2.09×) | 98.33 s | 10.66 GiB | 19.03 GiB | 37.20 GiB | 28.26 GiB |
| LightX2V 8-step v1.0 (8step) | minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors | 8 | euler | beta | 131.02 s | 52.0% (2.08×) | 98.67 s | 10.60 GiB | 19.10 GiB | 38.40 GiB | 29.21 GiB |
| LightX2V 8-step v1.0 (4step) | minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors | 4 | euler | beta | 79.36 s | 70.9% (3.44×) | 48.33 s | 10.66 GiB | 18.94 GiB | 38.51 GiB | 29.50 GiB |
