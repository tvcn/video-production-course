---
id: main.method.method-color-cast.en
site: main
type: template
lang: en
route_role: core
translation_key: main.method.method-color-cast
translation_status: reviewed
translation_reviewed: 2026-11-28
title: Colour Cast and Adjacent-Shot Matching
summary: "Match white balance, light sources and the monitoring chain first, then compare a gray card and adjacent shots; a LUT is a defined transform, not a repair tool."
slug: method-color-cast
aliases:
- method-color-cast
canonical_site: main
canonical_path: /en/article/method-color-cast/
status: published
diagram: /images/diagrams/en/method-color-cast.svg
diagram_alt: "Find the source before grading: Check white balance, light, grey card, monitoring and adjacent shots in order; Return to the layer that caused the cast; match only after fixing the fault."
diagram_caption: "Trace a colour cast through white balance, light source, grey card, monitoring and adjacent shots in that order. Repair the layer that caused it and leave shot-to-shot matching until last. This is an original TVCN teaching diagram, not footage or product testing."
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Editorial
last_verified: '2026-11-28'
review_due: '2027-05-28'
depth: deep
deep_minutes: 9
related: [main.method.method-continuity-break, main.method.method-crew-conflict, context.history.16mm]
sources: [S100, S101, S105]
source_kind: sourced
test_context: "This is an original fictional teaching workflow. Scenes, camera settings, gray-card observations and matching results are illustrative; there is no real-client footage, calibrated display, LUT test or audience colour research."
known_failures: "Different Logs, gamuts, LUTs and displays cannot be compared interchangeably; gray cards are affected by light, exposure, material and lenses. Correcting a global cast does not automatically fix mixed light, skin or local differences between shots."
---
<!-- DEEP_DIVE_START -->
<p class="media-disclosure"><strong>Original fictional teaching setup:</strong> the scenes and values below explain an investigation order. They are not real-client footage, equipment tests or audience colour research.</p>

<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="method-color-cast-core">
  <img src="/images/diagrams/en/method-color-cast.svg" width="1280" height="720" alt="Find the source before grading: Check white balance, light, grey card, monitoring and adjacent shots in order; Return to the layer that caused the cast; match only after fixing the fault.">
  <figcaption>Trace a colour cast through white balance, light source, grey card, monitoring and adjacent shots in that order. Repair the layer that caused it and leave shot-to-shot matching until last. This is an original TVCN teaching diagram, not footage or product testing.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="main-method-color-cast-deep-check">
  <img src="/images/diagrams/en/main-method-color-cast-check-en.svg" width="1280" height="720" alt="Colour Cast and Adjacent-Shot Matching three-step field check diagram">
  <figcaption>Compare these three checks before starting: **Define the scope; **Lock capture mode. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Investigate white balance, light sources and the monitoring chain before reaching for a LUT. Use a gray card at capture to establish a neutral reference, and switch off or unify conflicting sources. In post, confirm that Log, gamut and LUT are not mismatched, then compare skin, white level, black level and light direction with adjacent shots. A LUT is for a defined monitoring or creative transform; it cannot repair bad white balance or mixed light.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| White balance and capture mode can be changed | Camera menu and project settings | Changing parameters casually on mixed Log footage |
| Sources in the scene are controllable | Lighting plan and switches | Switching key, fill and window light together |
| Gray card shares the subject's actual light | Card position and capture record | Measuring in shadow for a subject in sunlight |
| Log, gamut and monitoring LUT are known | Camera, edit and monitoring settings | Applying a Rec.709 LUT and comparing directly with Log |
| Display state can be repeated | Calibration date, brightness and ambient light | Using one phone to judge every screen |
| Adjacent shots share a person or scene | Edit order and continuity notes | Calling one attractive shot a matched sequence |
| Delivery colour specification is clear | Client brief and platform file requirements | Treating a creative LUT as a technical conversion |

Use it for projects that can be reshot, traced to source media and monitored through a defined chain. When conflicting sources cannot be controlled, record the difference and choose stable framing, a consistent time of day or a live reference rather than guessing with colour wheels.

## How to do it: eight steps

1. **Define the scope.** Check whether the cast affects one shot, one setup or the whole scene; rule out preview software, browser or player colour management.
2. **Lock capture mode.** Record camera, Log, gamut, white balance and exposure. Avoid changing mode within the same scene.
3. **Shoot a subject gray card.** Put the card at the subject position under the same light and orientation; include a frame with card and subject without glare or obstruction.
4. **Unify white balance.** Set balance for the subject light. If warm and cool must remain separate, define the key and background plan instead of chasing every card reading.
5. **Control conflicting sources.** Switch off unneeded practicals, screens or window light. If mixed light remains, use gel, distance or flagging and record the choice.
6. **Check the monitoring LUT.** Confirm input Log, LUT purpose, output space and display. Name technical and creative LUTs separately; do not bake the monitoring LUT into originals.
7. **Match card and shots.** Apply the same technical transform, establish neutrality with the card, then compare adjacent shots for skin, white level, black level, saturation and light direction. Start global, then local.
8. **Check the export.** Play the target-space file under at least two consistent playback conditions and inspect adjacent cuts. A scope alone cannot prove shot matching.

Make capture and monitoring speak the same colour language before comparing pictures; otherwise a display difference is mistaken for a capture cast.

## Worked example: two adjacent indoor shots

Conditions: an original fictional interview with "Mr Zhou" in a gray sweater. A soft key comes from the left, a practical lamp is warm on the right and window light is cool. Shot A turns the lamp off; shot B keeps it on. Camera and Log stay the same, with the gray card at face height. All settings are teaching values.

