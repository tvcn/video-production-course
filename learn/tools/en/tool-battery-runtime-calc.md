---
id: tools.tool.tool-battery-runtime-calc.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.tool.tool-battery-runtime-calc
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "Battery runtime math: how many hours four 50Wh packs really power"
summary: "Estimate battery runtime by power: each 50Wh pack yields 80 percent usable energy; a camera, monitor and wireless receiver drawing 28W total gives about 5.7 hours from four packs, then derate eight percent for cold."
slug: tool-battery-runtime-calc
aliases: [tool-battery-runtime-calc]
canonical_site: tools
canonical_path: /en/article/tool-battery-runtime-calc/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/en/cr-tool-battery-runtime-calc-en.svg
diagram_alt: "Four-step check diagram for Battery runtime math: how many hours four 50Wh packs really power"
diagram_caption: 'How Battery runtime math: how many hours four 50Wh packs really power works, step by step: List loads: add nominal watts for camera, monitor, wireless receiver and recorder; if a rating is unclear, multiply measured voltage by current; after that, Calculate usable energy: multiply each pack''s rated Wh by 0.8 usable, then by the number of packs, leaving a reserve above cutoff.'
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

<figure data-media-id="tool-battery-runtime-calc-core">
 <img src="/images/diagrams/en/cr-tool-battery-runtime-calc-en.svg" width="1280" height="720" alt="Four-step check diagram for Battery runtime math: how many hours four 50Wh packs really power">
 <figcaption>How Battery runtime math: how many hours four 50Wh packs really power works, step by step: List loads: add nominal watts for camera, monitor, wireless receiver and recorder; if a rating is unclear, multiply measured voltage by current; after that, Calculate usable energy: multiply each pack's rated Wh by 0.8 usable, then by the number of packs, leaving a reserve above cutoff.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-battery-runtime-calc-deep-check">
 <img src="/images/diagrams/en/tools-tool-battery-runtime-calc-check-en.svg" width="1280" height="720" alt="Battery runtime math: how many hours four 50Wh packs really three-step field check diagram">
</figure>

## What to check first
<p><strong>Runtime equals usable energy divided by total load: four 50Wh packs at 80% usable give 160Wh, 160 / 28W is about 5.7 hours, and cold weather applies a 0.8 factor.</strong></p>

## Scope and limits

<ul><li>“Battery runtime math: how many hours four 50Wh packs really power” stops short of legal advice and hardware repair, and assumes baseline inputs you can use to retest the result</li></ul>

## How to do it

<ol><li>List loads: add nominal watts for camera, monitor, wireless receiver and recorder; if a rating is unclear, multiply measured voltage by current.</li><li>Calculate usable energy: multiply each pack's rated Wh by 0.8 usable, then by the number of packs, leaving a reserve above cutoff.</li><li>Divide for runtime: total usable Wh divided by total watts gives hours; for pack swaps, compute per pack and round up.</li><li>Apply field correction: multiply by 0.8 for cold or heavy codecs, keep a 20% reserve and write the final hours on the call sheet.</li></ol>

## Worked example

Set-up: four 50Wh packs, 80% usable, camera 15W plus monitor 8W plus wireless receiver 5W. Recalc: total load 15 + 8 + 5 = 28W; usable energy 4 x 50 x 0.8 = 160Wh; runtime 160 / 28 is about 5.71 hours; a 0.8 cold factor gives 4.57 hours and a 20% reserve leaves about 3.66 hours. Retest: one pack running 30 minutes should drop about 8.3% against prediction.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | List loads: add nominal watts for camera, monitor, wireless receiver and recorder; if a rating is unclear, multiply measured voltage by current. | Pass / fail, with date |
| Check 2 | Calculate usable energy: multiply each pack's rated Wh by 0.8 usable, then by the number of packs, leaving a reserve above cutoff. | Pass / fail, with date |
| Check 3 | Divide for runtime: total usable Wh divided by total watts gives hours; for pack swaps, compute per pack and round up. | Pass / fail, with date |
| Check 4 | Apply field correction: multiply by 0.8 for cold or heavy codecs, keep a 20% reserve and write the final hours on the call sheet. | Pass / fail, with date |

## Same-site next reads

<a href="../tool-light-power-calc/">Light power and circuits: whether one 10A outlet carries three 300W lamps</a> · <a href="../tool-nd-stops-calc/">ND stops: how many stops take 1/1000 to 1/50</a>

<figure class="article-photo" data-media-id="photo-tools-skymaster-dt-500-control-panel-pcb-91720" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-skymaster-dt-500-control-panel-pcb-91720-400.webp 640w, /assets/media/derived/photo-tools-skymaster-dt-500-control-panel-pcb-91720-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-skymaster-dt-500-control-panel-pcb-91720-800.webp" alt="Licensed stock context photo related to Battery runtime math: how many hours four 50Wh packs really power (not a test of this page)" width="1280" height="758" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Battery runtime math: how many hours four 50Wh packs really power. <span class="media-credit">Photo: Raimond Spekking · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, tool specs, prices, regional availability and software versions change over time, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
