---
title: "工位 08 字幕、混音与导出：一条命令拿到 final.mp4、final.srt 和 qc.md"
summary: "实战片场第 8 站：mix-audio.mjs 按 timeline.json 把 5 句旁白、BGM、动态环境声与 10 个动作音效摆位混成 50 秒 48kHz/24bit 立体声；FFmpeg loudnorm 两遍校到 −14 LUFS、真峰值 ≤ −1 dBTP；再按 1920×1080 / 24fps、H.264 High 10–14 Mbps、AAC 192k/48k 导出 final.mp4，做冷青暖黄调色、片头标题与 5 条字幕；qc-report.mjs 一次跑完 7 项 QC。含实测数据与验收清单。"
lang: zh
slug: studio-finish
section: studio
type: studio
level: intermediate
deep_minutes: 12
hero_eyebrow: "工位 08 · 字幕 / 混音 / 导出"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_step: 8
studio_phase: station
studio_outputs: ["08_finish/final.mp4", "08_finish/final.srt", "08_finish/final-poster.jpg", "08_finish/cover.png", "08_finish/qc.md", "08_finish/qc.json"]
local_stack: "Node + FFmpeg（mix-audio.mjs、qc-report.mjs、loudnorm 两遍）+ faster-whisper（转写核对）+ LXGW WenKai（OFL 1.1 字幕字体）"
hardware_tier: "A/B/C 通用；CPU 也能做 whisper small 转写与 FFmpeg 导出"
license_risk: "check"
benchmark_ref: "ffmpeg-export-2026-12-27"
task: {"产出":"final.mp4（1920×1080、24fps、50s、−14 LUFS）、final.srt（5 条字幕）、qc.md 与 qc.json","时间":"约 25 分钟","花费":"0 元","难度":"中级：会复制 FFmpeg/Node 命令、看得懂 QC 数字","不适合":"不做响度校正、不看 QC 数据就发布的人"}
related: [ai.studio-edit, ai.studio-deliver, ai.studio-benchmarks, ai.studio-voice]
---

## 先看结论：字幕和旁白同源，混音读时间线，响度两遍，QC 脚本验收

08 工位是“把粗剪变成成片”的一次性流水线：**混音 → 两遍 loudnorm → 画面后期 + 标题 + 5 条字幕 → 编码 → 抽海报帧 → QC 7 项**。所有输入都来自 `timeline.json`，不要手抄数字。

- 字幕 5 条 = 5 句旁白，入点同旁白入点，出点 = 旁白尾点 + 0.12 秒；用开源字体 **LXGW WenKai Medium（OFL 1.1）**，不用系统宋体/微软雅黑。
- loudnorm 跑两遍：第一遍测输入电平，第二遍按测量值归一；LRA 超过目标时回落 dynamic 模式，QC 以成片复测为准。
- `qc-report.mjs` 跑 7 项硬门禁：分辨率、帧率、时长、视频编码/码率、音频参数、响度/真峰值、字幕条数与时间码；任何一项不过，不进 09 交付。

**不适合谁**：不做响度校正、不看 QC 数字、或者把字幕直接写进生成提示词的人。

## 输入与前置检查

| 输入 | 从哪里来 | 没有会怎样 |
|---|---|---|
| `07_edit/edit_v1.mp4` | 工位 07 | 没有 50 秒粗剪可做终版 |
| `timeline.json` | 工程根 / 资料包 | 声音摆位、字幕、QC 判据全无依据 |
| `05_audio/`（5 VO + BGM + AMB + 10 SFX） | 工位 05 | 混音缺轨，响度不对 |
| `final.srt` 5 条字幕 | 按 `timeline.json` 的 `subtitles` 生成 | QC 第 7 项不过 |
| 字体与磁盘 | LXGW WenKai Medium（OFL 1.1）；剩余 ≥ 5GB | 中文渲染空白或中途写满 |

## 本地路线（主栏）

