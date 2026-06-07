# Phase 11b — SD v1.5 U-Net の stage × noise emergence (Tiny ImageNet 200)

日付: 2026-06-08
状態: 完走 (v3、Kaggle Dataset 新仕様 path `/kaggle/input/datasets/<owner>/<slug>/...` を発見してから成功)

---

## 一行サマリ

> **Phase 11a (CIFAR-100 coarse 20) で見えた「mid 付近 / 中等ノイズで peak、中段 plateau」が、Tiny ImageNet 200 class でも再現**。SD U-Net 内部の emergence パターンは **dataset 跨ぎで普遍**。peak は `mid / t=300` (Phase 11a の `mid / t=200` から微移動)、acc=0.298、chance 0.005 の **60 倍**で sig。

---

## 問い

Phase 11a で **「mid / t=200 peak と中段 plateau」** が観測されたが、これは:

- (A) **CIFAR-100 coarse 特有** の現象か
- (B) **SD U-Net 内部の普遍的** な性質か

を切り分けるために、別 image dataset (Tiny ImageNet 200 class) で再評価。

## 設計

Phase 11a v8 と同じ枠組み、dataset だけ差し替え:

| 軸 | Phase 11a | Phase 11b |
|---|---|---|
| Dataset | CIFAR-100 coarse 20 class | **Tiny ImageNet 200 class** |
| chance | 1/20 = 0.050 | **1/200 = 0.005** |
| 画像 | 32×32 (16× resize) | **64×64 (8× resize、artifact 軽) |
| N | train 2000, test 400 | **train 2000, test 1000** |
| その他 | — | SD load / 9 stage × 8 timestep / empty prompt / AttnProcessor / subprocess + 1-pass install / Kaggle Dataset attach はすべて同じ |

---

## 結果

### accuracy grid (9×8)

```
              t=0    t=50   t=100  t=200  t=300  t=500  t=700  t=999
  down_0     0.104  0.117  0.113  0.106  0.091  0.068  0.037  0.012
  down_1     0.129  0.123  0.131  0.123  0.119  0.086  0.056  0.012
  down_2     0.132  0.166  0.182  0.188  0.221  0.194  0.104  0.017
  down_3     0.143  0.162  0.201  0.213  0.243  0.205  0.099  0.019
  mid        0.155  0.191  0.240  0.286 [0.298] 0.253  0.121  0.019
  up_0       0.117  0.152  0.180  0.216  0.252  0.220  0.099  0.019
  up_1       0.126  0.167  0.167  0.225  0.240  0.203  0.097  0.018
  up_2       0.121  0.122  0.123  0.128  0.122  0.131  0.070  0.013
  up_3       0.099  0.103  0.115  0.113  0.096  0.091  0.063  0.015
```

### 主要メトリクス

| 項目 | 値 | 判定 |
|---|---|---|
| **best cell (post-hoc)** | **`mid / t=300`** | **acc = 0.298** |
| pixel baseline | 0.036 | — |
| chance (1/200) | 0.005 | — |
| **best vs pixel** | +0.261, CI [+0.231, +0.291] | **sig** ✅ |
| **best / chance ratio** | **60×** | Phase 11a (12.5×) より高い |
| label-permutation @ best | 0.003 ≈ chance | リークなし ✅ |

### 事前指定 4 セル paired bootstrap (vs `mid/t=100`, n_boot=2000)

| 比較 | diff | CI | 判定 |
|---|---|---|---|
| down_3/t=100 − mid/t=100 | -0.039 | [-0.062, -0.015] | **sig** (mid が深 down より高い) |
| mid/t=500 − mid/t=100 | +0.013 | [-0.016, +0.041] | ns (**mid plateau**) |
| **down_0/t=500 − mid/t=100** | **-0.172** | [-0.199, -0.144] | **sig** (浅層 + 高ノイズで劣る) |

### random-init vs trained (4 セル)

| cell | trained | random-init | gap |
|---|---|---|---|
| down_3 / t=100 | 0.201 | 0.056 | **+0.145** |
| mid / t=100 | 0.240 | 0.058 | **+0.182** |
| mid / t=500 | 0.253 | 0.028 | **+0.225** |
| down_0 / t=500 | 0.068 | 0.037 | +0.031 |

→ 中段ほど学習重みの貢献が大きい。Phase 11a と同じ構造。

---

## Phase 11a (CIFAR-100 coarse) との比較 — クロス dataset 普遍性

| 観点 | Phase 11a (CIFAR-100 coarse 20) | Phase 11b (Tiny ImageNet 200) | 共通性 |
|---|---|---|---|
| **best stage** | mid | mid | ✅ 完全一致 |
| **best timestep** | 200 | 300 | △ 近接 (適度ノイズ域) |
| best acc | 0.623 | 0.298 | (chance 比で評価) |
| chance | 0.050 | 0.005 | — |
| **best / chance** | 12.5× | **60×** | Tiny の方が "純粋に" 利く |
| pixel baseline | 0.185 | 0.036 | — |
| **best vs pixel sig** | +0.438 | +0.261 | ✅ 両方 sig |
| 中段 plateau | down_3 / mid / up_0,1 | down_2,3 / mid / up_0,1 | ✅ |
| 純ノイズ崩壊 (t=999) | chance 近傍 | chance 近傍 | ✅ |
| random-init gap @ mid/t100 | +0.258 | +0.182 | ✅ |
| random-init gap @ mid/t500 | +0.362 | +0.225 | ✅ |
| 浅層 (down_0) で学習効果 | 弱 | 弱 | ✅ |
| 最深 up (up_2,3) で精度低下 | 中 | 中 (skip connection 経由で浅情報) | ✅ |

