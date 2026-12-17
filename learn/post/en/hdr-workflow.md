---
id: post.color.hdr-workflow.en
site: post
type: article
lang: en
route_role: core
translation_key: post.color.hdr-workflow
translation_status: reviewed
title: 'HDR End to End: Do Not Just Brighten at the End'
summary: HDR is not brightening SDR. It preserves one luminance relationship from capture through monitoring, grading, and delivery. Guess in SDR at any stage and the result is bright but flat.
slug: hdr-workflow
aliases:
- hdr-workflow
canonical_site: post
canonical_path: /en/article/hdr-workflow/
status: published
diagram: /images/diagrams/en/hdr-workflow.svg
diagram_alt: HDR end-to-end workflow diagram
diagram_caption: 'Diagram: every HDR stage needs a luminance anchor. Brightening the master at the end destroys highlights and skin together.'
difficulty: intermediate
stage: handbook
format: workflow
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S24
- S25
- S30
test_context: 'Review setup: Windows 11 (RTX 3060) + macOS 14 (M1); re-run in DaVinci Resolve 20 and Premiere Pro 2025; results vary by machine.'
known_failures: 'Known failures: older-version timelines break; camera Logs need remapping; lost proxies require relinking.'
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [post.vfx.keying, post.sound.loudness, shoot.camera.composition]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="hdr-workflow-core">
  <img src="/images/diagrams/en/hdr-workflow.svg" alt="HDR end-to-end workflow diagram">
  <figcaption>Diagram: every HDR stage needs a luminance anchor. Brightening the master at the end destroys highlights and skin together.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task:Follow the order and keep a checkable record at each step

Conclusion:HDR is not brightening SDR. It preserves one luminance relationship from capture through monitoring, grading, and delivery. Guess in SDR at any stage and the result is bright but flat.

<p><strong>Steps to run</strong></p>
1. Platform and HDR standard are written down
2. Highlights are protected; grey and white cards exist per scene
3. HDR grade sets white point before highlight roll-off
4. SDR trim happens after the HDR master is locked
5. HDR and SDR subtitles are checked separately
6. QC runs on three viewing devices

Follow the order and keep a checkable record at each step. Stop at a failed step instead of covering it with a later explanation.

<p><strong>First decision: does this film need HDR</strong></p>
<p>HDR usually needs usable highlight detail: windows, neon, fire, metal reflections, plus a platform that supports HDR. A film with no highlight information, watched mostly on a phone, often just gets brighter midtones.</p><p>Ask delivery first: PQ or HLG, is an SDR version required, which standard for the master. If you cannot answer, do not grade HDR first; the SDR trim will cost another pass.</p>

<p><strong>Capture and monitoring: protect highlights before brightness</strong></p>
<p>Shoot Log or RAW and expose to protect highlights; do not crush white to make the monitor look like SDR. On-set monitors can load an HDR transform LUT, but that LUT is for framing and exposure, not the final grade.</p><p>Anchor with an 18% grey card and a white card: grey sets midtones, white sets headroom. Shoot both at every scene change so post knows where each section starts.</p>

<p><strong>Grade: HDR first, then the SDR trim</strong></p>
<p>Set the HDR white point first: SDR white is not 100% in HDR and usually sits lower; then shape the highlight roll-off so windows and lamps have layers instead of clipping. Read skin on scopes, not by "brightness."</p><p>Lock the HDR master, then trim SDR: do not just compress the curve. Check midtone relationships per scene, then lift highlights separately. SDR is not a smaller HDR; it needs its own contrast judgment.</p>

<p><strong>Delivery: platform, master, captions, and QC</strong></p>
<p>Write a delivery sheet: PQ or HLG for HDR, what peak, Rec.709 for SDR, subtitle luminance, platform transcode rules. Do not use 100% white for HDR subtitles; they glare in dark scenes. Check SDR subtitles separately.</p><p>QC at least three times: HDR reference monitor, SDR reference monitor, and a normal phone. Each pass checks clipped highlights, skin shift, shadow detail, and subtitle readability.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Confirm gear, scene and accepta… | This page solves one concrete problem and does not replace other pages |
| Field conditions | Field practice: Platform and HDR standard are written down | Conclusions may fail when conditions change |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Do this

Platform and HDR standard are written down

## Worked example

Case: a night scene delivers both HDR10 and SDR. Preserve 2 stops of window highlights when shooting. Grade the HDR master against a PQ 1000-nit anchor: white card peaks at 1000 nits and black sits near 0 nits. Derive the SDR 100-nit version from that same master. Check neon and skin: HDR highlights keep detail and faces are not overbright; SDR must not clip to white.

