---
id: post.sound.sound.en
site: post
type: article
lang: en
route_role: core
translation_key: post.sound.sound
translation_status: reviewed
translation_reviewed: 2026-11-28
title: "Sound: Dialogue First, Music Later"
summary: "Make every line intelligible without subtitles, then build continuous ambience, and only then introduce music. If one layer masks another, return to the masked layer."
slug: sound
aliases: [sound]
canonical_site: post
canonical_path: /en/article/sound/
status: published
difficulty: beginner
stage: edit
format: short-film
tools: []
authors: ["TVCN Post Desk"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/en/sound.svg
diagram_alt: "Sound workflow: repair dialogue intelligibility, sustain ambience, approve the no-music version, then add music and run three playback checks."
diagram_caption: "Check whether dialogue works without subtitles before adding space and music; if music masks consonants or ambience drops out, return to that layer. Original TVCN process diagram, not a measured interface."
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
depth: deep
deep_minutes: 9
related: [post.editing.sound-bridge, post.sound.sound-post, shoot.camera.axis-line]
sources:
- S27
- S35
test_context: "Review method: check the operating conditions and acceptance actions layer by layer. The example uses a fictional 45-second sequence at 24 fps and 48 kHz; no client screening, audience data or software rerun is claimed."
known_failures: "Check explicitly for music masking consonants, metallic denoise artefacts, ambience dropping to zero at cuts, mismatched room tone, a weak no-music structure, and confusing audio-only order."
verified: 2026-11-28
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="sound-core">
  <img src="/images/diagrams/en/sound.svg" width="1280" height="720" alt="Sound workflow: repair dialogue intelligibility, sustain ambience, approve the no-music version, then add music and run three playback checks.">
  <figcaption>Check whether dialogue works without subtitles before adding space and music; if music masks consonants or ambience drops out, return to that layer. Original TVCN process diagram, not a measured interface.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-sound-deep-check">
  <img src="/images/diagrams/en/post-sound-check-en.svg" width="1280" height="720" alt="Sound: Dialogue First, Music Later three-step field check diagram">
  <figcaption>Compare these three checks before starting: Lock the reference; Listen to dialogue alone. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

The job is not to make every second noisy. It is to let the audience understand the voice, believe the space, and then feel the emotion. Work in a fixed order: dialogue repair and intelligibility, ambience continuity, the no-music structure, music and deliberate space, then three playback checks. Music enters only after the layer below it works. If consonants become less clear when music arrives, remove or rework the music instead of stacking more processing.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| A picture version can be locked | Sequence version, reference filename and duration | Judging sound while picture keeps changing |
| Dialogue has complete source handles | Waveform, source in and out, alternate takes | Stretching half a word or asking denoise to restore a clipped consonant |
| Each space has matching ambience | Sound log, mic position and gain notes | Filling one room with another room's tone |
| Music can be muted for a baseline | Bus mute and automation bypass | Filling the track first, then raising everything |
| Delivery loudness and true-peak limits are known | Written delivery specification or platform requirement | Treating intelligibility as one loudness number |
| A repeatable monitoring path exists | Headphones, speakers and target playback device | Approving bass and consonants on laptop speakers only |

Use this order for dialogue scenes, interviews, narration and early short-film mixes. First align media, frame rate, sample rate and reference picture. If location speech is truly unintelligible, find an alternate take, re-record or use ADR; subtitles and music are not substitutes for the voice.

## How to do it

1. Lock the reference. Record sequence frame rate, start timecode, duration, audio sample rate, picture version and monitoring device. Save a baseline containing only dialogue and ambience.
2. Listen to dialogue alone. Mark unclear words, clipped endings, plosives, sibilance, cloth noise and sudden level changes by line. Separate continuous noise, intermittent noise and voice flaws before choosing a tool.
3. Replace the source before processing. Prefer a more complete alternate take. When only one take exists, treat local noise, plosives or sibilance conservatively. Compare before and after immediately for metallic tone, missing breath or softened word onsets.
4. Build continuous ambience. Use tone from the same space, mic position and gain. Cover dialogue gaps and join sections with short crossfades so the floor does not suddenly fall to zero.
5. Watch the structure without music. Play from the start and mark the first loss of interest, unclear information or missing emotional change. Repair picture, pause or audible action instead of hiding the gap with score.
6. Give music a job. Use it for a turn, decision, time change or ending. Establish hierarchy with bus mute and automation before fine balance. Music is not a constant wallpaper.
7. Keep purposeful space. Remove music with no task and let ambience, breath, action or silence carry pressure. If a scene becomes clearer without a cue, keep the no-music version.
8. Run three checks. Listen with eyes closed for people, place, action and order. Watch muted for lip and action sync. Then watch normally at the reference volume and log every moment that makes you want to change it.

Dialogue first, space second and music last keeps later layers from disguising earlier faults. Reversing the order makes it impossible to tell whether the voice, room or score needs rework.

## Worked example: layering a 45-second kitchen dialogue

Conditions: fictional kitchen dialogue, 45 seconds, 24 fps non-drop-frame, 48 kHz audio, sequence start 00:00:00:00. It contains six lines, one 30-second room-tone recording and one 45-second music candidate. People, lines, software and project are teaching constructs, not client media or test records.

| Step | Calculation or action | Result |
|---|---|---|
| 1 | 45 seconds × 24 fps = 1080 frames; mute music and listen to all six lines | A no-music baseline isolates the problems to D04's first consonant and D06's ending |
| 2 | Replace D04 with the alternate take that has the complete onset; restore D06's source handle and natural breath | No word stretching; lip sync and picture rhythm still need checking |
| 3 | Use RT01 from the same kitchen setup under eight dialogue gaps | Continuous floor; test a 6-frame crossfade at each join, equal to 0.25 seconds |
| 4 | Mark two genuine energy changes in the no-music version: the decision at 18 seconds and the exit at 41 seconds | Music enters only near those points; elsewhere use ambience or silence |
| 5 | Start with 6 dB of music-bus attenuation under dialogue, then refine by ear; keep the instrumental passage without voices | 6 dB is only this example's starting point; acceptance depends on clear consonants |
| 6 | Compare A/B with identical picture, dialogue and ambience; the only variable is music bus on or off | If B is less clear, remove or re-automate the music without also changing denoise or picture |

Calculation: 6 frames ÷ 24 fps = 0.25 seconds. This verifies timeline length and placement, not a universal denoise setting or music level. The decision is to restrict music to the areas around 18 and 41 seconds and keep two voice-free spaces. If D04 has no complete alternate, or the delivery specification rejects the current loudness, return to dialogue repair and final mixing as separate jobs.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 45, 45, 24, 48, 00, 00 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table: judge which layer to revisit

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Dialogue works alone but blurs when music enters | Remove music or rework its attenuation under speech | Move the cue between lines or use a less midrange-heavy passage | A/B changes only music; compare onsets and endings line by line |
| Denoise sounds cleaner but metallic | Reduce processing and restore some natural floor | Use a better source or treat only the local fault | Compare breath, sibilance and space at matched level |
| One line is buried while others are clear | Find an alternate or treat that line locally | Re-record or use ADR | Listen to the line with its surrounding breath, not in isolation only |
| The room seems to stop breathing at a cut | Fill with matching ambience and crossfade stable waveform | Extract a stable floor from a long take in the same setup | Watch muted, then listen across the cut |
| The scene drags until music starts | Return to picture information, pause or audible action | Remove repeated dialogue or extend a purposeful reaction | Compare the first boredom timecode in the no-music version |
| Every line needs a volume change | Check line-to-line jumps, plosives and compression first | Then check monitoring and playback loudness | Log the jump and process by line rather than by whole scene |
| A silence feels uncomfortable | Decide whether it is tension or missing information | Add a real action, breath or line to restore causality | Eyes closed: can the listener say what the person is waiting for? |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| A negation disappears under lyrics | Music masks the consonant in frequency and dynamics | Remove the cue first, then automate the bus or choose another passage |
| Denoised speech sounds underwater | Global processing removes voice detail with the noise | Restore the original and use lighter local treatment |
| A plosive is gone but the word is shorter | The repair band is too wide or the syllable was cut | Use low-cut, de-plosive and a complete source handle instead of cutting the word |
| A cut sounds like the room stopped breathing | Shared ambience falls to zero at the picture cut | Add matching tone and crossfade at stable waveform |
| Two locations sound identical | Tone comes from different spaces or mic conditions | Separate ambience by scene and use matched or re-recorded material |
| The story collapses without music | Picture carries no information change or emotional turn | Repair pacing and action before deciding whether music is needed |
| Eyes closed, the next event is impossible to follow | Key actions are silent and order depends on picture | Add genuine action sound or adjust sound revelation without defaulting to narration |

## Acceptance checklist: Three checks

- [ ] Reference picture, sequence settings, audio version and the round's single variable are recorded.
- [ ] Every line is intelligible without subtitles; names, numbers, negations and endings survive.
- [ ] Processing introduces no obvious metallic tone, missing breath or softened syllables.
- [ ] Ambience stays continuous through each scene without sudden silence or timbre jumps.
- [ ] The no-music version works, and each music cue has a stated information or emotion task.
- [ ] At least one voice-free space has a narrative purpose rather than being forgotten.
- [ ] Eyes-closed, muted-picture and normal viewing checks pass, with problem timecodes logged.
- [ ] Delivery loudness and true peak are measured separately against the target specification.

## Reusable output: Extend the workflow

Download the sound-layering record. It keeps dialogue faults, ambience sources, music tasks, A/B conditions and rework decisions on one sheet for each scene or mix round.

<a href="../../../assets/templates/sound-record.en.md" download>Download the sound layering and verification record (Markdown)</a>

## Boundary and Limits

- This page covers the order from edit to premix, not final mixing, spatial design, ADR direction or delivery certification.
- The 45 seconds, 6-frame fades, 6 dB attenuation and 30-second ambience are example settings, not universal values for every voice, room or platform.
- Intelligibility without subtitles is not the same as passing BS.1770 loudness or true-peak tests; final numbers must come from the delivery specification.
- The example claims no client screening, comprehension gain, equipment comparison or software rerun. It demonstrates how to record decisions.
- Avid material confirms common timeline audio entry points; it is not an independent evaluation of a denoise algorithm or music balance.



<figure class="article-photo" data-media-id="photo-post-blue-yeti-nano-microphone-5" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-blue-yeti-nano-microphone-5-400.webp 640w, /assets/media/derived/photo-post-blue-yeti-nano-microphone-5-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-blue-yeti-nano-microphone-5-800.webp" alt="Licensed stock context photo related to Sound: Dialogue First, Music Later (not a test of this page)" width="1280" height="718" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Sound: Dialogue First, Music Later. <span class="media-credit">Photo: Kent Madsen · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-the-sound-engineers" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-the-sound-engineers-400.webp 640w, /assets/media/derived/photo-post-the-sound-engineers-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-the-sound-engineers-800.webp" alt="Licensed stock context photo related to Sound: Dialogue First, Music Later (not a test of this page)" width="1280" height="857" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Sound: Dialogue First, Music Later. <span class="media-credit">Photo: bekassine... · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
Read [Copyright chain: copyright, contract, music](https://context.tvcn.org/en/article/deep-copyright-chain/) upstream, [Motion Rhythm: Music Beats and Frames](https://animation.tvcn.org/en/article/mg-rhythm/) downstream and [Dialogue Mixing: Clarity, Natural Dynamics and Masking](https://post.tvcn.org/en/article/mix-dialogue/) sideways.

## References and further reading

- [S27] [ITU-R BS.1770: Loudness and True Peak](https://www.itu.int/rec/R-REC-BS.1770/en) — Accessed 2026-11-28. Used to distinguish programme loudness and true peak from dialogue intelligibility; it does not validate music balance, denoise strength or the example's creative decisions. · [Archived snapshot](https://web.archive.org/web/20261201231935/https://www.itu.int/rec/R-REC-BS.1770/en)
- [S35] [Avid: Resource Center](https://www.avid.com/resource-center) — Accessed 2026-11-28. Used to check timeline, audio clip, automation and mixing entry points; feature names and linking behaviour require version-specific review. · [Archived snapshot](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)

<!-- SOURCES_END -->

