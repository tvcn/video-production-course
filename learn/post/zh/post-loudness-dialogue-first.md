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
---
<!-- DEEP_DIVE_START -->
<p>任务：围绕“对白优先混音：-16 LUFS 下音乐与音效怎么让位”，混音顺序：先让对白达到 -16 LUFS、峰值不超 -3dBTP，再用 6dB 侧链压低音乐，音效峰值避开对白频段。 读完能按 4 步执行并用一个数值算例复算结果。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="post-loudness-dialogue-first-core">
  <img src="/images/diagrams/zh/cr-post-loudness-dialogue-first-zh.svg" width="1280" height="720" alt="对白优先混音：-16 LUFS 下音乐与音效怎么让位 四步检查示意图">
  <figcaption>看对白优先混音：对白 -16 LUFS、音乐侧链降 6dB、真峰值 ≤ -3dBTP。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-loudness-dialogue-first-deep-check">
  <img src="/images/diagrams/zh/post-post-loudness-dialogue-first-check-zh.svg" width="1280" height="720" alt="对白优先混音：-16 LUFS 下音乐与音效怎么让位 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：定对白；压音乐。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论
结论：混音顺序：先让对白达到 -16 LUFS、峰值不超 -3dBTP，再用 6dB 侧链压低音乐，音效峰值避开对白频段。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 对白优先混音：-16 LUFS 下音乐与音效怎么让位相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |
| 已有基础素材或可测场景 | 按示例口径记录输入、计算与复测结果 | 没有原始参数且无法复测的项目 |

## 怎么做
1. 定对白：只保留对白轨，把平均响度拉到 -16 LUFS 左右，检查真峰值不超过 -3dBTP。
2. 压音乐：给音乐加侧链压缩，对白出现时压低 6dB，起音 50ms、释放 300ms，避免音乐忽大忽小。
3. 放音效：每个场景最多留 1 个重点音效，频段与对白错开，关键台词前后各留 100ms 空隙。
4. 整体复测：导出后测综合响度、真峰值与对白清晰度，在手机外放听 1 遍确认每句都能听清。
<a href="../../assets/templates/post-loudness-dialogue-first-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：对白 -16 LUFS、音乐 -20 LUFS 但侧链压低 6dB、音效 -18 LUFS。复算：对白与音乐差 -16 − (-20) = 4dB，侧链后音乐降至 -26 LUFS，差 10dB；真峰值上限 -3dBTP；每句前后各 100ms 共 200ms 空隙。复测：综合响度落在 -16 ±1 LUFS、真峰值 ≤ -3dBTP。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 对白优先混音：-16 LUFS 下音乐与音效怎么让位第1步：定对白出现偏差 | 停在第1步核对输入与记录，再决定是否继续 | 按第1步“定对白”重做并留下 1 条可复算结果 |
| 对白优先混音：-16 LUFS 下音乐与音效怎么让位第2步：压音乐出现偏差 | 停在第2步核对输入与记录，再决定是否继续 | 按第2步“压音乐”重做并留下 1 条可复算结果 |
| 对白优先混音：-16 LUFS 下音乐与音效怎么让位第3步：放音效出现偏差 | 停在第3步核对输入与记录，再决定是否继续 | 按第3步“放音效”重做并留下 1 条可复算结果 |
| 对白优先混音：-16 LUFS 下音乐与音效怎么让位第4步：整体复测出现偏差 | 停在第4步核对输入与记录，再决定是否继续 | 按第4步“整体复测”重做并留下 1 条可复算结果 |

## 失败与修复
- 症状：定对白没有留下可核对记录；原因：跳过了第1步的输入与口径确认；修复：回到第1步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：压音乐没有留下可核对记录；原因：跳过了第2步的输入与口径确认；修复：回到第2步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：放音效没有留下可核对记录；原因：跳过了第3步的输入与口径确认；修复：回到第3步重做，补 1 个输入、1 次计算与 1 次复测。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“对白优先混音：-16 LUFS 下音乐与音效怎么让位第1步：定对白出现偏差”，优先动作是“停在第1步核对输入与记录，再决定是否继续”，验证时看“按第1步“定对白”重做并留下 1 条可复算结果”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“第1步完成：定对白：只保留对白轨，把平均响度拉到 -16 LUFS 左右，检查真峰值不超过 -3dBTP。”作为第一项，配合“定对白：只保留对白轨，把平均响度拉到 -16 LUFS 左右，检查真峰值不超过 -3dBTP。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 第1步完成：定对白：只保留对白轨，把平均响度拉到 -16 LUFS 左右，检查真峰值不超过 -3dBTP。
- [ ] 第2步完成：压音乐：给音乐加侧链压缩，对白出现时压低 6dB，起音 50ms、释放 300ms，避免音乐忽大忽小。
- [ ] 第3步完成：放音效：每个场景最多留 1 个重点音效，频段与对白错开，关键台词前后各留 100ms 空隙。
- [ ] 第4步完成：整体复测：导出后测综合响度、真峰值与对白清晰度，在手机外放听 1 遍确认每句都能听清。
- [ ] 按示例复算 1 次并复测 1 次，结果落在设定误差内

## 同站延伸
<a href="../post-subtitle-burn-vs-srt/">字幕烧录还是外挂：3 个平台规格怎么选</a> · <a href="../post-color-management-aces/">多机位色彩管理：3 台不同相机进 1 条时间线怎么统一</a>
<p>延伸阅读：<a href="https://post.tvcn.org/article/rough-cut/">粗剪</a> · <a href="https://post.tvcn.org/article/color/">调色</a></p>
<figure class="article-photo" data-media-id="photo-post-studio-2-48-track-desk-53720747939" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-studio-2-48-track-desk-53720747939-400.webp 640w, /assets/media/derived/photo-post-studio-2-48-track-desk-53720747939-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-studio-2-48-track-desk-53720747939-800.webp" alt="对白优先混音：-16 LUFS 下音乐与音效怎么让位 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：对白优先混音：-16 LUFS 下音乐与音效怎么让位。 <span class="media-credit">摄影：Steve Knight from Halstead, United Kingdom · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
