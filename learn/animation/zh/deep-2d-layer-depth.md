---
id: animation.deep.deep-2d-layer-depth
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.deep.deep-2d-layer-depth
translation_status: source
title: 二维分层景深：从分层到成片
summary: 二维的空间不是画出来的，是分层、速度差和遮挡一起算出来的。
slug: deep-2d-layer-depth
aliases:
- deep-2d-layer-depth
canonical_site: animation
canonical_path: /article/deep-2d-layer-depth/
status: published
diagram: /images/diagrams/zh/deep-2d-layer-depth.svg
diagram_alt: '二维分层景深：从分层到成片 决策图：从条件经三道门槛到同条件对照与验收。'
diagram_caption: '从左侧「二维运镜：pan 与 multiplane」向右看：先用「远、中、近三层速度不同，比例接近 1:2:4」定输入，再用「人物层和背景层分开，没有跟着背景一起滑」做动作，最后用「pan 一遍能看出前景快、远景慢的空间感」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN 编辑部
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [animation.deep.deep-3d-light-material, animation.deep.deep-animation-qc, formats.brand.brand-film]
sources:
- S63
- S62
- S59
source_kind: sourced
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "generation"]
---
<p>二维的空间不是画出来的，是分层、速度差和遮挡一起算出来的。 本页把「二维运镜：pan 与 multiplane」「二维合成：背景、前景、光」「Layout：镜头与资产交接」接成一条可交付的工作链：先写条件，再按三道门槛做最小实验，最后用同一份记录表验收。</p>
<!-- DIAGRAM_START -->

## 图解

<figure class="article-diagram" data-media-id="deep-2d-layer-depth-core">
  <img src="/images/diagrams/zh/deep-2d-layer-depth.svg" width="1280" height="720" alt="二维分层景深：从分层到成片 决策图：从条件经三道门槛到同条件对照与验收。">
  <figcaption>从左侧「二维运镜：pan 与 multiplane」向右看：先用「远、中、近三层速度不同，比例接近 1:2:4」定输入，再用「人物层和背景层分开，没有跟着背景一起滑」做动作，最后用「pan 一遍能看出前景快、远景慢的空间感」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="2d-animation-core">
  <img src="/images/diagrams/zh/2d-animation.svg" width="1280" height="720" alt="二维分层景深：从分层到成片与2D 动画：关键帧、Breakdown、循环的对照示意图。">
  <figcaption>对照<a href="https://learn.tvcn.org/article/2d-animation/">2D 动画：关键帧、Breakdown、循环</a>：看“五个关键姿势先说明起点、预备、接触、跟随和结束”，再回本页核“二维的空间不是画出来的，是分层、速度差和遮挡一起算出来的”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>远、中、近三层按 1:2:4 设位移；背景、角色、前景、光效四层分开，影子单独成层；把机位截图和 pan 范围写进交接表再开动画。任何一处对不上，就回到那一层修，不要用一句「有景深」带过。</strong></p>
<p>在一次工作会话里把分层、pan 和 layout 交接接成闭环，交出一张写有层名、位移数值和机位截图的记录表。</p>

## 适用范围与边界

<ul><li>别把整张图一起平移；所有层同速，空间就扁了</li><li>别把所有东西画在一层；改一笔就要重画全图</li><li>别在 layout 里留活机位；动画一开做，改机位就是返工</li></ul>

## 操作步骤

<ol><li>用三行表写下素材、环境与验收判据，第一行写入远、中、近三层 1:2:4 的位移比例。</li><li>给三层分别设位移，跑 10 秒 pan，在同一帧量前景与远景各走了多少。</li><li>拆出背景、角色、前景、光效四层，隐藏角色层看背景是否仍是完整画面。</li><li>把影子移到独立层，让角色平移 1 个身位，检查原位置是否残留影子。</li><li>锁定机位截图与 pan 范围，写进 layout 交接表。</li><li>请接手人按记录复做 10 分钟，他能照抄层名与位移数值才算完成。</li></ol>

## 完整例子

演练场景（TVCN 自拟，用于练习“二维分层景深：从分层到成片”）：以下按本页步骤走一遍，不代表客户案例或实测成效。三层位移按 1:2:4，做 10 秒 pan，留 1 张失败版截图和 2 张机位对照图。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 远、中、近三层按 1:2:4 设位移，跑 10 秒 pan | 三层速度不同，前景位移是远景的 4 倍 |
| 2 | 前景越过 1 个角色身位时截 1 帧，量远景位移 | 远景位移不到前景的 1/2，3 条速度曲线不重合 |
| 3 | 拆背景、角色、前景、光效 4 层，隐藏角色层 1 次 | 背景仍是完整画面，背景像素没有跟着角色滑 |
| 4 | 影子单独成层，角色平移 1 个身位取 2 帧 | 原位置 0 处残影，光效层 0 次重画 |
| 5 | 锁定机位截图与 pan 范围，请接手人按记录复做 10 分钟 | 工程机位参数与 2 张截图一致，层名和 3 个位移数值可照抄 |

失败对照：第 2 步若三层共用 1 个位移值，前景与远景边缘同步移动，回到 1:2:4 重设三层位移再 pan 一遍。不要把整张图一起平移，那样 10 秒素材看着像一张贴图，交接时说不出哪一层先动。

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 画面像一张平移的贴图，没有前后关系 | 三层共用一个位移值，前景没有跑在远景前面 | 按 1:2:4 重设三层位移，再 pan 一遍 |
| 改一处动作就出现重画笔迹 | 影子或光效画死在角色层里 | 把影子和光效拆层，移动角色后检查背景像素是否不变 |
| 动画中途发现机位要改，整段要重排 | 交接时没有锁定机位截图与 pan 范围 | 先把机位参数写回 layout，再继续动画 |
| 接手者复现出的层次顺序与原版不同 | 记录只写最终效果，没留层名和位移数值 | 附上层次清单和失败版截图，按文件重排 |

## 验收清单

- [ ] 远、中、近三层速度不同，比例接近 1:2:4
- [ ] 同一帧前景越过 1 个角色身位时，远景位移不到一半
- [ ] 背景、角色、前景、光效 4 层分开，隐藏任 1 层能说出少了什么
- [ ] 影子在独立层，角色平移 1 个身位后原位置 0 处残影
- [ ] 机位截图与 pan 范围写进交接表，工程参数与截图一致
- [ ] 接手人复做 10 分钟后能照抄层名与 3 个位移数值；失败版截图与原因各有存档。

## 可复用产出

<a href="../../assets/templates/deep-2d-layer-depth-record.zh.md" download>下载二维分层景深记录模板（Markdown）</a> 模板包含本页专属字段：远/中/近 3 层位移值与 1:2:4 比例、1 帧前景越过 1 个身位时的远景位移、4 层清单与隐藏测试、影子独立层检查、机位截图与 pan 范围。每份只记录可观察事实，不用「自然」「不对」这类无法复核的结论。

<figure class="article-photo" data-media-id="photo-animation-3d-medical-animation-nose-top-section" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-3d-medical-animation-nose-top-section-400.webp 640w, /assets/media/derived/photo-animation-3d-medical-animation-nose-top-section-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-3d-medical-animation-nose-top-section-800.webp" alt="二维分层景深：从分层到成片 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：二维分层景深：从分层到成片。 <span class="media-credit">摄影：https://www.scientificanimations.com · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-3" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-3-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-3-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-3-800.webp" alt="二维分层景深：从分层到成片 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：二维分层景深：从分层到成片。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S63] [No Film School：如何起步一家视频制作公司](https://nofilmschool.com/how-start-video-production-company) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Toon Boom 官方文档，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
