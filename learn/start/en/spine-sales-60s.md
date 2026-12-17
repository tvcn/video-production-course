---
id: main.playbook.spine-sales-60s.en
site: main
type: playbook
lang: en
route_role: core
translation_key: main.playbook.spine-sales-60s
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Project spine: a 60-second live-clip sales short"
summary: "One host, one insulated bottle and one day of live replay carry a 60-second vertical sales clip across six stages (5+10+15+15+10+5), keeping original proof audio and ad disclosure, with one context-cut price misread failure and fix."
slug: spine-sales-60s
aliases: [spine-sales-60s]
canonical_site: main
canonical_path: /en/article/spine-sales-60s/
status: published
difficulty: beginner
stage: project-spine
format: playbook
diagram: /images/diagrams/en/wf-sales-route-overview-01-en.svg
diagram_alt: "Six-stage route for Project spine: a 60-second live-clip sales short: Set the brief; Design structure; Prepare to cut; Select clips; Post; Deliver and review, with the artifact at each stage."
diagram_caption: "See the six stages in order, compare the artifact filename at each, so you keep sales60_S01 to S06 in one file set. TVCN diagram, not a photo."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: sourced
depth: deep
deep_minutes: 9
sources: [S97, S100, S102]
related: [main.playbook.spine-product-15s, main.playbook.spine-phone-75s, formats.ad.product-ad, tools.calculator.subtitle-cps]
---
<!-- DEEP_DIVE_START -->


<p>This is a <strong>connected practice spine</strong>, not a client case. One fixed data set runs through it: one host plus one editor, one insulated bottle, one day of live replay, a 60-second vertical sales clip, 6 segments at 5+10+15+15+10+5 seconds. Claim, shot numbers, timecodes and filenames stay identical across the six stages, and each stage hands over one checkable file.</p>


<!-- DIAGRAM_START -->

## At a glance

Task: One host and one editor spend a day on live replay to make a 60-second vertical sales clip for one insulated bottle, keeping one core claim (stays hot for 6 hours) and one repeatable demo.

Conclusion: The 6 segments add 5+10+15+15+10+5 seconds to 60 seconds; pull 2 candidates per segment for 12 clips backed up 3-2-1; use only prices and conditions said in the original live stream, check promotion terms against the day page and add ad disclosure.

## Conditions

- For one host plus one editor, one product and one day of live replay in a 60-second vertical sales-clip exercise.
- You need rights to the replay picture and audio, plus checkable price, specs and after-sales terms.
- Not for medical claims, absolute promises or unconsented bystanders; 60 seconds, 6 segments and filenames are teaching data.

## Diagram: see the six stages and artifacts first

<figure class="article-diagram" data-media-id="wf-sales-route-overview-01">
  <img src="/images/diagrams/en/wf-sales-route-overview-01-en.svg" width="1280" height="720" alt="Six-stage route for Project spine: a 60-second live-clip sales short: Set the brief; Design structure; Prepare to cut; Select clips; Post; Deliver and review, with the artifact at each stage.">
  <figcaption>See the six stages in order, compare the artifact filename at each, so you keep sales60_S01 to S06 in one file set. TVCN diagram, not a photo.</figcaption>
</figure>

<!-- DIAGRAM_END -->

## Fixed exercise data

| Item | Fixed value | Why it is fixed |
|---|---|---|
| Subject | One host plus one editor, one insulated bottle, one day of live replay | The clip only reorders the original live stream; no new claims are shot |
| Cut | 60 seconds, 6 segments, vertical | 5+10+15+15+10+5 seconds map to hook, context, demo, proof, price terms, action |
| Shot numbers | S01-S06, files `sales60_S01_t01.mp4` ... | 2 candidates per segment, filenames trace back to live timecodes |
| Versions | `sales60_v1-cut` then `sales60_v2-sub` then `sales60_master` | Rough cut, subtitles and master stay separate |
| Disclosure | Fixed "ad / live clip" label at head or tail | Editing must not delete original live-stream terms |
| Backup | 2 candidates per segment for 12 clips, 3 copies on 2 media, 1 off-site | A replay cannot be re-enacted, so keep the originals |

## Worked example

