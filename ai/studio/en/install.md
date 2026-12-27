---
title: "Install and integration: eight checkpoints from bare machine to local AI studio"
summary: "Install order and eight integration checkpoints for a local AI filmmaking setup: GPU driver, FFmpeg, Node/Python, ComfyUI, image model Qwen-Image 2512 (Apache-2.0), video model Wan 2.2 5B (Apache-2.0, unrestricted) or LTX-2.5 (used in the sample under limited terms), narration Qwen3-TTS 0.6B CustomVoice and faster-whisper (MIT), then editing, mixing and QC scripts. Includes ready-to-submit landscape workflows, one runner, a read-only check script and reference readings."
lang: en
slug: studio-stack-install
section: studio
type: studio
level: beginner
deep_minutes: 12
hero_eyebrow: "LOCAL STACK · INSTALL"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-03-27'
source_kind: sourced
studio_phase: stack
hardware_tier: "A/B/C"
license_risk: "none"
task: {"output":"A local environment that passes all eight checkpoints, a folder convention and an integration log in hardware-log.md","time":"1–2 hours on tier A; 40–90 minutes on tier B or C","cost":"0 CNY, only bandwidth and disk","difficulty":"Beginner to intermediate: copy commands, read errors, follow the table","not_for":"Anyone with no command-line experience who will not read error messages; use cloud top-up first"}
related: [ai.studio-stack-hardware, ai.studio-stack-models, ai.studio-stack-licenses, ai.studio-choose]
---

## The short version: install in order, verify one thing at a time

Most failed installs come from installing everything before testing anything. Use the rhythm **install one, test one, write one reading**; never move on until the current checkpoint passes.

1. **Base first**: GPU driver → FFmpeg → Node.js (22+, reference v26.8.1) → Python 3.10+.
2. **Engine next**: ComfyUI 0.50.0 on port 8188 with `/system_stats` reachable. Ollama is optional for LLM drafting (not installed on the reference machine; the story was written by hand).
3. **Validate the chain before big downloads**: run Qwen-Image 2512 (Apache-2.0) at 1280×720 first; for video test Wan 2.2 5B (Apache-2.0, unrestricted) at 720p first; download LTX-2.5 only to reproduce *The Ferry Lamp* (limited free commercial, about 17.4GB plus a 14.3GB text encoder, logged).
4. **Voice last**: Qwen3-TTS 0.6B CustomVoice (Apache-2.0, CPU-capable) + faster-whisper small (MIT).
5. **Integrate with the pack scripts**: `check-local-ai.ps1` read-only check, then `run-comfy-workflow.mjs`, `render-cut.mjs`, `mix-audio.mjs` and `qc-report.mjs` for one minimal loop.

<figure class="studio-figure" data-studio-figure="install-order">
  <img src="/assets/studio/diagrams/install-order-en.svg" alt="Eight-step install order: GPU driver, FFmpeg, Node and Python, ComfyUI, Qwen-Image 2512, Wan 2.2 5B or LTX-2.5, Qwen3-TTS and faster-whisper, editing and QC scripts; verify each before continuing" width="960" height="460" loading="lazy" decoding="async">
  <figcaption>Figure 1 · Install order: base → engine → image → video → voice → scripts <span class="media-credit">Original TVCN diagram · CC BY-SA 4.0</span></figcaption>
</figure>

## Eight checkpoints (Windows main line)

| # | What | How / command | Pass criteria | If it fails |
|---|---|---|---|---|
| 1 | GPU driver | Official NVIDIA driver (reference 621.47) | `nvidia-smi` shows GPU and VRAM | Check display output and driver version |
| 2 | FFmpeg | Full build, `bin` on PATH (reference 9.0.1) | `ffmpeg -version` and `ffprobe -version` include libx264, aac, loudnorm | PATH order, avoid cut-down builds |
| 3 | Node / Python | Node 22+ (reference v26.8.1); Python 3.10+ | `node -v`, `python --version` work | Multiple versions conflict; pin one terminal |
| 4 | ComfyUI | Official Windows package or manual deploy on `127.0.0.1:8188` | `curl http://127.0.0.1:8188/system_stats` returns JSON; reference 0.50.0 | Port busy, model folders missing |
| 5 | Image model | Install Qwen-Image 2512; submit `workflows/qwen-image-2512-t2i-1280x720.json` | 1280×720 landscape in under a minute, no black image; record peak VRAM (reference 23,678 MiB) | Close other apps, lower resolution or use lower bit depth |
| 6 | Video model | Unrestricted: `wan22-ti2v-5b-i2v-720p-5s.json`; sample: `ltx25-i2v-1280x704-5s.json` | A 5 s clip plays with correct frame count; LTX reference 58.4–78.2 s and 23,936 MiB | Tier B: Wan 2.2 5B at 576p; read first-load logs |
| 7 | Voice and subtitles | Qwen3-TTS 0.6B CustomVoice (CPU) + faster-whisper small | One 48 kHz WAV generated; ASR transcribes it | Check FFmpeg PATH and model download |
| 8 | Script integration | Run `check-local-ai.ps1`; run the four Node scripts on a minimal test | Rough cut mp4, `mix.wav` and `qc.md` produced; QC reads 7 checks | Spaces in paths, Node version, wrong working folder |

## Copyable minimal integration

