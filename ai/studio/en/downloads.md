---
title: "Downloads: templates, scripts, workflows, benchmark data and The Ferry Lamp sample kit"
summary: "Studio downloads: local-ai-film-pack.zip (v2.2.0) holds 24 templates (12 per language), 2 read-only self-check scripts, 4 Node production scripts (run-comfy-workflow, render-cut, mix-audio, qc-report), 4 ComfyUI API workflows plus models.json, the 50-second The Ferry Lamp timeline.json, V2 end-to-end measurements and 38 original SVG diagrams. Includes ferry-lamp-sample-kit.zip (77 files / 30.16 MiB: 480p preview, 3 selected 5 s takes, 10 final first frames, 5 boards, audio stems and real logs). All templates, workflows, diagrams and benchmarks now use The Ferry Lamp ten-shot V2 spec; the old portrait example has been removed."
lang: en
slug: studio-downloads
section: studio
type: studio
level: beginner
deep_minutes: 6
hero_eyebrow: "DOWNLOADS"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_phase: downloads
hardware_tier: "All tiers"
license_risk: "check"
task: {"output":"An unzip-and-go ferry-lamp-film starter folder plus a hash-verified resource pack and sample kit","time":"1 minute to download; 3 minutes to unzip and verify","cost":"0 CNY","difficulty":"Beginner","not_for":"Anyone who skips verification and grabs templates from an unknown drive"}
related: [ai.studio-brief, ai.studio-project, ai.studio-benchmarks, ai.studio-deliver]
---

## The short version: two packs, different jobs — verify before unzipping

The downloads split into a **starter pack** (small, complete, templates and scripts) and a **reference sample kit** (bigger, film preview, keyframes and real logs). Both use the same *Ferry Lamp* 50-second timeline.

<!--STUDIO:downloads-->

| Download | What it is | Size / files | SHA-256 |
|---|---|---|---|
| `downloads/local-ai-film-pack.zip` | Starter pack v2.2.0: templates, scripts, 4 workflows, timeline, V2 benchmarks, diagrams | 168,488 B, 85 files | `75bbd008e44f60d438885697e510b5baa27f9904df5c55e071f082531f0125db` |
| `downloads/ferry-lamp-sample-kit.zip` | Light reference sample kit (no raw takes, weights or ComfyUI) | 31,626,359 B (30.16 MiB), 77 files | `220e297fb718ea272873e2ece0306cb54051404ed43acaff101a0e4843f39cbb` |
| Site sample folder `sample/` | Unpacked sample assets used directly by pages | 70 files, 79,783,472 B | see `ferry-lamp-sample-kit.zip.sha256` |

Each zip has a matching `.sha256` and `.manifest.json` with per-file bytes and hashes. Verify before unzipping; if a hash does not match, download again rather than using the file.

<figure class="studio-figure" data-studio-figure="downloads-pack">
  <img src="/assets/studio/diagrams/downloads-pack-en.svg" alt="Pack structure: templates 12 per language, scripts, workflows with licence list, timeline.json, benchmarks and 38 SVG diagrams" width="960" height="420" loading="lazy" decoding="async">
  <figcaption>Figure 1 · Starter pack v2.2.0 has six sections, all matching the 50-second timeline <span class="media-credit">Original TVCN diagram · CC BY-SA 4.0</span></figcaption>
</figure>

## What is inside pack v2.2.0

| Folder | Contents | How to use |
|---|---|---|
| `templates/zh/`, `templates/en/` | 12 templates per language: 00 project brief, 01 story beats, 02 script, 03 shotlist.csv, 04 character and set sheets, 05 audio-cue.md, 06 prompt-pack.md, 07 edit-timeline.csv, 08 QC checklist, 09 cost-time log, 10 licence ledger, 11 archive manifest | Copy into `ferry-lamp-film/` station by station; already filled with the V2 sample data |
| `scripts/` | 4 Node production scripts (`run-comfy-workflow.mjs`, `render-cut.mjs`, `mix-audio.mjs`, `qc-report.mjs`) and 2 read-only self-checks (`check-local-ai.ps1`, `.sh`) | Run the check once, then call scripts at Stations 04/06/07/08 |
| `workflows/` | 4 ComfyUI API workflows (`qwen-image-2512-t2i-1280x720`, `ltx25-i2v-1280x704-5s`, `wan22-ti2v-5b-i2v-720p-5s` zero-limit fallback, `upscale-to-1920x1080`) + `models.json` + `README.md` | Station 04 uses Qwen-Image 2512 landscape; Station 06 uses LTX-2.5 1280×704 or Wan 2.2 5B for zero restriction |
| `timeline.json` | Single source of truth: ten cut points, five VO lines, ten effects, five subtitles, grade and export settings | Every station reads it; never hand-edit copies |
| `benchmarks/` | 2026-12-27 reference data: The Ferry Lamp V2 end-to-end summary JSON, 19 keyframe and 25 take raw logs, audio/finish logs, stage CSV, AI review notes | Compare models and plan schedules; measure your own machine too |
| `diagrams/` | 38 original SVG diagrams (19 per language) | Offline viewing or matching pages |
| `README.md`, `media-manifest.json` | Pack notes and file list (path / bytes / hash) | After unzip, check the file count is 85 |

## What is inside the sample kit

