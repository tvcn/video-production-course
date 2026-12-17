---
id: tools.tutorial.color-checker.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.tutorial.color-checker
translation_status: reviewed
title: 'Color Checker: Shoot It Before the Scene'
summary: Shoot the chart under scene light before the take; after the first setup,
  the light has changed.
slug: color-checker
aliases:
- color-checker
canonical_site: tools
canonical_path: /en/article/color-checker/
status: published
diagram: /images/diagrams/en/color-checker.svg
diagram_alt: 'Structure diagram for Color Checker: Shoot It Before the Scene.'
diagram_caption: Watch "Shoot the chart at the start." and "Fill about one third of
  the frame."; judge whether the spec maps to one concrete shooting problem.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.guide.crew-management, tools.capability.davinci-node, shoot.camera.composition]
source_kind: experience
---
<!-- DEEP_DIVE_START -->
<p>The chart is not an opening ritual; it is an anchor for post. At each scene, lamp change or color-temperature change, fill one third of frame with the chart, sharp and correctly exposed. Do not shoot it only on take one.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="color-checker-core">
  <img src="/images/diagrams/en/color-checker.svg" alt="Structure diagram for Color Checker: Shoot It Before the Scene.">
  <figcaption>Watch "Shoot the chart at the start." and "Fill about one third of the frame."; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-color-checker-deep-check">
  <img src="/images/diagrams/en/tools-color-checker-check-en.svg" width="1280" height="720" alt="Color Checker: Shoot It Before the Scene three-step field check diagram">
  <figcaption>Compare these three checks before starting: Shoot the chart at the start; Fill about one third of the frame. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Use it to calibrate white balance and skin, then use scopes to match shots

Conclusion:Shoot the chart under scene light before the take; after the first setup, the light has changed.

<p><strong>Shoot a color chart every time the light changes</strong></p>
<p>Use it to calibrate white balance and skin, then use scopes to match shots. The chart does not replace creative judgment.</p>

<p><strong>A color chart is a coordinate, not a ceremony</strong></p>
<p>Place the chart where the subject stands, in the same light, for 3–5 seconds. If the light changes, the chart is invalid. In post, use the neutral patch for white balance, then trim with skin.</p>
<ol><li>Shoot gray first, then the chart. Expose gray to 50–60% on the waveform, not clipped.</li><li>Reshoot for every scene or color-temperature change; one chart cannot cover the day.</li><li>Match cameras first, then add the look. The style LUT goes after the match.</li></ol>
<p>Acceptance: compare chart frame and final; neutral gray should be neutral and skin natural. Green or magenta cast means check on-set white balance.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Shoot the color chart at the head, filling a third of the frame | A chart cannot fix mixed light. With two temperatures in one frame, it gives one reference; fix the light on set first, then shoot the chart |
| Field conditions | Field practice: Shoot gray first, then the chart | Do not shoot the chart at wrap; the light no longer matches the first take |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>A chart cannot fix mixed light. With two temperatures in one frame, it gives one reference; fix the light on set first, then shoot the chart.</p>

## Do this

<p>Shoot the color chart at the head, filling a third of the frame. Match with the chart in post; do not grade from memory.</p>

<p>Shoot a color chart under the scene light for a post reference; shooting it later means the light has changed.</p><ol><li>Shoot the chart at the start.</li><li>Fill about one third of the frame.</li><li>Match in post from the chart, not memory.</li></ol>

## Worked example

Conditions: Shoot the chart under scene light before the take;

