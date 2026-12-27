---
title: "Local benchmarks: The Ferry Lamp 50-second landscape film end to end"
summary: "Studio benchmarks page: on 2026-12-27 an RTX 5090 Laptop 24GB reference machine measured the whole 50-second landscape sample The Ferry Lamp: Qwen-Image 2512 ran 19 tasks (157.8 s, peak 23,678 MiB), Qwen3-TTS 15 takes (245.9 s) and ACE-Step 1.5 two score takes (20.3 s), LTX-2.5 ran 25 takes at 1280×704 (1,566.1 s, peak 23,936 MiB), FFmpeg cut in 14.4 s, final encode in 22.09 s, two-pass loudnorm, final measured −14.23 LUFS / TP −1.29 dBTP / LRA 6.40, QC 7/7. Includes stage tables, fair-comparison rules and how to write your own numbers to bench.jsonl."
lang: en
slug: studio-benchmarks
section: studio
type: studio
level: intermediate
deep_minutes: 10
hero_eyebrow: "BENCHMARKS"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-03-27'
source_kind: sourced
studio_phase: bench
hardware_tier: "Reference machine: RTX 5090 Laptop 24GB / Ultra 9 275HX / 63.4 GB RAM / Windows 11"
license_risk: "none"
benchmark_ref: "ferry-lamp-v2-2026-12-27"
task: {"output":"A clear reading of the benchmark tables plus a workflow to add your own machine's measurements to bench.jsonl","time":"10 minutes to read; 30–60 minutes to rerun locally","cost":"0 CNY","difficulty":"Intermediate: run commands and read tables","not_for":"Anyone who reads only the total score or ignores scope and not-run items"}
related: [ai.studio-stack-models, ai.studio-choose, ai.studio-voice, ai.studio-finish]
---

## The short version: 29.1 minutes of GPU compute for a QC 7/7 film

The reference machine ran all ten stations of *The Ferry Lamp* on 2026-12-27. Every number comes from real logs in `10_logs/` and `sample/logs/`, not marketing specs.

- **GPU-only compute: 1,744.2 s ≈ 29.1 minutes**: keyframes 157.8 s + score 20.3 s + LTX-2.5 shots 1,566.1 s. Shared GPU queue wait is listed separately: 731.4 minutes (keyframes 366.6 + LTX 364.9).
- **Overall VRAM peak 23,936 MiB** (LTX stage), Qwen-Image keyframes 23,678 MiB, score 14,600 MiB. A 24GB card works, but headroom is only 500–600 MiB.
- **Final film**: 50.000 s, 1920×1080, 24 fps, H.264 High 11,365 kbps, AAC 194 kbps; measured **−14.23 LUFS / TP −1.29 dBTP / LRA 6.40**; QC **7/7**; faster-whisper ASR found all five narration lines.
- **Selection order**: licence gate (unrestricted free commercial first, limited terms logged) → quality → fewest restrictions. The video model is LTX-2.5 under limited terms; image, voice and score are Apache-2.0. Zero-restriction video projects use Wan 2.2 5B.

<figure class="studio-figure" data-studio-figure="bench-scorecard">
  <img src="/assets/studio/diagrams/bench-scorecard-en.svg" alt="The Ferry Lamp benchmark scorecard: keyframes 157.8 s, score 20.3 s, LTX-2.5 1566.1 s, total GPU 1744.2 s, peak VRAM 23936 MiB, film 50 s 1080p24, loudness -14.23 LUFS, QC 7 of 7" width="960" height="420" loading="lazy" decoding="async">
  <figcaption>Figure 1 · Benchmark scorecard: three GPU stages add up to 29.1 minutes of compute <span class="media-credit">Original TVCN diagram · CC BY-SA 4.0</span></figcaption>
</figure>

## Measured stages

