---
id: animation.pipeline.animatic-pipeline
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.pipeline.animatic-pipeline
translation_status: source
title: Animatic：配音、定时、改镜头
summary: Animatic 先放配音、定每条时长、再改分镜；没有声音，时间感是假的。
slug: animatic-pipeline
aliases:
- animatic-pipeline
canonical_site: animation
canonical_path: /article/animatic-pipeline/
status: published
diagram: /images/diagrams/zh/animatic-pipeline.svg
diagram_alt: Animatic：配音、定时、改镜头的结构示意图。
diagram_caption: 看“先录配音，按真实语速定时”和“每镜写秒数，总时长控制在目标 110%”两处，核对本页“Animatic 先放配音、定每条时长、再改分镜”是否在同一次回放里成立；只说有变化不算通过。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 动画组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [animation.case.animation-case, animation.2d.animation-lip-sync, formats.documentary.documentary-template]
depth: deep
deep_minutes: 6
source_kind: sourced
sources:
- S62
- S63
- S59

content_type: practical-guide
---
<p>Animatic 用临时配音、简单画面和准确时长，检查镜头能不能接、节奏是否成立。每个镜头标秒数，配音先录，不要等动画完成再配。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="animatic-pipeline-core">
  <img src="/images/diagrams/zh/animatic-pipeline.svg" alt="Animatic：配音、定时、改镜头的结构示意图。">
  <figcaption>看“先录配音，按真实语速定时”和“每镜写秒数，总时长控制在目标 110%”两处，核对本页“Animatic 先放配音、定每条时长、再改分镜”是否在同一次回放里成立；只说有变化不算通过。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="method-ai-uncanny-core">
  <img src="/images/diagrams/zh/method-ai-uncanny.svg" width="1280" height="720" alt="Animatic：配音、定时、改镜头与AI 不自然感诊断的对照示意图。">
  <figcaption>对照<a href="https://tvcn.org/article/method-ai-uncanny/">AI 不自然感诊断</a>：看“脸、手、动作、声音、节奏分别定位，再选择重生成、修补或改镜头 没有时间和现象记录，就无法判断该重生成、修补还是改镜头”，再回本页核“Animatic 先放配音、定每条时长、再改分镜”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：把 animatic 当成可失败版本：如果这一版看不懂故事，后面加原画和特效也不会补救

结论：Animatic 先放配音、定每条时长、再改分镜；没有声音，时间感是假的。

<p><strong>先定时间，再定细节</strong></p>
<p>把 animatic 当成可失败版本：如果这一版看不懂故事，后面加原画和特效也不会补救。</p>

<p><strong>Animatic 先锁三样，再进动画</strong></p>
<p>Animatic 的作用不是“好看”，是把时长、配音和镜头顺序锁死。三样没锁，动画一开工就会反复改。</p>
<ol><li>配音：先录 scratch，按真实语速，不要用读稿节奏；台词长度决定镜头长度。</li><li>定时：按 24fps 或项目帧率排，给每个镜头标出入点/出点；不要用“大概 3 秒”。</li><li>音乐：只放 temp，标出需要留白的位置；temp 不能直接交付。</li></ol>
<p>验收：把 animatic 给剪辑以外的人看，问“哪里想快进”。想快进的地方先剪短，再进 layout。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先录配音，按真实语速定时；每镜写秒数，总时长控制在目标 110% | Animatic 不是成品预览。不要在这里追求画面质量，但镜头长度和动作方向必须已经定下来 |
| 现场条件 | 现场做法：先录配音，按真实语速定时 | 别先画完再配音；语速一改，所有镜头都要重排 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>Animatic 不是成品预览。不要在这里追求画面质量，但镜头长度和动作方向必须已经定下来。</p>

## 怎么做

<p>先录配音，按真实语速定时；每镜写秒数，总时长控制在目标 110%；再补画。</p>

<ol><li>先录配音，按真实语速定时。</li><li>每镜写秒数，总时长控制在目标 110%。</li><li>再补画，先锁时间。</li></ol>

## 完整例子

条件：TVCN 编写的演练，不是客户案例或实测。8 个镜头、24 fps、目标 30 秒、上限 33 秒（110%），scratch 配音按真实语速录 1 遍。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 按真实语速录 1 遍 scratch 配音，给 8 句台词各定 1 个时长 | 8 个镜头时长都来自这 1 遍配音，逐句可核对 |
| 2 | 在 24 fps 时间线标 8 组入出点，每超 1 秒删 1 句 | 8 组入出点齐全，总长停在 33 秒 |
| 3 | 时间锁定后才补 1 版草图，按 8 个镜头画 | 8 个镜头画面改动 0 个入出点 |
| 4 | 闭眼听 1 遍、睁眼静音看 1 遍 | 2 遍都能说出 8 个镜头的先后顺序 |
| 5 | temp 音乐只标 2 处留白，不进 1 条成品轨 | 2 处留白可见，temp 音乐 0 条进交付 |

失败对照：第 2 步若先画完 8 个镜头再配音，语速一改 8 组入出点全作废；退回第 1 步重录 1 遍配音，再重排 8 组入出点并复核 33 秒上限。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| Animatic 不是成品预览 | 先录配音，按真实语速定时。 | 每镜写秒数，总时长控制在目标 110%。 | 配音按真实语速录好，每镜秒数来自它。 |
| 别先画完再配音；语速一改，所有镜头都要重排。 | 再补画，先锁时间。 | 只做到“配音按真实语速录好 | 总时长不超过目标 110%，时间先锁死。 |
| Animatic 先放配音、定每条时长、再改分镜； | 把 animatic 当成可失败版本：如果这一版看不懂故事，后面加原画和特效也不会补救 | 别先画完再配音；语速一改，所有镜头都要重排。 | 闭眼只听能听懂，睁眼静音能看懂。 |

