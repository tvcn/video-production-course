---
id: animation.stop-motion.armature.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.stop-motion.armature
translation_status: ai_edited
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
diagram_caption: 'This figure maps Armature: It Must Stand Before It Acts in order — Stand the puppet for ten seconds without wobble; then Walk three steps without collapse.'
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
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "keyframes", "generation"]
---
<p>Test three moves: standing without wobble, raising an arm without sag, sitting without collapse. Use a metal armature with silicone pads and enlarge the feet; do not start with fingers before the center of gravity and knees are stable.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="armature-core">
 <img src="/images/diagrams/en/armature.svg" alt="Structure diagram for Armature: It Must Stand Before It Acts.">
 <figcaption>This figure maps Armature: It Must Stand Before It Acts in order — Stand the puppet for ten seconds without wobble; then Walk three steps without collapse.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-armature-deep-check">
 <img src="/images/diagrams/en/animation-armature-check-en.svg" width="1280" height="720" alt="Armature: It Must Stand Before It Acts three-step field check diagram">
</figure>

## The key animation decision
<p><strong>A stop-motion puppet must stand, walk, and repeat before acting. A soft armature collapses in ten frames.</strong></p>

## The armature must stand before it performs

<p>Before touching the puppet each frame, ask whether it will fall; shoot a test and check the pivot frame by frame.</p>

## Rigging: run extreme-pose tests before animation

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

## Scope and limits

<p>Harder is not better. Too rigid looks robotic; leave softness where it bends and stiffness where it carries weight.</p>
<ul><li>Do not let the armature stay soft; it collapses within ten frames</li></ul>

## How to do it

<ol><li>Stand the puppet for ten seconds without wobble.</li><li>Walk three steps without collapse.</li><li>Use a metal armature and add weight to the feet.</li></ol>

## Worked example

<p>Illustrative pass for "Armature: It Must Stand Before It Acts": first Stand the puppet for ten seconds without wobble; next Walk three steps without collapse; finally Use a metal armature and add weight to the feet. Inspect the output against this pass signal: The puppet stands ten seconds without wobble and the feet are weighted. Fix the source step for "Armature: It Must Stand Before It Acts" if the signal fails.</p>

## Reusable output

<a href="../../assets/templates/armature-record.en.md" download>Download the Armature: It Must Stand Before It Acts work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | The puppet stands ten seconds without wobble and the feet are weighted. | Pass / fail, with date |
| Check 2 | Three steps hold without collapse or sudden joint lock. | Pass / fail, with date |
| Check 3 | Ten frames of one pose show no positional drift. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S50] [Kodak: Motion Picture](https://www.kodak.com/en/motion/home) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "The armature must stand before it performs" section against Kodak film and motion-picture material, not digital settings; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261213030512/https://www.kodak.com/en/motion/home/)
- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Rigging: run extreme-pose tests before animation" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S12] [Britannica: Animation](https://www.britannica.com/art/animation) — Accessed 2026-11-26. Used to check terminology and method against Britannica animation history, not software documentation; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261118021235/https://www.britannica.com/art/animation)

<!-- SOURCES_END -->
