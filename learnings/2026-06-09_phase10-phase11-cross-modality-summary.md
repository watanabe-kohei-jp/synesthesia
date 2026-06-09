# Phase 10 + Phase 11 クロスモダリティ総括 — 拡散モデル内部表現の plateau 構造

日付: 2026-06-09
状態: 研究シリーズ完結 (Phase 10: PR #25-#31、Phase 11: PR #33-#37、全 merged)
役割: **主張の本体・境界線**。「どこまで言えるか」「どこからは言えないか」を整理する研究全体の最終 statement。

---

## 一行サマリ (Codex 助言反映後の最終形)

> **検証した条件の範囲で、拡散モデル内部表現の「中段に分類情報が集中する plateau 構造」は、音響 (Phase 10: SAO DiT 4 ドメイン) と画像 (Phase 11: SD v1.5 U-Net 2 dataset × 4 pool) の双方で再現的に観察された。** 一方で peak の正確な位置 (layer / stage / timestep)、絶対 accuracy、plateau の幅は条件依存だった。これらは「拡散モデル内部表現に共通する構造である可能性を示唆する」段階の知見であり、「普遍」や「頑健」と断定するには至らない。

---

## 統合観察表 — 主要数値

### Phase 10 (音響、SAO DiT、16 layer × 10 timestep [Rectified Flow])

| Dataset | Task | classes | post-hoc best cell | best acc | best - chance | log-mel baseline | 構造 |
|---|---|---|---|---|---|---|---|
| ESC-50 | 環境音 | 50 | L10/t=0.2 | 0.794 | +0.674 | 0.346 | 中段 plateau |
| Speech Commands | 単語 | 35 | L10/t=0.2 | 0.596 | +0.567 | 0.374 | 中段 plateau |
| FMA-small (artist-disj) | 音楽ジャンル | 8 | L10/t=0.0 | 0.476 | +0.351 | 0.394 | 中段 plateau |
| NSynth | 楽器音色 | 10 | L15/t=0.0 | 0.633 | +0.533 | 0.227 | **深層 peak** (タスク依存) |

### Phase 11 (画像、SD v1.5 U-Net、9 stage [down/mid/up] × 8-12 timestep [DDPM])

| Dataset | Task | classes | post-hoc best cell | best acc | best - chance | pixel baseline | 構造 |
|---|---|---|---|---|---|---|---|
| CIFAR-100 coarse | 物体 superclass | 20 | mid/t=200 | 0.623 | +0.573 | 0.185 | 中段 plateau |
| Tiny ImageNet | 物体 fine | 200 | mid/t=275 | 0.306 | +0.301 | 0.036 | 中段 plateau |
| Tiny ImageNet (pool: max) | 同上 | 200 | mid/t=300 | 0.291 | +0.286 | 0.036 | 中段 plateau (絶対値低) |

---

## 統一仮説 (限定付き)

「検証した条件の範囲で、拡散モデル内部表現は以下の構造を持つ可能性を示唆する」:

| # | 観察 | Phase 10 | Phase 11 |
|---|---|---|---|
| 1 | **中段に分類情報が集中** (中段 plateau の存在) | 4 ドメインで L8-12 plateau | 2 dataset × 4 pool で mid stage 優位 |
| 2 | **中等ノイズ (logSNR ≈ 0) で peak** | t=0.0〜0.3 で peak (Rectified Flow) | t=200-350 で peak (logSNR +1.1〜+0.03) |
| 3 | **純ノイズで chance** | t=0.95 で chance 近傍 (ESC-50) | t=999 で chance 近傍 (11a/b)、t=500 で緩やか減 (11c) |
| 4 | **baseline 圧倒** | log-mel に sig 圧倒 (全 4 ドメイン) | pixel baseline に sig 圧倒 (11a +0.438, 11b +0.261, 11c-bis +0.269) |
| 5 | **学習重み貢献は中段最大** | random-init から +0.555 (ESC-50) | random-init から +0.403 (CIFAR-100), +0.255 (Tiny) |

すべて **「tested settings の範囲で」** を明記。「普遍」「頑健」と断定する根拠は不足。

---

## モダリティ・dataset・pool・タスク依存項目 (条件依存)

| 軸 | 量的詳細 |
|---|---|
| **peak の正確な layer/stage** | Phase 10: L10 (3 ドメイン) vs L15 (NSynth)。Phase 11: 全例 mid stage で安定。**ただし音響では深層 peak 例あり** |
| **peak の正確な timestep** | Phase 10: t=0.0〜0.3 で variation。Phase 11: t=200 (CIFAR-100) vs t=275 (Tiny ImageNet)。Phase 11c-bis equivalence test (δ=±0.03) **不合格** |
| **絶対 accuracy** | chance 倍率比較は不可 (class 数依存)。同 chance 内で比較すべき。Phase 11d max pool は mean より **sig -0.034 劣位** |
| **plateau の幅** | Phase 10: GTZAN は深層・高 t に頑健 (ただし artist leakage 由来と Phase 10d で判明)。Phase 11: t=150-400 (CIFAR) vs t=200-350 (Tiny) |
| **学習重み貢献の量** | Phase 10: +0.351〜+0.674 (best - chance)。Phase 11: +0.255〜+0.573 (pool/dataset で variation) |

→ 「peak の絶対位置はモダリティ/タスク/dataset/pool 依存」は **観察事実**。「peak の本質は logSNR ≈ 0 領域」は **仮説段階** (Phase 11c で示唆、11c-bis で部分的支持、11d で構造のみ確認)。

---

## アーキテクチャ依存

| アーキ | 構造 | peak の表現 |
|---|---|---|
| **DiT (SAO Small)** | 16 層 linear Transformer | L10 (中段) or L15 (深層、NSynth) |
| **U-Net (SD v1.5)** | down/mid/up + skip connection | mid stage、ただし skip 経由で up block には浅情報混入 (Codex 助言で stage × resolution として扱うべき) |

→ **構造的観察 (中段 plateau) はアーキ跨ぎで再現**するが、表現方法は異なる。DiT は層 index、U-Net は stage で語る。直接 layer-to-stage マッピングは取らない。

---

## 共通する手法的学び

研究を通じて確立した方法論 (両シリーズ共通):

| 学び | 詳細 | 影響 |
|---|---|---|
| **粗 grid は嘘をつく** | Phase 9b で L12 peak と誤認、Phase 10 で L10 真 peak 発覚 | 全 layer/stage を取る、dense grid 推奨 |
| **per-example preds は神** | Kaggle log が CLI で取れない事故でも .npz から bootstrap/F1 再構築可能 | 必ず保存する |
| **leakage 解消で結論変わる** | GTZAN random-CV と FMA artist-disjoint で結果が大きく違う | artist-grouped split を優先 |
| **winner's curse 回避** | 全 grid 探索 → best 主張 ではなく、事前指定セル検定が王道 | confirmatory / exploratory 分離 |
| **天井効果に注意** | 簡単タスクでは層差が消える | 難しいタスクで再評価 |
| **「ns ≠ equivalence」** | CI が 0 を跨いでも δ に収まらないと「同等」と言えない | **equivalence test (δ 事前指定)** を導入 |
| **AI 補助下での検証責任** | 仮説設定・実験採否・結果解釈・最終的な主張範囲は自分で管理 | 外部レビュー相当のチェックは複数回入れた |

### Phase 11 で追加された手法

- subprocess + 1-pass install + verify assert + Kaggle Dataset attach (Kaggle CLI 環境制約克服の 4 点セット)
- Monitor tool で polling (Bash bg では完了通知が次の user input まで届かない問題の解決)
- preregistered logSNR target + confirmatory bridge (外部仮説と過去 best の二段構え検定)

---

## 限界 (Codex 助言反映)

すべての結論に以下の限界が同時に成立する:

1. **single split** — k-fold で頑健性確認していない (両シリーズ)
2. **fused attention OFF** (Phase 11): SD 公式 inference pipeline と完全同一でない (T4 GPU 制約のため)
3. **SD/SAO 事前学習分布と test dataset の overlap**: Tiny ImageNet は ImageNet 派生、CIFAR-100 も意味カテゴリが SD 学習データと近い
4. **VAE/Audio encode stochasticity**: `latent_dist.mean` を使ったが、sampling の variance は未測定
5. **単一 seed (seed=42)**: complete seed sweep は未実施
6. **post-hoc best selection bias**: 探索的 best には winner's curse あり、CI は楽観的
7. **dataset/pool 設計選択依存**: 「他の dataset / pool でも同じ結論が出るか」は本研究の範囲外
8. **resize artifact** (Phase 11): 32×32 や 64×64 を 512×512 へ拡大 (SD は 512 native)。Phase 11e (Caltech 等 512 native) で切り分け予定

---

## 残課題の優先順 (Codex 助言反映)

### Priority 1: **主張の固定 (論文 / 技術報告化)**
> 「新規実験より、何が言えるかを整理する価値が高い」(Codex)

- 既存の learnings (両シリーズ) を arxiv 系の technical report として整理
- 統計検定の厳密化: paired bootstrap n=10000、McNemar test、seed sweep
- 図表の品質向上、解釈の transparent な表現

### Priority 2: Phase 11e (512 native dataset)
> 「画像側の重要な limitation を潰せるなら有効。ただし『主張を強めるための確認』に限定する」(Codex)

- Caltech-101/256 等の 512 native 画像で resize artifact を切り分け
- CIFAR-100 の peak が t=200 に寄っている原因が resize artifact か否か判定可能

### Priority 3: Phase 12 (動画 / 3D で新規モダリティ)
> 「面白いが新しい研究テーマに近い。今の総括が終わってから」(Codex)

- 動画拡散 (Stable Video Diffusion) や 3D (Shap-E) で 3rd モダリティ
- 「中段 plateau」がモダリティ普遍と言えるかの追加証拠

### Priority 4 以降 (両シリーズの残課題)

- Phase 10 残: NSynth instrument-disjoint split, CLAP 前処理 ablation, speech SSL 上限参照
- Phase 11 残: pool C sweep, attention/bilinear pool 追加, equivalence δ=±0.05 や N 倍化

---

## AI 補助下での検証責任

本研究では **生成 AI (Claude / Codex) を実装補助・レビュー補助として使い、仮説設定・実験の採否・結果解釈・最終的な主張範囲は自分で管理した**。

特に Codex の独立レビューは合計 4 回入れた:

| 回 | タイミング | 反映内容 |
|---|---|---|
| 1 | Phase 11 設計時 (2026-06-04) | dataset/モデル/timestep の選定、stage × resolution の扱い |
| 2 | Phase 11b 結果直後 (2026-06-08) | 主張トーン訂正 (「dataset 跨ぎで普遍」→ controlled tone)、winner's curse note 導入、chance 倍率比較の禁止、equivalence test の必要性 |
| 3 | Phase 11c-bis 方針時 (2026-06-08) | preregistered logSNR target、equivalence margin (δ=±0.03)、「ns ≠ equivalence」の明示 |
| 4 | Phase 11f 計画時 (2026-06-09) | 3 成果物の役割分担、HTML 章順 (発見冒頭)、「頑健」回避、AI 協働の表現 |

→ **AI を使ってもなお検証責任を自分で持った**。実験設計・解釈・主張の強さについて、外部レビュー相当のチェックを複数回入れ、confirmatory/exploratory の分離や equivalence test の設計を改善した。

---

## 関連 PR・コミット 一覧

### Phase 10 (音響 SAO DiT)
```
13d166b docs: Phase 10 シリーズ総括 - 4 ドメイン比較で「peak 層はタスク依存」確定 (#32)
02c9043 feat: Phase 10e NSynth 楽器分類で天井効果回避 (#31)
8fbb899 feat: Phase 10d FMA-small artist-disjoint sanity (#30)
6e5ff59 feat: Phase 10c-extended GTZAN 高t/深層細粒度 (#29)
4a1ae50 feat: Phase 10c GTZAN 音楽ドメインで L×t mini emergence (#28)
5fad1c4 feat: Phase 10 補強 v2 (sanity 結果を pkl/json 保存) (#26)
8a87210 feat: Phase 10b Speech Commands mini L×t emergence (Freesound非依存) (#27)
200cd66 feat: Phase 10 Timestep Archaeology (16層 × 10timestep heatmap) (#25)
```

### Phase 11 (画像 SD v1.5 U-Net)
```
77d541b feat: Phase 11d SD v1.5 pool ablation (plateau 構造は pool 不変、絶対 acc は pool 依存) (#37)
92b4bd3 feat: Phase 11c-bis CIFAR-100 dense — peak は dataset 依存、plateau 構造のみ再現 (#36)
aaedab0 feat: Phase 11c SD v1.5 timestep dense + Phase 11b revisions (#35)
c8a8f4b feat: Phase 11b SD v1.5 stage × noise emergence (Tiny ImageNet 200) (#34)
5179d76 feat: Phase 11a SD v1.5 stage × noise emergence (#33)
```

### 個別 learnings 全リスト

- Phase 10: `2026-05-30_phase10-timestep-archaeology.md`, `2026-05-30_phase10b-speech-emergence.md`, `2026-05-31_phase10c-music-emergence.md`, `2026-05-31_phase10c-extended-results.md`, `2026-05-31_phase10d-fma-artist-disjoint.md`, `2026-05-31_phase10e-nsynth-instrument.md`, `2026-05-31_phase10-series-summary.md`
- Phase 11: `2026-06-04_phase11a-sd-emergence.md`, `2026-06-08_phase11b-sd-tiny-imagenet.md`, `2026-06-08_phase11b-codex-review-revisions.md`, `2026-06-08_phase11c-timestep-dense.md`, `2026-06-09_phase11c-bis-cifar100-dense.md`, `2026-06-09_phase11d-pool-ablation.md`, `2026-06-09_phase11-series-summary.md`
- 統合: **`2026-06-09_phase10-phase11-cross-modality-summary.md` (本ファイル、研究全体の最終 statement)**

---

## 最終 statement

> 拡散モデルの内部表現に **「中段に分類情報が集中する plateau 構造」が共通して現れる可能性** を、音響 (SAO DiT) と画像 (SD v1.5 U-Net) の 2 モダリティ・複数 dataset・複数 pool で **検証した条件の範囲で示した**。peak の正確な位置や絶対 accuracy は条件依存だが、構造的観察は両シリーズで再現的だった。これは「拡散モデルがノイズから情報を復元する過程で、中段の noise-balance 域に semantic 情報が集中している」という解釈と整合的だが、断定するには更なるモダリティ追加 (動画/3D) と統計的強化 (seed sweep, n=10000 bootstrap, McNemar) が必要である。