| Stage | Model / tool | Tasks | Compute | Queue (separate) | Peak VRAM |
|---|---|---|---|---|---|
| 04 Keyframes | Qwen-Image 2512 (Apache-2.0) | 19 (5 boards + 10 first frames + 4 q2 reruns) | 157.8 s (6.0–20.2 s each, mean 8.3 s) | 21,993.8 s (366.6 min) | 23,678 MiB |
| 05 Score | ACE-Step 1.5 turbo (Apache-2.0) | 2 × 50 s, pick 1 | 20.3 s (15.4 + 4.9 s) | — | 14,600 MiB |
| 05 Narration | Qwen3-TTS 0.6B CustomVoice (Apache-2.0, CPU) | 5 lines × 3 takes = 15 | 245.9 s (CPU) | — | — |
| 05 ASR check | faster-whisper small (MIT, CPU int8) | 15 takes + final film | 27.3 s (takes); final load 43.72 s + transcribe 3.41 s | — | — |
| 06 Shots | LTX-2.5 (limited free commercial) | 25 (24 first round + 1 S03 rerun) | 1,566.1 s (58.4–78.2 s each, mean 62.6 s) | 21,893.1 s (364.9 min) | 23,936 MiB |
| 07 Rough cut | FFmpeg `render-cut.mjs` | 10 shots → 50 s | 14.4 s | — | — |
| 08 Mix | FFmpeg `mix-audio.mjs` | 5 VO + BGM + AMB + 10 SFX | 0.45 s | — | — |
| 08 Loudness | FFmpeg two-pass loudnorm | 50 s | 0.93 + 0.90 s | — | — |
| 08 Encode | FFmpeg libx264 + AAC | 50 s 1080p24 | 22.09 s | — | — |
| 08 QC / poster | `qc-report.mjs` + ffprobe | 7 checks + 1 frame | 2.01 s + 0.57 s | — | — |

**GPU total** = 157.8 + 20.3 + 1,566.1 = **1,744.2 s (29.1 min)**, excluding CPU narration 245.9 s, ASR 27.3 s, finishing about 29 s and shared queue wait.

## Quality and delivery metrics

| Metric | Gate | Measured | Result |
|---|---|---|---|
| Duration | 50.000 s ±1 s | 50.000 s, 1200 frames at 24 fps | Pass |
| Resolution / codec | 1920×1080, H.264 High, 10–14 Mbps | High L4.2, 11,365 kbps, yuv420p | Pass |
| Audio | AAC 192k / 48kHz stereo | 194 kbps / 48kHz / 50.000 s | Pass |
| Integrated loudness | −14 ± 1 LUFS | −14.23 LUFS | Pass |
| True peak | ≤ −1 dBTP | −1.29 dBTP | Pass |
| Loudness range | Reported, no hard gate | LRA 6.40 (dynamic pass2 6.20) | Recorded |
| Subtitles | 5 cards matching VO timing | 5 cards, 394 bytes, error ≤ 0.11 s | Pass |
| QC total | 7 / 7 | 7 / 7 | Pass |
| ASR check | All five VO lines appear | 5 / 5; two homophones (“找到岸→找到暗”, “桥通了→瞧通了”) | Pass, subtitles not changed |

**Trade-offs**

| Decision | Measured difference | Result |
|---|---|---|
| S03 t1/t2 grew a strange old man | Lamp close-up prompt lacked “no people”; negative lacked person terms | Synced source + `S03.vneg`, reran one take; t3 adopted (seed 20261561, 77.6 s, 23,280 MiB) |
| First-frame q1 vs q2 | S03 q1 glasses/beard drift; S04 q1 glasses + two lamps; S05 q1 moustache; S10 q1 Ahai became a child in blue | Four q2 reruns avoided four video reruns |
| S08 background has extra decorative lamps | Minor deviation from “only one lamp”, story intact | Kept and recorded as a known minor flaw; same for a faint frame in S10's distance |
| 731-minute queue | Shared GPU long jobs | Execution and queue reported separately |

## Fair comparison rules

1. **Same task set**: I2V compares 5-second 1280×704 clips from a first frame; T2I compares one 1280×720 landscape frame; TTS compares the same 16-character Chinese line.
2. **Same hardware and software**: RTX 5090 Laptop 24GB, driver 621.47, ComfyUI 0.50.0, FFmpeg 9.0.1, Node v26.8.1.
3. **Execution and queue separate**: `elapsed_s` from execution_start to execution_success; `queue_s` logged separately.
4. **Hard quality rules, not vibes**: identity consistency (glasses, beard, clothes), composition constraints (one lamp, no people), face and hand stability, camera control, lamp exposure.
5. **At least 2 takes before comparing**: single draws are noisy; the sample had clear failures among 25 takes.
6. **Licence and cost side by side**: no non-commercial models; LTX-2.5 limited terms never mixed with Apache-2.0.

**Add your own measurements**

