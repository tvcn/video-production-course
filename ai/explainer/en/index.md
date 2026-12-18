---
related: [ai.start-route.en, ai.models.en, ai.deliver-export.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Tutorial / explainer: screen capture + AI inserts + voice-over"
summary: "An explainer is led by information, not by beauty shots. Screen capture keeps it accurate; AI only provides inserts and metaphors; voice-over and captions keep it clear."
lang: en
slug: "explainer"
section: "explainer"
type: "ai"
level: "beginner"
deep_minutes: 8
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/explainer/"
legacy_path: "/en/explainer/"
translation_key: "ai.explainer"
hero_eyebrow: "Short video / Extended task"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"A 60–120s 16:9 or 9:16 film + script + captions + screen recordings.","Time":"2–4 hours","Cost":"$3–15","Level":"Beginner","Not for":"Complex motion graphics or 3D animation; an AI insert is not a technical animation."}
meta: ["Extended task","TVCN AI Desk","Edited 2026-12-18"]
---
## Write a verifiable script first

The biggest risk in an explainer is sounding right. Every step must be reproducible: where to click, what to enter, what you should see. Write the script in three columns: step / picture / acceptance. If a step has no acceptance check, delete it.

60–120 seconds covers one task only. For example, "import Wan 2.2 into ComfyUI and render a 5-second clip" — do not also tell the history of video models.

## The ratio of screen capture to AI inserts

| Picture | Share | Job |
| --- | --- | --- |
| Screen capture | 60–70% | Accurate and verifiable |
| AI insert | 20–30% | Metaphor, scene, transition |
| Captions / diagrams | 10% | Structure and emphasis |

## Privacy and accuracy

- Before recording, turn off notifications and chat, hide account names, and mask file paths, email addresses and order numbers.
- An AI insert must never masquerade as a screen recording; label it "illustrative".
- Date every number, version and price; if unsure, leave it out.
- Give source links for any outside information.

## Voice-over and captions

One sentence per action, 10–20 characters in Chinese or roughly 8–14 words in English. Do not read the interface aloud. Captions must match the voice-over; keep proper nouns in their original form.

At normal Chinese pace (4–5 characters per second) 60 seconds is about 240–300 characters. If the script runs longer, split it into two videos.

## Prerequisites

- One verifiable topic: a procedure, a principle or a comparison.
- A recorder: system capture, OBS or the CapCut recorder.
- A voice: recorded or TTS, plus a caption tool.
- One model for AI inserts: H3, Seedance or Kling.

## Tools for this step

