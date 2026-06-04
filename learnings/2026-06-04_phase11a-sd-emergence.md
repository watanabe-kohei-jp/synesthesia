# Phase 11a — SD v1.5 U-Net の stage × noise emergence (CIFAR-100 coarse)

日付: 2026-06-04
状態: 完走 (v8、Kaggle Dataset attach で SD 重みを local 化してようやく成功)

---

## 一行サマリ

> **音響 DiT (Phase 10) で見えた「中段 plateau」パターンは、画像 SD v1.5 U-Net でも CIFAR-100 coarse 20 superclass で観測された。** モダリティを跨いでも emergence の基本構造（中段 stage × 中等 noise で linear probe accuracy が peak）は保たれる。SD U-Net の peak は `mid block / t=200 (noise level 0.50)` で acc=0.623。

---

## 問い

Phase 10 シリーズ (音響 SAO DiT) で得られた知見:
- 「DiT 中段に意味抽象化の局在」自体は普遍だが、peak の正確な位置はタスク依存
- 4 ドメイン (ESC-50 / Speech Commands / FMA-small / NSynth) で確認

これが **モダリティを跨いでも観測できるか**？ 画像生成 (Stable Diffusion v1.5) で再現実験。

## 設計

| 軸 | 値 |
|---|---|
| Model | SD v1.5 U-Net (`saumyavarshneysv/stable-diffusion-v1-5-local` 経由) |
| Prompt | empty prompt 固定 (class name leakage 防止) |
| Noise | `scheduler.add_noise()` で z_t を直接生成 (1000 step 逐次は不要) |
| Input | CIFAR-100 32×32 → 512×512 resize → VAE encode で `z0` (4×64×64) を事前計算 |
| Grid | 9 stage (down_0..3, mid, up_0..3) × 8 timestep {0, 50, 100, 200, 300, 500, 700, 999} |
| Pool | spatial mean (hook 内即適用、activation 保存しない) |
| Probe | LogisticRegression(max_iter=2000, C=1.0) + StandardScaler |
| Dataset | CIFAR-100 coarse labels (20 superclass)、train 100/cls × 20 = 2000, test 20/cls × 20 = 400 |
| 事前指定 4 セル | `down_3/t100`, `mid/t100`, `mid/t500`, `down_0/t500`、ref=`mid/t100` |
| Sanity | log-pixel baseline / random-init U-Net / label permutation @ best / per-example preds .npz |
| 環境 | Kaggle T4 + torch 2.5.1+cu124 + numpy 1.26.4 + diffusers 0.37.1 |

---

## 結果

### accuracy grid (9×8)

```
              t=0    t=50   t=100  t=200  t=300  t=500  t=700  t=999
  down_0     0.375  0.347  0.388  0.340  0.318  0.270  0.245  0.100
  down_1     0.395  0.390  0.363  0.408  0.353  0.363  0.283  0.123
  down_2     0.440  0.525  0.508  0.515  0.535  0.470  0.383  0.135
  down_3     0.463  0.513  0.525  0.578  0.535  0.510  0.423  0.135
  mid        0.525  0.525  0.545 [0.623] 0.590  0.533  0.385  0.145
  up_0       0.460  0.520  0.510  0.555  0.515  0.533  0.363  0.125
  up_1       0.455  0.480  0.513  0.540  0.533  0.528  0.373  0.125
  up_2       0.440  0.388  0.403  0.408  0.448  0.423  0.328  0.118
  up_3       0.370  0.398  0.398  0.388  0.410  0.385  0.353  0.158
```

### 主要メトリクス

| 項目 | 値 | 判定 |
|---|---|---|
| **best cell (post-hoc)** | **`mid / t=200`** | **acc = 0.623** |
| pixel baseline | 0.185 | — |
| chance (1/20) | 0.050 | — |
| **best vs pixel** | +0.438, CI [+0.382, +0.493] | **sig** ✅ |
| label-permutation @ best | 0.060 ≈ chance | リークなし ✅ |

### 事前指定 4 セル paired bootstrap (vs `mid/t100`, n_boot=2000)

| 比較 | diff | 95% CI | 判定 |
|---|---|---|---|
| down_3/t100 − mid/t100 | -0.020 | [-0.063, +0.023] | ns |
| mid/t500 − mid/t100 | -0.014 | [-0.068, +0.038] | ns |
| **down_0/t500 − mid/t100** | **-0.276** | **[-0.333, -0.220]** | **sig** |
| best vs pixel | +0.438 | [+0.382, +0.493] | sig |

→ 浅層 + 高ノイズ (down_0/t500) は中段に対して有意に劣る。中段は plateau。

### random-init vs trained