Recheck: 2 stops of highlight, HDR at 1000 nits, SDR at 100 nits. Compare both deliverables against the same anchor; if midtones get noticeably brighter or highlights clip, return to the master.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| The platform wants HDR but the source was shot for SDR with blown windows | Confirm the capture kept highlight information | Highlights are protected; grey and white cards exist per scene | Highlight areas still hold detail and charts can be checked. |
| After lifting and adding contrast, neon has no colour and the sky has no layers | Set the white point before highlight roll-off | A city night piece was shot for SDR with blown windows, then brightened and contrasted and called HDR | Highlights roll off smoothly after the white point is fixed. |
| An HDR label cannot hide a capture limit | Write down the platform and HDR standard before choosing a version | The only fix is the source: no highlight information means no HDR | After transcode the HDR version differs visibly from the SDR version. |

## Failure and fix

<p>A city night piece was shot for SDR with blown windows, then brightened and contrasted and called HDR. Neon had no color, the sky had no layers, and faces were too bright. After platform transcode, highlights clipped and HDR looked like SDR.</p><p>The only fix is the source: no highlight information means no HDR. Re-shoot the windows or make the best SDR contrast; do not hide capture limits behind an HDR label.</p>

## Reusable output

<a href="../../assets/templates/hdr-workflow-record.en.md" download>Download the HDR End to End: Do Not Just Brighten at the End work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<figure data-media-id="post-hdr-workflow-deep-check">
  <img src="/images/diagrams/en/post-hdr-workflow-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "The platform wants HDR but the source was shot for SDR with blown windows", with "Confirm the capture kept highlight information" as the first action and "Highlight areas still hold detail and charts can be checked." as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Platform and HDR standard are written down." and note the date, conditions and observed result while running "Platform and HDR standard are written down.". If any of the three items does not match, return to step one and write down why.

## Check

<p>Low: borrowed HDR monitor, one HDR grade, one SDR trim, ¥5,000–15,000. Mid: HDR suite for two to three days, SDR version, QC, ¥15,000–40,000. High: multi-platform delivery, Dolby Vision/HLG dual masters, ¥40,000–100,000+.</p>

<ul><li>Platform and HDR standard are written down.</li><li>Highlights are protected; grey and white cards exist per scene.</li><li>HDR grade sets white point before highlight roll-off.</li><li>SDR trim happens after the HDR master is locked.</li><li>HDR and SDR subtitles are checked separately.</li><li>QC runs on three viewing devices.</li></ul>



<figure class="article-photo" data-media-id="photo-post-gooi-vecht-studio-audio-1-control-room-with-nuendo-6" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-gooi-vecht-studio-audio-1-control-room-with-nuendo-6-400.webp 640w, /assets/media/derived/photo-post-gooi-vecht-studio-audio-1-control-room-with-nuendo-6-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-gooi-vecht-studio-audio-1-control-room-with-nuendo-6-800.webp" alt="Licensed stock context photo related to HDR End to End: Do Not Just Brighten at the End (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: HDR End to End: Do Not Just Brighten at the End. <span class="media-credit">Photo: Marco Raaphorst from The Hague, The Netherlands · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-uni-color-14352551000" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-uni-color-14352551000-400.webp 640w, /assets/media/derived/photo-post-uni-color-14352551000-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-uni-color-14352551000-800.webp" alt="Licensed stock context photo related to HDR End to End: Do Not Just Brighten at the End (not a test of this page)" width="1280" height="959" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: HDR End to End: Do Not Just Brighten at the End. <span class="media-credit">Photo: Tamaki Sono · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Contract Scope: Price the "One More Revision" Before It Happens](https://context.tvcn.org/en/article/contract-scope/) upstream, [Multicam and Live: Lock Timecode, Return, and Recording First](https://shoot.tvcn.org/en/article/multicam-live/) downstream and [Master delivery: master, QC, platform](https://post.tvcn.org/en/article/deep-master-delivery/) sideways.

## References and further reading

- [S24] [ACESCentral: ACES](https://acescentral.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "First decision: does this film need HDR" section against ACES color specification, not a grading tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210132759/https://acescentral.com/)
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Grade: HDR first, then the SDR trim" section against BT.709 HD television parameters, not on-set exposure advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve: Official Documentation](https://www.blackmagicdesign.com/products/davinciresolve) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Delivery: platform, master, captions, and QC" section against official Resolve product/documentation entry, not a third-party tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)
<!-- SOURCES_END -->

