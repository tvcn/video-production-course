---
id: post.delivery.platform-deliverables.en
site: post
type: article
lang: en
route_role: core
translation_key: post.delivery.platform-deliverables
translation_status: ai_edited
title: 'Platform Deliverables: One Master, Many Safe Areas'
summary: One master everywhere is the most expensive shortcut. Keep one master, derive platform versions by frame, runtime, captions, loudness, and cover; every version traces back.
slug: platform-deliverables
aliases:
- platform-deliverables
canonical_site: post
canonical_path: /en/article/platform-deliverables/
status: published
diagram: /images/diagrams/en/platform-deliverables.svg
diagram_alt: Multi-platform delivery matrix diagram
diagram_caption: 'Diagram: one row per platform. Do not upload the master; derive and log each version.'
difficulty: intermediate
stage: handbook
format: workflow
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S28
- S29
- S13
test_context: 'Review setup: Windows 11 (RTX 3060) + macOS 14 (M1); re-run in DaVinci Resolve 20 and Premiere Pro 2025; results vary by machine.'
known_failures: 'Known failures: older-version timelines break; camera Logs need remapping; lost proxies require relinking.'
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [post.color.primary-correction, post.assets.project-structure, shoot.camera.composition]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["finish"]
---
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="platform-deliverables-core">
  <img src="/images/diagrams/en/platform-deliverables.svg" alt="Multi-platform delivery matrix diagram">
  <figcaption>Diagram: one row per platform. Do not upload the master; derive and log each version.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## The edit-room answer
<p><strong>One master everywhere is the most expensive shortcut. Keep one master, derive platform versions by frame, runtime, captions, loudness, and cover; every version traces back.</strong></p>

## Steps to run

1. One master; every platform version traces back
2. Each platform has frame, runtime, caption, and loudness specs
3. Vertical is recomposed, not center-cropped
4. All three caption types are played
5. Full QC per platform
6. Filename includes platform and version

## Lock the master before the platforms

<p>Keep one master: highest resolution, highest bitrate, no captions, no titles, no platform compression. Platform versions derive from it; never edit the master. Filenames carry project, date, version, status; no final/final2.</p><p>Write the platform list first: one primary, two distribution, one website/private. For each, write frame, runtime, bitrate, captions, cover, loudness. Without the list, the wrong frame is discovered on upload day.</p>

## Frame and safe area: not one crop

<p>16:9 to 9:16 is not cropping the sides. Eyes, hands, product, and captions must be recomposed. Check each platform's safe area, especially the top and bottom buttons in vertical. A key action at the edge of the wide is lost in vertical.</p><p>Shoot two compositions: landscape wide, vertical medium. Cropping in post saves only part; if the set did not leave room, post zooms and loses both quality and composition.</p>

## Captions: burned, sidecar, open

<p>Burned-in captions are in the picture and cannot be turned off; sidecar captions may not display; open captions serve access and silent viewing. Test all three by playing, not by checking file existence.</p><p>Caption safe area, size, lines, and CPS follow the platform. Vertical captions must not cover the mouth; landscape captions stay inside 90%. Do not squeeze two-language small type; split versions.</p>

## Loudness and QC: the platform compresses again

<p>Deliver to platform loudness; do not expect the platform to fix it. Dialogue-led work often sits at -16 LUFS; music and ads follow platform rules. Short drama and feed can be slightly hotter but not so hot that the platform compresses. Watch the upload end to end for black frames, freezes, audio drops, and caption drift.</p><p>One QC row per platform: file, frame, runtime, loudness, captions, cover, title, link. Ticks are not paperwork; they identify which version failed.</p>

## Boundary

## Worked example

Before scaling, run the page's own subject once: One master; every platform version traces back

Check the figures: derive 2 platform versions from 1 master, play all 3 caption types, keep landscape captions inside 90% safe area, and show what is for sale in the first 3 seconds.

## Failure and fix

<p>A product ad was cut in 16:9 with the product at frame right. The 9:16 center crop left half the product, and captions covered the hand. After upload, the first three seconds did not show what was sold and completion halved.</p><p>The fix is recomposition, not a product close-up sticker. Shoot a vertical medium on set so post has room; without it, a re-shoot is cheaper than patching.</p>

## Reusable output

<a href="../../assets/templates/platform-deliverables-record.en.md" download>Download the Platform Deliverables: One Master, Many Safe Areas work record (Markdown)</a>

<figure data-media-id="post-platform-deliverables-deep-check">
  <img src="/images/diagrams/en/post-platform-deliverables-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
</figure>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | One master; every platform version traces back. | Pass / fail, with date |
| Check 2 | Each platform has frame, runtime, caption, and loudness specs. | Pass / fail, with date |
| Check 3 | Vertical is recomposed, not center-cropped. | Pass / fail, with date |
| Check 4 | All three caption types are played. | Pass / fail, with date |
| Check 5 | Full QC per platform. | Pass / fail, with date |
| Check 6 | Filename includes platform and version. | Pass / fail, with date |

<figure class="article-photo" data-media-id="photo-post-elephants-dream-s7-both" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-elephants-dream-s7-both-400.webp 640w, /assets/media/derived/photo-post-elephants-dream-s7-both-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-elephants-dream-s7-both-800.webp" alt="Licensed stock context photo related to Platform Deliverables: One Master, Many Safe Areas (not a test of this page)" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Platform Deliverables: One Master, Many Safe Areas. <span class="media-credit">Photo: Ton Roosendaal et al. · CC BY 2.5 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-production-studio-2-4039600786" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-production-studio-2-4039600786-400.webp 640w, /assets/media/derived/photo-post-production-studio-2-4039600786-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-production-studio-2-4039600786-800.webp" alt="Licensed stock context photo related to Platform Deliverables: One Master, Many Safe Areas (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Platform Deliverables: One Master, Many Safe Areas. <span class="media-credit">Photo: Atomic Taco from Seattle, WA, USA · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S28] [No Film School: How to Start a Video Production Company](https://nofilmschool.com/how-start-video-production-company) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Lock the master before the platforms" section against Netflix delivery help, not general platform rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Frame and safe area: not one crop" section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S13] [DCI: Digital Cinema System Specification](https://www.dcimovies.com/dci-specification/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Captions: burned, sidecar, open" section against DCI digital-cinema specification, not streaming upload rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261204100336/https://www.dcimovies.com/dci-specification/)

<!-- SOURCES_END -->
