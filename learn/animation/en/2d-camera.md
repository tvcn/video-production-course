---
id: animation.2d.2d-camera.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.2d.2d-camera
translation_status: reviewed
title: '2D Camera: Pan and Multiplane'
summary: A 2D camera is not one big pan; multiple layers at different speeds create
  space.
slug: 2d-camera
aliases:
- 2d-camera
canonical_site: animation
canonical_path: /en/article/2d-camera/
status: published
diagram: /images/diagrams/en/2d-camera.svg
diagram_alt: 'Structure diagram for 2D Camera: Pan and Multiplane.'
diagram_caption: Watch "Split the background into far mountain, midground, near" and
  "Pan at speeds of 1:2:4."; judge whether the speed split between foreground, midground
  and background reads in one move.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Animation Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.2d.2d-compositing, animation.3d.3d-pipeline, formats.documentary.documentary-template]
sources:
- S63
- S62
- S59
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<p>Camera moves in 2D start with layer layout: foreground, middle and background on separate planes, moving at different speeds to create space. Move them together and the audience sees a sliding drawing.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="2d-camera-core">
  <img src="/images/diagrams/en/2d-camera.svg" alt="Structure diagram for 2D Camera: Pan and Multiplane.">
  <figcaption>Watch "Split the background into far mountain, midground, near" and "Pan at speeds of 1:2:4."; judge whether the speed split between foreground, midground and background reads in one move.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-2d-camera-deep-check">
  <img src="/images/diagrams/en/animation-2d-camera-check-en.svg" width="1280" height="720" alt="2D Camera: Pan and Multiplane three-step field check diagram">
  <figcaption>Compare these three checks before starting: Split the background into far mountain; Pan at speeds of 1. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:For a push-in, decide whether to move the camera or scale the layer

Conclusion:A 2D camera is not one big pan; multiple layers at different speeds create space.

<p><strong>A 2D camera is a stage, not a 3D scene</strong></p>
<p>For a push-in, decide whether to move the camera or scale the layer; scaling softens, camera movement stays sharp.</p>

<p><strong>A 2D camera is not a zoom; it is layered parallax</strong></p>
<p>The point of a 2D camera move is not to push the whole image closer, but to move foreground, midground and background at different speeds. The speed difference creates space. Without layers, even a large move looks like a flat image scaling.</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>Layer</th><th>Speed</th><th>Common error</th></tr></thead><tbody>
<tr><td>Foreground</td><td>Fastest; may leave frame</td><td>Scales with background, loses occlusion</td></tr>
<tr><td>Midground</td><td>Medium; carries subject</td><td>Motion blur points the wrong way</td></tr>
<tr><td>Background</td><td>Slowest; needs overscan</td><td>Edges show after scaling</td></tr>
</tbody></table></div>
<h3>Project-level checks</h3>
<ol><li>Build the background at twice final size to give the camera room. Do not push a final-size plate.</li><li>Use two or three camera keyframes with ease in/out. Linear keys feel like a conveyor belt.</li><li>Tune motion blur per layer and speed; foreground and background should not share one setting.</li><li>Toggle each layer before output; check blank edges, seams and repeated texture.</li></ol>
<p>For acceptance, watch the film at 50%. If space remains, the layers work. If it only "gets bigger," return to layer speed.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Split the background into far, middle, and near layers and pan them at 1:2:4 speed | A 2D camera cannot replace perspective. If layer scale is wrong, complex moves still look like paper; draw the space first |
| Field conditions | Field practice: Build the background at twice final size to give the camera room | Do not pan the whole image at one speed; equal layers flatten the space |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>A 2D camera cannot replace perspective. If layer scale is wrong, complex moves still look like paper; draw the space first.</p>

## Do this

<p>Split the background into far, middle, and near layers and pan them at 1:2:4 speed. Keep the character on its own layer, still.</p>

<p>2D camera moves are not one flat pan; layers at different speeds create space.</p><ol><li>Split the background into far mountain, midground, near trees.</li><li>Pan at speeds of 1:2:4.</li><li>Keep the character on a separate layer, still or with a small follow.</li></ol>

## Worked example

Conditions: A 2D camera is not one big pan;

