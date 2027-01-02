---
id: post.article.post-hdr-deliver-simul
site: post
type: article
lang: zh
route_role: core
translation_key: post.article.post-hdr-deliver-simul
translation_status: source
title: "HDR 与 SDR 同交：1 条时间线输出 2 版的 4 个检查点"
summary: "同一条时间线交 HDR 与 SDR 两版，按 4 个检查点走：母版先定 HDR、用色域映射出 SDR、逐镜核对高光滚降与肤色、最后比对 2 版峰值亮度。"
slug: post-hdr-deliver-simul
aliases: [post-hdr-deliver-simul]
canonical_site: post
canonical_path: /article/post-hdr-deliver-simul/
status: published
difficulty: advanced
stage: delivery
format: guide
diagram: /images/diagrams/zh/cr-post-hdr-deliver-simul-zh.svg
diagram_alt: "HDR 与 SDR 同交：1 条时间线输出 2 版的 4 个检查点 四步检查示意图"
diagram_caption: "看 HDR/SDR 双交：1000nit 母版与 100nit 映射比 10 倍，抽 6 个画面核对高光和肤色。"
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
editorial_status: archived
editorial_action_date: 2027-01-02
editorial_archived_reason: "价格、地区、平台或授权时效强，未取得可长期复核的公开依据：从主索引撤下并加 noindex，仅保留历史记录。"
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="post-hdr-deliver-simul-core">
  <img src="/images/diagrams/zh/cr-post-hdr-deliver-simul-zh.svg" width="1280" height="720" alt="HDR 与 SDR 同交：1 条时间线输出 2 版的 4 个检查点 四步检查示意图">
  <figcaption>看 HDR/SDR 双交：1000nit 母版与 100nit 映射比 10 倍，抽 6 个画面核对高光和肤色。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-hdr-deliver-simul-deep-check">
  <img src="/images/diagrams/zh/post-post-hdr-deliver-simul-check-zh.svg" width="1280" height="720" alt="HDR 与 SDR 同交：1 条时间线输出 2 版的 4 个检查点 开工前三步现场核对示意图">
</figure>

## 先看结论
结论：HDR 母版优先：先以 HDR 完成调色，再用色彩管理转换输出 SDR，2 版分别检查高光、肤色、字幕亮度与峰值 nit。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| HDR 与 SDR 同交：1 条时间线输出 2 版的 4 个检查点相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |

## 怎么做
1. 锁母版：在 HDR 时间线完成调色并检查波形，确认高光峰值不超过交付规范上限，如 1000nit 母版封顶。
2. 建转换链：用项目色彩管理或官方 LUT 从 HDR 转到 SDR，以 Rec.709 / Gamma 2.4 输出，不手工硬压对比。
3. 逐镜核对：重点看窗户、灯光与肤色 3 类镜头，检查 SDR 高光是否剪平、HDR 暗部是否发灰。
4. 双版比对：导出 HDR 与 SDR 各 1 条，记录峰值 nit、平均亮度与字幕白场值，播放器同时过一遍。
<a href="../../assets/templates/post-hdr-deliver-simul-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：HDR 母版峰值 1000nit、SDR 目标峰值 100nit、2 版时长 60 秒。复算：峰值比 1000 ÷ 100 = 10 倍；HDR 峰值达到 85% 即 850nit 时，SDR 映射应落在 85nit 左右，许可偏差 ±5nit；逐镜检查 60 秒按 3 类重点镜头各抽 2 个共 6 个画面。复测：波形对比 6 个画面，高光与肤色偏差记录在表。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 「锁母版」这一步没有达到记录要求 | 先停下核对「锁母版」的输入与记录，确认问题来源后再继续 | 重做「锁母版」并留下 1 条可复算结果 |
| 「建转换链」这一步没有达到记录要求 | 先停下核对「建转换链」的输入与记录，确认问题来源后再继续 | 重做「建转换链」并留下 1 条可复算结果 |
| 「逐镜核对」这一步没有达到记录要求 | 先停下核对「逐镜核对」的输入与记录，确认问题来源后再继续 | 重做「逐镜核对」并留下 1 条可复算结果 |
| 「双版比对」这一步没有达到记录要求 | 先停下核对「双版比对」的输入与记录，确认问题来源后再继续 | 重做「双版比对」并留下 1 条可复算结果 |

## 失败与修复
- 「锁母版」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「锁母版」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「建转换链」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「建转换链」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「逐镜核对」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「逐镜核对」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。

## 验收
- [ ] 第1步完成：锁母版：在 HDR 时间线完成调色并检查波形，确认高光峰值不超过交付规范上限，如 1000nit 母版封顶。
- [ ] 第2步完成：建转换链：用项目色彩管理或官方 LUT 从 HDR 转到 SDR，以 Rec.709 / Gamma 2.4 输出，不手工硬压对比。
- [ ] 第3步完成：逐镜核对：重点看窗户、灯光与肤色 3 类镜头，检查 SDR 高光是否剪平、HDR 暗部是否发灰。
- [ ] 第4步完成：双版比对：导出 HDR 与 SDR 各 1 条，记录峰值 nit、平均亮度与字幕白场值，播放器同时过一遍。

## 同站延伸
<a href="../post-dolby-atmos-stereo/">沉浸声混音：5.1 总线降到立体声不塌的 3 步</a> · <a href="../post-proxy-crash-recovery/">剪辑崩溃恢复：自动保存、代理与备份 3 层怎么设</a>
<figure class="article-photo" data-media-id="photo-post-red-rose-in-a-basket-no-edits-perform-post-produ" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-red-rose-in-a-basket-no-edits-perform-post-produ-400.webp 640w, /assets/media/derived/photo-post-red-rose-in-a-basket-no-edits-perform-post-produ-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-red-rose-in-a-basket-no-edits-perform-post-produ-800.webp" alt="HDR 与 SDR 同交：1 条时间线输出 2 版的 4 个检查点 相关场景与器材的图库示意照片" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>题图（图库照片）：HDR 与 SDR 同交：1 条时间线输出 2 版的 4 个检查点。 <span class="media-credit">摄影：Sabalo22 · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。剪辑、调色与声音参数会随软件版本、播放设备和监听环境变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
