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
---
<!-- DEEP_DIVE_START -->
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
  <figcaption>开工前对照这三步现场核对：套 LUT 前先把曝光和白平衡做；套完检查黑位是否发灰、高光是否染。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：先分清三种：技术 LUT（Log→Rec.709

结论：LUT 是起点，不是终点；套完之后还要回到一级校正看黑位和高光。

<p><strong>LUT 的种类</strong></p>
<p>先分清三种：技术 LUT（Log→Rec.709、色域转换）、创意 LUT（风格）、校准 LUT（监视器/打印机）。技术 LUT 放在色彩管理的前端，创意 LUT 放在一级校正之后；不要把三者混在一个节点里。</p><p>确认 LUT 的输入色彩空间和 cube 尺寸；给 Log 素材套 Rec.709 LUT，黑位和高光一定错。</p>

<p><strong>节点顺序</strong></p>
<ol><li>先做色彩空间转换，把素材送进工作空间；不要直接套创意 LUT。</li><li>做一级校正：曝光、白平衡、黑位；让素材回到中性。</li><li>套 LUT，控制强度；再用曲线/色轮修黑位、高光、肤色。</li><li>最后做输出变换和合法化，检查波形与示波器。</li></ol>

<p><strong>套 LUT 的误用</strong></p>
<ol><li>用 LUT 修曝光：过曝的素材套 LUT 只会把高光染成一种颜色，细节回不来。</li><li>把 LUT 拉满：黑位发灰、肤色偏橙；先降到 50–70% 看还成不成立。</li><li>不同镜头套同一 LUT 不校正：镜头色偏不同，先做镜头匹配。</li><li>把创意 LUT 当技术转换：色彩空间错了，后面全错。</li></ol>

<p><strong>调色记录</strong></p>
<p>记 LUT 名称、输入色彩空间、强度、所在节点、输出变换和监看标准。交付前把整条时间线按 Rec.709 看一遍，不要只看单帧。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：套 LUT 前先把曝光和白平衡做平；套完检查黑位是否发灰、高光是否染色，再回一级校正 | 本页只解决「LUT：起点不是终点」这一个问题；不替代 母版：交付前定一个唯一版本、混音：先让对白站住，再加音乐、构图：先让观众知道看哪里。如果现场问题属于后者，先读对应页，不要在本页继续加参数。 |
| 现场条件 | 现场做法：套 LUT 前先把曝光和白平衡做平 | 现场条件变化时结论可能失效 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>本页只解决「LUT：起点不是终点」这一个问题；不替代 母版：交付前定一个唯一版本、混音：先让对白站住，再加音乐、构图：先让观众知道看哪里。如果现场问题属于后者，先读对应页，不要在本页继续加参数。</p>

## 怎么做

<p>套 LUT 前先把曝光和白平衡做平；套完检查黑位是否发灰、高光是否染色，再回一级校正。</p>

<p>把这件事拆成现场能检查的动作。</p><ol><li>套 LUT 前先把曝光和白平衡做平。</li><li>套完检查黑位是否发灰、高光是否染色。</li><li>回到一级校正修掉问题，再决定保留多少 LUT 强度。</li></ol>

## 完整例子

条件：LUT 是起点

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 套 LUT 前先把曝光和白平衡做平 | 套 LUT 前素材曝光正确、白平衡中性 |
| 2 | 套完检查黑位是否发灰、高光是否染色 | 套完后高光没有明显偏色，肤色没有统一变成橙/绿。 |
| 3 | 回到一级校正修掉问题，再决定保留多少 LUT 强度 | 降低 LUT 强度到 50%，画面仍成立 |

