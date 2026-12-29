---
id: tools.capability.audio-interface.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.audio-interface
translation_status: ai_edited
title: 'Audio Interface: Inputs and Gain'
summary: Check inputs, gain range, and noise floor; an expensive interface with low gain cannot record a whisper.
slug: audio-interface
aliases:
- audio-interface
canonical_site: tools
canonical_path: /en/article/audio-interface/
status: published
diagram: /images/diagrams/en/audio-interface.svg
diagram_alt: 'Structure diagram for Audio Interface: Inputs and Gain.'
diagram_caption: 'Visual walkthrough of Audio Interface: Inputs and Gain: Connect a dynamic mic, set gain to 70% and record thirty seconds of silence; after that, Play back on the same headphones and describe the noise (hiss, periodic noise, acceptable) — not just ''fine.''.'
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.guide.audio-noise-fix, tools.audio.audio-position, shoot.camera.axis-line]
sources:
- S23
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["sound", "generation"]
---
<p>If you only need one lav into a camera, an interface is an extra link; solve mic distance and gain first. Do not replace recording basics with more boxes. This page treats "is there enough gain" and "is the noise floor acceptable" as two separate jobs: too little gain and quiet dialogue cannot be raised; enough gain but high noise and raising it produces hiss. Read them together to know whether this interface can record the sound you need.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="audio-interface-core">
 <img src="/images/diagrams/en/audio-interface.svg" alt="Structure diagram for Audio Interface: Inputs and Gain.">
 <figcaption>Visual walkthrough of Audio Interface: Inputs and Gain: Connect a dynamic mic, set gain to 70% and record thirty seconds of silence; after that, Play back on the same headphones and describe the noise (hiss, periodic noise, acceptable) — not just 'fine.'.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="scope-monitor-core">
 <img src="/images/diagrams/en/scope-monitor.svg" width="1280" height="720" alt="Comparison diagram of Audio Interface: Inputs and Gain and Scope Monitor: Exposure and Color Together.">
 <figcaption>Compare <a href="https://learn.tvcn.org/en/article/scope-monitor/">Scope Monitor: Exposure and Color Together</a>: check whether A waveform shows a clipped highlight and a vectorscope shows a c, then verify Check inputs, gain range, and noise floor here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## What to check first
<p><strong>judge an audio interface by input count, gain range and noise floor — not by "24-bit/192 kHz" on the box. Connect a dynamic mic at 70% gain and record thirty seconds of silence to hear the noise floor; then raise gain until quiet dialogue one metre away is clear and confirm the noise is still acceptable. Only when gain is sufficient and the floor is low does the interface earn its place; for a single lav straight into a camera, the interface is an extra link.</strong></p>
<p>with one dynamic mic and one thirty-second silence recording, measure this interface's noise floor and maximum gain separately, then decide whether it can capture the quiet dialogue in this shoot.</p>

## Scope and limits

<ul><li>If one lav goes straight into camera, the interface is an extra link</li><li>Without enough gain, quiet dialogue raised becomes all noise floor</li><li>Bus power with a high-draw condenser causes dropouts or crackle</li><li>This page checks terminology only, not a lab test or specific model specs</li></ul>

## How to do it

<ol><li>Connect a dynamic mic, set gain to 70% and record thirty seconds of silence.</li><li>Play back on the same headphones and describe the noise (hiss, periodic noise, acceptable) — not just "fine."</li><li>Raise gain until quiet dialogue one metre away is clear, listening to the noise as you go.</li><li>Watch the input level: confirm no clipping; do not treat headphone monitoring as record monitoring.</li><li>Confirm power and monitoring: does a high-draw condenser drop out, and is there direct monitoring and headphone output?</li></ol>

## Worked example

Set-up: Use 1 dynamic mic and 2 separate tests: record 30 seconds of silence at 70% gain for noise, then raise gain to capture quiet speech at 1 metre for usability.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Connect 1 dynamic mic, set gain to 70%, record 30 seconds of silence | The 30-second sample exists and replays in 2 passes |
| 2 | Replay in 2 passes on the same headphones; describe 3 noise items, hiss, hum and acceptable | 3 items each get a concrete description, not "fine" |
| 3 | Raise gain in 1 step until quiet speech at 1 metre is clear | Speech at 1 metre is clear with acceptable noise |
| 4 | Watch 2 input channels for 0 clipping points | 2 channels show no clipping and 1 level record |
| 5 | Swap in 1 high-draw condenser mic, record 5 minutes, check 2 items, dropouts and crackles | 0 dropouts and 0 crackles in 5 minutes |
| 6 | With just 1 lavalier, go straight into the camera and remove 1 box | 1 less link and the recording still passes |

What goes wrong: if quiet speech at 1 metre is still all hiss in step 3, do not patch it with a noise filter; switch to an interface with more gain and lower noise, then rerun the same 30 seconds of silence in 2 passes.

