---
title: "许可与合规：模型、字体、音乐、音效四本台账怎么记"
summary: "本地 AI 出片的许可与合规操作页：先过“完全免费商用、无使用限制优先”硬门槛，再按四类分级（无限制 / 限额 / 地域排除 / 非商用）。逐条写清 LTX-2.5 约年营收 <US$10M 免费商用且不得直接竞争、MiniMax H3 仅本地对照不入成片、FLUX.1 dev / FLUX.2 klein 9B / Qwen-Image 2.1 等非商用或研究许可禁用；附《渡口的灯》逐项台账、可直接填写的 license-ledger.csv 模板与发布前复核清单。"
lang: zh
slug: studio-stack-licenses
section: studio
type: studio
level: intermediate
deep_minutes: 11
hero_eyebrow: "本地栈 · LICENSES"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-03-27'
source_kind: sourced
studio_phase: stack
hardware_tier: "A/B/C"
license_risk: "check"
task: {"产出":"一份填好的 license-ledger.csv：每个软件、权重、素材、声音都有许可名称、证据文件与风险等级","时间":"首次建台账 30 分钟；之后每加一项 2 分钟","花费":"0 元","难度":"中级：要会读 LICENSE 原文与模型卡","不适合":"想跳过这一步直接商用发布的人"}
related: [ai.studio-stack-models, ai.studio-deliver, ai.studio-downloads, ai.studio-stack-install]
---

## 先看结论：先过免费商用门槛，再看限制类型

许可不是交付前补的一张表，而是**下载模型前就要过的第一关**。顺序固定：完全免费商用、无使用限制 → 过门槛后质量优先 → 同质量选限制更少。能免费商用但限额/限地域的，只在明确接受时使用并逐条登记；非商用/研究许可直接排除。

- **首选（① 无限制）**：Apache-2.0 / MIT / CC0——保留版权与许可声明即可，无营收、地域、署名门槛。
- **次选（② 限额 / ③ 地域排除）**：LTX-2.5（约年营收 <US$10M 免费商用、不得直接竞争；《渡口的灯》已如实登记）、MiniMax H3（仅本地对照，不公开输出、不入成片）。
- **禁用（④ 非商用 / 研究许可）**：FLUX.1 dev、FLUX.2 klein 9B、Qwen-Image 2.1、F5-TTS / ChatTTS、MusicGen；商用项目不用，已生成的替换重做。
- **另一个坑是声音和字体**：只用明确授权的合成音色或本人录音；字幕字体用开源 OFL 字体（本片 LXGW WenKai Medium，OFL 1.1），不用版权不明的商业字体。

<figure class="studio-figure" data-studio-figure="license-flow">
  <img src="/assets/studio/diagrams/license-flow.svg" alt="许可四步判定流程：能不能免费商用，是否无营收地域门槛，是否可接受限额条款，非商用或研究许可直接禁用；通过后登记到 license-ledger.csv" width="960" height="420" loading="lazy" decoding="async">
  <figcaption>图 1 · 许可判定四步：先排除非商用，再区分无限制与限额 <span class="media-credit">TVCN 原创图解 · CC BY-SA 4.0</span>
</figure>

## 四类许可分级

| 分级 | 判定 | 典型许可 / 模型 | 商用口径 |
|---|---|---|---|
| ① 无限制 | Apache-2.0 / MIT / CC0，无营收、地域、署名门槛 | Qwen-Image 2512、Wan 2.2、Qwen3-TTS、ACE-Step 1.5、Qwen2.5、faster-whisper、numpy/scipy 自制 | 保留版权与许可声明即可，优先选 |
| ② 限额免费商用 | 免费但带年营收/规模门槛或竞争限制 | LTX-2.5（约年营收 <US$10M；不得做直接竞争产品） | 登记主体营收判断依据、许可链接、核验日期；超限需付费 |
| ③ 地域 / 署名 / 披露 | 排除部分地域，或要求界面署名、AI 披露 | MiniMax H3（排除欧盟/英/韩/美等，带 $20M 与披露条件——以官方最新条款为准） | 本片不公开输出、不入成片；如需公开须逐条核对 |
| ④ 非商用 / 研究许可 | 只能学习、研究或非商用 | FLUX.1 dev、FLUX.2 klein 9B、Qwen-Image 2.1、F5-TTS、ChatTTS、MusicGen | 商用项目直接不用；已生成的替换重做 |

