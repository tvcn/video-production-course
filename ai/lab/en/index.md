---
related: [ai.start-route.en, ai.models.en, ai.deliver-export.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "AI lab: three demo recipes + a 10-second tool picker"
summary: "A demo is not a fake finished film. It is a shot sheet you can actually run. Three recipes are broken into timed beats; four questions return a tool stack. No real footage; explanatory diagrams only when they clarify the task."
lang: en
slug: "lab"
section: "lab"
type: "ai"
level: "intermediate"
deep_minutes: 20
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/lab/"
legacy_path: "/en/lab/"
translation_key: "ai.lab"
hero_eyebrow: "Tools & models / Interactive lab"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"One recipe timeline + one three-tool stack + one first-test record.","Time":"10–40 minutes","Cost":"¥0","Level":"Beginner","Not for":"You want one-click finished video. This gives recipes, order and checks, not generation."}
meta: ["Interactive lab","TVCN AI Desk","Edited 2026-12-18"]
---
## Three demos: structure first, not the highlight reel

This is not model footage and not a rendered still. It is three shot recipes you can run: time, shot size, action, model, sound and prompt core on one timeline.

"Play shot strip" only walks the timeline and highlights cards. It does not play video; it is for pacing, not proof of model quality.

01:30 / 01:30timeline demo · not video playback

- **Output**：16-shot list + 90s MP4 + SRT
- **Time**：2–5 days
- **Budget**：¥150–500 / episode

#### 01 The voice note

00:00–00:08 · Close / phone screen

Phone fills one third of the frame; thumb hovers, does not play.

Model：H3 / Seedance · Sound：Room tone + notification

**Prompt core**：Phone fills 1/3; thumb hovers; do not play; locked-off.

#### 02 First callback

00:08–00:18 · Medium / hand

Thumb hits callback; cut to the hallway outside.

Model：Kling 4.0 / Seedance · Sound：Low heartbeat

**Prompt core**：Thumb hits callback; cut to hallway; medium.

#### 03 Someone outside

00:18–00:30 · Wide / door

Door opens a crack; hall light flickers; no face.

Model：Kling 4.0 · Sound：Lock + footsteps

**Prompt core**：Door ajar; hall light flickers; no face.

#### 04 Turn

00:30–00:42 · Close / face

She hears her own voice, but the line is from the future.

Model：H3 · Sound：Overlapping voice

**Prompt core**：Close face; her own line, but from the future.

#### 05 The cost

00:42–00:54 · Insert / clock

Each callback costs ten minutes; only clock and hand.

Model：H3 · Sound：Ticking

**Prompt core**：Clock and hand; ten minutes gone; insert.

#### 06 The decision

00:54–01:08 · Medium / hallway

She walks to the door; follow her back, no face.

Model：Kling 4.0 · Sound：Steps + breath

**Prompt core**：Follow her back to the door; no face.

#### 07 Climax

01:08–01:20 · Two-shot close

Two voices speak at once; only one face on screen.

Model：Seedance 2.5 · Sound：Dual dialogue

**Prompt core**：One face; two voices at once; close.

#### 08 Out

01:20–01:30 · Close / black

Phone goes black; silence outside; hold two seconds.

Model：H3 · Sound：Two seconds of silence

**Prompt core**：Phone black; silence; two-second black hold.

- **Output**：3-shot product film + cover + SRT
- **Time**：2–3 hours
- **Budget**：¥20–80

#### 01 Label macro

00:00–00:03 · Macro / label

Label fills half the frame; hand enters; hold 0.5s.

Model：H3 / Seedance · Sound：No music; keep room tone

**Prompt core**：Label fills 1/2; hand enters; macro.

#### 02 Hand in frame

00:03–00:08 · Medium / use

One action: lift, open, pour; one selling point only.

Model：Seedance 2.5 · Sound：Fabric / bottle foley

**Prompt core**：Lift, open, pour; one action; medium.

#### 03 Payoff

00:08–00:15 · Close / result

Result on a clean background; leave caption safe area.

Model：H3 · Sound：One VO line + light music

**Prompt core**：Result on clean background; caption safe area right.

- **Output**：30s talking head + SRT + cover
- **Time**：1–2 hours
- **Budget**：¥10–50

#### 01 Hook

00:00–00:05 · Close / front

First line is the result, not an introduction.

Model：HeyGen / Hedra · Sound：VO first

**Prompt core**：Front close; first line is the result; no reading.

