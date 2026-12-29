---
id: formats.case.case-hybrid-product-30s
site: formats
type: case
lang: zh
route_role: core
translation_key: formats.case.case-hybrid-product-30s
translation_status: source
title: "教学复盘：30 秒产品片，实拍主体加本地 AI 环境背景"
summary: "不租棚不搭景：桌面实拍 4 个产品镜头，本地 AI 生成 4 个环境背景板再合成；含纯实拍与混合方案的搭景、人物、合成验收对比，以及 2 个背景返工的原因。"
slug: case-hybrid-product-30s
aliases: [case-hybrid-product-30s]
canonical_site: formats
canonical_path: /article/case-hybrid-product-30s/
status: published
diagram: /images/diagrams/zh/case-hybrid-product-30s.svg
diagram_alt: 30 秒产品片三个环节的对照图：纯实拍方案与混合方案在场景搭建、人物产品、合成验收上的对比。
diagram_caption: 混合方案把搭景时间换成生成与合成验收时间；省的是时间，不是省掉检查。
difficulty: beginner
stage: field-note
format: case-study
authors: [TVCN 编辑部]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [Studio, Wan2.1, FFmpeg]
depth: deep
deep_minutes: 9
related: [main.path.path-local-ai-film, tools.template.tool-ai-shot-continuity, tools.template.tool-ai-budget-time]
source_kind: sourced
content_type: case-study
formats: ["product-ecommerce"]
stages: ["initiation", "script", "storyboard", "keyframes", "generation", "editing", "finish", "delivery"]
---
<!-- DEEP_DIVE_START -->
<p>任务：给一款桌面小家电拍 30 秒电商短片，没有棚也没有模特。读完这份教学复盘，你能比较“纯实拍搭景”与“实拍主体 + 本地 AI 环境背景”两种方案的成本、工时和验收要点。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="case-hybrid-product-30s-core">
  <img src="/images/diagrams/zh/case-hybrid-product-30s.svg" width="1280" height="720" alt="30 秒产品片三个环节的对照图：场景搭建、人物与产品、合成与验收，比较纯实拍方案与混合方案。">
  <figcaption>混合方案把搭景时间换成生成与合成验收时间；省的是时间，不是省掉检查。</figcaption>
</figure>
<!-- DIAGRAM_END -->

**结论：** 30 秒产品片能用“桌面实拍 + 本地 AI 环境背景”完成：只拍手部与产品特写，不出现正脸；4 个环境背景本地生成后在剪辑软件里合成。比租棚搭景省下约 1 天，但多出逐镜核对光向、阴影和透视的 2 小时验收。教学示范，价格为估算区间。

| 环节 | 纯实拍方案 | 混合方案（本案例） |
| --- | --- | --- |
| 场景搭建 | 租棚搭景 1 天，约 3000 至 6000 元 | 桌面实拍 2 小时；4 个背景本地生成，0 元 API |
| 人物与产品 | 模特出镜需肖像授权与档期 | 只拍手部与产品特写，不出现正脸 |
| 合成与验收 | 现场控制光向，一次成型 | 逐镜核对光向、接触阴影、透视；4 个背景中 2 个返工 |
| 总工时 | 约 1.5 天 + 搭景费 | 约 1 天，含 2 小时合成验收 |

| 项目 | 用时 | 备注 |
| --- | --- | --- |
| 桌面实拍 | 2 小时 | 1 张桌子、2 盏灯、1 台相机 |
| 本地生成背景 | 1.5 小时 | 24GB 显存，试 12 次得 4 条可用 |
| 合成与调色 | 2 小时 | 2 个背景返工，补接触阴影 |
| 字幕与导出 | 1 小时 | 16:9 与 9:16 各一版 |
| 合计 | 约 6.5 小时 | 1 人可完成 |

1. **先拍实拍。** 产品放桌面，主光从左前方 45° 打，拍 4 个特写镜头，留一张空桌背景板。
2. **写背景提示词。** 每条写清“无人物、台面高度与实拍一致、主光来自左前方、色温 4000K”。
3. **合成对位。** 把产品抠像叠到生成背景上，先对齐透视再调光；加接触阴影让产品“坐得住”。
4. **验收与标注。** 逐镜看阴影方向、桌面边缘与反光；片尾或简介标注含 AI 生成背景。

| 失败现象 | 可能原因 | 修复动作 |
| --- | --- | --- |
| 产品像“飘”在背景上 | 没有接触阴影或阴影方向错 | 手动画接触阴影，方向与主光一致 |
| 桌面透视对不上 | 生成背景的机位高度与实拍不同 | 提示词写清平视与台面高度，或换背景 |
| 产品颜色偏了 | 合成时白平衡没统一 | 以产品实拍为基准调背景色温 |
| 2 个背景返工 | 背景里出现多余文字或手 | 提示词加“无文字、无人物”，并逐张检查 |

## 验收清单

- [ ] 4 个实拍产品镜头完成，留有空桌背景板。
- [ ] 4 个 AI 背景各有记录卡与提示词。
- [ ] 逐镜核对光向、接触阴影与透视。
- [ ] 成片与 9:16 竖版都通过字幕与音量检查。
- [ ] 片尾或简介有 AI 生成背景标注。

- 教学示范：价格区间与用时为估算，不是供应商报价或客户实测。
- 产品外观必须与实物一致，涉及夸大功效的文案不写；标识与广告合规按平台规则执行。
- 连续性逐项核对表见 /article/tool-ai-shot-continuity/；预算表见 /article/tool-ai-budget-time/。

## 产品真实性检查：哪些画面能 AI、哪些必须实拍

产品片的底线是“观众看到的商品信息必须真实”。30 秒混合产品片可以把背景、氛围和部分空镜交给 AI，但以下内容优先实拍或用真实素材：

| 内容 | 可否 AI | 原因 | 验收办法 |
| --- | --- | --- | --- |
| 包装文字、logo、成分/参数 | 不可用 AI 重绘 | 一字之差就是虚假宣传或侵权 | 实拍特写，后期只调色不重画 |
| 产品颜色与材质 | 谨慎 | AI 容易改变色号、纹理和反光 | 与实物并排对色，保留偏色样张 |
| 手部使用动作 | 实拍优先 | 手指数量、握持方式容易失真 | 检查每根手指与开合逻辑 |
| 场景背景与光斑 | 可 AI 生成 | 不承载产品事实 | 确认光向与产品实拍一致，无虚构品牌露出 |

**与品牌方确认的三件事：** ① AI 生成的背景里不能出现不存在的合作品牌、认证标识或使用者证言；② 任何“第一/最/百分百”等宣称都要有依据，不能由画面暗示；③ 成片需要标注 AI 辅助范围时，按项目要求写清“背景/空镜由 AI 生成，产品实拍”。**失败处理：** 如果产品实拍与 AI 背景的色温或光向不一致，优先调背景或重生成，而不是把产品调成“看起来更亮”的假色；交付时附实拍原片与调色版各一份，方便客户核对。

<!-- SOURCES_START -->
## 参考与延伸阅读

- [2. Wan2.1 官方仓库（Apache 2.0）](https://github.com/Wan-Video/Wan2.1) — 官方公开页面
- [3. FFmpeg 官方文档（合成与导出）](https://ffmpeg.org/documentation.html) — 官方公开页面

<!-- SOURCES_END -->
