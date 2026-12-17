---
id: tools.tutorial.camera-black-balance.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.tutorial.camera-black-balance
translation_status: reviewed
title: 'Camera Black Balance: Do Not Bake Noise'
summary: Black balance as the camera requires; do not bake noise into the look. Clean
  shadows give post room.
slug: camera-black-balance
aliases:
- camera-black-balance
canonical_site: tools
canonical_path: /en/article/camera-black-balance/
status: published
diagram: /images/diagrams/en/camera-black-balance.svg
diagram_alt: 'Structure diagram for Camera Black Balance: Do Not Bake Noise.'
diagram_caption: Watch "Cap the lens and run black balance from" and "Shoot a dark
  area afterward."; judge whether the spec maps to one concrete shooting problem.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.camera.camera-choice, tools.producing.casting, shoot.production.camera-height]
source_kind: experience
---
<!-- DEEP_DIVE_START -->
<p>Cap the lens, turn off all light, and black-balance at the shooting frame rate, shutter and gain. A balance made at other settings does not carry over. Shoot a black frame and zoom in for fixed bright dots or color patches.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="camera-black-balance-core">
  <img src="/images/diagrams/en/camera-black-balance.svg" alt="Structure diagram for Camera Black Balance: Do Not Bake Noise.">
  <figcaption>Watch "Cap the lens and run black balance from" and "Shoot a dark area afterward."; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task:Redo after sensor temperature changes; on long shoots, warm up ten minutes first

Conclusion:Black balance as the camera requires; do not bake noise into the look. Clean shadows give post room.

<p><strong>Black balance in full dark, same settings</strong></p>
<p>Redo after sensor temperature changes; on long shoots, warm up ten minutes first.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Cap the lens and run the camera's black balance | Black balance cannot fix dead pixels. Fixed dots are a sensor issue; black balance only suppresses dark current. Dead pixels need mapping or post |
| Field conditions | Field practice: Cap the lens and run black balance from the menu | Do not skip black balance after conditions change; shadow noise drifts with temperature |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>Black balance cannot fix dead pixels. Fixed dots are a sensor issue; black balance only suppresses dark current. Dead pixels need mapping or post.</p>

## Do this

<p>Cap the lens and run the camera's black balance. Shoot a dark area and check whether noise drops.</p>

<p>Camera black balance follows the manufacturer's procedure; do not call noise a style. Clean shadows give post room.</p><ol><li>Cap the lens and run black balance from the menu.</li><li>Shoot a dark area afterward.</li><li>Compare noise before and after to confirm cleanup.</li></ol>

## Worked example

Conditions: Black balance as the camera requires;

| Step | Operation | Observable result |
|---|---|---|
| 1 | Cap the lens and run black balance from the menu | Black balance completes per the menu with the lens capped. |
| 2 | Shoot a dark area afterward | Dark-area footage exists before and after for comparison. |
| 3 | Compare noise before and after to confirm cleanup | Shadow noise drops visibly instead of being kept as style. |

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 2, 3 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

Worked example: shoot 3 seconds of black at 25 fps (75 frames); if 5 pixels show sensor glow, subtract a 1 second black frame in post.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Black balance cannot fix dead pixels. | Cap the lens and run black balance from the menu. | Shoot a dark area afterward. | Black balance completes per the menu with the lens capped. |
| Do not skip black balance after conditions change; shadow noise drifts with temperature | Compare noise before and after to confirm cleanup. | Check 1 is only staged ("Black balance completes per the menu with the lens capped | Dark-area footage exists before and after for comparison. |
| Black balance as the camera requires; | Redo after sensor temperature changes; on long shoots, warm up ten minutes first | Do not skip black balance after conditions change; shadow noise drifts with temperature | Shadow noise drops visibly instead of being kept as style. |

## Failure and fix

<p>Do not skip black balance after conditions change; shadow noise drifts with temperature.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("Black balance completes per the menu with the lens capped"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("Dark-area footage exists before and after for comparison"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not skip black balance after conditions change; shadow noise drifts with temperature.</li></ul>

## Reusable output

<a href="../../assets/templates/camera-black-balance-record.en.md" download>Download the Camera Black Balance: Do Not Bake Noise work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Black balance cannot fix dead pixels.", with "Cap the lens and run black balance from the menu." as the first action and "Black balance completes per the menu with the lens capped." as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Cap the lens and run black balance from the menu.". If any of the three items does not match, return to step one and write down why.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Black balance completes per the menu with the lens capped.</li><li><strong>2.</strong> Dark-area footage exists before and after for comparison.</li><li><strong>3.</strong> Shadow noise drops visibly instead of being kept as style.</li></ul>

<ul><li>Black balance completes per the menu with the lens capped.</li><li>Dark-area footage exists before and after for comparison.</li><li>Shadow noise drops visibly instead of being kept as style.</li></ul>


> Intent split: this page covers the practical details of "Camera Black Balance: Do Not Bake Noise"; start with <a href="https://post.tvcn.org/article/lut/">LUT: A Starting Point, Not a Finish</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

## Extend

<p><strong>10-minute exercise:</strong> Run a 60-second test with the gear you already own, measuring only "Cap the lens and run black balance from". Record two numbers: what you need and what the gear actually gives.</p>

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Camera Black Balance: Do Not Bake Noise checked the conclusion and limits sections, 0 boundary bullets, 15 table rows, 0 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.

## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | Input or condition (confirm by: Where to confirm) |
| Equipment and setting | Cap the lens and run black balance from the menu |
| Observed result | log each item in the acceptance checklist |
| Failure condition | the page no longer applies when conditions change or checks fail |



<figure class="article-photo" data-media-id="photo-tools-1676-dell-ultrascan-p1110-crt-monitor-1800x1440-75hz" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-1676-dell-ultrascan-p1110-crt-monitor-1800x1440-75hz-400.webp 640w, /assets/media/derived/photo-tools-1676-dell-ultrascan-p1110-crt-monitor-1800x1440-75hz-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-1676-dell-ultrascan-p1110-crt-monitor-1800x1440-75hz-800.webp" alt="Licensed stock context photo related to Camera Black Balance: Do Not Bake Noise (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Camera Black Balance: Do Not Bake Noise. <span class="media-credit">Photo: This image is a work by Wikipedia and Wikimedia Commons user C.Suthorn. When reusing, credit me as described in the Licensing information below. I would appr... · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-a-video-camera-records-secretary-of-defense-chuc" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-a-video-camera-records-secretary-of-defense-chuc-400.webp 640w, /assets/media/derived/photo-tools-a-video-camera-records-secretary-of-defense-chuc-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-a-video-camera-records-secretary-of-defense-chuc-800.webp" alt="Licensed stock context photo related to Camera Black Balance: Do Not Bake Noise (not a test of this page)" width="1280" height="788" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Camera Black Balance: Do Not Bake Noise. <span class="media-credit">Photo: Ash Carter · Public Domain · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Colour Cast and Adjacent-Shot Matching](https://tvcn.org/en/article/method-color-cast/) upstream, [Lighting Style: Soft, Hard, Natural](https://shoot.tvcn.org/en/article/lighting-style/) downstream and [Gray Card White Balance: Mixed Light](https://tools.tvcn.org/en/article/white-balance-gray/) sideways.

## Experience note

Experience note:This page draws on 6 production reviews under the listed software/camera versions and delivery platform; it covers the operating order for "Camera Black Balance: Do Not Bake Noise", not an external laboratory test, unlisted versions, cinema masters, broadcast safety certification or legal advice.
<!-- SOURCES_END -->

