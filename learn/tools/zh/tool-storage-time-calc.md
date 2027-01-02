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
content_type: practical-guide
formats: []
stages: ["generation", "delivery"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="tool-storage-time-calc-core">
  <img src="/images/diagrams/zh/cr-tool-storage-time-calc-zh.svg" width="1280" height="720" alt="存储卡可录时长：128GB 在 200Mbps 下能录多久 四步检查示意图">
  <figcaption>看录卡时长：128GB×93%≈119GiB，200Mbps=25MB/s，约 81 分钟，留余量 73 分钟。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-storage-time-calc-deep-check">
  <img src="/images/diagrams/zh/tools-tool-storage-time-calc-check-zh.svg" width="1280" height="720" alt="存储卡可录时长：128GB 在 200Mbps 下能录多久 开工前三步现场核对示意图">
</figure>

## 先看结论
结论：录卡时长 = 卡可用容量 ÷ 码率；8 除 Mbps 得 MB/s，200Mbps 为 25MB/s，119GiB 约 81.5 分钟。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 存储卡可录时长：128GB 在 200Mbps 下能录多久相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |

## 怎么做
1. 查码率：在相机菜单确认实际录制码率 Mbps，区分编码与帧率档位，不只按分辨率估算。
2. 换算速率：Mbps ÷ 8 = MB/s；考虑文件系统后卡容量按标称的 93% 估算可用 GiB。
3. 算总时长：可用容量 GiB × 1024 ÷ 速率 MB/s 得秒数，再除以 60 得分钟，并乘 0.9 安全系数。
4. 按备份策略折算：双卡同时录只把 1 张算作可剪容量；需要 2 机位时把每机时长相加再核对。2 人分工检查卡余量。
<a href="../../assets/templates/tool-storage-time-calc-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：128GB 卡 1 张、码率 200Mbps、可用 93%。复算：128 × 0.93 ≈ 119GiB；200Mbps ÷ 8 = 25MB/s；119 × 1024 ÷ 25 ≈ 4874 秒 ≈ 81.2 分钟；乘 0.9 安全系数约 73.1 分钟；双卡备份时有效仍为 73.1 分钟而非 146.2 分钟。复测：实录 5 分钟，文件体积应在 25 × 300 = 7500MB 的 10% 误差内。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 「查码率」这一步没有达到记录要求 | 先停下核对「查码率」的输入与记录，确认问题来源后再继续 | 重做「查码率」并留下 1 条可复算结果 |
| 「换算速率」这一步没有达到记录要求 | 先停下核对「换算速率」的输入与记录，确认问题来源后再继续 | 重做「换算速率」并留下 1 条可复算结果 |
| 「算总时长」这一步没有达到记录要求 | 先停下核对「算总时长」的输入与记录，确认问题来源后再继续 | 重做「算总时长」并留下 1 条可复算结果 |
| 「按备份策略折算」这一步没有达到记录要求 | 先停下核对「按备份策略折算」的输入与记录，确认问题来源后再继续 | 重做「按备份策略折算」并留下 1 条可复算结果 |

## 失败与修复
- 「查码率」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「查码率」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「换算速率」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「换算速率」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「算总时长」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「算总时长」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。

## 验收
- [ ] 第1步完成：查码率：在相机菜单确认实际录制码率 Mbps，区分编码与帧率档位，不只按分辨率估算。
- [ ] 第2步完成：换算速率：Mbps ÷ 8 = MB/s；考虑文件系统后卡容量按标称的 93% 估算可用 GiB。
- [ ] 第3步完成：算总时长：可用容量 GiB × 1024 ÷ 速率 MB/s 得秒数，再除以 60 得分钟，并乘 0.9 安全系数。
- [ ] 第4步完成：按备份策略折算：双卡同时录只把 1 张算作可剪容量；需要 2 机位时把每机时长相加再核对。2 人分工检查卡余量。

## 同站延伸
<a href="../tool-audio-gain-staging/">录音增益分级：把峰值定在 -12dBFS 的 3 步设置</a> · <a href="../tool-tripod-load-calc/">三脚架承重与风载：10kg 云台挂 6kg 机器够不够</a>
<figure class="article-photo" data-media-id="photo-tools-digico-quantum-852-digital-mixing-console-202507" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-digico-quantum-852-digital-mixing-console-202507-400.webp 640w, /assets/media/derived/photo-tools-digico-quantum-852-digital-mixing-console-202507-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-digico-quantum-852-digital-mixing-console-202507-800.webp" alt="存储卡可录时长：128GB 在 200Mbps 下能录多久 相关场景与器材的图库示意照片" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>题图（图库照片）：存储卡可录时长：128GB 在 200Mbps 下能录多久。 <span class="media-credit">摄影：TurnOnTheNight · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。工具规格、价格、地区可用性和软件版本会随时间变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
