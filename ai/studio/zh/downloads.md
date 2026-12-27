---
title: "下载与资料包：模板、脚本、工作流、基准数据与《渡口的灯》样例一次拿全"
summary: "实战片场的资料下载页：local-ai-film-pack.zip（v2.2.0）内含 24 个模板（中英各 12）、2 个只读自检脚本与 4 个 Node 生产脚本（run-comfy-workflow / render-cut / mix-audio / qc-report）、4 个 ComfyUI API 工作流与 models.json 许可清单、50 秒《渡口的灯》timeline.json 时间线真源、V2 端到端实测数据和 38 张原创 SVG 图解；另附主样片《渡口的灯》参考机实跑轻量样例包 ferry-lamp-sample-kit.zip（77 个文件 / 30.16 MiB：480p 预览、3 条精选 5 秒 take、10 张终稿首帧与 5 张角色/场景板、音频分轨与真实日志）。全部模板、工作流、图解与基准已统一为 10 镜 × 5 秒的《渡口的灯》V2 口径，旧竖屏教学例已删除。"
lang: zh
slug: studio-downloads
section: studio
type: studio
level: beginner
deep_minutes: 6
hero_eyebrow: "下载 · DOWNLOADS"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_phase: downloads
hardware_tier: "A/B/C 通用"
license_risk: "check"
task: {"产出":"一个解压即用的 ferry-lamp-film 起始目录 + 校验过哈希的资料包与《渡口的灯》样例包","时间":"下载 1 分钟；解压与核对 3 分钟","花费":"0 元","难度":"入门","不适合":"想跳过校验、直接从不明网盘拿模板的人"}
related: [ai.studio-brief, ai.studio-project, ai.studio-benchmarks, ai.studio-deliver]
---

## 先看结论：两个包分工不同，先校验再解压

站内资料分两类：**起步用的资料包**（小、全、带模板与脚本）和**对照用的实跑样例包**（大、带成片预览、关键帧与真实日志）。全部用《渡口的灯》同一套 50 秒时间线，不再混用旧教学例。

<!--STUDIO:downloads-->

| 下载 | 是什么 | 大小 / 文件数 | SHA-256 |
|---|---|---|---|
| `downloads/local-ai-film-pack.zip` | 起步资料包 v2.2.0：模板、脚本、4 个工作流、时间线、V2 基准与图解 | 168,488 B · 85 文件 | `75bbd008e44f60d438885697e510b5baa27f9904df5c55e071f082531f0125db` |
| `downloads/ferry-lamp-sample-kit.zip` | 《渡口的灯》轻量实跑样例包（不含 raw take / 模型权重 / ComfyUI 本体） | 31,626,359 B（30.16 MiB）· 77 文件 | `220e297fb718ea272873e2ece0306cb54051404ed43acaff101a0e4843f39cbb` |
| 站点样板资产目录 `sample/` | 样例包展开在站内，供页面直接引用预览与证据图 | 70 文件 · 79,783,472 B（76.09 MB） | 见同目录 `ferry-lamp-sample-kit.zip.sha256` |

每个 zip 旁边都有同名 `.sha256` 与 `.manifest.json`（列出逐文件字节数与哈希），下载后先校验再解压；哈希对不上就重新下载，不要将就。

<figure class="studio-figure" data-studio-figure="downloads-pack">
  <img src="/assets/studio/diagrams/downloads-pack.svg" alt="资料包结构：templates 中英各 12 个模板、scripts 六个脚本、workflows 工作流与许可清单、timeline.json、benchmarks 基准数据、diagrams 三十八张 SVG 图解" width="960" height="420" loading="lazy" decoding="async">
  <figcaption>图 1 · 资料包 v2.2.0 六个分区，与《渡口的灯》50 秒时间线一一对应 <span class="media-credit">TVCN 原创图解 · CC BY-SA 4.0</span></figcaption>
</figure>

## 资料包 v2.2.0 里有什么

