---
id: tools.template.tool-ai-subtitle-qc.en
site: tools
type: template
lang: en
route_role: core
translation_key: tools.template.tool-ai-subtitle-qc
translation_status: ai_edited
title: "AI subtitle QC five-step checklist template: read it before viewers do"
summary: "Five checks — read-through, timing, line length and CPS, names and numbers, label and delivery — with measurable thresholds (1 to 6 seconds, 16 full-width chars, CPS 9) and an error table."
slug: tool-ai-subtitle-qc
aliases: [tool-ai-subtitle-qc]
canonical_site: tools
canonical_path: /en/article/tool-ai-subtitle-qc/
status: published
diagram: /images/diagrams/en/tool-ai-subtitle-qc.svg
diagram_alt: Five-step AI subtitle QC workflow: read-through, timing, line length and CPS, names and numbers, label and delivery.
diagram_caption: Tick every step; log "sounds better" and "changed wrongly" separately so edits can be rolled back.
difficulty: beginner
stage: field-note
format: template
authors: [TVCN Editorial Desk]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [Studio, FFmpeg]
depth: deep
deep_minutes: 8
related: [main.path.path-local-ai-film, formats.case.case-ai-subtitle-voice-doc, tools.template.tool-ai-voice-license]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["keyframes", "generation", "finish"]
---
<!-- DEEP_DIVE_START -->
<p>Task: check AI-generated or AI-translated subtitles before delivery. Take a five-step checklist, measurable thresholds for each step, a common-error table and a delivery list.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="tool-ai-subtitle-qc-core-en">
 <img src="/images/diagrams/en/tool-ai-subtitle-qc.svg" width="1280" height="720" alt="Five-step AI subtitle QC workflow: read-through, timing, line length and CPS, names and numbers, label and delivery.">
 <figcaption>Tick every step; log "sounds better" and "changed wrongly" separately so edits can be rolled back.</figcaption>
</figure>
<!-- DIAGRAM_END -->

**Conclusion:** The three most common AI subtitle errors are **timing drift, overlong lines and wrong names or numbers**. Run five steps before delivery: muted read-through, timing check, measure line length and CPS, verify names and numbers against source, add labels, then deliver. Everything has a threshold; nothing is "looks about right".

## Template: five steps and thresholds

| Step | What to check | Threshold | How |
| --- | --- | --- | --- |
| 1 Read-through | Watch muted; mark unclear or too-fast lines | No unclear sentence left | Mute and watch once, note timecodes |
| 2 Timing | Duration, overlaps, lip offset | 1 to 6 seconds per cue; no overlap; within 3 frames | Subtitle validator plus 5 cues against picture |
| 3 Length and CPS | Characters per line, characters per second | 16 full-width or 42 half-width chars; Chinese CPS 9 or less | Editor statistics or a script |
| 4 Names and numbers | People, places, organisations, years, amounts | Match source item by item | Check against interview brief and transcript |
| 5 Label and delivery | AI-generated/translated note, file formats | Note in credits or description; SRT plus QA sheet | Tick the delivery list |

## Worked example: an error table

| Error type | Example | Fix | Step |
| --- | --- | --- | --- |
| Timing drift | Subtitles 1s ahead of lips | Shift all cues by +1s, recheck 5 cues | Step 2 |
| Overlong line | One line of 24 full-width characters | Split by meaning into two cues of 16 or fewer | Step 3 |
| High CPS | 14 characters in 1 second | Split or extend the cue beyond 2 seconds | Step 3 |
| Wrong name | Shop name written as a common phrase | Check sign in picture and interview brief | Step 4 |
| Wrong number | "3,000" written as "300" | Check picture and source; restore digits and unit | Step 4 |

## Checklist

1. **Muted read-through.** Watch the whole film muted and note timecodes of anything unclear or unreadable in time.
2. **Validate timing.** Use the subtitle validator for overlaps and short cues, then check 5 cues against lip movement.
3. **Measure length and CPS.** Use statistics or a script for longest line and highest CPS; fix every outlier.
4. **Check names and numbers.** Against interview brief, on-screen titles and transcript; log the number of edits in the QA sheet.
5. **Label and deliver.** State AI generation or translation in credits or description; deliver SRT, ASS and the QA sheet.

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Platform review flags readability | CPS too high or line too long | Split per thresholds; give fast speech cues longer duration |
| Viewers say subtitles cover the picture | Subtitle placed over key information | Move or resize; avoid faces and products |
| Subtitles become harder to follow after edits | Line split broke meaning | Split by semantic unit, not by character count |
| Bilingual cues drift apart | Chinese and English split differently | One cue per sentence, compress English to fit the line |

- [ ] Muted read-through completed; unclear lines fixed.
- [ ] No overlaps; no cue under 1 second or over 6 seconds.
- [ ] Longest line and highest CPS within thresholds.
- [ ] Names and numbers checked against source; edit count logged.
- [ ] AI generation/translation note present; SRT, ASS and QA sheet delivered together.

- Thresholds here are a common starting point; where a platform or client has stricter rules, theirs apply.
- Subtitle labels follow platform rules and the Measures for Labelling AI-Generated Synthetic Content.

Do not edit subtitles sentence by sentence by feel. Run four passes — timing, line breaks, content, display — to cut rework:

| Pass | Check | Common failure | Pass condition |
| --- | --- | --- | --- |
| 1 Timing | In and out points against breath and cuts | A cue chases the previous one or vanishes early | Each cue stays at least 1 second; split long lines without losing reading time |
| 2 Line breaks | Break by meaning; never split a name from its action | One line crammed full, or a single orphan character below | Up to 16 Chinese characters per line, ideally within 2 lines |
| 3 Content | Names, numbers, units and negations | Homophone mistakes, misheard figures, dropped “not” | Compare sentence by sentence with the locked script; check every name once |
| 4 Display | Safe area, size, stroke, bilingual overlap | Bottom line hidden by app UI on vertical video | In phone preview leave clear space at top and bottom |

**A real failure:** auto transcription hears a time or a brand name wrong; burning that into the picture is expensive to undo. Export an editable SRT first, proof it manually, then burn in; keep a separate unburned master for platform captions or later languages. **Acceptance:** watch once muted and confirm you can follow it, then listen again and check sync; pass both before delivery.

<!-- SOURCES_START -->
## References and further reading

- [S-EXT1] [W3C: WebVTT specification](https://www.w3.org/TR/webvtt1/) — checked 2026-12-27. Supports the subtitle timing, cue and track structure checks statements in "AI subtitle QC five-step checklist template: read it before viewers do"; follow the current official page for exact terms and values.
- [2. FFmpeg official documentation (subtitle muxing and checks)](https://ffmpeg.org/documentation.html) — official public page

<!-- SOURCES_END -->
