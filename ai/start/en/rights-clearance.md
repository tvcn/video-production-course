---
related: [ai.start-budget.en, ai.start-client-brief.en, ai.start-route.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Commercial Use and Rights Check for AI Video"
summary: "A tool can generate a clip, but that does not prove commercial clearance. Tick six items before publishing: account plan, model terms, reference assets, music and voice, likeness and platform rules."
lang: en
slug: "start-rights-clearance"
section: "start"
type: "ai"
level: "intermediate"
deep_minutes: 11
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/start/rights-clearance/"
legacy_path: "/en/start/rights-clearance/"
translation_key: "ai.start-rights-clearance"
hero_eyebrow: "Start here / Rights check"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"A six-item rights checklist and one asset source and licence list.","Time":"20–40 minutes","Cost":"0–200 CNY per month for plan checks","Level":"Beginner","Not for":"Content involving real news events, medical claims or financial promises needs separate legal review beyond this page."}
meta: ["Rights check","TVCN AI Desk","Edited 2026-12-18"]
---
## Six checks in publishing order

| Check | What to inspect | Common trap | Keep as evidence |
| --- | --- | --- | --- |
| Account plan | Commercial rights or watermark removal | Free tier is personal only | Plan page and receipt |
| Model terms | Ownership and restrictions | Some people or brands banned | Link to terms |
| Reference assets | Image, video, font and music licences | Search results are not licensed | Source link and licence |
| Voice | TTS commercial terms or signed consent | Cloning without consent | Consent or plan terms |
| Likeness and brands | Faces, marks, crests, house numbers | Passer-by faces or brand close-ups | Masking record |
| Platform rules | AI labels and ad claim rules | Missing AI label limits reach | Upload screenshot |

## Three most-missed boundaries

- Assets generated on a free plan may not be cleared for commercial use even if you wrote the prompt.
- Replace outputs that resemble celebrities, mascots or protected characters from reference images.
- Voice cloning needs written consent naming purpose and term, not a chat message saying yes.

## When unsure

Write “uncertain” as a to-do and never release on a feeling. Replacing an asset costs far less than a takedown and rework after publishing.

## Prerequisites

- Screenshots of tool plans
- Source records for every reference image, video or track
- Likeness or voice consent
- Link to current platform rules

## Steps

1. Open the tool plan page and screenshot the commercial terms for the current plan.
2. List every external asset in the cut with link, licence, author and use.
3. Check each voice: does the TTS role or signed consent cover commercial use and term?
4. Inspect faces, plates, house numbers, crests and brand marks; mask what is needed.
5. Check the platform rules page for required AI labels and ad disclosures.
6. Store the six-item checklist and asset list in the release pack; publish only when all pass.

## Copy-ready prompts / settings

**素材来源记录字段**

```text
素材ID | 类型 | 原始链接 | 作者/来源 | 许可名称 | 是否可商用 | 出镜/声音授权 | 使用位置(时间码)
```

## Checks

- Plan and model terms are screenshotted and stored.
- Every music track, font and image has a named licence source.
- Every visible face or voice has consent or has been replaced.
- Required AI labels are present on the platform upload.
- No unlicensed brand, character or medical claim remains in the cut.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Copyright notice after release | Uncleared music or reference | Take down and replace | Rebuild the asset list |
| Ad rejected | Absolute efficacy claim | Rewrite copy with evidence | Check ad rules again |
| Client disputes ownership | Contract lacks IP terms | Sign a delivery and rights clause | Archive prompts and generation logs |
| Voice complaint | Clone scope unclear | Mute track and replace voice | Get written consent or use licensed voice |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| Plan review | 20 minutes | Existing subscription |
| Asset replacement | 0-200 CNY | Licensed music/font |
| Labels and captions | 15 minutes | Built into platform |
| Total | about 0-200 CNY | Excludes legal advice |

## Page basis

- Version and date: tool and model parameters were checked on checked 2026-12-18 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it. Next price and version review: 2027-01-01.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Next

After rights pass, run the export spec check at /en/deliver/export/ or fix picture issues at /en/fix/.

**相关阅读**

- [Export & QC →](../../deliver/en/export.md)
- [Fix desk →](../../fix/en/index.md)
- [Hardware & budget →](budget.md)

## Common failures and misconceptions

Common failures are briefs missing delivery ratios or deadlines, and rights gaps surfacing just before publish; the misconception is treating verbal permission as commercial clearance. Avoid fixing process after the fact and clear the checklist before work starts.

## Worked example

For example, clear one 15-second AI-assisted ad by logging 6 items—source prompts and model terms, reference image licence, background music, real person or avatar consent, brand logo use, and platform disclosure; publish only when all 6 rows have a document and date.

**参考来源**（Sources; prices and availability follow the official page.）

- [Runway official](https://docs.dev.runwayml.com/)
- [ElevenLabs](https://elevenlabs.io/docs)
