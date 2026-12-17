---
id: animation.case.case-3d-arch-walkthrough.en
site: animation
type: case
lang: en
route_role: core
translation_key: animation.case.case-3d-arch-walkthrough
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Case breakdown: a single-shot camera path for a 45-second 3D architecture walkthrough"
summary: "A 45-second architecture walkthrough with one virtual camera and three materials: lock the camera curve, then materials, lighting and a 24fps export."
slug: case-3d-arch-walkthrough
aliases: [case-3d-arch-walkthrough]
canonical_site: animation
canonical_path: /en/article/case-3d-arch-walkthrough/
status: published
difficulty: intermediate
stage: animation
format: case-study
diagram: /images/diagrams/en/cr-case-3d-arch-walkthrough-en.svg
diagram_alt: "Four-step check diagram for Case breakdown: a single-shot camera path for a 45-second 3D architecture walkthrough"
diagram_caption: "See the camera positions and distances for 10 seconds at the entrance, 20 in the atrium and 15 on the roof: 2 meters per second covers 90 meters."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
---
<!-- DEEP_DIVE_START -->
<p>Task: an archviz team has 3 days to deliver a 45-second 3D architecture walkthrough using one virtual camera, three materials and one path, logging camera speed, samples and export settings.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="case-3d-arch-walkthrough-core">
  <img src="/images/diagrams/en/cr-case-3d-arch-walkthrough-en.svg" width="1280" height="720" alt="Four-step check diagram for Case breakdown: a single-shot camera path for a 45-second 3D architecture walkthrough">
  <figcaption>See the camera positions and distances for 10 seconds at the entrance, 20 in the atrium and 15 on the roof: 2 meters per second covers 90 meters.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer
Answer: split 45 seconds into 10 seconds at the entrance, 20 in the atrium and 15 on the roof; lock the camera at 2 meters per second, keep three materials, and render 128 samples per frame for a 24fps export.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| 45-second film with 1 virtual camera | Timeline check for 3 path segments | Guided tours with a live presenter on camera |
| 3 materials, no external scans | Asset list and rights sheet | Pitch demos relying on unlicensed model libraries |

## How to do it
1. Split the 45-second path into 10 seconds at the entrance, 20 in the atrium and 15 on the roof; mark three key camera positions on the plan.
2. Attach the camera to a path curve, lock speed at 2 meters per second and check the turn radius clears walls.
3. Build only three materials: concrete, glass and metal; give glass its own reflection layer and log roughness.
4. Render 1080 frames at 128 samples, inspect frames 1, 540 and 1080, then export a 24fps master and one path project.
<a href="../../assets/templates/case-3d-arch-walkthrough-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: 45 seconds, 24fps, 3 path segments, 3 materials. Recalc: 45 seconds x 24fps = 1080 frames; at 2 meters per second the route covers 90 meters: 20 at the entrance, 40 in the atrium, 30 on the roof; 128 samples per frame means 384 samples checked across 3 frames. Retest: at frame 540 the atrium width matches the plan within 0.2 meters.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| The 45-second 3D architecture walkthrough camera clips a wall | Tighten the bend radius and slow that segment | Preview 12 frames around the bend with no clipping |
| Glass reflections turn noisy | Raise glass sampling and remove extra lights | A 128-sample still shows no visible noise |
| The 20-second middle feels slow | Cut atrium hold from 8 seconds to 5 | At 24fps the hold stays within 5 seconds |
| Rendering exceeds the 3-day budget | Drop global illumination bounces from 4 to 2 | Three sample frames render in under 4 hours total |

## Failure and fix
- Symptom: Floor reflection looks like a mirror; Cause: Roughness was left at 0; Fix: Set roughness to 0.25 and re-render the segment.
- Symptom: Roof segment is overexposed; Cause: Sun strength still at the interior value; Fix: Drop sun strength 2 stops and check the histogram.
- Symptom: Camera jitters at the path end; Cause: No ease-out on the curve endpoint; Fix: Add ease-out to the last 24 frames and re-render.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "The 45-second 3D architecture walkthrough camera clips a wall", with "Tighten the bend radius and slow that segment" as the first action and "Preview 12 frames around the bend with no clipping" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Symptom: Floor reflection looks like a mirror; Cause: Roughness was left at 0; Fix: Set roughness to 0.25 and re-render the segment.". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Film runs 45 seconds at 24fps, 1080 frames total" and note the date, conditions and observed result while running "Split the 45-second path into 10 seconds at the entrance, 20 in the atrium and 15 on the roof; mark three key camera positions on the plan.". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] Film runs 45 seconds at 24fps, 1080 frames total
- [ ] Three path segments run 10, 20 and 15 seconds
- [ ] No more than 3 materials with a complete rights list
- [ ] Frames 1, 540 and 1080 show no clipping or clipping highlights
- [ ] One path project and one master with versioned names
- [ ] Camera speed stays within 2 meters per second throughout

## Same-site next reads
<a href="../case-2d-explainer-60s/">Case breakdown: 8-layer structure of a 60-second 2D explainer animation</a> · <a href="../case-loop-game-asset/">Case breakdown: delivering an 8-frame looping game prop at 24fps</a>
<p>Further reading: <a href="https://animation.tvcn.org/en/article/2d-animation/">2D animation basics</a> · <a href="https://animation.tvcn.org/en/article/animation-principles/">12 animation principles</a></p>
## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | 45-second film with 1 virtual camera (confirm by: Timeline check for 3 path segments) |
| Equipment and setting | Split the 45-second path into 10 seconds at the  |
| Observed result | Film runs 45 seconds at 24fps, 1080 frames total |
| Failure condition | Symptom: Floor reflection looks like a mirror; Cause: Roughness was left at 0; Fix: Set roughness to 0.25 and re-render the segment. |



<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-4" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-4-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-4-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-4-800.webp" alt="Licensed stock context photo related to Case breakdown: a single-shot camera path for a 45-second 3D architecture walkthrough (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Case breakdown: a single-shot camera path for a 45-second 3D architecture walkthrough. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-today-s-dailyshoot-assignment-was-to-capture-som" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-today-s-dailyshoot-assignment-was-to-capture-som-400.webp 640w, /assets/media/derived/photo-animation-today-s-dailyshoot-assignment-was-to-capture-som-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-today-s-dailyshoot-assignment-was-to-capture-som-800.webp" alt="Licensed stock context photo related to Case breakdown: a single-shot camera path for a 45-second 3D architecture walkthrough (not a test of this page)" width="1280" height="852" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Case breakdown: a single-shot camera path for a 45-second 3D architecture walkthrough. <span class="media-credit">Photo: cogdogblog · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
