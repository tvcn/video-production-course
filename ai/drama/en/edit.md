---
related: [ai.drama-audio.en, ai.drama-character.en, ai.drama-continuity-check.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Cut sixteen clips into a 90-second episode that survives delivery"
summary: "Editing is not dragging sixteen clips into order. Lock information and rhythm in the rough cut, refine reactions and pauses, then finish subtitles, mix, colour and export. Hard cuts should not need decoration."
lang: en
slug: "drama-edit"
section: "drama"
type: "ai"
level: "intermediate"
deep_minutes: 40
diagram: "../../assets/diagrams/edit.en.svg"
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/drama/edit/"
legacy_path: "/en/drama/edit/"
translation_key: "ai.drama-edit"
hero_eyebrow: "Drama / Task page"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"1080×1920 MP4, SRT, cover frame, EDL, editable project, export preset, QC record and rights notes.","Time":"3–5 hours","Cost":"¥0–50 planning allowance","Level":"Beginner; basic Jianying or DaVinci helpful","Not for":"Expecting automatic editing to replace story judgment. Automation can save mechanical work, not direct the episode."}
meta: ["Task page","TVCN AI Desk","Edited 2026-12-18"]
---
## Task conclusion: it must cut, sound right and export

Ninety seconds ±2 seconds is only the length gate. At least 70% of the story must be understandable on mute, sound must add information, subtitles must not cover faces, identity and light must remain continuous, and the file must upload. One failed item means it is not final.

Rough-cut information and rhythm first, refine reaction and silence second, then finish subtitles, mix, unified colour and export. Keep editable stems in the master; save platform derivatives separately and keep SRT/EDL tied to the same cut version.

## Task map: one cut links every delivery file

Final picture and four stems enter one timeline. Rough cut locks programme timing; fine cut, subtitles and mix share that version. QC releases MP4, SRT, EDL, project, preset and records. This is a delivery workflow, not a measured export.

![Flow from sixteen final clips and four audio stems through rough cut, fine cut, subtitles, mix and quality control to MP4, SRT, EDL, project, preset and QC package.](../../assets/diagrams/edit.en.svg)

— 16 finals + DX/AMB/FX/MX → rough cut → fine cut → subtitles/mix → QC → MP4/SRT/EDL/project/preset. Failures return to picture, audio, subtitle or export work. Timecodes and settings are teaching examples, not platform approval or measured results. Original TVCN diagram · CC BY-SA 4.0 · [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/)

## Rough cut: information before effects

Place select/final in Shot List order without transitions, grades or captions. Every three to five seconds ask what new information arrived; if none, cut. The hook can be five seconds, setup averages five, conflict uses six-second units and the final question has room to land.

Watch once on mute to test visual causality, then once with sound to test layering. Only after both pass should you refine performance and pacing.

## Fine cut: reactions, inserts and silence

Generated footage often overacts and leaves no reaction. Preserve a look, a stopped hand or a breath at conflict and turn points. A half-second to one-second reaction can explain more than another line.

An atmosphere shot is pacing, not filler. Allow breath before a revelation and prefer a hard cut when action, eyeline or information motivates it. Do not hide a weak shot under a transition.

## Complete 90-second timeline: The Radio Light

This table follows the accepted script and storyboard, not the unrelated legacy example in the old sixteen-shot CSV. All timecodes are 30fps non-drop-frame planning values. If a source clip is shorter than its programme row, use genuine action, reaction or handles; never stretch meaningless frozen frames to reach 90 seconds.

