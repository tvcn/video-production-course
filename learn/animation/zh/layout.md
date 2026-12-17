---
id: animation.3d.layout
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.3d.layout
translation_status: source
title: Layout：镜头与资产交接
summary: Layout 把机位、比例、资产版本锁死，再交给动画；交接不清，动画师只能猜。
slug: layout
aliases:
- layout
canonical_site: animation
canonical_path: /article/layout/
status: published
diagram: /images/diagrams/zh/layout.svg
diagram_alt: Layout：镜头与资产交接的结构示意图。
diagram_caption: 看“交付前锁三样：机位、角色比例、资产版本三项都锁死并有版本号”和“在文件头写版本号”两处，核对本页“Layout 把机位、比例、资产版本锁死，再交给动画”是否在同一次回放里成立；只说有变化不算通过。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 动画组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.3d.lighting-3d, animation.2d.loop-cycle, formats.documentary.documentary-template]
source_kind: sourced
sources:
- S62
- S59
- S59
---
<!-- DEEP_DIVE_START -->
<p>三维 Layout 不是摆好看。先画地面线、摄影机高度和焦距，再放角色；三者一定，空间才成立。角色比例错了，后面动画再顺也像贴纸。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="layout-core">
  <img src="/images/diagrams/zh/layout.svg" alt="Layout：镜头与资产交接的结构示意图。">
  <figcaption>看“交付前锁三样：机位、角色比例、资产版本三项都锁死并有版本号”和“在文件头写版本号”两处，核对本页“Layout 把机位、比例、资产版本锁死，再交给动画”是否在同一次回放里成立；只说有变化不算通过。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-layout-deep-check">
  <img src="/images/diagrams/zh/animation-layout-check-zh.svg" width="1280" height="720" alt="Layout：镜头与资产交接 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：交付前锁三样；在文件头写版本号。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：用简单方块做一版 playblast，检查遮挡和剪影

结论：Layout 把机位、比例、资产版本锁死，再交给动画；交接不清，动画师只能猜。

<p><strong>Layout 先定“摄影机与地面”</strong></p>
<p>用简单方块做一版 playblast，检查遮挡和剪影；不要先做细节。</p>

<p><strong>Layout：把“镜头”变成可交接的空间</strong></p>
<p>Layout 不是摆好看，而是确定摄影机、角色站位、比例和运动路线，让后面的人不用猜。一个合格的 layout 镜头，换一个动画师也能接上。</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>交付</th><th>必须写清</th><th>常见缺失</th></tr></thead><tbody>
<tr><td>摄影机</td><td>焦距、机位、运动路径、帧数</td><td>只有一张构图，没有运动</td></tr>
<tr><td>角色</td><td>站位、朝向、视线、比例</td><td>和场景比例不一致</td></tr>
<tr><td>环境</td><td>可动道具、遮挡关系</td><td>前景挡住主体</td></tr>
<tr><td>时间</td><td>镜头时长、关键动作节拍</td><td>动画师自己猜节奏</td></tr>
</tbody></table></div>
<h3>项目级检查</h3>
<ol><li>每个镜头先做灰度 blockout，确认剪影和空间关系，再进细节。</li><li>摄影机运动用 3 个关键帧标出起点、中段、终点；不要只给“推近”。</li><li>角色脚底与地面接触要标出来；悬空是 layout 最常见的穿帮。</li><li>把镜头号和资产名对应表交给动画、灯光、合成，避免同名资产覆盖。</li></ol>
<p>验收时按成片帧率播放，不看单帧。单帧好看但运动不顺，说明 layout 的路径有问题。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：交付前锁三样：机位、角色比例、资产版本；在文件头写版本号，动画师按 layout 做 | Layout 不是最终镜头。它允许粗糙，但摄影机、比例和时间必须已经定下；这三项后面改，成本最高 |
| 现场条件 | 现场做法：交付前锁三样：机位、角色比例、资产版本 | 别在 layout 里留活机位；动画一开做，改机位就是返工 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>Layout 不是最终镜头。它允许粗糙，但摄影机、比例和时间必须已经定下；这三项后面改，成本最高。</p>

## 怎么做

<p>交付前锁三样：机位、角色比例、资产版本；在文件头写版本号，动画师按 layout 做。</p>

<ol><li>交付前锁三样：机位、角色比例、资产版本。</li><li>在文件头写版本号。</li><li>动画师按 layout 做，不自行改机位。</li></ol>

## 完整例子

条件：Layout 把机位、比例、资产版本锁死

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 交付前锁三样：机位、角色比例、资产版本 | 机位、角色比例、资产版本三项都锁死并有版本号。 |
| 2 | 在文件头写版本号 | 文件头能看到版本和依赖，动画师不用猜。 |
| 3 | 动画师按 layout 做，不自行改机位 | 动画段没有擅自改机位，最终镜头和 layout 一致。 |

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、2、3 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| Layout 不是最终镜头 | 交付前锁三样：机位、角色比例、资产版本。 | 在文件头写版本号。 | 机位、角色比例、资产版本三项都锁死并有版本号。 |
| 别在 layout 里留活机位 | 动画师按 layout 做，不自行改机位。 | 只做到“机位、角色比例、资产版本三项都锁死并有版本号”的形式，换一个机位或场景就重现不了 | 文件头能看到版本和依赖，动画师不用猜。 |
| Layout 把机位、比例、资产版本锁死 | 用简单方块做一版 playblast，检查遮挡和剪影 | 别在 layout 里留活机位 | 动画段没有擅自改机位，最终镜头和 layout 一致。 |

## 失败与修复

<p>别在 layout 里留活机位；动画一开做，改机位就是返工。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“机位、角色比例、资产版本三项都锁死并有版本号”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“文件头能看到版本和依赖，动画师不用猜”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别在 layout 里留活机位；动画一开做，改机位就是返工。</li></ul>

## 可复用产出

<a href="../../assets/templates/layout-record.zh.md" download>下载Layout：镜头与资产交接工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“Layout 不是最终镜头”，优先动作是“交付前锁三样：机位、角色比例、资产版本。”，验证时看“机位、角色比例、资产版本三项都锁死并有版本号。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“交付前锁三样：机位、角色比例、资产版本。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 机位、角色比例、资产版本三项都锁死并有版本号。</li><li><strong>2.</strong> 文件头能看到版本和依赖，动画师不用猜。</li><li><strong>3.</strong> 动画段没有擅自改机位，最终镜头和 layout 一致。</li></ul>

<ul><li>机位、角色比例、资产版本三项都锁死并有版本号。</li><li>文件头能看到版本和依赖，动画师不用猜。</li><li>动画段没有擅自改机位，最终镜头和 layout 一致。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>条件：简单方块和一版 playblast。动作：锁机位、比例、资产版本，检查遮挡与剪影。通过信号：剪影清楚，遮挡关系在方块阶段就能判断。失败现象：交接不清，动画师只能猜机位和版本。下一步：在交接表写死机位号、比例和资产版本。</p>



<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-2-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-2-800.webp" alt="Layout：镜头与资产交接 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：Layout：镜头与资产交接。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-7" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-7-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-7-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-7-800.webp" alt="Layout：镜头与资产交接 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：Layout：镜头与资产交接。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [镜头不够剪](https://tvcn.org/article/method-no-coverage/)，下游读 [归档与资产复用：让下一条片子更快](https://post.tvcn.org/article/archive-reuse/)，横向读 [资产交接：命名、版本、缓存](https://animation.tvcn.org/article/asset-handoff/)。

## 参考与延伸阅读

- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「Layout 先定“摄影机与地面”」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「Layout：把“镜头”变成可交接的空间」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->

