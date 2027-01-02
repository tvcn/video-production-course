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
<figure data-media-id="tool-aspect-pixel-calc-core">
  <img src="/images/diagrams/zh/cr-tool-aspect-pixel-calc-zh.svg" width="1280" height="720" alt="画幅像素换算：1920×1080 裁 9:16 还剩多少像素 四步检查示意图">
  <figcaption>看画幅裁切：1920×1080 裁 9:16 剩 607×1080，只占原宽 31.6%，要放大 1.78 倍。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-aspect-pixel-calc-deep-check">
  <img src="/images/diagrams/zh/tools-tool-aspect-pixel-calc-check-zh.svg" width="1280" height="720" alt="画幅像素换算：1920×1080 裁 9:16 还剩多少像素 开工前三步现场核对示意图">
</figure>

## 先看结论
结论：9:16 裁切宽 = 高度 × 9 ÷ 16；1080 高剩 607.5 像素，占 1920 的 31.6%，宽度损失 68.4%。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 画幅像素换算：1920×1080 裁 9:16 还剩多少像素相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |

## 怎么做
1. 定目标比例：先确认要 16:9、1:1 还是 9:16，写出比例分子分母。
2. 算裁切尺寸：保持高度不变时新宽 = 高 × 9 ÷ 16；例如 1080 × 9 ÷ 16 = 607.5 像素。
3. 算损失比例：新宽 ÷ 原宽 = 607.5 ÷ 1920 ≈ 31.6%，被裁掉 100% − 31.6% = 68.4%。
4. 决定拍法：需要 1080 宽竖屏就从 607.5 放大 1.78 倍不清晰，改为竖屏拍摄或 4K 超采后重构图。
<a href="../../assets/templates/tool-aspect-pixel-calc-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：原片 1920×1080、目标 9:16 竖屏高 1080。复算：裁后宽 1080 × 9 ÷ 16 = 607.5 像素约 607；占原宽 607.5 ÷ 1920 ≈ 31.6%，损失 68.4%；若要 1080 宽竖屏需放大 1080 ÷ 607.5 ≈ 1.78 倍。复测：实际导出竖屏尺寸与计算一致，放大倍率超过 1.5 倍就改拍法。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 「定目标比例」这一步没有达到记录要求 | 先停下核对「定目标比例」的输入与记录，确认问题来源后再继续 | 重做「定目标比例」并留下 1 条可复算结果 |
| 「算裁切尺寸」这一步没有达到记录要求 | 先停下核对「算裁切尺寸」的输入与记录，确认问题来源后再继续 | 重做「算裁切尺寸」并留下 1 条可复算结果 |
| 「算损失比例」这一步没有达到记录要求 | 先停下核对「算损失比例」的输入与记录，确认问题来源后再继续 | 重做「算损失比例」并留下 1 条可复算结果 |
| 「决定拍法」这一步没有达到记录要求 | 先停下核对「决定拍法」的输入与记录，确认问题来源后再继续 | 重做「决定拍法」并留下 1 条可复算结果 |

## 失败与修复
- 「定目标比例」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「定目标比例」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「算裁切尺寸」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「算裁切尺寸」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「算损失比例」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「算损失比例」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。

## 验收
- [ ] 第1步完成：定目标比例：先确认要 16:9、1:1 还是 9:16，写出比例分子分母。
- [ ] 第2步完成：算裁切尺寸：保持高度不变时新宽 = 高 × 9 ÷ 16；例如 1080 × 9 ÷ 16 = 607.5 像素。
- [ ] 第3步完成：算损失比例：新宽 ÷ 原宽 = 607.5 ÷ 1920 ≈ 31.6%，被裁掉 100% − 31.6% = 68.4%。
- [ ] 第4步完成：决定拍法：需要 1080 宽竖屏就从 607.5 放大 1.78 倍不清晰，改为竖屏拍摄或 4K 超采后重构图。

## 同站延伸
<a href="../tool-battery-runtime-calc/">电池续航计算：4 块 50Wh 能撑几小时怎么算</a> · <a href="../tool-light-power-calc/">灯光功率与插座：3 盏 300W 灯 10A 插座够不够</a>
<figure class="article-photo" data-media-id="photo-tools-2023-08-30-fujinon-gf-120mm-f4-lm-ois-wr-macro-l" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-2023-08-30-fujinon-gf-120mm-f4-lm-ois-wr-macro-l-400.webp 640w, /assets/media/derived/photo-tools-2023-08-30-fujinon-gf-120mm-f4-lm-ois-wr-macro-l-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-2023-08-30-fujinon-gf-120mm-f4-lm-ois-wr-macro-l-800.webp" alt="画幅像素换算：1920×1080 裁 9:16 还剩多少像素 相关场景与器材的图库示意照片" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>题图（图库照片）：画幅像素换算：1920×1080 裁 9:16 还剩多少像素。 <span class="media-credit">摄影：Franz van Duns · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。工具规格、价格、地区可用性和软件版本会随时间变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
