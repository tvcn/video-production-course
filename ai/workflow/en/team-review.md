---
related: [ai.workflow.en, ai.start-route.en, ai.models.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Small-Team Review and Version Naming: One 30-Minute Revision Loop"
summary: "The worst review note is “it feels off”. Give each round three fixed questions, timecoded comments and one version number so notes land on specific shots instead of reopening the whole direction."
lang: en
slug: "workflow-team-review"
section: "workflow"
type: "ai"
level: "intermediate"
deep_minutes: 10
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/workflow/team-review/"
legacy_path: "/en/workflow/team-review/"
translation_key: "ai.workflow-team-review"
hero_eyebrow: "Fix & deliver / Team workflow"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"One timecoded revision sheet and one newly numbered version file.","Time":"30 minutes per round","Cost":"0 CNY","Level":"Beginner","Not for":"Formal commercials needing executive sign-off or legal review should follow contract approval meetings."}
meta: ["Team workflow","TVCN AI Desk","Edited 2026-12-18"]
---
## Ask only three questions per round

| Question | What to watch | Pass rule |
| --- | --- | --- |
| Is it clear? | Does the first five seconds state the topic? | A second person can restate it |
| Is it credible? | Do picture and copy support each other? | No obvious exaggeration or goof |
| Does it hold attention? | Does pace collapse in the middle? | No dead pause over two seconds |

## Version names change in three places

- Major v01 and v02 mark a change of direction; minor v01a and v01b mark tweaks inside one direction.
- Use a fixed file name: project\_duration\_ratio\_version\_date.mp4, for example bakery\_30s\_9x16\_v02\_20261217.mp4.
- Create one new version per round and move the old file to archive instead of overwriting it.

## Every note needs a timecode

Rewrite “the pace feels slow” as “00:08-00:12 has a four-second wide; trim to two seconds or replace with a product close-up”. Notes without timecodes stay in the discussion list, not the revision sheet.

## Prerequisites

- Playable 60-second rough cut
- Shared comment doc or frame grabs
- Named approver for this round
- Status of the previous revision sheet

## Steps

1. When sending the rough cut, state version number, duration, aspect ratio and the single approver for the round.
2. Watch once muted, then once with sound, so music does not steer picture notes.
3. Answer the three fixed questions and attach a timecode and concrete action to each note.
4. Merge duplicates, keep the revision sheet to eight items or fewer and mark must-fix versus optional.
5. Export a new version number, move the old file into archive and never overwrite the original.
6. Close resolved items on the sheet; for open items, record why and book the next round.

## Copy-ready prompts / settings

**审片修改单表头**

```text
编号 | 时间码 | 问题 | 修改动作 | 必改/可选 | 负责人 | 状态 | 关闭版本号
```

## Checks

- One named approver owns this round.
- Every note includes a timecode and a specific action.
- No more than eight notes, with must-fix and optional separated.
- The new file uses a new version number and the old file is not overwritten.
- All resolved items are marked closed on the sheet.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Review reopens direction | No fixed questions | Return to the three questions | Park new direction for next version |
| Notes contradict each other | Everyone gives notes | Name one approver | Approver resolves conflicts |
| Cannot find latest file | Messy naming | Use project_duration_ratio_version_date | Move olds to archive |
| Missed fixes | No closure tracking | Track status and version per note | Tick sheet before export |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| Review session | 30 minutes | Shared call |
| Fixes and export | Per note | Editing hours |
| Archive | 5 minutes | archive folder |
| Total | 0 CNY | Excludes labour |

## Page basis

- Version and date: tool and model parameters were checked on checked 2026-12-18 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it. Next price and version review: 2027-01-01.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Next

Once review is stable, see export settings and QC rules at /en/deliver/export/.

**相关阅读**

- [Export & QC →](../../deliver/en/export.md)
- [Export & QC →](../../deliver/en/export.md)
- [Compression softness →](../../fix/en/compression.md)

**参考来源**（Sources; prices and availability follow the official page.）

- [Adobe](https://helpx.adobe.com/premiere-pro/user-guide.html)
- [Blackmagic Design](https://www.blackmagicdesign.com/products/davinciresolve)
