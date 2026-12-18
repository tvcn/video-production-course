---
id: tools.capability.gimbal.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.gimbal
translation_status: reviewed
title: 'Gimbal: Balance Before Power'
summary: Balance the gimbal before powering up; motors fighting imbalance cause shake
  and battery drain.
slug: gimbal
aliases:
- gimbal
canonical_site: tools
canonical_path: /en/article/gimbal/
status: published
diagram: /images/diagrams/en/gimbal.svg
diagram_alt: 'Structure diagram for Gimbal: Balance Before Power.'
diagram_caption: Watch "Balance all three axes and listen for motor" and "Walk a ten-meter
  straight line."; judge whether the spec maps to one concrete shooting problem.
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.tutorial.gimbal-balance, tools.tutorial.handheld-brace, shoot.camera.composition]
source_kind: experience
content_type: practical-guide
---
<p>Balance the gimbal before powering up; motors fighting imbalance cause shake and battery drain. A gimbal is not there to "cancel out" an unbalanced rig — the harder the motors work, the shakier the image and the faster the battery dies. This page checks "balanced" and "walk" separately, by listening to the motors at power-on and walking ten metres.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="gimbal-core">
  <img src="/images/diagrams/en/gimbal.svg" alt="Structure diagram for Gimbal: Balance Before Power.">
  <figcaption>Watch "Balance all three axes and listen for motor" and "Walk a ten-meter straight line."; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-camera-maintenance-core">
  <img src="/images/diagrams/en/deep-camera-maintenance.svg" width="1280" height="720" alt="Comparison diagram of Gimbal: Balance Before Power and Gear Maintenance: Before Call, After Wrap, In Storage.">
  <figcaption>Compare <a href="https://tools.tvcn.org/en/article/deep-camera-maintenance/">Gear Maintenance: Before Call, After Wrap, In Storage</a>: check whether Three maintenance moments Structure diagram: follow the order an, then verify Balance the gimbal before powering up here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<!-- DEEP_DIVE_START -->

## Start with the answer

Task: use a motor-listening check at power-on and a ten-metre walk to judge whether this gimbal is balanced and whether your walk produces a steady frame.

Conclusion: balance all three axes before powering up. If the motors hum continuously at power-on, they are fighting an imbalance — the image will shake more and the battery will drain; power down and rebalance. Once balanced, walk ten metres in a straight line and play back for vertical bounce. Bounce is a walking problem, not a machine problem; fix the two separately.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| A steady frame while moving | Whether the scene needs walking shots | For locked-off shots, long lenses or repeatable motion, use a tripod and slider; do not trade "can walk" for "can hold" |
| Whether all three axes are balanced | Whether motors hum continuously at power-on | Letting motors correct imbalance makes the image shakier, not steadier |
| Walk and centre of gravity | Ten-metre straight walk, played back for bounce | Off-centre rig or a hurried gait makes the frame bob with each step |
| Source boundary | Experience note at the foot of the page | This page does not cover a specific model's price, firmware compatibility or unit-level QC |

## Do this

1. Calculate payload with the full rig — lens, matte box, cables; a payload rating is not a promise of balance — then balance all three axes.
2. Power on and listen: a continuous hum means it is not balanced; power down and rebalance until the motors are quiet.
3. Walk ten metres in a straight line at even pace and play back for vertical bounce.
4. Keep one clip from before balancing and one after, for comparison.

## Worked example

Conditions: a TVCN-authored composite drill, not a client case or lab test. 1 gimbal with the full camera build; level 3 axes, walk 10 metres in a straight line and play back; fix balance and footwork as 2 separate things.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Count 3 items, lens, matte box and cables, into the load and level all 3 axes in 2 passes | 0 axes drift to a side when released |
| 2 | Switch on and listen to the motor for 10 seconds once | 0 continuous hum in 10 seconds, only fine corrections |
| 3 | Walk 10 metres in a straight line at even speed and play back once in 2 passes | 0 vertical bounce in the playback |
| 4 | Keep 1 clip before and 1 after levelling for comparison | 2 clips can be compared with a visible difference |
| 5 | If the motor hums, switch off and re-level 3 axes in 2 passes | After retuning the motor is quiet in 10 seconds and footage is steady again |

Failure contrast: if the motor hums continuously after switch-on in step 2, it is still fighting an imbalance; switch off and re-level in 2 passes, do not mistake it for footwork and practise walking for 10 minutes, which makes shake worse and drains the battery.

