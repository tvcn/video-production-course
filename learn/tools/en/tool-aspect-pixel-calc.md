---
id: tools.calculator.tool-aspect-pixel-calc.en
site: tools
type: calculator
lang: en
route_role: core
translation_key: tools.calculator.tool-aspect-pixel-calc
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16"
summary: "Cropping 1,920 by 1,080 directly to 9:16 leaves only 607 by 1,080, losing about 68.4% of width; delivering 1,080 by 1,920 vertical requires vertical capture or a larger sensor crop, not upscaling."
slug: tool-aspect-pixel-calc
aliases: [tool-aspect-pixel-calc]
canonical_site: tools
canonical_path: /en/article/tool-aspect-pixel-calc/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/en/cr-tool-aspect-pixel-calc-en.svg
diagram_alt: "Four-step check diagram for Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16"
diagram_caption: 'One-page diagram: Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16 — Set target ratio: confirm 16:9, 1:1 or 9:16 and write the fraction; after that, Calculate crop size: keeping height, new width equals height times nine divided by sixteen; 1,080 x 9 / 16 = 607.5 pixels.'
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [tools.producing.call-sheet, tools.producing.budget-map, tools.camera.camera-choice]
content_type: practical-guide
formats: []
stages: ["generation", "finish"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<!-- DIAGRAM_START -->

## Diagram

<figure data-media-id="tool-aspect-pixel-calc-core">
 <img src="/images/diagrams/en/cr-tool-aspect-pixel-calc-en.svg" width="1280" height="720" alt="Four-step check diagram for Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16">
 <figcaption>One-page diagram: Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16 — Set target ratio: confirm 16:9, 1:1 or 9:16 and write the fraction; after that, Calculate crop size: keeping height, new width equals height times nine divided by sixteen; 1,080 x 9 / 16 = 607.5 pixels.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-aspect-pixel-calc-deep-check">
 <img src="/images/diagrams/en/tools-tool-aspect-pixel-calc-check-en.svg" width="1280" height="720" alt="Aspect pixel math: how many pixels remain cropping 1920x1080 three-step field check diagram">
</figure>

## The practical answer
<p><strong>For a 9:16 crop, width equals height times nine divided by sixteen; at 1,080 high it leaves 607.5 pixels, 31.6% of 1,920, losing 68.4% of width.</strong></p>

## Scope and limits

<ul><li>Use “Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16” with baseline inputs you can retest; legal advice and hardware repair are out of scope here</li></ul>

## How to do it

<ol><li>Set target ratio: confirm 16:9, 1:1 or 9:16 and write the fraction.</li><li>Calculate crop size: keeping height, new width equals height times nine divided by sixteen; 1,080 x 9 / 16 = 607.5 pixels.</li><li>Calculate loss: new width over original 607.5 / 1,920 is about 31.6%, so 100% - 31.6% = 68.4% of width is cut.</li><li>Decide capture: a 1,080-wide vertical needs upscaling 607.5 by about 1.78, which is soft, so shoot vertical or reframe from 4K.</li></ol>

## Worked example

Set-up: source 1,920 by 1,080, target 9:16 at 1,080 high. Recalc: crop width 1,080 x 9 / 16 = 607.5 pixels, about 607; 607.5 / 1,920 is 31.6%, losing 68.4%; a 1,080-wide vertical would need 1,080 / 607.5, about 1.78 times upscaling. Retest: exported vertical matches calculation, and above 1.5 times upscaling change capture.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Set target ratio: confirm 16:9, 1:1 or 9:16 and write the fraction. | Pass / fail, with date |
| Check 2 | Calculate crop size: keeping height, new width equals height times nine divided by sixteen; 1,080 x 9 / 16 = 607.5 pixels. | Pass / fail, with date |
| Check 3 | Calculate loss: new width over original 607.5 / 1,920 is about 31.6%, so 100% - 31.6% = 68.4% of width is cut. | Pass / fail, with date |
| Check 4 | Decide capture: a 1,080-wide vertical needs upscaling 607.5 by about 1.78, which is soft, so shoot vertical or reframe from 4K. | Pass / fail, with date |

## Same-site next reads

<a href="../tool-battery-runtime-calc/">Battery runtime math: how many hours four 50Wh packs really power</a> · <a href="../tool-light-power-calc/">Light power and circuits: whether one 10A outlet carries three 300W lamps</a>

<figure class="article-photo" data-media-id="photo-tools-2023-08-30-fujinon-gf-120mm-f4-lm-ois-wr-macro-l" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-2023-08-30-fujinon-gf-120mm-f4-lm-ois-wr-macro-l-400.webp 640w, /assets/media/derived/photo-tools-2023-08-30-fujinon-gf-120mm-f4-lm-ois-wr-macro-l-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-2023-08-30-fujinon-gf-120mm-f4-lm-ois-wr-macro-l-800.webp" alt="Licensed stock context photo related to Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16 (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16. <span class="media-credit">Photo: Franz van Duns · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, tool specs, prices, regional availability and software versions change over time, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
