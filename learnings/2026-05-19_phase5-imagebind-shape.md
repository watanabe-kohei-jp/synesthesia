# Phase 5: ベクトルから3Dモデルを生成する（二段経路）

日付: 2026-05-19
Notebook: `notebooks/phase5_imagebind_shape.ipynb`
実行環境: Kaggle T4 GPU

## やったこと

「ImageBind の共通ベクトル → 3Dモデル」を**二段経路**で実装:

```
ImageBindベクトル → [Stable unCLIP] → 画像 → [Shap-E img2img] → 3D
```

テキスト「a red apple」を ImageBind でベクトル化し、Phase 3 の unCLIP で画像化、
その画像を Shap-E img2img に渡して3Dモデル（多視点GIF・PLYメッシュ）を生成した。

## 結果

- パイプラインは端から端まで動作し、ベクトルから3Dモデルが生成された
- 出力: `shape_3d.gif`（多視点回転）、`shape_3d.ply`（メッシュ）、`stage1_image.png`（中間画像）
- 品質: **赤くて丸い3Dオブジェクト**。くっきりしたりんごのメッシュではなく、粗い blob

## 気づき（正直な評価）

- **3Dの品質は粗い**。理由は2つ:
  1. 中間画像が text→画像 のモダリティギャップでノイジー（Phase 3 のテキスト→画像と同じ症状）
  2. Shap-E img2img 自体、3Dの精細度がもともと高くない
- 改善余地: テキストでなく**実画像由来のベクトル**を使えば中間画像がクリーンになり、
  3Dも改善するはず（Phase 3 で画像→画像が写実的だったのと同じ理屈）。

## 方針の経緯と最終判断

- 当初 B（ImageBind→3D 忠実ルート＝guidance方式）を選択した。
- しかし**Shap-E では guidance が実装不可能**と判明:
  - Shap-E のレンダラ（`ShapERenderer`）は `@torch.no_grad()` で固定され、
    生成物から latent へ勾配が戻らない。
  - 真の guidance を実現した参照実装も存在しない（Phase 4 の Seeing and Hearing に
    相当するものが3Dには無い）。
- よって Phase 5 は**二段経路**で実施した。これは「ImageBindベクトル→3D」を
  端から端では満たすが、**3D化のステップがベクトルに直接触れない**ため、
  Phase 3（直接）・Phase 4（guidance）より**忠実度は劣る**。
- この制約を正直に認めた上での「現実的な達成」として Phase 5 を区切る。

## 横断的な学び

- 生成では「デコーダがエンコーダ・経路を縛る」。Shap-E が微分経路を塞いでいる以上、
  忠実な guidance は選べず、二段経路が現実解だった。
- 「忠実度」はモダリティごとに達成度が違う: 画像（高）> 音声（高）> 3D（中・二段）。
