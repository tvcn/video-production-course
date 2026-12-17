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
---
<!-- DEEP_DIVE_START -->
<p>任务：围绕“录音增益分级：把峰值定在 -12dBFS 的 3 步设置”，录音增益先设话筒衰减与输入电平，让说话峰值到 -12dBFS、底噪在 -60dBFS 以下，再锁增益不随说话人波动。 读完能按 4 步执行并用一个数值算例复算结果。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="tool-audio-gain-staging-core">
  <img src="/images/diagrams/zh/cr-tool-audio-gain-staging-zh.svg" width="1280" height="720" alt="录音增益分级：把峰值定在 -12dBFS 的 3 步设置 四步检查示意图">
  <figcaption>看增益三级：说话峰值 -12dBFS、底噪低于 -60dBFS、最大峰值不超 -6dBFS。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-tool-audio-gain-staging-deep-check">
  <img src="/images/diagrams/zh/tools-tool-audio-gain-staging-check-zh.svg" width="1280" height="720" alt="录音增益分级：把峰值定在 -12dBFS 的 3 步设置 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：设衰减与供电；让正常说话。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论
结论：录音增益先设话筒衰减与输入电平，让说话峰值到 -12dBFS、底噪在 -60dBFS 以下，再锁增益不随说话人波动。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 录音增益分级：把峰值定在 -12dBFS 的 3 步设置相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |
| 已有基础素材或可测场景 | 按示例口径记录输入、计算与复测结果 | 没有原始参数且无法复测的项目 |

## 怎么做
1. 设衰减与供电：按话筒灵敏度先开 -10dB 衰减或低增益档，确认 48V 幻象供电或无线接收输出匹配。
2. 让正常说话：请被访者用正常音量说 10 秒，调输入旋钮让峰值表落在 -12dBFS 左右，绿色区间不到黄。
3. 看底噪与余量：安静 10 秒确认底噪低于 -60dBFS，同时让最大笑声峰值不超过 -6dBFS，避免削波。
4. 锁增益并回放：关闭自动电平，录 30 秒戴耳机回放，检查齿音和喷麦，记下当前旋钮刻度。
<a href="../../assets/templates/tool-audio-gain-staging-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：目标峰值 -12dBFS、底噪上限 -60dBFS、最大峰值 -6dBFS。复算：正常说话到最大笑声的余量 -6 − (-12) = 6dB；底噪到说话峰值的动态范围 -12 − (-60) = 48dB；输入增益每加 6dB 峰值翻倍，因此先调衰减再动旋钮。复测：回放 30 秒，峰值表在 -12dBFS 上下 3dB 内且无红灯削波。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 录音增益分级：把峰值定在 -12dBFS 的 3 步设置第1步：设衰减与供电出现偏差 | 停在第1步核对输入与记录，再决定是否继续 | 按第1步“设衰减与供电”重做并留下 1 条可复算结果 |
| 录音增益分级：把峰值定在 -12dBFS 的 3 步设置第2步：让正常说话出现偏差 | 停在第2步核对输入与记录，再决定是否继续 | 按第2步“让正常说话”重做并留下 1 条可复算结果 |
| 录音增益分级：把峰值定在 -12dBFS 的 3 步设置第3步：看底噪与余量出现偏差 | 停在第3步核对输入与记录，再决定是否继续 | 按第3步“看底噪与余量”重做并留下 1 条可复算结果 |
| 录音增益分级：把峰值定在 -12dBFS 的 3 步设置第4步：锁增益并回放出现偏差 | 停在第4步核对输入与记录，再决定是否继续 | 按第4步“锁增益并回放”重做并留下 1 条可复算结果 |

## 失败与修复
- 症状：设衰减与供电没有留下可核对记录；原因：跳过了第1步的输入与口径确认；修复：回到第1步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：让正常说话没有留下可核对记录；原因：跳过了第2步的输入与口径确认；修复：回到第2步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：看底噪与余量没有留下可核对记录；原因：跳过了第3步的输入与口径确认；修复：回到第3步重做，补 1 个输入、1 次计算与 1 次复测。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“录音增益分级：把峰值定在 -12dBFS 的 3 步设置第1步：设衰减与供电出现偏差”，优先动作是“停在第1步核对输入与记录，再决定是否继续”，验证时看“按第1步“设衰减与供电”重做并留下 1 条可复算结果”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“第1步完成：设衰减与供电：按话筒灵敏度先开 -10dB 衰减或低增益档，确认 48V 幻象供电或无线接收输出匹配。”作为第一项，配合“设衰减与供电：按话筒灵敏度先开 -10dB 衰减或低增益档，确认 48V 幻象供电或无线接收输出匹配。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 第1步完成：设衰减与供电：按话筒灵敏度先开 -10dB 衰减或低增益档，确认 48V 幻象供电或无线接收输出匹配。
- [ ] 第2步完成：让正常说话：请被访者用正常音量说 10 秒，调输入旋钮让峰值表落在 -12dBFS 左右，绿色区间不到黄。
- [ ] 第3步完成：看底噪与余量：安静 10 秒确认底噪低于 -60dBFS，同时让最大笑声峰值不超过 -6dBFS，避免削波。
- [ ] 第4步完成：锁增益并回放：关闭自动电平，录 30 秒戴耳机回放，检查齿音和喷麦，记下当前旋钮刻度。
- [ ] 按示例复算 1 次并复测 1 次，结果落在设定误差内

## 同站延伸
<a href="../tool-tripod-load-calc/">三脚架承重与风载：10kg 云台挂 6kg 机器够不够</a> · <a href="../tool-lav-visibility-check/">领夹麦隐形检查：3 种衣领的固定位置与摩擦测试</a>
<p>延伸阅读：<a href="https://tools.tvcn.org/article/call-sheet/">通告单</a> · <a href="https://tools.tvcn.org/article/budget-map/">预算表</a></p>
<figure class="article-photo" data-media-id="photo-tools-wooden-camera-zip-box-pro" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-wooden-camera-zip-box-pro-400.webp 640w, /assets/media/derived/photo-tools-wooden-camera-zip-box-pro-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-wooden-camera-zip-box-pro-800.webp" alt="录音增益分级：把峰值定在 -12dBFS 的 3 步设置 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="927" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：录音增益分级：把峰值定在 -12dBFS 的 3 步设置。 <span class="media-credit">摄影：MariahMartinez1 · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
