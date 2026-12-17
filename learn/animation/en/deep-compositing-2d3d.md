---
id: animation.deep.deep-compositing-2d3d
site: animation
type: article
lang: en
route_role: core
translation_key: animation.deep.deep-compositing-2d3d
translation_status: source
title: '2D/3D compositing: depth, edge and motion'
summary: Compositing is not layering; depth, edge and motion must agree on the same space.
slug: deep-compositing-2d3d
aliases:
- deep-compositing-2d3d
canonical_site: animation
canonical_path: /en/article/deep-compositing-2d3d/
status: published
diagram: /images/diagrams/en/deep-compositing-2d3d.svg
diagram_alt: 'Decision map for 2D/3D compositing: depth, edge and motion: conditions, three gates, same-condition comparison and acceptance.'
diagram_caption: 'Read from 2D Compositing: Separate Background, Character, Light on the left: set the input with Background, character, foreground, and light are separate layers with clear structure, act with Shadows live on their own layer, not baked into the character, and accept with Changing an action moves only the character layer; background and light stay. Return to the single page when a gate fails. Original TVCN diagram, not a photograph.'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN Editorial
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [animation.deep.deep-loop-cycle-design, animation.deep.deep-render-budget, formats.brand.brand-film]
sources:
- S63
- S62
- S59
source_kind: sourced
---
<p>Compositing is not layering; depth, edge and motion must agree on the same space. This page joins 2D Compositing: Separate Background, Character, Light, Render: Samples and Noise and Motion Graphics Transition: Shape to Shape into a deliverable chain: write the condition, run one small experiment against three gates, and accept with one shared record.</p>
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="deep-compositing-2d3d-core">
  <img src="/images/diagrams/en/deep-compositing-2d3d.svg" width="1280" height="720" alt="Decision map for 2D/3D compositing: depth, edge and motion: conditions, three gates, same-condition comparison and acceptance.">
  <figcaption>Read from 2D Compositing: Separate Background, Character, Light on the left: set the input with Background, character, foreground, and light are separate layers with clear structure, act with Shadows live on their own layer, not baked into the character, and accept with Changing an action moves only the character layer; background and light stay. Return to the single page when a gate fails. Original TVCN diagram, not a photograph.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-motion-graphics-core">
  <img src="/images/diagrams/en/deep-motion-graphics.svg" width="1280" height="720" alt="Comparison diagram of 2D/3D compositing: depth, edge and motion and Motion Graphics Systems: From One Line to a Grammar.">
  <figcaption>Compare <a href="https://animation.tvcn.org/en/article/deep-motion-graphics/">Motion Graphics Systems: From One Line to a Grammar</a>: check whether Four layers of motion grammar Structure diagram: follow the orde, then verify Compositing is not layering here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: connect layered compositing, noise location and shape transitions in one session, and deliver a sheet with a 4-layer list, a sampling verdict and transition edges.

Conclusion: keep background, character, foreground and light in 4 layers; put the shadow on its own layer so 1 character move needs no repaint; locate noise on a 50% low-sample image; after removing the white flash, the 2 sides of a transition must still align. Every claim must point to a file or a frame.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Input for 2D Compositing: Separate Background, Character, Light | Single page, material list and on-site record | Do not draw everything on one layer; one change forces a full repaint. |
| Intermediate result of Render: Samples and Noise | Single page, sample or project file | Do not brute-force noise with total samples; without the source, render time is spent in the wrong place. |
| Hand-off gate of Motion Graphics Transition: Shape to Shape | Single page and a third review | Do not use white flashes and pushes as universal transitions; if the shapes do not meet, the cut breaks. |
| Record and playback | Same record sheet, same conditions | Recording only conclusions makes the result irreproducible |
| Time and equipment | Call sheet, equipment list or project version | Changing two things at once prevents attribution |

This page is for creators who know the three single pages and need to join them inside a fixed time. It is not a substitute for formal training and does not present one tool workflow as the only answer.

## How to do it

1. Split into 4 layers and hide each once, naming what disappears.
2. Put the shadow on its own layer, shift the character 1 body width over 2 frames and inspect the old position.
3. Render 1 image at 50% sampling and look at light and material noise separately.
4. Adjust material sampling once while total samples stay fixed, then compare 2 images.
5. Pick 1 alignable shape on each side of the cut, remove the white flash and check 1 edge.
6. Attach layer names, sampling values and 1 failed-version screenshot; ask for a rebuild from files.

## Worked example

