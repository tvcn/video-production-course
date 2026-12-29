---
id: animation.principles.animation-principles
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.principles.animation-principles
translation_status: source
title: 十二原则：别一次全用
summary: 十二原则不是十二个滤镜；一个动作先用一个原则解释，观众才看得懂。
slug: animation-principles
aliases:
- animation-principles
canonical_site: animation
canonical_path: /article/animation-principles/
status: published
diagram: /images/diagrams/zh/animation-principles.svg
diagram_alt: 十二原则：别一次全用的结构示意图。
diagram_caption: 看“选一个动作：角色伸手拿杯”和“只用预备和缓入缓出，画 5 帧预备、3 帧动作、4 帧缓冲”两处；检查“十二原则：别一次全用”时以这两处为必查项，结论写清通过还是回到对应步骤。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 动画组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [animation.timing.animation-timing, animation.2d.animation-walk, formats.brand.brand-film]
depth: deep
deep_minutes: 6
sources:
- S12
- S62
test_context: 复核环境：Windows 11；Blender 4.x / After Effects 2025 公开流程；不声称所有版本一致。
known_failures: 已知失败：插件/版本差异导致绑定或渲染失败；字体授权与素材版权需单独核对。
verified: 2026-11-22
source_kind: sourced
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "generation"]
---
<p>十二原则是诊断工具，不是检查清单。一个动作先看重心、弧线和时间，再决定要不要加挤压伸展；全用会把动作变成橡皮玩具。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="animation-principles-core">
  <img src="/images/diagrams/zh/animation-principles.svg" alt="十二原则：别一次全用的结构示意图。">
  <figcaption>看“选一个动作：角色伸手拿杯”和“只用预备和缓入缓出，画 5 帧预备、3 帧动作、4 帧缓冲”两处；检查“十二原则：别一次全用”时以这两处为必查项，结论写清通过还是回到对应步骤。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-animation-acting-core">
  <img src="/images/diagrams/zh/deep-animation-acting.svg" width="1280" height="720" alt="十二原则：别一次全用与动画表演：给角色一个意图的对照示意图。">
  <figcaption>对照<a href="https://learn.tvcn.org/article/deep-animation-acting/">动画表演：给角色一个意图</a>：看“动画表演的四拍 结构图：看各步之间的顺序与判断点 意图：它想得到什么 预备：身体先往反方向 动作：做一件事 反应：结果改变它”，再回本页核“十二原则不是十二个滤镜”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>十二原则不是十二个滤镜；一个动作先用一个原则解释，观众才看得懂。</strong></p>

## 一次只用两三条原则

<p>先把关键姿势画对，再谈跟随和重叠。姿势错了，再加原则也只是把错误动得更顺。</p>

## 适用范围与边界

<p>写实动画不需要夸张的挤压。原则服务重量和意图，不服务“看起来像动画”。</p>
<ul><li>别一次套十二原则；动作会变成抽筋</li></ul>

## 操作步骤

<ol><li>选一个动作：角色伸手拿杯。</li><li>只用预备和缓入缓出，画 5 帧预备、3 帧动作、4 帧缓冲。</li><li>不要同时加挤压拉伸；一次只验证一个原则。</li></ol>

## 完整例子

为把“十二原则：别一次全用”练成可检查的动作，本页设一个编辑推演场景；它不是真实项目，也不冒充实测结果。1 个动作（伸手拿杯），只用 2 条原则（预备 + 缓入缓出），12 帧 = 5 帧预备 + 3 帧动作 + 4 帧缓冲。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 选 1 个动作：角色伸手拿 1 个杯子 | 1 个动作只挂 1 条主要原则，能说出它解决什么 |
| 2 | 画 5 帧预备、3 帧动作、4 帧缓冲，共 12 帧 | 3 段帧数写在表上，12 帧逐格可数 |
| 3 | 只加预备与缓入缓出 2 条原则，不加挤压拉伸 | 2 条原则各自可指认，0 条多余滤镜 |
| 4 | 删掉预备这 1 条，重放 12 帧 | 去掉 1 条后动作明显更难读，说明它真的有用 |
| 5 | 换 1 个机位重放这 12 帧 | 2 个机位下 5/3/4 三段仍可分辨 |

