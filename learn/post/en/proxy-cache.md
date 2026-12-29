---
id: post.assets.proxy-cache.en
site: post
type: article
lang: en
route_role: core
translation_key: post.assets.proxy-cache
translation_status: ai_edited
title: 'Proxy and Cache: Do Not Fill the Drive First'
summary: Keep proxies and cache on a separate drive; a full edit drive drops frames.
slug: proxy-cache
aliases:
- proxy-cache
canonical_site: post
canonical_path: /en/article/proxy-cache/
status: published
diagram: /images/diagrams/en/proxy-cache.svg
diagram_alt: 'Structure diagram for Proxy and Cache: Do Not Fill the Drive.'
diagram_caption: 'Follow the arrows for Proxy and Cache: Do Not Fill the Drive First: begin with Put proxies and cache on a second SSD; move on to Keep twenty percent free on the system drive and never let the edit drive go red.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.editing.proxy-workflow, post.delivery.qc, shoot.camera.composition]
source_kind: sourced
sources:
- S70
- S35
- S29
- S60
content_type: practical-guide
formats: []
stages: []
---
<p>A proxy is a low-resolution copy for editing; a cache is a preview file generated for playback. Deleting cache does not lose media; deleting proxies takes the timeline offline. Keep them in separate folders.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="proxy-cache-core">
 <img src="/images/diagrams/en/proxy-cache.svg" alt="Structure diagram for Proxy and Cache: Do Not Fill the Drive.">
 <figcaption>Follow the arrows for Proxy and Cache: Do Not Fill the Drive First: begin with Put proxies and cache on a second SSD; move on to Keep twenty percent free on the system drive and never let the edit drive go red.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-proxy-cache-deep-check">
 <img src="/images/diagrams/en/post-proxy-cache-check-en.svg" width="1280" height="720" alt="Proxy and Cache: Do Not Fill the Drive First three-step field check diagram">
</figure>

## What the cut needs
<p><strong>Keep proxies and cache on a separate drive; a full edit drive drops frames.</strong></p>

## Proxies and cache are different things

<p>Put proxies in a Proxy folder and cache in the software's cache directory; clean cache only.</p>

## Scope and limits

<p>Do not let a cleaner app delete "media cache" in one click. It may sweep proxies and originals. Confirm the path before deleting.</p>
<ul><li>Do not delete originals for space; cache can be rebuilt, media cannot</li></ul>

## How to do it

<ol><li>Put proxies and cache on a second SSD.</li><li>Keep twenty percent free on the system drive and never let the edit drive go red.</li><li>When space runs out, clear cache first; never delete originals.</li></ol>

## Worked example

<p>Dry-run example for "Proxy and Cache: Do Not Fill the Drive First" (not a measurement): begin with Put proxies and cache on a second SSD; then Keep twenty percent free on the system drive and never let the edit drive go red; then When space runs out, clear cache first; never delete originals. Verify one pass signal: Proxies and cache sit on the second drive and the edit drive still has free space. For "Proxy and Cache: Do Not Fill the Drive First", a failed check sends you back to the source step, not to a post-production patch.</p>

## Reusable output

<a href="../../assets/templates/proxy-cache-record.en.md" download>Download the Proxy and Cache: Do Not Fill the Drive First work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Proxies and cache sit on the second drive and the edit drive still has free space. | Pass / fail, with date |
| Check 2 | The system drive keeps at least twenty percent free with no red warning. | Pass / fail, with date |
| Check 3 | After clearing cache, the project rebuilds and every original remains. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S70] [FFmpeg: Documentation](https://ffmpeg.org/documentation.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Proxies and cache are different things" section against FFmpeg codec/muxing documentation, not a delivery spec; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S35] [Avid: Resource Center](https://www.avid.com/resource-center) — Accessed 2026-11-26. Used to check terminology and method against Avid resource center, not an independent review; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check terminology and method against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->
