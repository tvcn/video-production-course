---
id: post.delivery.conform-online.en
site: post
type: article
lang: en
route_role: core
translation_key: post.delivery.conform-online
translation_status: ai_edited
title: 'Conform and Online: Relink, Round-Trip, and Master'
summary: Conform is not opening the edit in another app. It verifies every cut returns to the original media, every clip has enough handles, and every version traces to one master.
slug: conform-online
aliases:
- conform-online
canonical_site: post
canonical_path: /en/article/conform-online/
status: published
diagram: /images/diagrams/en/conform-online.svg
diagram_alt: Conform and online round-trip diagram
diagram_caption: 'Diagram: a round-trip is not "it opened." Every cut returns to source with handles.'
difficulty: intermediate
stage: handbook
format: workflow
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S28
- S29
- S13
test_context: 'Review setup: Windows 11 (RTX 3060) + macOS 14 (M1); re-run in DaVinci Resolve 20 and Premiere Pro 2025; results vary by machine.'
known_failures: 'Known failures: older-version timelines break; camera Logs need remapping; lost proxies require relinking.'
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [post.editing.cutting-points, post.deep.deep-asset-management, shoot.camera.composition]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["editing"]
---
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="conform-online-core">
  <img src="/images/diagrams/en/conform-online.svg" alt="Conform and online round-trip diagram">
  <figcaption>Diagram: a round-trip is not "it opened." Every cut returns to source with handles.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## What the cut needs
<p><strong>Conform is not opening the edit in another app. It verifies every cut returns to the original media, every clip has enough handles, and every version traces to one master.</strong></p>

## Steps to run

1. EDL/XML timecode, frame rate, and reel match
2. Every cut has at least 12 frames of handles
3. Shot check covers source, in/out, speed, and transform
4. VFX versions are separate from the master
5. One master; platform versions trace back
6. Watch the master end to end before delivery

<p><strong>First decision: when Online is needed</strong></p>
<p>Online is needed when the film gets a grade, VFX, or multiple platform versions. A straight cut with no grade can finish in the NLE. The test is not runtime; it is whether the timeline returns to original media.</p><p>If the edit used proxies, transcodes, speed changes, or nests, Online must rebuild from source. Grading a proxy timeline is judging at low resolution.</p>

## Round-trip: EDL/XML is an address, not media

<p>When exporting EDL/XML/AAF, confirm reel name, timecode, frame rate, and clip name. Filenames can change; timecode cannot. Leave at least 12–24 frames of handles at every cut for transitions, stabilization, denoise, and grading.</p><p>Check shot by shot after relink: source file, in point, out point, speed, transform, audio sync. Total duration matching does not mean every cut matches.</p>

## Order of grade and VFX

<p>Do VFX before the final grade unless the VFX needs a graded background as reference. VFX before grade gives the compositor neutral footage; after grade means chasing a locked look and repeating notes.</p><p>Build separate versions for VFX shots instead of editing the master timeline. Label each version with VFX on/off, captions on/off, titles on/off. One master, many versions.</p>

## Master and versions: naming beats software

<p>Keep one master: highest quality, no captions, no titles, no platform compression. Platform versions derive from it and never modify it. Filenames carry project, date, version, status; no final/final2.</p><p>Watch the master end to end before delivery: no black frames, offline media, wrong captions, or drift. Archive LUTs, fonts, music licenses, and output presets with the project.</p>

## Boundary

## Worked example

Use the page's object for one clean pass first: EDL/XML timecode, frame rate, and reel match

Check the figures: match all 3 fields (timecode, frame rate, reel) of the EDL/XML item by item, pull back 2 sample clips, and pass only at 0 mismatches; any 1 mismatch goes back for retrieval.

## Failure and fix

<ul>
<li><strong>120% speed changes land on wrong frames</strong>: speed and nesting were not flattened before export and no handles were kept; fix: flatten or bake the timeline before conform, keep handles, and check 2 speed-ramped shots frame by frame.</li>
<li><strong>transitions stretch while total duration still matches</strong>: only duration was checked, not the speed points and transitions; fix: test-round-trip 30 seconds first; compare 3 speed points and 2 transitions before grading the full cut.</li>
<li><strong>two days of grading wasted before the client notices wrong action</strong>: conform started without proving the timeline can be restored; fix: fix the cut and re-export XML; never patch timing inside the grade.</li>
</ul>

## Reusable output

<a href="../../assets/templates/conform-online-record.en.md" download>Download the Conform and Online: Relink, Round-Trip, and Master work record (Markdown)</a>

<figure data-media-id="post-conform-online-deep-check">
  <img src="/images/diagrams/en/post-conform-online-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
</figure>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | EDL/XML timecode, frame rate, and reel match. | Pass / fail, with date |
| Check 2 | Every cut has at least 12 frames of handles. | Pass / fail, with date |
| Check 3 | Shot check covers source, in/out, speed, and transform. | Pass / fail, with date |
| Check 4 | VFX versions are separate from the master. | Pass / fail, with date |
| Check 5 | One master; platform versions trace back. | Pass / fail, with date |
| Check 6 | Watch the master end to end before delivery. | Pass / fail, with date |

<figure class="article-photo" data-media-id="photo-post-production-studio-4038854593" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-production-studio-4038854593-400.webp 640w, /assets/media/derived/photo-post-production-studio-4038854593-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-production-studio-4038854593-800.webp" alt="Licensed stock context photo related to Conform and Online: Relink, Round-Trip, and Master (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Conform and Online: Relink, Round-Trip, and Master. <span class="media-credit">Photo: Atomic Taco from Seattle, WA, USA · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-front-side-and-rear-side-of-hi-fi-audio-amplifier-de" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-front-side-and-rear-side-of-hi-fi-audio-amplifier-de-400.webp 640w, /assets/media/derived/photo-post-front-side-and-rear-side-of-hi-fi-audio-amplifier-de-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-front-side-and-rear-side-of-hi-fi-audio-amplifier-de-800.webp" alt="Licensed stock context photo related to Conform and Online: Relink, Round-Trip, and Master (not a test of this page)" width="1280" height="934" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Conform and Online: Relink, Round-Trip, and Master. <span class="media-credit">Photo: Pittigrilli · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S28] [No Film School: How to Start a Video Production Company](https://nofilmschool.com/how-start-video-production-company) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Master and versions: naming beats software" section against Netflix delivery help, not general platform rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "First decision: when Online is needed" section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S13] [DCI: Digital Cinema System Specification](https://www.dcimovies.com/dci-specification/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Round-trip: EDL/XML is an address, not media" section against DCI digital-cinema specification, not streaming upload rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261204100336/https://www.dcimovies.com/dci-specification/)

<!-- SOURCES_END -->
