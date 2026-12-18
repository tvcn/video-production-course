---
id: animation.deep-motion-graphics
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.deep-motion-graphics
translation_status: source
title: '动效系统：从一条线到一套语法'
summary: '动效不是让每条线都动，而是建立层级、路径、时间和停顿的一套语法；一条线只讲一件事。'
slug: deep-motion-graphics
aliases:
- deep-motion-graphics
canonical_site: animation
canonical_path: /article/deep-motion-graphics/
status: published
diagram: /images/diagrams/zh/deep-motion-graphics.svg
diagram_alt: '看“层级、路径、时间、停顿”四层；如果所有元素同时动、同时停，观众只会记住热闹，不会记住信息。'
diagram_caption: '看“层级、路径、时间、停顿”四层；如果所有元素同时动、同时停，观众只会记住热闹，不会记住信息。'
difficulty: intermediate
stage: deep-guide
format: handbook
depth: deep
deep_minutes: 8
authors:
- TVCN 编辑部
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [animation.motion-graphics.mg-infographic, animation.motion-graphics.mg-rhythm, post.titles.title-design]
verified: 2026-11-26
source_kind: sourced
sources:
- S59
- S62
content_type: practical-guide
---
<p>信息动效最常见的失败，是每个元素都在动：标题飞入、图标旋转、数字跳动、背景粒子飘。观众看见很多动作，却不知道先看哪一个。动效不是装饰，是注意力的排序。</p>
<!-- DIAGRAM_START -->
<h2 id="diagram">图解</h2>
<figure class="diagram" data-media-id="deep-motion-graphics-core">
  <img src="/images/diagrams/zh/deep-motion-graphics.svg" alt="看“层级、路径、时间、停顿”四层；如果所有元素同时动、同时停，观众只会记住热闹，不会记住信息。">
  <figcaption>看“层级、路径、时间、停顿”四层；如果所有元素同时动、同时停，观众只会记住热闹，不会记住信息。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="animation-timing-core">
  <img src="/images/diagrams/zh/animation-timing.svg" width="1280" height="720" alt="动效系统：从一条线到一套语法与动画的时间感：两张原画之间，决定重量的对照示意图。">
  <figcaption>对照<a href="https://animation.tvcn.org/article/animation-timing/">动画的时间感：两张原画之间，决定重量</a>：看“两条时间轨使用相同的总距离和采样帧”，再回本页核“动效不是让每条线都动，而是建立层级、路径、时间和停顿的一套语法”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：这套语法适合信息图、数据解释、产品说明

结论：动效不是让每条线都动，而是建立层级、路径、时间和停顿的一套语法；一条线只讲一件事。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：一条 30 秒数据解释片，要讲三个数字：增长 40%、成本下降 18%、用户停留 2 分钟 | 这套语法适合信息图、数据解释、产品说明；不适合叙事片头、MV 或实验影像，那些类型需要冲突和意外。动效也不能替代平面设计：层级不清，动得再好也只是把混乱加速。先做一张静态版，静态能读，动态才有意义 |
| 现场条件 | 现场做法：先写信息层级：观众第一眼、第二眼、第三眼各看什么；用一句话写，不用分镜 | 现场条件变化时结论可能失效 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>这套语法适合信息图、数据解释、产品说明；不适合叙事片头、MV 或实验影像，那些类型需要冲突和意外。动效也不能替代平面设计：层级不清，动得再好也只是把混乱加速。先做一张静态版，静态能读，动态才有意义。</p>

## 怎么做

<p>一条 30 秒数据解释片，要讲三个数字：增长 40%、成本下降 18%、用户停留 2 分钟。设计师给三个数字都加了弹跳、旋转和粒子；客户觉得“很有科技感”。粗剪放给五个人看，三个人只记住了 40%，没人记得另外两个数字。</p>

<ol><li>先写信息层级：观众第一眼、第二眼、第三眼各看什么；用一句话写，不用分镜。</li><li>给每条信息一条主运动：出现、移动、落定；不要同时加旋转、缩放、变色。</li><li>用同一组缓动：入场用 ease-out，移动用 ease-in-out，落定用轻微回弹；全片不超过三种。</li><li>在落定后留 0.5–1 秒停顿；停顿不是空帧，是让观众读完。</li><li>做成系统：颜色、线宽、圆角、间距、节奏各定一个规则；下一张图直接套，不重新发明。</li></ol>

## 完整例子

条件：TVCN 编写的演练，不是客户案例或实测。30 秒数据片讲 3 个数字（增长 40%、成本降 18%、停留 2 分钟），缓动不超过 3 种，落定后留 0.5 秒，请 5 人静音看 1 遍。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 写 3 层信息：第一眼 40%、第二眼 18%、第三眼 2 分钟 | 3 层各 1 句，静音 1 遍能说出顺序 |
| 2 | 给 3 个数字各 1 条主运动，方向一致 | 3 条主运动只有 1 个方向，0 条旋转缩放 |
| 3 | 只用 3 种缓动：入场、移动、落定回弹 | 30 秒片里只有 3 种缓动，方向 0 次反转 |
| 4 | 每个数字落定后留 0.5 秒 | 3 个数字各有 0.5 秒停顿，读得完 |
| 5 | 请 5 人静音看 1 遍，报出 3 个数字 | 5 人中至少 4 人报出 3 个数字 |

