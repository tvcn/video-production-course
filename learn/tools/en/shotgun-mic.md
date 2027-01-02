---
id: tools.capability.shotgun-mic.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.shotgun-mic
translation_status: ai_edited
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
diagram_caption: 'The diagram lays out Shotgun Mic: Point It, Get Close as a working sequence: first, Mount the same shotgun on a shock mount with wind protection, aimed at the speaker''s mouth; next, Record a fixed line at one meter, keeping voice level and room unchanged.'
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
formats: []
stages: ["sound", "generation"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<p>A shotgun is a directional tool; distance gives you room, not dialogue. Get close before denoising. Directionality only makes the sound in front relatively louder — it cannot pull distant dialogue out of the ambience. The farther away the speaker, the more dialogue and room tone fade together; noise reduction can lower the noise floor but cannot rebuild words already buried. This page turns "how close is close enough" into something you can hear, using the same line recorded at three distances, instead of the fantasy of one all-purpose shotgun.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="shotgun-mic-core">
 <img src="/images/diagrams/en/shotgun-mic.svg" alt="Structure diagram for Shotgun Mic: Point It, Get Close.">
 <figcaption>The diagram lays out Shotgun Mic: Point It, Get Close as a working sequence: first, Mount the same shotgun on a shock mount with wind protection, aimed at the speaker's mouth; next, Record a fixed line at one meter, keeping voice level and room unchanged.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## What to check first
<p><strong>a shotgun's useful reach is bought with proximity, not conjured by directionality. Hear the dialogue-to-ambience ratio at one meter, then step back one meter at a time; the moment dialogue is buried, switch to a closer pickup (a lav or boom) rather than hoping post will save it. Denoising a three-meter take lowers the hiss but does not return the words.</strong></p>
<p>with one shotgun, record the same line at one, two and three meters, find where dialogue starts to drown in ambience, then decide whether this scene needs the shotgun or a lav/boom.</p>

## Scope and limits

<ul><li>Past two meters, switch to a lav or boom; do not force the take</li><li>Hard walls feed reflections into the shotgun; directionality cannot fix reverb</li><li>Handheld without isolation, handling noise fills every line</li><li>This page does not cover model pricing, power specs or unit-level QC</li></ul>

## How to do it

<ol><li>Mount the same shotgun on a shock mount with wind protection, aimed at the speaker's mouth.</li><li>Record a fixed line at one meter, keeping voice level and room unchanged.</li><li>Step back to two meters and record the same line, then three meters.</li><li>Play them in order on headphones, watching two things: dialogue clarity, and whether the dialogue-to-ambience ratio inverts.</li><li>Note the distance where dialogue starts to be buried — that is this scene's pickup ceiling; beyond it, switch to a lav or boom.</li></ol>

## Worked example

Set-up: a TVCN-authored composite drill, not a client case or lab measurement. 1 shotgun on a shock mount with wind protection, 1 speaker in a furnished room reading 1 fixed line, with distance as the only change across 3 points: 1, 2 and 3 metres.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Record the line at 1 metre in 1 take | Dialogue is clear and ambience stays behind it in 1 check |
| 2 | Step back to 2 metres and record the same line | Dialogue stays intelligible and the ambience ratio rises by 1 step |
| 3 | Step back to 3 metres, record the same line and play back once | Words start to drop and dialogue is buried in 1 replay |
| 4 | Try denoise once on the 3-metre take | The noise floor falls but 0 missing words return |
| 5 | Move a boom to 1 metre for shots over the 2-metre ceiling | Dialogue is clear again and the ratio is restored in 1 take |

What goes wrong: if 3-metre dialogue cannot be rescued by denoise, distance attenuated dialogue and ambience together. Move the mic inside 2 metres or switch to a lav and record 1 new take; post cannot restore lost words.
Final decision: set 2 metres as this scene's ceiling; beyond it use a lav or boom. Denoise is for finishing, not rescue.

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

<ul><li>One take of the same line at one, two and three meters</li><li>Playback identifies the distance where dialogue starts to be buried</li><li>A pickup ceiling is set for this scene, beyond which a lav or boom is used</li><li>The mic is on a shock mount with wind protection, silent when handled</li><li>Before/after denoising: it lowers the noise floor, not rescues lost words</li></ul>

## Reusable output

<a href="../../assets/templates/shotgun-mic-record.en.md" download>Download the Shotgun Mic: Point It, Get Close work record (Markdown)</a>

The template has a condition sheet, a distance-series recording log, failure attribution and a check column. Record only observable facts.

## Boundaries

- This page draws on anonymously composited gear trials and on-set playbacks, not lab tests, and does not map to a single model.
- It excludes model pricing, phantom-power specs, warranty and unit-level QC; check official specs, rental tests and return terms.
- "Two meters" is a judgement example from the drill; the real ceiling varies with room reflections, voice level and the mic's pickup angle.
- Verify against playback and the delivery standard on the target project.

> Intent split: this page covers the practical details of "Shotgun Mic: Point It, Get Close"; start with <a href="https://learn.tvcn.org/article/lav-hidden/">Lav Hiding: Collar, Hair, Tape</a> for the cluster-level judgement, then return here.

<figure data-media-id="shotgun-mic-checks">
 <img src="/images/diagrams/en/shotgun-mic-checks.svg" width="1280" height="720" alt="Shotgun microphone diagram: aim distance, low cut gain, and monitoring noise.">
 <figcaption>Three shotgun-mic checks: aim and distance, low cut and gain, and monitoring noise and room reflections with a short test.</figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, tool specs, prices, regional availability and software versions change over time, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
