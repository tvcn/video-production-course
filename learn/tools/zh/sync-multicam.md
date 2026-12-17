---
id: tools.tutorial.sync-multicam
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.tutorial.sync-multicam
translation_status: source
title: 多机位同步：时间码与手动
summary: 多机位同步先对时间码，再用拍手兜底；两样都做，剪辑才敢切。
slug: sync-multicam
aliases:
- sync-multicam
canonical_site: tools
canonical_path: /article/sync-multicam/
status: published
diagram: /images/diagrams/zh/sync-multicam.svg
diagram_alt: 多机位同步：时间码与手动的结构示意图。
diagram_caption: 看“时间码同步后，再拍手一次”和“剪辑里建多机位片段”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.test.test-protocols, tools.capability.timecode, shoot.camera.composition]
source_kind: sourced
sources:
- S23
- S67
- S67
---
<!-- DEEP_DIVE_START -->
<p>没有时间码时，用一声拍手、一句台词或闪光作为共同事件。每台机器都拍到，剪辑时按波形对齐；不要靠“看起来差不多”手动拖。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="sync-multicam-core">
  <img src="/images/diagrams/zh/sync-multicam.svg" alt="多机位同步：时间码与手动的结构示意图。">
  <figcaption>看“时间码同步后，再拍手一次”和“剪辑里建多机位片段”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-sync-multicam-deep-check">
  <img src="/images/diagrams/zh/tools-sync-multicam-check-zh.svg" width="1280" height="720" alt="多机位同步：时间码与手动 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：时间码同步后；剪辑里建多机位片段。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：开机前统一帧率、快门和录音采样率

结论：多机位同步先对时间码，再用拍手兜底；两样都做，剪辑才敢切。

<p><strong>多机位先给一个“共同事件”</strong></p>
<p>开机前统一帧率、快门和录音采样率；不同帧率的多机位，后期只能靠变速，会破坏声音同步。</p>

<p><strong>多机同步：时间码优先，clap 兜底</strong></p>
<p>多机位最怕“看起来对齐、实际差 2 帧”。有时间码就 jam，没有就每台机拍一次 clap；后期先对齐波形，再微调帧。</p>
<ol><li>开机前统一帧率和时间码；不同帧率不要混在同一时间线。</li><li>每台机拍手拍 3 次，每次间隔 1 秒；后期用第一次拍手对齐。</li><li>对齐后随机抽一个动作，逐机检查；差 1 帧可以接受，差 2 帧以上要查漂移。</li></ol>
<p>验收：三机同时拍一个秒表，暂停在同一帧，三机读数一致；不一致，回到时间码或帧率。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：时间码同步后，再拍手一次；剪辑里建多机位片段，按机位图切换 | 同步一次不等于全程同步。长时间拍摄会有漂移，每 20–30 分钟重新对一次，或使用时间码 |
| 现场条件 | 现场做法：时间码同步后，再拍手一次 | 别只靠时间码；一台机没对码，整组多机位都偏 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>同步一次不等于全程同步。长时间拍摄会有漂移，每 20–30 分钟重新对一次，或使用时间码。</p>

## 怎么做

<p>时间码同步后，再拍手一次；剪辑里建多机位片段，按机位图切换。</p>

<ol><li>时间码同步后，再拍手一次。</li><li>剪辑里建多机位片段。</li><li>按机位图切换，不靠记忆。</li></ol>

## 完整例子

条件：多机位同步先对时间码

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 时间码同步后，再拍手一次 | 所有机位时间码同步，另有一次拍手兜底。 |
| 2 | 剪辑里建多机位片段 | 剪辑里建立了多机位片段，机位数量正确。 |
| 3 | 按机位图切换，不靠记忆 | 切换按机位图，能说清每个镜头来自哪台。 |

复算：时间码同步后再拍手 1 次兜底，剪辑里建 1 个多机位片段，按机位图切换 3 台机位，回放能说清每个镜头来自哪台。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 同步一次不等于全程同步 | 时间码同步后，再拍手一次。 | 剪辑里建多机位片段。 | 所有机位时间码同步，另有一次拍手兜底。 |
| 别只靠时间码；一台机没对码，整组多机位都偏。 | 按机位图切换，不靠记忆。 | 只做到“所有机位时间码同步 | 剪辑里建立了多机位片段，机位数量正确。 |
| 多机位同步先对时间码 | 开机前统一帧率、快门和录音采样率 | 别只靠时间码；一台机没对码，整组多机位都偏。 | 切换按机位图，能说清每个镜头来自哪台。 |

## 失败与修复

<p>别只靠时间码；一台机没对码，整组多机位都偏。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“所有机位时间码同步，另有一次拍手兜底”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“剪辑里建立了多机位片段，机位数量正确”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别只靠时间码；一台机没对码，整组多机位都偏。</li></ul>

## 可复用产出

<a href="../../assets/templates/sync-multicam-record.zh.md" download>下载多机位同步：时间码与手动工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“同步一次不等于全程同步”，优先动作是“时间码同步后，再拍手一次。”，验证时看“所有机位时间码同步，另有一次拍手兜底。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“时间码同步后，再拍手一次。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 所有机位时间码同步，另有一次拍手兜底。</li><li><strong>2.</strong> 剪辑里建立了多机位片段，机位数量正确。</li><li><strong>3.</strong> 切换按机位图，能说清每个镜头来自哪台。</li></ul>

<ul><li>所有机位时间码同步，另有一次拍手兜底。</li><li>剪辑里建立了多机位片段，机位数量正确。</li><li>切换按机位图，能说清每个镜头来自哪台。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>用现有器材做 60 秒测试，只测“时间码同步后，再拍手一次”；记下两个数字：一个是你需要的，一个是器材实际给出的。</p>



<figure class="article-photo" data-media-id="photo-tools-cement-mixer-trucks-in-bulgaria" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-cement-mixer-trucks-in-bulgaria-400.webp 640w, /assets/media/derived/photo-tools-cement-mixer-trucks-in-bulgaria-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-cement-mixer-trucks-in-bulgaria-800.webp" alt="多机位同步：时间码与手动 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="840" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：多机位同步：时间码与手动。 <span class="media-credit">摄影：Yordan Zanev · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-astoria-gateway-cinema" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-astoria-gateway-cinema-400.webp 640w, /assets/media/derived/photo-tools-astoria-gateway-cinema-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-astoria-gateway-cinema-800.webp" alt="多机位同步：时间码与手动 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：多机位同步：时间码与手动。 <span class="media-credit">摄影：Bobjgalindo · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [时间不够](https://tvcn.org/article/method-deadline/)，下游读 [多机位同步：时间码与机位图](https://shoot.tvcn.org/article/multicam-sync/)，横向读 [双系统合板：拍手与时间码](https://tools.tvcn.org/article/dual-system-sync/)。

## 参考与延伸阅读

- [S23] [SMPTE：标准入口](https://www.smpte.org/standards) — 2026-11-26 访问。用于核对「多机同步：时间码优先，clap 兜底」一节的术语/方法/规则（SMPTE 标准入口，不是具体机型参数）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
- [S67] [IETF：RFC 8216（HLS）](https://datatracker.ietf.org/doc/html/rfc8216) — 2026-11-26 访问。用于核对「多机位先给一个“共同事件”」一节的术语/方法/规则（HLS 协议规范，不是直播运营建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261208095925/https://datatracker.ietf.org/doc/html/rfc8216)
<!-- SOURCES_END -->

