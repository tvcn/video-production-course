---
id: post.deep.deep-subtitle-delivery
site: post
type: article
lang: zh
route_role: core
translation_key: post.deep.deep-subtitle-delivery
translation_status: source
title: 字幕交付：SDH、多语、音频描述
summary: 把锁定画面、对白、重要声音和画面信息分成可验收的交付物；先定地区、播放器与格式，再决定字幕轨和音频描述轨，避免返工。
slug: deep-subtitle-delivery
aliases:
- deep-subtitle-delivery
canonical_site: post
canonical_path: /article/deep-subtitle-delivery/
status: published
diagram: /images/diagrams/zh/deep-subtitle-delivery.svg
diagram_alt: 锁定母版后，SDH、多语言字幕与音频描述分轨制作，再按目标地区和播放器验收的流程图。
diagram_caption: 先按发布地区和目标播放器确定格式与安全区，再决定哪些轨分开交付；图中三条支路不能合并成一张双语小字字幕。
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 12
format: deep-guide
authors:
- TVCN 编辑部
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [post.assets.dit-data-handoff, post.editing.edit-pacing, shoot.deep.deep-camera-move]
sources:
- S68
- S06
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["finish"]
---
<p>字幕交付不是把对白打出来。SDH 要让听障观众获得对白、说话人和重要声音；多语言轨要各自完整；音频描述要补上理解画面所需的信息。三者可以共用时间基准，但不能共用一个“全都写上”的文本轨。</p>
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="deep-subtitle-delivery-core">
  <img src="/images/diagrams/zh/deep-subtitle-delivery.svg" width="1280" height="720" alt="锁定母版后，SDH、多语言字幕与音频描述分轨制作，再按目标地区和播放器验收的流程图。">
  <figcaption>先按发布地区和目标播放器确定格式与安全区，再决定哪些轨分开交付；图中三条支路不能合并成一张双语小字字幕。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="cutting-points-core">
  <img src="/images/diagrams/zh/cutting-points.svg" width="1280" height="720" alt="字幕交付：SDH、多语、音频描述与剪辑点：信息、动作、视线与声音的交接的对照示意图。">
  <figcaption>对照<a href="https://learn.tvcn.org/article/cutting-points/">剪辑点：信息、动作、视线与声音的交接</a>：看“四个判断区域依次为信息、动作、视线和声音”，再回本页核“把锁定画面、对白、重要声音和画面信息分成可验收的交付物”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

<h2>任务与结论</h2>
<p>任务是把同一锁定母版转成观众真正能使用的 SDH、多语言字幕，以及需要时的音频描述。结论是：先冻结画面版本、时间基准和发布地区，再列交付矩阵；字幕文本、重要声音标签、翻译和音频描述分别验收。任何平台上传成功都不等于内容可读、可听。</p>
<p>下面用一个虚构的 75 秒练习说明完整交付。数值只用于演示时间码、文件命名和阅读速度计算，不是客户成果，也不是平台审核结果。</p>

<h2>适用条件</h2>
<div class="table-scroll"><table class="data-table"><caption>开始制作前必须确认的条件</caption><thead><tr><th>条件</th><th>从哪里确认</th><th>不适用或常见错误</th></tr></thead><tbody>
<tr><td>画面已锁定，片头、片尾和字幕所对应的版本明确</td><td>剪辑工程版本、参考片文件名、时长与帧率记录</td><td>拿未锁定代理片做终版时间码，导出后整体漂移</td></tr>
<tr><td>发布国家或地区、平台账号地区、目标播放器已写明</td><td>发行 brief、平台官方帮助中心、上传后台</td><td>把一个地区的格式、行数或自动字幕能力当作全球规则</td></tr>
<tr><td>需要 SDH、翻译字幕，还是两者都要</td><td>可及性需求、发行合同、目标观众语言</td><td>把外语对白翻译当成 SDH；重要声音和说话人仍然缺失</td></tr>
<tr><td>音频描述是独立音轨、网页备用播放，还是仅交脚本</td><td>播放器能力、平台音频轨规格、制作 brief</td><td>交了一段描述录音，却没有对应完整母版或播放方式</td></tr>
<tr><td>原文对白、说话人表和重要声音清单可追溯</td><td>剧本、声音清单、最终混音和画面</td><td>只靠自动转写猜说话人，或听不见就当作没有声音</td></tr>
</tbody></table></div>
<p>平台规则只按目标账号和发布地区适用。本文于 2026-11-28 复核的是 W3C 格式与可及性资料，没有复核某一平台的后台；实际上传前必须再次查看对应地区的官方帮助页，并把查看日期写入记录。</p>

