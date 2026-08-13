# MiniMax-H3 Turbo LoRA比較

指定されたClipProj I2Vワークフローを基準に、本番4条件×3パターンの12本と、768p追加3本を生成した。

## LoRA

| 用途 | ファイル | サイズ | SHA-256 |
|---|---|---:|---|
| Character LoRA（固定） | `C:\comfyui\sage_clean_setup\ComfyUI_windows_portable\ComfyUI\models\loras\minimax-h3\minimax_h3_lora_rtx4070_12gb_v2.safetensors` | 309,964,728 bytes | `ffb4fb7396ff3c94e5858de3403c12985dea7106c41d3cdd18e8fe4ffac3e35b` |
| Larry/drbaph | `C:\comfyui\sage_clean_setup\ComfyUI_windows_portable\ComfyUI\models\loras\minimax-h3\minimax_h3_turbo_v4_step600_ema_pruned_comfyui.safetensors` | 620,285,592 bytes | `7098acf3ee75028fd9fcd948f50fcc8d995057fabb76f86bd3ca2c0ffc58e409` |
| LightX2V 8-step v1.0 | `C:\comfyui\sage_clean_setup\ComfyUI_windows_portable\ComfyUI\models\loras\minimax-h3\minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors` | 1,956,193,000 bytes | `2339acdf19bfe123f46b971ea35d367a84adb85de43627e1eceafa5a5b2b111e` |
| LightX2V 4-step v1.0 768p | `C:\comfyui\sage_clean_setup\ComfyUI_windows_portable\ComfyUI\models\loras\minimax-h3\minimax_h3_fl2v_turbo_4step_v1.0_768p_comfyui_bf16.safetensors` | 1,956,192,992 bytes | `c396a9a06f58399e9df9754b18299818d84a2ddd371724ba48fe4a41221437dc` |

追加ダウンロード: なし（URL・追加DLサイズ・追加DL SHA-256はいずれも該当なし）。

## Sampler / scheduler

本番4条件はすべて `euler` / `beta`。LightX2Vは指定どおりLarry条件からTurbo LoRAとstep数以外を変えていない。

## 結果

| 条件 | LoRA | steps | sampler | scheduler | 平均総生成時間 | Baseline比短縮 | 平均Sampling | Peak Dedicated VRAM | Peak Shared GPU | Peak RAM | Peak ComfyUI RSS |
|---|---|---:|---|---|---:|---:|---:|---:|---:|---:|---:|
| Baseline | なし | 20 | euler | beta | 272.97 s | — | 242.00 s | 10.66 GiB | 19.18 GiB | 36.97 GiB | 28.15 GiB |
| Larry/drbaph | minimax_h3_turbo_v4_step600_ema_pruned_comfyui.safetensors | 8 | euler | beta | 130.30 s | 52.3% (2.09×) | 98.33 s | 10.66 GiB | 19.03 GiB | 37.20 GiB | 28.26 GiB |
| LightX2V 8-step v1.0 (8step) | minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors | 8 | euler | beta | 131.02 s | 52.0% (2.08×) | 98.67 s | 10.60 GiB | 19.10 GiB | 38.40 GiB | 29.21 GiB |
| LightX2V 8-step v1.0 (4step) | minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors | 4 | euler | beta | 79.36 s | 70.9% (3.44×) | 48.33 s | 10.66 GiB | 18.94 GiB | 38.51 GiB | 29.50 GiB |

速度・資源面ではLightX2V 4-stepが最も実用的。主観品質は評価していないため、採用前に生成動画の目視・試聴が必要。

本番12本と768p追加3本は、解像度・24fps・124フレーム・音声ストリームを機械検証済み。OOM・Tracebackなし。

## 保存場所

`./202608_larry_vs_lightx2v`

## 🎥 比較動画 (Xポスト)

- **Pattern 1 (立ち上がり・歩行・表情動作)**: [Xポストを見る](https://x.com/sep_is_heim/status/2087769224915849382)
- **Pattern 2 (剣を振るアクション動作)**: [Xポストを見る](https://x.com/sep_is_heim/status/2087769557096403085)
- **Pattern 3 (英語歌唱・ギター演奏)**: [Xポストを見る](https://x.com/sep_is_heim/status/2087770064300937602)

