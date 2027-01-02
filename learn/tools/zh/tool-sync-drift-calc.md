---
id: tools.tool.tool-sync-drift-calc
site: tools
type: tool
lang: zh
route_role: core
translation_key: tools.tool.tool-sync-drift-calc
translation_status: source
title: "声画偏移计算：24fps 与 23.976fps 差多少帧会飘"
summary: "双系统录音采样率一致也会飘：24fps 素材按 23.976 解释，每 1000 帧差 1 帧，10 分钟约差 0.6 秒，必须在剪辑时统一帧率。"
slug: tool-sync-drift-calc
aliases: [tool-sync-drift-calc]
canonical_site: tools
canonical_path: /article/tool-sync-drift-calc/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/zh/cr-tool-sync-drift-calc-zh.svg
diagram_alt: "声画偏移计算：24fps 与 23.976fps 差多少帧会飘 四步检查示意图"
diagram_caption: "看漂移算例：24fps 放进 23.976 序列 10 分钟漂 14.4 帧，约 0.6 秒。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [tools.producing.call-sheet, tools.producing.budget-map, tools.camera.camera-choice]
content_type: practical-guide
formats: []
stages: ["generation"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="tool-sync-drift-calc-core">
  <img src="/images/diagrams/zh/cr-tool-sync-drift-calc-zh.svg" width="1280" height="720" alt="声画偏移计算：24fps 与 23.976fps 差多少帧会飘 四步检查示意图">
  <figcaption>看漂移算例：24fps 放进 23.976 序列 10 分钟漂 14.4 帧，约 0.6 秒。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-sync-drift-calc-deep-check">
  <img src="/images/diagrams/zh/tools-tool-sync-drift-calc-check-zh.svg" width="1280" height="720" alt="声画偏移计算：24fps 与 23.976fps 差多少帧会飘 开工前三步现场核对示意图">
</figure>

## 先看结论
结论：帧率差 24 与 23.976 相差 0.1%，每 1000 帧偏 1 帧；10 分钟 24fps 共 14400 帧约漂 14.4 帧合 0.6 秒。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 声画偏移计算：24fps 与 23.976fps 差多少帧会飘相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |

## 怎么做
1. 先查项目帧率：在时间线设置里确认序列帧率与相机一致，24 与 23.976 不能混用同一序列。
2. 算理论漂移：时长（秒）× 帧率 × 0.001 = 漂移帧数；24fps 10 分钟即 600 × 24 × 0.001 = 14.4 帧。
3. 做首尾对拍：在起点和 9 分钟处各拍 1 次合板，回放看波形或口型偏差是否接近计算值。
4. 校正或重链：若漂移超过 1 帧半，用剪辑软件按帧率重解释素材，或重新生成正确帧率代理再链接。
<a href="../../assets/templates/tool-sync-drift-calc-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：24fps 相机素材放进 23.976 序列、时长 10 分钟。复算：600 秒 × 24fps = 14400 帧；差率 24 − 23.976 = 0.024fps，0.024 × 600 = 14.4 帧；按 24fps 换算 14.4 ÷ 24 = 0.6 秒。复测：9 分钟处合板波形相对起点偏移应在 14 帧左右，校正后两处偏差都不超过 1 帧。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 「先查项目帧率」这一步没有达到记录要求 | 先停下核对「先查项目帧率」的输入与记录，确认问题来源后再继续 | 重做「先查项目帧率」并留下 1 条可复算结果 |
| 「算理论漂移」这一步没有达到记录要求 | 先停下核对「算理论漂移」的输入与记录，确认问题来源后再继续 | 重做「算理论漂移」并留下 1 条可复算结果 |
| 「做首尾对拍」这一步没有达到记录要求 | 先停下核对「做首尾对拍」的输入与记录，确认问题来源后再继续 | 重做「做首尾对拍」并留下 1 条可复算结果 |
| 「校正或重链」这一步没有达到记录要求 | 先停下核对「校正或重链」的输入与记录，确认问题来源后再继续 | 重做「校正或重链」并留下 1 条可复算结果 |

## 失败与修复
- 「先查项目帧率」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「先查项目帧率」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「算理论漂移」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「算理论漂移」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「做首尾对拍」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「做首尾对拍」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。

## 验收
- [ ] 第1步完成：先查项目帧率：在时间线设置里确认序列帧率与相机一致，24 与 23.976 不能混用同一序列。
- [ ] 第2步完成：算理论漂移：时长（秒）× 帧率 × 0.001 = 漂移帧数；24fps 10 分钟即 600 × 24 × 0.001 = 14.4 帧。
- [ ] 第3步完成：做首尾对拍：在起点和 9 分钟处各拍 1 次合板，回放看波形或口型偏差是否接近计算值。
- [ ] 第4步完成：校正或重链：若漂移超过 1 帧半，用剪辑软件按帧率重解释素材，或重新生成正确帧率代理再链接。

## 同站延伸
<a href="../tool-monitor-brightness-calc/">监看亮度选择：1000nit 还是 2000nit 取决于环境照度</a> · <a href="../tool-crew-rate-calc/">小团队报价：3 人 2 天拍摄怎么算不亏的人工成本</a>
<figure class="article-photo" data-media-id="photo-tools-sennheiser-evolution-wireless-handheld-microphon" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-sennheiser-evolution-wireless-handheld-microphon-400.webp 640w, /assets/media/derived/photo-tools-sennheiser-evolution-wireless-handheld-microphon-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-sennheiser-evolution-wireless-handheld-microphon-800.webp" alt="声画偏移计算：24fps 与 23.976fps 差多少帧会飘 相关场景与器材的图库示意照片" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>题图（图库照片）：声画偏移计算：24fps 与 23.976fps 差多少帧会飘。 <span class="media-credit">摄影：A S M Jobaer · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。工具规格、价格、地区可用性和软件版本会随时间变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
