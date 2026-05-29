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

### 結論（Codex レビュー反映、断定を抑えた表現）

1. **DiT (0.574) > log-mel (0.374) が独立データで再現** →
   ESC-50 の高精度は **Freesound 固有の記憶やメタデータ漏洩だけに依存した現象ではなさそう**で、
   非Freesound 音声でも DiT 表現の有効性が再現された。
   ※「混入ではない」と**断言はしない**。label-permutation は **probe リーク**の否定には効くが、
   **事前学習データ混入の否定には効かない**（ESC-50 が事前学習に含まれない証明ではない）。
   それでも「Freesound 限定アーティファクト説」は大きく後退した（最重要 sanity check）

2. **masked (0.574) > full (0.487)**: 無音トークン希釈は実在（masking で +0.087）。
   1秒音声は 256 token 中 ~22 が有音。full-mean は残り ~234 の無音 token で薄まる。
   masked-mean は人工 padding の補正であり妥当。**短音声では masked-mean を使うべき**

3. **この1秒孤立単語 linear-probe 設定では DiT > CLAP（ESC-50 と逆転）**:
   - ESC-50（環境音）: CLAP 0.959 >> DiT 0.743
   - Speech Commands（音声）: DiT 0.574 > CLAP 0.387
   - 観測事実は強いが、**機序の説明は候補に留める**:
     CLAP は音声-テキスト意味対応寄りで短い音素/単語弁別に不利な可能性、10s mel-fusion 設計と1秒の不一致、など
   - **フェアさの留保**: DiT だけ masked-mean で、CLAP/log-mel に同等の有音区間処理がない。
     CLAP 前処理 ablation（1秒そのまま/10s pad/tile/trim/音量正規化/zero-shot text prompt）なしに
     「CLAP は音声に弱い」と一般化するのは避ける

4. permutation 0.027 ≈ chance → probe にリークなし（speech task でも確認）。
   ※ これは probe の健全性確認であり、事前学習混入とは別問題（結論1の注記参照）

---

## まとめ表（Phase 9 全体の位置づけ）

| データ | log-mel | DiT activation | CLAP |
|---|---|---|---|
| ESC-50（環境音, Freesound） | 0.347 | 0.743 | **0.959** |
| Speech Commands（音声, 非Freesound） | 0.374 | **0.574** | 0.387 |

- **DiT は両ドメインで log-mel を明確に上回る**（環境音 +0.40, 音声 +0.20）→ 環境音・短音声の両方で有効な音響表現を含む
- CLAP はドメイン依存が大きい（環境音で最強、1秒孤立単語で最弱）
- DiT の強さは **Freesound 限定のアーティファクトでは説明しにくい**（断定はしない。結論1の注記参照）

---

## 残課題 / 次

研究メモ・記事としては十分面白い段階。ただし**論文調にするなら**以下が必要（Codex 指摘、優先度順）:

1. **統計的確認**: DiT−log-mel の +0.20 は大きいが paired bootstrap / McNemar 検定を明記。
   CLAP−log-mel の +0.013 は有意と言わない方が安全
2. **CLAP 前処理 ablation**: tile-to-10s / trim / 公式 API 入力そのまま / 音量正規化 / zero-shot text prompt。
   これで上がれば前処理問題、上がらねば「CLAP 埋め込みは単語弁別に弱い」が強まる
3. **speech SSL 上限参照**: wav2vec2 / HuBERT / WavLM frozen embedding を1本置くと、
   「DiT が音声専門モデル並みか、log-mel/CLAP 超だが speech SSL 未満か」が見える
4. **probe seed / C sweep**: LogisticRegression の正則化・solver・seed 依存を潰す
5. **Speech Commands でも layer/timestep sweep を軽く**: ESC-50 と同じ L12/t0.2 が偶然でないか確認

### その次（方法論展開）
- **Phase 10 Timestep Archaeology**: layer×timestep を細グリッド（全16層 × timestep 8〜16点）で heatmap 化、
  概念が「どの層・どの生成段階で線形可読になるか」の emergence map を作る
- 同方法論を画像（Stable Diffusion）へ横展開 →「2.5 モダリティ」方法論
- 短音声を扱う場合は masked-mean 必須（本 9e の知見）

### Codex 推奨の最終結論表現（記事/論文の主張ライン）
> DiT 中間表現は ESC-50 だけでなく、非Freesound の Speech Commands でも log-mel を大きく上回り、
> 環境音・短音声の両方で有効な汎用音響表現を含む。一方 CLAP は ESC-50 では非常に強いが、
> 1秒孤立単語の linear probe では DiT を下回った。この逆転は CLAP の長尺 audio-caption 学習・前処理・
> 意味埋め込みとしての性質が短い単語弁別に不利である可能性を示す。ただし CLAP 前処理 ablation なしに
> 「CLAP は音声に弱い」と一般化するのは避けるべき。
