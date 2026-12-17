---
id: post.article.post-hdr-deliver-simul.en
site: post
type: article
lang: en
route_role: core
translation_key: post.article.post-hdr-deliver-simul
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Simultaneous HDR and SDR delivery: four checks from one timeline"
summary: "Deliver HDR and SDR from one timeline through four checks: lock the HDR master first, use a colour-managed transform to SDR, inspect highlight roll-off and skin shot by shot, then compare peak luminance between versions."
slug: post-hdr-deliver-simul
aliases: [post-hdr-deliver-simul]
canonical_site: post
canonical_path: /en/article/post-hdr-deliver-simul/
status: published
difficulty: advanced
stage: delivery
format: guide
diagram: /images/diagrams/en/cr-post-hdr-deliver-simul-en.svg
diagram_alt: "Four-step check diagram for Simultaneous HDR and SDR delivery: four checks from one timeline"
diagram_caption: "See HDR/SDR delivery: a 1,000-nit master and 100-nit transform at ten-to-one, with six frames checked for highlights and skin."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<!-- DEEP_DIVE_START -->
<p>Task: for Simultaneous HDR and SDR delivery: four checks from one timeline, Master HDR first: grade in HDR, render SDR through colour management, then check highlights, skin, subtitle brightness and peak nits in both versions. Read it to run four steps and recompute one numeric example.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="post-hdr-deliver-simul-core">
  <img src="/images/diagrams/en/cr-post-hdr-deliver-simul-en.svg" width="1280" height="720" alt="Four-step check diagram for Simultaneous HDR and SDR delivery: four checks from one timeline">
  <figcaption>See HDR/SDR delivery: a 1,000-nit master and 100-nit transform at ten-to-one, with six frames checked for highlights and skin.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-hdr-deliver-simul-deep-check">
  <img src="/images/diagrams/en/post-post-hdr-deliver-simul-check-en.svg" width="1280" height="720" alt="Simultaneous HDR and SDR delivery: four checks from one time three-step field check diagram">
  <figcaption>Compare these three checks before starting: Lock the master; Build the transform. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer
Answer: Master HDR first: grade in HDR, render SDR through colour management, then check highlights, skin, subtitle brightness and peak nits in both versions.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Creators and producers working on Simultaneous HDR and SDR delivery: four checks from one timeline | Follow the four steps and recompute the worked example | Legal advice or hardware repair beyond this page |
| About 300 seconds with Simultaneous HDR and SDR delivery: four checks from one timeline | Recalculate inputs, formula and retest from the example | Projects without baseline inputs or a way to retest |

## How to do it
1. Lock the master: finish grading in the HDR timeline, check scopes and confirm highlight peaks stay within the delivery cap, such as a 1,000-nit master limit.
2. Build the transform: convert HDR to SDR through project colour management or an official LUT targeting Rec.709 gamma 2.4 instead of manually crushing contrast.
3. Review shot by shot: inspect windows, lamps and skin tones, checking clipped highlights in SDR and washed-out shadows in HDR.
4. Compare both versions: export one HDR and one SDR file, log peak nits, average luminance and subtitle white level, and play both through.
<a href="../../assets/templates/post-hdr-deliver-simul-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: HDR master peak 1,000 nits, SDR target peak 100 nits, 60-second runtime. Recalc: peak ratio 1,000 / 100 = 10; when HDR peaks at 85%, 850 nits, SDR should map near 85 nits within 5 nits; shot checks sample two windows, two lamps and two skin shots, six frames. Retest: compare the six on scopes and log highlight and skin deviations.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| Simultaneous HDR and SDR delivery: four checks from one timeline step 1: Lock the master: finish grading in the HDR timeline, check scopes and  drifts off target | Stop at step 1, check inputs and logged evidence before continuing | Redo step 1 and record one recomputable result |
| Simultaneous HDR and SDR delivery: four checks from one timeline step 2: Build the transform: convert HDR to SDR through project colour managem drifts off target | Stop at step 2, check inputs and logged evidence before continuing | Redo step 2 and record one recomputable result |
| Simultaneous HDR and SDR delivery: four checks from one timeline step 3: Review shot by shot: inspect windows, lamps and skin tones, checking c drifts off target | Stop at step 3, check inputs and logged evidence before continuing | Redo step 3 and record one recomputable result |
| Simultaneous HDR and SDR delivery: four checks from one timeline step 4: Compare both versions: export one HDR and one SDR file, log peak nits, drifts off target | Stop at step 4, check inputs and logged evidence before continuing | Redo step 4 and record one recomputable result |

## Failure and fix
- Symptom: Lock the master: finish grading in the HDR timeline, check s leaves no checkable record; Cause: Step 1 inputs and criteria were skipped; Fix: Redo step 1 with one input, one calculation and one retest.
- Symptom: Build the transform: convert HDR to SDR through project colo leaves no checkable record; Cause: Step 2 inputs and criteria were skipped; Fix: Redo step 2 with one input, one calculation and one retest.
- Symptom: Review shot by shot: inspect windows, lamps and skin tones,  leaves no checkable record; Cause: Step 3 inputs and criteria were skipped; Fix: Redo step 3 with one input, one calculation and one retest.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Simultaneous HDR and SDR delivery: four checks from one timeline step 1: Lock the master: finish grading in the HDR timeline, check scopes and drifts off target", with "Stop at step 1, check inputs and logged evidence before continuing" as the first action and "Redo step 1 and record one recomputable result" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Step 1 done: Lock the master: finish grading in the HDR timeline, check scopes and confirm highlight peaks stay within the delivery cap, such as a 1,000-nit master limit." and note the date, conditions and observed result while running "Lock the master: finish grading in the HDR timeline, check scopes and confirm highlight peaks stay within the delivery cap, such as a 1,000-". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] Step 1 done: Lock the master: finish grading in the HDR timeline, check scopes and confirm highlight peaks stay within the delivery cap, such as a 1,000-nit master limit.
- [ ] Step 2 done: Build the transform: convert HDR to SDR through project colour management or an official LUT targeting Rec.709 gamma 2.4 instead of manually crushing contrast.
- [ ] Step 3 done: Review shot by shot: inspect windows, lamps and skin tones, checking clipped highlights in SDR and washed-out shadows in HDR.
- [ ] Step 4 done: Compare both versions: export one HDR and one SDR file, log peak nits, average luminance and subtitle white level, and play both through.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Same-site next reads
<a href="../post-dolby-atmos-stereo/">Immersive mix to stereo: three steps so 5.1 does not collapse</a> · <a href="../post-proxy-crash-recovery/">Edit crash recovery: autosave, proxies and backup as three layers</a>
<p>Further reading: <a href="https://post.tvcn.org/en/article/rough-cut/">Rough cut</a> · <a href="https://post.tvcn.org/en/article/color/">Color</a></p>
<figure class="article-photo" data-media-id="photo-post-red-rose-in-a-basket-no-edits-perform-post-produ" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-red-rose-in-a-basket-no-edits-perform-post-produ-400.webp 640w, /assets/media/derived/photo-post-red-rose-in-a-basket-no-edits-perform-post-produ-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-red-rose-in-a-basket-no-edits-perform-post-produ-800.webp" alt="Licensed stock context photo related to Simultaneous HDR and SDR delivery: four checks from one timeline (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Simultaneous HDR and SDR delivery: four checks from one timeline. <span class="media-credit">Photo: Sabalo22 · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