Final decision: bring the interface only when acceptable noise and enough gain for quiet speech both pass; with just 1 lavalier into the camera, drop the box.

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Trusting "24-bit/192 kHz"; quiet dialogue turns to hiss | Noise floor at maximum gain was never measured; bit depth is not low noise | Measure the floor with thirty seconds of silence; pick a low-noise interface |
| USB bus power with a high-draw condenser drops out midway | Insufficient power; interface specs did not meet the room | Use separate power or a lower-draw mic; re-record to verify |
| Left channel clipped, found only at playback | Headphone monitoring was mistaken for record monitoring; input level ignored | Watch input level while recording; lower gain and re-record |
| High gain still cannot capture quiet dialogue | Preamp gain is insufficient; a pricier box will not raise it | Use an interface with a wider gain range, or move the mic closer |

## Three common failures

- **1.** Trusting "24-bit / 192 kHz" without measuring the noise floor at maximum gain; quiet dialogue turns into hiss.
- **2.** Running a high-current condenser mic from USB bus power; the interface drops out or produces periodic crackle halfway through a take.
- **3.** Treating headphone monitoring as record monitoring and never watching input level; playback reveals a clipped left channel.

## Why gain and noise floor must be read together

Gain decides whether you can raise a quiet sound to a usable level; the noise floor decides whether it is listenable once raised. Look only at gain and you amplify hiss; look only at noise and your mic may never reach level. Test them together: with the mic you will actually use, raise gain while listening to thirty seconds of silence and find the step where "quiet dialogue is clear and noise is acceptable." Bit depth (24-bit/192 kHz) describes sampling precision, not preamp gain or noise behaviour, so it cannot be the selection criterion.

## When the interface is an extra link

When a single lav goes straight into a camera, the interface adds a power, connection and setup link without solving mic distance or gain. Fix recording basics first — how far the mic is from the mouth, whether gain is enough, whether there is clipping — then decide if you need an interface. The only test that matters is this: can the camera direct-in provide the independent inputs, preamp gain and monitoring this shoot needs? If yes, skip the interface; if not, add it.

## Check

<ul><li>Dynamic mic recorded thirty seconds of silence at 70% gain and played back</li><li>Noise floor described specifically, not just "fine"</li><li>Maximum gain captures quiet dialogue one metre away with acceptable noise</li><li>Input level shows no clipping; power has no dropouts or crackle</li><li>Decided whether this shoot needs an interface at all (or a lav straight in)</li></ul>

## Reusable output

<a href="../../assets/templates/audio-interface-record.en.md" download>Download the Audio Interface: Inputs and Gain work record (Markdown)</a>

The template carries a condition sheet, logs for the noise and gain tests, failure attribution and a check column. Record only observable facts; do not substitute specs or style labels for a judgment.

## Extend

**10-minute drill:** connect a dynamic mic, start at 30% gain, and record thirty seconds of silence at each step while noting the noise floor. Raise gain until quiet dialogue one metre away is intelligible. With the same headphones, pick the highest step with acceptable noise and no clipping, and write it into the recording note.

## Limits

- This page on Audio Interface draws on anonymised, composite gear trials and on-set playbacks, not a laboratory test, and does not correspond to any single model.
- It does not cover a specific model's price, warranty, firmware compatibility or unit-level QC; check official specs, rental-house tests and return terms.
- Gain and noise floor are two independent issues; this page tests them separately and does not treat bit depth as a low-noise guarantee.
- Mic type, level and power conditions shift the thresholds; accept against playback and input level on the target project.

> Intent split: this page covers the practical details of "Audio Interface: Inputs and Gain"; start with <a href="https://learn.tvcn.org/article/lav-hidden/">Lav Hiding: Collar, Hair, Tape</a> for the cluster-level judgement, then return here.

<figure class="article-photo" data-media-id="photo-tools-a-new-day-in-samoa-film-reel-8972699595" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-a-new-day-in-samoa-film-reel-8972699595-400.webp 640w, /assets/media/derived/photo-tools-a-new-day-in-samoa-film-reel-8972699595-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-a-new-day-in-samoa-film-reel-8972699595-800.webp" alt="Licensed stock context photo related to Audio Interface: Inputs and Gain (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Audio Interface: Inputs and Gain. <span class="media-credit">Photo: Archives New Zealand from New Zealand · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S-EXT1] [Audio Engineering Society: standards and resources](https://www.aes.org/) — checked 2026-12-27. Supports the audio interfaces, levels and digital-audio basics statements in "Audio Interface: Inputs and Gain"; follow the current official page for exact terms and values.
- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-26. Used to check terminology and method against SMPTE standards portal, not specific camera specs; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)

<!-- SOURCES_END -->
