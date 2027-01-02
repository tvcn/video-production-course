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
<figure data-media-id="tool-light-power-calc-core">
  <img src="/images/diagrams/zh/cr-tool-light-power-calc-zh.svg" width="1280" height="720" alt="灯光功率与插座：3 盏 300W 灯 10A 插座够不够 四步检查示意图">
  <figcaption>看电路余量：900W÷220V≈4.09A，占 10A 的 40.9%，乘 1.2 余量后 4.91A。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-light-power-calc-deep-check">
  <img src="/images/diagrams/zh/tools-tool-light-power-calc-check-zh.svg" width="1280" height="720" alt="灯光功率与插座：3 盏 300W 灯 10A 插座够不够 开工前三步现场核对示意图">
</figure>

## 先看结论
结论：总功率 900W 在 220V 下电流约 4.1A，占 10A 插座的 41%，加 20% 余量后仍可用，但延长线线径和总负载必须单独核对。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 灯光功率与插座：3 盏 300W 灯 10A 插座够不够相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |

## 怎么做
1. 读铭牌：记下每盏灯的额定功率 W 和电压 V，有调光器或镇流器的另加 10%–15% 损耗。
2. 算总功率：把同1路插座上的灯、烟机、监看设备相加，不含其他大功率电器。
3. 换算电流并留余量：I = P ÷ V，结果乘 1.2 余量，与插座或空气开关额定电流比较，不超过 80% 更稳。
4. 查线缆与接地：延长线额定电流要大于计算值，线缆不过门缝、不盘卷，潮湿现场加漏电保护。
<a href="../../assets/templates/tool-light-power-calc-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：3 盏 300W、220V、同一 10A 插座。复算：总功率 3 × 300 = 900W；电流 900 ÷ 220 ≈ 4.09A；占 10A 的 4.09 ÷ 10 ≈ 40.9%；加 20% 余量 4.09 × 1.2 ≈ 4.91A，仍低于 8A 的 80% 建议线。复测：用钳形表测同1路总电流，与计算误差在 10% 内。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 「读铭牌」这一步没有达到记录要求 | 先停下核对「读铭牌」的输入与记录，确认问题来源后再继续 | 重做「读铭牌」并留下 1 条可复算结果 |
| 「算总功率」这一步没有达到记录要求 | 先停下核对「算总功率」的输入与记录，确认问题来源后再继续 | 重做「算总功率」并留下 1 条可复算结果 |
| 「换算电流并留余量」这一步没有达到记录要求 | 先停下核对「换算电流并留余量」的输入与记录，确认问题来源后再继续 | 重做「换算电流并留余量」并留下 1 条可复算结果 |
| 「查线缆与接地」这一步没有达到记录要求 | 先停下核对「查线缆与接地」的输入与记录，确认问题来源后再继续 | 重做「查线缆与接地」并留下 1 条可复算结果 |

## 失败与修复
- 「读铭牌」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「读铭牌」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「算总功率」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「算总功率」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「换算电流并留余量」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「换算电流并留余量」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。

## 验收
- [ ] 第1步完成：读铭牌：记下每盏灯的额定功率 W 和电压 V，有调光器或镇流器的另加 10%–15% 损耗。
- [ ] 第2步完成：算总功率：把同1路插座上的灯、烟机、监看设备相加，不含其他大功率电器。
- [ ] 第3步完成：换算电流并留余量：I = P ÷ V，结果乘 1.2 余量，与插座或空气开关额定电流比较，不超过 80% 更稳。
- [ ] 第4步完成：查线缆与接地：延长线额定电流要大于计算值，线缆不过门缝、不盘卷，潮湿现场加漏电保护。

## 同站延伸
<a href="../tool-nd-stops-calc/">ND 减光档位：1/1000 秒想降到 1/50 要几档</a> · <a href="../tool-storage-time-calc/">存储卡可录时长：128GB 在 200Mbps 下能录多久</a>
<figure class="article-photo" data-media-id="photo-tools-photo-camera-and-video-camera-unsplash" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-photo-camera-and-video-camera-unsplash-400.webp 640w, /assets/media/derived/photo-tools-photo-camera-and-video-camera-unsplash-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-photo-camera-and-video-camera-unsplash-800.webp" alt="灯光功率与插座：3 盏 300W 灯 10A 插座够不够 相关场景与器材的图库示意照片" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>题图（图库照片）：灯光功率与插座：3 盏 300W 灯 10A 插座够不够。 <span class="media-credit">摄影：Florian Klauer florianklauer · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。工具规格、价格、地区可用性和软件版本会随时间变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
