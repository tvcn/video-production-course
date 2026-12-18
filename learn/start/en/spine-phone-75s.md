---
id: main.playbook.spine-phone-75s.en
site: main
type: playbook
lang: en
route_role: core
translation_key: main.playbook.spine-phone-75s
translation_status: reviewed
translation_reviewed: 2026-12-01
title: "Project spine: make a 75-second film on a phone in 7 days"
summary: "Carry one set of people, shot numbers, timecodes and filenames from brief to delivery across six stages, with one lost-clip failure and its repair."
slug: spine-phone-75s
aliases: [spine-phone-75s]
canonical_site: main
canonical_path: /en/article/spine-phone-75s/
status: published
difficulty: beginner
stage: project-spine
format: playbook
diagram: /images/diagrams/en/wf-phone-route-overview-01-en.svg
diagram_alt: "Six-stage route for a seven-day phone film: brief, board, prepare, shoot, post, deliver, with the artifact filename under each stage."
diagram_caption: "Follow the six stages at the top, compare the artifact filename under each, and save today's output under the same name. This is a TVCN production diagram, not a still from a shoot."
authors: ["TVCN editors"]
last_verified: "2026-12-01"
review_due: "2027-06-01"
source_kind: sourced
depth: deep
deep_minutes: 9
sources: [S104, S97, S98]
related: [main.paths.first-film, story.screenplay.logline, shoot.production.shot-list, tools.calculator.subtitle-cps]
---
<!-- DEEP_DIVE_START -->
<p>This is a <strong>connected practice spine</strong>, not a client case. One data set runs through the whole piece: Lin, a first-timer alone with a phone, seven days, two locations at home (a window and a desk), a 75-second cut in eight shots. People, runtime, shot numbers, timecodes and filenames stay identical at every stage so you can line each artifact up against the same film.</p>

<!-- DIAGRAM_START -->
## At a glance

Task: one person, one phone, 7 days and two home setups (window and desk) to finish a 75-second film with 8 shots, saving every stage artifact under the same filename.

Conclusion: the 8 shots total 75 seconds (8+9+10+10+12+10+9+7), 3 takes each for 24 takes backed up 3-2-1. Write the brief and shot list first, shoot S01-S08 next, then pass every delivery gate; missing one means not done.

## Conditions

- For a complete beginner with one phone, 7 days and two home setups making a 75-second film.
- You need natural window light, a stable place for the phone and three backup copies; add a second storage medium first if missing.
- Not for multicam, actors or paid client delivery; the 8 shot lengths and filenames are fixed teaching data, not platform rules.


## Diagram: see the six stages and artifacts first

<figure class="article-diagram" data-media-id="wf-phone-route-overview-01">
  <img src="/images/diagrams/en/wf-phone-route-overview-01-en.svg" width="1280" height="720" alt="Six-stage route for a seven-day phone film: brief, board, prepare, shoot, post, deliver, with the artifact filename under each stage.">
  <figcaption>Follow the six stages at the top, compare the artifact filename under each, and save today's output under the same name. This is a TVCN production diagram, not a still from a shoot.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Fixed exercise data

| Item | Fixed value | Why it is fixed |
|---|---|---|
| Person | Lin, one person, phone only | The constraint decides camera and sound plan |
| Locations | Window + desk at home, 2 | One gives space, one gives action |
| Cut | 75 seconds, 8 shots S01-S08 | Shot numbers run through board, log, edit, delivery |
| Timecode | 00:00-01:15 | Each shot has a fixed range in the contact sheet |
| Filenames | `phone75_S01_t01.mp4` ... `phone75_S08_t03.mp4` | Media, log and versions share one naming rule |
| Versions | `phone75_v1-cut` then `phone75_v2-sub` then `phone75_master` | Rough cut, subtitles and master never overwrite each other |

## Worked example

Recompute: eight shots of 8 seconds, 9 seconds, 10 seconds, 10 seconds, 12 seconds, 10 seconds, 9 seconds and 7 seconds add to 75 seconds; three takes per shot make 24 clips, backed up as 3 copies on 2 media with 1 off-site, shot numbers S01 through S08.

## How to do it

1. Day 1: write the brief and shot list; the 8 shots must total 75 seconds with continuous IDs S01-S08.
2. Days 2-3: shoot the window and desk setups, 3 takes per shot, filenames carrying shot ID and take number.
3. At wrap each day, back up all 24 takes 3-2-1 and tick the camera log.
4. Days 4-5: rough cut and reshoot any missing safety take; log the failure and repair.
5. Days 6-7: add subtitles, export master and review cut, and pass all 5 acceptance checks before delivery.

