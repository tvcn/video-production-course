---
id: post.article.post-deliver-ffmpeg-check
site: post
type: article
lang: zh
route_role: core
translation_key: post.article.post-deliver-ffmpeg-check
translation_status: source
title: "交付前技术检查：用 4 个参数查成片有没有坏"
summary: "交付前别只看播放器能播：查分辨率与帧率、音频采样率与声道、总时长、码率与封装 4 组参数，任何 1 项与规格表不符就重导。"
slug: post-deliver-ffmpeg-check
aliases: [post-deliver-ffmpeg-check]
canonical_site: post
canonical_path: /article/post-deliver-ffmpeg-check/
status: published
difficulty: intermediate
stage: delivery
format: guide
diagram: /images/diagrams/zh/cr-post-deliver-ffmpeg-check-zh.svg
diagram_alt: "交付前技术检查：用 4 个参数查成片有没有坏 四步检查示意图"
diagram_caption: "看交付技术检查：1080p25、48kHz 双声道、60 秒，视频 90MB 加音频 11.5MB。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<!-- DEEP_DIVE_START -->
<p>任务：围绕“交付前技术检查：用 4 个参数查成片有没有坏”，成片技术检查 4 组：分辨率/帧率、音频采样率/声道、时长、编码/码率/封装，对照交付规格逐项打勾。 读完能按 4 步执行并用一个数值算例复算结果。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="post-deliver-ffmpeg-check-core">
  <img src="/images/diagrams/zh/cr-post-deliver-ffmpeg-check-zh.svg" width="1280" height="720" alt="交付前技术检查：用 4 个参数查成片有没有坏 四步检查示意图">
  <figcaption>看交付技术检查：1080p25、48kHz 双声道、60 秒，视频 90MB 加音频 11.5MB。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-deliver-ffmpeg-check-deep-check">
  <img src="/images/diagrams/zh/post-post-deliver-ffmpeg-check-check-zh.svg" width="1280" height="720" alt="交付前技术检查：用 4 个参数查成片有没有坏 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：读规格表；用工具读参数。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论
结论：成片技术检查 4 组：分辨率/帧率、音频采样率/声道、时长、编码/码率/封装，对照交付规格逐项打勾。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 交付前技术检查：用 4 个参数查成片有没有坏相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |
| 已有基础素材或可测场景 | 按示例口径记录输入、计算与复测结果 | 没有原始参数且无法复测的项目 |

## 怎么做
1. 读规格表：先拿平台或客户的交付规格，写清目标分辨率、帧率、视频编码、音频 48kHz 双声道与封装 MP4。
2. 用工具读参数：用媒体信息工具或命令行读出实际文件参数，不凭导出预设名字判断。
3. 逐项核对：4 组参数与规格逐项对比，重点听开头 1 秒有没有爆音、看尾帧有没有黑场多出 1 秒。
4. 留检查记录：把文件名、参数、时长与检查人写进交付清单，客户验收时可直接对应。
<a href="../../assets/templates/post-deliver-ffmpeg-check-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：目标 1920×1080、25fps、48kHz 双声道、时长 60 秒、H.264 12Mbps。复算：60 秒 12Mbps 视频大小约 12 × 60 ÷ 8 = 90MB；音频 48kHz × 2 声道 × 16bit = 1.536Mbps，60 秒约 11.5MB；总码率约 13.5Mbps。复测：读出 4 组参数逐项与规格表一致且首尾无多余黑帧。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 交付前技术检查：用 4 个参数查成片有没有坏第1步：读规格表出现偏差 | 停在第1步核对输入与记录，再决定是否继续 | 按第1步“读规格表”重做并留下 1 条可复算结果 |
| 交付前技术检查：用 4 个参数查成片有没有坏第2步：用工具读参数出现偏差 | 停在第2步核对输入与记录，再决定是否继续 | 按第2步“用工具读参数”重做并留下 1 条可复算结果 |
| 交付前技术检查：用 4 个参数查成片有没有坏第3步：逐项核对出现偏差 | 停在第3步核对输入与记录，再决定是否继续 | 按第3步“逐项核对”重做并留下 1 条可复算结果 |
| 交付前技术检查：用 4 个参数查成片有没有坏第4步：留检查记录出现偏差 | 停在第4步核对输入与记录，再决定是否继续 | 按第4步“留检查记录”重做并留下 1 条可复算结果 |

## 失败与修复
- 症状：读规格表没有留下可核对记录；原因：跳过了第1步的输入与口径确认；修复：回到第1步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：用工具读参数没有留下可核对记录；原因：跳过了第2步的输入与口径确认；修复：回到第2步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：逐项核对没有留下可核对记录；原因：跳过了第3步的输入与口径确认；修复：回到第3步重做，补 1 个输入、1 次计算与 1 次复测。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“交付前技术检查：用 4 个参数查成片有没有坏第1步：读规格表出现偏差”，优先动作是“停在第1步核对输入与记录，再决定是否继续”，验证时看“按第1步“读规格表”重做并留下 1 条可复算结果”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“第1步完成：读规格表：先拿平台或客户的交付规格，写清目标分辨率、帧率、视频编码、音频 48kHz 双声道与封装 MP4。”作为第一项，配合“读规格表：先拿平台或客户的交付规格，写清目标分辨率、帧率、视频编码、音频 48kHz 双声道与封装 MP4。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 第1步完成：读规格表：先拿平台或客户的交付规格，写清目标分辨率、帧率、视频编码、音频 48kHz 双声道与封装 MP4。
- [ ] 第2步完成：用工具读参数：用媒体信息工具或命令行读出实际文件参数，不凭导出预设名字判断。
- [ ] 第3步完成：逐项核对：4 组参数与规格逐项对比，重点听开头 1 秒有没有爆音、看尾帧有没有黑场多出 1 秒。
- [ ] 第4步完成：留检查记录：把文件名、参数、时长与检查人写进交付清单，客户验收时可直接对应。
- [ ] 按示例复算 1 次并复测 1 次，结果落在设定误差内

## 同站延伸
<a href="../post-titlesafe-thumbnail/">短视频封面：标题安全区与 3 个尺寸裁切</a> · <a href="../post-archive-lto-verify/">冷备归档校验：LTO 或硬盘 3 年还能不能读</a>
<p>延伸阅读：<a href="https://post.tvcn.org/article/rough-cut/">粗剪</a> · <a href="https://post.tvcn.org/article/color/">调色</a></p>
<figure class="article-photo" data-media-id="photo-post-studio-workshop-in-abramtsevo" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-studio-workshop-in-abramtsevo-400.webp 640w, /assets/media/derived/photo-post-studio-workshop-in-abramtsevo-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-studio-workshop-in-abramtsevo-800.webp" alt="交付前技术检查：用 4 个参数查成片有没有坏 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：交付前技术检查：用 4 个参数查成片有没有坏。 <span class="media-credit">摄影：Елена Нечипоренко · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
