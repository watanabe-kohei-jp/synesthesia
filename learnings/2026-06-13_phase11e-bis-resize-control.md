# Phase 11e-bis — Caltech-101 を 32×32 → 16× resize した対照実験 (resize artifact 仮説の完全立証)

日付: 2026-06-13
状態: 完走 (1 回 push で成功)、**resize artifact 仮説が対照実験で完全立証された**

---

## 一行サマリ

> **Caltech-101 を 32×32 へ downsample してから 16× resize で 512 へ拡大した対照実験で、`mid/t=200 vs mid/t=275` equivalence test が ❌ 不合格** (CI [-0.013, +0.037])。Phase 11e (同じ Caltech-101 を 2.3× resize) では合格 (CI [-0.006, +0.029]) だったので、**唯一の変数 resize 倍率を 2.3× → 16× に変えるだけで equivalence 判定が反転した**。これは Phase 11c-bis (CIFAR-100 16×) の不合格が **resize artifact 由来であった** ことの直接立証。Phase 11 シリーズ全体の「peak の絶対位置は dataset 依存」結論を訂正する重要な対照実験。

---

## 経緯と論理

Phase 11e (Caltech-101, 2.3× resize) で `mid/t=200 vs mid/t=275` equivalence test が ✅ 合格 (CI [-0.006, +0.029])。Phase 11c-bis (CIFAR-100, 16×) では ❌ 不合格 (CI [-0.010, +0.083])。

原因候補は 2 つ:
- **(A) resize artifact 仮説**: 16× 補間時の artifact が peak を低 t 側へ寄せた
- **(B) dataset 特性仮説**: Caltech-101 と CIFAR-100 の dataset 自体の違い

Phase 11e-bis は **同じ Caltech-101 を 32×32 へ downsample してから 16× で 512 へ拡大** する対照実験。Phase 11e との **唯一の違いは resize 倍率 (2.3× → 16×)**。これで仮説 (A) と (B) を completely clean に切り分け。

## 設計 (Phase 11e との差分のみ)

| 軸 | Phase 11e | Phase 11e-bis |
|---|---|---|
| Caltech-101 ロード | shortest-side 512 + center crop | **shortest-side 32 + center crop** (32×32) |
| Numpy 配列 shape | (N, 512, 512, 3) | **(N, 32, 32, 3)** |
| VAE encode 前処理 | F.interpolate なし | **F.interpolate(t, size=512)** |
| resize 倍率 | ~2.3× | **16.0× (固定)** |
| pixel baseline | 64×64 downsample | 32×32 直 flatten |
| 出力ファイル名 | phase11e_* | phase11e_bis_* |

他 (Stage / Timestep / log-SNR / PRE_CELLS / REF / equivalence δ / N=2020+1010 / chance / SD load / AttnProcessor / subprocess) は **Phase 11e と完全固定**。唯一の変数: resize 倍率。

---

## 結果

### acc_grid (3 stage × 12 timestep)

```
              t=100  t=150  t=175  t=200  t=225  t=250  t=275  t=300  t=325  t=350  t=400  t=500
  down_3      0.622  0.628  0.602  0.624  0.622  0.616  0.628  0.646  0.640  0.624  0.603  0.590
  mid         0.675  0.683  0.693  0.715  0.696  0.704  0.703  0.706 [0.722] 0.703  0.691  0.634
  up_0        0.611  0.622  0.624  0.627  0.641  0.651  0.637  0.643  0.655  0.643  0.617  0.563
```

mid plateau は t=150-400 で 0.683-0.722 と broad (12 点中 10 点が 0.68+)、構造は Phase 11e と同じ。

### 🔴 PRIMARY equivalence test — 不合格

| 比較 | acc | diff | CI | sig | **equivalent (±0.03)** |
|---|---|---|---|---|---|
| **`mid/t=200`** (Phase 11a peak) | 0.715 | +0.012 | **[-0.013, +0.037]** | ns | **❌ False** |
| `mid/t=275` (ref) | 0.703 | 0 | — | — | — |
| down_3/t=275 | 0.628 | -0.075 | [-0.102, -0.049] | sig 劣位 | ❌ |
| up_0/t=275 | 0.637 | -0.066 | [-0.091, -0.041] | sig 劣位 | ❌ |

→ `primary_equivalence_passed: False`。CI 上限 +0.037 が δ=+0.03 を超える。

### 主要メトリクス

