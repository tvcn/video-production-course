---
id: post.editing.transitions.en
site: post
type: article
lang: en
route_role: core
translation_key: post.editing.transitions
translation_status: reviewed
translation_reviewed: 2026-11-28
title: "Transitions: Mark Time, Do Not Hide It"
summary: "Make the hard cut work first, then ask how much time passes, where we go and who remains. Choose a dissolve, fade or sound bridge only when that answer needs extra time or sound."
slug: transitions
aliases: [transitions, dissolve, fade, match cut]
canonical_site: post
canonical_path: /en/article/transitions/
status: published
difficulty: intermediate
stage: post
format: short-film
tools: [edit]
authors: ["TVCN Post Desk"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/en/transitions.svg
diagram_alt: "Transition decision tree: test the hard cut, then judge whether time, place or character relationships are clear; choose a dissolve, sound bridge, fade or picture repair only for a stated task."
diagram_caption: "Keep the hard cut when it explains time, place and people; test a dissolve only when time must stretch, a sound bridge when space needs an audible link, and a fade only at a section boundary. Original TVCN decision diagram, not an effect preset."
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
depth: deep
deep_minutes: 9
sources: [S106, S108, S111]
related: [post.editing.versioning, post.vfx.vfx-composite, shoot.camera.composition]
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="transitions-core">
  <img src="/images/diagrams/en/transitions.svg" width="1280" height="720" alt="Transition decision tree: test the hard cut, then judge whether time, place or character relationships are clear; choose a dissolve, sound bridge, fade or picture repair only for a stated task.">
  <figcaption>Keep the hard cut when it explains time, place and people; test a dissolve only when time must stretch, a sound bridge when space needs an audible link, and a fade only at a section boundary. Original TVCN decision diagram, not an effect preset.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-transitions-deep-check">
  <img src="/images/diagrams/en/post-transitions-check-en.svg" width="1280" height="720" alt="Transitions: Mark Time, Do Not Hide It three-step field check diagram">
  <figcaption>Compare these three checks before starting: Build the hard-cut version; Write the change. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

A transition explains a change in time, place or character relationship; it is not decoration for an edit point. Build every candidate as a hard cut first. Add a treatment only when the hard cut creates a clear misunderstanding: use a dissolve for elapsed time, a sound bridge when a new space must be heard early, and a fade when a whole section begins or ends. If picture lacks spatial information, repair picture instead of hiding the missing coverage with an effect.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Shot content and order are locked | Reference sequence, shot list and picture version | Using a transition to hide an undecided scene order |
| The change can be written in one sentence | How long, where, who remains or what state changes | Saying only "make it more elegant" without a verifiable task |
| A hard-cut baseline has been watched | Normal, muted and audio-only notes | Assuming every edit point needs an effect |
| Source handles are sufficient | Frames available before and after each clip | Black frames, freezes or duplicated action when an effect extends |
| Frame rate and timebase are clear | Sequence settings and delivery specification | Dragging by seconds without checking actual frames |
| Sound has a natural join | Ambience, tail, breath or next-scene entry | Accidental dialogue overlap or an answer revealed early |

Use this for structural decisions before picture lock, dialogue-space changes, time ellipsis and section boundaries. Version naming, compositing light and composition are separate tasks; a transition cannot repair them.

## How to do it

1. Build the hard-cut version. Replace every candidate effect with a cut and record the adjacent shots, cut timecode and source handles. Do not stack a new effect on an old one.
2. Write the change. Use a sentence such as "six hours later," "from corridor to room," "he stays put but she has decided to leave," or "this section ends." If no specific change can be named, keep the hard cut.
3. Diagnose in three passes. Watch normally for misunderstanding, muted for independent picture geography, and audio-only for early revelation or a broken sound space. Locate the fault in picture, sound or time.
4. Choose the smallest tool. Hard cut for continuity; test a dissolve for elapsed time when shots share composition, action or color; use a sound bridge when a place must be anticipated; reserve fades for section boundaries.
5. Start short. Test dissolves at 8–16 frames, sound bridges at 6–18 frames and section fades at 12–24 frames. These are starting points for a test, not fixed standards; speech, action and narrative set the length.
6. Check handles and overlap. Record total effect frames, lead and tail around the hard-cut point, and confirm enough source on both sides. Reject black frames, freezes, repeated action and accidental speech overlap.
7. Run a single-variable A/B. Version A is the hard cut; version B changes one transition only. Keep shot order, dialogue, ambience, music and loudness conditions identical, then compare when the change becomes clear.
8. Record and recheck. State whether the treatment is kept, shortened, removed or sent back to picture. Recalculate after changing the cut, retiming or replacing media.

Hard cut first, task second and effect last turns a habit into a decision. The shortest treatment that explains the change usually interrupts attention least.

## Worked example: one doorway from day to night

Conditions: fictional 24 fps non-drop-frame sequence starting at 00:00:00:00. Shot A shows a doorway by day; shot B shows the same doorway six hours later with nearly identical camera position, framing and doorframe. The planned hard cut is 00:00:12:00, with at least 24 source-handle frames on each side. People and location are teaching constructs, not a client project or test.

| Step | Calculation or action | Result |
|---|---|---|
| 1 | Hard-cut version: A ends at 12:00 and B starts at 12:00 | The place reads, but the viewer cannot tell whether light changed or hours passed |
| 2 | Write the change: "Six hours later, he is still waiting for news" | The task includes elapsed time and waiting, not merely a softer effect |
| 3 | Test a 24-frame dissolve from 11:12 to 12:12 | 12:00 is the midpoint; 24 frames ÷ 24 fps = 1 second, with 12 frames on each side |
| 4 | Check handles: 12 frames before the cut and 12 after | Each side needs 12 extra frames; shorten or return to a hard cut if either side lacks them |
| 5 | Test a sound-bridge alternative: night ambience enters 8 frames early at 11:16 | 8 frames ÷ 24 fps ≈ 0.33 seconds; no revealing dialogue enters early |
| 6 | A/B changes only the 24-frame dissolve; music and ambience versions stay identical | Keep it if "six hours later" becomes clearer; otherwise test 16 frames or a hard cut with a time cue |

The decision is to keep the 24-frame dissolve provisionally because the shared doorframe makes the overlap read as one place and the time task is explicit. If shot B has a completely different composition, the dissolve becomes a double image; use a hard cut with a time cue instead. If the incoming sound carries the answer, withdraw the 8-frame bridge. These frame counts explain this timeline only; they do not prove a universal duration.

## Decision table: judge whether a transition is necessary

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Time and place continue; only the angle changes | Hard cut | Carry attention through action or eyeline | Ask whether time or place seems to change |
| A clear time jump joins related compositions | Short dissolve | Hard cut with a time title or action ellipsis | Can the viewer say how much time passed? |
| The next place must be heard before it is seen | J-cut sound bridge | Off-screen voice or reaction shot | Audio only: does space arrive early without revealing the answer? |
| The previous tail belongs on the new picture | L-cut sound bridge | Extend a reaction shot with continuing ambience | Is the previous line complete and the next one unhurried? |
| A section ends or another begins | Section fade | Hard cut to black or a title card | Does it read as structure rather than a playback accident? |
| A hard cut leaves character position unclear | Repair eyeline, action or relationship coverage | Use existing ambience to support orientation | Muted: can the viewer describe people, place and direction? |
| A dissolve creates a ghost image with no time task | Remove it and restore the hard cut | Match shape or action without an effect | Is information clearer without the effect? |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| A dissolve looks like two slides stacked | The shots share no composition, action or color relationship | Shorten or remove it; use a hard cut with a time cue |
| Black frames appear inside the effect | Insufficient handles or broken media links | Restore the full source range, relink and recalculate lead and tail |
| A sound-first bridge spoils the suspense | It brings in key dialogue instead of environmental information | Move only non-narrative sound earlier, shorten the bridge or remove it |
| The previous line collides with the next after a picture cut | The L-cut is too long and the dialogue gap was not checked | Keep the complete tail, then shorten overlap at a natural pause |
| A fade looks like a playback failure | It has no structural task or the player adds its own black | Make the boundary explicit and test the actual player |
| Transition length changes after frame-rate conversion | It was set by seconds rather than actual frames | Recalculate total frames and cut position in the new timebase |
| Every shot fades and the film feels slack | Effects replace shot choice and structure | Remove task-free effects and retain only cuts and necessary transitions |

## Acceptance checklist: Checks

- [ ] Every retained transition states one time, place, character or section task.
- [ ] The hard-cut baseline was watched; task-free dissolves, wipes and fades were removed.
- [ ] Total frames, lead and tail are calculated at the actual frame rate.
- [ ] Source handles are sufficient, with no black frames, freezes, repeated action or offline media.
- [ ] Sound bridges do not clip lines, overlap accidentally or reveal an answer early.
- [ ] Muted picture explains space, and normal playback does not confuse time or people.
- [ ] A/B changes one variable while music, dialogue, ambience and loudness stay matched.
- [ ] Transitions, subtitles and sound are rechecked after cut or delivery-version changes.

## Reusable output: Extend the workflow

Download the transition decision record. It captures the hard-cut baseline, change task, effect frames, source handles, A/B conditions, failure fixes and sign-off for each edit point.

<a href="../../../assets/templates/transitions-record.en.md" download>Download the transition decision and frame record (Markdown)</a>

## Boundary and Limits

- This page claims no universal ratio of cuts, dissolves or sound bridges for all films. Quantity follows information tasks and attention.
- The 8–16, 6–18 and 12–24 frame ranges, plus the example's 24-frame dissolve and 8-frame bridge, are test starting points rather than platform rules or measured conclusions.
- Transitions cannot repair missing coverage, wrong eyelines, crossed geography, inconsistent light or broken performance; those layers need their own fixes.
- The example claims no client approval, audience comprehension rate, project count or software rerun. It demonstrates a repeatable record and frame calculation.
- Final acceptance is continuous playback of the locked master in the target player, aspect ratio and sound version.

> Intent split: this page covers cut points, transition tasks and sound bridges. Read [Fine Cut: Remove the Rough Edges](https://post.tvcn.org/en/article/fine-cut/) first for the cluster-level pacing judgement within and between shots, then return here.

<!-- INTENT_SCOPE -->
<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Transitions: Mark Time, Do Not Hide It checked the conclusion and limits sections, 0 boundary bullets, 34 table rows, 8 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.



<figure class="article-photo" data-media-id="photo-post-tamvision-s-camera-operators-tuomo-kurikka-lasse-kos" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-tamvision-s-camera-operators-tuomo-kurikka-lasse-kos-400.webp 640w, /assets/media/derived/photo-post-tamvision-s-camera-operators-tuomo-kurikka-lasse-kos-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-tamvision-s-camera-operators-tuomo-kurikka-lasse-kos-800.webp" alt="Licensed stock context photo related to Transitions: Mark Time, Do Not Hide It (not a test of this page)" width="1280" height="784" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Transitions: Mark Time, Do Not Hide It. <span class="media-credit">Photo: Archives of the Finnish Broadcasting Company Yleisradio · Public Domain · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-editors-keys-vdesk-keyboard" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-editors-keys-vdesk-keyboard-400.webp 640w, /assets/media/derived/photo-post-editors-keys-vdesk-keyboard-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-editors-keys-vdesk-keyboard-800.webp" alt="Licensed stock context photo related to Transitions: Mark Time, Do Not Hide It (not a test of this page)" width="1280" height="660" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Transitions: Mark Time, Do Not Hide It. <span class="media-credit">Photo: TaurusEmerald · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S106] [Frame.io: Frame.io Blog](https://blog.frame.io/). Official entry registered on 2026-12-16. Checks Checks post collaboration and editing workflow articles; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261210135546/https://blog.frame.io/)
- [S108] [Apple: About Apple ProRes](https://support.apple.com/en-us/101963). Official entry registered on 2026-12-16. Checks Checks ProRes codec family and workflow; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20260917003449/https://support.apple.com/en-us/101963)
- [S111] [Blackmagic Design: DaVinci Resolve Training](https://www.blackmagicdesign.com/products/davinciresolve/training). Official entry registered on 2026-12-16. Checks Checks editing, grading and delivery training; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261210124331/https://www.blackmagicdesign.com/products/davinciresolve/training)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->
