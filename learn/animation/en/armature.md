---
id: animation.stop-motion.armature.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.stop-motion.armature
translation_status: reviewed
title: 'Armature: It Must Stand Before It Acts'
summary: A stop-motion puppet must stand, walk, and repeat before acting. A soft armature
  collapses in ten frames.
slug: armature
aliases:
- armature
canonical_site: animation
canonical_path: /en/article/armature/
status: published
diagram: /images/diagrams/en/armature.svg
diagram_alt: 'Structure diagram for Armature: It Must Stand Before It Acts.'
diagram_caption: Watch "Stand the puppet for ten seconds without wobble." and "Walk
  three steps without collapse."; judge whether the speed split between foreground,
  midground and background reads in one move.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Animation Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.pipeline.asset-handoff, animation.3d.blockout, formats.documentary.documentary-template]
source_kind: sourced
sources:
- S50
- S62
- S12
- S63
---
<!-- DEEP_DIVE_START -->
<p>Test three moves: standing without wobble, raising an arm without sag, sitting without collapse. Use a metal armature with silicone pads and enlarge the feet; do not start with fingers before the center of gravity and knees are stable.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="armature-core">
  <img src="/images/diagrams/en/armature.svg" alt="Structure diagram for Armature: It Must Stand Before It Acts.">
  <figcaption>Watch "Stand the puppet for ten seconds without wobble." and "Walk three steps without collapse."; judge whether the speed split between foreground, midground and background reads in one move.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-armature-deep-check">
  <img src="/images/diagrams/en/animation-armature-check-en.svg" width="1280" height="720" alt="Armature: It Must Stand Before It Acts three-step field check diagram">
  <figcaption>Compare these three checks before starting: Stand the puppet for ten seconds without…; Walk three steps without collapse. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Before touching the puppet each frame, ask whether it will fall

Conclusion:A stop-motion puppet must stand, walk, and repeat before acting. A soft armature collapses in ten frames.

<p><strong>The armature must stand before it performs</strong></p>
<p>Before touching the puppet each frame, ask whether it will fall; shoot a test and check the pivot frame by frame.</p>

<p><strong>Rigging: run extreme-pose tests before animation</strong></p>
<p>A rig is not done when bones are connected. Problems appear when an animator pulls: elbow collapse, knee inversion, shoulder intersections. Before handoff, run extreme-pose tests; do not start animation until they pass.</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>Test</th><th>Pose</th><th>Pass condition</th></tr></thead><tbody>
<tr><td>Shoulder</td><td>Arm raised 180°</td><td>No armpit collapse, no cloth intersection</td></tr>
<tr><td>Elbow</td><td>Bend 140°</td><td>Volume holds, no candy-wrapper twist</td></tr>
<tr><td>Knee</td><td>Deep squat + reverse</td><td>No inversion, feet do not slide</td></tr>
<tr><td>Spine</td><td>Twist + side bend</td><td>Chest and pelvis transition smoothly</td></tr>
</tbody></table></div>
<h3>Project-level checks</h3>
<ol><li>Standardize controller names: left/right, FK/IK, mirror rules on one page. Animators should not guess.</li><li>Lock axes that should not move and hide unused controls. A rig that can be bumped will be bumped.</li><li>Save a screenshot of every extreme pose as the rig acceptance record. "It works" is not evidence.</li><li>Weight joints before muscles; a full-body weight pass hides problems inside other problems.</li></ol>
<p>If the schedule is under three days, do not build film-level facial rigging. Use simplified facial controls and spend the time on performance and rendering.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Make the puppet stand for ten seconds without wobble, then walk three steps without collapsing | Harder is not better. Too rigid looks robotic; leave softness where it bends and stiffness where it carries weight |
| Field conditions | Field practice: Standardize controller names: left/right, FK/IK, mirror rules on one page | Do not let the armature stay soft; it collapses within ten frames |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>Harder is not better. Too rigid looks robotic; leave softness where it bends and stiffness where it carries weight.</p>

## Do this

<p>Make the puppet stand for ten seconds without wobble, then walk three steps without collapsing. Use a metal armature and weight the feet.</p>

<p>A stop-motion puppet must stand, walk, and repeat before performance; a soft armature collapses in ten frames.</p><ol><li>Stand the puppet for ten seconds without wobble.</li><li>Walk three steps without collapse.</li><li>Use a metal armature and add weight to the feet.</li></ol>

## Worked example