失败对照：第 3 步若给 3 个数字各配 1 套不同缓动，5 人里 3 人只记住 40%；收回到 3 种缓动、1 个方向再测 5 人。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 30、3、40、18、2、3 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 这套语法适合信息图、数据解释、产品说明 | 先写信息层级：观众第一眼、第二眼、第三眼各看什么 | 给每条信息一条主运动：出现、移动、落定 | 一条线只讲一件事： 主运动只有一个方向 |
| 这套语法适合信息图、数据解释、产品说明 | 用同一组缓动：入场用 ease-out | 全屏都在动： 背景粒子、标题、数字、图标同时动 | 运动方向一致： 所有元素从左到右或从下到上 |
| 动效不是让每条线都动 | 这套语法适合信息图、数据解释、产品说明 | 字和图形同时动： 观众读字时图形在抢，读完字图形已经走了 | 停得够久： 数字落定后至少留 0.5 秒 |

## 失败与修复

<ul><li><strong>全屏都在动：</strong>背景粒子、标题、数字、图标同时动，观众不知道看哪。</li><li><strong>每条线不同缓动：</strong>有的弹、有的滑、有的闪，像五个设计师各做各的。</li><li><strong>字和图形同时动：</strong>观众读字时图形在抢，读完字图形已经走了。</li></ul>

## 可复用产出

<a href="../../assets/templates/deep-motion-graphics-record.zh.md" download>下载动效系统：从一条线到一套语法工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 验收

<ul><li><strong>一条线只讲一件事：</strong>主运动只有一个方向；出现第二条同等强度的运动，注意力就分叉。</li><li><strong>运动方向一致：</strong>所有元素从左到右或从下到上；方向相反，观众会以为发生冲突。</li><li><strong>停得够久：</strong>数字落定后至少留 0.5 秒；没有停顿，观众读不完。</li><li><strong>缓动统一：</strong>同一条片用同一组缓动；每条线不同，画面会显得散。</li></ul>

<ul><li>静音看一遍，能说出第一、第二、第三眼各看什么。</li><li>全片不超过三种缓动，方向一致。</li><li>每个数字落定后至少 0.5 秒停顿。</li><li>把最后一帧截成静态图，信息仍然成立。</li></ul>

<!-- DEEP_DIVE_START -->
## 深读
<p><strong>约 8 分钟。</strong> 下面把同一套判断放进两个不同条件，再看一个反例和一个可复用模型；不是重复前文，而是决定什么时候该换做法。</p>
### 条件 A：数据/信息图
<p>数据动效的第一任务是“可读”，第二才是“好看”。数字不要从 0 滚到目标值，除非滚动本身是信息；多数时候，数字直接落定，配一个短促的 scale，观众更快读到。比较关系用位置，不用颜色：两根柱子一高一低，比红蓝更直接。</p><p>信息图的停顿要按阅读速度算：中文一秒读 4–6 个字，英文一秒 3–4 个词；一个 12 字的结论至少留 2 秒。不要用“感觉差不多”决定停顿，用字数除以阅读速度，再加 0.3 秒呼吸。</p>
### 条件 B：片头/品牌动效
<p>片头不是信息图，它可以先制造期待，再给答案。品牌动效通常只有一个记忆点：一个形状、一条线、一个字母的变形；其他元素都退到背景。记忆点出现前留 0.5 秒空白，出现后留 1 秒；空白不是省事，是让观众注意。</p><p>片头最容易过度设计：每个字母都加光效、粒子、故障。观众记住的是效果，不是品牌。先把黑白静帧做对，再加一层动效；一层不够，说明静帧不成立，不是动效不够。</p>
### 反例：动效很酷，但读不完
<p>一条 20 秒信息片，标题从五个方向飞入，数字滚动 3 秒，图表从屏幕外滑入，结尾 logo 旋转 720 度。客户很喜欢，投放后完播率低。观众不是不喜欢，是没跟上；每次想看，画面已经换了。</p><p>修法不是把动效删光，而是给每个元素“落定—停顿—再走”。标题落定 0.8 秒，数字落定 1 秒，图表落定 1.5 秒，logo 只出现不旋转。总时长没变，信息量却进去了。</p>
### 可复用模型
<p><strong>层级 → 路径 → 时间 → 停顿。</strong> 层级决定观众先看什么；路径决定运动是否可信；时间决定动作多快；停顿决定信息是否被读完。四层都定好，再谈风格；风格是第四层之后的事。</p><p>做一套 5 页的动效规范：主色、辅色、线宽、圆角、三种缓动、两种停顿。下一张图直接套规范，不重新调；规范越简单，系统越稳。</p>
<!-- DEEP_DIVE_END -->



<figure class="article-photo" data-media-id="photo-animation-the-last-of-us-part-ii-motion-capture-1" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-the-last-of-us-part-ii-motion-capture-1-400.webp 640w, /assets/media/derived/photo-animation-the-last-of-us-part-ii-motion-capture-1-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-the-last-of-us-part-ii-motion-capture-1-800.webp" alt="动效系统：从一条线到一套语法 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：动效系统：从一条线到一套语法。 <span class="media-credit">摄影：Sam White · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-40" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-40-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-40-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-40-800.webp" alt="动效系统：从一条线到一套语法 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：动效系统：从一条线到一套语法。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
上游读 [7 天第一条片](https://tvcn.org/article/first-film/)，下游读 [声音吊杆：双系统、无线、杆操](https://shoot.tvcn.org/article/deep-sound-rig/)，横向读 [信息动画：一条线只讲一件事](https://animation.tvcn.org/article/mg-infographic/)。

## 参考与延伸阅读

- [S59] [Adobe：After Effects 用户指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对“判断”一节的术语、方法或规则；不核对本页由经验得出的数字、型号与现场结论，也不替代测试或合同。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
- [S62] [Blender Foundation：Blender 官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对“边界”一节的术语、方法或规则；不核对本页由经验得出的数字、型号与现场结论，也不替代测试或合同。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)

<!-- SOURCES_END -->

