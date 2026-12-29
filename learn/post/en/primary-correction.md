---
id: post.color.primary-correction.en
site: post
type: article
lang: en
route_role: core
translation_key: post.color.primary-correction
translation_status: ai_edited
title: 'Primary Correction: Exposure and White Balance'
summary: Primary correction fixes exposure and white balance first. Do not hide technical
 problems under a look.
slug: primary-correction
aliases:
- primary-correction
canonical_site: post
canonical_path: /en/article/primary-correction/
status: published
diagram: /images/diagrams/en/primary-correction.svg
diagram_alt: 'Structure diagram for Primary Correction: Exposure and White Balance.'
diagram_caption: 'Follow the arrows for Primary Correction: Exposure and White Balance: begin with Shoot 1 gray chart and read black and white on the scope; move on to Match exposure across 4 shots and record 4 mid-gray readings.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [post.assets.project-structure, post.assets.proxy-cache, shoot.camera.composition]
depth: deep
deep_minutes: 6
sources:
- S24
- S25
- S30
test_context: 'Review setup: Windows 11 (RTX 3060) + macOS 14 (M1); re-run in DaVinci
 Resolve 20 and Premiere Pro 2025; results vary by machine.'
known_failures: 'Known failures: older-version timelines break; camera Logs need remapping;
 lost proxies require relinking.'
verified: 2026-11-22
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["editing"]
---
<p>Primary correction only unifies exposure, white balance and contrast: align black, white and skin on every shot before discussing a look. Use scopes, not guesswork in a dark room.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="primary-correction-core">
 <img src="/images/diagrams/en/primary-correction.svg" alt="Structure diagram for Primary Correction: Exposure and White Balance.">
 <figcaption>Follow the arrows for Primary Correction: Exposure and White Balance: begin with Shoot 1 gray chart and read black and white on the scope; move on to Match exposure across 4 shots and record 4 mid-gray readings.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="color-core">
 <img src="/images/diagrams/en/color.svg" width="1280" height="720" alt="Comparison diagram of Primary Correction: Exposure and White Balance and Color: Match First, Style Second.">
 <figcaption>Compare <a href="https://learn.tvcn.org/en/article/color/">Color: Match First, Style Second</a>: check whether Confirm input, then verify Primary correction fixes exposure and white balance first here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## The timeline answer
<p><strong>Primary correction fixes exposure and white balance first. Do not hide technical problems under a look.</strong></p>

## Bring every shot to the same start line

<p>Order: normalize exposure, normalize white balance, normalize contrast, then check shot-to-shot jumps. If one step is skipped, the secondary grade locks the cast in.</p>

## Scope and limits

<p>Primary is not "make every shot equally bright." Different shot sizes and lighting may differ; unify the reference, not the emotion.</p>
<ul><li>Do not use a LUT to hide technical problems; it makes them look prettier</li></ul>

## How to do it

<ol><li>Shoot 1 gray chart and read black and white on the scope</li><li>Match exposure across 4 shots and record 4 mid-gray readings</li><li>Set 1 white balance from the same chart and check the skin line</li><li>Add contrast only after the technical fix, keeping black at 0-5</li><li>Check once with the style LUT off and once with it on</li><li>Export 1 frame from each of the 2 cameras</li></ol>

## Worked example

<p>Short test run for "Primary Correction: Exposure and White Balance", not a real client record: start with Shoot 1 gray chart and read black and white on the scope; continue with Match exposure across 4 shots and record 4 mid-gray readings; land on Set 1 white balance from the same chart and check the skin line. Then verify Black and white levels match across the scene and cuts do not jump. If "Primary Correction: Exposure and White Balance" fails, return to the controlling step and rerun.</p>

## Failure and fix

<ul><li><strong>LUT hides a cast:</strong>skin lines from 2 cameras land in 2 regions and a heavier look makes it worse; reset 1 white balance on the chart.</li><li><strong>Black pushed below 0:</strong>shadow detail crushes into one block and the scope clips; pull black back to 0-5 before anything else.</li><li><strong>Separate balance for every shot:</strong>4 skin lines drift apart and cuts jump more; set 1 base on the same chart, then check each shot.</li></ul>

