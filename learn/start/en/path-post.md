---
id: main.path.path-post.en
site: main
type: path
lang: en
route_role: core
translation_key: main.path.path-post
translation_status: reviewed
translation_reviewed: 2026-11-28
title: Edit, Grade & Sound
summary: "Move post-production through seven gates: ingest, assembly, rough cut, sound, grade, QC and delivery. Each gate has an observable pass condition, downstream work waits, one master is locked, and platform versions derive from it."
slug: path-post
aliases:
- path-post
canonical_site: main
canonical_path: /en/article/path-post/
status: published
diagram: /images/diagrams/en/path-post.svg
diagram_alt: "Seven post-production gates run from ingest, assembly and rough cut through sound, grade, QC and delivery; an upstream failure returns to that gate instead of being hidden downstream."
diagram_caption: "Check whether structure is locked, whether sound and grade pass separately, and finally QC and the single master; return any failed step instead of adding more effects."
difficulty: intermediate
stage: field-note
format: learning-path
authors:
- TVCN Editorial
last_verified: '2026-11-28'
review_due: '2027-05-28'
depth: deep
deep_minutes: 9
sources: [S100, S101, S105]
related: [main.path.path-producing, main.path.path-story, context.history.16mm]
source_kind: sourced
test_context: "This page provides a reusable post-production gate workflow. The worked example is a teaching setup with no real project, client review or software-performance test."
known_failures: "Software versions, proxies, colour management, monitoring conditions and delivery specifications change operations and results. Passing the gates does not guarantee platform approval."
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="path-post-core">
  <img src="/images/diagrams/en/path-post.svg" width="1280" height="720" alt="Seven post-production gates run from ingest, assembly and rough cut through sound, grade, QC and delivery; an upstream failure returns to that gate instead of being hidden downstream.">
  <figcaption>Check whether structure is locked, whether sound and grade pass separately, and finally QC and the single master; return any failed step instead of adding more effects. Original TVCN explanatory diagram, not a location photograph.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="main-path-post-deep-check">
  <img src="/images/diagrams/en/main-path-post-check-en.svg" width="1280" height="720" alt="Edit, Grade &amp; Sound three-step field check diagram">
  <figcaption>Compare these three checks before starting: Ingest and verify; Assemble. If any item is off, redo it before moving on.</figcaption>
</figure>

## Task and answer

The task is to turn scattered media into a film with clear structure, intelligible sound, continuous colour and an acceptable delivery file. Post-production moves through seven gates: ingest, assembly, rough cut, sound, grade, QC and delivery. Each gate solves one class of problem. Do not polish before structure is locked, finalise the mix before sound passes, or declare the master complete before QC passes.

Keep one master. Platform, vertical, subtitle and review versions derive from it. Record a version and issue list at every gate. Return failures to the relevant step instead of hiding them with music, filters or louder playback.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Media list, production log and backup state | Camera media, production log, copy-verification record | Checking duration without matching file counts and verification |
| Target runtime, narrative task and audience | Project brief, script, client confirmation | Polishing individual shots before the target is agreed |
| Project format, frame rate and proxy settings | Capture specification, delivery requirements, software project settings | Treating proxy parameters as master parameters |
| Dialogue, ambience, music and rights | Audio files, asset library, licence documents | Filling the film with music before dialogue is clear |
| Colour pipeline and reference display | Grading project, monitoring settings, reference frame | Matching skin tones from memory on an uncalibrated screen |
| Delivery specification and viewing devices | Current platform documentation, event technical sheet, client requirements | Replacing target-device acceptance with a computer preview |
| Version owner and edit permissions | Project directory, collaboration agreement, release log | Allowing several people to overwrite the same master |

Use this for editors, sound designers, colourists, producers and individual creators. You should distinguish source media, proxies, sequence settings, audio tracks and masters. A team may add approvers, but should not remove checks for media integrity, structure, sound, colour and actual files.

## How to do it: how the path runs

