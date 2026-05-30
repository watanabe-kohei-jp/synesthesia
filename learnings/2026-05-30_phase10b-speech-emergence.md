# Phase 10b — Speech Commands で L×t mini emergence map

日付: 2026-05-30
状態: 完走。**Phase 10 (ESC-50) で見えたパターンが Freesound 非依存データでも完全再現**

## 問い

Phase 10 ESC-50 で観測した
- L9-L11 plateau（peak は L10）
- t=0.2 微小 peak
- L15 で確実に落ちる

が Speech Commands v2（Freesound 非依存）でも保たれるか。

## 設計
- L = {4, 8, 10, 12, 15} × t = {0.0, 0.1, 0.2, 0.3, 0.5} = 25 セル mini-grid
- 35 語 balanced (train 50 / test 30 per class, chance = 1/35 = 0.029)
- 公式 `which_set` で speaker-disjoint split
- masked-mean（1秒孤立単語、有音先頭 frame のみ平均、9e 流用）
- DiT prompt empty、conditioner は ESC-50 と同一

## 結果

### grid (masked-mean, log-mel=0.374)

| L \ t | 0.0 | 0.1 | 0.2 | 0.3 | 0.5 |
|---|---|---|---|---|---|
| L4  | 0.390 | 0.398 | 0.406 | 0.385 | 0.267 |
| L8  | 0.501 | 0.541 | 0.548 | 0.534 | 0.453 |
| **L10** | 0.566 | 0.588 | **0.596** | 0.585 | 0.507 |
| L12 | 0.524 | 0.543 | 0.557 | 0.568 | 0.501 |
| L15 | 0.447 | 0.494 | 0.497 | 0.485 | 0.440 |

**observed best: L10 / t=0.2 = 0.596** — ESC-50 と同じ場所。

### paired bootstrap (vs L12/t0.2)

| 比較 | diff | 95% CI | 判定 |
|---|---|---|---|
| **L10/t0.2** − L12/t0.2 | +0.039 | [+0.016, +0.063] | **sig** |
| L8/t0.2  − L12/t0.2 | −0.009 | [−0.034, +0.016] | **ns** |
| **L15/t0.2** − L12/t0.2 | −0.060 | [−0.087, −0.033] | **sig** |
| L10/t0.2 − log-mel | +0.222 | [+0.186, +0.260] | **sig** |

### sanity
- label-permutation @ L10/t0.2 = 0.026（chance 0.029）→ probe リークなし
- L12/t0.2 = 0.557 → 9e の L12/t0.2 = 0.574 を概ね再現（差 −0.017、データ subset 差で説明可能）

---

## Phase 10 (ESC-50) との比較表

| 観察 | ESC-50 | Speech Commands | 一致 |
|---|---|---|---|
| observed best | **L10/t0.2 = 0.794** | **L10/t0.2 = 0.596** | ✅ 場所完全一致 |
| L15/t0.2 vs L12/t0.2 | −0.060 sig | −0.060 sig | ✅ 符号・大きさ一致 |
| L8/t0.2 vs L12/t0.2  | +0.007 ns | −0.009 ns | ✅ 両方 ns |
| L10/t0.2 vs L12/t0.2 | +0.052 sig | +0.039 sig | ✅ 両方で L10 peak が有意 |
| 中段 plateau | L8-L11 | L8-L12 | ✅ ほぼ同じ |
| t peak | t=0.2 微小 | t=0.2-0.3 微小 | ✅ ほぼ同じ（speech はやや右寄り）|
| log-mel との差 | +0.448 | +0.222 | ドメインで差はあるが両方圧倒 |
| label-permutation | chance 近傍 | chance 近傍 | ✅ |

### 解釈

**L10 という具体的な層位置が、データドメインを跨いで安定して peak になる**こと自体が重要。

これは:
- データ固有のショートカット（Freesound 由来の重複）では説明できない
- ノイズ加工された latent から DiT が「カテゴリ可読」表現を組み立てる場所が、**学習データの分布に依らず L10 付近に局在化している**ことを示唆
- アーキテクチャ的に DiT 16 層の中段（L10 ≈ 中央やや手前）で意味抽象化が最大になる、という現象が頑健

ただし「機序の説明は候補に留める」原則は Phase 9d/9e で確立済の通り維持:
- 「DiT の中央が意味理解の場所」と断定するには random-init 対照や別モデル/別タスクでの追試が必要
- 観察できたのは「L10 で線形可読性が最大」であり、「L10 で意味理解が起きている」ではない

---

## 限界

1. **timestep 解像度が粗い** (5点)。Phase 10 ESC-50 の 10 点に比べると t-peak の正確な位置はやや曖昧
2. **DiT のみ**。CLAP/speech SSL との比較は今回スキップ（焦点を L×t 再現性に絞った）。9e の CLAP=0.387, log-mel=0.374 とは概ね整合
3. **seed=0 単一**、bootstrap CI は test-set サンプル単位（fold 単位ではない、Speech は single split）
4. **35 語 balanced subset** で、フル 1700 word でない（chance 計算は word-balanced で 1/35 で正確）

---

## 次の選択肢

- **Phase 11 (SD 横展開)**: 同方法論を画像 Stable Diffusion へ。本 10/10b でドメインを跨いだ L×t の頑健性が確認できたので、横展開する価値が増した
- **Phase 10c**: 別データ（環境音 SCEED / FSD50K 等）でさらに sanity を厚くする
- **論文調 5 残課題** (Phase 9d/9e から繰越): CLAP 前処理 ablation, speech SSL 上限参照, paired bootstrap n=10000, McNemar, probe seed/C sweep
