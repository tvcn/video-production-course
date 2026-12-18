---
related: [ai.models-h3.en, ai.models-seedance-kling.en, ai.models-wan-ltx.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "13 video models and 6 image models: pick by shot, not by leaderboard"
summary: "A model is a lens, not a religion. H3 for dialogue and product, Seedance for 30s and references, Kling for action, Wan/LTX for local and 4K, Veo/Runway for cinematic shots. Test on your own three shots."
lang: en
slug: "models"
section: "models"
type: "ai"
level: "intermediate"
deep_minutes: 14
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/models/"
legacy_path: "/en/models/"
translation_key: "ai.models"
hero_eyebrow: "Tools & models / Model hub"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"A one-page model matrix with primary / backup / never for dialogue, action, product.","Time":"30 minutes","Cost":"¥0","Level":"Beginner","Not for":"You want one model to do everything. No model does."}
meta: ["Model hub","TVCN AI Desk","Edited 2026-12-18"]
---
## By shot type

| Shot | Primary | Backup | Why |
| --- | --- | --- | --- |
| Dialogue / lip | H3 | Kling 4.0 | Native audio, 9 refs; Kling for action |
| Action / dance | Kling 4.0 | Seedance 2.5 | Motion and body; Seedance for length |
| Product / label | H3 / Seedance | Veo 3.1 | Refs and detail; Veo for light |
| 30s single take | Seedance 2.5 | Wan 3.0 | Length; Wan cloud 30s |
| Cinematic / VFX | Veo 3.1 / Runway | Luma Ray3.2 | Light, camera, mood |
| Local / private | Wan 2.2 14B | Hunyuan 1.5 | 16–24GB; no per-second cost |
| 4K / long take | LTX-2.5 | Kling 4.0 4K | 20s 1080 / 10s 4K |

## All 19 models

| Model | Type | Access | Length / resolution | Best for | Do not use for |
| --- | --- | --- | --- | --- | --- |
| MiniMax H3 | Video | Cloud + local 768p | 5–15s; 768p/2K | Dialogue, product, native audio | 30s, local 2K |
| Seedance 2.5 | Video | Cloud | 4–30s; 480/720/1080; some 4K | 30s, many refs, editable | Cheap 4K bulk |
| Kling 4.0 | Video | Cloud | 3–30s; 4K mode 3–15s; 720/1080/4K | Action, body, lip, 4K mode | Cheap bulk tests |
| Veo 3.1 | Video | Cloud | 4/6/8s; 720/1080/4K | Cinematic, light, native audio | Long takes, budget |
| Runway Gen-4.5 | Video | Cloud | 2–10s; 720p | Cinematic B-roll, Aleph edit | Dialogue, 1080 master |
| LTX-2.5 | Video | Local (24GB+ quant) | 20s 1080; 10s 4K | 4K, long take, experiment | First model, low VRAM |
| Wan 3.0 | Video | Cloud | up to 30s; 1080p | 30s cloud, long shots | Local free workflow |
| Wan 2.2 5B | Video | Local (8GB offload) | 5s+; 480/720 | Entry, batch tests | Commercial final |
| Wan 2.2 14B | Video | Local (16–24GB) | 5s+; 480/720 | Local social, private | 4K |
| HunyuanVideo 1.5 | Video | Local (14GB+) | 5–10s; 480/720; 1080 upscale | Local cinematic, 8.3B | Dialogue, 4K |
| Vidu Q3 / Q2 | Video | Cloud | 5–10s; 720/1080 | Reference-to-video, anime | Dialogue, long take |
| Luma Ray3.2 | Video | Cloud | 5–10s; 720/1080 | Mood, camera, HDR | Text, dialogue |
| Sora 2 (retired) | Video | Discontinued 2026-09-24 | — | Do not build on it | Any new workflow |
| SDXL | Image | Local | 1024px | Character cards, keyframes | Direct video |
| SD3.5 | Image | Local | 1024px+ | Stylized keyframes | Exact product text |
| FLUX.1 dev | Image | Local (12GB+) | 1024–2048px | Photoreal keyframes, inpainting | Fast batch on low VRAM |
| FLUX.2 | Image | Local/cloud | up to 4MP | Multi-ref, editing, detail | Video |
| Seedream 5.5 | Image | Cloud | 1–4MP | Product, poster, Chinese text | Video |
| Nano Banana Pro / Gemini 3 Image | Image | Cloud | 1–4MP | Editing, text, multi-ref | Video, precise brand assets |

## What changed by 2026-11

Sora 2 was discontinued on 2026-09-24; do not build a workflow around it. H3 added native audio and multi-reference. Seedance 2.5 extended to 30s. Kling 4.0 added 30s and 4K mode. Wan 3.0 reached 30s in the cloud. Prices and access still vary by region and channel.

## The three-shot test

Generate the same dialogue, action and product shot on every candidate. Record face, hands, physics, text, motion, audio, time and cost. A model that wins the demo but fails your product label is not your model.

## Exit rules

- If a model fails the same shot twice for the same reason, stop.
- If cost per usable second is above your ceiling, downgrade resolution, not ambition.
- If the model is discontinued or region-locked, move before you build a series.

## Prerequisites

- Three test shots
- A budget
- A machine spec

## Steps

1. Write your three shot types.
2. Pick two candidates per type.
3. Run 3 attempts each at 720p.
4. Score face/hand/text/motion/audio.
5. Choose primary and backup.
6. Write one 'never' per type.
7. Date the matrix.

## Copy-ready prompts / settings

**Model test card**

```text
Shot: dialogue / action / product
Model: ____
Length: ____ Resolution: ____
Attempts: 3; usable: ____
Failures: face / hand / text / motion / audio
Time: ____ Cost: ____
Verdict: primary / backup / never
Date: 2026-11-24
```

## Checks

- Each shot type has a primary and a backup.
- At least one 'never' is written.
- Cost per usable second is calculated.
- Discontinued models are excluded.
- Matrix has a date.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| All models look the same | Wrong test shot | Use your real product/character | Test 3 shots |
| Costs explode | 4K retries | 720p draft | Final only at 1080 |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| Three-shot test | ¥50–150 | 3 models × 3 shots |
| Monthly primary | ¥100–300 | One generator |

## Page basis

- Version and date: tool and model parameters were checked on checked 2026-12-18 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it. Next price and version review: 2027-01-01.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Downloads

- [Model test card](../../assets/templates/en/model-test-card.md) One page per model

## Next

Read [/en/models/h3/](h3.md) for dialogue, or [/en/models/seedance-kling/](seedance-kling.md) for length and action.

**相关阅读**

- [H3 →](h3.md)
- [Seedance / Kling →](seedance-kling.md)
- [ComfyUI →](../../tools/en/comfyui.md)

## Common failures and misconceptions

A common misconception is reading the longest duration and highest resolution as reliable output; failures cluster around fast hands, whip pans and long dialogue. Test short shots locally and avoid judging from one demo clip.

## Worked example

For example, choose models per shot for a 30-second ad: use a long-take model for the 12-second walk, an image-to-video model for the 3 pack shots, and a talking-head tool for the 8-second presenter line; list the choice and fallback beside each shot.

**参考来源**（Sources; prices and availability follow the official page.）

- [H3](https://platform.minimaxi.com/docs/guides/video-generation)
- [Seedance](https://www.seedance.tv/zh/seedance-2-5)
- [Kling](https://app.klingai.com/)
