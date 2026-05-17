# Phase 4: ベクトルから音声を生成する（ImageBind guidance + AudioLDM）

日付: 2026-05-17
Notebook: `notebooks/phase4_imagebind_audioldm.ipynb`
実行環境: Kaggle T4 GPU

## やったこと

「ImageBind の共通ベクトル → 音声」を、CVPR2024「Seeing and Hearing」の
guidance 手法で実装した。AudioLDM の拡散ループ後半で、生成中の音声を ImageBind に
通し、目標ベクトルとのコサイン類似度を loss にして latent を勾配降下で更新する
（追加学習なし）。

## 結果

目標ベクトル =「a dog barking」を ImageBind でベクトル化したもの。
AudioLDM には**空のテキスト条件**しか与えず、ImageBind guidance だけで音を誘導。

guidance 各ステップでの「生成音声 ⇄ 目標ベクトル」コサイン類似度:

```
step 15: 0.05   step 25: 0.28   step 35: 0.47   step 45: 0.55   step 49: 0.53
```

→ ループが回るたび、生成音声が ImageBind 空間で目標へ**着実に接近**（0.05→0.55）。

## 気づき

- 「1つの意味ベクトル → 音声」が guidance 方式で成立した。Phase 3（画像）が
  「ベクトルを生成器に直接渡す」だったのに対し、音声は **生成器を ImageBind で
  審判しながら誘導する**という別アプローチが必要だった。
- ImageBind のクロスモーダル類似度は控えめな帯（Phase 2 参照）なので、
  音声-テキストで 0.55 はかなり高い。
- 音質の評価は耳で行う必要がある（guidance は方向を誘導するが音質は保証しない）。

## 詰まりどころ（2回の試行で解決）

1. **v1: S&H リポジトリが import 失敗。** S&H のコードは diffusers 0.21 系（2023年）
   前提で、`diffusers.models.dual_transformer_2d` 等が現行 diffusers 0.36 に無い。
   バージョン固定 install も依存衝突で効かず。
2. **方針転換 → v2 成功。** S&H リポジトリは捨て、**最新 diffusers 内蔵の
   `AudioLDMPipeline`** のコンポーネント（vae/unet/vocoder/scheduler）を直接使い、
   guidance ループを自前実装。S&H から借りたのは「手法（アイデア）」だけ。
   → 古い環境の再現（依存地獄）を完全に回避できた。

## 技術メモ

- 微分可能な「生成波形 → ImageBind audio 埋め込み」が核心。
  `torchaudio.compliance.kaldi.fbank`（`dither=0` で微分可能）でメルスペクトログラム化し、
  `(x - (-4.268)) / 9.138` で正規化、ImageBind audio エンコーダへ。`.cpu()`/`.numpy()` 禁止。
- 勾配経路: latent → x0予測 → VAE.decode → vocoder(HiFi-GAN) → fbank → ImageBind。
  UNet は no_grad（noise_pred は定数扱い）。更新するのは latent のみ。
- guidance は denoising 後半（30%以降）でのみ発動。序盤の高ノイズ時は x0 予測が荒く逆効果。
- AudioLDM vocoder 出力（16kHz）と ImageBind audio 入力（16kHz）は一致、リサンプリング不要。
- 「研究リポジトリをそのまま動かす」より「手法だけ借りて最新環境で組み直す」方が、
  依存地獄を避けられて確実だった（重要な学び）。
