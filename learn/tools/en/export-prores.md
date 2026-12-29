---
id: tools.tutorial.export-prores.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.tutorial.export-prores
translation_status: ai_edited
title: 'ProRes Export: Archive and Delivery'
summary: ProRes is for archive and regrading, not direct upload everywhere; big files,
 but editable.
slug: export-prores
aliases:
- export-prores
canonical_site: tools
canonical_path: /en/article/export-prores/
status: published
diagram: /images/diagrams/en/export-prores.svg
diagram_alt: 'Structure diagram for ProRes Export: Archive and Delivery.'
diagram_caption: 'Follow the arrows for ProRes Export: Archive and Delivery: begin with Archive in ProRes 422 HQ; move on to Deliver in 422.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.tutorial.exposure-check, tools.capability.field-monitor, shoot.camera.composition]
verified: 2026-11-23
source_kind: sourced
sources:
- S65
- S29
- S35
content_type: practical-guide
formats: []
stages: ["generation", "finish"]
---
<p>ProRes is for archive and regrading, not direct upload to every platform; files are large but re-editable.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="export-prores-core">
 <img src="/images/diagrams/en/export-prores.svg" alt="Structure diagram for ProRes Export: Archive and Delivery.">
 <figcaption>Follow the arrows for ProRes Export: Archive and Delivery: begin with Archive in ProRes 422 HQ; move on to Deliver in 422.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-export-prores-deep-check">
 <img src="/images/diagrams/en/tools-export-prores-check-en.svg" width="1280" height="720" alt="ProRes Export: Archive and Delivery three-step field check diagram">
</figure>

## Before you fill it in
<p><strong>ProRes is for archive and regrading, not direct upload everywhere; big files, but editable.</strong></p>

## Three causes

## On-set diagnosis

<ol><li>Decide whether the file is an archive, a grading intermediate or a web deliverable.</li><li>Use MediaInfo to check profile, colour tags and audio channels.</li><li>Import into the target NLE and confirm no transcode and no colour shift.</li></ol>

## Fix

<p>ProRes is an intermediate/archive format, not a web delivery format. Decide its place in the pipeline before choosing a profile.</p><ol><li>Archive/grading: ProRes 422 HQ; alpha or maximum: 4444.</li><li>Proxy/offline: ProRes Proxy or 422 LT; never use them as the final master.</li><li>Keep source frame rate, colour space and audio channels; do not change them here.</li><li>Checksum the export to confirm the file is complete.</li></ol>

## Boundary

## Scope and limits

Do not treat ProRes as a platform delivery format; it gets compressed back to H.264 anyway

## How to do it

<ol><li>Archive in ProRes 422 HQ.</li><li>Deliver in 422.</li><li>Do not upload ProRes to platforms; the file is too large.</li></ol>

## Worked example

Use the page's object for one clean pass first: Archive in ProRes 422 HQ.

Check the figures: archive in ProRes 422 HQ, deliver 422, export a separate H.264 for the platform, reserve 2 times the space, and verify 60 seconds of footage over 10 minutes.

## Reusable output

<a href="../../assets/templates/export-prores-record.en.md" download>Download the ProRes Export: Archive and Delivery work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Archive is ProRes 422 HQ and regradable. | Pass / fail, with date |
| Check 2 | Client delivery is 422 within the contracted size. | Pass / fail, with date |
| Check 3 | A separate H.264 upload exists; ProRes is not uploaded. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S65] [ITU-T H.264](https://www.itu.int/rec/T-REC-H.264/en) — Accessed 2026-11-26. Used to check terminology and method against H.264 codec standard, not platform upload rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261119000642/https://www.itu.int/rec/T-REC-H.264/en)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check terminology and method against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->
