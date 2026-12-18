---
related: [ai.drama-audio.en, ai.drama-character.en, ai.drama-continuity-check.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Make a 90-second AI drama with one person"
summary: "A 90s drama is 16 shots, 2 characters, 6–10 references, one location, one conflict. Do not start with a 10-minute film. Start with one 15s proof scene."
lang: en
slug: "drama"
section: "drama"
type: "ai"
level: "intermediate"
deep_minutes: 10
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/drama/"
legacy_path: "/en/drama/"
translation_key: "ai.drama"
hero_eyebrow: "Drama / Task hub"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"90s 1080×1920 MP4 + SRT + character bible + shot list.","Time":"2–4 days","Cost":"¥150–500","Level":"Intermediate","Not for":"You have one afternoon and no script."}
meta: ["Task hub","TVCN AI Desk","Edited 2026-12-18"]
---
## The 90s math

| Item | Number | Why |
| --- | --- | --- |
| Total length | 90s | Platform sweet spot |
| Shots | 16 | 5–6s average |
| Characters | 2 | Consistency cost |
| References | 6–10 per character | Front/side/expression/outfit |
| Location | 1 | Light continuity |
| Retry budget | 3–5× | Cost formula |
| Audio | -14 LUFS | Phone playback |

## Six-stage pipeline

| Stage | Output | Gate |
| --- | --- | --- |
| 1 Script | Logline + 8 beats | Conflict in one sentence |
| 2 Storyboard | 16-shot list | Every shot has a purpose |
| 3 Character | Bible + refs | Same face across 3 angles |
| 4 Shots | 16 clips | 3 usable per shot |
| 5 Audio | Voice + music + SFX | Lip and loudness |
| 6 Edit | 90s cut + QC | Phone test |

## Cost formula

Final seconds × price per second × retry factor + voice + music/SFX + human edit time. Example: 90s × ¥0.50 × 4 = ¥180, plus ¥30 voice and ¥20 music, before your time. If your retry factor is 8, fix the shots before adding more.

## First gate: the 15s proof

Before generating 16 shots, make one 15s scene with both characters, one dialogue line and one reaction. If the faces do not match or the audio is unusable, stop and fix the character bible. Do not 'fix it in the edit'.

## Prerequisites

- One logline
- Two characters
- One location
- A cloud video account
- An editor

## Steps

1. Write a one-sentence logline.
2. Break into 8 beats / 16 shots.
3. Build a character bible with 6–10 refs.
4. Generate a 15s proof scene.
5. Fix faces/audio before scaling.
6. Generate remaining shots in batches.
7. Assemble, voice, music, subtitles.
8. QC and export.

## Copy-ready prompts / settings

**15s proof scene**

```text
Two characters, a small rented room at night, one table, one window.
C01 says: &quot;You knew it all along, didn&#x27;t you?&quot;
C02 looks away, then back: &quot;I was going to tell you.&quot;
Shot 1: C01 close-up. Shot 2: C02 medium. Shot 3: both in wide, silence.
5s each, 9:16, realistic, low saturation, no music.
```

## Checks

- Logline has a conflict.
- 16 shots each have a purpose.
- Faces match across 3 angles.
- Dialogue is audible on phone.
- No shot is a decorative filler.
- Cost per final second is known.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Faces change | Refs/description | Character bible | Keyframes |
| Story is flat | No conflict | Rewrite beats | Cut shots |
| Audio unusable | TTS/lip | Native audio | Re-record |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| 15s proof | ¥30–80 | 3–5 retries |
| 90s final | ¥150–500 | Depends on retry |
| Editor time | 4–8h | Human |

## Page basis

- Version and date: tool and model parameters were checked on checked 2026-12-18 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it. Next price and version review: 2027-01-01.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Downloads

- [90s script](../../assets/templates/en/90s-script.md) 8 beats
- [16-shot list](../../assets/templates/en/16-shot-list.csv) Shot list
- [Character bible](../../assets/templates/en/character-bible.md) Refs

## Next

Start with the drama hub at [/en/drama/](index.md), then [/en/short/15s/](../../short/en/15s.md) for a smaller first test.

**相关阅读**

- [Drama hub →](index.md)
- [Shots (zh) →](../zh/shots.md)
- [Export →](../../deliver/en/export.md)
- [Tools →](../../tools/en/index.md)

**参考来源**（Sources; prices and availability follow the official page.）

- [H3](https://platform.minimaxi.com/docs/guides/video-generation)
- [Seedance](https://www.seedance.tv/zh/seedance-2-5)
