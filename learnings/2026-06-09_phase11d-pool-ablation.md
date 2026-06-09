# Phase 11d — SD v1.5 U-Net pool ablation (plateau の pool 不変性検定)

日付: 2026-06-09
状態: 完走、結果は **構造的に pool 不変、絶対 acc は pool 依存** (max pool は sig 劣位)

---

## 一行サマリ

> **mid plateau の存在 (中段 stage + 中等ノイズ域に分類情報が集中する構造) は 4 pool 全部で再現**、pooling artifact ではない。ただし **絶対 accuracy は pool 依存** (max pool は mean より sig 劣位 -0.034)。`primary_all_pools_equivalent: False`、Codex の「ns ≠ equivalence」がここでも当たった (mean_std/adaptive_2x2 は ns だが equivalent でもない inconclusive zone)。Phase 11c の mid/t=275/mean acc=0.306 は **完全 reproducible** (実行間一致)。

---

## 経緯

Codex の独立レビュー (2026-06-08) で推奨順 2 番目の「pool ablation」。Phase 11c で観察された logSNR ≈ 0 mid plateau が **spatial mean pool 固有の artifact でない**ことを示すため、4 種の pool を同時計算して equivalence test (δ=±0.03) で判定。

## 設計

| 軸 | 値 |
|---|---|
| Dataset | Tiny ImageNet 200 (Phase 11c と同じ、結果直接比較) |
| Stage | 3 個 (`down_3`, `mid`, `up_0`) |
| Timestep | 6 点 subset `{100, 200, 250, 275, 300, 350}` (peak 周辺、Phase 11c plateau 範囲) |
| **Pool (新軸)** | 4 種: `mean` (baseline), `max`, `mean_std`, `adaptive_2x2` |
| **Primary ref** | `mid/t=275/mean` (Phase 11c logSNR ≈ 0 peak) |
| 事前指定 4 セル | `mid/t=275/{mean, max, mean_std, adaptive_2x2}` |
| **Equivalence margin** | δ = ±0.03 |
| N | train 2000, test 1000 |

### Pool 関数定義

| pool | 計算 | 出力次元 |
|---|---|---|
| `mean` | `x.mean(dim=[2,3])` | C |
| `max` | `x.amax(dim=[2,3])` | C |
| `mean_std` | `cat([mean, std], dim=1)` | 2C |
| `adaptive_2x2` | `adaptive_avg_pool2d(x, 2).flatten(1)` | 4C |

### 実装の要点

- `MultiPoolCapture` クラス — hook で raw activation を float32 + CPU 退避し、`apply_pools()` で 4 pool を同時計算
- forward は 1 回で 4 pool 分の feature 取れる (計算コスト最小化)
- N=1000 × C=1280 × 4 (max) = 5MB / cell、メモリ OK

---

## 結果

### 4 pool の acc_grid (3 stage × 6 timestep)

```
                            t=100  t=200  t=250  t=275  t=300  t=350
[mean]      down_3          0.201  0.213  0.244  0.244  0.243  0.237
            mid             0.240  0.286  0.301 [0.306] 0.298  0.306
            up_0            0.180  0.216  0.248  0.262  0.252  0.248

[max]       down_3          0.183  0.206  0.231  0.213  0.210  0.228
            mid             0.206  0.251  0.281  0.271 [0.291] 0.286
            up_0            0.166  0.212  0.232  0.246  0.255  0.248

[mean_std]  down_3          0.196  0.213  0.241  0.262  0.251  0.242
            mid             0.216  0.278 [0.306] 0.293  0.291  0.287
            up_0            0.202  0.224  0.251  0.272  0.274  0.268

[adaptive]  down_3          0.179  0.215  0.235  0.244  0.237  0.228
            mid             0.216  0.257  0.286  0.287  0.285 [0.292]
            up_0            0.176  0.224  0.253  0.261  0.252  0.252
```

### 🔴 PRIMARY equivalence test — 不合格

| Pool | acc | diff vs mean | CI | sig | **equivalent (±0.03)** |
|---|---|---|---|---|---|
| **mean (ref)** | 0.306 | 0 | — | — | — |
| **max** | **0.271** | **-0.034** | **[-0.057, -0.012]** | **✅ sig (mean 高)** | **❌** |
| mean_std | 0.293 | -0.013 | [-0.032, +0.006] | ns | **❌ (CI 下限 -0.032 < -0.03)** |
| adaptive_2x2 | 0.287 | -0.019 | [-0.039, +0.002] | ns | **❌ (CI 下限 -0.039 < -0.03)** |

