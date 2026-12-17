---
id: post.delivery.qc.en
site: post
type: article
lang: en
route_role: core
translation_key: post.delivery.qc
translation_status: reviewed
title: 'QC: Black Frames, Frozen Frames, Dead Audio'
summary: 'QC follows a list: black frames, freezes, audio drops, subtitle overflow,
  channel swaps.'
slug: qc
aliases:
- qc
canonical_site: post
canonical_path: /en/article/qc/
status: published
diagram: /images/diagrams/en/qc.svg
diagram_alt: 'Structure diagram for QC: Black Frames, Frozen Frames, Dead Audio.'
diagram_caption: Watch "Check black frames, freeze, audio dropouts, subtitle overflow,"
  and "Use a calibrated monitor and headphones, not laptop"; judge whether removing
  one shot makes the scene faster rather than muddier.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.sound.room-tone, post.vfx.rotoscoping, shoot.camera.composition]
source_kind: sourced
sources:
- S28
- S29
- S13
- S29
---
<!-- DEEP_DIVE_START -->
<p>QC runs a checklist: black frames, freeze, audio dropout, subtitle overflow, channel swap.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="qc-core">
  <img src="/images/diagrams/en/qc.svg" alt="Structure diagram for QC: Black Frames, Frozen Frames, Dead Audio.">
  <figcaption>Watch "Check black frames, freeze, audio dropouts, subtitle overflow," and "Use a calibrated monitor and headphones, not laptop"; judge whether removing one shot makes the scene faster rather than muddier.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-qc-deep-check">
  <img src="/images/diagrams/en/post-qc-check-en.svg" width="1280" height="720" alt="QC: Black Frames, Frozen Frames, Dead Audio three-step field check diagram">
  <figcaption>Compare these three checks before starting: Check black frames; Use a calibrated monitor and headphones. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:QC is a full pass, not a spot check.

Conclusion:QC follows a list: black frames, freezes, audio drops, subtitle overflow, channel swaps.

<p><strong>Pass order</strong></p>
<ol><li>Conform first and confirm the timeline matches the master. Do not QC a platform-compressed version.</li><li>Play the whole film at 1x and log timecode and frame number at the moment you see a problem.</li><li>Recheck with scopes, a calibrated monitor and headphones; laptop speakers are reference only.</li></ol><p>QC is a full pass, not a spot check. Watch 10 minutes, rest, then continue; attention fatigue hides errors.</p>

<p><strong>What gets missed</strong></p>
<ol><li>Laptop speakers hide low end and dropouts. Use headphones or a monitor.</li><li>Checking only the platform preview hides problems; the platform re-encodes.</li><li>Checking only the first subtitle screen misses later safe-area, typo and timing issues.</li><li>Swapped channels can sound fine in headphones. Check phase or mono.</li></ol>

<p><strong>QC log</strong></p>
<ul><li>Every issue has timecode, frame, type and fix status; recheck the same spot after the fix.</li><li>Black frame, freeze, dropout, subtitle, channel and loudness all have pass/fail.</li><li>Final check uses a calibrated monitor and headphones, not laptop speakers.</li><li>Log master filename, delivery version, QC operator and date; the platform copy never replaces the master.</li></ul>

<p><strong>Delivery log</strong></p>
<p>Before delivery log master filename, duration, resolution, frame rate, loudness, subtitle version, QC operator and date. Keep the platform upload separate; fix problems in the master.</p>

<p><strong>Boundary</strong></p>
<p>This page only covers "QC: Black Frames, Frozen Frames, Dead Audio"; it does not replace Room Tone: Do Not Let the Picture Live in a Vacuum, Rotoscoping: One Frame at a Time, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Run the checklist: black frames, freeze frames, audio drops, subtitles outside safe area, channel swap | This page only covers "QC: Black Frames, Frozen Frames, Dead Audio"; it does not replace Room Tone: Do Not Let the Picture Live in a Vacuum, Rotoscoping: One Frame at a Time, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here. |
| Field conditions | Field practice: Check black frames, freeze, audio dropouts, subtitle overflow, and left-right channels | Do not judge sound on laptop speakers; you will miss low end and dropouts |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Do this

<p>Run the checklist: black frames, freeze frames, audio drops, subtitles outside safe area, channel swap. Judge on a calibrated monitor, not laptop speakers.</p>

<ol><li>Check black frames, freeze, audio dropouts, subtitle overflow, and left-right channels.</li><li>Use a calibrated monitor and headphones, not laptop speakers.</li><li>Mark problems with timecode and fix the master, not the platform copy.</li></ol>

## Worked example

Conditions: QC follows a list: black frames

| Step | Operation | Observable result |
|---|---|---|
| 1 | Check black frames, freeze, audio dropouts, subtitle overflow, and left-right channels | Black frames and freezes: watch from head to tail at 1x and log timecode |
| 2 | Use a calibrated monitor and headphones, not laptop speakers | Dropouts and peaks: listen with headphones, not just the waveform; check left/right and phase. |
| 3 | Mark problems with timecode and fix the master, not the platform copy | Subtitles: check safe area, typos, line breaks, timing and forced subtitles |

