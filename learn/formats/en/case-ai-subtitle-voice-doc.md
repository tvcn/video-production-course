---
id: formats.case.case-ai-subtitle-voice-doc.en
site: formats
type: case
lang: en
route_role: core
translation_key: formats.case.case-ai-subtitle-voice-doc
translation_status: ai_edited
title: "Teaching debrief: AI subtitles and a local narrated track for an 8-minute documentary"
summary: "Local transcription plus 37 human edits, subtitle QC at 16 characters per line and CPS 9, then a licensed local TTS accessible track labelled synthetic; five steps, fixes and delivery list."
slug: case-ai-subtitle-voice-doc
aliases: [case-ai-subtitle-voice-doc]
canonical_site: formats
canonical_path: /en/article/case-ai-subtitle-voice-doc/
status: published
diagram: /images/diagrams/en/case-ai-subtitle-voice-doc.svg
diagram_alt: Five-step workflow for the 8-minute documentary: local transcription, human check, subtitle QC, local narration, delivery archive.
diagram_caption: Each step has one deliverable and an acceptance check; synthetic voice is labelled and transcription is checked line by line.
difficulty: beginner
stage: field-note
format: case-study
authors: [TVCN Editorial Desk]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [Whisper, FFmpeg, CAC]
depth: deep
deep_minutes: 9
related: [main.path.path-local-ai-film, tools.template.tool-ai-subtitle-qc, tools.template.tool-ai-voice-license]
source_kind: sourced
content_type: case-study
formats: []
stages: []
---
<!-- DEEP_DIVE_START -->
<p>Task: subtitle an 8-minute interview documentary and add an accessible narrated version, all locally. After this you can run the five steps — transcribe, check, subtitle QC, narrate and deliver — and know where humans must decide and where labels are required.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="case-ai-subtitle-voice-doc-core-en">
 <img src="/images/diagrams/en/case-ai-subtitle-voice-doc.svg" width="1280" height="720" alt="Five-step workflow for the 8-minute documentary: local transcription, human check, subtitle QC, local narration, delivery archive.">
 <figcaption>Each step has one deliverable and an acceptance check; synthetic voice is labelled and transcription is checked line by line.</figcaption>
</figure>
<!-- DIAGRAM_END -->

**Conclusion:** Subtitles for an 8-minute documentary can start from local transcription and pass through line-by-line human checking, but **proper names, dialect and numbers cannot be left to a model**. Avoid delivering raw machine output; the accessible narration uses a licensed local TTS, must be labelled as synthetic voice and keeps a consent record. The whole job runs locally with 0 API cost in about 6 hours. Teaching example.

## Five steps and hours

| Step | What to do | Time | Acceptance |
| --- | --- | --- | --- |
| 1 Local transcription | Run a local Whisper model on 8 minutes of dialogue for a timecoded draft | 20 min | Timecodes within 0.5s of picture |
| 2 Human check | Compare line by line with picture and transcript; fix names, dialect, numbers (37 edits here) | 2.5 h | Every edit logged |
| 3 Subtitle QC | Line length 16 full-width chars or fewer, CPS 9 or less, 1 to 6 seconds per cue | 1 h | QA sheet ticked item by item |
| 4 Local narration | Licensed TTS generates the track at medium speed with sentence pauses | 1 h | Roughly aligned with subtitle timing |
| 5 Delivery archive | Hand over SRT, ASS, QA sheet, consent and label records | 0.5 h | All items present |

## How to do it in five steps

1. **Export dialogue.** Export 16kHz mono WAV from the editor in 5-minute chunks for easy checking.
2. **Transcribe locally.** Run Whisper or a comparable local model to produce SRT with word timestamps.
3. **Check line by line.** Watch with headphones: pass one fixes names and numbers, pass two fixes line breaks and colloquial words, pass three checks typos only.
4. **Subtitle QC.** Run the five-step sheet: read-through, timing, line length and CPS, names and numbers, label and delivery.
5. **Narrate and label.** Generate the track with a TTS whose licence is signed; add "narration track is synthetic voice" to credits or description.

| Edit type | Count | Example (teaching setting) | Who decides |
| --- | --- | --- | --- |
| Proper names | 12 | Person and shop names misheard | Interview brief and subtitle transcript |
| Numbers | 6 | "Four thousand" confused with similar-sounding phrase | Finance facts and picture |
| Dialect words | 9 | Dialect particles written as homophones | Confirm with the speaker |
| Breaks and colloquial | 10 | Split long line into two cues, drop repeats | Checker follows picture rhythm |

## Failures to avoid and fixes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Subtitles run ahead of lips | Global timestamp offset in transcription | Shift all cues by 0.5 to 1s in the editor |
| One cue too long for frame | No line split | Split by meaning into two cues, 16 full-width chars max per line |
| Proper name changed wrongly | Model auto-corrects to a common word | Follow brief, script and speaker confirmation |
| Narration track complaint | Synthetic voice unlabelled or voice licence missing | Add an explicit label and check licence scope |
| Bilingual subtitles mismatch | Chinese and English split differently | Split by Chinese meaning and wrap English to match |

## Checklist

- [ ] Subtitle timecodes within 0.5s, no overlaps.
- [ ] Each line 16 full-width chars or fewer; Chinese CPS 9 or less.
- [ ] Names, numbers and dialect words checked with edit log kept.
- [ ] TTS voice has a licence covering this project and platform.
- [ ] Credits or description state synthetic voice.
- [ ] SRT, ASS, QA sheet and consent records archived together.

## Limits

- Teaching example: 8 minutes and 37 edits are demo settings, not data from a real documentary.
- Voice consent and synthetic-voice labelling follow the Measures for Labelling AI-Generated Synthetic Content and platform rules; voice template at /en/article/tool-ai-voice-license/.
- Local transcription models and tools follow official repositories and licences.

When a documentary or talking-head film uses AI subtitles or synthetic voice, check three things separately before delivery instead of hiding them under “post is done”:

| Step | Confirm | File to keep | Common failure |
| --- | --- | --- | --- |
| Interviewee consent | Whether editing, subtitling, translation and synthetic reading of their words are allowed | Signed release or recorded consent | Verbal consent only; a later takedown request has no record |
| Synthetic voice | Which passage is synthetic, which model, where disclosure appears | Audio track list, model and version log, screenshot of disclosure | A vague “AI assisted” line that never says which passage |
| Bilingual subtitles | Whether Chinese and English carry the same meaning; names match | Two SRT files, glossary, proofing log | A “not” missing in English or units and figures mismatched |

**A failure case:** feeding an interviewee's words through synthetic voice to “polish” them and subtitling the result as if they spoke it misleads viewers. Keep the original voice or label clearly that a synthetic voice reads the interviewee's text. **Archive:** keep the master, unburned subtitles, audio-source sheet, consent and disclosure record in one delivery pack; reuse the same glossary for foreign-language versions so they do not contradict each other.

<!-- SOURCES_START -->
## References and further reading

- [1. OpenAI Whisper official repository (models and licence)](https://github.com/openai/whisper) — official public page
- [2. FFmpeg official documentation (audio export and subtitle muxing)](https://ffmpeg.org/documentation.html) — official public page
- [3. Cyberspace Administration of China et al., Measures for Labelling AI-Generated Synthetic Content](https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm) — official public page

<!-- SOURCES_END -->
