---
id: tools.tutorial.export-prores.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.tutorial.export-prores
translation_status: reviewed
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
diagram_caption: Watch "Archive in ProRes 422 HQ." and "Deliver in 422."; judge whether
  the spec maps to one concrete shooting problem.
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
---
<!-- DEEP_DIVE_START -->
<p>ProRes is for archive and regrading, not direct upload to every platform; files are large but re-editable.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="export-prores-core">
  <img src="/images/diagrams/en/export-prores.svg" alt="Structure diagram for ProRes Export: Archive and Delivery.">
  <figcaption>Watch "Archive in ProRes 422 HQ." and "Deliver in 422."; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-export-prores-deep-check">
  <img src="/images/diagrams/en/tools-export-prores-check-en.svg" width="1280" height="720" alt="ProRes Export: Archive and Delivery three-step field check diagram">
  <figcaption>Compare these three checks before starting: Archive in ProRes 422 HQ; Deliver in 422. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:For "ProRes Export: Archive and Delivery", check three directions first. Change one variable, record a 30-second comparison, and see which link the change follows

Conclusion:ProRes is for archive and regrading, not direct upload everywhere; big files, but editable.

<p><strong>Three causes</strong></p>
<p>For "ProRes Export: Archive and Delivery", check three directions first. Change one variable, record a 30-second comparison, and see which link the change follows.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Cause</th><th>Signal on set</th><th>Five-minute test</th></tr></thead><tbody><tr><td>Wrong profile</td><td>Using ProRes 422 LT as a master leaves no room for grading</td><td>Archive with 422 HQ or 4444</td></tr><tr><td>Wrong colour space</td><td>Mislabeled Log/Rec.709 shifts colour downstream</td><td>Follow the project colour pipeline</td></tr><tr><td>Not enough storage</td><td>ProRes files are large and the write fails halfway</td><td>Reserve twice the space and verify</td></tr></tbody></table></div>

<p><strong>On-set diagnosis</strong></p>
<ol><li>Decide whether the file is an archive, a grading intermediate or a web deliverable.</li><li>Use MediaInfo to check profile, colour tags and audio channels.</li><li>Import into the target NLE and confirm no transcode and no colour shift.</li></ol>

<p><strong>Fix</strong></p>
<p>ProRes is an intermediate/archive format, not a web delivery format. Decide its place in the pipeline before choosing a profile.</p><ol><li>Archive/grading: ProRes 422 HQ; alpha or maximum: 4444.</li><li>Proxy/offline: ProRes Proxy or 422 LT; never use them as the final master.</li><li>Keep source frame rate, colour space and audio channels; do not change them here.</li><li>Checksum the export to confirm the file is complete.</li></ol>

<p><strong>Boundary</strong></p>
<p>This page only covers "ProRes Export: Archive and Delivery"; it does not replace Exposure Check: Waveform, Zebra, False Color, Field Monitor: Brightness, Scopes, LUT, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Archive in ProRes 422 HQ and deliver 422 | This page only covers "ProRes Export: Archive and Delivery"; it does not replace Exposure Check: Waveform, Zebra, False Color, Field Monitor: Brightness, Scopes, LUT, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here. |
| Field conditions | Field practice: Archive in ProRes 422 HQ | Do not treat ProRes as a platform delivery format; it gets compressed back to H.264 anyway |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Do this

<p>Archive in ProRes 422 HQ and deliver 422. Do not upload ProRes to platforms; the files are too large.</p>

<ol><li>Archive in ProRes 422 HQ.</li><li>Deliver in 422.</li><li>Do not upload ProRes to platforms; the file is too large.</li></ol>

## Worked example

Reproduce once with this page's object: Archive in ProRes 422 HQ.


Recompute: archive in ProRes 422 HQ, deliver 422, export a separate H.264 for the platform, reserve 2 times the space, and verify 60 seconds of footage over 10 minutes.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| This page only covers "ProRes Export: Archive and Delivery"; it does not replace Exposure Check: Waveform, Zebra, False Color, Field Monitor: Brightness, Scopes, LUT, Composition: Tell the Eye Where to Look | Archive in ProRes 422 HQ. | Deliver in 422. | Archive is ProRes 422 HQ and regradable. |
| Do not treat ProRes as a platform delivery format; it gets compressed back to H | Do not upload ProRes to platforms; the file is too large | Check 1 is only staged ("Archive is ProRes 422 HQ and regradable") | Client delivery is 422 within the contracted size. |
| ProRes is for archive and regrading | For "ProRes Export: Archive and Delivery", check three directions first. Change one variable, record a 30-second comparison, and see which link the change follows | With "ProRes Export: Archive and Delivery", these three moves make it worse | A separate H.264 upload exists; ProRes is not uploaded. |

