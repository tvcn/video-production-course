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
content_type: practical-guide
formats: []
stages: ["editing"]
---
<p>色彩不是套 LUT；管理、一级校正和 LUT 的顺序错了，越调越脏。 本页把「色彩管理：把 LUT 放在正确的位置」「一级校正：曝光与白平衡」「LUT：起点不是终点」接成一条可交付的工作链：先写条件，再按三道门槛做最小实验，最后用同一份记录表验收。</p>
<!-- DIAGRAM_START -->

## 图解

<figure class="article-diagram" data-media-id="deep-color-pipeline-core">
  <img src="/images/diagrams/zh/deep-color-pipeline.svg" width="1280" height="720" alt="色彩管线：管理、一级、LUT 决策图：从条件经三道门槛到同条件对照与验收。">
  <figcaption>从左侧「色彩管理：把 LUT 放在正确的位置」向右看：先用「同场镜头的黑位和白位对齐，切点不跳」定输入，再用「肤色线落在同一区域，没有一条偏绿一条偏红」做动作，最后用「关掉风格 LUT 后，画面技术仍然成立」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-dialogue-edit-core">
  <img src="/images/diagrams/zh/deep-dialogue-edit.svg" width="1280" height="720" alt="色彩管线：管理、一级、LUT与对白剪辑：让停顿说话的对照示意图。">
  <figcaption>对照<a href="https://learn.tvcn.org/article/deep-dialogue-edit/">对白剪辑：让停顿说话</a>：看“对白剪辑的四拍 结构图：看各步之间的顺序与判断点 信息：这一句给了什么 反应：听的人怎么变 呼吸：停顿放在哪 重叠：谁抢谁的话”，再回本页核“色彩不是套 LUT”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>同场镜头的黑位白位对齐、切点不跳；逐机位做输入变换后肤色线落在同一区域；风格 LUT 放在独立节点，关掉它画面技术仍成立。哪一步不成立就停在哪一步修。</strong></p>
<p>在一次工作会话里把输入变换、一级校正和风格 LUT 接成闭环，交出一张写有节点名、工作空间和参考镜头的记录。</p>

## 适用范围与边界

<ul><li>多机位套同一胶片 LUT，A 机肤色偏绿、B 机高光发灰。</li><li>逐机位做输入变换，再统一工作空间；风格 LUT 只留一个。</li><li>别用 LUT 掩盖技术问题；它会把问题染得更好看</li></ul>

## 操作步骤

<ol><li>每场选 1 条参考镜头，对齐黑位与白位 2 个点。</li><li>逐机位设输入变换，统一到 1 个工作空间。</li><li>先对曝光再对白平衡，各调 1 次。</li><li>把风格 LUT 放到统一空间后的 1 个独立节点。</li><li>做有 LUT 和无 LUT 各 1 版，关掉后再看技术是否成立。</li><li>把输入变换、工作空间和节点名写进交接，请对方渲 1 帧无 LUT 对照。</li></ol>

## 完整例子

先说明：下面的“色彩管线：管理、一级、LUT”演练由编辑编写，仅用于练习判断顺序，不是客户案例或实测数据。每场 1 条参考镜头，黑位与白位 2 个点，A/B 两机位做 2 版对照，风格 LUT 留 1 个独立节点。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 每场选 1 条参考镜头，对齐黑位与白位 2 个点 | 同场 2 机位切点不跳，黑白位落在同 1 区间 |
| 2 | 逐机位设输入变换，统一到 1 个工作空间 | A/B 两机肤色线落在同 1 区域，没有偏绿或偏红 |
| 3 | 先对曝光再对白平衡，各调 1 次 | 参考镜头的波形 2 端不再顶到边界 |
| 4 | 风格 LUT 放在统一空间后的 1 个独立节点 | 该节点可一键旁通，前后技术参数 1 致 |
| 5 | 有 LUT 与无 LUT 各 1 版，关掉 LUT 再看 1 次 | 关 LUT 后画面仍通过 2 项技术检查 |
| 6 | 输入变换、工作空间与节点名进交接，请人渲 1 帧无 LUT 对照 | 对方按节点名找到唯一风格 LUT，颜色 1 致 |

失败对照：第 5 步若关 LUT 后曝光就错，说明用 LUT 代替了一级校正，回到先修曝光与白平衡再上风格。不要把风格节点放在一级校正之前，后续 2 次调色都会被染色。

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

<figure class="article-photo" data-media-id="photo-post-erupcja-cast-and-crew-at-the-2025-toronto-internatio" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-erupcja-cast-and-crew-at-the-2025-toronto-internatio-400.webp 640w, /assets/media/derived/photo-post-erupcja-cast-and-crew-at-the-2025-toronto-internatio-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-erupcja-cast-and-crew-at-the-2025-toronto-internatio-800.webp" alt="色彩管线：管理、一级、LUT 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="1035" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：色彩管线：管理、一级、LUT。 <span class="media-credit">摄影：Kevin Payravi · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-imaginated-memories-of-meeting-gatsby-after-colo" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-imaginated-memories-of-meeting-gatsby-after-colo-400.webp 640w, /assets/media/derived/photo-post-imaginated-memories-of-meeting-gatsby-after-colo-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-imaginated-memories-of-meeting-gatsby-after-colo-800.webp" alt="色彩管线：管理、一级、LUT 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="692" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：色彩管线：管理、一级、LUT。 <span class="media-credit">摄影：SavidgeMichael · CC BY 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S24] [No Film School：如何起步一家视频制作公司](https://nofilmschool.com/how-start-video-production-company) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（ACES 色彩规范，不是调色教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（BT.709 高清电视参数，不是现场曝光建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve：官方文档](https://www.blackmagicdesign.com/products/davinciresolve) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Resolve 官方产品/文档入口，不是第三方教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)

<!-- SOURCES_END -->
