---
id: tools.tutorial.gimbal-balance.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.tutorial.gimbal-balance
translation_status: reviewed
title: 'Gimbal Balance: Five Minutes Before Power'
summary: Balance each axis with the others locked; five minutes before power saves
  half an hour on set.
slug: gimbal-balance

depth: deep
deep_minutes: 8
aliases:
- gimbal-balance
canonical_site: tools
canonical_path: /en/article/gimbal-balance/
status: published
diagram: /images/diagrams/en/gimbal-balance.svg
diagram_alt: 'Structure diagram for Gimbal Balance: Five Minutes Before Power.'
diagram_caption: Watch "Lock pan and adjust tilt." and "Lock tilt and adjust roll.";
  judge whether the spec maps to one concrete shooting problem.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.tutorial.handheld-brace, tools.capability.headphone-monitor, shoot.camera.composition]
source_kind: sourced
sources:
- S31
- S52
- S53
- S32
---
<p>Balance order: lock axes, mount camera, adjust fore-aft and left-right, check that all three axes rest at any angle. Rebalance after every lens or filter change; an unbalanced motor drains power, heats and jitters.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="gimbal-balance-core">
  <img src="/images/diagrams/en/gimbal-balance.svg" alt="Structure diagram for Gimbal Balance: Five Minutes Before Power.">
  <figcaption>Watch "Lock pan and adjust tilt." and "Lock tilt and adjust roll."; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-camera-maintenance-core">
  <img src="/images/diagrams/en/deep-camera-maintenance.svg" width="1280" height="720" alt="Comparison diagram of Gimbal Balance: Five Minutes Before Power and Gear Maintenance: Before Call, After Wrap, In Storage.">
  <figcaption>Compare <a href="https://tools.tvcn.org/en/article/deep-camera-maintenance/">Gear Maintenance: Before Call, After Wrap, In Storage</a>: check whether Three maintenance moments Structure diagram: follow the order an, then verify Balance each axis with the others locked here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task:Walk a slow circle and listen for motor noise before fast follow

Conclusion:Balance each axis with the others locked; five minutes before power saves half an hour on set.

<p><strong>Power off, balance, then mount the lens</strong></p>
<p>Walk a slow circle and listen for motor noise before fast follow.</p>

<p><strong>Balance order: lock axes, then power on</strong></p>
<p>Gimbal balance is not "turn it on and auto-calibrate." Balance mechanically first, then power. Wrong order makes the motors fight and the image shake.</p>
<ol><li>Lock tilt, roll and pan. Adjust tilt front/back first, then roll left/right, then pan.</li><li>Tilt each axis 45° by hand; the camera should stay. If it falls, move the center of gravity.</li><li>Power on and auto-calibrate. Rebalance after a lens or battery change.</li></ol>
<p>Acceptance: powered off, the camera should hold at any angle you release it. If it falls one way, do not let the motors hold it.</p>

## Conditions

<p>Balance is not a substitute for walking. The gimbal saves only part of vertical bounce; practice heel-first, soft-knee steps.</p>

## Do this

<p>Lock tilt to set roll, lock roll to set pan, and set pan last. Push the gimbal after each adjustment to check for centering.</p>

<p>Gimbal balance goes axis by axis, locking one before adjusting the next; five minutes before power-on saves half an hour on set.</p><ol><li>Lock pan and adjust tilt.</li><li>Lock tilt and adjust roll.</li><li>Finally adjust pan, nudging after each to check centering.</li></ol>

## Worked example

