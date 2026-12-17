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
---
<!-- DEEP_DIVE_START -->
<p>任务：围绕“冷备归档校验：LTO 或硬盘 3 年还能不能读”，冷备 3 步：归档写校验值、每年抽检 1 份、3 年全量核对；1 个坏块就整盘迁移，不逐文件硬修。 读完能按 4 步执行并用一个数值算例复算结果。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="post-archive-lto-verify-core">
  <img src="/images/diagrams/zh/cr-post-archive-lto-verify-zh.svg" width="1280" height="720" alt="冷备归档校验：LTO 或硬盘 3 年还能不能读 四步检查示意图">
  <figcaption>看冷备校验：归档写 SHA256、每年抽检 1 份、第 3 年全量核对，坏 1 块就整盘迁移。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-archive-lto-verify-deep-check">
  <img src="/images/diagrams/zh/post-post-archive-lto-verify-check-zh.svg" width="1280" height="720" alt="冷备归档校验：LTO 或硬盘 3 年还能不能读 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：写校验值；每年抽检。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论
结论：冷备 3 步：归档写校验值、每年抽检 1 份、3 年全量核对；1 个坏块就整盘迁移，不逐文件硬修。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 冷备归档校验：LTO 或硬盘 3 年还能不能读相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |
| 已有基础素材或可测场景 | 按示例口径记录输入、计算与复测结果 | 没有原始参数且无法复测的项目 |

## 怎么做
1. 写校验值：归档完成时为每个文件生成 SHA256 清单，和文件一起存 2 份，1 份跟介质 1 份异地。
2. 每年抽检：每年固定日期抽 1 份文件读回并对比 SHA256，记录读取速度与是否有错误。
3. 3 年全量核对：第 3 年对整盘做全量校验，比较清单，任何 1 个文件哈希不符就标记坏块。
4. 迁移而非修补：确认坏块后整盘复制到新硬盘或新 LTO 带，重新生成校验清单，旧介质保留 30 天再退役。
<a href="../../assets/templates/post-archive-lto-verify-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：归档 2TB、每年抽检 1 份、第 3 年全量校验。复算：3 年共抽检 3 次加 1 次全量共 4 次读取；若硬盘年故障率约 1%，3 年累计风险约 3%；校验清单 2 份，异地 1 份同介质 1 份。复测：第 3 年全量核对所有文件 SHA256 一致，迁移后新清单 1 份与原清单逐行核对通过。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 冷备归档校验：LTO 或硬盘 3 年还能不能读第1步：写校验值出现偏差 | 停在第1步核对输入与记录，再决定是否继续 | 按第1步“写校验值”重做并留下 1 条可复算结果 |
| 冷备归档校验：LTO 或硬盘 3 年还能不能读第2步：每年抽检出现偏差 | 停在第2步核对输入与记录，再决定是否继续 | 按第2步“每年抽检”重做并留下 1 条可复算结果 |
| 冷备归档校验：LTO 或硬盘 3 年还能不能读第3步：3 年全量核对出现偏差 | 停在第3步核对输入与记录，再决定是否继续 | 按第3步“3 年全量核对”重做并留下 1 条可复算结果 |
| 冷备归档校验：LTO 或硬盘 3 年还能不能读第4步：迁移而非修补出现偏差 | 停在第4步核对输入与记录，再决定是否继续 | 按第4步“迁移而非修补”重做并留下 1 条可复算结果 |

## 失败与修复
- 症状：写校验值没有留下可核对记录；原因：跳过了第1步的输入与口径确认；修复：回到第1步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：每年抽检没有留下可核对记录；原因：跳过了第2步的输入与口径确认；修复：回到第2步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：3 年全量核对没有留下可核对记录；原因：跳过了第3步的输入与口径确认；修复：回到第3步重做，补 1 个输入、1 次计算与 1 次复测。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“冷备归档校验：LTO 或硬盘 3 年还能不能读第1步：写校验值出现偏差”，优先动作是“停在第1步核对输入与记录，再决定是否继续”，验证时看“按第1步“写校验值”重做并留下 1 条可复算结果”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“第1步完成：写校验值：归档完成时为每个文件生成 SHA256 清单，和文件一起存 2 份，1 份跟介质 1 份异地。”作为第一项，配合“写校验值：归档完成时为每个文件生成 SHA256 清单，和文件一起存 2 份，1 份跟介质 1 份异地。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 第1步完成：写校验值：归档完成时为每个文件生成 SHA256 清单，和文件一起存 2 份，1 份跟介质 1 份异地。
- [ ] 第2步完成：每年抽检：每年固定日期抽 1 份文件读回并对比 SHA256，记录读取速度与是否有错误。
- [ ] 第3步完成：3 年全量核对：第 3 年对整盘做全量校验，比较清单，任何 1 个文件哈希不符就标记坏块。
- [ ] 第4步完成：迁移而非修补：确认坏块后整盘复制到新硬盘或新 LTO 带，重新生成校验清单，旧介质保留 30 天再退役。
- [ ] 按示例复算 1 次并复测 1 次，结果落在设定误差内

## 同站延伸
<a href="../post-hdr-deliver-simul/">HDR 与 SDR 同交：1 条时间线输出 2 版的 4 个检查点</a> · <a href="../post-dolby-atmos-stereo/">沉浸声混音：5.1 总线降到立体声不塌的 3 步</a>
<p>延伸阅读：<a href="https://post.tvcn.org/article/rough-cut/">粗剪</a> · <a href="https://post.tvcn.org/article/color/">调色</a></p>
<figure class="article-photo" data-media-id="photo-post-editing-file-el-tovar-hotel-inside-staircase" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-editing-file-el-tovar-hotel-inside-staircase-400.webp 640w, /assets/media/derived/photo-post-editing-file-el-tovar-hotel-inside-staircase-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-editing-file-el-tovar-hotel-inside-staircase-800.webp" alt="冷备归档校验：LTO 或硬盘 3 年还能不能读 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="860" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：冷备归档校验：LTO 或硬盘 3 年还能不能读。 <span class="media-credit">摄影：This Photo was taken by Wolfgang Moroder. Feel free to use my photos, but please mention me as the author and send me a message. This image is not in the pub... · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