```powershell
pwsh .\scripts\check-local-ai.ps1

node scripts/run-comfy-workflow.mjs workflows/qwen-image-2512-t2i-1280x720.json `
  --prompt "黄昏的江南渡口，青灰色木桩上挂着一只黄铜煤油防风灯，暖黄灯光与冷青河面，远山薄雾，无人物，无文字，写实电影感，16:9，横屏。" `
  --seed 20261231 --out out/keyframes

node scripts/run-comfy-workflow.mjs workflows/ltx25-i2v-1280x704-5s.json `
  --image out/keyframes/v2_k3_dusk_00001_.png `
  --prompt "首帧定稿；镜头极缓慢推近，黄昏渡口，老周背对镜头把煤油灯挂上木桩，动作克制自然，镜头平稳，写实电影感，16:9。" `
  --seed 20261535 --length 121 --out out/takes

node scripts/render-cut.mjs --help
node scripts/mix-audio.mjs --help
node scripts/qc-report.mjs --help
```

## Reference readings (2026-12-27)

| Item | Reading |
|---|---|
| Hardware | Ultra 9 275HX, RTX 5090 Laptop 24,463 MiB, 63.4GB RAM, Windows 11 |
| Software | Driver 621.47, ComfyUI 0.50.0, FFmpeg 9.0.1, Node v26.8.1, Ollama not installed |
| Models used in film | Qwen-Image 2512, LTX-2.5, Qwen3-TTS 0.6B CustomVoice, ACE-Step 1.5 turbo, faster-whisper small |
| Backup / comparison | Wan 2.2 5B not enabled; MiniMax H3 local comparison only, not in film |
| Peak VRAM | Qwen-Image 23,678 MiB; LTX-2.5 23,936 MiB; ACE-Step 14,600 MiB |
| Measured time | Qwen-Image 19 tasks 157.8 s; LTX 25 takes 1,566.1 s; Qwen3-TTS 15 takes 245.9 s (CPU) |

## Worked example: how the sample environment is configured

| Checkpoint | Sample setting | Output / evidence |
|---|---|---|
| 1 Driver | 621.47, 24,463 MiB VRAM | `10_logs/environment.json` |
| 2 FFmpeg | 9.0.1 with libx264, AAC, loudnorm | `qc.json`, `ffprobe-final.json` |
| 3 Node | v26.8.1 | Script logs |
| 4 ComfyUI | 0.50.0, API workflow submissions | `keyframes-log.jsonl`, `takes-log.jsonl` |
| 5 Image | Qwen-Image 2512: 19 tasks → 5 boards + 10 first frames + 4 q2 reruns | `04_keyframes/final/`, `keyframes.csv` |
| 6 Video | LTX-2.5 1280×704, 25 takes | `06_takes/good/S01–S10.mp4`, `take-selection.json` |
| 7 Voice | Qwen3-TTS 15 takes + faster-whisper + ACE-Step 2 takes + 11 self-made audio files | `05_audio/`, `tts-log.json`, `bgm-log.json` |
| 8 Scripts | `render-cut.mjs` 14.4 s / `mix-audio.mjs` 0.45 s / `qc-report.mjs` 2.01 s | `07_edit/`, `08_finish/qc.md` |

## Acceptance checklist

- [ ] Eight checkpoints pass; versions and readings written to `hardware-log.md`
- [ ] `nvidia-smi` VRAM matches tier (A 24GB / B 12–16GB / C cloud)
- [ ] ComfyUI `/system_stats` reachable on the expected port
- [ ] Image workflow renders 1280×720; video workflow renders a 5 s landscape clip
- [ ] Narration produces a 48 kHz WAV and ASR transcribes it
- [ ] Four scripts run; `qc-report.mjs` reads 7 checks
- [ ] Licences checked; no non-commercial or research model in the project
- [ ] First tests use Apache-2.0 models such as Wan 2.2 5B or Qwen-Image 2512; LTX-2.5 limited terms understood and logged

## Common failures and fixes

| Symptom | Cause | Fix first | Then |
|---|---|---|---|
| `nvidia-smi` not recognised | Driver missing or PATH issue | Reinstall official driver and reboot | Confirm NVIDIA GPU is active |
| `ffmpeg -version` lacks loudnorm | Cut-down build | Install a full build with libx264/aac/loudnorm | Add to PATH and open a new terminal |
| ComfyUI returns 400/500 | Missing model file or node | Read the first error in ComfyUI console | Check `workflows/README.md` for model names and folders |
| 24GB still OOMs | Image and video workflows resident, or desktop VRAM use | Restart ComfyUI, one workflow at a time | Check `nvidia-smi`; lower resolution or switch to Wan 2.2 5B |
| TTS produces no audio | Missing dependency or wrong model path | Read Qwen3-TTS install log | Get one line working on CPU first |
| Script reports Node version error | Node below 22 or missing packages | Upgrade Node to 22+ | Install dependencies inside `assets/studio` as documented |

## Cost and time

| Tier | Install + integration | Model disk | Main stack |
|---|---|---|---|
| A (24GB) | 1–2 h | About 120–160GB (primary + comparison) | Qwen-Image 2512 + LTX-2.5 or Wan 2.2 5B + Qwen3-TTS + ACE-Step 1.5 |
| B (12–16GB) | About 1 h | About 35–40GB | Qwen2.5 7B + Wan 2.2 5B 576p/720p + Qwen3-TTS (CPU) + faster-whisper |
| C (no dGPU) | 40–90 min | Under 10GB | Local text, voice, subtitles and edit; cloud for video |

## Sources and next step

- ComfyUI docs: https://docs.comfy.org/
- ComfyUI repository: https://github.com/comfyanonymous/ComfyUI
- Wan 2.2: https://github.com/Wan-Video/Wan2.2
- Qwen3-TTS: https://github.com/QwenLM/Qwen3-TTS
- FFmpeg downloads: https://ffmpeg.org/download.html

Next: after install, start at [Station 04 Keyframes](/en/studio/keyframes/) or review the download list at [Models](/en/studio/stack/models/).