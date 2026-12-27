---
title: "Station 08 Subtitles, mix and export: one pipeline to final.mp4, final.srt and qc.md"
summary: "Studio station 8: mix-audio.mjs places five narration lines, the score, dynamic ambience and ten effects from timeline.json into a 50-second 48 kHz/24-bit stereo mix; FFmpeg loudnorm runs twice to reach −14 LUFS and true peak ≤ −1 dBTP; final.mp4 is exported at 1920×1080 24 fps, H.264 High 10–14 Mbps, AAC 192k/48k with a cool-shadow warm-highlight grade, title card and five subtitles; qc-report.mjs runs all 7 checks. Includes measured numbers and an acceptance checklist."
lang: en
slug: studio-finish
section: studio
type: studio
level: intermediate
deep_minutes: 12
hero_eyebrow: "STATION 08 · SUBTITLES / MIX / EXPORT"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_step: 8
studio_phase: station
studio_outputs: ["08_finish/final.mp4", "08_finish/final.srt", "08_finish/final-poster.jpg", "08_finish/cover.png", "08_finish/qc.md", "08_finish/qc.json"]
local_stack: "Node + FFmpeg (mix-audio.mjs, qc-report.mjs, two-pass loudnorm) + faster-whisper (transcript check) + LXGW WenKai (OFL 1.1 subtitle font)"
hardware_tier: "A/B/C all work; CPU can run whisper small and the export"
license_risk: "check"
benchmark_ref: "ferry-lamp-v2-2026-12-27"
task: {"output":"final.mp4 (1920×1080, 24 fps, 50 s, −14 LUFS), final.srt (five subtitles), qc.md and qc.json","time":"About 25 minutes","cost":"0 CNY","difficulty":"Intermediate: copy FFmpeg/Node commands and read QC numbers","not_for":"Anyone publishing without loudness correction or QC"}
related: [ai.studio-edit, ai.studio-deliver, ai.studio-benchmarks, ai.studio-voice]
---

## The short version: subtitles share VO timing, mix reads the timeline, loudness runs twice, QC signs off

Station 08 turns the rough cut into a finished film in one pass: **mix → two-pass loudnorm → grade + title + five subtitles → encode → poster frame → 7 QC checks**. Every input comes from `timeline.json`; do not retype numbers by hand.

- **Five subtitles = five narration lines**: in point matches VO; out point = VO out + 0.12 s. Use the open font **LXGW WenKai Medium (OFL 1.1)**, not a commercial system font.
- **Two-pass loudnorm**: pass 1 measures input; pass 2 normalises from those measurements. If LRA exceeds target, fall back to dynamic; QC uses the final measured file.
- **qc-report.mjs** checks 7 hard gates: resolution, frame rate, duration, video codec/bitrate, audio parameters, loudness/true peak, subtitle count and timecodes. Any failure blocks delivery.

**Not for**: skipping loudness correction, ignoring QC numbers, or asking the image model to “write subtitles” in the picture.

## Inputs and pre-flight

| Input | Where from | If missing |
|---|---|---|
| `07_edit/edit_v1.mp4` | [Station 07](/en/studio/edit/) | No picture to finish |
| `timeline.json` | Project root | Sound, subtitles and QC have no source |
| `05_audio/` (5 VO + BGM + AMB + 10 SFX) | [Station 05](/en/studio/voice/) | Missing stems and wrong loudness |
| `final.srt` five cards | Generated from `timeline.json` | QC check 7 fails |
| Font and disk | LXGW WenKai Medium; ≥5GB free | Blank Chinese glyphs or disk full |

## Local route (main path)

1. **Write `final.srt`** from `timeline.json`: 0.600→4.227, 5.800→9.337, 15.500→19.505, 30.600→33.888, 45.400→48.820 seconds; UTF-8 without BOM.
2. **Mix five stem types**: `mix-audio.mjs` reads `voice`, `sfx` and `beds`, mixes to a 50-second 48kHz stereo `mix.wav`: VO, ten effects, BGM +3.0 dB (fade in 1.5 s / out 2.0 s) and ambience −8.0 dB (fade in 0.6 s).
3. **Loudnorm twice**: pass 1 measured −18.12 LUFS and TP +0.01 dBTP; pass 2 output −14.11 LUFS / TP −1.50 dBTP / LRA 6.20 (dynamic).
4. **Final picture**: cool-cyan shadows and warm-yellow highlights (eq contrast 1.07, saturation 1.06), unsharp 5:5:0.35, light grain `noise alls=5`, vignette PI/6; title “渡 口 的 灯 / THE FERRY LAMP” 0.8–4.0 s; five bottom subtitles at y=h-118; fade in and out.
5. **Encode**: H.264 High L4.2, 1920×1080, 24fps, 10–14 Mbps (measured 11,365 kbps), yuv420p; AAC 48kHz stereo 192k (measured 194 kbps); `final.mp4` 50.000 s.
6. **Poster + QC + ASR check**: extract the 32.4 s frame for poster and cover; run `qc-report.mjs`; transcribe the final film with faster-whisper to confirm all five lines.

**Run it**

```powershell
node scripts/mix-audio.mjs --timeline timeline.json --audio 05_audio --out 08_finish/mix.wav

node scripts/qc-report.mjs `
  --file 08_finish/final.mp4 `
  --timeline timeline.json `
  --srt 08_finish/final.srt `
  --out 08_finish/qc.md
```

## Copyable subtitle template (`final.srt`)

```text
1
00:00:00,600 --> 00:00:04,227
明天大桥通车，这个渡口就要撤了。

2
00:00:05,800 --> 00:00:09,337
三十年，我每晚都在这儿点一盏灯。

3
00:00:15,500 --> 00:00:19,505
可今晚最后一条船，还没回来。

4
00:00:30,600 --> 00:00:33,888
只要灯还亮着，就有人能找到岸。

5
00:00:45,400 --> 00:00:48,820
桥通了，这盏灯得有人接着点。
```

