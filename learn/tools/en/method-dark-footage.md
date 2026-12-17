---
id: main.method.method-dark-footage.en
site: main
type: template
lang: en
route_role: core
translation_key: main.method.method-dark-footage
translation_status: reviewed
title: The Shadows Are Dirty
summary: Lower ISO, add ambient light, and do not lift shadows hard; lifted black
  is noise.
slug: method-dark-footage
aliases:
- method-dark-footage
canonical_site: main
canonical_path: /en/article/method-dark-footage/
status: published
diagram: /images/diagrams/en/method-dark-footage.svg
diagram_alt: Structure diagram for The Shadows Are Dirty.
diagram_caption: Watch "Set ISO to its native base; accept a" and "Add a quarter stop
  to the shadow with"; judge whether the symptom can be restated as one observable
  sentence.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Editorial
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
sources: [S100, S104]
related: [main.method.method-deadline, main.method.method-ending-weak, context.history.16mm]
verified: 2026-11-23
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<p>Noisy shadows: lower ISO, add a little ambient light, and do not force the shadows up. Lifted blacks are noise.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="method-dark-footage-core">
  <img src="/images/diagrams/en/method-dark-footage.svg" alt="Structure diagram for The Shadows Are Dirty.">
  <figcaption>Watch "Set ISO to its native base; accept a" and "Add a quarter stop to the shadow with"; judge whether the symptom can be restated as one observable sentence.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="main-method-dark-footage-deep-check">
  <img src="/images/diagrams/en/main-method-dark-footage-check-en.svg" width="1280" height="720" alt="The Shadows Are Dirty three-step field check diagram">
  <figcaption>Compare these three checks before starting: Set ISO to its native base; Add a quarter stop to the shadow with a small…. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:For "The Shadows Are Dirty", check three directions first.

Conclusion:Lower ISO, add ambient light, and do not lift shadows hard; lifted black is noise.

<p><strong>Three causes</strong></p>
<p>For "The Shadows Are Dirty", check three directions first. Change one variable, record a 30-second comparison, and see which link the change follows.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Cause</th><th>Signal on set</th><th>Five-minute test</th></tr></thead><tbody><tr><td>Underexposure + high ISO</td><td>Lifting shadows reveals noise and grey colour</td><td>Drop ISO one stop and add face light</td></tr><tr><td>Log not transformed</td><td>The image is flat and black is not black</td><td>Apply the correct colour transform first</td></tr><tr><td>Heavy compression</td><td>Shadow blocking and smearing appear</td><td>Use a higher bitrate or a ProRes intermediate</td></tr></tbody></table></div>

<p><strong>On-set diagnosis</strong></p>
<ol><li>Open the waveform: check black level and whether shadows hold more than 5% detail.</li><li>Judge after transforming Log, not on the flat image.</li><li>Compare high and low bitrate versions to see whether blocking is compression or noise.</li></ol>

<p><strong>Fix</strong></p>
<p>Dirty shadows usually mean too little light on set and too much lifting in post. Expose skin first, then decide how black the shadows should be.</p><ol><li>Add soft light to the face; let the background go dark before underexposing skin.</li><li>Drop to native ISO and use ND to control highlights.</li><li>Apply the correct LUT/transform before judging black level.</li><li>Denoise shadows only until blocking disappears; keep some grain.</li></ol>

<p><strong>Boundary</strong></p>
<p>This page only covers "The Shadows Are Dirty"; it does not replace There Is No Time, The Ending Has No Force, 16mm: Cinema Left the Theater. When the problem belongs to one of those pages, use that page instead of adding more parameters here.</p>

<p><strong>Alternative</strong></p>
<p>If "Set ISO to its native base; accept a slightly darker image" is not the main problem, start with "Add a quarter stop to the shadow with a small lamp or reflector; do not light the face straight on"; only upgrade after both hold.</p>

<p><strong>60-second test</strong></p>
<p>Run one 60-second test against check 1: ISO is at its native base and shadows show no chroma noise. If check 2 (The shadow got a little fill but blacks remain black) does not change, do not add gear or budget.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Drop to native ISO, add a small ambient light, and do not lift the shadows hard | This page only covers "The Shadows Are Dirty"; it does not replace There Is No Time, The Ending Has No Force, 16mm: Cinema Left the Theater. When the problem belongs to one of those pages, use that page instead of adding more parameters here |
| Field conditions | Field practice: Set ISO to its native base; accept a slightly darker image" is not the main problem, start with "Add a quarter stop to the shadow with a small lamp or reflector | Do not use "cinematic" as an excuse for underexposure; crushed shadows do not come back |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Do this

<p>Drop to native ISO, add a small ambient light, and do not lift the shadows hard. Let some black stay.</p>

