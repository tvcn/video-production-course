---
id: tools.tutorial.sync-multicam.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.tutorial.sync-multicam
translation_status: ai_edited
title: 'Multicam Sync: Timecode and Clap'
summary: Sync timecode first, clap as backup; with both, the edit can cut confidently.
slug: sync-multicam
aliases:
- sync-multicam
canonical_site: tools
canonical_path: /en/article/sync-multicam/
status: published
diagram: /images/diagrams/en/sync-multicam.svg
diagram_alt: 'Structure diagram for Multicam Sync: Timecode and Clap.'
diagram_caption: 'This figure maps Multicam Sync: Timecode and Clap in order — Sync timecode, then clap once more; then Build a multicam clip in the edit.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.test.test-protocols, tools.capability.timecode, shoot.camera.composition]
source_kind: sourced
sources:
- S23
- S67
- S67
content_type: practical-guide
formats: []
stages: ["generation"]
---
<p>Without timecode, use a clap, a line or a flash seen by every camera. Align by audio waveform in the edit; do not drag by "looks close."</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="sync-multicam-core">
 <img src="/images/diagrams/en/sync-multicam.svg" alt="Structure diagram for Multicam Sync: Timecode and Clap.">
 <figcaption>This figure maps Multicam Sync: Timecode and Clap in order — Sync timecode, then clap once more; then Build a multicam clip in the edit.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-sync-multicam-deep-check">
 <img src="/images/diagrams/en/tools-sync-multicam-check-en.svg" width="1280" height="720" alt="Multicam Sync: Timecode and Clap three-step field check diagram">
</figure>

## What to check first
<p><strong>Sync timecode first, clap as backup; with both, the edit can cut confidently.</strong></p>

## Give multicam one shared event

<p>Match frame rate, shutter and audio sample rate before rolling. Mixed frame rates force speed changes that break sound sync.</p>

## Multi-camera sync: timecode first, clap as backup

<p>The fear is "looks aligned but is two frames off." Jam timecode if available; if not, clap on every camera. Align waveforms first, then trim frames.</p>
<ol><li>Set one frame rate and timecode before rolling. Do not mix frame rates on one timeline.</li><li>Clap three times, one second apart, on every camera. Align on the first clap in post.</li><li>After sync, pick a random action and check each camera. One frame is acceptable; two or more means drift.</li></ol>
<p>Acceptance: all cameras film a stopwatch, pause on the same frame; readings should match. If not, return to timecode or frame rate.</p>

## Scope and limits

<p>Syncing once is not syncing forever. Long takes drift; re-sync every twenty to thirty minutes or use timecode.</p>
<ul><li>Do not rely on timecode alone; one camera off-code throws the whole multicam group</li></ul>

## How to do it

<ol><li>Sync timecode, then clap once more.</li><li>Build a multicam clip in the edit.</li><li>Switch by the camera map, not memory.</li></ol>

## Worked example

<p>Dry-run example for "Multicam Sync: Timecode and Clap" (not a measurement): begin with Sync timecode, then clap once more; then Build a multicam clip in the edit; then Switch by the camera map, not memory. Verify one pass signal: All cameras share timecode with a clap backup. For "Multicam Sync: Timecode and Clap", a failed check sends you back to the source step, not to a post-production patch.</p>

## Reusable output

<a href="../../assets/templates/sync-multicam-record.en.md" download>Download the Multicam Sync: Timecode and Clap work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | All cameras share timecode with a clap backup. | Pass / fail, with date |
| Check 2 | A multicam clip exists with the correct camera count. | Pass / fail, with date |
| Check 3 | Switching follows the camera map and every shot's source is nameable. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Multi-camera sync: timecode first, clap as backup" section against SMPTE standards portal, not specific camera specs; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
- [S67] [IETF: RFC 8216 (HLS)](https://datatracker.ietf.org/doc/html/rfc8216) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Give multicam one shared event" section against HLS protocol spec, not live-operations advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261208095925/https://datatracker.ietf.org/doc/html/rfc8216)

<!-- SOURCES_END -->
