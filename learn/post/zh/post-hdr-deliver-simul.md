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
---
<!-- DEEP_DIVE_START -->
<p>任务：围绕“HDR 与 SDR 同交：1 条时间线输出 2 版的 4 个检查点”，HDR 母版优先：先以 HDR 完成调色，再用色彩管理转换输出 SDR，2 版分别检查高光、肤色、字幕亮度与峰值 nit。 读完能按 4 步执行并用一个数值算例复算结果。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="post-hdr-deliver-simul-core">
  <img src="/images/diagrams/zh/cr-post-hdr-deliver-simul-zh.svg" width="1280" height="720" alt="HDR 与 SDR 同交：1 条时间线输出 2 版的 4 个检查点 四步检查示意图">
  <figcaption>看 HDR/SDR 双交：1000nit 母版与 100nit 映射比 10 倍，抽 6 个画面核对高光和肤色。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-hdr-deliver-simul-deep-check">
  <img src="/images/diagrams/zh/post-post-hdr-deliver-simul-check-zh.svg" width="1280" height="720" alt="HDR 与 SDR 同交：1 条时间线输出 2 版的 4 个检查点 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：锁母版；建转换链。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论
结论：HDR 母版优先：先以 HDR 完成调色，再用色彩管理转换输出 SDR，2 版分别检查高光、肤色、字幕亮度与峰值 nit。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| HDR 与 SDR 同交：1 条时间线输出 2 版的 4 个检查点相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |
| 已有基础素材或可测场景 | 按示例口径记录输入、计算与复测结果 | 没有原始参数且无法复测的项目 |

## 怎么做
1. 锁母版：在 HDR 时间线完成调色并检查波形，确认高光峰值不超过交付规范上限，如 1000nit 母版封顶。
2. 建转换链：用项目色彩管理或官方 LUT 从 HDR 转到 SDR，以 Rec.709 / Gamma 2.4 输出，不手工硬压对比。
3. 逐镜核对：重点看窗户、灯光与肤色 3 类镜头，检查 SDR 高光是否剪平、HDR 暗部是否发灰。
4. 双版比对：导出 HDR 与 SDR 各 1 条，记录峰值 nit、平均亮度与字幕白场值，播放器同时过一遍。
<a href="../../assets/templates/post-hdr-deliver-simul-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：HDR 母版峰值 1000nit、SDR 目标峰值 100nit、2 版时长 60 秒。复算：峰值比 1000 ÷ 100 = 10 倍；HDR 峰值达到 85% 即 850nit 时，SDR 映射应落在 85nit 左右，许可偏差 ±5nit；逐镜检查 60 秒按 3 类重点镜头各抽 2 个共 6 个画面。复测：波形对比 6 个画面，高光与肤色偏差记录在表。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| HDR 与 SDR 同交：1 条时间线输出 2 版的 4 个检查点第1步：锁母版出现偏差 | 停在第1步核对输入与记录，再决定是否继续 | 按第1步“锁母版”重做并留下 1 条可复算结果 |
| HDR 与 SDR 同交：1 条时间线输出 2 版的 4 个检查点第2步：建转换链出现偏差 | 停在第2步核对输入与记录，再决定是否继续 | 按第2步“建转换链”重做并留下 1 条可复算结果 |
| HDR 与 SDR 同交：1 条时间线输出 2 版的 4 个检查点第3步：逐镜核对出现偏差 | 停在第3步核对输入与记录，再决定是否继续 | 按第3步“逐镜核对”重做并留下 1 条可复算结果 |
| HDR 与 SDR 同交：1 条时间线输出 2 版的 4 个检查点第4步：双版比对出现偏差 | 停在第4步核对输入与记录，再决定是否继续 | 按第4步“双版比对”重做并留下 1 条可复算结果 |

## 失败与修复
- 症状：锁母版没有留下可核对记录；原因：跳过了第1步的输入与口径确认；修复：回到第1步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：建转换链没有留下可核对记录；原因：跳过了第2步的输入与口径确认；修复：回到第2步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：逐镜核对没有留下可核对记录；原因：跳过了第3步的输入与口径确认；修复：回到第3步重做，补 1 个输入、1 次计算与 1 次复测。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“HDR 与 SDR 同交：1 条时间线输出 2 版的 4 个检查点第1步：锁母版出现偏差”，优先动作是“停在第1步核对输入与记录，再决定是否继续”，验证时看“按第1步“锁母版”重做并留下 1 条可复算结果”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“第1步完成：锁母版：在 HDR 时间线完成调色并检查波形，确认高光峰值不超过交付规范上限，如 1000nit 母版封顶。”作为第一项，配合“锁母版：在 HDR 时间线完成调色并检查波形，确认高光峰值不超过交付规范上限，如 1000nit 母版封顶。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 第1步完成：锁母版：在 HDR 时间线完成调色并检查波形，确认高光峰值不超过交付规范上限，如 1000nit 母版封顶。
- [ ] 第2步完成：建转换链：用项目色彩管理或官方 LUT 从 HDR 转到 SDR，以 Rec.709 / Gamma 2.4 输出，不手工硬压对比。
- [ ] 第3步完成：逐镜核对：重点看窗户、灯光与肤色 3 类镜头，检查 SDR 高光是否剪平、HDR 暗部是否发灰。
- [ ] 第4步完成：双版比对：导出 HDR 与 SDR 各 1 条，记录峰值 nit、平均亮度与字幕白场值，播放器同时过一遍。
- [ ] 按示例复算 1 次并复测 1 次，结果落在设定误差内

## 同站延伸
<a href="../post-dolby-atmos-stereo/">沉浸声混音：5.1 总线降到立体声不塌的 3 步</a> · <a href="../post-proxy-crash-recovery/">剪辑崩溃恢复：自动保存、代理与备份 3 层怎么设</a>
<p>延伸阅读：<a href="https://post.tvcn.org/article/rough-cut/">粗剪</a> · <a href="https://post.tvcn.org/article/color/">调色</a></p>
<figure class="article-photo" data-media-id="photo-post-red-rose-in-a-basket-no-edits-perform-post-produ" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-red-rose-in-a-basket-no-edits-perform-post-produ-400.webp 640w, /assets/media/derived/photo-post-red-rose-in-a-basket-no-edits-perform-post-produ-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-red-rose-in-a-basket-no-edits-perform-post-produ-800.webp" alt="HDR 与 SDR 同交：1 条时间线输出 2 版的 4 个检查点 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：HDR 与 SDR 同交：1 条时间线输出 2 版的 4 个检查点。 <span class="media-credit">摄影：Sabalo22 · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
