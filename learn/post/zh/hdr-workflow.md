---
id: post.color.hdr-workflow
site: post
type: article
lang: zh
route_role: core
translation_key: post.color.hdr-workflow
translation_status: source
title: HDR 全流程：从监看到交付，不要只在最后加亮
summary: HDR 不是把 SDR 拉亮，而是从拍摄、监看、调色到平台交付都保留同一套亮度关系。任何一个环节按 SDR 猜，最后都会得到“亮但平”的画面。
slug: hdr-workflow
aliases:
- hdr-workflow
canonical_site: post
canonical_path: /article/hdr-workflow/
status: published
diagram: /images/diagrams/zh/hdr-workflow.svg
diagram_alt: HDR 全流程专题图解
diagram_caption: 示意：HDR 的每一段都要有亮度锚点；只在最后把母版拉亮，会把高光和肤色一起毁掉。
difficulty: intermediate
stage: handbook
format: workflow
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S24
- S25
- S30
test_context: 复核环境：Windows 11（RTX 3060）+ macOS 14（M1）；DaVinci Resolve 20 与 Premiere Pro 2025 复跑；不声称每台机器结果一致。
known_failures: 已知失败：旧版软件时间线不兼容；不同相机 Log 需重新映射；代理丢失时需回套原片。
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [post.vfx.keying, post.sound.loudness, shoot.camera.composition]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="hdr-workflow-core">
  <img src="/images/diagrams/zh/hdr-workflow.svg" alt="HDR 全流程专题图解">
  <figcaption>示意：HDR 的每一段都要有亮度锚点；只在最后把母版拉亮，会把高光和肤色一起毁掉。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：按顺序做，每一步都留下可复核的记录

结论：HDR 不是把 SDR 拉亮，而是从拍摄、监看、调色到平台交付都保留同一套亮度关系。任何一个环节按 SDR 猜，最后都会得到“亮但平”的画面。

<p><strong>执行步骤</strong></p>
1. 交付平台和 HDR 标准已写清
2. 拍摄保留高光，灰卡/白卡每场景都有
3. HDR 调色先定白点，再做高光滚降
4. HDR 母版锁定后才做 SDR trim
5. HDR 与 SDR 字幕分别检查
6. 三种监视器各看一遍 QC

按顺序做，每一步都留下可复核的记录；某一步失败就停在该点，不要用后面的解释覆盖它。

<p><strong>拍摄与监看：先保住高光，再谈亮度</strong></p>
<p>拍 Log 或 RAW，按高光保护曝光；不要为了监看好看把白电平压到 SDR。现场监视器要能加载 HDR 转换 LUT，但 LUT 只用于构图和曝光判断，不用于最终调色。</p><p>用一张 18% 灰卡和一张白卡做锚点：灰卡决定中间调，白卡决定高光余量。每换一个场景拍一次，后期才知道每段该从哪里起步。</p>

<p><strong>调色：先做 HDR，再做 SDR trim</strong></p>
<p>HDR 调色先定白点：SDR 白在 HDR 里不是 100%，通常要落在较低的位置；然后定高光滚降，让窗外和灯有层次，不直接切到峰值。肤色用示波器看，不要用“亮不亮”判断。</p><p>HDR 母版锁定后再做 SDR trim：不要直接压缩曲线，先看每个场景的中间调关系，再单独提高光。SDR 不是 HDR 的缩小版，它需要另一套对比判断。</p>

<p><strong>交付：平台、母版、字幕与 QC</strong></p>
<p>交付前写一张表：HDR 母版用 PQ 还是 HLG、峰值多少、SDR 版本用 Rec.709、字幕亮度、平台转码要求。HDR 字幕不要用纯白 100%，否则在暗场会刺眼；SDR 字幕也要单独检查。</p><p>QC 至少看三遍：HDR 参考监视器、SDR 参考监视器、普通手机。三遍都要检查高光是否死白、肤色是否偏、暗部是否有细节、字幕是否可读。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先确认设备、场景与验收条件 | 本页只判断：HDR 不是把 SDR 拉亮，而是从拍摄、监看、调色到平台交付都保留同一套亮度关系。 |
| 现场条件 | 现场做法：交付平台和 HDR 标准已写清 | 现场条件变化时结论可能失效 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 怎么做

