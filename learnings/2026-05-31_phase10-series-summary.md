# Phase 10 シリーズ総括 — DiT 内部表現の L×t emergence map across 4 ドメイン

日付: 2026-05-31
状態: シリーズ完結 (PR #25–#31 全 merged)

---

## 一行サマリ

> **当初仮説「DiT 中段 L10 に意味抽象化が局在」は普遍ではなく、peak 層は audio classification タスクの抽象度・時間構造に依存することが 4 ドメイン比較で判明した。**

---

## やったこと（時系列）

| Phase | データ | PR | 主な発見 |
|---|---|---|---|
| 10 | ESC-50 環境音 | #25 | 16 層 × 10 timestep heatmap → **L10/t0.2 = 0.794**（9b 粗 grid は L12 と誤認）|
| 10v2 | 補強 sanity | #26 | random-init 0.239、permutation chance、t=0.95 chance → 主張 self-contained |
| 10b | Speech Commands | #27 | **L10/t0.2 = 0.596 完全再現**（Freesound 非依存でも）|
| 10c | GTZAN 音楽 random-CV | #28 | L9/t0.3 = 0.832、しかし **L15 落ちが消失** → 「音楽は深層に頑健？」仮説 |
| 10c-ext | GTZAN 高 t/深層 | #29 | t=0.7 まで頑健、L13/L14 も落ちない → 仮説強化 |
| 10d | FMA-small artist-disjoint | #30 | **GTZAN の頑健性は artist leakage 由来と判明**、artist-disjoint で L15 落ち復活 |
| 10e | NSynth 楽器音色 | #31 | **L15/t0.0 = 0.633、深層 peak** → 「L10 peak」が普遍でないと判明 |

---

## 4 ドメインの最終結果表

| データ | タスク | classes | best | best–chance | log-mel | peak 形 |
|---|---|---|---|---|---|---|
| ESC-50 | 環境音 | 50 | L10/t0.2 = 0.794 | +0.674 | 0.346 | 中段 plateau |
| Speech Commands | 単語 | 35 | L10/t0.2 = 0.596 | +0.567 | 0.374 | 中段 plateau |
| FMA-small (artist-disj) | 音楽ジャンル | 8 | L10/t0.0 = 0.476 | +0.351 | 0.394 | 中段 plateau |
| NSynth | 楽器音色 | 10 | **L15/t0.0 = 0.633** | +0.533 | 0.227 | **深層 peak** |

### 4 ドメイン共通の事項
- **DiT 表現は audio classification に有意義**（4 データ全部で log-mel sig 圧倒）
- **学習重みの本質貢献**（10v2 で ESC-50: random-init から +0.555）
- **probe リークなし**（全 sanity でラベル permutation chance 近傍）
- **「中段プラトー L8-L12」自体は 4 データすべてに存在**（NSynth でも L10 = 0.59）

### ドメイン依存（タスク依存）の事項
- **peak の正確な位置**: L10 (3 ドメイン) vs L15 (NSynth)
- **L15 落ちの強さ**: ESC-50/Speech で -0.060 sig、FMA で -0.014 sig、NSynth で逆転（+0.037 sig L15 が L12 超）
- **高 t 頑健性**: ESC-50 は t=0.8 で 0.32 に急落、GTZAN は t=0.7 で 0.71 維持（leakage 由来の可能性）
- **絶対 acc**: GTZAN 0.83 vs FMA 0.48 → artist leakage で大幅過大評価が起きていた

---

## 仮説の進化

### 当初（10 開始時、9b に基づく）
> **DiT 中段 L10 に意味抽象化が局在する**（普遍）

### 10b 後（Speech で完全再現）
> 上記がドメイン跨ぎで頑健

### 10c 後（音楽で見え方が変わる）
> 「音楽は深層・高 t に頑健」かもしれない（ドメインによる差）

### 10d 後（artist leakage 発覚）
> 「音楽の頑健性」は GTZAN 特有の擬似現象。**L15 落ちは 4 データで一致**

### 10e 後（NSynth で深層 peak）
> **peak 層はタスク依存**:
> - 時間構造あり / カテゴリ分類（環境音・音声・音楽ジャンル）→ 中段 L10 plateau
> - 静的 spectral 弁別（楽器音色）→ 深層 L15
>
> 「中段プラトーの存在」と「DiT >> log-mel」は普遍。peak の正確位置は違う。

→ 「DiT 中段に意味抽象化が局在」を絶対視せず、**タスク特性に応じて読み解く** 姿勢が必要。

---

## 暫定的な解釈（仮説段階）

NSynth で L15 peak が出た背景:

| 仮説 | 説明 |
|---|---|
| **タスクの抽象度** | 楽器音色は spectral/harmonic 構造の抽象識別 → 深層が有利 |
| **時間構造の有無** | NSynth は 4 秒の sustained note（時間構造希薄）vs 他データは時間的イベント |
| **データの「自然性」** | NSynth は合成 + 録音の単純構造、深層で十分高品質エンコーディング |
| **学習データの偏り** | SAO Small の事前学習で楽器が多く、深層が音色に特化していた可能性 |

→ **断定は避ける**（9d/9e からの原則を維持）。観察は「NSynth で L15 peak」、解釈は仮説段階。

---

## 重要な手法的学び

| 学び | 詳細 | 影響 |
|---|---|---|
| **粗 grid は嘘をつく** | 9b 4 層 grid で L12 peak と誤認、10 で L10 真 peak 発覚 | 16 層全部取るのが正解 |
| **per-example preds は神** | Kaggle log が CLI で取れない事故でも、preds.npz から bootstrap/F1/class-wise 再構築可能 | 必ず保存する |
| **Kaggle log は CLI 不可** | `kaggle kernels output --log` は 0 bytes、ERROR 時の原因が CLI から見えない | Chrome MCP で UI に行くしかない |
| **MultiIndex pandas の罠** | partial-label match で Series が cell に混入するバグ | flatten + vectorized 推奨 |
| **dataset 中身は事前確認** | slug 存在しても TFDS snapshot 形式で WAV なし、ということがある | `kaggle datasets files <slug>` で事前確認 |
| **leakage 解消で結論変わる** | GTZAN random-CV と FMA artist-disjoint で大きく違う | artist-grouped split を優先 |
| **winner's curse 回避** | 全 grid 探索 → best 主張 ではなく、事前指定セル検定が王道 | Codex 推奨に従って良かった |
| **天井効果に注意** | 簡単タスクでは層差が消える（GTZAN 振れ幅 0.06、FMA 0.11） | 難しいタスクで再評価が大事 |

---

## 残課題（論文調にするなら）

優先度順:

1. **NSynth instrument-disjoint split** — 現状 random、厳密化必要
2. **NSynth vocal family の取り扱い** — 80 件未満で drop されたが、family ごとの train/test 数を均すなど方策あり
3. **paired bootstrap n=10000** — 現状 n=2000、より厳密にする
4. **CLAP 前処理 ablation** — 9d/9e から繰越
5. **speech SSL 上限参照** — wav2vec2/HuBERT/WavLM
6. **probe seed/C sweep** — LogisticRegression パラメータ依存性
7. **paired McNemar 検定** — bootstrap CI の補完
8. **t=0.95 純ノイズ sanity** — GTZAN/FMA/NSynth で未測定（ESC-50 のみ）

---

## 次の選択肢

| 候補 | 概要 |
|---|---|
| **Phase 11 (SD 横展開)** | 同方法論を Stable Diffusion 画像へ。「modality 跨ぎでもタスク依存パターンが見えるか」 |
| Phase 10f | NSynth instrument-disjoint split で厳密化 |
| Phase 10g | NSynth pitch 分類で「同じデータ違うタスク」検証 |
| 論文調 5 残課題 | 上記残課題の統計的強化 |
| まとめ記事化 | 既存結果を記事 / プレゼンに |

---

## 一連の PR・main コミット

```
02c9043 feat: Phase 10e NSynth 楽器分類で天井効果回避 (#31)
8fbb899 feat: Phase 10d FMA-small artist-disjoint sanity (#30)
6e5ff59 feat: Phase 10c-extended GTZAN 高t/深層細粒度 (#29)
4a1ae50 feat: Phase 10c GTZAN 音楽ドメインで L×t mini emergence (#28)
5fad1c4 feat: Phase 10 補強 v2 (sanity 結果を pkl/json 保存) (#26)
8a87210 feat: Phase 10b Speech Commands mini L×t emergence (Freesound非依存) (#27)
200cd66 feat: Phase 10 Timestep Archaeology (16層 × 10timestep heatmap) (#25)
```

### 個別 learnings
- `2026-05-30_phase10-timestep-archaeology.md` (10 + 10v2)
- `2026-05-30_phase10b-speech-emergence.md`
- `2026-05-31_phase10c-music-emergence.md`
- `2026-05-31_phase10c-extended-results.md`
- `2026-05-31_phase10d-fma-artist-disjoint.md`
- `2026-05-31_phase10e-nsynth-instrument.md`
- `2026-05-31_phase10-series-summary.md` (本ファイル)
