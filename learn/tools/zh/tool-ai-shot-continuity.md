---
id: tools.template.tool-ai-shot-continuity
site: tools
type: template
lang: zh
route_role: core
translation_key: tools.template.tool-ai-shot-continuity
translation_status: source
title: "镜头连续性核对表模板：实拍基准与 AI 再生成逐项对照"
summary: "六项连续性：光向与光比、色温、焦段透视、运动与轴线、服化道、声音；先填实拍基准并拍照存档，每个 AI 镜头逐项过关，不过就回炉或改实拍。"
slug: tool-ai-shot-continuity
aliases: [tool-ai-shot-continuity]
canonical_site: tools
canonical_path: /article/tool-ai-shot-continuity/
status: published
diagram: /images/diagrams/zh/tool-ai-shot-continuity.svg
diagram_alt: 镜头连续性核对表六项对照图：实拍基准、AI 再生成核对两栏。
diagram_caption: 实拍前先填中间一列并拍照存档，每个 AI 镜头过六项才进剪辑。
difficulty: intermediate
stage: field-note
format: template
authors: [TVCN 编辑部]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [Studio, Wan2.1]
depth: deep
deep_minutes: 8
related: [main.path.path-local-ai-film, tools.template.tool-one-scene-night-lighting, formats.case.case-one-scene-night]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["keyframes", "generation"]
---
<!-- DEEP_DIVE_START -->
<p>任务：实拍和本地 AI 镜头剪在一起时，观众不觉得“跳”。读完拿走六项连续性核对表、每项的实拍基准写法、AI 再生成核对方法与一个完整示例。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="tool-ai-shot-continuity-core">
  <img src="/images/diagrams/zh/tool-ai-shot-continuity.svg" width="1280" height="720" alt="镜头连续性核对表：光向与光比、色温与色调、焦段与透视、运动与轴线、服化道、声音六项的实拍基准与 AI 核对对照。">
  <figcaption>实拍前先填中间一列并拍照存档，每个 AI 镜头过六项才进剪辑。</figcaption>
</figure>
<!-- DIAGRAM_END -->

**结论：** 连续性不是“看着像就行”，而是六项可写下来的参数：**光向与光比、色温与色调、焦段与透视、运动与轴线、服化道、声音**。实拍前把基准拍下来存档；生成后逐项对，不过关的镜头重生成或改实拍。

| 连续项 | 实拍基准（先填） | AI / 再生成核对 |
| --- | --- | --- |
| 光向与光比 | 主光左前方 45°，光比约 3:1 | 生成背景主光方向一致，加接触阴影 |
| 色温与色调 | 3200K 暖调，阴影略偏青 | 统一白平衡，不逐镜跳色 |
| 焦段与透视 | 50mm 中景，平视 | 提示词写清焦段与机位高度，避免广角畸变 |
| 运动与轴线 | 人物由左向右，轴线在左 | 再生成镜头保持同侧运动方向 |
| 服化道 | 蓝色外套、木桌、白杯 | 参考图锁定颜色与道具位置 |
| 声音 | 现场环境声，对白清晰 | AI 镜头补同环境底噪，不出现新声源 |

## 完整例子：一声“咔”之后怎么填

| 镜号 | 光向与光比 | 色温 | 焦段 | 轴线 | 结论 |
| --- | --- | --- | --- | --- | --- |
| S03 实拍 | 左前 45°，3:1 | 3200K | 50mm 平视 | 左→右 | 基准 |
| S08 AI | 提示写“front-left” | 调色统一到 3200K | 提示写“50mm, eye level” | 保持左→右 | 通过 |
| S09 AI | 生成成右前光 | 偏冷 4000K | 35mm 偏广 | 反向 | 不通过，重写提示并重生成 2 次 |

1. **开机先填基准。** 每个场景拍第一个实拍镜头时，把光向、色温、焦段、轴线与道具拍照并写明。
2. **AI 镜头带表生成。** 写提示词时逐项对照基准列，写不出来的项就先测试再定稿。
3. **合成后逐项打勾。** 在剪辑软件里把实拍与 AI 镜头并排，对照六项逐条勾，必要时加接触阴影或轮廓光。
4. **不过关的处理。** 同一镜头重生成最多 2 次；仍不过就改实拍，或把该镜头换成不需要连续性的空镜。

| 失败现象 | 可能原因 | 修复动作 |
| --- | --- | --- |
| 剪在一起时“跳” | 光向或色温不一致 | 按基准列调色，或加轮廓光与接触阴影 |
| 人物方向反了 | 提示词没写屏幕方向 | 提示词写“由左向右移动”，固定种子重生成 |
| 广角畸变不像同一台机 | 没写焦段 | 写清 50mm 平视，避免“wide angle” |
| 道具颜色变了 | 没有参考图 | 上传参考图，或后期局部调色 |
| 声音穿帮 | AI 镜头带新声源 | 用实拍环境床统一铺底，删多余音效 |

- [ ] 每个场景的实拍基准六项已填并拍照存档。
- [ ] 每个 AI 镜头六项逐条打勾，签字或写明复核人。
- [ ] 不过关的镜头有重生成或改实拍的记录。
- [ ] 全片相邻镜头抽查 3 组，确认不“跳”。

## 边界

- 本页是模板，不保证任何模型都能一次生成；重生成次数与系数要算进工期表 /article/tool-ai-budget-time/ 。
- 涉及人物正脸的镜头优先实拍，不拿生成结果冒充实拍。

镜头连续性表不只记“衣服颜色”，它要能让你在补拍或重生成时快速复现同一场景。最容易漏的三个字段是：光向、道具位置、角色状态。

| 字段 | 要写什么 | 漏掉后的失败 | 重生成前怎么用 |
| --- | --- | --- | --- |
| 光向与色温 | 主光从人物哪一侧来、暖或冷、影子落在哪边 | 镜头一切换，人物脸上亮暗面反转 | 把主光方向写进提示词，参考图只保留同一光向的 |
| 道具位置 | 杯子、书、门牌在画面左/右、是否被遮挡 | 上一个镜头杯子在左手，下一个跑到右手 | 给道具做正反打参考图，必要时重拍手部 |
| 角色状态 | 衣服、发型、是否拿东西、情绪强度 | 同一场戏里领口、袖口或情绪突然变化 | 用一张定妆卡和一个“不可变项”列表逐镜核对 |

**实操方法：** 每个镜头保存“首帧、尾帧、参考图”三张缩略图，命名与镜头号一致；生成或实拍前对照上一镜的尾帧，而不是凭记忆。**失败修正：** 如果只是背景或边缘漂移，先裁切或轻微调色；如果角色服装、手上道具或主光方向变了，不要用后期硬救，直接重生成或补拍 1 镜，并把原因写进连续性表，避免下一条再犯。

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S-EXT1] [Hugging Face Diffusers 官方文档](https://huggingface.co/docs/diffusers/index) — 2026-12-27 核对。用于支撑《镜头连续性核对表模板：实拍基准与 AI 再生成逐项对照》中图生图与连续性控制的模型边界相关表述；具体条款与参数以官方现行页面为准。
- [2. Wan2.1 官方仓库（本地模型与许可）](https://github.com/Wan-Video/Wan2.1) — 官方公开页面

<!-- SOURCES_END -->
