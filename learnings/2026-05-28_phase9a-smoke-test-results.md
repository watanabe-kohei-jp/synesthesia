# Phase 9a smoke test 結果 — Stable Audio Open Small の API 確定

日付: 2026-05-28
状態: 成功（CLI 自動ループ v9 で完走）

---

## 1. 確定した実行環境・ワークフロー

### CLI 自動ループ（確立）

```
ローカル編集 → kaggle kernels push → 自動 Save&Run → 
kaggle kernels status (polling) → kaggle kernels output (ログ取得) → 解析 → 修正
```

- **browser 不要**。v3→v9 まで全て CLI で自動デバッグできた
- `kaggle` CLI は `C:\Users\10new\AppData\Roaming\Python\Python313\Scripts\kaggle.exe`
- push 時は `$env:PYTHONUTF8=1` を設定（日本語 notebook の cp932 エラー回避）
- status 値: `KernelWorkerStatus.{RUNNING,COMPLETE,ERROR,CANCEL...}`

### Kaggle Secrets の挙動（重要）

- **Save Version (commit run) でも Secret は使える** — ただし Add-ons→Secrets で
  notebook に attach 済みであること。attach 前に走った commit は HTTP 400 で失敗する
- gated モデルは model-prep notebook で 1 回 DL → commit → その **committed output を
  `kernel_sources` で参照**するのが最善（Dataset 化すら不要）

### kernel_sources によるモデル共有

- `kernel-metadata.json` に `"kernel_sources": ["sfvvzax/synesthesia-phase9-model-prep"]`
- 参照先の committed output は `/kaggle/input/<kernel-slug>/` にマウントされる
- 例: `/kaggle/input/synesthesia-phase9-model-prep/sao-small/model.safetensors`
- → HF 認証・再 DL 不要、commit run でも動く

---

## 2. 依存インストールの罠と解法（Kaggle, Python 3.12）

stable-audio-tools の通常 install は不可。以下で解決:

```python
# k-diffusion/v-diffusion-pytorch は sampling 用で重い依存(dctorch→scipy)を引き
# Kaggle の numpy/scipy ABI を壊す → 入れずに import 時 stub する
!pip install -q einops-exts "alias-free-torch==0.0.6" "local-attention==1.8.6" \
    "vector-quantize-pytorch==1.14.41" "ema-pytorch==0.2.3"
!pip install -q --no-deps "stable-audio-tools==0.0.19"

import sys, types
for _n in ["k_diffusion", "v_diffusion_pytorch"]:
    sys.modules.setdefault(_n, types.ModuleType(_n))  # 空 stub (load/forward では未使用)
```

### ハマりどころ（時系列）

| 版 | エラー | 原因 | 対処 |
|---|---|---|---|
| v1 | install fail | 大 pip install が PyWavelets==1.4.1 (py312 wheel無) で中断 | - |
| v3 | einops_exts なし | 同上、コマンド全体中断 | model-building 依存のみ個別 install |
| v4 | numpy.char なし | pip が numpy/scipy を乱して scipy C 拡張破損 | - |
| v5 | dtype size changed | numpy<2.2 へ下げて ABI 不整合 | numpy を触らない |
| v6 | egg_info fail | constraints が古い setup.py 依存のビルドを誘発 | constraints やめる |
| v7 | TypeError(conditioner) | k_diffusion stub で load 成功、conditioner 入力形式違い | - |
| v8 | forward 全滅 | `model.model(cond=...)` は階層違い | signature introspect |
| v9 | **成功** | DiT 直接呼び出し | 下記の確定 API |

- **numpy/scipy は Kaggle base (2.4.6 / 1.16.3) を一切触らない**こと。ABI 整合が崩れる
- `flash_attn` なしの警告は出るが動作に影響なし

---

## 3. 確定した Stable Audio Open Small の構造・API

### モデル構造

