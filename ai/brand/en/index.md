---
related: [ai.start-route.en, ai.models.en, ai.deliver-export.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Brand / mood film: empty shots, B-roll and one unified grade"
summary: "No dialogue, no people — just 5–8 empty shots and one music track. It looks like the easiest format, yet it depends entirely on unity: colour, camera movement, texture and rhythm. Miss one and it becomes a stock-footage collage."
lang: en
slug: "brand"
section: "brand"
type: "ai"
level: "advanced"
deep_minutes: 8
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/brand/"
legacy_path: "/en/brand/"
translation_key: "ai.brand"
hero_eyebrow: "Short video / Extended task"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"A 30–60s 16:9 or 9:16 film + mood board + music licence record.","Time":"1–2 days","Cost":"$7–30","Level":"Advanced","Not for":"Product selling points or talking-head pieces; use /en/short/product/ or /en/short/talking-head/."}
meta: ["Extended task","TVCN AI Desk","Edited 2026-12-18"]
---
## Start with a mood board, not the word "premium"

A mood board is not a collage of pretty pictures. It fixes five parameters: colour temperature (cool/warm), contrast (high/low), saturation (high/low), light quality (hard/soft) and movement (static/slow push/handheld). Write those five parameters as one sentence; every later shot follows it.

Example: "Cool tones, low saturation, soft light, slow push-in, no people, rain-streaked glass and metal." That sentence is more useful than "premium feel".

## A structure for 5–8 empty shots

| Shot | Content | Job |
| --- | --- | --- |
| S01 | Establishing: city / building / space | Set the place |
| S02 | Material close-up: glass / metal / fabric | Set the texture |
| S03 | Action shot: a door opens / water moves / curtain lifts | Add life |
| S04 | Partial figure: hand / back / footsteps (optional) | Give scale |
| S05 | Product or brand reveal | Leave a memory hook |
| S06 | Closing: wide shot / negative space | Leave aftertaste |

## Four moves for one unified grade

- Lock the prompt: colour temperature, contrast, saturation and light quality stay the same across shots.
- In the edit, grade one shot first, then copy the adjustment layer to all shots.
- Do not grade each shot separately; that is how the palette drifts.
- Choose the music mood first, then place cuts on the music — not the other way round.

## No dialogue does not mean no sound

Ambience is the second picture track of a mood film: rain, wind, city hum, metallic resonance. Without ambience, empty shots feel like a slide deck. Music should take about 50% of the soundscape and ambience the other 50%.

Do not run music wall-to-wall. Leave one or two gaps with ambience only; the picture will breathe.

## Prerequisites

- One mood word: calm / warm / sharp / relaxed — pick one.
- One colour reference: 3–5 images or a film, not "premium".
- A list of 5–8 empty shots with place, time, weather and material.
- Licensed music; access to Veo, Runway or LTX.

## Tools for this step

