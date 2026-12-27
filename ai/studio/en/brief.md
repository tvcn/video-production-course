---
title: "Station 00 Brief: lock the brief, the hardware and the licence in 30 minutes"
summary: "Studio station 0: use a one-page brief to fix the delivery spec, scope limits, acceptance gates and budget; run the read-only check script for real hardware numbers; fill in license-ledger.csv before downloading models or recording voice. Finish these three documents before Station 01 Story and save half of the later rework."
lang: en
slug: studio-brief
section: studio
type: studio
level: beginner
deep_minutes: 8
hero_eyebrow: "STATION 00 · BRIEF"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_step: 0
studio_phase: station
studio_outputs: ["00_brief/project-brief.md", "00_brief/hardware-log.md", "09_delivery/license-ledger.csv"]
local_stack: "Read-only check script + text editor + Ollama (optional, to find contradictions in the brief)"
hardware_tier: "A/B/C"
license_risk: "check"
benchmark_ref: ""
task: {"output":"project-brief.md, hardware-log.md and a first version of license-ledger.csv","time":"30 minutes","cost":"0 CNY","difficulty":"Beginner","not_for":"People who will not write a delivery spec and want to change things as they go"}
related: [ai.studio-project, ai.studio-choose, ai.studio-stack-licenses, ai.studio-story]
---

## The short version: three sheets, one gate

Station 00 is not paperwork. It is the shortest place to prevent rework: write down what the film is, what machine makes it and which licences allow it to be shown. The sample project, *The Ferry Lamp*, fills all three sheets for you; copy the templates and replace the content when you make your own.

- **Sheet 1 — brief**: logline, three acts, audience, hard red lines and acceptance gates. For the sample: the night before a bridge opens, ferryman Lao Zhou lights the ferry lamp one last time and hands it to young Ahai in the storm.
- **Sheet 2 — hardware log**: real GPU, VRAM, RAM, free disk and tool versions from a read-only check, not guesses.
- **Sheet 3 — licence ledger**: every model, font, sound and voice source with licence, commercial terms, evidence and verification date.

**Licence gate**: put unrestricted free commercial first (Apache-2.0 / MIT / CC0), then quality, then fewest restrictions. Limited free commercial (LTX-2.5, roughly under US$10M annual revenue, no direct competition) is allowed only if written down. Non-commercial or research licences are banned: FLUX.1 dev, FLUX.2 klein 9B, Qwen-Image 2.1, F5-TTS, ChatTTS, MusicGen.

**Not for**: people who refuse to write a delivery spec and want to change the film halfway through.

<figure class="studio-figure" data-studio-figure="station-brief">
  <img src="/assets/studio/diagrams/station-brief-en.svg" alt="Station 00 brief has three gates: delivery spec, scope red lines, rights and budget; all three sheets must be ready before Station 01 Story" width="960" height="380" loading="lazy" decoding="async">
  <figcaption>Figure 1 · Three gates at Station 00: finish all three sheets before Station 01 <span class="media-credit">Original TVCN diagram · CC BY-SA 4.0</span></figcaption>
</figure>

## Inputs and pre-flight

| Input | Where from | If missing |
|---|---|---|
| A one-line story | [Sample project](/en/studio/project/) or your own | Can't pick shots or runtime |
| Machine | `nvidia-smi`, OS settings | Can't choose tier or model |
| Free disk | Explorer / `df -h` | Download fails halfway |
| Licence sources | Model cards, LICENSE files, font and voice terms | Can't declare commercial use |

## Local route (main path)

1. **Fix the spec in one block.** Sample: 16:9 landscape, 1920×1080, 24 fps, 50.000 s, 10 shots × 5 s, five narration lines, no dialogue, three acts Keep (0–20 s) → Light (20–40 s) → Handover (40–50 s).
2. **Write the three sheets.** `project-brief.md`: logline, characters, locations, prop, hard red lines, checklist. `hardware-log.md`: real readings. `license-ledger.csv`: one row per asset before download.
3. **Run the read-only check.** `pwsh scripts/check-local-ai.ps1` or `nvidia-smi` + `ffmpeg -version` + `node -v`. No logins, no uploads, no settings changed.
4. **Create the project folder.** Make `ferry-lamp-film/` with `00_brief … 10_logs` and `timeline.json` at the root. The eight-station pages all read that same timeline.
5. **Check scope before Station 01.** If the script needs more than two characters, two locations or one core prop, cut it now.

