---
id: formats.case.case-ai-subtitle-voice-doc
site: formats
type: case
lang: zh
route_role: core
translation_key: formats.case.case-ai-subtitle-voice-doc
translation_status: source
title: "教学复盘：8 分钟纪录短片的 AI 字幕与本地语音朗读版"
summary: "本地转写加人工校对 37 处，字幕按行宽 16 字、CPS 9 做 QC，再用已获授权的本地 TTS 生成无障碍朗读音轨并标识为合成语音；含五步流程、失败修复与交付清单。"
slug: case-ai-subtitle-voice-doc
aliases: [case-ai-subtitle-voice-doc]
canonical_site: formats
canonical_path: /article/case-ai-subtitle-voice-doc/
status: published
diagram: /images/diagrams/zh/case-ai-subtitle-voice-doc.svg
diagram_alt: 8 分钟纪录短片的五步流程图：本地转写、人工校对、字幕 QC、本地朗读、交付归档。
diagram_caption: 五步各有一项交付物与验收；合成语音要标识，转写要人工逐句校对。
difficulty: beginner
stage: field-note
format: case-study
authors: [TVCN 编辑部]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [Whisper, FFmpeg, CAC]
depth: deep
deep_minutes: 9
related: [main.path.path-local-ai-film, tools.template.tool-ai-subtitle-qc, tools.template.tool-ai-voice-license]
source_kind: sourced
content_type: case-study
formats: []
stages: []
---
<!-- DEEP_DIVE_START -->
<p>任务：给一条 8 分钟人物纪录短片做字幕，并额外做一版无障碍语音朗读版，全程本地完成。读完你能按五步走完转写、校对、字幕 QC、朗读与交付，知道哪里必须人工、哪里要加标识。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="case-ai-subtitle-voice-doc-core">
  <img src="/images/diagrams/zh/case-ai-subtitle-voice-doc.svg" width="1280" height="720" alt="8 分钟纪录短片五步流程图：本地转写、人工校对、字幕 QC、本地朗读、交付归档。">
  <figcaption>五步各有一项交付物与验收；合成语音要标识，转写要人工逐句校对。</figcaption>
</figure>
<!-- DIAGRAM_END -->

**结论：** 8 分钟纪录片的字幕可以“本地转写打底 + 人工逐句校对”，但**专名、方言与数字不能交给模型**。无障碍朗读版用已获授权的本地 TTS 生成，必须标识为合成语音并保留授权记录。全套本地完成，0 元 API，用时约 6 小时。教学示范。

| 步骤 | 做什么 | 用时 | 验收 |
| --- | --- | --- | --- |
| 1 本地转写 | 本地 Whisper 模型转写 8 分钟对白，出带时间码初稿 | 20 分钟 | 时间码与画面误差 ≤0.5 秒 |
| 2 人工校对 | 逐句对照画面与原文，改专名、方言、数字（本例 37 处） | 2.5 小时 | 每处修改有记录 |
| 3 字幕 QC | 行宽 ≤16 全角字，CPS ≤9，单条停留 1 至 6 秒 | 1 小时 | 校验表逐项打勾 |
| 4 本地朗读 | 授权 TTS 生成朗读音轨，语速中等，按句停顿 | 1 小时 | 与字幕时间轴基本对齐 |
| 5 交付归档 | 交 SRT、ASS、校验表、授权与标识记录 | 0.5 小时 | 清单齐全 |

## 怎么做：可直接照做的五步

1. **导出对白。** 从剪辑软件导出 16kHz 单声道 WAV，按 5 分钟一段切分，方便核对。
2. **本地转写。** 用 Whisper 或同类本地模型生成 SRT，保留逐词时间戳。
3. **逐句校对。** 戴上耳机看片，第一遍改专名与数字，第二遍改断句与口语词，第三遍只查错别字。
4. **字幕 QC。** 按五步检查表过一遍：通读、时间轴、行宽与 CPS、专名与数字、标注与交付。
5. **朗读与标识。** 用已签授权的本地 TTS 生成音轨，在片尾或说明写明“本片朗读音轨为合成语音”。

