# Phase 9c 結果 — ablation で Phase 9b の結果を固める

日付: 2026-05-29
状態: 成功（CLI 自動ループで完走、~30分）。**Phase 9b の 0.741 は robust と確認**

固定条件: layer=12 / timestep=0.2（Phase 9b の最良セル）、z0 は feat-prep の committed output を kernel_sources で参照（encode 不要）

---

## 1. prompt × pooling ablation（L12 / t0.2、ESC-50 50クラス 公式5-fold）

| prompt | audio_mean | first | all_mean | concat |
|---|---|---|---|---|
| `''` (empty)            | 0.743 | 0.712 | 0.744 | **0.763** |
| `'audio'`               | 0.746 | 0.717 | 0.745 | **0.773** |
| `'environmental sound'` | 0.751 | 0.727 | 0.751 | **0.778** |

### 読み取り
- **prompt 間で順位が安定**（pooling のランクが全 prompt で同じ: concat > audio_mean ≈ all_mean > first）。テキスト条件を変えても結果が崩れない → **conditioning 依存ではなく DiT 内部表現由来**と言える（Codex 指摘の確認ポイントをクリア）
- prompt を `audio` → `environmental sound` と「それっぽく」するとわずかに上昇（0.743→0.751）。ただし差は小さく（+0.008）、主結論を変えるものではない
- **pooling: concat（first + audio_mean 連結）が一貫して最良**（empty で 0.763、9b の audio_mean 0.743 を上回る）。first-token 単体は最弱（0.712）だが、audio_mean に足すと情報を補う
- 主結果としては解釈しやすい **audio_mean（0.743）** を据え置き、「concat でさらに +0.02 取れる」を補足とする

## 2. noise seed ablation（prompt empty / audio_mean）

| eps seed | 精度 |
|---|---|
| 0 | 0.743 |
| 1 | 0.748 |
| 2 | 0.749 |
| **mean±std** | **0.747 ± 0.003** |

→ eps（Rectified Flow のノイズ項 `z_t=(1-t)z0+t·eps`）の seed を変えても **std=0.003** と極小。結果はノイズサンプルに対して安定。

## 3. label permutation sanity

| 項目 | 値 |
|---|---|
| label-permutation 精度 | 0.023 |
| chance level (1/50) | 0.020 |

→ ラベルをシャッフルすると **chance 近傍（0.023 ≈ 0.020）まで落ちる**。probe にデータリークなし、0.74 は本物のシグナル。

## 4. baseline 再掲

| baseline | 精度 |
|---|---|
| log-mel (n_mels=128, mean+std) | 0.346 |
| DiT activation (L12/t0.2, audio_mean) | 0.743 |

---

## 5. 結論

Phase 9b の主張「**生成モデル（Stable Audio Open Small）の DiT 内部に、音イベント分類に有用な線形可読表現が存在し、log-mel baseline を約 2 倍上回る**」が、4 つの ablation すべてで補強された：

| 懸念 | ablation | 判定 |
|---|---|---|
| テキスト条件の混入では？ | prompt 3種で順位安定 | ✅ DiT 表現由来 |
| pooling の選び方依存では？ | 4 pooling で一貫（concat最良） | ✅ 頑健、concat で +0.02 |
| ノイズ運では？ | seed 3つ 0.747±0.003 | ✅ 極小分散 |
| probe のリークでは？ | permutation 0.023≈chance | ✅ リークなし |

---

## 6. 残課題（Codex 指摘の未実施分）

- **Speech Commands v2 sanity check**（Freesound 非依存データ）— ESC-50 と Stable Audio は両方 Freesound 由来のため、独立データでの再現確認が未実施。最優先の残タスク
- **CLAP frozen embedding を上限参照**に（CLAP に負けても失敗ではない、位置づけの確認用）

## 7. Phase 10（Timestep Archaeology）への申し送り

- L12/t0.2 が安定的に良いことが固まった → これを起点に layer×timestep を細かいグリッド（全16層 × timestep 8〜16点）で heatmap 化
- pooling は concat が最良だが、層比較では解釈性重視で audio_mean を主軸に
- 同方法論を画像（Stable Diffusion）へ横展開 →「2.5 モダリティ」方法論へ
