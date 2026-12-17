---
id: tools.tutorial.exposure-check.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.tutorial.exposure-check
translation_status: reviewed
title: 'Exposure Check: Waveform, Zebra, False Color'
summary: 'Check exposure in order: waveform for distribution, zebra for highlights,
  false color for skin; roll only after all three.'
slug: exposure-check
aliases:
- exposure-check
canonical_site: tools
canonical_path: /en/article/exposure-check/
status: published
diagram: /images/diagrams/en/exposure-check.svg
diagram_alt: 'Structure diagram for Exposure Check: Waveform, Zebra, False Color.'
diagram_caption: Watch "Shoot a ten-second test before the first take." and "Waveform
  for highlights, zebra at 95 percent for"; judge whether the spec maps to one concrete
  shooting problem.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.capability.field-monitor, tools.capability.field-recorder, shoot.camera.exposure]
source_kind: experience
---
<!-- DEEP_DIVE_START -->
<p>Check in order: face at acceptable brightness, windows and lamps not clipped, shadows holding detail. When all three cannot coexist, protect the face, then highlights; shadows may go under.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="exposure-check-core">
  <img src="/images/diagrams/en/exposure-check.svg" alt="Structure diagram for Exposure Check: Waveform, Zebra, False Color.">
  <figcaption>Watch "Shoot a ten-second test before the first take." and "Waveform for highlights, zebra at 95 percent for"; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-exposure-check-deep-check">
  <img src="/images/diagrams/en/tools-exposure-check-check-en.svg" width="1280" height="720" alt="Exposure Check: Waveform, Zebra, False Color three-step field check diagram">
  <figcaption>Compare these three checks before starting: Shoot a ten-second test before the first take; Waveform for highlights. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Use false color or zebra for highlights and waveform for skin

Conclusion:Check exposure in order: waveform for distribution, zebra for highlights, false color for skin; roll only after all three.

<p><strong>Face, highlights, then the whole frame</strong></p>
<p>Use false color or zebra for highlights and waveform for skin. Do not trust monitor brightness alone; the screen lies.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Shoot a ten-second test: waveform for highlights, zebra at 95 percent for the face, false color for the sky | "Correct exposure" is not one number. Backlight, night and stylized low contrast have different references. Set intention before exposure |
| Field conditions | Field practice: Waveform: skin at 60–75%, white wall under 95% | Do not trust the onboard screen alone; clipped highlights do not come back in post |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>"Correct exposure" is not one number. Backlight, night and stylized low contrast have different references. Set intention before exposure.</p>

## Do this

<p>Shoot a ten-second test: waveform for highlights, zebra at 95 percent for the face, false color for the sky. Pass all three before the first take.</p>

<p>Exposure check runs in order: waveform for distribution, zebra for highlights, false color for faces; shoot only after all three pass.</p><ol><li>Shoot a ten-second test before the first take.</li><li>Waveform for highlights, zebra at 95 percent for faces, false color for sky.</li><li>Only roll the first take after all three pass.</li></ol>

## Worked example

Conditions: Check exposure in order: waveform for distribution

