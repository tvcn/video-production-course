---
id: animation.2d.2d-animation.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.2d.2d-animation
translation_status: reviewed
translation_reviewed: 2026-11-28
title: "2D Animation: Keyframes, Breakdowns, Loops"
summary: "State the action with five key poses, use breakdowns to change acceleration, then add inbetweens and layer lag; includes a constructed 48-frame example and a downloadable record."
slug: 2d-animation
aliases: [2d-animation]
canonical_site: animation
canonical_path: /en/article/2d-animation/
status: published
difficulty: beginner
stage: animate
format: short-film
tools: []
authors: ["TVCN Animation Desk"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/en/2d-animation.svg
diagram_alt: "2D animation starts with five key poses for the beginning, turn and end, adds breakdowns to control acceleration and deceleration, then fills inbetweens; a loop needs a separate check from its last frame back to its first."
diagram_caption: "First decide whether the key poses explain the action without sound; only then add breakdowns and inbetweens. Play the loop seam on the right as moving images rather than approving it from similar stills. Original TVCN process diagram, not a software screenshot."
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
related: [animation.2d.2d-camera, animation.2d.2d-compositing, formats.brand.brand-film]
depth: deep
deep_minutes: 10
sources:
- S63
- S62
- S59
test_context: "Review method: terminology checked against public Toon Boom, Blender and After Effects documentation; the constructed frame chart checks workflow clarity. No software benchmark, client project or live shot test is claimed."
known_failures: "Common failures: unreadable key poses, breakdowns that fill distance without changing speed, synchronous layers that look like stickers, a loop seam with mismatched velocity, and incorrect sequence frame-rate interpretation."
verified: 2026-11-22
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="2d-animation-core">
  <img src="/images/diagrams/en/2d-animation.svg" width="1280" height="720" alt="2D animation starts with five key poses for the beginning, turn and end, adds breakdowns to control acceleration and deceleration, then fills inbetweens; a loop needs a separate check from its last frame back to its first.">
  <figcaption>First decide whether the key poses explain the action without sound; only then add breakdowns and inbetweens. Play the loop seam on the right as moving images rather than approving it from similar stills. Original TVCN process diagram, not a software screenshot.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="animation-walk-core">
  <img src="/images/diagrams/en/animation-walk.svg" width="1280" height="720" alt="Comparison diagram of 2D key poses and walk-cycle contact frames.">
  <figcaption>Compare the contact frames in <a href="https://animation.tvcn.org/en/article/animation-walk/">Walk Cycle</a>: look at whether key poses read without sound, then check the seam speed from last frame to first; similar stills do not pass.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Task and answer

The task is to make an action that another person can understand without sound, while leaving a reusable record of poses, frame numbers and layers. Start with five key poses: beginning, anticipation, turn, follow-through and end. Add breakdowns to control acceleration and deceleration, then add inbetweens only after the keys work. A loop is not a copied section of animation; its last frame must return to the first with continuous velocity, balance and deformation.

Use two gates in order. First, decide whether the key poses explain the action without sound. Only a pass earns breakdowns and inbetweens. If the action is unclear, change the keys instead of hiding the problem with more drawings. Deliver the action test, frame chart, loop-seam check and fix record together.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Action purpose | Boards, dialogue or brief: what the character reaches for or avoids | Writing only make it move, with no start or result |
| Delivery frame rate and range | Shot list, animation preset and downstream edit specification | Using the preview rate as the delivery rate |
| Key poses | Reference video, character design, centre of gravity and contact marks | Treating evenly spaced inbetweens as key poses |
| Layer plan | Character, prop, background, hair and cloth layer list | Putting every element on the same timing |
| Loop boundary | Loop shot notes, first-frame pose and required exit velocity | Demanding identical first and last images |
| Review conditions | Target player, delivery size and muted review setup | Judging only enlarged stills on the author's workstation |

This workflow suits beginners working on 2D characters, props and graphic motion. The animator needs frame-by-frame playback, visible frame numbers, layer duplication and image-sequence export. It does not diagnose rig failures, 3D character animation or complex collision repair; move those problems to the appropriate pipeline.

## How to do it

### Keyframes

1. Write one sentence such as the right hand pushes a card past the table edge and stops. Name the object and the end state.
2. Draw beginning, anticipation, turn, follow-through and end. At the turn, mark the contact point, centre of gravity and gaze before refining line quality.
3. Play only those drawings on their planned frame numbers. Ask another viewer what the character does; return to the poses if the answer is vague.

A keyframe samples information. It is not a finished illustration. Anticipation shows where force comes from, the turn shows what touches what, and follow-through shows what continues after the force stops.

### Breakdowns

1. Place a breakdown where the largest velocity change occurs between two keys. Do not put it at the temporal midpoint by default.
2. Change one main variable, such as pelvis height, arm angle or prop position. Compare before and after to confirm that acceleration or deceleration changed.
3. Watch without sound for accidental pauses, jumps or perspective drift. Move the breakdown frame or redraw the pose if one appears.

A breakdown decides how the character passes between keys. It does not merely fill distance. A pair of keys may need no breakdown or several; the velocity change decides.

### Loops

1. Define the cycle unit: one complete step, breath or mechanical revolution. Joining an arbitrary section does not make a loop.
2. Play the transition from the last frame into the first. Compare velocity direction, pelvis height, deformation direction and layer lag.
3. If the seam jumps, fix the final pose or the pose nearest the first frame before filling the section. Do not change frame rate, poses and layer lag simultaneously.

Loop poses may differ, but their motion states must connect. For foot-contact cycles, fix the ground reference; a walk in place is not the same as forward travel through space.

### Layers and lag

1. Animate the body and active prop first, then delay hair, cloth and hanging elements. Record the delay in frames rather than writing slightly later.
2. Check the turn and stop frames for intersections between secondary layers and the body or props. Change the path or layer order instead of hiding the layer.

This order separates what the action is, how it passes between keys and whether it belongs to one character. Refining details first usually creates rework when the timing changes.

## Worked example

Exercise disclosure: the poses, pixel positions and frame numbers below demonstrate the method. They are not a client shot, a drawing-speed result or a software benchmark.

Conditions: a seated character pushes a card from the middle of a table past the edge and stops; 24 fps, 48 frames, 1920 × 1080; separate body, right arm, card and hair layers; action test only, with no final paint. The table edge is at x=214. The card's right edge touches it at f17 and stops at x=222, eight units beyond the edge.

| Step | Calculation or action | Verifiable result |
|---|---|---|
| 1. Set the range | 2 seconds × 24 fps | 48 frames, numbered 1–48 |
| 2. Draw five keys | f1 beginning, f9 anticipation, f17 contact, f29 follow-through, f48 end | Five poses read as push the card and stop without sound |
| 3. Mark key positions | Card right-edge x values: 120, 96, 214, 222, 222 | The card pulls back, touches the edge at f17, passes it and stops |
| 4. Add breakdowns | f5 x=108; f13 x=154; f23 x=218; f39 x=222 | Launch and acceleration read clearly, followed by a quick stop after contact |
| 5. Fill inbetweens | Keep f1, f9, f17, f29 and f48 fixed; fill the remaining frames | The 48-frame sequence has no missing or duplicated frames |
| 6. Add layer lag | Hair follows one frame late at f17 and f19; the active arm has no delay | Arm leads, hair follows, and the offset is recorded in frames |
| 7. Check the ending | This is not a loop; inspect f47 to f48 as a stop | Velocity decreases, the card stays at x=222 and nothing crosses the limit |

Final decision: do not begin inbetweening or paint until the five key poses pass the muted reading test. A change to the table edge, action purpose or delivery frame rate requires new key frames and breakdowns. Changing export settings alone cannot repair incorrect action timing.

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Three key poses do not explain the action | Redraw beginning, turn and end | Add a contact or reaction pose | A viewer retells the action without captions |
| Inbetweens look smooth but weightless | Move or redraw the breakdown | Change the key pose's centre of gravity | A/B compare only the velocity change |
| Hair and arm start together | Delay hair by 1–2 frames | Reduce hair keyframes | Compare frames around the turn |
| Every loop seam jumps | Fix final velocity and first-frame pose | Lengthen or shorten the cycle unit | Play the seam at least three times |
| A planted foot slides | Lock the ground and contact point | Use an in-place loop and remove background travel | Overlay a ground guide on contact frames |
| Preview timing changes in the final film | Check sequence rate and downstream interpretation | Re-export a short section with frame burn-ins | Compare total frames and first/last timestamps |
| Timing changes after detail work | Version the key poses and retime them | Replace only the affected action section | Use the old frame chart to locate the affected range |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Every drawing looks good but playback slides | Key poses never establish balance and contact | Redraw the contact pose, mark the support foot and centre of gravity, then add inbetweens |
| Motion is constant and has no acceleration | Breakdowns sit at equal intervals and only fill distance | Move breakdowns toward the greatest velocity change and change pose, not only coordinates |
| Hair starts with the arm | Secondary layers have no recorded delay | Give hair an explicit 1–2-frame offset and retest around the turn |
| The loop hesitates at every seam | Final velocity points out of the cycle, or the first pose does not match | Fix final velocity direction and first-frame balance, then play the seam repeatedly |
| A walk in place appears to drift | Ground, background and character lack one spatial reference | Lock the ground and cycle only the character relative to it |
| Contours flicker when inbetweens are added | Balance, proportion or layer registration changes on every drawing | Restore common key-pose references and change shape only where needed |
| A 48-frame file plays for less than two seconds | Downstream interprets the sequence at another frame rate | Keep 48 frames, reinterpret at 24 fps and verify first and last timestamps |

## Acceptance checklist

- [ ] The action intent fits one sentence with an object and end state.
- [ ] Five key poses pass a muted retelling test.
- [ ] Every breakdown changes observable velocity or balance.
- [ ] Inbetweens contain no missing frames, duplicates or unintended contour flicker.
- [ ] Hair, cloth and other secondary layers have explicit delay frames.
- [ ] The loop seam plays three times without a jump.
- [ ] Contact actions do not slide relative to the ground.
- [ ] Sequence frame rate, total frames and endpoints are verified downstream.
- [ ] The record contains poses, frame numbers, fixes and acceptance conditions.

## Reusable output

[Download the 2D animation action and loop record (Markdown)](../../../assets/templates/2d-animation-record.en.md). It covers action conditions, key poses, breakdowns, layer lag, loop seams, A/B review and fixes. Duplicate it for each action or cycle, and add a separate retest result after every fix.

## Limits

- Five key poses are a beginner-friendly constructed starting point, not a requirement for every action. Complex contact or direction changes may need more keys.
- The 48 frames come from 2 seconds × 24 fps. Pose coordinates demonstrate the workflow; they are not a physical simulation, client case or drawing-efficiency data.
- A 1–2-frame layer delay is a debugging start, not a fixed aesthetic rule. Character weight, material and shot scale decide the result.
- Loop length follows the action and delivery specification. Neither 12 fps nor 24 fps is a universal answer for 2D animation.
- Key-pose review does not replace directorial approval of performance, design and shot purpose. Accept on the target frame rate, player and delivery specification.
- Toon Boom, Blender and After Effects documentation checks software terms and entry points; it does not prove the aesthetic result of the constructed action.

## Go deeper: for people already shooting

Carry the action record into production with the shot conditions. Read [2D Camera: Pan and Multiplane](https://animation.tvcn.org/article/2d-camera/) for camera and multiplane work, [2D Compositing: Separate Background, Character, Light](https://animation.tvcn.org/article/2d-compositing/) when combining character, background and light, and [Brand Film: Make Them Believe One Sentence](https://formats.tvcn.org/article/brand-film/) when the action must serve one message.

To see what problem this action solves in animation history, read [Animation History: from cel to 3D](https://context.tvcn.org/en/article/animation-history/) first.

## References and further reading

Public documentation checks keyframe, drawing, layer and output terminology; it does not prescribe how many drawings an action needs. Passage-level uses, access records and exclusions appear in the sources and method notes below.

<!-- DEEP_DIVE_END -->



<figure class="article-photo" data-media-id="photo-animation-polar-bear-animation-cartoon-sprite-3d-animation-fro" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-polar-bear-animation-cartoon-sprite-3d-animation-fro-400.webp 640w, /assets/media/derived/photo-animation-polar-bear-animation-cartoon-sprite-3d-animation-fro-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-polar-bear-animation-cartoon-sprite-3d-animation-fro-800.webp" alt="Licensed stock context photo related to 2D Animation: Keyframes, Breakdowns, Loops (not a test of this page)" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: 2D Animation: Keyframes, Breakdowns, Loops. <span class="media-credit">Photo: Kurt Kaiser · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-motion-capture" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-motion-capture-400.webp 640w, /assets/media/derived/photo-animation-motion-capture-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-motion-capture-800.webp" alt="Licensed stock context photo related to 2D Animation: Keyframes, Breakdowns, Loops (not a test of this page)" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: 2D Animation: Keyframes, Breakdowns, Loops. <span class="media-credit">Photo: Apple arts studios-motion capture · CC BY 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
## Sources and method notes

- [S63] [Toon Boom official documentation](https://docs.toonboom.com/). The source entry carries forward the site's 2026-11-26 access record; the use mapping was updated on 2026-11-28. Checks 2D drawing, keyframe, timeline and layer terminology. It does not set key-pose counts, loop lengths or performance aesthetics; confirm menus in the locked project version. · No public snapshot (checked 2026-12-16)
- [S62] [Blender Official Manual](https://docs.blender.org/manual/en/latest/). The source entry carries forward the site's 2026-11-26 access record; the use mapping was updated on 2026-11-28. Cross-checks keyframe, interpolation and image-sequence concepts. It does not prove the artistic result of this frame chart or imply that all software shares one workflow. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe After Effects official guide](https://helpx.adobe.com/after-effects/user-guide.html). The source entry carries forward the site's 2026-11-26 access record; the use mapping was updated on 2026-11-28. Checks digital keyframes, layer timing and downstream output checks. It does not support hand-drawn breakdown rules or the delay-frame values in this article. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

Method note: the five-pose workflow, layer delays and record fields are a reusable TVCN constructed exercise. No client-project or shoot count is claimed, and the example is not presented as a real shot. Recalculate frame numbers, coordinates and acceptance conditions for each project.

<!-- SOURCES_END -->

