---
id: post.color.color-management.en
site: post
type: article
lang: en
route_role: core
translation_key: post.color.color-management
translation_status: reviewed
title: 'Color Management: Put the LUT in the Right Place'
summary: Color management is not applying a cinematic LUT. It answers what the source space is, what the monitor is, and what delivery needs, then puts the transform on the right node.
slug: color-management
aliases:
- color-management
canonical_site: post
canonical_path: /en/article/color-management/
status: published
diagram: /images/diagrams/en/color-management.svg
diagram_alt: Color-management node diagram
diagram_caption: 'Diagram: every arrow is a transform. Putting a look LUT before the input transform crushes every source together.'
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
related: [post.delivery.conform-online, post.editing.cutting-points, shoot.camera.composition]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="color-management-core">
  <img src="/images/diagrams/en/color-management.svg" alt="Color-management node diagram">
  <figcaption>Diagram: every arrow is a transform. Putting a look LUT before the input transform crushes every source together.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task:Follow the order and keep a checkable record at each step

Conclusion:Color management is not applying a cinematic LUT. It answers what the source space is, what the monitor is, and what delivery needs, then puts the transform on the right node.

<p><strong>Steps to run</strong></p>
1. Every source has a named input transform
2. Working, display, and delivery spaces are written separately
3. One creative LUT sits on the correct node
4. Monitor is calibrated; grey ramp and color chart pass
5. References are marked light or color
6. Handoff includes LUTs, node tree, and limits

Follow the order and keep a checkable record at each step. Stop at a failed step instead of covering it with a later explanation.

<p><strong>Separate the four spaces</strong></p>
<p>A film has at least four spaces: capture (S-Log3, LogC, RAW), working (ACES or DaVinci Wide Gamut), display (Rec.709, P3, HDR PQ), and delivery (platform Rec.709, HLG, PQ). Mix them and the LUT becomes a guess.</p><p>Match each source to the correct input transform: camera, gamut, gamma, matrix. If it is missing, shoot a grey card or color chart and build it manually; do not use a "close enough" LUT.</p>

<p><strong>Where the LUT goes: three nodes, no stacking</strong></p>
<p>The input transform creates the working space; the creative LUT sits inside it; the display transform sits before the monitor; the delivery transform sits before output. A common error is putting a Rec.709 look LUT on Log footage, then another display LUT, crushing highlights twice.</p><p>Each LUT answers one question: transform, look, or calibration. If it cannot answer, do not stack it. Name nodes input/look/display/delivery so the next artist can read the tree.</p>

<p><strong>Monitor and calibration: trust the screen before the eye</strong></p>
<p>Calibrate the monitor before grading: white point, gamma, gamut, luminance. Without calibration, every decision is true on this screen and false elsewhere. Check black, white, and skin with a grey ramp and color chart.</p><p>Do not judge on an office monitor; its contrast and gamut flatten shadows. Client review must use the same display transform, or "the client sees it differently" is usually a different screen, not a bad grade.</p>

<p><strong>Handoff: deliver LUT, node tree, and references together</strong></p>
<p>The handoff includes project file, LUTs, input-transform notes, display-transform notes, reference frames, and a limit list. Sending one LUT without its position is sending nothing.</p><p>Mark each reference "light" or "color": light means direction, softness, ratio; color means white point, skin, saturation. Mixed references make the colorist guess.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Confirm gear, scene and accepta… | This page solves one concrete problem and does not replace other pages |
| Field conditions | Field practice: Every source has a named input transform | Conclusions may fail when conditions change |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Do this

Every source has a named input transform

## Worked example

Case: 3 different cameras shoot one interview as LogC, S-Log3 and Rec.709. Give each camera its own input transform, bring all 3 into 1 working color space, and set one calibrated monitor to Rec.709 display. Put the same gray card and skin tones side by side; if the 3 cameras disagree, return to the input transforms instead of stacking a look LUT over the mismatch.

