---
id: post.case.case-vertical-drama-post
site: post
type: case
lang: zh
route_role: core
translation_key: post.case.case-vertical-drama-post
translation_status: source
title: "案例拆解：2 分钟竖屏短剧的后期交付包"
summary: "教学复合复盘：2 分钟竖屏短剧后期要交 5 件：母版、字幕、封面、竖屏 1080×1920 版和无字版，逐项验收。"
slug: case-vertical-drama-post
aliases: [case-vertical-drama-post]
canonical_site: post
canonical_path: /article/case-vertical-drama-post/
status: published
difficulty: beginner
stage: post
format: case-study
diagram: /images/diagrams/zh/cr-case-vertical-drama-post-zh.svg
diagram_alt: "案例拆解：2 分钟竖屏短剧的后期交付包 四步检查示意图"
diagram_caption: "看 2 分钟竖屏短剧的 5 件交付：母版、竖屏版 1080×1920、字幕、封面、无字版。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<!-- DEEP_DIVE_START -->
<p>任务：竖屏短剧要交 2 分钟后期成片，平台只收 9:16 的 1080×1920，后期需一次交齐母版、字幕、封面、竖屏版和无字版 5 件并逐项验收。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="case-vertical-drama-post-core">
  <img src="/images/diagrams/zh/cr-case-vertical-drama-post-zh.svg" width="1280" height="720" alt="案例拆解：2 分钟竖屏短剧的后期交付包 四步检查示意图">
  <figcaption>看 2 分钟竖屏短剧的 5 件交付：母版、竖屏版 1080×1920、字幕、封面、无字版。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论
结论：2 分钟 = 120 秒、按 25fps 共 3000 帧；母版 16:9 与竖屏 1080×1920 各 1 条，字幕 1 份、封面 1 张、无字版 1 条，共 5 件逐一核对。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 2 分钟竖屏短剧、5 件交付 | 平台规格表与 QC 清单 | 需要杜比视界或影院 DCP 的院线交付 |
| 25fps、1080×1920、字幕 1 份 | 逐件播放与截图验收 | 涉及未授权音乐或字体的成片 |

## 怎么做
1. 先按 25fps 核对时间线总长 3000 帧，清理空轨和重复素材，再锁定画面不再改剪辑。
2. 导出 16:9 母版和 1080×1920 竖屏版各 1 条，检查字幕在竖屏底部安全区且不超过 2 行。
3. 从第 1 集结尾截取 1 张封面，导 1 份 SRT 字幕和 1 条无字版，文件名统一带 v1。
4. 按 5 件清单逐件播放并截图验收，缺件或黑帧先补再交平台。
<a href="../../assets/templates/case-vertical-drama-post-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：2 分钟 = 120 秒、25fps、5 件交付。复算：120 秒 × 25fps = 3000 帧；竖屏 1080 × 1920 像素，需 1 条竖屏版；交付 5 件各 1 份，文件名统一 v1。复测：抽查母版与竖屏版字幕位置，均在底部安全区且不超过 2 行。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 2 分钟竖屏短剧后期竖屏版字幕被裁 | 字幕放在画面下方 3% 处 | 移到下方 10% 安全区并重新导出 |
| 封面用的是模糊截图 | 随便截了 1 帧 | 从结尾选清晰帧或重做 1 张 1080×1920 封面 |
| 无字版仍有旁白字幕 | 字幕轨未关闭 | 关闭字幕轨再导 v1-clean |
| 交付缺 SRT 字幕 | 只导了烧录字幕版 | 补 1 份 SRT 并核对 3000 帧时间轴 |

## 失败与修复
- 症状：竖屏人物头被切；原因：裁切中心偏移；修复：重新构图让眼睛落在画面上 1/3。
- 症状：导出体积过大；原因：码率设 20 Mbps；修复：按平台上限降到 10 Mbps 并复核清晰度。
- 症状：封面字太小；原因：字号只有 40 像素；修复：主标题加到 90 像素以上再导出。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“2 分钟竖屏短剧后期竖屏版字幕被裁”，优先动作是“字幕放在画面下方 3% 处”，验证时看“移到下方 10% 安全区并重新导出”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“症状：竖屏人物头被切；原因：裁切中心偏移；修复：重新构图让眼睛落在画面上 1/3。”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“母版与竖屏版均 3000 帧、25fps、时长 120 秒”作为第一项，配合“先按 25fps 核对时间线总长 3000 帧，清理空轨和重复素材，再锁定画面不再改剪辑。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 母版与竖屏版均 3000 帧、25fps、时长 120 秒
- [ ] 竖屏版分辨率 1080×1920 且为 9:16
- [ ] 字幕 1 份 SRT 与烧录版均不超过 2 行、在安全区
- [ ] 封面 1 张 1080×1920 且标题清晰
- [ ] 无字版 1 条无任何字幕和花字
- [ ] 5 件文件名统一带 v1 且有验收截图

## 同站延伸
<a href="../tool-sound-deliver-check/">声音交付检查工具：3 条音轨与 3 个指标</a> · <a href="../tool-proxy-workflow-check/">代理流程检查工具：5 项确认不掉素材</a>
<p>延伸阅读：<a href="https://post.tvcn.org/article/rough-cut/">粗剪</a> · <a href="https://post.tvcn.org/article/color/">调色</a></p>
## 复测记录

| 项目 | 记录 |
|---|---|
| 时间 | 2026-12-16 登记；每 6 个月或条件变化时复测 |
| 条件 | 2 分钟竖屏短剧、5 件交付（确认方式：平台规格表与 QC 清单） |
| 设备与环境 | 先按 25fps 核对时间线总长 3000 帧 |
| 观测结果 | 母版与竖屏版均 3000 帧、25fps、时长 120 秒 |
| 失效条件 | 症状：竖屏人物头被切；原因：裁切中心偏移；修复：重新构图让眼睛落在画面上 1/3。 |





<figure class="article-photo" data-media-id="photo-post-sdi-in" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-sdi-in-400.webp 640w, /assets/media/derived/photo-post-sdi-in-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-sdi-in-800.webp" alt="案例拆解：2 分钟竖屏短剧的后期交付包 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：案例拆解：2 分钟竖屏短剧的后期交付包。 <span class="media-credit">摄影：Timothée Cognard · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-before-and-after-image-of-photo-editing-on-three-per" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-before-and-after-image-of-photo-editing-on-three-per-400.webp 640w, /assets/media/derived/photo-post-before-and-after-image-of-photo-editing-on-three-per-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-before-and-after-image-of-photo-editing-on-three-per-800.webp" alt="案例拆解：2 分钟竖屏短剧的后期交付包 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="1016" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：案例拆解：2 分钟竖屏短剧的后期交付包。 <span class="media-credit">摄影：Trinity77.jpg: Tim Colegrove derivative works: Pittigrilli · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
