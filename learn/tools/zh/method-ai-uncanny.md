---
id: main.method.method-ai-uncanny
site: main
type: template
lang: zh
route_role: core
translation_key: main.method.method-ai-uncanny
translation_status: source
title: AI 不自然感诊断
summary: "用可观察的脸、手、动作、声音和节奏记录定位不自然感；先写时间码与现象，再决定重生成、修补或改镜头。"
slug: method-ai-uncanny
aliases:
- method-ai-uncanny
canonical_site: main
canonical_path: /article/method-ai-uncanny/
status: published
diagram: /images/diagrams/zh/method-ai-uncanny.svg
diagram_alt: "把“假”写成时间码和现象：脸、手、动作、声音、节奏分别定位，再选择重生成、修补或改镜头；没有时间和现象记录，就无法判断该重生成、修补还是改镜头。"
diagram_caption: "把“假”逐条定位到时间码和现象：脸、手、动作、声音、节奏各有记录；没有时间和现象，先别决定重生成还是改镜头。图中为 TVCN 原创教学示意，不是实拍或产品实测。"
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 编辑部
last_verified: '2026-11-28'
review_due: '2027-05-28'
depth: deep
deep_minutes: 9
related: [main.method.method-ai-consistency, main.method.method-ai-rights, tools.deep.deep-ai-toolchain]
sources: [S98, S96]
source_kind: sourced
test_context: "本文是原创虚构教学诊断流程，片段、人物、时间码与判断均为演示设定；没有模型实测、观众研究、心理测量或真实客户反馈。"
known_failures: "“不自然”依赖镜头语境、播放尺寸和观看者，不能换算成统一分数。局部修补可能制造新的边缘、口型或运动问题；静帧通过也不代表连续动作通过。"
content_type: practical-guide
formats: []
stages: ["keyframes", "generation"]
---
<!-- DEEP_DIVE_START -->
<p class="media-disclosure"><strong>原创虚构教学：</strong>以下片段与判断只演示如何记录现象，不是模型评测、观众调查或真实客户反馈。</p>

<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="method-ai-uncanny-core">
  <img src="/images/diagrams/zh/method-ai-uncanny.svg" width="1280" height="720" alt="把“假”写成时间码和现象：脸、手、动作、声音、节奏分别定位，再选择重生成、修补或改镜头；没有时间和现象记录，就无法判断该重生成、修补还是改镜头。">
  <figcaption>把“假”逐条定位到时间码和现象：脸、手、动作、声音、节奏各有记录；没有时间和现象，先别决定重生成还是改镜头。图中为 TVCN 原创教学示意，不是实拍或产品实测。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="main-method-ai-uncanny-deep-check">
  <img src="/images/diagrams/zh/main-method-ai-uncanny-check-zh.svg" width="1280" height="720" alt="AI 不自然感诊断 开工前三步现场核对示意图">
</figure>

## 先看结论

不要给 AI 画面打一个“恐怖谷分数”。把问题写成时间码加可见、可听现象：脸变了、手指数量变了、脚底滑动、尾音被截断、停顿与动作不同步。分别检查脸、手、动作、声音和节奏，先判断是局部缺陷、连续运动问题还是声音剪辑问题，再选择重生成、人工修补或改镜头。

## 适用条件

| 输入或条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 有原始生成文件与时间线 | 素材目录与剪辑工程 | 只看压缩预览，无法判断细节 |
| 能按目标尺寸正常播放 | 交付规格与播放设备 | 用超大单帧替代目标尺寸观看 |
| 脸或手是信息重点 | 分镜与表演目的 | 对所有背景细节平均用力 |
| 有连续动作与声音 | 完整片段与波形 | 只截最好看的一帧 |
| 能逐帧与慢速回放 | 播放器与时间码显示 | 把慢速检查当作最终观感 |
| 能取得参考或原声 | 实拍参考、录音、角色卡 | 没有基准却断言哪里不像 |
| 修补不会破坏授权 | 素材许可与授权范围 | 用无权真人素材修补生成画面 |

适合短片、广告、分镜预演与混合实拍项目。需要先明确镜头要表达什么；如果观众必须相信人物身份或长时间表演，应优先实拍，而不是无限修补生成片段。

## 怎么做：八步可观察诊断

1. **正常速度看全片。** 记录第一次发现异常的时间码，并用一句只含现象的话描述，不写“很假”“太恐怖”。
2. **脸部分类。** 看眼神高光、左右对称、鼻孔、牙齿、耳朵、发际线和转头时的皮肤边缘；区分闪烁、漂移与固定偏差。
3. **手部分类。** 看指节、指尖数量、握持关系、手心朝向和道具接触；检查手是否在动作中突然换形。
4. **动作分类。** 看重心、脚底接触、衣摆惯性、遮挡关系和运动方向；记录滑动、反向弯曲或动作突变的时间码。
5. **声音分类。** 听呼吸、齿音、词尾、情绪起伏、空间感与音色跳变；看口型只用于定位，不凭静帧判断对白。
6. **节奏分类。** 对照台词停顿、重音、动作起止与剪辑点；把声音问题与画面问题分开记录。
7. **选择最小修复。** 单帧瑕疵可局部修补，连续形变优先缩短或重生成，声音问题回录音与剪辑，场景不依赖人物时改空镜。
8. **复测完整片段。** 修后在目标尺寸正常速度、静音、只听声音和逐帧四种方式各看一遍，确认没有引入新问题。

先定位再处理，能避免“磨皮、加滤镜、换音乐”同时发生，最后无法知道是哪一步有效。

## 完整例子：20 秒门口片段

设定：原创虚构人物“小满”在门口说一句“我回来了”，随后拿起钥匙。片段 20 秒，含生成画面与后期声音；以下时间码和现象均为教学设定。

