---
id: animation.deep.deep-3d-light-material
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.deep.deep-3d-light-material
translation_status: source
title: 3D 灯光与材质：一次只改一个变量
summary: 灯光和材质互相伪装；先固定一个，再判断另一个，才不会越调越糊。
slug: deep-3d-light-material
aliases:
- deep-3d-light-material
canonical_site: animation
canonical_path: /article/deep-3d-light-material/
status: published
diagram: /images/diagrams/zh/deep-3d-light-material.svg
diagram_alt: '3D 灯光与材质：一次只改一个变量 决策图：从条件经三道门槛到同条件对照与验收。'
diagram_caption: '从左侧「三维灯光：三点与 HDRI」向右看：先用「关 HDRI 时，主光已经能把形体打出来」定输入，再用「补光和轮廓光各司其职，没有把主光打平」做动作，最后用「HDRI 只占 20% 到 30%，没有抢走主光」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN 编辑部
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [animation.deep.deep-animation-qc, animation.deep.deep-blockout-to-animatic, formats.brand.brand-film]
sources:
- S62
- S59
source_kind: sourced
---
<p>灯光和材质互相伪装；先固定一个，再判断另一个，才不会越调越糊。 本页把「三维灯光：三点与 HDRI」「材质：粗糙度与高光」「渲染：采样与噪点」接成一条可交付的工作链：先写条件，再按三道门槛做最小实验，最后用同一份记录表验收。</p>
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="deep-3d-light-material-core">
  <img src="/images/diagrams/zh/deep-3d-light-material.svg" width="1280" height="720" alt="3D 灯光与材质：一次只改一个变量 决策图：从条件经三道门槛到同条件对照与验收。">
  <figcaption>从左侧「三维灯光：三点与 HDRI」向右看：先用「关 HDRI 时，主光已经能把形体打出来」定输入，再用「补光和轮廓光各司其职，没有把主光打平」做动作，最后用「HDRI 只占 20% 到 30%，没有抢走主光」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="3d-pipeline-core">
  <img src="/images/diagrams/zh/3d-pipeline.svg" width="1280" height="720" alt="3D 灯光与材质：一次只改一个变量与3D 动画管线：从 blockout 到渲染的对照示意图。">
  <figcaption>对照<a href="https://animation.tvcn.org/article/3d-pipeline/">3D 动画管线：从 blockout 到渲染</a>：看“镜头依次通过 blockout、layout、资产与绑定、animation、灯光与渲染五道门”，再回本页核“灯光和材质互相伪装”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：在一次工作会话里把三点灯光、材质和渲染采样接成闭环，交出一张写有灯光强度、HDRI 占比与粗糙度数值的记录表。

结论：先关 HDRI 让主光单独把形体打出来；再用 0.2 与 0.8 两颗球确认粗糙度差别；最后把 HDRI 控制在 20% 到 30%，用 50% 低采样图定位噪点来源。哪一步看不到差别，就停在哪一步修。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 「三维灯光：三点与 HDRI」的输入 | 对应单页、素材清单与现场记录 | 别一上来就开 HDRI；环境光一盖，形体就看不清了 |
| 「材质：粗糙度与高光」的中间结果 | 对应单页、样片或工程文件 | 别用纹理掩盖材质；粗糙度不对，贴图再细也像纸 |
| 「渲染：采样与噪点」的交接判据 | 对应单页与第三次复核 | 别用总采样硬压噪点；找不到来源，时间全烧在渲染上 |
| 记录与回放 | 同一份记录表、同一组条件 | 只记结论不记条件，下一个人无法复做 |
| 时间与设备 | 通告单、设备清单或工程版本 | 同时改两处，结果无法归因 |

本页适合已经掌握三个单页、需要在限定时间内把它们接成可交付结果的创作者。它不替代系统训练，也不把某一种工具流程当成唯一答案。

## 怎么做

1. 关 HDRI，只留主光渲 1 张球测试图，记录 1 条明暗交界线。
2. HDRI 开到 20% 和 30% 各渲 1 张，确认主光方向和交界线位置不变。
3. 同一盏灯下渲粗糙度 0.2 与 0.8 共 2 颗球，说出高光大小差异。
4. 先删纹理只留纯材质判断，确认后再贴回 1 张纹理。
5. 渲 1 张 50% 低采样图，分别看灯光采样和材质采样，各调 1 次。
6. 把强度、HDRI 占比与粗糙度数值写进交接表，请对方复渲 1 张测试球。

## 完整例子

