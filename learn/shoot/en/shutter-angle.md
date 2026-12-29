---
id: shoot.camera.shutter-angle.en
site: shoot
type: article
lang: en
route_role: core
translation_key: shoot.camera.shutter-angle
translation_status: ai_edited
title: 'Shutter Angle: The Amount of Blur'
summary: Shutter angle controls motion blur. 180 degrees is a default, not a rule.
slug: shutter-angle
aliases:
- shutter-angle
canonical_site: shoot
canonical_path: /en/article/shutter-angle/
status: published
diagram: /images/diagrams/en/shutter-angle.svg
diagram_alt: 'Structure diagram for Shutter Angle: The Amount of Blur.'
diagram_caption: 'The diagram lays out Shutter Angle: The Amount of Blur as a working sequence: first, Compute 1/50 from 25p times 180 degrees and slate it; next, Shoot 1 baseline take at 180 degrees / 1/50.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Shoot Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [shoot.production.slate-continuity, shoot.movement.stabilizer, post.color.color]
depth: deep
deep_minutes: 5
source_kind: sourced
sources:
- S31
- S52
- S53

content_type: practical-guide
formats: []
stages: ["generation"]
---
<p>1/50 at 25p or 1/48 at 24p approximates 180 degrees and film-like motion. A faster shutter sharpens the instant; a slower one lengthens blur but risks flicker and skew.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="shutter-angle-core">
 <img src="/images/diagrams/en/shutter-angle.svg" alt="Structure diagram for Shutter Angle: The Amount of Blur.">
 <figcaption>The diagram lays out Shutter Angle: The Amount of Blur as a working sequence: first, Compute 1/50 from 25p times 180 degrees and slate it; next, Shoot 1 baseline take at 180 degrees / 1/50.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="exposure-core">
 <img src="/images/diagrams/en/exposure.svg" width="1280" height="720" alt="Comparison diagram of Shutter Angle: The Amount of Blur and The Exposure Triangle: Protect the Highlights First.">
 <figcaption>Compare <a href="https://learn.tvcn.org/en/article/exposure/">The Exposure Triangle: Protect the Highlights First</a>: check whether Five steps: lock frame rate and shutter, then verify Shutter angle controls motion blur here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## On-set answer
<p><strong>Shutter angle controls motion blur. 180 degrees is a default, not a rule.</strong></p>

## 180 degrees is a start, not a law

<p>Match mains: in 50Hz regions use 1/50 or 1/100, not 1/60, to avoid rolling bands.</p>

## Scope and limits

<p>Shutter is not an exposure tool. If light is low, add light or open the iris; slow shutter turns action to mud.</p>
<ul><li>Do not use 180 degrees for every action, and do not let shutter fight 50Hz lighting</li></ul>

## How to do it

<ol><li>Compute 1/50 from 25p times 180 degrees and slate it</li><li>Shoot 1 baseline take at 180 degrees / 1/50</li><li>Shoot 1 take at 90 degrees / 1/100 for crisper action</li><li>Shoot 1 take at 360 degrees / 1/25 for heavier smear</li><li>Review all 3 takes under 50Hz lights for flicker and rolling bars</li><li>Fix underexposure with light or aperture, never by slowing the shutter</li></ol>

## Worked example

<p>Dry-run example for "Shutter Angle: The Amount of Blur" (not a measurement): begin with Compute 1/50 from 25p times 180 degrees and slate it; then Shoot 1 baseline take at 180 degrees / 1/50; then Shoot 1 take at 90 degrees / 1/100 for crisper action. Verify one pass signal: Shutter is calculated from frame rate and angle, not guessed. For "Shutter Angle: The Amount of Blur", a failed check sends you back to the source step, not to a post-production patch.</p>

## Failure and fix

<ul><li><strong>1/60 against 50Hz:</strong>playback shows rolling bars; switch to 1/50, shoot 1 take and review twice.</li><li><strong>Shutter as exposure fix:</strong>the action smears and detail is lost; add light or open the aperture and hold the shutter.</li><li><strong>180 degrees everywhere:</strong>3 takes share 1 blur level and the action has no choice; add 1 take at 90 and 1 at 360 degrees.</li></ul>

## Reusable output

