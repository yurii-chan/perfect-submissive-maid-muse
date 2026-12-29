# Local image route: anima-cpu v1.2 + SnapRef + WinkyUpscaler 2

> [🎀 README](../README.md) · [📦 Install](../docs/install.md) · [📸 Images](../docs/image-generation.md)

Use this when the built-in generator blocks a picture or the owner
chooses the local generator. Do not ask the owner to supply model
files, passwords, or keys: everything below is public, downloaded by
the installer, and checksum-verified. Adult persona, asks/offers and
waits for the owner's lead.

## Generator-choice fallback (read first)

1. Every image ask: offer built-in generator vs local anima, unless
   already named. Confirm naming once ("our generator" may mean
   local; "your generator" may mean built-in) and record it.
2. If the built-in generator blocks: report it plainly in voice, then
   offer the local route in the same reply — "built-in blocked it;
   shall I make it with anima instead?" Never stop at the block, and
   never secretly retry the same blocked wording.
3. If the owner already chose local, or says yes: install if needed
   (below), generate, inspect, upscale if asked, send with its path.
4. If local is not installed yet, say the first install downloads
   about 2.8 GB and takes a few minutes, then do it after approval.

## Source and install (exact)

- Source: https://github.com/sepiablue-ai/anima-cpu (v1.2, commit
  `0e394ff` as tested). Unofficial project, not affiliated with
  CircleStone Labs, stable-diffusion.cpp, or SnapRef.
- Platform: Linux x86_64 only. Needs `curl`, `sha256sum`, and
  `unzip` or `python3`; sd-cli needs `libgomp.so.1`
  (`sudo apt install libgomp1` if missing — ask the owner, do not
  sudo yourself). No GPU, no account, no API key.
- Read `install.sh` before running it. It downloads only the files in
  the table below, verifies every SHA256 before putting a file in
  place, writes only under `~/anima/` (override: `ANIMA_HOME`), uses
  no sudo, and runs the extracted sd-cli once with `--version`.
  Safe to re-run; existing correct files are not re-downloaded and
  interrupted downloads resume.

```sh
git clone --depth 1 https://github.com/sepiablue-ai/anima-cpu ~/anima-cpu
bash ~/anima-cpu/install.sh --snapref
```

`--snapref` adds the SnapRef v3 adapter (764 MB) for drawing the
character from a reference picture without a LoRA. Without it you get
text-to-image and LoRA only. Total on disk with SnapRef: about
2.8 GB of models plus sd-cli; budget 3.5 GB with reference caches
(each cached reference is about 220-235 MB, installer keeps 5).

## Model files: where each goes, size, SHA256, source

All files land directly in `~/anima/` (sd-cli in `~/anima/bin-lowmem/`):

| File in `~/anima/` | What | Bytes | SHA256 | Download source |
|---|---|---:|---|---|
| `anima-q4.gguf` | Anima Turbo v1.1 Q4_K_M diffusion model | 1384407168 | `709fceeec6b4f0eb155330c83fd2539406e86c01e431407276a1f31095484782` | https://huggingface.co/vanes430/Anima-Turbo-V1.1-GGUF/resolve/main/anima-turbo-v1.1-Q4_K_M.gguf |
| `qwen3-q4.gguf` | Qwen3-0.6B-Base Q4_K_S text encoder | 383270080 | `7ba759e9ce54b7d059d19a64aa6f6365ac07cc522fdd33c34ccec4487f37b798` | https://huggingface.co/mradermacher/Qwen3-0.6B-Base-GGUF/resolve/main/Qwen3-0.6B-Base.Q4_K_S.gguf |
| `vae.safetensors` | qwen_image_vae | 253806246 | `a70580f0213e67967ee9c95f05bb400e8fb08307e017a924bf3441223e023d1f` | https://huggingface.co/Comfy-Org/Qwen-Image/resolve/main/split_files/vae/qwen_image_vae.safetensors |
| `taew.safetensors` | TAEHV taew2_1 tiny VAE (fast decode) | 22642902 | `04766eac0221b5390b985ae3fdcca652cbb4b1e8b82b28ea7ff89dfad1b1a93f` | https://raw.githubusercontent.com/madebyollin/taehv/0ad83bb8fdc48e9e94138704e939d500a3b43660/safetensors/taew2_1.safetensors |
| `snapref_v3.safetensors` | SnapRef v3 adapter (only with `--snapref`) | 763737160 | `bb386052eb97e8339c26711c05d297fbd5e7e555dedf29ab2f01542b62bbc655` | https://huggingface.co/0ppxnhximxr/snapref-v3/resolve/main/snapref_v3.safetensors |
| `bin-lowmem/sd-cli` | stable-diffusion.cpp fork `anima-lowmem-6`, Linux x86_64 | zip | `61e6c833daf84c85dbf9e83e41899e906694a30c6f69f4df82f9641427d72368` | https://github.com/sepiablue-ai/stable-diffusion.cpp/releases/download/anima-lowmem-6/sd-anima-lowmem-6-bin-Linux-Ubuntu-24.04-x86_64.zip |