| Shot | Programme in–out | Duration | Picture and sound task |
| --- | --- | --- | --- |
| S01 | 00:00–00:05 | 5s | Radio indicator lights; establish room tone and anomaly |
| S02 | 00:05–00:08 | 3s | C01 enters with box; DX about 00:05:01–00:05:06 |
| S03 | 00:08–00:14 | 6s | C02 covers indicator; firm refusal |
| S04 | 00:14–00:20 | 6s | Box lands; C01 asks why he keeps fixing it |
| S05 | 00:20–00:26 | 6s | She approaches; preserve the father's retreat |
| S06 | 00:26–00:32 | 6s | Ineffective screw; match prop state from S04 |
| S07 | 00:32–00:38 | 6s | Radio switches off; music may enter under DX |
| S08 | 00:38–00:44 | 6s | Hand stops at drawer; leave silence after the question |
| S09 | 00:44–00:50 | 6s | Drawer and envelope; drawer sound carries the reveal |
| S10 | 00:50–00:56 | 6s | She notices the envelope; no opening |
| S11 | 00:56–01:02 | 6s | Envelope placed between them; keep the admission clear |
| S12 | 01:02–01:08 | 6s | Point at radio; maintain eyeline into S13 |
| S13 | 01:08–01:14 | 6s | Head shake and envelope slide; do not imply a repair |
| S14 | 01:14–01:20 | 6s | Envelope lifted, not opened; core question returns |
| S15 | 01:20–01:25 | 5s | Hands lower; allow the short line to breathe |
| S16 | 01:25–01:30 | 5s | Address close-up; room tone continues, no answer |

## Complete handoff example: timeline, EDL, SRT and preset

Input: sixteen finals, four stems, dialogue CSV, 90-second target and 9:16 social delivery. Assemble by the accepted Shot List, watch mute and with sound, refine, then freeze `ep01_cut_v03`.

Place S02 at 00:05–00:08 from a 3s source; place S03 immediately after. Build subtitles from actual WAV timing and proof them manually. Before export, check overlaps, black frames, total length and the final unresolved question.

Deliver `radio-light_EP01_v03_social_9x16.mp4`, `radio-light_EP01_v03.srt`, `radio-light_EP01_v03.edl`, an NLE-exported preset and the editable project. EDL records cuts but does not carry every effect, font, proxy or automation; it never replaces the project and stems.

| Deliverable | Acceptance fields | If it fails |
| --- | --- | --- |
| MP4 | Dimensions, fps, bitrate, duration, measured loudness | Return to mix or platform preset |
| SRT | Exact text, timecode, line length and safe area | Correct wording and timing; do not publish raw auto-captions |
| EDL | Reel, source in/out and programme in/out | Re-export from the NLE and spot-check reconform |
| Project | Media paths, fonts, effects and automation | Relink and verify on the delivery machine |
| Preset | Codec, audio, pixel format and version | Freeze only verified settings; version platform variants |
| QC record | Reviewer, date, file size or hash and evidence | Do not mark delivered without a record |

**CMX3600 EDL excerpt, 30fps NDF**

```text
TITLE: RADIO_LIGHT_CUT_V03
FCM: NON-DROP FRAME
001 S02FINAL V C 00:00:00:00 00:00:03:00 00:00:05:00 00:00:08:00
001 S02FINAL A C 00:00:00:00 00:00:03:00 00:00:05:00 00:00:08:00
* FROM CLIP NAME: S02_T01_A_final.mp4
002 S03FINAL V C 00:00:00:00 00:00:06:00 00:00:08:00 00:00:14:00
002 S03FINAL A C 00:00:00:00 00:00:06:00 00:00:08:00 00:00:14:00
* FROM CLIP NAME: S03_T01_A_final.mp4
```

**SRT excerpt aligned to the dialogue CSV**

```text
1
00:00:05,100 --&gt; 00:00:07,600
Dad, I&#x27;m moving tomorrow.

2
00:00:09,000 --&gt; 00:00:10,800
Leave that radio alone.

Recheck both boundaries against the actual WAV after recording. Proof names, numbers and punctuation manually.
```

**Social export preset card**

```text
Container: MP4
Video: H.264 High; 1080×1920; 30fps CFR; yuv420p; faststart
Bitrate: VBR 8–12 Mbps as a starting point; inspect source bitrate before a second encode
Audio: AAC 48kHz, 192–256 kbps
Mix: target -14 LUFS integrated; true peak ≤ -1 dBTP; record actual measurements
Subtitles: external SRT or burned-in according to the platform; record one choice
Name: project_episode_version_date_platform_ratio.mp4
```

## Decision table: return the problem to the right stage

