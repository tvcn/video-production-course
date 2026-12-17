---
id: tools.tool.tool-audio-gain-staging.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.tool.tool-audio-gain-staging
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Gain staging for location sound: three steps to land peaks at -12dBFS"
summary: "Set location gain in three steps: engage pad if needed, place normal speech peaks at -12dBFS and room tone between -50 and -40dBFS, then verify on headphones without distortion."
slug: tool-audio-gain-staging
aliases: [tool-audio-gain-staging]
canonical_site: tools
canonical_path: /en/article/tool-audio-gain-staging/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/en/cr-tool-audio-gain-staging-en.svg
diagram_alt: "Four-step check diagram for Gain staging for location sound: three steps to land peaks at -12dBFS"
diagram_caption: "See three gain targets: speech peaks at -12dBFS, noise floor below -60dBFS and peaks under -6dBFS."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [tools.producing.call-sheet, tools.producing.budget-map, tools.camera.camera-choice]
---
<!-- DEEP_DIVE_START -->
<p>Task: for Gain staging for location sound: three steps to land peaks at -12dBFS, Set mic pad and input gain so speech peaks reach -12dBFS and noise floor stays below -60dBFS, then lock gain so levels do not ride with the speaker. Read it to run four steps and recompute one numeric example.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="tool-audio-gain-staging-core">
  <img src="/images/diagrams/en/cr-tool-audio-gain-staging-en.svg" width="1280" height="720" alt="Four-step check diagram for Gain staging for location sound: three steps to land peaks at -12dBFS">
  <figcaption>See three gain targets: speech peaks at -12dBFS, noise floor below -60dBFS and peaks under -6dBFS.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-audio-gain-staging-deep-check">
  <img src="/images/diagrams/en/tools-tool-audio-gain-staging-check-en.svg" width="1280" height="720" alt="Gain staging for location sound: three steps to land peaks a three-step field check diagram">
  <figcaption>Compare these three checks before starting: Set pad and power; Normal speech. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer
Answer: Set mic pad and input gain so speech peaks reach -12dBFS and noise floor stays below -60dBFS, then lock gain so levels do not ride with the speaker.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Creators and producers working on Gain staging for location sound: three steps to land peaks at -12dBFS | Follow the four steps and recompute the worked example | Legal advice or hardware repair beyond this page |
| About 300 seconds with Gain staging for location sound: three steps to land peaks at -12dBFS | Recalculate inputs, formula and retest from the example | Projects without baseline inputs or a way to retest |

## How to do it
1. Set pad and power: match the mic sensitivity with a -10dB pad or low gain setting, and confirm 48V phantom or wireless receiver output matches.
2. Normal speech: ask the subject to speak 10 seconds at normal volume and turn input gain until peaks sit near -12dBFS, below the yellow zone.
3. Check noise and headroom: listen to 10 quiet seconds with noise below -60dBFS and keep the loudest laugh under -6dBFS to avoid clipping.
4. Lock gain and replay: switch off auto level, record 30 seconds, monitor on headphones for sibilance and plosives, and log the knob position.
<a href="../../assets/templates/tool-audio-gain-staging-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: target speech peak -12dBFS, noise floor cap -60dBFS, max peak -6dBFS. Recalc: headroom from speech to loudest laugh is -6 minus -12 = 6dB; dynamic range from noise to speech is -12 minus -60 = 48dB; every 6 dB of input gain doubles level, so set pad before turning the knob. Retest: replay 30 seconds and confirm peaks within 3dB of -12dBFS with no red clipping.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| Gain staging for location sound: three steps to land peaks at -12dBFS step 1: Set pad and power: match the mic sensitivity with a -10dB pad or low g drifts off target | Stop at step 1, check inputs and logged evidence before continuing | Redo step 1 and record one recomputable result |
| Gain staging for location sound: three steps to land peaks at -12dBFS step 2: Normal speech: ask the subject to speak 10 seconds at normal volume an drifts off target | Stop at step 2, check inputs and logged evidence before continuing | Redo step 2 and record one recomputable result |
| Gain staging for location sound: three steps to land peaks at -12dBFS step 3: Check noise and headroom: listen to 10 quiet seconds with noise below  drifts off target | Stop at step 3, check inputs and logged evidence before continuing | Redo step 3 and record one recomputable result |
| Gain staging for location sound: three steps to land peaks at -12dBFS step 4: Lock gain and replay: switch off auto level, record 30 seconds, monito drifts off target | Stop at step 4, check inputs and logged evidence before continuing | Redo step 4 and record one recomputable result |

## Failure and fix
- Symptom: Set pad and power: match the mic sensitivity with a -10dB pa leaves no checkable record; Cause: Step 1 inputs and criteria were skipped; Fix: Redo step 1 with one input, one calculation and one retest.
- Symptom: Normal speech: ask the subject to speak 10 seconds at normal leaves no checkable record; Cause: Step 2 inputs and criteria were skipped; Fix: Redo step 2 with one input, one calculation and one retest.
- Symptom: Check noise and headroom: listen to 10 quiet seconds with no leaves no checkable record; Cause: Step 3 inputs and criteria were skipped; Fix: Redo step 3 with one input, one calculation and one retest.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Gain staging for location sound: three steps to land peaks at -12dBFS step 1: Set pad and power: match the mic sensitivity with a -10dB pad or low g drifts off target", with "Stop at step 1, check inputs and logged evidence before continuing" as the first action and "Redo step 1 and record one recomputable result" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Step 1 done: Set pad and power: match the mic sensitivity with a -10dB pad or low gain setting, and confirm 48V phantom or wireless receiver output matches." and note the date, conditions and observed result while running "Set pad and power: match the mic sensitivity with a -10dB pad or low gain setting, and confirm 48V phantom or wireless receiver output match". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] Step 1 done: Set pad and power: match the mic sensitivity with a -10dB pad or low gain setting, and confirm 48V phantom or wireless receiver output matches.
- [ ] Step 2 done: Normal speech: ask the subject to speak 10 seconds at normal volume and turn input gain until peaks sit near -12dBFS, below the yellow zone.
- [ ] Step 3 done: Check noise and headroom: listen to 10 quiet seconds with noise below -60dBFS and keep the loudest laugh under -6dBFS to avoid clipping.
- [ ] Step 4 done: Lock gain and replay: switch off auto level, record 30 seconds, monitor on headphones for sibilance and plosives, and log the knob position.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Same-site next reads
<a href="../tool-tripod-load-calc/">Tripod load and wind: whether a 10kg head safely carries a 6kg camera</a> · <a href="../tool-lav-visibility-check/">Lav mic concealment: three collar types and the rub test</a>
<p>Further reading: <a href="https://tools.tvcn.org/en/article/call-sheet/">Call sheet</a> · <a href="https://tools.tvcn.org/en/article/budget-map/">Budget map</a></p>
<figure class="article-photo" data-media-id="photo-tools-wooden-camera-zip-box-pro" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-wooden-camera-zip-box-pro-400.webp 640w, /assets/media/derived/photo-tools-wooden-camera-zip-box-pro-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-wooden-camera-zip-box-pro-800.webp" alt="Licensed stock context photo related to Gain staging for location sound: three steps to land peaks at -12dBFS (not a test of this page)" width="1280" height="927" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Gain staging for location sound: three steps to land peaks at -12dBFS. <span class="media-credit">Photo: MariahMartinez1 · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
