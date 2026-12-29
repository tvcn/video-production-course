---
id: post.vfx.cleanup
site: post
type: article
lang: zh
route_role: core
translation_key: post.vfx.cleanup
translation_status: source
title: 清理：去掉穿帮，不擦掉信息
summary: 清理穿帮不是把画面擦空，而是去掉错误的东西，保留观众需要的信息。
slug: cleanup
aliases:
- cleanup
canonical_site: post
canonical_path: /article/cleanup/
status: published
diagram: /images/diagrams/zh/cleanup.svg
diagram_alt: 清理：去掉穿帮，不擦掉信息的结构示意图。
diagram_caption: 看“先列必须保留的信息：人脸、文字、动作”和“只擦错误物件，不要擦掉背景纹理”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.color.color, post.color.color-management, shoot.camera.composition]
source_kind: sourced
sources:
- S30
- S59
- S35
content_type: practical-guide
formats: []
stages: []
---
<p>移除电线、麦克风、灯架前，先看背景：纯墙容易补，纹理、树叶、人群难补。拍摄时多拍一条“干净板”或空镜，后期才有源可补。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="cleanup-core">
  <img src="/images/diagrams/zh/cleanup.svg" alt="清理：去掉穿帮，不擦掉信息的结构示意图。">
  <figcaption>看“先列必须保留的信息：人脸、文字、动作”和“只擦错误物件，不要擦掉背景纹理”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>清理穿帮不是把画面擦空，而是去掉错误的东西，保留观众需要的信息。</strong></p>

## 擦除先问“背景有没有信息”

<p>擦除后匹配颗粒、噪点和运动模糊；静止帧干净、一动就露馅，是最常见的失败。</p>

## 适用范围与边界

<p>不要擦掉叙事信息。移走一个关键道具、一个路标，可能改变观众对空间的理解；先确认它不重要。</p>
<ul><li>别为了干净擦掉信息；脸和文字没了，镜头就废了</li></ul>

## 操作步骤

<ol><li>先列必须保留的信息：人脸、文字、动作。</li><li>只擦错误物件，不要擦掉背景纹理。</li><li>擦完在 100% 和 50% 各看一遍，确认补丁不显眼。</li></ol>

## 完整例子

<p>教学假设：6 秒街头采访背景有垃圾桶穿帮。先列出必须保留的人脸、店招文字和手势；只擦垃圾桶不擦背景砖纹；擦完在 100% 和 50% 尺寸各看一遍，边缘发软就缩小遮罩重擦。</p>

## 可复用产出

<a href="../../assets/templates/cleanup-record.zh.md" download>下载清理：去掉穿帮，不擦掉信息工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 人脸、文字和动作都还在，擦掉的只有错误物件。 | 通过/不通过，记日期 |
| 检查 2 | 补丁在 100% 和 50% 下都不显眼，纹理接得上。 | 通过/不通过，记日期 |
| 检查 3 | 前后对比能指出擦掉了什么，而不是整块重绘。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S30] [DaVinci Resolve：官方文档](https://www.blackmagicdesign.com/products/davinciresolve) — 2026-11-26 访问。用于核对「擦除先问“背景有没有信息”」一节的术语/方法/规则（Resolve 官方产品/文档入口，不是第三方教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
