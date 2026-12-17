---
id: post.case.case-vertical-drama-post.en
site: post
type: case
lang: en
route_role: core
translation_key: post.case.case-vertical-drama-post
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Case breakdown: post-delivery pack for a 2-minute vertical short drama"
summary: "Teaching composite: a 2-minute vertical short-drama delivery pack has five items, master, subtitles, cover, 1080x1920 vertical version and clean version, each checked."
slug: case-vertical-drama-post
aliases: [case-vertical-drama-post]
canonical_site: post
canonical_path: /en/article/case-vertical-drama-post/
status: published
difficulty: beginner
stage: post
format: case-study
diagram: /images/diagrams/en/cr-case-vertical-drama-post-en.svg
diagram_alt: "Four-step check diagram for Case breakdown: post-delivery pack for a 2-minute vertical short drama"
diagram_caption: "See five deliverables for the 2-minute vertical short drama: master, 1080x1920 vertical, subtitles, cover and clean version."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<!-- DEEP_DIVE_START -->
<p>Task: a vertical short drama needs a 2-minute post delivery, and the platform takes only 9:16 1080x1920; post must hand over master, subtitles, cover, vertical version and clean version as five checked items.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="case-vertical-drama-post-core">
  <img src="/images/diagrams/en/cr-case-vertical-drama-post-en.svg" width="1280" height="720" alt="Four-step check diagram for Case breakdown: post-delivery pack for a 2-minute vertical short drama">
  <figcaption>See five deliverables for the 2-minute vertical short drama: master, 1080x1920 vertical, subtitles, cover and clean version.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer
Answer: 2 minutes is 120 seconds or 3,000 frames at 25fps; deliver one 16:9 master and one 1080x1920 vertical version, plus subtitles, cover and clean version, five items checked one by one.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| 2-minute vertical short drama, 5 deliverables | Platform spec sheet and QC checklist | Cinema DCP or Dolby Vision theatrical delivery |
| 25fps, 1080x1920, one subtitle file | Playback and screenshot check per item | Films with unlicensed music or fonts |

## How to do it
1. Check the timeline is 3,000 frames at 25fps, clear empty tracks and duplicate clips, then lock picture.
2. Export one 16:9 master and one 1080x1920 vertical version; check captions sit in the lower safe area within 2 lines.
3. Pull one cover frame from the episode end, export one SRT and one clean version, all filenames tagged v1.
4. Play and screenshot all five items against the checklist; fix gaps or black frames before platform upload.
<a href="../../assets/templates/case-vertical-drama-post-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: 2 minutes or 120 seconds, 25fps, five deliverables. Recalc: 120 x 25 = 3,000 frames; vertical is 1080 x 1920 pixels needing one vertical file; five items one copy each with v1 names. Retest: captions in master and vertical both sit in the lower safe area within 2 lines.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| Captions are cropped in the vertical version of the 2-minute short drama | Captions sit 3% from the bottom | Move into the lower 10% safe area and re-export |
| Cover uses a blurry frame | A random frame was grabbed | Pick a sharp frame at the end or make a 1080x1920 cover |
| Clean version still has captions | Caption track was left on | Turn off the caption track and export v1-clean |
| SRT missing from delivery | Only burned-in captions were exported | Add one SRT and match the 3,000-frame timeline |

## Failure and fix
- Symptom: Head is cut off in vertical; Cause: Crop center is off; Fix: Recompose so eyes sit on the upper third.
- Symptom: Export file too large; Cause: Bitrate set to 20 Mbps; Fix: Drop to the platform 10 Mbps cap and check sharpness.
- Symptom: Cover text too small; Cause: Type is only 40 pixels; Fix: Enlarge headline past 90 pixels before export.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Captions are cropped in the vertical version of the 2-minute short drama", with "Captions sit 3% from the bottom" as the first action and "Move into the lower 10% safe area and re-export" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Symptom: Head is cut off in vertical; Cause: Crop center is off; Fix: Recompose so eyes sit on the upper third.". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Master and vertical both 3,000 frames at 25fps, 120 seconds" and note the date, conditions and observed result while running "Check the timeline is 3,000 frames at 25fps, clear empty tracks and duplicate clips, then lock picture.". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] Master and vertical both 3,000 frames at 25fps, 120 seconds
- [ ] Vertical is 1080x1920 in 9:16
- [ ] One SRT and burned captions stay within 2 lines in the safe area
- [ ] One 1080x1920 cover with a clear headline
- [ ] One clean version without captions or overlays
- [ ] Five v1 filenames with acceptance screenshots

## Same-site next reads
<a href="../tool-sound-deliver-check/">Sound delivery check tool: 3 tracks and 3 metrics</a> · <a href="../tool-proxy-workflow-check/">Proxy workflow check tool: 5 items to keep media linked</a>
<p>Further reading: <a href="https://post.tvcn.org/en/article/rough-cut/">Rough cut</a> · <a href="https://post.tvcn.org/en/article/color/">Color</a></p>
## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | 2-minute vertical short drama, 5 deliverables (confirm by: Platform spec sheet and QC checklist) |
| Equipment and setting | Check the timeline is 3 |
| Observed result | Master and vertical both 3,000 frames at 25fps, 120 seconds |
| Failure condition | Symptom: Head is cut off in vertical; Cause: Crop center is off; Fix: Recompose so eyes sit on the upper third. |





<figure class="article-photo" data-media-id="photo-post-sdi-in" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-sdi-in-400.webp 640w, /assets/media/derived/photo-post-sdi-in-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-sdi-in-800.webp" alt="Licensed stock context photo related to Case breakdown: post-delivery pack for a 2-minute vertical short drama (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Case breakdown: post-delivery pack for a 2-minute vertical short drama. <span class="media-credit">Photo: Timothée Cognard · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-before-and-after-image-of-photo-editing-on-three-per" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-before-and-after-image-of-photo-editing-on-three-per-400.webp 640w, /assets/media/derived/photo-post-before-and-after-image-of-photo-editing-on-three-per-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-before-and-after-image-of-photo-editing-on-three-per-800.webp" alt="Licensed stock context photo related to Case breakdown: post-delivery pack for a 2-minute vertical short drama (not a test of this page)" width="1280" height="1016" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Case breakdown: post-delivery pack for a 2-minute vertical short drama. <span class="media-credit">Photo: Trinity77.jpg: Tim Colegrove derivative works: Pittigrilli · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
