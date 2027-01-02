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
<figure data-media-id="post-deliver-ffmpeg-check-core">
  <img src="/images/diagrams/zh/cr-post-deliver-ffmpeg-check-zh.svg" width="1280" height="720" alt="交付前技术检查：用 4 个参数查成片有没有坏 四步检查示意图">
  <figcaption>看交付技术检查：1080p25、48kHz 双声道、60 秒，视频 90MB 加音频 11.5MB。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-deliver-ffmpeg-check-deep-check">
  <img src="/images/diagrams/zh/post-post-deliver-ffmpeg-check-check-zh.svg" width="1280" height="720" alt="交付前技术检查：用 4 个参数查成片有没有坏 开工前三步现场核对示意图">
</figure>

## 先看结论
结论：成片技术检查 4 组：分辨率/帧率、音频采样率/声道、时长、编码/码率/封装，对照交付规格逐项打勾。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 交付前技术检查：用 4 个参数查成片有没有坏相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |

## 怎么做
1. 读规格表：先拿平台或客户的交付规格，写清目标分辨率、帧率、视频编码、音频 48kHz 双声道与封装 MP4。
2. 用工具读参数：用媒体信息工具或命令行读出实际文件参数，不凭导出预设名字判断。
3. 逐项核对：4 组参数与规格逐项对比，重点听开头 1 秒有没有爆音、看尾帧有没有黑场多出 1 秒。
4. 留检查记录：把文件名、参数、时长与检查人写进交付清单，客户验收时可直接对应。
<a href="../../assets/templates/post-deliver-ffmpeg-check-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：目标 1920×1080、25fps、48kHz 双声道、时长 60 秒、H.264 12Mbps。复算：60 秒 12Mbps 视频大小约 12 × 60 ÷ 8 = 90MB；音频 48kHz × 2 声道 × 16bit = 1.536Mbps，60 秒约 11.5MB；总码率约 13.5Mbps。复测：读出 4 组参数逐项与规格表一致且首尾无多余黑帧。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 「读规格表」这一步没有达到记录要求 | 先停下核对「读规格表」的输入与记录，确认问题来源后再继续 | 重做「读规格表」并留下 1 条可复算结果 |
| 「用工具读参数」这一步没有达到记录要求 | 先停下核对「用工具读参数」的输入与记录，确认问题来源后再继续 | 重做「用工具读参数」并留下 1 条可复算结果 |
| 「逐项核对」这一步没有达到记录要求 | 先停下核对「逐项核对」的输入与记录，确认问题来源后再继续 | 重做「逐项核对」并留下 1 条可复算结果 |
| 「留检查记录」这一步没有达到记录要求 | 先停下核对「留检查记录」的输入与记录，确认问题来源后再继续 | 重做「留检查记录」并留下 1 条可复算结果 |

## 失败与修复
- 「读规格表」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「读规格表」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「用工具读参数」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「用工具读参数」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「逐项核对」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「逐项核对」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。

## 验收
- [ ] 第1步完成：读规格表：先拿平台或客户的交付规格，写清目标分辨率、帧率、视频编码、音频 48kHz 双声道与封装 MP4。
- [ ] 第2步完成：用工具读参数：用媒体信息工具或命令行读出实际文件参数，不凭导出预设名字判断。
- [ ] 第3步完成：逐项核对：4 组参数与规格逐项对比，重点听开头 1 秒有没有爆音、看尾帧有没有黑场多出 1 秒。
- [ ] 第4步完成：留检查记录：把文件名、参数、时长与检查人写进交付清单，客户验收时可直接对应。

## 同站延伸
<a href="../post-titlesafe-thumbnail/">短视频封面：标题安全区与 3 个尺寸裁切</a> · <a href="../post-archive-lto-verify/">冷备归档校验：LTO 或硬盘 3 年还能不能读</a>
<figure class="article-photo" data-media-id="photo-post-studio-workshop-in-abramtsevo" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-studio-workshop-in-abramtsevo-400.webp 640w, /assets/media/derived/photo-post-studio-workshop-in-abramtsevo-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-studio-workshop-in-abramtsevo-800.webp" alt="交付前技术检查：用 4 个参数查成片有没有坏 相关场景与器材的图库示意照片" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>题图（图库照片）：交付前技术检查：用 4 个参数查成片有没有坏。 <span class="media-credit">摄影：Елена Нечипоренко · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。剪辑、调色与声音参数会随软件版本、播放设备和监听环境变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
