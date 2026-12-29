---
id: shoot.virtual-production.led-virtual-production.en
site: shoot
type: article
lang: en
route_role: core
translation_key: shoot.virtual-production.led-virtual-production
translation_status: ai_edited
title: 'LED Virtual Production: Wall, Tracking, Sync, and Color'
summary: LED virtual production is not swapping a backdrop for a screen. It binds practical light, camera tracking, panel refresh, and color into one chain; if one link is loose, the light on the actor separates from the background.
slug: led-virtual-production
aliases:
- led-virtual-production
canonical_site: shoot
canonical_path: /en/article/led-virtual-production/
status: published
diagram: /images/diagrams/en/led-virtual-production.svg
diagram_alt: LED virtual production pipeline diagram
diagram_caption: 'Diagram: wall refresh, camera tracking, and engine time must share one clock. Projecting an image on a wall is not virtual production.'
difficulty: intermediate
stage: handbook
format: workflow
authors:
- TVCN Tech Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S31
- S52
test_context: 'Review setup: Windows 11 workstation; Sony FX3 / Canon R5 public menus and samples; lens claims follow page labels, not every lens tested.'
known_failures: 'Known failures: menus and firmware differ; uncalibrated color temperature/monitors cause misreads.'
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [shoot.virtual-production.led-volume, shoot.camera.lens-distance, post.color.color]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["generation"]
---
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="led-virtual-production-core">
  <img src="/images/diagrams/en/led-virtual-production.svg" alt="LED virtual production pipeline diagram">
  <figcaption>Diagram: wall refresh, camera tracking, and engine time must share one clock. Projecting an image on a wall is not virtual production.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## The set answer
<p><strong>LED virtual production is not swapping a backdrop for a screen. It binds practical light, camera tracking, panel refresh, and color into one chain; if one link is loose, the light on the actor separates from the background.</strong></p>

## Steps to run

1. The background the actor must see is worth a wall
2. Tracking records camera, focal length, and distortion
3. Latency is tested with a moving object and lip sync
4. Wall refresh matches shutter with no scan lines
5. Wall color and brightness serve the face first
6. Each color stage has a transform, with grey-card and skin references

<p><strong>First decision: wall or green screen</strong></p>
<p>A wall suits scenes the actor can see and the light can hit: car windows, interior windows, distant ridges, interactive screens. It gives real eyelines and ambient light. Green screen suits heavy set changes, added characters, or close-ups where wall resolution is not enough; post is freer, but the set has no reference.</p><p>If the film has many close-up faces, transparent materials, or fine hair, do not use a wall just to save post. Wall resolution and moiré amplify those problems. Ask: what does the actor need to see, and is it worth building a wall for?</p>

## Wall and tracking: turn seeing into coordinates

<p>Tracking needs camera position, focal length, and lens distortion. Camera only makes the background slide when you push in; lens only makes it drift when the camera moves. Markers cannot sit where the actor blocks them, and too many markers turn the frame into dots.</p><p>Walk a test chart through the full path before rolling: near, mid, far, tilt down, tilt up. Check the relative position of background and actor. If one position fails, the actor will break the illusion there, and post cannot recover it.</p>

## Sync and latency: the actor sees the past

<p>The wall image takes time from engine to light, and tracking takes time to reach the engine. The actor sees a world tens of milliseconds old. With high latency, eyelines lag and blocking chases the background. Measure it: have the actor watch a moving object on the wall, shoot a take, and check lip sync and eyeline.</p><p>Wall refresh and camera shutter must match. Too fast a shutter catches scan lines; too slow smears. Start at 1/50 or 1/60, then match local mains frequency. LED refresh differs by region; do not copy a setting from another country.</p>

<p><strong>Color: the wall is a light, not a monitor</strong></p>
<p>Wall color temperature, brightness, and spectrum all hit the actor. Set the wall to the same white as practical light before styling the background. A blue wall makes a blue face; a bright wall becomes the key light. Meter the face, not just the monitor.</p><p>Lock the color pipeline before rolling: camera Log or RAW, engine output, wall calibration LUT, post ACES/Rec.709. Each stage needs a transform; do not put one LUT on everything. Shoot a grey card and a skin reference so post shares an anchor.</p>

