---
title: "工位 07 剪辑：用 FFmpeg 脚本把 10 条镜头拼成 50 秒粗剪"
summary: "实战片场第 7 站：纯命令行剪辑路线。单一时间线真源 timeline.json 定好 10 镜 × 5 秒的切点（0/5/…/50），render-cut.mjs 自动把 10 条 good 镜头等比铺满 1920×1080、统一 24fps、逐镜静音并硬切成 50.000 秒粗剪 edit_v1.mp4，同时输出日志。DaVinci Resolve / Kdenlive 只作可选。"
lang: zh
slug: studio-edit
section: studio
type: studio
level: beginner
deep_minutes: 10
hero_eyebrow: "工位 07 · 剪辑"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_step: 7
studio_phase: station
studio_outputs: ["07_edit/edit_v1.mp4", "07_edit/timeline.csv", "07_edit/render-cut.log", "07_edit/edit-notes.md"]
local_stack: "Node + FFmpeg（主，脚本 render-cut.mjs）；DaVinci Resolve 免费版 / Kdenlive 可选"
hardware_tier: "A/B/C 通用（1080p24 粗剪对显卡要求不高）"
license_risk: "check"
benchmark_ref: ""
task: {"产出":"50 秒粗剪 edit_v1.mp4、render-cut.log 与 edit-notes.md","时间":"约 15 分钟","花费":"0 元","难度":"入门：会复制命令、会看日志","不适合":"边剪边调色加特效、把粗剪当终稿做的人"}
related: [ai.studio-video, ai.studio-finish, ai.studio-voice, ai.studio-storyboard]
---

## 先看结论：粗剪只解决“顺序、时长、节奏”三件事

粗剪不是“精剪”，更不是调色和加字幕。它只做一件事：**按时间线把 10 条选中的镜头按顺序接起来，看 50 秒节奏成不成立**。

- 唯一真源是 `timeline.json`：10 镜、每镜 5 秒、切点 `0/5/10/15/20/25/30/35/40/45/50`、画幅 `1920×1080`、帧率 `24 fps`；脚本读它，不读手写常量。
- 粗剪输出**无音轨**（`-an`）：声音在 05/08 工位按同一条时间线摆位，粗剪只检查画面接点。
- `render-cut.mjs` 把每条 good 镜头从 1280×704 等比放大并居中裁切到 1920×1080、固定 24fps、CRF 15，硬切 50.000 秒。

**不适合谁**：边剪边调色加转场特效、把粗剪当终稿的人。先让 10 个接点站得住，再谈锦上添花。

## 输入与前置检查

| 输入 | 从哪里来 | 没有会怎样 |
|---|---|---|
| `06_takes/good/S01.mp4 … S10.mp4` | 工位 06 | 没有 10 条定选镜头可拼 |
| `timeline.json` | 资料包 / 工程根 | 切点、画幅、帧率都没有依据 |
| `render-cut.mjs` | `assets/studio/scripts/` | 手动剪 10 段容易错帧、错总长 |
| 输出目录 | `07_edit/` | 粗剪版本与日志混在一起，无法复现 |

## 本地路线（主栏）

1. **核对 `timeline.json`**：`shots` 10 条，`cut_points_s` 应为 `[0,5,10,15,20,25,30,35,40,45,50]`；`grade` 为 `1920×1080 / 24fps`；总长 `50.000` 秒。
2. **确认 good 镜头**：`06_takes/good/` 下有 `S01.mp4 … S10.mp4` 共 10 条，文件名与镜号一致（选片脚本负责从 raw 复制成标准名）。
3. **跑脚本**：`node scripts/render-cut.mjs --timeline timeline.json --shots 06_takes/good --out 07_edit/edit_v1.mp4`，把日志写到 `07_edit/render-cut.log`。
4. **逐镜检查接点**：抽看 2.5 秒中间帧或整片播放；重点看 S04→S05（背影切过肩）、S06→S07（火柴特写切灯大亮）、S09→S10（手部交接切清晨大桥）三处跳切是否自然。
5. **把节奏记在 `edit-notes.md`**：哪几处接点成立、哪一镜想重出，别在粗剪里偷偷改时长；要改就回 `timeline.json` 并保持总长 50 秒。
6. **可选 GUI**：DaVinci Resolve 免费版 / Kdenlive 只用来“看片写笔记”，不用来替代脚本输出。

**直接跑**

```powershell
# 在 assets/studio 目录下（或把路径换成你的工程目录）
node scripts/render-cut.mjs `
  --timeline timeline.json `
  --shots 06_takes/good `
  --out 07_edit/edit_v1.mp4