Conditions: A stop-motion puppet must stand

| Step | Operation | Observable result |
|---|---|---|
| 1 | Standardize controller names: left/right, FK/IK, mirror rules on one page. Animators should not guess | The puppet stands ten seconds without wobble and the feet are weighted |
| 2 | Lock axes that should not move and hide unused controls. A rig that can be bumped will be bumped | Three steps hold without collapse or sudden joint lock. |
| 3 | Save a screenshot of every extreme pose as the rig acceptance record. "It works" is not evidence | Ten frames of one pose show no positional drift. |
| 4 | Weight joints before muscles; a full-body weight pass hides problems inside other problems | The puppet stands ten seconds without wobble and the feet are weighted |

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 2, 3, 4 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

Worked example: a 15 cm puppet arm with a 3 cm upper link and 2 cm forearm needs a 25 mm joint for a 10 degrees bend.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Harder is not better. | Stand the puppet for ten seconds without wobble. | Walk three steps without collapse. | The puppet stands ten seconds without wobble and the feet are weighted |
| Do not let the armature stay soft; it collapses within ten frames | Use a metal armature and add weight to the feet. | Check 1 is only staged ("The puppet stands ten seconds without wobble and the feet are weighted | Three steps hold without collapse or sudden joint lock. |
| A stop-motion puppet must stand | Before touching the puppet each frame, ask whether it will fall | Do not let the armature stay soft; it collapses within ten frames | Ten frames of one pose show no positional drift. |

## Failure and fix

<p>Do not let the armature stay soft; it collapses within ten frames.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("The puppet stands ten seconds without wobble and the feet are weighted"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("Three steps hold without collapse or sudden joint lock"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not let the armature stay soft; it collapses within ten frames.</li></ul>

## Reusable output

<a href="../../assets/templates/armature-record.en.md" download>Download the Armature: It Must Stand Before It Acts work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Harder is not better.", with "Stand the puppet for ten seconds without wobble." as the first action and "The puppet stands ten seconds without wobble and the feet are weighted" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Stand the puppet for ten seconds without wobble.". If any of the three items does not match, return to step one and write down why.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> The puppet stands ten seconds without wobble and the feet are weighted.</li><li><strong>2.</strong> Three steps hold without collapse or sudden joint lock.</li><li><strong>3.</strong> Ten frames of one pose show no positional drift.</li></ul>

<ul><li>The puppet stands ten seconds without wobble and the feet are weighted.</li><li>Three steps hold without collapse or sudden joint lock.</li><li>Ten frames of one pose show no positional drift.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong>Condition: a stop-motion puppet and a 10-frame test. Action: shoot ten walking frames without holding the puppet. Pass signal: the puppet stands on its own and the centre of mass does not collapse. Failure: a soft armature falls by frame six, so no performance is possible. Next: reinforce the armature and reshoot ten standing frames.</p>



<figure class="article-photo" data-media-id="photo-animation-the-storyboard-tool-in-celtx" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-the-storyboard-tool-in-celtx-400.webp 640w, /assets/media/derived/photo-animation-the-storyboard-tool-in-celtx-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-the-storyboard-tool-in-celtx-800.webp" alt="Licensed stock context photo related to Armature: It Must Stand Before It Acts (not a test of this page)" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Armature: It Must Stand Before It Acts. <span class="media-credit">Photo: Drivethru70 · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-24" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-24-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-24-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-24-800.webp" alt="Licensed stock context photo related to Armature: It Must Stand Before It Acts (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Armature: It Must Stand Before It Acts. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Dialogue subtext: one person can play](https://story.tvcn.org/en/article/deep-dialogue-subtext/) upstream, [CG Integration: Match Light, Shadow, Atmosphere](https://post.tvcn.org/en/article/cg-integration/) downstream and [Stop-Motion Set: Scale and Perspective](https://animation.tvcn.org/en/article/stop-motion-set/) sideways.

## References and further reading

- [S50] [Kodak: Motion Picture](https://www.kodak.com/en/motion/home) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "The armature must stand before it performs" section against Kodak film and motion-picture material, not digital settings; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261213030512/https://www.kodak.com/en/motion/home/)
- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Rigging: run extreme-pose tests before animation" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S12] [Britannica: Animation](https://www.britannica.com/art/animation) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Limits" section against Britannica animation history, not software documentation; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261118021235/https://www.britannica.com/art/animation)
<!-- SOURCES_END -->

