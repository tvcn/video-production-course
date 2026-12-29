---
id: tools.tutorial.export-h264.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.tutorial.export-h264
translation_status: ai_edited
title: 'H.264 Export: Bitrate and Compatibility'
summary: Set platform and bitrate before two-pass encoding; low bitrate destroys motion
 first.
slug: export-h264
aliases:
- export-h264
canonical_site: tools
canonical_path: /en/article/export-h264/
status: published
diagram: /images/diagrams/en/export-h264.svg
diagram_alt: 'Structure diagram for H.264 Export: Bitrate and Compatibility.'
diagram_caption: 'One-page diagram: H.264 Export: Bitrate and Compatibility — 1080p at 10 to 16 Mbps, 4K at 35 to 45 Mbps; after that, Use two-pass encoding.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.tutorial.export-prores, tools.tutorial.exposure-check, shoot.camera.composition]
verified: 2026-11-23
source_kind: sourced
sources:
- S65
- S29
- S29
content_type: practical-guide
formats: []
stages: ["generation", "finish"]
---
<p>H.264 export fixes platform and bitrate first, then two-pass encoding; low bitrate destroys motion first.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="export-h264-core">
 <img src="/images/diagrams/en/export-h264.svg" alt="Structure diagram for H.264 Export: Bitrate and Compatibility.">
 <figcaption>One-page diagram: H.264 Export: Bitrate and Compatibility — 1080p at 10 to 16 Mbps, 4K at 35 to 45 Mbps; after that, Use two-pass encoding.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## The practical answer
<p><strong>Set platform and bitrate before two-pass encoding; low bitrate destroys motion first.</strong></p>

## Three causes

## On-set diagnosis

<ol><li>Use MediaInfo to read codec, profile, level, bitrate, colour tags and audio parameters.</li><li>Upload a thirty-second test to the target platform and check clarity and colour.</li><li>Compare the same frame in source and export for unintended crop or stretch.</li></ol>

## Fix

<p>H.264 is not about the smallest file; it is about correct playback on the target platform. Set the delivery spec first, then choose bitrate and profile.</p><ol><li>For web delivery use H.264 High Profile, 4:2:0 8-bit, AAC 48kHz.</li><li>Use 12–20Mbps for 1080p and 35–60Mbps for 4K; go higher for heavy motion.</li><li>Use two-pass or VBV limits so peaks do not blow the budget.</li><li>After export, check first frame, last frame, audio sync and platform playback.</li></ol>

## Scope and limits

<ul><li>Do not upload 4K at 5 Mbps; any motion turns into blocks</li></ul>

## How to do it

<ol><li>1080p at 10 to 16 Mbps, 4K at 35 to 45 Mbps.</li><li>Use two-pass encoding.</li><li>Audio AAC at 192 kbps.</li></ol>

## Worked example

Before scaling, run the page's own subject once: 1080p at 10 to 16 Mbps, 4K at 35 to 45 Mbps

Check the figures: encode 1080p at 10 to 16 Mbps, export a sample of 20 seconds and a check of 30 seconds; bulk-export only when a clip of 60 seconds stays in range and plays without artifacts.

## Reusable output

<a href="../../assets/templates/export-h264-record.en.md" download>Download the H.264 Export: Bitrate and Compatibility work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Resolution and bitrate sit in the recommended range. | Pass / fail, with date |
| Check 2 | Encoding is two-pass, not single-pass rushed. | Pass / fail, with date |
| Check 3 | Audio is AAC 192 kbps and stays in sync. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S65] [ITU-T H.264](https://www.itu.int/rec/T-REC-H.264/en) — Accessed 2026-11-26. Used to check terminology and method against H.264 codec standard, not platform upload rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261119000642/https://www.itu.int/rec/T-REC-H.264/en)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check terminology and method against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->