1. Ingest and verify: create separate folders for source media, proxies, projects, audio, graphics, references and delivery. Preserve source filenames, then compare file counts, sizes and checksums with the copy tool or verification function. Keep sources read-only and retain at least two independent copies.
2. Assemble: place available material on the timeline by scene and shot number, checking every required shot against the production log. Mark preferred takes separately; this step answers whether coverage exists, not whether pacing works.
3. Rough-cut and lock structure: remove repetition and ineffective pauses so each shot adds information. Ask someone outside the project to restate who wants what, what resists them and how it ends. Do not enter fine cutting before structural feedback is resolved.
4. Build sound: repair dialogue clarity, continuity, noise and level first; add ambience and transitions next; place music last. If music masks dialogue, change the music or edit rather than pushing every track up.
5. Grade: match exposure, white balance and continuity before secondary work on skin, sky or product colour; apply style last. Keep corrected and styled versions, and do not use a LUT as a substitute for matching.
6. Run QC: check runtime, frame, dimensions, frame rate, codec, bitrate, colour, loudness, peaks, subtitles and filename against the specification sheet. Watch and listen through, recording each issue with timecode, device, symptom and owner.
7. Lock the master and deliver: re-export after repairs, reopen the file and retest the changed section plus its neighbours. Name one master, derive destination versions from it, and state the primary file, attachments, known limits and receipt route in the delivery notes.

The order matters: structural changes create extensive sound, grading and graphics rework, while file QC must inspect the final export rather than the timeline preview. Every gate leaves a version you can restore.

## Worked example

Conditions: this teaching setup is a 90-second product film with three scenes, nine usable shots and two dialogue passages needing cleanup. Delivery is 1080p25. The results demonstrate record format; they are not real media, audience testing or software-performance measurements.

| Step | Calculation or action | Result |
|---|---|---|
| 1 | Check nine media files and create two verified source copies plus a separate proxy folder | The list records file count, capacity, verification state and missing items; unverified items stay pending |
| 2 | Place nine shots by shot number without trimming, producing a 112-second assembly | All nine shots are present; every required production-log item has a timeline position |
| 3 | Remove 22 seconds of repeated demonstration and ineffective pauses; mark two information gaps | 112 − 22 = 90 seconds; the structural version reaches the target runtime |
| 4 | Clean two dialogue passages, add ambience at three transitions and place music only outside dialogue | Dialogue sections receive a separate checklist; actual listening determines music masking |
| 5 | Use one correctly exposed and balanced shot as reference, match every shot, then apply a unified style | Exposure, white balance and skin tone remain continuous between adjacent shots; corrected and styled versions are retained |
| 6 | Run eleven QC items on the exported file and log two subtitle-overflow issues by timecode | Every item is pass, fail or pending; failed items cannot enter delivery |
| 7 | Fix subtitles, re-export, replay adjacent sections, name one master and derive the website version | Master, website version, QC sheet and delivery notes share matching version numbers |

The decision is to derive the website version only after the master passes, rather than changing platform parameters inside the master. If the target becomes 60 seconds, reopen the structure gate and recheck sound and graphics. If dialogue cannot be repaired, record a pickup or rewrite the subtitles instead of masking it with music. If the platform requires 29.97 fps, confirm the conversion and inspect motion and lip sync.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 90, 108, 5, 1, 2, 112 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Media appears online but verification fails | Stop proxying and editing; copy and verify again | Restore from another independent copy | Compare file counts, sizes and checksums |
| Assembly is much too long | Mark repeated information and removable shots before rough-cutting | Confirm direction with a structure outline first | Write the new information supplied by each shot |
| Audience cannot state the character goal | Return to structure and add motivation or remove ineffective shots | Explain with subtitles while testing whether the images still work | Ask an outsider for a one-sentence goal and obstacle |
| Music masks dialogue | Lower, move or remove music and preserve dialogue priority | Shorten the music section or revise the edit | Listen on headphones and a small speaker |
| Skin tone looks right alone but jumps between shots | Return to primary correction and the reference frame | Apply secondary skin correction, then recheck exposure and white balance | Toggle adjacent shots and compare the reference frame |
| QC finds subtitle overflow | Change subtitle layout and re-export affected versions | Reduce the safe area or deliver sidecar subtitles | Play fully at the target interface dimensions |
| Platform version differs from the master | Preserve the master and derive again with a separate preset | Use a separate destination project with its source recorded | Compare actual master and derivative parameters |

