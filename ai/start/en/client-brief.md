---
related: [ai.start-budget.en, ai.start-rights-clearance.en, ai.start-route.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Client Brief Breakdown: One Page Decides the Deliverable"
summary: "When a client says “make something cool”, do not open a generator yet. Turn one sentence into five boxes: deliverable, platform, duration, prohibitions and approver. Fill the gaps before discussing models or budget."
lang: en
slug: "start-client-brief"
section: "start"
type: "ai"
level: "intermediate"
deep_minutes: 11
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/start/client-brief/"
legacy_path: "/en/start/client-brief/"
translation_key: "ai.start-client-brief"
hero_eyebrow: "Start here / Pre-production"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"A one-page brief plus a shot-count and budget estimate sheet.","Time":"30–45 minutes","Cost":"0 CNY (manual)","Level":"Beginner","Not for":"Projects already contracted with a locked storyboard should go to delivery pages; this page is only for unclear briefs."}
meta: ["Pre-production","TVCN AI Desk","Edited 2026-12-18"]
---
## Fill all five boxes before quoting

A brief is not a copy of the client's message: it translates a feeling into checkable numbers. Write down deliverable count and aspect ratio, platform, duration, prohibitions and approver.

If two boxes are empty, send a five-question confirmation first. Guessing usually costs five to ten times more than asking.

## Convert duration into shot count

| Deliverable | Pace | Shot estimate | Note |
| --- | --- | --- | --- |
| 15s vertical ad | Fast 1.2-1.8s per shot | 9-12 shots | Include one product lock-off |
| 30s brand film | Medium 2-3s per shot | 10-15 shots | Keep one breathing wide |
| 90s explainer | Information first 3-5s | 18-26 shots | Include 2-3 diagrams |
| 3m recap | Narrative 3-6s | 30-45 shots | Include 3-5 interview clips |

## Four multipliers for the budget

- Count usable shots, then multiply by retry factor: 1.8-2.5x for cloud generation, 1.3-1.6x for local.
- List voice, music and subtitles separately from generation cost.
- Keep 15 percent contingency; one change of direction can trigger a full regeneration.
- State two revision rounds included and price extra shots per item.

## Prerequisites

- Client's exact words from chat or meeting notes
- Known platform and account specs
- Budget cap and deadline
- Who holds final approval

## Steps

1. Copy the client's words, circle every adjective and verb, then rewrite adjectives as observable pictures.
2. Fill five boxes: deliverable, platform, duration, prohibitions and approver.
3. Look up the shot-count range for the deliverable type and write one total.
4. Apply the retry multiplier for generations and cost, then list voice, music and subtitles separately.
5. Send a one-page confirmation asking the client to reply “confirmed” or name the item to change.
6. Save the approved brief in the project folder as 00\_brief\_v1.md and only append later versions.

## Copy-ready prompts / settings

**向客户确认的 5 问模板**

```text
为了避免返工，请确认这 5 项：
1）交付几条、横版还是竖版？
2）发在哪个平台/账号？
3）每条时长上限？
4）绝对不能出现的人、品牌、词或画面？
5）最终由谁确认通过？
回复“按此执行”或直接修改其中编号即可。
```

## Checks

- All five boxes have concrete answers with no empty words such as “premium”.
- Every deliverable carries a platform and a duration number.
- Prohibitions are a written list rather than a verbal reminder.
- Shot count and budget can be recalculated from ranges.
- The approver's name and confirmation method are in the brief.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Client says make a sample first | Five boxes are empty | Send the five-question template | Generate only after written confirmation |
| Quote doubles later | Retry multiplier missing | Recalculate with 2x retries | Issue a change order |
| Captions cropped by platform | Safe area not confirmed | Check platform spec sheet | Re-lay captions in safe area |
| Client keeps changing style | Approver unclear | Name one approver | Change one direction per round |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| Brief confirmation | 30-45 minutes | No generation fee |
| Generation tests | 20-80 CNY | Shot count x retry |
| Voice and subtitles | 0-60 CNY | Listed separately |
| Total | about 20-140 CNY | Excludes labour |

## Page basis

- Version and date: tool and model parameters were checked on checked 2026-12-18 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it. Next price and version review: 2027-01-01.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Next

Once the brief is confirmed, choose a route at /en/start/route/ or start your first 15-second cut at /en/short/15s/.

**相关阅读**

- [Starter route →](route.md)
- [First 15s →](../../short/en/15s.md)
- [Export & QC →](../../deliver/en/export.md)

## Common failures and misconceptions

Common failures are briefs missing delivery ratios or deadlines, and rights gaps surfacing just before publish; the misconception is treating verbal permission as commercial clearance. Avoid fixing process after the fact and clear the checklist before work starts.

## Worked example

For example, turn a client's two-line request into a one-page brief: one 20-second vertical video, 3 selling points, 2 must-show features, 1 delivery date, 16:9 and 9:16 outputs, and a single approver; ask the client to sign off on that page before generating any shot.

**参考来源**（Sources; prices and availability follow the official page.）

- [Runway official](https://docs.dev.runwayml.com/)
- [Veo on fal](https://fal.ai/veo-3.1)
