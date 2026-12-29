---
id: animation.2d.2d-compositing.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.2d.2d-compositing
translation_status: ai_edited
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
diagram_caption: 'This figure maps 2D Compositing: Separate Background, Character, Light in order — Use four layers: background, character, foreground, light effect; then Grade each layer separately and keep shadows off the character layer.'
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

content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "generation"]
---
<p>The giveaway is inconsistent line weight and color. Unify stroke width, anti-aliasing and value range before lighting; adjust each layer separately, not with a global filter.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="2d-compositing-core">
 <img src="/images/diagrams/en/2d-compositing.svg" alt="Structure diagram for 2D Compositing: Separate Background, Character, Light.">
 <figcaption>This figure maps 2D Compositing: Separate Background, Character, Light in order — Use four layers: background, character, foreground, light effect; then Grade each layer separately and keep shadows off the character layer.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-2d-compositing-deep-check">
 <img src="/images/diagrams/en/animation-2d-compositing-check-en.svg" width="1280" height="720" alt="2D Compositing: Separate Background, Character, Light three-step field check diagram">
</figure>

## The animation answer
<p><strong>Separate background, character, and light. Flattened layers force a full redraw for one change.</strong></p>

## 2D compositing aligns line and color first

<p>Check with a comparison frame: foreground and background blacks and whites must match; if not, it looks pasted on.</p>

## 2D compositing: fix edges, then color, then light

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

## Scope and limits

<p>Compositing is not adding effects. No amount of effects fixes misaligned lines; align the base layers first.</p>
<ul><li>Do not draw everything on one layer; one change forces a full redraw</li></ul>

## How to do it

<ol><li>Use four layers: background, character, foreground, light effect.</li><li>Grade each layer separately and keep shadows off the character layer.</li><li>Composite position first, then light and shadow.</li></ol>

## Worked example

<p>Short test run for "2D Compositing: Separate Background, Character, Light", not a real client record: start with Use four layers: background, character, foreground, light effect; continue with Grade each layer separately and keep shadows off the character layer; land on Composite position first, then light and shadow. Then verify Background, character, foreground, and light are separate layers with clear structure. If "2D Compositing: Separate Background, Character, Light" fails, return to the controlling step and rerun.</p>

## Reusable output

<a href="../../assets/templates/2d-compositing-record.en.md" download>Download the 2D Compositing: Separate Background, Character, Light work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Background, character, foreground, and light are separate layers with clear structure. | Pass / fail, with date |
| Check 2 | Shadows live on their own layer, not baked into the character. | Pass / fail, with date |
| Check 3 | Changing an action moves only the character layer; background and light stay. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S63] [No Film School: How to Start a Video Production Company](https://nofilmschool.com/how-start-video-production-company) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "2D compositing aligns line and color first" section against Toon Boom documentation, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "2D compositing: fix edges, then color, then light" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check terminology and method against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
