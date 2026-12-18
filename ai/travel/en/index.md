---
related: [ai.start-route.en, ai.models.en, ai.deliver-export.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Travel / space: location board, light and spatial continuity"
summary: "What gives away an AI travel film is rarely the face — it is the space: a door flips sides, the view outside changes, furniture jumps. Draw the floor plan before you chase beauty."
lang: en
slug: "travel"
section: "travel"
type: "ai"
level: "advanced"
deep_minutes: 8
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/travel/"
legacy_path: "/en/travel/"
translation_key: "ai.travel"
hero_eyebrow: "Short video / Extended task"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"A 30–60s 16:9 film + location board + lighting sheet + AI disclosure.","Time":"1–2 days","Cost":"$7–30","Level":"Advanced","Not for":"Anyone passing off AI interiors as a real hotel, attraction or property listing; we do not cover that."}
meta: ["Extended task","TVCN AI Desk","Edited 2026-12-18"]
---
## Draw a floor plan before you write a prompt

Take a sheet of paper and draw the plan: where the door is, where the window is, where the sofa, bed and table sit, and where the camera enters. Every shot gets a camera position, a facing direction and a focal length. Spatial continuity is not luck; it is a floor plan.

The classic failure: the door is on the left in S01 and on the right in S02; the window shows the sea in S03 and mountains in S04. Lock doors, windows and outside view before generating.

## A five-shot structure

| Shot | Content | Spatial anchor |
| --- | --- | --- |
| S01 | Entrance / establish | Door, corridor, sign |
| S02 | Main room wide | Window, furniture, orientation |
| S03 | Detail | Material, object, light |
| S04 | Person / scale | Blocking and eyeline |
| S05 | Closing | Back to the entrance or a wide view |

## Lighting sheet: time, colour temperature, direction

The same room in the morning, at dusk and at night is three different films. Pick one time of day and keep one colour temperature and light direction across shots. Do not mix dusk in S01, noon in S02 and neon in S03 unless you have a transition reason.

## Never fake a real place

- Do not generate interiors of a real hotel or attraction and present them as real footage.
- Fictional spaces are fine, but label them as AI-composited or concept illustrations when publishing.
- Commercial property or hotel films must use real footage or be clearly marked as concepts.
- Portrait and music licences follow the same rules as other formats.

## Prerequisites

- A real space or an explicitly fictional scene; never pretend it is a real location.
- Five shots: entrance, main room, detail, person, closing.
- A location board: floor plan, door orientation, window position, furniture.
- Access to Veo, Runway, LTX or Wan.

## Tools for this step