Final decision: passes only when the motor is quiet and 10 metres of straight walking shows 0 bounce across 2 passes; otherwise re-level first, then fix footwork, without leaning on post stabilisation.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 3, 10, 2, 1, 3 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Motors hum and heat up at power-on | Power down and rebalance all three axes | Strip the rig down to what balances | After balancing, motors are quiet and battery drains normally |
| The frame bounces on the walk | Slow the gait and absorb with slightly bent knees | Lower the centre of gravity or find flatter ground | Ten-metre walk plays back without bounce |
| Every lens change means long rebalancing | Use a rig with axis locks and a repeatable quick-release plate | Keep one lens setup | Rebalancing after a swap takes visibly less time and repeats |
| The frame chases footsteps or loses the subject | Adjust follow speed and deadband | Turn off an over-sensitive follow mode | At even pace the subject stays steady and footsteps are not tracked |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Motors hum and the battery drains fast | Three axes are not balanced; motors fight the weight | Power down and rebalance using the full rig's centre of gravity |
| The frame bobs with each step | Hurried gait or off-centre rig | Slow down, bend the knees to absorb, verify with a straight walk |
| Rebalancing is needed after every lens change | Axis locks and plate do not return repeatably | Use a lockable rig and keep a fixed lens combination |
| The frame chases footsteps or loses the person | Follow is too sensitive or too slow | Adjust follow speed and deadband; pick a suitable mode |

## When not to use a gimbal

A gimbal is good at steady frames while moving; it is poor at locked-off shots, long lenses and motion that must repeat exactly. A tripod is steadier and draws no power for a fixed shot; at long focal lengths a gimbal's tiny wobble is magnified; for retracing the same path again and again, a slider is far more repeatable than a human hand. Ask whether this scene needs to move: if the camera is locked off or only needs small adjustments, do not bring the gimbal. Do not trade "can walk" for "can hold" — there are many ways to hold steady, and the gimbal is only one of them.

## Check

- [ ] Three axes balanced; no continuous motor hum at power-on
- [ ] Ten-metre straight walk shows no vertical bounce
- [ ] One clip exists from before and after balancing, for comparison
- [ ] Payload calculated with the full rig and centre of gravity aligned
- [ ] Decided whether this scene needs a gimbal, or a tripod/slider is more suitable

## Reusable output

<a href="../../assets/templates/gimbal-record.en.md" download>Download the Gimbal: Balance Before Power work record (Markdown)</a>

The template carries payload and centre-of-gravity notes, motor state before and after balancing, a ten-metre playback column and gait notes. Record only observable facts; do not use verdicts like "steady" or "silky" that no one can check.

## Limits

- This page draws on anonymised, composite gear trials and on-set playbacks, not a laboratory test, and does not correspond to any single model.
- It does not cover a specific model's price, warranty, firmware compatibility or unit-level QC; check official specs, rental-house tests and return terms.
- The ten-metre walk and motor hum are judgement examples, not universal standards; use the target rig and ground.
- Payload, lens and gait habits change the balancing technique; accept against playback and delivery standards on set.

> Intent split: this page covers the practical details of "Gimbal: Balance Before Power"; start with <a href="https://tools.tvcn.org/article/gimbal-balance/">Gimbal Balance: Five Minutes Before Power</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Gimbal: Balance Before Power checked the conclusion and limits sections, 0 boundary bullets, 25 table rows, 5 checklist items, 2 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.

## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | Input or condition (confirm by: Where to confirm) |
| Equipment and setting | Calculate payload with the full rig — lens |
| Observed result | Three axes balanced; no continuous motor hum at power-on |
| Failure condition | the page no longer applies when conditions change or checks fail |



<figure class="article-photo" data-media-id="photo-tools-gedenkfeier-zum-4-jahrestag-des-einsturzes-des-histo" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-gedenkfeier-zum-4-jahrestag-des-einsturzes-des-histo-400.webp 640w, /assets/media/derived/photo-tools-gedenkfeier-zum-4-jahrestag-des-einsturzes-des-histo-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-gedenkfeier-zum-4-jahrestag-des-einsturzes-des-histo-800.webp" alt="Licensed stock context photo related to Gimbal: Balance Before Power (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Gimbal: Balance Before Power. <span class="media-credit">Photo: Raimond Spekking · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
Read [Travel Kit](https://tvcn.org/en/article/tool-card-travel-kit/) upstream, [Stabilizer: Walk Like You Mean It](https://shoot.tvcn.org/en/article/stabilizer/) downstream and [Field Monitor: Brightness, Scopes, LUT](https://tools.tvcn.org/en/article/field-monitor/) sideways.

## Experience note

Experience note: this page draws on anonymised, composite gear trials and on-set playbacks, under the listed gimbal and full rig once indoors and once outdoors; it covers the selection and use limits of "Gimbal: Balance Before Power", not an external laboratory test, unlisted models, unit-level QC, warranty/rental contracts or safety certification. The ten-metre walk and motor hum in the text are judgement examples, not measurements.

<!-- SOURCES_END -->

