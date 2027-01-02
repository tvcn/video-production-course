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
content_type: practical-guide
formats: []
stages: ["sound"]
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="post-audio-repair-denoise-core">
  <img src="/images/diagrams/zh/cr-post-audio-repair-denoise-zh.svg" width="1280" height="720" alt="降噪别过头：保留人声的 3 个参数上限 四步检查示意图">
  <figcaption>看降噪上限：降噪 ≤6dB、高频 ≤3dB、噪声门 ≤-45dB，底噪 -50dB 降到约 -56dB。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-audio-repair-denoise-deep-check">
  <img src="/images/diagrams/zh/post-post-audio-repair-denoise-check-zh.svg" width="1280" height="720" alt="降噪别过头：保留人声的 3 个参数上限 开工前三步现场核对示意图">
</figure>

## 先看结论
结论：降噪 3 个上限：降噪量 ≤6dB、高频补偿 ≤3dB、噪声门 ≤-45dB，分 2 遍轻修并每次对比原声。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 降噪别过头：保留人声的 3 个参数上限相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |

## 怎么做
1. 先听原声：标出噪声类型是空调低频、电流嘶声还是混响，不同噪声用不同工具，不指望 1 个插件全修好。
2. 低频与嘶声分开：先高通 80Hz 以下处理空调，再用宽带降噪最多 6dB，高频修复最多补 3dB。
3. 噪声门最后放：噪声门阈值不高于 -45dB，只在停顿处关门，避免台词尾音被切掉。
4. A/B 对比：每改 1 步就与原声切换听 10 秒，若人声变闷或出现水声就退回上一档。
<a href="../../assets/templates/post-audio-repair-denoise-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：目标降噪 6dB、高频补 3dB、门限 -45dB。复算：原底噪 -50dB，降 6dB 后约 -56dB；台词峰值 -12dBFS，与底噪信噪比从 38dB 提到 44dB，提升 6dB 但不超过 10dB 安全线。复测：A/B 切换 10 秒，人声不发闷、无金属水声且底噪有下降才算通过。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 「先听原声」这一步没有达到记录要求 | 先停下核对「先听原声」的输入与记录，确认问题来源后再继续 | 重做「先听原声」并留下 1 条可复算结果 |
| 「低频与嘶声分开」这一步没有达到记录要求 | 先停下核对「低频与嘶声分开」的输入与记录，确认问题来源后再继续 | 重做「低频与嘶声分开」并留下 1 条可复算结果 |
| 「噪声门最后放」这一步没有达到记录要求 | 先停下核对「噪声门最后放」的输入与记录，确认问题来源后再继续 | 重做「噪声门最后放」并留下 1 条可复算结果 |
| 「A/B 对比」这一步没有达到记录要求 | 先停下核对「A/B 对比」的输入与记录，确认问题来源后再继续 | 重做「A/B 对比」并留下 1 条可复算结果 |

## 失败与修复
- 「先听原声」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「先听原声」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「低频与嘶声分开」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「低频与嘶声分开」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「噪声门最后放」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「噪声门最后放」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。

## 验收
- [ ] 第1步完成：先听原声：标出噪声类型是空调低频、电流嘶声还是混响，不同噪声用不同工具，不指望 1 个插件全修好。
- [ ] 第2步完成：低频与嘶声分开：先高通 80Hz 以下处理空调，再用宽带降噪最多 6dB，高频修复最多补 3dB。
- [ ] 第3步完成：噪声门最后放：噪声门阈值不高于 -45dB，只在停顿处关门，避免台词尾音被切掉。
- [ ] 第4步完成：A/B 对比：每改 1 步就与原声切换听 10 秒，若人声变闷或出现水声就退回上一档。

## 同站延伸
<a href="../post-deliver-ffmpeg-check/">交付前技术检查：用 4 个参数查成片有没有坏</a> · <a href="../post-titlesafe-thumbnail/">短视频封面：标题安全区与 3 个尺寸裁切</a>
<figure class="article-photo" data-media-id="photo-post-commodore-64-at-video-game-museum-in-berlin-4594" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-commodore-64-at-video-game-museum-in-berlin-4594-400.webp 640w, /assets/media/derived/photo-post-commodore-64-at-video-game-museum-in-berlin-4594-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-commodore-64-at-video-game-museum-in-berlin-4594-800.webp" alt="降噪别过头：保留人声的 3 个参数上限 相关场景与器材的图库示意照片" width="1280" height="914" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>题图（图库照片）：降噪别过头：保留人声的 3 个参数上限。 <span class="media-credit">摄影：Marcin Wichary from San Francisco, Calif. · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。剪辑、调色与声音参数会随软件版本、播放设备和监听环境变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
