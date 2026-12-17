---
id: animation.3d.layout.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.3d.layout
translation_status: reviewed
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
diagram_caption: 'Watch "Lock three things: camera, character scale, asset version."
  and "Write the version number in the file header."; judge whether the speed split
  between foreground, midground and background reads in one move.'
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
---
<!-- DEEP_DIVE_START -->
<p>3D layout is not pretty placement. Draw the ground line, camera height and focal length first, then the character. With those three, space exists. Wrong scale makes later animation look pasted on.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="layout-core">
  <img src="/images/diagrams/en/layout.svg" alt="Structure diagram for Layout: Camera and Asset Handoff.">
  <figcaption>Watch "Lock three things: camera, character scale, asset version." and "Write the version number in the file header."; judge whether the speed split between foreground, midground and background reads in one move.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-layout-deep-check">
  <img src="/images/diagrams/en/animation-layout-check-en.svg" width="1280" height="720" alt="Layout: Camera and Asset Handoff three-step field check diagram">
  <figcaption>Compare these three checks before starting: Lock three things; Write the version number in the file header. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Block a playblast with simple boxes, check occlusion and silhouette; do not add detail

Conclusion:Layout locks camera, scale, and asset versions before animation. A vague handoff makes animators guess.

<p><strong>Layout starts with camera and ground</strong></p>
<p>Block a playblast with simple boxes, check occlusion and silhouette; do not add detail.</p>

<p><strong>Layout: turn a shot into a handoffable space</strong></p>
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

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Lock three things before handoff: camera, character scale, and asset version | Layout is not the final shot. It can be rough, but camera, scale and timing must be locked; changing them later is the most expensive fix |
| Field conditions | Field practice: Start with a grayscale blockout | Do not leave the camera live in layout; changing it after animation starts is rework |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>Layout is not the final shot. It can be rough, but camera, scale and timing must be locked; changing them later is the most expensive fix.</p>

## Do this

<p>Lock three things before handoff: camera, character scale, and asset version. Put the version in the file header and animate to the layout.</p>

<p>Layout locks camera, proportion, and asset version before handoff; unclear handoff makes animators guess.</p><ol><li>Lock three things: camera, character scale, asset version.</li><li>Write the version number in the file header.</li><li>Animate to the layout without changing the camera.</li></ol>

## Worked example

Conditions: Layout locks camera

| Step | Operation | Observable result |
|---|---|---|
| 1 | Start with a grayscale blockout. Confirm silhouette and space before detail | Camera, character scale, and asset version are locked and versioned. |
| 2 | Mark camera move with three keys: start, middle, end. "Push in" is not a path | The file header shows version and dependencies so animators do not guess |
| 3 | Mark foot contact with the ground; floating feet are the most common layout failure | Animation does not change the camera and the final shot matches layout |
| 4 | Give animation, lighting and comp a shot-to-asset map so same-name assets do not overwrite each other | Camera, character scale, and asset version are locked and versioned. |

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 2, 3, 4 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

Worked example: a 1920 by 1080 frame with 40 pixels margin leaves 1840 by 1000 pixels; 3 layers move at 24 fps.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Layout is not the final shot. | Lock three things: camera, character scale, asset version. | Write the version number in the file header. | Camera, character scale, and asset version are locked and versioned. |
| Do not leave the camera live in layout; changing it after animation starts is rework | Animate to the layout without changing the camera. | Check 1 is only staged ("Camera, character scale, and asset version are locked and versioned | The file header shows version and dependencies so animators do not guess |
| Layout locks camera | Block a playblast with simple boxes, check occlusion and silhouette; do not add detail. | Do not leave the camera live in layout; changing it after animation starts is rework | Animation does not change the camera and the final shot matches layout |

## Failure and fix

<p>Do not leave the camera live in layout; changing it after animation starts is rework.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("Camera, character scale, and asset version are locked and versioned"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("The file header shows version and dependencies so animators do not guess"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not leave the camera live in layout; changing it after animation starts is rework.</li></ul>

## Reusable output

<a href="../../assets/templates/layout-record.en.md" download>Download the Layout: Camera and Asset Handoff work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Layout is not the final shot.", with "Lock three things: camera, character scale, asset version." as the first action and "Camera, character scale, and asset version are locked and versioned." as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Lock three things: camera, character scale, asset version.". If any of the three items does not match, return to step one and write down why.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Camera, character scale, and asset version are locked and versioned.</li><li><strong>2.</strong> The file header shows version and dependencies so animators do not guess.</li><li><strong>3.</strong> Animation does not change the camera and the final shot matches layout.</li></ul>

<ul><li>Camera, character scale, and asset version are locked and versioned.</li><li>The file header shows version and dependencies so animators do not guess.</li><li>Animation does not change the camera and the final shot matches layout.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong>Condition: simple blocks and a playblast. Action: lock camera, proportions and asset version, then check occlusion and silhouette. Pass signal: silhouettes read clearly and occlusion is decidable at block stage. Failure: an unclear handoff leaves the animator guessing camera and version. Next: write the camera number, proportions and asset version into the handoff sheet.</p>



<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-2-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-2-800.webp" alt="Licensed stock context photo related to Layout: Camera and Asset Handoff (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Layout: Camera and Asset Handoff. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-7" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-7-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-7-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-7-800.webp" alt="Licensed stock context photo related to Layout: Camera and Asset Handoff (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Layout: Camera and Asset Handoff. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [You Have No Coverage](https://tvcn.org/en/article/method-no-coverage/) upstream, [Archive and Asset Reuse: Make the Next Film Faster](https://post.tvcn.org/en/article/archive-reuse/) downstream and [Asset Handoff: Names, Versions, Cache](https://animation.tvcn.org/en/article/asset-handoff/) sideways.

## References and further reading

- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Layout starts with camera and ground" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Limits" section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->

