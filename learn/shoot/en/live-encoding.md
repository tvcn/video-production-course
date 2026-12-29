---
id: shoot.live.live-encoding.en
site: shoot
type: article
lang: en
route_role: core
translation_key: shoot.live.live-encoding
translation_status: ai_edited
title: 'Live Encoding: Bitrate, Uplink, Backup'
summary: Calculate uplink before bitrate, and always keep a local recording as backup.
slug: live-encoding
aliases:
- live-encoding
canonical_site: shoot
canonical_path: /en/article/live-encoding/
status: published
diagram: /images/diagrams/en/live-encoding.svg
diagram_alt: 'Structure diagram for Live Encoding: Bitrate, Uplink, Backup.'
diagram_caption: 'The diagram lays out Live Encoding: Bitrate, Uplink, Backup as a working sequence: first, Measure upload speed; 1.5 times the target bitrate is the safe margin; next, Set a primary stream, a hotspot backup, and a high-bitrate local recording.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Shoot Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [shoot.exposure.log-footage, shoot.lighting.mixed-light, post.color.color]
source_kind: sourced
sources:
- S67
- S28
- S23
- S28
content_type: practical-guide
formats: []
stages: ["generation"]
---
<p>Set bitrate at 70% of upload, keyframe every two seconds, audio 128–192 kbps. High resolution without bitrate turns motion into blocks; stable 720p beats stuttering 4K.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="live-encoding-core">
 <img src="/images/diagrams/en/live-encoding.svg" alt="Structure diagram for Live Encoding: Bitrate, Uplink, Backup.">
 <figcaption>The diagram lays out Live Encoding: Bitrate, Uplink, Backup as a working sequence: first, Measure upload speed; 1.5 times the target bitrate is the safe margin; next, Set a primary stream, a hotspot backup, and a high-bitrate local recording.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="shoot-live-encoding-deep-check">
 <img src="/images/diagrams/en/shoot-live-encoding-check-en.svg" width="1280" height="720" alt="Live Encoding: Bitrate, Uplink, Backup three-step field check diagram">
</figure>

## What to capture
<p><strong>Calculate uplink before bitrate, and always keep a local recording as backup.</strong></p>

## Live starts with staying up, then looking good

<p>Test ten minutes before: dropped frames, latency, audio sync, backup network. Do not discover upload limits after going live.</p>

## Scope and limits

<p>Live is not recorded. Post cannot fix it; state information once, prepare captions and graphics in advance.</p>
<ul><li>Do not run one path or treat the stream as one-shot; a dropout kills more than soft image quality</li></ul>

## How to do it

<ol><li>Measure upload speed; 1.5 times the target bitrate is the safe margin.</li><li>Set a primary stream, a hotspot backup, and a high-bitrate local recording.</li><li>Rehearse a disconnection and record the dropout time and recovery steps.</li></ol>

## Worked example

<p>Sample dry run for "Live Encoding: Bitrate, Uplink, Backup" (illustrative only): (1) Measure upload speed; 1.5 times the target bitrate is the safe margin. (2) Set a primary stream, a hotspot backup, and a high-bitrate local recording. (3) Rehearse a disconnection and record the dropout time and recovery steps. Check Uplink is at least 1.5 times the target bitrate and the margin is recorded. If the check fails for "Live Encoding: Bitrate, Uplink, Backup", redo the related step rather than hiding the gap.</p>

## Reusable output

<a href="../../assets/templates/live-encoding-record.en.md" download>Download the Live Encoding: Bitrate, Uplink, Backup work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Uplink is at least 1.5 times the target bitrate and the margin is recorded. | Pass / fail, with date |
| Check 2 | When the primary drops, the hotspot backup and local recording still run. | Pass / fail, with date |
| Check 3 | The rehearsal log shows the dropout time, cause, and recovery duration. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S67] [IETF: RFC 8216 (HLS)](https://datatracker.ietf.org/doc/html/rfc8216) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Live starts with staying up, then looking good" section against HLS protocol spec, not live-operations advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261208095925/https://datatracker.ietf.org/doc/html/rfc8216)
- [S28] [No Film School: How to Start a Video Production Company](https://nofilmschool.com/how-start-video-production-company) — Accessed 2026-11-26. Used to check terminology and method against Netflix delivery help, not general platform rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-26. Used to check terminology and method against SMPTE standards portal, not specific camera specs; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)

<!-- SOURCES_END -->
