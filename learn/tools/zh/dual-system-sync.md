---
id: tools.tutorial.dual-system-sync
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.tutorial.dual-system-sync
translation_status: source
title: 双系统合板：拍手与时间码
summary: 双系统合板先拍手，再对时间码；两条都对上，后期才不用逐条听。
slug: dual-system-sync
aliases:
- dual-system-sync
canonical_site: tools
canonical_path: /article/dual-system-sync/
status: published
diagram: /images/diagrams/zh/dual-system-sync.svg
diagram_alt: 双系统合板：拍手与时间码的结构示意图。
diagram_caption: 看“拍手 3 次，录机也录”和“后期先对波形，再对时间码”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.guide.export-fail-fix, tools.tutorial.export-h264, shoot.sound.dual-system-sound]
verified: 2026-11-23
source_kind: sourced
sources:
- S23
- S67
- S67
content_type: practical-guide
formats: []
stages: ["generation"]
---
<p>别只拍一次手；一次没对上，就没有第二次可查。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="dual-system-sync-core">
  <img src="/images/diagrams/zh/dual-system-sync.svg" alt="双系统合板：拍手与时间码的结构示意图。">
  <figcaption>看“拍手 3 次，录机也录”和“后期先对波形，再对时间码”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-dual-system-sync-deep-check">
  <img src="/images/diagrams/zh/tools-dual-system-sync-check-zh.svg" width="1280" height="720" alt="双系统合板：拍手与时间码 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>双系统合板先拍手，再对时间码；两条都对上，后期才不用逐条听。</strong></p>

## 三种原因

<p>针对“双系统合板：拍手与时间码”，先按三个方向排查；要验证“双系统合板：拍手与时间码”，一次只改一个变量；30 秒对比录像会告诉你变化来自哪里。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>原因</th><th>现场信号</th><th>5 分钟验证</th></tr></thead><tbody><tr><td>没拍手</td><td>机内和录音机没有共同标记，只能靠猜</td><td>开机前拍手，画面和声音都拍到</td></tr><tr><td>时间码不同步</td><td>时码器没对、帧率不一致，越走越偏</td><td>开拍前对一次时码</td></tr><tr><td>采样率错</td><td>48kHz 和 44.1kHz 混用，合板后音调不对</td><td>统一 48kHz</td></tr></tbody></table></div>

## 修法

<p>双系统合板不靠耳朵，靠一个共同的标记。拍手是最便宜的时间码；时码器是更稳的版本。</p><ol><li>每条开机前拍手 3 秒，画面和录音都保留。</li><li>使用时码器时，开拍前对一次，收工前再对一次。</li><li>统一 48kHz/24-bit，机内也录一条参考音。</li><li>合板后从头到尾检查，重点看最后一段。</li></ol>

## 适用范围与边界

<p>本页的适用范围是「双系统合板：拍手与时间码」。像导出失败排查：编码、磁盘、权限、H.264 导出：码率与兼容、双系统录音：合板不靠猜这类问题各有专门页面，请先查那一页；本页不替它们下结论，也不在这里展开参数。</p>

## 操作步骤

<ol><li>拍手 3 次，录机也录。</li><li>后期先对波形，再对时间码。</li><li>偏差小于 1 帧才放行。</li><li>在 NLE 里对齐拍手点，看波形峰值是否和画面合上。</li><li>检查两个文件的帧率和采样率，先统一再对齐。</li><li>看最后一段是否漂移；漂移说明时码或时钟有问题。</li></ol>

## 完整例子

代入本页对象复现一次：拍手 3 次，录机也录。

复算：拍手 3 次且录机也录，取 30 秒窗口对齐；30 秒内 3 次拍手都落在 1 帧以内，才算双系统同步成立。

## 可复用产出

<a href="../../assets/templates/dual-system-sync-record.zh.md" download>下载双系统合板：拍手与时间码工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 现场拍了 3 次手，录机和摄影机都录到。 | 通过/不通过，记日期 |
| 检查 2 | 后期波形对齐和时间码对齐都做过。 | 通过/不通过，记日期 |
| 检查 3 | 两条素材偏差小于 1 帧。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S23] [SMPTE：标准入口](https://www.smpte.org/standards) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（SMPTE 标准入口，不是具体机型参数）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
- [S67] [IETF：RFC 8216（HLS）](https://datatracker.ietf.org/doc/html/rfc8216) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（HLS 协议规范，不是直播运营建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261208095925/https://datatracker.ietf.org/doc/html/rfc8216)

<!-- SOURCES_END -->
