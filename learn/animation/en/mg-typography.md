---
id: animation.motion-graphics.mg-typography.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.motion-graphics.mg-typography
translation_status: reviewed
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
diagram_caption: Watch "Make a static version and check it at" and "Animate a six-frame
  entrance using only position and"; judge whether the speed split between foreground,
  midground and background reads in one move.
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
---
<!-- DEEP_DIVE_START -->
<p>The usual mistake is every letter flying, spinning and morphing while nobody finishes reading. Give the line enough hold time, then animate the entrance: under 0.3 seconds in, at least 1.5 seconds hold.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="mg-typography-core">
  <img src="/images/diagrams/en/mg-typography.svg" alt="Structure diagram for Motion Typography: Read, Then Move.">
  <figcaption>Watch "Make a static version and check it at" and "Animate a six-frame entrance using only position and"; judge whether the speed split between foreground, midground and background reads in one move.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-mg-typography-deep-check">
  <img src="/images/diagrams/en/animation-mg-typography-check-en.svg" width="1280" height="720" alt="Motion Typography: Read, Then Move three-step field check diagram">
  <figcaption>Compare these three checks before starting: Make a static version and check it at phone…; Animate a six-frame entrance using only…. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:One move per line: fade, rise or mask, not three at once

Conclusion:Type must read at rest before it moves; reading while moving cuts comprehension in half.

<p><strong>Type animation is readable before beautiful</strong></p>
<p>One move per line: fade, rise or mask, not three at once.</p>

<p><strong>MG typography: grid first, animation second</strong></p>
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

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Make a still version that reads at phone width | Type is not decoration. Readability first: contrast, size, leading. Use display faces for titles, not long sentences |
| Field conditions | Field practice: Check the font license for commercial use | Do not use white flashes and pushes as universal transitions; unreadable type wastes the motion. Regional note for US / UK / EU readers This English page keeps mainland-China examples where they are part of the method. Read platform names as examples, not as the only market: Douyin ↔ TikTok/Reels, Bilibili ↔ YouTube, Xiaohongshu ↔ Instagram/Pinterest; RMB figures are not converted here. Contracts, tax, insurance and consent rules differ by market; use the local currency and local counsel before signing or invoicing |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>Type is not decoration. Readability first: contrast, size, leading. Use display faces for titles, not long sentences.</p>

## Do this

<p>Make a still version that reads at phone width. Then animate six frames of entrance using position and opacity only; do not rotate, scale, and glow at once.</p>

<p>Motion typography must read at rest before it moves; reading while moving cuts speed in half.</p><ol><li>Make a static version and check it at phone width.</li><li>Animate a six-frame entrance using only position and opacity.</li><li>Do not add rotation, scale, and glow at once; protect the information.</li></ol>

## Worked example

Conditions: Windows 11; public Blender 4.x / After Effects 2025 workflows; not every version behaves the same.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Check the font license for commercial use. Display and body fonts are licensed separately; "downloadable" is not "usable." | The static version reads at phone width and the longest line stays in frame |
| 2 | Use two or three motions only: position, mask, weight change. Do not fly every letter | The entrance moves only position and opacity, not rotation and scale together |
| 3 | In mixed Chinese/English, set English at 80–90% of the Chinese size on the same baseline | Muted playback still communicates the order of information. |
| 4 | Review at phone size; minimum type is 24px at 1080 width | The static version reads at phone width and the longest line stays in frame |

Recompute: make a still version readable at phone width, then add 6 frames of entrance moving only position and opacity; at 24 fps, review once muted and confirm the reading order and that no line overflows.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Type is not decoration. | Make a static version and check it at phone width. | Animate a six-frame entrance using only position and opacity. | The static version reads at phone width and the longest line stays in frame |
| Do not use white flashes and pushes as universal transitions; unreadable type wastes the motion. | Do not add rotation, scale, and glow at once; protect the information | Check 1 is only staged ("The static version reads at phone width and the longest line stays in frame | The entrance moves only position and opacity, not rotation and scale together |
| Type must read at rest before it moves; | One move per line: fade, rise or mask, not three at once | Do not use white flashes and pushes as universal transitions; unreadable type wastes the motion. | Muted playback still communicates the order of information. |

## Failure and fix

<p>Do not use white flashes and pushes as universal transitions; unreadable type wastes the motion.</p><aside class="regional-note"><p><strong>Regional note for US / UK / EU readers</strong></p><p>This English page keeps mainland-China examples where they are part of the method. Read platform names as examples, not as the only market: Douyin ↔ TikTok/Reels, Bilibili ↔ YouTube, Xiaohongshu ↔ Instagram/Pinterest; RMB figures are not converted here. Contracts, tax, insurance and consent rules differ by market; use the local currency and local counsel before signing or invoicing.</p></aside>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("The static version reads at phone width and the longest line stays in frame"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("The entrance moves only position and opacity, not rotation and scale together"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not use white flashes and pushes as universal transitions; unreadable type wastes the motion.</li></ul>

## Reusable output

<a href="../../assets/templates/mg-typography-record.en.md" download>Download the Motion Typography: Read, Then Move work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Type is not decoration.", with "Make a static version and check it at phone width." as the first action and "The static version reads at phone width and the longest line stays in frame" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Make a static version and check it at phone width.". If any of the three items does not match, return to step one and write down why.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> The static version reads at phone width and the longest line stays in frame.</li><li><strong>2.</strong> The entrance moves only position and opacity, not rotation and scale together.</li><li><strong>3.</strong> Muted playback still communicates the order of information.</li></ul>

<ul><li>The static version reads at phone width and the longest line stays in frame.</li><li>The entrance moves only position and opacity, not rotation and scale together.</li><li>Muted playback still communicates the order of information.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong>Condition: one line of eight characters. Action: use exactly one motion: fade, rise or wipe. Pass signal: the still frame reads clearly at a glance. Failure: three motions together cut reading speed in half. Next: strip down to one motion and replay two seconds to confirm readability.</p>

<figure class="article-photo" data-media-id="photo-animation-ticaf-infomation-desk-20210207a" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-ticaf-infomation-desk-20210207a-400.webp 640w, /assets/media/derived/photo-animation-ticaf-infomation-desk-20210207a-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-ticaf-infomation-desk-20210207a-800.webp" alt="Licensed stock context photo related to Motion Typography: Read, Then Move (not a test of this page)" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Motion Typography: Read, Then Move. <span class="media-credit">Photo: Solomon203 · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Media Literacy: Five Questions for Any Video](https://context.tvcn.org/en/article/media-literacy/) upstream, [Title Design: Readable Before Cool](https://post.tvcn.org/en/article/title-design/) downstream and [Motion Rhythm: Music Beats and Frames](https://animation.tvcn.org/en/article/mg-rhythm/) sideways.

## References and further reading

- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "MG typography: grid first, animation second" section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Type animation is readable before beautiful" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
<!-- SOURCES_END -->

