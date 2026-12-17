---
id: animation.deep.deep-2d-layer-depth
site: animation
type: article
lang: en
route_role: core
translation_key: animation.deep.deep-2d-layer-depth
translation_status: source
title: '2D layer depth: from layers to final'
summary: 2D space is not drawn; it is built from layers, speed differences and occlusion.
slug: deep-2d-layer-depth
aliases:
- deep-2d-layer-depth
canonical_site: animation
canonical_path: /en/article/deep-2d-layer-depth/
status: published
diagram: /images/diagrams/en/deep-2d-layer-depth.svg
diagram_alt: 'Decision map for 2D layer depth: from layers to final: conditions, three gates, same-condition comparison and acceptance.'
diagram_caption: 'Read from 2D Camera: Pan and Multiplane on the left: set the input with Far, mid, and near layers move at different speeds near 1:2:4, act with The character layer is separate and does not slide with the background, and accept with One pan shows near-fast, far-slow parallax. Return to the single page when a gate fails. Original TVCN diagram, not a photograph.'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN Editorial
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [animation.deep.deep-3d-light-material, animation.deep.deep-animation-qc, formats.brand.brand-film]
sources:
- S63
- S62
- S59
source_kind: sourced
---
<p>2D space is not drawn; it is built from layers, speed differences and occlusion. This page joins 2D Camera: Pan and Multiplane, 2D Compositing: Separate Background, Character, Light and Layout: Camera and Asset Handoff into a deliverable chain: write the condition, run one small experiment against three gates, and accept with one shared record.</p>
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="deep-2d-layer-depth-core">
  <img src="/images/diagrams/en/deep-2d-layer-depth.svg" width="1280" height="720" alt="Decision map for 2D layer depth: from layers to final: conditions, three gates, same-condition comparison and acceptance.">
  <figcaption>Read from 2D Camera: Pan and Multiplane on the left: set the input with Far, mid, and near layers move at different speeds near 1:2:4, act with The character layer is separate and does not slide with the background, and accept with One pan shows near-fast, far-slow parallax. Return to the single page when a gate fails. Original TVCN diagram, not a photograph.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="2d-animation-core">
  <img src="/images/diagrams/en/2d-animation.svg" width="1280" height="720" alt="Comparison diagram of 2D layer depth: from layers to final and 2D Animation: Keyframes, Breakdowns, Loops.">
  <figcaption>Compare <a href="https://animation.tvcn.org/en/article/2d-animation/">2D Animation: Keyframes, Breakdowns, Loops</a>: check whether Five key poses state the beginning, then verify 2D space is not drawn here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: connect layering, pan and layout hand-off in one working session, and deliver a sheet with layer names, offset values and a camera screenshot.

Conclusion: set far, mid and near offsets to 1:2:4; keep background, character, foreground and light in 4 separate layers with the shadow on its own layer; write the camera screenshot and pan range into the hand-off sheet before animation starts. If one item fails, repair that layer instead of calling the whole shot "deep".

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Input for 2D Camera: Pan and Multiplane | Single page, material list and on-site record | Do not pan the whole image at one speed; equal layers flatten the space. |
| Intermediate result of 2D Compositing: Separate Background, Character, Light | Single page, sample or project file | Do not draw everything on one layer; one change forces a full repaint. |
| Hand-off gate of Layout: Camera and Asset Handoff | Single page and a third review | Do not leave the camera live in layout; changing it after animation means rework. |
| Record and playback | Same record sheet, same conditions | Recording only conclusions makes the result irreproducible |
| Time and equipment | Call sheet, equipment list or project version | Changing two things at once prevents attribution |

This page is for creators who know the three single pages and need to join them inside a fixed time. It is not a substitute for formal training and does not present one tool workflow as the only answer.

## How to do it

1. Write material, setting and acceptance in 3 rows, with the 1:2:4 offset ratio in row 1.
2. Set separate offsets for the 3 layers, run a 10-second pan and measure foreground and far travel in the same frame.
3. Split into 4 layers and hide the character layer once to see whether the background stays complete.
4. Move the shadow to its own layer, shift the character by 1 body width and check the old position.
5. Lock the camera screenshot and pan range, and enter both in the layout sheet.
6. Ask the next person to rebuild 10 minutes from the sheet; completion means they copy the layer names and offset values without asking.

## Worked example