| 目录 | 内容 | 怎么用 |
|---|---|---|
| `templates/zh/`、`templates/en/` | 中英各 12 个模板：00 项目简报、01 故事节拍、02 剧本、03 shotlist.csv、04 角色场景板、05 audio-cue.md、06 prompt-pack.md、07 edit-timeline.csv、08 QC 清单、09 成本耗时日志、10 许可台账、11 归档清单 | 建 `ferry-lamp-film/` 后按工位复制，已填好《渡口的灯》V2 数据 |
| `scripts/` | 4 个 Node 生产脚本：`run-comfy-workflow.mjs`、`render-cut.mjs`、`mix-audio.mjs`、`qc-report.mjs`；2 个只读自检脚本：`check-local-ai.ps1`、`check-local-ai.sh` | 先跑自检确认环境，工位 04/06/07/08 直接调用 |
| `workflows/` | 4 个 ComfyUI API 工作流（`qwen-image-2512-t2i-1280x720`、`ltx25-i2v-1280x704-5s`、`wan22-ti2v-5b-i2v-720p-5s` 零限制兜底、`upscale-to-1920x1080`）+ `models.json` 许可清单 + `README.md` | 04 关键帧用 Qwen-Image 2512 横屏工作流；06 本片用 LTX-2.5 1280×704，零限制新项目换 Wan 2.2 5B |
| `timeline.json` | 《渡口的灯》唯一时间线真源：10 镜切点、5 句旁白、10 个音效、5 条字幕、调色与导出参数 | 所有工位都读它，不要手改散落数字 |
| `benchmarks/` | 参考机 2026-12-27《渡口的灯》V2 端到端实测：汇总 JSON、19 条关键帧与 25 条镜头原始日志、声音/后期日志、阶段汇总 CSV、AI 走查记录 | 做选型与排期时对照，不替代自己的实测 |
| `diagrams/` | 38 张原创 SVG 图解（中英各 19） | 离线看图，或对应站内页面 |
| `README.md`、`media-manifest.json` | 包说明与文件清单（路径 / 字节数 / 哈希） | 解压后先核对文件数是否为 85 |

## 实跑样例包《渡口的灯》里有什么

| 分类 | 内容 | 说明 |
|---|---|---|
| 成片预览 | 480p 预览、`final.srt`、`qc.md` / `qc.json`、海报与封面 | 成片 50.000 秒 / 1920×1080 / 24fps / −14.23 LUFS；预览用于低带宽快速看片 |
| 镜头 | 3 条精选 5 秒 LTX-2.5 take（1280×704） | 完整 25 条 raw take 与 10 条 good 不进轻量包，随交付 zip 提供 |
| 关键帧 | 10 张终稿首帧、5 张角色/场景板（老周、阿海、黄昏渡口、暴雨夜渡口、黄铜煤油灯）与 q1/q2 对比 | 看得出 S03/S04/S05/S10 为什么选 q2 |
| 声音 | 旁白 5 句、整轨 `vo.wav`、`bgm.wav`、`amb_weather.wav`、10 个 `sfx_*.wav` | 48 kHz / 24-bit，可与 `timeline.json` 对位 |
| 工程与日志 | `timeline.json`、`shot-log.csv`、`takes-log.jsonl`、`keyframes-log.jsonl`、`take-selection.json`、`keyframe-selection.json`、`license-ledger.csv` 等 | 真实实跑记录，耗时不美化 |

## 下载后 3 步启用

1. 先校验：用 `Get-FileHash` 或 `sha256sum` 核对两个 zip 的 SHA-256，与上表及 `.sha256` 文件一致再解压。
2. 再解压：把 `local-ai-film-pack.zip` 解到独立目录 `studio-pack/`，不要覆盖正在用的旧项目。
3. 最后建项目：按 `ferry-lamp-film/` 的 00–10 目录复制模板，从 00 项目简报开始逐站填空。

```powershell
# 在解压后的目录里先核对哈希（Windows PowerShell）
Get-FileHash .\local-ai-film-pack.zip -Algorithm SHA256
Get-FileHash .\ferry-lamp-sample-kit.zip -Algorithm SHA256

# 新建项目目录，把中文字典模板复制成 00–10 同构结构
New-Item -ItemType Directory -Path .\ferry-lamp-film\00_brief,.\ferry-lamp-film\01_story,.\ferry-lamp-film\02_script,.\ferry-lamp-film\03_storyboard,.\ferry-lamp-film\04_keyframes,.\ferry-lamp-film\05_audio,.\ferry-lamp-film\06_takes\raw,.\ferry-lamp-film\06_takes\good,.\ferry-lamp-film\07_edit,.\ferry-lamp-film\08_finish,.\ferry-lamp-film\09_delivery,.\ferry-lamp-film\10_logs -Force

Copy-Item .\templates\zh\00-project-brief.md .\ferry-lamp-film\00_brief\project-brief.md
Copy-Item .\templates\zh\01-story-beats.md .\ferry-lamp-film\01_story\story-beats.md
Copy-Item .\templates\zh\03-shotlist.csv .\ferry-lamp-film\03_storyboard\shotlist.csv
Copy-Item .\templates\zh\06-prompt-pack.md .\ferry-lamp-film\10_logs\prompt-pack.md
```

