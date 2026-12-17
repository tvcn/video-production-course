---
id: animation.2d.2d-compositing.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.2d.2d-compositing
translation_status: reviewed
title: '2D Compositing: Separate Background, Character, Light'
summary: Separate background, character, and light. Flattened layers force a full redraw for one change.
slug: 2d-compositing
aliases:
- 2d-compositing
canonical_site: animation
canonical_path: /en/article/2d-compositing/
status: published
diagram: /images/diagrams/en/2d-compositing.svg
diagram_alt: 'Structure diagram for 2D Compositing: Separate Background, Character, Light.'
diagram_caption: 'Watch "Use four layers: background, character, foreground, light effect." and "Grade each layer separately and keep shadows off"; judge whether the speed split between foreground, midground and background reads in one move.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Animation Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.3d.3d-pipeline, animation.pipeline.animatic-pipeline, formats.documentary.documentary-template]
source_kind: sourced
sources:
- S63
- S62
- S59

---
<!-- DEEP_DIVE_START -->
<p>The giveaway is inconsistent line weight and color. Unify stroke width, anti-aliasing and value range before lighting; adjust each layer separately, not with a global filter.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="2d-compositing-core">
  <img src="/images/diagrams/en/2d-compositing.svg" alt="Structure diagram for 2D Compositing: Separate Background, Character, Light.">
  <figcaption>Watch "Use four layers: background, character, foreground, light effect." and "Grade each layer separately and keep shadows off"; judge whether the speed split between foreground, midground and background reads in one move.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-2d-compositing-deep-check">
  <img src="/images/diagrams/en/animation-2d-compositing-check-en.svg" width="1280" height="720" alt="2D Compositing: Separate Background, Character, Light three-step field check diagram">
  <figcaption>Compare these three checks before starting: Use four layers; Grade each layer separately and keep shadows…. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Check with a comparison frame: foreground and background blacks and whites must match

Conclusion:Separate background, character, and light. Flattened layers force a full redraw for one change.

<p><strong>2D compositing aligns line and color first</strong></p>
<p>Check with a comparison frame: foreground and background blacks and whites must match; if not, it looks pasted on.</p>

<p><strong>2D compositing: fix edges, then color, then light</strong></p>
<p>Compositing problems are usually order problems, not "not enough effect." Color before edge work magnifies edge fringes. Light before edge work covers seams. The order is: clean plate → edge → color match → light → output.</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>Step</th><th>Check</th><th>Failure signal</th></tr></thead><tbody>
<tr><td>Edge</td><td>Inspect at 1:1 pixels</td><td>White/black fringe, jaggies</td></tr>
<tr><td>Color</td><td>Skin and sky within one scene</td><td>Foreground warmer or greener than background</td></tr>
<tr><td>Light</td><td>Light direction matches</td><td>Glow passes through an occluder</td></tr>
<tr><td>Output</td><td>Review at each delivery size</td><td>Edge vanishes small, seam shows large</td></tr>
</tbody></table></div>
<h3>Project-level checks</h3>
<ol><li>Toggle every element and make a list. One missing shadow or contact shadow makes the layer float.</li><li>Use the smallest edge setting, several light passes. One maxed-out pass eats detail.</li><li>Match color on neutral gray first, then skin. Eyes alone drift on a colored background.</li><li>Put the light pass on top but mask it behind foreground objects; otherwise light goes through walls.</li></ol>
<p>Before delivery, ask someone else to watch ten seconds and answer only "what floats?" After staring for hours, you stop seeing seams.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Use four layers: background, character, foreground, light effect | Compositing is not adding effects. No amount of effects fixes misaligned lines; align the base layers first |
| Field conditions | Field practice: Toggle every element and make a list | Do not draw everything on one layer; one change forces a full redraw |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>Compositing is not adding effects. No amount of effects fixes misaligned lines; align the base layers first.</p>

## Do this

<p>Use four layers: background, character, foreground, and light. Grade each separately and keep shadows off the character layer.</p>

<p>2D compositing separates background, character, foreground, and light; one flattened image means redrawing everything for one change.</p><ol><li>Use four layers: background, character, foreground, light effect.</li><li>Grade each layer separately and keep shadows off the character layer.</li><li>Composite position first, then light and shadow.</li></ol>