复算：技术、创意、校准 3 个 LUT 分开；强度先降到 50% 看黑位和高光；在高光镜与肤色镜共 2 个镜头上各看 10 秒，画面仍成立才保留。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 本页只解决「LUT：起点不是终点」这一个问题 | 套 LUT 前先把曝光和白平衡做平。 | 套完检查黑位是否发灰、高光是否染色。 | 套 LUT 前素材曝光正确、白平衡中性 |
| 本页只解决「LUT：起点不是终点」这一个问题 | 回到一级校正修掉问题，再决定保留多少 LUT 强度。 | 只做到“套 LUT 前素材已经曝光正确 | 套完后高光没有明显偏色，肤色没有统一变成橙/绿。 |
| LUT 是起点 | 先分清三种：技术 LUT（Log→Rec.709 | 第 3 条验收“降低 LUT 强度后 | 降低 LUT 强度到 50%，画面仍成立 |

## 失败与修复

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“套 LUT 前素材已经曝光正确、白平衡中性”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“套完后黑位没有发灰，高光没有明显偏色”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 第 3 条验收“降低 LUT 强度后，画面仍能回到可交付的状态”没人复核，交片时才发现。</li></ul>

## 可复用产出

<a href="../../assets/templates/lut-record.zh.md" download>下载LUT：起点不是终点工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“本页只解决「LUT：起点不是终点」这一个问题”，优先动作是“套 LUT 前先把曝光和白平衡做平。”，验证时看“套 LUT 前素材曝光正确、白平衡中性”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“套 LUT 前先把曝光和白平衡做平。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<ul><li>套 LUT 前素材曝光正确、白平衡中性；黑位在波形上不抬、不压死。</li><li>套完后高光没有明显偏色，肤色没有统一变成橙/绿。</li><li>降低 LUT 强度到 50%，画面仍成立；说明底子是对的。</li><li>记录 LUT 名称、输入色彩空间、强度、节点顺序；交付前看一遍 Rec.709。</li></ul>

<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 套 LUT 前素材已经曝光正确、白平衡中性。</li><li><strong>2.</strong> 套完后黑位没有发灰，高光没有明显偏色。</li><li><strong>3.</strong> 降低 LUT 强度后，画面仍能回到可交付的状态。</li></ul>

<ul><li>套 LUT 前素材已经曝光正确、白平衡中性。</li><li>套完后黑位没有发灰，高光没有明显偏色。</li><li>降低 LUT 强度后，画面仍能回到可交付的状态。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>拿一段 30 秒素材做 A/B，只改“套 LUT 前先把曝光和白平衡做平”；记下一个时间码和一处差异，再决定是否保留。</p>



<figure class="article-photo" data-media-id="photo-post-indomix-sound-engineer" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-indomix-sound-engineer-400.webp 640w, /assets/media/derived/photo-post-indomix-sound-engineer-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-indomix-sound-engineer-800.webp" alt="LUT：起点不是终点 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="755" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：LUT：起点不是终点。 <span class="media-credit">摄影：Apia33 · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-editing-sound" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-editing-sound-400.webp 640w, /assets/media/derived/photo-post-editing-sound-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-editing-sound-800.webp" alt="LUT：起点不是终点 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：LUT：起点不是终点。 <span class="media-credit">摄影：Ter-burg · CC BY 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [人物弧光：不是变好，是选择变了](https://story.tvcn.org/article/character-arc/)，下游读 [达芬奇节点：节点不是滤镜](https://tools.tvcn.org/article/davinci-node/)，横向读 [HDR：先有 HDR 的素材和监看](https://post.tvcn.org/article/hdr/)。

## 参考与延伸阅读

- [S24] [ACESCentral：ACES 色彩规范](https://acescentral.com/) — 2026-11-26 访问。用于核对「调色验收记录」一节的术语/方法/规则（ACES 色彩规范，不是调色教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210132759/https://acescentral.com/)
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（BT.709 高清电视参数，不是现场曝光建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve：官方文档](https://www.blackmagicdesign.com/products/davinciresolve) — 2026-11-26 访问。用于核对「节点顺序」一节的术语/方法/规则（Resolve 官方产品/文档入口，不是第三方教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)
<!-- SOURCES_END -->

