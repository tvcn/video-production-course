---
id: post.article.post-hdr-deliver-simul.en
site: post
type: article
lang: en
route_role: core
translation_key: post.article.post-hdr-deliver-simul
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "Simultaneous HDR and SDR delivery: four checks from one timeline"
summary: "Deliver HDR and SDR from one timeline through four checks: lock the HDR master first, use a colour-managed transform to SDR, inspect highlight roll-off and skin shot by shot, then compare peak luminance between versions."
slug: post-hdr-deliver-simul
aliases: [post-hdr-deliver-simul]
canonical_site: post
canonical_path: /en/article/post-hdr-deliver-simul/
status: published
difficulty: advanced
stage: delivery
format: guide
diagram: /images/diagrams/en/cr-post-hdr-deliver-simul-en.svg
diagram_alt: "Four-step check diagram for Simultaneous HDR and SDR delivery: four checks from one timeline"
diagram_caption: 'This figure maps Simultaneous HDR and SDR delivery: four checks from one timeline in order — Lock the master: finish grading in the HDR timeline, check scopes and confirm highlight peaks stay within the delivery cap, such as a 1; then Build the transform: convert HDR to SDR through project colour management or an official LUT targeting Rec. 709 gamma 2.'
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
editorial_status: archived
editorial_action_date: 2027-01-02
editorial_archived_reason: "Time-sensitive pricing, region, platform or licensing claims lacking a long-lived public basis: removed from the main index, marked noindex, kept as a historical record only."
---
<!-- DIAGRAM_START -->

## Diagram

<figure data-media-id="post-hdr-deliver-simul-core">
 <img src="/images/diagrams/en/cr-post-hdr-deliver-simul-en.svg" width="1280" height="720" alt="Four-step check diagram for Simultaneous HDR and SDR delivery: four checks from one timeline">
 <figcaption>This figure maps Simultaneous HDR and SDR delivery: four checks from one timeline in order — Lock the master: finish grading in the HDR timeline, check scopes and confirm highlight peaks stay within the delivery cap, such as a 1; then Build the transform: convert HDR to SDR through project colour management or an official LUT targeting Rec. 709 gamma 2.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-hdr-deliver-simul-deep-check">
 <img src="/images/diagrams/en/post-post-hdr-deliver-simul-check-en.svg" width="1280" height="720" alt="Simultaneous HDR and SDR delivery: four checks from one time three-step field check diagram">
</figure>

## The finishing answer
<p><strong>Master HDR first: grade in HDR, render SDR through colour management, then check highlights, skin, subtitle brightness and peak nits in both versions.</strong></p>

## Scope and limits

<ul><li>Not covered by “Simultaneous HDR and SDR delivery: four checks from one timeline”: legal advice, hardware repair, and projects that lack baseline inputs or a way to retest the result</li></ul>

## How to do it

<ol><li>Lock the master: finish grading in the HDR timeline, check scopes and confirm highlight peaks stay within the delivery cap, such as a 1,000-nit master limit.</li><li>Build the transform: convert HDR to SDR through project colour management or an official LUT targeting Rec.709 gamma 2.4 instead of manually crushing contrast.</li><li>Review shot by shot: inspect windows, lamps and skin tones, checking clipped highlights in SDR and washed-out shadows in HDR.</li><li>Compare both versions: export one HDR and one SDR file, log peak nits, average luminance and subtitle white level, and play both through.</li></ol>

## Worked example

Set-up: HDR master peak 1,000 nits, SDR target peak 100 nits, 60-second runtime. Recalc: peak ratio 1,000 / 100 = 10; when HDR peaks at 85%, 850 nits, SDR should map near 85 nits within 5 nits; shot checks sample two windows, two lamps and two skin shots, six frames. Retest: compare the six on scopes and log highlight and skin deviations.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Lock the master: finish grading in the HDR timeline, check scopes and confirm highlight peaks stay within the delivery cap, such as a 1,000-nit master limit. | Pass / fail, with date |
| Check 2 | Build the transform: convert HDR to SDR through project colour management or an official LUT targeting Rec.709 gamma 2.4 instead of manually crushing contrast. | Pass / fail, with date |
| Check 3 | Review shot by shot: inspect windows, lamps and skin tones, checking clipped highlights in SDR and washed-out shadows in HDR. | Pass / fail, with date |
| Check 4 | Compare both versions: export one HDR and one SDR file, log peak nits, average luminance and subtitle white level, and play both through. | Pass / fail, with date |

## Same-site next reads

<a href="../post-dolby-atmos-stereo/">Immersive mix to stereo: three steps so 5.1 does not collapse</a> · <a href="../post-proxy-crash-recovery/">Edit crash recovery: autosave, proxies and backup as three layers</a>

<figure class="article-photo" data-media-id="photo-post-red-rose-in-a-basket-no-edits-perform-post-produ" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-red-rose-in-a-basket-no-edits-perform-post-produ-400.webp 640w, /assets/media/derived/photo-post-red-rose-in-a-basket-no-edits-perform-post-produ-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-red-rose-in-a-basket-no-edits-perform-post-produ-800.webp" alt="Licensed stock context photo related to Simultaneous HDR and SDR delivery: four checks from one timeline (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Simultaneous HDR and SDR delivery: four checks from one timeline. <span class="media-credit">Photo: Sabalo22 · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, editing, grading and sound settings shift with the software version, playback device and monitoring environment, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
