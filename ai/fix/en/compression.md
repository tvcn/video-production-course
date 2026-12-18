---
title: "Compression and Recompression Softness: Diagnose Before Export"
summary: "Soft exports can come from low bitrate, long keyframe intervals, over-sharpening or platform recompression. Use a five-item table to locate the cause before re-exporting, relighting or changing motion."
lang: en
slug: "fix-compression"
section: "fix"
type: "ai"
level: "intermediate"
deep_minutes: 10
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/fix/compression/"
legacy_path: "/en/fix/compression/"
translation_key: "ai.fix-compression"
hero_eyebrow: "Fix & deliver / Troubleshooting"
updated: "2026-11-28"
review_due: "2027-05-28"
source_kind: sourced
last_verified: 2026-11-28
task: {"Output":"One compression checklist and one passing export file.","Time":"20–40 minutes","Cost":"0 CNY","Level":"Beginner","Not for":"If source footage is out of focus or too low-resolution, this is not an encoding issue; return to capture or generation."}
meta: ["Troubleshooting","TVCN AI Desk","Edited 2026-11-28"]
---
## Five-item diagnostic table

| Symptom | Check first | Verdict | Action |
| --- | --- | --- | --- |
| Uniformly soft | Resolution and bitrate | Below platform recommendation | Re-export at higher bitrate |
| Soft in motion only | Shutter and keyframe interval | GOP too long | Shorten GOP or regenerate |
| White halos on edges | Sharpening | Over-sharpened | Reduce sharpening or use better scaling |
| Soft only after upload | Platform recompression | Local master is sharp | Upload a higher-bitrate master |
| Blocks in shadows | Shadow noise and bitrate | Shadows crushed by codec | Denoise lightly before export |

## Check the source before export

- Zoom to 200 percent on the source; if the source is soft, stop tuning encoder settings.
- High-detail scenes such as leaves, grass and text expose low bitrate fastest; test on those.
- Platform bitrate is a floor not a target; upload masters at 1.5-2x the recommended value.

## Do not rely on sharpening

Sharpening amplifies blocks and noise, especially in motion. Clean exposure and noise first, then apply light sharpening if needed.

## Prerequisites

- Original export and project file
- Target platform upload specs
- Local player for the original file
- A high-detail test shot

## Steps

1. Inspect source edges at 100 and 200 percent in a local player to confirm the source is sharp.
2. Compare resolution, bitrate, frame rate and keyframe interval with platform specs.
3. Export a five-second high-detail test comparing one-second and two-second keyframe intervals.
4. If shadows show noise, apply light noise reduction before re-exporting.
5. Upload a test cut to a platform draft and compare sharpness after platform processing.
6. Lock the passing export settings as a preset and record them on the handoff sheet.

## Copy-ready prompts / settings

**压缩排查记录**

```text
文件名 | 分辨率 | 码率 | 帧率 | 关键帧间隔 | 源素材是否清楚 | 平台处理后是否清楚 | 结论
```

## Checks

- Source inspected at 200 percent to rule out capture softness.
- Export resolution and bitrate meet platform specs.
- Motion shots show no obvious smearing or blocking.
- Platform draft was rechecked after processing.
- Final export settings are saved as a preset and written on the handoff sheet.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Soft after upload | Platform recompression | Raise master bitrate | Compare draft and local master |
| Motion smears | Keyframe interval too long | Shorten GOP | Re-export five-second test |
| White edge halos | Over-sharpening | Return sharpening to zero | Compare exports |
| Shadow blocks | Noise plus low bitrate | Denoise then raise bitrate | Export shadow test |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| Local inspection | 10 minutes | Free |
| Test exports | 5-10 minutes | Free |
| Platform draft upload | 5 minutes | Free |
| Total | 0 CNY | 20-40 minutes |

## Page basis

- Version and date: tool and model parameters were checked on 2026-11-26 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Next

After compression passes, finish 12-item QC at /en/deliver/export/ or check other picture issues at /en/fix/.

**相关阅读**

- [Export & QC →](../../deliver/en/export.md)
- [Fix desk →](index.md)
- [Editing →](../../drama/en/edit.md)

## Common failures and misconceptions

A common misconception is compressing or sharpening harder when the picture looks soft; failures usually start in the source, frame rate or bitrate setting. Locate whether the problem is the master, the export or platform re-compression before fixing it.

## Worked example

For example, a 10-second 1080p 30fps vertical export shows compression blocks: grab 1 frame at 1s, 5s and 10s to locate them, re-export 1 version at 8–12 Mbps, and if the blocks remain go back to the master instead of compressing 3 more times.

**参考来源**（Sources; prices and availability follow the official page.）

- [Adobe](https://www.adobe.com/)
- [Topaz Labs](https://www.topazlabs.com/)
