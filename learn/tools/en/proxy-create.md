---
id: tools.tutorial.proxy-create.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.tutorial.proxy-create
translation_status: reviewed
title: 'Proxy Creation: Match the Timeline'
summary: Generate proxies to match timeline and delivery; full-res editing makes subtitles
  and framing wrong.
slug: proxy-create
aliases:
- proxy-create
canonical_site: tools
canonical_path: /en/article/proxy-create/
status: published
diagram: /images/diagrams/en/proxy-create.svg
diagram_alt: 'Structure diagram for Proxy Creation: Match the Timeline.'
diagram_caption: Watch "Generate quarter-resolution ProRes Proxy." and "Keep them
  on a separate SSD."; judge whether the spec maps to one concrete shooting problem.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.delivery.publish-checklist, tools.capability.reflector, shoot.camera.composition]
source_kind: sourced
sources:
- S34
- S60
- S60
---
<!-- DEEP_DIVE_START -->
<p>Do not rename files or change folder structure when generating proxies. The editor relinks by original name and timecode; renaming turns relinking into manual hunting.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="proxy-create-core">
  <img src="/images/diagrams/en/proxy-create.svg" alt="Structure diagram for Proxy Creation: Match the Timeline.">
  <figcaption>Watch "Generate quarter-resolution ProRes Proxy." and "Keep them on a separate SSD."; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-proxy-create-deep-check">
  <img src="/images/diagrams/en/tools-proxy-create-check-en.svg" width="1280" height="720" alt="Proxy Creation: Match the Timeline three-step field check diagram">
  <figcaption>Compare these three checks before starting: Generate quarter-resolution ProRes Proxy; Keep them on a separate SSD. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Pick proxy resolution from timeline needs: multicam 4K can go to 1080p or 720p, but frame rate and color space must match the original

Conclusion:Generate proxies to match timeline and delivery; full-res editing makes subtitles and framing wrong.

<p><strong>Proxies keep names, timecode and reel</strong></p>
<p>Pick proxy resolution from timeline needs: multicam 4K can go to 1080p or 720p, but frame rate and color space must match the original.</p>

<p><strong>Proxy specs: editable, relinkable, never the master</strong></p>
<p>A proxy is not "just a small file." It must relink at the same timecode, frame rate and filename, or the cut shifts when you return to the original.</p>
<ol><li>Common: 1080p ProRes Proxy or high-bitrate H.264, same frame rate as source, audio kept.</li><li>Add <code>_proxy</code> to the filename; do not change reel names. Relink against the original media path.</li><li>Keep originals separate from the proxy project. Never grade the proxy as final.</li></ol>
<p>Acceptance: pick a random cut point and relink to the original; the frame should not shift and audio should stay in sync. If it shifts, check frame rate and timecode.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Make quarter-resolution ProRes Proxy files on a separate SSD | A proxy is not delivery. Before the master, confirm the timeline points at originals; exporting from proxies loses a generation |
| Field conditions | Field practice: Common: 1080p ProRes Proxy or high-bitrate H | Do not export from proxies; relinking to originals shifts every subtitle |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>A proxy is not delivery. Before the master, confirm the timeline points at originals; exporting from proxies loses a generation.</p>

## Do this

<p>Make quarter-resolution ProRes Proxy files on a separate SSD. Relink and check timecode and framing.</p>

<p>Proxies follow timeline and delivery resolution; do not cut at full resolution. Wrong proxies misplace subtitles and framing.</p><ol><li>Generate quarter-resolution ProRes Proxy.</li><li>Keep them on a separate SSD.</li><li>On relink, check timecode and framing.</li></ol>

## Worked example

Conditions: Generate proxies to match timeline and delivery;

