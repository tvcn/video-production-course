---
id: post.article.post-subtitle-burn-vs-srt
site: post
type: article
lang: zh
route_role: core
translation_key: post.article.post-subtitle-burn-vs-srt
translation_status: source
title: "字幕烧录还是外挂：3 个平台规格怎么选"
summary: "字幕交付先看平台：短视频平台默认烧录硬字幕、长视频平台优先外挂 SRT 或平台字幕，广播交付走单独字幕母版；同一片最多维护 2 套字幕源。"
slug: post-subtitle-burn-vs-srt
aliases: [post-subtitle-burn-vs-srt]
canonical_site: post
canonical_path: /article/post-subtitle-burn-vs-srt/
status: published
difficulty: advanced
stage: post
format: guide
diagram: /images/diagrams/zh/cr-post-subtitle-burn-vs-srt-zh.svg
diagram_alt: "字幕烧录还是外挂：3 个平台规格怎么选 四步检查示意图"
diagram_caption: "看字幕交付：1 份时码主字幕导出烧录、外挂 SRT 与广播母版，竖屏每行 14 字。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<!-- DEEP_DIVE_START -->
<p>任务：围绕“字幕烧录还是外挂：3 个平台规格怎么选”，字幕 3 种交付：短视频烧录、自有站点外挂 SRT、广播用独立字幕母版；统一从 1 份带时码主字幕导出，不手改 3 份。 读完能按 4 步执行并用一个数值算例复算结果。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="post-subtitle-burn-vs-srt-core">
  <img src="/images/diagrams/zh/cr-post-subtitle-burn-vs-srt-zh.svg" width="1280" height="720" alt="字幕烧录还是外挂：3 个平台规格怎么选 四步检查示意图">
  <figcaption>看字幕交付：1 份时码主字幕导出烧录、外挂 SRT 与广播母版，竖屏每行 14 字。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-subtitle-burn-vs-srt-deep-check">
  <img src="/images/diagrams/zh/post-post-subtitle-burn-vs-srt-check-zh.svg" width="1280" height="720" alt="字幕烧录还是外挂：3 个平台规格怎么选 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：定主字幕；按平台选方式。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论
结论：字幕 3 种交付：短视频烧录、自有站点外挂 SRT、广播用独立字幕母版；统一从 1 份带时码主字幕导出，不手改 3 份。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 字幕烧录还是外挂：3 个平台规格怎么选相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |
| 已有基础素材或可测场景 | 按示例口径记录输入、计算与复测结果 | 没有原始参数且无法复测的项目 |

## 怎么做
1. 定主字幕：先做 1 份带精确时码的主字幕文件，校对错别字、分行与说话人标注，存为主源。
2. 按平台选方式：短视频导出 1080×1920 烧录版，自有网站挂 SRT 外挂，广播另做 XML/IMSC 字幕母版并核对帧率。
3. 控每行字数：竖屏每行不超过 14 个汉字，横屏不超过 20 字，每屏停留至少 1.2 秒且不超过 4 秒。
4. 核对 2 套输出版：抽 1 段 30 秒对比烧录版与外挂版是否逐字一致，时码偏移不超过 1 帧。
<a href="../../assets/templates/post-subtitle-burn-vs-srt-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：60 秒片、竖屏每行 14 字、每屏 1.2–4 秒。复算：60 秒最多 60 ÷ 1.2 = 50 屏、最少 60 ÷ 4 = 15 屏；按每屏 14 字，50 屏最多 700 字；只维护 1 份主字幕导出 3 条交付。复测：抽 30 秒对比，2 套输出逐字一致且时码差 ≤1 帧。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 字幕烧录还是外挂：3 个平台规格怎么选第1步：定主字幕出现偏差 | 停在第1步核对输入与记录，再决定是否继续 | 按第1步“定主字幕”重做并留下 1 条可复算结果 |
| 字幕烧录还是外挂：3 个平台规格怎么选第2步：按平台选方式出现偏差 | 停在第2步核对输入与记录，再决定是否继续 | 按第2步“按平台选方式”重做并留下 1 条可复算结果 |
| 字幕烧录还是外挂：3 个平台规格怎么选第3步：控每行字数出现偏差 | 停在第3步核对输入与记录，再决定是否继续 | 按第3步“控每行字数”重做并留下 1 条可复算结果 |
| 字幕烧录还是外挂：3 个平台规格怎么选第4步：核对 2 套输出版出现偏差 | 停在第4步核对输入与记录，再决定是否继续 | 按第4步“核对 2 套输出版”重做并留下 1 条可复算结果 |

## 失败与修复
- 症状：定主字幕没有留下可核对记录；原因：跳过了第1步的输入与口径确认；修复：回到第1步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：按平台选方式没有留下可核对记录；原因：跳过了第2步的输入与口径确认；修复：回到第2步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：控每行字数没有留下可核对记录；原因：跳过了第3步的输入与口径确认；修复：回到第3步重做，补 1 个输入、1 次计算与 1 次复测。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“字幕烧录还是外挂：3 个平台规格怎么选第1步：定主字幕出现偏差”，优先动作是“停在第1步核对输入与记录，再决定是否继续”，验证时看“按第1步“定主字幕”重做并留下 1 条可复算结果”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“第1步完成：定主字幕：先做 1 份带精确时码的主字幕文件，校对错别字、分行与说话人标注，存为主源。”作为第一项，配合“定主字幕：先做 1 份带精确时码的主字幕文件，校对错别字、分行与说话人标注，存为主源。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 第1步完成：定主字幕：先做 1 份带精确时码的主字幕文件，校对错别字、分行与说话人标注，存为主源。
- [ ] 第2步完成：按平台选方式：短视频导出 1080×1920 烧录版，自有网站挂 SRT 外挂，广播另做 XML/IMSC 字幕母版并核对帧率。
- [ ] 第3步完成：控每行字数：竖屏每行不超过 14 个汉字，横屏不超过 20 字，每屏停留至少 1.2 秒且不超过 4 秒。
- [ ] 第4步完成：核对 2 套输出版：抽 1 段 30 秒对比烧录版与外挂版是否逐字一致，时码偏移不超过 1 帧。
- [ ] 按示例复算 1 次并复测 1 次，结果落在设定误差内

## 同站延伸
<a href="../post-color-management-aces/">多机位色彩管理：3 台不同相机进 1 条时间线怎么统一</a> · <a href="../post-roughcut-notes-batch/">粗剪反馈整理：把 50 条意见合并成 10 个决策</a>
<p>延伸阅读：<a href="https://post.tvcn.org/article/rough-cut/">粗剪</a> · <a href="https://post.tvcn.org/article/color/">调色</a></p>
<figure class="article-photo" data-media-id="photo-post-editing-department-of-faculty-of-dramatic-arts-i-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-editing-department-of-faculty-of-dramatic-arts-i-2-400.webp 640w, /assets/media/derived/photo-post-editing-department-of-faculty-of-dramatic-arts-i-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-editing-department-of-faculty-of-dramatic-arts-i-2-800.webp" alt="字幕烧录还是外挂：3 个平台规格怎么选 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：字幕烧录还是外挂：3 个平台规格怎么选。 <span class="media-credit">摄影：Faculty of Dramatic Arts in Belgrade · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
