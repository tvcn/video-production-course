---
id: tools.calculator.dof-calculator.en
site: tools
type: calculator
lang: en
route_role: core
translation_key: tools.calculator.dof-calculator
translation_status: reviewed
translation_reviewed: 2026-11-28
title: 'Depth of Field Calculator: Plan Blocking Before Aperture'
summary: 'Estimate near and far limits from 35mm, f/2.8, 3m and CoC 0.03mm, then decide whether to change blocking, focus or aperture after a real camera test.'
slug: dof-calculator
aliases:
- dof-calculator
canonical_site: tools
canonical_path: /en/article/dof-calculator/
status: published
diagram: /images/diagrams/en/dof-calculator.svg
diagram_alt: 'Teaching assumptions of 35mm, f/2.8, focus at 3m and CoC 0.03mm produce a near limit of 2.49m and far limit of 3.76m; compare blocking with the interval and verify on camera'
diagram_caption: 'Compare the inputs on the left with the focus plane and limits: 3m is the measured distance and 2.49–3.76m is the model interval. Use it to constrain blocking, then verify the recorded image rather than treating the formula as a sharpness guarantee. Original TVCN explanatory diagram, not a photograph.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-28'
review_due: '2027-05-28'
depth: deep
deep_minutes: 9
sources: [S127, S134, S128]
related: [tools.tutorial.follow-focus-practice, shoot.camera.composition, tools.tutorial.exposure-check]
source_kind: sourced
test_context: "Copy and formula review only: no camera, lens or distance-measuring test was performed. The 35mm, f/2.8, 3m, CoC 0.03mm and blocking values are teaching assumptions, not a device test or production report."
known_failures: "Known limits: the simplified geometric model omits lens aberrations, diffraction, recording format, viewing size and subject motion. A wrong circle of confusion, mixed units or measuring from the lens front while modelling the sensor plane will distort the result."
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="dof-calculator-core">
  <img src="/images/diagrams/en/dof-calculator.svg" width="1280" height="720" alt="Teaching assumptions of 35mm, f/2.8, focus at 3m and CoC 0.03mm produce a near limit of 2.49m and far limit of 3.76m; compare blocking with the interval and verify on camera">
  <figcaption>Compare the inputs on the left with the focus plane and limits: 3m is the measured distance and 2.49–3.76m is the model interval. Use it to constrain blocking, then verify the recorded image rather than treating the formula as a sharpness guarantee. Original TVCN explanatory diagram, not a photograph.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-dof-calculator-deep-check">
  <img src="/images/diagrams/en/tools-dof-calculator-check-en.svg" width="1280" height="720" alt="Depth of Field Calculator: Plan Blocking Before Aperture three-step field check diagram">
  <figcaption>Compare these three checks before starting: Draw the camera position; Confirm actual focal length and aperture in…. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

The task is to turn "can the performer move through this shot?" into a distance interval you can check. With the calculator defaults as teaching assumptions—35mm, f/2.8, focus at 3m and CoC 0.03mm—the near limit is about 2.49m, the far limit about 3.76m and depth of field about 1.27m, shown by the page as roughly 1.3m.

Do not spend the entire 1.27m as blocking room. First confirm whether 3m was measured from the lens front, sensor plane or another reference. Reserve practical margin at both ends; if the performer leaves the interval, change blocking or focus before automatically stopping down.

<!-- CALCULATOR -->

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Actual focal length of 35mm | Lens scale, camera metadata or menu; note zoom position | Substituting equivalent focal length for actual focal length |
| Actual aperture of f/2.8 | Camera menu, lens ring and exposure record | Entering a T-stop, shutter speed or ISO as aperture |
| Focus distance of 3m | Tape, laser distance meter or a calibrated blocking plan | Measuring from the lens front but calculating from the sensor plane |
| Format and CoC of 0.03mm | Project sharpness criterion; full-frame teaching default here | Treating 0.03mm as universal for every format and output |
| Forward and backward blocking range | Floor marks from rehearsal and the camera plan | Modelling one static subject while ignoring travel |
| Viewing and delivery size | Master resolution, monitor and review environment | Promising cinema or large-screen sharpness from a phone-size check |
| Lens and recording state | Lens model, extender/crop mode, stabilizer and recording format | Reusing results after zoom, extender or camera changes |

