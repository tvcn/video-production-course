---
id: animation.3d.blockout
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.3d.blockout
translation_status: source
title: Blockout：先定比例和机位
summary: Blockout 先定比例、机位和时长，不建模细节；这一步错了，后面全返工。
slug: blockout
aliases:
- blockout
canonical_site: animation
canonical_path: /article/blockout/
status: published
diagram: /images/diagrams/zh/blockout.svg
diagram_alt: Blockout：先定比例和机位的结构示意图。
diagram_caption: 看“用盒子人定比例：头、胸、骨盆三块”和“先锁机位和 10 秒时长”两处；复测“Blockout：先定比例和机位”时逐项对照这两处，别用“看起来差不多”代替结果。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 动画组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [animation.deep.deep-2d-layer-depth, animation.deep.deep-3d-light-material, formats.documentary.documentary-template]
depth: deep
deep_minutes: 6
source_kind: sourced
sources:
- S62
- S59

content_type: practical-guide
formats: ["animation-comic"]
stages: ["keyframes"]
---
<p>Blockout 只解决三件事：角色和场景的比例、摄影机放在哪、动作占多少时间。用球体、方块和简单道具，不要先做细节。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="blockout-core">
  <img src="/images/diagrams/zh/blockout.svg" alt="Blockout：先定比例和机位的结构示意图。">
  <figcaption>看“用盒子人定比例：头、胸、骨盆三块”和“先锁机位和 10 秒时长”两处；复测“Blockout：先定比例和机位”时逐项对照这两处，别用“看起来差不多”代替结果。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="3d-pipeline-core">
  <img src="/images/diagrams/zh/3d-pipeline.svg" width="1280" height="720" alt="Blockout：先定比例和机位与3D 动画管线：从 blockout 到渲染的对照示意图。">
  <figcaption>对照<a href="https://learn.tvcn.org/article/3d-pipeline/">3D 动画管线：从 blockout 到渲染</a>：看 Blockout 作为管线第一道门要交出什么；再回本页核自己的比例、机位和时长是不是先定下来，先做细节就是返工的开始。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>Blockout 先定比例、机位和时长，不建模细节；这一步错了，后面全返工。</strong></p>

## 先定比例、机位和时间

<p>先出一版没有材质和灯光的 playblast，检查剪影和构图；如果这一版看不懂，后面加细节也不会突然看懂。</p>

## Blockout 只看三件事

<p>Blockout 不是低模预览，是决定比例、机位和镜头顺序。用灰模或胶囊人，先不做材质和灯光；这三件事定错，后面全部返工。</p>
<ol><li>比例：人物与场景的高度关系用已知尺寸对照，不要凭感觉拉。</li><li>机位：先定焦段和高度，再定运动；一个镜头只解决一个空间关系。</li><li>顺序：按剪接点排镜头，不按制作方便排；先做能看懂故事的版本。</li></ol>
<p>验收：把 blockout 连起来放一遍，关掉所有材质，仍能看懂“谁在哪、要做什么”。看不懂，先改机位，不要进动画。</p>

## 适用范围与边界

<p>Blockout 不是低模成品。不要在这里纠结脸和布料；但比例、重心和机位必须已经成立。</p>
<ul><li>别在机位没锁时做表演；一定返工</li></ul>

## 操作步骤

<ol><li>用盒子人定比例：头、胸、骨盆三块。</li><li>先锁机位和 10 秒时长。</li><li>比例和机位确认后再进建模。</li></ol>

## 完整例子

下面用“Blockout：先定比例和机位”走一遍编辑演练：场景为 TVCN 自拟，不是客户委托，也不是实测数据。盒子人 3 块（头、胸、骨盆），锁 1 个机位与 10 秒时长，按 4 个剪接点排镜。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 用盒子人定 3 块比例：头、胸、骨盆各 1 块 | 3 块比例在 1 张截图里能读出高矮关系 |
| 2 | 锁 1 个机位与 10 秒时长，存 1 张参数截图 | 10 秒与机位参数各有 1 份记录 |
| 3 | 按 4 个剪接点排镜，不按制作方便排 | 4 个镜头连成 10 秒，顺序可复述 |
| 4 | 比例和机位确认后才进 1 版建模 | 最终镜头与 blockout 机位 0 处偏差 |
| 5 | 请 1 位没参与的人看 10 秒 playblast | 对方 1 遍说出 3 块比例与 4 个镜头顺序 |

失败对照：第 2 步若机位没锁就做表演，10 秒时长与机位 2 项都会返工；退回锁 1 个机位并留 1 张参数截图，再排 4 个镜头。

## 可复用产出

<a href="../../assets/templates/blockout-record.zh.md" download>下载Blockout：先定比例和机位工作记录模板（Markdown）</a>

## 验收

<ul><li>盒子人能看出头、胸、骨盆三块比例。</li><li>机位和 10 秒时长已经锁死，有截图和参数。</li><li>最终镜头与 blockout 机位一致，没有中途换构图。</li></ul>

## 深读
<p><strong>约 6 分钟。</strong> blockout 不是草稿，是用最简单的形体决定镜头里发生什么。</p>
### 比例和机位先定
<p>用方盒代表人、门、桌，先定高度和距离；人和门的关系不对，后面建模再准也没用。用实际焦距看一遍，不要用广角把问题藏起来。</p><p>机位定三个：主镜头、反打、一个细节；三个都能讲清空间，再往下做。</p>
### 走位用时间画
<p>不要只摆一个姿势；用简单的代理人物走一遍，标出起点、转折、终点。每段时间写一个动作，不要写“走过去”。</p><p>用手机拍一版真人走位，和 blockout 对比；真人做不到的，动画也会假。</p>
### 灰模只解决三件事
<p>空间、比例、运动；材质、灯光、细节都不属于 blockout。灰模阶段加材质，只会让你舍不得改结构。</p><p>blockout 通过的标准：静音看一遍，能说出谁在哪、要做什么、什么挡着他。</p>
### 五分钟练习：一个房间三个机位
<p>搭一个房间，放一个人和一件障碍物；摆三个机位，每个机位只解决一个信息。用灰模渲染三张，不许加材质。</p><p>把三张给一个人看，问他“他想去哪、什么挡着他”；答不出，改机位，不要改模型。</p>
### 什么时候算 blockout 通过
<p>静音播放，一个没看过剧本的人能说出谁在哪、想做什么、什么挡着他、镜头为什么在这个位置；四项都答对，blockout 才算通过。</p><p>如果答不出，先改机位和走位，不要加模型细节。细节会让问题更难看见，不会让问题消失。</p>
### Blockout，十项检查
<ul><li>方盒定人和门的高度</li><li>先定距离关系</li><li>用实际焦距看构图</li><li>主镜头反打细节三个机位</li><li>代理人物走一遍</li><li>标出起点转折终点</li><li>每段写一个动作</li><li>手机拍真人走位对比</li><li>灰模不加材质灯光</li><li>静音能说出谁在哪要做什么</li></ul><p>blockout 的唯一任务，是让后面的人不用猜空间。</p>
<!-- DEEP_DIVE_END -->

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-8" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-8-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-8-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-8-800.webp" alt="Blockout：先定比例和机位 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：Blockout：先定比例和机位。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-29" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-29-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-29-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-29-800.webp" alt="Blockout：先定比例和机位 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：Blockout：先定比例和机位。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「先定比例、机位和时间」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「Blockout 只看三件事」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
