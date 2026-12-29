---
id: tools.tutorial.dual-system-sync.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.tutorial.dual-system-sync
translation_status: ai_edited
title: 'Dual-System Sync: Clap and Timecode'
summary: Clap first, then timecode; when both match, post does not have to listen
 to every take.
slug: dual-system-sync
aliases:
- dual-system-sync
canonical_site: tools
canonical_path: /en/article/dual-system-sync/
status: published
diagram: /images/diagrams/en/dual-system-sync.svg
diagram_alt: 'Structure diagram for Dual-System Sync: Clap and Timecode.'
diagram_caption: 'This figure maps Dual-System Sync: Clap and Timecode in order — Clap three times while the recorder runs; then Sync by waveform, then by timecode.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.guide.export-fail-fix, tools.tutorial.export-h264, shoot.sound.dual-system-sound]
verified: 2026-11-23
source_kind: sourced
sources:
- S23
- S67
- S67
content_type: practical-guide
formats: []
stages: ["generation"]
---
<p>Dual-system sync claps first, then checks timecode; both must align before post stops listening shot by shot.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="dual-system-sync-core">
 <img src="/images/diagrams/en/dual-system-sync.svg" alt="Structure diagram for Dual-System Sync: Clap and Timecode.">
 <figcaption>This figure maps Dual-System Sync: Clap and Timecode in order — Clap three times while the recorder runs; then Sync by waveform, then by timecode.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-dual-system-sync-deep-check">
 <img src="/images/diagrams/en/tools-dual-system-sync-check-en.svg" width="1280" height="720" alt="Dual-System Sync: Clap and Timecode three-step field check diagram">
</figure>

## Before you fill it in
<p><strong>Clap first, then timecode; when both match, post does not have to listen to every take.</strong></p>

## Three causes

## On-set diagnosis

<ol><li>Align the clap in the NLE and check whether the waveform peak meets the picture.</li><li>Check frame rate and sample rate before aligning; unify first.</li><li>Inspect the last section for drift; drift means timecode or clock trouble.</li></ol>

## Fix

<p>Dual-system sync does not rely on ears; it relies on a shared marker. A clap is the cheapest timecode; a timecode box is the steadier version.</p><ol><li>Clap for three seconds before every take and keep it in picture and sound.</li><li>When using timecode, jam before the shoot and check again at wrap.</li><li>Use 48kHz/24-bit and record a camera reference track.</li><li>After syncing, check the whole take, especially the last section.</li></ol>

## One line for the set

<p>No clap means no evidence; no timecode means no certainty.</p>

## Boundary

## Scope and limits

Do not clap only once; if it misses, there is no second reference

## How to do it

<ol><li>Clap three times while the recorder runs.</li><li>Sync by waveform, then by timecode.</li><li>Pass only under one frame of drift.</li></ol>

## Worked example

Do a single test run on this page's example subject: Clap three times while the recorder runs.

Check the figures: clap 3 times with the recorder also running, align within a 30-second window, and accept sync only when all 3 claps land within 1 frame in 30 seconds.

## Reusable output

<a href="../../assets/templates/dual-system-sync-record.en.md" download>Download the Dual-System Sync: Clap and Timecode work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Three claps are recorded by both camera and recorder. | Pass / fail, with date |
| Check 2 | Waveform and timecode alignment are both performed. | Pass / fail, with date |
| Check 3 | The two tracks drift under one frame. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-26. Used to check terminology and method against SMPTE standards portal, not specific camera specs; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
- [S67] [IETF: RFC 8216 (HLS)](https://datatracker.ietf.org/doc/html/rfc8216) — Accessed 2026-11-26. Used to check terminology and method against HLS protocol spec, not live-operations advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261208095925/https://datatracker.ietf.org/doc/html/rfc8216)

<!-- SOURCES_END -->
