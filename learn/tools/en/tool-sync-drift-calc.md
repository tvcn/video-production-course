---
id: tools.tool.tool-sync-drift-calc.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.tool.tool-sync-drift-calc
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Sync drift math: how many frames 24fps and 23.976fps drift apart"
summary: "Dual-system audio can drift even with matching sample rates: interpreting 24fps footage at 23.976 shifts one frame per 1,000, about 0.6 seconds over ten minutes, so set one frame rate before editing."
slug: tool-sync-drift-calc
aliases: [tool-sync-drift-calc]
canonical_site: tools
canonical_path: /en/article/tool-sync-drift-calc/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/en/cr-tool-sync-drift-calc-en.svg
diagram_alt: "Four-step check diagram for Sync drift math: how many frames 24fps and 23.976fps drift apart"
diagram_caption: "See drift math: 24fps in a 23.976 timeline drifts 14.4 frames, about 0.6 seconds, over ten minutes."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [tools.producing.call-sheet, tools.producing.budget-map, tools.camera.camera-choice]
---
<!-- DEEP_DIVE_START -->
<p>Task: for Sync drift math: how many frames 24fps and 23.976fps drift apart, The 24 versus 23.976 frame-rate gap is 0.1%, one frame per 1,000; ten minutes at 24fps is 14,400 frames, drifting about 14.4 frames or 0.6 seconds. Read it to run four steps and recompute one numeric example.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="tool-sync-drift-calc-core">
  <img src="/images/diagrams/en/cr-tool-sync-drift-calc-en.svg" width="1280" height="720" alt="Four-step check diagram for Sync drift math: how many frames 24fps and 23.976fps drift apart">
  <figcaption>See drift math: 24fps in a 23.976 timeline drifts 14.4 frames, about 0.6 seconds, over ten minutes.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-sync-drift-calc-deep-check">
  <img src="/images/diagrams/en/tools-tool-sync-drift-calc-check-en.svg" width="1280" height="720" alt="Sync drift math: how many frames 24fps and 23.976fps drift a three-step field check diagram">
  <figcaption>Compare these three checks before starting: Check project frame rate; Compute expected drift. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer
Answer: The 24 versus 23.976 frame-rate gap is 0.1%, one frame per 1,000; ten minutes at 24fps is 14,400 frames, drifting about 14.4 frames or 0.6 seconds.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Creators and producers working on Sync drift math: how many frames 24fps and 23.976fps drift apart | Follow the four steps and recompute the worked example | Legal advice or hardware repair beyond this page |
| About 300 seconds with Sync drift math: how many frames 24fps and 23.976fps drift apart | Recalculate inputs, formula and retest from the example | Projects without baseline inputs or a way to retest |

## How to do it
1. Check project frame rate: confirm the sequence frame rate matches the camera; never mix 24 and 23.976 in one sequence.
2. Compute expected drift: duration in seconds x frame rate x 0.001 gives drifted frames; ten minutes at 24fps is 600 x 24 x 0.001 = 14.4 frames.
3. Clap-check head and tail: clap once at the start and again near nine minutes, then compare waveform or lip sync against the predicted drift.
4. Correct or relink: if drift exceeds one and a half frames, reinterpret footage at the correct frame rate or regenerate matching proxies and relink.
<a href="../../assets/templates/tool-sync-drift-calc-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: 24fps camera footage in a 23.976 sequence for ten minutes. Recalc: 600 x 24 = 14,400 frames; rate gap 24 - 23.976 = 0.024fps, times 600 = 14.4 frames; 14.4 / 24 = 0.6 seconds. Retest: the nine-minute clap should sit about 14 frames off the start, and after correction both claps stay within one frame.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| Sync drift math: how many frames 24fps and 23.976fps drift apart step 1: Check project frame rate: confirm the sequence frame rate matches the  drifts off target | Stop at step 1, check inputs and logged evidence before continuing | Redo step 1 and record one recomputable result |
| Sync drift math: how many frames 24fps and 23.976fps drift apart step 2: Compute expected drift: duration in seconds x frame rate x 0.001 gives drifts off target | Stop at step 2, check inputs and logged evidence before continuing | Redo step 2 and record one recomputable result |
| Sync drift math: how many frames 24fps and 23.976fps drift apart step 3: Clap-check head and tail: clap once at the start and again near nine m drifts off target | Stop at step 3, check inputs and logged evidence before continuing | Redo step 3 and record one recomputable result |
| Sync drift math: how many frames 24fps and 23.976fps drift apart step 4: Correct or relink: if drift exceeds one and a half frames, reinterpret drifts off target | Stop at step 4, check inputs and logged evidence before continuing | Redo step 4 and record one recomputable result |

## Failure and fix
- Symptom: Check project frame rate: confirm the sequence frame rate ma leaves no checkable record; Cause: Step 1 inputs and criteria were skipped; Fix: Redo step 1 with one input, one calculation and one retest.
- Symptom: Compute expected drift: duration in seconds x frame rate x 0 leaves no checkable record; Cause: Step 2 inputs and criteria were skipped; Fix: Redo step 2 with one input, one calculation and one retest.
- Symptom: Clap-check head and tail: clap once at the start and again n leaves no checkable record; Cause: Step 3 inputs and criteria were skipped; Fix: Redo step 3 with one input, one calculation and one retest.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Sync drift math: how many frames 24fps and 23.976fps drift apart step 1: Check project frame rate: confirm the sequence frame rate matches the drifts off target", with "Stop at step 1, check inputs and logged evidence before continuing" as the first action and "Redo step 1 and record one recomputable result" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Step 1 done: Check project frame rate: confirm the sequence frame rate matches the camera; never mix 24 and 23.976 in one sequence." and note the date, conditions and observed result while running "Check project frame rate: confirm the sequence frame rate matches the camera; never mix 24 and 23.976 in one sequence.". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] Step 1 done: Check project frame rate: confirm the sequence frame rate matches the camera; never mix 24 and 23.976 in one sequence.
- [ ] Step 2 done: Compute expected drift: duration in seconds x frame rate x 0.001 gives drifted frames; ten minutes at 24fps is 600 x 24 x 0.001 = 14.4 frames.
- [ ] Step 3 done: Clap-check head and tail: clap once at the start and again near nine minutes, then compare waveform or lip sync against the predicted drift.
- [ ] Step 4 done: Correct or relink: if drift exceeds one and a half frames, reinterpret footage at the correct frame rate or regenerate matching proxies and relink.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Same-site next reads
<a href="../tool-monitor-brightness-calc/">Monitor brightness: choosing 1,000 or 2,000 nits from ambient light</a> · <a href="../tool-crew-rate-calc/">Small-crew quoting: pricing three people for two shoot days without losing money</a>
<p>Further reading: <a href="https://tools.tvcn.org/en/article/call-sheet/">Call sheet</a> · <a href="https://tools.tvcn.org/en/article/budget-map/">Budget map</a></p>
<figure class="article-photo" data-media-id="photo-tools-sennheiser-evolution-wireless-handheld-microphon" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-sennheiser-evolution-wireless-handheld-microphon-400.webp 640w, /assets/media/derived/photo-tools-sennheiser-evolution-wireless-handheld-microphon-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-sennheiser-evolution-wireless-handheld-microphon-800.webp" alt="Licensed stock context photo related to Sync drift math: how many frames 24fps and 23.976fps drift apart (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Sync drift math: how many frames 24fps and 23.976fps drift apart. <span class="media-credit">Photo: A S M Jobaer · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
