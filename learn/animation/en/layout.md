---
id: animation.3d.layout.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.3d.layout
translation_status: ai_edited
title: 'Layout: Camera and Asset Handoff'
summary: Layout locks camera, scale, and asset versions before animation. A vague
 handoff makes animators guess.
slug: layout
aliases:
- layout
canonical_site: animation
canonical_path: /en/article/layout/
status: published
diagram: /images/diagrams/en/layout.svg
diagram_alt: 'Structure diagram for Layout: Camera and Asset Handoff.'
diagram_caption: 'This figure maps Layout: Camera and Asset Handoff in order — Lock three things: camera, character scale, asset version; then Write the version number in the file header.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Animation Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.3d.lighting-3d, animation.2d.loop-cycle, formats.documentary.documentary-template]
source_kind: sourced
sources:
- S62
- S59
- S59
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "keyframes", "generation"]
---
<p>3D layout is not pretty placement. Draw the ground line, camera height and focal length first, then the character. With those three, space exists. Wrong scale makes later animation look pasted on.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="layout-core">
 <img src="/images/diagrams/en/layout.svg" alt="Structure diagram for Layout: Camera and Asset Handoff.">
 <figcaption>This figure maps Layout: Camera and Asset Handoff in order — Lock three things: camera, character scale, asset version; then Write the version number in the file header.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-layout-deep-check">
 <img src="/images/diagrams/en/animation-layout-check-en.svg" width="1280" height="720" alt="Layout: Camera and Asset Handoff three-step field check diagram">
</figure>

## The frame-by-frame answer
<p><strong>Layout locks camera, scale, and asset versions before animation. A vague handoff makes animators guess.</strong></p>

## Layout starts with camera and ground

<p>Block a playblast with simple boxes, check occlusion and silhouette; do not add detail.</p>

## Layout: turn a shot into a handoffable space

<p>Layout is not pretty composition. It fixes camera, blocking, scale and motion path so the next person does not guess. A usable layout shot can be picked up by another animator.</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>Delivery</th><th>Must state</th><th>Common gap</th></tr></thead><tbody>
<tr><td>Camera</td><td>Lens, position, path, frame count</td><td>A still composition with no move</td></tr>
<tr><td>Character</td><td>Blocking, facing, eye line, scale</td><td>Scale does not match set</td></tr>
<tr><td>Set</td><td>Movable props, occlusion</td><td>Foreground hides subject</td></tr>
<tr><td>Time</td><td>Shot length, key action beats</td><td>Animator invents the rhythm</td></tr>
</tbody></table></div>
<h3>Project-level checks</h3>
<ol><li>Start with a grayscale blockout. Confirm silhouette and space before detail.</li><li>Mark camera move with three keys: start, middle, end. "Push in" is not a path.</li><li>Mark foot contact with the ground; floating feet are the most common layout failure.</li><li>Give animation, lighting and comp a shot-to-asset map so same-name assets do not overwrite each other.</li></ol>
<p>Review at final frame rate, not on stills. A beautiful still with bad motion means the layout path is wrong.</p>

## Scope and limits

<p>Layout is not the final shot. It can be rough, but camera, scale and timing must be locked; changing them later is the most expensive fix.</p>
<ul><li>Do not leave the camera live in layout; changing it after animation starts is rework</li></ul>

## How to do it

<ol><li>Lock three things: camera, character scale, asset version.</li><li>Write the version number in the file header.</li><li>Animate to the layout without changing the camera.</li></ol>

## Worked example

<p>Sample dry run for "Layout: Camera and Asset Handoff" (illustrative only): (1) Lock three things: camera, character scale, asset version. (2) Write the version number in the file header. (3) Animate to the layout without changing the camera. Check Camera, character scale, and asset version are locked and versioned. If the check fails for "Layout: Camera and Asset Handoff", redo the related step rather than hiding the gap.</p>

## Reusable output

<a href="../../assets/templates/layout-record.en.md" download>Download the Layout: Camera and Asset Handoff work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Camera, character scale, and asset version are locked and versioned. | Pass / fail, with date |
| Check 2 | The file header shows version and dependencies so animators do not guess. | Pass / fail, with date |
| Check 3 | Animation does not change the camera and the final shot matches layout. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Layout starts with camera and ground" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check terminology and method against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