## Boundary

## Worked example

Case: a one-day car commercial in a studio. Lower the LED wall 2 stops against the foreground, match the actor's fill light to the wall at 5600K, and have camera tracking record focal length and lens distortion. Push in once to check whether the background edge looks pasted on; sync wall refresh with the camera shutter and confirm reflections and skin match on 3 monitors.

Recheck: wall lowered 2 stops, color temperature 5600K, one push-in, 3 monitors. Review each condition in the same order; if one is off, background and foreground light separate and post cannot fix it.

## Failure and fix

<p>A car ad set the wall bright for the background but did not fill the actor. On set the background looked rich; in post the face was three stops darker, and lifting it destroyed noise and skin. Tracking followed only the camera, so the background scaled on the push-in and the window edge looked pasted.</p><p>The fix was two stops down on the wall, a soft fill on the actor, and a re-shoot of the push-in. The extra cost was not a light; it was rebuilding the wall and rebooking the actor. Wall brightness serves the face first, the background second.</p>

## Reusable output

<a href="../../assets/templates/led-virtual-production-record.en.md" download>Download the LED Virtual Production: Wall, Tracking, Sync, and Color work record (Markdown)</a>

<figure data-media-id="shoot-led-virtual-production-deep-check">
  <img src="/images/diagrams/en/shoot-led-virtual-production-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
</figure>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | The background the actor must see is worth a wall. | Pass / fail, with date |
| Check 2 | Tracking records camera, focal length, and distortion. | Pass / fail, with date |
| Check 3 | Latency is tested with a moving object and lip sync. | Pass / fail, with date |
| Check 4 | Wall refresh matches shutter with no scan lines. | Pass / fail, with date |
| Check 5 | Wall color and brightness serve the face first. | Pass / fail, with date |
| Check 6 | Each color stage has a transform, with grey-card and skin references. | Pass / fail, with date |

<figure class="article-photo" data-media-id="photo-shoot-on-location-spring-street-1" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-on-location-spring-street-1-400.webp 640w, /assets/media/derived/photo-shoot-on-location-spring-street-1-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-on-location-spring-street-1-800.webp" alt="Licensed stock context photo related to LED Virtual Production: Wall, Tracking, Sync, and Color (not a test of this page)" width="1280" height="784" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: LED Virtual Production: Wall, Tracking, Sync, and Color. <span class="media-credit">Photo: Downtowngal · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-studio-lighting-equipment-wmde-img-3262-edit" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-studio-lighting-equipment-wmde-img-3262-edit-400.webp 640w, /assets/media/derived/photo-shoot-studio-lighting-equipment-wmde-img-3262-edit-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-studio-lighting-equipment-wmde-img-3262-edit-800.webp" alt="Licensed stock context photo related to LED Virtual Production: Wall, Tracking, Sync, and Color (not a test of this page)" width="1280" height="1026" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: LED Virtual Production: Wall, Tracking, Sync, and Color. <span class="media-credit">Photo: Christoph Braun · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S-EXT1] [Epic Games: Virtual Production](https://www.unrealengine.com/en-US/virtual-production) — checked 2026-12-27. Supports the how LED volumes and real-time rendering work in virtual production statements in "LED Virtual Production: Wall, Tracking, Sync, and Color"; follow the current official page for exact terms and values.
- [S31] [ARRI: Cine Systems](https://www.arri.com/en/cine-systems) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Color: the wall is a light, not a monitor" section against ARRI camera, lens and lighting documentation, not a general shooting tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261026115840/https://www.arri.com/en/cine-systems)
- [S52] [ARRI: ALEXA 35](https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "First decision: wall or green screen" section against ALEXA 35 official specs, not independent testing; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260514141416/https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35)

<!-- SOURCES_END -->
