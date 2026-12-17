---
id: tools.tool.tool-storage-time-calc
site: tools
type: tool
lang: zh
route_role: core
translation_key: tools.tool.tool-storage-time-calc
translation_status: source
title: "存储卡可录时长：128GB 在 200Mbps 下能录多久"
summary: "存储卡时长把 Mbps 换成 MB/s 再除：200Mbps = 25MB/s，128GB 按 119GiB 可用算约 81 分钟；双卡备份时本机卡只算 1 份有效容量。"
slug: tool-storage-time-calc
aliases: [tool-storage-time-calc]
canonical_site: tools
canonical_path: /article/tool-storage-time-calc/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/zh/cr-tool-storage-time-calc-zh.svg
diagram_alt: "存储卡可录时长：128GB 在 200Mbps 下能录多久 四步检查示意图"
diagram_caption: "看录卡时长：128GB×93%≈119GiB，200Mbps=25MB/s，约 81 分钟，留余量 73 分钟。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [tools.producing.call-sheet, tools.producing.budget-map, tools.camera.camera-choice]
---
<!-- DEEP_DIVE_START -->
<p>任务：围绕“存储卡可录时长：128GB 在 200Mbps 下能录多久”，录卡时长 = 卡可用容量 ÷ 码率；8 除 Mbps 得 MB/s，200Mbps 为 25MB/s，119GiB 约 81.5 分钟。 读完能按 4 步执行并用一个数值算例复算结果。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="tool-storage-time-calc-core">
  <img src="/images/diagrams/zh/cr-tool-storage-time-calc-zh.svg" width="1280" height="720" alt="存储卡可录时长：128GB 在 200Mbps 下能录多久 四步检查示意图">
  <figcaption>看录卡时长：128GB×93%≈119GiB，200Mbps=25MB/s，约 81 分钟，留余量 73 分钟。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-storage-time-calc-deep-check">
  <img src="/images/diagrams/zh/tools-tool-storage-time-calc-check-zh.svg" width="1280" height="720" alt="存储卡可录时长：128GB 在 200Mbps 下能录多久 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：查码率；换算速率。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论
结论：录卡时长 = 卡可用容量 ÷ 码率；8 除 Mbps 得 MB/s，200Mbps 为 25MB/s，119GiB 约 81.5 分钟。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 存储卡可录时长：128GB 在 200Mbps 下能录多久相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |
| 已有基础素材或可测场景 | 按示例口径记录输入、计算与复测结果 | 没有原始参数且无法复测的项目 |

## 怎么做
1. 查码率：在相机菜单确认实际录制码率 Mbps，区分编码与帧率档位，不只按分辨率估算。
2. 换算速率：Mbps ÷ 8 = MB/s；考虑文件系统后卡容量按标称的 93% 估算可用 GiB。
3. 算总时长：可用容量 GiB × 1024 ÷ 速率 MB/s 得秒数，再除以 60 得分钟，并乘 0.9 安全系数。
4. 按备份策略折算：双卡同时录只把 1 张算作可剪容量；需要 2 机位时把每机时长相加再核对。2 人分工检查卡余量。
<a href="../../assets/templates/tool-storage-time-calc-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：128GB 卡 1 张、码率 200Mbps、可用 93%。复算：128 × 0.93 ≈ 119GiB；200Mbps ÷ 8 = 25MB/s；119 × 1024 ÷ 25 ≈ 4874 秒 ≈ 81.2 分钟；乘 0.9 安全系数约 73.1 分钟；双卡备份时有效仍为 73.1 分钟而非 146.2 分钟。复测：实录 5 分钟，文件体积应在 25 × 300 = 7500MB 的 10% 误差内。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 存储卡可录时长：128GB 在 200Mbps 下能录多久第1步：查码率出现偏差 | 停在第1步核对输入与记录，再决定是否继续 | 按第1步“查码率”重做并留下 1 条可复算结果 |
| 存储卡可录时长：128GB 在 200Mbps 下能录多久第2步：换算速率出现偏差 | 停在第2步核对输入与记录，再决定是否继续 | 按第2步“换算速率”重做并留下 1 条可复算结果 |
| 存储卡可录时长：128GB 在 200Mbps 下能录多久第3步：算总时长出现偏差 | 停在第3步核对输入与记录，再决定是否继续 | 按第3步“算总时长”重做并留下 1 条可复算结果 |
| 存储卡可录时长：128GB 在 200Mbps 下能录多久第4步：按备份策略折算出现偏差 | 停在第4步核对输入与记录，再决定是否继续 | 按第4步“按备份策略折算”重做并留下 1 条可复算结果 |

## 失败与修复
- 症状：查码率没有留下可核对记录；原因：跳过了第1步的输入与口径确认；修复：回到第1步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：换算速率没有留下可核对记录；原因：跳过了第2步的输入与口径确认；修复：回到第2步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：算总时长没有留下可核对记录；原因：跳过了第3步的输入与口径确认；修复：回到第3步重做，补 1 个输入、1 次计算与 1 次复测。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“存储卡可录时长：128GB 在 200Mbps 下能录多久第1步：查码率出现偏差”，优先动作是“停在第1步核对输入与记录，再决定是否继续”，验证时看“按第1步“查码率”重做并留下 1 条可复算结果”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“第1步完成：查码率：在相机菜单确认实际录制码率 Mbps，区分编码与帧率档位，不只按分辨率估算。”作为第一项，配合“查码率：在相机菜单确认实际录制码率 Mbps，区分编码与帧率档位，不只按分辨率估算。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 第1步完成：查码率：在相机菜单确认实际录制码率 Mbps，区分编码与帧率档位，不只按分辨率估算。
- [ ] 第2步完成：换算速率：Mbps ÷ 8 = MB/s；考虑文件系统后卡容量按标称的 93% 估算可用 GiB。
- [ ] 第3步完成：算总时长：可用容量 GiB × 1024 ÷ 速率 MB/s 得秒数，再除以 60 得分钟，并乘 0.9 安全系数。
- [ ] 第4步完成：按备份策略折算：双卡同时录只把 1 张算作可剪容量；需要 2 机位时把每机时长相加再核对。2 人分工检查卡余量。
- [ ] 按示例复算 1 次并复测 1 次，结果落在设定误差内

## 同站延伸
<a href="../tool-audio-gain-staging/">录音增益分级：把峰值定在 -12dBFS 的 3 步设置</a> · <a href="../tool-tripod-load-calc/">三脚架承重与风载：10kg 云台挂 6kg 机器够不够</a>
<p>延伸阅读：<a href="https://tools.tvcn.org/article/call-sheet/">通告单</a> · <a href="https://tools.tvcn.org/article/budget-map/">预算表</a></p>
<figure class="article-photo" data-media-id="photo-tools-digico-quantum-852-digital-mixing-console-202507" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-digico-quantum-852-digital-mixing-console-202507-400.webp 640w, /assets/media/derived/photo-tools-digico-quantum-852-digital-mixing-console-202507-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-digico-quantum-852-digital-mixing-console-202507-800.webp" alt="存储卡可录时长：128GB 在 200Mbps 下能录多久 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：存储卡可录时长：128GB 在 200Mbps 下能录多久。 <span class="media-credit">摄影：TurnOnTheNight · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
