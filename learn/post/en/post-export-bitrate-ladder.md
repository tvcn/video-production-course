---
id: post.article.post-export-bitrate-ladder.en
site: post
type: article
lang: en
route_role: core
translation_key: post.article.post-export-bitrate-ladder
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Export bitrate ladder: keeping three versions of one film sharp"
summary: "Work backwards from platform targets for three exports: keep a ProRes or high-bitrate H.264 master, set separate bitrates for 1080p, 720p and vertical crop, and check captions and title-safe areas per version."
slug: post-export-bitrate-ladder
aliases: [post-export-bitrate-ladder]
canonical_site: post
canonical_path: /en/article/post-export-bitrate-ladder/
status: published
difficulty: advanced
stage: post
format: guide
diagram: /images/diagrams/en/cr-post-export-bitrate-ladder-en.svg
diagram_alt: "Four-step check diagram for Export bitrate ladder: keeping three versions of one film sharp"
diagram_caption: "See the export ladder: a 50Mbps master, 1080p at 12Mbps about 90MB, 720p at 6.4Mbps about 48MB and vertical reframing."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<!-- DEEP_DIVE_START -->
<p>Task: for Export bitrate ladder: keeping three versions of one film sharp, Export ladder: one master plus three platform versions, bitrate set at 80% of platform ceiling, and vertical reframed deliberately instead of center-cropped. Read it to run four steps and recompute one numeric example.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="post-export-bitrate-ladder-core">
  <img src="/images/diagrams/en/cr-post-export-bitrate-ladder-en.svg" width="1280" height="720" alt="Four-step check diagram for Export bitrate ladder: keeping three versions of one film sharp">
  <figcaption>See the export ladder: a 50Mbps master, 1080p at 12Mbps about 90MB, 720p at 6.4Mbps about 48MB and vertical reframing.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-export-bitrate-ladder-deep-check">
  <img src="/images/diagrams/en/post-post-export-bitrate-ladder-check-en.svg" width="1280" height="720" alt="Export bitrate ladder: keeping three versions of one film sh three-step field check diagram">
  <figcaption>Compare these three checks before starting: Make the master; Set bitrates. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer
Answer: Export ladder: one master plus three platform versions, bitrate set at 80% of platform ceiling, and vertical reframed deliberately instead of center-cropped.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Creators and producers working on Export bitrate ladder: keeping three versions of one film sharp | Follow the four steps and recompute the worked example | Legal advice or hardware repair beyond this page |
| About 300 seconds with Export bitrate ladder: keeping three versions of one film sharp | Recalculate inputs, formula and retest from the example | Projects without baseline inputs or a way to retest |

## How to do it
1. Make the master: export a ProRes 422 or 50Mbps-plus H.264 master with one frame of silent head, the source for every platform version.
2. Set bitrates: use 10-12Mbps for 1080p and 5-6Mbps for 720p, about 80% of the platform ceiling, matching source frame rate.
3. Reframe vertical: move the horizontal subject into the 9:16 safe area, rebuild title bars and captions and avoid cropping people or key products.
4. Check every version: watch 30 seconds of high motion and captions in each, check blocking, sync and first frame, and name files with platform, resolution and version.
<a href="../../assets/templates/post-export-bitrate-ladder-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: 1080p ceiling 15Mbps, 720p ceiling 8Mbps, 60-second 50Mbps master. Recalc: 1080p uses 15 x 0.8 = 12Mbps and 12 x 60 / 8 = 90MB; 720p uses 8 x 0.8 = 6.4Mbps and 6.4 x 60 / 8 = 48MB; the master is 50 x 60 / 8 = 375MB. Retest: at 200% zoom high-motion sections in all three show no obvious blocking and audio sync stays within one frame.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| Export bitrate ladder: keeping three versions of one film sharp step 1: Make the master: export a ProRes 422 or 50Mbps-plus H.264 master with  drifts off target | Stop at step 1, check inputs and logged evidence before continuing | Redo step 1 and record one recomputable result |
| Export bitrate ladder: keeping three versions of one film sharp step 2: Set bitrates: use 10-12Mbps for 1080p and 5-6Mbps for 720p, about 80%  drifts off target | Stop at step 2, check inputs and logged evidence before continuing | Redo step 2 and record one recomputable result |
| Export bitrate ladder: keeping three versions of one film sharp step 3: Reframe vertical: move the horizontal subject into the 9:16 safe area, drifts off target | Stop at step 3, check inputs and logged evidence before continuing | Redo step 3 and record one recomputable result |
| Export bitrate ladder: keeping three versions of one film sharp step 4: Check every version: watch 30 seconds of high motion and captions in e drifts off target | Stop at step 4, check inputs and logged evidence before continuing | Redo step 4 and record one recomputable result |

## Failure and fix
- Symptom: Make the master: export a ProRes 422 or 50Mbps-plus H.264 ma leaves no checkable record; Cause: Step 1 inputs and criteria were skipped; Fix: Redo step 1 with one input, one calculation and one retest.
- Symptom: Set bitrates: use 10-12Mbps for 1080p and 5-6Mbps for 720p,  leaves no checkable record; Cause: Step 2 inputs and criteria were skipped; Fix: Redo step 2 with one input, one calculation and one retest.
- Symptom: Reframe vertical: move the horizontal subject into the 9:16  leaves no checkable record; Cause: Step 3 inputs and criteria were skipped; Fix: Redo step 3 with one input, one calculation and one retest.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Export bitrate ladder: keeping three versions of one film sharp step 1: Make the master: export a ProRes 422 or 50Mbps-plus H.264 master with drifts off target", with "Stop at step 1, check inputs and logged evidence before continuing" as the first action and "Redo step 1 and record one recomputable result" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Step 1 done: Make the master: export a ProRes 422 or 50Mbps-plus H.264 master with one frame of silent head, the source for every platform version." and note the date, conditions and observed result while running "Make the master: export a ProRes 422 or 50Mbps-plus H.264 master with one frame of silent head, the source for every platform version.". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] Step 1 done: Make the master: export a ProRes 422 or 50Mbps-plus H.264 master with one frame of silent head, the source for every platform version.
- [ ] Step 2 done: Set bitrates: use 10-12Mbps for 1080p and 5-6Mbps for 720p, about 80% of the platform ceiling, matching source frame rate.
- [ ] Step 3 done: Reframe vertical: move the horizontal subject into the 9:16 safe area, rebuild title bars and captions and avoid cropping people or key products.
- [ ] Step 4 done: Check every version: watch 30 seconds of high motion and captions in each, check blocking, sync and first frame, and name files with platform, resolution and version.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Same-site next reads
<a href="../post-multicam-sync-sample/">Multicam sync: three steps to align four clips with one clap</a> · <a href="../post-audio-repair-denoise/">Do not over-denoise: three parameter ceilings that protect the voice</a>
<p>Further reading: <a href="https://post.tvcn.org/en/article/rough-cut/">Rough cut</a> · <a href="https://post.tvcn.org/en/article/color/">Color</a></p>
<figure class="article-photo" data-media-id="photo-post-marcel-gnauk-from-free-to-use-sounds-recording-s" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-marcel-gnauk-from-free-to-use-sounds-recording-s-400.webp 640w, /assets/media/derived/photo-post-marcel-gnauk-from-free-to-use-sounds-recording-s-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-marcel-gnauk-from-free-to-use-sounds-recording-s-800.webp" alt="Licensed stock context photo related to Export bitrate ladder: keeping three versions of one film sharp (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Export bitrate ladder: keeping three versions of one film sharp. <span class="media-credit">Photo: Free To Use Sounds · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
