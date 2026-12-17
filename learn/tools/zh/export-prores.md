---
id: tools.tutorial.export-prores
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.tutorial.export-prores
translation_status: source
title: ProRes 导出：归档与交付
summary: ProRes 用于归档和再调色，不是给所有平台直接上传；文件大，但能再改。
slug: export-prores
aliases:
- export-prores
canonical_site: tools
canonical_path: /article/export-prores/
status: published
diagram: /images/diagrams/zh/export-prores.svg
diagram_alt: ProRes 导出：归档与交付的结构示意图。
diagram_caption: 看“归档用 ProRes 422 HQ”和“交付用 422”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.tutorial.exposure-check, tools.capability.field-monitor, shoot.camera.composition]
verified: 2026-11-23
source_kind: sourced
sources:
- S65
- S29
- S35
---
<!-- DEEP_DIVE_START -->
<p>别把 ProRes 当平台交付格式；上传一半就会被压回 H.264。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="export-prores-core">
  <img src="/images/diagrams/zh/export-prores.svg" alt="ProRes 导出：归档与交付的结构示意图。">
  <figcaption>看“归档用 ProRes 422 HQ”和“交付用 422”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-export-prores-deep-check">
  <img src="/images/diagrams/zh/tools-export-prores-check-zh.svg" width="1280" height="720" alt="ProRes 导出：归档与交付 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：归档用 ProRes 422 H；交付用 422。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：针对“ProRes 导出：归档与交付”，先按三个方向排查

结论：ProRes 用于归档和再调色，不是给所有平台直接上传；文件大，但能再改。

<p><strong>三种原因</strong></p>
<p>针对“ProRes 导出：归档与交付”，先按三个方向排查；每次只改一个变量，改完录 30 秒对比，看变化跟着哪个环节走。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>原因</th><th>现场信号</th><th>5 分钟验证</th></tr></thead><tbody><tr><td>用错 profile</td><td>把 ProRes 422 LT 当母版，调色一拉就断</td><td>归档用 422 HQ 或 4444</td></tr><tr><td>色彩空间不对</td><td>Log/Rec.709 标签错，进后期偏色</td><td>按项目色彩流程选</td></tr><tr><td>存储不够</td><td>ProRes 文件大，写到一半失败</td><td>预留 2 倍空间并校验</td></tr></tbody></table></div>

<p><strong>修法</strong></p>
<p>ProRes 是中间片/归档格式，不是网络交付格式。先确定它在流程里的位置，再选 profile。</p><ol><li>归档/调色：ProRes 422 HQ；需要 alpha 或极致：4444。</li><li>代理/粗剪：ProRes Proxy 或 422 LT，不要用于最终母版。</li><li>保留源帧率、色彩空间和音频通道，不要在这一步改。</li><li>导出后做 checksum，确认文件完整。</li></ol>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：归档用 ProRes 422 HQ，交付用 422；不要给平台传 ProRes，文件太大 | 本页只解决「ProRes 导出：归档与交付」这一个问题；不替代 开机曝光检查：波形、斑马、假色、监视器：亮度、波形、LUT、构图：先让观众知道看哪里。如果现场问题属于后者，先读对应页，不要在本页继续加参数。 |
| 现场条件 | 现场做法：归档用 ProRes 422 HQ | 现场条件变化时结论可能失效 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>本页只解决「ProRes 导出：归档与交付」这一个问题；不替代 开机曝光检查：波形、斑马、假色、监视器：亮度、波形、LUT、构图：先让观众知道看哪里。如果现场问题属于后者，先读对应页，不要在本页继续加参数。</p>

## 怎么做

<p>归档用 ProRes 422 HQ，交付用 422；不要给平台传 ProRes，文件太大。</p>

<ol><li>归档用 ProRes 422 HQ。</li><li>交付用 422。</li><li>不要给平台传 ProRes，文件太大。</li></ol>

<ol><li>看目标：是归档、调色中间片还是网络交付。</li><li>用 MediaInfo 检查 profile、色彩标签、音频通道。</li><li>在目标 NLE 里导入，确认无需转码、无偏色。</li></ol>

## 完整例子

代入本页对象复现一次：归档用 ProRes 422 HQ。


