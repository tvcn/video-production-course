---
related: [ai.start-route.en, ai.models.en, ai.tools.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Export, platform specs and 12-point QC"
summary: "A video is not done when it looks good in the editor. It is done when it uploads, reads on a phone, and the captions do not cover a face. Run 12 checks before you publish."
lang: en
slug: "deliver-export"
section: "deliver"
type: "ai"
level: "intermediate"
deep_minutes: 10
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/deliver/export/"
legacy_path: "/en/deliver/export/"
translation_key: "ai.deliver-export"
hero_eyebrow: "Fix & deliver / Delivery guide"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"MP4 + SRT + cover + delivery note + QC sheet.","Time":"1–2 hours","Cost":"¥0","Level":"Beginner","Not for":"You need a broadcast master; this is social/web delivery."}
meta: ["Delivery guide","TVCN AI Desk","Edited 2026-12-18"]
---
## Platform specs (read 2026-11-24)

| Platform | Ratio | Length | Resolution / bitrate |
| --- | --- | --- | --- |
| Douyin | 9:16 | 15s–3min | 1080×1920, 8–12Mbps |
| Xiaohongshu | 9:16 / 1:1 | 15s–5min | 1080×1920, 6–10Mbps |
| Bilibili | 16:9 | No limit | 1920×1080, 8–16Mbps |
| YouTube | 16:9 / 9:16 | No limit | 1920×1080 / 1080×1920 |
| TikTok | 9:16 | 15s–10min | 1080×1920 |
| Reels | 9:16 | 15–90s | 1080×1920 |

## Encoding and audio

| Item | Setting | Why |
| --- | --- | --- |
| Container | MP4 | Compatibility |
| Video | H.264 | Social standard |
| Frame rate | 30fps | Match source |
| Bitrate | 8–12Mbps 1080p | Avoid blocky shadows |
| Audio | AAC 48kHz | -14 LUFS, TP -1dB |
| Subtitles | SRT / burned-in | Platform choice |

## 12 QC checks

- Correct ratio, no black bars or stretch.
- Length fits the platform; no trailing black frames.
- Resolution/frame rate stable.
- Bitrate high enough; shadows not blocky.
- Captions accurate, not covering faces or outside safe area.
- Dialogue clear on phone speakers.
- Ambience continuous; music does not mask dialogue.
- Loudness -14 LUFS, true peak -1dB.
- Character/costume/light direction continuous.
- No unlicensed music, brand, or likeness.
- AI generation / avatar disclosure done.
- File name/version/platform correct.

## Naming and delivery pack

`project_episode_version_date_platform_ratio.mp4`. The pack includes the video, SRT, cover, QC sheet, rights notes and the project file.

## Prerequisites

- Finished edit
- Jianying/DaVinci/FFmpeg
- Target platform
- SRT + cover

## Steps

1. Set 1080×1920 / 30fps.
2. Export H.264 8–12Mbps.
3. Check loudness -14 LUFS / TP -1dB.
4. Export and proof the SRT.
5. Pick a cover frame with safe area.
6. Run 12 QC checks.
7. Rename and archive.
8. Upload privately and watch on phone.

## Copy-ready prompts / settings

**FFmpeg reference**

```text
ffmpeg -i input.mp4 -c:v libx264 -preset slow -crf 18 -pix_fmt yuv420p -r 30 -c:a aac -b:a 192k -ar 48000 output.mp4
# vertical 1080×1920; loudness needs a separate two-pass loudnorm
```

## Checks

- Uploads successfully.
- Dialogue clear on phone.
- Captions safe.
- No black bars/jumps.
- Loudness/bitrate pass.
- Rights/disclosure/file name complete.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Blurry after upload | Low bitrate/re-encode | Raise bitrate | H.264 re-export |
| Black bars | Wrong ratio | 1080×1920 | Crop/scale |
| A/V drift | Frame rate/audio start | 30fps, align | Re-export |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| Export | ¥0 | Editor |
| Upload test | ¥0 | Private |
| Time | 1–2h | QC |

## Page basis

- Version and date: tool and model parameters were checked on checked 2026-12-18 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it. Next price and version review: 2027-01-01.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Downloads

- [Platform specs](../../assets/templates/en/platform-specs.csv) Six platforms
- [QC sheet](../../assets/templates/en/qc-checklist.md) 12 checks

## Next

Archive the project in [/workflow/](../../workflow/zh/index.md), or go back to [/en/drama/](../../drama/en/index.md) for the next episode.

**相关阅读**

- [Drama →](../../drama/en/index.md)
- [Export →](export.md)
- [Tools →](../../tools/en/index.md)

## Common failures and misconceptions

Common failures are subtitles cropped by a ratio change, audio peaks over limit and inconsistent filenames; the misconception is that exporting one MP4 finishes delivery. Avoid testing only one platform and check every version before upload.

## Worked example

For example, deliver a 30-second 1080p film: keep 1 master and export 3 platform versions (16:9, 9:16, 1:1); run 6 QC checks on each (picture, audio, subtitles, borders, bitrate, filename) and confirm all 3 play before upload.

**参考来源**（Sources; prices and availability follow the official page.）

- [YouTube upload specs](https://support.google.com/youtube/answer/1722171)
- [TikTok upload specs](https://support.tiktok.com/en/using-tiktok/creating-videos/video-upload-specifications)
- [DaVinci Resolve](https://www.blackmagicdesign.com/products/davinciresolve)
