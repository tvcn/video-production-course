---
id: main.playbook.spine-vlog-3m.en
site: main
type: playbook
lang: en
route_role: core
translation_key: main.playbook.spine-vlog-3m
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Project spine: a 3-minute travel vlog"
summary: "One person, three days and one camera carry a 180-second travel vlog across six stages: cut 10+30+40+45+35+20 seconds without mixing dates or places, with one cross-device timecode mix-up failure and fix."
slug: spine-vlog-3m
aliases: [spine-vlog-3m]
canonical_site: main
canonical_path: /en/article/spine-vlog-3m/
status: published
difficulty: beginner
stage: project-spine
format: playbook
diagram: /images/diagrams/en/wf-vlog-route-overview-01-en.svg
diagram_alt: "Six-stage route for Project spine: a 3-minute travel vlog: Set the brief; Design structure; Prepare each day; Shoot; Post; Deliver and review, with the artifact at each stage."
diagram_caption: "See the six stages in order, compare the artifact filename at each, so you keep vlog180_S01 to S06 in one file set. TVCN diagram, not a photo."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: sourced
depth: deep
deep_minutes: 9
sources: [S97, S102, S98]
related: [main.playbook.spine-phone-75s, main.playbook.spine-course-5m, main.playbook.spine-product-15s, tools.calculator.subtitle-cps]
---
<!-- DEEP_DIVE_START -->


<p>This is a <strong>connected practice spine</strong>, not a client case. One fixed data set runs through it: one person, three days, one phone/camera, a 180-second travel vlog, 6 segments at 10+30+40+45+35+20 seconds. Claim, shot numbers, timecodes and filenames stay identical across the six stages, and each stage hands over one checkable file.</p>


<!-- DIAGRAM_START -->

## At a glance

Task: One person spends three days with one camera to finish a 3-minute travel vlog about taking a night bus alone to the coast, covering departure, journey, arrival, night walk, dawn and return in six segments.

Conclusion: The 6 segments add 10+30+40+45+35+20 seconds to 180 seconds; 2 main takes per segment make 12 clips backed up 3-2-1; timecodes, dates and locations stay consistent across footage, log and subtitles, and different days are never cut as one day.

## Conditions

- For a solo traveller, three days, one camera and a 180-second travel vlog practice.
- Check whether stations, venues and beaches allow filming, and avoid identifiable faces of strangers.
- Not for sponsored travel inserts or shoots needing permits; 180 seconds, 6 segments and filenames are teaching data.

## Diagram: see the six stages and artifacts first

<figure class="article-diagram" data-media-id="wf-vlog-route-overview-01">
  <img src="/images/diagrams/en/wf-vlog-route-overview-01-en.svg" width="1280" height="720" alt="Six-stage route for Project spine: a 3-minute travel vlog: Set the brief; Design structure; Prepare each day; Shoot; Post; Deliver and review, with the artifact at each stage.">
  <figcaption>See the six stages in order, compare the artifact filename at each, so you keep vlog180_S01 to S06 in one file set. TVCN diagram, not a photo.</figcaption>
</figure>

<!-- DIAGRAM_END -->

## Fixed exercise data

| Item | Fixed value | Why it is fixed |
|---|---|---|
| Subject | One person, three days, one phone/camera | A solo trip limits gear weight and footage volume |
| Cut | 180 seconds, 6 segments, one locked orientation | 10+30+40+45+35+20 seconds map to departure, journey, arrival, night walk, dawn, return |
| Shot numbers | S01-S06, files `vlog180_S01_t01.mp4` ... | Cross-day footage traces back by segment and timecode |
| Versions | `vlog180_v1-cut` then `vlog180_v2-sub` then `vlog180_master` | Rough cut, subtitles and master stay separate |
| Locations | One main location and one backup location per day | Keeps different dates from being cut as one day |
| Backup | 2 main takes per segment for 12 clips, 3 copies on 2 media, 1 off-site | Lost gear or water damage is a real travel risk |

## Worked example

