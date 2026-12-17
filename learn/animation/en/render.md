---
id: animation.3d.render.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.3d.render
translation_status: reviewed
title: 'Render: Samples and Noise'
summary: Samples and noise come before resolution; unresolved noise at 4K is just
  bigger dirt.
slug: render
aliases:
- render
canonical_site: animation
canonical_path: /en/article/render/
status: published
diagram: /images/diagrams/en/render.svg
diagram_alt: 'Structure diagram for Render: Samples and Noise.'
diagram_caption: Watch "Render at 50 percent resolution and low samples" and "Adjust
  light samples and material samples separately."; judge whether the speed split between
  foreground, midground and background reads in one move.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Animation Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.3d.rigging, animation.2d.run-cycle, formats.documentary.documentary-template]
source_kind: sourced
sources:
- S62
- S59
- S59
---
<!-- DEEP_DIVE_START -->
<p>Confirm frame rate, resolution, color space and audio sample rate; render settings must match the delivery sheet. Do not edit while rendering; the file will not match.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="render-core">
  <img src="/images/diagrams/en/render.svg" alt="Structure diagram for Render: Samples and Noise.">
  <figcaption>Watch "Render at 50 percent resolution and low samples" and "Adjust light samples and material samples separately."; judge whether the speed split between foreground, midground and background reads in one move.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-render-deep-check">
  <img src="/images/diagrams/en/animation-render-check-en.svg" width="1280" height="720" alt="Render: Samples and Noise three-step field check diagram">
  <figcaption>Compare these three checks before starting: Render at 50 percent resolution and low…; Adjust light samples and material samples…. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Play three points after render: opening, mid action, end credits. Check black frames, freezes, audio dropouts and caption overflow

Conclusion:Samples and noise come before resolution; unresolved noise at 4K is just bigger dirt.

<p><strong>Lock the timeline, then the settings</strong></p>
<p>Play three points after render: opening, mid action, end credits. Check black frames, freezes, audio dropouts and caption overflow. Verify size and duration.</p>

<p><strong>Rendering: lock samples before denoising</strong></p>
<p>Render noise is not something denoise "wipes away." With too few samples, denoise flattens detail. With enough samples, denoise is the last 10%. Stabilize samples and light bounces first, then denoise.</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>Setting</th><th>Tune first</th><th>Symptom</th></tr></thead><tbody>
<tr><td>Samples</td><td>Start at 64, double up</td><td>Shadow noise, edge flicker</td></tr>
<tr><td>Bounces</td><td>3–4, by scene complexity</td><td>Crushed or washed shadows</td></tr>
<tr><td>Denoise</td><td>Last, preserve detail</td><td>Plastic skin, lost texture</td></tr>
<tr><td>Output</td><td>Multi-channel EXR</td><td>No separate light control in post</td></tr>
</tbody></table></div>
<h3>Project-level checks</h3>
<ol><li>Render a 50% test first to confirm composition, materials and light. Do not wait for 4K to discover a problem.</li><li>Double samples; noise should drop clearly. If it does not, the problem is lighting or materials, not samples.</li><li>Save before/after denoise and compare pores, cloth and hair. If detail disappears, lower the strength.</li><li>Output EXR with Beauty, Light, Reflection and Depth. Keep an adjustable version, not only the MP4.</li></ol>
<p>When the farm is queued, submit a low-sample preview to hold the shot, then render final. Do not use final settings as a test.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Render at 50 percent resolution with low samples to see where noise lives | Rendering is not delivery. A successful render proves the file exists, not that it is correct; QC is a separate pass |
| Field conditions | Field practice: Render a 50% test first to confirm composition, materials and light | Do not brute-force noise with total samples; without the source, render time burns |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>Rendering is not delivery. A successful render proves the file exists, not that it is correct; QC is a separate pass.</p>

## Do this

<p>Render at 50 percent resolution with low samples to see where noise lives. Raise light and material samples separately; do not just raise the total.</p>

