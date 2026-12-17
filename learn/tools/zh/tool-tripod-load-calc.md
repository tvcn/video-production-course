---
id: tools.tool.tool-tripod-load-calc
site: tools
type: tool
lang: zh
route_role: core
translation_key: tools.tool.tool-tripod-load-calc
translation_status: source
title: "三脚架承重与风载：10kg 云台挂 6kg 机器够不够"
summary: "三脚架不能只看承重数字：6kg 机器加 2kg 镜头和配件共 8kg，云台额定 10kg 只剩 20% 余量，3 级风要加沙袋并降中轴。"
slug: tool-tripod-load-calc
aliases: [tool-tripod-load-calc]
canonical_site: tools
canonical_path: /article/tool-tripod-load-calc/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/zh/cr-tool-tripod-load-calc-zh.svg
diagram_alt: "三脚架承重与风载：10kg 云台挂 6kg 机器够不够 四步检查示意图"
diagram_caption: "看承重余量：8kg×1.1=8.8kg，10kg 云台占 88% 偏紧，12kg 云台约 73% 才通过。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [tools.producing.call-sheet, tools.producing.budget-map, tools.camera.camera-choice]
---
<!-- DEEP_DIVE_START -->
<p>任务：围绕“三脚架承重与风载：10kg 云台挂 6kg 机器够不够”，云台可用余量 = 额定承重 − 实际总重；8kg 配 10kg 云台余量 20%，风大时加配重并把重心降到云台以下。 读完能按 4 步执行并用一个数值算例复算结果。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="tool-tripod-load-calc-core">
  <img src="/images/diagrams/zh/cr-tool-tripod-load-calc-zh.svg" width="1280" height="720" alt="三脚架承重与风载：10kg 云台挂 6kg 机器够不够 四步检查示意图">
  <figcaption>看承重余量：8kg×1.1=8.8kg，10kg 云台占 88% 偏紧，12kg 云台约 73% 才通过。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-tripod-load-calc-deep-check">
  <img src="/images/diagrams/zh/tools-tool-tripod-load-calc-check-zh.svg" width="1280" height="720" alt="三脚架承重与风载：10kg 云台挂 6kg 机器够不够 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：称总重；查额定。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论
结论：云台可用余量 = 额定承重 − 实际总重；8kg 配 10kg 云台余量 20%，风大时加配重并把重心降到云台以下。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 三脚架承重与风载：10kg 云台挂 6kg 机器够不够相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |
| 已有基础素材或可测场景 | 按示例口径记录输入、计算与复测结果 | 没有原始参数且无法复测的项目 |

## 怎么做
1. 称总重：相机、镜头、遮光斗、监视器、无线图传与快装板逐件称重相加，再乘 1.1 预留线缆拉力。
2. 查额定：看云台与脚架分别标称的最大承重，取两者较小值，并确认俯仰 90 度时是否降额。
3. 算余量与重心：总重不超过较小额定值的 80%；镜头重心应尽量落在云台俯仰轴上方，不伸太长。
4. 做风载措施：3 级风以上挂 1 个沙袋压中轴，降中轴或加撑脚，拍摄时松手前先确认云台锁紧。
<a href="../../assets/templates/tool-tripod-load-calc-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：相机组件 6kg、镜头与配件 2kg、云台额定 10kg。复算：实际总重 6 + 2 = 8kg，加 1.1 系数为 8.8kg；余量 8.8 ÷ 10 = 88%，超过 80% 建议线，说明 10kg 云台偏紧；换 12kg 云台后 8.8 ÷ 12 ≈ 73.3%，通过。复测：云台锁紧后轻压镜头前端，回弹在 2 秒内停止且无滑动。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 三脚架承重与风载：10kg 云台挂 6kg 机器够不够第1步：称总重出现偏差 | 停在第1步核对输入与记录，再决定是否继续 | 按第1步“称总重”重做并留下 1 条可复算结果 |
| 三脚架承重与风载：10kg 云台挂 6kg 机器够不够第2步：查额定出现偏差 | 停在第2步核对输入与记录，再决定是否继续 | 按第2步“查额定”重做并留下 1 条可复算结果 |
| 三脚架承重与风载：10kg 云台挂 6kg 机器够不够第3步：算余量与重心出现偏差 | 停在第3步核对输入与记录，再决定是否继续 | 按第3步“算余量与重心”重做并留下 1 条可复算结果 |
| 三脚架承重与风载：10kg 云台挂 6kg 机器够不够第4步：做风载措施出现偏差 | 停在第4步核对输入与记录，再决定是否继续 | 按第4步“做风载措施”重做并留下 1 条可复算结果 |

## 失败与修复
- 症状：称总重没有留下可核对记录；原因：跳过了第1步的输入与口径确认；修复：回到第1步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：查额定没有留下可核对记录；原因：跳过了第2步的输入与口径确认；修复：回到第2步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：算余量与重心没有留下可核对记录；原因：跳过了第3步的输入与口径确认；修复：回到第3步重做，补 1 个输入、1 次计算与 1 次复测。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“三脚架承重与风载：10kg 云台挂 6kg 机器够不够第1步：称总重出现偏差”，优先动作是“停在第1步核对输入与记录，再决定是否继续”，验证时看“按第1步“称总重”重做并留下 1 条可复算结果”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“第1步完成：称总重：相机、镜头、遮光斗、监视器、无线图传与快装板逐件称重相加，再乘 1.1 预留线缆拉力。”作为第一项，配合“称总重：相机、镜头、遮光斗、监视器、无线图传与快装板逐件称重相加，再乘 1.1 预留线缆拉力。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 第1步完成：称总重：相机、镜头、遮光斗、监视器、无线图传与快装板逐件称重相加，再乘 1.1 预留线缆拉力。
- [ ] 第2步完成：查额定：看云台与脚架分别标称的最大承重，取两者较小值，并确认俯仰 90 度时是否降额。
- [ ] 第3步完成：算余量与重心：总重不超过较小额定值的 80%；镜头重心应尽量落在云台俯仰轴上方，不伸太长。
- [ ] 第4步完成：做风载措施：3 级风以上挂 1 个沙袋压中轴，降中轴或加撑脚，拍摄时松手前先确认云台锁紧。
- [ ] 按示例复算 1 次并复测 1 次，结果落在设定误差内

## 同站延伸
<a href="../tool-lav-visibility-check/">领夹麦隐形检查：3 种衣领的固定位置与摩擦测试</a> · <a href="../tool-sync-drift-calc/">声画偏移计算：24fps 与 23.976fps 差多少帧会飘</a>
<p>延伸阅读：<a href="https://tools.tvcn.org/article/call-sheet/">通告单</a> · <a href="https://tools.tvcn.org/article/budget-map/">预算表</a></p>
<figure class="article-photo" data-media-id="photo-tools-sennheiser-evolution-wireless-handheld-microphon-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-sennheiser-evolution-wireless-handheld-microphon-2-400.webp 640w, /assets/media/derived/photo-tools-sennheiser-evolution-wireless-handheld-microphon-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-sennheiser-evolution-wireless-handheld-microphon-2-800.webp" alt="三脚架承重与风载：10kg 云台挂 6kg 机器够不够 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：三脚架承重与风载：10kg 云台挂 6kg 机器够不够。 <span class="media-credit">摄影：A S M Jobaer · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
