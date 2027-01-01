---
id: main.method.method-ai-consistency
site: main
type: template
lang: zh
route_role: core
translation_key: main.method.method-ai-consistency
translation_status: source
title: AI 角色与镜头一致性
summary: "先锁定角色、场景、道具、光线与镜头参考，再用同条件回归检查；每次只改一个变量，漂移就退回对应参考层。"
slug: method-ai-consistency
aliases:
- method-ai-consistency
canonical_site: main
canonical_path: /article/method-ai-consistency/
status: published
diagram: /images/diagrams/zh/method-ai-consistency.svg
diagram_alt: "五层参考锁定后一次只改一层：角色、场景、道具、光线和镜头都有基准，输出才可比；对照失败先退回对应参考层；通过项保留，一次只修一层。"
diagram_caption: "五层参考先锁定，再确认这次只改了一层；对照失败就退回对应参考层，不要同时改角色、场景和光。图中为 TVCN 原创教学示意，不是实拍或产品实测。"
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 编辑部
last_verified: '2026-11-28'
review_due: '2027-05-28'
depth: deep
deep_minutes: 9
related: [main.method.method-ai-rights, main.method.method-ai-uncanny, tools.deep.deep-ai-toolchain]
sources: [S98, S96]
source_kind: sourced
test_context: "本文是原创虚构教学流程，人物、项目、参数与结果均为演示设定；没有调用或评测具体模型，没有观众研究、真实客户或效果统计。"
known_failures: "不同工具对参考图、角色参考和镜头参数的支持不同；种子相同也不保证跨版本一致。近景身份、复杂遮挡和连续动作可能仍需人工重绘、实拍或缩短镜头。"
content_type: practical-guide
formats: []
stages: ["keyframes", "generation"]
---
<!-- DEEP_DIVE_START -->
<p class="media-disclosure"><strong>原创虚构教学：</strong>以下人物、镜头和数值只用于演示记录方法，不是模型实测、观众测试或真实客户案例。</p>

<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="method-ai-consistency-core">
  <img src="/images/diagrams/zh/method-ai-consistency.svg" width="1280" height="720" alt="五层参考锁定后一次只改一层：角色、场景、道具、光线和镜头都有基准，输出才可比；对照失败先退回对应参考层；通过项保留，一次只修一层。">
  <figcaption>五层参考先锁定，再确认这次只改了一层；对照失败就退回对应参考层，不要同时改角色、场景和光。图中为 TVCN 原创教学示意，不是实拍或产品实测。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="main-method-ai-consistency-deep-check">
  <img src="/images/diagrams/zh/main-method-ai-consistency-check-zh.svg" width="1280" height="720" alt="AI 角色与镜头一致性 开工前三步现场核对示意图">
</figure>

## 先看结论

AI 一致性不是“多写几句像谁”，而是建立一份可复用的基准，并让每个新镜头与它对照。至少固定角色、场景、道具、光线和镜头五类参考；每个镜头保留生成记录，变化只写一项。近景看身份与服装，全景看空间与道具，运动镜头看路径与速度；任何一层失败，都回到该层重做，不用后期统一掩盖。

## 适用条件

| 输入或条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 同一角色需出现在两个以上镜头 | 分镜表与出场清单 | 只做单张概念图却套用连续镜头流程 |
| 工具支持图像、角色或视频参考 | 当前产品文档与一次小样 | 把“支持参考”理解成“完全复制” |
| 输入素材已获使用许可 | 授权文件与素材登记 | 使用来源不明的真人照片或客户资产 |
| 已选定身份基准 | 正面、侧面、四分之三角度参考 | 每镜重新描述五官，没有可对照母版 |
| 场景与道具可编号 | 场景图、道具清单、照片 | 只写“红色杯子”，漏掉缺口与位置 |
| 光线有明确方向 | 灯位草图与参考帧 | 同时改主光方向和色温，无法定位漂移 |
| 镜头参数可记录 | 拍摄设置、分镜与生成日志 | 只写“近景”，焦段、高度和运动全缺失 |