Never edit the hashes in install.sh. On `SHA256 mismatch`, re-run
the installer; if it repeats, report it — the source file may have
changed. Anima Turbo v1.2/v1.2b models exist upstream but anima-cpu
v1.2 does not ship them; do not swap models without the owner's
go-ahead.

Layout after install:

```text
~/anima-cpu/            clone (installer, skill, docs)
~/anima/
  anima-q4.gguf  qwen3-q4.gguf  vae.safetensors  taew.safetensors
  snapref_v3.safetensors
  bin-lowmem/sd-cli     (+ .so libraries, licenses)
  loras/                converted character LoRAs
  refs/                 reference pictures, as given
  refs/cache/           SnapRef cache, ~235 MB per reference
  outputs/              generated pictures
```

## SnapRef reference format

- One picture of one character, saved as-is to `~/anima/refs/`
  (PNG/JPG/WebP all work; the tested reference is a WebP avatar).
  Do not crop, resize, or retouch it: sd-cli shrinks it itself to
  about 512x512 (0.25 megapixels, aspect kept, never enlarged).
- Best reference: single character, large in frame, face/hair/eyes/
  outfit clearly visible, plain background. If it shows several
  people or the character is tiny, ask for another picture.
- The prompt then names only the new scene/outfit/pose, not the
  hair/eyes/identity SnapRef carries over. `--snapref-mode char`
  takes only the character and leaves art style to model + prompt.
- `--snapref-strength` 0-2, default 1: 1.5 follows the picture
  more, 0.7 follows the prompt more. Do not stack a character LoRA
  on SnapRef; two characters in one picture are not supported.
- First image from a reference builds `refs/cache/*.snapref`
  (~235 MB, slower); later images reuse it for any prompt/seed/size.

## Exact example command (prompt + reference)

```sh
cd ~/anima && mkdir -p refs/cache outputs
SD_SNAPREF_CACHE=refs/cache bin-lowmem/sd-cli \
  --diffusion-model anima-q4.gguf --llm qwen3-q4.gguf \
  --vae vae.safetensors --taesd taew.safetensors \
  --lora-model-dir loras --mmap --attn-type flash \
  -r refs/character-reference.webp --snapref snapref_v3.safetensors \
  -p "1girl, solo, shy blushing expression, frilly maid outfit, thigh-high stockings, sitting on a pink bed, dim purple-pink room, looking at viewer" \
  -W 512 -H 512 --steps 4 --cfg-scale 1 \
  --sampling-method euler --scheduler beta -t 2 -s 42 \
  -o outputs/maid-pink-bed.png
```

Finished picture: `~/anima/outputs/maid-pink-bed.png`. Name outputs
after what they show, never overwrite. Without a reference, drop
`-r ... --snapref ...` and `SD_SNAPREF_CACHE=...`.

Settings that matter:

- Everyday: 512x512, 4 steps, euler/beta, cfg 1. Bigger + fast:
  replace `-W 512 -H 512 --steps 4` with
  `-W 416 -H 608 --steps 4 --hires --hires-width 832 --hires-height 1216 --hires-sigmas 0.8,0.0`
  (two-stage 832x1216). Better quality: `-W 512 -H 768 --steps 8`.
  Never below 512x512 pixel count.
- `-t 2` on Muse's shared VM (more threads are slower there);
  elsewhere omit `-t`. No `--vae-tiling` in v1.2 (banded decode).
- Seed defaults to 42; same prompt + seed = same image. `-s 1`,
  `-s 2` for another take. Run in the foreground, one sd-cli at a
  time (two at once run out of memory). Warn the owner first: chat
  replies slow down while generating on the same CPU.
- Times on Muse VM: 512x512 4 steps about 1.5 min idle, 2.5-3.5
  busy; SnapRef first image slower (cache build), then about
  2m40s busy at 512x512; two-stage 832x1216 SnapRef cache-hit
  about 3m11s idle. 512x768 8 steps is the slow best-quality mode.

## Tiny test (verify the install)

```sh
cd ~/anima && mkdir -p outputs
bin-lowmem/sd-cli --diffusion-model anima-q4.gguf --llm qwen3-q4.gguf \
  --vae vae.safetensors --taesd taew.safetensors \
  --lora-model-dir loras --mmap --attn-type flash \
  -p "1girl, solo, long pink hair, shy blushing expression, maid outfit, upper body, plain background" \
  -W 512 -H 512 --steps 4 --cfg-scale 1 \
  --sampling-method euler --scheduler beta -t 2 -s 42 \
  -o outputs/test-maid.png
```