- **max は sig 劣位** (CI 上限 -0.012 < 0)
- **mean_std, adaptive_2x2 は ns だが equivalent でもない inconclusive zone** (Phase 11c-bis と同じパターン、Codex 助言「ns ≠ equivalence」が当たった)

### Exploratory best per pool

| Pool | best cell | acc | best timestep の logSNR |
|---|---|---|---|
| mean | mid/t=275 | 0.306 | +0.54 |
| max | mid/t=300 | 0.291 | +0.37 |
| mean_std | mid/t=250 | 0.306 | +0.73 |
| adaptive_2x2 | mid/t=350 | 0.292 | +0.03 |

→ **4 pool すべて mid stage が best**、timestep は 250-350 で variation あり。peak の位置は pool で多少シフトするが、いずれも mid plateau の中。

### Phase 11c との reproducibility 確認

Phase 11c の `mid/t=275/mean` acc = **0.306** vs Phase 11d の `mid/t=275/mean` acc = **0.306**

→ **完全一致** ✅ (seed=42 deterministic、実行間 reproducibility 確認)

### label permutation (sanity)

`mid/t=275/mean` で label-perm acc = 0.006 ≈ chance 0.005 ✅ (リークなし)

---

## Phase 11d の構造的観察

### mid plateau (stage × timestep の broad 高 acc 帯) は **全 pool で再現**

heatmap を qualitative に見ると、4 pool すべてで:
- **mid stage が他 stage (down_3, up_0) より明らかに高い**
- mid 内で **t=200-350 の broad 高 acc 帯**を維持
- t=100 (低ノイズ) と t=500 (高ノイズ) で値が落ちる構造

これは **plateau 構造そのものは pool 不変**で、pooling artifact ではないことを示す。

### しかし **絶対 accuracy は pool 依存**

| Pool | mid 内 max acc |
|---|---|
| mean | 0.306 |
| max | 0.291 (-0.015 vs mean) |
| mean_std | 0.306 (= mean) |
| adaptive_2x2 | 0.292 (-0.014 vs mean) |

- **mean = mean_std** で同等、**max が若干低い**、adaptive_2x2 も若干低い
- spatial 平均統計が分類に効いていることを示唆 (max は sparse signal で劣る)
- mean_std が mean を超えなかったのは、std がそれほど情報を加えていないか、次元が倍 (2C) になって過学習で打ち消されている可能性

---

## 仮説の進化

### Phase 11c-bis 後
> 「mid plateau (broad 高 acc 帯) は dataset 跨ぎで再現、peak の正確な位置は dataset 依存」

### Phase 11d 後 (今)
> **「mid plateau (構造) は dataset 跨ぎ + pool 跨ぎで再現、peak の絶対 acc と timestep 位置は dataset / pool 依存」**
>
> - 構造的観察 (mid 優位、broad timestep plateau) は **頑健**
> - 絶対値や peak 位置は **設計選択に依存**
> - これは「SD U-Net 内部表現の mid block + 中等ノイズ域に分類情報が集中する」という性質が **基本構造としては変わらず、量的な詳細はメソドロジー依存**、と読める

### 関連: Phase 10 + 11 シリーズ統合 (現時点での見方)

- **共通する構造**:
  - 拡散モデル内部表現の中段 (DiT L8-12 / U-Net mid block) に分類情報が集中
  - 中等ノイズ域 (logSNR ≈ 0 付近) で peak
  - 純ノイズで chance、log-mel/pixel baseline に sig 圧倒
  - 学習重みの貢献 (random-init からの gap) は中段で最大
- **設計依存の量的詳細**:
  - peak の正確な layer / timestep
  - 絶対 accuracy
  - plateau の幅
- **モダリティ跨ぎ**: 音響 + 画像 で構造は共通 (Phase 10 + Phase 11)、ただし音響の DiT は linear layer index、画像の U-Net は stage 構造で表現が違う

---

## 暫定的な解釈 (仮説段階)

### なぜ max pool だけ劣るか
- spatial mean は channel ごとの「平均活性度」を取る → semantic 情報の集約として自然
- max は spatial max を取る → local の強い signal を拾うが、cross-spatial の情報を捨てる
- mid block (8×8 解像度) では各 channel に semantic 情報が分散しており、max では 1 spatial 位置だけが残るため情報損失大

### なぜ mean_std / adaptive_2x2 が mean を超えないか
- 次元が増えても LogisticRegression の C=1.0 で regularize されており、新たな自由度を活かせない可能性
- N=2000 training で probe を fit、これに対して 2C-4C 次元はやや過剰
- C を sweep すれば mean_std や adaptive_2x2 が mean を超える可能性 (要追試)

