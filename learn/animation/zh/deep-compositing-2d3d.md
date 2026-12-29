---
id: animation.deep.deep-compositing-2d3d
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.deep.deep-compositing-2d3d
translation_status: source
title: 2D/3D 合成：深度、边缘与运动
summary: 合成不是把两层叠在一起，而是让深度、边缘和运动方向同时说同一种空间。
slug: deep-compositing-2d3d
aliases:
- deep-compositing-2d3d
canonical_site: animation
canonical_path: /article/deep-compositing-2d3d/
status: published
diagram: /images/diagrams/zh/deep-compositing-2d3d.svg
diagram_alt: '2D/3D 合成：深度、边缘与运动 决策图：从条件经三道门槛到同条件对照与验收。'
diagram_caption: '从左侧「二维合成：背景、前景、光」向右看：先用「背景、角色、前景、光效四层分开，文件结构清楚」定输入，再用「影子在独立层，没有画死在角色身上」做动作，最后用「改角色动作时只动角色层，背景和光效不用重画」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN 编辑部
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [animation.deep.deep-loop-cycle-design, animation.deep.deep-render-budget, formats.brand.brand-film]
sources:
- S63
- S62
- S59
source_kind: sourced
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "generation"]
---
<p>合成不是把两层叠在一起，而是让深度、边缘和运动方向同时说同一种空间。 本页把「二维合成：背景、前景、光」「渲染：采样与噪点」「图形转场：形状接形状」接成一条可交付的工作链：先写条件，再按三道门槛做最小实验，最后用同一份记录表验收。</p>
<!-- DIAGRAM_START -->

## 图解

<figure class="article-diagram" data-media-id="deep-compositing-2d3d-core">
  <img src="/images/diagrams/zh/deep-compositing-2d3d.svg" width="1280" height="720" alt="2D/3D 合成：深度、边缘与运动 决策图：从条件经三道门槛到同条件对照与验收。">
  <figcaption>从左侧「二维合成：背景、前景、光」向右看：先用「背景、角色、前景、光效四层分开，文件结构清楚」定输入，再用「影子在独立层，没有画死在角色身上」做动作，最后用「改角色动作时只动角色层，背景和光效不用重画」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-motion-graphics-core">
  <img src="/images/diagrams/zh/deep-motion-graphics.svg" width="1280" height="720" alt="2D/3D 合成：深度、边缘与运动与动效系统：从一条线到一套语法的对照示意图。">
  <figcaption>对照<a href="https://learn.tvcn.org/article/deep-motion-graphics/">动效系统：从一条线到一套语法</a>：看“动效语法的四层 结构图：看各步之间的顺序与判断点 层级：谁先出现 路径：从哪到哪 时间：多久、何时停 停顿：让观众读完”，再回本页核“合成不是把两层叠在一起，而是让深度、边缘和运动方向同时说同一种空间”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>背景、角色、前景、光效四层分开；影子单独成层，角色动 1 次背景不用重画；用 50% 低采样图定位噪点，去掉白闪后转场两边形状仍能对齐。每一条都要能指到具体文件或帧。</strong></p>
<p>在一次工作会话里把分层合成、采样定位与形状转场接成闭环，交出一张写有四层清单、采样结论和转场边界的记录。</p>

## 适用范围与边界

<ul><li>别把所有东西画在一层；改一笔就要重画全图</li><li>别用总采样硬压噪点；找不到来源，时间全烧在渲染上</li><li>别用白闪和推拉当万能转场；形状接不上，观众就断片</li></ul>

## 操作步骤

<ol><li>拆背景、角色、前景、光效 4 层，逐层隐藏 1 次，说出少了什么。</li><li>影子单独成层，角色平移 1 个身位取 2 帧，检查原位置残影。</li><li>渲 1 张 50% 低采样图，分别看灯光与材质落点。</li><li>只调材质采样 1 次，总采样保持不变，对比 2 张图。</li><li>前后镜头各取 1 个可对齐形状，去掉白闪检查 1 条边。</li><li>附层名、采样参数与失败版截图，请接手人按文件重排 1 遍。</li></ol>

