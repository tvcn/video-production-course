---
id: post.article.post-deliver-ffmpeg-check.en
site: post
type: article
lang: en
route_role: core
translation_key: post.article.post-deliver-ffmpeg-check
translation_status: ai_edited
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
diagram_caption: 'Technical delivery check: four parameters that catch a broken master, shown as a working diagram: Read the spec: get the platform or client delivery spec first, noting target resolution, frame rate, video codec, 48kHz stereo audio and MP4 container; after that, Read the file: pull actual values with a media info tool or command line instead of trusting an export preset name.'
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

<figure data-media-id="post-deliver-ffmpeg-check-core">
 <img src="/images/diagrams/en/cr-post-deliver-ffmpeg-check-en.svg" width="1280" height="720" alt="Four-step check diagram for Technical delivery check: four parameters that catch a broken master">
 <figcaption>Technical delivery check: four parameters that catch a broken master, shown as a working diagram: Read the spec: get the platform or client delivery spec first, noting target resolution, frame rate, video codec, 48kHz stereo audio and MP4 container; after that, Read the file: pull actual values with a media info tool or command line instead of trusting an export preset name.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-deliver-ffmpeg-check-deep-check">
 <img src="/images/diagrams/en/post-post-deliver-ffmpeg-check-check-en.svg" width="1280" height="720" alt="Technical delivery check: four parameters that catch a broke three-step field check diagram">
</figure>

## The timeline answer
<p><strong>Four technical checks: resolution and frame rate, audio sample rate and channels, duration, and codec, bitrate and container, ticked against the delivery spec.</strong></p>

## Scope and limits

<ul><li>Use “Technical delivery check: four parameters that catch a broken master” with baseline inputs you can retest; legal advice and hardware repair are out of scope here</li></ul>

## How to do it

<ol><li>Read the spec: get the platform or client delivery spec first, noting target resolution, frame rate, video codec, 48kHz stereo audio and MP4 container.</li><li>Read the file: pull actual values with a media info tool or command line instead of trusting an export preset name.</li><li>Compare every item: match four groups against spec, listening for a pop in the first second and checking the tail for an extra second of black.</li><li>Keep a record: put filename, parameters, duration and checker into the delivery list so client acceptance maps directly.</li></ol>

## Worked example

Set-up: target 1,920 by 1,080, 25fps, 48kHz stereo, 60 seconds, H.264 at 12Mbps. Recalc: video about 12 x 60 / 8 = 90MB; audio 48kHz x 2 x 16 bit = 1.536Mbps, about 11.5MB over 60 seconds; total about 13.5Mbps. Retest: read the four parameter groups against the spec and confirm no extra black frames at head or tail.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Read the spec: get the platform or client delivery spec first, noting target resolution, frame rate, video codec, 48kHz stereo audio and MP4 container. | Pass / fail, with date |
| Check 2 | Read the file: pull actual values with a media info tool or command line instead of trusting an export preset name. | Pass / fail, with date |
| Check 3 | Compare every item: match four groups against spec, listening for a pop in the first second and checking the tail for an extra second of black. | Pass / fail, with date |
| Check 4 | Keep a record: put filename, parameters, duration and checker into the delivery list so client acceptance maps directly. | Pass / fail, with date |

## Same-site next reads

<a href="../post-titlesafe-thumbnail/">Short-video covers: title safe areas across three crops</a> · <a href="../post-archive-lto-verify/">Cold archive verification: whether LTO or a hard drive still reads after three years</a>

<figure class="article-photo" data-media-id="photo-post-studio-workshop-in-abramtsevo" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-studio-workshop-in-abramtsevo-400.webp 640w, /assets/media/derived/photo-post-studio-workshop-in-abramtsevo-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-studio-workshop-in-abramtsevo-800.webp" alt="Licensed stock context photo related to Technical delivery check: four parameters that catch a broken master (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Technical delivery check: four parameters that catch a broken master. <span class="media-credit">Photo: Елена Нечипоренко · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, editing, grading and sound settings shift with the software version, playback device and monitoring environment, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