## Worked example

Conditions: Separate background

| Step | Operation | Observable result |
|---|---|---|
| 1 | Toggle every element and make a list. One missing shadow or contact shadow makes the layer float | Background, character, foreground, and light are separate layers with clear structure |
| 2 | Use the smallest edge setting, several light passes. One maxed-out pass eats detail | Shadows live on their own layer, not baked into the character |
| 3 | Match color on neutral gray first, then skin. Eyes alone drift on a colored background | Changing an action moves only the character layer; background and light stay |
| 4 | Put the light pass on top but mask it behind foreground objects; otherwise light goes through walls | Background, character, foreground, and light are separate layers with clear structure |

Recompute: split background, character, foreground and light into 4 layers with 1 grade each; move only 1 layer when the acting changes, with 0 repaints of background and light, matching position before light.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Compositing is not adding effects. | Use four layers: background, character, foreground, light effect. | Grade each layer separately and keep shadows off the character layer | Background, character, foreground, and light are separate layers with clear structure |
| Do not draw everything on one layer; one change forces a full redraw | Composite position first, then light and shadow. | Check 1 is only staged ("Background, character, foreground, and light are separate layers with clear structure | Shadows live on their own layer, not baked into the character |
| Separate background | Check with a comparison frame: foreground and background blacks and whites must match | Do not draw everything on one layer; one change forces a full redraw | Changing an action moves only the character layer; background and light stay |

## Failure and fix

<p>Do not draw everything on one layer; one change forces a full redraw.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("Background, character, foreground, and light are separate layers with clear structure"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("Shadows live on their own layer, not baked into the character"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not draw everything on one layer; one change forces a full redraw.</li></ul>

## Reusable output

<a href="../../assets/templates/2d-compositing-record.en.md" download>Download the 2D Compositing: Separate Background, Character, Light work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Compositing is not adding effects.", with "Use four layers: background, character, foreground, light effect." as the first action and "Background, character, foreground, and light are separate layers with clear structure" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Use four layers: background, character, foreground, light effect.". If any of the three items does not match, return to step one and write down why.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Background, character, foreground, and light are separate layers with clear structure.</li><li><strong>2.</strong> Shadows live on their own layer, not baked into the character.</li><li><strong>3.</strong> Changing an action moves only the character layer; background and light stay.</li></ul>

<ul><li>Background, character, foreground, and light are separate layers with clear structure.</li><li>Shadows live on their own layer, not baked into the character.</li><li>Changing an action moves only the character layer; background and light stay.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong>Condition: one character layer with a shadow and one background layer. Action: align line and colour, move the shadow from the character layer to the background. Pass signal: blacks match across layers and the seam shows no colour jump. Failure: the shadow stays on the character layer and one action change forces a full redraw. Next: grade each layer separately and re-check the black level.</p>



<figure class="article-photo" data-media-id="photo-animation-3d-medical-animation-corona-virus-fa" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-3d-medical-animation-corona-virus-fa-400.webp 640w, /assets/media/derived/photo-animation-3d-medical-animation-corona-virus-fa-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-3d-medical-animation-corona-virus-fa-800.webp" alt="Licensed stock context photo related to 2D Compositing: Separate Background, Character, Light (not a test of this page)" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: 2D Compositing: Separate Background, Character, Light. <span class="media-credit">Photo: File:3D medical animation corona virus.jpg: https://www.scientificanimations.com derivative work: 4nn1l2 · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-11" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-11-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-11-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-11-800.webp" alt="Licensed stock context photo related to 2D Compositing: Separate Background, Character, Light (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: 2D Compositing: Separate Background, Character, Light. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [The Opening Is Too Slow](https://tvcn.org/en/article/method-story-slow/) upstream, [News Template: Scene, Context, Impact](https://formats.tvcn.org/en/article/news-template/) downstream and [2D Camera: Pan and Multiplane](https://animation.tvcn.org/en/article/2d-camera/) sideways.

## References and further reading

- [S63] [Toon Boom: Documentation](https://docs.toonboom.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "2D compositing aligns line and color first" section against Toon Boom documentation, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · No public snapshot (checked 2026-12-16)
- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "2D compositing: fix edges, then color, then light" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Limits" section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->

