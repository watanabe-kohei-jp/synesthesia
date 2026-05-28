# Phase 9b 結果 — AudioBanana: ESC-50 で DiT activation を linear probe

日付: 2026-05-28
状態: 成功（CLI 自動ループ v4 で完走）。**明確なポジティブ結果**

---

## 1. 結果（ESC-50 50クラス、公式 5-fold、prompt empty、audio-mean pool）

### DiT activation の精度

| Layer | t=0.0 | t=0.2 | t=0.5 | t=0.8 |
|---|---|---|---|---|
| L4  | 0.588 | 0.598 | 0.557 | 0.231 |
| L8  | 0.722 | 0.739 | 0.692 | 0.297 |
| **L12** | 0.730 | **0.741** | 0.719 | 0.310 |
| L15 | 0.646 | 0.674 | 0.643 | 0.285 |

最良セル: **L12 / t=0.2 → 0.741**

### baseline

| baseline | 精度 |
|---|---|
| log-mel (n_mels=128, mean+std) | 0.345 |
| VAE latent (z0 mean+std) | 0.345 |
| random-init DiT (L*/t=0.5) | 0.214 |

---

## 2. 解釈

**DiT activation (0.741) が全 baseline を圧倒**:

- vs log-mel 0.345 → 約 2.1 倍
- vs VAE latent 0.345 → DiT が VAE 圧縮表現を超えて識別構造を付加
- vs random-init DiT 0.214 → **学習済み重みが効いている**（アーキテクチャだけではない）。最重要の対照

→ Codex 推奨の言い方で「**生成モデル内部に、音イベント分類に有用な線形可読表現が存在し、
log-mel / VAE latent / random-init を大きく上回る**」が実証された。
（「理解している」とは言わない。分類能力 ≠ 意味理解・因果理解）

### Timestep Archaeology の芽（Phase 10 の核心シグナル）

- **層方向**: 中間層 L8/L12 がピーク、最深 L15 はやや低下 → 意味情報はネットワーク中盤で最大
- **timestep 方向**: 低ノイズ t=0.2 が最良 → t=0.5 → t=0.8(0.31) で崩壊。信号が壊れると線形可読性が失われる、という直感通りの単調構造
- → 「理解はどの層・どの生成段階で読めるようになるか」の地図が既に見えている

---

## 3. 注意点・限界（正直に）

- ESC-50 SOTA は ~97%（巨大事前学習モデル）。0.741 は SOTA ではない。**目的は baseline 超えであり達成**
- **未実施の ablation**（Codex 指摘、Phase 9c で）:
  - prompt: empty vs "audio" vs "environmental sound"（テキスト条件の影響）
  - pooling: audio-mean（実施）vs first-token vs all-mean vs concat
  - noise seed 複数平均（現状 seed 1 つ）
  - label permutation sanity check
- **データ重複懸念**: ESC-50 と Stable Audio は両方 Freesound 由来。Speech Commands v2（Freesound 非依存）での sanity check が未実施
- **CLAP 上限参照**: 未測定（CLAP に負けても失敗ではない）
- std=0.000 は lbfgs が決定的なため（probe seed で解が変わらない）。noise seed の分散は別途要測定

---

## 4. 実行上の問題と次回最適化

- **約2時間** かかった。ボトルネックは VAE encode 2000件の逐次ファイル I/O + resample
- Kaggle commit run は /kaggle/working が毎回空 → .npy キャッシュが commit 間で効かず、毎回フル encode
- **次回最適化案**:
  1. z0 latent（と log-mel feat）を別 notebook で 1 回計算 → **Dataset 化** → 以降アタッチして encode を完全スキップ（プロジェクト規約のモデル重み Dataset 化と同じ発想）
  2. または load_clip の I/O を並列化（torch DataLoader num_workers）

---

## 5. Phase 9c / Phase 10 への申し送り

### Phase 9c（結果を固める ablation）
1. prompt ablation（empty / "audio" / "environmental sound"）— 順位が変われば「DiT 表現」でなく「conditioning 依存」
2. pooling ablation（first / all / concat）
3. Speech Commands v2 sanity check（Freesound 非依存）
4. noise seed 3 つで平均±std、label permutation で chance level 確認
5. 可能なら CLAP frozen embedding を上限参照に

### Phase 10（Timestep Archaeology）
- 本 9b で layer×timestep の単調構造が見えた → より細かいグリッド（timestep を 0〜1 で 8〜16 点、全 16 層）で heatmap 化
- 同じ方法論を画像（Stable Diffusion）へ横展開 → 「2.5 モダリティ」方法論論文/記事へ
- emergence curve（層×timestep で概念がいつ線形可読になるか）を可視化

### 確定した高速化前提
- モデルロード・conditioner・DiT forward は `2026-05-28_phase9a-smoke-test-results.md` の確定 API をそのまま流用
- feature 抽出: hook を 4 層同時、audio-token-only `x[:,1:].mean(1)` pooling、batch 16 で GPU 余裕
