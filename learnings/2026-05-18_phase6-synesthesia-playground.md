# Phase 6: 共感覚プレイグラウンド（音 → 画像）

日付: 2026-05-18
Notebook: `notebooks/phase6_synesthesia_playground.ipynb`
実行環境: Kaggle T4 GPU

## やったこと

「音」を ImageBind でベクトル化し、Phase 3 の Stable unCLIP で画像を生成した。
プロジェクト名 *synesthesia（共感覚）* を文字どおり実験。3モデル連結
（AudioLDM → ImageBind → Stable unCLIP）を順次ロードで実現。

## 結果

### 実験1: 音 → 画像

| 音 | 結果 |
|---|---|
| 犬の鳴き声 | ✅ 本物の犬の画像（くっきり）|
| 鳥のさえずり | ✅ 本物の鳥の画像（くっきり）|
| 車の音 | △ 抽象的（カーボン質感）|
| りんごをかじる音（AudioLDMで生成）| ✗ 抽象的なノイズ |

### 実験2: 音 ↔ りんご の補間

鳥の音のベクトル ↔ テキスト「a red apple」のベクトルを slerp。
→ 鳥 → 赤い鳥 → 真っ赤な鳥 → 赤い球 → りんご、と**なめらかに変化**。

## 気づき

- **音から画像が生まれた**。犬の声→犬、鳥のさえずり→鳥。音だけを手がかりに
  その正体の絵が出る、文字どおりの共感覚。
- **共通空間でも、音↔画像の結びつきの"強さ"は概念ごとに違う**。
  - 動物（犬・鳥）= 鳴き声と姿のペアが学習データに豊富 → 強く結びつき、像が明瞭
  - 「りんごをかじる音」= crunch 音は音響的に汎用的で、ImageBind 空間で
    「りんごの画像」付近に着地しない → 像を結ばない
  - → 「すべてが1つの空間に入る」と言っても、空間内の結びつきは一様でない。
- **補間が美しい**。音（聴覚）から果物（概念）へ、ベクトル空間を渡って連続変化。
  空間が連続・traversable であることが視覚的に確認できた。
- Phase 4（AudioLDM）と Phase 6 が「りんごをかじる音の生成」で接続された。

## 技術メモ

- 3モデル（AudioLDM / ImageBind / unCLIP）は T4 16GB に同時には載らないため、
  AudioLDM を先に使い `del`＋`empty_cache` で解放してから ImageBind+unCLIP をロード。
- ImageBind は VISION/TEXT に加え **AUDIO の後処理も Identity 化**し、
  生スケールの埋め込みを unCLIP に渡す（Phase 3 と同方針）。
- 音声は ImageBind 公式リポジトリ同梱の `.assets/*_audio.wav` を使用。