```bash
# Linux / macOS 校验哈希
sha256sum local-ai-film-pack.zip ferry-lamp-sample-kit.zip
sha256sum -c ferry-lamp-sample-kit.zip.sha256
```

## 完整示例：代入例《渡口的灯》怎么用这些资料

- 建项目：新建 `ferry-lamp-film/`，下含 `00_brief` 到 `10_logs` 共 11 个目录；把 `timeline.json` 放到工程根，作为唯一时间线。
- 04 关键帧：把 `workflows/qwen-image-2512-t2i-1280x720.json` 与 `scripts/run-comfy-workflow.mjs` 放同构目录；按 5 张板 + 10 张首帧 + 4 张 q2 重跑的任务清单出图，种子与提示词见[工位 04](/studio/keyframes/)。
- 05 声音：按 `05-audio-cue.md` 模板登记 5 句旁白（0.600 / 5.800 / 15.500 / 30.600 / 45.400 秒起）、10 个音效（2.15 / 5.80 / 10.10 / 11.40 / 15.80 / 25.55 / 26.35 / 35.20 / 36.35 / 41.45 秒起）与配乐/环境床增益。
- 06 镜头：用 `workflows/ltx25-i2v-1280x704-5s.json` 跑 24 条首轮 + S03 重跑 1 条，共 25 条；`takes-log.jsonl` 记执行耗时与峰值显存。
- 07/08/09：`render-cut.mjs` 出 14.4 秒粗剪；`mix-audio.mjs` + `qc-report.mjs` 验证 50 秒成片；最后按 `11-archive-manifest.md` 打交付包，校验和写入 `SHA256SUMS.txt`。
- 想先看真实成品：解压 `ferry-lamp-sample-kit.zip`，对照 `sample/evidence/` 六张证据图与 `qc.json` 数字。

## 验收清单

- [ ] `local-ai-film-pack.zip` 的 SHA-256 等于 `75bbd008…`，解压后文件数 85
- [ ] `ferry-lamp-sample-kit.zip` 的 SHA-256 等于 `220e297f…`，解压后文件数 77
- [ ] `templates/zh/` 与 `templates/en/` 各 12 个文件，且都是 10 镜 / 50 秒口径
- [ ] `timeline.json` 的 10 个切点是 0/5/10/…/50，5 句旁白入点是 0.6/5.8/15.5/30.6/45.4
- [ ] `workflows/models.json` 只列 V2 模型栈，非商用/研究许可模型已剔除；LTX-2.5 限额已登记，零限制新项目走 Wan 2.2 5B
- [ ] 解压目录与正在用的旧项目分开，不覆盖已有文件

## 常见失败与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
|---|---|---|---|
| 解压后模板数据与页面示例不一致（镜数或时长不对） | 浏览器下了缓存里的旧包 | 核对 zip SHA-256 是否为 `75bbd008…` | 清缓存重下 v2.2.0，检查文件数 85 |
| 哈希对不上 | 下载中断或网盘二次压缩 | 重新下载并核对 `.sha256` | 仍不对就停用该文件，别解压 |
| 样例包解压后找不到 raw take | 轻量样板包本就不含 raw take / 权重 / ComfyUI | 改下交付 zip 或按教程自己生成 | 看 `ferry-lamp-sample-kit.manifest.json` 确认 77 个文件 |
| 解压进了正在用的项目目录 | 直接覆盖同名文件 | 解压到独立目录 `studio-pack/` 再挑需要的复制 | 先核对 `media-manifest.json`，确认被覆盖文件能否恢复 |
| 中文模板在 Windows 记事本里乱码 | 编码不是 UTF-8 | 用 VS Code / Notepad++ 以 UTF-8 打开 | 确认没有用 GBK 另存覆盖 |

## 成本与耗时

| 项 | 参考值 |
|---|---|
| 站点起步资料包（zip） | 168.5 KB |
| 《渡口的灯》轻量样例包 | 31,626,359 B（30.16 MiB） |
| 交付 zip（完整工程） | 75,133,118 B（71.65 MiB） |
| 全站样例资产 + 入门包合计 | 106.41 MB |
| 花费 | 0 元 |

## 参考来源与下一步

- 参考机实跑完整记录：[参考机实跑记录](/studio/run/)
- 交付与归档说明：[工位 09 交付与归档](/studio/deliver/)
- ComfyUI 官方工作流文档：https://docs.comfy.org/
- FFmpeg loudnorm 参数说明：https://ffmpeg.org/ffmpeg-filters.html#loudnorm
- 许可与合规总表：[许可与合规](/studio/stack/licenses/)

下一步：从[00 立项](/studio/brief/)开工，或先读[样板项目](/studio/project/)。