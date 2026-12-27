---
title: "实战片场 Studio：本地 AI 出片工作流总入口（50 秒横屏主样片《渡口的灯》）"
summary: "实战片场 Studio 是 AI 做视频的第三套内容：固定项目《渡口的灯》、10 个工位、本地部署本地出片。覆盖系统与显存选择、Ollama 与 ComfyUI 安装、Qwen-Image 2512 横屏关键帧、LTX-2.5 横屏视频、Qwen3-TTS 与 ACE-Step 声音、FFmpeg 剪辑导出与许可台账；含 2026-12-27 参考机 10 站实跑记录、50 秒横屏主样片《渡口的灯》与可下载样例包。"
lang: zh
slug: studio
section: studio
type: studio
level: beginner
deep_minutes: 12
hero_eyebrow: "实战片场 · STUDIO"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_phase: hub
hardware_tier: "A/B/C"
license_risk: "check"
task: {"产出":"《渡口的灯》50 秒横屏成片 + 6 件交付包 + 许可台账","时间":"6–10 小时（首次装环境另算 1–2 小时）","花费":"纯本地 0 元；云补位可选，上限 50 元","难度":"入门到进阶：会复制命令、会看表格即可","不适合":"只想一键出片、不记录耗时与许可的人"}
related: [ai.studio-project, ai.studio-choose, ai.studio-stack-install, ai.studio-benchmarks]
---

## 先看结论：用一条 50 秒的横屏片子，把本地 AI 出片整个流程走通

实战片场 Studio 是 AI 做视频的第三套内容，和「基础知识」「系统课程」分工不同：这里只做一件事——跟着固定样板项目《渡口的灯》，从 00 立项走到 09 交付。每个工位都有明确的输入、输出、工具、参数和验收清单，**过门再走下一步**。

- **主样片就是教材**：全站 10 个工位、模板、图解、样例包和测试统一用《渡口的灯》**50.000 秒 / 1920×1080 / 24fps / 10 镜 × 5 秒 / 5 句旁白 / 零对白**，不再混用任何旧教学例。
- **本地优先**：能本地做完全部分工的，全部给本地方案（Ollama、ComfyUI、FFmpeg + 开源权重）；云端只在显卡不够或某个模型确实需要时补位，一屏讲清，不抢主线。
- **许可先过门槛**：新项目只选**完全免费商用、无使用限制**的模型（优先 Apache-2.0 / MIT），非商用或研究许可（FLUX.1 dev、FLUX.2 klein 9B、Qwen-Image 2.1 等）禁用；《渡口的灯》成片用的 LTX-2.5 属“年营收约 <US$10M 限额免费商用”，已如实登记，要求零限制的换 Wan 2.2 5B（Apache-2.0）兜底。
- **不编数字**：参考机（RTX 5090 Laptop 24GB）2026-12-27 跑完 10 站；GPU 纯执行合计 1,744.2 秒（约 29.1 分钟），成片实测 −14.23 LUFS / TP −1.29 dBTP / LRA 6.40，QC 7/7，ASR 回核 5 句旁白全部出现。

**不适合谁**：只想一键出片、不记录耗时与许可的人；想直接做 3 分钟多角色剧情片的人，先用这条 50 秒走通再扩。

<!--STUDIO:progress-->

## 10 个工位总览