<h2>交付输入与输出</h2>
<div class="table-scroll"><table class="data-table"><caption>一张矩阵防止漏轨和错版</caption><thead><tr><th>输入</th><th>制作前检查</th><th>输出</th><th>验收证据</th></tr></thead><tbody>
<tr><td>锁定参考视频</td><td>版本、帧率、起始时间码、画面比例、总时长</td><td>仅供校时的参考片，不重复交付也可</td><td>参考片与字幕在片头、片中、片尾同步</td></tr>
<tr><td>对白与说话人表</td><td>逐句听辨；画外音、电话、旁白有来源标记</td><td>每种语言一条完整 SDH 字幕</td><td>说话人可辨认，重要台词无漏译</td></tr>
<tr><td>重要声音清单</td><td>门声、警报、音乐变化等是否影响理解</td><td>并入 SDH 的声音描述标签</td><td>关掉画面仍能获得关键声音信息</td></tr>
<tr><td>语言版本与术语表</td><td>人名、品牌、称谓一致；每轨只有一种主要语言</td><td>各语言独立字幕文件</td><td>语言标签、文件名、轨名称一致</td></tr>
<tr><td>画面信息与混音</td><td>找出对白空隙中必须补足的动作、文字或空间关系</td><td>音频描述脚本；需要时再交独立描述混音</td><td>描述不盖关键台词，播放路径明确</td></tr>
<tr><td>目标规格</td><td>格式、编码、语言标签、安全区、命名与打包方式</td><td>交付包、文件清单和修改记录</td><td>导入目标播放器或测试页后完整播放</td></tr>
</tbody></table></div>

<h2>制作步骤</h2>
<ol>
<li>冻结校时基准。记录参考片名、帧率、起始时间码和总时长；后续字幕、描述脚本和修改记录都引用同一版本。</li>
<li>按观众任务分行。SDH 写对白、说话人和重要声音；翻译轨保持同一语言；音频描述另写画面信息。不要先把中英文挤进一个文件。</li>
<li>先校内容，再校时间。逐句对照最终混音，标记不确定处；确认说话人和声音来源后，才调整入点和出点。</li>
<li>按语义断句。用观看画面检查停顿和阅读速度，不按固定字数机械切条；需要时移动整句边界，而不是缩小字号。</li>
<li>在目标画幅上定位。检查字幕安全区、两行上限的项目要求和关键动作；手机竖屏与网页横屏要分别验证。</li>
<li>按用途选格式。网页播放优先核对 WebVTT，交换副本可用 SRT；若平台要求 TTML 或 IMSC1，再做受控转制并复验样式。</li>
<li>导出后做一次“陌生环境”验收。重新导入文件，从片头连续播放到片尾，核对语言标签、同步、可读性和描述播放路径，留下问题清单。</li>
</ol>
<p>这个顺序把不可逆的返工留在前面：画面版本和地区规格没定，后面的字幕条数与位置都可能白做。</p>

<h2>格式决策</h2>
<div class="table-scroll"><table class="data-table"><caption>先看用途，再选格式</caption><thead><tr><th>交付情况</th><th>优先选择</th><th>替代方案</th><th>验证方法</th></tr></thead><tbody>
<tr><td>自有网页或 HTML5 播放器</td><td>WebVTT 外挂轨，按播放器文档设置语言和默认轨</td><td>SRT 交换稿；需要平台样式时转 TTML</td><td>在目标浏览器加载，检查换行、定位和轨道切换</td></tr>
<tr><td>对方只要求通用字幕交换</td><td>SRT，保留说话人和重要声音文本</td><td>CSV 术语表或校对稿作为辅助，不替代字幕</td><td>导入剪辑软件与播放器，核对时间码和编码</td></tr>
<tr><td>平台要求 TTML 或 IMSC1</td><td>从已验收的主字幕稿转制，保留语言与时间映射</td><td>由平台接受的字幕工作流生成</td><td>用平台预览检查字体替换、行高和位置</td></tr>
<tr><td>无法提供可选字幕轨</td><td>开放字幕作为明确批准的替代交付</td><td>同时保留可切换的 SRT 或 WebVTT 母稿</td><td>在最小目标屏幕上检查遮挡和可读性</td></tr>
<tr><td>需要两种语言</td><td>两条独立完整字幕轨</td><td>两个独立播放版本</td><td>分别切到每种语言，确认没有另一种语言残留</td></tr>
<tr><td>需要音频描述</td><td>独立描述音轨加脚本，按播放器能力打包</td><td>单独的描述版视频或对白空隙中的备用描述</td><td>完整播放描述版，确认关键声音未被掩盖</td></tr>
</tbody></table></div>
<p>这里的选择是项目工程决策，不是平台承诺。格式能否上传、是否支持强制字幕、默认语言和音轨数量，都要以目标地区当天官方规格为准。</p>