<figure class="studio-figure" data-studio-figure="station-finish">
  <img src="/assets/studio/diagrams/station-finish-en.svg" alt="Station 8 export flow: rough cut plus multi-stem mix through two-pass loudnorm, grade, title and five subtitles, encode to 1920x1080 24fps H.264, seven QC checks, qc.md and poster frame" width="960" height="460" loading="lazy" decoding="async">
  <figcaption>Figure 1 · One pipeline: subtitles share VO timing, mix reads the timeline, loudness runs twice, QC checks 7 items <span class="media-credit">Original TVCN diagram · CC BY-SA 4.0</span></figcaption>
</figure>

## Worked example: The Ferry Lamp

| Item | Measured / recorded |
|---|---|
| Final specs | 50.000 s, 1920×1080, 24.00 fps, 1200 frames, H.264 High L4.2, 11,365 kbps, yuv420p |
| Audio | AAC 48 kHz stereo, 194 kbps, 50.000 s |
| Loudness (final) | **−14.23 LUFS, TP −1.29 dBTP, LRA 6.40** (QC limits −14±1 LUFS, TP ≤ −1 dBTP) |
| loudnorm record | pass1 input −18.12 LUFS / TP +0.01 dBTP; pass2 output −14.11 LUFS / TP −1.50 dBTP / LRA 6.20 (dynamic) |
| Subtitles | `final.srt` 394 bytes, 5 cards, matching VO in/out (±0.11 s) |
| Font | LXGW WenKai Medium v1.530 (SIL OFL 1.1) |
| Poster | frame 32.4 s (S07 storm, lamp blazing, boat turning); `final-poster.jpg` 193,659 B, `final-poster-web.jpg` 1280×720, `cover.png` 1920×1080 |
| QC | **7 / 7 pass** |
| Timings | mix 0.45 s; loudnorm 0.93 + 0.90 s; final encode 22.09 s; poster ffprobe 0.57 s; QC 2.01 s |
| ASR check | faster-whisper small: load 43.72 s, transcribe 3.41 s, language zh 1.0; all five VO lines present |

**Fixes and known issues**: FFmpeg `drawtext` rendered blank Chinese with `textfile=` on this machine; switching to inline `text=` and LXGW WenKai fixed it. Colloquial homophones in ASR (“找到岸” heard as “找到暗”, “桥通了” as “瞧通了”) are reported, not edited into the subtitles. The film has no human viewing test; QC is script checks plus frame inspection.

<figure class="studio-figure"><img src="/assets/studio/sample/evidence/08-final-poster.jpg" alt="The Ferry Lamp poster frame at 32.4 seconds: stormy night ferry lit by a warm brass lamp, a small boat heading toward the light" width="1280" height="720" loading="lazy" decoding="async"><figcaption>Frame at 32.4 s from the final film (downscaled from 1920×1080; grade and grain already applied). <span class="media-credit">AI-generated · reference-machine sample</span></figcaption></figure>

## Acceptance checklist

- [ ] `final.mp4` is 50.000 s ±1 s, 1920×1080, 24 fps CFR, H.264 High, 10–14 Mbps, AAC 192k/48k stereo
- [ ] Five subtitle cards, text identical to the five VO lines, timing error ≤ 0.11 s
- [ ] Measured −14±1 LUFS, true peak ≤ −1 dBTP
- [ ] Title and five subtitles legible; no blank glyphs or overflow
- [ ] Inspect 12 frames: no black frames, broken faces or extra hands; S03 has no people
- [ ] `qc.md` / `qc.json`: 7/7 pass, numbers match the final file
- [ ] ASR finds all five lines (homophones acceptable; missing words not)
- [ ] Font, music, effects and model licences logged; bytes and SHA-256 written to `manifest.json`

## Common failures and fixes

| Symptom | Cause | Fix first | Then |
|---|---|---|---|
| Loudness misses −14 LUFS or TP exceeds −1 dBTP | Only one loudnorm pass or forced linear | Run two passes and read pass1 measurements | If LRA exceeds target use dynamic, re-measure and report |
| Chinese subtitles or title blank | `textfile=` or wrong font path in FFmpeg | Use inline `text=` and point to the font file | Use LXGW WenKai Medium (OFL 1.1) everywhere |
| Bitrate drops to 5 Mbps or spikes to 20 | CRF or uncapped VBR | Set a 10–14 Mbps target range | Re-encode and trust `qc.json` |
| Subtitle vanishes early or late | Used planned duration instead of measured TTS | Use `timeline.json` subtitles | Regenerate `final.srt` and rerun QC check 7 |
| Frames show black or broken faces | Rough cut not inspected closely | Replace the take at Stations 07/06 | Rerun the finish script; never patch the final file |

## Cost and time

| Item | Reference |
|---|---|
| Mix | 0.45 s |
| Two loudnorm passes | 0.93 + 0.90 s |
| Final encode | 22.09 s |
| Poster + QC | 0.57 + 2.01 s |
| ASR check (CPU) | load 43.72 s + transcribe 3.41 s |
| Money | 0 CNY |

## Sources and next step

- FFmpeg loudnorm filter documentation: https://ffmpeg.org/ffmpeg-filters.html#loudnorm
- FFmpeg downloads and docs: https://ffmpeg.org/
- faster-whisper repository: https://github.com/SYSTRAN/faster-whisper

Next: [Station 09 Delivery and archive](/en/studio/deliver/) — pack the six deliverables, SHA-256 manifest and licence ledger.