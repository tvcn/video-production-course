---
id: post.vfx.keying
site: post
type: article
lang: zh
route_role: core
translation_key: post.vfx.keying
translation_status: source
title: 抠像：先抠边缘，再调色
summary: 抠像先看边缘，再看颜色；边缘糊了，调色救不回来。
slug: keying
aliases:
- keying
canonical_site: post
canonical_path: /article/keying/
status: published
diagram: /images/diagrams/zh/keying.svg
diagram_alt: 抠像：先抠边缘，再调色的结构示意图。
diagram_caption: 看“先看头发、手指、透明杯三类边缘”和“先先粗后细抠两遍，边缘加 1 到 2 像素羽化，再处理溢色”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
sources: [S106, S110, S111]
related: [post.sound.loudness, post.color.lut, shoot.camera.composition]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["generation"]
---
<p>别在 400% 下修观众看不到的瑕疵；成片尺寸才是判断标准。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="keying-core">
  <img src="/images/diagrams/zh/keying.svg" alt="抠像：先抠边缘，再调色的结构示意图。">
  <figcaption>看“先看头发、手指、透明杯三类边缘”和“先先粗后细抠两遍，边缘加 1 到 2 像素羽化，再处理溢色”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-keying-deep-check">
  <img src="/images/diagrams/zh/post-keying-check-zh.svg" width="1280" height="720" alt="抠像：先抠边缘，再调色 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>抠像先看边缘，再看颜色；边缘糊了，调色救不回来。</strong></p>

## 拍摄端先做对

<p>绿幕要均匀，人物离幕 1.5–2 米，别让影子投在幕上。先打背景光，再打人物；人物边缘加一点背光/轮廓光，把头发和肩膀从绿幕里分开。</p><p>快门不要太高，1/50 保留自然运动模糊；抠像很重的镜头可以升到 1/100 减少边缘拖尾，但运动模糊会变硬。先试一条再定，不要全片一个设置。</p>

## 抠像节点顺序

<ol><li>先做一级校正，把绿幕的亮度和色偏拉平；不要带着严重欠曝去抠。</li><li>Keyer 先粗后细：先出大块遮罩，再修边缘、头发、透明物。</li><li>边缘加 1–2 像素羽化，再做溢色抑制；最后加 light wrap，让背景光回到人物边缘。</li></ol><p>透明杯、纱、烟不要用同一个 keyer 硬抠；分图层，能留实拍就留实拍。</p>

## 拍摄记录

<p>绿幕镜头单独记：幕布型号、人物离幕距离、快门、ISO、边缘光位置、keyer 与羽化值。换幕布或换镜头后，先拍 10 秒测试再进正片。</p>

## 操作步骤

<ol><li>先看头发、手指、透明杯三类边缘。</li><li>先粗后细抠两遍，边缘加 1 到 2 像素羽化。</li><li>处理溢色，在成片尺寸看一遍，不在 400% 找瑕疵。</li></ol>

## 常见错误

<p>若「成片尺寸下，头发、手指、透明物边缘没有硬切、锯齿或黑边」没过关，别急着交付。先修正问题，再重做这一步；失败留到后期只会更贵。</p>

## 完整例子

<p>教学假设：10 秒绿幕人物回头。先看头发、手指、透明杯边缘；粗抠后细抠两遍，加 1 像素羽化；在成片尺寸回放，若发丝边缘有绿边，就处理溢色而不是继续加羽化。</p>

## 可复用产出

<a href="../../assets/templates/keying-record.zh.md" download>下载抠像：先抠边缘，再调色工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 成片尺寸下，头发、手指、透明物边缘没有硬切、锯齿或黑边。 | 通过/不通过，记日期 |
| 检查 2 | 人物运动时边缘跟得上，没有一帧跳、一帧黏。 | 通过/不通过，记日期 |
| 检查 3 | 脸和肩膀没有绿色反光；白衬衫领口不染绿。 | 通过/不通过，记日期 |
| 检查 4 | 记录 keyer、节点顺序、羽化值、溢色抑制强度；换镜头或换幕布后重做。 | 通过/不通过，记日期 |
| 检查 5 | 头发、手指和透明物边缘没有硬切或锯齿。 | 通过/不通过，记日期 |
| 检查 6 | 运动镜头里边缘跟得上，没有抖动或漂移。 | 通过/不通过，记日期 |
| 检查 7 | 成片尺寸下看不到绿色溢色或黑边。 | 通过/不通过，记日期 |

<figure class="article-photo" data-media-id="photo-post-cmx-img-9561" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-cmx-img-9561-400.webp 640w, /assets/media/derived/photo-post-cmx-img-9561-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-cmx-img-9561-800.webp" alt="抠像：先抠边缘，再调色 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="1024" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：抠像：先抠边缘，再调色。 <span class="media-credit">摄影：. Telecineguy at en.wikipedia · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-student-crew-sound-engineer-and-pole-picker" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-student-crew-sound-engineer-and-pole-picker-400.webp 640w, /assets/media/derived/photo-post-student-crew-sound-engineer-and-pole-picker-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-student-crew-sound-engineer-and-pole-picker-800.webp" alt="抠像：先抠边缘，再调色 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：抠像：先抠边缘，再调色。 <span class="media-credit">摄影：WANGYIFAN2024 · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S106] [No Film School：如何起步一家视频制作公司](https://nofilmschool.com/how-start-video-production-company)。参考资料核对日期：2026-12-16。用于核对后期协作与剪辑工作流文章；不替代现场测试，具体规格与条款以官网现行版本为准。
- [S110] [Sundance Institute：Artist Accelerator 艺术家扶持项目](https://www.sundance.org/artist-accelerator/)。参考资料核对日期：2026-12-16。用于核对 ACES 色彩流程与交付；不替代现场测试，具体规格与条款以官网现行版本为准。
- [S111] [Blackmagic Design：DaVinci Resolve 培训](https://www.blackmagicdesign.com/products/davinciresolve/training)。参考资料核对日期：2026-12-16。用于核对剪辑、调色与交付培训入口；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261210124331/https://www.blackmagicdesign.com/products/davinciresolve/training)

<!-- SOURCES_END -->
