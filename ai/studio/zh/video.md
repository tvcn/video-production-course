---
title: "工位 06 镜头生成：10 镜 × 2–3 条 take，先合规再选片"
summary: "实战片场第 6 站：按“完全免费商用 / 宽松许可 → 质量最高 → 同质量限制更少”选视频模型。《渡口的灯》用 LTX-2.5 横屏工作流（1280×704 / 121 帧 / 24fps）首轮出 24 条 take，S03 因人物漂移重跑 1 条，共 25 条；逐镜抽帧选 10 条，淘汰原因全部留档。MiniMax H3 只做本地对照不公开，Wan 2.2 5B（Apache-2.0）做无限制兜底。"
lang: zh
slug: studio-video
section: studio
type: studio
level: intermediate
deep_minutes: 13
hero_eyebrow: "工位 06 · 镜头生成"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_step: 6
studio_phase: station
studio_outputs: ["06_takes/raw/", "06_takes/good/S01.mp4 … S10.mp4", "10_logs/shot-log.csv", "10_logs/takes-log.jsonl"]
local_stack: "ComfyUI + LTX-2.5（本片实跑）/ Wan 2.2 5B（Apache-2.0 无限制兜底）/ MiniMax H3（仅本地对照）"
hardware_tier: "A 档 24GB 跑 LTX-2.5；B 档 12–16GB 跑 Wan 2.2 5B；C 档云补位"
license_risk: "check"
benchmark_ref: ""
task: {"产出":"10 条选中镜头（good/S01–S10.mp4）+ 25 条候选 take + shot-log.csv","时间":"60–90 分钟（LTX 25 条约 26 分钟纯执行 + 选片）","花费":"0 元（本地电费忽略不计）","难度":"中级：会看日志、会抽帧选片","不适合":"想一镜一抽就过、不愿多出 take 对比的人"}
related: [ai.studio-keyframes, ai.studio-edit, ai.studio-stack-models, ai.studio-benchmarks]
---

## 先看结论：先过许可门槛，再谈质量

视频模型是整条管线最贵的一步，也是许可最容易踩坑的一步。选型顺序不能反：**第一关是许可**（完全免费商用、无使用限制优先，至少允许免费商用且限额写清）；**过门槛后质量优先**；**同质量选限制更少**。

- 本片实际用 **LTX-2.5** 横屏 i2v 工作流（1280×704、121 帧、24 fps）：年营收约低于 US$10M 可免费商用，已在台账如实登记；它带限额与“不得做直接竞争产品”条款，**不满足“完全无限制”门槛**。
- 新项目若要求零限制：优先选 **Wan 2.2 5B（Apache-2.0）** 等宽松许可模型；**MiniMax H3** 仅保留为本地对照，不公开输出、不进入成片；FLUX.1 dev、FLUX.2 klein 9B、Qwen-Image 2.1 等非商用/研究许可模型直接禁用。
- 每镜出 2–3 条 take：英雄镜（S01/S06/S07/S10）各 3 条，其余各 2 条；逐镜抽 3–5 帧看，再决定用哪条，**淘汰理由必须写下来**。

**不适合谁**：想一镜一抽就过、不愿多出 take 做对比的人；以及不看许可原文就把模型输出拿去商用的人。

## 输入与前置检查

| 输入 | 从哪里来 | 没有会怎样 |
|---|---|---|
| 10 张首帧 | `04_keyframes/final/shot_s01_final.png …` | 图生视频没有起点 |
| 10 行分镜与 take 配额 | `03_storyboard/shotlist.csv` | 不知道每镜要几条、拍什么动作 |
| 5 句旁白时长 | `05_audio/vo_1.wav …` | 镜头节奏和旁白对不上 |
| 输出目录 | `06_takes/raw/`、`06_takes/good/`、`10_logs/` | 候选与选中混在一起，返工时找不到原始 take |

## 本地路线（主栏）

1. **确认工作流与模型**：`workflows/ltx25-i2v-1280x704-5s.json`（1280×704 / 121 帧 / 24 fps）；先确认模型许可与显存（参考机峰值 23,936 MiB）。
2. **批量出首轮 24 条**：S01/S06/S07/S10 各 3 条，其余 6 镜各 2 条；每条记录 seed、`elapsed_s`、`queue_s`、`peak_vram_mib` 到 `takes-log.jsonl`。
3. **逐镜抽 3–5 帧**（0.5s / 2.5s / 4.6s 等）：先看有没有人物脸/手漂移、构图偏移、灯焰过曝；把“为什么选它/为什么弃它”写进 `shot-log.csv`。
4. **问题镜先修内容源再重跑**：S03 首轮 t1/t2 都在灯特写里凭空生出陌生老人；确认是内容源提示词仍旧、负向词没写“无人物”后，先同步提示词并加专项负向词，再只重跑 S03 一条 t3。
5. **复制选中 take**：把 10 条定选复制为 `06_takes/good/S01.mp4 … S10.mp4`，其余 raw take 全部保留不删。
6. **自检与交接**：10 条 good 总时长 50 秒、24 fps、1280×704；把选片结果写进 `take-selection.json`，进入工位 07 剪辑。