复算：归档用 ProRes 422 HQ、客户交付用 422，平台上传版另出 H.264，预留 2 倍空间并校验，用 60 秒素材做 10 分钟测试。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 本页只解决「ProRes 导出：归档与交付」这一个问题 | 归档用 ProRes 422 HQ。 | 交付用 422。 | 归档文件是 ProRes 422 HQ，能再次调色。 |
| 本页只解决「ProRes 导出：归档与交付」这一个问题 | 不要给平台传 ProRes，文件太大。 | 只做到“归档文件是 ProRes 422 HQ | 客户交付是 422，体积在合同范围内。 |
| ProRes 用于归档和再调色 | 针对“ProRes 导出：归档与交付”，先按三个方向排查 | 处理“ProRes 导出：归档与交付”时 | 平台上传版另做了 H.264，没有直接传 ProRes。 |

## 失败与修复

<p>处理“ProRes 导出：归档与交付”时，下面三种做法会更糟；先选一个替换动作，别同时改三个变量。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>失败做法</th><th>为什么会更糟</th><th>替换动作</th></tr></thead><tbody><tr><td>拿 ProRes 上传平台</td><td>文件巨大，平台拒收或转码</td><td>网络交付另出 H.264</td></tr><tr><td>用 LT 当母版</td><td>调色空间不足，暗部断层</td><td>母版用 HQ</td></tr><tr><td>忽略音频</td><td>ProRes 里音频通道错，后期才发现</td><td>导出前检查</td></tr></tbody></table></div>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“归档文件是 ProRes 422 HQ，能再次调色”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“客户交付是 422，体积在合同范围内”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 第 3 条验收“平台上传版另做了 H.264，没有直接传 ProRes”没人复核，交片时才发现。</li></ul>

## 可复用产出

<a href="../../assets/templates/export-prores-record.zh.md" download>下载ProRes 导出：归档与交付工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“本页只解决「ProRes 导出：归档与交付」这一个问题”，优先动作是“归档用 ProRes 422 HQ。”，验证时看“归档文件是 ProRes 422 HQ，能再次调色。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“归档用 ProRes 422 HQ。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>验收不是“感觉好了”，是这四项都能指认、能回放、能记录。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>验收项</th><th>通过线</th><th>记录</th></tr></thead><tbody><tr><td>Profile</td><td>与流程位置匹配</td><td>MediaInfo</td></tr><tr><td>色彩</td><td>标签与项目一致</td><td>导入 NLE</td></tr><tr><td>完整性</td><td>checksum 一致，可解码到最后一帧</td><td>校验</td></tr><tr><td>音频</td><td>通道/采样率正确</td><td>单独监听</td></tr></tbody></table></div>

<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 归档文件是 ProRes 422 HQ，能再次调色。</li><li><strong>2.</strong> 客户交付是 422，体积在合同范围内。</li><li><strong>3.</strong> 平台上传版另做了 H.264，没有直接传 ProRes。</li></ul>

<ul><li>归档文件是 ProRes 422 HQ，能再次调色。</li><li>客户交付是 422，体积在合同范围内。</li><li>平台上传版另做了 H.264，没有直接传 ProRes。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>用现有器材做 60 秒测试，只测“归档用 ProRes 422 HQ”；记下两个数字：一个是你需要的，一个是器材实际给出的。</p>



<figure class="article-photo" data-media-id="photo-tools-video-tech-vec1013-video-processor-audio-mixer" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-video-tech-vec1013-video-processor-audio-mixer-400.webp 640w, /assets/media/derived/photo-tools-video-tech-vec1013-video-processor-audio-mixer-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-video-tech-vec1013-video-processor-audio-mixer-800.webp" alt="ProRes 导出：归档与交付 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：ProRes 导出：归档与交付。 <span class="media-credit">摄影：Antonio Roberts from Birmingham, Britain · CC BY SA 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-l" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-l-400.webp 640w, /assets/media/derived/photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-l-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-l-800.webp" alt="ProRes 导出：归档与交付 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="850" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：ProRes 导出：归档与交付。 <span class="media-credit">摄影：Deni Williams from São Paulo, Brasil / Brazil · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [交付风险：从母版到客户回执](https://tvcn.org/article/deep-delivery-risk/)，下游读 [归档与资产复用：让下一条片子更快](https://post.tvcn.org/article/archive-reuse/)，横向读 [H.264 导出：码率与兼容](https://tools.tvcn.org/article/export-h264/)。

## 参考与延伸阅读

- [S65] [ITU-T H.264](https://www.itu.int/rec/T-REC-H.264/en) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（H.264 编码标准，不是平台上传规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261119000642/https://www.itu.int/rec/T-REC-H.264/en)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
<!-- SOURCES_END -->