| Category | Contents | Notes |
|---|---|---|
| Film preview | 480p preview, `final.srt`, `qc.md` / `qc.json`, poster and cover | Final film 50.000 s, 1920×1080, 24 fps, −14.23 LUFS; preview is for quick viewing |
| Shots | 3 selected 5-second LTX-2.5 takes at 1280×704 | All 25 raw takes and 10 good clips live in the full delivery zip |
| Keyframes | 10 final first frames, 5 boards (Lao Zhou, Ahai, dusk dock, storm dock, brass lamp) plus q1/q2 comparisons | Shows why S03/S04/S05/S10 switched to q2 |
| Audio | Five narration lines, `vo.wav`, `bgm.wav`, `amb_weather.wav`, ten `sfx_*.wav` | 48 kHz / 24-bit, aligned to `timeline.json` |
| Project and logs | `timeline.json`, `shot-log.csv`, `takes-log.jsonl`, `keyframes-log.jsonl`, selections and `license-ledger.csv` | Real measurements, nothing polished away |

## Three steps after download

1. Verify first: compare both zip SHA-256 values against the table and the `.sha256` files before unzipping.
2. Unzip second: extract `local-ai-film-pack.zip` into a separate `studio-pack/` folder, not over an active project.
3. Set up third: copy the templates into the `ferry-lamp-film/` 00–10 folders and start from 00 Project Brief.

```powershell
Get-FileHash .\local-ai-film-pack.zip -Algorithm SHA256
Get-FileHash .\ferry-lamp-sample-kit.zip -Algorithm SHA256

New-Item -ItemType Directory -Path .\ferry-lamp-film\00_brief,.\ferry-lamp-film\01_story,.\ferry-lamp-film\02_script,.\ferry-lamp-film\03_storyboard,.\ferry-lamp-film\04_keyframes,.\ferry-lamp-film\05_audio,.\ferry-lamp-film\06_takes\raw,.\ferry-lamp-film\06_takes\good,.\ferry-lamp-film\07_edit,.\ferry-lamp-film\08_finish,.\ferry-lamp-film\09_delivery,.\ferry-lamp-film\10_logs -Force

Copy-Item .\templates\en\00-project-brief.md .\ferry-lamp-film\00_brief\project-brief.md
Copy-Item .\templates\en\03-shotlist.csv .\ferry-lamp-film\03_storyboard\shotlist.csv
```

```bash
sha256sum local-ai-film-pack.zip ferry-lamp-sample-kit.zip
sha256sum -c ferry-lamp-sample-kit.zip.sha256
```

## Worked example: using the pack for The Ferry Lamp

- Create `ferry-lamp-film/` with `00_brief … 10_logs`; place `timeline.json` at the root.
- Station 04: place `qwen-image-2512-t2i-1280x720.json` and the runner; render 5 boards + 10 first frames + 4 q2 reruns using the seeds in [Station 04](/en/studio/keyframes/).
- Station 05: fill `05-audio-cue.md` with five VO starts (0.600 / 5.800 / 15.500 / 30.600 / 45.400 s) and ten SFX starts (2.15 / 5.80 / 10.10 / 11.40 / 15.80 / 25.55 / 26.35 / 35.20 / 36.35 / 41.45 s).
- Station 06: run `ltx25-i2v-1280x704-5s.json`, 24 first-round takes + one S03 rerun.
- Stations 07–09: `render-cut.mjs` (14.4 s), `mix-audio.mjs`, `qc-report.mjs`, then pack the delivery zip with hashes in `SHA256SUMS.txt`.
- Want to see the result first? Unzip `ferry-lamp-sample-kit.zip` and compare the six evidence images and `qc.json`.

## Acceptance checklist

- [ ] `local-ai-film-pack.zip` SHA-256 equals `75bbd008…` and contains 85 files
- [ ] `ferry-lamp-sample-kit.zip` SHA-256 equals `220e297f…` and contains 77 files
- [ ] `templates/zh/` and `templates/en/` each hold 12 files, all in the ten-shot / 50-second spec
- [ ] `timeline.json` cut points are 0/5/10/…/50; VO starts are 0.6/5.8/15.5/30.6/45.4
- [ ] `workflows/models.json` lists only the V2 stack, with non-commercial or research models removed; LTX-2.5's cap is recorded and Wan 2.2 5B is the zero-limit route
- [ ] Unzipped into a separate folder, never over an existing project

## Common failures and fixes

| Symptom | Cause | Fix first | Then |
|---|---|---|---|
| Templates still show old data (wrong shot count or runtime) | Browser cached an old pack | Check SHA-256 equals `75bbd008…` | Clear cache, re-download v2.2.0, check 85 files |
| Hash does not match | Interrupted download or recompression by a drive | Re-download and compare with `.sha256` | If still wrong, do not unzip |
| Raw takes missing from the sample kit | The light kit excludes raw takes, weights and ComfyUI | Use the full delivery zip or generate takes yourself | Check `ferry-lamp-sample-kit.manifest.json` lists 77 files |
| Files overwrote an active project | Unzipped into the project folder | Unzip into `studio-pack/` and copy only what you need | Check `media-manifest.json` for overwritten files |
| Chinese templates look garbled in Notepad | File opened with wrong encoding | Open as UTF-8 in VS Code | Re-save as UTF-8, never GBK |

## Cost and time

| Item | Reference |
|---|---|
| Starter pack | 168.5 KB zipped |
| Sample kit | 31,626,359 B (30.16 MiB) |
| Delivery zip | 75,133,118 B (71.65 MiB) |
| Site sample assets + starter pack | 106.41 MB |
| Money | 0 CNY |

## Sources and next step

- Reference run: [Reference run](/en/studio/run/)
- Delivery and archive: [Station 09](/en/studio/deliver/)
- ComfyUI workflow docs: https://docs.comfy.org/
- FFmpeg loudnorm reference: https://ffmpeg.org/ffmpeg-filters.html#loudnorm
- Licences: [Licences](/en/studio/stack/licenses/)

Next: start at [00 Brief](/en/studio/brief/) or read [the sample project](/en/studio/project/).