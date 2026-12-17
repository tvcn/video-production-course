---
id: animation.3d.materials.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.3d.materials
translation_status: reviewed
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
diagram_caption: Watch "Test three spheres under one light with roughness" and "Compare
  highlight size and edge softness."; judge whether the speed split between foreground,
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
related: [animation.motion-graphics.mg-infographic, animation.motion-graphics.mg-rhythm, formats.documentary.documentary-template]
source_kind: sourced
sources:
- S62
- S59
- S59
---
<!-- DEEP_DIVE_START -->
<p>Do not start with "metal" or "wood"; start with behavior: reflection sharpness, roughness, edge translucency, dents. The same "metal" can be mirror, brushed or rusted. The difference is behavior, not the label.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="materials-core">
  <img src="/images/diagrams/en/materials.svg" alt="Structure diagram for Materials: Roughness and Specular.">
  <figcaption>Watch "Test three spheres under one light with roughness" and "Compare highlight size and edge softness."; judge whether the speed split between foreground, midground and background reads in one move.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-materials-deep-check">
  <img src="/images/diagrams/en/animation-materials-check-en.svg" width="1280" height="720" alt="Materials: Roughness and Specular three-step field check diagram">
  <figcaption>Compare these three checks before starting: Test three spheres under one light with…; Compare highlight size and edge softness. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Test with a gray ball and a grid: check reflection, roughness and normal

Conclusion:Roughness and specular decide plastic, wood, or metal before texture maps.

<p><strong>Ask what the surface does before naming it</strong></p>
<p>Test with a gray ball and a grid: check reflection, roughness and normal; set those three before color.</p>

<p><strong>Materials: scale first, roughness second</strong></p>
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

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Under one light, test three spheres with roughness from 0 | Materials cannot save a model. Without thickness, seams and bevels, the best texture still looks like paper. Fix shape first |
| Field conditions | Field practice: Place a known-size reference (coin, A4 sheet) in the scene and calibrate texture repeats first | Do not hide material with texture; wrong roughness looks like paper no matter the map |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>Materials cannot save a model. Without thickness, seams and bevels, the best texture still looks like paper. Fix shape first.</p>

## Do this

<p>Under one light, test three spheres with roughness from 0.2 to 0.8 and watch the highlight size. Set the material before adding texture.</p>

<p>Materials set roughness and specular before texture; those two decide plastic, wood, or metal.</p><ol><li>Test three spheres under one light with roughness from 0.2 to 0.8.</li><li>Compare highlight size and edge softness.</li><li>Lock the material before adding texture.</li></ol>

## Worked example

Conditions: Roughness and specular decide plastic

| Step | Operation | Observable result |
|---|---|---|
| 1 | Place a known-size reference (coin, A4 sheet) in the scene and calibrate texture repeats first | Three spheres show clearly different highlight sizes under one light. |
| 2 | Use a grayscale roughness map, not one value. Paint oil, dry and worn areas separately | The difference between 0.2 and 0.8 roughness is nameable, not just color |
| 3 | Start normal strength at 0.3 and add gradually; maxed-out normals darken edges | Texture is added after material approval and does not hide highlight issues |
| 4 | Judge materials under final lighting, not default HDRI. Change the light and the material reads differently | Three spheres show clearly different highlight sizes under one light. |

Recompute: test 3 spheres under 1 lamp with roughness from 0.2 to 0.8; state the highlight difference between the 0.2 and 0.8 balls before applying 1 texture.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Materials cannot save a model. | Test three spheres under one light with roughness from 0.2 to 0 | Compare highlight size and edge softness. | Three spheres show clearly different highlight sizes under one light. |
| Do not hide material with texture; wrong roughness looks like paper no matter the map | Lock the material before adding texture. | Check 1 is only staged ("Three spheres show clearly different highlight sizes under one light | The difference between 0.2 and 0.8 roughness is nameable, not just color |
| Roughness and specular decide plastic | Test with a gray ball and a grid: check reflection, roughness and normal | Do not hide material with texture; wrong roughness looks like paper no matter the map | Texture is added after material approval and does not hide highlight issues |

## Failure and fix

<p>Do not hide material with texture; wrong roughness looks like paper no matter the map.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("Three spheres show clearly different highlight sizes under one light"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("The difference between 0.2 and 0.8 roughness is nameable, not just color"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not hide material with texture; wrong roughness looks like paper no matter the map.</li></ul>

## Reusable output

<a href="../../assets/templates/materials-record.en.md" download>Download the Materials: Roughness and Specular work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Materials cannot save a model.", with "Test three spheres under one light with roughness from 0.2 to 0" as the first action and "Three spheres show clearly different highlight sizes under one light." as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Test three spheres under one light with roughness from 0.2 to 0.8.". If any of the three items does not match, return to step one and write down why.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Three spheres show clearly different highlight sizes under one light.</li><li><strong>2.</strong> The difference between 0.2 and 0.8 roughness is nameable, not just color.</li><li><strong>3.</strong> Texture is added after material approval and does not hide highlight issues.</li></ul>

<ul><li>Three spheres show clearly different highlight sizes under one light.</li><li>The difference between 0.2 and 0.8 roughness is nameable, not just color.</li><li>Texture is added after material approval and does not hide highlight issues.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong>Condition: a grey sphere and a checker grid. Action: move roughness from 0.2 to 0.8 and watch only the highlight size. Pass signal: you can say which sphere reads as plastic and which as matte. Failure: applying texture first hides the material difference. Next: remove the texture, settle roughness on the grey sphere, then map it.</p>

<figure class="article-photo" data-media-id="photo-animation-jar-blue-and-white-porcelain-with-design-of-chin" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-jar-blue-and-white-porcelain-with-design-of-chin-400.webp 640w, /assets/media/derived/photo-animation-jar-blue-and-white-porcelain-with-design-of-chin-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-jar-blue-and-white-porcelain-with-design-of-chin-800.webp" alt="Licensed stock context photo related to Materials: Roughness and Specular (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Materials: Roughness and Specular. <span class="media-credit">Photo: Wikimedia Commons contributor · CC-BY-SA-4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Media Literacy: Five Questions for Any Video](https://context.tvcn.org/en/article/media-literacy/) upstream, [False Color: Find the Clip at a Glance](https://shoot.tvcn.org/en/article/false-color/) downstream and [Layout: Camera and Asset Handoff](https://animation.tvcn.org/en/article/layout/) sideways.

## References and further reading

- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Materials: scale first, roughness second" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Ask what the surface does before naming it" section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->

