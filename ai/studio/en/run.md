---
title: "Reference run log: The Ferry Lamp, a 50 s landscape sample from 00 to 09"
summary: "On an RTX 5090 Laptop 24 GB reference machine, the ten Studio stations were re-run for a landscape main sample, The Ferry Lamp: 16:9 / 1920×1080 / 24 fps / 50 s / 10 shots × 5 s / 5 narration lines. Qwen-Image 2512 ran 19 landscape jobs (15 first pass + 4 q2 retries) for 5 boards and 10 final first frames; Qwen3-TTS made 15 takes, 5 kept; ACE-Step 1.5 made two 50 s music beds; a 50 s adaptive ambience bed and ten action effects were synthesised; LTX-2.5 made 25 takes at 1280×704 (24 first-round + 1 no-person S03 re-roll); FFmpeg mixed five sound groups, two-pass loudnorm, grade, open-font title and subtitles, and seven QC checks. The film, subtitles, keyframes, stems, logs and sample kit are downloadable."
lang: en
slug: studio-run
section: studio
type: studio
level: beginner
deep_minutes: 15
hero_eyebrow: "Studio · reference-machine main sample"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_phase: run
hardware_tier: "A (24 GB)"
license_risk: "check"
task: {"Deliverable":"50 s 1920×1080 landscape film, final.srt, qc.md, ten-station run log and landscape sample kit","Time":"about one working day on the reference machine (including shared-GPU queue wait)","Cost":"zero local spend; electricity and hardware owned","Difficulty":"follow the ten stations; copy commands and read tables","Not for":"anyone expecting one-click output, native 1080p generation, or a universal quality promise"}
related: [ai.studio-keyframes, ai.studio-voice, ai.studio-video, ai.studio-benchmarks, ai.studio-downloads]
---

## Bottom line: 50 s landscape, a three-act story, ten stations re-run

This is the **2026-12-27 V2 reference-machine main-sample run log**: the fixed project The Ferry Lamp (50.000 s, 1920×1080, 24 fps, 10 shots × 5 s, 5 Chinese narration lines, no dialogue) was run end to end on an RTX 5090 Laptop 24 GB · Windows 11 · ComfyUI 0.50.0 · FFmpeg 9.0.1 machine from 00 to 09. Every time, VRAM reading, loudness value and master spec comes from raw local logs; the film, subtitles, keyframes, stems, logs and sample kit can be downloaded here.

- **AI-generated reference sample, not a universal quality promise.** Changing GPU, model version or seed changes the result; rejected takes and failure notes are kept.
- **Story and pacing**: a landscape three-act film — Keep (0–20 s) → Lamp (20–40 s) → Handover (40–50 s) — with 10 shots × 5 s and all 5 narration lines moving the plot; no dialogue.
- **Pipeline:** Qwen-Image 2512 made 5 reference boards + 10 1280×720 shot first frames (15 first-round + 4 q2 retries) → LTX-2.5 (1280×704 native, 24 fps, 121 frames) made 2–3 takes per shot, 24 in total, plus 1 no-person S03 re-roll (25 total) → render-cut hard-cuts ten shots → mix-audio mixes five sound groups (narration, music, adaptive ambience, ten effects) → two-pass loudnorm → cool-teal/warm-amber grade + unsharp + light grain + vignette + opening title + 5 Chinese subtitles → 7 QC checks.
- **Licences:** main video model LTX-2.5 (capped free commercial licence: entity annual revenue below about US$10M, check current official terms); Qwen-Image 2512 / Qwen3-TTS / ACE-Step 1.5 are Apache-2.0, faster-whisper is MIT. Title and subtitles use open-source **LXGW WenKai Medium (SIL OFL 1.1)** instead of proprietary system fonts; ambience and ten effects are procedural Python synthesis. **MiniMax H3 was a local technical comparison only, neither in the film nor published; SeedVR2 was not integrated or used.**
- **Zero-restriction alternative:** a new project that needs fully free commercial use with no limits should switch video to Wan 2.2 5B (Apache-2.0); it was not used in this film and is recorded only as a fallback.

