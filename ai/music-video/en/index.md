---
related: [ai.start-route.en, ai.models.en, ai.deliver-export.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Music video / concept piece: beats, style and transitions"
summary: "A music video is not 'a song slapped onto footage' — the picture follows the beat. Build a beat map first, then 4–8 shots; every cut needs a musical reason."
lang: en
slug: "music-video"
section: "music-video"
type: "ai"
level: "advanced"
deep_minutes: 8
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/music-video/"
legacy_path: "/en/music-video/"
translation_key: "ai.music-video"
hero_eyebrow: "Short video / Extended task"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"A 15–60s 9:16 film + beat map + style board.","Time":"1–2 days","Cost":"$7–30","Level":"Advanced","Not for":"Full-length song videos or group choreography; the first version covers only a 15–60s concept."}
meta: ["Extended task","TVCN AI Desk","Edited 2026-12-18"]
---
## Beat map: listen to the song before you write pictures

Split the track into 4–8 sections: intro, verse, chorus, bridge, outro. Mark the downbeat timestamps in each section (0.0s, 2.4s, 5.1s...). Cuts land only on downbeats, snare hits or vocal entries — never on a random frame.

A 15-second concept usually has 4–6 shots; a 60-second piece has 8–12. The beat decides the shot count, not "how many shots you feel like making".

## Locking style: one word plus three parameters

"Neon" is not a style, it is a lamp. Break style into palette (two main colours and one accent), material (wet / metal / film) and movement (handheld / mechanical / slow shutter). Lock the three parameters and share them across every shot.

Example: "Cyan-blue and magenta, wet pavement, slight handheld sway, low saturation." That is executable; "cyberpunk" is not.

## Shot types: action, lip sync, empty shot, transition

| Type | Model | Watch out for |
| --- | --- | --- |
| Dance / action | Kling 4.0 | Hands, feet and crowds break easily; keep shots short |
| Lip sync | Kling / Seedance | Frontal close-up, one line per shot |
| Empty shot / mood | LTX / Veo | Keep the palette locked |
| Transition / liquid | Runway / LTX | Do not overuse |

## Editing: cuts on the beat, picture never fights the song

The first layer of a music video is music; the second is picture. Cuts land on beats, and frames do not need to be stuffed on every beat — leave one or two empty or slow shots so the song can breathe. Use transitions only at section changes, not as a show at every cut.

## Prerequisites

- A licensed track or royalty-free beat.
- One style word: neon / film / black-and-white / liquid / glitch — pick one.
- A list of 4–8 shots assigned to beats.
- Kling, Seedance or LTX; CapCut or DaVinci.

## Tools for this step

- **Kling AI** (cloud) — Kling video, motion, lip sync, continuation. Price: credits / membership; limits: credits get expensive, regional restrictions, 4K limited to certain versions. [Tool card](../../tools/en/index.md#tool-tool.kling)
- **Dreamina / Jimeng AI** (cloud) — Seedance video, images, storyboards, character library. Price: credits / membership; limits: credits, high resolution is costly, features vary by version. [Tool card](../../tools/en/index.md#tool-tool.jimeng)
- **CapCut / Jianying Pro** (desktop) — editing, captions, audio, AI text-to-video, smart rough cut. Price: free tier + membership; limits: advanced AI and stock need membership, weak complex grading. [Tool card](../../tools/en/index.md#tool-tool.jianying)

## Models for this step

- **Kling 4.0** (cloud) — motion, people, 30s narrative, lip sync. Length 3–30s (4K mode 3–15s); 720/1080; audio yes; 10 images + 5 videos + 7 subjects. [Model card](../../models/en/index.md#model.kling4) $0.13–0.17/s at 1080p, $0.42/s at 4K
- **Seedance 2.5** (cloud) — 30s single take, multi-reference, short drama, editable. Length 4–30s; 480/720/1080 with 4K on some channels; audio yes; 30 images + 10 videos + 10 audio references. [Model card](../../models/en/index.md#model.seedance25) about $0.20–0.30/s at 720p
- **LTX-2.5** (cloud + local) — 4K, long takes, multi-shot, local. Length 20s at 1080p or 10s at 4K; 720/1080/1440/4K at 24–50fps; audio yes; multi-keyframes, multi-input, LoRA. [Model card](../../models/en/index.md#model.ltx25) API $0.04–0.16/s

## Steps

1. Choose a licensed 15–60s track or beat.
2. Build the beat map: sections plus downbeat timestamps.
3. Define style: one word plus palette, material and movement.
4. Assign 4–8 shots to beats and name each shot type.
5. Create keyframes or character references first; generate only after the style is locked.
6. Make 2–3 takes per shot; pick on valid motion and composition.
7. Edit: cuts on downbeats; hard cuts first, transitions only at section changes.
8. Apply one grade; do not squash the music's high end.
9. Export 9:16 and check the rhythm through a phone speaker.

## Copy-ready prompt and parameters

**Music video shot prompt**

```text
Style: ____ (one word) + palette ____ + material ____ + movement ____.
Subject: ____, action ____, wardrobe ____.
Camera: medium / close shot, ____ (handheld / mechanical / slow shutter), ____ seconds.
Light: ____, one colour temperature across shots.
Negative: no face swap, no extra hands, no text, no sudden style shift.
```

## Acceptance checklist

- 15–60s and cuts land on downbeats.
- 4–8 shots with one locked style.
- Action and lip sync show no obvious breakage.
- Music is licensed; AI generation is disclosed.
- Rhythm still works through a phone speaker.

## Fix table

| Symptom | Cause | First fix | Second fix |
| --- | --- | --- | --- |
| Cuts do not hit the beat | Edited before listening | Rebuild the beat map | Recut on downbeats |
| Style jumps between shots | Prompt rewritten per shot | Lock the three parameters | One shared grade |
| Motion breaks | Long actions or crowds | Shorter, single-person takes | Switch to Kling |
| Transitions look busy | Added at every cut | Keep only section changes | Hard cuts |

## Time and cost

| Item | Range | Note |
| --- | --- | --- |
| Music | $0–8 | Licensed / royalty-free |
| 8 shots × 2 takes | $5–18 | Kling / Seedance / LTX |
| Edit | 1–2 days | CapCut / DaVinci |
| Total | $7–30 |  |

## Page scope

- Versions and dates: tool and model parameters were checked against official public pages and cards on 2026-12-18; prices, quotas, queues and regional availability change, so check the official page before you run.
- Licensing: commercial terms for tools and models follow the official pages; labels such as "free / open / official" are search tags, not a licence conclusion.
- Reproducibility: steps, prompts, parameters and checklists can be reproduced; platform queues, model versions and account quotas cannot, so retest against the fix table.
- Media labels: live-action samples are marked "not AI-generated"; official screenshots are marked "official public page"; unlabelled images are illustrative, not outputs from this page.

## Downloads

- [Prompt pack.md](../../assets/templates/en/prompt-pack.md) — music video shot skeleton
- [Platform export specs.csv](../../assets/templates/en/platform-specs.csv) — 9:16 parameters

## Next

Once music videos are stable, go to [/en/brand/](/en/brand/) for dialogue-free mood films, or [/en/travel/](/en/travel/) for spatial continuity.

**Related reading**

- [Brand / mood →](/en/brand/)
- [Travel / space →](/en/travel/)
- [Short drama editing →](/en/drama/edit/)
- [Model matrix →](/en/models/)

**Sources** (prices and availability follow official pages.)

- [Kling API](https://help.aliyun.com/zh/model-studio/kling-video-generation-api-reference/)
- [Seedance 2.5](https://www.seedance.tv/zh/seedance-2-5)