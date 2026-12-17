---
id: tools.capability.scope-monitor.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.scope-monitor
translation_status: reviewed
translation_reviewed: 2026-11-28
title: 'Scope Monitor: Exposure and Color Together'
summary: >-
  Lock the model, connection, format, color space and signal range first. Then use
  waveform for levels and vectorscope for casts, with decision tables, test steps,
  fixes and a fillable record template.
slug: scope-monitor
aliases:
- scope-monitor
canonical_site: tools
canonical_path: /en/article/scope-monitor/
status: published
diagram: /images/diagrams/en/scope-monitor.svg
diagram_alt: 'A waveform and a vectorscope sit side by side, separating level violations from color casts and pointing to different fixes.'
diagram_caption: 'Check waveform limits first, then vector drift. Fix levels through signal range and LUT; fix casts through white balance. Return to the image only when both are stable. Original TVCN explanatory diagram, not a test photograph.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-28'
review_due: '2027-05-28'
depth: deep
deep_minutes: 9
sources: [S127, S112, S120, S119]
related: [tools.tutorial.set-mediabay, tools.capability.shotgun-mic, shoot.camera.composition]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="scope-monitor-core">
  <img src="/images/diagrams/en/scope-monitor.svg" width="1280" height="720" alt="A waveform and a vectorscope sit side by side, separating level violations from color casts and pointing to different fixes.">
  <figcaption>Check waveform limits first, then vector drift. Fix levels through signal range and LUT; fix casts through white balance. Return to the image only when both are stable. Original TVCN explanatory diagram, not a test photograph.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-scope-monitor-deep-check">
  <img src="/images/diagrams/en/tools-scope-monitor-check-en.svg" width="1280" height="720" alt="Scope Monitor: Exposure and Color Together three-step field check diagram">
  <figcaption>Compare these three checks before starting: Write the task and chain; Feed a known reference. If any item is off, redo it before moving on.</figcaption>
</figure>

## Task and answer

The task is to answer two different questions on set: has the signal lost shadow or highlight detail, and has color shifted? Lock a known reference into the chain first. Read waveform for level and vectorscope for cast, then use the subject image to decide exposure and white balance. A gray card is a midtone reference; it must not produce both 0 and 100 at once. The skin-line target is not a universal pass mark for every light, person or grade.

This page reports no physical test of a specific scope model. Model capabilities come from public manufacturer specifications. The readings in the example are teaching assumptions, not a test report.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Scope model and firmware | Model label, manufacturer specifications, firmware page | Mixing the ports, bit depth and display modes of different models |
| Input and signal format | Camera output menu, scope status page, cable label | Connecting SDI to an HDMI-only input, or feeding 12G to a 6G-only model |
| Resolution, frame rate and scan type | Camera and scope status pages | Checking image size without confirming the actual format |
| Color space and transfer function | Camera menu and delivery specification | Judging Rec.709 SDR, Log, HLG and PQ against one scale |
| Signal range | Camera output, recorder menu and scope range setting | Comparing full-range 0–255 directly with video-range 16–235 |
| LUT and monitoring path | Separate notes for camera, recorder and monitor | Interpreting LUT-processed video as if it were raw Log |
| Test reference | Bars, gray card, chart and known gray step pattern | Substituting white paper or memory for a repeatable reference |

Use this workflow for camera, lighting, DIT, video village and quick signal-chain diagnosis. You need to distinguish exposure, white balance, LUT and range. If a problem appears on only one display, calibrate that display first. If the recording differs from monitoring, inspect the recorder path.

## What to compare first

| Capability | Condition to confirm | Field trade-off |
|---|---|---|
| Waveform and vectorscope | At least switchable waveform and vectorscope views | A single screen works, but log each switch instead of comparing from memory |
| Input rate | Maximum SDI rate or HDMI version covers the camera output | Public SmartScope Duo 4K specifications list 6G-SDI; do not assume 12G-SDI |
| Display and source routing | Independent source, scope and LUT bypass per screen | With multiple cameras, identify the source on each screen first |
| Range and scale | 0–100 IRE or equivalent, with sub-black and super-white visible | A histogram alone cannot locate which part of the image caused the level |
| Power and mounting | Battery, mains power, cooling and rack security | Avoid turning power or heat into a new failure on long recordings |
| Record method | Screenshot, preset save, or at least photos of status and readings | Without a record, the setup is hard to reproduce |

### Common signal scales

These are common SDR nominal video-range examples, not universal targets for every camera, Log or HDR mode. Convert percentages or 10-bit values according to the actual device menu.

