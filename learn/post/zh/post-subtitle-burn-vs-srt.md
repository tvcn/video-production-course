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
content_type: practical-guide
formats: []
stages: ["finish"]
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="post-subtitle-burn-vs-srt-core">
  <img src="/images/diagrams/zh/cr-post-subtitle-burn-vs-srt-zh.svg" width="1280" height="720" alt="字幕烧录还是外挂：3 个平台规格怎么选 四步检查示意图">
  <figcaption>看字幕交付：1 份时码主字幕导出烧录、外挂 SRT 与广播母版，竖屏每行 14 字。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-subtitle-burn-vs-srt-deep-check">
  <img src="/images/diagrams/zh/post-post-subtitle-burn-vs-srt-check-zh.svg" width="1280" height="720" alt="字幕烧录还是外挂：3 个平台规格怎么选 开工前三步现场核对示意图">
</figure>

## 先看结论
结论：字幕 3 种交付：短视频烧录、自有站点外挂 SRT、广播用独立字幕母版；统一从 1 份带时码主字幕导出，不手改 3 份。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 字幕烧录还是外挂：3 个平台规格怎么选相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |

## 怎么做
1. 定主字幕：先做 1 份带精确时码的主字幕文件，校对错别字、分行与说话人标注，存为主源。
2. 按平台选方式：短视频导出 1080×1920 烧录版，自有网站挂 SRT 外挂，广播另做 XML/IMSC 字幕母版并核对帧率。
3. 控每行字数：竖屏每行不超过 14 个汉字，横屏不超过 20 字，每屏停留至少 1.2 秒且不超过 4 秒。
4. 核对 2 套输出版：抽 1 段 30 秒对比烧录版与外挂版是否逐字一致，时码偏移不超过 1 帧。
<a href="../../assets/templates/post-subtitle-burn-vs-srt-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：60 秒片、竖屏每行 14 字、每屏 1.2–4 秒。复算：60 秒最多 60 ÷ 1.2 = 50 屏、最少 60 ÷ 4 = 15 屏；按每屏 14 字，50 屏最多 700 字；只维护 1 份主字幕导出 3 条交付。复测：抽 30 秒对比，2 套输出逐字一致且时码差 ≤1 帧。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 「定主字幕」这一步没有达到记录要求 | 先停下核对「定主字幕」的输入与记录，确认问题来源后再继续 | 重做「定主字幕」并留下 1 条可复算结果 |
| 「按平台选方式」这一步没有达到记录要求 | 先停下核对「按平台选方式」的输入与记录，确认问题来源后再继续 | 重做「按平台选方式」并留下 1 条可复算结果 |
| 「控每行字数」这一步没有达到记录要求 | 先停下核对「控每行字数」的输入与记录，确认问题来源后再继续 | 重做「控每行字数」并留下 1 条可复算结果 |
| 「核对 2 套输出版」这一步没有达到记录要求 | 先停下核对「核对 2 套输出版」的输入与记录，确认问题来源后再继续 | 重做「核对 2 套输出版」并留下 1 条可复算结果 |

## 失败与修复
- 「定主字幕」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「定主字幕」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「按平台选方式」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「按平台选方式」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「控每行字数」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「控每行字数」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。

## 验收
- [ ] 第1步完成：定主字幕：先做 1 份带精确时码的主字幕文件，校对错别字、分行与说话人标注，存为主源。
- [ ] 第2步完成：按平台选方式：短视频导出 1080×1920 烧录版，自有网站挂 SRT 外挂，广播另做 XML/IMSC 字幕母版并核对帧率。
- [ ] 第3步完成：控每行字数：竖屏每行不超过 14 个汉字，横屏不超过 20 字，每屏停留至少 1.2 秒且不超过 4 秒。
- [ ] 第4步完成：核对 2 套输出版：抽 1 段 30 秒对比烧录版与外挂版是否逐字一致，时码偏移不超过 1 帧。

## 同站延伸
<a href="../post-color-management-aces/">多机位色彩管理：3 台不同相机进 1 条时间线怎么统一</a> · <a href="../post-roughcut-notes-batch/">粗剪反馈整理：把 50 条意见合并成 10 个决策</a>
<figure class="article-photo" data-media-id="photo-post-editing-department-of-faculty-of-dramatic-arts-i-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-editing-department-of-faculty-of-dramatic-arts-i-2-400.webp 640w, /assets/media/derived/photo-post-editing-department-of-faculty-of-dramatic-arts-i-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-editing-department-of-faculty-of-dramatic-arts-i-2-800.webp" alt="字幕烧录还是外挂：3 个平台规格怎么选 相关场景与器材的图库示意照片" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>题图（图库照片）：字幕烧录还是外挂：3 个平台规格怎么选。 <span class="media-credit">摄影：Faculty of Dramatic Arts in Belgrade · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。剪辑、调色与声音参数会随软件版本、播放设备和监听环境变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
