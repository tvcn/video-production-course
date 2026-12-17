---
id: post.article.post-dolby-atmos-stereo
site: post
type: article
lang: zh
route_role: core
translation_key: post.article.post-dolby-atmos-stereo
translation_status: source
title: "沉浸声混音：5.1 总线降到立体声不塌的 3 步"
summary: "5.1 混音降立体声要先保对白：对白锚在中置并复制到左右，环绕声单独做 1 条下混电平表，低频按 80Hz 分频并比 5.1 降 3dB。"
slug: post-dolby-atmos-stereo
aliases: [post-dolby-atmos-stereo]
canonical_site: post
canonical_path: /article/post-dolby-atmos-stereo/
status: published
difficulty: advanced
stage: delivery
format: guide
diagram: /images/diagrams/zh/cr-post-dolby-atmos-stereo-zh.svg
diagram_alt: "沉浸声混音：5.1 总线降到立体声不塌的 3 步 四步检查示意图"
diagram_caption: "看 5.1 降立体声：对白居中 0.707、环绕降 3dB、LFE 80Hz 以下按 0.5 加入并做 3 设备试听。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<!-- DEEP_DIVE_START -->
<p>任务：围绕“沉浸声混音：5.1 总线降到立体声不塌的 3 步”，5.1 降立体声保 3 件事：对白在中置居中、环绕下混比原电平低 3dB、LFE 80Hz 以下按 0.5 系数加到左右并检查相位。 读完能按 4 步执行并用一个数值算例复算结果。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="post-dolby-atmos-stereo-core">
  <img src="/images/diagrams/zh/cr-post-dolby-atmos-stereo-zh.svg" width="1280" height="720" alt="沉浸声混音：5.1 总线降到立体声不塌的 3 步 四步检查示意图">
  <figcaption>看 5.1 降立体声：对白居中 0.707、环绕降 3dB、LFE 80Hz 以下按 0.5 加入并做 3 设备试听。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-dolby-atmos-stereo-deep-check">
  <img src="/images/diagrams/zh/post-post-dolby-atmos-stereo-check-zh.svg" width="1280" height="720" alt="沉浸声混音：5.1 总线降到立体声不塌的 3 步 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：分轨检查；对白居中。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论
结论：5.1 降立体声保 3 件事：对白在中置居中、环绕下混比原电平低 3dB、LFE 80Hz 以下按 0.5 系数加到左右并检查相位。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 沉浸声混音：5.1 总线降到立体声不塌的 3 步相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |
| 已有基础素材或可测场景 | 按示例口径记录输入、计算与复测结果 | 没有原始参数且无法复测的项目 |

## 怎么做
1. 分轨检查：把对白、音乐、音效、环绕与 LFE 分组，确认 5.1 母版里对白主要来自中置声道。
2. 对白居中：下混时中置按约 0.707 系数平均分到左右，保持对白相对音乐高 4–6dB，不让左右声相把对白拉偏。
3. 环绕与低频处理：环绕按 -3dB 并入左右，LFE 经 80Hz 低通后按 0.5 加入左右并核对与主音箱相位一致。
4. 做 2 版试听：在监听音箱、耳机与手机外放 3 种设备各听 1 遍，检查对白清晰、低频不轰、环绕效果仍可辨。
<a href="../../assets/templates/post-dolby-atmos-stereo-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：对白峰值 -6dBFS、音乐 -12dBFS、环绕 -15dBFS。复算：对白与音乐差 -6 − (-12) = 6dB，满足 4–6dB 区间上沿；环绕按 -3dB 后变 -18dBFS；LFE 按 0.5 系数约 -6dB 并入左右；3 种设备各 1 轮共 3 轮试听。复测：每轮记 1 条对白清晰度结论，3 轮均通过才交付。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 沉浸声混音：5.1 总线降到立体声不塌的 3 步第1步：分轨检查出现偏差 | 停在第1步核对输入与记录，再决定是否继续 | 按第1步“分轨检查”重做并留下 1 条可复算结果 |
| 沉浸声混音：5.1 总线降到立体声不塌的 3 步第2步：对白居中出现偏差 | 停在第2步核对输入与记录，再决定是否继续 | 按第2步“对白居中”重做并留下 1 条可复算结果 |
| 沉浸声混音：5.1 总线降到立体声不塌的 3 步第3步：环绕与低频处理出现偏差 | 停在第3步核对输入与记录，再决定是否继续 | 按第3步“环绕与低频处理”重做并留下 1 条可复算结果 |
| 沉浸声混音：5.1 总线降到立体声不塌的 3 步第4步：做 2 版试听出现偏差 | 停在第4步核对输入与记录，再决定是否继续 | 按第4步“做 2 版试听”重做并留下 1 条可复算结果 |