```powershell
'{"stage":"keyframes","model":"qwen-image-2512","tasks":19,"elapsed_s":157.8,"queue_s":21993.8,"peak_vram_mib":23678,"hardware":"RTX 5090 Laptop 24GB"}' | Add-Content -Encoding utf8 .\bench.jsonl
'{"stage":"video","model":"ltx-2.5","tasks":25,"elapsed_s":1566.1,"queue_s":21893.1,"peak_vram_mib":23936,"hardware":"RTX 5090 Laptop 24GB"}' | Add-Content -Encoding utf8 .\bench.jsonl
```

## Worked example: The Ferry Lamp

- **Project**: 16:9, 50.000 s, 10 shots × 5 s, five narration lines, no dialogue; three acts Keep → Light → Handover.
- **Final keyframes**: boards K1_laozhou_t2, K2, K3, K4; q1 for S01/S02/S06/S07/S08/S09; q2 for S03 (seed 20262248), S04 (20262255), S05 (20262262), S10 (20262297).
- **Chosen takes**: S01 t3, S02 t2, S03 t3, S04 t1, S05 t1, S06 t1, S07 t2, S08 t2, S09 t2, S10 t1; native 1280×704, 121 frames, 24 fps, 5.04 s → hard cut 5.000 s.
- **Chosen voice**: take 3/3/3/2/3; score take 1; ambience and ten effects self-made.
- **Final file**: `final.mp4` 72,282,965 B, sha `02a944b9ce5acd397324a5ca24cc33295edb92850df6a016e52f8d3c48f34c03`; `final.srt` 394 B; `cover.png` 1,516,302 B.
- **Packs**: delivery zip 75,133,118 B; sample kit 77 files, 31,626,359 B.

## Acceptance checklist

- [ ] Every stage's `elapsed_s`, `queue_s` and `peak_vram_mib` comes from logs
- [ ] GPU total equals the sum: 157.8 + 20.3 + 1,566.1 = 1,744.2 s
- [ ] Loudness, true peak, bitrate and duration measured from the final file or `qc.json`
- [ ] Comparisons align task set, resolution, hardware and software versions
- [ ] At least 2 takes per shot, failures kept and reasons written
- [ ] Licence column distinguishes Apache-2.0 / MIT / OFL / self-made / limited terms
- [ ] Your own numbers written to `bench.jsonl` with hardware and date

## Common failures and fixes

| Symptom | Cause | Fix first | Then |
|---|---|---|---|
| Thinking the whole film takes half an hour | Ignoring 731 min queue and 6–10 h human time | Separate compute, queue and human hours | Plan buffers in the schedule |
| Keyframes fast, 25 video takes take six hours | Queue occupied by other long jobs | Read `queue_s` in `takes-log.jsonl` | Run batches overnight or on an exclusive GPU |
| Another model seems twice as fast | Different resolution, frames or take count | Align tasks and 121 frames at 1280×704 | Rerun same prompt and seed |
| Label says −14 LUFS but final measures lower | Confused target with measurement | Read `qc.json` and remeasure the final file | Rerun two-pass loudnorm with dynamic fallback |
| Judging from one take | Single draw noise | 2 takes per shot, 3 for heroes | Score against hard rules; keep rejection notes |

## Cost and time

| Item | Reference |
|---|---|
| 19 keyframe tasks | 157.8 s compute + 366.6 min queue, peak 23,678 MiB |
| 2 score takes | 20.3 s compute, peak 14,600 MiB |
| 15 voice takes + ASR | 245.9 s + 27.3 s (CPU) |
| 25 LTX-2.5 takes | 1,566.1 s compute + 364.9 min queue, peak 23,936 MiB |
| Finishing (cut, mix, loudnorm, encode, QC) | About 41 s |
| Total GPU compute | **1,744.2 s ≈ 29.1 min** |
| Money | 0 CNY |

<!--STUDIO:bench-->

## Sources and next step

- LTX-Video: https://github.com/Lightricks/LTX-Video
- Qwen-Image: https://github.com/QwenLM/Qwen-Image
- FFmpeg loudnorm: https://ffmpeg.org/ffmpeg-filters.html#loudnorm
- Reference run: [Reference run](/en/studio/run/)

Next: read [Station 05 Voice](/en/studio/voice/) and [Station 06 Video](/en/studio/video/), or download the [starter pack](/en/studio/downloads/) and rerun it yourself.