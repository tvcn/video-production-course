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
---
<!-- DEEP_DIVE_START -->
<p>移除电线、麦克风、灯架前，先看背景：纯墙容易补，纹理、树叶、人群难补。拍摄时多拍一条“干净板”或空镜，后期才有源可补。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="cleanup-core">
  <img src="/images/diagrams/zh/cleanup.svg" alt="清理：去掉穿帮，不擦掉信息的结构示意图。">
  <figcaption>看“先列必须保留的信息：人脸、文字、动作”和“只擦错误物件，不要擦掉背景纹理”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：擦除后匹配颗粒、噪点和运动模糊

结论：清理穿帮不是把画面擦空，而是去掉错误的东西，保留观众需要的信息。

<p><strong>擦除先问“背景有没有信息”</strong></p>
<p>擦除后匹配颗粒、噪点和运动模糊；静止帧干净、一动就露馅，是最常见的失败。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先列必须保留的信息：人脸、文字、动作；只擦错误物件，擦完在 100% 和 50% 各看一遍 | 不要擦掉叙事信息。移走一个关键道具、一个路标，可能改变观众对空间的理解；先确认它不重要 |
| 现场条件 | 现场做法：先列必须保留的信息：人脸、文字、动作 | 别为了干净擦掉信息；脸和文字没了，镜头就废了 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>不要擦掉叙事信息。移走一个关键道具、一个路标，可能改变观众对空间的理解；先确认它不重要。</p>

## 怎么做

<p>先列必须保留的信息：人脸、文字、动作；只擦错误物件，擦完在 100% 和 50% 各看一遍。</p>

<ol><li>先列必须保留的信息：人脸、文字、动作。</li><li>只擦错误物件，不要擦掉背景纹理。</li><li>擦完在 100% 和 50% 各看一遍，确认补丁不显眼。</li></ol>

## 完整例子

条件：清理穿帮不是把画面擦空

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 先列必须保留的信息：人脸、文字、动作 | 人脸、文字和动作都还在，擦掉的只有错误物件。 |
| 2 | 只擦错误物件，不要擦掉背景纹理 | 补丁在 100% 和 50% 下都不显眼，纹理接得上。 |
| 3 | 擦完在 100% 和 50% 各看一遍，确认补丁不显眼 | 前后对比能指出擦掉了什么，而不是整块重绘。 |

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、2、100、50、3、100 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 不要擦掉叙事信息 | 先列必须保留的信息：人脸、文字、动作。 | 只擦错误物件，不要擦掉背景纹理。 | 人脸、文字和动作都还在，擦掉的只有错误物件。 |
| 别为了干净擦掉信息；脸和文字没了，镜头就废了。 | 擦完在 100% 和 50% 各看一遍，确认补丁不显眼。 | 只做到“人脸、文字和动作都还在 | 补丁在 100% 和 50% 下都不显眼，纹理接得上。 |
| 清理穿帮不是把画面擦空 | 擦除后匹配颗粒、噪点和运动模糊 | 别为了干净擦掉信息；脸和文字没了，镜头就废了。 | 前后对比能指出擦掉了什么，而不是整块重绘。 |

## 失败与修复

<p>别为了干净擦掉信息；脸和文字没了，镜头就废了。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“人脸、文字和动作都还在，擦掉的只有错误物件”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“补丁在 100% 和 50% 下都不显眼，纹理接得上”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别为了干净擦掉信息；脸和文字没了，镜头就废了。</li></ul>

## 可复用产出

<a href="../../assets/templates/cleanup-record.zh.md" download>下载清理：去掉穿帮，不擦掉信息工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“不要擦掉叙事信息”，优先动作是“先列必须保留的信息：人脸、文字、动作。”，验证时看“人脸、文字和动作都还在，擦掉的只有错误物件。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“先列必须保留的信息：人脸、文字、动作。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 人脸、文字和动作都还在，擦掉的只有错误物件。</li><li><strong>2.</strong> 补丁在 100% 和 50% 下都不显眼，纹理接得上。</li><li><strong>3.</strong> 前后对比能指出擦掉了什么，而不是整块重绘。</li></ul>

<ul><li>人脸、文字和动作都还在，擦掉的只有错误物件。</li><li>补丁在 100% 和 50% 下都不显眼，纹理接得上。</li><li>前后对比能指出擦掉了什么，而不是整块重绘。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>拿一段 30 秒素材做 A/B，只改“先列必须保留的信息：人脸、文字、动作”；记下一个时间码和一处差异，再决定是否保留。</p>



<figure class="article-photo" data-media-id="photo-post-body-camera-police-body-camera-bodyworn-794101" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-body-camera-police-body-camera-bodyworn-794101-400.webp 640w, /assets/media/derived/photo-post-body-camera-police-body-camera-bodyworn-794101-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-body-camera-police-body-camera-bodyworn-794101-800.webp" alt="清理：去掉穿帮，不擦掉信息 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="778" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：清理：去掉穿帮，不擦掉信息。 <span class="media-credit">摄影：Utility Inc from Pixabay · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-amirbahram-kavianpour-studio-padan-studio-201903-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-amirbahram-kavianpour-studio-padan-studio-201903-2-400.webp 640w, /assets/media/derived/photo-post-amirbahram-kavianpour-studio-padan-studio-201903-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-amirbahram-kavianpour-studio-padan-studio-201903-2-800.webp" alt="清理：去掉穿帮，不擦掉信息 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：清理：去掉穿帮，不擦掉信息。 <span class="media-credit">摄影：Padan Art Group · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [穿帮了](https://tvcn.org/article/method-continuity-break/)，下游读 [信息动画：一条线只讲一件事](https://animation.tvcn.org/article/mg-infographic/)，横向读 [遮罩：一笔一笔跟](https://post.tvcn.org/article/rotoscoping/)。

## 参考与延伸阅读

- [S30] [DaVinci Resolve：官方文档](https://www.blackmagicdesign.com/products/davinciresolve) — 2026-11-26 访问。用于核对「擦除先问“背景有没有信息”」一节的术语/方法/规则（Resolve 官方产品/文档入口，不是第三方教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->

