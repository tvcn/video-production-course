---
id: post.deep.deep-color-pipeline
site: post
type: article
lang: zh
route_role: core
translation_key: post.deep.deep-color-pipeline
translation_status: source
title: 色彩管线：管理、一级、LUT
summary: 色彩不是套 LUT；管理、一级校正和 LUT 的顺序错了，越调越脏。
slug: deep-color-pipeline
aliases:
- deep-color-pipeline
canonical_site: post
canonical_path: /article/deep-color-pipeline/
status: published
diagram: /images/diagrams/zh/deep-color-pipeline.svg
diagram_alt: '色彩管线：管理、一级、LUT 决策图：从条件经三道门槛到同条件对照与验收。'
diagram_caption: '从左侧「色彩管理：把 LUT 放在正确的位置」向右看：先用「同场镜头的黑位和白位对齐，切点不跳」定输入，再用「肤色线落在同一区域，没有一条偏绿一条偏红」做动作，最后用「关掉风格 LUT 后，画面技术仍然成立」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN 编辑部
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [post.deep.deep-edit-rhythm, post.deep.deep-master-delivery, shoot.camera.axis-line]
sources:
- S24
- S25
- S30
source_kind: sourced
---
<p>色彩不是套 LUT；管理、一级校正和 LUT 的顺序错了，越调越脏。 本页把「色彩管理：把 LUT 放在正确的位置」「一级校正：曝光与白平衡」「LUT：起点不是终点」接成一条可交付的工作链：先写条件，再按三道门槛做最小实验，最后用同一份记录表验收。</p>
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="deep-color-pipeline-core">
  <img src="/images/diagrams/zh/deep-color-pipeline.svg" width="1280" height="720" alt="色彩管线：管理、一级、LUT 决策图：从条件经三道门槛到同条件对照与验收。">
  <figcaption>从左侧「色彩管理：把 LUT 放在正确的位置」向右看：先用「同场镜头的黑位和白位对齐，切点不跳」定输入，再用「肤色线落在同一区域，没有一条偏绿一条偏红」做动作，最后用「关掉风格 LUT 后，画面技术仍然成立」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-dialogue-edit-core">
  <img src="/images/diagrams/zh/deep-dialogue-edit.svg" width="1280" height="720" alt="色彩管线：管理、一级、LUT与对白剪辑：让停顿说话的对照示意图。">
  <figcaption>对照<a href="https://post.tvcn.org/article/deep-dialogue-edit/">对白剪辑：让停顿说话</a>：看“对白剪辑的四拍 结构图：看各步之间的顺序与判断点 信息：这一句给了什么 反应：听的人怎么变 呼吸：停顿放在哪 重叠：谁抢谁的话”，再回本页核“色彩不是套 LUT”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：在一次工作会话里把输入变换、一级校正和风格 LUT 接成闭环，交出一张写有节点名、工作空间和参考镜头的记录。

结论：同场镜头的黑位白位对齐、切点不跳；逐机位做输入变换后肤色线落在同一区域；风格 LUT 放在独立节点，关掉它画面技术仍成立。哪一步不成立就停在哪一步修。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 「色彩管理：把 LUT 放在正确的位置」的输入 | 对应单页、素材清单与现场记录 | 多机位套同一胶片 LUT，A 机肤色偏绿、B 机高光发灰。 |
| 「一级校正：曝光与白平衡」的中间结果 | 对应单页、样片或工程文件 | 逐机位做输入变换，再统一工作空间；风格 LUT 只留一个。 |
| 「LUT：起点不是终点」的交接判据 | 对应单页与第三次复核 | 别用 LUT 掩盖技术问题；它会把问题染得更好看 |
| 记录与回放 | 同一份记录表、同一组条件 | 只记结论不记条件，下一个人无法复做 |
| 时间与设备 | 通告单、设备清单或工程版本 | 同时改两处，结果无法归因 |

本页适合已经掌握三个单页、需要在限定时间内把它们接成可交付结果的创作者。它不替代系统训练，也不把某一种工具流程当成唯一答案。

## 怎么做

1. 每场选 1 条参考镜头，对齐黑位与白位 2 个点。
2. 逐机位设输入变换，统一到 1 个工作空间。
3. 先对曝光再对白平衡，各调 1 次。
4. 把风格 LUT 放到统一空间后的 1 个独立节点。
5. 做有 LUT 和无 LUT 各 1 版，关掉后再看技术是否成立。
6. 把输入变换、工作空间和节点名写进交接，请对方渲 1 帧无 LUT 对照。

## 完整例子

条件：TVCN 编写的演练，不是客户案例或实测。每场 1 条参考镜头，黑位与白位 2 个点，A/B 两机位做 2 版对照，风格 LUT 留 1 个独立节点。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 每场选 1 条参考镜头，对齐黑位与白位 2 个点 | 同场 2 机位切点不跳，黑白位落在同 1 区间 |
| 2 | 逐机位设输入变换，统一到 1 个工作空间 | A/B 两机肤色线落在同 1 区域，没有偏绿或偏红 |
| 3 | 先对曝光再对白平衡，各调 1 次 | 参考镜头的波形 2 端不再顶到边界 |
| 4 | 风格 LUT 放在统一空间后的 1 个独立节点 | 该节点可一键旁通，前后技术参数 1 致 |
| 5 | 有 LUT 与无 LUT 各 1 版，关掉 LUT 再看 1 次 | 关 LUT 后画面仍通过 2 项技术检查 |
| 6 | 输入变换、工作空间与节点名进交接，请人渲 1 帧无 LUT 对照 | 对方按节点名找到唯一风格 LUT，颜色 1 致 |