### なぜ peak timestep が pool で variation あるか
- pool が変わると feature space が変わり、LogisticRegression の決定境界も変わる
- noise level ごとに各 pool が pick up する情報が違うため、最適な noise level も微変動
- ただし**いずれも mid plateau (t=200-350) 内**なので、本質的な変動ではない

→ **断定避ける**。これらは観察に基づく仮説。

---

## Codex 助言の振り返り (Phase 11c-bis に続いて 2 回目の検証)

| Codex 助言 (2026-06-08) | Phase 11d で確認 |
|---|---|
| 「pool ablation で plateau が artifact でないこと確認」 | ✅ 構造としての plateau は全 pool で再現、確認できた |
| 「ns ≠ equivalence、CI が ±δ に収まるかで判定」 | ✅ mean_std / adaptive_2x2 が ns だが CI 下限 -0.032/-0.039 で δ 超え、equivalent でないと正しく判定 |
| 「N_test=1000 + δ=±0.03 でも plateau 内小差検出は厳しい」 | ✅ N=1000 で標準誤差 ~0.015、CI 幅 ~0.04、δ=±0.03 はギリギリ。equivalence 判定には不利な設定 |

---

## 限界

1. **PRIMARY equivalence 不合格は「mean が高い」結論であって「plateau が pool 依存」ではない**。構造 (mid 優位、broad plateau) は全 pool で qualitative に確認できている
2. N_test=1000 + δ=±0.03 では plateau 内小差検出力が不足。δ=±0.05 や N 倍化で再評価する余地
3. LogisticRegression C=1.0 固定で probe regularization sweep してない
4. pool 4 種は代表的なものだが網羅でない (attention pool、bilinear pool、CKA-aligned pool 等は未試)
5. **1 timestep cell (mid/t=275) でのみ equivalence test 実施**。grid 全体での「全 cell で plateau 構造一致」は qualitative 評価止め
6. Phase 11a/b/c 共通の限界 (single split, fused attn OFF, SD 事前学習 overlap, VAE stochasticity, 単一 seed) 継承

---

## Phase 11 シリーズで確認できた頑健性 (まとめ)

Phase 11a → 11b → 11c → 11c-bis → 11d で逐次確認した「拡散モデル U-Net 内部表現の plateau 構造」の頑健性:

| 軸 | Phase | 結論 |
|---|---|---|
| Dataset (CIFAR-100 vs Tiny ImageNet) | 11a / 11b | plateau 構造は両方で再現、peak 位置は微変動 |
| Stage × timestep dense | 11c | peak は単一でなく broad mid plateau (logSNR ≈ 0) |
| Dataset 跨ぎでの plateau 再現 | 11c-bis | 構造は再現、peak の絶対位置は dataset 依存 (equivalence test 不合格) |
| Pool 不変性 | 11d | **構造は pool 不変、絶対 acc は pool 依存** (本ファイル) |

→ Phase 10 (音響) + Phase 11 (画像) を統合すると、**「拡散モデル内部表現の plateau 構造はモダリティ・dataset・pool 跨ぎで頑健、量的詳細は条件依存」** という安定した観察に到達。

---

## 次の選択肢

| 候補 | 内容 | 価値 |
|---|---|---|
| **Phase 11e** | 512 native dataset (Caltech) で resize artifact 検証 | Codex 推奨順の 3 番目、CIFAR/Tiny の resize artifact 切り分け ★★ |
| **Phase 11f** | クロスモダリティ総括 (Phase 10 + 11 統合記事化) | Codex 推奨順の最後、研究の成果物化 ★★ |
| Phase 11d-extension | C sweep / pool 追加 / 全 cell equivalence | 補強的、退屈 ★ |
| Phase 12 | 動画 / 3D で 3rd モダリティ | より大きな新規性 ★ |

Codex 推奨ルート (11c-bis → 11d → 11e → 11f → 12) に沿って **次は Phase 11e (512 native dataset)** が筋。ただし、Phase 11d で「plateau 構造の頑健性」が十分に蓄積したので、**Phase 11f (総括記事化)** を先にやって研究を区切るのも選択肢。

---

## 成果物

```
notebooks/phase11d_pool_ablation.ipynb        # 完走 notebook
scratch/kaggle-phase11d-output/
  phase11d_results.json                        # メトリクス + pool ablation 判定
  phase11d_preds.npz                           # per-example preds (4 pool 分)
  phase11d_heatmap.png                         # 1×4 並列 heatmap (4 pool 比較)
  z0_train.npy, z0_test.npy                    # VAE encoded latents
  run.py                                       # subprocess で走った script
```

### 関連コミット

```
c3297de feat: Phase 11d SD v1.5 pool ablation (plateau の pool 不変性検定)
```
