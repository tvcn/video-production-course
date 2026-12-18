---
id: animation.timing.animation-timing.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.timing.animation-timing
translation_status: reviewed
translation_reviewed: 2026-11-28
title: "Timing in Animation: The Weight Lives Between Two Keys"
summary: "State weight, force and contact, then A/B test key-pose frames and spacing; includes a constructed 48-frame accelerating fall, a decision table and a downloadable timing record."
slug: animation-timing
aliases: [animation-timing]
canonical_site: animation
canonical_path: /en/article/animation-timing/
status: published
difficulty: beginner
stage: animation
format: animation
tools: [animation, edit]
authors: ["TVCN Animation Desk"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/en/animation-timing.svg
diagram_alt: "The same falling distance has constant-speed and accelerating timing charts. The accelerating version packs poses near the start and spreads them before landing; compare spacing, then judge contact and holds."
diagram_caption: "Compare the position gap between the two versions at the same moment to see which expresses acceleration. If weight still does not read without sound, fix key poses and contact before adding motion blur or effects. Original TVCN timing diagram, not a physical simulation."
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
related: [animation.2d.animation-walk, animation.principles.anticipation, formats.documentary.documentary-template]
depth: deep
deep_minutes: 9
sources:
- S12
- S62
test_context: "Review method: keyframe, interpolation and curve terminology checked against the Blender manual; spacing and total frames checked with a constructed frame chart. No physical simulation, client shot or audience test is claimed."
known_failures: "Common failures: treating equal spacing as rhythm, hiding timing errors with a frame-rate change, omitting contact holds, conflicting loop-entry and loop-exit velocities, and adding inbetweens to incorrect key poses."
verified: 2026-11-22
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="animation-timing-core">
  <img src="/images/diagrams/en/animation-timing.svg" width="1280" height="720" alt="The same falling distance has constant-speed and accelerating timing charts. The accelerating version packs poses near the start and spreads them before landing; compare spacing, then judge contact and holds.">
  <figcaption>Compare the position gap between the two versions at the same moment to see which expresses acceleration. If weight still does not read without sound, fix key poses and contact before adding motion blur or effects. Original TVCN timing diagram, not a physical simulation.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="animation-walk-core">
  <img src="/images/diagrams/en/animation-walk.svg" width="1280" height="720" alt="Comparison diagram of animation timing tracks and walk-cycle contact frames.">
  <figcaption>Compare the contact frames in <a href="https://animation.tvcn.org/en/article/animation-walk/">Walk Cycle</a>: check whether the accelerated version leaves sparse samples before landing, then measure the position gap between the two keys here; a contact frame off its marked cell fails the timing test.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Task and answer

The task is to translate heavy, light, pushed and self-propelled into inspectable frame numbers, pose spacing and contact holds. State the weight and force hypothesis first, then place key poses. Spacing between poses determines local velocity; software curves only supplement poses that already exist. Muted playback and contact frames must prove the final sense of weight.

Do not choose a default easing curve first. Ask who applies force, in which direction, what is hit and whether anything rebounds after the force stops. Different answers require different keys and holds. Change one timing variable per A/B test while keeping picture and sound conditions constant.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Action purpose | Boards, dialogue or shot brief | Writing only make it natural, with nothing comparable |
| Weight and material hypothesis | Character design, prop notes and real reference | Letting a default curve stand in for object judgement |
| Force and direction | Action plan, contact marks and velocity arrows | Changing force, pose and camera together |
| Frame rate and duration | Shot list, animation preset and downstream spec | Changing frame rate without renumbering poses |
| Contact and rebound | Ground, table or prop contact notes | Discussing motion blur without a contact pose |
| Review method | Muted playback, frame stepping and target device | Judging velocity from one isolated inbetween |

Use this workflow for character, prop and graphic-animation timing. The animator needs frame-rate control, visible frame numbers, frame stepping and version duplication for A/B tests. It provides no real gravity, material or air-resistance model and does not replace action direction or physical simulation.

## How to do it

### Decide the weight first

1. Write a falsifiable sentence, such as a metal strip is pushed quickly, hits the table edge and rebounds once.
2. Mark the force point, travel direction, contact and stop position. Draw poses before drawing speed effects.
3. Choose three review images: before force, during force and after contact. Ask a viewer to name weight, direction and result.

If the viewer can only say it looks smooth, causality is missing. Return to force and contact rather than adding inbetweens.

### Test at 12, finish at 24

1. A rough pass may use a separate low-frame-rate timing chart, but record its conversion to the delivery rate. Preserve seconds and beats, then renumber poses for the target rate.
2. Play the keys at the target frame rate and confirm launch, travel and contact. A low-frame-rate pass does not become correct at a higher rate automatically.
3. Add inbetweens after the rhythm is approved. Lock key frames and total duration so curve edits cannot lengthen the approved timing.

Frame rate changes sampling density, not the weight of an action. Moving from 12 fps to 24 fps requires redistributed frame positions and endpoint checks, not only a project-setting change.

### Spacing decides speed

1. Calculate frame intervals and displacement between keys. Local average velocity is displacement divided by frame interval; inspect the numbers before the curve.
2. Place a breakdown where velocity changes most. Dense poses near the start usually read as a slow launch; sparse poses near the end usually read as a fast fall.
3. Move only that breakdown in the A/B version. Keep every other pose and frame fixed, and compare positions on the same frame.

Equal spacing is not always wrong: a mechanical motion may intentionally use it. The mistake is applying equal spacing or one easing style to every object without an action purpose.

### Judge a loop by its ends

1. Inspect the velocity direction and pose as the final frame enters the first. Loop images may differ, but motion states must connect.
2. Then inspect the middle for repeated pauses, balance drift and contact slide. Fix the seam before the middle.
3. Recalculate every key frame when the loop length changes. Do not stretch an old loop to a new duration.

### A hold is also action

1. Mark hold frames before contact, decisions and direction changes. A hold needs a readable pose, not an automatic blurred repeat.
2. Add or remove one frame at a time. Watch whether the previous pose remains readable and the next pose arrives without a sudden pop.
3. If sound is required to explain contact, fix the contact pose and hold before deciding whether sound should reinforce it.

## Worked example

Exercise disclosure: the metal strip, displacement and frame numbers below demonstrate a timing chart. They are not a physical simulation, client shot or audience-test result.

Conditions: a metal strip is pushed left across a still table, accelerates through 288 screen units and stops at the table edge; 24 fps, 2 seconds, 48 frames; seven key poses only, with no rebound or motion blur. The starting centre is 0 and the contact centre is 288.

| Step | Calculation or action | Verifiable result |
|---|---|---|
| 1. Count frames | 2 seconds × 24 fps | 48 frames, numbered 1–48, with 47 frame intervals |
| 2. Place key poses | f1=0, f9=2, f17=18, f25=66, f33=162, f41=258, f48=288 | Small early displacement, larger later displacement and a clear contact frame |
| 3. Compare constant spacing | Distributing 288 evenly over 47 intervals puts f25 at about 147 | At the same frame, acceleration is at 66 and constant spacing is at about 147 |
| 4. Add breakdowns | f5=0, f13=6, f21=30, f29=96, f37=196, f45=280 | Mid-section gaps widen, then the final gaps narrow |
| 5. Inspect contact | Compare displacement and pose at f47 and f48 | f48 stops at 288 without passing the table edge |
| 6. Run a muted A/B | A uses seven keys; B changes only f29 from 96 to 114 | B flattens mid-section acceleration, isolating one variable |
| 7. Fill inbetweens | After approving A, lock the keys and fill remaining frames | A 48-frame, 2-second test sequence is ready to export |

Final decision: take A into inbetweening because it preserves total distance and duration while making the slow launch, fast fall and stop clearer. If the shot requires deceleration, bounce or drag, change the force hypothesis and key poses before rebuilding the chart.

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| The object slides at constant speed | Cluster keys toward the start or end | Add a pose that states force direction | Compare positions on the same frame |
| The launch feels explosive | Add a pre-launch hold or earlier anticipation | Reduce spacing in the first section | Watch muted to see whether force reads before motion |
| Contact has no weight | Add a contact pose and inspect the stop | Adjust rebound count and direction | Step through frames around contact |
| Every object feels like jelly | Remove shared easing and design by force | Use linear timing for mechanical objects | A/B compare material hypotheses |
| A loop suddenly accelerates at the seam | Fix final velocity and first-frame balance | Shorten or lengthen the cycle unit | Play the seam and compare frame by frame |
| A 12 fps test fails at 24 fps | Redistribute poses for the target rate | Keep a deliberate low-frame-rate style and document it | Verify seconds, total frames and contact time |
| Timing works only with sound | Fix spacing and holds first | Let sound reinforce established contact | Compare muted and sound versions under identical conditions |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| The object looks like a sticker sliding on a table | Key poses show no force, compression or contact change | Add launch and contact poses, then redistribute spacing |
| Every action uses the same easing | Material and force hypotheses never entered timing design | Remove shared curves and write a different hypothesis for each action class |
| A fall slows through the middle | Breakdowns sit near the end and pose changes oppose the force | Reorder keys and breakdowns along the acceleration direction |
| The object keeps sliding after landing | The contact frame does not lock the stop and later frames still move | Fix the contact centre and remove or redraw post-contact displacement |
| Similar loop endpoints still jump | Entry and exit velocity directions or balance changes do not connect | Align the velocity states entering and leaving the loop |
| Raising frame rate makes the action slower | Only the project rate changed; key frames were not renumbered | Preserve seconds, recalculate frame positions and verify total frames |
| Slow review looks fine but normal playback feels false | Too much intermediate information hides the normal-speed beats | Choose beats at normal speed, then add only necessary inbetweens |

## Acceptance checklist

- [ ] Weight, material, force direction and contact result are written as a falsifiable hypothesis.
- [ ] Frame rate, duration, total frames and endpoint positions are calculated.
- [ ] Every key-pose interval and displacement is recorded.
- [ ] Every breakdown changes observable velocity rather than merely filling distance.
- [ ] A/B versions change only one timing variable.
- [ ] The contact frame has a fixed position with no unintended slide after stopping.
- [ ] Loop-seam velocity direction and balance changes connect.
- [ ] Muted playback communicates weight, direction and result.
- [ ] Downstream interpretation, duration and key contact times are verified.

### Three checks

Keep at least three judgements: launch, travel and contact must have distinct timing; force must read without sound; and seconds must remain correct after a frame-rate change. A failure in any one returns to the corresponding key poses.

## Reusable output

[Download the animation timing and spacing record (Markdown)](../../../assets/templates/animation-timing-record.en.md). It covers the weight hypothesis, key-pose frames, displacement and intervals, breakdowns, contact holds, loop seams and A/B review. Duplicate it for each action test.

## Limits

- Frame intervals and displacement describe local average screen velocity; they do not derive real mass, friction or air resistance.
- The 48 frames come from 2 seconds × 24 fps. The 288 screen units and every pose are constructed values, not a measured trajectory or gravity model.
- Seven keys and six breakdowns demonstrate a configuration; they are not a quantity standard for every action.
- Twelve and 24 fps are sampling methods, not automatic labels for rough and finished work. Delivery specifications and action purpose take priority.
- Hold length, rebound count and curve shape depend on shot, material and viewing conditions; do not copy them across projects.
- Accept on the target frame rate, player and muted review. Motion blur, sound and editing cannot replace incorrect timing.

## Go deeper: for people already shooting

Read [The Walk Cycle: The Foot Plant](https://animation.tvcn.org/article/animation-walk/) when combining the timing chart with foot contact, [Anticipation: Show the Next Move](https://animation.tvcn.org/article/anticipation/) when the audience must predict direction, and [Documentary Template: One Person, One Thing, One Change](https://formats.tvcn.org/article/documentary-template/) when timing must serve a human change.

To see how timing becomes visible weight, read [Animation History: from cel to 3D](https://context.tvcn.org/en/article/animation-history/) first.

## References and further reading

Blender documentation checks keyframe, interpolation and curve terminology; Britannica checks the background of animation as a technique and field. Neither supplies the object's real weight nor proves that the constructed chart passes an audience test. Passage-level uses appear in the sources and method notes below.

<!-- DEEP_DIVE_END -->



<figure class="article-photo" data-media-id="photo-animation-3d-medical-animation-still-shot-cystic-artery" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-3d-medical-animation-still-shot-cystic-artery-400.webp 640w, /assets/media/derived/photo-animation-3d-medical-animation-still-shot-cystic-artery-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-3d-medical-animation-still-shot-cystic-artery-800.webp" alt="Licensed stock context photo related to Timing in Animation: The Weight Lives Between Two Keys (not a test of this page)" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Timing in Animation: The Weight Lives Between Two Keys. <span class="media-credit">Photo: https://www.scientificanimations.com · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-20" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-20-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-20-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-20-800.webp" alt="Licensed stock context photo related to Timing in Animation: The Weight Lives Between Two Keys (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Timing in Animation: The Weight Lives Between Two Keys. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
## Sources and method notes

- [S12] [Britannica: Animation](https://www.britannica.com/art/animation). The source entry carries forward the site's 2026-11-26 access record; the use mapping was updated on 2026-11-28. Checks animation as a frame-by-frame technique and its conceptual background. It does not support this page's weight judgements, hold lengths or physical parameters. · [Archived snapshot](https://web.archive.org/web/20261118021235/https://www.britannica.com/art/animation)
- [S62] [Blender Official Manual](https://docs.blender.org/manual/en/latest/). The source entry carries forward the site's 2026-11-26 access record; the use mapping was updated on 2026-11-28. Checks keyframe, interpolation, curve and timeline terminology. Default software curves are not treated as material models, and the documentation does not prove the constructed action's aesthetic result. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)

Method note: the timing chart and acceptance order are a reusable TVCN constructed exercise. No client-project, audience or test count is claimed. Displacement values demonstrate the relationship between frame intervals and local velocity; recalculate every action for its shot conditions.

<!-- SOURCES_END -->

