---
id: tools.calculator.nd-calculator.en
site: tools
type: calculator
lang: en
route_role: core
translation_key: tools.calculator.nd-calculator
translation_status: reviewed
title: 'ND Calculator: Change Filters Without Guessing'
summary: The ND calculator puts shutter, aperture, ISO, and target exposure in one
  formula; calculate before swapping.
slug: nd-calculator
aliases:
- nd-calculator
canonical_site: tools
canonical_path: /en/article/nd-calculator/
status: published
diagram: /images/diagrams/en/nd-calculator.svg
diagram_alt: 'Structure diagram for ND Calculator: Change Filters Without Guessing.'
diagram_caption: Watch "Enter 1/50, f/2.8, ISO 100." and "Meter ambient EV."; judge
  whether the spec maps to one concrete shooting problem.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
sources: [S127, S128, S124]
related: [tools.capability.nd-gel, tools.tutorial.night-practical, shoot.camera.nd-filter]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<p>Fix aperture and ISO, then slow the shutter to the target; the needed reduction is ND stops = log2(current shutter ÷ target shutter) . From 1/50 to 1/200 is four times less light, so two stops.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="nd-calculator-core">
  <img src="/images/diagrams/en/nd-calculator.svg" alt="Structure diagram for ND Calculator: Change Filters Without Guessing.">
  <figcaption>Watch "Enter 1/50, f/2.8, ISO 100." and "Meter ambient EV."; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-nd-calculator-deep-check">
  <img src="/images/diagrams/en/tools-nd-calculator-check-en.svg" width="1280" height="720" alt="ND Calculator: Change Filters Without Guessing three-step field check diagram">
  <figcaption>Compare these three checks before starting: Enter 1/50; Meter ambient EV. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Fix aperture and ISO, then slow the shutter to the target

Conclusion:The ND calculator puts shutter, aperture, ISO, and target exposure in one formula; calculate before swapping.

<p><strong>Formula and stops</strong></p>
<p>Fix aperture and ISO, then slow the shutter to the target; the needed reduction is <strong>ND stops = log2(current shutter ÷ target shutter)</strong>. From 1/50 to 1/200 is four times less light, so two stops.</p><ul><li>1 stop = 1/2 light, 2 stops = 1/4, 3 stops = 1/8, 10 stops = 1/1024.</li><li>Common markings: ND0.3≈1 stop, ND0.6≈2, ND0.9≈3, ND1.8≈6, ND3.0≈10.</li><li>Stacked filters add stops, not factors; two 3-stop filters equal 6 stops.</li></ul>

<p><strong>ND calculator</strong></p>
<p class="calc-lede">Enter current and target shutter denominators to get stops and the nearest standard ND.</p>
<div class="calc-grid"><label class="calc-field"><span>Current shutter denominator (1/s)</span><input type="number" inputmode="decimal" data-calc="current" data-default="50" value="50" step="1" min="1"></label><label class="calc-field"><span>Target shutter denominator (1/s)</span><input type="number" inputmode="decimal" data-calc="target" data-default="25" value="25" step="1" min="1"></label></div>
<div class="calc-output" aria-live="polite"><strong data-out="result">ND —</strong><span data-out="detail">Between two densities, pick less ND and trim with aperture.</span></div>
<div class="calc-actions"><button type="button" data-reset>Reset defaults</button></div>
<p class="calc-formula">Formula: stops = log₂(current ÷ target); ND factor = 2^stops.</p>
<noscript><p class="calc-noscript">With JavaScript off, use the formula; 50 → 25 is about one stop, ND2.</p></noscript>
<script src="/assets/calculators.js" defer></script><p><strong>Boundary</strong></p><p>It does not replace an on-set reading. The number is a starting point; the monitor, scope or actual recording decides.</p>

<p><strong>Alternative</strong></p>
<p>If "Enter 1/50, f/2.8, ISO 100." is not the main problem, start with the basic move behind "Meter ambient EV.". Upgrade only after both hold.</p>

<p><strong>60-second test</strong></p>
<p>Run a 60-second test with the gear you own, focused on "Enter 1/50, f/2.8, ISO 100.", and record one number. If the number does not change, do not add budget.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Enter 1/50, f/2.8, ISO 100 and meter the scene EV | The formula only covers exposure, not color cast, vignetting or long-exposure heat noise. Shoot a test clip after changing the filter; do not trust the calculator alone |
| Field conditions | Field practice: 1 stop = 1/2 light, 2 stops = 1/4, 3 stops = 1/8, 10 stops = 1/1024 | Do not use defaults as the answer; they are not your project or light |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>The formula only covers exposure, not color cast, vignetting or long-exposure heat noise. Shoot a test clip after changing the filter; do not trust the calculator alone.</p>

## Do this

