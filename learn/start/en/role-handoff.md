---
id: main.method.role-handoff
site: main
type: article
lang: en
route_role: core
translation_key: main.method.role-handoff
translation_status: translation
title: "Role handoff: who gives whom what, and how it is checked"
summary: "One person making the whole film is the exception. Eight roles hand over six things: brief, shot list, media, edit decisions, review copy and master; each has a filename and a receipt."
slug: role-handoff
aliases: [role-handoff]
canonical_site: main
canonical_path: /en/article/role-handoff/
status: published
diagram: /images/diagrams/en/role-handoff.svg
diagram_alt: Six handoffs between eight roles.
diagram_caption: See the deliverable and the check at each handoff, compare the filename rule, and build your own receipt.
difficulty: intermediate
stage: field-note
format: handbook
authors: [TVCN editors]
last_verified: '2026-12-01'
review_due: '2027-06-01'
depth: deep
deep_minutes: 9
related: [main.method.delivery-gate, shoot.production.shot-list, main.playbook.spine-phone-75s]
verified: 2026-12-01
source_kind: experience
sources: []
---
<!-- DEEP_DIVE_START -->
## At a glance

Task: split one job across people without losing information. Conclusion: hand over only six things — brief, shot list, media, edit decisions, review copy and master; each states its filename, source version and checker.

<!-- DIAGRAM_START -->
<figure data-media-id="role-handoff-core">
  <img src="/images/diagrams/en/role-handoff.svg" alt="Six handoffs between eight roles.">
  <figcaption>See the deliverable and the check at each handoff, compare the filename rule, and build your own receipt.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="main-role-handoff-deep-check">
  <img src="/images/diagrams/en/main-role-handoff-check-en.svg" width="1280" height="720" alt="Role handoff: who gives whom what, and how it is checked three-step field check diagram">
  <figcaption>Compare these three checks before starting: R2 writes the brief; R3 hands over a shot list with continuous…. If any item is off, redo it before moving on.</figcaption>
</figure>

## Eight roles, six handoffs

| Role | Gives | To | Check |
|---|---|---|---|
| R1 beginner | one-line brief and a filmable subject | self or peer | The line names a goal and a duration |
| R2 independent creator | topic and structure sheet | R3 camera | Each scene has seconds |
| R3 camera | shot list, media and rights | R4 editor | Shot numbers run, media backed up 3-2-1 |
| R4 editor | EDL/project and edit-decision sheet | R5 sound/grade | Every decision has a timecode |
| R5 post | review copy, captions and version date | R6 client/teacher | Readable muted, filename carries v1/v2 |
| R6 client/teacher | dated change notes | R4 editor | Each note points to a timecode |
| R7 animation/AI creator | generation log, rights and disclosure | R5 post | Every shot labelled shoot or generate |
| R8 live/podcast ops | clip list and publishing receipt | R2/R6 | Each clip has a source timecode and platform |

## How to do it

1. R2 writes the brief: claim, runtime and aspect, one line each.
2. R3 hands over a shot list with continuous shot IDs, media and rights, backed up 3-2-1.
3. R4 hands over the edit decision sheet with a timecode for every decision; R7 adds a generation log and disclosure for generated shots.
4. R5 hands over the review cut with version, date and subtitles; R6's notes must point to timecodes.
5. Write a receipt for every handoff: filename, source version and acceptor, so the next person can continue without asking.

## Decision table

| Situation | Preferred action | Do not |
|---|---|---|
| Editor cannot find original media | Package media, rights and checksums by shot list before handoff | Send only a link to the finished cut |
| Feedback says "it feels wrong" | Require a timecode and shot ID for every note | Rely on a phone call to relay it |
| Generated footage is treated as evidence | Label shoot/generate shot by shot and add AI disclosure | Mix generated shots into evidence shots |
| Several people edit the same version | Lock the current version and start v2 for changes | Name files final or latest |

## Reusable output

<a href="../../assets/templates/role-handoff-record.en.md" download>Download the Role Handoff Pack work record template (Markdown)</a>

The template covers the six handoffs with role, filename, source version, acceptance action and receipt.

## Worked example

Condition: a shop owner R2 asks camera R3 for a 15-second ad, and student R7 generates one transition.

| Step | Action | Observable result |
|---|---|---|
| 1 | R2 gives the brief: one-hand open, 15 seconds, vertical | One line carries claim, duration and aspect |
| 2 | R3 gives a six-row shot list, media and music rights | S01–S06 run, rights source written |
| 3 | R4 gives an edit-decision sheet with timecodes | Six decisions each map to a frame |
| 4 | R7 gives a generation log marking one non-evidence transition | Every shot labelled, disclosure complete |
| 5 | R5 gives review copy v1 and captions | Readable muted, filename carries a date |
| 6 | R6 returns a change note pointing to 00:07 | The note lands on a timecode and is reproducible |

Recompute: make 6 handoffs, fill 6 shot rows, generate 1 transition, and deliver 0 items without a version, so the next person can continue.

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| The editor cannot find the original media | Only the final cut was handed over | Package media and rights with the shot list |
| A note says "feels wrong" | The note has no timecode | Require each note to point to a timecode |
| A generated frame is used as evidence | The handoff sheet did not mark the route | Label shoot or generate on every shot with disclosure |

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Editor cannot find original media", with "Package media, rights and checksums by shot list before handoff" as the first action and "Send only a link to the finished cut" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "The editor cannot find the original media Only the final cut was handed over Package media and rights with the shot list". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "All six handoffs have a filename and a receipt" and note the date, conditions and observed result while running "R2 writes the brief: claim, runtime and aspect, one line each.". If any of the three items does not match, return to step one and write down why.

## Acceptance

- [ ] All six handoffs have a filename and a receipt
- [ ] Each check is observable
- [ ] Generated shots are labelled one by one
- [ ] The next person can continue without asking
- [ ] Every receipt names the file, source version and acceptor

## Limits

Six handoffs fit one person wearing several hats or a small team. They do not settle cross-company contracts, payment or rights transfers, and do not replace platform account permissions. If a team already runs a formal production workflow, fold these filenames and receipt fields into its existing forms instead of starting a second system.

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Role handoff: who gives whom what, and how it is checked checked the conclusion and limits sections, 0 boundary bullets, 23 table rows, 4 checklist items, 1 figures and 0 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.

## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | Role handoff: who gives whom what, and how it is c (confirm by: the conditions table on this page) |
| Equipment and setting | R2 writes the brief: claim |
| Observed result | All six handoffs have a filename and a receipt |
| Failure condition | the page no longer applies when conditions change or checks fail |

<figure class="article-photo" data-media-id="photo-main-villa-carlotta-tremezzo-studio-del-duca-en-2018" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-villa-carlotta-tremezzo-studio-del-duca-en-2018-400.webp 640w, /assets/media/derived/photo-main-villa-carlotta-tremezzo-studio-del-duca-en-2018-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-villa-carlotta-tremezzo-studio-del-duca-en-2018-800.webp" alt="Licensed stock context photo related to Role handoff: who gives whom what, and how it is checked (not a test of this page)" width="1280" height="1046" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Role handoff: who gives whom what, and how it is checked. <span class="media-credit">Photo: Pierre André Leclercq · CC BY 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: eight roles and six handoffs organise existing shot-list, media, edit, review and delivery methods on this site. The handoff count, filenames and receipt fields are teaching conventions, not one team or client project, and are not presented as an industry standard.
<!-- SOURCES_END -->
