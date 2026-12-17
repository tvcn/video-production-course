---
id: tools.tool.tool-delivery-spec-check.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.tool.tool-delivery-spec-check
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Platform delivery specs: three common vertical rejection causes and fixes"
summary: "When a vertical upload looks crushed or is rejected, check three things first: resolution not 1,080 by 1,920, bitrate too high triggering recompression and audio not AAC stereo at 48kHz; export to platform spec before uploading."
slug: tool-delivery-spec-check
aliases: [tool-delivery-spec-check]
canonical_site: tools
canonical_path: /en/article/tool-delivery-spec-check/
status: published
difficulty: intermediate
stage: delivery
format: guide
diagram: /images/diagrams/en/cr-tool-delivery-spec-check-en.svg
diagram_alt: "Four-step check diagram for Platform delivery specs: three common vertical rejection causes and fixes"
diagram_caption: "See vertical specs: 1,080 by 1,920, 10Mbps about 75MB a minute and 192-pixel top and bottom margins."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [tools.producing.call-sheet, tools.producing.budget-map, tools.camera.camera-choice]
---
<!-- DEEP_DIVE_START -->
<p>Task: for Platform delivery specs: three common vertical rejection causes and fixes, Three vertical checks: 1,080 by 1,920 resolution, bitrate near platform recommendation and AAC 48kHz stereo, with 10% top and bottom safe margins for interface overlays. Read it to run four steps and recompute one numeric example.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="tool-delivery-spec-check-core">
  <img src="/images/diagrams/en/cr-tool-delivery-spec-check-en.svg" width="1280" height="720" alt="Four-step check diagram for Platform delivery specs: three common vertical rejection causes and fixes">
  <figcaption>See vertical specs: 1,080 by 1,920, 10Mbps about 75MB a minute and 192-pixel top and bottom margins.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-delivery-spec-check-deep-check">
  <img src="/images/diagrams/en/tools-tool-delivery-spec-check-check-en.svg" width="1280" height="720" alt="Platform delivery specs: three common vertical rejection cau three-step field check diagram">
  <figcaption>Compare these three checks before starting: Check resolution; Match bitrate. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer
Answer: Three vertical checks: 1,080 by 1,920 resolution, bitrate near platform recommendation and AAC 48kHz stereo, with 10% top and bottom safe margins for interface overlays.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Creators and producers working on Platform delivery specs: three common vertical rejection causes and fixes | Follow the four steps and recompute the worked example | Legal advice or hardware repair beyond this page |
| About 300 seconds with Platform delivery specs: three common vertical rejection causes and fixes | Recalculate inputs, formula and retest from the example | Projects without baseline inputs or a way to retest |

## How to do it
1. Check resolution: export 1,080 by 1,920 at 9:16 with square pixels, never passing 720 by 1,280 off as 1080p and forcing upscaling.
2. Match bitrate: read the platform's current recommended upload bitrate and aim near it rather than blindly pushing 50Mbps, which still gets recompressed.
3. Check audio: confirm AAC, 48kHz and two channels with peaks under -3dBTP so one ear is not silent.
4. Check safe areas: keep titles and captions in the middle area with 10% top and bottom margins, export one preview and confirm overlays do not cover text.
<a href="../../assets/templates/tool-delivery-spec-check-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: 1,080 by 1,920, recommended 10Mbps, 10% top and bottom margins. Recalc: 10% of 1,920 is 192 pixels each, leaving 1,920 - 384 = 1,536 pixels or 80%; near 10Mbps a 60-second file is about 10 x 60 / 8 = 75MB. Retest: in the upload preview no platform button covers title or captions.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| Platform delivery specs: three common vertical rejection causes and fixes step 1: Check resolution: export 1,080 by 1,920 at 9:16 with square pixels, ne drifts off target | Stop at step 1, check inputs and logged evidence before continuing | Redo step 1 and record one recomputable result |
| Platform delivery specs: three common vertical rejection causes and fixes step 2: Match bitrate: read the platform's current recommended upload bitrate  drifts off target | Stop at step 2, check inputs and logged evidence before continuing | Redo step 2 and record one recomputable result |
| Platform delivery specs: three common vertical rejection causes and fixes step 3: Check audio: confirm AAC, 48kHz and two channels with peaks under -3dB drifts off target | Stop at step 3, check inputs and logged evidence before continuing | Redo step 3 and record one recomputable result |
| Platform delivery specs: three common vertical rejection causes and fixes step 4: Check safe areas: keep titles and captions in the middle area with 10% drifts off target | Stop at step 4, check inputs and logged evidence before continuing | Redo step 4 and record one recomputable result |

## Failure and fix
- Symptom: Check resolution: export 1,080 by 1,920 at 9:16 with square  leaves no checkable record; Cause: Step 1 inputs and criteria were skipped; Fix: Redo step 1 with one input, one calculation and one retest.
- Symptom: Match bitrate: read the platform's current recommended uploa leaves no checkable record; Cause: Step 2 inputs and criteria were skipped; Fix: Redo step 2 with one input, one calculation and one retest.
- Symptom: Check audio: confirm AAC, 48kHz and two channels with peaks  leaves no checkable record; Cause: Step 3 inputs and criteria were skipped; Fix: Redo step 3 with one input, one calculation and one retest.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Platform delivery specs: three common vertical rejection causes and fixes step 1: Check resolution: export 1,080 by 1,920 at 9:16 with square pixels, ne drifts off target", with "Stop at step 1, check inputs and logged evidence before continuing" as the first action and "Redo step 1 and record one recomputable result" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Step 1 done: Check resolution: export 1,080 by 1,920 at 9:16 with square pixels, never passing 720 by 1,280 off as 1080p and forcing upscaling." and note the date, conditions and observed result while running "Check resolution: export 1,080 by 1,920 at 9:16 with square pixels, never passing 720 by 1,280 off as 1080p and forcing upscaling.". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] Step 1 done: Check resolution: export 1,080 by 1,920 at 9:16 with square pixels, never passing 720 by 1,280 off as 1080p and forcing upscaling.
- [ ] Step 2 done: Match bitrate: read the platform's current recommended upload bitrate and aim near it rather than blindly pushing 50Mbps, which still gets recompressed.
- [ ] Step 3 done: Check audio: confirm AAC, 48kHz and two channels with peaks under -3dBTP so one ear is not silent.
- [ ] Step 4 done: Check safe areas: keep titles and captions in the middle area with 10% top and bottom margins, export one preview and confirm overlays do not cover text.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Same-site next reads
<a href="../tool-aspect-pixel-calc/">Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16</a> · <a href="../tool-battery-runtime-calc/">Battery runtime math: how many hours four 50Wh packs really power</a>
<p>Further reading: <a href="https://tools.tvcn.org/en/article/call-sheet/">Call sheet</a> · <a href="https://tools.tvcn.org/en/article/budget-map/">Budget map</a></p>
<figure class="article-photo" data-media-id="photo-tools-microphone-poised-above-drums-in-a-cozy-studio-s" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-microphone-poised-above-drums-in-a-cozy-studio-s-400.webp 640w, /assets/media/derived/photo-tools-microphone-poised-above-drums-in-a-cozy-studio-s-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-microphone-poised-above-drums-in-a-cozy-studio-s-800.webp" alt="Licensed stock context photo related to Platform delivery specs: three common vertical rejection causes and fixes (not a test of this page)" width="1280" height="851" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Platform delivery specs: three common vertical rejection causes and fixes. <span class="media-credit">Photo: Shixart1985 · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
