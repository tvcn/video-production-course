---
id: post.assets.dit-data-handoff.en
site: post
type: article
lang: en
route_role: core
translation_key: post.assets.dit-data-handoff
translation_status: ai_edited
title: 'DIT and Data Handoff: The First Handoff from Set to Post'
summary: DIT is not card copying. It guarantees checksums, three copies, filenames that trace to the log, and proxies that match source.
slug: dit-data-handoff
aliases:
- dit-data-handoff
canonical_site: post
canonical_path: /en/article/dit-data-handoff/
status: published
diagram: /images/diagrams/en/dit-data-handoff.svg
diagram_alt: DIT data handoff diagram
diagram_caption: 'Diagram: checksum, backup locations, proxy paths, and script notes belong in one handoff report.'
difficulty: intermediate
stage: handbook
format: workflow
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S70
- S35
- S29
test_context: 'Review setup: Windows 11 (RTX 3060) + macOS 14 (M1); re-run in DaVinci Resolve 20 and Premiere Pro 2025; results vary by machine.'
known_failures: 'Known failures: older-version timelines break; camera Logs need remapping; lost proxies require relinking.'
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [post.editing.edit-pacing, post.editing.fine-cut, shoot.camera.composition]
source_kind: sourced
content_type: practical-guide
formats: []
stages: []
---
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="dit-data-handoff-core">
  <img src="/images/diagrams/en/dit-data-handoff.svg" alt="DIT data handoff diagram">
  <figcaption>Diagram: checksum, backup locations, proxy paths, and script notes belong in one handoff report.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## The finishing answer
<p><strong>DIT is not card copying. It guarantees checksums, three copies, filenames that trace to the log, and proxies that match source.</strong></p>

## Steps to run

1. Every card copy has a checksum manifest
2. At least three copies, not in one physical location
3. Original folders kept; renames logged
4. Proxies match source frame rate, timecode, and filename
5. Handoff report lists cards, clips, duration, anomalies
6. Written confirmation before any card is formatted

<p><strong>First decision: who owns the media</strong></p>
<p>The first DIT job is not inserting a card; it is assigning responsibility: who copies, who verifies, who transports, who receives. "Media is backed up" is not enough; write where, when, and who confirmed. If there is no DIT, the camera assistant can cover, but the duty goes on the call sheet.</p><p>Before any card is formatted, at least two complete copies must exist off the same computer or drive. Formatting after one copy is the least forgivable set error.</p>

## Proxies and handoff: make the edit open ready

<p>Proxies must match source frame rate, timecode, and filename or the round-trip fails. Choose proxy resolution for the edit machine, 1080p or 720p; too low a bitrate makes the editor misjudge noise.</p><p>Handoff: source, proxies, checksum manifest, script notes, audio, LUTs, report. The report lists card numbers, clip counts, total duration, and anomalies (bad frames, dropped frames, audio gaps).</p>

## How to do it

<p>Three copies are not three drives in one bag. At least one lives in a different physical location or goes back to the office that day. Do not format before backup; do not format immediately after either—wait for next-day confirmation.</p><p>Label each copy: project, date, contents, checksum filename. Avoid "primary/secondary"; write the location and the owner.</p>

## Worked example

Case: a 2-day location shoot with four 128GB cards. For each card, the DIT computes checksums and makes 3 copies: two kept apart on location and one carried back to the office the same day. Proxy paths and camera notes go into one handover report. Before wrap on day 1, restore one random file from backup: it takes 30 seconds and matches the checksum. Only then may card 2 be formatted.

Recheck: 4 x 128GB = 512GB of camera originals, 3 copies of at least 1.5TB total, one file restored in 30 seconds. Check file counts and capacity on the handover sheet with the same formula; if they disagree, do not sign.

## Failure and fix

<p>On a location shoot, the DIT made three copies, all in one hotel room: two drives and a laptop. The next day the room lost power, the laptop drained, and both drives were soaked in the same bag. All three copies failed together.</p><p>The only fix was a re-shoot. Real three-copy backup separates locations: one carried, one in the hotel safe, one shipped or uploaded that day. Backup is location, not count.</p>

## Reusable output

<a href="../../assets/templates/dit-data-handoff-record.en.md" download>Download the DIT and Data Handoff: The First Handoff from Set to Post work record (Markdown)</a>

<figure data-media-id="post-dit-data-handoff-deep-check">
  <img src="/images/diagrams/en/post-dit-data-handoff-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
</figure>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Every card copy has a checksum manifest. | Pass / fail, with date |
| Check 2 | At least three copies, not in one physical location. | Pass / fail, with date |
| Check 3 | Original folders kept; renames logged. | Pass / fail, with date |
| Check 4 | Proxies match source frame rate, timecode, and filename. | Pass / fail, with date |
| Check 5 | Handoff report lists cards, clips, duration, anomalies. | Pass / fail, with date |
| Check 6 | Written confirmation before any card is formatted. | Pass / fail, with date |

<figure class="article-photo" data-media-id="photo-post-video-editor-workshop-c-base-berlin" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-video-editor-workshop-c-base-berlin-400.webp 640w, /assets/media/derived/photo-post-video-editor-workshop-c-base-berlin-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-video-editor-workshop-c-base-berlin-800.webp" alt="Licensed stock context photo related to DIT and Data Handoff: The First Handoff from Set to Post (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: DIT and Data Handoff: The First Handoff from Set to Post. <span class="media-credit">Photo: Sebastian Wallroth · CC BY 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-alexandra-elbakyan-on-video-editing-course-in-20" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-alexandra-elbakyan-on-video-editing-course-in-20-400.webp 640w, /assets/media/derived/photo-post-alexandra-elbakyan-on-video-editing-course-in-20-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-alexandra-elbakyan-on-video-editing-course-in-20-800.webp" alt="Licensed stock context photo related to DIT and Data Handoff: The First Handoff from Set to Post (not a test of this page)" width="1280" height="962" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: DIT and Data Handoff: The First Handoff from Set to Post. <span class="media-credit">Photo: Yana · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S70] [FFmpeg: Documentation](https://ffmpeg.org/documentation.html) — Accessed 2026-11-26. Used to check terminology and method against FFmpeg codec/muxing documentation, not a delivery spec; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S35] [Avid: Resource Center](https://www.avid.com/resource-center) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "First decision: who owns the media" section against Avid resource center, not an independent review; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check terminology and method against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->
