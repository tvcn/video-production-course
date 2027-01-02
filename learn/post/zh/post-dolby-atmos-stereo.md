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
content_type: practical-guide
formats: []
stages: ["finish"]
evidence_status: working-note
tested: false
editorial_status: archived
editorial_action_date: 2027-01-02
editorial_archived_reason: "价格、地区、平台或授权时效强，未取得可长期复核的公开依据：从主索引撤下并加 noindex，仅保留历史记录。"
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="post-dolby-atmos-stereo-core">
  <img src="/images/diagrams/zh/cr-post-dolby-atmos-stereo-zh.svg" width="1280" height="720" alt="沉浸声混音：5.1 总线降到立体声不塌的 3 步 四步检查示意图">
  <figcaption>看 5.1 降立体声：对白居中 0.707、环绕降 3dB、LFE 80Hz 以下按 0.5 加入并做 3 设备试听。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-dolby-atmos-stereo-deep-check">
  <img src="/images/diagrams/zh/post-post-dolby-atmos-stereo-check-zh.svg" width="1280" height="720" alt="沉浸声混音：5.1 总线降到立体声不塌的 3 步 开工前三步现场核对示意图">
</figure>

## 先看结论
结论：5.1 降立体声保 3 件事：对白在中置居中、环绕下混比原电平低 3dB、LFE 80Hz 以下按 0.5 系数加到左右并检查相位。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 沉浸声混音：5.1 总线降到立体声不塌的 3 步相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |

## 怎么做
1. 分轨检查：把对白、音乐、音效、环绕与 LFE 分组，确认 5.1 母版里对白主要来自中置声道。
2. 对白居中：下混时中置按约 0.707 系数平均分到左右，保持对白相对音乐高 4–6dB，不让左右声相把对白拉偏。
3. 环绕与低频处理：环绕按 -3dB 并入左右，LFE 经 80Hz 低通后按 0.5 加入左右并核对与主音箱相位一致。
4. 做 2 版试听：在监听音箱、耳机与手机外放 3 种设备各听 1 遍，检查对白清晰、低频不轰、环绕效果仍可辨。
<a href="../../assets/templates/post-dolby-atmos-stereo-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：对白峰值 -6dBFS、音乐 -12dBFS、环绕 -15dBFS。复算：对白与音乐差 -6 − (-12) = 6dB，满足 4–6dB 区间上沿；环绕按 -3dB 后变 -18dBFS；LFE 按 0.5 系数约 -6dB 并入左右；3 种设备各 1 轮共 3 轮试听。复测：每轮记 1 条对白清晰度结论，3 轮均通过才交付。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 「分轨检查」这一步没有达到记录要求 | 先停下核对「分轨检查」的输入与记录，确认问题来源后再继续 | 重做「分轨检查」并留下 1 条可复算结果 |
| 「对白居中」这一步没有达到记录要求 | 先停下核对「对白居中」的输入与记录，确认问题来源后再继续 | 重做「对白居中」并留下 1 条可复算结果 |
| 「环绕与低频处理」这一步没有达到记录要求 | 先停下核对「环绕与低频处理」的输入与记录，确认问题来源后再继续 | 重做「环绕与低频处理」并留下 1 条可复算结果 |
| 「做 2 版试听」这一步没有达到记录要求 | 先停下核对「做 2 版试听」的输入与记录，确认问题来源后再继续 | 重做「做 2 版试听」并留下 1 条可复算结果 |

## 失败与修复
- 「分轨检查」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「分轨检查」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「对白居中」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「对白居中」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「环绕与低频处理」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「环绕与低频处理」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。

## 验收
- [ ] 第1步完成：分轨检查：把对白、音乐、音效、环绕与 LFE 分组，确认 5.1 母版里对白主要来自中置声道。
- [ ] 第2步完成：对白居中：下混时中置按约 0.707 系数平均分到左右，保持对白相对音乐高 4–6dB，不让左右声相把对白拉偏。
- [ ] 第3步完成：环绕与低频处理：环绕按 -3dB 并入左右，LFE 经 80Hz 低通后按 0.5 加入左右并核对与主音箱相位一致。
- [ ] 第4步完成：做 2 版试听：在监听音箱、耳机与手机外放 3 种设备各听 1 遍，检查对白清晰、低频不轰、环绕效果仍可辨。

## 同站延伸
<a href="../post-proxy-crash-recovery/">剪辑崩溃恢复：自动保存、代理与备份 3 层怎么设</a> · <a href="../post-loudness-dialogue-first/">对白优先混音：-16 LUFS 下音乐与音效怎么让位</a>
<figure class="article-photo" data-media-id="photo-post-yamaha-gs1-digital-synthesizer-with-fm-synthesis" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-yamaha-gs1-digital-synthesizer-with-fm-synthesis-400.webp 640w, /assets/media/derived/photo-post-yamaha-gs1-digital-synthesizer-with-fm-synthesis-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-yamaha-gs1-digital-synthesizer-with-fm-synthesis-800.webp" alt="沉浸声混音：5.1 总线降到立体声不塌的 3 步 相关场景与器材的图库示意照片" width="1280" height="544" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>题图（图库照片）：沉浸声混音：5.1 总线降到立体声不塌的 3 步。 <span class="media-credit">摄影：File:Yamaha GS1 FM Synthesizer (inside), Center for Computer Research in Music and Acoustics (CCRMA), Stanford University (2015-04-26 01.45.47 by Daniel Hart... · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。剪辑、调色与声音参数会随软件版本、播放设备和监听环境变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