| cell | trained | random-init | gap |
|---|---|---|---|
| down_3 / t=100 | 0.525 | 0.268 | **+0.258** |
| mid / t=100 | 0.545 | 0.288 | **+0.258** |
| mid / t=500 | 0.533 | 0.170 | **+0.362** |
| down_0 / t=500 | 0.270 | 0.270 | ±0.000 |

→ **中段の精度は学習重みの本質貢献**。浅層 (down_0) では学習効果がほぼ無い。

---

## Phase 10 (音響 DiT) との比較

| 観点 | Phase 10 (SAO DiT) | Phase 11a (SD U-Net) |
|---|---|---|
| アーキ | 16 層 linear Transformer | 9 stage U-Net (skip connection) |
| timestep | Rectified Flow [0,1] 連続 | DDPM 1000 step 離散 |
| best peak | L10 or L15 (タスク依存) | **mid / t=200 (noise level 0.50)** |
| **中段 plateau** | **L8-L12 で plateau** | **down_3 / mid / up_0/1 で plateau** |
| 純ノイズで chance | t=0.95 で chance 近傍 | t=999 で chance 近傍 ✅ |
| 学習重み貢献 | random-init から +0.555 (ESC-50) | random-init から +0.258〜+0.362 ✅ |
| baseline 圧倒 | log-mel に sig 圧倒 | pixel baseline に sig 圧倒 (+0.438) |

→ **クロス・モダリティで共通する構造**:
1. 中段に学習重みに依存した plateau がある
2. 高ノイズ (純ノイズ) では chance に崩壊する
3. ベースライン (log-mel / pixel) に有意差で勝つ

→ **モダリティで違う部分**:
- SD U-Net は skip connection があるので「線形 layer index」では読めず、stage × resolution で読む必要
- noise level 表現が DDPM (離散 t) vs Rectified Flow (連続 t) で違う

---

## 仮説の進化

### 当初 (Phase 11a 開始時、Codex 助言反映後)
> 「U-Net の stage × noise level で emergence map が出る」(構造保証なし)

### 結果後
> 1. **SD U-Net でも中段 stage に学習重みに依存した acc plateau が出る**
> 2. peak の絶対位置は `mid / t=200`（音響の L10 とは違う指標だが、中段である点は同じ）
> 3. 浅層 (down_0) は学習効果ゼロ、深層 (up_2/3) は中段より低い → **plateau の両端で落ちる U 字構造**は音響と共通
> 4. 高ノイズ (t=999) は chance 近傍 → 純ノイズからは情報抽出できない、これも音響と同じ

→ **「拡散モデルの内部表現は中段に意味抽象化が局在」というパターンはモダリティ普遍**。peak の正確な位置はモダリティ + アーキテクチャ + タスクの組合せに依存（Phase 10 で示した「タスク依存」が、ここで「モダリティ依存」も加わる）。

---

## 暫定的な解釈（仮説段階）

SD U-Net の `mid` block で peak が出た背景:
- mid block は U-Net の **最深部** (latent 解像度が最も低い `8×8` か `16×16` レベル)
- spatial 圧縮で global semantic 情報が圧縮されている
- skip connection で up block には浅層情報も混入するので、純粋な「深層意味」を見るには mid が最適
- これは「DiT 中段 = transformer 線形 L10」と概念的に対応するが、計算機構は別物

t=200 (noise level 0.50) で peak が出た背景:
- 完全にクリーン (t=0) でも acc=0.525 と高いが、わずかなノイズ追加で peak へ
- 音響 (Phase 10) では t=0.0〜0.2 で peak だった → 画像はもう少し中央寄り
- 解釈: 適度なノイズが distractor を消し、意味的に重要な信号を抽出させやすい？ (要追試)

---

## 試行錯誤 v1-v8（重要な手法的学び）

| v | 失敗箇所 | 真因 | 修正 |
|---|---|---|---|
| 1 | torchvision CIFAR-100 pickle ロード | pip install diffusers 後の numpy 環境変化で torchvision pickle が壊れる | urllib + 自前 `pickle.load(encoding='bytes')` |
| 2 | diffusers 0.30.0 import | `No module named 'numpy.rec'` (numpy 2 で `numpy.rec` が消えた) | `diffusers>=0.32` へ更新 |
| 3 | CLIPTextModel forward | `cudaErrorNoKernelImageForDevice` (Kaggle torch 2.10+cu128 が T4 sm_75 で fused attention kernel 持っていない) | text_encoder を CPU fp32 へ |
| 4 | VAE encode | 同じ T4 fp16 kernel 問題が VAE/UNet にも | Codex 相談 → torch 2.5.1+cu124 downgrade + SDPA backend OFF + `AttnProcessor()` 強制 |
| 5 | 第 2 セル `import numpy` | pip install で torch/numpy 入れ替えたが、papermill 経由では kernel restart 不可で C 拡張 ABI 不整合 (`numpy.dtype size changed`) | **subprocess 方式**で別 Python プロセス起動 |
| 6 | subprocess 内 SD load | 1 回目 install で torch 2.5.1 入れた後、2 回目 install で diffusers/transformers が torch を 2.12 に上書き → torchvision::nms 不整合 | pip install を **1 pass にまとめる + install 直後に verify assert** |
| 7 | VAE load が 15 分 → 12h timeout | SD 重みのネット経由 DL が異常に遅く、UNet 完了前に max execution duration 超過 | **Kaggle Dataset attach** で local 化 |
| **8** | — | — | **完走** |

