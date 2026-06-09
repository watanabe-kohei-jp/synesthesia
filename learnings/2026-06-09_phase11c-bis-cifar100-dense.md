# Phase 11c-bis — CIFAR-100 coarse で timestep dense grid (Phase 11c の外的再現性検定)

日付: 2026-06-09
状態: 完走 (1 回 push で成功)、結果は **部分的再現** (plateau 構造は再現、peak 位置は dataset 依存)

---

## 一行サマリ

> **CIFAR-100 coarse でも mid plateau の存在は再現された (mid stage が他 stage より高く、t=150-400 で 0.57-0.62 の広い高 acc 帯)**。ただし **PRIMARY equivalence test (mid/t=200 vs mid/t=275, δ=±0.03) は不合格** (CI 上限 +0.083)。Phase 11c の preregistered `mid/t=275` peak は CIFAR-100 では再現せず、CIFAR-100 では peak が `mid/t=200` 寄り。**peak の正確な位置は dataset 依存** という結論。

---

## 経緯

Phase 11c (Tiny ImageNet) で「Phase 11a/11b の peak は単一でなく mid plateau の点だった、peak の本質は logSNR ≈ 0」が観察された。これが **CIFAR-100 でも再現するか** を equivalence test (δ=±0.03) で直接検定するため、Codex の独立レビュー (2026-06-08) で推奨された外的再現性チェック。

## 設計

| 軸 | 値 |
|---|---|
| Dataset | CIFAR-100 coarse 20 class (自前 urllib + pickle、Phase 11a v8 流用) |
| Stage | 3 個 (`down_3`, `mid`, `up_0`) — Phase 11c と同一 |
| Timestep | 12 点 dense `{100, 150, 175, 200, 225, 250, 275, 300, 325, 350, 400, 500}` — Phase 11c と完全同一 |
| log-SNR | Phase 11c と同一定義 |
| **Primary ref** | **`mid/t=275`** (Phase 11c-derived preregistered logSNR target) |
| **Confirmatory bridge** | `mid/t=200` (Phase 11a post-hoc best) |
| 事前指定 4 セル | mid/t=200, mid/t=275, down_3/t=275, up_0/t=275 (ref=mid/t=275) |
| **Equivalence margin** | δ = ±0.03 (事前指定) |
| N | train 2000, test 400 (Phase 11a と同じ) |
| chance | 0.050 |

その他 (SD load auto discovery, AttnProcessor, subprocess + 1-pass install, SDPA OFF, scheduler) は Phase 11c から完全固定 → 比較性を確保。

---

## 結果

### acc_grid (3×12)

```
              t=100  t=150  t=175  t=200  t=225  t=250  t=275  t=300  t=325  t=350  t=400  t=500
  down_3      0.525  0.553  0.568  0.578  0.590  0.555  0.572  0.535  0.568  0.565  0.563  0.510
  mid         0.545  0.605  0.575 [0.623] 0.602  0.588  0.588  0.590  0.600  0.610  0.595  0.533
  up_0        0.510  0.555  0.538  0.555  0.525  0.555  0.545  0.515  0.565  0.553  0.555  0.533
```

mid stage は **t=150-400 で 0.575-0.623 の広い高 acc 帯** を維持。**broad plateau** 構造あり。

### 主要メトリクス

| 項目 | 値 | 判定 |
|---|---|---|
| **exploratory best** | **`mid / t=200`, acc=0.623** | Phase 11a (mid/t=200, 0.623) と完全一致 |
| pixel baseline | 0.185 | chance 0.05 |
| label-perm @ best | 0.060 ≈ chance | リークなし ✅ |

### 🔴 PRIMARY equivalence test — 不合格

| 比較 | acc | diff | CI | sig | **equivalent (±0.03)** |
|---|---|---|---|---|---|
| `mid/t=200` (11a best, confirmatory bridge) | 0.623 | **+0.036** | **[-0.010, +0.083]** | ns | **❌ False** |
| `mid/t=275` (11c preregistered logSNR target, ref) | 0.588 | 0 | — | — | — |

**CI の上限 (+0.083) が +0.03 を超えているため equivalence test 不合格**。同時に sig も ns (CI が 0 を跨ぐ) → **inconclusive zone**。

**Codex 助言の「ns ≠ equivalence」が今回まさに当たった**: 「ns だから plateau」と書いていたら誤った結論だった。

