---
id: post.vfx.cg-integration.en
site: post
type: article
lang: en
route_role: core
translation_key: post.vfx.cg-integration
translation_status: ai_edited
title: 'CG Integration: Match Light, Shadow, Atmosphere'
summary: CG integration matches light direction, shadow softness, and atmosphere before
 detail.
slug: cg-integration
aliases:
- cg-integration
canonical_site: post
canonical_path: /en/article/cg-integration/
status: published
diagram: /images/diagrams/en/cg-integration.svg
diagram_alt: 'Structure diagram for CG Integration: Match Light, Shadow, Atmosphere.'
diagram_caption: 'Follow the arrows for CG Integration: Match Light, Shadow, Atmosphere: begin with Match the key direction so CG and live plate receive the same light; move on to Match shadow softness and atmospheric haze to set depth.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.vfx.cleanup, post.color.color, shoot.camera.composition]
source_kind: experience
content_type: practical-guide
formats: []
stages: []
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<p>CG-live integration fails at light direction and lens distortion. Record the live key position, color temperature, focal length and aperture, then render CG with the same set. Color can be graded; light position cannot.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="cg-integration-core">
 <img src="/images/diagrams/en/cg-integration.svg" alt="Structure diagram for CG Integration: Match Light, Shadow, Atmosphere.">
 <figcaption>Follow the arrows for CG Integration: Match Light, Shadow, Atmosphere: begin with Match the key direction so CG and live plate receive the same light; move on to Match shadow softness and atmospheric haze to set depth.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-cg-integration-deep-check">
 <img src="/images/diagrams/en/post-cg-integration-check-en.svg" width="1280" height="720" alt="CG Integration: Match Light, Shadow, Atmosphere three-step field check diagram">
</figure>

## The edit-room answer
<p><strong>CG integration matches light direction, shadow softness, and atmosphere before detail.</strong></p>

## Share light and lens before color

<p>Compare a gray ball and chart before comp; match CG reflection, shadow and grain to the plate.</p>

## Scope and limits

<p>CG cannot save a bad plate. Wrong motion blur or perspective makes effects look worse; shoot it right first.</p>
<ul><li>Do not start with detail; if light and shadow are wrong, more detail looks faker</li></ul>

## How to do it

<ol><li>Match the key direction so CG and live plate receive the same light.</li><li>Match shadow softness and atmospheric haze to set depth.</li><li>Match grain and lens distortion last, then add detail.</li></ol>

## Worked example

<p>Short test run for "CG Integration: Match Light, Shadow, Atmosphere", not a real client record: start with Match the key direction so CG and live plate receive the same light; continue with Match shadow softness and atmospheric haze to set depth; land on Match grain and lens distortion last, then add detail. Then verify CG and plate share the key direction and shadows fall on the same side. If "CG Integration: Match Light, Shadow, Atmosphere" fails, return to the controlling step and rerun.</p>

## Reusable output

<a href="../../assets/templates/cg-integration-record.en.md" download>Download the CG Integration: Match Light, Shadow, Atmosphere work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | CG and plate share the key direction and shadows fall on the same side. | Pass / fail, with date |
| Check 2 | Shadow softness and haze match so the layers do not look pasted. | Pass / fail, with date |
| Check 3 | Grain and distortion align and the CG boundary disappears at delivery size. | Pass / fail, with date |

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, editing, grading and sound settings shift with the software version, playback device and monitoring environment, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