Use it before a shoot to estimate depth for static or slowly moving subjects and to compare changes in aperture, distance and focal length. It does not replace autofocus, follow focus or manufacturer-specific optical data. Macro work, very high magnification, anamorphic lenses and strict optical design need a different model.

## How to do it

1. Draw the camera position, performer focus mark and forward/backward travel marks; define the reference point for every distance.
2. Confirm actual focal length and aperture in the camera menu. Enter 35 and 2.8 for this example, not an equivalent focal length.
3. Measure 3m from the lens front to the performer's eye plane, or document the original reference if it comes from a calibrated plan.
4. Choose CoC from the recording format and intended viewing size. Keep 0.03mm to reproduce this page and label it as an assumption.
5. Open the calculator, match all four fields to the record and read the near limit, far limit, hyperfocal distance and depth.
6. Compare each blocking endpoint with the near and far limits. Move floor marks or redesign the action when an endpoint falls outside.
7. If the action must remain, compare stopping down, moving back or changing focal length. Change one variable at a time and recalculate.
8. Shoot the complete move with the real lens, magnify critical details on the target monitor and sign off the interval that actually passes.

This order fixes real space before making camera parameters serve the action. Stopping down first can create underexposure or diffraction while still leaving an unusable shot.

## Worked example

Conditions: all values below are teaching assumptions. Full-frame capture, actual focal length 35mm, aperture f/2.8, focus distance 3m and CoC 0.03mm. No real camera or lens was tested. The performer is planned to move slowly between 2.8m and 3.4m.

### Substitution and checks

| Step | Calculation or action | Result |
|---|---|---|
| 1 | Use one unit: s = 3m × 1000 | s = 3000mm |
| 2 | H = f² ÷ (N × c) + f = 35² ÷ (2.8 × 0.03) + 35 | H ≈ 14,618.33mm = 14.62m |
| 3 | Near = H × s ÷ (H + s − f) | ≈ 2494.12mm = 2.49m |
| 4 | Since s < H, far = H × s ÷ (H − s + f) | ≈ 3763.30mm = 3.76m |
| 5 | Depth = far − near | 1.269m, displayed as about 1.27m (roughly 1.3m) |
| 6 | Compare the 2.8m forward mark with the near limit | 2.80 > 2.49, so the forward mark is inside |
| 7 | Compare the 3.4m rear mark with the far limit | 3.40 < 3.76, so the rear mark is inside |
| 8 | Leave test margin: 0.31m forward and 0.36m rear | Viable in the model; lock only after a camera test |

Final decision: provisionally keep the 2.8–3.4m move without stopping down. If a critical prop loses focus in the test, or the 3m reference does not match the model, return to steps 1–3. Model margin is not a guarantee against blur.

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Forward mark is closer than the near limit | Move the mark forward or redesign the action | Stop down and recalculate | Forward mark exceeds the near limit and eyes test sharp |
| Rear mark exceeds the far limit | Move it back or shorten rear travel | Move the camera back and remeasure | Rear mark is below the far limit through the action |
| Stopping down causes underexposure | Add light or adjust shutter and ISO | Restore aperture and change blocking | Exposure is correct and the key subject tests sharp |
| The 3m reference cannot be established | Remeasure from the lens front | Use the camera readout and document its limit | Record names the reference point and tool |
| Lens changes or an extender is enabled | Re-enter actual focal length and format data | Shoot a separate fixed-blocking version | New and old results are shown side by side |
| Subject turns or travels quickly | Prioritize follow focus | Increase depth and reduce action speed | Full-speed playback has no critical focus loss |
| Large-screen delivery demands edge sharpness | Reduce planned model margin and magnify the test | Stop down, shorten action or split coverage | Critical details pass at the target viewing size |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Page shows about 1.3m but hand calculation is nearer 1.7m | An old H+s or H−s formula omitted the −f correction | Recalculate with the page's H+s−f and H−s+f terms |
| Depth suddenly becomes &quot;infinity&quot; | Focus distance reaches or exceeds the hyperfocal branch used here | Compare s with H and confirm whether that branch fits the shot |
| Subject softens while approaching | Blocking crossed the near limit or focus stayed at 3m | Redraw the near limit; shift focus or restrict travel |
| Stopping down does not fix soft edges | Aberration, diffraction, format or viewing size became limiting | Compare tests at the original aperture and inspect lens/output conditions |
| Phone and camera results differ greatly | Equivalent focal length, crop mode or CoC was mixed | Record actual focal length, crop factor and selected CoC |
| One take is sharp and the next is soft | Focus, blocking speed or aperture changed between takes | Lock parameters, mark endpoints and review each take |
| Precise output cannot be reproduced | Distance reference, tape error or units differ | Remeasure and retain the tool, reference and rounding method |

