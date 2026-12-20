# Basalt `v0.10.0` + Mistral 5 Flash 422B (PR #3503) — Prebuilt Linux x64 Blackwell (`sm_120`, CUDA 13)

Prebuilt community Linux x64 Blackwell (`sm_120`, CUDA 13.0) release archive of **[jesdga95/basalt](https://github.com/jesdga95/basalt)** compiled directly from **[PR #3503](https://github.com/jesdga95/basalt/pull/3503)** (`operantboog/basalt@mistral5-flash-422b-pr`, commit `2cf6e84`), adding full support for **Mistral 5 Flash 422B-A24B** (`NemoChonk-Flash-422B-A24B-Preview` & Uncensored derivatives) alongside all standard Basalt v0.10.0 models (Muse Glimmer 1.5, Mistral 5 Nano 95B, DeepSeek V4.1, Qwen 4, etc.).

## What's Inside (`basalt-v0.10.0-flash422b-linux-x64.tar.gz`)
- `bin/basalt` — compiled with CUDA 13.0 (`-DCMAKE_CUDA_ARCHITECTURES=120`, Release)
- `bin/basalt-bench` — benchmark binary
- `data/profiles/mistral5-92x512.prof` — 37×512 Flash 422B expert placement profile
- `data/draft-vocab/mistral5-flash-mtp.txt` — 32K Flash 422B MTP draft vocabulary
- `serve/` & `tools/convert/` (including `checkpoint_mistral5.py` with Flash 422B converter, verified 15/15 unit tests passed)
- `pyproject.toml`, `uv.lock`, `docs/models/mistral5.md`, `LICENSE`

## Quick Start (Linux x64 + NVIDIA Blackwell RTX 50-series / RTX PRO 6000)

```bash
curl -fL https://github.com/Everzin7/basalt-flash-422b/releases/download/v0.10.0-flash422b/basalt-v0.10.0-flash422b-linux-x64.tar.gz -o basalt.tar.gz
tar -xzf basalt.tar.gz
cd basalt-v0.10.0-flash422b-linux-x64
uv sync --frozen

# Serve any Mistral 5 Flash 422B .basalt pack (1M context, MTP spec=4):
./bin/basalt serve /path/to/Mistral-5-Flash-422B-MXFP4.basalt \
  --host 127.0.0.1 --port 8000 --kv fp8 --max-context 131072 --spec 4
```

## Convert a Mistral 5 Flash 422B Checkpoint to `.basalt`

Works with both official `mistralai/NemoChonk-Flash-422B-A24B-Preview` and `Xylolabs/NemoChonk-Flash-422B-A24B-Preview-Uncensored`:

```bash
python3 tools/convert/convert.py \
  --checkpoint ./NemoChonk-Flash-422B-A24B-Preview \
  --out ./Mistral-5-Flash-422B-MXFP4.basalt \
  --no-vision --workers 16
```

- Output size: **~224.5 GiB** (`--no-vision`) or **~228 GiB** (with Pixtral vision).

## Credits & License
- Upstream engine: [jesdga95/basalt](https://github.com/jesdga95/basalt)
- Flash 422B port: [PR #3503](https://github.com/jesdga95/basalt/pull/3503) (`operantboog/basalt@mistral5-flash-422b-pr`, commit `2cf6e84`)
- Compiled & verified on NVIDIA RTX PRO 6000 Blackwell (CUDA 13.0, `test_checkpoint_mistral5.py` passed).
