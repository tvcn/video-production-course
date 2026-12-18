---
id: post.color.hdr.en
site: post
type: article
lang: en
route_role: core
translation_key: post.color.hdr
translation_status: reviewed
title: 'HDR: You Need HDR on Set and in the Room'
summary: HDR is not a brighter SDR; capture, monitoring, and delivery must all support
  it.
slug: hdr
aliases:
- hdr
canonical_site: post
canonical_path: /en/article/hdr/
status: published
diagram: /images/diagrams/en/hdr.svg
diagram_alt: 'Structure diagram for HDR: You Need HDR on Set and in.'
diagram_caption: Watch "Confirm the monitor supports HDR and the footage" and "Make
  a separate pass for HDR10 or HLG"; judge whether removing one shot makes the scene
  faster rather than muddier.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.color.hdr-workflow, post.vfx.keying, shoot.camera.composition]
source_kind: sourced
sources:
- S24
- S25
- S30
- S26
---

<p>Test HDR on the actual set: lock exposure on a 400-nit monitor, record a 10-second highlight check, and keep the SDR delivery file as backup.</p>
<!-- DEEP_DIVE_START -->
<p>HDR is not lifting shadows infinitely; it preserves information from window to dark corner. Expose so highlights just avoid clipping, confirmed with false color or waveform; leave noise room in shadows and decide later how far to push.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="hdr-core">
  <img src="/images/diagrams/en/hdr.svg" alt="Structure diagram for HDR: You Need HDR on Set and in.">
  <figcaption>Watch "Confirm the monitor supports HDR and the footage" and "Make a separate pass for HDR10 or HLG"; judge whether removing one shot makes the scene faster rather than muddier.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-hdr-deep-check">
  <img src="/images/diagrams/en/post-hdr-check-en.svg" width="1280" height="720" alt="HDR: You Need HDR on Set and in the Room three-step field check diagram">
  <figcaption>Compare these three checks before starting: Confirm the monitor supports HDR and the…; Make a separate pass for HDR10 or HLG delivery. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Check on the target display before delivery: an HDR master can look gray on a normal screen

Conclusion:HDR is not a brighter SDR; capture, monitoring, and delivery must all support it.

<p><strong>HDR protects highlights before brightness</strong></p>
<p>Check on the target display before delivery: an HDR master can look gray on a normal screen. Make a separate SDR version; do not post one master everywhere.</p>

<p><strong>HDR needs a monitor before it needs a delivery spec</strong></p>
<p>Grading HDR without an HDR monitor is grading blind. Confirm the chain: camera log → HDR monitor → PQ/HLG delivery. If any link is SDR, you are guessing.</p>
<ol><li>Set monitor luminance to the delivery standard, not the TV's "vivid" mode; keep room light low.</li><li>Grade highlights in PQ first, then make the SDR trim. Do not reverse-engineer HDR from SDR.</li><li>Watch the SDR version on a normal TV before delivery; highlights should not glare and shadows should not crush.</li></ol>
<p>Acceptance: both HDR and SDR versions, skin consistent and highlights detailed. If only one works, the conversion is not reversible.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Confirm the monitor supports HDR and the footage is 10-bit Log | HDR is not a look filter. Without an HDR display and correct metadata, the audience may see worse than SDR. Confirm the delivery chain before shooting |
| Field conditions | Field practice: Set monitor luminance to the delivery standard, not the TV's "vivid" mode | Do not call a lifted SDR image HDR; the highlights are fake and shadows carry no information |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>HDR is not a look filter. Without an HDR display and correct metadata, the audience may see worse than SDR. Confirm the delivery chain before shooting.</p>

## Do this

<p>Confirm the monitor supports HDR and the footage is 10-bit Log. Deliver HDR10 or HLG as its own pass; do not stretch an SDR grade.</p>

<p>HDR is not a brightened SDR image; capture, monitoring, and delivery must all support HDR.</p><ol><li>Confirm the monitor supports HDR and the footage is 10-bit Log.</li><li>Make a separate pass for HDR10 or HLG delivery.</li><li>Do not lift an SDR version; preserve HDR highlights and shadows.</li></ol>

## Worked example

Conditions: HDR is not a brighter SDR;

| Step | Operation | Observable result |
|---|---|---|
| 1 | Set monitor luminance to the delivery standard, not the TV's "vivid" mode; keep room light low | Footage is 10-bit Log and the monitoring chain truly supports HDR |
| 2 | Grade highlights in PQ first, then make the SDR trim. Do not reverse-engineer HDR from SDR | The HDR pass is separate, not an SDR lift. |
| 3 | Watch the SDR version on a normal TV before delivery; highlights should not glare and shadows should not crush | Watch both HDR and SDR versions; each holds its own highlights and shadows |

