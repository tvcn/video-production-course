---
id: post.article.post-loudness-dialogue-first.en
site: post
type: article
lang: en
route_role: core
translation_key: post.article.post-loudness-dialogue-first
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Dialogue-first mixing: making music and effects yield at -16 LUFS"
summary: "Mix dialogue first against the loudness target: programme at -16 LUFS, true peak under -3dBTP, music ducking 6dB under speech and effects keeping one accent instead of masking words."
slug: post-loudness-dialogue-first
aliases: [post-loudness-dialogue-first]
canonical_site: post
canonical_path: /en/article/post-loudness-dialogue-first/
status: published
difficulty: advanced
stage: post
format: guide
diagram: /images/diagrams/en/cr-post-loudness-dialogue-first-en.svg
diagram_alt: "Four-step check diagram for Dialogue-first mixing: making music and effects yield at -16 LUFS"
diagram_caption: "See dialogue-first mixing: dialogue at -16 LUFS, music ducked 6dB and true peak at or below -3dBTP."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<!-- DEEP_DIVE_START -->
<p>Task: for Dialogue-first mixing: making music and effects yield at -16 LUFS, Mix order: bring dialogue to -16 LUFS with peaks under -3dBTP, then duck music 6dB under speech and keep effect peaks clear of the speech band. Read it to run four steps and recompute one numeric example.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="post-loudness-dialogue-first-core">
  <img src="/images/diagrams/en/cr-post-loudness-dialogue-first-en.svg" width="1280" height="720" alt="Four-step check diagram for Dialogue-first mixing: making music and effects yield at -16 LUFS">
  <figcaption>See dialogue-first mixing: dialogue at -16 LUFS, music ducked 6dB and true peak at or below -3dBTP.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-loudness-dialogue-first-deep-check">
  <img src="/images/diagrams/en/post-post-loudness-dialogue-first-check-en.svg" width="1280" height="720" alt="Dialogue-first mixing: making music and effects yield at -16 three-step field check diagram">
  <figcaption>Compare these three checks before starting: Set dialogue; Duck music. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer
Answer: Mix order: bring dialogue to -16 LUFS with peaks under -3dBTP, then duck music 6dB under speech and keep effect peaks clear of the speech band.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Creators and producers working on Dialogue-first mixing: making music and effects yield at -16 LUFS | Follow the four steps and recompute the worked example | Legal advice or hardware repair beyond this page |
| About 300 seconds with Dialogue-first mixing: making music and effects yield at -16 LUFS | Recalculate inputs, formula and retest from the example | Projects without baseline inputs or a way to retest |

## How to do it
1. Set dialogue: solo the dialogue track, bring average loudness near -16 LUFS and verify true peak stays below -3dBTP.
2. Duck music: add sidechain compression to music, cutting 6dB under speech with a 50ms attack and 300ms release so the bed does not pump.
3. Place effects: keep at most one accent effect per scene, separate its band from speech and leave 100ms before and after key lines.
4. Measure the mix: after export measure integrated loudness, true peak and intelligibility, and check every line once on a phone speaker.
<a href="../../assets/templates/post-loudness-dialogue-first-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: dialogue -16 LUFS, music -20 LUFS ducked 6dB, effects -18 LUFS. Recalc: dialogue to music gap is -16 minus -20 = 4dB; after ducking music is -26 LUFS, a 10dB gap; true peak cap -3dBTP; 100ms before and after a line gives 200ms. Retest: integrated loudness within -16 plus or minus 1 LUFS and true peak at or below -3dBTP.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| Dialogue-first mixing: making music and effects yield at -16 LUFS step 1: Set dialogue: solo the dialogue track, bring average loudness near -16 drifts off target | Stop at step 1, check inputs and logged evidence before continuing | Redo step 1 and record one recomputable result |
| Dialogue-first mixing: making music and effects yield at -16 LUFS step 2: Duck music: add sidechain compression to music, cutting 6dB under spee drifts off target | Stop at step 2, check inputs and logged evidence before continuing | Redo step 2 and record one recomputable result |
| Dialogue-first mixing: making music and effects yield at -16 LUFS step 3: Place effects: keep at most one accent effect per scene, separate its  drifts off target | Stop at step 3, check inputs and logged evidence before continuing | Redo step 3 and record one recomputable result |
| Dialogue-first mixing: making music and effects yield at -16 LUFS step 4: Measure the mix: after export measure integrated loudness, true peak a drifts off target | Stop at step 4, check inputs and logged evidence before continuing | Redo step 4 and record one recomputable result |

## Failure and fix
- Symptom: Set dialogue: solo the dialogue track, bring average loudnes leaves no checkable record; Cause: Step 1 inputs and criteria were skipped; Fix: Redo step 1 with one input, one calculation and one retest.
- Symptom: Duck music: add sidechain compression to music, cutting 6dB  leaves no checkable record; Cause: Step 2 inputs and criteria were skipped; Fix: Redo step 2 with one input, one calculation and one retest.
- Symptom: Place effects: keep at most one accent effect per scene, sep leaves no checkable record; Cause: Step 3 inputs and criteria were skipped; Fix: Redo step 3 with one input, one calculation and one retest.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Dialogue-first mixing: making music and effects yield at -16 LUFS step 1: Set dialogue: solo the dialogue track, bring average loudness near -16 drifts off target", with "Stop at step 1, check inputs and logged evidence before continuing" as the first action and "Redo step 1 and record one recomputable result" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Step 1 done: Set dialogue: solo the dialogue track, bring average loudness near -16 LUFS and verify true peak stays below -3dBTP." and note the date, conditions and observed result while running "Set dialogue: solo the dialogue track, bring average loudness near -16 LUFS and verify true peak stays below -3dBTP.". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] Step 1 done: Set dialogue: solo the dialogue track, bring average loudness near -16 LUFS and verify true peak stays below -3dBTP.
- [ ] Step 2 done: Duck music: add sidechain compression to music, cutting 6dB under speech with a 50ms attack and 300ms release so the bed does not pump.
- [ ] Step 3 done: Place effects: keep at most one accent effect per scene, separate its band from speech and leave 100ms before and after key lines.
- [ ] Step 4 done: Measure the mix: after export measure integrated loudness, true peak and intelligibility, and check every line once on a phone speaker.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Same-site next reads
<a href="../post-subtitle-burn-vs-srt/">Burned-in or sidecar subtitles: choosing across three platform specs</a> · <a href="../post-color-management-aces/">Multicam colour management: bringing three cameras into one timeline</a>
<p>Further reading: <a href="https://post.tvcn.org/en/article/rough-cut/">Rough cut</a> · <a href="https://post.tvcn.org/en/article/color/">Color</a></p>
<figure class="article-photo" data-media-id="photo-post-studio-2-48-track-desk-53720747939" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-studio-2-48-track-desk-53720747939-400.webp 640w, /assets/media/derived/photo-post-studio-2-48-track-desk-53720747939-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-studio-2-48-track-desk-53720747939-800.webp" alt="Licensed stock context photo related to Dialogue-first mixing: making music and effects yield at -16 LUFS (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Dialogue-first mixing: making music and effects yield at -16 LUFS. <span class="media-credit">Photo: Steve Knight from Halstead, United Kingdom · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
