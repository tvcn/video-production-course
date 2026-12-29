---
id: tools.template.tool-one-scene-night-lighting
site: tools
type: template
lang: zh
route_role: core
translation_key: tools.template.tool-one-scene-night-lighting
translation_status: source
title: "夜戏布光单模板：实拍参数与 AI 提示写法对照"
summary: "五个灯位：主光、轮廓光、环境光、光比与阴影、色温统一；每行给出实拍参数示例与对应的 AI 提示写法，拍前填表、生成后逐项对照。"
slug: tool-one-scene-night-lighting
aliases: [tool-one-scene-night-lighting]
canonical_site: tools
canonical_path: /article/tool-one-scene-night-lighting/
status: published
diagram: /images/diagrams/zh/tool-one-scene-night-lighting.svg
diagram_alt: 夜戏布光单对照图：主光、轮廓光、环境光、光比与阴影、色温统一的实拍参数与 AI 提示写法。
diagram_caption: 拍前把实拍参数填进通告单；AI 生成后逐项对照，不一致就重写提示或改实拍。
difficulty: intermediate
stage: field-note
format: template
authors: [TVCN 编辑部]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [Studio, Wan2.1]
depth: deep
deep_minutes: 8
related: [main.path.path-local-ai-film, tools.template.tool-ai-shot-continuity, formats.case.case-one-scene-night]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["script", "generation"]
---
<!-- DEEP_DIVE_START -->
<p>任务：给一场夜戏写一张布光单，让实拍组与本地 AI 生成用同一套光。读完拿走五行灯位表、实拍参数示例、AI 提示写法与逐项验收方法。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="tool-one-scene-night-lighting-core">
  <img src="/images/diagrams/zh/tool-one-scene-night-lighting.svg" width="1280" height="720" alt="夜戏布光单五灯位对照：主光、轮廓光、环境光、光比与阴影、色温统一的实拍参数与 AI 提示写法。">
  <figcaption>拍前把实拍参数填进通告单；AI 生成后逐项对照，不一致就重写提示或改实拍。</figcaption>
</figure>
<!-- DIAGRAM_END -->

**结论：** 夜戏“像不像真的”，关键在**主光方向、光比与色温**三项一致。先用实拍参数定基准（如主光 3200K、左前 45°、光比 3:1），再把同样的意思写成 AI 提示词；生成后逐项对照，不一致就改提示或改实拍。

| 灯位 | 实拍参数示例 | AI 提示写法 |
| --- | --- | --- |
| 主光 | 柔光箱 3200K，左前方 45°，照度约 400 lux | warm key light from front-left, soft, 3200K |
| 轮廓光 | 小型 LED 5600K 从右后方打肩线 | cool rim light from back-right outlining shoulders |
| 环境光 | 远处路灯与橱窗暖光，做背景层次 | distant street lamps and warm shop window bokeh |
| 光比与阴影 | 脸部光比 3:1，阴影柔和 | soft shadows, 3:1 lighting ratio, no harsh flash look |
| 色温统一 | 白平衡 3200K，阴影略偏青 | cinematic teal shadows, warm highlights, consistent white balance |

## 完整例子：一条 20 秒夜戏的布光单

| 镜号 | 主光 | 轮廓光 | 色温/光比 | 验收 |
| --- | --- | --- | --- | --- |
| 1 近景 | 柔光箱 3200K 左前 45° | 5600K 右后肩线 | 3200K，3:1 | 通过 |
| 2 背影 | 路灯实用光从右 | 反光板轻补 | 3200K，4:1 | 通过 |
| 3 远景 AI | 提示写路灯从右侧 | 提示写轮廓光 | 提示写 3200K、teal shadows | 第 1 次偏冷，重写后通过 |

1. **拍前填表。** 每个灯位写清灯具、色温、方向与光比，拍照留底。
2. **先打实拍。** 先给人物打主光与轮廓光，用监视器确认光比，再拍第一个镜头。
3. **照着写提示。** AI 远景提示词直接翻译表格第三列，加上“no faces”避免人物漂移。
4. **生成后对照。** 拿实拍画面与生成画面对照五项，不一致先调色，调不回来再重写提示。

| 失败现象 | 可能原因 | 修复动作 |
| --- | --- | --- |
| 脸色发灰或过曝 | 主光太近或光比过大 | 拉远主光、加柔光布，把光比拉回 3:1 |
| 背景与人物色温不搭 | 白平衡按环境灯设了 | 以主光 3200K 设白平衡，背景暖光保留层次 |
| AI 画面出现“闪光灯感” | 提示词里有 harsh 或 flash 描述 | 加 soft shadows、no harsh flash look |
| 夜景噪点重 | 照度不足硬提感光度 | 加小功率实用灯，限制 ISO |
| 轮廓光位置反了 | 提示词没写方向 | 写清 back-right 或 back-left 并固定种子 |

## 验收清单

- [ ] 五个灯位都有实拍参数与对应提示词。
- [ ] 白平衡按主光设置，光比符合剧本气氛。
- [ ] 实拍与 AI 画面的主光方向、色温一致。
- [ ] 轮廓光方向在三类镜头中一致。
- [ ] 布光单与照片已存档，方便复拍。

- 本页参数为教学示例，不同场地与灯具需实测校正；用电与登高作业遵守当地安全规定与场地许可。
- 角色正脸特写优先实拍；AI 只做远景、背影与空镜。

夜戏不是“把画面照亮”，而是让观众相信光源来自画面里。以一场 3 个镜头的巷口夜戏为例：机位 A 拍人物中景，机位 B 拍背影走向路灯，机位 C 拍橱窗空镜。

| 镜头 | 主光源 | 辅助 | 必须核对 |
| --- | --- | --- | --- |
| A 人物中景 | 路灯或窗内暖光作侧逆光 | 反光板在人物正面补 1 档，不制造第二个明显影子 | 肤色不偏绿，人物眼睛有眼神光 |
| B 背影 | 路灯作轮廓光 | 地面轻补，保留暗部层次 | 光向与 A 一致，不让路灯在镜头里凭空换边 |
| C 空镜 | 橱窗内灯与街边散光 | 只拍环境，不加人物 | 与 A/B 色温一致，高光不过曝 |

**现场失败与修正：** 路灯偏冷、室内偏暖混在一起时，先定一个主色温，再让另一种光只做点缀；如果补光灯直射人物造成“舞台感”，把灯打向天花板或浅色墙反射。夜间拍摄不要一上来就开最大 ISO：先固定快门（比如 1/50 秒），再用光圈和补光找平衡，最后才升 ISO，并在现场回放 100% 检查噪点。

**验收：** 三个镜头剪在一起时，人物脸部亮度与路灯方向不跳；暗部有细节但不靠后期硬拉；下一条拍摄前重看上一镜，确认光位和色温没有漂移。

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S-EXT1] [ARRI：灯光系统官方资料](https://www.arri.com/en/lighting) — 2026-12-27 核对。用于支撑《夜戏布光单模板：实拍参数与 AI 提示写法对照》中夜景布光的灯具、色温与功率边界相关表述；具体条款与参数以官方现行页面为准。
- [S-EXT2] [ITU-R BT.2100：高动态范围电视制作与交换](https://www.itu.int/rec/R-REC-BT.2100/en) — 2026-12-27 核对。用于支撑《夜戏布光单模板：实拍参数与 AI 提示写法对照》中低照度与高动态范围画面的参考标准相关表述；具体条款与参数以官方现行页面为准。

<!-- SOURCES_END -->
