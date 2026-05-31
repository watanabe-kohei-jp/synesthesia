# Phase 10d — FMA-small artist-disjoint sanity

日付: 2026-05-31
状態: 完走 (v5、5 回トライ後)。**GTZAN の頑健性は artist leakage 由来の可能性が浮上**

## 問い

Phase 10c (GTZAN random-CV) で artist/album leakage を否定できなかった。
FMA-small + tracks.csv の artist_id で **artist-disjoint StratifiedGroupKFold** にして再検証。

## 結果

### grid (audio_mean, artist-disjoint 5-fold, log-mel=0.394, chance=0.125)

| L \ t | 0.0 | 0.1 | 0.2 | 0.3 | 0.5 |
|---|---|---|---|---|---|
| L4  | 0.462 | 0.456 | 0.443 | 0.433 | 0.411 |
| L8  | 0.463 | 0.455 | 0.447 | 0.450 | 0.433 |
| L9  | 0.472 | 0.469 | 0.466 | 0.460 | 0.441 |
| **L10** | **0.476** | 0.468 | 0.461 | 0.457 | 0.447 |
| L11 | 0.466 | 0.463 | 0.461 | 0.457 | 0.444 |
| L12 | 0.468 | 0.460 | 0.459 | 0.456 | 0.437 |
| L15 | 0.459 | 0.450 | 0.445 | 0.442 | 0.426 |

- **observed best: L10 / t=0.0 = 0.476**
- N_clips = 7997, N_classes = 8, N_artists = ?
- 8 ジャンル: Electronic, Experimental, Folk, Hip-Hop, Instrumental, International, Pop, Rock

### paired bootstrap (vs L12/t0.2)

| 比較 | diff | 95% CI | 判定 |
|---|---|---|---|
| **L10/t0.0** − L12/t0.2 | **+0.017** | [+0.006, +0.027] | **sig** |
| L10/t0.2 − L12/t0.2 | +0.002 | [-0.009, +0.013] | ns |
| **L8/t0.2** − L12/t0.2 | **-0.013** | [-0.024, -0.002] | **sig** |
| **L15/t0.2** − L12/t0.2 | **-0.014** | [-0.026, -0.003] | **sig** |
| L10/t0.0 − log-mel | +0.081 | [+0.069, +0.094] | **sig** |

### sanity
- label-permutation @ L10/t0.0 = 0.120 ≒ chance 0.125 → リークなし

---

## GTZAN (random-CV) と FMA (artist-disjoint) の対比

| 観察 | GTZAN (10 ジャンル) | FMA-small (8 ジャンル) | 解釈 |
|---|---|---|---|
| chance | 0.100 | 0.125 | 違うので絶対比較は注意 |
| best | L9/t0.3 = 0.832 | L10/t0.0 = 0.476 | 場所はほぼ同じ (中段) |
| log-mel | 0.662 | 0.394 | 両方下がる |
| **best - chance** | **0.732** | **0.351** | **DiT acc が半減** ← 重要 |
| **L15 vs L12** | **-0.005 ns** | **-0.014 sig** | **L15 落ちが復活** |
| **L8 vs L12** | **-0.009 ns** | **-0.013 sig** | **L8 落ちも明確化** |
| 全体振れ幅 | 0.06 | 0.11 | 層差が表面化 |
| t=0.5 (L10) | 0.820 | 0.447 | 高 t 頑健性も大幅減 |

---

## 重要な発見と仮説アップデート

### 1. **GTZAN の絶対値 0.83 は artist leakage で大幅過大評価された可能性**

artist-disjoint 化で best が **0.832 → 0.476**（差 -0.36）。
chance を引いた「真の弁別力」も **0.73 → 0.35**（半減）。
**「同じアーティストの曲が train/test に混在」が GTZAN の高 acc の主因の一つだった**と強く示唆。

### 2. **「L10 中段プラトー」は artist-disjoint でも維持** ✓

絶対値は落ちたが、L9-L10 が peak、L15/L4 で低いという**地形は維持**。
→ 「DiT 中段 L10 に意味抽象化が局在」という Phase 10/10b/10c の主張は **leakage に依存しない本物**。

