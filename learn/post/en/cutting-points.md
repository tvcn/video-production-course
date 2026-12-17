---
id: post.editing.cutting-points.en
site: post
type: article
lang: en
route_role: core
translation_key: post.editing.cutting-points
translation_status: reviewed
translation_reviewed: 2026-11-28
title: "Cut Points: Hand Off Information, Action, Eye Line and Sound"
summary: "Deliver the new information first, then seek an action, eye-line or sound handoff. If none carries the cut, keep or replace the shot instead of forcing a frame rule."
slug: cutting-points
aliases: [cutting-points, cut points, edit point, J-cut, L-cut]
canonical_site: post
canonical_path: /en/article/cutting-points/
status: published
difficulty: intermediate
stage: post
format: workflow
tools: [edit]
authors: ["TVCN Post Desk"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/en/cutting-points.svg
diagram_alt: "Cut-point decision flow: confirm the incoming shot's information, try action, eye line and sound in turn, then play through and record the decision."
diagram_caption: "Check what the incoming shot adds, then look for an action, eye-line or sound handoff. If none works, keep the current cut and revisit the footage."
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
depth: deep
deep_minutes: 9
sources: [S106, S99, S108]
related: [post.editing.fine-cut, post.editing.sound-bridge, shoot.camera.composition]
test_context: "Checked against the decision table, timecode arithmetic and observable acceptance actions. The worked example is a fictional 12-second, 24 fps sequence; no audience test, software rerun or universal cut rule is claimed."
known_failures: "Check deliberately for information lost while chasing motion, eye-line direction treated as the only spatial clue, clipped word endings on J/L-cuts, repeated or speed-changing action, music hiding unsupported cuts, and single-frame review without context."
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="cutting-points-core">
  <img src="/images/diagrams/en/cutting-points.svg" width="1280" height="720" alt="Cut-point decision flow: confirm the incoming shot's information, try action, eye line and sound in turn, then play through and record the decision.">
  <figcaption>Check what the incoming shot adds, then look for an action, eye-line or sound handoff. If none works, keep the current cut and revisit the footage. Original TVCN decision diagram, not a measured timeline.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-cutting-points-deep-check">
  <img src="/images/diagrams/en/post-cutting-points-check-en.svg" width="1280" height="720" alt="Cut Points: Hand Off Information, Action, Eye Line and Sound three-step field check diagram">
  <figcaption>Compare these three checks before starting: Mark information changes; Name the baseline. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

A cut works first because the incoming shot tells the viewer something the outgoing shot did not—not because a hand happens to be halfway through a move. Write down that new information, then test action, eye line and sound as possible handoffs. One clear carrier is enough; the others only need to avoid conflict. If none carries the cut, keep it or change the footage rather than hiding the problem with a transition or music.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Reference picture plays continuously | Sequence version, duration and cut list | Comparing two still frames without their context |
| Incoming shot has a clear information job | One sentence: "The viewer now knows…" | Changing shots only because they look nicer |
| Action has readable direction and speed | Play the full move; mark acceleration, pause and contact | Cutting every move at its midpoint |
| Gaze target and reaction are readable | Eyes, head direction and reverse-shot composition | Treating screen left/right as the only spatial evidence |
| Continuous sound is available | Source handles, shared room tone and bridge range | Trimming a word ending or breath to fit the sound |
| Frame rate and timecode mode are known | Sequence settings and delivery brief | Mixing 24/25/30 fps or confusing drop-frame with dropped pictures |
| One variable can be compared | Save a version with cut points and the changed variable | Moving the cut, retiming and adding music at once |

Use this on narrative, interview and dialogue sequences that already have a rough structure. First unify the reference picture and give each shot one information job. If the overall order is wrong, return to the rough cut instead of polishing the seams.

## How to do it

1. Mark information changes. State what each shot reveals about a person, goal, obstacle or result. Flag repetitive reactions and unchanging action as possible trims, but do not delete them yet.
2. Name the baseline. Record the sequence version, outgoing and incoming points, and sound version. Save an untouched reference so every comparison can return to the same state.
3. Try the leanest information cut. Compare positions just before, at and just after the new information appears. Avoid revealing the result early or delaying information already understood.
4. Test action next. Look for contact, acceleration, a turn or a weight shift; continue the same move in the incoming shot without replaying it. With no readable direction, do not assume the midpoint is safest.
5. Test eye line. Identify who is looking, at what, and who reacts; compare look–target–reaction orders. Direction and axis are spatial clues alongside blocking, composition and dialogue, not absolute rules.
6. Test sound last. Use a J-cut to establish the next space early or an L-cut to let the previous space ring out. Keep word endings and breaths intact, and prevent room tone from dropping to zero at the picture cut.
7. Compare one variable. Move only this cut or replace only the incoming shot—do not add retiming, music and transitions. Play from about two seconds before to two seconds after the seam.
8. Record and review. Note the carrier, exact frame, information sacrificed and any sound still needed. Watch once at normal speed, once muted and once audio-only before moving on.

Information comes first because a seamless cut can still be incomprehensible. Action, eye line and sound are handoff tools, not three boxes that must all be checked. Choose one primary carrier and make sure the others do not contradict it.

## Worked example: a 12-second doorway exchange

Conditions: fictional sequence, 12 seconds, 24 fps non-drop, starting at 00:00:00:00. A looks toward the doorway from frame right; B enters from frame left. Both shots have handles and B's line has complete source handles. Frame positions and playback lengths are teaching assumptions, not universal editing standards.

| Step | Calculation or action | Result |
|---|---|---|
| 1 | 12 seconds × 24 fps = 288 frames; list three candidates: A notices the door, B crosses it, B speaks | New information arrives as "someone comes," "enters the space," then "intention" |
| 2 | Original cut is frame 168: 168 ÷ 24 = 7.00 seconds; the discovery has not arrived | Do not keep it merely because the action is near its midpoint |
| 3 | Information candidate is frame 156: 156 ÷ 24 = 6.50 seconds; A's eyes have just started turning | Reveals awareness without giving away B's full reaction |
| 4 | Compare action candidates at frames 156, 162 and 168; at 162 B has crossed without repeating a step | Frame 162 becomes the action candidate; check speed through the seam |
| 5 | Confirm gaze target, entry direction and character positions together, not screen direction alone | Eye line supports the information handoff with no spatial contradiction |
| 6 | Bring B's "It's me" in 8 frames early: 8 ÷ 24 ≈ 0.33 seconds; retain the natural inhale | J-cut candidate preserves the whole line without a music cover |
| 7 | Play frames 138–186: 48 frames = 2.00 seconds; compare muted and audio-only versions | Choose awareness first, then the complete line, with no repeated action |
| 8 | Record picture cut at 156, sound in at 148 and the reason; return to baseline and replay | Create a reviewable cut card rather than "it feels smooth" |

The final choice cuts picture at frame 156 and starts sound at frame 148: it establishes that someone has arrived before action and eye line complete the handoff. If the early line reveals the key result, remove the J-cut. If the threshold action cannot continue, hold A's reaction and find another usable shot of B.

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Incoming shot adds no information | Remove or replace it | Extend the outgoing reaction or pause | Play two seconds either side and name what is newly known |
| Action is smooth but reveals too much | Move the cut to the right information beat | Hold the outgoing shot longer | Compare when the result becomes known, not just motion |
| The same action plays twice | Enter after the incoming action has progressed | Use a reaction or sound handoff | Check whether contact, turn or step repeats |
| Gaze target is unclear | Add a target or extend the look | Use dialogue, sound or blocking | Muted playback still identifies who looks at what |
| Screen directions reverse but space reads | Check positions and dialogue before reversing | Reorder shots or add a neutral view | Combine eyes, head and blocking rather than one cue |
| Sound bridge works but picture jumps | Rebuild the picture information/action carrier | Shorten the bridge or use an L-cut | Muted picture works before sound returns |
| No carrier works | Keep the current cut and mark the missing material | Replace the shot or record a reaction | Log the gap; do not cover it with music or a flashy transition |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Smooth cut, unclear new scene | Motion or visual match wins over information | Write the information job and move the cut to its arrival |
| The same hand reaches twice | Both shots repeat the same action | Enter later in the incoming action or use a reaction |
| A character appears to teleport | Screen-direction reversal ignored blocking and motion | Check axis, position and travel; add a neutral shot if needed |
| Sound bridge swallows the first word | Sound in-point leaves no word or breath handle | Restore source handles, move the J-cut later and listen word by word |
| The room goes silent at the cut | Room tone stops or changes source | Use matched continuous tone and check crossfades |
| Every seam needs music | Neither picture nor sound carries the handoff | Rebuild muted, then treat music as the final emotional layer |
| Wrong seconds at 24 fps | Arithmetic used another frame rate | Recalculate from sequence settings and label drop/non-drop |

## Acceptance checklist

- [ ] Every cut states the incoming shot's new information and the before/after causality remains clear.
- [ ] The chosen action, eye-line or sound carrier is identifiable within two seconds of the seam.
- [ ] Action does not repeat contact, turns or steps or jump noticeably in speed.
- [ ] Eye line checks target, reaction, blocking and axis—not screen left/right alone.
- [ ] J/L-cuts preserve word starts, endings and breaths; room tone does not abruptly reach zero.
- [ ] Muted playback still communicates the picture information; audio-only playback keeps the order understandable.
- [ ] Each comparison changes one variable; baseline versions and problem timecodes are saved.
- [ ] Unsupported cuts are kept, replaced or marked for pickup, not hidden with music or transitions.

## Reusable output

Download the cut-point decision record. Copy one row per seam to capture the information job, four types of evidence, exact frames, single-variable comparison and final decision.

<a href="../../../assets/templates/cutting-points-record.en.md" download>Download the Cut-Point Decision Record (Markdown)</a>

> Intent split: this page handles how an individual cut hands off information, action, eye line and sound. Start with <a href="https://post.tvcn.org/en/article/fine-cut/">Fine Cut: Remove the Rough Edges</a> for the cluster-level judgement, then return here for the specific seam.

<!-- INTENT_SCOPE -->
<section><h2>Intent boundary</h2><p>This page only covers "Cut Points: Hand Off Information, Action, Eye Line and Sound." Overall structure and fine-cut pace belong to fine-cut; sound layering and sound-bridge production belong to sound and sound-bridge.</p></section>

## Limits

- This page covers shot-to-shot handoffs and cut selection, not rough-cut structure, performance selection, action coverage or mixing.
- The 12 seconds, 24 fps, 8-frame bridge and two-second playback windows are teaching assumptions, not universal standards for delivery pace or platform.
- "Mid-action is safer" and "reverse screen direction" are candidate tests only; abandon them when information or spatial continuity suffers.
- The example is a fictional timeline calculation with no audience, device or software testing; accept against the reference picture, sound and target delivery version.

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Cut Points: Hand Off Information, Action, Eye Line and Sound checked the conclusion and limits sections, 0 boundary bullets, 37 table rows, 8 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.





<figure class="article-photo" data-media-id="photo-post-splice-vision-6" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-splice-vision-6-400.webp 640w, /assets/media/derived/photo-post-splice-vision-6-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-splice-vision-6-800.webp" alt="Licensed stock context photo related to Cut Points: Hand Off Information, Action, Eye Line and Sound (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Cut Points: Hand Off Information, Action, Eye Line and Sound. <span class="media-credit">Photo: Sintegrity · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-splice-vision-3" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-splice-vision-3-400.webp 640w, /assets/media/derived/photo-post-splice-vision-3-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-splice-vision-3-800.webp" alt="Licensed stock context photo related to Cut Points: Hand Off Information, Action, Eye Line and Sound (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Cut Points: Hand Off Information, Action, Eye Line and Sound. <span class="media-credit">Photo: Sintegrity · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S106] [Frame.io: Frame.io Blog](https://blog.frame.io/). Official entry registered on 2026-12-16. Checks Checks post collaboration and editing workflow articles; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261210135546/https://blog.frame.io/)
- [S99] [PremiumBeat: PremiumBeat Blog](https://www.premiumbeat.com/blog/). Official entry registered on 2026-12-16. Checks Checks editing and music licensing practice; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261210135550/https://www.premiumbeat.com/blog/)
- [S108] [Apple: About Apple ProRes](https://support.apple.com/en-us/101963). Official entry registered on 2026-12-16. Checks Checks ProRes codec family and workflow; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20260917003449/https://support.apple.com/en-us/101963)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->
