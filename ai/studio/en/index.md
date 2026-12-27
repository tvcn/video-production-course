---
title: "Studio: the local AI filmmaking workflow hub (50 s landscape main sample, The Ferry Lamp)"
summary: "Studio is the third AI Video track: one fixed project (The Ferry Lamp), ten stations and a local-first workflow. Pick a system and VRAM tier, install ComfyUI, build landscape keyframes with Qwen-Image 2512, shoot shots with LTX-2.5, add voice, score and effects, finish in FFmpeg and keep a licence ledger. Includes the 2026-12-27 ten-station reference-machine run, the 50 s landscape main sample The Ferry Lamp and a downloadable sample kit."
lang: en
slug: studio
section: studio
type: studio
level: beginner
deep_minutes: 12
hero_eyebrow: "STUDIO · HANDS-ON SET"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_phase: hub
hardware_tier: "A/B/C"
license_risk: "check"
task: {"output":"A 50-second landscape master of The Ferry Lamp, a six-item delivery pack and a licence ledger","time":"6–10 hours for the film (plus 1–2 hours for the first install)","cost":"0 CNY on a local-only route; optional cloud top-up capped at 50 CNY","difficulty":"Beginner to intermediate: copy commands and read tables","not_for":"Anyone who wants a one-click film and skips time or licence records"}
related: [ai.studio-project, ai.studio-choose, ai.studio-stack-install, ai.studio-benchmarks]
---

## The short version: make one 50-second landscape film end to end

Studio is the third AI Video track, separate from the basics and the systematic course. It does one thing: take a fixed sample project, *The Ferry Lamp*, from brief (00) to delivery (09). Every station has declared inputs, outputs, tools, settings and an acceptance checklist. Pass the gate before you move on.

- **One sample everywhere**: all ten lessons, templates, diagrams, the sample kit and the tests use *The Ferry Lamp*: **50.000 s, 1920×1080, 24 fps, 10 shots × 5 s, five narration lines, no dialogue**.
- **Local first**: everything that can run locally has a local route (ComfyUI, FFmpeg, open weights). Cloud is only a one-screen fallback when VRAM is short.
- **Licence gate first**: new projects choose fully free commercial models with no restrictions first (Apache-2.0 / MIT). Non-commercial or research licences (FLUX.1 dev, FLUX.2 klein 9B, Qwen-Image 2.1) are banned. The sample used LTX-2.5, which is free commercial below roughly US$10M annual revenue with conditions; that is recorded in the ledger. For a zero-restriction project, switch video to Wan 2.2 5B (Apache-2.0).
- **No invented numbers**: on the RTX 5090 Laptop 24GB reference machine the GPU-only compute total was **1,744.2 s (about 29.1 min)**; the final measured **−14.23 LUFS, TP −1.29 dBTP, LRA 6.40**, QC 7/7, and ASR found all five narration lines.

**Not for**: people who want a one-click film without time or licence records, or who want a three-minute multi-character drama right away. Finish this 50 s film first.

<!--STUDIO:progress-->

## The ten stations