<figure class="studio-figure" data-studio-figure="shot-map">
  <img src="/assets/studio/diagrams/shot-map-en.svg" alt="The Ferry Lamp ten-shot timeline and emotion curve: from 0 to 50 s, opening, routine, wind, obstacle, discovery, decision, turn, landing, handover, afterglow; five narration cues at 0.6, 5.8, 15.5, 30.6 and 45.4 s" width="960" height="420" loading="lazy" decoding="async">
  <figcaption>Figure 1 · Ten-shot timeline, emotion curve and five narration positions <span class="media-credit">Original TVCN diagram · CC BY-SA 4.0</span></figcaption>
</figure>

### Main sample spec sheet

| Aspect | The Ferry Lamp |
|---|---|
| Frame and length | **16:9 landscape 1920×1080 / 24 fps / 50.000 s / 1200 frames** |
| Story | **Three acts, ten beats: closing ferry → last boat in the storm → relighting the dock lamp → passing the lamp to the next generation**; 5 lines drive the plot |
| Keyframes | **Landscape 1280×720, 5 boards + 10 final first frames; 15 first pass + 4 q2 retries = 19 jobs** |
| Video | **10 shots: hero shots S01/S06/S07/S10 get 3 takes, the rest 2 = 24, plus 1 no-person S03 re-roll = 25; 1280×704 native at 24 fps** |
| Sound | **5 VO lines (15 takes → 5) + 50 s custom BGM (2 → 1) + 50 s adaptive weather bed (dusk → wind → storm → easing → dawn) + 10 action effects** |
| Finish | **cool-teal shadows + warm-amber highlights, unsharp, light grain, vignette, opening Chinese/English title (0.8–4.0 s), 5 Chinese subtitles, open font** |
| Master spec | **H.264 High 11,365 kbps · AAC 194k · 72,282,965 B · −14.23 LUFS / TP −1.29 dBTP / LRA 6.40** |

## Ten-station run log

<!--STUDIO:run-->

## Key numbers (all from local logs)

| Stage | Model / tool | Measured | Output |
|---|---|---|---|
| 00–03 text and storyboard | production pass finalised directly (no LLM call, stated plainly) | 10 beats, 5 VO lines (112 Chinese characters), 10 × 11 storyboard, cuts 0–50 s | project-brief / story-beats / script / shotlist.csv / timeline.json |
| 04 keyframes | Qwen-Image 2512 (landscape workflow) | 19/19 jobs succeeded (15 first pass + 4 q2 retries); 157.8 s GPU execution; peak 23,678 MiB | 5 reference boards + 10 final 1280×720 first frames (plus 4 q2 alternates) |
| 05 sound | Qwen3-TTS 0.6B CustomVoice (CPU) + ACE-Step 1.5 turbo | 15 TTS takes → 5 (245.9 s); two 50 s BGM takes → 1 (20.3 s); self-made 50 s ambience + 10 effects; ASR 15 takes + final (27.3 s) | vo.wav / bgm.wav / amb_weather.wav / sfx_*.wav × 10 |
| 06 video | LTX-2.5 i2v 1280×704 5 s | 25 takes 1,566.1 s (58.4–78.2 s each); peak 23,936 MiB; shared queue 21,893.1 s excluded | 25 raw takes (incl. S03 re-roll) → 10 `06_takes/good/S01–S10.mp4` |
| 07–08 edit and finish | render-cut → mix-audio → two-pass loudnorm → grade/title/subs → QC | render-cut 14.39s / mix-audio 0.45s / loudnorm-pass1 0.93s / loudnorm-pass2 0.9s / final-encode 22.09s / poster-ffprobe 0.57s / qc-report 2.01s | final.mp4 · final.srt · qc.md · final-poster.jpg |
| 09 delivery | sha256 + manifest + sample-kit | site sample 70 files / 76.09 MB; kit 77 files / 30.16 MB; total 106.25 MB | six-piece pack + manifest + ferry-lamp-sample-kit.zip |