**容易混淆的两点**：FLUX.2 klein 4B 与 9B 不是一个许可（4B 是 Apache-2.0，9B 是 FLUX NCL 非商用），但《渡口的灯》完全不用它；H3 不是“免费无限制”，即使本地跑也不能把输出公开商用。

## 《渡口的灯》逐项许可台账（已写入 `license-ledger.csv`）

| 资产角色 | 资产 / 模型 | 版本 / 文件 | 许可 | 商用口径 |
|---|---|---|---|---|
| 成片·视觉生成 | LTX-2.5 i2v | `ltx25-i2v-1280x704-5s.json` · 1280×704 / 24fps / 121 帧 / 5s | LTX-2.5 许可（有限制免费商用） | 实体年营收约 <US$10M 可免费商用；以官方最新条款为准；不得直接竞争；本片已登记 |
| 关键帧与板 | Qwen-Image 2512 | `qwen-image-2512-t2i-1280x720.json` | Apache-2.0 | 免费商用，保留许可声明；输出为 AI 生成 |
| 旁白 | Qwen3-TTS 0.6B CustomVoice | speaker Uncle_Fu · CPU | Apache-2.0 | 免费商用；合成音，不是真人配音；未克隆真人声线 |
| 配乐 | ACE-Step 1.5 turbo | `bgm.wav`（take1） · 50s · D minor 66bpm | Apache-2.0 | 免费商用；prompt 指定 instrumental / no vocals |
| 环境声 + 10 音效 | 自制程序化音频 | `amb_weather.wav` + `sfx_*.wav` × 10 | 项目原创 | 可商用；numpy/scipy 合成，无第三方采样 |
| 回听 ASR | faster-whisper small | CPU int8 | MIT | 仅听写自检，不进入成片 |
| 片头 / 字幕字体 | LXGW WenKai Medium | v1.530 | SIL OFL 1.1 | 免费商用、可嵌入/渲染；再分发字体文件保留 OFL 文本 |
| 文本（故事/剧本/分镜） | 《渡口的灯》原创 | `00_brief/… 03_storyboard/…` | 项目原创 | 人物场景虚构，未用第三方小说/剧本 |
| 工具 | ComfyUI / FFmpeg / Node.js | 0.50.0 / 9.0.1 / v26.8.1 | GPL-3.0 / LGPL-GPL / MIT | 工具许可不主张成片版权；分发工具本体须遵守各自许可 |
| 对照模型（未入片） | MiniMax H3 / Wan 2.2 | 仅本地对照 | 按各模型条款 | H3 输出未公开、未入片；Wan 2.2（Apache-2.0）为无限制兜底 |

## 可复制模板：`license-ledger.csv`

