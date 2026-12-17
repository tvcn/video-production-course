---
id: post.color.hdr
site: post
type: article
lang: zh
route_role: core
translation_key: post.color.hdr
translation_status: source
title: HDR：先有 HDR 的素材和监看
summary: HDR 不是把 SDR 拉亮；拍摄、监看、交付都得真的支持 HDR。
slug: hdr
aliases:
- hdr
canonical_site: post
canonical_path: /article/hdr/
status: published
diagram: /images/diagrams/zh/hdr.svg
diagram_alt: HDR：先有 HDR 的素材和监看的结构示意图。
diagram_caption: 看“确认监看支持 HDR，素材有 10-bit 和 Log”和“交付 HDR10 或 HLG 时单独做一版，不要从 SDR 拉”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.color.hdr-workflow, post.vfx.keying, shoot.camera.composition]
source_kind: sourced
sources:
- S24
- S25
- S30
- S26
---
<!-- DEEP_DIVE_START -->
<p>HDR 不是把暗部无限拉亮，而是保留从窗到暗角的信息。曝光时让高光刚好不贴顶，用假色或波形确认；暗部留噪声空间，后期再决定压多少。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="hdr-core">
  <img src="/images/diagrams/zh/hdr.svg" alt="HDR：先有 HDR 的素材和监看的结构示意图。">
  <figcaption>看“确认监看支持 HDR，素材有 10-bit 和 Log”和“交付 HDR10 或 HLG 时单独做一版，不要从 SDR 拉”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-hdr-deep-check">
  <img src="/images/diagrams/zh/post-hdr-check-zh.svg" width="1280" height="720" alt="HDR：先有 HDR 的素材和监看 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：确认监看支持 HDR；交付 HDR10 或 HLG 时。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：交付前用目标屏幕看一遍：HDR 母版在普通屏上可能发灰

结论：HDR 不是把 SDR 拉亮；拍摄、监看、交付都得真的支持 HDR。

<p><strong>HDR 先保高光，再谈“亮”</strong></p>
<p>交付前用目标屏幕看一遍：HDR 母版在普通屏上可能发灰，需要单独做 SDR 版本，不要一版通投。</p>

<p><strong>HDR 先有监看，再谈交付</strong></p>
<p>没有 HDR 监视器就做 HDR，等于闭眼调色。先确认监看链路：摄影机 log → HDR 监视器 → 交付 PQ/HLG；任何一段是 SDR，都只能做“猜”。</p>
<ol><li>监看亮度按交付标准设置，不要用电视默认“鲜艳”模式；环境光保持低。 </li><li>先在 PQ 里调高光，再做 SDR trim；不要用 SDR 版本反推 HDR。</li><li>交付前在普通 SDR 电视上看一遍，确认高光不刺眼、暗部不死黑。</li></ol>
<p>验收：HDR 和 SDR 两版都看，肤色一致、高光有细节；只有一版能看，说明转换不是可逆的。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先确认监看支持 HDR、素材有 10-bit 和 Log；交付 HDR10 或 HLG 时单独做一版，不要从 SDR 拉 | HDR 不是风格滤镜。没有 HDR 屏幕和正确元数据，观众看到的可能比 SDR 更差；先确认交付链，再决定拍不拍 |
| 现场条件 | 现场做法：确认监看支持 HDR，素材有 10-bit 和 Log | 别把 SDR 拉亮当 HDR；高光是假的，暗部也没有信息 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>HDR 不是风格滤镜。没有 HDR 屏幕和正确元数据，观众看到的可能比 SDR 更差；先确认交付链，再决定拍不拍。</p>

## 怎么做

<p>先确认监看支持 HDR、素材有 10-bit 和 Log；交付 HDR10 或 HLG 时单独做一版，不要从 SDR 拉。</p>

<ol><li>确认监看支持 HDR，素材有 10-bit 和 Log。</li><li>交付 HDR10 或 HLG 时单独做一版。</li><li>不要从 SDR 版本拉亮，保留 HDR 的高光和暗部。</li></ol>

## 完整例子

条件：HDR 不是把 SDR 拉亮；

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 确认监看支持 HDR，素材有 10-bit 和 Log | 素材是 10-bit Log，监看链路真的支持 HDR。 |
| 2 | 交付 HDR10 或 HLG 时单独做一版 | HDR 版是单独做的，不是从 SDR 拉亮。 |
| 3 | 不要从 SDR 版本拉亮，保留 HDR 的高光和暗部 | HDR 和 SDR 两版都看一遍，高光与暗部都能各自成立 |

