---
title: "Local hardware and systems: three tiers, three operating systems, one read-only check"
summary: "The hardware and OS foundation for local AI filmmaking: tier A, B and C builds, how Windows, macOS and Linux differ, a VRAM-to-model cheat sheet with measured peaks (Qwen-Image 2512 at 23,678 MiB, LTX-2.5 at 23,936 MiB, ACE-Step 1.5 at 14,600 MiB, Wan 2.2 5B as the unrestricted fallback), read-only check commands and the real log from a 24 GB RTX 5090 Laptop reference machine on 2026-12-27."
lang: en
slug: studio-stack-hardware
section: studio
type: studio
level: beginner
deep_minutes: 9
hero_eyebrow: "LOCAL STACK · HARDWARE"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-03-27'
source_kind: sourced
studio_phase: stack
hardware_tier: "A/B/C"
license_risk: "none"
task: {"output":"A filled-in hardware-log.md: tier, GPU, VRAM, RAM, disk and tool versions","time":"5–10 minutes","cost":"0 CNY","difficulty":"Beginner: copy a command, paste the output","not_for":"People who have already decided to stay in the cloud"}
related: [ai.studio-choose, ai.studio-stack-install, ai.studio-stack-models, ai.studio-benchmarks]
---

## The short version: 24GB VRAM is the line for a full 50-second landscape film

*The Ferry Lamp* ran fully locally on an RTX 5090 Laptop 24GB: Qwen-Image 2512 peaked at 23,678 MiB, LTX-2.5 at 23,936 MiB and ACE-Step 1.5 at 14,600 MiB. That is right against the 24GB ceiling, so **budget from measured MiB, not the nominal 24GB**.

- **Tier A (24GB VRAM)**: full local stack. Qwen-Image 2512; LTX-2.5 under limited terms (or Wan 2.2 5B, Apache-2.0, for zero restriction); Qwen3-TTS 0.6B CustomVoice on CPU; ACE-Step 1.5 (Apache-2.0); faster-whisper small (MIT).
- **Tier B (12–16GB)**: 16GB can try Qwen-Image 2512 at lower resolution/quantised; 12GB uses cloud for images; video uses Wan 2.2 5B at 576p/720p; voice and ASR run on CPU; editing and export unaffected.
- **Tier C (8GB, integrated GPU, no dGPU)**: local text, narration, ASR, subtitles, editing and QC; image and video via cloud top-up.
- **Never run image and video workflows together**: LTX leaves only about 500 MiB free on the reference card.

<figure class="studio-figure" data-studio-figure="hardware-tiers">
  <img src="/assets/studio/diagrams/hardware-tiers-en.svg" alt="Three hardware tiers: A with 24GB VRAM, Qwen-Image 2512 peak 23678 MiB and LTX-2.5 peak 23936 MiB; B with 12 to 16GB using Wan 2.2 5B and CPU voice; C with 8GB or no dGPU doing local sound, text and editing with cloud video" width="960" height="420" loading="lazy" decoding="async">
  <figcaption>Figure 1 · Tiers A / B / C: VRAM decides whether image and video can stay fully local <span class="media-credit">Original TVCN diagram · CC BY-SA 4.0</span></figcaption>
</figure>

## Tier stacks

| Tier | Hardware reference | Text | Image | Video | Voice and subtitles | Disk |
|---|---|---|---|---|---|---|
| **A** | Windows/Linux + NVIDIA 24GB (RTX 3090/4090/5090 Laptop), 64GB RAM | Qwen2.5 14B Q4_K_M (optional) | Qwen-Image 2512 (peak 23,678 MiB) | Sample: LTX-2.5 (limited terms); zero restriction: Wan 2.2 5B (Apache-2.0) | Qwen3-TTS (CPU) + ACE-Step 1.5 + faster-whisper | About 120–160GB |
| **B** | NVIDIA 12–16GB; Apple silicon 32GB unified or more (B-ish) | Qwen2.5 7B Q4_K_M (14B tight on 16GB) | 16GB try Qwen-Image 2512 lower-res/quantised; 12GB cloud | Wan 2.2 5B at 576p/720p; do not treat LTX-2.5 as stable | Qwen3-TTS (CPU) + faster-whisper; ACE-Step if VRAM allows | About 35–40GB |
| **C** | 8GB VRAM, integrated GPU, no dGPU or Apple 16GB | Local Qwen2.5 3B/7B drafts | Cloud | Cloud | Qwen3-TTS (CPU) + faster-whisper + FFmpeg locally | Under 10GB (sound and scripts) |

| VRAM | Text | Image | Video | Verdict |
|---|---|---|---|---|
| 8GB | Qwen2.5 7B Q4_K_M (tight) | Cloud | Not advised | Tier C: local sound, subtitles, editing |
| 12GB | Qwen2.5 7B Q4_K_M | Cloud or low-res test | Wan 2.2 5B at 480p/576p | Tier B entry |
| 16GB | Qwen2.5 14B Q4_K_M | Qwen-Image 2512 lower-res/quantised | Wan 2.2 5B at 576p/720p | Tier B comfort |
| 24GB | Qwen2.5 14B Q4_K_M | Qwen-Image 2512 (peak ~23.7GB) | LTX-2.5 (peak ~23.9GB) or Wan 2.2 5B | Tier A; one video workflow at a time |

