---
id: tools.tool.tool-sync-drift-calc.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.tool.tool-sync-drift-calc
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "Sync drift math: how many frames 24fps and 23.976fps drift apart"
summary: "Dual-system audio can drift even with matching sample rates: interpreting 24fps footage at 23.976 shifts one frame per 1,000, about 0.6 seconds over ten minutes, so set one frame rate before editing."
slug: tool-sync-drift-calc
aliases: [tool-sync-drift-calc]
canonical_site: tools
canonical_path: /en/article/tool-sync-drift-calc/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/en/cr-tool-sync-drift-calc-en.svg
diagram_alt: "Four-step check diagram for Sync drift math: how many frames 24fps and 23.976fps drift apart"
diagram_caption: 'This figure maps Sync drift math: how many frames 24fps and 23.976fps drift apart in order — Check project frame rate: confirm the sequence frame rate matches the camera; never mix 24 and 23.976 in one sequence; then Compute expected drift: duration in seconds x frame rate x 0.001 gives drifted frames; ten minutes at 24fps is 600 x 24 x 0.001 = 14.4 frames.'
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [tools.producing.call-sheet, tools.producing.budget-map, tools.camera.camera-choice]
content_type: practical-guide
formats: []
stages: ["generation"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<!-- DIAGRAM_START -->

## Diagram

<figure data-media-id="tool-sync-drift-calc-core">
 <img src="/images/diagrams/en/cr-tool-sync-drift-calc-en.svg" width="1280" height="720" alt="Four-step check diagram for Sync drift math: how many frames 24fps and 23.976fps drift apart">
 <figcaption>This figure maps Sync drift math: how many frames 24fps and 23.976fps drift apart in order — Check project frame rate: confirm the sequence frame rate matches the camera; never mix 24 and 23.976 in one sequence; then Compute expected drift: duration in seconds x frame rate x 0.001 gives drifted frames; ten minutes at 24fps is 600 x 24 x 0.001 = 14.4 frames.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-sync-drift-calc-deep-check">
 <img src="/images/diagrams/en/tools-tool-sync-drift-calc-check-en.svg" width="1280" height="720" alt="Sync drift math: how many frames 24fps and 23.976fps drift a three-step field check diagram">
</figure>

## What to check first
<p><strong>The 24 versus 23.976 frame-rate gap is 0.1%, one frame per 1,000; ten minutes at 24fps is 14,400 frames, drifting about 14.4 frames or 0.6 seconds.</strong></p>

## Scope and limits

<ul><li>Legal advice, hardware repair and baseline-free choices sit outside “Sync drift math: how many frames 24fps and 23.976fps drift apart”; bring inputs you can retest</li></ul>

## How to do it

<ol><li>Check project frame rate: confirm the sequence frame rate matches the camera; never mix 24 and 23.976 in one sequence.</li><li>Compute expected drift: duration in seconds x frame rate x 0.001 gives drifted frames; ten minutes at 24fps is 600 x 24 x 0.001 = 14.4 frames.</li><li>Clap-check head and tail: clap once at the start and again near nine minutes, then compare waveform or lip sync against the predicted drift.</li><li>Correct or relink: if drift exceeds one and a half frames, reinterpret footage at the correct frame rate or regenerate matching proxies and relink.</li></ol>

## Worked example

Set-up: 24fps camera footage in a 23.976 sequence for ten minutes. Recalc: 600 x 24 = 14,400 frames; rate gap 24 - 23.976 = 0.024fps, times 600 = 14.4 frames; 14.4 / 24 = 0.6 seconds. Retest: the nine-minute clap should sit about 14 frames off the start, and after correction both claps stay within one frame.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Check project frame rate: confirm the sequence frame rate matches the camera; never mix 24 and 23.976 in one sequence. | Pass / fail, with date |
| Check 2 | Compute expected drift: duration in seconds x frame rate x 0.001 gives drifted frames; ten minutes at 24fps is 600 x 24 x 0.001 = 14.4 frames. | Pass / fail, with date |
| Check 3 | Clap-check head and tail: clap once at the start and again near nine minutes, then compare waveform or lip sync against the predicted drift. | Pass / fail, with date |
| Check 4 | Correct or relink: if drift exceeds one and a half frames, reinterpret footage at the correct frame rate or regenerate matching proxies and relink. | Pass / fail, with date |

## Same-site next reads

<a href="../tool-monitor-brightness-calc/">Monitor brightness: choosing 1,000 or 2,000 nits from ambient light</a> · <a href="../tool-crew-rate-calc/">Small-crew quoting: pricing three people for two shoot days without losing money</a>

<figure class="article-photo" data-media-id="photo-tools-sennheiser-evolution-wireless-handheld-microphon" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-sennheiser-evolution-wireless-handheld-microphon-400.webp 640w, /assets/media/derived/photo-tools-sennheiser-evolution-wireless-handheld-microphon-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-sennheiser-evolution-wireless-handheld-microphon-800.webp" alt="Licensed stock context photo related to Sync drift math: how many frames 24fps and 23.976fps drift apart (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Sync drift math: how many frames 24fps and 23.976fps drift apart. <span class="media-credit">Photo: A S M Jobaer · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, tool specs, prices, regional availability and software versions change over time, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
