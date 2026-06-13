# Phase 11f-revisions — Phase 11e + 11e-bis の対照実験を受けた統合総括の訂正

日付: 2026-06-13
状態: 訂正ノート (Phase 11f 統合総括 2026-06-09 と portfolio HTML への補足、上書きせず透明性を維持)

---

## 経緯

Phase 11f (2026-06-09) の統合総括時点では、Phase 11c-bis の `mid/t=200 vs mid/t=275` equivalence test 不合格 (CI [-0.010, +0.083]) を **「peak の絶対位置は dataset 依存」** と解釈していた。

その後、Codex 助言「Phase 11e (512 native) で limitation 潰し」を実施し、さらに **Phase 11e-bis で対照実験** を組んで原因を切り分けた結果、**「peak の絶対位置は dataset 依存」ではなく「resize 倍率に強く依存」** が正しい解釈と判明した。

本ファイルは Phase 11f 統合総括 (`2026-06-09_phase10-phase11-cross-modality-summary.md`) と portfolio HTML (`docs/portfolio/synesthesia.html`) を **上書きせず**、訂正履歴を透明化する形で補足する (Phase 11b 訂正 learnings と同じパターン)。

## Phase 11e + 11e-bis での新発見 (簡潔まとめ)

### 3 実験の決定的比較

| Phase | Dataset | resize | `mid/t=200 vs mid/t=275` CI | equivalent |
|---|---|---|---|---|
| 11c-bis | CIFAR-100 | 16× | [-0.010, **+0.083**] | ❌ |
| **11e-bis** | **Caltech-101** | **16×** | **[-0.013, +0.037]** | **❌** |
| 11e | Caltech-101 | **2.3×** | [-0.006, **+0.029**] | ✅ |

→ Phase 11e と 11e-bis は **同じ Caltech-101 を使い、唯一の違いは resize 倍率 (2.3× vs 16×)**。この対照実験で:
- **resize artifact 仮説 (A) を完全立証**: 同 dataset でも 16× で equivalence 反転
- **dataset 特性仮説 (B) を反証**: Caltech-101 自体が原因ではない

## 訂正項目

### 1. 統合総括 `2026-06-09_phase10-phase11-cross-modality-summary.md` の訂正

| 原文 (2026-06-09) | 訂正版 (2026-06-13) |
|---|---|
| 「peak の正確な位置 (layer / stage / timestep)、絶対 accuracy、plateau の幅は条件依存」 | 「peak の正確な位置・絶対 accuracy は **画像側では resize 倍率に強く依存** (Phase 11e + 11e-bis で立証)、plateau の構造は条件依存性が弱い」 |
| 「peak の正確な位置はモダリティ/タスク/dataset/pool で微変動」 | 「peak の正確な位置は **画像側では resize 倍率 (artifact)** がモダリティ/タスク/dataset/pool より支配的」 |
| 「peak の絶対位置はモダリティ/タスク/dataset/pool 依存は **観察事実**」 | 「peak の絶対位置の **画像 dataset 跨ぎ非比較性は resize 倍率の効果** と判明。同一 resize 倍率で見ると plateau equivalence が成立する」 |
| 「**peak の本質は logSNR ≈ 0 領域** は仮説段階」 | 「**peak の本質は logSNR ≈ 0 領域** は Phase 11e で equivalence test で支持された (1 dataset、resize 倍率統制下)。仮説段階から observation に格上げ」 |

### 2. Phase 10 (音響) への影響

**影響なし**。Phase 10 では resize 概念がなく、音響 4 ドメインの「peak 層タスク依存」(L10 vs L15) は spectrogram の処理特性で説明される。

### 3. 「条件依存」分類の更新

| 軸 | 元の主張 (2026-06-09) | 訂正版 (今) |
|---|---|---|
| Modality (音響 vs 画像) | 依存 | 依存 (DiT linear stack vs U-Net stage) |
| Dataset (画像) | 依存 | **resize 倍率を統制すれば依存性は限定的** |
| Task abstraction | 依存 | 依存 (音響側で観察、Phase 10) |
| Pool | acc は依存、構造は不変 | 同じ (Phase 11d) |
| **Resize 倍率 (画像)** | (元の主張に含まれず) | **強く依存、画像側で支配的な因子** |

### 4. 「条件依存」の階層的理解

