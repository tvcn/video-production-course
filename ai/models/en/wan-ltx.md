---
related: [ai.models-h3.en, ai.models.en, ai.models-seedance-kling.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Wan, LTX or Hunyuan: choosing local, long-take and 4K models"
summary: "Local video is not one model to rule them all. Wan 2.2 5B is the entry point, 14B fits social media, Wan 3.0 on cloud fills the 30-second gap, LTX-2.5 handles 4K and long takes, and Hunyuan 1.5 gives a local cinematic look."
lang: en
slug: "models-wan-ltx"
section: "models"
type: "ai"
level: "advanced"
deep_minutes: 10
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/models/wan-ltx/"
legacy_path: "/en/models/wan-ltx/"
translation_key: "ai.models-wan-ltx"
hero_eyebrow: "Tools & models / Model deep dive"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"One local 5s sample + VRAM, runtime and parameter log + a selection verdict.","Time":"4–8 hours","Cost":"electricity","Level":"Advanced","Not for":"Anyone without a 16GB GPU; start on cloud instead of forcing 14B to run."}
meta: ["Model deep dive","TVCN AI Desk","Edited 2026-12-18"]
---
## Three local tiers: 5B, 14B and LTX 22B

| Model | VRAM | Length / resolution | Good for | Avoid |
| --- | --- | --- | --- | --- |
| Wan 2.2 5B | 8GB with offload, 16GB comfortable | from 5s, 480/720 | Learning, batch experiments | Final commercial picture |
| Wan 2.2 14B | 16–24GB | from 5s, 480/720, 1080 upscale | Local social video, private work | 4K |
| Hunyuan 1.5 | from 14GB, 24GB comfortable | 5–10s, 480/720, 1080 upscale | Local cinematic look, 8.3B | Dialogue, 4K |
| LTX-2.5 | 24GB+ quantised | 20s at 1080, 10s at 4K | 4K, long takes, experiments | First model for beginners |
| Wan 3.0 (cloud) | none | up to 30s, 1080p | 30s and long takes | Batch work that needs a stable API |

## Settings for Wan 2.2 5B

Start at 480p, 5s, batch 1, with the official template's default sampling steps — do not fiddle yet. Move to 720p once it runs. The value of 5B is being fast enough to iterate, not commercial-grade picture quality.

On an 8GB card, enable offload or low-VRAM mode. If you hit OOM, drop to 480p or shorten the clip.

## Settings for Wan 2.2 14B

With 16GB use FP8 or quantised weights; 24GB is more comfortable. 14B handles motion and structure better than 5B but runs slower. Draft at 480p, pick the take, then rerender at 720p. Never batch 1080p straight out of 14B.

## LTX-2.5: the price of 4K and 20 seconds

LTX-2.5 22B reaches 20s at 1080p and 10s at 4K, with audio, but it is heavy on hardware and quantisation costs quality. It is not a first model; it is the upgrade for people who already run 5B or 14B and now need 4K or long takes.

Verify with 5s at 1080p first, then 10s at 4K; log peak VRAM, runtime and compression artefacts.

## Hunyuan 1.5: local cinematic look, no audio

8.3B, from 14GB, 5–10s, 480/720, 1080 via upscaling; no native audio. Good for empty shots, mood and private local work; not for dialogue or talking heads.

## Local is not free: log real speed

The same model can differ several-fold across GPUs. A page must state its test configuration instead of saying "fast". Record GPU, VRAM, system RAM, resolution, duration, steps, runtime and peak VRAM.

## Prerequisites

- ComfyUI already rendering a 5-second clip (P21).
- A 16GB or 24GB GPU; 32–64GB system RAM.
- At least 100GB of SSD space; model files are large.
- Patience for local speed: the same model can differ several-fold between a 4060, 4090 and 5090.

## Tools for this step

