---
id: tools.tutorial.nd-calculate.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.tutorial.nd-calculate
translation_status: reviewed
title: 'ND Calculation: Wide Open in Daylight'
summary: Set shutter and aperture, then calculate stops; guessing the filter leaves
  you dark nine times out of ten.
slug: nd-calculate
aliases:
- nd-calculate
canonical_site: tools
canonical_path: /en/article/nd-calculate/
status: published
diagram: /images/diagrams/en/nd-calculate.svg
diagram_alt: 'Structure diagram for ND Calculation: Wide Open in Daylight.'
diagram_caption: Watch "Set 1/50 and f/2.8." and "Meter ambient EV with a meter or
  the"; judge whether the spec maps to one concrete shooting problem.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.calculator.nd-calculator, tools.capability.nd-gel, shoot.camera.axis-line]
verified: 2026-11-23
source_kind: sourced
sources:
- S23
- S29
- S31
---
<!-- DEEP_DIVE_START -->
<p>ND calculation fixes shutter and aperture first, then counts stops; guessing the filter is dark nine times out of ten.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="nd-calculate-core">
  <img src="/images/diagrams/en/nd-calculate.svg" alt="Structure diagram for ND Calculation: Wide Open in Daylight.">
  <figcaption>Watch "Set 1/50 and f/2.8." and "Meter ambient EV with a meter or the"; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-nd-calculate-deep-check">
  <img src="/images/diagrams/en/tools-nd-calculate-check-en.svg" width="1280" height="720" alt="ND Calculation: Wide Open in Daylight three-step field check diagram">
  <figcaption>Compare these three checks before starting: Set 1/50 and f/2; Meter ambient EV with a meter or the camera. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:For "ND Calculation: Wide Open in Daylight", check three directions first

Conclusion:Set shutter and aperture, then calculate stops; guessing the filter leaves you dark nine times out of ten.

<p><strong>Three causes</strong></p>
<p>For "ND Calculation: Wide Open in Daylight", check three directions first. Change one variable, record a 30-second comparison, and see which link the change follows.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Cause</th><th>Signal on set</th><th>Five-minute test</th></tr></thead><tbody><tr><td>ND labelling is inaccurate</td><td>The real stop differs by half a stop and exposure misses</td><td>Measure against a shutter baseline</td></tr><tr><td>Stacked filters</td><td>Two NDs stack into vignetting and colour shift</td><td>Use one filter; if stacking, test the edges</td></tr><tr><td>Wide-angle vignetting</td><td>A thick filter blocks light at the corners</td><td>Use a thin frame or larger diameter</td></tr></tbody></table></div>

<p><strong>On-set diagnosis</strong></p>
<ol><li>Set the baseline shutter and aperture without ND.</li><li>Add ND, keep aperture, lower shutter to target, and check whether highlights return to the pass line.</li><li>Shoot a white wall at the wide end and inspect corners for darkening or colour shift.</li></ol>

<p><strong>Fix</strong></p>
<p>ND calculation is not a formula recital; set baseline exposure, then measure the actual filter offset. The marked stop is only a starting point.</p><ol><li>Baseline: 1/50 at 25p; set aperture by depth of field.</li><li>Test each ND once and log its real light loss.</li><li>Prefer a single ND; if stacking, use thin frames and stop down one stop.</li><li>Check corners at the wide end and move to a larger diameter if needed.</li></ol>

<p><strong>Boundary</strong></p>
<p>This page only covers "ND Calculation: Wide Open in Daylight"; it does not replace ND Calculator: Change Filters Without Guessing, Lighting Gel: CTO, CTB, ND, Cross the Line and the Room Disappears. When the problem belongs to one of those pages, use that page instead of adding more parameters here.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Set 1/50 and f/2.8, meter the scene EV, then calculate the stops to cut and choose the ND | This page only covers "ND Calculation: Wide Open in Daylight"; it does not replace ND Calculator: Change Filters Without Guessing, Lighting Gel: CTO, CTB, ND, Cross the Line and the Room Disappears. When the problem belongs to one of those pages, use that page instead of adding more parameters here. |
| Field conditions | Field practice: Set 1/50 and f/2.8 | Do not swap ND by look; wrong stops put the face two stops under |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Do this

<p>Set 1/50 and f/2.8, meter the scene EV, then calculate the stops to cut and choose the ND.</p>

<ol><li>Set 1/50 and f/2.8.</li><li>Meter ambient EV with a meter or the camera.</li><li>Calculate the stops needed and fit the matching ND.</li></ol>

## Worked example

Reproduce once with this page's object: Set 1/50 and f/2.8.


