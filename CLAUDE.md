# synesthesia プロジェクト

latent space を直接触るマルチモーダルAIの自由研究。
日本語で会話する。

## 目的

1つの意味ベクトルから、画像・音声・動画・3Dモデルを引き出す体験を通して、
「ベクトルで世界を表現する」という現代AIの本質を手を動かして理解する。

## 作業環境

- GPU: Kaggle 無料枠（T4 単体で十分。本プロジェクトは推論中心でマルチGPU不要）。ローカルPCはブラウザのみ
- ローカルでは notebooks/ の閲覧・編集、learnings/ へのメモ、git管理を行う
- 重い計算はすべて Kaggle 側
- モデル重みは一度DLしたら Kaggle Dataset 化し、以降アタッチして再DLを避ける（環境選定の判断は learnings/2026-05-16_kaggle-environment-decision.md 参照）

## ワークフロー

1. Kaggle で Notebook を作成・実験（Settings で GPU T4 を有効化）
2. File > Download .ipynb で notebooks/ に保存
3. 学び・気づきを learnings/YYYY-MM-DD_*.md に記録
4. git commit（outputs/ は .gitignore で除外済み）

## ロードマップ

| Phase | 内容 | モデル |
|-------|------|--------|
| 1 | 概念をベクトル化 | ImageBind |
| 2 | マルチモーダル類似度 | ImageBind |
| 3 | ベクトル→画像 + latent補間 | Stable Diffusion v1.5 |
| 4 | ベクトル→音声 | AudioLDM |
| 5 | ベクトル→3Dモデル | Shap-E |

## メモ

- 実験で latent ベクトルは必ず print して中身を観察する
- 概念の補間（りんご→オレンジ等）で空間の連続性を体感する
- 面白い結果は learnings/ に記録し、後で記事化も検討
