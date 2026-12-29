---
id: tools.tutorial.subtitle-srt
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.tutorial.subtitle-srt
translation_status: source
title: SRT 字幕：编码、时间轴、标点
summary: SRT 字幕先保 UTF-8 编码、时间轴和标点；编码错了，平台会显示乱码。
slug: subtitle-srt
aliases:
- subtitle-srt
canonical_site: tools
canonical_path: /article/subtitle-srt/
status: published
diagram: /images/diagrams/zh/subtitle-srt.svg
diagram_alt: SRT 字幕：编码、时间轴、标点的结构示意图。
diagram_caption: 看“存 UTF-8”和“时间轴精确到毫秒”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.tutorial.sync-multicam, tools.test.test-protocols, shoot.camera.composition]
verified: 2026-11-23
source_kind: sourced
sources:
- S68
- S29
- S29
content_type: practical-guide
formats: []
stages: ["generation", "finish"]
---
<p>别用 ANSI 存中文 SRT；到平台上全是问号。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="subtitle-srt-core">
  <img src="/images/diagrams/zh/subtitle-srt.svg" alt="SRT 字幕：编码、时间轴、标点的结构示意图。">
  <figcaption>看“存 UTF-8”和“时间轴精确到毫秒”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-subtitle-srt-deep-check">
  <img src="/images/diagrams/zh/tools-subtitle-srt-check-zh.svg" width="1280" height="720" alt="SRT 字幕：编码、时间轴、标点 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>SRT 字幕先保 UTF-8 编码、时间轴和标点；编码错了，平台会显示乱码。</strong></p>

## 三种原因

<p>针对“SRT 字幕：编码、时间轴、标点”，先按三个方向排查；每轮只改“SRT 字幕：编码、时间轴、标点”的一个参数，录 30 秒对照素材，把变化归到具体环节。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>原因</th><th>现场信号</th><th>5 分钟验证</th></tr></thead><tbody><tr><td>编码不对</td><td>UTF-8 被保存成 GBK，平台显示乱码</td><td>用 UTF-8 无 BOM 导出</td></tr><tr><td>时间轴漂移</td><td>帧率或起始时间错，越到后面越不同步</td><td>按帧率换算并用播放器核对</td></tr><tr><td>行长/标点</td><td>一行太长、标点全角/半角混用，读起来断气</td><td>每行 12–16 字，最多两行</td></tr></tbody></table></div>

## 修法

<p>SRT 是最简单的字幕格式，也最容易在编码、帧率和行长上翻车。先保证能读，再谈翻译。</p><ol><li>统一 UTF-8 无 BOM；不要用 Word 保存。</li><li>时间轴按项目帧率换算，首句和末句都要核。</li><li>每行 12–16 字，最多两行；一行不要断在词中间。</li><li>标点用中文全角或英文半角统一，不要混。</li></ol>

## 适用范围与边界

<p>本页的适用范围是「SRT 字幕：编码、时间轴、标点」。像多机位同步：时间码与手动、测试协议库：十项现场可复现测试、构图：先让观众知道看哪里这类问题各有专门页面，请先查那一页；本页不替它们下结论，也不在这里展开参数。</p>

## 操作步骤

<ol><li>存 UTF-8。</li><li>时间轴精确到毫秒。</li><li>每条不超过 2 行、每行 16 字。</li><li>用文本编辑器确认编码是 UTF-8，不要用系统默认。</li><li>在目标播放器里从头到尾看一遍，记录第一处漂移。</li><li>把最长一行数出来；超过 16 字就拆。</li></ol>

## 完整例子

代入本页对象复现一次：存 UTF-8。

复算：字幕存 UTF-8，1 帧对齐画面，检查 3 条字幕的时间码，用 30 秒素材在 5 分钟内回放核对。

## 可复用产出

<a href="../../assets/templates/subtitle-srt-record.zh.md" download>下载SRT 字幕：编码、时间轴、标点工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 文件是 UTF-8，中文在播放器里正常显示。 | 通过/不通过，记日期 |
| 检查 2 | 时间轴精确到毫秒，首尾没有重叠。 | 通过/不通过，记日期 |
| 检查 3 | 每条不超过 2 行、每行 16 字，标点完整。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S68] [W3C：WebVTT](https://www.w3.org/TR/webvtt1/) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（WebVTT 字幕格式，不是平台审核规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215185547/https://www.w3.org/TR/webvtt1/)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->
