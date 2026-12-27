---
title: "本机基准与质量对比：《渡口的灯》50 秒横屏主样片端到端实测"
summary: "实战片场基准页：2026-12-27 在 RTX 5090 Laptop 24GB 参考机上实测 50 秒横屏主样片《渡口的灯》全流程——Qwen-Image 2512 跑 19 个任务（157.8 秒，峰值 23,678 MiB）、Qwen3-TTS 15 条 take（245.9 秒）+ ACE-Step 1.5 两条 BGM（20.3 秒）、LTX-2.5 跑 25 条 1280×704 take（1,566.1 秒，峰值 23,936 MiB）、FFmpeg 剪辑 14.4 秒 / 终版编码 22.09 秒 / loudnorm 两遍、成片 −14.23 LUFS / TP −1.29 dBTP / LRA 6.40、QC 7/7。附逐阶段实测表、同类对比口径与把数据写回 bench.jsonl 的方法。"
lang: zh
slug: studio-benchmarks
section: studio
type: studio
level: intermediate
deep_minutes: 10
hero_eyebrow: "基准 · BENCHMARKS"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-03-27'
source_kind: sourced
studio_phase: bench
hardware_tier: "参考机：RTX 5090 Laptop 24GB / Ultra 9 275HX / 63.4GB 内存 / Windows 11"
license_risk: "none"
benchmark_ref: "ferry-lamp-v2-2026-12-27"
task: {"产出":"一份看懂本机基准表的读法 + 把你自己机器的实测写进 bench.jsonl 的流程","时间":"通读 10 分钟；在自己机器复跑 30–60 分钟","花费":"0 元","难度":"中级：会跑命令、会看表格","不适合":"只看总分、不看口径与待跑项的人"}
related: [ai.studio-stack-models, ai.studio-choose, ai.studio-voice, ai.studio-finish]
---

## 先看结论：29.1 分钟 GPU 纯执行，换来一条 QC 7/7 的 50 秒横屏成片

参考机在 2026-12-27 跑完《渡口的灯》全部 10 个工位。下面每个数字都来自真实日志（`10_logs/` 与 `sample/logs/`），不是标称值。

- **GPU 纯执行合计 1,744.2 秒 ≈ 29.1 分钟**：关键帧 157.8 秒 + BGM 20.3 秒 + LTX-2.5 镜头 1,566.1 秒；另加共享 GPU 排队 731.4 分钟（关键帧 366.6 + LTX 364.9），排队不混进执行耗时。
- **整体显存峰值 23,936 MiB**（LTX 阶段），Qwen-Image 关键帧 23,678 MiB，BGM 14,600 MiB；24GB 卡能跑但余量只有 500–600 MiB。
- **成片 50.000 秒 / 1920×1080 / 24fps / H.264 High 11,365 kbps / AAC 194 kbps**，实测 −14.23 LUFS / TP −1.29 dBTP / LRA 6.40；QC **7/7** 通过；faster-whisper ASR 回核 5 句旁白全部出现。
- **选型顺序**：先过许可门槛（完全免费商用无限制优先，限额免费商用登记）→ 质量优先 → 同质量限制更少。本片视频用 LTX-2.5（限额条款）、图像/旁白/配乐全为 Apache-2.0；要求零限制的视频项目改用 Wan 2.2 5B。

<figure class="studio-figure" data-studio-figure="bench-scorecard">
  <img src="/assets/studio/diagrams/bench-scorecard.svg" alt="《渡口的灯》基准记分卡：关键帧 157.8 秒、BGM 20.3 秒、LTX-2.5 1566.1 秒，GPU 合计 1744.2 秒，峰值显存 23936 MiB，成片 50 秒 1080p24，响度 -14.23 LUFS，QC 7 项全过" width="960" height="420" loading="lazy" decoding="async">
  <figcaption>图 1 · 《渡口的灯》基准记分卡：三个阶段撑起 29.1 分钟 GPU 纯执行 <span class="media-credit">TVCN 原创图解 · CC BY-SA 4.0</span></figcaption>
</figure>

## 逐阶段实测

| 阶段 | 模型 / 工具 | 任务数 | 执行耗时 | 排队（另计） | 显存峰值 |
|---|---|---|---|---|---|
| 04 关键帧 | Qwen-Image 2512（Apache-2.0） | 19（5 板 + 10 首帧 + 4 张 q2 重跑） | 157.8 秒（单任务 6.0–20.2 秒，均值 8.3 秒） | 21,993.8 秒（366.6 分钟） | 23,678 MiB |
| 05 配乐 | ACE-Step 1.5 turbo（Apache-2.0） | 2 条 50 秒选 1 | 20.3 秒（take1 15.4 / take2 4.9） | — | 14,600 MiB |
| 05 旁白 | Qwen3-TTS 0.6B CustomVoice（Apache-2.0，CPU） | 5 句 × 3 take = 15 条 | 245.9 秒（CPU） | — | — |
| 05 回听 | faster-whisper small（MIT，CPU int8） | 15 条 take + 成片 | 27.3 秒（take）；成片 load 43.72 + 转写 3.41 秒 | — | — |
| 06 镜头 | LTX-2.5（限额免费商用） | 25 条（首轮 24 + S03 重跑 1） | 1,566.1 秒（单条 58.4–78.2 秒，均值 62.6 秒） | 21,893.1 秒（364.9 分钟） | 23,936 MiB |
| 07 粗剪 | FFmpeg `render-cut.mjs` | 10 镜 → 50 秒 | 14.4 秒 | — | — |
| 08 混音 | FFmpeg `mix-audio.mjs` | 5 旁白 + BGM + AMB + 10 SFX | 0.45 秒 | — | — |
| 08 响度 | FFmpeg loudnorm 两遍 | 50 秒 | 0.93 + 0.90 秒 | — | — |
| 08 编码 | FFmpeg libx264 + AAC | 50 秒 1080p24 | 22.09 秒 | — | — |
| 08 QC / 海报 | `qc-report.mjs` + ffprobe | 7 项 + 1 帧 | 2.01 秒 + 0.57 秒 | — | — |