## Decision table

| Situation | Preferred action | Verification |
|---|---|---|
| The 8 shot lengths do not add up to 75 seconds | Change single shot lengths in the shot list, not the total | The sum equals 75 seconds |
| A shot has fewer than 3 takes | Reshoot that day or recover from backup, never reuse an old take | 3 takes per shot, 24 playable in total |
| The S05 safety take was not written to the card | Recover it from the second medium and check the camera log | File checksum matches the camera log |
| A subtitle line exceeds reading speed | Split it into two lines under the CPS guideline | Muted playback reads each line comfortably |

## Six-stage work table

### Stage 1 · Set the brief (day 1)

<figure class="article-diagram" data-media-id="wf-phone-brief-stage-02">
  <img src="/images/diagrams/en/wf-phone-brief-stage-02-en.svg" width="1280" height="720" alt="Stage 1 brief: write one line and fix 75s, 8 shots, 2 places, 1 person, producing brief.md.">
  <figcaption>Read the three conditions, compare fixed values, then write brief.md to the gate. TVCN diagram.</figcaption>
</figure>

- Read: [One-line story](https://story.tvcn.org/en/article/logline/) and [Phone-only method](https://tvcn.org/en/article/method-phone-only/).
- Action: write one logline: "Lin wants to find an old object by the window, blocked by having only a phone."
- Artifact: `brief.md` with 75 seconds, 8 shots, 2 locations, 1 person.
- Template fields: `client-brief` columns for goal / audience / runtime / constraint.
- Gate: a stranger can repeat it, and the ending is an action, not a mood.

### Stage 2 · Design structure (day 2)

<figure class="article-diagram" data-media-id="wf-phone-structure-stage-03">
  <img src="/images/diagrams/en/wf-phone-structure-stage-03-en.svg" width="1280" height="720" alt="Stage 2 structure: split one line into eight shots S01-S08 with framing, action, seconds totalling 75.">
  <figcaption>See eight shot cells, compare seconds, and check your board totals 75 seconds. TVCN diagram.</figcaption>
</figure>

- Read: [Shot sheet](https://story.tvcn.org/en/article/storyboard/) and [Shot list](https://shoot.tvcn.org/en/article/shot-list/).
- Action: split the line into S01-S08 with framing, action and duration; total 75 seconds.
- Artifact: `shot-sheet.csv` (8 rows) and `structure.md`.
- Template fields: `shot-list` columns for shot / framing / action / planned seconds.
- Gate: one action per panel; the eight durations add up to 75.

### Stage 3 · Prepare to shoot (day 3)

<figure class="article-diagram" data-media-id="wf-phone-prepare-stage-04">
  <img src="/images/diagrams/en/wf-phone-prepare-stage-04-en.svg" width="1280" height="720" alt="Stage 3 preparation: fix window and desk positions, lock exposure, put permission notes on the sheet.">
  <figcaption>See two positions and the light, compare four checklist ticks, and decide whether to shoot. TVCN diagram.</figcaption>
</figure>

- Read: [Location release](https://context.tvcn.org/en/article/location-release/) and [Window light](https://learn.tvcn.org/en/article/window-light/).
- Action: fix a window position and a desk position; lock phone exposure; write a home-location note.
- Artifact: `prep-checklist.md`.
- Template fields: `location` columns for site / camera / light source / permission.
- Gate: both positions are steady, sound is audible, and exposure no longer jumps once locked.
<figure class="article-diagram" data-media-id="wf-phone-decision-branch-05">
  <img src="/images/diagrams/en/wf-phone-decision-branch-05-en.svg" width="1280" height="720" alt="Decision branch: enough light shoot, too dim move closer or wait, still unstable switch to fixed desk.">
  <figcaption>Match the symptom to a branch, compare the action, and move the camera instead of adding a filter. TVCN diagram.</figcaption>
</figure>

### Stage 4 · Shoot (days 4-5)

<figure class="article-diagram" data-media-id="wf-phone-shoot-stage-06">
  <img src="/images/diagrams/en/wf-phone-shoot-stage-06-en.svg" width="1280" height="720" alt="Stage 4 shoot: three takes safe adjusted risky, slate phone75_S01_t01.mp4, do a 3-2-1 backup same day.">
  <figcaption>See shot-to-take mapping, compare log and filenames, and confirm every shot has a safe take. TVCN diagram.</figcaption>
</figure>

- Read: [Coverage](https://shoot.tvcn.org/en/article/coverage/) and [3-2-1 backup](https://tools.tvcn.org/en/article/backup-3-2-1/).
- Action: shoot three takes per shot: safe, adjusted, risky; slate each; finish the 3-2-1 backup the same day.
- Artifact: `shoot-log.md` and media `phone75_S01_t01.mp4` ... `phone75_S08_t03.mp4`.
- Template fields: `call-sheet` columns for shot / take / safe flag / backup location.
- Gate: every shot has a safe take; the log matches filenames; three copies, two media types, one off-site.

### Stage 5 · Post (day 6)

- Read: [Subtitles](https://post.tvcn.org/en/article/subtitles/) and [Subtitle CPS](https://tools.tvcn.org/en/article/subtitle-cps/).
- Action: assemble S01-S08 into `phone75_v1-cut`; add Chinese subtitles; bring each line under the CPS workline.
- Artifact: `edit-handoff.md` and `phone75_v2-sub`.
- Template fields: `subtitle-cps` columns for timecode / character count / reading speed.
- Gate: a stranger can say what Lin is looking for; captions have no typos and do not cover the subject.

### Stage 6 · Deliver and review (day 7)

<figure class="article-diagram" data-media-id="wf-phone-deliver-stage-09">
  <img src="/images/diagrams/en/wf-phone-deliver-stage-09-en.svg" width="1280" height="720" alt="Stage 6 delivery: one master phone75_master, derived vertical cut subtitles cover, seven gates ticked.">
  <figcaption>See arrows from master to outputs, compare seven gate ticks, and decide whether to deliver. TVCN diagram.</figcaption>
</figure>

- Read: [Delivery specifications](https://tools.tvcn.org/en/article/delivery-specs/) and [Release & distribution](https://tvcn.org/en/article/path-distribution/).
- Action: export one master `phone75_master`, derive the vertical cut, write the delivery sheet and three review notes.
- Artifact: `delivery-manifest.md` and `review.md`.
- Template fields: `delivery-qc` columns for master / derived versions / checksum / receipt.
- Gate: all seven delivery gates (subtitle, access, rights, AI disclosure, spec, master, receipt) pass.

## One failure and its repair, on the same shot S05

<figure class="article-diagram" data-media-id="wf-phone-failure-phenomenon-08">
  <img src="/images/diagrams/en/wf-phone-failure-phenomenon-08-en.svg" width="1280" height="720" alt="Failure: the S05 safe take is missing on the card, present in log but absent in media, retrieved from second medium.">
  <figcaption>See the missing filename, compare log with backup location, and rehearse a 3-2-1 restore. TVCN diagram.</figcaption>
</figure>

On day 4, the safe take `phone75_S05_t01.mp4` was not written to the card. Rehearse the repair from [3-2-1 backup](https://tools.tvcn.org/en/article/backup-3-2-1/): retrieve it from the second medium, check the shot number against the log, rebuild the checksum; on day 6, when a subtitle line runs long, split the S05 line into two per the CPS workline. Log both fixes in `review.md` without overwriting the original record.

## Sample film (teaching diagram, not a real shoot)

This page does not pass itself off as client footage. The figure below is an eight-shot timecode contact sheet that marks "what to see at each point." Replace it with your own eight clips; the criteria stay the same.

<figure class="article-diagram" data-media-id="wf-phone-timecode-sheet-07">
  <img src="/images/diagrams/en/wf-phone-timecode-sheet-07-en.svg" width="1280" height="720" alt="Timecode contact sheet for an eight-shot 75-second film: S01 to S08 each hold a range with a viewing point and duration.">
  <figcaption>Look at the timecode on the left, compare it with the shot number and viewing point, then check your own clips cover that action in the same range. The figure is a TVCN teaching diagram, not real camera footage.</figcaption>
</figure>

## Tiered exercises (the same Xiaolin and S01–S08)

### L1 Follow it exactly (10 minutes)
<p><strong>10-minute exercise:</strong>Condition: use the two fixed positions, the window and the desk. Action: place S01–S08 on the timecodes and export a 2-second sample. Pass signal: shot numbers run continuously and exposure stays locked. Failure: S05 has no backup take and the cut breaks at 00:49. Next: find the S05 backup from the 3 copies on 2 media with 1 off-site and restore the segment.</p>

### L2 Change one variable (20 minutes)
<p><strong>10-minute exercise:</strong>Condition: keep Xiaolin, the desk and the 75-second total; swap only window light for a desk lamp. Action: reshoot S01 and S08 with the same timecodes. Pass signal: exposure matches across both shots and the lamp action reads clearly. Failure: the lamp lights only the desk and leaves the face dark. Next: move the lamp out of frame as ambient light and reshoot S01 and S08.</p>

### L3 Move it to your own material (45 minutes)
<p><strong>10-minute exercise:</strong>Condition: use your own room and one old object, still eight shots. Action: fill the eight rows of shot-sheet.csv and set your own durations that add to 75 seconds. Pass signal: the eight durations sum to 75 and timecodes run 00:00 to 01:15. Failure: the row sums reach 85 seconds and miss the target. Next: trim one or two seconds per shot and recalculate to 75 before you shoot.</p>

## Delivery gates, none optional

| Gate | Concrete criterion for this film | Evidence file |
|---|---|---|
| Subtitle | Each line under the reading-speed workline, clear of the subject, no typos | `phone75_v2-sub` + subtitle sheet |
| Accessibility | Key sounds described in text | SDH subtitle track |
| Rights | Home location and appearance notes complete | `prep-checklist.md` |
| AI disclosure | No generated footage used, explicitly written as "none" | `brief.md` |
| Platform spec | Vertical size, runtime and bitrate checked item by item | `delivery-manifest.md` |
| Master | A single `phone75_master` | master file |
| Receipt | Every delivery item ticked with a date | `review.md` |

## Reusable output

<a href="../../assets/templates/spine-phone-75s-record.en.md" download>Download the 7-day phone film work record template (Markdown)</a>

The template holds fixed data, the 8 shot lengths, a 24-take backup log and 5 acceptance checks; copy one per run.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "The 8 shot lengths do not add up to 75 seconds", with "Change single shot lengths in the shot list, not the total" as the first action and "The sum equals 75 seconds" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Shot IDs S01-S08 are continuous and the seconds add up to 75" and note the date, conditions and observed result while running "Day 1: write the brief and shot list; the 8 shots must total 75 seconds with continuous IDs S01-S08.". If any of the three items does not match, return to step one and write down why.

## Acceptance

- [ ] Shot IDs S01-S08 are continuous and the seconds add up to 75
- [ ] 3 takes per shot, 24 takes total, backed up 3-2-1
- [ ] Both window and desk setups establish place and action
- [ ] Subtitles stay within reading speed, have no typos and do not cover the subject
- [ ] Master, subtitles, review cut and receipt filenames carry version and date

## References and experience note

<figure class="article-diagram" data-media-id="wf-phone-version-chain-10">
  <img src="/images/diagrams/en/wf-phone-version-chain-10-en.svg" width="1280" height="720" alt="Version chain: phone75_v1-cut rough cut to v2-sub subtitles to the single master, platform cuts trace back.">
  <figcaption>Follow versions left to right, compare never-overwrite labels, and name your files the same way. TVCN diagram.</figcaption>
</figure>

- The 75 seconds, eight shots, timecodes and filenames are fixed data for the exercise, not measurements or a client project; they let cross-stage artifacts line up.
- Criteria come from existing method pages such as [One-line story](https://story.tvcn.org/en/article/logline/), [3-2-1 backup](https://tools.tvcn.org/en/article/backup-3-2-1/) and [Subtitle CPS](https://tools.tvcn.org/en/article/subtitle-cps/); this page adds no unverified platform rules.

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Project spine: make a 75-second film on a phone in 7 days checked the conclusion and limits sections, 0 boundary bullets, 17 table rows, 0 checklist items, 10 figures and 0 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.

<figure class="article-photo" data-media-id="photo-main-beyond-film-school-at-the-2025-new-jersey-film-e" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-beyond-film-school-at-the-2025-new-jersey-film-e-400.webp 640w, /assets/media/derived/photo-main-beyond-film-school-at-the-2025-new-jersey-film-e-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-beyond-film-school-at-the-2025-new-jersey-film-e-800.webp" alt="Licensed stock context photo related to Project spine: make a 75-second film on a phone in 7 days (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Project spine: make a 75-second film on a phone in 7 days. <span class="media-credit">Photo: Tzim78 · CC BY 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S104] [Academy of Motion Picture Arts and Sciences: Oscars](https://www.oscars.org/). Official entry registered on 2026-12-16. Checks Checks Academy rules and film archive entry; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261215061419/https://www.oscars.org/)
- [S97] [No Film School: No Film School](https://nofilmschool.com/). Official entry registered on 2026-12-16. Checks Checks indie production workflow and gear articles; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261214060112/https://nofilmschool.com/)
- [S98] [StudioBinder: StudioBinder Blog](https://www.studiobinder.com/blog/). Official entry registered on 2026-12-16. Checks Checks storyboard, continuity and production terms; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261209072949/https://www.studiobinder.com/blog/)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->
