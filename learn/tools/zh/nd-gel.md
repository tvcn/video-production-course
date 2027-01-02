---
id: tools.capability.nd-gel
site: tools
type: tool
lang: zh
route_role: core
translation_key: tools.capability.nd-gel
translation_status: source
title: 灯光色纸：CTO、CTB、ND
summary: 灯光色纸先分清 CTO、CTB、ND：一个加暖、一个加冷、一个减亮；贴错会改掉整个现场。
slug: nd-gel
aliases:
- nd-gel
canonical_site: tools
canonical_path: /article/nd-gel/
status: published
diagram: /images/diagrams/zh/nd-gel.svg
diagram_alt: 灯光色纸：CTO、CTB、ND的结构示意图。
diagram_caption: 看“CTO 贴窗、CTB 贴灯拍一张看色温”和“ND 前后色温是否不变”两处，判断这张色纸该不该贴。
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.tutorial.night-practical, tools.capability.nle-compare, shoot.camera.nd-filter]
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
<p>需要精确、可重复的减光时，用镜头 ND 或电子 ND，不要靠灯前色纸猜档位。色纸适合调色温和氛围，不适合当计量工具。本页把「贴哪张、贴哪里」变成三件可观察的事。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="nd-gel-core">
  <img src="/images/diagrams/zh/nd-gel.svg" alt="灯光色纸：CTO、CTB、ND的结构示意图。">
  <figcaption>看“CTO 贴窗、CTB 贴灯拍一张看色温”和“ND 前后色温是否不变”两处，判断这张色纸该不该贴。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="buy-monitor-hdr-core">
  <img src="/images/diagrams/zh/buy-monitor-hdr.svg" width="1280" height="720" alt="灯光色纸：CTO、CTB、ND与购买 HDR 监视器：把五种用途分开验收的对照示意图。">
  <figcaption>对照<a href="https://learn.tvcn.org/article/buy-monitor-hdr/">购买 HDR 监视器：把五种用途分开验收</a>：看“峰值亮度高不能代替用途、信号、元数据、校准和预算 五门任一缺失，只记录缺口与复测时间，不按单一大数字下单”，再回本页核“灯光色纸先分清 CTO、CTB、ND：一个加暖、一个加冷、一个减亮”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>灯光色纸先分清 CTO、CTB、ND——一个加暖、一个加冷、一个减亮；贴错会改掉整个现场。别靠肉眼分色纸，暗处 CTO 和 ND 看起来都像橙色；靠标签。需要精确减光时用镜头 ND，色纸只做色温和氛围。</strong></p>
<p>给每张色纸标名称和档数、CTO 贴窗 CTB 贴灯各拍一张、ND 前后比色温，再决定这张色纸贴不贴。</p>

## 适用范围与边界

<ul><li>靠肉眼分，CTO 和 ND 在暗处都像橙色</li><li>一次加太多，偏色难拉回；一次只加 1/4 逐步试</li><li>色纸离灯太近会烤化；多片叠加偏色降清晰度</li><li>本页不含具体品牌、价格与个体品控</li></ul>

## 操作步骤

<ol><li>每张色纸标名称和档数，不靠颜色认。</li><li>日光偏蓝加 1/4 CTO，钨丝灯偏黄加 1/4 CTB；一次只加 1/4，拍一张读色温。</li><li>ND 只减亮不改色温；优先放镜头前或窗上，不和色纸贴一起。需要大档位用一片高 ND，不叠三片低 ND。</li><li>白平衡后看白纸和肤色，不看灯本身；出现偏绿或暗角，先减片数。</li></ol>

## 完整例子

为检验“灯光色纸：CTO、CTB、ND”的完整流程，本页把多个环节串成一个编辑演练；场景自拟，不代表真实项目或实测结果。1 个窗光加 1 盏灯的混合场景，CTO、CTB、ND 各 1 类色纸；一次只加 1/4 档，最多叠 2 片，每步拍 1 张作证。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 给 CTO、CTB、ND 各贴 1 个名称与档数标签 | 暗处 3 类色纸靠标签区分，0 处靠颜色猜 |
| 2 | 日光偏蓝加 1/4 CTO 贴窗、钨丝灯偏黄加 1/4 CTB 贴灯，各拍 1 张 | 2 张样张色温方向符合预期，不靠肉眼判断 |
| 3 | 加 ND 前后各拍 1 张白纸并读色温 | 色温 0 处变化，只有 1 项亮度变化 |
| 4 | 超过 2 片时换成 1 片高 ND | 片数降到 2 片以内，0 处偏绿和暗角 |
| 5 | 色纸夹离灯留 2 厘米散热距离，拍 1 张 | 0 处烤化痕迹，清晰度可用 |

失败对照：第 2 步若肤色偏黄拉不回，说明一次加了超过 1/4 档；退回到 1/4 重拍 1 张，白平衡后再看肤色，不要继续叠色纸。

最终决定：只保留达成目标色温、片数不超过 2 片且不偏色不暗角的组合；超过 2 片就换单片高 ND。

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 贴错色纸，整个现场色温都偏了 | 靠肉眼分，暗处 CTO 和 ND 都像橙色 | 每张贴名称与档数标签，靠标签不靠颜色 |
| 一次加太多色纸，肤色偏黄拉不回 | 没按 1/4 逐步试，超量校色 | 减到 1/4 重拍，白平衡后看肤色 |
| 叠了三片 ND，画面偏色又暗角 | 多片叠加引入偏色与暗角 | 换一片高 ND，或移到镜头前 |
| 色纸贴在灯上烤化了 | 色纸离灯太近，没留散热距离 | 用色纸夹并拉远，LED 先调好色温亮度 |

## 为什么色纸不能当计量工具

CTO/CTB 是校色温的，ND 是减亮度的，两者作用在不同维度。色纸的档数是标称值，实际还受灯的色谱、距离和角度影响——用灯前色纸去「精确减光」，等于拿一个会随条件漂移的东西当尺子。精确、可重复的减光应该交给镜头 ND 或电子 ND。色纸该待的地方是调色温和做氛围，那里它的不精确反而是风格的一部分。分清这两件事，就不会用色纸去解决它解决不了的曝光问题。

## 什么时候不用色纸

需要精确、可重复的曝光控制，或现场灯本身就能准确调色温亮度时，色纸是多余的中间环节——多一层就多一个偏色和烤化的风险。直接用镜头 ND 控曝光、用灯的旋钮控色温，流程更短也更可靠。判断标准只有一个——这一场色纸带来的氛围，比它引入的偏色和片数管理更值钱吗？如果不值，就不用。

## 验收

<ul><li>CTO 和 CTB 各有一个可对比的色温样张</li><li>ND 色纸前后色温不变，只有亮度变化</li><li>每张色纸有名称和档数标签，暗处能区分</li><li>叠用不超过两片，画面无偏绿、无暗角</li><li>色纸与灯之间留了散热距离</li></ul>

## 可复用产出

<a href="../../assets/templates/nd-gel-record.zh.md" download>下载灯光色纸：CTO、CTB、ND工作记录模板（Markdown）</a>

模板含色纸清单、色温与亮度样张记录、失败归因与验收栏；只记录可观察事实，不用风格标签代替判断。

## 边界

- 不含具体品牌、价格、卡口与个体品控；这些看官方规格与租赁实测。
- 色温、减光与热量是三类独立判断，本页分别给出方法，不把其中一项的结论套用到另一项。
- 灯型与环境会改变色纸表现；最终以目标现场的白平衡与肤色回放验收。

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。工具规格、价格、地区可用性和软件版本会随时间变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
