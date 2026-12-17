---
id: tools.tool.tool-light-power-calc
site: tools
type: tool
lang: zh
route_role: core
translation_key: tools.tool.tool-light-power-calc
translation_status: source
title: "灯光功率与插座：3 盏 300W 灯 10A 插座够不够"
summary: "外拍接电先算电流：3 盏 300W LED 共 900W，220V 下约 4.1A，10A 插座只用了 41%，但启动峰值与延长线压降要留 20% 余量。"
slug: tool-light-power-calc
aliases: [tool-light-power-calc]
canonical_site: tools
canonical_path: /article/tool-light-power-calc/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/zh/cr-tool-light-power-calc-zh.svg
diagram_alt: "灯光功率与插座：3 盏 300W 灯 10A 插座够不够 四步检查示意图"
diagram_caption: "看电路余量：900W÷220V≈4.09A，占 10A 的 40.9%，乘 1.2 余量后 4.91A。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [tools.producing.call-sheet, tools.producing.budget-map, tools.camera.camera-choice]
---
<!-- DEEP_DIVE_START -->
<p>任务：围绕“灯光功率与插座：3 盏 300W 灯 10A 插座够不够”，总功率 900W 在 220V 下电流约 4.1A，占 10A 插座的 41%，加 20% 余量后仍可用，但延长线线径和总负载必须单独核对。 读完能按 4 步执行并用一个数值算例复算结果。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="tool-light-power-calc-core">
  <img src="/images/diagrams/zh/cr-tool-light-power-calc-zh.svg" width="1280" height="720" alt="灯光功率与插座：3 盏 300W 灯 10A 插座够不够 四步检查示意图">
  <figcaption>看电路余量：900W÷220V≈4.09A，占 10A 的 40.9%，乘 1.2 余量后 4.91A。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-light-power-calc-deep-check">
  <img src="/images/diagrams/zh/tools-tool-light-power-calc-check-zh.svg" width="1280" height="720" alt="灯光功率与插座：3 盏 300W 灯 10A 插座够不够 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：读铭牌；算总功率。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论
结论：总功率 900W 在 220V 下电流约 4.1A，占 10A 插座的 41%，加 20% 余量后仍可用，但延长线线径和总负载必须单独核对。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 灯光功率与插座：3 盏 300W 灯 10A 插座够不够相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |
| 已有基础素材或可测场景 | 按示例口径记录输入、计算与复测结果 | 没有原始参数且无法复测的项目 |

## 怎么做
1. 读铭牌：记下每盏灯的额定功率 W 和电压 V，有调光器或镇流器的另加 10%–15% 损耗。
2. 算总功率：把同1路插座上的灯、烟机、监看设备相加，不含其他大功率电器。
3. 换算电流并留余量：I = P ÷ V，结果乘 1.2 余量，与插座或空气开关额定电流比较，不超过 80% 更稳。
4. 查线缆与接地：延长线额定电流要大于计算值，线缆不过门缝、不盘卷，潮湿现场加漏电保护。
<a href="../../assets/templates/tool-light-power-calc-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：3 盏 300W、220V、同一 10A 插座。复算：总功率 3 × 300 = 900W；电流 900 ÷ 220 ≈ 4.09A；占 10A 的 4.09 ÷ 10 ≈ 40.9%；加 20% 余量 4.09 × 1.2 ≈ 4.91A，仍低于 8A 的 80% 建议线。复测：用钳形表测同1路总电流，与计算误差在 10% 内。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 灯光功率与插座：3 盏 300W 灯 10A 插座够不够第1步：读铭牌出现偏差 | 停在第1步核对输入与记录，再决定是否继续 | 按第1步“读铭牌”重做并留下 1 条可复算结果 |
| 灯光功率与插座：3 盏 300W 灯 10A 插座够不够第2步：算总功率出现偏差 | 停在第2步核对输入与记录，再决定是否继续 | 按第2步“算总功率”重做并留下 1 条可复算结果 |
| 灯光功率与插座：3 盏 300W 灯 10A 插座够不够第3步：换算电流并留余量出现偏差 | 停在第3步核对输入与记录，再决定是否继续 | 按第3步“换算电流并留余量”重做并留下 1 条可复算结果 |
| 灯光功率与插座：3 盏 300W 灯 10A 插座够不够第4步：查线缆与接地出现偏差 | 停在第4步核对输入与记录，再决定是否继续 | 按第4步“查线缆与接地”重做并留下 1 条可复算结果 |

## 失败与修复
- 症状：读铭牌没有留下可核对记录；原因：跳过了第1步的输入与口径确认；修复：回到第1步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：算总功率没有留下可核对记录；原因：跳过了第2步的输入与口径确认；修复：回到第2步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：换算电流并留余量没有留下可核对记录；原因：跳过了第3步的输入与口径确认；修复：回到第3步重做，补 1 个输入、1 次计算与 1 次复测。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“灯光功率与插座：3 盏 300W 灯 10A 插座够不够第1步：读铭牌出现偏差”，优先动作是“停在第1步核对输入与记录，再决定是否继续”，验证时看“按第1步“读铭牌”重做并留下 1 条可复算结果”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“第1步完成：读铭牌：记下每盏灯的额定功率 W 和电压 V，有调光器或镇流器的另加 10%–15% 损耗。”作为第一项，配合“读铭牌：记下每盏灯的额定功率 W 和电压 V，有调光器或镇流器的另加 10%–15% 损耗。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 第1步完成：读铭牌：记下每盏灯的额定功率 W 和电压 V，有调光器或镇流器的另加 10%–15% 损耗。
- [ ] 第2步完成：算总功率：把同1路插座上的灯、烟机、监看设备相加，不含其他大功率电器。
- [ ] 第3步完成：换算电流并留余量：I = P ÷ V，结果乘 1.2 余量，与插座或空气开关额定电流比较，不超过 80% 更稳。
- [ ] 第4步完成：查线缆与接地：延长线额定电流要大于计算值，线缆不过门缝、不盘卷，潮湿现场加漏电保护。
- [ ] 按示例复算 1 次并复测 1 次，结果落在设定误差内

## 同站延伸
<a href="../tool-nd-stops-calc/">ND 减光档位：1/1000 秒想降到 1/50 要几档</a> · <a href="../tool-storage-time-calc/">存储卡可录时长：128GB 在 200Mbps 下能录多久</a>
<p>延伸阅读：<a href="https://tools.tvcn.org/article/call-sheet/">通告单</a> · <a href="https://tools.tvcn.org/article/budget-map/">预算表</a></p>
<figure class="article-photo" data-media-id="photo-tools-photo-camera-and-video-camera-unsplash" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-photo-camera-and-video-camera-unsplash-400.webp 640w, /assets/media/derived/photo-tools-photo-camera-and-video-camera-unsplash-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-photo-camera-and-video-camera-unsplash-800.webp" alt="灯光功率与插座：3 盏 300W 灯 10A 插座够不够 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：灯光功率与插座：3 盏 300W 灯 10A 插座够不够。 <span class="media-credit">摄影：Florian Klauer florianklauer · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
