---
id: animation.2d.animation-lip-sync
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.2d.animation-lip-sync
translation_status: source
title: "口型：先对辅音，再画表情"
summary: "先把定稿台词拆成闭、开、圆、咧四组嘴形，再把闭唇音对齐声音释放点，最后加元音与晚到的表情；附 72 帧构造例子、决策表与可下载记录表。"
slug: animation-lip-sync
aliases: [animation-lip-sync, 口型, lip sync]
canonical_site: animation
canonical_path: /article/animation-lip-sync/
status: published
difficulty: intermediate
stage: post
format: animation
tools: []
authors: ["TVCN 动画组"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/zh/animation-lip-sync.svg
diagram_alt: "口型制作从定稿声音进入闭、开、圆、咧四组嘴形，闭唇辅音先对齐释放点，再连接元音；眼睛与头部延迟跟在嘴部之后，静音与有声审查同时通过才进入交付。"
diagram_caption: "先看波形上的闭唇标记是否与嘴部闭合及释放对齐，再看表情是否晚于嘴部到达。台词或音频版本改变后必须重排口型，不能只挪动表情。图中为 TVCN 原创时序示意，不是语音识别或动作捕捉结果。"
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.timing.animation-timing, formats.brand.brand-film]
sources:
- S63
- S62
- S59
test_context: "复核方式：对照 Toon Boom、Blender 与 After Effects 公开文档核对时间线、关键帧、图层和音频预览术语，并用 72 帧构造台词检查流程可执行性；未声明完成语音识别精度、真实演员口型或客户镜头实测。"
known_failures: "常见失败：按字母逐字切形、闭唇音早于或晚于释放点、元音停留过长造成咀嚼感、眼睛与嘴同帧、头部逐字点头、换音频后沿用旧帧表。"
verified: 2026-11-22
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "generation"]
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="animation-lip-sync-core">
  <img src="/images/diagrams/zh/animation-lip-sync.svg" width="1280" height="720" alt="口型制作从定稿声音进入闭、开、圆、咧四组嘴形，闭唇辅音先对齐释放点，再连接元音；眼睛与头部延迟跟在嘴部之后，静音与有声审查同时通过才进入交付。">
  <figcaption>先看波形上的闭唇标记是否与嘴部闭合及释放对齐，再看表情是否晚于嘴部到达。台词或音频版本改变后必须重排口型，不能只挪动表情。图中为 TVCN 原创时序示意，不是语音识别或动作捕捉结果。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-animation-lip-sync-deep-check">
  <img src="/images/diagrams/zh/animation-animation-lip-sync-check-zh.svg" width="1280" height="720" alt="口型：先对辅音，再画表情 开工前三步现场核对示意图">
</figure>

## 任务与结论

任务是把一条定稿声音拆成可表演、可复查的口型时间表，同时让眼睛、头部和身体反应跟随语言节奏，而不是逐字打拍子。结论是：先确认音频版本和语言，再把声音分成闭、开、圆、咧四组基础嘴形；优先对齐 m、b、p 等闭唇音的闭合与释放，然后连接元音，最后增加晚到的表情。

观众判断“这个角色在说话”时，闭唇时机、重音和反应比嘴部细节更有用。不要给每个字母都切一个形状，也不要把四组嘴形当成所有语言的标准答案。最终记录必须包含音频版本、台词、闭唇帧号、嘴形变化和表情偏移。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 定稿音频与版本 | 声音文件、时间线、文件名和版本记录 | 口型已经开工，台词仍可随时替换 |
| 语言与发音 | 台词文本、母语审听或演员确认 | 用英文音素规律套所有语言 |
| 帧率与帧范围 | 镜头表、时间线和下游输出规范 | 用预览速度决定口型帧号 |
| 角色嘴部设计 | 角色设定、模型限制和侧面参考 | 每帧临时发明新嘴形 |
| 镜头尺度与可见性 | 构图、角色尺寸和目标播放器 | 在特写里做远处看不清的微小变化 |
| 表情与头部层级 | 眼睛、眉毛、头部和身体层清单 | 嘴、眼、头在同一帧到位 |
| 审查方式 | 静音看形、开声音看同步、目标播放器 | 只看单张嘴形，不听释放和重音 |
| 语言或表演目标 | 对白导演、角色情绪和场景目的 | 只追求音素准确，忽略角色状态 |

