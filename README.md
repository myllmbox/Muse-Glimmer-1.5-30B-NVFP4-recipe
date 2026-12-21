# Muse-Glimmer-1.5-30B-NVFP4 on one DGX Spark

### v1: [meta-models/Muse-Glimmer-1.5-30B-NVFP4](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4) on one box

One box, one model, three commands. Muse-Glimmer-1.5-30B-NVFP4 is Meta's 30B dense model — hybrid SWA/global
attention, 1M-token context, text + image + video in, text out, built-in reasoning. Drafts come from
[meta-models/Muse-Glimmer-1.5-30B-NVFP4-assistant](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4-assistant),
the model's 5-layer DFlash-2 block drafter (up to 15 draft tokens per step), served as shipped.

```
git clone https://github.com/myllmbox/Muse-Glimmer-1.5-30B-NVFP4-recipe
cd Muse-Glimmer-1.5-30B-NVFP4-recipe
./run.sh
```

One DGX Spark (128 GB unified memory) with Docker is all it needs. The first run downloads the weights (~19 GB:
17.4 GB model + 1.9 GB drafter — you need to accept the model's license on Hugging Face and have a token available
via `HF_TOKEN` or `hf auth login`), then boots in ~4–5 minutes (the video profile and kernel compile take a few
minutes once; later boots are faster). API on `http://<box>:8000/v1`; `.stop.sh` stops.

## What is in the image

`myllmbox/muse-glimmer-15-30b-nvfp4-vllm:v1` (`sha256:9daea2863da1884aa971a72cb2f65cfaf80ebe3006dd4e398376a6b3f7d0f392`)
— vLLM main `5abeebdb5` (2026-12-21, CUDA 13.2), FlashInfer 0.7.7 + cubin, Humming kernels, GB10 (SM121) fixes,
the drafter's linears in NVFP4, 16384-token prefill chunks, 4-bit embeddings. The details are compiled into the
image and not published.

## Measured

One DGX Spark, image v1, the shipped `recipe.yaml`:

| | |
|---|---|
| thinking-on request (pasture + fish), c=1: thinking / answer / peak | 45 / 113 / 192 tok/s |
| max context per request | 1,048,576 tokens |
| KV pool | 3,859,642 tokens (3.68 × 1M-token requests) |
| prefill, 128k-token prompt | 1,791 tok/s (73.4 s) |
| first token, 1k prompt | 0.63 s |
| same long prompt again (prefix cache) | 0.50 s first token at 128k (131,328 tokens cached) · 0.82 s at 256k (262,400 cached) |
| code planted in a 30k context, read back | right from fresh and cached context (TTFT 12.5 s cold / 0.28 s warm; 30,720 tokens cached) |

Throughput, one request and concurrent streams (`--ab-quick`, thinking off, 20 s warm-up + 100 s):

| prompt | c=1 | c=2 | c=4 | c=6 | c=8 | c=12 | c=16 |
|---|---|---|---|---|---|---|---|
| code (TypeScript) | 37 | 74 | 128 | 186 | 227 | 277 | 297 |
| mixed | 50 | 81 | 155 | 214 | 242 | 303 | 319 |
| structured (JSON) | 47 | 87 | 125 | 166 | 208 | 220 | 230 |
| prose | 26 | 54 | 88 | 122 | 151 | 180 | 206 |

Prefill, cold prompt (`--prefill`): 1k 2,185 · 8k 2,642 · 16k 2,575 · 32k 2,439 · 64k 2,182 · 128k 1,791 ·
196k 1,523 · 262k 1,325 tok/s. Decode at 262k context: 19 tok/s.

## Tuning

- Thinking: `reasoning_effort` low | medium | high | xhigh (default xhigh — there is no off switch).
- Longer context: lower `max-model-len` to free KV for more concurrent requests.
- Image / video: 1 image and 1 video per prompt; video is sampled at 2 fps up to 600 frames (5 min).
- Host: `./tune-host.sh` — the one recommended root setting (`vm.compaction_proactiveness=0`).

## Credits

Muse-Glimmer-1.5-30B and its DFlash-2 drafter by Meta; vLLM, FlashInfer, Humming kernels; recipe and GB10 patches
by myllmbox.