复算：素材是 10-bit Log，HDR10 与 HLG 2 个版本各自单独做，SDR 1 版不从它拉亮；2 版各看 1 遍，高光与暗部都成立才通过。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| HDR 不是风格滤镜 | 确认监看支持 HDR，素材有 10-bit 和 Log。 | 交付 HDR10 或 HLG 时单独做一版。 | 素材是 10-bit Log，监看链路真的支持 HDR。 |
| 别把 SDR 拉亮当 HDR | 不要从 SDR 版本拉亮，保留 HDR 的高光和暗部。 | 只做到“素材是 10-bit Log | HDR 版是单独做的，不是从 SDR 拉亮。 |
| HDR 不是把 SDR 拉亮； | 交付前用目标屏幕看一遍：HDR 母版在普通屏上可能发灰 | 别把 SDR 拉亮当 HDR | HDR 和 SDR 两版都看一遍，高光与暗部都能各自成立 |

## 失败与修复

<p>别把 SDR 拉亮当 HDR；高光是假的，暗部也没有信息。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“素材是 10-bit Log，监看链路真的支持 HDR”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“HDR 版是单独做的，不是从 SDR 拉亮”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别把 SDR 拉亮当 HDR；高光是假的，暗部也没有信息。</li></ul>

## 可复用产出

<a href="../../assets/templates/hdr-record.zh.md" download>下载HDR：先有 HDR 的素材和监看工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“HDR 不是风格滤镜”，优先动作是“确认监看支持 HDR，素材有 10-bit 和 Log。”，验证时看“素材是 10-bit Log，监看链路真的支持 HDR。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“确认监看支持 HDR，素材有 10-bit 和 Log。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 素材是 10-bit Log，监看链路真的支持 HDR。</li><li><strong>2.</strong> HDR 版是单独做的，不是从 SDR 拉亮。</li><li><strong>3.</strong> HDR 和 SDR 两版都看一遍，高光与暗部都能各自成立。</li></ul>

<ul><li>素材是 10-bit Log，监看链路真的支持 HDR。</li><li>HDR 版是单独做的，不是从 SDR 拉亮。</li><li>HDR 和 SDR 两版都看一遍，高光与暗部都能各自成立。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>拿一段 30 秒素材做 A/B，只改“确认监看支持 HDR，素材有 10-bit 和 Log”；记下一个时间码和一处差异，再决定是否保留。</p>



<figure class="article-photo" data-media-id="photo-post-video-production-workers-in-studio-studying-bank-of" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-video-production-workers-in-studio-studying-bank-of-400.webp 640w, /assets/media/derived/photo-post-video-production-workers-in-studio-studying-bank-of-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-video-production-workers-in-studio-studying-bank-of-800.webp" alt="HDR：先有 HDR 的素材和监看 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="867" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：HDR：先有 HDR 的素材和监看。 <span class="media-credit">摄影：Ryan Hagerty · Public Domain · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-general-cargo-ship-che-imo-9375290-maneuvering-a" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-general-cargo-ship-che-imo-9375290-maneuvering-a-400.webp 640w, /assets/media/derived/photo-post-general-cargo-ship-che-imo-9375290-maneuvering-a-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-general-cargo-ship-che-imo-9375290-maneuvering-a-800.webp" alt="HDR：先有 HDR 的素材和监看 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="640" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：HDR：先有 HDR 的素材和监看。 <span class="media-credit">摄影：DmitTrix · CC BY 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [素材安全：客户隐私与泄露](https://context.tvcn.org/article/data-security/)，下游读 [直播链：无线、监看、时码](https://tools.tvcn.org/article/deep-live-stream-chain/)，横向读 [LUT：起点不是终点](https://post.tvcn.org/article/lut/)。

## 参考与延伸阅读

- [S24] [ACESCentral：ACES 色彩规范](https://acescentral.com/) — 2026-11-26 访问。用于核对「HDR 先保高光，再谈“亮”」一节的术语/方法/规则（ACES 色彩规范，不是调色教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210132759/https://acescentral.com/)
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — 2026-11-26 访问。用于核对「HDR 先有监看，再谈交付」一节的术语/方法/规则（BT.709 高清电视参数，不是现场曝光建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve：官方文档](https://www.blackmagicdesign.com/products/davinciresolve) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（Resolve 官方产品/文档入口，不是第三方教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)
<!-- SOURCES_END -->

