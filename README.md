# MiniMax-H3 Turbo LoRA ベンチマーク＆ワークフロー集 (ComfyUI)

MiniMax-H3 の Image-to-Video (I2V) ワークフローにおける各種 **Turbo LoRA**（Larry/drbaph版、LightX2V版など）の生成速度・VRAM/RAM使用量・品質の比較検証結果および、ComfyUIでそのまま読み込んで再現できるワークフローJSONを格納するリポジトリです。

---

## 📋 検証アーカイブ（目次）

| 実施年月 | 検証テーマ | 主要比較条件 | 詳細リンク |
|---|---|---|---|
| **2026-08** | **Larry/drbaph vs LightX2V 比較** | Baseline (20step), Larry (8step), LightX2V (8step/4step), 768p追加検証 | [📂 202608_larry_vs_lightx2v](./202608_larry_vs_lightx2v/) |

---

## ⚡ 最新の検証ハイライト (2026年8月実施)

### 576×832 解像度での生成速度比較 (RTX 4070 12GB / 124フレーム / 24fps)

| 条件 | LoRA | steps | sampler | scheduler | 平均総生成時間 | Baseline比短縮 | Peak Dedicated VRAM |
|---|---|---:|---|---|---:|---:|---:|
| **Baseline** | なし | 20 | euler | beta | **272.97 s** | — | 10.66 GiB |
| **Larry/drbaph** | v4_step600_ema | 8 | euler | beta | **130.30 s** | 52.3%短縮 (2.09×) | 10.66 GiB |
| **LightX2V (8step)** | 8-step v1.0 | 8 | euler | beta | **131.02 s** | 52.0%短縮 (2.08×) | 10.60 GiB |
| **LightX2V (4step)** | 8-step v1.0 | 4 | euler | beta | **79.36 s** | **70.9%短縮 (3.44×)** | 10.66 GiB |

> 💡 **結論**: 計測上の最速は **LightX2V 4step**（平均 79.36秒 / 約3.44倍高速化）。Peak Dedicated VRAMは全条件で約10.6GBでほぼ変わらず、Turbo LoRAは「サンプリングStep数削減」に寄与する。

---

## 🚀 ComfyUI ワークフローの再現方法

各検証フォルダ配下の `workflows/` ディレクトリに格納されている `.json` ファイルを、動作中の **ComfyUI** 画面に直接ドラッグ＆ドロップすることで、全く同じノード構成・パラメータを読み込んで実行できます。

* [`workflow_baseline_20step.json`](./202608_larry_vs_lightx2v/workflows/workflow_baseline_20step.json)
* [`workflow_larry_v4_8step.json`](./202608_larry_vs_lightx2v/workflows/workflow_larry_v4_8step.json)
* [`workflow_lightx2v_8step.json`](./202608_larry_vs_lightx2v/workflows/workflow_lightx2v_8step.json)
* [`workflow_lightx2v_4step.json`](./202608_larry_vs_lightx2v/workflows/workflow_lightx2v_4step.json)

---

## 🔗 比較動画デモ (X / 旧Twitter)

- 🎥 **Pattern 1 (立ち上がり・歩行・表情動作)**: [Xポストを見る](https://x.com/sep_is_heim/status/2087769224915849382)
- 🎥 **Pattern 2 (剣を振るアクション動作)**: [Xポストを見る](https://x.com/sep_is_heim/status/2087769557096403085)
- 🎥 **Pattern 3 (英語歌唱・ギター演奏)**: [Xポストを見る](https://x.com/sep_is_heim/status/2087770064300937602)

