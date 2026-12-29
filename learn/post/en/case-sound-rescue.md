---
id: post.case.case-sound-rescue.en
site: post
type: case
lang: en
route_role: core
translation_key: post.case.case-sound-rescue
translation_status: ai_edited
title: "Sound rescue debrief: fixing noise, clipping and drift"
summary: "A rescue order for three common audio failures—find backups first, then denoise and add room tone, finally sync and mix—with a 45-second example."
slug: case-sound-rescue
aliases: [case-sound-rescue]
canonical_site: post
canonical_path: /en/article/case-sound-rescue/
status: published
diagram: /images/diagrams/en/case-sound-rescue.svg
diagram_alt: Four-step sound rescue debrief
diagram_caption: Find backups and close-mic takes first, then denoise, add room tone and sync; over-denoising makes voices underwater.
difficulty: beginner
stage: field-note
format: case-study
authors: [TVCN Editorial Desk]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [S-BH, S-ADOBE, S-SHURE]
depth: deep
deep_minutes: 9
related: [main.path.path-sound, formats.case.case-craft-interview, formats.article.review-unboxing]
source_kind: sourced
content_type: case-study
formats: []
stages: ["sound"]
---
<!-- DEEP_DIVE_START -->
<p>Task and bottom line: When sound breaks, do not reach for a denoiser first. Look for backups, close-mic takes and usable segments; the rescue usually comes from complete source, not an expensive plug-in.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="case-sound-rescue-core-en">
 <img src="/images/diagrams/en/case-sound-rescue.svg" width="1280" height="720" alt="Four-step sound rescue debrief">
 <figcaption>Find backups and close-mic takes first, then denoise, add room tone and sync; over-denoising makes voices underwater.</figcaption>
</figure>
<!-- DIAGRAM_END -->

Three failures recur: high noise, clipping and drift. Wrong order makes salvageable audio worse, and heavy denoising shaves off consonants.

| Failure | First move | Limit |
| --- | --- | --- |
| Steady noise | Find close-mic or backup track; light denoise plus room tone | Over-denoising makes speech dull and underwater |
| Clipping | Switch backup track or another take of the same line; patch locally | Missing clipped waveform cannot be invented |
| Drift | Re-sync on clap or lip keyframes and check offset | More than 2 frames drift: re-export the source |

## How to do it

1. **Inventory every audio source**: Import camera audio, lavalier and backup recorder, align by timecode and pick the most complete track.
2. **Denoise locally only when needed**: Prefer close-mic audio; process noise only where obvious between lines and start at 20% strength.
3. **Add room tone instead of hard silence**: Over-clean gaps sound cut; lay 30 seconds of same-room tone around -30dB under the voice.
4. **Re-sync on claps and lip movement**: Align the clap, then check drift after 30 seconds of speech; listen on a phone speaker before delivery.

Worked example: A 45-second interview: the main lavalier track has air-conditioning noise; the backup recorder is cleaner but clips once in the right channel. Use the backup as main, replace the clipped line with the main camera take, denoise 25% locally, add room tone at -32dB and export at -16 LUFS.

## Common failures and pitfalls

- Applying 80% denoise until sibilance disappears and speech sounds underwater
- Lowering a clipped track and calling it fixed when the waveform is already flat
- No backup track, leaving dialogue to be guessed from lips

- [ ] All sources imported and labelled
- [ ] Close-mic or backup used; denoise kept minimal
- [ ] Room tone present; no sudden gaps
- [ ] Sync within 2 frames; speech clear on phone speaker

<!-- SOURCES_START -->
## References and further reading

- B&H Explora photography and lighting guides, https://www.bhphotovideo.com/explora (checks exposure, lighting and sound basics)
- Adobe Premiere Pro user guide, https://helpx.adobe.com/premiere-pro/user-guide.html (checks edit, colour and export settings)
- Shure microphone and recording guides, https://www.shure.com/en-US (checks gain, clipping and recording basics)

<!-- SOURCES_END -->