适合短片、广告、分镜预演和小规模系列镜头。前置条件是能导出参考图、保存生成参数并逐镜回放；如果项目要求真实人物连续表演，应优先采用实拍基准。

## 怎么做：八步参考锁定与回归

1. **列镜头依赖。** 把每个镜头拆成角色、场景、道具、光线、镜头五栏，标出必须继承的项目。
2. **做角色母版。** 选原创虚构角色，保存正面、侧面、四分之三角度及全身参考，固定发型、脸型、服装和标志物。
3. **做场景母版。** 保存一张能看清门窗、墙面、主要家具和人物站立区的参考图，不把构图变化误记成场景变化。
4. **做道具母版。** 给关键道具编号，记录颜色、材质、尺寸、磨损和左右手；杯子缺口方向也要固定。
5. **写光线卡。** 记录主光方向、色温、柔硬、阴影方向和环境光比例，先保证能复述，不追求精确物理测量。
6. **写镜头卡。** 记录等效焦段、机位高度、距离、景别、运动方向和速度；同场对话尽量固定焦段与轴线。
7. **生成三镜回归。** 用同一组参考生成正面近景、侧面中景和带道具的全景，逐层对照，不批量放量。
8. **登记变更并复测。** 每次只改动作、机位或光线中的一项；通过后更新基准，未通过则保留失败图并回到对应层。

先固定不变量，再测试动作与机位，顺序反了会把参考错误、随机波动和真实创作变化混在一起。

## 完整例子：六镜短片的对照记录

设定：原创虚构人物“阿岚”穿深蓝外套，右脸颊有一颗小痣，手持缺口朝右的红色搪瓷杯；单一室内场景，主光从左前侧照入，参考焦段 50mm，目标镜头六条、总长 24 秒。所有数值均为教学设定。

| 镜头 | 参考锁定 | 唯一变化 | 对照方法 | 结果与决定 |
|---|---|---|---|---|
| S01 正面近景 | 角色母版、50mm、机位 1.5m | 无，建立基准 | 对照痣、眉形、发际线 | 通过，存为身份基准 |
| S02 侧面中景 | 同角色与场景 | 机位转向右侧 | 对照鼻梁、耳垂、外套领口 | 通过，保留机位卡 |
| S03 拿杯近景 | 道具 01 缺口朝右 | 手部动作 | 对照杯口、缺口、握持手 | 手指交叠，退回动作重做 |
| S04 窗边全景 | 场景母版、左前主光 | 景别改为全景 | 对照门窗、桌子和人物站位 | 桌子偏移，退回场景参考 |
| S05 走动中景 | 50mm、固定路径 | 人物向前走两步 | 逐帧看服装与道具惯性 | 杯子换手，缩短为一步 |
| S06 回头特写 | 角色母版、固定光向 | 表情与头部转向 | 对照痣、眼形和鼻侧阴影 | 通过，作为补拍模板 |

最终采用 S01、S02、S04、S06，S03 改短动作，S05 缩短路径。若焦段必须从 50mm 改为 35mm，应重新建立脸型与空间基准，而不是直接沿用特写结论。