## Operating systems

- **Windows 11 + NVIDIA**: tutorial main line, fullest CUDA support. Reference: driver 621.47, FFmpeg 9.0.1, ComfyUI 0.50.0, Node v26.8.1.
- **Linux + NVIDIA**: same CUDA route, often cleaner VRAM use; use `.sh` check scripts and `sha256sum`.
- **macOS Apple silicon**: no CUDA; MLX / MPS. 32GB unified memory or more can run 7B–14B Q4 text, light image tests and Wan 2.2 5B trials; LTX-2.5 and 24GB-class workflows are not treated as stable production, use cloud for video.
- **Windows laptop with no dGPU**: CPU Qwen3-TTS and faster-whisper still handle sound and subtitles; FFmpeg edits and exports; visuals go to cloud.

## Read-only check

```powershell
nvidia-smi --query-gpu=name,memory.total,driver_version --format=csv
Get-CimInstance Win32_ComputerSystem | Select-Object @{n='RAM_GB';e={[math]::Round($_.TotalPhysicalMemory/1GB,1)}}
Get-PSDrive -PSProvider FileSystem | Select-Object Name,@{n='FreeGB';e={[math]::Round($_.Free/1GB,1)}}
ffmpeg -version | Select-Object -First 1
node -v
```

```bash
nvidia-smi --query-gpu=name,memory.total,driver_version --format=csv
free -h && df -h && ffmpeg -version | head -n 1 && node -v

# macOS
system_profiler SPHardwareDataType SPDisplaysDataType | grep -E "Chip|Memory|Cores"
df -h / && ffmpeg -version | head -n 1 && node -v
```

## Worked example: reference machine readings (2026-12-27)

| Item | Measured |
|---|---|
| Machine | Ultra 9 275HX, 63.4GB RAM, RTX 5090 Laptop 24,463 MiB, Windows 11 |
| Software | Driver 621.47, ComfyUI 0.50.0, FFmpeg 9.0.1, Node v26.8.1, Ollama not installed |
| Image (Qwen-Image 2512) | 19 tasks, 6.0–20.2 s each, 157.8 s total, peak 23,678 MiB |
| Video (LTX-2.5, 1280×704, 121 frames) | 25 takes, 58.4–78.2 s each, 1,566.1 s total, peak 23,936 MiB |
| Score (ACE-Step 1.5 turbo) | 2 takes, 20.3 s total, peak 14,600 MiB |
| Narration (Qwen3-TTS 0.6B, CPU) | 15 takes, 245.9 s |
| ASR (faster-whisper small, CPU int8) | 15 takes 27.3 s; final load 43.72 s + transcribe 3.41 s |
| Shared queue (separate) | Keyframes 366.6 min + LTX 364.9 min = 731.4 min |
| Final film | 50.000 s, 1920×1080, 24 fps, −14.23 LUFS, TP −1.29 dBTP, QC 7/7 |

## Acceptance checklist

- [ ] `hardware-log.md` filled from the read-only check (tier, GPU, VRAM, RAM, disk, tool versions)
- [ ] Tier matches the model list: 24GB only for LTX-2.5; 12–16GB uses Wan 2.2 5B
- [ ] Free disk ≥ model size + project size + 20GB cache headroom
- [ ] One video workflow at a time; idle image workflows closed
- [ ] Local single-task time and `peak_vram_mib` recorded
- [ ] macOS and no-dGPU machines state which stations go to cloud

## Common failures and fixes

| Symptom | Cause | Fix first | Then |
|---|---|---|---|
| Frequent OOM on a 24GB card | System and desktop already reserve VRAM | Disable browser GPU acceleration and close GPU apps | One workflow at a time; lower resolution or use Wan 2.2 5B |
| 16GB card fails on Qwen-Image 2512 | Peak is about 23.7GB | Lower resolution/quantised; still short → cloud | Video uses Wan 2.2 5B, not LTX-2.5 |
| Mac fails following Windows CUDA steps | Platform mismatch | Use MLX / MPS and the light route | Cloud for big models; local sound, subtitles and edit |
| Disk full mid-install | Several quantised builds and caches | Clear old models and ComfyUI cache | Plan at least 2× model size |
| Single clip fast, batch slow | Shared queue mistaken for local speed | Log `queue_s` separately from `elapsed_s` | Run batches at night or on an exclusive GPU |

## Cost and time

| Item | Reference |
|---|---|
| Check and fill the log | 5–10 minutes, 0 CNY |
| Tier A model download | About 120–160GB disk |
| Tier B model download | About 35–40GB disk |
| Reference film GPU compute | 1,744.2 s ≈ 29.1 min (plus 731.4 min queue) |
| Peak VRAM | 23,936 MiB |

## Sources and next step

- NVIDIA drivers: https://www.nvidia.com/download/index.aspx
- ComfyUI docs: https://docs.comfy.org/
- FFmpeg downloads: https://ffmpeg.org/download.html
- Wan 2.2: https://github.com/Wan-Video/Wan2.2

Next: [Install and 8 checkpoints](/en/studio/stack/install/), or back to the [5-step selector](/en/studio/choose/).