**GPU 纯执行合计** = 157.8 + 20.3 + 1,566.1 = **1,744.2 秒（29.1 分钟）**；不含 CPU 的旁白 245.9 秒、ASR 27.3 秒、后期 ~29 秒与共享队列等待。

## 质量与成片指标

| 指标 | 门限 | 《渡口的灯》实测 | 结论 |
|---|---|---|---|
| 时长 | 50.000 秒 ±1 秒 | 50.000 秒 / 1200 帧 @ 24fps | 通过 |
| 分辨率与编码 | 1920×1080 · H.264 High · 10–14 Mbps | 1920×1080 · High L4.2 · 11,365 kbps · yuv420p | 通过 |
| 音频 | AAC 192k / 48kHz 立体声 | AAC 194 kbps / 48kHz / 50.000 秒 | 通过 |
| 集成响度 | −14 ± 1 LUFS | **−14.23 LUFS** | 通过 |
| 真峰值 | ≤ −1 dBTP | **−1.29 dBTP** | 通过 |
| 响度范围 | 报告值（不设硬门限） | LRA 6.40（loudnorm pass2 为 dynamic，6.20） | 记录 |
| 字幕 | 5 条，与旁白时间码一致 | 5 条 / 394 字节；误差 ≤ 0.11 秒 | 通过 |
| QC 总项 | 7 / 7 | **7 / 7** | 通过 |
| ASR 回核 | 5 句旁白全部出现 | 5 / 5 出现；同音误识 2 处（找到岸→找到暗、桥通了→瞧通了） | 通过（不修字幕） |

**关键取舍（写进选片/关键帧日志）**

| 取舍点 | 实测差异 | 结果 |
|---|---|---|
| S03 首轮 t1/t2 凭空出现陌生老人 | 灯特写 prompt 没写无人物，负向词缺人物项 | 同步内容源 + 加 `S03.vneg`，只重跑 1 条；t3 采用，seed 20261561（77.6 秒，峰值 23,280 MiB） |
| 首帧 q1 vs q2 | S03 q1 眼镜胡须漂移；S04 q1 戴眼镜+两盏灯；S05 q1 露须；S10 q1 阿海画成蓝外套小孩 | 4 镜改 q2，多花 4 个关键帧任务，避免 4 镜重跑视频 |
| S08 背景多出几盏装饰灯 | 与“仅一盏灯”有轻微出入，但不影响主体叙事 | 保留，如实记入已知瑕疵；S10 远景镜框同样保留 |
| 102 分钟排队 | 共享 GPU 长任务穿插 | 执行与排队分列，不把等待美化成生成速度 |

## 同类对比口径：怎么测才公平

要拿别的模型和本页数字对比，至少对齐 6 件事：

1. **同一任务集**：图生视频比 5 秒 1280×704 首帧到视频；文生图比 1280×720 横屏单张；TTS 比同一句 16 字中文。
2. **同一硬件与软件**：RTX 5090 Laptop 24GB、驱动 621.47、ComfyUI 0.50.0、FFmpeg 9.0.1、Node v26.8.1。
3. **执行与排队分开记**：`elapsed_s` 从 execution_start 到 execution_success；`queue_s` 单列，共享队列不混进模型速度。
4. **质量不是只看“好看”**：按可检查的硬规则打分——人物身份一致（眼镜/胡须/服装）、构图约束（仅一盏灯、无人物）、手部与脸稳定性、镜头运动是否失控、灯焰是否过曝。
5. **至少 2 条 take 再比较**：单条抽卡偶然性太大；本片 25 条 take 里也有明显失败版本。
6. **许可与成本同列**：非商用/研究许可模型不进候选；LTX-2.5 的限额条款如实写在表里，不与 Apache-2.0 混为一谈。

**推荐命令（把本机实测追加到 `bench.jsonl`）**

