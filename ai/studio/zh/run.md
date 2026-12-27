---
title: "参考机实跑记录：《渡口的灯》50 秒横屏主样片从 00 到 09"
summary: "RTX 5090 Laptop 24GB 参考机按 10 个工位重做横屏主样片《渡口的灯》：16:9 / 1920×1080 / 24fps / 50 秒 / 10 镜 × 5 秒 / 5 句旁白。Qwen-Image 2512 跑 19 个横屏任务（首轮 15 + q2 重跑 4）出 5 张参考板与 10 张终稿首帧、Qwen3-TTS 15 条 take 选 5、ACE-Step 1.5 两条 50 秒配乐、自制 50 秒动态环境声 + 10 个音效、LTX-2.5 出 25 条 1280×704 take（24 条首轮 + S03 无人物重跑 1 条）、FFmpeg 混音两遍 loudnorm + 调色 + 开源字体片头/字幕 + QC 7 项。成片、字幕、关键帧、分轨、日志与样例包可下载。"
lang: zh
slug: studio-run
section: studio
type: studio
level: beginner
deep_minutes: 15
hero_eyebrow: "实战片场 · 参考机实跑主样片"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_phase: run
hardware_tier: "A（24GB）"
license_risk: "check"
task: {"产出":"50 秒 1920×1080 横屏成片、final.srt、qc.md、10 站实跑日志与横屏样例包","时间":"参考机约 1 个工作日（含共享 GPU 排队，见下方实测）","花费":"纯本地 0 元；电费与硬件自有","难度":"照着 10 个工位做即可，会复制命令、看表格","不适合":"想要一键出片、把生成画质当 1080p 原生或当作普遍画质承诺的人"}
related: [ai.studio-keyframes, ai.studio-voice, ai.studio-video, ai.studio-benchmarks, ai.studio-downloads]
---

## 先看结论：横屏 50 秒、故事三幕、10 站重跑

这一页是 **2026-12-27 V2 参考机实跑主样片** 的逐站记录：固定项目《渡口的灯》（50.000 秒、1920×1080、24 fps、10 镜 × 5 秒、5 句中文旁白、零对白）在 RTX 5090 Laptop 24GB · Windows 11 · ComfyUI 0.50.0 · FFmpeg 9.0.1 上按 00 → 09 实跑一遍。所有耗时、显存、响度与成片规格都来自本机原始日志；成片、字幕、关键帧、分轨、日志与样例包在页内可下载。

- **AI 生成 · 参考机实跑主样片，不是普遍画质承诺。** 换显卡、模型版本或 seed，结果会变；本轮保留了未选中的 take 与失败经验。
- **故事与节奏**：横屏三幕——守（0–20s）→ 灯（20–40s）→ 交（40–50s），10 镜 × 5 秒，5 句旁白全部推动情节，零对白。
- **声画路线**：Qwen-Image 2512 出 5 张参考板 + 10 张 1280×720 逐镜首帧 → LTX-2.5（1280×704 原生 / 24fps / 121 帧）每镜 2–3 条 take 共 24 条（另 S03 同步无人物提示词并加 vneg 后重跑 1 条，合计 25 条）→ render-cut 按 10 个切点硬切 → mix-audio 五类分轨（旁白整轨 / BGM / 动态环境声 / 10 个动作音效）→ loudnorm 两遍 → 冷青暖黄调色 + unsharp + 轻颗粒 + 暗角 + 片头标题 + 5 条中文字幕 → QC 7 项。
- **许可口径**：主模型 LTX-2.5（有限制的免费商用：实体年营收约 < US$10M，以官方最新条款为准）；Qwen-Image 2512 / Qwen3-TTS / ACE-Step 1.5 为 Apache-2.0，faster-whisper 为 MIT；片头/字幕字体换成开源 **LXGW WenKai Medium（SIL OFL 1.1）**，不再使用系统宋体/微软雅黑；环境声与 10 个音效为 Python 程序化自制。**MiniMax H3 只做本地技术对照，不公开输出、不进入成片；SeedVR2 本轮未接入、未使用。**
- **零限制替代**：新项目若要求完全免费商用、无使用限制，视频改用 Wan 2.2 5B（Apache-2.0）；本片未启用，仅作兜底登记。