### Avoid

Do not enter a lens-front distance as though it were a sensor-plane distance. Do not assume &quot;full frame&quot; proves that 0.03mm suits this output. Do not reuse a reading after changing focal length, aperture, distance or lens. Do not use a calculator instead of follow-focus rehearsal.

## Acceptance checklist

- [ ] Actual focal length, aperture, format and crop state are recorded.
- [ ] The focus distance has a defined reference; 3m is not an ambiguous measurement.
- [ ] CoC 0.03mm is labelled as the teaching assumption used here and reconsidered for a new output size.
- [ ] All four defaults match the calculator and H, near, far and depth can be recalculated.
- [ ] Near is about 2.49m, far about 3.76m and depth about 1.27m; rounding differences are explained.
- [ ] Every blocking endpoint is inside the interval with practical test margin.
- [ ] Results were recalculated after any focal-length, aperture, distance or lens change.
- [ ] A complete move with the real lens passes on the target monitor; the example is not presented as a measurement.

## Reusable output

<a href="../../../assets/templates/dof-calculator-record.en.md" download>Download the depth-of-field and blocking record template (Markdown)</a>

The template covers parameter sources, distance reference, near/far limits, blocking margin, parameter changes and camera-test sign-off. Copy it for each setup and add a row for each new take or lens instead of overwriting earlier readings.

## Limits

- The page uses a simplified hyperfocal model with the f correction; it does not simulate aberrations, diffraction, lens-group design, bokeh shape or strict optical engineering.
- CoC 0.03mm is a teaching value for reproducing this page, not an industry rule for every sensor, lens, resolution and viewing distance.
- 35mm, f/2.8, 3m and the 2.8–3.4m move are teaching assumptions. This page contains no equipment tests, market data or platform specifications.
- Final acceptance is recorded-image sharpness with the real lens, recording format and target viewing size; formula values only support blocking and option comparison.

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Depth of Field Calculator: Plan Blocking Before Aperture checked the conclusion and limits sections, 0 boundary bullets, 37 table rows, 8 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.



<figure class="article-photo" data-media-id="photo-tools-sts-41-pilot-cabana-holds-16mm-camera-on-ov-103-s-mi" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-sts-41-pilot-cabana-holds-16mm-camera-on-ov-103-s-mi-400.webp 640w, /assets/media/derived/photo-tools-sts-41-pilot-cabana-holds-16mm-camera-on-ov-103-s-mi-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-sts-41-pilot-cabana-holds-16mm-camera-on-ov-103-s-mi-800.webp" alt="Licensed stock context photo related to Depth of Field Calculator: Plan Blocking Before Aperture (not a test of this page)" width="1280" height="838" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Depth of Field Calculator: Plan Blocking Before Aperture. <span class="media-credit">Photo: NASA · Public Domain · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S127] [Tiffen: Tiffen](https://www.tiffen.com/). Official entry registered on 2026-12-16. Checks Checks photographic filter types and factors; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S134] [Fujifilm: Fujifilm X Support](https://fujifilm-x.com/en-us/support/). Official entry registered on 2026-12-16. Checks Checks camera manuals and firmware downloads; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20260609234630/http://www.fujifilm-x.com/en-us/support/)
- [S128] [LEE Filters: LEE Filters](https://www.leefilters.com/). Official entry registered on 2026-12-16. Checks Checks photographic and lighting filter data; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261206133608/https://www.leefilters.com/)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->