- **CapCut / Jianying Pro** (desktop) — editing, captions, audio, AI text-to-video, smart rough cut. Price: free tier + membership; limits: advanced AI and stock need membership, weak complex grading. [Tool card](../../tools/en/index.md#tool-tool.jianying)
- **Descript** (desktop / cloud) — text-based editing, filler-word removal, automatic transcription. Price: subscription; limits: strong in English, average in Chinese. [Tool card](../../tools/en/index.md#tool-tool.descript)
- **AIMIX** (desktop) — conversational editing, script-based cuts, 30 short clips, FCP XML and SRT export. Price: credits / subscription; limits: credits, complex creative work still needs a human. [Tool card](../../tools/en/index.md#tool-tool.aimix)

## Models for this step

- **MiniMax H3** (cloud and local 768p) — products, talking heads, audio-plus-video in one pass, multi-reference. Length 5–15s; 768p/2K at 24fps; 32kHz stereo audio; 9 images + 3 videos + 3 audio references. [Model card](../../models/en/index.md#model.h3) $0.50/s at 768p, $0.80/s at 2K
- **Seedance 2.5** (cloud) — 30s single take, multi-reference, short drama, editable. Length 4–30s; 480/720/1080 with 4K on some channels; audio yes; 30 images + 10 videos + 10 audio references. [Model card](../../models/en/index.md#model.seedance25) about $0.20–0.30/s at 720p
- **Kling 4.0** (cloud) — motion, people, 30s narrative, lip sync. Length 3–30s (4K mode 3–15s); 720/1080; audio yes; 10 images + 5 videos + 7 subjects. [Model card](../../models/en/index.md#model.kling4) $0.13–0.17/s at 1080p, $0.42/s at 4K

## Steps

1. Write the three-column script: step / picture / acceptance.
2. Record the screen: run through the steps once and keep failures on tape; they become troubleshooting clips.
3. Mask accounts and paths; cut dead waiting time.
4. Write the voice-over, one action per sentence; record it or use TTS.
5. Generate 2–4 AI inserts, only for metaphors and transitions.
6. Assemble: screen capture leads, inserts stay under 30% of runtime.
7. Proofread captions line by line; emphasise numbers and version labels.
8. Add chapter titles or key-point boxes; skip flashy transitions.
9. Export 16:9 or 9:16 and watch it once on a phone.

## Copy-ready prompt and template

**Explainer script template**

```text
Topic: ____
Runtime: ____ seconds
Step | Picture (screen capture / AI insert / diagram) | Acceptance
1 | ____ | ____
2 | ____ | ____
Voice-over: one action per sentence, 8–14 words in English.
Never write: "simply" when the step is not reproducible.
```

**AI insert prompt**

```text
Metaphor: ____ (for example, "data flowing through pipes").
Look: clean, low saturation, no frontal faces, no text.
Camera: medium shot, slow push-in, 5 seconds, 16:9.
Use: transition in a tutorial, labelled "illustrative".
Negative: no fake interface, no brand logo, no text.
```

## Acceptance checklist

- 60–120s, one topic.
- Every step is reproducible and has an acceptance check.
- Screen capture leaks no private data or account name.
- AI inserts are labelled "illustrative" and do not imitate screen recordings.
- Captions match the voice-over; numbers and versions carry a date.
- Source links are complete.

## Fix table

| Symptom | Cause | First fix | Second fix |
| --- | --- | --- | --- |
| Information is wrong | You never ran the flow | Re-record and add checks | Cut uncertain steps |
| Account leaked on screen | No masking | Mask or crop | Re-record |
| AI shots look fake | Too many inserts | Cut them to 20% | Add "illustrative" labels |
| Voice-over sounds read | Sentences too long | Split into 8–14 words | Add pauses and stress |

## Time and cost

| Item | Range | Note |
| --- | --- | --- |
| Screen capture | $0 | System recorder |
| 3 AI inserts | $1–9 | H3 / Seedance / Kling |
| Voice and captions | $1–6 | TTS / CapCut |
| Total | $3–15 | 2–4 hours |

## Page scope

- Versions and dates: tool and model parameters were checked against official public pages and cards on 2026-12-18; prices, quotas, queues and regional availability change, so check the official page before you run.
- Licensing: commercial terms for tools and models follow the official pages; labels such as "free / open / official" are search tags, not a licence conclusion.
- Reproducibility: steps, prompts, parameters and checklists can be reproduced; platform queues, model versions and account quotas cannot, so retest against the fix table.
- Media labels: live-action samples are marked "not AI-generated"; official screenshots are marked "official public page"; unlabelled images are illustrative, not outputs from this page.

## Downloads

- [QC checklist.md](../../assets/templates/en/qc-checklist.md) — information, privacy, captions

## Next

Once explainers are stable, go to [/en/tools/auto-edit/](/en/tools/auto-edit/) to cut long footage short, or [/en/workflow/](/en/workflow/) to set up your asset library.

**Related reading**

- [Auto-editing →](/en/tools/auto-edit/)
- [Talking head →](/en/short/talking-head/)
- [Export →](/en/deliver/export/)
- [Project and versions →](/en/workflow/)

**Sources** (prices and availability follow official pages.)

- [Descript](https://help.descript.com/hc/en-us)
- [AIMIX](https://www.aimix.pro/aimix-v1-4-9-ai-editing-update.html)