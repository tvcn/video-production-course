---
id: animation.3d.blockout.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.3d.blockout
translation_status: ai_edited
title: 'Blockout: Proportions and Camera First'
summary: Blockout sets scale, camera, and timing before detail. Get it wrong and everything
 is redone.
slug: blockout
aliases:
- blockout
canonical_site: animation
canonical_path: /en/article/blockout/
status: published
diagram: /images/diagrams/en/blockout.svg
diagram_alt: 'Structure diagram for Blockout: Proportions and Camera First.'
diagram_caption: 'Visual walkthrough of Blockout: Proportions and Camera First: Use box figures to set head, chest, and pelvis proportions; after that, Lock the camera and a ten-second duration.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Animation Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [animation.deep.deep-2d-layer-depth, animation.deep.deep-3d-light-material, formats.documentary.documentary-template]
depth: deep
deep_minutes: 6
source_kind: sourced
sources:
- S62
- S59

content_type: practical-guide
formats: ["animation-comic"]
stages: ["keyframes"]
---
<p>A blockout solves three things: character-to-set scale, camera placement and how long the action takes. Use spheres, boxes and simple props; do not add detail yet.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="blockout-core">
 <img src="/images/diagrams/en/blockout.svg" alt="Structure diagram for Blockout: Proportions and Camera First.">
 <figcaption>Visual walkthrough of Blockout: Proportions and Camera First: Use box figures to set head, chest, and pelvis proportions; after that, Lock the camera and a ten-second duration.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="3d-pipeline-core">
 <img src="/images/diagrams/en/3d-pipeline.svg" width="1280" height="720" alt="Comparison diagram of Blockout: Proportions and Camera First and The 3D Pipeline: Blockout to Render.">
 <figcaption>Compare <a href="https://learn.tvcn.org/en/article/3d-pipeline/">The 3D Pipeline: Blockout to Render</a>: see what blockout, the first gate of the pipeline, must hand over, then verify here that proportion, camera position and duration were fixed first; detailing first is the start of rework.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## The key animation decision
<p><strong>Blockout sets scale, camera, and timing before detail. Get it wrong and everything is redone.</strong></p>

## Lock scale, camera and timing first

<p>Make a playblast with no materials or lights and check silhouette and composition. If it does not read now, detail will not make it read later.</p>

## Blockout watches only three things

<p>Blockout is not a low-poly preview; it decides scale, camera and shot order. Use gray boxes or mannequins with no materials or lights. Get these three wrong and everything downstream redoes.</p>
<ol><li>Scale: compare character and set height with a known measurement; do not eyeball it.</li><li>Camera: lock lens and height before motion; one shot solves one spatial relationship.</li><li>Order: cut by edit point, not by production convenience; build the version that tells the story.</li></ol>
<p>Acceptance: play the blockout with all materials off. You should still understand who is where and what they are doing. If not, fix the camera before animation.</p>

## Scope and limits

<p>Blockout is not a low-poly final. Do not fight over faces and cloth here; scale, weight and camera must already work.</p>
<ul><li>Do not animate performance before the camera is locked; it will be reworked</li></ul>

## How to do it

<ol><li>Use box figures to set head, chest, and pelvis proportions.</li><li>Lock the camera and a ten-second duration.</li><li>Only model after proportion and camera are approved.</li></ol>

## Worked example

Set-up: A box figure in 3 blocks (head, chest, pelvis), 1 locked camera and a 10-second duration, laid out on 4 cut points.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Set 3 proportions with a box figure: 1 block each for head, chest and pelvis | 3 blocks read as a height relation in 1 screenshot |
| 2 | Lock 1 camera and a 10-second duration, save 1 settings screenshot | 10 seconds and the camera each have 1 record |
| 3 | Lay out 4 cut points, not production convenience | 4 shots run 10 seconds and the order can be retold |
| 4 | Start 1 modelling pass only after proportions and camera are approved | The final shot matches the blockout camera at every checked position |
| 5 | Show a 10-second playblast to 1 person who was not involved | In 1 pass they name 3 blocks and 4 shots in order |

What goes wrong: If step 2 animates before the camera is locked, both the 10-second duration and the camera get reworked. Lock 1 camera, save 1 settings screenshot, then lay out 4 shots.

## Reusable output

<a href="../../assets/templates/blockout-record.en.md" download>Download the Blockout: Proportions and Camera First work record (Markdown)</a>

## Check

<ul><li>The box figure reads head, chest, and pelvis proportions.</li><li>Camera and ten-second duration are locked with screenshots and settings.</li><li>The final shot matches the blockout camera without a composition change.</li></ul>

## Deep dive
<p><strong>About 6 minutes.</strong> Blockout is not a draft. It is the simplest shapes deciding what happens in the shot.</p>
### Proportion and camera first
<p>Use boxes for person, door, table; set height and distance first. If the person-to-door relationship is wrong, accurate modeling will not save it. Check at the real focal length; do not hide the problem with a wide lens.</p><p>Set three cameras: main, reverse, one detail. When all three explain the space, continue.</p>
### Blocking in time
<p>Do not pose one frame. Walk a simple proxy through the shot and mark start, turn, end. Give each beat one action, not "walks over."</p><p>Shoot a live-action version on the phone and compare it with the blockout. If a person cannot do it, animation will look fake too.</p>
### Gray box solves three things
<p>Space, proportion, motion. Material, light, and detail do not belong in blockout. Adding materials early makes you unwilling to change structure.</p><p>Blockout passes when, muted, someone can say who is where, what they want, and what blocks them.</p>
### Five-minute drill: one room, three cameras
<p>Build one room, one person, one obstacle. Set three cameras, each solving one piece of information. Render three gray frames; no materials.</p><p>Show them to one person and ask where the person wants to go and what blocks them. If they cannot answer, change the camera, not the model.</p>
### When the blockout passes
<p>Muted, someone who has not read the script can say who is where, what they want, what blocks them, and why the camera is there. Four answers right means the blockout passes.</p><p>If they cannot answer, change the camera and blocking; do not add model detail. Detail makes the problem harder to see, not gone.</p>
### Ten blockout checks
<ul><li>Boxes set person and door height</li><li>Distance relationship first</li><li>Composition at real focal length</li><li>Main, reverse, detail cameras</li><li>Proxy walks the shot</li><li>Start, turn, end marked</li><li>One action per beat</li><li>Phone live-action comparison</li><li>No material or light in gray box</li><li>Muted, viewer knows who, where, wants what</li></ul><p>The only job of blockout is to stop everyone downstream from guessing the space.</p>
<!-- DEEP_DIVE_END -->

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-8" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-8-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-8-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-8-800.webp" alt="Licensed stock context photo related to Blockout: Proportions and Camera First (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Blockout: Proportions and Camera First. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-29" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-29-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-29-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-29-800.webp" alt="Licensed stock context photo related to Blockout: Proportions and Camera First (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Blockout: Proportions and Camera First. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Lock scale, camera and timing first" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check terminology and method against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
