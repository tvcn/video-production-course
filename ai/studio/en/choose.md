---
title: "System and hardware selector: your local AI stack in five steps"
summary: "Answer five questions about operating system, GPU, VRAM, RAM, disk and creative goals to get a local AI stack: Qwen2.5 (optional), Qwen-Image 2512, Wan 2.2 5B as the unrestricted video option or LTX-2.5 as used in The Ferry Lamp under its limited terms, Qwen3-TTS 0.6B CustomVoice, ACE-Step 1.5 and faster-whisper. Includes licence order, tier rules, read-only checks and a private in-browser calculation with no login and no upload."
lang: en
slug: studio-choose
section: studio
type: studio
level: beginner
deep_minutes: 8
hero_eyebrow: "SELECTOR · CHOOSE YOUR STACK"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-03-27'
source_kind: sourced
studio_phase: tool
hardware_tier: "A/B/C"
license_risk: "none"
task: {"output":"Your tier (A/B/C), recommended tools and models, forbidden items and must-test items","time":"2–5 minutes","cost":"0 CNY, no login","difficulty":"Beginner: pick radio options","not_for":"People who will not run a check and want only the conclusion; read the rules table below instead"}
related: [ai.studio-stack-hardware, ai.studio-stack-install, ai.studio-stack-models, ai.studio-benchmarks]
---

## The short version: tier first, model second, film third

Local AI filmmaking usually fails from a **tier mismatch**, not a weak model: a 12GB card pushed onto a 24GB video model, or a 32GB unified-memory Mac following a Windows CUDA tutorial. This selector asks five questions to place you in tier A, B or C and gives a recommended stack, forbidden items and tests to run first.

- The calculation runs **in your browser only**: no login, no device read, no upload; results stay in `localStorage` or can be copied as a link.
- Model order is fixed: **licence gate first → quality second → fewest restrictions at equal quality**. New projects prefer unrestricted free commercial models (Apache-2.0 / MIT). Limited free commercial models are allowed only if recorded. Non-commercial or research licences are banned.
- *The Ferry Lamp* is a tier-A reference run: Qwen-Image 2512 for five boards and ten first frames, LTX-2.5 for 25 takes at 1280×704, Qwen3-TTS for five narration lines, ACE-Step 1.5 for the score, numpy/scipy for ten effects and FFmpeg for a 50 s 1080p24 film (−14.23 LUFS, QC 7/7).

<figure class="studio-figure" data-studio-figure="choose-flow">
  <img src="/assets/studio/diagrams/choose-flow-en.svg" alt="Five-step selector: operating system, GPU and VRAM, memory and disk, creative goal, licence gate, then tier A, B or C" width="960" height="420" loading="lazy" decoding="async">
  <figcaption>Figure 1 · Five questions to a tier: hardware and goal first, then the licence gate <span class="media-credit">Original TVCN diagram · CC BY-SA 4.0</span></figcaption>
</figure>

<!--STUDIO:choose-->

## The five questions

1. **Operating system**: Windows or Linux with NVIDIA uses CUDA (tutorial main line); Apple silicon with 32GB unified memory or more is tier B (slower; try Wan 2.2 5B, cloud for big models).
2. **GPU and VRAM**: 24GB or more is tier A; 12–16GB is tier B; 8GB, integrated graphics or no discrete GPU is tier C.
3. **RAM and disk**: tier A suggests 64GB RAM and 200GB free disk; tier B suggests 32GB RAM and 80GB free; clear ComfyUI cache if disk is tight.
4. **Creative goal**: a 50 s landscape film like *The Ferry Lamp* needs tier A; a 5 s test or short 720p clip fits tier B; script, subtitles and editing alone work on tier C.
5. **Licence gate**: can you accept limited free commercial terms such as an annual revenue cap? If no, use Wan 2.2 5B (Apache-2.0) for video and Apache-2.0/MIT only for image. If yes, LTX-2.5 can be a candidate and its clauses must be logged.

## Tier stacks

| Tier | Hardware | Text (optional) | Image | Video | Voice and subtitles |
|---|---|---|---|---|---|
| **A** | 24GB VRAM (RTX 3090/4090/5090 Laptop), 64GB RAM | Qwen2.5 14B Q4_K_M (Apache-2.0) | Qwen-Image 2512 (Apache-2.0, peak 23,678 MiB) | Zero restriction: Wan 2.2 5B (Apache-2.0); sample: LTX-2.5 under limited terms | Qwen3-TTS 0.6B CustomVoice (Apache-2.0, CPU), ACE-Step 1.5 (Apache-2.0), faster-whisper small (MIT) |
| **B** | 12–16GB VRAM; Apple silicon 32GB unified | Qwen2.5 7B Q4_K_M (14B tight on 16GB) | 16GB: Qwen-Image 2512 at lower resolution/quantised; 12GB: cloud | Wan 2.2 5B at 576p/720p (Apache-2.0) | Qwen3-TTS 0.6B (CPU), ACE-Step 1.5, faster-whisper small |
| **C** | 8GB, integrated GPU or no dGPU; Apple 16GB | Local Qwen2.5 3B/7B drafts or cloud | Cloud with licence check | Cloud with licence check; editing and sound stay local | Qwen3-TTS (CPU), faster-whisper (CPU), FFmpeg |

