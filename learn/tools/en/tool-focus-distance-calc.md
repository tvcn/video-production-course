---
id: tools.tool.tool-focus-distance-calc.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.tool.tool-focus-distance-calc
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "Focus distance and depth of field: how deep 85mm at f/2 is at three meters"
summary: "Estimate depth of field with a formula: an 85mm lens at f/2 focused at three meters on full-frame with a 0.03mm circle of confusion has about 0.15 meters total, roughly seven to eight centimeters each way, so portrait blocking must be tight."
slug: tool-focus-distance-calc
aliases: [tool-focus-distance-calc]
canonical_site: tools
canonical_path: /en/article/tool-focus-distance-calc/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/en/cr-tool-focus-distance-calc-en.svg
diagram_alt: "Four-step check diagram for Focus distance and depth of field: how deep 85mm at f/2 is at three meters"
diagram_caption: 'This figure maps Focus distance and depth of field: how deep 85mm at f/2 is at three meters in order — Confirm parameters: record focal length in millimeters, f-number, focus distance in meters and sensor circle of confusion, 0.03mm for full-frame 35mm; then Estimate depth: total depth is roughly 2 x N x c x d squared divided by f squared, with N the f-number, c the circle.'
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

<figure data-media-id="tool-focus-distance-calc-core">
 <img src="/images/diagrams/en/cr-tool-focus-distance-calc-en.svg" width="1280" height="720" alt="Four-step check diagram for Focus distance and depth of field: how deep 85mm at f/2 is at three meters">
 <figcaption>This figure maps Focus distance and depth of field: how deep 85mm at f/2 is at three meters in order — Confirm parameters: record focal length in millimeters, f-number, focus distance in meters and sensor circle of confusion, 0.03mm for full-frame 35mm; then Estimate depth: total depth is roughly 2 x N x c x d squared divided by f squared, with N the f-number, c the circle.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-focus-distance-calc-deep-check">
 <img src="/images/diagrams/en/tools-tool-focus-distance-calc-check-en.svg" width="1280" height="720" alt="Focus distance and depth of field: how deep 85mm at f/2 is a three-step field check diagram">
</figure>

## The tool answer
<p><strong>Depth of field grows as aperture closes and distance increases; 85mm at f/2 and three meters gives about 0.15 meters total, and stopping to f/4 roughly doubles it.</strong></p>

## Scope and limits

<ul><li>Use “Focus distance and depth of field: how deep 85mm at f/2 is at three meters” with baseline inputs you can retest; legal advice and hardware repair are out of scope here</li></ul>

## How to do it

<ol><li>Confirm parameters: record focal length in millimeters, f-number, focus distance in meters and sensor circle of confusion, 0.03mm for full-frame 35mm.</li><li>Estimate depth: total depth is roughly 2 x N x c x d squared divided by f squared, with N the f-number, c the circle, d distance and f focal length all in millimeters.</li><li>Mark near and far limits: place two tape marks on the floor around the subject and measure the acceptable range with a tape measure.</li><li>Check on set: have the subject step half a pace forward and back, shoot one take each and zoom in on eye sharpness; stop down or back off if outside the range.</li></ol>

## Worked example

Set-up: f = 85mm, N = 2, d = 3,000mm, c = 0.03mm. Recalc: 2 x 2 x 0.03 x 3,000 squared divided by 85 squared is 360,000 / 7,225, about 49.8mm or 0.05 meters; the exact near-far formula gives roughly 0.07 meters each side and about 0.14-0.15 meters total. Retest: put tape marks seven centimeters either side at three meters and confirm eyes stay sharp after a half step.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Confirm parameters: record focal length in millimeters, f-number, focus distance in meters and sensor circle of confusion, 0.03mm for full-frame 35mm. | Pass / fail, with date |
| Check 2 | Estimate depth: total depth is roughly 2 x N x c x d squared divided by f squared, with N the f-number, c the circle, d distance and f focal length all in millimeters. | Pass / fail, with date |
| Check 3 | Mark near and far limits: place two tape marks on the floor around the subject and measure the acceptable range with a tape measure. | Pass / fail, with date |
| Check 4 | Check on set: have the subject step half a pace forward and back, shoot one take each and zoom in on eye sharpness; stop down or back off if outside the range. | Pass / fail, with date |

## Same-site next reads

<a href="../tool-call-sheet-rain-plan/">Rain-day call sheets: placing a real two-hour weather move in the schedule</a> · <a href="../tool-lighting-distance-squares/">Lighting inverse square: what happens to brightness when a lamp moves twice as far</a>

<figure class="article-photo" data-media-id="photo-tools-rode-wireless-go-ii-set" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-rode-wireless-go-ii-set-400.webp 640w, /assets/media/derived/photo-tools-rode-wireless-go-ii-set-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-rode-wireless-go-ii-set-800.webp" alt="Licensed stock context photo related to Focus distance and depth of field: how deep 85mm at f/2 is at three meters (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Focus distance and depth of field: how deep 85mm at f/2 is at three meters. <span class="media-credit">Photo: -stk · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, tool specs, prices, regional availability and software versions change over time, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
