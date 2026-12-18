---
related: [ai.drama-audio.en, ai.drama-character.en, ai.drama-edit.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Character and Scene Continuity Check: No New Face in Shot 7"
summary: "Mid-drama generations often flip clothing, hair or light direction. Use a six-column continuity table to check every shot after locking references, light side and prop positions."
lang: en
slug: "drama-continuity-check"
section: "drama"
type: "ai"
level: "intermediate"
deep_minutes: 11
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/drama/continuity-check/"
legacy_path: "/en/drama/continuity-check/"
translation_key: "ai.drama-continuity-check"
hero_eyebrow: "Drama / Continuity check"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"A 16-row continuity sheet plus three locked character reference portraits.","Time":"45–70 minutes","Cost":"0–80 CNY for retest generations","Level":"Intermediate","Not for":"Single-shot product close-ups or landscape-only films with no cross-shot character continuity."}
meta: ["Continuity check","TVCN AI Desk","Edited 2026-12-18"]
---
## Six-column continuity sheet

| Column | Write down | Pass rule |
| --- | --- | --- |
| Character look | Hair, wardrobe, makeup, accessories | Matches reference |
| Light side | Key from screen left, right, back or front | No flip between neighbours |
| Props | Cup, phone or letter in which hand | Same hand in one scene |
| Screen direction | Character faces left or right | Eyelines do not cross axis |
| Set layout | Door, window and table positions | Background stays put |
| Time and weather | Day/night, rain/sun, dry/wet hair | Matches scene |

## Lock references before batch generation

- Pick one frontal reference per character and never change it mid-scene; change only one variable per test.
- Write light direction into every prompt: key from screen left, window on right.
- Check the sheet every four shots instead of discovering a new face after all sixteen.

## Eyeline and axis checks

If A looks right and B looks left, the cut reads as a conversation. Write each eyeline next to the shot row and mark axis-crossing shots red for regeneration.

## Prerequisites

- At least one locked reference portrait per character
- A 16-shot list
- A scene floor plan with key light direction
- Wardrobe and prop list

## Steps

1. Choose one frontal reference per character and name it char\_A\_v1.png without overwriting later.
2. Draw a simple floor plan with doors, windows and key light direction.
3. Fill all 16 rows of the six-column sheet with expected values before generating.
4. Generate scene by scene; stop every four shots to check columns and log mismatches.
5. Regenerate mismatched shots by changing one variable, keep the best take and update the sheet.
6. Assemble a 90-second rough cut and have a second person blind-check faces, wardrobe and eyelines.

## Copy-ready prompts / settings

**统一光向提示词后缀**

```text
角色外观与参考图一致；主光来自画面左侧，背景窗在右侧；服装为____；发型为____；不要改变配饰；同一场景保持桌面道具位置不变。
```

## Checks

- All 16 rows contain expected and observed values.
- Hair, wardrobe and accessories stay consistent for each character.
- Key light does not flip sides between adjacent shots.
- Dialogue eyelines face each other without crossing the axis.
- Props do not swap hands or vanish within one scene.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Face changes in shot seven | Reference image swapped mid-way | Return to char_A_v1.png | Regenerate with one variable changed |
| Light flips sides | Prompt omitted light direction | Add the light suffix | Regenerate both adjacent shots |
| Characters look same side | Eyeline missing from shot list | Write eyeline direction | Swap one shot or regenerate |
| Cup changes hands | Prop column empty | Record hand position | Hide cut with insert or regenerate |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| Reference lock | 2 per character | Local or generated |
| 16-shot generation | 2-3 takes each | 2x retry factor |
| Checks and regens | about 20 percent | One variable per regen |
| Total | 0-80 CNY | Excludes voice and edit |

## Page basis

- Version and date: tool and model parameters were checked on checked 2026-12-18 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it. Next price and version review: 2027-01-01.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Next

Once continuity passes, add voice and lip sync at /en/drama/audio/ and rough-cut at /en/drama/edit/.

**相关阅读**

- [Character consistency →](character.md)
- [Shot generation →](shots.md)
- [Storyboard →](storyboard.md)

## Common failures and misconceptions

The common failure is character and screen-direction drift by shot 2; the misconception is treating one good generated shot as a usable scene. Return to the reference images and shot plan rather than hiding continuity errors with more rerolls.

## Worked example

For example, in shot 7 of a 16-shot episode, compare the character's jacket zipper, the doorframe colour and the hairstyle against the shot-3 reference board; if 2 of 3 markers drift, regenerate shot 7 once with the reference image attached, and if it still drifts swap to a 2-second reaction close-up.

**参考来源**（Sources; prices and availability follow the official page.）

- [Kling official](https://kling.ai/quickstart/kling-4-model-user-guide)
- [Runway official](https://docs.dev.runwayml.com/)
