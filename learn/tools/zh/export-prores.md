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
content_type: practical-guide
formats: []
stages: ["generation", "finish"]
---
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
</figure>

## 先看结论

<p><strong>ProRes 用于归档和再调色，不是给所有平台直接上传；文件大，但能再改。</strong></p>

## 三种原因

<p>针对“ProRes 导出：归档与交付”，先按三个方向排查；每轮只改“ProRes 导出：归档与交付”的一个参数，录 30 秒对照素材，把变化归到具体环节。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>原因</th><th>现场信号</th><th>5 分钟验证</th></tr></thead><tbody><tr><td>用错 profile</td><td>把 ProRes 422 LT 当母版，调色一拉就断</td><td>归档用 422 HQ 或 4444</td></tr><tr><td>色彩空间不对</td><td>Log/Rec.709 标签错，进后期偏色</td><td>按项目色彩流程选</td></tr><tr><td>存储不够</td><td>ProRes 文件大，写到一半失败</td><td>预留 2 倍空间并校验</td></tr></tbody></table></div>

## 修法

<p>ProRes 是中间片/归档格式，不是网络交付格式。先确定它在流程里的位置，再选 profile。</p><ol><li>归档/调色：ProRes 422 HQ；需要 alpha 或极致：4444。</li><li>代理/粗剪：ProRes Proxy 或 422 LT，不要用于最终母版。</li><li>保留源帧率、色彩空间和音频通道，不要在这一步改。</li><li>导出后做 checksum，确认文件完整。</li></ol>

## 适用范围与边界

<p>这一页只处理「ProRes 导出：归档与交付」。如果你的问题其实是开机曝光检查：波形、斑马、假色、监视器：亮度、波形、LUT、构图：先让观众知道看哪里，先读对应页面把前提解决，再回这里；不要把本页的步骤硬套到那些场景。</p>

## 操作步骤

<ol><li>归档用 ProRes 422 HQ。</li><li>交付用 422。</li><li>不要给平台传 ProRes，文件太大。</li><li>看目标：是归档、调色中间片还是网络交付。</li><li>用 MediaInfo 检查 profile、色彩标签、音频通道。</li><li>在目标 NLE 里导入，确认无需转码、无偏色。</li></ol>

## 完整例子

代入本页对象复现一次：归档用 ProRes 422 HQ。

复算：归档用 ProRes 422 HQ、客户交付用 422，平台上传版另出 H.264，预留 2 倍空间并校验，用 60 秒素材做 10 分钟测试。

## 可复用产出

<a href="../../assets/templates/export-prores-record.zh.md" download>下载ProRes 导出：归档与交付工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 归档文件是 ProRes 422 HQ，能再次调色。 | 通过/不通过，记日期 |
| 检查 2 | 客户交付是 422，体积在合同范围内。 | 通过/不通过，记日期 |
| 检查 3 | 平台上传版另做了 H.264，没有直接传 ProRes。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S65] [ITU-T H.264](https://www.itu.int/rec/T-REC-H.264/en) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（H.264 编码标准，不是平台上传规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261119000642/https://www.itu.int/rec/T-REC-H.264/en)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->
