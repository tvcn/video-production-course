---
title: "Station 05 Voice and sound: narration, score, ambience and effects on four separate stems"
summary: "Studio station 5: use Qwen3-TTS 0.6B CustomVoice (Apache-2.0, CPU) to generate three takes for each of five narration lines and pick the best; ACE-Step 1.5 turbo (Apache-2.0) for two 50-second score candidates; numpy/scipy to synthesise a dynamic 50-second weather bed and ten action effects. All stems are 48 kHz / 24-bit WAV with a timecode table, voice-rights logging, ASR playback checks and copy-ready prompts."
lang: en
slug: studio-voice
section: studio
type: studio
level: intermediate
deep_minutes: 10
hero_eyebrow: "STATION 05 · VOICE"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_step: 5
studio_phase: station
studio_outputs: ["05_audio/vo_1.wav … vo_5.wav", "05_audio/vo.wav", "05_audio/bgm.wav", "05_audio/amb_weather.wav", "05_audio/sfx_*.wav × 10", "05_audio/audio-cue.md"]
local_stack: "Qwen3-TTS 0.6B CustomVoice (narration, CPU) + ACE-Step 1.5 turbo (score, GPU) + numpy/scipy (ambience and effects) + faster-whisper small (ASR check)"
hardware_tier: "Narration and ASR run on CPU; score generation needs about 14GB VRAM (reference peak 14,600 MiB)"
license_risk: "check"
benchmark_ref: "ferry-lamp-v2-2026-12-27"
task: {"output":"vo.wav (five lines), bgm.wav (50 s), amb_weather.wav (50 s), ten sfx wav files and audio-cue.md","time":"30–45 minutes","cost":"0 CNY (local generation + self-made synthesis)","difficulty":"Intermediate: handle voice rights, stems and levels","not_for":"Anyone who wants to clone a celebrity or streamer voice"}
related: [ai.studio-keyframes, ai.studio-edit, ai.studio-finish, ai.studio-stack-licenses]
---

## The short version: four stems, kept separate

Sound is not “add music at the end”; it sets the cutting rhythm. Station 05 produces four stems: **five narration lines, a 50-second score, a dynamic 50-second ambience and ten action effects**, all 48 kHz / 24-bit WAV, then placed by `timeline.json`.

- **Narration**: Qwen3-TTS 0.6B CustomVoice (Apache-2.0), speaker `Uncle_Fu`, CPU; 3 takes per line, 15 takes total; ASR-check each take, trim silence and normalise RMS to about −19 dBFS. Picked takes: 3 / 3 / 3 / 2 / 3.
- **Score**: ACE-Step 1.5 turbo (Apache-2.0), two 50-second instrumentals, pick take 1; measure LUFS before deciding the mix gain (+3.0 dB, fade in 1.5 s, fade out 2.0 s).
- **Ambience and effects**: numpy + scipy synthesis, no third-party samples; the ledger says “self-made”. The 50 s ambience moves dusk river → wind → storm → rain easing → dawn, mixed at −8.0 dB with 0.6 s fade-in.
- **Voice rights**: use only a clearly licensed synthetic speaker or your own recording; never clone someone without permission.

**Not for**: cloning a celebrity or streamer voice, or dropping random “free” sound packs into a commercial film.

## Inputs and pre-flight

| Input | Where from | If missing |
|---|---|---|
| Five narration lines and in points | [Station 02](/en/studio/script/) | No cue times |
| Action timings | `shotlist.csv` and `timeline.json` | Effects miss the action |
| Voice licence note | Model card / consent record | Can't declare commercial use |
| Output folders | `05_audio/`, `10_logs/` | Stems and logs mix up |

## Local route (main path)