失败对照：第 3 步若同时加挤压拉伸等 4 条原则，12 帧动作会变成抽筋；减回 2 条，只留预备与缓入缓出再放 12 帧。

## 验收

<ul><li>一个动作只用了一个主要原则，能说出它解决什么。</li><li>预备、动作、缓冲三段的帧数是写下来的，不是随手画。</li><li>删掉这个原则后，动作明显更难读，说明它真的有用。</li></ul>

## 可复用产出

<a href="../../assets/templates/animation-principles-record.zh.md" download>下载animation principles工作记录模板（Markdown）</a>

## 深读
<p><strong>约 6 分钟。</strong> 动画十二原则不是十二条都要用，是每次挑三条，把动作说清楚。</p>
### 先挑三条
<p>一个镜头先选三条：挤压拉伸说明材质，预备说明意图，跟随说明惯性。三条能讲清，就不要再加。</p><p>十二条全上，动作会过度解释；观众看到的是技巧，不是角色。原则是工具，不是考试。</p>
### 预备和跟随成对
<p>跳之前先蹲，打之前先收手，跑之前先压低；预备让观众知道要发生什么。落地后头发、衣服、道具继续动，跟随让动作有重量。</p><p>预备太长会泄气，太短会突然；用两到四帧试，不要凭感觉。</p>
### 夸张要有基准
<p>先画一版正常比例，再决定哪里夸张：脸、手、速度；只夸张一处，观众才知道对比。</p><p>夸张不是变形，是把关键信息放大；如果观众看不出你在夸张什么，就回到正常版，删掉效果。</p>
### 五分钟练习：三条原则一个动作
<p>做一个开门的动作，只用三条：预备、挤压拉伸、跟随。门把手先转，身体后仰，门开后衣服停一下；每条写一句为什么用。</p><p>做完删掉一条，看动作还成不成立；成立说明那条是装饰，不成立说明它是结构。</p>
### 什么时候算用对原则
<p>删掉一条原则，动作还能成立，说明那条只是装饰；删掉之后动作不成立，说明它是结构。每条留下的原则都能说出它解决什么问题，才算用对。</p><p>观众看完能说出角色在想什么，而不是说“动画好厉害”，说明原则藏在动作里，没有浮在表面。</p>
### 再看一遍预备
<p>把预备单独播一遍：观众能不能提前半秒猜到动作方向；猜不到，加两帧反向；猜得太早，减一帧。预备不是越多越好，是刚好让下一步可信。</p>
### 动画原则，十项检查
<ul><li>一个镜头只挑三条</li><li>挤压拉伸说明材质</li><li>预备说明意图</li><li>跟随说明惯性</li><li>跳前蹲打前收</li><li>落地后头发衣服继续</li><li>预备两到四帧试</li><li>先画正常比例</li><li>只夸张一处</li><li>删一条看还成不成立</li></ul><p>原则用对，观众看到的是角色在想什么；原则用多，观众看到的是你在炫技。</p>
<!-- DEEP_DIVE_END -->

<figure class="article-photo" data-media-id="photo-animation-taller-de-stop-motion" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-taller-de-stop-motion-400.webp 640w, /assets/media/derived/photo-animation-taller-de-stop-motion-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-taller-de-stop-motion-800.webp" alt="十二原则：别一次全用 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：十二原则：别一次全用。 <span class="media-credit">摄影：Consultorlab · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-19" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-19-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-19-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-19-800.webp" alt="十二原则：别一次全用 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：十二原则：别一次全用。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S12] [Britannica：动画](https://www.britannica.com/art/animation) — 2026-11-26 访问。用于核对「一次只用两三条原则」一节的术语/方法/规则（Britannica 动画史条目，不是软件手册）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261118021235/https://www.britannica.com/art/animation)
- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)

<!-- SOURCES_END -->
