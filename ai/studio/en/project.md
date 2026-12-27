---
title: "The Ferry Lamp: the 50-second landscape main sample project"
summary: "Studio's main sample The Ferry Lamp: 50 s landscape 16:9, 1920×1080, 24 fps, 10 shots × 5 s, five narration lines and no dialogue; two leads (Lao Zhou, Ahai), one ferry dock, one brass storm lamp. Contains the three-act ten-beat story, ten-shot table, five narration lines, 00–10 folder tree and completion gates that all ten stations reuse."
lang: en
slug: studio-project
section: studio
type: studio
level: beginner
deep_minutes: 10
hero_eyebrow: "SAMPLE PROJECT"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_phase: project
hardware_tier: "A/B/C"
license_risk: "check"
benchmark_ref: "ferry-lamp-v2-2026-12-27"
task: {"output":"One project brief that all ten stations reuse: shot list, narration, folder tree and completion gates","time":"10 minutes to read; 30 minutes to copy into your own project","cost":"0 CNY","difficulty":"Beginner: reading tables is enough","not_for":"People who want a different story first; finish this one once before swapping it"}
related: [ai.studio-brief, ai.studio-story, ai.studio-storyboard, ai.studio-downloads]
---

## The short version: deliberately small, but story-tight

*The Ferry Lamp* (渡口的灯) is the fixed sample project shared by all ten stations. It has **two characters, one ferry dock, one lamp, ten shots and 50 seconds**: small enough to finish on one 24GB laptop, yet every station has a real problem to solve: story logic, character consistency, continuity, sound stems and licence evidence.

- **Logline**: on the night before the new bridge opens, ferryman Lao Zhou lights the ferry lamp one last time; in the storm he waits for Ahai, the young man who has come to take the lamp, and hands it to him.
- **Three acts**: Keep (0–20 s) → Light (20–40 s) → Handover (40–50 s); five narration lines drive the plot; no dialogue.
- **Three sheets**: two character sheets (Lao Zhou, Ahai), two location sheets (dusk dock, storm dockside); the lamp is described in the dock sheets and shot prompts. Lao Zhou is the lead.
- **Route**: local-first: Qwen-Image 2512 landscape keyframes, LTX-2.5 landscape 1280×704 video, Qwen3-TTS narration, ACE-Step 1.5 score, numpy/scipy self-made ambience and effects, FFmpeg edit and export.

**Not for**: people who want a three-minute multi-character drama right away. Finish this 50 s film first.

## Specs and characters

| Item | Spec | Note |
|---|---|---|
| Title | 渡口的灯 / The Ferry Lamp | Chinese title “渡 口 的 灯” 0.8–4.0 s; fades out at 49.7 s |
| Aspect / resolution | 16:9 landscape, 1920×1080 | 1280×720 first frames and 1280×704 clips, finished at 1080p |
| Frame rate / duration | 24 fps, 50.000 s, 1200 frames | 10 shots × 5 s, hard cuts |
| Sound | Five narration lines, no dialogue; −14.23 LUFS / TP −1.29 dBTP / LRA 6.40 | VO, score, dynamic ambience and ten effects as stems |
| Lao Zhou | About 60, lean and weathered, short grey hair, **no glasses, no beard**; dark navy coarse-cloth jacket, sleeves rolled, grey towel on neck | Consistent across all ten shots |
| Ahai | About 22, short black hair, darker skin; dark olive old rain cape with hood down, dark grey cloth clothes, wet trouser cuffs | Appears in S08–S10 |
| Locations / prop | Two dock boards: dusk dock and storm dock; one brass kerosene storm lamp | “Only one lamp” is a hard rule for S04 |
| Folder name | `ferry-lamp-film/` | 00–10 layout below |

## Ten beats and ten shots

