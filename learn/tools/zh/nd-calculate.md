---
id: tools.tutorial.nd-calculate
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.tutorial.nd-calculate
translation_status: source
title: ND 计算：大光圈白天怎么曝光
summary: ND 计算先定快门和光圈，再算需要减几档；凭感觉换滤镜，十次有九次过暗。
slug: nd-calculate
aliases:
- nd-calculate
canonical_site: tools
canonical_path: /article/nd-calculate/
status: published
diagram: /images/diagrams/zh/nd-calculate.svg
diagram_alt: ND 计算：大光圈白天怎么曝光的结构示意图。
diagram_caption: 看“先定 1/50 和 f/2.8”和“用测光表或相机测环境 EV”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.calculator.nd-calculator, tools.capability.nd-gel, shoot.camera.axis-line]
verified: 2026-11-23
source_kind: sourced
sources:
- S23
- S29
- S31
---
<!-- DEEP_DIVE_START -->
<p>别用“看起来差不多”换 ND；档数不对，人脸会暗两档。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="nd-calculate-core">
  <img src="/images/diagrams/zh/nd-calculate.svg" alt="ND 计算：大光圈白天怎么曝光的结构示意图。">
  <figcaption>看“先定 1/50 和 f/2.8”和“用测光表或相机测环境 EV”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-nd-calculate-deep-check">
  <img src="/images/diagrams/zh/tools-nd-calculate-check-zh.svg" width="1280" height="720" alt="ND 计算：大光圈白天怎么曝光 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先定 1/50 和 f/2.8；用测光表或相机测环境 EV。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：针对“ND 计算：大光圈白天怎么曝光”，先按三个方向排查

结论：ND 计算先定快门和光圈，再算需要减几档；凭感觉换滤镜，十次有九次过暗。

<p><strong>三种原因</strong></p>
<p>针对“ND 计算：大光圈白天怎么曝光”，先按三个方向排查；每次只改一个变量，改完录 30 秒对比，看变化跟着哪个环节走。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>原因</th><th>现场信号</th><th>5 分钟验证</th></tr></thead><tbody><tr><td>ND 标称不准</td><td>滤镜实际档位和标注差半档，曝光不准</td><td>用快门基准实测</td></tr><tr><td>多片叠加</td><td>两片 ND 叠加产生暗角和偏色</td><td>尽量单片，必须叠加时测边缘</td></tr><tr><td>广角暗角</td><td>厚滤镜在广角上挡光</td><td>用薄框/大口径</td></tr></tbody></table></div>

<p><strong>修法</strong></p>
<p>ND 计算不是背公式，是先定基准曝光，再按实际滤镜测偏移。标称档位只是起点。</p><ol><li>基准：25p 用 1/50，光圈按景深定。</li><li>每片 ND 实拍一次，记录实际减光档位。</li><li>优先单片 ND；叠加时用薄框并收一档光圈。</li><li>在广角端检查暗角，必要时换大口径。</li></ol>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先定 1/50 和 f/2.8，用测光表或相机测环境 EV；再算需要减几档，换对应 ND | 本页只解决「ND 计算：大光圈白天怎么曝光」这一个问题；不替代 ND 计算器：换滤镜不靠猜、灯光色纸：CTO、CTB、ND、越轴之后，观众会突然找不到方向。如果现场问题属于后者，先读对应页，不要在本页继续加参数。 |
| 现场条件 | 现场做法：先定 1/50 和 f/2.8 | 现场条件变化时结论可能失效 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>本页只解决「ND 计算：大光圈白天怎么曝光」这一个问题；不替代 ND 计算器：换滤镜不靠猜、灯光色纸：CTO、CTB、ND、越轴之后，观众会突然找不到方向。如果现场问题属于后者，先读对应页，不要在本页继续加参数。</p>

## 怎么做

<p>先定 1/50 和 f/2.8，用测光表或相机测环境 EV；再算需要减几档，换对应 ND。</p>

<ol><li>先定 1/50 和 f/2.8。</li><li>用测光表或相机测环境 EV。</li><li>算需要减几档，换对应 ND。</li></ol>

<ol><li>先在无 ND 时确定基准快门和光圈。</li><li>加 ND 后保持光圈，降快门到目标；看高光是否回到通过线。</li><li>用广角端拍一张白墙，检查四角是否变暗/偏色。</li></ol>

## 完整例子

代入本页对象复现一次：先定 1/50 和 f/2.8。