Conditions: a TVCN-authored composite drill, not a client case or lab test. One gimbal, all 3 axis locks and the full 3-item build: lens, matte box and cables; level each axis once at 45 degrees for 2 seconds, then listen to the motor for 10 seconds after power-on.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Cut power, lock all 3 axes and fit the full 3-item build; set tilt front/back first | Tilt holds its position when released; 0 axes swing on their own |
| 2 | Lock tilt, set roll left/right, then tilt roll by 45 degrees for 2 seconds and release | Roll returns to the same spot in 2 checks with 0 drift |
| 3 | Lock roll, set pan, then nudge each of the 3 axes once and log where it stops | All 3 axes return to center in 3 checks |
| 4 | Power on, run 1 auto-calibration and listen to the motor for 10 seconds in 2 passes | 0 continuous hum in 10 seconds; only fine corrections are audible |
| 5 | Change the lens or battery, re-level all 3 axes once, then walk 5 metres at low speed and replay in 2 passes | 0 tilt and 0 unusual motor noise in the 5-metre playback |

Failure contrast: if the motor hums continuously in step 4, step 3 left 1 axis unbalanced. Switch off and re-level that axis in 1 pass; do not repeat auto-calibration 2 times — a motor that keeps fighting the load heats up and drains the battery.

Final decision: all 3 axes hold at 45 degrees and the motor is silent for 10 seconds after power-on; only then is the gimbal ready to shoot.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 3, 3, 45, 2, 10, 1 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Balance is not a substitute for walking. | Lock pan and adjust tilt. | Lock tilt and adjust roll. | Axes are locked and adjusted in pan, tilt, roll order. |
| Do not loosen all three axes at once; everything moves and never balances | Finally adjust pan, nudging after each to check centering. | Check 1 is only staged ("Axes are locked and adjusted in pan, tilt, roll order | Each axis returns to center after a nudge without drifting. |
| Balance each axis with the others locked; | Walk a slow circle and listen for motor noise before fast follow | Do not loosen all three axes at once; everything moves and never balances | Balance completes before power-on and motors do not constantly correct. |

## Failure and fix

<p>Do not loosen all three axes at once; everything moves and never balances.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("Axes are locked and adjusted in pan, tilt, roll order"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("Each axis returns to center after a nudge without drifting"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not loosen all three axes at once; everything moves and never balances.</li></ul>

## Reusable output

<a href="../../assets/templates/gimbal-balance-record.en.md" download>Download the Gimbal Balance: Five Minutes Before Power work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Axes are locked and adjusted in pan, tilt, roll order.</li><li><strong>2.</strong> Each axis returns to center after a nudge without drifting.</li><li><strong>3.</strong> Balance completes before power-on and motors do not constantly correct.</li></ul>

<ul><li>Axes are locked and adjusted in pan, tilt, roll order.</li><li>Each axis returns to center after a nudge without drifting.</li><li>Balance completes before power-on and motors do not constantly correct.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Run a 60-second test with the gear you already own, measuring only "Lock pan and adjust tilt.". Record two numbers: what you need and what the gear actually gives.</p>

<!-- DEEP_DIVE_START -->
<section class="editorial-depth">
<h2>Deep dive: balancing is about centre of gravity, not "level"</h2>
<p><strong>About 5 minutes.</strong> The three motors cancel shake; they do not hold the camera up. The goal of balancing is that the camera does not fall in any direction when the power is off and your hand is away. If the centre is off, the motors fight gravity, the image shakes, the head heats and the battery drains.</p>
<h2>Three axes, three centres</h2>
<p><strong>Pitch:</strong> front-to-back. A heavier or further-forward lens makes the camera nod; move the plate until it stays put when you let go.</p>
<p><strong>Roll:</strong> left-to-right. Battery, monitor and follow-focus all shift the side-to-side centre; check both sides, not one.</p>
<p><strong>Yaw:</strong> up-down. The arm height sets the inverted-pendulum balance; too low is top-heavy, too high is bottom-heavy.</p>
<h2>Two conditions, two methods</h2>
<p><strong>Light body + small lens (<1.5 kg):</strong> pitch first, roll second, yaw last; raise motor strength gradually, never start at maximum.</p>
<p><strong>Heavy body + long lens (>2.5 kg):</strong> confirm the payload limit, support the lens, then run a 30-second power-off test to see whether it slowly tips.</p>
<h2>Failure table</h2>
<table class="spec-table col-3"><thead><tr><th>Failure</th><th>Why it happens</th><th>Fix first</th></tr></thead><tbody><tr><td>Still shaky after balancing</td><td>Motor strength too low, or the centre never actually zeroed</td><td>Let go, see which way it drifts, return to that axis</td></tr><tr><td>Hot within a minute</td><td>Off-centre camera; motors fight gravity</td><td>Balance with power off, then power on</td></tr><tr><td>Pitch nods</td><td>Lens forward, plate too far back</td><td>Move the plate 5–10 mm forward and lock it</td></tr><tr><td>Yaw drifts</td><td>Wrong arm height, or cable pull</td><td>Set arm height, dress cables, run a 360° test</td></tr></tbody></table>
<h2>Ten checks</h2>
<ol><li>With power off, the camera does not fall in pitch, roll or yaw.</li><li>Let go for three seconds; the frame does not drift to either side.</li><li>The plate is locked and the lens is supported.</li><li>Battery, monitor and cables are mounted before balancing.</li><li>Motor strength starts low; it does not lock at power-on.</li><li>A 360° yaw turn does not pull or snag a cable.</li><li>Thirty seconds of shooting needs no hand support and shows no low-frequency swing.</li><li>A lens change triggers a fresh balance, not the old settings.</li><li>You know the payload limit and do not exceed it.</li><li>Motor strength is zeroed before packing, so it does not heat in transit.</li></ol>
<h2>Alternative</h2>
<p>If it still shakes after balancing, do not keep raising motor strength. Use a lighter lens, add counterweight or switch to a shoulder rig. If the only option is handheld, turning the stabiliser off can be more reliable than half-stabilised footage. A gimbal is not a permit; it solves one kind of shake.</p>
</section>
<!-- DEEP_DIVE_END -->



<figure class="article-photo" data-media-id="photo-tools-lens-camera-industar-26-m" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-lens-camera-industar-26-m-400.webp 640w, /assets/media/derived/photo-tools-lens-camera-industar-26-m-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-lens-camera-industar-26-m-800.webp" alt="Licensed stock context photo related to Gimbal Balance: Five Minutes Before Power (not a test of this page)" width="1280" height="1047" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Gimbal Balance: Five Minutes Before Power. <span class="media-credit">Photo: Dmitry Makeev · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-rode-wireless-go-ii-microphone" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-rode-wireless-go-ii-microphone-400.webp 640w, /assets/media/derived/photo-tools-rode-wireless-go-ii-microphone-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-rode-wireless-go-ii-microphone-800.webp" alt="Licensed stock context photo related to Gimbal Balance: Five Minutes Before Power (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Gimbal Balance: Five Minutes Before Power. <span class="media-credit">Photo: -stk · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Documentary case: ninety minutes that cannot be repeated](https://tvcn.org/en/article/case-documentary-composite/) upstream, [Stabilizer: Walk Like You Mean It](https://shoot.tvcn.org/en/article/stabilizer/) downstream and [Exposure Check: Waveform, Zebra, False Color](https://tools.tvcn.org/en/article/exposure-check/) sideways.

## References and further reading

- [S31] [ARRI: Cine Systems](https://www.arri.com/en/cine-systems) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Power off, balance, then mount the lens" section against ARRI camera, lens and lighting documentation, not a general shooting tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261026115840/https://www.arri.com/en/cine-systems)
- [S52] [ARRI: ALEXA 35](https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Limits" section against ALEXA 35 official specs, not independent testing; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260514141416/https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35)
- [S53] [Sony: FX6](https://pro.sony/ue_US/products/handheld-camcorders/ilme-fx6v) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Balance order: lock axes, then power on" section against FX6 official specs, not independent testing; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · No public snapshot (checked 2026-12-16)
<!-- SOURCES_END -->