Recompute: the 6 segments are 10, 30, 40, 45, 35 and 20 seconds; 10+30+40+45+35+20=180 seconds. Two main takes per segment make 12 clips, stored as 3 copies on 2 media with 1 off-site. Over 3 days keep at most 4 main clips per day, and pick 6 from the 12. At 4 characters per second, 180 seconds holds at most 720 subtitle characters.

## How to do it

1. Before departure write the 6-part structure: 10-second departure, 30 journey, 40 arrival, 45 night walk, 35 dawn, 20 return; schedule only 2 segments per day.
2. Each day before rolling, film 3 seconds of a phone screen showing the date as a timecode reference so devices and dates stay separable.
3. Record at least 2 main takes per segment, one wide environment shot and one action or hand detail; do not chase strangers faces.
4. Every night back up that day 3-2-1 and record date, location and segment number in `shoot-log.md`.
5. At home rough-cut `vlog180_v1-cut` in six segments totalling 180 seconds, add subtitles for `vlog180_v2-sub`, pass 7 gates and export `vlog180_master`.

## Decision table

| Situation | Preferred action | Verification |
|---|---|---|
| Camera and phone clocks disagree | Film 3 seconds of the screen date each day and sync to that reference | Every segment traces to a shooting date and location |
| One day yields only 1 main take | Pick up the same segment number next day without claiming it is the same day | Location and date notes stay truthful |
| A stranger face is clearly visible | Crop, blur or switch to a back view or environment shot | No identifiable face in the final frame |
| The cut runs past 180 seconds | Delete repeated transitions and empty shots first, then trim the return | Six segments return to 10+30+40+45+35+20 |

## Six-stage work table

