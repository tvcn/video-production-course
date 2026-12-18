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
  <figcaption>对照<a href="https://tools.tvcn.org/article/buy-monitor-hdr/">购买 HDR 监视器：把五种用途分开验收</a>：看“峰值亮度高不能代替用途、信号、元数据、校准和预算 五门任一缺失，只记录缺口与复测时间，不按单一大数字下单”，再回本页核“灯光色纸先分清 CTO、CTB、ND：一个加暖、一个加冷、一个减亮”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<!-- DEEP_DIVE_START -->

## 先看结论

任务：给每张色纸标名称和档数、CTO 贴窗 CTB 贴灯各拍一张、ND 前后比色温，再决定这张色纸贴不贴。

结论：灯光色纸先分清 CTO、CTB、ND——一个加暖、一个加冷、一个减亮；贴错会改掉整个现场。别靠肉眼分色纸，暗处 CTO 和 ND 看起来都像橙色；靠标签。需要精确减光时用镜头 ND，色纸只做色温和氛围。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 色纸名称与档数 | 每张色纸贴标签；暗处也认得出 | 靠肉眼分，CTO 和 ND 在暗处都像橙色 |
| 色温方向与幅度 | CTO 贴窗、CTB 贴灯，各拍一张读色温 | 一次加太多，偏色难拉回；一次只加 1/4 逐步试 |
| 叠用、热量与位置 | 不叠超两片，色纸夹留距离，LED 看散热 | 色纸离灯太近会烤化；多片叠加偏色降清晰度 |
| 来源边界 | 文末经验说明 | 本页不含具体品牌、价格与个体品控 |

## 怎么做

按顺序，每步拍一张作证：

1. 每张色纸标名称和档数，不靠颜色认。
2. 日光偏蓝加 1/4 CTO，钨丝灯偏黄加 1/4 CTB；一次只加 1/4，拍一张读色温。
3. ND 只减亮不改色温；优先放镜头前或窗上，不和色纸贴一起。需要大档位用一片高 ND，不叠三片低 ND。
4. 白平衡后看白纸和肤色，不看灯本身；出现偏绿或暗角，先减片数。

## 完整例子

条件：TVCN 编写的复合演练，不是客户案例或实测。1 个窗光加 1 盏灯的混合场景，CTO、CTB、ND 各 1 类色纸；一次只加 1/4 档，最多叠 2 片，每步拍 1 张作证。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 给 CTO、CTB、ND 各贴 1 个名称与档数标签 | 暗处 3 类色纸靠标签区分，0 处靠颜色猜 |
| 2 | 日光偏蓝加 1/4 CTO 贴窗、钨丝灯偏黄加 1/4 CTB 贴灯，各拍 1 张 | 2 张样张色温方向符合预期，不靠肉眼判断 |
| 3 | 加 ND 前后各拍 1 张白纸并读色温 | 色温 0 处变化，只有 1 项亮度变化 |
| 4 | 超过 2 片时换成 1 片高 ND | 片数降到 2 片以内，0 处偏绿和暗角 |
| 5 | 色纸夹离灯留 2 厘米散热距离，拍 1 张 | 0 处烤化痕迹，清晰度可用 |

失败对照：第 2 步若肤色偏黄拉不回，说明一次加了超过 1/4 档；退回到 1/4 重拍 1 张，白平衡后再看肤色，不要继续叠色纸。

最终决定：只保留达成目标色温、片数不超过 2 片且不偏色不暗角的组合；超过 2 片就换单片高 ND。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、1、1、1、4、2 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 暗处分不清哪张是 CTO、哪张是 ND | 靠标签识别，每张标明名称与档数 | 换到亮处再分 | 闭眼摸标签就能说出是哪张 |
| 日光偏蓝、钨丝灯偏黄 | 日光加 1/4 CTO、钨丝加 1/4 CTB，逐步试 | 直接调灯的色温（若是 LED） | 白纸样张色温接近目标，一次只改 1/4 |
| 需要精确减光，色纸档位靠猜 | 改用镜头 ND 或电子 ND | 用一片高 ND，不叠三片低 ND | 前后同机位，色温不变只有亮度降 |
| 色纸烤化、画面偏绿或有暗角 | 拉出色纸夹留散热距离，减少片数 | 改用镜头 ND | 白纸与肤色没有偏绿、没有暗角 |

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

- [ ] CTO 和 CTB 各有一个可对比的色温样张
- [ ] ND 色纸前后色温不变，只有亮度变化
- [ ] 每张色纸有名称和档数标签，暗处能区分
- [ ] 叠用不超过两片，画面无偏绿、无暗角
- [ ] 色纸与灯之间留了散热距离

## 可复用产出

<a href="../../assets/templates/nd-gel-record.zh.md" download>下载灯光色纸：CTO、CTB、ND工作记录模板（Markdown）</a>

模板含色纸清单、色温与亮度样张记录、失败归因与验收栏；只记录可观察事实，不用风格标签代替判断。

## 边界

- 本页来自匿名复合的器材试用与现场回放，不是实验室测试，也不对应单一品牌。
- 不含具体品牌、价格、卡口与个体品控；这些看官方规格与租赁实测。
- 色温、减光与热量是三类独立判断，本页分别给出方法，不把其中一项的结论套用到另一项。
- 灯型与环境会改变色纸表现；最终以目标现场的白平衡与肤色回放验收。

## 复测记录

| 项目 | 记录 |
|---|---|
| 时间 | 2026-12-16 登记；每 6 个月或条件变化时复测 |
| 条件 | 色纸名称与档数（确认方式：每张色纸贴标签；暗处也认得出） |
| 设备与环境 | 每张色纸标名称和档数 |
| 观测结果 | CTO 和 CTB 各有一个可对比的色温样张 |
| 失效条件 | 条件变化或验收项对不上时失效 |



<figure class="article-photo" data-media-id="photo-tools-xlr-microphone" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-xlr-microphone-400.webp 640w, /assets/media/derived/photo-tools-xlr-microphone-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-xlr-microphone-800.webp" alt="灯光色纸：CTO、CTB、ND 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：灯光色纸：CTO、CTB、ND。 <span class="media-credit">摄影：Kreuzschnabel · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
上游读 [旅拍轻装](https://tvcn.org/article/tool-card-travel-kit/)，下游读 [灯光风格：柔、硬、自然](https://shoot.tvcn.org/article/lighting-style/)，横向读 [监视器：亮度、波形、LUT](https://tools.tvcn.org/article/field-monitor/)。

## 经验说明

经验说明：本页来自匿名复合的器材试用与现场回放，条件为所列色纸、灯具与一次窗光混合场景；只讨论「灯光色纸：CTO、CTB、ND」的选型与使用边界，不含外部实验室测试；不适用于未列品牌、个体品控、保修/租赁合同与安全认证。文中 1/4、两片等为判据示例，不是测量结果。

<!-- SOURCES_END -->

