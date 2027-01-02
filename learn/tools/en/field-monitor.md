---
id: tools.capability.field-monitor.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.field-monitor
translation_status: ai_edited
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
diagram_caption: 'This figure maps Field Monitor: Brightness, Scopes, LUT in order — Brightness: with a built-in grayscale or the hood, set the monitor so 5% and 10% black are distinct; ''looks comfortable'' is not a standard; then Waveform: use it for midtones. When the monitor and the waveform disagree, trust the waveform.'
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
formats: []
stages: ["generation"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<p>If the delivery only needs the camera screen, do not add a monitor for "professional look." It adds weight, cables and another power failure point. This page turns "does the screen look right" into three checkable things: standard brightness, the waveform, and a monitoring LUT.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="field-monitor-core">
 <img src="/images/diagrams/en/field-monitor.svg" alt="Structure diagram for Field Monitor: Brightness, Scopes, LUT.">
 <figcaption>This figure maps Field Monitor: Brightness, Scopes, LUT in order — Brightness: with a built-in grayscale or the hood, set the monitor so 5% and 10% black are distinct; 'looks comfortable' is not a standard; then Waveform: use it for midtones. When the monitor and the waveform disagree, trust the waveform.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="buy-monitor-hdr-core">
 <img src="/images/diagrams/en/buy-monitor-hdr.svg" width="1280" height="720" alt="Comparison diagram of Field Monitor: Brightness, Scopes, LUT and Buying an HDR Monitor: Verify Five Separate Jobs.">
 <figcaption>Compare <a href="https://learn.tvcn.org/en/article/buy-monitor-hdr/">Buying an HDR Monitor: Verify Five Separate Jobs</a>: check whether Peak brightness cannot replace purpose, then verify A field monitor needs brightness, scopes, and LUT support here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## What to check first
<p><strong>a field monitor is about brightness, scopes and LUT first — a pretty screen does not mean correct footage. If brightness is off, you are grading the monitor not the image; without a waveform, brightness and colour both lie; a monitoring LUT is for style only, never for exposure. When they disagree, trust the waveform, not your eye.</strong></p>
<p>calibrate the monitor until 5% and 10% black are distinct, shoot a grey card, check skin against the waveform, then decide whether this screen can drive exposure.</p>

## Scope and limits

<ul><li>A comfort-tuned indoor brightness dies outdoors; still bring the hood</li><li>Judging exposure by eye alone fails when the screen dims or brightens</li><li>Losing monitoring is more common than losing recording; a LUT is not an exposure basis</li><li>No pricing, warranty or firmware compatibility here</li></ul>

## How to do it

<ol><li>Brightness: with a built-in grayscale or the hood, set the monitor so 5% and 10% black are distinct; "looks comfortable" is not a standard.</li><li>Waveform: use it for midtones. When the monitor and the waveform disagree, trust the waveform.</li><li>LUT: the on-set LUT is for style, not exposure. Judge exposure on the log waveform.</li><li>Acceptance: play the same clip on the monitor and the computer; brightness and skin should not differ by a stop. If they do, calibrate the monitor first.</li></ol>

## Worked example

Set-up: One outdoor session, 1 grey card; set the monitor to distinguish 5% from 10% black, check skin tone on the waveform, and trust the waveform when the three conflict.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Outdoors set brightness to 800 nits and fit 1 hood | The screen is readable and 5% vs 10% black stays distinct |
| 2 | Load 1 LUT and shoot 1 grey card | The card has a waveform reading at 5%, not an eyeball guess |
| 3 | Compare monitor skin tone with the waveform across 2 sources | The 2 agree in 2 checks, with no exposure set from the screen alone |
| 4 | View the same clip twice on 2 machines | Brightness and skin tone differ by under 1 stop |
| 5 | If waveform and screen keep conflicting, recalibrate brightness in 2 tests | The conflict clears after 1 test with 0 edits |

What goes wrong: if the monitor looks right in step 3 but the waveform shows skin 1 stop over, trust the waveform; recalibrate brightness in 2 tests and recheck in 2 tests, never override the waveform by changing source exposure.

Final decision: use this monitor for exposure judgement; when waveform and screen conflict, recalibrate brightness first and accept only agreement within 1 stop in 2 checks, without touching the source.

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

<ul><li>At 800 nits outdoors the screen is readable and 5%/10% black are distinct</li><li>The grey card has a waveform reading and skin matches the waveform</li><li>Exposure is unchanged with the LUT on or off (LUT is style only)</li><li>The same clip does not differ by a stop between monitor and computer</li><li>A judgement is made on whether a monitor is worth bringing here (weight and failure points)</li></ul>

## Reusable output

<a href="../../assets/templates/field-monitor-record.en.md" download>Download the Field Monitor: Brightness, Scopes, LUT work record (Markdown)</a>

The template has a condition sheet, brightness/waveform/LUT calibration log, failure attribution and an acceptance column. Record only observable facts, not style labels.

## Limits

- No pricing, warranty, firmware compatibility or unit-level QC; check official specs, rental-house tests and return terms.
- Brightness, waveform and LUT are three independent judgements; each has its own test here and one conclusion is not transferred to another.
- Ambient light and delivery standards shift the thresholds; acceptance is always on the target project's playback and delivery standard.

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, tool specs, prices, regional availability and software versions change over time, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
