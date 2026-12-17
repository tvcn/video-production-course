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
---
<!-- DEEP_DIVE_START -->
<p>任务：围绕“ND 减光档位：1/1000 秒想降到 1/50 要几档”，ND 档位用 2 的幂换算：目标快门时间除以当前快门时间，log2 的值得出所需档位，结果取最近整档再调 ISO。 读完能按 4 步执行并用一个数值算例复算结果。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="tool-nd-stops-calc-core">
  <img src="/images/diagrams/zh/cr-tool-nd-stops-calc-zh.svg" width="1280" height="720" alt="ND 减光档位：1/1000 秒想降到 1/50 要几档 四步检查示意图">
  <figcaption>看档位换算：1/1000→1/50 是 20 倍，log2(20)≈4.32，选 5 档 ND 再微调。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-nd-stops-calc-deep-check">
  <img src="/images/diagrams/zh/tools-tool-nd-stops-calc-check-zh.svg" width="1280" height="720" alt="ND 减光档位：1/1000 秒想降到 1/50 要几档 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：测基准；定目标。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论
结论：ND 档位用 2 的幂换算：目标快门时间除以当前快门时间，log2 的值得出所需档位，结果取最近整档再调 ISO。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| ND 减光档位：1/1000 秒想降到 1/50 要几档相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |
| 已有基础素材或可测场景 | 按示例口径记录输入、计算与复测结果 | 没有原始参数且无法复测的项目 |

## 怎么做
1. 测基准：固定光圈与 ISO，拍 1 张没有 ND 的基准照，记下正确曝光快门速度 T1。
2. 定目标：根据帧率选目标快门，例如 25fps 按 180 度快门角约 1/50 秒，记为目标 T2。
3. 算档位：用 T2 ÷ T1 得倍数，取 log2 得所需档位；例如 20 倍约 4.32 档，选 5 档 ND 后重新测光。
4. 微调复测：装 ND 后若画面暗 0.7 档，放宽光圈或提高 ISO 补回，拍对照确认高光不过曝。
<a href="../../assets/templates/tool-nd-stops-calc-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：基准 1/1000 秒、目标 1/50 秒。复算：快门时间比 (1/50) ÷ (1/1000) = 20 倍；档位 log2(20) ≈ 4.32 档，取 5 档 ND；装 5 档后理论快门 1/1000 × 2^5 = 32/1000 秒，即约 1/31 秒，剩下 0.68 档用 ISO 补。复测：对比基准与 ND 照的直方图，高光差在 0.3 档内。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| ND 减光档位：1/1000 秒想降到 1/50 要几档第1步：测基准出现偏差 | 停在第1步核对输入与记录，再决定是否继续 | 按第1步“测基准”重做并留下 1 条可复算结果 |
| ND 减光档位：1/1000 秒想降到 1/50 要几档第2步：定目标出现偏差 | 停在第2步核对输入与记录，再决定是否继续 | 按第2步“定目标”重做并留下 1 条可复算结果 |
| ND 减光档位：1/1000 秒想降到 1/50 要几档第3步：算档位出现偏差 | 停在第3步核对输入与记录，再决定是否继续 | 按第3步“算档位”重做并留下 1 条可复算结果 |
| ND 减光档位：1/1000 秒想降到 1/50 要几档第4步：微调复测出现偏差 | 停在第4步核对输入与记录，再决定是否继续 | 按第4步“微调复测”重做并留下 1 条可复算结果 |

## 失败与修复
- 症状：测基准没有留下可核对记录；原因：跳过了第1步的输入与口径确认；修复：回到第1步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：定目标没有留下可核对记录；原因：跳过了第2步的输入与口径确认；修复：回到第2步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：算档位没有留下可核对记录；原因：跳过了第3步的输入与口径确认；修复：回到第3步重做，补 1 个输入、1 次计算与 1 次复测。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“ND 减光档位：1/1000 秒想降到 1/50 要几档第1步：测基准出现偏差”，优先动作是“停在第1步核对输入与记录，再决定是否继续”，验证时看“按第1步“测基准”重做并留下 1 条可复算结果”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“第1步完成：测基准：固定光圈与 ISO，拍 1 张没有 ND 的基准照，记下正确曝光快门速度 T1。”作为第一项，配合“测基准：固定光圈与 ISO，拍 1 张没有 ND 的基准照，记下正确曝光快门速度 T1。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 第1步完成：测基准：固定光圈与 ISO，拍 1 张没有 ND 的基准照，记下正确曝光快门速度 T1。
- [ ] 第2步完成：定目标：根据帧率选目标快门，例如 25fps 按 180 度快门角约 1/50 秒，记为目标 T2。
- [ ] 第3步完成：算档位：用 T2 ÷ T1 得倍数，取 log2 得所需档位；例如 20 倍约 4.32 档，选 5 档 ND 后重新测光。
- [ ] 第4步完成：微调复测：装 ND 后若画面暗 0.7 档，放宽光圈或提高 ISO 补回，拍对照确认高光不过曝。
- [ ] 按示例复算 1 次并复测 1 次，结果落在设定误差内

## 同站延伸
<a href="../tool-storage-time-calc/">存储卡可录时长：128GB 在 200Mbps 下能录多久</a> · <a href="../tool-audio-gain-staging/">录音增益分级：把峰值定在 -12dBFS 的 3 步设置</a>
<p>延伸阅读：<a href="https://tools.tvcn.org/article/call-sheet/">通告单</a> · <a href="https://tools.tvcn.org/article/budget-map/">预算表</a></p>
<figure class="article-photo" data-media-id="photo-tools-anchor-hoister-ericssons-battery-monitor-nara-11" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-anchor-hoister-ericssons-battery-monitor-nara-11-400.webp 640w, /assets/media/derived/photo-tools-anchor-hoister-ericssons-battery-monitor-nara-11-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-anchor-hoister-ericssons-battery-monitor-nara-11-800.webp" alt="ND 减光档位：1/1000 秒想降到 1/50 要几档 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="901" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：ND 减光档位：1/1000 秒想降到 1/50 要几档。 <span class="media-credit">摄影：Unknown authorUnknown author or not provided · Public Domain · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
