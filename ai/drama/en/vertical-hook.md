---
related: [ai.drama-audio.en, ai.drama-character.en, ai.drama-continuity-check.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Vertical Drama Hook: Conflict First, Context Second"
summary: "Vertical viewers may swipe at second two. Do not open with a title card or scenery: start on a visible conflict, an odd action or a line with a cost, then supply relationships by seconds four to eight."
lang: en
slug: "drama-vertical-hook"
section: "drama"
type: "ai"
level: "intermediate"
deep_minutes: 10
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/drama/vertical-hook/"
legacy_path: "/en/drama/vertical-hook/"
translation_key: "ai.drama-vertical-hook"
hero_eyebrow: "Drama / Drama craft"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"Three hook scripts plus one eight-shot opening storyboard.","Time":"40–60 minutes","Cost":"30–120 CNY for generation tests","Level":"Beginner","Not for":"Brand mood films or slow documentary shorts do not need conflict in the first three seconds; do not force this recipe."}
meta: ["Drama craft","TVCN AI Desk","Edited 2026-12-18"]
---
## Three hook types that work

| Hook | Picture | Risk | Fit |
| --- | --- | --- | --- |
| Visible conflict | Shove, dropped object or blocked door on screen | Dangerous action may be restricted | Family or workplace conflict |
| Odd action | Hero does something out of place, e.g. washing dishes in a gown | Premise may confuse | Comedy and reversals |
| Costly line | First line names money, deadline or loss | Line too long to finish | Suspense and emotion |

## Shot budget for the first eight seconds

- 0-1.5s: single subject in close or medium shot, conflict action already present.
- 1.5-3s: cut to reverse or insert hand prop so the audience confirms something happened.
- 3-5s: one line or subtitle under ten characters stating the cost.
- 5-8s: pull back or track to establish positions; avoid eight seconds of headshots.

## Do not open with these

Big title cards, city aerials, a slow walk toward camera, two seconds of black or scenery unrelated to the plot. Move them later for breathing room.

## Prerequisites

- One core conflict: who wants what and who blocks it
- Two character references
- One shootable location
- Vertical 9:16 frame

## Steps

1. Write one conflict: A wants X, B blocks it because Y.
2. Write three hooks around it: an action hook, an odd-action hook and a cost line.
3. Turn each hook into two shots with shot size and action.
4. Generate two five-second tests for each hook and keep the one where action reads.
5. Add shots five to eight to establish relationships and check that eight shots read in eight seconds.
6. Recut on dialogue and action, then export a 9:16 preview for a blind review by a second person.

## Copy-ready prompts / settings

**冲突钩子提示词**

```text
9:16 竖屏，中近景，单一主体。动作：____（一个明确的冲突动作，不要血腥）。环境：____。镜头：固定或轻手持，不要航拍。光：____。时长 5 秒。禁忌：不要文字、不要慢动作、不要多人同时做复杂动作。
```

## Checks

- A conflict action or cost line appears within the first three seconds.
- At least two shot sizes change within eight seconds instead of one long close-up.
- The first line or subtitle is ten characters or fewer.
- One of the three hooks lets a blind viewer restate the conflict.
- Characters keep consistent clothing and hair across shots.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| First three seconds look like a trailer | Cannot cut the intro | Move conflict to frame one | Move title card to the end |
| Action generation turns to mush | Multiple people in complex motion | Split into single-action shots | Insert a reaction shot |
| Viewer cannot read relationships | Eight seconds of close-ups | Add a wide at second five | Add reverse shot |
| Subtitles cover action | Ignored vertical safe area | Move captions above lower fifth | Check on a phone |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| Three hook tests | 30-80 CNY | Two 5s takes each |
| Relationship pickups | 20-40 CNY | Local or cloud |
| Edit and subtitles | 30 minutes | Editing app |
| Total | 30-120 CNY | Excludes cast |

## Page basis

- Version and date: tool and model parameters were checked on checked 2026-12-18 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it. Next price and version review: 2027-01-01.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Next

Once the hook works, finish the 16-shot board at /en/drama/storyboard/ or lock characters at /en/drama/character/.

**相关阅读**

- [Storyboard →](storyboard.md)
- [Character consistency →](character.md)
- [Shot generation →](shots.md)

## Common failures and misconceptions

The common failure is character and screen-direction drift by shot 2; the misconception is treating one good generated shot as a usable scene. Return to the reference images and shot plan rather than hiding continuity errors with more rerolls.

## Worked example

For example, cut two 3-second openings for the same 15-second episode: A starts with the slap, B starts with the line “She is not my sister.” Show both to 5 viewers, keep the version that makes at least 3 ask who she is, then lock the rest of the cut.

**参考来源**（Sources; prices and availability follow the official page.）

- [Kling official](https://kling.ai/quickstart/kling-4-model-user-guide)
- [MiniMax](https://platform.minimax.io/docs/guides/video-generation)
