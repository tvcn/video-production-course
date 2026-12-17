---
id: post.assets.proxy-cache.en
site: post
type: article
lang: en
route_role: core
translation_key: post.assets.proxy-cache
translation_status: reviewed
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
diagram_caption: Watch "Put proxies and cache on a second SSD." and "Keep twenty percent
  free on the system drive"; judge whether removing one shot makes the scene faster
  rather than muddier.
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
---
<!-- DEEP_DIVE_START -->
<p>A proxy is a low-resolution copy for editing; a cache is a preview file generated for playback. Deleting cache does not lose media; deleting proxies takes the timeline offline. Keep them in separate folders.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="proxy-cache-core">
  <img src="/images/diagrams/en/proxy-cache.svg" alt="Structure diagram for Proxy and Cache: Do Not Fill the Drive.">
  <figcaption>Watch "Put proxies and cache on a second SSD." and "Keep twenty percent free on the system drive"; judge whether removing one shot makes the scene faster rather than muddier.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-proxy-cache-deep-check">
  <img src="/images/diagrams/en/post-proxy-cache-check-en.svg" width="1280" height="720" alt="Proxy and Cache: Do Not Fill the Drive First three-step field check diagram">
  <figcaption>Compare these three checks before starting: Put proxies and cache on a second SSD; Keep twenty percent free on the system drive…. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Put proxies in a Proxy folder and cache in the software's cache directory

Conclusion:Keep proxies and cache on a separate drive; a full edit drive drops frames.

<p><strong>Proxies and cache are different things</strong></p>
<p>Put proxies in a Proxy folder and cache in the software's cache directory; clean cache only.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Put proxies and cache on a second SSD and keep 20 percent free on the system drive | Do not let a cleaner app delete "media cache" in one click. It may sweep proxies and originals. Confirm the path before deleting |
| Field conditions | Field practice: Put proxies and cache on a second SSD and keep 20 percent free on the system drive | Do not delete originals for space; cache can be rebuilt, media cannot |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>Do not let a cleaner app delete "media cache" in one click. It may sweep proxies and originals. Confirm the path before deleting.</p>

## Do this

<p>Put proxies and cache on a second SSD and keep 20 percent free on the system drive. When the edit drive fills, clear cache, not originals.</p>

<p>Proxies and cache belong on a separate drive; a full edit drive drops frames.</p><ol><li>Put proxies and cache on a second SSD.</li><li>Keep twenty percent free on the system drive and never let the edit drive go red.</li><li>When space runs out, clear cache first; never delete originals.</li></ol>

## Worked example

Conditions: Keep proxies and cache on a separate drive;

| Step | Operation | Observable result |
|---|---|---|
| 1 | Put proxies and cache on a second SSD | Proxies and cache sit on the second drive and the edit drive still has free space |
| 2 | Keep twenty percent free on the system drive and never let the edit drive go red | The system drive keeps at least twenty percent free with no red warning |
| 3 | When space runs out, clear cache first; never delete originals | After clearing cache, the project rebuilds and every original remains. |

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 2, 3 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

Worked example: 4K footage at 400 Mbps transcoded to 40 Mbps proxies is 10% of the bitrate; a 2 hour shoot drops from 360 GB to 36 GB.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Do not let a cleaner app delete "media cache" in one click | Put proxies and cache on a second SSD. | Keep twenty percent free on the system drive and never let the edit drive go red | Proxies and cache sit on the second drive and the edit drive still has free space |
| Do not delete originals for space; cache can be rebuilt, media cannot | When space runs out, clear cache first; never delete originals. | Check 1 is only staged ("Proxies and cache sit on the second drive and the edit drive still has free space | The system drive keeps at least twenty percent free with no red warning |
| Keep proxies and cache on a separate drive; | Put proxies in a Proxy folder and cache in the software's cache directory | Do not delete originals for space; cache can be rebuilt, media cannot | After clearing cache, the project rebuilds and every original remains. |

## Failure and fix

<p>Do not delete originals for space; cache can be rebuilt, media cannot.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("Proxies and cache sit on the second drive and the edit drive still has free space"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("The system drive keeps at least twenty percent free with no red warning"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not delete originals for space; cache can be rebuilt, media cannot.</li></ul>

## Reusable output

<a href="../../assets/templates/proxy-cache-record.en.md" download>Download the Proxy and Cache: Do Not Fill the Drive First work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Do not let a cleaner app delete "media cache" in one click", with "Put proxies and cache on a second SSD." as the first action and "Proxies and cache sit on the second drive and the edit drive still has free space" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Put proxies and cache on a second SSD.". If any of the three items does not match, return to step one and write down why.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Proxies and cache sit on the second drive and the edit drive still has free space.</li><li><strong>2.</strong> The system drive keeps at least twenty percent free with no red warning.</li><li><strong>3.</strong> After clearing cache, the project rebuilds and every original remains.</li></ul>

<ul><li>Proxies and cache sit on the second drive and the edit drive still has free space.</li><li>The system drive keeps at least twenty percent free with no red warning.</li><li>After clearing cache, the project rebuilds and every original remains.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Take 30 seconds of footage and make an A/B, changing only "Put proxies and cache on a second SSD.". Note one timecode and one difference before keeping it.</p>



<figure class="article-photo" data-media-id="photo-post-color-grading-on-tortuga-verde-chelonia-mydas-san-pe" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-color-grading-on-tortuga-verde-chelonia-mydas-san-pe-400.webp 640w, /assets/media/derived/photo-post-color-grading-on-tortuga-verde-chelonia-mydas-san-pe-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-color-grading-on-tortuga-verde-chelonia-mydas-san-pe-800.webp" alt="Licensed stock context photo related to Proxy and Cache: Do Not Fill the Drive First (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Proxy and Cache: Do Not Fill the Drive First. <span class="media-credit">Photo: Diego Delso · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-studio-f-r-elektronische-musik-lawo-ptr-wdr-colo" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-studio-f-r-elektronische-musik-lawo-ptr-wdr-colo-400.webp 640w, /assets/media/derived/photo-post-studio-f-r-elektronische-musik-lawo-ptr-wdr-colo-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-studio-f-r-elektronische-musik-lawo-ptr-wdr-colo-800.webp" alt="Licensed stock context photo related to Proxy and Cache: Do Not Fill the Drive First (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Proxy and Cache: Do Not Fill the Drive First. <span class="media-credit">Photo: McNitefly · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Directing Non-Actors: Give Them a Task, Not a Performance](https://story.tvcn.org/en/article/directing-nonactors/) upstream, [Post workstation: NLE, proxies, nodes](https://tools.tvcn.org/en/article/deep-post-workstation/) downstream and [Backup Recovery: Rehearse One Restore](https://post.tvcn.org/en/article/backup-recovery/) sideways.

## References and further reading

- [S70] [FFmpeg: Documentation](https://ffmpeg.org/documentation.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Proxies and cache are different things" section against FFmpeg codec/muxing documentation, not a delivery spec; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S35] [Avid: Resource Center](https://www.avid.com/resource-center) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Limits" section against Avid resource center, not an independent review; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "On set" section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
<!-- SOURCES_END -->

