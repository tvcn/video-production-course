---
id: animation.3d.modeling.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.3d.modeling
translation_status: ai_edited
title: 'Modeling: Silhouette Before Polygons'
summary: Read the silhouette before polygon count. A wrong outline stays wrong at
 any density.
slug: modeling
aliases:
- modeling
canonical_site: animation
canonical_path: /en/article/modeling/
status: published
diagram: /images/diagrams/en/modeling.svg
diagram_alt: 'Structure diagram for Modeling: Silhouette Before Polygons.'
diagram_caption: 'How Modeling: Silhouette Before Polygons works, step by step: Render the model black and check the silhouette; after that, Subdivide only after the outline identifies the character.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Animation Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.3d.render, animation.3d.rigging, formats.documentary.documentary-template]
source_kind: sourced
sources:
- S62
- S59
- S63
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "keyframes", "generation"]
---
<p>Check the silhouette: fill the model black—can you still recognize the character? Then thickness: bevels at edges, volume at joints. If the silhouette fails, detail will not identify it.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="modeling-core">
 <img src="/images/diagrams/en/modeling.svg" alt="Structure diagram for Modeling: Silhouette Before Polygons.">
 <figcaption>How Modeling: Silhouette Before Polygons works, step by step: Render the model black and check the silhouette; after that, Subdivide only after the outline identifies the character.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-modeling-deep-check">
 <img src="/images/diagrams/en/animation-modeling-check-en.svg" width="1280" height="720" alt="Modeling: Silhouette Before Polygons three-step field check diagram">
</figure>

## What the rig needs
<p><strong>Read the silhouette before polygon count. A wrong outline stays wrong at any density.</strong></p>

## Modeling protects silhouette and thickness

<p>Start with big planes, add edges gradually; do not begin with pores. Every detail pass returns to the silhouette check.</p>

<p><strong>Modeling: silhouette, topology, UV — in that order</strong></p>
<p>The first acceptance test for a model is not polygon count; it is silhouette. Put it on a black background. If the outline does not tell you what it is, clean topology will not save it.</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>Stage</th><th>Check</th><th>Cost to redo</th></tr></thead><tbody>
<tr><td>Silhouette</td><td>Front, side, back</td><td>Low; adjust the big forms</td></tr>
<tr><td>Topology</td><td>Joint loops, bend test</td><td>Medium; rewire</td></tr>
<tr><td>UV</td><td>Seam placement, texel density</td><td>High; re-unwrap</td></tr>
<tr><td>Detail</td><td>Bevels, wear, bumps</td><td>Highest; found after baking</td></tr>
</tbody></table></div>
<h3>Project-level checks</h3>
<ol><li>Block out proportions and camera relationship before topology. Do not sculpt detail on wrong proportions.</li><li>Use at least three edge loops at joints; test elbow, knee and shoulder separately instead of relying on a smooth modifier.</li><li>Hide UV seams in less visible places; unify texel density with a checker; name multiple UV sets.</li><li>Bevel late, but before baking. Bevel after baking and the normals no longer match.</li></ol>
<p>If a model appears for two seconds and is not in close-up, skip the full high-poly pipeline. Use a mid-poly model plus normal maps and give the time to the shot.</p>

## Scope and limits

<p>Polygon count is not precision. Round what should be round, hard what should be hard; polygons in unseen places only slow render.</p>
<ul><li>Do not fix a silhouette with subdivision; more polygons will not make it recognizable</li></ul>

## How to do it

<ol><li>Render the model black and check the silhouette.</li><li>Subdivide only after the outline identifies the character.</li><li>Allocate polygons by shot distance: more close, fewer far.</li></ol>

## Worked example

<p>Teaching run, not field evidence: take a small test job through "Modeling: Silhouette Before Polygons" in 3 moves — Render the model black and check the silhouette; Subdivide only after the outline identifies the character; Allocate polygons by shot distance: more close, fewer far. After export, confirm The black silhouette identifies the character without color or texture. If this misses on "Modeling: Silhouette Before Polygons", repeat the step that owns the check.</p>

## Reusable output

<a href="../../assets/templates/modeling-record.en.md" download>Download the Modeling: Silhouette Before Polygons work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | The black silhouette identifies the character without color or texture. | Pass / fail, with date |
| Check 2 | Subdivision happens after silhouette approval, not before. | Pass / fail, with date |
| Check 3 | Close shots carry more polygons than wide shots by plan. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Modeling protects silhouette and thickness" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check terminology and method against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
