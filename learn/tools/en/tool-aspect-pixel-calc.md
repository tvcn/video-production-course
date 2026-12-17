---
id: tools.calculator.tool-aspect-pixel-calc.en
site: tools
type: calculator
lang: en
route_role: core
translation_key: tools.calculator.tool-aspect-pixel-calc
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16"
summary: "Cropping 1,920 by 1,080 directly to 9:16 leaves only 607 by 1,080, losing about 68.4% of width; delivering 1,080 by 1,920 vertical requires vertical capture or a larger sensor crop, not upscaling."
slug: tool-aspect-pixel-calc
aliases: [tool-aspect-pixel-calc]
canonical_site: tools
canonical_path: /en/article/tool-aspect-pixel-calc/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/en/cr-tool-aspect-pixel-calc-en.svg
diagram_alt: "Four-step check diagram for Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16"
diagram_caption: "See aspect crop: 1,920 by 1,080 cropped to 9:16 leaves 607 by 1,080, 31.6% of width and 1.78 times upscaling."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [tools.producing.call-sheet, tools.producing.budget-map, tools.camera.camera-choice]
---
<!-- DEEP_DIVE_START -->
<p>Task: for Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16, For a 9:16 crop, width equals height times nine divided by sixteen; at 1,080 high it leaves 607.5 pixels, 31.6% of 1,920, losing 68.4% of width. Read it to run four steps and recompute one numeric example.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="tool-aspect-pixel-calc-core">
  <img src="/images/diagrams/en/cr-tool-aspect-pixel-calc-en.svg" width="1280" height="720" alt="Four-step check diagram for Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16">
  <figcaption>See aspect crop: 1,920 by 1,080 cropped to 9:16 leaves 607 by 1,080, 31.6% of width and 1.78 times upscaling.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-aspect-pixel-calc-deep-check">
  <img src="/images/diagrams/en/tools-tool-aspect-pixel-calc-check-en.svg" width="1280" height="720" alt="Aspect pixel math: how many pixels remain cropping 1920x1080 three-step field check diagram">
  <figcaption>Compare these three checks before starting: Set target ratio; Calculate crop size. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer
Answer: For a 9:16 crop, width equals height times nine divided by sixteen; at 1,080 high it leaves 607.5 pixels, 31.6% of 1,920, losing 68.4% of width.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Creators and producers working on Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16 | Follow the four steps and recompute the worked example | Legal advice or hardware repair beyond this page |
| About 300 seconds with Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16 | Recalculate inputs, formula and retest from the example | Projects without baseline inputs or a way to retest |

## How to do it
1. Set target ratio: confirm 16:9, 1:1 or 9:16 and write the fraction.
2. Calculate crop size: keeping height, new width equals height times nine divided by sixteen; 1,080 x 9 / 16 = 607.5 pixels.
3. Calculate loss: new width over original 607.5 / 1,920 is about 31.6%, so 100% - 31.6% = 68.4% of width is cut.
4. Decide capture: a 1,080-wide vertical needs upscaling 607.5 by about 1.78, which is soft, so shoot vertical or reframe from 4K.
<a href="../../assets/templates/tool-aspect-pixel-calc-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: source 1,920 by 1,080, target 9:16 at 1,080 high. Recalc: crop width 1,080 x 9 / 16 = 607.5 pixels, about 607; 607.5 / 1,920 is 31.6%, losing 68.4%; a 1,080-wide vertical would need 1,080 / 607.5, about 1.78 times upscaling. Retest: exported vertical matches calculation, and above 1.5 times upscaling change capture.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16 step 1: Set target ratio: confirm 16:9, 1:1 or 9:16 and write the fraction. drifts off target | Stop at step 1, check inputs and logged evidence before continuing | Redo step 1 and record one recomputable result |
| Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16 step 2: Calculate crop size: keeping height, new width equals height times nin drifts off target | Stop at step 2, check inputs and logged evidence before continuing | Redo step 2 and record one recomputable result |
| Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16 step 3: Calculate loss: new width over original 607.5 / 1,920 is about 31.6%,  drifts off target | Stop at step 3, check inputs and logged evidence before continuing | Redo step 3 and record one recomputable result |
| Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16 step 4: Decide capture: a 1,080-wide vertical needs upscaling 607.5 by about 1 drifts off target | Stop at step 4, check inputs and logged evidence before continuing | Redo step 4 and record one recomputable result |

## Failure and fix
- Symptom: Set target ratio: confirm 16:9, 1:1 or 9:16 and write the fr leaves no checkable record; Cause: Step 1 inputs and criteria were skipped; Fix: Redo step 1 with one input, one calculation and one retest.
- Symptom: Calculate crop size: keeping height, new width equals height leaves no checkable record; Cause: Step 2 inputs and criteria were skipped; Fix: Redo step 2 with one input, one calculation and one retest.
- Symptom: Calculate loss: new width over original 607.5 / 1,920 is abo leaves no checkable record; Cause: Step 3 inputs and criteria were skipped; Fix: Redo step 3 with one input, one calculation and one retest.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16 step 1: Set target ratio: confirm 16:9, 1:1 or 9:16 and write the fraction. drifts off target", with "Stop at step 1, check inputs and logged evidence before continuing" as the first action and "Redo step 1 and record one recomputable result" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Step 1 done: Set target ratio: confirm 16:9, 1:1 or 9:16 and write the fraction." and note the date, conditions and observed result while running "Set target ratio: confirm 16:9, 1:1 or 9:16 and write the fraction.". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] Step 1 done: Set target ratio: confirm 16:9, 1:1 or 9:16 and write the fraction.
- [ ] Step 2 done: Calculate crop size: keeping height, new width equals height times nine divided by sixteen; 1,080 x 9 / 16 = 607.5 pixels.
- [ ] Step 3 done: Calculate loss: new width over original 607.5 / 1,920 is about 31.6%, so 100% - 31.6% = 68.4% of width is cut.
- [ ] Step 4 done: Decide capture: a 1,080-wide vertical needs upscaling 607.5 by about 1.78, which is soft, so shoot vertical or reframe from 4K.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Same-site next reads
<a href="../tool-battery-runtime-calc/">Battery runtime math: how many hours four 50Wh packs really power</a> · <a href="../tool-light-power-calc/">Light power and circuits: whether one 10A outlet carries three 300W lamps</a>
<p>Further reading: <a href="https://tools.tvcn.org/en/article/call-sheet/">Call sheet</a> · <a href="https://tools.tvcn.org/en/article/budget-map/">Budget map</a></p>
<figure class="article-photo" data-media-id="photo-tools-2023-08-30-fujinon-gf-120mm-f4-lm-ois-wr-macro-l" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-2023-08-30-fujinon-gf-120mm-f4-lm-ois-wr-macro-l-400.webp 640w, /assets/media/derived/photo-tools-2023-08-30-fujinon-gf-120mm-f4-lm-ois-wr-macro-l-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-2023-08-30-fujinon-gf-120mm-f4-lm-ois-wr-macro-l-800.webp" alt="Licensed stock context photo related to Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16 (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16. <span class="media-credit">Photo: Franz van Duns · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