#### 02 Proof

00:05–00:20 · Medium / demo

One verifiable action or screen result; do not cut five angles.

Model：Hedra / H3 · Sound：VO + room tone

**Prompt core**：One verifiable action or screen result.

#### 03 Close

00:20–00:30 · Close / CTA

One action line; leave caption space; no logo animation.

Model：HeyGen · Sound：VO lands

**Prompt core**：One CTA; caption space; no logo animation.

## 10-second tool picker: four questions, three cards

Pick the deliverable, then hardware and budget, then priority. The result is not "the best"; it is what to run first, what to keep as backup, and what to avoid under these conditions.

Change one variable at a time. Run 5s, 720p, three takes on the same prompt before 1080p/4K or 30s.

- **Deliverable**：90s drama / 15s short / Product film / Talking head / Brand / mood

- **Hardware**：No GPU / cloud only / 16GB GPU / 24GB or more

- **Monthly budget**：¥0–100 / ¥100–500 / ¥500+

- **Priority**：Speed / Control / local / Native audio

Directions, not a leaderboard. Prices, quotas and access follow the official pages.

## Prerequisites

- Read [/en/start/route/](../../start/en/route.md) , or already have a defined deliverable.
- Know your GPU / cloud credit / monthly budget; if not, pick the lowest tier.
- Prepare a log: model, length, resolution, time, cost, failure type.

## Steps

1. Pick one recipe: drama, product or talking head.
2. Copy its three to eight beats into a shot list without changing durations.
3. Run the four questions; get main / backup / avoid cards.
4. Run only the first test: 5s, 720p, three takes.
5. Log face, hands, text, audio sync, time and cost.
6. Change one variable per failure; then decide on 1080p.

## Copy-ready prompts / settings

**Lab control prompt**

```text
Subject: ____ (one character / one product).
Action: ____ (one action completed in 5s).
Camera: locked-off medium close; subject fills half the frame.
Light: soft window light from camera right; clean background.
Sound: room tone only; no music.
Output: 5s, 9:16, 720p; three takes on the same prompt.
Negative: face swap, extra hands, garbled text, camera shake, background jump.
```

## Checks

- Can name the beat count and total duration of each recipe.
- Knows the timeline is not video playback, and the recipe is not model footage.
- The tool result has main, backup and avoid, not a leaderboard.
- First test is fixed at 5s/720p/3 takes; no 4K first.
- The log includes face, hands, text, audio sync, time and cost.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Demo looks easy; my run fails | Watched output, not structure | Copy timeline and prompt | Run 5s first |
| Back to a leaderboard | Deliverable not fixed | Answer the four questions | Keep three tools |
| First test burns budget | Straight to 1080/4K/30s | 720p/5s/3 takes | Log before upgrade |
| Avatar lip sync fails | Side face / covered mouth / long line | Front close-up / short line | Use a human or H3 |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| The lab | ¥0 | No account needed |
| First 5s test | ¥0–20 | Cloud per-second billing |
| All three recipes | ¥50–200 | Before human edit |

## Page basis

- Version and date: tool and model parameters were checked on checked 2026-12-18 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it. Next price and version review: 2027-01-01.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Downloads

- [Demo recipe pack](../../assets/templates/en/lab-demo-pack.md) Three timelines + four questions + log

## Next

Take the selected stack to [/en/drama/](../../drama/en/index.md), [/en/short/15s/](../../short/en/15s.md) or [/en/tools/](../../tools/en/index.md); run the first 5s.

**相关阅读**

- [Tool hub →](../../tools/en/index.md)
- [Model matrix →](../../models/en/index.md)
- [Drama →](../../drama/en/index.md)
- [First 15s →](../../short/en/15s.md)

## Common failures and misconceptions

Common failures are using different prompts for each model and scoring by taste alone; the misconception is treating one run as a general conclusion. Avoid a single sample and lock conditions while recording full results.

## Worked example

For example, run one model comparison: use the same 5-second prompt across 3 models, generate 2 clips per model (6 total), score each on clarity, motion, text and audio from 1 to 5, and record 1 table before choosing.

**参考来源**（Sources; prices and availability follow the official page.）

- [MiniMax H3 pricing](https://platform.minimaxi.com/docs/guides/pricing-paygo)
- [Seedance 2.5](https://www.seedance.tv/zh/seedance-2-5)
- [Kling 4.0 Guide](https://kling.ai/quickstart/kling-4-model-user-guide)