| 修改类型 | 处数 | 例子（教学设定） | 谁来定 |
| --- | --- | --- | --- |
| 专名 | 12 | 人名、店名听错字 | 对照采访提纲与字幕原文 |
| 数字 | 6 | “四千”听成“四千”与“是钱”混淆 | 对照财务口径与画面 |
| 方言词 | 9 | 方言语气词被写成普通话近音字 | 请当事人确认 |
| 断句与口语 | 10 | 长句拆成两条字幕，去掉重复词 | 校对者按画面节奏 |

| 失败现象 | 可能原因 | 修复动作 |
| --- | --- | --- |
| 字幕跑得比口型快 | 转写时间戳整体偏移 | 在剪辑软件里整体校准偏移 0.5 至 1 秒 |
| 一条字幕太长超出画面 | 没拆句 | 按语义拆成两条，每行不超过 16 个全角字 |
| 专名被改错 | 模型按常见词自动纠正 | 以采访提纲、台本、当事人确认为准 |
| 朗读音轨被投诉 | 未标识合成语音或未获声音授权 | 补显式标识并核对授权书使用范围 |
| 双语字幕对不上 | 中英拆句方式不同 | 以中文断句为主，英文同步换行 |

- [ ] 字幕时间码与画面误差在 0.5 秒内，无重叠。
- [ ] 单行不超过 16 全角字，中文 CPS 不超过 9。
- [ ] 专名、数字、方言词已逐条核对并留修改记录。
- [ ] TTS 声音有授权文件，使用范围包含本项目与平台。
- [ ] 片尾或简介标明合成语音。
- [ ] SRT、ASS、校验表与授权记录已一起归档。

## 边界

- 教学示范：8 分钟、37 处修改等数字为演示设定，不是真实纪录片项目数据。
- 声音授权与合成语音标识按《人工智能生成合成内容标识办法》与平台规则执行；声音模板见 /article/tool-ai-voice-license/。
- 本地转写模型与工具以官方仓库与许可为准。

纪录片/口播片用了 AI 字幕与合成语音，交付前要把三件事单独核对，不要混在“后期已完成”里：

| 环节 | 要确认什么 | 要留下的文件 | 常见错误 |
| --- | --- | --- | --- |
| 受访者同意 | 是否允许剪辑、加字幕、翻译、用合成声音朗读其文字 | 签字同意书或录音同意记录 | 只口头同意，后来要求下架却无记录 |
| 合成语音 | 哪一段是合成、使用哪个模型、是否已标识 | 音轨清单、模型与版本记录、标识位置截图 | 全片只写“由 AI 辅助”却不指明段落 |
| 双语字幕 | 中英是否信息等值、专名是否统一 | SRT 两份、术语表、校对记录 | 中文有“不”英文漏掉，数字单位不对应 |

**失败案例：** 把受访者原话交给合成语音“润色”后再配字幕，却没有在片中说明是合成朗读，容易让观众误以为是本人原声；正确做法是保留原声，或明确标注“以下为合成语音朗读受访者文字”。**归档：** 成片、未烧录字幕、音轨来源表、同意书与 AI 标识记录放在同一交付包；后续做外语版时沿用同一术语表，避免多语言版本互相矛盾。

<!-- SOURCES_START -->
## 参考与延伸阅读

- [1. OpenAI Whisper 官方仓库（模型与许可）](https://github.com/openai/whisper) — 官方公开页面
- [2. FFmpeg 官方文档（音频导出与字幕封装）](https://ffmpeg.org/documentation.html) — 官方公开页面
- [3. 国家网信办等，《人工智能生成合成内容标识办法》](https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm) — 官方公开页面

<!-- SOURCES_END -->
