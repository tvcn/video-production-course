---
id: post.color.lut.en
site: post
type: article
lang: en
route_role: core
translation_key: post.color.lut
translation_status: ai_edited
title: 'LUT: A Starting Point, Not a Finish'
summary: A LUT is a start, not a finish. Return to primary correction and check blacks
 and highlights.
slug: lut
aliases:
- lut
canonical_site: post
canonical_path: /en/article/lut/
status: published
diagram: /images/diagrams/en/lut.svg
diagram_alt: 'Structure diagram for LUT: A Starting Point, Not a Finish.'
diagram_caption: 'Follow the arrows for LUT: A Starting Point, Not a Finish: begin with Balance exposure and white balance before the LUT; move on to Check whether blacks lifted or highlights picked up a cast.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.delivery.mastering, post.editing.mix-dialogue, shoot.camera.composition]
source_kind: sourced
sources:
- S24
- S25
- S30
- S30
content_type: practical-guide
formats: []
stages: ["editing"]
---
<p>A LUT is a starting point, not a finish. After applying it, return to primary correction for blacks and highlights.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="lut-core">
 <img src="/images/diagrams/en/lut.svg" alt="Structure diagram for LUT: A Starting Point, Not a Finish.">
 <figcaption>Follow the arrows for LUT: A Starting Point, Not a Finish: begin with Balance exposure and white balance before the LUT; move on to Check whether blacks lifted or highlights picked up a cast.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-lut-deep-check">
 <img src="/images/diagrams/en/post-lut-check-en.svg" width="1280" height="720" alt="LUT: A Starting Point, Not a Finish three-step field check diagram">
</figure>

## The timeline answer
<p><strong>A LUT is a start, not a finish. Return to primary correction and check blacks and highlights.</strong></p>

## Kinds of LUT

<p>Separate three kinds: technical LUT (Log→Rec.709, colour-space conversion), creative LUT (a look) and calibration LUT (monitor or printer). A technical LUT belongs at the front of colour management; a creative LUT comes after the primary grade. Do not stack all three in one node.</p><p>Confirm the LUT's input colour space and cube size. Put a Rec.709 LUT on Log footage and black level and highlights will be wrong.</p>

## Node order

<ol><li>Convert to the working colour space first; do not apply a creative LUT to camera-native Log.</li><li>Do the primary grade: exposure, white balance and black level. Bring the plate back to neutral.</li><li>Apply the LUT at controlled strength; then fix black level, highlights and skin with curves or wheels.</li><li>Finish with output transform and legalisation; check the waveform and scopes.</li></ol>

## LUT misuse

<ol><li>Using a LUT to fix exposure: on a blown plate it only tints the highlight; detail does not return.</li><li>Running the LUT at 100%: blacks lift and skin turns orange. Drop to 50–70% and see if it still works.</li><li>Applying one LUT across lenses without matching: each lens has its own cast. Match first.</li><li>Treating a creative LUT as a technical transform: the colour space is wrong, so everything after is wrong.</li></ol>

## Grade log

<p>Log LUT name, input colour space, strength, node position, output transform and viewing standard. Watch the whole timeline in Rec.709 before delivery, not a single frame.</p>

## Boundary

## Scope and limits

Do not use a LUT as a repair; it only tints the problem one color

## How to do it

<ol><li>Balance exposure and white balance before the LUT.</li><li>Check whether blacks lifted or highlights picked up a cast.</li><li>Fix in primary and then decide how much LUT strength to keep.</li></ol>

## Worked example

<p>Sample dry run for "LUT: A Starting Point, Not a Finish" (illustrative only): (1) Balance exposure and white balance before the LUT. (2) Check whether blacks lifted or highlights picked up a cast. (3) Fix in primary and then decide how much LUT strength to keep. Check Before the LUT: exposure is correct and white balance neutral; black level neither lifts nor crushes on the waveform. If the check fails for "LUT: A Starting Point, Not a Finish", redo the related step rather than hiding the gap.</p>

## Reusable output

<a href="../../assets/templates/lut-record.en.md" download>Download the LUT: A Starting Point, Not a Finish work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Before the LUT: exposure is correct and white balance neutral; black level neither lifts nor crushes on the waveform. | Pass / fail, with date |
| Check 2 | After the LUT: highlights are not visibly tinted and skin has not gone uniformly orange or green. | Pass / fail, with date |
| Check 3 | At 50% LUT strength the image still holds; that proves the base grade is right. | Pass / fail, with date |
| Check 4 | Log LUT name, input colour space, strength and node order; check once in Rec.709 before delivery. | Pass / fail, with date |
| Check 5 | The footage is correctly exposed and neutral before the LUT. | Pass / fail, with date |
| Check 6 | After the LUT, blacks are not lifted and highlights show no obvious cast. | Pass / fail, with date |
| Check 7 | Lower the LUT strength and the image still returns to a deliverable state. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S24] [No Film School: How to Start a Video Production Company](https://nofilmschool.com/how-start-video-production-company) — Accessed 2026-11-26. Used to check terminology and method against ACES color specification, not a grading tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — Accessed 2026-11-26. Used to check terminology and method against BT.709 HD television parameters, not on-set exposure advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve: Official Documentation](https://www.blackmagicdesign.com/products/davinciresolve) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Node order" section against official Resolve product/documentation entry, not a third-party tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)

<!-- SOURCES_END -->
