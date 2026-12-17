---
id: post.article.post-audio-repair-denoise
site: post
type: article
lang: zh
route_role: core
translation_key: post.article.post-audio-repair-denoise
translation_status: source
title: "降噪别过头：保留人声的 3 个参数上限"
summary: "后期降噪把人声修坏多半是参数拉太狠：降噪量不超过 6dB、高频修复不超过 3dB、门限不高于 -45dB，宁可留一点底噪也不要水下声。"
slug: post-audio-repair-denoise
aliases: [post-audio-repair-denoise]
canonical_site: post
canonical_path: /article/post-audio-repair-denoise/
status: published
difficulty: intermediate
stage: post
format: guide
diagram: /images/diagrams/zh/cr-post-audio-repair-denoise-zh.svg
diagram_alt: "降噪别过头：保留人声的 3 个参数上限 四步检查示意图"
diagram_caption: "看降噪上限：降噪 ≤6dB、高频 ≤3dB、噪声门 ≤-45dB，底噪 -50dB 降到约 -56dB。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<!-- DEEP_DIVE_START -->
<p>任务：围绕“降噪别过头：保留人声的 3 个参数上限”，降噪 3 个上限：降噪量 ≤6dB、高频补偿 ≤3dB、噪声门 ≤-45dB，分 2 遍轻修并每次对比原声。 读完能按 4 步执行并用一个数值算例复算结果。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="post-audio-repair-denoise-core">
  <img src="/images/diagrams/zh/cr-post-audio-repair-denoise-zh.svg" width="1280" height="720" alt="降噪别过头：保留人声的 3 个参数上限 四步检查示意图">
  <figcaption>看降噪上限：降噪 ≤6dB、高频 ≤3dB、噪声门 ≤-45dB，底噪 -50dB 降到约 -56dB。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-audio-repair-denoise-deep-check">
  <img src="/images/diagrams/zh/post-post-audio-repair-denoise-check-zh.svg" width="1280" height="720" alt="降噪别过头：保留人声的 3 个参数上限 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先听原声；低频与嘶声分开。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论
结论：降噪 3 个上限：降噪量 ≤6dB、高频补偿 ≤3dB、噪声门 ≤-45dB，分 2 遍轻修并每次对比原声。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 降噪别过头：保留人声的 3 个参数上限相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |
| 已有基础素材或可测场景 | 按示例口径记录输入、计算与复测结果 | 没有原始参数且无法复测的项目 |

## 怎么做
1. 先听原声：标出噪声类型是空调低频、电流嘶声还是混响，不同噪声用不同工具，不指望 1 个插件全修好。
2. 低频与嘶声分开：先高通 80Hz 以下处理空调，再用宽带降噪最多 6dB，高频修复最多补 3dB。
3. 噪声门最后放：噪声门阈值不高于 -45dB，只在停顿处关门，避免台词尾音被切掉。
4. A/B 对比：每改 1 步就与原声切换听 10 秒，若人声变闷或出现水声就退回上一档。
<a href="../../assets/templates/post-audio-repair-denoise-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：目标降噪 6dB、高频补 3dB、门限 -45dB。复算：原底噪 -50dB，降 6dB 后约 -56dB；台词峰值 -12dBFS，与底噪信噪比从 38dB 提到 44dB，提升 6dB 但不超过 10dB 安全线。复测：A/B 切换 10 秒，人声不发闷、无金属水声且底噪有下降才算通过。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 降噪别过头：保留人声的 3 个参数上限第1步：先听原声出现偏差 | 停在第1步核对输入与记录，再决定是否继续 | 按第1步“先听原声”重做并留下 1 条可复算结果 |
| 降噪别过头：保留人声的 3 个参数上限第2步：低频与嘶声分开出现偏差 | 停在第2步核对输入与记录，再决定是否继续 | 按第2步“低频与嘶声分开”重做并留下 1 条可复算结果 |
| 降噪别过头：保留人声的 3 个参数上限第3步：噪声门最后放出现偏差 | 停在第3步核对输入与记录，再决定是否继续 | 按第3步“噪声门最后放”重做并留下 1 条可复算结果 |
| 降噪别过头：保留人声的 3 个参数上限第4步：A/B 对比出现偏差 | 停在第4步核对输入与记录，再决定是否继续 | 按第4步“A/B 对比”重做并留下 1 条可复算结果 |

## 失败与修复
- 症状：先听原声没有留下可核对记录；原因：跳过了第1步的输入与口径确认；修复：回到第1步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：低频与嘶声分开没有留下可核对记录；原因：跳过了第2步的输入与口径确认；修复：回到第2步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：噪声门最后放没有留下可核对记录；原因：跳过了第3步的输入与口径确认；修复：回到第3步重做，补 1 个输入、1 次计算与 1 次复测。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“降噪别过头：保留人声的 3 个参数上限第1步：先听原声出现偏差”，优先动作是“停在第1步核对输入与记录，再决定是否继续”，验证时看“按第1步“先听原声”重做并留下 1 条可复算结果”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“第1步完成：先听原声：标出噪声类型是空调低频、电流嘶声还是混响，不同噪声用不同工具，不指望 1 个插件全修好。”作为第一项，配合“先听原声：标出噪声类型是空调低频、电流嘶声还是混响，不同噪声用不同工具，不指望 1 个插件全修好。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 第1步完成：先听原声：标出噪声类型是空调低频、电流嘶声还是混响，不同噪声用不同工具，不指望 1 个插件全修好。
- [ ] 第2步完成：低频与嘶声分开：先高通 80Hz 以下处理空调，再用宽带降噪最多 6dB，高频修复最多补 3dB。
- [ ] 第3步完成：噪声门最后放：噪声门阈值不高于 -45dB，只在停顿处关门，避免台词尾音被切掉。
- [ ] 第4步完成：A/B 对比：每改 1 步就与原声切换听 10 秒，若人声变闷或出现水声就退回上一档。
- [ ] 按示例复算 1 次并复测 1 次，结果落在设定误差内

## 同站延伸
<a href="../post-deliver-ffmpeg-check/">交付前技术检查：用 4 个参数查成片有没有坏</a> · <a href="../post-titlesafe-thumbnail/">短视频封面：标题安全区与 3 个尺寸裁切</a>
<p>延伸阅读：<a href="https://post.tvcn.org/article/rough-cut/">粗剪</a> · <a href="https://post.tvcn.org/article/color/">调色</a></p>
<figure class="article-photo" data-media-id="photo-post-commodore-64-at-video-game-museum-in-berlin-4594" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-commodore-64-at-video-game-museum-in-berlin-4594-400.webp 640w, /assets/media/derived/photo-post-commodore-64-at-video-game-museum-in-berlin-4594-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-commodore-64-at-video-game-museum-in-berlin-4594-800.webp" alt="降噪别过头：保留人声的 3 个参数上限 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="914" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：降噪别过头：保留人声的 3 个参数上限。 <span class="media-credit">摄影：Marcin Wichary from San Francisco, Calif. · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
