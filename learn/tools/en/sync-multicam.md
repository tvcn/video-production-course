---
id: tools.tutorial.sync-multicam.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.tutorial.sync-multicam
translation_status: reviewed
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
diagram_caption: Watch "Sync timecode, then clap once more." and "Build a multicam
  clip in the edit."; judge whether the spec maps to one concrete shooting problem.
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
---
<!-- DEEP_DIVE_START -->
<p>Without timecode, use a clap, a line or a flash seen by every camera. Align by audio waveform in the edit; do not drag by "looks close."</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="sync-multicam-core">
  <img src="/images/diagrams/en/sync-multicam.svg" alt="Structure diagram for Multicam Sync: Timecode and Clap.">
  <figcaption>Watch "Sync timecode, then clap once more." and "Build a multicam clip in the edit."; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-sync-multicam-deep-check">
  <img src="/images/diagrams/en/tools-sync-multicam-check-en.svg" width="1280" height="720" alt="Multicam Sync: Timecode and Clap three-step field check diagram">
  <figcaption>Compare these three checks before starting: Sync timecode; Build a multicam clip in the edit. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Match frame rate, shutter and audio sample rate before rolling. Mixed frame rates force speed changes that break sound sync

Conclusion:Sync timecode first, clap as backup; with both, the edit can cut confidently.

<p><strong>Give multicam one shared event</strong></p>
<p>Match frame rate, shutter and audio sample rate before rolling. Mixed frame rates force speed changes that break sound sync.</p>

<p><strong>Multi-camera sync: timecode first, clap as backup</strong></p>
<p>The fear is "looks aligned but is two frames off." Jam timecode if available; if not, clap on every camera. Align waveforms first, then trim frames.</p>
<ol><li>Set one frame rate and timecode before rolling. Do not mix frame rates on one timeline.</li><li>Clap three times, one second apart, on every camera. Align on the first clap in post.</li><li>After sync, pick a random action and check each camera. One frame is acceptable; two or more means drift.</li></ol>
<p>Acceptance: all cameras film a stopwatch, pause on the same frame; readings should match. If not, return to timecode or frame rate.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Sync timecode and clap once more | Syncing once is not syncing forever. Long takes drift; re-sync every twenty to thirty minutes or use timecode |
| Field conditions | Field practice: Set one frame rate and timecode before rolling | Do not rely on timecode alone; one camera off-code throws the whole multicam group |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>Syncing once is not syncing forever. Long takes drift; re-sync every twenty to thirty minutes or use timecode.</p>

## Do this

<p>Sync timecode and clap once more. Build a multicam clip and switch using the camera map.</p>

<p>Multicam sync uses timecode first and a clap as backup; with both, the edit dares to cut.</p><ol><li>Sync timecode, then clap once more.</li><li>Build a multicam clip in the edit.</li><li>Switch by the camera map, not memory.</li></ol>

## Worked example

Conditions: Sync timecode first

| Step | Operation | Observable result |
|---|---|---|
| 1 | Set one frame rate and timecode before rolling. Do not mix frame rates on one timeline | All cameras share timecode with a clap backup. |
| 2 | Clap three times, one second apart, on every camera. Align on the first clap in post | A multicam clip exists with the correct camera count. |
| 3 | After sync, pick a random action and check each camera. One frame is acceptable; two or more means drift | Switching follows the camera map and every shot&#x27;s source is nameable |

Recompute: sync timecode to 1 frame, clap a backup take, build 1 clip, and switch 3 shots from the chart so each shot can be traced back.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Syncing once is not syncing forever. | Sync timecode, then clap once more. | Build a multicam clip in the edit. | All cameras share timecode with a clap backup. |
| Do not rely on timecode alone; one camera off-code throws the whole multicam group | Switch by the camera map, not memory. | Check 1 is only staged ("All cameras share timecode with a clap backup") | A multicam clip exists with the correct camera count. |
| Sync timecode first | Match frame rate, shutter and audio sample rate before rolling. Mixed frame rates force speed changes that break sound sync | Do not rely on timecode alone; one camera off-code throws the whole multicam group | Switching follows the camera map and every shot&#x27;s source is nameable |

## Failure and fix

<p>Do not rely on timecode alone; one camera off-code throws the whole multicam group.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("All cameras share timecode with a clap backup"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("A multicam clip exists with the correct camera count"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not rely on timecode alone; one camera off-code throws the whole multicam group.</li></ul>

## Reusable output

<a href="../../assets/templates/sync-multicam-record.en.md" download>Download the Multicam Sync: Timecode and Clap work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Syncing once is not syncing forever.", with "Sync timecode, then clap once more." as the first action and "All cameras share timecode with a clap backup." as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Sync timecode, then clap once more.". If any of the three items does not match, return to step one and write down why.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> All cameras share timecode with a clap backup.</li><li><strong>2.</strong> A multicam clip exists with the correct camera count.</li><li><strong>3.</strong> Switching follows the camera map and every shot&#x27;s source is nameable.</li></ul>

<ul><li>All cameras share timecode with a clap backup.</li><li>A multicam clip exists with the correct camera count.</li><li>Switching follows the camera map and every shot's source is nameable.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Run a 60-second test with the gear you already own, measuring only "Sync timecode, then clap once more.". Record two numbers: what you need and what the gear actually gives.</p>



<figure class="article-photo" data-media-id="photo-tools-cement-mixer-trucks-in-bulgaria" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-cement-mixer-trucks-in-bulgaria-400.webp 640w, /assets/media/derived/photo-tools-cement-mixer-trucks-in-bulgaria-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-cement-mixer-trucks-in-bulgaria-800.webp" alt="Licensed stock context photo related to Multicam Sync: Timecode and Clap (not a test of this page)" width="1280" height="840" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Multicam Sync: Timecode and Clap. <span class="media-credit">Photo: Yordan Zanev · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-astoria-gateway-cinema" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-astoria-gateway-cinema-400.webp 640w, /assets/media/derived/photo-tools-astoria-gateway-cinema-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-astoria-gateway-cinema-800.webp" alt="Licensed stock context photo related to Multicam Sync: Timecode and Clap (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Multicam Sync: Timecode and Clap. <span class="media-credit">Photo: Bobjgalindo · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [There Is No Time](https://tvcn.org/en/article/method-deadline/) upstream, [Multicam Sync: Timecode and a Camera Map](https://shoot.tvcn.org/en/article/multicam-sync/) downstream and [Dual-System Sync: Clap and Timecode](https://tools.tvcn.org/en/article/dual-system-sync/) sideways.

## References and further reading

- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Multi-camera sync: timecode first, clap as backup" section against SMPTE standards portal, not specific camera specs; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
- [S67] [IETF: RFC 8216 (HLS)](https://datatracker.ietf.org/doc/html/rfc8216) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Give multicam one shared event" section against HLS protocol spec, not live-operations advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261208095925/https://datatracker.ietf.org/doc/html/rfc8216)
<!-- SOURCES_END -->

