---
id: tools.calculator.tool-aspect-pixel-calc
site: tools
type: calculator
lang: zh
route_role: core
translation_key: tools.calculator.tool-aspect-pixel-calc
translation_status: source
title: "画幅像素换算：1920×1080 裁 9:16 还剩多少像素"
summary: "横屏 1920×1080 直接裁 9:16 只剩 607×1080，损失约 68.4% 宽度；要交竖屏 1080×1920 必须用竖屏重拍或超采，不是放大裁切。"
slug: tool-aspect-pixel-calc
aliases: [tool-aspect-pixel-calc]
canonical_site: tools
canonical_path: /article/tool-aspect-pixel-calc/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/zh/cr-tool-aspect-pixel-calc-zh.svg
diagram_alt: "画幅像素换算：1920×1080 裁 9:16 还剩多少像素 四步检查示意图"
diagram_caption: "看画幅裁切：1920×1080 裁 9:16 剩 607×1080，只占原宽 31.6%，要放大 1.78 倍。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [tools.producing.call-sheet, tools.producing.budget-map, tools.camera.camera-choice]
---
<!-- DEEP_DIVE_START -->
<p>任务：围绕“画幅像素换算：1920×1080 裁 9:16 还剩多少像素”，9:16 裁切宽 = 高度 × 9 ÷ 16；1080 高剩 607.5 像素，占 1920 的 31.6%，宽度损失 68.4%。 读完能按 4 步执行并用一个数值算例复算结果。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="tool-aspect-pixel-calc-core">
  <img src="/images/diagrams/zh/cr-tool-aspect-pixel-calc-zh.svg" width="1280" height="720" alt="画幅像素换算：1920×1080 裁 9:16 还剩多少像素 四步检查示意图">
  <figcaption>看画幅裁切：1920×1080 裁 9:16 剩 607×1080，只占原宽 31.6%，要放大 1.78 倍。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-aspect-pixel-calc-deep-check">
  <img src="/images/diagrams/zh/tools-tool-aspect-pixel-calc-check-zh.svg" width="1280" height="720" alt="画幅像素换算：1920×1080 裁 9:16 还剩多少像素 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：定目标比例；算裁切尺寸。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论
结论：9:16 裁切宽 = 高度 × 9 ÷ 16；1080 高剩 607.5 像素，占 1920 的 31.6%，宽度损失 68.4%。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 画幅像素换算：1920×1080 裁 9:16 还剩多少像素相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |
| 已有基础素材或可测场景 | 按示例口径记录输入、计算与复测结果 | 没有原始参数且无法复测的项目 |

## 怎么做
1. 定目标比例：先确认要 16:9、1:1 还是 9:16，写出比例分子分母。
2. 算裁切尺寸：保持高度不变时新宽 = 高 × 9 ÷ 16；例如 1080 × 9 ÷ 16 = 607.5 像素。
3. 算损失比例：新宽 ÷ 原宽 = 607.5 ÷ 1920 ≈ 31.6%，被裁掉 100% − 31.6% = 68.4%。
4. 决定拍法：需要 1080 宽竖屏就从 607.5 放大 1.78 倍不清晰，改为竖屏拍摄或 4K 超采后重构图。
<a href="../../assets/templates/tool-aspect-pixel-calc-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：原片 1920×1080、目标 9:16 竖屏高 1080。复算：裁后宽 1080 × 9 ÷ 16 = 607.5 像素约 607；占原宽 607.5 ÷ 1920 ≈ 31.6%，损失 68.4%；若要 1080 宽竖屏需放大 1080 ÷ 607.5 ≈ 1.78 倍。复测：实际导出竖屏尺寸与计算一致，放大倍率超过 1.5 倍就改拍法。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 画幅像素换算：1920×1080 裁 9:16 还剩多少像素第1步：定目标比例出现偏差 | 停在第1步核对输入与记录，再决定是否继续 | 按第1步“定目标比例”重做并留下 1 条可复算结果 |
| 画幅像素换算：1920×1080 裁 9:16 还剩多少像素第2步：算裁切尺寸出现偏差 | 停在第2步核对输入与记录，再决定是否继续 | 按第2步“算裁切尺寸”重做并留下 1 条可复算结果 |
| 画幅像素换算：1920×1080 裁 9:16 还剩多少像素第3步：算损失比例出现偏差 | 停在第3步核对输入与记录，再决定是否继续 | 按第3步“算损失比例”重做并留下 1 条可复算结果 |
| 画幅像素换算：1920×1080 裁 9:16 还剩多少像素第4步：决定拍法出现偏差 | 停在第4步核对输入与记录，再决定是否继续 | 按第4步“决定拍法”重做并留下 1 条可复算结果 |

## 失败与修复
- 症状：定目标比例没有留下可核对记录；原因：跳过了第1步的输入与口径确认；修复：回到第1步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：算裁切尺寸没有留下可核对记录；原因：跳过了第2步的输入与口径确认；修复：回到第2步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：算损失比例没有留下可核对记录；原因：跳过了第3步的输入与口径确认；修复：回到第3步重做，补 1 个输入、1 次计算与 1 次复测。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“画幅像素换算：1920×1080 裁 9:16 还剩多少像素第1步：定目标比例出现偏差”，优先动作是“停在第1步核对输入与记录，再决定是否继续”，验证时看“按第1步“定目标比例”重做并留下 1 条可复算结果”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“第1步完成：定目标比例：先确认要 16:9、1:1 还是 9:16，写出比例分子分母。”作为第一项，配合“定目标比例：先确认要 16:9、1:1 还是 9:16，写出比例分子分母。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 第1步完成：定目标比例：先确认要 16:9、1:1 还是 9:16，写出比例分子分母。
- [ ] 第2步完成：算裁切尺寸：保持高度不变时新宽 = 高 × 9 ÷ 16；例如 1080 × 9 ÷ 16 = 607.5 像素。
- [ ] 第3步完成：算损失比例：新宽 ÷ 原宽 = 607.5 ÷ 1920 ≈ 31.6%，被裁掉 100% − 31.6% = 68.4%。
- [ ] 第4步完成：决定拍法：需要 1080 宽竖屏就从 607.5 放大 1.78 倍不清晰，改为竖屏拍摄或 4K 超采后重构图。
- [ ] 按示例复算 1 次并复测 1 次，结果落在设定误差内

## 同站延伸
<a href="../tool-battery-runtime-calc/">电池续航计算：4 块 50Wh 能撑几小时怎么算</a> · <a href="../tool-light-power-calc/">灯光功率与插座：3 盏 300W 灯 10A 插座够不够</a>
<p>延伸阅读：<a href="https://tools.tvcn.org/article/call-sheet/">通告单</a> · <a href="https://tools.tvcn.org/article/budget-map/">预算表</a></p>
<figure class="article-photo" data-media-id="photo-tools-2023-08-30-fujinon-gf-120mm-f4-lm-ois-wr-macro-l" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-2023-08-30-fujinon-gf-120mm-f4-lm-ois-wr-macro-l-400.webp 640w, /assets/media/derived/photo-tools-2023-08-30-fujinon-gf-120mm-f4-lm-ois-wr-macro-l-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-2023-08-30-fujinon-gf-120mm-f4-lm-ois-wr-macro-l-800.webp" alt="画幅像素换算：1920×1080 裁 9:16 还剩多少像素 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：画幅像素换算：1920×1080 裁 9:16 还剩多少像素。 <span class="media-credit">摄影：Franz van Duns · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
