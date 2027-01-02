---
id: tools.tool.tool-delivery-spec-check
site: tools
type: tool
lang: zh
route_role: core
translation_key: tools.tool.tool-delivery-spec-check
translation_status: source
title: "平台交付规格：竖屏 3 个常见被拒原因与修正"
summary: "竖屏视频被平台压缩或拒收，先查 3 项：分辨率不是 1080×1920、码率过高导致二次压缩、音轨不是 AAC 立体声 48kHz；按平台规格导出再上传。"
slug: tool-delivery-spec-check
aliases: [tool-delivery-spec-check]
canonical_site: tools
canonical_path: /article/tool-delivery-spec-check/
status: published
difficulty: intermediate
stage: delivery
format: guide
diagram: /images/diagrams/zh/cr-tool-delivery-spec-check-zh.svg
diagram_alt: "平台交付规格：竖屏 3 个常见被拒原因与修正 四步检查示意图"
diagram_caption: "看竖屏规格：1080×1920、10Mbps 约 75MB/分钟、上下各留 192 像素安全区。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [tools.producing.call-sheet, tools.producing.budget-map, tools.camera.camera-choice]
content_type: practical-guide
formats: []
stages: ["generation", "finish"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="tool-delivery-spec-check-core">
  <img src="/images/diagrams/zh/cr-tool-delivery-spec-check-zh.svg" width="1280" height="720" alt="平台交付规格：竖屏 3 个常见被拒原因与修正 四步检查示意图">
  <figcaption>看竖屏规格：1080×1920、10Mbps 约 75MB/分钟、上下各留 192 像素安全区。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-delivery-spec-check-deep-check">
  <img src="/images/diagrams/zh/tools-tool-delivery-spec-check-check-zh.svg" width="1280" height="720" alt="平台交付规格：竖屏 3 个常见被拒原因与修正 开工前三步现场核对示意图">
</figure>

## 先看结论
结论：竖屏规格 3 查：1080×1920 分辨率、码率匹配平台推荐、AAC 48kHz 立体声；安全区上下各留 10% 不被 UI 遮挡。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 平台交付规格：竖屏 3 个常见被拒原因与修正相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |

## 怎么做
1. 查分辨率：确认导出为 1080×1920、9:16、方形像素，不用 720×1280 冒充 1080p 避免二次放大。
2. 对码率：查平台当前推荐上传码率，取推荐值附近而非盲目拉高 50Mbps，码率过高平台仍会压缩。
3. 听音轨：确认 AAC、48kHz、双声道，峰值不超过 -3dBTP，避免单声道在一侧耳朵没声。
4. 看安全区：把标题和字幕放在上下各留 10% 的中间区域，导出 1 条上传预览核对界面遮挡。
<a href="../../assets/templates/tool-delivery-spec-check-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：1080×1920、推荐码率 10Mbps、安全区上下各 10%。复算：竖屏高度 1920，上下各留 10% 即各 192 像素，中间可用高度 1920 − 384 = 1536 像素，占 80%；码率取推荐 10Mbps 附近，60 秒大小约 10 × 60 ÷ 8 = 75MB。复测：上传预览中标题与字幕无被平台按钮遮挡。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 「查分辨率」这一步没有达到记录要求 | 先停下核对「查分辨率」的输入与记录，确认问题来源后再继续 | 重做「查分辨率」并留下 1 条可复算结果 |
| 「对码率」这一步没有达到记录要求 | 先停下核对「对码率」的输入与记录，确认问题来源后再继续 | 重做「对码率」并留下 1 条可复算结果 |
| 「听音轨」这一步没有达到记录要求 | 先停下核对「听音轨」的输入与记录，确认问题来源后再继续 | 重做「听音轨」并留下 1 条可复算结果 |
| 「看安全区」这一步没有达到记录要求 | 先停下核对「看安全区」的输入与记录，确认问题来源后再继续 | 重做「看安全区」并留下 1 条可复算结果 |

## 失败与修复
- 「查分辨率」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「查分辨率」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「对码率」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「对码率」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「听音轨」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「听音轨」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。

## 验收
- [ ] 第1步完成：查分辨率：确认导出为 1080×1920、9:16、方形像素，不用 720×1280 冒充 1080p 避免二次放大。
- [ ] 第2步完成：对码率：查平台当前推荐上传码率，取推荐值附近而非盲目拉高 50Mbps，码率过高平台仍会压缩。
- [ ] 第3步完成：听音轨：确认 AAC、48kHz、双声道，峰值不超过 -3dBTP，避免单声道在一侧耳朵没声。
- [ ] 第4步完成：看安全区：把标题和字幕放在上下各留 10% 的中间区域，导出 1 条上传预览核对界面遮挡。

## 同站延伸
<a href="../tool-aspect-pixel-calc/">画幅像素换算：1920×1080 裁 9:16 还剩多少像素</a> · <a href="../tool-battery-runtime-calc/">电池续航计算：4 块 50Wh 能撑几小时怎么算</a>
<figure class="article-photo" data-media-id="photo-tools-microphone-poised-above-drums-in-a-cozy-studio-s" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-microphone-poised-above-drums-in-a-cozy-studio-s-400.webp 640w, /assets/media/derived/photo-tools-microphone-poised-above-drums-in-a-cozy-studio-s-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-microphone-poised-above-drums-in-a-cozy-studio-s-800.webp" alt="平台交付规格：竖屏 3 个常见被拒原因与修正 相关场景与器材的图库示意照片" width="1280" height="851" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>题图（图库照片）：平台交付规格：竖屏 3 个常见被拒原因与修正。 <span class="media-credit">摄影：Shixart1985 · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。工具规格、价格、地区可用性和软件版本会随时间变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
