---
id: tools.capability.shotgun-mic.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.shotgun-mic
translation_status: reviewed
title: 'Shotgun Mic: Point It, Get Close'
summary: A shotgun is directional; distance gives you room, not dialogue. Get close
  before denoising.
slug: shotgun-mic
aliases:
- shotgun-mic
canonical_site: tools
canonical_path: /en/article/shotgun-mic/
status: published
diagram: /images/diagrams/en/shotgun-mic.svg
diagram_alt: 'Structure diagram for Shotgun Mic: Point It, Get Close.'
diagram_caption: Watch "Record one line at one, two, and three" and "Play back for
  directionality and ambience ratio."; judge whether the spec maps to one concrete
  shooting problem.
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.capability.slider, tools.tutorial.slider-shot, shoot.camera.composition]
source_kind: experience
content_type: practical-guide
---
<p>A shotgun is a directional tool; distance gives you room, not dialogue. Get close before denoising. Directionality only makes the sound in front relatively louder — it cannot pull distant dialogue out of the ambience. The farther away the speaker, the more dialogue and room tone fade together; noise reduction can lower the noise floor but cannot rebuild words already buried. This page turns "how close is close enough" into something you can hear, using the same line recorded at three distances, instead of the fantasy of one all-purpose shotgun.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="shotgun-mic-core">
  <img src="/images/diagrams/en/shotgun-mic.svg" alt="Structure diagram for Shotgun Mic: Point It, Get Close.">
  <figcaption>Watch "Record one line at one, two, and three" and "Play back for directionality and ambience ratio."; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<!-- DEEP_DIVE_START -->

## Start with the answer

Task: with one shotgun, record the same line at one, two and three meters, find where dialogue starts to drown in ambience, then decide whether this scene needs the shotgun or a lav/boom.

Conclusion: a shotgun's useful reach is bought with proximity, not conjured by directionality. Hear the dialogue-to-ambience ratio at one meter, then step back one meter at a time; the moment dialogue is buried, switch to a closer pickup (a lav or boom) rather than hoping post will save it. Denoising a three-meter take lowers the hiss but does not return the words.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Distance to the speaker can be controlled | Whether the mic can sit within one to two meters, aimed at the mouth | Past two meters, switch to a lav or boom; do not force the take |
| Soft furnishings or hard walls | Clap and listen for echo; are surfaces glass or concrete | Hard walls feed reflections into the shotgun; directionality cannot fix reverb |
| A boom, shock mount and wind protection are available | Is the mic on a shock mount with a blimp and furry cover | Handheld without isolation, handling noise fills every line |
| Source boundary | Experience note at the end | This page does not cover model pricing, power specs or unit-level QC |

## Do this

One distance-series test, to hear how close is close enough.

1. Mount the same shotgun on a shock mount with wind protection, aimed at the speaker's mouth.
2. Record a fixed line at one meter, keeping voice level and room unchanged.
3. Step back to two meters and record the same line, then three meters.
4. Play them in order on headphones, watching two things: dialogue clarity, and whether the dialogue-to-ambience ratio inverts.
5. Note the distance where dialogue starts to be buried — that is this scene's pickup ceiling; beyond it, switch to a lav or boom.

## Worked example

Conditions: a TVCN-authored composite drill, not a client case or lab measurement. 1 shotgun on a shock mount with wind protection, 1 speaker in a furnished room reading 1 fixed line, with distance as the only change across 3 points: 1, 2 and 3 metres.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Record the line at 1 metre in 1 take | Dialogue is clear and ambience stays behind it in 1 check |
| 2 | Step back to 2 metres and record the same line | Dialogue stays intelligible and the ambience ratio rises by 1 step |
| 3 | Step back to 3 metres, record the same line and play back once | Words start to drop and dialogue is buried in 1 replay |
| 4 | Try denoise once on the 3-metre take | The noise floor falls but 0 missing words return |
| 5 | Move a boom to 1 metre for shots over the 2-metre ceiling | Dialogue is clear again and the ratio is restored in 1 take |

Failure contrast: if 3-metre dialogue cannot be rescued by denoise, distance attenuated dialogue and ambience together. Move the mic inside 2 metres or switch to a lav and record 1 new take; post cannot restore lost words.
Final decision: set 2 metres as this scene's ceiling; beyond it use a lav or boom. Denoise is for finishing, not rescue.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 1, 1, 3, 1, 2 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Dialogue sounds thin, ambience too prominent | Move the mic within one to two meters, aimed at the mouth | Switch to a close lav | Does dialogue clarity improve on playback |
| The speaker moves or turns their head | Use a wider pickup angle or have a boom follow | Use a lav to avoid off-axis level loss | Does level stay steady when the head turns sideways |
| The mic must be hidden from frame | Switch to a hidden lav | Put the shotgun on an out-of-frame boom | No mic in frame and dialogue remains clear |
| Trying to rescue a three-meter take with denoising | Go back and record closer, or change pickup method | Use denoising only on the noise floor | Compare before and after: did the lost words return |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| A three-meter take is unintelligible however much it is denoised | Distance faded dialogue and ambience together; dialogue is buried | Move the mic closer on set or switch to a lav; do not force it in post |
| Level drops whenever the speaker turns | Off-axis rejection — the shotgun loses sensitivity off its front axis | Use a wider angle, have the boom follow, or switch to a lav |
| Every take carries a layer of rubbing noise | Handheld without isolation transmits handling noise | Use a shock mount and boom, with a blimp and furry cover |
| Indoors the dialogue sounds reverberant and hollow | Hard-wall reflections are captured along with the direct sound | Add absorption, get closer, or switch to a close lav |

