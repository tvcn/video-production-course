---
id: animation.3d.lighting-3d.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.3d.lighting-3d
translation_status: reviewed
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
diagram_caption: Watch "Turn off HDRI and shape with the key" and "Add fill and rim.";
  judge whether the speed split between foreground, midground and background reads
  in one move.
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
---
<!-- DEEP_DIVE_START -->
<p>3D lighting is not filling a scene with light. Set one key direction so shadows explain space; use ambient and fill to control contrast. Even a realistic material looks like a texture map when the key is wrong.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="lighting-3d-core">
  <img src="/images/diagrams/en/lighting-3d.svg" alt="Structure diagram for 3D Lighting: Three Points and HDRI.">
  <figcaption>Watch "Turn off HDRI and shape with the key" and "Add fill and rim."; judge whether the speed split between foreground, midground and background reads in one move.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-lighting-3d-deep-check">
  <img src="/images/diagrams/en/animation-lighting-3d-check-en.svg" width="1280" height="720" alt="3D Lighting: Three Points and HDRI three-step field check diagram">
  <figcaption>Compare these three checks before starting: Turn off HDRI and shape with the key only; Add fill and rim. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:For every added light, name the real source it replaces; if none, delete it

Conclusion:Use key, fill, and rim to build structure, then HDRI for environment. Reverse the order and space flattens.

<p><strong>3D lighting starts with key direction, then materials</strong></p>
<p>For every added light, name the real source it replaces; if none, delete it. Keep light layers separable for comparison.</p>

<p><strong>3D lighting: key light first, atmosphere later</strong></p>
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

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Turn off the HDRI and shape the form with the key only | HDRI is not universal. Interiors, night and hard directional light need manual lamps; an environment map alone goes flat and shadows scatter |
| Field conditions | Field practice: Turn off all atmosphere and judge the silhouette on key light alone | Do not start with HDRI; environment light hides the form |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>HDRI is not universal. Interiors, night and hard directional light need manual lamps; an environment map alone goes flat and shadows scatter.</p>

## Do this

<p>Turn off the HDRI and shape the form with the key only. Add fill and rim, then bring the HDRI back to 20 or 30 percent for environment.</p>

<p>3D lighting builds structure with key, fill, and rim before HDRI; reversing the order flattens space.</p><ol><li>Turn off HDRI and shape with the key only.</li><li>Add fill and rim.</li><li>Bring HDRI in at 20 to 30 percent to fill the environment.</li></ol>

## Worked example

Conditions: Use key

| Step | Operation | Observable result |
|---|---|---|
| 1 | Turn off all atmosphere and judge the silhouette on key light alone. If the silhouette fails, atmosphere cannot save it | With HDRI off, the key already defines form. |
| 2 | Use one lighting rig across shots; record why a shot needs a special light | Fill and rim do their jobs without flattening the key. |
| 3 | Render reflection and refraction as a separate pass so post can adjust. Baking them into beauty locks them | HDRI stays at 20 to 30 percent and does not take over |
| 4 | Check 10% gray and skin, not "brightness"; expose for the midtones | With HDRI off, the key already defines form. |

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 2, 3, 20, 30, 4 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| HDRI is not universal. | Turn off HDRI and shape with the key only. | Add fill and rim. | With HDRI off, the key already defines form. |
| Do not start with HDRI; environment light hides the form. | Bring HDRI in at 20 to 30 percent to fill the environment | Check 1 is only staged ("With HDRI off, the key already defines form") | Fill and rim do their jobs without flattening the key. |
| Use key | For every added light, name the real source it replaces; if none, delete it. | Do not start with HDRI; environment light hides the form. | HDRI stays at 20 to 30 percent and does not take over |

## Failure and fix

<p>Do not start with HDRI; environment light hides the form.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("With HDRI off, the key already defines form"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("Fill and rim do their jobs without flattening the key"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not start with HDRI; environment light hides the form.</li></ul>

## Reusable output

<a href="../../assets/templates/lighting-3d-record.en.md" download>Download the 3D Lighting: Three Points and HDRI work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "HDRI is not universal.", with "Turn off HDRI and shape with the key only." as the first action and "With HDRI off, the key already defines form." as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Turn off HDRI and shape with the key only.". If any of the three items does not match, return to step one and write down why.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> With HDRI off, the key already defines form.</li><li><strong>2.</strong> Fill and rim do their jobs without flattening the key.</li><li><strong>3.</strong> HDRI stays at 20 to 30 percent and does not take over.</li></ul>

<ul><li>With HDRI off, the key already defines form.</li><li>Fill and rim do their jobs without flattening the key.</li><li>HDRI stays at 20 to 30 percent and does not take over.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong>Condition: a sphere in an empty scene. Action: add key, fill and rim light in order, asking which real source each one replaces. Pass signal: after three steps the sphere has a clear key direction and rim. Failure: starting with HDRI and adding lamps later flattens the space. Next: turn off ambient light, set the key direction first, then add fill.</p>



<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-16" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-16-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-16-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-16-800.webp" alt="Licensed stock context photo related to 3D Lighting: Three Points and HDRI (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: 3D Lighting: Three Points and HDRI. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-9" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-9-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-9-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-9-800.webp" alt="Licensed stock context photo related to 3D Lighting: Three Points and HDRI (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: 3D Lighting: Three Points and HDRI. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Product case: one claim, six shots](https://tvcn.org/en/article/case-brand-product-composite/) upstream, [Lighting Style: Soft, Hard, Natural](https://shoot.tvcn.org/en/article/lighting-style/) downstream and [Modeling: Silhouette Before Polygons](https://animation.tvcn.org/en/article/modeling/) sideways.

## References and further reading

- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "3D lighting starts with key direction, then materials" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Limits" section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->

