---
id: post.article.post-subtitle-burn-vs-srt.en
site: post
type: article
lang: en
route_role: core
translation_key: post.article.post-subtitle-burn-vs-srt
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "Burned-in or sidecar subtitles: choosing across three platform specs"
summary: "Choose subtitle delivery by platform: short-video platforms usually take burned-in captions, long-video platforms prefer SRT or native captions and broadcast takes a separate subtitle master; keep at most two subtitle sources per film."
slug: post-subtitle-burn-vs-srt
aliases: [post-subtitle-burn-vs-srt]
canonical_site: post
canonical_path: /en/article/post-subtitle-burn-vs-srt/
status: published
difficulty: advanced
stage: post
format: guide
diagram: /images/diagrams/en/cr-post-subtitle-burn-vs-srt-en.svg
diagram_alt: "Four-step check diagram for Burned-in or sidecar subtitles: choosing across three platform specs"
diagram_caption: 'Follow the arrows for Burned-in or sidecar subtitles: choosing across three platform specs: begin with Set the master: build one timecoded subtitle file, proofread spelling, line breaks and speaker labels, and keep it as the only source; move on to Choose platform route: export burned-in 1080x1920 for short video, attach SRT on owned sites and build an XML or IMSC caption master at matching.'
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

<figure data-media-id="post-subtitle-burn-vs-srt-core">
 <img src="/images/diagrams/en/cr-post-subtitle-burn-vs-srt-en.svg" width="1280" height="720" alt="Four-step check diagram for Burned-in or sidecar subtitles: choosing across three platform specs">
 <figcaption>Follow the arrows for Burned-in or sidecar subtitles: choosing across three platform specs: begin with Set the master: build one timecoded subtitle file, proofread spelling, line breaks and speaker labels, and keep it as the only source; move on to Choose platform route: export burned-in 1080x1920 for short video, attach SRT on owned sites and build an XML or IMSC caption master at matching.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-subtitle-burn-vs-srt-deep-check">
 <img src="/images/diagrams/en/post-post-subtitle-burn-vs-srt-check-en.svg" width="1280" height="720" alt="Burned-in or sidecar subtitles: choosing across three platfo three-step field check diagram">
</figure>

## The timeline answer
<p><strong>Three subtitle routes: burn-in for short video, sidecar SRT for owned sites and a standalone master for broadcast, all exported from one timecoded source rather than edited three times.</strong></p>

## Scope and limits

<ul><li>Use “Burned-in or sidecar subtitles: choosing across three platform specs” with baseline inputs you can retest; legal advice and hardware repair are out of scope here</li></ul>

## How to do it

<ol><li>Set the master: build one timecoded subtitle file, proofread spelling, line breaks and speaker labels, and keep it as the only source.</li><li>Choose platform route: export burned-in 1080x1920 for short video, attach SRT on owned sites and build an XML or IMSC caption master at matching frame rate for broadcast.</li><li>Control line length: keep vertical lines under 14 Chinese characters and horizontal under 20, with each cue on screen at least 1.2 and at most 4 seconds.</li><li>Compare two outputs: sample one 30-second section and confirm burned-in and sidecar text match word for word with no more than one frame timing offset.</li></ol>

## Worked example

Set-up: 60-second video, vertical lines of 14 characters, cues lasting 1.2-4 seconds. Recalc: 60 / 1.2 = 50 cues maximum and 60 / 4 = 15 minimum; at 14 characters per line, 50 cues carry at most 700 characters; one master exports three deliverables. Retest: compare 30 seconds and require identical text and timing within one frame.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Set the master: build one timecoded subtitle file, proofread spelling, line breaks and speaker labels, and keep it as the only source. | Pass / fail, with date |
| Check 2 | Choose platform route: export burned-in 1080x1920 for short video, attach SRT on owned sites and build an XML or IMSC caption master at matching frame rate for broadcast. | Pass / fail, with date |
| Check 3 | Control line length: keep vertical lines under 14 Chinese characters and horizontal under 20, with each cue on screen at least 1.2 and at most 4 seconds. | Pass / fail, with date |
| Check 4 | Compare two outputs: sample one 30-second section and confirm burned-in and sidecar text match word for word with no more than one frame timing offset. | Pass / fail, with date |

## Same-site next reads

<a href="../post-color-management-aces/">Multicam colour management: bringing three cameras into one timeline</a> · <a href="../post-roughcut-notes-batch/">Rough-cut feedback: turning 50 notes into ten decisions</a>

<figure class="article-photo" data-media-id="photo-post-editing-department-of-faculty-of-dramatic-arts-i-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-editing-department-of-faculty-of-dramatic-arts-i-2-400.webp 640w, /assets/media/derived/photo-post-editing-department-of-faculty-of-dramatic-arts-i-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-editing-department-of-faculty-of-dramatic-arts-i-2-800.webp" alt="Licensed stock context photo related to Burned-in or sidecar subtitles: choosing across three platform specs (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Burned-in or sidecar subtitles: choosing across three platform specs. <span class="media-credit">Photo: Faculty of Dramatic Arts in Belgrade · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, editing, grading and sound settings shift with the software version, playback device and monitoring environment, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
