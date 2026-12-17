---
id: tools.tutorial.dual-system-sync.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.tutorial.dual-system-sync
translation_status: reviewed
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
diagram_caption: Watch "Clap three times while the recorder runs." and "Sync by waveform,
  then by timecode."; judge whether the spec maps to one concrete shooting problem.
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
---
<!-- DEEP_DIVE_START -->
<p>Dual-system sync claps first, then checks timecode; both must align before post stops listening shot by shot.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="dual-system-sync-core">
  <img src="/images/diagrams/en/dual-system-sync.svg" alt="Structure diagram for Dual-System Sync: Clap and Timecode.">
  <figcaption>Watch "Clap three times while the recorder runs." and "Sync by waveform, then by timecode."; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-dual-system-sync-deep-check">
  <img src="/images/diagrams/en/tools-dual-system-sync-check-en.svg" width="1280" height="720" alt="Dual-System Sync: Clap and Timecode three-step field check diagram">
  <figcaption>Compare these three checks before starting: Clap three times while the recorder runs; Sync by waveform. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:For "Dual-System Sync: Clap and Timecode", check three directions first. Change one variable, record a 30-second comparison, and see which link the change follows

Conclusion:Clap first, then timecode; when both match, post does not have to listen to every take.

<p><strong>Three causes</strong></p>
<p>For "Dual-System Sync: Clap and Timecode", check three directions first. Change one variable, record a 30-second comparison, and see which link the change follows.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Cause</th><th>Signal on set</th><th>Five-minute test</th></tr></thead><tbody><tr><td>No clap</td><td>Camera and recorder share no marker, so sync is a guess</td><td>Clap before rolling; capture it in picture and sound</td></tr><tr><td>Timecode not synced</td><td>Wrong jam or frame rate makes drift grow</td><td>Jam once before the shoot</td></tr><tr><td>Wrong sample rate</td><td>48kHz and 44.1kHz mixed together change pitch</td><td>Use 48kHz throughout</td></tr></tbody></table></div>

<p><strong>On-set diagnosis</strong></p>
<ol><li>Align the clap in the NLE and check whether the waveform peak meets the picture.</li><li>Check frame rate and sample rate before aligning; unify first.</li><li>Inspect the last section for drift; drift means timecode or clock trouble.</li></ol>

<p><strong>Fix</strong></p>
<p>Dual-system sync does not rely on ears; it relies on a shared marker. A clap is the cheapest timecode; a timecode box is the steadier version.</p><ol><li>Clap for three seconds before every take and keep it in picture and sound.</li><li>When using timecode, jam before the shoot and check again at wrap.</li><li>Use 48kHz/24-bit and record a camera reference track.</li><li>After syncing, check the whole take, especially the last section.</li></ol>

<p><strong>One line for the set</strong></p>
<p>No clap means no evidence; no timecode means no certainty.</p>

<p><strong>Boundary</strong></p>
<p>This page only covers "Dual-System Sync: Clap and Timecode"; it does not replace Export Failure Fix: Codec, Disk, Permission, H.264 Export: Bitrate and Compatibility, Dual-System Sound: Slate and Timecode. When the problem belongs to one of those pages, use that page instead of adding more parameters here.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Clap three times and record it on the recorder | This page only covers "Dual-System Sync: Clap and Timecode"; it does not replace Export Failure Fix: Codec, Disk, Permission, H.264 Export: Bitrate and Compatibility, Dual-System Sound: Slate and Timecode. When the problem belongs to one of those pages, use that page instead of adding more parameters here. |
| Field conditions | Field practice: Clap three times while the recorder runs | Do not clap only once; if it misses, there is no second reference |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Do this

<p>Clap three times and record it on the recorder. Sync by waveform, then timecode, and keep drift under one frame.</p>

<ol><li>Clap three times while the recorder runs.</li><li>Sync by waveform, then by timecode.</li><li>Pass only under one frame of drift.</li></ol>

## Worked example

Reproduce once with this page's object: Clap three times while the recorder runs.

