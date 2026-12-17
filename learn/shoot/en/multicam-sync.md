---
id: shoot.multicam.multicam-sync.en
site: shoot
type: article
lang: en
route_role: core
translation_key: shoot.multicam.multicam-sync
translation_status: reviewed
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
diagram_caption: Watch "Draw a top-down map and label what size" and "Sync by timecode
  or clap and confirm all"; judge whether highlights, skin and sound survive together.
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
---
<!-- DEEP_DIVE_START -->
<p>With timecode, jam sync; without it, use a shared clap or flash. Every camera must see the same event and align by audio waveform; do not guess from picture.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="multicam-sync-core">
  <img src="/images/diagrams/en/multicam-sync.svg" alt="Structure diagram for Multicam Sync: Timecode and a Camera Map.">
  <figcaption>Watch "Draw a top-down map and label what size" and "Sync by timecode or clap and confirm all"; judge whether highlights, skin and sound survive together.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="shoot-multicam-sync-deep-check">
  <img src="/images/diagrams/en/shoot-multicam-sync-check-en.svg" width="1280" height="720" alt="Multicam Sync: Timecode and a Camera Map three-step field check diagram">
  <figcaption>Compare these three checks before starting: Draw a top-down map and label what size A; Sync by timecode or clap and confirm all…. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Match frame rate, shutter, white balance and audio sample rate. Color can be matched later

Conclusion:Draw the camera map, then sync timecode. The edit must know which camera stood where.

<p><strong>Unify the time base before multicam</strong></p>
<p>Match frame rate, shutter, white balance and audio sample rate. Color can be matched later; mixed frame rates cannot sync losslessly.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Draw a top-down camera map and mark what A, B, and C cover | Sync is not one-time. Long records drift; realign every twenty to thirty minutes, and use a timecode generator for critical scenes |
| Field conditions | Field practice: Draw a top-down map and label what size A, B, and C shoot | Do not put two cameras on the same size; multicam is not duplicate cam |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>Sync is not one-time. Long records drift; realign every twenty to thirty minutes, and use a timecode generator for critical scenes.</p>

## Do this

<p>Draw a top-down camera map and mark what A, B, and C cover. Sync by timecode or a clap; the editor uses the map to find the take.</p>

<p>Multicam starts with a camera map, then timecode. The edit must know where each camera stood. Two cameras on the same size is repetition, not coverage.</p><ol><li>Draw a top-down map and label what size A, B, and C shoot.</li><li>Sync by timecode or clap and confirm all three angles align.</li><li>Check that each camera contributes different information, not the same size.</li></ol>

## Worked example

Conditions: Draw the camera map

| Step | Operation | Observable result |
|---|---|---|
| 1 | Draw a top-down map and label what size A, B, and C shoot | The map shows what A, B, and C each cover with no duplicate size |
| 2 | Sync by timecode or clap and confirm all three angles align | All three angles align frame-accurately on the timeline. |
| 3 | Check that each camera contributes different information, not the same size | Each angle offers different information, so cuts have a reason. |

Recompute: give cameras A, B and C 3 distinct shot sizes, use 1 clap to align 3 feeds at 0-frame offset, and pass only when each feed adds different information.

Worked example: 3 cameras at 25 fps for a 45 minute take is 67500 frames each; a 1 frame drift equals 0.04 seconds.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Sync is not one-time. | Draw a top-down map and label what size A, B, and C shoot | Sync by timecode or clap and confirm all three angles align | The map shows what A, B, and C each cover with no duplicate size |
| Do not put two cameras on the same size; multicam is not duplicate cam | Check that each camera contributes different information, not the same size | Check 1 is only staged ("The map shows what A, B, and C each cover with no duplicate size | All three angles align frame-accurately on the timeline. |
| Draw the camera map | Match frame rate, shutter, white balance and audio sample rate. Color can be matched later | Do not put two cameras on the same size; multicam is not duplicate cam | Each angle offers different information, so cuts have a reason. |

## Failure and fix

<p>Do not put two cameras on the same size; multicam is not duplicate cam.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("The map shows what A, B, and C each cover with no duplicate size"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("All three angles align frame-accurately on the timeline"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not put two cameras on the same size; multicam is not duplicate cam.</li></ul>

## Reusable output

<a href="../../assets/templates/multicam-sync-record.en.md" download>Download the Multicam Sync: Timecode and a Camera Map work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Sync is not one-time.", with "Draw a top-down map and label what size A, B, and C shoot" as the first action and "The map shows what A, B, and C each cover with no duplicate size" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Draw a top-down map and label what size A, B, and C shoot.". If any of the three items does not match, return to step one and write down why.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> The map shows what A, B, and C each cover with no duplicate size.</li><li><strong>2.</strong> All three angles align frame-accurately on the timeline.</li><li><strong>3.</strong> Each angle offers different information, so cuts have a reason.</li></ul>

<ul><li>The map shows what A, B, and C each cover with no duplicate size.</li><li>All three angles align frame-accurately on the timeline.</li><li>Each angle offers different information, so cuts have a reason.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Shoot three 10-second takes by the same window, changing only "Draw a top-down map and label what size". Compare highlights, skin and background; keep the one that is editable.</p>



<figure class="article-photo" data-media-id="photo-shoot-clapperboard-o2-film-september-2008" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-clapperboard-o2-film-september-2008-400.webp 640w, /assets/media/derived/photo-shoot-clapperboard-o2-film-september-2008-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-clapperboard-o2-film-september-2008-800.webp" alt="Licensed stock context photo related to Multicam Sync: Timecode and a Camera Map (not a test of this page)" width="1280" height="877" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Multicam Sync: Timecode and a Camera Map. <span class="media-credit">Photo: Mattbr · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-film-crew-of-atonement-at-tiff-2026" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-film-crew-of-atonement-at-tiff-2026-400.webp 640w, /assets/media/derived/photo-shoot-film-crew-of-atonement-at-tiff-2026-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-film-crew-of-atonement-at-tiff-2026-800.webp" alt="Licensed stock context photo related to Multicam Sync: Timecode and a Camera Map (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Multicam Sync: Timecode and a Camera Map. <span class="media-credit">Photo: K6ka · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Directing Debut: Protect Performance Before Coverage](https://story.tvcn.org/en/article/directing-debut/) upstream, [Blockout: Proportions and Camera First](https://animation.tvcn.org/en/article/blockout/) downstream and [Multicam and Live: Lock Timecode, Return, and Recording First](https://shoot.tvcn.org/en/article/multicam-live/) sideways.

## References and further reading

- [S67] [IETF: RFC 8216 (HLS)](https://datatracker.ietf.org/doc/html/rfc8216) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Unify the time base before multicam" section against HLS protocol spec, not live-operations advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261208095925/https://datatracker.ietf.org/doc/html/rfc8216)
- [S28] [Netflix: Partner Help](https://partnerhelp.netflixstudios.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Limits" section against Netflix delivery help, not general platform rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · No public snapshot (checked 2026-12-16)
- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "On set" section against SMPTE standards portal, not specific camera specs; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
<!-- SOURCES_END -->