## 完整例子

这一段是围绕“2D/3D 合成：深度、边缘与运动”的模拟练习，条件为课堂假设，不代表真实委托、实测结果或成功率。四层各隐藏 1 次，低采样固定 50%，转场去掉白闪后检查 1 条边。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 拆背景、角色、前景、光效 4 层，逐层隐藏 1 次 | 4 层各说出少了什么，整张画面没有消失 |
| 2 | 影子单独成层，角色平移 1 个身位取 2 帧 | 原位置 0 处残留影子，光效层 0 次重画 |
| 3 | 渲 1 张 50% 低采样图，分开看灯光与材质落点 | 能指出噪点落在 1 项，不是一片均匀颗粒 |
| 4 | 只调材质采样 1 次，总采样不变，对比 2 张图 | 噪点变化可归因到材质，不再靠翻倍总采样 |
| 5 | 前后镜头各取 1 个形状，去掉白闪检查 1 条边 | 哪条边接哪条边可说出，转场不靠闪光掩盖 |
| 6 | 附层名、采样参数和失败版截图，请人按文件重排 1 遍 | 对方不看说明能指出哪层先动、哪层最后停 |

失败对照：第 2 步若只剩 3 层、影子画死在角色层，角色平移后原位置留残影，先把影子拆到独立层再平移 1 个身位重测。不要用白闪遮住形状接不上的转场，去掉闪光后 1 条边对不上就说明转场没做完。

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 改一次角色动作，背景和光效都要重画 | 层次合并，光效和影子没有独立层 | 拆出光效、影子层后重做该动作 |
| 角色移动后在原位置留下影子 | 影子烘焙在角色层里 | 把影子移到独立层，重测位移 |
| 总采样翻倍，噪点仍集中在暗部 | 没分开灯光与材质采样 | 用 50% 低采样图定位来源，只调对应项 |
| 白闪一去掉，转场两边形状对不上 | 转场靠闪光掩盖形状断裂 | 选一对可对齐的边界重做转场，再验一次 |

## 验收清单

- [ ] 背景、角色、前景、光效 4 层分开，隐藏任 1 层能说出少了什么
- [ ] 影子在独立层，角色平移 1 个身位后原位置 0 处残影
- [ ] 50% 低采样图能指出噪点落在 1 项
- [ ] 只调材质采样 1 次，总采样不变，2 张图差异可归因
- [ ] 去掉白闪后转场两边 1 条边仍能对齐
- [ ] 层名、采样参数与失败版截图齐全，接手人按文件重排 1 遍；失败原因可追溯。

## 可复用产出

<a href="../../assets/templates/deep-compositing-2d3d-record.zh.md" download>下载 2D/3D 合成记录模板（Markdown）</a> 模板包含本页专属字段：4 层清单与逐层隐藏结果、影子独立层与 1 个身位平移测试、50% 低采样落点、材质采样 1 次调整、转场 1 条对齐边、失败版截图。每份只记录可观察事实，不用「自然」「不对」这类无法复核的结论。

<figure class="article-photo" data-media-id="photo-animation-production-costs-and-revenues-of-walt-disney-studios" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-production-costs-and-revenues-of-walt-disney-studios-400.webp 640w, /assets/media/derived/photo-animation-production-costs-and-revenues-of-walt-disney-studios-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-production-costs-and-revenues-of-walt-disney-studios-800.webp" alt="2D/3D 合成：深度、边缘与运动 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="1034" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：2D/3D 合成：深度、边缘与运动。 <span class="media-credit">摄影：Myzers00 · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-38" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-38-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-38-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-38-800.webp" alt="2D/3D 合成：深度、边缘与运动 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：2D/3D 合成：深度、边缘与运动。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S63] [No Film School：如何起步一家视频制作公司](https://nofilmschool.com/how-start-video-production-company) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Toon Boom 官方文档，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