| Observation | First change | Verify | If it still fails |
| --- | --- | --- | --- |
| First ten seconds drag | Move conflict or physical action earlier | Can a mute viewer state the premise? | Rewrite the opening; do not add flashy transitions |
| Two shots do not join | Check action, eyeline, light and prop | Inspect one second on each side of the cut | Return to shot generation for a junction clip |
| Timeline is only 80 seconds | Find missing shots and empty long holds | 88–92s total with every shot useful | Redesign; do not freeze frames to add ten seconds |
| Timeline overlaps or gaps | Check locked tracks and ripple editing | Every programme in/out is continuous | Restore backup and rebuild the sequence |
| Subtitles cover a face | Move, resize or split the line | Check vertical safe area and UI | Change style or create a platform variant |
| Music masks dialogue | Return to audio automation | Listen line by line on phone | Change or remove music |
| Upload looks soft | Inspect source and VBR ceiling | Private upload and phone playback | Re-export to current platform requirements |
| Lip sync or rights are missing | Stop release export | Close audio and rights records | Mark not for release and replace the asset |

## Boundaries: the edit cannot repair every upstream failure

- Pacing, exposure, white balance and small sync offsets can be adjusted; identity swaps, severe intersections, bad lip sync and missing rights cannot.
- Ninety seconds ±2 seconds is a project target, not a universal platform limit. Version new platform requirements without overwriting the approved master.
- 8–12 Mbps is a 1080p social starting point, not immunity from platform recompression; dark, grainy and high-motion footage needs upload review.
- EDL does not preserve all effects, fonts, proxies or mix automation; deliver the project and media manifest too.
- SRT does not define visual safe areas. Burned-in subtitles need UI-overlap checks, and automatic captions require human proofing.
- All timecodes, filenames and presets here are reusable examples, not measured exports or platform approvals.

## Subtitles: readable English within a vertical safe area

Keep captions in the lower safe area, at least 10% above the bottom edge and clear of faces and key props. Aim for about 32–42 English characters per line and no more than two lines; split at a phrase boundary rather than mid-thought. Use punctuation to support reading rather than decorating every line.

Generate timing from dialogue where useful, then manually proof spelling, phrasing, names, numbers and sync. Homophones and proper nouns are common automatic-caption failures.

| Item | Project rule | Check |
| --- | --- | --- |
| Frame | 1080×1920, 9:16 | No black bars or stretching |
| Frame rate | 30fps CFR | Matches project and export |
| Captions | About 32–42 characters per line; maximum two | Readable, safe and phrased naturally |
| Video bitrate | VBR 8–12 Mbps starting point | Upload and inspect on a phone |
| Audio | -14 LUFS target; ≤ -1 dBTP | Record actual complete-file measurement |
| Duration | 90s ±2s | Final end and no trailing black |

## Pre-export QC: twelve checks

- Correct ratio, no black bars, stretch, black frame or sudden resolution change.
- Ninety seconds ±2 seconds and all sixteen rows map to real sources.
- At least 70% understandable on mute; every cut has an action, eyeline or information reason.
- Identity, costume, light, prop state and screen direction remain continuous.
- Lip closures and line endings match; no forced side-face repair remains.
- Subtitles are proofread, synchronized and inside the safe area.
- Dialogue is clear; ambience is continuous; music does not mask speech.
- Complete-export LUFS and true peak are measured and logged.
- H.264/AAC settings match the preset and the file uploads privately.
- Phone-speaker and headphone reviews are complete.
- AI disclosure, voice, likeness, music and brand rights are closed.
- MP4, SRT, EDL, project, cover, preset and QC share one version.

## Prerequisites

- Select/final picture is named S01–S16; the shared programme timeline is exactly 90 seconds and S02 sits at 00:05–00:08.
- DX/AMB/FX/MX stems, dialogue CSV, lip-sync picture and actual loudness record share one time base.
- A 1080×1920, 30fps, 48kHz project is created in Jianying, DaVinci Resolve or a comparable editor; source frame rates and sizes are checked.
- Target platform, ratio, duration, bitrate and subtitle method are chosen; master, platform derivative and SRT have separate versions.
- Rights and AI disclosure are traceable; any unlicensed picture or sound is marked not for release before import.

## Steps

1. Create a 1080×1920, 30fps, 48kHz timeline and import select/final.
2. Assemble in Shot List order without transitions.
3. Watch on mute and remove shots that add no information.
4. Watch with sound and refine reactions, inserts and pauses.
5. Justify every cut; use a hard cut when it works.
6. Generate subtitle timing, then proof every line manually.
7. Place DX/AMB/FX/MX and repair dialogue ducking.
8. Grade only for consistency: exposure, white balance and contrast.
9. Export H.264 at the verified preset and test a private upload.
10. Review on phone speaker and headphones; complete QC and archive the package.