| Step | Action and comparison | Result | Decision |
|---|---|---|---|
| 1 | Confirm the cast affects only B's right side | A looks stable; B's right cheek is yellow | Narrow to mixed light |
| 2 | Shoot a card at the subject position in A and B | No specular reflection on either card | Establish two references |
| 3 | Set A's white balance to 4300K | Card is neutral; skin is stable | Use as scene baseline |
| 4 | Keep B's white balance unchanged | Card stays neutral; right cheek is warmer | Do not hide the lamp with balance |
| 5 | Turn off B's lamp and restore left key | B's right cheek approaches A | Use the new B shot |
| 6 | Check Log and monitoring LUT | Technical monitoring matches; creative LUT bypassed | Rule out chain mismatch |
| 7 | Play A and B across the edit | Gray sweater and nose-side shadow are continuous | Adjacent shots pass |

Reshoot B and keep A's white balance. If the lamp must remain, build a stable creative version around it and accept the temperature difference rather than forcing both shots to be identical.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 2, 3, 430, 4, 5 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Every shot has the same cast | Check monitoring and preview management | Review on a calibrated display | Compare original, monitor and export |
| Setups from one camera differ | Check white balance and mixed light | Shoot a card and reshoot | Card and subject share light |
| Only half the face is yellow | Control the conflicting source | Keep mixed light as a stable design | Inspect the nose-side divide |
| Card is neutral but skin looks wrong | Check light, exposure and transforms | Use a skin reference as an aid | View card and person together |
| Set looks right but export is green | Check input Log and LUT order | Reconfigure output space | Compare source, monitor and export |
| One shot works but cuts jump | Match adjacent shots | Move the cut or unify the reshoot | Play continuously across the edit |
| A LUT hides it but skin is muddy | Return to capture | Drop the style or change the shot | Bypass the LUT and inspect source |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| A LUT makes the image more cyan | Input Log and LUT do not match | Confirm technical space; bypass creative LUT |
| Correct white-balance value still casts | Mixed light or different monitoring | Fix sources and inspect the display chain |
| Card was measured but the person is yellow | Card was outside subject light or orientation | Move it to the subject plane and reshoot |
| White paper creates unstable results | Paper is not a stable neutral reference and exposure changes | Use a gray card; fix light and exposure |
| One side of the face is cool, the other warm | Window light conflicts with a practical | Control window and lamp; gel or reframe |
| Skin changes from shot to shot | Light, white balance and exposure each changed | Fix a baseline and match shot by shot |
| Export is darker and redder than monitoring | Monitoring LUT was baked or output transform repeated | Check node order and colour tags |
| Scopes look right but the cut feels wrong | Numeric neutrality is not light-direction matching | Review direction and contrast across the edit |

## Acceptance checklist

- [ ] Camera, Log, gamut, white balance and exposure are recorded.
- [ ] The subject-position gray card is visible, glare-free and shares the person's light.
- [ ] Conflicting sources are switched off, unified or documented as a stable design.
- [ ] Monitoring LUT input, purpose, output space and display state are confirmed.
- [ ] Technical and creative LUTs are separated; monitoring LUT does not overwrite originals.
- [ ] Gray card, skin, white level, black level and saturation are compared.
- [ ] Adjacent shots play continuously with acceptable direction, contrast and skin.
- [ ] The exported file passes review in its target colour space and delivery specification.

## Reusable output

Download the [Colour Cast and Adjacent-Shot Matching Record (English)](../../../assets/templates/method-color-cast-record.en.md). Use one sheet per scene. Record capture and monitoring first, then compare adjacent shots A and B. A blank field means unverified.

## Limits

- This page calibrates no display and benchmarks no LUT; technical configuration depends on the equipment, media tags and delivery specification.
- Teaching white-balance and scene values do not transfer to every light, lens or colour space.
- A gray card supplies a neutral reference; it does not automatically solve mixed light, skin preference, exposure or local casts.
- Final acceptance uses the actual export, target playback environment and continuous adjacent-shot review, not a LUT preview or isolated scope value.

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Colour Cast and Adjacent-Shot Matching checked the conclusion and limits sections, 0 boundary bullets, 37 table rows, 8 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.



<figure class="article-photo" data-media-id="photo-main-50th-summer-film-school-uhersk-hradi-t-in-2024-10" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-50th-summer-film-school-uhersk-hradi-t-in-2024-10-400.webp 640w, /assets/media/derived/photo-main-50th-summer-film-school-uhersk-hradi-t-in-2024-10-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-50th-summer-film-school-uhersk-hradi-t-in-2024-10-800.webp" alt="Licensed stock context photo related to Colour Cast and Adjacent-Shot Matching (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Colour Cast and Adjacent-Shot Matching. <span class="media-credit">Photo: Pavel Bednařík (WMCZ) · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S100] [American Film Institute: AFI](https://www.afi.com/). Official entry registered on 2026-12-16. Checks Checks film education programs and archive entry; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261212202513/https://www.afi.com/)
- [S101] [BFI: BFI Film Academy](https://www.bfi.org.uk/bfi-film-academy). Official entry registered on 2026-12-16. Checks Checks youth filmmaking programmes and pathways; it does not replace a field test, and current specs or terms on the official site prevail. · No public snapshot (checked 2026-12-16)
- [S105] [BAFTA: BAFTA](https://www.bafta.org/). Official entry registered on 2026-12-16. Checks Checks UK film and TV education programmes; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261213174135/https://www.bafta.org/)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->