```
model (ConditionedDiffusionModelWrapper)
├── model       (ConditionedDiffusionModel)
│   └── model   (DiffusionTransformer = DiT)  ← model.model.model
│       └── transformer.layers  [TransformerBlock × 16]  ← hook 対象
├── conditioner (MultiConditioner)
└── pretransform (VAE / AutoEncoder)
```

### config（model_config.json）

```
sample_rate  = 44100
sample_size  = 524288  (= 11.89 秒, stereo)
model_type   = diffusion_cond
model keys   = ['pretransform', 'conditioning', 'diffusion', 'io_channels']
```

### ロード（HF 不要・local）

```python
import json
from stable_audio_tools.models.factory import create_model_from_config
from safetensors.torch import load_file
BASE = "/kaggle/input/synesthesia-phase9-model-prep/sao-small"
cfg = json.load(open(f"{BASE}/model_config.json"))
model = create_model_from_config(cfg)
model.load_state_dict(load_file(f"{BASE}/model.safetensors"), strict=False)  # missing=0/unexpected=0
model = model.to("cuda").eval().half()
```

### conditioner（dict のリストを渡す）

```python
cond = model.conditioner(
    [{"prompt": "environmental sound", "seconds_total": float(SAMPLE_SIZE / SR)}],
    "cuda",
)
# 出力 (dict):
#   cond["prompt"]        = (emb (1,64,768), mask (1,64))   ← cross-attention 用
#   cond["seconds_total"] = (emb (1,1,768),  mask (1,1))    ← global 用
prompt_emb, prompt_mask = cond["prompt"]
sec_emb, _ = cond["seconds_total"]
```

### VAE encode + noise inject（RF）

```python
z0 = model.pretransform.encode(audio)        # audio: (B, 2, SAMPLE_SIZE) stereo
# z0 は latent。RF: t=0 data, t=1 noise
z_t = (1 - t) * z0 + t * eps                  # t: (B,) tensor, eps ~ N(0,1)
```

### DiT forward（確定シグネチャ）

```python
dit = model.model.model
out = dit(
    z_t, t,
    cross_attn_cond=prompt_emb,
    cross_attn_cond_mask=prompt_mask,
    global_embed=sec_emb.squeeze(1),          # (1,1,768) → (1,768)
)
# out: (1, 64, 256)
```

DiT.forward の主な引数:
`(x, t, cross_attn_cond, cross_attn_cond_mask, negative_cross_attn_cond,
  input_concat_cond, global_embed, prepend_cond, prepend_cond_mask,
  cfg_scale=1.0, ..., return_info=False, exit_layer_ix=None, **kwargs)`

→ `return_info=True` や `exit_layer_ix` も使える可能性（Phase 9b で層別取得の効率化に検討）

### hook で取れる中間 activation

```python
# transformer.layers[i] に register_forward_hook
# 出力 shape = (1, 257, 1024)   (seq_len=257 = 256 audio token + 1 prepend(global), dim=1024)
```

- **seq_len = 257**: 先頭 1 つは prepend された global token の可能性 → Phase 9b の pooling では
  audio token のみ（index 1: を mean）にするか、全体 mean かを比較検討
- **dim = 1024**
- GPU メモリ 1.29GB/16GB → **batch を 16〜32 程度まで上げられる**（feature 抽出を高速化）

---

## 4. Phase 9b への申し送り

1. ロード・conditioner・forward は本 notebook の確定 API をそのまま流用
2. ESC-50 audio を `(B, 2, 524288)` に前処理（mono→stereo 複製 + 11.89秒 pad/crop）
3. 3 layers × 3 timesteps グリッド: layer_ids=[4,8,12] は確認済み。timesteps=[0.2,0.5,0.8]
4. activation pooling: `mean over seq`（257 トークン）。先頭 global token 除外版も比較
5. batch を増やして VAE encode → DiT forward → feature を .npy キャッシュ
6. linear probe (LogisticRegression + StandardScaler) で 5-fold CV
7. ベースライン: log-mel / CLAP / random-init DiT / VAE latent (z0 を pool)
8. Speech Commands v2 で sanity check
