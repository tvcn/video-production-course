---
id: tools.calculators.fov.en
site: tools
type: calculator
lang: en
route_role: core
translation_key: tools.calculators.fov
translation_status: reviewed
translation_reviewed: 2026-11-28
title: 'Lens Field-of-View Calculator: Focal Length, Sensor, and Horizontal Angle'
summary: Enter sensor width, focal length, target width and camera distance to estimate horizontal field of view, current coverage and the minimum distance needed; includes a worked case, decision tables and a downloadable field record.
slug: fov
canonical_site: tools
canonical_path: /en/article/fov/
status: published
difficulty: beginner
stage: prep
format: all
tools:
- camera
- lens
authors:
- TVCN Tools Desk
reviewers:
- technical-reviewer
diagram: /images/diagrams/en/fov.svg
diagram_alt: 'A 35mm lens on full frame covers about 3.09m at 3m; a 6m scene needs about 5.83m of camera distance'
diagram_caption: 'Compare the two camera positions: coverage at 3m falls below the 6m target line and meets it at about 5.83m. Calculate coverage before deciding to move back or change lenses.'
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
sources: [S127, S134, S123]
depth: deep
deep_minutes: 9
related: [tools.capability.gimbal, tools.tutorial.gimbal-balance, shoot.camera.composition]
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="fov-diagram" data-media-id="fov-framing-plot">
  <img src="/images/diagrams/en/fov.svg" width="1280" height="720" alt="A 35mm lens on full frame covers about 3.09m at 3m; a 6m scene needs about 5.83m of camera distance">
  <figcaption>Compare the two camera positions: coverage at 3m falls below the 6m target line and meets it at about 5.83m. Calculate coverage before deciding to move back or change lenses. Original TVCN geometry diagram, not a location photograph.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

A 35mm lens on a full-frame camera gives a horizontal field of view of about 54.4°. At a camera distance of 3m, it covers about 3.09m horizontally. To fit a 6m-wide doorway, the camera needs to be at least about 5.83m away. A 24mm lens covers about 4.50m at 3m, which is wider but still short of 6m.

This is not a rule of thumb about whether 35mm is "wide enough." It is a checkable chain: **sensor width and focal length set the angle; angle and camera distance set the coverage width.**

<!-- CALCULATOR -->

## When to use it

| Input | Where to find it | Common mistake |
|---|---|---|
| Sensor width | Camera specification; check crop or teleconverter mode | Treating APS-C as a 36mm full-frame sensor |
| Actual focal length | Lens marking or EXIF; read the current zoom value | Substituting "equivalent focal length" for the real focal length |
| Target width | Measure the full horizontal span that must remain visible | Measuring only the subject and missing hands, props or safety margin |
| Camera distance | Measure from the focal plane to the target plane | Measuring tripod-to-wall instead of camera-to-subject or doorway |

Use it to estimate room wides, two-person dialogue, product tables, doorways and environmental coverage. Facial perspective, close-focus distortion, focus breathing and gimbal crop still need an on-set check.

## Formula

Horizontal field of view:

**θ = 2 × arctan(w ÷ (2f)) × 180 ÷ π**

Horizontal coverage at the current camera distance:

**C = 2 × d × tan(θ ÷ 2)**

Minimum camera distance for the target width:

