---
id: tools.capability.slider.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.slider
translation_status: reviewed
title: 'Slider: Start and Stop Quietly'
summary: A slider exposes its start and stop; ease in, move evenly, ease out, and
  keep wheel noise off dialogue.
slug: slider
aliases:
- slider
canonical_site: tools
canonical_path: /en/article/slider/
status: published
diagram: /images/diagrams/en/slider.svg
diagram_alt: 'Structure diagram for Slider: Start and Stop Quietly.'
diagram_caption: Watch "Put a cup of water on the slider" and "Play back for wheel
  noise."; judge whether the spec maps to one concrete shooting problem.
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.tutorial.slider-shot, tools.capability.softbox, shoot.camera.composition]
source_kind: experience
content_type: practical-guide
---
<p>A slider exposes its start and stop; ease in, move evenly, ease out, and keep wheel noise off dialogue. Whether a move looks good comes down to its two ends — anyone can push the middle at a steady speed, but a sharp start tips both the frame and the cup. This page uses one cup of water and one playback to check "steady image" and "clean sound" separately.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="slider-core">
  <img src="/images/diagrams/en/slider.svg" alt="Structure diagram for Slider: Start and Stop Quietly.">
  <figcaption>Watch "Put a cup of water on the slider" and "Play back for wheel noise."; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="buy-tripod-fluid-core">
  <img src="/images/diagrams/en/buy-tripod-fluid.svg" width="1280" height="720" alt="Comparison diagram of Slider: Start and Stop Quietly and Buying a Fluid Head: Drag, Counterbalance, and Return.">
  <figcaption>Compare <a href="https://tools.tvcn.org/en/article/buy-tripod-fluid/">Buying a Fluid Head: Drag, Counterbalance, and Return</a>: see how a fluid head's drag, counterbalance and return make starts and stops smooth, then verify here that your slider starts slowly, travels evenly and stops gently; wheel noise in the dialogue does not count.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<!-- DEEP_DIVE_START -->

## Start with the answer

Task: use a cup of water to test the start and stop, and one playback to test the sound, then judge whether this slider works for the scene you are about to shoot.

Conclusion: ease in, move evenly, ease out — the hardest part, the start and stop, is checked with a cup of water: no spill, no shake, then it passes. Sound is a separate matter: if wheel noise gets into dialogue, a steady image does not make the take usable. Judge the two on their own; do not let "the image looks fine" cover "there is noise in the sound".

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| A controlled short move within the rail's length | Shot distance versus rail length | For long distance, speed or uneven ground, use a gimbal or vehicle rig; do not build a rail for one pan |
| Start and stop quality | A cup of water on the slider, eased in and out | Shoving with the wrist tips both cup and frame at the start |
| Sound environment | Playback for wheel noise over dialogue | Ignoring wheel noise on an interior dialogue scene surfaces only in post |
| Source boundary | Experience note at the foot of the page | This page does not cover a specific model's price, firmware compatibility or unit-level QC |

## Do this

1. Choose rail length by the heaviest rig; confirm the shot distance first, do not buy the longest — longer rails are harder to level.
2. Put a cup of water on the carriage and ease in, travel evenly, and ease out once each; watch for spill and shake.
3. Do one dry run and, on playback, listen on headphones for wheel noise over dialogue.
4. If there is noise, lay a towel on the rail or switch to silent wheels, then record again for a before/after comparison.

## Worked example

Conditions: a TVCN composite exercise, not a client case or a lab test. 1 rail, 1 cup of water and 1 interior dialogue playback; choose the rail by the heaviest rig, ease in, travel and ease out in 1 pass each, then dry-run once with headphones for wheel noise.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Measure the move distance, choose 1 rail by the heaviest rig and level it | The rail covers the distance and the 1 used section is level |
| 2 | Put the cup on the slider and ease in, travel and ease out in 1 pass each | 0 spills and 0 visible shake across 3 phases |
| 3 | Dry-run once with headphones and play back for wheel noise | 1 record states whether wheel noise reaches dialogue |
| 4 | Lay a towel or change to silent wheels and re-record once | 2 takes compare and dialogue has 0 wheel-noise masking |
| 5 | Push hard with the wrist once as a failure check | Water spills and the frame shakes, giving 2 versions against step 2 |

