---
id: animation.stop-motion.stop-motion.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.stop-motion.stop-motion
translation_status: reviewed
translation_reviewed: 2026-11-28
title: "Stop Motion: One Frame at a Time"
summary: "Count exposures and per-frame travel before locking camera, lights, exposure and set, then prove stability with a test; includes a constructed 48-exposure example, decisions and a downloadable shoot record."
slug: stop-motion
aliases: [stop-motion]
canonical_site: animation
canonical_path: /en/article/stop-motion/
status: published
difficulty: beginner
stage: animate
format: short-film
tools: []
authors: ["TVCN Animation Desk"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/en/stop-motion.svg
diagram_alt: "Stop motion locks camera, lights, exposure and set before dividing the exposure count into measurable per-frame travel. Flicker or support drift in a test returns to the relevant lock; only a stable test proceeds to production."
diagram_caption: "Check whether the four locks on the left share one settings record, then reproduce each travel segment on the right with a ruler. After a failed test, change one variable and reshoot; do not replace on-set diagnosis with post stabilisation. Original TVCN process diagram, not location footage."
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
related: [animation.stop-motion.stop-motion-motion-blur, animation.stop-motion.stop-motion-set, formats.brand.brand-film]
depth: deep
deep_minutes: 10
sources:
- S50
- S62
- S12
test_context: "Review method: exposure, sequence and frame-by-frame terminology checked against public imaging and Blender documentation; exposure counts and travel checked with a constructed frame chart. No real set, camera, lighting or client-shot test is claimed."
known_failures: "Common failures: bumped cameras or lamps, automatic settings changing the image, misread light flicker, unrepeatable travel, hands or supports in frame, and contact poses out of sync with sound."
verified: 2026-11-22
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="stop-motion-core">
  <img src="/images/diagrams/en/stop-motion.svg" width="1280" height="720" alt="Stop motion locks camera, lights, exposure and set before dividing the exposure count into measurable per-frame travel. Flicker or support drift in a test returns to the relevant lock; only a stable test proceeds to production.">
  <figcaption>Check whether the four locks on the left share one settings record, then reproduce each travel segment on the right with a ruler. After a failed test, change one variable and reshoot; do not replace on-set diagnosis with post stabilisation. Original TVCN process diagram, not location footage.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="stop-motion-set-core">
  <img src="/images/diagrams/en/stop-motion-set.svg" width="1280" height="720" alt="Comparison diagram of stop-motion exposure travel and set perspective lines.">
  <figcaption>Compare the perspective lines in <a href="https://animation.tvcn.org/en/article/stop-motion-set/">Stop-motion Set</a>: check whether the scale stays in place after camera, light and exposure are locked, then recount exposures and travel here; a drifting set wastes the move.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Task and answer

The task is to capture a stable, repeatable stop-motion sequence with clear contact, while recording every exposure and change. Count total exposures first, then lock camera, lights, exposure and set. A short test must prove that those conditions survive continuous capture. There is no universal number of millimetres per frame; shot scale, frame rate and an action test determine it.

Use this order: lock conditions, test stability, measure travel, shoot a test, shoot the production section, then review playback. If flicker or support drift appears, return to the relevant lock, change one variable and reshoot. Do not capture the full section first and expect a post plug-in to repair every instability.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Action and duration | Boards, shot list and action notes | Estimating total frames halfway through |
| Delivery frame rate | Project preset, downstream edit and publication spec | Treating 12 fps as the default for every stop-motion shot |
| Camera and lens | Body, lens, focus distance and format settings | Recording only the body model, not focal length and focus |
| Lights and power | Fixture model, dimmer position, power method and flicker test | Writing only LED lamp, with no repeatable setting |
| Set and model | Floor marks, joint range, supports and material notes | Assuming the model returns to the same pose every time |
| Storage and playback | Capacity, naming rule and sequence-review software | Discovering missing frames or wrong interpretation after capture |

Use this workflow for a locked-off camera, controllable lights and a small model or prop. The operator needs a tripod or stable support, a remote capture method, continuous light, measuring tools and frame-by-frame playback. It does not cover moving cameras, large robotic arms or special rigging safety.

## How to do it

### Lock the camera

1. Mark tripod position and orientation, lens focal length, focus distance and composition. Disable or verify any automatic zoom or focus change.
2. Record exposure, white balance, format and shutter-trigger method. If settings live in camera menus, save a settings photograph with the shot.
3. Capture a no-action test and compare frame edges with reference marks. If the image drifts, inspect support, lens rings and trigger vibration before posing the model.

Manual mode is one way to lock conditions, not proof of stability. Continuous exposures must preserve composition, brightness and colour.

### Count frames first

1. Calculate exposures as duration × frame rate. Two seconds at 24 fps requires 48 exposures.
2. Separate exposure count from move count: 48 exposures include the start and end poses, leaving 47 moves between adjacent poses.
3. Divide total travel across the frame intervals and mark acceleration, constant speed and stopping. Measure on the model's plane with a ruler or track scale.

Counting prevents the action from running out of frames before contact. Measuring travel turns a little into a number another operator can reproduce.

### Shoot it twice

1. First capture a short test containing one complete action or at least launch, travel and contact. Its frame rate may differ from production, but record it.
2. Review stability before travel. Repair flicker, composition drift or visible supports before production capture.
3. Capture the production section from the same record. Save settings photographs at intervals and confirm the latest exposure number after any interruption.

A test is not merely a first pass. It uses one record to verify stability and action. If the test changes lamp position, frame rate or lens, production must use the updated record.

### Light and motion

1. Mark every fixture's position, angle, brightness and power; weight the supports so incidental contact does not move them.
2. Capture a no-action lighting test from the target camera and settings. A phone video can reveal some bands, but phone auto-exposure can also create a false impression; judge with the target camera and fixture settings too.
3. Remove hands and supports before moving the model. Change one main joint or prop position at a time, expose according to plan and record actual travel.

Continuous light does not guarantee flicker-free capture, and manual exposure does not stabilise every source. Test the actual fixture, dimmer position, camera and shutter combination.

### Playback and review

1. Play the sequence at the delivery frame rate. Inspect flicker, shake and composition drift before judging whether motion jumps or sticks.
2. Step through contact, hands, supports and deformation. Align footsteps and contacts to the same frame or record an intentional offset.
3. Verify exposure count, endpoints, filename continuity and backup. Reshoot the affected small section for missing frames; never duplicate a neighbouring pose to fill the gap.

## Worked example

Exercise disclosure: the model, travel, equipment and acceptance conditions below demonstrate the process. They are not real lighting, capture-efficiency or client-project measurements. Enter every pass only after performing the work.

Conditions: a wooden block travels right along a horizontal track and stops; 24 fps, 2 seconds, 48 exposures, 1920 × 1080; locked-off camera, continuous light and manual camera settings; total travel 120 mm. The ruler is parallel to the track and marked on the block's movement plane.

| Step | Calculation or action | Result or pass criterion |
|---|---|---|
| 1. Count exposures | 2 seconds × 24 fps | 48 exposures, numbered 1–48 |
| 2. Count moves | 48 exposures include start and end poses | 47 moves between adjacent poses |
| 3. Plan acceleration | f1 to f9: 8 moves × 1 mm | f9 reaches 8 mm |
| 4. Plan the middle | f9 to f17: 8 × 2; f17 to f25: 8 × 3; f25 to f33: 8 × 4 | f17=24, f25=48, f33=80 mm |
| 5. Plan deceleration | f33 to f41: 8 × 3; f41 to f48: 7 moves of 3, 3, 2, 2, 2, 2, 2 mm | f41=104, f48=120 mm |
| 6. Verify totals | 8+16+24+32+24+16 | 120 mm total travel across 47 moves |
| 7. Capture a stability test | Hold model and lights still; capture launch, travel and stop | If drift or bands appear, return to the relevant lock and reshoot |
| 8. Capture production | Move once, expose once and log actual position | Files 1–48 are continuous; model and supports stay out of frame |
| 9. Review acceptance | Play at 24 fps and step through f47 to f48 | Duration is 2 seconds and the stop frame does not overrun |

Final decision: hand the section to edit or sound only after the stability test, 47 travel records, 48 exposures and playback review pass. A change to track length, shot scale or action purpose requires a new travel chart; do not copy the millimetre values.

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| The whole section pulses in brightness | Isolate fixtures and dimmers one at a time | Replace the source or change the shutter combination | Capture a no-action test and compare brightness frame by frame |
| The background drifts while the model is still | Secure the tripod and inspect lens rings | Use heavier support and remark composition | Overlay a fixed reference line |
| Motion jumps | Reduce single-frame travel or add exposures | Adopt a deliberate low-frame-rate style and record it | Compare model positions frame by frame |
| Motion sticks and direction is unclear | Increase travel or remove unnecessary holds | Redraw key contact poses | Play the complete action without sound |
| A hand or support enters frame | Leave frame before triggering | Use a long tool or removable support | Inspect frame edges step by step |
| Foot contact is out of sync | Align contact and record the sound offset | Make non-sync an explicit sound-design choice | Compare frame-burned picture with the sound track |
| Frames are missing or reinterpreted | Check filenames, count and downstream frame rate | Reshoot the affected small section | Verify endpoints and total exposures |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| The image breathes while the model is still | Auto-exposure, auto white balance or a lens ring changes | Lock and record settings, then capture a new no-action test |
| Moving bright bands appear | Fixture, dimmer and shutter produce flicker | Isolate fixtures one by one, keep a controlled comparison, then replace or adjust the source |
| Composition shifts after every exposure | Tripod, trigger or lens support is disturbed | Reinforce support, switch to remote trigger, remark and reshoot the affected section |
| Timing starts fast and ends slow | The travel chart does not distribute acceleration and deceleration | Recalculate travel per interval and reshoot with only travel changed |
| The model springs back incorrectly | Material memory or joints lack position records | Use pose-holding materials and add joint and prop marks |
| A finger flashes at every frame edge | The hand remains during trigger exposure | Withdraw hands and supports, then capture remotely |
| The final film is shorter than planned | Missing frames, duplicates or wrong downstream interpretation | Check numbering and exposure count, reshoot missing intervals and reinterpret the sequence |

## Acceptance checklist

- [ ] Total exposures are calculated from duration and delivery frame rate, with start and end poses defined.
- [ ] Camera, lens, focus, exposure, white balance and trigger method are recorded and locked.
- [ ] Every fixture has position, brightness, power and test records.
- [ ] Per-frame travel is reproducible with the actual ruler or track, and total travel is calculated.
- [ ] A stability test covers launch, travel and stop; failed items were fixed and retested.
- [ ] Hands, supports and temporary marks stay out of production frames.
- [ ] Contact poses and sound are aligned or have a documented design offset.
- [ ] Sequence numbering, exposure count, endpoints and downstream frame rate agree.
- [ ] Shoot records, settings photographs, fixes and backup manifest are complete.

## Reusable output

[Download the stop-motion shoot and exposure record (Markdown)](../../../assets/templates/stop-motion-record.en.md). It covers equipment locks, lighting tests, exposure and travel calculations, the exposure log, continuity checks, fixes and the delivery manifest. Duplicate it for every shot or test section.

## Limits

- The 48 exposures come from 2 seconds × 24 fps, and 47 moves come from adjacent poses. These arithmetic relationships do not require every stop-motion project to use 24 fps.
- The 120 mm and every travel segment are constructed values, not set-scale, capture-speed or model-performance data.
- Travel of 1–4 mm per frame applies only to this example track scale. Actual travel depends on shot, model, action and testing.
- A phone lighting test is a diagnostic clue, not flicker-free certification. Verify with the target camera, shutter and fixture combination.
- Post stabilisation, frame filling and motion blur cannot prove correct set conditions or conceal missing frames, visible hands or false contact.
- Accept on the target sequence, player, downstream frame rate and sound specification. A passing preview is not a deliverable shot.

## Go deeper: for people already shooting

Read [Stop-Motion Motion Blur: Shoot It Twice](https://animation.tvcn.org/article/stop-motion-motion-blur/) for two-pass motion blur, [Stop-Motion Set: Scale and Perspective](https://animation.tvcn.org/article/stop-motion-set/) for set scale and perspective lines, and [Brand Film: Make Them Believe One Sentence](https://formats.tvcn.org/article/brand-film/) when production choices must serve one message.

To see why stop-motion locks physical conditions first, read [Animation History: from cel to 3D](https://context.tvcn.org/en/article/animation-history/) first.

## References and further reading

Kodak material explains the background of film exposure and scanning, the Blender manual checks image-sequence playback and frame-rate concepts, and Britannica checks the background of stop motion as a technique. None supplies measured fixture, camera or track parameters for this example. Passage-level uses appear in the sources and method notes below.

<!-- DEEP_DIVE_END -->



<figure class="article-photo" data-media-id="photo-animation-1979-revolution-motion-capture-1" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-1979-revolution-motion-capture-1-400.webp 640w, /assets/media/derived/photo-animation-1979-revolution-motion-capture-1-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-1979-revolution-motion-capture-1-800.webp" alt="Licensed stock context photo related to Stop Motion: One Frame at a Time (not a test of this page)" width="1280" height="718" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Stop Motion: One Frame at a Time. <span class="media-credit">Photo: iNK Stories · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-1979-revolution-motion-capture-4" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-1979-revolution-motion-capture-4-400.webp 640w, /assets/media/derived/photo-animation-1979-revolution-motion-capture-4-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-1979-revolution-motion-capture-4-800.webp" alt="Licensed stock context photo related to Stop Motion: One Frame at a Time (not a test of this page)" width="1280" height="718" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Stop Motion: One Frame at a Time. <span class="media-credit">Photo: iNK Stories · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
## Sources and method notes

- [S50] [Kodak: Motion Picture](https://www.kodak.com/en/motion/home). The source entry carries forward the site's 2026-11-26 access record; the use mapping was updated on 2026-11-28. Checks background concepts in film exposure, specifications and scanning. Film material is not treated as digital-camera, LED-dimmer or shutter documentation and does not verify this example's lighting stability. · [Archived snapshot](https://web.archive.org/web/20261213030512/https://www.kodak.com/en/motion/home/)
- [S62] [Blender Official Manual](https://docs.blender.org/manual/en/latest/). The source entry carries forward the site's 2026-11-26 access record; the use mapping was updated on 2026-11-28. Checks image sequences, timelines, frame rates and frame-by-frame playback. It does not prescribe set lighting, model travel or capture efficiency. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S12] [Britannica: Animation](https://www.britannica.com/art/animation). The source entry carries forward the site's 2026-11-26 access record; the use mapping was updated on 2026-11-28. Checks stop motion as a frame-by-frame technique. It does not support this page's equipment choices, millimetre travel or acceptance thresholds. · [Archived snapshot](https://web.archive.org/web/20261118021235/https://www.britannica.com/art/animation)

Method note: the lock order, travel calculations and record fields are a reusable TVCN constructed exercise. No shoot-day, shot-count or client-project total is claimed. Test results must come from actual work; the article's pass criteria are not presented as completed measurements.

<!-- SOURCES_END -->

