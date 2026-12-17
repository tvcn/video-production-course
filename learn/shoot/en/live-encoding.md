---
id: shoot.live.live-encoding.en
site: shoot
type: article
lang: en
route_role: core
translation_key: shoot.live.live-encoding
translation_status: reviewed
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
diagram_caption: Watch "Measure upload speed; 1.5 times the target bitrate" and "Set
  a primary stream, a hotspot backup, and"; judge whether highlights, skin and sound
  survive together.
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
---
<!-- DEEP_DIVE_START -->
<p>Set bitrate at 70% of upload, keyframe every two seconds, audio 128–192 kbps. High resolution without bitrate turns motion into blocks; stable 720p beats stuttering 4K.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="live-encoding-core">
  <img src="/images/diagrams/en/live-encoding.svg" alt="Structure diagram for Live Encoding: Bitrate, Uplink, Backup.">
  <figcaption>Watch "Measure upload speed; 1.5 times the target bitrate" and "Set a primary stream, a hotspot backup, and"; judge whether highlights, skin and sound survive together.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="shoot-live-encoding-deep-check">
  <img src="/images/diagrams/en/shoot-live-encoding-check-en.svg" width="1280" height="720" alt="Live Encoding: Bitrate, Uplink, Backup three-step field check diagram">
  <figcaption>Compare these three checks before starting: Measure upload speed; Set a primary stream. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Test ten minutes before: dropped frames, latency, audio sync, backup network

Conclusion:Calculate uplink before bitrate, and always keep a local recording as backup.

<p><strong>Live starts with staying up, then looking good</strong></p>
<p>Test ten minutes before: dropped frames, latency, audio sync, backup network. Do not discover upload limits after going live.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Measure upload speed first: you need 1 | Live is not recorded. Post cannot fix it; state information once, prepare captions and graphics in advance |
| Field conditions | Field practice: Measure upload speed; 1.5 times the target bitrate is the safe margin | Do not run one path or treat the stream as one-shot; a dropout kills more than soft image quality |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>Live is not recorded. Post cannot fix it; state information once, prepare captions and graphics in advance.</p>

## Do this

<p>Measure upload speed first: you need 1.5 times the target bitrate for headroom. Set a primary stream and a hotspot backup, and record a local high-bitrate copy.</p>

<p>Live encoding starts with uplink bandwidth, then bitrate. Always keep a local recording as backup.</p><ol><li>Measure upload speed; 1.5 times the target bitrate is the safe margin.</li><li>Set a primary stream, a hotspot backup, and a high-bitrate local recording.</li><li>Rehearse a disconnection and record the dropout time and recovery steps.</li></ol>

## Worked example

Conditions: Calculate uplink before bitrate

| Step | Operation | Observable result |
|---|---|---|
| 1 | Measure upload speed; 1.5 times the target bitrate is the safe margin | Uplink is at least 1.5 times the target bitrate and the margin is recorded |
| 2 | Set a primary stream, a hotspot backup, and a high-bitrate local recording | When the primary drops, the hotspot backup and local recording still run |
| 3 | Rehearse a disconnection and record the dropout time and recovery steps | The rehearsal log shows the dropout time, cause, and recovery duration |

Recompute: measure uplink at 1.5 times the target bitrate, keep 1 backup and 1 local file, check the bitrate every 10 minutes, and rehearse 1 network switch.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Live is not recorded. | Measure upload speed; 1.5 times the target bitrate is the safe margin | Set a primary stream, a hotspot backup, and a high-bitrate local recording | Uplink is at least 1.5 times the target bitrate and the margin is recorded |
| Do not run one path or treat the stream as one-shot | Rehearse a disconnection and record the dropout time and recovery steps | Check 1 is only staged ("Uplink is at least 1.5 times the target bitrate and the margin is recorded | When the primary drops, the hotspot backup and local recording still run |
| Calculate uplink before bitrate | Test ten minutes before: dropped frames, latency, audio sync, backup network | Do not run one path or treat the stream as one-shot | The rehearsal log shows the dropout time, cause, and recovery duration |

## Failure and fix

<p>Do not run one path or treat the stream as one-shot; a dropout kills more than soft image quality.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("Uplink is at least 1.5 times the target bitrate and the margin is recorded"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("When the primary drops, the hotspot backup and local recording still run"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not run one path or treat the stream as one-shot; a dropout kills more than soft image quality.</li></ul>

## Reusable output

<a href="../../assets/templates/live-encoding-record.en.md" download>Download the Live Encoding: Bitrate, Uplink, Backup work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Live is not recorded.", with "Measure upload speed; 1.5 times the target bitrate is the safe margin" as the first action and "Uplink is at least 1.5 times the target bitrate and the margin is recorded" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Measure upload speed; 1.5 times the target bitrate is the safe margin.". If any of the three items does not match, return to step one and write down why.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Uplink is at least 1.5 times the target bitrate and the margin is recorded.</li><li><strong>2.</strong> When the primary drops, the hotspot backup and local recording still run.</li><li><strong>3.</strong> The rehearsal log shows the dropout time, cause, and recovery duration.</li></ul>

<ul><li>Uplink is at least 1.5 times the target bitrate and the margin is recorded.</li><li>When the primary drops, the hotspot backup and local recording still run.</li><li>The rehearsal log shows the dropout time, cause, and recovery duration.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Shoot three 10-second takes by the same window, changing only "Measure upload speed; 1.5 times the target bitrate". Compare highlights, skin and background; keep the one that is editable.</p>





<figure class="article-photo" data-media-id="photo-shoot-tv-crane" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-tv-crane-400.webp 640w, /assets/media/derived/photo-shoot-tv-crane-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-tv-crane-800.webp" alt="Licensed stock context photo related to Live Encoding: Bitrate, Uplink, Backup (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Live Encoding: Bitrate, Uplink, Backup. <span class="media-credit">Photo: Runner1616 · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-dolly-1954-path" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-dolly-1954-path-400.webp 640w, /assets/media/derived/photo-shoot-dolly-1954-path-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-dolly-1954-path-800.webp" alt="Licensed stock context photo related to Live Encoding: Bitrate, Uplink, Backup (not a test of this page)" width="1280" height="864" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Live Encoding: Bitrate, Uplink, Backup. <span class="media-credit">Photo: Hurricane Noah · Public Domain · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Video Tape: Television Could Replay](https://context.tvcn.org/en/article/video-tape/) upstream, [Backup Recovery: Rehearse One Restore](https://post.tvcn.org/en/article/backup-recovery/) downstream and [Multicam and Live: Lock Timecode, Return, and Recording First](https://shoot.tvcn.org/en/article/multicam-live/) sideways.

## References and further reading

- [S67] [IETF: RFC 8216 (HLS)](https://datatracker.ietf.org/doc/html/rfc8216) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Live starts with staying up, then looking good" section against HLS protocol spec, not live-operations advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261208095925/https://datatracker.ietf.org/doc/html/rfc8216)
- [S28] [Netflix: Partner Help](https://partnerhelp.netflixstudios.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Limits" section against Netflix delivery help, not general platform rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · No public snapshot (checked 2026-12-16)
- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "On set" section against SMPTE standards portal, not specific camera specs; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
<!-- SOURCES_END -->