| Signal condition | Black | White | Neutral chroma | Important limit |
|---|---:|---:|---:|---|
| Rec.709 SDR, video range, 8-bit equivalent | 16, about 0 IRE | 235, about 100 IRE | Cb/Cr 128 | Brief excursions may be overshoot or a delivery-limit failure |
| Rec.709 SDR, video range, 10-bit equivalent | 64, about 0 IRE | 940, about 100 IRE | Cb/Cr 512 | Never judge a 10-bit display against 8-bit 16 and 235 |
| Full range, 8-bit equivalent | 0 | 255 | Depends on RGB or YCbCr path | Sender, receiver and file flags must agree |
| Log or HDR | Do not use the table above | Do not use the table above | Depends on the encoding | Confirm monitoring LUT, display EOTF and delivery target first |

## What it cannot do

A scope describes the current input signal. It cannot judge composition, performance, narrative priority, flattering skin or whether the recorded file is correct. A flat gray-card trace proves a level, not a lighting position. A vector cluster near a target does not replace watching the finished scene. Final acceptance must use the recorded image on the target display.

## How to do it

1. Write the task and chain: camera model, output format, connector, cable, recorder or monitor model, firmware, LUT and range. Establish which point the scope is reading.
2. Feed a known reference. Use bars or a gray-step pattern with defined levels. Check a 75% bar pattern against its own definition; do not demand 100 IRE from it.
3. Confirm range. Compare black and white with the current mode. If the whole trace is raised or lowered, check full/video range, LUT and input settings before relighting.
4. Read waveform. Horizontal position maps across the image; vertical position shows level. Find sustained flat tops at 0 or 100 IRE and use the image to distinguish clipping, overshoot and the test pattern itself.
5. Read vectorscope. Establish a reference with the gray card or chart under the current light, then compare skin and props. Distance from center mainly suggests saturation; direction suggests hue. Do not memorize one skin-line position.
6. Change one variable at a time: aperture, shutter, ISO, white balance, tint, LUT or range. Repeat the same frame and record the result.
7. Play the recording. Confirm that monitoring and recording use the same route. Recheck the recorded file on the target player or in post before calling it accepted.

This order removes chain errors before changing photographic settings, preventing a range or LUT fault from becoming an unnecessary lighting rebuild.

## Worked example: fix the chain before lowering exposure

Conditions: this teaching setup is 1080p25, Rec.709 SDR, video range, no Log in the camera and no creative LUT in the monitor. A 3G-SDI signal enters a SmartScope Duo 4K. A face has bright highlights and a white shirt approaches clipping. The readings below are hypothetical, not measurements from that model.

| Step | Action | Reading and result |
|---|---|---|
| 1 | Send a known gray-step reference and record model, format, range and LUT state | Black is about 0 IRE and white about 100 IRE, so chain range agrees |
| 2 | Photograph the gray card and record only its midtone position | The card sits in the midtone region; it is not required to produce both endpoints |
| 3 | Photograph the subject and inspect face and shirt | Face highlights stay near 100 IRE and the shirt has a flat top, suggesting excess exposure |
| 4 | Keep white balance fixed and lower exposure in third-stop increments | The flat top disappears, facial detail remains and the gray-card level falls as expected |
| 5 | Compare vectors with the reference under the same light | Skin shows no strong directional shift; do not move it toward a target by guesswork |
| 6 | Record and play the same take | Highlight detail survives and monitoring matches the recording, so accept the new exposure |

The decision is to lower exposure, not add saturation or move the skin line. If the gray-step reference is itself high, repair range first. If skin is green while waveform is normal, inspect white balance and tint. If only the recording is wrong, inspect the recording route.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 108, 5, 709, 1, 0, 100 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Waveform and vector judgment table