Conditions: TVCN-written drill, not a client case or a field test. The 3 layers use 1:2:4 offsets, the pan runs 10 seconds, and the sheet keeps 1 failed-version screenshot and 2 camera comparisons.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Set far, mid and near offsets to 1:2:4; run a 10-second pan | 3 speeds differ; foreground travel is 4 times the far layer |
| 2 | Capture 1 frame when foreground passes 1 body width; measure far travel | Far travel is under 1/2 of foreground; 3 speed curves do not overlap |
| 3 | Split into 4 layers and hide the character layer once | Background stays complete; background pixels do not slide with the character |
| 4 | Put the shadow on its own layer; shift the character 1 body width over 2 frames | 0 residual shadows at the old position; 0 repaints on the light layer |
| 5 | Lock the camera sheet and pan range; ask a rebuild of 10 minutes | Camera values match 2 screenshots; 3 offset values and layer names can be copied |

Failure contrast: if all 3 layers share 1 offset in step 2 and the edges move together, return to 1:2:4 and pan again. Moving the whole image as 1 piece gives a 10-second clip that looks like a pasted picture, and nobody can say which layer moves first at hand-off.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 3, 1, 2, 4, 10, 1 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| The whole image pans as one piece, with no offset between near and far edges | Give far, mid and near layers separate offsets, starting near 1:2:4 | Hide the mid layer and pan with only near and far | When the near layer crosses one character width, the far layer has moved under half that distance |
| One character change forces repainting the background and light | Split character, background, foreground and light; put the shadow on its own layer | Pan for ten seconds with the character layer alone | Hiding the character still leaves a complete background; moving the character changes no background pixels |
| The layout camera is still marked adjustable and the composition changes mid-animation | Record the camera still and pan range in the hand-off sheet before animating | Return to the locked blockout camera and change only the layers | Camera parameters in the animation file match the hand-off still |
| The next artist needs a verbal walkthrough to know which layer moves first | Attach layer names, offset values and a failed-version screenshot to the record | Ask them to rebuild the layer order from filenames alone | They can name the first and last moving layer without explanation |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| The frame reads as a flat translation rather than a space | All three layers share one offset, so the foreground never leads the background | Reset offsets near 1:2:4 and pan again |
| One pose change leaves repainted marks behind | Shadows or light were baked into the character layer | Separate shadow and light, then check that moving the character leaves background pixels unchanged |
| The camera changes halfway through and the sequence must be re-timed | The hand-off had no locked camera still or pan range | Write the camera values back into layout before continuing |
| The rebuilt layer order does not match the original | The record kept the final look but not layer names or offset values | Add the layer list and a failed-version screenshot, then rebuild from files |

## Acceptance checklist

- [ ] Far, mid and near layers use 1:2:4 offsets
- [ ] In 1 frame where foreground passes 1 body width, far travel is under half
- [ ] 4 layers are separate; hiding any 1 layer names what is missing
- [ ] Shadow sits on its own layer; shifting the character 1 body width leaves 0 residual shadows
- [ ] Camera screenshot and pan range are in the hand-off sheet and match project values
- [ ] A rebuild of 10 minutes succeeds and 3 offset values are copied; the failed version is archived with its reason.

## Reusable output

<a href="../../assets/templates/deep-2d-layer-depth-record.en.md" download>Download the layer-depth record template (Markdown)</a> Page-specific fields: 3 layer offsets and the 1:2:4 ratio, far travel in 1 frame where foreground passes 1 body width, a 4-layer checklist with hiding test, the separate shadow layer, and the camera screenshot plus pan range. Record only observable facts, not "natural" or "wrong".

## Boundaries

- This is a TVCN composite exercise with no named client, measurement sample or success rate. Every result is a judgement criterion, not measured data.
- Sources support terminology and general rules only; they do not verify the condition mix, time values or acceptance gates on this page.
- Equipment versions, regional rules and team habits change the right action. Accept the result on the target project's playback and delivery standard.



<figure class="article-photo" data-media-id="photo-animation-3d-medical-animation-nose-top-section" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-3d-medical-animation-nose-top-section-400.webp 640w, /assets/media/derived/photo-animation-3d-medical-animation-nose-top-section-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-3d-medical-animation-nose-top-section-800.webp" alt="Licensed stock context photo related to 2D layer depth: from layers to final (not a test of this page)" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: 2D layer depth: from layers to final. <span class="media-credit">Photo: https://www.scientificanimations.com · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-3" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-3-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-3-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-3-800.webp" alt="Licensed stock context photo related to 2D layer depth: from layers to final (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: 2D layer depth: from layers to final. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Adaptation: From Real Event to Shootable Scene](https://story.tvcn.org/en/article/adaptation/) upstream, [Depth of Field Calculator: Plan Blocking Before Aperture](https://tools.tvcn.org/en/article/dof-calculator/) downstream and [2D/3D compositing: depth, edge and motion](https://animation.tvcn.org/en/article/deep-compositing-2d3d/) sideways.

## References and further reading

- [S63] [Toon Boom: Documentation](https://docs.toonboom.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Problem" section against Toon Boom documentation, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · No public snapshot (checked 2026-12-16)
- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Judgement" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Method" section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->
