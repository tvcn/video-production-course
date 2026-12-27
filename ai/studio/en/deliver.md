---
title: "Station 09 Delivery and archive: six deliverables, a SHA-256 manifest and the licence ledger"
summary: "The last Studio station: pack The Ferry Lamp into a deliverable package that can be checked, reproduced and cleared for commercial use. Use the 00–09 folder structure; the six core deliverables are final.mp4, final.srt, cover.png, poster, timeline.json and the QC report. Every file gets bytes and SHA-256 hashes in manifest.json and SHA256SUMS.txt; licence-ledger.csv registers every model, font, score and effect. Measured zip sizes, verification commands and an acceptance checklist."
lang: en
slug: studio-deliver
section: studio
type: studio
level: beginner
deep_minutes: 9
hero_eyebrow: "STATION 09 · DELIVERY & ARCHIVE"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_step: 9
studio_phase: station
studio_outputs: ["09_delivery/ferry-lamp-delivery-20261227.zip", "09_delivery/README.md", "09_delivery/manifest.json", "09_delivery/SHA256SUMS.txt", "09_delivery/license-ledger.csv"]
local_stack: "PowerShell Compress-Archive / tar + Get-FileHash / sha256sum; no extra software"
hardware_tier: "A/B/C all work (file operations only)"
license_risk: "check"
benchmark_ref: "ferry-lamp-v2-2026-12-27"
task: {"output":"Delivery zip, README, manifest.json, SHA256SUMS.txt, license-ledger.csv and six evidence images","time":"About 20 minutes","cost":"0 CNY","difficulty":"Beginner: copy commands, check hashes","not_for":"Anyone shipping loose files without hashes or a licence ledger"}
related: [ai.studio-finish, ai.studio-downloads, ai.studio-stack-licenses, ai.studio-stack-models]
---

## The short version: delivery is not “send the video”

A delivery pack answers three questions: **what the film is (specs + hashes), how to make it again (scripts + logs + timeline), and whether it can be used commercially (licence ledger)**.

- **Six core deliverables**: `08_finish/final.mp4`, `08_finish/final.srt`, `08_finish/cover.png`, the poster frames (`final-poster.jpg` and `final-poster-web.jpg`), `timeline.json`, and the QC report (`qc.md` + `qc.json`).
- **Do not confuse two packs**: the delivery zip is the full project package (about 71.65 MiB); the site sample kit `ferry-lamp-sample-kit.zip` is the light package without heavy intermediates (77 files, 30.16 MiB) for following the lessons.
- **Hashes and ledger are mandatory**: bytes + SHA-256 for every file in `manifest.json` and `SHA256SUMS.txt`; every model, font, score, effect and asset in `license-ledger.csv`. Write “self-made” where true, and write limited licence terms explicitly.

**Not for**: people who send only `final.mp4` with no timeline, logs or licence notes.

## Inputs and pre-flight

| Input | Where from | If missing |
|---|---|---|
| `08_finish/` film, subtitles, poster, cover, QC | [Station 08](/en/studio/finish/) | Nothing to deliver |
| `00_brief … 10_logs` and `timeline.json` | Whole project | Cannot reproduce or trace a fix |
| `license-ledger.csv` | Filled at each station | Cannot declare commercial use |
| Archive command | PowerShell `Compress-Archive` or `tar` | Loose files go missing |

## Local route (main path)