<h2>完整例子：75 秒双 SDH 与中文音频描述</h2>

设定：虚构练习，1920×1080、25 fps、起始 00:00:00:00、总长 75 秒。林岚在厨房找钥匙，画外关门声，跑向门口；brief 要求简中 SDH、英文 SDH、中文音频描述脚本和 1 条完整描述混音。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 核对参考片 75.000 秒、25 fps、00:00:00:00 起 | 1 个帧率与起点记录，未锁定片 0 处用于终版 |
| 2 | 首句 10 字停 2.8 秒：10÷2.8=3.57 字/秒 | 1 个阅读速度数值，整句保留 |
| 3 | 英文去空格 28 字符停 2.8 秒：28÷2.8=10.00 字符/秒 | 1 个对照数值，不与中文叠行 |
| 4 | 声音标签 7 字停 2.4 秒：7÷2.4=2.92 字/秒 | 1 处与画面声源同步的标签 |
| 5 | 描述安排在 00:00:18–00:00:22，4 秒空隙 | 1 个无对白窗口，描述 0 处盖台词 |
| 6 | 分轨交付 WebVTT 主稿 + SRT 副本 + WAV 75 秒 | 1 份清单写明版本、地区、格式与复核日期 |

失败对照：第 5 步若描述一出现就盖住关键台词，说明先写描述再套对白、没留窗口；回最终混音标出禁入区，把描述压进 4 秒空隙或改交独立描述版，完整复听 1 遍。

最终决定：帧率起点一致、两种 SDH 各有 1 个速度数值、描述在 4 秒空隙 0 处盖台词，3 条都过才分轨交付；烧录双语不作为交付方式。

<h2>失败与修复</h2>
<div class="table-scroll"><table class="data-table"><caption>不同症状对应不同修复</caption><thead><tr><th>症状</th><th>真正原因</th><th>修复动作</th></tr></thead><tbody>
<tr><td>片头同步，片尾却越来越早或晚</td><td>字幕按 24 fps 制作，参考片交付为 25 fps，或版本已改</td><td>重新核对帧率与参考片哈希；从锁定母版重做时间映射，再抽查片头、片中、片尾</td></tr>
<tr><td>自动转写文字正确，但观众不知道谁在说话</td><td>只校对字词，没有说话人和画外音表</td><td>补说话人标签，核对电话、旁白与画外音；在目标画面确认标签可持续阅读</td></tr>
<tr><td>中英双语都挤成两行，手机上看不清</td><td>把翻译当成 SDH 的附属内容，没有分轨</td><td>拆成独立语言轨；重新按语义断句，不用缩小字号来容纳第二语言</td></tr>
<tr><td>描述一出现，关键台词就被盖住</td><td>先写描述，再套音乐和对白，没有预留时间窗</td><td>回到最终混音标出禁入区；压缩描述或改用独立描述版，并完整复听</td></tr>
<tr><td>导入后字体变大、样式丢失或声音标签被吞</td><td>目标格式与播放器不支持原样式或字符处理</td><td>保存纯文本主稿，按目标规范重建最小样式；导入预览后再决定是否重排</td></tr>
<tr><td>网页能播放，平台上传却失败</td><td>把 WebVTT 当作所有平台的通用交付格式</td><td>停止重复上传；按目标地区官方规格转制，记录格式、账号地区和复核日期</td></tr>
</tbody></table></div>