Recompute: the 6 segments are 5, 10, 15, 15, 10 and 5 seconds; 5+10+15+15+10+5=60 seconds. Two candidates per segment make 12 clips, stored as 3 copies on 2 media with 1 off-site. The bottle demo starts at 95 degrees Celsius and stays at or above 60 degrees after 6 hours, a 35-degree drop. At 4 characters per second, 60 seconds holds at most 240 subtitle characters, with at least 1 line for price terms.

## How to do it

1. Day 1 morning: review the live replay, mark the "stays hot for 6 hours" demo and its original timecodes, and list 12 candidate clips.
2. Write the 6-part structure at 5-10-15-15-10-5 seconds: one question hook, 15 seconds demo, 15 seconds proof and 10 seconds price terms.
3. Cut 12 candidates from the replay and check original context for each, removing sentences that change meaning when trimmed.
4. Rough-cut `sales60_v1-cut`, keep the ad label and price-term subtitles, and export `sales60_v2-sub`.
5. Pass all 7 delivery gates, export the single master `sales60_master`, and map original live timecodes in `delivery-manifest.md`.

## Decision table

| Situation | Preferred action | Verification |
|---|---|---|
| The live stream says "today price" with no end date | Add checkable day-page terms in subtitles or drop the price segment | Price and terms appear together and point to the day page |
| The thermometer is unreadable in the demo shot | Use another candidate where the reading is clear; never substitute voiceover for proof | The frame shows both start and 6-hour readings |
| Trimming context turns a sentence into an absolute promise | Restore the original condition or lower the claim to a demonstrable heat retention result | Subtitles match the original live context |
| Background music buries the replay voice | Lower the music or mute it and keep original voice as proof | Original speech stays clear in price and demo segments |

## Six-stage work table

