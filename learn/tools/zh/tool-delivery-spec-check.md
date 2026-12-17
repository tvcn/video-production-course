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
---
<!-- DEEP_DIVE_START -->
<p>任务：围绕“平台交付规格：竖屏 3 个常见被拒原因与修正”，竖屏规格 3 查：1080×1920 分辨率、码率匹配平台推荐、AAC 48kHz 立体声；安全区上下各留 10% 不被 UI 遮挡。 读完能按 4 步执行并用一个数值算例复算结果。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="tool-delivery-spec-check-core">
  <img src="/images/diagrams/zh/cr-tool-delivery-spec-check-zh.svg" width="1280" height="720" alt="平台交付规格：竖屏 3 个常见被拒原因与修正 四步检查示意图">
  <figcaption>看竖屏规格：1080×1920、10Mbps 约 75MB/分钟、上下各留 192 像素安全区。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-delivery-spec-check-deep-check">
  <img src="/images/diagrams/zh/tools-tool-delivery-spec-check-check-zh.svg" width="1280" height="720" alt="平台交付规格：竖屏 3 个常见被拒原因与修正 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：查分辨率；对码率。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论
结论：竖屏规格 3 查：1080×1920 分辨率、码率匹配平台推荐、AAC 48kHz 立体声；安全区上下各留 10% 不被 UI 遮挡。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 平台交付规格：竖屏 3 个常见被拒原因与修正相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |
| 已有基础素材或可测场景 | 按示例口径记录输入、计算与复测结果 | 没有原始参数且无法复测的项目 |

## 怎么做
1. 查分辨率：确认导出为 1080×1920、9:16、方形像素，不用 720×1280 冒充 1080p 避免二次放大。
2. 对码率：查平台当前推荐上传码率，取推荐值附近而非盲目拉高 50Mbps，码率过高平台仍会压缩。
3. 听音轨：确认 AAC、48kHz、双声道，峰值不超过 -3dBTP，避免单声道在一侧耳朵没声。
4. 看安全区：把标题和字幕放在上下各留 10% 的中间区域，导出 1 条上传预览核对界面遮挡。
<a href="../../assets/templates/tool-delivery-spec-check-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：1080×1920、推荐码率 10Mbps、安全区上下各 10%。复算：竖屏高度 1920，上下各留 10% 即各 192 像素，中间可用高度 1920 − 384 = 1536 像素，占 80%；码率取推荐 10Mbps 附近，60 秒大小约 10 × 60 ÷ 8 = 75MB。复测：上传预览中标题与字幕无被平台按钮遮挡。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 平台交付规格：竖屏 3 个常见被拒原因与修正第1步：查分辨率出现偏差 | 停在第1步核对输入与记录，再决定是否继续 | 按第1步“查分辨率”重做并留下 1 条可复算结果 |
| 平台交付规格：竖屏 3 个常见被拒原因与修正第2步：对码率出现偏差 | 停在第2步核对输入与记录，再决定是否继续 | 按第2步“对码率”重做并留下 1 条可复算结果 |
| 平台交付规格：竖屏 3 个常见被拒原因与修正第3步：听音轨出现偏差 | 停在第3步核对输入与记录，再决定是否继续 | 按第3步“听音轨”重做并留下 1 条可复算结果 |
| 平台交付规格：竖屏 3 个常见被拒原因与修正第4步：看安全区出现偏差 | 停在第4步核对输入与记录，再决定是否继续 | 按第4步“看安全区”重做并留下 1 条可复算结果 |

## 失败与修复
- 症状：查分辨率没有留下可核对记录；原因：跳过了第1步的输入与口径确认；修复：回到第1步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：对码率没有留下可核对记录；原因：跳过了第2步的输入与口径确认；修复：回到第2步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：听音轨没有留下可核对记录；原因：跳过了第3步的输入与口径确认；修复：回到第3步重做，补 1 个输入、1 次计算与 1 次复测。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“平台交付规格：竖屏 3 个常见被拒原因与修正第1步：查分辨率出现偏差”，优先动作是“停在第1步核对输入与记录，再决定是否继续”，验证时看“按第1步“查分辨率”重做并留下 1 条可复算结果”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“第1步完成：查分辨率：确认导出为 1080×1920、9:16、方形像素，不用 720×1280 冒充 1080p 避免二次放大。”作为第一项，配合“查分辨率：确认导出为 1080×1920、9:16、方形像素，不用 720×1280 冒充 1080p 避免二次放大。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 第1步完成：查分辨率：确认导出为 1080×1920、9:16、方形像素，不用 720×1280 冒充 1080p 避免二次放大。
- [ ] 第2步完成：对码率：查平台当前推荐上传码率，取推荐值附近而非盲目拉高 50Mbps，码率过高平台仍会压缩。
- [ ] 第3步完成：听音轨：确认 AAC、48kHz、双声道，峰值不超过 -3dBTP，避免单声道在一侧耳朵没声。
- [ ] 第4步完成：看安全区：把标题和字幕放在上下各留 10% 的中间区域，导出 1 条上传预览核对界面遮挡。
- [ ] 按示例复算 1 次并复测 1 次，结果落在设定误差内

## 同站延伸
<a href="../tool-aspect-pixel-calc/">画幅像素换算：1920×1080 裁 9:16 还剩多少像素</a> · <a href="../tool-battery-runtime-calc/">电池续航计算：4 块 50Wh 能撑几小时怎么算</a>
<p>延伸阅读：<a href="https://tools.tvcn.org/article/call-sheet/">通告单</a> · <a href="https://tools.tvcn.org/article/budget-map/">预算表</a></p>
<figure class="article-photo" data-media-id="photo-tools-microphone-poised-above-drums-in-a-cozy-studio-s" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-microphone-poised-above-drums-in-a-cozy-studio-s-400.webp 640w, /assets/media/derived/photo-tools-microphone-poised-above-drums-in-a-cozy-studio-s-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-microphone-poised-above-drums-in-a-cozy-studio-s-800.webp" alt="平台交付规格：竖屏 3 个常见被拒原因与修正 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="851" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：平台交付规格：竖屏 3 个常见被拒原因与修正。 <span class="media-credit">摄影：Shixart1985 · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