| Step | Operation | Observable result |
|---|---|---|
| 1 | Build the background at twice final size to give the camera room. Do not push a final-size plate | Far, mid, and near layers move at different speeds near 1:2:4 |
| 2 | Use two or three camera keyframes with ease in/out. Linear keys feel like a conveyor belt | The character layer is separate and does not slide with the background |
| 3 | Tune motion blur per layer and speed; foreground and background should not share one setting | One pan shows near-fast, far-slow parallax. |
| 4 | Toggle each layer before output; check blank edges, seams and repeated texture | Far, mid, and near layers move at different speeds near 1:2:4 |

Recompute: set 3 layers at far, mid and near with a 1:2:4 speed ratio, and pass after 1 pan shows fast foreground and slow background with 0 slides of the character layer.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| A 2D camera cannot replace perspective. | Split the background into far mountain, midground, near trees. | Pan at speeds of 1:2:4. | Far, mid, and near layers move at different speeds near 1:2:4 |
| Do not pan the whole image at one speed; equal layers flatten the space | Keep the character on a separate layer, still or with a small follow | Check 1 is only staged ("Far, mid, and near layers move at different speeds near 1:2:4 | The character layer is separate and does not slide with the background |
| A 2D camera is not one big pan; | For a push-in, decide whether to move the camera or scale the layer | Do not pan the whole image at one speed; equal layers flatten the space | One pan shows near-fast, far-slow parallax. |

## Failure and fix

<p>Do not pan the whole image at one speed; equal layers flatten the space.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("Far, mid, and near layers move at different speeds near 1:2:4"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("The character layer is separate and does not slide with the background"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not pan the whole image at one speed; equal layers flatten the space.</li></ul>

## Reusable output

<a href="../../assets/templates/2d-camera-record.en.md" download>Download the 2D Camera: Pan and Multiplane work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "A 2D camera cannot replace perspective.", with "Split the background into far mountain, midground, near trees." as the first action and "Far, mid, and near layers move at different speeds near 1:2:4" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Split the background into far mountain, midground, near trees.". If any of the three items does not match, return to step one and write down why.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Far, mid, and near layers move at different speeds near 1:2:4.</li><li><strong>2.</strong> The character layer is separate and does not slide with the background.</li><li><strong>3.</strong> One pan shows near-fast, far-slow parallax.</li></ul>

<ul><li>Far, mid, and near layers move at different speeds near 1:2:4.</li><li>The character layer is separate and does not slide with the background.</li><li>One pan shows near-fast, far-slow parallax.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong>Condition: three layers (leaves, character, wall) in a 2-second push-in. Action: version A moves the 2D camera, version B scales the layer. Pass signal: in A the layers move at different speeds and edges stay sharp. Failure: B looks soft and flat. Next: delete B and redo the 2 seconds with camera movement.</p>



<figure class="article-photo" data-media-id="photo-animation-ever-glory-publishing-booth-information-desk-and-exi" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-ever-glory-publishing-booth-information-desk-and-exi-400.webp 640w, /assets/media/derived/photo-animation-ever-glory-publishing-booth-information-desk-and-exi-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-ever-glory-publishing-booth-information-desk-and-exi-800.webp" alt="Licensed stock context photo related to 2D Camera: Pan and Multiplane (not a test of this page)" width="1280" height="848" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: 2D Camera: Pan and Multiplane. <span class="media-credit">Photo: Wikimedia Commons contributor · CC0-1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-1" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-1-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-1-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-1-800.webp" alt="Licensed stock context photo related to 2D Camera: Pan and Multiplane (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: 2D Camera: Pan and Multiplane. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Sequence Board: Shoot the Scene, Not the Script](https://story.tvcn.org/en/article/sequence-board/) upstream, [Camera move: handheld, stabiliser, coverage](https://shoot.tvcn.org/en/article/deep-camera-move/) downstream and [2D Compositing: Separate Background, Character, Light](https://animation.tvcn.org/en/article/2d-compositing/) sideways.

## References and further reading

- [S63] [Toon Boom: Documentation](https://docs.toonboom.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "A 2D camera is a stage, not a 3D scene" section against Toon Boom documentation, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · No public snapshot (checked 2026-12-16)
- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Limits" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "A 2D camera is not a zoom; it is layered parallax" section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->

