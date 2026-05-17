# synesthesia 作業記録（Phase 1〜4）

期間: 2026-05-15 〜 2026-05-17

「1つの意味ベクトルから、画像・音声・動画・3Dを引き出す」を手を動かして体感する
自由研究プロジェクト。ImageBind を共通エンコーダの軸に、Phase 1〜4 を実施した。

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
- L2ノルム ≈ 100（ImageBind は埋め込みを固定の大きさに正規化）
- テキスト「apple」⇄ りんご画像 のコサイン類似度 **0.316** — 別モダリティでも同概念は正の相関
- 詰まりどころ: P100非対応 → CPU実行 / Wikimedia の画像DLは User-Agent 必須

## Phase 2 — マルチモーダル類似度（ImageBind）

`notebooks/phase2_imagebind_similarity.ipynb`

- 7概念（果物/動物/乗り物）+ りんご画像で 8×8 コサイン類似度行列を作成（T4 GPU）
- ✅ クロスモーダルは明快: 画像りんご → テキスト「apple」が類似度1位
- ⚠️ テキスト同士は綺麗にクラスタ化しない（apple は orange より cat に近い等）→ 順位で見るべき
- 📏 モダリティ内（0.4〜0.8）とモダリティ間（0.1〜0.3）でスケールが異なる

## Phase 3 — ベクトル→画像生成（ImageBind → Stable unCLIP）

`notebooks/phase3_imagebind_unclip.ipynb`

- ImageBind の共通ベクトルを Stable unCLIP に**直接渡して**画像生成（学習不要）
- 最終モデル: `diffusers/stable-diffusion-2-1-unclip-i2i-h`（diffusers公式org・非gated・ViT-H）
- ✅ 画像→画像: 写実的な赤りんご / テキスト→画像: 赤りんご（文字ノイズの名残）
- ✅ apple↔orange のベクトル補間で色が連続変化
- 詰まりどころ（5回の試行）:
  1. モデルが gated（401）→ 非gated版を探索
  2. 生成が全破綻 → 真因は L2正規化。unCLIP-H は生スケール埋め込み前提
  3. ミラー版で成功
  4. モデル再調査（HF API + Codex）で公式org版に到達
  5. fp16 で画像が真っ黒（SD2.1 VAE の NaN バグ）→ fp32 で解決

## Phase 4 — ベクトル→音声生成（ImageBind guidance + AudioLDM）

`notebooks/phase4_imagebind_audioldm.ipynb`

- 手法: Seeing and Hearing (CVPR2024) の guidance 方式（追加学習なし）
- AudioLDM の拡散ループ後半で、生成中の音声を ImageBind に通し、目標ベクトルとの
  コサイン loss で latent を勾配降下更新
- 実装: 最新 diffusers 内蔵の AudioLDMPipeline + ImageBind + 自前 guidance ループ
- ✅ 目標「a dog barking」へ コサイン類似度が 0.05 → 0.55 へ着実に上昇
- 詰まりどころ（2回の試行）:
  1. S&H リポジトリが古い diffusers 0.21 前提で import 失敗（依存地獄）
  2. リポジトリは捨て、手法だけ借りて最新環境で組み直し → 成功

---

## 横断的な学び

| 学び | 内容 |
|---|---|
| モデルごとに空間は別 | 異なるモデルのベクトルは互換性ゼロ。翻訳不能な別言語 |
| エンコードと生成は別能力 | ImageBind は理解（encode）専用。生成には別のデコーダが要る |
| 直接 vs guidance | 空間が整合すれば直接渡せる（Phase 3）。不整合なら審判役で誘導（Phase 4）|
| gated は 401 | gated モデルは「存在するが要認証」。404（不在）ではない |
| 古いリポジトリ | 研究リポをそのまま動かすより、手法だけ借りて最新環境で組み直す方が確実 |
| 検証の徹底 | 思い込みを避け、HF API の生ステータスや Codex の独立検証で裏を取る |

## 成果物

- ノートブック 4本（`notebooks/`）
- 学びの記録（`learnings/`）
- 生成物（`outputs/`、git管理外）: Phase 3 画像、Phase 4 音声
- PR #1〜#7 すべてマージ済み

## 次の予定

- Phase 5: ベクトル→3Dモデル生成（Shap-E）