1. **Generate narration takes**: 3 takes per line with Qwen3-TTS (CPU), filenames `vo_1_take1.wav … vo_5_take3.wav`, 48 kHz / 24-bit mono.
2. **ASR-check and pick**: transcribe every take with faster-whisper small (CPU int8); reject any take with missing or changed words. Trim head/tail silence and normalise RMS; record picks in `vo-selection.json`.
3. **Generate the score**: two ACE-Step 1.5 turbo 50 s instrumentals (66 bpm, D minor, no drums, no vocals); measure LUFS and pick take 1. Write gain, fades and source into `timeline.json` beds.
4. **Synthesise ambience and ten effects**: create `amb_weather.wav` and `sfx_*.wav` with numpy/scipy; place each effect 0.1–0.2 s before its action point; tails may ring over a cut by up to 1 s.
5. **Place on the timeline**: VO starts at 0.6, 5.8, 15.5, 30.6 and 45.4 seconds; effects follow the table below.
6. **Write `audio-cue.md`**: source, licence, duration, gain and timecode for every file; Stations 07 and 08 read the same JSON.

## Copyable prompts

```text
[VO line prompt · restrained, slow, no rising ending]
明天大桥通车，这个渡口就要撤了。
```

```text
[BGM prompt]
cinematic ambient folk score, solo cello, soft felt piano, distant warm strings, slow emotional build from lonely dusk through tense rain to hopeful release, instrumental, no vocals, no drums, 66 bpm, D minor, 50 seconds
```

<figure class="studio-figure" data-studio-figure="station-voice">
  <img src="/assets/studio/diagrams/station-voice-en.svg" alt="Four sound stems: five narration lines at 0.6 to 4.107, 5.8 to 9.217, 15.5 to 19.385, 30.6 to 33.768 and 45.4 to 48.7 seconds; a 50-second score; dynamic ambience; ten effects aligned to action points" width="960" height="400" loading="lazy" decoding="async">
  <figcaption>Figure 1 · Four stems on the 50-second timeline: narration, score, ambience and ten action effects <span class="media-credit">Original TVCN diagram · CC BY-SA 4.0</span></figcaption>
</figure>

## Worked example: The Ferry Lamp

| VO | Shot | In–out | Duration | Take | Line |
|---|---|---|---|---|---|
| VO-1 | S01 | 0.6–4.107 s | 3.507 s | 3 | 明天大桥通车，这个渡口就要撤了。 |
| VO-2 | S02 | 5.8–9.217 s | 3.417 s | 3 | 三十年，我每晚都在这儿点一盏灯。 |
| VO-3 | S04 | 15.5–19.385 s | 3.885 s | 3 | 可今晚最后一条船，还没回来。 |
| VO-4 | S07 | 30.6–33.768 s | 3.168 s | 2 | 只要灯还亮着，就有人能找到岸。 |
| VO-5 | S10 | 45.4–48.7 s | 3.300 s | 3 | 桥通了，这盏灯得有人接着点。 |

**Score and ambience**

| Stem | File | Source / licence | Mix placement |
|---|---|---|---|
| BGM | `bgm.wav` | ACE-Step 1.5 turbo (Apache-2.0), take 1 of 2, 50 s | +3.0 dB; fade in 1.5 s / fade out 2.0 s |
| AMB | `amb_weather.wav` | numpy/scipy self-made, 50 s weather bed | −8.0 dB; fade in 0.6 s |

**Ten action effects (all self-made)**

