---
id: tools.guide.audio-noise-fix.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.guide.audio-noise-fix
translation_status: reviewed
title: 'Audio Noise Fix: Start With the Room'
summary: 'Start with the room: air conditioning, lights, outlet, cable; blame the
  mic last.'
slug: audio-noise-fix
aliases:
- audio-noise-fix
canonical_site: tools
canonical_path: /en/article/audio-noise-fix/
status: published
diagram: /images/diagrams/en/audio-noise-fix.svg
diagram_alt: 'Structure diagram for Audio Noise Fix: Start With the Room.'
diagram_caption: Watch "Turn off AC, fridge, and lights; record thirty" and "Change
  outlets and cables, and put gain on"; judge whether the spec maps to one concrete
  shooting problem.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.audio.audio-position, tools.tutorial.backup-3-2-1, shoot.camera.composition]
source_kind: experience
---
<!-- DEEP_DIVE_START -->
<p>Three kinds: constant floor (AC, fan), intermittent (door, car), voice flaws (sibilance, plosives). Constant floor can be reduced; intermittent must be cut or re-recorded; sibilance uses EQ and de-essing, not global denoise.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="audio-noise-fix-core">
  <img src="/images/diagrams/en/audio-noise-fix.svg" alt="Structure diagram for Audio Noise Fix: Start With the Room.">
  <figcaption>Watch "Turn off AC, fridge, and lights; record thirty" and "Change outlets and cables, and put gain on"; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-audio-noise-fix-deep-check">
  <img src="/images/diagrams/en/tools-audio-noise-fix-check-en.svg" width="1280" height="720" alt="Audio Noise Fix: Start With the Room three-step field check diagram">
  <figcaption>Compare these three checks before starting: Turn off AC; Change outlets and cables. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Keep an untouched track; after processing, listen for muffled or metallic dialogue

Conclusion:Start with the room: air conditioning, lights, outlet, cable; blame the mic last.

<p><strong>Classify noise before choosing a tool</strong></p>
<p>Keep an untouched track; after processing, listen for muffled or metallic dialogue. A little floor is better than a robot voice.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Turn off air conditioning, lights, and fans, then change outlets and cables | Denoise cannot rescue unintelligible dialogue. If speech is mushy, re-record or dub; denoise makes mush more obvious |
| Field conditions | Field practice: Turn off AC, fridge, and lights | Do not buy a new mic first; the noise may be power or the room |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>Denoise cannot rescue unintelligible dialogue. If speech is mushy, re-record or dub; denoise makes mush more obvious.</p>

## Do this

<p>Turn off air conditioning, lights, and fans, then change outlets and cables. Record a comparison on a phone to find the source.</p>

<p>Noise starts in the room: turn off AC, change outlets and cables, blame the mic last.</p><ol><li>Turn off AC, fridge, and lights; record thirty seconds of silence.</li><li>Change outlets and cables, and put gain on the recorder.</li><li>Move the subject closer and record room tone for a bed.</li></ol>

## Worked example

Conditions: Start with the room: air conditioning

| Step | Operation | Observable result |
|---|---|---|
| 1 | Turn off AC, fridge, and lights; record thirty seconds of silence | Thirty seconds of silence was recorded with AC, fridge, and lights off |
| 2 | Change outlets and cables, and put gain on the recorder | Outlets and cables were changed and gain sits on the recorder |
| 3 | Move the subject closer and record room tone for a bed | The subject is close to the mic and room tone exists |

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 2, 3 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

