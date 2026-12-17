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
---
<!-- DEEP_DIVE_START -->
<p>任务：围绕“声画偏移计算：24fps 与 23.976fps 差多少帧会飘”，帧率差 24 与 23.976 相差 0.1%，每 1000 帧偏 1 帧；10 分钟 24fps 共 14400 帧约漂 14.4 帧合 0.6 秒。 读完能按 4 步执行并用一个数值算例复算结果。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="tool-sync-drift-calc-core">
  <img src="/images/diagrams/zh/cr-tool-sync-drift-calc-zh.svg" width="1280" height="720" alt="声画偏移计算：24fps 与 23.976fps 差多少帧会飘 四步检查示意图">
  <figcaption>看漂移算例：24fps 放进 23.976 序列 10 分钟漂 14.4 帧，约 0.6 秒。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-sync-drift-calc-deep-check">
  <img src="/images/diagrams/zh/tools-tool-sync-drift-calc-check-zh.svg" width="1280" height="720" alt="声画偏移计算：24fps 与 23.976fps 差多少帧会飘 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先查项目帧率；算理论漂移。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论
结论：帧率差 24 与 23.976 相差 0.1%，每 1000 帧偏 1 帧；10 分钟 24fps 共 14400 帧约漂 14.4 帧合 0.6 秒。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 声画偏移计算：24fps 与 23.976fps 差多少帧会飘相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |
| 已有基础素材或可测场景 | 按示例口径记录输入、计算与复测结果 | 没有原始参数且无法复测的项目 |

## 怎么做
1. 先查项目帧率：在时间线设置里确认序列帧率与相机一致，24 与 23.976 不能混用同一序列。
2. 算理论漂移：时长（秒）× 帧率 × 0.001 = 漂移帧数；24fps 10 分钟即 600 × 24 × 0.001 = 14.4 帧。
3. 做首尾对拍：在起点和 9 分钟处各拍 1 次合板，回放看波形或口型偏差是否接近计算值。
4. 校正或重链：若漂移超过 1 帧半，用剪辑软件按帧率重解释素材，或重新生成正确帧率代理再链接。
<a href="../../assets/templates/tool-sync-drift-calc-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：24fps 相机素材放进 23.976 序列、时长 10 分钟。复算：600 秒 × 24fps = 14400 帧；差率 24 − 23.976 = 0.024fps，0.024 × 600 = 14.4 帧；按 24fps 换算 14.4 ÷ 24 = 0.6 秒。复测：9 分钟处合板波形相对起点偏移应在 14 帧左右，校正后两处偏差都不超过 1 帧。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 声画偏移计算：24fps 与 23.976fps 差多少帧会飘第1步：先查项目帧率出现偏差 | 停在第1步核对输入与记录，再决定是否继续 | 按第1步“先查项目帧率”重做并留下 1 条可复算结果 |
| 声画偏移计算：24fps 与 23.976fps 差多少帧会飘第2步：算理论漂移出现偏差 | 停在第2步核对输入与记录，再决定是否继续 | 按第2步“算理论漂移”重做并留下 1 条可复算结果 |
| 声画偏移计算：24fps 与 23.976fps 差多少帧会飘第3步：做首尾对拍出现偏差 | 停在第3步核对输入与记录，再决定是否继续 | 按第3步“做首尾对拍”重做并留下 1 条可复算结果 |
| 声画偏移计算：24fps 与 23.976fps 差多少帧会飘第4步：校正或重链出现偏差 | 停在第4步核对输入与记录，再决定是否继续 | 按第4步“校正或重链”重做并留下 1 条可复算结果 |

## 失败与修复
- 症状：先查项目帧率没有留下可核对记录；原因：跳过了第1步的输入与口径确认；修复：回到第1步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：算理论漂移没有留下可核对记录；原因：跳过了第2步的输入与口径确认；修复：回到第2步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：做首尾对拍没有留下可核对记录；原因：跳过了第3步的输入与口径确认；修复：回到第3步重做，补 1 个输入、1 次计算与 1 次复测。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“声画偏移计算：24fps 与 23.976fps 差多少帧会飘第1步：先查项目帧率出现偏差”，优先动作是“停在第1步核对输入与记录，再决定是否继续”，验证时看“按第1步“先查项目帧率”重做并留下 1 条可复算结果”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“第1步完成：先查项目帧率：在时间线设置里确认序列帧率与相机一致，24 与 23.976 不能混用同一序列。”作为第一项，配合“先查项目帧率：在时间线设置里确认序列帧率与相机一致，24 与 23.976 不能混用同一序列。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 第1步完成：先查项目帧率：在时间线设置里确认序列帧率与相机一致，24 与 23.976 不能混用同一序列。
- [ ] 第2步完成：算理论漂移：时长（秒）× 帧率 × 0.001 = 漂移帧数；24fps 10 分钟即 600 × 24 × 0.001 = 14.4 帧。
- [ ] 第3步完成：做首尾对拍：在起点和 9 分钟处各拍 1 次合板，回放看波形或口型偏差是否接近计算值。
- [ ] 第4步完成：校正或重链：若漂移超过 1 帧半，用剪辑软件按帧率重解释素材，或重新生成正确帧率代理再链接。
- [ ] 按示例复算 1 次并复测 1 次，结果落在设定误差内

## 同站延伸
<a href="../tool-monitor-brightness-calc/">监看亮度选择：1000nit 还是 2000nit 取决于环境照度</a> · <a href="../tool-crew-rate-calc/">小团队报价：3 人 2 天拍摄怎么算不亏的人工成本</a>
<p>延伸阅读：<a href="https://tools.tvcn.org/article/call-sheet/">通告单</a> · <a href="https://tools.tvcn.org/article/budget-map/">预算表</a></p>
<figure class="article-photo" data-media-id="photo-tools-sennheiser-evolution-wireless-handheld-microphon" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-sennheiser-evolution-wireless-handheld-microphon-400.webp 640w, /assets/media/derived/photo-tools-sennheiser-evolution-wireless-handheld-microphon-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-sennheiser-evolution-wireless-handheld-microphon-800.webp" alt="声画偏移计算：24fps 与 23.976fps 差多少帧会飘 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：声画偏移计算：24fps 与 23.976fps 差多少帧会飘。 <span class="media-credit">摄影：A S M Jobaer · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
