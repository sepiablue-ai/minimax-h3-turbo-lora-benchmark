# MiniMax-H3 Turbo LoRA ベンチマーク

| 条件 | LoRA | steps | sampler | scheduler | 平均総生成時間 | Baseline比短縮 | 平均Sampling | Peak Dedicated VRAM | Peak Shared GPU | Peak RAM | Peak ComfyUI RSS |
|---|---|---:|---|---|---:|---:|---:|---:|---:|---:|---:|
| Baseline | なし | 20 | euler | beta | 272.97 s | — | 242.00 s | 10.66 GiB | 19.18 GiB | 36.97 GiB | 28.15 GiB |
| Larry/drbaph | minimax_h3_turbo_v4_step600_ema_pruned_comfyui.safetensors | 8 | euler | beta | 130.30 s | 52.3% (2.09×) | 98.33 s | 10.66 GiB | 19.03 GiB | 37.20 GiB | 28.26 GiB |
| LightX2V 8-step v1.0 (8step) | minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors | 8 | euler | beta | 131.02 s | 52.0% (2.08×) | 98.67 s | 10.60 GiB | 19.10 GiB | 38.40 GiB | 29.21 GiB |
| LightX2V 8-step v1.0 (4step) | minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors | 4 | euler | beta | 79.36 s | 70.9% (3.44×) | 48.33 s | 10.66 GiB | 18.94 GiB | 38.51 GiB | 29.50 GiB |

## コールドスタート

| 条件 | ComfyUI起動～API準備完了 |
|---|---:|
| Baseline | 26.70 s |
| Larry/drbaph | 15.80 s |
| LightX2V 8-step v1.0 (8step) | 17.30 s |
| LightX2V 8-step v1.0 (4step) | 15.20 s |

## パターン別計測

| 条件 | パターン | 総時間 | Sampling | 非Sampling合計 | Peak Dedicated VRAM | Peak Shared GPU | Peak RAM | Peak ComfyUI RSS |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Baseline | 1 | 277.11 s | 237.00 s | 38.39 s | 10.60 GiB | 19.18 GiB | 36.79 GiB | 28.13 GiB |
| Baseline | 2 | 270.95 s | 244.00 s | 26.03 s | 10.63 GiB | 19.18 GiB | 36.97 GiB | 28.14 GiB |
| Baseline | 3 | 270.84 s | 245.00 s | 25.61 s | 10.66 GiB | 19.18 GiB | 36.97 GiB | 28.15 GiB |
| Larry/drbaph | 1 | 135.61 s | 97.00 s | 38.06 s | 10.60 GiB | 19.03 GiB | 36.76 GiB | 28.12 GiB |
| Larry/drbaph | 2 | 128.22 s | 99.00 s | 28.82 s | 10.60 GiB | 19.03 GiB | 36.85 GiB | 28.25 GiB |
| Larry/drbaph | 3 | 127.06 s | 99.00 s | 27.73 s | 10.66 GiB | 19.03 GiB | 37.20 GiB | 28.26 GiB |
| LightX2V 8-step v1.0 (8step) | 1 | 135.62 s | 97.00 s | 38.39 s | 10.60 GiB | 18.94 GiB | 37.07 GiB | 28.11 GiB |
| LightX2V 8-step v1.0 (8step) | 2 | 128.59 s | 99.00 s | 28.97 s | 10.60 GiB | 18.94 GiB | 38.15 GiB | 29.21 GiB |
| LightX2V 8-step v1.0 (8step) | 3 | 128.83 s | 100.00 s | 27.93 s | 10.60 GiB | 19.10 GiB | 38.40 GiB | 29.18 GiB |
| LightX2V 8-step v1.0 (4step) | 1 | 84.81 s | 47.00 s | 37.58 s | 10.63 GiB | 18.94 GiB | 37.40 GiB | 28.13 GiB |
| LightX2V 8-step v1.0 (4step) | 2 | 76.73 s | 49.00 s | 27.52 s | 10.63 GiB | 18.94 GiB | 38.51 GiB | 29.49 GiB |
| LightX2V 8-step v1.0 (4step) | 3 | 76.55 s | 49.00 s | 27.26 s | 10.66 GiB | 18.94 GiB | 38.37 GiB | 29.50 GiB |

モデルロード、Conditioning、VAE decode、動画保存の個別時間は、ComfyUI履歴にノード開始時刻が残らなかったため `n/a`。SamplingはComfyUIのstep進捗ログ、非Sampling合計はComfyUI総実行時間との差分。推測による個別分解はしていない。

## 768p追加試験

LightX2V 768p専用4-step LoRA、768×1120、124 frames、24 fps。

| パターン | 結果 | 総時間 | Sampling | Peak Dedicated VRAM | Peak RAM |
|---:|---|---:|---:|---:|---:|
| 1 | 成功 | 160.72 s | 101.00 s | 10.85 GiB | 37.70 GiB |
| 2 | 成功 | 162.44 s | 102.00 s | 10.88 GiB | 38.03 GiB |
| 3 | 成功 | 153.42 s | 105.00 s | 11.02 GiB | 38.34 GiB |

768p平均総生成時間: 158.86 s。3本ともOOM・Tracebackなしで仕様検証を通過。

## 解釈

- 計測上の最速条件: LightX2V 8-step v1.0 (4step)（平均 79.36 s、Baseline比 70.9% (3.44×)）。
- 品質評価を伴わない速度・資源面での実用候補: LightX2V 8-step v1.0 (4step)。品質の最終判断は人間による目視・試聴が必要。
- 主観的な品質採点・品質差の断定は、指示書に従い実施していない。
- Peak Dedicated/Shared GPUはWindowsのComfyUIプロセスカウンタ。Peak RAMはシステム全体の使用量、Peak ComfyUI RSSはプロセスツリー合計。これらは相互に加算しない。
