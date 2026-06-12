# Phase 11e — Caltech-101 (~2.3× resize) で resize artifact 切り分け

日付: 2026-06-13
状態: 完走 (1 回 push で成功)、**重要な発見**: Phase 11c-bis の equivalence 不合格は resize artifact 由来の可能性が強く示唆された

---

## 一行サマリ

> **Caltech-101 (resize 倍率 2.3×) で `mid/t=200 vs mid/t=275` の equivalence test が ✅ 合格** (CI [-0.006, +0.029])。Phase 11c-bis (CIFAR-100, resize 16×) で不合格 (CI [-0.010, +0.083]) だった同一検定が、resize 倍率を下げただけで結果が変わった。**Phase 11c-bis の不合格の主因は resize artifact である可能性が強く示唆される**。「peak は logSNR ≈ 0 plateau」仮説が、検証した 1 dataset では equivalence test で支持された。

---

## 経緯

Phase 11c-bis (CIFAR-100、32→512 補間、resize **16×**) と Phase 11c (Tiny ImageNet、64→512、resize **8×**) で `mid/t=200 vs mid/t=275` equivalence test (δ=±0.03) が不合格 (CI 上限 +0.083) だった。原因候補は (1) dataset 特性 or (2) resize artifact。Phase 11e で **Caltech-101 (画像 ~200-400 native、shortest-side resize 512 + center crop 512、resize 倍率 ~2.3×)** で同じ検定をして切り分けを試みた。Codex 助言 (2026-06-09)「画像側の重要な limitation を潰す」方向。

## 設計

| 軸 | 値 |
|---|---|
| Dataset | Caltech-101 (101 class、`imbikramsaha/caltech-101`、BACKGROUND_Google 除外) |
| Resize | shortest-side 512 + center crop 512 (アスペクト比保持) |
| **Resize 倍率 (実測)** | **median 2.28×、mean 2.33×** (CIFAR の 16×、Tiny の 8× の 1/4-1/7) |
| Stage | 3 個: down_3, mid, up_0 (Phase 11c-bis と同一) |
| Timestep | 12 点 dense (Phase 11c-bis と同一) |
| log-SNR | Phase 11c-bis と同一定義 |
| **Primary ref** | `mid/t=275` (Phase 11c-derived preregistered logSNR target) |
| 事前指定 4 セル | mid/t=200, mid/t=275, down_3/t=275, up_0/t=275 (ref=mid/t=275) |
| Equivalence δ | ±0.03 (11c-bis と同じ) |
| N | train 20/cls × 101 = 2020, test 10/cls × 101 = 1010 |
| chance | 1/101 ≈ 0.0099 |

他 (SD load auto discovery, AttnProcessor, subprocess + 1-pass install, SDPA OFF, log-SNR 定義, equivalence_check, scheduler) は Phase 11c-bis と完全固定 → 比較性を確保。

---

## 結果

### acc_grid (3 stage × 12 timestep)

```
              t=100  t=150  t=175  t=200  t=225  t=250  t=275  t=300  t=325  t=350  t=400  t=500
  down_3      0.756  0.788  0.793  0.805  0.793  0.786  0.793  0.800  0.778  0.791  0.779  0.733
  mid         0.836  0.850 [0.864] 0.863  0.857  0.863  0.852  0.849  0.851  0.839  0.834  0.782
  up_0        0.795  0.807  0.822  0.810  0.808  0.810  0.815  0.822  0.791  0.797  0.779  0.737
```

mid stage は **t=100-400 で 0.834-0.864 と extremely broad plateau** (12 点中 11 点が 0.83+)。

### 主要メトリクス

| 項目 | 値 |
|---|---|
| exploratory best | `mid/t=175`, acc=0.864 |
| pixel baseline (64×64 downsample) | 0.216 |
| chance (1/101) | 0.0099 |
| best vs pixel | +0.649 sig (exploratory) |
| label-perm @ best | 0.0099 ≈ chance ✅ リークなし |

