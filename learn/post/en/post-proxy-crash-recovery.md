---
id: post.article.post-proxy-crash-recovery.en
site: post
type: article
lang: en
route_role: core
translation_key: post.article.post-proxy-crash-recovery
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "Edit crash recovery: autosave, proxies and backup as three layers"
summary: "Avoid losing half a day to an edit crash: autosave every 10 minutes with 20 versions kept, proxies on a separate drive from the project and a daily incremental backup of the project folder to an independent drive."
slug: post-proxy-crash-recovery
aliases: [post-proxy-crash-recovery]
canonical_site: post
canonical_path: /en/article/post-proxy-crash-recovery/
status: published
difficulty: advanced
stage: post
format: guide
diagram: /images/diagrams/en/cr-post-proxy-crash-recovery-en.svg
diagram_alt: "Four-step check diagram for Edit crash recovery: autosave, proxies and backup as three layers"
diagram_caption: 'This figure maps Edit crash recovery: autosave, proxies and backup as three layers in order — Set autosave: change interval to ten minutes, keep 20 versions and store them in a dedicated folder on the project drive; then Separate proxies: keep software and cache on the system drive, project and proxies on separate SSDs and raw footage on a third drive or NAS so one.'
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

<figure data-media-id="post-proxy-crash-recovery-core">
 <img src="/images/diagrams/en/cr-post-proxy-crash-recovery-en.svg" width="1280" height="720" alt="Four-step check diagram for Edit crash recovery: autosave, proxies and backup as three layers">
 <figcaption>This figure maps Edit crash recovery: autosave, proxies and backup as three layers in order — Set autosave: change interval to ten minutes, keep 20 versions and store them in a dedicated folder on the project drive; then Separate proxies: keep software and cache on the system drive, project and proxies on separate SSDs and raw footage on a third drive or NAS so one.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-proxy-crash-recovery-deep-check">
 <img src="/images/diagrams/en/post-post-proxy-crash-recovery-check-en.svg" width="1280" height="720" alt="Edit crash recovery: autosave, proxies and backup as three l three-step field check diagram">
</figure>

## The finishing answer
<p><strong>Three recovery layers: autosave every ten minutes keeping 20 versions, proxies separate from the project drive and daily incremental backups to an independent drive, proven by one forced-shutdown restore drill.</strong></p>

## Scope and limits

<ul><li>“Edit crash recovery: autosave, proxies and backup as three layers” stops short of legal advice and hardware repair, and assumes baseline inputs you can use to retest the result</li></ul>

## How to do it

<ol><li>Set autosave: change interval to ten minutes, keep 20 versions and store them in a dedicated folder on the project drive.</li><li>Separate proxies: keep software and cache on the system drive, project and proxies on separate SSDs and raw footage on a third drive or NAS so one failure does not take everything.</li><li>Run incremental backups: at wrap each day sync the project folder to an independent drive, keeping seven daily versions.</li><li>Rehearse recovery: create a test project, simulate power loss and restore once from autosave and once from backup, logging restore time and lost clips.</li></ol>

## Worked example

Set-up: eight-hour edit, autosave every ten minutes, 20 versions kept. Recalc: maximum saves 8 x 60 / 10 = 48 but only 20 retained; worst loss is ten minutes, 10 / 480 or about 2.1% of the day; backups keep seven daily versions. Retest: a forced-shutdown drill may lose no more than one clip and must restore within five minutes.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Set autosave: change interval to ten minutes, keep 20 versions and store them in a dedicated folder on the project drive. | Pass / fail, with date |
| Check 2 | Separate proxies: keep software and cache on the system drive, project and proxies on separate SSDs and raw footage on a third drive or NAS so one failure does not take everything. | Pass / fail, with date |
| Check 3 | Run incremental backups: at wrap each day sync the project folder to an independent drive, keeping seven daily versions. | Pass / fail, with date |
| Check 4 | Rehearse recovery: create a test project, simulate power loss and restore once from autosave and once from backup, logging restore time and lost clips. | Pass / fail, with date |

## Same-site next reads

<a href="../post-loudness-dialogue-first/">Dialogue-first mixing: making music and effects yield at -16 LUFS</a> · <a href="../post-subtitle-burn-vs-srt/">Burned-in or sidecar subtitles: choosing across three platform specs</a>

<figure class="article-photo" data-media-id="photo-post-recording-studio-console-for-daw-work-2016-03-23" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-recording-studio-console-for-daw-work-2016-03-23-400.webp 640w, /assets/media/derived/photo-post-recording-studio-console-for-daw-work-2016-03-23-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-recording-studio-console-for-daw-work-2016-03-23-800.webp" alt="Licensed stock context photo related to Edit crash recovery: autosave, proxies and backup as three layers (not a test of this page)" width="1280" height="774" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Edit crash recovery: autosave, proxies and backup as three layers. <span class="media-credit">Photo: Dayron Villaverde from Miami, USA · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, editing, grading and sound settings shift with the software version, playback device and monitoring environment, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
