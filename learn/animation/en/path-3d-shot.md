---
id: animation.path.path-3d-shot.en
site: animation
type: path
lang: en
route_role: core
translation_key: animation.path.path-3d-shot
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "5-day single-shot 3D learning path"
summary: "A five-day route to a 5-second single 3D shot with one computer and existing models: blockout on day 1, materials on day 2, lighting on day 3, rendering on day 4 and composite delivery on day 5."
slug: path-3d-shot
aliases: [path-3d-shot]
canonical_site: animation
canonical_path: /en/article/path-3d-shot/
status: published
difficulty: intermediate
stage: animation
format: learning-path
diagram: /images/diagrams/en/cr-path-3d-shot-en.svg
diagram_alt: "Four-step check diagram for 5-day single-shot 3D learning path"
diagram_caption: 'One-page diagram: 5-day single-shot 3D learning path — block three main objects and one camera with gray models, locking start and end positions within 5 seconds; after that, apply only three materials and log each color, roughness value and license source.'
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
<p>Task: a learner with basic modeling knowledge has 5 days for one 5-second 3D shot, handing off one file for each of five stages: blockout, materials, lighting, render and delivery.</p>
<!-- DIAGRAM_START -->

## Diagram

<figure data-media-id="path-3d-shot-core">
 <img src="/images/diagrams/en/cr-path-3d-shot-en.svg" width="1280" height="720" alt="Four-step check diagram for 5-day single-shot 3D learning path">
 <figcaption>One-page diagram: 5-day single-shot 3D learning path — block three main objects and one camera with gray models, locking start and end positions within 5 seconds; after that, apply only three materials and log each color, roughness value and license source.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## The frame-by-frame answer
<p><strong>advance one stage per day; a 5-second shot at 24fps is 120 frames. Confirm blockout scale and camera before materials and lighting, and compare at least two sample settings when rendering.</strong></p>

## Scope and limits

<ul><li>Complex shots needing rigging and character animation</li><li>Commercial delivery relying on unlicensed model libraries</li></ul>

## How to do it

<ol><li>Day 1: block three main objects and one camera with gray models, locking start and end positions within 5 seconds.</li><li>Day 2: apply only three materials and log each color, roughness value and license source.</li><li>Day 3: place two lights plus ambient, render one still to confirm subject brightness and background separation.</li><li>Day 4: compare 64 and 128 sample stills, render 120 frames at the chosen setting; day 5: composite and export the master.</li></ol>

## Worked example

Set-up: 5 seconds, 24fps, 1 shot, 3 materials, 2 lights. Recalc: 5 seconds x 24fps = 120 frames; test 1 frame at 64 samples and 1 at 128, then render all 120 at 128; deliver 1 master, 1 project and 2 stills for 4 items. Retest: frames 1 and 120 share the same camera position.

## Failure and fix

The failures below are the ones that most often break 5-day single-shot 3D learning path; each failure below ties “5-day single-shot 3D learning path” to a named cause and a concrete check.
- Symptom: Blockout proportions look top-heavy; Cause: Objects were scaled without real units; Fix: Rescale in meters and check camera height.
- Symptom: Materials look like plastic; Cause: Roughness was set to 0.1 everywhere; Fix: Set per-material roughness between 0.35 and 0.6.
- Symptom: Rendered frames show noise; Cause: Sampling stayed at 64; Fix: Switch to 128 samples and re-render the frame.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Five days cover five stages with five stage files | Pass / fail, with date |
| Check 2 | Film is 5 seconds at 24fps, 120 frames | Pass / fail, with date |
| Check 3 | At most 3 materials with license sources logged | Pass / fail, with date |
| Check 4 | Lighting uses 2 lights plus ambient with a still check | Pass / fail, with date |
| Check 5 | One still each at 64 and 128 samples | Pass / fail, with date |
| Check 6 | Master and project backed up twice with versioned names | Pass / fail, with date |

## Same-site next reads

<a href="../template-animatic-sheet/">Animatic sheet: a 6-shot rhythm check template</a> · <a href="../template-rig-checklist/">Rig handoff checklist: a 3-bone-chain test template</a>

<figure data-media-id="animation-path-3d-shot-deep-check">
 <img src="/images/diagrams/en/animation-path-3d-shot-check-en.svg" width="1280" height="720" alt="5-day single-shot 3D learning path — three-step field check diagram">
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, frame rates, keyframe spacing and loop lengths shift with the software, aspect ratio and character scale, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