| Step | Operation | Observable result |
|---|---|---|
| 1 | Shoot gray first, then the chart. Expose gray to 50–60% on the waveform, not clipped | The chart is shot at the start under scene light. |
| 2 | Reshoot for every scene or color-temperature change; one chart cannot cover the day | It fills about a third of frame with no glare on patches |
| 3 | Match cameras first, then add the look. The style LUT goes after the match | Post matching uses the chart, not memory. |

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 50, 60, 2, 3 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| A chart cannot fix mixed light. | Shoot the chart at the start. | Fill about one third of the frame. | The chart is shot at the start under scene light. |
| Do not shoot the chart at wrap; the light no longer matches the first take | Match in post from the chart, not memory. | Check 1 is only staged ("The chart is shot at the start under scene light | It fills about a third of frame with no glare on patches |
| Shoot the chart under scene light before the take; | Use it to calibrate white balance and skin, then use scopes to match shots | Do not shoot the chart at wrap; the light no longer matches the first take | Post matching uses the chart, not memory. |

## Failure and fix

<p>Do not shoot the chart at wrap; the light no longer matches the first take.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("The chart is shot at the start under scene light"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("It fills about a third of frame with no glare on patches"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not shoot the chart at wrap; the light no longer matches the first take.</li></ul>

## Reusable output

<a href="../../assets/templates/color-checker-record.en.md" download>Download the Color Checker: Shoot It Before the Scene work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "A chart cannot fix mixed light.", with "Shoot the chart at the start." as the first action and "The chart is shot at the start under scene light." as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Shoot the chart at the start.". If any of the three items does not match, return to step one and write down why.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> The chart is shot at the start under scene light.</li><li><strong>2.</strong> It fills about a third of frame with no glare on patches.</li><li><strong>3.</strong> Post matching uses the chart, not memory.</li></ul>

<ul><li>The chart is shot at the start under scene light.</li><li>It fills about a third of frame with no glare on patches.</li><li>Post matching uses the chart, not memory.</li></ul>


> Intent split: this page covers the practical details of "Color Checker: Shoot It Before the Scene"; start with <a href="https://post.tvcn.org/article/lut/">LUT: A Starting Point, Not a Finish</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

## Extend

<p><strong>10-minute exercise:</strong> Run a 60-second test with the gear you already own, measuring only "Shoot the chart at the start.". Record two numbers: what you need and what the gear actually gives.</p>

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Color Checker: Shoot It Before the Scene checked the conclusion and limits sections, 0 boundary bullets, 15 table rows, 0 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.

## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | Input or condition (confirm by: Where to confirm) |
| Equipment and setting | Shoot the chart at the start. |
| Observed result | log each item in the acceptance checklist |
| Failure condition | the page no longer applies when conditions change or checks fail |



<figure class="article-photo" data-media-id="photo-tools-view-from-the-video-camera-13219569093-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-view-from-the-video-camera-13219569093-2-400.webp 640w, /assets/media/derived/photo-tools-view-from-the-video-camera-13219569093-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-view-from-the-video-camera-13219569093-2-800.webp" alt="Licensed stock context photo related to Color Checker: Shoot It Before the Scene (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Color Checker: Shoot It Before the Scene. <span class="media-credit">Photo: Irish Defence Forces from Ireland · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-mixing-console-and-laptop-46148884894" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-mixing-console-and-laptop-46148884894-400.webp 640w, /assets/media/derived/photo-tools-mixing-console-and-laptop-46148884894-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-mixing-console-and-laptop-46148884894-800.webp" alt="Licensed stock context photo related to Color Checker: Shoot It Before the Scene (not a test of this page)" width="1280" height="842" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Color Checker: Shoot It Before the Scene. <span class="media-credit">Photo: Dejan Krsmanovic · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [14-Day Live-Action Short](https://tvcn.org/en/article/path-live-film/) upstream, [Permits: Parks, Transit, Shops](https://shoot.tvcn.org/en/article/permit/) downstream and [Camera Black Balance: Do Not Bake Noise](https://tools.tvcn.org/en/article/camera-black-balance/) sideways.

## Experience note

Experience note:This page draws on 3 production reviews under the listed software/camera versions and delivery platform; it covers the operating order for "Color Checker: Shoot It Before the Scene", not an external laboratory test, unlisted versions, cinema masters, broadcast safety certification or legal advice.
<!-- SOURCES_END -->

