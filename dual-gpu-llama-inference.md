# Running two LLM brains on two mismatched GPUs

Notes from building a home inference server that serves a large text model and a
vision model at the same time, on two old datacenter GPUs, while still leaving
room for hardware video transcoding on the same box.

## The hardware

- **GPU A** — 24 GB, Pascal-class datacenter card (no video output, great VRAM/$)
- **GPU B** — 16 GB, Pascal-class workstation card (has the NVENC video encoder)

Two cards, different sizes, different jobs. Everything below is `llama.cpp`
servers driven by systemd.

## First attempt: one model, tensor-split across both cards

The obvious move with 40 GB total is to run one big model split across both
GPUs (`--tensor-split`, layer split). It worked, but:

- **Row/layer split was crash-prone** on this specific card pair under load.
- **Contention.** Any time the model touched GPU B, it competed with the video
  encoder I also wanted to run there.
- **No isolation.** One OOM took down the whole brain.

## What actually worked: one model per GPU, hard-isolated

Instead of splitting one model, run **two dedicated servers**, each pinned to a
single card with `CUDA_VISIBLE_DEVICES`:

```
GPU A (24 GB)  →  35B MoE text model (≈3B active params), 128K context, q8_0 KV
GPU B (16 GB)  →  9B multimodal model + projector, 64K context
```

- A **Mixture-of-Experts** model is the trick that makes the big card fly: 35B
  total parameters but only ~3B active per token, so it generates at dense-9B
  speed while reasoning like something much larger. Measured **~50 tok/s**
  generation on a deterministic harness (temp 0, fixed seed), ~750 tok/s prompt
  eval.
- The vision model gets GPU B **to itself**. It's small, so there's headroom
  left on that card for the NVENC video encoder — which uses dedicated encoder
  silicon, not the CUDA cores, so transcoding and inference genuinely coexist.

Key flags that mattered on the big model: `--no-mmap` (load straight into VRAM —
adds ~60–90 s to startup but avoids page-cache thrash), `q8_0` KV cache (halves
KV memory at 128K context with no quality hit I could measure), and reasoning
disabled by default (the model supports a thinking mode that silently eats your
token budget if you forget to turn it off).

## A thin router in front

Clients shouldn't care which port a model lives on. A small OpenAI-compatible
proxy sits in front and maps aliases → backends:

- legacy/text aliases → the 35B on its port
- `vision`, `multimodal`, etc. → the 9B on its port
- one health endpoint reports both backends

This meant adding the vision brain was **zero client changes** — existing
callers kept hitting the same router URL.

## Protecting the text brain during long jobs

The one resource the text and video paths *can* fight over is the 16 GB card's
memory if a transcode and the vision model both spike. A tiny throttle service
watches the text server's `/slots` endpoint and backs off heavy transcodes while
a long generation is in flight. Short clips coexist fine; only sustained encodes
get throttled.

## Takeaways

- For mismatched GPUs, **dedicate-per-card beats split-across-cards** unless you
  truly need one model bigger than any single card holds.
- **MoE is how you get big-model quality at small-model speed** on limited VRAM.
- `CUDA_VISIBLE_DEVICES` is the cheapest isolation you'll ever get — use it
  before reaching for anything fancier.
- Put a **router with stable aliases** in front from day one; it makes swapping
  and adding models invisible to everything downstream.