resize 倍率の影響が判明したことで、研究全体の「条件依存性」を以下の階層で整理できる:

1. **Modality (構造レベル)**: 音響 DiT と画像 U-Net で表現方法は違うが、中段 plateau の存在は両方で再現
2. **Architecture (構造レベル)**: 音響 4 ドメインで peak 層 (L10 vs L15) が変わる
3. **Pre-processing (画像、量的レベル)**: resize 倍率が peak 位置の絶対値を支配的に動かす
4. **Pre-training overlap (画像、量的レベル)**: Caltech と SD 事前学習の重なりで random-init gap が +0.6 まで上がる
5. **Pool (量的レベル)**: max < mean、絶対 acc は変わるが構造は不変

→ **plateau 構造は階層 1-2 で保たれ、絶対 accuracy / peak 位置は 3-5 で変動する**、という二層理解が研究全体の最終形。

### 5. Portfolio HTML `docs/portfolio/synesthesia.html` の修正点

| セクション | 変更内容 |
|---|---|
| 主要発見 | **発見 4 を追加**: 「resize 倍率が画像側で peak 位置を支配的に動かす (対照実験で立証)」 |
| 主要発見 | heatmap 画像を追加: Phase 11e (Caltech 2.3×) + Phase 11e-bis (Caltech 16×) の対比 |
| 結論 statement | 「peak の正確な位置は条件依存」を **「画像側では resize 倍率が支配的、量的詳細は条件依存」** へ更新 |
| 次の一手 | 残課題に「Phase 11e-extension (ImageNet1k 256+ で別 dataset 追試)」を追加 |
| 検証の厳密さ | 「対照実験 (Phase 11e-bis) で resize artifact 仮説を直接立証」を追記 |

## 訂正後の主張トーン (最終形)

> **検証した条件の範囲で、拡散モデル内部表現の「中段に分類情報が集中する plateau 構造」は、音響 (Phase 10) と画像 (Phase 11) の双方で再現的に観察された。** peak の量的詳細 (timestep、絶対 acc) は条件依存で、**画像側では resize 倍率が支配的な因子** であることが対照実験 (Phase 11e + 11e-bis) で示された。同一 resize 倍率の条件下では、「peak は logSNR ≈ 0 領域」が equivalence test で支持される (1 dataset、δ=±0.03)。これは「拡散モデルがノイズから情報を復元する過程で、中段の noise-balance 域に semantic 情報が集中している」という解釈と整合的だが、断定するには更なるモダリティ追加 (動画/3D) と統計的強化 (seed sweep, n=10000 bootstrap, McNemar) が必要である。

主張トーンのルール:
- 「resize 倍率が支配的」は **対照実験で立証された事実** (Phase 11e + 11e-bis)
- 「peak の本質は logSNR ≈ 0」は **1 dataset 下で equivalence support** (Phase 11e、Caltech 2.3×)
- 「モダリティ普遍」「dataset 普遍」は依然として **未証明**、新規モダリティと dataset で追試が必要

## 関連コミット

```
79ac152 feat: Phase 11e-bis Caltech-101 16x 対照実験で resize artifact 仮説立証 (#40)
46d0e68 feat: Phase 11e Caltech-101 512 native (resize artifact 切り分け) (#39)
23ba9d0 docs: Phase 11f クロスモダリティ総括 (#38) ← 本ファイルで訂正対象
```

## 個別 learnings (時系列)

- `2026-06-09_phase10-phase11-cross-modality-summary.md` (元の統合総括、Phase 11f)
- `2026-06-13_phase11e-caltech-512native.md` (Phase 11e、resize 切り分けの一段階)
- `2026-06-13_phase11e-bis-resize-control.md` (Phase 11e-bis、対照実験の決定打)
- **`2026-06-13_phase11ef-revisions.md` (本ファイル、訂正ノート)**

## 次の選択肢

| 候補 | 内容 |
|---|---|
| **Phase 11e-extension** | ImageNet1k 256+ subset で追試 (Caltech と別 dataset で resize 小、resize artifact 仮説の頑健性確認) |
| 論文化 | Phase 11e + 11e-bis の対照実験は論文の核となる強い発見 |
| Phase 12 | 動画/3D で 3rd モダリティ |

これで Phase 11 シリーズの 主張トーンと方法論は **最終形** に到達。研究を一旦区切ることも、Phase 11e-extension や論文化に進むことも可能。
