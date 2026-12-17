---
id: post.article.post-deliver-ffmpeg-check.en
site: post
type: article
lang: en
route_role: core
translation_key: post.article.post-deliver-ffmpeg-check
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Technical delivery check: four parameters that catch a broken master"
summary: "Never trust a player that opens: check resolution and frame rate, audio sample rate and channels, duration, and codec bitrate with container, and re-export if any item misses the spec sheet."
slug: post-deliver-ffmpeg-check
aliases: [post-deliver-ffmpeg-check]
canonical_site: post
canonical_path: /en/article/post-deliver-ffmpeg-check/
status: published
difficulty: intermediate
stage: delivery
format: guide
diagram: /images/diagrams/en/cr-post-deliver-ffmpeg-check-en.svg
diagram_alt: "Four-step check diagram for Technical delivery check: four parameters that catch a broken master"
diagram_caption: "See technical delivery checks: 1080p25, 48kHz stereo, 60 seconds, about 90MB video plus 11.5MB audio."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<!-- DEEP_DIVE_START -->
<p>Task: for Technical delivery check: four parameters that catch a broken master, Four technical checks: resolution and frame rate, audio sample rate and channels, duration, and codec, bitrate and container, ticked against the delivery spec. Read it to run four steps and recompute one numeric example.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="post-deliver-ffmpeg-check-core">
  <img src="/images/diagrams/en/cr-post-deliver-ffmpeg-check-en.svg" width="1280" height="720" alt="Four-step check diagram for Technical delivery check: four parameters that catch a broken master">
  <figcaption>See technical delivery checks: 1080p25, 48kHz stereo, 60 seconds, about 90MB video plus 11.5MB audio.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-deliver-ffmpeg-check-deep-check">
  <img src="/images/diagrams/en/post-post-deliver-ffmpeg-check-check-en.svg" width="1280" height="720" alt="Technical delivery check: four parameters that catch a broke three-step field check diagram">
  <figcaption>Compare these three checks before starting: Read the spec; Read the file. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer
Answer: Four technical checks: resolution and frame rate, audio sample rate and channels, duration, and codec, bitrate and container, ticked against the delivery spec.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Creators and producers working on Technical delivery check: four parameters that catch a broken master | Follow the four steps and recompute the worked example | Legal advice or hardware repair beyond this page |
| About 300 seconds with Technical delivery check: four parameters that catch a broken master | Recalculate inputs, formula and retest from the example | Projects without baseline inputs or a way to retest |

## How to do it
1. Read the spec: get the platform or client delivery spec first, noting target resolution, frame rate, video codec, 48kHz stereo audio and MP4 container.
2. Read the file: pull actual values with a media info tool or command line instead of trusting an export preset name.
3. Compare every item: match four groups against spec, listening for a pop in the first second and checking the tail for an extra second of black.
4. Keep a record: put filename, parameters, duration and checker into the delivery list so client acceptance maps directly.
<a href="../../assets/templates/post-deliver-ffmpeg-check-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: target 1,920 by 1,080, 25fps, 48kHz stereo, 60 seconds, H.264 at 12Mbps. Recalc: video about 12 x 60 / 8 = 90MB; audio 48kHz x 2 x 16 bit = 1.536Mbps, about 11.5MB over 60 seconds; total about 13.5Mbps. Retest: read the four parameter groups against the spec and confirm no extra black frames at head or tail.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| Technical delivery check: four parameters that catch a broken master step 1: Read the spec: get the platform or client delivery spec first, noting  drifts off target | Stop at step 1, check inputs and logged evidence before continuing | Redo step 1 and record one recomputable result |
| Technical delivery check: four parameters that catch a broken master step 2: Read the file: pull actual values with a media info tool or command li drifts off target | Stop at step 2, check inputs and logged evidence before continuing | Redo step 2 and record one recomputable result |
| Technical delivery check: four parameters that catch a broken master step 3: Compare every item: match four groups against spec, listening for a po drifts off target | Stop at step 3, check inputs and logged evidence before continuing | Redo step 3 and record one recomputable result |
| Technical delivery check: four parameters that catch a broken master step 4: Keep a record: put filename, parameters, duration and checker into the drifts off target | Stop at step 4, check inputs and logged evidence before continuing | Redo step 4 and record one recomputable result |

## Failure and fix
- Symptom: Read the spec: get the platform or client delivery spec firs leaves no checkable record; Cause: Step 1 inputs and criteria were skipped; Fix: Redo step 1 with one input, one calculation and one retest.
- Symptom: Read the file: pull actual values with a media info tool or  leaves no checkable record; Cause: Step 2 inputs and criteria were skipped; Fix: Redo step 2 with one input, one calculation and one retest.
- Symptom: Compare every item: match four groups against spec, listenin leaves no checkable record; Cause: Step 3 inputs and criteria were skipped; Fix: Redo step 3 with one input, one calculation and one retest.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Technical delivery check: four parameters that catch a broken master step 1: Read the spec: get the platform or client delivery spec first, noting drifts off target", with "Stop at step 1, check inputs and logged evidence before continuing" as the first action and "Redo step 1 and record one recomputable result" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Step 1 done: Read the spec: get the platform or client delivery spec first, noting target resolution, frame rate, video codec, 48kHz stereo audio and MP4 container." and note the date, conditions and observed result while running "Read the spec: get the platform or client delivery spec first, noting target resolution, frame rate, video codec, 48kHz stereo audio and MP4". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] Step 1 done: Read the spec: get the platform or client delivery spec first, noting target resolution, frame rate, video codec, 48kHz stereo audio and MP4 container.
- [ ] Step 2 done: Read the file: pull actual values with a media info tool or command line instead of trusting an export preset name.
- [ ] Step 3 done: Compare every item: match four groups against spec, listening for a pop in the first second and checking the tail for an extra second of black.
- [ ] Step 4 done: Keep a record: put filename, parameters, duration and checker into the delivery list so client acceptance maps directly.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Same-site next reads
<a href="../post-titlesafe-thumbnail/">Short-video covers: title safe areas across three crops</a> · <a href="../post-archive-lto-verify/">Cold archive verification: whether LTO or a hard drive still reads after three years</a>
<p>Further reading: <a href="https://post.tvcn.org/en/article/rough-cut/">Rough cut</a> · <a href="https://post.tvcn.org/en/article/color/">Color</a></p>
<figure class="article-photo" data-media-id="photo-post-studio-workshop-in-abramtsevo" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-studio-workshop-in-abramtsevo-400.webp 640w, /assets/media/derived/photo-post-studio-workshop-in-abramtsevo-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-studio-workshop-in-abramtsevo-800.webp" alt="Licensed stock context photo related to Technical delivery check: four parameters that catch a broken master (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Technical delivery check: four parameters that catch a broken master. <span class="media-credit">Photo: Елена Нечипоренко · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
