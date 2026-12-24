# Measurements

Measured on 22 and 23 December 2026.

## Conditions

- One RTX 4090 (24 GB, 350 W limit), a machine with 30 GB of system RAM, ComfyUI 0.49.3.
- 1344x768, 141 frames at 24 fps (5.9 s), unless a row says otherwise. Picture and sound generated together.
- Warm: a 39-frame throw-away run first. Time is the whole prompt as ComfyUI runs it, not only sampling.
- First-frame video in every set-up. One run per scene and set-up.
- Video VAE: the tables here and `runs.csv` are the first measurement, made with a different int8 build (SHA-256 `9bb2d96f218c76babd85e0611b85ca8fb330a90546c01a0005e8a58a59593410`) than the one Comfy-Org lists today. The re-check with Comfy-Org's file is summarised in the main README and is not in these tables.

## Scenes and seeds

Four scenes make the medians: waving (seed 5207), talking (5207), walking (1766580932), clapping (9001). Waving and talking share the first frame and seed, with different prompts. A fifth, a train (4103), and a second seed for clapping (9002) were run on some set-ups and are in `runs.csv` only. Prompts: [prompts.md](prompts.md).

## Seconds per clip, full card

| set-up | attention | waving | talking | walking | clapping | median |
|---|---|---|---|---|---|---|
| MiniMax H3 base, 20 steps | dense | 497.1 | 492.8 | 492.7 | 492.8 | **492.8** |
| MiniMax H3 base, 20 steps | sparse | 181.6 | 178.9 | 179.7 | 178.7 | 179.3 |
| FL2VA + LightX2V LoRA, 4 steps, shift 6 / 3 | dense | 125.3 | 123.5 | 124.6 | 124.0 | 124.3 |
| FL2VA + LightX2V LoRA, 4 steps, shift 6 / 3 | sparse | 63.5 | 61.3 | 62.1 | 61.4 | **61.8** |
| FL2VA + LightX2V LoRA, 4 steps, default shift | dense | 125.5 | 124.7 | 125.8 | 125.9 | 125.7 |
| FL2VA + LightX2V LoRA, 4 steps, default shift | sparse | 62.5 | 61.7 | 62.2 | 62.0 | 62.1 |
| Ref2VA + LightX2V LoRA, 4 steps, fp16 video VAE | dense | 132.0 | 131.3 | 132.4 | 131.6 | 131.8 |
| Ref2VA + LightX2V LoRA, 4 steps, int8 video VAE | sparse | 58.2 | 58.0 | 59.1 | 58.2 | 58.2 |
| Ref2VA-VSA + LightX2V LoRA, 4 steps | VSA 0.75 | 84.6 | 84.5 | 85.3 | 84.6 | 84.6 |
| pi-H3, 4 steps | sparse | 53.8 | 56.4 | 54.2 | 53.6 | 54.0 |
| pi-H3, 2 steps | sparse | 38.6 | 38.7 | 39.3 | 38.4 | 38.6 |

- "Sparse" is ComfyUI's Model Sparse Attention, `spark-attn`, keep 20 %.
- The dense shift 6 / 3 figures are a rerun: in the first pass saving the file took 10 to 12 s instead of about 4 because the machine was busy with something else (totals 133 to 135 s, same sampling time). The first pass is left out of `runs.csv`.
- "Ref2VA-VSA" is a separately installed custom node. Its sparsity setting is not the same as keep 20 %.

## Reference images (one synthetic character, one reference sheet)

Ref2VA + Pika H3 Flex LoRA, 6 steps, fp16 video VAE, seed 5207, one run per shot.

| shot | dense | sparse |
|---|---|---|
| front | 186.5 | 88.3 |
| three-quarter | 185 | 89 |

By eye, the person, clothes and earrings stayed the same; details of the room changed (a cushion and the mugs in the three-quarter shot).

## Part of the card held back

Every run is in `runs.csv` (group "memory held back"), including the attempts that did not get under their limit. One 24 GB card with `--reserve-vram`; **not a real smaller card**. `--reserve-vram` is a soft budget, so what counts is the measured peak of the ComfyUI process.

## What was seen (by an AI agent looking at sampled frames, not blind)

First seed of each scene. The two added seeds for the 4-step LoRA, with and without the node, are summarised under Limits in the main README.

| set-up | what broke |
|---|---|
| The sparse node with the 4-step LoRA | no clip looked worse than its dense twin in the four scenes |
| Base | soft, partly fused fast hands; slightly more so with the sparse node |
| FL2VA + LoRA | the worst hands in the clapping scene, with and without the node |
| Ref2VA + LoRA | hands the most solid, fingers can fuse; pushes in on the walking man against the prompt |
| Ref2VA-VSA | fuses less, interlocks fingers; strongest push-in, and leans towards the lens in the talking scene |
| pi-H3 | fast hands turn see-through; at 2 steps slightly worse, waxy face in the walking scene |

Sound was not judged by ear.
