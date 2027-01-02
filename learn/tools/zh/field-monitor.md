---
id: tools.capability.field-monitor
site: tools
type: tool
lang: zh
route_role: core
translation_key: tools.capability.field-monitor
translation_status: source
title: 监视器：亮度、波形、LUT
summary: 现场监视器先看亮度、波形和 LUT；屏幕好看不代表素材对。
slug: field-monitor
aliases:
- field-monitor
canonical_site: tools
canonical_path: /article/field-monitor/
status: published
diagram: /images/diagrams/zh/field-monitor.svg
diagram_alt: 监视器：亮度、波形、LUT的结构示意图。
diagram_caption: 看“户外调到 800 nits 能不能看清”和“灰卡波形与肤色是否一致”两处，判断这块屏幕能不能用来做曝光决定。
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.capability.field-recorder, tools.workflow.first-shoot-day, shoot.camera.composition]
source_kind: experience
content_type: practical-guide
formats: []
stages: ["generation"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<p>如果最终交付只需相机自带屏幕，不要为了「专业感」加监视器。它会增加重量、线缆和供电故障点。本页把「屏幕看着对不对」换成三件可核对的事：标准亮度、波形、监看 LUT。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="field-monitor-core">
  <img src="/images/diagrams/zh/field-monitor.svg" alt="监视器：亮度、波形、LUT的结构示意图。">
  <figcaption>看“户外调到 800 nits 能不能看清”和“灰卡波形与肤色是否一致”两处，判断这块屏幕能不能用来做曝光决定。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="buy-monitor-hdr-core">
  <img src="/images/diagrams/zh/buy-monitor-hdr.svg" width="1280" height="720" alt="监视器：亮度、波形、LUT与购买 HDR 监视器：把五种用途分开验收的对照示意图。">
  <figcaption>对照<a href="https://learn.tvcn.org/article/buy-monitor-hdr/">购买 HDR 监视器：把五种用途分开验收</a>：看“峰值亮度高不能代替用途、信号、元数据、校准和预算 五门任一缺失，只记录缺口与复测时间，不按单一大数字下单”，再回本页核“现场监视器先看亮度、波形和 LUT”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>现场监视器先看亮度、波形和 LUT——屏幕好看不代表素材对。亮度调不准，你在调的是监视器不是画面；没有波形，亮度和色彩都会骗你；监看 LUT 只看风格，曝光一律回到 log 波形。三者冲突时信波形，不信眼睛。</strong></p>
<p>把监视器调到能分清 5% 和 10% 黑，拍一张灰卡，用波形核对肤色，再决定这块屏幕能不能拿来做曝光。</p>

## 适用范围与边界

<ul><li>阴天室内调舒服的亮度，到户外就作废；遮光罩仍要带</li><li>只靠眼睛判断曝光，监视器一亮一暗就会误判</li><li>现场断监看比断录更常见；LUT 不能当曝光依据</li><li>本页不含具体型号价格、保修与固件兼容</li></ul>

## 操作步骤

<ol><li>亮度：用内置灰阶或遮光罩，把监视器调到能分清 5% 和 10% 黑；不要用「看起来舒服」当标准。</li><li>波形：打开波形看中间调；波形与监视器冲突时，信波形。</li><li>LUT：现场 LUT 只看风格，不看曝光；曝光用 log 波形判断。</li><li>验收：同一段素材在监视器和电脑上各看一遍，亮度和肤色不应差一档；差太多先校监视器。</li></ol>

## 完整例子

这一段是“监视器：亮度、波形、LUT”的组合式模拟练习：条件为课堂假设，不代表客户案例、实测结果或成功率。户外 1 次、灰卡 1 张；把监视器调到能分清 5% 与 10% 黑，用波形核对肤色，三者冲突信波形。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 户外把亮度调到 800 nits 并加 1 个遮光罩 | 屏幕能看清，5% 与 10% 黑仍可分辨 |
| 2 | 加载 1 个监看 LUT，拍 1 张灰卡 | 灰卡在波形上有对应读数，不是凭眼估 |
| 3 | 对比监视器肤色与波形判断 2 者 | 2 者一致，没有只看屏幕就定曝光 |
| 4 | 同一段素材在电脑上看 1 遍 | 亮度与肤色没差 1 档 |
| 5 | 波形与屏幕反复冲突时校 1 次亮度 | 校准后冲突消失，不改素材 |

失败对照：第 3 步若监视器看着合适、波形却显示肤色过 1 档，信波形；重校亮度后再看 1 遍，不要用眼睛覆盖波形去改素材曝光。

最终决定：这块监视器用来做曝光判断；波形与屏幕冲突时先重新校准亮度，1 档以内才算一致，不改素材。

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 室内调好的亮度到户外全看不清 | 亮度没按最亮环境校准，只调了舒服值 | 户外重调到能分清 5%/10% 黑，并加遮光罩 |
| 屏幕看着曝光刚好，素材却过曝 | 监视器亮度虚高，把画面"显示"亮了 | 打开波形按读数曝光，冲突时信波形 |
| 加了 LUT 后肤色好看但没法交付 | 把监看 LUT 的风格当成了曝光决定 | 曝光回 log 波形判断，LUT 只做风格预览 |
| 拍到一半监看黑屏，录制还在继续 | 供电或线缆是故障点，监看比录制更容易断 | 换电池与线缆，确认热插拔，用相机屏幕兜底 |

## 为什么冲突时信波形

监视器是一块会骗你的屏幕：亮度调高，画面显得通透；调低，画面显得厚重。波形读的是信号本身，不随屏幕亮度变化。当屏幕和波形打架，错几乎总在屏幕校准或环境光，而不是素材。先把监视器调到能分清 5% 和 10% 黑，再用灰卡把波形和肤色对上，屏幕才从「好看」变成「可信」。这一步不做，后面所有基于眼睛的曝光决定都是在赌。

## 什么时候不加监视器

交付只要相机自带屏幕、又不做精细曝光判断时，加监视器只会多出重量、线缆和供电故障点。现场断监看比断录更常见——多一个设备就多一个要维护的环节。判断标准只有一个——这一场因为扛监视器、接线、换电池而错过的镜头，比它带来的波形和 LUT 更值钱吗？如果是，就用相机屏幕加斑马，把重量省下来。

## 验收

<ul><li>户外调到 800 nits 屏幕能看清，5% 与 10% 黑可分辨</li><li>灰卡在波形上有对应读数，肤色与波形一致</li><li>加载 LUT 前后曝光值不变（LUT 只做风格）</li><li>同一段素材在监视器与电脑上亮度肤色不差一档</li><li>已判断这一场是否值得带监视器（重量与故障点）</li></ul>

## 可复用产出

<a href="../../assets/templates/field-monitor-record.zh.md" download>下载监视器：亮度、波形、LUT工作记录模板（Markdown）</a>

模板含条件表、亮度/波形/LUT 校准记录、失败归因与验收栏；只记录可观察事实，不用风格标签代替判断。

## 边界

- 「监视器」不含具体型号的价格、保修、固件兼容与个体品控；这些看官方规格、租赁实测和退货条款。
- 亮度、波形与 LUT 是三类独立判断，本页分别给出方法，不把其中一项的结论套用到另一项。
- 环境光与交付标准会改变临界值；最终以目标项目上的回放和交付标准验收。

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。工具规格、价格、地区可用性和软件版本会随时间变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
