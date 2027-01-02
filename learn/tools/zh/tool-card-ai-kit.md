---
id: main.tool.tool-card-ai-kit
site: main
type: tool
lang: zh
route_role: core
translation_key: main.tool.tool-card-ai-kit
translation_status: source
title: AI 工作流
summary: AI 工作流：脚本、参考图、生成工具、放大、合成、标注；每一步都能回退。
slug: tool-card-ai-kit
aliases:
- tool-card-ai-kit
canonical_site: main
canonical_path: /article/tool-card-ai-kit/
status: published
diagram: /images/diagrams/zh/tool-card-ai-kit.svg
diagram_alt: 'AI 工作流 工作图：结论、步骤与验收'
diagram_caption: '从结论向右看：先确认条件，再按步骤复现，最后用验收清单判断能否使用。图中为 TVCN 原创教学示意，不是实测数据或厂商宣称。'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 编辑部
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [main.tool.tool-card-audio-kit, main.tool.tool-card-basic-kit, context.history.16mm]
source_kind: experience
content_type: practical-guide
formats: []
stages: ["generation", "delivery"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<p>AI 工作流不是“写一句提示词就出片”。先锁剧本、人物设定、镜头清单、授权范围和交付规格，再决定哪几个镜头交给生成。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="tool-card-ai-kit-core">
  <img src="/images/diagrams/zh/tool-card-ai-kit.svg" width="1280" height="700" alt="AI 工作流 工作图：结论、步骤与验收">
  <figcaption>从结论向右看：先确认条件，再按步骤复现，最后用验收清单判断能否使用。图中为 TVCN 原创教学示意，不是实测数据或厂商宣称。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="main-tool-card-ai-kit-deep-check">
  <img src="/images/diagrams/zh/main-tool-card-ai-kit-check-zh.svg" width="1280" height="720" alt="AI 工作流 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>AI 工作流：脚本、参考图、生成工具、放大、合成、标注；每一步都能回退。</strong></p>

## 执行步骤

1. 最低档： 一个可用的生成模型、一组人物参考图、一个放大/修复工具、剪辑软件和一份授权记录
2. 工作档： 角色设定表、镜头提示模板、生成素材编号、合成与调色、人工检查清单
3. 保险档： 本地备份、模型/版本记录、可替换的实拍方案；生成失败时项目还能继续

## 先锁住不能变的东西

<ul><li><strong>最低档：</strong>一个可用的生成模型、一组人物参考图、一个放大/修复工具、剪辑软件和一份授权记录。</li><li><strong>工作档：</strong>角色设定表、镜头提示模板、生成素材编号、合成与调色、人工检查清单。</li><li><strong>保险档：</strong>本地备份、模型/版本记录、可替换的实拍方案；生成失败时项目还能继续。</li></ul>

## 只用在可控位置

<p>先用在空镜、背景、概念图和补插镜头；不要一上来就生成主角正脸和长对白。人手、文字、快速运动、镜面反射和复杂遮挡仍是高风险区。</p>

## 什么时候不要用

<p>新闻、纪录片、证词、真实人物代言和需要明确作者署名的项目，不要用生成画面冒充现场。没有授权链的素材，不进交付。</p>

## 适用范围与边界

<ul><li>别在生成里反复抽卡；没有脚本和参考，抽到也不能用</li></ul>

## 完整例子

<p>教学假设：一套本地 AI 短片工作流。脚本和参考图先于生成存在；同一角色三角度检查脸型发型服装光线一致；连续 5 秒运动无闪烁粘连；生成、放大、合成各留回退版本；输出、模型版本、提示词和授权来源都写进项目记录。</p>

## 失败与修复

<p>别在生成里反复抽卡；没有脚本和参考，抽到也不能用。</p>

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 同一角色跨角度变脸，或只靠反复抽卡没有脚本和参考 | 没有脚本和参考图就开始生成，抽到好看的也没法接成连续镜头 | 先定脚本和角色参考，再进生成工具，把六步写成可复核清单 |
| 只调提示词和风格词，角色跨镜头就变脸 | 只调提示词和风格词，画面仍没有可观察的连续判据 | 按脚本、参考、生成、放大、合成、标注逐步做，每步留输出 |
| 说“AI 不稳定”，却拿不出模型版本和提示词记录 | 说“AI 不稳定”，却没有模型版本、提示词和权利来源的记录 | 记录输出文件、模型版本、提示词与授权来源，5 秒运动逐帧看有无形变 |

## 可复用产出

<a href="../../assets/templates/tool-card-ai-kit-record.zh.md" download>下载AI 工作流工作记录模板（Markdown）</a>

## 验收

<ul><li>同一角色在三个角度下，脸型、发型、服装和光线方向一致。</li><li>连续 5 秒运动中没有明显形变、闪烁或肢体粘连。</li><li>输出文件、模型版本、提示词和授权来源都能在项目记录里找到。</li><li>脚本和参考图在第一次生成前就存在。</li><li>生成、放大、合成三步各有版本号，可回退。</li><li>交付版本带 AI 标注，能指出版本链。</li></ul>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。工具规格、价格、地区可用性和软件版本会随时间变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
