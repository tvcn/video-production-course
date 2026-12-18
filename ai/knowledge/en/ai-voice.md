---
related: [ai.knowledge-subtitles.en, ai.start-route.en, ai.models.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "AI Voice and Voice Cloning Limits: What Is Usable"
summary: "AI voice saves a recording booth, but delivery, proper-noun pronunciation and cloning consent each need separate checks. Separate TTS, stock voices and human cloning before picking a tool."
lang: en
slug: "knowledge-ai-voice"
section: "knowledge"
type: "ai"
level: "intermediate"
deep_minutes: 10
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/knowledge/ai-voice/"
legacy_path: "/en/knowledge/ai-voice/"
translation_key: "ai.knowledge-ai-voice"
hero_eyebrow: "Tools & models / Tool boundary"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"A 90-second WAV voice-over, a pronunciation sheet and a rights record.","Time":"40–70 minutes","Cost":"0–100 CNY","Level":"Beginner","Not for":"Celebrity impressions, dialect acting or live agent voice need human talent or dedicated dialogue stacks."}
meta: ["Tool boundary","TVCN AI Desk","Edited 2026-12-18"]
---
## Choosing among three voice options

| Option | Good for | Check | Never use for |
| --- | --- | --- | --- |
| Stock TTS | Explainers, tutorials, fast voice-over | Commercial terms and quota | Brand films needing a personal voice |
| Licensed voice library | Ads and product films | Voice origin and licence scope | Imitating real celebrities |
| Human voice clone | Fixed-show narration | Written consent and term | Public figures without consent |

## Robot sound is usually a script problem

- Long sentences with unclear punctuation leave no room for pauses; split to 15-20 characters.
- Numbers, abbreviations and brand names are misread; write a respelling table first.
- One speed for the whole track sounds flat; add a 0.3-second pause before key lines.

## Four places to listen before delivery

Opening line, numbers and units, brand name and closing call to action. Regenerate the section if any is wrong rather than splicing a broken tone.

## Prerequisites

- A locked 90-second script
- Proper-noun pronunciation sheet
- Tool account and plan terms
- Target loudness -14 or -16 LUFS

## Steps

1. Split the 90-second script into five to seven sentences of 15–20 characters each.
2. Build a pronunciation table that respells tricky words for the model.
3. Pick a stock voice and test the first two sentences for pace.
4. Generate section by section, note each duration and check pauses.
5. Join sections into one WAV, set target loudness and check peaks.
6. Screenshot plan terms and voice source, then archive with the pronunciation sheet.

## Copy-ready prompts / settings

**口播停顿控制**

```text
请用自然中文口播，语速偏中慢，句间停顿 0.3 秒；数字逐位读；品牌名“____”读作“____”；不要在句中断气；情绪保持平静可信。
```

## Checks

- No mechanical breaths or broken phrasing in the 90-second track.
- Proper nouns, numbers and brand names are pronounced correctly.
- Loudness meets target and true peak stays below -1 dBTP.
- The chosen voice has a commercial-use record.
- No cloned voice is used without consent.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Brand name mispronounced | Raw text sent to model | Write a respelling table | Regenerate that sentence |
| Voice sounds robotic | Sentences too long and fast | Split to 15-20 characters | Add 0.3-second pauses before key lines |
| Sections feel spliced | Voice or pace changes per section | Lock one voice preset | Regenerate whole section |
| Platform flags voice | Unlicensed clone | Switch to stock voice | Obtain written consent |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| Stock voice | 0-80 CNY/month | Plan quota |
| Human clone consent | Separate contract | Subject only |
| Proof and loudness | 20 minutes | Editing app |
| Total | 0-100 CNY | Excludes voice actor |

## Page basis

- Version and date: tool and model parameters were checked on checked 2026-12-18 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it. Next price and version review: 2027-01-01.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Next

After voice-over, add lip sync and ambience at /en/drama/audio/ or check exports at /en/deliver/export/.

**相关阅读**

- [Voice and lip sync →](../../drama/en/audio.md)
- [Talking head →](../../short/en/talking-head.md)
- [Export & QC →](../../deliver/en/export.md)

## Common failures and misconceptions

Common failures are misheard names, dropped numbers and shifted subtitle timing; the misconception is that natural voice means accurate content. Do not skip human review or treat automatic output as final.

## Worked example

For example, record 30 seconds of your own voice, generate 2 synthetic takes of the same 12-word line, and compare pronunciation, pauses and room tone; use the synthetic voice only when all 3 pass and the written consent or platform licence is saved.

**参考来源**（Sources; prices and availability follow the official page.）

- [ElevenLabs](https://elevenlabs.io/docs)
- [HeyGen](https://docs.heygen.com/)
