# 実行環境

- 計測日時: 2026-08-13T11:27:35+09:00
- ComfyUI: `C:\comfyui\sage_clean_setup\ComfyUI_windows_portable\ComfyUI`
- ComfyUI version: `0.32.0`
- Python: `3.13.14 (tags/v3.13.14:fd17997, Jun 10 2026, 13:03:48) [MSC v.1944 64 bit (AMD64)]`
- PyTorch: `2.13.0+cu130`
- 使用GPU: 物理GPU 0
- 起動方法: comfyui-launch スキル、`-GpuIndex 0 -UseSageAttention`
- コールドスタート: 本番4条件ごとにComfyUIを完全停止・再起動
- 起動スキルのstdout受領JSONはシェル捕捉上欠落したため、各回 `/system_stats` とRTX 4070名で永続起動を確認
- Python補助: 既存パッケージのみ。追加インストールなし
- 恒久環境変数・レジストリ・グローバル設定変更: なし

## GPU一覧

```text
0, NVIDIA GeForce RTX 4070, 591.86, 12282 MiB
1, NVIDIA GeForce RTX 3060, 591.86, 12288 MiB
```

## 固定構成

- Diffusion model: `minimax_h3_fl2va_pruned_int8_convrot.safetensors`
- Video VAE: `minimax_h3_video_vae_fp16.safetensors`
- Audio VAE: `minimax_h3_audio_vae_fp32.safetensors`
- ClipProj: `{"clip_name": "qwen3vl_4b_fp8_scaled.safetensors", "type": "auto", "projection": "h3_qwen3vl_4b_tap24.safetensors", "device": "cuda:0", "mode": "resident"}`
- Character LoRA: `{"model": ["10", 0], "lora_name": "minimax-h3\\minimax_h3_lora_rtx4070_12gb_v2.safetensors", "strength_model": 1}`
- 本番: 576×832 / 124 frames / 24 fps / seed 840089533927385
- 768p追加試験: 768×1120 / patterns 1–3 / 4 steps / 同一seed

## メモリ指標

- Peak Dedicated VRAM: Windows GPU Process MemoryのComfyUI PID Dedicated Usage
- Peak Shared GPU: 同Shared Usage（Committed値であり、VRAM/RSSと加算不可）
- Peak RAM: psutilによるシステム全体使用量
- Peak ComfyUI RSS: ComfyUIプロセスツリーのRSS合計
- 参考用GPU0総使用量（nvidia-smi）は各raw metrics JSONにも保存
