# Phase 9 実装計画たたき台（AudioBanana 最小実証）

日付: 2026-05-26
状態: Codex 検証済み、実装着手準備中
前提: `2026-05-26_phase9-roadmap-decision.md` のロードマップに基づく

---

## 1. モデル選定の確定

| 項目 | 決定 |
|---|---|
| モデル | **Stable Audio Open Small (341M)** |
| HF ID | `stabilityai/stable-audio-open-small` |
| アクセス | **gated** — HF token + 事前同意必要 |
| ライブラリ | **`stable-audio-tools`**（diffusers より現実的） |
| ロード方法 | `get_pretrained_model(MODEL_ID)` |
| Precision | **FP16**（T4 は BF16 不可） |
| 重みサイズ | 1.68GB |
| 入出力 | 44.1kHz **stereo**、最大 **11 秒** |

### モデル構造（推定）

- DiT 構造: 16 blocks
- アクセスパス: `model.model.model.transformer.layers`
- 差分: SAO 1.0 から `dim=1536→1024`, `layers=24→16`, QK-LayerNorm 追加, seconds-start embedding 削除
- 参照: arXiv:2505.08175 (Stability/Arm)

### なぜ AudioLDM 2 ではなく Stable Audio Open Small か

- AudioLDM 2 は内部に **AudioMAE**（音声理解専用モデル）を持つ
- → 「生成器の特徴」と言いたいのに、AudioMAE 由来の理解が混ざる
- Stable Audio Open Small は純粋な DiT latent diffusion なので素性が明確

---

## 2. アーキテクチャ判断：生成 loop を回さず単発 forward

```
ESC-50 audio (5秒 mono 44.1kHz)
  ↓ mono→stereo 複製 + 11秒 center pad
audio (11秒 stereo 44.1kHz)
  ↓ VAE encode（pretransform）
z0 (clean latent)
  ↓ noise inject: z_t = (1 - t) * z0 + t * eps
z_t (noised latent at chosen timestep)
  ↓ DiT forward 1 回 (text cond=neutral, cfg_scale=1.0)
hidden activations at chosen layer
  ↓ mean over sequence (audio token のみ)
feature vector
  ↓ LogisticRegression (5-fold CV)
ESC-50 50-class 分類精度
```

### なぜ単発 forward で済むか

- 通常の生成は noise → 多段 denoise → audio の full sampler loop
- ここでは生成したいわけではなく「中間状態を覗きたい」だけ
- → noised latent を作って 1 回だけ forward すれば、その timestep の内部状態が取れる
- 9 cells × 2000 samples = 18000 forward で済む（T4 9 時間内に収まる）

### Rectified Flow (RF) の時刻定義

- `t=0`: data (clean)
- `t=1`: pure noise
- `z_t = (1-t) * z0 + t * eps`

---

## 3. ミニグリッド設計（3×3 = 9 セル）

| 軸 | 値 | 根拠 |
|---|---|---|
| Layer | `[3, 7, 11]` | 16 blocks の 25/50/75% (`n//4, n//2, 3n//4`) |
| Timestep | `[0.2, 0.5, 0.8]` | RF 空間の shallow/mid/deep |
| Pooling | mean over sequence | text token を除く audio token のみ |
| Probe | `LogisticRegression(max_iter=2000, C=1.0)` + `StandardScaler` | 50-class なら確率不要、lbfgs で扱いやすい |
| CV | **公式 5-fold**（`meta/esc50.csv` の `fold` 列） | 同一 source fragment が fold を跨がない設計 |

### 成功条件（Codex 指摘）

❌ 「単一 (l, t) で勝つ」 — 外れマスを引いて偽陰性のリスク
✅ **「3×3 ミニグリッドで意味あるセルが見える」**

### 計算量見積もり

- 1 セル = 2000 samples × 1 forward
- 9 セル合計 = 18000 forward
- batch 2-4、FP16、VAE latent cache 前提
- → T4 9 時間内に収まる見込み
- VAE encode と DiT forward を分け、features を `.npy` 保存して再開可能に

---

## 4. ベースライン定義

