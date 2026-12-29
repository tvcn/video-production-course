---
id: animation.deep.deep-rig-handoff
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.deep.deep-rig-handoff
translation_status: source
title: 绑定交接：把“能拉”做成“能交”
summary: 绑定交付不是骨骼能动能拉，而是极限姿势、命名和权重都能被下一位接住。
slug: deep-rig-handoff
aliases:
- deep-rig-handoff
canonical_site: animation
canonical_path: /article/deep-rig-handoff/
status: published
diagram: /images/diagrams/zh/deep-rig-handoff.svg
diagram_alt: '绑定交接：把“能拉”做成“能交” 决策图：从条件经三道门槛到同条件对照与验收。'
diagram_caption: '从左侧「绑定：让关节能转」向右看：先用「肩、肘、膝三个关节都能转到极限，网格没有塌陷」定输入，再用「塌陷处先调权重，不是靠加骨骼盖住」做动作，最后用「十帧旋转回放，皮肤没有突然的撕裂或夹面」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN 编辑部
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [animation.3d.layout, animation.3d.lighting-3d, formats.deep.deep-brand-film]
sources:
- S62
- S59
source_kind: sourced
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "generation"]
---
<p>绑定交付不是骨骼能动能拉，而是极限姿势、命名和权重都能被下一位接住。 本页把「绑定：让关节能转」「人偶骨架：能站住才能演」「资产交接：命名、版本、缓存」接成一条可交付的工作链：先写条件，再按三道门槛做最小实验，最后用同一份记录表验收。</p>
<!-- DIAGRAM_START -->

## 图解

<figure class="article-diagram" data-media-id="deep-rig-handoff-core">
  <img src="/images/diagrams/zh/deep-rig-handoff.svg" width="1280" height="720" alt="绑定交接：把“能拉”做成“能交” 决策图：从条件经三道门槛到同条件对照与验收。">
  <figcaption>从左侧「绑定：让关节能转」向右看：先用「肩、肘、膝三个关节都能转到极限，网格没有塌陷」定输入，再用「塌陷处先调权重，不是靠加骨骼盖住」做动作，最后用「十帧旋转回放，皮肤没有突然的撕裂或夹面」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-animation-qc-core">
  <img src="/images/diagrams/zh/deep-animation-qc.svg" width="1280" height="720" alt="绑定交接：把“能拉”做成“能交”与动画 QC：从镜头到资产的对照示意图。">
  <figcaption>对照<a href="https://learn.tvcn.org/article/deep-animation-qc/">动画 QC：从镜头到资产</a>：看“先锁定版本、帧规格、色彩和依赖，再依次检查资产与绑定、镜头与运动、渲染与合成，最后写交付记录”，再回本页核“绑定交付不是骨骼能动能拉，而是极限姿势、命名和权重都能被下一位接住”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>肩、肘、膝 3 个关节能转到极限且网格不塌陷；塌陷先调权重，不加骨骼遮住；10 帧旋转回放皮肤不撕裂。交付时骨架截图、权重版本号和 10 帧测试必须一起给出。</strong></p>
<p>在一次工作会话里把关节绑定、静态站姿和资产版本接成闭环，交出一张写有肩肘膝极限帧、权重版本和 10 帧测试的记录。</p>

## 适用范围与边界

<ul><li>别用加骨骼解决塌陷；权重没调对，骨头越多越乱</li><li>别让骨架软；拍十帧就会塌</li><li>别把资产放在个人桌面；下一个人找不到</li></ul>

## 操作步骤

<ol><li>肩、肘、膝 3 个关节各转到极限，各截 1 帧检查网格轮廓。</li><li>在塌陷处只调权重 1 处，骨架数量保持原样。</li><li>锁静态骨架，做 10 帧站立回放，看脚底配重和高度。</li><li>走 3 步，逐帧找到第 1 个夹面关节，只改那 1 处。</li><li>做 10 帧旋转回放，标出撕裂首帧；同一姿势拍 10 帧看位置漂移。</li><li>附骨架截图、权重版本号和 10 帧测试，请对方按版本号取 1 份复现。</li></ol>

## 完整例子

这一段是围绕“绑定交接：把能拉做成能交”的模拟练习，条件为课堂假设，不代表真实委托、实测结果或成功率。3 个关节各取 1 张极限帧，站立与旋转各 10 帧，走 3 步逐帧检查夹面，权重只留 1 个版本号。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 肩、肘、膝 3 个关节各转到极限，各截 1 帧 | 3 张极限帧网格轮廓不破，塌陷处可指认 |
| 2 | 塌陷处只调权重 1 处，骨架数量不变 | 塌陷消失，没有新增 1 根骨骼 |
| 3 | 锁静态骨架，做 10 帧站立回放 | 10 帧站姿高度不变，脚底配重可见 |
| 4 | 走 3 步，逐帧找到第 1 个夹面关节 | 3 步内关节没有突然锁死，皮肤边界连续 |
| 5 | 做 10 帧旋转回放，标出撕裂首帧；同姿势拍 10 帧 | 皮肤无撕裂或夹面，10 帧位置 0 漂移 |
| 6 | 附骨架截图、权重版本号与 10 帧测试，请人按版本取 1 份 | 对方打开同一版本即复现，0 次口头补充 |

失败对照：第 2 步若加了 1 根骨骼塌陷还在，回到「先调权重」这条判据，减回原骨架后只改塌陷处的 1 组权重再测 10 帧。不要用更多骨骼盖住权重问题，换人按版本号取工程时会发现骨架对不上。

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 骨头越加越多，塌陷还在 | 用加骨骼代替权重判断 | 减回原骨架，先调塌陷处权重 |
| 站十帧就塌 | 骨架没有先站住就进入表演 | 锁静态骨架，再做十帧站立测试 |
| 旋转时皮肤撕裂 | 夹面关节的权重没有单独检查 | 找到首帧夹面关节，只改那一处 |
| 接手者权重版本对不上 | 交付只有成片，没有版本和骨架截图 | 附版本号、骨架截图与十帧测试 |

## 验收清单

- [ ] 肩、肘、膝 3 个关节可转到极限，3 张帧图网格不塌陷
- [ ] 塌陷处先调权重，骨架数量 0 增加
- [ ] 10 帧站立回放高度不变，走 3 步不锁死
- [ ] 10 帧旋转回放无撕裂或夹面，同姿势 10 帧位置 0 漂移
- [ ] 骨架截图、权重版本号和 10 帧测试一并交付
- [ ] 对方按版本号取 1 份即可复现；失败版与原因各有存档。

## 可复用产出

<a href="../../assets/templates/deep-rig-handoff-record.zh.md" download>下载绑定交接记录模板（Markdown）</a> 模板包含本页专属字段：肩肘膝 3 个极限帧、塌陷处 1 组权重调整、10 帧站立与旋转回放、3 步夹面检查、同姿势 10 帧漂移量、1 个权重版本号。每份只记录可观察事实，不用「顺」「不像」这类无法复核的结论。

<figure class="article-photo" data-media-id="photo-animation-gait-laboratory" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-gait-laboratory-400.webp 640w, /assets/media/derived/photo-animation-gait-laboratory-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-gait-laboratory-800.webp" alt="绑定交接：把“能拉”做成“能交” 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：绑定交接：把“能拉”做成“能交”。 <span class="media-credit">摄影：D. Gordon E. Robertson · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-6" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-6-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-6-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-6-800.webp" alt="绑定交接：把“能拉”做成“能交” 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：绑定交接：把“能拉”做成“能交”。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
