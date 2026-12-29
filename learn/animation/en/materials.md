---
id: animation.3d.materials.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.3d.materials
translation_status: ai_edited
title: 'Materials: Roughness and Specular'
summary: Roughness and specular decide plastic, wood, or metal before texture maps.
slug: materials
aliases:
- materials
canonical_site: animation
canonical_path: /en/article/materials/
status: published
diagram: /images/diagrams/en/materials.svg
diagram_alt: 'Structure diagram for Materials: Roughness and Specular.'
diagram_caption: 'How Materials: Roughness and Specular works, step by step: Test three spheres under one light with roughness from 0.2 to 0.8; after that, Compare highlight size and edge softness.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Animation Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.motion-graphics.mg-infographic, animation.motion-graphics.mg-rhythm, formats.documentary.documentary-template]
source_kind: sourced
sources:
- S62
- S59
- S59
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "keyframes", "generation"]
---
<p>Do not start with "metal" or "wood"; start with behavior: reflection sharpness, roughness, edge translucency, dents. The same "metal" can be mirror, brushed or rusted. The difference is behavior, not the label.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="materials-core">
 <img src="/images/diagrams/en/materials.svg" alt="Structure diagram for Materials: Roughness and Specular.">
 <figcaption>How Materials: Roughness and Specular works, step by step: Test three spheres under one light with roughness from 0.2 to 0.8; after that, Compare highlight size and edge softness.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-materials-deep-check">
 <img src="/images/diagrams/en/animation-materials-check-en.svg" width="1280" height="720" alt="Materials: Roughness and Specular three-step field check diagram">
</figure>

## How this applies to the shot
<p><strong>Roughness and specular decide plastic, wood, or metal before texture maps.</strong></p>

## Ask what the surface does before naming it

<p>Test with a gray ball and a grid: check reflection, roughness and normal; set those three before color.</p>

## Materials: scale first, roughness second

<p>A material looks fake not because the texture is low resolution, but because its scale is wrong. Wood grain at one meter and at ten centimeters is not the same image. Without a scale reference, roughness is also wrong.</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>Material</th><th>Define first</th><th>Common error</th></tr></thead><tbody>
<tr><td>Wood</td><td>Grain direction, board width</td><td>One tile stretched across a wall</td></tr>
<tr><td>Metal</td><td>Brush direction, roughness</td><td>All mirror, reads as plastic</td></tr>
<tr><td>Cloth</td><td>Weave density, fold scale</td><td>Texture larger than folds</td></tr>
<tr><td>Skin</td><td>Pore scale, oily zones</td><td>One roughness for the whole face</td></tr>
</tbody></table></div>
<h3>Project-level checks</h3>
<ol><li>Place a known-size reference (coin, A4 sheet) in the scene and calibrate texture repeats first.</li><li>Use a grayscale roughness map, not one value. Paint oil, dry and worn areas separately.</li><li>Start normal strength at 0.3 and add gradually; maxed-out normals darken edges.</li><li>Judge materials under final lighting, not default HDRI. Change the light and the material reads differently.</li></ol>
<p>Before delivery, make a material contact sheet: one material under hard light, backlight and shadow, to prove it is not only working in one setup.</p>

## Scope and limits

<p>Materials cannot save a model. Without thickness, seams and bevels, the best texture still looks like paper. Fix shape first.</p>
<ul><li>Do not hide material with texture; wrong roughness looks like paper no matter the map</li></ul>

## How to do it

<ol><li>Test three spheres under one light with roughness from 0.2 to 0.8.</li><li>Compare highlight size and edge softness.</li><li>Lock the material before adding texture.</li></ol>

## Worked example

<p>Teaching run, not field evidence: take a small test job through "Materials: Roughness and Specular" in 3 moves — Test three spheres under one light with roughness from 0.2 to 0.8; Compare highlight size and edge softness; Lock the material before adding texture. After export, confirm Three spheres show clearly different highlight sizes under one light. If this misses on "Materials: Roughness and Specular", repeat the step that owns the check.</p>

## Reusable output

<a href="../../assets/templates/materials-record.en.md" download>Download the Materials: Roughness and Specular work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Three spheres show clearly different highlight sizes under one light. | Pass / fail, with date |
| Check 2 | The difference between 0.2 and 0.8 roughness is nameable, not just color. | Pass / fail, with date |
| Check 3 | Texture is added after material approval and does not hide highlight issues. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Materials: scale first, roughness second" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Ask what the surface does before naming it" section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
