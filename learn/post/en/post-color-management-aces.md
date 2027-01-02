---
id: post.article.post-color-management-aces.en
site: post
type: article
lang: en
route_role: core
translation_key: post.article.post-color-management-aces
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "Multicam colour management: bringing three cameras into one timeline"
summary: "Mixing three camera brands starts by interpreting each clip correctly as Log or Rec.709, then mapping all to one output colour space, matching white balance and exposure with a colour chart and trimming skin shot by shot."
slug: post-color-management-aces
aliases: [post-color-management-aces]
canonical_site: post
canonical_path: /en/article/post-color-management-aces/
status: published
difficulty: advanced
stage: post
format: guide
diagram: /images/diagrams/en/cr-post-color-management-aces-en.svg
diagram_alt: "Four-step check diagram for Multicam colour management: bringing three cameras into one timeline"
diagram_caption: 'Multicam colour management: bringing three cameras into one timeline, shown as a working diagram: Identify inputs: log each camera''s colour mode, gamut, gamma and frame rate; after that, Build one timeline: choose a working space such as DaVinci Wide Gamut or ACES, convert all three cameras into it and render one test shot.'
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
content_type: practical-guide
formats: []
stages: []
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<!-- DIAGRAM_START -->

## Diagram

<figure data-media-id="post-color-management-aces-core">
 <img src="/images/diagrams/en/cr-post-color-management-aces-en.svg" width="1280" height="720" alt="Four-step check diagram for Multicam colour management: bringing three cameras into one timeline">
 <figcaption>Multicam colour management: bringing three cameras into one timeline, shown as a working diagram: Identify inputs: log each camera's colour mode, gamut, gamma and frame rate; after that, Build one timeline: choose a working space such as DaVinci Wide Gamut or ACES, convert all three cameras into it and render one test shot.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-color-management-aces-deep-check">
 <img src="/images/diagrams/en/post-post-color-management-aces-check-en.svg" width="1280" height="720" alt="Multicam colour management: bringing three cameras into one three-step field check diagram">
</figure>

## The timeline answer
<p><strong>Four steps unify multicam colour: identify each input colour space, map all into one timeline space, align white balance and exposure with a chart and fine-tune skin clip by clip.</strong></p>

## Scope and limits

<ul><li>Use “Multicam colour management: bringing three cameras into one timeline” with baseline inputs you can retest; legal advice and hardware repair are out of scope here</li></ul>

## How to do it

<ol><li>Identify inputs: log each camera's colour mode, gamut, gamma and frame rate, and interpret clips with the matching input transform instead of assuming Rec.709.</li><li>Build one timeline: choose a working space such as DaVinci Wide Gamut or ACES, convert all three cameras into it and render one test shot.</li><li>Match with a chart: shoot five seconds of a colour chart on each camera, align white balance and saturation on the vectorscope and exposure on the 18% grey patch.</li><li>Trim skin per shot: set the main camera as skin reference, match secondaries with offset or curves and check skin shifts at cut points stay below a visible threshold.</li></ol>

## Worked example

Set-up: three cameras, one colour chart, five seconds per camera. Recalc: 3 x 5 = 15 seconds of chart footage; check skin once per cut, so a 60-second cut with 12 cuts gets 12 checks; white balance is judged by neutral grey sitting at vectorscope centre. Retest: skin hue difference across cut points stays within five degrees.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Identify inputs: log each camera's colour mode, gamut, gamma and frame rate, and interpret clips with the matching input transform instead of assuming Rec.709. | Pass / fail, with date |
| Check 2 | Build one timeline: choose a working space such as DaVinci Wide Gamut or ACES, convert all three cameras into it and render one test shot. | Pass / fail, with date |
| Check 3 | Match with a chart: shoot five seconds of a colour chart on each camera, align white balance and saturation on the vectorscope and exposure on the 18% grey patch. | Pass / fail, with date |
| Check 4 | Trim skin per shot: set the main camera as skin reference, match secondaries with offset or curves and check skin shifts at cut points stay below a visible threshold. | Pass / fail, with date |

## Same-site next reads

<a href="../post-roughcut-notes-batch/">Rough-cut feedback: turning 50 notes into ten decisions</a> · <a href="../post-export-bitrate-ladder/">Export bitrate ladder: keeping three versions of one film sharp</a>

<figure class="article-photo" data-media-id="photo-post-pof-osan-ab-grading-usace-p15141coll5-10495" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-pof-osan-ab-grading-usace-p15141coll5-10495-400.webp 640w, /assets/media/derived/photo-post-pof-osan-ab-grading-usace-p15141coll5-10495-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-pof-osan-ab-grading-usace-p15141coll5-10495-800.webp" alt="Licensed stock context photo related to Multicam colour management: bringing three cameras into one timeline (not a test of this page)" width="1280" height="874" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Multicam colour management: bringing three cameras into one timeline. <span class="media-credit">Photo: Wikimedia Commons contributor · Public Domain · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, editing, grading and sound settings shift with the software version, playback device and monitoring environment, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
