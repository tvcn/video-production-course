---
related: [ai.fix-compression.en, ai.fix-watermark-license.en, ai.start-route.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "AI video fix desk: hands, faces, flicker, text and sync"
summary: "Fix the symptom, not the whole pipeline. Reproduce the failure, isolate one variable, change one thing, and run three takes. If the same failure survives three takes, change the model or the shot."
lang: en
slug: "fix"
section: "fix"
type: "ai"
level: "intermediate"
deep_minutes: 12
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/fix/"
legacy_path: "/en/fix/"
translation_key: "ai.fix"
hero_eyebrow: "Fix & deliver / Symptom desk"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"A symptom card: symptom, cause, first fix, retest result.","Time":"10–30 minutes","Cost":"¥0–20","Level":"Beginner","Not for":"You want a magic prompt that fixes every shot. No prompt does."}
meta: ["Symptom desk","TVCN AI Desk","Edited 2026-12-18"]
---
## Symptom table: first fix, second fix

Start with the visible symptom. Do not change the model, the prompt and the seed at the same time; then you learn nothing.

| Symptom | Likely cause | First fix | If it survives |
| --- | --- | --- | --- |
| Extra or fused hands | Hand action too complex | One hand, one action, hide the other | Change shot size or model |
| Face drift | Too many references / angle change | Front close-up, 2–3 refs | Lock the character / recast |
| Flicker or texture boil | Temporal model or too much detail | Shorter clip, simpler background | Try another model |
| Garbled text | Model-rendered text | Remove text from prompt | Shoot the label / add type |
| Lip sync off | Side face, covered mouth, long line | Front close-up, 5s line | Human or H3 native audio |
| Background jumps | Cut or camera move | Locked-off, one background | Split into two shots |
| Audio drifts | Separate audio pipeline | Generate audio with picture | Align in edit |
| Too slow / expensive | Too many retries | 720p, 5s, three takes | Change stack |

## Fix order: symptom → variable → retest

Write the symptom in six words or fewer. Name the one variable you will change. Run three takes with everything else fixed. If all three fail, change the next variable. Do not judge a model on one bad take.

## When to stop

Stop when the shot is usable at 50–70%, or when three takes on the same variable fail. ‘Usable’ means the audience will not notice at normal speed. Do not chase a perfect frame that the story does not need.

## Prerequisites

- The original prompt, seed, model and settings.
- The failed clip, not just a screenshot.
- A retry cap: three takes per variable.
- Read [/en/lab/](../../lab/en/index.md) for the first-test log.

## Steps

1. Reproduce the failure at 5s/720p.
2. Name the symptom in six words.
3. Change one variable only.
4. Run three takes and log the result.
5. If all three fail, change the next variable.
6. If two variables fail, change the shot or model.

## Copy-ready prompts / settings

**Fix-test control prompt**

```text
Subject: ____ (one character or product).
Shot: locked-off medium close, one action, one background.
Output: 5s, 9:16, 720p; three takes.
Keep constant: seed if supported, light direction, lens, duration.
Change one: hand action / reference count / background / model.
Negative: extra hands, face swap, text, camera shake, background jump.
```

## Checks

- Symptom is named in six words or fewer.
- Only one variable changed.
- Three takes were run before changing the model.
- The retest is logged with face, hands, text, audio, time, cost.
- A stop rule was written before retrying.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Changing everything | No isolation | One variable per test | Log the variable |
| One bad take = bad model | Small sample | Run three takes | Compare at speed |
| Fixing in post | Model failure | Regenerate or reshoot | Accept a simpler shot |
| Endless retries | No stop rule | Cap at three per variable | Change shot |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| One fix test | ¥0–20 | Three 5s takes |
| One model switch | ¥0–50 | Re-test the same shot |
| Reshoot a label | ¥0 | Phone + window light |

## Page basis

- Version and date: tool and model parameters were checked on checked 2026-12-18 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it. Next price and version review: 2027-01-01.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Downloads

- [QC checklist](../../assets/templates/en/qc-checklist.md) Technical and visual checks
- [Model test card](../../assets/templates/en/model-test-card.md) Log one variable at a time

## Next

Go to [/en/tools/](../../tools/en/index.md) for tool boundaries, [/en/models/](../../models/en/index.md) for model choice, or [/en/lab/](../../lab/en/index.md) for the first-test log.

**相关阅读**

- [Tools →](../../tools/en/index.md)
- [Models →](../../models/en/index.md)
- [Export & QC →](../../deliver/en/export.md)
- [Demo lab →](../../lab/en/index.md)

## Common failures and misconceptions

A common misconception is compressing or sharpening harder when the picture looks soft; failures usually start in the source, frame rate or bitrate setting. Locate whether the problem is the master, the export or platform re-compression before fixing it.

## Worked example

For example, triage a rejected 15-second ad in 10 minutes: check hands first (3 shots), then face identity (2 shots), then flicker and text (1 shot each); fix only the failing category, re-export once, and attach the before/after frame numbers to the ticket.

**参考来源**（Sources; prices and availability follow the official page.）

- [ComfyUI docs](https://docs.comfy.org/)
- [MiniMax H3](https://www.minimax.io/news/minimax-h3-open-source)
- [Kling 4.0 guide](https://kling.ai/quickstart/kling-4-model-user-guide)
