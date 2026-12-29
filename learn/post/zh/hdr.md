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
content_type: practical-guide
formats: []
stages: ["editing"]
---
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
</figure>

## 先看结论

<p><strong>HDR 不是把 SDR 拉亮；拍摄、监看、交付都得真的支持 HDR。</strong></p>

## HDR 先保高光，再谈“亮”

<p>交付前用目标屏幕看一遍：HDR 母版在普通屏上可能发灰，需要单独做 SDR 版本，不要一版通投。</p>

## HDR 先有监看，再谈交付

<p>没有 HDR 监视器就做 HDR，等于闭眼调色。先确认监看链路：摄影机 log → HDR 监视器 → 交付 PQ/HLG；任何一段是 SDR，都只能做“猜”。</p>
<ol><li>监看亮度按交付标准设置，不要用电视默认“鲜艳”模式；环境光保持低。 </li><li>先在 PQ 里调高光，再做 SDR trim；不要用 SDR 版本反推 HDR。</li><li>交付前在普通 SDR 电视上看一遍，确认高光不刺眼、暗部不死黑。</li></ol>
<p>验收：HDR 和 SDR 两版都看，肤色一致、高光有细节；只有一版能看，说明转换不是可逆的。</p>

## 适用范围与边界

<p>HDR 不是风格滤镜。没有 HDR 屏幕和正确元数据，观众看到的可能比 SDR 更差；先确认交付链，再决定拍不拍。</p>
<ul><li>别把 SDR 拉亮当 HDR；高光是假的，暗部也没有信息</li></ul>

## 操作步骤

<ol><li>确认监看支持 HDR，素材有 10-bit 和 Log。</li><li>交付 HDR10 或 HLG 时单独做一版。</li><li>不要从 SDR 版本拉亮，保留 HDR 的高光和暗部。</li></ol>

## 常见错误

<p>若「素材是 10-bit Log，监看链路真的支持 HDR」没过关，别急着交付。先修正问题，再重做这一步；失败留到后期只会更贵。</p>

## 完整例子

<p>教学假设：10 秒日落城市。拍摄用 10-bit Log 并开着 HDR 监看；单独导出一版 HLG 或 HDR10，从原始素材调而不是把 SDR 拉亮；在真 HDR 屏上确认云层高光和招牌暗部同时可见，再交付。</p>

## 可复用产出

<a href="../../assets/templates/hdr-record.zh.md" download>下载HDR：先有 HDR 的素材和监看工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 素材是 10-bit Log，监看链路真的支持 HDR。 | 通过/不通过，记日期 |
| 检查 2 | HDR 版是单独做的，不是从 SDR 拉亮。 | 通过/不通过，记日期 |
| 检查 3 | HDR 和 SDR 两版都看一遍，高光与暗部都能各自成立。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S24] [No Film School：如何起步一家视频制作公司](https://nofilmschool.com/how-start-video-production-company) — 2026-11-26 访问。用于核对「HDR 先保高光，再谈“亮”」一节的术语/方法/规则（ACES 色彩规范，不是调色教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — 2026-11-26 访问。用于核对「HDR 先有监看，再谈交付」一节的术语/方法/规则（BT.709 高清电视参数，不是现场曝光建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve：官方文档](https://www.blackmagicdesign.com/products/davinciresolve) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Resolve 官方产品/文档入口，不是第三方教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)

<!-- SOURCES_END -->
