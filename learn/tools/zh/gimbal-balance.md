---
id: tools.tutorial.gimbal-balance
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.tutorial.gimbal-balance
translation_status: source
title: 稳定器调平：开机前五分钟
summary: 稳定器调平按三轴依次做，每次锁轴再调下一轴；开机前五分钟，省现场半小时。
slug: gimbal-balance

depth: deep
deep_minutes: 8
aliases:
- gimbal-balance
canonical_site: tools
canonical_path: /article/gimbal-balance/
status: published
diagram: /images/diagrams/zh/gimbal-balance.svg
diagram_alt: 稳定器调平：开机前五分钟的结构示意图。
diagram_caption: 看“锁航向轴，调俯仰”和“锁俯仰，调横滚”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.tutorial.handheld-brace, tools.capability.headphone-monitor, shoot.camera.composition]
source_kind: sourced
sources:
- S31
- S52
- S53
- S32
content_type: practical-guide
formats: []
stages: ["generation"]
---
<p>稳定器调平顺序：锁轴、装相机、调前后和左右、看三轴是否都停在任意角度。每次换镜头或加滤镜都要重调；不平衡的电机耗电、发热、抖动。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="gimbal-balance-core">
  <img src="/images/diagrams/zh/gimbal-balance.svg" alt="稳定器调平：开机前五分钟的结构示意图。">
  <figcaption>看“锁航向轴，调俯仰”和“锁俯仰，调横滚”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-camera-maintenance-core">
  <img src="/images/diagrams/zh/deep-camera-maintenance.svg" width="1280" height="720" alt="稳定器调平：开机前五分钟与器材维护：开机前、收工后与存放的对照示意图。">
  <figcaption>对照<a href="https://learn.tvcn.org/article/deep-camera-maintenance/">器材维护：开机前、收工后与存放</a>：看“维护的三个时间点 结构图：看各步之间的顺序与判断点 开机前：卡口、传感器、电池 收工后：清洁、散热、归档 存放：防潮、半电、记录”，再回本页核“稳定器调平按三轴依次做，每次锁轴再调下一轴”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>稳定器调平按三轴依次做，每次锁轴再调下一轴；开机前五分钟，省现场半小时。</strong></p>

## 先断电、再调平，最后装镜头

<p>调平后先低速走一圈，听电机有没有异响；再上快速跟随。</p>

## 调平顺序：先锁轴，再开机

<p>稳定器调平不是“开机自动校准”。先机械调平，再通电；顺序错了，电机会一直顶，画面会抖。</p>
<ol><li>锁住俯仰、横滚、航向三个轴，先调俯仰前后，再调横滚左右，最后调航向。</li><li>每个轴调好后手动倾斜 45°，看相机是否停在原位；不停就继续移重心。</li><li>开机后再做自动校准；换镜头、换电池后重新调平。</li></ol>
<p>验收：关机状态下，任意角度松手，相机都应基本停住；如果一边倒，不要靠电机硬撑。</p>

## 适用范围与边界

<p>调平不能代替步伐。走路上下起伏，稳定器只能救一部分；先练“脚跟先着地、膝盖微屈”的走法。</p>

## 操作步骤

<ol><li>锁航向轴，调俯仰。</li><li>锁俯仰，调横滚。</li><li>最后调航向，每次调完轻推看是否回中。</li></ol>

## 边界

- 调平解决的是电机负载，不替代步伐；走路起伏大时稳定器只能救一部分。
- 不适用于未关机先通电校准、或没锁轴就调下一轴的操作；超重机身先核对官方载荷再调平。

## 完整例子

这一段是“稳定器调平：开机前五分钟”的组合式模拟练习：条件为课堂假设，不代表客户案例、实测结果或成功率。1 台稳定器、3 轴锁扣和含镜头、遮光斗、线材的 3 件完整配置；每轴倾斜 45 度停 2 秒测 1 次，通电后听电机 10 秒。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 断电锁住 3 轴，装 3 件完整配置，先调俯仰前后 | 放手后俯仰停住，0 轴自行摆动 |
| 2 | 锁俯仰调横滚左右，再把横滚倾斜 45 度停 2 秒 | 横滚回到同一位置，2 次检查 0 处偏移 |
| 3 | 锁横滚调航向，再逐轴轻推 1 次并记录停点 | 3 轴都能回中，0 轴持续偏 |
| 4 | 通电做 1 次自动校准，听电机 10 秒 | 10 秒内 0 次持续嗡鸣，只有微调声 |
| 5 | 换镜头或电池后重调 3 轴 1 次，低速走 5 米回放 | 5 米回放中 0 处抖动、0 次异响 |

失败对照：第 4 步若电机持续嗡鸣，说明第 3 步还有 1 轴没调平；关机重调该轴 1 次，别把自动校准重复做 2 次——电机一直顶会发热耗电。

最终决定：3 轴各在 45 度松手停住、开机 10 秒无持续嗡鸣，2 条都过才算调平完成。

## 可复用产出

<a href="../../assets/templates/gimbal-balance-record.zh.md" download>下载稳定器调平：开机前五分钟工作记录模板（Markdown）</a>

## 验收

<ul><li>按航向、俯仰、横滚的顺序逐轴锁紧调整。</li><li>每轴调完轻推都能回中，不持续偏。</li><li>开机前完成调平，电机没有持续修正声。</li></ul>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S31] [ARRI：电影系统](https://www.arri.com/en/cine-systems) — 2026-11-26 访问。用于核对「先断电、再调平，最后装镜头」一节的术语/方法/规则（ARRI 摄影机、镜头与灯光资料，不是通用拍摄教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261026115840/https://www.arri.com/en/cine-systems)
- [S52] [ARRI：ALEXA 35](https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35) — 2026-11-26 访问。用于核对「调平顺序：先锁轴，再开机」一节的术语/方法/规则（ALEXA 35 官方规格，不是独立测试）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260514141416/https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35)
- [S53] [Sony：FX6](https://pro.sony/ue_US/products/handheld-camcorders/ilme-fx6v) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（FX6 官方规格，不是独立测试）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。

<!-- SOURCES_END -->
