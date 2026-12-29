---
id: animation.deep.deep-loop-cycle-design
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.deep.deep-loop-cycle-design
translation_status: source
title: 循环动作：走、跑、呼吸的一次设计
summary: 循环不是把首尾接上，而是让重心、接触和节奏在同一拍里闭合。
slug: deep-loop-cycle-design
aliases:
- deep-loop-cycle-design
canonical_site: animation
canonical_path: /article/deep-loop-cycle-design/
status: published
diagram: /images/diagrams/zh/deep-loop-cycle-design.svg
diagram_alt: '循环动作：走、跑、呼吸的一次设计 决策图：从条件经三道门槛到同条件对照与验收。'
diagram_caption: '从左侧「循环动作：首尾怎么接」向右看：先用「首帧和尾帧是同一姿势，位置和形状一致」定输入，再用「中间 8 到 12 帧，节奏均匀」做动作，最后用「循环播放十圈，接缝处没有跳一下或黏一下」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN 编辑部
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [animation.deep.deep-render-budget, animation.deep.deep-rig-handoff, formats.brand.brand-film]
sources:
- S62
- S63
- S59
source_kind: sourced
content_type: practical-guide
formats: ["animation-comic", "motion-graphics-loop"]
stages: ["storyboard", "generation"]
---
<p>循环不是把首尾接上，而是让重心、接触和节奏在同一拍里闭合。 本页把「循环动作：首尾怎么接」「跑步循环：脚与重心」「十二原则：别一次全用」接成一条可交付的工作链：先写条件，再按三道门槛做最小实验，最后用同一份记录表验收。</p>
<!-- DIAGRAM_START -->

## 图解

<figure class="article-diagram" data-media-id="deep-loop-cycle-design-core">
  <img src="/images/diagrams/zh/deep-loop-cycle-design.svg" width="1280" height="720" alt="循环动作：走、跑、呼吸的一次设计 决策图：从条件经三道门槛到同条件对照与验收。">
  <figcaption>从左侧「循环动作：首尾怎么接」向右看：先用「首帧和尾帧是同一姿势，位置和形状一致」定输入，再用「中间 8 到 12 帧，节奏均匀」做动作，最后用「循环播放十圈，接缝处没有跳一下或黏一下」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="animation-walk-core">
  <img src="/images/diagrams/zh/animation-walk.svg" width="1280" height="720" alt="循环动作：走、跑、呼吸的一次设计与走路循环：脚落地那一下的对照示意图。">
  <figcaption>对照<a href="https://learn.tvcn.org/article/animation-walk/">走路循环：脚落地那一下</a>：看“接触、下沉、经过、上升四组姿势构成半步，左右重复。支撑脚着地后保持世界坐标，重心下降再上升”，再回本页核“循环不是把首尾接上，而是让重心、接触和节奏在同一拍里闭合”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>首帧和尾帧是同一姿势，位置与形状一致；中间 8 到 12 帧节奏均匀；循环 10 圈接缝不跳也不黏。接触脚先锁，重心后调；一轮只加 1 条原则。</strong></p>
<p>在一次工作会话里把首尾帧、跑步接触和动画原则接成闭环，交出一张写有首末帧截图、帧数和接触帧表的记录。</p>

## 适用范围与边界

<ul><li>别让首尾差一帧；循环一多，抖动会越来越明显</li><li>别先修手臂；脚一滑，手臂再顺也像飘</li><li>别一次套十二原则；动作会变成抽筋</li></ul>

## 操作步骤

<ol><li>把首帧和尾帧叠图，只改到轮廓重合，截 1 张对照图。</li><li>中间填 8 帧和 12 帧各 1 版，量相邻帧间距是否均匀。</li><li>固定接触脚的 2 帧坐标，再调重心起伏，幅度不超过 1 个头。</li><li>循环播放 10 圈，在接缝处停 1 帧检查是否多帧或停顿。</li><li>本轮只加挤压拉伸 1 条原则，撤掉其余作对照。</li><li>交首末帧截图、8 到 12 帧帧数与接触帧表，请人重排 1 遍。</li></ol>

## 完整例子

下面用“循环动作：走、跑、呼吸的一次设计”走一遍编辑演练：场景为 TVCN 自拟，不是客户委托，也不是实测数据。首末帧叠图 1 张，中间填 8 帧与 12 帧各 1 版，循环 10 圈检查接缝。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 首帧与尾帧叠图，对齐 1 个轮廓 | 2 帧轮廓重合，位置与形状一致 |
| 2 | 中间填 8 帧和 12 帧各 1 版，量相邻帧距 | 2 版帧距均匀，接缝未多出 1 帧 |
| 3 | 锁接触脚 2 帧坐标，调重心起伏 | 支撑脚坐标 0 漂移，重心上下不超过 1 个头 |
| 4 | 循环播放 10 圈，接缝停 1 帧逐圈看 | 10 圈没有跳一下或黏一下 |
| 5 | 本轮只加挤压拉伸 1 条原则，撤掉其余对照 | 能说出这 1 条带来的具体变化，动作不像抽筋 |
| 6 | 附首末帧截图、帧数与接触帧表，请人重排 1 遍 | 对方按表重排后 10 圈节奏一致 |

失败对照：第 4 步若 10 圈里有 1 圈接缝跳帧，回到首末帧叠图，重画差的那 1 帧再播 10 圈。不要把脚在地面滑的问题当成手臂不顺，接触脚没有锁定前，补再多次间帧也像飘。

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 循环每圈接缝跳一下 | 首尾帧不是同一姿势，差一帧或多一帧 | 重画首帧与尾帧，叠图对齐 |
| 脚在地面滑，手臂再顺也像飘 | 接触脚没有锁定，重心先动 | 固定落脚帧后再调重心 |
| 动作像抽筋 | 一轮里同时套了多条原则 | 一次只加一条，回放对比 |
| 接手者十圈播放节奏不同 | 只留成片，没留帧数与接触帧表 | 附上首尾帧截图、帧数和接触帧表 |

## 验收清单

- [ ] 首帧和尾帧是同一姿势，2 帧轮廓重合
- [ ] 中间 8 到 12 帧各 1 版，帧距均匀，接缝未多出 1 帧
- [ ] 接触脚 2 帧坐标锁定，重心起伏不超过 1 个头
- [ ] 循环 10 圈接缝不跳不黏，4 个关键姿势可指认
- [ ] 本轮只加 1 条原则，能说出具体变化
- [ ] 首末帧截图、帧数与接触帧表齐全，对方重排 1 遍节奏一致；失败版与原因各有存档。

## 可复用产出

<a href="../../assets/templates/deep-loop-cycle-design-record.zh.md" download>下载循环动作设计记录模板（Markdown）</a> 模板包含本页专属字段：首末帧叠图 1 张、8 帧与 12 帧两版帧距、接触脚 2 帧坐标、重心幅度 1 个头、10 圈接缝记录、本轮 1 条原则。每份只记录可观察事实，不用「顺」「不对」这类无法复核的结论。

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-25" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-25-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-25-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-25-800.webp" alt="循环动作：走、跑、呼吸的一次设计 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：循环动作：走、跑、呼吸的一次设计。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-39" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-39-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-39-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-39-800.webp" alt="循环动作：走、跑、呼吸的一次设计 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：循环动作：走、跑、呼吸的一次设计。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S63] [No Film School：如何起步一家视频制作公司](https://nofilmschool.com/how-start-video-production-company) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Toon Boom 官方文档，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
