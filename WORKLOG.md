# synesthesia 作業記録（Phase 1〜8）

期間: 2026-05-15 〜 2026-05-19

「1つの意味ベクトルから、画像・音声・動画・3Dを引き出す」を手を動かして体感する
自由研究プロジェクト。ImageBind を共通エンコーダの軸に進めている。

---

## 環境セットアップ

| 項目 | 内容 |
|---|---|
| GitHub | `ko-dhinngumuzuiyoo/synesthesia`（private）。空リポは branch を push → main にリネームしてブートストラップ |
| Kaggle | アカウント `sfvvzax`（Google登録・電話認証）。APIトークンで `kaggle kernels push` によりヘッドレス実行 |
| HuggingFace | アカウント `watakoo`。Read トークンを Kaggle Secret `HF_TOKEN` に登録 |
| 計算 | すべて Kaggle 無料GPU。ローカルPCはノート編集・git・ブラウザのみ |
| GPU の罠 | `enable_gpu` だけだと P100（compute 6.0）が割当たり現行 PyTorch 非対応。`machine_shape: NvidiaTeslaT4` 指定で T4（7.5）を使う |

---

## Phase 1 — 概念をベクトル化（ImageBind）

`notebooks/phase1_imagebind.ipynb`

- ImageBind `imagebind_huge` でテキスト「apple」を **1024次元ベクトル**に変換
- L2ノルム ≈ 100 / テキスト「apple」⇄ りんご画像 のコサイン類似度 **0.316**
- 詰まりどころ: P100非対応 → CPU実行 / Wikimedia の画像DLは User-Agent 必須

## Phase 2 — マルチモーダル類似度（ImageBind）

`notebooks/phase2_imagebind_similarity.ipynb`

- 7概念 + りんご画像で 8×8 コサイン類似度行列（T4 GPU）
- ✅ クロスモーダルは明快（画像りんご→テキスト「apple」が1位）
- ⚠️ テキスト同士は綺麗にクラスタ化しない / モダリティ内(0.4〜0.8)とモダリティ間(0.1〜0.3)でスケールが違う

## Phase 3 — ベクトル→画像生成（ImageBind → Stable unCLIP）

`notebooks/phase3_imagebind_unclip.ipynb`

- ImageBind の生ベクトルを Stable unCLIP に**直接渡して**画像生成（学習不要）
- 最終モデル: `diffusers/stable-diffusion-2-1-unclip-i2i-h`（diffusers公式org・非gated・fp32）
- ✅ 画像→画像: 写実的な赤りんご / テキスト→画像: 赤りんご / 補間で色が連続変化
- 詰まりどころ（5回の試行）: gated(401) / L2正規化で破綻 / fp16でVAEが真っ黒 等

## Phase 4 — ベクトル→音声生成（ImageBind guidance + AudioLDM）

`notebooks/phase4_imagebind_audioldm.ipynb`

- 手法: Seeing and Hearing(CVPR2024) の **guidance 方式**（追加学習なし）
- 最新 diffusers の AudioLDM + ImageBind + 自前 guidance ループ
- ✅ 目標「a dog barking」へ コサイン類似度が 0.05 → 0.55 へ着実に上昇
- 詰まりどころ: S&Hリポは古い diffusers 前提で依存地獄 → 手法だけ借りて最新環境で組み直し

## Phase 5 — ベクトル→3Dモデル生成（Shap-E）

`notebooks/phase5_imagebind_shape.ipynb`

- 方針 B（ImageBind→3D 忠実ルート＝guidance方式）を選択したが、**調査で実装不可能と判明**:
  Shap-E のレンダラは `@torch.no_grad()` で固定され微分不可・参照実装も無い
- よって**二段経路**（ImageBindベクトル → unCLIP → 画像 → Shap-E img2img → 3D）で実施
- ✅ パイプラインは端から端まで動作。テキスト「a red apple」→ 赤い丸い3Dオブジェクト
  （GIF・PLY 出力）。ただし品質は粗い blob レベル
- 制約（正直に）: 二段経路は3D化のステップがベクトルに直接触れないため、
  Phase 3（直接）・Phase 4（guidance）より**忠実度は劣る**。Shap-E では真の
  guidance が実装不可能なための現実解

## Phase 6 — 音→画像（共感覚プレイグラウンド）

`notebooks/phase6_synesthesia_playground.ipynb`

- 音声を ImageBind でベクトル化し、その「音のベクトル」から unCLIP で画像生成
- ✅ 犬の鳴き声→犬の画像 / 鳥のさえずり→鳥の画像。音↔りんごの補間も実施
- 気づき: 音↔画像の結びつきの強さは概念ごとに違う（動物の声は強い、操作音は弱い）

## Phase 7 — 統合デモ「りんご、ぜんぶ」

`notebooks/phase7_apple_integrated.ipynb`

