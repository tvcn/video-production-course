---
id: animation.stop-motion.armature
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.stop-motion.armature
translation_status: source
title: 人偶骨架：能站住才能演
summary: 定格人偶先能站住、能走、能重复，再谈表演；骨架软，拍十帧就塌。
slug: armature
aliases:
- armature
canonical_site: animation
canonical_path: /article/armature/
status: published
diagram: /images/diagrams/zh/armature.svg
diagram_alt: 人偶骨架：能站住才能演的结构示意图。
diagram_caption: 看“先让人偶站 10 秒不晃”和“再走 3 步不塌”两处，核对本页“定格人偶先能站住、能走、能重复，再谈表演”是否在同一次回放里成立；只说有变化不算通过。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 动画组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.pipeline.asset-handoff, animation.3d.blockout, formats.documentary.documentary-template]
source_kind: sourced
sources:
- S50
- S62
- S12
- S63
---
<!-- DEEP_DIVE_START -->
<p>定格骨架先测三个动作：站立不晃、抬手不软、坐下不塌。关节用金属骨架加硅胶垫，脚底加大接触面；不要先做手指，先把重心和膝盖做稳。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="armature-core">
  <img src="/images/diagrams/zh/armature.svg" alt="人偶骨架：能站住才能演的结构示意图。">
  <figcaption>看“先让人偶站 10 秒不晃”和“再走 3 步不塌”两处，核对本页“定格人偶先能站住、能走、能重复，再谈表演”是否在同一次回放里成立；只说有变化不算通过。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-armature-deep-check">
  <img src="/images/diagrams/zh/animation-armature-check-zh.svg" width="1280" height="720" alt="人偶骨架：能站住才能演 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先让人偶站 10 秒不晃；再走 3 步不塌。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：每一帧都用手碰模型前，先想“它会不会倒”

结论：定格人偶先能站住、能走、能重复，再谈表演；骨架软，拍十帧就塌。

<p><strong>骨架先保“能站稳”，再保“能表演”</strong></p>
<p>每一帧都用手碰模型前，先想“它会不会倒”；拍一条测试，逐帧看支点有没有滑。</p>

<p><strong>骨架绑定：先做“极限测试”，再开始动画</strong></p>
<p>绑定不是把骨骼连上就结束。动画师一拉，问题才出现：肘部塌陷、膝盖反转、肩膀穿模。绑定交付前必须做一组极限姿势测试，不合格不进入动画。</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>测试</th><th>动作</th><th>通过标准</th></tr></thead><tbody>
<tr><td>肩</td><td>手臂上举 180°</td><td>腋下不塌，衣服不穿</td></tr>
<tr><td>肘</td><td>弯曲 140°</td><td>体积保持，无糖纸扭曲</td></tr>
<tr><td>膝</td><td>深蹲 + 反向</td><td>膝盖不反折，脚不滑</td></tr>
<tr><td>脊柱</td><td>扭转 + 侧弯</td><td>胸腔和骨盆过渡自然</td></tr>
</tbody></table></div>
<h3>项目级检查</h3>
<ol><li>控制器命名统一：左/右、FK/IK、镜像规则写在一页纸上，动画师不猜。</li><li>锁定不该动的轴，隐藏不用的控制器；能误触的绑定一定会被误触。</li><li>每个极限姿势存一张截图，作为绑定验收附件；口头说“能用”不算。</li><li>蒙皮权重先做关节，再做肌肉；一次刷全身，问题会互相掩盖。</li></ol>
<p>如果项目周期少于 3 天，不要做电影级面部绑定；用简化面部控制器，把时间留给表演和渲染。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先让人偶站 10 秒不晃，再走 3 步不塌；关节用金属骨架，脚底加配重 | 骨架不是越硬越好。太硬动作会像机器人；需要弯曲的位置留一点软，承受重量的位置加硬 |
| 现场条件 | 现场做法：先让人偶站 10 秒不晃 | 别让骨架软；拍十帧就会塌 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>骨架不是越硬越好。太硬动作会像机器人；需要弯曲的位置留一点软，承受重量的位置加硬。</p>

## 怎么做

