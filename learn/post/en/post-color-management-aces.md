---
id: post.article.post-color-management-aces.en
site: post
type: article
lang: en
route_role: core
translation_key: post.article.post-color-management-aces
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Multicam colour management: bringing three cameras into one timeline"
summary: "Mixing three camera brands starts by interpreting each clip correctly as Log or Rec.709, then mapping all to one output colour space, matching white balance and exposure with a colour chart and trimming skin shot by shot."
slug: post-color-management-aces
aliases: [post-color-management-aces]
canonical_site: post
canonical_path: /en/article/post-color-management-aces/
status: published
difficulty: advanced
stage: post
format: guide
diagram: /images/diagrams/en/cr-post-color-management-aces-en.svg
diagram_alt: "Four-step check diagram for Multicam colour management: bringing three cameras into one timeline"
diagram_caption: "See multicam colour: three cameras interpreted separately, mapped to one timeline, chart-matched and checked at each cut."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<!-- DEEP_DIVE_START -->
<p>Task: for Multicam colour management: bringing three cameras into one timeline, Four steps unify multicam colour: identify each input colour space, map all into one timeline space, align white balance and exposure with a chart and fine-tune skin clip by clip. Read it to run four steps and recompute one numeric example.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="post-color-management-aces-core">
  <img src="/images/diagrams/en/cr-post-color-management-aces-en.svg" width="1280" height="720" alt="Four-step check diagram for Multicam colour management: bringing three cameras into one timeline">
  <figcaption>See multicam colour: three cameras interpreted separately, mapped to one timeline, chart-matched and checked at each cut.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-color-management-aces-deep-check">
  <img src="/images/diagrams/en/post-post-color-management-aces-check-en.svg" width="1280" height="720" alt="Multicam colour management: bringing three cameras into one  three-step field check diagram">
  <figcaption>Compare these three checks before starting: Identify inputs; Build one timeline. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer
Answer: Four steps unify multicam colour: identify each input colour space, map all into one timeline space, align white balance and exposure with a chart and fine-tune skin clip by clip.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Creators and producers working on Multicam colour management: bringing three cameras into one timeline | Follow the four steps and recompute the worked example | Legal advice or hardware repair beyond this page |
| About 300 seconds with Multicam colour management: bringing three cameras into one timeline | Recalculate inputs, formula and retest from the example | Projects without baseline inputs or a way to retest |

## How to do it
1. Identify inputs: log each camera's colour mode, gamut, gamma and frame rate, and interpret clips with the matching input transform instead of assuming Rec.709.
2. Build one timeline: choose a working space such as DaVinci Wide Gamut or ACES, convert all three cameras into it and render one test shot.
3. Match with a chart: shoot five seconds of a colour chart on each camera, align white balance and saturation on the vectorscope and exposure on the 18% grey patch.
4. Trim skin per shot: set the main camera as skin reference, match secondaries with offset or curves and check skin shifts at cut points stay below a visible threshold.
<a href="../../assets/templates/post-color-management-aces-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: three cameras, one colour chart, five seconds per camera. Recalc: 3 x 5 = 15 seconds of chart footage; check skin once per cut, so a 60-second cut with 12 cuts gets 12 checks; white balance is judged by neutral grey sitting at vectorscope centre. Retest: skin hue difference across cut points stays within five degrees.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| Multicam colour management: bringing three cameras into one timeline step 1: Identify inputs: log each camera's colour mode, gamut, gamma and frame drifts off target | Stop at step 1, check inputs and logged evidence before continuing | Redo step 1 and record one recomputable result |
| Multicam colour management: bringing three cameras into one timeline step 2: Build one timeline: choose a working space such as DaVinci Wide Gamut  drifts off target | Stop at step 2, check inputs and logged evidence before continuing | Redo step 2 and record one recomputable result |
| Multicam colour management: bringing three cameras into one timeline step 3: Match with a chart: shoot five seconds of a colour chart on each camer drifts off target | Stop at step 3, check inputs and logged evidence before continuing | Redo step 3 and record one recomputable result |
| Multicam colour management: bringing three cameras into one timeline step 4: Trim skin per shot: set the main camera as skin reference, match secon drifts off target | Stop at step 4, check inputs and logged evidence before continuing | Redo step 4 and record one recomputable result |

## Failure and fix
- Symptom: Identify inputs: log each camera's colour mode, gamut, gamma leaves no checkable record; Cause: Step 1 inputs and criteria were skipped; Fix: Redo step 1 with one input, one calculation and one retest.
- Symptom: Build one timeline: choose a working space such as DaVinci W leaves no checkable record; Cause: Step 2 inputs and criteria were skipped; Fix: Redo step 2 with one input, one calculation and one retest.
- Symptom: Match with a chart: shoot five seconds of a colour chart on  leaves no checkable record; Cause: Step 3 inputs and criteria were skipped; Fix: Redo step 3 with one input, one calculation and one retest.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Multicam colour management: bringing three cameras into one timeline step 1: Identify inputs: log each camera's colour mode, gamut, gamma and frame drifts off target", with "Stop at step 1, check inputs and logged evidence before continuing" as the first action and "Redo step 1 and record one recomputable result" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Step 1 done: Identify inputs: log each camera's colour mode, gamut, gamma and frame rate, and interpret clips with the matching input transform instead of assuming Rec.709." and note the date, conditions and observed result while running "Identify inputs: log each camera's colour mode, gamut, gamma and frame rate, and interpret clips with the matching input transform instead o". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] Step 1 done: Identify inputs: log each camera's colour mode, gamut, gamma and frame rate, and interpret clips with the matching input transform instead of assuming Rec.709.
- [ ] Step 2 done: Build one timeline: choose a working space such as DaVinci Wide Gamut or ACES, convert all three cameras into it and render one test shot.
- [ ] Step 3 done: Match with a chart: shoot five seconds of a colour chart on each camera, align white balance and saturation on the vectorscope and exposure on the 18% grey patch.
- [ ] Step 4 done: Trim skin per shot: set the main camera as skin reference, match secondaries with offset or curves and check skin shifts at cut points stay below a visible threshold.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Same-site next reads
<a href="../post-roughcut-notes-batch/">Rough-cut feedback: turning 50 notes into ten decisions</a> · <a href="../post-export-bitrate-ladder/">Export bitrate ladder: keeping three versions of one film sharp</a>
<p>Further reading: <a href="https://post.tvcn.org/en/article/rough-cut/">Rough cut</a> · <a href="https://post.tvcn.org/en/article/color/">Color</a></p>
<figure class="article-photo" data-media-id="photo-post-pof-osan-ab-grading-usace-p15141coll5-10495" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-pof-osan-ab-grading-usace-p15141coll5-10495-400.webp 640w, /assets/media/derived/photo-post-pof-osan-ab-grading-usace-p15141coll5-10495-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-pof-osan-ab-grading-usace-p15141coll5-10495-800.webp" alt="Licensed stock context photo related to Multicam colour management: bringing three cameras into one timeline (not a test of this page)" width="1280" height="874" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Multicam colour management: bringing three cameras into one timeline. <span class="media-credit">Photo: Wikimedia Commons contributor · Public Domain · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