### 各 v から得た恒久的な learning

| 学び | 詳細 |
|---|---|
| **Kaggle CLI papermill の制限** | kernel restart 不可、env reset 不可。多くの install 入れ替えが詰む |
| **回避策 = subprocess + 1-pass install + verify assert + Dataset attach** | この 4 点セットが「重い env 切替が必要な実験」の Kaggle CLI 完結パターン |
| **Kaggle preinstall 環境のブレ** | torch 2.10+cu128 が最新 (2026-06) だが T4 で SDPA fused が動かない |
| **diffusers + numpy 2 互換性** | diffusers 0.32 未満は numpy 2 と非互換 |
| **pip resolver の罠** | install を 2 回に分けると後の install が torch を上書きする可能性。1 pass + `--index-url` + `--extra-index-url` が安全 |
| **SD load 時間問題** | HF 経由 DL は kaggle で重い (VAE 単独 15 分)。**Kaggle Dataset で attach する習慣**が今後必要 |
| **U-Net 線形 index は危険** | Codex 助言通り、stage × resolution として扱うべき (skip connection の影響) |
| **AttnProcessor() による eager attention 強制** | T4 のような古い GPU で fused attention 回避の決定打 |

---

## 限界

1. **N=400 (test) は小さい** → 検定力やや低い。bootstrap CI で代替
2. **single split** (k-fold ではない) → 数値の揺れは bootstrap CI で抑えてある
3. **CIFAR-100 32→512 resize artifact** が U-Net 表現に効いている可能性。512 native 画像で再評価が筋
4. **「中段 plateau がモダリティ普遍」** はまだ 2 モダリティのみ。動画 / 3D / マルチモーダル拡散モデルでさらに追試したい
5. **fused attention OFF** で動作させたので、SD 公式 inference pipeline と完全に同一ではない（probe 結果に影響する可能性は低いが、要記録）
6. **t=200 が peak で出た理由は仮説段階** (適度ノイズ説、要追試)

---

## 次の選択肢

| 候補 | 内容 |
|---|---|
| **Phase 11b (別 image dataset)** | CIFAR-100 fine label (100 class) や Tiny ImageNet で再評価。「dataset 依存」か「SD U-Net 普遍」か切り分け |
| Phase 11c (timestep dense grid) | t = {100, 150, 200, 250, 300} など peak 周辺を細かく見る |
| Phase 11d (pool ablation) | spatial mean 以外 (mean+std、adaptive pool) で robustness 確認 |
| Phase 11e (resolution ablation) | 512 native (Caltech, ImageNet) で resize artifact 検証 |
| **クロスモダリティ総括** | Phase 10 (音響 4 ドメイン) + Phase 11a (画像 1 ドメイン) を統合し、「拡散モデル内部表現 emergence の普遍と差分」をまとめる |

---

## 成果物

```
notebooks/phase11a_sd_emergence.ipynb            # v8 完走 notebook
scratch/kaggle-phase11a-output/
  phase11a_results.json                          # メトリクス
  phase11a_preds.npz                             # per-example preds (post-hoc 解析用)
  phase11a_heatmap.png                           # 9×8 grid heatmap
  z0_train.npy, z0_test.npy                      # VAE encoded latents (再利用可)
  y_train.npy, y_test.npy                        # labels
  run.py                                         # 実験本体 (Kaggle で fresh subprocess 起動された script)
  synesthesia-phase11a-sd-emergence.log          # Kaggle kernel log
```

### 関連コミット

```
54261cc fix: Phase 11a v8 — SD 重みを Kaggle Dataset attach で local load
d5d91cb fix: Phase 11a v7 — pip install を 1 pass にまとめて torch 2.5.1 を固定
fa777b0 fix: Phase 11a v6 — subprocess 方式で kernel restart 問題を回避
734d389 fix: Phase 11a v5 — torch 2.5.1+cu124 へ downgrade + eager attention 強制
ef90a55 fix: Phase 11a v4 — text_encoder を CPU fp32 に逃がす
cd5de82 fix: Phase 11a v3 — diffusers>=0.32 へ更新（numpy.rec 不在対応）
24480e6 fix: Phase 11a v2 — torchvision pickle TypeError 回避
f065eb2 feat: Phase 11a SD v1.5 U-Net stage × noise emergence (CIFAR-100 coarse)
```
