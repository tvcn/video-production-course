---
id: animation.3d.3d-pipeline.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.3d.3d-pipeline
translation_status: reviewed
translation_reviewed: 2026-11-28
title: "The 3D Pipeline: Blockout to Render"
summary: "Move one 3D shot through five handoff gates: lock versions and output first, then approve blockout, layout, assets and rigging, animation, and lighting and render; includes a constructed 96-frame example, decision table and downloadable record."
slug: 3d-pipeline
aliases: [3d pipeline, 3D animation, blockout]
canonical_site: animation
canonical_path: /en/article/3d-pipeline/
status: published
difficulty: advanced
stage: animation
format: 3d
tools: [lookdev, t2v, vfx]
authors: ["TVCN Animation Desk"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/en/3d-pipeline.svg
diagram_alt: "A 3D shot passes five gates covering blockout, layout, assets and rigging, animation, and lighting and render. Each gate produces a handoff; a failure returns to the earliest affected gate for a one-variable fix and retest before delivery."
diagram_caption: "Check that every gate leaves an inspectable handoff, then follow the failure arrow to the earliest affected gate. Do not hide failed timing or composition with more render samples; freeze delivery only after every gate passes. Original TVCN process diagram, not a software screenshot."
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
related: [animation.pipeline.animatic-pipeline, animation.case.animation-case, formats.documentary.documentary-template]
depth: deep
deep_minutes: 9
sources:
- S62
- S59
test_context: "Review method: scene, dependency, render and output terminology checked against public Blender and After Effects documentation; a constructed frame chart checks workflow clarity. No client shot, render benchmark or cross-version compatibility test is claimed."
known_failures: "Common failures: broken dependency paths, unapproved late camera changes, damaged extreme rig poses, mismatched animation caches, different lighting and final-render settings, and incorrect downstream frame interpretation."
verified: 2026-11-22
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="3d-pipeline-core">
  <img src="/images/diagrams/en/3d-pipeline.svg" width="1280" height="720" alt="A 3D shot passes five gates covering blockout, layout, assets and rigging, animation, and lighting and render. Each gate produces a handoff; a failure returns to the earliest affected gate for a one-variable fix and retest before delivery.">
  <figcaption>Check that every gate leaves an inspectable handoff, then follow the failure arrow to the earliest affected gate. Do not hide failed timing or composition with more render samples; freeze delivery only after every gate passes. Original TVCN process diagram, not a software screenshot.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-animation-qc-core">
  <img src="/images/diagrams/en/deep-animation-qc.svg" width="1280" height="720" alt="Comparison diagram of the 3D pipeline and the four animation QC gates.">
  <figcaption>Compare the four gates in <a href="https://animation.tvcn.org/en/article/deep-animation-qc/">Animation QC</a>: check whether a failed gate changes only one variable, then match the handoffs across blockout, layout, assets, animation and render; skipped handoffs widen rework.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Task and answer

The task is to move one 3D shot from a timing and composition draft to reproducible final output while leaving the next artist the current version, dependencies and unresolved issues. Lock software, shot specifications and output conditions first. Then pass five gates: blockout, layout, assets and rigging, animation, and lighting and render. Each gate accepts an explicit handoff, not a general sense that the shot looks close.

Judge timing and composition before assets and motion, then lighting and image quality. A failure returns to the earliest affected gate, changes one variable and retests the affected range. Delivery is not an isolated movie file: it combines the shot file or cache, dependency list, render record, fix record and acceptance result.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Shot purpose and approved version | Boards, animatic, shot list and approval record | Replacing the approved version with the newest file |
| Frame rate, range and aspect ratio | Shot list, edit timeline and delivery specification | Using preview-window size or preview frame rate as the delivery spec |
| Application, plug-ins and renderer | About screen, project dependency list and pipeline rules | Writing only new Blender, which a recipient cannot reproduce |
| Camera and lens | Layout camera, sensor or focal-length match, and motion path | Animating first and cropping or changing the camera later |
| Asset units and rig interface | Asset register, naming rules, control map and test action | Assuming a visible model has correct scale and rigging |
| Colour and output path | Project colour management, display transform, passes and compositing specification | Interpreting preview and final output differently |
| Dependencies and review device | Texture, linked-library, cache and font lists; target player and display | Assuming the original artist can open it, so the package is complete |

Use this workflow for 3D characters, props and sets with a shot ID and a downstream compositing or editing stage. The artist must be able to open the scene, play the timeline, render test frames, inspect dependency paths and save versions. A personal still exercise can simplify records but cannot omit timing and composition review. Real-time engines, virtual production and procedural assets need additional pipeline checks.

## How to do it

### 1. Lock conditions and create a rollback baseline

1. Copy the shot into a new version directory and keep the original read-only. Name folders by project, shot and version; avoid an unsortable name such as final.
2. Record application, patch, renderer, operating system, frame rate, frame range, resolution, colour management and output preset.
3. Export or copy the dependency list, including models, textures, linked libraries, caches, plug-ins, scripts and fonts.
4. Render the first frame with the target output settings to confirm that downstream can read the file, path, colour and dimensions.

Locking conditions separates an intended scene state from an environment change. The Blender manual explains that linked resources and relative paths affect whether files can be found; moving a main file requires a dependency check.[S62]

### 2. Use blockout to judge timing, scale and visibility

1. Block characters, props and camera with cubes, cylinders and simple materials. Do not start material or lighting detail.
2. Place start, action turn, contact and end on planned frame numbers, then play the silent version.
3. Ask a viewer to retell what the character does, what the shot shows first and where it stops.
4. Check for camera-space collisions and confirm that proportions match later assets.

The blockout handoff is a frame-numbered gray-model preview and shot timing sheet. If the retelling or timing fails, stay at this gate; finer geometry does not repair rhythm.

### 3. Lock framing, focal length and camera motion in layout

1. Set the camera sensor or focal-length match to the project rule and inspect composition at the delivery aspect ratio, not an arbitrary preview window.
2. Mark camera start, end, stop and the frames where key actions occur; save layout reference frames.
3. Check character blocking, prop positions and eyelines for the space animation will need.
4. Lock the approved camera version. Later camera changes require a reason, affected range and approver.

The layout handoff is the camera version, start/middle/end references and change record. Cropping to repair composition after animation changes both action visibility and the area lighting must cover.

### 4. Test assets and rigging at their limits

1. Check model scale, orientation, origin, units, names and approved version before rigging or replacing controls.
2. Use the required test action to inspect bending, twisting, stretching, weight transfer and foot contact.
3. Check at least start, middle, end and maximum-load poses; record collapsed joints, intersections and broken constraints.
4. Hand animation the control map, known limits and test clip in a separate rig version.

A model pass is not a rig pass, and a rig pass is not a pass for every animation pose. State which problems belong to the asset layer and which animation poses must avoid.

### 5. Finish animation on responsive proxy geometry

1. Build the action over the layout frame range. Judge balance, contact, rhythm and eyeline before secondary motion.
2. Play the full timeline on low or proxy geometry and save numbered key poses and problem frames.
3. Check foot sliding, joint limits, clipping, unintended holds and first/last-frame state.
4. After approval, export the agreed cache and record source scene, cache version, frame range and frame rate.

The animation handoff is the approved scene or cache, key-pose chart and known issues, not only a rendered movie. If cache and scene ranges differ, fix version mapping before diagnosing the motion.

### 6. Approve lighting and rendering in separate rounds

1. Light the gray model or a uniform material first to confirm key direction, subject/background separation and exposure structure.
2. Render low-resolution, low-sample tests covering at least the first frame, action midpoint and last frame.
3. After approval, add material detail, final sampling, denoising, passes and compositing tests. Record every setting change.
4. Output a short section with the final preset and check frame count, duration, alpha, colour space, sync and playback.

The official After Effects guide can check output-module, render-queue and export terminology, but it does not decide lighting aesthetics or motion quality.[S59] Review the final image in the target colour path and on the review device.

## Five stages, each with a handoff

### 3D pipeline: blockout to comp

The five stages are blockout, layout, assets and rigging, animation, and lighting and render. Condition locking happens before them; compositing and output acceptance happen after them. Every handoff answers four questions: which shot, which version, who checked it and what the next stage depends on.

| Stage | Required handoff | Gate to the next stage | Rollback target |
|---|---|---|---|
| Blockout | Gray-model preview, timing sheet, viewer feedback | Timing, scale and visibility can be retold | Boards or animatic |
| Layout | Camera version, start/middle/end references, path notes | Composition and action space approved | Blockout |
| Assets and rigging | Asset map, rig version, extreme-pose test | Scale, interface and limits documented | Asset or rig layer |
| Animation | Approved scene or cache, key-pose chart | Full-timeline action review passes | Affected key pose or rig issue |
| Lighting and render | Light version, test frames, output settings | Tests and short output pass the target path | Lighting, sampling or output conditions |

Listing handoffs before scheduling production prevents a team from moving files while no one knows which gate the shot has actually passed.

## Worked example

Exercise disclosure: the shot, versions, frame numbers and settings below demonstrate the method. They are not a client case, render-speed result or software benchmark.

Conditions: shot SH014 shows a character pushing a card across a table to the right and stopping; 4 seconds, 24 fps, 96 frames, 1920 × 1080; locked side-view camera. The exercise environment is written as Blender 4.2 LTS with Cycles CPU, delivering an EXR sequence to After Effects. Card contact with the table edge occurs at f48 and the card stops at f96.

| Step | Calculation or action | Verifiable result |
|---|---|---|
| 1. Lock the range | 4 seconds × 24 fps | 96 frames, numbered 1–96 |
| 2. Build blockout | Place block character and card timing at f1, f24, f48, f72 and f96 | Silent playback reads as push the card and stop |
| 3. Lock layout | Lock the camera and save f1, f48 and f96 references plus the table-edge position | Hand contact stays in frame; camera version is cam_v003 |
| 4. Test the rig | Inspect f1, f48, f96 and the maximum reach | The shoulder limit is recorded; no animation detail starts before a pass |
| 5. Animate | Adjust balance and contact on proxy geometry; export anim_v004 cache | The 96-frame action matches blockout timing and cache range |
| 6. Test lighting | Confirm the key on gray geometry, then render f1, f48 and f96 at 640 × 360 and 16 samples | Three locatable test frames; the sample count is an exercise setting |
| 7. Test output | Deliver f49–f72 with the agreed final preset to compositing | Check the 24-frame section, dimensions, passes and endpoint interpretation |

Final decision: mark SH014 v004 deliverable only after rig, action, lighting tests and the short output all pass. If contact at f48 moves earlier or the table edge changes, return to layout and animation. If higher final sampling changes only noise, return to render settings rather than changing the animation.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 14, 4, 24, 96, 1920, 1080 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Blockout timing works but the finished shot drags | Check animation-cache and timeline frame rates | Re-export the cache with the same range | Compare burned-in endpoint timestamps |
| Layout is locked but the camera moved | Restore the approved camera | Approve a change and redo affected lighting | Compare start/middle/end references |
| Heavy geometry stutters, hiding motion problems | Switch to approved proxy geometry | Reduce viewport display load while retaining output geometry | Compare proxy/high-model scale and rig |
| Only an extreme pose intersects | Inspect weights or constraints in the rig layer | Change the animation pose and record the limit | Retest the original frame and adjacent action |
| Test frames pass but the full section flickers | Check cache, sampling and frame-interpretation changes | Rerender the problem section with final settings | Play continuously and locate the flickering frame |
| Textures are missing for the recipient | Restore approved resources and remap paths | Pack small resources that travel with the project | Disconnect old paths, close and reopen |
| Composite colour differs from the lighting preview | Align colour spaces and display transforms | Output an agreed proxy format for isolation | Compare the same frame under matched conditions |
| Only the original failed frame was retested | Expand to the affected gate and downstream stage | At minimum retest adjacent action and an output section | Record fixed version and retest range |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Every texture turns magenta for the recipient | Resources remain on a personal drive, or moving the main file broke relative paths | Copy approved resources, remap paths, refresh the dependency list and reopen without old paths |
| The shot behaves or renders differently on another machine | Application patch, plug-in, script or renderer versions differ | Lock versions; save a baseline before upgrading and rerun rig, animation and output checks |
| The hand crosses the table at frame 60 while other frames pass | The contact pose exceeds the rig's stable range, or proxy and high-model scales differ | Fix the owning rig or animation layer, save a new version and retest adjacent action |
| The foot slides through contact frames | Character, ground and camera lack one spatial reference | Lock ground and camera, adjust only foot constraints or contact keys, then compare sliding |
| Low-sample previews pass but final noise flickers | Final sampling, denoising, caches or frame interpretation changed | Rerender the problem section with final settings, verify cache versions and frame rate, then expand |
| Duration is correct but the image is offset | Compositing interprets 24 fps as 25 fps, or the layer start is misaligned | Correct interpretation and layer start; verify endpoint burn-ins, not duration alone |
| The artist says it is fixed but the package will not open | The fix exists only in memory or an autosave, and the manifest is stale | Save an explicit version, refresh the manifest and reopen from a clean directory |
| More samples improve noise but composition stays wrong | A composition failure was misdiagnosed as render quality | Stop raising samples, restore the approved camera in layout and rerender tests |

## Acceptance checklist

- [ ] Shot ID, approved version, frame rate, range, resolution and output format are recorded.
- [ ] Application, patch, renderer, plug-ins and dependency versions can be reproduced.
- [ ] Blockout passes a silent retelling with no unapproved timing or scale change.
- [ ] Layout camera, focal-length match and path are locked with start/middle/end references.
- [ ] Asset scale, rig interface, extreme poses and known limits have been checked.
- [ ] Animation scene or cache has matching range, frame rate and version, with no blocking full-timeline issue.
- [ ] Lighting tests and the final short output were reviewed in the target colour path.
- [ ] A recipient can reopen from the delivery directory without personal paths.
- [ ] Every failure has a cause, fixed version, retest range and result.
- [ ] Unresolved items are labelled rather than mixed into passes, and the delivery version is frozen.

## Reusable output

[Download the 3D animation pipeline and shot-handoff record (Markdown)](../../../assets/templates/3d-pipeline-record.en.md). It covers locked conditions, five stage handoffs, asset and rig tests, animation caches, lighting and render settings, fixes, retests and final delivery. Duplicate it for each shot and save changes as a new version.

## Limits

- The five gates are a reusable handoff framework, not a requirement for one application or file format. Real-time engines, virtual production and procedural assets need dedicated checks.
- The 96 frames come from 4 seconds × 24 fps. The shot, versions and sampling settings are a constructed exercise, not a performance benchmark, client case or compatibility promise.
- Values such as 16 samples and 640 × 360 explain test order, not universal quality thresholds. Delivery rules decide final sampling, denoising and passes.
- Extreme-pose rig tests cannot prove every in-between is clear. Animation acceptance cannot replace directorial approval of performance, composition and pacing.
- Official documentation checks terminology and concepts, not the actual result of this constructed shot. Accept on locked versions, target devices, the colour path and the delivery specification.

## Go deeper: for people already shooting

Carry the shot record into production with the animatic and retrospective. Read [Animatic Pipeline: Voice, Timing, Board](https://animation.tvcn.org/article/animatic-pipeline/) when voice, timing or shot changes come first, [Animation Case: From Board to Final](https://animation.tvcn.org/article/animation-case/) to trace a shot from boards to final, and [Documentary Template: One Person, One Thing, One Change](https://formats.tvcn.org/article/documentary-template/) to constrain character, event and change.

<!-- DEEP_DIVE_END -->



<figure class="article-photo" data-media-id="photo-animation-animation-filming-machine-desk-top-2023-09-14" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-animation-filming-machine-desk-top-2023-09-14-400.webp 640w, /assets/media/derived/photo-animation-animation-filming-machine-desk-top-2023-09-14-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-animation-filming-machine-desk-top-2023-09-14-800.webp" alt="Licensed stock context photo related to The 3D Pipeline: Blockout to Render (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: The 3D Pipeline: Blockout to Render. <span class="media-credit">Photo: Asanagi · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-12" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-12-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-12-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-12-800.webp" alt="Licensed stock context photo related to The 3D Pipeline: Blockout to Render (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: The 3D Pipeline: Blockout to Render. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
To see why the pipeline is split into these gates, read [Animation History: from cel to 3D](https://context.tvcn.org/en/article/animation-history/) first.

## References and further reading

- [S62] [Blender Official Manual](https://docs.blender.org/manual/en/latest/). The source entry carries forward the site's 2026-11-26 access record; the use mapping was updated on 2026-11-28. Checks scene files, linked resources, relative paths, proxy display and rendering terminology. It is not an industry standard for the five gates and does not support this constructed shot's performance or aesthetic result. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe After Effects official guide](https://helpx.adobe.com/after-effects/user-guide.html). The source entry carries forward the site's 2026-11-26 access record; the use mapping was updated on 2026-11-28. Checks output module, render queue, image sequences and downstream output checks. It does not support rig, animation or lighting judgements and does not replace target-path testing. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

Method note: the five gates, handoffs and record fields are a reusable TVCN constructed exercise. No client-project or render count is claimed. Frame counts come from arithmetic; settings and filenames are examples. Record actual versions, dependencies, problems and retests for each project.

<!-- SOURCES_END -->

