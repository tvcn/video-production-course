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
---
<!-- DEEP_DIVE_START -->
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
  <figcaption>开工前对照这三步现场核对：存 UTF-8；时间轴精确到毫秒。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：针对“SRT 字幕：编码、时间轴、标点”

结论：SRT 字幕先保 UTF-8 编码、时间轴和标点；编码错了，平台会显示乱码。

<p><strong>三种原因</strong></p>
<p>针对“SRT 字幕：编码、时间轴、标点”，先按三个方向排查；每次只改一个变量，改完录 30 秒对比，看变化跟着哪个环节走。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>原因</th><th>现场信号</th><th>5 分钟验证</th></tr></thead><tbody><tr><td>编码不对</td><td>UTF-8 被保存成 GBK，平台显示乱码</td><td>用 UTF-8 无 BOM 导出</td></tr><tr><td>时间轴漂移</td><td>帧率或起始时间错，越到后面越不同步</td><td>按帧率换算并用播放器核对</td></tr><tr><td>行长/标点</td><td>一行太长、标点全角/半角混用，读起来断气</td><td>每行 12–16 字，最多两行</td></tr></tbody></table></div>

<p><strong>修法</strong></p>
<p>SRT 是最简单的字幕格式，也最容易在编码、帧率和行长上翻车。先保证能读，再谈翻译。</p><ol><li>统一 UTF-8 无 BOM；不要用 Word 保存。</li><li>时间轴按项目帧率换算，首句和末句都要核。</li><li>每行 12–16 字，最多两行；一行不要断在词中间。</li><li>标点用中文全角或英文半角统一，不要混。</li></ol>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：存 UTF-8，时间轴精确到毫秒；每条不超过 2 行、每行 16 字 | 本页只解决「SRT 字幕：编码、时间轴、标点」这一个问题；不替代 多机位同步：时间码与手动、测试协议库：十项现场可复现测试、构图：先让观众知道看哪里。如果现场问题属于后者，先读对应页，不要在本页继续加参数。 |
| 现场条件 | 现场做法：存 UTF-8 | 现场条件变化时结论可能失效 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>本页只解决「SRT 字幕：编码、时间轴、标点」这一个问题；不替代 多机位同步：时间码与手动、测试协议库：十项现场可复现测试、构图：先让观众知道看哪里。如果现场问题属于后者，先读对应页，不要在本页继续加参数。</p>

## 怎么做

<p>存 UTF-8，时间轴精确到毫秒；每条不超过 2 行、每行 16 字。</p>

<ol><li>存 UTF-8。</li><li>时间轴精确到毫秒。</li><li>每条不超过 2 行、每行 16 字。</li></ol>

<ol><li>用文本编辑器确认编码是 UTF-8，不要用系统默认。</li><li>在目标播放器里从头到尾看一遍，记录第一处漂移。</li><li>把最长一行数出来；超过 16 字就拆。</li></ol>

## 完整例子

代入本页对象复现一次：存 UTF-8。

复算：字幕存 UTF-8，1 帧对齐画面，检查 3 条字幕的时间码，用 30 秒素材在 5 分钟内回放核对。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 本页只解决「SRT 字幕：编码、时间轴、标点」这一个问题 | 存 UTF-8。 | 时间轴精确到毫秒。 | 文件是 UTF-8，中文在播放器里正常显示。 |
| 本页只解决「SRT 字幕：编码、时间轴、标点」这一个问题 | 每条不超过 2 行、每行 16 字。 | 只做到“文件是 UTF-8 | 时间轴精确到毫秒，首尾没有重叠。 |
| SRT 字幕先保 UTF-8 编码、时间轴和标点； | 针对“SRT 字幕：编码、时间轴、标点” | 处理“SRT 字幕：编码、时间轴、标点”时 | 每条不超过 2 行、每行 16 字，标点完整。 |

## 失败与修复

