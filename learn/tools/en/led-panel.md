---
id: tools.capability.led-panel.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.led-panel
translation_status: reviewed
title: 'LED Panel: CRI and Brightness'
summary: Check CRI and real output, not wattage on the box; green skin means the color
  is wrong.
slug: led-panel
aliases:
- led-panel
canonical_site: tools
canonical_path: /en/article/led-panel/
status: published
diagram: /images/diagrams/en/led-panel.svg
diagram_alt: 'Structure diagram for LED Panel: CRI and Brightness.'
diagram_caption: Watch "Set the light to 5600K at 100 percent" and "Check whether
  the hand turns green."; judge whether the spec maps to one concrete shooting problem.
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources: [S124, S134, S127]
related: [tools.capability.light-stand, tools.tutorial.lighting-one-light, shoot.virtual-production.led-virtual-production]
source_kind: sourced
---
<p>For strong direction, long throws or large areas, a panel loses to a COB with a softbox. It is best for close, low-power and fast setups. This page treats colour rendering and brightness as two separate jobs: green skin is a colour problem that more wattage cannot fix; insufficient one-metre illuminance is a brightness problem that a higher-CRI light cannot fill. Test them separately and you know whether the light can key this shot or only fill it.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="led-panel-core">
  <img src="/images/diagrams/en/led-panel.svg" alt="Structure diagram for LED Panel: CRI and Brightness.">
  <figcaption>Watch "Set the light to 5600K at 100 percent" and "Check whether the hand turns green."; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="camera-choice-core">
  <img src="/images/diagrams/en/camera-choice.svg" width="1280" height="720" alt="Comparison diagram of LED Panel: CRI and Brightness and How to Choose a Camera: Constraints Before Brands.">
  <figcaption>Compare <a href="https://tools.tvcn.org/en/article/camera-choice/">How to Choose a Camera: Constraints Before Brands</a>: check whether Delivery, duration, mobility, lenses, power, media and budget ar, then verify Check CRI and real output, not wattage on the box here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<!-- DEEP_DIVE_START -->

## Start with the answer

Task: with a sheet of white paper, the back of a hand and a one-metre illuminance reading, check separately whether this panel's colour is right and whether it is bright enough to key, then decide its role in this shoot.

Conclusion: check colour first, real output second, never the wattage on the box. Set the light to 5600K at 100% and shoot white paper and a hand; green or magenta skin means bad colour — however bright it is, it can only fill. Once colour passes, measure one-metre illuminance to see if it can key. The light is usable here only when both checks pass on their own.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Close range, low power, fast setup | The shooting distance and subject area | For strong direction, long throws or large areas a panel loses to a COB with a softbox |
| Subjects include skin, red cloth or green plants | Whether colour-sensitive objects are in frame | Black-and-white subjects hide bad colour; skin reveals it |
| Dimming range and low-output shooting | Whether you shoot dim, or film empty scenes where flicker shows | Flicker and casts show most at low output; sweep from high to low |
| Source boundary | Experience note at the foot of the page | This page does not cover a specific model's price, firmware compatibility or unit-level QC |

## Do this

Two independent tests with separate verdicts. Do not let brightness hide a colour problem.

**Test one: colour rendering**

1. Set the light to 5600K at 100% and shoot white paper and the back of a hand at fixed white balance.
2. Look for green or magenta in skin; shoot red cloth and green plants to confirm colours are not dirty.
3. Sweep dimming from high to low and look for flicker, casts and steps at low output.

**Test two: brightness and control**

4. Measure one-metre illuminance to see whether it can key.
5. Check whether the built-in diffusion is even and whether a grid can be fitted; edge spill shows when the panel is close to a face.
6. Colour right but too dim: keep it as fill. Colour wrong: replace the light — do not try to rescue skin in the grade.

## Worked example

Conditions: a TVCN composite exercise, not a client case or lab test. 1 LED panel, 1 sheet of white paper, 1 hand, 1 piece of red cloth and 1 green plant; 3 samples at fixed white balance, dimming swept from 100% to 10% in 3 steps, and 1 illuminance reading at 1 metre.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Set the panel to 5600K and 100% and shoot the paper and the hand at fixed white balance | 2 samples share the same white balance and can be compared side by side |
| 2 | Add 1 frame of red cloth and 1 of the green plant; look for a green or magenta cast on the hand | 1 cast in 3 samples can be named explicitly |
| 3 | Sweep dimming from 100% to 10% in 3 steps and shoot 1 frame at each step | 0 flicker and 0 steps in 3 frames, or the failing step is logged |
| 4 | Take 1 illuminance reading at 1 metre and judge key-light suitability | 1 number can be checked against the key-light requirement |
| 5 | Look for 1 edge spill when the panel is close to a face, fit a grid and shoot 1 more frame | 2 frames show whether the bright edge disappears or the light must be replaced |
| 6 | Replace the light in 1 pass if colour fails; if only brightness is short, log it as fill in 1 line | Either of the 2 outcomes is recorded with a reason |

