---
id: animation.2d.animation-lip-sync.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.2d.animation-lip-sync
translation_status: reviewed
translation_reviewed: 2026-11-28
title: "Lip Sync: Close on Consonants, Open on Vowels"
summary: "Split locked dialogue into closed, open, round and wide mouth groups, align closed consonants with their release, then connect vowels and late expression; includes a constructed 72-frame example, decision table and downloadable record."
slug: animation-lip-sync
aliases: [animation-lip-sync, lip sync, mouth chart]
canonical_site: animation
canonical_path: /en/article/animation-lip-sync/
status: published
difficulty: intermediate
stage: post
format: animation
tools: []
authors: ["TVCN Animation Desk"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/en/animation-lip-sync.svg
diagram_alt: "Lip sync starts with locked audio and four mouth groups: closed, open, round and wide. Closed consonants align with their release before vowels connect them; eyes and head follow later, and both muted and audible reviews must pass."
diagram_caption: "Check whether waveform closure marks align with lip closure and release, then verify that expression arrives after the mouth. Any dialogue or audio revision requires new mouth timing, not only an expression move. Original TVCN timing diagram, not speech-recognition or motion-capture data."
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.timing.animation-timing, formats.brand.brand-film]
sources:
- S63
- S62
- S59
test_context: "Review method: timeline, keyframe, layer and audio-preview terminology checked against public Toon Boom, Blender and After Effects documentation; a constructed 72-frame line checks workflow clarity. No speech-recognition accuracy, performer lip test or client-shot test is claimed."
known_failures: "Common failures: cutting a shape for every letter, closed consonants placed before or after release, long vowel holds that look like chewing, eyes landing with the mouth, a nod on every word and reused timing after an audio replacement."
verified: 2026-11-22
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="animation-lip-sync-core">
  <img src="/images/diagrams/en/animation-lip-sync.svg" width="1280" height="720" alt="Lip sync starts with locked audio and four mouth groups: closed, open, round and wide. Closed consonants align with their release before vowels connect them; eyes and head follow later, and both muted and audible reviews must pass.">
  <figcaption>Check whether waveform closure marks align with lip closure and release, then verify that expression arrives after the mouth. Any dialogue or audio revision requires new mouth timing, not only an expression move. Original TVCN timing diagram, not speech-recognition or motion-capture data.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-animation-lip-sync-deep-check">
  <img src="/images/diagrams/en/animation-animation-lip-sync-check-en.svg" width="1280" height="720" alt="Lip Sync: Close on Consonants, Open on Vowels three-step field check diagram">
  <figcaption>Compare these three checks before starting: Record the sound file; Listen first for closures and plosive releases. If any item is off, redo it before moving on.</figcaption>
</figure>

## Task and answer

The task is to turn one locked voice track into a performant, reviewable mouth-timing chart while eyes, head and body follow the language rather than acting as a per-letter metronome. Confirm the audio version and language, then map the voice into closed, open, round and wide mouth groups. Align closed consonants such as m, b and p with closure and release first, connect vowels next, and add late expression last.

Closure timing, stress and reaction usually tell the audience that the character is speaking more clearly than lip detail. Do not cut a new shape for every letter or treat four mouth groups as a universal language standard. The final record must include audio version, transcript, closure frames, mouth changes and expression offsets.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Locked audio and version | Sound file, timeline, filename and version record | Starting mouth work while dialogue can still change |
| Language and pronunciation | Transcript, native-language review or performer confirmation | Applying English phoneme assumptions to every language |
| Frame rate and range | Shot list, timeline and downstream output specification | Letting preview speed decide mouth frames |
| Character mouth design | Character design, model limits and side reference | Inventing a new mouth from frame to frame |
| Shot scale and visibility | Composition, character size and target player | Adding tiny changes invisible outside a close-up |
| Expression and head layers | Eye, brow, head and body layer list | Landing mouth, eyes and head together |
| Review method | Muted shape review, audible sync review and target player | Judging only mouth stills without release or stress |
| Language and performance goal | Dialogue director, character state and scene purpose | Chasing phoneme accuracy while ignoring the character |