<figure class="studio-figure" data-studio-figure="shot-map">
  <img src="/assets/studio/diagrams/shot-map.svg" alt="《渡口的灯》十镜时间轴与情绪曲线：0 到 50 秒依次为开场、日常、起风、阻碍、发现、决定、转折、靠岸、交接、余韵，五条旁白落在 0.6、5.8、15.5、30.6、45.4 秒" width="960" height="420" loading="lazy" decoding="async">
  <figcaption>图 1 · 十镜时间轴、情绪曲线与五句旁白的位置 <span class="media-credit">TVCN 原创图解 · CC BY-SA 4.0</span></figcaption>
</figure>

### 主样片规格一览

| 维度 | 《渡口的灯》 |
|---|---|
| 画幅与时长 | **16:9 横屏 1920×1080 / 24fps / 50.000 秒 / 1200 帧** |
| 故事 | **三幕十拍：撤渡倒计时 → 暴雨末班船 → 重亮渡口灯 → 两代人交灯**；5 句旁白推动情节 |
| 关键帧 | **横屏 1280×720，5 张参考板 + 10 张首帧（首轮 15 任务 + q2 重跑 4 任务）** |
| 镜头 | **10 镜：英雄镜 S01/S06/S07/S10 各 3 条、其余各 2 条 = 24 条，另 S03 无人物重跑 1 条，共 25 条；1280×704 原生 24fps** |
| 声音 | **5 句旁白（15 条 take 选 5）+ 50 秒定制 BGM（2 选 1）+ 50 秒动态天气环境声（黄昏→风起→暴雨→雨弱→清晨）+ 10 个动作音效** |
| 后期 | **冷青阴影 + 暖黄高光、unsharp、轻胶片颗粒、暗角、片头中英文标题（0.8–4.0s）、5 条中文字幕、开源字体** |
| 成片规格 | **H.264 High 11,365 kbps · AAC 194k · 72,282,965 B · −14.23 LUFS / TP −1.29 dBTP / LRA 6.40** |

## 10 站实跑记录

<!--STUDIO:run-->

## 关键数字速查（全部来自本机日志）

| 阶段 | 模型 / 工具 | 实测 | 产物 |
|---|---|---|---|
| 00–03 文本与分镜 | 制作流程直接定稿（未调用 LLM，如实标注） | 10 拍、5 句旁白共 112 字、10 行 × 11 列分镜，切点 0–50s | project-brief / story-beats / script / shotlist.csv / timeline.json |
| 04 关键帧 | Qwen-Image 2512（横屏工作流） | 19/19 个任务成功（首轮 15 + q2 重跑 4），GPU 执行 157.8 秒；峰值 23,678 MiB | 5 张参考板 + 10 张 1280×720 终稿首帧（另留 4 张 q2 备选） |
| 05 声音 | Qwen3-TTS 0.6B CustomVoice（CPU）+ ACE-Step 1.5 turbo | 15 条 TTS 选 5（245.9 秒）；2 条 50s BGM 选 1（20.3 秒）；自制 50s 环境声 + 10 音效；ASR 回听 15 条 + 成片（27.3 秒） | vo.wav / bgm.wav / amb_weather.wav / sfx_*.wav × 10 |
| 06 镜头 | LTX-2.5 i2v 1280×704 5s | 25 条 take 执行 1,566.1 秒（单条 58.4–78.2 秒）；峰值 23,936 MiB；不含共享队列 21,893.1 秒 | 25 条 raw take（含 S03 无人物重跑 1 条）→ 10 条 `06_takes/good/S01–S10.mp4` |
| 07–08 剪辑导出 | render-cut → mix-audio → loudnorm 两遍 → 调色/标题/字幕 → QC | render-cut 14.39s / mix-audio 0.45s / loudnorm-pass1 0.93s / loudnorm-pass2 0.9s / final-encode 22.09s / poster-ffprobe 0.57s / qc-report 2.01s | final.mp4 · final.srt · qc.md · final-poster.jpg |
| 09 交付 | sha256 + manifest + sample-kit | 站点样片 70 文件 / 76.09 MB；样例包 77 文件 / 30.16 MB；合计 106.25 MB | 六件套 + manifest + ferry-lamp-sample-kit.zip |