Recompute: shoot 10-bit Log, build HDR10 and HLG as 2 separate versions, keep the SDR 1 version unboosted, and pass only after 1 review of each of the 2 versions shows highlights and shadows both holding.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| HDR is not a look filter. | Confirm the monitor supports HDR and the footage is 10-bit Log | Make a separate pass for HDR10 or HLG delivery. | Footage is 10-bit Log and the monitoring chain truly supports HDR |
| Do not call a lifted SDR image HDR; the highlights are fake and shadows carry no information | Do not lift an SDR version; preserve HDR highlights and shadows | Check 1 is only staged ("Footage is 10-bit Log and the monitoring chain truly supports HDR | The HDR pass is separate, not an SDR lift. |
| HDR is not a brighter SDR; | Check on the target display before delivery: an HDR master can look gray on a normal screen | Do not call a lifted SDR image HDR; the highlights are fake and shadows carry no information | Watch both HDR and SDR versions; each holds its own highlights and shadows |

## Failure and fix

<p>Do not call a lifted SDR image HDR; the highlights are fake and shadows carry no information.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("Footage is 10-bit Log and the monitoring chain truly supports HDR"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("The HDR pass is separate, not an SDR lift"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not call a lifted SDR image HDR; the highlights are fake and shadows carry no information.</li></ul>

## Reusable output

<a href="../../assets/templates/hdr-record.en.md" download>Download the HDR: You Need HDR on Set and in the Room work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "HDR is not a look filter.", with "Confirm the monitor supports HDR and the footage is 10-bit Log" as the first action and "Footage is 10-bit Log and the monitoring chain truly supports HDR" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Confirm the monitor supports HDR and the footage is 10-bit Log.". If any of the three items does not match, return to step one and write down why.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Footage is 10-bit Log and the monitoring chain truly supports HDR.</li><li><strong>2.</strong> The HDR pass is separate, not an SDR lift.</li><li><strong>3.</strong> Watch both HDR and SDR versions; each holds its own highlights and shadows.</li></ul>

<ul><li>Footage is 10-bit Log and the monitoring chain truly supports HDR.</li><li>The HDR pass is separate, not an SDR lift.</li><li>Watch both HDR and SDR versions; each holds its own highlights and shadows.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Take 30 seconds of footage and make an A/B, changing only "Confirm the monitor supports HDR and the footage". Note one timecode and one difference before keeping it.</p>



<figure class="article-photo" data-media-id="photo-post-video-production-workers-in-studio-studying-bank-of" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-video-production-workers-in-studio-studying-bank-of-400.webp 640w, /assets/media/derived/photo-post-video-production-workers-in-studio-studying-bank-of-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-video-production-workers-in-studio-studying-bank-of-800.webp" alt="Licensed stock context photo related to HDR: You Need HDR on Set and in the Room (not a test of this page)" width="1280" height="867" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: HDR: You Need HDR on Set and in the Room. <span class="media-credit">Photo: Ryan Hagerty · Public Domain · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-general-cargo-ship-che-imo-9375290-maneuvering-a" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-general-cargo-ship-che-imo-9375290-maneuvering-a-400.webp 640w, /assets/media/derived/photo-post-general-cargo-ship-che-imo-9375290-maneuvering-a-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-general-cargo-ship-che-imo-9375290-maneuvering-a-800.webp" alt="Licensed stock context photo related to HDR: You Need HDR on Set and in the Room (not a test of this page)" width="1280" height="640" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: HDR: You Need HDR on Set and in the Room. <span class="media-credit">Photo: DmitTrix · CC BY 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Data Security: Client Privacy and Leaks](https://context.tvcn.org/en/article/data-security/) upstream, [Live chain: wireless, monitoring, timecode](https://tools.tvcn.org/en/article/deep-live-stream-chain/) downstream and [LUT: A Starting Point, Not a Finish](https://post.tvcn.org/en/article/lut/) sideways.

## References and further reading

- [S24] [ACESCentral: ACES](https://acescentral.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "HDR protects highlights before brightness" section against ACES color specification, not a grading tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210132759/https://acescentral.com/)
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "HDR needs a monitor before it needs a delivery spec" section against BT.709 HD television parameters, not on-set exposure advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve: Official Documentation](https://www.blackmagicdesign.com/products/davinciresolve) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Limits" section against official Resolve product/documentation entry, not a third-party tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)
<!-- SOURCES_END -->

