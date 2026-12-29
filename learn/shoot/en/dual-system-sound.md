---
id: shoot.sound.dual-system-sound.en
site: shoot
type: article
lang: en
route_role: core
translation_key: shoot.sound.dual-system-sound
translation_status: ai_edited
title: 'Dual-System Sound: Slate and Timecode'
summary: Sync dual-system sound with a clap or timecode. With neither, post is guessing.
slug: dual-system-sound
aliases:
- dual-system-sound
canonical_site: shoot
canonical_path: /en/article/dual-system-sound/
status: published
diagram: /images/diagrams/en/dual-system-sound.svg
diagram_alt: 'Structure diagram for Dual-System Sound: Slate and Timecode.'
diagram_caption: 'Follow the arrows for Dual-System Sound: Slate and Timecode: begin with Set the recorder to 48 kHz / 24 bit and keep the original WAV; move on to Jam timecode once before roll so camera and recorder show the same frame.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Shoot Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [shoot.camera.exposure, shoot.exposure.false-color, post.color.color]
depth: deep
deep_minutes: 6
sources:
- S27
- S23
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["sound", "generation"]
---
<p>The camera mic is scratch; the external recorder captures clean dialogue. Clap or slate before rolling so both files share a sync point; do not align by camera audio alone.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="dual-system-sound-core">
 <img src="/images/diagrams/en/dual-system-sound.svg" alt="Structure diagram for Dual-System Sound: Slate and Timecode.">
 <figcaption>Follow the arrows for Dual-System Sound: Slate and Timecode: begin with Set the recorder to 48 kHz / 24 bit and keep the original WAV; move on to Jam timecode once before roll so camera and recorder show the same frame.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-sound-rig-core">
 <img src="/images/diagrams/en/deep-sound-rig.svg" width="1280" height="720" alt="Comparison diagram of Dual-System Sound: Slate and Timecode and Sound rig: dual system, wireless, boom.">
 <figcaption>Compare <a href="https://learn.tvcn.org/en/article/deep-sound-rig/">Sound rig: dual system, wireless, boom</a>: see how dual-system and wireless backup are recorded together, then verify here whether your sync is a clap or timecode; without either, post can only guess.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## The camera-day answer
<p><strong>Sync dual-system sound with a clap or timecode. With neither, post is guessing.</strong></p>

## Dual system records scratch and clean sound

<p>Record 48 kHz/24-bit, keep raw WAV; no denoise or compression on set.</p>

## Scope and limits

<p>Dual system is not "two copies of sound." If the lav is misplaced or gain is wrong, the clean track is also ruined; monitor on set.</p>
<ul><li>Do not rely on waveform auto-align; without a clap or timecode, drift grows as you fix it</li></ul>

## How to do it

<ol><li>Set the recorder to 48 kHz / 24 bit and keep the original WAV</li><li>Jam timecode once before roll so camera and recorder show the same frame</li><li>Clap 3 times at the head of every take for both camera and recorder</li><li>Announce the scene and take once at the end of every run</li><li>Sync on the clap frame first and verify against timecode</li><li>Play the full 30 minutes and check lip-sync at 3 points</li></ol>

## Worked example

<p>Teaching run, not field evidence: take a small test job through "Dual-System Sound: Slate and Timecode" in 3 moves — Set the recorder to 48 kHz / 24 bit and keep the original WAV; Jam timecode once before roll so camera and recorder show the same frame; Clap 3 times at the head of every take for both camera and recorder. After export, confirm Every take starts with three claps visible and audible. If this misses on "Dual-System Sound: Slate and Timecode", repeat the step that owns the check.</p>

## Failure and fix

<ul><li><strong>No sync mark:</strong>waveform alignment drifts further after 30 minutes; add 3 claps and jam timecode once.</li><li><strong>Noise reduction on location:</strong>the original WAV is altered and the clean track is ruined; keep 48 kHz / 24 bit untouched.</li><li><strong>Recorder only:</strong>a loose lav or bad gain goes unnoticed; fit the mic and monitor 1 pass before roll.</li></ul>