1. **生成 `final.srt`（5 条）**：按 `timeline.json` 的 `subtitles` 写入：0.600→4.227 / 5.800→9.337 / 15.500→19.505 / 30.600→33.888 / 45.400→48.820 秒，UTF-8 无 BOM，一行一条字幕。
2. **五轨混音**：`mix-audio.mjs` 读 `timeline.json` 的 `voice`、`sfx`、`beds`，把旁白、10 个音效、BGM（+3.0 dB，淡入 1.5s / 淡出 2.0s）、动态环境声（−8.0 dB，淡入 0.6s）混成 50 秒 48kHz 立体声 `mix.wav`。
3. **loudnorm 两遍**：第一遍测输入（−18.12 LUFS / TP +0.01 dBTP），第二遍按测量值归一到 −14 LUFS；实测输出 −14.11 LUFS / TP −1.50 dBTP / LRA 6.20（dynamic）。
4. **终版画面**：冷青阴影 + 暖黄高光调色（eq 对比 1.07 / 饱和 1.06）、unsharp 5:5:0.35、轻颗粒 noise alls=5、暗角 vignette PI/6；片头中英文标题“渡 口 的 灯 / THE FERRY LAMP”在 0.8–4.0s 淡入淡出；5 条底部中文字幕；首尾淡入淡出。
5. **编码输出**：H.264 High L4.2、1920×1080、24fps、10–14 Mbps（实测 11,365 kbps）、yuv420p；AAC 48kHz 立体声 192k（实测 194 kbps）；`final.mp4` 50.000 秒。
6. **抽帧海报 + QC + ASR 回核**：从成片 32.4s 抽 1920×1080 原帧生成 `final-poster.jpg` 与 `cover.png`；`qc-report.mjs` 出 `qc.md` / `qc.json`；faster-whisper 转写成片核对 5 句旁白。

**直接跑**

```powershell
# 在 assets/studio 目录下
# 1) 五轨混音
node scripts/mix-audio.mjs --timeline timeline.json --audio 05_audio --out 08_finish/mix.wav

# 2) 成片后期 + 两遍 loudnorm + 编码 + 海报（工程脚本封装完整流程）
# node 10_logs/finish-film.mjs

# 3) QC 7 项
node scripts/qc-report.mjs `
  --file 08_finish/final.mp4 `
  --timeline timeline.json `
  --srt 08_finish/final.srt `
  --out 08_finish/qc.md
```

## 可复制提示词 / 模板

```text
[成片字幕 5 条 · final.srt 文本]
1
00:00:00,600 --> 00:00:04,227
明天大桥通车，这个渡口就要撤了。

2
00:00:05,800 --> 00:00:09,337
三十年，我每晚都在这儿点一盏灯。

3
00:00:15,500 --> 00:00:19,505
可今晚最后一条船，还没回来。

4
00:00:30,600 --> 00:00:33,888
只要灯还亮着，就有人能找到岸。

5
00:00:45,400 --> 00:00:48,820
桥通了，这盏灯得有人接着点。
```

```text
[终版画面滤镜顺序（摘要）]
scale=1920:1080:flags=lanczos,fps=24,
eq=contrast=1.07:saturation=1.06,
colorbalance（冷青阴影 + 暖黄高光）,
unsharp=5:5:0.35,
noise=alls=5:allf=t,
vignette=PI/6,
drawtext（标题 0.8–4.0s / 5 条字幕，字体 LXGW WenKai Medium）,
fade（首尾淡入淡出）
```

<figure class="studio-figure" data-studio-figure="station-finish">
  <img src="/assets/studio/diagrams/station-finish.svg" alt="工位 08 成片导出流程：粗剪加五轨混音经两遍 loudnorm，做调色、标题与五条字幕，编码为 1920×1080 24fps H.264，经 QC 七项生成 qc.md 与海报帧" width="960" height="460" loading="lazy" decoding="async">
  <figcaption>图 1 · 08 工位一次流水：字幕与旁白同源、混音读时间线、响度两遍、QC 7 项 <span class="media-credit">TVCN 原创图解 · CC BY-SA 4.0</span></figcaption>
</figure>

## 完整代入例：《渡口的灯》

| 项目 | 实测 / 记录 |
|---|---|
| 成片规格 | 50.000s · 1920×1080 · 24.00fps（24/1）· 1200 帧 · H.264 High L4.2 · 11,365 kbps · yuv420p |
| 音频 | AAC 48 kHz 立体声 · 194 kbps · 50.000s |
| 响度（成片实测） | **−14.23 LUFS · TP −1.29 dBTP · LRA 6.40**（QC 允许 −14±1 LUFS / TP ≤ −1 dBTP） |
| loudnorm 记录 | pass1 输入 −18.12 LUFS / TP +0.01 dBTP；pass2 输出 −14.11 LUFS / TP −1.50 dBTP / LRA 6.20（dynamic，非 linear） |
| 字幕 | `final.srt` 394 字节 · 5 条 · 与 5 句旁白入出点一致（±0.11s 门限内） |
| 终版画面 | 冷青阴影 + 暖黄高光；eq 对比 1.07 / 饱和 1.06；unsharp 5:5:0.35；noise alls=5；vignette PI/6；片头标题 0.8–4.0s；字幕 y=h-118 |
| 字体 | LXGW WenKai Medium v1.530（SIL OFL 1.1） |
| 海报帧 | 32.4s（S07 暴雨夜灯亮引船）；`final-poster.jpg` 193,659 字节，`final-poster-web.jpg` 1280×720，`cover.png` 1920×1080 |
| QC | **7 / 7 通过**：分辨率、帧率、时长、视频编码/码率、音频参数、响度/真峰值、字幕条数与时间码 |
| 耗时 | 混音 0.45s · loudnorm 两遍 0.93+0.90s · 终版编码 22.09s · 海报 ffprobe 0.57s · QC 2.01s |
| ASR 回核 | faster-whisper small（CUDA 不可用则 CPU int8）：load 43.72s、转写 3.41s、语言 zh 置信度 1.0；5 句旁白全部按时间出现 |

