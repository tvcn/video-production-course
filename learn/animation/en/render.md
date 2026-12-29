---
id: animation.3d.render.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.3d.render
translation_status: ai_edited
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
diagram_caption: 'How Render: Samples and Noise works, step by step: Render at 50 percent resolution and low samples to see noise distribution; after that, Adjust light samples and material samples separately.'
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
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "generation"]
---
<p>Confirm frame rate, resolution, color space and audio sample rate; render settings must match the delivery sheet. Do not edit while rendering; the file will not match.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="render-core">
 <img src="/images/diagrams/en/render.svg" alt="Structure diagram for Render: Samples and Noise.">
 <figcaption>How Render: Samples and Noise works, step by step: Render at 50 percent resolution and low samples to see noise distribution; after that, Adjust light samples and material samples separately.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-render-deep-check">
 <img src="/images/diagrams/en/animation-render-check-en.svg" width="1280" height="720" alt="Render: Samples and Noise three-step field check diagram">
</figure>

## The frame-by-frame answer
<p><strong>Samples and noise come before resolution; unresolved noise at 4K is just bigger dirt.</strong></p>

## Lock the timeline, then the settings

<p>Play three points after render: opening, mid action, end credits. Check black frames, freezes, audio dropouts and caption overflow. Verify size and duration.</p>

## Rendering: lock samples before denoising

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

## Scope and limits

<p>Rendering is not delivery. A successful render proves the file exists, not that it is correct; QC is a separate pass.</p>
<ul><li>Do not brute-force noise with total samples; without the source, render time burns</li></ul>

## How to do it

<ol><li>Render at 50 percent resolution and low samples to see noise distribution.</li><li>Adjust light samples and material samples separately.</li><li>Do not only raise total samples; find which source causes the noise.</li></ol>

## Worked example

<p>Illustrative pass for "Render: Samples and Noise": first Render at 50 percent resolution and low samples to see noise distribution; next Adjust light samples and material samples separately; finally Do not only raise total samples; find which source causes the noise. Inspect the output against this pass signal: A 50 percent low-sample pass shows whether noise comes from light or material. Fix the source step for "Render: Samples and Noise" if the signal fails.</p>

## Reusable output

<a href="../../assets/templates/render-record.en.md" download>Download the Render: Samples and Noise work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | A 50 percent low-sample pass shows whether noise comes from light or material. | Pass / fail, with date |
| Check 2 | Light and material samples were adjusted separately. | Pass / fail, with date |
| Check 3 | Final noise is traced to a specific source, not brute-forced. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Rendering: lock samples before denoising" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Lock the timeline, then the settings" section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