| Shot | Time | Scale / move | Beat | Visual | VO |
|---|---|---|---|---|---|
| S01 | 0–5 s | Extreme wide / slow push-in | Opening | Dusk ferry dock; Lao Zhou's back hangs the lamp on a post | VO-1 |
| S02 | 5–10 s | Medium / static with slight drift | Routine | Side view wiping lamp glass, towel on shoulder | VO-2 |
| S03 | 10–15 s | Close-up / static | Wind rises | Flame bends in wind, first rain drops on the post; **no person** | — |
| S04 | 15–20 s | Wide / static | Obstacle | Storm night, his back faces the river, white waves, empty rope swinging, only one lamp | VO-3 |
| S05 | 20–25 s | Over-shoulder medium-close / slow push-in | Discovery | Small boat on the river flashes its lamp three times; back of head only | — |
| S06 | 25–30 s | Close-up / static | Decision | Two hands shield the flame; a match lights the wick | — |
| S07 | 30–35 s | Extreme wide / slow truck | Turn | Dock lamp blazes; the boat turns toward the light (poster frame 32.4 s) | VO-4 |
| S08 | 35–40 s | Medium-wide / static | Landing | Ahai steps onto the dock, wipes rain, looks at the lamp | — |
| S09 | 40–45 s | Close-up / static | Handover | Old hand offers the lamp handle; young hand takes and grips it | — |
| S10 | 45–50 s | Extreme wide / slow pull-back | Aftertaste | Dawn mist and cable-stayed bridge; two backs, the lamp on the post, a ferry passing | VO-5 |

<figure class="studio-figure" data-studio-figure="shot-map">
  <img src="/assets/studio/diagrams/shot-map-en.svg" alt="The Ferry Lamp ten-shot timeline: S01 to S10, 5 seconds each for 50 seconds; three acts Keep 0–20, Light 20–40, Handover 40–50; five narration lines enter at 0.6, 5.8, 15.5, 30.6 and 45.4 seconds" width="960" height="400" loading="lazy" decoding="async">
  <figcaption>Figure 1 · Ten-shot timeline, three acts and five narration positions <span class="media-credit">Original TVCN diagram · CC BY-SA 4.0</span></figcaption>
</figure>

## Five narration lines (measured durations)

| ID | Shot | In–out | Duration | Text |
|---|---|---|---|---|
| VO-1 | S01 | 0.6–4.107 s | 3.507 s | 明天大桥通车，这个渡口就要撤了。 |
| VO-2 | S02 | 5.8–9.217 s | 3.417 s | 三十年，我每晚都在这儿点一盏灯。 |
| VO-3 | S04 | 15.5–19.385 s | 3.885 s | 可今晚最后一条船，还没回来。 |
| VO-4 | S07 | 30.6–33.768 s | 3.168 s | 只要灯还亮着，就有人能找到岸。 |
| VO-5 | S10 | 45.4–48.7 s | 3.300 s | 桥通了，这盏灯得有人接着点。 |

## Folder tree

```text
ferry-lamp-film/
├─ 00_brief/        # brief, specs, licence gate, checklist
├─ 01_story/        # three-act ten-beat story-beats.md
├─ 02_script/       # three scenes, VO table, prompt drafts
├─ 03_storyboard/   # shotlist.csv (10 rows × 11 columns)
├─ 04_keyframes/    # 5 boards, 10 final frames, q1/q2 candidates
├─ 05_audio/        # vo_1..5.wav, vo.wav, bgm.wav, amb_weather.wav, 10 sfx
├─ 06_takes/        # 25 raw takes + good/S01–S10.mp4
├─ 07_edit/         # edit_v1.mp4, render-cut.log, edit-notes.md
├─ 08_finish/       # final.mp4, final.srt, cover.png, poster, qc.md, qc.json
├─ 09_delivery/     # delivery zip, manifest.json, SHA256SUMS.txt, evidence/
├─ 10_logs/         # content.mjs, shot-log.csv, takes-log.jsonl, keyframes-log.jsonl
└─ timeline.json    # single source of truth
```

## Worked example: reference run result