Conditions: TVCN-written drill, not a client case or a field test. Each of 4 layers is hidden once, sampling is fixed at 50%, and 1 transition edge is checked without the white flash.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Split into 4 layers and hide each once | All 4 names spoken; no full image disappears |
| 2 | Shadow on its own layer; shift the character 1 body width over 2 frames | 0 shadows remain at the old position; 0 repaints on the light layer |
| 3 | Render 1 image at 50% sampling; inspect light and material separately | Noise is traced to 1 source, not an even field of grain |
| 4 | Adjust material sampling once; total samples stay fixed; compare 2 images | Noise change is attributed to material, not a doubled sample count |
| 5 | Pick 1 shape on each side; remove white flash; inspect 1 edge | Each edge can be named; the transition does not rely on a flash |
| 6 | Attach layer names, sampling values and 1 failed version; ask for a rebuild | The next person names the first and last moving layers without notes |

Failure contrast: if only 3 layers remain at step 2 because the shadow is baked into the character, the old position keeps a residual shadow; split the shadow and re-run the 1-body-width shift. Do not hide a broken shape match with a white flash: if 1 edge does not align once the flash is gone, the transition is unfinished.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 4, 50, 1, 1, 4, 4 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Background, character, foreground and light are painted on one layer | Split them into four layers and check the file structure | Hide only the light layer and check the character still reads | Hiding any layer names what is missing; the whole frame does not vanish |
| Shadows are baked into the character and a new pose leaves a mark | Put the shadow on its own layer and drive it from the character | Move the character layer alone and watch the shadow | No shadow remains at the old position after the move |
| Noise is crushed with total samples and the source is still unknown | Make a 50 percent sample pass and inspect light and material separately | Adjust material samples once as a control | The low-sample pass shows whether noise sits on the light or the material |
| A white flash hides two shapes that do not meet | Pick one alignable shape from each side of the cut | Return to a hard cut and check the boundaries | With the flash removed, each edge can still be matched to its partner |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| One pose change forces repainting of the background and light | Layers are merged and light and shadow have no separate layer | Split light and shadow, then redo the pose |
| A shadow stays behind when the character moves | Shadow was baked into the character layer | Move the shadow to its own layer and retest the offset |
| Total samples double but noise stays in the shadows | Light samples and material samples were never separated | Use a 50 percent pass to locate the source and adjust only that sampler |
| Removing the flash reveals two shapes that do not meet | The transition relied on the flash to hide a broken edge | Pick a matching pair of edges and rebuild the transition, then check again |

## Acceptance checklist

- [ ] 4 layers are separate; hiding any 1 layer names what is missing
- [ ] Shadow is its own layer; a 1-body-width shift leaves 0 residual shadows
- [ ] 1 image at 50% sampling traces noise to 1 source
- [ ] Material sampling is adjusted once at fixed total samples and 2 images differ as expected
- [ ] With white flash removed, 1 transition edge still aligns
- [ ] Layer names, sampling values and failed version are archived; the next person rebuilds from files.

## Reusable output

<a href="../../assets/templates/deep-compositing-2d3d-record.en.md" download>Download the 2D/3D compositing record template (Markdown)</a> Page-specific fields: 4-layer list with hiding test, separate shadow and 1-body-width shift, 50% low-sample noise source, 1 material-sampling adjustment, 1 aligned transition edge, and the failed-version screenshot. Record only observable facts, not "natural" or "wrong".

## Boundaries

- This is a TVCN composite exercise with no named client, measurement sample or success rate. Every result is a judgement criterion, not measured data.
- Sources support terminology and general rules only; they do not verify the condition mix, time values or acceptance gates on this page.
- Equipment versions, regional rules and team habits change the right action. Accept the result on the target project's playback and delivery standard.



<figure class="article-photo" data-media-id="photo-animation-production-costs-and-revenues-of-walt-disney-studios" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-production-costs-and-revenues-of-walt-disney-studios-400.webp 640w, /assets/media/derived/photo-animation-production-costs-and-revenues-of-walt-disney-studios-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-production-costs-and-revenues-of-walt-disney-studios-800.webp" alt="Licensed stock context photo related to 2D/3D compositing: depth, edge and motion (not a test of this page)" width="1280" height="1034" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: 2D/3D compositing: depth, edge and motion. <span class="media-credit">Photo: Myzers00 · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-38" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-38-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-38-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-38-800.webp" alt="Licensed stock context photo related to 2D/3D compositing: depth, edge and motion (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: 2D/3D compositing: depth, edge and motion. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Animation History: From Cels to 3D](https://context.tvcn.org/en/article/animation-history/) upstream, [CG Integration: Match Light, Shadow, Atmosphere](https://post.tvcn.org/en/article/cg-integration/) downstream and [Loop design: walk, run and breathing](https://animation.tvcn.org/en/article/deep-loop-cycle-design/) sideways.

## References and further reading

- [S63] [Toon Boom: Documentation](https://docs.toonboom.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Problem" section against Toon Boom documentation, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · No public snapshot (checked 2026-12-16)
- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Judgement" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Method" section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->