<ol><li>Set ISO to its native base; accept a slightly darker image.</li><li>Add a quarter stop to the shadow with a small lamp or reflector; do not light the face straight on.</li><li>Lift shadows only slightly in post and keep blacks black; do not excavate the noise.</li></ol>

## Worked example

Reproduce once with this page's object: Set ISO to its native base; accept a slightly darker image" is not the main problem, start with "Add a quarter stop to the shadow with a small lamp or reflector

Recompute: drop ISO to native, shoot 30 seconds across 3 stops to compare noise; accept 1 stop darker rather than raising ISO into colour noise, and pick 1 usable take before the real shoot.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| This page only covers "The Shadows Are Dirty"; it does not replace There Is No Time, The Ending Has No Force, 16mm: Cinema Left the Theater | Set ISO to its native base; accept a slightly darker image" is not the main problem, start with "Add a quarter stop to the shadow with a small lamp or reflector | Add a quarter stop to the shadow with a small lamp or reflector | ISO is at its native base and shadows show no chroma noise |
| Do not use "cinematic" as an excuse for underexposure; crushed shadows do not come back | Lift shadows only slightly in post and keep blacks black; do not excavate the noise. | With "The Shadows Are Dirty", these three moves make it worse | The shadow got a little fill but blacks remain black. |
| Lower ISO | For "The Shadows Are Dirty", check three directions first. | With "The Shadows Are Dirty", these three moves make it worse | Post lifts shadows only slightly and does not excavate noise. |

## Failure and fix

<p>Do not use "cinematic" as an excuse for underexposure; crushed shadows do not come back.</p>

<p>With "The Shadows Are Dirty", these three moves make it worse. Pick one replacement action and do not change three variables at once.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Failure</th><th>Why it gets worse</th><th>Replace with</th></tr></thead><tbody><tr><td>Lift the whole image</td><td>Noise and blocking grow together</td><td>Raise midtones and hold black</td></tr><tr><td>Maximum denoise</td><td>Skin turns plastic and hair smears</td><td>Local denoise; keep texture</td></tr><tr><td>Use high ISO</td><td>Shadows get dirtier and highlights clip sooner</td><td>Add light instead of gain</td></tr></tbody></table></div>

## Reusable output

<a href="../../assets/templates/method-dark-footage-record.en.md" download>Download the The Shadows Are Dirty work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "This page only covers "The Shadows Are Dirty"; it does not replace There Is No Time, The Ending Has No Force, 16mm: Cinema Left the Theater", with "Set ISO to its native base; accept a slightly darker image" is not the main problem, start with "Add a quarter stop to the shadow with a small lamp or reflector" as the first action and "ISO is at its native base and shadows show no chroma noise" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Set ISO to its native base; accept a slightly darker image.". If any of the three items does not match, return to step one and write down why.

## Check

<p>Acceptance is not "it feels better"; all four must be identifiable, playable and logged.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Check</th><th>Pass line</th><th>Log</th></tr></thead><tbody><tr><td>Skin exposure</td><td>The face is readable, not underexposed</td><td>Waveform 60–70%</td></tr><tr><td>Black level</td><td>Black sits at 0–5%, not grey</td><td>Waveform/scope</td></tr><tr><td>Noise</td><td>No obvious blocking in shadows</td><td>100% playback</td></tr><tr><td>Colour</td><td>Skin is not green or magenta after transform</td><td>Colour chart or skin reference</td></tr></tbody></table></div>

<ul><li>ISO is at its native base and shadows show no chroma noise.</li><li>The shadow got a little fill but blacks remain black.</li><li>Post lifts shadows only slightly and does not excavate noise.</li><li>Apply the The Shadows Are Dirty check to one new case and write down the evidence.</li><li>Log the inputs, observations, and result for the The Shadows Are Dirty exercise so another person can repeat it.</li></ul>

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page The Shadows Are Dirty checked the conclusion and limits sections, 0 boundary bullets, 10 table rows, 0 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.

<figure class="article-photo" data-media-id="photo-main-camera-operator-at-construction-site" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-camera-operator-at-construction-site-400.webp 640w, /assets/media/derived/photo-main-camera-operator-at-construction-site-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-camera-operator-at-construction-site-800.webp" alt="Licensed stock context photo related to The Shadows Are Dirty (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: The Shadows Are Dirty. <span class="media-credit">Photo: Panelxf · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S100] [American Film Institute: AFI](https://www.afi.com/). Official entry registered on 2026-12-16. Checks Checks film education programs and archive entry; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261212202513/https://www.afi.com/)
- [S104] [Academy of Motion Picture Arts and Sciences: Oscars](https://www.oscars.org/). Official entry registered on 2026-12-16. Checks Checks Academy rules and film archive entry; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261215061419/https://www.oscars.org/)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->

