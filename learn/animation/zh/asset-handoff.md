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
diagram_caption: 看“命名写项目_资产_版本”和“交接到共享盘，附依赖清单和缓存路径”两处，核对本页“资产交接写清命名、版本、缓存和依赖”是否在同一次回放里成立；只说有变化不算通过。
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
---
<!-- DEEP_DIVE_START -->
<p>交接包必须让别人在没有你的电脑上打开：贴图用相对路径、缓存写清版本、文件名带场景和日期。不要用“最终版 final final”当版本号。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="asset-handoff-core">
  <img src="/images/diagrams/zh/asset-handoff.svg" alt="资产交接：命名、版本、缓存的结构示意图。">
  <figcaption>看“命名写项目_资产_版本”和“交接到共享盘，附依赖清单和缓存路径”两处，核对本页“资产交接写清命名、版本、缓存和依赖”是否在同一次回放里成立；只说有变化不算通过。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-asset-handoff-deep-check">
  <img src="/images/diagrams/zh/animation-asset-handoff-check-zh.svg" width="1280" height="720" alt="资产交接：命名、版本、缓存 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：命名写项目_资产_版本；交接到共享盘。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：每个资产写一行说明：谁做的

结论：资产交接写清命名、版本、缓存和依赖；少一样，下一个人就要重做。

<p><strong>命名、版本、路径，三样都要能独立打开</strong></p>
<p>每个资产写一行说明：谁做的、做什么用、依赖什么、哪一版是当前版。收包的人按说明能重建，不用问你。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：命名写项目_资产_版本；交接到共享盘，附依赖清单和缓存路径；下一个人先跑一遍 | 交接不是把整个工程文件夹压给你。只交当前镜头需要的资产和缓存，历史版本放归档；否则包会大到没人敢动 |
| 现场条件 | 现场做法：命名写项目_资产_版本 | 别把资产放在个人桌面；下一个人找不到 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>交接不是把整个工程文件夹压给你。只交当前镜头需要的资产和缓存，历史版本放归档；否则包会大到没人敢动。</p>

## 怎么做

<p>命名写项目_资产_版本；交接到共享盘，附依赖清单和缓存路径；下一个人先跑一遍。</p>

<ol><li>命名写项目_资产_版本。</li><li>交接到共享盘，附依赖清单和缓存路径。</li><li>下一个人先跑一遍，确认能打开再接手。</li></ol>

## 完整例子

条件：资产交接写清命名、版本、缓存和依赖；

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 命名写项目_资产_版本 | 资产名包含项目、资产和版本，能直接排序。 |
| 2 | 交接到共享盘，附依赖清单和缓存路径 | 共享盘里有依赖清单和缓存路径。 |
| 3 | 下一个人先跑一遍，确认能打开再接手 | 下一个人按清单能打开资产，不需要问原作者。 |

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、2、3 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

算例：一套 3 层角色导出 6 个文件，按 24 帧每秒拍 5 个镜头，交接前核对 2 个版本。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 交接不是把整个工程文件夹压给你 | 命名写项目_资产_版本。 | 交接到共享盘，附依赖清单和缓存路径。 | 资产名包含项目、资产和版本，能直接排序。 |
| 别把资产放在个人桌面；下一个人找不到。 | 下一个人先跑一遍，确认能打开再接手。 | 只做到“资产名包含项目、资产和版本 | 共享盘里有依赖清单和缓存路径。 |
| 资产交接写清命名、版本、缓存和依赖； | 每个资产写一行说明：谁做的 | 别把资产放在个人桌面；下一个人找不到。 | 下一个人按清单能打开资产，不需要问原作者。 |

## 失败与修复

<p>别把资产放在个人桌面；下一个人找不到。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“资产名包含项目、资产和版本，能直接排序”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“共享盘里有依赖清单和缓存路径”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别把资产放在个人桌面；下一个人找不到。</li></ul>

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“交接不是把整个工程文件夹压给你”，优先动作是“命名写项目_资产_版本。”，验证时看“资产名包含项目、资产和版本，能直接排序。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“命名写项目_资产_版本。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 资产名包含项目、资产和版本，能直接排序。</li><li><strong>2.</strong> 共享盘里有依赖清单和缓存路径。</li><li><strong>3.</strong> 下一个人按清单能打开资产，不需要问原作者。</li></ul>

<ul><li>资产名包含项目、资产和版本，能直接排序。</li><li>共享盘里有依赖清单和缓存路径。</li><li>下一个人按清单能打开资产，不需要问原作者。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>条件：一个要交给下一人的资产文件夹。动作：写一行说明，注明谁做的、做什么用、依赖什么、哪一版是当前版。通过信号：下一人能独立打开并说出当前版。失败现象：少写依赖或版本，下一人只能重做一遍。下一步：补齐依赖与版本两栏再交接。</p>

## 可复用产出

<a href="../../assets/templates/asset-handoff-record.zh.md" download>下载asset handoff工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实。



<figure class="article-photo" data-media-id="photo-animation-3d-medical-animation-urethral-stunt" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-3d-medical-animation-urethral-stunt-400.webp 640w, /assets/media/derived/photo-animation-3d-medical-animation-urethral-stunt-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-3d-medical-animation-urethral-stunt-800.webp" alt="资产交接：命名、版本、缓存 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：资产交接：命名、版本、缓存。 <span class="media-credit">摄影：https://www.scientificanimations.com · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-27" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-27-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-27-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-27-800.webp" alt="资产交接：命名、版本、缓存 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：资产交接：命名、版本、缓存。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [一场戏没变化](https://tvcn.org/article/method-scene-boring/)，下游读 [资产管理：结构、代理、版本](https://post.tvcn.org/article/deep-asset-management/)，横向读 [Layout：镜头与资产交接](https://animation.tvcn.org/article/layout/)。

## 参考与延伸阅读

- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「命名、版本、路径，三样都要能独立打开」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S63] [Toon Boom：官方文档](https://docs.toonboom.com/) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（Toon Boom 官方文档，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · 无公开快照（2026-12-16 查询）
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->

