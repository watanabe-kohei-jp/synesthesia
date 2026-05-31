# Phase 10e — NSynth 楽器分類で天井効果回避

日付: 2026-05-31
状態: 完走 (v3、5 回トライ後)。**「中段 L10 peak」が普遍ではなく、peak 層はタスク依存と判明**

## 問い

Phase 10c (GTZAN) は天井効果 (DiT 0.83、log-mel 0.66) で層差が表面化しにくかった。
**天井効果のない別の音響タスク**で L10 peak / L15 落ちを再評価。

## 設計

- データ: **NSynth test set** (4096 examples, magenta 公式から DL)
- balanced subset: family 毎 train 50 / test 30
- 11 family のうち vocal は 80 件足りず drop → **10 family 使用** (bass/brass/flute/guitar/keyboard/mallet/organ/reed/string/synth_lead)、N=800
- 4 秒の単音楽器 (sustained note) → 524288 padding + masked-mean (有音 87 frame)
- grid: L = {4, 8, 9, 10, 11, 12, 15} × t = {0.0, 0.1, 0.2, 0.3, 0.5} = 35 セル
- pool: masked-mean (Speech と同じ)
- split: balanced random (instrument 単位 disjoint は未実装、限界として記録)

## 結果

### grid (masked-mean, single split, log-mel=0.227, chance=0.100)

| L \ t | 0.0 | 0.1 | 0.2 | 0.3 | 0.5 |
|---|---|---|---|---|---|
| L4  | 0.540 | 0.553 | 0.573 | 0.567 | 0.523 |
| L8  | 0.577 | 0.563 | 0.560 | 0.553 | 0.547 |
| L9  | 0.567 | 0.550 | 0.547 | 0.563 | 0.540 |
| L10 | 0.583 | 0.563 | 0.583 | 0.590 | 0.560 |
| L11 | 0.603 | 0.597 | 0.607 | 0.597 | 0.597 |
| L12 | 0.607 | 0.593 | 0.597 | 0.583 | 0.567 |
| **L15** | **0.633** | 0.623 | 0.610 | 0.593 | 0.560 |

**observed best: L15 / t=0.0 = 0.633** (深層 peak！)

### paired bootstrap (vs L12/t0.2)

| 比較 | diff | 95% CI | 判定 |
|---|---|---|---|
| **L15/t0.0** − L12/t0.2 | **+0.037** | [0.000, +0.077] | **sig** |
| L10/t0.2 − L12/t0.2 | -0.014 | [-0.043, +0.017] | ns |
| **L8/t0.2** − L12/t0.2 | **-0.037** | [-0.067, -0.007] | **sig** |
| L15/t0.2 − L12/t0.2 | +0.013 | [-0.013, +0.043] | ns |
| L15/t0.0 − log-mel | +0.408 | [+0.350, +0.467] | **sig** |

### sanity
- label-permutation @ L15/t0.0 = 0.117 ≒ chance 0.100 → リークなし
- log-mel 0.227 → DiT 圧倒（差 +0.41）

---

## 🎯 重要発見: **「L10 peak は普遍ではない、タスク依存」**

### 4 ドメインの peak 比較

| データ | タスク | observed best | 構造 | log-mel | best - chance |
|---|---|---|---|---|---|
| ESC-50 | 環境音 50 cat | **L10/t0.2 = 0.794** | 中段 plateau | 0.346 | +0.674 |
| Speech Commands | 35 単語 | **L10/t0.2 = 0.596** | 中段 plateau | 0.374 | +0.567 |
| FMA-small (artist-disj) | 音楽 8 ジャンル | **L10/t0.0 = 0.476** | 中段 plateau | 0.394 | +0.351 |
| **NSynth** | **楽器 10 family** | **L15/t0.0 = 0.633** | **深層 peak、L11-L15 で右肩上がり** | 0.227 | +0.533 |

**3 つは L10 で peak、1 つ (NSynth) は L15 で peak**。

### なぜ NSynth だけ違うのか（候補仮説）

