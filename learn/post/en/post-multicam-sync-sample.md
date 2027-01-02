---
id: post.article.post-multicam-sync-sample.en
site: post
type: article
lang: en
route_role: core
translation_key: post.article.post-multicam-sync-sample
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "Multicam sync: three steps to align four clips with one clap"
summary: "Syncing four cameras is not waveform matching alone: unify frame rate, align audio at the clap frame, then check a 30-second section for lip-sync error across all four feeds and readjust beyond one frame."
slug: post-multicam-sync-sample
aliases: [post-multicam-sync-sample]
canonical_site: post
canonical_path: /en/article/post-multicam-sync-sample/
status: published
difficulty: intermediate
stage: post
format: guide
diagram: /images/diagrams/en/cr-post-multicam-sync-sample-en.svg
diagram_alt: "Four-step check diagram for Multicam sync: three steps to align four clips with one clap"
diagram_caption: 'This figure maps Multicam sync: three steps to align four clips with one clap in order — Unify specs: confirm all four cameras share frame rate and audio sample rate, such as 25fps and 48kHz, transcoding or resetting before sync; then Find the clap: zoom into all four audio waveforms, find the attack peak of the same clap and align all four tracks to that frame.'
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
content_type: practical-guide
formats: []
stages: []
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<!-- DIAGRAM_START -->

## Diagram

<figure data-media-id="post-multicam-sync-sample-core">
 <img src="/images/diagrams/en/cr-post-multicam-sync-sample-en.svg" width="1280" height="720" alt="Four-step check diagram for Multicam sync: three steps to align four clips with one clap">
 <figcaption>This figure maps Multicam sync: three steps to align four clips with one clap in order — Unify specs: confirm all four cameras share frame rate and audio sample rate, such as 25fps and 48kHz, transcoding or resetting before sync; then Find the clap: zoom into all four audio waveforms, find the attack peak of the same clap and align all four tracks to that frame.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-multicam-sync-sample-deep-check">
 <img src="/images/diagrams/en/post-post-multicam-sync-sample-check-en.svg" width="1280" height="720" alt="Multicam sync: three steps to align four clips with one clap three-step field check diagram">
</figure>

## What the cut needs
<p><strong>Three multicam sync steps: unify frame rate and sample rate, align audio at the clap frame and spot-check 30 seconds for error within one frame across four feeds.</strong></p>

## Scope and limits

<ul><li>Use “Multicam sync: three steps to align four clips with one clap” with baseline inputs you can retest; legal advice and hardware repair are out of scope here</li></ul>

## How to do it

<ol><li>Unify specs: confirm all four cameras share frame rate and audio sample rate, such as 25fps and 48kHz, transcoding or resetting before sync.</li><li>Find the clap: zoom into all four audio waveforms, find the attack peak of the same clap and align all four tracks to that frame.</li><li>Match video frames: use the wide camera as reference, align the other three pictures to the clap frame and apply a frame offset if one frame off.</li><li>Spot-check and lock: jump 15 minutes into the shoot, watch 30 seconds of lip sync and lock once all four are within one frame before exporting the multicam sequence.</li></ol>

## Worked example

Set-up: four cameras, 25fps, 48kHz, 20-minute event. Recalc: at 25fps one frame is 0.04 seconds; 30 seconds at 25fps is 750 frames for the check; one feed lagging one frame is 0.04 seconds, visible but acceptable within one frame. Retest: check the clap frame and 15-minute lip sync on every feed and lock only if all are within one frame.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Unify specs: confirm all four cameras share frame rate and audio sample rate, such as 25fps and 48kHz, transcoding or resetting before sync. | Pass / fail, with date |
| Check 2 | Find the clap: zoom into all four audio waveforms, find the attack peak of the same clap and align all four tracks to that frame. | Pass / fail, with date |
| Check 3 | Match video frames: use the wide camera as reference, align the other three pictures to the clap frame and apply a frame offset if one frame off. | Pass / fail, with date |
| Check 4 | Spot-check and lock: jump 15 minutes into the shoot, watch 30 seconds of lip sync and lock once all four are within one frame before exporting the multicam sequence. | Pass / fail, with date |

## Same-site next reads

<a href="../post-audio-repair-denoise/">Do not over-denoise: three parameter ceilings that protect the voice</a> · <a href="../post-deliver-ffmpeg-check/">Technical delivery check: four parameters that catch a broken master</a>

<figure class="article-photo" data-media-id="photo-post-coach-house-control-room-53720408036" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-coach-house-control-room-53720408036-400.webp 640w, /assets/media/derived/photo-post-coach-house-control-room-53720408036-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-coach-house-control-room-53720408036-800.webp" alt="Licensed stock context photo related to Multicam sync: three steps to align four clips with one clap (not a test of this page)" width="1280" height="792" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Multicam sync: three steps to align four clips with one clap. <span class="media-credit">Photo: Steve Knight from Halstead, United Kingdom · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, editing, grading and sound settings shift with the software version, playback device and monitoring environment, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
