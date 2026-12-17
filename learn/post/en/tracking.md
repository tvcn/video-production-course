---
id: post.vfx.tracking.en
site: post
type: article
lang: en
route_role: core
translation_key: post.vfx.tracking
translation_status: reviewed
title: 'Tracking: Put the Point on Something Real'
summary: Put tracking points on real, textured, unoccluded surfaces; a flat wall will
  drift.
slug: tracking
aliases:
- tracking
canonical_site: post
canonical_path: /en/article/tracking/
status: published
diagram: /images/diagrams/en/tracking.svg
diagram_alt: 'Structure diagram for Tracking: Put the Point on Something Real.'
diagram_caption: 'Watch "Place three points: a textured corner, a high-contrast" and
  "Switch to manual keys when a point is"; judge whether removing one shot makes the
  scene faster rather than muddier.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.editing.transitions, post.editing.versioning, shoot.camera.composition]
source_kind: sourced
sources:
- S30
- S59
- S59
---
<!-- DEEP_DIVE_START -->
<p>Tracking points belong on real, textured, unobstructed surfaces; a flat wall will drift.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="tracking-core">
  <img src="/images/diagrams/en/tracking.svg" alt="Structure diagram for Tracking: Put the Point on Something Real.">
  <figcaption>Watch "Place three points: a textured corner, a high-contrast" and "Switch to manual keys when a point is"; judge whether removing one shot makes the scene faster rather than muddier.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-tracking-deep-check">
  <img src="/images/diagrams/en/post-tracking-check-en.svg" width="1280" height="720" alt="Tracking: Put the Point on Something Real three-step field check diagram">
  <figcaption>Compare these three checks before starting: Place three points; Switch to manual keys when a point is occluded. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Choose textured, high-contrast, non-repeating features: a wall corner, label, screw or floor pattern

Conclusion:Put tracking points on real, textured, unoccluded surfaces; a flat wall will drift.

<p><strong>How to choose points</strong></p>
<p>Choose textured, high-contrast, non-repeating features: a wall corner, label, screw or floor pattern. Do not put points on a flat wall, a mirror, a fast-moving hand or an ear that hair will cover.</p><p>Use at least three points for planar tracking and six at different depths for 3D. More is not better; a point that survives occlusion is.</p>

<p><strong>Solve order</strong></p>
<ol><li>Set origin and scale before solving. Do not change lens distortion while solving.</li><li>Solve translation/rotation/scale first, then perspective. If the error is large, go back to manual keys.</li><li>Check reprojection: stick a test grid to the plate; the edge must not slide.</li></ol><p>For motion-blurred shots, compensate or key manually first. Do not make the tracker guess.</p>

<p><strong>Solve log</strong></p>
<p>Log lens, focal length, tracking software version, solve error, manual key count and occlusion sections. When the error grows, check these fields before re-solving the whole shot.</p>

<p><strong>Boundary</strong></p>
<p>This page only covers "Tracking: Put the Point on Something Real"; it does not replace Transitions: Mark Time, Do Not Hide It, Versioning: Never Name It Final, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Place three tracking points: a textured corner, a high-contrast mark, and a backup | This page only covers "Tracking: Put the Point on Something Real"; it does not replace Transitions: Mark Time, Do Not Hide It, Versioning: Never Name It Final, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here. |
| Field conditions | Field practice: Place three points: a textured corner, a high-contrast mark, and a backup | Do not put points on a flat wall or mirror; the tracker has nothing to grab |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Do this

<p>Place three tracking points: a textured corner, a high-contrast mark, and a backup. If one gets blocked, switch to manual keyframes.</p>

<ol><li>Place three points: a textured corner, a high-contrast mark, and a backup.</li><li>Switch to manual keys when a point is occluded.</li><li>Play the whole shot and check for drift or sliding.</li></ol>

## Worked example

Conditions: Put tracking points on real

| Step | Operation | Observable result |
|---|---|---|
| 1 | Place three points: a textured corner, a high-contrast mark, and a backup | Reprojection error at delivery size is 1–2px or less; no slide at 200% |
| 2 | Switch to manual keys when a point is occluded | Play the full shot: no scale drift, foot slide or sudden point jump |
| 3 | Play the whole shot and check for drift or sliding | Occlusion sections have manual keys and no hard transition. |