适合有定稿对白、基础嘴形和逐帧播放条件的二维或三维角色动画。执行者需要能显示波形、帧号、音频版本并分层控制表情。本文不替代配音表演、语音识别、面部动作捕捉或手语；画外音和歌唱还需要单独设计可见性与节奏。

## 怎么做

### 1. 锁声音，再听三类信息

1. 确认声音文件、采样率、镜头起点、帧率和总帧数，把音频版本写进镜头记录。
2. 先听闭唇音和爆破音的释放，再听元音长度，最后听句子重音和停顿。
3. 对照台词逐句标出闭唇候选帧；含糊或连读处请表演者确认，不靠自动转写硬猜。
4. 保存一份带标记的参考音频或截图，口型表必须能回到同一时间点复查。

先听释放而不是先画嘴，是因为闭合是否“合上”与声音是否“放出来”是两个相邻事件。只有音频定稿，帧号才有意义。

### 2. 建立四组基础嘴形

1. 闭：双唇完全接触，适用于本语言中需要真实闭唇的音。
2. 开：下颌明显下降，适用于低元音和部分开元音。
3. 圆：双唇收圆并前伸，适用于圆唇元音。
4. 咧：嘴角横向展开，适用于展唇元音；需要时再增加一个中性形状。
5. 每组保存正面、侧面或三四分之三视角的基准图，记录下颌、唇形和脸部变形限制。

### 四组嘴形：闭、开、圆、咧

四组是角色设计的简化映射，不是完整音素表。每个音选择最接近的可读形状，不为追求音素数量牺牲角色一致性。简化风格可以只用闭、开和中性三组，但闭唇释放仍必须对齐。

### 3. 先放闭唇，再连接元音

1. 在候选帧的稍前位置放真正闭合的双唇，闭合至少保持一个项目帧。
2. 在释放点打开嘴形；元音越长，开口保持越久，但形状仍要服从表演和角色限制。
3. 两个闭唇音之间至少保留一个可读元音；不要在每个字母边界都切形。
4. 对爆破音观察闭合、短暂蓄压和释放三个阶段，避免嘴提前打开或开得太晚。
5. 静音播放只检查嘴形是否像同一个角色在说话；不能读出的句子回到嘴形映射，不先加表情掩盖。

闭唇帧的“一帧”是操作起点，不是所有帧率下的固定时长。低帧率或快速连读可能无法逐音呈现，应优先保留闭唇对比和句子重音。

### 4. 让表情晚到，头部只做句子动作

1. 嘴部先到，眼睛和眉毛可晚 2–4 帧作为调试起点，头部再晚一点。
2. 一句台词只设一个主要头部动作，例如看向对方、低头或轻微转头；重音可以触发动作，但不要逐字点头。
3. 句尾先停嘴，再让眼神和头部落下；停顿处保留角色仍在听或思考的状态。
4. 眨眼、呼吸和衣物延迟单独记录帧数，不与口型共用同一组关键帧。

表情的作用是解释“怎样说”，嘴形的作用是解释“说了什么”。两者同步过头会像贴纸，延迟过多又会变成事后反应，需要按镜头尺度调整。

### 5. 双通道审查与变更控制

1. 静音连续播放，检查嘴形种类、角色一致性、开合节奏和句尾状态。
2. 开声音播放，逐句检查闭唇释放、重音、停顿与表情反应。
3. 再在目标播放器和交付帧率下检查一次，排除预览速度造成的假同步。
4. 台词、音频剪辑或镜头起点改变后，旧口型帧表标记失效；先重排声音事件，再迁移可复用嘴形。

## 完整例子

演练说明：以下台词、帧号和偏移用于演示方法，不是语音识别结果、演员口型实测或客户镜头。

