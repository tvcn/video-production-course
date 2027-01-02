---
id: tools.tool.tool-delivery-spec-check.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.tool.tool-delivery-spec-check
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "Platform delivery specs: three common vertical rejection causes and fixes"
summary: "When a vertical upload looks crushed or is rejected, check three things first: resolution not 1,080 by 1,920, bitrate too high triggering recompression and audio not AAC stereo at 48kHz; export to platform spec before uploading."
slug: tool-delivery-spec-check
aliases: [tool-delivery-spec-check]
canonical_site: tools
canonical_path: /en/article/tool-delivery-spec-check/
status: published
difficulty: intermediate
stage: delivery
format: guide
diagram: /images/diagrams/en/cr-tool-delivery-spec-check-en.svg
diagram_alt: "Four-step check diagram for Platform delivery specs: three common vertical rejection causes and fixes"
diagram_caption: 'Follow the arrows for Platform delivery specs: three common vertical rejection causes and fixes: begin with Check resolution: export 1,080 by 1,920 at 9:16 with square pixels, never passing 720 by 1,280 off as 1080p and forcing upscaling; move on to Match bitrate: read the platform''s current recommended upload bitrate and aim near it rather than blindly pushing 50Mbps.'
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [tools.producing.call-sheet, tools.producing.budget-map, tools.camera.camera-choice]
content_type: practical-guide
formats: []
stages: ["generation", "finish"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<!-- DIAGRAM_START -->

## Diagram

<figure data-media-id="tool-delivery-spec-check-core">
 <img src="/images/diagrams/en/cr-tool-delivery-spec-check-en.svg" width="1280" height="720" alt="Four-step check diagram for Platform delivery specs: three common vertical rejection causes and fixes">
 <figcaption>Follow the arrows for Platform delivery specs: three common vertical rejection causes and fixes: begin with Check resolution: export 1,080 by 1,920 at 9:16 with square pixels, never passing 720 by 1,280 off as 1080p and forcing upscaling; move on to Match bitrate: read the platform's current recommended upload bitrate and aim near it rather than blindly pushing 50Mbps.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-delivery-spec-check-deep-check">
 <img src="/images/diagrams/en/tools-tool-delivery-spec-check-check-en.svg" width="1280" height="720" alt="Platform delivery specs: three common vertical rejection cau three-step field check diagram">
</figure>

## The practical answer
<p><strong>Three vertical checks: 1,080 by 1,920 resolution, bitrate near platform recommendation and AAC 48kHz stereo, with 10% top and bottom safe margins for interface overlays.</strong></p>

## Scope and limits

<ul><li>Use “Platform delivery specs: three common vertical rejection causes and fixes” with baseline inputs you can retest; legal advice and hardware repair are out of scope here</li></ul>

## How to do it

<ol><li>Check resolution: export 1,080 by 1,920 at 9:16 with square pixels, never passing 720 by 1,280 off as 1080p and forcing upscaling.</li><li>Match bitrate: read the platform's current recommended upload bitrate and aim near it rather than blindly pushing 50Mbps, which still gets recompressed.</li><li>Check audio: confirm AAC, 48kHz and two channels with peaks under -3dBTP so one ear is not silent.</li><li>Check safe areas: keep titles and captions in the middle area with 10% top and bottom margins, export one preview and confirm overlays do not cover text.</li></ol>

## Worked example

Set-up: 1,080 by 1,920, recommended 10Mbps, 10% top and bottom margins. Recalc: 10% of 1,920 is 192 pixels each, leaving 1,920 - 384 = 1,536 pixels or 80%; near 10Mbps a 60-second file is about 10 x 60 / 8 = 75MB. Retest: in the upload preview no platform button covers title or captions.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Check resolution: export 1,080 by 1,920 at 9:16 with square pixels, never passing 720 by 1,280 off as 1080p and forcing upscaling. | Pass / fail, with date |
| Check 2 | Match bitrate: read the platform's current recommended upload bitrate and aim near it rather than blindly pushing 50Mbps, which still gets recompressed. | Pass / fail, with date |
| Check 3 | Check audio: confirm AAC, 48kHz and two channels with peaks under -3dBTP so one ear is not silent. | Pass / fail, with date |
| Check 4 | Check safe areas: keep titles and captions in the middle area with 10% top and bottom margins, export one preview and confirm overlays do not cover text. | Pass / fail, with date |

## Same-site next reads

<a href="../tool-aspect-pixel-calc/">Aspect pixel math: how many pixels remain cropping 1920x1080 to 9:16</a> · <a href="../tool-battery-runtime-calc/">Battery runtime math: how many hours four 50Wh packs really power</a>

<figure class="article-photo" data-media-id="photo-tools-microphone-poised-above-drums-in-a-cozy-studio-s" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-microphone-poised-above-drums-in-a-cozy-studio-s-400.webp 640w, /assets/media/derived/photo-tools-microphone-poised-above-drums-in-a-cozy-studio-s-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-microphone-poised-above-drums-in-a-cozy-studio-s-800.webp" alt="Licensed stock context photo related to Platform delivery specs: three common vertical rejection causes and fixes (not a test of this page)" width="1280" height="851" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Platform delivery specs: three common vertical rejection causes and fixes. <span class="media-credit">Photo: Shixart1985 · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, tool specs, prices, regional availability and software versions change over time, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