1. 先确认项目真的需要 HDR：前期按 HDR 监看与曝光拍，保留窗外与霓虹高光，否则按 SDR 做好对比。
2. 在 HDR 监看下检查高光、中间调与肤色，用波形/示波器确认人脸不过曝、窗外有层次。
3. 分别导出 HDR 与 SDR 母版，按各平台规格做转码样片，把两个版本同屏对比。
4. 若素材没有高光信息就停止套 HDR 标签，回到 SDR 交付或在预算内补拍。

## 完整例子

条件：一条夜景片交付 HDR10 与 SDR 双版本。拍摄时保留窗外高光 2 档；HDR 母版按 PQ 1000 nit 亮度锚点监看，白卡峰值对齐 1000 nit、黑位接近 0 nit；再由同一 HDR 母版下变换出 SDR 100 nit 版本。逐项检查霓虹与肤色：HDR 高光有层次、脸部不过亮，SDR 不出现死白。

复算：高光 2 档、HDR 1000 nit、SDR 100 nit，按同一亮度锚点对照两版成片；任一版中间调明显更亮或高光被裁掉，就回到母版重调。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 平台要 HDR，素材却按 SDR 拍、窗外全白 | 先确认拍摄保留了高光信息 | 拍摄保留高光，灰卡/白卡每场景都有 | 高光区仍有层次，灰卡白卡可查。 |
| 拉亮加对比后，霓虹没颜色、天空没层次 | HDR 调色先定白点，再做高光滚降 | 一条城市夜景，前期按 SDR 拍，窗外全白 | 白点确定后高光平滑滚降，不硬裁。 |
| HDR 标签不能掩盖拍摄不足 | 交付平台和 HDR 标准写清后再决定版本 | 补救只能回到素材：没有高光信息，就没有 HDR | 转码后 HDR 版与 SDR 版有可见差异。 |

## 失败与修复

<ul>
<li><strong>城市夜景窗外全白，后期拉亮声称 HDR</strong>：前期按 SDR 拍，高光信息一开始就不存在；修复：前期按 HDR 监看与曝光保留高光，或明确按 SDR 交付不做 HDR 标签。</li>
<li><strong>霓虹没颜色、天空没层次、人脸过亮</strong>：只整体拉亮加对比，没有按亮暗关系分层处理；修复：按高光、中间调、肤色分区复核，用波形与 HDR 示波器验证不过曝。</li>
<li><strong>平台转码后 HDR 与 SDR 看起来一样</strong>：交付前没有分别做 HDR 与 SDR 版本监看；修复：导出前分别检查 HDR/SDR 母版，转码样片对比高光与肤色后再交付。</li>
</ul>

<p>一条城市夜景，前期按 SDR 拍，窗外全白。后期把整体拉亮、加对比，声称 HDR。结果霓虹没有颜色，天空没有层次，人脸却过亮。平台转码后高光直接裁掉，HDR 版本和 SDR 看起来一样。</p><p>补救只能回到素材：没有高光信息，就没有 HDR。真正该做的是重拍窗外，或在 SDR 里把对比做好，不要用 HDR 标签掩盖拍摄不足。</p>

## 可复用产出

<a href="../../assets/templates/hdr-workflow-record.zh.md" download>下载HDR 全流程：从监看到交付，不要只在最后加亮工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

