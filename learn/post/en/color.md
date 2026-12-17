---
id: post.color.color.en
site: post
type: article
lang: en
route_role: core
translation_key: post.color.color
translation_status: reviewed
translation_reviewed: 2026-11-28
title: "Color: Match First, Style Second"
summary: "Confirm input, display and delivery spaces, then use gray-card regions to separate cast from luminance; match shots before sharing one look node and keep a correction record for every shot."
slug: color
aliases: [color, grading, color grade]
canonical_site: post
canonical_path: /en/article/color/
status: published
difficulty: intermediate
stage: post
format: short-film
tools: [color, edit]
authors: ["TVCN Post Desk"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/en/color.svg
diagram_alt: "Color decision diagram: verify input, display and delivery spaces, diagnose cast and luminance with a gray-card region, match shots, share one look node, then verify against targets."
diagram_caption: "Inspect the pipeline first, then the gray card and scopes; return cast to white balance and luminance to exposure, and open the shared look only after matching. Original TVCN process diagram, not a measured image."
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
depth: deep
deep_minutes: 9
sources: [S110, S106, S111]
related: [post.color.color-management, post.delivery.conform-online, shoot.camera.composition]
test_context: "ROI values, characters and shots are fictional teaching assumptions compared through the same Rec.709 display transform; no client work, laboratory measurement or on-machine rerun is claimed."
known_failures: "Check for wrong input transforms, duplicate display LUTs, contaminated gray-card samples, cast confused with exposure, per-shot look drift, and shadow or highlight clipping."
verified: 2026-11-28
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="color-core">
  <img src="/images/diagrams/en/color.svg" width="1280" height="720" alt="Color decision diagram: verify input, display and delivery spaces, diagnose cast and luminance with a gray-card region, match shots, share one look node, then verify against targets.">
  <figcaption>Inspect the pipeline first, then the gray card and scopes; return cast to white balance and luminance to exposure, and open the shared look only after matching. Original TVCN process diagram, not a measured image.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-color-deep-check">
  <img src="/images/diagrams/en/post-color-check-en.svg" width="1280" height="720" alt="Color: Match First, Style Second three-step field check diagram">
  <figcaption>Compare these three checks before starting: Lock the pipeline; Choose a reference shot. If any item is off, redo it before moving on.</figcaption>
</figure>

## Task and answer

The color task is to make shots in one scene continuous under controlled viewing conditions, then let style serve the story rather than giving every shot its own settings. The order is to verify input, display and delivery spaces; separate cast from luminance; match exposure, white balance, contrast and skin; then apply one shared look node. If a stage fails, do not hide it with a stronger LUT.

The gray-card regions and character below are fictional teaching examples. The numbers demonstrate how to reason about cast versus luminance. They are not measurements or claims about a camera, display or software output.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Source color space, gamma and camera model are known | Camera report, metadata, menus or production log | Applying one Rec.709 LUT to every Log source |
| Working, display and delivery spaces are separate | Project color management, monitoring and delivery specification | Stacking monitoring and output LUTs twice |
| A reliable neutral reference exists | Same-scene gray card, white-balance card or confirmed neutral object | Substituting a white wall, clothing or remembered white for a gray card |
| Viewing conditions are stable | Calibration record, ambient light, display brightness and angle | Making final skin decisions on an uncalibrated office display |
| Original nodes and corrections remain traceable | Node tree, stills, version names and parameter log | Delivering only an attractive screenshot that cannot be reproduced |
| The target and delivery standard are explicit | Director reference, platform specification or mastering requirement | Chasing HDR, Rec.709 and cinema looks without a common acceptance basis |

Use this for narrative and commercial shorts that need multi-shot matching when source information is reliable. If white balance failed severely and no neutral reference survives, assess whether a gray card, pickup or trusted same-scene shot can be recovered; this page does not promise lossless repair of every cast.

## How to do it

1. Lock the pipeline. Confirm each shot's input transform, then the working space, monitoring display transform and output transform; disable duplicate or unexplained LUTs and record node order.
2. Choose a reference shot. Prefer natural skin, complete exposure, clear direction and no temporary look. Do not choose the prettiest or darkest shot as the baseline.
3. Select a neutral region. Sample a gray card or neutral object while avoiding highlights, shadows, texture and reflections. Without a field card, mark the judgement as lower confidence.
4. Separate cast from luminance. Check whether channels move together or only some depart; then inspect waveform or shadow, midtone and highlight distribution. Channel differences suggest cast; overall lightness suggests exposure.
5. Correct white balance before exposure. Remove visible cast with the neutral reference, then match subject luminance. Do not use saturation and contrast to solve both problems simultaneously.
6. Match shots side by side. Compare face, gray card, white and black points, and key-to-fill direction. Performance and composition may differ, but unexplained jumps should disappear.
7. Build a shared look node. After matching, copy one look node across the shot group and retain exceptions only at motivated story turns, with a written reason.
8. Verify for delivery. Return to the reference display and correct output transform; inspect continuity, gray scale, skin, brand color and clipping, then check an exported sample in the target viewing environment.

Matching precedes style because a look changes channels and tonal relationships together. Matching after style makes every shot chase a different filter. Controls multiply while continuity and skin may still deteriorate.

## Worked example: diagnose four shots with gray-card regions

Conditions: a fictional rainy-night interior scene with four shots compared in one working space through the same Rec.709 display transform. Regions of interest are normalized three-channel readings from the same gray card; A is the reference. Values are teaching assumptions, not measurements. Project acceptance targets are a gray-card channel range no greater than 0.02, subject midtones within 2 IRE of the reference and no new highlight or shadow clipping.

| Shot | Gray-card ROI R / G / B | Channel mean | Difference from A | Diagnosis | First correction | Verification target |
|---|---|---:|---|---|---|---|
| A reference | 0.50 / 0.50 / 0.50 | 0.500 | 0 / 0 / 0 | Neutral and stable | Lock as baseline; add no look | Preserve card-to-subject relationship |
| B cool and dark | 0.43 / 0.45 / 0.49 | 0.457 | −0.07 / −0.05 / −0.01 | Blue is relatively higher while all channels are low | Neutralize balance first; try +0.3 stop as an exposure starting point | Channel range≤0.02; midtone close to A |
| C warm and dark | 0.47 / 0.45 / 0.43 | 0.450 | −0.03 / −0.05 / −0.07 | Red is relatively higher and overall lightness is low | Reduce warmth first; try +0.2 stop as an exposure starting point | Channel range≤0.02; do not repair warmth with saturation |
| D magenta and bright | 0.52 / 0.48 / 0.49 | 0.497 | +0.02 / −0.02 / −0.01 | Red-green difference creates magenta; mean is close to A | Reduce magenta first; try −0.1 stop as an exposure starting point | Channel range≤0.02; no highlight cast from darkening |

Calculation: B's channel range is 0.49−0.43=0.06, so it is not merely dark; its mean of 0.457 is 0.043 below A, so luminance still needs attention after balance. D's mean is only 0.003 below A but its channel range is 0.04, so simply brightening it cannot work. The +0.3, +0.2 and −0.1 stop values are starting control positions. Verification targets decide the result; control values are not measurement conclusions.

After all four shots pass neutral, luminance and contrast matching, share one teaching look node: saturation 0.90 and contrast 1.05. Recheck skin, brand color, highlights and shadows across A–D. If one shot drifts because of source differences, return to its primary correction rather than applying another unique LUT.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 709, 0.02, 2, 0.50, 0.50, 0.50 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Gray-card channels rise or fall together | Match exposure and contrast first | Check for a different input gamma | Waveform midtones and highlights approach the reference |
| Only one channel departs visibly | Adjust white balance or tint first | Check mixed light and gray-card contamination | The neutral ROI channel range narrows |
| Every Log shot turns gray after one LUT | Disable the look and verify input transforms shot by shot | Establish a manual baseline from a same-scene card | Neutral reference holds with the LUT disabled |
| One person's skin changes between shots | Compare card, light direction and exposure | Use a limited secondary correction with a logged mask | Continuous playback shows no unexplained skin jump |
| Shadows match but faces turn gray | Check black level and contrast compression | Reduce look contrast and preserve primary correction | Shadow structure and facial modeling survive together |
| A story turn requires a visible change | Establish a new baseline at that turn | Reinforce it with lighting, framing or composition | Viewers understand the change as intentional |
| Display and export disagree | Verify display and output transforms | Replay a reference file on the target device | Reference and master follow the same transform chain |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Every Log shot turns gray under the same LUT | Different input gamma or gamut shares one display transform | Disable the look, confirm each camera's input transform, then unify the working space |
| The card looks neutral but skin is green | The card region is affected by nearby light, reflection or a secondary selection | Use a clean ROI or reference shot, inspect card lighting and redo white balance |
| Two shots never match and shadows turn red | Contrast, saturation and style compensate for white-balance and exposure errors | Reset derived nodes; correct neutral, exposure and contrast in that order |
| The client sees wrong color while the suite looks correct | Display transform, calibration or viewing environment differs | Supply a reference still and display notes; compare under matched conditions |
| Every shot in a scene has a different look | Per-shot LUTs replace a shared node or motivated exceptions | Return to the matched master node and log any story-driven exception |
| Crushed shadows accompany bright color blocks | Excess black-level lowering, source clipping or a wrong output transform | Restore primary headroom, inspect source and output clipping, and avoid masking with a secondary |
| The vectorscope skin line aligns but skin still looks wrong | A skin line is treated as universal despite light, reference and viewing conditions | Compare neutral ROI, reference shot and actual display together; record the basis |

## Acceptance checklist

- [ ] Input, working, display and output transforms are recorded for every shot.
- [ ] Neutral references have plausible channel relations; cast and luminance are not fixed with one control.
- [ ] Continuous playback shows no unexplained face-luminance or temperature jumps within a scene.
- [ ] Shadows, midtones and highlights retain detail without new clipping or color bands.
- [ ] The shared look has only explicit story-turn exceptions, each with a reference still and reason.
- [ ] Brand, product and important memory colors are checked against project references rather than the skin line alone.
- [ ] Correction nodes, parameters, versions and reference stills reproduce the result; originals and proxies relink correctly.
- [ ] An exported sample is verified on the target display and playback path instead of treating the suite display as the only standard.

## Reusable output

The template separates pipeline details, reference shot, neutral ROI, cast and luminance diagnosis, per-shot corrections and the shared look. It supports shot-matching review and doubles as a handoff record for export color checks.

<a href="../../../assets/templates/color-record.en.md" download>Download the shot-matching and color verification record template (Markdown)</a>

## Boundary

- This example uses normalized ROI values and IRE targets for relative teaching. They do not directly represent linear light, HDR, Log or other gamuts; use the appropriate scopes and display conditions for the actual project.
- A vectorscope skin line is diagnostic, not a universally correct position for every person, light or cultural context. Use neutral references, project references and controlled displays together.
- This page does not replace ACES, HDR, cinema DCP or broadcast safety certification. Each delivery space needs its own transforms, checks and master.
- The source_kind remains experience, but this article claims no project count, client, measurement or statistical result; all example values are explicitly fictional.
- Final acceptance uses the specified calibrated display, output transform, reference stills and delivery standard. Software control values cannot replace picture judgement.

<p>For the pipeline overview, read <a href="https://post.tvcn.org/en/article/color-management/">Color Management: Put the LUT in the Right Place</a>, then return here for shot matching.</p>
> Intent split: this page covers shot matching, colour cast and luminance diagnosis; read [LUT: A Starting Point, Not a Finish](https://post.tvcn.org/en/article/lut/) first for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

## Deep dive

### Distinguish difference from error

A difference between shots is not automatically an error. Position, light ratio, framing and exposure intent change readings. Ask whether a difference breaks continuity or departs from a neutral reference before deciding how much to fix; do not force every shot to the same number.

### Test the look node against matching too

A shared LUT or look improves consistency but cannot repair a wrong input transform. Compare the shot group again after applying it, especially skin, brand color and highlights. If one shot needs reverse compensation to return to baseline, inspect its primary correction and input transform first.

### Hand off judgement, not only a preset

Keep reference stills, node order, display notes and reasons for exception shots. Without them, the next colorist sees a result but cannot tell which differences are narrative choices and which remain unresolved.

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Color: Match First, Style Second checked the conclusion and limits sections, 0 boundary bullets, 32 table rows, 8 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.





<figure class="article-photo" data-media-id="photo-post-kexp-studio-03-video-editing-room" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-kexp-studio-03-video-editing-room-400.webp 640w, /assets/media/derived/photo-post-kexp-studio-03-video-editing-room-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-kexp-studio-03-video-editing-room-800.webp" alt="Licensed stock context photo related to Color: Match First, Style Second (not a test of this page)" width="1280" height="850" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Color: Match First, Style Second. <span class="media-credit">Photo: Joe Mabel · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-a-time-for-experimentation-38896311835" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-a-time-for-experimentation-38896311835-400.webp 640w, /assets/media/derived/photo-post-a-time-for-experimentation-38896311835-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-a-time-for-experimentation-38896311835-800.webp" alt="Licensed stock context photo related to Color: Match First, Style Second (not a test of this page)" width="1280" height="850" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Color: Match First, Style Second. <span class="media-credit">Photo: Clive Varley from Blackpool, Britain · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S110] [ACESCentral: ACES Documentation](https://docs.acescentral.com/). Official entry registered on 2026-12-16. Checks Checks ACES colour pipeline and delivery; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261210212520/https://docs.acescentral.com/)
- [S106] [Frame.io: Frame.io Blog](https://blog.frame.io/). Official entry registered on 2026-12-16. Checks Checks post collaboration and editing workflow articles; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261210135546/https://blog.frame.io/)
- [S111] [Blackmagic Design: DaVinci Resolve Training](https://www.blackmagicdesign.com/products/davinciresolve/training). Official entry registered on 2026-12-16. Checks Checks editing, grading and delivery training; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261210124331/https://www.blackmagicdesign.com/products/davinciresolve/training)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->
