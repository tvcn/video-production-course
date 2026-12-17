---
id: tools.tutorial.export-h264.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.tutorial.export-h264
translation_status: reviewed
title: 'H.264 Export: Bitrate and Compatibility'
summary: Set platform and bitrate before two-pass encoding; low bitrate destroys motion
  first.
slug: export-h264
aliases:
- export-h264
canonical_site: tools
canonical_path: /en/article/export-h264/
status: published
diagram: /images/diagrams/en/export-h264.svg
diagram_alt: 'Structure diagram for H.264 Export: Bitrate and Compatibility.'
diagram_caption: Watch "1080p at 10 to 16 Mbps, 4K at" and "Use two-pass encoding.";
  judge whether the spec maps to one concrete shooting problem.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.tutorial.export-prores, tools.tutorial.exposure-check, shoot.camera.composition]
verified: 2026-11-23
source_kind: sourced
sources:
- S65
- S29
- S29
---
<!-- DEEP_DIVE_START -->
<p>H.264 export fixes platform and bitrate first, then two-pass encoding; low bitrate destroys motion first.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="export-h264-core">
  <img src="/images/diagrams/en/export-h264.svg" alt="Structure diagram for H.264 Export: Bitrate and Compatibility.">
  <figcaption>Watch "1080p at 10 to 16 Mbps, 4K at" and "Use two-pass encoding."; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task:For "H.264 Export: Bitrate and Compatibility", check three directions first. Change one variable, record a 30-second comparison, and see which link the change follows

Conclusion:Set platform and bitrate before two-pass encoding; low bitrate destroys motion first.

<p><strong>Three causes</strong></p>
<p>For "H.264 Export: Bitrate and Compatibility", check three directions first. Change one variable, record a 30-second comparison, and see which link the change follows.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Cause</th><th>Signal on set</th><th>Five-minute test</th></tr></thead><tbody><tr><td>Bitrate too low</td><td>Motion and large detail block up, and platform recompression makes it worse</td><td>Test 12/20/35Mbps on a two-second high-motion clip</td></tr><tr><td>Incompatible parameters</td><td>Colour, frame rate, pixel aspect and platform spec disagree</td><td>Check MediaInfo against the delivery spec</td></tr><tr><td>Audio out of spec</td><td>Wrong sample rate, channels or bitrate causes silence or distortion</td><td>Inspect the audio track separately</td></tr></tbody></table></div>

<p><strong>On-set diagnosis</strong></p>
<ol><li>Use MediaInfo to read codec, profile, level, bitrate, colour tags and audio parameters.</li><li>Upload a thirty-second test to the target platform and check clarity and colour.</li><li>Compare the same frame in source and export for unintended crop or stretch.</li></ol>

<p><strong>Fix</strong></p>
<p>H.264 is not about the smallest file; it is about correct playback on the target platform. Set the delivery spec first, then choose bitrate and profile.</p><ol><li>For web delivery use H.264 High Profile, 4:2:0 8-bit, AAC 48kHz.</li><li>Use 12–20Mbps for 1080p and 35–60Mbps for 4K; go higher for heavy motion.</li><li>Use two-pass or VBV limits so peaks do not blow the budget.</li><li>After export, check first frame, last frame, audio sync and platform playback.</li></ol>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Use 10 to 16 Mbps for 1080p and 35 to 45 Mbps for 4K | This page solves one concrete problem and does not replace other pages |
| Field conditions | Field practice: 1080p at 10 to 16 Mbps, 4K at 35 to 45 Mbps | Do not upload 4K at 5 Mbps; any motion turns into blocks |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Do this

<p>Use 10 to 16 Mbps for 1080p and 35 to 45 Mbps for 4K. Two-pass encode, AAC audio at 192 kbps.</p>

<ol><li>1080p at 10 to 16 Mbps, 4K at 35 to 45 Mbps.</li><li>Use two-pass encoding.</li><li>Audio AAC at 192 kbps.</li></ol>

## Worked example

Reproduce once with this page's object: 1080p at 10 to 16 Mbps, 4K at 35 to 45 Mbps

Recompute: encode 1080p at 10 to 16 Mbps, export a sample of 20 seconds and a check of 30 seconds; bulk-export only when a clip of 60 seconds stays in range and plays without artifacts.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Exporting 1080p for a platform with no bitrate floor | Use 10–16 Mbps for 1080p and 35 Mbps or more for 4K | Audio AAC at 192 kbps | MediaInfo shows the bitrate in the recommended range |
| You crushed the file size and detail and audio both suffered | Encode in two passes and deliver 4:2:0 | Test against the platform spec, not file size | MediaInfo shows two-pass, 4:2:0, not single-pass rushed |
| Colours look grey or oversaturated after upload | Write the correct matrix/primaries colour tags | Trial-upload to one platform and compare | Trial playback matches local colour and audio stays in sync |