<p>先让人偶站 10 秒不晃，再走 3 步不塌；关节用金属骨架，脚底加配重。</p>

<ol><li>先让人偶站 10 秒不晃。</li><li>再走 3 步不塌。</li><li>关节用金属骨架，脚底加配重。</li></ol>

## 完整例子

条件：定格人偶先能站住、能走、能重复

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 先让人偶站 10 秒不晃 | 人偶能站 10 秒不晃，脚底有配重。 |
| 2 | 再走 3 步不塌 | 走 3 步不塌，关节没有突然锁死。 |
| 3 | 关节用金属骨架，脚底加配重 | 同一姿势拍十帧，位置没有漂移。 |

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、10、10、2、3、3 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 骨架不是越硬越好。太硬动作会像机器人 | 先让人偶站 10 秒不晃。 | 再走 3 步不塌。 | 人偶能站 10 秒不晃，脚底有配重。 |
| 别让骨架软；拍十帧就会塌。 | 关节用金属骨架，脚底加配重。 | 只做到“人偶能站 10 秒不晃 | 走 3 步不塌，关节没有突然锁死。 |
| 定格人偶先能站住、能走、能重复 | 每一帧都用手碰模型前，先想“它会不会倒” | 别让骨架软；拍十帧就会塌。 | 同一姿势拍十帧，位置没有漂移。 |

## 失败与修复

<p>别让骨架软；拍十帧就会塌。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“人偶能站 10 秒不晃，脚底有配重”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“走 3 步不塌，关节没有突然锁死”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别让骨架软；拍十帧就会塌。</li></ul>

## 可复用产出

<a href="../../assets/templates/armature-record.zh.md" download>下载人偶骨架：能站住才能演工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“骨架不是越硬越好。太硬动作会像机器人”，优先动作是“先让人偶站 10 秒不晃。”，验证时看“人偶能站 10 秒不晃，脚底有配重。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“先让人偶站 10 秒不晃。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 人偶能站 10 秒不晃，脚底有配重。</li><li><strong>2.</strong> 走 3 步不塌，关节没有突然锁死。</li><li><strong>3.</strong> 同一姿势拍十帧，位置没有漂移。</li></ul>

<ul><li>人偶能站 10 秒不晃，脚底有配重。</li><li>走 3 步不塌，关节没有突然锁死。</li><li>同一姿势拍十帧，位置没有漂移。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>条件：一个定格人偶和 10 帧测试段。动作：不用手扶连拍 10 帧行走。通过信号：人偶自己站住，重心不塌。失败现象：骨架软，拍到第六帧就倒，表演无从谈起。下一步：先加固骨架，重拍 10 帧站立测试。</p>



<figure class="article-photo" data-media-id="photo-animation-the-storyboard-tool-in-celtx" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-the-storyboard-tool-in-celtx-400.webp 640w, /assets/media/derived/photo-animation-the-storyboard-tool-in-celtx-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-the-storyboard-tool-in-celtx-800.webp" alt="人偶骨架：能站住才能演 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：人偶骨架：能站住才能演。 <span class="media-credit">摄影：Drivethru70 · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-24" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-24-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-24-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-24-800.webp" alt="人偶骨架：能站住才能演 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：人偶骨架：能站住才能演。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [对白潜台词：一个人也能演](https://story.tvcn.org/article/deep-dialogue-subtext/)，下游读 [CG 合成：光、影、雾一起对](https://post.tvcn.org/article/cg-integration/)，横向读 [定格布景：尺度与透视线](https://animation.tvcn.org/article/stop-motion-set/)。

## 参考与延伸阅读

- [S50] [Kodak：动态影像](https://www.kodak.com/en/motion/home) — 2026-11-26 访问。用于核对「骨架先保“能站稳”，再保“能表演”」一节的术语/方法/规则（Kodak 胶片与动态影像资料，不是数码参数）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261213030512/https://www.kodak.com/en/motion/home/)
- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「骨架绑定：先做“极限测试”，再开始动画」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S12] [Britannica：动画](https://www.britannica.com/art/animation) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（Britannica 动画史条目，不是软件手册）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261118021235/https://www.britannica.com/art/animation)
<!-- SOURCES_END -->

