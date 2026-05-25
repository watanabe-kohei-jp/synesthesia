# Phase 9 以降のロードマップ決定（VisionBanana の open weights 再現 → Timestep Archaeology）

日付: 2026-05-26
状態: 採用（Phase 9a 着手準備中）

---

## 0. 背景：VisionBanana への着目とその認識訂正

Google DeepMind の **VisionBanana**（Image Generators are Generalist Vision Learners、
arXiv:2604.20329、2026-04-22 公開、[公式ページ](https://vision-banana.github.io/)）が
「Nano Banana Pro を fine-tune して segmentation / depth / normal を解く」
という形で SOTA を叩き出している。

**重要な認識訂正**（Codex 検証で発覚）:

| 当初の誤解 | 正しい理解 |
|---|---|
| VisionBanana は「Nano Banana の中間特徴を linear probe」 | ❌ |
| VisionBanana は「Nano Banana Pro を軽量 instruction-tune して、segmentation / depth / normal を **RGB 画像として生成**させる」設計 | ✅ |

Nano Banana Pro も VisionBanana 本体も **closed**。個人で再現するなら
「**open generator の frozen features を probe する Banana-lite**」と
正直に定義し直す必要がある。

---

## 1. 戦略マッピング：4つの候補

| 案 | 戦略 | 使う open モデル | タスク | Codex 順位 |
|---|---|---|---|---|
| A. 画像→segmentation | 戦略1（教育インパクト・追試） | SDXL / Flux | 簡易 semantic segmentation | 4位 |
| B. 動画→行動認識 | 戦略2（新規性ある最小実証） | SVD / LTX-Video | UCF-101 linear probe | 2位 |
| C. 音声→音響イベント分類 | 戦略2（最も新規性） | AudioLDM 2 / Stable Audio Open | ESC-50 linear probe | **1位** |
| D. 3D→mesh segmentation | 戦略2+3（新規性+新しい問い） | TRELLIS / Shap-E | ShapeNet part seg | 3位 |

戦略の分類：
- 戦略1: 教育インパクト（既存研究の追試 + 説明力）
- 戦略2: 新規性ある最小実証（未開拓モダリティへの移植）
- 戦略3: 新しい問い（視点・問いの新しさで勝負）
- 戦略4: 諦めて benchmark 競争に出ない（好奇心の充足）

A〜D の先行研究（Codex 提供）:
- A: [DIFT](https://arxiv.org/abs/2306.03881), [Marigold](https://arxiv.org/abs/2312.02145), DiffSegmenter
- B: [ActionDiff](https://www.vision.caltech.edu/actiondiff/)（私が「前例少なめ」と言ったのは誤り）
- C: [AudioLDM 2](https://arxiv.org/abs/2308.05734), Stable Audio Open
- D: [TRELLIS](https://arxiv.org/abs/2412.01506), Shap-E

---

## 2. Phase 10 のフラッグシップ案：Diffusion Timestep Archaeology

Codex から提案された **方法論レベル**のフラッグシップ。

> 画像・音声・動画・3D の各生成器について、layer × timestep ごとに frozen feature を抜き、
> どの段階で semantics / geometry / action / sound event が線形に読めるかを可視化する。
> SOTA ではなく「**生成器の中で理解はいつ生まれるのか？**」という問いで勝つ。

### 2.1 形式化

```
h(l, t; x_t, c) = frozen generator の layer l, diffusion timestep/noise level t
                   における内部特徴

score(l, t, concept) = 概念がどの (l, t) で復元可能か

→ 「どの層・どの生成段階で概念が現れるか」を地図化
```

### 2.2 成立条件

- 生成過程に **順序軸**がある（diffusion timestep / noise level / flow time / generation step）
- generator に **layer/block 構造**がある
- **中間 activation を抜ける**
- generator を **frozen** にできる
- 概念ラベル・属性・物理量など、**復元対象を定義できる**
- ⚠️ timestep は scheduler 依存 → **絶対時刻ではなく noise level / SNR で正規化**

### 2.3 厳密な言い方（Codex 精緻化）

❌ 「意味理解が生まれる」
✅ 「**ある概念・構造・属性が layer × generation-time 上の frozen activation からいつ復元可能になるか**を測る方法」

❌ 「生成器すべてにそのまま適用できる」
✅ 「**順序的生成過程と観測可能な内部状態を持つ生成器**に適用できる汎用フレーム」

### 2.4 先行研究

- **Diffusion Hyperfeatures**（[2305.14334](https://arxiv.org/abs/2305.14334)）が既に
  「有用な内部情報は layer だけでなく timestep にも分散」と明示。
  Timestep Archaeology の発想に最も近い既存研究。

### 2.5 モダリティ別の射程

| モダリティ | 適用可能性 | 罠 | 代表モデル |
|---|---|---|---|
| Image | 最も堅い | VAE latent と pixel semantics のズレ、text encoder 由来意味漏れ | SD / LDM |
| Audio | 十分可能 | 表現と人間の聴覚概念が一対一でない、CLAP/text 漏れ | AudioLDM |
| Video | 面白い | 計算量、時間軸の二重化（動画時間 × diffusion 時間） | SVD / LTX |
| 3D / Point Cloud | 可能 | permutation invariance, SE(3) equivariance | LION / PVD |
| Text Diffusion | 可能 | discrete token 化、valid text への射影 | Diffusion-LM |
| Molecule / Graph | 可能 | 化学的妥当性、回転並進不変性、ラベル不足 | GeoDiff / EDM |
| Protein | 可能だが重い | 評価困難、外部評価依存、専門知識必要 | RFdiffusion |

### 2.6 Autoregressive モデルへの拡張

可能だが**名前を変える必要あり**：

| | Diffusion | Autoregressive |
|---|---|---|
| 順序軸 | timestep (粗→細) | depth-of-generation (過去→未来) |
| 性質 | 全体を refine | 次を確定 |
| 軸名 | "timestep" | "**generation-time axis**" |

→ AR を含めるなら **"generation-time axis"** と呼ぶ方が安全。
例: GPT 系、LlamaGen（自己回帰画像、[2406.06525](https://arxiv.org/abs/2406.06525)）

### 2.7 個人研究の勝ち筋

> **「2.5 モダリティ」がベスト**
>
> 主実験: Image / 主実験: Audio / 軽量な外部検証: Text diffusion か Point Cloud のどちらか 1 つ

分子・タンパク質まで広げると **survey + visualization** に見えてしまう。future work に置く。

### 2.8 タイトル候補

- **Timestep Archaeology: Mapping When Generative Models Acquire Meaning**
- **Archaeology of Generation: Layer-Time Probing Across Diffusion Models**
- **When Does Meaning Emerge? Layer-by-Timestep Probing of Diffusion Generators**
- **From Noise to Meaning: A Cross-Modal Archaeology of Diffusion Timesteps**
- 日本語ブログ: **「生成モデルはいつ理解するのか: Timestep Archaeology」**

---

## 3. 採用ロードマップ

```
Phase 9: AudioBanana 最小実証 (足場)
  9a: Stable Audio Open Small で feature extraction smoke test
  9b: ESC-50 で 3 layers × 3 timesteps ミニグリッド
  9c: 比較 (log-mel / CLAP / random init / VAE latent)
  9d: Speech Commands v2 で sanity check (Freesound 非依存)
  → 判定: ミニグリッドで意味あるセルが見えるか
       見える → Phase 10 へ
       見えない → Negative Result 記事に降格

Phase 10: Timestep Archaeology (方法論として打ち出す)
  10a: Audio (AudioLDM) で full layer × timestep heatmap
       - event / instrument / timbre / rhythm / CLAP alignment
  10b: Image (SD) で同じ方法論を適用
       - object / layout / style / depth / CLIP alignment
  10c: 軽量証拠で「方法論の一般性」を示す
       - Text Diffusion (Diffusion-LM) か Point Cloud (LION) のどちらか 1 つ
  共通: scheduler-normalized (noise level / SNR), emergence curve, cross-modal comparison

Phase 11 (任意): 3DBanana
  - Phase 10 で Point Cloud を選んでいれば不要
  - Phase 10 で Text Diffusion を選んだ場合のみ、3D を完全モダリティとして追加検討
```

---

## 4. 設計判断の根拠

### 4.1 リスクを後ろに寄せる

| Phase | リスク | 理由 |
|---|---|---|
| 9 | 最小 | ESC-50 は 2000 clips、AudioLDM は Phase 4・8 で動かし済み、frozen probe は失敗しても損失小 |
| 10 | 小 | Phase 9 の notebook を timestep ループで包むだけ。失敗しても Phase 9 は記事化可能 |
| 11 | 大 | per-point feature・3D データ整備・TRELLIS の T4 適合性、すべて未知数 |

### 4.2 C と Timestep Archaeology は地続き、D は別世界

- C は「AudioLDM の denoiser features → 線形分類」
- Timestep Archaeology は「同じ AudioLDM で、layer × timestep を網羅して ablation」
- → **C の notebook を timestep ループで包めば Timestep Archaeology になる**
- D は per-point / per-face 特徴が必要で別アーキテクチャ

### 4.3 段階的に成果物が積み上がる

- Phase 9 で「最小実証」が記事化可能（最悪ここで止まっても損失なし）
- Phase 10 で「フラッグシップ」が完成（理想的にはここで公開）
- Phase 11 は「ボーナス」（あれば豪華、なくても本筋は完結）

### 4.4 走りながら判断

ロードマップ全体を今決めない。Phase 9 だけ着手して、結果次第で 10・11 を判断。

---

## 5. 重要な制約と対策

### 5.1 データ重複リスク（最大の見落とし、Codex 指摘）

- **ESC-50 は Freesound 由来**
- **Stable Audio Open も Freesound を学習データに使用**
- → ESC-50 で高精度が出ても「理解」なのか「データ重複」なのか区別できない

対策:
- Phase 9d で **Speech Commands v2**（Freesound 非依存）を sanity check に入れる
- 主張時は「Freesound 重複の可能性」を明示

### 5.2 モデル選定: AudioLDM 2 vs Stable Audio Open

**Phase 9 は Stable Audio Open Small (341M, 最大 11 秒) を優先**

理由:
- DiT latent diffusion で layer/timestep hook が比較的明確
- HuggingFace / stable-audio-tools / diffusers 経由で扱いやすい
- T4 で実験回転に向くサイズ
- AudioLDM 2 は内部に AudioMAE を持つので「生成器の特徴」と言いにくい

### 5.3 成功条件の定義（Codex 指摘）

❌ 「単一 timestep・単一 layer で勝つ」
✅ **「3 layers × 3 timesteps ミニグリッドで意味あるセルが見える」**

理由: 外れ timestep / layer を引いて偽陰性になるリスクを回避

### 5.4 scheduler 正規化

timestep は scheduler 依存なので、絶対時刻ではなく **noise level / SNR** で正規化する。

---

## 6. 失敗時パス

Phase 9 で「効かない」場合、即中止ではなく以下の判定を入れる:

- VAE / autoencoder latent は効くか
- 3×3 ミニグリッドで一部でも効くか
- CLAP には負けても log-mel / random init より上か
- 空プロンプト / unconditional 条件でリークなしか

全部だめなら Phase 10 は「フラッグシップ」から **「Negative Result / Limits of Generator Features」記事に降格**。これはこれで価値ある。

---

## 7. ベンチマーク選定

Phase 9 の第一候補は **ESC-50**（小規模、5-fold、足場確認に最適）。
主張用に追加ベンチを最低 1 つ:

| 優先度 | ベンチマーク | 規模 | Freesound 独立性 |
|---|---|---|---|
| 1 | ESC-50 | 2000 clips / 50 classes | × (依存) |
| 2 | **Speech Commands v2** | 〜100k clips | ○ (独立) |
| 3 | UrbanSound8K | 8732 clips / 10 classes | × (依存) |
| 4 | AudioSet subset / FSD50K | 大 | × (FSD50K も Freesound) |

→ Phase 9d で Speech Commands v2 を sanity check に。AudioSet / FSD50K は Phase 9 には重いので保留。

---

## 8. synesthesia 全体の位置づけ

Phase 1〜8: 「1つの意味ベクトル → 多感覚」の生成方向を継ぎ接ぎで体感
Phase 9〜10: 「多感覚生成器の内部理解を読む」逆方向を方法論として確立

→ 生成と理解は表裏一体（VisionBanana が示した事実）を、自分のプロジェクトで両方向から触る構成になる。

---

## 9. 次のアクション

1. このロードマップを `learnings/2026-05-26_phase9-roadmap-decision.md` として記録（本ファイル）
2. Phase 9a の Kaggle notebook 雛形を作成
   - Stable Audio Open Small のロード
   - feature extraction の hook 配置
   - ESC-50 ダウンロードと前処理
3. Phase 9b へ進む（3 × 3 ミニグリッド）