### Stage 1 · Set the brief (before departure)
- Read:[Travel Vlog Structure: Three Acts or One Event](https://formats.tvcn.org/en/article/vlog-structure/) and [Source Check: Who Posted It First?](https://context.tvcn.org/en/article/source-check/).
- Action:Fix the theme, taking a night bus alone to the coast, and write the 6 segments, 3 days and off-limits locations.
- Artifact:`brief.md` with 180 seconds, 6 segments, 3 days and off-limits areas.
- Template fields:`client-brief` columns for theme / route / days / limits.
- Gate:Every segment is shootable in 3 days; restricted places (security checks, private spaces) are marked; the theme repeats in one sentence.
<figure class="article-diagram" data-media-id="wf-vlog-brief-stage-02">
  <img src="/images/diagrams/en/wf-vlog-brief-stage-02-en.svg" width="1280" height="720" alt="Set the brief (before departure): Fix the theme, taking a night bus alone to the coast, a; this stage hands over brief.md with 180 seconds, 6 segments, 3 days and off-limits areas..">
  <figcaption>See the action for Set the brief (before departure), compare the artifact brief.md with 180 seconds, 6 segments, 3 days and off-limits areas., so you can pass the gate: Every segment is shootable in 3 days; restricted p. TVCN diagram.</figcaption>
</figure>

### Stage 2 · Design structure (before departure)
- Read:[The Shot Sheet: Turn One Line into Eight Shootable Shots](https://story.tvcn.org/en/article/storyboard/) and [Travel Vlog Structure: Three Acts or One Event](https://formats.tvcn.org/en/article/vlog-structure/).
- Action:Assign the 6 segments to S01-S06 at 10-30-40-45-35-20 seconds and schedule 2 segments per day.
- Artifact:`shot-sheet.csv` (6 rows) plus `structure.md`.
- Template fields:`shot-list` columns for segment / location / date / seconds.
- Gate:Six segments total 180 seconds; no more than 2 per day; each has 1 action shot and 1 environment shot.
<figure class="article-diagram" data-media-id="wf-vlog-structure-stage-03">
  <img src="/images/diagrams/en/wf-vlog-structure-stage-03-en.svg" width="1280" height="720" alt="Design structure (before departure): Assign the 6 segments to S01-S06 at 10-30-40-45-35-20 s; this stage hands over shot-sheet.csv (6 rows) plus structure.md..">
  <figcaption>See the action for Design structure (before departure), compare the artifact shot-sheet.csv (6 rows) plus structure.md., so you can pass the gate: Six segments total 180 seconds; no more than 2 per. TVCN diagram.</figcaption>
</figure>

### Stage 3 · Prepare each day (before leaving)
- Read:[Location Release: What the Paper Says](https://context.tvcn.org/en/article/location-release/) and [3-2-1 Backup: Keep at Least Three Copies](https://tools.tvcn.org/en/article/backup-3-2-1/).
- Action:Check batteries, cards and a waterproof bag; film 3 seconds of the phone screen date; confirm the main location for the day.
- Artifact:`prep-checklist.md` plus the date-reference clip.
- Template fields:`call-sheet` columns for date / location / device / storage.
- Gate:Date reference recorded; card space enough; main location allows filming.
<figure class="article-diagram" data-media-id="wf-vlog-prepare-stage-04">
  <img src="/images/diagrams/en/wf-vlog-prepare-stage-04-en.svg" width="1280" height="720" alt="Prepare each day (before leaving): Check batteries, cards and a waterproof bag; film 3 sec; this stage hands over prep-checklist.md plus the date-reference clip..">
  <figcaption>See the action for Prepare each day (before leaving), compare the artifact prep-checklist.md plus the date-reference clip., so you can pass the gate: Date reference recorded; card space enough; main l. TVCN diagram.</figcaption>
</figure>
<figure class="article-diagram" data-media-id="wf-vlog-decision-branch-05">
  <img src="/images/diagrams/en/wf-vlog-decision-branch-05-en.svg" width="1280" height="720" alt="Decision branch: Camera and phone clocks disagree, preferred action is Film 3 seconds of the screen date each day and sync to that reference.">
  <figcaption>See the situation at left, compare the preferred action at right, so you can decide Every segment traces to a shooting date . TVCN diagram.</figcaption>
</figure>

### Stage 4 · Shoot (across 3 days)
- Read:[Write a Shot List Someone Else Can Run](https://shoot.tvcn.org/en/article/shot-list/) and [Coverage: Shoot Key Actions So They Cut Together](https://shoot.tvcn.org/en/article/coverage/).
- Action:Shoot 2 segments per day and at least 2 main takes per segment; avoid stranger faces by shooting backs or hand actions.
- Artifact:`shoot-log.md` plus `vlog180_S01_t01.mp4` ... `vlog180_S06_t02.mp4`.
- Template fields:`call-sheet` columns for segment / date / location / backup location.
- Gate:All 12 main takes exist; each segment has action and environment; no identifiable stranger faces.
<figure class="article-diagram" data-media-id="wf-vlog-shoot-stage-06">
  <img src="/images/diagrams/en/wf-vlog-shoot-stage-06-en.svg" width="1280" height="720" alt="Shoot (across 3 days): Shoot 2 segments per day and at least 2 main takes per ; this stage hands over shoot-log.md plus vlog180_S01_t01.mp4 ... vlog180_S06_t02.mp4..">
  <figcaption>See the action for Shoot (across 3 days), compare the artifact shoot-log.md plus vlog180_S01_t01.mp4 ... vlog180_S06_t02.mp4., so you can pass the gate: All 12 main takes exist; each segment has action a. TVCN diagram.</figcaption>
</figure>

### Stage 5 · Post (back home)
- Read:[Subtitles: Make Silent Viewing Understandable](https://post.tvcn.org/en/article/subtitles/) and [Mastering and Version Control](https://post.tvcn.org/en/article/mastering/).
- Action:Sort footage by date and segment, rough-cut `vlog180_v1-cut` in six segments, add subtitles and export `vlog180_v2-sub`.
- Artifact:`edit-handoff.md` plus subtitle file.
- Template fields:`subtitle-cps` columns for timecode / characters / reading speed.
- Gate:Segments match 10/30/40/45/35/20; date and place subtitles match footage; no transition implies the wrong date.
<figure class="article-diagram" data-media-id="wf-vlog-timecode-sheet-07">
  <img src="/images/diagrams/en/wf-vlog-timecode-sheet-07-en.svg" width="1280" height="720" alt="Six-segment timecode sheet: S01 10s Departure; S02 30s Journey; S03 40s Arrival; S04 45s Night walk; S05 35s Dawn; S06 20s Return.">
  <figcaption>See the timecode allocation, compare whether segments total 180 seconds, so you can check subtitles against segment IDs. TVCN teaching diagram.</figcaption>
</figure>

## One failure and its fix (cross-device timecodes drift)

On night 3 the phone and camera clocks differed by 47 minutes, so S04 night-walk filenames did not match the log date and risked cutting two nights into one.

- Failure signal: S04 camera files sit 47 minutes earlier than phone files, and the logged date cannot be matched.
- Cause: device clocks were never unified before departure and no screen-date reference was recorded.
- Fix: align the sequence to the 3-second date-reference clip, correct the log by that reference and note the correction in `review.md`.

<figure class="article-diagram" data-media-id="wf-vlog-failure-phenomenon-08">
  <img src="/images/diagrams/en/wf-vlog-failure-phenomenon-08-en.svg" width="1280" height="720" alt="Failure and fix: Failure signal: S04 camera files sit 47 minutes earlier than phone files, and the logged date cannot be matched.; Fix: align the sequence to the 3-second date-reference clip, correct the log by that reference and note the correction in `review.md`..">
  <figcaption>See the failure signal, compare cause and fix, so you check the same item before the next run. TVCN diagram.</figcaption>
</figure>

### Stage 6 · Deliver and review (back home)
- Read:[Delivery Specifications: Turn Requirements into Acceptable Files](https://tools.tvcn.org/en/article/delivery-specs/) and [Release & Distribution](https://tvcn.org/en/article/path-distribution/).
- Action:Export the single master `vlog180_master`, derive the release version, cover and subtitle file, and complete the manifest and review.
- Artifact:`delivery-manifest.md` plus `review.md`.
- Template fields:`delivery-qc` columns for master / derivatives / checksum / receipt.
- Gate:All 7 gates pass: subtitles, rights, AI disclosure, platform spec, single master and receipt.
<figure class="article-diagram" data-media-id="wf-vlog-deliver-stage-09">
  <img src="/images/diagrams/en/wf-vlog-deliver-stage-09-en.svg" width="1280" height="720" alt="Deliver and review (back home): Export the single master `vlog180_master`, derive the r; this stage hands over delivery-manifest.md plus review.md..">
  <figcaption>See the action for Deliver and review (back home), compare the artifact delivery-manifest.md plus review.md., so you can pass the gate: All 7 gates pass: subtitles, rights, AI disclosure. TVCN diagram.</figcaption>
</figure>
<figure class="article-diagram" data-media-id="wf-vlog-version-chain-10">
  <img src="/images/diagrams/en/wf-vlog-version-chain-10-en.svg" width="1280" height="720" alt="File version chain: vlog180_v1-cut to v2-sub to the single master.">
  <figcaption>Read the versions left to right, compare the no-overwrite label, so you name your own files the same way. TVCN diagram.</figcaption>
</figure>

## Three-level exercises (same itinerary and S01-S06)

### L1 follow the model (10 minutes)
<p><strong>10-minute exercise:</strong> Condition: the fixed 180-second six-segment structure on this page. Action: lay out the 6 segments at 10+30+40+45+35+20 seconds and export a 30-second sample. Pass signal: six segments total 180 seconds and each has one action shot. Failure: all six segments are empty scenery. Next: add one hand or foot-action shot per segment, reorder and cut again.</p>

### L2 change one variable (20 minutes)
<p><strong>10-minute exercise:</strong> Condition: keep 180 seconds and six segments; change only S05 dawn from the beach to a hostel corridor. Action: record 2 new S05 takes; other segment numbers and timecodes stay fixed. Pass signal: S05 is 35 seconds with 2 main takes. Failure: the new location leaks into S04 night walk. Next: state date and place in subtitles and log, then re-order S05.</p>

### L3 transfer to your own material (45 minutes)
<p><strong>10-minute exercise:</strong> Condition: footage from your own trip. Action: fill the page template as `vlog180-location.csv`, with date, location and 2 clip filenames per segment. Pass signal: all 6 segments have a date, location and 2 clips. Failure: one segment has a place but no date. Next: recover the date from phone photo metadata or a date reference, or cut that segment.</p>

## Delivery gates (all required)

| Gate | Specific criterion for this film | Evidence file |
|---|---|---|
| Subtitles | No subject blocked, reading speed in range, dates and places checked | `vlog180_v2-sub` |
| Accessibility | Room tone, music and narration carried by text | SDH subtitle file |
| Rights | Music, locations and stranger-portrait handling recorded | `prep-checklist.md` |
| AI disclosure | Label any generated insert individually | `brief.md` |
| Platform spec | Check frame, duration and bitrate item by item | `delivery-manifest.md` |
| Master | Exactly one `vlog180_master` | Master file |
| Receipt | Delivery checklist ticked with a date | `review.md` |

## Reusable output

<a href="../../assets/templates/spine-vlog-3m-record.en.md" download>Download the Project spine: a 3-minute travel vlog work record template (Markdown)</a>

The template carries 6 segment durations, date-location mapping, the 12-clip backup log and 6 acceptance checks; copy it for every practice run.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Camera and phone clocks disagree", with "Film 3 seconds of the screen date each day and sync to that reference" as the first action and "Every segment traces to a shooting date and location" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Failure signal: S04 camera files sit 47 minutes earlier than phone files, and the logged date cannot be matched.". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "The 6 segments 10+30+40+45+35+20 seconds total 180 seconds" and note the date, conditions and observed result while running "Before departure write the 6-part structure: 10-second departure, 30 journey, 40 arrival, 45 night walk, 35 dawn, 20 return; schedule only 2 segments per day.". If any of the three items does not match, return to step one and write down why.

## Acceptance

- [ ] The 6 segments 10+30+40+45+35+20 seconds total 180 seconds
- [ ] 2 main takes per segment make 12 clips backed up 3-2-1
- [ ] Date, location and segment number agree across footage, log and subtitles
- [ ] No identifiable stranger faces appear
- [ ] Subtitles cover no subject and explain the six-part trip with sound off
- [ ] Master, subtitle version, cover and receipt carry versioned names

## Further reading / experience note

- Method criteria come from [Travel Vlog Structure](https://formats.tvcn.org/en/article/vlog-structure/), [The Shot Sheet](https://story.tvcn.org/en/article/storyboard/) and [Subtitle CPS](https://tools.tvcn.org/en/article/subtitle-cps/); platform rules follow the original pages.
- 180 seconds, 6 segments, 3 days and 12 main clips are exercise data, not a real itinerary or reach claim.

<!-- AI_DESK_RECHECK -->

## Desktop recheck (AI-assisted, 2026-12-16)

This is an experience-based page. The editors used AI to recheck Project spine: a 3-minute travel vlog on the desktop: the conclusion, conditions, fixed data, six-stage work table, 10 diagrams, 6 acceptance checks and record template were compared for completeness and internal consistency. This recheck covers structure and consistency only; it is not a field test and does not verify gear, locations, pricing or legal conclusions. Recheck with your own conditions before using it in a real project.

<figure class="article-photo" data-media-id="photo-main-panasonic-dvcpro50-camera-20140224" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-panasonic-dvcpro50-camera-20140224-400.webp 640w, /assets/media/derived/photo-main-panasonic-dvcpro50-camera-20140224-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-panasonic-dvcpro50-camera-20140224-800.webp" alt="Licensed stock context photo related to Project spine: a 3-minute travel vlog (not a test of this page)" width="1280" height="852" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Project spine: a 3-minute travel vlog. <span class="media-credit">Photo: bandvela · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S97] [No Film School: No Film School](https://nofilmschool.com/). Official entry registered on 2026-12-16. Checks Checks indie production workflow and gear articles; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261214060112/https://nofilmschool.com/)
- [S102] [Filmmaker Magazine: Filmmaker Magazine](https://filmmakermagazine.com/). Official entry registered on 2026-12-16. Checks Checks indie production and distribution reporting; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261213123238/https://filmmakermagazine.com/)
- [S98] [StudioBinder: StudioBinder Blog](https://www.studiobinder.com/blog/). Official entry registered on 2026-12-16. Checks Checks storyboard, continuity and production terms; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261209072949/https://www.studiobinder.com/blog/)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->
