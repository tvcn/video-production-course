---
id: tools.template.tool-ai-subtitle-qc
site: tools
type: template
lang: zh
route_role: core
translation_key: tools.template.tool-ai-subtitle-qc
translation_status: source
title: "AI 字幕 QC 五步检查表模板：读一遍再交给观众"
summary: "五步查字幕：通读、时间轴、行宽与 CPS、专名与数字、标注与交付；每步给出可量化的阈值（停留 1–6 秒、单行 ≤16 全角字、CPS ≤9）与一份错误示例表。"
slug: tool-ai-subtitle-qc
aliases: [tool-ai-subtitle-qc]
canonical_site: tools
canonical_path: /article/tool-ai-subtitle-qc/
status: published
diagram: /images/diagrams/zh/tool-ai-subtitle-qc.svg
diagram_alt: AI 字幕 QC 五步流程图：通读一遍、查时间轴、查行宽与 CPS、查专名与数字、标注与交付。
diagram_caption: 五步各留勾选记录；“读起来顺”和“改错了”分开记，便于回滚。
difficulty: beginner
stage: field-note
format: template
authors: [TVCN 编辑部]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [Studio, FFmpeg]
depth: deep
deep_minutes: 8
related: [main.path.path-local-ai-film, formats.case.case-ai-subtitle-voice-doc, tools.template.tool-ai-voice-license]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["keyframes", "generation", "finish"]
---
<!-- DEEP_DIVE_START -->
<p>任务：把 AI 生成或 AI 翻译的字幕在交付前查一遍。读完拿走五步检查表、每步的量化阈值、一份常见错误对照表与交付清单。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="tool-ai-subtitle-qc-core">
  <img src="/images/diagrams/zh/tool-ai-subtitle-qc.svg" width="1280" height="720" alt="AI 字幕 QC 五步流程图：通读一遍、查时间轴、查行宽与 CPS、查专名与数字、标注与交付。">
  <figcaption>五步各留勾选记录；“读起来顺”和“改错了”分开记，便于回滚。</figcaption>
</figure>
<!-- DIAGRAM_END -->

**结论：** AI 字幕最常见的三类错是**时间轴偏移、单行过长、专名与数字错**。交付前按五步过一遍：关声音通读、核对时间轴、量行宽与 CPS、对照原文查专名数字、补标注再交付。全部有阈值可量，不靠“看着差不多”。

| 步骤 | 查什么 | 阈值 / 标准 | 怎么查 |
| --- | --- | --- | --- |
| 1 通读 | 关声音看全片，标出看不懂与跳太快 | 无看不懂的句子 | 静音看一遍，记时间码 |
| 2 时间轴 | 停留时长、重叠、与口型误差 | 单条 1 至 6 秒；不重叠；误差 ±3 帧 | 字幕软件校验 + 抽 5 条对画面 |
| 3 行宽与 CPS | 单行字数、每秒字数 | 单行 ≤16 全角字或 ≤42 半角字符；中文 CPS ≤9 | 字幕软件统计或脚本计算 |
| 4 专名与数字 | 人名、地名、机构、年份、金额 | 与原文逐条一致 | 对照采访提纲与字幕原文 |
| 5 标注与交付 | AI 生成/翻译说明、文件格式 | 片尾或说明有标注；SRT + 校验表 | 清单逐项打勾 |

## 完整例子：一份错误对照表

| 错误类型 | 错误示例 | 改法 | 触发步骤 |
| --- | --- | --- | --- |
| 时间轴偏移 | 字幕比口型早 1 秒 | 整体偏移 +1 秒后抽 5 条复核 | 第 2 步 |
| 单行过长 | 一行 24 个全角字铺满屏幕 | 按语义拆成两条，每条 ≤16 字 | 第 3 步 |
| CPS 过高 | 1 秒内出现 14 个字 | 拆条或延长停留到 2 秒以上 | 第 3 步 |
| 专名错 | “林记”写成“邻居” | 对照片头招牌与采访提纲改正 | 第 4 步 |
| 数字错 | “3,000”写成“300” | 对照画面与原文，补千位与单位 | 第 4 步 |

1. **静音通读。** 关声音看全片，把所有看不懂或来不及看的地方记下时间码。
2. **校验时间轴。** 用字幕软件自带的校验功能查重叠与超短条，再抽 5 条对画面口型。
3. **量行宽与 CPS。** 用统计功能或脚本算出最长行与最高 CPS，超标的逐条改。
4. **查专名与数字。** 对照采访提纲、片头字幕与原文，把改动的处数记进校验表。
5. **标注并交付。** 在片尾或简介写明 AI 生成或翻译；交 SRT、ASS 与校验表。

| 失败现象 | 可能原因 | 修复动作 |
| --- | --- | --- |
| 平台审核提示字幕可读性差 | CPS 过高或单行过长 | 按阈值拆条，必要时把语速快的段落留更长停留 |
| 观众说字幕挡画面 | 字幕位置压住字幕区外的关键信息 | 调整字幕位置或字号，避开人脸与产品 |
| 改了字幕反而看不懂 | 拆句拆断语义 | 按语义单元拆，不按字数硬切 |
| 双语字幕不同步 | 中英文断句方式不同 | 以一句对应一条，英文压缩到同行显示 |

- [ ] 已静音通读一遍并修掉看不懂的句子。
- [ ] 无重叠、无超过 6 秒或不足 1 秒的字幕。
- [ ] 最长行与最高 CPS 都在阈值内。
- [ ] 专名与数字已对照原文逐条核对，改动处数已记录。
- [ ] 片尾或说明有 AI 生成/翻译标注，SRT、ASS 与校验表一并交付。

## 边界

- 本页阈值是通用起点，平台或客户有更严格规范时以对方规范为准。
- 字幕标注按平台规则与《人工智能生成合成内容标识办法》执行。

字幕不要一句句凭感觉改。按“时间 → 断句 → 内容 → 显示”四步过，返工最少：

| 顺序 | 查什么 | 常见错误 | 通过标准 |
| --- | --- | --- | --- |
| 1 时间 | 入场/出场是否卡在换气与切镜 | 一句字幕追着上一句跑，或提前消失 | 每句至少停留 1 秒，长句拆开后仍来得及读 |
| 2 断句 | 是否按意群断开、不把名字和动作拆散 | 一行塞满或只剩 1 个字在下一行 | 每行不超过 16 个汉字，尽量 2 行以内 |
| 3 内容 | 专名、数字、单位、否定词是否准确 | 同音错字、数字听错、漏掉“不” | 与定稿旁白逐句对照，专名查一次来源 |
| 4 显示 | 安全区、字号、描边、双语是否遮挡 | 竖屏底部被平台 UI 挡住 | 手机预览底部与顶部各留出安全区 |

**失败例：** 自动转写把“十点”写成“时点”、把品牌名写错，若直接烧录进成片，重导出成本很高。流程上应先出可编辑的 SRT，人工校对完再烧录；同时保留未烧录版本，方便平台改字幕或后续多语言复用。**验收：** 关掉声音看一遍能否读懂，开声音再对一遍是否不同步；两个检查都过才交付。

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S-EXT1] [W3C：WebVTT 规范](https://www.w3.org/TR/webvtt1/) — 2026-12-27 核对。用于支撑《AI 字幕 QC 五步检查表模板：读一遍再交给观众》中字幕时间码、cue 与轨道结构校验相关表述；具体条款与参数以官方现行页面为准。
- [2. FFmpeg 官方文档（字幕封装与检查）](https://ffmpeg.org/documentation.html) — 官方公开页面

<!-- SOURCES_END -->
