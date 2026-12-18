---
id: post.deep.deep-color-pipeline
site: post
type: article
lang: en
route_role: core
translation_key: post.deep.deep-color-pipeline
translation_status: source
title: 'Colour pipeline: management, primary, LUT'
summary: Colour is not a LUT; wrong order of management, primary and LUT makes it dirtier.
slug: deep-color-pipeline
aliases:
- deep-color-pipeline
canonical_site: post
canonical_path: /en/article/deep-color-pipeline/
status: published
diagram: /images/diagrams/en/deep-color-pipeline.svg
diagram_alt: 'Decision map for Colour pipeline: management, primary, LUT: conditions, three gates, same-condition comparison and acceptance.'
diagram_caption: 'Read from Color Management: Put the LUT in the Right Place on the left: set the input with Every source has a named input transform, act with Working, display, and delivery spaces are written separately, and accept with One creative LUT sits on the correct node. Return to the single page when a gate fails. Original TVCN diagram, not a photograph.'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN Editorial
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [post.deep.deep-edit-rhythm, post.deep.deep-master-delivery, shoot.camera.axis-line]
sources:
- S24
- S25
- S30
source_kind: sourced
---

<p>Set the camera to log or raw, white-balance it under the actual lights, and record a 10-second colour chart before the first shot of the day.</p>
<p>Colour is not a LUT; wrong order of management, primary and LUT makes it dirtier. This page joins Color Management: Put the LUT in the Right Place, Primary Correction: Exposure and White Balance and LUT: A Starting Point, Not a Finish into a deliverable chain: write the condition, run one small experiment against three gates, and accept with one shared record.</p>
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="deep-color-pipeline-core">
  <img src="/images/diagrams/en/deep-color-pipeline.svg" width="1280" height="720" alt="Decision map for Colour pipeline: management, primary, LUT: conditions, three gates, same-condition comparison and acceptance.">
  <figcaption>Read from Color Management: Put the LUT in the Right Place on the left: set the input with Every source has a named input transform, act with Working, display, and delivery spaces are written separately, and accept with One creative LUT sits on the correct node. Return to the single page when a gate fails. Original TVCN diagram, not a photograph.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-dialogue-edit-core">
  <img src="/images/diagrams/en/deep-dialogue-edit.svg" width="1280" height="720" alt="Comparison diagram of Colour pipeline: management, primary, LUT and Dialogue Editing: Let the Pause Speak.">
  <figcaption>Compare <a href="https://post.tvcn.org/en/article/deep-dialogue-edit/">Dialogue Editing: Let the Pause Speak</a>: check whether Four beats of dialogue editing Structure diagram: follow the ord, then verify Colour is not a LUT here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: connect input transforms, primary correction and a style LUT in one session, and deliver a sheet with node names, working space and a reference shot.

Conclusion: black and white points align within a scene with no cut jump; per-camera input transforms put skin tones in 1 region; the style LUT sits on its own node and the image still passes technical checks with it off. Stop at the step that fails.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Input for Color Management: Put the LUT in the Right Place | Single page, material list and on-site record | Do not use a LUT to hide technical problems; it makes them look pretty but wrong. |
| Intermediate result of Primary Correction: Exposure and White Balance | Single page, sample or project file | Do not use a LUT as a repair; it only tints the problem one color. |
| Hand-off gate of LUT: A Starting Point, Not a Finish | Single page and a third review | Only the result is kept, not the condition |
| Record and playback | Same record sheet, same conditions | Recording only conclusions makes the result irreproducible |
| Time and equipment | Call sheet, equipment list or project version | Changing two things at once prevents attribution |

This page is for creators who know the three single pages and need to join them inside a fixed time. It is not a substitute for formal training and does not present one tool workflow as the only answer.

## How to do it

1. Pick 1 reference shot per scene and align 2 points: black and white.
2. Set input transforms per camera and converge on 1 working space.
3. Correct exposure first and white balance second, once each.
4. Put the style LUT on 1 separate node after the working space.
5. Make 2 versions, with and without the LUT, and check the image with it off.
6. Write input transforms, working space and node name into hand-off; ask for 1 frame without the LUT.

## Worked example

Conditions: TVCN-written drill, not a client case or a field test. Each scene has 1 reference shot, 2 alignment points, 2 camera versions, and 1 separate style-LUT node.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Pick 1 reference shot per scene; align 2 points, black and white | 2 cameras cut without a jump; both points sit in 1 range |
| 2 | Set input transforms per camera; converge on 1 working space | A/B skin lines sit in 1 region, neither green nor red |
| 3 | Exposure first, white balance second, 2 adjustments, 1 each | Both ends of the waveform no longer clip |
| 4 | Put the style LUT on 1 separate node after the working space | Node bypasses in 1 click; technical values stay identical |
| 5 | Make 2 versions with and without LUT; check once with it off | Image still passes 2 checks with the LUT off |
| 6 | Log input transforms, working space and node name; ask for 1 frame without LUT | The next person finds 1 style node by name; colour matches |

