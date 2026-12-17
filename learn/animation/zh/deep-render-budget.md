---
id: animation.deep.deep-render-budget
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.deep.deep-render-budget
translation_status: source
title: 渲染预算：先算，再渲
summary: 渲染时间不是最后才出现的问题；分辨率、采样、层数和返工次数要先算成预算。
slug: deep-render-budget
aliases:
- deep-render-budget
canonical_site: animation
canonical_path: /article/deep-render-budget/
status: published
diagram: /images/diagrams/zh/deep-render-budget.svg
diagram_alt: '渲染预算：先算，再渲 决策图：从条件经三道门槛到同条件对照与验收。'
diagram_caption: '从左侧「渲染：采样与噪点」向右看：先用「50% 低采样下能看出噪点集中在灯光还是材质」定输入，再用「灯光采样和材质采样分开调整过」做动作，最后用「最终噪点来自具体一项，不是靠无脑拉高总采样」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN 编辑部
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [animation.deep.deep-rig-handoff, animation.3d.layout, formats.deep.deep-brand-film]
sources:
- S62
- S59
source_kind: sourced
---
<p>渲染时间不是最后才出现的问题；分辨率、采样、层数和返工次数要先算成预算。 本页把「渲染：采样与噪点」「云渲染：成本与传输」「资产交接：命名、版本、缓存」接成一条可交付的工作链：先写条件，再按三道门槛做最小实验，最后用同一份记录表验收。</p>
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="deep-render-budget-core">
  <img src="/images/diagrams/zh/deep-render-budget.svg" width="1280" height="720" alt="渲染预算：先算，再渲 决策图：从条件经三道门槛到同条件对照与验收。">
  <figcaption>从左侧「渲染：采样与噪点」向右看：先用「50% 低采样下能看出噪点集中在灯光还是材质」定输入，再用「灯光采样和材质采样分开调整过」做动作，最后用「最终噪点来自具体一项，不是靠无脑拉高总采样」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-motion-graphics-core">
  <img src="/images/diagrams/zh/deep-motion-graphics.svg" width="1280" height="720" alt="渲染预算：先算，再渲与动效系统：从一条线到一套语法的对照示意图。">
  <figcaption>对照<a href="https://animation.tvcn.org/article/deep-motion-graphics/">动效系统：从一条线到一套语法</a>：看“动效语法的四层 结构图：看各步之间的顺序与判断点 层级：谁先出现 路径：从哪到哪 时间：多久、何时停 停顿：让观众读完”，再回本页核“渲染时间不是最后才出现的问题”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：在一次工作会话里把采样定位、云渲染账单和资产交接接成闭环，交出一张写有 50% 低采样结论、10 GB 上传实测和 100 帧成本对比的记录。

结论：先用 50% 低采样图指出噪点来自灯光还是材质；再实测上传 10 GB 与排队时间；最后把上传、排队、渲染三笔时间相加再和本地比。资产进共享路径并写清版本号，换人能按版本取到同一份。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 「渲染：采样与噪点」的输入 | 对应单页、素材清单与现场记录 | 别用总采样硬压噪点；找不到来源，时间全烧在渲染上 |
| 「云渲染：成本与传输」的中间结果 | 对应单页、样片或工程文件 | 别只看每帧单价；上传 10 GB 的时间可能比渲染还长 |
| 「资产交接：命名、版本、缓存」的交接判据 | 对应单页与第三次复核 | 别把资产放在个人桌面；下一个人找不到 |
| 记录与回放 | 同一份记录表、同一组条件 | 只记结论不记条件，下一个人无法复做 |
| 时间与设备 | 通告单、设备清单或工程版本 | 同时改两处，结果无法归因 |

本页适合已经掌握三个单页、需要在限定时间内把它们接成可交付结果的创作者。它不替代系统训练，也不把某一种工具流程当成唯一答案。

## 怎么做

1. 渲 1 张 50% 低采样图，分别看灯光和材质的噪点落点。
2. 只调材质采样 1 次，灯光采样不动，对比 2 张图。
3. 上传 10 GB 到云端，记下上传耗时和队列等待各 1 个数字。
4. 100 帧在本地与云端各跑 1 版，把上传、排队、渲染三笔时间相加。
5. 把工程、贴图和缓存移到共享路径，写清 1 个版本号。
6. 附采样参数与资产版本，请对方复渲 1 张 50% 图。

## 完整例子