<p>Enter 1/50, f/2.8, ISO 100 and meter the scene EV. Calculate the ND stops before changing filters.</p>

<p>An ND calculator puts shutter, aperture, ISO, and target exposure into one formula; calculate before changing the filter.</p><ol><li>Enter 1/50, f/2.8, ISO 100.</li><li>Meter ambient EV.</li><li>Calculate ND stops, then fit the filter.</li></ol>

## Worked example

<p>On a sunny day you want f/2.8, 1/50, ISO 100 for shallow depth, but the meter says 1/1600 to avoid clipping: 1/1600 ÷ 1/50 = 32, log2(32)=5, so you need 5 stops. Fit ND1.5 (5 stops), return to 1/50, and exposure is back.</p>

Shutter, aperture, and ISO match the on-set settings.

Recompute: start at 1/50, f/2.8 and ISO 100, fit 2 stops of ND, record 30 seconds for each 1-stop change, and log up to 10 stops before opening the shoot.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| After fitting ND the frame has a colour cast, vignette or long-exposure noise | Treat the number as a starting point; shoot a test clip for cast and vignette | Drop one stop of ND or trim with aperture | Playback shows acceptable exposure, colour and corners, not just a correct number |
| You copied the calculator default of 50→25 | Enter your own shutter, aperture, ISO and a metered EV | For f/2.8 at 1/50 shallow depth, calculate from that set | Inputs match on-set settings and EV is measured |
| You must slow from 1/1600 to 1/50 for shallow depth | Fix aperture and ISO; compute log2(1600÷50)=5 stops | Stack two 3-stop filters (stops add to 6) | With the ND fitted, shutter returns to 1/50 and exposure lands on target |

## Failure and fix

<p>Do not use defaults as the answer; they are not your project or light.</p>

| Symptom | Real cause | Fix |
|---|---|---|
| You swapped the filter by the default and exposure does not match the set | Your own shutter, aperture, ISO and metered EV were not entered | Recalculate from on-set settings and meter the ambient EV once |
| The exposure number is right but the frame has a cast and vignette | The formula covers exposure only, not cast, vignette or long-exposure heat noise | Shoot a test clip after changing the filter and check colour and corners; drop a stop if needed |
| Two 3-stop filters were calculated as six times the light | Factor and stops were confused; stacked filters add stops | Recalculate as two 3-stop filters = 6 stops, not factors added |

## Reusable output

<a href="../../assets/templates/nd-calculator-record.en.md" download>Download the ND Calculator: Change Filters Without Guessing work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "After fitting ND the frame has a colour cast, vignette or long-exposure noise", with "Treat the number as a starting point; shoot a test clip for cast and vignette" as the first action and "Playback shows acceptable exposure, colour and corners, not just a correct number" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Enter 1/50, f/2.8, ISO 100.". If any of the three items does not match, return to step one and write down why.

## Check

<ul><li>Shutter, aperture, and ISO match the on-set settings.</li><li>Ambient EV is measured, not guessed.</li><li>Calculated ND stops match the filter and exposure lands on target.</li><li>Apply the ND Calculator: Change Filters Without Guessing check to one new case and write down the evidence.</li><li>Log the inputs, observations, and result for the ND Calculator: Change Filters Without Guessing exercise so another person can repeat it.</li></ul>


> Intent split: this page covers the practical details of "ND Calculator: Change Filters Without Guessing"; start with <a href="https://tools.tvcn.org/article/nd-calculate/">ND Calculation: Wide Open in Daylight</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page ND Calculator: Change Filters Without Guessing checked the conclusion and limits sections, 0 boundary bullets, 15 table rows, 0 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.



<figure class="article-photo" data-media-id="photo-tools-audio-mixers-musicvox" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-audio-mixers-musicvox-400.webp 640w, /assets/media/derived/photo-tools-audio-mixers-musicvox-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-audio-mixers-musicvox-800.webp" alt="Licensed stock context photo related to ND Calculator: Change Filters Without Guessing (not a test of this page)" width="1280" height="773" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: ND Calculator: Change Filters Without Guessing. <span class="media-credit">Photo: AKX_ from Finland · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S127] [Tiffen: Tiffen](https://www.tiffen.com/). Official entry registered on 2026-12-16. Checks Checks photographic filter types and factors; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S128] [LEE Filters: LEE Filters](https://www.leefilters.com/). Official entry registered on 2026-12-16. Checks Checks photographic and lighting filter data; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261206133608/https://www.leefilters.com/)
- [S124] [Aputure: Aputure Manuals](https://aputure.com/en-US/pages/downloads). Official entry registered on 2026-12-16. Checks Checks LED power, dimming and modifiers; it does not replace a field test, and current specs or terms on the official site prevail. · No public snapshot (checked 2026-12-16)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->