| Station | What you do | Tool / model (sample run) | Output | Reference measurement |
|---|---|---|---|---|
| 00 [Brief](/en/studio/brief/) | One-liner, three sheets, specs, licence gate | Human + template | `00_brief/project-brief.md` | 30 min |
| 01 [Story](/en/studio/story/) | Three acts, ten beats, five narration lines | Qwen2.5 optional; sample written by hand, no LLM call | `01_story/story-beats.md` | 30 min |
| 02 [Script](/en/studio/script/) | Three scenes, VO table, prompt drafts | Text templates | `02_script/script.md` | 20 min |
| 03 [Storyboard](/en/studio/storyboard/) | 10 shots × 5 s, ten cut points, take quota | `timeline.json` as the single source of truth | `03_storyboard/shotlist.csv` | 20 min |
| 04 [Keyframes](/en/studio/keyframes/) | 5 boards + 10 first frames (S03/S04/S05/S10 regenerated as q2) | ComfyUI + Qwen-Image 2512 (Apache-2.0) | 10 final frames in `04_keyframes/final/` | 19 tasks, 157.8 s, peak 23,678 MiB |
| 05 [Voice](/en/studio/voice/) | 5 narration lines, 50 s score, dynamic ambience, 10 effects | Qwen3-TTS 0.6B CustomVoice (CPU) + ACE-Step 1.5 turbo + numpy/scipy + faster-whisper | Stems in `05_audio/` | TTS 15 takes 245.9 s; BGM 2 takes 20.3 s |
| 06 [Video](/en/studio/video/) | 2–3 takes per shot, pick by inspected frames | ComfyUI + LTX-2.5 (limited free commercial); Wan 2.2 5B fallback; H3 local comparison only | `06_takes/good/S01–S10.mp4` | 25 takes, 1,566.1 s, peak 23,936 MiB |
| 07 [Edit](/en/studio/edit/) | Hard-cut 10 good shots into a 50 s rough cut | Node + FFmpeg `render-cut.mjs` | `07_edit/edit_v1.mp4` | 14.4 s |
| 08 [Finish](/en/studio/finish/) | 5 subtitles, two-pass loudnorm, grade, titles, 7 QC checks | FFmpeg + LXGW WenKai (OFL 1.1) | `final.mp4`, `final.srt`, `qc.md` | mix 0.45 s + final encode 22.09 s |
| 09 [Deliver](/en/studio/deliver/) | Six deliverables, SHA-256 manifest, licence ledger | PowerShell / sha256sum | `09_delivery/ferry-lamp-delivery-20261227.zip` | 75,133,118 B |

<figure class="studio-figure" data-studio-figure="studio-map">
  <img src="/assets/studio/diagrams/studio-map-en.svg" alt="Studio ten-station route map: 00 brief, 01 story, 02 script, 03 storyboard, 04 keyframes, 05 voice, 06 video generation, 07 edit, 08 finish and 09 delivery, all following The Ferry Lamp" width="960" height="480" loading="lazy" decoding="async">
  <figcaption>Figure 1 · Ten stations, one line: from three sheets to a 50 s landscape film and a delivery pack <span class="media-credit">Original TVCN diagram · CC BY-SA 4.0</span></figcaption>
</figure>

## Worked example: The Ferry Lamp

- **Logline**: the night before a new bridge opens, ferryman Lao Zhou lights the ferry lamp one last time; in a storm he waits for Ahai, the young man who has come to take the lamp, and hands it over to him.
- **Specs**: 16:9 landscape, 1920×1080, 24 fps, 50.000 s, 10 shots × 5 s, five narration lines, no dialogue.
- **Three acts**: Keep (0–20 s, S01–S04) → Light (20–40 s, S05–S08) → Handover (40–50 s, S09–S10).
- **Characters**: Lao Zhou (about 60, lean and weathered, short grey hair, no glasses, no beard, dark navy coarse-cloth jacket, grey towel around his neck); Ahai (about 22, short black hair, dark olive rain cape with hood down, dark grey cloth clothes, wet trouser cuffs).

| Station | Output | Key effort |
|---|---|---|
| 00 Brief | Three sheets, specs, licence gate | About 30 min |
| 01 Story | Three acts, ten beats, five VO lines | About 30 min (no LLM call) |
| 02 Script | Three scenes (dusk ferry, storm night, dawn) | About 20 min |
| 03 Storyboard | 10-row shotlist; 24 first-round takes + 1 S03 rerun | About 20 min |
| 04 Keyframes | 19 Qwen-Image 2512 tasks (5 boards + 10 first frames + 4 reruns) | 157.8 s run, 21,993.8 s queue, peak 23,678 MiB |
| 05 Voice | Qwen3-TTS 15 takes + ACE-Step 2 takes + 10 effects + dynamic ambience | TTS 245.9 s + BGM 20.3 s + ASR 27.3 s |
| 06 Video | LTX-2.5 25 takes (24 + 1 S03 rerun) | 1,566.1 s run, 21,893.1 s queue, peak 23,936 MiB |
| 07 Edit | 50.000 s rough cut, ten hard cuts | 14.4 s |
| 08 Finish | final.mp4, final.srt, qc.md, cover and poster | mix 0.45 s + encode 22.09 s + QC 2.01 s |
| 09 Deliver | 75,133,118 B zip + SHA-256 + licence ledger | About 20 min |