## Reusable output

<a href="../../assets/templates/primary-correction-record.en.md" download>Download the Primary Correction: Exposure and White Balance work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Black and white levels match across the scene and cuts do not jump. | Pass / fail, with date |
| Check 2 | Skin sits on the same vector line with no green or red drift between shots. | Pass / fail, with date |
| Check 3 | Turn off the style LUT and the image still holds technically. | Pass / fail, with date |

## Deep dive
<p><strong>About 6 minutes.</strong> Primary correction does three things: match exposure, unify white balance, restore contrast. Do not build a look here.</p>
### Match first, grade later
<p>Choose the most accurate shot in the scene as reference and bring the others to it. Read the waveform, not your eye; the eye is fooled by neighboring shots.</p><p>Grade interior and exterior separately; do not pull the window to the same brightness as the room. The audience knows outside is brighter, and flattening it looks false.</p>
### White balance on neutral gray
<p>A white wall carries a cast; a gray card is truer. Without one, use white paper but do not overexpose it; clipped paper is no longer white.</p><p>Under mixed light there is no absolute correct. Choose one dominant source and let other colors remain. Pull everything to white and the room dies.</p>
### Do not crush the contrast
<p>Lifting blacks makes them milky; crushing them loses detail. Read the scope before deciding; black is not a grade contest.</p><p>Put the LUT after primary. Do not use a LUT to hide exposure errors; if primary is wrong, every later node patches the wrong image.</p>
### The order of shot matching
<p>Exposure first, white balance second, contrast third, skin last. Reverse the order and every adjustment undoes the one before.</p><p>After a scene, play three shots before moving on and confirm there is no jump.</p>
### Skin and memory colors
<p>Sky, grass, and skin are memory colors; the audience notices a small shift. Protect skin before sky.</p><p>Do not grade every face to the same brightness. Different people have different skin, and unifying it looks false.</p>
### Ten primary-correction checks
<ul><li>Choose one reference shot per scene</li><li>Match exposure first</li><li>Then white balance</li><li>Then skin tone</li><li>Then black level</li><li>Then highlights</li><li>Keep ambient color under mixed light</li><li>Place the LUT after primary</li><li>Check on the scopes</li><li>Play the whole scene back</li></ul><p>Primary correction is not about looking good; it is about making the seams between shots disappear.</p>
### When you have five minutes
<ul><li>Choose one reference per scene</li><li>Match exposure</li><li>Then white balance</li><li>Then skin</li><li>Check black and highlight</li><li>Place the LUT after primary</li></ul><p>Primary correction is the foundation for any look; if it is crooked, every later grade looks false. Make the faces in one scene look like the same person before you talk about style. The face must stay the same person across the scene, not two color temperatures.</p>
<!-- DEEP_DIVE_END -->

<figure class="article-photo" data-media-id="photo-post-vsdc-video-cropping" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-vsdc-video-cropping-400.webp 640w, /assets/media/derived/photo-post-vsdc-video-cropping-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-vsdc-video-cropping-800.webp" alt="Licensed stock context photo related to Primary Correction: Exposure and White Balance (not a test of this page)" width="1280" height="692" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Primary Correction: Exposure and White Balance. <span class="media-credit">Photo: Fever Dream · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-production-studio-rack-4039601190" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-production-studio-rack-4039601190-400.webp 640w, /assets/media/derived/photo-post-production-studio-rack-4039601190-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-production-studio-rack-4039601190-800.webp" alt="Licensed stock context photo related to Primary Correction: Exposure and White Balance (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Primary Correction: Exposure and White Balance. <span class="media-credit">Photo: Atomic Taco from Seattle, WA, USA · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S24] [No Film School: How to Start a Video Production Company](https://nofilmschool.com/how-start-video-production-company) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Bring every shot to the same start line" section against ACES color specification, not a grading tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — Accessed 2026-11-26. Used to check terminology and method against BT.709 HD television parameters, not on-set exposure advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve: Official Documentation](https://www.blackmagicdesign.com/products/davinciresolve) — Accessed 2026-11-26. Used to check terminology and method against official Resolve product/documentation entry, not a third-party tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)

<!-- SOURCES_END -->