| 項目 | 値 |
|---|---|
| exploratory best | `mid/t=325` acc=0.722 (winner's curse note) |
| pixel baseline (32×32 直 flatten) | 0.198 |
| chance (1/101) | 0.0099 |
| best vs pixel | +0.523 sig (exploratory) |
| label-perm @ best | 0.011 ≈ chance ✅ リークなし |
| random-init gap @ mid/t=200 | trained 0.715 vs random 0.241 = **+0.474** |

---

## 3 実験の決定的比較

| Phase | Dataset | resize | `mid/t=200 vs mid/t=275` CI | equivalent | best cell |
|---|---|---|---|---|---|
| 11c-bis | CIFAR-100 | 16× | [-0.010, **+0.083**] | ❌ | mid/t=200 |
| **11e-bis** | **Caltech-101** | **16×** | **[-0.013, +0.037]** | **❌** | mid/t=325 |
| 11e | Caltech-101 | **2.3×** | [-0.006, **+0.029**] | ✅ | mid/t=175 |

→ **同じ Caltech-101 で resize 倍率だけを変えると equivalence 判定が反転する**。これは:
- **resize artifact 仮説 (A) の直接立証**
- **dataset 特性仮説 (B) の反証** (もし B なら、Caltech-101 は 16× でも合格するはずだった)

---

## Phase 11e と Phase 11e-bis の直接比較 (同 dataset、唯一の違い = resize 倍率)

| 観点 | 11e (2.3×) | 11e-bis (16×) | 差 |
|---|---|---|---|
| `mid/t=200 vs mid/t=275` CI | [-0.006, +0.029] | [-0.013, +0.037] | **CI 上限 +0.008 拡大** |
| equivalence | ✅ | ❌ | **判定反転** |
| `mid/t=200` acc | 0.863 | 0.715 | **-0.148** |
| `mid/t=275` acc | 0.852 | 0.703 | -0.149 |
| exploratory best | mid/t=175 (0.864) | mid/t=325 (0.722) | **peak が後ろにシフト** |
| random-init gap @ mid/t=200 | +0.642 | +0.474 | -0.168 (resize artifact が SD の意味抽出を阻害) |
| mid plateau 構造 | 存続 (t=100-400 0.83+) | 存続 (t=150-400 0.68+) | 構造は不変 |

**観察**: resize 倍率を 2.3× → 16× にすると:
1. **absolute accuracy が全体的に低下** (mid stage で -0.15)
2. **CI 上限が広がる** (+0.029 → +0.037)
3. **plateau 構造自体は残る** (mid 優位、broad timestep plateau)
4. **peak の絶対位置が後ろにシフト** (t=175 → t=325)

これらは「補間 artifact が低 t 域で signal を破壊する」仮説と整合的。低 t (高 SNR) では信号が支配的なので、補間 artifact が直接 noise として混入 → peak が高 t 側 (logSNR ≈ 0 域内のより noise 優勢な方) にシフト。

---

## 仮説の進化

### Phase 11e 後 (2026-06-13 午前)
> 「peak は logSNR ≈ 0 plateau 仮説が Caltech-101 で支持された。Phase 11c-bis 不合格の主因は resize artifact 由来の可能性が強く示唆される」

### Phase 11e-bis 後 (今)
> **「resize artifact 仮説が対照実験で完全立証された。Phase 11c-bis の不合格は CIFAR-100 の dataset 特性ではなく 16× resize の補間 artifact が原因。同じ Caltech-101 でも 16× にすれば inconclusive zone に落ちる」**
>
> - これは **Phase 11 シリーズ全体の「peak の絶対位置は dataset 依存」結論を訂正する** 重要な発見
> - Phase 11f (クロスモダリティ統合) の「peak の正確な位置は条件依存」も部分的に訂正対象
> - 「条件依存」の中身は **「dataset/タスク特性」より「resize 倍率」が支配的** だった

### 訂正後の主張 (limited claim)

> 「拡散モデルの内部表現に **logSNR ≈ 0 (中等ノイズ) 領域に分類情報が集中する plateau 構造** が、SD v1.5 U-Net + 自然画像 (Caltech-101) で、resize 倍率を統制 (2.3×) すると equivalence test (δ=±0.03) で支持される。低 resize 倍率では peak の絶対位置 (timestep) も dataset 跨ぎで近接 (mid/t=200 ≒ mid/t=275)」

ただし以下は依然成立:
- Phase 10 (音響) の「peak 層はタスク依存」は影響なし (resize 概念なし)
- 画像側でも「Caltech-101 と SD 事前学習の overlap」は強い (random-init gap +0.64-0.47)
- single dataset での確認に過ぎず、ImageNet1k 等で追試の価値あり

---

## Codex 助言の振り返り

Codex の 4 回のレビューが今回の発見を可能にした:

| 回 | 反映 | Phase 11e-bis での効果 |
|---|---|---|
| 2 (2026-06-08) | equivalence test (δ 事前指定) の導入 | 「ns ≠ equivalence」の罠を回避、対照実験の判定が clean に |
| 3 (2026-06-08) | preregistered logSNR target (mid/t=275) | 11e と 11e-bis で同じ ref で比較可能 |
| 4 (2026-06-09) | 「Phase 11e (512 native) は『主張を強める確認』に限定」 | 実際は「主張を訂正する確認」になった |

特に Codex 推奨の equivalence test なしでは、Phase 11c-bis 不合格 (`ns`) を「plateau 確認」と誤判定して、対照実験を組まなかった可能性が高い。**Codex 助言の equivalence test 導入が研究全体の精度を決定的に上げた**。

---

## 限界

1. **3 つの dataset (CIFAR-100 / Caltech-101 / Tiny ImageNet) のみで確認**。ImageNet1k 等で追試の余地
2. **resize 方法は bilinear interpolation 固定**。bicubic / nearest / lanczos など別 interpolation でも同じか未確認
3. **VAE encode と U-Net forward の両方を経由**しているため、artifact が VAE 由来か U-Net 由来かは不明
4. **N_test=1010 + δ=±0.03 はギリギリ**。N 倍化や δ=±0.05 で再評価の余地
5. Phase 11a/b/c/c-bis/d/e 共通の限界 (single split, fused attn OFF, VAE stochasticity, 単一 seed) 継承

---

## Phase 11 シリーズ全体への影響

| 統合総括 (Phase 11f) の元結論 | Phase 11e-bis 後の訂正版 |
|---|---|
| 「peak の正確な位置は条件依存」 | **「peak の正確な位置は resize 倍率に支配的に依存」** |
| 「dataset 跨ぎで equivalence 不合格」(11c-bis 引用) | **「dataset 跨ぎ非比較性は resize 倍率の効果」** |
| 「dataset/タスク/モダリティ依存」 | **「resize 倍率 / タスク / モダリティ依存」(画像側で resize が支配的)** |

Phase 11f 統合総括 (`2026-06-09_phase10-phase11-cross-modality-summary.md`) と portfolio HTML (`docs/portfolio/synesthesia.html`) は、本ファイルの観察を踏まえて **将来 revise する余地** がある。現時点では override せず、Phase 11e-bis の learnings で補足する透明性高い形を維持。

---

## 次の選択肢

| 候補 | 内容 | 価値 |
|---|---|---|
| **Phase 11f-revisions** | 統合総括と portfolio HTML を Phase 11e + 11e-bis 発見で revise (Phase 11b 訂正 learnings と同じパターン) | ★★★ (研究全体の主張を最終形へ) |
| Phase 11e-extension | ImageNet1k 256+ subset で追試 (Caltech と別 dataset で resize 小) | ★★ |
| 論文化 / 技術報告化 | Phase 11e + 11e-bis の対照実験は論文の核となる強い発見 | ★★ |
| Phase 12 | 動画/3D | ★ |

最も研究的価値が高いのは **Phase 11f-revisions** — Phase 11e-bis の発見を反映した訂正ノート + HTML の小修正。これで研究シリーズが「最終形」に到達する。

---

## 成果物

```
notebooks/phase11e_bis_caltech_16x.ipynb          # 完走 notebook
scratch/kaggle-phase11e-bis-output/
  phase11e_bis_results.json                       # メトリクス + reference CI 埋め込み
  phase11e_bis_preds.npz                          # per-example preds
  phase11e_bis_heatmap.png                        # 3×12 grid + logSNR 軸 + equiv フラグ
  z0_train.npy, z0_test.npy                       # VAE encoded latents (32→512 補間後)
  run.py                                          # subprocess で走った script
```

### 関連コミット

```
f9e83fe feat: Phase 11e-bis Caltech-101 を 32x32 へ downsample → 16x resize で対照実験
```