```powershell
# 在资料包解压目录：每个阶段跑完把一行 JSON 追加到 bench.jsonl
'{"stage":"keyframes","model":"qwen-image-2512","tasks":19,"elapsed_s":157.8,"queue_s":21993.8,"peak_vram_mib":23678,"hardware":"RTX 5090 Laptop 24GB"}' | Add-Content -Encoding utf8 .\bench.jsonl
'{"stage":"video","model":"ltx-2.5","tasks":25,"elapsed_s":1566.1,"queue_s":21893.1,"peak_vram_mib":23936,"hardware":"RTX 5090 Laptop 24GB"}' | Add-Content -Encoding utf8 .\bench.jsonl
```

## 完整代入例：《渡口的灯》

- **项目**：16:9 横屏 · 50.000 秒 · 10 镜 × 5 秒 · 5 句旁白 · 零对白；三幕“守 0–20s → 灯 20–40s → 交 40–50s”。
- **关键帧终选**：板 K1_laozhou_t2、K2、K3、K4；首帧 S01/S02/S06/S07/S08/S09 用 q1，S03/S04/S05/S10 用 q2。对应 seed：S01 20261234、S02 20261241、S03 20262248、S04 20262255、S05 20262262、S06 20261269、S07 20261276、S08 20261283、S09 20261290、S10 20262297。
- **镜头终选**：S01 t3、S02 t2、S03 t3、S04 t1、S05 t1、S06 t1、S07 t2、S08 t2、S09 t2、S10 t1；原生 1280×704 / 121 帧 / 24fps / 5.04 秒 → 硬切 5.000 秒。
- **声音终选**：VO take 3/3/3/2/3；BGM take1；环境声与 10 个音效全部自制。
- **成片文件**：`08_finish/final.mp4` 72,282,965 B，sha `02a944b9ce5acd397324a5ca24cc33295edb92850df6a016e52f8d3c48f34c03`；`final.srt` 394 B；`cover.png` 1,516,302 B。
- **交付与样板包**：交付 zip 75,133,118 B（sha `15584dd2…`）；轻量样板包 `ferry-lamp-sample-kit.zip` 77 文件 31,626,359 B（sha `220e297f…`）。

## 验收清单

- [ ] 每个阶段的 `elapsed_s`、`queue_s`、`peak_vram_mib` 都来自日志，不靠手填估算
- [ ] GPU 纯执行合计与分项相加一致（157.8 + 20.3 + 1,566.1 = 1,744.2 秒）
- [ ] 成片响度、真峰值、码率、时长来自成片复测或 `qc.json`
- [ ] 对比其他模型时对齐任务集、分辨率、硬件与软件版本
- [ ] 至少记录 2 条 take 的成败与选片理由，失败版本不删
- [ ] 模型许可列清楚：Apache-2.0 / MIT / OFL / 自制 / 限额条款分别标注
- [ ] 把本机数据写进 `bench.jsonl`，注明硬件与日期

## 常见失败与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
|---|---|---|---|
| 只看执行 29 分钟，以为整套半小时做完 | 漏掉共享 GPU 排队 731.4 分钟与人工 6–10 小时 | 表格分列执行、排队、人工 | 排期按端到端总时长留缓冲 |
| 关键帧挺快，视频 25 条却等了 6 小时 | 队列被其他项目长任务占用 | 看 `takes-log.jsonl` 的 `queue_s` | 批量任务放夜间或独占 GPU 时段 |
| 对比别人的模型速度快一倍 | 分辨率/帧数/take 数不一致 | 对齐任务集与 1280×704 / 121 帧口径 | 重跑同题同 seed 再比较 |
| 成片标 −14 LUFS 但实测不到 | 把 loudnorm 目标值当成实测值 | 读 `qc.json` 与成片复测 | 重跑两遍 loudnorm，LRA 超目标时回落 dynamic |
| 抽卡一次就下结论 | 单条 take 偶然性大 | 每镜至少 2 条、英雄镜 3 条 | 按硬规则打分，保留淘汰理由 |

## 成本与耗时

| 项 | 参考值 |
|---|---|
| 关键帧 19 任务 | 157.8 秒执行 + 366.6 分钟排队 · 峰值 23,678 MiB |
| 配乐 2 条 | 20.3 秒执行 · 峰值 14,600 MiB |
| 旁白 15 条 + ASR | 245.9 秒 + 27.3 秒（CPU） |
| LTX-2.5 25 条 | 1,566.1 秒执行 + 364.9 分钟排队 · 峰值 23,936 MiB |
| 后期（粗剪 + 混音 + loudnorm + 编码 + QC） | 约 41 秒 |
| GPU 纯执行合计 | **1,744.2 秒 ≈ 29.1 分钟** |
| 花费 | 0 元 |

<!--STUDIO:bench-->

## 参考来源与下一步

- LTX-Video 官方仓库：https://github.com/Lightricks/LTX-Video
- Qwen-Image 官方仓库：https://github.com/QwenLM/Qwen-Image
- FFmpeg loudnorm 文档：https://ffmpeg.org/ffmpeg-filters.html#loudnorm
- 参考机逐站实跑记录：[参考机实跑记录](/studio/run/)

下一步：看[工位 05 声音](/studio/voice/)与[工位 06 镜头生成](/studio/video/)的实测细节，或把[资料包](/studio/downloads/)下载下来自己复跑。