---
id: post.article.post-loudness-dialogue-first
site: post
type: article
lang: zh
route_role: core
translation_key: post.article.post-loudness-dialogue-first
translation_status: source
title: "对白优先混音：-16 LUFS 下音乐与音效怎么让位"
summary: "混音先把对白定在目标响度：整体成片 -16 LUFS，对白瞬时峰值不超过 -3dBTP，音乐在对白出现时自动压低 6dB，音效只留 1 个重点不抢字。"
slug: post-loudness-dialogue-first
aliases: [post-loudness-dialogue-first]
canonical_site: post
canonical_path: /article/post-loudness-dialogue-first/
status: published
difficulty: advanced
stage: post
format: guide
diagram: /images/diagrams/zh/cr-post-loudness-dialogue-first-zh.svg
diagram_alt: "对白优先混音：-16 LUFS 下音乐与音效怎么让位 四步检查示意图"
diagram_caption: "看对白优先混音：对白 -16 LUFS、音乐侧链降 6dB、真峰值 ≤ -3dBTP。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
content_type: practical-guide
formats: []
stages: ["script", "sound", "finish"]
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="post-loudness-dialogue-first-core">
  <img src="/images/diagrams/zh/cr-post-loudness-dialogue-first-zh.svg" width="1280" height="720" alt="对白优先混音：-16 LUFS 下音乐与音效怎么让位 四步检查示意图">
  <figcaption>看对白优先混音：对白 -16 LUFS、音乐侧链降 6dB、真峰值 ≤ -3dBTP。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-loudness-dialogue-first-deep-check">
  <img src="/images/diagrams/zh/post-post-loudness-dialogue-first-check-zh.svg" width="1280" height="720" alt="对白优先混音：-16 LUFS 下音乐与音效怎么让位 开工前三步现场核对示意图">
</figure>

## 先看结论
结论：混音顺序：先让对白达到 -16 LUFS、峰值不超 -3dBTP，再用 6dB 侧链压低音乐，音效峰值避开对白频段。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 对白优先混音：-16 LUFS 下音乐与音效怎么让位相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |

## 怎么做
1. 定对白：只保留对白轨，把平均响度拉到 -16 LUFS 左右，检查真峰值不超过 -3dBTP。
2. 压音乐：给音乐加侧链压缩，对白出现时压低 6dB，起音 50ms、释放 300ms，避免音乐忽大忽小。
3. 放音效：每个场景最多留 1 个重点音效，频段与对白错开，关键台词前后各留 100ms 空隙。
4. 整体复测：导出后测综合响度、真峰值与对白清晰度，在手机外放听 1 遍确认每句都能听清。
<a href="../../assets/templates/post-loudness-dialogue-first-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：对白 -16 LUFS、音乐 -20 LUFS 但侧链压低 6dB、音效 -18 LUFS。复算：对白与音乐差 -16 − (-20) = 4dB，侧链后音乐降至 -26 LUFS，差 10dB；真峰值上限 -3dBTP；每句前后各 100ms 共 200ms 空隙。复测：综合响度落在 -16 ±1 LUFS、真峰值 ≤ -3dBTP。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 「定对白」这一步没有达到记录要求 | 先停下核对「定对白」的输入与记录，确认问题来源后再继续 | 重做「定对白」并留下 1 条可复算结果 |
| 「压音乐」这一步没有达到记录要求 | 先停下核对「压音乐」的输入与记录，确认问题来源后再继续 | 重做「压音乐」并留下 1 条可复算结果 |
| 「放音效」这一步没有达到记录要求 | 先停下核对「放音效」的输入与记录，确认问题来源后再继续 | 重做「放音效」并留下 1 条可复算结果 |
| 「整体复测」这一步没有达到记录要求 | 先停下核对「整体复测」的输入与记录，确认问题来源后再继续 | 重做「整体复测」并留下 1 条可复算结果 |

## 失败与修复
- 「定对白」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「定对白」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「压音乐」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「压音乐」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「放音效」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「放音效」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。

## 验收
- [ ] 第1步完成：定对白：只保留对白轨，把平均响度拉到 -16 LUFS 左右，检查真峰值不超过 -3dBTP。
- [ ] 第2步完成：压音乐：给音乐加侧链压缩，对白出现时压低 6dB，起音 50ms、释放 300ms，避免音乐忽大忽小。
- [ ] 第3步完成：放音效：每个场景最多留 1 个重点音效，频段与对白错开，关键台词前后各留 100ms 空隙。
- [ ] 第4步完成：整体复测：导出后测综合响度、真峰值与对白清晰度，在手机外放听 1 遍确认每句都能听清。

## 同站延伸
<a href="../post-subtitle-burn-vs-srt/">字幕烧录还是外挂：3 个平台规格怎么选</a> · <a href="../post-color-management-aces/">多机位色彩管理：3 台不同相机进 1 条时间线怎么统一</a>
<figure class="article-photo" data-media-id="photo-post-studio-2-48-track-desk-53720747939" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-studio-2-48-track-desk-53720747939-400.webp 640w, /assets/media/derived/photo-post-studio-2-48-track-desk-53720747939-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-studio-2-48-track-desk-53720747939-800.webp" alt="对白优先混音：-16 LUFS 下音乐与音效怎么让位 相关场景与器材的图库示意照片" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>题图（图库照片）：对白优先混音：-16 LUFS 下音乐与音效怎么让位。 <span class="media-credit">摄影：Steve Knight from Halstead, United Kingdom · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。剪辑、调色与声音参数会随软件版本、播放设备和监听环境变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