Recompute: clap 3 times with the recorder also running, align within a 30-second window, and accept sync only when all 3 claps land within 1 frame in 30 seconds.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| This page only covers "Dual-System Sync: Clap and Timecode"; it does not replace Export Failure Fix: Codec, Disk, Permission, H | Clap three times while the recorder runs. | Sync by waveform, then by timecode. | Three claps are recorded by both camera and recorder. |
| Do not clap only once; if it misses, there is no second reference | Pass only under one frame of drift. | Check 1 is only staged ("Three claps are recorded by both camera and recorder | Waveform and timecode alignment are both performed. |
| Clap first | For "Dual-System Sync: Clap and Timecode", check three directions first. Change one variable, record a 30-second comparison, and see which link the change follows | With "Dual-System Sync: Clap and Timecode", these three moves make it worse | The two tracks drift under one frame. |

## Failure and fix

<p>Do not clap only once; if it misses, there is no second reference.</p>

<p>With "Dual-System Sync: Clap and Timecode", these three moves make it worse. Pick one replacement action and do not change three variables at once.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Failure</th><th>Why it gets worse</th><th>Replace with</th></tr></thead><tbody><tr><td>Align by ear</td><td>Two or three frames off reads as bad lip-sync</td><td>Clap/timecode</td></tr><tr><td>Check only the start</td><td>The head syncs and the tail drifts</td><td>Check the end</td></tr><tr><td>Ignore sample rate</td><td>Pitch rises or falls</td><td>Use 48kHz</td></tr></tbody></table></div>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("Three claps are recorded by both camera and recorder"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("Waveform and timecode alignment are both performed"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not clap only once; if it misses, there is no second reference.</li></ul>

## Reusable output

<a href="../../assets/templates/dual-system-sync-record.en.md" download>Download the Dual-System Sync: Clap and Timecode work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "This page only covers "Dual-System Sync: Clap and Timecode"; it does not replace Export Failure Fix: Codec, Disk, Permission, H", with "Clap three times while the recorder runs." as the first action and "Three claps are recorded by both camera and recorder." as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Clap three times while the recorder runs.". If any of the three items does not match, return to step one and write down why.

## Check

<p>Acceptance is not "it feels better"; all four must be identifiable, playable and logged.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Check</th><th>Pass line</th><th>Log</th></tr></thead><tbody><tr><td>Clap</td><td>Every take has a shared marker</td><td>Footage check</td></tr><tr><td>Timecode</td><td>Start/end within one frame</td><td>Timecode readout</td></tr><tr><td>Sample rate</td><td>All 48kHz/24-bit</td><td>MediaInfo</td></tr><tr><td>Full length</td><td>The last section remains in sync</td><td>Play the end</td></tr></tbody></table></div>

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Three claps are recorded by both camera and recorder.</li><li><strong>2.</strong> Waveform and timecode alignment are both performed.</li><li><strong>3.</strong> The two tracks drift under one frame.</li></ul>

<ul><li>Three claps are recorded by both camera and recorder.</li><li>Waveform and timecode alignment are both performed.</li><li>The two tracks drift under one frame.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Run a 60-second test with the gear you already own, measuring only "Clap three times while the recorder runs.". Record two numbers: what you need and what the gear actually gives.</p>



<figure class="article-photo" data-media-id="photo-tools-mixing-desk-and-stage-geograph-org-uk-4160998" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-mixing-desk-and-stage-geograph-org-uk-4160998-400.webp 640w, /assets/media/derived/photo-tools-mixing-desk-and-stage-geograph-org-uk-4160998-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-mixing-desk-and-stage-geograph-org-uk-4160998-800.webp" alt="Licensed stock context photo related to Dual-System Sync: Clap and Timecode (not a test of this page)" width="1280" height="857" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Dual-System Sync: Clap and Timecode. <span class="media-credit">Photo: John Winder · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-rode-wireless-go-ii-set-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-rode-wireless-go-ii-set-2-400.webp 640w, /assets/media/derived/photo-tools-rode-wireless-go-ii-set-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-rode-wireless-go-ii-set-2-800.webp" alt="Licensed stock context photo related to Dual-System Sync: Clap and Timecode (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Dual-System Sync: Clap and Timecode. <span class="media-credit">Photo: -stk · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [There Is No Time](https://tvcn.org/en/article/method-deadline/) upstream, [Dual-System Sound: Slate and Timecode](https://shoot.tvcn.org/en/article/dual-system-sound/) downstream and [Multicam Sync: Timecode and Clap](https://tools.tvcn.org/en/article/sync-multicam/) sideways.

## References and further reading

- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "On set" section against SMPTE standards portal, not specific camera specs; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
- [S67] [IETF: RFC 8216 (HLS)](https://datatracker.ietf.org/doc/html/rfc8216) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Do this" section against HLS protocol spec, not live-operations advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261208095925/https://datatracker.ietf.org/doc/html/rfc8216)
<!-- SOURCES_END -->