**踩坑与修复**：本机 FFmpeg 的 `drawtext` 用 `textfile=` 读取中文时渲染为空白，改成 `text=` 内联文本并统一用开源字体 LXGW WenKai 才正常；横屏 16:9 的标题 y 坐标与字幕 y 坐标（`h-118`）要逐项重排；调色参数逐项实测，避免把黄昏河面压成死黑。

<figure class="studio-figure"><img src="/assets/studio/sample/evidence/08-final-poster.jpg" alt="《渡口的灯》成片 32.4 秒海报帧：暴雨夜渡口亮着暖黄煤油灯，远处小船朝灯驶来" width="1280" height="720" loading="lazy" decoding="async"><figcaption>成片 32.4 秒抽帧（1920×1080 原帧缩小到 1280×720，已含调色与颗粒）。 <span class="media-credit">AI 生成 · 参考机实跑主样片</span></figcaption></figure>

## 验收清单

- [ ] `final.mp4` 时长 50.000 秒 ±1 秒、1920×1080、24fps CFR、H.264 High、10–14 Mbps、AAC 192k/48k 立体声
- [ ] `final.srt` 5 条，与 5 句旁白逐字一致，时间码误差 ≤ 0.11 秒
- [ ] 成片实测响度 −14±1 LUFS、真峰值 ≤ −1 dBTP
- [ ] 片头标题与 5 条字幕清晰可读，无乱码、无缺字、无出画
- [ ] 抽 12 帧目视无黑帧、破图、人物多手/脸崩；S03 无人物
- [ ] `qc.md` / `qc.json` 7 项全过，数字与成片复测一致
- [ ] ASR 回核 5 句旁白可辨（同音字差异可接受，漏字/改字不可接受）
- [ ] 字体、音乐、音效、模型许可均登记；成片与海报的字节数、SHA-256 写入 `manifest.json`

## 常见失败与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
|---|---|---|---|
| 响度不到 −14 LUFS 或真峰值超 −1 dBTP | 只做了一遍 loudnorm 或用了 linear 硬拉 | 跑两遍 loudnorm，看 pass1 测量值 | LRA 超目标时回落 dynamic，复测成片后写报告 |
| 中文字幕/标题显示为空白 | FFmpeg `textfile=` 读中文或字体路径不对 | 改成 `text=` 内联文本 + 指定字体文件 | 字幕统一用 LXGW WenKai Medium（OFL 1.1） |
| 成片码率掉到 5 Mbps 或涨到 20 Mbps | 用了 CRF 或 VBR 没设上下限 | 设 10–14 Mbps 目标区间 | 重编码后以 `qc.json` 实测为准 |
| 字幕比旁白早消失或晚出现 | 用了计划时长而不是 TTS 实测时长 | 以 `timeline.json` 的 `subtitles` 为准 | 重生成 `final.srt` 并重跑 QC 第 7 项 |
| 抽帧发现有黑帧/人物崩坏 | 粗剪没逐镜检查 | 回 07/06 换 take | 重跑 `finish-film.mjs`，不要只改成片 |

## 成本与耗时

| 项 | 参考值 |
|---|---|
| 五轨混音 | 0.45 秒 |
| loudnorm 两遍 | 0.93 + 0.90 秒 |
| 终版编码（50 秒 1080p24） | 22.09 秒 |
| 海报帧 + QC | 0.57 + 2.01 秒 |
| ASR 回核（CPU） | load 43.72 秒 + 转写 3.41 秒 |
| 花费 | 0 元 |

## 参考来源与下一步

- FFmpeg 官方 loudnorm 滤镜文档：https://ffmpeg.org/ffmpeg-filters.html#loudnorm
- FFmpeg 官方下载与文档：https://ffmpeg.org/
- faster-whisper 官方仓库：https://github.com/SYSTRAN/faster-whisper

下一步：[工位 09 交付与归档](/studio/deliver/)，把六件交付物、SHA-256 清单与许可台账装进交付包。