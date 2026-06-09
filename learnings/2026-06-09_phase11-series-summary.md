# Phase 11 シリーズ総括 — SD v1.5 U-Net 内部表現の画像研究 (監査ログ)

日付: 2026-06-09
状態: シリーズ完結 (PR #33-#37 全 merged)
役割: **画像研究の監査ログ**。主張の本体・境界線は `2026-06-09_phase10-phase11-cross-modality-summary.md` に委ね、本ファイルは「画像側で何を確認したか」の技術的記録に限定する。

---

## 一行サマリ

> 画像 SD v1.5 U-Net の **mid plateau 構造** は、Phase 11 内で検証した条件の範囲 (CIFAR-100 coarse / Tiny ImageNet 200 / 4 種 pool) で再現的に観察された。**peak の正確な位置 (timestep)** と **絶対 accuracy** は条件依存だった。

---

## やったこと (時系列)

| Phase | データ | 主な検証 | PR | 主要発見 |
|---|---|---|---|---|
| 11a | CIFAR-100 coarse 20 | 9 stage × 8 timestep grid、4 事前指定セル | #33 | mid/t=200 acc=0.623、中段 plateau 確認、v1-v8 で Kaggle 環境制約克服 |
| 11b | Tiny ImageNet 200 | 同設計、別 dataset | #34 | mid/t=300 acc=0.298、中段 plateau **dataset 跨ぎで再現**、Kaggle Dataset attach の path 新仕様発見 |
| 11b-訂正 | (Codex review 反映) | 主張トーン訂正 | #35 (同梱) | 「dataset 跨ぎで普遍」→「自然画像物体分類タスク内での cross-dataset replication」、equivalence test 導入の必要性発見 |
| 11c | Tiny ImageNet 200 | 3 stage × 12 timestep dense + log-SNR 軸 | #35 | mid/t=275 acc=0.306、confirmatory `mid/t=200 vs mid/t=300` ns で **peak は単一でなく mid plateau (logSNR ≈ 0)** と直接示された |
| 11c-bis | CIFAR-100 coarse 20 | dense grid + **equivalence test (δ=±0.03)** | #36 | PRIMARY equiv 不合格 (CI [-0.010, +0.083])、**peak の絶対位置は dataset 依存** と判明。Codex 助言「ns ≠ equivalence」が当たった |
| 11d | Tiny ImageNet 200 | 4 pool (mean/max/mean_std/adaptive_2x2) ablation | #37 | 構造 (mid 優位 + broad timestep plateau) は **4 pool 全部で再現**、絶対 acc は pool 依存 (max は -0.034 sig 劣位) |

## 主張の修正履歴

### Phase 11a 開始時 (2026-06-04)
> 「SD U-Net の mid block + 中等ノイズで peak、CIFAR-100 で確認」

### Phase 11b 後 (2026-06-08)
> 「mid plateau は CIFAR-100 と Tiny ImageNet で再現」(11b 直後は「普遍」と書いてしまった → Codex 助言で訂正)

### Phase 11b 訂正後 (2026-06-08、Codex review #1)
> 「自然画像物体分類タスク内での cross-dataset replication」止め、「普遍」と書かない。`best vs pixel` には winner's curse note、chance 倍率比較は記述しない、equivalence test を次回導入

### Phase 11c 後 (2026-06-08)
> 「peak は単一でなく logSNR ≈ 0 (t=200-350) の mid plateau」(confirmatory `mid/t=200 vs mid/t=300` ns で直接示された)

### Phase 11c-bis 後 (2026-06-09)
> 「peak の絶対位置は dataset 依存」(equivalence test 不合格、CIFAR-100 は mid/t=200、Tiny ImageNet は mid/t=275)

### Phase 11d 後 (今、2026-06-09)
> **「構造 (mid 優位、broad timestep plateau) は pool 不変、絶対 accuracy は pool 依存」**。`primary_all_pools_equivalent: False` だが構造的観察は 4 pool 全部で再現。

→ Phase 11 を通じて主張は段階的に **強い断定 → 限定付き観察** に収束した。

## 検証手法の発展

| 手法 | 導入 Phase | 何を明らかにしたか |
|---|---|---|
| 9×8 grid + 事前指定 4 セル + paired bootstrap | 11a | mid stage が他 stage より高い、winner's curse 注意 |
| Kaggle Dataset attach (SD weights) | 11a v8 | HF 経由 DL を回避、ネット遅延問題解消 |
| subprocess + 1-pass install + verify assert (4 点セット) | 11a v6-v7 | Kaggle CLI papermill の kernel restart 不能を回避 |
| Monitor tool で polling | 11b 以降 | 自発報告のため (Bash `run_in_background` だと user input まで通知届かない) |
| 3 stage × 12 timestep dense + log-SNR 軸 | 11c | peak が単一でなく plateau であることを直接示した |
| **Equivalence test (δ 事前指定)** | **11c-bis** | **「ns ≠ equivalence」の罠を回避**、CI が ±δ に収まるかで判定 |
| Confirmatory bridge + preregistered logSNR target | 11c-bis | Phase 11c-derived の external 仮説と過去 best のブリッジ |
| MultiPoolCapture (4 pool 同時計算) | 11d | forward 1 回で 4 pool feature、計算コスト最小化 |

## 統合総括への引き渡し

主張の本体・境界線は `2026-06-09_phase10-phase11-cross-modality-summary.md` に委ねる。本ファイルからの引き渡し材料:

- **画像側で確認できたこと**: mid plateau (構造) は CIFAR-100 / Tiny ImageNet / 4 pool 跨ぎで qualitative に再現
- **画像側で確認できなかったこと**: peak の絶対位置の dataset 跨ぎ equivalence (11c-bis で不合格)、4 pool 全部の equivalence (11d で不合格)
- **画像側の量的詳細**:
  - CIFAR-100 coarse: mid/t=200 acc=0.623 (chance 0.05)、random-init gap +0.403
  - Tiny ImageNet 200: mid/t=275 acc=0.306 (chance 0.005)、random-init gap +0.255
- **手法的に確立できたこと**: equivalence test (δ 事前指定)、subprocess + 1-pass install、Monitor 自発報告

---

## 関連 PR・コミット (画像シリーズ)

```
77d541b feat: Phase 11d SD v1.5 pool ablation (plateau 構造は pool 不変、絶対 acc は pool 依存) (#37)
92b4bd3 feat: Phase 11c-bis CIFAR-100 dense — peak は dataset 依存、plateau 構造のみ再現 (#36)
aaedab0 feat: Phase 11c SD v1.5 timestep dense + Phase 11b revisions (#35)
c8a8f4b feat: Phase 11b SD v1.5 stage × noise emergence (Tiny ImageNet 200) (#34)
5179d76 feat: Phase 11a SD v1.5 stage × noise emergence (#33)
```

### 個別 learnings

- `2026-06-04_phase11a-sd-emergence.md` (CIFAR-100 coarse 初回、v1-v8 試行錯誤)
- `2026-06-08_phase11b-sd-tiny-imagenet.md` (Tiny ImageNet 200、Kaggle Dataset attach 新仕様)
- `2026-06-08_phase11b-codex-review-revisions.md` (主張トーン訂正、equivalence test 導入の動機)
- `2026-06-08_phase11c-timestep-dense.md` (peak が plateau の点と判明)
- `2026-06-09_phase11c-bis-cifar100-dense.md` (equivalence 不合格、peak は dataset 依存)
- `2026-06-09_phase11d-pool-ablation.md` (構造は pool 不変、絶対 acc は pool 依存)
- `2026-06-09_phase11-series-summary.md` (本ファイル、画像研究の監査ログ)