条件：TVCN 编写的演练，不是客户案例或实测。低采样固定 50%，上传样本固定 10 GB，成本对比固定 100 帧，资产只留 1 个共享版本号。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 渲 1 张 50% 低采样图，分开看灯光与材质落点 | 能指认噪点来自 1 项，预算知道花在哪 |
| 2 | 只调材质采样 1 次，灯光采样不动，对比 2 张图 | 变化可归因到材质，总采样没有翻倍 |
| 3 | 上传 10 GB 到云端，记录上传与排队各 1 个数字 | 2 项时间都有实测值，不是估算 |
| 4 | 100 帧本地与云端各跑 1 版，三笔时间相加 | 云端总时间仍比本地短，或明确判定不划算 |
| 5 | 工程、贴图和缓存进共享路径，写 1 个版本号 | 对方按路径与版本打开同一版，0 次问文件名 |
| 6 | 附采样参数与资产版本，请对方复渲 1 张 50% 图 | 低采样结果与交接图指向 1 个来源 |

失败对照：第 4 步若云端每帧单价便宜，但 100 帧加上 10 GB 上传与排队后比本地多 10 分钟，回到「三笔账一起算」这条判据，按实测数字改写结论。不要把缓存留在个人桌面，换人打不开同一版本时，采样对照也无法复现。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 总采样翻倍仍压不住噪点 | 先跑 50% 低采样图，分别看灯光和材质落点 | 只调材质采样一版作对照 | 低采样图上能指认噪点来自哪一项，再决定预算花在哪 |
| 云端每帧单价便宜，交期却更晚 | 把上传 10 GB 的耗时和队列等待一起记进报价表 | 用同一工程在本地跑一遍作对照 | 上传、排队、渲染三笔时间相加后仍比本地短 |
| 资产在个人桌面，换人找不到缓存 | 把工程、贴图和缓存移到共享路径并写清版本 | 只给对方路径与命名规则，让他自己取一次 | 对方按路径能打开同一版本，不需要问文件名 |
| 同一工程换人渲染，噪点落点不同 | 交接表附上灯光/材质采样参数与资产版本 | 让对方先渲一张 50% 低采样图 | 低采样结果与交接图指向同一来源 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 总采样翻倍，噪点仍在暗部 | 没先定位来源就把预算全压在总采样上 | 用 50% 低采样图分开灯光与材质，只调对应项 |
| 云账单便宜但交期更晚 | 只看单价，没算上传与排队 | 记录上传 10 GB 和等待时间，重算三笔账 |
| 换人找不到缓存 | 资产留在个人桌面 | 移到共享路径，写清命名与版本 |
| 同一工程渲出不同噪点 | 采样参数和资产版本没进交接 | 附参数与版本，先复渲低采样图 |

## 验收清单

- [ ] 50% 低采样图能指出噪点来自灯光或材质 1 项
- [ ] 材质采样单独调 1 次，总采样未翻倍
- [ ] 10 GB 上传与排队各有 1 个实测时间
- [ ] 100 帧本地与云端各 1 版，三笔时间相加后结论明确
- [ ] 工程、贴图、缓存在共享路径，版本号 1 份，对方按版本打开
- [ ] 对方复渲 1 张 50% 图指向同一来源；失败版与原因各有存档。

## 可复用产出

<a href="../../assets/templates/deep-render-budget-record.zh.md" download>下载渲染预算记录模板（Markdown）</a> 模板包含本页专属字段：50% 低采样噪点落点、材质采样 1 次调整、10 GB 上传与排队实测、100 帧两版成本、三笔时间合计、共享路径与 1 个版本号。每份只记录可观察事实，不用「更便宜」这类没有数字支撑的结论。

## 边界

- 本页为 TVCN 编写的复合演练，不含具名客户、实测样本或成功率；所有结果都是判据，不是测量数据。
- 来源只支撑术语与通用规则，不验证本页的条件组合、时间数值与验收门槛。
- 设备版本、地区规则和团队习惯会改变动作选择；最终以目标项目上的回放和交付标准验收。



<figure class="article-photo" data-media-id="photo-animation-animafilm-studio-2020-2022" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-animafilm-studio-2020-2022-400.webp 640w, /assets/media/derived/photo-animation-animafilm-studio-2020-2022-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-animafilm-studio-2020-2022-800.webp" alt="渲染预算：先算，再渲 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="591" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：渲染预算：先算，再渲。 <span class="media-credit">摄影：Alisahib2001 · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-41" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-41-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-41-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-41-800.webp" alt="渲染预算：先算，再渲 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：渲染预算：先算，再渲。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [屏幕尺寸与观看距离：先算，再定景别](https://context.tvcn.org/article/screen-size/)，下游读 [直播编码：码率、推流、备份](https://shoot.tvcn.org/article/live-encoding/)，横向读 [循环动作：走、跑、呼吸的一次设计](https://animation.tvcn.org/article/deep-loop-cycle-design/)。

## 参考与延伸阅读

- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「问题」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「判断」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->