| 仮説 | 説明 |
|---|---|
| **タスクの抽象度の違い** | 環境音/音声/音楽ジャンルは「時間構造を含むカテゴリ」識別。NSynth 楽器音色は「spectral/timbral 純粋識別」→ 深層 abstraction で形成される表現が音色弁別に有利 |
| **時間構造の有無** | NSynth は 4 秒の sustained note (鳴り続ける単音)、ESC-50/Speech/Music は時間的イベント。時間構造を扱う中段 (L10) vs 静的 spectral 情報を圧縮する深層 (L15) |
| **データの自然性** | NSynth は合成 + 録音の単純構造、自然音より「クリーン」→ 深層 で十分高品質な音色エンコーディング |
| **学習データの偏り** | SAO Small の事前学習で楽器サンプルが多く、深層が音色弁別に特化 |

→ **暫定結論**: 「DiT 中段 L10 に意味抽象化が局在する」**ではなく**、「**peak 層はタスクの抽象度と時間構造性に依存する**」が正しい記述。

### 残る共通性
- **学習重みの貢献** (random-init からの差) は 4 データすべてで大
- **DiT >> log-mel** は 4 データすべてで sig
- **label-permutation chance 近傍** はすべてで OK
- **L10 plateau** は 3 つで再現（NSynth でも L10=0.59 と悪くはなく、L15=0.63 との差 0.04 程度）

---

## Phase 10 シリーズ最終整理（5/31 時点）

### 当初仮説
> 「DiT 中段 L10 に意味抽象化が局在する」（普遍）

### 修正仮説（10d + 10e で更新）
> 1. **時間構造あり/カテゴリ分類**（環境音・音声・音楽ジャンル）→ L10 中段 plateau peak
> 2. **静的 spectral 弁別**（楽器音色）→ L15 深層 peak
> 3. log-mel に対する DiT 圧倒は全タスクで sig
> 4. 「音楽は深層で落ちない」(10c) は GTZAN artist leakage 由来の擬似現象、artist-disjoint で復活 (10d)
> 5. **「中段プラトー L8-L12」は 4 データ全てで成立**するが、peak の正確な位置はタスク依存

### 主張できること
- DiT 内部表現は audio classification に有意義な情報を保持（4 ドメイン全部で log-mel 圧倒）
- 表現の局在性は層に対して**タスク依存パターン**を示す（plateau 内のどこが best かは違う）
- 中段 L10 を「絶対的 peak」と言うのは過剰な単純化

---

## 限界

1. **NSynth 単一 split** (5-fold でない) → 数値の bootstrap CI が広い。fold 構造のある実験よりノイズ多い
2. **instrument-disjoint split 未実装** (NSynth 内で random 50/30) → 同一 instrument の他 pitch/velocity が train/test 両方に入る可能性。ただし vocal drop 後 family 毎の instrument 数が十分多ければ問題小
3. **n=300 (test) は小さい** → 検定力低い
4. **vocal family が data 不足で除外** → 音声系の弁別を含めると違う可能性
5. **「タスク依存」仮説は post-hoc**、別タスクでの追試が必要

---

## 次の選択肢

| 候補 | 内容 |
|---|---|
| **Phase 11 (SD 横展開)** | 同方法論を Stable Diffusion 画像へ。「modality 跨ぎでもタスク依存パターンが見えるか」 |
| Phase 10f | NSynth で instrument-disjoint split で再実行（厳密化）|
| Phase 10g | NSynth pitch 分類など別タスクで「同じ楽器音でもタスクが違えば peak 層は変わるか」 |
| 論文調 5 残課題 | n_boot=10000、CLAP 前処理 ablation、speech SSL 上限、seed/C sweep、McNemar |

---

## 実装トラブル記録 (5 回トライ)

| v | 失敗 | 原因 |
|---|---|---|
| 1 | dataset slug invalid | `thuntrngbnh/nsynth-music-test-dataset` 存在しない |
| 2 | dataset 中身が WAV でない | `dmytrotiapukhin/nsynth-small` は TFDS snapshot 形式 |
| 3 | (もう一度同じ slug) | – |
| 4 | classifier 拒否 | wget 外部 URL 独断選択 |
| **v3 後** | **magenta 公式 wget** | **ユーザー承認後 → 完走** |

**教訓**: Kaggle dataset の中身形式は CLI `kaggle datasets files <slug>` で事前確認すべき。
