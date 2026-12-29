---
id: animation.3d.lighting-3d.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.3d.lighting-3d
translation_status: ai_edited
title: '3D Lighting: Three Points and HDRI'
summary: Use key, fill, and rim to build structure, then HDRI for environment. Reverse
 the order and space flattens.
slug: lighting-3d
aliases:
- lighting-3d
canonical_site: animation
canonical_path: /en/article/lighting-3d/
status: published
diagram: /images/diagrams/en/lighting-3d.svg
diagram_alt: 'Structure diagram for 3D Lighting: Three Points and HDRI.'
diagram_caption: 'The diagram lays out 3D Lighting: Three Points and HDRI as a working sequence: first, Turn off HDRI and shape with the key only; next, Add fill and rim.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Animation Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.2d.loop-cycle, animation.3d.materials, formats.documentary.documentary-template]
source_kind: sourced
sources:
- S62
- S59
- S59
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "generation"]
---
<p>3D lighting is not filling a scene with light. Set one key direction so shadows explain space; use ambient and fill to control contrast. Even a realistic material looks like a texture map when the key is wrong.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="lighting-3d-core">
 <img src="/images/diagrams/en/lighting-3d.svg" alt="Structure diagram for 3D Lighting: Three Points and HDRI.">
 <figcaption>The diagram lays out 3D Lighting: Three Points and HDRI as a working sequence: first, Turn off HDRI and shape with the key only; next, Add fill and rim.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-lighting-3d-deep-check">
 <img src="/images/diagrams/en/animation-lighting-3d-check-en.svg" width="1280" height="720" alt="3D Lighting: Three Points and HDRI three-step field check diagram">
</figure>

## What the rig needs
<p><strong>Use key, fill, and rim to build structure, then HDRI for environment. Reverse the order and space flattens.</strong></p>

## 3D lighting starts with key direction, then materials

<p>For every added light, name the real source it replaces; if none, delete it. Keep light layers separable for comparison.</p>

## 3D lighting: key light first, atmosphere later

<p>The most common 3D lighting mistake is adding atmosphere before the key. Volumetrics, glow and depth of field erase direction. The order is key → fill → rim → environment → atmosphere.</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>Layer</th><th>Role</th><th>Check</th></tr></thead><tbody>
<tr><td>Key</td><td>Sets time and direction</td><td>Do shadows fall one way?</td></tr>
<tr><td>Fill</td><td>Controls contrast</td><td>Shadow detail without milkiness</td></tr>
<tr><td>Rim</td><td>Separates subject from background</td><td>Edges not blown</td></tr>
<tr><td>Environment</td><td>Reflection and sky</td><td>HDRI matches the set</td></tr>
</tbody></table></div>
<h3>Project-level checks</h3>
<ol><li>Turn off all atmosphere and judge the silhouette on key light alone. If the silhouette fails, atmosphere cannot save it.</li><li>Use one lighting rig across shots; record why a shot needs a special light.</li><li>Render reflection and refraction as a separate pass so post can adjust. Baking them into beauty locks them.</li><li>Check 10% gray and skin, not "brightness"; expose for the midtones.</li></ol>
<p>If render time runs short, cut atmosphere passes before key-light samples. Key noise ruins the whole shot.</p>

## Scope and limits

<p>HDRI is not universal. Interiors, night and hard directional light need manual lamps; an environment map alone goes flat and shadows scatter.</p>
<ul><li>Do not start with HDRI; environment light hides the form</li></ul>

## How to do it

<ol><li>Turn off HDRI and shape with the key only.</li><li>Add fill and rim.</li><li>Bring HDRI in at 20 to 30 percent to fill the environment.</li></ol>

## Worked example

<p>Illustrative pass for "3D Lighting: Three Points and HDRI": first Turn off HDRI and shape with the key only; next Add fill and rim; finally Bring HDRI in at 20 to 30 percent to fill the environment. Inspect the output against this pass signal: With HDRI off, the key already defines form. Fix the source step for "3D Lighting: Three Points and HDRI" if the signal fails.</p>

## Reusable output

<a href="../../assets/templates/lighting-3d-record.en.md" download>Download the 3D Lighting: Three Points and HDRI work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | With HDRI off, the key already defines form. | Pass / fail, with date |
| Check 2 | Fill and rim do their jobs without flattening the key. | Pass / fail, with date |
| Check 3 | HDRI stays at 20 to 30 percent and does not take over. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "3D lighting starts with key direction, then materials" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check terminology and method against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
