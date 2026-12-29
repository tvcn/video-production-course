---
id: tools.tutorial.proxy-create.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.tutorial.proxy-create
translation_status: ai_edited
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
diagram_caption: 'This figure maps Proxy Creation: Match the Timeline in order — Generate quarter-resolution ProRes Proxy; then Keep them on a separate SSD.'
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
content_type: practical-guide
formats: []
stages: ["generation"]
---
<p>Do not rename files or change folder structure when generating proxies. The editor relinks by original name and timecode; renaming turns relinking into manual hunting.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="proxy-create-core">
 <img src="/images/diagrams/en/proxy-create.svg" alt="Structure diagram for Proxy Creation: Match the Timeline.">
 <figcaption>This figure maps Proxy Creation: Match the Timeline in order — Generate quarter-resolution ProRes Proxy; then Keep them on a separate SSD.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-proxy-create-deep-check">
 <img src="/images/diagrams/en/tools-proxy-create-check-en.svg" width="1280" height="720" alt="Proxy Creation: Match the Timeline three-step field check diagram">
</figure>

## The practical answer
<p><strong>Generate proxies to match timeline and delivery; full-res editing makes subtitles and framing wrong.</strong></p>

## Proxies keep names, timecode and reel

<p>Pick proxy resolution from timeline needs: multicam 4K can go to 1080p or 720p, but frame rate and color space must match the original.</p>

## Proxy specs: editable, relinkable, never the master

<p>A proxy is not "just a small file." It must relink at the same timecode, frame rate and filename, or the cut shifts when you return to the original.</p>
<ol><li>Common: 1080p ProRes Proxy or high-bitrate H.264, same frame rate as source, audio kept.</li><li>Add <code>_proxy</code> to the filename; do not change reel names. Relink against the original media path.</li><li>Keep originals separate from the proxy project. Never grade the proxy as final.</li></ol>
<p>Acceptance: pick a random cut point and relink to the original; the frame should not shift and audio should stay in sync. If it shifts, check frame rate and timecode.</p>

## Scope and limits

<p>A proxy is not delivery. Before the master, confirm the timeline points at originals; exporting from proxies loses a generation.</p>
<ul><li>Do not export from proxies; relinking to originals shifts every subtitle</li></ul>

## How to do it

<ol><li>Generate quarter-resolution ProRes Proxy.</li><li>Keep them on a separate SSD.</li><li>On relink, check timecode and framing.</li></ol>

## Worked example

<p>Sample dry run for "Proxy Creation: Match the Timeline" (illustrative only): (1) Generate quarter-resolution ProRes Proxy. (2) Keep them on a separate SSD. (3) On relink, check timecode and framing. Check Proxies are quarter-resolution ProRes Proxy on a separate SSD. If the check fails for "Proxy Creation: Match the Timeline", redo the related step rather than hiding the gap.</p>

## Reusable output

<a href="../../assets/templates/proxy-create-record.en.md" download>Download the Proxy Creation: Match the Timeline work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Proxies are quarter-resolution ProRes Proxy on a separate SSD. | Pass / fail, with date |
| Check 2 | Timeline and proxy names map back to originals. | Pass / fail, with date |
| Check 3 | After relink, timecode and framing match the proxy cut. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S34] [Adobe: Premiere Pro Guide](https://helpx.adobe.com/premiere-pro/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Proxy specs: editable, relinkable, never the master" section against official Premiere Pro guide, not a verdict on workflow quality; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20250821095308/https://helpx.adobe.com/premiere-pro/user-guide.html)
- [S60] [Apple: Final Cut Pro Guide](https://support.apple.com/guide/final-cut-pro/welcome/mac) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Proxies keep names, timecode and reel" section against official Final Cut Pro guide, not a verdict on workflow quality; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261013053118/https://support.apple.com/guide/final-cut-pro/welcome/mac)

<!-- SOURCES_END -->
