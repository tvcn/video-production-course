---
id: post.vfx.tracking.en
site: post
type: article
lang: en
route_role: core
translation_key: post.vfx.tracking
translation_status: ai_edited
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
diagram_caption: 'The diagram lays out Tracking: Put the Point on Something Real as a working sequence: first, Place three points: a textured corner, a high-contrast mark, and a backup; next, Switch to manual keys when a point is occluded.'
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
content_type: practical-guide
formats: []
stages: ["generation"]
---
<p>Tracking points belong on real, textured, unobstructed surfaces; a flat wall will drift.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="tracking-core">
 <img src="/images/diagrams/en/tracking.svg" alt="Structure diagram for Tracking: Put the Point on Something Real.">
 <figcaption>The diagram lays out Tracking: Put the Point on Something Real as a working sequence: first, Place three points: a textured corner, a high-contrast mark, and a backup; next, Switch to manual keys when a point is occluded.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-tracking-deep-check">
 <img src="/images/diagrams/en/post-tracking-check-en.svg" width="1280" height="720" alt="Tracking: Put the Point on Something Real three-step field check diagram">
</figure>

## The post fix
<p><strong>Put tracking points on real, textured, unoccluded surfaces; a flat wall will drift.</strong></p>

## How to choose points

<p>Choose textured, high-contrast, non-repeating features: a wall corner, label, screw or floor pattern. Do not put points on a flat wall, a mirror, a fast-moving hand or an ear that hair will cover.</p><p>Use at least three points for planar tracking and six at different depths for 3D. More is not better; a point that survives occlusion is.</p>

## Solve order

<ol><li>Set origin and scale before solving. Do not change lens distortion while solving.</li><li>Solve translation/rotation/scale first, then perspective. If the error is large, go back to manual keys.</li><li>Check reprojection: stick a test grid to the plate; the edge must not slide.</li></ol><p>For motion-blurred shots, compensate or key manually first. Do not make the tracker guess.</p>

## Solve log

<p>Log lens, focal length, tracking software version, solve error, manual key count and occlusion sections. When the error grows, check these fields before re-solving the whole shot.</p>

## Boundary

## Scope and limits

Do not put points on a flat wall or mirror; the tracker has nothing to grab

## How to do it

<ol><li>Place three points: a textured corner, a high-contrast mark, and a backup.</li><li>Switch to manual keys when a point is occluded.</li><li>Play the whole shot and check for drift or sliding.</li></ol>

## Worked example

<p>Short test run for "Tracking: Put the Point on Something Real", not a real client record: start with Place three points: a textured corner, a high-contrast mark, and a backup; continue with Switch to manual keys when a point is occluded; land on Play the whole shot and check for drift or sliding. Then verify Reprojection error at delivery size is 1–2px or less; no slide at 200%. If "Tracking: Put the Point on Something Real" fails, return to the controlling step and rerun.</p>

## Reusable output

<a href="../../assets/templates/tracking-record.en.md" download>Download the Tracking: Put the Point on Something Real work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Reprojection error at delivery size is 1–2px or less; no slide at 200%. | Pass / fail, with date |
| Check 2 | Play the full shot: no scale drift, foot slide or sudden point jump. | Pass / fail, with date |
| Check 3 | Occlusion sections have manual keys and no hard transition. | Pass / fail, with date |
| Check 4 | Log tracking software, version, lens, focal length, solve error and manual key count. | Pass / fail, with date |
| Check 5 | At least two of three points stay visible and textured through the shot. | Pass / fail, with date |
| Check 6 | When occlusion happens, manual keys take over with no hard jump. | Pass / fail, with date |
| Check 7 | On full playback the tracked surface shows no slide or scale drift. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S30] [DaVinci Resolve: Official Documentation](https://www.blackmagicdesign.com/products/davinciresolve) — Accessed 2026-11-26. Used to check terminology and method against official Resolve product/documentation entry, not a third-party tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check terminology and method against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
