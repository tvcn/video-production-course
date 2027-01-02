---
id: shoot.article.article-exposure-swap.en
site: shoot
type: article
lang: en
route_role: core
translation_key: shoot.article.article-exposure-swap
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "Exposure swaps: doubling ISO equals one stop of shutter"
summary: "One worked example of swapping exposure controls: ISO 100 to 200 adds 1 stop, shutter 1/50 to 1/100 removes 1 stop, and brightness stays the same."
slug: article-exposure-swap
aliases: [article-exposure-swap]
canonical_site: shoot
canonical_path: /en/article/article-exposure-swap/
status: published
difficulty: beginner
stage: gear
format: guide
diagram: /images/diagrams/en/cr-article-exposure-swap-en.svg
diagram_alt: "Four-step check diagram for Exposure swaps: doubling ISO equals one stop of shutter"
diagram_caption: 'This figure maps Exposure swaps: doubling ISO equals one stop of shutter in order — Shoot a baseline at 1/50 and ISO 100, confirm normal brightness and no clipped histogram; then Move shutter from 1/50 to 1/100, losing 1 stop, and take a frame to confirm it darkens.'
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [shoot.camera.exposure, shoot.sound.wireless-lav, shoot.lighting.ratio]
content_type: practical-guide
formats: []
stages: ["generation"]
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<p>Task: indoors at 1/50 second and ISO 100 with normal exposure, you want 1/100 second to reduce motion blur; calculate what ISO restores brightness.</p>
<!-- DIAGRAM_START -->

## Diagram

<figure data-media-id="article-exposure-swap-core">
 <img src="/images/diagrams/en/cr-article-exposure-swap-en.svg" width="1280" height="720" alt="Four-step check diagram for Exposure swaps: doubling ISO equals one stop of shutter">
 <figcaption>This figure maps Exposure swaps: doubling ISO equals one stop of shutter in order — Shoot a baseline at 1/50 and ISO 100, confirm normal brightness and no clipped histogram; then Move shutter from 1/50 to 1/100, losing 1 stop, and take a frame to confirm it darkens.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## The set answer
<p><strong>shutter from 1/50 to 1/100 removes one stop of light and ISO 100 to 200 adds one stop back; brightness holds, at the cost of slightly more noise.</strong></p>

## Scope and limits

<ul><li>ND filters and studio flash sync</li><li>High-speed or long-exposure specialty work</li></ul>

## How to do it

<ol><li>Shoot a baseline at 1/50 and ISO 100, confirm normal brightness and no clipped histogram.</li><li>Move shutter from 1/50 to 1/100, losing 1 stop, and take a frame to confirm it darkens.</li><li>Double ISO from 100 to 200 for 1 stop back with aperture unchanged and take a comparison frame.</li><li>Compare histograms and noise in both frames, logging shutter, ISO and the one-stop swap conclusion.</li></ol>

## Worked example

Set-up: baseline 1/50, ISO 100, aperture fixed. Recalc: shutter 1/50 to 1/100 is 1 stop or half the light; ISO 100 to 200 is 1 stop or double gain; 1/2 x 2 = 1, brightness unchanged. Retest: two frames differ in mean brightness by 5% or less, with slightly more noise at ISO 200.

## Failure and fix

The failures below cover the most common ways Exposure swaps goes wrong; each symptom for “Exposure swaps: doubling ISO equals one stop of shutter” names its cause and the check that proves the fix.
- Symptom: Two controls change and frame overexposes; Cause: Aperture moved too; Fix: Lock aperture and swap only shutter and ISO.
- Symptom: Noise too heavy; Cause: ISO raised 2 stops; Fix: Add one lamp or drop shutter 1 stop instead.
- Symptom: Histogram unreliable; Cause: Auto exposure active; Fix: Switch to manual exposure and relock before comparing.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Baseline is 1/50, ISO 100, aperture fixed | Pass / fail, with date |
| Check 2 | Shutter 1/50 to 1/100 stated as 1 stop less light | Pass / fail, with date |
| Check 3 | ISO 100 to 200 stated as 1 stop more gain | Pass / fail, with date |
| Check 4 | Recalc 1/2 x 2 = 1 for equal brightness | Pass / fail, with date |
| Check 5 | Two frames differ in mean brightness by 5% or less | Pass / fail, with date |
| Check 6 | Logs noise change at ISO 200 and a verdict | Pass / fail, with date |

## Same-site next reads

<a href="../article-wind-sound/">Windproof location sound: 3 fixes and one 30-second test</a> · <a href="../history-weather-window/">Exterior shooting and weather windows: from watching the sky to 3-hour window sheets</a>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, camera position, focal length, exposure and sound change with the camera, lens and on-location light, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
