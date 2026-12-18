---
id: shoot.camera.exposure.en
site: shoot
type: article
lang: en
route_role: core
translation_key: shoot.camera.exposure
translation_status: reviewed
translation_reviewed: 2026-11-28
title: "The Exposure Triangle: Protect the Highlights First"
summary: 'Build an exposure chain from metering, waveform and zebras: lock motion, set depth, control contrast with ND or fill, adjust ISO/EI last, then verify in playback.'
slug: exposure
aliases: [exposure]
canonical_site: shoot
canonical_path: /en/article/exposure/
status: published
difficulty: beginner
stage: shoot
format: short-film
tools: []
authors: ["TVCN Tech Desk"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/en/exposure.svg
diagram_alt: 'Exposure decision flow: lock frame rate and shutter, meter, protect important highlights, then set aperture, ND and ISO before playback.'
diagram_caption: 'If highlights clip first, add ND or change the lighting contrast; check shutter for motion smear; use fill or a better base sensitivity for shadow noise. ISO cannot solve all three at once.'
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
depth: deep
deep_minutes: 9
related: [shoot.exposure.false-color, shoot.camera.frame-rate, post.color.color]
sources:
- S53
test_context: "Editorial review: public camera documentation, menu guidance and exposure arithmetic examples; no stop-by-stop camera, lens, lighting or monitor measurement was performed for this revision."
known_failures: "Known failures: menus differ by model and firmware; uncalibrated monitors, the wrong LUT position, flicker and incorrect metering can all cause false decisions."
verified: 2026-11-28
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="exposure-core">
  <img src="/images/diagrams/en/exposure.svg" width="1280" height="720" alt="Exposure decision flow from frame rate and shutter through metering, aperture, ND, ISO and playback verification.">
  <figcaption>Follow the flow to rule out motion problems, then confirm highlight margin. Aperture, ND and ISO have different jobs. If playback still clips, smears or shows noise, return to the matching symptom below. Original TVCN explanatory diagram, not a set photograph.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="shoot-exposure-deep-check">
  <img src="/images/diagrams/en/shoot-exposure-check-en.svg" width="1280" height="720" alt="The Exposure Triangle: Protect the Highlights First three-step field check diagram">
  <figcaption>Compare these three checks before starting: Write down the frame rate; Record ten seconds of a turn. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task: obtain footage at the required frame rate, depth of field and viewing chain, with acceptable motion, protected important highlights, usable shadow noise and a matchable baseline for the next take.

Answer: lock frame rate and shutter first, then meter the subject and most important highlight with an incident or reflected reading. Use ND to remove excess light when you need shallow depth, use fill when you need shadow detail, and adjust ISO/EI last. Read zebras and waveform in the context of the recording curve and monitoring LUT, never from screen brightness alone.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Frame rate and motion need | Shot list, director's intent, slow-motion edit plan | Raising shutter only to reduce exposure and making motion harsh |
| Depth and perspective | Lens, distance, foreground and background | Recording only the aperture number without lens and distance |
| Recording and monitoring chain | Camera menus, monitor input, LUT or output transform | Reading a log original through a Rec.709 LUT and treating display values as recording values |
| Metering target | Incident meter, spot meter, gray card | Mixing incident and spot readings in one column |
| Light frequency | Fixture specifications, on-set flicker test | Assuming 1/50 is flicker-free for every fixture and dimmer state |
| Sensitivity and noise | Camera manual, matched noise samples | Treating native ISO as a fixed number for every model and mode |

This page is for shooters who can set shutter, aperture and ISO/EI manually. If the camera offers only auto exposure, lock exposure compensation and record a test. Phones, action cameras and cameras without manual ND need their own menu and measurement checks.

## How to do it

### Set the shutter first

1. Write down the frame rate, desired motion and light frequency. A 180-degree shutter is a common starting point: <strong>shutter seconds = 1 ÷ (2 × frame rate)</strong>. That gives about 1/48 at 24fps, 1/50 at 25fps, 1/60 at 30fps, 1/120 at 60fps and 1/240 at 120fps.
2. Record ten seconds of a turn, wave or walk. Judge smear at normal speed, then inspect individual frames at the intended slow-motion ratio. If a fixture shows bright and dark bands, change shutter or the fixture rather than relying on post flicker repair.
3. Lock shutter before metering. If shutter changes for exposure, check motion again; shutter changes both light and the description of movement, not brightness alone.

### Metering steps

4. Confirm exposure compensation is 0 and auto exposure is off. Record the picture mode, white balance, curve, output LUT and monitor brightness. For an incident reading, place the meter at the actor with the dome roughly toward the camera. For a spot reading, measure important reflective surfaces from the camera and record position and distance.
5. Measure three places: the face or main midtone, the brightest surface that must keep texture, and the darkest surface that must remain readable. With an 18% gray card, place it in the actor's plane under the same light and fill the metering area as much as possible. A gray card, a face and a bare lamp have different reflectance and their readings are not interchangeable.
6. Compare the important highlight with the subject. If the difference exceeds what the current recording and viewing chain can reliably hold, first flag a window, dim a practical or add soft fill to change the contrast. ISO cannot turn a clipped channel back into texture.
7. Choose aperture for depth of field, then use the lens's T-stop where marked; estimate transmission by T-stop on cinema lenses. Keep shutter fixed and use ND to remove the extra light from a wide aperture instead of stopping down and losing the intended depth.
8. Set ISO/EI last. Confirm base sensitivity for the recording mode in the manual, then judge noise with a matched dark sample. Do not treat the displayed EI, actual gain and a post-production exposure push as the same thing.
9. Cross-check zebras and waveform, then record ten seconds with movement. View the raw waveform with the correct curve for log footage; use the proper display transform for HLG/PQ or SDR monitoring. If the internal waveform sits before the LUT, do not apply a post-LUT percentage threshold to it.
10. Record one safety take and one candidate, changing one variable only. Log frame rate, shutter, aperture, ISO/EI, ND, fixture dimming, metering points and viewing transform. After a lens or camera-position change, reconfirm the focus plane and highlight position.

### Protect the highlights

<strong>exposure change in stops = added aperture stops + added shutter stops + added ISO/EI stops − ND stops</strong>

A positive value means more light. Opening T5.6 to T2.8 adds 2 stops, changing 1/50 to 1/100 subtracts 1 stop, and ND 1.2 subtracts 2 stops. Zebras mean the signal reached the camera's threshold; they do not necessarily mean every channel is unrecoverable.

### ISO is the last resort

If shutter and aperture are fixed but the image remains dark, first check fill, fixture output or a more suitable base sensitivity. Raising ISO usually exposes shadow noise, color shifts and compression problems. It cannot replace contrast control or restore clipped highlight information. A native or dual-native label is a starting point, not a promise to skip testing.

## Scene parameter table

These are starting recipes, not stop-by-stop measurements from any camera. Replace T-stops, base sensitivity and ND values with the actual lens and camera documentation.

| Scene | Frame rate / shutter start | Aperture start | ISO/EI start | Light or ND | Playback check |
|---|---|---|---|---|---|
| Interior dialogue, normal motion | 24fps / 180° / 1/48 | T2.8–T4 | Camera base | Set fixtures first, then meter for ND | Face holds without blowing; window and lamps keep texture |
| 50Hz lighting environment | 25fps / 180° / 1/50 | For required depth | Camera base | Test flicker at each dimmer state | No bright bands or rolling bars; change shutter if needed |
| 60fps slow motion played at normal speed | 60fps / 180° / 1/120 | For required depth | Camera base | About 1 stop less light than the 24fps recipe; meter for fill or ND | Normal-speed motion is not smeared; individual frames stay legible |
| 120fps sports detail | 120fps / 180° / 1/240 | T2.8–T4 or for required depth | Camera base | About 2 stops less light than the 24fps recipe; secure fixture output first | Hands and ball edges read without flicker |
| Low-light interior | 24fps / 1/48 or motion-tested | T1.4–T2 or lens maximum | Low-noise base from the manual | Avoid ND; fill face and background first | Shadow noise and color are acceptable at 100% playback |
| HLG/PQ or HDR delivery | Project specification | For required depth | Camera HDR-mode guidance | Use the matching viewing transform, not SDR thresholds | Check highlights and midtones on the target HDR chain |

## Worked example

Conditions: 25fps, 180-degree shutter and 50Hz fixtures; 50mm lens; actor about 3m from camera; T2.8 required for shallow depth; an external calibrated waveform monitors a Rec.709 output; the project sets 90 IRE as the important-highlight ceiling on that chain. This is an arithmetic example, not a measurement from this revision.

| Step | Calculation or action | Result and decision |
|---|---|---|
| 1 | Use 1/50 at 25fps and record a turn and hand movement | Continue only if motion and flicker pass; otherwise change shutter or fixture |
| 2 | Assume reflected metering suggests T5.6 at 1/50 and ISO 800 | This is an assumed meter recommendation, not an on-set reading |
| 3 | T2.8 is required: opening T5.6 to T2.8 adds 2 stops | With everything else fixed, the image is 2 stops brighter than the recommendation |
| 4 | Add ND 1.2 for −2 stops: <strong>+2 − 2 = 0</strong> | Face exposure is equivalent to the T5.6, no-ND starting recommendation |
| 5 | Check the external Rec.709 waveform and 90% zebra setting; the window still exceeds the ceiling | ND darkened both face and window without changing contrast; flag or dim the window |
| 6 | Record another ten seconds and inspect face, window and shadows at 100% | Lock the settings if face, window texture and flicker pass; add face fill if it is too dark rather than stopping down |

Final settings are 25fps, 1/50, T2.8, ISO 800 and ND 1.2. Remeter after changing lens distance, fixture dimming, white balance or output transform. If face and highlights cannot both fit the project range, change the lighting contrast or make an explicit artistic choice; raising ISO cannot conceal that limit.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 2, 180, 5, 5, 8, 709 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Highlights clip while the face holds texture | Add suitable ND or lower fixture output | Stop down slightly and check the depth cost | Important texture returns in raw waveform and playback |
| Face is dark while the window still clips | Flag or dim the window, or add face fill | Accept a silhouette and confirm the story intent | The face-window difference narrows instead of darkening everything |
| Motion smears | Restore the target shutter and use ND or light for brightness | Accept softer motion as a style choice | Replay the same action at normal and intended slow speeds |
| Lights show bright and dark bands | Test other shutters or change dimming frequency | Change fixture, ballast or power source | Record ten seconds after moving fixture and actor |
| Shadow noise is heavy | Add fill or choose a better base sensitivity | Lower the brightness target and check delivery | Compare matched framing and gain at 100% playback |
| Playback brightness jumps | Lock auto exposure, compensation and fixture output | Use manual fixtures with marks | Waveform midpoint stays stable across matched action takes |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Zebras cover a white wall and shirt | A reflectance threshold is not the same as all channels clipping | Read raw RGB waveform and playback; set the threshold for important texture |
| Log looks flat but the LUT preview clips | The monitoring display was mistaken for the recording signal | Disable or switch the LUT and read the correct raw curve |
| The window still clips and the face gets darker after ND | Scene contrast exceeds the usable range | Flag or dim the highlight source, then fill the face; do not keep stacking ND |
| Motion improves after a shutter change but flicker appears | Shutter and fixture dimming frequency interact | Test shutter against the fixture specification; change fixture or power if needed |
| High ISO does not rescue white areas | Highlight channels are already clipped; ISO cannot reverse time | Lower exposure, add ND or control the fixture, then reshoot |
| One take is bright and the next is dark | Auto exposure or ND changed, and the record lacks a reset step | Disable auto exposure, reset from the record and capture a reference frame |

## Acceptance checklist

- [ ] Frame rate, shutter, picture mode, white balance and monitoring transform are recorded.
- [ ] Metering points, incident or reflected method, gray-card position and distance are reproducible.
- [ ] Important highlights keep texture on the target viewing chain, not only on the camera screen.
- [ ] Motion and flicker pass with the real action and dimmer states.
- [ ] Depth of field serves the shot, and ND or aperture choices do not sacrifice the narrative priority.
- [ ] ISO/EI comes from that mode's documentation and a matched noise judgment, not a default maximum.
- [ ] Ten seconds of action have been played back; safety and candidate takes change one variable only.
- [ ] Lens, position or lighting changes trigger a new meter reading and record entry.

## Reusable output

<a href="../../../assets/templates/exposure-record.en.md" download>Download the exposure metering and settings record template (Markdown)</a>

The template includes the viewing chain, three metering points, scene settings, stop arithmetic, flicker tests and playback decisions. Copy it for each setup and add a row after a lens or light change instead of overwriting the previous conditions.

## Limits

- No stop-by-stop camera or lighting measurement was performed for this revision. The scene table and example are starting methods based on public controls and exposure arithmetic, not sample-footage conclusions.
- Sony FX6 material checks public body controls, built-in ND and sensitivity specifications only. It does not verify the assumed meter values, the project's 90 IRE threshold, noise behavior or every firmware menu.
- A 180-degree shutter is a common start, not the only natural-motion standard. Shutter angle also depends on light frequency, sensor readout and directorial style.
- Zebra, false-color and waveform thresholds vary by camera, curve, LUT and output position. Log, HLG, PQ and SDR cannot share one IRE rule.
- Native or dual-native ISO values and noise behavior vary by model and recording mode; confirm the relationship between EI, actual gain and post exposure pushes in the manual.
- Final acceptance uses the project's target device, viewing environment, mastering curve and delivery specification, not the brightness of an uncalibrated monitor.

- Final acceptance uses the project-specified target device, viewing environment, master curve and delivery specification, not the brightness of an uncalibrated monitor.

> Intent split: this page covers the on-set exposure details of "The Exposure Triangle: Protect the Highlights First." Read [ND Calculator: Change Filters Without Guessing](https://tools.tvcn.org/en/article/nd-calculate/) first for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->





<figure class="article-photo" data-media-id="photo-shoot-barrandov-studios-prag-steinhaufenatrappe-von-hinten" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-barrandov-studios-prag-steinhaufenatrappe-von-hinten-400.webp 640w, /assets/media/derived/photo-shoot-barrandov-studios-prag-steinhaufenatrappe-von-hinten-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-barrandov-studios-prag-steinhaufenatrappe-von-hinten-800.webp" alt="Licensed stock context photo related to The Exposure Triangle: Protect the Highlights First (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: The Exposure Triangle: Protect the Highlights First. <span class="media-credit">Photo: IgorCalzone1 · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-barrandov-studios-prag-kulisse-altes-h-uschen-m-rz-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-barrandov-studios-prag-kulisse-altes-h-uschen-m-rz-2-400.webp 640w, /assets/media/derived/photo-shoot-barrandov-studios-prag-kulisse-altes-h-uschen-m-rz-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-barrandov-studios-prag-kulisse-altes-h-uschen-m-rz-2-800.webp" alt="Licensed stock context photo related to The Exposure Triangle: Protect the Highlights First (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: The Exposure Triangle: Protect the Highlights First. <span class="media-credit">Photo: IgorCalzone1 · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
Read [Directing Debut: Protect Performance Before Coverage](https://story.tvcn.org/en/article/directing-debut/) upstream, [Materials: Roughness and Specular](https://animation.tvcn.org/en/article/materials/) downstream and [False Color: Find the Clip at a Glance](https://shoot.tvcn.org/en/article/false-color/) sideways.

## References and further reading

- [S53] [Sony: FX6 product specifications](https://pro.sony/ue_US/products/handheld-camcorders/ilme-fx6v) — Reviewed 2026-11-28. Used to check public body controls, built-in ND and sensitivity specifications. Follow the supplied manual for firmware-specific menu paths. The page does not verify the assumed meter values, project threshold, noise behavior or arithmetic example on this page. · No public snapshot (checked 2026-12-16)
- Parameter boundary: the scene parameter table contains starting recipes, not manufacturer recommendations or TVCN measurements. Retest with the actual lens, lights, recording mode and target viewing chain.

<!-- SOURCES_END -->

