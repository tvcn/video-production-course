---
id: post.editing.mix-dialogue.en
site: post
type: article
lang: en
route_role: core
translation_key: post.editing.mix-dialogue
translation_status: reviewed
translation_reviewed: 2026-11-28
title: "Dialogue Mixing: Clarity, Natural Dynamics and Masking"
summary: "Anchor intelligibility and dynamics to a reference line, then resolve music and ambience masking. Cross-check headphones, phone and laptop without turning listening settings into standards."
slug: mix-dialogue
aliases: [mix-dialogue, dialogue mixing, intelligibility, dynamics, masking, playback devices]
canonical_site: post
canonical_path: /en/article/mix-dialogue/
status: published
difficulty: intermediate
stage: post
format: dialogue
tools: [audio, edit]
authors: ["TVCN Post Desk"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/en/mix-dialogue.svg
diagram_alt: "Dialogue premix flow: lock a reference line, repair intelligibility, preserve natural dynamics, resolve music and ambience masking, then cross-check three device types."
diagram_caption: "First check whether the reference line works without subtitles, then whether music or ambience masks word starts. Conflicting device results send you back to dialogue and masking, not to a universal loudness claim."
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
depth: deep
deep_minutes: 9
sources: [S106, S109, S88]
related: [post.sound.sound, post.sound.loudness, post.accessibility.multilingual-subtitles]
test_context: "Checked by line-level intelligibility, single-variable A/B, device cross-checks and timecode records. The example is a fictional 60-second, 24 fps, 48 kHz premix; no audience data, specific software rerun or platform measurement pass is claimed."
known_failures: "Check deliberately for flattened performance from line-by-line levelling, heavy compression, consonants masked by music or ambience, missed words on phone, harsh headphones, contradictory device results, automation following the wrong word starts, and premix peaks mistaken for delivery loudness."
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="mix-dialogue-core">
  <img src="/images/diagrams/en/mix-dialogue.svg" width="1280" height="720" alt="Dialogue premix flow: lock a reference line, repair intelligibility, preserve natural dynamics, resolve music and ambience masking, then cross-check three device types.">
  <figcaption>First check whether the reference line works without subtitles, then whether music or ambience masks word starts. Conflicting device results send you back to dialogue and masking, not to a universal loudness claim. Original TVCN flow diagram, not a measured interface.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-mix-dialogue-deep-check">
  <img src="/images/diagrams/en/post-mix-dialogue-check-en.svg" width="1280" height="720" alt="Dialogue Mixing: Clarity, Natural Dynamics and Masking three-step field check diagram">
  <figcaption>Compare these three checks before starting: Lock the baseline; Choose a reference line. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

A dialogue premix should not make every line equally loud. It should make a reference line intelligible, preserve emotional variation, and keep words intact when music and ambience arrive. Repair intelligibility first, retain natural dynamics next, then resolve masking; A/B every added layer. Headphones, phone and laptop reveal different faults, but listening volumes and attenuation values belong to the project, not to a universal standard.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Picture and dialogue can be locked | Sequence version, source names and alternate-take list | Riding levels while the picture keeps changing |
| A natural reference line exists | Choose complete words, natural level and distance | Anchoring to the loudest or quietest line |
| Intelligibility and tone can be separated | Listen without subtitles; log missed words, dullness and harshness | Sending every tonal problem to noise reduction or EQ |
| Dialogue, music and ambience are separable | Track routing and bus automation | Repeatedly pulling a mixed master and damaging every layer |
| Word starts and endings have handles | Source handles, edit points and fades | Hiding clipped consonants or breaths with fades |
| Three device types can be repeated | Headphone, phone and laptop models and playback paths | Approving on one device or changing volume constantly |
| Dynamics can be bypassed | Save untreated version and automation snapshot | Hearing only the processed version and forgetting the natural dynamics |

Use this from edit through premix for interviews, dialogue scenes, narration and documentary shorts. First unify sample rate, routing and reference picture. If a source line is missing words or badly distorted, replace it, record a pickup or use ADR rather than compression and music.

## How to do it

1. Lock the baseline. Record picture, dialogue, music, ambience and device versions; save dialogue without music or extra effects so comparisons start from the same state.
2. Choose a reference line. Pick natural distance, complete word boundaries and clear information; listen twice without subtitles. Judge normal and soft lines against it instead of chasing one fixed level.
3. Repair intelligibility. Mark missed words, plosives, clothing noise, steady noise and sibilance line by line. Replace incomplete sources first, treat local faults conservatively, then confirm consonants and breaths survive.
4. Keep natural dynamics. Use clip gain to bring obvious jumps toward the reference range while retaining whispers, emphasis and pauses. Consider local dynamics only for genuinely uncontrolled peaks, with a bypass comparison.
5. Add ambience. Lay matched, continuous room tone and keep it stable under speech. If it masks word starts, change its source or spectral space before raising dialogue.
6. Add music and find masking. Toggle music by section and mark lyrics, synths or drums covering consonants. First move, thin or automate the music before adding more dialogue processing.
7. Cross-check devices. Use the same file and playback path on headphones, phone and laptop. Revisit the reference and hardest line on each, log timecodes and treat disagreements as evidence rather than a vote.
8. Save and hand off. Retain dialogue, music and ambience stems with automation; record project-specific settings, device findings and open faults. Final loudness, true peak, channels and mastering belong to sound post.

Clarity comes before dynamics, and dynamics before masking, because each added layer changes the previous one. Raising dialogue whenever music enters flattens the performance. Identify which layer covers the word before making the smallest effective change.

## Worked example: a 60-second two-person premix

Conditions: fictional 60-second, 24 fps, 48 kHz sequence with six dialogue lines, matched ambience and a candidate song with lyrics. D02 is the reference. Clip gain, a 6 dB music reduction, 20/250 ms automation timing and roughly half phone volume below are teaching assumptions, not software defaults or universal standards.

| Step | Calculation or action | Result |
|---|---|---|
| 1 | 60 seconds × 24 fps = 1440 frames; listen twice to D02 without subtitles | Its word starts, negation and ending are complete, so it becomes the normal anchor |
| 2 | D01 is soft and D04 loud relative to D02; compare peaks and perception, then use clip gain | Correct jumps without forcing all six lines to one height |
| 3 | D03 has a plosive and ambience masks D05's "not"; inspect alternate takes and handles first | Treat D03 locally and replace D05 with a complete source; keep natural breaths |
| 4 | Add matched ambience; D05's word is missed again at 00:00:31:12 | Classify ambience masking instead of raising dialogue again |
| 5 | Lower ambience around 31 seconds and inspect word starts | D05 is intelligible, ambience stays continuous and never drops to silence |
| 6 | When music enters, D02 and D06 consonants blur; try a 6 dB music reduction under speech | Log the affected timecodes; 6 dB is only this round's starting point |
| 7 | Start automation about 20 ms before the music meets the word and recover about 250 ms after it ends; refine line by line | Avoid an abrupt return; A/B determines the actual values, not a default preset |
| 8 | Play the same premix on headphones, phone at roughly half volume and laptop; log all three results | D06 still fails on phone, so revise the music arrangement; headphone harshness returns to sibilance/dynamics |

Keep the natural loud and soft moments, move the problem music passage and rebuild automation. Do not use master gain to compensate every device. If D06 has no clearer source, or every device needs a large dialogue boost, record a pickup/ADR or change the music rather than compressing further.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 60, 60, 24, 48, 2, 6 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| One soft line is fully intelligible | Clip-gain it toward the reference range | Check distance and microphone differences | Play beside the reference and retain emotional intensity |
| One loud line has uncontrolled peaks | Treat local peaks or replace the take | Use conservative dynamics with bypass | Word starts, endings and breaths remain complete |
| Music erases a negation | Remove or rebuild automation for that music passage | Use a less lyric-dense, spectrally thinner arrangement | Toggle music and transcribe the key word |
| Continuous ambience masks a whisper | Change the source or automate that passage | Find a more complete source for the whisper | Audio-only check keeps words clear and ambience stable |
| Phone works, headphones hurt | Inspect sibilance, plosives and local peaks | Reduce residual harshness from treatment | Same file on both devices with timecodes |
| Headphones work, phone misses words | Inspect midrange masking and lyrics | Repeat on the real phone and change the arrangement | Fixed playback path and approximate volume, twice |
| Every line needs a large boost | Stop compensating; inspect sources and routing | Pickup, ADR or rebuild music/ambience | Confirm the no-music baseline already works |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Dialogue is loud but lyrics remain unclear | Master gain raises masking instead of resolving spectral conflict | Revert master gain; change music, ambience or source dialogue |
| Six flat lines with no emotion | Dynamic consistency was mistaken for level consistency | Restore clip gain and repair only uncontrolled jumps |
| Muffled voice and missing breaths after limiting | Processing is too heavy or follows the wrong syllable | Reduce it, work locally and compare bypassed |
| Phone misses words that headphones catch | Playback path and masking differ; approval was headphone-only | Repeat on the fixed phone path; change music and ambience first |
| Sibilance hurts on headphones | Source sibilance or EQ/noise-treatment residue | Listen before/after locally; do not remove all high frequency globally |
| Automation falls after the consonant | Trigger follows rather than anticipates the masked word | Move automation before the word and adjust for actual latency |
| Good-looking premix numbers distort at final mix | Premix peaks or listening values were treated as delivery measurements | Retain stems and headroom; measure final output to the target spec |

## Acceptance checklist

- [ ] Reference and hardest lines are understood word for word without subtitles, including negations, names, numbers and endings.
- [ ] Dialogue jumps are repaired without flattening natural emphasis or emotional range.
- [ ] Dynamics can be bypassed; no dullness, metallic sound or disappearing breaths are introduced.
- [ ] Ambience stays continuous without sudden silence and creates no new missed words.
- [ ] Music on/off A/B identifies the exact consonants, lyrics or instruments being masked.
- [ ] Headphones, phone and laptop hear the same version; conflicts have documented decisions.
- [ ] Automation entry, exit and recovery follow the actual lines rather than lowering everything indiscriminately.
- [ ] Premix settings are labelled project-specific; final loudness, true peak, channels and mastering are handed to sound post.

## Reusable output

Download the dialogue premix and device-check record. It places the reference line, line-level faults, masking positions, automation values and three device results in one reusable table.

<a href="../../../assets/templates/mix-dialogue-record.en.md" download>Download the Dialogue Premix and Device-Check Record (Markdown)</a>

> Intent split: this page handles premix dialogue clarity, natural dynamics, masking and device listening. Start with <a href="https://post.tvcn.org/en/article/loudness/">Loudness: Platform Target and True Peak</a> for the cluster judgement, then return here. Read sound for layer order and sound-post for final mixing and master measurement.

<!-- INTENT_SCOPE -->
<section><h2>Intent boundary</h2><p>This page only covers "Dialogue Mixing: Clarity, Natural Dynamics and Masking." It does not repeat sound layering, ambience capture, final loudness/true-peak measurement or mastering.</p></section>

## Limits

- This page covers edit-to-premix dialogue clarity, natural dynamics, masking and device listening. It does not repeat the overall layer order from the sound article or replace final mixing and delivery measurement.
- Clip gain, 6 dB music attenuation, 20/250 ms timing and half phone volume are teaching assumptions for this example—not standards, defaults or platform requirements.
- Cross-device listening exposes faults in the tested paths; it does not certify every phone, headphone, laptop or listening environment.
- The example claims no audience comprehension rate, specific software rerun or loudness certification; accept against target devices, reference picture and the recipient's written specification.

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Dialogue Mixing: Clarity, Natural Dynamics and Masking checked the conclusion and limits sections, 0 boundary bullets, 37 table rows, 8 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.



<figure class="article-photo" data-media-id="photo-post-sound-studio-n-march-2004" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-sound-studio-n-march-2004-400.webp 640w, /assets/media/derived/photo-post-sound-studio-n-march-2004-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-sound-studio-n-march-2004-800.webp" alt="Licensed stock context photo related to Dialogue Mixing: Clarity, Natural Dynamics and Masking (not a test of this page)" width="1280" height="790" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Dialogue Mixing: Clarity, Natural Dynamics and Masking. <span class="media-credit">Photo: Stockhausen_March_2004.jpg: Kathinka Pasveer derivative work: Shoulder-synth (talk) · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-painting-the-roses-red-with-two-strip-technicolo" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-painting-the-roses-red-with-two-strip-technicolo-400.webp 640w, /assets/media/derived/photo-post-painting-the-roses-red-with-two-strip-technicolo-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-painting-the-roses-red-with-two-strip-technicolo-800.webp" alt="Licensed stock context photo related to Dialogue Mixing: Clarity, Natural Dynamics and Masking (not a test of this page)" width="1280" height="545" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Dialogue Mixing: Clarity, Natural Dynamics and Masking. <span class="media-credit">Photo: SavidgeMichael · CC BY 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S106] [Frame.io: Frame.io Blog](https://blog.frame.io/). Official entry registered on 2026-12-16. Checks Checks post collaboration and editing workflow articles; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261210135546/https://blog.frame.io/)
- [S109] [EBU: EBU R128 Loudness](https://tech.ebu.ch/publications/r128). Official entry registered on 2026-12-16. Checks Checks programme loudness and true-peak targets; it does not replace a field test, and current specs or terms on the official site prevail. · No public snapshot (checked 2026-12-16)
- [S88] [YouTube: Creator Academy](https://creatoracademy.youtube.com/). Official entry registered on 2026-12-16. Checks Checks platform creator guidance and retention; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20211208002848/https://creatoracademy.youtube.com/)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->
