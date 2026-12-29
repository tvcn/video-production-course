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
diagram_caption: 看“先让人偶站 10 秒不晃”和“再走 3 步不塌”两处；把这两处放进“人偶骨架：能站住才能演”的验收表，确认同时成立再勾选通过。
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
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "keyframes", "generation"]
---
<p>定格骨架先测三个动作：站立不晃、抬手不软、坐下不塌。关节用金属骨架加硅胶垫，脚底加大接触面；不要先做手指，先把重心和膝盖做稳。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="armature-core">
  <img src="/images/diagrams/zh/armature.svg" alt="人偶骨架：能站住才能演的结构示意图。">
  <figcaption>看“先让人偶站 10 秒不晃”和“再走 3 步不塌”两处；把这两处放进“人偶骨架：能站住才能演”的验收表，确认同时成立再勾选通过。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-armature-deep-check">
  <img src="/images/diagrams/zh/animation-armature-check-zh.svg" width="1280" height="720" alt="人偶骨架：能站住才能演 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>定格人偶先能站住、能走、能重复，再谈表演；骨架软，拍十帧就塌。</strong></p>

## 骨架先保“能站稳”，再保“能表演”

<p>每一帧都用手碰模型前，先想“它会不会倒”；拍一条测试，逐帧看支点有没有滑。</p>

## 骨架绑定：先做“极限测试”，再开始动画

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

## 适用范围与边界

<p>骨架不是越硬越好。太硬动作会像机器人；需要弯曲的位置留一点软，承受重量的位置加硬。</p>
<ul><li>别让骨架软；拍十帧就会塌</li></ul>

## 操作步骤

<ol><li>先让人偶站 10 秒不晃。</li><li>再走 3 步不塌。</li><li>关节用金属骨架，脚底加配重。</li></ol>

## 完整例子

<p>测试动作通过标准 肩手臂上举 180°腋下不塌，衣服不穿 肘弯曲 140°体积保持，无糖纸扭曲 膝深蹲 + 反向膝盖不反折，脚不滑 脊柱扭转 + 侧弯胸腔和骨盆过渡自然 项目级检查 控制器命名统一：左/右、FK/IK、镜像规则写在一页纸上，动画师不猜。锁定不该动的轴，隐藏不用的控制器；能误触的绑定一定会被误触。每个极限姿势存一张截图，作为绑定验收附件；口头说“能用”不算。蒙皮权重先做关节，再做肌肉；一次刷全身，问题会互相掩盖。</p>

## 可复用产出

<a href="../../assets/templates/armature-record.zh.md" download>下载人偶骨架：能站住才能演工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 人偶能站 10 秒不晃，脚底有配重。 | 通过/不通过，记日期 |
| 检查 2 | 走 3 步不塌，关节没有突然锁死。 | 通过/不通过，记日期 |
| 检查 3 | 同一姿势拍十帧，位置没有漂移。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S50] [Kodak：动态影像](https://www.kodak.com/en/motion/home) — 2026-11-26 访问。用于核对「骨架先保“能站稳”，再保“能表演”」一节的术语/方法/规则（Kodak 胶片与动态影像资料，不是数码参数）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261213030512/https://www.kodak.com/en/motion/home/)
- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「骨架绑定：先做“极限测试”，再开始动画」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S12] [Britannica：动画](https://www.britannica.com/art/animation) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Britannica 动画史条目，不是软件手册）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261118021235/https://www.britannica.com/art/animation)

<!-- SOURCES_END -->
