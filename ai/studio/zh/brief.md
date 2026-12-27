---
title: "工位 00 立项：30 分钟把 Brief、硬件与授权钉死"
summary: "实战片场第 0 站：用一页 Brief 固定交付规格、范围红线、验收口径与预算，用只读自检脚本拿到硬件读数，用 license-ledger.csv 先登记软件、权重与声音。2026-12-27 主样片《渡口的灯》就是从这里立项：50 秒横屏、10 镜 × 5 秒、2 个角色、1 盏煤油灯；先把三张纸写清，后面 9 个工位少一半返工。"
lang: zh
slug: studio-brief
section: studio
type: studio
level: beginner
deep_minutes: 8
hero_eyebrow: "工位 00 · 立项"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_step: 0
studio_phase: station
studio_outputs: ["01_brief/project-brief.md", "00_brief/hardware-log.md", "09_deliver/license-ledger.csv"]
local_stack: "只读自检脚本 + 文本编辑器 + Ollama（可选，用来挑 Brief 矛盾）"
hardware_tier: "A/B/C"
license_risk: "check"
benchmark_ref: ""
task: {"产出":"project-brief.md、hardware-log.md、license-ledger.csv 初版","时间":"30 分钟","花费":"0 元","难度":"入门","不适合":"不想写清交付规格、想边做边改的人"}
related: [ai.studio-project, ai.studio-choose, ai.studio-stack-licenses, ai.studio-story]
---

## 先看结论：立项只干三件事

把**交付规格**（多长、什么画幅、交哪些文件）、**范围红线**（几个角色、几个场景、不做什么）和**授权与预算**（是否商用、钱花在哪、每个软件与权重的许可）写成三张纸，再进入 01 故事。

- 这三张纸是后面 9 个工位的“合同”：镜头数、时长、验收标准都从这里抄。
- 别把立项写成创意作文。**没写进 Brief 的东西，默认不做**；没登记的软件和权重，默认不用。
- 本站主样片《渡口的灯》的 Brief 只有 6 行核心数字：**16:9 横屏、1920×1080、24fps、50 秒、10 镜 × 5 秒、5 句旁白、零对白**。

**不适合谁**：打算“先做出来再说”、不接受任何范围约束的人。没有红线的项目，镜头数和返工都会失控。

## 输入与前置检查

| 输入 | 从哪里来 | 没有会怎样 |
|---|---|---|
| 交付规格草稿 | 客户 Brief 或自己的一句话 | 无法判断 10 镜是否够用、要不要拆成三幕 |
| 是否商用 | 甲方用途或自己的发布计划 | 许可台账无法定级，模型能不能用说不清 |
| 硬件读数 | [自检脚本](/assets/studio/scripts/check-local-ai.ps1) 或手动命令 | 模型选型只能靠猜，显存不够会在 04/06 崩 |
| 目标平台 | 发布渠道 | 画幅、时长、码率没有依据 |
| 模板 | [下载页](/studio/downloads/)：`00-project-brief.md`、`10-license-ledger.csv` | 格式不统一，后面不好对照 |

## 本地路线（主栏）