→ **クロス dataset で観察構造が一致**。SD U-Net の内部 emergence パターンは **dataset 依存ではなく SD U-Net 固有**。

---

## 仮説の進化

### Phase 11a 後 (1 dataset 観察時点)
> 「SD U-Net で mid / t=200 plateau が出るが、CIFAR-100 coarse 特有か SD 普遍かは不明」

### Phase 11b 後 (今)
> **「拡散モデル内部表現の `mid + 中等ノイズ` plateau は SD U-Net の固有特性であり、画像 dataset 跨ぎで普遍」**
>
> - peak の正確な timestep (t=200 or 300) は dataset により微変動 (Phase 10 で示した「タスク依存」の枠内)
> - 中段 plateau / 浅層弱 / 深層弱 / 純ノイズ崩壊 / 学習重み貢献は全部一致

### Phase 10 シリーズと統合した最終モデル
> 1. **「拡散モデル内部表現の中段に意味抽象化が局在し plateau を作る」はモダリティ普遍** (Phase 10 音響 + Phase 11a/b 画像)
> 2. plateau の絶対位置は **アーキテクチャ依存** (DiT 線形 L10/L15 vs U-Net stage mid)
> 3. peak の正確な位置 は **dataset / タスク依存** だが、いずれも plateau 範囲内
> 4. 学習重みの貢献は中段で最大、純ノイズで chance、log-mel/pixel baseline に sig 圧倒 — 4 ドメイン + 2 dataset すべてで成立

---

## 試行錯誤 v1-v3

| v | 失敗箇所 | 真因 | 修正 |
|---|---|---|---|
| 1 | 4 分で AssertionError | `/kaggle/input/tiny-imagenet/tiny-imagenet-200` が無い (path 想定違い) | path 探索 + diagnostic dump 追加 |
| 2 | 4 分で AssertionError | diagnostic コードが `is_dir()` を信用したため subtree が出力されず原因分からず。実は `/kaggle/input/` 直下に `datasets/` だけがあった | os.listdir + 再帰 dump で brute force |
| **3** | **完走 (95 分)** | — | **真の path = `/kaggle/input/datasets/akash2sharma/tiny-imagenet/tiny-imagenet-200`** |

### 重要な手法的学び

| 学び | 詳細 |
|---|---|
| **Kaggle Dataset の attach path が仕様変更されている** | 旧: `/kaggle/input/<slug>/...`、新: **`/kaggle/input/datasets/<owner>/<slug>/...`** |
| **is_dir() を信用しない** | Kaggle の mount 構造で False を返すケースあり。`os.listdir` で brute force 探索が安全 |
| **dataset path は事前検索不可** | `kaggle datasets files <slug>` で見える dataset 内部構造と、attach 後の path は別。最初から候補探索 + diagnostic を入れるべき |
| **Kaggle status endpoint が長時間 500 を返すことがある** | Phase 11b 期間中ずっと 500。`kaggle kernels output` は別 endpoint で動く。`kaggle kernels list -m` も動く |
| **polling grep は `KernelWorkerStatus\.(...)` で prefix 限定** | API エラー文字列の `Internal Server Error` の `ERROR` で false positive を防ぐ |
| **Monitor tool は session が close されると止まる** | 完了通知が来るためには session を開けっぱなしにする必要 |
| **patch script で source が str か list かを確認** | NotebookEdit の cell source は str / list of strings どちらもありえる。string をループすると 1 文字ずつ iterate して壊れる |

---

## 限界

1. **N_test=1000 は 200 class に対して各 class 5 枚と少ない** — bootstrap CI で代替するが本当は 10+ /cls 欲しい
2. **single split** — k-fold で頑健性確認余地あり
3. **resize artifact** — 64→512 補間が学習データ分布と乖離 (SD は 512 native 想定)
4. **fused attention OFF** で SD 公式 inference と完全同一ではない (Phase 11a と同条件)
5. クロス dataset = 2 のみ。3rd dataset (Caltech / ImageNet1k subset) で更に強化したい

---

## 次の選択肢

| 候補 | 内容 |
|---|---|
| **Phase 11f クロスモダリティ総括** | Phase 10 (音響 4 ドメイン) + Phase 11a/b (画像 2 ドメイン) を統合した記事 / ポスター化 |
| Phase 11c | timestep dense grid で peak 周辺精密化 |
| Phase 11d | pool ablation (mean+std, adaptive) で頑健性 |
| Phase 11e | 512 native dataset (Caltech-101/256) で resize artifact 検証 |
| Phase 12 | 動画 SVD / 3D Shap-E で 3rd モダリティ (Kaggle attach 可能なモデル確認要) |

---

## 成果物

```
notebooks/phase11b_sd_tiny_imagenet.ipynb        # v3 完走 notebook
scratch/kaggle-phase11b-output/
  phase11b_results.json                          # メトリクス
  phase11b_preds.npz                             # per-example preds
  phase11b_heatmap.png                           # 9×8 grid
  z0_train.npy, z0_test.npy                      # VAE encoded latents (再利用可)
  run.py                                         # subprocess で走った script
```

### 関連コミット

```
77a81f5 fix: Phase 11b v3 — brute force path 探索 + SD load も auto discovery
2e77e34 fix: Phase 11b v2 — Tiny ImageNet attach path 自動探索 + diagnostic
4d6b344 feat: Phase 11b SD v1.5 U-Net stage × noise emergence (Tiny ImageNet 200)
```