Use this workflow for 2D or 3D character animation with locked dialogue, basic mouth designs and frame-by-frame playback. The animator needs waveform display, frame numbers, audio versions and separate expression layers. It does not replace voice performance, speech recognition, facial motion capture or sign language. Off-screen dialogue and singing need separate visibility and rhythm decisions.

## How to do it

### 1. Lock the sound and listen for three event types

1. Record the sound file, sample rate, shot start, frame rate and total frames in the shot record.
2. Listen first for closures and plosive releases, then vowel length, then sentence stress and pauses.
3. Mark closure candidates against the transcript. Ask the performer about unclear reductions instead of letting automatic transcription guess.
4. Save a marked reference audio clip or screenshot so every mouth frame can return to the same event.

Listening for release before drawing separates the closed event from the release event. Frame numbers only have meaning after the audio is locked.

### 2. Build four basic mouth groups

1. Closed: the lips meet for sounds that require a real closure in the chosen language.
2. Open: the jaw drops clearly for low vowels and some open vowels.
3. Round: the lips round and project for rounded vowels.
4. Wide: the mouth corners spread for spread vowels; add one neutral shape when needed.
5. Save a front, side or three-quarter reference for each group and record jaw, lip and facial-deformation limits.

### Four mouth shapes: closed, open, round, wide

The four groups are a simplified character-design map, not a complete phoneme chart. Choose the closest readable shape for each sound instead of sacrificing character consistency to phoneme count. A simple style may use closed, open and neutral only, but closure still aligns with release.

### 3. Place closures before connecting vowels

1. Place a true lip closure shortly before each candidate release and hold it for at least one project frame.
2. Open at the release. Longer vowels may hold longer, but shape still follows performance and character limits.
3. Keep at least one readable vowel between adjacent closures; do not cut a shape at every letter boundary.
4. For plosives, inspect closure, brief pressure and release so the mouth does not open early or late.
5. Play muted to check whether one character appears to speak. If the line is unreadable, return to the mouth map instead of hiding it with expression.

One frame of closure is an operating start, not a fixed duration at every frame rate. Low frame rates and fast reductions may not show every sound; preserve closure contrast and sentence stress first.

### 4. Delay expression and give the head one sentence action

1. Let the mouth lead. Start with eyes and brows 2–4 frames later and the head a little later still.
2. Give one sentence one main head action, such as looking at the other character, lowering or turning slightly. Stress can trigger it, but do not nod on every word.
3. Stop the mouth first at line end, then let gaze and head settle. During pauses, keep the character listening or thinking.
4. Record blinks, breaths and cloth offsets separately rather than sharing mouth keyframes.

Expression explains how something is said; mouth shapes explain what is said. Exact synchrony looks like a sticker, while excessive delay becomes an afterthought. Adjust both to shot scale.

### 5. Review in two modes and control revisions

1. Play continuously without sound to inspect mouth variety, character consistency, open-close rhythm and line-end state.
2. Play with sound to check closure release, stress, pauses and expression sentence by sentence.
3. Check again in the target player at the delivery frame rate so preview speed cannot create false sync.
4. When dialogue, audio edit or shot start changes, mark the old chart obsolete. Rebuild sound events before migrating reusable mouth art.

## Worked example

Exercise disclosure: the line, frames and offsets below demonstrate the method. They are not speech-recognition output, performer lip data or a client shot.

Conditions: English line Meet me by the map., 3 seconds, 24 fps, 72 frames, medium close-up; four mouth groups plus one neutral transition. Audio and shot are locked, with time reserved for expression to settle at line end.