### 🟢 PRIMARY equivalence test — 合格

| 比較 | acc | diff | CI | sig | **equivalent (±0.03)** |
|---|---|---|---|---|---|
| **`mid/t=200`** (Phase 11a peak) | 0.863 | **+0.011** | **[-0.006, +0.029]** | ns | **✅ TRUE** |
| `mid/t=275` (ref) | 0.852 | 0 | — | — | — |
| down_3/t=275 | 0.793 | -0.059 | [-0.084, -0.036] | **sig 劣位** | ❌ |
| up_0/t=275 | 0.815 | -0.038 | [-0.058, -0.018] | **sig 劣位** | ❌ |

→ `primary_equivalence_passed: True`。**Phase 11c-bis の inconclusive zone (CI [-0.010, +0.083]) と Phase 11e の equivalent (CI [-0.006, +0.029]) の違いは CI 上限が +0.083 → +0.029 と大幅に縮まったこと**。これは resize 倍率の違いで説明される最も自然な解釈。

### random-init vs trained (mid stage で非常に大きい)

| cell | trained | random | gap |
|---|---|---|---|
| **mid/t=200** | 0.863 | 0.222 | **+0.642** |
| **mid/t=275** | 0.852 | 0.219 | **+0.633** |
| down_3/t=275 | 0.793 | 0.221 | +0.573 |
| up_0/t=275 | 0.815 | 0.209 | +0.606 |

Phase 11c-bis CIFAR-100 (+0.403) や Phase 11c Tiny (+0.255) より大幅に大きい。Caltech-101 は **SD v1.5 の事前学習データと意味カテゴリの重なりが特に大きい** ことを示唆 (animal, object, vehicle 等)。

---

## Phase 11c-bis との直接比較 (主目的)

| 観点 | Phase 11c-bis (CIFAR-100, **16× resize**) | Phase 11e (Caltech-101, **2.3× resize**) |
|---|---|---|
| `mid/t=200 vs mid/t=275` CI | **[-0.010, +0.083]** | **[-0.006, +0.029]** |
| diff | +0.036 | +0.011 |
| equivalence test 判定 | **❌ 不合格** | **✅ 合格** |
| 解釈 | inconclusive zone (Codex 助言「ns ≠ equivalence」) | **equivalent** |
| exploratory best | mid/t=200 (0.623) | mid/t=175 (0.864) |
| mid plateau の幅 | t=150-400 で 0.575-0.623 | **t=100-400 で 0.834-0.864 (broader)** |

→ **resize 倍率を 16× → 2.3× に下げると CI 上限が +0.083 → +0.029 と縮み、equivalence が成立する**。

---

## 仮説の進化

### Phase 11c-bis 後 (2026-06-09)
> 「mid plateau の存在は CIFAR-100 でも再現するが、peak の絶対位置は dataset 依存 (equivalence 不合格)」

### Phase 11e 後 (今)
> **「mid plateau の broad な高 acc 帯 (t=100-400, logSNR +2.1〜-0.30) は、検証した 1 dataset (Caltech-101) では equivalence test (δ=±0.03) で支持された。Phase 11c-bis の不合格は resize artifact 由来の可能性が強く示唆される」**
>
> - これは **Phase 10/11 全体の主張「peak 位置は dataset/タスク依存」を部分的に訂正する可能性**を持つ重要な観察
> - ただし single dataset での確認に過ぎず、Caltech-101 は SD 事前学習に非常に近いカテゴリ (random-init gap +0.64)
> - 別の高解像度 dataset (例: ImageNet1k 256+、Places365) で追試すれば、resize artifact 仮説 vs dataset 特性仮説の切り分けがさらに強化される

### Phase 10 + 11 全体への影響

Phase 11f (クロスモダリティ統合) で書いた「peak の正確な位置は条件依存」結論は、画像側について **「resize artifact を統制すると plateau の equivalence が成立する」** という追加観察で補強される。音響 (Phase 10) 側の「peak は L10 (3 ドメイン) vs L15 (NSynth) でタスク依存」の結論は影響を受けない (resize 概念が無い)。