**直接跑：单条 take 标准命令**

```powershell
# 在 assets/studio 目录下，先确保 ComfyUI 已启动
node scripts/run-comfy-workflow.mjs workflows/ltx25-i2v-1280x704-5s.json `
  --image out/keyframes/v2_kf_s01_q1_00001_.png `
  --prompt "首帧定稿；镜头极缓慢推近渡口与码头尽头的煤油灯，黄昏微风轻晃灯身，河面薄雾缓慢流动，老周背影抬手把灯挂稳后放下手，动作克制自然，镜头平稳，写实电影感，16:9。" `
  --seed 20261535 --length 121 --prefix studio/v2_s01_take3 --out out/takes

# 无限制兜底（新项目零限制门槛时）：换成 Wan 2.2 5B 工作流
# node scripts/run-comfy-workflow.mjs workflows/wan22-ti2v-5b-i2v-720p-5s.json --image <首帧> --prompt "<镜头提示词>" --seed <seed> --out out/takes
```

## 可复制提示词 / 模板

```text
[镜头视频提示词模板]
首帧定稿；{运镜：固定 / 极缓慢推近 / 缓慢横移 / 缓慢拉远}；{主体动作，一镜只做一件事}；
{环境微动：雨丝 / 风 / 薄雾 / 灯火}；{画面限制：仅一盏灯 / 无人物入画 / 背影不露脸}；
镜头平稳，写实电影感，16:9。
```

```text
[负向词 · 通用]
可读文字，字幕，水印，Logo，人物脸变形，五官漂移，多余手指，手部畸形，雨丝静止，画面闪烁，跳切，镜头抖动，卡通，过曝。
```

```text
[S03 专项负向词 · 防止凭空生成陌生人]
人物，人影，人脸，老人，男人，头巾，披肩，手，手指，眼镜，胡须，多余灯，可读文字，字幕，水印，Logo，卡通，过曝，画面闪烁，镜头抖动。
```

<figure class="studio-figure" data-studio-figure="station-video">
  <img src="/assets/studio/diagrams/station-video.svg" alt="工位 06 镜头生成流程：10 张首帧进 LTX-2.5 横屏工作流，每镜出 2–3 条 take，逐镜抽帧选 10 条进入剪辑，H3 仅本地对照、Wan 2.2 兜底" width="960" height="420" loading="lazy" decoding="async">
  <figcaption>图 1 · 先合规、再多 take、再抽帧选片：25 条 raw take 里只取 10 条 <span class="media-credit">TVCN 原创图解 · CC BY-SA 4.0</span></figcaption>
</figure>

## 完整代入例：《渡口的灯》

| 项目 | 实测 / 记录 |
|---|---|
| 模型与工作流 | LTX-2.5 图生视频 · `ltx25-i2v-1280x704-5s.json` · 1280×704 · 24 fps · 121 帧 = 5.04 秒 → 硬切到 5.000 秒 |
| take 数量 | 首轮 24 条（S01/S06/S07/S10 各 3，其余各 2）+ S03 重跑 1 条 = **25 条**，`takes-log.jsonl` 25/25 成功 |
| 耗时与显存 | 单条执行 58.4–78.2 秒；25 条合计 1,566.1 秒（约 26.1 分钟）；执行峰值 23,936 MiB；共享队列等待 21,893.1 秒单列 |
| 终选 10 条 | S01 t3、S02 t2、S03 t3、S04 t1、S05 t1、S06 t1、S07 t2、S08 t2、S09 t2、S10 t1 |
| 其他模型 | MiniMax H3 仅本地同题对照，不公开输出、不入成片；Wan 2.2 5B（Apache-2.0）为无限制兜底，本片未启用 |

**逐镜选片理由（摘自已写入的 `take-selection.json`）**

| 镜号 | 定选 | 为什么选它 | 弃用 take 的主要原因 |
|---|---|---|---|
| S01 | t3 | 缓慢推近 + 转向镜头最稳，挂灯背影动作自然 | t2 结尾正面胡须偏重、外套敞开 |
| S02 | t2 | 与 t1 同质，擦灯布与抓握略稳 | t1 略逊 |
| S03 | t3 | 重跑后全程仅木桩马灯，风斜火苗、火星雨点、无人物入画 | t1/t2 凭空生成戴头巾/披肩陌生老人（身份漂移） |
| S04 | t1 | 背影居中、白浪清楚、仅一盏灯 | t2 毛巾飞起但人偏侧 |
| S05 | t1 | 回眸侧脸受船灯暖光更立体，全程背影不露脸 | t2 结尾船灯被脸挡住 |
| S06 | t1 | 双手护火、火柴凑近灯芯，火苗重燃清楚 | t2 手垂下、t3 火柴偏低 |
| S07 | t2 | 灯左船右，推近后马灯仍在画左 | 其他 take 构图偏移 |
| S08 | t2 | 阿海跨上码头 + 抬手抹雨，人脸稳定 | t1 中段眼口扭曲 |
| S09 | t2 | 老手把提环递到张开的年轻手掌，末段握紧 | t1 全程各捏一端，无递送 |
| S10 | t1 | 晨雾斜拉桥 + 两人背影 + 余灯 + 渡船驶过 | t2 船体偏大、t3 无船 |

**踩坑与修复**：共享 GPU 队列被其他项目长任务穿插，单条开跑前可能等数分钟；`batch-run.mjs` 把 `elapsed_s` 记为 execution_start→execution_success 的真实执行耗时，`queue_s` 单列，不混写成“生成很快”。5 秒 hard cut 仍是节奏限制，不把 LTX 的 121 帧当 1080p 原生画质。

<figure class="studio-figure"><img src="/assets/studio/sample/evidence/06-takes-mid.jpg" alt="LTX-2.5 全部 25 条 take 的 2.6 秒中间帧联系表，按镜头与 take 顺序排列，含 S03 无人物重跑与失败版本" width="1940" height="1116" loading="lazy" decoding="async"><figcaption>06 工位产物：25 条 LTX-2.5 take 的 2.6 秒中间帧，包含未选中的版本与 S03 失败 take。 <span class="media-credit">AI 生成 · 参考机实跑主样片</span></figcaption></figure>

## 验收清单

- [ ] `takes-log.jsonl` 每条都有模型、seed、耗时、排队、峰值显存与状态
- [ ] 首轮 24 条配额与分镜表一致（3/2/2/2/2/3/3/2/2/3）；S03 重跑单独有 1 条记录
- [ ] 每镜至少抽看 3 帧，选片理由与淘汰原因写进 `shot-log.csv` / `take-selection.json`
- [ ] `06_takes/good/S01.mp4 … S10.mp4` 10 条齐全，命名与镜号一致
- [ ] 人物脸/手无漂移、灯焰不过曝、S03 无人物入画
- [ ] 25 条 raw take 全部保留可追溯，不删除失败版本
- [ ] 视频模型许可已登记；非商用/研究许可模型未进管线；H3 输出未公开、未入成片

## 常见失败与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
|---|---|---|---|
| 不该有人的镜头长出陌生老人 | 提示词写“特写”但没说无人物，且负向词没加人物专项 | 把内容源同步成“仅木桩马灯、无人物” | 加专项负向词，只重跑这一镜 1 条 take |
| 人脸像两个人 / 眼口扭曲 | 首帧人物不稳或某条 take 抽卡失败 | 回 04 换更稳的首帧（背影/侧脸） | 该镜多出 1 条 take 再选 |
| 5 秒里动作像赶火车 | 一镜塞了两个动作 | 回分镜把次要动作删掉 | 重写视频提示词，只保留一个主动作 |
| 单条等很久，以为生成慢 | 把共享队列等待算进执行耗时 | 日志分开记 `queue_s` 与 `elapsed_s` | 排任务时避开长任务高峰 |
| 想用非商用模型出更好的镜头 | 只看画质不看许可 | 查模型卡原文，非商用/研究许可直接排除 | 改用 Apache-2.0 的 Wan 2.2 或符合门槛的模型 |

## 成本与耗时

| 项 | 参考值 |
|---|---|
| LTX-2.5 首轮 24 条 + S03 重跑 1 条 | 1,566.1 秒（约 26.1 分钟）纯执行 |
| 单条执行 | 58.4–78.2 秒 |
| 共享队列等待（另计） | 21,893.1 秒 |
| 显存峰值 | 23,936 MiB |
| 选片人工 | 约 30–40 分钟（未单独计时） |

## 参考来源与下一步

- Wan 2.2 官方仓库（Apache-2.0，无限制兜底）：https://github.com/Wan-Video/Wan2.2
- ComfyUI 官方文档：https://docs.comfy.org/
- ComfyUI 官方仓库：https://github.com/comfyanonymous/ComfyUI

下一步：[工位 07 剪辑](/studio/edit/)，把 10 条 good 镜头按 50 秒时间线硬切拼成粗剪。