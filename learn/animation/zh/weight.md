---
id: animation.principles.weight
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.principles.weight
translation_status: source
title: 重量：落地的加速度
summary: 重量不在姿势，在落地那几帧的加减速；没有加速度，一切像气球。
slug: weight
aliases:
- weight
canonical_site: animation
canonical_path: /article/weight/
status: published
diagram: /images/diagrams/zh/weight.svg
diagram_alt: 重量：落地的加速度的结构示意图。
diagram_caption: 看“落地前 2 帧加速”和“接触后 2 帧停住，再 3 帧回弹”两处，核对本页“重量不在姿势，在落地那几帧的加减速”是否在同一次回放里成立；只说有变化不算通过。
difficulty: beginner
stage: field-note
format: handbook
deep_minutes: 8
depth: deep
authors:
- TVCN 动画组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [animation.2d.2d-animation, animation.2d.2d-camera, formats.documentary.documentary-template]
sources:
- S12
- S62
source_kind: sourced
content_type: practical-guide
---
<p>动画里的重量不是把角色画胖。看三处：脚是否压住地面、膝盖是否弯曲、动作启动和停止是否有延迟。重物起步慢、停下也慢；轻物起步快、停得急。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="weight-core">
  <img src="/images/diagrams/zh/weight.svg" alt="重量：落地的加速度的结构示意图。">
  <figcaption>看“落地前 2 帧加速”和“接触后 2 帧停住，再 3 帧回弹”两处，核对本页“重量不在姿势，在落地那几帧的加减速”是否在同一次回放里成立；只说有变化不算通过。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="animation-timing-core">
  <img src="/images/diagrams/zh/animation-timing.svg" width="1280" height="720" alt="重量：落地的加速度与动画的时间感：两张原画之间，决定重量的对照示意图。">
  <figcaption>对照<a href="https://animation.tvcn.org/article/animation-timing/">动画的时间感：两张原画之间，决定重量</a>：看“两条时间轨使用相同的总距离和采样帧”，再回本页核“重量不在姿势，在落地那几帧的加减速”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：做搬箱测试：同一个人搬空箱和满箱

结论：重量不在姿势，在落地那几帧的加减速；没有加速度，一切像气球。

<p><strong>重量靠“支撑”和“延迟”</strong></p>
<p>做搬箱测试：同一个人搬空箱和满箱，身体前倾、呼吸、脚步频率都要不同；只改箱子颜色，观众不会信。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：落地前 2 帧加速，接触后 2 帧停住，再 3 帧回弹；给重物加 1 到 2 帧延迟 | 重量不是慢动作。所有动作都放慢，只会像水下；重的是加速和减速的曲线 |
| 现场条件 | 现场做法：落地前 2 帧加速 | 别只画姿势不画加减速；姿势再重，落地还是像气球 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>重量不是慢动作。所有动作都放慢，只会像水下；重的是加速和减速的曲线。</p>

## 怎么做

<p>落地前 2 帧加速，接触后 2 帧停住，再 3 帧回弹；给重物加 1 到 2 帧延迟。</p>

<ol><li>落地前 2 帧加速。</li><li>接触后 2 帧停住，再 3 帧回弹。</li><li>给重物加 1 到 2 帧延迟，让重量落在接触之后。</li></ol>

## 完整例子

条件：TVCN 编写的演练，不是客户案例或实测。同 1 个角色搬空箱与满箱 2 版，落地前 2 帧加速、接触后 2 帧停、3 帧回弹，满箱比空箱多 1 帧延迟。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 同 1 个角色搬空箱与满箱 2 版，各录 1 遍 | 2 版可并排看，只差 1 个重量条件 |
| 2 | 落地前 2 帧加速，接触后 2 帧停住 | 2 加 2 共 4 帧在落地点可数 |
| 3 | 停住后再做 3 帧回弹 | 3 帧回弹在后 1 段可见，接触点 0 位移 |
| 4 | 满箱比空箱多 1 帧延迟 | 2 版相差 1 帧，重量落在接触之后 |
| 5 | 遮住姿势只看落地点，放 2 版 | 2 版落地的 4 帧节奏不同，重量仍可感 |

失败对照：第 4 步若把 2 版都放慢 2 倍，重量变成水下感；回到接触后 2 帧停加 3 帧回弹，只给满箱多 1 帧延迟。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、2、2、2、3、1 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 重量不是慢动作。所有动作都放慢，只会像水下 | 落地前 2 帧加速。 | 接触后 2 帧停住，再 3 帧回弹。 | 落地前有加速，接触后有停顿和回弹。 |
| 别只画姿势不画加减速；姿势再重，落地还是像气球。 | 给重物加 1 到 2 帧延迟，让重量落在接触之后。 | 只做到“落地前有加速 | 重物比轻物多 1 到 2 帧延迟，重量有差别。 |
| 重量不在姿势 | 做搬箱测试：同一个人搬空箱和满箱 | 别只画姿势不画加减速；姿势再重，落地还是像气球。 | 遮住姿势只看落地点，仍能感到重量。 |

