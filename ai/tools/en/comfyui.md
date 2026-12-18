---
related: [ai.tools.en, ai.tools-auto-edit.en, ai.start-route.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "ComfyUI for video: install order, first 5s, and when to stop"
summary: "ComfyUI is a node-based local studio. It is not required to make AI video; it is required when you want repeatability, privacy, or no per-second cost. If you have less than 16GB VRAM, do not start here."
lang: en
slug: "tools-comfyui"
section: "tools"
type: "ai"
level: "intermediate"
deep_minutes: 10
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/tools/comfyui/"
legacy_path: "/en/tools/comfyui/"
translation_key: "ai.tools-comfyui"
hero_eyebrow: "Tools & models / Tool guide"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"One local 5s clip + a hardware limit note + a decision: local or cloud.","Time":"2–4 hours","Cost":"¥0 + electricity","Level":"Intermediate","Not for":"8GB laptop, no NVIDIA GPU, or a deadline today."}
meta: ["Tool guide","TVCN AI Desk","Edited 2026-12-18"]
---
## Install order

| Step | Do | Check |
| --- | --- | --- |
| 1 | Install Python 3.11/3.12 + Git | python --version works |
| 2 | Clone ComfyUI, create venv | No global package conflicts |
| 3 | Install PyTorch CUDA build | torch.cuda.is_available() True |
| 4 | Install requirements | No red errors |
| 5 | Install ComfyUI-Manager | Manager button appears |
| 6 | Download Wan 2.2 5B + text encoder + VAE | Files in correct folders |
| 7 | Load official workflow | No missing nodes |
| 8 | Run 480p / 5s / batch 1 | One clip exports |

## First run settings

| Setting | Start | Why |
| --- | --- | --- |
| Resolution | 480p | Prove the pipeline before quality |
| Length | 5s / 49–81 frames | Short clips fail less |
| Batch | 1 | Isolate errors |
| Steps | Workflow default | Do not invent |
| Precision | FP16 / FP8 if tight | VRAM |
| Save | MP4 + seed + prompt | Reproducibility |

## When to stop using local

- You need 1080p/4K and your card is 16GB.
- You need a 30s shot: local 5s is the practical unit.
- You need exact label text: use H3 or post typography.
- You spend more time fixing nodes than editing.

## Stop conditions

If the first 5s clip cannot export, fix the environment before downloading more models. If it exports but looks worse than cloud, keep local for tests and cloud for finals. Do not buy a GPU before you have a finished video.

## Prerequisites

- NVIDIA 16GB+ (24GB comfortable)
- 32–64GB RAM
- 100GB free SSD
- Basic command line comfort

## Steps

1. Check GPU/RAM/SSD.
2. Install Python/Git.
3. Clone and create venv.
4. Install CUDA PyTorch.
5. Install requirements.
6. Install Manager.
7. Download Wan 5B.
8. Run 480p 5s.
9. Record time/VRAM.
10. Decide local vs cloud.

## Copy-ready prompts / settings

**First local test**

```text
A quiet room, wooden table by a window, a cup of hot water, steam rising.
Fixed medium shot, slight handheld.
Soft window light from the right, realistic texture.
5 seconds, 16:9, 24fps.
Negative: no people, no text, no camera roll, no overexposure, no plastic look.
```

## Checks

- ComfyUI opens without errors.
- CUDA is available.
- One 5s clip exports.
- You know your VRAM/time.
- You wrote a local/cloud decision.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| CUDA not available | CPU PyTorch | Reinstall CUDA build | Check driver |
| Missing nodes | Workflow/custom nodes | Install Manager | Use official workflow |
| OOM | Resolution/batch | 480p batch 1 | FP8/offload |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| Install | 2–4h | One time |
| 5s 480p | electricity | 8GB+ offload |
| 5s 720p | electricity | 16GB+ |

## Page basis

- Version and date: tool and model parameters were checked on checked 2026-12-18 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it. Next price and version review: 2027-01-01.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Downloads

- [ComfyUI setup log](../../assets/templates/en/comfyui-setup.md) Version/VRAM/time

## Next

Run Wan/LTX in [/models/wan-ltx/](../../models/zh/wan-ltx.md), or go back to [/en/tools/](index.md) to compare cloud tools.

**相关阅读**

- [Model matrix →](../../models/en/index.md)
- [H3 →](../../models/en/h3.md)
- [Budget →](../../start/zh/budget.md)

## Common failures and misconceptions

Common failures are VRAM out-of-memory errors, node-version conflicts and model files in the wrong folder; the misconception is assuming another user screenshot means your machine can run it. Record 1 minimal reproduction before installing dozens of plugins.

## Worked example

For example, on an 8GB laptop install ComfyUI plus one video node pack, render one 3-second 768p clip from a still image, and watch VRAM peak and runtime; if peak exceeds 7GB or runtime passes 12 minutes, reduce to 2 seconds or switch to a cloud run before building a batch.

**参考来源**（Sources; prices and availability follow the official page.）

- [ComfyUI docs](https://docs.comfy.org/)
- [Wan 2.2](https://docs.comfy.org/zh/tutorials/video/wan/wan2_2)