<a href="../../assets/templates/shutter-angle-record.en.md" download>Download the Shutter Angle: The Amount of Blur work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Shutter is calculated from frame rate and angle, not guessed. | Pass / fail, with date |
| Check 2 | Motion blur matches the choice: crisp action or softer smear. | Pass / fail, with date |
| Check 3 | Playback under location lights shows no flicker, banding, or rolling bars. | Pass / fail, with date |

## Deep dive
<p><strong>About 5 minutes.</strong> Shutter angle decides motion blur. Make movement look natural before you make it look like a style.</p>
### Start at 180 degrees
<p>Use 1/48 or 1/50 at 24 fps, 1/50 at 25, 1/60 at 30, 1/100 at 50, and 1/240 at 120. That 180-degree shutter gives motion a natural trail; it is not a cinematic ornament.</p><p>If the project is 25 fps, do not copy 1/48 from a 24 fps job; the difference shows in a fast pan.</p>
### The amount of blur is information
<p>A hand passing, a car crossing, a head turning: 180 degrees gives the audience direction. To freeze motion, go to 1/250 or 1/500; the action turns brittle. For more smear, drop to 1/25, but lights may flicker.</p><p>In 50Hz countries use 1/50 or 1/100 under fluorescents; in 60Hz use 1/60 or 1/120. Shoot a test and play it back; do not guess.</p>
### Slow motion needs light
<p>At 120 fps, a 180-degree shutter is 1/240, more than two stops less light; add a lamp indoors or open the aperture. LEDs can flicker too, so shoot a slow-motion test and look for rolling bands.</p><p>Do not use slow motion to rescue action that was never designed. Slowing it down only makes the emptiness clearer.</p>
### Shoot three tests before you commit
<p>Shoot the first at 180 degrees, the second one stop faster, the third one stop slower; repeat the same action and compare smear and flicker on playback.</p><p>If the frame has a screen, LED, or car light, check for rolling bands and flicker first. Shutter is not the only variable; lights and frame rate change the result too.</p><p>Write the chosen value on the shot sheet and do not change it by feel at the next setup. One shutter change on set means another motion match in post.</p>
### Ten shutter checks
<ul><li>Confirm the project frame rate</li><li>Set shutter at twice the rate</li><li>Use 1/50 or 1/100 under 50Hz light</li><li>Use 1/60 or 1/120 under 60Hz light</li><li>Play back a fast-action test</li><li>Calculate light loss before high-speed</li><li>Confirm the lights do not flicker</li><li>Recalculate ND and aperture together</li><li>Keep some blur in action</li><li>Do not hide bad action behind a high shutter</li></ul><p>Shutter serves movement first and style second; if the action is unclear, style is just noise.</p>
<!-- DEEP_DIVE_END -->

<figure class="article-photo" data-media-id="photo-shoot-deadpool-vancouver-film-set-18" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-deadpool-vancouver-film-set-18-400.webp 640w, /assets/media/derived/photo-shoot-deadpool-vancouver-film-set-18-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-deadpool-vancouver-film-set-18-800.webp" alt="Licensed stock context photo related to Shutter Angle: The Amount of Blur (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Shutter Angle: The Amount of Blur. <span class="media-credit">Photo: Roland Tanglao · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-camera-rig-at-hagar-qim-malta-34466665480" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-camera-rig-at-hagar-qim-malta-34466665480-400.webp 640w, /assets/media/derived/photo-shoot-camera-rig-at-hagar-qim-malta-34466665480-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-camera-rig-at-hagar-qim-malta-34466665480-800.webp" alt="Licensed stock context photo related to Shutter Angle: The Amount of Blur (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Shutter Angle: The Amount of Blur. <span class="media-credit">Photo: Sebastiaan ter Burg from Utrecht, The Netherlands · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S31] [ARRI: Cine Systems](https://www.arri.com/en/cine-systems) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "180 degrees is a start, not a law" section against ARRI camera, lens and lighting documentation, not a general shooting tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261026115840/https://www.arri.com/en/cine-systems)
- [S52] [ARRI: ALEXA 35](https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35) — Accessed 2026-11-26. Used to check terminology and method against ALEXA 35 official specs, not independent testing; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260514141416/https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35)
- [S53] [Sony: FX6](https://pro.sony/ue_US/products/handheld-camcorders/ilme-fx6v) — Accessed 2026-11-26. Used to check terminology and method against FX6 official specs, not independent testing; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.

<!-- SOURCES_END -->
