---
id: animation.case.case-stop-motion-ad
site: animation
type: case
lang: zh
route_role: core
translation_key: animation.case.case-stop-motion-ad
translation_status: source
title: "案例拆解：15 秒黏土定格广告的 24fps 交接"
summary: "3 人小组用 15 天完成 15 秒黏土定格广告：12fps 实拍 180 帧，按 5 镜交接、配音和母版交付。"
slug: case-stop-motion-ad
aliases: [case-stop-motion-ad]
canonical_site: animation
canonical_path: /article/case-stop-motion-ad/
status: published
difficulty: intermediate
stage: animation
format: case-study
diagram: /images/diagrams/zh/cr-case-stop-motion-ad-zh.svg
diagram_alt: "案例拆解：15 秒黏土定格广告的 24fps 交接 四步检查示意图"
diagram_caption: "看五镜的起止帧和交接点：每镜 36 帧、合计 180 帧，任何一镜缺主素材都要重拍。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
content_type: practical-guide
formats: ["animation-comic"]
stages: ["generation"]
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<!-- DEEP_DIVE_START -->
<p>任务：3 人小组要在 15 天内做完一条 15 秒黏土定格广告，按 12fps 实拍、24fps 交付，并把分镜、道具、拍摄和后期四道交接写成可复核记录。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="case-stop-motion-ad-core">
  <img src="/images/diagrams/zh/cr-case-stop-motion-ad-zh.svg" width="1280" height="720" alt="案例拆解：15 秒黏土定格广告的 24fps 交接 四步检查示意图">
  <figcaption>看五镜的起止帧和交接点：每镜 36 帧、合计 180 帧，任何一镜缺主素材都要重拍。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论
结论：把 15 秒拆成 5 个 3 秒镜头，每镜 36 帧，合计 180 帧；每镜拍 2 条留 1 条主素材，再用色卡与灯位照锁定 5 镜的一致性。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 全片 15 秒、12fps 实拍 | 时间线核对 180 帧 | 需要真人逐帧表演的复杂口型 |
| 黏土角色 2 个、场景 1 个 | 通告表与道具清单 | 多角色打斗和大范围爆破 |

## 怎么做
1. 把 15 秒拆成 5 个 3 秒镜头，每镜按 12fps 记 36 帧，分镜表写清起止帧和角色动作。
2. 开机前拍角色定妆照和色卡，固定三盏灯的高度、功率与色温，并把数值抄进通告单。
3. 每拍完 1 镜就回放 3 秒，检查手印、灯位漂移和道具位置，确认后再进入下一镜。
4. 把 12fps 素材按 2 倍帧率重采样到 24fps，配 3 轨音效，按交付表导出母版并备份。
<a href="../../assets/templates/case-stop-motion-ad-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：15 秒成片、5 个镜头、12fps 实拍。复算：每镜 3 秒 × 12fps = 36 帧，5 镜合计 180 帧；按 2 倍重采样到 24fps 后时长仍为 15 秒；每镜拍 2 条共 10 条，保留 1 条主素材和 1 条备份。复测：导出后逐镜对比第 1 帧与末帧，5 镜全部落在 180 帧内。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 15 秒黏土定格广告第 3 镜发现角色手臂开裂 | 停拍换备用手臂，不补胶后继续 | 回放 3 秒，裂缝在画面中不可见 |
| 实拍 12fps 输出后动作发钝 | 每 2 帧保留 1 帧重复，不加运动模糊 | 导出 24fps 逐帧检查动作节奏 |
| 相邻镜头背景亮度漂移 | 重拍色卡基准照并回调灯位 | 相邻镜头背景 RGB 差不超过 5% |
| 音效轨超过 3 轨 | 删掉环境叠层，只留动作、人声、音乐 | 响度表读数在 -14 LUFS 附近 |

## 失败与修复

下面逐条列出「案例拆解」在现场最容易出现的失败与误读；“案例拆解：15 秒黏土定格广告的 24fps 交接”这张表只回答两件事：怎么改，改完从哪看出来；术语不必背。
- 症状：动作边缘有指纹；原因：手指碰角色表面；修复：用硅胶头工具复位并重拍该帧。
- 症状：相邻镜头色温偏黄；原因：顶灯与补光色温混用；修复：关顶灯并重拍色卡锁定白平衡。
- 症状：音画差 2 帧；原因：先剪音效后改帧序；修复：锁定画面后再对动作音，误差压到 1 帧内。

## 验收
- [ ] 全片 15 秒，5 镜各 36 帧，合计 180 帧
- [ ] 每镜 2 条共 10 条素材，主素材与备份可回溯
- [ ] 角色定妆照、色卡照和灯位数值齐全
- [ ] 成片输出 24fps，音画误差不超过 1 帧
- [ ] 母版、字幕版和封面文件名带版本号
- [ ] 每镜回放记录有日期和检查人

## 同站延伸
<a href="../case-mg-product-launch/">案例拆解：30 秒 MG 产品发布短片的 4 图层节奏</a> · <a href="../case-3d-arch-walkthrough/">案例拆解：45 秒 3D 建筑漫游的单镜头路径</a>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。帧率、关键帧间距与循环长度会随软件、画幅和角色比例变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
