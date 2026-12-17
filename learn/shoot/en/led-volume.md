---
id: shoot.virtual-production.led-volume.en
site: shoot
type: article
lang: en
route_role: core
translation_key: shoot.virtual-production.led-volume
translation_status: reviewed
title: 'LED Volume: Track First, Light Second'
summary: In LED volume work, lock tracking before lighting. If tracking drifts, no
  background will stick.
slug: led-volume
aliases:
- led-volume
canonical_site: shoot
canonical_path: /en/article/led-volume/
status: published
diagram: /images/diagrams/en/led-volume.svg
diagram_alt: 'Structure diagram for LED Volume: Track First, Light Second.'
diagram_caption: Watch "Shoot a pan and a push-in to check" and "Match the on-set
  light direction to the background"; judge whether highlights, skin and sound survive
  together.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Shoot Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [shoot.camera.lens-distance, shoot.lighting.lighting-style, post.color.color]
source_kind: sourced
sources:
- S31
- S52
- S52
---
<!-- DEEP_DIVE_START -->
<p>LED volume work starts with tracking, then light. If tracking drifts, a beautiful background will not stick.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="led-volume-core">
  <img src="/images/diagrams/en/led-volume.svg" alt="Structure diagram for LED Volume: Track First, Light Second.">
  <figcaption>Watch "Shoot a pan and a push-in to check" and "Match the on-set light direction to the background"; judge whether highlights, skin and sound survive together.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="shoot-led-volume-deep-check">
  <img src="/images/diagrams/en/shoot-led-volume-check-en.svg" width="1280" height="720" alt="LED Volume: Track First, Light Second three-step field check diagram">
  <figcaption>Compare these three checks before starting: Shoot a pan and a push-in to check background…; Match the on-set light direction to the…. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Match the LED wall refresh to the camera shutter before judging the image

Conclusion:In LED volume work, lock tracking before lighting. If tracking drifts, no background will stick.

<p><strong>Boot order and tracking</strong></p>
<p>Match the LED wall refresh to the camera shutter before judging the image. At 24p/25p, 1/50 or 1/60 is common. If scan lines appear, change shutter or wall refresh first, not the grade.</p><ol><li>Run a pan, a push-in and a half-circle around the subject with a tracking chart; watch the background edge for lag.</li><li>Put tracking latency, genlock and lens-distortion calibration on the boot checklist. Recalibrate after a lens change.</li><li>Shoot a test with no subject, only wall and floor, to confirm perspective and horizon.</li></ol>

<p><strong>Wall light and colour temperature</strong></p>
<p>The wall is background, not key light. Keep the key on the front side; run the wall 1–2 stops below the key so green/blue bounce does not tint the face.</p><p>Put wall and practicals on the same side of 5600K or 3200K; do not mix warm and cool. Keep the actor at least 1.5m from the wall to reduce spill and moiré.</p>

<p><strong>Boot log</strong></p>
<p>Log wall refresh, shutter, genlock state, tracking software version, lens-distortion calibration date and actor distance. If any one changes, retest tracking and colour; do not reuse the previous setup.</p>

<p><strong>Boundary</strong></p>
<p>This page only covers "LED Volume: Track First, Light Second"; it does not replace Focal Length: Decide How Close the Audience Stands, Lighting Style: Soft, Hard, Natural, Color: Match First, Style Second. When the problem belongs to one of those pages, use that page instead of adding more parameters here.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Shoot a pan and a push-in first and check background tracking | This page only covers "LED Volume: Track First, Light Second"; it does not replace Focal Length: Decide How Close the Audience Stands, Lighting Style: Soft, Hard, Natural, Color: Match First, Style Second. When the problem belongs to one of those pages, use that page instead of adding more parameters here. |
| Field conditions | Field practice: Shoot a pan and a push-in to check background tracking and latency | Do not build the pretty background first; if tracking drifts, all of it is wasted |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Do this

<p>Shoot a pan and a push-in first and check background tracking. Match set light to the background direction, then grade.</p>

<ol><li>Shoot a pan and a push-in to check background tracking and latency.</li><li>Match the on-set light direction to the background source before brightness.</li><li>Grade last and confirm no scan lines, drift, or color shift in the background.</li></ol>

## Worked example

Conditions: In LED volume work

| Step | Operation | Observable result |
|---|---|---|
| 1 | Shoot a pan and a push-in to check background tracking and latency | Ten-second pan and push-in: no lag, drift or frame jump at the background edge |
| 2 | Match the on-set light direction to the background source before brightness | Actor at 1.5m from the wall: no visible green/blue spill on the face |
| 3 | Grade last and confirm no scan lines, drift, or color shift in the background | No scan lines or moiré at delivery size; artefacts visible only at 100% are not a failure |