**成片实测**：50.000 s · 1920×1080 · 24fps · 1200 帧 · H.264 High 11,365 kbps · AAC 194k · 72,282,965 B；**音频实测**：−14.23 LUFS · TP −1.29 dBTP · LRA 6.40 · 5 条字幕对齐；**QC**：7 / 7 通过。完整 JSON 与逐站数据在页面下方与 `assets/studio/sample/logs/`。

## 已知不足与边界（如实写）

- **1080p 是后期放大，不是原生 1080p**：LTX-2.5 原生 1280×704 → Lanczos + unsharp 到 1920×1080；SeedVR2 未接入。若要真正 1080p 细节，需要另测超分路线。
- **角色跨镜一致性有限**：10 镜由 Qwen 首帧 + LTX 逐镜生成，老周/阿海在远景、侧脸与特写之间仍有脸型与手部漂移；选片只能择优，不能消除。
- **镜头全部 5 秒 hard cut**：没有转场与更长镜头；这是 LTX 5 秒工作流的节奏边界。
- **没有真人盲评与真人观看测试**：QC 为脚本自动检查 + AI/代理抽帧复核，页面不写成“人工验收通过”。
- **共享 GPU 队列**：本轮关键帧、BGM、LTX 与另一个项目的任务共享队列，`queue_s` 单列，未混入 GPU 执行耗时。
- **H3 与 Wan 2.2**：H3 只做本地技术对照、不公开输出；Wan 2.2 仅作无限制兜底候选，本轮未用于主样片。

## 参考来源

- ComfyUI 许可原文（GPL-3.0）：https://github.com/comfyanonymous/ComfyUI/blob/master/LICENSE
- Qwen-Image / Qwen3-TTS 仓库：https://github.com/QwenLM
- ACE-Step 官方仓库：https://github.com/ace-step/ACE-Step
- faster-whisper 仓库（MIT）：https://github.com/SYSTRAN/faster-whisper
- LXGW WenKai 字体（SIL OFL 1.1）：https://github.com/lxgw/LxgwWenKai

## 怎么用这份记录

1. **先看成品，再看数字**：先播放或下载成片，确认 50 秒里 10 个镜头、三幕节奏、5 句旁白与片头/字幕是不是你想要的效果。
2. **按工位对照**：每一站都给出「实际输入 → 真实结果 → 踩坑与修复 → 实测表 → 产物」，卡在哪站就从哪站读起，再回到[工位 04 定妆与关键帧](/studio/keyframes/)、[工位 05 声音](/studio/voice/)、[工位 06 镜头生成](/studio/video/)看教程正文。
3. **下载复现**：页面顶部可下载成片、`final.srt`、QC 报告、样例包；更大的起始资料包在[下载页](/studio/downloads/)（v2.2.0，4 个工作流与《渡口的灯》50 秒 timeline 已统一）。
4. **核对边界**：本页只证明“这条路在参考机上跑通了”，不证明 macOS、AMD、8–12GB 显存或 CPU 也能跑出同样速度与画质；这些组合保留档位建议，未实机验证。

## 复现与边界

- 参考机配置与软件版本见[系统与硬件](/studio/stack/hardware/)与[模型矩阵](/studio/stack/models/)；耗时与显存均为单机单日实测，不是长期平均。
- 01–03 工位本轮未调用 Ollama；[基准页](/studio/benchmarks/)只列《渡口的灯》V2 端到端实测，不混算其他项目的数字。
- 成片只使用可商用（或限额内免费商用）模型与素材；字体为开源 LXGW WenKai（OFL 1.1）；逐项证据见[许可页](/studio/stack/licenses/)与样例包内 `license-ledger.csv`。
- 模板、图解、样例包与 10 个工位正文全部统一为《渡口的灯》V2 口径；站点与下载卡只主推这一版。