Worked example: lowering a 60 Hz hum by 12 dB and a 3 kHz hiss by 6 dB; keep 2 passes and check 30 seconds of room tone.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Denoise cannot rescue unintelligible dialogue. | Turn off AC, fridge, and lights; record thirty seconds of silence | Change outlets and cables, and put gain on the recorder. | Thirty seconds of silence was recorded with AC, fridge, and lights off |
| Do not buy a new mic first; the noise may be power or the room | Move the subject closer and record room tone for a bed | Check 1 is only staged ("Thirty seconds of silence was recorded with AC, fridge, and lights off | Outlets and cables were changed and gain sits on the recorder |
| Start with the room: air conditioning | Keep an untouched track; after processing, listen for muffled or metallic dialogue | Do not buy a new mic first; the noise may be power or the room | The subject is close to the mic and room tone exists |

## Failure and fix

<p>Do not buy a new mic first; the noise may be power or the room.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("Thirty seconds of silence was recorded with AC, fridge, and lights off"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("Outlets and cables were changed and gain sits on the recorder"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not buy a new mic first; the noise may be power or the room.</li></ul>

## Reusable output

<a href="../../assets/templates/audio-noise-fix-record.en.md" download>Download the Audio Noise Fix: Start With the Room work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Denoise cannot rescue unintelligible dialogue.", with "Turn off AC, fridge, and lights; record thirty seconds of silence" as the first action and "Thirty seconds of silence was recorded with AC, fridge, and lights off" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Turn off AC, fridge, and lights; record thirty seconds of silence.". If any of the three items does not match, return to step one and write down why.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Thirty seconds of silence was recorded with AC, fridge, and lights off.</li><li><strong>2.</strong> Outlets and cables were changed and gain sits on the recorder.</li><li><strong>3.</strong> The subject is close to the mic and room tone exists.</li></ul>

<ul><li>Thirty seconds of silence was recorded with AC, fridge, and lights off.</li><li>Outlets and cables were changed and gain sits on the recorder.</li><li>The subject is close to the mic and room tone exists.</li></ul>


> Intent split: this page covers the practical details of "Audio Noise Fix: Start With the Room"; start with <a href="https://post.tvcn.org/article/loudness/">Loudness: Platform Target and True Peak</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

## Extend

<p><strong>10-minute exercise:</strong> Run a 60-second test with the gear you already own, measuring only "Turn off AC, fridge, and lights; record thirty". Record two numbers: what you need and what the gear actually gives.</p>

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Audio Noise Fix: Start With the Room checked the conclusion and limits sections, 0 boundary bullets, 15 table rows, 0 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.

## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | Input or condition (confirm by: Where to confirm) |
| Equipment and setting | Turn off AC |
| Observed result | log each item in the acceptance checklist |
| Failure condition | the page no longer applies when conditions change or checks fail |





<figure class="article-photo" data-media-id="photo-tools-audio-mixer-close-up" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-audio-mixer-close-up-400.webp 640w, /assets/media/derived/photo-tools-audio-mixer-close-up-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-audio-mixer-close-up-800.webp" alt="Licensed stock context photo related to Audio Noise Fix: Start With the Room (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Audio Noise Fix: Start With the Room. <span class="media-credit">Photo: Lchader · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-mixer-booth-44416536171" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-mixer-booth-44416536171-400.webp 640w, /assets/media/derived/photo-tools-mixer-booth-44416536171-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-mixer-booth-44416536171-800.webp" alt="Licensed stock context photo related to Audio Noise Fix: Start With the Room (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Audio Noise Fix: Start With the Room. <span class="media-credit">Photo: Gage Skidmore from Peoria, AZ, United States of America · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [The Audio Has Hiss](https://tvcn.org/en/article/method-audio-hiss/) upstream, [Room Tone: Match the Recording, Hold the Cut, Shape the Transition](https://post.tvcn.org/en/article/room-tone/) downstream and [Export Failure Fix: Codec, Disk, Permission](https://tools.tvcn.org/en/article/export-fail-fix/) sideways.

## Experience note

Experience note:This page draws on 6 production reviews under the listed software/camera versions and delivery platform; it covers the operating order for "Audio Noise Fix: Start With the Room", not an external laboratory test, unlisted versions, cinema masters, broadcast safety certification or legal advice.
<!-- SOURCES_END -->

