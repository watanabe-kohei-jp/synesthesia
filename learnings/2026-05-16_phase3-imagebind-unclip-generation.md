# Phase 3: ベクトルから画像を生成する（ImageBind → Stable unCLIP）

日付: 2026-05-16
Notebook: `notebooks/phase3_imagebind_unclip.ipynb`
実行環境: Kaggle T4 GPU x2（約367秒で完走）

## やったこと

ImageBind（エンコーダ）の1024次元ベクトルを Stable unCLIP（デコーダ）に渡し、
ベクトルから画像を生成した。ビジョン忠実ルート（Option B）。

- 構成: `ImageBind huge` → 生の埋め込み → `radames/stable-diffusion-2-1-unclip-img2img`
- 検証: 純正unCLIP / 画像→画像 / テキスト→画像 / apple↔orange 補間

## 結果

| 生成 | 結果 |
|---|---|
| 画像→画像（りんご写真→ベクトル→画像）| ✅ **写実的な赤いりんご**。ほぼ完璧 |
| テキスト→画像（"a red apple"→ベクトル→画像）| ✅ 赤いりんご。ただし周囲に文字化けの名残 |
| 補間（apple↔orange を slerp）| ✅ 赤→オレンジへ**色が連続的に変化** |

## 気づき

### 「1つのベクトルから画像」が文字通り成立した
ImageBind の共通空間のベクトルが、Stable unCLIP で画像になった。
学習不要（次元1024一致＋両者とも OpenCLIP ViT-H ベース）で繋がった。

### モダリティギャップが「画質の差」として見えた
- 画像→画像はほぼ完璧（入力が画像なので unCLIP の学習分布に近い）
- テキスト→画像は赤りんごになるが文字化けノイズが残る
- → ImageBind のテキスト埋め込みは画像埋め込みと完全には一致しない（modality gap）。
  その差が「生成画質の差」として目に見える形で現れた。

### 補間は色が連続変化
apple↔orange のベクトル補間で、生成画像の色が赤→オレンジへ滑らかに変化した。
形は中間で宝石/指輪のような像に揺らいだが、色の連続変化は明確で、
「ベクトル空間が連続」を視覚的に確認できた。

## 詰まりどころ（3回の試行で解決）

1. **v1: モデルIDが存在しない。** `stabilityai/stable-diffusion-2-1-unclip` は gated。
   → 非gatedな公開ミラー `radames/stable-diffusion-2-1-unclip-img2img` に変更（HFトークン不要）。
2. **v2: 生成画像が全破綻**（文字だらけのポスター状）。
   → 真因は **L2正規化（`F.normalize`）**。Stable unCLIP-H は「L2正規化していない
   生スケールの CLIP-H 埋め込み」を前提に学習されている（`image_normalizer` が
   恒等変換なのが正常仕様）。ノルム=1 に潰すと分布外になり破綻していた。
3. **v3: 修正成功。** ImageBind の後処理（`modality_postprocessors`）を `nn.Identity()`
   に差し替え、L2正規化しない**生のヘッド出力**（ノルム≈20）を unCLIP に渡した。

## 技術メモ

- ImageBind の生埋め込みノルム: 画像≈22 / テキスト≈19（後処理スキップ時）。
- `StableUnCLIPImg2ImgPipeline` に `image_embeds=` で直接ベクトルを渡せる。
- 補間は slerp（方向）＋ lerp（大きさ）で生スケールを保つ。
- T4 16GB で `enable_model_cpu_offload()` を使えば ImageBind + unCLIP が同居可能。
