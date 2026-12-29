---
id: post.assets.archive-reuse.en
site: post
type: article
lang: en
route_role: core
translation_key: post.assets.archive-reuse
translation_status: ai_edited
title: 'Archive and Asset Reuse: Make the Next Film Faster'
summary: Archiving is not dragging a folder onto a drive. It lets the next person open the project, find media, know the rights, and restore grade and sound. Reuse is indexed retrieval, not digging through old films.
slug: archive-reuse
aliases:
- archive-reuse
canonical_site: post
canonical_path: /en/article/archive-reuse/
status: published
diagram: /images/diagrams/en/archive-reuse.svg
diagram_alt: Archive and reuse package diagram
diagram_caption: 'Diagram: an archive is five retrievable parts, not one zip. Without rights, footage cannot be reused.'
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
related: [post.accessibility.audio-description, post.assets.backup-recovery, shoot.camera.composition]
source_kind: sourced
content_type: practical-guide
formats: ["documentary-archive"]
stages: ["delivery"]
---
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="archive-reuse-core">
  <img src="/images/diagrams/en/archive-reuse.svg" alt="Archive and reuse package diagram">
  <figcaption>Diagram: an archive is five retrievable parts, not one zip. Without rights, footage cannot be reused.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## What the cut needs
<p><strong>Archiving is not dragging a folder onto a drive. It lets the next person open the project, find media, know the rights, and restore grade and sound. Reuse is indexed retrieval, not digging through old films.</strong></p>

## Steps to run

1. Reuse value is defined before archiving
2. Five parts present: project/media/LUT/rights/index
3. Project opens offline and media relinks
4. Restore test runs on another machine
5. Reuse checks scope, term, and territory
6. Index tags person, scene, action, and light

<p><strong>First decision: what is worth archiving</strong></p>
<p>Three things are worth archiving: reusable shots (brand, person, place), versions that may change (a client may return), and rights that must be proven (releases, likeness, music). One-off, no-reuse, no-rights footage should not take archive space.</p><p>Ask what the next person will do with it. If there is no answer, keep the delivery package and project, not every source clip.</p>

## Archive package: five parts, none optional

<p>Project file, source/proxies, LUTs and fonts, rights and likeness, index and metadata. The project must open offline; source must relink; LUTs and fonts must restore the look; rights must prove use; the index must be searchable.</p><p>Name every file with project, date, scene, version. No "final," "New Folder," or "copy." The index lists filename, scene, person, rights, expiry, location.</p>

## Restore test: the pass line for an archive

<p>After archiving, pick one random shot, open the project on another machine, relink, apply the LUT, and export. If it will not open, relink, or match color, the archive is not done. Restore testing is part of archiving, not optional.</p><p>Log the test: date, machine, software version, missing files, fix. Read the last log before the next archive.</p>

## Reuse: rights before creative

<p>Before reusing, check three things: scope (organic/paid/advertising), term, territory. An organic license does not cover paid media; a one-year license expires; mainland-only footage cannot go to overseas platforms.</p><p>Reuse is not cutting the old film into the new one; it is extracting reusable shots, sound, graphics, and templates. Build a reusable-asset index tagged by person, scene, action, and light.</p>

## Boundary

## Worked example

Case: a brand client wants a recut 3 years later and the original editor has left. The archive has 5 parts: project, original media, LUT and grading project, rights documents, and handover sheet. Run a restore test on one machine that has never seen the old drives: within 30 minutes it must open the project, find one original clip and export a 10-second sample. Proxies without originals fail the test immediately.

Recheck: reuse after 3 years, 5 parts, restore within 30 minutes, 10-second sample. Tick each item on the same sheet; if one is missing, mark the archive "not reusable" and restore it from the originals.

## Failure and fix

<p>A brand project archived only the project and proxies; source stayed on an old drive. Three years later the client wanted a re-cut. The project opened, but every clip was offline, the old drive interface was gone, and proxies were too weak to grade. The only option was a re-shoot.</p><p>The fix is not a new drive; it is a restore test at archive time. A project opening does not mean media relinks; media relinking does not mean color restores.</p>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Reuse value is defined before archiving. | Pass / fail, with date |
| Check 2 | Five parts present: project/media/LUT/rights/index. | Pass / fail, with date |
| Check 3 | Project opens offline and media relinks. | Pass / fail, with date |
| Check 4 | Restore test runs on another machine. | Pass / fail, with date |
| Check 5 | Reuse checks scope, term, and territory. | Pass / fail, with date |
| Check 6 | Index tags person, scene, action, and light. | Pass / fail, with date |

## Reusable output

<a href="../../assets/templates/archive-reuse-record.en.md" download>Download the archive reuse work record (Markdown)</a>

<figure data-media-id="post-archive-reuse-deep-check">
  <img src="/images/diagrams/en/post-archive-reuse-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
</figure>

<figure class="article-photo" data-media-id="photo-post-me-in-the-coach-house-studio-control-room-5371950661" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-me-in-the-coach-house-studio-control-room-5371950661-400.webp 640w, /assets/media/derived/photo-post-me-in-the-coach-house-studio-control-room-5371950661-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-me-in-the-coach-house-studio-control-room-5371950661-800.webp" alt="Licensed stock context photo related to Archive and Asset Reuse: Make the Next Film Faster (not a test of this page)" width="1280" height="951" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Archive and Asset Reuse: Make the Next Film Faster. <span class="media-credit">Photo: Steve Knight from Halstead, United Kingdom · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-sound-engineer-41645836885" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-sound-engineer-41645836885-400.webp 640w, /assets/media/derived/photo-post-sound-engineer-41645836885-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-sound-engineer-41645836885-800.webp" alt="Licensed stock context photo related to Archive and Asset Reuse: Make the Next Film Faster (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Archive and Asset Reuse: Make the Next Film Faster. <span class="media-credit">Photo: David Lee from Redmond, WA, USA · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S70] [FFmpeg: Documentation](https://ffmpeg.org/documentation.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "First decision: what is worth archiving" section against FFmpeg codec/muxing documentation, not a delivery spec; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S35] [Avid: Resource Center](https://www.avid.com/resource-center) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Archive package: five parts, none optional" section against Avid resource center, not an independent review; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Restore test: the pass line for an archive" section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->
