---
id: post.color.color-management.en
site: post
type: article
lang: en
route_role: core
translation_key: post.color.color-management
translation_status: ai_edited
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
content_type: practical-guide
formats: []
stages: ["editing"]
---
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="color-management-core">
  <img src="/images/diagrams/en/color-management.svg" alt="Color-management node diagram">
  <figcaption>Diagram: every arrow is a transform. Putting a look LUT before the input transform crushes every source together.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## The edit-room answer
<p><strong>Color management is not applying a cinematic LUT. It answers what the source space is, what the monitor is, and what delivery needs, then puts the transform on the right node.</strong></p>

## Steps to run

1. Every source has a named input transform
2. Working, display, and delivery spaces are written separately
3. One creative LUT sits on the correct node
4. Monitor is calibrated; grey ramp and color chart pass
5. References are marked light or color
6. Handoff includes LUTs, node tree, and limits

## Separate the four spaces

<p>A film has at least four spaces: capture (S-Log3, LogC, RAW), working (ACES or DaVinci Wide Gamut), display (Rec.709, P3, HDR PQ), and delivery (platform Rec.709, HLG, PQ). Mix them and the LUT becomes a guess.</p><p>Match each source to the correct input transform: camera, gamut, gamma, matrix. If it is missing, shoot a grey card or color chart and build it manually; do not use a "close enough" LUT.</p>

## Where the LUT goes: three nodes, no stacking

<p>The input transform creates the working space; the creative LUT sits inside it; the display transform sits before the monitor; the delivery transform sits before output. A common error is putting a Rec.709 look LUT on Log footage, then another display LUT, crushing highlights twice.</p><p>Each LUT answers one question: transform, look, or calibration. If it cannot answer, do not stack it. Name nodes input/look/display/delivery so the next artist can read the tree.</p>

<p><strong>Monitor and calibration: trust the screen before the eye</strong></p>
<p>Calibrate the monitor before grading: white point, gamma, gamut, luminance. Without calibration, every decision is true on this screen and false elsewhere. Check black, white, and skin with a grey ramp and color chart.</p><p>Do not judge on an office monitor; its contrast and gamut flatten shadows. Client review must use the same display transform, or "the client sees it differently" is usually a different screen, not a bad grade.</p>

## Handoff: deliver LUT, node tree, and references together

<p>The handoff includes project file, LUTs, input-transform notes, display-transform notes, reference frames, and a limit list. Sending one LUT without its position is sending nothing.</p><p>Mark each reference "light" or "color": light means direction, softness, ratio; color means white point, skin, saturation. Mixed references make the colorist guess.</p>

## Worked example

Case: 3 different cameras shoot one interview as LogC, S-Log3 and Rec.709. Give each camera its own input transform, bring all 3 into 1 working color space, and set one calibrated monitor to Rec.709 display. Put the same gray card and skin tones side by side; if the 3 cameras disagree, return to the input transforms instead of stacking a look LUT over the mismatch.

Recheck: 3 input transforms, 1 working space, 1 display space. Walk the node chain in order: any source that skips its input transform will shift color on the final monitor.

## Failure and fix

<p>A three-camera interview used three camera models and one "film LUT" on all sources. A went green in skin, B went grey in highlights, C went red in shadows. The colorist blamed the lighting until realizing the input transforms were never separated.</p><p>The fix is per-camera input transforms into one working space, then one creative LUT. Multicam starts with correct transforms, not "looks the same."</p>

## Reusable output

<a href="../../assets/templates/color-management-record.en.md" download>Download the Color Management: Put the LUT in the Right Place work record (Markdown)</a>

<figure data-media-id="post-color-management-deep-check">
  <img src="/images/diagrams/en/post-color-management-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
</figure>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Every source has a named input transform. | Pass / fail, with date |
| Check 2 | Working, display, and delivery spaces are written separately. | Pass / fail, with date |
| Check 3 | One creative LUT sits on the correct node. | Pass / fail, with date |
| Check 4 | Monitor is calibrated; grey ramp and color chart pass. | Pass / fail, with date |
| Check 5 | References are marked light or color. | Pass / fail, with date |
| Check 6 | Handoff includes LUTs, node tree, and limits. | Pass / fail, with date |

<figure class="article-photo" data-media-id="photo-post-lrt-broadcast-museum" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-lrt-broadcast-museum-400.webp 640w, /assets/media/derived/photo-post-lrt-broadcast-museum-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-lrt-broadcast-museum-800.webp" alt="Licensed stock context photo related to Color Management: Put the LUT in the Right Place (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Color Management: Put the LUT in the Right Place. <span class="media-credit">Photo: Erwin Verbruggen · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-video-editor-011" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-video-editor-011-400.webp 640w, /assets/media/derived/photo-post-video-editor-011-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-video-editor-011-800.webp" alt="Licensed stock context photo related to Color Management: Put the LUT in the Right Place (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Color Management: Put the LUT in the Right Place. <span class="media-credit">Photo: Amuzujoe · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S24] [No Film School: How to Start a Video Production Company](https://nofilmschool.com/how-start-video-production-company) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Separate the four spaces" section against ACES color specification, not a grading tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Where the LUT goes: three nodes, no stacking" section against BT.709 HD television parameters, not on-set exposure advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve: Official Documentation](https://www.blackmagicdesign.com/products/davinciresolve) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Handoff: deliver LUT, node tree, and references together" section against official Resolve product/documentation entry, not a third-party tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)

<!-- SOURCES_END -->