Recompute: lock 1/50 at f/2.8, measure each ND with 5 minutes of testing, record 30 seconds per filter, and spend 10 minutes logging the needed and measured stops.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| This page only covers "ND Calculation: Wide Open in Daylight", these three moves make it worse | Set 1/50 and f/2.8. | Meter ambient EV with a meter or the camera. | Shutter 1/50 and aperture f/2.8 are locked first. |
| Do not swap ND by look; wrong stops put the face two stops under | Calculate the stops needed and fit the matching ND. | Check 1 is only staged ("Shutter 1/50 and aperture f/2.8 are locked first | Ambient EV is metered, not estimated. |
| Set shutter and aperture | For "ND Calculation: Wide Open in Daylight", check three directions first | With "ND Calculation: Wide Open in Daylight", these three moves make it worse | Calculated stops match the ND used and exposure lands on target |

## Failure and fix

<p>Do not swap ND by look; wrong stops put the face two stops under.</p>

<p>With "ND Calculation: Wide Open in Daylight", these three moves make it worse. Pick one replacement action and do not change three variables at once.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Failure</th><th>Why it gets worse</th><th>Replace with</th></tr></thead><tbody><tr><td>Trust the marking</td><td>The filter is half a stop off and highlights still clip</td><td>Calibrate by shooting</td></tr><tr><td>Stack two filters for three stops</td><td>Vignetting and colour shift arrive together</td><td>Use a single variable ND or a larger diameter</td></tr><tr><td>Ignore shutter</td><td>Pushing shutter to 1/1000 makes motion hard</td><td>ND first, shutter second</td></tr></tbody></table></div>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("Shutter 1/50 and aperture f/2.8 are locked first"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("Ambient EV is metered, not estimated"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not swap ND by look; wrong stops put the face two stops under.</li></ul>

## Reusable output

<a href="../../assets/templates/nd-calculate-record.en.md" download>Download the ND Calculation: Wide Open in Daylight work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "This page only covers "ND Calculation: Wide Open in Daylight", these three moves make it worse", with "Set 1/50 and f/2.8." as the first action and "Shutter 1/50 and aperture f/2.8 are locked first." as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Set 1/50 and f/2.8.". If any of the three items does not match, return to step one and write down why.

## Check

<p>Acceptance is not "it feels better"; all four must be identifiable, playable and logged.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Check</th><th>Pass line</th><th>Log</th></tr></thead><tbody><tr><td>Baseline</td><td>Shutter/aperture/ISO recorded without ND</td><td>Exposure sheet</td></tr><tr><td>Actual stop</td><td>Each ND has a measured loss</td><td>Shot comparison</td></tr><tr><td>Vignetting</td><td>Corners do not darken noticeably at wide angle</td><td>White-wall test</td></tr><tr><td>Motion</td><td>Shutter stays near 1/50</td><td>Check motion blur</td></tr></tbody></table></div>

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Shutter 1/50 and aperture f/2.8 are locked first.</li><li><strong>2.</strong> Ambient EV is metered, not estimated.</li><li><strong>3.</strong> Calculated stops match the ND used and exposure lands on target.</li></ul>

<ul><li>Shutter 1/50 and aperture f/2.8 are locked first.</li><li>Ambient EV is metered, not estimated.</li><li>Calculated stops match the ND used and exposure lands on target.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Run a 60-second test with the gear you already own, measuring only "Set 1/50 and f/2.8.". Record two numbers: what you need and what the gear actually gives.</p>



<figure class="article-photo" data-media-id="photo-tools-post-production-equipments-1-due-process-production" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-post-production-equipments-1-due-process-production-400.webp 640w, /assets/media/derived/photo-tools-post-production-equipments-1-due-process-production-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-post-production-equipments-1-due-process-production-800.webp" alt="Licensed stock context photo related to ND Calculation: Wide Open in Daylight (not a test of this page)" width="1280" height="851" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: ND Calculation: Wide Open in Daylight. <span class="media-credit">Photo: Michelle Fequiere-Weston · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-nintendo-switch-console-docked-wjoyconrb" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-nintendo-switch-console-docked-wjoyconrb-400.webp 640w, /assets/media/derived/photo-tools-nintendo-switch-console-docked-wjoyconrb-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-nintendo-switch-console-docked-wjoyconrb-800.webp" alt="Licensed stock context photo related to ND Calculation: Wide Open in Daylight (not a test of this page)" width="1280" height="731" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: ND Calculation: Wide Open in Daylight. <span class="media-credit">Photo: Evan-Amos · Public Domain · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [You Have No Lights](https://tvcn.org/en/article/method-no-light/) upstream, [ND Filter: Wide Open in Daylight](https://shoot.tvcn.org/en/article/nd-filter/) downstream and [Exposure Check: Waveform, Zebra, False Color](https://tools.tvcn.org/en/article/exposure-check/) sideways.

## References and further reading

- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "On set" section against SMPTE standards portal, not specific camera specs; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Do this" section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
<!-- SOURCES_END -->

