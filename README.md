# AURA: on-phone Laya model

These are the model files the AURA Android app downloads once. After that it runs Laya on the phone with no internet.

The files are in the [v1 release](../../releases/tag/v1):

| File | Size | Purpose |
|---|---|---|
| `manifest.json` | 1 KB | The list of files with their SHA-256 checksums. The app's model link points here. |
| `laya-mobile.onnx` | 488 MB | Laya typed-decisions in 8-bit (MatMulNBits block 32, int8 embeddings), for ONNX Runtime |
| `tokenizer.json` | 3.6 MB | The tokenizer (ModernBERT) |
| `rl_agent_config.json` | 1 KB | Decision-head settings |

Model link used by the app:
`https://github.com/Niteshd05/aura-laya-model/releases/download/v1/manifest.json`

The app resumes interrupted downloads and checks every file against its checksum before using it.

## Licence

Laya is by convaiinnovations (`convaiinnovations/laya`) and is licensed under Apache-2.0. This repository redistributes a quantized ONNX export of it, made for AURA.