- 概念「apple」1つに Phase 1〜6 を通し実行。ベクトル・画像・3D・音 を2×2パネルに
- 4モデルを T4 16GB に逐次ロード（ロード→使用→`del`＋`empty_cache`）
- ✅ 画像・3Dは同一ベクトル `emb_text` から派生＝統合は本物
- ⚠️ 音は別生成で、テキストの「りんご」⇄ 音 のコサイン類似度 **0.030**（ほぼ無関係）

## Phase 8 — りんごのベクトル→音（無理やり）

`notebooks/phase8_apple_vector_to_audio.ipynb`

- Phase 7 で浮いた音を解消。Phase 4 の guidance 方式を流用し、目標ベクトルを
  「a red apple」テキストの ImageBind 埋め込みに**差し替えただけ**
- ✅ 到達コサイン類似度 **0.30**（Phase 7 の別生成音 0.030 の約10倍）
- 制約（正直に）: 犬（Phase 4: 0.55）より低い。りんごは特徴的な音を持たず、
  ImageBind 空間で「りんご」の点は音波形が届く範囲の外。物体の音はベクトルへ寄りにくい
- 気づき: guidance 方式は「目標ベクトルを差し替えるだけで何にでも誘導できる」汎用性を持つ

---

## 横断的な学び

| 学び | 内容 |
|---|---|
| モデルごとに空間は別 | 異なるモデルのベクトルは互換性ゼロ |
| エンコードと生成は別能力 | ImageBind は理解専用。生成には別のデコーダが要る |
| 直接 vs guidance vs 二段 | 空間が整合すれば直接渡せる（Phase 3）。不整合なら審判役で誘導（Phase 4）。経路が塞がれていれば別モダリティ経由の二段（Phase 5）|
| gated は 401 | gated モデルは「存在するが要認証」。404ではない |
| 古いリポジトリ | そのまま動かすより、手法だけ借りて最新環境で組み直す方が確実 |
| 検証の徹底 | HF API の生ステータスや Codex の独立検証で裏を取る |

## 技術理解メモ（生成モデルの基礎）

Phase 3〜5 の過程で整理した概念:

- **VAE は「生成役」ではなく「圧縮・展開役」**。生成の中核は拡散モデル。
  `拡散モデルが latent を作る → VAE が latent ⇄ 実際の画像/音声 を変換`
- **latent と 意味ベクトルは別物**。
  - 意味ベクトル = ImageBind の1024次元、意味の「要約」、構造なし
  - latent = 生成モデルの「作りかけの下書き」、時間/空間の構造あり、数千次元
- **guidance = 勾配で latent を少しずつ目標へ動かす**処理。Phase 4 の
  コサイン類似度 0.05→0.55 は「下書きを少しずつ動かして目標へ寄せた」記録。
- **`@torch.no_grad()`** = 勾配の「あと戻り記録」を残さないモード。Shap-E の
  レンダラがこれで固定 → 生成物から latent へ戻れず guidance が成立しない。
- **生成モデルの流派**: GAN（ほぼ引退）/ VAE（圧縮器として現役）/
  拡散（現在の主流）/ 自己回帰＝トークン生成（復権中）/ Flow系（最新）。
- OpenAI / Google の画像・動画・3D 生成は**拡散モデルが主流**、自己回帰が復権中。
  フロンティア商用モデル（GPT Image 2 等）は**アーキテクチャを非公開**。

## Unified Multimodal — 研究最前線とこのプロジェクトの位置づけ

- 「1つのモデルで全モダリティを理解・生成する」は **Unified Multimodal
  Understanding and Generation** という研究分野として活発（サーベイ arXiv:2505.02567）。
- 中核課題: 自己回帰（推論・テキスト）と拡散（高品質画像）を1枠組みに**融合**する。
- Google は「1モデルでネイティブ生成」を志向、OpenAI は今もモデルを分離。
- **EBind**（arXiv:2511.14229）= 画像・動画・音声・テキスト・**3D** を束ねる
  次世代エンコーダ。ImageBind の発展形（3Dを含む共通空間）。
- → synesthesia の継ぎ接ぎ構成（ImageBind＋個別生成器＋橋渡し）は「**統合前**」の
  アーキテクチャ。研究は分断の統合へ収束中。**分断を手で味わったこと自体が学び**。

---

## 成果物

- ノートブック 8本（`notebooks/`、Phase 1〜8）
- 学びの記録（`learnings/`）
- 説明資料: `OVERVIEW.md` / HTML スライドデッキ（`slides/`）
- 生成物（`outputs/`、git管理外）: 各 Phase の画像・音声・3D
- PR #1〜#15 マージ済み

## 今後

- 記事化するなら「継ぎ接ぎ → 統合への流れ」を芯に
- 余力があれば EBind（3Dを含む共通空間）での再構成を検討