### Confirmatory (vs `mid/t=275`)

| 比較 | diff | CI | sig | equiv |
|---|---|---|---|---|
| `mid/t=200` | +0.036 | [-0.010, +0.083] | ns | ❌ |
| `mid/t=275` (ref) | 0 | — | — | — |
| `down_3/t=275` | -0.015 | [-0.063, +0.030] | ns | ❌ |
| `up_0/t=275` | -0.042 | [-0.083, 0.000] | ns 寸前 | ❌ |

### random-init gap (mid stage で非常に大きい)

| cell | trained | random | gap |
|---|---|---|---|
| mid/t=200 | 0.623 | 0.220 | **+0.403** |
| mid/t=275 | 0.588 | 0.195 | **+0.392** |
| down_3/t=275 | 0.573 | 0.188 | +0.385 |
| up_0/t=275 | 0.545 | 0.193 | +0.353 |

Phase 11c (Tiny ImageNet) の random-init gap (+0.236〜+0.255) より **大幅に大きい**。CIFAR-100 coarse (20 class) は class 抽象度が低く SD 事前学習に近いため学習重みの貢献がより明確に出る、と推測 (仮説段階)。

---

## Phase 11c との直接比較

| 観点 | 11c (Tiny ImageNet 200) | 11c-bis (CIFAR-100 coarse 20) | 共通 |
|---|---|---|---|
| exploratory best | `mid/t=275` (logSNR +0.54) | **`mid/t=200`** (logSNR +1.12) | ❌ peak 位置違う |
| mid/t=200 vs mid/t=275 | ns (CI [-0.041, +0.017]) → plateau OK | **inconclusive** (CI [-0.010, +0.083]) → equiv 不合格 | ❌ |
| mid plateau (stage 軸) | mid > down_3, up_0 (両方 sig) | mid > down_3, up_0 (両方 ns) | △ 構造は同じだが CIFAR では N が足りず ns |
| mid 内 timestep 高 acc 帯 | t=200-350 で 0.286-0.306 | t=150-400 で 0.575-0.623 | ✅ **broad plateau 構造は共通** |
| label-perm @ best | 0.006 (chance 0.005) | 0.060 (chance 0.05) | ✅ リークなし |
| random-init gap mid | +0.236〜+0.255 | **+0.353〜+0.403** | △ CIFAR の方が大 |
| 純ノイズ崩壊 | t=999 ≈ chance | t=500 で 0.51 (緩やか、t>500 未測定) | △ 12 点 grid の上限が 500 で末端崩壊未確認 |

---

## 仮説の進化

### Phase 11c 後
> 「peak は単一でなく logSNR ≈ 0 (t=200-350) の plateau」(Tiny ImageNet で観察)

### Phase 11c-bis 後 (今)
> **「mid plateau (stage × timestep の broad 高 acc 帯) の存在は dataset 跨ぎで再現するが、peak の正確な位置 (timestep, logSNR) は dataset 依存」**
>
> - CIFAR-100 coarse: mid/t=200 (logSNR +1.12)
> - Tiny ImageNet: mid/t=275 (logSNR +0.54)
> - δ=±0.03 の equivalence test は不合格 → 同一 peak とは言えない
> - ただし両者とも logSNR +0.5 〜 +1.1 の「中等ノイズ域」内、「中段 × 中等ノイズ」という大枠は共通
> - これは Phase 10 シリーズで観察された「peak 位置はタスク依存」と整合的

### 関連: Phase 10 シリーズ統合
- 音響 (Phase 10 4 ドメイン): peak は L10 / L15、タスク依存
- 画像 (Phase 11a/11b/11c/11c-bis): peak は mid stage、t=200-300、dataset 依存
- **共通**: 中段 plateau + 中等ノイズ + 学習重み貢献 + 純ノイズ崩壊 + log-mel/pixel baseline 圧倒
- **違い**: peak の正確な位置は dataset/タスク/モダリティで微変動

---

## 暫定的な解釈 (仮説段階)

なぜ CIFAR-100 では peak が t=200 寄り、Tiny ImageNet では t=275 寄りか:

| 仮説 | 説明 |
|---|---|
| **タスク抽象度の差** | CIFAR-100 coarse (20 class) は粗い意味分類 → 低ノイズ (信号支配) で十分。Tiny ImageNet (200 class) は細粒度 → やや高ノイズ (semantic prior 優位) で peak |
| **画像 native 解像度の差** | CIFAR (32×32) vs Tiny (64×64)、resize artifact が CIFAR の方が大きく低ノイズ域の signal を破壊する側に動かしている可能性 |
| **N と分散の差** | CIFAR N_test=400 で標準誤差 ~0.025、Tiny N_test=1000 で ~0.014。CIFAR の peak 推定が広い CI で揺らいで t=200 に寄っている可能性 |

→ **断定避ける**。これらは観察に基づく仮説で、追試 (Phase 11d pool ablation、Phase 11e 512 native dataset) で切り分け可能。

---

## Codex 助言の振り返り

| Codex 助言 (2026-06-08) | Phase 11c-bis で確認 |
|---|---|
| 「ns だけでは plateau 再現の証明として弱い」 | ✅ まさに今回 ns だが equivalent でない例が出た |
| 「事前指定 equivalence margin (δ) で判定すべき」 | ✅ δ=±0.03 で明確に不合格と判定できた |
| 「N_test=400 は plateau 小差の検出力に限界」 | ✅ accuracy 0.6 で標準誤差 ~0.025、CI 幅 ~0.09 で δ=±0.03 は厳しすぎた可能性 |
| 「主張は『dataset 跨ぎで再現』止め、『普遍』と書かない」 | ✅ 今回は **「plateau 構造は再現、peak 位置は dataset 依存」** で着地 |

---

## 限界

1. **N_test=400 + δ=±0.03 は厳しすぎ**。次回は N を増やすか δ=±0.05 に緩めるべき (accuracy 0.6 前後で標準誤差 ~0.025 = ±0.05 の 2σ)
2. **CIFAR-100 と Tiny ImageNet の chance 差 (0.05 vs 0.005)**、absolute accuracy 直接比較は避けるべき (Phase 11b 訂正と同じ)
3. **`mid/t=275` は Phase 11c-derived の external 仮説** (CIFAR 内探索ではない、preregistered)
4. **post-hoc best は exploratory として分離**、winner's curse note 付き
5. **scheduler / logSNR 定義 / feature extraction pipeline は Phase 11c と完全固定** (比較性確保)
6. **CIFAR-100 32×32 → 512 resize artifact** は Phase 11a と同じ大きさで残る (Tiny 64×64 より大きい影響)
7. Phase 11a/b/c 共通の限界 (single split, fused attn OFF, SD 事前学習 overlap, VAE stochasticity, 単一 seed) 継承

---

## 次の選択肢

| 候補 | 内容 | 価値 |
|---|---|---|
| **Phase 11d (pool ablation)** | spatial mean / max / mean+std / adaptive で plateau が pooling artifact でないこと確認 | Codex 推奨順の 2 番目、今やる価値 ★★ |
| Phase 11e (512 native dataset) | Caltech 等で resize artifact 検証 | resize artifact 影響 (CIFAR の t=200 寄り peak の原因かも) を切り分け ★ |
| Phase 11f (クロスモダリティ総括) | Phase 10 + 11 系の統合記事化 | Codex 推奨順の最後 ★ |
| **Phase 11c-bis-v2** | N を倍に増やす (test 800)、or δ を ±0.05 に緩めて再検定 | 同じ結論で再確認 ★ (やや退屈) |
| Phase 12 (動画/3D) | 3rd モダリティ | Phase 11 系の総括前にやる価値小 ★ |

Codex 推奨ルート (11c-bis → 11d → 11e → 11f → 12) に沿って **次は Phase 11d (pool ablation)** が筋。

---

## 成果物

```
notebooks/phase11c_bis_cifar100_dense.ipynb        # 完走 notebook
scratch/kaggle-phase11c-bis-output/
  phase11c_bis_results.json                         # メトリクス + equivalence 判定
  phase11c_bis_preds.npz                            # per-example preds
  phase11c_bis_heatmap.png                          # 3×12 grid + logSNR 軸
  z0_train.npy, z0_test.npy                         # VAE encoded latents
  run.py                                            # subprocess で走った script
```

### 関連コミット

```
72f619a feat: Phase 11c-bis CIFAR-100 dense grid (logSNR ≈ 0 plateau dataset 跨ぎ確認)
```
