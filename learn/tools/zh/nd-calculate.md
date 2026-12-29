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
content_type: practical-guide
formats: []
stages: ["generation"]
---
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
</figure>

## 先看结论

<p><strong>ND 计算先定快门和光圈，再算需要减几档；凭感觉换滤镜，十次有九次过暗。</strong></p>

## 三种原因

<p>针对“ND 计算：大光圈白天怎么曝光”，先按三个方向排查；练“ND 计算：大光圈白天怎么曝光”时一次只动一个变量，录 30 秒对照，看画面变化落在哪个环节。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>原因</th><th>现场信号</th><th>5 分钟验证</th></tr></thead><tbody><tr><td>ND 标称不准</td><td>滤镜实际档位和标注差半档，曝光不准</td><td>用快门基准实测</td></tr><tr><td>多片叠加</td><td>两片 ND 叠加产生暗角和偏色</td><td>尽量单片，必须叠加时测边缘</td></tr><tr><td>广角暗角</td><td>厚滤镜在广角上挡光</td><td>用薄框/大口径</td></tr></tbody></table></div>

## 修法

<p>ND 计算不是背公式，是先定基准曝光，再按实际滤镜测偏移。标称档位只是起点。</p><ol><li>基准：25p 用 1/50，光圈按景深定。</li><li>每片 ND 实拍一次，记录实际减光档位。</li><li>优先单片 ND；叠加时用薄框并收一档光圈。</li><li>在广角端检查暗角，必要时换大口径。</li></ol>

## 适用范围与边界

<p>边界说明：本页聚焦「ND 计算：大光圈白天怎么曝光」，不覆盖ND 计算器：换滤镜不靠猜、灯光色纸：CTO、CTB、ND、越轴之后，观众会突然找不到方向的专门做法。以下情况按对应页面处理；只有在需要复核“ND 计算：大光圈白天怎么曝光”时才回到本页。</p>

## 操作步骤

<ol><li>先定 1/50 和 f/2.8。</li><li>用测光表或相机测环境 EV。</li><li>算需要减几档，换对应 ND。</li><li>先在无 ND 时确定基准快门和光圈。</li><li>加 ND 后保持光圈，降快门到目标；看高光是否回到通过线。</li><li>用广角端拍一张白墙，检查四角是否变暗/偏色。</li></ol>

## 完整例子

代入本页对象复现一次：先定 1/50 和 f/2.8。

复算：25p 下基准快门 1/50、光圈 f/2.8 先定死，用 5 分钟实测每片 ND 的实际档位，录 30 秒对比，10 分钟练习里记下需要的与器材给出的两个数字。

## 可复用产出

<a href="../../assets/templates/nd-calculate-record.zh.md" download>下载ND 计算：大光圈白天怎么曝光工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 快门 1/50、光圈 f/2.8 是先定死的。 | 通过/不通过，记日期 |
| 检查 2 | 环境 EV 有测光读数，不是估的。 | 通过/不通过，记日期 |
| 检查 3 | 算出的档数与实际 ND 一致，换后曝光落在目标内。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S23] [SMPTE：标准入口](https://www.smpte.org/standards) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（SMPTE 标准入口，不是具体机型参数）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->
