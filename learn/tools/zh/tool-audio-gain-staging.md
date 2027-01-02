---
id: tools.tool.tool-audio-gain-staging
site: tools
type: tool
lang: zh
route_role: core
translation_key: tools.tool.tool-audio-gain-staging
translation_status: source
title: "录音增益分级：把峰值定在 -12dBFS 的 3 步设置"
summary: "录音增益分 3 步：先把输入衰减打开、让正常说话峰值落在 -12dBFS、环境声落在 -50 到 -40dBFS，检查耳机不失真。"
slug: tool-audio-gain-staging
aliases: [tool-audio-gain-staging]
canonical_site: tools
canonical_path: /article/tool-audio-gain-staging/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/zh/cr-tool-audio-gain-staging-zh.svg
diagram_alt: "录音增益分级：把峰值定在 -12dBFS 的 3 步设置 四步检查示意图"
diagram_caption: "看增益三级：说话峰值 -12dBFS、底噪低于 -60dBFS、最大峰值不超 -6dBFS。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [tools.producing.call-sheet, tools.producing.budget-map, tools.camera.camera-choice]
content_type: practical-guide
formats: []
stages: ["sound", "generation"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="tool-audio-gain-staging-core">
  <img src="/images/diagrams/zh/cr-tool-audio-gain-staging-zh.svg" width="1280" height="720" alt="录音增益分级：把峰值定在 -12dBFS 的 3 步设置 四步检查示意图">
  <figcaption>看增益三级：说话峰值 -12dBFS、底噪低于 -60dBFS、最大峰值不超 -6dBFS。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-audio-gain-staging-deep-check">
  <img src="/images/diagrams/zh/tools-tool-audio-gain-staging-check-zh.svg" width="1280" height="720" alt="录音增益分级：把峰值定在 -12dBFS 的 3 步设置 开工前三步现场核对示意图">
</figure>

## 先看结论
结论：录音增益先设话筒衰减与输入电平，让说话峰值到 -12dBFS、底噪在 -60dBFS 以下，再锁增益不随说话人波动。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 录音增益分级：把峰值定在 -12dBFS 的 3 步设置相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |

## 怎么做
1. 设衰减与供电：按话筒灵敏度先开 -10dB 衰减或低增益档，确认 48V 幻象供电或无线接收输出匹配。
2. 让正常说话：请被访者用正常音量说 10 秒，调输入旋钮让峰值表落在 -12dBFS 左右，绿色区间不到黄。
3. 看底噪与余量：安静 10 秒确认底噪低于 -60dBFS，同时让最大笑声峰值不超过 -6dBFS，避免削波。
4. 锁增益并回放：关闭自动电平，录 30 秒戴耳机回放，检查齿音和喷麦，记下当前旋钮刻度。
<a href="../../assets/templates/tool-audio-gain-staging-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：目标峰值 -12dBFS、底噪上限 -60dBFS、最大峰值 -6dBFS。复算：正常说话到最大笑声的余量 -6 − (-12) = 6dB；底噪到说话峰值的动态范围 -12 − (-60) = 48dB；输入增益每加 6dB 峰值翻倍，因此先调衰减再动旋钮。复测：回放 30 秒，峰值表在 -12dBFS 上下 3dB 内且无红灯削波。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 「设衰减与供电」这一步没有达到记录要求 | 先停下核对「设衰减与供电」的输入与记录，确认问题来源后再继续 | 重做「设衰减与供电」并留下 1 条可复算结果 |
| 「让正常说话」这一步没有达到记录要求 | 先停下核对「让正常说话」的输入与记录，确认问题来源后再继续 | 重做「让正常说话」并留下 1 条可复算结果 |
| 「看底噪与余量」这一步没有达到记录要求 | 先停下核对「看底噪与余量」的输入与记录，确认问题来源后再继续 | 重做「看底噪与余量」并留下 1 条可复算结果 |
| 「锁增益并回放」这一步没有达到记录要求 | 先停下核对「锁增益并回放」的输入与记录，确认问题来源后再继续 | 重做「锁增益并回放」并留下 1 条可复算结果 |

## 失败与修复
- 「设衰减与供电」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「设衰减与供电」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「让正常说话」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「让正常说话」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「看底噪与余量」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「看底噪与余量」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。

## 验收
- [ ] 第1步完成：设衰减与供电：按话筒灵敏度先开 -10dB 衰减或低增益档，确认 48V 幻象供电或无线接收输出匹配。
- [ ] 第2步完成：让正常说话：请被访者用正常音量说 10 秒，调输入旋钮让峰值表落在 -12dBFS 左右，绿色区间不到黄。
- [ ] 第3步完成：看底噪与余量：安静 10 秒确认底噪低于 -60dBFS，同时让最大笑声峰值不超过 -6dBFS，避免削波。
- [ ] 第4步完成：锁增益并回放：关闭自动电平，录 30 秒戴耳机回放，检查齿音和喷麦，记下当前旋钮刻度。

## 同站延伸
<a href="../tool-tripod-load-calc/">三脚架承重与风载：10kg 云台挂 6kg 机器够不够</a> · <a href="../tool-lav-visibility-check/">领夹麦隐形检查：3 种衣领的固定位置与摩擦测试</a>
<figure class="article-photo" data-media-id="photo-tools-wooden-camera-zip-box-pro" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-wooden-camera-zip-box-pro-400.webp 640w, /assets/media/derived/photo-tools-wooden-camera-zip-box-pro-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-wooden-camera-zip-box-pro-800.webp" alt="录音增益分级：把峰值定在 -12dBFS 的 3 步设置 相关场景与器材的图库示意照片" width="1280" height="927" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>题图（图库照片）：录音增益分级：把峰值定在 -12dBFS 的 3 步设置。 <span class="media-credit">摄影：MariahMartinez1 · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。工具规格、价格、地区可用性和软件版本会随时间变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
