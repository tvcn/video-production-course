---
id: tools.capability.field-monitor.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.field-monitor
translation_status: reviewed
title: 'Field Monitor: Brightness, Scopes, LUT'
summary: A field monitor needs brightness, scopes, and LUT support; a pretty screen
  does not mean correct footage.
slug: field-monitor
aliases:
- field-monitor
canonical_site: tools
canonical_path: /en/article/field-monitor/
status: published
diagram: /images/diagrams/en/field-monitor.svg
diagram_alt: 'Structure diagram for Field Monitor: Brightness, Scopes, LUT.'
diagram_caption: 'Watch "whether 800 nits outdoors is readable" and "whether the grey card waveform matches skin"; judge whether this screen can be trusted for exposure decisions.'
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.capability.field-recorder, tools.workflow.first-shoot-day, shoot.camera.composition]
source_kind: experience
content_type: practical-guide
---
<p>If the delivery only needs the camera screen, do not add a monitor for "professional look." It adds weight, cables and another power failure point. This page turns "does the screen look right" into three checkable things: standard brightness, the waveform, and a monitoring LUT.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="field-monitor-core">
  <img src="/images/diagrams/en/field-monitor.svg" alt="Structure diagram for Field Monitor: Brightness, Scopes, LUT.">
  <figcaption>Watch "whether 800 nits outdoors is readable" and "whether the grey card waveform matches skin"; judge whether this screen can be trusted for exposure decisions.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="buy-monitor-hdr-core">
  <img src="/images/diagrams/en/buy-monitor-hdr.svg" width="1280" height="720" alt="Comparison diagram of Field Monitor: Brightness, Scopes, LUT and Buying an HDR Monitor: Verify Five Separate Jobs.">
  <figcaption>Compare <a href="https://tools.tvcn.org/en/article/buy-monitor-hdr/">Buying an HDR Monitor: Verify Five Separate Jobs</a>: check whether Peak brightness cannot replace purpose, then verify A field monitor needs brightness, scopes, and LUT support here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<!-- DEEP_DIVE_START -->

## Start with the answer

Task: calibrate the monitor until 5% and 10% black are distinct, shoot a grey card, check skin against the waveform, then decide whether this screen can drive exposure.

Conclusion: a field monitor is about brightness, scopes and LUT first — a pretty screen does not mean correct footage. If brightness is off, you are grading the monitor not the image; without a waveform, brightness and colour both lie; a monitoring LUT is for style only, never for exposure. When they disagree, trust the waveform, not your eye.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Outdoor readability and standard brightness | Set 500–1000 nits on site; use a built-in grayscale to see if 5% and 10% black separate | A comfort-tuned indoor brightness dies outdoors; still bring the hood |
| Waveform and false colour available | Open waveform / zebra / false colour and read the midtones | Judging exposure by eye alone fails when the screen dims or brightens |
| Monitoring LUT, latency and power | Can it load a LUT; HDMI/SDI delay, battery type, hot-swap | Losing monitoring is more common than losing recording; a LUT is not an exposure basis |
| Source boundary | Experience note at the end | No pricing, warranty or firmware compatibility here |

## Do this

Calibrate in this order, then shoot:

1. Brightness: with a built-in grayscale or the hood, set the monitor so 5% and 10% black are distinct; "looks comfortable" is not a standard.
2. Waveform: use it for midtones. When the monitor and the waveform disagree, trust the waveform.
3. LUT: the on-set LUT is for style, not exposure. Judge exposure on the log waveform.
4. Acceptance: play the same clip on the monitor and the computer; brightness and skin should not differ by a stop. If they do, calibrate the monitor first.

Outdoors, add one step: set 800 nits, load the LUT, shoot a grey card, and check whether the waveform and skin match the monitor.

## Worked example

Conditions: a TVCN-authored composite drill, not a client case or lab test. One outdoor session, 1 grey card; set the monitor to distinguish 5% from 10% black, check skin tone on the waveform, and trust the waveform when the three conflict.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Outdoors set brightness to 800 nits and fit 1 hood | The screen is readable and 5% vs 10% black stays distinct |
| 2 | Load 1 LUT and shoot 1 grey card | The card has a waveform reading at 5%, not an eyeball guess |
| 3 | Compare monitor skin tone with the waveform across 2 sources | The 2 agree in 2 checks, with no exposure set from the screen alone |
| 4 | View the same clip twice on 2 machines | Brightness and skin tone differ by under 1 stop |
| 5 | If waveform and screen keep conflicting, recalibrate brightness in 2 tests | The conflict clears after 1 test with 0 edits |

Failure contrast: if the monitor looks right in step 3 but the waveform shows skin 1 stop over, trust the waveform; recalibrate brightness in 2 tests and recheck in 2 tests, never override the waveform by changing source exposure.