| Step | Operation | Observable result |
|---|---|---|
| 1 | Common: 1080p ProRes Proxy or high-bitrate H.264, same frame rate as source, audio kept | Proxies are quarter-resolution ProRes Proxy on a separate SSD. |
| 2 | Add _proxy to the filename; do not change reel names. Relink against the original media path | Timeline and proxy names map back to originals. |
| 3 | Keep originals separate from the proxy project. Never grade the proxy as final | After relink, timecode and framing match the proxy cut. |

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 108, 264, 2, 3 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| A proxy is not delivery. | Generate quarter-resolution ProRes Proxy. | Keep them on a separate SSD. | Proxies are quarter-resolution ProRes Proxy on a separate SSD. |
| Do not export from proxies; relinking to originals shifts every subtitle | On relink, check timecode and framing. | Check 1 is only staged ("Proxies are quarter-resolution ProRes Proxy on a separate SSD | Timeline and proxy names map back to originals. |
| Generate proxies to match timeline and delivery; | Pick proxy resolution from timeline needs: multicam 4K can go to 1080p or 720p, but frame rate and color space must match the original | Do not export from proxies; relinking to originals shifts every subtitle | After relink, timecode and framing match the proxy cut. |

## Failure and fix

<p>Do not export from proxies; relinking to originals shifts every subtitle.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("Proxies are quarter-resolution ProRes Proxy on a separate SSD"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("Timeline and proxy names map back to originals"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not export from proxies; relinking to originals shifts every subtitle.</li></ul>

## Reusable output

<a href="../../assets/templates/proxy-create-record.en.md" download>Download the Proxy Creation: Match the Timeline work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "A proxy is not delivery.", with "Generate quarter-resolution ProRes Proxy." as the first action and "Proxies are quarter-resolution ProRes Proxy on a separate SSD." as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Generate quarter-resolution ProRes Proxy.". If any of the three items does not match, return to step one and write down why.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Proxies are quarter-resolution ProRes Proxy on a separate SSD.</li><li><strong>2.</strong> Timeline and proxy names map back to originals.</li><li><strong>3.</strong> After relink, timecode and framing match the proxy cut.</li></ul>

<ul><li>Proxies are quarter-resolution ProRes Proxy on a separate SSD.</li><li>Timeline and proxy names map back to originals.</li><li>After relink, timecode and framing match the proxy cut.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Run a 60-second test with the gear you already own, measuring only "Generate quarter-resolution ProRes Proxy.". Record two numbers: what you need and what the gear actually gives.</p>



<figure class="article-photo" data-media-id="photo-tools-2012-blackmagic-cinema-camera-back-2013-cp" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-2012-blackmagic-cinema-camera-back-2013-cp-400.webp 640w, /assets/media/derived/photo-tools-2012-blackmagic-cinema-camera-back-2013-cp-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-2012-blackmagic-cinema-camera-back-2013-cp-800.webp" alt="Licensed stock context photo related to Proxy Creation: Match the Timeline (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Proxy Creation: Match the Timeline. <span class="media-credit">Photo: Morio · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-agfa-f28mm-ver-01-02" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-agfa-f28mm-ver-01-02-400.webp 640w, /assets/media/derived/photo-tools-agfa-f28mm-ver-01-02-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-agfa-f28mm-ver-01-02-800.webp" alt="Licensed stock context photo related to Proxy Creation: Match the Timeline (not a test of this page)" width="1280" height="1023" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Proxy Creation: Match the Timeline. <span class="media-credit">Photo: Alexey V. Kurochkin · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Edit, Grade & Sound](https://tvcn.org/en/article/path-post/) upstream, [Proxy Workflow: Cut First, Quality Later](https://post.tvcn.org/en/article/proxy-workflow/) downstream and [Multicam Sync: Timecode and Clap](https://tools.tvcn.org/en/article/sync-multicam/) sideways.

## References and further reading

- [S34] [Adobe: Premiere Pro Guide](https://helpx.adobe.com/premiere-pro/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Proxy specs: editable, relinkable, never the master" section against official Premiere Pro guide, not a verdict on workflow quality; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20250821095308/https://helpx.adobe.com/premiere-pro/user-guide.html)
- [S60] [Apple: Final Cut Pro Guide](https://support.apple.com/guide/final-cut-pro/welcome/mac) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Proxies keep names, timecode and reel" section against official Final Cut Pro guide, not a verdict on workflow quality; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261013053118/https://support.apple.com/guide/final-cut-pro/welcome/mac)
<!-- SOURCES_END -->