統合総括 (`2026-06-09_phase10-phase11-cross-modality-summary.md`) は **本ファイルの観察を踏まえて将来 revise する余地** がある (現時点では override せず、Phase 11e revisions ノートで補足する形が透明)。

---

## 暫定的な解釈 (仮説段階)

### なぜ resize 倍率が peak 位置に影響するか
- SD v1.5 は 512×512 native で学習されている
- 低解像度を 512 へ補間で拡大すると、**「補間で生成された詳細」と「元から低周波の真の信号」**が混在する
- VAE encode の latent space は 512 native の自然画像分布に最適化されている
- **低 noise 域 (低 t、高 SNR)** では補間 artifact の影響が大きく、stage/timestep × accuracy の prediction が歪む
- 中等ノイズ域 (logSNR ≈ 0) では補間 artifact が noise に埋もれて影響が薄れ、peak が現れやすい
- CIFAR-100 (16× 補間) では低 t での artifact が peak を低 t 側 (t=200) へ寄せた可能性
- Caltech-101 (2.3× 補間) では artifact が小さく、より広い plateau になった可能性

→ 観察に基づく仮説、断定はしない。

---

## 限界

1. **single dataset** (Caltech-101) での確認。別の高解像度 dataset で追試の価値あり
2. **Caltech-101 と SD 事前学習の overlap が非常に大きい**: random-init gap +0.64、SD が「知っている」クラスを probe している可能性。ImageNet1k subset 等で確認すべき
3. resize 倍率が連続的に 16× → 8× → 2.3× で順に縮まる (CIFAR → Tiny → Caltech) ので、**「dataset 特性」と「resize artifact」を完全分離はできていない**。同じ Caltech-101 で異なる resize 倍率 (e.g., 32×32 へ downsample してから 512 へ補間) で対照実験すれば完全切り分け可能
4. **Caltech-101 自体に biased class distribution**: airplanes/Faces/Motorbikes に画像数集中、class 不均衡
5. Phase 11a/b/c 共通の限界 (single split, fused attn OFF, VAE stochasticity, 単一 seed) 継承

---

## 次の選択肢

| 候補 | 内容 | 価値 |
|---|---|---|
| **Phase 11e-bis (対照実験)** | Caltech-101 を 32×32 へ downsample してから 512 補間して同じ検定 → 同じ dataset で resize 倍率だけ変える、completely clean な切り分け | ★★★ (本研究の主張を最強化) |
| Phase 11e-extension | ImageNet1k 256+ subset で確認 (Caltech と別 dataset で resize 小) | ★★ |
| Phase 11f revisions | 統合総括に Phase 11e 観察を反映 (resize artifact 仮説を追加) | ★★ |
| Phase 12 | 動画/3D で 3rd モダリティ | ★ |
| 論文化 | Phase 11e の結果は論文の重要な構成要素になる | ★★ |

最も研究的価値が高いのは **Phase 11e-bis (対照実験)** — 同じ Caltech-101 を 16× resize で再実行すれば、「Caltech-101 でも 16× だと不合格」 or 「Caltech-101 では resize 倍率にかかわらず合格」かを直接見ることで、resize artifact 仮説を **完全に立証 or 反証** できる。

---

## 成果物

```
notebooks/phase11e_caltech_512native.ipynb       # 完走 notebook
scratch/kaggle-phase11e-output/
  phase11e_results.json                          # メトリクス + equivalence 判定
  phase11e_preds.npz                             # per-example preds
  phase11e_heatmap.png                           # 3×12 grid + logSNR 軸 + equiv フラグ
  z0_train.npy, z0_test.npy                      # VAE encoded latents (Caltech 512 native)
  run.py                                         # subprocess で走った script
```

### 関連コミット

```
bf9b830 feat: Phase 11e Caltech-101 512 native (resize artifact 切り分け)
```