**d ≥ W ÷ (2 × tan(θ ÷ 2)**

Here w is sensor width and f is actual focal length, in the same unit; θ is horizontal field of view; d is camera distance; C is coverage width; and W is target width. Distance and width use the same unit. The formulas do not include distortion, focus breathing or camera crop.

## Worked example: how far back for a 6m scene

Conditions: 36mm full-frame sensor width, 35mm lens, 6m-wide target doorway and a current camera distance of 3m.

| Step | Calculation | Result |
|---|---|---|
| 1. Find the ratio | 36 ÷ (2 × 35) | 0.5143 |
| 2. Find horizontal field of view | 2 × arctan(0.5143) × 180 ÷ π | 54.4° |
| 3. Find the half-angle tangent | tan(54.4° ÷ 2) | 0.5143 |
| 4. Find coverage at 3m | 2 × 3 × 0.5143 | 3.09m |
| 5. Find the minimum distance for 6m | 6 ÷ (2 × 0.5143) | 5.83m |

Recompute: a 35mm lens on a 36mm full frame covers 3.09m at 3m, so a 6m door needs 5.83m of distance plus 5% margin; shoot once to check the frame.

At 3m, coverage is about 2.91m short of the target. Move back to about 5.83m and add 5%–10% headroom. If moving back would hit a wall or change the blocking, consider a 24mm lens, a vertical frame or a composition that does not require the whole doorway.

## Input-output decision table

All values below assume a nominal 36mm full-frame sensor, a 6m target width and a 3m camera distance.

| Actual focal length | Horizontal field of view | Coverage at 3m | Minimum distance for 6m | On-set reading |
|---|---:|---:|---:|---|
| 24mm | 73.7° | 4.50m | 4.00m | Still short at 3m; move to about 4m |
| 35mm | 54.4° | 3.09m | 5.83m | Useful medium view; a 6m wide needs distance |
| 50mm | 39.6° | 2.16m | 8.33m | Better for people than tight-room wides |
| 85mm | 23.9° | 1.27m | 14.17m | Check room and subject distance before use |

On an APS-C camera with a 23.5mm sensor width, the same 35mm lens gives about 37.1° horizontal field of view, close to a 52mm full-frame view. Similar angle does not mean identical perspective: the real 35mm perspective still depends on the actual camera position.

## What to change when space is tight

| Situation | First action | Do not start with | How to verify |
|---|---|---|---|
| Target is only slightly wider than coverage | Move back 0.5–1m or widen the lens a little | Changing camera bodies | Recalculate and review a test take |
| Moving back hits a wall or changes blocking | Use a wider lens, go vertical or remove nonessential objects | Forcing everything into one wide shot | Compare subject size, edge stretch and background information |
| The person looks natural but the room does not fit | Keep the person shot and add a separate establishing shot | Pushing the person back just to show the room | Cut between a medium and a wide |
| Facial edges look distorted | Move back and use a longer focal length to preserve subject size | Moving closer to the wide end | Check the face and straight edges, not only frame centre |
| Stabilisation crops the image | Recalculate for the actual output frame and reserve crop margin | Assuming the full sensor width remains visible | Test with stabilisation and delivery mode active |

## Field check: measure the frame with a door

1. Choose a doorway with a known width and treat both jambs as edges that must remain fully visible.
2. Lock camera position, focal length, frame size and stabilisation state; change one variable at a time.
3. Record the formula result before shooting a static reference; do not estimate distance from memory.
4. On the camera or monitor, check whether both jambs remain visible, the subject is preserved and edge rendering is acceptable.
5. Record calculated coverage beside the photographed result. If they differ by more than about 10%, check crop mode, sensor width and the distance measurement.

<div class="table-scroll"><table class="data-table spec-table"><caption>Example field record</caption><thead><tr><th>Lens / frame</th><th>Target width</th><th>Camera distance</th><th>Calculated coverage</th><th>Photographed result</th></tr></thead><tbody><tr><td>35mm / full frame</td><td>6.00m</td><td>3.00m</td><td>3.09m</td><td>Both jambs cropped, matching the calculation</td></tr><tr><td>35mm / full frame</td><td>6.00m</td><td>6.00m</td><td>6.17m</td><td>Doorway complete; subject smaller but acceptable for an establishing shot</td></tr></tbody></table></div>

<a href="../../../assets/templates/fov-framing-record.en.md" download>Download the FOV field record template (Markdown)</a>

## Common failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| The calculation says it cannot fit, but the photographed frame does | Sensor width was still entered as full frame despite active crop | Check recording or teleconverter mode and recalculate with the real width |
| The doorway fits but the person is tiny | Only environmental width was optimised, not subject scale | Split an environment wide from a person medium; keep the narrative priority |
| The same lens seems to "zoom" after a body change | Sensor width changed the angle; the lens did not physically zoom | Recalculate with the actual frame and compare from the same position |
| Coverage is narrower during close focus | Focus breathing or internal crop | Focus at the real working distance and adjust from the photographed result |
| The formula is right but stabilisation crops an edge | Electronic or optical stabilisation reduces the usable frame | Activate the actual delivery mode and reserve 5%–10% coverage margin |

## Limits

- This calculates **horizontal field of view**, not vertical, diagonal or final composition.
- Sensor width is nominal. S35, anamorphic, pixel binning and crop modes need their actual specifications.
- Results exclude lens distortion, focus breathing, vignetting, stabilisation crop and focal-length marking error.
- Equal angle does not mean equal perspective; camera position, subject distance and background distance all matter.
- Final acceptance uses the target device, delivery frame and actual output. A calculator does not replace a test take.

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Lens Field-of-View Calculator: Focal Length, Sensor, and Horizontal Angle checked the conclusion and limits sections, 0 boundary bullets, 33 table rows, 0 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.



<figure class="article-photo" data-media-id="photo-tools-agfa-color-multi-coated-28-mm-fs02" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-agfa-color-multi-coated-28-mm-fs02-400.webp 640w, /assets/media/derived/photo-tools-agfa-color-multi-coated-28-mm-fs02-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-agfa-color-multi-coated-28-mm-fs02-800.webp" alt="Licensed stock context photo related to Lens Field-of-View Calculator: Focal Length, Sensor, and Horizontal Angle (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Lens Field-of-View Calculator: Focal Length, Sensor, and Horizontal Angle. <span class="media-credit">Photo: Alexey V. Kurochkin · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure data-media-id="tools-fov-deep-check">
  <img src="/images/diagrams/en/tools-fov-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Actual focal length", with "Horizontal field of view" as the first action and "On-set reading" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "The calculation says it cannot fit, but the photographed frame does Sensor width was still entered as full frame despite active crop Check recording or teleconverter mode and recalculate with the real width". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Lens Field-of-View Calculator: Focal Length, Sensor, and Horizontal Angle" and note the date, conditions and observed result while running "Lens Field-of-View Calculator: Focal Length, Sensor, and Horizontal Angle". If any of the three items does not match, return to step one and write down why.

<!-- SOURCES_START -->
## Sources and method notes

- [S127] [Tiffen: Tiffen](https://www.tiffen.com/). Official entry registered on 2026-12-16. Checks Checks photographic filter types and factors; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S134] [Fujifilm: Fujifilm X Support](https://fujifilm-x.com/en-us/support/). Official entry registered on 2026-12-16. Checks Checks camera manuals and firmware downloads; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20260609234630/http://www.fujifilm-x.com/en-us/support/)
- [S123] [DJI: DJI Support](https://www.dji.com/support). Official entry registered on 2026-12-16. Checks Checks drone and gimbal documentation; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261211164300/https://www.dji.com/support)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->
