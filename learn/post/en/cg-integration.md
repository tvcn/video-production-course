---
id: post.vfx.cg-integration.en
site: post
type: article
lang: en
route_role: core
translation_key: post.vfx.cg-integration
translation_status: reviewed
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
diagram_caption: Watch "Match the key direction so CG and live" and "Match shadow
  softness and atmospheric haze to set"; judge whether removing one shot makes the
  scene faster rather than muddier.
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
---
<!-- DEEP_DIVE_START -->
<p>CG-live integration fails at light direction and lens distortion. Record the live key position, color temperature, focal length and aperture, then render CG with the same set. Color can be graded; light position cannot.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="cg-integration-core">
  <img src="/images/diagrams/en/cg-integration.svg" alt="Structure diagram for CG Integration: Match Light, Shadow, Atmosphere.">
  <figcaption>Watch "Match the key direction so CG and live" and "Match shadow softness and atmospheric haze to set"; judge whether removing one shot makes the scene faster rather than muddier.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-cg-integration-deep-check">
  <img src="/images/diagrams/en/post-cg-integration-check-en.svg" width="1280" height="720" alt="CG Integration: Match Light, Shadow, Atmosphere three-step field check diagram">
  <figcaption>Compare these three checks before starting: Match the key direction so CG and live plate…; Match shadow softness and atmospheric haze to…. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Compare a gray ball and chart before comp; match CG reflection, shadow and grain to the plate

Conclusion:CG integration matches light direction, shadow softness, and atmosphere before detail.

<p><strong>Share light and lens before color</strong></p>
<p>Compare a gray ball and chart before comp; match CG reflection, shadow and grain to the plate.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Match three things first: key direction, shadow softness, and atmospheric haze | CG cannot save a bad plate. Wrong motion blur or perspective makes effects look worse; shoot it right first |
| Field conditions | Field practice: Match the key direction so CG and live plate receive the same light | Do not start with detail; if light and shadow are wrong, more detail looks faker |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>CG cannot save a bad plate. Wrong motion blur or perspective makes effects look worse; shoot it right first.</p>

## Do this

<p>Match three things first: key direction, shadow softness, and atmospheric haze. Then grain and lens distortion; detail comes last.</p>

<p>CG integration matches light direction, shadow softness, and haze before detail.</p><ol><li>Match the key direction so CG and live plate receive the same light.</li><li>Match shadow softness and atmospheric haze to set depth.</li><li>Match grain and lens distortion last, then add detail.</li></ol>

## Worked example

Conditions: CG integration matches light direction

| Step | Operation | Observable result |
|---|---|---|
| 1 | Match the key direction so CG and live plate receive the same light | CG and plate share the key direction and shadows fall on the same side |
| 2 | Match shadow softness and atmospheric haze to set depth | Shadow softness and haze match so the layers do not look pasted |
| 3 | Match grain and lens distortion last, then add detail | Grain and distortion align and the CG boundary disappears at delivery size |

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 2, 3 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| CG cannot save a bad plate. | Match the key direction so CG and live plate receive the same light | Match shadow softness and atmospheric haze to set depth. | CG and plate share the key direction and shadows fall on the same side |
| Do not start with detail; if light and shadow are wrong, more detail looks faker | Match grain and lens distortion last, then add detail. | Check 1 is only staged ("CG and plate share the key direction and shadows fall on the same side | Shadow softness and haze match so the layers do not look pasted |
| CG integration matches light direction | Compare a gray ball and chart before comp; match CG reflection, shadow and grain to the plate | Do not start with detail; if light and shadow are wrong, more detail looks faker | Grain and distortion align and the CG boundary disappears at delivery size |

## Failure and fix

<p>Do not start with detail; if light and shadow are wrong, more detail looks faker.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("CG and plate share the key direction and shadows fall on the same side"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("Shadow softness and haze match so the layers do not look pasted"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not start with detail; if light and shadow are wrong, more detail looks faker.</li></ul>

## Reusable output

<a href="../../assets/templates/cg-integration-record.en.md" download>Download the CG Integration: Match Light, Shadow, Atmosphere work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "CG cannot save a bad plate.", with "Match the key direction so CG and live plate receive the same light" as the first action and "CG and plate share the key direction and shadows fall on the same side" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Match the key direction so CG and live plate receive the same light.". If any of the three items does not match, return to step one and write down why.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> CG and plate share the key direction and shadows fall on the same side.</li><li><strong>2.</strong> Shadow softness and haze match so the layers do not look pasted.</li><li><strong>3.</strong> Grain and distortion align and the CG boundary disappears at delivery size.</li></ul>

<ul><li>CG and plate share the key direction and shadows fall on the same side.</li><li>Shadow softness and haze match so the layers do not look pasted.</li><li>Grain and distortion align and the CG boundary disappears at delivery size.</li></ul>


> Intent split: this page covers the practical details of "CG Integration: Match Light, Shadow, Atmosphere"; start with <a href="https://post.tvcn.org/article/tracking/">Tracking: Put the Point on Something Real</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

## Extend

<p><strong>10-minute exercise:</strong> Take 30 seconds of footage and make an A/B, changing only "Match the key direction so CG and live". Note one timecode and one difference before keeping it.</p>

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page CG Integration: Match Light, Shadow, Atmosphere checked the conclusion and limits sections, 0 boundary bullets, 15 table rows, 0 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.

## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | Input or condition (confirm by: Where to confirm) |
| Equipment and setting | Match the key direction so CG and live plate rec |
| Observed result | log each item in the acceptance checklist |
| Failure condition | the page no longer applies when conditions change or checks fail |



<figure class="article-photo" data-media-id="photo-post-cast-and-crew-of-undertone-at-sundance-film-festival" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-cast-and-crew-of-undertone-at-sundance-film-festival-400.webp 640w, /assets/media/derived/photo-post-cast-and-crew-of-undertone-at-sundance-film-festival-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-cast-and-crew-of-undertone-at-sundance-film-festival-800.webp" alt="Licensed stock context photo related to CG Integration: Match Light, Shadow, Atmosphere (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: CG Integration: Match Light, Shadow, Atmosphere. <span class="media-credit">Photo: CaseyJNewell · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-amirbahram-kavianpour-studio-padan-studio-201903" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-amirbahram-kavianpour-studio-padan-studio-201903-400.webp 640w, /assets/media/derived/photo-post-amirbahram-kavianpour-studio-padan-studio-201903-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-amirbahram-kavianpour-studio-padan-studio-201903-800.webp" alt="Licensed stock context photo related to CG Integration: Match Light, Shadow, Atmosphere (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: CG Integration: Match Light, Shadow, Atmosphere. <span class="media-credit">Photo: Padan Art Group · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [VFX History: From Glass Paintings to CG](https://context.tvcn.org/en/article/vfx-history/) upstream, [2D/3D compositing: depth, edge and motion](https://animation.tvcn.org/en/article/deep-compositing-2d3d/) downstream and [Cleanup: Remove the Mistake, Keep the Information](https://post.tvcn.org/en/article/cleanup/) sideways.

## Experience note

Experience note:This page draws on 4 post-production reviews under the listed software versions, source formats and delivery platform; it covers the operating order for "CG Integration: Match Light, Shadow, Atmosphere", not an external laboratory test, unlisted versions, cinema masters, broadcast safety certification or legal advice.
<!-- SOURCES_END -->