## Failure and fix

<p>Do not treat ProRes as a platform delivery format; it gets compressed back to H.264 anyway.</p>

<p>With "ProRes Export: Archive and Delivery", these three moves make it worse. Pick one replacement action and do not change three variables at once.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Failure</th><th>Why it gets worse</th><th>Replace with</th></tr></thead><tbody><tr><td>Upload ProRes to a platform</td><td>The file is huge and gets rejected or transcoded</td><td>Make a separate H.264 deliverable</td></tr><tr><td>Use LT as master</td><td>There is too little room for grading and shadows break</td><td>Use HQ for the master</td></tr><tr><td>Ignore audio</td><td>Wrong audio channels are discovered in post</td><td>Check before export</td></tr></tbody></table></div>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("Archive is ProRes 422 HQ and regradable"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("Client delivery is 422 within the contracted size"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not treat ProRes as a platform delivery format; it gets compressed back to H.264 anyway.</li></ul>

## Reusable output

<a href="../../assets/templates/export-prores-record.en.md" download>Download the ProRes Export: Archive and Delivery work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "This page only covers "ProRes Export: Archive and Delivery"; it does not replace Exposure Check: Waveform, Zebra, False Color, Field Monitor: Brightness, Scopes, LUT, Composition: Tell the Eye Where to Look", with "Archive in ProRes 422 HQ." as the first action and "Archive is ProRes 422 HQ and regradable." as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Archive in ProRes 422 HQ.". If any of the three items does not match, return to step one and write down why.

## Check

<p>Acceptance is not "it feels better"; all four must be identifiable, playable and logged.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Check</th><th>Pass line</th><th>Log</th></tr></thead><tbody><tr><td>Profile</td><td>Matches the pipeline position</td><td>MediaInfo</td></tr><tr><td>Colour</td><td>Tags match the project</td><td>Import into NLE</td></tr><tr><td>Integrity</td><td>Checksum matches and the last frame decodes</td><td>Verify</td></tr><tr><td>Audio</td><td>Channels and sample rate are correct</td><td>Listen separately</td></tr></tbody></table></div>

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Archive is ProRes 422 HQ and regradable.</li><li><strong>2.</strong> Client delivery is 422 within the contracted size.</li><li><strong>3.</strong> A separate H.264 upload exists; ProRes is not uploaded.</li></ul>

<ul><li>Archive is ProRes 422 HQ and regradable.</li><li>Client delivery is 422 within the contracted size.</li><li>A separate H.264 upload exists; ProRes is not uploaded.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Run a 60-second test with the gear you already own, measuring only "Archive in ProRes 422 HQ.". Record two numbers: what you need and what the gear actually gives.</p>



<figure class="article-photo" data-media-id="photo-tools-video-tech-vec1013-video-processor-audio-mixer" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-video-tech-vec1013-video-processor-audio-mixer-400.webp 640w, /assets/media/derived/photo-tools-video-tech-vec1013-video-processor-audio-mixer-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-video-tech-vec1013-video-processor-audio-mixer-800.webp" alt="Licensed stock context photo related to ProRes Export: Archive and Delivery (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: ProRes Export: Archive and Delivery. <span class="media-credit">Photo: Antonio Roberts from Birmingham, Britain · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-l" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-l-400.webp 640w, /assets/media/derived/photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-l-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-l-800.webp" alt="Licensed stock context photo related to ProRes Export: Archive and Delivery (not a test of this page)" width="1280" height="850" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: ProRes Export: Archive and Delivery. <span class="media-credit">Photo: Deni Williams from São Paulo, Brasil / Brazil · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Delivery Risk: From Master to Client Sign-Off](https://tvcn.org/en/article/deep-delivery-risk/) upstream, [Archive and Asset Reuse: Make the Next Film Faster](https://post.tvcn.org/en/article/archive-reuse/) downstream and [H.264 Export: Bitrate and Compatibility](https://tools.tvcn.org/en/article/export-h264/) sideways.

## References and further reading

- [S65] [ITU-T H.264](https://www.itu.int/rec/T-REC-H.264/en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "On set" section against H.264 codec standard, not platform upload rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261119000642/https://www.itu.int/rec/T-REC-H.264/en)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Do this" section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
<!-- SOURCES_END -->

