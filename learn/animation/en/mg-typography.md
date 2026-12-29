---
id: animation.motion-graphics.mg-typography.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.motion-graphics.mg-typography
translation_status: ai_edited
title: 'Motion Typography: Read, Then Move'
summary: Type must read at rest before it moves; reading while moving cuts comprehension
 in half.
slug: mg-typography
aliases:
- mg-typography
canonical_site: animation
canonical_path: /en/article/mg-typography/
status: published
diagram: /images/diagrams/en/mg-typography.svg
diagram_alt: 'Structure diagram for Motion Typography: Read, Then Move.'
diagram_caption: 'Follow the arrows for Motion Typography: Read, Then Move: begin with Make a static version and check it at phone width; move on to Animate a six-frame entrance using only position and opacity.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Animation Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.3d.modeling, animation.3d.render, formats.documentary.documentary-template]
sources:
- S59
- S62
test_context: 'Review setup: Windows 11; public Blender 4.x / After Effects 2025 workflows;
 not every version behaves the same.'
known_failures: 'Known failures: plugin/version gaps break rigs or renders; font and
 asset licenses need separate checks.'
verified: 2026-11-22
source_kind: sourced
content_type: practical-guide
formats: ["animation-comic", "motion-graphics-loop"]
stages: ["storyboard", "generation"]
---
<p>The usual mistake is every letter flying, spinning and morphing while nobody finishes reading. Give the line enough hold time, then animate the entrance: under 0.3 seconds in, at least 1.5 seconds hold.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="mg-typography-core">
 <img src="/images/diagrams/en/mg-typography.svg" alt="Structure diagram for Motion Typography: Read, Then Move.">
 <figcaption>Follow the arrows for Motion Typography: Read, Then Move: begin with Make a static version and check it at phone width; move on to Animate a six-frame entrance using only position and opacity.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-mg-typography-deep-check">
 <img src="/images/diagrams/en/animation-mg-typography-check-en.svg" width="1280" height="720" alt="Motion Typography: Read, Then Move three-step field check diagram">
</figure>

## The frame-by-frame answer
<p><strong>Type must read at rest before it moves; reading while moving cuts comprehension in half.</strong></p>

## Type animation is readable before beautiful

<p>One move per line: fade, rise or mask, not three at once.</p>

## MG typography: grid first, animation second

<p>Type animation looks messy not because of the animation, but because there is no grid. Set baseline, tracking and safe area first, then move the type. Without a grid, more motion means more mess.</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>Define first</th><th>Value</th><th>Purpose</th></tr></thead><tbody>
<tr><td>Baseline grid</td><td>Divide frame height into 8–12 rows</td><td>Align multiple lines</td></tr>
<tr><td>Tracking</td><td>Chinese 0, English -2% to +2%</td><td>Avoid loose or cramped lines</td></tr>
<tr><td>Safe area</td><td>12% top and bottom on vertical</td><td>Platform UI does not cover text</td></tr>
<tr><td>Weights</td><td>Two maximum</td><td>Clear hierarchy</td></tr>
</tbody></table></div>
<h3>Project-level checks</h3>
<ol><li>Check the font license for commercial use. Display and body fonts are licensed separately; "downloadable" is not "usable."</li><li>Use two or three motions only: position, mask, weight change. Do not fly every letter.</li><li>In mixed Chinese/English, set English at 80–90% of the Chinese size on the same baseline.</li><li>Review at phone size; minimum type is 24px at 1080 width.</li></ol>
<p>If the client asks for "all the type to move," cut a five-second sample first. Too much motion eats the message.</p>

## Scope and limits

<p>Type is not decoration. Readability first: contrast, size, leading. Use display faces for titles, not long sentences.</p>
<ul><li>Do not use white flashes and pushes as universal transitions; unreadable type wastes the motion. Regional note for US / UK / EU readers This English page keeps mainland-China examples where they are part of the method. Read platform names as examples, not as the only market: Douyin ↔ TikTok/Reels, Bilibili ↔ YouTube, Xiaohongshu ↔ Instagram/Pinterest; RMB figures are not converted here. Contracts, tax, insurance and consent rules differ by market; use the local currency and local counsel before signing or invoicing</li></ul>

## How to do it

<ol><li>Make a static version and check it at phone width.</li><li>Animate a six-frame entrance using only position and opacity.</li><li>Do not add rotation, scale, and glow at once; protect the information.</li></ol>

## Reusable output

<a href="../../assets/templates/mg-typography-record.en.md" download>Download the Motion Typography: Read, Then Move work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | The static version reads at phone width and the longest line stays in frame. | Pass / fail, with date |
| Check 2 | The entrance moves only position and opacity, not rotation and scale together. | Pass / fail, with date |
| Check 3 | Muted playback still communicates the order of information. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "MG typography: grid first, animation second" section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Type animation is readable before beautiful" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)

<!-- SOURCES_END -->