1. **建目录**：按[样板项目](/studio/project/)的 00–10 结构建好 `ferry-lamp-film/`，把 `00-project-brief.md` 复制成 `01_brief/project-brief.md`。
2. **跑只读自检**：Windows 运行 `powershell -ExecutionPolicy Bypass -File .\check-local-ai.ps1`，macOS / Linux 运行 `bash ./check-local-ai.sh`；把输出原样贴进 `00_brief/hardware-log.md`。
3. **填交付规格与红线**：画幅 16:9、1920×1080、24fps、50 秒、10 镜 × 5 秒；2 个角色（老周、阿海）、2 个场景板（黄昏渡口 / 暴雨渡口）、1 个核心道具（黄铜煤油防风灯）；明确“不做口型、不做可读文字、不做多人调度”。
4. **先过模型许可门槛**：新项目只选**完全免费商用、无使用限制、优先 Apache-2.0 / MIT 等宽松许可**的本地模型；FLUX.1 dev、FLUX.2 klein 9B、Qwen-Image 2.1 等非商用或研究许可模型直接禁用。主样片实际用了 Qwen-Image 2512、Qwen3-TTS、ACE-Step 1.5（均 Apache-2.0）与 faster-whisper（MIT）；视频 LTX-2.5 属“年营收限额内免费商用”，已在台账如实登记，若项目要求零限制，改用 Wan 2.2（Apache-2.0）兜底。
5. **建许可台账**：复制 `10-license-ledger.csv` 到 `09_deliver/`，先登记 3 类：软件（Ollama / ComfyUI / FFmpeg）、权重（图像、视频、声音各 1 项）、声音与字体（是否用旁白、音色授权、字幕字体许可）。
6. **让本地 LLM 挑矛盾**（可选）并锁版：只让 Qwen2.5 找“互相冲突或缺失的条目”，不许它改规格；在 Brief 末尾记下日期与版本号。

| 参数 | 《渡口的灯》取值 | 说明 |
|---|---|---|
| 成片时长 | 50 秒（±1 秒） | 10 镜，每镜固定 5 秒，硬切 |
| 画幅 / 帧率 | 16:9 / 1920×1080 / 24 fps CFR | 与工位 08 导出一致 |
| 镜头与旁白 | 10 镜 / 5 句旁白 / 零对白 | 三幕：守 0–20s、灯 20–40s、交 40–50s |
| 云补位上限 | 0 元（全本地） | 写进 Brief，超支要回到这里改 |

产物命名：`01_brief/project-brief.md`、`00_brief/hardware-log.md`、`09_deliver/license-ledger.csv`。

<figure class="studio-figure" data-studio-figure="station-brief">
  <img src="/assets/studio/diagrams/station-brief.svg" alt="工位 00 立项的三道门：交付规格、范围红线、授权与预算；三张纸齐全后进入工位 01 故事" width="960" height="380" loading="lazy" decoding="async">
  <figcaption>图 1 · 立项的三道门：三张纸齐了才进 01 <span class="media-credit">TVCN 原创图解 · CC BY-SA 4.0</span></figcaption>
</figure>

## 可复制提示词 / 模板

**提示词 A · 让本地 LLM 挑 Brief 的矛盾（变量：`{Brief}`）**

```text
你是短片制片助理。下面是一份 {片名} 的项目 Brief。
只做三件事，不要重写 Brief：
1) 列出互相冲突的条目（例如时长与镜头数对不上）；
2) 列出缺失的验收标准（最多 3 条）；
3) 用“条目 + 问题 + 建议改法”的表格回答，不超过 150 字。
Brief：{粘贴 project-brief.md}
```

**提示词 B · 把一句话拆成 Brief 草稿（变量：`{客户原话}`、`{平台}`）**

```text
把下面这句话拆成一页项目 Brief 草稿，包含：交付规格（画幅、时长、镜头数）、
必须出现的 3 个元素、明确不做的 3 件事、验收口径 5 条。
平台：{平台}；客户原话：{客户原话}。不确定的地方写“待确认”，不要编造。
```

**反面示例（不要这样问）**

```text
“帮我写一个超酷的 AI 短片方案，预算随便，时长随意。”
```

这种问法拿回来的是一篇作文，不是可验收的 Brief：没有画幅、没有镜头数、没有红线。

## 完整代入例：《渡口的灯》