<p>Rendering checks samples and noise before resolution; unresolved noise at 4K is just bigger dirt.</p><ol><li>Render at 50 percent resolution and low samples to see noise distribution.</li><li>Adjust light samples and material samples separately.</li><li>Do not only raise total samples; find which source causes the noise.</li></ol>

## Worked example

Conditions: Samples and noise come before resolution;

| Step | Operation | Observable result |
|---|---|---|
| 1 | Render a 50% test first to confirm composition, materials and light. Do not wait for 4K to discover a problem | A 50 percent low-sample pass shows whether noise comes from light or material |
| 2 | Double samples; noise should drop clearly. If it does not, the problem is lighting or materials, not samples | Light and material samples were adjusted separately. |
| 3 | Save before/after denoise and compare pores, cloth and hair. If detail disappears, lower the strength | Final noise is traced to a specific source, not brute-forced. |
| 4 | Output EXR with Beauty, Light, Reflection and Depth. Keep an adjustable version, not only the MP4 | A 50 percent low-sample pass shows whether noise comes from light or material |

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 50, 50, 2, 3, 4 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Rendering is not delivery. | Render at 50 percent resolution and low samples to see noise distribution | Adjust light samples and material samples separately. | A 50 percent low-sample pass shows whether noise comes from light or material |
| Do not brute-force noise with total samples; without the source, render time burns | Do not only raise total samples; find which source causes the noise | Check 1 is only staged ("A 50 percent low-sample pass shows whether noise comes from light or material | Light and material samples were adjusted separately. |
| Samples and noise come before resolution; | Play three points after render: opening, mid action, end credits. Check black frames, freezes, audio dropouts and caption overflow | Do not brute-force noise with total samples; without the source, render time burns | Final noise is traced to a specific source, not brute-forced. |

## Failure and fix

<p>Do not brute-force noise with total samples; without the source, render time burns.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("A 50 percent low-sample pass shows whether noise comes from light or material"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("Light and material samples were adjusted separately"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not brute-force noise with total samples; without the source, render time burns.</li></ul>

## Reusable output

<a href="../../assets/templates/render-record.en.md" download>Download the Render: Samples and Noise work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Rendering is not delivery.", with "Render at 50 percent resolution and low samples to see noise distribution" as the first action and "A 50 percent low-sample pass shows whether noise comes from light or material" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Render at 50 percent resolution and low samples to see noise distribution.". If any of the three items does not match, return to step one and write down why.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> A 50 percent low-sample pass shows whether noise comes from light or material.</li><li><strong>2.</strong> Light and material samples were adjusted separately.</li><li><strong>3.</strong> Final noise is traced to a specific source, not brute-forced.</li></ul>

<ul><li>A 50 percent low-sample pass shows whether noise comes from light or material.</li><li>Light and material samples were adjusted separately.</li><li>Final noise is traced to a specific source, not brute-forced.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong>Condition: a locked timeline. Action: lock sampling and reduce noise before setting resolution, then replay three points: start, mid-action and end caption. Pass signal: noise is consistent across the three points and captions stay legible. Failure: unresolved noise makes 4K just a bigger dirty image. Next: return to sampling, bring noise down, then rerender.</p>

<figure class="article-photo" data-media-id="photo-animation-kyoto-animation-studio-1" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-kyoto-animation-studio-1-400.webp 640w, /assets/media/derived/photo-animation-kyoto-animation-studio-1-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-kyoto-animation-studio-1-800.webp" alt="Licensed stock context photo related to Render: Samples and Noise (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Render: Samples and Noise. <span class="media-credit">Photo: Mike Hattsu · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Adjusting Actors: Give Verbs, Not Adjectives](https://story.tvcn.org/en/article/actor-adjustment/) upstream, [Low-Light Shooting: Noise, Shutter, Practicals](https://shoot.tvcn.org/en/article/deep-low-light/) downstream and [Blockout: Proportions and Camera First](https://animation.tvcn.org/en/article/blockout/) sideways.

## References and further reading

- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Rendering: lock samples before denoising" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Lock the timeline, then the settings" section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->