## Copyable template

```text
Title: The Ferry Lamp / 渡口的灯
Spec: 16:9 landscape · 1920×1080 · 24 fps · 50.000 s · 10 shots × 5 s · five VO lines · no dialogue
Logline: On the night before the new bridge opens, ferryman Lao Zhou lights the ferry lamp one last time; in a storm he hands it to young Ahai.
Characters: Lao Zhou (about 60, grey short hair, no glasses, no beard, navy jacket, grey towel); Ahai (about 22, short black hair, olive rain cape, dark grey clothes).
Locations / props: dusk ferry dock; storm-night dock; one brass kerosene storm lamp.
Red lines: only one lamp in S04; no people in S03; no readable text; no face shown from behind in S05.
Gates: 50.000 s ±0.2 s; 1920×1080; QC 7/7; −14 ±1 LUFS; TP ≤ −1 dBTP.
Licence: Apache-2.0 first; LTX-2.5 limited terms recorded; zero-restriction fallback Wan 2.2 5B.
```

## Worked example: The Ferry Lamp

| Sheet | What the sample says |
|---|---|
| Spec | 50.000 s, 1920×1080, 24 fps, 1200 frames, 10 shots × 5 s, 5 VO, 0 dialogue |
| Folder | `ferry-lamp-film/` with 00–10 and `timeline.json` |
| Model gate | Image Qwen-Image 2512, voice Qwen3-TTS, score ACE-Step 1.5 (all Apache-2.0); video LTX-2.5 limited free commercial, logged; zero-restriction alternative Wan 2.2 5B |
| Reference machine | Ultra 9 275HX, 63.4GB RAM, RTX 5090 Laptop 24,463 MiB, driver 621.47, FFmpeg 9.0.1, ComfyUI 0.50.0, Node v26.8.1; Ollama not installed, story written without an LLM |

**Checklist**

- [ ] Spec locked: 16:9, 1920×1080, 24 fps, 50.000 s, 10 shots
- [ ] Hardware readings copied from the real machine
- [ ] `license-ledger.csv` lists image, video, voice, score, effects, font and text
- [ ] Non-commercial or research models excluded
- [ ] LTX-2.5 limited terms written down; zero-restriction fallback noted
- [ ] Folder `ferry-lamp-film/` and `timeline.json` created

## Common failures and fixes

| Symptom | Cause | Fix first | Then |
|---|---|---|---|
| Film grows to three minutes | No scope limit in the brief | Cut to two characters, two locations, one prop | Re-check shot count and runtime |
| VRAM runs out at Station 06 | Tier chosen by guess | Run the read-only check and read real MiB | Choose tier B with Wan 2.2 5B if under 24GB |
| Licence discovered too late | Ledger opened after download | Open [Licences](/en/studio/stack/licenses/) now | Replace banned weights before generating |
| FFmpeg can't burn Chinese subtitles | Short build or wrong font | Install a full build with libx264 and loudnorm | Use LXGW WenKai (OFL 1.1), not a commercial system font |

## Cost and time

| Item | Reference |
|---|---|
| Station 00 | About 30 minutes |
| Money | 0 CNY |
| Model disk | Tier A around 120–160GB; tier B around 35–40GB |
| Reference run GPU compute | 1,744.2 s ≈ 29.1 minutes |

## Sources and next step

- Wan 2.2 (Apache-2.0): https://github.com/Wan-Video/Wan2.2
- Qwen-Image (Apache-2.0): https://github.com/QwenLM/Qwen-Image
- Apache License 2.0: https://www.apache.org/licenses/LICENSE-2.0
- SIL Open Font License: https://openfontlicense.org/

Next: [Station 01 Story](/en/studio/story/) — turn the logline into three acts and ten beats.