### Stage 1 · Set the brief (day 1 morning)
- Read:[Product Ad: Build 15 Seconds from Problem, Proof and One Action](https://formats.tvcn.org/en/article/product-ad/) and [Source Check: Who Posted It First?](https://context.tvcn.org/en/article/source-check/).
- Action:Fix the product, the one core claim "stays hot for 6 hours" and the replay rights scope; list banned lines.
- Artifact:`brief.md` with 60 seconds, 6 segments, 1 product, 1 claim and rights scope.
- Template fields:`client-brief` columns for product / claim / audience / limits.
- Gate:Replay and product footage are cleared; the claim has one demo; absolute promises are banned.
<figure class="article-diagram" data-media-id="wf-sales-brief-stage-02">
  <img src="/images/diagrams/en/wf-sales-brief-stage-02-en.svg" width="1280" height="720" alt="Set the brief (day 1 morning): Fix the product, the one core claim &quot;stays hot for 6 ho; this stage hands over brief.md with 60 seconds, 6 segments, 1 product, 1 claim and rights scope..">
  <figcaption>See the action for Set the brief (day 1 morning), compare the artifact brief.md with 60 seconds, 6 segments, 1 product, 1 claim and rights scope., so you can pass the gate: Replay and product footage are cleared; the claim . TVCN diagram.</figcaption>
</figure>

### Stage 2 · Design structure (day 1 morning)
- Read:[The Shot Sheet: Turn One Line into Eight Shootable Shots](https://story.tvcn.org/en/article/storyboard/) and [Product Ad: Build 15 Seconds from Problem, Proof and One Action](https://formats.tvcn.org/en/article/product-ad/).
- Action:Assign the 6 segments to S01-S06 at 5-10-15-15-10-5 seconds and tag 2 original live timecodes per segment.
- Artifact:`shot-sheet.csv` (6 rows) plus `structure.md`.
- Template fields:`shot-list` columns for segment / original timecode / claim / seconds.
- Gate:Six segments total 60 seconds; demo and proof are 15 seconds each; price terms take 10 seconds.
<figure class="article-diagram" data-media-id="wf-sales-structure-stage-03">
  <img src="/images/diagrams/en/wf-sales-structure-stage-03-en.svg" width="1280" height="720" alt="Design structure (day 1 morning): Assign the 6 segments to S01-S06 at 5-10-15-15-10-5 sec; this stage hands over shot-sheet.csv (6 rows) plus structure.md..">
  <figcaption>See the action for Design structure (day 1 morning), compare the artifact shot-sheet.csv (6 rows) plus structure.md., so you can pass the gate: Six segments total 60 seconds; demo and proof are . TVCN diagram.</figcaption>
</figure>

### Stage 3 · Prepare to cut (before clipping)
- Read:[Music Licensing: Sync, Performance, and Platform Libraries](https://context.tvcn.org/en/article/music-license/) and [Location Release: What the Paper Says](https://context.tvcn.org/en/article/location-release/).
- Action:Export the original replay, verify rights, music and the dated product-page screenshot, and lock the vertical frame.
- Artifact:`prep-checklist.md` plus replay rights and dated price-page screenshot.
- Template fields:`music` columns for track / licence scope / platform / evidence.
- Gate:Original replay readable; price page carries a date; music cleared; frame vertical.
<figure class="article-diagram" data-media-id="wf-sales-prepare-stage-04">
  <img src="/images/diagrams/en/wf-sales-prepare-stage-04-en.svg" width="1280" height="720" alt="Prepare to cut (before clipping): Export the original replay, verify rights, music and th; this stage hands over prep-checklist.md plus replay rights and dated price-page screenshot..">
  <figcaption>See the action for Prepare to cut (before clipping), compare the artifact prep-checklist.md plus replay rights and dated price-page screenshot., so you can pass the gate: Original replay readable; price page carries a dat. TVCN diagram.</figcaption>
</figure>
<figure class="article-diagram" data-media-id="wf-sales-decision-branch-05">
  <img src="/images/diagrams/en/wf-sales-decision-branch-05-en.svg" width="1280" height="720" alt="Decision branch: The live stream says &quot;today price&quot; with no end date, preferred action is Add checkable day-page terms in subtitles or drop the price segment.">
  <figcaption>See the situation at left, compare the preferred action at right, so you can decide Price and terms appear together and poin. TVCN diagram.</figcaption>
</figure>

### Stage 4 · Select clips (day 1 afternoon)
- Read:[Write a Shot List Someone Else Can Run](https://shoot.tvcn.org/en/article/shot-list/) and [3-2-1 Backup: Keep at Least Three Copies](https://tools.tvcn.org/en/article/backup-3-2-1/).
- Action:Pull 2 candidates per segment (12 total) from the replay and tag original live timecodes; keep sync sound and never generate proof shots.
- Artifact:`shoot-log.md` plus `sales60_S01_t01.mp4` ... `sales60_S06_t02.mp4`.
- Template fields:`call-sheet` columns for segment / original timecode / take / backup location.
- Gate:All 12 candidates trace to the replay; demo readings are readable; key speech is not cut mid-sentence.
<figure class="article-diagram" data-media-id="wf-sales-shoot-stage-06">
  <img src="/images/diagrams/en/wf-sales-shoot-stage-06-en.svg" width="1280" height="720" alt="Select clips (day 1 afternoon): Pull 2 candidates per segment (12 total) from the repla; this stage hands over shoot-log.md plus sales60_S01_t01.mp4 ... sales60_S06_t02.mp4..">
  <figcaption>See the action for Select clips (day 1 afternoon), compare the artifact shoot-log.md plus sales60_S01_t01.mp4 ... sales60_S06_t02.mp4., so you can pass the gate: All 12 candidates trace to the replay; demo readin. TVCN diagram.</figcaption>
</figure>

### Stage 5 · Post (day 1 afternoon)
- Read:[Subtitles: Make Silent Viewing Understandable](https://post.tvcn.org/en/article/subtitles/) and [Subtitle CPS: A Project Workline Is Not a Platform Rule](https://tools.tvcn.org/en/article/subtitle-cps/).
- Action:Assemble `sales60_v1-cut` in six segments, add vertical subtitles, the ad label and price terms, and export `sales60_v2-sub`.
- Artifact:`edit-handoff.md` plus subtitle file.
- Template fields:`subtitle-cps` columns for timecode / characters / reading speed.
- Gate:Segments match 5/10/15/15/10/5; ad label visible; price terms sync with subtitles.
<figure class="article-diagram" data-media-id="wf-sales-timecode-sheet-07">
  <img src="/images/diagrams/en/wf-sales-timecode-sheet-07-en.svg" width="1280" height="720" alt="Six-segment timecode sheet: S01 5s Hook; S02 10s Context; S03 15s Demo; S04 15s Proof; S05 10s Price terms; S06 5s Action.">
  <figcaption>See the timecode allocation, compare whether segments total 60 seconds, so you can check subtitles against segment IDs. TVCN teaching diagram.</figcaption>
</figure>

## One failure and its fix (a trimmed clip misleads on price)

In the day-1 S05 rough cut, only "today this price" survived while the original "first 100 orders, ends tonight" was trimmed, making the clip look like an open-ended price promise.

- Failure signal: the S05 price line has no deadline or quantity condition and reads as permanently valid.
- Cause: the sentence was cut to fit 10 seconds without checking original live context.
- Fix: restore the full sentence or add a one-line terms subtitle, re-pull 2 S05 candidates and record the change in `review.md`.

<figure class="article-diagram" data-media-id="wf-sales-failure-phenomenon-08">
  <img src="/images/diagrams/en/wf-sales-failure-phenomenon-08-en.svg" width="1280" height="720" alt="Failure and fix: Failure signal: the S05 price line has no deadline or quantity condition and reads as permanently valid.; Fix: restore the full sentence or add a one-line terms subtitle, re-pull 2 S05 candidates and record the change in `review.md`..">
  <figcaption>See the failure signal, compare cause and fix, so you check the same item before the next run. TVCN diagram.</figcaption>
</figure>

### Stage 6 · Deliver and review (day 1 afternoon)
- Read:[Delivery Specifications: Turn Requirements into Acceptable Files](https://tools.tvcn.org/en/article/delivery-specs/) and [Release & Distribution](https://tvcn.org/en/article/path-distribution/).
- Action:Export the single master `sales60_master`, derive the vertical version, cover and subtitle file, and complete the timecode map and manifest.
- Artifact:`delivery-manifest.md` plus `review.md`.
- Template fields:`delivery-qc` columns for master / derivatives / checksum / receipt.
- Gate:All 7 gates pass: subtitles, rights, ad disclosure, platform spec, single master and receipt.
<figure class="article-diagram" data-media-id="wf-sales-deliver-stage-09">
  <img src="/images/diagrams/en/wf-sales-deliver-stage-09-en.svg" width="1280" height="720" alt="Deliver and review (day 1 afternoon): Export the single master `sales60_master`, derive the v; this stage hands over delivery-manifest.md plus review.md..">
  <figcaption>See the action for Deliver and review (day 1 afternoon), compare the artifact delivery-manifest.md plus review.md., so you can pass the gate: All 7 gates pass: subtitles, rights, ad disclosure. TVCN diagram.</figcaption>
</figure>
<figure class="article-diagram" data-media-id="wf-sales-version-chain-10">
  <img src="/images/diagrams/en/wf-sales-version-chain-10-en.svg" width="1280" height="720" alt="File version chain: sales60_v1-cut to v2-sub to the single master.">
  <figcaption>Read the versions left to right, compare the no-overwrite label, so you name your own files the same way. TVCN diagram.</figcaption>
</figure>

## Three-level exercises (same insulated bottle and S01-S06)

### L1 follow the model (10 minutes)
<p><strong>10-minute exercise:</strong> Condition: the fixed 60-second six-segment structure and live replay on this page. Action: pull 6 segments at 5+10+15+15+10+5 seconds and export a 10-second sample. Pass signal: six segments total 60 seconds and the demo shows a temperature reading. Failure: the demo only has the host talking with no reading on screen. Next: choose a clip where the thermometer is readable and re-pull S03.</p>

### L2 change one variable (20 minutes)
<p><strong>10-minute exercise:</strong> Condition: keep 60 seconds and six segments; change only S04 proof from thermometer to condensation on the cup wall. Action: pull 2 new S04 candidates; other segment numbers and timecodes stay fixed. Pass signal: S04 runs 15 seconds and shows a comparable visual. Failure: the new proof is too soft to compare. Next: pick a tighter candidate and re-pull S04.</p>

### L3 transfer to your own material (45 minutes)
<p><strong>10-minute exercise:</strong> Condition: your own live replay and one product. Action: fill the page template as `sales60-trace.csv`, with original timecode, claim and 2 candidate filenames per segment. Pass signal: all 6 segments trace back to the replay and price terms have 1 subtitle line. Failure: one segment has no traceable timecode. Next: relocate it in the replay or cut that segment and shorten the runtime.</p>

## Delivery gates (all required)

| Gate | Specific criterion for this film | Evidence file |
|---|---|---|
| Subtitles | 20 characters or fewer per line, complete price terms, no typos | `sales60_v2-sub` |
| Accessibility | Demo readings and speech carried by text | SDH subtitle file |
| Rights | Replay, music and product footage rights complete | `prep-checklist.md` |
| Ad disclosure | Fixed "ad / live clip" label at head or tail | `brief.md` |
| Platform spec | Check vertical size, duration and bitrate item by item | `delivery-manifest.md` |
| Master | Exactly one `sales60_master` | Master file |
| Receipt | Delivery checklist ticked with a date | `review.md` |

## Reusable output

<a href="../../assets/templates/spine-sales-60s-record.en.md" download>Download the Project spine: a 60-second live-clip sales short work record template (Markdown)</a>

The template carries 6 segment durations, original live-timecode tracing, price-term checks and 6 acceptance checks; copy it for every practice run.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "The live stream says "today price" with no end date", with "Add checkable day-page terms in subtitles or drop the price segment" as the first action and "Price and terms appear together and point to the day page" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Failure signal: the S05 price line has no deadline or quantity condition and reads as permanently valid.". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "The 6 segments 5+10+15+15+10+5 seconds total 60 seconds" and note the date, conditions and observed result while running "Day 1 morning: review the live replay, mark the "stays hot for 6 hours" demo and its original timecodes, and list 12 candidate clips.". If any of the three items does not match, return to step one and write down why.

## Acceptance

- [ ] The 6 segments 5+10+15+15+10+5 seconds total 60 seconds
- [ ] 2 candidates per segment make 12 clips backed up 3-2-1
- [ ] The demo frame shows start and 6-hour temperature readings
- [ ] Price and terms appear together without trimming live limits
- [ ] Ad disclosure is visible and the claim reads with sound off
- [ ] Master, subtitle version, cover and receipt carry versioned names

## Further reading / experience note

- Method criteria come from [Product Ad](https://formats.tvcn.org/en/article/product-ad/), [The Shot Sheet](https://story.tvcn.org/en/article/storyboard/) and [Subtitle CPS](https://tools.tvcn.org/en/article/subtitle-cps/); platform rules follow the original pages.
- 60 seconds, six segments, 95 to 60 degrees Celsius and 12 candidates are exercise data, not product testing or sales results.

<!-- AI_DESK_RECHECK -->

## Desktop recheck (AI-assisted, 2026-12-16)

This is an experience-based page. The editors used AI to recheck Project spine: a 60-second live-clip sales short on the desktop: the conclusion, conditions, fixed data, six-stage work table, 10 diagrams, 6 acceptance checks and record template were compared for completeness and internal consistency. This recheck covers structure and consistency only; it is not a field test and does not verify gear, locations, pricing or legal conclusions. Recheck with your own conditions before using it in a real project.

<figure class="article-photo" data-media-id="photo-main-behind-the-scene" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-behind-the-scene-400.webp 640w, /assets/media/derived/photo-main-behind-the-scene-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-behind-the-scene-800.webp" alt="Licensed stock context photo related to Project spine: a 60-second live-clip sales short (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Project spine: a 60-second live-clip sales short. <span class="media-credit">Photo: Gaurav Dhwaj Khadka · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S97] [No Film School: No Film School](https://nofilmschool.com/). Official entry registered on 2026-12-16. Checks Checks indie production workflow and gear articles; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261214060112/https://nofilmschool.com/)
- [S100] [American Film Institute: AFI](https://www.afi.com/). Official entry registered on 2026-12-16. Checks Checks film education programs and archive entry; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261212202513/https://www.afi.com/)
- [S102] [Filmmaker Magazine: Filmmaker Magazine](https://filmmakermagazine.com/). Official entry registered on 2026-12-16. Checks Checks indie production and distribution reporting; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261213123238/https://filmmakermagazine.com/)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->
