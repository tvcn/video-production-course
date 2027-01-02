---
id: tools.capability.gimbal.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.gimbal
translation_status: ai_edited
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
diagram_caption: 'Follow the arrows for Gimbal: Balance Before Power: begin with Calculate payload with the full rig — lens, matte box, cables; a payload rating is not a promise of balance — then balance all three axes; move on to Power on and listen: a continuous hum means it is not balanced; power down and rebalance until the motors are quiet.'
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
formats: []
stages: ["generation"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<p>Balance the gimbal before powering up; motors fighting imbalance cause shake and battery drain. A gimbal is not there to "cancel out" an unbalanced rig — the harder the motors work, the shakier the image and the faster the battery dies. This page checks "balanced" and "walk" separately, by listening to the motors at power-on and walking ten metres.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="gimbal-core">
 <img src="/images/diagrams/en/gimbal.svg" alt="Structure diagram for Gimbal: Balance Before Power.">
 <figcaption>Follow the arrows for Gimbal: Balance Before Power: begin with Calculate payload with the full rig — lens, matte box, cables; a payload rating is not a promise of balance — then balance all three axes; move on to Power on and listen: a continuous hum means it is not balanced; power down and rebalance until the motors are quiet.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-camera-maintenance-core">
 <img src="/images/diagrams/en/deep-camera-maintenance.svg" width="1280" height="720" alt="Comparison diagram of Gimbal: Balance Before Power and Gear Maintenance: Before Call, After Wrap, In Storage.">
 <figcaption>Compare <a href="https://learn.tvcn.org/en/article/deep-camera-maintenance/">Gear Maintenance: Before Call, After Wrap, In Storage</a>: check whether Three maintenance moments Structure diagram: follow the order an, then verify Balance the gimbal before powering up here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## The practical answer
<p><strong>balance all three axes before powering up. If the motors hum continuously at power-on, they are fighting an imbalance — the image will shake more and the battery will drain; power down and rebalance. Once balanced, walk ten metres in a straight line and play back for vertical bounce. Bounce is a walking problem, not a machine problem; fix the two separately.</strong></p>
<p>use a motor-listening check at power-on and a ten-metre walk to judge whether this gimbal is balanced and whether your walk produces a steady frame.</p>

## Scope and limits

<ul><li>For locked-off shots, long lenses or repeatable motion, use a tripod and slider; do not trade "can walk" for "can hold"</li><li>Letting motors correct imbalance makes the image shakier, not steadier</li><li>Off-centre rig or a hurried gait makes the frame bob with each step</li><li>This page does not cover a specific model's price, firmware compatibility or unit-level QC</li></ul>

## How to do it

<ol><li>Calculate payload with the full rig — lens, matte box, cables; a payload rating is not a promise of balance — then balance all three axes.</li><li>Power on and listen: a continuous hum means it is not balanced; power down and rebalance until the motors are quiet.</li><li>Walk ten metres in a straight line at even pace and play back for vertical bounce.</li><li>Keep one clip from before balancing and one after, for comparison.</li></ol>

## Worked example

Set-up: 1 gimbal with the full camera build; level 3 axes, walk 10 metres in a straight line and play back; fix balance and footwork as 2 separate things.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Count 3 items, lens, matte box and cables, into the load and level all 3 axes in 2 passes | 0 axes drift to a side when released |
| 2 | Switch on and listen to the motor for 10 seconds once | 0 continuous hum in 10 seconds, only fine corrections |
| 3 | Walk 10 metres in a straight line at even speed and play back once in 2 passes | 0 vertical bounce in the playback |
| 4 | Keep 1 clip before and 1 after levelling for comparison | 2 clips can be compared with a visible difference |
| 5 | If the motor hums, switch off and re-level 3 axes in 2 passes | After retuning the motor is quiet in 10 seconds and footage is steady again |

What goes wrong: if the motor hums continuously after switch-on in step 2, it is still fighting an imbalance; switch off and re-level in 2 passes, do not mistake it for footwork and practise walking for 10 minutes, which makes shake worse and drains the battery.

Final decision: passes only when the motor is quiet and 10 metres of straight walking shows 0 bounce across 2 passes; otherwise re-level first, then fix footwork, without leaning on post stabilisation.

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

<ul><li>Three axes balanced; no continuous motor hum at power-on</li><li>Ten-metre straight walk shows no vertical bounce</li><li>One clip exists from before and after balancing, for comparison</li><li>Payload calculated with the full rig and centre of gravity aligned</li><li>Decided whether this scene needs a gimbal, or a tripod/slider is more suitable</li></ul>

## Reusable output

<a href="../../assets/templates/gimbal-record.en.md" download>Download the Gimbal: Balance Before Power work record (Markdown)</a>

The template carries payload and centre-of-gravity notes, motor state before and after balancing, a ten-metre playback column and gait notes. Record only observable facts; do not use verdicts like "steady" or "silky" that no one can check.

## Limits

- This page on gimbal draws on anonymised, composite gear trials and on-set playbacks, not a laboratory test, and does not correspond to any single model.
- It does not cover a specific model's price, warranty, firmware compatibility or unit-level QC; check official specs, rental-house tests and return terms.
- The ten-metre walk and motor hum are judgement examples, not universal standards; use the target rig and ground.
- Payload, lens and gait habits change the balancing technique; accept against playback and delivery standards on set.

> Intent split: this page covers the practical details of "Gimbal: Balance Before Power"; start with <a href="https://learn.tvcn.org/article/gimbal-balance/">Gimbal Balance: Five Minutes Before Power</a> for the cluster-level judgement, then return here.

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, tool specs, prices, regional availability and software versions change over time, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
