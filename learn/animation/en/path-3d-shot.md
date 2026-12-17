---
id: animation.path.path-3d-shot.en
site: animation
type: path
lang: en
route_role: core
translation_key: animation.path.path-3d-shot
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "5-day single-shot 3D learning path"
summary: "A five-day route to a 5-second single 3D shot with one computer and existing models: blockout on day 1, materials on day 2, lighting on day 3, rendering on day 4 and composite delivery on day 5."
slug: path-3d-shot
aliases: [path-3d-shot]
canonical_site: animation
canonical_path: /en/article/path-3d-shot/
status: published
difficulty: intermediate
stage: animation
format: learning-path
diagram: /images/diagrams/en/cr-path-3d-shot-en.svg
diagram_alt: "Four-step check diagram for 5-day single-shot 3D learning path"
diagram_caption: "See five stages across 5 days: blockout, materials, lighting, render and delivery, each with a checkable file."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
---
<!-- DEEP_DIVE_START -->
<p>Task: a learner with basic modeling knowledge has 5 days for one 5-second 3D shot, handing off one file for each of five stages: blockout, materials, lighting, render and delivery.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="path-3d-shot-core">
  <img src="/images/diagrams/en/cr-path-3d-shot-en.svg" width="1280" height="720" alt="Four-step check diagram for 5-day single-shot 3D learning path">
  <figcaption>See five stages across 5 days: blockout, materials, lighting, render and delivery, each with a checkable file.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer
Answer: advance one stage per day; a 5-second shot at 24fps is 120 frames. Confirm blockout scale and camera before materials and lighting, and compare at least two sample settings when rendering.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| One person, 5 days, 5 seconds, 1 shot | One stage per calendar day | Complex shots needing rigging and character animation |
| Existing models, 24fps, 120 frames | Asset list and frame count | Commercial delivery relying on unlicensed model libraries |

## How to do it
1. Day 1: block three main objects and one camera with gray models, locking start and end positions within 5 seconds.
2. Day 2: apply only three materials and log each color, roughness value and license source.
3. Day 3: place two lights plus ambient, render one still to confirm subject brightness and background separation.
4. Day 4: compare 64 and 128 sample stills, render 120 frames at the chosen setting; day 5: composite and export the master.
<a href="../../assets/templates/path-3d-shot-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: 5 seconds, 24fps, 1 shot, 3 materials, 2 lights. Recalc: 5 seconds x 24fps = 120 frames; test 1 frame at 64 samples and 1 at 128, then render all 120 at 128; deliver 1 master, 1 project and 2 stills for 4 items. Retest: frames 1 and 120 share the same camera position.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| Day 2 of the 5-day 3D path runs late on materials | Cut from 6 materials to 3 and reuse them | Asset list shows 3 materials |
| Blockout has no clear subject | Camera sits too far from objects | Subject fills over 60% of frame height |
| Day 4 render exceeds 8 hours | Keep 128 samples but drop to 1080p | All 120 frames finish within 8 hours |
| Composite looks washed out | Ambient light flattens contrast | Subject-to-background brightness gap exceeds 2 stops |

## Failure and fix
- Symptom: Blockout proportions look top-heavy; Cause: Objects were scaled without real units; Fix: Rescale in meters and check camera height.
- Symptom: Materials look like plastic; Cause: Roughness was set to 0.1 everywhere; Fix: Set per-material roughness between 0.35 and 0.6.
- Symptom: Rendered frames show noise; Cause: Sampling stayed at 64; Fix: Switch to 128 samples and re-render the frame.

<figure data-media-id="animation-path-3d-shot-deep-check">
  <img src="/images/diagrams/en/animation-path-3d-shot-check-en.svg" width="1280" height="720" alt="5-day single-shot 3D learning path — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Day 2 of the 5-day 3D path runs late on materials", with "Cut from 6 materials to 3 and reuse them" as the first action and "Asset list shows 3 materials" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Five days cover five stages with five stage files" and note the date, conditions and observed result while running "Day 1: block three main objects and one camera with gray models, locking start and end positions within 5 seconds.". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] Five days cover five stages with five stage files
- [ ] Film is 5 seconds at 24fps, 120 frames
- [ ] At most 3 materials with license sources logged
- [ ] Lighting uses 2 lights plus ambient with a still check
- [ ] One still each at 64 and 128 samples
- [ ] Master and project backed up twice with versioned names

## Same-site next reads
<a href="../template-animatic-sheet/">Animatic sheet: a 6-shot rhythm check template</a> · <a href="../template-rig-checklist/">Rig handoff checklist: a 3-bone-chain test template</a>
<p>Further reading: <a href="https://animation.tvcn.org/en/article/2d-animation/">2D animation basics</a> · <a href="https://animation.tvcn.org/en/article/animation-principles/">12 animation principles</a></p>
## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | One person, 5 days, 5 seconds, 1 shot (confirm by: One stage per calendar day) |
| Equipment and setting | Day 1: block three main objects and one camera w |
| Observed result | Five days cover five stages with five stage files |
| Failure condition | Symptom: Blockout proportions look top-heavy; Cause: Objects were scaled without real units; Fix: Rescale in meters and check camera height. |



<figure class="article-photo" data-media-id="photo-animation-brandon-kutcha-creating-origami-animation-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-brandon-kutcha-creating-origami-animation-2-400.webp 640w, /assets/media/derived/photo-animation-brandon-kutcha-creating-origami-animation-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-brandon-kutcha-creating-origami-animation-2-800.webp" alt="Licensed stock context photo related to 5-day single-shot 3D learning path (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: 5-day single-shot 3D learning path. <span class="media-credit">Photo: Intel Free Press · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
