---
id: tools.tutorial.color-checker
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.tutorial.color-checker
translation_status: source
title: 色卡拍摄：后期对色
summary: 色卡在场景光下拍一张，后期才有基准；开机后补拍，光已经变了。
slug: color-checker
aliases:
- color-checker
canonical_site: tools
canonical_path: /article/color-checker/
status: published
diagram: /images/diagrams/zh/color-checker.svg
diagram_alt: 色卡拍摄：后期对色的结构示意图。
diagram_caption: 看“开机先拍色卡”和“色卡充满画面三分之一”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.guide.crew-management, tools.capability.davinci-node, shoot.camera.composition]
source_kind: experience
content_type: practical-guide
formats: []
stages: ["generation", "editing"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<p>色卡不是开机仪式，是后期校正的锚点。每个场景、每次换灯或换色温，拍一张色卡占画面 1/3，焦点清楚，曝光正常；不要只在第一条拍。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="color-checker-core">
  <img src="/images/diagrams/zh/color-checker.svg" alt="色卡拍摄：后期对色的结构示意图。">
  <figcaption>看“开机先拍色卡”和“色卡充满画面三分之一”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-color-checker-deep-check">
  <img src="/images/diagrams/zh/tools-color-checker-check-zh.svg" width="1280" height="720" alt="色卡拍摄：后期对色 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>色卡在场景光下拍一张，后期才有基准；开机后补拍，光已经变了。</strong></p>

## 每次换光，先拍一张色卡

<p>后期用色卡校准白平衡和肤色，再用示波器统一镜头；色卡不能代替创作判断。</p>

## 色卡不是开机仪式，是对色坐标

<p>色卡要放在主体位置、和主体同一光线下拍 3–5 秒；拍完灯光一变，这张卡就失效。后期用卡上的中性灰定白平衡，再用肤色参考微调。</p>
<ol><li>先拍灰卡，再拍色卡；灰卡曝光到波形 50–60%，不要过曝。</li><li>每换一个场景或色温，重拍一次；不要一个场景用整场的卡。</li><li>后期先做相机匹配，再做风格；风格 LUT 放在匹配之后。</li></ol>
<p>验收：把色卡帧和成片对比，中性灰不偏色、肤色自然；偏绿或偏品红，先查现场白平衡。</p>

## 适用范围与边界

<p>色卡不能修正混合光。一个画面里两种色温，色卡只能选一个参考；先在现场把光统一，再拍卡。</p>
<ul><li>别在收工前补拍色卡；那时的光和开机时不一样</li></ul>

## 操作步骤

<ol><li>开机先拍色卡。</li><li>色卡充满画面三分之一。</li><li>后期用色卡匹配，别凭记忆调。</li></ol>

## 常见错误

<p>这里的常见错误是跳过「色卡在开机时、场景光下拍摄」。一旦失败，回到上一步重做，不要用剪辑或说明补漏洞。</p>

## 完整例子

<p>教学假设：室内场景换灯前后。开机先拍色卡占画面三分之一；每换场景或色温重拍一次；后期先做相机匹配再风格；不要拿整场的卡套所有镜头，若偏色就回查拍摄。</p>

## 可复用产出

<a href="../../assets/templates/color-checker-record.zh.md" download>下载色卡拍摄：后期对色工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 色卡在开机时、场景光下拍摄。 | 通过/不通过，记日期 |
| 检查 2 | 色卡占画面约三分之一，色块没有反光。 | 通过/不通过，记日期 |
| 检查 3 | 后期匹配用了色卡，没有凭记忆调色。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。工具规格、价格、地区可用性和软件版本会随时间变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
