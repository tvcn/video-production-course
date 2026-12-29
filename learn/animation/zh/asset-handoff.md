---
id: animation.pipeline.asset-handoff
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.pipeline.asset-handoff
translation_status: source
title: 资产交接：命名、版本、缓存
summary: 资产交接写清命名、版本、缓存和依赖；少一样，下一个人就要重做。
slug: asset-handoff
aliases:
- asset-handoff
canonical_site: animation
canonical_path: /article/asset-handoff/
status: published
diagram: /images/diagrams/zh/asset-handoff.svg
diagram_alt: 资产交接：命名、版本、缓存的结构示意图。
diagram_caption: 看“命名写项目_资产_版本”和“交接到共享盘，附依赖清单和缓存路径”两处；回放时把这两处放回“资产交接：命名、版本、缓存”的完整过程里复核，只有看到可观察变化才算通过。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 动画组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.3d.blockout, animation.deep.deep-2d-layer-depth, formats.documentary.documentary-template]
source_kind: sourced
sources:
- S62
- S63
- S59
- S63
content_type: practical-guide
formats: ["animation-comic"]
stages: ["keyframes"]
---
<p>交接包必须让别人在没有你的电脑上打开：贴图用相对路径、缓存写清版本、文件名带场景和日期。不要用“最终版 final final”当版本号。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="asset-handoff-core">
  <img src="/images/diagrams/zh/asset-handoff.svg" alt="资产交接：命名、版本、缓存的结构示意图。">
  <figcaption>看“命名写项目_资产_版本”和“交接到共享盘，附依赖清单和缓存路径”两处；回放时把这两处放回“资产交接：命名、版本、缓存”的完整过程里复核，只有看到可观察变化才算通过。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-asset-handoff-deep-check">
  <img src="/images/diagrams/zh/animation-asset-handoff-check-zh.svg" width="1280" height="720" alt="资产交接：命名、版本、缓存 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>资产交接写清命名、版本、缓存和依赖；少一样，下一个人就要重做。</strong></p>

## 命名、版本、路径，三样都要能独立打开

<p>每个资产写一行说明：谁做的、做什么用、依赖什么、哪一版是当前版。收包的人按说明能重建，不用问你。</p>

## 适用范围与边界

<p>交接不是把整个工程文件夹压给你。只交当前镜头需要的资产和缓存，历史版本放归档；否则包会大到没人敢动。</p>
<ul><li>别把资产放在个人桌面；下一个人找不到</li></ul>

## 操作步骤

<ol><li>命名写项目_资产_版本。</li><li>交接到共享盘，附依赖清单和缓存路径。</li><li>下一个人先跑一遍，确认能打开再接手。</li></ol>

## 常见错误

<p>「资产名包含项目、资产和版本，能直接排序」若只当成可做可不做的步骤，问题常会留到交付才暴露。发现检查失败就停下返工，不要继续往后做。</p>

## 完整例子

<p>教学假设：一支 15 秒二维短片要交接给同事。把工程命名为 项目_角色_rig_v03，和贴图、字体、缓存路径一起放到共享盘；同事在另一台机器先按清单重链缓存，再渲染同一帧。若缓存路径失效，就在交接单补上路径并重新打开验证，确认能渲出同帧才接手。</p>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 资产名包含项目、资产和版本，能直接排序。 | 通过/不通过，记日期 |
| 检查 2 | 共享盘里有依赖清单和缓存路径。 | 通过/不通过，记日期 |
| 检查 3 | 下一个人按清单能打开资产，不需要问原作者。 | 通过/不通过，记日期 |

## 可复用产出

<a href="../../assets/templates/asset-handoff-record.zh.md" download>下载asset handoff工作记录模板（Markdown）</a>

<figure class="article-photo" data-media-id="photo-animation-3d-medical-animation-urethral-stunt" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-3d-medical-animation-urethral-stunt-400.webp 640w, /assets/media/derived/photo-animation-3d-medical-animation-urethral-stunt-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-3d-medical-animation-urethral-stunt-800.webp" alt="资产交接：命名、版本、缓存 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：资产交接：命名、版本、缓存。 <span class="media-credit">摄影：https://www.scientificanimations.com · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-27" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-27-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-27-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-27-800.webp" alt="资产交接：命名、版本、缓存 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：资产交接：命名、版本、缓存。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「命名、版本、路径，三样都要能独立打开」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S63] [No Film School：如何起步一家视频制作公司](https://nofilmschool.com/how-start-video-production-company) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Toon Boom 官方文档，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
