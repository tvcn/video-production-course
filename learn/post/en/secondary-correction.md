---
id: post.color.secondary-correction.en
site: post
type: article
lang: en
route_role: core
translation_key: post.color.secondary-correction
translation_status: ai_edited
title: 'Secondary Correction: Change One Area'
summary: 'Secondary correction changes one area: skin, sky, wardrobe. More areas,
 more fake.'
slug: secondary-correction
aliases:
- secondary-correction
canonical_site: post
canonical_path: /en/article/secondary-correction/
status: published
diagram: /images/diagrams/en/secondary-correction.svg
diagram_alt: 'Structure diagram for Secondary Correction: Change One Area.'
diagram_caption: 'Read this Secondary Correction: Change One Area diagram from start to finish: Choose one region: face or sky; after that, Feather the qualifier 10 to 20 pixels and keep the change under five percent.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.sound.sound, post.editing.sound-bridge, shoot.camera.composition]
source_kind: sourced
sources:
- S24
- S25
- S30
- S24
content_type: practical-guide
---
<p>Use masks, HSL or qualifiers to move one range: sky, skin, clothing or background. Primary first, secondary second; without a primary, secondary locks the cast in.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="secondary-correction-core">
 <img src="/images/diagrams/en/secondary-correction.svg" alt="Structure diagram for Secondary Correction: Change One Area.">
 <figcaption>Read this Secondary Correction: Change One Area diagram from start to finish: Choose one region: face or sky; after that, Feather the qualifier 10 to 20 pixels and keep the change under five percent.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-secondary-correction-deep-check">
 <img src="/images/diagrams/en/post-secondary-correction-check-en.svg" width="1280" height="720" alt="Secondary Correction: Change One Area three-step field check diagram">
</figure>

## Start with the answer

<p><strong>Secondary correction changes one area: skin, sky, wardrobe. More areas, more fake.</strong></p>

## Secondary only changes the selected area

<p>One node, one purpose, named clearly. With too many nodes, disable all and re-enable one by one to find what actually works.</p>

## Scope and limits

<p>Secondary is not a local filter. Feather the edge and track motion; hard edges and drifting masks read as fake immediately.</p>
<ul><li>Do not change five regions at once; every edge leaves a trace</li></ul>

## How to do it

<ol><li>Choose one region: face or sky.</li><li>Feather the qualifier 10 to 20 pixels and keep the change under five percent.</li><li>Toggle the node and check for halo or color patch at the edge.</li></ol>

## Worked example

<p>Illustrative pass for "Secondary Correction: Change One Area": first Choose one region: face or sky; next Feather the qualifier 10 to 20 pixels and keep the change under five percent; finally Toggle the node and check for halo or color patch at the edge. Inspect the output against this pass signal: Only one region moved and neighboring colors are untouched. Fix the source step for "Secondary Correction: Change One Area" if the signal fails.</p>

## Reusable output

<a href="../../assets/templates/secondary-correction-record.en.md" download>Download the Secondary Correction: Change One Area work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Only one region moved and neighboring colors are untouched. | Pass / fail, with date |
| Check 2 | Feathering looks natural with no halo, jagged edge, or patch. | Pass / fail, with date |
| Check 3 | With the node off, the audience cannot tell which area was isolated. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S24] [No Film School: How to Start a Video Production Company](https://nofilmschool.com/how-start-video-production-company) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Secondary only changes the selected area" section against ACES color specification, not a grading tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — Accessed 2026-11-26. Used to check terminology and method against BT.709 HD television parameters, not on-set exposure advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve: Official Documentation](https://www.blackmagicdesign.com/products/davinciresolve) — Accessed 2026-11-26. Used to check terminology and method against official Resolve product/documentation entry, not a third-party tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)

<!-- SOURCES_END -->
