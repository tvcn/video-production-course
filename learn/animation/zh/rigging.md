---
id: animation.3d.rigging
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.3d.rigging
translation_status: source
title: 绑定：让关节能转
summary: 绑定先让关节转得对，再让皮肤变形好看；转不动，权重再细也没用。
slug: rigging
aliases:
- rigging
canonical_site: animation
canonical_path: /article/rigging/
status: published
diagram: /images/diagrams/zh/rigging.svg
diagram_alt: 绑定：让关节能转的结构示意图。
diagram_caption: 看“先先转肩、肘、膝三个关节，各拍 10 帧”和“如果网格塌陷，先调权重，不要加更多骨骼”两处；回放时把这两处放回“绑定：让关节能转”的完整过程里复核，只有看到可观察变化才算通过。
difficulty: beginner
stage: field-note
format: handbook
deep_minutes: 8
depth: deep
authors:
- TVCN 动画组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [animation.2d.run-cycle, animation.stop-motion.stop-motion, formats.documentary.documentary-template]
sources:
- S62
- S59
test_context: 复核环境：Windows 11；Blender 4.x / After Effects 2025 公开流程；不声称所有版本一致。
known_failures: 已知失败：插件/版本差异导致绑定或渲染失败；字体授权与素材版权需单独核对。
verified: 2026-11-22
source_kind: sourced
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "keyframes", "generation"]
---
<p>绑定先保证三个基本动作：肘和膝能单向弯、肩能抬起、头能转。每个关节设限位，再做权重测试；不要先加几十根控制棒。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="rigging-core">
  <img src="/images/diagrams/zh/rigging.svg" alt="绑定：让关节能转的结构示意图。">
  <figcaption>看“先先转肩、肘、膝三个关节，各拍 10 帧”和“如果网格塌陷，先调权重，不要加更多骨骼”两处；回放时把这两处放回“绑定：让关节能转”的完整过程里复核，只有看到可观察变化才算通过。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-rig-handoff-core">
  <img src="/images/diagrams/zh/deep-rig-handoff.svg" width="1280" height="720" alt="绑定：让关节能转与绑定交接：把“能拉”做成“能交”的对照示意图。">
  <figcaption>对照<a href="https://learn.tvcn.org/article/deep-rig-handoff/">绑定交接：把“能拉”做成“能交”</a>：看绑定交接怎么把“能拉”做成“能交”；再回本页核自己的关节是不是先转对了，权重再细但关节转不动就没用。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>绑定先让关节转得对，再让皮肤变形好看；转不动，权重再细也没用。</strong></p>

## 关节能转，权重不撕

<p>用极限姿势测试：抬手过头、深蹲、转身。看腋下、膝盖和胯部是否撕裂；撕裂处先修权重，不要用修正形态硬盖。</p>

## 适用范围与边界

<p>绑定不是越复杂越专业。一个能稳定完成片中动作的简单骨架，胜过一个功能多但每次都炸的复杂 rig。</p>
<ul><li>别用加骨骼解决塌陷；权重没调对，骨头越多越乱</li></ul>

## 操作步骤

<ol><li>先转肩、肘、膝三个关节，各拍 10 帧。</li><li>如果网格塌陷，先调权重，不要加更多骨骼。</li><li>三个关节都能转到极限再进动画。</li></ol>

## 完整例子

下面用“绑定：让关节能转”走一遍编辑演练：场景为 TVCN 自拟，不是客户委托，也不是实测数据。肩、肘、膝 3 个关节各转 10 帧（共 30 帧），塌陷处只调 1 组权重不加骨骼，留 1 个 rig 版本号。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 转肩、肘、膝 3 个关节，各录 10 帧 | 3 个关节共 30 帧，各到 1 次极限 |
| 2 | 塌陷处只调 1 组权重，不加骨骼 | 0 根新骨骼，塌陷在 1 组权重后消失 |
| 3 | 回放 30 帧，逐帧找 1 个夹面首帧 | 30 帧里 0 处撕裂，夹面可定位到 1 帧 |
| 4 | 留 1 个 rig 版本号，交 1 位动画师打开 | 对方按 1 个版本号取到同一套 3 关节 |

失败对照：第 2 步若加 2 根骨骼盖塌陷，30 帧回放会出现新的夹面；减回 0 根新骨骼，只改 1 组权重再放 30 帧。

## 可复用产出

<a href="../../assets/templates/rigging-record.zh.md" download>下载绑定：让关节能转工作记录模板（Markdown）</a>

## 验收

<ul><li>肩、肘、膝三个关节都能转到极限，网格没有塌陷。</li><li>塌陷处先调权重，不是靠加骨骼盖住。</li><li>十帧旋转回放，皮肤没有突然的撕裂或夹面。</li></ul>

## 深读
<p><strong>约 8 分钟。</strong> 这一节不重复前面的做法，只补三个东西：两种条件、一个反例、一个可复用模型；读完能判断什么时候换做法。</p>
### 条件 A：简单角色/少控制器
<p>简单角色不需要全套面部控制器；先把身体四个点做好：重心、脚、手、头。重心控制器决定角色往哪倒，脚决定接触，手决定抓取，头决定看。四个点能动，角色就能演大部分镜头。</p><p>控制器越少，动画师越敢用。给每个控制器一个清楚的名字和颜色，不要用默认名；默认名在交接时没人知道。简单绑定也要做一次极限测试：每个关节转到最大，看有没有穿模。</p>
### 条件 B：复杂角色/面部
<p>复杂角色要分层：身体、手指、面部、服装、道具各一层控制器；不要让所有控制器挤在一个面板。动画师需要的是“快速找到”，不是“全部看见”。每层只暴露常用的 5–8 个控制器，其余收进次级面板。</p><p>面部绑定要先做“表情范围表”：这个角色能做什么、不能做什么；不能做的用动画/贴图/镜头解决，不要硬绑。绑定不是越全越好，是越可预测越好。</p>
### 反例：所有控制器在一层
<p>一个角色的控制器全部摊在一个面板，手指 30 个、面部 60 个、身体 20 个。动画师每次要抓一个手指，都要在面板里找半天；做了三天，开始用表情代替手指，角色变得不会拿东西。</p><p>修法不是删控制器，是分组：常用一组、次级一组、调试一组；常用组只留 8 个。分组不是省事，是让动画师把注意力放在表演，不放在找按钮。</p>
### 可复用模型
<p><strong>控制地图 → 极限测试 → 命名 → 交接。</strong> 先画控制地图，再做极限测试，再统一命名，最后写交接说明。四步都在，绑定才是资产，不是某个人的记忆。</p><p>交接时让另一个动画师不看说明先做三个动作：抓、走、看；做不出来，说明绑定或命名有问题。绑定不是给自己用的，是给下一个人用的。</p>
<!-- DEEP_DIVE_END -->

<figure class="article-photo" data-media-id="photo-animation-quantic-dream-mocap-studio-david-cage" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-quantic-dream-mocap-studio-david-cage-400.webp 640w, /assets/media/derived/photo-animation-quantic-dream-mocap-studio-david-cage-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-quantic-dream-mocap-studio-david-cage-800.webp" alt="绑定：让关节能转 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="858" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：绑定：让关节能转。 <span class="media-credit">摄影：FR · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「关节能转，权重不撕」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