Failure contrast: if exposure breaks when the LUT is off in step 5, the LUT replaced primary correction; fix exposure and white balance before restyling. Placing the style node before primary correction tints the next 2 grading passes.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 2, 2, 1, 1, 1 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| One film LUT was put on three cameras and skin tones disagree | Give each source a named input transform, then unify the working space | Compare camera A alone as a control | Cuts in the same scene match in black and white, and skin lines land together |
| A LUT is being used to repair exposure and only tints the fault | Fix exposure and white balance first, then add the creative LUT | Bypass the LUT and check the technical image | The image passes technical checks with the LUT off |
| The creative LUT sits on the wrong node and tints every later grade | Put it on its own node after the unified space | Render the same frame with and without the LUT | The style node can be bypassed in one click with no technical change |
| A colleague opens the project and sees different colors | Record input transforms, working space and LUT node in the hand-off | Ask them to render one frame with the LUT off | They can find the single creative LUT by node name |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| One LUT gives different skin tones across cameras | No per-source input transform was set | Set each input transform, then unify the space |
| Exposure breaks when the LUT is off | LUT replaced primary correction | Fix exposure and white balance first |
| Later grading is tinted | The LUT node is in the wrong place | Move it to a dedicated node after the unified space |
| A colleague sees different colors | Color settings never entered the hand-off | Add input transforms, working space and node name |

## Acceptance checklist

- [ ] Black and white points align at 2 points with no cut jump
- [ ] Per-camera input transforms put skin tones in 1 region
- [ ] Exposure and white balance each adjusted once; waveform ends do not clip
- [ ] Style LUT sits on 1 separate node and bypasses in 1 click
- [ ] 2 versions exist and the image passes 2 checks with LUT off
- [ ] Input transforms, working space and node names are logged; failures are archived.

## Reusable output

<a href="../../assets/templates/deep-color-pipeline-record.en.md" download>Download the colour-pipeline record template (Markdown)</a> Page-specific fields: 1 reference shot per scene, 2 alignment points, input transforms per camera, 1 working space, 1 exposure and 1 white-balance pass, a separate style-LUT node and 2 comparison versions. Record only observable facts, not "filmic".

## Boundaries

- This is a TVCN composite exercise with no named client, measurement sample or success rate. Every result is a judgement criterion, not measured data.
- Sources support terminology and general rules only; they do not verify the condition mix, time values or acceptance gates on this page.
- Equipment versions, regional rules and team habits change the right action. Accept the result on the target project's playback and delivery standard.



<figure class="article-photo" data-media-id="photo-post-erupcja-cast-and-crew-at-the-2025-toronto-internatio" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-erupcja-cast-and-crew-at-the-2025-toronto-internatio-400.webp 640w, /assets/media/derived/photo-post-erupcja-cast-and-crew-at-the-2025-toronto-internatio-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-erupcja-cast-and-crew-at-the-2025-toronto-internatio-800.webp" alt="Licensed stock context photo related to Colour pipeline: management, primary, LUT (not a test of this page)" width="1280" height="1035" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Colour pipeline: management, primary, LUT. <span class="media-credit">Photo: Kevin Payravi · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-imaginated-memories-of-meeting-gatsby-after-colo" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-imaginated-memories-of-meeting-gatsby-after-colo-400.webp 640w, /assets/media/derived/photo-post-imaginated-memories-of-meeting-gatsby-after-colo-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-imaginated-memories-of-meeting-gatsby-after-colo-800.webp" alt="Licensed stock context photo related to Colour pipeline: management, primary, LUT (not a test of this page)" width="1280" height="692" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Colour pipeline: management, primary, LUT. <span class="media-credit">Photo: SavidgeMichael · CC BY 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Coverage board: shot sheet to animatic](https://story.tvcn.org/en/article/deep-coverage-board/) upstream, [The 3D Pipeline: Blockout to Render](https://animation.tvcn.org/en/article/3d-pipeline/) downstream and [Color Management: Put the LUT in the Right Place](https://post.tvcn.org/en/article/color-management/) sideways.

## References and further reading

- [S24] [ACESCentral: ACES](https://acescentral.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Problem" section against ACES color specification, not a grading tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210132759/https://acescentral.com/)
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Judgement" section against BT.709 HD television parameters, not on-set exposure advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve: Official Documentation](https://www.blackmagicdesign.com/products/davinciresolve) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Method" section against official Resolve product/documentation entry, not a third-party tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)
<!-- SOURCES_END -->
