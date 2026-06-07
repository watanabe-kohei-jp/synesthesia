# Phase 11c — SD v1.5 U-Net timestep dense grid + log-SNR 軸

日付: 2026-06-08
状態: 完走 (1 回 push で成功、Phase 11b の brute-force path 探索コードを継承)

---

## 一行サマリ

> **Phase 11a/11b の post-hoc best (mid/t=200, mid/t=300) は単一の鋭い peak ではなく、t=200-350 (logSNR +1.1 〜 +0.03、SNR 約 3 〜 1) に広がる mid plateau の点だった**。confirmatory 検定 (mid/t=200 vs mid/t=300 が ns) でこれが直接示された。peak は logSNR ≈ +0.5 (SNR ≈ 1.7) 付近、つまり「信号と noise がほぼ等量〜やや信号優勢」の領域に集中。

---

## 経緯

Codex のレビュー (2026-06-08) で提案された「次の優先実験」を実装:
- timestep dense grid (peak 周辺 25 刻み)
- log-SNR 軸での解釈
- 事前指定セル (Phase 11a/11b の post-hoc best 由来) で confirmatory に検定
- exploratory best は winner's curse note 付き

## 設計

| 軸 | 値 |
|---|---|
| Dataset | Tiny ImageNet 200 (Phase 11b と同じ) |
| Stage | **3 個**: `down_3`, `mid`, `up_0` (Phase 11b plateau の中核) |
| Timestep | **12 点 dense**: `{100, 150, 175, 200, 225, 250, 275, 300, 325, 350, 400, 500}` |
| log-SNR | `log(α̅_t / (1-α̅_t))` を出力 + heatmap x 軸に併記 |
| **Confirmatory 4 セル** | `mid/t=200` (11a best), `mid/t=300` (11b best), `down_3/t=300`, `up_0/t=300`、ref=`mid/t=300` |
| **Exploratory** | post-hoc best (winner's curse note 付き) |
| N | train 2000, test 1000 (Phase 11b と同じ) |
| その他 | SD load auto discovery / empty prompt / AttnProcessor / subprocess + 1-pass install は Phase 11b 継承 |

---

## 結果

### acc_grid (3×12)

```
              t=100  t=150  t=175  t=200  t=225  t=250  t=275  t=300  t=325  t=350  t=400  t=500
  down_3      0.201  0.207  0.230  0.213  0.223  0.244  0.244  0.243  0.249  0.237  0.234  0.205
  mid         0.240  0.257  0.268  0.286  0.286  0.301 [0.306] 0.298  0.298 [0.306] 0.287  0.253
  up_0        0.180  0.214  0.221  0.216  0.245  0.248  0.262  0.252  0.267  0.248  0.249  0.220
```

mid stage の peak は **t=275 と t=350 で同値 0.306** (2 つの極大が並ぶ broad plateau)。

### log-SNR で見た peak の位置

| timestep | logSNR | acc (mid) | SNR 解釈 |
|---|---|---|---|
| t=100 | **+2.13** | 0.240 | 信号 >> noise |
| t=200 | +1.12 | 0.286 | 信号 > noise (Phase 11a best) |
| **t=275** | **+0.54** | **0.306** | best、SNR ≈ 1.7 |
| t=300 | +0.37 | 0.298 | 信号 ≈ noise (Phase 11b best) |
| **t=350** | **+0.03** | **0.306** | best と同値、SNR ≈ 1.0 |
| t=500 | -0.96 | 0.253 | noise > 信号 |

**peak 領域は logSNR ≈ +1.1 〜 +0.03 (SNR ≈ 3 〜 1)**、これは「信号と noise がほぼ等量〜やや信号優勢」。

### Confirmatory: 事前指定 4 セル (paired bootstrap n=2000, vs `mid/t=300`)

| cell | acc | diff | 95% CI | 判定 |
|---|---|---|---|---|
| **`mid/t=200`** (11a best) | 0.286 | **-0.012** | **[-0.041, +0.017]** | **ns** ✅ ←**mid plateau の直接確認** |
| `mid/t=300` (11b best, ref) | 0.298 | 0 | — | — |
| `down_3/t=300` | 0.243 | -0.055 | [-0.081, -0.028] | **sig** (mid > down_3) |
| `up_0/t=300` | 0.252 | -0.046 | [-0.072, -0.020] | **sig** (mid > up_0) |

→ **Phase 11a の peak (t=200) と Phase 11b の peak (t=300) は同じ plateau 内の異なる点**であることが confirmatory に示された (CI が 0 を跨ぐ)。「peak の dataset 間微移動」は plateau 内の偶発と解釈できる。

### Exploratory: post-hoc best (winner's curse note)

- `mid / t=275`, acc=0.306
- best vs pixel: +0.269, CI [+0.240, +0.299], sig (note: 36 セルから max 選択、CI 楽観的)
- label permutation @ best: 0.006 ≈ chance 0.005 ✅ (リークなし)

### random-init vs trained (confirmatory)

| cell | trained | random-init | gap |
|---|---|---|---|
| mid / t=200 | 0.286 | 0.050 | **+0.236** |
| mid / t=300 | 0.298 | 0.043 | **+0.255** |
| down_3 / t=300 | 0.243 | 0.038 | +0.205 |
| up_0 / t=300 | 0.252 | 0.040 | +0.212 |

→ 学習重みの貢献は mid 中心、Phase 11b と整合。

### 3 stage で peak 位置が微妙にズレる

| stage | argmax t | acc |
|---|---|---|
| mid | t=275, t=350 (同値) | 0.306 |
| down_3 | t=325 | 0.249 |
| up_0 | t=325 | 0.267 |

→ down_3/up_0 は mid よりやや高 t (lower SNR) 側に peak。**stage が変わると peak の timestep も微変動する**が、いずれも logSNR 0 付近に収まる。

---

## 仮説の進化

### Phase 11a/11b 時点
> 「SD U-Net の peak は mid / 中等ノイズ、ただし peak の正確な timestep は dataset により微変動」

### Phase 11c 後
> **「peak は単一でなく、mid stage で t=200-350 (logSNR ≈ +1.1 〜 +0.03) の broad plateau。Phase 11a/11b の post-hoc best は plateau 内の点を拾っていた」**
> 
> - peak の本質は **logSNR ≈ 0** 付近 (= SNR ≈ 1、信号と noise がほぼ等量) の領域
> - Phase 11a/11b/11c 共通: 「中段 stage + logSNR ≈ 0 域」で linear probe accuracy が高くなる
> - これは Codex の「peak の微移動は dataset/task 依存」と整合的: そもそも単一 peak ではなく plateau 内のランダムな argmax だった

---

## 暫定的な解釈

logSNR ≈ 0 で peak が出る背景:
- **信号 ≒ noise の境界領域**で、diffusion model の denoising 機構が最も「意味的な抽象化」を行う必要がある
- 信号 >> noise (低 t) では入力がほぼ clean なので、表現は入力の細部寄り
- noise >> 信号 (高 t) では入力情報がほぼ消失、表現は prior に支配される
- その境界 (logSNR ≈ 0) で「意味的に何が映っているか」を抽出する作業が最も active

ただし、これは **観察に基づく仮説段階** であり、断定はしない。理論的裏付けは別文献参照が必要。

---

## 主張トーン (Codex 助言反映)

- 「mid plateau は dataset/タスク内で reproducible」止め、**「普遍」と書かない**
- **confirmatory** (mid/t=200 vs mid/t=300 = ns) と **exploratory** (best/t=275) を明示分離
- best vs pixel sig は **winner's curse note** 付きで報告
- 解釈 (logSNR ≈ 0 peak の意味) は **仮説段階** とマーク

---

## 限界 (Phase 11b 訂正 learnings の項目を継承 + Phase 11c 固有)

1. N_test=1000 (200 class × 5 枚) は依然小さい
2. single split、k-fold やってない
3. 64→512 resize artifact
4. fused attention OFF
5. SD 事前学習分布と Tiny ImageNet の overlap
6. VAE encode stochasticity (latent_dist.mean だが)
7. 単一 seed (seed=42)
8. post-hoc best selection bias (36 セルから max、補正なし)
9. **3 stage のみ**: Phase 11b の 9 stage 全 grid と比較すると stage 軸の情報が薄い
10. **dataset 1 個 (Tiny ImageNet) のみ**: log-SNR ≈ 0 peak が CIFAR-100 でも同じ位置か未検証 → Phase 11c-bis (CIFAR-100 で同じ dense grid) が筋

---

## 次の選択肢

| 候補 | 内容 |
|---|---|
| **Phase 11c-bis** | CIFAR-100 coarse でも dense timestep grid を再実行し、logSNR ≈ 0 peak の dataset 跨ぎ再現性確認 |
| **Phase 11d (pool ablation)** | spatial mean vs max/mean+std で plateau が pooling artifact でないこと確認 |
| Phase 11e (512 native) | Caltech 等で resize artifact 検証 |
| Phase 11f (クロスモダリティ総括) | 11a/11b/11c + Phase 10 統合の記事化 |
| Phase 12 (動画/3D) | 3rd モダリティ |

Codex 推奨順は 11c → 11d → 11e → 11f → 12 だったので、**次は Phase 11d (pool ablation)** が筋。ただし Phase 11c-bis で logSNR ≈ 0 peak の dataset 跨ぎ確認を先に挟むのも価値あり (Phase 11c の最大発見が「peak は plateau」だったため、その plateau の logSNR 位置が dataset 不変かは重要)。

---

## 成果物

```
notebooks/phase11c_sd_timestep_dense.ipynb        # 完走 notebook
scratch/kaggle-phase11c-output/
  phase11c_results.json                            # メトリクス + log_snrs
  phase11c_preds.npz                               # per-example preds
  phase11c_heatmap.png                             # 3×12 grid (t/noise/logSNR x軸併記)
  z0_train.npy, z0_test.npy                        # VAE encoded latents
  run.py                                           # subprocess で走った script
```

### 関連コミット

```
6bf2ae4 feat: Phase 11c timestep dense + Phase 11b 主張トーン訂正 (Codex review 反映)
```