| 工位 | 做什么 | 工具 / 模型（本片实跑） | 产物 | 参考机实测 |
|---|---|---|---|---|
| 00 [立项](/studio/brief/) | 一句话、三张纸、规格与许可门槛 | 人工 + 模板 | `00_brief/project-brief.md` | 30 分钟 |
| 01 [故事](/studio/story/) | 三幕十拍、5 句旁白、阻力与交接 | Qwen2.5 仅备选；主样片人工定稿未调 LLM | `01_story/story-beats.md` | 30 分钟 |
| 02 [剧本](/studio/script/) | 三场分镜、旁白表、提示词初稿 | 文本模板 | `02_script/script.md` | 20 分钟 |
| 03 [分镜](/studio/storyboard/) | 10 镜 × 5 秒、10 个切点、take 配额 | `timeline.json` 单一真源 | `03_storyboard/shotlist.csv` | 20 分钟 |
| 04 [定妆与关键帧](/studio/keyframes/) | 5 张板 + 10 张首帧（S03/S04/S05/S10 二选一重出） | ComfyUI + Qwen-Image 2512（Apache-2.0） | `04_keyframes/final/` 10 张 | 19 任务 · 执行 157.8 秒 · 峰值 23,678 MiB |
| 05 [声音](/studio/voice/) | 5 句旁白、50 秒配乐、动态环境、10 个音效 | Qwen3-TTS 0.6B CustomVoice（CPU）+ ACE-Step 1.5 turbo + numpy/scipy 自制 + faster-whisper | `05_audio/` 分轨 | TTS 15 条 245.9 秒 · BGM 2 条 20.3 秒 |
| 06 [镜头生成](/studio/video/) | 10 镜 × 2–3 条 take，逐镜抽帧选优 | ComfyUI + LTX-2.5（限额免费商用）；Wan 2.2 5B 兜底；H3 仅本地对照 | `06_takes/good/S01–S10.mp4` | 25 条 take · 1,566.1 秒 · 峰值 23,936 MiB |
| 07 [剪辑](/studio/edit/) | 10 条 good 按切点硬切 50 秒粗剪 | Node + FFmpeg `render-cut.mjs` | `07_edit/edit_v1.mp4` | 14.4 秒 |
| 08 [字幕 / 混音 / 导出](/studio/finish/) | 5 条字幕、两遍 loudnorm、调色标题、QC 7 项 | FFmpeg + LXGW WenKai（OFL 1.1） | `final.mp4`、`final.srt`、`qc.md` | 混音 0.45 秒 + 终版编码 22.09 秒 |
| 09 [交付与归档](/studio/deliver/) | 6 件交付物、SHA-256 清单、许可台账 | PowerShell / sha256sum | `09_delivery/ferry-lamp-delivery-20261227.zip` | 75,133,118 B |

<figure class="studio-figure" data-studio-figure="studio-map">
  <img src="/assets/studio/diagrams/studio-map.svg" alt="实战片场 Studio 十站路线图：从 00 立项、01 故事、02 剧本、03 分镜，到 04 关键帧、05 声音、06 镜头生成、07 剪辑、08 导出和 09 交付，主样片《渡口的灯》贯穿全程" width="960" height="480" loading="lazy" decoding="async">
  <figcaption>图 1 · 10 个工位一条线：从三张纸到 50 秒横屏成片与交付包 <span class="media-credit">TVCN 原创图解 · CC BY-SA 4.0</span></figcaption>
</figure>

## 完整代入例：《渡口的灯》

- **一句话**：大桥通车前夜，摆渡人老周最后一次在渡口点灯；暴雨中他等到赶来接灯的年轻人阿海，把灯交到他手里。
- **规格**：16:9 横屏 · 1920×1080 · 24fps · 50.000 秒 · 10 镜 × 5 秒 · 5 句旁白 · 零对白。
- **三幕**：守（0–20s：S01–S04）→ 灯（20–40s：S05–S08）→ 交（40–50s：S09–S10）。
- **角色**：老周（约 60 岁，灰白短发，深藏青粗布外套，脖搭灰白毛巾）；阿海（约 22 岁，短黑发，深橄榄绿旧雨披，深灰粗布衣）。

| 工位 | 产物 | 核心耗时 |
|---|---|---|
| 00 立项 | 三张纸 + 规格 + 许可门槛 | 人工约 30 分钟 |
| 01 故事 | 三幕十拍 + 5 句旁白 | 人工约 30 分钟（主样片未调用 LLM） |
| 02 剧本 | 三场（黄昏渡口 / 暴雨夜 / 清晨） | 人工约 20 分钟 |
| 03 分镜 | 10 行 shotlist，首轮 24 条 + S03 重跑 1 条 take 配额 | 约 20 分钟 |
| 04 关键帧 | 19 个 Qwen-Image 2512 任务（5 板 + 10 首帧 + 4 重跑） | 执行 157.8 秒 · 排队 21,993.8 秒 · 峰值 23,678 MiB |
| 05 声音 | Qwen3-TTS 15 条 + ACE-Step 2 条 + 10 音效 + 动态环境床 | TTS 245.9 秒 + BGM 20.3 秒 + ASR 27.3 秒 |
| 06 镜头 | LTX-2.5 25 条 take（首轮 24 + S03 重跑 1） | 执行 1,566.1 秒 · 排队 21,893.1 秒 · 峰值 23,936 MiB |
| 07 剪辑 | 10 镜硬切 50.000 秒粗剪 | 14.4 秒 |
| 08 导出 | final.mp4 / final.srt / qc.md / 封面海报 | 混音 0.45 秒 + 终版编码 22.09 秒 + QC 2.01 秒 |
| 09 交付 | 75,133,118 B 交付 zip + SHA-256 + 许可台账 | 约 20 分钟 |