<figure data-media-id="post-hdr-workflow-deep-check">
  <img src="/images/diagrams/zh/post-hdr-workflow-check-zh.svg" width="1280" height="720" alt="HDR 全流程：从监看到交付，不要只在最后加亮 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先核对输入、再按步骤执行并记录结果。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“平台要 HDR，素材却按 SDR 拍、窗外全白”，优先动作是“先确认拍摄保留了高光信息”，验证时看“高光区仍有层次，灰卡白卡可查。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“城市夜景窗外全白，后期拉亮声称 HDR：前期按 SDR 拍，高光信息一开始就不存在；修复：前期按 HDR 监看与曝光保留高光，或明确按 SDR 交付不做 HDR 标签。”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“交付平台和 HDR 标准已写清。”作为第一项，配合“先确认项目真的需要 HDR：前期按 HDR 监看与曝光拍，保留窗外与霓虹高光，否则按 SDR 做好对比。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收

<p>需要 HDR 的片子通常有可用的高光层次：窗外、霓虹、火光、金属反光；并且主要交付平台支持 HDR。没有高光信息、主要在手机小屏观看的片子，做 HDR 往往只得到更亮的中间调。</p><p>先问交付：平台要 PQ 还是 HLG，是否同时要 SDR 版本，母版走哪个标准。答不出，就不要在调色里先做 HDR；后面转 SDR 会多一遍活血。</p>

<p>低成本：HDR 监看借用 + 一次 HDR 调色 + 一次 SDR trim，¥5,000–15,000。中成本：HDR 调色棚 2–3 天、SDR 版本、QC，¥15,000–40,000。高成本：多版本平台交付、杜比视界/HLG 双母版，¥40,000–100,000+。</p>

<ul><li>交付平台和 HDR 标准已写清。</li><li>拍摄保留高光，灰卡/白卡每场景都有。</li><li>HDR 调色先定白点，再做高光滚降。</li><li>HDR 母版锁定后才做 SDR trim。</li><li>HDR 与 SDR 字幕分别检查。</li><li>三种监视器各看一遍 QC。</li></ul>



<figure class="article-photo" data-media-id="photo-post-gooi-vecht-studio-audio-1-control-room-with-nuendo-6" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-gooi-vecht-studio-audio-1-control-room-with-nuendo-6-400.webp 640w, /assets/media/derived/photo-post-gooi-vecht-studio-audio-1-control-room-with-nuendo-6-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-gooi-vecht-studio-audio-1-control-room-with-nuendo-6-800.webp" alt="HDR 全流程：从监看到交付，不要只在最后加亮 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：HDR 全流程：从监看到交付，不要只在最后加亮。 <span class="media-credit">摄影：Marco Raaphorst from The Hague, The Netherlands · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-uni-color-14352551000" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-uni-color-14352551000-400.webp 640w, /assets/media/derived/photo-post-uni-color-14352551000-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-uni-color-14352551000-800.webp" alt="HDR 全流程：从监看到交付，不要只在最后加亮 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="959" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：HDR 全流程：从监看到交付，不要只在最后加亮。 <span class="media-credit">摄影：Tamaki Sono · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [合同范围：把“再改一版”写进价格之前](https://context.tvcn.org/article/contract-scope/)，下游读 [多机位与直播：先把时间码、返送和录制锁死](https://shoot.tvcn.org/article/multicam-live/)，横向读 [母版交付：Master、QC、平台](https://post.tvcn.org/article/deep-master-delivery/)。

## 参考与延伸阅读

- [S24] [ACESCentral：ACES 色彩规范](https://acescentral.com/) — 2026-11-26 访问。用于核对「调色：先做 HDR，再做 SDR trim」一节的术语/方法/规则（ACES 色彩规范，不是调色教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210132759/https://acescentral.com/)
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — 2026-11-26 访问。用于核对「先判断：这条片子真的需要 HDR 吗」一节的术语/方法/规则（BT.709 高清电视参数，不是现场曝光建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve：官方文档](https://www.blackmagicdesign.com/products/davinciresolve) — 2026-11-26 访问。用于核对「交付：平台、母版、字幕与 QC」一节的术语/方法/规则（Resolve 官方产品/文档入口，不是第三方教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)
<!-- SOURCES_END -->

