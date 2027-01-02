---
id: tools.calculator.tool-nd-stops-calc
site: tools
type: calculator
lang: zh
route_role: core
translation_key: tools.calculator.tool-nd-stops-calc
translation_status: source
title: "ND 减光档位：1/1000 秒想降到 1/50 要几档"
summary: "ND 档位按每档减半算：1/1000 到 1/50 相差 20 倍，log2(20) ≈ 4.32，选 5 档 ND 后快门变 1/31，再靠 ISO 或光圈微调。"
slug: tool-nd-stops-calc
aliases: [tool-nd-stops-calc]
canonical_site: tools
canonical_path: /article/tool-nd-stops-calc/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/zh/cr-tool-nd-stops-calc-zh.svg
diagram_alt: "ND 减光档位：1/1000 秒想降到 1/50 要几档 四步检查示意图"
diagram_caption: "看档位换算：1/1000→1/50 是 20 倍，log2(20)≈4.32，选 5 档 ND 再微调。"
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
<figure data-media-id="tool-nd-stops-calc-core">
  <img src="/images/diagrams/zh/cr-tool-nd-stops-calc-zh.svg" width="1280" height="720" alt="ND 减光档位：1/1000 秒想降到 1/50 要几档 四步检查示意图">
  <figcaption>看档位换算：1/1000→1/50 是 20 倍，log2(20)≈4.32，选 5 档 ND 再微调。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-nd-stops-calc-deep-check">
  <img src="/images/diagrams/zh/tools-tool-nd-stops-calc-check-zh.svg" width="1280" height="720" alt="ND 减光档位：1/1000 秒想降到 1/50 要几档 开工前三步现场核对示意图">
</figure>

## 先看结论
结论：ND 档位用 2 的幂换算：目标快门时间除以当前快门时间，log2 的值得出所需档位，结果取最近整档再调 ISO。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| ND 减光档位：1/1000 秒想降到 1/50 要几档相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |

## 怎么做
1. 测基准：固定光圈与 ISO，拍 1 张没有 ND 的基准照，记下正确曝光快门速度 T1。
2. 定目标：根据帧率选目标快门，例如 25fps 按 180 度快门角约 1/50 秒，记为目标 T2。
3. 算档位：用 T2 ÷ T1 得倍数，取 log2 得所需档位；例如 20 倍约 4.32 档，选 5 档 ND 后重新测光。
4. 微调复测：装 ND 后若画面暗 0.7 档，放宽光圈或提高 ISO 补回，拍对照确认高光不过曝。
<a href="../../assets/templates/tool-nd-stops-calc-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：基准 1/1000 秒、目标 1/50 秒。复算：快门时间比 (1/50) ÷ (1/1000) = 20 倍；档位 log2(20) ≈ 4.32 档，取 5 档 ND；装 5 档后理论快门 1/1000 × 2^5 = 32/1000 秒，即约 1/31 秒，剩下 0.68 档用 ISO 补。复测：对比基准与 ND 照的直方图，高光差在 0.3 档内。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 「测基准」这一步没有达到记录要求 | 先停下核对「测基准」的输入与记录，确认问题来源后再继续 | 重做「测基准」并留下 1 条可复算结果 |
| 「定目标」这一步没有达到记录要求 | 先停下核对「定目标」的输入与记录，确认问题来源后再继续 | 重做「定目标」并留下 1 条可复算结果 |
| 「算档位」这一步没有达到记录要求 | 先停下核对「算档位」的输入与记录，确认问题来源后再继续 | 重做「算档位」并留下 1 条可复算结果 |
| 「微调复测」这一步没有达到记录要求 | 先停下核对「微调复测」的输入与记录，确认问题来源后再继续 | 重做「微调复测」并留下 1 条可复算结果 |

## 失败与修复
- 「测基准」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「测基准」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「定目标」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「定目标」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「算档位」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「算档位」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。

## 验收
- [ ] 第1步完成：测基准：固定光圈与 ISO，拍 1 张没有 ND 的基准照，记下正确曝光快门速度 T1。
- [ ] 第2步完成：定目标：根据帧率选目标快门，例如 25fps 按 180 度快门角约 1/50 秒，记为目标 T2。
- [ ] 第3步完成：算档位：用 T2 ÷ T1 得倍数，取 log2 得所需档位；例如 20 倍约 4.32 档，选 5 档 ND 后重新测光。
- [ ] 第4步完成：微调复测：装 ND 后若画面暗 0.7 档，放宽光圈或提高 ISO 补回，拍对照确认高光不过曝。

## 同站延伸
<a href="../tool-storage-time-calc/">存储卡可录时长：128GB 在 200Mbps 下能录多久</a> · <a href="../tool-audio-gain-staging/">录音增益分级：把峰值定在 -12dBFS 的 3 步设置</a>
<figure class="article-photo" data-media-id="photo-tools-anchor-hoister-ericssons-battery-monitor-nara-11" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-anchor-hoister-ericssons-battery-monitor-nara-11-400.webp 640w, /assets/media/derived/photo-tools-anchor-hoister-ericssons-battery-monitor-nara-11-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-anchor-hoister-ericssons-battery-monitor-nara-11-800.webp" alt="ND 减光档位：1/1000 秒想降到 1/50 要几档 相关场景与器材的图库示意照片" width="1280" height="901" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>题图（图库照片）：ND 减光档位：1/1000 秒想降到 1/50 要几档。 <span class="media-credit">摄影：Unknown authorUnknown author or not provided · Public Domain · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。工具规格、价格、地区可用性和软件版本会随时间变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