| ID | File | Shot | Start | Duration | Action | Gain |
|---|---|---|---|---|---|---|
| SFX-1 | sfx_lamp_hang.wav | S01 | 2.15 s | 1.4 s | 2.20 s hang lamp | −8 dB |
| SFX-2 | sfx_wipe.wav | S02 | 5.80 s | 2.2 s | 5.90 s wipe cloth | −12 dB |
| SFX-3 | sfx_gale.wav | S03 | 10.10 s | 2.8 s | 10.30 s wind rises | −9 dB |
| SFX-4 | sfx_thunder.wav | S03 | 11.40 s | 4.2 s | 11.60 s thunder | −10 dB |
| SFX-5 | sfx_rope.wav | S04 | 15.80 s | 2.4 s | 16.00 s loose rope | −10 dB |
| SFX-6 | sfx_match.wav | S06 | 25.55 s | 1.8 s | 25.65 s strike match | −7 dB |
| SFX-7 | sfx_flame.wav | S06 | 26.35 s | 2.6 s | 26.50 s flame relights | −8 dB |
| SFX-8 | sfx_boat_bump.wav | S08 | 35.20 s | 2.8 s | 35.30 s boat bumps dock | −7 dB |
| SFX-9 | sfx_steps.wav | S08 | 36.35 s | 2.8 s | 36.45 s steps on dock | −9 dB |
| SFX-10 | sfx_lamp_handle.wav | S09 | 41.45 s | 1.6 s | 41.55 s lamp handle | −6 dB |

**Reference measurements**: Qwen3-TTS 15 takes 245.9 s (CPU); ACE-Step 2 takes 20.3 s, peak 14,600 MiB; faster-whisper 15 takes + final film 27.3 s. TTS take `vo_3_take1` dropped a character and was caught by ASR; BGM gain was rewritten after measuring raw LUFS.

<figure class="studio-figure"><img src="/assets/studio/sample/evidence/05-audio-waveforms.jpg" alt="Four audio waveform rows: narration full track, 50-second score, dynamic weather ambience and final mix" width="1200" height="600" loading="lazy" decoding="async"><figcaption>Station 05 waveforms: narration (yellow), score (blue), dynamic ambience (green) and final mix (red), from the real WAV files. <span class="media-credit">AI-generated · reference-machine sample</span></figcaption></figure>

## Acceptance checklist

- [ ] Narration, score, ambience and effects are separate 48 kHz / 24-bit WAV files
- [ ] Five lines under 5 s, no overlap, each inside its own shot
- [ ] At least 2 takes per line; ASR check shows no missing or changed words
- [ ] Each effect starts within 0.25 s before its action; tails over a cut ≤ 1 s
- [ ] Score and ambience gains come from measured LUFS, not a guess
- [ ] Every item is in `license-ledger.csv` (self-made or CC0 source)
- [ ] Voice rights traceable; no unauthorised cloning
- [ ] `audio-cue.md` matches `timeline.json`

## Common failures and fixes

| Symptom | Cause | Fix first | Then |
|---|---|---|---|
| Narration is buried under music | Score gain guessed without measuring LUFS | Measure raw BGM and VO levels | Rewrite beds gain in `timeline.json` and rerun `mix-audio.mjs` |
| One TTS line drops a word | Only waveform checked, not text | Transcribe each take with faster-whisper | Use another take or add punctuation and regenerate |
| Effect lands half a second early or late | Placed at shot start instead of action point | Set `start_s` 0.1–0.2 s before `action_at_s` | Rewrite SFX cues and remix |
| Ambience has one flat loudness | Static noise loop | Build a dynamic envelope: dusk → wind → storm → dawn | Mix under the film at −8 dB |
| “Free effects pack” has no licence | No source page evidence | Prefer CC0 entries from res.tvcn.org and keep proof | If unavailable, synthesise it yourself and log as self-made |

## Cost and time

| Item | Reference |
|---|---|
| Narration TTS, 15 takes (CPU) | 245.9 s |
| Score, 2 takes (GPU) | 20.3 s, peak 14,600 MiB |
| ASR, 15 takes + final film (CPU) | 27.3 s |
| Money | 0 CNY |

## Sources and next step

- Qwen3-TTS (Apache-2.0): https://github.com/QwenLM/Qwen3-TTS
- ACE-Step (Apache-2.0): https://github.com/ace-step/ACE-Step
- faster-whisper (MIT): https://github.com/SYSTRAN/faster-whisper
- Free commercial media library: [res.tvcn.org](https://res.tvcn.org/)

Next: [Station 06 Video](/en/studio/video/) — use the ten first frames and five narration durations to generate 2–3 takes per shot.