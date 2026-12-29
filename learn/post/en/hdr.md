---
id: post.color.hdr.en
site: post
type: article
lang: en
route_role: core
translation_key: post.color.hdr
translation_status: ai_edited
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
diagram_caption: 'Follow the arrows for HDR: You Need HDR on Set and in the Room: begin with Confirm the monitor supports HDR and the footage is 10-bit Log; move on to Make a separate pass for HDR10 or HLG delivery.'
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
content_type: practical-guide
formats: []
stages: ["editing"]
---
<p>Test HDR on the actual set: lock exposure on a 400-nit monitor, record a 10-second highlight check, and keep the SDR delivery file as backup.</p>
<p>HDR is not lifting shadows infinitely; it preserves information from window to dark corner. Expose so highlights just avoid clipping, confirmed with false color or waveform; leave noise room in shadows and decide later how far to push.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="hdr-core">
 <img src="/images/diagrams/en/hdr.svg" alt="Structure diagram for HDR: You Need HDR on Set and in.">
 <figcaption>Follow the arrows for HDR: You Need HDR on Set and in the Room: begin with Confirm the monitor supports HDR and the footage is 10-bit Log; move on to Make a separate pass for HDR10 or HLG delivery.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-hdr-deep-check">
 <img src="/images/diagrams/en/post-hdr-check-en.svg" width="1280" height="720" alt="HDR: You Need HDR on Set and in the Room three-step field check diagram">
</figure>

## The finishing answer
<p><strong>HDR is not a brighter SDR; capture, monitoring, and delivery must all support it.</strong></p>

## HDR protects highlights before brightness

<p>Check on the target display before delivery: an HDR master can look gray on a normal screen. Make a separate SDR version; do not post one master everywhere.</p>

<p><strong>HDR needs a monitor before it needs a delivery spec</strong></p>
<p>Grading HDR without an HDR monitor is grading blind. Confirm the chain: camera log → HDR monitor → PQ/HLG delivery. If any link is SDR, you are guessing.</p>
<ol><li>Set monitor luminance to the delivery standard, not the TV's "vivid" mode; keep room light low.</li><li>Grade highlights in PQ first, then make the SDR trim. Do not reverse-engineer HDR from SDR.</li><li>Watch the SDR version on a normal TV before delivery; highlights should not glare and shadows should not crush.</li></ol>
<p>Acceptance: both HDR and SDR versions, skin consistent and highlights detailed. If only one works, the conversion is not reversible.</p>

## Scope and limits

<p>HDR is not a look filter. Without an HDR display and correct metadata, the audience may see worse than SDR. Confirm the delivery chain before shooting.</p>
<ul><li>Do not call a lifted SDR image HDR; the highlights are fake and shadows carry no information</li></ul>

## How to do it

<ol><li>Confirm the monitor supports HDR and the footage is 10-bit Log.</li><li>Make a separate pass for HDR10 or HLG delivery.</li><li>Do not lift an SDR version; preserve HDR highlights and shadows.</li></ol>

## Worked example

<p>A hypothetical run for "HDR: You Need HDR on Set and in the Room" (teaching sample, not a client case): Step 1, Confirm the monitor supports HDR and the footage is 10-bit Log. Step 2, Make a separate pass for HDR10 or HLG delivery. Step 3, Do not lift an SDR version; preserve HDR highlights and shadows. Then check the result: Footage is 10-bit Log and the monitoring chain truly supports HDR. If "HDR: You Need HDR on Set and in the Room" fails, rework the matching step before delivery.</p>

## Reusable output

<a href="../../assets/templates/hdr-record.en.md" download>Download the HDR: You Need HDR on Set and in the Room work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Footage is 10-bit Log and the monitoring chain truly supports HDR. | Pass / fail, with date |
| Check 2 | The HDR pass is separate, not an SDR lift. | Pass / fail, with date |
| Check 3 | Watch both HDR and SDR versions; each holds its own highlights and shadows. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S24] [No Film School: How to Start a Video Production Company](https://nofilmschool.com/how-start-video-production-company) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "HDR protects highlights before brightness" section against ACES color specification, not a grading tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "HDR needs a monitor before it needs a delivery spec" section against BT.709 HD television parameters, not on-set exposure advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve: Official Documentation](https://www.blackmagicdesign.com/products/davinciresolve) — Accessed 2026-11-26. Used to check terminology and method against official Resolve product/documentation entry, not a third-party tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)

<!-- SOURCES_END -->
