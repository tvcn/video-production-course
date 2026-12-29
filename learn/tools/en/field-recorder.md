---
id: tools.capability.field-recorder.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.field-recorder
translation_status: ai_edited
title: 'Field Recorder: 32-Bit Is Not Magic'
summary: 32-bit float can rescue clipping, not dialogue eaten by wind; mic and placement
 still come first.
slug: field-recorder
aliases:
- field-recorder
canonical_site: tools
canonical_path: /en/article/field-recorder/
status: published
diagram: /images/diagrams/en/field-recorder.svg
diagram_alt: 'Structure diagram for Field Recorder: 32-Bit Is Not Magic.'
diagram_caption: 'Follow the arrows for Field Recorder: 32-Bit Is Not Magic: begin with Record a quiet line with peaks around −12 dB; play back and check whether the noise floor is audible; move on to Deliberately push the peaks past 0 dBFS to clip; pull the gain down in playback and see whether float restores intelligibility.'
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources: [S122, S139, S112]
related: [tools.workflow.first-shoot-day, tools.capability.fluid-head, shoot.camera.composition]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["sound", "generation"]
---
<p>If one camera input is enough and sound is controlled, a separate recorder adds a sync step; solve mic distance and camera preamp first. Do not hide missing monitoring behind more gear. This page uses one clipped take and one wind test to draw the real line of 32-bit float.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="field-recorder-core">
 <img src="/images/diagrams/en/field-recorder.svg" alt="Structure diagram for Field Recorder: 32-Bit Is Not Magic.">
 <figcaption>Follow the arrows for Field Recorder: 32-Bit Is Not Magic: begin with Record a quiet line with peaks around −12 dB; play back and check whether the noise floor is audible; move on to Deliberately push the peaks past 0 dBFS to clip; pull the gain down in playback and see whether float restores intelligibility.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="audio-position-core">
 <img src="/images/diagrams/en/audio-position.svg" width="1280" height="720" alt="Comparison diagram of Field Recorder: 32-Bit Is Not Magic and Audio Basics: Mic Position Beats Price.">
 <figcaption>Compare <a href="https://learn.tvcn.org/en/article/audio-position/">Audio Basics: Mic Position Beats Price</a>: check whether The left side compares lavalier, then verify 32-bit float can rescue clipping, not dialogue eaten by wind here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Before you fill it in
<p><strong>32-bit float rescues clipping, not dialogue eaten by wind — mic and placement still come first. Float gives headroom, not a quality insurance: it saves an over-hot signal peak, not a missing lav, a stopped record or wind in the capsule. Levels and monitoring stay non-negotiable.</strong></p>
<p>record a quiet line, clip it on purpose, then record a wind test — use the three to find what 32-bit float can and cannot rescue.</p>

## Scope and limits

<ul><li>Float cannot fix a distant mic or clothing rustle</li><li>Treating float as universal insurance while ignoring preamp noise and wind</li><li>A card change that stops recording, a dead battery or a loose plug is worse than average sound</li><li>No pricing, firmware compatibility or unit-level QC here</li></ul>

## How to do it

<ol><li>Record a quiet line with peaks around −12 dB; play back and check whether the noise floor is audible.</li><li>Deliberately push the peaks past 0 dBFS to clip; pull the gain down in playback and see whether float restores intelligibility.</li><li>Blow across the mic, or record without wind protection; confirm float cannot rescue dialogue swallowed by wind.</li></ol>

## Worked example

Set-up: Indoors and outdoors once each, 1 lavalier and 1 recorder; use 3 tests to see what 32-bit float saves and what it cannot.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Record 1 quiet line with peaks near −12 dB | Peaks sit near −12 dB and noise is audible but under the line |
| 2 | Deliberately clip once past 0 dBFS, then lower gain on playback | The clipped part is intelligible after 32-bit with 0 hard distortions |
| 3 | Record 1 wind passage with no windscreen | Wind covers the line and float recovers 0 of it, proving it is no insurance |
| 4 | Record to 2 cards and swap 1 mid-take | The other card keeps recording while 1 stops, with 0 lost clips |
| 5 | Play back once and check 3 items, peaks, intelligibility and monitoring | All 3 are logged, not left to float as a safety net |

What goes wrong: if you expect 32-bit float to rescue a line swallowed by wind in step 3, playback shows 0 recovery; add a windscreen or move the mic closer and record once more, not treat float as audio insurance that replaces mic distance.