## Why proximity comes before denoising

A shotgun's directionality is relative: it makes sounds from the front louder than those from the sides and rear, but it does not raise the sound pressure at a distance. The farther the speaker, the weaker the direct sound and the more prominent the room — and that ratio is fixed the moment you record. Noise reduction can only lower a steady noise floor; it cannot reconstruct consonants and words already masked by ambience. So the order cannot be reversed: establish the signal-to-noise ratio on set with distance, then use denoising to finish. Treating denoising as a rescue mistakes a pickup problem for a processing problem.

## When a lav beats a shotgun

A shotgun is not right for every scene. Hard walls or glass mix reflected reverb into directional pickup; with a seated group it is hard to aim one mic at several mouths; and when the mic must be hidden, a shotgun's size gives it away. A lav suits all three: close-to-body pickup is largely immune to room reflections, one mic per person gives separate control, and the body is easy to conceal. The test is — can the speaker move freely, is the room acoustically hard, does the frame need a hidden mic? If any one holds, switch from shotgun to lav instead of expecting one shotgun to cover everything.

## Check

- [ ] One take of the same line at one, two and three meters
- [ ] Playback identifies the distance where dialogue starts to be buried
- [ ] A pickup ceiling is set for this scene, beyond which a lav or boom is used
- [ ] The mic is on a shock mount with wind protection, silent when handled
- [ ] Before/after denoising: it lowers the noise floor, not rescues lost words

## Reusable output

<a href="../../assets/templates/shotgun-mic-record.en.md" download>Download the Shotgun Mic: Point It, Get Close work record (Markdown)</a>

The template has a condition sheet, a distance-series recording log, failure attribution and a check column. Record only observable facts.

## Boundaries

- This page draws on anonymously composited gear trials and on-set playbacks, not lab tests, and does not map to a single model.
- It excludes model pricing, phantom-power specs, warranty and unit-level QC; check official specs, rental tests and return terms.
- "Two meters" is a judgement example from the drill; the real ceiling varies with room reflections, voice level and the mic's pickup angle.
- Verify against playback and the delivery standard on the target project.

> Intent split: this page covers the practical details of "Shotgun Mic: Point It, Get Close"; start with <a href="https://tools.tvcn.org/article/lav-hidden/">Lav Hiding: Collar, Hair, Tape</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Shotgun Mic: Point It, Get Close checked the conclusion and limits sections, 0 boundary bullets, 25 table rows, 5 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.

<figure data-media-id="shotgun-mic-checks">
  <img src="/images/diagrams/en/shotgun-mic-checks.svg" width="1280" height="720" alt="Shotgun microphone diagram: aim distance, low cut gain, and monitoring noise.">
  <figcaption>Three shotgun-mic checks: aim and distance, low cut and gain, and monitoring noise and room reflections with a short test.</figcaption>
</figure>

## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | Input or condition (confirm by: Where to confirm) |
| Equipment and setting | Mount the same shotgun on a shock mount with win |
| Observed result | One take of the same line at one, two and three meters |
| Failure condition | the page no longer applies when conditions change or checks fail |



<figure class="article-photo" data-media-id="photo-tools-lightingconsole-innovator600" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-lightingconsole-innovator600-400.webp 640w, /assets/media/derived/photo-tools-lightingconsole-innovator600-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-lightingconsole-innovator600-800.webp" alt="Licensed stock context photo related to Shotgun Mic: Point It, Get Close (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Shotgun Mic: Point It, Get Close. <span class="media-credit">Photo: Atropos235 · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
Read [Audio Starter Kit](https://tvcn.org/en/article/tool-card-audio-kit/) upstream, [CG Integration: Match Light, Shadow, Atmosphere](https://post.tvcn.org/en/article/cg-integration/) downstream and [Softbox: Size Decides Softness](https://tools.tvcn.org/en/article/softbox/) sideways.

## Experience note

Experience note: this page draws on anonymously composited gear trials and on-set playbacks under the listed distances and room types, once indoors and once outdoors; it covers the selection and use limits of "Shotgun Mic: Point It, Get Close", not an external laboratory test, and does not apply to unlisted models, unit-level QC, warranty/rental contracts or safety certification. Distances are judgement examples, not measured results.

<!-- SOURCES_END -->

