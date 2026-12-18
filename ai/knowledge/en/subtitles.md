---
related: [ai.knowledge-ai-voice.en, ai.start-route.en, ai.models.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "AI Subtitles and Translation Delivery: Five Checks After Auto-Generation"
summary: "Auto captions save most of the transcription time, yet numbers, names, line breaks and reading speed still need review. Deliver SRT and VTT through five steps: transcript, cueing, translation, styling, export."
lang: en
slug: "knowledge-subtitles"
section: "knowledge"
type: "ai"
level: "intermediate"
deep_minutes: 10
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/knowledge/subtitles/"
legacy_path: "/en/knowledge/subtitles/"
translation_key: "ai.knowledge-subtitles"
hero_eyebrow: "Tools & models / Delivery skill"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"SRT, VTT and one translated terminology sheet.","Time":"30–50 minutes","Cost":"0–60 CNY","Level":"Beginner","Not for":"Live captions or overlapping multi-speaker meeting notes need dedicated live tools and realtime review."}
meta: ["Delivery skill","TVCN AI Desk","Edited 2026-12-18"]
---
## Five-step proofing order

| Step | Check | Pass rule |
| --- | --- | --- |
| 1 Transcript | Numbers, names, negations | No errors against audio |
| 2 Cueing | Max 16 characters per line, at least 1.2s dwell | One line read in one glance |
| 3 Translation | Terminology, tone, no omissions | Checked against term sheet |
| 4 Styling | Size, outline, safe area, contrast | Never covers subject on vertical |
| 5 Export | SRT and VTT timecodes match | Reimport both in a player |

## Translate meaning, not characters

- Idioms and slang rarely survive literal translation; keep the information and tone, not the words.
- Write numbers and units in target-language style while keeping the value identical to audio.
- One idea per subtitle; split long lines instead of shrinking font size.

## Style and safe area

On vertical video keep captions above the bottom fifth and clear of platform buttons; use white with a thin outline on dark scenes and dark text on a translucent plate on bright scenes.

## Prerequisites

- A 60-second finished cut with final audio
- One auto-generated caption draft
- Brand and terminology sheet
- Target language and platform caption specs

## Steps

1. Import auto captions and listen through once, fixing numbers and names.
2. Recue lines to 16 characters or fewer with at least 1.2 seconds dwell.
3. Translate against the terminology sheet and flag uncertain terms.
4. Unify styling and keep the bottom safe area clear on vertical video.
5. Export SRT and VTT together, checking timecode and UTF-8 encoding.
6. Drop the subtitles back into a player and confirm they never cover the subject.

## Copy-ready prompts / settings

**术语表字段**

```text
原词 | 译法 | 是否保留英文 | 首次出现是否加注 | 禁用译法
```

## Checks

- All numbers, names and negations match the audio.
- Each line is 16 characters or fewer with at least 1.2 seconds dwell.
- Translation follows the terminology sheet.
- SRT and VTT timecodes match and files are UTF-8.
- Subtitles avoid the subject and platform buttons on vertical mobile playback.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Numbers misheard | No listen-through | Correct line by line | Replay before export |
| One subtitle spans two shots | Cut evenly by character count | Cue by meaning and cut | Rewrite as two short lines |
| Terms inconsistent | No glossary | Build glossary and replace | Second-person proofread |
| VTT shows garbled text | Wrong encoding | Export UTF-8 | Reimport in player |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| Auto transcription | 0-30 CNY | Built into tool |
| Manual proof | 30-40 minutes | Five-step workflow |
| Terminology sheet | 15 minutes | Reuse brand list |
| Total | 0-60 CNY | Excludes professional translation |

## Page basis

- Version and date: tool and model parameters were checked on checked 2026-12-18 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it. Next price and version review: 2027-01-01.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Next

After captions, run full export QC at /en/deliver/export/ or improve voice at /en/knowledge/ai-voice/.

**相关阅读**

- [Export & QC →](../../deliver/en/export.md)
- [AI voice limits →](ai-voice.md)
- [Editing →](../../drama/en/edit.md)

## Common failures and misconceptions

Common failures are misheard names, dropped numbers and shifted subtitle timing; the misconception is that natural voice means accurate content. Do not skip human review or treat automatic output as final.

## Worked example

For example, after auto-subtitling a 45-second product voice-over, check 5 items—brand name, price, “two for one” offer, line breaks, and caption-to-speech sync—then fix errors by editing the text file, not by re-timing every cue.

**参考来源**（Sources; prices and availability follow the official page.）

- [Descript](https://help.descript.com/hc/en-us)
- [Adobe](https://helpx.adobe.com/premiere-pro/user-guide.html)
