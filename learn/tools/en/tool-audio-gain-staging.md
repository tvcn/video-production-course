---
id: tools.tool.tool-audio-gain-staging.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.tool.tool-audio-gain-staging
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "Gain staging for location sound: three steps to land peaks at -12dBFS"
summary: "Set location gain in three steps: engage pad if needed, place normal speech peaks at -12dBFS and room tone between -50 and -40dBFS, then verify on headphones without distortion."
slug: tool-audio-gain-staging
aliases: [tool-audio-gain-staging]
canonical_site: tools
canonical_path: /en/article/tool-audio-gain-staging/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/en/cr-tool-audio-gain-staging-en.svg
diagram_alt: "Four-step check diagram for Gain staging for location sound: three steps to land peaks at -12dBFS"
diagram_caption: 'Follow the arrows for Gain staging for location sound: three steps to land peaks at -12dBFS: begin with Set pad and power: match the mic sensitivity with a -10dB pad or low gain setting, and confirm 48V phantom or wireless receiver output matches; move on to Normal speech: ask the subject to speak 10 seconds at normal volume and turn input gain until peaks sit near -12dBFS, below the yellow zone.'
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [tools.producing.call-sheet, tools.producing.budget-map, tools.camera.camera-choice]
content_type: practical-guide
formats: []
stages: ["sound", "generation"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<!-- DIAGRAM_START -->

## Diagram

<figure data-media-id="tool-audio-gain-staging-core">
 <img src="/images/diagrams/en/cr-tool-audio-gain-staging-en.svg" width="1280" height="720" alt="Four-step check diagram for Gain staging for location sound: three steps to land peaks at -12dBFS">
 <figcaption>Follow the arrows for Gain staging for location sound: three steps to land peaks at -12dBFS: begin with Set pad and power: match the mic sensitivity with a -10dB pad or low gain setting, and confirm 48V phantom or wireless receiver output matches; move on to Normal speech: ask the subject to speak 10 seconds at normal volume and turn input gain until peaks sit near -12dBFS, below the yellow zone.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-audio-gain-staging-deep-check">
 <img src="/images/diagrams/en/tools-tool-audio-gain-staging-check-en.svg" width="1280" height="720" alt="Gain staging for location sound: three steps to land peaks a three-step field check diagram">
</figure>

## The working answer
<p><strong>Set mic pad and input gain so speech peaks reach -12dBFS and noise floor stays below -60dBFS, then lock gain so levels do not ride with the speaker.</strong></p>

## Scope and limits

<ul><li>Not covered by “Gain staging for location sound: three steps to land peaks at -12dBFS”: legal advice, hardware repair, and projects that lack baseline inputs or a way to retest the result</li></ul>

## How to do it

<ol><li>Set pad and power: match the mic sensitivity with a -10dB pad or low gain setting, and confirm 48V phantom or wireless receiver output matches.</li><li>Normal speech: ask the subject to speak 10 seconds at normal volume and turn input gain until peaks sit near -12dBFS, below the yellow zone.</li><li>Check noise and headroom: listen to 10 quiet seconds with noise below -60dBFS and keep the loudest laugh under -6dBFS to avoid clipping.</li><li>Lock gain and replay: switch off auto level, record 30 seconds, monitor on headphones for sibilance and plosives, and log the knob position.</li></ol>

## Worked example

Set-up: target speech peak -12dBFS, noise floor cap -60dBFS, max peak -6dBFS. Recalc: headroom from speech to loudest laugh is -6 minus -12 = 6dB; dynamic range from noise to speech is -12 minus -60 = 48dB; every 6 dB of input gain doubles level, so set pad before turning the knob. Retest: replay 30 seconds and confirm peaks within 3dB of -12dBFS with no red clipping.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Set pad and power: match the mic sensitivity with a -10dB pad or low gain setting, and confirm 48V phantom or wireless receiver output matches. | Pass / fail, with date |
| Check 2 | Normal speech: ask the subject to speak 10 seconds at normal volume and turn input gain until peaks sit near -12dBFS, below the yellow zone. | Pass / fail, with date |
| Check 3 | Check noise and headroom: listen to 10 quiet seconds with noise below -60dBFS and keep the loudest laugh under -6dBFS to avoid clipping. | Pass / fail, with date |
| Check 4 | Lock gain and replay: switch off auto level, record 30 seconds, monitor on headphones for sibilance and plosives, and log the knob position. | Pass / fail, with date |

## Same-site next reads

<a href="../tool-tripod-load-calc/">Tripod load and wind: whether a 10kg head safely carries a 6kg camera</a> · <a href="../tool-lav-visibility-check/">Lav mic concealment: three collar types and the rub test</a>

<figure class="article-photo" data-media-id="photo-tools-wooden-camera-zip-box-pro" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-wooden-camera-zip-box-pro-400.webp 640w, /assets/media/derived/photo-tools-wooden-camera-zip-box-pro-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-wooden-camera-zip-box-pro-800.webp" alt="Licensed stock context photo related to Gain staging for location sound: three steps to land peaks at -12dBFS (not a test of this page)" width="1280" height="927" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Gain staging for location sound: three steps to land peaks at -12dBFS. <span class="media-credit">Photo: MariahMartinez1 · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, tool specs, prices, regional availability and software versions change over time, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