复算：25p 下基准快门 1/50、光圈 f/2.8 先定死，用 5 分钟实测每片 ND 的实际档位，录 30 秒对比，10 分钟练习里记下需要的与器材给出的两个数字。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 本页只解决「ND 计算：大光圈白天怎么曝光」这一个问题 | 先定 1/50 和 f/2.8。 | 用测光表或相机测环境 EV。 | 快门 1/50、光圈 f/2.8 是先定死的。 |
| 本页只解决「ND 计算：大光圈白天怎么曝光」这一个问题 | 算需要减几档，换对应 ND。 | 只做到“快门 1/50 | 环境 EV 有测光读数，不是估的。 |
| ND 计算先定快门和光圈 | 针对“ND 计算：大光圈白天怎么曝光”，先按三个方向排查 | 处理“ND 计算：大光圈白天怎么曝光”时 | 算出的档数与实际 ND 一致，换后曝光落在目标内。 |

## 失败与修复

<p>处理“ND 计算：大光圈白天怎么曝光”时，下面三种做法会更糟；先选一个替换动作，别同时改三个变量。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>失败做法</th><th>为什么会更糟</th><th>替换动作</th></tr></thead><tbody><tr><td>只看滤镜刻度</td><td>实际偏半档，高光还是爆</td><td>实拍校准</td></tr><tr><td>两片叠三档</td><td>暗角和偏色一起出现</td><td>用单片可变 ND 或更大口径</td></tr><tr><td>忽略快门</td><td>为了曝光把快门拉到 1/1000，运动变硬</td><td>先 ND 后快门</td></tr></tbody></table></div>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“快门 1/50、光圈 f/2.8 是先定死的”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“环境 EV 有测光读数，不是估的”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 第 3 条验收“算出的档数与实际 ND 一致，换后曝光落在目标内”没人复核，交片时才发现。</li></ul>

## 可复用产出

<a href="../../assets/templates/nd-calculate-record.zh.md" download>下载ND 计算：大光圈白天怎么曝光工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“本页只解决「ND 计算：大光圈白天怎么曝光」这一个问题”，优先动作是“先定 1/50 和 f/2.8。”，验证时看“快门 1/50、光圈 f/2.8 是先定死的。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“先定 1/50 和 f/2.8。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>验收不是“感觉好了”，是这四项都能指认、能回放、能记录。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>验收项</th><th>通过线</th><th>记录</th></tr></thead><tbody><tr><td>基准</td><td>无 ND 时快门/光圈/ISO 记录</td><td>曝光表</td></tr><tr><td>实际档位</td><td>每片 ND 的减光量有记录</td><td>实拍对照</td></tr><tr><td>暗角</td><td>广角四角不明显变暗</td><td>白墙测试</td></tr><tr><td>运动</td><td>快门保持 1/50 附近</td><td>看运动模糊</td></tr></tbody></table></div>

<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 快门 1/50、光圈 f/2.8 是先定死的。</li><li><strong>2.</strong> 环境 EV 有测光读数，不是估的。</li><li><strong>3.</strong> 算出的档数与实际 ND 一致，换后曝光落在目标内。</li></ul>

<ul><li>快门 1/50、光圈 f/2.8 是先定死的。</li><li>环境 EV 有测光读数，不是估的。</li><li>算出的档数与实际 ND 一致，换后曝光落在目标内。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>用现有器材做 60 秒测试，只测“先定 1/50 和 f/2.8”；记下两个数字：一个是你需要的，一个是器材实际给出的。</p>



<figure class="article-photo" data-media-id="photo-tools-post-production-equipments-1-due-process-production" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-post-production-equipments-1-due-process-production-400.webp 640w, /assets/media/derived/photo-tools-post-production-equipments-1-due-process-production-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-post-production-equipments-1-due-process-production-800.webp" alt="ND 计算：大光圈白天怎么曝光 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="851" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：ND 计算：大光圈白天怎么曝光。 <span class="media-credit">摄影：Michelle Fequiere-Weston · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-nintendo-switch-console-docked-wjoyconrb" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-nintendo-switch-console-docked-wjoyconrb-400.webp 640w, /assets/media/derived/photo-tools-nintendo-switch-console-docked-wjoyconrb-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-nintendo-switch-console-docked-wjoyconrb-800.webp" alt="ND 计算：大光圈白天怎么曝光 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="731" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：ND 计算：大光圈白天怎么曝光。 <span class="media-credit">摄影：Evan-Amos · Public Domain · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [没有灯怎么拍](https://tvcn.org/article/method-no-light/)，下游读 [ND 滤镜：白天大光圈怎么拍](https://shoot.tvcn.org/article/nd-filter/)，横向读 [开机曝光检查：波形、斑马、假色](https://tools.tvcn.org/article/exposure-check/)。

## 参考与延伸阅读

- [S23] [SMPTE：标准入口](https://www.smpte.org/standards) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（SMPTE 标准入口，不是具体机型参数）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
<!-- SOURCES_END -->

