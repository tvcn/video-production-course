---
id: shoot.production.slate-continuity.en
site: shoot
type: article
lang: en
route_role: core
translation_key: shoot.production.slate-continuity
translation_status: reviewed
translation_reviewed: 2026-11-28
title: "Slate and Continuity: Make Every Take Traceable for the Edit"
summary: "Keep scene, shoot day, shot, setup, take, match status and changes in one record chain. Compare references and action boundaries, then write preferred ranges and changes back to the media handoff before wrap."
slug: slate-continuity
aliases: [continuity, script supervisor, slate]
canonical_site: shoot
canonical_path: /en/article/slate-continuity/
status: published
difficulty: intermediate
stage: shoot
format: workflow
tools: [camera, edit]
authors: ["TVCN Shoot Desk"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/en/slate-continuity.svg
diagram_alt: "Continuity record chain: scene and shoot day connect shot, setup and take; references and action boundaries lead to preferred ranges and change write-back"
diagram_caption: "The record covers more than the slate: match status, preferred action and destination of every change. Original TVCN diagram, not a filmed setup."
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
depth: deep
deep_minutes: 9
sources: [S127, S151, S97, S116]
related: [shoot.production.shot-list, shoot.art.prop-continuity, post.editing.fine-cut]
test_context: "Record-flow review on 2026-11-28: a teaching record with one scene across two shoot days, two setups and three takes was used to check numbering, action boundaries, preferred ranges and write-back. Scene, dates, files and states are fictional teaching assumptions; no camera, editing software or live set was tested."
known_failures: "Known failures: duplicate take numbers; \"same as before\" survives a new shoot day; files are not logged; references have no version; changes do not reach camera, wardrobe, props and editorial; preferred entries lack action ranges; records are reconstructed from memory; mirroring, frame or timecode bases differ."
verified: 2026-11-28
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="slate-continuity-core">
  <img src="/images/diagrams/en/slate-continuity.svg" width="1280" height="720" alt="Continuity record chain: scene and shoot day connect shot, setup and take; references and action boundaries lead to preferred ranges and change write-back">
  <figcaption>Look at the top identity chain: scene and shoot day determine the unique shot, setup and take, while card and file identifiers form a separate index that must correspond. The three lower checks are reference state, action before entry and action after exit; use them to mark matchable, pickup required or alternate only, then write every wardrobe, prop and lighting change back. Original TVCN teaching diagram, not a location photograph.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="shoot-slate-continuity-deep-check">
  <img src="/images/diagrams/en/shoot-slate-continuity-check-en.svg" width="1280" height="720" alt="Slate and Continuity: Make Every Take Traceable for the Edit three-step field check diagram">
  <figcaption>Compare these three checks before starting: Agree numbering before the first take; Capture references at every setup. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

The slate gives a clip a unique name; continuity gives that name a verifiable state. The minimum chain is "scene → shoot day → shot → setup → take → file/card → match status → preferred action range → change destination."

After every take, do more than write "OK": compare action before and after the cut, wardrobe and props, name what it can match, identify the best passage and state what changed. Write changes back to camera, art, wardrobe, makeup and editorial. A correct slate tomorrow cannot recover yesterday's unrecorded cup or cuff.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Scene, shot and setup have unique IDs | Storyboard, schedule, supervisor log | One shot ID repeats across days without a date |
| Camera filenames and card IDs are readable | Camera media info, card label | Take is logged without file or card |
| Action has defined pre-entry and post-exit states | Rehearsal, script, adjacent shots | Only the middle action is captured |
| Wardrobe, props and makeup have references | Continuity stills, state notes | "Same as before" is the only note |
| Lighting, camera position and frame are logged | Lighting plot, camera report | Lens or frame changes without a setup revision |
| The supervisor can review and mark ranges | Monitor, clip timecode | "Best take" is written from memory |
| Changes reach all affected departments | Handoff channel, call-sheet update | A prop change reaches camera only |
| Media reconciliation happens before wrap | DIT/camera and editorial handoff | Files and versions are guessed the next day |

Use it for drama, interviews, commercials and multi-camera continuity. Numbering, clocks and media names must follow an agreed production convention. It does not replace data verification, backup workflow, editing-software instruction or jurisdiction-specific role definitions.

## How to do it

1. Agree numbering before the first take: script scene IDs, storyboard shot IDs, setup increments for camera or lighting versions, and takes starting at 1. Put the rule on the day's log cover.
2. Capture references at every setup: full figure, key prop, wardrobe detail, background placement and light direction. Name files with scene, shoot day, shot and setup.
3. Write the match boundary: where the person was, where their hands were, what they said and the prop state at the previous cut; then define this take's first action. Rehearse unclear boundaries before rolling.
4. Slate and call the required information. Confirm slate, log and camera display agree. Identify multi-camera units as A/B/C, not "the main one."
5. Hold before and after the action. Do not begin the moment the camera rolls; keep the final state until continuity confirms. Handles give editorial options but cannot repair a mismatch.
6. During playback, compare pre-entry, action and post-exit. Log the preferred action range, matching candidate, problem and pickup need; "felt good" is not an observation.
7. When wardrobe, props, makeup, lighting, camera position or frame changes, pause, confirm the new version and update references before the next take. Send the change to affected departments.
8. Before wrap, reconcile the log against media: shot/setup/take, card, filename, preferred range, match status and changes. Hand it to camera/DIT and editorial with unresolved items intact.

### Scene, Shoot Day and Take Are Three Identity Layers

One scene may return on another day under different weather, wardrobe or light. Shoot day must appear in reference, file and handoff indexes so "scene 2, shot 3" cannot collide across folders. Takes increment within a setup; resets and card changes receive explicit notes.

### Boundaries Decide Whether It Cuts

Viewers notice discontinuity in action and state, not only in an isolated object. Log the previous cut's last stable state and this take's first stable state to judge cup, eyeline, footwork or line continuity. Handles offer editorial choices but do not substitute for correct matching.

## Worked example

Conditions: this is a teaching setup, not a live-set measurement. Fictional scene S2, shot M3, spans shoot days 2026-11-28 and 2026-11-29. Setup A is the two-shot dialogue master; setup B is the reverse. Lin Xia holds a half-full cup in her right hand and wears a blue coat with the second button open. Camera A files are on CARD003.

| Step | Calculation or action | Result |
|---|---|---|
| 1 | S2 / D1 / M3 / A / T01, file C003_1128_001 | A unique index is created; card is logged separately |
| 2 | Before entry: Lin holds cup in right hand and Chen watches door; after exit: she puts cup down and he turns | Pre- and post-action states are checkable |
| 3 | T01 preferred range: "turn after watching door until before cup touches table"; cuff looks wetter than reference | Candidate is usable but the change needs write-back |
| 4 | Keep wet cuff, update reference REF_S2_D1_M3_A_v02 and notify wardrobe, makeup, camera and editorial | Change enters the same version chain |
| 5 | S2 / D1 / M3 / A / T02, file C003_1128_002; same boundaries and cup height | Marked as a match candidate with T01 |
| 6 | S2 / D1 / M3 / B / T01, file C003_1128_003; right hand is hidden by table | Mark "hand unseen; cup continuity cannot be proved by this take alone" |
| 7 | D2 pickup S2 / M3 / B / T02, file C004_1129_001; coat button is fastened | State conflict: restore second button open before continuing |
| 8 | After correction, D2 / B / T03, reference v03, boundary check and playback with D1 / B / T01 | Mark matchable; handoff names cross-day and card links |

Handoff keeps D1/A/T02 as the primary candidate and D2/B/T03 as the reverse candidate, both sharing wet cuff and half-full cup. T01's cuff discovery is not a reason to discard it; it is a version change that must be written back. If the director chooses a dry-cuff version, every related shot needs a matching pickup or reshoot.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 2026, 11, 28, 2026, 11, 29 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Take numbers repeat | Pause and reconcile camera with log | Continue from last confirmed number with a note | Slate, log and file display agree |
| Wardrobe differs on a new day | Restore previous reference or approve a new version | Keep the change and mark no direct match | Stills and playback agree |
| A key hand is hidden | Capture an angle where it is visible | Bridge with dialogue or sound and mark the limit | A test edit does not expose a jump |
| Slate is right but filename differs | Build a mapping from camera media list | Pause, reread card and reset the next take | Log, card and file correspond one to one |
| Action boundaries are unclear | Rehearse and capture full boundaries | Shoot an insert for the missing action | Pre- and post-entry states can be named |
| A change affects several departments | Agree one version before continuing | Shoot distinct versions with clear labels | Every department holds the same update |
| A file is missing before wrap | Check card and verified backup immediately | Mark missing and schedule a pickup | Handoff has no unexplained gap |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Editorial cannot find the "best take" | Only take number was logged, without preferred range | Review, add start/end points and update the handoff index |
| The cup changes from full to half | Fill state had no cross-take measure or mark | Capture a level reference and check it every take |
| Coat buttons differ across days | "Same as before" did not name a day-specific version | Log date, reference file and button state |
| Two camera files share a name | Only filename was used, without camera and card | Build a scene/setup/take/camera/file mapping |
| Light direction will not match | Lamp changes were not treated as a setup version | Recapture references, update plot and write back |
| Middle action matches but boundaries jump | Only the performance middle was checked | Capture a complete take with both boundaries |
| A change is known but never reaches editorial | It stayed in a personal note without handoff | Confirm recipients and archive versions before wrap |

## Acceptance checklist

- [ ] Scene, shoot day, shot, setup, take and camera form a unique identity chain.
- [ ] Card IDs and filenames correspond to the log without collisions or gaps.
- [ ] Every setup has versioned person, prop, wardrobe, background and light references.
- [ ] Priority clips are checked before entry, during action and after exit.
- [ ] Preferred entries name concrete action ranges, not just "best" or "OK."
- [ ] Every take identifies match candidates, limits, pickup needs or alternate-only use.
- [ ] Every change is written back to camera, art, wardrobe, makeup and editorial recipients.
- [ ] Media reconciliation and unresolved-item handoff are complete before wrap.

## Reusable output

Download the [slate and continuity record](../../../assets/templates/slate-continuity-record.en.md), append a reference index to every setup and log preferred ranges and match status for every take. The change table requires recipients and write-back time.

## Limits

- Every ID, date, character, filename and state here is a teaching assumption, not a camera, editing-software or live-set test.
- Continuity notes cannot repair a mismatch after capture; pause and restore the state or approve a clearly separated version.
- Three-second handles are a practical starting point, not a universal rule for every action, interview or safety requirement; longer actions need more room.
- Final acceptance uses original media, boundary playback, department acknowledgement and a test edit; this page does not replace backup verification or formal role rules.

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Slate and Continuity: Make Every Take Traceable for the Edit checked the conclusion and limits sections, 0 boundary bullets, 38 table rows, 8 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.



<figure class="article-photo" data-media-id="photo-shoot-deadpool-vancouver-film-set-15" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-deadpool-vancouver-film-set-15-400.webp 640w, /assets/media/derived/photo-shoot-deadpool-vancouver-film-set-15-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-deadpool-vancouver-film-set-15-800.webp" alt="Licensed stock context photo related to Slate and Continuity: Make Every Take Traceable for the Edit (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Slate and Continuity: Make Every Take Traceable for the Edit. <span class="media-credit">Photo: Roland Tanglao · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-studio-lighting-equipment-wmde-img-3265-edit" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-studio-lighting-equipment-wmde-img-3265-edit-400.webp 640w, /assets/media/derived/photo-shoot-studio-lighting-equipment-wmde-img-3265-edit-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-studio-lighting-equipment-wmde-img-3265-edit-800.webp" alt="Licensed stock context photo related to Slate and Continuity: Make Every Take Traceable for the Edit (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Slate and Continuity: Make Every Take Traceable for the Edit. <span class="media-credit">Photo: Christoph Braun · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S127] [Tiffen: Tiffen](https://www.tiffen.com/). Official entry registered on 2026-12-16. Checks Checks photographic filter types and factors; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S151] [BBC Academy: BBC Academy](https://www.bbc.co.uk/academy/en). Official entry registered on 2026-12-16. Checks Checks broadcast production and editorial training; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261124025122/https://www.bbc.co.uk/academy/en)
- [S97] [No Film School: No Film School](https://nofilmschool.com/). Official entry registered on 2026-12-16. Checks Checks indie production workflow and gear articles; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261214060112/https://nofilmschool.com/)
- [S116] [EASA: Drones](https://www.easa.europa.eu/en/domains/civil-drones). Official entry registered on 2026-12-16. Checks Checks EU open-category drone limits; it does not replace a field test, and current specs or terms on the official site prevail. · No public snapshot (checked 2026-12-16)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->
