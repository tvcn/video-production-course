---
id: tools.tool.tool-light-power-calc.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.tool.tool-light-power-calc
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "Light power and circuits: whether one 10A outlet carries three 300W lamps"
summary: "Check current before plugging lights in: three 300W LEDs draw 900W, about 4.1A at 220V, or 41% of a 10A outlet, yet inrush and extension-cord voltage drop still need a 20% margin."
slug: tool-light-power-calc
aliases: [tool-light-power-calc]
canonical_site: tools
canonical_path: /en/article/tool-light-power-calc/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/en/cr-tool-light-power-calc-en.svg
diagram_alt: "Four-step check diagram for Light power and circuits: whether one 10A outlet carries three 300W lamps"
diagram_caption: 'Follow the arrows for Light power and circuits: whether one 10A outlet carries three 300W lamps: begin with Read nameplates: record rated watts and volts for every lamp; add 10-15% for ballast or dimmer losses; move on to Total the load: sum lamps, hazer and monitors on the same outlet run, excluding unrelated high-power appliances.'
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

<figure data-media-id="tool-light-power-calc-core">
 <img src="/images/diagrams/en/cr-tool-light-power-calc-en.svg" width="1280" height="720" alt="Four-step check diagram for Light power and circuits: whether one 10A outlet carries three 300W lamps">
 <figcaption>Follow the arrows for Light power and circuits: whether one 10A outlet carries three 300W lamps: begin with Read nameplates: record rated watts and volts for every lamp; add 10-15% for ballast or dimmer losses; move on to Total the load: sum lamps, hazer and monitors on the same outlet run, excluding unrelated high-power appliances.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-light-power-calc-deep-check">
 <img src="/images/diagrams/en/tools-tool-light-power-calc-check-en.svg" width="1280" height="720" alt="Light power and circuits: whether one 10A outlet carries thr three-step field check diagram">
</figure>

## Before you fill it in
<p><strong>Total power 900W at 220V draws about 4.1A, 41% of a 10A circuit; even with a 20% margin it fits, but cord gauge and shared load must be checked separately.</strong></p>

## Scope and limits

<ul><li>Not covered by “Light power and circuits: whether one 10A outlet carries three 300W lamps”: legal advice, hardware repair, and projects that lack baseline inputs or a way to retest the result</li></ul>

## How to do it

<ol><li>Read nameplates: record rated watts and volts for every lamp; add 10-15% for ballast or dimmer losses.</li><li>Total the load: sum lamps, hazer and monitors on the same outlet run, excluding unrelated high-power appliances.</li><li>Convert to current with margin: I = P / V, multiply by 1.2 and compare with the outlet or breaker rating, staying at or below 80%.</li><li>Check cable and earth: extension cords must exceed the calculated current, stay uncoiled and clear of door gaps, and use residual-current protection on damp sets.</li></ol>

## Worked example

Set-up: three 300W lamps on 220V sharing one 10A outlet. Recalc: 3 x 300 = 900W; current 900 / 220 is about 4.09A; 4.09 / 10 is 40.9% of the outlet; with 20% margin 4.09 x 1.2 is about 4.91A, still under the 8A 80% guidance. Retest: clamp the live current and require within 10% of calculation.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Read nameplates: record rated watts and volts for every lamp; add 10-15% for ballast or dimmer losses. | Pass / fail, with date |
| Check 2 | Total the load: sum lamps, hazer and monitors on the same outlet run, excluding unrelated high-power appliances. | Pass / fail, with date |
| Check 3 | Convert to current with margin: I = P / V, multiply by 1.2 and compare with the outlet or breaker rating, staying at or below 80%. | Pass / fail, with date |
| Check 4 | Check cable and earth: extension cords must exceed the calculated current, stay uncoiled and clear of door gaps, and use residual-current protection on damp sets. | Pass / fail, with date |

## Same-site next reads

<a href="../tool-nd-stops-calc/">ND stops: how many stops take 1/1000 to 1/50</a> · <a href="../tool-storage-time-calc/">Card recording time: how long 128GB lasts at 200Mbps</a>

<figure class="article-photo" data-media-id="photo-tools-photo-camera-and-video-camera-unsplash" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-photo-camera-and-video-camera-unsplash-400.webp 640w, /assets/media/derived/photo-tools-photo-camera-and-video-camera-unsplash-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-photo-camera-and-video-camera-unsplash-800.webp" alt="Licensed stock context photo related to Light power and circuits: whether one 10A outlet carries three 300W lamps (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Light power and circuits: whether one 10A outlet carries three 300W lamps. <span class="media-credit">Photo: Florian Klauer florianklauer · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, tool specs, prices, regional availability and software versions change over time, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
