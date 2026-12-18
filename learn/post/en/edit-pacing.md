---
id: post.editing.edit-pacing.en
site: post
type: article
lang: en
route_role: core
translation_key: post.editing.edit-pacing
translation_status: reviewed
translation_reviewed: 2026-11-28
title: "Pacing Is Not Speed; It Is When They Want the Next Line"
summary: "Map each shot to a question, answer and new question, then remove repetition, cut on action and hold reactions; judge A/B versions with identical sound instead of chasing shorter average shots."
slug: edit-pacing
aliases: [edit-pacing]
canonical_site: post
canonical_path: /en/article/edit-pacing/
status: published
difficulty: beginner
stage: post
format: short-film
tools: [edit, sound]
authors: ["TVCN Post Desk"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/en/edit-pacing.svg
diagram_alt: "Pacing decision diagram: map questions, answers and new questions, remove repetition, cut on action, then hold purposeful reactions and compare identical sound versions."
diagram_caption: "Ask what each shot raises and answers before deciding to cut, hold or remove it; follow short-shot clusters with a reaction and keep sound identical in A/B versions. Original TVCN decision diagram, not an actual editing interface."
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
related: [post.editing.fine-cut, post.sound.foley, shoot.camera.composition]
depth: deep
deep_minutes: 8
sources:
- S34
- S60
- S30
test_context: "The example uses 25 fps non-drop-frame timecodes. All characters, shots and readings are fictional teaching assumptions; no client screening or on-machine rerun is claimed."
known_failures: "Check for proxy stutter, insufficient source handles, mismatched sound versions, and subtitle or music drift after ripple edits."
verified: 2026-11-28
content_type: practical-guide
---
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="edit-pacing-core">
  <img src="/images/diagrams/en/edit-pacing.svg" width="1280" height="720" alt="Pacing decision diagram: map questions, answers and new questions, remove repetition, cut on action, then hold purposeful reactions and compare identical sound versions.">
  <figcaption>Ask what each shot raises and answers before deciding to cut, hold or remove it; follow short-shot clusters with a reaction and keep sound identical in A/B versions. Original TVCN decision diagram, not an actual editing interface.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-dialogue-edit-core">
  <img src="/images/diagrams/en/deep-dialogue-edit.svg" width="1280" height="720" alt="Comparison diagram of Pacing Is Not Speed; It Is When They Want the Next Line and Dialogue Editing: Let the Pause Speak.">
  <figcaption>Compare <a href="https://post.tvcn.org/en/article/deep-dialogue-edit/">Dialogue Editing: Let the Pause Speak</a>: check whether Four beats of dialogue editing Structure diagram: follow the ord, then verify Map each shot to a question here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Task and answer

The pacing task is not to maximize cuts per minute. It is to make viewers ask a question when the story needs a question and give them time to understand when understanding is required. The practical order is to map each shot to a question and answer, remove repeated information, cut on visible action, then hold the reactions that need processing time. Average shot length describes the result; it is not an acceptance standard.

The 40-second to 31-second example below is fictional teaching material for deletion, reaction timing and timecode arithmetic. It is not a client case and no audience test is claimed.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Each scene can be stated as one main question | Script, shot plan, edit brief or director's note | Replacing a specific question with "bad pacing", then accelerating every shot |
| Visible action has a beginning, change and result | Frame-by-frame playback of source clips | Expecting effects transitions to create action that was never photographed |
| Key shots have enough source handles | Media before and after the selected in and out points | Cutting off an action start or reaction end to hit an average duration |
| Frame rate and start timecode are recorded | Sequence settings and project specification | Copying 25 fps frame counts into a 24 fps or 29.97 fps sequence |
| Both A/B versions use the same sound | Dialogue, ambience, temporary music and volume version log | Adding drums to one version and mistaking stimulation for better pacing |
| This round is limited to pacing | Agreement with the lead editor | Changing structure, grade and subtitles together, making causes impossible to isolate |

Use this after causality is clear in narrative shorts, interviews and product films. If the goal or scene causality still fails, return to the rough cut. If the action is missing from the footage, replace it or request a pickup; shorter shots cannot supply absent action.

## How to do it

1. Watch once with narration and temporary music muted. Mark every moment where you want to skip, rewind or ask why a character acts. Record only the timecode and missing information before changing cuts.
2. Write one "question—answer—new question" line per shot. For example: "Where are the keys—the pocket is empty—were they left in the kitchen". Shots with no new information enter the repetition bin.
3. Remove repeated explanation and empty waiting first. Keep shots that carry causality, screen direction or a character choice; watch the full sequence afterward to confirm action still connects.
4. Find the frame where visible action changes. Prioritize contact with a prop, an eye turn, a weight shift, a footfall or recognition. A drumbeat is not automatically a cut point.
5. Hold reactions that carry recognition or emotional change. After short-shot clusters, ask whether viewers have understood; hold when they need processing time and cut when they do not. Do not replace judgement with a fixed duration.
6. Build A/B versions that change only cut points or duration. Lock the same dialogue, ambience, music and volume; play both in sequence and record which version makes the next question arrive earlier.
7. Accept through retelling and action completion. Ask a viewer to name each scene's main question and answer; inspect frames for complete action, dialogue collisions and music masking essential ambience.
8. Record every decision. Log version, shot, source in and out, timeline in and out, duration change, question answered and verification result; recheck subtitles, music and dialogue after ripple edits.

Information precedes cut points, and cut points precede music, because sound changes the meaning of a pause. Choosing cuts from drumbeats first lets the score substitute for pacing; the problem returns when the music is removed.

## Worked example: a 40-second rainy-night key search becomes 31 seconds

Conditions: a fictional scene at 25 fps non-drop-frame starting at 00:00:00:00 with 6 shots; V0 is a sequential assembly and S04 has 3 unused seconds of handle. Arithmetic: 40−2−3−6+3−1=31 seconds.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | S01 corridor: trim the waiting tail from 6 to 4 seconds | Space is established with 1 wait removed |
| 2 | S02 empty pocket: trim 8 to 5 seconds as the hand leaves | 1 answer completes with 0 repeated searching |
| 3 | S03 another empty pocket at 6 seconds: delete the repeated shot | 0 seconds kept and 0 new information lost |
| 4 | S04: use 3 seconds of handle to extend 7 to 10 seconds | 1 recognition space restored instead of cutting S04 further |
| 5 | S05 footprints 7 seconds and S06 door handle trimmed from 6 to 5 | 4+5+10+7+5=31 seconds matching the arithmetic |
| 6 | Make A/B versions changing only cut points with the sound version locked | 1 record states which version reveals the next question sooner |

Failure contrast: if step 4 also shortens S04 to chase an average duration, viewers cannot read the cue. Restore 10 seconds of recognition space and trim S01 instead; do not cut by a fixed number of seconds.
Final decision: 31 seconds total, S03 removed, 1 recognition space in S04 and identical sound in A/B; after locking, check 0 subtitle or dialogue drift.

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Two shots repeat the same information | Delete the weaker shot and watch in full | Move the stronger shot to a reaction position | Cover the candidate; action and the question remain clear |
| Action completes only after the cut | Move the cut to contact, turn or weight shift | Keep the action's first half and connect its result in the next shot | Inspect frames for both action start and result |
| Short shots make the reaction unreadable | Extend the reaction that carries understanding | Shorten an earlier repeated shot to make room | A viewer can explain why the character changes action |
| A long shot adds no information | Find repeated explanation, waiting or decoration | Reorder for causality rather than accelerating | Mark information-change frames; recut if none exist |
| Picture works only with driving drums | Make a music-free version and recut on action | Keep one musically motivated accent | The muted version still completes question and answer |
| Subtitles or music drift after editing | Return to the pre-edit version and disable unnecessary links | Realign and log the offset | Check dialogue boundaries, subtitles and music cues individually |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Every shot is short but the film still drags | Repetition and explanation remain while informative shots are fragmented | Relabel shots by new information, remove repetition, then address length |
| An action appears incomplete | The cut follows completion, or insufficient handles were forced into a duration target | Restore the action start and move the cut to a visible change frame |
| A long reaction feels dull | Nothing changes in the reaction; the actor is merely static | Find an eye, breath or prop change; shorten or replace the reaction if none exists |
| A short-shot cluster causes dizziness | Consecutive cuts leave no time for geography or relationships | Hold one orienting reaction after three to five shorts, then retell the scene |
| The new version feels exciting but falls apart muted | A/B versions use different music, volume or ambience | Match sound versions and repeat the picture-only comparison |
| Dialogue and subtitles drift after ripple deletion | Linked clips moved and the change record was not updated | Rebuild from the locked version or realign, checking source timecodes |
| Every drumbeat has a cut but the story does not advance | Musical rhythm replaced character causality | Remove music temporarily and restore question, answer and new question |

## Acceptance checklist

- [ ] Each scene has one main question, and every retained shot adds information.
- [ ] Repeated explanation and empty waiting are gone while goal and outcome remain complete.
- [ ] Key cuts land on visible action or information changes without amputating action.
- [ ] Short-shot clusters include a purposeful orienting reaction rather than a fixed-duration rule.
- [ ] Action and causality remain clear without narration or temporary music.
- [ ] A/B dialogue, ambience, music and volume are identical.
- [ ] Timecodes, duration changes and reasons are auditable, with no drift after ripple edits.
- [ ] A viewer can retell the main question and answer, and open issues identify exact shots.

## Reusable output

The record template separates pacing judgement into a question chain, shot durations, action cut points, reaction purposes and A/B results. Change one variable per round so a review can explain why a long shot deserves to remain.

<a href="../../../assets/templates/edit-pacing-record.en.md" download>Download the pacing question-chain and cut-point record template (Markdown)</a>

## Boundary

- The 25 fps timecodes serve this example only. Recalculate for 23.976, 24, 29.97 and drop-frame sequences instead of copying frame counts.
- "One reaction after three to five short shots" is a diagnostic starting point, not a universal law. Action density, information, comic pauses and viewing devices change the treatment.
- This page does not replace rough cutting, sound design, mixing or subtitles. Missing motivation or geography must be repaired in structure or footage, not hidden by faster cuts.
- The example claims no client screening, retention improvement or on-machine rerun. Thirty-one seconds demonstrates arithmetic for the given fictional footage, not a target for every film.
- Official software documentation supports timeline, trimming and playback terminology, not the claim that these pacing rules necessarily improve a film.

<p>For the cluster-level fine-cut judgement, read <a href="https://post.tvcn.org/en/article/fine-cut/">Fine Cut: Remove the Rough Edges</a>, then return here for pacing.</p>
<!-- INTENT_SCOPE -->

## Go deeper: for people already shooting

### Three passes, not one impression

The first pass covers information: mark what each shot asks and answers. The second covers action: inspect frames for contact, turns, footfalls and recognition. The third covers sound: note how dialogue, ambience and music change the meaning of pauses. Record the passes separately before combining changes so several variables do not move at once.

### Five-minute drill: make two versions of one sequence

Take thirty seconds of footage. Cut a baseline at natural shot endings, duplicate it, then change only one action cut or one reaction duration. Use identical sound in both versions and play them consecutively. Write one sentence for each version explaining when the viewer learns the next step. If no information difference can be identified, the change is preference rather than evidence for a pacing conclusion.



<figure class="article-photo" data-media-id="photo-post-film-editing-workstation" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-film-editing-workstation-400.webp 640w, /assets/media/derived/photo-post-film-editing-workstation-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-film-editing-workstation-800.webp" alt="Licensed stock context photo related to Pacing Is Not Speed; It Is When They Want the Next Line (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Pacing Is Not Speed; It Is When They Want the Next Line. <span class="media-credit">Photo: Marcel Oosterwijk · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-mehdi-soltani-studio-padan-audiobook-record-2023" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-mehdi-soltani-studio-padan-audiobook-record-2023-400.webp 640w, /assets/media/derived/photo-post-mehdi-soltani-studio-padan-audiobook-record-2023-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-mehdi-soltani-studio-padan-audiobook-record-2023-800.webp" alt="Licensed stock context photo related to Pacing Is Not Speed; It Is When They Want the Next Line (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Pacing Is Not Speed; It Is When They Want the Next Line. <span class="media-credit">Photo: Padan Art Group · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
Read [Privacy and Blurring: When It Is Required](https://context.tvcn.org/en/article/privacy-blur/) upstream, [Log Footage: Shoot for the Grade](https://shoot.tvcn.org/en/article/log-footage/) downstream and [Parallel Editing: When Do Two Lines Meet?](https://post.tvcn.org/en/article/parallel-editing/) sideways.

## Sources and further reading

- [S34] [Adobe: Premiere Pro user guide](https://helpx.adobe.com/premiere-pro/user-guide.html) — Accessed 2026-11-28. Used to check timeline, sequence, trimming and playback terminology; not used to prove shot-removal rules, reaction durations or example outcomes. · [Archived snapshot](https://web.archive.org/web/20250821095308/https://helpx.adobe.com/premiere-pro/user-guide.html)
- [S60] [Apple: Final Cut Pro user guide](https://support.apple.com/guide/final-cut-pro/welcome/mac) — Accessed 2026-11-28. Used to check project timeline and editing entry points; linked-clip and proxy behavior still require version-specific review. · [Archived snapshot](https://web.archive.org/web/20261013053118/https://support.apple.com/guide/final-cut-pro/welcome/mac)
- [S30] [DaVinci Resolve: official documentation](https://www.blackmagicdesign.com/products/davinciresolve) — Accessed 2026-11-28. Used to check edit-page, proxy and timeline terminology; software feature descriptions are not evidence of audience response. · [Archived snapshot](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)

<!-- SOURCES_END -->

