---
id: shoot.article.article-exposure-swap
site: shoot
type: article
lang: zh
route_role: core
translation_key: shoot.article.article-exposure-swap
translation_status: source
title: "曝光换算：ISO 翻倍等于 1 档快门怎么换"
summary: "用 1 个算例讲清曝光三要素怎么互换：ISO 100 到 200 加 1 档，快门从 1/50 改 1/100 减 1 档，画面亮度不变。"
slug: article-exposure-swap
aliases: [article-exposure-swap]
canonical_site: shoot
canonical_path: /article/article-exposure-swap/
status: published
difficulty: beginner
stage: gear
format: guide
diagram: /images/diagrams/zh/cr-article-exposure-swap-zh.svg
diagram_alt: "曝光换算：ISO 翻倍等于 1 档快门怎么换 四步检查示意图"
diagram_caption: "看 1 档互换：快门 1/50→1/100 少一半光，ISO 100→200 多一倍增益，亮度不变。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [shoot.camera.exposure, shoot.sound.wireless-lav, shoot.lighting.ratio]
content_type: practical-guide
formats: []
stages: ["generation"]
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<!-- DEEP_DIVE_START -->
<p>任务：在室内 1/50 秒、ISO 100 曝光正常时，想把快门提到 1/100 秒减少运动模糊，需要算出 ISO 应调到多少并确认画面亮度不变。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="article-exposure-swap-core">
  <img src="/images/diagrams/zh/cr-article-exposure-swap-zh.svg" width="1280" height="720" alt="曝光换算：ISO 翻倍等于 1 档快门怎么换 四步检查示意图">
  <figcaption>看 1 档互换：快门 1/50→1/100 少一半光，ISO 100→200 多一倍增益，亮度不变。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论
结论：快门从 1/50 到 1/100 少进 1 档光，ISO 从 100 翻倍到 200 补回 1 档；两者相抵，亮度不变，代价是噪点略增。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 室内自然光或常亮灯、1 台相机 | 1 个互换算例与 2 张对照照 | 需要 ND 滤镜和棚拍闪光同步的复杂布光 |
| 曝光正常、快门 1/50、ISO 100 | 按 1 档翻倍规则复算 | 高速摄影和长曝光特殊场景 |

## 怎么做
1. 先拍 1 张 1/50 秒、ISO 100 的基准图，确认亮度正常、直方图不过曝。
2. 快门从 1/50 改到 1/100，光量少 1 档，先拍 1 张确认画面明显变暗。
3. ISO 从 100 翻倍到 200 补回 1 档，光圈保持不变，再拍 1 张对照亮度。
4. 比较 2 张直方图和噪点，记录快门、ISO 与 1 档互换结论。
<a href="../../assets/templates/article-exposure-swap-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：基准 1/50 秒、ISO 100、光圈不变。复算：快门 1/50 → 1/100 为 1 档（光量 ×1/2）；ISO 100 → 200 为 1 档（增益 ×2）；1/2 × 2 = 1，亮度不变。复测：对照 2 张平均亮度差不超过 5%，且 ISO 200 噪点略高。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 曝光换算中快门改 1/100 后画面变暗 | ISO 仍留在 100 | 把 ISO 翻倍到 200 补 1 档 |
| ISO 200 噪点明显 | 室内光线太弱 | 保持 1/50 快门或补 1 盏灯降回 ISO 100 |
| 直方图高光溢出 | ISO 调到 400 又加了曝光补偿 | 回到 200 并保持光圈不变 |
| 快门 1/100 仍有运动模糊 | 人物移动较快 | 继续换到 1/200 并把 ISO 再翻倍到 400 |

## 失败与修复

下面逐条列出「曝光换算」在现场最容易出现的失败与误读；把“曝光换算：ISO 翻倍等于 1 档快门怎么换”落到动作时，逐条说明改法与复查点，不靠术语堆砌。
- 症状：两要素同时改导致过亮；原因：又调了光圈；修复：锁定光圈，只留快门与 ISO 互换。
- 症状：噪点太多；原因：连换 2 档 ISO；修复：改补 1 盏灯或降 1 档快门。
- 症状：直方图看不准；原因：用了自动曝光；修复：改手动曝光锁定后再拍对照。

## 验收
- [ ] 基准曝光为 1/50 秒、ISO 100、光圈固定
- [ ] 快门 1/50→1/100 说明为 1 档减光
- [ ] ISO 100→200 说明为 1 档增益
- [ ] 复算 1/2 × 2 = 1 亮度不变
- [ ] 2 张对照照平均亮度差不超过 5%
- [ ] 记录 ISO 200 噪点变化并写结论

## 同站延伸
<a href="../article-wind-sound/">外景抗风录声：3 招与 1 次 30 秒测试</a> · <a href="../history-weather-window/">外景拍摄与天气窗口：从看天出工到 3 小时窗口表</a>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。机位、焦段、曝光与收音会随机型、镜头和现场光线条件变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