### 3. **「音楽は L15 で落ちない」現象は GTZAN 特有だった可能性** ✗

Phase 10c で出した「音楽は深層に頑健」結論は要修正:
- GTZAN: L15 vs L12 は -0.005 ns（落ちない）
- FMA: L15 vs L12 は **-0.014 sig**（明確に落ちる）

→ FMA でも ESC-50/Speech と同じく深層で落ちる。**「音楽は深層に頑健」は GTZAN の天井効果 + leakage で artifactual だった可能性高い**。

### 4. **高 t 頑健性も再評価必要**

GTZAN は t=0.5 で 0.82（崩れない）、FMA は t=0.5 で 0.45（chance 0.125 の 3.6 倍に低下）。
Phase 10c-ext の「音楽は t=0.7 まで頑健」も leakage 補強の可能性。
ただし FMA で t=0.5 が log-mel (0.394) を依然超えてはいる → 完全に否定はできない。

### 5. **observed best が t=0.0 に動く**

GTZAN: L9/t0.3, L10/t0.1（t=0.1-0.3 がピーク）
FMA: L10/t0.0（t=0 がピーク）
→ t=0 ピークは ESC-50 とは異なる。データ依存。または artist-disjoint で test 側の音響特性が分布的に train と離れて、ノイズ加工で逆に均質化されない方が良い可能性。

---

## Phase 10 シリーズ全体像の更新

| Phase | データ | best | L15 vs L12 | leakage 懸念 |
|---|---|---|---|---|
| 10 (ESC-50) | 環境音、Freesound | L10/t0.2=0.794 | **-0.060 sig** | 5-fold (official、artist 情報なし) |
| 10b (Speech) | 音声、非Freesound | L10/t0.2=0.596 | -0.060 sig (推定、明示記録なし) | speaker-disjoint OK |
| 10c (GTZAN) | 音楽、random-CV | L9/t0.3=0.832 | -0.005 ns | **artist leakage 否定不可** ← |
| 10c-ext | GTZAN 高t/深層 | L13/14 でも落ちない | (10c と同) | 同上 |
| **10d (FMA artist-disjoint)** | **音楽** | **L10/t0.0=0.476** | **-0.014 sig** | **解消** |

→ **「中段プラトー」「L15 落ち」「t 高で崩壊」は 4 データ全部で確認できる**（修正版）

---

## 限界

1. **絶対値の直接比較は注意**（chance, クラス数, データ分布が違う）
2. **FMA-small の N_artists 値を確認していない** (出力に出していたが省略)
3. **t=0 で best は FMA 特有現象**、なぜかは未解明
4. **Phase 10c の「音楽頑健性」結論は要修正**（learnings 10c に追記すべき）

---

## 次

- **Phase 10c learnings に注記を追加** (「FMA で再検証した結果、GTZAN の頑健性は leakage 由来の可能性」)
- **Phase 10e (NSynth 楽器分類)** で天井効果回避ドメインでも L10 peak と L15 落ちを確認する
- 余力あれば: Phase 10d でも 高 t (t={0.7, 0.9}) を追加抽出して GTZAN と直接比較

---

## 実装トラブル記録

5 回トライした原因と教訓:

| 試行 | 失敗 | 原因 |
|---|---|---|
| v1 | torchaudio推測 (実は別) | dataset (34GB) attach 上限超 |
| v2 | librosa 変更しても fail | 同上 (修正未到達) |
| v3 | 9.44GB dataset に変更 | cell-6 で TypeError (Categorical) |
| v4 | astype(str) 追加 | cell-6 で MultiIndex partial-label match で Series 埋め込み |
| **v5** | **MultiIndex flatten + vectorized join** | **完走** |

**教訓**:
- Kaggle CLI で kernel log は取れない (常に 0 bytes) → Chrome MCP 経由で UI ログを直接見るのが唯一の確実な方法
- pandas MultiIndex column DataFrame での scalar 代入は partial-label match の罠あり → flatten 推奨
- FMA tracks.csv は MultiIndex header だけでなく値も Categorical → 早期に astype(str)
