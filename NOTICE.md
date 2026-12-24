# Third-party notices

This repository ships two workflow graphs, one AI-generated picture and measurement tables. It ships no model weights.
The MIT licence in `LICENSE` covers our own files, not the models below.

"MiniMax H3 is licensed under the MiniMax H3 Community License Agreement, Copyright © 2026 MiniMax. All Rights Reserved."

**Powered by MiniMax H3.**

## Licence of the models

The H3 models and VAEs, the LightX2V LoRAs, the pi-H3 adapters, and Pika H3 Flex (measured only) are each distributed by its author under the MiniMax H3 Community License Agreement: https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE . That agreement has territorial and use restrictions, including for the EU, UK, South Korea and the US, so read it and obtain any authorization it requires from MiniMax before you run these files. This repository is not a licence and says nothing about what is permitted for you.

## Files the workflows load

Licences read on each model's own page on 23 December 2026.

| file or software | used for | licence | page read |
|---|---|---|---|
| `minimax_h3_fl2va_pruned_int8_convrot`, `minimax_h3_video_vae_int8_convrot`, `minimax_h3_audio_vae_fp32` | both workflows | MiniMax H3 Community License | https://huggingface.co/Comfy-Org/MiniMax-H3 and https://huggingface.co/MiniMaxAI/MiniMax-H3 |
| `qwen3vl_32b_minimax_h3_nvfp4_awq` (text encoder) | both workflows | The repository it is downloaded from declares the MiniMax H3 Community License. The base model, Qwen3-VL-32B, is Apache-2.0 on its own page. | https://huggingface.co/Comfy-Org/MiniMax-H3 and https://huggingface.co/Qwen/Qwen3-VL-32B-Instruct |
| `minimax_h3_fl2v_turbo_4step_v1.0_768p_comfyui_bf16` (LightX2V 4-step LoRA) | main workflow | MiniMax H3 Community License | https://huggingface.co/lightx2v/MiniMax-H3-Turbo |
| `pi_h3_1_5_2step_dwd_adapter_int8_convrot`, `pi_h3_1_5_4step_dwd_adapter_int8_convrot` | pi-H3 workflow | MiniMax H3 Community License | https://huggingface.co/Lakonik/pi-H3 |
| ComfyUI-piFlow (custom node, and the example the pi-H3 workflow is adapted from; we modified that example) | pi-H3 workflow | Apache-2.0 | https://github.com/Lakonik/ComfyUI-piFlow |
| ComfyUI, including the Model Sparse Attention node | runs both | GPL-3.0 | https://github.com/Comfy-Org/ComfyUI |

The LightX2V training code at https://github.com/ModelTC/MiniMax-H3-Turbo is Apache-2.0; that is the code, not the LoRA weights.

## Also measured, not needed by the workflows

| file or software | licence | page read |
|---|---|---|
| Ref2VA trunk and `minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16` (LightX2V) | MiniMax H3 Community License | https://huggingface.co/Comfy-Org/MiniMax-H3 and https://huggingface.co/lightx2v/MiniMax-H3-Turbo |
| LightX2V FL2VA 4-step LoRA v1.3, ComfyUI file (tried, not used) | MiniMax H3 Community License | https://huggingface.co/lightx2v/MiniMax-H3-Turbo |
| Pika H3 Flex LoRA (reference-image pair) | MiniMax H3 Community License | https://huggingface.co/Pika-Labs/Pika-H3-Flex |
| Ref2VA-VSA custom node | Apache-2.0 (its LICENSE file) | the node's own repository |
| `fasth3_vsa_gate` (weights that node loads) | "other": the page links to FastVideo's licence file, which is a MiniMax H3 Community License | https://huggingface.co/barelymining/ComfyUI-MiniMax-H3-FastVideo |

## The picture

`example_first_frame.png` is AI-generated with a MiniMax H3 based pipeline. It shows a synthetic person who does not exist and was not made to resemble anyone.