```csv
asset_role,asset_or_model,version_or_file,license,commercial_use,limits_or_notes,evidence
成片·视觉生成,LTX-2.5 i2v,ltx25-i2v-1280x704-5s.json,LTX-2.5 许可（有限制免费商用）,实体年营收约 <US$10M 可免费商用,以官方最新条款为准；不得直接竞争；已登记,workflows/ltx25-i2v-1280x704-5s.json
关键帧/角色与场景板,Qwen-Image 2512,qwen-image-2512-t2i-1280x720.json,Apache-2.0,免费商用,保留许可与版权声明；输出为 AI 生成,workflows/qwen-image-2512-t2i-1280x720.json
旁白 TTS,Qwen3-TTS 0.6B CustomVoice,Qwen3-TTS-12Hz-0.6B-CustomVoice · Uncle_Fu · CPU,Apache-2.0,免费商用,合成音；未克隆真人声线,10_logs/tts-log.json
配乐 BGM,ACE-Step 1.5 turbo,bgm.wav · take1 · 50s,Apache-2.0,免费商用,instrumental no vocals,10_logs/bgm-log.json
环境声与音效,自制程序化音频,amb_weather.wav + sfx_*.wav × 10,项目原创,可商用,numpy/scipy 合成，无第三方采样,10_logs/make_audio_assets.py
回听 ASR,faster-whisper small,CPU int8,MIT,免费商用,仅听写自检，不入成片,10_logs/asr-result.json
字幕字体,LXGW WenKai Medium,v1.530,SIL OFL 1.1,免费商用、可嵌入,再分发保留 OFL 文本,10_logs/fonts/LXGWWenKai-Medium.ttf
```

## 发布前复核清单（按顺序做）

1. **列出成片实际用到的每一个模型/素材**：只列进了成片和交付包的；对照模型单独一栏写“未入片”。
2. **打开上游许可原文**：不只看模型卡摘要；记录许可名、链接、读取日期、版本/文件名。
3. **写清主体与用途**：LTX-2.5 要写“实体年营收判断依据 + 不得直接竞争”；若超门槛或不能接受限制，换 Wan 2.2 5B 重出视频。
4. **核对字体与音色**：字幕/标题字体是 OFL 或已授权；TTS 用明确授权的说话人或自己的声音，不克隆他人。
5. **保存证据**：`license-ledger.csv` 的 `evidence` 列写文件路径或 URL；原始许可文本放进 `10_logs/licenses/`。
6. **成片元数据与披露**：按发布平台要求标注 AI 生成；LTX-2.5 与 Apache-2.0 的版权声明保留在交付文档里。

## 常见失败与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
|---|---|---|---|
| 成片用了非商用权重被下架 | 下载时没读模型卡 | 打开许可原文确认是否 NC/研究许可 | 换 Apache-2.0 模型重出该工位，旧输出删除不入包 |
| 以为 LTX-2.5 完全无限制 | 只记住“<$10M 免费商用” | 补读“不得直接竞争”和最新条款 | 台账补齐；要求零限制或超营收门槛改 Wan 2.2 5B |
| 交付包里带着 H3 对照输出 | 把“本地对照”当“可公开” | 从交付包和站点撤下 H3 输出 | 台账标“未公开、未入片”，只留文字记录 |
| 字幕字体侵权 | 用了系统商业字体或网上下的字体 | 换 LXGW WenKai / 思源黑体（OFL） | 重新烧录字幕并重跑 QC |
| 音效来自不明“免费包” | 来源页没写 CC0/CC-BY | 找原始许可页留证 | 找不到就删掉，用 numpy/scipy 自制替代 |

## 成本与耗时

| 项 | 参考值 |
|---|---|
| 首次建台账 | 约 30 分钟 |
| 每新增一项模型/素材 | 约 2 分钟 |
| 本片许可费用 | 0 元（LTX-2.5 限额内；其余 Apache-2.0 / MIT / OFL / 自制） |
| 违规代价 | 下架重做 + 失去商用授权，远高于登记时间 |

## 参考来源与下一步

- Apache License 2.0：https://www.apache.org/licenses/LICENSE-2.0
- SIL Open Font License 1.1：https://openfontlicense.org/
- Wan 2.2 官方仓库（Apache-2.0）：https://github.com/Wan-Video/Wan2.2
- Qwen-Image 官方仓库（Apache-2.0）：https://github.com/QwenLM/Qwen-Image
- LXGW WenKai 官方仓库（OFL 1.1）：https://github.com/lxgw/LxgwWenKai

下一步：把台账带进[工位 09 交付与归档](/studio/deliver/)，或回看[本地模型矩阵](/studio/stack/models/)。