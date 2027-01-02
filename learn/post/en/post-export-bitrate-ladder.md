---
id: post.article.post-export-bitrate-ladder.en
site: post
type: article
lang: en
route_role: core
translation_key: post.article.post-export-bitrate-ladder
translation_status: ai_edited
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
diagram_caption: 'The diagram lays out Export bitrate ladder: keeping three versions of one film sharp as a working sequence: first, Make the master: export a ProRes 422 or 50Mbps-plus H.264 master with one frame of silent head, the source for every platform version; next, Set bitrates: use 10-12Mbps for 1080p and 5-6Mbps for 720p, about 80% of the platform ceiling, matching source frame rate.'
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
content_type: practical-guide
formats: []
stages: ["finish"]
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<!-- DIAGRAM_START -->

## Diagram

<figure data-media-id="post-export-bitrate-ladder-core">
 <img src="/images/diagrams/en/cr-post-export-bitrate-ladder-en.svg" width="1280" height="720" alt="Four-step check diagram for Export bitrate ladder: keeping three versions of one film sharp">
 <figcaption>The diagram lays out Export bitrate ladder: keeping three versions of one film sharp as a working sequence: first, Make the master: export a ProRes 422 or 50Mbps-plus H.264 master with one frame of silent head, the source for every platform version; next, Set bitrates: use 10-12Mbps for 1080p and 5-6Mbps for 720p, about 80% of the platform ceiling, matching source frame rate.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-export-bitrate-ladder-deep-check">
 <img src="/images/diagrams/en/post-post-export-bitrate-ladder-check-en.svg" width="1280" height="720" alt="Export bitrate ladder: keeping three versions of one film sh three-step field check diagram">
</figure>

## What the cut needs
<p><strong>Export ladder: one master plus three platform versions, bitrate set at 80% of platform ceiling, and vertical reframed deliberately instead of center-cropped.</strong></p>

## Scope and limits

<ul><li>Not covered by “Export bitrate ladder: keeping three versions of one film sharp”: legal advice, hardware repair, and projects that lack baseline inputs or a way to retest the result</li></ul>

## How to do it

<ol><li>Make the master: export a ProRes 422 or 50Mbps-plus H.264 master with one frame of silent head, the source for every platform version.</li><li>Set bitrates: use 10-12Mbps for 1080p and 5-6Mbps for 720p, about 80% of the platform ceiling, matching source frame rate.</li><li>Reframe vertical: move the horizontal subject into the 9:16 safe area, rebuild title bars and captions and avoid cropping people or key products.</li><li>Check every version: watch 30 seconds of high motion and captions in each, check blocking, sync and first frame, and name files with platform, resolution and version.</li></ol>

## Worked example

Set-up: 1080p ceiling 15Mbps, 720p ceiling 8Mbps, 60-second 50Mbps master. Recalc: 1080p uses 15 x 0.8 = 12Mbps and 12 x 60 / 8 = 90MB; 720p uses 8 x 0.8 = 6.4Mbps and 6.4 x 60 / 8 = 48MB; the master is 50 x 60 / 8 = 375MB. Retest: at 200% zoom high-motion sections in all three show no obvious blocking and audio sync stays within one frame.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Make the master: export a ProRes 422 or 50Mbps-plus H.264 master with one frame of silent head, the source for every platform version. | Pass / fail, with date |
| Check 2 | Set bitrates: use 10-12Mbps for 1080p and 5-6Mbps for 720p, about 80% of the platform ceiling, matching source frame rate. | Pass / fail, with date |
| Check 3 | Reframe vertical: move the horizontal subject into the 9:16 safe area, rebuild title bars and captions and avoid cropping people or key products. | Pass / fail, with date |
| Check 4 | Check every version: watch 30 seconds of high motion and captions in each, check blocking, sync and first frame, and name files with platform, resolution and version. | Pass / fail, with date |

## Same-site next reads

<a href="../post-multicam-sync-sample/">Multicam sync: three steps to align four clips with one clap</a> · <a href="../post-audio-repair-denoise/">Do not over-denoise: three parameter ceilings that protect the voice</a>

<figure class="article-photo" data-media-id="photo-post-marcel-gnauk-from-free-to-use-sounds-recording-s" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-marcel-gnauk-from-free-to-use-sounds-recording-s-400.webp 640w, /assets/media/derived/photo-post-marcel-gnauk-from-free-to-use-sounds-recording-s-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-marcel-gnauk-from-free-to-use-sounds-recording-s-800.webp" alt="Licensed stock context photo related to Export bitrate ladder: keeping three versions of one film sharp (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Export bitrate ladder: keeping three versions of one film sharp. <span class="media-credit">Photo: Free To Use Sounds · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, editing, grading and sound settings shift with the software version, playback device and monitoring environment, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