<p>处理“SRT 字幕：编码、时间轴、标点”时，下面三种做法会更糟；先选一个替换动作，别同时改三个变量。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>失败做法</th><th>为什么会更糟</th><th>替换动作</th></tr></thead><tbody><tr><td>机翻直接上</td><td>语序和术语错，观众读不懂</td><td>至少人工过一遍</td></tr><tr><td>一行塞满</td><td>观众读不完，字幕挡住画面</td><td>拆成两行</td></tr><tr><td>时间轴重叠</td><td>两条字幕同时出现</td><td>检查起止时间</td></tr></tbody></table></div>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“文件是 UTF-8，中文在播放器里正常显示”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“时间轴精确到毫秒，首尾没有重叠”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 第 3 条验收“每条不超过 2 行、每行 16 字，标点完整”没人复核，交片时才发现。</li></ul>

## 可复用产出

<a href="../../assets/templates/subtitle-srt-record.zh.md" download>下载SRT 字幕：编码、时间轴、标点工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“本页只解决「SRT 字幕：编码、时间轴、标点」这一个问题”，优先动作是“存 UTF-8。”，验证时看“文件是 UTF-8，中文在播放器里正常显示。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“存 UTF-8。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>验收不是“感觉好了”，是这四项都能指认、能回放、能记录。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>验收项</th><th>通过线</th><th>记录</th></tr></thead><tbody><tr><td>编码</td><td>UTF-8 无 BOM，平台不乱码</td><td>文本编辑器</td></tr><tr><td>同步</td><td>首句/末句误差不超过 1 帧</td><td>播放器核对</td></tr><tr><td>行长</td><td>每行不超过 16 字，最多两行</td><td>最长行统计</td></tr><tr><td>标点</td><td>全角/半角统一</td><td>通读</td></tr></tbody></table></div>

<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 文件是 UTF-8，中文在播放器里正常显示。</li><li><strong>2.</strong> 时间轴精确到毫秒，首尾没有重叠。</li><li><strong>3.</strong> 每条不超过 2 行、每行 16 字，标点完整。</li></ul>

<ul><li>文件是 UTF-8，中文在播放器里正常显示。</li><li>时间轴精确到毫秒，首尾没有重叠。</li><li>每条不超过 2 行、每行 16 字，标点完整。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>用现有器材做 60 秒测试，只测“存 UTF-8”；记下两个数字：一个是你需要的，一个是器材实际给出的。</p>



<figure class="article-photo" data-media-id="photo-tools-compulite-animator" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-compulite-animator-400.webp 640w, /assets/media/derived/photo-tools-compulite-animator-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-compulite-animator-800.webp" alt="SRT 字幕：编码、时间轴、标点 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：SRT 字幕：编码、时间轴、标点。 <span class="media-credit">摄影：Stage Lighting Museum/Dan Redler · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-ravensburg-konzerthaus-lichtpult-strand-lighting" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-ravensburg-konzerthaus-lichtpult-strand-lighting-400.webp 640w, /assets/media/derived/photo-tools-ravensburg-konzerthaus-lichtpult-strand-lighting-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-ravensburg-konzerthaus-lichtpult-strand-lighting-800.webp" alt="SRT 字幕：编码、时间轴、标点 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="850" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：SRT 字幕：编码、时间轴、标点。 <span class="media-credit">摄影：Photo: Andreas Praefcke · CC BY 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [字幕难读](https://tvcn.org/article/method-subtitle-bad/)，下游读 [MV 结构：歌是时间轴](https://formats.tvcn.org/article/music-video-structure/)，横向读 [多机位同步：时间码与手动](https://tools.tvcn.org/article/sync-multicam/)。

## 参考与延伸阅读

- [S68] [W3C：WebVTT](https://www.w3.org/TR/webvtt1/) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（WebVTT 字幕格式，不是平台审核规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215185547/https://www.w3.org/TR/webvtt1/)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
<!-- SOURCES_END -->

