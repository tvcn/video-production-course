---
id: tools.audio.audio-position.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.audio.audio-position
translation_status: reviewed
translation_reviewed: 2026-11-28
title: "Audio Basics: Mic Position Beats Price"
summary: "Choose a lavalier or boom around the actor's movement, then test turns, raised hands and sitting for direct sound, clothing noise and room sound; keep the camera-top mic as reference and record important dialogue twice."
slug: audio-position
aliases: [audio-position]
canonical_site: tools
canonical_path: /en/article/audio-position/
status: published
difficulty: beginner
stage: gear
format: short-film
tools: []
authors: ["TVCN Tools Desk"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/en/audio-position.svg
diagram_alt: "Lavalier, boom and camera-top microphones sit at different distances from the mouth; choose around movement, test motion, record room tone and keep a second recording."
diagram_caption: "Read the three positions on the left, then follow motion testing, room tone and a second recording on the right; favour a close, friction-free position for dialogue and use the camera-top mic only as reference. Original TVCN explanatory diagram, not a location photograph."
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
related: [tools.tutorial.backup-3-2-1, tools.calculator.bitrate-calculator, shoot.camera.composition]
depth: deep
deep_minutes: 7
sources:
- S27
- S23
test_context: "Copy and public-document review only: no microphones, recorders or locations were physically tested. Distances, levels and examples are teaching assumptions, not a test report."
known_failures: "Known limits: polar pattern, wardrobe and room acoustics change the result; 32-bit float cannot restore uncaptured sound, analog overload or wireless dropouts."
verified: 2026-11-28
content_type: practical-guide
---
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="audio-position-core">
  <img src="/images/diagrams/en/audio-position.svg" width="1280" height="720" alt="Lavalier, boom and camera-top microphones sit at different distances from the mouth; choose around movement, test motion, record room tone and keep a second recording.">
  <figcaption>Read the three positions on the left, then follow motion testing, room tone and a second recording on the right; favour a close, friction-free position for dialogue and use the camera-top mic only as reference. Original TVCN explanatory diagram, not a location photograph.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="mix-dialogue-core">
  <img src="/images/diagrams/en/mix-dialogue.svg" width="1280" height="720" alt="Comparison diagram of microphone position and dialogue-mixing gates.">
  <figcaption>Compare the clarity-dynamics-masking gates in <a href="https://post.tvcn.org/en/article/mix-dialogue/">Dialogue Mixing</a>: check whether sleeve scrape and fridge noise fall after a mic move, then verify 30 seconds of room tone and three recordings can be cross-timed here; a position change without a logged variable is not acceptance.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Task and answer

The task is to keep speech intelligible and stable on the target playback device when the actor turns, raises a hand or sits down. Put the primary mic close to the mouth, on axis and clear of clothing friction, then play back the real movement before rolling. Do not use noise reduction as the first repair. A camera-top mic can capture space and reference sound, but it is rarely the only source for critical interior dialogue. Important dialogue needs an independent recording path, and every scene needs usable room tone.

For a point source in a free field, doubling distance reduces direct sound pressure by about 6 dB; halving distance raises it by about 6 dB. This describes direct sound only. It does not promise the same change in room sound, clothing noise, wind or wireless noise.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Whether dialogue or ambience leads | Script, shot list and director's brief | Using one mic for every purpose |
| Turning, walking, hand movement or sitting | Rehearsal and blocking | Placing the mic only for a stationary person |
| Wardrobe, jewellery, hair and wigs | On-set inspection and costume test | Covering the capsule or taping it to skin |
| Room noise and reflections | Headphone monitoring and a room survey | Reading meters without listening to fridges or traffic |
| Polar pattern and power requirement | Mic and receiver manuals | Treating a shotgun as omnidirectional or applying incompatible phantom power |
| Recording format and backup route | Recorder and camera menus, cable labels | Assuming 32-bit float repairs analog overload or missed speech |
| Playback and delivery target | Project specification and target device | Passing only on one pair of headphones |

Use this workflow for camera, sound, directing and small solo shoots. You should be able to distinguish a microphone, receiver, recorder and camera input, and to separate dialogue, ambience and room tone. In wind, create shelter and wind protection before moving closer. If only one headphone set sounds wrong, swap it first.

## Audio position: get close, then clean

Moving closer raises direct sound relative to room sound; it does not mean pushing the level as high as possible. Start a lavalier near the chest centreline, about 15–20 cm from the mouth, then adjust for tone and friction. This is not a universal placement. Start a boom outside the frame, above and in front of the mouth, about 30–60 cm away, with its axis aimed at the mouth rather than the chest or ceiling. A camera-top mic is farther away and often emphasises the room indoors, so keep it for reference and ambience.

Repair in this order: source, distance, direction, mounting, wind protection, then filters and noise reduction. The signal must enter the microphone correctly before processing can help.

## How to do it

1. Name the primary source: who speaks, what moves at the same time, and which line cannot be lost. List persistent noises such as fridges, air conditioning and traffic.
2. Choose primary and backup paths. For a seated interview, start with one lavalier per person. For movement or two-person dialogue, consider a boom following the speaker. Add a recorder, second mic or camera reference for important scenes.
3. Place the primary mic. Keep a lavalier on the chest centreline, clear of collars, zips, jewellery and hair. Put a boom above and in front, outside the frame, with its axis on the mouth.
4. Secure and protect it. Leave a small lavalier cable loop, use proper mounts, and do not tape the capsule to skin. Outdoors, fit suitable wind protection and find shelter before testing.
5. Set levels around the actual format. Choose sample rate and bit depth deliberately. With fixed-point recording, retain peak headroom. With 32-bit float, still verify that the microphone, receiver and analog input have not overloaded.
6. Record a movement test. Have each person say three lines, turn both ways, raise a hand, sit and walk two steps. Play back and judge plosives, friction, level loss, wind and room sound separately.
7. Change one variable and repeat. Move or remount first, then change direction, wind protection or gain. Repeat the same line and movement so the recordings can be compared.
8. Close the scene. Record at least 20–30 seconds of room tone and log the scene, placement, equipment, format and filenames. Confirm that the backup is recording, not merely connected.

This order captures the sound correctly before setting levels or processing it. The reverse can turn clothing noise into an equaliser problem or a wireless dropout into a noise-reduction problem.

## Worked example

Conditions: this teaching setup is a two-person indoor interview. A stays mostly still but turns occasionally; B adjusts a sleeve. A uses a lavalier and B uses a boom, with camera reference audio also running. The recording format is 48 kHz, 24-bit, and a fridge runs continuously. Reproduce it with 30 seconds of room tone, 3 lavalier positions and 3 lines per position; change only 1 setup at a time. The results below demonstrate judgement; they are not measurements from any device or location.

| Step | Action | Result |
|---|---|---|
| 1 | Place B's lavalier outside the collar and aim the boom at the mouth from about 50 cm | Speech is clear, but sleeve adjustment creates scraping |
| 2 | Move the lavalier to the chest centreline, leave a cable loop and clear the sleeve and jewellery | Scraping falls during the same movement; speech remains clear |
| 3 | Record three lines, both turns, a raised hand, sitting and two steps | The boom stays stable through turns; the lavalier becomes slightly muffled when B sits |
| 4 | Change only the boom distance from about 50 cm to 35 cm above and in front | Direct speech becomes more prominent relative to the room without added plosives |
| 5 | Keep the fridge running, record its noise and move the lavalier about 3 cm closer | Speech is more prominent, so plosives and friction must be checked again |
| 6 | Record 30 seconds of room tone and play back the camera reference and second recorder | All three paths have files for timing and content cross-checks |

The final choice is B's chest-centre lavalier as primary, the boom for movement and backup, and camera sound only for sync reference. If B must walk and the costume cannot hide a lavalier, make the boom primary. If wind persists, change shelter and wind protection rather than moving closer again. If the primary suffers unrecoverable overload, use the independent backup and repeat the critical line.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 48, 24, 30, 3, 3, 1 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Seated interview with concealable wardrobe | One lavalier per person, with a boom backup if needed | Table mic or boom with restricted movement | Play back turns, raised hands and sitting |
| Two-person dialogue with room for a boom | Follow the current speaker | Record two lavaliers separately | Compare space changes as the speaker changes |
| Walking subject with no concealed lavalier option | Keep the boom above and in front, on axis | Concealed wireless lavalier with the boom as backup | Walk the full route, then play it back |
| Wind outdoors | Find shelter and fit suitable wind protection | Move to a lavalier and protect its capsule | Compare windward and sheltered fragments |
| Camera-top mic is clear but roomy indoors | Add a close independent primary | Keep it as marked reference pending a pickup | Compare the same line for direct-to-room balance |
| Only one recording path | Add a genuinely independent path | Simplify movement and retain camera reference | Confirm waveforms and files on both tracks |
| Distortion in a 32-bit float recording | Check the microphone, analog input and wireless transmitter | Lower analog input or use a known-good chain | Play the original file and compare sections |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Healthy meters but a distant, roomy voice | Primary mic is too far away or off axis | Move it closer outside the frame, aim at the mouth and repeat the line |
| Voice dulls or drops during a turn | Body blocking or a collar covering the capsule | Move to the chest centreline, leave slack and repeat the turn test |
| Scraping during hand movement or sitting | Cable, zip, sleeve or jewellery touching the mic | Isolate the contact, leave a cable loop and repeat the movement |
| Close placement produces low-frequency pops | Mic faces the airflow or sits too close for plosives | Angle slightly away from airflow, add wind protection and replay three lines |
| A 32-bit float file remains distorted | The analog chain overloaded, or the file was not actually floating point | Inspect the microphone and input stage, lower analog gain and rerecord fixed-point |
| Picture continues while sound drops out | Wireless dropout, range or battery trouble | Check receiver status, shorten range, replace batteries and retain a wired backup |
| Room tone jumps between edits | No matching room tone, or conditions changed | Record 20–30 seconds with the same position, equipment and scene state |
| Backup track is silent | Backup was not recording, connected to a mic or routed correctly | Check input meters, record state and the file, not only the cable |

## Acceptance checklist

- [ ] Dialogue comes from a close primary mic, and the camera-top mic has a defined purpose.
- [ ] Placement, direction, mounting and wind protection are written down.
- [ ] Every speaker completes three lines and the movement required by the scene.
- [ ] Playback has no obvious plosives, clothing friction, dropouts or sudden overload.
- [ ] Levels match the actual format, with headroom or valid floating-point conditions confirmed.
- [ ] Every scene has an identifiable room-tone file and filename.
- [ ] Important dialogue has a second independent recording that has been played back.
- [ ] The actual recording is rechecked on the target listening device.

## Reusable output

Download and duplicate the [microphone position and recording template](../../../assets/templates/audio-position-record.en.md). Copy it for each scene and add a row whenever placement, wardrobe, equipment or format changes instead of overwriting the previous conditions.

| Scene and person | Primary mic and position | Movement test | Noise and room tone | Backup file | Decision |
|---|---|---|---|---|---|
| Teaching example: S01 / B | Lavalier / chest centreline | Turn, raise hand and sit passed | Fridge; 30 seconds of room tone | Boom and camera reference | Lav primary, boom backup |
|  |  |  |  |  |  |

## Limits

- The 15–20 cm and 30–60 cm ranges are starting points, not universal pass marks for every polar pattern, costume, person or room.
- Halving distance and gaining about 6 dB of direct sound is a free-field point-source approximation. Total noise, reverberation and perceived loudness need not change by 6 dB.
- 32-bit float preserves a large digital recording range. It cannot restore uncaptured sound, analog overload, dropouts or damaged files.
- No device or location was physically tested for this page. Examples are teaching assumptions. Actual manuals, recorded files, project specifications and target-device playback govern acceptance.





<figure class="article-photo" data-media-id="photo-tools-modern-mixing-console-32961446438" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-modern-mixing-console-32961446438-400.webp 640w, /assets/media/derived/photo-tools-modern-mixing-console-32961446438-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-modern-mixing-console-32961446438-800.webp" alt="Licensed stock context photo related to Audio Basics: Mic Position Beats Price (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Audio Basics: Mic Position Beats Price. <span class="media-credit">Photo: Dejan Krsmanovic · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-faders-of-a-mixing-console-46771748902" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-faders-of-a-mixing-console-46771748902-400.webp 640w, /assets/media/derived/photo-tools-faders-of-a-mixing-console-46771748902-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-faders-of-a-mixing-console-46771748902-800.webp" alt="Licensed stock context photo related to Audio Basics: Mic Position Beats Price (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Audio Basics: Mic Position Beats Price. <span class="media-credit">Photo: Dejan Krsmanovic · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
Read [Interview Questions](https://story.tvcn.org/en/article/interview-questions/) upstream, [Dialogue Mixing](https://post.tvcn.org/en/article/mix-dialogue/) downstream and [Buy Audio First](https://tools.tvcn.org/en/article/buy-audio-first/) sideways.

## Sources / Experience note

- [S27] [ITU-R BS.1770: Loudness and True Peak](https://www.itu.int/rec/R-REC-BS.1770/en) — Accessed 2026-11-28. Used to distinguish loudness, true-peak and on-set level terminology; it does not provide microphone placement rules or verify the examples. · [Archived snapshot](https://web.archive.org/web/20261201231935/https://www.itu.int/rec/R-REC-BS.1770/en)
- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-28. Used as an institutional reference for timecode, signal-chain and professional audio-video standards; it does not prescribe the distances on this page. · [Archived snapshot](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
- [Shure: SM87A User Guide](https://www.shure.com/en-US/docs/guide/SM87A) — Accessed 2026-11-28. Supports the effects of direction, distance, proximity effect and ambient noise on tone. It concerns one microphone and does not replace other model manuals.
- [ZOOM: F3 Operation Manual](https://zoomcorp.com/manuals/f3-en/) — Accessed 2026-11-28. Supports the low-level resolution and digital-clipping recovery benefits of 32-bit float WAV. It does not prove that every device avoids analog overload.

Experience note: this page separates acoustic approximations, public documentation and troubleshooting order. It contains no device, client or location measurements. Distances and examples are teaching assumptions and must be rechecked against the real movement, room and files.

<!-- SOURCES_END -->