**Final measurements**: `final.mp4` is 72,282,965 B, H.264 High L4.2 at 11,365 kbps, AAC 48 kHz stereo 194 kbps, measured **−14.23 LUFS / TP −1.29 dBTP / LRA 6.40**, QC **7/7**. Full logs, commands and downloads are on the [reference run page](/en/studio/run/).

<figure class="studio-figure"><img src="/assets/studio/sample/evidence/08-final-poster.jpg" alt="The Ferry Lamp poster frame at 32.4 s: a stormy night ferry lit by a warm brass lamp, Lao Zhou's back at the pier, a small boat heading toward the light" width="1280" height="720" loading="lazy" decoding="async"><figcaption>The Ferry Lamp, frame at 32.4 s (AI-generated, reference-machine main sample). <span class="media-credit">AI-generated</span></figcaption></figure>

## Three rules before you start

1. **Pick a tier first**: 24GB VRAM is tier A; 12–16GB is tier B (Qwen-Image 2512 at lower resolution or quantised, Wan 2.2 5B for video); no discrete GPU is tier C with cloud for visuals. See [Choose your stack](/en/studio/choose/) and [Hardware](/en/studio/stack/hardware/).
2. **Base tools before big models**: driver → FFmpeg → ComfyUI → image model → video model → voice and ASR → scripts. Use Qwen-Image 2512 for image; LTX-2.5 for this film or Wan 2.2 5B for zero restrictions. See [Install](/en/studio/stack/install/).
3. **Check licences before download**: unrestricted free commercial (Apache-2.0 / MIT / CC0) first, limited terms recorded, non-commercial banned. See [Models](/en/studio/stack/models/) and [Licences](/en/studio/stack/licenses/).

## Acceptance checklist

- [ ] I can find the inputs, outputs and next step for each of the ten stations
- [ ] I have chosen tier A/B/C and my VRAM and disk match it
- [ ] The sample specs are clear: 50 s, 1920×1080, 24 fps, 10 shots, five VO lines
- [ ] Every model passes the licence gate; no non-commercial or research weights are in the pipeline
- [ ] The [reference run page](/en/studio/run/) shows the film, QC numbers and sample kit

## Common failures and fixes

| Symptom | Cause | Fix first | Then |
|---|---|---|---|
| I do not know which page to open | Jumping straight to station 04 or 06 | Read [the sample project](/en/studio/project/) and [Brief](/en/studio/brief/) | Walk 00→09 in order |
| A downloaded model turns out to be unusable commercially | Looking at quality and not the model card | Check [Licences](/en/studio/stack/licenses/) | Replace with an Apache-2.0 or in-limit model |
| VRAM runs out on a 24GB card | Image and video workflows resident at once | Close idle image workflows in ComfyUI | Budget from `nvidia-smi` MiB and leave 1–2GB headroom |
| The film does not match the page | Old template or old pack still open | Use the new pack from [Downloads](/en/studio/downloads/) | Clear browser cache and reopen the project |

## Cost and time

| Item | Reference value |
|---|---|
| Money | 0 CNY local-only; optional cloud top-up capped at 50 CNY |
| Total GPU-only compute | 1,744.2 s ≈ 29.1 min (keyframes 157.8 + BGM 20.3 + LTX 1,566.1) |
| Shared GPU queue (separate) | 731.4 min (keyframes 366.6 + LTX 364.9) |
| Final film | 50.000 s, 1920×1080, 24 fps, −14.23 LUFS |
| First install + hands-on practice | 1–2 h + 6–10 h to walk all stations |

## Sources and next step

- LTX-Video official project: https://github.com/Lightricks/LTX-Video
- Qwen-Image official repository: https://github.com/QwenLM/Qwen-Image
- ACE-Step official repository: https://github.com/ace-step/ACE-Step
- Qwen3-TTS official repository: https://github.com/QwenLM/Qwen3-TTS

Next: read [the sample project](/en/studio/project/) for the big picture, then start at [00 Brief](/en/studio/brief/).