## Reusable output

<a href="../../assets/templates/dual-system-sound-record.en.md" download>Download the Dual-System Sound: Slate and Timecode work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Every take starts with three claps visible and audible. | Pass / fail, with date |
| Check 2 | Timecode or slate notes are complete enough for post to match audio by scene. | Pass / fail, with date |
| Check 3 | After sync, playback stays in lip-sync from head to tail. | Pass / fail, with date |

## Deep dive
<p><strong>About 6 minutes.</strong> The real cost of dual-system sound is not the recorder; it is sync. If sync is wrong, the sound does not count.</p>
### Shoot three things before syncing
<p>At every setup, shoot a clap, a slate, and the timecode on camera; without timecode, the clap must be sharp and close to the mic. Write scene, shot, and take on the slate, not just the date.</p><p>Always run the camera scratch mic, even if it sounds bad. It is the last rescue track for lip sync.</p>
### Sync without timecode
<p>Find the waveform spike, listen for the plosive, then check the lips; one or two frames of disagreement is fine. Sync the primary audio first, then attach the other angles. On long takes, check drift every ten minutes.</p><p>Spot-check three clips after syncing: one dialogue, one action, one ambience. If all three hold, start editing; if not, go back to the script supervisor's log.</p>
### Timecode is not magic
<p>Timecode saves sync time, but a battery, frame rate, or cable can make it fail quietly. Slate again after every card or battery change.</p><p>Check drift every ten minutes on long takes. Sound half a frame early makes lips look odd; half a frame late makes the gear look broken.</p>
### Sync order for multiple cameras
<p>Sync the primary audio first, attach camera A, then B and C. Do not sync three cameras at once or you will not know where the error started.</p><p>Rename every track scene_shot_camera_take. The editor should open the timeline and use it without guessing what "Audio 3" is.</p>
### Ten checks before dual-system sound rolls
<ul><li>At a new setup, clap first: sharp and close to the mic</li><li>Then slate so the words are readable</li><li>Then shoot the timecode on camera</li><li>Write scene, shot, and take on the slate</li><li>Always run the camera scratch mic</li><li>Leave headroom on the recorder</li><li>Sync primary audio first on multicam</li><li>Find the waveform spike first</li><li>Then the plosive, then the lips</li><li>Check drift every ten minutes on long takes</li></ul><p>Bad sync turns the best performance into a dubbing exercise. Ten seconds on set, ten hours in post. After syncing, listen to three random transitions with five seconds on each side before you continue editing. Listen first, then cut; never sync and cut at the same time.</p>
<!-- DEEP_DIVE_END -->

<figure class="article-photo" data-media-id="photo-shoot-philipp-humm-on-the-last-faust-set" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-philipp-humm-on-the-last-faust-set-400.webp 640w, /assets/media/derived/photo-shoot-philipp-humm-on-the-last-faust-set-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-philipp-humm-on-the-last-faust-set-800.webp" alt="Licensed stock context photo related to Dual-System Sound: Slate and Timecode (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Dual-System Sound: Slate and Timecode. <span class="media-credit">Photo: The Humm Collection · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-film-set-in-moscow-20240618-152950" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-film-set-in-moscow-20240618-152950-400.webp 640w, /assets/media/derived/photo-shoot-film-set-in-moscow-20240618-152950-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-film-set-in-moscow-20240618-152950-800.webp" alt="Licensed stock context photo related to Dual-System Sound: Slate and Timecode (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Dual-System Sound: Slate and Timecode. <span class="media-credit">Photo: Lesless · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S27] [ITU-R BS.1770: Loudness and True Peak](https://www.itu.int/rec/R-REC-BS.1770/en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Dual system records scratch and clean sound" section against BS.1770 loudness measurement, not microphone buying advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261201231935/https://www.itu.int/rec/R-REC-BS.1770/en)
- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-26. Used to check terminology and method against SMPTE standards portal, not specific camera specs; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)

<!-- SOURCES_END -->