## Failure and fix

<p>Do not upload 4K at 5 Mbps; any motion turns into blocks.</p>

<p>With "H.264 Export: Bitrate and Compatibility", these three moves make it worse. Pick one replacement action and do not change three variables at once.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Failure</th><th>Why it gets worse</th><th>Replace with</th></tr></thead><tbody><tr><td>Watch file size only</td><td>The file is small and the detail and audio are broken</td><td>Test against platform spec</td></tr><tr><td>Deliver 4:4:4</td><td>The platform does not support it and recompresses or rejects</td><td>Deliver 4:2:0</td></tr><tr><td>Ignore colour tags</td><td>Colour looks grey or oversaturated on the platform</td><td>Write correct matrix/primaries</td></tr></tbody></table></div>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("Resolution and bitrate sit in the recommended range"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("Encoding is two-pass, not single-pass rushed"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not upload 4K at 5 Mbps; any motion turns into blocks.</li></ul>

## Reusable output

<a href="../../assets/templates/export-h264-record.en.md" download>Download the H.264 Export: Bitrate and Compatibility work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Exporting 1080p for a platform with no bitrate floor", with "Use 10–16 Mbps for 1080p and 35 Mbps or more for 4K" as the first action and "MediaInfo shows the bitrate in the recommended range" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "1080p at 10 to 16 Mbps, 4K at 35 to 45 Mbps.". If any of the three items does not match, return to step one and write down why.

## Check

<p>Acceptance is not "it feels better"; all four must be identifiable, playable and logged.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Check</th><th>Pass line</th><th>Log</th></tr></thead><tbody><tr><td>Codec</td><td>H.264 High with a matching level</td><td>MediaInfo</td></tr><tr><td>Bitrate</td><td>No blocking in high motion</td><td>Thirty-second upload</td></tr><tr><td>Audio</td><td>AAC 48kHz, correct channels, no clipping</td><td>Listen separately</td></tr><tr><td>Colour</td><td>Platform playback matches the source</td><td>Compare with source</td></tr></tbody></table></div><figure class="article-audio"><audio controls preload="none" src="../../../assets/audio/en/tool-export-h264.en.mp3"></audio><figcaption>20-second audio demo: one check point and the most common failure. Transcript and steps are in the article.</figcaption></figure>

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Resolution and bitrate sit in the recommended range.</li><li><strong>2.</strong> Encoding is two-pass, not single-pass rushed.</li><li><strong>3.</strong> Audio is AAC 192 kbps and stays in sync.</li></ul>

<ul><li>Resolution and bitrate sit in the recommended range.</li><li>Encoding is two-pass, not single-pass rushed.</li><li>Audio is AAC 192 kbps and stays in sync.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Run a 60-second test with the gear you already own, measuring only "1080p at 10 to 16 Mbps, 4K at". Record two numbers: what you need and what the gear actually gives.</p>



<figure class="article-photo" data-media-id="photo-tools-the-cast-and-crew-of-the-film-mother-mother-at-the-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-the-cast-and-crew-of-the-film-mother-mother-at-the-2-400.webp 640w, /assets/media/derived/photo-tools-the-cast-and-crew-of-the-film-mother-mother-at-the-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-the-cast-and-crew-of-the-film-mother-mother-at-the-2-800.webp" alt="Licensed stock context photo related to H.264 Export: Bitrate and Compatibility (not a test of this page)" width="1280" height="914" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: H.264 Export: Bitrate and Compatibility. <span class="media-credit">Photo: John Sears · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-carl-zeiss-jena-triotar-135-mm-sd-02" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-carl-zeiss-jena-triotar-135-mm-sd-02-400.webp 640w, /assets/media/derived/photo-tools-carl-zeiss-jena-triotar-135-mm-sd-02-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-carl-zeiss-jena-triotar-135-mm-sd-02-800.webp" alt="Licensed stock context photo related to H.264 Export: Bitrate and Compatibility (not a test of this page)" width="1280" height="566" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: H.264 Export: Bitrate and Compatibility. <span class="media-credit">Photo: Alexey V. Kurochkin · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Delivery Risk: From Master to Client Sign-Off](https://tvcn.org/en/article/deep-delivery-risk/) upstream, [Live Encoding: Bitrate, Uplink, Backup](https://shoot.tvcn.org/en/article/live-encoding/) downstream and [ProRes Export: Archive and Delivery](https://tools.tvcn.org/en/article/export-prores/) sideways.

## References and further reading

- [S65] [ITU-T H.264](https://www.itu.int/rec/T-REC-H.264/en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "On set" section against H.264 codec standard, not platform upload rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261119000642/https://www.itu.int/rec/T-REC-H.264/en)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Do this" section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
<!-- SOURCES_END -->

