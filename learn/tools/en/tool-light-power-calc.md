---
id: tools.tool.tool-light-power-calc.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.tool.tool-light-power-calc
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Light power and circuits: whether one 10A outlet carries three 300W lamps"
summary: "Check current before plugging lights in: three 300W LEDs draw 900W, about 4.1A at 220V, or 41% of a 10A outlet, yet inrush and extension-cord voltage drop still need a 20% margin."
slug: tool-light-power-calc
aliases: [tool-light-power-calc]
canonical_site: tools
canonical_path: /en/article/tool-light-power-calc/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/en/cr-tool-light-power-calc-en.svg
diagram_alt: "Four-step check diagram for Light power and circuits: whether one 10A outlet carries three 300W lamps"
diagram_caption: "See the circuit margin: 900W divided by 220V is 4.09A, 40.9% of 10A, 4.91A with a 1.2 margin."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [tools.producing.call-sheet, tools.producing.budget-map, tools.camera.camera-choice]
---
<!-- DEEP_DIVE_START -->
<p>Task: for Light power and circuits: whether one 10A outlet carries three 300W lamps, Total power 900W at 220V draws about 4.1A, 41% of a 10A circuit; even with a 20% margin it fits, but cord gauge and shared load must be checked separately. Read it to run four steps and recompute one numeric example.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="tool-light-power-calc-core">
  <img src="/images/diagrams/en/cr-tool-light-power-calc-en.svg" width="1280" height="720" alt="Four-step check diagram for Light power and circuits: whether one 10A outlet carries three 300W lamps">
  <figcaption>See the circuit margin: 900W divided by 220V is 4.09A, 40.9% of 10A, 4.91A with a 1.2 margin.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-light-power-calc-deep-check">
  <img src="/images/diagrams/en/tools-tool-light-power-calc-check-en.svg" width="1280" height="720" alt="Light power and circuits: whether one 10A outlet carries thr three-step field check diagram">
  <figcaption>Compare these three checks before starting: Read nameplates; Total the load. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer
Answer: Total power 900W at 220V draws about 4.1A, 41% of a 10A circuit; even with a 20% margin it fits, but cord gauge and shared load must be checked separately.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Creators and producers working on Light power and circuits: whether one 10A outlet carries three 300W lamps | Follow the four steps and recompute the worked example | Legal advice or hardware repair beyond this page |
| About 300 seconds with Light power and circuits: whether one 10A outlet carries three 300W lamps | Recalculate inputs, formula and retest from the example | Projects without baseline inputs or a way to retest |

## How to do it
1. Read nameplates: record rated watts and volts for every lamp; add 10-15% for ballast or dimmer losses.
2. Total the load: sum lamps, hazer and monitors on the same outlet run, excluding unrelated high-power appliances.
3. Convert to current with margin: I = P / V, multiply by 1.2 and compare with the outlet or breaker rating, staying at or below 80%.
4. Check cable and earth: extension cords must exceed the calculated current, stay uncoiled and clear of door gaps, and use residual-current protection on damp sets.
<a href="../../assets/templates/tool-light-power-calc-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: three 300W lamps on 220V sharing one 10A outlet. Recalc: 3 x 300 = 900W; current 900 / 220 is about 4.09A; 4.09 / 10 is 40.9% of the outlet; with 20% margin 4.09 x 1.2 is about 4.91A, still under the 8A 80% guidance. Retest: clamp the live current and require within 10% of calculation.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| Light power and circuits: whether one 10A outlet carries three 300W lamps step 1: Read nameplates: record rated watts and volts for every lamp; add 10-1 drifts off target | Stop at step 1, check inputs and logged evidence before continuing | Redo step 1 and record one recomputable result |
| Light power and circuits: whether one 10A outlet carries three 300W lamps step 2: Total the load: sum lamps, hazer and monitors on the same outlet run,  drifts off target | Stop at step 2, check inputs and logged evidence before continuing | Redo step 2 and record one recomputable result |
| Light power and circuits: whether one 10A outlet carries three 300W lamps step 3: Convert to current with margin: I = P / V, multiply by 1.2 and compare drifts off target | Stop at step 3, check inputs and logged evidence before continuing | Redo step 3 and record one recomputable result |
| Light power and circuits: whether one 10A outlet carries three 300W lamps step 4: Check cable and earth: extension cords must exceed the calculated curr drifts off target | Stop at step 4, check inputs and logged evidence before continuing | Redo step 4 and record one recomputable result |

## Failure and fix
- Symptom: Read nameplates: record rated watts and volts for every lamp leaves no checkable record; Cause: Step 1 inputs and criteria were skipped; Fix: Redo step 1 with one input, one calculation and one retest.
- Symptom: Total the load: sum lamps, hazer and monitors on the same ou leaves no checkable record; Cause: Step 2 inputs and criteria were skipped; Fix: Redo step 2 with one input, one calculation and one retest.
- Symptom: Convert to current with margin: I = P / V, multiply by 1.2 a leaves no checkable record; Cause: Step 3 inputs and criteria were skipped; Fix: Redo step 3 with one input, one calculation and one retest.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Light power and circuits: whether one 10A outlet carries three 300W lamps step 1: Read nameplates: record rated watts and volts for every lamp; add 10-1 drifts off target", with "Stop at step 1, check inputs and logged evidence before continuing" as the first action and "Redo step 1 and record one recomputable result" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Step 1 done: Read nameplates: record rated watts and volts for every lamp; add 10-15% for ballast or dimmer losses." and note the date, conditions and observed result while running "Read nameplates: record rated watts and volts for every lamp; add 10-15% for ballast or dimmer losses.". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] Step 1 done: Read nameplates: record rated watts and volts for every lamp; add 10-15% for ballast or dimmer losses.
- [ ] Step 2 done: Total the load: sum lamps, hazer and monitors on the same outlet run, excluding unrelated high-power appliances.
- [ ] Step 3 done: Convert to current with margin: I = P / V, multiply by 1.2 and compare with the outlet or breaker rating, staying at or below 80%.
- [ ] Step 4 done: Check cable and earth: extension cords must exceed the calculated current, stay uncoiled and clear of door gaps, and use residual-current protection on damp sets.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Same-site next reads
<a href="../tool-nd-stops-calc/">ND stops: how many stops take 1/1000 to 1/50</a> · <a href="../tool-storage-time-calc/">Card recording time: how long 128GB lasts at 200Mbps</a>
<p>Further reading: <a href="https://tools.tvcn.org/en/article/call-sheet/">Call sheet</a> · <a href="https://tools.tvcn.org/en/article/budget-map/">Budget map</a></p>
<figure class="article-photo" data-media-id="photo-tools-photo-camera-and-video-camera-unsplash" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-photo-camera-and-video-camera-unsplash-400.webp 640w, /assets/media/derived/photo-tools-photo-camera-and-video-camera-unsplash-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-photo-camera-and-video-camera-unsplash-800.webp" alt="Licensed stock context photo related to Light power and circuits: whether one 10A outlet carries three 300W lamps (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Light power and circuits: whether one 10A outlet carries three 300W lamps. <span class="media-credit">Photo: Florian Klauer florianklauer · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
