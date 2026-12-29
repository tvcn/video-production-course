---
id: post.color.scopes.en
site: post
type: article
lang: en
route_role: core
translation_key: post.color.scopes
translation_status: ai_edited
title: 'Scopes: Black, White, Skin'
summary: 'Scopes answer three things: dead blacks, clipped whites, and skin line drift.'
slug: scopes
aliases:
- scopes
canonical_site: post
canonical_path: /en/article/scopes/
status: published
diagram: /images/diagrams/en/scopes.svg
diagram_alt: 'Structure diagram for Scopes: Black, White, Skin.'
diagram_caption: 'This figure maps Scopes: Black, White, Skin in order — Keep black at or above 0 and white at or below 100; then Put the skin line inside the vector scope''s skin zone.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.accessibility.sdh, post.color.secondary-correction, shoot.camera.composition]
source_kind: sourced
sources:
- S24
- S25
- S30
- S24
content_type: practical-guide
formats: []
stages: ["editing"]
---
<p>Waveform shows overall brightness and clipped highlights; vector shows saturation and hue; RGB parade shows channel alignment. Use all three to separate "bright" from "cast."</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="scopes-core">
 <img src="/images/diagrams/en/scopes.svg" alt="Structure diagram for Scopes: Black, White, Skin.">
 <figcaption>This figure maps Scopes: Black, White, Skin in order — Keep black at or above 0 and white at or below 100; then Put the skin line inside the vector scope's skin zone.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-scopes-deep-check">
 <img src="/images/diagrams/en/post-scopes-check-en.svg" width="1280" height="720" alt="Scopes: Black, White, Skin three-step field check diagram">
</figure>

## The finishing answer
<p><strong>Scopes answer three things: dead blacks, clipped whites, and skin line drift.</strong></p>

<p><strong>Waveform for luma, vector for color, parade for separation</strong></p>
<p>Check parade black and white balance, then vector skin line, then waveform highlights; do not conclude from one scope.</p>

## Scope and limits

<p>Scopes are not creative judges. Stylized low contrast, night and backlight can look "wrong"; set intention before reading them.</p>
<ul><li>Do not replace scopes with your eyes; an uncalibrated monitor lies too</li></ul>

## How to do it

<ol><li>Keep black at or above 0 and white at or below 100.</li><li>Put the skin line inside the vector scope's skin zone.</li><li>If it skews red, lower saturation or adjust white balance; do not guess by eye.</li></ol>

## Worked example

<p>Dry-run example for "Scopes: Black, White, Skin" (not a measurement): begin with Keep black at or above 0 and white at or below 100; then Put the skin line inside the vector scope's skin zone; then If it skews red, lower saturation or adjust white balance; do not guess by eye. Verify one pass signal: Black does not go below 0 and white does not exceed 100. For "Scopes: Black, White, Skin", a failed check sends you back to the source step, not to a post-production patch.</p>

## Reusable output

<a href="../../assets/templates/scopes-record.en.md" download>Download the Scopes: Black, White, Skin work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Black does not go below 0 and white does not exceed 100. | Pass / fail, with date |
| Check 2 | The skin line sits in the skin zone without a red or green shift. | Pass / fail, with date |
| Check 3 | Before-and-after scope grabs show a change that maps to a specific parameter. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S24] [No Film School: How to Start a Video Production Company](https://nofilmschool.com/how-start-video-production-company) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Waveform for luma, vector for color, parade for separation" section against ACES color specification, not a grading tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — Accessed 2026-11-26. Used to check terminology and method against BT.709 HD television parameters, not on-set exposure advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve: Official Documentation](https://www.blackmagicdesign.com/products/davinciresolve) — Accessed 2026-11-26. Used to check terminology and method against official Resolve product/documentation entry, not a third-party tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)

<!-- SOURCES_END -->
