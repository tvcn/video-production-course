---
id: post.article.post-audio-repair-denoise.en
site: post
type: article
lang: en
route_role: core
translation_key: post.article.post-audio-repair-denoise
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "Do not over-denoise: three parameter ceilings that protect the voice"
summary: "Most ruined dialogue comes from pushing noise tools too far: keep reduction under 6dB, high-frequency repair under 3dB and gate threshold above -45dB, preferring a little room noise to underwater artefacts."
slug: post-audio-repair-denoise
aliases: [post-audio-repair-denoise]
canonical_site: post
canonical_path: /en/article/post-audio-repair-denoise/
status: published
difficulty: intermediate
stage: post
format: guide
diagram: /images/diagrams/en/cr-post-audio-repair-denoise-en.svg
diagram_alt: "Four-step check diagram for Do not over-denoise: three parameter ceilings that protect the voice"
diagram_caption: 'Follow the arrows for Do not over-denoise: three parameter ceilings that protect the voice: begin with Listen first: identify whether noise is air-conditioning low end, electrical hiss or room reverb; each needs a different tool, not one magic plug-in; move on to Separate low end and hiss: high-pass below 80Hz for air conditioning, then broadband reduction of at most 6dB and repair at most 3dB of high end.'
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
content_type: practical-guide
formats: []
stages: ["sound"]
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<!-- DIAGRAM_START -->

## Diagram

<figure data-media-id="post-audio-repair-denoise-core">
 <img src="/images/diagrams/en/cr-post-audio-repair-denoise-en.svg" width="1280" height="720" alt="Four-step check diagram for Do not over-denoise: three parameter ceilings that protect the voice">
 <figcaption>Follow the arrows for Do not over-denoise: three parameter ceilings that protect the voice: begin with Listen first: identify whether noise is air-conditioning low end, electrical hiss or room reverb; each needs a different tool, not one magic plug-in; move on to Separate low end and hiss: high-pass below 80Hz for air conditioning, then broadband reduction of at most 6dB and repair at most 3dB of high end.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-audio-repair-denoise-deep-check">
 <img src="/images/diagrams/en/post-post-audio-repair-denoise-check-en.svg" width="1280" height="720" alt="Do not over-denoise: three parameter ceilings that protect t three-step field check diagram">
</figure>

## The edit-room answer
<p><strong>Three repair ceilings: reduction at or under 6dB, high-frequency repair at or under 3dB and gate no higher than -45dB, applied in two gentle passes with A/B against the original.</strong></p>

## Scope and limits

<ul><li>Outside “Do not over-denoise: three parameter ceilings that protect the voice”: legal advice, hardware repair, or any decision made without a baseline input and a way to retest it</li></ul>

## How to do it

<ol><li>Listen first: identify whether noise is air-conditioning low end, electrical hiss or room reverb; each needs a different tool, not one magic plug-in.</li><li>Separate low end and hiss: high-pass below 80Hz for air conditioning, then broadband reduction of at most 6dB and repair at most 3dB of high end.</li><li>Gate last: set the noise gate threshold no higher than -45dB and close only in pauses so line tails are not cut.</li><li>A/B each move: toggle between processed and original for ten seconds after every change and step back if the voice sounds dull or watery.</li></ol>

## Worked example

Set-up: target reduction 6dB, high-end repair 3dB, gate -45dB. Recalc: noise floor -50dB drops to about -56dB; speech peak -12dBFS gives signal-to-noise rising from 38dB to 44dB, a 6dB gain without crossing the 10dB ceiling. Retest: during a ten-second A/B switch, the voice stays open, no metallic water sound appears and noise audibly drops.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Listen first: identify whether noise is air-conditioning low end, electrical hiss or room reverb; each needs a different tool, not one magic plug-in. | Pass / fail, with date |
| Check 2 | Separate low end and hiss: high-pass below 80Hz for air conditioning, then broadband reduction of at most 6dB and repair at most 3dB of high end. | Pass / fail, with date |
| Check 3 | Gate last: set the noise gate threshold no higher than -45dB and close only in pauses so line tails are not cut. | Pass / fail, with date |
| Check 4 | A/B each move: toggle between processed and original for ten seconds after every change and step back if the voice sounds dull or watery. | Pass / fail, with date |

## Same-site next reads

<a href="../post-deliver-ffmpeg-check/">Technical delivery check: four parameters that catch a broken master</a> · <a href="../post-titlesafe-thumbnail/">Short-video covers: title safe areas across three crops</a>

<figure class="article-photo" data-media-id="photo-post-commodore-64-at-video-game-museum-in-berlin-4594" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-commodore-64-at-video-game-museum-in-berlin-4594-400.webp 640w, /assets/media/derived/photo-post-commodore-64-at-video-game-museum-in-berlin-4594-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-commodore-64-at-video-game-museum-in-berlin-4594-800.webp" alt="Licensed stock context photo related to Do not over-denoise: three parameter ceilings that protect the voice (not a test of this page)" width="1280" height="914" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Do not over-denoise: three parameter ceilings that protect the voice. <span class="media-credit">Photo: Marcin Wichary from San Francisco, Calif. · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, editing, grading and sound settings shift with the software version, playback device and monitoring environment, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
