# Phase 3: ベクトルから画像を生成する（ImageBind → Stable unCLIP）

日付: 2026-05-16〜17
Notebook: `notebooks/phase3_imagebind_unclip.ipynb`
実行環境: Kaggle T4 GPU x2

## やったこと

ImageBind（エンコーダ）の1024次元ベクトルを Stable unCLIP（デコーダ）に渡し、
ベクトルから画像を生成した。ビジョン忠実ルート（Option B）。

- 構成: `ImageBind huge` → 生の埋め込み → `diffusers/stable-diffusion-2-1-unclip-i2i-h`
- 検証: 純正unCLIP / 画像→画像 / テキスト→画像 / apple↔orange 補間

## 結果

| 生成 | 結果 |
|---|---|
| 画像→画像（りんご写真→ベクトル→画像）| ✅ 写実的な赤いりんご。ほぼ完璧 |
| テキスト→画像（"a red apple"→ベクトル→画像）| ✅ 赤いりんご状。周囲に文字化けの名残 |
| 補間（apple↔orange を slerp）| ✅ 赤→オレンジへ色が連続的に変化 |

## 気づき

### 「1つのベクトルから画像」が文字通り成立した
ImageBind の共通空間のベクトルが、Stable unCLIP で画像になった。学習不要
（次元1024一致＋両者とも OpenCLIP ViT-H ベース）で繋がった。

### モダリティギャップが「画質の差」として見えた
- 画像→画像はほぼ完璧（入力が画像なので unCLIP の学習分布に近い）
- テキスト→画像は赤りんご状になるが文字化けノイズが残る
- → ImageBind のテキスト埋め込みは画像埋め込みと完全には一致しない（modality gap）。
  その差が「生成画質の差」として目に見える形で現れた。

### 補間は色が連続変化
apple↔orange のベクトル補間で、生成画像の色が赤→オレンジへ滑らかに変化した。

## 詰まりどころ（5回の試行で解決）

1. **v1: モデルIDにアクセスできない（401）。** `stabilityai/stable-diffusion-2-1-unclip`
   は gated（ライセンス同意必須）。
2. **v2: 生成画像が全破綻。** 真因は **L2正規化（`F.normalize`）**。Stable unCLIP-H は
   「L2正規化していない生スケールの CLIP-H 埋め込み」を前提に学習されている。
3. **v3: 修正成功（radames ミラー使用）。** ImageBind の後処理を `nn.Identity()` 化し、
   生のヘッド出力（ノルム≈20）を渡して解決。
4. **モデル選定の調査（HF API + Codex）:**
   - `stabilityai/*` は全て 401 = 「存在するが gated」（404 = 不在ではない）。
   - 個人ミラー radames より、**diffusers 公式org の `diffusers/stable-diffusion-2-1-unclip-i2i-h`**
     （非gated・ViT-H・1024次元）が「公式・確実」な選択。HFトークン不要。
5. **v4: 公式org版にしたら画像が真っ黒。** SD2.1 の VAE は fp16 で NaN を出す既知バグ。
   公式org版には fp16専用の安全な重みが無い（fp32のみ）。
   → **v5: fp32 で読み込んで解決。**

## 技術メモ

- ImageBind の生埋め込みノルム: 画像≈20前後（後処理スキップ時）。
- `StableUnCLIPImg2ImgPipeline` に `image_embeds=` で直接ベクトルを渡せる。
- 補間は slerp（方向）＋ lerp（大きさ）で生スケールを保つ。
- **fp16 は SD2.1 VAE の NaN バグで真っ黒になる。fp16専用variantが無いモデルは fp32 で読む。**
- HuggingFace gated モデル: `stabilityai/...` 系は要トークン＋ライセンス同意。
  diffusers 公式org のミラーは非gatedで使える。
