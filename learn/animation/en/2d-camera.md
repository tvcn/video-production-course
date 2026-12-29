---
id: animation.2d.2d-camera.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.2d.2d-camera
translation_status: ai_edited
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
diagram_caption: 'Follow the arrows for 2D Camera: Pan and Multiplane: begin with Split the background into far mountain, midground, near trees; move on to Pan at speeds of 1:2:4.'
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
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "generation"]
---
<p>Camera moves in 2D start with layer layout: foreground, middle and background on separate planes, moving at different speeds to create space. Move them together and the audience sees a sliding drawing.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="2d-camera-core">
 <img src="/images/diagrams/en/2d-camera.svg" alt="Structure diagram for 2D Camera: Pan and Multiplane.">
 <figcaption>Follow the arrows for 2D Camera: Pan and Multiplane: begin with Split the background into far mountain, midground, near trees; move on to Pan at speeds of 1:2:4.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-2d-camera-deep-check">
 <img src="/images/diagrams/en/animation-2d-camera-check-en.svg" width="1280" height="720" alt="2D Camera: Pan and Multiplane three-step field check diagram">
</figure>

## The motion fix
<p><strong>A 2D camera is not one big pan; multiple layers at different speeds create space.</strong></p>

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

## Scope and limits

<p>A 2D camera cannot replace perspective. If layer scale is wrong, complex moves still look like paper; draw the space first.</p>
<ul><li>Do not pan the whole image at one speed; equal layers flatten the space</li></ul>

## How to do it

<ol><li>Split the background into far mountain, midground, near trees.</li><li>Pan at speeds of 1:2:4.</li><li>Keep the character on a separate layer, still or with a small follow.</li></ol>

## Worked example

<p>Dry-run example for "2D Camera: Pan and Multiplane" (not a measurement): begin with Split the background into far mountain, midground, near trees; then Pan at speeds of 1:2:4; then Keep the character on a separate layer, still or with a small follow. Verify one pass signal: Far, mid, and near layers move at different speeds near 1:2:4. For "2D Camera: Pan and Multiplane", a failed check sends you back to the source step, not to a post-production patch.</p>

## Reusable output

<a href="../../assets/templates/2d-camera-record.en.md" download>Download the 2D Camera: Pan and Multiplane work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Far, mid, and near layers move at different speeds near 1:2:4. | Pass / fail, with date |
| Check 2 | The character layer is separate and does not slide with the background. | Pass / fail, with date |
| Check 3 | One pan shows near-fast, far-slow parallax. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S63] [No Film School: How to Start a Video Production Company](https://nofilmschool.com/how-start-video-production-company) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "A 2D camera is a stage, not a 3D scene" section against Toon Boom documentation, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check terminology and method against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "A 2D camera is not a zoom; it is layered parallax" section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