Failure contrast: if step 4 relies on the wattage printed on the box instead of 1 reading at 1 metre, the key may be 1 stop short. Select by the measured number; do not lift a green cast in post.

Final decision: use the panel as key only when colour passes, the 1-metre reading is sufficient and 3 dimming steps stay clean; replace it if colour fails and keep it as fill if only brightness is short.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 1, 1, 1, 1, 3 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Skin looks green or red cloth looks dirty | Replace with a better-rendering light; do not add wattage | Use it only as fill on non-skin subjects | Reshoot paper and hand at fixed white balance; the cast is gone |
| Colour passes but one-metre illuminance is short | Keep as fill and use a brighter light to key | Move the panel closer (watch for edge spill) | Re-measure illuminance at the key position to meet the shot |
| Flicker or steps appear at low output | Use a light with smoother dimming, or shoot bright and add ND | Avoid the low-output range | Sweep high to low with no flicker or cast |
| Strong direction, long throw or large area needed | Use a COB with a softbox | Combine panels (match their colour rendering) | Illuminance and control meet the target at the required distance |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Faces look green on camera | The light's colour rendering is wrong; cheap panels push green dirty | Replace with a better-rendering light; grading cannot recover skin |
| High wattage on the box but the shot is underexposed | Wattage is not one-metre illuminance; measure actual output | Choose on measured illuminance; change the light or move it closer |
| Flicker or steps at low brightness | The dimming circuit is unstable at low output | Use a smoother-dimming light, or shoot bright and add ND |
| A bright edge appears when lighting a face up close | Uneven diffusion or no grid | Fit a grid, adjust distance, or use a controlled light |

## Why colour and brightness are tested separately

Colour decides whether hues are right; brightness decides whether there is enough light. They are independent physical properties, yet the wattage on the box implies they are one thing. Green skin is a colour fault — more wattage only amplifies the green. Insufficient one-metre illuminance is a brightness fault — a higher-CRI light will not add the missing photons. Separating the tests makes every fix traceable: wrong colour means change the light, low output means change the brightness, instead of lumping both into a vague "this light is no good."

## When a panel is not the first choice

For strong direction, long throws or large-area lighting, a panel's output and control lose to a COB with a softbox: a panel has a large emitting surface but poor throw, and falls off quickly at distance. Panels excel at close, low-power, fast-setup interviews and talking heads. The only test that matters is this: at this shoot's distance and direction, can the panel deliver without losing colour? If not, use a COB rather than trading light quality for setup speed.

## Check

- [ ] White paper and hand sampled at 5600K/100% with fixed white balance
- [ ] Green or magenta skin cast can be named explicitly (or confirmed absent)
- [ ] Dimming swept high to low with no flicker, cast or steps
- [ ] One-metre illuminance measured and judged against key-light needs
- [ ] Diffusion evenness and grid fit confirmed

## Reusable output

<a href="../../assets/templates/led-panel-record.en.md" download>Download the LED Panel: CRI and Brightness work record (Markdown)</a>

The template carries a condition sheet, logs for the colour and brightness tests, failure attribution and a check column. Record only observable facts; do not substitute specs or style labels for a judgment.

## Limits

- This page draws on anonymised, composite gear trials and on-set playbacks, not a laboratory test, and does not correspond to any single model.
- It does not cover a specific model's price, warranty, firmware compatibility or unit-level QC; check official specs, rental-house tests and return terms.
- Colour rendering and brightness are two independent issues; this page tests them separately and does not carry a conclusion from one over to another.
- Subjects, distance and dimming habits shift the thresholds; accept against playback and delivery standards on the target project.

> Intent split: this page covers the practical details of "LED Panel: CRI and Brightness"; start with <a href="https://tools.tvcn.org/article/buy-light-kit/">Buying a Light Kit: Soft Before Bright</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page LED Panel: CRI and Brightness checked the conclusion and limits sections, 0 boundary bullets, 26 table rows, 5 checklist items, 2 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.



<figure class="article-photo" data-media-id="photo-tools-fluorescence-in-calcite" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-fluorescence-in-calcite-400.webp 640w, /assets/media/derived/photo-tools-fluorescence-in-calcite-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-fluorescence-in-calcite-800.webp" alt="Licensed stock context photo related to LED Panel: CRI and Brightness (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: LED Panel: CRI and Brightness. <span class="media-credit">Photo: Jan Pavelka · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S124] [Aputure: Aputure Manuals](https://aputure.com/en-US/pages/downloads). Official entry registered on 2026-12-16. Checks Checks LED power, dimming and modifiers; it does not replace a field test, and current specs or terms on the official site prevail. · No public snapshot (checked 2026-12-16)
- [S134] [Fujifilm: Fujifilm X Support](https://fujifilm-x.com/en-us/support/). Official entry registered on 2026-12-16. Checks Checks camera manuals and firmware downloads; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20260609234630/http://www.fujifilm-x.com/en-us/support/)
- [S127] [Tiffen: Tiffen](https://www.tiffen.com/). Official entry registered on 2026-12-16. Checks Checks photographic filter types and factors; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261020081318/https://tiffen.com/)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->
