---
id: post.article.post-export-bitrate-ladder
site: post
type: article
lang: zh
route_role: core
translation_key: post.article.post-export-bitrate-ladder
translation_status: source
title: "导出码率阶梯：同 1 条片 3 个版本怎么不糊"
summary: "导出 3 个版本按平台反推码率：先定母版 ProRes 或高码 H.264，再按 1080p、720p、竖屏裁切 3 版分别设码率，字幕与安全区每版单独查。"
slug: post-export-bitrate-ladder
aliases: [post-export-bitrate-ladder]
canonical_site: post
canonical_path: /article/post-export-bitrate-ladder/
status: published
difficulty: advanced
stage: post
format: guide
diagram: /images/diagrams/zh/cr-post-export-bitrate-ladder-zh.svg
diagram_alt: "导出码率阶梯：同 1 条片 3 个版本怎么不糊 四步检查示意图"
diagram_caption: "看导出阶梯：母版 50Mbps，1080p 12Mbps 约 90MB，720p 6.4Mbps 约 48MB，竖屏重新构图。"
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
<figure data-media-id="post-export-bitrate-ladder-core">
  <img src="/images/diagrams/zh/cr-post-export-bitrate-ladder-zh.svg" width="1280" height="720" alt="导出码率阶梯：同 1 条片 3 个版本怎么不糊 四步检查示意图">
  <figcaption>看导出阶梯：母版 50Mbps，1080p 12Mbps 约 90MB，720p 6.4Mbps 约 48MB，竖屏重新构图。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-export-bitrate-ladder-deep-check">
  <img src="/images/diagrams/zh/post-post-export-bitrate-ladder-check-zh.svg" width="1280" height="720" alt="导出码率阶梯：同 1 条片 3 个版本怎么不糊 开工前三步现场核对示意图">
</figure>

## 先看结论
结论：导出阶梯：1 条母版 + 3 个平台版，码率按平台上限 80% 设定，竖屏版重新构图不直接裁中间。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 导出码率阶梯：同 1 条片 3 个版本怎么不糊相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |

## 怎么做
1. 先出母版：用 ProRes 422 或 50Mbps 以上 H.264 导出 1 条带 1 帧静音的母版，作为所有平台版源。
2. 按平台定码率：1080p 设 10–12Mbps、720p 设 5–6Mbps，取平台推荐上限的约 80%，帧率与原片一致。
3. 竖屏重构：把横屏主体移入 9:16 安全区，标题条与字幕重新排，避免裁掉人物和关键产品。
4. 逐版检查：3 个版本各看 30 秒高动态与字幕段，检查糊块、音画同步与首帧，文件名写清平台、分辨率与版本。
<a href="../../assets/templates/post-export-bitrate-ladder-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：1080p 上限 15Mbps、720p 上限 8Mbps、母版 60 秒 50Mbps。复算：1080p 取 15 × 0.8 = 12Mbps，文件 12 × 60 ÷ 8 = 90MB；720p 取 8 × 0.8 = 6.4Mbps，文件 6.4 × 60 ÷ 8 = 48MB；母版 50 × 60 ÷ 8 = 375MB。复测：3 个版本高动态段放大 200% 看，无明显方块且音频同步误差 ≤1 帧。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 「先出母版」这一步没有达到记录要求 | 先停下核对「先出母版」的输入与记录，确认问题来源后再继续 | 重做「先出母版」并留下 1 条可复算结果 |
| 「按平台定码率」这一步没有达到记录要求 | 先停下核对「按平台定码率」的输入与记录，确认问题来源后再继续 | 重做「按平台定码率」并留下 1 条可复算结果 |
| 「竖屏重构」这一步没有达到记录要求 | 先停下核对「竖屏重构」的输入与记录，确认问题来源后再继续 | 重做「竖屏重构」并留下 1 条可复算结果 |
| 「逐版检查」这一步没有达到记录要求 | 先停下核对「逐版检查」的输入与记录，确认问题来源后再继续 | 重做「逐版检查」并留下 1 条可复算结果 |

## 失败与修复
- 「先出母版」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「先出母版」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「按平台定码率」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「按平台定码率」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「竖屏重构」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「竖屏重构」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。

## 验收
- [ ] 第1步完成：先出母版：用 ProRes 422 或 50Mbps 以上 H.264 导出 1 条带 1 帧静音的母版，作为所有平台版源。
- [ ] 第2步完成：按平台定码率：1080p 设 10–12Mbps、720p 设 5–6Mbps，取平台推荐上限的约 80%，帧率与原片一致。
- [ ] 第3步完成：竖屏重构：把横屏主体移入 9:16 安全区，标题条与字幕重新排，避免裁掉人物和关键产品。
- [ ] 第4步完成：逐版检查：3 个版本各看 30 秒高动态与字幕段，检查糊块、音画同步与首帧，文件名写清平台、分辨率与版本。

## 同站延伸
<a href="../post-multicam-sync-sample/">多机位同步：用 1 段拍手声对齐 4 台素材的 3 步</a> · <a href="../post-audio-repair-denoise/">降噪别过头：保留人声的 3 个参数上限</a>
<figure class="article-photo" data-media-id="photo-post-marcel-gnauk-from-free-to-use-sounds-recording-s" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-marcel-gnauk-from-free-to-use-sounds-recording-s-400.webp 640w, /assets/media/derived/photo-post-marcel-gnauk-from-free-to-use-sounds-recording-s-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-marcel-gnauk-from-free-to-use-sounds-recording-s-800.webp" alt="导出码率阶梯：同 1 条片 3 个版本怎么不糊 相关场景与器材的图库示意照片" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>题图（图库照片）：导出码率阶梯：同 1 条片 3 个版本怎么不糊。 <span class="media-credit">摄影：Free To Use Sounds · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。剪辑、调色与声音参数会随软件版本、播放设备和监听环境变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