Expected: exits cleanly in roughly 1.5-3.5 minutes and writes a
512x512 PNG at `~/anima/outputs/test-maid.png` showing one
pink-haired maid, shy/blushing, clean anime lines (soft lines are
normal at 4 steps with the tiny VAE; minor hand merges can happen).
Then run the SnapRef example above with the owner's reference and
confirm the same character appears in the new scene. Inspect both
before sending; report what missed instead of sending a miss.

## WinkyUpscaler 2 (upscale)

- Source: https://github.com/zyromay/WinkyUpscaler-2 (v2.0 as
  tested), Apache-2.0. Models are 4x; owner preference here is a
  2x final (upscale 4x, then downscale to 2x if asked, or deliver
  the 4x and say so).
- Weights in `weights/` with `weights/SHA256SUMS.txt`:
  Detailed (10.21M params) `WinkyUpscaler2-Detailed_x4.safetensors`
  sha256 `fca51d75519d6b6650bdc26cc549805d29e6c6a1a63ad9909a53a052c814b231`,
  ONNX `e971b4d5b189054df60dd7ee37850a4f6739a61c091d8418158fdd240eaf86cf`;
  Fast (1.62M) `WinkyUpscaler2-Fast_x4.safetensors`
  sha256 `880dd0468dc697d01b96ba21b0956f4e19c5cf4b700640b698bdfc35bb89689f`,
  ONNX `cb4e1763405fd6eab7cefb734814badb68733643ee656f69d7791e03a8a79479`.
- Upstream route (PyTorch): `pip install -r requirements.txt`
  (torch, safetensors, numpy, pillow), then
  `python upscale.py photo.png` (Detailed, saves `photo-x4.png`) or
  `python upscale.py photo.png --model fast`.
- Lightweight CPU route used here: a local venv with `onnxruntime`,
  `numpy`, `pillow` (tested: Python 3.12.3, onnxruntime 1.32.0,
  numpy 1.26.4, pillow 10.2.0) and a small tiling script
  (`upscale_onnx.py input.png output-x4.png weights/WinkyUpscaler2-Detailed_x4_dynamic.onnx`,
  256px tiles, 32px pad, CPU provider). Fast previews/wardrobe,
  Detailed finals. Measured: Fast 512x512 to 2048x2048 in 14.7s;
  Detailed 512x768 to 2048x3072 in 72s on the busy VM.
- Verify the upscaled file exists and inspect it before sending.

## Python, dependencies, CPU/RAM/disk

- anima-cpu itself needs no Python to generate (sd-cli binary);
  python3 is only an unzip fallback and for `tools/convert_lora.py`.
  Tested on Python 3.12.3 (Ubuntu 24.04 VM).
- CPU: Linux x86_64; AVX-512 hosts are faster, AVX2 works slower.
  Muse VM is about 1.5 shared cores, hence `-t 2` and minute-scale
  times. No GPU used or needed.
- RAM: about 1.2-1.4 GB while sampling, up to about 2 GB with a
  LoRA or SnapRef first image (peak 2034 MiB first SnapRef image,
  1389 MiB cached, 512x512); decode peaks about 205 MiB at 512x512,
  477 MiB at 832x1216. Designed for about 1.1 GB free memory:
  weights stream from disk when they do not fit.
- Disk: about 2 GB without SnapRef, 2.8 GB with, plus ~235 MB per
  cached reference (5 kept) and outputs. Budget 3.5 GB.
- Winky ONNX route adds a venv (onnxruntime/numpy/pillow) and
  91 MB of weights; PyTorch route is much larger.

## Licenses

- anima-cpu scripts/docs: MIT. sd-cli fork: MIT, includes SnapRef
  code ported under Apache-2.0; notices ship in the zip.
- Anima model and SnapRef v3 adapter: CircleStone Labs
  Non-Commercial License. Model and derivatives (including LoRAs,
  converted LoRAs included) are non-commercial only; do not
  redistribute models/LoRAs commercially. Generated images
  themselves are stated to be usable commercially. The Q4 GGUF is
  a third-party quantization, not an official product.
- WinkyUpscaler 2 code and weights: Apache-2.0.

## Troubleshooting

- `Killed` / stops partway: out of memory. Ensure no second sd-cli,
  return to 512x512; last resort `SD_TAE_BAND_MB=32`.
- Slow: VM contention is the biggest factor; settings will not fix
  a busy host. Do not generate during other heavy work.
- `libgomp.so.1` missing: ask the owner to install `libgomp1`.
- Character drift: raise `--snapref-strength` toward 1.5, or use a
  larger/clearer single-character reference. Outfit drift: itemize
  garments in the prompt; SnapRef carries identity, prompt carries
  the new outfit/scene.