Failure contrast: if step 5 spills water and shakes the frame, acceleration was too steep with the wrist. Use the whole arm at even speed with a slow start and stop and redo the cup test in 1 pass; post stabilisation will not rescue it.
Final decision: 0 spills across 3 phases and 0 wheel noise in dialogue; both must pass or fix the pushing technique and the noise first.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 1, 1, 1, 1, 1 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| The frame jolts and the cup sloshes at the ends | Ease in and out; move the carriage with the whole forearm at even speed | Shorten the travel so the ends fall outside the frame | Cup test does not spill; playback shows no shake |
| Wheel noise covers dialogue on playback | Lay a towel or switch to silent wheels, then re-record | Move the rail further away or pick a quieter position | Headphone playback: dialogue is clear, with a before/after |
| The move exceeds the rail's length | Switch to a gimbal or vehicle rig | Break into segments and cut | One move covers the distance without a spliced-together path |
| A longer rail is harder to level and the frame drifts | Shorten the rail to the distance actually used | Level only the section in use | The cup does not drift to one side along the full move |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| A sharp start tips both frame and cup | Pushed with the wrist; acceleration is too steep | Use the whole forearm at even speed, ease in and out, redo the cup test |
| Wheel noise is found in dialogue in post | No headphone playback on set, so the noise went unnoticed | Do a headphone dry run on set; lay a towel or use silent wheels |
| The frame drifts or bobs midway | The rail is not level or the ground is uneven | Level only the section in use, or switch to a gimbal |
| Half an hour spent building a rail for one move | The scene does not suit a slider | Use a gimbal or vehicle rig for long or fast moves |

## When not to use a slider

A slider is good at controlled, short, steady lateral moves; it is poor at long distances, fast movement and uneven ground. To follow someone walking or move over rough outdoor ground, a gimbal or vehicle rig is better — a slider must be set up and levelled and takes up space, a cost far above the little smoothness it adds. Ask first about the distance and the ground: if the rail is too short or levelling takes ages, do not build it. Spending half an hour on a rail for one pan costs the whole shoot's schedule.

## Check

- [ ] Cup test: ease in, travel evenly, ease out with no spill and no shake
- [ ] Headphone playback: wheel noise does not reach dialogue
- [ ] With noise, a towel or silent wheels were used with a before/after
- [ ] Rail length covers the shot distance and is levelled
- [ ] Decided whether this scene warrants a slider, or a gimbal/vehicle rig instead

## Reusable output

<a href="../../assets/templates/slider-record.en.md" download>Download the Slider: Start and Stop Quietly work record (Markdown)</a>

The template carries distance and payload notes, a cup test, a headphone-listening column and pushing-technique notes. Record only observable facts; do not use verdicts like "smooth" or "steady" that no one can check.

## Limits

- This page draws on anonymised, composite gear trials and on-set playbacks, not a laboratory test, and does not correspond to any single model.
- It does not cover a specific model's price, warranty, firmware compatibility or unit-level QC; check official specs, rental-house tests and return terms.
- The cup test and headphone playback are judgement examples, not universal standards; use the target scene's ground and sound environment.
- Rail length, ground and shot duration change the choice; accept against playback and delivery standards on set.

> Intent split: this page covers the practical details of "Slider: Start and Stop Quietly"; start with <a href="https://tools.tvcn.org/article/gimbal-balance/">Gimbal Balance: Five Minutes Before Power</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Slider: Start and Stop Quietly checked the conclusion and limits sections, 0 boundary bullets, 25 table rows, 5 checklist items, 2 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.

## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | Input or condition (confirm by: Where to confirm) |
| Equipment and setting | Choose rail length by the heaviest rig |
| Observed result | Cup test: ease in, travel evenly, ease out with no spill and no shake |
| Failure condition | the page no longer applies when conditions change or checks fail |



<figure class="article-photo" data-media-id="photo-tools-aphrodisias-theatre-stage-edge-057" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-aphrodisias-theatre-stage-edge-057-400.webp 640w, /assets/media/derived/photo-tools-aphrodisias-theatre-stage-edge-057-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-aphrodisias-theatre-stage-edge-057-800.webp" alt="Licensed stock context photo related to Slider: Start and Stop Quietly (not a test of this page)" width="1280" height="865" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Slider: Start and Stop Quietly. <span class="media-credit">Photo: Dosseman · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
Read [Edit, Grade & Sound](https://tvcn.org/en/article/path-post/) upstream, [Cut Points: Hand Off Information, Action, Eye Line and Sound](https://post.tvcn.org/en/article/cutting-points/) downstream and [Fluid Head: Pan and Tilt Need Drag](https://tools.tvcn.org/en/article/fluid-head/) sideways.

## Experience note

Experience note: this page draws on anonymised, composite gear trials and on-set playbacks, under the listed rail and carriage once indoors and once outdoors; it covers the selection and use limits of "Slider: Start and Stop Quietly", not an external laboratory test, unlisted models, unit-level QC, warranty/rental contracts or safety certification. The cup test and headphone playback in the text are judgement examples, not measurements.

<!-- SOURCES_END -->