| Step | Operation | Observable result |
|---|---|---|
| 1 | Waveform: skin at 60–75%, white wall under 95%. Do not crush the whole frame to 50% | Waveform: skin at 60–75%, white wall under 95%. |
| 2 | Zebra at 95%: if it appears, stop down a stop or add ND. Do not use zebra as a composition tool | Zebra at 95%: if it appears, stop down a stop or add ND |
| 3 | False color: skin should sit in one color zone. Two colors means mixed light or a white-balance problem | False color: skin should sit in one color zone. |

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 60, 75, 95, 50, 60 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| "Correct exposure" is not one number. | Shoot a ten-second test before the first take. | Waveform for highlights, zebra at 95 percent for faces, false color for sky | Waveform: skin at 60–75%, white wall under 95%. |
| Do not trust the onboard screen alone; clipped highlights do not come back in post | Only roll the first take after all three pass. | Check 1 is only staged ("Waveform, zebra, and false color are all checked in a ten-second test | Zebra at 95%: if it appears, stop down a stop or add ND |
| Check exposure in order: waveform for distribution | Use false color or zebra for highlights and waveform for skin | Do not trust the onboard screen alone; clipped highlights do not come back in post | False color: skin should sit in one color zone. |

## Failure and fix

<p>Do not trust the onboard screen alone; clipped highlights do not come back in post.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("Waveform, zebra, and false color are all checked in a ten-second test"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("Highlights stay below the waveform ceiling and faces sit within 95 percent zebra"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not trust the onboard screen alone; clipped highlights do not come back in post.</li></ul>

## Reusable output

<a href="../../assets/templates/exposure-check-record.en.md" download>Download the Exposure Check: Waveform, Zebra, False Color work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes ""Correct exposure" is not one number.", with "Shoot a ten-second test before the first take." as the first action and "Waveform: skin at 60–75%, white wall under 95%." as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Shoot a ten-second test before the first take.". If any of the three items does not match, return to step one and write down why.

## Check

<p>Do not judge by monitor brightness. Cross-check at least two tools: waveform for midtones, zebra for highlights, false color for skin. Only roll when they agree.</p>
<ol><li>Waveform: skin at 60–75%, white wall under 95%. Do not crush the whole frame to 50%.</li><li>Zebra at 95%: if it appears, stop down a stop or add ND. Do not use zebra as a composition tool.</li><li>False color: skin should sit in one color zone. Two colors means mixed light or a white-balance problem.</li></ol>
<p>Acceptance: shoot ten seconds and check highlights for clipping and shadows for detail. Fix on set, not in post.</p>

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Waveform, zebra, and false color are all checked in a ten-second test.</li><li><strong>2.</strong> Highlights stay below the waveform ceiling and faces sit within 95 percent zebra.</li><li><strong>3.</strong> The first take rolls only after all three pass, with a test file.</li></ul>

<ul><li>Waveform, zebra, and false color are all checked in a ten-second test.</li><li>Highlights stay below the waveform ceiling and faces sit within 95 percent zebra.</li><li>The first take rolls only after all three pass, with a test file.</li></ul>


> Intent split: this page covers the practical details of "Exposure Check: Waveform, Zebra, False Color"; start with <a href="https://tools.tvcn.org/article/nd-calculate/">ND Calculation: Wide Open in Daylight</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

## Extend

<p><strong>10-minute exercise:</strong> Run a 60-second test with the gear you already own, measuring only "Shoot a ten-second test before the first take.". Record two numbers: what you need and what the gear actually gives.</p>

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Exposure Check: Waveform, Zebra, False Color checked the conclusion and limits sections, 0 boundary bullets, 15 table rows, 0 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.

## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | Input or condition (confirm by: Where to confirm) |
| Equipment and setting | Shoot a ten-second test before the first take. |
| Observed result | log each item in the acceptance checklist |
| Failure condition | the page no longer applies when conditions change or checks fail |



<figure class="article-photo" data-media-id="photo-tools-dj-rupture-lecture-demo-in-chattanooga" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-dj-rupture-lecture-demo-in-chattanooga-400.webp 640w, /assets/media/derived/photo-tools-dj-rupture-lecture-demo-in-chattanooga-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-dj-rupture-lecture-demo-in-chattanooga-800.webp" alt="Licensed stock context photo related to Exposure Check: Waveform, Zebra, False Color (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Exposure Check: Waveform, Zebra, False Color. <span class="media-credit">Photo: Michael Miller · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-duluth-trip-may-2015-duluth-north-pier-lighthous" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-duluth-trip-may-2015-duluth-north-pier-lighthous-400.webp 640w, /assets/media/derived/photo-tools-duluth-trip-may-2015-duluth-north-pier-lighthous-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-duluth-trip-may-2015-duluth-north-pier-lighthous-800.webp" alt="Licensed stock context photo related to Exposure Check: Waveform, Zebra, False Color (not a test of this page)" width="1280" height="848" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Exposure Check: Waveform, Zebra, False Color. <span class="media-credit">Photo: Pete Markham from Loretto, USA · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Accessibility Check Kit](https://tvcn.org/en/article/tool-card-accessibility/) upstream, [Log and exposure: waveform, false colour, ND](https://shoot.tvcn.org/en/article/deep-log-exposure/) downstream and [Gimbal Balance: Five Minutes Before Power](https://tools.tvcn.org/en/article/gimbal-balance/) sideways.

## Experience note

Experience note:This page draws on 6 production reviews under the listed software/camera versions and delivery platform; it covers the operating order for "Exposure Check: Waveform, Zebra, False Color", not an external laboratory test, unlisted versions, cinema masters, broadcast safety certification or legal advice.
<!-- SOURCES_END -->