Final decision: use this monitor for exposure judgement; when waveform and screen conflict, recalibrate brightness first and accept only agreement within 1 stop in 2 checks, without touching the source.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 5, 10, 1, 800, 1 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| The screen is unreadable outdoors and detail is lost to the sun | Set 500–1000 nits and fit the hood | Move into shade, or use the camera screen as a fallback | The same grey card still shows distinct 5%/10% black in direct sun |
| The screen looks good but the waveform shows high midtones | Lower exposure by the waveform, not the screen | Turn off the LUT and judge the log image again | The waveform returns to target and skin stays in range |
| After loading a LUT, style is mistaken for exposure | Judge exposure on the log waveform; the LUT is a style preview only | Note the no-LUT baseline reading before the shoot | Exposure value is unchanged with the LUT on or off |
| Monitoring drops more often than recording | Use a monitor with reliable power and hot-swap, keep spare batteries | Cut excess cables and fall back to the camera screen | A full shoot runs without losing monitoring; batteries hot-swap |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Brightness tuned indoors is unreadable outdoors | It was calibrated for comfort, not the brightest environment | Re-calibrate outdoors until 5%/10% black separate, and fit the hood |
| The screen says exposure is fine but the footage is overexposed | Inflated monitor brightness "displayed" a brighter image | Expose by the waveform; when they disagree, trust the waveform |
| Skin looks great after a LUT but cannot be delivered | The monitoring LUT's style was treated as an exposure decision | Judge exposure on the log waveform; the LUT is a style preview only |
| Monitoring blacks out midway while recording continues | Power or cables are fault points; monitoring fails more easily than recording | Swap batteries and cables, confirm hot-swap, keep the camera screen as fallback |

## Why trust the waveform when they disagree

A monitor is a screen that lies: raise brightness and the image looks clean; lower it and the image looks rich. A waveform reads the signal itself and does not move with screen brightness. When the screen and waveform fight, the fault is almost always in monitor calibration or ambient light, not the footage. Calibrate until 5% and 10% black are distinct, then match the waveform and skin with a grey card — only then does the screen go from "pretty" to "trusted." Skip this and every eye-based exposure call is a gamble.

## When not to add a monitor

If delivery only needs the camera screen and no fine exposure judgment is involved, a monitor just adds weight, cables and a power failure point. Losing monitoring is more common than losing recording — each extra device is one more thing to maintain. One test: is a shot you missed while hauling the monitor, wiring it and swapping batteries worth more than the waveform and LUT it gave you? If so, use the camera screen with zebras and save the weight.

## Check

- [ ] At 800 nits outdoors the screen is readable and 5%/10% black are distinct
- [ ] The grey card has a waveform reading and skin matches the waveform
- [ ] Exposure is unchanged with the LUT on or off (LUT is style only)
- [ ] The same clip does not differ by a stop between monitor and computer
- [ ] A judgement is made on whether a monitor is worth bringing here (weight and failure points)

## Reusable output

<a href="../../assets/templates/field-monitor-record.en.md" download>Download the Field Monitor: Brightness, Scopes, LUT work record (Markdown)</a>

The template has a condition sheet, brightness/waveform/LUT calibration log, failure attribution and an acceptance column. Record only observable facts, not style labels.

## Limits

- This page draws on anonymous composite gear trials and on-set playbacks, not a lab test, and does not match any single model.
- No pricing, warranty, firmware compatibility or unit-level QC; check official specs, rental-house tests and return terms.
- Brightness, waveform and LUT are three independent judgements; each has its own test here and one conclusion is not transferred to another.
- Ambient light and delivery standards shift the thresholds; acceptance is always on the target project's playback and delivery standard.

## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | Input or condition (confirm by: Where to confirm) |
| Equipment and setting | Brightness: with a built-in grayscale or the hoo |
| Observed result | At 800 nits outdoors the screen is readable and 5%/10% black are distinct |
| Failure condition | the page no longer applies when conditions change or checks fail |



<figure class="article-photo" data-media-id="photo-tools-vintage-little-wonder-radio-microphone-attach-it-to" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-vintage-little-wonder-radio-microphone-attach-it-to-400.webp 640w, /assets/media/derived/photo-tools-vintage-little-wonder-radio-microphone-attach-it-to-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-vintage-little-wonder-radio-microphone-attach-it-to-800.webp" alt="Licensed stock context photo related to Field Monitor: Brightness, Scopes, LUT (not a test of this page)" width="1280" height="1025" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Field Monitor: Brightness, Scopes, LUT. <span class="media-credit">Photo: Joe Haupt from USA · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
Read [Colour Cast and Adjacent-Shot Matching](https://tvcn.org/en/article/method-color-cast/) upstream, [Waveform: Exposure You Can Measure](https://shoot.tvcn.org/en/article/waveform/) downstream and [LED Panel: CRI and Brightness](https://tools.tvcn.org/en/article/led-panel/) sideways.

## Experience note

Experience note: this page draws on anonymous composite gear trials and on-set playbacks under the listed brightness, grey card and monitoring LUT, once outdoors; it covers the selection and use limits of "Field Monitor: Brightness, Scopes, LUT", not an external laboratory test, unlisted models, unit-level QC, warranty/rental contracts or safety certification. Brightness and nits values are example criteria, not measurements.

<!-- SOURCES_END -->

