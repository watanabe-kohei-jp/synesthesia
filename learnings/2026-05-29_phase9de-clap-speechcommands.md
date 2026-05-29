# Phase 9d/9e — CLAP 上限参照 と Speech Commands 独立データ sanity

日付: 2026-05-29
状態: 両方成功。**Phase 9b/9c の「DiT 内部表現は本物」を独立データで裏付け**

Codex 指摘の残課題 2 つ（CLAP 上限参照 / Freesound 非依存 sanity）を実施。

---

## Phase 9d — CLAP frozen embedding を ESC-50 の上限参照に

| feature | ESC-50 5-fold acc |
|---|---|
| **CLAP** (laion/larger_clap_general) | **0.959** |
| DiT L12/t0.2 audio-mean (9b/9c 引用) | 0.743 |
| log-mel (本notebookで再計算) | 0.347 |

- log-mel が **0.347** で再現 → 評価プロトコルが 9b/9c と一致していることを確認（protocol parity）
- 順位: **CLAP >> DiT > log-mel**
- 解釈: 音声テキスト対照学習の**専用器 CLAP（分類前提で設計）には及ばない**が、
  **分類用に作られていない生成モデルの内部表現が 0.743 まで到達** = log-mel の約2倍、専用器との差を大きく詰めている
- CLAP に負けることは想定内（失敗ではない）。位置づけが明確になった

---

## Phase 9e — Speech Commands v2 sanity（Freesound 非依存）

**動機**: ESC-50 と Stable Audio は両方 Freesound 由来 → データ混入で 0.743 が嵩上げされた疑い。
Freesound 非依存の Speech Commands v2（音声コマンド 35語, 各~1秒@16kHz）で「DiT > log-mel」が再現するか。

設定: 公式 `which_set` ハッシュで speaker-disjoint split、35語 balanced（train 1750 / test 1050、chance 0.029）。
1秒音声を 524288 に末尾パディング → 有音トークン（先頭~22 frame）のみ masked-mean。

| feature | acc |
|---|---|
| **DiT masked-mean** (L12/t0.2) | **0.574** |
| DiT full-mean (L12/t0.2) | 0.487 |
| CLAP (larger_clap_general) | 0.387 |
| log-mel (mean+std) | 0.374 |
| label-permutation (DiT) | 0.027 (chance 0.029) |

### 結論（3つ）

1. **DiT (0.574) > log-mel (0.374) が独立データで再現** → 混入では説明できない本物のシグナル。
   Phase 9b/9c の主張「生成モデル内部に分類に有用な線形可読表現が存在」を、Freesound 非依存データで裏付けた。**最重要の sanity check に合格**

2. **masked (0.574) > full (0.487)**: 無音トークン希釈は実在（masking で +0.087）。
   1秒音声は 256 token 中 ~22 が有音。full-mean は残り ~234 の無音 token で薄まる。
   Codex 推奨の masked-pooling が効いた。**短音声では masked-mean を使うべき**

3. **音声では DiT > CLAP（ESC-50 と逆転！）**:
   - ESC-50（環境音）: CLAP 0.959 >> DiT 0.743
   - Speech Commands（音声）: DiT 0.574 > CLAP 0.387
   - CLAP は環境音+キャプション対照学習で**単語認識は専門外**。10s mel-fusion 設計も1秒クリップに不向き
   - 生成モデル DiT は多様な音声で訓練され、**単語識別構造を保持**。汎用性で専用器を上回る場面がある
   - → 「専用器が常に勝つ」わけではない。タスクとドメインの相性が効く

4. permutation 0.027 ≈ chance → probe にリークなし（speech task でも確認）

---

## まとめ表（Phase 9 全体の位置づけ）

| データ | log-mel | DiT activation | CLAP |
|---|---|---|---|
| ESC-50（環境音, Freesound） | 0.347 | 0.743 | **0.959** |
| Speech Commands（音声, 非Freesound） | 0.374 | **0.574** | 0.387 |

- **DiT は両ドメインで log-mel を明確に上回る**（環境音 +0.40, 音声 +0.20）→ 汎用的な音響表現
- CLAP はドメイン依存が激しい（環境音で最強、音声で最弱）
- DiT の強さは Freesound 混入のアーティファクトではないと確定

---

## 残課題 / 次

- Phase 9 系の ablation は十分に固まった（prompt/pooling/seed/permutation/独立データ/上限参照すべて完了）
- **Phase 10 Timestep Archaeology** へ: layer×timestep を細グリッド（全16層 × timestep 8〜16点）で heatmap 化、
  概念が「どの層・どの生成段階で線形可読になるか」の emergence map を作る
- 同方法論を画像（Stable Diffusion）へ横展開 →「2.5 モダリティ」方法論
- 短音声を扱う場合は masked-mean 必須（本 9e の知見）