# 抽 10 镜 2.5 秒中间帧核对顺序（示例：FFmpeg 抽单帧再拼联系表）
ffmpeg -y -ss 2.5 -i 07_edit/edit_v1.mp4 -frames:v 1 07_edit/check_02.5s.png
```

## 可复制提示词 / 模板

**时间线核对提示（变量：`{10 行分镜}`）**

```text
下面是一张 50 秒横屏短片的分镜表（10 行，每行 5 秒）。请检查三类问题并用表格列出：
1) 10 镜时长相加是否等于 50.00 秒，起止秒是否首尾相接；
2) 5 句旁白（0.6/5.8/15.5/30.6/45.4 秒入点）是否都落在对应镜头内；
3) 10 个音效起点是否都落在对应镜头内，且与动作点相差不超过 0.25 秒。
分镜表：{粘贴 shotlist.csv}
```

<figure class="studio-figure" data-studio-figure="station-edit">
  <img src="/assets/studio/diagrams/station-edit.svg" alt="工位 07 剪辑时间线示意：V1 轨 10 个镜头依次排列共 50 秒，每镜 5 秒；A1 旁白轨五句落在 0.6、5.8、15.5、30.6、45.4 秒，A2 音乐轨铺满全片，A3 动态环境声，A4 音效轨十个动作点，输出 edit_v1 与时间线" width="960" height="460" loading="lazy" decoding="async">
  <figcaption>图 1 · 50 秒粗剪的五条轨道：10 个 5 秒硬切 + 5 句旁白 + 10 个动作音效 <span class="media-credit">TVCN 原创图解 · CC BY-SA 4.0</span></figcaption>
</figure>

## 完整代入例：《渡口的灯》

| 镜号 | 起止 | 源镜头 | 接点 / 看点 |
|---|---|---|---|
| S01 | 0–5s | `good/S01.mp4`（t3） | 片头：黄昏渡口挂灯，镜头缓慢推近 |
| S02 | 5–10s | `good/S02.mp4`（t2） | 由远景切中景，擦灯罩侧脸 |
| S03 | 10–15s | `good/S03.mp4`（t3） | 灯焰被风吹斜、雨点溅落（无人物） |
| S04 | 15–20s | `good/S04.mp4`（t1） | 暴雨全景，老周背影望江、白浪翻涌 |
| S05 | 20–25s | `good/S05.mp4`（t1） | 背影切过肩，江心小木船船灯闪三下 |
| S06 | 25–30s | `good/S06.mp4`（t1） | 特写护火点灯，火柴与灯芯清楚 |
| S07 | 30–35s | `good/S07.mp4`（t2） | 火柴切灯大亮 + 渡船转舵（海报帧 32.4s） |
| S08 | 35–40s | `good/S08.mp4`（t2） | 灯大亮切中全景，阿海跨上码头抹雨 |
| S09 | 40–45s | `good/S09.mp4`（t2） | 特写递灯提环，老手递、年轻手握紧 |
| S10 | 45–50s | `good/S10.mp4`（t1） | 交接切清晨大远景，大桥/背影/余灯/渡船 |

- 输出：`07_edit/edit_v1.mp4` · 1920×1080 · 24 fps · 50.000 秒 · 无音轨；单次渲染 **14.4 秒**。
- 粗剪不调色、不加标题、不加字幕；这些都在 08 工位一次完成，避免“粗剪看起来好、成片对不上”的误差。

<figure class="studio-figure"><img src="/assets/studio/sample/evidence/07-edit-timeline.jpg" alt="成片 10 镜时间线抽帧 5×2 联系表，每镜 2.5 秒处" width="1936" height="444" loading="lazy" decoding="async"><figcaption>07 工位检查：成片 10 镜各取 2.5 秒中间帧（S01–S10，从左到右、从上到下），核对镜头顺序与接点。 <span class="media-credit">AI 生成 · 参考机实跑主样片</span></figcaption></figure>

## 验收清单

- [ ] `timeline.json` 的 10 镜、10 个切点、1920×1080、24fps 与分镜表一致
- [ ] `timeline.json` 里 5 句旁白与 10 个音效起点均在对应镜头内
- [ ] `06_takes/good/` 10 条齐全，命名 `S01.mp4 … S10.mp4`
- [ ] `edit_v1.mp4` 时长 50.000 秒 ±0.1 秒、1920×1080、24fps、无音轨
- [ ] 3 处关键跳切（S04→S05、S06→S07、S09→S10）看过且写进 `edit-notes.md`
- [ ] `render-cut.log` 留档，命令与耗时可复现
- [ ] 没有在粗剪里偷偷改镜头时长或加特效

## 常见失败与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
|---|---|---|---|
| 成片只有 49 秒或 51 秒 | 某条源 take 时长不是 5 秒（121 帧 = 5.04s 被切整） | 检查 `render-cut.mjs` 是否按 `duration_s` 精确截断 | 回 `timeline.json` 核对每镜 5 秒并重跑脚本 |
| 画面比例变形或上下黑边 | 源片是 1280×704，脚本仍按竖屏逻辑缩放 | 读 `timeline.grade` 的 1920×1080 做等比放大 + 居中裁切 | 核对 `ffprobe` 输出宽高与像素比 |
| 粗剪里没有声音 | 脚本默认 `-an`，这是设计如此 | 别在粗剪里补音轨 | 进 08 工位按 `timeline.json` 混音 |
| 接点处人物突然跳姿势 | 两条 take 不是同一镜选出的，或首尾帧差太多 | 检查 `good/S0X.mp4` 是否选片复制错 | 回 06 工位换一条 take 再剪 |
| 某镜黑场 / 卡住 | 源 take 损坏或时长不足 | 用 `ffprobe` 看源片时长与帧数 | 回 06 重出该镜 1 条 take |

## 成本与耗时

| 项 | 参考值 |
|---|---|
| 参考机 `render-cut.mjs` 渲染 50 秒 1080p24 | 14.4 秒 |
| 人工看接点写笔记 | 10 分钟 |
| 花费 | 0 元 |

## 参考来源与下一步

- FFmpeg 官方文档：https://ffmpeg.org/
- `ffprobe` 文档：https://ffmpeg.org/ffprobe.html
- DaVinci Resolve 官方页面（可选 GUI）：https://www.blackmagicdesign.com/products/davinciresolve
- Kdenlive 官方站点（可选 GUI）：https://kdenlive.org/

下一步：[工位 08 字幕、混音与导出](/studio/finish/)，把粗剪变成 `final.mp4`、`final.srt` 和 `qc.md`。