## 失败与修复

<p>别先画完再配音；语速一改，所有镜头都要重排。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“配音按真实语速录好，每镜秒数来自它”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“总时长不超过目标 110%，时间先锁死”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别先画完再配音；语速一改，所有镜头都要重排。</li></ul>

## 可复用产出

<a href="../../assets/templates/animatic-pipeline-record.zh.md" download>下载Animatic：配音、定时、改镜头工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 验收

<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 配音按真实语速录好，每镜秒数来自它。</li><li><strong>2.</strong> 总时长不超过目标 110%，时间先锁死。</li><li><strong>3.</strong> 闭眼只听能听懂，睁眼静音能看懂。</li></ul>

<ul><li>配音按真实语速录好，每镜秒数来自它。</li><li>总时长不超过目标 110%，时间先锁死。</li><li>闭眼只听能听懂，睁眼静音能看懂。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>条件：30 秒配音和 6 格分镜。动作：先放配音，再给每格标秒数。通过信号：静音播放仍能看懂故事顺序。失败现象：没有声音时时间感是假的，后面加原画也救不回来。下一步：回到分镜重定每格时长，暂不加细节。</p>

<!-- DEEP_DIVE_START -->
## 深读
<p><strong>约 6 分钟。</strong> 动态分镜不是把故事板播一遍，是用临时声音和时间先验证片子成不成立。</p>
### 先定时间，再画细节
<p>把每张故事板按预计秒数放进时间线，配临时对白和音效；先看总时长和节奏，不要先画漂亮的脸。</p><p>一个镜头超过四秒没有新信息，就剪短或拆开；动态分镜阶段改时间，比动画阶段改便宜十倍。</p>
### 临时声音要能听懂
<p>自己录一版对白，哪怕声音不好；观众要听懂信息，不是听配音质量。音效只放关键的：门、脚步、电话。</p><p>音乐先放一条临时轨，标出副歌和停顿；不要等到动画完成才找音乐，节奏会全部对不上。</p>
### 锁定再进动画
<p>动态分镜通过的标准：静音能看懂，关画面能听懂；两个都成立，才进布局和动画。</p><p>锁定后改一句台词，也要重算时间；不要一边做动画一边改故事。改故事的成本，永远比改动画低。</p>
### 五分钟练习：三十秒动态分镜
<p>用六张故事板、手机录的对白、两条音效，做一个三十秒动态分镜；每张标秒数，总时长不许超过三十秒。</p><p>静音看一遍，再闭眼听一遍；哪一遍不懂，就改哪一遍，不要加旁白解释。</p>
### 什么时候算可以进动画
<p>静音能看懂、闭眼能听懂、总时长在预算内、每一秒都有新信息、临时音乐能标出节奏点；五样都过，才进布局和动画。</p><p>如果有一秒需要旁白解释，剪掉或重画，不要留着到动画阶段再补。动态分镜的任务，就是把“看不懂”留在最便宜的阶段。</p>
### 再看一遍总时长
<p>把整条动态分镜连放三遍，第三遍还觉得哪一段想快进，那一段就是必须剪的；观众不会因为你看得久就原谅拖。先剪时间，再谈画风。</p>
### 动态分镜，十项检查
<ul><li>每张故事板标秒数</li><li>临时对白自己录</li><li>音效只放关键</li><li>临时音乐标副歌</li><li>先看总时长</li><li>四秒无新信息就剪</li><li>静音能看懂</li><li>闭眼能听懂</li><li>锁定后才进动画</li><li>改台词也重算时间</li></ul><p>动态分镜的唯一目的，是在还便宜的时候发现片子不成立。</p>
<!-- DEEP_DIVE_END -->



<figure class="article-photo" data-media-id="photo-animation-information-desk-and-ticket-booth-2-taipei-internati" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-information-desk-and-ticket-booth-2-taipei-internati-400.webp 640w, /assets/media/derived/photo-animation-information-desk-and-ticket-booth-2-taipei-internati-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-information-desk-and-ticket-booth-2-taipei-internati-800.webp" alt="Animatic：配音、定时、改镜头 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：Animatic：配音、定时、改镜头。 <span class="media-credit">摄影：Solomon203 · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-14" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-14-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-14-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-14-800.webp" alt="Animatic：配音、定时、改镜头 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：Animatic：配音、定时、改镜头。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
上游读 [覆盖与分镜：从 Shot Sheet 到 Animatic](https://story.tvcn.org/article/deep-coverage-board/)，下游读 [剪辑点：信息、动作、视线与声音的交接](https://post.tvcn.org/article/cutting-points/)，横向读 [从 Blockout 到 Animatic：一条可审的动画链](https://animation.tvcn.org/article/deep-blockout-to-animatic/)。

## 参考与延伸阅读

- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「Animatic 先锁三样，再进动画」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S63] [Toon Boom：官方文档](https://docs.toonboom.com/) — 2026-11-26 访问。用于核对「先定时间，再定细节」一节的术语/方法/规则（Toon Boom 官方文档，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · 无公开快照（2026-12-16 查询）
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->


