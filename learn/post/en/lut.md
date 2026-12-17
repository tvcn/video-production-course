---
id: post.color.lut.en
site: post
type: article
lang: en
route_role: core
translation_key: post.color.lut
translation_status: reviewed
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
diagram_caption: Watch "Balance exposure and white balance before the LUT." and "Check
  whether blacks lifted or highlights picked up"; judge whether removing one shot
  makes the scene faster rather than muddier.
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
---
<!-- DEEP_DIVE_START -->
<p>A LUT is a starting point, not a finish. After applying it, return to primary correction for blacks and highlights.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="lut-core">
  <img src="/images/diagrams/en/lut.svg" alt="Structure diagram for LUT: A Starting Point, Not a Finish.">
  <figcaption>Watch "Balance exposure and white balance before the LUT." and "Check whether blacks lifted or highlights picked up"; judge whether removing one shot makes the scene faster rather than muddier.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-lut-deep-check">
  <img src="/images/diagrams/en/post-lut-check-en.svg" width="1280" height="720" alt="LUT: A Starting Point, Not a Finish three-step field check diagram">
  <figcaption>Compare these three checks before starting: Balance exposure and white balance before the…; Check whether blacks lifted or highlights…. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Separate three kinds: technical LUT (Log→Rec.709, colour-space conversion), creative LUT (a look) and calibration LUT (monitor or printer)

Conclusion:A LUT is a start, not a finish. Return to primary correction and check blacks and highlights.

<p><strong>Kinds of LUT</strong></p>
<p>Separate three kinds: technical LUT (Log→Rec.709, colour-space conversion), creative LUT (a look) and calibration LUT (monitor or printer). A technical LUT belongs at the front of colour management; a creative LUT comes after the primary grade. Do not stack all three in one node.</p><p>Confirm the LUT's input colour space and cube size. Put a Rec.709 LUT on Log footage and black level and highlights will be wrong.</p>

<p><strong>Node order</strong></p>
<ol><li>Convert to the working colour space first; do not apply a creative LUT to camera-native Log.</li><li>Do the primary grade: exposure, white balance and black level. Bring the plate back to neutral.</li><li>Apply the LUT at controlled strength; then fix black level, highlights and skin with curves or wheels.</li><li>Finish with output transform and legalisation; check the waveform and scopes.</li></ol>

<p><strong>LUT misuse</strong></p>
<ol><li>Using a LUT to fix exposure: on a blown plate it only tints the highlight; detail does not return.</li><li>Running the LUT at 100%: blacks lift and skin turns orange. Drop to 50–70% and see if it still works.</li><li>Applying one LUT across lenses without matching: each lens has its own cast. Match first.</li><li>Treating a creative LUT as a technical transform: the colour space is wrong, so everything after is wrong.</li></ol>

<p><strong>Grade log</strong></p>
<p>Log LUT name, input colour space, strength, node position, output transform and viewing standard. Watch the whole timeline in Rec.709 before delivery, not a single frame.</p>

<p><strong>Boundary</strong></p>
<p>This page only covers "LUT: A Starting Point, Not a Finish"; it does not replace Mastering: One File to Rule the Delivery, Mixing: Land the Dialogue Before the Music, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Balance exposure and white balance before the LUT | This page only covers "LUT: A Starting Point, Not a Finish"; it does not replace Mastering: One File to Rule the Delivery, Mixing: Land the Dialogue Before the Music, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here. |
| Field conditions | Field practice: Balance exposure and white balance before the LUT | Do not use a LUT as a repair; it only tints the problem one color |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Do this

<p>Balance exposure and white balance before the LUT. After applying it, check for lifted blacks and stained highlights, then return to primary.</p>

<ol><li>Balance exposure and white balance before the LUT.</li><li>Check whether blacks lifted or highlights picked up a cast.</li><li>Fix in primary and then decide how much LUT strength to keep.</li></ol>

## Worked example

Conditions: A LUT is a start

| Step | Operation | Observable result |
|---|---|---|
| 1 | Balance exposure and white balance before the LUT | Before the LUT: exposure is correct and white balance neutral; black level neither lifts nor crushes on the waveform. |
| 2 | Check whether blacks lifted or highlights picked up a cast | After the LUT: highlights are not visibly tinted and skin has not gone uniformly orange or green |
| 3 | Fix in primary and then decide how much LUT strength to keep | At 50% LUT strength the image still holds; that proves the base grade is right |

