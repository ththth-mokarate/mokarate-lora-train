# mokarate-lora-train

ai-toolkit (ostris) LoRA training image for SaladCloud GPU training:
**mokarate_face_v2** — a face LoRA for モカラテ (locked face f6, seed
880306) trained on MOSS-Image-Base (`arch: moss_image:base`, ConvRot
INT8 quantization), so Kromoss generations can keep her face.

Contents:
- `Dockerfile` — `pytorch/pytorch:2.9.1-cuda12.8-cudnn9-runtime` base,
  clones ostris/ai-toolkit and pip-installs its requirements, then bakes
  in the dataset, the training config, the file server and the
  entrypoint.
- `dataset/` — 28 PNG + 28 caption files (lora_dataset_v2: f6v4-recipe
  generations carrying the corrected bust shape; base scenes, the
  8-angle Qwen multi-angle set, dedicated face close-ups, and outfit /
  pose variety — opaque knit sweater, ribbed-knit one-piece dresses,
  walking and model poses; all user-reviewed).
- `mokarate_face_v2.yml` — sd_trainer LoRA config (rank 16, 2600 steps,
  layer 22 excluded via `ignore_if_contains`, matching the SLG skip;
  otherwise identical to v1).
- `server.py` / `entrypoint.sh` — the entrypoint starts a small file
  server first (so Salad's /ready probe passes and logs/checkpoints can
  be downloaded while training runs), runs `python run.py
  /app/mokarate_face_v2.yml`, writes a TRAINING_DONE marker with the
  exit code, and keeps serving files until the group is stopped.

Built by GitHub Actions (`.github/workflows/build.yml`): plain
`docker build` + push to GHCR under a per-run test tag, verification
(manifest size limits, ai-toolkit commit, dataset count, config files,
torch import), then promotion to the final tag by `crane copy` with a
digest-equality check.

Result: `ghcr.io/ththth-mokarate/mokarate-lora-train:train5`
(v1 was `:train4`, config `mokarate_face_v1.yml`, 21 images, 2000 steps.)