On 2026-12-27 the RTX 5090 Laptop 24GB machine (Ultra 9 275HX, 63.4GB RAM, ComfyUI 0.50.0, FFmpeg 9.0.1) ran all stations. Final film: **50.000 s, 1920×1080, 24 fps, H.264 High 11,365 kbps, AAC 194 kbps, 72,282,965 B**, measured −14.23 LUFS / TP −1.29 dBTP / LRA 6.40, QC 7/7, all five VO lines found by ASR.

| Stage | Measurement |
|---|---|
| 04 Keyframes | 19 Qwen-Image 2512 tasks, 157.8 s compute, peak 23,678 MiB; S03/S04/S05/S10 use q2 |
| 05 Voice | Qwen3-TTS 15 takes 245.9 s (CPU); ACE-Step 2 takes 20.3 s (peak 14,600 MiB); self-made ambience + ten effects |
| 06 Video | LTX-2.5 25 takes, 1,566.1 s compute, 21,893.1 s queue, peak 23,936 MiB; single take 58.4–78.2 s |
| 07 Edit | 10 hard cuts, 50 s rough cut, 14.4 s |
| 08 Finish | mix 0.45 s, loudnorm 0.93 + 0.90 s, final encode 22.09 s, QC 2.01 s |
| 09 Deliver | delivery zip 75,133,118 B; sample kit 77 files 31,626,359 B |

**Licence boundary**: Qwen-Image 2512, Qwen3-TTS 0.6B CustomVoice, ACE-Step 1.5 turbo are Apache-2.0; faster-whisper small is MIT; LXGW WenKai Medium is OFL 1.1; ambience and ten effects are self-made; LTX-2.5 is limited free commercial (about < US$10M annual revenue, no direct competition), logged. Zero-restriction projects switch video to Wan 2.2 5B (Apache-2.0).

## Acceptance checklist

- [ ] I can name the three acts: Keep 0–20 s, Light 20–40 s, Handover 40–50 s
- [ ] Ten shots in order, 50.000 s ±1 s
- [ ] Lao Zhou consistent in all ten shots (no glasses, no beard, navy jacket, grey towel); Ahai consistent
- [ ] S03 no people; S04 one lamp; S05 back of head only
- [ ] Five VO lines present and inside their shots
- [ ] `timeline.json`, shotlist, audio cues and subtitles agree
- [ ] `license-ledger.csv` explains every asset

## Common failures and fixes

| Symptom | Cause | Fix first | Then |
|---|---|---|---|
| Lao Zhou wears glasses or grows a beard | Wrong first frame or prompt omits the rule | Use the selected q2 first frame at Station 04 | Rerun only that shot's take |
| A stranger appears in S03 | Prompt has no “no people” rule and shot negative lacks person terms | Sync prompt and add `S03.vneg` | Rerun one take and inspect frames |
| S04 shows two lamps | First frame brought in a second light | Regenerate a first frame with “only one hung lamp” | Rerun that shot |
| Ahai looks like a child or wears a blue jacket | Far-shot description too thin | Add “about 22, olive rain cape, dark grey clothes” | Prefer medium-wide shots or back views |
| Film ends short of 50 s | Old template cut points reused | Use ten cut points from `timeline.json` | Rerun `render-cut.mjs` and check duration |

## Cost and time

| Stage | Reference time |
|---|---|
| 04 Keyframes, 19 tasks | 157.8 s (+ 366.6 min shared queue) |
| 05 TTS + BGM + ASR | 245.9 + 20.3 + 27.3 s |
| 06 Video, 25 takes | 1,566.1 s (+ 364.9 min shared queue) |
| 07–08 Edit, mix, encode, QC | 14.4 s + about 29 s |
| Total GPU compute | **1,744.2 s ≈ 29.1 min** |
| Peak VRAM | 23,936 MiB |
| Money | 0 CNY |

## Sources and next step

- Reference run: [Reference run](/en/studio/run/)
- Qwen-Image: https://github.com/QwenLM/Qwen-Image
- LTX-Video: https://github.com/Lightricks/LTX-Video
- ACE-Step: https://github.com/ace-step/ACE-Step

Next: start at [00 Brief](/en/studio/brief/) and copy *The Ferry Lamp* into your own project.