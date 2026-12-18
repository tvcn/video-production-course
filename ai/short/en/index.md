---
related: [ai.short-15s.en, ai.short-beauty-product.en, ai.short-food-menu.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Short-form AI video: 15s, product and talking-head recipes"
summary: "Three short formats, three different jobs. Pick one, run three shots, and do not turn a 15-second clip into a ten-shot trailer. Each recipe below is a starting structure, not a model demo."
lang: en
slug: "short"
section: "short"
type: "ai"
level: "intermediate"
deep_minutes: 13
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/short/"
legacy_path: "/en/short/"
translation_key: "ai.short"
hero_eyebrow: "Short-form / Format hub"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"One 3-shot plan + three 5s tests + one exportable cut.","Time":"30–90 minutes","Cost":"¥0–50","Level":"Beginner","Not for":"You want to compress a 90-second story into 15 seconds. Pick one selling point or one action."}
meta: ["Format hub","TVCN AI Desk","Edited 2026-12-18"]
---
## Three recipes, one job each

A 15s short sells one thing. A product film proves one physical detail. A talking head delivers one claim. If you cannot say the job in one sentence, the edit will not fix it.

| Recipe | Job | Shots | First test |
| --- | --- | --- | --- |
| 15s short | One hook, one demo, one payoff | 3 | 5s / 720p / 3 takes |
| Product film | Label, hand, result | 3 | 5s / 720p / 3 takes |
| Talking head | Hook, proof, CTA | 3 | 10s / 720p / 1 take |

## 15s short: hook, demo, payoff

The first three seconds carry the whole clip. If the result is not visible or audible by 3s, rewrite the hook before generating more shots.

| Time | Shot | Action | Sound |
| --- | --- | --- | --- |
| 0–3s | Close | State the result; no logo, no intro | VO first |
| 3–8s | Medium | One action that proves the claim | Foley + VO |
| 8–15s | Close | Payoff; leave caption safe area | One closing line |

## Product film: label, hand, result

Do not ask the model to render label text. Shoot the real label or add typography in the edit.

| Time | Shot | Action | Sound |
| --- | --- | --- | --- |
| 0–3s | Macro | Label fills half the frame; hand enters | Room tone |
| 3–8s | Medium | Lift, open, pour; one action only | Product foley |
| 8–15s | Close | Result on a clean background; caption space right | One VO line |

## Talking head: hook, proof, CTA

Front light, short sentences, one camera angle. A side-face avatar with a covered mouth is a lip-sync failure waiting to happen.

| Time | Shot | Action | Sound |
| --- | --- | --- | --- |
| 0–5s | Close / front | First line is the result, not a bio | VO first |
| 5–20s | Medium | One verifiable action or screen result | VO + room tone |
| 20–30s | Close / front | One CTA; leave caption space | VO lands |

## Choose one and run it

Do not produce all three in one day. Choose the recipe that matches the deliverable; run the first test; log face, hands, text, audio sync, time and cost; then decide whether the format is viable.

## Prerequisites

- One platform and one aspect ratio.
- One subject: a product, a face, or a result.
- A 5s test budget and a retry cap.
- Read [/en/lab/](../../lab/en/index.md) if you have not seen the three recipe timelines.

## Steps

1. Write the job in one sentence: sell, prove, or explain.
2. Pick the matching recipe and copy its three shots.
3. Set 5s / 720p / 3 takes for the first test.
4. Log face, hands, text, audio sync, time and cost.
5. Cut the best take to 15s; do not add a fourth shot.
6. Export with captions and check the first frame.

## Copy-ready prompts / settings

**15s short control prompt**

```text
Subject: ____ (one product or one person).
Job: ____ (one result the viewer must understand).
Shot: locked-off medium close; subject fills half the frame.
Action: one action completed in 5s.
Light: soft window light; clean background.
Sound: room tone only; no music.
Output: 5s, 9:16, 720p; three takes.
Negative: extra hands, label text, camera shake, background jump.
```

**Product label shot**

```text
Macro shot of the real product label, label fills half the frame, one hand enters from frame right, hold 0.5s, soft side light, no generated text, 5s, 9:16.
```

## Checks

- The clip has one job, not three.
- The first three seconds show or say the result.
- There are exactly three shots.
- The first test was 5s / 720p / 3 takes.
- Label text was shot or added in post, not generated.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Hook is slow | Intro before result | Move result to 0s | Cut the intro |
| Too many shots | No single job | Keep three shots | Drop the fourth |
| Label is garbled | Model-generated text | Shoot the real label | Add type in post |
| Avatar mouth fails | Side face or covered mouth | Front close-up, short line | Use a human |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| Three 5s tests | ¥0–20 | Cloud per-second billing |
| One 15s finish | ¥10–50 | Before human edit |
| Product label shoot | ¥0 | Phone + window light |

## Page basis

- Version and date: tool and model parameters were checked on checked 2026-12-18 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it. Next price and version review: 2027-01-01.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Downloads

- [16-shot list](../../assets/templates/en/16-shot-list.csv) Trim to three shots
- [Demo recipe pack](../../assets/templates/en/lab-demo-pack.md) Three timelines + log

## Next

Read [/en/short/15s/](15s.md) for the full 15s walkthrough, or [/en/deliver/export/](../../deliver/en/export.md) for platform specs.

**相关阅读**

- [First 15s →](15s.md)
- [Demo lab →](../../lab/en/index.md)
- [Tools →](../../tools/en/index.md)
- [Export →](../../deliver/en/export.md)

## Common failures and misconceptions

Common failures are warped product labels, hands passing through objects and brand-colour drift; another misconception is mistaking generation speed for delivery speed. Check all 3 items on every final clip before delivery.

## Worked example

For example, pick a format before generating: a 15-second teaser (3 shots), a 20-second product demo (4 shots) or a 30-second talking head (1 continuous take plus 2 inserts); write the shot count and one acceptance check for each, then choose the one your reference assets can support.

**参考来源**（Sources; prices and availability follow the official page.）

- [Seedance 2.5](https://www.seedance.tv/zh/seedance-2-5)
- [Kling 4.0 guide](https://kling.ai/quickstart/kling-4-model-user-guide)
