---
id: animation.article.animation-3d-blockout-cam.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.article.animation-3d-blockout-cam
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "3D blockout: lock one camera focal length before placing props"
summary: "In 3D layout, lock the camera first: choose one focal length, one camera height and one eyeline, block characters into frame before props, so a later focal change does not invalidate every position."
slug: animation-3d-blockout-cam
aliases: [animation-3d-blockout-cam]
canonical_site: animation
canonical_path: /en/article/animation-3d-blockout-cam/
status: published
difficulty: intermediate
stage: animate
format: 3d
diagram: /images/diagrams/en/cr-animation-3d-blockout-cam-en.svg
diagram_alt: "Four-step check diagram for 3D blockout: lock one camera focal length before placing props"
diagram_caption: "See 3D blockout: lock 35mm and camera height first, place the character at 50% of frame, while a focal change doubles that to 100%."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
---
<!-- DEEP_DIVE_START -->
<p>Task: for 3D blockout: lock one camera focal length before placing props, 3D layout order: set camera focal length and height, place characters to hit frame share, add props and scene limits, then check motion paths on a top view. Read it to run four steps and recompute one numeric example.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="animation-3d-blockout-cam-core">
  <img src="/images/diagrams/en/cr-animation-3d-blockout-cam-en.svg" width="1280" height="720" alt="Four-step check diagram for 3D blockout: lock one camera focal length before placing props">
  <figcaption>See 3D blockout: lock 35mm and camera height first, place the character at 50% of frame, while a focal change doubles that to 100%.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-animation-3d-blockout-cam-deep-check">
  <img src="/images/diagrams/en/animation-animation-3d-blockout-cam-check-en.svg" width="1280" height="720" alt="3D blockout: lock one camera focal length before placing pro three-step field check diagram">
  <figcaption>Compare these three checks before starting: Lock camera; Place characters. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer
Answer: 3D layout order: set camera focal length and height, place characters to hit frame share, add props and scene limits, then check motion paths on a top view.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Creators and producers working on 3D blockout: lock one camera focal length before placing props | Follow the four steps and recompute the worked example | Legal advice or hardware repair beyond this page |
| About 300 seconds with 3D blockout: lock one camera focal length before placing props | Recalculate inputs, formula and retest from the example | Projects without baseline inputs or a way to retest |

## How to do it
1. Lock camera: choose one focal length such as 35mm, camera height 1.5 meters and zero tilt, then render one empty scene reference.
2. Place characters: set character height share for the shot, 50% for medium, 80% for wide, using simple blocks rather than detailed models.
3. Place props and limits: add doors, tables and windows that affect paths to scale and mark nearest and farthest character limits.
4. Review from above: switch to top view to check distances to camera and intersecting paths, then export one layout image with dimensions.
<a href="../../assets/templates/animation-3d-blockout-cam-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: 35mm focal length, 1.5-meter camera height, character fills 50% of frame height at medium shot. Recalc: 50% means half the frame; changing 35mm to 70mm halves the field of view and roughly doubles coverage to 100%, cropping the character, so double distance or reblock. Retest: top view distance matches the ruler and walking path intersects nothing.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| 3D blockout: lock one camera focal length before placing props step 1: Lock camera: choose one focal length such as 35mm, camera height 1.5 m drifts off target | Stop at step 1, check inputs and logged evidence before continuing | Redo step 1 and record one recomputable result |
| 3D blockout: lock one camera focal length before placing props step 2: Place characters: set character height share for the shot, 50% for med drifts off target | Stop at step 2, check inputs and logged evidence before continuing | Redo step 2 and record one recomputable result |
| 3D blockout: lock one camera focal length before placing props step 3: Place props and limits: add doors, tables and windows that affect path drifts off target | Stop at step 3, check inputs and logged evidence before continuing | Redo step 3 and record one recomputable result |
| 3D blockout: lock one camera focal length before placing props step 4: Review from above: switch to top view to check distances to camera and drifts off target | Stop at step 4, check inputs and logged evidence before continuing | Redo step 4 and record one recomputable result |

## Failure and fix
- Symptom: Lock camera: choose one focal length such as 35mm, camera he leaves no checkable record; Cause: Step 1 inputs and criteria were skipped; Fix: Redo step 1 with one input, one calculation and one retest.
- Symptom: Place characters: set character height share for the shot, 5 leaves no checkable record; Cause: Step 2 inputs and criteria were skipped; Fix: Redo step 2 with one input, one calculation and one retest.
- Symptom: Place props and limits: add doors, tables and windows that a leaves no checkable record; Cause: Step 3 inputs and criteria were skipped; Fix: Redo step 3 with one input, one calculation and one retest.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "3D blockout: lock one camera focal length before placing props step 1: Lock camera: choose one focal length such as 35mm, camera height 1.5 m drifts off target", with "Stop at step 1, check inputs and logged evidence before continuing" as the first action and "Redo step 1 and record one recomputable result" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Step 1 done: Lock camera: choose one focal length such as 35mm, camera height 1.5 meters and zero tilt, then render one empty scene reference." and note the date, conditions and observed result while running "Lock camera: choose one focal length such as 35mm, camera height 1.5 meters and zero tilt, then render one empty scene reference.". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] Step 1 done: Lock camera: choose one focal length such as 35mm, camera height 1.5 meters and zero tilt, then render one empty scene reference.
- [ ] Step 2 done: Place characters: set character height share for the shot, 50% for medium, 80% for wide, using simple blocks rather than detailed models.
- [ ] Step 3 done: Place props and limits: add doors, tables and windows that affect paths to scale and mark nearest and farthest character limits.
- [ ] Step 4 done: Review from above: switch to top view to check distances to camera and intersecting paths, then export one layout image with dimensions.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Same-site next reads
<a href="../animation-storyboard-ratio/">Storyboard frames and safe areas: composing 16:9 footage that survives 9:16 crop</a> · <a href="../animation-keyframe-spacing/">Keyframe spacing: three spacings that change the speed of one action</a>
<p>Further reading: <a href="https://animation.tvcn.org/en/article/2d-animation/">2D animation basics</a> · <a href="https://animation.tvcn.org/en/article/animation-principles/">12 animation principles</a></p>
<figure class="article-photo" data-media-id="photo-animation-spring-concept-art-storyboard" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-spring-concept-art-storyboard-400.webp 640w, /assets/media/derived/photo-animation-spring-concept-art-storyboard-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-spring-concept-art-storyboard-800.webp" alt="Licensed stock context photo related to 3D blockout: lock one camera focal length before placing props (not a test of this page)" width="1280" height="643" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: 3D blockout: lock one camera focal length before placing props. <span class="media-credit">Photo: Uploaded by David Revoy/Blender Foundation · CC BY 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