## Copy-ready prompts / settings

**Rough-cut review notes**

```text
Version: ____
Mute review: What is the premise by 5s? What changes by 20s? What remains unresolved at 90s?
Sound review: Is every line clear? Does ambience cross cuts? Does music duck?
For each weak cut record: shot pair | missing action/eyeline/information | first revision | upstream return if needed.
Do not propose a transition as the first fix for a continuity failure.
```

**Delivery manifest**

```text
Project/episode: ____
Cut version: ____
MP4: ____ | SRT: ____ | EDL: ____ | Project: ____
Cover: ____ | Preset: ____ | QC: ____ | Rights/AI disclosure: ____
Actual duration/fps/dimensions: ____
Measured integrated LUFS/dBTP + meter/file: ____
Private upload result and device: ____
Reviewer/date: ____
```

## Checks

- Programme duration is 90s ±2s; all sixteen programme ranges are continuous and map to sources.
- At least 70% is understandable on mute and sound adds information; every cut is motivated.
- Identity, costume, light direction, prop state and movement remain continuous.
- Subtitles are accurate, synchronized, safe and do not cover faces; SRT matches actual dialogue.
- Dialogue is clear, ambience continuous and music ducked; complete-export loudness and true peak have actual records.
- MP4 is 1080×1920/30fps/H.264 with AAC 48kHz and no bars, stretch, black frames or resolution jumps.
- EDL source/programme in-out points reconform; project, SRT, cover, preset and QC versions match.
- The file uploads to the target platform and passes phone-speaker and headphone review.
- AI disclosure and voice, likeness, music and brand rights checks are complete.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Pacing drags | Shots are too long or add no information | Review information every 3–5 seconds | Add reaction or remove the shot |
| Cuts do not join | Action, eyeline or light mismatch | Inspect one second on each side | Return to shot generation |
| Timeline overlaps or gaps | Track locks or ripple editing | Check every programme in/out | Restore backup and rebuild |
| Subtitles cover faces | Safe area, size or phrasing is wrong | Move, reduce or split | Revise the style and platform variant |
| Music masks dialogue | Ducking or stems failed | Return to audio automation | Change or remove music |
| Platform recompression softens the video | Low bitrate, second encode or wrong settings | Inspect source and 8–12Mbps VBR starting point | Re-export to current platform specs |
| EDL reconforms incorrectly | Frame rate, reel or in/out mismatch | Use 30fps NDF and spot-check | Re-export EDL and supply the project |
| Rights or AI disclosure are missing | Delivery materials are incomplete | Pause release and complete records | Replace assets or mark not for release |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| Jianying | ¥0–30 per month | Free functionality may be sufficient |
| DaVinci Resolve | ¥0 | Free edition may be sufficient |
| Editing time | 3–5 hours | Do not use automatic editing to skip refinement |

## Page basis

- Version and date: tool and model parameters were checked on checked 2026-12-18 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it. Next price and version review: 2027-01-01.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Downloads

- [English edit and delivery record](../../assets/templates/en/edit-record.md) Ninety-second timeline, EDL, SRT, preset, QC, manifest and rights
- [English full QC checklist](../../assets/templates/en/qc-checklist.md) Twelve export and release checks
- [English platform specifications](../../assets/templates/en/platform-specs.csv) Starting references; verify current platform requirements before export

## Next

Use [/en/deliver/export/](../../deliver/en/export.md) for platform-specific export and QC, then return to [/en/drama/](index.md) to decide whether the next episode is viable.

**相关阅读**

- [Audio →](../zh/audio.md)
- [Export and QC →](../../deliver/en/export.md)
- [Fix desk →](../../fix/en/index.md)
- [Drama hub →](index.md)

**参考来源**（Sources; prices and availability follow the official page.）

- [Doubao](https://www.doubao.com/)
- [YouTube upload specifications](https://support.google.com/youtube/answer/1722171)
- [TikTok upload specifications](https://support.tiktok.com/en/using-tiktok/creating-videos/video-upload-specifications)