**成片实测**：`final.mp4` 72,282,965 B · H.264 High L4.2 11,365 kbps · AAC 48kHz stereo 194 kbps · 实测 **−14.23 LUFS / TP −1.29 dBTP / LRA 6.40**；QC **7/7** 通过。逐站命令、日志、踩坑与下载见[参考机实跑记录](/studio/run/)。

<figure class="studio-figure"><img src="/assets/studio/sample/evidence/08-final-poster.jpg" alt="《渡口的灯》成片 32.4 秒海报帧：暴雨夜渡口亮着暖黄煤油灯，老周背影站在码头，远处江心一艘小船朝灯驶来" width="1280" height="720" loading="lazy" decoding="async"><figcaption>《渡口的灯》成片 32.4 秒海报帧（AI 生成 · 参考机实跑主样片） <span class="media-credit">AI 生成</span></figcaption></figure>

## 三条使用规则

1. **先选档位再开工**：24GB 显存取 A 档；12–16GB 走 B 档（图像可用 Qwen-Image 2512 或量化图，视频用 Wan 2.2 5B）；没有独显走 C 档云补位。见[10 分钟选你的本地 AI 栈](/studio/choose/)与[硬件档位与显存预算](/studio/stack/hardware/)。
2. **先装基础再下模型**：驱动 → FFmpeg →（可选 Ollama）→ ComfyUI → 图像模型 → 视频模型 → 声音与 ASR → 脚本联调；图像用 Qwen-Image 2512（Apache-2.0）主线，视频本片用 LTX-2.5，零限制新项目换 Wan 2.2 5B。见[本地安装](/studio/stack/install/)。
3. **模型与许可先查后下**：完全免费商用无限制优先（Apache-2.0 / MIT / CC0），限额免费商用需登记，非商用/研究许可直接排除。见[本地模型与量化矩阵](/studio/stack/models/)与[许可与合规](/studio/stack/licenses/)。

## 验收清单

- [ ] 能在 10 站里找到当前工位的输入、输出与下一步
- [ ] 已选定 A/B/C 档位，显存与磁盘对得上
- [ ] 主样片规格明确：50 秒 / 1920×1080 / 24fps / 10 镜 / 5 句旁白
- [ ] 选用的模型已过许可门槛（非商用/研究许可未进管线）
- [ ] 打开[参考机实跑记录](/studio/run/)能看到成片、QC 数字与样例包

## 常见失败与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
|---|---|---|---|
| 不知道从哪一页开始 | 直接跳进工位 04 或 06 | 先读[样板项目](/studio/project/)与[立项](/studio/brief/) | 按 00→09 顺序过门 |
| 模型下了发现许可不能用 | 只看画质不看模型卡 | 查[许可与合规](/studio/stack/licenses/) | 换 Apache-2.0 或限额内可商用模型 |
| 24GB 显存跑视频显存不足 | 图像与视频模型同时驻留 | 关掉 ComfyUI 里闲置的图像工作流 | 以 `nvidia-smi` 实测峰值为准，留 1–2GB 余量 |
| 成片和页面示例对不上 | 打开了旧模板或旧包 | 用[资料包下载](/studio/downloads/)的新包 | 清掉浏览器缓存并重开项目 |

## 成本与耗时

| 项 | 参考值 |
|---|---|
| 唯一称得上的花费 | 纯本地 0 元（云补位可选，上限 50 元） |
| GPU 纯执行合计 | 1,744.2 秒 ≈ 29.1 分钟（关键帧 157.8 + BGM 20.3 + LTX 1,566.1） |
| 共享 GPU 排队（另计） | 731.4 分钟（关键帧 366.6 + LTX 364.9） |
| 成片 | 50.000 秒 · 1920×1080 · 24fps · −14.23 LUFS |
| 首次装环境 + 人工操练 | 1–2 小时 + 6–10 小时（走通全部工位） |

## 参考来源与下一步

- LTX-2.5 官方项目：https://github.com/Lightricks/LTX-Video
- Qwen-Image 官方仓库：https://github.com/QwenLM/Qwen-Image
- ACE-Step 官方仓库：https://github.com/ace-step/ACE-Step
- Qwen3-TTS 官方仓库：https://github.com/QwenLM/Qwen3-TTS

下一步：[看样板项目](/studio/project/) 建立整体印象，再按顺序从[00 立项](/studio/brief/)开工。