- **Runway** (cloud) — Gen-4.5 cinematic look, Aleph editing, B-roll. Price: from $0.12/s; limits: 2–10s, 720p, no native audio. [Tool card](../../tools/en/index.md#tool-tool.runway)
- **Google Veo / Gemini** (cloud) — Veo 3.1 cinematic look, 4K, native audio. Price: $0.15–0.40/s; limits: 4/6/8s, expensive, channels change often. [Tool card](../../tools/en/index.md#tool-tool.veo)
- **CapCut / Jianying Pro** (desktop) — editing, captions, audio, AI text-to-video, smart rough cut. Price: free tier + membership; limits: advanced AI and stock require membership, weak complex grading. [Tool card](../../tools/en/index.md#tool-tool.jianying)

## Models for this step

- **Veo 3.1** (cloud) — cinematic look, dialogue, ads. Length 4/6/8s; 720/1080/4K; audio yes; up to 3 reference images and first/last frames. [Model card](../../models/en/index.md#model.veo31) $0.15–0.40/s
- **Runway Gen-4.5** (cloud) — motion, camera, B-roll, transitions. Length 2–10s; 720p 24/25fps; no audio; text-to-video and image-to-video. [Model card](../../models/en/index.md#model.runway45) $0.12/s
- **LTX-2.5** (cloud + local) — 4K, long takes, multi-shot, local. Length 20s at 1080p or 10s at 4K; 720/1080/1440/4K at 24–50fps; audio yes; multi-keyframes, multi-input, LoRA. [Model card](../../models/en/index.md#model.ltx25) API $0.04–0.16/s

## Steps

1. Write the five parameters: colour temperature, contrast, saturation, light quality, movement.
2. Collect 3–5 references and assemble the mood board.
3. List 5–8 empty shots, each with place, time, weather and material.
4. Generate 5-second shots with Veo, Runway or LTX; make 2–3 takes per shot.
5. Pick for consistent palette, not for the single prettiest clip.
6. Assemble in CapCut or DaVinci; start with hard cuts placed on the music.
7. Unify the grade: one adjustment layer copied across the whole timeline.
8. Lay ambience and music; keep one or two ambience-only gaps.
9. Export 16:9 or 9:16 and watch it once on a phone and once on a large screen.

## Copy-ready prompt and parameters

**Mood shot prompt**

```text
Scene: ____ (place / time / weather).
Subject: no people, ____ (glass / metal / water / curtain).
Camera: wide or medium shot, slow push-in, level horizon.
Light: soft or side-back light, colour temperature ____, low saturation.
Look: realistic, low contrast, fine grain.
Duration: 5 seconds, 16:9.
Negative: no people, no text, no rolling horizon, no overexposure, no ad gloss.
```

## Acceptance checklist

- 30–60s with 5–8 empty shots and one consistent palette.
- All five parameters are visible in the finished film.
- The mood reads without people or dialogue.
- Ambience is continuous and never buried by music.
- Music and footage licences are recorded; AI generation is disclosed.

## Fix table

| Symptom | Cause | First fix | Second fix |
| --- | --- | --- | --- |
| Looks like a stock collage | No shared parameters | Return to the five parameters | Copy one adjustment layer |
| Shots are pretty but say nothing | Chasing beauty only | Give every shot a job | Cut decorative shots |
| Music buries everything | No ambience bed | Lay room tone first | Lower music by 6 dB |
| Cuts do not land on the music | Editing before listening | Mark the downbeats first | Recut on those beats |

## Time and cost

| Item | Range | Note |
| --- | --- | --- |
| 8 shots × 2 takes | $5–18 | Veo / Runway / LTX |
| Music | $0–8 | Licensed library |
| Edit and grade | 2–4 hours | CapCut / DaVinci |
| Total | $7–30 | 1–2 days |

## Page scope

- Versions and dates: tool and model parameters were checked against official public pages and cards on 2026-12-18; prices, quotas, queues and regional availability change, so check the official page before you run.
- Licensing: commercial terms for tools and models follow the official pages; labels such as "free / open / official" are search tags, not a licence conclusion.
- Reproducibility: steps, prompts, parameters and checklists can be reproduced; platform queues, model versions and account quotas cannot, so retest against the fix table.
- Media labels: live-action samples are marked "not AI-generated"; official screenshots are marked "official public page"; unlabelled images are illustrative, not outputs from this page.

## Downloads

- [Platform export specs.csv](../../assets/templates/en/platform-specs.csv) — 16:9 and 9:16 parameters

## Next

Once mood films are stable, go to [/en/music-video/](/en/music-video/) for beat-led editing, or [/en/travel/](/en/travel/) for spatial continuity.

**Related reading**

- [Short video overview →](/en/short/)
- [Music video / concept →](/en/music-video/)
- [Travel / space →](/en/travel/)
- [Model matrix →](/en/models/)

**Sources** (prices and availability follow official pages.)

- [Runway Gen-4.5](https://docs.dev.runwayml.com/)
- [Veo 3.1](https://fal.ai/veo-3.1)