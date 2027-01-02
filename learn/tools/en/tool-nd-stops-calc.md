---
id: tools.calculator.tool-nd-stops-calc.en
site: tools
type: calculator
lang: en
route_role: core
translation_key: tools.calculator.tool-nd-stops-calc
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "ND stops: how many stops take 1/1000 to 1/50"
summary: "ND stops halve light each step: getting from 1/1000 to 1/50 is a 20-fold change, log2(20) is about 4.32, so a 5-stop ND lands at 1/31 and small ISO or iris tweaks finish the match."
slug: tool-nd-stops-calc
aliases: [tool-nd-stops-calc]
canonical_site: tools
canonical_path: /en/article/tool-nd-stops-calc/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/en/cr-tool-nd-stops-calc-en.svg
diagram_alt: "Four-step check diagram for ND stops: how many stops take 1/1000 to 1/50"
diagram_caption: 'This figure maps ND stops: how many stops take 1/1000 to 1/50 in order — Meter a baseline: with iris and ISO fixed, shoot one frame without ND and record the correct shutter speed T1; then Set a target: choose shutter from frame rate, for example about 1/50 at 25fps with a 180-degree shutter, called T2.'
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [tools.producing.call-sheet, tools.producing.budget-map, tools.camera.camera-choice]
content_type: practical-guide
formats: []
stages: ["generation"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<!-- DIAGRAM_START -->

## Diagram

<figure data-media-id="tool-nd-stops-calc-core">
 <img src="/images/diagrams/en/cr-tool-nd-stops-calc-en.svg" width="1280" height="720" alt="Four-step check diagram for ND stops: how many stops take 1/1000 to 1/50">
 <figcaption>This figure maps ND stops: how many stops take 1/1000 to 1/50 in order — Meter a baseline: with iris and ISO fixed, shoot one frame without ND and record the correct shutter speed T1; then Set a target: choose shutter from frame rate, for example about 1/50 at 25fps with a 180-degree shutter, called T2.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-nd-stops-calc-deep-check">
 <img src="/images/diagrams/en/tools-tool-nd-stops-calc-check-en.svg" width="1280" height="720" alt="ND stops: how many stops take 1/1000 to 1/50 three-step field check diagram">
</figure>

## The tool answer
<p><strong>ND stops are powers of two: divide target shutter time by current shutter time, take log2 for the stops needed, round to the nearest whole stop and trim with ISO.</strong></p>

## Scope and limits

<ul><li>“ND stops: how many stops take 1/1000 to 1/50” stops short of legal advice and hardware repair, and assumes baseline inputs you can use to retest the result</li></ul>

## How to do it

<ol><li>Meter a baseline: with iris and ISO fixed, shoot one frame without ND and record the correct shutter speed T1.</li><li>Set a target: choose shutter from frame rate, for example about 1/50 at 25fps with a 180-degree shutter, called T2.</li><li>Compute stops: divide T2 by T1, then take log2; a 20-fold ratio is about 4.32 stops, so choose a 5-stop ND and meter again.</li><li>Trim and retest: if the ND frame is 0.7 stop dark, open the iris or raise ISO and shoot a comparison to confirm highlights are not clipped.</li></ol>

## Worked example

Set-up: baseline 1/1000 second, target 1/50. Recalc: shutter-time ratio (1/50) / (1/1000) = 20; stops log2(20) is about 4.32, rounded to 5; with 5 stops the shutter becomes 1/1000 x 2^5 = 32/1000, or about 1/31, leaving 0.68 stop for ISO. Retest: compare histograms and keep highlight difference within 0.3 stop.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Meter a baseline: with iris and ISO fixed, shoot one frame without ND and record the correct shutter speed T1. | Pass / fail, with date |
| Check 2 | Set a target: choose shutter from frame rate, for example about 1/50 at 25fps with a 180-degree shutter, called T2. | Pass / fail, with date |
| Check 3 | Compute stops: divide T2 by T1, then take log2; a 20-fold ratio is about 4.32 stops, so choose a 5-stop ND and meter again. | Pass / fail, with date |
| Check 4 | Trim and retest: if the ND frame is 0.7 stop dark, open the iris or raise ISO and shoot a comparison to confirm highlights are not clipped. | Pass / fail, with date |

## Same-site next reads

<a href="../tool-storage-time-calc/">Card recording time: how long 128GB lasts at 200Mbps</a> · <a href="../tool-audio-gain-staging/">Gain staging for location sound: three steps to land peaks at -12dBFS</a>

<figure class="article-photo" data-media-id="photo-tools-anchor-hoister-ericssons-battery-monitor-nara-11" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-anchor-hoister-ericssons-battery-monitor-nara-11-400.webp 640w, /assets/media/derived/photo-tools-anchor-hoister-ericssons-battery-monitor-nara-11-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-anchor-hoister-ericssons-battery-monitor-nara-11-800.webp" alt="Licensed stock context photo related to ND stops: how many stops take 1/1000 to 1/50 (not a test of this page)" width="1280" height="901" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: ND stops: how many stops take 1/1000 to 1/50. <span class="media-credit">Photo: Unknown authorUnknown author or not provided · Public Domain · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, tool specs, prices, regional availability and software versions change over time, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
