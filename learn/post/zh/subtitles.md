---
id: post.editing.subtitles
site: post
type: article
lang: zh
route_role: core
translation_key: post.editing.subtitles
translation_status: source
title: "字幕：让观众读完，不是逐字抄"
summary: "先锁定母版与计数规则，再按意思压缩、断行和定时；名字、数字、否定词不能丢，读不完就改文本或节奏，不靠缩小字号。"
slug: subtitles
aliases: [subtitles, 字幕, 字幕排版]
canonical_site: post
canonical_path: /article/subtitles/
status: published
difficulty: intermediate
stage: post
format: short-film
tools: [edit, output]
authors: ["TVCN 后期组"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/zh/subtitles.svg
diagram_alt: "字幕决策流程：从锁定母版和计数规则开始，按意思压缩与断行，计算停留速度，再检查安全区、导出和目标播放器。"
diagram_caption: "先确认字幕服务哪一种语言与观看任务，再按意思断行；超速时优先压缩、拆分或调整停留，不缩小字号，最后用目标播放器复验。图中为 TVCN 原创流程图，不是平台审核规则。"
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
depth: deep
deep_minutes: 9
related: [post.titles.title-design, post.vfx.tracking, shoot.camera.composition]
sources:
- S68
- S06
- S29
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="subtitles-core">
  <img src="/images/diagrams/zh/subtitles.svg" width="1280" height="720" alt="字幕决策流程：从锁定母版和计数规则开始，按意思压缩与断行，计算停留速度，再检查安全区、导出和目标播放器。">
  <figcaption>先确认字幕服务哪一种语言与观看任务，再按意思断行；超速时优先压缩、拆分或调整停留，不缩小字号，最后用目标播放器复验。图中为 TVCN 原创流程图，不是平台审核规则。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-subtitles-deep-check">
  <img src="/images/diagrams/zh/post-subtitles-check-zh.svg" width="1280" height="720" alt="字幕：让观众读完，不是逐字抄 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：建立母版卡；写计数规则。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

字幕是给观众读的语义层，不是对白录音的逐字稿。先锁定母版、目标语言、播放入口和字符计数规则，再压缩、断行、定时、定位；名字、数字、否定词和说话人变化必须保留。读不完时，先删口头赘词、拆成完整语义单元或利用自然停顿，最后才考虑延长停留，不能靠缩小字号硬塞。

## 适用条件

| 输入或条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 母版已锁定且可识别 | 文件名、受控版本号或 SHA-256、总时长 | 用旧剪版本定时，导出后整体漂移 |
| 帧率、起始时间码和时间基准明确 | 序列设置与母版技术信息 | 把 24 fps 的帧数直接换算成 25 fps |
| 字幕任务已区分 | 交付 brief：翻译字幕、SDH、开放字幕或平台专用轨 | 把听障所需的声音说明塞进普通翻译轨 |
| 目标语言与地区规格明确 | 平台官方页面、账号地区和查看日期 | 用别国规则或社区经验代替当前规格 |
| 计数规则可重复 | 项目表：是否计标点、空格、汉字与拉丁字符 | 一边超速检查一边换算法，结果无法比较 |
| 最小观看尺寸与安全区已知 | 目标画幅、手机预览和播放器裁切 | 只看 16:9 大屏，忽略竖屏和界面遮挡 |

适合短片、访谈、纪录片、课程和社交视频。前置知识包括基本断句、时间码和字幕文件导入导出。若问题属于片头字体设计、追踪或画面构图，应分别处理；字幕不能替这些层修复叙事信息。

## 怎么做

1. 建立母版卡。记录母版版本、帧率、起始时间码、总时长、画幅、目标平台或播放器、语言、字幕类型和适用地区。规格不确定时先暂停交付格式选择。
2. 写计数规则。明确可见汉字、拉丁字母、数字、空格和标点是否计入，以及阅读速度上限、行数上限和最小屏幕。所有数字都标明来源，不把建议值写成平台规则。
3. 先保留语义骨架。标出每句不可丢的名字、数字、单位、否定词、转折和说话人；再删除重复、口头赘词和不影响行动的填充词。翻译字幕还要核对术语与目标语言习惯。
4. 按意思分组。一条字幕只承担一个可读单元；在从句、转折或动作边界分开，不断在冠词、数词、量词、否定词与被修饰词之间。先分组，再检查每行长度。
5. 计算停留速度。停留秒数等于出点减入点；每秒字符数等于该项目规则下的可见字符数除以停留秒数。超速时先压缩，再拆分，再利用句间停顿；不要同时改文本和速度后凭感觉判断。
6. 定位与标识说话人。把字幕放在不妨碍嘴、手和关键动作的位置，使用足够对比和稳定字重；双人对话用名字或位置，不能只靠颜色。竖屏单独检查播放器界面遮挡。
7. 导出并重新导入。按目标播放器选择格式，重新导入工程或上传测试包；核对语言标签、换行、编码、时间码和样式是否保留。
8. 连续验收。从片头播放到片尾，在最小目标屏幕和实际播放入口检查同步、可读性、遮挡和声音信息；随机回看片头、片中、片尾不能替代完整播放。

先定规则再改字幕，可以避免同一句因为计数口径不同而反复返工。先语义后排版，可以防止为了凑字数把否定词或名字拆坏。

## 完整例子：一句快对白改成两条字幕

条件：虚构 24 fps 非丢帧母版，画面比例 16:9，同时交付手机预览。中文项目暂定每行不超过 16 个汉字、每条不超过两行、阅读速度上限 9 汉字每秒；这些是本例自定工作线，不是平台标准。原句为“我们不是拒绝这次合作，只是需要先确认双方责任和最终交付日期”，共 28 个汉字。

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1 | 原稿 28 字放在 3.2 秒内 | 28 ÷ 3.2 = 8.75 汉字每秒；速度未超本例线，但语义单元被挤成两行 |
| 2 | 按原意压缩为“我们不是拒绝这次合作”和“先确认双方责任和交付日期” | 两条分别 10 和 12 个汉字；否定、责任和交付日期均保留 |
| 3 | 第一句显示 1.8 秒，第二句显示 3.0 秒；第二句利用句后 0.8 秒自然停顿 | 10 ÷ 1.8 ≈ 5.6；12 ÷ 3.0 = 4.0 汉字每秒 |
| 4 | 两条都单行显示，检查“不是”与“拒绝”不被拆开 | 每行长度低于 16 字，观众先读到立场，再读到条件 |
| 5 | 导出后重新导入，并在手机预览检查底部界面 | 同步、语言标签、换行和遮挡逐项记录；发现问题只改回对应步骤 |

最终决定是保留两条压缩字幕，不缩短原句的语义，也不缩小字号。若原句实际没有 0.8 秒停顿，第二句不能随意压住下一句；应重新分段、减少填充词，或调整画面留白。若交付平台给出不同计数或速度规则，以该地区当前官方规格替换本例工作线。

## 决策表：判断文本、时间还是位置先改

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 意思对，但一行放不下 | 按完整语义拆成两条 | 删除不影响行动的赘词 | 每条独立读，不断裂否定或修饰关系 |
| 速度超线但语音很快 | 压缩口头赘词，利用句间停顿 | 在下一句开始前结束当前字幕 | 重算每条字符数和停留秒数 |
| 名字或数字容易误读 | 保留完整名称、数字和单位 | 用项目术语表统一写法 | 在最小屏幕和实际播放器逐字复核 |
| 说话人变化不清楚 | 加名字或位置标识 | 用明确的话轮顺序和布局 | 不看颜色也能分辨是谁在说 |
| 字幕挡嘴或关键动作 | 移到次要信息区 | 调整画面裁切或字幕底板 | 在目标画幅检查嘴、手和道具 |
| 开放字幕与独立轨要求冲突 | 按交付用途分别导出 | 保留无字幕母版和可编辑工程 | 两版都重新导入，核对版本与语言 |
| 自动字幕专名连续出错 | 人工按术语表逐条校对 | 改用电台或录音稿作辅助，不直接照抄 | 核对否定词、数字、人名和说话人 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 观众只看见半句意思 | 断行把否定词、数词或修饰语拆开 | 按语义单元重排，再检查每行长度 |
| 数字读成另一个数字 | 字形相近、单位缺失或压缩时误删 | 恢复完整数字与单位，按术语表人工复核 |
| 字幕整体越放越晚 | 用旧母版定时或误改帧率、起始时间码 | 回到母版卡，统一时间基准后重新对齐 |
| 手机上看不清 | 为塞长句缩小字号或使用低对比细字 | 先压缩文本，再提高对比并使用稳定字重 |
| 双人对话分不清说话人 | 只靠两种颜色，且布局没有线索 | 加名字或位置，确保无色提示也能分辨 |
| 导出后换行和样式丢失 | 格式不支持原样式或编码选择错误 | 改用目标支持格式，重新导入验证 |
| SDH 漏掉关键剧情声音 | 把 SDH 当普通对白稿 | 按最终混音补说话人和重要声音事件，避免压住对白 |

## 验收清单：检查

- [ ] 母版版本、帧率、起始时间码、总时长、画幅和语言已记录。
- [ ] 字符计数、行数、速度和安全区规则有来源，且全项目一致。
- [ ] 名字、数字、单位、否定词、转折和说话人变化没有丢失。
- [ ] 每条按完整语义断行，没有把关键词组拆到不同行。
- [ ] 最小目标屏幕和实际播放器中可读，嘴、手与关键动作未被遮挡。
- [ ] SDH 或翻译字幕的任务边界已区分，没有混入无关信息。
- [ ] 导出文件重新导入或上传后，编码、换行、时间码和语言标签正确。
- [ ] 从片头连续播放到片尾，片头、片中、片尾同步抽查均通过。

## 可复用产出：延伸

下载字幕制作与交付记录模板。它包含母版卡、规格来源、语义保留表、逐条速度计算、位置检查、失败修复和文件清单，可直接用于每个语言与每个交付批次。

<a href="../../assets/templates/subtitles-record.zh.md" download>下载字幕制作与交付记录模板（Markdown）</a>

## 边界

- 本文的行长、速度和停留数值是虚构例子的工作线，不是任何平台的统一审核标准；交付时以目标地区当天官方规格为准。
- CPS 是平均值，不能替代对专有名词、快速对话、儿童观众或复杂句式的单独判断。
- WebVTT 是一种字幕文件格式，不保证所有播放器支持相同样式、定位和声音描述方式。
- SDH、翻译字幕、开放字幕和音频描述是不同交付任务；本文不把其中一种当作另一种的替代品。
- 示例没有声称真实观众测试、阅读成功率、客户审核或平台通过；结果仅由给定文本、时长与规则演算。



<figure class="article-photo" data-media-id="photo-post-wwoz-broadcast-board-21-oct-2019" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-wwoz-broadcast-board-21-oct-2019-400.webp 640w, /assets/media/derived/photo-post-wwoz-broadcast-board-21-oct-2019-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-wwoz-broadcast-board-21-oct-2019-800.webp" alt="字幕：让观众读完，不是逐字抄 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：字幕：让观众读完，不是逐字抄。 <span class="media-credit">摄影：Infrogmation of New Orleans · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-the-martin-grade-florida-scenic-route-ii-color-v" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-the-martin-grade-florida-scenic-route-ii-color-v-400.webp 640w, /assets/media/derived/photo-post-the-martin-grade-florida-scenic-route-ii-color-v-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-the-martin-grade-florida-scenic-route-ii-color-v-800.webp" alt="字幕：让观众读完，不是逐字抄 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：字幕：让观众读完，不是逐字抄。 <span class="media-credit">摄影：Rob Olivera · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
上游读 [字幕难读](https://tvcn.org/article/method-subtitle-bad/)，下游读 [课程视频：让观众学会，而不是看完](https://formats.tvcn.org/article/deep-course-video/)，横向读 [节奏不是快，是观众什么时候想听下一句](https://post.tvcn.org/article/edit-pacing/)。

## 参考与延伸阅读

- [S68] [W3C：WebVTT](https://www.w3.org/TR/webvtt1/) — 2026-11-28 访问。用于核对 WebVTT 的 cue 时间、文件结构与格式边界；不用于证明本例的字数、速度或平台审核结果。 · [存档快照](https://web.archive.org/web/20261215185547/https://www.w3.org/TR/webvtt1/)
- [S06] [W3C：字幕与说明指南](https://www.w3.org/WAI/media/av/captions/) — 2026-11-28 访问。用于核对可读性、说话人、声音信息与不同字幕需求的指导原则；具体交付仍按目标平台规格。 · [存档快照](https://web.archive.org/web/20261215230225/https://www.w3.org/WAI/media/av/captions/)
- [S29] [YouTube：上传规格](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-28 访问。用于核对上传文件与编码交付边界；不用于定义通用字幕行长、定时或地区审核规则。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->