| ベースライン | 目的 | 設定 |
|---|---|---|
| **log-mel** | 「音響工学標準特徴」。ここに勝てなければ AI 不要 | `sr=44100, n_fft=2048, hop=512, n_mels=128, fmin=20, fmax=22050`、log1p + mean/std pooling |
| **CLAP** | 「音声理解専用 AI」。負けても OK（向こうが強い） | `laion/clap-htsat-fused`、512-d embedding |
| **random init DiT** | 「学習していない Stable Audio Open Small」。ここに勝てれば学習効果あり | DiT を `model_config.json` から構造のみ作成、checkpoint 読まない。VAE は pretrained のまま |
| **VAE latent** | 「DiT を通さない」。ここに勝てれば DiT に意味あり | z0 を mean/std で feature 化 |

### 主張に必要な勝利条件

- 「**生成器の DiT が音を理解している**」と言うには、特に **random init DiT** と **VAE latent** に勝つ必要がある

---

## 5. Speech Commands v2（sanity check）

### なぜ必要か（最大の落とし穴）

- ESC-50 と Stable Audio Open は**どちらも Freesound 由来**
- → ESC-50 で高精度 = 理解 or データ重複か区別できない
- Speech Commands は Google 録音の「yes/no/up/down/...」、**Freesound と無関係**

### 設定

| 項目 | 決定 |
|---|---|
| データ取得 | `torchaudio.datasets.SPEECHCOMMANDS(url="speech_commands_v0.02")` |
| クラス数 | **10 core** (`yes, no, up, down, left, right, on, off, stop, go`) |
| 元 SR | 16 kHz |
| 処理 | 44.1kHz resample → 11秒 center pad |
| 適用範囲 | ESC-50 の best (l, t) セルのみで確認（コスト節約） |
| 解釈 | 品質低下は sanity check と割り切る |

---

## 6. Notebook 構成（10 セル）

```
01 install            stable-audio-tools, torchaudio, soundfile, librosa,
                      scikit-learn, laion-clap, transformers, datasets, accelerate
02 imports/config     MODEL_ID, LAYER_FRAC=[0.25,0.5,0.75],
                      TIMESTEPS=[0.2,0.5,0.8], TARGET_SEC=11.0, SR=44100
03 load model         get_pretrained_model() → DiT layers の確認
04 smoke hook         register_forward_hook → dummy audio で活性化形状 print
                      ============ Phase 9a ここまで ============
05 ESC-50 load        Kaggle Dataset attach → meta/esc50.csv 読み
06 preprocess + cache mono→stereo, resample, center pad → VAE encode → z0 を .npy
07 feature extract 3x3  3 layers × 3 timesteps の forward → features_l{i}_t{j}.npy
08 probe              5-fold CV linear probe → 9 セルの精度
                      ============ Phase 9b ここまで ============
09 baselines + heatmap log-mel / CLAP / random DiT / VAE latent との比較ヒートマップ
                      ============ Phase 9c ここまで ============
10 Speech Commands    10-class subset で best (l,t) のみ確認 (Freesound 独立 sanity)
                      ============ Phase 9d ここまで ============
```

### セル分割の方針

- **中間結果は必ず `.npy` で保存**（Kaggle 9 時間切れ対策、再開可能に）
- VAE latent cache → DiT feature cache → probe の 3 段で分離
- hook は 1 layer ずつ、`.npy` に吐いてから次の layer へ
- 全 layer/全 timestep を同時にメモリに乗せない

---

## 7. 罠リスト（Codex 指摘）

| # | 罠 | 対策 |
|---|---|---|
| 1 | gated model | Kaggle Secrets に `HF_TOKEN` 登録、HF で事前に accept |
| 2 | text conditioning 強制 | 全サンプルで同じ neutral prompt（例: `"environmental sound"`）、`cfg_scale=1.0` 固定 |
| 3 | CFG > 1 禁止 | forward が実質 2 倍 batch、activation に cond/uncond が混ざる |
| 4 | BF16 不可 | T4 は Ampere 未満なので FP16 のみ。`torch.bfloat16` 使わない |
| 5 | ESC-50 SR 違い | mono 44.1kHz → stereo 複製 + 11秒 center pad |
| 6 | Speech Commands SR 違い | 16kHz → 44.1kHz resample、品質低下は sanity check と割り切り |
| 7 | hook の全層同時保存 | 1 セル単位（1 layer × 1 timestep）で `.npy` に吐く |
| 8 | gated accept のタイミング | HF web で `stabilityai/stable-audio-open-small` を accept してからでないと Kaggle で 401 |

