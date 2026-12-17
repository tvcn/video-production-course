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
---
<p>二维的空间不是画出来的，是分层、速度差和遮挡一起算出来的。 本页把「二维运镜：pan 与 multiplane」「二维合成：背景、前景、光」「Layout：镜头与资产交接」接成一条可交付的工作链：先写条件，再按三道门槛做最小实验，最后用同一份记录表验收。</p>
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="deep-2d-layer-depth-core">
  <img src="/images/diagrams/zh/deep-2d-layer-depth.svg" width="1280" height="720" alt="二维分层景深：从分层到成片 决策图：从条件经三道门槛到同条件对照与验收。">
  <figcaption>从左侧「二维运镜：pan 与 multiplane」向右看：先用「远、中、近三层速度不同，比例接近 1:2:4」定输入，再用「人物层和背景层分开，没有跟着背景一起滑」做动作，最后用「pan 一遍能看出前景快、远景慢的空间感」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="2d-animation-core">
  <img src="/images/diagrams/zh/2d-animation.svg" width="1280" height="720" alt="二维分层景深：从分层到成片与2D 动画：关键帧、Breakdown、循环的对照示意图。">
  <figcaption>对照<a href="https://animation.tvcn.org/article/2d-animation/">2D 动画：关键帧、Breakdown、循环</a>：看“五个关键姿势先说明起点、预备、接触、跟随和结束”，再回本页核“二维的空间不是画出来的，是分层、速度差和遮挡一起算出来的”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：在一次工作会话里把分层、pan 和 layout 交接接成闭环，交出一张写有层名、位移数值和机位截图的记录表。

结论：远、中、近三层按 1:2:4 设位移；背景、角色、前景、光效四层分开，影子单独成层；把机位截图和 pan 范围写进交接表再开动画。任何一处对不上，就回到那一层修，不要用一句「有景深」带过。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 「二维运镜：pan 与 multiplane」的输入 | 对应单页、素材清单与现场记录 | 别把整张图一起平移；所有层同速，空间就扁了 |
| 「二维合成：背景、前景、光」的中间结果 | 对应单页、样片或工程文件 | 别把所有东西画在一层；改一笔就要重画全图 |
| 「Layout：镜头与资产交接」的交接判据 | 对应单页与第三次复核 | 别在 layout 里留活机位；动画一开做，改机位就是返工 |
| 记录与回放 | 同一份记录表、同一组条件 | 只记结论不记条件，下一个人无法复做 |
| 时间与设备 | 通告单、设备清单或工程版本 | 同时改两处，结果无法归因 |

本页适合已经掌握三个单页、需要在限定时间内把它们接成可交付结果的创作者。它不替代系统训练，也不把某一种工具流程当成唯一答案。

## 怎么做

1. 用三行表写下素材、环境与验收判据，第一行写入远、中、近三层 1:2:4 的位移比例。
2. 给三层分别设位移，跑 10 秒 pan，在同一帧量前景与远景各走了多少。
3. 拆出背景、角色、前景、光效四层，隐藏角色层看背景是否仍是完整画面。
4. 把影子移到独立层，让角色平移 1 个身位，检查原位置是否残留影子。
5. 锁定机位截图与 pan 范围，写进 layout 交接表。
6. 请接手人按记录复做 10 分钟，他能照抄层名与位移数值才算完成。

## 完整例子

条件：TVCN 编写的演练，不是客户案例或实测。三层位移按 1:2:4，做 10 秒 pan，留 1 张失败版截图和 2 张机位对照图。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 远、中、近三层按 1:2:4 设位移，跑 10 秒 pan | 三层速度不同，前景位移是远景的 4 倍 |
| 2 | 前景越过 1 个角色身位时截 1 帧，量远景位移 | 远景位移不到前景的 1/2，3 条速度曲线不重合 |
| 3 | 拆背景、角色、前景、光效 4 层，隐藏角色层 1 次 | 背景仍是完整画面，背景像素没有跟着角色滑 |
| 4 | 影子单独成层，角色平移 1 个身位取 2 帧 | 原位置 0 处残影，光效层 0 次重画 |
| 5 | 锁定机位截图与 pan 范围，请接手人按记录复做 10 分钟 | 工程机位参数与 2 张截图一致，层名和 3 个位移数值可照抄 |

失败对照：第 2 步若三层共用 1 个位移值，前景与远景边缘同步移动，回到 1:2:4 重设三层位移再 pan 一遍。不要把整张图一起平移，那样 10 秒素材看着像一张贴图，交接时说不出哪一层先动。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、2、4、10、1、2 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 整张图一起 pan，前景与远景边缘同步移动 | 只给远、中、近三层分别设位移，先按 1:2:4 试一版 | 关掉中景，只留前后两层看是否还有视差 | 同一帧里前景越过一个角色身位时，远景位移不到它的一半 |
| 角色动作改一次，背景和光效要跟着重画 | 拆出角色、背景、前景、光效四层，影子单独放一层 | 只留角色层做 10 秒 pan，确认背景像素未被改动 | 隐藏角色层后背景仍是完整画面；移动角色只改角色层 |
| layout 机位还标着「可调」，动画做到一半要换构图 | 把机位截图和 pan 范围写进交接表再开动画 | 退回 blockout 的固定机位，只改层次不改镜头 | 动画工程里的机位参数与交接截图一致 |
| 接手的人打开工程后要靠口头说明才知道哪层先动 | 在记录表附层名、位移数值和失败版截图 | 让对方只按文件名重排一次层次 | 对方不看说明就能指出哪一层先动、哪一层最后停 |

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

## 边界

- 本页为 TVCN 编写的复合演练，不含具名客户、实测样本或成功率；所有结果都是判据，不是测量数据。
- 来源只支撑术语与通用规则，不验证本页的条件组合、时间数值与验收门槛。
- 设备版本、地区规则和团队习惯会改变动作选择；最终以目标项目上的回放和交付标准验收。



<figure class="article-photo" data-media-id="photo-animation-3d-medical-animation-nose-top-section" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-3d-medical-animation-nose-top-section-400.webp 640w, /assets/media/derived/photo-animation-3d-medical-animation-nose-top-section-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-3d-medical-animation-nose-top-section-800.webp" alt="二维分层景深：从分层到成片 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：二维分层景深：从分层到成片。 <span class="media-credit">摄影：https://www.scientificanimations.com · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-3" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-3-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-3-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-3-800.webp" alt="二维分层景深：从分层到成片 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：二维分层景深：从分层到成片。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [改编：从真实事件到可拍剧本](https://story.tvcn.org/article/adaptation/)，下游读 [景深计算器：先定走位，再收光圈](https://tools.tvcn.org/article/dof-calculator/)，横向读 [2D/3D 合成：深度、边缘与运动](https://animation.tvcn.org/article/deep-compositing-2d3d/)。

## 参考与延伸阅读

- [S63] [Toon Boom：官方文档](https://docs.toonboom.com/) — 2026-11-26 访问。用于核对「问题」一节的术语/方法/规则（Toon Boom 官方文档，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · 无公开快照（2026-12-16 查询）
- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「判断」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「做法」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->