Recheck: 3 input transforms, 1 working space, 1 display space. Walk the node chain in order: any source that skips its input transform will shift color on the final monitor.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Three cameras shot one interview but skin tones do not match | Name each camera's input transform before unifying the working space | Working, display, and delivery spaces are written separately | Every source has a named input transform and cuts hold color. |
| A style LUT sits on Log footage and highlights are crushed twice | Keep one creative LUT on the correct node | A three-camera interview used three camera models and one film LUT on all sources | With the style LUT off, the image still holds and highlights are processed once. |
| The client says the picture is off but the screen is untested | Check on a calibrated monitor with grey and colour charts | The fix is per-camera input transforms into one working space, then one creative LUT | Greyscale and skin pass under the same display transform. |

## Failure and fix

<p>A three-camera interview used three camera models and one "film LUT" on all sources. A went green in skin, B went grey in highlights, C went red in shadows. The colorist blamed the lighting until realizing the input transforms were never separated.</p><p>The fix is per-camera input transforms into one working space, then one creative LUT. Multicam starts with correct transforms, not "looks the same."</p>

## Reusable output

<a href="../../assets/templates/color-management-record.en.md" download>Download the Color Management: Put the LUT in the Right Place work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<figure data-media-id="post-color-management-deep-check">
  <img src="/images/diagrams/en/post-color-management-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Three cameras shot one interview but skin tones do not match", with "Name each camera's input transform before unifying the working space" as the first action and "Every source has a named input transform and cuts hold color." as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Every source has a named input transform." and note the date, conditions and observed result while running "Every source has a named input transform.". If any of the three items does not match, return to step one and write down why.

## Check

<p>Low: input-transform cleanup and one display calibration, ¥2,000–6,000. Mid: full color management, node tree, handoff pack, ¥6,000–20,000. High: ACES pipeline, dual HDR versions, on-set DIT, ¥20,000–60,000+.</p>

<ul><li>Every source has a named input transform.</li><li>Working, display, and delivery spaces are written separately.</li><li>One creative LUT sits on the correct node.</li><li>Monitor is calibrated; grey ramp and color chart pass.</li><li>References are marked light or color.</li><li>Handoff includes LUTs, node tree, and limits.</li></ul>



<figure class="article-photo" data-media-id="photo-post-lrt-broadcast-museum" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-lrt-broadcast-museum-400.webp 640w, /assets/media/derived/photo-post-lrt-broadcast-museum-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-lrt-broadcast-museum-800.webp" alt="Licensed stock context photo related to Color Management: Put the LUT in the Right Place (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Color Management: Put the LUT in the Right Place. <span class="media-credit">Photo: Erwin Verbruggen · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-video-editor-011" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-video-editor-011-400.webp 640w, /assets/media/derived/photo-post-video-editor-011-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-video-editor-011-800.webp" alt="Licensed stock context photo related to Color Management: Put the LUT in the Right Place (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Color Management: Put the LUT in the Right Place. <span class="media-credit">Photo: Amuzujoe · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Image history: 1839, 1895, photography](https://context.tvcn.org/en/article/deep-image-history/) upstream, [Log Footage: Shoot for the Grade](https://shoot.tvcn.org/en/article/log-footage/) downstream and [LUT: A Starting Point, Not a Finish](https://post.tvcn.org/en/article/lut/) sideways.

## References and further reading

- [S24] [ACESCentral: ACES](https://acescentral.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Separate the four spaces" section against ACES color specification, not a grading tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210132759/https://acescentral.com/)
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Where the LUT goes: three nodes, no stacking" section against BT.709 HD television parameters, not on-set exposure advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve: Official Documentation](https://www.blackmagicdesign.com/products/davinciresolve) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Handoff: deliver LUT, node tree, and references together" section against official Resolve product/documentation entry, not a third-party tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)
<!-- SOURCES_END -->

