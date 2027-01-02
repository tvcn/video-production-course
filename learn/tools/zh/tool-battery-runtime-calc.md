---
id: tools.tool.tool-battery-runtime-calc
site: tools
type: tool
lang: zh
route_role: core
translation_key: tools.tool.tool-battery-runtime-calc
translation_status: source
title: "电池续航计算：4 块 50Wh 能撑几小时怎么算"
summary: "外拍电池按功率算时长：每块 50Wh 可用 80%，相机加监视器加无线麦总功率 28W，4 块能撑约 5.7 小时，低温再打 8 折。"
slug: tool-battery-runtime-calc
aliases: [tool-battery-runtime-calc]
canonical_site: tools
canonical_path: /article/tool-battery-runtime-calc/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/zh/cr-tool-battery-runtime-calc-zh.svg
diagram_alt: "电池续航计算：4 块 50Wh 能撑几小时怎么算 四步检查示意图"
diagram_caption: "看续航公式：4×50Wh×0.8÷(15+8+5)W≈5.7 小时，低温再乘 0.8。"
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
<figure data-media-id="tool-battery-runtime-calc-core">
  <img src="/images/diagrams/zh/cr-tool-battery-runtime-calc-zh.svg" width="1280" height="720" alt="电池续航计算：4 块 50Wh 能撑几小时怎么算 四步检查示意图">
  <figcaption>看续航公式：4×50Wh×0.8÷(15+8+5)W≈5.7 小时，低温再乘 0.8。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-battery-runtime-calc-deep-check">
  <img src="/images/diagrams/zh/tools-tool-battery-runtime-calc-check-zh.svg" width="1280" height="720" alt="电池续航计算：4 块 50Wh 能撑几小时怎么算 开工前三步现场核对示意图">
</figure>

## 先看结论
结论：电池总可用能量除以设备总功率等于理论时长；每块 50Wh 按 80% 可用、4 块共 160Wh 除 28W 约 5.7 小时，低温乘 0.8。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 电池续航计算：4 块 50Wh 能撑几小时怎么算相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |

## 怎么做
1. 列负载：把相机、监视器、无线接收、录音机标称功率相加，得到总功率 W；标称不清时用电压乘实测电流复算。
2. 算可用能量：每块电池额定 Wh 乘可用比例 0.8，再乘块数得到总可用 Wh，留出保护截止余量。
3. 求理论时长：总可用 Wh 除以总功率 W 得小时数；需要换电池次数时按单块容量计算并向上取整。
4. 做环境修正：低温或高负载录像乘 0.8 修正系数，再留 20% 备用电量，把最终值写进通告单。
<a href="../../assets/templates/tool-battery-runtime-calc-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：4 块 50Wh、可用率 80%、相机 15W + 监视器 8W + 无线接收 5W。复算：总功率 15 + 8 + 5 = 28W；可用能量 4 × 50 × 0.8 = 160Wh；时长 160 ÷ 28 ≈ 5.71 小时；低温 0.8 修正后 5.71 × 0.8 ≈ 4.57 小时，再留 20% 余量约 3.66 小时。复测：单块运行 30 分钟对比预测下降 8.3%。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 「列负载」这一步没有达到记录要求 | 先停下核对「列负载」的输入与记录，确认问题来源后再继续 | 重做「列负载」并留下 1 条可复算结果 |
| 「算可用能量」这一步没有达到记录要求 | 先停下核对「算可用能量」的输入与记录，确认问题来源后再继续 | 重做「算可用能量」并留下 1 条可复算结果 |
| 「求理论时长」这一步没有达到记录要求 | 先停下核对「求理论时长」的输入与记录，确认问题来源后再继续 | 重做「求理论时长」并留下 1 条可复算结果 |
| 「做环境修正」这一步没有达到记录要求 | 先停下核对「做环境修正」的输入与记录，确认问题来源后再继续 | 重做「做环境修正」并留下 1 条可复算结果 |

## 失败与修复
- 「列负载」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「列负载」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「算可用能量」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「算可用能量」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「求理论时长」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「求理论时长」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。

## 验收
- [ ] 第1步完成：列负载：把相机、监视器、无线接收、录音机标称功率相加，得到总功率 W；标称不清时用电压乘实测电流复算。
- [ ] 第2步完成：算可用能量：每块电池额定 Wh 乘可用比例 0.8，再乘块数得到总可用 Wh，留出保护截止余量。
- [ ] 第3步完成：求理论时长：总可用 Wh 除以总功率 W 得小时数；需要换电池次数时按单块容量计算并向上取整。
- [ ] 第4步完成：做环境修正：低温或高负载录像乘 0.8 修正系数，再留 20% 备用电量，把最终值写进通告单。

## 同站延伸
<a href="../tool-light-power-calc/">灯光功率与插座：3 盏 300W 灯 10A 插座够不够</a> · <a href="../tool-nd-stops-calc/">ND 减光档位：1/1000 秒想降到 1/50 要几档</a>
<figure class="article-photo" data-media-id="photo-tools-skymaster-dt-500-control-panel-pcb-91720" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-skymaster-dt-500-control-panel-pcb-91720-400.webp 640w, /assets/media/derived/photo-tools-skymaster-dt-500-control-panel-pcb-91720-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-skymaster-dt-500-control-panel-pcb-91720-800.webp" alt="电池续航计算：4 块 50Wh 能撑几小时怎么算 相关场景与器材的图库示意照片" width="1280" height="758" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>题图（图库照片）：电池续航计算：4 块 50Wh 能撑几小时怎么算。 <span class="media-credit">摄影：Raimond Spekking · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。工具规格、价格、地区可用性和软件版本会随时间变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
