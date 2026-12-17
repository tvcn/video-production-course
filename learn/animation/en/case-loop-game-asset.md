---
id: animation.case.case-loop-game-asset.en
site: animation
type: case
lang: en
route_role: core
translation_key: animation.case.case-loop-game-asset
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Case breakdown: delivering an 8-frame looping game prop at 24fps"
summary: "An 8-frame game prop loop on a 128-pixel canvas: lock the last frame to the first, then export a sprite sheet and two resolutions."
slug: case-loop-game-asset
aliases: [case-loop-game-asset]
canonical_site: animation
canonical_path: /en/article/case-loop-game-asset/
status: published
difficulty: beginner
stage: animate
format: case-study
diagram: /images/diagrams/en/cr-case-loop-game-asset-en.svg
diagram_alt: "Four-step check diagram for Case breakdown: delivering an 8-frame looping game prop at 24fps"
diagram_caption: "See the 8-frame wrap and 8-column sprite layout: at 3fps one loop takes about 2.67 seconds."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
---
<!-- DEEP_DIVE_START -->
<p>Task: one animator has 1 day to deliver an 8-frame looping game prop on a 128x128 canvas with a 3-second loop, exporting a sprite sheet and two sizes plus a loop-check record.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="case-loop-game-asset-core">
  <img src="/images/diagrams/en/cr-case-loop-game-asset-en.svg" width="1280" height="720" alt="Four-step check diagram for Case breakdown: delivering an 8-frame looping game prop at 24fps">
  <figcaption>See the 8-frame wrap and 8-column sprite layout: at 3fps one loop takes about 2.67 seconds.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer
Answer: play 8 frames at 3 frames per second for a 2.67-second loop, check position with an onion-skin of first and last frames, and deliver one 1024x128 sprite sheet plus 64 and 128 pixel sizes.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| 8-frame loop on a 128x128 canvas | Sprite sheet arranged in 8 columns | Complex characters needing frame-by-frame physics |
| Loop within 3 seconds, 2 sizes | Export sheet and onion-skin check | Action effects requiring 60fps |

## How to do it
1. Draw eight key poses on a 128x128 canvas and mark the prop center and rotation axis.
2. Place eight frames at 3fps on the timeline; overlay first and last frames and keep displacement within 1 pixel.
3. Export an eight-column 1024x128 sprite sheet, then a 64x64 size with transparency preserved.
4. Pack the sprite sheet, two sizes and onion-skin image together and log the engine import test.
<a href="../../assets/templates/case-loop-game-asset-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: 8 frames, 128x128, 3fps, loop under 3 seconds. Recalc: 8 frames / 3fps is about 2.67 seconds; 8 columns x 128 pixels = 1024 pixels wide for a 1024x128 sheet; add one 64x64 size for 2 sizes and 4 files in the pack. Retest: ten loops in the engine keep first-to-last drift within 1 pixel.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| The 8-frame game prop jumps on loop | Frame 8 center is 3 pixels from frame 1 | Use onion-skin and adjust frame 8 within 1 pixel |
| Sprite sheet imports out of order | Layout is row-major while the engine reads columns | Switch to one row of 8 columns and re-import |
| 64x64 size looks blurry | Downscaled from 128 without redrawing | Redraw contours on a 64 canvas and export |
| Transparent background shows white fringe | A white matte was enabled on export | Disable matte and check the alpha channel |

## Failure and fix
- Symptom: Loop pauses for 2 frames; Cause: The last frame was held longer; Fix: Restore the last frame to 1/3 second and re-export.
- Symptom: Prop rotates the wrong way; Cause: Keyframe order is reversed; Fix: Reverse the 8 frames and recheck the center.
- Symptom: Sprite sheet is missing 1 frame; Cause: Frame 1 merged with transparent padding; Fix: Re-export and confirm all 8 columns are non-empty.

<figure data-media-id="animation-case-loop-game-asset-deep-check">
  <img src="/images/diagrams/en/animation-case-loop-game-asset-check-en.svg" width="1280" height="720" alt="Case breakdown: delivering an 8-frame looping game prop at 24fps — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "The 8-frame game prop jumps on loop", with "Frame 8 center is 3 pixels from frame 1" as the first action and "Use onion-skin and adjust frame 8 within 1 pixel" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Eight-frame loop finishes under 3 seconds, measured near 2.67" and note the date, conditions and observed result while running "Draw eight key poses on a 128x128 canvas and mark the prop center and rotation axis.". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] Eight-frame loop finishes under 3 seconds, measured near 2.67
- [ ] First and last frame centers differ by 1 pixel or less
- [ ] 1024x128 sheet has 8 complete, ordered columns
- [ ] Both 64x64 and 128x128 sizes include alpha
- [ ] Four files in the pack: sheet, 2 sizes, onion-skin
- [ ] Engine import plays 10 loops without a hitch

## Same-site next reads
<a href="../path-2d-short/">7-day 2D short film learning path</a> · <a href="../path-3d-shot/">5-day single-shot 3D learning path</a>
<p>Further reading: <a href="https://animation.tvcn.org/en/article/2d-animation/">2D animation basics</a> · <a href="https://animation.tvcn.org/en/article/animation-principles/">12 animation principles</a></p>
## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | 8-frame loop on a 128x128 canvas (confirm by: Sprite sheet arranged in 8 columns) |
| Equipment and setting | Draw eight key poses on a 128x128 canvas and mar |
| Observed result | Eight-frame loop finishes under 3 seconds, measured near 2.67 |
| Failure condition | Symptom: Loop pauses for 2 frames; Cause: The last frame was held longer; Fix: Restore the last frame to 1/3 second and re-export. |



<figure class="article-photo" data-media-id="photo-animation-3d-medical-animation-staphylococcus-aureus" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-3d-medical-animation-staphylococcus-aureus-400.webp 640w, /assets/media/derived/photo-animation-3d-medical-animation-staphylococcus-aureus-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-3d-medical-animation-staphylococcus-aureus-800.webp" alt="Licensed stock context photo related to Case breakdown: delivering an 8-frame looping game prop at 24fps (not a test of this page)" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Case breakdown: delivering an 8-frame looping game prop at 24fps. <span class="media-credit">Photo: https://www.scientificanimations.com · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-storyboard-in-belau-national-museum" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-storyboard-in-belau-national-museum-400.webp 640w, /assets/media/derived/photo-animation-storyboard-in-belau-national-museum-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-storyboard-in-belau-national-museum-800.webp" alt="Licensed stock context photo related to Case breakdown: delivering an 8-frame looping game prop at 24fps (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Case breakdown: delivering an 8-frame looping game prop at 24fps. <span class="media-credit">Photo: Zykasaa · CC BY 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