- **ComfyUI** (local) — local image and video workflows, batch, private. Price: free and open source; limits: needs a GPU, models and nodes, painful first week. [Tool card](../../tools/en/index.md#tool-tool.comfyui)

## Models for this step

- **Wan 2.2 5B** (local ComfyUI) — zero-cost entry, batch experiments. From 5s; 480/720; no audio; image-to-video and text-to-video. [Model card](index.md#model.wan22-5b) free
- **Wan 2.2 14B** (local ComfyUI) — strong local quality, private. From 5s; 480/720 with 1080 upscale; no audio; image-to-video and text-to-video, strong control. [Model card](index.md#model.wan22-14b) free
- **Wan 3.0** (cloud) — 30s, long takes, multimodal. Up to 30s; 1080p; audio yes; multimodal references. [Model card](index.md#model.wan30) see official or channel page
- **LTX-2.5** (cloud + local) — 4K, long takes, multi-shot, local. Length 20s at 1080p or 10s at 4K; 720/1080/1440/4K at 24–50fps; audio yes; multi-keyframes, multi-input, LoRA. [Model card](index.md#model.ltx25) API $0.04–0.16/s
- **HunyuanVideo 1.5** (local ComfyUI) — local cinematic look, lightweight 8.3B. 5–10s; 480/720 with 1080 upscale; no audio; text-to-video and image-to-video. [Model card](index.md#model.hunyuan15) free

## Steps

1. Confirm ComfyUI already renders Wan 2.2 5B for 5 seconds.
2. Run the same prompt at 480p for 5s; log runtime and VRAM.
3. Move to 720p for 5s; compare quality and time.
4. With 16GB+, download quantised 14B and run the same prompt at 480p and 720p.
5. With 24GB+, try Hunyuan 1.5 for 5s.
6. With 24GB+, try LTX-2.5 at 5s 1080p and 10s 4K (quantised).
7. Log model, parameters, runtime, VRAM and failures for every take.
8. Decide the three tiers: daily driver, final-quality option, experiment.
9. Write the verdict into the model card with a date.

## Copy-ready prompt and parameters

**Same-prompt local benchmark**

```text
A quiet interior, wooden table by the window, a cup of hot water with slow rising steam.
Camera: locked medium shot, slight handheld sway.
Light: soft window light from the right, realistic texture.
Duration: 5 seconds, 16:9, 24fps.
Negative: no people, no text, no rolling horizon, no overexposure, no plastic look.
```

**Local parameter log**

```text
GPU: ____ / VRAM: ____ / RAM: ____
Model: Wan 5B / 14B / Hunyuan 1.5 / LTX-2.5
Resolution: 480/720/1080/4K; duration: 5/10/20s
Quantisation: FP16/FP8/int8; steps: ____; seed: ____
Runtime: ____ seconds; peak VRAM: ____ GB
Result: usable / rejected / failure type: ____
```

## Acceptance checklist

- A 16GB user knows they can run 5B and quantised 14B, not batch 4K.
- A 24GB user knows they can run H3 at 768p and quantised LTX, not H3 at 2K.
- Every sample has its test configuration, runtime and VRAM.
- 5B is not oversold as commercial quality.
- Local is not counted as zero cost.
- You know Hunyuan 1.5 has no native audio.

## Fix table

| Symptom | Cause | First fix | Second fix |
| --- | --- | --- | --- |
| OOM | Resolution or model too large | Drop to 480p, 5B or quantised | Close other GPU apps |
| Generation too slow | 14B, high steps, CPU offload | Lower steps and resolution | Switch to 5B |
| Flicker | Long take or high motion | Split into 3–5 seconds | Reduce motion |
| 1080p looks soft | Local upscale | Use Topaz or an upscaler | Cloud 1080p |
| LTX will not run | 22B exceeds VRAM | Quantise and lower resolution | Return to 14B or cloud |

## Time and cost

| Item | Range | Note |
| --- | --- | --- |
| Wan 5B | $0 + electricity | 8GB with offload |
| Wan 14B | $0 + electricity | 16–24GB |
| Hunyuan 1.5 | $0 + electricity | from 14GB |
| LTX-2.5 | $0 + electricity | 24GB+ quantised |

## Page scope

- Versions and dates: tool and model parameters were checked against official public pages and cards on 2026-12-18; prices, quotas, queues and regional availability change, so check the official page before you run.
- Licensing: commercial terms for tools and models follow the official pages; labels such as "free / open / official" are search tags, not a licence conclusion.
- Reproducibility: steps, prompts, parameters and checklists can be reproduced; platform queues, model versions and account quotas cannot, so retest against the fix table.
- Media labels: live-action samples are marked "not AI-generated"; official screenshots are marked "official public page"; unlabelled images are illustrative, not outputs from this page.

## Downloads

- [ComfyUI setup log.md](../../assets/templates/en/comfyui-setup.md) — local test configuration
- [Model test card.md](../../assets/templates/en/model-test-card.md) — same-prompt record

## Next

Once local runs smoothly, go to [/en/drama/shots/](/en/drama/shots/) for short drama, or [/en/tools/auto-edit/](/en/tools/auto-edit/) for rough cutting.

**Related reading**

- [ComfyUI →](/en/tools/comfyui/)
- [H3 →](h3.md)
- [Model matrix →](index.md)
- [Budget →](/en/start/budget/)

## Common failures and misconceptions

A common misconception is reading the longest duration and highest resolution as reliable output; failures cluster around fast hands, whip pans and long dialogue. Test short shots locally and avoid judging from one demo clip.

## Worked example

For example, on an 8GB GPU, render one 5-second 768p shot in Wan locally and one 6-second take in an LTX cloud trial; note VRAM peak, render time and retake count, then pick local only if one usable shot costs less than the cloud fee plus 10 minutes.

**Sources** (prices and availability follow official pages.)

- [ComfyUI Wan 2.2](https://docs.comfy.org/zh/tutorials/video/wan/wan2_2)
- [LTX-2](https://ltx.io/model/ltx-2)
- [HunyuanVideo 1.5](https://hunyuan.tencent.com/video/en?tabIndex=0)