Final decision: use float as level headroom and keep 3 things, mic distance, wind protection and monitoring; missing 1 means no reliable recording.

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| You trusted 32-bit yet the clipped passage still distorts | Float was treated as universal insurance while the preamp hard-clipped | Pull gain down in playback to verify intelligibility; lower gain and re-record if needed |
| The recorded dialogue is all wind | No wind protection, mic facing the wind, wrong placement | Add a muff, re-aim and move closer, then re-record; float cannot fix wind |
| A quiet line is buried in the noise floor | The mic is too far and preamp gain too low | Move the mic closer and raise gain; do not expect float to suppress noise |
| Recording stopped while swapping the card | No dual-card backup; the swap interrupted recording | Record to two cards at once, or use external power for continuous recording |

## Why float cannot rescue wind

Clipping is a signal exceeding the recording ceiling — 32-bit float lifts that ceiling so far that the over-hot peak is still there, and pulling down gain in post restores it. Wind is not clipping: it is broadband noise driven straight into the capsule, layered onto the dialogue, and float cannot tell which part is noise. What can be rescued is a level problem; what cannot is an acoustic problem — mic distance, wind protection and placement belong to the latter. Keep that line clear and you will not use a spec to hide missing monitoring and placement.

## When not to use a separate recorder

With a single camera feed, controlled sound and no need for multiple tracks, a separate recorder only adds a sync step. Fixing mic distance and the camera preamp often does more than adding another device. One test: is the extra time and error risk from adding a recorder, syncing timecode and merging tracks worth more than the headroom it gives? If so, keep it simple with in-camera audio.

## Check

<ul><li>A quiet line peaks near −12 dB with an audible noise floor that does not cover the dialogue</li><li>Deliberate clipping is recovered to intelligibility in 32-bit</li><li>A wind test proves float cannot rescue wind-eaten dialogue</li><li>Mic distance, wind protection and monitoring are all in place</li><li>A judgement is made on whether a separate recorder is needed here (sync cost)</li></ul>

## Reusable output

<a href="../../assets/templates/field-recorder-record.en.md" download>Download the Field Recorder: 32-Bit Is Not Magic work record (Markdown)</a>

The template has a condition sheet, clipping and wind test log, failure attribution and an acceptance column. Record only observable facts, not spec labels.

## Limits

- No pricing, warranty, firmware compatibility or unit-level QC; check official specs, rental-house tests and return terms.
- Clipping, wind, noise floor and sync are four independent judgements; each has its own test here and the float conclusion is not transferred to acoustic problems.
- Environment and preamps shift the thresholds; acceptance is always on the target project's playback and delivery standard.

> Intent split: this page covers the practical details of "Field Recorder: 32-Bit Is Not Magic"; start with <a href="https://learn.tvcn.org/article/lav-hidden/">Lav Hiding: Collar, Hair, Tape</a> for the cluster-level judgement, then return here.

<figure class="article-photo" data-media-id="photo-tools-advance-mixer-l-l-redi-mix-southhampton-new-jersey" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-advance-mixer-l-l-redi-mix-southhampton-new-jersey-400.webp 640w, /assets/media/derived/photo-tools-advance-mixer-l-l-redi-mix-southhampton-new-jersey-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-advance-mixer-l-l-redi-mix-southhampton-new-jersey-800.webp" alt="Licensed stock context photo related to Field Recorder: 32-Bit Is Not Magic (not a test of this page)" width="1280" height="873" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Field Recorder: 32-Bit Is Not Magic. <span class="media-credit">Photo: Loki69 ....... · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S122] [Zoom: Zoom Support](https://zoomcorp.com/en/us/support/). Reference checked 2026-12-16. Covers recorder inputs, gain and file formats; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261119035854/https://zoomcorp.com/en/us/support/)
- [S139] [Sound Devices: Sound Devices Support](https://www.sounddevices.com/support/). Reference checked 2026-12-16. Covers recorders, timecode and input settings; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261028120819/https://www.sounddevices.com/support/)
- [S112] [OSHA: Electrical Safety](https://www.osha.gov/electrical). Reference checked 2026-12-16. Covers electrical connection, grounding and shock protection; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20260917211046/https://www.osha.gov/electrical)

<!-- SOURCES_END -->
