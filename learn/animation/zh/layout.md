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
diagram_caption: 看“交付前锁三样：机位、角色比例、资产版本三项都锁死并有版本号”和“在文件头写版本号”两处；检查“Layout：镜头与资产交接”时以这两处为必查项，结论写清通过还是回到对应步骤。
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
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "keyframes", "generation"]
---
<p>三维 Layout 不是摆好看。先画地面线、摄影机高度和焦距，再放角色；三者一定，空间才成立。角色比例错了，后面动画再顺也像贴纸。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="layout-core">
  <img src="/images/diagrams/zh/layout.svg" alt="Layout：镜头与资产交接的结构示意图。">
  <figcaption>看“交付前锁三样：机位、角色比例、资产版本三项都锁死并有版本号”和“在文件头写版本号”两处；检查“Layout：镜头与资产交接”时以这两处为必查项，结论写清通过还是回到对应步骤。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-layout-deep-check">
  <img src="/images/diagrams/zh/animation-layout-check-zh.svg" width="1280" height="720" alt="Layout：镜头与资产交接 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>Layout 把机位、比例、资产版本锁死，再交给动画；交接不清，动画师只能猜。</strong></p>

## Layout 先定“摄影机与地面”

<p>用简单方块做一版 playblast，检查遮挡和剪影；不要先做细节。</p>

## Layout：把“镜头”变成可交接的空间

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

## 适用范围与边界

<p>Layout 不是最终镜头。它允许粗糙，但摄影机、比例和时间必须已经定下；这三项后面改，成本最高。</p>
<ul><li>别在 layout 里留活机位；动画一开做，改机位就是返工</li></ul>

## 操作步骤

<ol><li>交付前锁三样：机位、角色比例、资产版本。</li><li>在文件头写版本号。</li><li>动画师按 layout 做，不自行改机位。</li></ol>

## 常见错误

<p>这里的常见错误是跳过「机位、角色比例、资产版本三项都锁死并有版本号」。一旦失败，回到上一步重做，不要用剪辑或说明补漏洞。</p>

## 完整例子

<p>交付必须写清常见缺失 摄影机焦距、机位、运动路径、帧数只有一张构图，没有运动 角色站位、朝向、视线、比例和场景比例不一致 环境可动道具、遮挡关系前景挡住主体 时间镜头时长、关键动作节拍动画师自己猜节奏 项目级检查 每个镜头先做灰度 blockout，确认剪影和空间关系，再进细节。摄影机运动用 3 个关键帧标出起点、中段、终点；不要只给“推近”。角色脚底与地面接触要标出来；悬空是 layout 最常见的穿帮。把镜头号和资产名对应表交给动画、灯光、合成，避免同名资产覆盖。</p>

## 可复用产出

<a href="../../assets/templates/layout-record.zh.md" download>下载Layout：镜头与资产交接工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 机位、角色比例、资产版本三项都锁死并有版本号。 | 通过/不通过，记日期 |
| 检查 2 | 文件头能看到版本和依赖，动画师不用猜。 | 通过/不通过，记日期 |
| 检查 3 | 动画段没有擅自改机位，最终镜头和 layout 一致。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「Layout 先定“摄影机与地面”」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「Layout：把“镜头”变成可交接的空间」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
