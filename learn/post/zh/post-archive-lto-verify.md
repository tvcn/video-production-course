---
id: post.article.post-archive-lto-verify
site: post
type: article
lang: zh
route_role: core
translation_key: post.article.post-archive-lto-verify
translation_status: source
title: "冷备归档校验：LTO 或硬盘 3 年还能不能读"
summary: "冷备不是存进去就完了：归档时记 SHA256，每年抽检 1 份文件读回校验，第 3 年全量核对，发现 1 个坏块就把该盘整体迁移到新介质。"
slug: post-archive-lto-verify
aliases: [post-archive-lto-verify]
canonical_site: post
canonical_path: /article/post-archive-lto-verify/
status: published
difficulty: intermediate
stage: delivery
format: guide
diagram: /images/diagrams/zh/cr-post-archive-lto-verify-zh.svg
diagram_alt: "冷备归档校验：LTO 或硬盘 3 年还能不能读 四步检查示意图"
diagram_caption: "看冷备校验：归档写 SHA256、每年抽检 1 份、第 3 年全量核对，坏 1 块就整盘迁移。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
content_type: practical-guide
formats: ["documentary-archive"]
stages: ["delivery"]
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="post-archive-lto-verify-core">
  <img src="/images/diagrams/zh/cr-post-archive-lto-verify-zh.svg" width="1280" height="720" alt="冷备归档校验：LTO 或硬盘 3 年还能不能读 四步检查示意图">
  <figcaption>看冷备校验：归档写 SHA256、每年抽检 1 份、第 3 年全量核对，坏 1 块就整盘迁移。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-archive-lto-verify-deep-check">
  <img src="/images/diagrams/zh/post-post-archive-lto-verify-check-zh.svg" width="1280" height="720" alt="冷备归档校验：LTO 或硬盘 3 年还能不能读 开工前三步现场核对示意图">
</figure>

## 先看结论
结论：冷备 3 步：归档写校验值、每年抽检 1 份、3 年全量核对；1 个坏块就整盘迁移，不逐文件硬修。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 冷备归档校验：LTO 或硬盘 3 年还能不能读相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |

## 怎么做
1. 写校验值：归档完成时为每个文件生成 SHA256 清单，和文件一起存 2 份，1 份跟介质 1 份异地。
2. 每年抽检：每年固定日期抽 1 份文件读回并对比 SHA256，记录读取速度与是否有错误。
3. 3 年全量核对：第 3 年对整盘做全量校验，比较清单，任何 1 个文件哈希不符就标记坏块。
4. 迁移而非修补：确认坏块后整盘复制到新硬盘或新 LTO 带，重新生成校验清单，旧介质保留 30 天再退役。
<a href="../../assets/templates/post-archive-lto-verify-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：归档 2TB、每年抽检 1 份、第 3 年全量校验。复算：3 年共抽检 3 次加 1 次全量共 4 次读取；若硬盘年故障率约 1%，3 年累计风险约 3%；校验清单 2 份，异地 1 份同介质 1 份。复测：第 3 年全量核对所有文件 SHA256 一致，迁移后新清单 1 份与原清单逐行核对通过。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 「写校验值」这一步没有达到记录要求 | 先停下核对「写校验值」的输入与记录，确认问题来源后再继续 | 重做「写校验值」并留下 1 条可复算结果 |
| 「每年抽检」这一步没有达到记录要求 | 先停下核对「每年抽检」的输入与记录，确认问题来源后再继续 | 重做「每年抽检」并留下 1 条可复算结果 |
| 「3 年全量核对」这一步没有达到记录要求 | 先停下核对「3 年全量核对」的输入与记录，确认问题来源后再继续 | 重做「3 年全量核对」并留下 1 条可复算结果 |
| 「迁移而非修补」这一步没有达到记录要求 | 先停下核对「迁移而非修补」的输入与记录，确认问题来源后再继续 | 重做「迁移而非修补」并留下 1 条可复算结果 |

## 失败与修复
- 「写校验值」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「写校验值」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「每年抽检」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「每年抽检」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「3 年全量核对」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「3 年全量核对」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。

## 验收
- [ ] 第1步完成：写校验值：归档完成时为每个文件生成 SHA256 清单，和文件一起存 2 份，1 份跟介质 1 份异地。
- [ ] 第2步完成：每年抽检：每年固定日期抽 1 份文件读回并对比 SHA256，记录读取速度与是否有错误。
- [ ] 第3步完成：3 年全量核对：第 3 年对整盘做全量校验，比较清单，任何 1 个文件哈希不符就标记坏块。
- [ ] 第4步完成：迁移而非修补：确认坏块后整盘复制到新硬盘或新 LTO 带，重新生成校验清单，旧介质保留 30 天再退役。

## 同站延伸
<a href="../post-hdr-deliver-simul/">HDR 与 SDR 同交：1 条时间线输出 2 版的 4 个检查点</a> · <a href="../post-dolby-atmos-stereo/">沉浸声混音：5.1 总线降到立体声不塌的 3 步</a>
<figure class="article-photo" data-media-id="photo-post-editing-file-el-tovar-hotel-inside-staircase" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-editing-file-el-tovar-hotel-inside-staircase-400.webp 640w, /assets/media/derived/photo-post-editing-file-el-tovar-hotel-inside-staircase-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-editing-file-el-tovar-hotel-inside-staircase-800.webp" alt="冷备归档校验：LTO 或硬盘 3 年还能不能读 相关场景与器材的图库示意照片" width="1280" height="860" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>题图（图库照片）：冷备归档校验：LTO 或硬盘 3 年还能不能读。 <span class="media-credit">摄影：This Photo was taken by Wolfgang Moroder. Feel free to use my photos, but please mention me as the author and send me a message. This image is not in the pub... · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。剪辑、调色与声音参数会随软件版本、播放设备和监听环境变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