1. **Freeze the version**: confirm `qc.md` is 7/7 and record the film SHA-256. After freezing, any rerender gets a new date/version and a new manifest.
2. **Write `README.md`**: one-line pitch, film specs, ten-shot list, take selection, licence summary, reference measurements, the six reproduction commands and known minor flaws (for example the faint glasses-like frame in S10's far background was kept).
3. **Write `manifest.json`**: `project`, `version`, `generated_at`, `files` (path / bytes / sha256), `deliverables` index of six items, `license_summary`; also write `SHA256SUMS.txt` as standard `sha256  path` lines.
4. **Check the folder tree**: `00_brief / 01_story / 02_script / 03_storyboard / 04_keyframes / 05_audio / 06_takes (raw + good) / 07_edit / 08_finish / 09_delivery / 10_logs`; list required files in `required-files.txt`.
5. **Zip and re-hash**: create `09_delivery/ferry-lamp-delivery-20261227.zip` and immediately recompute its SHA-256 with `Get-FileHash` or `sha256sum`; write it into the delivery note.
6. **Build the light sample kit**: `ferry-lamp-sample-kit.zip` excludes raw takes, model weights and ComfyUI itself; include `.sha256` and `.manifest.json`.

**Run it**

```powershell
Get-ChildItem 08_finish\final.mp4, 08_finish\final.srt, 08_finish\cover.png, timeline.json -File |
  ForEach-Object { "{0}  {1}" -f (Get-FileHash $_.FullName -Algorithm SHA256).Hash.ToLower(), $_.Name } |
  Tee-Object 09_delivery\SHA256SUMS.txt

Compress-Archive -Path 00_brief,01_story,02_script,03_storyboard,04_keyframes,05_audio,06_takes,07_edit,08_finish,09_delivery,10_logs,timeline.json,README.md `
  -DestinationPath 09_delivery\ferry-lamp-delivery-20261227.zip -CompressionLevel Optimal

(Get-FileHash 09_delivery\ferry-lamp-delivery-20261227.zip -Algorithm SHA256).Hash.ToLower()
```

## Copyable manifest template

```json
{
  "project": "ferry-lamp-film",
  "title": "The Ferry Lamp",
  "version": "2026-12-27",
  "spec": { "duration_s": 50.0, "width": 1920, "height": 1080, "fps": 24, "loudness_lufs": -14.23, "true_peak_dbtp": -1.29 },
  "deliverables": ["08_finish/final.mp4", "08_finish/final.srt", "08_finish/cover.png", "08_finish/final-poster.jpg", "timeline.json", "08_finish/qc.md"],
  "files": [
    { "path": "08_finish/final.mp4", "bytes": 72282965, "sha256": "02a944b9ce5acd397324a5ca24cc33295edb92850df6a016e52f8d3c48f34c03" }
  ],
  "license_summary": "See license-ledger.csv; LTX-2.5 limited free commercial, others Apache-2.0 / MIT / OFL 1.1 / self-made"
}
```

<figure class="studio-figure" data-studio-figure="station-deliver">
  <img src="/assets/studio/diagrams/station-deliver-en.svg" alt="Delivery structure: ten archive folders 00 to 09, delivery zip, six core deliverables final.mp4, final.srt, cover.png, poster, timeline.json and QC report, plus SHA-256 manifest and licence ledger" width="960" height="460" loading="lazy" decoding="async">
  <figcaption>Figure 1 · Delivery is more than the film: folder structure, six deliverables, hashes and licence ledger <span class="media-credit">Original TVCN diagram · CC BY-SA 4.0</span></figcaption>
</figure>

## Worked example: The Ferry Lamp

| Deliverable | File | Spec / bytes | SHA-256 (first 16 hex) |
|---|---|---|---|
| Film | `08_finish/final.mp4` | 50.000 s, 1920×1080, 24 fps, 72,282,965 B | `02a944b9ce5acd39…` |
| Subtitles | `08_finish/final.srt` | 5 cards, 394 B | `f3851bbbee29b718…` |
| Cover | `08_finish/cover.png` | 1920×1080, 1,516,302 B | `a3a40497d6f4a323…` |
| Poster | `final-poster.jpg` / `final-poster-web.jpg` | 193,659 B / 1280×720 | in `SHA256SUMS.txt` |
| Timeline | `timeline.json` | 10 shots, 5 VO, 10 SFX, 5 subtitles | in `SHA256SUMS.txt` |
| QC report | `08_finish/qc.md`, `qc.json` | 7/7; −14.23 LUFS / TP −1.29 dBTP | in `SHA256SUMS.txt` |

| Package / asset | Contents | Size / files | SHA-256 |
|---|---|---|---|
| `ferry-lamp-delivery-20261227.zip` | Folders 00–10 + timeline + README + manifests | 75,133,118 B (71.65 MiB) | `15584dd21a067240eb8a48d5b7956ff2b4496f561fd8a3496625f5c256f6015d` |
| `ferry-lamp-sample-kit.zip` | Light kit: scripts, workflows, templates, logs, selected media; no raw takes, weights or ComfyUI | 77 files, 31,626,359 B (30.16 MiB) | `220e297fb718ea272873e2ece0306cb54051404ed43acaff101a0e4843f39cbb` |
| Site sample folder | Unpacked sample assets including `.sha256` / `.manifest.json` | 70 files, 79,783,472 B | see `ferry-lamp-sample-kit.zip.sha256` |
| Starter pack | `local-ai-film-pack.zip` v2.2.0 | 85 files, 168,488 B | `75bbd008e44f60d438885697e510b5baa27f9904df5c55e071f082531f0125db` |

**Licence ledger**

| Asset | Source / model | Licence | Commercial terms |
|---|---|---|---|
| Ten video shots | LTX-2.5 local I2V | Limited free commercial (roughly < US$10M revenue; no direct competition) | Logged as limited |
| Ten first frames + five boards | Qwen-Image 2512 | Apache-2.0 | Free commercial, no extra limits |
| Five narration lines | Qwen3-TTS 0.6B CustomVoice (Uncle_Fu) | Apache-2.0 | Free commercial |
| Score | ACE-Step 1.5 turbo (take 1 of 2) | Apache-2.0 | Free commercial |
| Ambience + ten effects | numpy / scipy self-made | Project original | No third-party samples |
| ASR check | faster-whisper small | MIT | QC only, not in the film |
| Subtitle font | LXGW WenKai Medium v1.530 | SIL OFL 1.1 | Embeddable and redistributable |
| Comparison model | MiniMax H3 | Not in film, not published | Not distributed |
| Fallback model | Wan 2.2 5B | Apache-2.0 | Not used; preferred for zero-restriction projects |

**Six evidence images**: `04-boards.jpg`, `04-keyframes.jpg`, `05-audio-waveforms.jpg`, `06-takes-mid.jpg`, `07-edit-timeline.jpg`, `08-final-poster.jpg`.

## Acceptance checklist

- [ ] Folders 00–09 plus `10_logs/` exist; all required files in `required-files.txt` are present
- [ ] Six deliverables exist and are the same version
- [ ] `manifest.json` and `SHA256SUMS.txt` cover every delivered file and recompute identically
- [ ] Zip SHA-256 recomputed after archiving and matches the delivery note
- [ ] Every asset has a licence or “self-made” row in `license-ledger.csv`
- [ ] LTX-2.5 limited clauses written; no non-commercial weight in the film; H3 absent
- [ ] README states specs, ten-shot selection, six reproduction commands and known flaws
- [ ] Six evidence images present and real, not fabricated

## Common failures and fixes

| Symptom | Cause | Fix first | Then |
|---|---|---|---|
| Receiver says hashes do not match | Zip recompressed or `SHA256SUMS.txt` is stale | Check files inside the zip against the list | Regenerate manifest and recompute the zip hash |
| Package too big to send | Raw takes, weights or ComfyUI included | Produce a light sample kit separately | Explain both packs and sizes in README |
| “Effect source” blank in ledger | Self-made effects not logged | Add “self-made with numpy/scipy” and script path | If external samples exist, add source and licence |
| Film rerendered but manifest not updated | Hashes not recomputed | Recompute bytes and SHA-256 | Rezip and update manifest, sums and README |
| Starter pack file count differs from manifest | Files added or removed without repacking | Rerun the pack script | Sync manifest `files` count and version, retest |

## Cost and time

| Item | Reference |
|---|---|
| README, manifest, ledger check | About 15 min |
| Zip + hash | 1–2 min for 72 MiB locally |
| GPU-only compute for the whole film | 1,744.2 s ≈ 29.1 min |
| Peak VRAM | 23,936 MiB (LTX stage) |
| Money | 0 CNY |

## Sources and next step

- GNU coreutils `sha256sum`: https://www.gnu.org/software/coreutils/manual/html_node/sha2-utilities.html
- Microsoft Learn `Get-FileHash`: https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/get-filehash
- SIL Open Font License 1.1: https://openfontlicense.org/
- Apache License 2.0: https://www.apache.org/licenses/LICENSE-2.0

Next: [Downloads and sample kits](/en/studio/downloads/), or return to the [Studio hub](/en/studio/) and start your own project with the templates.