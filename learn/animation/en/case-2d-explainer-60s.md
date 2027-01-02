---
id: animation.case.case-2d-explainer-60s.en
site: animation
type: case
lang: en
route_role: core
translation_key: animation.case.case-2d-explainer-60s
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "Case breakdown: 8-layer structure of a 60-second 2D explainer animation"
summary: "A 60-second 2D explainer built in four 15-second sections with at most eight layers: one action per section, with subtitles and graphics handed off as separate layers."
slug: case-2d-explainer-60s
aliases: [case-2d-explainer-60s]
canonical_site: animation
canonical_path: /en/article/case-2d-explainer-60s/
status: published
difficulty: beginner
stage: animation
format: case-study
diagram: /images/diagrams/en/cr-case-2d-explainer-60s-en.svg
diagram_alt: "Four-step check diagram for Case breakdown: 8-layer structure of a 60-second 2D explainer animation"
diagram_caption: 'This figure maps Case breakdown: 8-layer structure of a 60-second 2D explainer animation in order — Split 60 seconds into four 15-second sections; each states one action and one number, with only four keywords in the whole film; then Create eight named layers, give characters two loop actions of no more than 24 frames each.'
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
content_type: practical-guide
formats: ["kids-storybook", "animation-comic", "explainer-tutorial"]
stages: []
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<p>Task: a two-person team has 4 days to make a 60-second 2D explainer in four 15-second sections, keeping the film to eight layers or fewer and delivering an editable layered project.</p>
<!-- DIAGRAM_START -->

## Diagram

<figure data-media-id="case-2d-explainer-60s-core">
 <img src="/images/diagrams/en/cr-case-2d-explainer-60s-en.svg" width="1280" height="720" alt="Four-step check diagram for Case breakdown: 8-layer structure of a 60-second 2D explainer animation">
 <figcaption>This figure maps Case breakdown: 8-layer structure of a 60-second 2D explainer animation in order — Split 60 seconds into four 15-second sections; each states one action and one number, with only four keywords in the whole film; then Create eight named layers, give characters two loop actions of no more than 24 frames each.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## The frame-by-frame answer
<p><strong>split 60 seconds into four 15-second sections, each explaining one action; fix the stack at eight layers background, character, prop, arrow, subtitle, title, number and mask, with subtitles editable on their own.</strong></p>

## Scope and limits

<ul><li>Explainers needing complex 3D space</li><li>Interview animation with sentence-level lip-sync</li></ul>

## How to do it

<ol><li>Split 60 seconds into four 15-second sections; each states one action and one number, with only four keywords in the whole film.</li><li>Create eight named layers, give characters two loop actions of no more than 24 frames each.</li><li>Keep each subtitle under 45 characters in the lower safe area; hide the subtitle layer and export one clean version.</li><li>Export a 24fps 1080p master, check layer count, subtitles and safe areas section by section, then deliver the layered project.</li></ol>

## Worked example

Set-up: 60 seconds, 4 sections, 24fps, 8 layers max. Recalc: 4 sections x 15 seconds = 60 seconds and 4 x 24fps x 15 = 1440 frames; at 45 characters per subtitle the film carries at most 180 characters; exports are 2 videos plus 1 project. Retest: every section shows 8 layers in the panel.

## Failure and fix

The failures below are the ones that most often break Case breakdown; each entry for “Case breakdown: 8-layer structure of a 60-second 2D explainer animation” names the cause and the check that proves the fix.
- Symptom: Arrow points at the wrong prop; Cause: Keyframes are off by 3 frames; Fix: Shift the arrow in-point 3 frames later and recheck.
- Symptom: Subtitle covers a hand; Cause: Placed outside the lower safe area; Fix: Move it up 40 pixels and check on phone width.
- Symptom: Export exceeds 80 MB; Cause: Bitrate set to 16 Mbps; Fix: Re-export at 8 Mbps and check text sharpness.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Film runs 60 seconds in four 15-second sections, 1440 frames total | Pass / fail, with date |
| Check 2 | Exactly 8 layers with subtitles on their own layer | Pass / fail, with date |
| Check 3 | Each section covers 1 action and 1 number | Pass / fail, with date |
| Check 4 | Each subtitle stays under 45 characters and clear of the subject | Pass / fail, with date |
| Check 5 | All 3 deliverables: master, clean version and layered project | Pass / fail, with date |
| Check 6 | Loop start and end frames differ by no more than 2 pixels | Pass / fail, with date |

## Same-site next reads

<a href="../case-loop-game-asset/">Case breakdown: delivering an 8-frame looping game prop at 24fps</a> · <a href="../path-2d-short/">7-day 2D short film learning path</a>

<figure data-media-id="animation-case-2d-explainer-60s-deep-check">
 <img src="/images/diagrams/en/animation-case-2d-explainer-60s-check-en.svg" width="1280" height="720" alt="Case breakdown: 8-layer structure of a 60-second 2D explainer animation — three-step field check diagram">
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, frame rates, keyframe spacing and loop lengths shift with the software, aspect ratio and character scale, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
