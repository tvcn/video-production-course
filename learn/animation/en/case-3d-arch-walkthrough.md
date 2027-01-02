---
id: animation.case.case-3d-arch-walkthrough.en
site: animation
type: case
lang: en
route_role: core
translation_key: animation.case.case-3d-arch-walkthrough
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "Case breakdown: a single-shot camera path for a 45-second 3D architecture walkthrough"
summary: "A 45-second architecture walkthrough with one virtual camera and three materials: lock the camera curve, then materials, lighting and a 24fps export."
slug: case-3d-arch-walkthrough
aliases: [case-3d-arch-walkthrough]
canonical_site: animation
canonical_path: /en/article/case-3d-arch-walkthrough/
status: published
difficulty: intermediate
stage: animation
format: case-study
diagram: /images/diagrams/en/cr-case-3d-arch-walkthrough-en.svg
diagram_alt: "Four-step check diagram for Case breakdown: a single-shot camera path for a 45-second 3D architecture walkthrough"
diagram_caption: 'Visual walkthrough of Case breakdown: a single-shot camera path for a 45-second 3D architecture walkthrough: Split the 45-second path into 10 seconds at the entrance, 20 in the atrium and 15 on the roof; mark three key camera positions on the plan; after that, Attach the camera to a path curve, lock speed at 2 meters per second and check the turn radius clears walls.'
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
content_type: practical-guide
formats: ["animation-comic"]
stages: []
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<p>Task: an archviz team has 3 days to deliver a 45-second 3D architecture walkthrough using one virtual camera, three materials and one path, logging camera speed, samples and export settings.</p>
<!-- DIAGRAM_START -->

## Diagram

<figure data-media-id="case-3d-arch-walkthrough-core">
 <img src="/images/diagrams/en/cr-case-3d-arch-walkthrough-en.svg" width="1280" height="720" alt="Four-step check diagram for Case breakdown: a single-shot camera path for a 45-second 3D architecture walkthrough">
 <figcaption>Visual walkthrough of Case breakdown: a single-shot camera path for a 45-second 3D architecture walkthrough: Split the 45-second path into 10 seconds at the entrance, 20 in the atrium and 15 on the roof; mark three key camera positions on the plan; after that, Attach the camera to a path curve, lock speed at 2 meters per second and check the turn radius clears walls.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## The motion fix
<p><strong>split 45 seconds into 10 seconds at the entrance, 20 in the atrium and 15 on the roof; lock the camera at 2 meters per second, keep three materials, and render 128 samples per frame for a 24fps export.</strong></p>

## Scope and limits

<ul><li>Guided tours with a live presenter on camera</li><li>Pitch demos relying on unlicensed model libraries</li></ul>

## How to do it

<ol><li>Split the 45-second path into 10 seconds at the entrance, 20 in the atrium and 15 on the roof; mark three key camera positions on the plan.</li><li>Attach the camera to a path curve, lock speed at 2 meters per second and check the turn radius clears walls.</li><li>Build only three materials: concrete, glass and metal; give glass its own reflection layer and log roughness.</li><li>Render 1080 frames at 128 samples, inspect frames 1, 540 and 1080, then export a 24fps master and one path project.</li></ol>

## Worked example

Set-up: 45 seconds, 24fps, 3 path segments, 3 materials. Recalc: 45 seconds x 24fps = 1080 frames; at 2 meters per second the route covers 90 meters: 20 at the entrance, 40 in the atrium, 30 on the roof; 128 samples per frame means 384 samples checked across 3 frames. Retest: at frame 540 the atrium width matches the plan within 0.2 meters.

## Failure and fix

The failures below cover the most common ways Case breakdown goes wrong; the “Case breakdown: a single-shot camera path for a 45-second 3D architecture walkthrough” failure table ties every symptom to a cause and a check.
- Symptom: Floor reflection looks like a mirror; Cause: Roughness was left at 0; Fix: Set roughness to 0.25 and re-render the segment.
- Symptom: Roof segment is overexposed; Cause: Sun strength still at the interior value; Fix: Drop sun strength 2 stops and check the histogram.
- Symptom: Camera jitters at the path end; Cause: No ease-out on the curve endpoint; Fix: Add ease-out to the last 24 frames and re-render.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Film runs 45 seconds at 24fps, 1080 frames total | Pass / fail, with date |
| Check 2 | Three path segments run 10, 20 and 15 seconds | Pass / fail, with date |
| Check 3 | No more than 3 materials with a complete rights list | Pass / fail, with date |
| Check 4 | Frames 1, 540 and 1080 show no clipping or clipping highlights | Pass / fail, with date |
| Check 5 | One path project and one master with versioned names | Pass / fail, with date |
| Check 6 | Camera speed stays within 2 meters per second throughout | Pass / fail, with date |

## Same-site next reads

<a href="../case-2d-explainer-60s/">Case breakdown: 8-layer structure of a 60-second 2D explainer animation</a> · <a href="../case-loop-game-asset/">Case breakdown: delivering an 8-frame looping game prop at 24fps</a>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, frame rates, keyframe spacing and loop lengths shift with the software, aspect ratio and character scale, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