## 怎么选

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 每镜都像不同的人 | 回到角色母版 | 减少景别变化 | 三角度并排看五官与标志物 |
| 脸像但衣服不同 | 固定服装参考与材质描述 | 改成不显材质的远景 | 看领口、纽扣和褶皱位置 |
| 场景每次重建 | 降低构图变化幅度 | 只用单场景空镜 | 门窗与家具逐项对照 |
| 杯子细节改变 | 使用独立道具参考 | 让道具出画 | 看缺口方向与握持手 |
| 明暗关系不同 | 固定主光方向再生成 | 统一为柔光或剪影 | 对照鼻侧阴影与投影方向 |
| 广角与长焦脸型不同 | 为两种焦段分别建基准 | 同场固定一种焦段 | 同表情、同距离对照 |
| 参考都一致但仍漂移 | 保留失败样本，缩短动作 | 人工修补或改实拍 | 至少三次同条件复测 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 提示词越来越长 | 用文字补偿缺失的视觉参考 | 删除重复形容词，补角色或道具参考 |
| 痣换边、发型变化 | 身份特征没有形成母版 | 选一张三视图，固定痣与发际线 |
| 衣服颜色接近但质感不同 | 只记录颜色，未记录材质与反光 | 增加衣料近景参考并固定光线 |
| 门窗位置变化 | 把景别变化当成场景变化 | 固定场景图与机位路径 |
| 杯子缺口消失 | 道具太小，参考权重不足 | 使用独立道具图或改拍手部以外镜头 |
| 阴影忽左忽右 | 光线文字含糊且同时改机位 | 写明“左前主光”，先固定机位再改动作 |
| 改完一个镜头全批变化 | 批量继承错误参考或版本更新 | 回到上一版基准，只重跑失败镜头 |
| 运动后脸才变形 | 参考锁定不能覆盖连续形变 | 拆短运动、减少遮挡或使用实拍 |

## 验收清单

- [ ] 五类参考均有文件或明确记录，角色有三角度基准。
- [ ] 关键道具有编号，颜色、材质、磨损和位置可对照。
- [ ] 每镜记录焦段、机位、景别、光向与唯一变化项。
- [ ] 三镜回归覆盖正面、侧面、带道具与全景空间。
- [ ] 痣、发型、服装、门窗和杯子缺口均逐项对照。
- [ ] 运动镜头按正常速度、静音与逐帧三种方式看过。
- [ ] 失败图与对应参考层、修改动作、复测结果一起保存。
- [ ] 最终序列在目标尺寸连续播放，没有未被记录的漂移。

## 可复用产出

下载 [AI 一致性与回归记录表（中文）](../../assets/templates/method-ai-consistency-record.zh.md)。一页记录一个场景：先填五类参考，再逐镜填唯一变化；空白项表示未验证，不得直接判为通过。

## 边界

- 本文不评测任何具体模型；参考图能力、参数名称和输出上限以实际工具版本为准。
- 教学数值只演示记录格式，不构成成功率、速度或画质承诺。
- 种子、提示词和参考图相同仍可能产生差异，连续镜头必须保留人工复核。
- 最终验收以实际输出文件、目标播放尺寸和项目分镜为准，不用单张漂亮样片代替全序列检查。

> 意图分工：本页只解决角色、场景、道具、光线和镜头的参考锁定与回归检查。先在 <a href="https://learn.tvcn.org/article/deep-ai-toolchain/">AI 工具链：生成、配音、渲染</a> 判断工具链是否可追溯，再回本页处理单镜与连续镜头的一致性。

<figure class="article-photo" data-media-id="photo-main-summer-film-school-2025-17" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-summer-film-school-2025-17-400.webp 640w, /assets/media/derived/photo-main-summer-film-school-2025-17-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-summer-film-school-2025-17-800.webp" alt="AI 角色与镜头一致性 相关场景与器材的图库示意照片" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>题图（图库照片）：AI 角色与镜头一致性。 <span class="media-credit">摄影：Pavel Bednařík (WMCZ) · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S98] [StudioBinder：StudioBinder 影视制作博客](https://www.studiobinder.com/blog/)。参考资料核对日期：2026-12-16。核对分镜、场记与制片流程术语。 · [存档快照](https://web.archive.org/web/20261209072949/https://www.studiobinder.com/blog/)
- [S96] [美国版权局：版权与人工智能](https://www.copyright.gov/ai/)。参考资料核对日期：2026-12-16。核对独立叙事开发与工作坊资源。

<!-- SOURCES_END -->