条件：TVCN 编写的演练，不是客户案例或实测。HDRI 取 20% 与 30% 两档，粗糙度取 0.2 与 0.8 两颗球，低采样图固定为 50%。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 关 HDRI 只留主光，渲 1 张球测试图 | 形体可读，1 条明暗交界线方向和位置清楚 |
| 2 | HDRI 开到 20% 与 30% 各渲 1 张对照 | 2 张图主光方向不变，交界线仍在同一侧 |
| 3 | 同灯下渲粗糙度 0.2 与 0.8 共 2 颗球 | 高光大小差异可当场说出，不是只换颜色 |
| 4 | 删纹理确认高光后贴回 1 张纹理 | 高光差别保留，纹理没有盖住材质问题 |
| 5 | 渲 1 张 50% 低采样图，灯光与材质采样各调 1 次 | 能指出噪点来自 1 项，总采样没有翻倍 |
| 6 | 强度、占比与粗糙度写进交接表，请对方复渲 1 张球 | 对方 1 次复现主光方向，不必猜 HDRI 是否开着 |

失败对照：第 2 步若 HDRI 开到 30% 后交界线被盖住，回到「先关 HDRI 打主光」这条判据，把占比压回 20% 再渲 1 张。不要用 1 张环境光很足的成图代替测试球，那样换人复渲时连主光方向都定位不到。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 20、30、0.2、0.8、50、1 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 一开 HDRI 就看不到主光的明暗交界线 | 先关 HDRI，只留主光渲染一张球形测试图 | 把 HDRI 降到 20% 再对比一次 | 主光单独时明暗交界线仍清楚；HDRI 加入后方向和位置不变 |
| 粗糙度只靠换贴图表达，三颗球高光一样大 | 固定贴图，把 0.2 与 0.8 两种粗糙度并排渲染 | 先删纹理，只留纯材质球判断 | 同一盏灯下两颗球的高光大小能当场说出差异 |
| 噪点靠拉高总采样硬压，渲染时间翻倍 | 做 50% 低采样测试，分别看灯光采样与材质采样 | 只改材质采样，保持灯光采样不动 | 低采样图上能指出噪点来自灯还是材质，而不是一片均匀颗粒 |
| 别人用同一工程渲出不同的形体感 | 把灯光强度、HDRI 占比与粗糙度数值写进交接表 | 让对方先渲一张关 HDRI 的测试球 | 对方能复现主光方向，且不必猜 HDRI 是否开着 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 形体和气氛都糊成一层环境光 | HDRI 先于主光定下来，主光没有形体任务 | 关 HDRI 重打主光，再把 HDRI 控制在 20%–30% |
| 纹理越细越像纸，材质没变 | 用贴图代替粗糙度判断 | 先删纹理，用 0.2 与 0.8 两颗球确认高光差别后再贴回 |
| 总采样翻倍但噪点仍集中在暗部 | 没分清是灯光采样还是材质采样在响 | 单独调整对应采样，再用 50% 低采样图复核 |
| 同一工程换人渲染后主光方向变了 | 交接表只写最终图，没记 HDRI 占比与灯光参数 | 补写强度、占比和粗糙度数值，先复渲测试球 |

## 验收清单

- [ ] 关 HDRI 后主光能打出形体，1 条明暗交界线清楚
- [ ] 20% 与 30% 两档 HDRI 各 1 张图，主光方向不变
- [ ] 0.2 与 0.8 共 2 颗球高光差异可复述
- [ ] 先删纹理判断材质，再贴回 1 张纹理，高光差别保留
- [ ] 50% 低采样图能定位噪点来源，灯光与材质采样各调 1 次
- [ ] 强度、占比与粗糙度数值进交接表，对方 1 次复渲测试球；失败版本与原因各有存档。

## 可复用产出

<a href="../../assets/templates/deep-3d-light-material-record.zh.md" download>下载三维灯光与材质记录模板（Markdown）</a> 模板包含本页专属字段：关 HDRI 的 1 张测试球、20% 与 30% 两档对照、粗糙度 0.2 与 0.8 两颗球、50% 低采样定位、灯光与材质采样各 1 次调整、强度与占比数值。每份只记录可观察事实，不用「像纸」「不对」这类无法复核的结论。

## 边界

- 本页为 TVCN 编写的复合演练，不含具名客户、实测样本或成功率；所有结果都是判据，不是测量数据。
- 来源只支撑术语与通用规则，不验证本页的条件组合、时间数值与验收门槛。
- 设备版本、地区规则和团队习惯会改变动作选择；最终以目标项目上的回放和交付标准验收。



<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-30" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-30-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-30-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-30-800.webp" alt="3D 灯光与材质：一次只改一个变量 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：3D 灯光与材质：一次只改一个变量。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-31" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-31-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-31-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-31-800.webp" alt="3D 灯光与材质：一次只改一个变量 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：3D 灯光与材质：一次只改一个变量。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [场景序列：三场戏推一个变化](https://story.tvcn.org/article/scene-sequence/)，下游读 [二级校正：只改一块颜色](https://post.tvcn.org/article/secondary-correction/)，横向读 [2D/3D 合成：深度、边缘与运动](https://animation.tvcn.org/article/deep-compositing-2d3d/)。

## 参考与延伸阅读

- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「问题」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「判断」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->
