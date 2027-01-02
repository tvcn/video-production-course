---
id: post.article.post-archive-lto-verify.en
site: post
type: article
lang: en
route_role: core
translation_key: post.article.post-archive-lto-verify
translation_status: ai_edited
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
diagram_caption: 'This figure maps Cold archive verification: whether LTO or a hard drive still reads after three years in order — Write checksums: generate a SHA256 list for every file at archive completion, store two copies, one with the media and one off-site; then Yearly sample: on a fixed date each year read one file back, compare SHA256 and log read speed and errors.'
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
content_type: practical-guide
formats: ["documentary-archive"]
stages: ["delivery"]
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<!-- DIAGRAM_START -->

## Diagram

<figure data-media-id="post-archive-lto-verify-core">
 <img src="/images/diagrams/en/cr-post-archive-lto-verify-en.svg" width="1280" height="720" alt="Four-step check diagram for Cold archive verification: whether LTO or a hard drive still reads after three years">
 <figcaption>This figure maps Cold archive verification: whether LTO or a hard drive still reads after three years in order — Write checksums: generate a SHA256 list for every file at archive completion, store two copies, one with the media and one off-site; then Yearly sample: on a fixed date each year read one file back, compare SHA256 and log read speed and errors.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-archive-lto-verify-deep-check">
 <img src="/images/diagrams/en/post-post-archive-lto-verify-check-en.svg" width="1280" height="720" alt="Cold archive verification: whether LTO or a hard drive still three-step field check diagram">
</figure>

## The finishing answer
<p><strong>Three cold-backup steps: checksum at archive, one sample read yearly and a full check at year three; one bad block means migrating the whole volume, not patching files.</strong></p>

## Scope and limits

<ul><li>Legal advice, hardware repair and baseline-free choices sit outside “Cold archive verification: whether LTO or a hard drive still reads after three years”; bring inputs you can retest</li></ul>

## How to do it

<ol><li>Write checksums: generate a SHA256 list for every file at archive completion, store two copies, one with the media and one off-site.</li><li>Yearly sample: on a fixed date each year read one file back, compare SHA256 and log read speed and errors.</li><li>Year-three full check: checksum the whole volume in year three against the list and flag any mismatch as a bad block.</li><li>Migrate, do not patch: copy the whole volume to a new drive or LTO tape, regenerate the checksum list and keep old media 30 days before retiring.</li></ol>

## Worked example

Set-up: 2TB archive, one sample yearly and a full check in year three. Recalc: three samples plus one full check gives four read events; with roughly 1% annual drive failure the three-year risk is about 3%; two checksum copies, one on site and one off-site. Retest: year-three full check matches every SHA256 and the post-migration list matches line by line.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Write checksums: generate a SHA256 list for every file at archive completion, store two copies, one with the media and one off-site. | Pass / fail, with date |
| Check 2 | Yearly sample: on a fixed date each year read one file back, compare SHA256 and log read speed and errors. | Pass / fail, with date |
| Check 3 | Year-three full check: checksum the whole volume in year three against the list and flag any mismatch as a bad block. | Pass / fail, with date |
| Check 4 | Migrate, do not patch: copy the whole volume to a new drive or LTO tape, regenerate the checksum list and keep old media 30 days before retiring. | Pass / fail, with date |

## Same-site next reads

<a href="../post-hdr-deliver-simul/">Simultaneous HDR and SDR delivery: four checks from one timeline</a> · <a href="../post-dolby-atmos-stereo/">Immersive mix to stereo: three steps so 5.1 does not collapse</a>

<figure class="article-photo" data-media-id="photo-post-editing-file-el-tovar-hotel-inside-staircase" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-editing-file-el-tovar-hotel-inside-staircase-400.webp 640w, /assets/media/derived/photo-post-editing-file-el-tovar-hotel-inside-staircase-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-editing-file-el-tovar-hotel-inside-staircase-800.webp" alt="Licensed stock context photo related to Cold archive verification: whether LTO or a hard drive still reads after three years (not a test of this page)" width="1280" height="860" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Cold archive verification: whether LTO or a hard drive still reads after three years. <span class="media-credit">Photo: This Photo was taken by Wolfgang Moroder. Feel free to use my photos, but please mention me as the author and send me a message. This image is not in the pub... · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, editing, grading and sound settings shift with the software version, playback device and monitoring environment, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
