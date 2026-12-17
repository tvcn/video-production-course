---
id: shoot.camera.shutter-angle.en
site: shoot
type: article
lang: en
route_role: core
translation_key: shoot.camera.shutter-angle
translation_status: reviewed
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
diagram_caption: Watch "At 25p, use 180 degrees, which is 1/50." and "Use 90 degrees
  for crisper action or 360"; judge whether highlights, skin and sound survive together.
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

---
<p>1/50 at 25p or 1/48 at 24p approximates 180 degrees and film-like motion. A faster shutter sharpens the instant; a slower one lengthens blur but risks flicker and skew.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="shutter-angle-core">
  <img src="/images/diagrams/en/shutter-angle.svg" alt="Structure diagram for Shutter Angle: The Amount of Blur.">
  <figcaption>Watch "At 25p, use 180 degrees, which is 1/50." and "Use 90 degrees for crisper action or 360"; judge whether highlights, skin and sound survive together.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="exposure-core">
  <img src="/images/diagrams/en/exposure.svg" width="1280" height="720" alt="Comparison diagram of Shutter Angle: The Amount of Blur and The Exposure Triangle: Protect the Highlights First.">
  <figcaption>Compare <a href="https://shoot.tvcn.org/en/article/exposure/">The Exposure Triangle: Protect the Highlights First</a>: check whether Five steps: lock frame rate and shutter, then verify Shutter angle controls motion blur here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task:Match mains: in 50Hz regions use 1/50 or 1/100, not 1/60, to avoid rolling bands

Conclusion:Shutter angle controls motion blur. 180 degrees is a default, not a rule.

<p><strong>180 degrees is a start, not a law</strong></p>
<p>Match mains: in 50Hz regions use 1/50 or 1/100, not 1/60, to avoid rolling bands.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: At 25p use a 180-degree shutter, which is 1/50 | Shutter is not an exposure tool. If light is low, add light or open the iris; slow shutter turns action to mud |
| Field conditions | Field practice: At 25p, use 180 degrees, which is 1/50 | Do not use 180 degrees for every action, and do not let shutter fight 50Hz lighting |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>Shutter is not an exposure tool. If light is low, add light or open the iris; slow shutter turns action to mud.</p>

## Do this

<p>At 25p, 180 degrees is 1/50, 90 degrees is 1/100 and 360 degrees is 1/25. Shoot one take at each angle, review 3 times under 50Hz lights and go back to 1/50 if rolling bars appear.</p>

<ol><li>Compute 1/50 from 25p times 180 degrees and slate it</li><li>Shoot 1 baseline take at 180 degrees / 1/50</li><li>Shoot 1 take at 90 degrees / 1/100 for crisper action</li><li>Shoot 1 take at 360 degrees / 1/25 for heavier smear</li><li>Review all 3 takes under 50Hz lights for flicker and rolling bars</li><li>Fix underexposure with light or aperture, never by slowing the shutter</li></ol>

## Worked example

Conditions: a composite drill of a 25p project with 3 angles (180 degrees at 1/50, 90 degrees at 1/100, 360 degrees at 1/25) and 3 test takes reviewed under 50Hz lights, not a client case.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Compute 1/50 from 25p times 180 degrees and slate it | 1 calculation holds with 0 shutter values guessed |
| 2 | Shoot 1 baseline take at 180 degrees / 1/50 | 1 baseline take has natural motion blur |
| 3 | Shoot 1 take at 90 degrees / 1/100 for crisper action | 2 takes compare with 1 crisper take and 0 flicker |
| 4 | Shoot 1 take at 360 degrees / 1/25 for heavier smear | 3 takes show 3 blur levels with 0 unreadable action |
| 5 | Review all 3 takes under 50Hz lights for flicker and rolling bars | 3 reviews show 0 banding with 1/60 replaced by 1/50 |
| 6 | Fix underexposure with light or aperture, never by slowing the shutter | 0 shutter changes for exposure with 0 smeared frames |

Failure contrast: if step 5 shoots at 1/60 under 50Hz lights, rolling bars appear on playback. Change to 1/50, shoot 1 more take and review twice for 0 banding.
Final decision: 1 traceable shutter value, 3 takes at 3 angles, 0 rolling bars in 3 reviews and 0 shutter changes to rescue exposure.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Shutter is not an exposure tool. | At 25p, use 180 degrees, which is 1/50. | Use 90 degrees for crisper action or 360 degrees for more smear | Shutter is calculated from frame rate and angle, not guessed. |
| Do not use 180 degrees for every action, and do not let shutter fight 50Hz lighting | Test under 50Hz lights and confirm there is no flicker or banding | Check 1 is only staged ("Shutter is calculated from frame rate and angle, not guessed | Motion blur matches the choice: crisp action or softer smear. |
| Shutter angle controls motion blur. | Match mains: in 50Hz regions use 1/50 or 1/100, not 1/60, to avoid rolling bands | Do not use 180 degrees for every action, and do not let shutter fight 50Hz lighting | Playback under location lights shows no flicker, banding, or rolling bars |

## Failure and fix

<ul><li><strong>1/60 against 50Hz:</strong>playback shows rolling bars; switch to 1/50, shoot 1 take and review twice.</li><li><strong>Shutter as exposure fix:</strong>the action smears and detail is lost; add light or open the aperture and hold the shutter.</li><li><strong>180 degrees everywhere:</strong>3 takes share 1 blur level and the action has no choice; add 1 take at 90 and 1 at 360 degrees.</li></ul>

## Reusable output

<a href="../../assets/templates/shutter-angle-record.en.md" download>Download the Shutter Angle: The Amount of Blur work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Shutter is calculated from frame rate and angle, not guessed.</li><li><strong>2.</strong> Motion blur matches the choice: crisp action or softer smear.</li><li><strong>3.</strong> Playback under location lights shows no flicker, banding, or rolling bars.</li></ul>

<ul><li>Shutter is calculated from frame rate and angle, not guessed.</li><li>Motion blur matches the choice: crisp action or softer smear.</li><li>Playback under location lights shows no flicker, banding, or rolling bars.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Shoot three 10-second takes by the same window, changing only "At 25p, use 180 degrees, which is 1/50.". Compare highlights, skin and background; keep the one that is editable.</p>

<!-- DEEP_DIVE_START -->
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
Read [You Only Have a Vague Idea](https://tvcn.org/en/article/method-first-idea/) upstream, [Stop-Motion Motion Blur: Shoot It Twice](https://animation.tvcn.org/en/article/stop-motion-motion-blur/) downstream and [Sensor Size: What the Frame Really Changes](https://shoot.tvcn.org/en/article/sensor-size/) sideways.

## References and further reading

- [S31] [ARRI: Cine Systems](https://www.arri.com/en/cine-systems) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "180 degrees is a start, not a law" section against ARRI camera, lens and lighting documentation, not a general shooting tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261026115840/https://www.arri.com/en/cine-systems)
- [S52] [ARRI: ALEXA 35](https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Limits" section against ALEXA 35 official specs, not independent testing; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260514141416/https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35)
- [S53] [Sony: FX6](https://pro.sony/ue_US/products/handheld-camcorders/ilme-fx6v) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "On set" section against FX6 official specs, not independent testing; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · No public snapshot (checked 2026-12-16)
<!-- SOURCES_END -->