**Quality order once past the gate**

- **Video**: LTX-2.5 for high quality if the revenue cap and no-direct-competition clause are acceptable; Wan 2.2 5B for zero restrictions; MiniMax H3 local comparison only, never published or used in the film.
- **Image**: Qwen-Image 2512 (Apache-2.0), the main line for 5 boards and 10 first frames.
- **Voice and score**: Qwen3-TTS 0.6B CustomVoice (15 takes → 5); ACE-Step 1.5 turbo (2 takes → 1).
- **Banned non-commercial / research licences**: FLUX.1 dev, FLUX.2 klein 9B, Qwen-Image 2.1, F5-TTS, ChatTTS, MusicGen.

## Read-only check

```powershell
nvidia-smi --query-gpu=name,memory.total,driver_version --format=csv
Get-CimInstance Win32_ComputerSystem | Select-Object TotalPhysicalMemory
Get-PSDrive -PSProvider FileSystem | Select-Object Name,@{n='FreeGB';e={[math]::Round($_.Free/1GB,1)}}
ffmpeg -version | Select-Object -First 1
```

```bash
nvidia-smi --query-gpu=name,memory.total,driver_version --format=csv
free -h && df -h && ffmpeg -version | head -n 1
```

**Reference readings**: RTX 5090 Laptop 24,463 MiB, Ultra 9 275HX, 63.4GB RAM, driver 621.47, FFmpeg 9.0.1, ComfyUI 0.50.0, Node v26.8.1. Peak VRAM: LTX 23,936 MiB, Qwen-Image 23,678 MiB, ACE-Step 14,600 MiB.

## Worked example: how the sample chooses

| Question | The Ferry Lamp answer | Result |
|---|---|---|
| OS and GPU | Windows 11 + RTX 5090 Laptop 24GB | CUDA, tier A |
| RAM and disk | 63.4GB RAM; about 100GB+ for project and models | Tier A |
| Goal | 50 s landscape, 10 shots, 5 VO lines | Only tier A does it fully locally |
| Licence | Accept LTX-2.5 limited terms and log them; platform assets prefer unrestricted | Image and sound all Apache-2.0; video logged; zero-restriction switch to Wan 2.2 |
| Must test | One LTX 5 s take, one Qwen-Image 1280×720 frame, one CPU TTS line | Test before batch queueing |

## Acceptance checklist

- [ ] Read real GPU, VRAM, RAM, disk and FFmpeg version with read-only commands
- [ ] Tier A/B/C chosen with a clear list of what it can and cannot run
- [ ] Model list filtered by licence: unrestricted first; limited terms understood
- [ ] Video candidates come only from Apache-2.0/MIT or a clearly accepted limited licence
- [ ] FLUX.1 dev, FLUX.2 klein 9B, Qwen-Image 2.1, F5-TTS, ChatTTS, MusicGen excluded
- [ ] One single-task test run recorded with peak VRAM and time

## Common failures and fixes

| Symptom | Cause | Fix first | Then |
|---|---|---|---|
| 12GB card OOMs on LTX-2.5 | Following tier-A defaults | Use tier B: Wan 2.2 5B at 576p/720p | Cloud for image or big video; local for sound and editing |
| Beautiful model turns out non-commercial | Downloaded a trending weight without reading its card | Check [Licences](/en/studio/stack/licenses/) | Remove it and regenerate with an Apache-2.0 model |
| LTX used commercially with no ledger entry | Forgot it is limited, not unrestricted | Add terms, link and date to `license-ledger.csv` | For zero restriction, switch video to Wan 2.2 5B |
| macOS fails Windows CUDA steps | Wrong platform tutorial | Use MLX or the light route; try Wan 2.2 5B | Cloud for large models |

## Cost and time

| Item | Reference |
|---|---|
| Selector | 2–5 minutes, 0 CNY, no login |
| Tier A model download | About 120–160GB disk |
| Tier B model download | About 35–40GB disk |
| Whole sample on tier A | 29.1 min GPU compute + 6–10 h human work |

## Sources and next step

- Wan 2.2 (Apache-2.0): https://github.com/Wan-Video/Wan2.2
- Qwen-Image (Apache-2.0): https://github.com/QwenLM/Qwen-Image
- Qwen3-TTS (Apache-2.0): https://github.com/QwenLM/Qwen3-TTS
- ACE-Step (Apache-2.0): https://github.com/ace-step/ACE-Step

Next: [Hardware](/en/studio/stack/hardware/) or [Install](/en/studio/stack/install/).