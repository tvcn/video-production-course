---
id: animation.3d.modeling.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.3d.modeling
translation_status: reviewed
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
diagram_caption: Watch "Render the model black and check the silhouette." and "Subdivide
  only after the outline identifies the character."; judge whether the speed split
  between foreground, midground and background reads in one move.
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
---
<!-- DEEP_DIVE_START -->
<p>Check the silhouette: fill the model black—can you still recognize the character? Then thickness: bevels at edges, volume at joints. If the silhouette fails, detail will not identify it.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="modeling-core">
  <img src="/images/diagrams/en/modeling.svg" alt="Structure diagram for Modeling: Silhouette Before Polygons.">
  <figcaption>Watch "Render the model black and check the silhouette." and "Subdivide only after the outline identifies the character."; judge whether the speed split between foreground, midground and background reads in one move.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-modeling-deep-check">
  <img src="/images/diagrams/en/animation-modeling-check-en.svg" width="1280" height="720" alt="Modeling: Silhouette Before Polygons three-step field check diagram">
  <figcaption>Compare these three checks before starting: Render the model black and check the…; Subdivide only after the outline identifies…. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Start with big planes, add edges gradually; do not begin with pores

Conclusion:Read the silhouette before polygon count. A wrong outline stays wrong at any density.

<p><strong>Modeling protects silhouette and thickness</strong></p>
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

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Check the silhouette first: render the model black and see if the shape reads | Polygon count is not precision. Round what should be round, hard what should be hard; polygons in unseen places only slow render |
| Field conditions | Field practice: Block out proportions and camera relationship before topology | Do not fix a silhouette with subdivision; more polygons will not make it recognizable |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>Polygon count is not precision. Round what should be round, hard what should be hard; polygons in unseen places only slow render.</p>

## Do this

<p>Check the silhouette first: render the model black and see if the shape reads. Then subdivide and spend polygons by camera distance.</p>

<p>Modeling reads silhouette before polygon count; a wrong outline never looks right with more subdivisions.</p><ol><li>Render the model black and check the silhouette.</li><li>Subdivide only after the outline identifies the character.</li><li>Allocate polygons by shot distance: more close, fewer far.</li></ol>

## Worked example

Conditions: Read the silhouette before polygon count.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Block out proportions and camera relationship before topology. Do not sculpt detail on wrong proportions | The black silhouette identifies the character without color or texture. |
| 2 | Use at least three edge loops at joints; test elbow, knee and shoulder separately instead of relying on a smooth modifier | Subdivision happens after silhouette approval, not before. |
| 3 | Hide UV seams in less visible places; unify texel density with a checker; name multiple UV sets | Close shots carry more polygons than wide shots by plan. |
| 4 | Bevel late, but before baking. Bevel after baking and the normals no longer match | The black silhouette identifies the character without color or texture. |

Recompute: build 3 primary forms at 24 fps, rotate 1 full turn to check the silhouette, fix proportion before subdivision, and lock the shape within 10 minutes before materials.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Polygon count is not precision. | Render the model black and check the silhouette. | Subdivide only after the outline identifies the character. | The black silhouette identifies the character without color or texture. |
| Do not fix a silhouette with subdivision; more polygons will not make it recognizable | Allocate polygons by shot distance: more close, fewer far. | Check 1 is only staged ("The black silhouette identifies the character without color or texture | Subdivision happens after silhouette approval, not before. |
| Read the silhouette before polygon count. | Start with big planes, add edges gradually; do not begin with pores | Do not fix a silhouette with subdivision; more polygons will not make it recognizable | Close shots carry more polygons than wide shots by plan. |

## Failure and fix

<p>Do not fix a silhouette with subdivision; more polygons will not make it recognizable.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("The black silhouette identifies the character without color or texture"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("Subdivision happens after silhouette approval, not before"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not fix a silhouette with subdivision; more polygons will not make it recognizable.</li></ul>

## Reusable output

<a href="../../assets/templates/modeling-record.en.md" download>Download the Modeling: Silhouette Before Polygons work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Polygon count is not precision.", with "Render the model black and check the silhouette." as the first action and "The black silhouette identifies the character without color or texture." as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Render the model black and check the silhouette.". If any of the three items does not match, return to step one and write down why.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> The black silhouette identifies the character without color or texture.</li><li><strong>2.</strong> Subdivision happens after silhouette approval, not before.</li><li><strong>3.</strong> Close shots carry more polygons than wide shots by plan.</li></ul>

<ul><li>The black silhouette identifies the character without color or texture.</li><li>Subdivision happens after silhouette approval, not before.</li><li>Close shots carry more polygons than wide shots by plan.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong>Condition: a character model. Action: start with large forms and return to the silhouette view after each edge loop. Pass signal: the silhouette alone identifies the character and its thickness. Failure: starting with pore detail leaves a wrong outline no matter how much you subdivide. Next: strip the detail and rebuild the silhouette from large forms.</p>

<figure class="article-photo" data-media-id="photo-animation-body-motion-capture" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-body-motion-capture-400.webp 640w, /assets/media/derived/photo-animation-body-motion-capture-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-body-motion-capture-800.webp" alt="Licensed stock context photo related to Modeling: Silhouette Before Polygons (not a test of this page)" width="1280" height="857" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Modeling: Silhouette Before Polygons. <span class="media-credit">Photo: Raíssa Ruschel · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Table Read: Listen for Three Problems Only](https://story.tvcn.org/en/article/table-read/) upstream, [Keying: Edge First, Color Second](https://post.tvcn.org/en/article/keying/) downstream and [Blockout: Proportions and Camera First](https://animation.tvcn.org/en/article/blockout/) sideways.

## References and further reading

- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Modeling protects silhouette and thickness" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Limits" section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->