## 失败与修复

<p>别只画姿势不画加减速；姿势再重，落地还是像气球。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“落地前有加速，接触后有停顿和回弹”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“重物比轻物多 1 到 2 帧延迟，重量有差别”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别只画姿势不画加减速；姿势再重，落地还是像气球。</li></ul>

## 可复用产出

<a href="../../assets/templates/weight-record.zh.md" download>下载重量：落地的加速度工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 验收

<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 落地前有加速，接触后有停顿和回弹。</li><li><strong>2.</strong> 重物比轻物多 1 到 2 帧延迟，重量有差别。</li><li><strong>3.</strong> 遮住姿势只看落地点，仍能感到重量。</li></ul>

<ul><li>落地前有加速，接触后有停顿和回弹。</li><li>重物比轻物多 1 到 2 帧延迟，重量有差别。</li><li>遮住姿势只看落地点，仍能感到重量。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>条件：同一个人搬空箱和满箱。动作：只改落地那几帧的加减速，看身体前倾、呼吸、脚步频率。通过信号：满箱的落地减速明显慢于空箱。失败现象：没有加速度，两个箱子都像气球。下一步：删掉中间姿势，重画满箱的落地减速帧。</p>

<!-- DEEP_DIVE_START -->
## 深读
<p><strong>约 8 分钟。</strong> 这一节不重复前面的做法，只补三个东西：两种条件、一个反例、一个可复用模型；读完能判断什么时候换做法。</p>
### 条件 A：小重量/轻物件
<p>轻物件不是“没有重量”，是“重量小到能被风、呼吸和手指改变”。纸、杯子、衣角、头发，落地前会飘，落地后会停；动画要让“飘”和“停”之间有清楚的接触帧。没有接触帧，观众觉得物件在飘。</p><p>轻物件的关键是“二次动作”：主体落下后，边缘还在动一下。纸张落地后角翘一下，杯子放下后水面晃一下。二次动作让重量有余波，不是硬停。</p>
### 条件 B：大重量/角色
<p>大重量不是“动作慢”，是“身体必须先承受，再移动”。角色搬重物，先屈膝、再抓、再起身；起身时重心先过脚，物件才离地。没有“承受”帧，角色像在提一个空箱子。</p><p>大重量的落地要有“压缩—回弹—稳定”：脚接触地面，身体下沉一帧，再回弹，再稳定。只做下沉不做回弹，像陷进地；只做回弹不做下沉，像踩弹簧。</p>
### 反例：有弹跳，没有接触
<p>一个球从桌上落下，动画给了很漂亮的弹跳曲线，但球在接触桌面前一帧就开始上升。观众说不出哪里不对，只觉得“假”。问题不是曲线，是缺少接触帧。</p><p>修法不是把弹跳调低，而是在接触点加 1–2 帧压缩：球先扁，再弹。压缩帧让观众相信地面存在；没有地面，弹跳只是上下移动。</p>
### 可复用模型
<p><strong>预备 → 接触 → 压缩 → 回弹 → 稳定。</strong> 五帧组决定重量。预备让身体知道要动，接触让地面存在，压缩让重量可见，回弹让材料有弹性，稳定让动作结束。</p><p>做完拍一遍，关掉音乐看：如果只看轮廓也能说出物件有多重，重量就成立；如果必须靠音效，动作还没做完。</p>
<!-- DEEP_DIVE_END -->

<figure class="article-photo" data-media-id="photo-animation-tabproduction-studios-crew-at-twanno-screening" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-tabproduction-studios-crew-at-twanno-screening-400.webp 640w, /assets/media/derived/photo-animation-tabproduction-studios-crew-at-twanno-screening-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-tabproduction-studios-crew-at-twanno-screening-800.webp" alt="重量：落地的加速度 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：重量：落地的加速度。 <span class="media-credit">摄影：Tabproduction Studios · CC BY 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
上游读 [新闻视频：现场、二手信源与核实](https://context.tvcn.org/article/news-video/)，下游读 [企业宣传拉片：六个段落怎么落地](https://formats.tvcn.org/article/corporate-video-breakdown/)，横向读 [十二原则：别一次全用](https://animation.tvcn.org/article/animation-principles/)。

## 参考与延伸阅读

- [S12] [Britannica：动画](https://www.britannica.com/art/animation) — 2026-11-26 访问。用于核对「重量靠“支撑”和“延迟”」一节的术语/方法/规则（Britannica 动画史条目，不是软件手册）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261118021235/https://www.britannica.com/art/animation)
- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)

<!-- SOURCES_END -->