## 失败与修复
- 症状：分轨检查没有留下可核对记录；原因：跳过了第1步的输入与口径确认；修复：回到第1步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：对白居中没有留下可核对记录；原因：跳过了第2步的输入与口径确认；修复：回到第2步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：环绕与低频处理没有留下可核对记录；原因：跳过了第3步的输入与口径确认；修复：回到第3步重做，补 1 个输入、1 次计算与 1 次复测。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“沉浸声混音：5.1 总线降到立体声不塌的 3 步第1步：分轨检查出现偏差”，优先动作是“停在第1步核对输入与记录，再决定是否继续”，验证时看“按第1步“分轨检查”重做并留下 1 条可复算结果”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“第1步完成：分轨检查：把对白、音乐、音效、环绕与 LFE 分组，确认 5.1 母版里对白主要来自中置声道。”作为第一项，配合“分轨检查：把对白、音乐、音效、环绕与 LFE 分组，确认 5.1 母版里对白主要来自中置声道。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 第1步完成：分轨检查：把对白、音乐、音效、环绕与 LFE 分组，确认 5.1 母版里对白主要来自中置声道。
- [ ] 第2步完成：对白居中：下混时中置按约 0.707 系数平均分到左右，保持对白相对音乐高 4–6dB，不让左右声相把对白拉偏。
- [ ] 第3步完成：环绕与低频处理：环绕按 -3dB 并入左右，LFE 经 80Hz 低通后按 0.5 加入左右并核对与主音箱相位一致。
- [ ] 第4步完成：做 2 版试听：在监听音箱、耳机与手机外放 3 种设备各听 1 遍，检查对白清晰、低频不轰、环绕效果仍可辨。
- [ ] 按示例复算 1 次并复测 1 次，结果落在设定误差内

## 同站延伸
<a href="../post-proxy-crash-recovery/">剪辑崩溃恢复：自动保存、代理与备份 3 层怎么设</a> · <a href="../post-loudness-dialogue-first/">对白优先混音：-16 LUFS 下音乐与音效怎么让位</a>
<p>延伸阅读：<a href="https://post.tvcn.org/article/rough-cut/">粗剪</a> · <a href="https://post.tvcn.org/article/color/">调色</a></p>
<figure class="article-photo" data-media-id="photo-post-yamaha-gs1-digital-synthesizer-with-fm-synthesis" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-yamaha-gs1-digital-synthesizer-with-fm-synthesis-400.webp 640w, /assets/media/derived/photo-post-yamaha-gs1-digital-synthesizer-with-fm-synthesis-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-yamaha-gs1-digital-synthesizer-with-fm-synthesis-800.webp" alt="沉浸声混音：5.1 总线降到立体声不塌的 3 步 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="544" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：沉浸声混音：5.1 总线降到立体声不塌的 3 步。 <span class="media-credit">摄影：File:Yamaha GS1 FM Synthesizer (inside), Center for Computer Research in Music and Acoustics (CCRMA), Stanford University (2015-04-26 01.45.47 by Daniel Hart... · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
