---
id: tools.tutorial.subtitle-srt.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.tutorial.subtitle-srt
translation_status: ai_edited
title: 'SRT Subtitles: Encoding, Timing, Punctuation'
summary: SRT needs UTF-8, timing, and punctuation; wrong encoding shows garbage on
 platform.
slug: subtitle-srt
aliases:
- subtitle-srt
canonical_site: tools
canonical_path: /en/article/subtitle-srt/
status: published
diagram: /images/diagrams/en/subtitle-srt.svg
diagram_alt: 'Structure diagram for SRT Subtitles: Encoding, Timing, Punctuation.'
diagram_caption: 'The diagram lays out SRT Subtitles: Encoding, Timing, Punctuation as a working sequence: first, Save as UTF-8; next, Time to the millisecond.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.tutorial.sync-multicam, tools.test.test-protocols, shoot.camera.composition]
verified: 2026-11-23
source_kind: sourced
sources:
- S68
- S29
- S29
content_type: practical-guide
formats: []
stages: ["generation", "finish"]
---
<p>SRT subtitles protect UTF-8 encoding, timing, and punctuation; wrong encoding shows garbage on platforms.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="subtitle-srt-core">
 <img src="/images/diagrams/en/subtitle-srt.svg" alt="Structure diagram for SRT Subtitles: Encoding, Timing, Punctuation.">
 <figcaption>The diagram lays out SRT Subtitles: Encoding, Timing, Punctuation as a working sequence: first, Save as UTF-8; next, Time to the millisecond.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-subtitle-srt-deep-check">
 <img src="/images/diagrams/en/tools-subtitle-srt-check-en.svg" width="1280" height="720" alt="SRT Subtitles: Encoding, Timing, Punctuation three-step field check diagram">
</figure>

## The practical answer
<p><strong>SRT needs UTF-8, timing, and punctuation; wrong encoding shows garbage on platform.</strong></p>

## Three causes

## On-set diagnosis

<ol><li>Confirm UTF-8 in a text editor, not the system default.</li><li>Watch the whole file in the target player and note the first drift.</li><li>Measure the longest line; split anything over sixteen characters.</li></ol>

## Fix

<p>SRT is the simplest subtitle format and the easiest place to fail on encoding, frame rate and line length. Make it readable before translating it.</p><ol><li>Use UTF-8 without BOM; do not save from Word.</li><li>Convert the timeline at the project frame rate and check first and last cues.</li><li>Keep 12–16 characters per line, two lines max; never break mid-word.</li><li>Use one punctuation system consistently, not a mix.</li></ol>

## Boundary

## Scope and limits

Do not save Chinese SRT as ANSI; platforms show question marks

## How to do it

<ol><li>Save as UTF-8.</li><li>Time to the millisecond.</li><li>No more than two lines per caption, sixteen characters per line.</li></ol>

## Worked example

When you try it once on the page's own subject: Save as UTF-8.

Check the figures: save as UTF-8, align captions to 1 frame, check timecodes on 3 lines, and review 30 seconds of footage within 5 minutes.

## Reusable output

<a href="../../assets/templates/subtitle-srt-record.en.md" download>Download the SRT Subtitles: Encoding, Timing, Punctuation work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | The file is UTF-8 and Chinese renders correctly. | Pass / fail, with date |
| Check 2 | Timing is to the millisecond with no overlaps. | Pass / fail, with date |
| Check 3 | Captions stay within two lines of sixteen characters with punctuation. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S68] [W3C: WebVTT](https://www.w3.org/TR/webvtt1/) — Accessed 2026-11-26. Used to check terminology and method against WebVTT caption format, not platform review rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215185547/https://www.w3.org/TR/webvtt1/)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check terminology and method against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->