设定：英文台词 Meet me by the map.，3 秒，24 fps，总帧数 72，角色半身近景；使用闭、开、圆、咧四组嘴形，并允许一个中性过渡形。音频和镜头已经锁定，句尾留出表情回落时间。

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1. 算范围 | 3 秒 × 24 fps | 72 帧，帧号 1–72 |
| 2. 标闭唇事件 | Meet 的 m：f1；me 的 m：f12；by 的 b：f24；map 的 m：f42；map 的 p：f54 | 五个闭唇候选点都有帧号 |
| 3. 放闭合与释放 | f1–f2 闭，f3 展唇释放；f12–f13 闭，f14 展唇释放；f24–f25 闭，f26 开合释放 | 前三个闭唇音先合后开，与候选释放点相邻 |
| 4. 连接元音与停顿 | f26–f35 用开合形；f36–f41 给 the 留中性过渡；f42–f43 闭，f44 开放；f50–f53 保持开 | by the 的连读有可读过渡，map 的元音有保持 |
| 5. 收句尾 | f54–f55 闭合并保持到 f72；中间只按表演需要轻微变化 | 末尾 p 闭合后没有继续逐字咀嚼 |
| 6. 加表情偏移 | 眼神在 f24 重音后于 f27 到；头部在 f29 开始一个轻转；句尾 f59 后落下 | 眼晚 3 帧，头晚于嘴，动作集中在句子而非每个字 |
| 7. 双通道审查 | 静音看形，再开声音核对五个释放点与句尾 | 留下逐句通过、失败和复测记录，不凭单张静帧批准 |

最终决定：若五个闭唇事件都能在目标帧率下辨认，且表情没有抢在语言前面，才进入最终上色和输出。若 by the 的连读听不清，先请表演者确认发音并重排 f24–f41；不要用更快表情掩盖口型错误。

## 怎么选

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 每个字都画，嘴仍像在嚼东西 | 合并相邻音，只保留可读闭唇与元音变化 | 进一步简化成三组基础嘴形 | 静音看一句话是否能读出节奏 |
| 闭唇释放总差半拍 | 对照释放点重排闭合与打开帧 | 在低帧率下保留闭唇对比，删次要音 | 开声音逐句标记提前或延后 |
| 特写里嘴形很准，角色却像配音 | 把眼神和头部反应晚到重音之后 | 减少嘴形细节，增加一个句子级表情 | A/B 只比较表情偏移 |
| 头部每个字都点 | 删掉逐字动作，只留一句主动作 | 把重音动作移到眼神或肩膀 | 静音看头部动作数量 |
| 角色设计只能做两种嘴形 | 用闭、开加中性过渡建立映射 | 增加一个圆唇或展唇形，二选一 | 检查全台词是否仍有可读闭唇对比 |
| 音频换了但时长几乎一样 | 重新标释放点，废弃旧帧表 | 只迁移未受影响的嘴形素材 | 对比新旧音频波形与首末帧 |
| 快速连读听不清 | 请表演者确认，优先保留句子重音 | 放慢表演或减少口型变化 | 母语审听者复述听到的词 |
| 静音通过，开声音不同步 | 以声音事件为准重排口型 | 调整镜头起点并同步迁移表情 | 同一版本双通道各看一遍 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 嘴一直动，却看不出说了什么 | 按字母切形，缺少可读闭唇和元音停留 | 合并变化，保留闭唇对比和主要元音，再静音复述台词 |
| 双唇已经张开，爆破音才出现 | 打开帧按字形中心放置，没有按声音释放点对齐 | 把闭合放在释放前，打开帧对齐释放，再逐句复测 |
| 元音拖得太长，像咀嚼 | 把口腔形状当成必须保持的姿势，没有按声音长度退出 | 缩短停留，在下一个辅音前退出元音并保留角色状态 |
| 嘴形准确，眼睛却先知道答案 | 表情与嘴部同帧或提前，语言重音没有承担时序 | 将眼神晚 2–4 帧，头部再晚一点，并做只改偏移的 A/B |
| 头部像在逐字打拍子 | 每个字都设了关键动作，没有句子级意图 | 删掉多余动作，只保留一个主视线或头部转折 |
| 同一角色每帧嘴形都在变 | 没有基准嘴形，唇形、下颌和注册随帧变化 | 回到四组基准图统一注册，只允许必要形变 |
| 换音频后旧口型全部偏掉 | 声音事件改变，但帧表和表情偏移被沿用 | 标记旧表失效，重标释放点，再迁移可复用形状 |
| 预览同步，导出后嘴慢半拍 | 序列帧率或音频起点在下游被改变 | 保持帧范围，核对 24 fps 解释和音频偏移，用首末事件复查 |

