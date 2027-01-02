---
id: animation.case.case-3d-arch-walkthrough
site: animation
type: case
lang: zh
route_role: core
translation_key: animation.case.case-3d-arch-walkthrough
translation_status: source
title: "案例拆解：45 秒 3D 建筑漫游的单镜头路径"
summary: "用一台虚拟相机、3 种材质和 45 秒路径完成建筑漫游：先锁镜头曲线，再定材质、灯光与 24fps 导出。"
slug: case-3d-arch-walkthrough
aliases: [case-3d-arch-walkthrough]
canonical_site: animation
canonical_path: /article/case-3d-arch-walkthrough/
status: published
difficulty: intermediate
stage: animation
format: case-study
diagram: /images/diagrams/zh/cr-case-3d-arch-walkthrough-zh.svg
diagram_alt: "案例拆解：45 秒 3D 建筑漫游的单镜头路径 四步检查示意图"
diagram_caption: "看入口 10 秒、中庭 20 秒、屋顶 15 秒的机位和距离：每秒 2 米走完 90 米路径。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
content_type: practical-guide
formats: ["animation-comic"]
stages: []
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<!-- DEEP_DIVE_START -->
<p>任务：建筑可视化小组要在 3 天内交出 45 秒 3D 建筑漫游，只用 1 台虚拟相机、3 种材质与 1 条路径，并记录镜头速度、采样和导出参数。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="case-3d-arch-walkthrough-core">
  <img src="/images/diagrams/zh/cr-case-3d-arch-walkthrough-zh.svg" width="1280" height="720" alt="案例拆解：45 秒 3D 建筑漫游的单镜头路径 四步检查示意图">
  <figcaption>看入口 10 秒、中庭 20 秒、屋顶 15 秒的机位和距离：每秒 2 米走完 90 米路径。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论
结论：45 秒路径拆成入口 10 秒、中庭 20 秒、屋顶 15 秒；相机速度锁定每秒 2 米，材质控制在 3 种，单帧采样 128 次后按 24fps 导出。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 成片 45 秒、1 台虚拟相机 | 时间线核对 3 段路径 | 需要现场真人讲解出镜的导览片 |
| 材质 3 种、无外部扫描资产 | 资产清单与授权表 | 依赖未授权模型库的投标演示 |

## 怎么做
1. 把 45 秒路径分成入口 10 秒、中庭 20 秒、屋顶 15 秒，并在地图上画出 3 个关键机位。
2. 给相机绑定路径曲线，把速度锁定为每秒 2 米，检查转弯半径不穿墙。
3. 只建 3 种材质：混凝土、玻璃、金属；给玻璃单独设反射层并记录粗糙度。
4. 按 128 采样渲染 1080 帧，检查第 1、540、1080 帧后导出 24fps 母版和 1 份路径工程。
<a href="../../assets/templates/case-3d-arch-walkthrough-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：45 秒、24fps、3 段路径、材质 3 种。复算：45 秒 × 24fps = 1080 帧；每秒 2 米走完全程 90 米，入口 20 米、中庭 40 米、屋顶 30 米；单帧 128 采样，抽检 3 帧共 384 采样检查。复测：第 540 帧中庭宽度与平面图比对误差不超过 0.2 米。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 45 秒 3D 建筑漫游中相机穿墙 | 收窄路径拐点半径并降低该段速度 | 逐帧预览拐点前后 12 帧无穿模 |
| 玻璃反射出现噪点 | 提高玻璃材质采样并关闭多余光源 | 单帧静帧 128 采样后噪点不可见 |
| 中段 20 秒画面节奏拖沓 | 把中庭停留从 8 秒减到 5 秒 | 用 24fps 时间线检查停留段不超过 5 秒 |
| 渲染超过 3 天预算 | 把全局光照反弹从 4 次降到 2 次 | 抽 3 帧渲染耗时总和低于 4 小时 |

## 失败与修复

下面逐条列出「案例拆解」在现场最容易出现的失败与误读；每项都按“案例拆解：45 秒 3D 建筑漫游的单镜头路径”的实际动作写清修改点与观察点，背术语不算掌握。
- 症状：地板反射像镜子；原因：粗糙度误设为 0；修复：把粗糙度调到 0.25 并重渲该段。
- 症状：画面在屋顶过曝；原因：太阳强度按室内值未改；修复：把太阳强度降 2 档并用直方图复核。
- 症状：路径终点晃动；原因：曲线端点未加缓入；修复：给末尾 24 帧加缓出并重渲。

## 验收
- [ ] 成片 45 秒、24fps、共 1080 帧
- [ ] 3 段路径时长分别为 10、20、15 秒
- [ ] 材质不超过 3 种且授权清单齐全
- [ ] 抽检第 1、540、1080 帧无穿模和过曝
- [ ] 路径工程与母版各 1 份，文件名带版本号
- [ ] 相机速度全程保持每秒 2 米以内

## 同站延伸
<a href="../case-2d-explainer-60s/">案例拆解：60 秒 2D 科普动画的 8 图层拆解</a> · <a href="../case-loop-game-asset/">案例拆解：8 帧循环游戏道具的 24fps 交付</a>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。帧率、关键帧间距与循环长度会随软件、画幅和角色比例变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