| 时间码 | 观察方式 | 可观察现象 | 判断与处理 | 复测结果 |
|---|---|---|---|---|
| 00:02.1 | 正常速度 | 右眼高光位置与左眼不一致 | 脸部固定偏差，试局部修补 | 边缘干净，保留 |
| 00:05.8 | 逐帧 | 门把从手指间穿过 | 手与道具接触关系错误 | 缩短拿钥匙动作 |
| 00:08.0 | 静音慢放 | 右脚尖向内翻转 | 动作方向异常 | 改为原地转身 |
| 00:11.4 | 只听声音 | “回来了”尾音被截断 | 声音剪辑问题 | 换完整录音尾句 |
| 00:13.2 | 声画对照 | 台词停顿比钥匙动作早 | 节奏不同步 | 移动剪辑点，不改画面 |
| 00:16.5 | 正常速度 | 门框边缘轻微呼吸 | 背景形变 | 裁去右侧门框 |
| 00:18.0–20.0 | 完整回放 | 修补处无新闪烁 | 综合复测 | 作为本片段候选 |

最终采用修补后的 20 秒版本，但把结论限定为“此片段、此尺寸可用”。若改为面部特写或竖屏裁切，必须重新检查修补边缘与动作范围。

## 怎么选

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 单帧耳朵变形 | 局部修补 | 切到侧脸或远景 | 前后各一秒连续播放 |
| 手指连续交叠 | 缩短手部动作 | 手出画或改道具插入 | 逐帧看接触关系 |
| 脚底滑动 | 改原地动作或实拍 | 裁掉脚部并用声音过渡 | 看接触点与重心 |
| 口型无法对上 | 用后配音或改不露嘴镜头 | 重生成短句 | 声画同步听完整句 |
| 音色中途变化 | 回录音或分段修补 | 用环境声覆盖 | 只听声音检查跳变 |
| 动作与停顿错位 | 调整剪辑点与声音 | 延长反应镜头 | 对照波形和动作起止 |
| 多处同时失败 | 停止局部修补 | 换镜头、空镜或实拍 | 用完整叙事替代缺陷片段 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 脸一会儿圆一会儿尖 | 连续生成缺少稳定身份基准 | 固定角色参考并缩短运动 |
| 皮肤越磨越没有纹理 | 用磨皮掩盖形状与光线错误 | 回原始帧，先修边缘与光源 |
| 手指数量正常但握不住 | 指节与道具接触关系未核对 | 改握持动作或使用道具插入 |
| 走路像踩滑板 | 脚底接触与重心不连续 | 改原地动作或换实拍 |
| 衣服像贴在身上 | 运动缺少重量与惯性 | 放慢动作、缩短位移或改宽景 |
| 对白机械但画面正常 | 语音节奏与表演不匹配 | 重录并对照动作停顿 |
| 修完一处又闪另一处 | 局部修补跨帧不稳定 | 扩大到完整镜头重做，减少逐帧拼补 |
| 加音乐后问题被掩盖 | 审查条件被声音分散 | 静音复测画面，再单独听声音 |

## 验收清单

- [ ] 每条问题都有时间码、观察方式和一句现象描述。
- [ ] 脸、手、动作、声音和节奏五类均已分别检查。
- [ ] 眼睛、牙齿、耳朵、指尖和道具接触有目标尺寸复核。
- [ ] 脚底、重心、衣摆和遮挡在连续动作中可接受。
- [ ] 台词词尾、呼吸、音色与空间感单独听过。
- [ ] 口型、重音、停顿和动作起止已做声画对照。
- [ ] 修补处前后连续播放，没有新闪烁、边缘或运动问题。
- [ ] 最终候选在交付尺寸正常速度完整通过，并保留失败记录。

## 可复用产出

下载 [AI 不自然感诊断记录表（中文）](../../assets/templates/method-ai-uncanny-record.zh.md)。先填时间码和现象，再选择处理；不要把“重生成”当成所有问题的默认答案。

## 边界

- 本文不使用恐怖谷量表、心理测量或观众研究，也不把个人观感写成科学结论。
- 示例片段和判断均为原创虚构教学，不代表任何模型、软件或真实客户的实测表现。
- 静帧、慢放和逐帧只是诊断手段，最终以目标尺寸正常速度与完整声音为准。
- 修补必须遵守素材许可与人物授权；无法通过复核的关键表演应改用实拍或放弃该镜头。

> 意图分工：本页只诊断生成内容中可观察的脸、手、动作、声音与节奏问题，不负责工具选型或权利放行。先在 <a href="https://learn.tvcn.org/article/deep-ai-toolchain/">AI 工具链：生成、配音、渲染</a> 判断生成链路，再回本页定位片段问题；权利缺口另查权利页。

<figure class="article-photo" data-media-id="photo-main-summer-film-school-2025-13" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-summer-film-school-2025-13-400.webp 640w, /assets/media/derived/photo-main-summer-film-school-2025-13-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-summer-film-school-2025-13-800.webp" alt="AI 不自然感诊断 相关场景与器材的图库示意照片" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>题图（图库照片）：AI 不自然感诊断。 <span class="media-credit">摄影：Pavel Bednařík (WMCZ) · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S98] [StudioBinder：StudioBinder 影视制作博客](https://www.studiobinder.com/blog/)。参考资料核对日期：2026-12-16。核对分镜、场记与制片流程术语。 · [存档快照](https://web.archive.org/web/20261209072949/https://www.studiobinder.com/blog/)
- [S96] [美国版权局：版权与人工智能](https://www.copyright.gov/ai/)。参考资料核对日期：2026-12-16。核对独立叙事开发与工作坊资源。

<!-- SOURCES_END -->
