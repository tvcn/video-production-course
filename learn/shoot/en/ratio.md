---
id: shoot.lighting.ratio.en
site: shoot
type: article
lang: en
route_role: core
translation_key: shoot.lighting.ratio
translation_status: reviewed
translation_reviewed: 2026-11-28
title: "Lighting Ratio: Measure the Relationship Before You Shoot"
summary: "Separate incident from reflected light, measure key and fill at the same position, then calculate their ratio. Verify contrast with distance, direction and test takes; a ratio does not guarantee a mood or skin result."
slug: ratio
aliases: [ratio, lighting ratio]
canonical_site: shoot
canonical_path: /en/article/ratio/
status: published
difficulty: beginner
stage: shoot
format: short-film
tools: [light-meter, camera]
authors: ["TVCN Tech Desk"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/en/ratio.svg
diagram_alt: "Lighting-ratio workflow: measure key and fill incident illuminance at one face position, use reflected measurement separately, then adjust distance with the inverse-square relationship"
diagram_caption: "Do not mix incident and reflected readings. Lock the point and surface, measure key and fill separately, calculate the ratio, then verify shadow detail with a matched test take. Original TVCN diagram, not a measured setup."
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
depth: deep
deep_minutes: 9
sources: [S124, S127, S112]
related: [shoot.safety.risk-assessment, shoot.production.scene-space, post.color.color]
test_context: "Method review on 2026-11-28: incident illuminance, reflected luminance, distance ratios and exposure-stop differences were checked as distinct record types. All lux, metre and ratio values are explicit teaching assumptions; no named camera, lamp or meter was tested and cross-device consistency is not claimed."
known_failures: "Known failures: incident light is treated as facial reflected luminance; readings are compared after moving the point; inverse-square distance is applied rigidly to soft sources; surface colour, background light, lens exposure and monitor calibration are ignored; ratio is treated as an emotional guarantee."
verified: 2026-11-28
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="ratio-core">
  <img src="/images/diagrams/en/ratio.svg" width="1280" height="720" alt="Lighting-ratio workflow: measure key and fill incident illuminance at one face position, use reflected measurement separately, then adjust distance with the inverse-square relationship">
  <figcaption>Look at the metering position on the left and the two reading types in the middle: incident illuminance records light reaching the face, while reflected luminance also depends on the surface. Do not combine them as one ratio. Use the distance relationship on the right to move the fill in steps, then confirm shadow detail with a matched test take. Original TVCN teaching diagram, not a location photograph.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="shoot-ratio-deep-check">
  <img src="/images/diagrams/en/shoot-ratio-check-en.svg" width="1280" height="720" alt="Lighting Ratio: Measure the Relationship Before You Shoot three-step field check diagram">
  <figcaption>Compare these three checks before starting: State the shot task; Lock posture. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

First write a testable purpose, such as "the key-side and shadow-side cheeks differ by a factor of two in reflected luminance, and the eye whites do not clip." Without that sentence, adjusting lights only chases a momentary look.

Follow this order: lock position and exposure → name the measurement type → measure key and fill separately at the same point → calculate the linear ratio and stop difference → change one variable → review in the delivery frame. A 2:1 key-to-fill ratio is a useful starting point, but window light, backlight, wardrobe and background alter the result. A ratio is not a button for "gentle" or "suspenseful."

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| The shot has a defined information task | Script, storyboard, direction | Only "premium" or "cinematic" is written |
| Subject and camera positions are locked | Floor marks, test take | The subject moves during metering |
| Incident or reflected measurement is named | Meter mode and displayed unit | Lux and cd/m² are divided directly |
| Key and fill can be switched independently | Fixture controls, flags | Both remain on during separate readings |
| Meter point and orientation are repeatable | Face mark, lighting plot | Key is measured on one side and fill on the other |
| Exposure and white balance are locked or logged | Camera settings, grey card | Exposure changes after every lamp move |
| A fixture approximates a point source before using distance² | Source size, modifier, test | Inverse-square is applied rigidly to large soft sources |
| Stands and working distances are safe | Location measurement, safety check | A ratio places a stand in traffic or above talent |

Use it for contrast control in portraits, interviews and two-person dialogue. Meter readings establish a repeatable relationship; final acceptance uses the recorded image, intended display size and delivery exposure requirements.

## How to do it

1. State the shot task: the hands, eyes or environment that must read, and the shadow that must remain. Use observable language rather than a requested ratio alone.
2. Lock posture, camera position, focal length, frame rate, recording frame and exposure. Place repeatable marks near the eyes and side of the face.
3. Choose the measurement type. Use incident illuminance in lux for light reaching the face; use a reflected-light meter for light returned by a surface. Log them separately.
4. Switch off fill and any controllable ambient light. Hold the incident sensor at the face point facing the key and record it; repeat from the same point facing the fill.
5. For reflected measurement, keep meter position, surface and angle fixed. Read the key-lit and fill-lit sides separately and identify the skin area or grey card used.
6. Calculate linear ratio R = bright reading ÷ shadow reading and stop difference = log₂R. Thus 2:1 is one stop, 4:1 is two stops and 8:1 is three stops.
7. When moving a fixture, use E ∝ 1/d² for an ideal point source: doubling distance gives about one quarter of the illuminance. Calculate a target distance, move the lamp and remeasure; trust remeasurement over the formula for soft light.
8. Capture the complete action. Check eye whites, nostrils, hair, wardrobe and background, not only the face value. Play continuously at the intended size and log fixture positions, distances, readings and the reason for each change.

### Why Incident and Reflected Light Cannot Be Mixed

Incident illuminance describes light arriving at the point. Reflected luminance describes light returned by a surface and also depends on skin tone, makeup, angle and texture. White card and dark fabric will not return the same luminance under one lamp. Every record needs units, point, direction and switching state; otherwise "key 500, fill 250" is ambiguous.

### Protect Information Before Contrast

If the shadow-side eyes or hand action disappear, reduce the ratio or add reflected fill. If the key-side eye whites clip, lower the key, control spill or change its relative angle instead of merely lowering fill. Ratio is a diagnostic, not the only target.

## Worked example

Conditions: this is a teaching calculation, not an equipment measurement. Two fixtures are treated as point sources with equal rated output. The key is 1.50 m from the face point and aimed at it. Surface reflectance, background light and actual fixture distribution are excluded.

| Step | Calculation or action | Result |
|---|---|---|
| 1 | Assume each fixture produces 1000 lux at 1.00 m | A calculation assumption, not a fixture specification |
| 2 | Key at 1.50 m: Ekey = 1000 ÷ 1.50² | About 444.4 lux |
| 3 | For 2:1, fill distance d = 1.50 × √2 | About 2.12 m |
| 4 | Fill: 1000 ÷ 2.12² ≈ 222.4 lux; R ≈ 2.00 | Incident ratio about 2:1, a one-stop difference |
| 5 | Move fill to 3.00 m: 1000 ÷ 3.00² ≈ 111.1 lux | Incident ratio about 4:1, a two-stop difference |
| 6 | Read key-lit and fill-lit sides with a reflected meter at one face point, then capture a test | The reflected ratio may differ and must be logged separately |
| 7 | Playback loses the shadow-side eye, so keep the key and return fill to about 2.12 m | Adopt incident 2:1 as a start, subject to image review |

The working decision is a fill distance of about 2.12 m, not a promised mood. With a large soft source the distance formula gives only a rough direction and must be replaced by readings. A tighter shot, head turn or brighter background also requires a fresh measurement and test take.

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Shadow detail disappears | Raise fill or move it closer | Lower key output | Eyes and action read at target size |
| Key-side eye whites clip | Lower key, soften it or change its angle | Reduce fill and reset exposure | Scope and playback show no sustained clipping |
| Incident ratio is right but reflected ratio differs | Check surface, angle and point | Add reflected fill and measure again | Both record types are complete |
| Only one fixture is available | Add a white card or use a black flag | Change subject-to-background distance | Shadow is controlled rather than accidental |
| Window light varies | Log time and run repeated tests | Add a controlled lamp or pause | Readings across one action are similar |
| Background pulls attention | Adjust subject-to-background light ratio first | Change background or camera position | The intended information attracts first attention |
| Working distance is unavailable | Reposition fixtures or control spill | Reduce output and rebuild the baseline | Talent and traffic paths remain safe |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Equal-output fixtures produce 4:1 | Their distances differ, and illuminance falls with distance² | Record distance and recalculate; output is not a reading |
| Doubling fill distance only darkens one stop | Distance was treated as linear | Use E₂ = E₁ × (d₁/d₂)², then verify |
| The ratio stops explaining results after a wardrobe change | Incident ratio was mistaken for reflected ratio | Log surface-dependent reflected measurements and retest |
| Switching off key barely changes the fill reading | Meter position or ambient light was not isolated | Fix the point and switch off or block other sources |
| Both sides are bright but the face is flat | Fill direction erased the key's shadow | Narrow fill or move it closer to the key axis |
| The monitor looks fine but the recording is milky | Monitoring LUT, exposure or display differs from the recording | Remove unintended monitoring transforms and review the original |
| Distance predictions fail with a large soft source | It is not a point source and distance may be measured from the wrong plane | Adjust by actual readings instead of forcing the formula |

## Acceptance checklist

- [ ] The shot task names information to reveal and shadow to retain.
- [ ] Subject, meter point, camera, exposure and frame are fixed or logged.
- [ ] Incident lux and reflected luminance are recorded separately with units, position and direction.
- [ ] Key and fill are measured independently; linear ratio and stop difference are correct.
- [ ] Inverse-square use identifies point-source assumptions and distinguishes estimates from readings.
- [ ] Test takes check eye whites, shadow-side eyes, hands, wardrobe and background.
- [ ] Continuous playback at target size remains readable and serves the task.
- [ ] Final positions, distances, change reasons and retest conditions are logged.

## Reusable output

Download the [lighting-ratio record template](../../../assets/templates/ratio-record.en.md) and record measurement type, point, distance, readings and the final decision for every setup. A table containing numbers without conditions is not a usable handoff to lighting or camera.

## Limits

- Inverse-square applies to ideal point sources. Large LEDs, softboxes, reflectors and window light need measurement; the formula is only an estimate.
- Reflected luminance depends on surface colour, texture, angle and makeup; incident and reflected ratios are not interchangeable.
- Every value here is a teaching assumption, not a measurement of a named fixture, meter or camera.
- Final acceptance uses recorded material at the intended display size, exposure requirements and director approval; ratio does not guarantee mood, texture or taste.



<figure class="article-photo" data-media-id="photo-shoot-dolly-1953-track" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-dolly-1953-track-400.webp 640w, /assets/media/derived/photo-shoot-dolly-1953-track-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-dolly-1953-track-800.webp" alt="Licensed stock context photo related to Lighting Ratio: Measure the Relationship Before You Shoot (not a test of this page)" width="1280" height="791" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Lighting Ratio: Measure the Relationship Before You Shoot. <span class="media-credit">Photo: Supportstorm · Public Domain · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-holo-camera-rig-nara-17475298" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-holo-camera-rig-nara-17475298-400.webp 640w, /assets/media/derived/photo-shoot-holo-camera-rig-nara-17475298-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-holo-camera-rig-nara-17475298-800.webp" alt="Licensed stock context photo related to Lighting Ratio: Measure the Relationship Before You Shoot (not a test of this page)" width="1280" height="1002" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Lighting Ratio: Measure the Relationship Before You Shoot. <span class="media-credit">Photo: Hank Seidel · Public Domain · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S124] [Aputure: Aputure Manuals](https://aputure.com/en-US/pages/downloads). Official entry registered on 2026-12-16. Checks Checks LED power, dimming and modifiers; it does not replace a field test, and current specs or terms on the official site prevail. · No public snapshot (checked 2026-12-16)
- [S127] [Tiffen: Tiffen](https://www.tiffen.com/). Official entry registered on 2026-12-16. Checks Checks photographic filter types and factors; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S112] [OSHA: Electrical Safety](https://www.osha.gov/electrical). Official entry registered on 2026-12-16. Checks Checks electrical connection, grounding and shock protection; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20260917211046/https://www.osha.gov/electrical)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->