<h2>验收清单</h2>
<ul>
<li>[ ] 参考片版本、帧率、起始时间码、总时长与记录一致。</li>
<li>[ ] 片头、片中、片尾各抽查一处，字幕和描述没有累积漂移。</li>
<li>[ ] 每条 SDH 的对白、说话人和影响理解的重要声音均完整。</li>
<li>[ ] 每种语言独立完整，文件名、语言标签与轨名称一致。</li>
<li>[ ] 在目标画幅和最小目标屏幕上检查遮挡、行数与阅读速度。</li>
<li>[ ] 音频描述只进入允许的时间窗，关键对白和声音没有被掩盖。</li>
<li>[ ] 独立音轨、描述版或备用描述的进入路径已经实际点击验证。</li>
<li>[ ] 目标地区的平台官方规格已复核，记录查看日期与未支持项。</li>
<li>[ ] 交付清单、失败修复记录和未解决问题随包保存。</li>
</ul>

<h2>可复用产出</h2>
<p>复制记录模板，一页对应一个锁定母版和一项目标地区。它包含输入输出矩阵、格式决策、时间码问题记录、平台复核日期和签收栏。</p>
<p><a href="../../assets/templates/deep-subtitle-delivery-record.zh.md" download>下载字幕交付记录模板（Markdown）</a></p>

<h2>边界</h2>
<li>两行以内、项目阅读速度上限等是制作约束，不是所有地区和平台的统一规则；最终数值必须由项目 brief 与目标规格确认。</li>
<li>SDH、翻译字幕和音频描述服务不同观众任务。外语翻译不能自动补足重要声音，描述脚本也不能自动成为可播放的完整音轨。</li>
<li>字幕自动转写、机器翻译和语音合成可以生成初稿，但说话人、术语、时间窗和最终播放仍需人工复核。</li>
<li>本文没有进行客户验收、平台上传测试或真人可读性测试；示例只演示可复算的文件与时间码结构。</li>
<li>W3C 资料用于格式和可及性概念，不构成任何平台的创意推荐或审核保证；社区准则不作为本页方法的来源。</li>
</ul>

<figure class="article-photo" data-media-id="photo-post-bitwig3-2-1-arranger-devices-screen-sample-magic-dem" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-bitwig3-2-1-arranger-devices-screen-sample-magic-dem-400.webp 640w, /assets/media/derived/photo-post-bitwig3-2-1-arranger-devices-screen-sample-magic-dem-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-bitwig3-2-1-arranger-devices-screen-sample-magic-dem-800.webp" alt="字幕交付：SDH、多语、音频描述 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="698" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：字幕交付：SDH、多语、音频描述。 <span class="media-credit">摄影：Kyler Chin · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-140517-n-hg258-004-14021226777" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-140517-n-hg258-004-14021226777-400.webp 640w, /assets/media/derived/photo-post-140517-n-hg258-004-14021226777-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-140517-n-hg258-004-14021226777-800.webp" alt="字幕交付：SDH、多语、音频描述 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="848" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：字幕交付：SDH、多语、音频描述。 <span class="media-credit">摄影：United States Navy Band from Washington, D.C., USA · Public Domain · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- DEEP_DIVE_END -->

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S-EXT1] [Ofcom：电视与点播无障碍服务指南（字幕与音频描述）](https://www.ofcom.org.uk/siteassets/resources/documents/tv-radio-and-on-demand/broadcast-codes/other-codes/ofcoms-guidelines-on-providing-tv-and-on-demand-access-services.pdf) — 2026-12-27 核对。用于支撑《字幕交付：SDH、多语、音频描述》中字幕准确性、可读性与音频描述的质量要求相关表述；具体条款与参数以官方现行页面为准。
- [S68] [W3C：WebVTT 规范](https://www.w3.org/TR/webvtt1/) — 2026-11-28 访问。用于核对 WebVTT 的时间码、cue 与轨道文本结构；不用于证明某平台接受该格式，也不验证示例阅读速度。
- [S06] [W3C：字幕与说明指南](https://www.w3.org/WAI/media/av/captions/) — 2026-11-28 访问。用于核对字幕、说话人、重要声音和可及性任务的概念；具体格式、行数和播放方式仍以项目与目标地区规格为准。 参考与延伸阅读

<!-- SOURCES_END -->