- **Runway** (cloud) — Gen-4.5 cinematic look, Aleph editing, B-roll. Price: from $0.12/s; limits: 2–10s, 720p, no native audio. [Tool card](../../tools/en/index.md#tool-tool.runway)
- **Google Veo / Gemini** (cloud) — Veo 3.1 cinematic look, 4K, native audio. Price: $0.15–0.40/s; limits: 4/6/8s, expensive, channels change often. [Tool card](../../tools/en/index.md#tool-tool.veo)
- **ComfyUI** (local) — local image and video workflows, batch, private. Price: free and open source; limits: needs a GPU, models and nodes, painful first week. [Tool card](../../tools/en/index.md#tool-tool.comfyui)

## Models for this step

- **Veo 3.1** (cloud) — cinematic look, dialogue, ads. Length 4/6/8s; 720/1080/4K; audio yes; 3 reference images, first and last frames. [Model card](../../models/en/index.md#model.veo31) $0.15–0.40/s
- **Runway Gen-4.5** (cloud) — motion, camera, B-roll, transitions. Length 2–10s; 720p 24/25fps; no audio; text-to-video and image-to-video. [Model card](../../models/en/index.md#model.runway45) $0.12/s
- **LTX-2.5** (cloud + local) — 4K, long takes, multi-shot, local. Length 20s at 1080p or 10s at 4K; 720/1080/1440/4K at 24–50fps; audio yes; multi-keyframes, multi-input, LoRA. [Model card](../../models/en/index.md#model.ltx25) API $0.04–0.16/s
- **Wan 2.2 14B** (local ComfyUI) — strong local quality, private. From 5s; 480/720 with 1080 upscale; no audio; image-to-video and text-to-video, strong control. [Model card](../../models/en/index.md#model.wan22-14b) free

## Steps

1. Draw the floor plan: door, window, furniture, camera path.
2. Write five shots, each with camera position, direction and focal length.
3. Fix time of day, colour temperature and light direction in a lighting sheet.
4. Build a location board with 3–5 references in one look.
5. Generate keyframes for S01 and S02 first; confirm the spatial relationship.
6. Generate the five shots, 2–3 takes each.
7. Check whether door, window, furniture and outside view stay continuous.
8. Edit: mostly hard cuts; transitions only when space changes.
9. One grade; add ambience and music.
10. Label AI compositing and export.

## Copy-ready prompt and parameters

**Establishing-space prompt**

```text
Space: ____ (fictional / concept).
Plan: door on the left, window on the right, sofa by the window; camera enters from the doorway.
Camera: wide shot, 24mm feel, level horizon, slow push-in.
Light: ____ (dusk / overcast), colour temperature ____, window light from the right.
Look: realistic, low saturation, no frontal faces.
Duration: 5 seconds, 16:9.
Negative: no flipped door or window, no drifting furniture, no changing view, no text or logos.
```

**Detail prompt**

```text
Same space, detail close-up: ____ (tabletop / curtain / object).
Light direction matches S02; believable material; 5 seconds, 16:9.
Negative: no different room, no moved window, no over-sharpening.
```

## Acceptance checklist

- 30–60s, five shots, spatially continuous.
- Door, window, furniture and outside view do not jump.
- Light direction and colour temperature stay consistent.
- No real location is faked; AI disclosure is in place.
- Ambience and music are licensed.

## Fix table

| Symptom | Cause | First fix | Second fix |
| --- | --- | --- | --- |
| Door or window flips | No floor plan | Return to the plan | Regenerate S01 and S02 |
| Outside view changes | Not locked in the prompt | Lock the view | Replace sky in post |
| Furniture drifts | Weak references | Add location references | Lock composition |
| Looks like a game level | Unnatural light or too sharp | Lower contrast, add grain | Change model |

## Time and cost

| Item | Range | Note |
| --- | --- | --- |
| 5 shots × 2 takes | $5–18 | Veo / Runway / LTX |
| Location board | $0–5 | Reference images |
| Edit and grade | 1–2 days | CapCut / DaVinci |
| Total | $7–30 |  |

## Page scope

- Versions and dates: tool and model parameters were checked against official public pages and cards on 2026-12-18; prices, quotas, queues and regional availability change, so check the official page before you run.
- Licensing: commercial terms for tools and models follow the official pages; labels such as "free / open / official" are search tags, not a licence conclusion.
- Reproducibility: steps, prompts, parameters and checklists can be reproduced; platform queues, model versions and account quotas cannot, so retest against the fix table.
- Media labels: live-action samples are marked "not AI-generated"; official screenshots are marked "official public page"; unlabelled images are illustrative, not outputs from this page.

## Downloads

- [Platform export specs.csv](../../assets/templates/en/platform-specs.csv) — 16:9 and 9:16

## Next

Once travel films are stable, go to [/en/brand/](/en/brand/) for dialogue-free mood films, or back to [/en/drama/](/en/drama/) for spatial storytelling.

**Related reading**

- [Brand / mood →](/en/brand/)
- [Music video / concept →](/en/music-video/)
- [Model matrix →](/en/models/)
- [Export →](/en/deliver/export/)

## Common failures and misconceptions

Common failures are location changes with no sense of direction and shots longer than 5 seconds that drag the pace; the misconception is that more footage equals a better film. Avoid dumping every clip on the timeline and test a short cut first.

## Worked example

For example, cut a 30-second travel film from 6 location shots of 4 seconds and 2 transitions of 3 seconds; first cut a 15-second version to test rhythm, then extend to 30 seconds instead of dropping 3 days of footage onto the timeline.

**Sources** (prices and availability follow official pages.)

- [Veo 3.1](https://fal.ai/veo-3.1)
- [Runway Gen-4.5](https://docs.dev.runwayml.com/)