Recompute: log 6 checks with timecodes, watch the full cut at 1x, pause every 10 minutes, and do 1 recheck on the master for each marked timecode instead of the platform copy.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| This page only covers "QC: Black Frames, Frozen Frames, Dead Audio" | Check black frames, freeze, audio dropouts, subtitle overflow, and left-right channels | Use a calibrated monitor and headphones, not laptop speakers. | Black frames and freezes: watch from head to tail at 1x and log timecode |
| Do not judge sound on laptop speakers; you will miss low end and dropouts | Mark problems with timecode and fix the master, not the platform copy | Check 1 is only staged ("Black frames, freeze, and audio dropouts are timecoded and fixed | Dropouts and peaks: listen with headphones, not just the waveform; check left/right and phase. |
| QC follows a list: black frames | QC is a full pass, not a spot check. | Do not judge sound on laptop speakers; you will miss low end and dropouts | Subtitles: check safe area, typos, line breaks, timing and forced subtitles |

## Failure and fix

<p>Do not judge sound on laptop speakers; you will miss low end and dropouts.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("Black frames, freeze, and audio dropouts are timecoded and fixed"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("Subtitles stay in frame and left-right channels are correct"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not judge sound on laptop speakers; you will miss low end and dropouts.</li></ul>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "This page only covers "QC: Black Frames, Frozen Frames, Dead Audio"", with "Check black frames, freeze, audio dropouts, subtitle overflow, and left-right channels" as the first action and "Black frames and freezes: watch from head to tail at 1x and log timecode" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Check black frames, freeze, audio dropouts, subtitle overflow, and left-right channels.". If any of the three items does not match, return to step one and write down why.

## Check

<p>Check the delivery spec: resolution, frame rate, duration, channels, loudness, subtitles, safe area and file naming. Do not only look at picture; sound and subtitles are the two easiest misses.</p><ol><li>Black frames and freezes: watch from head to tail at 1x and log timecode.</li><li>Dropouts and peaks: listen with headphones, not just the waveform; check left/right and phase.</li><li>Subtitles: check safe area, typos, line breaks, timing and forced subtitles.</li></ol>

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Black frames, freeze, and audio dropouts are timecoded and fixed.</li><li><strong>2.</strong> Subtitles stay in frame and left-right channels are correct.</li><li><strong>3.</strong> Review uses a calibrated monitor and headphones, not laptop speakers.</li></ul>

<ul><li>Black frames, freeze, and audio dropouts are timecoded and fixed.</li><li>Subtitles stay in frame and left-right channels are correct.</li><li>Review uses a calibrated monitor and headphones, not laptop speakers.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Take 30 seconds of footage and make an A/B, changing only "Check black frames, freeze, audio dropouts, subtitle overflow,". Note one timecode and one difference before keeping it.</p>

## Reusable output

<a href="../../assets/templates/qc-record.en.md" download>Download the qc work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.



<figure class="article-photo" data-media-id="photo-post-bikram-sikhar-roy-during-obhyesh-dubbing" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-bikram-sikhar-roy-during-obhyesh-dubbing-400.webp 640w, /assets/media/derived/photo-post-bikram-sikhar-roy-during-obhyesh-dubbing-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-bikram-sikhar-roy-during-obhyesh-dubbing-800.webp" alt="Licensed stock context photo related to QC: Black Frames, Frozen Frames, Dead Audio (not a test of this page)" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: QC: Black Frames, Frozen Frames, Dead Audio. <span class="media-credit">Photo: The contributer77 · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-splice-vision-4" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-splice-vision-4-400.webp 640w, /assets/media/derived/photo-post-splice-vision-4-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-splice-vision-4-800.webp" alt="Licensed stock context photo related to QC: Black Frames, Frozen Frames, Dead Audio (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: QC: Black Frames, Frozen Frames, Dead Audio. <span class="media-credit">Photo: Sintegrity · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [AI Content Labels: Technical Marks, Platform Disclosure and Regional Law](https://context.tvcn.org/en/article/ai-label-law/) upstream, [Tutorial Breakdown: Teach in Five Minutes](https://formats.tvcn.org/en/article/tutorial-breakdown/) downstream and [Archive: Open It in Three Years](https://post.tvcn.org/en/article/archive/) sideways.

## References and further reading

- [S28] [Netflix: Partner Help](https://partnerhelp.netflixstudios.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Delivery log" section against Netflix delivery help, not general platform rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · No public snapshot (checked 2026-12-16)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "On set" section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S13] [DCI: Digital Cinema System Specification](https://www.dcimovies.com/dci-specification/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Do this" section against DCI digital-cinema specification, not streaming upload rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261204100336/https://www.dcimovies.com/dci-specification/)
<!-- SOURCES_END -->

