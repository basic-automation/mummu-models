# mummu-models

Model weights produced by Mummu's onboarding pipeline: checkpoints converted
to Mummu's standard block set (shifted-GEMM convs, gated DeltaNet in place of
LSTMs, dense layers split into experts).

Weights are published as **GitHub Release assets** (one release per model
version, tag `<model>-v<n>`), not committed to git. This repo holds each
model's `manifest.json` (source checkpoint, conversion passes, quality
scores, asset checksums) and the upstream licence.

Mummu fetches and caches these automatically; nothing here is needed by hand.

| Model | Source | Licence | Status |
|---|---|---|---|
| [kokoro](kokoro/manifest.json) (`kokoro-v1`): fine-tuned pruned vocoder | [hexgrad/Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) | Apache-2.0 | published |