Recompute: place 3 points on a textured corner, a high-contrast mark and a spare, keep reprojection under 2 pixels, and review the whole shot for drift.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| This page only covers "Tracking: Put the Point on Something Real" | Place three points: a textured corner, a high-contrast mark, and a backup | Switch to manual keys when a point is occluded. | Reprojection error at delivery size is 1–2px or less; no slide at 200% |
| Do not put points on a flat wall or mirror; the tracker has nothing to grab. | Play the whole shot and check for drift or sliding. | Flat wall: no texture, so the tracker drifts. | Play the full shot: no scale drift, foot slide or sudden point jump |
| Put tracking points on real | Choose textured, high-contrast, non-repeating features: a wall corner, label, screw or floor pattern | Do not put points on a flat wall or mirror; the tracker has nothing to grab. | Occlusion sections have manual keys and no hard transition. |

## Failure and fix

<p>Do not put points on a flat wall or mirror; the tracker has nothing to grab.</p>

<ol><li>Flat wall: no texture, so the tracker drifts. Add temporary marks or key manually.</li><li>Reflective or transparent surface: the point moves and the solve scales. Move to nearby real texture.</li><li>Rolling shutter: fast pans warp the plate. Undistort first or change the lens.</li><li>Occlusion: points disappear and do not recover. Place backup points and switch to manual keys.</li></ol>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("At least two of three points stay visible and textured through the shot"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("When occlusion happens, manual keys take over with no hard jump"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not put points on a flat wall or mirror; the tracker has nothing to grab.</li></ul>

## Reusable output

<a href="../../assets/templates/tracking-record.en.md" download>Download the Tracking: Put the Point on Something Real work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "This page only covers "Tracking: Put the Point on Something Real"", with "Place three points: a textured corner, a high-contrast mark, and a backup" as the first action and "Reprojection error at delivery size is 1–2px or less; no slide at 200%" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Place three points: a textured corner, a high-contrast mark, and a backup.". If any of the three items does not match, return to step one and write down why.

## Check

<ul><li>Reprojection error at delivery size is 1–2px or less; no slide at 200%.</li><li>Play the full shot: no scale drift, foot slide or sudden point jump.</li><li>Occlusion sections have manual keys and no hard transition.</li><li>Log tracking software, version, lens, focal length, solve error and manual key count.</li></ul>

<p>Check lens-distortion calibration and focal length first, then whether points were occluded. Do not re-solve the whole shot immediately. Save the previous solve so you can roll back.</p>

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> At least two of three points stay visible and textured through the shot.</li><li><strong>2.</strong> When occlusion happens, manual keys take over with no hard jump.</li><li><strong>3.</strong> On full playback the tracked surface shows no slide or scale drift.</li></ul>

<ul><li>At least two of three points stay visible and textured through the shot.</li><li>When occlusion happens, manual keys take over with no hard jump.</li><li>On full playback the tracked surface shows no slide or scale drift.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Take 30 seconds of footage and make an A/B, changing only "Place three points: a textured corner, a high-contrast". Note one timecode and one difference before keeping it.</p>



<figure class="article-photo" data-media-id="photo-post-meeting-of-the-mind-script-open" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-meeting-of-the-mind-script-open-400.webp 640w, /assets/media/derived/photo-post-meeting-of-the-mind-script-open-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-meeting-of-the-mind-script-open-800.webp" alt="Licensed stock context photo related to Tracking: Put the Point on Something Real (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Tracking: Put the Point on Something Real. <span class="media-credit">Photo: Sgerbic · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-the-production-of-a-post-house-met-dp879409" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-the-production-of-a-post-house-met-dp879409-400.webp 640w, /assets/media/derived/photo-post-the-production-of-a-post-house-met-dp879409-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-the-production-of-a-post-house-met-dp879409-800.webp" alt="Licensed stock context photo related to Tracking: Put the Point on Something Real (not a test of this page)" width="1280" height="991" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Tracking: Put the Point on Something Real. <span class="media-credit">Photo: Thomas Rowlandson · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Shot Sheet: Number, Framing, Action, Duration](https://story.tvcn.org/en/article/shot-sheet/) upstream, [LED Volume: Track First, Light Second](https://shoot.tvcn.org/en/article/led-volume/) downstream and [CG Integration: Match Light, Shadow, Atmosphere](https://post.tvcn.org/en/article/cg-integration/) sideways.

## References and further reading

- [S30] [DaVinci Resolve: Official Documentation](https://www.blackmagicdesign.com/products/davinciresolve) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "On set" section against official Resolve product/documentation entry, not a third-party tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Do this" section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->

