---
id: post.editing.rough-cut
site: post
type: article
lang: zh
route_role: support
translation_key: post.editing.rough-cut
translation_status: source
title: "粗剪：先让片子成立"
summary: 用一句话故事、前后版本对比和逐镜删改记录，判断每个镜头是否提供因果或新信息；先锁定结构，再进入节奏与精修。
slug: rough-cut
aliases: [rough-cut]
canonical_site: post
canonical_path: /article/rough-cut/
status: published
difficulty: beginner
stage: edit
format: short-film
tools: []
authors: ["TVCN 后期组"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/zh/rough-cut.svg
diagram_alt: 粗剪决策图：一句话故事检验镜头目的，重复镜头进入删除或保留判断，每次修改记录源时间码与新时间线位置。
diagram_caption: 先问镜头是否提供因果或新信息，再决定保留、裁剪、移动或删除；每次删改都写清源时间码，避免用转场掩盖结构缺口。
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
depth: deep
deep_minutes: 9
related: [post.color.scopes, post.accessibility.sdh, shoot.camera.composition]
sources:
- S34
- S60
- S30
test_context: "示例采用 25 fps、00:00:00:00 起点的非丢帧时间码演算；文中未声称在特定电脑或软件上实机复跑。不同软件版本的时间线与代理行为仍需单独复核。"
known_failures: "需主动检查：旧版时间线兼容、不同 Log 素材映射、代理丢失后的回套，以及波纹删除后的时间码漂移。"
verified: 2026-11-28
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="rough-cut-core">
  <img src="/images/diagrams/zh/rough-cut.svg" width="1280" height="720" alt="粗剪决策图：一句话故事检验镜头目的，重复镜头进入删除或保留判断，每次修改记录源时间码与新时间线位置。">
  <figcaption>先问镜头是否提供因果或新信息，再决定保留、裁剪、移动或删除；每次删改都写清源时间码，避免用转场掩盖结构缺口。图中为 TVCN 原创决策示意，不是实际剪辑界面。</figcaption>
</figure>
<!-- DIAGRAM_END -->

<h2>任务与结论</h2>
<p>粗剪的任务是让第一次看片的人说清：谁想要什么、被什么挡住、结果发生了什么。结论是先结构、后节奏、再效果：重复信息可以删，承担因果的镜头要留，拿不准的镜头先标记并做 A/B 对比。时长缩短不是目标，故事能否独立成立才是。</p>
<p>下面的 80 秒到 57 秒例子是虚构教学素材，用于演示版本对比、删镜头和时间码记录；不是客户案例，也没有声称完成过观众测试。</p>

<h2>适用条件</h2>
<div class="table-scroll"><table class="data-table"><caption>进入粗剪前需要的条件</caption><thead><tr><th>条件</th><th>从哪里确认</th><th>不适用或常见错误</th></tr></thead><tbody>
<tr><td>有一句话故事，只保留一个主角、一个目标和主要阻力</td><td>剧本、分镜或主创 brief</td><td>用“讲亲情”“有悬念”代替具体动作，导致每个镜头都不敢删</td></tr>
<tr><td>素材足以覆盖目标的起点、阻力和结果</td><td>素材清单、分镜与已拍镜头</td><td>结构缺失时只靠转场和旁白硬接</td></tr>
<tr><td>参考片与工程版本明确，时间基准已记录</td><td>工程设置、参考片文件名、帧率与起始时间码</td><td>25 fps 与 24 fps 混用，修改记录无法复现</td></tr>
<tr><td>对白和动作可以辨认，代理不会影响判断</td><td>时间线播放、代理链接状态、关键镜头原片</td><td>卡顿、错代理或缺声音被误判为节奏问题</td></tr>
<tr><td>粗剪范围已约定</td><td>与导演或剪辑负责人确认本轮只解决结构</td><td>一边删镜头一边调色、做花字，问题来源混杂</td></tr>
</tbody></table></div>

<h2>前后版本对比</h2>
<p>对比不是为了证明新版更短，而是把“感觉顺了”拆成可观察变化。下表的 V0 为按分镜顺序堆砌的 80 秒版本，V1 为删去重复动作、收紧无效等待后的 57 秒结构版。</p>
<div class="table-scroll"><table class="data-table"><caption>同一素材的两个版本</caption><thead><tr><th>比较项</th><th>V0：结构组装版</th><th>V1：结构粗剪版</th><th>判断依据</th></tr></thead><tbody>
<tr><td>总时长</td><td>00:01:20:00，80 秒</td><td>00:00:57:00，57 秒</td><td>共删减 23 秒，不是因为追求短，而是去掉重复和等待</td></tr>
<tr><td>镜头数量</td><td>8 个</td><td>7 个</td><td>删除一个重复找钥匙的特写，其他镜头做入点或出点修剪</td></tr>
<tr><td>目标出现</td><td>第 6 秒开始找钥匙，之前先看空桌面</td><td>第 6 秒直接进入找钥匙，空桌面由环境镜头交代</td><td>主角动作更早出现，环境信息没有丢失</td></tr>
<tr><td>阻力是否清楚</td><td>弟弟看见钥匙与林岚询问之间隔着多余等待</td><td>弟弟亮出钥匙后切到林岚发问</td><td>镜头顺序承担因果，不靠解释台词</td></tr>
<tr><td>结果是否有代价</td><td>林岚跑开后接长时间公交车进站</td><td>保留车开走的结果，删去进站等待</td><td>失败结果保留，成功幻想不再冲淡代价</td></tr>
<tr><td>声音与效果</td><td>临时音乐覆盖全部停顿</td><td>本轮保留临时对白与环境声，音乐只作占位</td><td>先判断画面是否成立，不用音乐替人物做决定</td></tr>
<tr><td>版本状态</td><td>仅供结构讨论</td><td>可进入节奏与精修讨论，但尚未锁定</td><td>仍有问题必须写时间码，不凭记忆返工</td></tr>
</tbody></table></div>

<h2>制作步骤</h2>
<ol>
<li>写一句话故事。用“谁想要什么，但因为什么阻力，必须做什么”描述全片；出现第二个主角目标时先合并或删减，不急着摆镜头。</li>
<li>给每个镜头写目的。用“建立、目标、阻力、选择、结果、余波”等标签标注，并写一句它新增的信息。写不出的镜头进入候选删除区。</li>
<li>先按因果组装。保证观众知道人物、地点、目标和阻力的先后，不先追求切点漂亮；缺少因果时先换镜头顺序。</li>
<li>标记，不急着删。把重复、装饰和解释镜头放到单独候选轨，完整看一遍，确认删除后人物动作和空间关系仍然连续。</li>
<li>只改一个变量做对比。比较原版与删改版时，保持声音、临时音乐和画面版本一致，避免把调色或音量变化当成结构改善。</li>
<li>写带时间码的修改记录。每条记录包含版本、镜头、源入出点、新时间线入出点、时长变化和原因；波纹删除后重新核对整条时间线。</li>
<li>用复述而不是喜好验收。让看片者说出主角目标、阻力和结果；说不出时定位到具体镜头，不写“感觉不对”。</li>
</ol>
<p>先定因果，再判断节奏，是因为镜头长度只有在信息任务明确后才有意义。一个没有新信息的长镜头删短仍然拖沓；一个关键选择延长反而给观众时间理解。</p>

<h2>完整例子：从 80 秒组装版到 57 秒结构版</h2>
<p>条件：虚构场景，25 fps、非丢帧、起始时间码 00:00:00:00。林岚要在末班车开走前拿到钥匙，但弟弟把钥匙留在厨房，她必须赶在门锁前取回。素材共 8 个镜头。下表是完整时间码修改记录，新时间线位置按顺序累积计算，不包含任何转场重叠。</p>
<div class="table-scroll"><table class="data-table"><caption>逐镜时间码修改记录</caption><thead><tr><th>镜头与目的</th><th>V0 源入点–出点</th><th>动作</th><th>保留的源区间</th><th>V1 时间线入点–出点</th><th>变化</th></tr></thead><tbody>
<tr><td>S01 厨房环境，建立空间</td><td>00:00:00:00–00:00:06:00</td><td>保留</td><td>00:00:00:00–00:00:06:00</td><td>00:00:00:00–00:00:06:00</td><td>0 秒</td></tr>
<tr><td>S02 林岚摸空口袋，提出目标</td><td>00:00:06:00–00:00:14:00</td><td>裁出点</td><td>00:00:06:00–00:00:11:00</td><td>00:00:06:00–00:00:11:00</td><td>−3 秒</td></tr>
<tr><td>S03 再摸一次口袋，重复信息</td><td>00:00:14:00–00:00:21:00</td><td>整镜删除</td><td>无</td><td>无</td><td>−7 秒</td></tr>
<tr><td>S04 弟弟看见钥匙，建立阻力</td><td>00:00:21:00–00:00:34:00</td><td>保留</td><td>00:00:21:00–00:00:34:00</td><td>00:00:11:00–00:00:24:00</td><td>0 秒</td></tr>
<tr><td>S05 林岚进门发问，形成选择</td><td>00:00:34:00–00:00:46:00</td><td>裁入点与出点</td><td>00:00:36:00–00:00:44:00</td><td>00:00:24:00–00:00:32:00</td><td>−4 秒</td></tr>
<tr><td>S06 弟弟推钥匙，阻力解除</td><td>00:00:46:00–00:00:56:00</td><td>保留</td><td>00:00:46:00–00:00:56:00</td><td>00:00:32:00–00:00:42:00</td><td>0 秒</td></tr>
<tr><td>S07 林岚跑向门口，结果动作</td><td>00:00:56:00–00:01:04:00</td><td>裁出点</td><td>00:00:56:00–00:01:01:00</td><td>00:00:42:00–00:00:47:00</td><td>−3 秒</td></tr>
<tr><td>S08 公交车开走，结果与代价</td><td>00:01:04:00–00:01:20:00</td><td>裁入点与出点</td><td>00:01:07:00–00:01:17:00</td><td>00:00:47:00–00:00:57:00</td><td>−6 秒</td></tr>
</tbody></table></div>
<p>核算：80−3−7−4−3−6=57 秒。S03 删除是因为它重复“钥匙不在”且没有改变人物行动；S05 裁掉进门前的等待和问话后的迟疑；S08 保留车开走的后果，裁去进站过程。若弟弟推钥匙的反应承担犹豫，应保留并缩短其他镜头；若删除后观众看不懂他为何交出钥匙，则恢复 S04 的视线或手部动作。</p>

复算：80 秒组装版删到 57 秒结构版，逐镜核对源入出点与 V1 时间线入出点，变化量相加应为 −23 秒；8 个镜头中每个保留镜头都要能说出新增信息，删掉后动作与空间仍连续。

<h2>删镜头决策</h2>
<div class="table-scroll"><table class="data-table"><caption>保留、裁剪、移动、删除还是补拍</caption><thead><tr><th>现场情况</th><th>优先动作</th><th>替代动作</th><th>验证方法</th></tr></thead><tbody>
<tr><td>第二个镜头重复同一信息，没有改变行动</td><td>删除后完整观看</td><td>保留更强的一条，另一条换到反应位置</td><td>遮住候选镜头，观众仍能说清信息与动作</td></tr>
<tr><td>镜头漂亮，但人物目标没有推进</td><td>移到建立空间或余波位置</td><td>若仍无任务则删除</td><td>删去后故事缺口是否出现；没有缺口就不因美观保留</td></tr>
<tr><td>台词解释了画面已经说明的事</td><td>先保留画面，试删解释台词</td><td>用反应镜头替代第二遍解释</td><td>静音或遮字幕看，动作是否仍可理解</td></tr>
<tr><td>反应镜头偏长</td><td>找到信息发生变化的最后一帧再切</td><td>把前半段留给前一镜头，后半段接下一动作</td><td>逐帧比较，确认不是切掉关键理解时间</td></tr>
<tr><td>两个镜头之间缺少因果</td><td>调整顺序或加入视线、动作桥接</td><td>使用已有反应镜头；仍缺信息则列补拍需求</td><td>不看前一镜能否知道人物为何行动；不能就继续修结构</td></tr>
<tr><td>拿不准是否该删</td><td>建 A/B 两版，只改变这一处</td><td>请未参与剪辑的人复述两版差异</td><td>记录哪版减少误解，不记录“更高级”“更有感觉”</td></tr>
</tbody></table></div>

<h2>失败与修复</h2>
<div class="table-scroll"><table class="data-table"><caption>常见返工与对应原因</caption><thead><tr><th>症状</th><th>真正原因</th><th>修复动作</th></tr></thead><tbody>
<tr><td>删除重复镜头后出现跳切，人物位置突然改变</td><td>被删镜头其实承担空间方向或动作衔接</td><td>恢复一个建立镜头，或用视线和动作桥接；不要用转场遮盖地理关系</td></tr>
<tr><td>全片每镜都短，却仍觉得拖</td><td>删短的是承担信息的镜头，重复信息仍留在时间线上</td><td>按“新增信息”重标镜头，先删重复与解释，再谈长度</td></tr>
<tr><td>每次修改后音乐点、字幕和对白都错位</td><td>在未锁定版本上使用波纹删除，且未检查联动片段</td><td>复制修改版本，关闭不必要联动，重新核对源时间码与参考片</td></tr>
<tr><td>同一镜头在工程里卡顿，换机器又正常</td><td>代理丢失、缓存或素材格式造成假性节奏问题</td><td>先回套原片或重建代理，再判断动作与切点；记录软件和素材版本</td></tr>
<tr><td>结尾更紧，却缺少代价</td><td>只按时长修剪，把结果和余波一起删掉</td><td>保留人物选择造成的可见后果，先删结果前的无效等待</td></tr>
<tr><td>修改清单写“第二段没感觉”</td><td>问题没有定位到时间码和信息缺口</td><td>改写成某一时间点、观众不知道什么、需要增加或删除什么</td></tr>
</tbody></table></div>

<figure data-media-id="post-rough-cut-deep-check">
  <img src="/images/diagrams/zh/post-rough-cut-check-zh.svg" width="1280" height="720" alt="粗剪：先让片子成立 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先核对输入、再按步骤执行并记录结果。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“”，优先动作是“”，验证时看“”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“症状 / 真正原因 / 修复动作”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“[ ] 一句话故事只有一位主角、一个主要目标和一个核心阻力。”作为第一项，配合“写一句话故事。用“谁想要什么，但因为什么阻力，必须做什么”描述全片；出现第二个主角目标时先合并或删减，不急着摆镜头。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

<h2>验收清单</h2>
<ul>
<li>[ ] 一句话故事只有一位主角、一个主要目标和一个核心阻力。</li>
<li>[ ] 每个保留镜头都能说出新增的信息或因果作用。</li>
<li>[ ] 看片者能复述主角想要什么、被什么挡住、最后发生什么。</li>
<li>[ ] 删除或裁剪后没有跳切、空间方向错误和动作缺失。</li>
<li>[ ] 结果与余波仍在，结尾没有只剩漂亮空镜。</li>
<li>[ ] A/B 比较只改变一个结构变量，声音和画面版本一致。</li>
<li>[ ] 每条修改都有版本、镜头、源时间码、新时间码和原因。</li>
<li>[ ] 临时音乐没有掩盖结构问题，代理与原片可正常播放。</li>
<li>[ ] 未解决事项已列出，结构版没有冒充精修完成版。</li>
</ul>

<h2>可复用产出</h2>
<p>使用记录模板管理每一轮粗剪：先写一句话故事和版本条件，再填前后对比、删镜头判断与时间码日志。可复制检查表也能直接用于看片会。</p>
<p><a href="../../assets/templates/rough-cut-record.zh.md" download>下载粗剪版本与删镜头记录模板（Markdown）</a></p>

<h2>边界</h2>
<ul>
<li>“无意义镜头不超过三秒”不是通用标准。判断依据是信息是否变化和观众是否理解，动作戏、观察镜头与喜剧停顿需要不同处理。</li>
<li>本页解决结构组装和删镜头，不替代精剪、调色、混音、字幕或声音设计。空间、视线和可及性问题超出结构范围时，应回到对应页面。</li>
<li>时间码例子采用 25 fps 非丢帧。使用 23.976、29.97 或其他丢帧格式时，必须按工程实际设置重新记录，不能照抄秒数。</li>
<li>本文没有声称完成客户试映或软件实机复跑；57 秒结果来自示例素材的减法，不证明任何影片都应剪到同一时长。</li>
<li>官方软件文档只用于核对操作术语与功能入口，不证明某种剪辑方法必然更好；社区准则不作为创意方法来源。</li>
</ul>
<p>同集群可先读<a href="https://post.tvcn.org/article/fine-cut/">细剪：把粗剪的毛边修掉</a>建立精修判断，再回到本页处理结构。</p>
<!-- INTENT_SCOPE -->



<figure class="article-photo" data-media-id="photo-post-yamaha-ns-10-monitor-at-audio-mix-house-studio-c-134" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-yamaha-ns-10-monitor-at-audio-mix-house-studio-c-134-400.webp 640w, /assets/media/derived/photo-post-yamaha-ns-10-monitor-at-audio-mix-house-studio-c-134-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-yamaha-ns-10-monitor-at-audio-mix-house-studio-c-134-800.webp" alt="粗剪：先让片子成立 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="853" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：粗剪：先让片子成立。 <span class="media-credit">摄影：Audio Mix House from United States · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-splice-vision-1" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-splice-vision-1-400.webp 640w, /assets/media/derived/photo-post-splice-vision-1-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-splice-vision-1-800.webp" alt="粗剪：先让片子成立 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：粗剪：先让片子成立。 <span class="media-credit">摄影：Sintegrity · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


## 决策表

| 粗剪检查 | 保留条件 | 处理方式 |
| --- | --- | --- |
| 主线清晰 | 去掉后观众会看不懂 | 保留并前置 |
| 信息重复 | 同一信息出现第二次 | 留信息更具体的一次 |
| 节奏拖沓 | 连续两段没有新信息 | 合并或删去一段 |

<!-- SOURCES_START -->
上游读 [分镜表：把一句话拆成 8 个能拍的镜头](https://story.tvcn.org/article/storyboard/)，下游读 [品牌片：先让人相信一句话](https://formats.tvcn.org/article/brand-film/)，横向读 [转场：不是遮住时间，是交代时间](https://post.tvcn.org/article/transitions/)。

<h2>参考与延伸阅读</h2>
<ul>
<li>[S34] <a href="https://helpx.adobe.com/premiere-pro/user-guide.html">Adobe：Premiere Pro 官方指南</a> — 2026-11-28 访问。用于核对时间线、序列、修剪和波纹编辑等操作术语；不用于证明本文删镜头规则或示例时长。</li>
<li>[S60] <a href="https://support.apple.com/guide/final-cut-pro/welcome/mac">Apple：Final Cut Pro 官方指南</a> — 2026-11-28 访问。用于核对项目时间线与剪辑操作入口；不同版本的菜单和联动行为需单独复核。</li>
<li>[S30] <a href="https://www.blackmagicdesign.com/products/davinciresolve">DaVinci Resolve：官方文档</a> — 2026-11-28 访问。用于核对剪辑页、代理与时间线功能术语；不把软件功能说明当作观众判断证据。</li>
</ul>
<!-- SOURCES_END -->
