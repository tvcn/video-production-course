---
id: tools.tool.tool-storage-time-calc.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.tool.tool-storage-time-calc
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "Card recording time: how long 128GB lasts at 200Mbps"
summary: "Card runtime converts Mbps to MB/s before dividing: 200Mbps is 25MB/s, and 128GB gives about 119GiB usable, roughly 81 minutes; with dual-card backup count only one usable copy."
slug: tool-storage-time-calc
aliases: [tool-storage-time-calc]
canonical_site: tools
canonical_path: /en/article/tool-storage-time-calc/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/en/cr-tool-storage-time-calc-en.svg
diagram_alt: "Four-step check diagram for Card recording time: how long 128GB lasts at 200Mbps"
diagram_caption: 'This figure maps Card recording time: how long 128GB lasts at 200Mbps in order — Check bitrate: confirm the actual recording Mbps in the camera menu for that codec and frame rate, not just resolution; then Convert speed: Mbps / 8 = MB/s, then estimate usable capacity at 93% of the nominal card size.'
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [tools.producing.call-sheet, tools.producing.budget-map, tools.camera.camera-choice]
content_type: practical-guide
formats: []
stages: ["generation", "delivery"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<!-- DIAGRAM_START -->

## Diagram

<figure data-media-id="tool-storage-time-calc-core">
 <img src="/images/diagrams/en/cr-tool-storage-time-calc-en.svg" width="1280" height="720" alt="Four-step check diagram for Card recording time: how long 128GB lasts at 200Mbps">
 <figcaption>This figure maps Card recording time: how long 128GB lasts at 200Mbps in order — Check bitrate: confirm the actual recording Mbps in the camera menu for that codec and frame rate, not just resolution; then Convert speed: Mbps / 8 = MB/s, then estimate usable capacity at 93% of the nominal card size.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-storage-time-calc-deep-check">
 <img src="/images/diagrams/en/tools-tool-storage-time-calc-check-en.svg" width="1280" height="720" alt="Card recording time: how long 128GB lasts at 200Mbps three-step field check diagram">
</figure>

## The tool answer
<p><strong>Card runtime is usable capacity divided by bitrate: Mbps divided by 8 gives MB/s, so 200Mbps is 25MB/s and 119GiB yields about 81.5 minutes.</strong></p>

## Scope and limits

<ul><li>Not covered by “Card recording time: how long 128GB lasts at 200Mbps”: legal advice, hardware repair, and projects that lack baseline inputs or a way to retest the result</li></ul>

## How to do it

<ol><li>Check bitrate: confirm the actual recording Mbps in the camera menu for that codec and frame rate, not just resolution.</li><li>Convert speed: Mbps / 8 = MB/s, then estimate usable capacity at 93% of the nominal card size.</li><li>Compute runtime: usable GiB x 1024 / MB/s gives seconds, divide by 60 for minutes and multiply by a 0.9 safety factor.</li><li>Apply backup policy: with simultaneous dual-card recording count only one card as editable capacity; for two cameras add both runtimes and check remaining space per operator.</li></ol>

## Worked example

Set-up: one 128GB card, 200Mbps, 93% usable. Recalc: 128 x 0.93 is about 119GiB; 200 / 8 = 25MB/s; 119 x 1024 / 25 is about 4,874 seconds or 81.2 minutes; a 0.9 factor gives 73.1 minutes; dual-card backup keeps 73.1 usable minutes rather than 146.2. Retest: record five minutes and expect about 25 x 300 = 7,500MB within 10%.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Check bitrate: confirm the actual recording Mbps in the camera menu for that codec and frame rate, not just resolution. | Pass / fail, with date |
| Check 2 | Convert speed: Mbps / 8 = MB/s, then estimate usable capacity at 93% of the nominal card size. | Pass / fail, with date |
| Check 3 | Compute runtime: usable GiB x 1024 / MB/s gives seconds, divide by 60 for minutes and multiply by a 0.9 safety factor. | Pass / fail, with date |
| Check 4 | Apply backup policy: with simultaneous dual-card recording count only one card as editable capacity; for two cameras add both runtimes and check remaining space per operator. | Pass / fail, with date |

## Same-site next reads

<a href="../tool-audio-gain-staging/">Gain staging for location sound: three steps to land peaks at -12dBFS</a> · <a href="../tool-tripod-load-calc/">Tripod load and wind: whether a 10kg head safely carries a 6kg camera</a>

<figure class="article-photo" data-media-id="photo-tools-digico-quantum-852-digital-mixing-console-202507" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-digico-quantum-852-digital-mixing-console-202507-400.webp 640w, /assets/media/derived/photo-tools-digico-quantum-852-digital-mixing-console-202507-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-digico-quantum-852-digital-mixing-console-202507-800.webp" alt="Licensed stock context photo related to Card recording time: how long 128GB lasts at 200Mbps (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Card recording time: how long 128GB lasts at 200Mbps. <span class="media-credit">Photo: TurnOnTheNight · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, tool specs, prices, regional availability and software versions change over time, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