## Where it goes wrong: failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Project shows online media but much of it goes offline on another computer | Only proxy paths were saved or media verification was skipped | Relink to verified sources and inspect both copies and the folder structure |
| Rough cut flows, but fine cutting makes the story harder to follow | Shots demonstrate technique without advancing the character goal | Write the new information for each shot and remove those that supply none |
| Assembly lacks a key reaction shot | Total duration was checked without a shot-by-shot production-log comparison | List required shots from the log, then add coverage or document an alternative |
| Dialogue is tiring, and raising the master makes everything noisy | Noise, peaks, inconsistent levels and music masking were treated as one volume problem | Repair dialogue in sections, then handle ambience and music before final mix level |
| Skin tone looks correct alone but jumps between shots | Individual beautification replaced matching against a shared reference | Return to primary correction and match exposure, white balance and reference frame |
| Timeline looks correct, but the export has black frames or shifted sound | QC inspected the timeline rather than the final file | Reopen the export, locate the timecode and inspect openings, endings, transitions and audio offsets |
| Every file is named final and a platform export overwrites the master | No naming rule or unique primary file exists | Restore the master, create increasing versions, separate output folders and a manifest |
| Revisions restart from an old version and old faults return | Changes never returned to the current master with an owner | Name one current version and record each change, owner and retest |

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Media appears online but verification fails", with "Stop proxying and editing; copy and verify again" as the first action and "Compare file counts, sizes and checksums" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Media list and production log correspond item by item; source copies pass verification, and proxies are separate." and note the date, conditions and observed result while running "Ingest and verify: create separate folders for source media, proxies, projects, audio, graphics, references and delivery. Preserve source filenames, then compare file counts, sizes and checksums with the copy tool or verification function. Keep sources read-only and retain at least two independent copies.". If any of the three items does not match, return to step one and write down why.

## Acceptance

- [ ] Media list and production log correspond item by item; source copies pass verification, and proxies are separate.
- [ ] Assembly contains every required shot, with preferred takes and missing items recorded.
- [ ] An outsider can state the character goal, obstacle and outcome, and structural feedback is resolved.
- [ ] Dialogue is intelligible without subtitles or music, with no sound vacuum or peaks at transitions.
- [ ] Adjacent shots have continuous exposure, white balance and skin tone; corrected and styled versions remain restorable.
- [ ] Every QC item is pass, fail or pending, and failures have timecodes and owners.
- [ ] Changed exports are reopened and retested with adjacent sections, not only replayed in the timeline.
- [ ] One master is named, all destination versions derive from it, and version numbers match the delivery notes.
- [ ] The final file has been played through on the target device and receipt confirmed.
- [ ] Limits, software versions, colour pipeline and known failures are recorded.

## Reusable output: deliverables

Download and duplicate the [seven-gate post-production and QC record template](../../../assets/templates/path-post-record.en.md). Keep one gate record per stage and add a retest after each change instead of overwriting the previous result.

| Gate | Current version | Passing evidence | Failure and timecode | Owner | Restore version |
|---|---|---|---|---|---|
| Teaching example: structure | roughcut_v03 | Target runtime 90 seconds; nine shots present | Two information gaps pending | Editor | assembly_v01 |
|  |  |  |  |  |  |

## Next step

After all seven gates pass, move to multi-destination delivery specifications and receipts. Changes to scope, crew or rights return to the producing workflow for an update; do not silently absorb them in the film.

## Limits

- No real project, client review, audience test, listening-environment measurement or software-performance test was performed for this page. Shot counts, durations and results are teaching assumptions.
- Proxies, project management, sound repair and colour management vary by software and version. Confirm current menus and hardware capabilities in their documentation.
- Audience restatement is a structure check, not a guarantee of communication performance. Loudness, peaks and subtitle safe areas require current delivery specifications.
- Passing the gates does not guarantee platform approval. Actual exported files, the target viewing chain and recipient confirmation govern acceptance.

<!-- INTENT_SCOPE -->

<!-- SOURCES_START -->
## Sources and method notes

- [S100] [American Film Institute: AFI](https://www.afi.com/). Official entry registered on 2026-12-16. Checks Checks film education programs and archive entry; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261212202513/https://www.afi.com/)
- [S101] [BFI: BFI Film Academy](https://www.bfi.org.uk/bfi-film-academy). Official entry registered on 2026-12-16. Checks Checks youth filmmaking programmes and pathways; it does not replace a field test, and current specs or terms on the official site prevail. · No public snapshot (checked 2026-12-16)
- [S105] [BAFTA: BAFTA](https://www.bafta.org/). Official entry registered on 2026-12-16. Checks Checks UK film and TV education programmes; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261213174135/https://www.bafta.org/)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->