Recompute: separate 3 LUT types, lower strength to 50%, and check 2 shots for 10 seconds each so highlights and skin still hold.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| This page only covers "LUT: A Starting Point, Not a Finish" | Balance exposure and white balance before the LUT. | Check whether blacks lifted or highlights picked up a cast. | Before the LUT: exposure is correct and white balance neutral; black level neither lifts nor crushes on the waveform. |
| Do not use a LUT as a repair; it only tints the problem one color | Fix in primary and then decide how much LUT strength to keep | Check 1 is only staged ("The footage is correctly exposed and neutral before the LUT | After the LUT: highlights are not visibly tinted and skin has not gone uniformly orange or green |
| A LUT is a start | Separate three kinds: technical LUT (Log→Rec.709, colour-space conversion), creative LUT (a look) and calibration LUT (monitor or printer) | Do not use a LUT as a repair; it only tints the problem one color | At 50% LUT strength the image still holds; that proves the base grade is right |

## Failure and fix

<p>Do not use a LUT as a repair; it only tints the problem one color.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("The footage is correctly exposed and neutral before the LUT"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("After the LUT, blacks are not lifted and highlights show no obvious cast"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not use a LUT as a repair; it only tints the problem one color.</li></ul>

## Reusable output

<a href="../../assets/templates/lut-record.en.md" download>Download the LUT: A Starting Point, Not a Finish work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "This page only covers "LUT: A Starting Point, Not a Finish"", with "Balance exposure and white balance before the LUT." as the first action and "Before the LUT: exposure is correct and white balance neutral; black level neither lifts nor crushes on the waveform." as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Balance exposure and white balance before the LUT.". If any of the three items does not match, return to step one and write down why.

## Check

<ul><li>Before the LUT: exposure is correct and white balance neutral; black level neither lifts nor crushes on the waveform.</li><li>After the LUT: highlights are not visibly tinted and skin has not gone uniformly orange or green.</li><li>At 50% LUT strength the image still holds; that proves the base grade is right.</li><li>Log LUT name, input colour space, strength and node order; check once in Rec.709 before delivery.</li></ul>

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> The footage is correctly exposed and neutral before the LUT.</li><li><strong>2.</strong> After the LUT, blacks are not lifted and highlights show no obvious cast.</li><li><strong>3.</strong> Lower the LUT strength and the image still returns to a deliverable state.</li></ul>

<ul><li>The footage is correctly exposed and neutral before the LUT.</li><li>After the LUT, blacks are not lifted and highlights show no obvious cast.</li><li>Lower the LUT strength and the image still returns to a deliverable state.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Take 30 seconds of footage and make an A/B, changing only "Balance exposure and white balance before the LUT.". Note one timecode and one difference before keeping it.</p>



<figure class="article-photo" data-media-id="photo-post-indomix-sound-engineer" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-indomix-sound-engineer-400.webp 640w, /assets/media/derived/photo-post-indomix-sound-engineer-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-indomix-sound-engineer-800.webp" alt="Licensed stock context photo related to LUT: A Starting Point, Not a Finish (not a test of this page)" width="1280" height="755" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: LUT: A Starting Point, Not a Finish. <span class="media-credit">Photo: Apia33 · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-editing-sound" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-editing-sound-400.webp 640w, /assets/media/derived/photo-post-editing-sound-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-editing-sound-800.webp" alt="Licensed stock context photo related to LUT: A Starting Point, Not a Finish (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: LUT: A Starting Point, Not a Finish. <span class="media-credit">Photo: Ter-burg · CC BY 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Character Arc: Not Better, Different Choices](https://story.tvcn.org/en/article/character-arc/) upstream, [DaVinci Nodes: Nodes Are Not Filters](https://tools.tvcn.org/en/article/davinci-node/) downstream and [HDR: You Need HDR on Set and in the Room](https://post.tvcn.org/en/article/hdr/) sideways.

## References and further reading

- [S24] [ACESCentral: ACES](https://acescentral.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "On set" section against ACES color specification, not a grading tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210132759/https://acescentral.com/)
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Do this" section against BT.709 HD television parameters, not on-set exposure advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve: Official Documentation](https://www.blackmagicdesign.com/products/davinciresolve) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Node order" section against official Resolve product/documentation entry, not a third-party tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)
<!-- SOURCES_END -->