---

## 8. Kaggle 環境準備（事前作業）

### 8.1 HuggingFace 側

1. https://huggingface.co/stabilityai/stable-audio-open-small で **license accept**
2. https://huggingface.co/settings/tokens で **Read token** 発行
3. token を控える

### 8.2 Kaggle 側

1. Notebook 作成（Settings → GPU: T4、Internet: ON）
2. Secrets に `HF_TOKEN` を追加
3. Add Data で **ESC-50 dataset** を attach
   - 候補: 既存の Kaggle Dataset (`mmoreaux/environmental-sound-classification-50` 等)
   - またはGitHub から zip ダウンロード

### 8.3 ローカル側

1. `notebooks/phase9a_audiobanana_smoke_test.ipynb` を作成
2. `C:/Users/10new/synesthesia-kaggle/phase9a/kernel-metadata.json` を作成
3. `kaggle kernels push` でアップロード

---

## 9. Phase 9a smoke test の最小実装

Phase 9a は notebook の **01〜04 セル**まで。目的：

- Stable Audio Open Small がロードできる
- DiT 構造が想定通り（16 blocks）
- hook が張れる
- 1 回 forward で activation が取れる
- activation の形状が想定通り

ここまで動けば Phase 9b（ESC-50 ミニグリッド）に進む足場ができる。

### 疑似コード

```python
# 01 install
!pip install -q stable-audio-tools torchaudio soundfile librosa

# 02 imports/config
import torch
from stable_audio_tools import get_pretrained_model
MODEL_ID = "stabilityai/stable-audio-open-small"
DEVICE = "cuda"
DTYPE = torch.float16

# 03 load model
model, model_config = get_pretrained_model(MODEL_ID)
model = model.to(DEVICE).eval().half()
sample_rate = model_config["sample_rate"]  # 44100
sample_size = model_config["sample_size"]  # ~485100 samples (11 sec)
dit = model.model.model
layers = dit.transformer.layers
print(f"n_layers={len(layers)}")  # 16 期待
layer_ids = [int(len(layers) * f) for f in [0.25, 0.50, 0.75]]
print(f"layer_ids={layer_ids}")  # [4, 8, 12] 程度

# 04 smoke hook
acts = {}
handles = []
for i in layer_ids:
    def make_hook(i):
        def hook(m, inp, out):
            acts[i] = out.detach().float().cpu()
        return hook
    handles.append(layers[i].register_forward_hook(make_hook(i)))

# dummy audio → z0 → z_t → forward
dummy_audio = torch.randn(1, 2, sample_size, device=DEVICE, dtype=DTYPE)
z0 = model.pretransform.encode(dummy_audio)
t = torch.tensor([0.5], device=DEVICE)
eps = torch.randn_like(z0)
z_t = (1 - t.view(-1, 1, 1)) * z0 + t.view(-1, 1, 1) * eps

cond = model.conditioner({"prompt": ["environmental sound"], "seconds_total": [11.0]}, DEVICE)
out = model.model(z_t, t, cond=cond, cfg_scale=1.0)

for i, act in acts.items():
    print(f"layer {i}: activation shape = {act.shape}")

for h in handles:
    h.remove()
```

期待出力（推定）:
```
n_layers=16
layer_ids=[4, 8, 12]
layer 4: activation shape = (1, ~256, 1024)
layer 8: activation shape = (1, ~256, 1024)
layer 12: activation shape = (1, ~256, 1024)
```

---

## 10. 次のアクション

1. ✅ 本計画書を `learnings/2026-05-26_phase9-plan-draft.md` として記録
2. `notebooks/phase9a_audiobanana_smoke_test.ipynb` の雛形作成
3. `C:/Users/10new/synesthesia-kaggle/phase9a/kernel-metadata.json` 作成
4. HF accept + Kaggle Secret 登録（ユーザー作業）
5. Kaggle にアップロード → 実行 → smoke test 結果確認
6. 結果次第で Phase 9b〜9d に拡張