**Master measured:** 50.000 s · 1920×1080 · 24 fps · 1200 frames · H.264 High 11,365 kbps · AAC 194k · 72,282,965 B; **audio:** −14.23 LUFS · TP −1.29 dBTP · LRA 6.40 · 5 subtitles aligned; **QC:** 7 / 7 passed. Full JSON and per-station details are on this page and under `assets/studio/sample/logs/`.

## Known limits (stated plainly)

- **1080p is a finishing upscale, not native 1080p:** LTX-2.5 ran at 1280×704 native → Lanczos + unsharp to 1920×1080; SeedVR2 was not integrated. True 1080p detail would need a separate upscaler test.
- **Limited cross-shot character consistency:** first frames and takes are generated shot by shot; Lao Zhou and Ahai still drift in face shape and hands between wide shots, profiles and close-ups. Selection can only choose the best take.
- **Every cut is a 5 s hard cut:** no transitions or longer shots; that is the pacing limit of the 5 s LTX workflow.
- **No human blind review or human viewing test:** QC is automated script checks plus AI/proxy frame review; the page does not claim human sign-off.
- **Shared GPU queue:** keyframes, BGM and LTX shared the queue with another project; `queue_s` is reported separately and never mixed into GPU execution time.
- **H3 and Wan 2.2:** H3 was tested locally for comparison only, not in the film and not published; Wan 2.2 is only an unrestricted fallback and was not used for the main sample.

## Sources

- ComfyUI licence (GPL-3.0): https://github.com/comfyanonymous/ComfyUI/blob/master/LICENSE
- Qwen-Image / Qwen3-TTS repositories: https://github.com/QwenLM
- ACE-Step repository: https://github.com/ace-step/ACE-Step
- faster-whisper repository (MIT): https://github.com/SYSTRAN/faster-whisper
- LXGW WenKai font (SIL OFL 1.1): https://github.com/lxgw/LxgwWenKai

## How to use this log

1. **Watch the film first, then read numbers:** check whether the 50 s cut, three-act pacing, five narration lines, opening title and subtitles are what you want.
2. **Compare station by station:** each station lists input → real result → pitfall and fix → measured table → outputs. Start at the station where you are stuck, then open the tutorial pages for [station 04 keyframes](/en/studio/keyframes/), [station 05 sound](/en/studio/voice/) and [station 06 video](/en/studio/video/).
3. **Download and reproduce:** the top of the page offers the film, `final.srt`, QC report and sample kit; the full starter pack is on the [downloads page](/en/studio/downloads/) (v2.2.0, with the four workflows and The Ferry Lamp 50-second timeline unified).
4. **Check the boundary:** this proves the path ran on the reference machine, not that macOS, AMD, 8–12 GB GPUs or CPU-only machines will match its speed or quality; those tiers remain advice, not tested here.

## Reproduction and boundaries

- Machine and software versions are on [hardware](/en/studio/stack/hardware/) and [model matrix](/en/studio/stack/models/); all timings and VRAM are single-machine, single-day readings, not long-term averages.
- Stations 01–03 did not call Ollama this round; the [benchmarks page](/en/studio/benchmarks/) lists only The Ferry Lamp V2 end-to-end measurements, with no mixed datasets.
- Only commercially usable models and assets (including capped free commercial licences) are used; the font is open-source LXGW WenKai (OFL 1.1); per-item evidence is on the [licences page](/en/studio/stack/licenses/) and in `license-ledger.csv` inside the sample kit.
- Templates, diagrams, sample kits and all ten station lessons now follow The Ferry Lamp V2 specs; the site and download cards promote only this version.