| Step | Calculation or action | Verifiable result |
|---|---|---|
| 1. Calculate the range | 3 seconds × 24 fps | 72 frames, numbered 1–72 |
| 2. Mark closure events | m in Meet at f1; m in me at f12; b in by at f24; m in map at f42; p at f54 | Five closure candidates have frame numbers |
| 3. Place closure and release | f1–f2 closed, wide release at f3; f12–f13 closed, wide release at f14; f24–f25 closed, open-wide release at f26 | The first three closures close before opening beside the candidate release |
| 4. Connect vowels and pause | Open-wide f26–f35; neutral transition for the f36–f41; f42–f43 closed, open at f44; hold open through f53 | The reduction in by the has a readable transition and map has a sustained vowel |
| 5. Finish the line | f54–f55 closed and hold through f72, with only performance-necessary variation | The final p closes without continued chewing |
| 6. Add expression offsets | Gaze lands at f27 after the f24 stress; head starts a small turn at f29; both settle after f59 | Eyes lag 3 frames, head follows the mouth, and action serves the sentence |
| 7. Review in two modes | Muted shape review, then audible check of five releases and the ending | Keep sentence-level passes, failures and retests rather than approving stills |

Final decision: proceed to final paint and output only when all five closures remain legible at the target frame rate and expression does not anticipate the language. If the reduction in by the is unclear, ask the performer and rebuild f24–f41; faster expression cannot hide incorrect mouth timing.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 3, 24, 72, 1, 3, 24 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Every letter has a shape but the mouth chews | Merge adjacent sounds into readable closure and vowel changes | Simplify to three mouth groups | Retell the line from muted shape rhythm |
| Closure release is consistently half a beat off | Re-time closure and opening against release points | At low frame rates preserve closure contrast and remove minor sounds | Mark early or late events while listening |
| Accurate mouth shapes still look dubbed | Delay gaze and head reaction after stress | Reduce lip detail and add one sentence-level expression | A/B compare only the expression offset |
| The head nods on every word | Remove per-letter actions and keep one sentence action | Move stress response to gaze or shoulders | Count head actions in muted playback |
| The design supports only two mouth shapes | Use closed and open with a neutral transition | Add either one round or one wide shape | Check whether closure contrast survives the whole line |
| Audio changed but duration barely moved | Re-mark releases and invalidate the old chart | Migrate only unaffected mouth art | Compare old/new waveforms and endpoints |
| A fast reduction is unclear | Ask the performer and preserve sentence stress | Slow the performance or reduce mouth changes | A native-language reviewer retells the words |
| Muted review passes but audible sync fails | Rebuild mouth timing from sound events | Move shot start and migrate expression with it | Review both modes on the same version |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| The mouth moves constantly but no words read | Letter-by-letter cuts lack readable closures and vowel holds | Merge changes, preserve closure contrast and main vowels, then retell muted |
| The lips open before the plosive is heard | Opening was placed at the letter centre instead of the sound release | Close before release, open on release and retest each sentence |
| Vowels drag and the mouth chews | Mouth shapes are held like poses instead of following sound length | Shorten holds, exit before the next consonant and retain character state |
| Mouth timing is accurate but eyes know first | Expression lands with or before the mouth, ignoring stress timing | Delay gaze 2–4 frames and head further, then A/B only the offsets |
| The head acts like a per-letter metronome | Every word has a key action instead of one sentence intention | Remove excess motion and keep one main gaze or head turn |
| The character's mouth changes identity each frame | No reference shapes; lip, jaw and registration drift | Return to four reference groups, stabilize registration and allow only needed deformation |
| All timing shifts after an audio replacement | Sound events changed but old frames and offsets were reused | Mark the chart obsolete, re-mark releases and migrate reusable shapes |
| Preview sync changes after export | Downstream changes sequence frame rate or audio start | Keep the range, verify 24 fps interpretation and audio offset, then recheck endpoint events |

## Acceptance checklist

- [ ] Audio version, transcript, language, frame rate, shot start and range are locked.
- [ ] Closed, open, round and wide groups have references and documented design limits.
- [ ] Closed consonants have closure, hold and release frames legible at the target rate.
- [ ] Vowel length follows sound without pointless holds or letter-by-letter cuts.
- [ ] Eyes, brows and head follow the mouth with offsets recorded in frames.
- [ ] Each sentence has one main head action and no per-letter nodding.
- [ ] Muted review communicates mouth rhythm and character consistency.
- [ ] Audible review passes closure release, stress, pauses and line endings sentence by sentence.
- [ ] Audio or shot-start changes invalidate the old chart and trigger retiming.
- [ ] The record contains sound events, mouth timing, fixes and retest results.

