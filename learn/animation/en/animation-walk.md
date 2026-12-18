---
id: animation.2d.animation-walk.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.2d.animation-walk
translation_status: reviewed
translation_reviewed: 2026-11-28
title: "The Walk Cycle: The Foot Plant"
summary: "Establish weight with contact, down, passing and up poses, lock the support foot, add inbetweens and inspect the loop seam; includes a constructed 32-frame example, decision table and downloadable record."
slug: animation-walk
aliases: [animation-walk, walk cycle, foot plant]
canonical_site: animation
canonical_path: /en/article/animation-walk/
status: published
difficulty: beginner
stage: post
format: animation
tools: []
authors: ["TVCN Animation Desk"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/en/animation-walk.svg
diagram_alt: "A walk cycle uses contact, down, passing and up poses for each half-step, repeated left and right. A support foot keeps its world position after contact while the centre of gravity falls and rises; the last-to-first-frame seam needs a separate motion check."
diagram_caption: "Check whether the support-foot marker stays at one world position, then inspect the centre-of-gravity path for a low and high point. Do not add inbetweens before the four poses pass; play the seam rather than approving it from matching stills. Original TVCN action diagram, not motion-capture data."
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
related: [animation.principles.anticipation, animation.stop-motion.armature, formats.documentary.documentary-template]
depth: deep
deep_minutes: 8
sources:
- S63
- S62
- S59
test_context: "Review method: timeline, keyframe, layer and image-sequence terminology checked against public Toon Boom, Blender and After Effects documentation; a constructed 32-frame chart checks workflow clarity. No performer gait, motion-capture or client-shot test is claimed."
known_failures: "Common failures: drifting support-foot world positions, key poses without weight shift, synchronous limbs, mismatched loop-seam velocity, stiff foot roll and contour flicker from changing layer registration."
verified: 2026-11-22
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="animation-walk-core">
  <img src="/images/diagrams/en/animation-walk.svg" width="1280" height="720" alt="A walk cycle uses contact, down, passing and up poses for each half-step, repeated left and right. A support foot keeps its world position after contact while the centre of gravity falls and rises; the last-to-first-frame seam needs a separate motion check.">
  <figcaption>Check whether the support-foot marker stays at one world position, then inspect the centre-of-gravity path for a low and high point. Do not add inbetweens before the four poses pass; play the seam rather than approving it from matching stills. Original TVCN action diagram, not motion-capture data.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="animation-timing-core">
  <img src="/images/diagrams/en/animation-timing.svg" width="1280" height="720" alt="Comparison diagram of walk contact frames and two timing tracks.">
  <figcaption>Compare the two timing tracks in <a href="https://animation.tvcn.org/en/article/animation-timing/">Animation Timing</a>: check whether samples cluster around contact, then return to the footfall frame here; even spacing across the step removes weight.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Task and answer

The task is to make a walk unit with clear support, vertical weight shift and a seamless loop, while leaving reusable records of poses, frame numbers, foot positions and layers. Start with contact, down, passing and up poses to establish support and balance for each step. Lock the support foot in world space, add inbetweens, then offset the arms, head and cloth.

Do not begin with evenly spaced inbetweens. If the four poses cannot carry weight, more drawings only make the slide more even. A loop is not made by forcing identical first and last pictures; the final velocity, pelvis height, foot contact and layer lag must flow into the first frame.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Walk purpose and personality | Boards, performance notes, dialogue and action reference | Writing only make it walk, with no direction or mood |
| Delivery frame rate and frame count | Shot list, animation preset and downstream edit specification | Letting preview frame rate decide loop length |
| In-place cycle or forward travel | Shot notes, background movement and camera-follow plan | Character marches in place against a static background and appears to drift |
| Character proportions and foot length | Character design, common model or pose template | Changing foot length or pelvis height from frame to frame |
| Ground and camera | Scene ground, camera angle and movement path | Mixing following-camera and locked-camera coordinates |
| Layers and lag | Legs, pelvis, ribcage, arms, head and cloth layer list | Starting every layer on the same frame |
| Loop boundary | Complete gait unit, first-frame pose and required exit velocity | Demanding identical first and last images |
| Review conditions | Target player, delivery size, frame numbers and muted setup | Judging only enlarged keyframes on the author's workstation |

This workflow suits 2D or rigged character animation with a basic character design and frame-by-frame playback. The animator needs visible frame numbers, guide overlays, layer duplication and loop export. It does not cover grabs, runs, complex terrain or clinical gait analysis; those need different contact models and references.

## How to do it

### 1. Define the cycle unit and spatial reference

1. State whether this is one complete left-right gait, forward travel through space or an emotional variant.
2. Fix the ground reference. For forward travel without a following camera, record foot positions in world space; for a following camera, record camera displacement separately.
3. Assign frame numbers to the four poses from the delivery frame rate before drawing detailed inbetweens.
4. State which foot contacts first and which foot receives the next step after the final frame.

Spatial reference comes before poses. Without shared coordinates, you cannot tell a planted foot from a character and ground that move together.

### 2. Draw the four key-pose groups

1. Contact: the front heel lands while the back toe remains on the ground; record both feet.
2. Down: the centre of gravity reaches its lowest point as the support leg takes weight; lower pelvis and ribcage together.
3. Passing: the support leg approaches vertical beneath the body while the other leg swings forward; mark the centre-of-gravity projection.
4. Up: the body reaches its highest point and prepares to transfer weight to the next step; do not make it fully airborne.
5. Repeat the four groups on the other side and compare the two pelvis-height curves.

### Four walk poses: contact, down, passing, up

The four poses make a half-step, not the whole animation. Each must identify the support foot, centre-of-gravity projection and next receiving foot. Play only these eight drawings without sound. If weight is unclear, change the poses before adding inbetweens.

### 3. Lock the support foot and let the body pass

1. Mark the contact point on the heel-contact frame and save the foot's world position through its support interval.
2. Move pelvis and ribcage over the support foot without translating the foot. Overlay the contact guide frame by frame to inspect drift.
3. Build heel contact, foot roll and toe release separately instead of slapping the whole foot down.
4. At support transfer, check that the new foot lands before the old foot leaves; two airborne feet turn the walk into a jump.

Locking the foot does not lock the whole leg. Pelvis height and side shift, ankle flexion and knee absorption can move, but the loaded sole cannot drift without a reason.

### 4. Add inbetweens and secondary offsets

1. Keep the eight keys fixed and fill the support transfer and lowest-point regions from the balance curve.
2. Swing the arm opposite the same-side leg, starting with a 1–2-frame delay; the head may lag the ribcage by another frame.
3. Check cloth, hair and hanging elements at turns and stops. Record offsets in frames rather than writing slightly later.
4. Change one problem at a time: fix contact for sliding, offsets for robotic motion and final velocity for seam pops.

This order establishes readable support before detail. Finishing detail early creates rework whenever timing or foot placement changes.

### 5. Check the loop seam and downstream interpretation

1. Play the final frame into the first at least three times and compare velocity direction, pelvis height, foot contact and layer lag.
2. Use frame numbers to verify total frames, loop duration and delivery frame rate so downstream does not interpret the sequence at another speed.
3. Review once without sound for action and once with sound for rhythm. When footstep audio is required, contact frames must align with accents.
4. Keep before-and-after versions and record the changed frame, variable and retest range.

## Worked example

Exercise disclosure: the poses, coordinates and frame numbers below demonstrate the method. They are not performer gait data, motion capture or a client shot.

Conditions: side-view character walk at 24 fps, with 32 frames for one left-right gait at 1920 × 1080. The camera is locked and the ground uses world coordinates. The character travels 160 units per complete cycle and has an 80-unit foot length. Left contact is f1, left down f5, passing f9 and up f13; right contact is f17, right down f21, passing f25 and up f29. During playback f33 returns to the same relative pose as f1 but is not exported as a duplicate frame.

| Step | Calculation or action | Verifiable result |
|---|---|---|
| 1. Calculate duration | 32 frames ÷ 24 fps | About 1.333 seconds per cycle |
| 2. Place eight keys | f1, 5, 9, 13, 17, 21, 25 and 29 | Four pose groups on each side in continuous order |
| 3. Mark support-foot world positions | Left foot x=80 for f1–f16; right foot x=160 for f17–f32 | Support markers do not drift |
| 4. Draw the balance path | f5 and f21 at y=572; f13 and f29 at y=556 | Each step falls and rises by 16 units |
| 5. Add inbetweens | Keep the eight keys and fill support transfer and low-point regions | All 32 frames exist without duplicates or foot jumps |
| 6. Add secondary offsets | Arms lag 2 frames; head lags the ribcage by 1 | Limbs do not arrive together, and offsets are recorded |
| 7. Check seam and interpretation | Play f32 into f1 three times; verify 32 frames at 24 fps | Seam velocity and pelvis height connect; duration is about 1.333 seconds |

Final decision: do not add cloth and hair until the eight keys pass support and balance review. A larger stride or a run changes step length, support intervals, four-pose timing and total frames. Playback speed alone cannot repair sliding.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 24, 32, 1920, 1080, 160, 80 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Four keys look like sliding | Redraw contact and down; mark centre-of-gravity projection | Shorten the stride and lengthen support | Overlay world foot positions frame by frame |
| Smooth inbetweens still feel weightless | Deepen down or change passing | Add a breakdown near the lowest point | A/B compare only the pelvis-height curve |
| The heel lands but the whole foot slaps | Separate heel, foot-roll and toe states | Slow contact and increase ankle rotation | Inspect sole angle against the ground |
| Hand and foot arrive together | Delay the arm 1–2 frames and reverse its swing | Reduce arm keys to turn and return | Compare same-side leg and arm arrival frames |
| The march stays in place but drifts backward | Fix world coordinates and state the camera-follow plan | Move the background by one cycle unit | Compare character, ground and camera paths |
| Every loop seam hesitates | Fix final velocity and first-frame pelvis height | Lengthen or shorten the complete gait unit | Play the seam at least three times |
| Preview timing changes in the final film | Check sequence rate and downstream interpretation | Re-export a short loop with frame burn-ins | Compare total frames and playback duration |
| Cloth makes contours flicker | Stabilize layer registration and change only needed paths | Reduce secondary-layer keys and realign | Play the cloth layer with the body hidden |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Every drawing looks good but playback slides | The support foot has no fixed world position, so body and foot translate together | Lock the sole marker from contact, move the pelvis over it, then add inbetweens |
| Correct legs still look floaty | Key poses never establish the downward weight shift and loaded support leg | Redraw down and passing, mark centre-of-gravity projection, then fill frames |
| Motion is constant with no landing weight | The lowest point has no hold and inbetweens fill time evenly | Add a breakdown near the low point or change spacing rather than only adding drawings |
| Same-side hand and foot move together | Arm and leg share frame timing and phase | Reverse the arm swing, delay it 1–2 frames and delay the head further |
| The loop jumps at every seam | Final velocity points out of the cycle, or first-frame pelvis height mismatches | Fix final velocity and first-frame balance, then play the seam repeatedly |
| The sole stays put but the foot suddenly flips | Heel, ball and toe lack continuous roll states | Redraw ankle transition and move contact from heel to forefoot smoothly |
| Contours flicker after cloth is added | Registration, scale or reference changes from frame to frame | Restore common key-pose registration and change shape only where needed |
| A 32-frame loop plays for less than about 1.333 seconds | Downstream interprets the 24 fps sequence at another rate | Keep 32 frames, reinterpret at 24 fps and verify endpoint timestamps |

## Acceptance checklist

- [ ] Cycle unit, walk purpose and in-place or forward-travel method are stated.
- [ ] Contact, down, passing and up appear once on each side for eight key poses.
- [ ] Every key identifies its support foot, centre-of-gravity projection and next receiving foot.
- [ ] The support foot keeps one world position through contact without unexplained drift.
- [ ] The pelvis has a clear low and high point per step, with balance over support.
- [ ] Heel, ball and toe contact and release remain continuous.
- [ ] Arms oppose and lag the legs; head and cloth offsets are recorded in frames.
- [ ] Final-to-first-frame playback runs three times without velocity, height or contact jumps.
- [ ] Total frames, delivery frame rate and loop duration are verified downstream.
- [ ] The record contains poses, frame numbers, foot positions, fixes and acceptance results.

## Reusable output

[Download the walk-cycle pose, foot-plant and seam record (Markdown)](../../../assets/templates/animation-walk-record.en.md). It covers cycle conditions, eight key poses, support-foot world positions, balance paths, inbetweens, layer offsets, seam checks, fixes and acceptance. Duplicate it for each cycle or variant.

## Limits

- Four pose groups are a constructed checking and handoff start, not a rule that every character gets only eight drawings. Complex foot roll, clothing or unusual gait may need more keys.
- The 32 frames belong to this exercise, not every walk. Delivery rate, proportions, stride and shot purpose change the loop.
- The 160-unit stride, 80-unit foot and 16-unit balance shift demonstrate coordinate relationships; they are not body measurements, a physical simulation or motion-capture results.
- A 1–2-frame arm delay and 1-frame head delay are debugging starts, not fixed aesthetic rules. Character weight, material and shot scale decide the result.
- This article does not analyse clinical gait or injury and does not replace directorial approval of performance and character.
- Official documentation checks software terminology, not the aesthetic result of this constructed loop. Accept on the target frame rate, player, image size and delivery specification.

## Go deeper: for people already shooting

Carry the loop record into production with anticipation and character-support checks. Read [Anticipation: Show the Next Move](https://animation.tvcn.org/article/anticipation/) when direction must be anticipated, [Armature: It Must Stand Before It Acts](https://animation.tvcn.org/article/armature/) when a puppet or rig must first prove support, and [Documentary Template: One Person, One Thing, One Change](https://formats.tvcn.org/article/documentary-template/) when the walk must serve character, event and change.

<!-- DEEP_DIVE_END -->



<figure class="article-photo" data-media-id="photo-animation-3d-medical-animation-of-lumbosacral-plaxus" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-3d-medical-animation-of-lumbosacral-plaxus-400.webp 640w, /assets/media/derived/photo-animation-3d-medical-animation-of-lumbosacral-plaxus-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-3d-medical-animation-of-lumbosacral-plaxus-800.webp" alt="Licensed stock context photo related to The Walk Cycle: The Foot Plant (not a test of this page)" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: The Walk Cycle: The Foot Plant. <span class="media-credit">Photo: https://www.scientificanimations.com · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-21" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-21-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-21-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-21-800.webp" alt="Licensed stock context photo related to The Walk Cycle: The Foot Plant (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: The Walk Cycle: The Foot Plant. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
To see why a cycle is timed rather than counted in drawings, read [Animation History: from cel to 3D](https://context.tvcn.org/en/article/animation-history/) first.

## References and further reading

- [S63] [Toon Boom official documentation](https://docs.toonboom.com/). The source entry carries forward the site's 2026-11-26 access record; the use mapping was updated on 2026-11-28. Checks 2D timeline, keyframe, drawing and layer terminology. It does not prescribe drawing counts or prove this loop's performance. · No public snapshot (checked 2026-12-16)
- [S62] [Blender Official Manual](https://docs.blender.org/manual/en/latest/). The source entry carries forward the site's 2026-11-26 access record; the use mapping was updated on 2026-11-28. Cross-checks keyframe, interpolation, rigging and image-sequence concepts. Software operation is not a gait-aesthetic or body-measurement standard. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe After Effects official guide](https://helpx.adobe.com/after-effects/user-guide.html). The source entry carries forward the site's 2026-11-26 access record; the use mapping was updated on 2026-11-28. Checks layer timing, image sequences and downstream output. It does not support this article's delay frames or foot coordinates and does not replace target-player testing. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

Method note: the four pose groups, 32-frame cycle and record fields are a reusable TVCN constructed exercise. No client-shot or performer-test count is claimed. Coordinates and frame numbers explain the method; retest support, rhythm and seams for each character.

<!-- SOURCES_END -->

