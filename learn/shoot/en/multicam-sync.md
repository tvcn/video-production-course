---
id: shoot.multicam.multicam-sync.en
site: shoot
type: article
lang: en
route_role: core
translation_key: shoot.multicam.multicam-sync
translation_status: ai_edited
title: 'Multicam Sync: Timecode and a Camera Map'
summary: Draw the camera map, then sync timecode. The edit must know which camera
 stood where.
slug: multicam-sync
aliases:
- multicam-sync
canonical_site: shoot
canonical_path: /en/article/multicam-sync/
status: published
diagram: /images/diagrams/en/multicam-sync.svg
diagram_alt: 'Structure diagram for Multicam Sync: Timecode and a Camera Map.'
diagram_caption: 'Read this Multicam Sync: Timecode and a Camera Map diagram from start to finish: Draw a top-down map and label what size A, B, and C shoot; after that, Sync by timecode or clap and confirm all three angles align.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Shoot Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [shoot.camera.nd-filter, shoot.lighting.night-interior, post.color.color]
source_kind: sourced
sources:
- S67
- S28
- S23
- S53
content_type: practical-guide
---
<p>With timecode, jam sync; without it, use a shared clap or flash. Every camera must see the same event and align by audio waveform; do not guess from picture.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="multicam-sync-core">
 <img src="/images/diagrams/en/multicam-sync.svg" alt="Structure diagram for Multicam Sync: Timecode and a Camera Map.">
 <figcaption>Read this Multicam Sync: Timecode and a Camera Map diagram from start to finish: Draw a top-down map and label what size A, B, and C shoot; after that, Sync by timecode or clap and confirm all three angles align.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="shoot-multicam-sync-deep-check">
 <img src="/images/diagrams/en/shoot-multicam-sync-check-en.svg" width="1280" height="720" alt="Multicam Sync: Timecode and a Camera Map three-step field check diagram">
</figure>

## Start with the answer

<p><strong>Draw the camera map, then sync timecode. The edit must know which camera stood where.</strong></p>

## Unify the time base before multicam

<p>Match frame rate, shutter, white balance and audio sample rate. Color can be matched later; mixed frame rates cannot sync losslessly.</p>

## Scope and limits

<p>Sync is not one-time. Long records drift; realign every twenty to thirty minutes, and use a timecode generator for critical scenes.</p>
<ul><li>Do not put two cameras on the same size; multicam is not duplicate cam</li></ul>

## How to do it

<ol><li>Draw a top-down map and label what size A, B, and C shoot.</li><li>Sync by timecode or clap and confirm all three angles align.</li><li>Check that each camera contributes different information, not the same size.</li></ol>

## Worked example

<p>A hypothetical run for "Multicam Sync: Timecode and a Camera Map" (teaching sample, not a client case): Step 1, Draw a top-down map and label what size A, B, and C shoot. Step 2, Sync by timecode or clap and confirm all three angles align. Step 3, Check that each camera contributes different information, not the same size. Then check the result: The map shows what A, B, and C each cover with no duplicate size. If "Multicam Sync: Timecode and a Camera Map" fails, rework the matching step before delivery.</p>

## Reusable output

<a href="../../assets/templates/multicam-sync-record.en.md" download>Download the Multicam Sync: Timecode and a Camera Map work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | The map shows what A, B, and C each cover with no duplicate size. | Pass / fail, with date |
| Check 2 | All three angles align frame-accurately on the timeline. | Pass / fail, with date |
| Check 3 | Each angle offers different information, so cuts have a reason. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S67] [IETF: RFC 8216 (HLS)](https://datatracker.ietf.org/doc/html/rfc8216) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Unify the time base before multicam" section against HLS protocol spec, not live-operations advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261208095925/https://datatracker.ietf.org/doc/html/rfc8216)
- [S28] [No Film School: How to Start a Video Production Company](https://nofilmschool.com/how-start-video-production-company) — Accessed 2026-11-26. Used to check terminology and method against Netflix delivery help, not general platform rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-26. Used to check terminology and method against SMPTE standards portal, not specific camera specs; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)

<!-- SOURCES_END -->
