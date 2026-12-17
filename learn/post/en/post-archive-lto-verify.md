---
id: post.article.post-archive-lto-verify.en
site: post
type: article
lang: en
route_role: core
translation_key: post.article.post-archive-lto-verify
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Cold archive verification: whether LTO or a hard drive still reads after three years"
summary: "Cold storage is not set and forget: record SHA256 at archive time, read back a sample each year, run a full check at year three and migrate the whole volume to new media on one bad block."
slug: post-archive-lto-verify
aliases: [post-archive-lto-verify]
canonical_site: post
canonical_path: /en/article/post-archive-lto-verify/
status: published
difficulty: intermediate
stage: delivery
format: guide
diagram: /images/diagrams/en/cr-post-archive-lto-verify-en.svg
diagram_alt: "Four-step check diagram for Cold archive verification: whether LTO or a hard drive still reads after three years"
diagram_caption: "See cold archive checks: SHA256 at archive, one sample read yearly, a full check at year three and whole-volume migration on one bad block."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<!-- DEEP_DIVE_START -->
<p>Task: for Cold archive verification: whether LTO or a hard drive still reads after three years, Three cold-backup steps: checksum at archive, one sample read yearly and a full check at year three; one bad block means migrating the whole volume, not patching files. Read it to run four steps and recompute one numeric example.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="post-archive-lto-verify-core">
  <img src="/images/diagrams/en/cr-post-archive-lto-verify-en.svg" width="1280" height="720" alt="Four-step check diagram for Cold archive verification: whether LTO or a hard drive still reads after three years">
  <figcaption>See cold archive checks: SHA256 at archive, one sample read yearly, a full check at year three and whole-volume migration on one bad block.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-archive-lto-verify-deep-check">
  <img src="/images/diagrams/en/post-post-archive-lto-verify-check-en.svg" width="1280" height="720" alt="Cold archive verification: whether LTO or a hard drive still three-step field check diagram">
  <figcaption>Compare these three checks before starting: Write checksums; Yearly sample. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer
Answer: Three cold-backup steps: checksum at archive, one sample read yearly and a full check at year three; one bad block means migrating the whole volume, not patching files.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Creators and producers working on Cold archive verification: whether LTO or a hard drive still reads after three years | Follow the four steps and recompute the worked example | Legal advice or hardware repair beyond this page |
| About 300 seconds with Cold archive verification: whether LTO or a hard drive still reads after three years | Recalculate inputs, formula and retest from the example | Projects without baseline inputs or a way to retest |

## How to do it
1. Write checksums: generate a SHA256 list for every file at archive completion, store two copies, one with the media and one off-site.
2. Yearly sample: on a fixed date each year read one file back, compare SHA256 and log read speed and errors.
3. Year-three full check: checksum the whole volume in year three against the list and flag any mismatch as a bad block.
4. Migrate, do not patch: copy the whole volume to a new drive or LTO tape, regenerate the checksum list and keep old media 30 days before retiring.
<a href="../../assets/templates/post-archive-lto-verify-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: 2TB archive, one sample yearly and a full check in year three. Recalc: three samples plus one full check gives four read events; with roughly 1% annual drive failure the three-year risk is about 3%; two checksum copies, one on site and one off-site. Retest: year-three full check matches every SHA256 and the post-migration list matches line by line.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| Cold archive verification: whether LTO or a hard drive still reads after three years step 1: Write checksums: generate a SHA256 list for every file at archive comp drifts off target | Stop at step 1, check inputs and logged evidence before continuing | Redo step 1 and record one recomputable result |
| Cold archive verification: whether LTO or a hard drive still reads after three years step 2: Yearly sample: on a fixed date each year read one file back, compare S drifts off target | Stop at step 2, check inputs and logged evidence before continuing | Redo step 2 and record one recomputable result |
| Cold archive verification: whether LTO or a hard drive still reads after three years step 3: Year-three full check: checksum the whole volume in year three against drifts off target | Stop at step 3, check inputs and logged evidence before continuing | Redo step 3 and record one recomputable result |
| Cold archive verification: whether LTO or a hard drive still reads after three years step 4: Migrate, do not patch: copy the whole volume to a new drive or LTO tap drifts off target | Stop at step 4, check inputs and logged evidence before continuing | Redo step 4 and record one recomputable result |

## Failure and fix
- Symptom: Write checksums: generate a SHA256 list for every file at ar leaves no checkable record; Cause: Step 1 inputs and criteria were skipped; Fix: Redo step 1 with one input, one calculation and one retest.
- Symptom: Yearly sample: on a fixed date each year read one file back, leaves no checkable record; Cause: Step 2 inputs and criteria were skipped; Fix: Redo step 2 with one input, one calculation and one retest.
- Symptom: Year-three full check: checksum the whole volume in year thr leaves no checkable record; Cause: Step 3 inputs and criteria were skipped; Fix: Redo step 3 with one input, one calculation and one retest.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Cold archive verification: whether LTO or a hard drive still reads after three years step 1: Write checksums: generate a SHA256 list for every file at archive comp drifts off target", with "Stop at step 1, check inputs and logged evidence before continuing" as the first action and "Redo step 1 and record one recomputable result" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Step 1 done: Write checksums: generate a SHA256 list for every file at archive completion, store two copies, one with the media and one off-site." and note the date, conditions and observed result while running "Write checksums: generate a SHA256 list for every file at archive completion, store two copies, one with the media and one off-site.". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] Step 1 done: Write checksums: generate a SHA256 list for every file at archive completion, store two copies, one with the media and one off-site.
- [ ] Step 2 done: Yearly sample: on a fixed date each year read one file back, compare SHA256 and log read speed and errors.
- [ ] Step 3 done: Year-three full check: checksum the whole volume in year three against the list and flag any mismatch as a bad block.
- [ ] Step 4 done: Migrate, do not patch: copy the whole volume to a new drive or LTO tape, regenerate the checksum list and keep old media 30 days before retiring.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Same-site next reads
<a href="../post-hdr-deliver-simul/">Simultaneous HDR and SDR delivery: four checks from one timeline</a> · <a href="../post-dolby-atmos-stereo/">Immersive mix to stereo: three steps so 5.1 does not collapse</a>
<p>Further reading: <a href="https://post.tvcn.org/en/article/rough-cut/">Rough cut</a> · <a href="https://post.tvcn.org/en/article/color/">Color</a></p>
<figure class="article-photo" data-media-id="photo-post-editing-file-el-tovar-hotel-inside-staircase" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-editing-file-el-tovar-hotel-inside-staircase-400.webp 640w, /assets/media/derived/photo-post-editing-file-el-tovar-hotel-inside-staircase-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-editing-file-el-tovar-hotel-inside-staircase-800.webp" alt="Licensed stock context photo related to Cold archive verification: whether LTO or a hard drive still reads after three years (not a test of this page)" width="1280" height="860" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Cold archive verification: whether LTO or a hard drive still reads after three years. <span class="media-credit">Photo: This Photo was taken by Wolfgang Moroder. Feel free to use my photos, but please mention me as the author and send me a message. This image is not in the pub... · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
