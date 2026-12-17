---
id: animation.template.template-mg-storyboard.en
site: animation
type: template
lang: en
route_role: core
translation_key: animation.template.template-mg-storyboard
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Motion-graphics storyboard: a 3-scene, 4-layer template"
summary: "A motion-graphics board for a 30-second film: three 10-second scenes with entry time and keyframes for four layers in each scene."
slug: template-mg-storyboard
aliases: [template-mg-storyboard]
canonical_site: animation
canonical_path: /en/article/template-mg-storyboard/
status: published
difficulty: beginner
stage: animate
format: checklist
diagram: /images/diagrams/en/cr-template-mg-storyboard-en.svg
diagram_alt: "Four-step check diagram for Motion-graphics storyboard: a 3-scene, 4-layer template"
diagram_caption: "See the 12 cells for three 10-second scenes and four layers: every cell lists an entry second and motion curve."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
---
<!-- DEEP_DIVE_START -->
<p>Task: before producing a motion-graphics film, use one board to split 30 seconds into three 10-second scenes and log the entry second and motion for four layers in each scene.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="template-mg-storyboard-core">
  <img src="/images/diagrams/en/cr-template-mg-storyboard-en.svg" width="1280" height="720" alt="Four-step check diagram for Motion-graphics storyboard: a 3-scene, 4-layer template">
  <figcaption>See the 12 cells for three 10-second scenes and four layers: every cell lists an entry second and motion curve.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer
Answer: 3 scenes x 10 seconds = 30 seconds, 250 frames per scene at 25fps; log background, product, text and number for every scene, and do not start production with a missing entry second.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| 30 seconds, 3 scenes, 4 layers | Board with 3 scene rows x 4 layers | Motion graphics longer than 2 minutes |
| 25fps, 250 frames per scene | Frames matched to seconds | Live-action composites with 3D cameras |

## How to do it
1. Fill the header with title, 30 seconds, 3 scenes and 25fps; reserve one four-layer block per scene.
2. For each scene log entry seconds and one motion curve for background, product, text and number.
3. Place layers on the timeline per the board and check that all text and numbers are readable one second before each scene ends.
4. Attach one still per scene, recheck and hand to the animator; pass only when stills match the board.
<a href="../../assets/templates/template-mg-storyboard-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: 30 seconds, 3 scenes, 4 layers, 25fps. Recalc: 3 x 10 seconds = 30 seconds; 10 seconds x 25fps = 250 frames per scene; 3 scenes x 4 layers = 12 cells, each with one entry second and curve. Retest: compare stills with the board; all 12 cells are filled.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| A number cell in the MG storyboard is empty | The copy is not defined yet | Add one concrete number and entry second before continuing |
| Text arrives too early and hides the product | Text enters at second 1 | Move text to second 3 and recheck the still |
| All three scenes move identically | Every layer uses the same easing | Change motion direction in at least one scene |
| Text is unread before the scene ends | Text holds for only 1 second | Enter 1 second earlier and hold for 2 seconds |

## Failure and fix
- Symptom: Board seconds disagree with timeline; Cause: Seconds were estimated at 30fps; Fix: Recalculate at 25fps and update the board.
- Symptom: Text overlaps product; Cause: Layer order is reversed; Fix: Move the product layer above text.
- Symptom: Stills do not match the board; Cause: Project was not updated after edits; Fix: Reset keyframes per board and re-export stills.

<figure data-media-id="animation-template-mg-storyboard-deep-check">
  <img src="/images/diagrams/en/animation-template-mg-storyboard-check-en.svg" width="1280" height="720" alt="Motion-graphics storyboard: a 3-scene, 4-layer template — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "A number cell in the MG storyboard is empty", with "The copy is not defined yet" as the first action and "Add one concrete number and entry second before continuing" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Header states 30 seconds, 3 scenes, 25fps" and note the date, conditions and observed result while running "Fill the header with title, 30 seconds, 3 scenes and 25fps; reserve one four-layer block per scene.". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] Header states 30 seconds, 3 scenes, 25fps
- [ ] All 12 cells across 3 scenes and 4 layers are filled
- [ ] Each cell has one entry second and one motion curve
- [ ] Each scene is 250 frames, 750 total
- [ ] Three stills are attached and match the board
- [ ] Text and numbers stay readable one second before each scene ends

## Same-site next reads
<a href="../history-cel-to-digital/">From cel to digital paint: 3 shifts in animation production</a> · <a href="../history-stop-motion-evolution/">Stop-motion evolution: from frame-by-frame posing to digital compositing</a>
<p>Further reading: <a href="https://animation.tvcn.org/en/article/2d-animation/">2D animation basics</a> · <a href="https://animation.tvcn.org/en/article/animation-principles/">12 animation principles</a></p>
## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | 30 seconds, 3 scenes, 4 layers (confirm by: Board with 3 scene rows x 4 layers) |
| Equipment and setting | Fill the header with title |
| Observed result | Header states 30 seconds, 3 scenes, 25fps |
| Failure condition | Symptom: Board seconds disagree with timeline; Cause: Seconds were estimated at 30fps; Fix: Recalculate at 25fps and update the board. |



<figure class="article-photo" data-media-id="photo-animation-storyboard-iv-n-l-pez-fuente" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-storyboard-iv-n-l-pez-fuente-400.webp 640w, /assets/media/derived/photo-animation-storyboard-iv-n-l-pez-fuente-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-storyboard-iv-n-l-pez-fuente-800.webp" alt="Licensed stock context photo related to Motion-graphics storyboard: a 3-scene, 4-layer template (not a test of this page)" width="1280" height="898" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Motion-graphics storyboard: a 3-scene, 4-layer template. <span class="media-credit">Photo: Iván López Fuente · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