Recompute: shoot a 10-second pan and a 10-second push with 0 frames of background lag, check the face at 1.5 metres from the wall for colour spill, then review once at delivery size for scan lines.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| This page only covers "LED Volume: Track First, Light Second"; use the matching page when the problem belongs elsewhere. | Shoot a pan and a push-in to check background tracking and latency | Match the on-set light direction to the background source before brightness | Ten-second pan and push-in: no lag, drift or frame jump at the background edge |
| Do not build the pretty background first; if tracking drifts, all of it is wasted | Grade last and confirm no scan lines, drift, or color shift in the background | Tracking drift: the background looks like a sticker and slips when the actor moves | Actor at 1.5m from the wall: no visible green/blue spill on the face |
| In LED volume work | Match the LED wall refresh to the camera shutter before judging the image | Do not build the pretty background first; if tracking drifts, all of it is wasted | No scan lines or moiré at delivery size; artefacts visible only at 100% are not a failure |

## Failure and fix

<p>Do not build the pretty background first; if tracking drifts, all of it is wasted.</p>

<ol><li>Tracking drift: the background looks like a sticker and slips when the actor moves. Recalibrate; do not fix it with post tracking.</li><li>Scan lines or moiré: shutter and refresh disagree. Change shutter or shooting distance.</li><li>Wall bounce: the face turns green. Lower wall brightness; add negative fill or a black flag.</li><li>Wrong perspective: horizon and floor do not meet. Adjust camera height and lens; do not stretch the background.</li></ol>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("The background does not lag or drift during the pan and push-in"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("Light direction on the subject matches the source inside the background"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not build the pretty background first; if tracking drifts, all of it is wasted.</li></ul>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "This page only covers "LED Volume: Track First, Light Second"; use the matching page when the problem belongs elsewhere.", with "Shoot a pan and a push-in to check background tracking and latency" as the first action and "Ten-second pan and push-in: no lag, drift or frame jump at the background edge" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Shoot a pan and a push-in to check background tracking and latency.". If any of the three items does not match, return to step one and write down why.

## Check

<ul><li>Ten-second pan and push-in: no lag, drift or frame jump at the background edge.</li><li>Actor at 1.5m from the wall: no visible green/blue spill on the face.</li><li>No scan lines or moiré at delivery size; artefacts visible only at 100% are not a failure.</li><li>Log refresh rate, shutter, lens, tracking software version and calibration date.</li></ul>

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> The background does not lag or drift during the pan and push-in.</li><li><strong>2.</strong> Light direction on the subject matches the source inside the background.</li><li><strong>3.</strong> At delivery size there are no scan lines, moire, or obvious color shift.</li></ul>

<ul><li>The background does not lag or drift during the pan and push-in.</li><li>Light direction on the subject matches the source inside the background.</li><li>At delivery size there are no scan lines, moire, or obvious color shift.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Shoot three 10-second takes by the same window, changing only "Shoot a pan and a push-in to check". Compare highlights, skin and background; keep the one that is editable.</p>

## Reusable output

<a href="../../assets/templates/led-volume-record.en.md" download>Download the led volume work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.





<figure class="article-photo" data-media-id="photo-shoot-s-ance-de-projection-cin-ucad-01" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-s-ance-de-projection-cin-ucad-01-400.webp 640w, /assets/media/derived/photo-shoot-s-ance-de-projection-cin-ucad-01-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-s-ance-de-projection-cin-ucad-01-800.webp" alt="Licensed stock context photo related to LED Volume: Track First, Light Second (not a test of this page)" width="1280" height="576" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: LED Volume: Track First, Light Second. <span class="media-credit">Photo: 4MAPS · CC BY 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-1992-04-24-filmklappe-filmschindel-gedanken-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-1992-04-24-filmklappe-filmschindel-gedanken-2-400.webp 640w, /assets/media/derived/photo-shoot-1992-04-24-filmklappe-filmschindel-gedanken-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-1992-04-24-filmklappe-filmschindel-gedanken-2-800.webp" alt="Licensed stock context photo related to LED Volume: Track First, Light Second (not a test of this page)" width="1280" height="721" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: LED Volume: Track First, Light Second. <span class="media-credit">Photo: Bernd Schwabe in Hannover · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Smartphone Video: Everyone Has a Camera](https://context.tvcn.org/en/article/smartphone-video/) upstream, [Buying LED Lights: Output, Flicker, and Power](https://tools.tvcn.org/en/article/buy-light-led/) downstream and [LED Virtual Production: Wall, Tracking, Sync, and Color](https://shoot.tvcn.org/en/article/led-virtual-production/) sideways.

## References and further reading

- [S31] [ARRI: Cine Systems](https://www.arri.com/en/cine-systems) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Wall light and colour temperature" section against ARRI camera, lens and lighting documentation, not a general shooting tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261026115840/https://www.arri.com/en/cine-systems)
- [S52] [ARRI: ALEXA 35](https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "On set" section against ALEXA 35 official specs, not independent testing; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260514141416/https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35)
<!-- SOURCES_END -->