- **一句话**：明早大桥通车、渡口就要撤了；老渡工老周在最后一个暴雨夜点亮煤油灯，等回最后一条船，把灯交到年轻船夫阿海手里。
- **交付规格**：16:9 横屏、1920×1080、24 fps、50 秒、10 镜 × 5 秒、H.264 MP4，交付六件套 + 清单。
- **红线**：2 角色（老周约 60 岁、阿海约 22 岁）、2 个渡口场景板、1 盏黄铜煤油防风灯；零对白、无口型、无可读文字、无现代建筑穿帮。
- **旁白**：5 句，分别落在 S01 / S02 / S04 / S07 / S10，给画面留呼吸。
- **自检读数（参考机，2026-12-27）**：Ultra 9 275HX、63.4 GB RAM、RTX 5090 Laptop 24,463 MiB、FFmpeg 9.0.1、ComfyUI 0.50.0、Node v26.8.1；Ollama 未装，本轮故事由人工与既有素材直接定稿，不写“LLM 实跑”。
- **台账初版**：Qwen-Image 2512（Apache-2.0）、Qwen3-TTS 0.6B CustomVoice（Apache-2.0）、ACE-Step 1.5 turbo（Apache-2.0）、faster-whisper small（MIT）、LXGW WenKai Medium（OFL 1.1）；LTX-2.5（年营收限额内免费商用）、MiniMax H3（仅本地对照，不入成片、不公开）。
- **耗时**：立项准备未单独计时；产出 3 个文件。

## 验收清单

- [ ] `project-brief.md` 写清了画幅、分辨率、帧率、时长、镜头数（10 镜 × 5 秒）与 6 件交付物
- [ ] 红线里写明了角色数（2）、场景板数（2）、道具数（1）和“不做”的 3 件事
- [ ] `hardware-log.md` 有系统、CPU、内存、显卡、显存、磁盘、工具版本七项
- [ ] Brief 里写明了是否商用，并决定许可台账的口径
- [ ] 模型门槛写明“完全免费商用、无使用限制、优先 Apache-2.0 / MIT”，并列出禁用名单
- [ ] `license-ledger.csv` 至少有 3 行（软件、权重、声音）
- [ ] 云补位预算写了具体数字（《渡口的灯》为 0 元）
- [ ] 验收口径至少 5 条，且每条都能用“是 / 否”判断
- [ ] Brief 末尾有版本号与日期，变更记录表已建好

## 常见失败与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
|---|---|---|---|
| 做到第 6 镜发现时长超了 10 秒 | Brief 没写“总时长 ±1 秒” | 回 Brief 补时长硬指标 | 按分镜表压缩单镜时长，而不是加镜头 |
| 选了非商用模型，成片不能公开 | 只看画质、没先过许可门槛 | 回 Brief 写死“只允许完全免费商用宽松许可”，查模型卡原文 | 换成 Apache-2.0 / MIT 同类模型并重跑受影响工位 |
| 自检脚本被系统拦住不让跑 | PowerShell 执行策略限制 | 用 `-ExecutionPolicy Bypass` 参数运行 | 仍不行就手动跑 `nvidia-smi` 与 `ffmpeg -version` |
| 台账只有软件，忘了声音与字体 | 不知道“声音、字体也算一项” | 补一行“旁白音色”“字幕字体”和授权方式 | 查平台对 AI 配音的标注要求 |
| 客户中途加需求，工期失控 | 没有变更记录和“默认不做”条款 | 把新需求写进变更记录并评估工时 | 超出红线就重新报价或砍镜头 |

## 成本与耗时

| 项 | 参考值 |
|---|---|
| 填 Brief | 10 分钟 |
| 跑只读自检并粘贴日志 | 5 分钟 |
| 建许可台账初版 | 10 分钟 |
| 让本地 LLM 挑矛盾（可选） | 2–3 分钟、约 0.2GB 显存占用 |
| 《渡口的灯》制作前准备 | 未单独计时（并入各工位） |

## 参考来源与下一步

- 本页面用到的许可原文：https://github.com/comfyanonymous/ComfyUI/blob/master/LICENSE
- FFmpeg 官方许可说明（LGPL / GPL 与可选组件）：https://ffmpeg.org/legal.html
- Qwen-Image 官方仓库（Apache-2.0）：https://github.com/QwenLM/Qwen-Image

下一步：[工位 01 故事](/studio/story/)，把 Brief 里的 50 秒拆成十拍、写 5 句旁白。