失败对照：第 5 步若关 LUT 后曝光就错，说明用 LUT 代替了一级校正，回到先修曝光与白平衡再上风格。不要把风格节点放在一级校正之前，后续 2 次调色都会被染色。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、2、2、1、1、1 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 多机位套同一胶片 LUT，A 机肤色偏绿、B 机高光发灰 | 逐机位做输入变换，再统一到同一工作空间 | 只拿 A 机做一版对照 | 同场切点黑位白位对齐，肤色线落在同一区域 |
| 用 LUT 修曝光，问题只是被染了一层颜色 | 先做曝光与白平衡，再上风格 LUT | 关掉 LUT 看技术是否成立 | 关 LUT 后画面仍能通过技术检查 |
| 风格 LUT 放错节点，后续调色全被染色 | 把 LUT 放在统一空间后的单独节点 | 同一镜头做有/无 LUT 两版 | 风格节点可一键旁通，前后技术一致 |
| 换人打开工程颜色不同 | 把输入变换、工作空间和 LUT 节点写进交接 | 让对方先渲一帧不带 LUT 的对照 | 按节点名能找到唯一风格 LUT |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 同一 LUT 下各机位肤色不一致 | 没做逐机位输入变换 | 逐机位设输入变换，再统一空间 |
| LUT 一关曝光就错 | 用 LUT 代替一级校正 | 先修曝光白平衡，再上风格 |
| 后续调色被染色 | LUT 节点位置错误 | 移到统一空间后的独立节点 |
| 换人颜色不同 | 色彩设置没进交接 | 附输入变换、工作空间与节点名 |

## 验收清单

- [ ] 同场镜头黑位与白位 2 个点对齐，切点不跳
- [ ] 逐机位输入变换后肤色线落在同 1 区域
- [ ] 先曝光后白平衡各调 1 次，波形 2 端不顶边界
- [ ] 风格 LUT 在 1 个独立节点，可一键旁通
- [ ] 有/无 LUT 各 1 版，关 LUT 后通过 2 项技术检查
- [ ] 输入变换、工作空间与节点名进交接；失败版与原因各有存档。

## 可复用产出

<a href="../../assets/templates/deep-color-pipeline-record.zh.md" download>下载色彩流程记录模板（Markdown）</a> 模板包含本页专属字段：每场 1 条参考镜头、黑位/白位 2 个点、逐机位输入变换、1 个工作空间、曝光与白平衡各 1 次、风格 LUT 独立节点与 2 版对照。每份只记录可观察事实，不用「电影感」这类无法复核的结论。

## 边界

- 本页为 TVCN 编写的复合演练，不含具名客户、实测样本或成功率；所有结果都是判据，不是测量数据。
- 来源只支撑术语与通用规则，不验证本页的条件组合、时间数值与验收门槛。
- 设备版本、地区规则和团队习惯会改变动作选择；最终以目标项目上的回放和交付标准验收。



<figure class="article-photo" data-media-id="photo-post-erupcja-cast-and-crew-at-the-2025-toronto-internatio" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-erupcja-cast-and-crew-at-the-2025-toronto-internatio-400.webp 640w, /assets/media/derived/photo-post-erupcja-cast-and-crew-at-the-2025-toronto-internatio-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-erupcja-cast-and-crew-at-the-2025-toronto-internatio-800.webp" alt="色彩管线：管理、一级、LUT 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="1035" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：色彩管线：管理、一级、LUT。 <span class="media-credit">摄影：Kevin Payravi · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-imaginated-memories-of-meeting-gatsby-after-colo" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-imaginated-memories-of-meeting-gatsby-after-colo-400.webp 640w, /assets/media/derived/photo-post-imaginated-memories-of-meeting-gatsby-after-colo-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-imaginated-memories-of-meeting-gatsby-after-colo-800.webp" alt="色彩管线：管理、一级、LUT 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="692" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：色彩管线：管理、一级、LUT。 <span class="media-credit">摄影：SavidgeMichael · CC BY 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [覆盖与分镜：从 Shot Sheet 到 Animatic](https://story.tvcn.org/article/deep-coverage-board/)，下游读 [3D 动画管线：从 blockout 到渲染](https://animation.tvcn.org/article/3d-pipeline/)，横向读 [色彩管理：把 LUT 放在正确的位置](https://post.tvcn.org/article/color-management/)。

## 参考与延伸阅读

- [S24] [ACESCentral：ACES 色彩规范](https://acescentral.com/) — 2026-11-26 访问。用于核对「问题」一节的术语/方法/规则（ACES 色彩规范，不是调色教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210132759/https://acescentral.com/)
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — 2026-11-26 访问。用于核对「判断」一节的术语/方法/规则（BT.709 高清电视参数，不是现场曝光建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve：官方文档](https://www.blackmagicdesign.com/products/davinciresolve) — 2026-11-26 访问。用于核对「做法」一节的术语/方法/规则（Resolve 官方产品/文档入口，不是第三方教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)
<!-- SOURCES_END -->