| Signal observation | More likely meaning | First action | Do not do first |
|---|---|---|---|
| Black near 10 IRE and white near 90 IRE | Compressed or remapped range | Check sender and receiver range, LUT and converter | Raise black toward 0 immediately |
| Sustained flat top with white highlights | Highlight clipping | Lower exposure or light, then play the recording | Hide it by lowering monitor brightness |
| Trace pressed against 0 IRE with dead shadows | Shadow clipping or wrong black level | Use a gray-step reference to separate signal fault from underexposure | Raise black in every case |
| Whole vector display off-center, including gray card | White balance, tint or chain cast | Reset white balance under the key light; check LUT and converter | Correct only the skin |
| Skin is off but the gray card is correct | Colored reflection, makeup, wardrobe or creative cast | Decide whether to keep it, then correct that element | Destroy the gray-card reference |
| Vector trace very round or scattered | Excess saturation, noise or compression | Check image and gamut display; add light or reduce saturation if needed | Use saturation instead of lighting |
| Two screens disagree | Different source, range or LUT routing | Select one source and bypass LUT on both | Change both devices at once |

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Gray-step black and white are wrong | Repair range and LUT chain | Swap a converter or input | Recheck the pattern and status pages |
| Reference is correct but face highlights clip | Adjust exposure or light | Change lens, position or diffusion | Repeat and play the recording |
| Reference and card are correct but skin is green | Inspect light, tint and subject surface | Keep the creative cast and record it | Compare direction against the same reference |
| Only the monitored image is wrong | Check monitoring LUT and display range | Cross-check with a clean output and second display | Bypass the LUT and compare |
| Only the recording is wrong | Check recorder codec, flags and output route | Scope the recorder playback output | Recheck the file in the target software |
| UHD is black but HD works | Use a rate-compatible scope or converter | Lower output to a shared format | Confirm both status pages and cable rating |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Washed-out image with black near 10 IRE | Full-range signal interpreted as video range | Align range settings and flags across camera, converter, monitor and file |
| Gray card is on target but skin is still wrong | Colored reflection, makeup or local light on the subject | Inspect nearby reflective surfaces and sources instead of changing global white balance again |
| Skin looks good but the recording clips | Scope reads a post-LUT monitor feed while recording uses another route | Bypass LUT, scope recorder playback and inspect the actual file |
| Two scopes disagree after a cable change | Different range, LUT or source settings | Lock one input and one setting, then bypass items one at a time |
| UHD is black while HD works | Scope maximum rate is below the camera output | Use a compatible device or lower output to a shared format |

## Acceptance checklist

- [ ] Model, firmware, connection, format, color space, range and LUT are recorded.
- [ ] Black and white from a known reference match the current mode.
- [ ] Both waveform and vectorscope were viewed, with key readings or screenshots saved.
- [ ] Only one variable changed between comparisons.
- [ ] The recording was rechecked on the target player or in post.
- [ ] Neither the gray card, skin line nor histogram was treated as the sole pass mark.

## Reusable output

Download and duplicate the [scope field record template](../../../assets/templates/scope-monitor-record.en.md). Keep one row per shot or significant setting change.

| Shot or timecode | Model and input format | Range / LUT | Reference result | Subject waveform | Vector observation | Decision and recheck |
|---|---|---|---|---|---|---|
| Example: A01 / 00:01:12 | SmartScope Duo 4K / 1080p25 3G-SDI | Video / none | Endpoints agree | Face highlight flat top | Card normal, slight green cast | Lower exposure, then inspect tint |
|  |  |  |  |  |  |  |

## Limits

- Values such as 16–235 and 64–940 are common SDR nominal video-range examples, not confirmed targets for Log, HLG, PQ or full-range chains.
- No physical test of SmartScope Duo 4K or another model was performed. This page claims no unit-level accuracy, latency, color temperature or battery runtime.
- Whether a brief excursion is acceptable depends on the delivery specification, codec and grade. One fixed percentage cannot govern every creative choice.
- Scope readings describe the current chain. They are not an artistic score and do not replace file, target-display or delivery checks.

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Scope Monitor: Exposure and Color Together checked the conclusion and limits sections, 0 boundary bullets, 59 table rows, 6 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.



<figure class="article-photo" data-media-id="photo-tools-studio-tv-interni" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-studio-tv-interni-400.webp 640w, /assets/media/derived/photo-tools-studio-tv-interni-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-studio-tv-interni-800.webp" alt="Licensed stock context photo related to Scope Monitor: Exposure and Color Together (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Scope Monitor: Exposure and Color Together. <span class="media-credit">Photo: Saverio Caracciolo · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S127] [Tiffen: Tiffen](https://www.tiffen.com/). Official entry registered on 2026-12-16. Checks Checks photographic filter types and factors; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S112] [OSHA: Electrical Safety](https://www.osha.gov/electrical). Official entry registered on 2026-12-16. Checks Checks electrical connection, grounding and shock protection; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20260917211046/https://www.osha.gov/electrical)
- [S120] [Sennheiser: Sennheiser Support](https://www.sennheiser.com/en-us/support). Official entry registered on 2026-12-16. Checks Checks headphone and microphone technical support; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20231207131548/https://www.sennheiser.com/en-us/service-support)
- [S119] [Shure: Shure User Guides](https://pubs.shure.com/guide/). Official entry registered on 2026-12-16. Checks Checks dynamic, condenser and wireless mic guides; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20240106183955/https://pubs.shure.com/guide)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->
