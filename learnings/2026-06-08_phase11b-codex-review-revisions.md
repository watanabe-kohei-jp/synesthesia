# Phase 11b — Codex レビュー後の主張トーン訂正

日付: 2026-06-08
状態: 訂正ノート（既 merge 済 `2026-06-08_phase11b-sd-tiny-imagenet.md` の修正履歴）

---

## 経緯

Phase 11b 完走後、Codex に独立レビューを依頼（2026-06-08）。下記の指摘を受けたので、`2026-06-08_phase11b-sd-tiny-imagenet.md` および `PR #34` の主張トーンを **後付けで訂正・補強** する。原 learnings は上書きせず、本ファイルで修正履歴を透明化する。

---

## Codex 指摘と訂正

### 1. 「dataset 跨ぎで普遍」は強すぎる

**原主張**:
> 「拡散モデル内部表現の `mid 付近 + 中等ノイズ` plateau は SD U-Net の固有特性で、画像 dataset 跨ぎで普遍」

**Codex 指摘**:
> CIFAR-100 coarse と Tiny ImageNet はどちらも自然画像・物体分類・ImageNet 近傍。Tiny ImageNet は ImageNet 派生で、SD v1.5 の事前学習分布と意味カテゴリがかなり近い。2 dataset は「再現性の初期証拠」であり、「普遍」ではない。

**訂正後の主張**:
> SD v1.5 U-Net 内部表現では、CIFAR-100 coarse と Tiny ImageNet の双方で mid 近傍・中等ノイズ timestep に分類情報が集中する傾向が **再現された**。現時点では **「自然画像物体分類タスク内での cross-dataset replication」** と位置づける。「モダリティを跨いでも emergence の基本構造は保たれる」は Phase 10 (音響) と合わせた **示唆** であって、断定はしない。

### 2. `best vs pixel` は post-hoc best で winner's curse

**原主張**:
> best vs pixel: +0.261, CI [+0.231, +0.291], sig ✅

**Codex 指摘**:
> 72 セル全体から best を選んでいるため CI はやや楽観的。差分が大きいので結論自体は崩れないが、**「事前指定セル」と「探索的 best」は明示分離** すべき。

**訂正後**:

| 分類 | セル | 検定の解釈 |
|---|---|---|
| **Confirmatory** | down_3/t100, mid/t100, mid/t500, down_0/t500 | 事前指定 4 セル + paired bootstrap CI は **そのまま使える** |
| **Exploratory** | best (mid/t=300) | **探索的 best**、CI は楽観的、winner's curse の影響を念頭に解釈 |

次回 (Phase 11c 以降) は **split A で best 選択 → split B で検定** の split-half selection/inference を採用する。

### 3. `12.5×` vs `60×` の chance 倍率比較は危険

**原主張**:
> best / chance: 11a=12.5× vs 11b=60× → Tiny の方が "純粋に" 効く

**Codex 指摘**:
> chance が 0.05 と 0.005 で違うので、倍率は class 数に強く依存。**「Tiny の方が純粋に効く」は誤解を招く**。absolute accuracy では 11a の 0.623 の方が高い。

**訂正後の主張**:
- 倍率比較は **記述しない**、もしくは「class 数の差を考慮すると倍率比較は強い意味を持たない」と明記
- 安全な表現: **「200-class でも chance を大きく上回り、表現が細粒度カテゴリ情報を保持している」**
- absolute acc 比較: 11a (0.623) > 11b (0.298)。Phase 11a の coarse 20-class の方が容易なタスクなので絶対精度が高いのは自然

### 4. peak の `t=200 → t=300` 微移動の解釈

**原主張**:
> peak の絶対位置は dataset により微変動 (Phase 10 で示した「タスク依存」の枠内)

**Codex 指摘**:
> 「dataset/task 依存」で良いが、**断定は避ける**。解釈するなら「細粒度 200-class では、より破壊された入力からでも semantic prior が効く中ノイズ領域に peak が寄った可能性」程度に。

**訂正後**:
- 観察は「11a で mid/t=200、11b で mid/t=300、いずれも mid 付近 + 中等ノイズ域」
- 解釈は **仮説段階** とマーク

### 5. 限界の見落とし（追記）

Codex 指摘で限界に追加すべき項目:

| 追加項目 | 説明 |
|---|---|
| **SD 事前学習分布との overlap** | Tiny ImageNet は ImageNet 派生で、SD v1.5 の LAION 学習データと意味カテゴリの重なりが大きい。これは "SD が知っているクラスを probe している" 効果を強める |
| **VAE encode の stochasticity** | `latent_dist.mean` を使ったが、`.sample()` ではないので決定的だが、VAE encode 自体に分布があり、sample 単位の variance が結果に影響しうる |
| **単一 seed** | seed=42 のみ。complete seed sweep していない |
| **probe 正則化 / 特徴次元差** | LogisticRegression(C=1.0) 固定。stage ごとに channel 数が違う (32〜1280) ので、StandardScaler 後も次元数依存性がある |
| **post-hoc best selection bias** | 72 セルから best を選ぶ multiple comparison。FDR / maxT 補正なし |

---

## 次回 (Phase 11c 以降) への反映方針

1. **主張トーンは「再現された / 示唆」止めで「普遍」と言わない**
2. **事前指定セルと探索的 best を明示分離**
3. **倍率比較は使わず、absolute acc + sig + sample size を併記**
4. **可能なら split-half selection/inference** (split A で best 選択、split B で検定)
5. **timestep 軸は log-SNR で表記** (Codex 推奨)

---

## 関連

- `learnings/2026-06-08_phase11b-sd-tiny-imagenet.md` — 原 learnings (本ファイルで主張トーン訂正)
- `learnings/2026-05-31_phase10-series-summary.md` — Phase 10 シリーズの「peak 位置タスク依存」観察
- PR #34 (merge 済) — Phase 11b 本体