## 验收清单

- [ ] 音频版本、台词、语言、帧率、镜头起点和帧范围均已锁定。
- [ ] 闭、开、圆、咧四组嘴形有基准图，角色设计限制已经记录。
- [ ] 闭唇音有明确闭合、保持和释放帧号，在目标帧率下可辨认。
- [ ] 元音长度与声音相符，没有无意义延长或每字切形。
- [ ] 眼睛、眉毛和头部晚于嘴部，偏移以帧数记录。
- [ ] 一句台词只有一个主要头部动作，没有逐字点头。
- [ ] 静音审查能读出嘴形节奏和角色一致性。
- [ ] 开声音审查逐句通过闭唇释放、重音、停顿和句尾。
- [ ] 音频或镜头起点变更后，旧帧表已标记失效并重排。
- [ ] 下载记录表包含声音事件、嘴形时间表、失败修复和复测结果。

## 可复用产出

[下载 口型声音事件与表情时序记录表（Markdown）](../../assets/templates/animation-lip-sync-record.zh.md)。模板包含声音版本、四组嘴形、闭唇事件、逐句时间表、表情偏移、双通道审查、失败修复和验收；每条台词复制一份，换音频后新建版本。

## 边界

- 四组嘴形是简化设计映射，不是完整音素表，也不是所有语言的通用规则；具体语言需母语审听和角色设计共同确认。
- m、b、p 是本文英文例子的闭唇音，不代表其他语言具有相同音系或发音方式。
- 72 帧来自 3 秒 × 24 fps。帧号是构造演练，不是演员录音、语音识别精度或客户镜头结果。
- 闭唇保持一帧、眼神晚 2–4 帧是调试起点，不是所有帧率、镜头尺度和角色风格的固定答案。
- 快速连读、歌唱、画外音和极端简化角色可能需要不同策略；本文不替代配音表演、面部动作捕捉或手语。
- 官方文档只核对软件术语，不证明同步或表演效果。最终以定稿音频、目标帧率、目标播放器和交付规范验收。

## 继续往下：给已经在拍的人

把口型表与表演原则、动作时间和镜头目的一起交接。需要决定一句动作优先使用哪些原则时读 [十二原则：别一次全用](https://his.tvcn.org/article/animation-principles/)；需要调整两张关键姿势之间的重量时读 [动画的时间感：两张原画之间，决定重量](https://learn.tvcn.org/article/animation-timing/)；需要让对白服务于一句话和一个变化时读 [品牌片：先让人相信一句话](https://learn.tvcn.org/article/brand-film/)。

<!-- DEEP_DIVE_END -->

<figure class="article-photo" data-media-id="photo-animation-3d-medical-animation-corona-virus" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-3d-medical-animation-corona-virus-400.webp 640w, /assets/media/derived/photo-animation-3d-medical-animation-corona-virus-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-3d-medical-animation-corona-virus-800.webp" alt="口型：先对辅音，再画表情 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：口型：先对辅音，再画表情。 <span class="media-credit">摄影：https://www.scientificanimations.com · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-18" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-18-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-18-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-18-800.webp" alt="口型：先对辅音，再画表情 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：口型：先对辅音，再画表情。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S63] [No Film School：如何起步一家视频制作公司](https://nofilmschool.com/how-start-video-production-company)。访问日期：2026-11-26（2026-11-28 复核用途映射）。用于核对二维时间线、关键帧、绘制、图层和音频预览术语；不把软件功能当作音素映射或表演审美标准。
- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/)。访问日期：2026-11-26（2026-11-28 复核用途映射）。用于交叉核对关键帧、变形、动画和图像序列概念；不证明本文台词的同步结果，也不代表语音识别能力。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html)。访问日期：2026-11-26（2026-11-28 复核用途映射）。用于核对图层时序、音频预览和下游输出检查；不支撑本文的闭唇帧号、表情偏移或语言判断。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