## Reusable output

[Download the lip-sync sound-event and expression-timing record (Markdown)](../../../assets/templates/animation-lip-sync-record.en.md). It covers sound versions, four mouth groups, closure events, sentence timing, expression offsets, two-mode review, fixes and acceptance. Duplicate it for each line and create a new version after an audio change.

## Limits

- Four mouth groups are a simplified design map, not a complete phoneme chart or a universal language rule. Confirm each language with native-language review and character design.
- m, b and p are the closed consonants in this English example; other languages do not necessarily share the same sound system or articulation.
- The 72 frames come from 3 seconds × 24 fps. Frame numbers are a constructed exercise, not performer recordings, recognition-accuracy data or client-shot results.
- One frame of closure and a 2–4-frame gaze delay are debugging starts, not fixed answers for every frame rate, shot scale or character style.
- Fast reductions, singing, off-screen speech and extremely simple characters may need different strategies. This article does not replace voice performance, facial motion capture or sign language.
- Official documentation checks software terminology, not sync or performance quality. Accept on locked audio, target frame rate, target player and delivery specification.

## Go deeper: for people already shooting

Carry the mouth chart into production with performance principles, action timing and shot purpose. Read [The Twelve Principles: Use One at a Time](https://animation.tvcn.org/article/animation-principles/) when choosing the principles a line should emphasise, [Timing in Animation: The Weight Lives Between Two Keys](https://animation.tvcn.org/article/animation-timing/) when shaping weight between poses, and [Brand Film: Make Them Believe One Sentence](https://formats.tvcn.org/article/brand-film/) when dialogue must serve one message and one change.

<!-- DEEP_DIVE_END -->



<figure class="article-photo" data-media-id="photo-animation-3d-medical-animation-corona-virus" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-3d-medical-animation-corona-virus-400.webp 640w, /assets/media/derived/photo-animation-3d-medical-animation-corona-virus-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-3d-medical-animation-corona-virus-800.webp" alt="Licensed stock context photo related to Lip Sync: Close on Consonants, Open on Vowels (not a test of this page)" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Lip Sync: Close on Consonants, Open on Vowels. <span class="media-credit">Photo: https://www.scientificanimations.com · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-18" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-18-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-18-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-18-800.webp" alt="Licensed stock context photo related to Lip Sync: Close on Consonants, Open on Vowels (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Lip Sync: Close on Consonants, Open on Vowels. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
## References and further reading

- [S63] [Toon Boom official documentation](https://docs.toonboom.com/). The source entry carries forward the site's 2026-11-26 access record; the use mapping was updated on 2026-11-28. Checks 2D timeline, keyframe, drawing, layer and audio-preview terminology. Software features are not phoneme-mapping or performance-aesthetic standards. · No public snapshot (checked 2026-12-16)
- [S62] [Blender Official Manual](https://docs.blender.org/manual/en/latest/). The source entry carries forward the site's 2026-11-26 access record; the use mapping was updated on 2026-11-28. Cross-checks keyframe, deformation, animation and image-sequence concepts. It does not prove this line's sync result or represent speech-recognition capability. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe After Effects official guide](https://helpx.adobe.com/after-effects/user-guide.html). The source entry carries forward the site's 2026-11-26 access record; the use mapping was updated on 2026-11-28. Checks layer timing, audio preview and downstream output. It does not support this article's closure frames, expression offsets or language judgements. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

Method note: the four mouth groups, sound-event chart and expression offsets are a reusable TVCN constructed exercise. No client-line, performer-count or recognition-accuracy claim is made. Frame numbers explain the sequence; actual projects require locked sound and native-language review.

<!-- SOURCES_END -->

