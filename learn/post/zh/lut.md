---
id: post.color.lut
site: post
type: article
lang: zh
route_role: core
translation_key: post.color.lut
translation_status: source
title: LUT：起点不是终点
summary: LUT 是起点，不是终点；套完之后还要回到一级校正看黑位和高光。
slug: lut
aliases:
- lut
canonical_site: post
canonical_path: /article/lut/
status: published
diagram: /images/diagrams/zh/lut.svg
diagram_alt: LUT：起点不是终点的结构示意图。
diagram_caption: 看“套 LUT 前先把曝光和白平衡做平”和“套完检查黑位是否发灰、高光是否染色”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.delivery.mastering, post.editing.mix-dialogue, shoot.camera.composition]
source_kind: sourced
sources:
- S24
- S25
- S30
- S30
content_type: practical-guide
formats: []
stages: ["editing"]
---
<p>别把 LUT 当修复工具；它只会把问题染成统一的颜色。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="lut-core">
  <img src="/images/diagrams/zh/lut.svg" alt="LUT：起点不是终点的结构示意图。">
  <figcaption>看“套 LUT 前先把曝光和白平衡做平”和“套完检查黑位是否发灰、高光是否染色”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-lut-deep-check">
  <img src="/images/diagrams/zh/post-lut-check-zh.svg" width="1280" height="720" alt="LUT：起点不是终点 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>LUT 是起点，不是终点；套完之后还要回到一级校正看黑位和高光。</strong></p>

## LUT 的种类

<p>先分清三种：技术 LUT（Log→Rec.709、色域转换）、创意 LUT（风格）、校准 LUT（监视器/打印机）。技术 LUT 放在色彩管理的前端，创意 LUT 放在一级校正之后；不要把三者混在一个节点里。</p><p>确认 LUT 的输入色彩空间和 cube 尺寸；给 Log 素材套 Rec.709 LUT，黑位和高光一定错。</p>

## 节点顺序

<ol><li>先做色彩空间转换，把素材送进工作空间；不要直接套创意 LUT。</li><li>做一级校正：曝光、白平衡、黑位；让素材回到中性。</li><li>套 LUT，控制强度；再用曲线/色轮修黑位、高光、肤色。</li><li>最后做输出变换和合法化，检查波形与示波器。</li></ol>

## 套 LUT 的误用

<ol><li>用 LUT 修曝光：过曝的素材套 LUT 只会把高光染成一种颜色，细节回不来。</li><li>把 LUT 拉满：黑位发灰、肤色偏橙；先降到 50–70% 看还成不成立。</li><li>不同镜头套同一 LUT 不校正：镜头色偏不同，先做镜头匹配。</li><li>把创意 LUT 当技术转换：色彩空间错了，后面全错。</li></ol>

## 调色记录

<p>记 LUT 名称、输入色彩空间、强度、所在节点、输出变换和监看标准。交付前把整条时间线按 Rec.709 看一遍，不要只看单帧。</p>

## 适用范围与边界

<p>边界说明：本页聚焦「LUT：起点不是终点」，不覆盖母版：交付前定一个唯一版本、混音：先让对白站住，再加音乐、构图：先让观众知道看哪里的专门做法。先照对应页面的分支走，处理完再回“LUT：起点不是终点”核对是否需要重测。</p>

## 操作步骤

<ol><li>套 LUT 前先把曝光和白平衡做平。</li><li>套完检查黑位是否发灰、高光是否染色。</li><li>回到一级校正修掉问题，再决定保留多少 LUT 强度。</li></ol>

## 完整例子

<p>教学假设：Log 素材套创意 LUT。套前先做平曝光和白平衡；套完看黑位是否发灰、高光是否染红；若发灰就先回一级校正修黑位，再把 LUT 强度降到 60% 比较，不把 LUT 当遮羞布。</p>

## 可复用产出

<a href="../../assets/templates/lut-record.zh.md" download>下载LUT：起点不是终点工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 套 LUT 前素材曝光正确、白平衡中性；黑位在波形上不抬、不压死。 | 通过/不通过，记日期 |
| 检查 2 | 套完后高光没有明显偏色，肤色没有统一变成橙/绿。 | 通过/不通过，记日期 |
| 检查 3 | 降低 LUT 强度到 50%，画面仍成立；说明底子是对的。 | 通过/不通过，记日期 |
| 检查 4 | 记录 LUT 名称、输入色彩空间、强度、节点顺序；交付前看一遍 Rec.709。 | 通过/不通过，记日期 |
| 检查 5 | 套 LUT 前素材已经曝光正确、白平衡中性。 | 通过/不通过，记日期 |
| 检查 6 | 套完后黑位没有发灰，高光没有明显偏色。 | 通过/不通过，记日期 |
| 检查 7 | 降低 LUT 强度后，画面仍能回到可交付的状态。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S24] [No Film School：如何起步一家视频制作公司](https://nofilmschool.com/how-start-video-production-company) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（ACES 色彩规范，不是调色教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（BT.709 高清电视参数，不是现场曝光建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve：官方文档](https://www.blackmagicdesign.com/products/davinciresolve) — 2026-11-26 访问。用于核对「节点顺序」一节的术语/方法/规则（Resolve 官方产品/文档入口，不是第三方教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)

<!-- SOURCES_END -->
